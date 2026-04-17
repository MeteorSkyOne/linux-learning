# NFS Mechanism Analysis: Design and Trade-offs

This document analyzes the Network File System (NFS) implementation in the Linux kernel, focusing on architectural design decisions and the trade-offs they embody. The emphasis is on NFSv4, with NFSv3 as a contrast point where the design differences are instructive.

The key idea is that every major NFS feature represents a deliberate trade-off:

1. **Stateless vs. stateful**: crash-recovery simplicity vs. protocol correctness
2. **Caching vs. coherence**: performance vs. data freshness
3. **Recovery complexity**: retry simplicity vs. exactly-once guarantees
4. **Security**: zero-config convenience vs. cryptographic identity verification

## 1. Overview

NFS -- the Network File System -- provides transparent remote file access over a
network. A process opens, reads, writes, and closes files using the same POSIX
system calls it would use on a local disk; the kernel routes those operations
across the network to a server that owns the actual storage. No copying, no
syncing scripts, no application changes.

The problem NFS solves is deceptively simple: let multiple machines share the
same files without each machine holding its own copy. Before NFS, sharing meant
manual transfers (rcp, later scp) or protocol-specific hacks. NFS makes a
remote directory tree appear as a local mount point, so every user and every
program can treat it as ordinary storage. The hard part -- cache coherence,
failure recovery, security -- is pushed into the protocol and the kernel.

### Where NFS sits in the kernel

NFS lives in the middle of a three-layer sandwich. Above it is the VFS (Virtual
Filesystem Switch), the kernel abstraction that lets user-space code call
`open()` / `read()` / `write()` without knowing what filesystem backs the file.
Below it is SUNRPC, the kernel's implementation of ONC RPC, which handles
network transport, XDR serialization, and authentication. NFS itself is the
protocol logic in between: translating VFS operations into RPC calls (client
side) or translating incoming RPC calls back into VFS operations on a local
filesystem (server side).

```
  Userspace:   application calls  open() / read() / write()
                        |
  -------  VFS boundary  -----------------------------------------
                        |
  Kernel:        NFS client  (fs/nfs/)
                        |
                   SUNRPC     (net/sunrpc/)
                        |
  -------  network  ----------------------------------------------
                        |
                   SUNRPC     (net/sunrpc/)
                        |
                 NFS server   (fs/nfsd/)
                        |
                local filesystem  (ext4, xfs, btrfs, ...)
```

### Key source directories

The implementation splits cleanly across four areas:

- **`fs/nfs/`** -- the NFS client. Protocol procedures for v2/v3/v4, VFS
  integration (inode ops, file ops, super ops), state management, delegation
  handling, and pNFS layout drivers. About 60 source files.
- **`fs/nfsd/`** -- the NFS server (the "d" stands for daemon). Export table
  management, dispatch for all protocol versions, the v4 state engine
  (locks, opens, delegations), and the reply cache.
- **`net/sunrpc/`** -- the SUNRPC framework shared by both client and server.
  Transport sockets (`xprtsock.c`), the RPC scheduler (`sched.c`), XDR
  encoding/decoding (`xdr.c`), and authentication modules (`auth_gss/`,
  `auth_unix.c`, `auth_null.c`).
- **`include/linux/nfs*.h`** and **`include/linux/sunrpc/`** -- public headers.
  Core data structures (`nfs_fs_sb.h`), on-wire constants (`nfs4.h`), XDR
  helpers (`sunrpc/xdr.h`), and the RPC client API (`sunrpc/clnt.h`).

### Why NFSv4

This analysis focuses on NFSv4 (RFC 7530 and its 4.1/4.2 extensions) because it
is the most design-interesting version. NFSv3 is stateless: the server keeps no
per-client state between requests, delegating locking to a separate sidecar
protocol (NLM). That simplicity is elegant but limits what the protocol can do.

NFSv4 flips the model. It is stateful: the server tracks open files, granted
locks, and delegations per client. It introduces compound operations (batching
multiple operations into a single RPC round-trip), server-initiated callbacks,
lease-based state recovery after crashes, and integrated security via RPCSEC_GSS.
Every one of these features creates real design tension -- statefulness vs.
crash recovery, caching aggressiveness vs. coherence, compound batching vs.
error handling complexity -- which is what makes the code worth studying. Where
NFSv3 behavior provides useful contrast, we note it explicitly.


## 2. Architecture Overview

### The end-to-end data path

An NFS request traverses seven distinct layers on its way from a user-space
`read()` call to the actual disk blocks on the server:

```
 +------------------+
 |  User process    |   read(fd, buf, 4096)
 +--------+---------+
          | syscall
 +--------v---------+
 |       VFS        |   vfs_read() -> file->f_op->read_iter()
 +--------+---------+
          |
 +--------v---------+
 |    NFS client     |   nfs_file_read() -> rpc_call_sync()
 |    (fs/nfs/)      |   encode COMPOUND { SEQUENCE, READ }
 +--------+---------+
          |
 +--------v---------+
 |     SUNRPC        |   XDR marshal, pick transport,
 |  (net/sunrpc/)    |   auth_gss / auth_unix wrap, TCP send
 +--------+---------+
          |
    ======|====== network (TCP or RDMA) ======
          |
 +--------v---------+
 |     SUNRPC        |   TCP recv, XDR unmarshal,
 |  (net/sunrpc/)    |   auth verify, dispatch
 +--------+---------+
          |
 +--------v---------+
 |    NFS server     |   nfsd4_proc_compound() ->
 |    (fs/nfsd/)     |   nfsd4_read() -> nfsd_read()
 +--------+---------+
          |
 +--------v---------+
 |  Local filesystem |   dentry_open() -> splice_read() / vfs_iter_read()
 |  (ext4, xfs, ...) |   actual disk I/O
 +------------------+
```

The return path mirrors this: the server's reply travels back through SUNRPC,
across the network, up through the client's SUNRPC layer, and is finally copied
into the user-space buffer. The entire round-trip is invisible to the
application.

### NFS client architecture

The NFS client plugs into the kernel's VFS by registering three sets of
operation tables, exactly as any local filesystem would. The VFS does not know
or care that the "disk" is actually a remote server.

**super_operations** -- control mount/unmount, inode allocation, and `statfs`.
The NFSv4 variant is defined at `fs/nfs/nfs4super.c:24`:

```c
static const struct super_operations nfs4_sops = {
    .alloc_inode   = nfs_alloc_inode,
    .free_inode    = nfs_free_inode,
    .write_inode   = nfs4_write_inode,
    .drop_inode    = nfs_drop_inode,
    .statfs        = nfs_statfs,
    .evict_inode   = nfs4_evict_inode,
    ...
};
```

**inode_operations** -- handle namespace operations (lookup, create, mkdir,
rename, permission checks). For NFSv4 directories, defined at
`fs/nfs/nfs4proc.c:10586`:

```c
static const struct inode_operations nfs4_dir_inode_operations = {
    .create      = nfs_create,
    .lookup      = nfs_lookup,
    .atomic_open = nfs_atomic_open,
    .link        = nfs_link,
    .unlink      = nfs_unlink,
    .rename      = nfs_rename,
    .permission  = nfs_permission,
    .getattr     = nfs_getattr,
    .setattr     = nfs_setattr,
    ...
};
```

**file_operations** -- handle data I/O once a file is open. Defined at
`fs/nfs/nfs4file.c:436`:

```c
const struct file_operations nfs4_file_operations = {
    .read_iter   = nfs_file_read,
    .write_iter  = nfs_file_write,
    .open        = nfs4_file_open,
    .flush       = nfs4_file_flush,
    .fsync       = nfs_file_fsync,
    .lock        = nfs_lock,
    ...
};
```

Think of these three tables as the NFS client's "contract" with the VFS. When
user-space calls `open()`, the VFS invokes `nfs4_dir_inode_operations.atomic_open`.
When it calls `read()`, the VFS invokes `nfs4_file_operations.read_iter`. Each
of those functions eventually constructs an RPC message and hands it to the
SUNRPC layer for transmission.

**The RPC client.** The NFS client does not manage sockets directly. Instead it
creates an `rpc_clnt` handle (defined at `include/linux/sunrpc/clnt.h:44`) which
encapsulates the connection to a particular server, including the RPC program
and version numbers, the authentication flavor, and the transport. The two
primary entry points are `rpc_call_sync()` and `rpc_call_async()`
(`net/sunrpc/clnt.c:1253` and `net/sunrpc/clnt.c:1289`), which submit an RPC
message and either block or return immediately with a callback.

The `nfs_client` struct (defined at `include/linux/nfs_fs_sb.h:29`) holds the
per-server client identity: the clientid assigned by the server, the lease
renewal timer, the RPCSEC_GSS principal, and a pointer to the underlying
`rpc_clnt`. Multiple mounts to the same server share one `nfs_client`. Each
mount point gets its own `nfs_server` (defined at
`include/linux/nfs_fs_sb.h:141`), which holds per-mount settings like
`rsize`/`wsize`, attribute cache timeouts, and the server capability bitmask.
The relationship is one-to-many: one `nfs_client` can parent several
`nfs_server` structs, linked through the `cl_superblocks` list.

**The state manager.** NFSv4's statefulness requires a background recovery
engine. The function `nfs4_state_manager()` at `fs/nfs/nfs4state.c:2516` is the
heart of this. It runs in a dedicated kernel thread and cycles through a
priority-ordered checklist of recovery actions: purge state after a server
reboot, reclaim leases, reset sessions (v4.1+), handle migration, reclaim open
and lock state, and return expired delegations. Each action checks a flag bit in
`clp->cl_state`; if the bit is set, it runs the corresponding recovery routine
and loops back. The function runs under `memalloc_nofs_save()` to prevent
deadlocks where NFS writeback tries to allocate memory during recovery. This
single loop is responsible for making NFSv4 state "self-healing" after network
partitions or server restarts.

### NFS server architecture

The NFS server (`nfsd`) runs as a set of kernel threads that receive incoming
RPC requests from the SUNRPC service layer.

**The export table.** Before a client can access any directory, the administrator
must export it. The `svc_export` struct (defined at `fs/nfsd/export.h:64`)
records each export: the path (`ex_path`), the client authorization domain
(`ex_client`), the security flavors allowed (`ex_flavors`), and flags like
read-only or no-root-squash. The export table is a cache populated from
user-space via `exportfs`. When the server receives a file handle, it resolves
the handle to a dentry via the export table -- this is the first check on every
operation.

**Compound dispatch.** NFSv4 introduced the COMPOUND operation: a single RPC
message can carry a sequence of sub-operations (PUTFH, OPEN, READ, GETATTR,
etc.) that the server executes in order. The entry point is
`nfsd4_proc_compound()` at `fs/nfsd/nfs4proc.c:3037`. It receives a
`svc_rqst` (the per-request context from SUNRPC) and iterates through the
operation array:

```c
while (!status && resp->opcnt < args->opcnt) {
    op = &args->ops[resp->opcnt++];
    ...
    op->status = op->opdesc->op_func(rqstp, cstate, op);
    ...
}
```

Each `op_func` is a handler like `nfsd4_open()`, `nfsd4_read()`, or
`nfsd4_write()`. This is conceptually like a tiny interpreter: the COMPOUND
message is the "program," each sub-op is an "instruction," and `current_fh`
(the current filehandle) is the accumulator register. If any operation fails,
the loop stops and returns all results accumulated so far.

**Local filesystem access.** The server ultimately calls into the local
filesystem using standard VFS functions. For example, `nfsd_read()` at
`fs/nfsd/vfs.c:1575` acquires an `nfsd_file` reference, then calls either
`nfsd_splice_read()` or `nfsd_iter_read()` on the underlying `struct file`.
File opens go through `dentry_open()` at `fs/nfsd/vfs.c:927`. The server never
bypasses the VFS -- it is just another kernel consumer of ext4 or xfs, which
means the local filesystem's page cache, journaling, and access control all
apply normally.

### The SUNRPC layer

SUNRPC (`net/sunrpc/`) is the shared transport infrastructure used by both the
NFS client and server. It provides three things:

**Transport abstraction.** SUNRPC hides whether the connection uses TCP, UDP, or
RDMA behind the `rpc_xprt` interface (defined at
`include/linux/sunrpc/xprt.h:213`). The transport-specific implementations live
in `xprtsock.c` (TCP/UDP) and `xprtrdma/` (RDMA). The `rpc_xprt` struct tracks
congestion windows, pending requests, and backlog queues -- the RPC client just
calls `rpc_call_sync()` and the transport layer handles segmentation,
retransmission, and connection management. On the server side, `svc_xprt`
provides the mirror abstraction for incoming connections.

**XDR marshaling.** All NFS on-wire data uses XDR (External Data Representation)
encoding. SUNRPC provides the `xdr_stream` struct
(`include/linux/sunrpc/xdr.h:220`) and a family of encode/decode helpers that
work with kernel scatter-gather buffers (`xdr_buf`). The NFS client's XDR
routines live in `fs/nfs/nfs4xdr.c`; the server's in `fs/nfsd/nfs4xdr.c`.
These files are some of the largest in the NFS tree because every NFSv4
operation needs its own encode and decode function. XDR is the boundary between
protocol semantics and wire bytes -- a bug here means corruption, so the code
is heavily structured around `xdr_reserve_space()` / `xdr_decode_*` patterns
that check buffer bounds at every step.

**Authentication framework.** SUNRPC provides pluggable authentication through
the `rpc_auth` struct (`include/linux/sunrpc/auth.h:73`). Three flavors ship
in-tree: AUTH_NULL (`auth_null.c`), AUTH_UNIX (`auth_unix.c`), and
RPCSEC_GSS (`auth_gss/`). The GSS module supports Kerberos 5 with integrity
and privacy modes. Each RPC message carries an auth header that the server
verifies before dispatching; the framework is extensible so new mechanisms can
be loaded as kernel modules.

### Key data structures at a glance

| Struct | Defined at | Role |
|---|---|---|
| `nfs_client` | `include/linux/nfs_fs_sb.h:29` | Per-server client identity: clientid, lease state, RPC handle |
| `nfs_server` | `include/linux/nfs_fs_sb.h:141` | Per-mount-point settings: rsize/wsize, capabilities, delegation lists |
| `nfs4_state_owner` | `fs/nfs/nfs4_fs.h:115` | Tracks a credential's open/lock sequence IDs for replay detection |
| `rpc_clnt` | `include/linux/sunrpc/clnt.h:44` | RPC client handle: program/version, auth, transport reference |
| `rpc_xprt` | `include/linux/sunrpc/xprt.h:213` | Transport connection: congestion control, pending/backlog queues |
| `svc_rqst` | `include/linux/sunrpc/svc.h:179` | Server-side per-request context: decoded args, reply buffer, creds |
| `svc_export` | `fs/nfsd/export.h:64` | An exported directory: path, allowed clients, security flavors |
| `xdr_stream` | `include/linux/sunrpc/xdr.h:220` | Cursor into an XDR encode/decode buffer |

These structures form the skeleton of the entire NFS implementation. Later
sections will explore how they interact during specific operations like OPEN,
READ, delegation grants, and state recovery.


## 3. The Fundamental Shift: Stateless vs Stateful Design

### 3.1 NFSv3: The Stateless Model

In NFSv3, the server is deliberately forgetful. Every RPC request arrives as a completely self-contained unit: it carries a file handle, an offset, a byte count, and nothing else the server needs to remember from one call to the next. Think of it like a library where you walk in, grab a book off the shelf, read a page, put the book back, and leave -- the library has no record of your visit, no reserved reading room, no checkout system. If you want to read another page, you walk back in and do the same thing.

This shows clearly in the NFSv3 read path. The handler `nfsd3_proc_read()` at `fs/nfsd/nfs3proc.c:180` takes a file handle, an offset, and a count, then calls `nfsd_read()` and returns the result. There is no client identity, no open state token, no session tracking -- just "here is the file, here is where I want to read, give me the data." The write path at line 218 is structurally identical: file handle, offset, data, done.

```c
// fs/nfsd/nfs3proc.c:180
nfsd3_proc_read(struct svc_rqst *rqstp)
{
    struct nfsd3_readargs *argp = rqstp->rq_argp;
    struct nfsd3_readres *resp = rqstp->rq_resp;
    // ...
    fh_copy(&resp->fh, &argp->fh);
    resp->status = nfsd_read(rqstp, &resp->fh, argp->offset,
                             &resp->count, &resp->eof);
}
```

The elegance of this approach is crash recovery. If the server reboots, it simply starts accepting requests again. Clients retry their operations, and because no operation depends on server-side memory, everything "just works." There is nothing to rebuild, no state to reconcile, no grace period required. This simplicity made NFSv3 remarkably resilient and easy to reason about.

But statelessness comes at a steep cost. Without server-side state, there is no way for the server to know which clients have a file open, which means it cannot enforce mandatory or even advisory file locking in a protocol-native way. NLM (the Network Lock Manager) was bolted on as a separate sidecar protocol to fill this gap, but it was notoriously fragile -- lock state lived outside NFS itself and was easily lost across reboots. More critically, the server cannot grant a client exclusive cached access to a file (delegations), because it has no mechanism to recall that grant when another client needs access. This limits performance for workloads where one client dominates access to a given file.

### 3.2 NFSv4: The Stateful Model

NFSv4 breaks fundamentally from this model. The server now explicitly tracks which clients exist, which files they have open, what locks they hold, and what delegations they have been granted. This is the difference between a library with no checkout system and a full library management platform that knows every patron, every borrowed book, and every reservation. It is more complex, but it enables capabilities that are simply impossible in a stateless world.

#### Client Identity and the `nfs4_client` Structure

The foundation of all NFSv4 state is the `nfs4_client` structure, defined at `fs/nfsd/state.h:448`. This is the server's canonical representation of a single NFSv4 client. It is a substantial structure -- over 80 lines of fields -- because it must track everything about a client's relationship with the server:

```c
// fs/nfsd/state.h:448
struct nfs4_client {
    struct list_head    cl_idhash;          /* hash by cl_clientid.id */
    struct rb_node      cl_namenode;        /* link into by-name trees */
    struct list_head    *cl_ownerstr_hashtbl;
    struct list_head    cl_openowners;
    struct idr          cl_stateids;        /* stateid lookup */
    struct list_head    cl_delegations;
    struct list_head    cl_revoked;         /* unacknowledged, revoked 4.1 state */
    struct list_head    cl_lru;             /* tail queue */
    // ...
    clientid_t          cl_clientid;        /* generated by server */
    nfs4_verifier       cl_confirm;         /* generated by server */
    u32                 cl_minorversion;
    time64_t            cl_time;            /* time of last lease renewal */
    // ...
    struct list_head    cl_sessions;        /* for nfs41 */
};
```

Notice the `cl_stateids` IDR (ID Radix tree): this is where every stateid issued to this client is indexed for O(1) lookup. The `cl_openowners` list links all open owners, while `cl_delegations` tracks every delegation granted. The `cl_time` field records the last lease renewal -- more on that in a moment.

A client is born in `create_client()` at `fs/nfsd/nfs4state.c:3275`, which calls `alloc_client()` (line 2344) to allocate from a dedicated slab cache and initialize the many lists and locks. The `gen_clid()` function at line 2723 assigns a unique client ID derived from the server's boot time and a monotonically increasing counter, ensuring that client IDs are never reused across reboots:

```c
// fs/nfsd/nfs4state.c:2723
static void gen_clid(struct nfs4_client *clp, struct nfsd_net *nn)
{
    clp->cl_clientid.cl_boot = (u32)nn->boot_time;
    clp->cl_clientid.cl_id = nn->clientid_counter++;
    gen_confirm(clp, nn);
}
```

#### Open State and Stateids

When a client opens a file under NFSv4, the server creates a stateid -- an opaque token that represents the open state. Every subsequent READ, WRITE, LOCK, or CLOSE on that file must present this stateid. The server uses it to verify that the client actually has the file open and with the appropriate access mode.

The base structure for all stateids is `nfs4_stid` at `fs/nfsd/state.h:112`:

```c
// fs/nfsd/state.h:112
struct nfs4_stid {
    refcount_t          sc_count;
    unsigned short      sc_type;       // SC_TYPE_OPEN, SC_TYPE_LOCK, SC_TYPE_DELEG, etc.
    unsigned short      sc_status;
    struct list_head    sc_cp_list;
    stateid_t           sc_stateid;
    spinlock_t          sc_lock;
    struct nfs4_client  *sc_client;
    struct nfs4_file    *sc_file;
    void                (*sc_free)(struct nfs4_stid *);
};
```

The `sc_type` field uses bit flags (`SC_TYPE_OPEN`, `SC_TYPE_LOCK`, `SC_TYPE_DELEG`, `SC_TYPE_LAYOUT` -- defined at lines 120-123) to distinguish what kind of state this stateid represents. The `sc_client` backpointer ties every stateid to exactly one client. The `sc_status` field tracks the lifecycle: whether the state is closed, revoked, or freeable.

For open and lock operations specifically, the kernel uses `nfs4_ol_stateid` ("ol" stands for "Open or Lock") at `fs/nfsd/state.h:711`:

```c
// fs/nfsd/state.h:711
struct nfs4_ol_stateid {
    struct nfs4_stid        st_stid;
    struct list_head        st_perfile;
    struct list_head        st_perstateowner;
    struct list_head        st_locks;
    struct nfs4_stateowner  *st_stateowner;
    struct nfs4_clnt_odstate *st_clnt_odstate;
    unsigned char           st_access_bmap;
    unsigned char           st_deny_bmap;
    struct nfs4_ol_stateid  *st_openstp;
    struct mutex            st_mutex;
};
```

The `st_locks` list is key to understanding how lock state is organized: it links all lock stateids that are children of this open stateid. The `st_openstp` pointer works in the reverse direction -- a lock stateid points back to its parent open stateid. This parent-child relationship enforces a critical invariant: you cannot hold a lock on a file you have not opened. Closing an open stateid first releases all its locks via `release_open_stateid_locks()` at `fs/nfsd/nfs4state.c:1648`.

#### Lock State

Lock stateids are the same `nfs4_ol_stateid` structure, but with `sc_type` set to `SC_TYPE_LOCK`. They are always children of an open stateid: when a LOCK operation arrives, the server creates a new lock stateid linked to the open stateid through the `st_locks` list and the `st_openstp` backpointer. The lock owner is tracked separately as a `nfs4_lockowner` (`fs/nfsd/state.h:628`), which contains a `lo_blocked` list for tracking blocked lock requests. The function `init_lock_stateid()` at `fs/nfsd/nfs4state.c:8151` wires all of this together.

This hierarchy -- client to open owner to open stateid to lock stateid -- gives NFSv4 something NFSv3 plus NLM could never reliably provide: a unified view of all state associated with a client, so that when a client crashes or its lease expires, the server can cleanly tear down everything in one sweep through `expire_client()` at `fs/nfsd/nfs4state.c:2573`.

#### Sessions and Exactly-Once Semantics (NFSv4.1)

NFSv4.0 still had a weakness inherited from its RPC roots: if a client retransmits a non-idempotent request (say, a RENAME that already succeeded), the server might execute it twice. NFSv4.1 closes this gap with sessions, which introduce a slot table mechanism that guarantees exactly-once semantics.

A session is represented by `nfsd4_session` at `fs/nfsd/state.h:367`:

```c
// fs/nfsd/state.h:367
struct nfsd4_session {
    atomic_t            se_ref;
    spinlock_t          se_lock;
    u32                 se_cb_slot_avail;   /* bitmap of available slots */
    // ...
    struct nfs4_client  *se_client;
    struct nfs4_sessionid se_sessionid;
    struct nfsd4_channel_attrs se_fchannel;
    struct xarray       se_slots;           /* forward channel slots */
    u16                 se_slot_gen;
    bool                se_dead;
    u32                 se_target_maxslots;
};
```

The `se_slots` xarray is the slot table. Each slot (`nfsd4_slot` at `fs/nfsd/state.h:288`) carries a sequence ID (`sl_seqid`) and flags that track whether it is in use, whether its result is cached, and so on:

```c
// fs/nfsd/state.h:288
struct nfsd4_slot {
    u32     sl_seqid;
    __be32  sl_status;
    struct svc_cred sl_cred;
    u32     sl_index;
    u32     sl_datalen;
    u16     sl_opcnt;
    u16     sl_generation;
    u8      sl_flags;       // NFSD4_SLOT_INUSE, NFSD4_SLOT_CACHETHIS, etc.
    char    sl_data[];
};
```

The mechanism works like this: every NFSv4.1 compound must begin with a SEQUENCE operation that claims a slot and presents the next expected sequence ID. The server handler `nfsd4_sequence()` at `fs/nfsd/nfs4state.c:4383` validates this. If the sequence ID matches the expected next value, the request is new -- process it normally and cache the result. If it matches the previous value and the slot is marked cached, this is a retransmit -- return the cached result without re-executing. If the sequence ID is anything else, it is a protocol error. The check at line 4434 (`check_slot_seqid()`) is where this three-way decision happens, followed by replay detection at line 4440 (`replay_matches_cache()`).

This slot-based approach elegantly bounds server memory (the number of slots is negotiated at session creation) while guaranteeing that no operation is ever executed twice. It is, in essence, a per-client, per-slot duplicate request cache with sequence number enforcement.

#### The Compound Operation Model

NFSv4 also restructures the RPC layer itself. Instead of one RPC per operation (as in v3), NFSv4 bundles multiple operations into a single COMPOUND request. The server processes these sequentially in `nfsd4_proc_compound()` at `fs/nfsd/nfs4proc.c:3037`, iterating through the operation array in a while loop (line 3087):

```c
// fs/nfsd/nfs4proc.c:3087
while (!status && resp->opcnt < args->opcnt) {
    op = &args->ops[resp->opcnt++];
    // ... validate and execute each operation ...
}
```

The `nfsd4_compound_state` structure (`fs/nfsd/xdr4.h:181`) carries the running state between operations within a compound: the current file handle, the saved file handle, the session, the slot, and the current stateid. This is what makes compounds powerful -- a PUTFH + OPEN + GETATTR sequence can look up a file, open it, and fetch attributes in a single network round trip. In NFSv3, that would be three separate RPCs, three round trips.

For NFSv4.1 and later, the server enforces that SEQUENCE must be the very first operation in a compound (checked at line 4398: `if (resp->opcnt != 1) return nfserr_sequence_pos`). This ensures the exactly-once machinery is always engaged before any state-mutating operation runs.

### 3.3 The Trade-Off Analysis

The shift from stateless to stateful was not taken lightly. Each model brings genuine advantages, and the costs of the stateful model are significant.

**Stateless (NFSv3): simplicity at the cost of correctness.** Crash recovery is trivial -- the server reboots and clients retry. There is no lease to expire, no grace period to observe, no state to reconstruct from stable storage. But this simplicity means the protocol cannot natively support file locking (NLM was a fragile add-on), cannot grant delegations (killing performance for single-client-dominant access patterns), and cannot provide strong open semantics (the server has no concept of "this file is open"). The security model was also limited -- without stateful authentication context, strong per-operation security was harder to enforce.

**Stateful (NFSv4): correct semantics at the cost of complexity.** With server-tracked state, NFSv4 can enforce proper POSIX open and lock semantics, grant read and write delegations that enable aggressive client-side caching, and provide exactly-once operation execution through sessions. But the price is a complex recovery apparatus. The server maintains a lease timer (default 90 seconds, set at `fs/nfsd/nfs4state.c:4902`) and runs a periodic cleanup thread -- the "laundromat" at `nfs4_laundromat()` (line 6922) -- that sweeps through expired leases, stale delegations, abandoned lock state, and unclaimed open owners:

```c
// fs/nfsd/nfs4state.c:6922
static time64_t nfs4_laundromat(struct nfsd_net *nn)
{
    // ...
    struct laundry_time lt = {
        .cutoff = ktime_get_boottime_seconds() - nn->nfsd4_lease,
        .new_timeo = nn->nfsd4_lease
    };
    // ...
    nfsd4_end_grace(nn);
    // ... reap expired clients, revoke stale delegations,
    //     clean up closed stateids, purge blocked locks ...
}
```

After a server reboot, a grace period (also default 90 seconds, line 4903) must elapse during which only reclaim operations are permitted. The function `nfsd4_end_grace()` at line 6598 terminates this period. During grace, the server allows clients to re-establish their prior state but refuses new lock and open requests from other clients -- preventing a race where a fresh client could grab a lock that a rebooting client is about to reclaim.

On the client side, the `nfs4_state_manager()` thread at `fs/nfs/nfs4state.c:2516` is the mirror image of this complexity. It is a state machine that handles lease expiry, session resets, reboot reclaim, migration, and delegation returns. The function runs in a loop (line 2530), checking a bitmask of flags on `clp->cl_state` and dispatching to the appropriate recovery handler. When things go wrong, it logs a warning and retries after a one-second sleep (line 2670).

**Why the trade-off was worth it.** The limitations of statelessness became unacceptable as NFS moved into enterprise environments. Without delegations, every read from a client that had exclusive access to a file still required a full network round trip to the server -- an absurd waste of bandwidth and latency. Without integrated locking, applications that relied on `flock()` or `fcntl()` locks could silently corrupt data when NLM lost track of lock state across reboots. Without strong open semantics, it was impossible to implement share reservations or detect that a file was open for exclusive write access. The stateful model made NFS a viable alternative to local filesystems for database and application servers, where correctness guarantees are non-negotiable. The added complexity is real, but it lives in well-defined subsystems -- the laundromat, the state manager, the session slot table -- that can be reasoned about and tested independently.


## 4. Caching & Consistency

### 4.1 The Cache Coherence Problem

An NFS client that fetches every byte from the server on every read would be correct but unusable. Network round-trips are orders of magnitude slower than local memory access, so NFS clients aggressively cache both file data (page cache) and metadata (attributes like size, mtime, permissions) on the local machine. A single client working alone benefits enormously: repeated reads hit local RAM, and attribute checks skip the network entirely.

The trouble starts when a second client enters the picture. Client A caches a file, client B modifies it on the server, and now client A's cache silently holds stale data. This is the fundamental tension at the heart of NFS caching: every cache hit that avoids a network round-trip is also an opportunity to serve outdated content. Stronger consistency guarantees require more network traffic; weaker guarantees risk confusing applications that expect POSIX "one copy" semantics.

NFS resolves this tension not with a single mechanism but with a layered strategy: time-based attribute caching for the common case, close-to-open semantics as a consistency contract, and NFSv4 delegations as an optimization when contention is low. Each layer trades off differently between performance and freshness.

### 4.2 Close-to-Open Consistency

Rather than guaranteeing real-time coherence (which would require constant server round-trips), NFS defines a practical contract called close-to-open (CTO) consistency. The rules are simple: when a client closes a file after writing, all dirty data is flushed to the server. When a client opens a file, it revalidates its cached attributes against the server. Between open and close, the client trusts its local cache without further checks.

Think of it like a shared document in an office: you check out a copy (open), work on it locally (read/write using cache), and when you return it (close), your changes become visible to others. The next person who checks it out (opens) gets the latest version. What you do not get is a live view of someone else's edits while you are both working simultaneously.

On the client side, CTO is implemented in `nfs_close_context()` at `fs/nfs/inode.c:1180`. When a file is closed after writing, this function triggers attribute revalidation so that subsequent openers on the same client see fresh metadata. The key guard is at line 1199: if the `nocto` mount option is set (`NFS_MOUNT_NOCTO`), revalidation is skipped entirely, trading consistency for performance. In NFSv4, the close path also performs server-side revalidation; see the comment "Close-to-open cache consistency revalidation" at `fs/nfs/nfs4proc.c:3703`, where the close RPC fetches updated attributes unless the client holds a delegation.

CTO guarantees sequential consistency between open/close pairs: if client A closes then client B opens the same file, B sees all of A's writes. What CTO explicitly does not guarantee is real-time consistency for concurrent writers. Two clients with the same file open simultaneously may each be working from their own cached copies, unaware of the other's changes. Applications that need tighter guarantees must use file locking or O_DIRECT.

### 4.3 Attribute Caching and Timeout Tuning

Between open and close events, the client still needs to answer metadata questions: "How large is this file? When was it last modified?" Fetching attributes from the server on every `stat()` call would defeat the purpose of caching. Instead, the NFS client caches attributes for a bounded duration, controlled by four mount parameters defined in `include/uapi/linux/nfs_fs.h:24-27`:

```c
#define NFS_DEF_ACREGMIN    (3)     /* regular file: min 3 seconds  */
#define NFS_DEF_ACREGMAX    (60)    /* regular file: max 60 seconds */
#define NFS_DEF_ACDIRMIN    (30)    /* directory: min 30 seconds    */
#define NFS_DEF_ACDIRMAX    (60)    /* directory: max 60 seconds    */
```

These values (in seconds) are stored per-server in `struct nfs_server` at `include/linux/nfs_fs_sb.h:192-195` as `acregmin`, `acregmax`, `acdirmin`, and `acdirmax` (in jiffies, after HZ multiplication during mount). The mount option parsing lives in `fs/nfs/fs_context.c:776-792`, where the `actimeo` shorthand sets all four to the same value.

The timeout is not static. The client uses an exponential backoff scheme: it starts at the minimum (e.g., 3 seconds for a regular file) and doubles the cache lifetime each time a revalidation confirms the attributes have not changed, up to the configured maximum. If attributes do change, the timeout resets to the minimum. This adaptive logic lives in `fs/nfs/inode.c:2481-2496`:

```c
if (attr_changed) {
    nfsi->attrtimeo = NFS_MINATTRTIMEO(inode);       /* line 2484 */
} else {
    if (cache_revalidated) {
        nfsi->attrtimeo <<= 1;                        /* line 2492: double */
        if (nfsi->attrtimeo > NFS_MAXATTRTIMEO(inode))
            nfsi->attrtimeo = NFS_MAXATTRTIMEO(inode); /* line 2494: cap */
    }
}
```

The helper macros `NFS_MINATTRTIMEO` and `NFS_MAXATTRTIMEO` (`include/linux/nfs_fs.h:379-389`) select `acregmin`/`acregmax` for regular files and `acdirmin`/`acdirmax` for directories. The actual staleness check happens in `nfs_attribute_timeout()` at `fs/nfs/inode.c:157-162`, which compares the current jiffies against the cached timestamp plus the current `attrtimeo` value.

The trade-off is direct: setting `actimeo=0` forces revalidation on every access (safe but slow), while large values like `actimeo=3600` keep caches for an hour (fast but dangerously stale in multi-client environments). Most production deployments leave the defaults, which provide a reasonable middle ground for typical workloads.

### 4.4 Delegations: Server-Granted Cache Authority

The attribute timeout approach is inherently pessimistic: even if no other client is touching a file, the cache still expires and triggers a revalidation round-trip. NFSv4 introduces delegations to eliminate this waste. A delegation is a promise from the server to a client: "You are the only one accessing this file right now, so your cache is authoritative until I say otherwise."

The analogy is a library with exclusive checkout. When you are the only patron interested in a book, the librarian lets you take it home, mark it up, and keep it as long as you like. But the moment another patron requests the same book, the librarian calls you and asks for it back. Until that recall happens, you have full authority over your copy.

**Client-side structure.** The client represents a delegation with `struct nfs_delegation`, defined in `fs/nfs/delegation.h:16-31`:

```c
struct nfs_delegation {
    struct hlist_node hash;
    struct list_head  super_list;
    const struct cred *cred;
    struct inode      *inode;
    nfs4_stateid      stateid;
    fmode_t           type;           /* FMODE_READ or FMODE_WRITE */
    unsigned long     pagemod_limit;  /* write delegation space limit */
    __u64             change_attr;
    unsigned long     flags;
    refcount_t        refcount;
    spinlock_t        lock;
    ...
};
```

The `type` field distinguishes read delegations (shared, multiple clients can hold one) from write delegations (exclusive, only one client). The `flags` field tracks lifecycle states via the enum at lines 33-41, including `NFS_DELEGATION_RETURNING` (return in progress), `NFS_DELEGATION_REVOKED` (server took it back), and `NFS_DELEGATION_REFERENCED` (recently used, resist reclaim).

**Server-side structure.** The server tracks delegations with `struct nfs4_delegation` in `fs/nfsd/state.h:213-235`:

```c
struct nfs4_delegation {
    struct nfs4_stid        dl_stid;
    struct list_head        dl_perfile;
    struct list_head        dl_perclnt;
    struct list_head        dl_recall_lru;
    u32                     dl_type;
    int                     dl_retries;
    struct nfsd4_callback   dl_recall;    /* CB_RECALL callback state */
    bool                    dl_recalled;
    ...
};
```

The `dl_recall` field is the callback mechanism: when the server needs to reclaim the delegation, it fires a CB_RECALL operation through this structure. The `dl_recall_lru` list tracks recalled delegations awaiting return, and `dl_retries` limits how many times the server will retry a failed recall.

**The grant path.** When a client opens a file and no other client holds a conflicting delegation, the server allocates a delegation via `alloc_init_deleg()` at `fs/nfsd/nfs4state.c:1127`. This function initializes the callback structure (line 1160-1161), sets the delegation type, and links it into the per-client and per-file tracking lists. On the client side, `nfs_inode_set_delegation()` at `fs/nfs/delegation.c:434` installs the received delegation, attaching it to the inode via `rcu_assign_pointer(nfsi->delegation, delegation)` at line 522. From this point on, the client can skip server round-trips for attribute checks: `nfs_attribute_cache_expired()` at `fs/nfs/inode.c:1448` returns 0 immediately when `nfs_have_delegated_attributes()` is true, and `__nfs_revalidate_inode()` at line 1393 short-circuits for directory delegations.

**The recall path.** When a second client requests access to a delegated file, the server triggers a recall. The chain starts in `nfsd_break_deleg_cb()` at `fs/nfsd/nfs4state.c:5498`, which is called from the kernel's lease-breaking infrastructure with `flc_lock` held. This function marks the delegation as recalled (`dp->dl_recalled = true`, line 5508) and calls `nfsd_break_one_deleg()` (line 5523), which queues the CB_RECALL callback via `nfsd4_run_cb(&dp->dl_recall)` at line 5491. The callback preparation in `nfsd4_cb_recall_prepare()` (line 5406) blocks future delegations for the same file handle and adds the delegation to a recall LRU for timeout tracking.

**Client-side recall handling.** When the CB_RECALL arrives at the client, it is processed by `nfs4_callback_recall()` in `fs/nfs/callback_proc.c:87`. This function locates the inode via `nfs_delegation_find_inode()` (line 102) and then calls `nfs_async_inode_return_delegation()` (line 111) to schedule an asynchronous return. The actual return, implemented in `nfs4_inode_return_delegation()` at `fs/nfs/delegation.c:803`, flushes all dirty data with `nfs_wb_all()` (line 815), reclaims open state via `nfs_end_delegation_return()` (line 817), and sends a DELEGRETURN RPC to the server. The entire recall path is asynchronous from the server's perspective: the CB_RECALL returns immediately, and the client returns the delegation in its own time (though the server may revoke it if the client takes too long).

### 4.5 Trade-off Summary

These three mechanisms form a coherence spectrum, and choosing where to operate on it depends on the workload:

**Aggressive attribute caching** (large `actimeo` values, or `nocto`) delivers excellent single-client performance. The client rarely contacts the server, reads come from local page cache, and metadata queries are answered from memory. The cost is staleness risk: in multi-client environments, a client may serve data that was modified by another client seconds or minutes ago. This is appropriate for read-mostly workloads with a single writer, or cases where applications tolerate eventual consistency.

**Delegations** offer the best of both worlds when contention is low. A client holding a write delegation can cache data and metadata indefinitely with no staleness risk, because the server guarantees no one else is touching the file. Performance approaches that of a local filesystem. However, when contention spikes (multiple clients suddenly accessing the same file), the delegation recall path adds latency: the server must issue CB_RECALL, wait for the client to flush dirty data and return the delegation, and only then grant access to the requesting client. Under high contention, the recall overhead can exceed the cost of never having delegated at all.

**Close-to-open semantics** represent the practical middle ground that most NFS deployments rely on. CTO provides a consistency model that is "good enough" for the vast majority of applications: data written by one client becomes visible to others at the next open. The model is simple to reason about and requires no special application changes. Its limitation is that it surprises users who expect POSIX single-copy semantics. Two clients writing to the same file simultaneously without explicit locking may silently lose updates, and a `tail -f` on one client will not see writes from another client until the file is re-opened. Understanding this gap is essential for anyone debugging "stale data" reports in NFS-backed systems.


## 5. Failure Handling & Recovery

### 5.1 Why Failure Recovery Is Hard in NFS

In a local filesystem like ext4, failure is all-or-nothing: when the machine crashes, both the filesystem code and every application using it stop at the same instant. Recovery means replaying a journal against a single, consistent timeline. NFS does not have that luxury. The server, the client, and the network connecting them can each fail independently, and the surviving side has no immediate way to distinguish between the other side being slow, being partitioned away, or being truly dead.

This creates a combinatorial problem. A server crash means all clients must somehow re-establish their state. A client crash means the server is holding locks and open-file state on behalf of a process that no longer exists. A network partition is the hardest case of all: neither side has crashed, but each believes the other might have. Any recovery protocol must handle all three scenarios, and the approaches taken by NFSv3, NFSv4.0, and NFSv4.1 represent fundamentally different points on the complexity-versus-correctness spectrum.

### 5.2 NFSv3: Simplicity Through Statelessness

NFSv3 sidesteps most of the recovery problem by making the protocol nearly stateless. Every READ, WRITE, GETATTR, and LOOKUP carries enough information for the server to execute it from scratch, with no memory of previous requests. If the server crashes, the client simply retries its RPC until the server comes back. There is no state to recover, no lease to renew, and no grace period to observe.

The one concession to reality is the **Duplicate Request Cache** (DRC), sometimes called the replay cache. Even a "stateless" protocol has trouble when the network drops a reply. The client retransmits, and the server executes the operation a second time. For idempotent operations like READ, this is harmless -- reading the same bytes again yields the same answer. But for non-idempotent operations like REMOVE or RENAME, re-execution can be catastrophic: removing a file that a different client has since created under the same name, or getting an ENOENT error on a rename that already succeeded.

The DRC mitigates this by caching recent replies keyed by transaction ID (XID), source address, and procedure number. When a retransmitted request arrives, the server recognizes the duplicate and returns the cached reply instead of re-executing the operation. The implementation lives in `fs/nfsd/nfscache.c`. The cache entry structure `struct nfsd_cacherep` (defined at `fs/nfsd/cache.h`, line 22) stores the XID, a checksum of the call arguments, and the cached reply status or buffer. Each entry's `c_state` field tracks whether a request is in progress (`RC_INPROG`) or done, and `c_timestamp` records when the entry was cached.

The cache is organized as a set of hash buckets (`struct nfsd_drc_bucket`, `fs/nfsd/nfscache.c`, line 32), each containing an RB-tree for fast lookup and an LRU list for eviction. The core lookup function `nfsd_cache_lookup()` (line 466) computes a checksum over the call header, searches the appropriate bucket, and returns either `RC_DOIT` (process normally -- this is a new request) or `RC_REPLY` (return the cached answer). When a request completes, `nfsd_cache_update()` (line 572) stores the reply in the cache entry so future retransmissions get the recorded answer.

The DRC's size is bounded by available memory, scaled by an integer-square-root formula in `nfsd_cache_size_limit()` (line 67), topping out at 256k entries. This means the cache is finite and old entries are evicted. If a client retransmits a request whose DRC entry has already been reclaimed, the server re-executes it -- and for a non-idempotent operation, the result may be wrong. This is the fundamental limitation of the v3 approach: the DRC is a best-effort optimization, not a correctness guarantee.

### 5.3 NFSv4: Leases, Grace Periods, and State Recovery

NFSv4 introduces stateful operations -- opens, locks, and delegations -- and with state comes the obligation to recover it. The protocol's recovery design rests on three interlocking mechanisms: leases, grace periods, and a client-side state machine.

#### Leases: The Heartbeat of Client Liveness

A lease is a time-limited promise. The server grants each client a lease, and the client must periodically renew it by performing operations or sending explicit RENEW calls (v4.0) or SEQUENCE operations (v4.1). If the lease expires without renewal, the server is free to discard all of that client's state -- its opens, locks, and delegations. Think of it like a hotel room: you can keep it as long as you keep checking in at the front desk, but if you miss your checkout window, the hotel gives your room to someone else.

The default lease time is configured in `nfsd4_init_leases_net()` (`fs/nfsd/nfs4state.c`, line 4897), which sets both `nn->nfsd4_lease` and `nn->nfsd4_grace` to 90 seconds. The `nfsd_net` structure in `fs/nfsd/netns.h` (lines 119-120) stores these values per network namespace. The **laundromat** -- a periodic housekeeping thread -- checks for expired state by comparing each client's last-contact timestamp against the lease cutoff. The function `nfs4_laundromat()` (line 6922) computes the cutoff as `ktime_get_boottime_seconds() - nn->nfsd4_lease` and walks several LRU lists: expired clients, recalled delegations, abandoned open owners, and blocked locks.

When a client's lease expires, the laundromat does not immediately destroy the client. Instead, the client transitions through a courtesy-client state machine defined in `fs/nfsd/state.h` (lines 414-418). A client starts as `NFSD4_ACTIVE`, transitions to `NFSD4_COURTESY` when its lease expires but it still holds state (line 6828 of `nfs4state.c`), and finally to `NFSD4_EXPIRABLE` if its state conflicts with another client's needs. This graduated approach avoids unnecessarily destroying state after brief network blips.

#### Server Crash Recovery: The Grace Period

When an NFSv4 server reboots, it has lost all in-memory state: every client's opens, locks, and delegations are gone. But the clients are still alive and still think they hold those resources. The server must give clients a window to re-establish their state before allowing any new state-modifying operations that might conflict.

This window is the **grace period**. It begins in `nfs4_state_start_net()` (`fs/nfsd/nfs4state.c`, line 9056), which calls `locks_start_grace()` (line 9064) and schedules the laundromat to fire after `nfsd4_grace` seconds (line 9073). During grace, the server enforces strict rules: new lock requests are rejected with `nfserr_grace` (line 8370), and only reclaim operations -- where a client re-asserts a lock or open it held before the crash -- are permitted (line 8373: `!locks_in_grace(net) && lock->lk_reclaim` yields `nfserr_no_grace`). This ensures that a client reclaiming its pre-crash locks cannot be blocked by new lock requests from other clients.

The grace period ends when one of two things happens. If the server tracks which clients need to reclaim (using persistent storage in `/var/lib/nfs/v4recovery` -- see `fs/nfsd/nfs4recover.c`, line 73), it can end grace early once all known clients have reclaimed, checked by `clients_still_reclaiming()` (line 6661). Otherwise, the grace period runs for its full duration. The actual end-of-grace logic lives in `nfsd4_end_grace()` (line 6598), which records the grace completion via `nfsd4_record_grace_done()` (calling into `fs/nfsd/nfs4recover.c`, line 1984) and then calls `locks_end_grace()` (line 6622) to allow normal locking to resume.

An important safety property: even after grace ends, the server preserves recovery information. As the comment at line 6607 notes, "if the server goes down again right now, an NFSv4 client will still be allowed to reclaim after it comes back up, even if it hasn't yet had a chance to reclaim state this time."

#### Client Crash: Lease Expiry as Garbage Collection

When a client crashes, the server detects it passively: the client simply stops renewing its lease. After the lease time elapses, the laundromat marks the client as a courtesy client and eventually expires its state. The function `nfs4_get_client_reaplist()` (called at line 6952) walks the client LRU and builds a list of clients whose `cl_time` has passed the lease cutoff. The reaper then calls `expire_client()` (line 2573), which unhashes the client, removes its persistent recovery record, and destroys all associated state.

This design means the server does not need to actively detect client crashes -- time does the work. The courtesy-client mechanism adds a buffer: a client whose lease has technically expired can still be kept around if its state does not conflict with any active client, avoiding unnecessary disruption from transient network issues.

#### Network Partition: The Split-Brain Problem

A network partition is the most treacherous failure mode. The client cannot reach the server, so it cannot renew its lease. The server, seeing no renewals, eventually expires the client's state and may grant conflicting locks or delegations to other clients. When the partition heals, the original client tries to use stateids that the server has already invalidated.

NFSv4 addresses this through **stateid validation**. Every stateful operation carries a stateid -- a token containing a client ID, a state ID, and a generation number (see `stateid_t` in `fs/nfsd/state.h`, lines 55-58). The server validates the stateid on every operation via `check_stateid_generation()` (line 7137). If the client presents a stale stateid -- one from before the server rebooted, or one whose generation is behind -- the server returns `nfserr_old_stateid` or `nfserr_bad_stateid`. This acts as a fencing mechanism: the partitioned client's stale stateids are guaranteed to be rejected, preventing it from unknowingly operating on files whose locks have been reassigned.

#### The Client-Side State Machine

On the client side, recovery is driven by a dedicated kernel thread running `nfs4_state_manager()` (`fs/nfs/nfs4state.c`, line 2516). This function is a loop that tests a series of bit flags (defined in `fs/nfs/nfs4_fs.h`, lines 35-54) representing different recovery states: `NFS4CLNT_PURGE_STATE`, `NFS4CLNT_LEASE_EXPIRED`, `NFS4CLNT_SESSION_RESET`, `NFS4CLNT_RECLAIM_REBOOT`, `NFS4CLNT_RECLAIM_NOGRACE`, and others. Each flag triggers a specific recovery action.

The recovery flow proceeds in priority order. First, if the lease has expired (`NFS4CLNT_LEASE_EXPIRED`, line 2541), the client re-establishes its client ID. Next, if a session reset is needed (`NFS4CLNT_SESSION_RESET`, line 2551), the session is rebuilt. Then reboot-reclaim operations run (`NFS4CLNT_RECLAIM_REBOOT`, line 2593), where the client walks its locally-cached opens and locks and replays them to the server using the reclaim variants of OPEN and LOCK. Finally, if reclaim fails (perhaps because the grace period ended), the client falls through to `NFS4CLNT_RECLAIM_NOGRACE` (line 2618), which attempts to re-acquire state from scratch without the protection of grace-period priority.

The thread is launched by `nfs4_schedule_state_manager()` (line 1142) and runs as `nfs4_run_state_manager()` (line 2679), which loops back into `nfs4_state_manager()` as long as recovery flags remain set. Error handling is cautious: unrecoverable errors like `ENETDOWN` mark the client as failed (line 2664), while transient errors trigger a one-second sleep and retry (line 2670).

### 5.4 NFSv4.1 Sessions: Exactly-Once Semantics

The DRC in NFSv3 and the open/lock stateids in NFSv4.0 each solve part of the duplicate-request problem, but neither provides a complete guarantee. The v3 DRC is finite and entries can be evicted; v4.0 stateids protect state-modifying operations but not the full compound. NFSv4.1 introduces **sessions** with per-slot reply caching that finally delivers exactly-once semantics (EOS) for all operations.

#### Slot Tables: One Slot, One Operation, One Cached Reply

The core idea is simple: a session has a fixed-size table of **slots**, and each slot can hold exactly one outstanding operation at a time. Every request the client sends includes a slot number and a sequence ID. The server tracks the sequence ID for each slot. If the client sends a request with `seqid == slot_seqid + 1`, it is a new request. If it sends `seqid == slot_seqid`, it is a retransmission, and the server returns the cached reply from that slot. Any other combination is an error.

On the server side, the slot structure is `struct nfsd4_slot` (`fs/nfsd/state.h`, line 288). Each slot stores `sl_seqid` (the current sequence number), `sl_status` (the cached reply status), `sl_opcnt` (number of operations in the cached compound), and `sl_data[]` (a flexible array holding the serialized reply). The flags field (`sl_flags`, line 301) uses bit flags including `NFSD4_SLOT_INUSE` (slot is currently processing a request), `NFSD4_SLOT_CACHETHIS` (client requested caching), `NFSD4_SLOT_INITIALIZED` (slot has a valid cached reply), and `NFSD4_SLOT_CACHED` (reply data is stored).

The session itself is `struct nfsd4_session` (`fs/nfsd/state.h`, line 367), which holds an xarray of slots (`se_slots`, line 382), the channel attributes, and a reference to the owning client. Slots are allocated on demand by `nfsd4_alloc_slot()` (`fs/nfsd/nfs4state.c`, line 2022) and stored in the xarray during session creation in `alloc_session()` (line 2042).

#### The SEQUENCE Operation: Replay Detection in Action

Every NFSv4.1 compound must begin with a SEQUENCE operation. The server-side handler `nfsd4_sequence()` (`fs/nfsd/nfs4state.c`, line 4383) performs the critical replay detection. It looks up the session (line 4410), loads the slot from the xarray (line 4427), and calls `check_slot_seqid()` (line 4434).

The function `check_slot_seqid()` (line 3837) is compact but precise. If the slot is in use and the incoming seqid matches, the server returns `nfserr_jukebox` ("try again later") -- the previous request on this slot has not finished yet. If the seqid matches the stored seqid (a retransmission), it returns `nfserr_replay_cache`, signaling that the cached reply should be returned. If the seqid is exactly `slot_seqid + 1`, the request is new and proceeds normally. Any other value yields `nfserr_seq_misordered`.

When a replay is detected, `nfsd4_sequence()` calls `nfsd4_replay_cache_entry()` (line 4447), which reconstructs the reply from the slot's cached data. When a new request completes, `nfsd4_store_cache_entry()` (line 3492) serializes the reply into the slot's `sl_data` buffer. This per-slot caching is deterministic -- unlike the v3 DRC, entries are never evicted due to memory pressure. As long as the session exists, every slot's last reply is preserved.

#### The Client-Side Slot Table

The client maintains its own slot table, defined as `struct nfs4_slot_table` in `fs/nfs/nfs4session.h` (line 39). Each client-side `struct nfs4_slot` (line 21) tracks the slot number (`slot_nr`), the current sequence number (`seq_nr`), and the highest sequence number sent (`seq_nr_highest_sent`). The slot table uses a bitmap (`used_slots`) to track which slots have outstanding RPCs.

When the client needs to send a request, `nfs4_alloc_slot()` (`fs/nfs/nfs4session.c`, line 242) finds the first free slot, marks it as used, and assigns it to the RPC. The slot's `seq_nr` is incremented for each new request and stays the same for retransmissions, which is what enables the server to distinguish new requests from replays. When the reply arrives, `nfs4_free_slot()` (line 83) clears the slot's bit and updates the `highest_used_slotid`, which the server uses to dynamically resize the slot table.

### 5.5 Trade-Off Summary

The three NFS protocol generations represent a clear progression in correctness guarantees, each purchased with additional complexity:

**NFSv3** offers the simplest recovery model: operations are (mostly) idempotent, so clients just retry on failure. The DRC (`nfsd_cache_lookup()` at `fs/nfsd/nfscache.c`, line 466) provides best-effort duplicate suppression, but it is bounded in size and non-idempotent operations like REMOVE remain vulnerable to incorrect re-execution. Recovery from a server crash requires zero protocol machinery -- the client loops until the server answers. The cost is weak correctness: there is no mechanism to guarantee that a retried RENAME does not destroy data.

**NFSv4.0** introduces correct recovery through statefulness. Leases ensure that dead clients' state is eventually cleaned up. The grace period (`nfs4_state_start_net()` at line 9056) gives clients a protected window to reclaim state after a server reboot. Stateid generation checks (`check_stateid_generation()` at line 7137) provide fencing against partitioned clients. But this correctness comes with a complex client-side state machine (`nfs4_state_manager()` at `fs/nfs/nfs4state.c`, line 2516) with over a dozen recovery states, and edge cases around grace-period timing, courtesy clients, and the interaction between lease expiry and network partitions.

**NFSv4.1** achieves the strongest guarantee: exactly-once semantics for all operations, including non-idempotent ones. The per-slot reply cache (`struct nfsd4_slot` at `fs/nfsd/state.h`, line 288; `check_slot_seqid()` at line 3837 of `nfs4state.c`) is deterministic and not subject to eviction. But this requires maintaining session state on both client and server, dynamic slot-table negotiation, and tight coordination between the SEQUENCE operation and every other operation in a compound. The implementation complexity is the highest of the three versions -- the server's `nfsd4_sequence()` handler alone (line 4383) must validate the session, the slot, the sequence ID, and the connection, handling replay detection, connection binding, and slot-table resizing in a single code path.

Each version's recovery model reflects a deliberate engineering choice. NFSv3 chose simplicity and near-zero server-side state, accepting occasional incorrectness as the price. NFSv4.0 chose correctness at the cost of a complex state machine that remains a frequent source of bugs. NFSv4.1 chose completeness -- exactly-once semantics for every operation -- but requires the most sophisticated implementation on both sides of the wire.


## 6. Security & Authentication Models

### 6.1 AUTH_SYS: Trust on a Handshake

The default NFS authentication model, AUTH_SYS (also known as AUTH_UNIX), works like a building where you tell the guard your name and they simply believe you. The client sends the caller's UID, GID, and supplementary groups in cleartext as part of every RPC request. The server receives these numbers and uses them directly for permission checks. There is no cryptographic verification whatsoever -- the server trusts that the client machine is telling the truth about who its users are.

The implementation lives in `net/sunrpc/auth_unix.c`. The `unx_marshal()` function (line 111) shows exactly what goes on the wire: the hostname, UID, GID, and up to 16 supplementary group IDs, all encoded in plain XDR. The verifier is `rpc_auth_null` -- literally empty. The credential operations are defined in the `unix_credops` struct (line 234), where `cr_name` is simply `"AUTH_UNIX"`.

```
// net/sunrpc/auth_unix.c, line 135-136
*p++ = cpu_to_be32(from_kuid_munged(userns, cred->cr_cred->fsuid));
*p++ = cpu_to_be32(from_kgid_munged(userns, cred->cr_cred->fsgid));
```

The `authunix_ops` struct (line 214) registers the flavor as `RPC_AUTH_UNIX`. On the server side, `svcauth_unix_accept()` in `net/sunrpc/svcauth_unix.c` (line 905) decodes these credentials and applies them to the incoming request. The critical weakness is obvious: any user with root access on a client machine can forge any UID/GID and impersonate any user on the server. The server has no way to distinguish a legitimate UID=0 request from a spoofed one.

### 6.2 RPCSEC_GSS and Kerberos: Real Identity Verification

NFSv4 introduced RPCSEC_GSS, which plugs the Generic Security Services API into the RPC layer. In practice, this almost always means Kerberos. Instead of blindly trusting client-asserted UIDs, the server verifies cryptographic tickets issued by a trusted third party (the Kerberos Key Distribution Center). Think of it as the difference between someone telling you their name versus showing a government-issued photo ID.

RPCSEC_GSS offers three graduated levels of protection, defined in `include/linux/sunrpc/auth_gss.h` (line 32):

- **`RPC_GSS_SVC_NONE` (krb5)**: Authentication only. The server knows who you really are, but the data itself travels unprotected. Like showing your ID at the door but then talking in the open.
- **`RPC_GSS_SVC_INTEGRITY` (krb5i)**: Authentication plus integrity. Every message includes a cryptographic checksum (MIC). The server can detect any tampering in transit. Like having your documents notarized -- anyone can read them, but no one can alter them without detection.
- **`RPC_GSS_SVC_PRIVACY` (krb5p)**: Authentication, integrity, and encryption. The entire payload is encrypted. Like putting your notarized documents in a sealed envelope.

The dispatch happens in `gss_wrap_req()` at `net/sunrpc/auth_gss/auth_gss.c` (line 1914). This function inspects `gc_service` and branches: `RPC_GSS_SVC_NONE` calls `rpcauth_wrap_req_encode()` (plain encoding), `RPC_GSS_SVC_INTEGRITY` calls `gss_wrap_req_integ()` (line 1747, adds a MIC), and `RPC_GSS_SVC_PRIVACY` calls `gss_wrap_req_priv()` (line 1838, encrypts the payload). The symmetric `gss_unwrap_resp()` (line 2152) reverses the process on replies.

### 6.3 The Userspace Bridge: gssd and rpc_pipefs

The Linux kernel cannot do Kerberos by itself. Kerberos requires access to keytabs, credential caches, and potentially interactive ticket renewal -- things that live in userspace. The kernel solves this with an upcall mechanism: when it needs a GSS security context, it sends a message up to the `rpc.gssd` daemon and waits for a response.

The bridge is `rpc_pipefs`, a special filesystem (typically mounted at `/var/lib/nfs/rpc_pipefs`). The `gss_pipe` struct in `net/sunrpc/auth_gss/auth_gss.c` (line 78) wraps an `rpc_pipe` that connects to the userspace daemon. The `gss_upcall_msg` struct (line 261) carries the request -- it includes the UID, service name, and a data buffer. When authentication is needed, `gss_setup_upcall()` (line 565) allocates a message and calls `rpc_queue_upcall()` (line 579) to push it onto the pipe. The RPC task then sleeps on a wait queue until `gssd` writes back a security context.

The `gss_auth` struct (line 86) maintains two pipes: `gss_pipe[0]` is named after the mechanism (e.g., "krb5") for backward compatibility with older gssd implementations, and `gss_pipe[1]` is named "gssd" for the newer text-based upcall protocol. If gssd is not running, the code in `gss_create_upcall()` (line 644) detects this via `gssd_running()` and returns `-EACCES` immediately rather than hanging forever.

### 6.4 Trade-offs: Convenience vs. Security

AUTH_SYS and RPCSEC_GSS sit at opposite ends of a practical spectrum:

**AUTH_SYS** requires zero infrastructure. No Kerberos server, no keytabs, no daemon configuration. It works out of the box on any Linux system. This is why it remains the default for NFSv3 and is still widely used. The cost is that security depends entirely on network trust. In an environment where all machines are trusted and the network is isolated, this is a reasonable bargain. On an untrusted network, it is an open door.

**RPCSEC_GSS with Kerberos** provides genuine per-user authentication that does not depend on trusting client machines. But it requires a functioning KDC, proper DNS, time synchronization (Kerberos is notoriously sensitive to clock skew), and the gssd daemon running on every client. This is significant operational overhead. The performance cost is also real and graduated: krb5 adds minimal overhead (just ticket verification), krb5i adds a checksum computation for every RPC message, and krb5p adds full encryption/decryption of every data payload. For large file transfers, the CPU cost of krb5p can be substantial compared to krb5i, which in turn costs more than plain krb5.

The kernel's `rpc_credops` abstraction in `include/linux/sunrpc/auth.h` (line 126) makes this pluggable: `crmarshal` serializes credentials, `crwrap_req` wraps the payload, and `crunwrap_resp` unwraps the reply. AUTH_UNIX's wrap/unwrap are simple pass-throughs (`rpcauth_wrap_req_encode` / `rpcauth_unwrap_resp_decode`), while GSS's versions do the heavy cryptographic lifting. The same RPC machinery handles both transparently.


## 7. The RPC Transport Layer

### 7.1 Why SUNRPC Exists

NFS does not speak directly over TCP or UDP. Between NFS file operations and the network wire sits SUNRPC (also called ONC RPC), a full request/reply framework that handles concerns NFS should not have to think about: matching requests to replies via transaction IDs (XIDs), serializing data into a platform-neutral format (XDR), plugging in authentication, managing transport connections, and retrying failed transmissions. This separation lets NFS focus purely on file semantics while RPC handles the messy realities of network communication.

The high-level RPC client interface lives in `net/sunrpc/clnt.c`. The file header (lines 5-15) describes its role clearly: RPC header generation, credential refresh, TCP connect handling, and retry logic. The design is a finite state machine where each RPC call progresses through well-defined stages, with the ability to back up and retry at any point.

### 7.2 The RPC Request Lifecycle

An RPC call in the Linux kernel is modeled as a state machine driven by function pointers in `task->tk_action`. The stages are declared at the top of `net/sunrpc/clnt.c` (lines 53-67):

1. **`call_start`** (line 1738): Increments counters, selects the transport. Sets the next action to `call_reserve`.
2. **`call_reserve`** (line 1762): Reserves a slot on the transport (flow control). The transport has a finite number of concurrent request slots.
3. **`call_refresh`** (line 64): Refreshes credentials if needed. For AUTH_UNIX this is a no-op; for GSS, it may trigger a userspace upcall to obtain a fresh Kerberos ticket.
4. **`call_encode`** (line 1963): Marshals the RPC header and arguments into XDR format via `rpc_xdr_encode()` (line 1971). Then enqueues the request for transmission and queues it on the receive list for reply matching.
5. **`call_transmit`** (line 2265): Sends the encoded request over the transport via `xprt_transmit()` (line 2281).
6. **`call_status`** / **`call_transmit_status`** (line 2290): Checks for transmission errors. On success, transitions to waiting for the reply.
7. **`call_decode`** (line 2581): Receives the reply, initializes an XDR decode stream (line 2622), parses the RPC header via `rpc_decode_header()`, and then calls `rpcauth_unwrap_resp()` (line 2629) to unwrap and decode the payload.

If anything fails at any stage -- a connection drop, a credential expiration, a timeout -- the state machine simply resets `tk_action` to an earlier stage (often `call_encode`) and retries. This retry logic is what makes NFS resilient over unreliable networks.

### 7.3 XDR: The Serialization Format

XDR (External Data Representation) is the wire format for all SUNRPC data. It provides platform-neutral serialization: all integers are big-endian 32-bit, all data is padded to 4-byte boundaries, and variable-length data (strings, opaque byte arrays) is prefixed with a 32-bit length. This simplicity makes encoding and decoding fast and predictable.

The core `xdr_stream` struct is defined in `include/linux/sunrpc/xdr.h` (line 220):

```c
struct xdr_stream {
    __be32 *p;              /* start of available buffer */
    struct xdr_buf *buf;    /* XDR buffer to read/write */
    __be32 *end;            /* end of available buffer space */
    struct kvec *iov;       /* pointer to the current kvec */
    struct kvec scratch;    /* Scratch buffer */
    struct page **page_ptr; /* pointer to the current page */
    ...
};
```

Encoding uses functions like `xdr_reserve_space()` (line 245) to claim buffer bytes, and `xdr_encode_opaque()` in `net/sunrpc/xdr.c` (line 78) to write length-prefixed variable data. Decoding uses `xdr_inline_decode()` (line 260) to read bytes from the stream. The encode and decode function signatures are typed as `kxdreproc_t` and `kxdrdproc_t` (lines 237-240), forming a clean interface between the RPC layer and each NFS version's specific serialization code (e.g., `fs/nfs/nfs4xdr.c` on the client, `fs/nfsd/nfs4xdr.c` on the server).

### 7.4 Transport Choices: TCP, UDP, and RDMA

The RPC layer abstracts transports behind the `rpc_xprt_ops` interface defined in `include/linux/sunrpc/xprt.h` (line 152). This struct declares operations like `connect()`, `send_request()`, `close()`, and `wait_for_reply_request()`. Any transport that implements these operations can carry RPC traffic. The `xprt_class` struct (line 364) registers transport types by name and provides a `setup()` function to instantiate them.

**UDP** (`net/sunrpc/xprtsock.c`): The original NFS transport. Lower latency for small requests since there is no connection setup overhead. But UDP has an 8KB practical message size limit (due to IP fragmentation issues), no built-in reliability, and no congestion control. The RPC layer must handle retransmissions itself. UDP was adequate for NFSv2's small fixed-size operations but struggles with NFSv3's larger reads/writes.

**TCP** (also in `net/sunrpc/xprtsock.c`): Became the default with NFSv3 and is mandatory for NFSv4. Reliable, handles arbitrarily large payloads through the kernel's TCP stack, and includes congestion control. The trade-off is connection setup latency and slightly higher per-message overhead. For NFSv4's long-lived sessions, the connection setup cost is amortized over many operations.

**RDMA** (`net/sunrpc/xprtrdma/`): For high-performance computing clusters with InfiniBand or RoCE hardware. RDMA enables zero-copy transfers where the NIC reads/writes directly from/to application memory, bypassing the CPU for data movement. This gives the lowest latency and highest throughput, but requires specialized hardware and drivers. The implementation in `net/sunrpc/xprtrdma/transport.c` provides the same `rpc_xprt_ops` interface, making it transparent to the NFS layer above.

The trade-off is clear: UDP is simplest but limited, TCP is reliable and universal, RDMA is fastest but requires infrastructure investment. NFSv4 chose TCP as the baseline because reliability is essential for a stateful protocol -- losing an RPC message in a stateless protocol means a simple retry, but in a stateful protocol it could corrupt session state.

### 7.5 NFSv4 Compound Operations

One of NFSv4's most significant RPC-level innovations is compound operations. Instead of one operation per RPC round-trip (as in NFSv3), NFSv4 batches multiple operations into a single COMPOUND request. Opening a file and reading its first block might require three NFSv3 round-trips (LOOKUP + OPEN + READ), but NFSv4 can bundle PUTFH + OPEN + READ + GETATTR into one.

The server processes compounds in `nfsd4_proc_compound()` at `fs/nfsd/nfs4proc.c` (line 3037). It loops through the operations array:

```c
while (!status && resp->opcnt < args->opcnt) {
    op = &args->ops[resp->opcnt++];
    // ... validate, execute op->opdesc->op_func(rqstp, cstate, &op->u)
}
```

Each operation executes sequentially within the compound, sharing a `nfsd4_compound_state` that carries the "current filehandle" and "saved filehandle" across operations (lines 3043-3044). This is how PUTFH sets the target file and subsequent operations like READ or GETATTR act on it without redundant filehandle arguments.

The trade-off: compounds reduce latency dramatically on high-latency networks (fewer round-trips), but they increase complexity. If the third operation in a five-operation compound fails, the server must report partial success. The server also caps compounds at `NFSD_MAX_OPS_PER_COMPOUND` (line 3090) to prevent abuse, and must pre-calculate response buffer sizes for non-idempotent operations (line 3131) to avoid sending a partial reply that cannot be completed.


## 8. Key Code Paths (Selected Walkthroughs)

### 8.1 Client File Read Path

When a userspace process calls `read()` on an NFS file, the VFS dispatches to `nfs_file_read()` in `fs/nfs/file.c` (line 159). The function's first decision point is whether this is a direct I/O request:

```c
if (iocb->ki_flags & IOCB_DIRECT)
    return nfs_file_direct_read(iocb, to, false);
```

For buffered reads (the common case), it calls `nfs_revalidate_mapping()` (line 177) -- this is the critical cache-coherence check. That function, defined in `fs/nfs/inode.c` (line 1590), calls `nfs_mapping_need_revalidate_inode()` to determine whether the cached data might be stale. If the client holds a read delegation, this check can be satisfied locally without any RPC call. If not, `__nfs_revalidate_inode()` sends a GETATTR to the server to compare the change attribute.

If the cache is valid, `generic_file_read_iter()` (line 179) serves data directly from the page cache -- no network round-trip at all. This is the fast path and the entire reason delegation and caching exist.

If the cache is invalid or the page is not present, the kernel triggers a page fault that eventually calls into `nfs_pageio_init_read()` in `fs/nfs/read.c` (line 64). This sets up the pNFS-aware page I/O descriptor and initiates the actual RPC READ call through the NFS client's RPC machinery. The read completion handler, `nfs_read_completion()` (line 139), processes the reply: it marks pages uptodate, handles short reads (EOF), and zeroes out any unread portions.

On the server side, `nfsd4_read()` in `fs/nfsd/nfs4proc.c` (line 994) validates the stateid (to confirm the client has a valid open), then passes control to the actual read via `nfsd_read()` in `fs/nfsd/vfs.c` (line 1575). This function acquires the file from the server's file cache, then performs either a splice read or an iterator read against the local filesystem -- ultimately calling the same VFS read path that a local process would use.

### 8.2 Client File Write Path

Writes follow a more complex path because of the write-back caching and the COMMIT protocol. `nfs_file_write()` in `fs/nfs/file.c` (line 697) first checks for direct I/O (line 712), then for O_APPEND mode which requires revalidating the file size (line 723). The actual write goes into the page cache via `generic_perform_write()` (line 737) -- the data is not sent to the server at this point. It sits in dirty pages.

The dirty pages are flushed by `nfs_writepages()` in `fs/nfs/write.c` (line 650). This function sets up a page I/O descriptor via `nfs_pageio_init_write()` (line 684) and iterates over dirty folios with `writeback_iter()`, calling `nfs_do_writepage()` for each one. The pages are batched into RPC WRITE requests sized according to the server's `wsize`.

On the server side, `nfsd4_write()` in `fs/nfsd/nfs4proc.c` (line 1321) validates the stateid, then calls `nfsd_vfs_write()` in `fs/nfsd/vfs.c` (line 1425). The server's write stability behavior is controlled by the `stable` parameter (lines 1469-1477): `NFS_FILE_SYNC` triggers synchronous write with `IOCB_DSYNC | IOCB_SYNC`, `NFS_DATA_SYNC` uses just `IOCB_DSYNC`, and `NFS_UNSTABLE` allows the server to acknowledge the write before data reaches persistent storage.

This is where the COMMIT operation becomes essential. When the server accepts an `NFS_UNSTABLE` write, it returns a write verifier -- an opaque token that identifies the server's current boot epoch. The data may still be only in the server's memory. If the server crashes before flushing to disk, that data is lost. The client must call COMMIT to force the server to persist the data. The server's `nfsd4_commit()` at `fs/nfsd/nfs4proc.c` (line 792) calls `nfsd_commit()` which issues an `fsync` on the underlying file.

On the client side, `nfs_commit_inode()` in `fs/nfs/write.c` (line 1915) drives the commit process. When the COMMIT reply returns, `nfs_commit_release_pages()` (line 1797) compares the server's write verifier against the stored verifier for each page. A match means the data survived; a mismatch (line 1837-1838) means the server rebooted, so the page must be re-dirtied and rewritten. This verifier-based mechanism is how NFS detects silent data loss after server restarts.

The write-commit trade-off: unstable writes with deferred COMMIT are significantly faster because the server can batch disk flushes. But they create a window of vulnerability -- data acknowledged to the client may not yet be persistent. The COMMIT protocol closes this window at the cost of an extra round-trip. Applications requiring immediate durability can use O_SYNC, which forces `NFS_FILE_SYNC` writes that bypass this mechanism entirely.

### 8.3 Delegation Grant and Recall

Delegations are granted during the OPEN operation. On the server, `nfs4_open_delegation()` in `fs/nfsd/nfs4state.c` (line 6298) decides whether to issue a delegation. The decision is guarded by several conditions: the callback channel must be functional (`nfsd4_cb_channel_good()`, line 6311), the server must not be in a grace period (line 6327), and the open owner must be confirmed (line 6329). Write delegations are not granted to v4.0 clients (line 6332). If all conditions pass, `nfs4_set_delegation()` (line 6338) creates the delegation state and the stateid is copied into the OPEN reply.

On the client, `nfs4proc.c` handles the delegation in the OPEN response. The function at line 1955 inspects the delegation type and calls `nfs_inode_set_delegation()` in `fs/nfs/delegation.c` (line 434). This allocates an `nfs_delegation` struct, records the stateid and type, and attaches it to the inode via `nfsi->delegation` under the client's lock (line 466). From this point on, the client can serve reads (for read delegations) or both reads and writes (for write delegations) from its local cache without contacting the server.

The recall sequence begins when a conflicting access occurs. When a second client opens the same file, the server's file locking code calls `nfsd_break_deleg_cb()` in `fs/nfsd/nfs4state.c` (line 5499). This function marks the delegation as recalled (`dp->dl_recalled = true`, line 5508) and calls `nfsd_break_one_deleg()` (line 5476), which queues a CB_RECALL callback via `nfsd4_run_cb()` (line 5491). The callback is sent to the client over the backchannel.

On the client, `nfs4_callback_recall()` in `fs/nfs/callback_proc.c` (line 87) handles the CB_RECALL. It locates the inode by filehandle and calls `nfs_async_inode_return_delegation()` in `fs/nfs/delegation.c` (line 1157). This function marks the delegation for return and triggers the state manager via `nfs_delegation_run_state_manager()` (line 1180). The actual return happens in `nfs_end_delegation_return()` (line 550), which first claims any open state associated with the delegation (`nfs_delegation_claim_opens()`, line 569), flushes dirty data if it is a write delegation, and then sends a DELEGRETURN to the server via `nfs_do_return_delegation()` (line 585).

The key trade-off in this path: delegations dramatically improve single-client performance by eliminating round-trips, but they add complexity to multi-client scenarios. When recall is needed, the second client must wait for the first client to flush its data and return the delegation. If the first client is slow or unresponsive, the server must eventually revoke the delegation -- a disruptive operation. The server tracks recall timestamps and uses the laundromat thread to reap delegations that have not been returned within the timeout.


## 9. Summary

NFS confronts the fundamental tension in distributed systems: maintaining the illusion of a single coherent filesystem across multiple independent machines connected by an unreliable network. Every design decision in NFS reflects a pragmatic trade-off between competing goals.

The shift from stateless (NFSv3) to stateful (NFSv4) traded simplicity of failure recovery for the ability to support features like delegations, byte-range locking, and strong session semantics. Caching and delegations trade strict consistency for performance, allowing clients to serve data locally while the protocol ensures that conflicts are detected and resolved. The COMMIT protocol trades immediate durability for write throughput, creating a controlled window where data may not yet be persistent. Security models offer a spectrum from zero-configuration trust (AUTH_SYS) to fully verified identity (RPCSEC_GSS/Kerberos), with each step adding operational complexity and CPU cost.

Failure recovery illustrates the tension most clearly: NFSv3's statelessness made recovery trivial (just retry) but made semantics weak, while NFSv4's lease-based state requires explicit recovery protocols (grace periods, state reclaim) but enables strong guarantees. The RPC layer's transport abstraction allows the same NFS semantics to run over TCP for reliability, UDP for simplicity, or RDMA for raw performance.

NFS is not a theoretically optimal distributed filesystem. It does not provide single-copy serializability, it cannot guarantee bounded staleness under all conditions, and its failure modes can be surprising. But it has been in continuous production use for over 40 years because it makes practical trade-offs that work for real workloads: good-enough consistency, good-enough performance, and good-enough recovery, delivered with an interface that looks like a local filesystem. That pragmatic engineering, reflected in every code path from `nfs_file_read()` to `nfsd_break_deleg_cb()`, is why NFS remains the dominant network filesystem in production environments.
