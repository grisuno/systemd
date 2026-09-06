# Subsystem: mtd_probe

## src/udev/mtd_probe/mtd_probe.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 35) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 66) `static int run(int argc, char** argv)`

## src/udev/mtd_probe/mtd_probe.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `sm_oob` (struct, line 28)
  - `SM_SECTOR_SIZE` (macro, line 39)
  - `SM_OOB_SIZE` (macro, line 42)
  - `SM_MAX_ZONE_SIZE` (macro, line 46)
  - `SM_SMALL_PAGE` (macro, line 49)
  - `SM_SMALL_OOB_SIZE` (macro, line 50)

## src/udev/mtd_probe/probe_smartmedia.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `probe_smart_media` (function, line 33) `int probe_smart_media(int mtd_fd, mtd_info_t* info)`
