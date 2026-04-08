# ext4 Filesystem: Design & Trade-off Analysis

> A deep dive into ext4's architecture, data structures, and engineering trade-offs, with references to the Linux kernel source tree.

## Table of Contents

- [Chapter 1: Overview & Historical Context](#chapter-1-overview--historical-context)
- [Chapter 2: On-Disk Layout & Core Data Structures](#chapter-2-on-disk-layout--core-data-structures)
- [Chapter 3: Extent-Based Allocation](#chapter-3-extent-based-allocation)
- [Chapter 4: Block Allocation Strategy (mballoc)](#chapter-4-block-allocation-strategy-mballoc)
- [Chapter 5: Journaling Mechanism (JBD2)](#chapter-5-journaling-mechanism-jbd2)
- [Chapter 6: Directory Indexing (HTree)](#chapter-6-directory-indexing-htree)
- [Chapter 7: Reliability & Consistency Features](#chapter-7-reliability--consistency-features)
- [Chapter 8: Design Trade-off Summary & Ecosystem Comparison](#chapter-8-design-trade-off-summary--ecosystem-comparison)

---

## Chapter 1: Overview & Historical Context

### 1.1 What Is ext4?

ext4 (Fourth Extended Filesystem) is the default Linux filesystem for the majority of distributions. It stores your files, directories, and metadata on block devices -- hard drives, SSDs, NVMe, and virtual disks. Think of it as a well-tested library filing system: not the flashiest, but one where every book can always be found, even after an earthquake.

ext4 did not appear from scratch. It is the product of over three decades of incremental evolution, starting from the Minix filesystem that shipped with the very first Linux kernel in 1991. The copyright headers in the source code tell this story directly:

```c
// fs/ext4/ext4.h, lines 1-14
/*
 *  ext4.h
 *
 * Copyright (C) 1992, 1993, 1994, 1995
 * Remy Card (card@masi.ibp.fr)
 * Laboratoire MASI - Institut Blaise Pascal
 * Universite Pierre et Marie Curie (Paris VI)
 *
 *  from
 *
 *  linux/include/linux/minix_fs.h
 *
 *  Copyright (C) 1991, 1992  Linus Torvalds
 */
```

The header literally says "from linux/include/linux/minix_fs.h" -- ext4's data structures trace their ancestry all the way back to Linus Torvalds' original Minix filesystem header.

### 1.2 The Evolution: ext2 -> ext3 -> ext4

The ext family followed a pattern of layering new capabilities onto a proven foundation, much like renovating a building floor by floor rather than demolishing it and starting over.

```
Timeline of the ext filesystem family
======================================

1992        1993        2001            2006        2008
 |           |           |               |           |
 v           v           v               v           v
ext         ext2        ext3            ext4dev     ext4 (stable)
 |           |           |               |           |
 +-- Basic   +-- Stable  +-- Journaling  +-- Extents +-- Production
     FS          on-disk     (jbd)           64-bit      default in
     for         layout      crash           delalloc    most distros
     Linux       bitmaps     recovery        mballoc
                 block
                 groups
```

**ext2 (1993)** established the on-disk layout that survives to this day: a superblock, block group descriptors, inode and block bitmaps, inode tables, and data blocks. It introduced the concept of block groups -- dividing the disk into fixed-size regions to improve locality. ext2 had no journal, so an unclean shutdown meant a full `fsck` scan.

**ext3 (2001)** added exactly one major feature: journaling via JBD (Journaling Block Device). Instead of scanning the entire disk after a crash, ext3 replays a small log of pending operations. The on-disk layout remained identical to ext2; a journal was simply stored as a hidden inode. This meant ext2 filesystems could be upgraded to ext3 in-place, with zero data migration.

**ext4 (2008)** pushed the boundaries further while maintaining the same fundamental block-group architecture. Key additions include:

- **Extents** instead of indirect block mapping (eliminating triple-indirect lookups)
- **48-bit and 64-bit block addressing** (supporting volumes beyond 16 TiB)
- **Delayed allocation** (batching block allocation for better contiguity)
- **Multiblock allocator (mballoc)** (allocating many blocks in one operation)
- **Nanosecond timestamps** with extended epoch (solving the year-2038 problem)
- **Metadata checksums** (crc32c across superblock, inodes, group descriptors, extents)
- **Flexible block groups (flex_bg)** (grouping block group metadata together)
- **Online resize** beyond the original 2^32-block limit

### 1.3 Backwards Compatibility: The Three-in-One Driver

One of ext4's most remarkable design decisions is that the ext4 kernel module registers itself as the handler for **three** filesystem types simultaneously. In `fs/ext4/super.c`, the module initialization function reveals this:

```c
// fs/ext4/super.c, lines 7546-7548
register_as_ext3();      // Register as handler for "ext3" mount type
register_as_ext2();      // Register as handler for "ext2" mount type
err = register_filesystem(&ext4_fs_type);  // Register as "ext4"
```

Each of these is backed by the same ext4 code. When you mount an ext2 or ext3 partition on a modern kernel, it is the ext4 driver that services it. The driver checks which features are present and decides what behavior to enable:

```c
// fs/ext4/super.c, lines 7437-7446
static inline int ext2_feature_set_ok(struct super_block *sb)
{
    if (ext4_has_unknown_ext2_incompat_features(sb))
        return 0;          // Has features ext2 doesn't understand -> reject
    if (sb_rdonly(sb))
        return 1;          // Read-only is always safe
    if (ext4_has_unknown_ext2_ro_compat_features(sb))
        return 0;          // Has RW features ext2 doesn't understand -> reject
    return 1;
}
```

The ext3 check adds one additional requirement -- a journal must be present:

```c
// fs/ext4/super.c, lines 7466-7477
static inline int ext3_feature_set_ok(struct super_block *sb)
{
    if (ext4_has_unknown_ext3_incompat_features(sb))
        return 0;
    if (!ext4_has_feature_journal(sb))
        return 0;          // ext3 requires a journal; ext2 does not
    if (sb_rdonly(sb))
        return 1;
    if (ext4_has_unknown_ext3_ro_compat_features(sb))
        return 0;
    return 1;
}
```

This three-in-one design means the entire ext2/ext3/ext4 family is maintained as a single codebase -- roughly 68,000 lines across 50 source files in `fs/ext4/`.

### 1.4 The Feature Flag Architecture

The mechanism that enables this cross-generational compatibility is a three-tiered feature flag system stored in the superblock. Each flag falls into one of three categories:

```c
// fs/ext4/ext4.h, lines 1374-1376
__le32  s_feature_compat;      /* compatible feature set */
__le32  s_feature_incompat;    /* incompatible feature set */
__le32  s_feature_ro_compat;   /* readonly-compatible feature set */
```

The rules are simple and elegant:

| Flag Type | Unknown bit set? | Mount read-write? | Mount read-only? |
|-----------|-----------------|-------------------|-------------------|
| `COMPAT`  | Yes | Allowed | Allowed |
| `RO_COMPAT` | Yes | **Refused** | Allowed |
| `INCOMPAT` | Yes | **Refused** | **Refused** |

Think of it like a building code system:
- **COMPAT** flags are cosmetic renovations -- any inspector can walk through safely
- **RO_COMPAT** flags are structural changes -- visitors can look but must not touch
- **INCOMPAT** flags are fundamental redesigns -- you cannot even enter without understanding them

The source code defines which features each filesystem generation understands:

```c
// fs/ext4/ext4.h, lines 2229-2242
// ext2 understands only the basics
#define EXT2_FEATURE_COMPAT_SUPP    EXT4_FEATURE_COMPAT_EXT_ATTR
#define EXT2_FEATURE_INCOMPAT_SUPP  (EXT4_FEATURE_INCOMPAT_FILETYPE| \
                                     EXT4_FEATURE_INCOMPAT_META_BG)

// ext3 adds journal recovery
#define EXT3_FEATURE_INCOMPAT_SUPP  (EXT4_FEATURE_INCOMPAT_FILETYPE| \
                                     EXT4_FEATURE_INCOMPAT_RECOVER| \
                                     EXT4_FEATURE_INCOMPAT_META_BG)

// ext4 supports the full set: extents, 64-bit, flex_bg, encryption, ...
#define EXT4_FEATURE_INCOMPAT_SUPP  (EXT4_FEATURE_INCOMPAT_FILETYPE| \
                                     EXT4_FEATURE_INCOMPAT_RECOVER| \
                                     EXT4_FEATURE_INCOMPAT_META_BG| \
                                     EXT4_FEATURE_INCOMPAT_EXTENTS| \
                                     EXT4_FEATURE_INCOMPAT_64BIT| \
                                     EXT4_FEATURE_INCOMPAT_FLEX_BG| \
                                     /* ... 7 more flags ... */     \
                                     EXT4_FEATURE_INCOMPAT_LARGEDIR)
```

### 1.5 The Revision System

Below the feature flags sits an even more fundamental compatibility knob -- the revision level:

```c
// fs/ext4/ext4.h, lines 2058-2063
#define EXT4_GOOD_OLD_REV    0    /* The good old (original) format */
#define EXT4_DYNAMIC_REV     1    /* V2 format w/ dynamic inode sizes */

#define EXT4_GOOD_OLD_INODE_SIZE 128
```

Revision 0 (`GOOD_OLD_REV`) is the original ext2 format with fixed 128-byte inodes. Revision 1 (`DYNAMIC_REV`) introduced variable inode sizes and the feature flag fields themselves. All modern ext4 filesystems use revision 1.

### 1.6 Design Trade-off: Incremental Evolution vs. Radical Redesign

ext4 embodies a deliberate engineering philosophy: **evolve the proven rather than reinvent from scratch**. This is the opposite approach from btrfs and ZFS, which started from blank sheets of paper.

**The ext4 approach (incremental evolution):**

- The superblock layout at offset 0x00 is still recognizable from ext2 circa 1993
- New features are added by flipping feature flag bits, not by changing the disk format
- The inode grew from 128 bytes to 256 bytes by appending fields (`i_extra_isize`), never by rearranging existing ones
- The block mapping went from indirect blocks to extent trees, but the 60-byte `i_block[15]` array in the inode was simply reinterpreted rather than relocated

**The btrfs/ZFS approach (clean-slate design):**

- Copy-on-write (COW) from the ground up -- never overwrite data in place
- Built-in RAID, compression, deduplication, and snapshots as first-class concepts
- B-tree-based metadata for everything (no bitmap allocators)
- Checksums on both data and metadata by design, not retrofitted

The trade-offs are real and measurable:

| Dimension | ext4 (Incremental) | btrfs/ZFS (Clean-slate) |
|-----------|-------------------|------------------------|
| Upgrade path | In-place; `tune2fs` flips flags | Requires migration to new filesystem |
| Codebase risk | 30+ years of battle-testing | Newer, still stabilizing edge cases |
| Feature ceiling | Bounded by original layout | Architecturally unlimited |
| Recovery tooling | `e2fsck` is mature and trusted | `btrfs check --repair` carries warnings |
| Performance predictability | Well-understood, few surprises | COW fragmentation can cause variance |
| Maximum volume size | 1 EiB (with 64-bit feature) | 16 EiB (ZFS) / 16 EiB (btrfs) |
| Snapshot support | None (not architecturally possible) | Native, instant, space-efficient |

The ext4 approach has a ceiling -- you cannot graft copy-on-write semantics onto a filesystem whose fundamental write model is update-in-place. But within its design envelope, ext4 delivers exceptional reliability. The `e2fsck` tool has been refined over decades and can recover filesystems that other tools would abandon.

This is not a matter of one approach being "better." It is a matter of which constraints you accept. ext4 chose stability and compatibility over architectural ambition, and for the vast majority of Linux workloads -- boot drives, root filesystems, general-purpose servers, cloud instances -- that trade-off has paid off.

---

## Chapter 2: On-Disk Layout & Core Data Structures

### 2.1 The Big Picture: How ext4 Organizes a Disk

Think of an ext4 filesystem as a city divided into neighborhoods. The entire disk is partitioned into **block groups** -- fixed-size regions that each manage their own blocks and inodes. This design has a practical motive: by keeping related metadata (bitmaps, inode tables) close to the data blocks they describe, the disk head does not need to seek across the entire device for every operation.

Every block group contains the same set of structures in a predictable order:

```
 Block Group 0          Block Group 1              Block Group N
+-------------------+  +-------------------+  ... +-------------------+
| Superblock        |  | SB backup (maybe) |      | SB backup (maybe) |
| GDT               |  | GDT backup(maybe) |      | GDT backup(maybe) |
| Reserved GDT blks |  | Reserved GDT blks |      |                   |
| Block Bitmap      |  | Block Bitmap      |      | Block Bitmap      |
| Inode Bitmap      |  | Inode Bitmap      |      | Inode Bitmap      |
| Inode Table       |  | Inode Table       |      | Inode Table       |
| Data Blocks       |  | Data Blocks       |      | Data Blocks       |
+-------------------+  +-------------------+  ... +-------------------+
```

A block group's capacity is determined by the block size. Since each block bitmap is exactly one block, it can track `block_size * 8` blocks. With the default 4 KB block size, each block group covers `4096 * 8 = 32768` blocks = 128 MB. This is defined via `s_blocks_per_group` in the superblock (`fs/ext4/ext4.h`, line 1341):

```c
/*20*/  __le32  s_blocks_per_group;    /* # Blocks per group */
        __le32  s_clusters_per_group;  /* # Clusters per group */
        __le32  s_inodes_per_group;    /* # Inodes per group */
```

### 2.2 The Superblock

The superblock is the "birth certificate" of the filesystem. It is always located at byte offset 1024 from the start of the device (regardless of block size), and it records every parameter needed to interpret the rest of the disk.

The on-disk structure is `struct ext4_super_block` (`fs/ext4/ext4.h`, line 1332). Key fields include:

| Field | Offset | Purpose |
|-------|--------|---------|
| `s_inodes_count` | 0x00 | Total inodes in filesystem |
| `s_blocks_count_lo` | 0x04 | Total blocks (low 32 bits) |
| `s_log_block_size` | 0x18 | Block size = `1024 << value` |
| `s_blocks_per_group` | 0x20 | Blocks per group |
| `s_inodes_per_group` | 0x28 | Inodes per group |
| `s_magic` | 0x38 | Magic number `0xEF53` |
| `s_inode_size` | 0x58 | Inode struct size in bytes |
| `s_desc_size` | 0xFE | Group descriptor size |
| `s_feature_compat` | 0x5C | Compatible feature flags |
| `s_feature_incompat` | 0x60 | Incompatible feature flags |
| `s_feature_ro_compat` | 0x64 | Read-only compatible feature flags |
| `s_blocks_count_hi` | 0x150 | Total blocks (high 32 bits, 64-bit mode) |

The block size is derived from `s_log_block_size` as defined in `fs/ext4/ext4.h` (line 334):

```c
#define EXT4_MIN_BLOCK_SIZE     1024
#define EXT4_MAX_BLOCK_SIZE     65536
#define EXT4_BLOCK_SIZE(s)      (EXT4_MIN_BLOCK_SIZE << (s)->s_log_block_size)
```

So `s_log_block_size = 0` means 1 KB, `= 2` means 4 KB (the most common default), and `= 4` means 16 KB.

**Sparse superblock backups.** Storing a superblock copy in every block group wastes space on large volumes. The `sparse_super` feature keeps backups only in groups whose number is 0, 1, or a power of 3, 5, or 7. The logic lives in `fs/ext4/balloc.c` (line 854):

```c
int ext4_bg_has_super(struct super_block *sb, ext4_group_t group)
{
    struct ext4_super_block *es = EXT4_SB(sb)->s_es;

    if (group == 0)                   // Group 0 always has the primary SB
        return 1;
    if (ext4_has_feature_sparse_super2(sb)) {
        if (group == le32_to_cpu(es->s_backup_bgs[0]) ||
            group == le32_to_cpu(es->s_backup_bgs[1]))
            return 1;
        return 0;
    }
    if ((group <= 1) || !ext4_has_feature_sparse_super(sb))
        return 1;
    if (!(group & 1))
        return 0;                     // Even groups never have backups
    if (test_root(group, 3) || test_root(group, 5) || test_root(group, 7))
        return 1;                     // Powers of 3, 5, 7
    return 0;
}
```

### 2.3 The Group Descriptor Table (GDT)

Immediately following the superblock in each block group sits the Group Descriptor Table. The GDT is an array of `struct ext4_group_desc` -- one entry per block group in the entire filesystem. Each descriptor is a "table of contents" for a single block group, pointing to its bitmaps and inode table.

The structure is defined in `fs/ext4/ext4.h` (line 403):

```c
struct ext4_group_desc
{
    __le32  bg_block_bitmap_lo;       // Block bitmap location (low 32 bits)
    __le32  bg_inode_bitmap_lo;       // Inode bitmap location (low 32 bits)
    __le32  bg_inode_table_lo;        // Inode table location (low 32 bits)
    __le16  bg_free_blocks_count_lo;  // Free blocks count (low 16 bits)
    __le16  bg_free_inodes_count_lo;  // Free inodes count (low 16 bits)
    __le16  bg_used_dirs_count_lo;    // Directories count (low 16 bits)
    __le16  bg_flags;                 // Flags: INODE_UNINIT, BLOCK_UNINIT, etc.
    __le32  bg_exclude_bitmap_lo;     // Exclude bitmap for snapshots
    __le16  bg_block_bitmap_csum_lo;  // Block bitmap checksum (low)
    __le16  bg_inode_bitmap_csum_lo;  // Inode bitmap checksum (low)
    __le16  bg_itable_unused_lo;      // Unused inodes count
    __le16  bg_checksum;              // CRC16 of this descriptor
    // --- 64-bit extension fields (present when desc_size >= 64) ---
    __le32  bg_block_bitmap_hi;       // Block bitmap block (high 32 bits)
    __le32  bg_inode_bitmap_hi;       // Inode bitmap block (high 32 bits)
    __le32  bg_inode_table_hi;        // Inode table block (high 32 bits)
    __le16  bg_free_blocks_count_hi;  // Free blocks count (high 16 bits)
    __le16  bg_free_inodes_count_hi;  // Free inodes count (high 16 bits)
    __le16  bg_used_dirs_count_hi;    // Directories count (high 16 bits)
    __le16  bg_itable_unused_hi;      // Unused inodes count (high 16 bits)
    __le32  bg_exclude_bitmap_hi;     // Exclude bitmap block (high 32 bits)
    __le16  bg_block_bitmap_csum_hi;  // Block bitmap checksum (high)
    __le16  bg_inode_bitmap_csum_hi;  // Inode bitmap checksum (high)
    __u32   bg_reserved;
};
```

The minimum descriptor size is 32 bytes (the original ext2/ext3 format). When the `64bit` feature is enabled, the size grows to at least 64 bytes to accommodate the `_hi` fields. The runtime accessor functions (e.g., `ext4_block_bitmap()` in `fs/ext4/super.c`, line 328) use a conditional pattern to combine the low and high halves:

```c
ext4_fsblk_t ext4_block_bitmap(struct super_block *sb,
                               struct ext4_group_desc *bg)
{
    return le32_to_cpu(bg->bg_block_bitmap_lo) |
        (EXT4_DESC_SIZE(sb) >= EXT4_MIN_DESC_SIZE_64BIT ?
         (ext4_fsblk_t)le32_to_cpu(bg->bg_block_bitmap_hi) << 32 : 0);
}
```

### 2.4 Block and Inode Bitmaps

Within each block group, two single-block bitmaps track allocation state:

- **Block bitmap**: One bit per block (or cluster, in bigalloc mode). A set bit means "allocated."
- **Inode bitmap**: One bit per inode slot. A set bit means "in use."

The `BG_INODE_UNINIT` and `BG_BLOCK_UNINIT` flags (`fs/ext4/ext4.h`, line 447) allow lazy initialization -- a freshly created block group does not need its bitmaps written to disk until the first allocation. This speeds up `mkfs` dramatically on large volumes:

```c
#define EXT4_BG_INODE_UNINIT  0x0001  // Inode table/bitmap not yet initialized
#define EXT4_BG_BLOCK_UNINIT  0x0002  // Block bitmap not yet initialized
#define EXT4_BG_INODE_ZEROED  0x0004  // On-disk inode table zeroed
```

### 2.5 Inode Structure and Flexible Inode Sizes

An inode is the metadata record for a file or directory. It stores everything except the file name (which lives in the parent directory). The on-disk layout is `struct ext4_inode` at `fs/ext4/ext4.h` (line 795):

```
+--------+------------------------------+-------+
| Offset | Field                        | Bytes |
+--------+------------------------------+-------+
| 0x00   | i_mode (file type + perms)   |   2   |
| 0x02   | i_uid (owner UID, low 16)    |   2   |
| 0x04   | i_size_lo (file size, low)   |   4   |
| 0x08   | i_atime (access time)        |   4   |
| 0x0C   | i_ctime (change time)        |   4   |
| 0x10   | i_mtime (modification time)  |   4   |
| 0x14   | i_dtime (deletion time)      |   4   |
| 0x18   | i_gid (group ID, low 16)     |   2   |
| 0x1A   | i_links_count                |   2   |
| 0x1C   | i_blocks_lo (512-byte sects) |   4   |
| 0x20   | i_flags                      |   4   |
| 0x28   | i_block[15] (60 bytes)       |  60   |
|        |   (direct/indirect OR        |       |
|        |    extent tree root)         |       |
| 0x64   | i_generation (NFS version)   |   4   |
| 0x68   | i_file_acl_lo                |   4   |
| 0x6C   | i_size_high (>= 2 GB files)  |   4   |
+--------+------------------------------+-------+
          === 128 bytes: GOOD_OLD_INODE_SIZE ===
+--------+------------------------------+-------+
| 0x80   | i_extra_isize                |   2   |
| 0x82   | i_checksum_hi                |   2   |
| 0x84   | i_ctime_extra (nsec + epoch) |   4   |
| 0x88   | i_mtime_extra                |   4   |
| 0x8C   | i_atime_extra                |   4   |
| 0x90   | i_crtime (creation time)     |   4   |
| 0x94   | i_crtime_extra               |   4   |
| 0x98   | i_version_hi                 |   4   |
| 0x9C   | i_projid (project ID)        |   4   |
+--------+------------------------------+-------+
          === 160 bytes: full ext4_inode struct ===
          Remaining space up to s_inode_size:
          in-inode extended attributes (xattrs)
```

**The classic 128-byte inode** (`EXT4_GOOD_OLD_INODE_SIZE`) is the original ext2 format. It has no room for nanosecond timestamps, creation time, or in-inode checksums.

**The extended inode** adds these fields after offset 0x80. The `i_extra_isize` field at the start of the extension tells the kernel how many extra bytes are actually in use. The default `mkfs.ext4` inode size is 256 bytes, providing 128 bytes for the classic fields plus 128 bytes of extra space shared between extended timestamp fields and in-inode extended attributes.

### 2.6 Flexible Block Groups (flex_bg)

Classic ext4 requires each block group's bitmaps and inode table to reside within the group itself. The `flex_bg` feature groups multiple block groups into a **flex group**. The metadata structures of all member groups are packed together at the beginning of the first block group, creating one large contiguous inode table and freeing up space in subsequent block groups for data.

```
  Without flex_bg (4 block groups shown):
  +----+--+--+-----+------+   +----+--+--+-----+------+
  | SB |BB|IB|Itbl |Data  |   | SB |BB|IB|Itbl |Data  |  ...
  +----+--+--+-----+------+   +----+--+--+-----+------+
       BG 0                         BG 1

  With flex_bg (flex_size = 4):
  +----+--+--+--+--+-----------+--------+--------+--------+
  | SB |BB|BB|BB|BB|IB IB IB IB| Inode  | Data   | Data   |
  |    | 0| 1| 2| 3| 0  1  2 3| Tables | Blocks | Blocks |
  +----+--+--+--+--+-----------+--------+--------+--------+
  |                BG 0                  | BG 1   | BG 2   |
  All bitmaps & inode tables packed at the start of the flex group
```

### 2.7 Inode Allocation Within Block Groups

Inode allocation follows a two-phase approach:

1. **Select a block group** using the Orlov allocator (directories) or `find_group_other` (regular files).
2. **Scan the inode bitmap** within that group to find a free slot.

For **directories**, the Orlov algorithm (`find_group_orlov`, `fs/ext4/ialloc.c`, line 422) spreads top-level directories across different flex groups to reduce contention and improve parallelism. For **regular files**, `find_group_other` tries to place the inode in the same flex group as its parent directory, co-locating a file's inode with sibling files for better `readdir` + `stat` performance.

### 2.8 Trade-off: Fixed Block Group Layout vs. Dynamic Allocation (XFS's AG Approach)

| Aspect | ext4 Block Groups | XFS Allocation Groups |
|--------|-------------------|----------------------|
| **Size** | Fixed at format time (typically 128 MB) | Configurable, typically 0.25--1 GB |
| **Metadata location** | Bitmaps and inode tables at fixed offsets | Each AG has its own B+trees |
| **Inode allocation** | Pre-allocated inode table; fixed count per group | Inodes allocated dynamically from any AG block |
| **Free space tracking** | Single-block bitmap (1 bit per block) | Dual B+trees (by block number and by extent length) |
| **Scalability ceiling** | Metadata grows linearly; GDT describes all groups | AG-level B+trees scale logarithmically |

**Where ext4's approach wins:** Simplicity and predictability. The fixed layout means recovery tools like `e2fsck` know exactly where to find every metadata structure. Lazy initialization (`INODE_UNINIT`, `BLOCK_UNINIT`) gives ext4 near-instant `mkfs` on large devices.

**Where XFS's approach wins:** Large volumes and high concurrency. XFS's per-AG B+trees allow multiple threads to allocate from different AGs without global locks. XFS allocates inodes on demand, so you never run out of inodes while free space remains.

### 2.9 Trade-off: 32-bit vs. 48-bit Block Addressing

The original ext2/ext3 used 32-bit block numbers. With 4 KB blocks, this limits volumes to 16 TB. ext4 introduced 48-bit block addressing through the `64bit` feature flag.

**Why 48 bits and not 64?** The extent structure stores the physical start block as a 32-bit low field plus a 16-bit high field -- giving 48 bits total. With 4 KB blocks, this supports volumes up to 1 EB (exabyte). The design was a pragmatic compromise: 48 bits is enormous, while keeping the extent structure at exactly 12 bytes.

```
  32-bit mode (no 64bit feature):
  Max volume: 2^32 blocks = 16 TB @ 4K blocks

  48-bit mode (64bit feature enabled):
  Max volume: 2^48 blocks = 1 EB @ 4K blocks
  Max file:   2^32 blocks = 16 TB @ 4K blocks (limited by ee_block)
```

Note that `ext4_lblk_t` (logical block number per file) remains 32 bits, so the maximum file size is still 16 TB at 4 KB block size -- limited by the logical block number space, not the physical address space.

---

## Chapter 3: Extent-Based Allocation

### 3.1 The Problem with Indirect Block Mapping

In ext2 and ext3, every inode maps logical file blocks to physical disk blocks through an **indirect block tree**. The on-disk inode contains an array of 15 block pointers (`i_block[EXT4_N_BLOCKS]`, defined at `fs/ext4/ext4.h:818`):

- **Entries 0--11**: direct block pointers (12 blocks)
- **Entry 12** (`EXT4_IND_BLOCK`): single-indirect pointer
- **Entry 13** (`EXT4_DIND_BLOCK`): double-indirect pointer
- **Entry 14** (`EXT4_TIND_BLOCK`): triple-indirect pointer

Think of indirect mapping like a phone book that lists every single phone number individually. If you have 100,000 consecutive numbers, you still need 100,000 entries. This one-block-one-pointer model creates two problems:

1. **Metadata bloat**: A 100 MB contiguous file on a 4 KB block filesystem needs 25,600 block pointers, requiring dozens of indirect blocks.
2. **Lookup cost**: Reading block 25,000 requires traversing three levels of indirect blocks -- three separate disk reads before you can even touch the data.

```
                      i_block[15] (in inode)
    +-------------------------------------------------------------+
    | [0] [1] [2] ... [11]  [12]       [13]        [14]          |
    |  |   |   |        |     |          |           |            |
    |  D   D   D ...    D     |          |           |            |
    |  (12 direct blocks)     |          |           |            |
    +-------------------------+----------+-----------+------------+
                              v          v           v
                         +--------+ +--------+  +--------+
                         | Single | | Double |  | Triple |
                         |Indirect| |Indirect|  |Indirect|
                         |  Block | |  Block |  |  Block |
                         +--------+ +--------+  +--------+
                         |ptr -> D| |ptr -> -+->|ptr -> -+--> ... -> D
                         |ptr -> D| |ptr -> -|  |ptr -> -|
                         |  ...   | |  ...   |  |  ...   |
                         +--------+ +--------+  +--------+

    D = Data Block
    Each indirect block holds (block_size / 4) pointers
    For 4 KB blocks: 1024 pointers per indirect block
```

With 4 KB blocks, this scheme can address:

| Level | Blocks Addressable | Size |
|---|---|---|
| Direct (12) | 12 | 48 KB |
| Single-indirect | 1,024 | 4 MB |
| Double-indirect | 1,048,576 | 4 GB |
| Triple-indirect | 1,073,741,824 | ~4 TB |

### 3.2 The Extent Model: Describing Ranges Instead of Points

ext4 replaces the per-block pointer model with **extents**: each extent describes a contiguous run of blocks with just three fields. Instead of a phone book listing every number individually, extents are like saying "numbers 5000 through 5999 are at building X." One record covers a thousand blocks.

An extent maps a range of logical blocks to a range of physical blocks:

- **Logical start block** (`ee_block`)
- **Length** (`ee_len`) -- up to 32,768 blocks (128 MB with 4 KB blocks)
- **Physical start block** (`ee_start_lo` + `ee_start_hi`) -- 48-bit address

A perfectly contiguous 1 GB file requires just **eight extents**, compared to 262,144 indirect block pointers in the old scheme.

### 3.3 Extent Tree Structures

The extent tree uses three on-disk structures, each exactly **12 bytes** (a deliberate design choice for block-size alignment). All are defined in `fs/ext4/ext4_extents.h`.

#### The Extent Header (`ext4_extent_header`)

```c
/* fs/ext4/ext4_extents.h:78-84 */
struct ext4_extent_header {
    __le16  eh_magic;      /* magic number: 0xF30A                      */
    __le16  eh_entries;    /* number of valid entries following header   */
    __le16  eh_max;        /* maximum capacity (entries that can fit)    */
    __le16  eh_depth;      /* tree depth: 0 = leaf node (has extents),  */
                           /*            >0 = internal (has indices)     */
    __le32  eh_generation; /* generation of the tree (for prealloc)     */
};
```

The `eh_depth` field is the key discriminator: depth 0 means the entries after the header are `ext4_extent` leaf records; depth > 0 means they are `ext4_extent_idx` index entries pointing to child blocks.

#### The Extent (Leaf Entry)

```c
/* fs/ext4/ext4_extents.h:56-61 */
struct ext4_extent {
    __le32  ee_block;      /* first logical block this extent covers    */
    __le16  ee_len;        /* number of blocks covered by this extent   */
                           /* MSB=1: unwritten (preallocated) extent    */
                           /* MSB=0: initialized extent, max 2^15      */
    __le16  ee_start_hi;   /* high 16 bits of physical block number     */
    __le32  ee_start_lo;   /* low 32 bits of physical block number      */
};
```

The `ee_len` field uses a clever encoding: the most significant bit (MSB) serves as an "unwritten" flag. When set, the extent is preallocated but not yet written.

#### The Index (Internal Node Entry)

```c
/* fs/ext4/ext4_extents.h:67-73 */
struct ext4_extent_idx {
    __le32  ei_block;      /* this index covers logical blocks >= block  */
    __le32  ei_leaf_lo;    /* low 32 bits of physical block of child     */
    __le16  ei_leaf_hi;    /* high 16 bits of physical block of child    */
    __u16   ei_unused;     /* reserved (padding to 12 bytes)             */
};
```

### 3.4 Inline Extents vs. External Extent Tree Blocks

The ext4 inode has a 60-byte `i_data[15]` field (`fs/ext4/ext4.h:1032`) -- the same space historically used for `i_block[]`. When the `EXT4_EXTENTS_FL` flag is set, this space is reinterpreted as the root of an extent tree.

The inline root can hold a **header + 4 extents** (or 4 indices). This means:

- **Small or contiguous files** (up to 4 discontiguous regions) need no external extent blocks. With 4 KB blocks and each extent covering up to 128 MB, 4 extents can map up to **512 MB** of contiguous data.
- **Fragmented files** exceeding 4 extents require the tree to grow into external blocks.

When spilling into external blocks, each block holds `(4096 - 12) / 12 = 340` extents or indices.

```
    Inode i_data[15] (60 bytes)                    (depth=1 tree)
    +------------------------------------------------------+
    |  ext4_extent_header                                  |
    |  +------------------------------------------------+  |
    |  | magic=0xF30A | entries | max=4 | depth=1 | gen |  |
    |  +------------------------------------------------+  |
    |  ext4_extent_idx[0]     ext4_extent_idx[1]    ...    |
    |  +------------------+   +------------------+         |
    |  | ei_block=0       |   | ei_block=10000   |         |
    |  | ei_leaf -> blk A |   | ei_leaf -> blk B |         |
    |  +--------+---------+   +--------+---------+         |
    +-----------+----------------------+-------------------+
                v                      v
    Block A (leaf, depth=0)       Block B (leaf, depth=0)
    +---------------------+   +---------------------+
    | ext4_extent_header   |   | ext4_extent_header   |
    | entries=3 | max=340  |   | entries=2 | max=340  |
    +---------------------+   +---------------------+
    | [0..4999]  -> phys X |   | [10000..14999]-> P  |
    | [5000..7999]-> phys Y|   | [15000..19999]-> Q  |
    | [8000..9999]-> phys Z|   |                     |
    +---------------------+   +---------------------+
    | ext4_extent_tail     |   | ext4_extent_tail     |
    | (crc32c checksum)    |   | (crc32c checksum)    |
    +---------------------+   +---------------------+
```

### 3.5 How Extent Tree Lookup Works

Looking up the physical block for a given logical block is performed by `ext4_find_extent()` (`fs/ext4/extents.c:886-968`). The algorithm is a top-down tree traversal with binary search at each level:

1. Read the root header from the inode.
2. At each internal node (depth > 0), binary search over index entries to find the child covering the target block.
3. At the leaf level (depth = 0), binary search over extent entries to find the extent containing the target block.

**Lookup cost**: For a depth-N tree, the lookup requires N disk reads, with O(log E) binary search at each level. For depth 0, it is purely in-memory -- no disk I/O.

### 3.6 How Extent Tree Insertion Works

Insertion is handled by `ext4_ext_insert_extent()` (`fs/ext4/extents.c:1992-2200`) and follows a **merge-first, split-if-needed** strategy:

1. **Try to merge**: Check if the new extent is contiguous with an existing neighbor. If so, extend the existing extent's length.
2. **Check for space**: If merging fails, check whether the target leaf has room.
3. **Create new leaf if needed**: Split the current leaf or grow the tree depth via `ext4_ext_grow_indepth()`.
4. **Insert at the right position**: Use `memmove()` to maintain sorted order by logical block number.

### 3.7 Trade-off: Extent Tree Depth vs. Fragmentation Tolerance

| Tree Depth | Max Extents | Max Size (contiguous, 4KB blocks) |
|---|---|---|
| 0 (inline) | 4 | 512 MB |
| 1 | 1,360 | ~170 GB |
| 2 | 462,400 | ~56 TB |
| 3 | ~157 million | ~19 PB |

The trade-off:

- **Shallow trees (depth 0--1)** mean fast lookups but limited fragmentation tolerance. A depth-0 tree handles at most 4 fragments.
- **Deep trees (depth 2+)** tolerate extreme fragmentation but increase lookup cost.

In practice, most well-maintained filesystems keep files at depth 0 or 1. The kernel's multiblock allocator works hard to allocate contiguous blocks. The tree grows lazily and shrinks opportunistically through `ext4_ext_try_to_merge_up()`, so metadata overhead scales with actual fragmentation, not file size.

### 3.8 Trade-off: Why ext4 Kept the Indirect Block Fallback

Despite extent superiority, ext4 retains full indirect block mapping code in `fs/ext4/indirect.c`. The dispatch point is at `fs/ext4/inode.c:562`:

```c
if (ext4_test_inode_flag(inode, EXT4_INODE_EXTENTS))
    retval = ext4_ext_map_blocks(handle, inode, map, flags);
else
    retval = ext4_ind_map_blocks(handle, inode, map, flags);
```

Three reasons for this dual-path design:

1. **Backward compatibility with ext3 data.** Files created under ext3 use indirect mapping and must continue to work after upgrading.
2. **Incremental migration.** Converting all existing files would require rewriting every file's metadata -- risky and slow. Instead, `ext4_ext_migrate()` converts individual inodes on demand.
3. **The indirect format is simpler for tiny files.** For files with 1--12 blocks, direct pointers have no header overhead.

The cost is code duplication (~700 lines of legacy mapping alongside ~6,000 lines of extent code), but this is accepted for decades of backward compatibility.

---

## Chapter 4: Block Allocation Strategy (mballoc)

ext4's block allocator is not a simple "find the first free block" routine. It is a sophisticated multi-block allocator (mballoc) that uses a buddy bitmap system, two tiers of preallocation, and delayed allocation to produce large, contiguous extents.

### 4.1 Multi-Block Allocator Design: Buddy Bitmap + Preallocation

#### The Problem with Single-Block Allocation

The original ext2/ext3 allocator handed out one block at a time. For a 1 MB file write, that meant 256 separate allocation calls, each searching the bitmap independently. mballoc solves this by allocating multiple contiguous blocks in a single call, guided by a buddy system.

#### Buddy Bitmap: The Core Data Structure

Think of the buddy system as a set of progressively zoomed-out maps of the same territory. The block group bitmap is the street-level map showing every individual block. Each higher "order" doubles the granularity.

```
Order 0 (block bitmap):  [ 0 ][ 1 ][ 0 ][ 0 ][ 1 ][ 1 ][ 0 ][ 0 ]
                           used  used          used  used
                                  free--+--free         free--+--free

Order 1 (pairs):         [  0  ][  1  ][  0  ][  1  ]
                          used    FREE   used    FREE

Order 2 (quads):         [    0    ][    0    ]
                          not all    not all
                          4 free     4 free
```

For a 4 KB block size filesystem, there are `s_blocksize_bits + 2 = 14` buddy orders (`MB_NUM_ORDERS`), defined at `fs/ext4/mballoc.h:98`.

#### Search Criteria: Five-Level Fallback

When searching for free blocks, mballoc uses a multi-criteria escalation strategy (`fs/ext4/ext4.h:137-176`):

1. **CR_POWER2_ALIGNED** -- O(1) buddy lookup at the matching order.
2. **CR_GOAL_LEN_FAST** -- In-memory xarray indexed by average fragment size.
3. **CR_BEST_AVAIL_LEN** -- Same but allowed to trim the request.
4. **CR_GOAL_LEN_SLOW** -- Linear scan of block groups, reading bitmaps from disk.
5. **CR_ANY_FREE** -- Take any free blocks found anywhere.

### 4.2 Per-Inode and Per-Locality-Group Preallocation

Preallocation is mballoc's way of betting on the future. When a file needs 4 blocks, mballoc might allocate 64 and reserve the extras for future writes.

#### Per-Inode Preallocation

Per-inode PAs are attached to a specific inode and cover a logical block range. The preallocation size uses a doubling heuristic in `ext4_mb_normalize_request()` (`fs/ext4/mballoc.c:4518`):

| Current file size | Preallocation rounded up to |
|---|---|
| <= 16 KB | 16 KB |
| <= 32 KB | 32 KB |
| <= 1 MB | 1 MB |
| <= 4 MB | 2 MB (aligned) |
| <= 8 MB | 4 MB (aligned) |
| > 8 MB | 8 MB (aligned) |

#### Per-Locality-Group Preallocation

Small files (below `s_mb_stream_request`, default 16 blocks / 64 KB) draw from a shared per-CPU locality group pool. By packing small files into the same region, ext4 improves spatial locality for directory-level operations. The per-CPU design reduces lock contention on multi-core systems.

### 4.3 Delayed Allocation

Delayed allocation (delalloc) defers physical block assignment to writeback time:

```
 write(fd, buf, 1MB)
       |
       v
 ext4_da_write_begin()              -- Accept data into page cache
       |                             -- Reserve space (no physical blocks yet)
       v
 Data sits in page cache with BH_Delay buffers (b_blocknr = -1)
       |
       |  ... writeback triggers (pdflush, fsync, memory pressure) ...
       v
 ext4_writepages() -> ext4_do_writepages()
       |
       +---> mpage_map_and_submit_extent()
                 |
                 +---> ext4_mb_new_blocks()    -- NOW real allocation happens
```

This delay gives mballoc maximum information about file size, enabling much better allocation decisions. The safety net is `ext4_da_reserve_space()`, which claims clusters from the global free counter at `write()` time, failing with `ENOSPC` immediately if the filesystem is nearly full.

When free space becomes critical, `ext4_nonda_switch()` (`fs/ext4/inode.c:3081`) automatically disables delayed allocation and falls back to immediate allocation.

### 4.4 Trade-off: Delayed Allocation vs. Data Loss Risk on Crash

Delayed allocation introduces a vulnerability window between `write()` returning success and blocks being committed to disk.

**The zero-length file problem**: If an application does `write()` -> `rename()` and the system crashes before writeback, the rename completes (journaled) but the file data was never allocated -- the file appears zero-length.

**Mitigations:**
- **`auto_da_alloc` mount option** (default on): Forces writeback when a file is replaced via `rename()`.
- **Application discipline**: The correct pattern is `write()` -> `fsync()` -> `rename()`.

| Factor | Delayed allocation | Immediate allocation |
|---|---|---|
| File contiguity | Excellent (full size known) | Poor (allocated incrementally) |
| Write throughput | High (batched allocation) | Lower (per-write overhead) |
| Crash safety | Data at risk until writeback | Data blocks exist immediately |
| ENOSPC timing | Late (at writeback) | Early (at write) |

### 4.5 Trade-off: Preallocation Aggressiveness vs. Space Waste

The doubling heuristic rounds up allocations aggressively. A 20 KB file gets a 32 KB preallocation. This works well for the common case of sequential growth but wastes space on short-lived files.

Preallocated space is reclaimed on:
- **File close**: Unused inode PAs released.
- **Allocation pressure**: `ext4_mb_discard_preallocations_should_retry()` reclaims PAs from other inodes (up to 3 retries).
- **Explicit operations**: `truncate`, `fallocate(PUNCH_HOLE)`.

Tuning knobs via `/sys/fs/ext4/<partition>/`:

| Parameter | Default | Effect |
|---|---|---|
| `mb_stream_req` | 16 blocks (64 KB) | Files below this use locality group PA |
| `mb_group_prealloc` | 512 blocks (2 MB) | Size of locality group preallocations |
| `mb_min_to_scan` | 10 | Minimum extents to examine |
| `mb_max_to_scan` | 200 | Maximum extents to examine |

---

## Chapter 5: Journaling Mechanism (JBD2)

Filesystems face a fundamental problem: a single logical operation (like creating a file) requires multiple disk writes. If power fails mid-way, these structures become inconsistent. Journaling eliminates the need for full-disk `fsck` by recording intended changes to a dedicated log area *before* modifying the actual data structures.

In ext4, journaling is handled by **JBD2** (Journaling Block Device 2), implemented in `fs/jbd2/`. This layered design means JBD2 knows nothing about inodes or directories -- it only deals with blocks and transactions.

### 5.1 Journal Layout on Disk

The journal occupies a contiguous region on disk (typically stored in hidden inode 8). It operates as a **circular buffer**:

```
+------------------------------------------------------------------+
|  Journal Superblock (Block 0)                                    |
|  s_blocksize | s_maxlen | s_first | s_sequence | s_start         |
+------------------------------------------------------------------+
|                                                                  |
|  Regular Journal Area (circular log)                             |
|                                                                  |
|  +----------+--------+--------+     +--------+----------+        |
|  |Descriptor| Data   | Data   | ... | Revoke | Commit   |        |
|  |  Block   | Block  | Block  |     | Block  |  Block   |        |
|  | (tags)   |(copy of|(copy of|     |(freed  |(end mark)|        |
|  |          | meta)  | meta)  |     | blocks)|          |        |
|  +----------+--------+--------+     +--------+----------+        |
|                                                                  |
|     j_head -->  [write position, moves forward]                  |
|     j_tail -->  [oldest unfinished transaction]                  |
|                                                                  |
+------------------------------------------------------------------+
|                                                                  |
|  Fast Commit Area (TLV-encoded delta records)                    |
|                                                                  |
|  +------+----------+-----------+------+  +----------+------+     |
|  | HEAD | CREAT A  | UNLINK B  | TAIL |  |ADD_RANGE | TAIL |     |
|  +------+----------+-----------+------+  +----------+------+     |
|                                                                  |
+------------------------------------------------------------------+
```

Five block types exist in the journal:

| Block Type | Value | Purpose |
|---|---|---|
| `JBD2_DESCRIPTOR_BLOCK` | 1 | Lists metadata blocks that follow |
| `JBD2_COMMIT_BLOCK` | 2 | Marks end of transaction; contains checksum |
| `JBD2_SUPERBLOCK_V1/V2` | 3/4 | Journal superblock |
| `JBD2_REVOKE_BLOCK` | 5 | Lists block numbers that must NOT be replayed |

### 5.2 Journal Modes: journal, ordered, writeback

All three modes always journal **metadata**. They differ in how they handle **file data** blocks:

**`data=journal` (full journaling):** Every block -- both metadata and file data -- is written to the journal first. Strongest consistency, but 2x write amplification. Incompatible with delayed allocation and encryption.

**`data=ordered` (the default):** Only metadata goes into the journal, but data blocks are flushed to disk *before* the metadata transaction commits. Prevents stale data exposure without the double-write penalty.

**`data=writeback` (fastest):** Only metadata is journaled with no ordering. After a crash, files might contain stale data from previously deleted files. Highest performance.

| Property | `data=journal` | `data=ordered` | `data=writeback` |
|---|---|---|---|
| Metadata journaled | Yes | Yes | Yes |
| Data journaled | Yes | No | No |
| Data-before-metadata ordering | N/A | Yes | No |
| Write amplification | 2x | ~1x | ~1x |
| Stale data after crash | Never | Never | Possible |
| Delayed allocation support | No | Yes | Yes |
| Typical use case | DB WAL files | General purpose | High-throughput scratch |

### 5.3 Transaction Lifecycle

A **transaction** is a collection of related changes committed atomically. The state machine (`include/linux/jbd2.h:565`):

```
    +-----------------------------------------------------------+
    |                      T_RUNNING                            |
    |  (Filesystem operations attach handles, modify buffers)   |
    +-----------------------------------------------------------+
                    | commit timer or explicit request
                    v
    +-----------------------------------------------------------+
    |                      T_LOCKED                             |
    |  (No new handles; wait for in-flight handles to finish)   |
    +-----------------------------------------------------------+
                    | all handles drained
                    v
    +-----------------------------------------------------------+
    |                   T_FLUSH / T_COMMIT                      |
    |  (Submit data buffers; write metadata copies to journal)  |
    +-----------------------------------------------------------+
                    | all metadata written
                    v
    +-----------------------------------------------------------+
    |              T_COMMIT_DFLUSH / T_COMMIT_JFLUSH            |
    |  (Flush devices; write and flush commit record)           |
    +-----------------------------------------------------------+
                    | commit record on stable storage
                    v
    +-----------------------------------------------------------+
    |            T_COMMIT_CALLBACK / T_FINISHED                 |
    |  (Run callbacks; move to checkpoint list)                 |
    +-----------------------------------------------------------+
                    | after checkpoint
                    v
                 [freed]
```

The critical design insight: **new filesystem operations can proceed in a new transaction while the old one commits.** The handoff happens at `T_SWITCH`, where `j_running_transaction` is cleared and a new running transaction can be created immediately.

### 5.4 Revoke Records and Journal Recovery

**The problem:** If a metadata block X is journaled in Transaction 100, then freed in Transaction 101 and reused as a data block, replaying Transaction 100 after a crash would overwrite the new data with old metadata.

**Revoke records** prevent this: when block X is freed, a revoke record is written. During recovery, the replay engine skips any journal entries for block X from earlier transactions.

**Three-pass recovery** at mount time (`fs/jbd2/recovery.c:282`):

1. **SCAN**: Walk journal, find valid transaction range.
2. **REVOKE**: Collect all revoke records into a hash table.
3. **REPLAY**: Copy journaled blocks to their filesystem locations, *unless* revoked.

### 5.5 Trade-off: Journal Mode Spectrum

```
More Safety                                            More Performance
<--------------------------------------------------------------->
data=journal          data=ordered             data=writeback

 * Both data &          * Only metadata          * Only metadata
   metadata in            journaled                journaled
   journal              * Data flushed            * No ordering
 * 2x write               before metadata          guarantee
   amplification          commits                * Stale data
 * No stale data        * Default mode             possible
   possible             * Good balance           * Fastest
```

### 5.6 Trade-off: In-place Journaling vs. Log-structured / COW

| Aspect | ext4 / JBD2 (WAL) | F2FS (Log-structured) | Btrfs (COW B-tree) |
|---|---|---|---|
| Write strategy | Write to journal, then overwrite in-place | Write to new location | Copy-on-write |
| Write amplification | 2x for journaled blocks | ~1x | ~1x (but COW cascades) |
| Fragmentation over time | Low (in-place updates) | High (log cleaning) | Moderate (COW scatter) |
| Snapshot support | No | Limited (checkpoint) | Excellent (nearly free) |
| Recovery complexity | Simple (replay log) | Simple (roll back) | Simple (atomic root swap) |

**Why ext4 uses in-place journaling**: The WAL approach preserves spatial locality. When you update a block, it goes back to its original location. Over time, files remain contiguous. COW and log-structured approaches scatter updates, causing fragmentation that degrades read performance -- especially on HDDs.

### 5.7 Fast Commits

Traditional JBD2 commits the *entire* running transaction on `fsync()`. Fast commits (kernel 5.10+) allow writing only the specific changes for a particular `fsync()` call without committing the full transaction.

Fast commits record fine-grained deltas as TLV entries in a dedicated journal area:
- **Directory operations**: `EXT4_FC_TAG_CREAT`, `EXT4_FC_TAG_LINK`, `EXT4_FC_TAG_UNLINK`
- **File data ranges**: `EXT4_FC_TAG_ADD_RANGE`, `EXT4_FC_TAG_DEL_RANGE`
- **Inode metadata**: `EXT4_FC_TAG_INODE`

Atomicity is achieved through tail tags containing a CRC32 checksum. Replay is idempotent: tags store **outcomes, not procedures**.

**Limitations**: Regular files only; no support for `data=journal` mode; ineligibility is contagious within a transaction (one unsupported operation forces all `fsync()` calls to use full commit).

---

## Chapter 6: Directory Indexing (HTree)

### 6.1 The Problem: Linear Directories Do Not Scale

In the simplest layout, ext4 stores directory entries as a flat linked list of variable-length `ext4_dir_entry_2` records. Finding a file requires O(n) scanning. For directories with thousands of files, every `open()`, `stat()`, or `unlink()` becomes a bottleneck.

### 6.2 HTree: A Hashed B-tree in Disguise

ext4 solves this with **HTree** (Hash Tree), a directory indexing scheme that computes a hash of each filename and organizes directory blocks into a shallow B-tree keyed by hash values. Think of it like a library card catalogue: instead of searching every shelf, you look up the hash to find which shelf to check.

```
                    HTree Structure (2-level example)
                    =================================

  Block 0 (Root):
  +------+--------+------------------------------------------+
  | "."  |  ".."  |  dx_root_info + dx_entry[] (index)       |
  +------+--------+------------------------------------------+
                   |                    |                    |
          hash < 0x3A00        0x3A00 <= hash       0x7F00 <= hash
                   |            < 0x7F00                    |
                   v                    v                    v
  +------------------+   +------------------+   +------------------+
  | Block 1 (Leaf)   |   | Block 5 (Leaf)   |   | Block 9 (Leaf)   |
  | dirent: "README" |   | dirent: "main.c" |   | dirent: "test.h" |
  | dirent: "LICENSE"|   | dirent: "Makefil"|   | dirent: "util.c" |
  |       ...        |   |       ...        |   |       ...        |
  +------------------+   +------------------+   +------------------+
```

A directory starts as a single linear block. When full, `make_indexed_dir()` (`fs/ext4/namei.c`, line 2209) converts it into an HTree.

### 6.3 Key Data Structures

**`dx_entry`** -- 8 bytes: a 32-bit hash and a 32-bit block pointer.

```c
struct dx_entry {
    __le32 hash;   // hash value (lower bound for this subtree)
    __le32 block;  // logical block number of child node or leaf
};
```

**`dx_root`** -- the root block. Contains "." and ".." entries, followed by `dx_root_info` (hash version, tree depth), then `dx_entry` arrays.

**`dx_node`** -- internal index blocks at deeper levels, containing `dx_entry` arrays.

With 4 KiB blocks and checksums enabled, the root holds ~507 entries, each internal node ~510 entries. At two levels (default), a directory can index ~258,570 leaf blocks. With `large_dir` enabling three levels, this grows to over 131 million leaf blocks.

### 6.4 The Lookup: Binary Search

`dx_probe()` (`fs/ext4/namei.c`, line 778) descends the HTree:

1. Compute the hash of the target filename.
2. At each level, binary search the `dx_entry` array.
3. Follow the matched block pointer to the next level.
4. At the leaf, linear scan for exact name match.

Overall lookup is O(log n) in directory blocks plus O(k) within a single 4 KB block.

### 6.5 Hash Functions

ext4 supports multiple hash algorithms (`fs/ext4/hash.c`):

- **Half-MD4** (default): Cut-down MD4, processes 32-byte chunks, good distribution.
- **TEA**: Tiny Encryption Algorithm as hash. Low collision rates.
- **Legacy**: Simple multiplicative hash, kept for backward compatibility.
- **SipHash**: For encrypted + casefolded directories.

The final hash is masked with `hash & ~1` -- the lowest bit is reserved as a "continued" flag for block splits.

### 6.6 Hash Collision Handling

- **Minor hash**: Secondary 32-bit hash for tiebreaking in `readdir()`.
- **Continued flag**: When a block split has entries with identical hashes on both sides, bit 0 is set.
- **Linear scan**: Within a leaf block, final match is by exact name comparison.

### 6.7 Trade-off: HTree vs. B+ Tree Directories

| Aspect | ext4 HTree | XFS B+ Tree | Btrfs B-tree |
|---|---|---|---|
| Structure | Hash-keyed, 2-3 levels | True B+ tree | Single global B-tree |
| Backward compat | Leaf blocks are plain dirents | XFS-native format | Btrfs-native format |
| Rebalancing | Split-only; no merge on delete | Full B+ tree rebalancing | Full COW rebalancing |
| Max directory size | ~131M leaf blocks (3-level) | Effectively unlimited | Effectively unlimited |

The key trade-off is **simplicity and backward compatibility vs. scalability**. HTree was designed as a bolt-on that preserves the linear dirent format in leaf blocks. The split-only policy (no merge on delete) means directories that grew large retain their index structure even after most entries are removed.

### 6.8 Trade-off: Case-Insensitive Support

ext4's casefolding support casefolds filenames before hashing, so "README" and "readme" produce the same hash. However, this requires a `kzalloc(PATH_MAX)` allocation on every lookup -- a hot path. By contrast, NTFS and APFS were designed from the start with case-insensitive semantics as a core feature, with no extra allocations needed. ext4's approach is pragmatic (minimal on-disk format changes) but introduces runtime overhead that purpose-built implementations avoid.

---

## Chapter 7: Reliability & Consistency Features

### 7.1 Overview

Filesystem reliability is about answering one question: after a crash, can you trust your data? ext4 addresses this through multiple layered mechanisms:

- **Journaling** for crash consistency
- **Metadata checksumming** for silent corruption detection
- **Multi-mount protection** to prevent concurrent mounts
- **Orphan inode handling** for cleaning up incomplete operations
- **e2fsck** for offline repair

### 7.2 Metadata Checksumming

All ext4 metadata checksums use CRC32C (Castagnoli), hardware-accelerated on modern x86 CPUs via SSE4.2. The primitive (`fs/ext4/ext4.h`, line 2550):

```c
static inline u32 ext4_chksum(u32 crc, const void *address, unsigned int length)
{
    return crc32c(crc, address, length);
}
```

The initial seed is derived from the filesystem UUID, preventing cross-filesystem collisions.

#### What Gets Checksummed

| Structure | Location of Checksum | Seed |
|---|---|---|
| Superblock | `s_checksum` field | `~0` (no seed -- SB is the seed source) |
| Group descriptors | `bg_checksum` field | `s_csum_seed` + group number |
| Inodes | `i_checksum_hi` + `osd2` | Per-inode seed (csum_seed + ino + gen) |
| Extent tree blocks | `ext4_extent_tail` | Owning inode's `i_csum_seed` |
| Directory leaf blocks | Fake `ext4_dir_entry_tail` (`file_type = 0xDE`) | Directory inode's `i_csum_seed` |
| HTree index blocks | `dx_tail` after last `dx_entry` | Directory inode's `i_csum_seed` |
| Block/inode bitmaps | In group descriptor (`bg_*_csum_lo/hi`) | `s_csum_seed` |
| Extended attribute blocks | `h_checksum` in `ext4_xattr_header` | `s_csum_seed` + block number |
| MMP block | `mmp_checksum` | `s_csum_seed` |
| Orphan file blocks | `ob_checksum` in tail | Dedicated `of_csum_seed` |

The directory tail checksum is cleverly disguised as a deleted directory entry (inode = 0), so old kernels without checksum support simply skip it.

### 7.3 Multi-Mount Protection (MMP)

In shared-storage environments (SAN, iSCSI), two hosts could mount the same block device simultaneously, causing catastrophic corruption. MMP guards against this using a dedicated on-disk block with a heartbeat protocol.

**Mount-time check**: Read the MMP block. If the sequence number is `EXT4_MMP_SEQ_CLEAN`, proceed. If it changed during a waiting period, another host is active -- refuse with `-EBUSY`.

**Runtime heartbeat**: A `kmmpd` kernel thread updates the MMP sequence number every `s_mmp_update_interval` seconds (default 5). On clean unmount, the sequence is set to `EXT4_MMP_SEQ_CLEAN`.

### 7.4 Orphan Inode Handling

An "orphan" inode has been unlinked from all directories but is still held open by a process. If the system crashes, these inodes leak space.

**Classic mechanism**: A singly-linked list threaded through the inode table, using `i_dtime` to store the next inode number. The head is stored in `s_last_orphan` in the superblock. Both are journaled for crash consistency.

**Modern enhancement** (orphan file): A dedicated inode with data blocks containing arrays of orphan inode numbers, with per-block concurrency using CPU-based block selection. This reduces serialization compared to the single linked list approach.

On mount, `ext4_orphan_cleanup()` walks the orphan list: inodes with `i_nlink > 0` have truncation completed; inodes with `i_nlink == 0` are deleted.

### 7.5 e2fsck and Online Fsck

**e2fsck** operates in five passes:
1. Check inodes, blocks, and sizes
2. Check directory structure
3. Check directory connectivity
4. Check reference counts
5. Check group summary information

It requires the filesystem to be unmounted. **Online fsck** is an emerging capability, providing ioctl interfaces for userspace verification without unmounting.

### 7.6 Trade-off: Bolt-on Checksumming vs. Native Checksum Design

| Aspect | ext4 | btrfs | ZFS |
|---|---|---|---|
| **Metadata checksums** | CRC32C, individually implemented per structure | CRC32C in every B-tree node | SHA-256/fletcher4 per block pointer |
| **Data checksums** | **Not checksummed** | Optional per-file CRC32C | Always-on, all blocks |
| **Algorithm choice** | CRC32C only | CRC32C only | fletcher4, SHA-256, blake3, etc. |
| **Self-healing** | No (detect only) | Yes (with RAID redundancy) | Yes (with mirror/raidz) |
| **Adoption path** | `tune2fs` flag flip, no reformat | Part of format from day one | Part of format from day one |

**ext4's bolt-on approach**: The `metadata_csum` feature was added over a decade after the original format. Every structure needed its own checksum field and verification function. Checksum placement must avoid breaking compatibility -- directory tails masquerade as directory entries, bitmap checksums live in group descriptors rather than bitmap blocks.

**The biggest gap**: Data blocks are not checksummed. Silent bit-rot in file content goes undetected. Users needing data integrity must use dm-integrity, fs-verity (read-only), or application-level checksums.

**btrfs/ZFS native approach**: Checksums are structural -- every B-tree node or block pointer carries a checksum. Data checksums come naturally. Self-healing is possible when redundant copies exist.

The fundamental trade-off: ext4 optimized for **incremental adoption** and **format stability** -- existing filesystems can enable checksums with a simple flag change. btrfs and ZFS built integrity into their core, giving stronger guarantees at the cost of flexibility and backward compatibility.

---

## Chapter 8: Design Trade-off Summary & Ecosystem Comparison

### 8.1 The Linux Filesystem Landscape

Each filesystem embodies a core design belief:

| Filesystem | Core Philosophy | Write Model | First Stable |
|------------|----------------|-------------|-------------|
| **ext4** | Evolve the proven; backwards compatibility above all | Update-in-place + journal | 2008 |
| **XFS** | Scalability for large files and parallel I/O | Update-in-place + journal | 2001 (Linux) |
| **btrfs** | All-in-one: COW, snapshots, RAID, compression | Copy-on-write | 2013 (default in SUSE) |
| **ZFS** | Paranoid data integrity; end-to-end checksums | Copy-on-write | 2005 (Solaris) |
| **bcachefs** | Modern COW with ext4-like simplicity | Copy-on-write | 2024 (merged in 6.7) |

### 8.2 Feature Comparison

```
+------------------+-------+-------+-------+-------+-----------+
|     Feature      | ext4  |  XFS  | btrfs |  ZFS  | bcachefs  |
+------------------+-------+-------+-------+-------+-----------+
| Journaling       |  Yes  |  Yes  |  N/A* |  N/A* |   N/A*    |
| Metadata csum    |  Yes  |  Yes  |  Yes  |  Yes  |   Yes     |
| Data checksums   |  No** |  No** |  Yes  |  Yes  |   Yes     |
| COW snapshots    |  No   |  No   |  Yes  |  Yes  |   Yes     |
| Built-in RAID    |  No   |  No   |  Yes  |  Yes  |   Yes     |
| Compression      |  No   |  No   |  Yes  |  Yes  |   Yes     |
| Deduplication    |  No   |  Yes  |  Yes  |  Yes  |   No      |
| Reflinks         |  No   |  Yes  |  Yes  |  No   |   Yes     |
| Encryption       |  Yes  |  No   |  No   |  Yes  |   Yes     |
| Online resize    |  Yes  |  Grow |  Yes  |  Yes  |   Yes     |
| Max volume       | 1 EiB | 8 EiB |16 EiB |256 ZiB|  1 EiB   |
| Max file         |16 TiB | 8 EiB |16 EiB |16 EiB |  1 EiB   |
| Stable for prod  |  Yes  |  Yes  |Mostly |  Yes  | Maturing  |
+------------------+-------+-------+-------+-------+-----------+

 * COW filesystems don't need traditional journals; the COW
   mechanism itself provides atomicity.
** ext4/XFS checksum metadata only, not file data blocks.
```

### 8.3 Where ext4 Wins

- **Maturity and battle-testing.** 30+ years of production exposure across ~68,000 lines of auditable code.
- **Recovery tooling.** `e2fsck` is the gold standard of filesystem repair tools. No other Linux filesystem has repair tooling this mature.
- **Simplicity.** Block groups, bitmaps, inode tables, extent trees. No COW rebalancing, no reference counting, no background scrubbing. Predictable failure modes.
- **Backwards compatibility.** Three-tiered feature flags; mounts ext2/ext3 natively; in-place upgrade via `tune2fs`.
- **Universal support.** Every Linux distribution, GRUB, systemd-boot, Android, Chrome OS.
- **Predictable performance.** No COW fragmentation over time, no garbage collection. Day 1,000 performance matches day 1.

### 8.4 Where ext4 Loses

- **No copy-on-write snapshots.** The single largest architectural limitation. Snapshots require external LVM tooling.
- **No native RAID.** Delegates all redundancy to md-raid or hardware RAID.
- **No built-in compression.** The `EXT4_FEATURE_INCOMPAT_COMPRESSION` flag was never fully implemented.
- **No data checksums.** Silent bit-rot in file data goes undetected.
- **No reflinks.** File copies always require full data duplication.
- **Scaling ceiling.** Block-group bitmap architecture creates practical limits on very large volumes compared to XFS's B+tree allocator.

### 8.5 Workload Recommendations

| Workload | Best Choice | Why |
|----------|------------|-----|
| General-purpose server / cloud VM | ext4 | Predictable, universal tooling, fast fsck |
| Boot/root filesystem | ext4 | GRUB support, ubiquitous, simple recovery |
| Database (MySQL/PostgreSQL) | ext4 or XFS | Update-in-place avoids COW penalties |
| NAS with snapshots | btrfs or ZFS | Native snapshots, compression, scrubbing |
| Large-scale parallel storage (HPC) | XFS | Designed for parallel I/O, scales to huge files |
| Containers / VM images with cloning | btrfs | Reflinks make thin provisioning trivial |
| Embedded / IoT | ext4 | Minimal overhead, smallest recovery tooling |
| Paranoid archival (bit-rot protection) | ZFS | End-to-end checksums, scrubbing, replication |

### 8.6 The Philosophical Divide

**ext4 follows the Unix philosophy:**
- Stores files. That is all.
- RAID? Use md-raid. Volume management? Use LVM. Snapshots? Use LVM snapshots. Compression? Use dm-vdo.

**btrfs/ZFS follow the integrated philosophy:**
- Stores files AND manages volumes AND does RAID AND takes snapshots AND compresses AND checksums everything.
- Fewer moving parts in the stack, but more complexity inside the filesystem.

Both approaches have merit. ext4's layered approach means each component can be debugged and replaced independently. The integrated approach means the filesystem has full knowledge of the entire storage stack.

### 8.7 Future: ext4 in a World with btrfs and bcachefs

```
The Linux filesystem spectrum
=============================================

 Simple,                                          Feature-rich,
 battle-tested                                    architecturally
                                                  ambitious
 |                                                         |
 v                                                         v
 ext4 -------- XFS -------- bcachefs -------- btrfs ------ ZFS
  |             |              |                |           |
  Update-in-    Update-in-     COW, new         COW,        COW,
  place,        place,         design,          integrated   paranoid
  30+ years     25+ years      maturing         storage      integrity
```

ext4 is not going away. Its role is evolving from "the only serious option" to "the reliable default for the common case":

- **ext4's enduring niche**: Default root filesystem for stability-focused distributions; Android and Chrome OS; cloud instance root volumes; anywhere `e2fsck` availability is non-negotiable.
- **btrfs's growing niche**: Already default on openSUSE and Fedora; container/VM hosting; NAS appliances.
- **bcachefs's potential**: Merged in Linux 6.7, aiming to combine ZFS/btrfs features with cleaner implementation. Still maturing.
- **XFS's continued strength**: Enterprise workloads with very large files and high parallelism.

ext4 is unlikely to gain COW semantics, native RAID, or data checksums -- these would require abandoning the update-in-place architecture that defines it. Instead, ext4 will continue refining what it does well: fast commits, improved error handling, better scalability within its block-group model, and tight integration with kernel features like fscrypt and fs-verity.

The ext4 superblock's feature flag architecture was designed precisely for this kind of long-lived evolution. New capabilities are added by setting new bits, not by breaking old ones. As long as Linux runs, ext4 will be there -- not because it is the most advanced filesystem, but because it is the most trusted.

ext4's position on the left of this spectrum is not a weakness -- it is a deliberate, sustainable engineering choice. In a world where most Linux boot volumes, cloud instances, and mobile devices need a filesystem that "just works," ext4 remains the answer.
