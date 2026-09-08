# Subsystem: integritysetup

## src/integritysetup/integrity-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_integrity_options` (function, line 27) `int parse_integrity_options(
                const char *options,
                uint32_t *ret_a...`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 25) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(integrity_algorithm, IntegrityAlgorithm);`
  - `log_warning` (function, line 64) `log_warning("Encountered unknown mode option '%s', ignoring.", val);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/percent-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/integritysetup/integrity-util.h`, `src/shared/cryptsetup-util.h`

## src/integritysetup/integrity-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `parse_integrity_options` (function, line 19) `int parse_integrity_options( const char *options, uint32_t *ret_activate_flags, int *ret_percent, usec_t *ret_commit_time, char **ret_data_device, IntegrityAlgorithm *ret_integrity_alg);`
  - `DM_MAX_KEY_SIZE` (macro, line 27) `#define DM_MAX_KEY_SIZE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`

## src/integritysetup/integritysetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `create_disk` (function, line 21) `static int create_disk(
                const char *name,
                const char *device,
   ...`
  - `add_integritytab_devices` (function, line 129) `static int add_integritytab_devices(void)`
  - `run` (function, line 176) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 33) `assert(name);`
  - `fprintf` (function, line 75) `fprintf(f, "[Unit]\n" "Description=Integrity Setup for %%I\n" "Documentation=man:integritytab(5) man:systemd-integritysetup-generator(8) man:systemd-integritysetup@.service(8)\n" "SourcePath=%s\n" "De`
  - `generator_add_symlink` (function, line 127) `return generator_add_symlink(arg_dest, dmname, "requires", n);`
  - `log_error` (function, line 159) `log_error("Failed to parse %s:%u, ignoring.", arg_integritytab, integritytab_line);`
  - `assert_se` (function, line 178) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 184) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/integritysetup/integrity-util.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`

## src/integritysetup/integritysetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 42) `static int help(void)`
  - `load_key_file` (function, line 61) `static int load_key_file(
                const char *key_file,
                void **ret_key_fi...`
  - `integrity_algorithm_select` (function, line 88) `static const char *integrity_algorithm_select(const void *key_file_buf)`
  - `verb_attach` (function, line 96) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 163) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 191) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 25) `STATIC_DESTRUCTOR_REGISTER(arg_existing_data_device, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 40) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(dm_integrity_algorithm, IntegrityAlgorithm);`
  - `printf` (function, line 50) `printf("%s attach VOLUME DEVICE [HMAC_KEY_FILE|-] [OPTIONS]\n" "%s detach VOLUME\n\n" "Attach or detach an integrity protected block device.\n" "\nSee the %s for details.\n", program_invocation_short_`
  - `dm_integrity_algorithm_to_string` (function, line 93) `return dm_integrity_algorithm_to_string(a);`
  - `assert` (function, line 105) `assert(argc >= 3 && argc <= 5);`
  - `cryptsetup_enable_logging` (function, line 132) `cryptsetup_enable_logging(cd);`
  - `log_info` (function, line 137) `log_info("Volume %s already active.", volume);`
  - `log_setup` (function, line 195) `log_setup();`
  - `umask` (function, line 199) `umask(0022);`
  - `dispatch_verb` (function, line 207) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 210) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/integritysetup/integrity-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`
