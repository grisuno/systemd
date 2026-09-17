# Subsystem: tpm2-setup

## src/tpm2-setup/tpm2-clear.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 19) `static int help(void)`
  - `parse_argv` (function, line 44) `static int parse_argv(int argc, char *argv[])`
  - `request_tpm2_clear` (function, line 88) `static int request_tpm2_clear(void)`
  - `run` (function, line 123) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-messages.h`

## src/tpm2-setup/tpm2-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 19) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `generate_tpm_target_symlink` (function, line 35) `static int generate_tpm_target_symlink(void)`
  - `run` (function, line 69) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/shared/generator.h`, `src/shared/tpm2-util.h`

## src/tpm2-setup/tpm2-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `public_key_data` (struct, line 134)
  - `SetupNvPCRContext` (struct, line 386)
  - `help` (function, line 41) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 69) `static int parse_argv(int argc, char *argv[])`
  - `public_key_data_done` (function, line 143) `static void public_key_data_done(struct public_key_data *d)`
  - `public_key_make_fingerprint` (function, line 160) `static int public_key_make_fingerprint(struct public_key_data *d)`
  - `load_public_key_disk` (function, line 179) `static int load_public_key_disk(const char *path, struct public_key_data *ret)`
  - `load_public_key_tpm2` (function, line 218) `static int load_public_key_tpm2(struct public_key_data *ret)`
  - `setup_srk` (function, line 261) `static int setup_srk(void)`
  - `setup_nvpcr_context_done` (function, line 393) `static void setup_nvpcr_context_done(SetupNvPCRContext *c)`
  - `setup_nvpcr_one` (function, line 401) `static int setup_nvpcr_one(
                SetupNvPCRContext *c,
                const char *name)`
  - `setup_nvpcr` (function, line 454) `static int setup_nvpcr(void)`
  - `STRV_FOREACH` (function, line 469) `STRV_FOREACH(i, l)`
  - `run` (function, line 510) `static int run(int argc, char *argv[])`
  - `TPM2_SRK_PEM_PERSISTENT_PATH` (macro, line 35) `#define TPM2_SRK_PEM_PERSISTENT_PATH`
  - `TPM2_SRK_PEM_RUNTIME_PATH` (macro, line 36) `#define TPM2_SRK_PEM_RUNTIME_PATH`
  - `TPM2_SRK_TPM2B_PUBLIC_PERSISTENT_PATH` (macro, line 38) `#define TPM2_SRK_TPM2B_PUBLIC_PERSISTENT_PATH`
  - `TPM2_SRK_TPM2B_PUBLIC_RUNTIME_PATH` (macro, line 39) `#define TPM2_SRK_TPM2B_PUBLIC_RUNTIME_PATH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-messages.h`
