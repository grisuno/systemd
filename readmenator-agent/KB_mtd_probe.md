# Subsystem: mtd_probe

## src/udev/mtd_probe/mtd_probe.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 35) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 66) `static int run(int argc, char** argv)`
  - `printf` (function, line 47) `printf("%s /dev/mtd[n]\n\n" " -h --help Show this help text\n" " --version Show package version\n", program_invocation_short_name);`
  - `version` (function, line 53) `return version();`
  - `assert_not_reached` (function, line 56) `default: assert_not_reached();`
  - `log_full_errno` (function, line 79) `log_full_errno(ignore ? LOG_DEBUG : LOG_WARNING, errno, "Failed to open device node '%s'%s: %m", argv[1], ignore ? ", ignoring" : "");`
  - `probe_smart_media` (function, line 87) `return probe_smart_media(mtd_fd, &mtd_info);`
  - `DEFINE_MAIN_FUNCTION` (function, line 90) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/main-func.h`, `src/udev/mtd_probe/mtd_probe.h`

## src/udev/mtd_probe/mtd_probe.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `sm_oob` (struct, line 28)
  - `probe_smart_media` (function, line 51) `int probe_smart_media(int mtd_fd, mtd_info_t *info);`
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
  - `probe_smart_media` (function, line 33) `int probe_smart_media(int mtd_fd, mtd_info_t* info)`
  - `printf` (function, line 88) `printf("MTD_FTL=smartmedia\n");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/udev/mtd_probe/mtd_probe.h`
