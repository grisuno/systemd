# Subsystem: bootctl

## src/bootctl/bootctl-cleanup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_remove_orphaned_file` (function, line 20) `static int list_remove_orphaned_file(
                RecurseDirEvent event,
                cons...`
  - `cleanup_orphaned_files` (function, line 50) `static int cleanup_orphaned_files(
                const BootConfig *config,
                cons...`
  - `verb_cleanup` (function, line 90) `int verb_cleanup(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/recurse-dir.h`, `src/bootctl/bootctl-cleanup.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/shared/bootspec.h`

## src/bootctl/bootctl-cleanup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cleanup` (function, line 6) `int verb_cleanup(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-install.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InstallContext` (struct, line 57)
  - `InstallParameters` (struct, line 1988)
  - `InstallOperation` (enum, line 48)
  - `operation` (type_alias, line 56) `typedef struct InstallContext { InstallOperation operation;`
  - `context` (type_alias, line 1987) `typedef struct InstallParameters { InstallContext context;`
  - `install_context_done` (function, line 107) `static void install_context_done(InstallContext *c)`
  - `install_context_from_cmdline` (function, line 130) `static int install_context_from_cmdline(
                InstallContext *ret,
                Ins...`
  - `acquire_esp_fd` (function, line 216) `static int acquire_esp_fd(InstallContext *c)`
  - `acquire_dollar_boot_fd` (function, line 241) `static int acquire_dollar_boot_fd(InstallContext *c)`
  - `dollar_boot_path` (function, line 267) `static const char* dollar_boot_path(InstallContext *c)`
  - `should_touch_install_variables` (function, line 273) `static bool should_touch_install_variables(InstallContext *c)`
  - `load_etc_machine_id` (function, line 285) `static int load_etc_machine_id(InstallContext *c)`
  - `load_etc_machine_info` (function, line 300) `static int load_etc_machine_info(InstallContext *c)`
  - `load_kernel_install_layout` (function, line 358) `static int load_kernel_install_layout(InstallContext *c)`
  - `use_boot_loader_spec_type1` (function, line 385) `static bool use_boot_loader_spec_type1(InstallContext *c)`
  - `settle_make_entry_directory` (function, line 392) `static int settle_make_entry_directory(InstallContext *c)`
  - `compare_product` (function, line 458) `static int compare_product(const char *a, const char *b)`
  - `compare_version` (function, line 472) `static int compare_version(const char *a, const char *b)`
  - `version_check` (function, line 484) `static int version_check(int fd_from, const char *from, int fd_to, const char *to)`
  - `copy_file_with_version_check` (function, line 522) `static int copy_file_with_version_check(
                const char *source_path,
               ...`
  - `mkdir_one` (function, line 574) `static int mkdir_one(const char *root, int root_fd, const char *path)`
  - `create_subdirs` (function, line 616) `static int create_subdirs(const char *root, int root_fd, const char * const *subdirs)`
  - `STRV_FOREACH` (function, line 622) `STRV_FOREACH(i, subdirs)`
  - `update_efi_boot_binaries` (function, line 631) `static int update_efi_boot_binaries(
                InstallContext *c,
                const cha...`
  - `FOREACH_DIRENT` (function, line 662) `FOREACH_DIRENT(de, d, break)`
  - `copy_one_file` (function, line 696) `static int copy_one_file(
                InstallContext *c,
                const char *name,
  ...`
  - `install_binaries` (function, line 808) `static int install_binaries(
                InstallContext *c,
                const char *arch)`
  - `FOREACH_DIRENT` (function, line 848) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read \"%s\": %m", source_path))`
  - `install_loader_config` (function, line 872) `static int install_loader_config(InstallContext *c)`
  - `install_loader_specification` (function, line 927) `static int install_loader_specification(InstallContext *c)`
  - `install_entry_directory` (function, line 975) `static int install_entry_directory(InstallContext *c)`
  - `install_entry_token` (function, line 995) `static int install_entry_token(InstallContext *c)`
  - `efi_timestamp` (function, line 1031) `static int efi_timestamp(EFI_TIME *ret)`
  - `install_secure_boot_auto_enroll` (function, line 1055) `static int install_secure_boot_auto_enroll(InstallContext *c)`
  - `FOREACH_STRING` (function, line 1116) `FOREACH_STRING(db, "PK", "KEK", "db")`
  - `same_entry` (function, line 1210) `static bool same_entry(uint16_t id, sd_id128_t uuid, const char *path)`
  - `find_slot` (function, line 1230) `static int find_slot(sd_id128_t uuid, const char *path, uint16_t *id)`
  - `insert_into_order` (function, line 1258) `static int insert_into_order(InstallContext *c, uint16_t slot)`
  - `remove_from_order` (function, line 1305) `static int remove_from_order(uint16_t slot)`
  - `pick_efi_boot_option_description` (function, line 1325) `static int pick_efi_boot_option_description(int esp_fd, char **ret)`
  - `install_variables` (function, line 1377) `static int install_variables(
                InstallContext *c,
                const char *path)`
  - `are_we_installed` (function, line 1452) `static int are_we_installed(InstallContext *c)`
  - `load_secure_boot_auto_enroll` (function, line 1499) `static int load_secure_boot_auto_enroll(
                X509 **ret_certificate,
                ...`
  - `run_install` (function, line 1560) `static int run_install(InstallContext *c)`
  - `WITH_UMASK` (function, line 1599) `WITH_UMASK(0002)`
  - `verb_install` (function, line 1661) `int verb_install(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `remove_boot_efi` (function, line 1685) `static int remove_boot_efi(InstallContext *c)`
  - `FOREACH_DIRENT` (function, line 1715) `FOREACH_DIRENT(de, d, break)`
  - `unlink_inode` (function, line 1758) `static int unlink_inode(const char *root, int root_fd, const char *path, mode_t type)`
  - `remove_subdirs` (function, line 1786) `static int remove_subdirs(const char *root, int root_fd, const char *const *subdirs)`
  - `remove_entry_directory` (function, line 1798) `static int remove_entry_directory(InstallContext *c, const char *path, int fd)`
  - `remove_binaries` (function, line 1810) `static int remove_binaries(InstallContext *c)`
  - `remove_variables` (function, line 1834) `static int remove_variables(sd_id128_t uuid, const char *path, bool in_order)`
  - `remove_loader_variables` (function, line 1852) `static int remove_loader_variables(void)`
  - `FOREACH_STRING` (function, line 1857) `FOREACH_STRING(var,
                       EFI_LOADER_VARIABLE_STR("LoaderConfigConsoleMode"),
  ...`
  - `verb_remove` (function, line 1882) `int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_STRING` (function, line 1920) `FOREACH_STRING(db, "PK.auth", "KEK.auth", "db.auth")`
  - `verb_is_installed` (function, line 1956) `int verb_is_installed(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `install_parameters_done` (function, line 1993) `static void install_parameters_done(InstallParameters *p)`
  - `vl_method_install` (function, line 1999) `int vl_method_install(
                sd_varlink *link,
                sd_json_variant *paramet...`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 1985) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_install_operation, InstallOperation, install_operation_from_string);`
  - `INSTALL_CONTEXT_NULL` (macro, line 83) `#define INSTALL_CONTEXT_NULL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/basic/utf8.h`, `src/bootctl/bootctl-install.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/fundamental/efi-fundamental.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/copy.h`, `src/shared/efi-api.h`, `src/shared/find-esp.h`, `src/shared/install-file.h`, `src/shared/kernel-config.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/pe-binary.h`, `src/shared/rm-rf.h`, `src/systemd/sd-device.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-install.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_install` (function, line 6) `int verb_install(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_remove` (function, line 7) `int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_is_installed` (function, line 8) `int verb_is_installed(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_install` (function, line 10) `int vl_method_install(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-random-seed.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `random_seed_verify_permissions` (function, line 22) `static int random_seed_verify_permissions(int fd, mode_t expected_type)`
  - `set_system_token` (function, line 57) `static int set_system_token(void)`
  - `WITH_UMASK` (function, line 97) `WITH_UMASK(0077)`
  - `install_random_seed` (function, line 114) `int install_random_seed(const char *esp)`
  - `sha256_process_bytes` (function, line 151) `sha256_process_bytes(&(const ssize_t)`
  - `verb_random_seed` (function, line 204) `int verb_random_seed(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/shared/find-esp.h`

## src/bootctl/bootctl-random-seed.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `install_random_seed` (function, line 6) `int install_random_seed(const char *esp);`
  - `verb_random_seed` (function, line 8) `int verb_random_seed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-reboot-to-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reboot_to_firmware` (function, line 15) `int verb_reboot_to_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_set_reboot_to_firmware` (function, line 52) `int vl_method_set_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_get_reboot_to_firmware` (function, line 73) `int vl_method_get_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/bootctl/bootctl-reboot-to-firmware.h`, `src/bootctl/bootctl-util.h`, `src/include/musl/stdio.h`, `src/shared/efi-api.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-reboot-to-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_reboot_to_firmware` (function, line 6) `int verb_reboot_to_firmware(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_set_reboot_to_firmware` (function, line 8) `int vl_method_set_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_reboot_to_firmware` (function, line 9) `int vl_method_get_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-set-efivar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_timeout` (function, line 16) `static int parse_timeout(const char *arg1, char16_t **ret_timeout, size_t *ret_timeout_size)`
  - `parse_loader_entry_target_arg` (function, line 90) `static int parse_loader_entry_target_arg(const char *arg1, char16_t **ret_target, size_t *ret_tar...`
  - `verb_set_efivar` (function, line 132) `int verb_set_efivar(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/bootctl/bootctl-set-efivar.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/shared/efi-loader.h`

## src/bootctl/bootctl-set-efivar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_set_efivar` (function, line 6) `int verb_set_efivar(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `status_entries` (function, line 27) `static int status_entries(
                const BootConfig *config,
                const char *...`
  - `print_efi_option` (function, line 106) `static int print_efi_option(uint16_t id, int *n_printed, bool in_order)`
  - `status_variables` (function, line 147) `static int status_variables(void)`
  - `enumerate_binaries` (function, line 187) `static int enumerate_binaries(
                const char *esp_path,
                const char *...`
  - `FOREACH_DIRENT` (function, line 208) `FOREACH_DIRENT(de, d, break)`
  - `status_binaries` (function, line 256) `static int status_binaries(const char *esp_path, sd_id128_t partition)`
  - `efi_get_variable_string_and_warn` (function, line 302) `static int efi_get_variable_string_and_warn(const char *variable, char **ret)`
  - `efi_get_variable_path_and_warn` (function, line 312) `static int efi_get_variable_path_and_warn(const char *variable, char **ret)`
  - `print_yes_no_line` (function, line 322) `static void print_yes_no_line(bool first, bool good, const char *name)`
  - `verb_status` (function, line 329) `int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list` (function, line 624) `int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_list_boot_entries` (function, line 661) `int vl_method_list_boot_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/bootctl/bootctl-status.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bootspec.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_status` (function, line 6) `int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list` (function, line 7) `int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_list_boot_entries` (function, line 9) `int vl_method_list_boot_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-uki.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kernel_identify` (function, line 9) `int verb_kernel_identify(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kernel_inspect` (function, line 21) `int verb_kernel_inspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/bootctl/bootctl-uki.h`, `src/include/musl/stdio.h`, `src/shared/kernel-image.h`

## src/bootctl/bootctl-uki.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_kernel_identify` (function, line 6) `int verb_kernel_identify(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_kernel_inspect` (function, line 7) `int verb_kernel_inspect(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-uki.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-unlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ref_file` (function, line 18) `static int ref_file(Hashmap **known_files, const char *fn, int increment)`
  - `boot_config_count_known_files` (function, line 56) `int boot_config_count_known_files(
                const BootConfig *config,
                cons...`
  - `STRV_FOREACH` (function, line 82) `STRV_FOREACH(s, e->initrd)`
  - `STRV_FOREACH` (function, line 90) `STRV_FOREACH(s, e->device_tree_overlay)`
  - `deref_unlink_file` (function, line 102) `static void deref_unlink_file(Hashmap **known_files, const char *fn, const char *root)`
  - `boot_config_find_in` (function, line 142) `static int boot_config_find_in(const BootConfig *config, const char *root, const char *id)`
  - `unlink_entry` (function, line 156) `static int unlink_entry(const BootConfig *config, const char *root, const char *id)`
  - `verb_unlink` (function, line 202) `int verb_unlink(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/include/override/fcntl.h`, `src/shared/bootspec.h`

## src/bootctl/bootctl-unlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unlink` (function, line 6) `int verb_unlink(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `boot_config_count_known_files` (function, line 8) `int boot_config_count_known_files(const BootConfig *config, const char* root, Hashmap **ret_known_files);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `touch_variables` (function, line 20) `bool touch_variables(void)`
  - `verify_touch_variables_allowed` (function, line 43) `int verify_touch_variables_allowed(const char *command)`
  - `sync_everything` (function, line 86) `int sync_everything(void)`
  - `get_efi_arch` (function, line 104) `const char* get_efi_arch(void)`
  - `get_file_version` (function, line 137) `int get_file_version(int fd, char **ret)`
  - `settle_entry_token` (function, line 193) `int settle_entry_token(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/sync-util.h`, `src/basic/virt.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/shared/boot-entry.h`

## src/bootctl/bootctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `touch_variables` (function, line 6) `bool touch_variables(void);`
  - `verify_touch_variables_allowed` (function, line 7) `int verify_touch_variables_allowed(const char *command);`
  - `sync_everything` (function, line 9) `int sync_everything(void);`
  - `get_efi_arch` (function, line 11) `const char* get_efi_arch(void);`
  - `get_file_version` (function, line 13) `int get_file_version(int fd, char **ret);`
  - `settle_entry_token` (function, line 15) `int settle_entry_token(void);`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-util.c`

## src/bootctl/bootctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_esp` (function, line 102) `int acquire_esp(
                int unprivileged_mode,
                bool graceful,
          ...`
  - `acquire_xbootldr` (function, line 139) `int acquire_xbootldr(
                int unprivileged_mode,
                sd_id128_t *ret_uuid...`
  - `print_loader_or_stub_path` (function, line 167) `static int print_loader_or_stub_path(void)`
  - `arg_graceful` (function, line 232) `GracefulMode arg_graceful(void)`
  - `help` (function, line 247) `static int help(void)`
  - `verb_help` (function, line 358) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 362) `static int parse_argv(int argc, char *argv[])`
  - `bootctl_main` (function, line 676) `static int bootctl_main(int argc, char *argv[])`
  - `vl_server` (function, line 703) `static int vl_server(void)`
  - `run` (function, line 736) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/devnum-util.h`, `src/basic/efivars.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/bootctl/bootctl-cleanup.h`, `src/bootctl/bootctl-install.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-reboot-to-firmware.h`, `src/bootctl/bootctl-set-efivar.h`, `src/bootctl/bootctl-status.h`, `src/bootctl/bootctl-uki.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/dissect-image.h`, `src/shared/efi-loader.h`, `src/shared/find-esp.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/openssl-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/varlink-io.systemd.BootControl.h`, `src/shared/verbs.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstallSource` (enum, line 6)
  - `GracefulMode` (enum, line 14)
  - `arg_dollar_boot_path` (function, line 54) `static inline const char* arg_dollar_boot_path(void)`
  - `acquire_esp` (function, line 61) `int acquire_esp(int unprivileged_mode, bool graceful, uint32_t *ret_part, uint64_t *ret_pstart, uint64_t *ret_psize, sd_id128_t *ret_uuid, dev_t *ret_devid);`
  - `acquire_xbootldr` (function, line 62) `int acquire_xbootldr(int unprivileged_mode, sd_id128_t *ret_uuid, dev_t *ret_devid);`
  - `arg_esp_path` (variable, line 20) `extern char *arg_esp_path;`
  - `arg_xbootldr_path` (variable, line 21) `extern char *arg_xbootldr_path;`
  - `arg_print_esp_path` (variable, line 22) `extern bool arg_print_esp_path;`
  - `arg_print_dollar_boot_path` (variable, line 23) `extern bool arg_print_dollar_boot_path;`
  - `arg_print_loader_path` (variable, line 24) `extern bool arg_print_loader_path;`
  - `arg_print_stub_path` (variable, line 25) `extern bool arg_print_stub_path;`
  - `arg_print_root_device` (variable, line 26) `extern unsigned arg_print_root_device;`
  - `arg_touch_variables` (variable, line 27) `extern int arg_touch_variables;`
  - `arg_install_random_seed` (variable, line 28) `extern bool arg_install_random_seed;`
  - `arg_pager_flags` (variable, line 29) `extern PagerFlags arg_pager_flags;`
  - `arg_quiet` (variable, line 30) `extern bool arg_quiet;`
  - `arg_make_entry_directory` (variable, line 31) `extern int arg_make_entry_directory;`
  - `arg_machine_id` (variable, line 32) `extern sd_id128_t arg_machine_id;`
  - `arg_install_layout` (variable, line 33) `extern char *arg_install_layout;`
  - `arg_entry_token_type` (variable, line 34) `extern BootEntryTokenType arg_entry_token_type;`
  - `arg_entry_token` (variable, line 35) `extern char *arg_entry_token;`
  - `arg_json_format_flags` (variable, line 36) `extern sd_json_format_flags_t arg_json_format_flags;`
  - `arg_arch_all` (variable, line 37) `extern bool arg_arch_all;`
  - `arg_root` (variable, line 38) `extern char *arg_root;`
  - `arg_image` (variable, line 39) `extern char *arg_image;`
  - `arg_install_source` (variable, line 40) `extern InstallSource arg_install_source;`
  - `arg_efi_boot_option_description` (variable, line 41) `extern char *arg_efi_boot_option_description;`
  - `arg_efi_boot_option_description_with_device` (variable, line 42) `extern bool arg_efi_boot_option_description_with_device;`
  - `arg_dry_run` (variable, line 43) `extern bool arg_dry_run;`
  - `arg_image_policy` (variable, line 44) `extern ImagePolicy *arg_image_policy;`
  - `arg_varlink` (variable, line 45) `extern bool arg_varlink;`
  - `arg_secure_boot_auto_enroll` (variable, line 46) `extern bool arg_secure_boot_auto_enroll;`
  - `arg_certificate` (variable, line 47) `extern char *arg_certificate;`
  - `arg_certificate_source_type` (variable, line 48) `extern CertificateSourceType arg_certificate_source_type;`
  - `arg_certificate_source` (variable, line 49) `extern char *arg_certificate_source;`
  - `arg_private_key` (variable, line 50) `extern char *arg_private_key;`
  - `arg_private_key_source_type` (variable, line 51) `extern KeySourceType arg_private_key_source_type;`
  - `arg_private_key_source` (variable, line 52) `extern char *arg_private_key_source;`
  - `EFI_BOOT_OPTION_DESCRIPTION_MAX` (macro, line 68) `#define EFI_BOOT_OPTION_DESCRIPTION_MAX`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootctl.c`, `src/bootctl/bootspec-util.c`

## src/bootctl/bootspec-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `boot_config_load_and_select` (function, line 11) `int boot_config_load_and_select(
                BootConfig *config,
                const char *...`
- Depends on: `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/shared/efi-loader.h`

## src/bootctl/bootspec-util.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `boot_config_load_and_select` (function, line 6) `int boot_config_load_and_select(BootConfig *config, const char *esp_path, dev_t esp_devid, const char *xbootldr_path, dev_t xbootldr_devid);`
- Depends on: `src/shared/bootspec.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootspec-util.c`
