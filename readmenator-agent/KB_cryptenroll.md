# Subsystem: cryptenroll

## src/cryptenroll/cryptenroll-fido2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_volume_key_fido2` (function, line 16) `int load_volume_key_fido2(
                struct crypt_device *cd,
                const char *c...`
  - `enroll_fido2` (function, line 72) `int enroll_fido2(
                struct crypt_device *cd,
                const struct iovec *vo...`
  - `assert_se` (function, line 30) `assert_se(cd);`
  - `log_debug_errno` (function, line 69) `return log_debug_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "FIDO2 unlocking not supported.");`
  - `SD_JSON_BUILD_PAIR` (function, line 158) `SD_JSON_BUILD_PAIR("type", JSON_BUILD_CONST_STRING("systemd-fido2")), SD_JSON_BUILD_PAIR("keyslots", SD_JSON_BUILD_ARRAY(SD_JSON_BUILD_STRING(keyslot_as_string))), SD_JSON_BUILD_PAIR("fido2-credential`
  - `fflush` (function, line 182) `fflush(stdout);`
  - `fprintf` (function, line 184) `fprintf(stderr, "A FIDO2 credential has been registered for this volume:\n\n" " %s%sfido2-cid=%s", emoji_enabled() ? glyph(GLYPH_LOCK_AND_KEY) : "", emoji_enabled() ? " " : "", ansi_highlight());`
  - `fputs` (function, line 191) `fputs(base64_encoded_cid, stdout);`
  - `fputc` (function, line 197) `fputc('\n', stdout);`
  - `log_info` (function, line 208) `log_info("New FIDO2 token enrolled as key slot %i.", keyslot);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/basic/string-util.h`, `src/cryptenroll/cryptenroll-fido2.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-fido2.h`, `src/shared/cryptsetup-util.h`, `src/shared/fido2-util.h`, `src/shared/libfido2-util.h`, `src/shared/pretty-print.h`

## src/cryptenroll/cryptenroll-fido2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_fido2` (function, line 5) `int load_volume_key_fido2(struct crypt_device *cd, const char *cd_node, const char *device, void *ret_vk, size_t *ret_vks);`
  - `enroll_fido2` (function, line 7) `int enroll_fido2(struct crypt_device *cd, const struct iovec *volume_key, const char *device, Fido2EnrollFlags lock_with, int cred_alg, const char *salt_file, bool parameters_in_header);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `keyslot_metadata` (struct, line 14)
  - `list_enrolled` (function, line 18) `int list_enrolled(struct crypt_device *cd)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 78) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `assert` (function, line 25) `assert(cd);`
  - `assert_se` (function, line 29) `assert_se((slot_max = crypt_keyslot_max(CRYPT_LUKS2)) > 0);`
  - `log_warning_errno` (function, line 57) `log_warning_errno(r, "Failed to read JSON token data off disk, ignoring: %m");`
  - `log_warning` (function, line 63) `log_warning("Token JSON data lacks type field, ignoring.");`
  - `log_info` (function, line 124) `log_info("No slots found.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/cryptenroll/cryptenroll-list.h`, `src/cryptenroll/cryptenroll.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/cryptenroll/cryptenroll-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `list_enrolled` (function, line 5) `int list_enrolled(struct crypt_device *cd);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_volume_key_password` (function, line 15) `int load_volume_key_password(
                struct crypt_device *cd,
                const char...`
  - `STRV_FOREACH` (function, line 83) `STRV_FOREACH(p, passwords)`
  - `enroll_password` (function, line 104) `int enroll_password(
                struct crypt_device *cd,
                const struct iovec ...`
  - `assert_se` (function, line 24) `assert_se(cd);`
  - `strlen` (function, line 40) `strlen(envpw));`
  - `log_error_errno` (function, line 96) `log_error_errno(r, "Password not correct, please try again: %m");`
  - `assert` (function, line 113) `assert(cd);`
  - `free` (function, line 167) `free(question);`
  - `log_error` (function, line 186) `log_error("Password didn't match, try again.");`
  - `log_info` (function, line 208) `log_info("New password enrolled as key slot %i.", keyslot);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/cryptenroll/cryptenroll-password.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-util.h`, `src/shared/password-quality-util.h`

## src/cryptenroll/cryptenroll-password.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_password` (function, line 5) `int load_volume_key_password(struct crypt_device *cd, const char* cd_node, void *ret_vk, size_t *ret_vks);`
  - `enroll_password` (function, line 7) `int enroll_password(struct crypt_device *cd, const struct iovec *volume_key);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-pkcs11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uri_set_private_class` (function, line 12) `static int uri_set_private_class(const char *uri, char **ret_uri)`
  - `enroll_pkcs11` (function, line 36) `int enroll_pkcs11(struct crypt_device *cd, const struct iovec *volume_key,const char *uri)`
  - `assert_se` (function, line 49) `assert_se(cd);`
  - `SD_JSON_BUILD_PAIR` (function, line 102) `SD_JSON_BUILD_PAIR("type", JSON_BUILD_CONST_STRING("systemd-pkcs11")), SD_JSON_BUILD_PAIR("keyslots", SD_JSON_BUILD_ARRAY(SD_JSON_BUILD_STRING(keyslot_as_string))), SD_JSON_BUILD_PAIR_STRING("pkcs11-u`
  - `log_info` (function, line 112) `log_info("New PKCS#11 token enrolled as key slot %i.", keyslot);`
  - `log_debug_errno` (function, line 116) `return log_debug_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "PKCS#11 key enrollment not supported.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/cryptenroll/cryptenroll-pkcs11.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/openssl-util.h`, `src/shared/pkcs11-util.h`

## src/cryptenroll/cryptenroll-pkcs11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `enroll_pkcs11` (function, line 5) `int enroll_pkcs11(struct crypt_device *cd, const struct iovec *volume_key, const char *uri);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-pkcs11.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-recovery.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enroll_recovery` (function, line 13) `int enroll_recovery(
                struct crypt_device *cd,
                const struct iovec ...`
  - `assert_se` (function, line 23) `assert_se(cd);`
  - `strlen` (function, line 43) `strlen(password));`
  - `fflush` (function, line 46) `fflush(stdout);`
  - `fprintf` (function, line 48) `fprintf(stderr, "A secret recovery key has been generated for this volume:\n\n" " %s%s%s", emoji_enabled() ? glyph(GLYPH_LOCK_AND_KEY) : "", emoji_enabled() ? " " : "", ansi_highlight());`
  - `fputs` (function, line 55) `fputs(password, stdout);`
  - `fputc` (function, line 61) `fputc('\n', stdout);`
  - `SD_JSON_BUILD_PAIR` (function, line 79) `SD_JSON_BUILD_PAIR("type", JSON_BUILD_CONST_STRING("systemd-recovery")), SD_JSON_BUILD_PAIR("keyslots", SD_JSON_BUILD_ARRAY(SD_JSON_BUILD_STRING(keyslot_as_string))));`
  - `log_error_errno` (function, line 82) `log_error_errno(r, "Failed to prepare recovery key JSON token object: %m");`
  - `log_info` (function, line 91) `log_info("New recovery key enrolled as key slot %i.", keyslot);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/cryptenroll/cryptenroll-recovery.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/qrcode-util.h`, `src/shared/recovery-key.h`

## src/cryptenroll/cryptenroll-recovery.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `enroll_recovery` (function, line 5) `int enroll_recovery(struct crypt_device *cd, const struct iovec *volume_key);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-recovery.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-tpm2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `search_policy_hash` (function, line 22) `static int search_policy_hash(
                struct crypt_device *cd,
                const str...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 67) `JSON_VARIANT_ARRAY_FOREACH(i, w)`
  - `get_pin` (function, line 101) `static int get_pin(char **ret_pin_str, TPM2Flags *ret_flags)`
  - `load_volume_key_tpm2` (function, line 170) `int load_volume_key_tpm2(
                struct crypt_device *cd,
                const char *cd...`
  - `enroll_tpm2` (function, line 290) `int enroll_tpm2(struct crypt_device *cd,
                const struct iovec *volume_key,
        ...`
  - `assert` (function, line 28) `assert(cd);`
  - `log_warning_errno` (function, line 51) `log_warning_errno(keyslot, "Failed to determine keyslot of JSON token %i, skipping: %m", token);`
  - `log_error` (function, line 159) `log_error("PINs didn't match, please try again!");`
  - `assert_se` (function, line 183) `assert_se(cd);`
  - `CLEANUP_ARRAY` (function, line 200) `CLEANUP_ARRAY(policy_hash, n_policy_hash, iovec_array_free);`
  - `log_debug_errno` (function, line 287) `return log_debug_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "TPM2 unlocking not supported.");`
  - `CLEANUP_ERASE` (function, line 324) `CLEANUP_ERASE(binary_salt);`
  - `iovec_is_set` (function, line 466) `iovec_is_set(&pubkey) ? &public : NULL, use_pin, pcrlock_path && !iovec_is_set(&pubkey) ? &pcrlock_policy : NULL, policy_hash + 0);`
  - `log_debug` (function, line 538) `log_debug("This PCR set is already enrolled, re-enrolling anyway to update PIN.");`
  - `log_info` (function, line 541) `log_info("This PCR set is already enrolled, executing no operation.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/strv.h`, `src/cryptenroll/cryptenroll-tpm2.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-tpm2.h`, `src/shared/cryptsetup-util.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-json.h`

## src/cryptenroll/cryptenroll-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_tpm2` (function, line 5) `int load_volume_key_tpm2(struct crypt_device *cd, const char *cd_node, const char *device, void *ret_vk, size_t *ret_vks);`
  - `enroll_tpm2` (function, line 7) `int enroll_tpm2(struct crypt_device *cd, const struct iovec *volume_key, const char *device, uint32_t seal_key_handle, const char *device_key, Tpm2PCRValue *hash_pcr_values, size_t n_hash_pcr_values, `
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-wipe.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_all_slots` (function, line 12) `static int find_all_slots(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `find_empty_passphrase_slots` (function, line 40) `static int find_empty_passphrase_slots(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `find_slots_by_mask` (function, line 86) `static int find_slots_by_mask(
                struct crypt_device *cd,
                Set *wipe...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 130) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `find_slot_tokens` (function, line 192) `static int find_slot_tokens(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots, Set *wipe_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 224) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 251) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `slots_remain` (function, line 271) `static bool slots_remain(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `wipe_slots` (function, line 298) `int wipe_slots(struct crypt_device *cd,
               const int explicit_slots[],
              ...`
  - `SET_FOREACH` (function, line 394) `SET_FOREACH(e, wipe_slots)`
  - `assert` (function, line 15) `assert(cd);`
  - `assert_se` (function, line 18) `assert_se((slot_max = crypt_keyslot_max(CRYPT_LUKS2)) > 0);`
  - `log_debug_errno` (function, line 76) `log_debug_errno(r, "Failed to acquire volume key from slot %i with empty password, ignoring: %m", slot);`
  - `log_warning_errno` (function, line 113) `log_warning_errno(r, "Failed to read JSON token data off disk, ignoring: %m");`
  - `log_warning` (function, line 119) `log_warning("Token JSON data lacks type field, ignoring.");`
  - `assert_not_reached` (function, line 371) `default: assert_not_reached();`
  - `typesafe_qsort` (function, line 402) `typesafe_qsort(ordered_slots, n_ordered_slots, cmp_int);`
  - `log_full` (function, line 412) `log_full(except_slot < 0 ? LOG_NOTICE : LOG_DEBUG, "No slots to remove selected.");`
  - `log_debug` (function, line 419) `log_debug("Going to wipe slot %i.", ordered_slots[i]);`
  - `log_info` (function, line 437) `log_info("Wiped slot %i.", ordered_slots[i - 1]);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/cryptenroll/cryptenroll-wipe.h`, `src/cryptenroll/cryptenroll.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`

## src/cryptenroll/cryptenroll-wipe.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `wipe_slots` (function, line 7) `int wipe_slots(struct crypt_device *cd, const int explicit_slots[], size_t n_explicit_slots, WipeScope by_scope, unsigned by_mask, int except_slot);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wipe_requested` (function, line 85) `static bool wipe_requested(void)`
  - `determine_default_node` (function, line 111) `static int determine_default_node(void)`
  - `parse_wipe_slot` (function, line 171) `static int parse_wipe_slot(const char *arg)`
  - `help` (function, line 223) `static int help(void)`
  - `parse_argv` (function, line 300) `static int parse_argv(int argc, char *argv[])`
  - `check_for_homed` (function, line 716) `static int check_for_homed(struct crypt_device *cd)`
  - `load_volume_key_keyfile` (function, line 738) `static int load_volume_key_keyfile(
                struct crypt_device *cd,
                void...`
  - `prepare_luks` (function, line 776) `static int prepare_luks(
                struct crypt_device **ret_cd,
                struct iov...`
  - `run` (function, line 847) `static int run(int argc, char *argv[])`
  - `assert_cc` (function, line 68) `assert_cc(sizeof(arg_wipe_slots_mask) * 8 >= _ENROLL_TYPE_MAX);`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 70) `STATIC_DESTRUCTOR_REGISTER(arg_unlock_keyfile, freep);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 99) `DEFINE_STRING_TABLE_LOOKUP(enroll_type, EnrollType);`
  - `log_info` (function, line 167) `log_info("No device specified, defaulting to '%s'.", arg_node);`
  - `assert` (function, line 174) `assert(arg);`
  - `pager_open` (function, line 227) `pager_open(arg_pager_flags);`
  - `printf` (function, line 233) `printf("%1$s [OPTIONS...] [BLOCK-DEVICE]\n\n" "%5$sEnroll a security token or authentication credential to a LUKS volume.%6$s\n\n" " -h --help Show this help\n" " --version Show package version\n" " -`
  - `version` (function, line 374) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 386) `SET_FLAG(arg_fido2_lock_with, FIDO2ENROLL_PIN, r);`
  - `blockdev_list` (function, line 640) `case ARG_LIST_DEVICES: return blockdev_list(BLOCKDEV_LIST_SHOW_SYMLINKS|BLOCKDEV_LIST_REQUIRE_LUKS, /* ret_devices= */ NULL, /* ret_n_devices= */ NULL);`
  - `assert_not_reached` (function, line 648) `default: assert_not_reached();`
  - `assert_se` (function, line 719) `assert_se(cd);`
  - `log_error_errno` (function, line 731) `return log_error_errno(SYNTHETIC_ERRNO(EHOSTDOWN), "LUKS2 volume is managed by systemd-homed, please use homectl to enroll tokens.");`
  - `cryptsetup_enable_logging` (function, line 789) `cryptsetup_enable_logging(cd);`
  - `log_setup` (function, line 852) `log_setup();`
  - `wipe_slots` (function, line 913) `return wipe_slots(cd, arg_wipe_slots, arg_n_wipe_slots, arg_wipe_slots_scope, arg_wipe_slots_mask, -1);`
  - `DEFINE_MAIN_FUNCTION` (function, line 928) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/cryptenroll/cryptenroll-fido2.h`, `src/cryptenroll/cryptenroll-list.h`, `src/cryptenroll/cryptenroll-password.h`, `src/cryptenroll/cryptenroll-pkcs11.h`, `src/cryptenroll/cryptenroll-recovery.h`, `src/cryptenroll/cryptenroll-tpm2.h`, `src/cryptenroll/cryptenroll-wipe.h`, `src/cryptenroll/cryptenroll.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/include/override/sys/mman.h`, `src/shared/blockdev-list.h`, `src/shared/blockdev-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/libfido2-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pkcs11-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-device.h`

## src/cryptenroll/cryptenroll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EnrollType` (enum, line 6)
  - `UnlockType` (enum, line 16)
  - `WipeScope` (enum, line 25)
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 32) `DECLARE_STRING_TABLE_LOOKUP(enroll_type, EnrollType);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`
