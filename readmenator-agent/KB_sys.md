# Subsystem: sys

## src/include/musl/sys/prctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PR_SET_MDWE` (macro, line 10) `#define PR_SET_MDWE`
  - `PR_MDWE_REFUSE_EXEC_GAIN` (macro, line 14) `#define PR_MDWE_REFUSE_EXEC_GAIN`
  - `PR_SET_MEMORY_MERGE` (macro, line 18) `#define PR_SET_MEMORY_MERGE`
  - `PR_THP_DISABLE_EXCEPT_ADVISED` (macro, line 22) `#define PR_THP_DISABLE_EXCEPT_ADVISED`
- Imported by: `src/basic/argv-util.c`, `src/basic/capability-util.c`, `src/basic/memfd-util.c`, `src/basic/process-util.c`, `src/core/dbus-manager.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/main.c`, `src/core/varlink-manager.c`, `src/import/import-common.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/shared/async.c`, `src/shared/coredump-util.c`, `src/shared/nsresource.c`, `src/shared/seccomp-util.c`, `src/test/test-capability-util.c`, `src/test/test-execute.c`, `src/test/test-namespace.c`, `src/test/test-process-util.c`, `src/test/test-thp.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`

## src/include/musl/sys/stat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `stx_mnt_id` (macro, line 15) `#define stx_mnt_id`
  - `STATX_MNT_ID` (macro, line 19) `#define STATX_MNT_ID`
  - `STATX_DIOALIGN` (macro, line 22) `#define STATX_DIOALIGN`
  - `STATX_MNT_ID_UNIQUE` (macro, line 25) `#define STATX_MNT_ID_UNIQUE`
  - `STATX_SUBVOL` (macro, line 28) `#define STATX_SUBVOL`
  - `STATX_WRITE_ATOMIC` (macro, line 31) `#define STATX_WRITE_ATOMIC`
  - `STATX_DIO_READ_ALIGN` (macro, line 34) `#define STATX_DIO_READ_ALIGN`
  - `STATX_ATTR_COMPRESSED` (macro, line 38) `#define STATX_ATTR_COMPRESSED`
  - `STATX_ATTR_IMMUTABLE` (macro, line 41) `#define STATX_ATTR_IMMUTABLE`
  - `STATX_ATTR_APPEND` (macro, line 44) `#define STATX_ATTR_APPEND`
  - `STATX_ATTR_NODUMP` (macro, line 47) `#define STATX_ATTR_NODUMP`
  - `STATX_ATTR_ENCRYPTED` (macro, line 50) `#define STATX_ATTR_ENCRYPTED`
  - `STATX_ATTR_AUTOMOUNT` (macro, line 53) `#define STATX_ATTR_AUTOMOUNT`
  - `STATX_ATTR_MOUNT_ROOT` (macro, line 56) `#define STATX_ATTR_MOUNT_ROOT`
  - `STATX_ATTR_VERITY` (macro, line 59) `#define STATX_ATTR_VERITY`
  - `STATX_ATTR_DAX` (macro, line 62) `#define STATX_ATTR_DAX`
  - `STATX_ATTR_WRITE_ATOMIC` (macro, line 65) `#define STATX_ATTR_WRITE_ATOMIC`
- Depends on: `src/include/uapi/linux/stddef.h`
