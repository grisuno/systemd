# Subsystem: integritysetup

## src/integritysetup/integrity-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_integrity_options` (function, line 27) `int parse_integrity_options(
                const char *options,
                uint32_t *ret_a...`

## src/integritysetup/integrity-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DM_MAX_KEY_SIZE` (macro, line 27)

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
