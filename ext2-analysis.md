# ext2 Filesystem Technical Analysis

---

## 1. Overview (概述)

### What Is ext2?

ext2 (Second Extended Filesystem / 第二扩展文件系统) is a disk-based, block-structured filesystem for Linux that organizes files and directories into fixed-size blocks grouped into block groups, with no journaling layer.

### History and Origin

To understand ext2, you need to trace a short lineage of Linux filesystems:

- **Minix FS (1991)**: The filesystem Linus Torvalds used while building the first Linux kernel. It was borrowed directly from the Minix operating system. It worked, but it was capped at a 64 MB volume size and 14-character filenames — a tight constraint even in 1991.
- **ext (1992)**: The first "Extended Filesystem," written to overcome Minix FS's limits. It raised the volume cap to 2 GB and allowed 255-character filenames. However, it had no separate access/modification timestamps and no support for multiple hard links — it was quickly superseded.
- **ext2 (1993)**: Rémy Card (card@masi.ibp.fr) at the Laboratoire MASI, Université Pierre et Marie Curie (Paris VI), designed ext2 as a clean-room replacement for ext. The copyright headers throughout the source — visible in `fs/ext2/super.c` (line 4–8) and `fs/ext2/ext2.h` (line 2–6) — still carry his name and institution. ext2 brought a solid on-disk layout, per-inode timestamps, block groups for locality, and a design flexible enough that ext3 and ext4 could evolve from it without breaking the on-disk format.

### Core Design Philosophy

ext2's design is guided by four principles:

1. **Simplicity**: The on-disk format is straightforward: a superblock, an array of block group descriptors, and per-group bitmaps plus inode tables. No compression, no journaling, no copy-on-write.
2. **Reliability**: Error states are recorded in the superblock (`EXT2_ERROR_FS` flag in `fs/ext2/ext2.h`, line 359). The filesystem tracks mount counts and last-check times to trigger periodic `e2fsck` runs.
3. **Predictability**: Because there is no journaling, write ordering and behavior are deterministic and easy to reason about. This also means an unclean shutdown can leave the filesystem inconsistent — a deliberate trade-off for simplicity.
4. **No journaling**: ext2 intentionally omits a journal. Every write goes directly to its final on-disk location. Recovery after a crash requires a full `fsck` scan. This is both the filesystem's greatest weakness in production and its greatest strength as a teaching tool — there are no hidden recovery mechanisms to confuse the reader.

The Kconfig description in `fs/ext2/Kconfig` (line 17) states this plainly: *"This code is kept as a simple reference for filesystem developers."*

### Position in the Linux Filesystem Family

```
Minix FS (1991)
    │
    └─► ext (1992)
            │
            └─► ext2 (1993)  ◄── this document
                    │
                    ├─► ext3 (2001) — added journaling (journal 日志)
                    │       │
                    └───────┴─► ext4 (2006) — added extents, large volumes, checksums
```

ext2 occupies the base of this tree. ext3 is fully backward-compatible with ext2: an ext2 filesystem can be mounted as ext3 simply by adding a journal file. ext4 extended the block addressing scheme with "extents" (extent 区段) — contiguous block ranges described by a single descriptor — and lifted the 32-bit block count limit, among many other changes.

### Relationship to ext3 and ext4

The kernel Kconfig note (`fs/ext2/Kconfig`, line 12–14) is direct: *"Ext2 users are advised to use ext4 driver to access their filesystem. The driver is fully compatible, supports filesystems without journal or extents."* In other words, ext4's driver can mount and manage an ext2 volume transparently. The three are variants of the same on-disk format family, distinguished by which optional feature bits are set in the superblock's `s_feature_compat`, `s_feature_incompat`, and `s_feature_ro_compat` fields (defined in `fs/ext2/ext2.h`, lines 452–454).

### Why Study ext2 Today?

Despite being superseded, ext2 remains relevant for several reasons:

- **Pedagogical clarity**: It is the reference implementation called out explicitly in the kernel Kconfig. Every concept — inodes, block groups, bitmaps, indirect blocks — appears in ext2 in its purest, least-obscured form.
- **Embedded and flash storage**: Many firmware images, initramfs archives, and read-only root filesystems on embedded Linux devices are formatted as ext2. No journaling overhead means fewer write cycles on flash.
- **Read-only scenarios**: USB bootable drives, CD-ROM images, and recovery environments frequently use ext2 precisely because its simplicity makes it easy to implement a minimal reader.
- **Foundation for ext4**: Every engineer who wants to understand ext4's extent tree, flex block groups, or metadata checksums will find ext2's clean baseline an essential starting point.

---

## 2. Core Concepts and Terminology (核心概念)

### The Mental Model: A City of Filing Cabinets

Before diving into structures, a useful analogy: imagine a filesystem as a city. The **superblock** is City Hall — it knows the total population (inode count), the total area (block count), and the city's rules. The city is divided into **block groups**, like neighbourhoods, each self-contained with its own local records. Within each neighbourhood, every file gets a numbered **inode** — a filing card that describes the file. The actual content of files is stored in **blocks**, the fixed-size lots of land. **Directory entries** are street signs that point from a human-readable name to an inode number.

### Block (块): The Fundamental Allocation Unit

A block is the smallest unit of I/O and allocation on an ext2 filesystem. Its size is a power of two between 1 KiB and 64 KiB, encoded in the superblock's `s_log_block_size` field as an exponent: `blocksize = 1024 << s_log_block_size`.

From `fs/ext2/ext2.h`:

```c
// ext2.h, lines 177–180
#define EXT2_MIN_BLOCK_SIZE      1024   // 1 KiB — smallest valid block
#define EXT2_MAX_BLOCK_SIZE      65536  // 64 KiB — largest valid block
#define EXT2_MIN_BLOCK_LOG_SIZE    10   // log₂(1024) = 10
#define EXT2_MAX_BLOCK_LOG_SIZE    16   // log₂(65536) = 16
```

In practice, the Linux kernel almost exclusively creates ext2 filesystems with 4 KiB blocks, matching the x86 page size and maximizing I/O efficiency. The mount code (`super.c`, line 992) decodes this as:

```c
blocksize = BLOCK_SIZE << le32_to_cpu(sbi->s_es->s_log_block_size);
//          ^^^^^^^^^^                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
//          1024 (BLOCK_SIZE)         exponent stored on disk (0 = 1K, 1 = 2K, 2 = 4K)
```

Choosing a larger block size reduces per-block overhead and speeds sequential access but wastes space for small files (a 1-byte file consumes an entire block).

### Block Group (块组): Locality Through Grouping

A block group is a contiguous range of blocks on disk, treated as a self-contained mini-filesystem. Every block group contains its own copy of (or reference to) the superblock, a block bitmap, an inode bitmap, an inode table, and data blocks. This grouping keeps a file's inode close to its data, which reduces seek distance on rotational media.

The group descriptor structure that describes each block group is defined in `fs/ext2/ext2.h`, lines 191–201:

```c
struct ext2_group_desc {
    __le32 bg_block_bitmap;      // block # of the block usage bitmap
    __le32 bg_inode_bitmap;      // block # of the inode usage bitmap
    __le32 bg_inode_table;       // block # of the first inode table block
    __le16 bg_free_blocks_count; // free blocks remaining in this group
    __le16 bg_free_inodes_count; // free inodes remaining in this group
    __le16 bg_used_dirs_count;   // number of directories in this group
    __le16 bg_pad;
    __le32 bg_reserved[3];
};
```

The total number of groups in a mounted filesystem is computed at mount time (`super.c`, lines 1113–1115):

```c
sbi->s_groups_count = ((le32_to_cpu(es->s_blocks_count) -
                         le32_to_cpu(es->s_first_data_block) - 1)
                             / EXT2_BLOCKS_PER_GROUP(sb)) + 1;
```

### Superblock (超级块): The Filesystem's Identity Card

The superblock is a 1024-byte structure located 1024 bytes from the start of the device (block 1 on 1 KiB-block filesystems, embedded in block 0 otherwise). It is the single authoritative source of filesystem-wide metadata.

The on-disk superblock is `struct ext2_super_block` (`fs/ext2/ext2.h`, lines 410–480). Key fields:

| Field | Type | Meaning |
|---|---|---|
| `s_inodes_count` | `__le32` | Total inodes in the filesystem |
| `s_blocks_count` | `__le32` | Total blocks in the filesystem |
| `s_free_blocks_count` | `__le32` | Free block count |
| `s_free_inodes_count` | `__le32` | Free inode count |
| `s_log_block_size` | `__le32` | Block size exponent (0=1K, 1=2K, 2=4K) |
| `s_blocks_per_group` | `__le32` | Blocks per block group |
| `s_inodes_per_group` | `__le32` | Inodes per block group |
| `s_magic` | `__le16` | Must equal `0xEF53` (EXT2_SUPER_MAGIC) |
| `s_state` | `__le16` | `EXT2_VALID_FS` or `EXT2_ERROR_FS` |
| `s_rev_level` | `__le32` | `0` = old fixed format, `1` = dynamic |
| `s_inode_size` | `__le16` | Size of each inode (dynamic rev only) |
| `s_feature_compat` | `__le32` | Compatible feature flags |
| `s_feature_incompat` | `__le32` | Incompatible feature flags |
| `s_feature_ro_compat` | `__le32` | Read-only-compatible feature flags |

The magic number `EXT2_SUPER_MAGIC = 0xEF53` is defined in `include/uapi/linux/magic.h` (line 24) and validated at mount time (`super.c`, line 950).

### On-Disk vs. In-Memory Structures

ext2 maintains a strict two-layer structure for its major objects:

```
On-disk (little-endian, packed)          In-memory (native endian, enriched)
─────────────────────────────────        ───────────────────────────────────
struct ext2_super_block  ──────────────► struct ext2_sb_info
  (fs/ext2/ext2.h:410)                    (fs/ext2/ext2.h:72)
  raw __le32 fields                        derived counts, spinlocks,
                                           percpu counters, rb_root

struct ext2_inode        ──────────────► struct ext2_inode_info
  (fs/ext2/ext2.h:290)                    (fs/ext2/ext2.h:631)
  raw __le32/16 fields                     + struct inode vfs_inode
                                           + block alloc info, locks
```

The in-memory types are always accessed through `EXT2_SB(sb)` and `EXT2_I(inode)` respectively. Reading or writing the on-disk form always goes through the buffer cache and involves explicit `le32_to_cpu()` / `cpu_to_le32()` byte-swap calls, ensuring portability across big-endian and little-endian architectures.

### Inode (索引节点): File Metadata Structure

An inode describes everything about a file except its name. Each file, directory, symlink, or device node has exactly one inode. The 15-entry `i_block[]` array is the heart of block addressing:

```c
#define EXT2_NDIR_BLOCKS   12  // i_block[0..11]: direct block pointers
#define EXT2_IND_BLOCK     12  // i_block[12]:    single-indirect pointer
#define EXT2_DIND_BLOCK    13  // i_block[13]:    double-indirect pointer
#define EXT2_TIND_BLOCK    14  // i_block[14]:    triple-indirect pointer
#define EXT2_N_BLOCKS      15  // total entries in i_block[]
```

```
i_block[0..11]  ──► data blocks (direct)
i_block[12]     ──► [ ptr, ptr, ptr, ... ]  ──► data blocks (1 level of indirection)
i_block[13]     ──► [ ptr, ptr, ... ]
                        └──► [ ptr, ptr, ... ]  ──► data blocks (2 levels)
i_block[14]     ──► [ ptr, ... ]
                        └──► [ ptr, ... ]
                                └──► [ ptr, ... ]  ──► data blocks (3 levels)
```

With a 4 KiB block size, each indirect block holds 1024 pointers (`4096 / 4 = 1024`). This structure supports files of up to ~4 TiB theoretically.

### Directory Entry (目录项): Name-to-Inode Mapping

A directory in ext2 is a file whose content is a sequence of variable-length directory entry records. The preferred format is `struct ext2_dir_entry_2` (`fs/ext2/ext2.h`, lines 591–597):

```c
struct ext2_dir_entry_2 {
    __le32 inode;    // inode number (0 = entry is free/deleted)
    __le16 rec_len;  // total length of this record including padding
    __u8   name_len; // byte length of the filename
    __u8   file_type;// DT_REG, DT_DIR, DT_LNK, etc.
    char   name[];   // filename, NOT null-terminated, up to EXT2_NAME_LEN bytes
};
```

Records are 4-byte aligned. The last record in a block is always extended (via `rec_len`) to reach the end of the block, so that deleted entries can be detected by scanning `rec_len` chains.

### Key Constants and Limits

| Constant | Value | Source | Meaning |
|---|---|---|---|
| `EXT2_NAME_LEN` | 255 | `include/linux/ext2_fs.h:23` | Maximum filename length in bytes |
| `EXT2_LINK_MAX` | 32000 | `include/linux/ext2_fs.h:28` | Maximum hard links to one inode |
| `EXT2_MIN_BLOCK_SIZE` | 1024 (1 KiB) | `ext2.h:177` | Smallest valid block size |
| `EXT2_MAX_BLOCK_SIZE` | 65536 (64 KiB) | `ext2.h:178` | Largest valid block size |
| `EXT2_GOOD_OLD_INODE_SIZE` | 128 bytes | `ext2.h:500` | Default inode record size |
| `EXT2_N_BLOCKS` | 15 | `ext2.h:218` | Block pointers per inode |
| `EXT2_NDIR_BLOCKS` | 12 | `ext2.h:214` | Direct block pointers |
| `EXT2_SUPER_MAGIC` | `0xEF53` | `include/uapi/linux/magic.h:24` | On-disk magic number |
| `EXT2_DFL_MAX_MNT_COUNT` | 20 | `ext2.h:390` | fsck trigger after N mounts |

**Maximum file size** is a function of block size and the 32-bit `i_blocks` constraint:

| Block Size | Max File Size | Practical Notes |
|---|---|---|
| 1 KiB | ~16 GiB | `i_blocks` limit binding |
| 2 KiB | ~256 GiB | block tree limit binding |
| 4 KiB | ~2 TiB | `MAX_LFS_FILESIZE` may cap it on 32-bit platforms |

---

## 3. Disk Layout & Architecture (磁盘布局与整体架构)

### 3.1 Why Disk Layout Matters

Before diving into bytes and offsets, consider the analogy of a library. A library without any organizational system — shelves in random order, no catalogue, no sections — technically stores the same books, but finding anything becomes prohibitively slow. ext2's on-disk layout is that organizational system: a careful partitioning of the disk into zones that keeps related data physically close together, makes free-space tracking cheap, and lets the kernel find any file's metadata in a bounded number of disk seeks.

The design predates SSDs. On a rotating hard disk drive (HDD), seeking from one region of the platter to another is the single most expensive operation a filesystem triggers. Every architectural decision in ext2's disk layout, from block groups to bitmap placement, is aimed at minimizing that cost.

### 3.2 Overall Disk Layout

A freshly formatted ext2 partition looks like this:

```
Byte 0                                                               End of disk
+----------+==========================+==========================+==...==+
|  Boot    |      Block Group 0       |      Block Group 1       |       |
|  Block   |                          |                          |  ...  |
| (1024 B) |                          |                          |       |
+----------+==========================+==========================+==...==+
```

The first 1,024 bytes of the partition — the **boot block** (引导块) — are permanently reserved for the system boot loader (e.g., GRUB stage 1). ext2 never reads or writes these bytes. The ext2 superblock immediately follows at byte offset 1024.

**Key formula: number of block groups**

```c
sbi->s_groups_count = ((le32_to_cpu(es->s_blocks_count) -
                        le32_to_cpu(es->s_first_data_block) - 1)
                       / EXT2_BLOCKS_PER_GROUP(sb)) + 1;
```

`s_first_data_block` is 0 for block sizes greater than 1 KB, or 1 for 1 KB blocks — because when the block size equals 1 KB, the superblock occupies block number 1, not block number 0.

### 3.3 Block Group Internal Structure

```
 Block Group N
+---------------+---------------+---------------+---------------+------------------+--------------------+
| Superblock    | Group Desc.   | Block         | Inode         | Inode Table      | Data Blocks        |
| backup        | Table backup  | Bitmap        | Bitmap        | (s_itb_per_group |                    |
| (optional)    | (optional)    | (1 block)     | (1 block)     |  blocks)         |                    |
+---------------+---------------+---------------+---------------+------------------+--------------------+
  ^                               ^               ^               ^
  Only in groups with             Always          Always          Always
  sparse superblock               present         present         present
  copies (0, 1, 3^k,
  5^k, 7^k)
```

Every group always has:
- **Block bitmap** (块位图): 1 block. Each bit represents one block within the group; 1 = allocated, 0 = free.
- **Inode bitmap** (Inode 位图): 1 block. Each bit represents one inode slot; 1 = in use, 0 = free.
- **Inode table** (Inode 表): `s_itb_per_group` consecutive blocks. Calculated at mount time (`super.c` line 1058–1059):

```c
sbi->s_itb_per_group = sbi->s_inodes_per_group /
                        sbi->s_inodes_per_block;
```

The overhead per group is therefore exactly `2 + s_itb_per_group` blocks of fixed metadata, plus optionally the superblock copy and GDT copy.

### 3.4 Full Disk Layout: ASCII Diagram

```
Byte 0                                                               End of disk
+----------+==========================+==========================+==...==+
|  Boot    |      Block Group 0       |      Block Group 1       |       |
|  Block   |                          |                          |  ...  |
| (1024 B) |                          |                          |       |
+----------+==========================+==========================+==...==+

Zoom in on Block Group 0 (primary copies of all metadata):

+----------+----------+----------+----------+----------+----------+
| SuperBlk | GDT      | Block    | Inode    | Inode    | Data     |
| (1 block)| (N blks) | Bitmap   | Bitmap   | Table    | Blocks   |
|  @blk 1  |@blk 2..M |(1 block) |(1 block) |(I blks)  |          |
+----------+----------+----------+----------+----------+----------+
  Primary    Primary    bg_block_  bg_inode_  bg_inode_  Remaining
  superblk   GDT        bitmap     bitmap     table      blocks

Zoom in on Block Group 1 (with sparse_super ON: has backup copies):

+----------+----------+----------+----------+----------+----------+
| SuperBlk | GDT      | Block    | Inode    | Inode    | Data     |
| backup   | backup   | Bitmap   | Bitmap   | Table    | Blocks   |
+----------+----------+----------+----------+----------+----------+

Zoom in on Block Group 2 (with sparse_super ON: NO backups):

+----------+----------+----------+----------+
| Block    | Inode    | Inode    | Data     |
| Bitmap   | Bitmap   | Table    | Blocks   |
| (1 blk)  | (1 blk)  | (I blks) |          |
+----------+----------+----------+----------+
  ^
  Group starts here directly with bitmaps
```

### 3.5 Sparse Superblocks (稀疏超级块)

The **sparse superblock** feature (`EXT2_FEATURE_RO_COMPAT_SPARSE_SUPER`, `ext2.h` line 533) reduces redundancy overhead: backup copies are written only to groups 0, 1, and those groups whose number is an exact power of 3, 5, or 7.

The logic is implemented in `balloc.c`:

```c
// balloc.c lines 1489–1503
static inline int test_root(int a, int b)
{
    int num = b;
    while (a > num)   // multiply b by itself until we reach or pass a
        num *= b;
    return num == a;  // true iff a is a power of b
}

static int ext2_group_sparse(int group)
{
    if (group <= 1)           // groups 0 and 1 always have a copy
        return 1;
    return (test_root(group, 3) || test_root(group, 5) ||
            test_root(group, 7));   // 3,9,27,81... or 5,25,125... or 7,49,343...
}
```

### 3.6 Why Block Groups? The Design Rationale

#### Locality of Reference (局部性原理)

On a rotating disk, the time to read two pieces of data depends almost entirely on how far apart they are on the platter. By keeping the inode table, bitmaps, and data blocks within the same block group, ext2 ensures that reading or writing a file is largely confined to one region of the disk. The comment in `ext2.h` lines 643–648 captures this intent:

```c
/*
 * i_block_group is the number of the block group which contains
 * this file's inode.  Constant across the lifetime of the inode,
 * it is used for making block allocation decisions - we try to
 * place a file's data blocks near its inode block, and new inodes
 * near to their parent directory's inode.
 */
```

#### Block Allocator Enforces Locality

`ext2_find_near()` (`inode.c` lines 275–318) returns a preferred goal block for new allocations using decreasing priority:

1. A block adjacent to the last allocated block for this file.
2. The block holding the indirect block that will point to the new block.
3. A block within the same cylinder group as the inode, coloured by PID:

```c
bg_start = ext2_group_first_block_no(inode->i_sb, ei->i_block_group);
colour   = (current->pid % 16) * (EXT2_BLOCKS_PER_GROUP(inode->i_sb) / 16);
return bg_start + colour;
```

#### Bitmap Blocks Are Small and Fast

A block-sized bitmap can track at most `block_size_in_bits` blocks — exactly `s_blocks_per_group`. For a 4 KB block this is 32,768 blocks per group. Checking or updating free space in a group reads exactly one block (the block bitmap) and one block (the inode bitmap). There is no need to scan the whole disk.

---

## 4. Key Data Structures — Source Level (关键数据结构)

Understanding how ext2 organizes data on disk requires a precise mental model of its in-memory and on-disk structures. Think of it like a database: every table (superblock, group descriptor, inode, directory entry) has a well-defined schema, and the kernel reads, parses, and caches these schemas at mount time.

All structures discussed here live in `fs/ext2/ext2.h` unless otherwise noted.

### 4.1 `ext2_super_block` — The On-Disk Superblock (磁盘超级块)

The superblock is the filesystem's master index card. Every ext2 volume carries exactly one logical superblock (stored at byte offset 1024 from the start of the partition), plus redundant backup copies in selected block groups.

**Struct Definition** (`fs/ext2/ext2.h`, lines 410–480):

```c
struct ext2_super_block {
    __le32  s_inodes_count;       /* Total inode count */
    __le32  s_blocks_count;       /* Total block count */
    __le32  s_r_blocks_count;     /* Reserved blocks (for root) */
    __le32  s_free_blocks_count;  /* Free block count */
    __le32  s_free_inodes_count;  /* Free inode count */
    __le32  s_first_data_block;   /* First data block (0 or 1) */
    __le32  s_log_block_size;     /* log2(block_size) - 10 */
    __le32  s_log_frag_size;      /* log2(fragment_size) - 10 */
    __le32  s_blocks_per_group;   /* Blocks per block group */
    __le32  s_frags_per_group;    /* Fragments per block group */
    __le32  s_inodes_per_group;   /* Inodes per block group */
    __le32  s_mtime;              /* Last mount time (Unix epoch) */
    __le32  s_wtime;              /* Last write time */
    __le16  s_mnt_count;          /* Mount count since last fsck */
    __le16  s_max_mnt_count;      /* Max mounts before forcing fsck */
    __le16  s_magic;              /* Magic signature: 0xEF53 */
    __le16  s_state;              /* FS state: VALID(1) / ERROR(2) */
    __le16  s_errors;             /* Error handling policy */
    ...
    __le32  s_feature_compat;     /* Compatible feature set */
    __le32  s_feature_incompat;   /* Incompatible feature set */
    __le32  s_feature_ro_compat;  /* Read-only compatible features */
    __u8    s_uuid[16];           /* 128-bit volume UUID */
    char    s_volume_name[16];    /* Volume label */
    ...
};
```

**The Three Feature Flag Tiers:**

| Flag Field | Mount blocked if unknown? | Write blocked if unknown? | Example feature |
|---|---|---|---|
| `s_feature_compat` | No | No | `DIR_PREALLOC`, `EXT_ATTR` |
| `s_feature_incompat` | **Yes** | **Yes** | `FILETYPE`, `META_BG` |
| `s_feature_ro_compat` | No | **Yes** | `SPARSE_SUPER`, `LARGE_FILE` |

The logic is checked in `fs/ext2/super.c` lines 971–983:

```c
// Any unknown INCOMPAT bit → refuse to mount entirely
features = EXT2_HAS_INCOMPAT_FEATURE(sb, ~EXT2_FEATURE_INCOMPAT_SUPP);
if (features) { ... goto failed_mount; }

// Unknown RO_COMPAT bit on a writable mount → refuse to mount RW
if (!sb_rdonly(sb) &&
    (features = EXT2_HAS_RO_COMPAT_FEATURE(sb, ~EXT2_FEATURE_RO_COMPAT_SUPP)))
    { ... goto failed_mount; }
```

### 4.2 `ext2_group_desc` — The Block Group Descriptor (块组描述符)

**Struct Definition** (`fs/ext2/ext2.h`, lines 190–201):

```c
struct ext2_group_desc {
    __le32  bg_block_bitmap;       /* Block number of block usage bitmap */
    __le32  bg_inode_bitmap;       /* Block number of inode usage bitmap */
    __le32  bg_inode_table;        /* Block number of first inode table block */
    __le16  bg_free_blocks_count;  /* Free block count in this group */
    __le16  bg_free_inodes_count;  /* Free inode count in this group */
    __le16  bg_used_dirs_count;    /* Directory count (for Orlov allocator) */
    __le16  bg_pad;
    __le32  bg_reserved[3];
};
```

Each descriptor is 32 bytes. On a 4 KB block, a single block holds `4096 / 32 = 128` descriptors. Looking up the descriptor for group `n` is O(1), implemented in `ext2_get_group_desc()` (`balloc.c` lines 39–69).

### 4.3 `ext2_inode` — The On-Disk Inode (磁盘 inode)

The inode stores all metadata **except** the file's name. Inodes are numbered starting from 1, with the first 10 reserved for special purposes (bad-block inode = 1, root directory = 2, etc.).

**Struct Definition** (`fs/ext2/ext2.h`, lines 290–342):

```c
struct ext2_inode {
    __le16  i_mode;         /* File type + POSIX permissions (rwxrwxrwx) */
    __le16  i_uid;          /* Low 16 bits of owner UID */
    __le32  i_size;         /* File size in bytes (low 32 bits) */
    __le32  i_atime;        /* Last access time (Unix epoch) */
    __le32  i_ctime;        /* Inode change time (NOT creation time) */
    __le32  i_mtime;        /* Last data modification time */
    __le32  i_dtime;        /* Deletion time (non-zero if deleted) */
    __le16  i_gid;          /* Low 16 bits of owner GID */
    __le16  i_links_count;  /* Hard link count */
    __le32  i_blocks;       /* Count of 512-byte disk sectors allocated */
    __le32  i_flags;        /* Behavior flags (see EXT2_*_FL macros) */
    union { ... } osd1;     /* OS-dependent field 1 */
    __le32  i_block[EXT2_N_BLOCKS]; /* Block pointer array — 15 entries */
    __le32  i_generation;   /* File version for NFS */
    __le32  i_file_acl;     /* Block with extended attributes (file) */
    __le32  i_dir_acl;      /* High 32 bits of size (for large files) */
    __le32  i_faddr;        /* Fragment address (obsolete) */
    union { ... } osd2;     /* OS-dependent field 2 (uid/gid high bits) */
};
```

**The Block Pointer Scheme: `i_block[15]`**

```
                         ext2_inode.i_block[]
                         ┌─────────────┐
         i_block[ 0] ───►│  data block │
         i_block[ 1] ───►│  data block │
              ...         │    ...      │
         i_block[11] ───►│  data block │   ← 12 direct entries
                         ├─────────────┤
         i_block[12] ──┐
                       │  ┌────────────────┐
                       └─►│ indirect block │──► data block
                          │   [ptr0]       │──► data block
                          │    ...         │──► data block (up to 1024 at 4K)
                          └────────────────┘
                         ├─────────────┤
         i_block[13] ──┐
                       │  ┌────────────────┐    ┌────────────────┐
                       └─►│ dbl-ind block  │───►│ indirect block │──► data
                          │   [ptr0]  ─────┘    │   ...          │
                          │   [ptr1] ──────────►│ indirect block │──► data
                          │    ...              └────────────────┘
                          └────────────────┘
                         ├─────────────┤
         i_block[14] ──► triply indirect (three levels deep)
                         └─────────────┘
```

The function `ext2_block_to_path()` in `fs/ext2/inode.c` (lines 163–203) translates a logical block number within a file into the sequence of offsets through this tree.

### 4.4 `ext2_dir_entry_2` — Directory Entry (目录项)

**Struct Definition** (`fs/ext2/ext2.h`, lines 591–597):

```c
struct ext2_dir_entry_2 {
    __le32  inode;      /* Inode number (0 = deleted/free) */
    __le16  rec_len;    /* Length of this directory entry in bytes */
    __u8    name_len;   /* Length of file name (NOT null-terminated) */
    __u8    file_type;  /* File type code */
    char    name[];     /* Filename (flexible array, up to 255 bytes) */
};
```

The `rec_len` field is the critical link: entries are packed as a variable-length linked list within each block. Deletion does not compact the block — instead, the deleted entry's `inode` field is set to 0, and the previous entry's `rec_len` is extended to absorb the freed space.

```
Block layout example (4 KiB block):

  offset 0:   [inode=2, rec_len=12, name_len=1, type=2, name="."]
  offset 12:  [inode=5, rec_len=16, name_len=2, type=2, name=".."]
  offset 28:  [inode=0, rec_len=20, name_len=4, type=0, name="old_"]  ← deleted
  offset 48:  [inode=17, rec_len=4048, name_len=6, type=1, name="newfile"]
                                ↑
              last entry: rec_len reaches end of block (4096 - 48 = 4048)
```

### 4.5 In-Memory Counterparts: `ext2_sb_info` and `ext2_inode_info`

On-disk structs are designed for compact, portable storage — little-endian integers, no pointers, no locks. Once the kernel reads them into RAM, it annotates them with runtime state.

**`ext2_sb_info`** (`fs/ext2/ext2.h`, lines 71–118) — key additions:

- `s_es`: live pointer into a buffer cache page for the on-disk superblock
- `s_group_desc[]`: array of `buffer_head*` pointers for all GDT blocks
- `s_freeblocks_counter`, `s_freeinodes_counter`, `s_dirs_counter`: per-CPU lockless counters
- `s_rsv_window_root`: red-black tree of block reservation windows
- `s_lock`: spinlock protecting superblock modifications

**`ext2_inode_info`** (`fs/ext2/ext2.h`, lines 631–679) — key additions:

- `i_data[15]`: cached copy of `i_block[]` from on-disk inode
- `i_block_group`: block group this inode belongs to (allocation hint)
- `i_block_alloc_info`: reservation window + last-alloc hints
- `i_dir_start_lookup`: hint for last successful dir search offset
- `truncate_mutex`: serialises truncate vs getblock
- `vfs_inode`: embedded VFS inode (accessed via `container_of`)

**Relationship Diagram:**

```
VFS Layer                ext2 Layer (in-memory)         Disk
---------                ----------------------         ----

super_block              ext2_sb_info
  s_fs_info ──────────►  s_sbh ──────────────────────► superblock block (byte 1024)
                          s_es  ──────────────────────► (ptr into s_sbh->b_data)
                          s_group_desc[] ─────────────► group descriptor table blocks
                          s_freeblocks_counter (percpu)
                          s_rsv_window_root (rbtree)

inode                    ext2_inode_info
  (embedded) ◄────────── vfs_inode  (via container_of)
                          i_data[15] ─────────────────► inode table block
                          i_block_group (hint)
                          i_block_alloc_info
                          truncate_mutex
```

---

## 5. Critical Subsystem Analysis (关键子系统解析)

### 5.1 Block Allocation (块分配 — `balloc.c`)

#### Overview

Every time a file needs a new data block, ext2 must answer one question quickly: which physical block on disk is free, and where should we put it? The design philosophy is straightforward — keep a file's blocks physically close together, close to the inode that owns them, and close to previously allocated blocks. The data structure that makes fast answers possible is a **bitmap** (位图): one bit per block in the group, 0 = free, 1 = used.

#### 5.1.1 Bitmap-Based Allocation

Each block group has a dedicated block bitmap stored at the physical block number recorded in `desc->bg_block_bitmap` (read via `read_block_bitmap()`, `balloc.c:128`). Individual bit operations use atomic helpers to be SMP-safe:

- `ext2_set_bit_atomic()` — claim a block (set bit to 1)
- `ext2_clear_bit_atomic()` — release a block (set bit to 0)
- `ext2_find_next_zero_bit()` — scan for the next free block

A global `percpu_counter s_freeblocks_counter` (`ext2.h:99`) gives a cheap filesystem-wide estimate used by `ext2_has_free_blocks()` (`balloc.c:1158`) to gate any allocation at all.

**`ext2_new_blocks()` — the main entry point** (`balloc.c:1208`):

| Line | What it does |
|------|-------------|
| 1238 | `dquot_alloc_block()` — charge quota before touching the bitmap |
| 1255–1259 | Retrieve the per-inode reservation window if reservation is active |
| 1262 | `ext2_has_free_blocks()` — bail out early if filesystem is full |
| 1273–1275 | Derive the goal's block group from the filesystem-wide `goal` address |
| 1277–1308 | Try goal group first; call `ext2_try_to_allocate_with_rsv()` |
| 1318–1352 | Linear wrap-around scan of remaining groups if the goal group failed |
| 1360–1364 | **Reservation fallback**: drop reservations and retry from scratch |
| 1406–1407 | Update `bg_free_blocks_count` and `s_freeblocks_counter` on success |

#### 5.1.2 Group Selection Policy

The **goal** block is passed in by the caller (ultimately from `ext2_get_blocks_handle()` in `inode.c`). It represents the block that the allocator *wishes* it could have. This goal is translated into a group number:

```c
// balloc.c:1273
group_no = (goal - le32_to_cpu(es->s_first_data_block)) /
            EXT2_BLOCKS_PER_GROUP(sb);
```

The allocator first tries the **goal group**. Only if that fails does it scan other groups in a simple circular walk. There is no complex global policy for block group selection; locality is achieved purely through the goal hint, which `inode.c` derives from the inode's `i_block_group` and the sequential allocation history stored in `ext2_block_alloc_info`.

#### 5.1.3 Reservation Window Mechanism (预留窗口)

**The Problem:** Without reservations, a server creating thousands of small files concurrently will interleave each file's blocks across the disk — every sequential read later becomes a random seek. Reservations pre-claim a contiguous *range* of blocks for each open file.

**Data Structures** (`ext2.h:32–62`):

```c
struct ext2_reserve_window {
    ext2_fsblk_t  _rsv_start;   // first reserved block
    ext2_fsblk_t  _rsv_end;     // last reserved block (inclusive)
};

struct ext2_reserve_window_node {
    struct rb_node              rsv_node;       // red-black tree linkage
    __u32                       rsv_goal_size;  // desired window size (blocks)
    __u32                       rsv_alloc_hit;  // blocks actually allocated in window
    struct ext2_reserve_window  rsv_window;
};
```

All active reservation windows are stored in a single **red-black tree** rooted at `ext2_sb_info.s_rsv_window_root` (`ext2.h:105`), keyed by `rsv_start`. This makes it possible to answer "is block range [A, B] already claimed?" in O(log N) time.

```
s_rsv_window_root (rb_root)
        │
        ├─[0..15]   inode A's window
        ├─[32..47]  inode B's window
        ├─[64..79]  inode C's window
        └─ ...
```

The default window size is **8 blocks** (`EXT2_DEFAULT_RESERVE_BLOCKS`, `ext2.h:135`); the maximum is **1027 blocks** (`EXT2_MAX_RESERVE_BLOCKS`, `ext2.h:137`). **Window growth:** Each time `alloc_new_reservation()` is called, it checks whether the previous window's hit ratio exceeded 50% (`balloc.c:912`). If so, the goal size is doubled — a file writing large amounts of data will naturally grow its reservation window.

#### 5.1.4 The Bitmap Search Algorithm

`ext2_try_to_allocate()` (`balloc.c:667`) performs the actual bitmap bit-claiming. The search for a free bit uses `find_next_usable_block()` (`balloc.c:606`), which applies a **three-tier heuristic**:

1. **Near-goal scan** (`balloc.c:621–627`): Search forward within the next 64-bit-aligned boundary from `grp_goal`. This exploits spatial locality.
2. **Free-byte scan** (`balloc.c:634–639`): Use `memscan()` to find the first zero *byte* in the bitmap — very fast as it maps to `memchr`-style routines.
3. **Linear fallback** (`balloc.c:641–642`): Plain `ext2_find_next_zero_bit()` scan.

Once a free block is located, the allocation loop at `balloc.c:706–714` atomically sets consecutive bits, accumulating as many contiguous blocks as requested.

#### 5.1.5 Block Freeing — `ext2_free_blocks()` (`balloc.c:482`)

1. **Validate the range**: `ext2_data_block_valid()` confirms the blocks don't overlap the superblock.
2. **Handle cross-group ranges**: The `do_more` loop slices at group boundaries.
3. **Atomic bit clearing** (`balloc.c:542–549`): Each bit cleared atomically; a double-free triggers `ext2_error()`.
4. **Update counters**: `bg_free_blocks_count` incremented; `percpu_counter_add()` updates global counter.

### 5.2 Inode Allocation (Inode 分配 — `ialloc.c`)

#### Overview

Inode allocation determines *where in the physical layout* an entire directory subtree lives — a poorly placed inode means reading a directory's files requires seeks across the entire disk. Ext2 implements two distinct placement strategies based on whether the new inode is a directory or a regular file.

#### 5.2.1 Inode Bitmap Management

One bit per inode: 0 = free, 1 = in use. Inode numbers are 1-based and globally unique:

```c
// ialloc.c:135–136
block_group = (ino - 1) / EXT2_INODES_PER_GROUP(sb);
bit         = (ino - 1) % EXT2_INODES_PER_GROUP(sb);
```

#### 5.2.2 The Orlov Allocator (Orlov 分配器) for Directories

The Orlov allocator answers: "which block group should a new directory live in?" The key insight is that **directories are access anchors** — when `ls` is run on a directory, the kernel must read every file's inode in it.

**Tier 1 — Top-Level Directories:** Spread as widely as possible to avoid hot-spots. Starting from a random group (`ialloc.c:279`), accept a group only if it has above-average free inodes and blocks and fewest used directories.

**Tier 2 — Subdirectories:** Place near the parent while respecting per-group limits:

| Threshold | Formula | Purpose |
|-----------|---------|---------|
| `max_dirs` | `ndirs/ngroups + inodes_per_group/16` | Cap directories per group |
| `min_inodes` | `avefreei - inodes_per_group/4` | Require enough inode headroom |
| `min_blocks` | `avefreeb - blocks_per_group/4` | Require enough block headroom |
| `max_debt` | `blocks_per_group / max(blocks_per_dir, 256)` | Limit allocation imbalance |

#### 5.2.3 `find_group_other()` — Regular File Placement (`ialloc.c:359`)

Regular files use a simpler strategy: **stay close to the parent directory**. Three phases:

1. **Try parent's group** directly.
2. **Quadratic probe** outward: step sizes 1, 2, 4, 8, ... (power-of-2 hashing). An ino-based hash offset ensures different directories hash to different starting points.
3. **Linear scan** fallback: accept any group with free inodes.

#### 5.2.4 The Debts Mechanism (债务机制)

The `s_debts[]` array (`ext2.h:98`) tracks allocation imbalance per group:

```c
// ialloc.c:527–536
if (S_ISDIR(mode)) {
    if (sbi->s_debts[group] < 255)
        sbi->s_debts[group]++;      // directory allocated: debt rises
} else {
    if (sbi->s_debts[group])
        sbi->s_debts[group]--;      // file allocated: debt paid down
}
```

A group with high debt is deprioritized by `find_group_orlov()`, preventing any group from becoming a directory hot spot. The debts array is not persisted to disk — it rebuilds from scratch on each mount.

#### 5.2.5 `ext2_new_inode()` — The Main Entry Point (`ialloc.c:419`)

```
ext2_new_inode(dir, mode, qstr)
│
├─ new_inode()                          [allocate VFS inode in memory]
│
├─ if S_ISDIR(mode):
│     if OLDALLOC:  find_group_dir()    [legacy: most free inodes]
│     else:         find_group_orlov()  [modern: Orlov heuristic]
│  else:
│              find_group_other()       [regular file: near parent]
│
├─ for i in 0..s_groups_count:          [wrap-around scan from chosen group]
│     read_inode_bitmap(group)
│     ext2_find_next_zero_bit()         [find a free inode slot]
│     ext2_set_bit_atomic()             [claim it — atomic to handle races]
│
├─ ino = bit + group * INODES_PER_GROUP + 1
│
├─ Update counters: percpu_counter_dec, bg_free_inodes_count--, s_debts[]
├─ Initialise inode fields: i_ino, timestamps, ei->i_block_group = group
├─ insert_inode_locked(), dquot_initialize(), ext2_init_acl()
├─ mark_inode_dirty()
└─ ext2_preread_inode()                [async readahead of inode table block]
```

### 5.3 Inode Read/Write & Block Mapping (Inode 读写与块映射 — `inode.c`)

#### 5.3.1 `ext2_block_to_path()`: Translating a Logical Block Number

`ext2_block_to_path()` (`inode.c`, lines 163–203) converts a flat logical block number into a path through the indirection tree. It does **no I/O** — it is purely arithmetic. The result is an array of up to 4 offsets.

```c
if (i_block < direct_blocks) {
    offsets[n++] = i_block;              // offset IN inode's i_block[]
} else if ((i_block -= direct_blocks) < indirect_blocks) {
    offsets[n++] = EXT2_IND_BLOCK;      // slot 12 in inode
    offsets[n++] = i_block;             // offset inside indirect block
} else if ((i_block -= indirect_blocks) < double_blocks) {
    offsets[n++] = EXT2_DIND_BLOCK;     // slot 13 in inode
    offsets[n++] = i_block >> ptrs_bits; // which single-indirect block
    offsets[n++] = i_block & (ptrs-1);  // offset within that block
} else if (((i_block -= double_blocks) >> (ptrs_bits*2)) < ptrs) {
    offsets[n++] = EXT2_TIND_BLOCK;     // slot 14 in inode
    offsets[n++] = i_block >> (ptrs_bits*2);
    offsets[n++] = (i_block >> ptrs_bits) & (ptrs-1);
    offsets[n++] = i_block & (ptrs-1);
}
```

#### 5.3.2 `ext2_get_branch()`: Walking the Indirection Chain

`ext2_get_branch()` (`inode.c`, lines 234–272) walks the path from the inode outward, reading each intermediate indirect block from disk via `sb_bread()`, filling an array of `Indirect` triples:

```c
typedef struct {
    __le32            *p;   // address of the block-number slot
    __le32             key; // the block number stored there
    struct buffer_head *bh; // buffer holding this indirect block
} Indirect;
```

If any pointer in the chain is zero (unallocated block), traversal stops early. This "partial" pointer is what the allocation path uses.

#### 5.3.3 `ext2_get_block()`: The Central Mapping Function

The full flow:

```
ext2_get_block(inode, iblock, bh_result, create)
    └─► ext2_get_blocks(inode, iblock, maxblocks, ...)
            ├─ ext2_block_to_path()   → compute offsets[], depth
            ├─ ext2_get_branch()      → walk chain, find partial/NULL
            │
            ├─ [chain complete, !partial]
            │     → read contiguous block numbers; return mapping
            │
            └─ [partial != NULL, create=1]
                  ├─ mutex_lock(&ei->truncate_mutex)
                  ├─ ext2_find_goal()       ← pick preferred block #
                  ├─ ext2_blks_to_allocate() ← how many blocks to alloc
                  ├─ ext2_alloc_branch()    ← allocate + zero indirect blocks
                  ├─ ext2_splice_branch()   ← atomically link new chain
                  └─ mutex_unlock()
```

Key design points:

- **Goal-directed allocation**: `ext2_find_goal()` tries to place a new block adjacent to the previously allocated one.
- **Batch allocation**: `ext2_blks_to_allocate()` asks for up to `maxblocks` blocks at once.
- **Atomic splice**: `ext2_splice_branch()` writes the first missing link only after all new blocks are allocated and zeroed. Until that single store, the new blocks are unreachable.

#### 5.3.4 Reading an Inode from Disk: `ext2_iget()`

`ext2_iget()` (`inode.c`, lines 1387–1510) reads the on-disk inode. Locating it is handled by `ext2_get_inode()` (`inode.c`, lines 1314–1355):

```c
block_group = (ino - 1) / EXT2_INODES_PER_GROUP(sb);
gdp = ext2_get_group_desc(sb, block_group, NULL);
offset = ((ino - 1) % EXT2_INODES_PER_GROUP(sb)) * EXT2_INODE_SIZE(sb);
block  = le32_to_cpu(gdp->bg_inode_table) + (offset >> EXT2_BLOCK_SIZE_BITS(sb));
```

The raw on-disk fields are then copied into the VFS `inode` and ext2-private `ext2_inode_info`, including all 15 block pointers (no endian conversion at copy time — byte-swapping is deferred to use time).

#### 5.3.5 Writing an Inode Back: `__ext2_write_inode()`

Mirrors `ext2_iget()` in reverse:
1. Locate the on-disk slot using `ext2_get_inode()`.
2. Zero new inodes if `EXT2_STATE_NEW` is set.
3. Copy all VFS fields back: mode, uid/gid, timestamps, `i_blocks`, block pointers.
4. For large files (> 2 GiB), write `i_size_high` and set `LARGE_FILE` feature flag if needed.
5. `mark_buffer_dirty(bh)`, and `sync_dirty_buffer(bh)` if synchronous writes requested.

### 5.4 Directory Operations (目录操作 — `dir.c`)

#### 5.4.1 Page Cache Integration

All directory data access goes through the page cache. `ext2_get_folio()` (`dir.c`, lines 190–210) calls `read_mapping_folio()`. On first access, `ext2_check_folio()` (`dir.c`, lines 100–180) validates every entry — checking `rec_len`, alignment, and inode numbers.

#### 5.4.2 Linear Directory Search: `ext2_find_entry()`

`ext2_find_entry()` (`dir.c`, lines 343–398) performs a sequential scan — O(n) in the number of entries:

```c
start = ei->i_dir_start_lookup;   // hint: start from the last-found page
n = start;
do {
    kaddr = ext2_get_folio(dir, n, 0, foliop);
    de = (ext2_dirent *) kaddr;
    while ((char *) de <= kaddr) {
        if (ext2_match(namelen, name, de))
            goto found;
        de = ext2_next_entry(de);
    }
    if (++n >= npages) n = 0;
} while (n != start);                // full wrap-around scan
```

The `i_dir_start_lookup` hint remembers the page index of the most recently found entry — repeated accesses to the same subdirectory tend to hit cache on the first page.

#### 5.4.3 Adding Entries: `ext2_add_link()`

`ext2_add_link()` (`dir.c`, lines 477–566) scans for usable space. Three cases:

1. **Deleted slot**: `!de->inode && rec_len >= reclen` — reuse a zeroed-inode entry.
2. **Splittable tail**: existing entry's `rec_len` has enough slack to carve out space for the new entry. The live entry is shrunk to its minimum size; the new entry takes the tail.
3. **New block**: append a new block to the directory.

#### 5.4.4 Deleting Entries: `ext2_delete_entry()`

`ext2_delete_entry()` (`dir.c`, lines 572–613) does **not** physically remove bytes. Instead, the previous entry's `rec_len` is extended to absorb the deleted entry's space, and the deleted entry's `inode` is set to 0:

```c
if (pde)
    pde->rec_len = ext2_rec_len_to_disk(to - from);
dir->inode = 0;  // mark deleted
```

Directory blocks are never compacted. This is invisible to correctness: `ext2_add_link()` reuses zeroed-inode slots, and `ext2_find_entry()` skips them.

### 5.5 Superblock Management (超级块管理 — `super.c`)

#### 5.5.1 Mount Flow: `ext2_fill_super()`

`ext2_fill_super()` (`super.c`, lines 877–1232) is the main mount function:

```
ext2_fill_super()
 1. Allocate ext2_sb_info (sbi), initialise lock/DAX device
 2. sb_min_blocksize() → initial 1 KiB read
 3. Compute logic_sb_block + offset
 4. sb_bread(logic_sb_block) → read raw superblock buffer
 5. Verify es->s_magic == EXT2_SUPER_MAGIC (0xEF53)
 6. ext2_set_options()       → merge parsed + on-disk default mount options
 7. Validate feature flags (incompat / ro_compat)
 8. Compute blocksize from s_log_block_size; re-read at new blocksize
 9. Validate geometry: s_blocks_per_group, s_inodes_per_group, etc.
10. Compute s_groups_count; allocate sbi->s_group_desc[]
11. sb_bread() each group descriptor block; ext2_check_descriptors()
12. Initialise percpu counters (free blocks, free inodes, dirs)
13. Set sb->s_op = &ext2_sops
14. ext2_iget(EXT2_ROOT_INO) → load root inode; d_make_root()
15. ext2_setup_super()       → update s_mnt_count, write superblock
```

#### 5.5.2 Key Mount Options

| Option | Effect |
|---|---|
| `debug` | Print mount stats to kernel log |
| `grpid` / `bsdgroups` | New files inherit parent directory's GID |
| `oldalloc` | Disable Orlov allocator, use legacy allocator |
| `orlov` | Enable Orlov allocator (default) |
| `errors=continue\|remount-ro\|panic` | Action on filesystem error |
| `noreservation` | Disable block reservation window |
| `dax` | Enable DAX for pmem devices |

#### 5.5.3 Unmount and Sync

**`ext2_sync_fs()`** (`super.c`, lines 1306–1325): Clears `EXT2_VALID_FS` in `es->s_state` (marking the fs "dirty" while mounted), refreshes free-space counts, and calls `sync_dirty_buffer()`.

**`ext2_put_super()`** (`super.c`, lines 171–203): At unmount, restores `EXT2_VALID_FS` in `s_state` (marking it "clean"), writes the superblock synchronously, then frees all group descriptor buffers, debts, counters, and the `ext2_sb_info` itself.

The key invariant: `EXT2_VALID_FS` is set only on clean unmount. If a crash occurs while mounted, `e2fsck` will see the cleared flag and perform a full consistency check.

---

## 6. Design Trade-offs & Decisions (设计权衡与决策)

Of all aspects of a filesystem, the most revealing are the decisions its authors chose *not* to make. ext2 is a case study in deliberate restraint: every major design choice opts for the simpler path, accepting well-understood limitations in exchange for predictability, correctness, and ease of implementation.

### 6.1 Simplicity vs. Performance (简洁性 vs. 性能)

#### No Journaling (日志)

The single biggest operational risk in ext2 is its lack of a journal. On a clean unmount, ext2 marks the filesystem as valid (`EXT2_VALID_FS`). After a crash, `e2fsck` must perform a full consistency scan — on a multi-terabyte filesystem, this can take tens of minutes.

Journaling filesystems like ext3 avoid this because the journal acts as a write-ahead log: on recovery, only the journal needs to be replayed — typically a few seconds. The ext3 journal adds roughly 3–5% write overhead under most workloads.

ext2 makes the opposite bet: in the common case (normal unmount), there is nothing to recover and zero journal overhead.

#### No Extents (区段)

ext2 locates file data using indirect block pointer trees. A large file access can require up to four separate I/O operations (three indirects + the data block). Compare this with ext4's extent tree, where a single 12-byte extent descriptor can represent up to 128 MB of contiguous data — orders of magnitude more efficient for large sequential files.

#### No B-tree Directories (B 树目录)

ext2 directories are flat linear lists — O(n) per lookup. ext3 introduced HTree (htree) indexing — a two-level B-tree of filename hashes. For directories with fewer than a few hundred entries — the vast majority in practice — the linear scan is fast enough that it fits entirely in the CPU cache.

### 6.2 Fixed Inode Count (固定 Inode 数量)

Every ext2 filesystem has its total inode count set once at `mkfs` time. There is no mechanism to add more. When `ext2_new_inode()` cannot find a free bit in any group's inode bitmap, it returns `-ENOSPC` — even if gigabytes of free data blocks remain.

**Administrative burden:** By default, `mke2fs` provisions one inode for every 16 KB of disk space. This fails predictably with many small files (inode exhaustion) or large media files (wasted inode table space).

**The upside:** The fixed layout enables the block group design to guarantee that an inode and its data blocks reside on the same platter region. No dynamic allocation overhead and no fragmentation of the inode table itself.

| Filesystem | Inode Model |
|---|---|
| ext2/ext3/ext4 | Fixed count at mkfs; table pre-allocated per group |
| XFS | Inodes allocated on demand from B+tree-managed space |
| Btrfs | Inodes are just items in the B-tree; no separate table |

### 6.3 Block Group Locality vs. Fragmentation (块组局部性 vs. 碎片化)

The locality guarantee degrades as the filesystem fills. When a group's bitmap is nearly full, new allocations spill to distant groups. Over years of use with many small writes, deletions, and re-allocations, the once-clean correspondence between inodes and their data blocks erodes.

ext2 has **no online defragmentation tool**. ext4 addresses this with `e4defrag`. The only remedy for ext2 is a backup-and-restore cycle.

The Orlov allocator mitigates this by distinguishing top-level directories (spread across groups randomly) from subdirectories (kept near parents). The `s_debts[]` array tracks per-group imbalance, preventing hot spots.

### 6.4 Bitmap-based Allocation vs. Tree-based (位图分配 vs. 树结构分配)

ext2 uses per-group bitmaps. Finding a free block is a linear scan optimized with `memscan()` (zero-byte search). For a filesystem up to a few hundred gigabytes, a bitmap scan of any single group fits in a single 4 KB cache line read.

At filesystem sizes of tens of terabytes, the outer group iteration loop becomes expensive under fragmentation. XFS uses B+trees for free space management — O(log n) regardless of fragmentation.

| Approach | Lookup Complexity | Scales to |
|---|---|---|
| ext2 bitmap | O(n/8) per group | ~1 TB comfortably |
| XFS B+tree | O(log n) | PB-scale |
| Btrfs extent tree | O(log n) | Multi-TB |

### 6.5 Reservation Window: What It Solves and Its Limitations

The reservation window pre-claims a contiguous range of blocks for sequential writes, with adaptive sizing (doubles when hit ratio > 50%). But it has three significant limitations:

1. **Random writes**: No benefit — the window is constantly discarded and reallocated.
2. **Fixed minimum size**: Default 8 blocks is too small for large multimedia writes; adaptive doubling is reactive, not proactive.
3. **No multiblock awareness**: Still allocates blocks individually, unlike ext4's multiblock allocator (mballoc) which uses buddy-system bitmaps and per-CPU preallocation pools.

### 6.6 Comparison Table

| Feature | ext2 | ext3 | ext4 | XFS | Btrfs |
|---|---|---|---|---|---|
| **Journaling** | None | Metadata (or full data) | Metadata (or full data) | Metadata only | No journal; COW |
| **Max file size** | 2 TB (4 KB block) | 2 TB | 16 TB (default) | 8 EB | 16 EB |
| **Max volume size** | 32 TB | 32 TB | 1 EB | 8 EB | 16 EB |
| **Directory indexing** | Linear scan O(n) | HTree O(log n) | HTree O(log n) | B+tree O(log n) | B-tree O(log n) |
| **Free space mgmt** | Bitmap per group | Bitmap per group | Bitmap + mballoc buddy | B+tree per AG | Extent tree |
| **Inode allocation** | Fixed at mkfs | Fixed at mkfs | Fixed at mkfs | Dynamic | Dynamic (B-tree) |
| **Online defrag** | None | None | Yes (`e4defrag`) | Yes (`xfs_fsr`) | Partial (balance) |
| **Copy-on-write** | No | No | No | No | Yes |
| **Data checksums** | No | No | Metadata only | Metadata only | Full tree checksums |
| **Snapshot support** | No | No | No | No (LVM-level) | Yes (subvolumes) |
| **Complexity** | Very low (~10K LoC) | Low (~14K LoC) | High (~60K LoC) | Very high (~120K LoC) | Extreme (~200K+ LoC) |

### 6.7 Where ext2 Still Makes Sense Today

Despite being officially deprecated in the kernel Kconfig, ext2 occupies several niches where its properties are strengths:

- **`/boot` partitions**: No journal replay on boot, simpler bootloader code. The risk of crash corruption is bounded and contents are easily regenerated.
- **Embedded / flash-based systems**: No journaling means fewer writes on write-endurance-limited flash. Mounted with `noatime,nodiratime`, each write reaches its final location in a single pass.
- **RAM disks and ephemeral storage**: No journal to initialize, no checkpoint on unmount. Close to ideal for initramfs images and test harnesses.
- **Forensics and education**: Completely static on-disk layout. Deleted files leave inode structures in place. The standard teaching filesystem for OS courses.
- **Read-only media**: Crash safety is moot; linear read performance matches any alternative.

---

## 7. Summary (总结)

### Core Takeaways

ext2's design philosophy is **consistent restraint**: at every decision point, it chooses the mechanism that is easiest to reason about, implement correctly, and verify. This document has traced that philosophy across every layer of the filesystem:

1. **Disk Layout**: The block group design partitions the disk into self-contained neighborhoods, each with its own bitmaps and inode table. This achieves locality of reference on rotational media with zero runtime overhead — the layout is fixed at format time and never rearranged.

2. **Data Structures**: Five core structures (`ext2_super_block`, `ext2_group_desc`, `ext2_inode`, `ext2_dir_entry_2`, plus their in-memory counterparts) form a strict hierarchy. Each is small, packed, and fully documented by the source. The 15-entry indirect block pointer tree is simple enough to fit on a napkin, yet powerful enough to address files up to multiple terabytes.

3. **Block Allocation**: Bitmap scanning with goal-directed heuristics and reservation windows delivers good sequential performance for single-writer workloads. The red-black tree of reservation windows prevents interleaving under concurrent writes. But the O(n) bitmap scan and lack of multiblock allocation limit scalability.

4. **Inode Allocation**: The Orlov allocator is ext2's most sophisticated component — spreading top-level directories across groups while clustering subdirectories near parents, guided by the per-group debts mechanism. This single heuristic has more impact on real-world performance than any other design choice in ext2.

5. **Directory Operations**: Linear scan is O(n) but cache-friendly for small directories (the common case). The variable-length `rec_len` linked list within blocks is trivially correct but prevents efficient indexed lookup at scale.

6. **Trade-offs**: Every major limitation — no journaling, no extents, no B-tree directories, fixed inode count, bitmap allocation — is the cost of simplicity. Each was addressed by a successor (ext3 added journaling, ext4 added extents and mballoc, XFS added B+trees everywhere), at the cost of dramatically increased complexity.

### The Enduring Value of ext2

ext2 is no longer the right choice for most production workloads. But it remains uniquely valuable for three audiences:

- **Students** learning how filesystems work: every concept appears in its purest form, unobscured by journaling recovery paths, extent trees, or copy-on-write semantics.
- **Embedded engineers** building systems where write endurance, boot speed, or code size matter more than crash recovery.
- **Filesystem developers** working on ext4 or other Linux filesystems: ext2 is the baseline from which every subsequent design decision diverges.

At roughly 10,000 lines of kernel C, ext2 fits entirely in a developer's head — a property that no modern production filesystem can claim. That clarity is its most lasting contribution.

### Source File Quick Reference

| File | Primary Responsibility |
|---|---|
| `fs/ext2/ext2.h` | All on-disk and in-memory structure definitions |
| `fs/ext2/super.c` | Mount/unmount, superblock management, option parsing |
| `fs/ext2/balloc.c` | Block allocation/freeing, reservation windows, sparse superblock logic |
| `fs/ext2/ialloc.c` | Inode allocation, Orlov allocator, debts mechanism |
| `fs/ext2/inode.c` | Block mapping (indirect tree), inode read/write |
| `fs/ext2/dir.c` | Directory entry search, insertion, deletion |
| `fs/ext2/namei.c` | VFS name lookup, create, mkdir, link, unlink |
| `fs/ext2/file.c` | File operations, reservation release on close |
| `fs/ext2/acl.c` | POSIX ACL support |
| `fs/ext2/xattr.c` | Extended attribute support |
| `include/linux/ext2_fs.h` | Public constants (EXT2_NAME_LEN, EXT2_LINK_MAX) |
| `include/uapi/linux/magic.h` | EXT2_SUPER_MAGIC (0xEF53) |
