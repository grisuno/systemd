# Subsystem: sd-id128

## src/libsystemd/sd-id128/id128-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `id128_from_string_nonzero` (function, line 24) `int id128_from_string_nonzero(const char *s, sd_id128_t *ret)`
  - `id128_is_valid` (function, line 41) `bool id128_is_valid(const char *s)`
  - `id128_read_fd` (function, line 69) `int id128_read_fd(int fd, Id128Flag f, sd_id128_t *ret)`
  - `id128_read_at` (function, line 141) `int id128_read_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t *ret)`
  - `id128_write_fd` (function, line 154) `int id128_write_fd(int fd, Id128Flag f, sd_id128_t id)`
  - `id128_write_at` (function, line 187) `int id128_write_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t id)`
  - `id128_hash_func` (function, line 200) `void id128_hash_func(const sd_id128_t *p, struct siphash *state)`
  - `id128_compare_func` (function, line 204) `int id128_compare_func(const sd_id128_t *a, const sd_id128_t *b)`
  - `id128_make_v4_uuid` (function, line 208) `sd_id128_t id128_make_v4_uuid(sd_id128_t id)`
  - `id128_get_product` (function, line 224) `int id128_get_product(sd_id128_t *ret)`
  - `FOREACH_STRING` (function, line 240) `FOREACH_STRING(i,
                       "/sys/class/dmi/id/product_uuid", /* KVM */
            ...`
  - `id128_digest` (function, line 259) `sd_id128_t id128_digest(const void *data, size_t size)`
  - `id128_get_boot_for_machine` (function, line 277) `int id128_get_boot_for_machine(const char *machine, sd_id128_t *ret)`

## src/libsystemd/sd-id128/id128-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `id128_read` (function, line 24) `static inline int id128_read(const char *path, Id128Flag f, sd_id128_t *ret)`
  - `id128_write` (function, line 30) `static inline int id128_write(const char *path, Id128Flag f, sd_id128_t id)`
  - `ERRNO_IS_NEG_MACHINE_ID_UNSET` (macro, line 52)

## src/libsystemd/sd-id128/sd-id128.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_id128_to_string` (function, line 20) `_public_ char *sd_id128_to_string(sd_id128_t id, char s[static SD_ID128_STRING_MAX])`
  - `sd_id128_to_uuid_string` (function, line 36) `_public_ char *sd_id128_to_uuid_string(sd_id128_t id, char s[static SD_ID128_UUID_STRING_MAX])`
  - `sd_id128_from_string` (function, line 58) `_public_ int sd_id128_from_string(const char *s, sd_id128_t *ret)`
  - `sd_id128_string_equal` (function, line 106) `_public_ int sd_id128_string_equal(const char *s, sd_id128_t id)`
  - `sd_id128_get_machine` (function, line 122) `_public_ int sd_id128_get_machine(sd_id128_t *ret)`
  - `id128_get_machine_at` (function, line 137) `int id128_get_machine_at(int rfd, sd_id128_t *ret)`
  - `id128_get_machine` (function, line 156) `int id128_get_machine(const char *root, sd_id128_t *ret)`
  - `id128_get_boot` (function, line 168) `int id128_get_boot(sd_id128_t *ret)`
  - `sd_id128_get_boot` (function, line 180) `_public_ int sd_id128_get_boot(sd_id128_t *ret)`
  - `get_invocation_from_keyring` (function, line 195) `static int get_invocation_from_keyring(sd_id128_t *ret)`
  - `get_invocation_from_environment` (function, line 279) `static int get_invocation_from_environment(sd_id128_t *ret)`
  - `sd_id128_get_invocation` (function, line 293) `_public_ int sd_id128_get_invocation(sd_id128_t *ret)`
  - `sd_id128_randomize` (function, line 317) `_public_ int sd_id128_randomize(sd_id128_t *ret)`
  - `sd_id128_get_app_specific` (function, line 332) `_public_ int sd_id128_get_app_specific(sd_id128_t base, sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_machine_app_specific` (function, line 349) `_public_ int sd_id128_get_machine_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_boot_app_specific` (function, line 362) `_public_ int sd_id128_get_boot_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_invocation_app_specific` (function, line 375) `_public_ int sd_id128_get_invocation_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `MAX_PERMS` (macro, line 204)
