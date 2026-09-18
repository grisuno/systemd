# Subsystem: linux

## src/include/override/linux/audit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AUDIT_SERVICE_START` (macro, line 18) `#  define AUDIT_SERVICE_START`
  - `AUDIT_SERVICE_STOP` (macro, line 24) `#  define AUDIT_SERVICE_STOP`
  - `MAX_AUDIT_MESSAGE_LENGTH` (macro, line 30) `#  define MAX_AUDIT_MESSAGE_LENGTH`
- Imported by: `src/core/service.c`, `src/journal/journald-audit.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-journal/test-audit-type.c`, `src/shared/libaudit-util.c`

## src/include/override/linux/bpf_insn.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BPF_JMP_A` (macro, line 8) `#define BPF_JMP_A(OFF)`

## src/include/override/linux/fs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EXT4_IOC_RESIZE_FS` (macro, line 8) `#define EXT4_IOC_RESIZE_FS`
  - `FILEID_KERNFS` (macro, line 13) `#define FILEID_KERNFS`

## src/include/override/linux/keyctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `key_serial_t` (type_alias, line 10) `typedef int32_t key_serial_t;`
  - `KEY_POS_VIEW` (macro, line 13) `#  define KEY_POS_VIEW`
  - `KEY_POS_READ` (macro, line 14) `#  define KEY_POS_READ`
  - `KEY_POS_WRITE` (macro, line 15) `#  define KEY_POS_WRITE`
  - `KEY_POS_SEARCH` (macro, line 16) `#  define KEY_POS_SEARCH`
  - `KEY_POS_LINK` (macro, line 17) `#  define KEY_POS_LINK`
  - `KEY_POS_SETATTR` (macro, line 18) `#  define KEY_POS_SETATTR`
  - `KEY_POS_ALL` (macro, line 19) `#  define KEY_POS_ALL`
  - `KEY_USR_VIEW` (macro, line 21) `#  define KEY_USR_VIEW`
  - `KEY_USR_READ` (macro, line 22) `#  define KEY_USR_READ`
  - `KEY_USR_WRITE` (macro, line 23) `#  define KEY_USR_WRITE`
  - `KEY_USR_SEARCH` (macro, line 24) `#  define KEY_USR_SEARCH`
  - `KEY_USR_LINK` (macro, line 25) `#  define KEY_USR_LINK`
  - `KEY_USR_SETATTR` (macro, line 26) `#  define KEY_USR_SETATTR`
  - `KEY_USR_ALL` (macro, line 27) `#  define KEY_USR_ALL`
  - `KEY_GRP_VIEW` (macro, line 29) `#  define KEY_GRP_VIEW`
  - `KEY_GRP_READ` (macro, line 30) `#  define KEY_GRP_READ`
  - `KEY_GRP_WRITE` (macro, line 31) `#  define KEY_GRP_WRITE`
  - `KEY_GRP_SEARCH` (macro, line 32) `#  define KEY_GRP_SEARCH`
  - `KEY_GRP_LINK` (macro, line 33) `#  define KEY_GRP_LINK`
  - `KEY_GRP_SETATTR` (macro, line 34) `#  define KEY_GRP_SETATTR`
  - `KEY_GRP_ALL` (macro, line 35) `#  define KEY_GRP_ALL`
  - `KEY_OTH_VIEW` (macro, line 37) `#  define KEY_OTH_VIEW`
  - `KEY_OTH_READ` (macro, line 38) `#  define KEY_OTH_READ`
  - `KEY_OTH_WRITE` (macro, line 39) `#  define KEY_OTH_WRITE`
  - `KEY_OTH_SEARCH` (macro, line 40) `#  define KEY_OTH_SEARCH`
  - `KEY_OTH_LINK` (macro, line 41) `#  define KEY_OTH_LINK`
  - `KEY_OTH_SETATTR` (macro, line 42) `#  define KEY_OTH_SETATTR`
  - `KEY_OTH_ALL` (macro, line 43) `#  define KEY_OTH_ALL`

## src/include/override/linux/magic.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MQUEUE_MAGIC` (macro, line 10) `#  define MQUEUE_MAGIC`
  - `BALLOON_KVM_MAGIC` (macro, line 17) `#  define BALLOON_KVM_MAGIC`
  - `ZSMALLOC_MAGIC` (macro, line 24) `#  define ZSMALLOC_MAGIC`
  - `Z3FOLD_MAGIC` (macro, line 31) `#  define Z3FOLD_MAGIC`
  - `PPC_CMM_MAGIC` (macro, line 38) `#  define PPC_CMM_MAGIC`
  - `SHIFTFS_MAGIC` (macro, line 45) `#  define SHIFTFS_MAGIC`
  - `FUSE_CTL_SUPER_MAGIC` (macro, line 52) `#  define FUSE_CTL_SUPER_MAGIC`
  - `ORANGEFS_DEVREQ_MAGIC` (macro, line 59) `#  define ORANGEFS_DEVREQ_MAGIC`
  - `GFS2_MAGIC` (macro, line 66) `#  define GFS2_MAGIC`
  - `CONFIGFS_MAGIC` (macro, line 73) `#  define CONFIGFS_MAGIC`
  - `VBOXSF_SUPER_MAGIC` (macro, line 80) `#  define VBOXSF_SUPER_MAGIC`
  - `RPC_PIPEFS_SUPER_MAGIC` (macro, line 87) `#  define RPC_PIPEFS_SUPER_MAGIC`
  - `NTFS_SB_MAGIC` (macro, line 94) `#  define NTFS_SB_MAGIC`
  - `NTFS3_SUPER_MAGIC` (macro, line 101) `#  define NTFS3_SUPER_MAGIC`

## src/include/override/linux/nsfs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PROC_IPC_INIT_INO` (macro, line 9) `#define PROC_IPC_INIT_INO`
  - `PROC_UTS_INIT_INO` (macro, line 10) `#define PROC_UTS_INIT_INO`
  - `PROC_USER_INIT_INO` (macro, line 11) `#define PROC_USER_INIT_INO`
  - `PROC_PID_INIT_INO` (macro, line 12) `#define PROC_PID_INIT_INO`
  - `PROC_CGROUP_INIT_INO` (macro, line 13) `#define PROC_CGROUP_INIT_INO`
  - `PROC_TIME_INIT_INO` (macro, line 14) `#define PROC_TIME_INIT_INO`
- Imported by: `src/basic/namespace-util.c`, `src/nsresourced/nsresourcework.c`

## src/include/override/linux/sctp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Imported by: `src/core/socket.c`

## src/include/override/linux/xfs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `xfs_fsop_geom` (struct, line 13)
  - `xfs_growfs_data` (struct, line 41)
  - `blocksize` (type_alias, line 12) `typedef struct xfs_fsop_geom { uint32_t blocksize;`
  - `newblocks` (type_alias, line 40) `typedef struct xfs_growfs_data { uint64_t newblocks;`
  - `XFS_IOC_FSGEOMETRY` (macro, line 11) `#define XFS_IOC_FSGEOMETRY`
  - `XFS_IOC_FSGROWFSDATA` (macro, line 39) `#define XFS_IOC_FSGROWFSDATA`
- Depends on: `src/include/uapi/linux/hdlc/ioctl.h`
- Imported by: `src/shared/resize-fs.c`
