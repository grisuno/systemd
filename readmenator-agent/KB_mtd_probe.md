# Subsystem: mtd_probe

## src/udev/mtd_probe/mtd_probe.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 36) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 67) `static int run(int argc, char** argv)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/main-func.h`, `src/udev/mtd_probe/mtd_probe.h`

## src/udev/mtd_probe/mtd_probe.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `sm_oob` (struct, line 28)
  - `probe_smart_media` (function, line 52) `int probe_smart_media(int mtd_fd, mtd_info_t *info);`
  - `SM_SECTOR_SIZE` (macro, line 39) `#define SM_SECTOR_SIZE`
  - `SM_OOB_SIZE` (macro, line 42) `#define SM_OOB_SIZE`
  - `SM_MAX_ZONE_SIZE` (macro, line 46) `#define SM_MAX_ZONE_SIZE`
  - `SM_SMALL_PAGE` (macro, line 49) `#define SM_SMALL_PAGE`
  - `SM_SMALL_OOB_SIZE` (macro, line 50) `#define SM_SMALL_OOB_SIZE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/mtd_probe/mtd_probe.c`, `src/udev/mtd_probe/probe_smartmedia.c`

## src/udev/mtd_probe/probe_smartmedia.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `probe_smart_media` (function, line 34) `int probe_smart_media(int mtd_fd, mtd_info_t* info)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/udev/mtd_probe/mtd_probe.h`
