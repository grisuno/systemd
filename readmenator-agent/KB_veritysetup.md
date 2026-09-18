# Subsystem: veritysetup

## src/veritysetup/veritysetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `create_special_device` (function, line 44) `static int create_special_device(
                const char *name,
                const char *r...`
  - `create_root_device` (function, line 121) `static int create_root_device(void)`
  - `create_usr_device` (function, line 125) `static int create_usr_device(void)`
  - `parse_proc_cmdline_item` (function, line 129) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `determine_device` (function, line 226) `static int determine_device(
                const char *name,
                const char *hash,
...`
  - `determine_devices` (function, line 276) `static int determine_devices(void)`
  - `attach_in_initrd` (function, line 286) `static bool attach_in_initrd(const char *name, const char *options)`
  - `create_veritytab_device` (function, line 298) `static int create_veritytab_device(
                const char *name,
                const char ...`
  - `add_veritytab_devices` (function, line 430) `static int add_veritytab_devices(void)`
  - `run` (function, line 480) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`, `src/systemd/sd-id128.h`

## src/veritysetup/veritysetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 52) `static int help(void)`
  - `parse_roothashsig_option` (function, line 71) `static int parse_roothashsig_option(const char *option, bool strict)`
  - `parse_block_size` (function, line 115) `static int parse_block_size(const char *t, uint64_t *size)`
  - `parse_options` (function, line 134) `static int parse_options(const char *options)`
  - `verb_attach` (function, line 319) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 453) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 481) `static int run(int argc, char *argv[])`
  - `IOVEC_MAKE` (function, line 447) `&IOVEC_MAKE(rh, rh_size), &IOVEC_MAKE(arg_root_hash_signature, arg_root_hash_signature_size));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/cryptsetup-util.h`, `src/shared/fstab-util.h`, `src/shared/main-func.h`, `src/shared/pcrextend-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`
