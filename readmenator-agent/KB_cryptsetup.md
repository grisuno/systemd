# Subsystem: cryptsetup

## src/cryptsetup/cryptsetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `crypto_device` (struct, line 27)
  - `split_locationspec` (function, line 52) `static int split_locationspec(const char *locationspec, char **ret_file, char **ret_device)`
  - `generate_device_mount` (function, line 103) `static int generate_device_mount(
                const char *name,
                const char *d...`
  - `generate_device_umount` (function, line 187) `static int generate_device_umount(const char *name,
                                  const char ...`
  - `print_dependencies` (function, line 229) `static int print_dependencies(FILE *f, const char* device_path, const char* timeout_value, bool c...`
  - `attach_in_initrd` (function, line 288) `static bool attach_in_initrd(const char *name, const char *options)`
  - `create_disk` (function, line 300) `static int create_disk(
                const char *name,
                const char *device,
   ...`
  - `crypt_device_free` (function, line 577) `static crypto_device* crypt_device_free(crypto_device *d)`
  - `get_crypto_device` (function, line 591) `static crypto_device *get_crypto_device(const char *uuid)`
  - `warn_uuid_invalid` (function, line 617) `static bool warn_uuid_invalid(const char *uuid, const char *key)`
  - `filter_header_device` (function, line 628) `static int filter_header_device(const char *options,
                                char **ret_h...`
  - `parse_proc_cmdline_item` (function, line 663) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `add_crypttab_device` (function, line 798) `static int add_crypttab_device(const char *name, const char *device, const char *keyspec, const c...`
  - `add_crypttab_devices` (function, line 843) `static int add_crypttab_devices(void)`
  - `add_proc_cmdline_devices` (function, line 885) `static int add_proc_cmdline_devices(void)`
  - `HASHMAP_FOREACH` (function, line 889) `HASHMAP_FOREACH(d, arg_disks)`
  - `run` (function, line 921) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dropin.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`

## src/cryptsetup/cryptsetup-keyfile.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_key_file` (function, line 11) `int find_key_file(const char *key_file, char **search_path, const char *bindname, struct iovec *r...`
  - `STRV_FOREACH` (function, line 33) `STRV_FOREACH(i, search_path)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/cryptsetup/cryptsetup-keyfile.h`

## src/cryptsetup/cryptsetup-keyfile.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `find_key_file` (function, line 6) `int find_key_file(const char *key_file, char **search_path, const char *bindname, struct iovec *ret_key);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup.c`

## src/cryptsetup/cryptsetup-pkcs11.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `decrypt_pkcs11_key` (function, line 15) `int decrypt_pkcs11_key(
                const char *volume_name,
                const char *frie...`
  - `find_pkcs11_auto_data` (function, line 81) `int find_pkcs11_auto_data(
                struct crypt_device *cd,
                char **ret_ur...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/cryptsetup/cryptsetup-pkcs11.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-util.h`, `src/shared/pkcs11-util.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-pkcs11.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `decrypt_pkcs11_key` (function, line 6) `int decrypt_pkcs11_key( const char *volume_name, const char *friendly_name, const char *pkcs11_uri, const char *key_file, size_t key_file_size, uint64_t key_file_offset, const struct iovec *key_data, `
  - `find_pkcs11_auto_data` (function, line 19) `int find_pkcs11_auto_data( struct crypt_device *cd, char **ret_uri, void **ret_encrypted_key, size_t *ret_encrypted_key_size, int *ret_keyslot);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup.c`

## src/cryptsetup/cryptsetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PassphraseType` (enum, line 59)
  - `TokenType` (enum, line 68)
  - `parse_one_option` (function, line 175) `static int parse_one_option(const char *option)`
  - `STRV_FOREACH` (function, line 544) `STRV_FOREACH(i, l)`
  - `parse_crypt_config` (function, line 669) `static int parse_crypt_config(const char *options)`
  - `disk_description` (function, line 709) `static char* disk_description(const char *path)`
  - `disk_mount_point` (function, line 757) `static char* disk_mount_point(const char *label)`
  - `friendly_disk_name` (function, line 790) `static char *friendly_disk_name(const char *src, const char *vol)`
  - `check_registered_passwords` (function, line 819) `static PassphraseType check_registered_passwords(struct crypt_device *cd)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 874) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `get_password` (function, line 911) `static int get_password(
                const char *vol,
                const char *src,
      ...`
  - `STRV_FOREACH` (function, line 994) `STRV_FOREACH(p, passwords)`
  - `measure_volume_key` (function, line 1015) `static int measure_volume_key(
                struct crypt_device *cd,
                const cha...`
  - `measure_keyslot` (function, line 1094) `static int measure_keyslot(
                struct crypt_device *cd,
                const char *...`
  - `log_external_activation` (function, line 1168) `static int log_external_activation(int r, const char *volume)`
  - `measured_crypt_activate_by_volume_key` (function, line 1175) `static int measured_crypt_activate_by_volume_key(
                struct crypt_device *cd,
      ...`
  - `measured_crypt_activate_by_passphrase` (function, line 1230) `static int measured_crypt_activate_by_passphrase(
                struct crypt_device *cd,
      ...`
  - `attach_tcrypt` (function, line 1282) `static int attach_tcrypt(
                struct crypt_device *cd,
                const char *na...`
  - `STRV_FOREACH` (function, line 1335) `STRV_FOREACH(p, passwords)`
  - `make_bindname` (function, line 1373) `static char *make_bindname(const char *volume, TokenType token_type)`
  - `make_security_device_monitor` (function, line 1401) `static int make_security_device_monitor(
                sd_event **ret_event,
                sd...`
  - `run_security_device_monitor` (function, line 1446) `static int run_security_device_monitor(
                sd_event *event,
                sd_devic...`
  - `use_token_plugins` (function, line 1484) `static bool use_token_plugins(void)`
  - `acquire_pins_from_env_variable` (function, line 1519) `static int acquire_pins_from_env_variable(char ***ret_pins)`
  - `crypt_activate_by_token_pin_ask_password` (function, line 1541) `static int crypt_activate_by_token_pin_ask_password(
                struct crypt_device *cd,
   ...`
  - `STRV_FOREACH` (function, line 1569) `STRV_FOREACH(p, pins)`
  - `STRV_FOREACH` (function, line 1599) `STRV_FOREACH(p, pins)`
  - `attach_luks2_by_fido2_via_plugin` (function, line 1617) `static int attach_luks2_by_fido2_via_plugin(
                struct crypt_device *cd,
           ...`
  - `attach_luks_or_plain_or_bitlk_by_fido2` (function, line 1636) `static int attach_luks_or_plain_or_bitlk_by_fido2(
                struct crypt_device *cd,
     ...`
  - `attach_luks2_by_pkcs11_via_plugin` (function, line 1768) `static int attach_luks2_by_pkcs11_via_plugin(
                struct crypt_device *cd,
          ...`
  - `attach_luks_or_plain_or_bitlk_by_pkcs11` (function, line 1801) `static int attach_luks_or_plain_or_bitlk_by_pkcs11(
                struct crypt_device *cd,
    ...`
  - `make_tpm2_device_monitor` (function, line 1945) `static int make_tpm2_device_monitor(
                sd_event **ret_event,
                sd_dev...`
  - `attach_luks2_by_tpm2_via_plugin` (function, line 1987) `static int attach_luks2_by_tpm2_via_plugin(
                struct crypt_device *cd,
            ...`
  - `attach_luks_or_plain_or_bitlk_by_tpm2` (function, line 2020) `static int attach_luks_or_plain_or_bitlk_by_tpm2(
                struct crypt_device *cd,
      ...`
  - `attach_luks_or_plain_or_bitlk_by_key_data` (function, line 2258) `static int attach_luks_or_plain_or_bitlk_by_key_data(
                struct crypt_device *cd,
  ...`
  - `attach_luks_or_plain_or_bitlk_by_key_file` (function, line 2285) `static int attach_luks_or_plain_or_bitlk_by_key_file(
                struct crypt_device *cd,
  ...`
  - `attach_luks_or_plain_or_bitlk_by_passphrase` (function, line 2338) `static int attach_luks_or_plain_or_bitlk_by_passphrase(
                struct crypt_device *cd,
...`
  - `STRV_FOREACH` (function, line 2351) `STRV_FOREACH(p, passwords)`
  - `attach_luks_or_plain_or_bitlk` (function, line 2369) `static int attach_luks_or_plain_or_bitlk(
                struct crypt_device *cd,
              ...`
  - `help` (function, line 2452) `static int help(void)`
  - `parse_argv` (function, line 2474) `static int parse_argv(int argc, char *argv[])`
  - `determine_flags` (function, line 2512) `static uint32_t determine_flags(void)`
  - `remove_and_erasep` (function, line 2540) `static void remove_and_erasep(const char **p)`
  - `determine_token_type` (function, line 2551) `static TokenType determine_token_type(void)`
  - `discover_key` (function, line 2562) `static int discover_key(const char *key_file, const char *volume, TokenType token_type, struct io...`
  - `verb_attach` (function, line 2589) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 2829) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 2856) `static int run(int argc, char *argv[])`
  - `cryptsetup_get_volume_key_id` (function, line 1065) `* calculated by cryptsetup_get_volume_key_id(). */ r = cryptsetup_get_volume_key_prefix(cd, name, &prefix);`
  - `ANY_LUKS` (macro, line 54) `#define ANY_LUKS`
  - `CRYPT_SECTOR_SIZE` (macro, line 56) `#define CRYPT_SECTOR_SIZE`
  - `CRYPT_MAX_SECTOR_SIZE` (macro, line 57) `#define CRYPT_MAX_SECTOR_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/cryptsetup/cryptsetup-keyfile.h`, `src/cryptsetup/cryptsetup-pkcs11.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-fido2.h`, `src/shared/cryptsetup-tpm2.h`, `src/shared/cryptsetup-util.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/libfido2-util.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/pkcs11-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`
