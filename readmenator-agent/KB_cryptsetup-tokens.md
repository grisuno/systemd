# Subsystem: cryptsetup-tokens

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cryptsetup_token_version` (function, line 20) `_public_ const char *cryptsetup_token_version(void)`
  - `cryptsetup_token_open_pin` (function, line 23) `_public_ int cryptsetup_token_open_pin(
                struct crypt_device *cd, /* is always LUK...`
  - `cryptsetup_token_buffer_free` (function, line 80) `_public_ void cryptsetup_token_buffer_free(void *buffer, size_t buffer_len)`
  - `cryptsetup_token_dump` (function, line 88) `_public_ void cryptsetup_token_dump(
                struct crypt_device *cd /* is always LUKS2 c...`
  - `cryptsetup_token_validate` (function, line 155) `_public_ int cryptsetup_token_validate(
                struct crypt_device *cd, /* is always LUK...`
  - `assert` (function, line 36) `assert(pin || pin_size == 0);`
  - `assert_se` (function, line 43) `assert_se(token == r);`
  - `acquire_luks2_key` (function, line 49) `return acquire_luks2_key(cd, json, (const char *)usrptr, pin_string, password, password_len);`
  - `erase_and_free` (function, line 81) `erase_and_free(buffer);`
  - `crypt_log` (function, line 133) `crypt_log(cd, "\tfido2-credential:" CRYPT_DUMP_LINE_SEP "%s\n", cid_str);`
  - `crypt_log_debug` (function, line 171) `crypt_log_debug(cd, "FIDO2 token data lacks 'fido2-credential' field.");`
  - `TOKEN_NAME` (macro, line 14) `#define TOKEN_NAME`
  - `TOKEN_VERSION_MAJOR` (macro, line 16) `#define TOKEN_VERSION_MAJOR`
  - `TOKEN_VERSION_MINOR` (macro, line 17) `#define TOKEN_VERSION_MINOR`
- Depends on: `src/basic/alloc-util.h`, `src/basic/memory-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token.h`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.h`, `src/include/musl/string.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cryptsetup_token_version` (function, line 20) `_public_ const char *cryptsetup_token_version(void)`
  - `cryptsetup_token_open_pin` (function, line 23) `_public_ int cryptsetup_token_open_pin(
                struct crypt_device *cd, /* is always LUK...`
  - `cryptsetup_token_buffer_free` (function, line 75) `_public_ void cryptsetup_token_buffer_free(void *buffer, size_t buffer_len)`
  - `cryptsetup_token_dump` (function, line 83) `_public_ void cryptsetup_token_dump(
                struct crypt_device *cd /* is always LUKS2 c...`
  - `cryptsetup_token_validate` (function, line 110) `_public_ int cryptsetup_token_validate(
                struct crypt_device *cd, /* is always LUK...`
  - `assert` (function, line 35) `assert(pin || pin_size == 0);`
  - `assert_se` (function, line 42) `assert_se(token == r);`
  - `acquire_luks2_key` (function, line 44) `return acquire_luks2_key(cd, json, usrptr, pin, pin_size, password, password_len);`
  - `erase_and_free` (function, line 76) `erase_and_free(buffer);`
  - `crypt_log` (function, line 99) `crypt_log(cd, "\tpkcs11-uri: %s\n", pkcs11_uri);`
  - `crypt_log_debug` (function, line 124) `crypt_log_debug(cd, "PKCS#11 token data lacks 'pkcs11-uri' field.");`
  - `TOKEN_NAME` (macro, line 14) `#define TOKEN_NAME`
  - `TOKEN_VERSION_MAJOR` (macro, line 16) `#define TOKEN_VERSION_MAJOR`
  - `TOKEN_VERSION_MINOR` (macro, line 17) `#define TOKEN_VERSION_MINOR`
- Depends on: `src/basic/alloc-util.h`, `src/basic/memory-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token.h`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.h`, `src/shared/pkcs11-util.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cryptsetup_token_version` (function, line 21) `_public_ const char *cryptsetup_token_version(void)`
  - `log_debug_open_error` (function, line 25) `static int log_debug_open_error(struct crypt_device *cd, int r)`
  - `cryptsetup_token_open_pin` (function, line 34) `_public_ int cryptsetup_token_open_pin(
                struct crypt_device *cd, /* is always LUK...`
  - `cryptsetup_token_buffer_free` (function, line 167) `_public_ void cryptsetup_token_buffer_free(void *buffer, size_t buffer_len)`
  - `cryptsetup_token_dump` (function, line 175) `_public_ void cryptsetup_token_dump(
                struct crypt_device *cd /* is always LUKS2 c...`
  - `FOREACH_ARRAY` (function, line 240) `FOREACH_ARRAY(p, policy_hash, n_policy_hash)`
  - `FOREACH_ARRAY` (function, line 250) `FOREACH_ARRAY(b, blobs, n_blobs)`
  - `cryptsetup_token_validate` (function, line 268) `_public_ int cryptsetup_token_validate(
                struct crypt_device *cd, /* is always LUK...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 287) `JSON_VARIANT_ARRAY_FOREACH(e, w)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 345) `JSON_VARIANT_ARRAY_FOREACH(i, w)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 364) `JSON_VARIANT_ARRAY_FOREACH(i, w)`
  - `crypt_log_debug_errno` (function, line 31) `return crypt_log_debug_errno(cd, r, TOKEN_NAME " open failed: %m.");`
  - `assert` (function, line 57) `assert(token >= 0);`
  - `CLEANUP_ARRAY` (function, line 81) `CLEANUP_ARRAY(blobs, n_blobs, iovec_array_free);`
  - `erase_and_free` (function, line 168) `erase_and_free(buffer);`
  - `crypt_log` (function, line 228) `crypt_log(cd, "\ttpm2-hash-pcrs: %s\n", strna(hash_pcrs_str));`
  - `crypt_log_debug` (function, line 284) `crypt_log_debug(cd, "TPM2 token data lacks 'tpm2-pcrs' field.");`
  - `TOKEN_NAME` (macro, line 15) `#define TOKEN_NAME`
  - `TOKEN_VERSION_MAJOR` (macro, line 17) `#define TOKEN_VERSION_MAJOR`
  - `TOKEN_VERSION_MINOR` (macro, line 18) `#define TOKEN_VERSION_MINOR`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token.h`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/tpm2-util.h`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `crypt_dump_buffer_to_hex_string` (function, line 6) `int crypt_dump_buffer_to_hex_string(
                const char *buf,
                size_t buf_...`
  - `crypt_normalize_pin` (function, line 33) `int crypt_normalize_pin(const void *pin, size_t pin_size, char **ret_pin_string)`
  - `assert` (function, line 14) `assert(buf || !buf_size);`
  - `make_cstring` (function, line 42) `return make_cstring(pin, pin_size, MAKE_CSTRING_ALLOW_TRAILING_NUL, ret_pin_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_logf` (function, line 20) `crypt_logf(cd, lvl, __VA_ARGS__);`
  - `crypt_log_full_errno` (function, line 26) `crypt_log_full_errno(cd, e, CRYPT_LOG_DEBUG, __VA_ARGS__) #define crypt_log_error_errno(cd, e, ...) \ crypt_log_full_errno(cd, e, CRYPT_LOG_ERROR, __VA_ARGS__) #define crypt_log_oom(cd) crypt_log_erro`
  - `crypt_normalize_pin` (function, line 37) `int crypt_normalize_pin(const void *pin, size_t pin_size, char **ret_pin_string);`
  - `CRYPT_DUMP_LINE_SEP` (macro, line 10) `#define CRYPT_DUMP_LINE_SEP`
  - `crypt_log_debug` (macro, line 11) `#define crypt_log_debug(cd, ...)`
  - `crypt_log_error` (macro, line 13) `#define crypt_log_error(cd, ...)`
  - `crypt_log_verbose` (macro, line 14) `#define crypt_log_verbose(cd, ...)`
  - `crypt_log` (macro, line 15) `#define crypt_log(cd, ...)`
  - `crypt_log_full_errno` (macro, line 16) `#define crypt_log_full_errno(cd, e, lvl, ...)`
  - `crypt_log_debug_errno` (macro, line 24) `#define crypt_log_debug_errno(cd, e, ...)`
  - `crypt_log_error_errno` (macro, line 27) `#define crypt_log_error_errno(cd, e, ...)`
  - `crypt_log_oom` (macro, line 30) `#define crypt_log_oom(cd)`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cryptsetup_token_version` (function, line 7) `const char* cryptsetup_token_version(void);`
  - `cryptsetup_token_open` (function, line 9) `int cryptsetup_token_open(struct crypt_device *cd, int token, char **password, size_t *password_len, void *usrptr);`
  - `cryptsetup_token_open_pin` (function, line 12) `int cryptsetup_token_open_pin(struct crypt_device *cd, int token, const char *pin, size_t pin_size, char **password, size_t *password_len, void *usrptr);`
  - `cryptsetup_token_dump` (function, line 16) `void cryptsetup_token_dump(struct crypt_device *cd, const char *json);`
  - `cryptsetup_token_validate` (function, line 18) `int cryptsetup_token_validate(struct crypt_device *cd, const char *json);`
  - `cryptsetup_token_buffer_free` (function, line 20) `void cryptsetup_token_buffer_free(void *buffer, size_t buffer_len);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`

## src/cryptsetup/cryptsetup-tokens/luks2-fido2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_luks2_key` (function, line 12) `int acquire_luks2_key(
                struct crypt_device *cd,
                const char *json,...`
  - `parse_luks2_fido2_data` (function, line 74) `int parse_luks2_fido2_data(
                struct crypt_device *cd,
                const char *...`
  - `assert` (function, line 30) `assert(ret_keyslot_passphrase);`
  - `crypt_log_error` (function, line 125) `crypt_log_error(cd, "Not enough memory.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/strv.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.h`, `src/libsystemd/sd-json/json-util.h`

## src/cryptsetup/cryptsetup-tokens/luks2-fido2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_device` (struct, line 6)
  - `acquire_luks2_key` (function, line 7) `int acquire_luks2_key( struct crypt_device *cd, const char *json, const char *device, const char *pin, char **ret_keyslot_passphrase, size_t *ret_keyslot_passphrase_size);`
  - `parse_luks2_fido2_data` (function, line 15) `int parse_luks2_fido2_data( struct crypt_device *cd, const char *json, char **ret_rp_id, void **ret_salt, size_t *ret_salt_size, void **ret_cid, size_t *ret_cid_size, Fido2EnrollFlags *ret_required);`
- Depends on: `src/shared/libfido2-util.h`
- Imported by: `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`

## src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `luks2_pkcs11_callback_data` (struct, line 17)
  - `luks2_pkcs11_callback` (function, line 26) `static int luks2_pkcs11_callback(
                CK_FUNCTION_LIST *m,
                CK_SESSION...`
  - `luks2_pkcs11_callback_data_release` (function, line 100) `static void luks2_pkcs11_callback_data_release(struct luks2_pkcs11_callback_data *data)`
  - `acquire_luks2_key_by_pin` (function, line 104) `static int acquire_luks2_key_by_pin(
                struct crypt_device *cd,
                con...`
  - `acquire_luks2_key_systemd` (function, line 140) `static int acquire_luks2_key_systemd(
                const char *pkcs11_uri,
                sys...`
  - `acquire_luks2_key` (function, line 176) `int acquire_luks2_key(
                struct crypt_device *cd,
                const char *json,...`
  - `parse_luks2_pkcs11_data` (function, line 229) `int parse_luks2_pkcs11_data(
                struct crypt_device *cd,
                const char ...`
  - `assert` (function, line 42) `assert(m);`
  - `crypt_log_error` (function, line 58) `crypt_log_error(data->cd, "Failed to acquire updated security token information for slot %lu: %s", slot_id, sym_p11_kit_strerror(rv));`
  - `erase_and_free` (function, line 102) `erase_and_free(data->decrypted_key);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/time-util.h`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.h`, `src/shared/pkcs11-util.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `acquire_luks2_key` (function, line 6) `int acquire_luks2_key( struct crypt_device *cd, const char *json, void *userdata, const void *pin, size_t pin_size, char **password, size_t *password_size);`
  - `parse_luks2_pkcs11_data` (function, line 15) `int parse_luks2_pkcs11_data( struct crypt_device *cd, const char *json, char **ret_uri, void **ret_encrypted_key, size_t *ret_encrypted_key_size);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`

## src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_luks2_key` (function, line 16) `int acquire_luks2_key(
                const char *device,
                uint32_t hash_pcr_mask...`
  - `assert` (function, line 41) `assert(iovec_is_valid(salt));`
  - `CLEANUP_ERASE` (function, line 60) `CLEANUP_ERASE(salted_pin);`
  - `FLAGS_SET` (function, line 104) `FLAGS_SET(flags, TPM2_FLAGS_USE_PCRLOCK) ? &pcrlock_policy : NULL, primary_alg, blobs, n_blobs, policy_hash, n_policy_hash, srk, ret_decrypted_key);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/strv.h`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.h`, `src/shared/ask-password-api.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-tokens/luks2-tpm2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_device` (struct, line 7)
  - `acquire_luks2_key` (function, line 8) `int acquire_luks2_key( const char *device, uint32_t pcr_mask, uint16_t pcr_bank, const struct iovec *pubkey, uint32_t pubkey_pcr_mask, const char *signature_path, const char *pin, const char *pcrlock_`
- Depends on: `src/shared/tpm2-util.h`
- Imported by: `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`
