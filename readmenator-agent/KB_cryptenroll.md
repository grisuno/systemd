# Subsystem: cryptenroll

## src/cryptenroll/cryptenroll-fido2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_volume_key_fido2` (function, line 17) `int load_volume_key_fido2(
                struct crypt_device *cd,
                const char *c...`
  - `enroll_fido2` (function, line 73) `int enroll_fido2(
                struct crypt_device *cd,
                const struct iovec *vo...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/basic/string-util.h`, `src/cryptenroll/cryptenroll-fido2.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-fido2.h`, `src/shared/cryptsetup-util.h`, `src/shared/fido2-util.h`, `src/shared/libfido2-util.h`, `src/shared/pretty-print.h`

## src/cryptenroll/cryptenroll-fido2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_fido2` (function, line 6) `int load_volume_key_fido2(struct crypt_device *cd, const char *cd_node, const char *device, void *ret_vk, size_t *ret_vks);`
  - `enroll_fido2` (function, line 7) `int enroll_fido2(struct crypt_device *cd, const struct iovec *volume_key, const char *device, Fido2EnrollFlags lock_with, int cred_alg, const char *salt_file, bool parameters_in_header);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `keyslot_metadata` (struct, line 14)
  - `list_enrolled` (function, line 19) `int list_enrolled(struct crypt_device *cd)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 79) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/cryptenroll/cryptenroll-list.h`, `src/cryptenroll/cryptenroll.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/cryptenroll/cryptenroll-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `list_enrolled` (function, line 6) `int list_enrolled(struct crypt_device *cd);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_volume_key_password` (function, line 16) `int load_volume_key_password(
                struct crypt_device *cd,
                const char...`
  - `STRV_FOREACH` (function, line 83) `STRV_FOREACH(p, passwords)`
  - `enroll_password` (function, line 105) `int enroll_password(
                struct crypt_device *cd,
                const struct iovec ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/cryptenroll/cryptenroll-password.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-util.h`, `src/shared/password-quality-util.h`

## src/cryptenroll/cryptenroll-password.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_password` (function, line 6) `int load_volume_key_password(struct crypt_device *cd, const char* cd_node, void *ret_vk, size_t *ret_vks);`
  - `enroll_password` (function, line 7) `int enroll_password(struct crypt_device *cd, const struct iovec *volume_key);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-pkcs11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uri_set_private_class` (function, line 12) `static int uri_set_private_class(const char *uri, char **ret_uri)`
  - `enroll_pkcs11` (function, line 37) `int enroll_pkcs11(struct crypt_device *cd, const struct iovec *volume_key,const char *uri)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/cryptenroll/cryptenroll-pkcs11.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/openssl-util.h`, `src/shared/pkcs11-util.h`

## src/cryptenroll/cryptenroll-pkcs11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `enroll_pkcs11` (function, line 6) `int enroll_pkcs11(struct crypt_device *cd, const struct iovec *volume_key, const char *uri);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-pkcs11.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-recovery.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enroll_recovery` (function, line 14) `int enroll_recovery(
                struct crypt_device *cd,
                const struct iovec ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/cryptenroll/cryptenroll-recovery.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/qrcode-util.h`, `src/shared/recovery-key.h`

## src/cryptenroll/cryptenroll-recovery.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `enroll_recovery` (function, line 6) `int enroll_recovery(struct crypt_device *cd, const struct iovec *volume_key);`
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
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 68) `JSON_VARIANT_ARRAY_FOREACH(i, w)`
  - `get_pin` (function, line 102) `static int get_pin(char **ret_pin_str, TPM2Flags *ret_flags)`
  - `load_volume_key_tpm2` (function, line 171) `int load_volume_key_tpm2(
                struct crypt_device *cd,
                const char *cd...`
  - `enroll_tpm2` (function, line 291) `int enroll_tpm2(struct crypt_device *cd,
                const struct iovec *volume_key,
        ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/strv.h`, `src/cryptenroll/cryptenroll-tpm2.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-tpm2.h`, `src/shared/cryptsetup-util.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-json.h`

## src/cryptenroll/cryptenroll-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_volume_key_tpm2` (function, line 6) `int load_volume_key_tpm2(struct crypt_device *cd, const char *cd_node, const char *device, void *ret_vk, size_t *ret_vks);`
  - `enroll_tpm2` (function, line 7) `int enroll_tpm2(struct crypt_device *cd, const struct iovec *volume_key, const char *device, uint32_t seal_key_handle, const char *device_key, Tpm2PCRValue *hash_pcr_values, size_t n_hash_pcr_values, `
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll-wipe.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_all_slots` (function, line 13) `static int find_all_slots(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `find_empty_passphrase_slots` (function, line 41) `static int find_empty_passphrase_slots(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `find_slots_by_mask` (function, line 87) `static int find_slots_by_mask(
                struct crypt_device *cd,
                Set *wipe...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 131) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `find_slot_tokens` (function, line 193) `static int find_slot_tokens(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots, Set *wipe_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 224) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 251) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `slots_remain` (function, line 272) `static bool slots_remain(struct crypt_device *cd, Set *wipe_slots, Set *keep_slots)`
  - `wipe_slots` (function, line 299) `int wipe_slots(struct crypt_device *cd,
               const int explicit_slots[],
              ...`
  - `SET_FOREACH` (function, line 394) `SET_FOREACH(e, wipe_slots)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/cryptenroll/cryptenroll-wipe.h`, `src/cryptenroll/cryptenroll.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cryptsetup-util.h`

## src/cryptenroll/cryptenroll-wipe.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `wipe_slots` (function, line 8) `int wipe_slots(struct crypt_device *cd, const int explicit_slots[], size_t n_explicit_slots, WipeScope by_scope, unsigned by_mask, int except_slot);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`

## src/cryptenroll/cryptenroll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wipe_requested` (function, line 86) `static bool wipe_requested(void)`
  - `determine_default_node` (function, line 112) `static int determine_default_node(void)`
  - `parse_wipe_slot` (function, line 172) `static int parse_wipe_slot(const char *arg)`
  - `help` (function, line 224) `static int help(void)`
  - `parse_argv` (function, line 301) `static int parse_argv(int argc, char *argv[])`
  - `check_for_homed` (function, line 717) `static int check_for_homed(struct crypt_device *cd)`
  - `load_volume_key_keyfile` (function, line 739) `static int load_volume_key_keyfile(
                struct crypt_device *cd,
                void...`
  - `prepare_luks` (function, line 777) `static int prepare_luks(
                struct crypt_device **ret_cd,
                struct iov...`
  - `run` (function, line 848) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/cryptenroll/cryptenroll-fido2.h`, `src/cryptenroll/cryptenroll-list.h`, `src/cryptenroll/cryptenroll-password.h`, `src/cryptenroll/cryptenroll-pkcs11.h`, `src/cryptenroll/cryptenroll-recovery.h`, `src/cryptenroll/cryptenroll-tpm2.h`, `src/cryptenroll/cryptenroll-wipe.h`, `src/cryptenroll/cryptenroll.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/include/override/sys/mman.h`, `src/shared/blockdev-list.h`, `src/shared/blockdev-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/libfido2-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pkcs11-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-device.h`

## src/cryptenroll/cryptenroll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EnrollType` (enum, line 6)
  - `UnlockType` (enum, line 16)
  - `WipeScope` (enum, line 25)
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`
