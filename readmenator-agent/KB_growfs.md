# Subsystem: growfs

## src/growfs/growfs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resize_crypt_luks_device` (function, line 28) `static int resize_crypt_luks_device(dev_t devno, const char *fstype, dev_t main_devno)`
  - `maybe_resize_underlying_device` (function, line 83) `static int maybe_resize_underlying_device(
                int mountfd,
                const cha...`
  - `help` (function, line 133) `static int help(void)`
  - `parse_argv` (function, line 154) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 200) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/btrfs-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dissect-image.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/resize-fs.h`

## src/growfs/makefs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 16) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/override/fcntl.h`, `src/shared/blockdev-util.h`, `src/shared/dissect-image.h`, `src/shared/main-func.h`, `src/shared/mkfs-util.h`
