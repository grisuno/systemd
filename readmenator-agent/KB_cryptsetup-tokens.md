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
  - `TOKEN_NAME` (macro, line 14)
  - `TOKEN_VERSION_MAJOR` (macro, line 16)
  - `TOKEN_VERSION_MINOR` (macro, line 17)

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
  - `TOKEN_NAME` (macro, line 14)
  - `TOKEN_VERSION_MAJOR` (macro, line 16)
  - `TOKEN_VERSION_MINOR` (macro, line 17)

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
  - `TOKEN_NAME` (macro, line 15)
  - `TOKEN_VERSION_MAJOR` (macro, line 17)
  - `TOKEN_VERSION_MINOR` (macro, line 18)

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `crypt_dump_buffer_to_hex_string` (function, line 6) `int crypt_dump_buffer_to_hex_string(
                const char *buf,
                size_t buf_...`
  - `crypt_normalize_pin` (function, line 33) `int crypt_normalize_pin(const void *pin, size_t pin_size, char **ret_pin_string)`

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CRYPT_DUMP_LINE_SEP` (macro, line 10)
  - `crypt_log_debug` (macro, line 11)
  - `crypt_log_error` (macro, line 13)
  - `crypt_log_verbose` (macro, line 14)
  - `crypt_log` (macro, line 15)
  - `crypt_log_full_errno` (macro, line 16)
  - `crypt_log_debug_errno` (macro, line 24)
  - `crypt_log_error_errno` (macro, line 27)
  - `crypt_log_oom` (macro, line 30)

## src/cryptsetup/cryptsetup-tokens/cryptsetup-token.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/cryptsetup/cryptsetup-tokens/luks2-fido2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_device` (struct, line 6)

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

## src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_luks2_key` (function, line 16) `int acquire_luks2_key(
                const char *device,
                uint32_t hash_pcr_mask...`

## src/cryptsetup/cryptsetup-tokens/luks2-tpm2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_device` (struct, line 7)
