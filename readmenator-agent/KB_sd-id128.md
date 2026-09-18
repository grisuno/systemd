# Subsystem: sd-id128

## src/libsystemd/sd-id128/id128-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `id128_from_string_nonzero` (function, line 25) `int id128_from_string_nonzero(const char *s, sd_id128_t *ret)`
  - `id128_is_valid` (function, line 42) `bool id128_is_valid(const char *s)`
  - `id128_read_fd` (function, line 70) `int id128_read_fd(int fd, Id128Flag f, sd_id128_t *ret)`
  - `id128_read_at` (function, line 142) `int id128_read_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t *ret)`
  - `id128_write_fd` (function, line 155) `int id128_write_fd(int fd, Id128Flag f, sd_id128_t id)`
  - `id128_write_at` (function, line 188) `int id128_write_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t id)`
  - `id128_hash_func` (function, line 201) `void id128_hash_func(const sd_id128_t *p, struct siphash *state)`
  - `id128_compare_func` (function, line 205) `int id128_compare_func(const sd_id128_t *a, const sd_id128_t *b)`
  - `id128_make_v4_uuid` (function, line 209) `sd_id128_t id128_make_v4_uuid(sd_id128_t id)`
  - `id128_get_product` (function, line 225) `int id128_get_product(sd_id128_t *ret)`
  - `FOREACH_STRING` (function, line 241) `FOREACH_STRING(i,
                       "/sys/class/dmi/id/product_uuid", /* KVM */
            ...`
  - `id128_digest` (function, line 260) `sd_id128_t id128_digest(const void *data, size_t size)`
  - `id128_get_boot_for_machine` (function, line 278) `int id128_get_boot_for_machine(const char *machine, sd_id128_t *ret)`
- Depends on: `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hash-funcs.h`, `src/basic/io-util.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/sha256.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/virt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-bus/bus-container.h`, `src/libsystemd/sd-id128/id128-util.h`

## src/libsystemd/sd-id128/id128-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Id128Flag` (enum, line 11)
  - `id128_read` (function, line 24) `static inline int id128_read(const char *path, Id128Flag f, sd_id128_t *ret)`
  - `id128_write` (function, line 30) `static inline int id128_write(const char *path, Id128Flag f, sd_id128_t id)`
  - `id128_from_string_nonzero` (function, line 20) `int id128_from_string_nonzero(const char *s, sd_id128_t *ret);`
  - `id128_read_fd` (function, line 22) `int id128_read_fd(int fd, Id128Flag f, sd_id128_t *ret);`
  - `id128_read_at` (function, line 23) `int id128_read_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t *ret);`
  - `id128_write_fd` (function, line 28) `int id128_write_fd(int fd, Id128Flag f, sd_id128_t id);`
  - `id128_write_at` (function, line 29) `int id128_write_at(int dir_fd, const char *path, Id128Flag f, sd_id128_t id);`
  - `id128_get_machine` (function, line 34) `int id128_get_machine(const char *root, sd_id128_t *ret);`
  - `id128_get_machine_at` (function, line 35) `int id128_get_machine_at(int rfd, sd_id128_t *ret);`
  - `id128_hash_func` (function, line 37) `void id128_hash_func(const sd_id128_t *p, struct siphash *state);`
  - `id128_make_v4_uuid` (function, line 42) `sd_id128_t id128_make_v4_uuid(sd_id128_t id);`
  - `id128_get_product` (function, line 44) `int id128_get_product(sd_id128_t *ret);`
  - `id128_digest` (function, line 46) `sd_id128_t id128_digest(const void *data, size_t size);`
  - `id128_get_boot` (function, line 48) `int id128_get_boot(sd_id128_t *ret);`
  - `id128_get_boot_for_machine` (function, line 49) `int id128_get_boot_for_machine(const char *machine, sd_id128_t *ret);`
  - `id128_hash_ops` (variable, line 39) `extern const struct hash_ops id128_hash_ops;`
  - `id128_hash_ops_free` (variable, line 40) `extern const struct hash_ops id128_hash_ops_free;`
  - `ERRNO_IS_NEG_MACHINE_ID_UNSET` (macro, line 52) `#define ERRNO_IS_NEG_MACHINE_ID_UNSET(r)`
- Depends on: `src/basic/errno-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/bootctl/bootctl-install.c`, `src/core/main.c`, `src/core/unit.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/hostname/hostnamed.c`, `src/id128/id128.c`, `src/journal/journalctl-util.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/login/logind-seat.c`, `src/machine-id-setup/machine-id-setup-main.c`, `src/network/networkd-address-generation.c`, `src/nspawn/nspawn.c`, `src/repart/repart.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/discover-image.c`, `src/shared/logs-show.c`, `src/shared/machine-id-setup.c`, `src/shared/osc-context.c`, `src/shared/pcrextend-util.c`, `src/shared/specifier.c`, `src/sleep/battery-capacity.c`, `src/storagetm/storagetm.c`, `src/test/test-chase.c`, `src/test/test-condition.c`, `src/test/test-creds.c`, `src/test/test-hostname-setup.c`, `src/test/test-id128.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-trigger.c`, `src/vmspawn/vmspawn.c`

## src/libsystemd/sd-id128/sd-id128.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_id128_to_string` (function, line 21) `_public_ char *sd_id128_to_string(sd_id128_t id, char s[static SD_ID128_STRING_MAX])`
  - `sd_id128_to_uuid_string` (function, line 37) `_public_ char *sd_id128_to_uuid_string(sd_id128_t id, char s[static SD_ID128_UUID_STRING_MAX])`
  - `sd_id128_from_string` (function, line 59) `_public_ int sd_id128_from_string(const char *s, sd_id128_t *ret)`
  - `sd_id128_string_equal` (function, line 107) `_public_ int sd_id128_string_equal(const char *s, sd_id128_t id)`
  - `sd_id128_get_machine` (function, line 123) `_public_ int sd_id128_get_machine(sd_id128_t *ret)`
  - `id128_get_machine_at` (function, line 138) `int id128_get_machine_at(int rfd, sd_id128_t *ret)`
  - `id128_get_machine` (function, line 157) `int id128_get_machine(const char *root, sd_id128_t *ret)`
  - `id128_get_boot` (function, line 169) `int id128_get_boot(sd_id128_t *ret)`
  - `sd_id128_get_boot` (function, line 181) `_public_ int sd_id128_get_boot(sd_id128_t *ret)`
  - `get_invocation_from_keyring` (function, line 196) `static int get_invocation_from_keyring(sd_id128_t *ret)`
  - `get_invocation_from_environment` (function, line 280) `static int get_invocation_from_environment(sd_id128_t *ret)`
  - `sd_id128_get_invocation` (function, line 294) `_public_ int sd_id128_get_invocation(sd_id128_t *ret)`
  - `sd_id128_randomize` (function, line 318) `_public_ int sd_id128_randomize(sd_id128_t *ret)`
  - `sd_id128_get_app_specific` (function, line 333) `_public_ int sd_id128_get_app_specific(sd_id128_t base, sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_machine_app_specific` (function, line 350) `_public_ int sd_id128_get_machine_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_boot_app_specific` (function, line 363) `_public_ int sd_id128_get_boot_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `sd_id128_get_invocation_app_specific` (function, line 376) `_public_ int sd_id128_get_invocation_app_specific(sd_id128_t app_id, sd_id128_t *ret)`
  - `MAX_PERMS` (macro, line 205) `#define MAX_PERMS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/hmac.h`, `src/basic/keyring-util.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/stat-util.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/systemd/sd-id128.h`
