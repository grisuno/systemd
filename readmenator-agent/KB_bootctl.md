# Subsystem: bootctl

## src/bootctl/bootctl-cleanup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_remove_orphaned_file` (function, line 19) `static int list_remove_orphaned_file(
                RecurseDirEvent event,
                cons...`
  - `cleanup_orphaned_files` (function, line 49) `static int cleanup_orphaned_files(
                const BootConfig *config,
                cons...`
  - `verb_cleanup` (function, line 89) `int verb_cleanup(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/bootctl/bootctl-cleanup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-install.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InstallContext` (struct, line 57)
  - `InstallParameters` (struct, line 1988)
  - `install_context_done` (function, line 106) `static void install_context_done(InstallContext *c)`
  - `install_context_from_cmdline` (function, line 129) `static int install_context_from_cmdline(
                InstallContext *ret,
                Ins...`
  - `acquire_esp_fd` (function, line 215) `static int acquire_esp_fd(InstallContext *c)`
  - `acquire_dollar_boot_fd` (function, line 240) `static int acquire_dollar_boot_fd(InstallContext *c)`
  - `dollar_boot_path` (function, line 266) `static const char* dollar_boot_path(InstallContext *c)`
  - `should_touch_install_variables` (function, line 272) `static bool should_touch_install_variables(InstallContext *c)`
  - `load_etc_machine_id` (function, line 284) `static int load_etc_machine_id(InstallContext *c)`
  - `load_etc_machine_info` (function, line 299) `static int load_etc_machine_info(InstallContext *c)`
  - `load_kernel_install_layout` (function, line 357) `static int load_kernel_install_layout(InstallContext *c)`
  - `use_boot_loader_spec_type1` (function, line 384) `static bool use_boot_loader_spec_type1(InstallContext *c)`
  - `settle_make_entry_directory` (function, line 391) `static int settle_make_entry_directory(InstallContext *c)`
  - `compare_product` (function, line 457) `static int compare_product(const char *a, const char *b)`
  - `compare_version` (function, line 471) `static int compare_version(const char *a, const char *b)`
  - `version_check` (function, line 483) `static int version_check(int fd_from, const char *from, int fd_to, const char *to)`
  - `copy_file_with_version_check` (function, line 521) `static int copy_file_with_version_check(
                const char *source_path,
               ...`
  - `mkdir_one` (function, line 573) `static int mkdir_one(const char *root, int root_fd, const char *path)`
  - `create_subdirs` (function, line 615) `static int create_subdirs(const char *root, int root_fd, const char * const *subdirs)`
  - `STRV_FOREACH` (function, line 621) `STRV_FOREACH(i, subdirs)`
  - `update_efi_boot_binaries` (function, line 630) `static int update_efi_boot_binaries(
                InstallContext *c,
                const cha...`
  - `FOREACH_DIRENT` (function, line 661) `FOREACH_DIRENT(de, d, break)`
  - `copy_one_file` (function, line 695) `static int copy_one_file(
                InstallContext *c,
                const char *name,
  ...`
  - `install_binaries` (function, line 807) `static int install_binaries(
                InstallContext *c,
                const char *arch)`
  - `FOREACH_DIRENT` (function, line 847) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read \"%s\": %m", source_path))`
  - `install_loader_config` (function, line 871) `static int install_loader_config(InstallContext *c)`
  - `install_loader_specification` (function, line 926) `static int install_loader_specification(InstallContext *c)`
  - `install_entry_directory` (function, line 974) `static int install_entry_directory(InstallContext *c)`
  - `install_entry_token` (function, line 994) `static int install_entry_token(InstallContext *c)`
  - `efi_timestamp` (function, line 1031) `static int efi_timestamp(EFI_TIME *ret)`
  - `install_secure_boot_auto_enroll` (function, line 1054) `static int install_secure_boot_auto_enroll(InstallContext *c)`
  - `FOREACH_STRING` (function, line 1115) `FOREACH_STRING(db, "PK", "KEK", "db")`
  - `same_entry` (function, line 1209) `static bool same_entry(uint16_t id, sd_id128_t uuid, const char *path)`
  - `find_slot` (function, line 1229) `static int find_slot(sd_id128_t uuid, const char *path, uint16_t *id)`
  - `insert_into_order` (function, line 1257) `static int insert_into_order(InstallContext *c, uint16_t slot)`
  - `remove_from_order` (function, line 1304) `static int remove_from_order(uint16_t slot)`
  - `pick_efi_boot_option_description` (function, line 1324) `static int pick_efi_boot_option_description(int esp_fd, char **ret)`
  - `install_variables` (function, line 1376) `static int install_variables(
                InstallContext *c,
                const char *path)`
  - `are_we_installed` (function, line 1451) `static int are_we_installed(InstallContext *c)`
  - `load_secure_boot_auto_enroll` (function, line 1499) `static int load_secure_boot_auto_enroll(
                X509 **ret_certificate,
                ...`
  - `run_install` (function, line 1559) `static int run_install(InstallContext *c)`
  - `WITH_UMASK` (function, line 1598) `WITH_UMASK(0002)`
  - `verb_install` (function, line 1660) `int verb_install(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `remove_boot_efi` (function, line 1684) `static int remove_boot_efi(InstallContext *c)`
  - `FOREACH_DIRENT` (function, line 1714) `FOREACH_DIRENT(de, d, break)`
  - `unlink_inode` (function, line 1757) `static int unlink_inode(const char *root, int root_fd, const char *path, mode_t type)`
  - `remove_subdirs` (function, line 1785) `static int remove_subdirs(const char *root, int root_fd, const char *const *subdirs)`
  - `remove_entry_directory` (function, line 1797) `static int remove_entry_directory(InstallContext *c, const char *path, int fd)`
  - `remove_binaries` (function, line 1809) `static int remove_binaries(InstallContext *c)`
  - `remove_variables` (function, line 1833) `static int remove_variables(sd_id128_t uuid, const char *path, bool in_order)`
  - `remove_loader_variables` (function, line 1851) `static int remove_loader_variables(void)`
  - `FOREACH_STRING` (function, line 1856) `FOREACH_STRING(var,
                       EFI_LOADER_VARIABLE_STR("LoaderConfigConsoleMode"),
  ...`
  - `verb_remove` (function, line 1881) `int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_STRING` (function, line 1919) `FOREACH_STRING(db, "PK.auth", "KEK.auth", "db.auth")`
  - `verb_is_installed` (function, line 1955) `int verb_is_installed(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `install_parameters_done` (function, line 1992) `static void install_parameters_done(InstallParameters *p)`
  - `vl_method_install` (function, line 1998) `int vl_method_install(
                sd_varlink *link,
                sd_json_variant *paramet...`
  - `INSTALL_CONTEXT_NULL` (macro, line 82)

## src/bootctl/bootctl-install.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-random-seed.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `random_seed_verify_permissions` (function, line 21) `static int random_seed_verify_permissions(int fd, mode_t expected_type)`
  - `set_system_token` (function, line 56) `static int set_system_token(void)`
  - `WITH_UMASK` (function, line 97) `WITH_UMASK(0077)`
  - `install_random_seed` (function, line 113) `int install_random_seed(const char *esp)`
  - `sha256_process_bytes` (function, line 150) `sha256_process_bytes(&(const ssize_t)`
  - `verb_random_seed` (function, line 203) `int verb_random_seed(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/bootctl/bootctl-random-seed.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-reboot-to-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reboot_to_firmware` (function, line 14) `int verb_reboot_to_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_set_reboot_to_firmware` (function, line 51) `int vl_method_set_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_get_reboot_to_firmware` (function, line 72) `int vl_method_get_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`

## src/bootctl/bootctl-reboot-to-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-set-efivar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_timeout` (function, line 15) `static int parse_timeout(const char *arg1, char16_t **ret_timeout, size_t *ret_timeout_size)`
  - `parse_loader_entry_target_arg` (function, line 89) `static int parse_loader_entry_target_arg(const char *arg1, char16_t **ret_target, size_t *ret_tar...`
  - `verb_set_efivar` (function, line 131) `int verb_set_efivar(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/bootctl/bootctl-set-efivar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `status_entries` (function, line 26) `static int status_entries(
                const BootConfig *config,
                const char *...`
  - `print_efi_option` (function, line 105) `static int print_efi_option(uint16_t id, int *n_printed, bool in_order)`
  - `status_variables` (function, line 146) `static int status_variables(void)`
  - `enumerate_binaries` (function, line 186) `static int enumerate_binaries(
                const char *esp_path,
                const char *...`
  - `FOREACH_DIRENT` (function, line 207) `FOREACH_DIRENT(de, d, break)`
  - `status_binaries` (function, line 255) `static int status_binaries(const char *esp_path, sd_id128_t partition)`
  - `efi_get_variable_string_and_warn` (function, line 301) `static int efi_get_variable_string_and_warn(const char *variable, char **ret)`
  - `efi_get_variable_path_and_warn` (function, line 311) `static int efi_get_variable_path_and_warn(const char *variable, char **ret)`
  - `print_yes_no_line` (function, line 321) `static void print_yes_no_line(bool first, bool good, const char *name)`
  - `verb_status` (function, line 328) `int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list` (function, line 623) `int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_list_boot_entries` (function, line 660) `int vl_method_list_boot_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`

## src/bootctl/bootctl-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-uki.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kernel_identify` (function, line 8) `int verb_kernel_identify(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kernel_inspect` (function, line 20) `int verb_kernel_inspect(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/bootctl/bootctl-uki.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-unlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ref_file` (function, line 17) `static int ref_file(Hashmap **known_files, const char *fn, int increment)`
  - `boot_config_count_known_files` (function, line 55) `int boot_config_count_known_files(
                const BootConfig *config,
                cons...`
  - `STRV_FOREACH` (function, line 82) `STRV_FOREACH(s, e->initrd)`
  - `STRV_FOREACH` (function, line 90) `STRV_FOREACH(s, e->device_tree_overlay)`
  - `deref_unlink_file` (function, line 101) `static void deref_unlink_file(Hashmap **known_files, const char *fn, const char *root)`
  - `boot_config_find_in` (function, line 141) `static int boot_config_find_in(const BootConfig *config, const char *root, const char *id)`
  - `unlink_entry` (function, line 155) `static int unlink_entry(const BootConfig *config, const char *root, const char *id)`
  - `verb_unlink` (function, line 201) `int verb_unlink(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/bootctl/bootctl-unlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `touch_variables` (function, line 19) `bool touch_variables(void)`
  - `verify_touch_variables_allowed` (function, line 42) `int verify_touch_variables_allowed(const char *command)`
  - `sync_everything` (function, line 85) `int sync_everything(void)`
  - `get_efi_arch` (function, line 103) `const char* get_efi_arch(void)`
  - `get_file_version` (function, line 137) `int get_file_version(int fd, char **ret)`
  - `settle_entry_token` (function, line 192) `int settle_entry_token(void)`

## src/bootctl/bootctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/bootctl/bootctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_esp` (function, line 101) `int acquire_esp(
                int unprivileged_mode,
                bool graceful,
          ...`
  - `acquire_xbootldr` (function, line 138) `int acquire_xbootldr(
                int unprivileged_mode,
                sd_id128_t *ret_uuid...`
  - `print_loader_or_stub_path` (function, line 166) `static int print_loader_or_stub_path(void)`
  - `arg_graceful` (function, line 231) `GracefulMode arg_graceful(void)`
  - `help` (function, line 246) `static int help(void)`
  - `verb_help` (function, line 357) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 361) `static int parse_argv(int argc, char *argv[])`
  - `bootctl_main` (function, line 675) `static int bootctl_main(int argc, char *argv[])`
  - `vl_server` (function, line 702) `static int vl_server(void)`
  - `run` (function, line 735) `static int run(int argc, char *argv[])`

## src/bootctl/bootctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_dollar_boot_path` (function, line 53) `static inline const char* arg_dollar_boot_path(void)`
  - `EFI_BOOT_OPTION_DESCRIPTION_MAX` (macro, line 68)

## src/bootctl/bootspec-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `boot_config_load_and_select` (function, line 10) `int boot_config_load_and_select(
                BootConfig *config,
                const char *...`

## src/bootctl/bootspec-util.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
