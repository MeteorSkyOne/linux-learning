# NFS 技术解析：设计哲学与权衡

> 本文基于 Linux 内核源码（`fs/nfs`、`fs/nfsd`、`fs/lockd`、`net/sunrpc`），聚焦 NFS（Network File System）的**设计哲学**与**关键权衡**，而非 API 手册式讲解。从 v2 到 v4.2、从无状态到有状态、从集中到 pNFS，我们将一条线索贯穿 40 年演进。

## 目录

1. 引言：NFS 解决什么问题 & 设计哲学
2. RPC/XDR 基石：SunRPC 与可移植数据编码
3. 文件句柄 (File Handle)：无状态服务器的关键抽象
4. 协议演进：v2 → v3 → v4 的设计范式迁移
5. 缓存与一致性模型
6. 锁：NLM 辅助协议 vs NFSv4 租约一体化
7. 委托 (Delegation) 与回调通道
8. 故障恢复：无状态的幂等 vs 有状态的 grace period
9. pNFS：控制面/数据面分离
10. Linux 内核实现要点
11. 关键权衡总结

---

## 第 1 章 引言：NFS 解决什么问题 & 设计哲学

### 1.1 NFS 的诞生背景与核心使命

网络文件系统（Network File System，NFS）由 Sun Microsystems 在 1984 年推出，是分布式文件系统发展史上的里程碑。它诞生的初心很简单：在局域网（LAN）中，让多台客户端计算机能够以**透明方式**访问服务器上的文件，就像访问本地磁盘一样。"透明"二字是关键——用户和应用程序不需要知道文件存储在远端，VFS（Virtual File System）层会自动处理重定向。

这个设计目标对 1980 年代的意义重大。彼时，企业网络中的文件通常孤立在各个工作站的本地磁盘上，数据共享困难、备份分散、协作低效。NFS 的出现改变了这一局面，让"网络存储"变成了一种标准基础设施。

### 1.2 核心设计哲学：五大支柱

#### 1.2.1 "看起来像本地文件系统" —— VFS 透明性

NFS 的首要哲学是**隐藏网络分布的事实**。Linux 内核通过 VFS 抽象层为上层应用提供统一的文件操作接口，无论你访问的是本地 ext4、NFS 远端挂载点还是其他文件系统，`open()`、`read()`、`write()` 等系统调用的行为看起来完全相同。

这意味着：
- 大部分 POSIX 应用无需改动代码就能跨越本地/远端边界
- 但也带来挑战：网络延迟、丢包、服务器崩溃等不可靠因素必须透明处理，不能暴露给应用层

#### 1.2.2 无状态服务器（Stateless Server）

NFS v2/v3 的革命性设计是**服务器完全无状态**。服务器不维护任何关于客户端连接、打开文件、锁等信息的持久记录。每个请求都是自洽的（self-contained）：客户端在请求中携带**文件句柄**（file handle），这个不透明的字节串唯一标识一个远端文件，服务器根据它直接定位文件并执行操作。

**为什么无状态如此关键？**

- **高可用性**：服务器崩溃重启后，客户端无需重新建立连接、重新打开文件，只需简单地重试请求
- **水平扩展**：无状态意味着请求可以无缝转移到负载均衡器后的不同服务器实例
- **简化协议**：服务器逻辑大幅简化，protocol overhead 远低于有状态系统（如 SMB）

这与后来的 NFS v4 形成对比——v4 为了支持委托、锁等高级特性，引入了有限的服务器状态管理。

#### 1.2.3 幂等操作与重试语义

配合无状态设计，NFS 大量采用**幂等操作**（idempotent operations）：无论执行一次还是多次，结果相同。例如：

- `WRITE` 操作是幂等的：写同一数据块多次 = 写一次
- `SETATTR` 是幂等的：设置属性多次 = 设置一次
- `REMOVE` 虽然看起来像非幂等，但若文件已不存在，返回错误而不是二次删除

这样，当网络丢包或超时时，客户端可以**安全地重试**而不用担心重复执行的副作用。这是无状态服务器能够工作的前提。

#### 1.2.4 RPC over UDP/TCP —— 通用传输抽象

NFS 不创造自己的协议，而是建立在 Sun RPC（Remote Procedure Call）之上。RPC 提供了一个**过程调用的抽象**：语言与架构无关（基于 XDR 编码）；传输灵活（v2/v3 默认 UDP，v4 强制 TCP）；协议演进容易（新版本只需新程序/版本号）。

#### 1.2.5 最小信任假设

NFS 早期设计（v2/v3）对网络和服务器的可靠性要求惊人地低：丢包、乱序、服务器宕机都交由客户端超时重试处理。这种**最小信任**的设计让 NFS 在不可靠的 1980 年代 LAN 上也能工作良好。

### 1.3 设计权衡：与本地 FS 和分布式 FS 的对比

**vs 本地文件系统（ext4）**：NFS 在**可用性和简洁性**上远超 ext4，代价是**一致性和原子性**较弱，适合读多写少的场景（如 HOME 目录共享）。

**vs 分布式文件系统（Ceph/Lustre）**：NFS 更像"共享存储设备"，Ceph/Lustre 是"分布式存储集群"。NFS 适合企业网络、数据中心存储；Ceph 更适合超大规模云基础设施。

### 1.4 本文的讨论脉络

本文从协议基础逐层深入：第 2 章剖析 RPC/XDR 基石；第 3 章聚焦文件句柄；第 4-5 章讲协议演进与缓存模型；第 6-8 章处理锁、委托与故障恢复；第 9-10 章展开 pNFS 与 Linux 内核实现；第 11 章总结权衡。

---

## 第 2 章 RPC/XDR 基石：SunRPC 与可移植数据编码

### 2.1 为什么 NFS 必须构建在 RPC 之上

NFS 的核心操作——打开文件、读取数据、修改属性——本质上都是**远端过程调用**。与本地函数调用不同的是：调用者/被调用方分在不同机器上，参数/返回值需跨网络序列化，且网络不可靠。RPC 为此提供统一抽象，让应用层像调用本地函数那样调用远端服务。这个抽象如此成功，以至于成为了 Unix 生态的标准——不仅 NFS，还有 NIS、RPCBIND 等都构建在 SunRPC 之上。

### 2.2 XDR：跨架构的可移植数据编码

#### 2.2.1 问题：字节序与内存对齐

想象 x86_64 客户端（小端）向 ARM 服务器发送 `0x12345678`。若直接按内存字节序传输，服务器会解释为错误的值。除了字节序，不同架构的 struct 内存布局也可能不同。

**XDR（External Data Representation，RFC 1014）** 就是为解决这些问题而设计——它定义了一种**独立于架构的二进制编码标准**：所有数据以大端字节序编码；每个原始类型或其大小向上对齐到 4 字节的倍数。

#### 2.2.2 XDR 编码的内核实现

Linux 内核的 RPC 实现在 `net/sunrpc/xdr.c` 提供通用函数：

```c
/* net/sunrpc/xdr.c:54 */
__be32 *xdr_encode_opaque_fixed(__be32 *p, const void *ptr, unsigned int nbytes)
{
    if (likely(nbytes != 0)) {
        unsigned int quadlen = XDR_QUADLEN(nbytes);       /* 向上对齐到 4 字节 */
        unsigned int padding = (quadlen << 2) - nbytes;
        if (ptr != NULL)
            memcpy(p, ptr, nbytes);
        if (padding != 0)
            memset((char *)p + nbytes, 0, padding);       /* 填充零 */
        p += quadlen;
    }
    return p;
}
```

这些函数处理字节序转换（`cpu_to_be32`）、4 字节对齐、自动补零——所有让 XDR 跨架构工作的脏活。

#### 2.2.3 XDR vs Protobuf/Thrift

| 特性 | XDR | Protobuf | Thrift |
|------|-----|----------|--------|
| 大小 | 偏大（固定对齐） | 最小（varint） | 中等 |
| 版本兼容性 | 基于位置（脆弱） | 字段号（鲁棒） | 字段号+类型（鲁棒） |
| 历史深度 | 40+ 年 | ~15 年 | ~15 年 |

XDR 的简洁性和悠久历史使其至今仍是 Unix/Linux RPC 的首选。

### 2.3 RPC 传输层：UDP vs TCP 的权衡

**UDP（v2/v3 默认）**：无连接、低开销，但丢包风险高、乱序风险、缺乏流控。
**TCP（v4 强制）**：可靠流、连接复用、自动流控——更适配有状态的 v4 操作。

Linux 的 RPC 框架将传输细节抽象为**传输层操作集**：

```c
/* include/linux/sunrpc/xprt.h */
enum xprt_transport_type {
    XPRT_TRANSPORT_UDP     = IPPROTO_UDP,
    XPRT_TRANSPORT_TCP     = IPPROTO_TCP,
    XPRT_TRANSPORT_RDMA    = 256,         /* 高性能 RDMA */
    XPRT_TRANSPORT_LOCAL   = 257,         /* Unix 域套接字 */
    XPRT_TRANSPORT_TCP_TLS = 258,         /* TLS 加密 TCP */
};
```

### 2.4 Linux 内核 RPC 抽象：三层结构

- **rpc_clnt 层**：定义 RPC 程序号/版本/过程，维护传输，处理认证（见 `net/sunrpc/clnt.c`）
- **rpc_task 层**：单个 RPC 的状态机，`START → RESERVE → ALLOCATE → ENCODE → TRANSMIT → WAIT → DECODE`（`include/linux/sunrpc/sched.h`）
- **rpc_xprt 层**：缓冲区管理（XID 分配、请求队列）、具体传输（UDP socket、TCP 连接）

### 2.5 认证框架：从 AUTH_NULL 到 RPCSEC_GSS

- **AUTH_NULL**（`net/sunrpc/auth_null.c`）：测试用，固定空凭证。
- **AUTH_UNIX**（`net/sunrpc/auth_unix.c`）：包含 uid/gid/hostname；无密钥验证，uid 可伪造。
- **RPCSEC_GSS**（`net/sunrpc/auth_gss/`）：基于 Kerberos，密钥学安全、支持完整性和保密性。

---

## 第 3 章 文件句柄（File Handle）：无状态服务器的关键抽象

### 3.1 问题设定：无状态下的文件引用

在传统有状态文件系统中，`open()` 返回**文件描述符**（FD）。FD 是进程内、状态化的句柄。但 NFS 服务器不能维护打开文件状态——否则崩溃后会丢失。解决方案：**用不透明的字节串代替状态化的 FD**。

### 3.2 File Handle：不透明的稳定标识

文件句柄（file handle，简称 FH）是**服务器生成的、不透明的字节串**，唯一标识一个文件。客户端在每个操作中携带它，服务器据之直接定位文件。

```c
/* include/linux/nfs.h:29 */
#define NFS_MAXFHSIZE  128

struct nfs_fh {
    unsigned short size;
    unsigned char  data[NFS_MAXFHSIZE];
};
```

### 3.3 FH 的典型内容

虽然 FH 对客户端不透明，但服务器内部通常包含：`{ fsid, inode_number, generation_number, [parent_inode, ...] }`。

**FH vs FD 关键差异**：

| 特性 | FD | FH |
|------|----|----|
| 作用域 | 单进程 | 跨会话、跨重启 |
| 有效期 | 进程存活期间 | 直到文件删除 + 代数轮转 |
| 创建者 | 内核（打开时）| 服务器（导出时） |
| 状态 | 维护读写指针、缓冲 | 无状态 |

### 3.4 Generation Number：防止陈旧句柄

长期运行的 FS 上 inode 会被回收和复用。若客户端缓存了旧 FH，新文件分配了同 inode，客户端访问将访问到错误的文件。**解决方案**：每次 inode 分配时递增 generation 号，FH 同时编码 generation。解码时 generation 不匹配则返回 `ESTALE`（errno 116），客户端通过重新 LOOKUP 恢复。

### 3.5 Export：本地 FS 的稳定映射

NFS 服务器不是导出整个磁盘，而是精选目录树。每个导出有唯一 fsid（`fs/nfsd/export.c` 的 `struct svc_expkey`）。导出是一个双映射：路径→fsid/inode（挂载时），fsid/inode→路径（访问时）。

### 3.6 Export Operations：文件系统接口

每个底层 FS 需实现 `export_operations` 接口（`include/linux/exportfs.h`）才能被 NFS 导出：

```c
struct export_operations {
    int (*encode_fh)(struct inode *inode, __u32 *fh, int *max_len,
                     struct inode *parent);
    struct dentry *(*fh_to_dentry)(struct super_block *sb,
                                    struct fid *fh, int fh_len, int fh_type);
    struct dentry *(*fh_to_parent)(struct super_block *sb, ...);
    int (*get_name)(struct dentry *parent, char *name, struct dentry *child);
    struct dentry *(*get_parent)(struct dentry *child);
    int (*commit_metadata)(struct inode *inode);
};
```

ext4 在 `encode_fh()` 中编码 `i_ino` 和 `i_generation`；`fh_to_dentry()` 在解码时严格检查 generation 以检测 ESTALE。

### 3.7 FH 的设计取舍

- **不透明 vs 可解释**：不透明让服务器实现自由、安全，但调试困难、演进受限。
- **固定长（v2 固定 32 字节）vs 可变长（v3/v4 最多 128/255 字节）**：后者灵活但增加协议复杂度。
- **稳定性的代价**：要求底层 FS 支持稳定 inode 编号、可靠 generation、一致的导出配置——procfs/sysfs 等虚拟 FS 不满足，故不适合 export。

---

## 第 4 章 协议演进：v2 → v3 → v4 的设计范式迁移

### 4.1 v2 (1989, RFC 1094)：最小可用的文件协议

18 个基本操作、8 KB 传输上限、32 位文件大小、同步 WRITE（每次都等磁盘）。最关键的选择是**完全无状态**——服务器崩溃后无需恢复客户端状态，代价是无法支持文件锁、强一致写或委托读缓存。参考 `fs/nfs/nfs2xdr.c` 第 36-63 行的编码大小常量。

### 4.2 v3 (1995, RFC 1813)：渐进式性能补丁

保留无状态精神，在三个维度上大幅提升性能：

**1. 大文件与大传输**：64 位文件大小；传输上限从 8 KB 跳到 64 KB。

**2. READDIRPLUS：批量 readdir + getattr**——单个 RPC 同时返回目录项和属性，消除"列目录再逐项 GETATTR"的 RTT 堆积。

**3. 异步 WRITE + COMMIT 两段式**（革命性）：
- **UNSTABLE WRITE**：服务器可缓存在内存中，立即返回 OK，**不等磁盘**。
- **COMMIT**：客户端关闭文件或 fsync 时发送，强制落盘。

```c
/* fs/nfs/write.c */
struct nfs_commit_data *nfs_commitdata_alloc(void);
void nfs_commit_free(struct nfs_commit_data *p);
```

这种两阶段提交让服务器有机会合并多个小写入，吞吐大幅提升。

**4. Weak Cache Consistency (WCC)**：每次修改操作在响应中捎带 pre/post attr。客户端可精确判断"是不是我改的"：pre_op_attr 与本地缓存一致则 post_op_attr 为本次修改结果；否则本地缓存作废。这是无状态协议中实现缓存一致性的典范。

### 4.3 v4 (2003, RFC 3530；4.1 RFC 5661；4.2 RFC 7862)：范式级重写

**1. 协议合并**：NFS 主协议 + MOUNT + NLM + NSM 全部并入一个 TCP 协议（程序号 100003）。一个协议代替四个。

**2. COMPOUND 操作：多步合并一个 RPC**

```c
/* fs/nfs/nfs4xdr.c 第 1031-1048 行 */
static void encode_compound_hdr(struct xdr_stream *xdr,
                 struct rpc_rqst *req, struct compound_hdr *hdr)
{
    hdr->replen = 3 + hdr->taglen;
    encode_string(xdr, hdr->taglen, hdr->tag);
    p = reserve_space(xdr, 8);
    *p++ = cpu_to_be32(hdr->minorversion);
    hdr->nops_p = p;
    *p = cpu_to_be32(hdr->nops);                 /* 操作数 */
}
```

典型组合 `PUTFH + LOOKUP + GETATTR + GETFH + OPEN + READ`——v3 的三次 RTT 变为一次。代价：错误处理更复杂（部分失败的语义）。

**3. 显式状态管理：OPEN/CLOSE 与 clientid/lease**

OPEN 返回 stateid；READ/WRITE 必须带 stateid；CLOSE 显式关闭。每个客户端用 `nfs4_init_clientid` 注册获得 clientid（`fs/nfs/nfs4state.c`），服务器维护 lease（默认 90 秒），客户端须在 lease 过期前续约——否则服务器可撤销其全部状态。

**4. 强制 TCP + RPCSEC_GSS** + **Callback 通道**（反向通知委托撤销）。

### 4.4 v4.1 (RFC 5661)：Sessions 与 EXCHANGE_ID

解决 v4 的 at-most-once 难题：每个 session 有单调递增的 sequence number、服务器维护 slot table 缓存最近结果——重复的请求直接返回缓存结果。这彻底根除了 DRC 的痛点，但状态管理进一步复杂化。

### 4.5 v4.2：服务器端优化

COPY（服务器端文件复制避免网络往返）、ALLOCATE/DEALLOCATE（预分配）、稀疏文件支持。

### 4.6 核心取舍：无状态 vs 有状态，胖协议 vs 瘦协议

| 维度 | v2/v3（无状态） | v4（有状态） |
|------|----------------|--------------|
| 协议复杂性 | 简单，18-40 操作 | 复杂，50+ 操作 + Session + delegation |
| 服务器崩溃恢复 | 0 成本（无状态即无需恢复） | 需 grace period，客户端重新注册状态 |
| 强一致性支持 | 弱（WCC 事后诊断） | 强（delegation + callback） |
| 延迟 | 3-5 RPC 打开-读文件 | 1 个 COMPOUND |

**为什么 COMPOUND 胜出**：文件系统的典型工作流是链式操作（open→stat→read）。瘦协议堆积 RTT；COMPOUND 将其压缩为一次。1ms 网络延迟下，3 RPC 即 3ms 额外延迟，COMPOUND 是 1ms——10 倍差异，对广域网尤其重要。

---

## 第 5 章 缓存与一致性模型

### 5.1 问题背景：分布式缓存的不可能三角

网络 FS 面临根本矛盾：不缓存则不可用；完全缓存则违反单点一致；POSIX 假设单点真实。NFS 的选择是：**牺牲强一致性，换取性能和简单实现**。

### 5.2 Close-to-Open (CTO) 一致性

**保证**：A 关闭文件后，B 重新打开能看到 A 的改动。但 A、B 同时打开期间，缓存可能过期。

```
时间 →
Client-A:   OPEN(W)──WRITE──CLOSE
                               ↓ (flush)
Server:                     权威副本更新
                                     ↓
Client-B:                        OPEN(R)──GETATTR 校验──READ
```

对编辑-保存、编译等串行工作流完全足够；并发写（两个进程同时打开同一文件）则不安全，需显式锁。

### 5.3 属性缓存 (Attribute Cache)

```c
/* fs/nfs/inode.c:157 */
static int nfs_attribute_timeout(struct inode *inode)
{
    struct nfs_inode *nfsi = NFS_I(inode);
    return !time_in_range_open(jiffies,
                   nfsi->read_cache_jiffies,
                   nfsi->read_cache_jiffies + nfsi->attrtimeo);
}
```

TTL 由 `acregmin/acregmax`（普通文件）或 `acdirmin/acdirmax`（目录）控制，默认 3-60 秒。`cache_validity` 位掩码标记哪些属性失效（`NFS_INO_INVALID_MODE`、`_MTIME`、`_SIZE` 等）。

### 5.4 目录项/dcache 再验证

Linux VFS 的 dcache 也被 NFS 使用。`nfs_lookup_revalidate`（`fs/nfs/dir.c`）判断 dentry 是否仍有效：若目录的 change attribute（v4）或 ctime（v3）已变，所有目录项作废，强制重新 LOOKUP。

### 5.5 WCC 的精妙

客户端三重检查：pre_op_attr.mtime 与本地缓存一致 → post_op_attr 为本次修改结果；否则其他客户端修改过，缓存作废。纯无状态协议中的高效一致性检测，WCC 是经典范例。

### 5.6 v4 change attribute：更可靠的版本号

v3 的 mtime 精度是秒级，快速连续修改可能有同 mtime。v4 引入 change attribute——单调递增的 64 位版本号（`fs/nfs/inode.c` 的 `cache_change_attribute`），解决秒级精度不足。

### 5.7 Delegation 之上的一致性（v4）

在持有 write delegation 期间，客户端缓存几乎无限期有效，只有其他客户端访问触发 CB_RECALL 时才需归还。这比 CTO 更强——委托有效期内 A 看到的就是单点真实。

### 5.8 FS-Cache / CacheFiles：持久化缓存

`fs/nfs/fscache.c` 让数据和目录页缓存到本地磁盘，重启后仍有效，极大加速重复访问相同数据集的场景。

### 5.9 脏页与 writeback：UNSTABLE + COMMIT

`nfs_writepages → nfs_pageio_descriptor` 聚合脏页为大 RPC（默认 64KB），先以 UNSTABLE 发送，close/fsync 时发 COMMIT 强制落盘。性能好、支持合并，代价是 COMMIT 失败时数据丢失风险。Direct I/O（`fs/nfs/direct.c`）绕过页缓存，用于 HPC 实时应用。

### 5.10 缓存参数调优：TTL 的权衡

- 长 TTL（如 300s）：命中率高，但陈旧数据风险↑
- 短 TTL（如 1s）：实时性好，但服务器压力↑
- 实务中 30-60s 对大多数应用足够

### 5.11 关键取舍总结

| 选择 | 选项 | 代价 |
|------|------|------|
| CTO vs POSIX 强一致 | CTO | 并发写需显式锁 |
| 属性 TTL 长 vs 短 | 长（性能） | 陈旧数据 |
| Writeback vs Write-through | Writeback | COMMIT 失败风险 |
| Delegation vs 无委托 | 有（v4） | 额外状态 + grace period |

---

## 第 6 章 锁：NLM 辅助协议 vs NFSv4 租约一体化

### 6.1 核心问题：无状态协议遇上有状态锁

NFS v2/v3 是无状态的；POSIX fcntl 锁却要求跟踪 {进程, 文件, 范围, 类型}——两者矛盾催生了两种方案。

### 6.2 v2/v3 方案：NLM + NSM 双协议

**NLM (Network Lock Manager)** 是独立 RPC 程序（100021），维护 `{client_host, file_path, range, owner}`：

```
fs/lockd/svclock.c:
  - struct nlm_block: 被阻塞的锁请求
  - nlmsvc_insert_block(): 插入重试队列
  - nlmsvc_grant_blocked(): 异步回调通知客户端
```

**NSM (Network Status Monitor)**（程序号 100024）监控节点存活：

```
fs/lockd/mon.c:
  - NSMPROC_MON:    注册监控
  - NSMPROC_UNMON:  取消监控
  - NSMPROC_NOTIFY: 服务器变身客户端，被 statd 调用
```

**恢复剧本**：服务器崩溃→重启→进入 30-90s grace period→NSM 通知客户端→客户端发 NLM_LOCK_REC (reclaim)→仅 grace 期内接受。

**问题**：两套独立协议、状态机、认证——fs/lockd/svclock.c 有 1000+ 行仅处理锁状态机。网络分区或回调丢失时，锁一致性难以保证。

### 6.3 v4 方案：租约一体化

NFSv4 把锁完全融入主协议，作为 COMPOUND 操作的一部分：

1. **统一状态模型**（`fs/nfs/nfs4state.c`、`fs/nfsd/nfs4state.c`）：open_owner 持 open_stateid、lock_owner 持 lock_stateid，全绑定到一个租约。
2. **租约机制**：v4.0 用 RENEW 续约；v4.1+ 用 SEQUENCE 作心跳。租约过期未续 → 服务器单方面释放全部状态。
3. **LOCK/LOCKU/LOCKT 操作**（`fs/nfs/nfs4proc.c` 的 `nfs4_proc_lock`）：关联到 open_stateid，可与其他操作原子组合。
4. **客户端状态机**（`fs/nfs/nfs4state.c` 的 `nfs4_state_manager`）：监听 `NFS4ERR_STALE_CLIENTID/EXPIRED/BAD_SESSION`，依次 reset clientid → reclaim open → reclaim lock → reclaim delegation。

**取舍**：
- NLM：解耦简单，但两套协议维护成本高、回调链路脆弱
- v4：语义清晰，单一协议状态机，但实现复杂，需完整恢复逻辑

---

## 第 7 章 委托 (Delegation) 与回调通道

### 7.1 动机：热点文件的性能瓶颈

CTO 机制下访问热点文件会产生 ping-pong 效应——每次访问都要往返服务器。Delegation 让客户端在"无冲突"期间临时独占，跳过验证。

### 7.2 委托的两种类型

**Read Delegation**（`fs/nfs/delegation.c` 的 `nfs_inode_set_delegation`）：服务器保证委托期内"无人写"，客户端可任意缓存、跳过 revalidate——读性能接近本地 FS。

**Write Delegation**：更强保证，无任何他人访问。客户端本地处理 OPEN/CLOSE/write，脏页回写自主决定——单写者性能最接近本地 FS。

### 7.3 回调通道 (Callback Channel)

NFS 基本通信是请求-应答；delegation 要求服务器主动通知客户端归还。

**v4.0**（`fs/nfs/callback.c` 的 `nfs4_callback_up_net`）：客户端在 SETCLIENTID 中声明回调地址；服务器建立独立 TCP 连接反向调用 CB_RECALL。**问题**：NAT/防火墙不友好。

**v4.1：Backchannel over Sessions**：回调通道内联到主连接 session 中——共用一条连接互为 client/server。消除 NAT 穿透问题。

### 7.4 委托的生命周期

```
分配:  OPEN 返回 delegation → nfs_inode_set_delegation() 记录 stateid、版本、凭证
使用:  读跳过 GETATTR；写本地缓存
回收:  服务器发 CB_RECALL
       → nfs4_callback_recall() 启动异步 return
       → 回写脏页（write delegation）
       → 发送 DELEGRETURN
       → 服务器确认
```

### 7.5 服务器侧复杂度

`fs/nfsd/nfs4state.c` 中需追踪：谁持有哪个文件的 delegation（hash 表）、冲突检测（新 OPEN/WRITE 触发 CB_RECALL）、超时后强制回收、客户端掉线后的 delegation 维持。

### 7.6 取舍

| 方面 | 优势 | 代价 |
|------|------|------|
| 性能 | 读接近本地；单写者零往返 | 内存占用 |
| 实现 | 权益授予/回收逻辑清晰 | 回写延长 recall；冲突检测成本 |
| 网络 | v4.1 backchannel 解决 NAT | v4.0 防火墙难穿 |
| 一致性 | 期间内强一致 | 回调丢失时语义模糊 |

---

## 第 8 章 故障恢复：无状态的幂等 vs 有状态的 grace period

### 8.1 v2/v3 的恢复模型：幂等 + 重试

无状态协议天然容错。操作幂等性：LOOKUP/GETATTR 天然；REMOVE 容忍 ENOENT；CREATE 通过 CREATE_EXCLUSIVE 配合 DRC。

**Duplicate Request Cache (DRC)**（`fs/nfsd/cache.c`）：服务器缓存最近请求结果，重复请求直接返回缓存——关键针对非幂等操作。`nfsd_cache_lookup()` 根据 XID + client + RPC 参数 hash。

**局限**：无法表达"保证我上次确实写入了"这样的强语义，应用需自管版本号。

### 8.2 v4 的恢复模型：Grace Period + Reclaim

服务器重启后进入"恢复窗口"，只接受 reclaim，阻止新操作。

```
服务器启动
  ↓
grace_period（默认 90 秒，nn->grace_ended = false）
  ↓
新操作 → 返回 NFS4ERR_GRACE
reclaim 操作 → 验证合法性后接受，恢复状态
  ↓
所有客户端完成 reclaim 或超时
  ↓
nfsd4_end_grace() → grace_ended = true，开始接受新操作
```

### 8.3 Reclaim 合法性验证

服务器必须持久化"崩溃前哪些客户端持有哪些状态"（`fs/nfsd/nfs4recover.c`）：

```c
struct nfsd4_client_tracking_ops {
    int  (*check)(struct nfs4_client *clp);
    void (*create)(struct nfs4_client *clp);
    void (*remove)(struct nfs4_client *clp);
};
```

三种实现：legacy（基于文件系统 `/var/lib/nfs/v4recovery/`）、userland daemon (nfsdcld，通过 `/var/lib/nfs/rpc_pipefs/nfsd/cld`)、in-kernel。

### 8.4 客户端侧恢复（`fs/nfs/nfs4state.c` 的 `nfs4_state_manager`）

```c
nfs4_state_manager(clp) {
    if (NFS4CLNT_LEASE_EXPIRED) {
        nfs4_establish_lease(clp);
        set_bit(NFS4CLNT_RECLAIM_REBOOT);
    }
    if (NFS4CLNT_RECLAIM_REBOOT) {
        nfs4_do_reclaim(clp, reboot_recovery_ops);
        nfs4_state_end_reclaim_reboot(clp);
    }
    if (NFS4CLNT_SESSION_RESET) nfs4_reset_session(clp);
}
```

**分阶段 reclaim**：reclaim OPEN → reclaim LOCK → reclaim DELEGATION。

### 8.5 v4.1 Session 与 EOS (Exactly-Once Semantics)

Client/server 各维护 slot table，RPC 头带 slot_id + sequence number：
- seq < cached_seq：返回缓存响应
- seq == cached_seq：返回缓存响应（重复）
- seq > cached_seq：执行，缓存，更新 seq

EOS 内置——无需 DRC 或 NLM，不依赖幂等。代价：服务器需持久化 slot 状态、内存占用。

### 8.6 三种恢复模型比较

| 维度 | 无状态+幂等 | Grace Period | Session EOS |
|------|-----------|--------------|-------------|
| 实现复杂度 | 简单 | 中（状态机+tracking） | 中（slot 管理） |
| 恢复延迟 | 零 | 长（90s） | 短 |
| 表达力 | 弱 | 强（per reclaim） | 强（per op） |

---

## 第 9 章 pNFS：控制面/数据面分离

### 9.1 动机与诞生

传统 NFS 所有读写走 MDS（Metadata Server），100 客户端抢 1Gbps 网卡 → 性能线性衰减。pNFS (v4.1+) 的核心洞察是**分离控制面和数据面**：元数据仍在 MDS，数据 I/O 直接并行与 DS (Data Server) 交互。`fs/nfs/pnfs.h:204-222` 的 `struct pnfs_layout_hdr` 维护 layout 状态，`plh_stateid` 由服务端颁发。

### 9.2 三型 Layout Driver

对应三个 Linux 目录（`fs/nfs/pnfs.h:128-135`）：

- **File Layout**（`fs/nfs/filelayout/`）：DS 是 NFS 服务器，支持条带化。`nfs4_filelayout_segment` 含 `stripe_type`、`stripe_unit`，客户端据偏移算出目标 DS。
- **Block Layout**（`fs/nfs/blocklayout/`）：DS 是 SAN 块设备（iSCSI/FC），通过 device mapper 聚合。`pnfs_block_layout` 用 RB-tree 管理区间。
- **Flex Files Layout**（`fs/nfs/flexfilelayout/`）：最灵活，DS 可以是任意 NFS 版本，支持多副本镜像。`nfs4_ff_layout_mirror` 保存副本。

### 9.3 控制路径状态机

`LAYOUTGET → IO → LAYOUTCOMMIT → LAYOUTRETURN`：
- **LAYOUTGET**：客户端向 MDS 请求 layout，返回 stripes/blocks 地址映射
- **IO**：`read_pagelist`/`write_pagelist` 回调分发至对应 DS
- **LAYOUTCOMMIT**：写完后客户端向 MDS 上报 last write byte，MDS 更新文件大小
- **LAYOUTRETURN**：归还 layout；可由 MDS 通过 LAYOUTRECALL 被动触发

### 9.4 吞吐量扩展的代价

**优势**：N 个 DS 给出 N 倍带宽。

**复杂度**：
- 多机协调：lease break 时通知所有持 layout 的客户端
- 故障模式多元：MDS 故障 → layout 失效；DS 故障 → 镜像切换或重试；网络分区 → split-brain 风险
- 小文件不受益：LAYOUTGET 往返成本高

### 9.5 pNFS 与 NFSv3 的本质差异

v3 无状态、重试即恢复；pNFS 引入有状态 layout，必须配套显式生命周期——LAYOUTGET 分配 stateid，LAYOUTRETURN 释放，LAYOUTRECALL 强制回收。`pnfs.h:99-111` 定义了 layout 状态机的各种标志（`NFS_LAYOUT_RO_FAILED`、`_RETURN`、`_INVALID_STID`）。

---

## 第 10 章 Linux 内核实现要点

### 10.1 客户端架构总览

- **VFS 层**：`fs/nfs/dir.c`、`fs/nfs/file.c` 提供 `nfs_file_operations`、`nfs_dir_operations`、`nfs_inode_operations`
- **协议层（版本分派）**：`nfs2xdr.c` / `nfs3proc.c` / `nfs4proc.c` 通过 `struct nfs_rpc_ops` 指针运行时分派
- **连接模型**：`struct nfs_client`（每服务器一个）与 `struct nfs_server`（每挂载实例一个），多挂载可共享 client

### 10.2 RPC 子系统（`net/sunrpc/`）

- **rpc_task 状态机**（`include/linux/sunrpc/sched.h:54-100`）：`tk_action` 驱动异步 RPC，workqueue 调度
- **Slot Table**：v4.1 session 的并发控制（`fs/nfs/nfs4session.c`）
- **xprt 层**（`net/sunrpc/xprt.c`）：传输无关
- **NFS over RDMA**（`net/sunrpc/xprtrdma/transport.c`）：RDMA READ/WRITE 卸载到 NIC，HPC 场景关键

### 10.3 服务器架构 (`fs/nfsd/`)

- **线程池**：`fs/nfsd/nfssvc.c`，`/proc/fs/nfsd/threads` 控制线程数
- **svc_xprt → svc_rqst**：阻塞在 `svc_recv()`，调用 `nfs4_dispatch_compound()`
- **export_operations**：底层 FS 必须实现 `encode_fh`/`fh_to_dentry` 才能被 export

### 10.4 客户端写路径

两阶段写：`nfs_writepages()` 聚合 → `nfs_pageio_descriptor` 打包 → UNSTABLE WRITE → COMMIT 落盘。`pnfs_set_layoutcommit()` 标记 pNFS 需要 layoutcommit。Direct I/O（`fs/nfs/direct.c`）通过 `nfs_direct_read_schedule()` 绕过页缓存。

### 10.5 近期发展

- **localio**（`fs/nfs/localio.c`）：客户端与服务端同机时通过 UUID 检测，绕过网络栈直调本地 FS。`nfs_server_is_local()` 决定是否走快速路径。
- **NFS 4.2 扩展**：xattr、SEEK_HOLE/DATA、COPY_FILE_RANGE 服务端拷贝
- **RDMA + TLS**：RDMA 适合局域网高性能；TLS (RFC 9289, `net/sunrpc/auth_tls.c`) 适合跨互联网加密

---

## 第 11 章 关键权衡总结

### 11.1 六大权衡

| 维度 | 一端 | 另一端 | NFS 的选择 |
|------|------|--------|-----------|
| **简单 vs 语义强度** | 无状态 (v2/v3) | 有状态 (v4) | 先简单后强化 |
| **一致性 vs 性能** | 强一致 | 弱一致 + 缓存 | CTO 折中 |
| **通用 vs 专用** | POSIX 兼容 | 分布式原生 | 选 POSIX，代价是妥协 |
| **协议胖瘦** | 单操作 RPC | COMPOUND 批处理 | v4 转向 COMPOUND |
| **数据路径** | 集中 (MDS) | 分布 (DS) | pNFS 分离 |
| **信任模型** | AUTH_UNIX | RPCSEC_GSS / TLS | 可选升级 |

### 11.2 权衡详解

**简单 vs 语义强度**：v2/v3 无状态让部署极简、崩溃恢复 trivial，但不支持共享锁、委托、pNFS。高并发写或需服务端调度的场景应转 Ceph/Lustre。

**一致性 vs 性能**：CTO 让顺序读几乎等同本地 FS，但两客户端同时打开写可能互相看不见。需要秒/毫秒级一致性的数据库（etcd）不应走 NFS。

**通用 vs 专用**：NFS 选 POSIX 兼容换取"零改动跑在上面"的优势。代价：原子 unlink 难、POSIX 权限 vs Windows ACL 冲突、xattr 大小限制。专用协议（S3）放弃 POSIX 换简洁；Ceph 提供 POSIX 兼容但代价更大。

**协议胖瘦**：v4 COMPOUND 减少 RTT，但复杂度增加、小操作反而慢。高延迟网络收益大。

**数据路径集中 vs 分布**：pNFS 给大文件顺序 I/O 线性扩展；小文件反而慢。HPC 是典型受益场景。

**信任模型**：AUTH_UNIX 在可信 LAN 够用；跨互联网必用 TLS/Kerberos。

### 11.3 从 NFS 学到什么

- **幂等 + 重试 > 复杂恢复**：v3 的简洁是它成功的根本。有状态后必须配套显式生命周期（lease/grace period）。
- **引入状态时必配套生命周期**：v4 的 delegation/layout 都有过期与 recall 机制——这比无限期状态安全得多。
- **协议合并比拆分更易演进**：v4 统一了锁、会话、委托、pNFS。NLM 与主协议分离的历史告诉我们，分离的代价在长期演进中会凸显。
- **控制面/数据面分离是扩展性通用药方**：NFS（MDS/DS）、Ceph（monitor/OSD）、Kafka（controller/broker）都遵循这个模式——数据面线性扩展，控制面集中但流量小。

---

## 结语

NFS 40 年的演进是一部"当简单不够用时如何优雅引入复杂度"的教科书。从 v2 的极简无状态、v3 的性能补丁、v4 的范式重写，到 v4.1 的 EOS、v4.2 的服务端优化、pNFS 的数据面分离——每一步都是对"简单 vs 能力"这一根本张力的再平衡。理解这些权衡，不仅能读懂 `fs/nfs/`，更能为任何分布式系统的设计提供参照。
