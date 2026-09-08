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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 34) `STATIC_DESTRUCTOR_REGISTER(arg_root_hash, freep);`
  - `assert` (function, line 56) `assert(name);`
  - `log_debug` (function, line 75) `log_debug("Using %s verity data device %s, hash device %s, options %s, and hash %s.", name, data_what, hash_what, options, roothash);`
  - `fprintf` (function, line 99) `fprintf(f, "Before=veritysetup.target\n" "BindsTo=%1$s %2$s\n" "After=%1$s %2$s\n", d, e);`
  - `memcpy` (function, line 256) `memcpy(&data_uuid, m, sizeof(data_uuid));`
  - `log_info` (function, line 270) `log_info("Using data device %s and hash device %s for %s.", *data_what, *hash_what, name);`
  - `fstab_test_option` (function, line 293) `return fstab_test_option(options, "x-initrd.attach\0") || STR_IN_SET(name, "root", "usr");`
  - `generator_add_symlink` (function, line 427) `return generator_add_symlink(arg_dest, dmname, "requires", n);`
  - `log_error` (function, line 462) `log_error("Failed to parse %s:%u, ignoring.", arg_veritytab, veritytab_line);`
  - `assert_se` (function, line 482) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 508) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`, `src/systemd/sd-id128.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 44) `STATIC_DESTRUCTOR_REGISTER(arg_hash, freep);`
  - `printf` (function, line 59) `printf("%s attach VOLUME DATADEVICE HASHDEVICE ROOTHASH [OPTIONS]\n" "%s detach VOLUME\n\n" "Attach or detach a verity protected block device.\n" "\nSee the %s for details.\n", program_invocation_shor`
  - `assert` (function, line 76) `assert(option);`
  - `free_and_replace` (function, line 107) `free_and_replace(arg_root_hash_signature, rhs);`
  - `log_warning` (function, line 142) `log_warning("Usage of ROOTHASHSIG positional argument is deprecated. " "Please use the option root-hash-signature=%s instead.", options);`
  - `cryptsetup_enable_logging` (function, line 383) `cryptsetup_enable_logging(cd);`
  - `log_info` (function, line 388) `log_info("Volume %s already active.", volume);`
  - `log_info_errno` (function, line 432) `log_info_errno(r, "Unable to activate verity device '%s' with root hash signature (%m), retrying without.", volume);`
  - `IOVEC_MAKE` (function, line 447) `&IOVEC_MAKE(rh, rh_size), &IOVEC_MAKE(arg_root_hash_signature, arg_root_hash_signature_size));`
  - `log_setup` (function, line 484) `log_setup();`
  - `umask` (function, line 488) `umask(0022);`
  - `dispatch_verb` (function, line 496) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 499) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/cryptsetup-util.h`, `src/shared/fstab-util.h`, `src/shared/main-func.h`, `src/shared/pcrextend-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`
