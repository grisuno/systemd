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
  - `assert` (function, line 30) `assert(path);`
  - `log_info` (function, line 44) `else log_info("Removed %s", path);`
  - `RET_GATHER` (function, line 121) `RET_GATHER(r, cleanup_orphaned_files(&config, arg_esp_path));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/recurse-dir.h`, `src/bootctl/bootctl-cleanup.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/shared/bootspec.h`

## src/bootctl/bootctl-cleanup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cleanup` (function, line 5) `int verb_cleanup(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 104) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(install_operation, InstallOperation);`
  - `assert` (function, line 108) `assert(c);`
  - `EVP_PKEY_free` (function, line 120) `EVP_PKEY_free(c->secure_boot_private_key);`
  - `X509_free` (function, line 124) `X509_free(c->secure_boot_certificate);`
  - `empty_or_root` (function, line 281) `return empty_or_root(c->root);`
  - `log_debug` (function, line 295) `log_debug("Loaded machine ID %s from '%s/etc/machine-id'.", strempty(c->root), SD_ID128_TO_STRING(c->machine_id));`
  - `chase_and_openat` (function, line 315) `chase_and_openat( c->root_fd, "/etc/machine-info", CHASE_AT_RESOLVE_IN_ROOT|CHASE_MUST_BE_REGULAR, O_RDONLY|O_CLOEXEC, /* ret_path= */ NULL);`
  - `free_and_replace` (function, line 352) `free_and_replace(c->install_layout, layout);`
  - `strncmp` (function, line 468) `return strncmp(a, b, x);`
  - `strverscmp_improved` (function, line 480) `return strverscmp_improved(a, b);`
  - `CLEANUP_TMPFILE_AT` (function, line 550) `CLEANUP_TMPFILE_AT(dest_parent_fd, t);`
  - `log_info` (function, line 569) `log_info("Copied \"%s\" to \"%s\".", source_path, dest_path);`
  - `log_warning_errno` (function, line 677) `log_warning_errno(r, "Failed to detect if \"%s/%s\" is for native architecture, ignoring: %m", j, de->d_name);`
  - `RET_GATHER` (function, line 690) `RET_GATHER(ret, r);`
  - `ascii_strupper` (function, line 777) `ascii_strupper(boot_dot_efi);`
  - `fprintf` (function, line 908) `fprintf(f, "#timeout 3\n" "#console-mode keep\n");`
  - `memcpy` (function, line 1102) `memcpy(siglist->Signatures[0].SignatureData, dercert, dercertsz);`
  - `log_error_errno` (function, line 1206) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Built without OpenSSL support, cannot set up auto-enrollment.");`
  - `memmove` (function, line 1284) `memmove(order + 1, order, i * sizeof(uint16_t));`
  - `efi_set_boot_order` (function, line 1286) `return efi_set_boot_order(order, n);`
  - `log_debug_errno` (function, line 1344) `log_debug_errno(r, "Failed to find backing device of ESP: %m");`
  - `log_full_errno` (function, line 1409) `log_full_errno(level, r, r == -ENOENT ? "Failed to access EFI variables%s. Is the \"efivarfs\" filesystem mounted?" : "Failed to determine current boot order%s: %m", skip);`
  - `S_ISDIR` (function, line 1774) `S_ISDIR(type) ? AT_REMOVEDIR : 0, /* ret_path= */ NULL);`
  - `STRV_FOREACH_BACKWARDS` (function, line 1791) `STRV_FOREACH_BACKWARDS(i, (char**) subdirs) RET_GATHER(r, unlink_inode(root, root_fd, *i, S_IFDIR));`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 1984) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_install_operation, InstallOperation, install_operation_from_string);`
  - `sd_varlink_reply` (function, line 2092) `return sd_varlink_reply(link, NULL);`
  - `INSTALL_CONTEXT_NULL` (macro, line 82) `#define INSTALL_CONTEXT_NULL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/basic/utf8.h`, `src/bootctl/bootctl-install.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/fundamental/efi-fundamental.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/copy.h`, `src/shared/efi-api.h`, `src/shared/find-esp.h`, `src/shared/install-file.h`, `src/shared/kernel-config.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/pe-binary.h`, `src/shared/rm-rf.h`, `src/systemd/sd-device.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-install.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_install` (function, line 5) `int verb_install(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_remove` (function, line 7) `int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_is_installed` (function, line 8) `int verb_is_installed(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_install` (function, line 9) `int vl_method_install(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl.c`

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
  - `assert` (function, line 26) `assert(fd >= 0);`
  - `log_error` (function, line 48) `else log_error("%s%s Mount point '%s' which backs the random seed file is world accessible, which is a security hole! %s%s", optional_glyph(GLYPH_WARNING_SIGN), optional_glyph(GLYPH_SPACE), full_path,`
  - `log_notice` (function, line 70) `log_notice("Not writing system token, because $SYSTEMD_WRITE_SYSTEM_TOKEN is set to false.");`
  - `log_debug` (function, line 83) `log_debug("System token already written, not updating.");`
  - `log_notice_errno` (function, line 105) `else log_notice_errno(r, "Unable to write 'LoaderSystemToken' EFI variable, ignoring: %m");`
  - `log_info` (function, line 108) `log_info("Successfully initialized system token in EFI variable with %zu bytes.", sizeof(buffer));`
  - `assert_cc` (function, line 123) `assert_cc(RANDOM_EFI_SEED_SIZE == SHA256_DIGEST_SIZE);`
  - `sha256_init_ctx` (function, line 142) `sha256_init_ctx(&hash_state);`
  - `sha256_process_bytes_and_size` (function, line 144) `sha256_process_bytes_and_size(buffer, sizeof(buffer), &hash_state);`
  - `sha256_finish_ctx` (function, line 169) `sha256_finish_ctx(&hash_state, buffer);`
  - `CLEANUP_TMPFILE_AT` (function, line 178) `CLEANUP_TMPFILE_AT(loader_dir_fd, tmp);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/shared/find-esp.h`

## src/bootctl/bootctl-random-seed.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `install_random_seed` (function, line 5) `int install_random_seed(const char *esp);`
  - `verb_random_seed` (function, line 7) `int verb_random_seed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-reboot-to-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reboot_to_firmware` (function, line 14) `int verb_reboot_to_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_set_reboot_to_firmware` (function, line 51) `int vl_method_set_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_get_reboot_to_firmware` (function, line 72) `int vl_method_get_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `puts` (function, line 25) `puts("active");`
  - `log_error_errno` (function, line 36) `log_error_errno(r, "Failed to query reboot-to-firmware state: %m");`
  - `sd_varlink_reply` (function, line 69) `return sd_varlink_reply(link, NULL);`
  - `sd_varlink_replybo` (function, line 85) `return sd_varlink_replybo(link, SD_JSON_BUILD_PAIR_BOOLEAN("state", r));`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/bootctl/bootctl-reboot-to-firmware.h`, `src/bootctl/bootctl-util.h`, `src/include/musl/stdio.h`, `src/shared/efi-api.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-reboot-to-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_reboot_to_firmware` (function, line 5) `int verb_reboot_to_firmware(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_set_reboot_to_firmware` (function, line 7) `int vl_method_set_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_reboot_to_firmware` (function, line 9) `int vl_method_get_reboot_to_firmware(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-set-efivar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_timeout` (function, line 15) `static int parse_timeout(const char *arg1, char16_t **ret_timeout, size_t *ret_timeout_size)`
  - `parse_loader_entry_target_arg` (function, line 89) `static int parse_loader_entry_target_arg(const char *arg1, char16_t **ret_target, size_t *ret_tar...`
  - `verb_set_efivar` (function, line 131) `int verb_set_efivar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 21) `assert(arg1);`
  - `assert_cc` (function, line 25) `assert_cc(STRLEN("menu-force") < ELEMENTSOF(buf));`
  - `log_debug` (function, line 38) `log_debug("Using maximum timeout instead of '%s'.", arg1);`
  - `log_warning` (function, line 59) `log_warning("Using zero timeout instead of '%s'.", arg1);`
  - `xsprintf` (function, line 78) `xsprintf(buf, USEC_FMT, MIN(timeout, UINT32_MAX));`
  - `log_error_errno` (function, line 119) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unsupported special entry identifier: %s", arg1);`
  - `int` (function, line 140) `int (* arg_parser)(const char *, char16_t **, size_t *);`
  - `assert_not_reached` (function, line 161) `assert_not_reached();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/bootctl/bootctl-set-efivar.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/shared/efi-loader.h`

## src/bootctl/bootctl-set-efivar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_set_efivar` (function, line 5) `int verb_set_efivar(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl.c`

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
  - `assert` (function, line 35) `assert(config);`
  - `printf` (function, line 38) `printf("%sBoot Loader Entry Locations:%s\n", ansi_underline(), ansi_normal());`
  - `fputs` (function, line 50) `fputs(" (", stdout);`
  - `putchar` (function, line 60) `putchar('\n');`
  - `boot_config_default_entry` (function, line 93) `boot_config_default_entry(config), /* show_as_default= */ false, /* show_as_selected= */ false, /* show_reported= */ false);`
  - `log_debug_errno` (function, line 117) `log_debug_errno(r, "Boot option 0x%04X referenced but missing, ignoring: %m", id);`
  - `log_debug` (function, line 125) `log_debug("Ignoring boot entry 0x%04X without partition information.", id);`
  - `efi_tilt_backslashes` (function, line 128) `efi_tilt_backslashes(path);`
  - `LOG_SET_PREFIX` (function, line 218) `LOG_SET_PREFIX(filename);`
  - `ansi_grey` (function, line 245) `ansi_grey(), esp_path, ansi_normal(), path, de->d_name, ansi_highlight(), v, ansi_normal());`
  - `puts` (function, line 349) `puts(arg_esp_path);`
  - `pager_open` (function, line 374) `pager_open(arg_pager_flags);`
  - `RET_GATHER` (function, line 612) `RET_GATHER(r, k);`
  - `log_info` (function, line 653) `log_info("No boot loader entries found.");`
  - `show_boot_entries` (function, line 658) `return show_boot_entries(&config, arg_json_format_flags);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/bootctl/bootctl-status.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bootspec.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_status` (function, line 5) `int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list` (function, line 7) `int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `vl_method_list_boot_entries` (function, line 8) `int vl_method_list_boot_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl.c`

## src/bootctl/bootctl-uki.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kernel_identify` (function, line 8) `int verb_kernel_identify(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kernel_inspect` (function, line 20) `int verb_kernel_inspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `puts` (function, line 16) `puts(kernel_image_type_to_string(t));`
  - `printf` (function, line 29) `printf("Kernel Type: %s\n", kernel_image_type_to_string(t));`
- Depends on: `src/basic/alloc-util.h`, `src/bootctl/bootctl-uki.h`, `src/include/musl/stdio.h`, `src/shared/kernel-image.h`

## src/bootctl/bootctl-uki.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_kernel_identify` (function, line 5) `int verb_kernel_identify(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_kernel_inspect` (function, line 7) `int verb_kernel_inspect(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-uki.c`, `src/bootctl/bootctl.c`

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
  - `assert` (function, line 21) `assert(known_files);`
  - `free` (function, line 36) `free(k);`
  - `TAKE_PTR` (function, line 46) `TAKE_PTR(t);`
  - `log_info` (function, line 123) `else log_info("Would remove \"%s\"", path);`
  - `RET_GATHER` (function, line 238) `RET_GATHER(r, unlink_entry(&config, arg_esp_path, argv[1]));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/include/override/fcntl.h`, `src/shared/bootspec.h`

## src/bootctl/bootctl-unlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unlink` (function, line 5) `int verb_unlink(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `boot_config_count_known_files` (function, line 7) `int boot_config_count_known_files(const BootConfig *config, const char* root, Hashmap **ret_known_files);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl.c`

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
  - `log_once` (function, line 28) `log_once(LOG_NOTICE, "Operating on %s, skipping EFI variable modifications.", arg_image ? "image" : "root directory");`
  - `set_efi_boot` (function, line 31) `return set_efi_boot(false);`
  - `log_error_errno` (function, line 76) `log_error_errno(errno, "Not booted with a supported boot loader.");`
  - `log_warning_errno` (function, line 116) `log_warning_errno(r, "Error reading EFI firmware word size, assuming machine type '%s': %m", EFI_MACHINE_TYPE_NAME);`
  - `log_warning` (function, line 126) `log_warning( "Unknown EFI firmware word size '%s', using machine type '%s'.", platform_size, EFI_MACHINE_TYPE_NAME);`
  - `assert` (function, line 143) `assert(fd >= 0);`
  - `log_debug_errno` (function, line 154) `log_debug_errno(r, "EFI binary is not a regular file, assuming no version information: %m");`
  - `log_debug` (function, line 184) `log_debug("EFI binary LoaderInfo marker: \"%s\"", marker);`
  - `secure_getenv` (function, line 198) `secure_getenv("KERNEL_INSTALL_CONF_ROOT"), arg_machine_id, /* machine_id_is_random= */ false, &arg_entry_token_type, &arg_entry_token);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/sync-util.h`, `src/basic/virt.h`, `src/bootctl/bootctl-util.h`, `src/bootctl/bootctl.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/shared/boot-entry.h`

## src/bootctl/bootctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `touch_variables` (function, line 5) `bool touch_variables(void);`
  - `verify_touch_variables_allowed` (function, line 7) `int verify_touch_variables_allowed(const char *command);`
  - `sync_everything` (function, line 8) `int sync_everything(void);`
  - `get_efi_arch` (function, line 10) `const char* get_efi_arch(void);`
  - `get_file_version` (function, line 12) `int get_file_version(int fd, char **ret);`
  - `settle_entry_token` (function, line 14) `int settle_entry_token(void);`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-util.c`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 80) `STATIC_DESTRUCTOR_REGISTER(arg_esp_path, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 99) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(install_source, InstallSource);`
  - `log_error_errno` (function, line 125) `return log_error_errno(r, "Couldn't find EFI system partition. It is recommended to mount it to /boot/ or /efi/.\n" "Alternatively, use --esp-path= to specify path to mount point.");`
  - `free_and_replace` (function, line 132) `free_and_replace(arg_esp_path, np);`
  - `log_debug` (function, line 134) `log_debug("Using EFI System Partition at %s.", arg_esp_path);`
  - `assert` (function, line 185) `assert(arg_print_stub_path);`
  - `puts` (function, line 227) `puts(j);`
  - `pager_open` (function, line 250) `pager_open(arg_pager_flags);`
  - `printf` (function, line 256) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sControl EFI firmware boot settings and manage boot loader.%6$s\n" "\n%3$sGeneric EFI Firmware/Boot Loader Commands:%4$s\n" " status Show status of insta`
  - `version` (function, line 440) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 629) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 699) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 740) `log_setup();`
  - `log_error` (function, line 758) `log_error("Root file system not backed by a (single) whole block device.");`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 805) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/devnum-util.h`, `src/basic/efivars.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/bootctl/bootctl-cleanup.h`, `src/bootctl/bootctl-install.h`, `src/bootctl/bootctl-random-seed.h`, `src/bootctl/bootctl-reboot-to-firmware.h`, `src/bootctl/bootctl-set-efivar.h`, `src/bootctl/bootctl-status.h`, `src/bootctl/bootctl-uki.h`, `src/bootctl/bootctl-unlink.h`, `src/bootctl/bootctl.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/dissect-image.h`, `src/shared/efi-loader.h`, `src/shared/find-esp.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/openssl-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/varlink-io.systemd.BootControl.h`, `src/shared/verbs.h`, `src/systemd/sd-varlink.h`

## src/bootctl/bootctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstallSource` (enum, line 6)
  - `GracefulMode` (enum, line 14)
  - `arg_dollar_boot_path` (function, line 53) `static inline const char* arg_dollar_boot_path(void)`
  - `arg_graceful` (function, line 58) `GracefulMode arg_graceful(void);`
  - `acquire_esp` (function, line 60) `int acquire_esp(int unprivileged_mode, bool graceful, uint32_t *ret_part, uint64_t *ret_pstart, uint64_t *ret_psize, sd_id128_t *ret_uuid, dev_t *ret_devid);`
  - `acquire_xbootldr` (function, line 62) `int acquire_xbootldr(int unprivileged_mode, sd_id128_t *ret_uuid, dev_t *ret_devid);`
  - `arg_esp_path` (variable, line 19) `extern char *arg_esp_path;`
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
  - `boot_config_load_and_select` (function, line 10) `int boot_config_load_and_select(
                BootConfig *config,
                const char *...`
  - `boot_config_select_special_entries` (function, line 39) `return boot_config_select_special_entries(config, /* skip_efivars= */ !!arg_root);`
- Depends on: `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/bootctl/bootctl.h`, `src/bootctl/bootspec-util.h`, `src/shared/efi-loader.h`

## src/bootctl/bootspec-util.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `boot_config_load_and_select` (function, line 5) `int boot_config_load_and_select(BootConfig *config, const char *esp_path, dev_t esp_devid, const char *xbootldr_path, dev_t xbootldr_devid);`
- Depends on: `src/shared/bootspec.h`
- Imported by: `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootspec-util.c`
