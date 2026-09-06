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

## src/cryptenroll/cryptenroll-fido2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptenroll/cryptenroll-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `keyslot_metadata` (struct, line 14)
  - `list_enrolled` (function, line 18) `int list_enrolled(struct crypt_device *cd)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 78) `JSON_VARIANT_ARRAY_FOREACH(z, w)`

## src/cryptenroll/cryptenroll-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/cryptenroll/cryptenroll-password.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptenroll/cryptenroll-pkcs11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uri_set_private_class` (function, line 12) `static int uri_set_private_class(const char *uri, char **ret_uri)`
  - `enroll_pkcs11` (function, line 36) `int enroll_pkcs11(struct crypt_device *cd, const struct iovec *volume_key,const char *uri)`

## src/cryptenroll/cryptenroll-pkcs11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptenroll/cryptenroll-recovery.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enroll_recovery` (function, line 13) `int enroll_recovery(
                struct crypt_device *cd,
                const struct iovec ...`

## src/cryptenroll/cryptenroll-recovery.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/cryptenroll/cryptenroll-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/cryptenroll/cryptenroll-wipe.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/cryptenroll/cryptenroll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
