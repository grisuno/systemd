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
  - `printf` (function, line 26) `printf("%1$s [OPTIONS...]\n" "\n%5$sRequest clearing of the TPM2 from PC firmware.%6$s\n" "\n%3$sOptions:%4$s\n" " -h --help Show this help\n" " --version Show package version\n" " --graceful Exit gra`
  - `assert` (function, line 58) `assert(argc >= 0);`
  - `version` (function, line 67) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 77) `default: assert_not_reached();`
  - `log_info` (function, line 108) `log_info("Clearing TPM2 disabled, exiting early.");`
  - `log_struct` (function, line 116) `log_struct(LOG_NOTICE, LOG_MESSAGE_ID(SD_MESSAGE_TPM2_CLEAR_REQUESTED_STR), LOG_MESSAGE("Requested TPM2 clearing via PPI. Firmware will verify with user and clear TPM on reboot."));`
  - `log_setup` (function, line 125) `log_setup();`
  - `log_notice` (function, line 136) `log_notice("No complete TPM2 support detected, exiting gracefully.");`
  - `DEFINE_MAIN_FUNCTION` (function, line 142) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-messages.h`

## src/tpm2-setup/tpm2-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 18) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `generate_tpm_target_symlink` (function, line 34) `static int generate_tpm_target_symlink(void)`
  - `run` (function, line 68) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 21) `assert(key);`
  - `log_debug` (function, line 39) `log_debug("Not generating tpm2.target synchronization point, as this was explicitly turned off via kernel command line.");`
  - `assert_se` (function, line 71) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 80) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/shared/generator.h`, `src/shared/tpm2-util.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 32) `STATIC_DESTRUCTOR_REGISTER(arg_tpm2_device, freep);`
  - `printf` (function, line 48) `printf("%1$s [OPTIONS...]\n" "\n%5$sSet up the TPM2 Storage Root Key (SRK), and initialize NvPCRs.%6$s\n" "\n%3$sOptions:%4$s\n" " -h --help Show this help\n" " --version Show package version\n" " --t`
  - `assert` (function, line 87) `assert(argc >= 0);`
  - `version` (function, line 96) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 123) `default: assert_not_reached();`
  - `EVP_PKEY_free` (function, line 147) `EVP_PKEY_free(d->pkey);`
  - `Esys_Freep` (function, line 151) `Esys_Freep(&d->public);`
  - `log_debug` (function, line 192) `log_debug("SRK public key file '%s' does not exist.", path);`
  - `log_info` (function, line 242) `else log_info("SRK already stored in the TPM.");`
  - `log_notice` (function, line 282) `log_notice("Saved persistent SRK (%s) and runtime SRK differ (fingerprint %s vs. %s), updating persistent SRK.", persistent_key.path, persistent_key.fingerprint_hex, runtime_key.fingerprint_hex);`
  - `log_struct_errno` (function, line 292) `log_struct_errno(LOG_INFO, r, LOG_MESSAGE("Insufficient permissions to access TPM, not generating SRK."), LOG_MESSAGE_ID(SD_MESSAGE_SRK_ENROLLMENT_NEEDS_AUTHORIZATION_STR));`
  - `iovec_done_erase` (function, line 395) `iovec_done_erase(&c->anchor_secret);`
  - `log_error_errno` (function, line 440) `return log_error_errno(r, "Failed to extend NvPCR index with anchor secret: %m");`
  - `CONF_PATHS_NULSTR` (function, line 464) `CONF_PATHS_NULSTR("nvpcr"));`
  - `RET_GATHER` (function, line 478) `RET_GATHER(ret, setup_nvpcr_one(&c, *i));`
  - `log_setup` (function, line 512) `log_setup();`
  - `umask` (function, line 523) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 536) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `TPM2_SRK_PEM_PERSISTENT_PATH` (macro, line 34) `#define TPM2_SRK_PEM_PERSISTENT_PATH`
  - `TPM2_SRK_PEM_RUNTIME_PATH` (macro, line 36) `#define TPM2_SRK_PEM_RUNTIME_PATH`
  - `TPM2_SRK_TPM2B_PUBLIC_PERSISTENT_PATH` (macro, line 37) `#define TPM2_SRK_TPM2B_PUBLIC_PERSISTENT_PATH`
  - `TPM2_SRK_TPM2B_PUBLIC_RUNTIME_PATH` (macro, line 39) `#define TPM2_SRK_TPM2B_PUBLIC_RUNTIME_PATH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-messages.h`
