# Subsystem: veritysetup

## src/veritysetup/veritysetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `create_special_device` (function, line 43) `static int create_special_device(
                const char *name,
                const char *r...`
  - `create_root_device` (function, line 120) `static int create_root_device(void)`
  - `create_usr_device` (function, line 124) `static int create_usr_device(void)`
  - `parse_proc_cmdline_item` (function, line 128) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `determine_device` (function, line 225) `static int determine_device(
                const char *name,
                const char *hash,
...`
  - `determine_devices` (function, line 275) `static int determine_devices(void)`
  - `attach_in_initrd` (function, line 285) `static bool attach_in_initrd(const char *name, const char *options)`
  - `create_veritytab_device` (function, line 297) `static int create_veritytab_device(
                const char *name,
                const char ...`
  - `add_veritytab_devices` (function, line 429) `static int add_veritytab_devices(void)`
  - `run` (function, line 479) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/veritysetup/veritysetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 51) `static int help(void)`
  - `parse_roothashsig_option` (function, line 70) `static int parse_roothashsig_option(const char *option, bool strict)`
  - `parse_block_size` (function, line 114) `static int parse_block_size(const char *t, uint64_t *size)`
  - `parse_options` (function, line 133) `static int parse_options(const char *options)`
  - `verb_attach` (function, line 318) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 452) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 480) `static int run(int argc, char *argv[])`
