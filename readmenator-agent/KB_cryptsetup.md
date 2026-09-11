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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 47) `STATIC_DESTRUCTOR_REGISTER(arg_disks, hashmap_freep);`
  - `assert` (function, line 55) `assert(ret_file);`
  - `log_debug` (function, line 82) `log_debug("Location specification argument contains a colon, but \"%s\" doesn't look like a device specification.\n" "Assuming that \"%s\" is a single device specification.", c + 1, locationspec);`
  - `fprintf` (function, line 150) `fprintf(f, "[Unit]\n" "DefaultDependencies=no\n\n" "[Mount]\n" "What=%s\n" "Where=%s\n" "Options=%s%s\n", device, where, readonly ? "ro" : "rw", canfail ? ",nofail" : "");`
  - `log_warning_errno` (function, line 173) `log_warning_errno(r, "Failed to parse %s, ignoring: %m", device_timeout);`
  - `fputs` (function, line 245) `fputs("After=systemd-random-seed.service\n", f);`
  - `fstab_test_option` (function, line 295) `return fstab_test_option(options, "x-initrd.attach\0") || STR_IN_SET(name, "root", "usr");`
  - `free_and_replace` (function, line 458) `free_and_replace(header_path, p);`
  - `free` (function, line 580) `free(d->uuid);`
  - `mfree` (function, line 588) `return mfree(d);`
  - `log_warning` (function, line 621) `log_warning("Failed to parse %s= kernel command line switch. UUID is invalid, ignoring.", key);`
  - `log_info` (function, line 812) `log_info("Not creating device '%s' because it was not specified on the kernel command line.", name);`
  - `log_error` (function, line 875) `log_error("Failed to parse %s:%u, ignoring.", arg_crypttab, crypttab_line);`
  - `RET_GATHER` (function, line 878) `RET_GATHER(ret, add_crypttab_device(name, device, keyspec, options));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 917) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(crypt_device_hash_ops, char, string_hash_func, string_compare_func, crypto_device, crypt_device_free);`
  - `assert_se` (function, line 923) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 945) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dropin.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/specifier.h`

## src/cryptsetup/cryptsetup-keyfile.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_key_file` (function, line 10) `int find_key_file(const char *key_file, char **search_path, const char *bindname, struct iovec *r...`
  - `STRV_FOREACH` (function, line 32) `STRV_FOREACH(i, search_path)`
  - `assert` (function, line 14) `assert(key_file);`
  - `log_warning_errno` (function, line 48) `log_warning_errno(r, "Key file '%s' too large, ignoring.", key_file);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/cryptsetup/cryptsetup-keyfile.h`

## src/cryptsetup/cryptsetup-keyfile.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `find_key_file` (function, line 5) `int find_key_file(const char *key_file, char **search_path, const char *bindname, struct iovec *ret_key);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup.c`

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
  - `assert` (function, line 34) `assert(friendly_name);`
  - `log_error_errno` (function, line 77) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "PKCS#11 Token support not available.");`
  - `log_warning_errno` (function, line 117) `log_warning_errno(ks, "Failed to extract keyslot index from PKCS#11 JSON data token %i, skipping: %m", token);`
  - `log_info` (function, line 156) `log_info("Automatically discovered security PKCS#11 token '%s' unlocks volume.", uri);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/cryptsetup/cryptsetup-pkcs11.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-util.h`, `src/shared/pkcs11-util.h`, `src/systemd/sd-json.h`

## src/cryptsetup/cryptsetup-pkcs11.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `decrypt_pkcs11_key` (function, line 5) `int decrypt_pkcs11_key( const char *volume_name, const char *friendly_name, const char *pkcs11_uri, const char *key_file, size_t key_file_size, uint64_t key_file_offset, const struct iovec *key_data, `
  - `find_pkcs11_auto_data` (function, line 18) `int find_pkcs11_auto_data( struct crypt_device *cd, char **ret_uri, void **ret_encrypted_key, size_t *ret_encrypted_key_size, int *ret_keyslot);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup.c`

## src/cryptsetup/cryptsetup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PassphraseType` (enum, line 59)
  - `TokenType` (enum, line 68)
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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 130) `STATIC_DESTRUCTOR_REGISTER(arg_cipher, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 154) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(passphrase_type, PassphraseType);`
  - `assert` (function, line 178) `assert(option);`
  - `log_warning_errno` (function, line 197) `log_warning_errno(r, "Failed to parse %s, ignoring: %m", option);`
  - `log_warning` (function, line 202) `log_warning("size= not a multiple of 8, ignoring.");`
  - `SET_FLAG` (function, line 306) `SET_FLAG(arg_ask_password_flags, ASK_PASSWORD_ECHO, r);`
  - `free` (function, line 418) `free(arg_fido2_cid);`
  - `log_error` (function, line 555) `log_error("Build lacks OpenSSL support, cannot measure to PCR banks, ignoring: %s", option);`
  - `free_and_replace` (function, line 651) `free_and_replace(arg_link_keyring, keyring);`
  - `log_debug_errno` (function, line 740) `log_debug_errno(l, "Failed to unescape ID_PART_ENTRY_NAME, skipping device: %m");`
  - `NULSTR_FOREACH` (function, line 749) `NULSTR_FOREACH(i, name_fields) if (sd_device_get_property_value(device, i, &name) >= 0 && !isempty(name)) return strdup(name);`
  - `strdup` (function, line 811) `else return strdup(vol);`
  - `log_debug` (function, line 827) `log_debug("%s: not a LUKS2 device, only passphrases are supported", crypt_get_device_name(cd));`
  - `assert_se` (function, line 832) `assert_se((slot_max = crypt_keyslot_max(CRYPT_LUKS2)) > 0);`
  - `strv_uniq` (function, line 991) `strv_uniq(passwords);`
  - `strncpy` (function, line 1004) `strncpy(c, *p, arg_key_size);`
  - `erase_and_free` (function, line 1006) `erase_and_free(*p);`
  - `cryptsetup_get_volume_key_id` (function, line 1065) `* calculated by cryptsetup_get_volume_key_id(). */ r = cryptsetup_get_volume_key_prefix(cd, name, &prefix);`
  - `log_struct` (function, line 1080) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_TPM_PCR_EXTEND_STR), LOG_MESSAGE("Successfully extended PCR index %u with '%s' and volume key (banks %s).", arg_tpm2_measure_pcr, prefix, joined), LOG_IT`
  - `log_error_errno` (function, line 1090) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "TPM2 support disabled, not measuring volume key.");`
  - `log_notice_errno` (function, line 1170) `log_notice_errno(r, "Volume '%s' has been activated externally while we have been trying to activate it.", volume);`
  - `random_u64` (function, line 1390) `random_u64(), token_type_name ? "-" : "", strempty(token_type_name), strempty(suffix), volume);`
  - `crypt_token_external_path` (function, line 1511) `return crypt_token_external_path();`
  - `log_notice` (function, line 1715) `log_notice("Security token not present for unlocking volume %s, please plug it in.", friendly);`
  - `CLEANUP_ARRAY` (function, line 2113) `CLEANUP_ARRAY(blobs, n_blobs, iovec_array_free);`
  - `log_info` (function, line 2205) `log_info("TPM2 device not present for unlocking %s, waiting for it to become available.", friendly);`
  - `printf` (function, line 2459) `printf("%1$s attach VOLUME SOURCE-DEVICE [KEY-FILE] [CONFIG]\n" "%1$s detach VOLUME\n\n" "%2$sAttach or detach an encrypted block device.%3$s\n\n" " -h --help Show this help\n" " --version Show packag`
  - `version` (function, line 2498) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 2504) `default: assert_not_reached();`
  - `cryptsetup_enable_logging` (function, line 2643) `cryptsetup_enable_logging(cd);`
  - `log_setup` (function, line 2858) `log_setup();`
  - `umask` (function, line 2860) `umask(0022);`
  - `dispatch_verb` (function, line 2874) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2877) `DEFINE_MAIN_FUNCTION(run);`
  - `ANY_LUKS` (macro, line 54) `#define ANY_LUKS`
  - `CRYPT_SECTOR_SIZE` (macro, line 56) `#define CRYPT_SECTOR_SIZE`
  - `CRYPT_MAX_SECTOR_SIZE` (macro, line 57) `#define CRYPT_MAX_SECTOR_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/cryptsetup/cryptsetup-keyfile.h`, `src/cryptsetup/cryptsetup-pkcs11.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/ask-password-api.h`, `src/shared/cryptsetup-fido2.h`, `src/shared/cryptsetup-tpm2.h`, `src/shared/cryptsetup-util.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/libfido2-util.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/pkcs11-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`
