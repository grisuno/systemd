# Subsystem: growfs

## src/growfs/growfs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resize_crypt_luks_device` (function, line 28) `static int resize_crypt_luks_device(dev_t devno, const char *fstype, dev_t main_devno)`
  - `maybe_resize_underlying_device` (function, line 82) `static int maybe_resize_underlying_device(
                int mountfd,
                const cha...`
  - `help` (function, line 132) `static int help(void)`
  - `parse_argv` (function, line 153) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 199) `static int run(int argc, char *argv[])`
  - `log_debug` (function, line 48) `log_debug("%s is %"PRIu64" bytes", main_devpath, size);`
  - `cryptsetup_enable_logging` (function, line 59) `cryptsetup_enable_logging(cd);`
  - `assert` (function, line 91) `assert(mountfd >= 0);`
  - `printf` (function, line 140) `printf("%s [OPTIONS...] /path/to/mountpoint\n\n" "Grow filesystem or encrypted payload to device size.\n\n" "Options:\n" " -h --help Show this help and exit\n" " --version Print version string and exi`
  - `version` (function, line 175) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 185) `default: assert_not_reached();`
  - `log_setup` (function, line 206) `log_setup();`
  - `log_info` (function, line 257) `else log_info("Successfully resized \"%s\" to %s bytes (%"PRIu64" bytes lost due to blocksize).", arg_target, FORMAT_BYTES(newsize), size - newsize);`
  - `DEFINE_MAIN_FUNCTION` (function, line 264) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/btrfs-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dissect-image.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/resize-fs.h`

## src/growfs/makefs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 22) `log_setup();`
  - `log_debug` (function, line 48) `log_debug("%s is not a block device, no need to lock.", device);`
  - `log_info` (function, line 56) `log_info("'%s' is not empty (contains file system of type %s), exiting.", device, detected);`
  - `make_filesystem` (function, line 67) `return make_filesystem(device, fstype, label, /* root= */ NULL, uuid, MKFS_DISCARD | MKFS_QUIET, /* sector_size= */ 0, /* compression= */ NULL, /* compression_level= */ NULL, /* extra_mkfs_options= */`
  - `DEFINE_MAIN_FUNCTION` (function, line 79) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/override/fcntl.h`, `src/shared/blockdev-util.h`, `src/shared/dissect-image.h`, `src/shared/main-func.h`, `src/shared/mkfs-util.h`
