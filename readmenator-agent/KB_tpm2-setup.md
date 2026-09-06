# Subsystem: tpm2-setup

## src/tpm2-setup/tpm2-clear.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 18) `static int help(void)`
  - `parse_argv` (function, line 43) `static int parse_argv(int argc, char *argv[])`
  - `request_tpm2_clear` (function, line 87) `static int request_tpm2_clear(void)`
  - `run` (function, line 122) `static int run(int argc, char *argv[])`

## src/tpm2-setup/tpm2-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 18) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `generate_tpm_target_symlink` (function, line 34) `static int generate_tpm_target_symlink(void)`
  - `run` (function, line 68) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/tpm2-setup/tpm2-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `public_key_data` (struct, line 134)
  - `SetupNvPCRContext` (struct, line 386)
  - `help` (function, line 40) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 68) `static int parse_argv(int argc, char *argv[])`
  - `public_key_data_done` (function, line 142) `static void public_key_data_done(struct public_key_data *d)`
  - `public_key_make_fingerprint` (function, line 159) `static int public_key_make_fingerprint(struct public_key_data *d)`
  - `load_public_key_disk` (function, line 178) `static int load_public_key_disk(const char *path, struct public_key_data *ret)`
  - `load_public_key_tpm2` (function, line 217) `static int load_public_key_tpm2(struct public_key_data *ret)`
  - `setup_srk` (function, line 260) `static int setup_srk(void)`
  - `setup_nvpcr_context_done` (function, line 392) `static void setup_nvpcr_context_done(SetupNvPCRContext *c)`
  - `setup_nvpcr_one` (function, line 400) `static int setup_nvpcr_one(
                SetupNvPCRContext *c,
                const char *name)`
  - `setup_nvpcr` (function, line 453) `static int setup_nvpcr(void)`
  - `STRV_FOREACH` (function, line 469) `STRV_FOREACH(i, l)`
  - `run` (function, line 509) `static int run(int argc, char *argv[])`
  - `TPM2_SRK_PEM_PERSISTENT_PATH` (macro, line 34)
  - `TPM2_SRK_PEM_RUNTIME_PATH` (macro, line 36)
  - `TPM2_SRK_TPM2B_PUBLIC_PERSISTENT_PATH` (macro, line 37)
  - `TPM2_SRK_TPM2B_PUBLIC_RUNTIME_PATH` (macro, line 39)
