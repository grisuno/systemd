# Subsystem: cryptsetup

## src/cryptsetup/cryptsetup-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `crypto_device` (struct, line 27)
  - `split_locationspec` (function, line 51) `static int split_locationspec(const char *locationspec, char **ret_file, char **ret_device)`
  - `generate_device_mount` (function, line 102) `static int generate_device_mount(
                const char *name,
                const char *d...`
  - `generate_device_umount` (function, line 186) `static int generate_device_umount(const char *name,
                                  const char ...`
  - `print_dependencies` (function, line 228) `static int print_dependencies(FILE *f, const char* device_path, const char* timeout_value, bool c...`
  - `attach_in_initrd` (function, line 287) `static bool attach_in_initrd(const char *name, const char *options)`
  - `create_disk` (function, line 299) `static int create_disk(
                const char *name,
                const char *device,
   ...`
  - `crypt_device_free` (function, line 576) `static crypto_device* crypt_device_free(crypto_device *d)`
  - `get_crypto_device` (function, line 590) `static crypto_device *get_crypto_device(const char *uuid)`
  - `warn_uuid_invalid` (function, line 616) `static bool warn_uuid_invalid(const char *uuid, const char *key)`
  - `filter_header_device` (function, line 627) `static int filter_header_device(const char *options,
                                char **ret_h...`
  - `parse_proc_cmdline_item` (function, line 662) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `add_crypttab_device` (function, line 797) `static int add_crypttab_device(const char *name, const char *device, const char *keyspec, const c...`
  - `add_crypttab_devices` (function, line 842) `static int add_crypttab_devices(void)`
  - `add_proc_cmdline_devices` (function, line 884) `static int add_proc_cmdline_devices(void)`
  - `HASHMAP_FOREACH` (function, line 888) `HASHMAP_FOREACH(d, arg_disks)`
  - `run` (function, line 920) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/cryptsetup/cryptsetup-keyfile.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_key_file` (function, line 10) `int find_key_file(const char *key_file, char **search_path, const char *bindname, struct iovec *r...`
  - `STRV_FOREACH` (function, line 32) `STRV_FOREACH(i, search_path)`

## src/cryptsetup/cryptsetup-keyfile.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptsetup/cryptsetup-pkcs11.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `decrypt_pkcs11_key` (function, line 14) `int decrypt_pkcs11_key(
                const char *volume_name,
                const char *frie...`
  - `find_pkcs11_auto_data` (function, line 80) `int find_pkcs11_auto_data(
                struct crypt_device *cd,
                char **ret_ur...`

## src/cryptsetup/cryptsetup-pkcs11.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/cryptsetup/cryptsetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_one_option` (function, line 174) `static int parse_one_option(const char *option)`
  - `STRV_FOREACH` (function, line 543) `STRV_FOREACH(i, l)`
  - `parse_crypt_config` (function, line 668) `static int parse_crypt_config(const char *options)`
  - `disk_description` (function, line 708) `static char* disk_description(const char *path)`
  - `disk_mount_point` (function, line 756) `static char* disk_mount_point(const char *label)`
  - `friendly_disk_name` (function, line 789) `static char *friendly_disk_name(const char *src, const char *vol)`
  - `check_registered_passwords` (function, line 818) `static PassphraseType check_registered_passwords(struct crypt_device *cd)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 873) `JSON_VARIANT_ARRAY_FOREACH(z, w)`
  - `get_password` (function, line 910) `static int get_password(
                const char *vol,
                const char *src,
      ...`
  - `STRV_FOREACH` (function, line 993) `STRV_FOREACH(p, passwords)`
  - `measure_volume_key` (function, line 1014) `static int measure_volume_key(
                struct crypt_device *cd,
                const cha...`
  - `measure_keyslot` (function, line 1093) `static int measure_keyslot(
                struct crypt_device *cd,
                const char *...`
  - `log_external_activation` (function, line 1167) `static int log_external_activation(int r, const char *volume)`
  - `measured_crypt_activate_by_volume_key` (function, line 1174) `static int measured_crypt_activate_by_volume_key(
                struct crypt_device *cd,
      ...`
  - `measured_crypt_activate_by_passphrase` (function, line 1229) `static int measured_crypt_activate_by_passphrase(
                struct crypt_device *cd,
      ...`
  - `attach_tcrypt` (function, line 1281) `static int attach_tcrypt(
                struct crypt_device *cd,
                const char *na...`
  - `STRV_FOREACH` (function, line 1335) `STRV_FOREACH(p, passwords)`
  - `make_bindname` (function, line 1372) `static char *make_bindname(const char *volume, TokenType token_type)`
  - `make_security_device_monitor` (function, line 1400) `static int make_security_device_monitor(
                sd_event **ret_event,
                sd...`
  - `run_security_device_monitor` (function, line 1445) `static int run_security_device_monitor(
                sd_event *event,
                sd_devic...`
  - `use_token_plugins` (function, line 1483) `static bool use_token_plugins(void)`
  - `acquire_pins_from_env_variable` (function, line 1519) `static int acquire_pins_from_env_variable(char ***ret_pins)`
  - `crypt_activate_by_token_pin_ask_password` (function, line 1540) `static int crypt_activate_by_token_pin_ask_password(
                struct crypt_device *cd,
   ...`
  - `STRV_FOREACH` (function, line 1568) `STRV_FOREACH(p, pins)`
  - `STRV_FOREACH` (function, line 1598) `STRV_FOREACH(p, pins)`
  - `attach_luks2_by_fido2_via_plugin` (function, line 1616) `static int attach_luks2_by_fido2_via_plugin(
                struct crypt_device *cd,
           ...`
  - `attach_luks_or_plain_or_bitlk_by_fido2` (function, line 1635) `static int attach_luks_or_plain_or_bitlk_by_fido2(
                struct crypt_device *cd,
     ...`
  - `attach_luks2_by_pkcs11_via_plugin` (function, line 1767) `static int attach_luks2_by_pkcs11_via_plugin(
                struct crypt_device *cd,
          ...`
  - `attach_luks_or_plain_or_bitlk_by_pkcs11` (function, line 1800) `static int attach_luks_or_plain_or_bitlk_by_pkcs11(
                struct crypt_device *cd,
    ...`
  - `make_tpm2_device_monitor` (function, line 1944) `static int make_tpm2_device_monitor(
                sd_event **ret_event,
                sd_dev...`
  - `attach_luks2_by_tpm2_via_plugin` (function, line 1986) `static int attach_luks2_by_tpm2_via_plugin(
                struct crypt_device *cd,
            ...`
  - `attach_luks_or_plain_or_bitlk_by_tpm2` (function, line 2019) `static int attach_luks_or_plain_or_bitlk_by_tpm2(
                struct crypt_device *cd,
      ...`
  - `attach_luks_or_plain_or_bitlk_by_key_data` (function, line 2257) `static int attach_luks_or_plain_or_bitlk_by_key_data(
                struct crypt_device *cd,
  ...`
  - `attach_luks_or_plain_or_bitlk_by_key_file` (function, line 2284) `static int attach_luks_or_plain_or_bitlk_by_key_file(
                struct crypt_device *cd,
  ...`
  - `attach_luks_or_plain_or_bitlk_by_passphrase` (function, line 2337) `static int attach_luks_or_plain_or_bitlk_by_passphrase(
                struct crypt_device *cd,
...`
  - `STRV_FOREACH` (function, line 2351) `STRV_FOREACH(p, passwords)`
  - `attach_luks_or_plain_or_bitlk` (function, line 2368) `static int attach_luks_or_plain_or_bitlk(
                struct crypt_device *cd,
              ...`
  - `help` (function, line 2451) `static int help(void)`
  - `parse_argv` (function, line 2473) `static int parse_argv(int argc, char *argv[])`
  - `determine_flags` (function, line 2511) `static uint32_t determine_flags(void)`
  - `remove_and_erasep` (function, line 2539) `static void remove_and_erasep(const char **p)`
  - `determine_token_type` (function, line 2550) `static TokenType determine_token_type(void)`
  - `discover_key` (function, line 2561) `static int discover_key(const char *key_file, const char *volume, TokenType token_type, struct io...`
  - `verb_attach` (function, line 2588) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach` (function, line 2828) `static int verb_detach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 2855) `static int run(int argc, char *argv[])`
  - `ANY_LUKS` (macro, line 54)
  - `CRYPT_SECTOR_SIZE` (macro, line 56)
  - `CRYPT_MAX_SECTOR_SIZE` (macro, line 57)
