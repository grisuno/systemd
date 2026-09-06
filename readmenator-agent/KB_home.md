# Subsystem: home

## src/home/home-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `suitable_user_name` (function, line 22) `bool suitable_user_name(const char *name)`
  - `suitable_realm` (function, line 48) `int suitable_realm(const char *realm)`
  - `suitable_image_path` (function, line 69) `int suitable_image_path(const char *path)`
  - `supported_fstype` (function, line 76) `bool supported_fstype(const char *fstype)`
  - `split_user_name_realm` (function, line 82) `int split_user_name_realm(const char *t, char **ret_user_name, char **ret_realm)`
  - `bus_message_append_secret` (function, line 123) `int bus_message_append_secret(sd_bus_message *m, UserRecord *secret)`
  - `home_record_dir` (function, line 147) `const char* home_record_dir(void)`
  - `home_system_blob_dir` (function, line 151) `const char* home_system_blob_dir(void)`

## src/home/home-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SD_HOMED_UPDATE_OFFLINE` (macro, line 7)
  - `SD_HOMED_UPDATE_FLAGS_ALL` (macro, line 8)
  - `SD_HOMED_CREATE_FLAGS_ALL` (macro, line 11)
  - `USER_DISK_SIZE_MIN` (macro, line 14)
  - `USER_DISK_SIZE_MAX` (macro, line 15)
  - `USER_DISK_SIZE_DEFAULT_PERCENT` (macro, line 20)
  - `HOME_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 36)

## src/home/homectl-fido2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_fido2_credential_id` (function, line 18) `static int add_fido2_credential_id(
                sd_json_variant **v,
                const vo...`
  - `add_fido2_salt` (function, line 61) `static int add_fido2_salt(
                sd_json_variant **v,
                const void *cid,
...`
  - `identity_add_fido2_parameters` (function, line 120) `int identity_add_fido2_parameters(
                sd_json_variant **v,
                const cha...`

## src/home/homectl-fido2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homectl-pkcs11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `identity_add_token_pin` (function, line 14) `int identity_add_token_pin(sd_json_variant **v, const char *pin)`
  - `add_pkcs11_token_uri` (function, line 63) `static int add_pkcs11_token_uri(sd_json_variant **v, const char *uri)`
  - `add_pkcs11_encrypted_key` (function, line 97) `static int add_pkcs11_encrypted_key(
                sd_json_variant **v,
                const c...`
  - `identity_add_pkcs11_key_data` (function, line 152) `int identity_add_pkcs11_key_data(sd_json_variant **v, const char *uri)`

## src/home/homectl-pkcs11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homectl-recovery-key.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_privileged` (function, line 14) `static int add_privileged(sd_json_variant **v, const char *hashed)`
  - `add_public` (function, line 46) `static int add_public(sd_json_variant **v)`
  - `add_secret` (function, line 67) `static int add_secret(sd_json_variant **v, const char *password)`
  - `identity_add_recovery_key` (function, line 105) `int identity_add_recovery_key(sd_json_variant **v)`

## src/home/homectl-recovery-key.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `identity_properties_specified` (function, line 146) `static bool identity_properties_specified(void)`
  - `acquire_bus` (function, line 163) `static int acquire_bus(sd_bus **bus)`
  - `verb_list_homes` (function, line 180) `static int verb_list_homes(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `acquire_existing_password` (function, line 261) `static int acquire_existing_password(
                const char *user_name,
                User...`
  - `acquire_recovery_key` (function, line 326) `static int acquire_recovery_key(
                const char *user_name,
                UserRecor...`
  - `acquire_token_pin` (function, line 387) `static int acquire_token_pin(
                const char *user_name,
                UserRecord *...`
  - `handle_generic_user_record_error` (function, line 444) `static int handle_generic_user_record_error(
                const char *user_name,
             ...`
  - `acquire_passed_secrets` (function, line 589) `static int acquire_passed_secrets(const char *user_name, UserRecord **ret)`
  - `verb_activate_home` (function, line 629) `static int verb_activate_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 637) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `verb_deactivate_home` (function, line 677) `static int verb_deactivate_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 685) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `dump_home_record` (function, line 708) `static void dump_home_record(UserRecord *hr)`
  - `inspect_home` (function, line 738) `static int inspect_home(sd_bus *bus, const char *name)`
  - `verb_inspect_homes` (function, line 777) `static int verb_inspect_homes(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `authenticate_home` (function, line 801) `static int authenticate_home(sd_bus *bus, const char *name)`
  - `verb_authenticate_homes` (function, line 835) `static int verb_authenticate_homes(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `update_last_change` (function, line 860) `static int update_last_change(sd_json_variant **v, bool with_password, bool override)`
  - `apply_identity_changes` (function, line 914) `static int apply_identity_changes(sd_json_variant **_v)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 956) `JSON_VARIANT_ARRAY_FOREACH(z, per_machine)`
  - `add_disposition` (function, line 1130) `static int add_disposition(sd_json_variant **v)`
  - `acquire_new_home_record` (function, line 1146) `static int acquire_new_home_record(sd_json_variant *input, UserRecord **ret)`
  - `STRV_FOREACH` (function, line 1179) `STRV_FOREACH(i, arg_pkcs11_token_uri)`
  - `STRV_FOREACH` (function, line 1185) `STRV_FOREACH(i, arg_fido2_device)`
  - `acquire_new_password` (function, line 1227) `static int acquire_new_password(
                const char *user_name,
                UserRecor...`
  - `acquire_merged_blob_dir` (function, line 1324) `static int acquire_merged_blob_dir(UserRecord *hr, bool existing, Hashmap **ret)`
  - `HASHMAP_FOREACH_KEY` (function, line 1334) `HASHMAP_FOREACH_KEY(fd_ptr, filename, arg_blob_files)`
  - `FOREACH_DIRENT_ALL` (function, line 1380) `FOREACH_DIRENT_ALL(de, d, return log_error_errno(errno, "Failed to read %s: %m", src_blob_path))`
  - `bus_message_append_blobs` (function, line 1421) `static int bus_message_append_blobs(sd_bus_message *m, Hashmap *blobs)`
  - `HASHMAP_FOREACH_KEY` (function, line 1432) `HASHMAP_FOREACH_KEY(fd_ptr, filename, blobs)`
  - `create_home_common` (function, line 1446) `static int create_home_common(sd_json_variant *input, bool show_enforce_password_policy_hint)`
  - `verb_create_home` (function, line 1563) `static int verb_create_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_adopt_home` (function, line 1598) `static int verb_adopt_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1608) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `register_home_common` (function, line 1630) `static int register_home_common(sd_bus *bus, sd_json_variant *v)`
  - `register_home_one` (function, line 1665) `static int register_home_one(sd_bus *bus, FILE *f, const char *path)`
  - `verb_register_home` (function, line 1680) `static int verb_register_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1702) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `verb_unregister_home` (function, line 1711) `static int verb_unregister_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1723) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `verb_remove_home` (function, line 1741) `static int verb_remove_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1751) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `acquire_updated_home_record` (function, line 1774) `static int acquire_updated_home_record(
                sd_bus *bus,
                const char *...`
  - `STRV_FOREACH` (function, line 1852) `STRV_FOREACH(i, arg_pkcs11_token_uri)`
  - `STRV_FOREACH` (function, line 1858) `STRV_FOREACH(i, arg_fido2_device)`
  - `home_record_reset_human_interaction_permission` (function, line 1891) `static int home_record_reset_human_interaction_permission(UserRecord *hr)`
  - `verb_update_home` (function, line 1915) `static int verb_update_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_passwd_home` (function, line 2092) `static int verb_passwd_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_disk_size` (function, line 2183) `static int parse_disk_size(const char *t, uint64_t *ret)`
  - `verb_resize_home` (function, line 2209) `static int verb_resize_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_home` (function, line 2271) `static int verb_lock_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 2279) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `verb_unlock_home` (function, line 2302) `static int verb_unlock_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 2310) `STRV_FOREACH(i, strv_skip(argv, 1))`
  - `verb_with_home` (function, line 2350) `static int verb_with_home(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_all_homes` (function, line 2473) `static int verb_lock_all_homes(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_deactivate_all_homes` (function, line 2494) `static int verb_deactivate_all_homes(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_rebalance` (function, line 2515) `static int verb_rebalance(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `create_or_register_from_credentials` (function, line 2541) `static int create_or_register_from_credentials(void)`
  - `FOREACH_ARRAY` (function, line 2557) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `has_regular_user` (function, line 2625) `static int has_regular_user(void)`
  - `acquire_group_list` (function, line 2645) `static int acquire_group_list(char ***ret)`
  - `group_completion_callback` (function, line 2699) `static int group_completion_callback(const char *key, char ***ret_list, void *userdata)`
  - `prompt_groups` (function, line 2721) `static int prompt_groups(const char *username, char ***ret_groups)`
  - `shell_is_ok` (function, line 2824) `static int shell_is_ok(const char *path, void *userdata)`
  - `prompt_shell` (function, line 2849) `static int prompt_shell(const char *username, char **ret_shell)`
  - `username_is_ok` (function, line 2879) `static int username_is_ok(const char *name, void *userdata)`
  - `create_interactively` (function, line 2899) `static int create_interactively(void)`
  - `verb_firstboot` (function, line 2998) `static int verb_firstboot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `_drop_from_identity` (function, line 3047) `static int _drop_from_identity(char **fields)`
  - `parse_ssh_authorized_keys` (function, line 3072) `static int parse_ssh_authorized_keys(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_string_field` (function, line 3145) `static int parse_string_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_home_directory_field` (function, line 3160) `static int parse_home_directory_field(sd_json_variant **identity, const char *field, const char *...`
  - `parse_realm_field` (function, line 3179) `static int parse_realm_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_path_field` (function, line 3196) `static int parse_path_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_filename_field` (function, line 3212) `static int parse_filename_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_unsigned_field` (function, line 3223) `static int parse_unsigned_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_u64_field` (function, line 3243) `static int parse_u64_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_size_field` (function, line 3263) `static int parse_size_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_boolean_field` (function, line 3283) `static int parse_boolean_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_mode_field` (function, line 3302) `static int parse_mode_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_timestamp_field` (function, line 3322) `static int parse_timestamp_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_time_field` (function, line 3342) `static int parse_time_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_uid_field` (function, line 3362) `static int parse_uid_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_nice_field` (function, line 3390) `static int parse_nice_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_auto_resize_mode_field` (function, line 3409) `static int parse_auto_resize_mode_field(sd_json_variant **identity, const char *field, const char...`
  - `parse_rebalance_weight` (function, line 3425) `static int parse_rebalance_weight(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_rlimit_field` (function, line 3460) `static int parse_rlimit_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_disk_size_field` (function, line 3528) `static int parse_disk_size_field(sd_json_variant **identity, const char *arg)`
  - `parse_sector_size_field` (function, line 3579) `static int parse_sector_size_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_weight_field` (function, line 3599) `static int parse_weight_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_environment_field` (function, line 3623) `static int parse_environment_field(sd_json_variant **identity, const char *field, const char *arg)`
  - `parse_language_field` (function, line 3657) `static int parse_language_field(char ***languages, const char *arg)`
  - `parse_group_field` (function, line 3692) `static int parse_group_field(
                sd_json_variant **identity,
                const c...`
  - `parse_capability_set_field` (function, line 3741) `static int parse_capability_set_field(
                sd_json_variant **identity,
              ...`
  - `parse_tmpfs_limit_field` (function, line 3773) `static int parse_tmpfs_limit_field(
                sd_json_variant **identity,
                c...`
  - `parse_pkcs11_token_uri_field` (function, line 3809) `static int parse_pkcs11_token_uri_field(const char *arg)`
  - `parse_fido2_device_field` (function, line 3847) `static int parse_fido2_device_field(const char *arg)`
  - `help` (function, line 3880) `static int help(void)`
  - `verb_help` (function, line 4097) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 4101) `static int parse_argv(int argc, char *argv[])`
  - `redirect_bus_mgr` (function, line 5054) `static int redirect_bus_mgr(void)`
  - `is_fallback_shell` (function, line 5084) `static bool is_fallback_shell(const char *p)`
  - `fallback_shell` (function, line 5105) `static int fallback_shell(int argc, char *argv[])`
  - `verb_list_signing_keys` (function, line 5280) `static int verb_list_signing_keys(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_signing_key` (function, line 5366) `static int verb_get_signing_key(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 5377) `STRV_FOREACH(k, keys)`
  - `add_signing_key_one` (function, line 5402) `static int add_signing_key_one(sd_bus *bus, const char *fn, FILE *key)`
  - `verb_add_signing_key` (function, line 5422) `static int verb_add_signing_key(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 5441) `STRV_FOREACH(k, strv_skip(argv, 1))`
  - `add_signing_keys_from_credentials` (function, line 5468) `static int add_signing_keys_from_credentials(void)`
  - `FOREACH_ARRAY` (function, line 5485) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `remove_signing_key_one` (function, line 5515) `static int remove_signing_key_one(sd_bus *bus, const char *fn)`
  - `verb_remove_signing_key` (function, line 5529) `static int verb_remove_signing_key(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 5544) `static int run(int argc, char *argv[])`
  - `drop_from_identity` (macro, line 3045)

## src/home/homed-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_message_read_secret` (function, line 13) `int bus_message_read_secret(sd_bus_message *m, UserRecord **ret, sd_bus_error *error)`
  - `bus_message_read_home_record` (function, line 46) `int bus_message_read_home_record(sd_bus_message *m, UserRecordLoadFlags flags, UserRecord **ret, ...`
  - `bus_message_read_blobs` (function, line 75) `int bus_message_read_blobs(sd_bus_message *m, Hashmap **ret, sd_bus_error *error)`

## src/home/homed-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_parse_config_file` (function, line 8) `int manager_parse_config_file(Manager *m)`
  - `config_parse_default_file_system_type` (function, line 22) `int config_parse_default_file_system_type(
                const char *unit,
                cons...`

## src/home/homed-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed-home-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_unix_record` (function, line 24) `static int property_get_unix_record(
                sd_bus *bus,
                const char *pat...`
  - `property_get_state` (function, line 48) `static int property_get_state(
                sd_bus *bus,
                const char *path,
   ...`
  - `bus_home_client_is_trusted` (function, line 65) `static int bus_home_client_is_trusted(Home *h, sd_bus_message *message, bool strict)`
  - `home_verify_polkit_async` (function, line 86) `static int home_verify_polkit_async(
                Home *h,
                sd_bus_message *mes...`
  - `bus_home_get_record_json` (function, line 114) `int bus_home_get_record_json(
                Home *h,
                sd_bus_message *message,
 ...`
  - `property_get_user_record` (function, line 153) `static int property_get_user_record(
                sd_bus *bus,
                const char *pat...`
  - `bus_home_method_activate` (function, line 177) `int bus_home_method_activate(
                sd_bus_message *message,
                void *user...`
  - `bus_home_method_deactivate` (function, line 223) `int bus_home_method_deactivate(
                sd_bus_message *message,
                void *us...`
  - `bus_home_method_unregister` (function, line 247) `int bus_home_method_unregister(
                sd_bus_message *message,
                void *us...`
  - `bus_home_method_realize` (function, line 279) `int bus_home_method_realize(
                sd_bus_message *message,
                void *userd...`
  - `bus_home_method_remove` (function, line 321) `int bus_home_method_remove(
                sd_bus_message *message,
                void *userda...`
  - `bus_home_method_fixate` (function, line 357) `int bus_home_method_fixate(
                sd_bus_message *message,
                void *userda...`
  - `bus_home_method_authenticate` (function, line 386) `int bus_home_method_authenticate(
                sd_bus_message *message,
                void *...`
  - `bus_home_update_record` (function, line 426) `int bus_home_update_record(
                Home *h,
                sd_bus_message *message,
   ...`
  - `bus_home_method_update` (function, line 495) `int bus_home_method_update(
                sd_bus_message *message,
                void *userda...`
  - `bus_home_method_resize` (function, line 525) `int bus_home_method_resize(
                sd_bus_message *message,
                void *userda...`
  - `bus_home_method_change_password` (function, line 570) `int bus_home_method_change_password(
                sd_bus_message *message,
                voi...`
  - `bus_home_method_lock` (function, line 614) `int bus_home_method_lock(
                sd_bus_message *message,
                void *userdata...`
  - `bus_home_method_unlock` (function, line 640) `int bus_home_method_unlock(
                sd_bus_message *message,
                void *userda...`
  - `bus_home_method_acquire` (function, line 670) `int bus_home_method_acquire(
                sd_bus_message *message,
                void *userd...`
  - `bus_home_method_ref` (function, line 710) `int bus_home_method_ref(
                sd_bus_message *message,
                void *userdata,...`
  - `bus_home_method_release` (function, line 758) `int bus_home_method_release(
                sd_bus_message *message,
                void *userd...`
  - `bus_home_path` (function, line 783) `int bus_home_path(Home *h, char **ret)`
  - `bus_home_object_find` (function, line 789) `static int bus_home_object_find(
                sd_bus *bus,
                const char *path,
 ...`
  - `bus_home_node_enumerator` (function, line 821) `static int bus_home_node_enumerator(
                sd_bus *bus,
                const char *pat...`
  - `HASHMAP_FOREACH` (function, line 840) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `on_deferred_change` (function, line 953) `static int on_deferred_change(sd_event_source *s, void *userdata)`
  - `bus_home_emit_change` (function, line 978) `int bus_home_emit_change(Home *h)`
  - `bus_home_emit_remove` (function, line 1004) `int bus_home_emit_remove(Home *h)`

## src/home/homed-home-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed-home.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `suitable_home_record` (function, line 69) `static int suitable_home_record(UserRecord *hr)`
  - `home_new` (function, line 106) `int home_new(Manager *m, UserRecord *hr, const char *sysfs, Home **ret)`
  - `STRV_FOREACH` (function, line 173) `STRV_FOREACH(a, home->aliases)`
  - `home_free` (function, line 212) `Home *home_free(Home *h)`
  - `home_set_record` (function, line 269) `int home_set_record(Home *h, UserRecord *hr)`
  - `home_save_record` (function, line 339) `int home_save_record(Home *h)`
  - `home_unlink_record` (function, line 368) `int home_unlink_record(Home *h)`
  - `home_unpin` (function, line 393) `static void home_unpin(Home *h)`
  - `home_pin` (function, line 403) `static void home_pin(Home *h)`
  - `home_update_pin_fd` (function, line 426) `static void home_update_pin_fd(Home *h, HomeState state)`
  - `home_maybe_close_luks_lock_fd` (function, line 435) `static void home_maybe_close_luks_lock_fd(Home *h, HomeState state)`
  - `home_maybe_stop_retry_deactivate` (function, line 452) `static void home_maybe_stop_retry_deactivate(Home *h, HomeState state)`
  - `home_on_retry_deactivate` (function, line 469) `static int home_on_retry_deactivate(sd_event_source *s, uint64_t usec, void *userdata)`
  - `home_start_retry_deactivate` (function, line 497) `static void home_start_retry_deactivate(Home *h)`
  - `home_set_state` (function, line 525) `static void home_set_state(Home *h, HomeState state)`
  - `home_parse_worker_stdout` (function, line 554) `static int home_parse_worker_stdout(int _fd, UserRecord **ret)`
  - `home_verify_user_record` (function, line 607) `static int home_verify_user_record(Home *h, UserRecord *hr, bool *ret_signed_locally, sd_bus_erro...`
  - `convert_worker_errno` (function, line 646) `static int convert_worker_errno(Home *h, int e, sd_bus_error *error)`
  - `home_count_bad_authentication` (function, line 706) `static void home_count_bad_authentication(Home *h, int error, bool save)`
  - `home_fixate_finish` (function, line 730) `static void home_fixate_finish(Home *h, int ret, UserRecord *hr)`
  - `error_is_bad_password` (function, line 804) `static bool error_is_bad_password(int ret)`
  - `home_activate_finish` (function, line 825) `static void home_activate_finish(Home *h, int ret, UserRecord *hr)`
  - `home_deactivate_finish` (function, line 876) `static void home_deactivate_finish(Home *h, int ret, UserRecord *hr)`
  - `home_remove_finish` (function, line 901) `static void home_remove_finish(Home *h, int ret, UserRecord *hr)`
  - `home_create_finish` (function, line 945) `static void home_create_finish(Home *h, int ret, UserRecord *hr)`
  - `home_change_finish` (function, line 986) `static void home_change_finish(Home *h, int ret, UserRecord *hr)`
  - `home_locking_finish` (function, line 1033) `static void home_locking_finish(Home *h, int ret, UserRecord *hr)`
  - `home_unlocking_finish` (function, line 1063) `static void home_unlocking_finish(Home *h, int ret, UserRecord *hr)`
  - `home_authenticating_finish` (function, line 1099) `static void home_authenticating_finish(Home *h, int ret, UserRecord *hr)`
  - `home_on_worker_process` (function, line 1138) `static int home_on_worker_process(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `home_start_work` (function, line 1225) `static int home_start_work(
                Home *h,
                const char *verb,
          ...`
  - `HASHMAP_FOREACH_KEY` (function, line 1280) `HASHMAP_FOREACH_KEY(fd_ptr, blob_filename, blobs)`
  - `home_ratelimit` (function, line 1390) `static int home_ratelimit(Home *h, sd_bus_error *error)`
  - `home_fixate_internal` (function, line 1422) `static int home_fixate_internal(
                Home *h,
                UserRecord *secret,
   ...`
  - `home_fixate` (function, line 1448) `int home_fixate(Home *h, UserRecord *secret, sd_bus_error *error)`
  - `home_activate_internal` (function, line 1476) `static int home_activate_internal(Home *h, UserRecord *secret, HomeState for_state, sd_bus_error ...`
  - `home_activate` (function, line 1491) `int home_activate(Home *h, bool if_referenced, UserRecord *secret, sd_bus_error *error)`
  - `home_authenticate_internal` (function, line 1528) `static int home_authenticate_internal(Home *h, UserRecord *secret, HomeState for_state, sd_bus_er...`
  - `home_authenticate` (function, line 1543) `int home_authenticate(Home *h, UserRecord *secret, sd_bus_error *error)`
  - `home_deactivate_internal` (function, line 1573) `static int home_deactivate_internal(Home *h, bool force, sd_bus_error *error)`
  - `home_deactivate` (function, line 1596) `int home_deactivate(Home *h, bool force, sd_bus_error *error)`
  - `home_create` (function, line 1617) `int home_create(Home *h, UserRecord *secret, Hashmap *blobs, uint64_t flags, sd_bus_error *error)`
  - `home_remove` (function, line 1668) `int home_remove(Home *h, sd_bus_error *error)`
  - `user_record_extend_with_binding` (function, line 1698) `static int user_record_extend_with_binding(UserRecord *hr, UserRecord *with_binding, UserRecordLo...`
  - `home_update_internal` (function, line 1729) `static int home_update_internal(
                Home *h,
                const char *verb,
     ...`
  - `home_update` (function, line 1808) `int home_update(Home *h, UserRecord *hr, Hashmap *blobs, uint64_t flags, sd_bus_error *error)`
  - `home_resize` (function, line 1846) `int home_resize(Home *h,
                uint64_t disk_size,
                UserRecord *secret,
...`
  - `home_may_change_password` (function, line 1932) `static int home_may_change_password(
                Home *h,
                sd_bus_error *error)`
  - `home_passwd` (function, line 1951) `int home_passwd(Home *h,
                UserRecord *new_secret,
                UserRecord *old_...`
  - `home_unregister` (function, line 2048) `int home_unregister(Home *h, sd_bus_error *error)`
  - `home_lock` (function, line 2082) `int home_lock(Home *h, sd_bus_error *error)`
  - `home_unlock_internal` (function, line 2110) `static int home_unlock_internal(Home *h, UserRecord *secret, HomeState for_state, sd_bus_error *e...`
  - `home_unlock` (function, line 2125) `int home_unlock(Home *h, UserRecord *secret, sd_bus_error *error)`
  - `home_get_state` (function, line 2152) `HomeState home_get_state(Home *h)`
  - `home_process_notify` (function, line 2176) `void home_process_notify(Home *h, char **l, int fd)`
  - `home_killall` (function, line 2222) `int home_killall(Home *h)`
  - `home_get_disk_status_luks` (function, line 2270) `static int home_get_disk_status_luks(
                Home *h,
                HomeState state,
 ...`
  - `home_get_disk_status_directory` (function, line 2412) `static int home_get_disk_status_directory(
                Home *h,
                HomeState sta...`
  - `home_get_disk_status_internal` (function, line 2569) `static int home_get_disk_status_internal(
                Home *h,
                HomeState stat...`
  - `home_get_disk_status` (function, line 2617) `int home_get_disk_status(
                Home *h,
                uint64_t *ret_disk_size,
     ...`
  - `home_augment_status` (function, line 2641) `int home_augment_status(
                Home *h,
                UserRecordLoadFlags flags,
    ...`
  - `on_home_ref_eof` (function, line 2742) `static int on_home_ref_eof(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `home_create_fifo` (function, line 2769) `int home_create_fifo(Home *h, bool please_suspend)`
  - `home_dispatch_acquire` (function, line 2824) `static int home_dispatch_acquire(Home *h, Operation *o)`
  - `home_is_referenced` (function, line 2884) `bool home_is_referenced(Home *h)`
  - `home_shall_suspend` (function, line 2890) `bool home_shall_suspend(Home *h)`
  - `home_dispatch_release` (function, line 2897) `static int home_dispatch_release(Home *h, Operation *o)`
  - `home_dispatch_lock_all` (function, line 2946) `static int home_dispatch_lock_all(Home *h, Operation *o)`
  - `home_dispatch_deactivate_all` (function, line 2991) `static int home_dispatch_deactivate_all(Home *h, Operation *o)`
  - `home_dispatch_pipe_eof` (function, line 3036) `static int home_dispatch_pipe_eof(Home *h, Operation *o)`
  - `home_dispatch_deactivate_force` (function, line 3080) `static int home_dispatch_deactivate_force(Home *h, Operation *o)`
  - `on_pending` (function, line 3121) `static int on_pending(sd_event_source *s, void *userdata)`
  - `home_schedule_operation` (function, line 3160) `int home_schedule_operation(Home *h, Operation *o, sd_bus_error *error)`
  - `home_get_image_path_seat` (function, line 3195) `static int home_get_image_path_seat(Home *h, char **ret)`
  - `home_auto_login` (function, line 3230) `int home_auto_login(Home *h, char ***ret_seats)`
  - `home_set_current_message` (function, line 3276) `int home_set_current_message(Home *h, sd_bus_message *m)`
  - `home_wait_for_worker` (function, line 3292) `int home_wait_for_worker(Home *h)`
  - `home_shall_rebalance` (function, line 3316) `bool home_shall_rebalance(Home *h)`
  - `home_is_busy` (function, line 3333) `bool home_is_busy(Home *h)`
  - `RETRY_DEACTIVATE_USEC` (macro, line 52)
  - `HOME_USERS_MAX` (macro, line 53)
  - `PENDING_OPERATIONS_MAX` (macro, line 55)

## src/home/homed-home.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Home` (struct, line 104)
  - `HOME_STATE_IS_ACTIVE` (function, line 39) `static inline bool HOME_STATE_IS_ACTIVE(HomeState state)`
  - `HOME_STATE_IS_EXECUTING_OPERATION` (function, line 50) `static inline bool HOME_STATE_IS_EXECUTING_OPERATION(HomeState state)`
  - `HOME_STATE_SHALL_PIN` (function, line 74) `static inline bool HOME_STATE_SHALL_PIN(HomeState state)`
  - `HOME_STATE_MAY_RETRY_DEACTIVATE` (function, line 87) `static inline bool HOME_STATE_MAY_RETRY_DEACTIVATE(HomeState state)`
  - `HOME_STATE_SHALL_REBALANCE` (macro, line 85)

## src/home/homed-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_auto_login` (function, line 33) `static int property_get_auto_login(
                sd_bus *bus,
                const char *path...`
  - `HASHMAP_FOREACH` (function, line 53) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `STRV_FOREACH` (function, line 69) `STRV_FOREACH(s, seats)`
  - `lookup_user_name` (function, line 79) `static int lookup_user_name(
                Manager *m,
                sd_bus_message *message,...`
  - `method_get_home_by_name` (function, line 124) `static int method_get_home_by_name(
                sd_bus_message *message,
                void...`
  - `method_get_home_by_uid` (function, line 160) `static int method_get_home_by_uid(
                sd_bus_message *message,
                void ...`
  - `method_list_homes` (function, line 200) `static int method_list_homes(
                sd_bus_message *message,
                void *user...`
  - `HASHMAP_FOREACH` (function, line 220) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `method_get_user_record_by_name` (function, line 248) `static int method_get_user_record_by_name(
                sd_bus_message *message,
             ...`
  - `method_get_user_record_by_uid` (function, line 285) `static int method_get_user_record_by_uid(
                sd_bus_message *message,
              ...`
  - `generic_home_method` (function, line 323) `static int generic_home_method(
                Manager *m,
                sd_bus_message *messa...`
  - `method_activate_home` (function, line 348) `static int method_activate_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_deactivate_home` (function, line 352) `static int method_deactivate_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `check_for_conflicts` (function, line 356) `static int check_for_conflicts(Manager *m, const char *name, sd_bus_error *error)`
  - `validate_and_allocate_home` (function, line 381) `static int validate_and_allocate_home(Manager *m, UserRecord *hr, Hashmap *blobs, Home **ret, sd_...`
  - `STRV_FOREACH` (function, line 405) `STRV_FOREACH(a, hr->aliases)`
  - `method_register_home` (function, line 492) `static int method_register_home(
                sd_bus_message *message,
                void *u...`
  - `method_adopt_home` (function, line 532) `static int method_adopt_home(
                sd_bus_message *message,
                void *user...`
  - `method_unregister_home` (function, line 573) `static int method_unregister_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_create_home` (function, line 577) `static int method_create_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_realize_home` (function, line 640) `static int method_realize_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_remove_home` (function, line 644) `static int method_remove_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_fixate_home` (function, line 648) `static int method_fixate_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_authenticate_home` (function, line 652) `static int method_authenticate_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_update_home` (function, line 656) `static int method_update_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_resize_home` (function, line 689) `static int method_resize_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_change_password_home` (function, line 693) `static int method_change_password_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_lock_home` (function, line 697) `static int method_lock_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_unlock_home` (function, line 701) `static int method_unlock_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_acquire_home` (function, line 705) `static int method_acquire_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_ref_home` (function, line 709) `static int method_ref_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_home` (function, line 713) `static int method_release_home(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_lock_all_homes` (function, line 717) `static int method_lock_all_homes(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 728) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `method_deactivate_all_homes` (function, line 755) `static int method_deactivate_all_homes(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 767) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `method_rebalance` (function, line 791) `static int method_rebalance(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_signing_keys` (function, line 810) `static int method_list_signing_keys(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH_KEY` (function, line 848) `HASHMAP_FOREACH_KEY(pkey, fn, m->public_keys)`
  - `method_get_signing_key` (function, line 870) `static int method_get_signing_key(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `valid_public_key_name` (function, line 916) `static bool valid_public_key_name(const char *fn)`
  - `manager_has_public_key` (function, line 931) `static bool manager_has_public_key(Manager *m, EVP_PKEY *needle)`
  - `HASHMAP_FOREACH` (function, line 938) `HASHMAP_FOREACH(pkey, m->public_keys)`
  - `method_add_signing_key` (function, line 952) `static int method_add_signing_key(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_remove_signing_key` (function, line 1029) `static int method_remove_signing_key(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `on_deferred_auto_login` (function, line 1300) `static int on_deferred_auto_login(sd_event_source *s, void *userdata)`
  - `bus_manager_emit_auto_login_changed` (function, line 1317) `int bus_manager_emit_auto_login_changed(Manager *m)`

## src/home/homed-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_watch_home` (function, line 97) `static void manager_watch_home(Manager *m)`
  - `on_home_inotify` (function, line 136) `static int on_home_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `sigusr1_handler` (function, line 211) `static int sigusr1_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_new` (function, line 225) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 287) `Manager* manager_free(Manager *m)`
  - `manager_verify_user_record` (function, line 327) `int manager_verify_user_record(Manager *m, UserRecord *hr)`
  - `HASHMAP_FOREACH` (function, line 359) `HASHMAP_FOREACH(pkey, m->public_keys)`
  - `manager_add_home_by_record` (function, line 380) `static int manager_add_home_by_record(
                Manager *m,
                const char *na...`
  - `manager_enumerate_records` (function, line 487) `static int manager_enumerate_records(Manager *m)`
  - `FOREACH_DIRENT` (function, line 497) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read record directory: %m"))`
  - `search_quota` (function, line 521) `static int search_quota(uid_t uid, const char *exclude_quota_path)`
  - `FOREACH_STRING` (function, line 540) `FOREACH_STRING(where, get_home_root(), "/tmp/", "/var/", "/var/mail/", "/var/tmp/", "/var/spool/")`
  - `manager_acquire_uid` (function, line 594) `static int manager_acquire_uid(
                Manager *m,
                uid_t start_uid,
    ...`
  - `manager_add_home_by_image` (function, line 703) `static int manager_add_home_by_image(
                Manager *m,
                const char *use...`
  - `manager_augment_record_with_uid` (function, line 800) `int manager_augment_record_with_uid(
                Manager *m,
                UserRecord *hr)`
  - `manager_assess_image` (function, line 857) `static int manager_assess_image(
                Manager *m,
                int dir_fd,
        ...`
  - `manager_adopt_home` (function, line 977) `int manager_adopt_home(Manager *m, const char *path)`
  - `manager_enumerate_images` (function, line 996) `int manager_enumerate_images(Manager *m)`
  - `manager_connect_bus` (function, line 1015) `static int manager_connect_bus(Manager *m)`
  - `manager_bind_varlink` (function, line 1057) `static int manager_bind_varlink(Manager *m)`
  - `on_notify_socket` (function, line 1121) `static int on_notify_socket(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_listen_notify` (function, line 1151) `static int manager_listen_notify(Manager *m)`
  - `manager_add_device` (function, line 1173) `static int manager_add_device(Manager *m, sd_device *d)`
  - `manager_on_device` (function, line 1231) `static int manager_on_device(sd_device_monitor *monitor, sd_device *d, void *userdata)`
  - `manager_watch_devices` (function, line 1263) `static int manager_watch_devices(Manager *m)`
  - `manager_enumerate_devices` (function, line 1288) `static int manager_enumerate_devices(Manager *m)`
  - `FOREACH_DEVICE` (function, line 1302) `FOREACH_DEVICE(e, d)`
  - `manager_load_key_pair` (function, line 1311) `static int manager_load_key_pair(Manager *m)`
  - `manager_generate_key_pair` (function, line 1348) `static int manager_generate_key_pair(Manager *m)`
  - `manager_acquire_key_pair` (function, line 1427) `int manager_acquire_key_pair(Manager *m)`
  - `manager_sign_user_record` (function, line 1445) `int manager_sign_user_record(Manager *m, UserRecord *u, UserRecord **ret, sd_bus_error *error)`
  - `manager_load_public_key_one` (function, line 1463) `static int manager_load_public_key_one(Manager *m, const char *path)`
  - `manager_load_public_keys` (function, line 1511) `static int manager_load_public_keys(Manager *m)`
  - `manager_startup` (function, line 1534) `int manager_startup(Manager *m)`
  - `manager_revalidate_image` (function, line 1575) `void manager_revalidate_image(Manager *m, Home *h)`
  - `manager_gc_images` (function, line 1640) `int manager_gc_images(Manager *m)`
  - `manager_gc_blob` (function, line 1660) `static int manager_gc_blob(Manager *m)`
  - `FOREACH_DIRENT` (function, line 1673) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read system blob directory: %m"))`
  - `on_deferred_rescan` (function, line 1685) `static int on_deferred_rescan(sd_event_source *s, void *userdata)`
  - `manager_enqueue_rescan` (function, line 1695) `int manager_enqueue_rescan(Manager *m)`
  - `on_deferred_gc` (function, line 1721) `static int on_deferred_gc(sd_event_source *s, void *userdata)`
  - `manager_enqueue_gc` (function, line 1730) `int manager_enqueue_gc(Manager *m, Home *focus)`
  - `manager_shall_rebalance` (function, line 1767) `static bool manager_shall_rebalance(Manager *m)`
  - `home_cmp` (function, line 1782) `static int home_cmp(Home *const*a, Home *const*b)`
  - `manager_rebalance_calculate` (function, line 1801) `static int manager_rebalance_calculate(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1821) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `manager_rebalance_apply` (function, line 1952) `static int manager_rebalance_apply(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1958) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `manager_rebalance_reply_messages` (function, line 1977) `static void manager_rebalance_reply_messages(Manager *m)`
  - `manager_rebalance_now` (function, line 1995) `static int manager_rebalance_now(Manager *m)`
  - `on_rebalance_timer` (function, line 2077) `static int on_rebalance_timer(sd_event_source *s, usec_t t, void *userdata)`
  - `manager_schedule_rebalance` (function, line 2087) `int manager_schedule_rebalance(Manager *m, bool immediately)`
  - `manager_reschedule_rebalance` (function, line 2183) `int manager_reschedule_rebalance(Manager *m)`
  - `manager_get_home_by_name` (function, line 2200) `int manager_get_home_by_name(Manager *m, const char *user_name, Home **ret)`
  - `KEY_PATHS_NULSTR` (macro, line 73)
  - `UID_CLAMP_INTO_HOME_RANGE` (macro, line 84)

## src/home/homed-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 21)

## src/home/homed-operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `operation_new` (function, line 10) `Operation *operation_new(OperationType type, sd_bus_message *m)`
  - `operation_free` (function, line 31) `static Operation *operation_free(Operation *o)`
  - `operation_result` (function, line 67) `void operation_result(Operation *o, int ret, const sd_bus_error *error)`

## src/home/homed-operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 36)
  - `operation_result_unref` (function, line 56) `static inline Operation* operation_result_unref(Operation *o, int ret, const sd_bus_error *error)`

## src/home/homed-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 19)
  - `client_is_trusted` (function, line 28) `static bool client_is_trusted(sd_varlink *link, Home *h)`
  - `build_user_json` (function, line 44) `static int build_user_json(Home *h, bool trusted, sd_json_variant **ret)`
  - `home_user_match_lookup_parameters` (function, line 67) `static bool home_user_match_lookup_parameters(LookupParameters *p, Home *h)`
  - `vl_method_get_user_record` (function, line 80) `int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `HASHMAP_FOREACH` (function, line 120) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `build_group_json` (function, line 155) `static int build_group_json(Home *h, sd_json_variant **ret)`
  - `home_group_match_lookup_parameters` (function, line 176) `static bool home_group_match_lookup_parameters(LookupParameters *p, Home *h)`
  - `vl_method_get_group_record` (function, line 189) `int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `HASHMAP_FOREACH` (function, line 226) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `vl_method_get_memberships` (function, line 256) `int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `STRV_FOREACH` (function, line 301) `STRV_FOREACH(i, h->record->member_of)`
  - `HASHMAP_FOREACH` (function, line 317) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `HASHMAP_FOREACH` (function, line 330) `HASHMAP_FOREACH(h, m->homes_by_uid)`
  - `STRV_FOREACH` (function, line 337) `STRV_FOREACH(j, h->record->member_of)`

## src/home/homed-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(int argc, char *argv[])`

## src/home/homework-blob.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `copy_one_blob` (function, line 23) `static int copy_one_blob(
                int src_fd,
                int dest_dfd,
             ...`
  - `replace_blob_at` (function, line 136) `static int replace_blob_at(
                int src_base_dfd,
                const char *src_nam...`
  - `home_reconcile_blob_dirs` (function, line 211) `int home_reconcile_blob_dirs(UserRecord *h, int root_fd, int reconciled)`
  - `home_apply_new_blob_dir` (function, line 246) `int home_apply_new_blob_dir(UserRecord *h, Hashmap *blobs)`
  - `HASHMAP_FOREACH_KEY` (function, line 280) `HASHMAP_FOREACH_KEY(v, filename, blobs)`

## src/home/homework-blob.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-cifs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `home_setup_cifs` (function, line 25) `int home_setup_cifs(
                UserRecord *h,
                HomeSetupFlags flags,
       ...`
  - `STRV_FOREACH` (function, line 76) `STRV_FOREACH(pw, h->password)`
  - `home_activate_cifs` (function, line 157) `int home_activate_cifs(
                UserRecord *h,
                HomeSetupFlags flags,
    ...`
  - `home_create_cifs` (function, line 199) `int home_create_cifs(UserRecord *h, HomeSetup *setup, UserRecord **ret_home)`

## src/home/homework-cifs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-directory.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `home_setup_directory` (function, line 23) `int home_setup_directory(UserRecord *h, HomeSetup *setup)`
  - `home_activate_directory` (function, line 64) `int home_activate_directory(
                UserRecord *h,
                HomeSetupFlags flags,...`
  - `home_create_directory_or_subvolume` (function, line 113) `int home_create_directory_or_subvolume(UserRecord *h, HomeSetup *setup, UserRecord **ret_home)`
  - `home_resize_directory` (function, line 265) `int home_resize_directory(
                UserRecord *h,
                HomeSetupFlags flags,
 ...`

## src/home/homework-directory.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-fido2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fido2_use_token` (function, line 10) `int fido2_use_token(
                UserRecord *h,
                UserRecord *secret,
         ...`

## src/home/homework-fido2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-fscrypt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fscrypt_unlink_key` (function, line 41) `static int fscrypt_unlink_key(UserRecord *h)`
  - `FOREACH_ARRAY` (function, line 69) `FOREACH_ARRAY(key, ((key_serial_t *) keyring), n_keys)`
  - `home_flush_keyring_fscrypt` (function, line 108) `int home_flush_keyring_fscrypt(UserRecord *h)`
  - `fscrypt_upload_volume_key` (function, line 132) `static int fscrypt_upload_volume_key(
                const uint8_t key_descriptor[static FS_KEY_...`
  - `calculate_key_descriptor` (function, line 173) `static void calculate_key_descriptor(
                const void *key,
                size_t key...`
  - `fscrypt_slot_try_one` (function, line 190) `static int fscrypt_slot_try_one(
                const char *password,
                const void...`
  - `fscrypt_slot_try_many` (function, line 281) `static int fscrypt_slot_try_many(
                char **passwords,
                const void *s...`
  - `STRV_FOREACH` (function, line 290) `STRV_FOREACH(i, passwords)`
  - `fscrypt_setup` (function, line 299) `static int fscrypt_setup(
                const PasswordCache *cache,
                char **pass...`
  - `NULSTR_FOREACH` (function, line 316) `NULSTR_FOREACH(xa, xattr_buf)`
  - `FOREACH_ARGUMENT` (function, line 350) `FOREACH_ARGUMENT(list, cache->pkcs11_passwords, cache->fido2_passwords, password)`
  - `home_setup_fscrypt` (function, line 366) `int home_setup_fscrypt(
                UserRecord *h,
                HomeSetup *setup,
        ...`
  - `fscrypt_slot_set` (function, line 469) `static int fscrypt_slot_set(
                int root_fd,
                const void *volume_key,...`
  - `home_create_fscrypt` (function, line 549) `int home_create_fscrypt(
                UserRecord *h,
                HomeSetup *setup,
       ...`
  - `STRV_FOREACH` (function, line 631) `STRV_FOREACH(i, effective_passwords)`
  - `home_passwd_fscrypt` (function, line 702) `int home_passwd_fscrypt(
                UserRecord *h,
                HomeSetup *setup,
       ...`
  - `STRV_FOREACH` (function, line 727) `STRV_FOREACH(p, effective_passwords)`
  - `NULSTR_FOREACH` (function, line 739) `NULSTR_FOREACH(xa, xattr_buf)`

## src/home/homework-fscrypt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-luks.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run_mark_dirty` (function, line 86) `int run_mark_dirty(int fd, bool b)`
  - `run_mark_dirty_by_path` (function, line 121) `int run_mark_dirty_by_path(const char *path, bool b)`
  - `probe_file_system_by_fd` (function, line 133) `static int probe_file_system_by_fd(
                int fd,
                char **ret_fstype,
  ...`
  - `probe_file_system_by_path` (function, line 193) `static int probe_file_system_by_path(const char *path, char **ret_fstype, sd_id128_t *ret_uuid)`
  - `block_get_size_by_fd` (function, line 203) `static int block_get_size_by_fd(int fd, uint64_t *ret)`
  - `block_get_size_by_path` (function, line 218) `static int block_get_size_by_path(const char *path, uint64_t *ret)`
  - `run_fsck` (function, line 228) `static int run_fsck(const char *node, const char *fstype)`
  - `upload_to_keyring` (function, line 276) `static int upload_to_keyring(UserRecord *h, const void *vk, size_t vks, key_serial_t *ret)`
  - `luks_try_passwords` (function, line 303) `static int luks_try_passwords(
                UserRecord *h,
                struct crypt_device...`
  - `STRV_FOREACH` (function, line 317) `STRV_FOREACH(pp, passwords)`
  - `luks_get_volume_key` (function, line 338) `static int luks_get_volume_key(
                UserRecord *h,
                struct crypt_devic...`
  - `FOREACH_ARGUMENT` (function, line 370) `FOREACH_ARGUMENT(list,
                         cache ? cache->pkcs11_passwords : NULL,
         ...`
  - `luks_setup` (function, line 398) `static int luks_setup(
                UserRecord *h,
                const char *node,
         ...`
  - `make_dm_names` (function, line 501) `static int make_dm_names(UserRecord *h, HomeSetup *setup)`
  - `acquire_open_luks_device` (function, line 521) `static int acquire_open_luks_device(
                UserRecord *h,
                HomeSetup *se...`
  - `luks_open` (function, line 553) `static int luks_open(
                UserRecord *h,
                HomeSetup *setup,
          ...`
  - `fs_validate` (function, line 628) `static int fs_validate(
                const char *dm_node,
                sd_id128_t uuid,
   ...`
  - `luks_validate` (function, line 664) `static int luks_validate(
                int fd,
                const char *label,
            ...`
  - `crypt_device_to_evp_cipher` (function, line 799) `static int crypt_device_to_evp_cipher(struct crypt_device *cd, const EVP_CIPHER **ret)`
  - `luks_validate_home_record` (function, line 848) `static int luks_validate_home_record(
                struct crypt_device *cd,
                Us...`
  - `format_luks_token_text` (function, line 969) `static int format_luks_token_text(
                struct crypt_device *cd,
                UserR...`
  - `home_store_header_identity_luks` (function, line 1049) `int home_store_header_identity_luks(
                UserRecord *h,
                HomeSetup *se...`
  - `run_fitrim` (function, line 1118) `int run_fitrim(int root_fd)`
  - `run_fallocate` (function, line 1141) `int run_fallocate(int backing_fd, const struct stat *st)`
  - `run_fallocate_by_path` (function, line 1184) `int run_fallocate_by_path(const char *backing_path)`
  - `lock_image_fd` (function, line 1194) `static int lock_image_fd(int image_fd, const char *ip)`
  - `open_image_file` (function, line 1232) `static int open_image_file(
                UserRecord *h,
                const char *force_imag...`
  - `home_setup_luks` (function, line 1272) `int home_setup_luks(
                UserRecord *h,
                HomeSetupFlags flags,
       ...`
  - `print_size_summary` (function, line 1529) `static void print_size_summary(uint64_t host_size, uint64_t encrypted_size, const struct statfs *...`
  - `home_auto_grow_luks` (function, line 1539) `static int home_auto_grow_luks(
                UserRecord *h,
                HomeSetup *setup,
...`
  - `home_activate_luks` (function, line 1575) `int home_activate_luks(
                UserRecord *h,
                HomeSetupFlags flags,
    ...`
  - `home_deactivate_luks` (function, line 1672) `int home_deactivate_luks(UserRecord *h, HomeSetup *setup)`
  - `home_trim_luks` (function, line 1721) `int home_trim_luks(UserRecord *h, HomeSetup *setup)`
  - `build_good_pbkdf` (function, line 1735) `static struct crypt_pbkdf_type* build_good_pbkdf(struct crypt_pbkdf_type *buffer, UserRecord *hr)`
  - `build_minimal_pbkdf` (function, line 1754) `static struct crypt_pbkdf_type* build_minimal_pbkdf(struct crypt_pbkdf_type *buffer, UserRecord *hr)`
  - `luks_format` (function, line 1771) `static int luks_format(
                const char *node,
                const char *dm_name,
  ...`
  - `user_record_luks_cipher` (function, line 1827) `user_record_luks_cipher(hr),
                        user_record_luks_cipher_mode(hr),
          ...`
  - `STRV_FOREACH` (function, line 1842) `STRV_FOREACH(pp, effective_passwords)`
  - `make_partition_table` (function, line 1899) `static int make_partition_table(
                int fd,
                uint32_t sector_size,
  ...`
  - `supported_fs_size` (function, line 2022) `static bool supported_fs_size(const char *fstype, uint64_t host_size)`
  - `wait_for_devlink` (function, line 2032) `static int wait_for_devlink(const char *path)`
  - `calculate_initial_image_size` (function, line 2098) `static int calculate_initial_image_size(UserRecord *h, int image_fd, const char *fstype, uint64_t...`
  - `home_truncate` (function, line 2146) `static int home_truncate(
                UserRecord *h,
                int fd,
                ...`
  - `home_create_luks` (function, line 2183) `int home_create_luks(
                UserRecord *h,
                HomeSetup *setup,
          ...`
  - `home_get_state_luks` (function, line 2599) `int home_get_state_luks(UserRecord *h, HomeSetup *setup)`
  - `can_resize_fs` (function, line 2621) `static int can_resize_fs(int fd, uint64_t old_size, uint64_t new_size)`
  - `ext4_offline_resize_fs` (function, line 2668) `static int ext4_offline_resize_fs(
                HomeSetup *setup,
                uint64_t new...`
  - `prepare_resize_partition` (function, line 2769) `static int prepare_resize_partition(
                int fd,
                uint64_t partition_o...`
  - `get_maximum_partition_size` (function, line 2858) `static int get_maximum_partition_size(
                int fd,
                struct fdisk_parti...`
  - `ask_cb` (function, line 2893) `static int ask_cb(struct fdisk_context *c, struct fdisk_ask *ask, void *userdata)`
  - `apply_resize_partition` (function, line 2915) `static int apply_resize_partition(
                int fd,
                sd_id128_t disk_uuids,...`
  - `get_smallest_fs_size` (function, line 2977) `static int get_smallest_fs_size(int fd, uint64_t *ret)`
  - `get_largest_image_size` (function, line 3020) `static int get_largest_image_size(int fd, const struct stat *st, uint64_t *ret)`
  - `resize_fs_loop` (function, line 3053) `static int resize_fs_loop(
                UserRecord *h,
                HomeSetup *setup,
     ...`
  - `resize_image_loop` (function, line 3140) `static int resize_image_loop(
                UserRecord *h,
                HomeSetup *setup,
  ...`
  - `home_resize_luks` (function, line 3211) `int home_resize_luks(
                UserRecord *h,
                HomeSetupFlags flags,
      ...`
  - `home_passwd_luks` (function, line 3681) `int home_passwd_luks(
                UserRecord *h,
                HomeSetupFlags flags,
      ...`
  - `home_lock_luks` (function, line 3768) `int home_lock_luks(UserRecord *h, HomeSetup *setup)`
  - `home_unlock_luks` (function, line 3800) `int home_unlock_luks(UserRecord *h, HomeSetup *setup, const PasswordCache *cache)`
  - `device_is_gone` (function, line 3841) `static int device_is_gone(HomeSetup *setup)`
  - `device_monitor_handler` (function, line 3869) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `wait_for_block_device_gone` (function, line 3888) `int wait_for_block_device_gone(HomeSetup *setup, usec_t timeout_usec)`
  - `home_auto_shrink_luks` (function, line 3963) `int home_auto_shrink_luks(UserRecord *h, HomeSetup *setup, PasswordCache *cache)`
  - `luks_volume_key_size_convert` (function, line 3999) `uint64_t luks_volume_key_size_convert(struct crypt_device *cd)`
  - `DISK_SIZE_ROUND_DOWN` (macro, line 72)
  - `DISK_SIZE_ROUND_UP` (macro, line 75)
  - `GPT_LUKS2_OVERHEAD` (macro, line 83)
  - `HOME_MIN_FREE` (macro, line 2976)

## src/home/homework-luks.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mount_options_for_fstype` (function, line 22) `static const char *mount_options_for_fstype(const char *fstype)`
  - `home_mount_node` (function, line 43) `int home_mount_node(
                const char *node,
                const char *fstype,
      ...`
  - `home_unshare_and_mkdir` (function, line 79) `int home_unshare_and_mkdir(void)`
  - `home_unshare_and_mount` (function, line 95) `int home_unshare_and_mount(
                const char *node,
                const char *fstype,...`
  - `home_move_mount` (function, line 124) `int home_move_mount(const char *mount_suffix, const char *target)`
  - `append_identity_range` (function, line 158) `static int append_identity_range(char **text, uid_t start, uid_t next_start, uid_t exclude)`
  - `make_home_userns` (function, line 186) `static int make_home_userns(uid_t stored_uid, uid_t exposed_uid)`
  - `home_shift_uid` (function, line 244) `int home_shift_uid(int dir_fd, const char *target, uid_t stored_uid, uid_t exposed_uid, int *ret_...`

## src/home/homework-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework-password-cache.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `password_cache_free` (function, line 9) `void password_cache_free(PasswordCache *cache)`
  - `password_cache_load_keyring` (function, line 18) `void password_cache_load_keyring(UserRecord *h, PasswordCache *cache)`

## src/home/homework-password-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PasswordCache` (struct, line 7)
  - `password_cache_contains` (function, line 19) `static inline bool password_cache_contains(const PasswordCache *cache, const char *p)`

## src/home/homework-pkcs11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pkcs11_callback_data_release` (function, line 12) `void pkcs11_callback_data_release(struct pkcs11_callback_data *data)`
  - `pkcs11_callback` (function, line 16) `int pkcs11_callback(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HANDLE sessi...`
  - `STRV_FOREACH` (function, line 74) `STRV_FOREACH(i, data->secret->token_pin)`

## src/home/homework-pkcs11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pkcs11_callback_data` (struct, line 8)

## src/home/homework-quota.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `home_update_quota_btrfs` (function, line 16) `int home_update_quota_btrfs(UserRecord *h, int fd, const char *path)`
  - `home_update_quota_classic` (function, line 50) `int home_update_quota_classic(UserRecord *h, int fd, const char *path)`
  - `home_update_quota_auto` (function, line 97) `int home_update_quota_auto(UserRecord *h, int fd, const char *path)`

## src/home/homework-quota.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/homework.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_authenticate` (function, line 56) `int user_record_authenticate(
                UserRecord *h,
                UserRecord *secret,
...`
  - `FOREACH_ARRAY` (function, line 134) `FOREACH_ARRAY(i, h->pkcs11_encrypted_key, h->n_pkcs11_encrypted_key)
                STRV_FOREACH...`
  - `FOREACH_ARRAY` (function, line 146) `FOREACH_ARRAY(i, h->fido2_hmac_salt, h->n_fido2_hmac_salt)
                /* See if any of the p...`
  - `FOREACH_ARRAY` (function, line 159) `FOREACH_ARRAY(i, h->pkcs11_encrypted_key, h->n_pkcs11_encrypted_key)`
  - `FOREACH_ARRAY` (function, line 217) `FOREACH_ARRAY(i, h->fido2_hmac_salt, h->n_fido2_hmac_salt)`
  - `drop_caches_now` (function, line 310) `static void drop_caches_now(void)`
  - `home_setup_undo_mount` (function, line 324) `int home_setup_undo_mount(HomeSetup *setup, int level)`
  - `home_setup_undo_dm` (function, line 346) `int home_setup_undo_dm(HomeSetup *setup, int level)`
  - `keyring_unlink` (function, line 376) `int keyring_unlink(key_serial_t k)`
  - `keyring_flush` (function, line 387) `static int keyring_flush(UserRecord *h)`
  - `home_setup_done` (function, line 407) `int home_setup_done(HomeSetup *setup)`
  - `home_setup` (function, line 481) `int home_setup(
                UserRecord *h,
                HomeSetupFlags flags,
            ...`
  - `home_sync_and_statfs` (function, line 534) `int home_sync_and_statfs(int root_fd, struct statfs *ret)`
  - `read_identity_file` (function, line 552) `static int read_identity_file(int root_fd, sd_json_variant **ret)`
  - `write_identity_file` (function, line 582) `static int write_identity_file(int root_fd, sd_json_variant *v, uid_t uid)`
  - `home_load_embedded_identity` (function, line 639) `int home_load_embedded_identity(
                UserRecord *h,
                int root_fd,
    ...`
  - `home_store_embedded_identity` (function, line 740) `int home_store_embedded_identity(UserRecord *h, int root_fd, UserRecord *old_home)`
  - `file_system_type_fd` (function, line 764) `static const char *file_system_type_fd(int fd)`
  - `home_extend_embedded_identity` (function, line 777) `int home_extend_embedded_identity(UserRecord *h, UserRecord *used, HomeSetup *setup)`
  - `chown_recursive_directory` (function, line 804) `static int chown_recursive_directory(int root_fd, uid_t uid)`
  - `home_maybe_shift_uid` (function, line 821) `int home_maybe_shift_uid(
                UserRecord *h,
                HomeSetupFlags flags,
  ...`
  - `home_refresh` (function, line 858) `int home_refresh(
                UserRecord *h,
                HomeSetupFlags flags,
          ...`
  - `home_activate` (function, line 909) `static int home_activate(UserRecord *h, UserRecord **ret_home)`
  - `home_deactivate` (function, line 975) `static int home_deactivate(UserRecord *h, bool force)`
  - `copy_skel` (function, line 1069) `static int copy_skel(UserRecord *h, int root_fd, const char *skel)`
  - `change_access_mode` (function, line 1096) `static int change_access_mode(int root_fd, mode_t m)`
  - `home_populate` (function, line 1106) `int home_populate(UserRecord *h, int dir_fd)`
  - `user_record_compile_effective_passwords` (function, line 1135) `static int user_record_compile_effective_passwords(
                UserRecord *h,
              ...`
  - `STRV_FOREACH` (function, line 1158) `STRV_FOREACH(i, h->hashed_password)`
  - `STRV_FOREACH` (function, line 1165) `STRV_FOREACH(j, h->password)`
  - `FOREACH_ARRAY` (function, line 1185) `FOREACH_ARRAY(i, h->recovery_key, h->n_recovery_key)`
  - `STRV_FOREACH` (function, line 1190) `STRV_FOREACH(j, h->password)`
  - `FOREACH_ARRAY` (function, line 1226) `FOREACH_ARRAY(i, h->pkcs11_encrypted_key, h->n_pkcs11_encrypted_key)`
  - `FOREACH_ARRAY` (function, line 1260) `FOREACH_ARRAY(i, h->fido2_hmac_salt, h->n_fido2_hmac_salt)`
  - `determine_default_storage` (function, line 1295) `static int determine_default_storage(UserStorage *ret)`
  - `home_create` (function, line 1358) `static int home_create(UserRecord *h, Hashmap *blobs, UserRecord **ret_home)`
  - `home_remove` (function, line 1459) `static int home_remove(UserRecord *h)`
  - `home_basic_validate_update` (function, line 1575) `static int home_basic_validate_update(UserRecord *h)`
  - `home_validate_update` (function, line 1590) `static int home_validate_update(UserRecord *h, HomeSetup *setup, HomeSetupFlags *flags)`
  - `home_update` (function, line 1641) `static int home_update(UserRecord *h, Hashmap *blobs, UserRecord **ret)`
  - `home_resize` (function, line 1725) `static int home_resize(UserRecord *h, UserRecord **ret)`
  - `home_passwd` (function, line 1763) `static int home_passwd(UserRecord *h, UserRecord **ret_home)`
  - `home_inspect` (function, line 1845) `static int home_inspect(UserRecord *h, UserRecord **ret_home)`
  - `user_session_freezer_new` (function, line 1885) `static int user_session_freezer_new(uid_t uid, UnitFreezer **ret)`
  - `home_lock` (function, line 1910) `static int home_lock(UserRecord *h)`
  - `home_unlock` (function, line 1955) `static int home_unlock(UserRecord *h)`
  - `run` (function, line 1991) `static int run(int argc, char *argv[])`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 2037) `JSON_VARIANT_OBJECT_FOREACH(blob_filename, blob_fd_variant, fdmap)`
  - `BAD_PASSWORD_DELAY_USEC` (macro, line 55)

## src/home/homework.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HomeSetup` (struct, line 12)
  - `HOME_SETUP_INIT` (macro, line 45)
  - `HOME_RUNTIME_WORK_DIR` (macro, line 91)

## src/home/pam_systemd_home.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 30) `static int parse_argv(
                pam_handle_t *pamh,
                int argc, const char *...`
  - `parse_env` (function, line 70) `static int parse_env(pam_handle_t *pamh, AcquireHomeFlags *flags)`
  - `acquire_user_record` (function, line 96) `static int acquire_user_record(
                pam_handle_t *pamh,
                const char *u...`
  - `release_user_record` (function, line 280) `static int release_user_record(pam_handle_t *pamh, const char *username)`
  - `cleanup_home_fd` (function, line 308) `static void cleanup_home_fd(pam_handle_t *pamh, void *data, int error_status)`
  - `handle_generic_user_record_error` (function, line 312) `static int handle_generic_user_record_error(
                pam_handle_t *pamh,
                ...`
  - `acquire_home` (function, line 532) `static int acquire_home(
                pam_handle_t *pamh,
                AcquireHomeFlags fla...`
  - `us` (function, line 744) `* manager for us (since it would see an inaccessible home directory). Hence set an environment
  ...`
  - `release_home_fd` (function, line 757) `static int release_home_fd(pam_handle_t *pamh, const char *username)`
  - `pam_sm_authenticate` (function, line 782) `_public_ PAM_EXTERN int pam_sm_authenticate(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_setcred` (function, line 811) `_public_ PAM_EXTERN int pam_sm_setcred(pam_handle_t *pamh, int sm_flags, int argc, const char **a...`
  - `fallback_shell_can_work` (function, line 815) `static int fallback_shell_can_work(pam_handle_t *pamh, AcquireHomeFlags *flags)`
  - `pam_sm_open_session` (function, line 843) `_public_ PAM_EXTERN int pam_sm_open_session(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_close_session` (function, line 902) `_public_ PAM_EXTERN int pam_sm_close_session(
                pam_handle_t *pamh,
               ...`
  - `pam_sm_acct_mgmt` (function, line 962) `_public_ PAM_EXTERN int pam_sm_acct_mgmt(
                pam_handle_t *pamh,
                int...`
  - `pam_sm_chauthtok` (function, line 1081) `_public_ PAM_EXTERN int pam_sm_chauthtok(
                pam_handle_t *pamh,
                int...`

## src/home/test-homed-regression-31896.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 8) `static int run(int argc, char **argv)`

## src/home/user-record-password-quality.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_check_password_quality` (function, line 17) `int user_record_check_password_quality(
                UserRecord *hr,
                UserRecor...`
  - `STRV_FOREACH` (function, line 34) `STRV_FOREACH(pp, secret->password)`
  - `STRV_FOREACH` (function, line 44) `STRV_FOREACH(old, secret->password)`
  - `user_record_check_password_quality` (function, line 82) `int user_record_check_password_quality(
                UserRecord *hr,
                UserRecor...`

## src/home/user-record-password-quality.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/user-record-sign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_signable_json` (function, line 9) `static int user_record_signable_json(UserRecord *ur, char **ret)`
  - `user_record_sign` (function, line 30) `int user_record_sign(UserRecord *ur, EVP_PKEY *private_key, UserRecord **ret)`
  - `user_record_verify` (function, line 80) `int user_record_verify(UserRecord *ur, EVP_PKEY *public_key)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 103) `JSON_VARIANT_ARRAY_FOREACH(e, array)`
  - `user_record_has_signature` (function, line 139) `int user_record_has_signature(UserRecord *ur)`

## src/home/user-record-sign.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/home/user-record-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_synthesize` (function, line 29) `int user_record_synthesize(
                UserRecord *h,
                const char *user_name,...`
  - `group_record_synthesize` (function, line 121) `int group_record_synthesize(GroupRecord *g, UserRecord *h)`
  - `user_record_reconcile` (function, line 179) `int user_record_reconcile(
                UserRecord *host,
                UserRecord *embedded...`
  - `user_record_add_binding` (function, line 281) `int user_record_add_binding(
                UserRecord *h,
                UserStorage storage,
...`
  - `user_record_test_home_directory` (function, line 430) `int user_record_test_home_directory(UserRecord *h)`
  - `user_record_test_home_directory_and_warn` (function, line 476) `int user_record_test_home_directory_and_warn(UserRecord *h)`
  - `user_record_test_image_path` (function, line 494) `int user_record_test_image_path(UserRecord *h)`
  - `user_record_test_image_path_and_warn` (function, line 566) `int user_record_test_image_path_and_warn(UserRecord *h)`
  - `user_record_test_password` (function, line 584) `int user_record_test_password(UserRecord *h, UserRecord *secret)`
  - `STRV_FOREACH` (function, line 594) `STRV_FOREACH(i, secret->password)`
  - `user_record_test_recovery_key` (function, line 605) `int user_record_test_recovery_key(UserRecord *h, UserRecord *secret)`
  - `STRV_FOREACH` (function, line 615) `STRV_FOREACH(i, secret->password)`
  - `user_record_set_disk_size` (function, line 646) `int user_record_set_disk_size(UserRecord *h, uint64_t disk_size)`
  - `user_record_update_last_changed` (function, line 755) `int user_record_update_last_changed(UserRecord *h, bool with_password)`
  - `user_record_make_hashed_password` (function, line 796) `int user_record_make_hashed_password(UserRecord *h, char **secret, bool extend)`
  - `STRV_FOREACH` (function, line 814) `STRV_FOREACH(i, secret)`
  - `user_record_set_password` (function, line 852) `int user_record_set_password(UserRecord *h, char **password, bool prepend)`
  - `user_record_set_token_pin` (function, line 914) `int user_record_set_token_pin(UserRecord *h, char **pin, bool prepend)`
  - `user_record_set_pkcs11_protected_authentication_path_permitted` (function, line 976) `int user_record_set_pkcs11_protected_authentication_path_permitted(UserRecord *h, int b)`
  - `user_record_set_fido2_user_presence_permitted` (function, line 1007) `int user_record_set_fido2_user_presence_permitted(UserRecord *h, int b)`
  - `user_record_set_fido2_user_verification_permitted` (function, line 1038) `int user_record_set_fido2_user_verification_permitted(UserRecord *h, int b)`
  - `per_machine_entry_empty` (function, line 1069) `static bool per_machine_entry_empty(sd_json_variant *v)`
  - `user_record_set_password_change_now` (function, line 1080) `int user_record_set_password_change_now(UserRecord *h, int b)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1102) `JSON_VARIANT_ARRAY_FOREACH(e, per_machine)`
  - `user_record_merge_secret` (function, line 1140) `int user_record_merge_secret(UserRecord *h, UserRecord *secret)`
  - `user_record_good_authentication` (function, line 1183) `int user_record_good_authentication(UserRecord *h)`
  - `user_record_bad_authentication` (function, line 1238) `int user_record_bad_authentication(UserRecord *h)`
  - `user_record_ratelimit` (function, line 1293) `int user_record_ratelimit(UserRecord *h)`
  - `usec_add` (function, line 1310) `usec_add(h->ratelimit_begin_usec, user_record_ratelimit_interval_usec(h)) <= usec)`
  - `user_record_is_supported` (function, line 1355) `int user_record_is_supported(UserRecord *hr, sd_bus_error *error)`
  - `user_record_shall_rebalance` (function, line 1382) `bool user_record_shall_rebalance(UserRecord *h)`
  - `user_record_set_rebalance_weight` (function, line 1397) `int user_record_set_rebalance_weight(UserRecord *h, uint64_t weight)`
  - `user_record_ensure_blob_manifest` (function, line 1508) `int user_record_ensure_blob_manifest(UserRecord *h, Hashmap *blobs, const char **ret_failed)`
  - `HASHMAP_FOREACH_KEY` (function, line 1544) `HASHMAP_FOREACH_KEY(value, filename, blobs)`

## src/home/user-record-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HOMEWORK_BLOB_FDMAP_FIELD` (macro, line 9)
