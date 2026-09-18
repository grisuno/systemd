# Subsystem: integritysetup

## src/integritysetup/integrity-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_integrity_options` (function, line 28) `int parse_integrity_options(
                const char *options,
                uint32_t *ret_a...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/percent-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/integritysetup/integrity-util.h`, `src/shared/cryptsetup-util.h`

## src/integritysetup/integrity-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `parse_integrity_options` (function, line 20) `int parse_integrity_options( const char *options, uint32_t *ret_activate_flags, int *ret_percent, usec_t *ret_commit_time, char **ret_data_device, IntegrityAlgorithm *ret_integrity_alg);`
  - `DM_MAX_KEY_SIZE` (macro, line 28) `#define DM_MAX_KEY_SIZE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`

## src/integritysetup/integritysetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `create_disk` (function, line 22) `static int create_disk(
                const char *name,
                const char *device,
   ...`
  - `add_integritytab_devices` (function, line 130) `static int add_integritytab_devices(void)`
  - `run` (function, line 177) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/integritysetup/integrity-util.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`

## src/integritysetup/integritysetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 43) `static int help(void)`
  - `load_key_file` (function, line 62) `static int load_key_file(
                const char *key_file,
                void **ret_key_fi...`
  - `integrity_algorithm_select` (function, line 89) `static const char *integrity_algorithm_select(const void *key_file_buf)`
  - `verb_attach` (function, line 97) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 164) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 192) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/integritysetup/integrity-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`
