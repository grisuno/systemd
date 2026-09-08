# Subsystem: boot

## src/boot/addon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `efi_main` (function, line 13) `EFIAPI EFI_STATUS efi_main(EFI_HANDLE image, EFI_SYSTEM_TABLE *system_table)`
- Depends on: `src/boot/efi.h`

## src/boot/bcd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SubkeyFastEntry` (struct, line 71)
  - `get_subkey` (function, line 107) `static const Key *get_subkey(const uint8_t *bcd, uint32_t bcd_len, uint32_t offset, const char *n...`
  - `get_key_value` (function, line 161) `static const KeyValue *get_key_value(const uint8_t *bcd, uint32_t bcd_len, const Key *key, const ...`
  - `get_bcd_title` (function, line 221) `char16_t *get_bcd_title(uint8_t *bcd, size_t bcd_len)`
  - `get_key` (function, line 105) `static const Key *get_key(const uint8_t *bcd, uint32_t bcd_len, uint32_t offset, const char *name);`
  - `assert` (function, line 109) `assert(bcd);`
  - `HIVE_CELL_OFFSET` (macro, line 47) `#define HIVE_CELL_OFFSET`
  - `BAD_OFFSET` (macro, line 95) `#define BAD_OFFSET(offset, len, max)`
  - `BAD_STRUCT` (macro, line 98) `#define BAD_STRUCT(type, offset, max)`
  - `BAD_ARRAY` (macro, line 101) `#define BAD_ARRAY(type, array, offset, array_len, max)`
- Depends on: `src/boot/bcd.h`, `src/boot/efi-string.h`
- Imported by: `src/boot/test-bcd.c`

## src/boot/bcd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `get_bcd_title` (function, line 5) `char16_t *get_bcd_title(uint8_t *bcd, size_t bcd_len);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/bcd.c`, `src/boot/boot.c`, `src/boot/fuzz-bcd.c`, `src/boot/test-bcd.c`

## src/boot/boot-secret.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `random_seed_find_table` (function, line 30) `static EFI_STATUS random_seed_find_table(struct linux_efi_random_seed **ret)`
  - `random_seed_evolve` (function, line 49) `static void random_seed_evolve(struct linux_efi_random_seed *seed_table)`
  - `random_seed_make_secret` (function, line 67) `static void random_seed_make_secret(
                struct linux_efi_random_seed *seed_table,
  ...`
  - `read_efivar_secret` (function, line 89) `static EFI_STATUS read_efivar_secret(uint8_t ret_secret[static BOOT_SECRET_SIZE])`
  - `setup_efivar_secret` (function, line 122) `static EFI_STATUS setup_efivar_secret(
                struct linux_efi_random_seed *seed_table,
...`
  - `acquire_efivar_secret` (function, line 152) `static EFI_STATUS acquire_efivar_secret(
                struct linux_efi_random_seed *seed_table...`
  - `setup_secret_mixin` (function, line 170) `static EFI_STATUS setup_secret_mixin(
                EFI_FILE *handle,
                struct li...`
  - `acquire_secret_mixin` (function, line 201) `static EFI_STATUS acquire_secret_mixin(
                EFI_FILE *root_dir,
                struc...`
  - `pick_id` (function, line 265) `static char* pick_id(const char *_osrel, size_t osrel_size)`
  - `derive_secret` (function, line 293) `static void derive_secret(
                uint8_t efivar_secret[static BOOT_SECRET_SIZE],
      ...`
  - `prepare_boot_secret` (function, line 325) `EFI_STATUS prepare_boot_secret(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
        ...`
  - `assert` (function, line 32) `assert(ret);`
  - `find_configuration_table` (function, line 40) `find_configuration_table(MAKE_GUID_PTR(LINUX_EFI_RANDOM_SEED_TABLE));`
  - `CLEANUP_ERASE` (function, line 59) `CLEANUP_ERASE(hash);`
  - `sha256_init_ctx` (function, line 60) `sha256_init_ctx(&hash);`
  - `sha256_process_bytes` (function, line 61) `sha256_process_bytes(label, sizeof(label) - 1, &hash);`
  - `sha256_finish_ctx` (function, line 65) `sha256_finish_ctx(&hash, seed_table->seed);`
  - `memcpy` (function, line 115) `memcpy(ret_secret, data, size);`
  - `explicit_bzero_safe` (function, line 118) `finish: explicit_bzero_safe(data, size);`
  - `ExitBootServices` (function, line 139) `* ExitBootServices()! */ err = RT->SetVariable( (char16_t*) u"LoaderBootSecret", MAKE_GUID_PTR(LOADER), EFI_VARIABLE_NON_VOLATILE|EFI_VARIABLE_BOOTSERVICE_ACCESS, /* ← No EFI_VARIABLE_RUNTIME_ACCESS h`
  - `log_debug_status` (function, line 238) `return log_debug_status(err, "Failed to access the boot secret mixin file '%ls': %m", BOOT_SECRET_MIXIN_PATH);`
  - `free` (function, line 285) `free(os_id);`
  - `TAKE_PTR` (function, line 291) `return TAKE_PTR(os_id) ?: xstrdup8("linux");`
  - `assert_cc` (function, line 321) `assert_cc(SHA256_DIGEST_SIZE == BOOT_SECRET_SIZE);`
  - `BOOT_SECRET_MIXIN_PATH` (macro, line 9) `#define BOOT_SECRET_MIXIN_PATH`
- Depends on: `src/boot/boot-secret.h`, `src/boot/efi-efivars.h`, `src/boot/efi-log.h`, `src/boot/random-seed.h`, `src/boot/util.h`, `src/fundamental/sha256-fundamental.h`

## src/boot/boot-secret.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `prepare_boot_secret` (function, line 9) `EFI_STATUS prepare_boot_secret( EFI_LOADED_IMAGE_PROTOCOL *loaded_image, const PeSectionVector *osrel_section, uint8_t ret[static BOOT_SECRET_SIZE]);`
  - `BOOT_SECRET_SIZE` (macro, line 7) `#define BOOT_SECRET_SIZE`
- Depends on: `src/boot/efi.h`, `src/boot/pe.h`, `src/boot/proto/loaded-image.h`
- Imported by: `src/boot/boot-secret.c`, `src/boot/stub.c`

## src/boot/boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BootEntry` (struct, line 100)
  - `Config` (struct, line 126)
  - `LoaderType` (enum, line 53)
  - `entry_lookup_key` (function, line 190) `static size_t entry_lookup_key(Config *config, size_t start, char16_t key)`
  - `update_timeout_efivar` (function, line 217) `static char16_t* update_timeout_efivar(Config *config, bool inc)`
  - `unicode_supported` (function, line 256) `static bool unicode_supported(void)`
  - `ps_continue` (function, line 267) `static bool ps_continue(void)`
  - `print_timeout_status` (function, line 276) `static void print_timeout_status(const char *label, uint64_t t)`
  - `print_status` (function, line 291) `static void print_status(Config *config, char16_t *loaded_image_path)`
  - `set_reboot_into_firmware` (function, line 435) `static EFI_STATUS set_reboot_into_firmware(void)`
  - `call_poweroff_system` (function, line 453) `_noreturn_ static EFI_STATUS call_poweroff_system(const BootEntry *entry, EFI_FILE *root_dir, EFI...`
  - `call_reboot_system` (function, line 458) `_noreturn_ static EFI_STATUS call_reboot_system(const BootEntry *entry, EFI_FILE *root_dir, EFI_H...`
  - `call_reboot_into_firmware` (function, line 463) `static EFI_STATUS call_reboot_into_firmware(const BootEntry *entry, EFI_FILE *root_dir, EFI_HANDL...`
  - `menu_run` (function, line 473) `static bool menu_run(
                Config *config,
                BootEntry **chosen_entry,
 ...`
  - `KEYPRESS` (function, line 718) `case KEYPRESS(0, SCAN_HOME, 0):
                case KEYPRESS(EFI_ALT_PRESSED, 0, '<'):
         ...`
  - `KEYPRESS` (function, line 726) `case KEYPRESS(0, SCAN_END, 0):
                case KEYPRESS(EFI_ALT_PRESSED, 0, '>'):
          ...`
  - `KEYPRESS` (function, line 772) `case KEYPRESS(0, 0, 'd'):
                        if (config->idx_default_efivar != idx_highlight)`
  - `KEYPRESS` (function, line 790) `case KEYPRESS(0, 0, 'D'):
                        if (config->idx_default_efivar != idx_highlight)`
  - `KEYPRESS` (function, line 816) `case KEYPRESS(0, 0, 'e'):
                case KEYPRESS(0, 0, 'E'):
                        /* on...`
  - `KEYPRESS` (function, line 901) `case KEYPRESS(0, 0, 'f'):
                case KEYPRESS(0, 0, 'F'):
                case KEYPRESS...`
  - `config_add_entry` (function, line 1007) `static void config_add_entry(Config *config, BootEntry *entry)`
  - `boot_entry_free` (function, line 1022) `static BootEntry* boot_entry_free(BootEntry *entry)`
  - `config_timeout_sec_from_string` (function, line 1047) `static EFI_STATUS config_timeout_sec_from_string(const char *value, uint64_t *dst)`
  - `config_timeout_load_from_smbios` (function, line 1063) `static void config_timeout_load_from_smbios(Config *config)`
  - `config_defaults_load_from_file` (function, line 1082) `static void config_defaults_load_from_file(Config *config, char *content)`
  - `boot_entry_parse_tries` (function, line 1212) `static void boot_entry_parse_tries(
                BootEntry *entry,
                const char1...`
  - `boot_entry_bump_counters` (function, line 1280) `static EFI_STATUS boot_entry_bump_counters(BootEntry *entry)`
  - `boot_entry_add_type1` (function, line 1341) `static void boot_entry_add_type1(
                Config *config,
                EFI_HANDLE *dev...`
  - `efivar_get_timeout` (function, line 1519) `static EFI_STATUS efivar_get_timeout(const char16_t *var, uint64_t *ret_value)`
  - `config_load_defaults` (function, line 1551) `static void config_load_defaults(Config *config, EFI_FILE *root_dir)`
  - `valid_type1_filename` (function, line 1638) `static bool valid_type1_filename(const char16_t *fname)`
  - `config_load_type1_entries` (function, line 1651) `static void config_load_type1_entries(
                Config *config,
                EFI_HANDLE...`
  - `config_load_smbios_entries` (function, line 1699) `static void config_load_smbios_entries(
                Config *config,
                EFI_HANDL...`
  - `boot_entry_compare` (function, line 1734) `static int boot_entry_compare(const BootEntry *a, const BootEntry *b)`
  - `config_find_entry` (function, line 1798) `static size_t config_find_entry(Config *config, const char16_t *pattern, const bool check_assessm...`
  - `sysfail_process` (function, line 1813) `static bool sysfail_process(Config *config)`
  - `config_select_default_entry` (function, line 1832) `static void config_select_default_entry(Config *config)`
  - `entries_unique` (function, line 1908) `static bool entries_unique(BootEntry **entries, bool *unique, size_t n_entries)`
  - `generate_boot_entry_titles` (function, line 1927) `static void generate_boot_entry_titles(Config *config)`
  - `is_sd_boot` (function, line 1985) `static bool is_sd_boot(EFI_FILE *root_dir, const char16_t *loader_path)`
  - `config_add_entry_loader_auto` (function, line 2026) `static BootEntry* config_add_entry_loader_auto(
                Config *config,
                E...`
  - `config_add_entry_osx` (function, line 2082) `static void config_add_entry_osx(Config *config)`
  - `call_boot_windows_bitlocker` (function, line 2118) `static EFI_STATUS call_boot_windows_bitlocker(const BootEntry *entry, EFI_FILE *root_dir, EFI_HAN...`
  - `config_add_entry_windows` (function, line 2211) `static void config_add_entry_windows(Config *config, EFI_HANDLE *device, EFI_FILE *root)`
  - `boot_entry_add_type2` (function, line 2245) `static void boot_entry_add_type2(
                Config *config,
                EFI_HANDLE *dev...`
  - `config_load_type2_entries` (function, line 2474) `static void config_load_type2_entries(
                Config *config,
                EFI_HANDLE...`
  - `config_load_xbootldr` (function, line 2514) `static void config_load_xbootldr(
                Config *config,
                EFI_HANDLE *dev...`
  - `initrd_prepare` (function, line 2533) `static EFI_STATUS initrd_prepare(
                EFI_FILE *root,
                const BootEntry...`
  - `STRV_FOREACH` (function, line 2563) `STRV_FOREACH(i, entry->initrd)`
  - `STRV_FOREACH` (function, line 2601) `STRV_FOREACH(i, entry->initrd)`
  - `expand_path` (function, line 2650) `static EFI_STATUS expand_path(
                EFI_HANDLE parent_image,
                EFI_DEVIC...`
  - `FOREACH_ARRAY` (function, line 2672) `FOREACH_ARRAY(h, handles, n_handles)`
  - `call_image_start` (function, line 2715) `static EFI_STATUS call_image_start(
                const BootEntry *entry,
                EFI_F...`
  - `config_free` (function, line 2884) `static void config_free(Config *config)`
  - `config_write_entries_to_variable` (function, line 2898) `static void config_write_entries_to_variable(Config *config)`
  - `save_selected_entry` (function, line 2919) `static void save_selected_entry(const Config *config, const BootEntry *entry)`
  - `call_secure_boot_enroll` (function, line 2944) `static EFI_STATUS call_secure_boot_enroll(const BootEntry *entry, EFI_FILE *root_dir, EFI_HANDLE ...`
  - `secure_boot_discover_keys` (function, line 2951) `static EFI_STATUS secure_boot_discover_keys(Config *config, EFI_FILE *root_dir)`
  - `export_loader_variables` (function, line 3006) `static void export_loader_variables(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
   ...`
  - `config_add_system_entries` (function, line 3040) `static void config_add_system_entries(Config *config)`
  - `config_load_all_entries` (function, line 3081) `static void config_load_all_entries(
                Config *config,
                EFI_LOADED_I...`
  - `discover_root_dir` (function, line 3147) `static EFI_STATUS discover_root_dir(EFI_LOADED_IMAGE_PROTOCOL *loaded_image, EFI_FILE **ret_dir)`
  - `run` (function, line 3154) `static EFI_STATUS run(EFI_HANDLE image)`
  - `DECLARE_SBAT` (function, line 50) `DECLARE_SBAT(SBAT_BOOT_SECTION_TEXT);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 97) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(reboot_on_error, RebootOnError);`
  - `EFI_STATUS` (function, line 117) `EFI_STATUS (*call)(const struct BootEntry *entry, EFI_FILE *root_dir, EFI_HANDLE parent_image);`
  - `assert` (function, line 193) `assert(config);`
  - `xstrdup16` (function, line 244) `case TIMEOUT_UNSET: return xstrdup16(u"Menu timeout defined by configuration file.");`
  - `assert_not_reached` (function, line 246) `case TIMEOUT_MENU_DISABLED: assert_not_reached();`
  - `xasprintf` (function, line 252) `default: return xasprintf("Menu timeout set to %"PRIu64"s.", config->timeout_sec_efivar);`
  - `printf` (function, line 270) `printf("\n%ls Press any key to continue, ESC or q to quit. %ls\n\n", sep, sep);`
  - `console_key_read` (function, line 273) `return console_key_read(&key, UINT64_MAX) == EFI_SUCCESS && !IN_SET(key, KEYPRESS(0, SCAN_ESC, 0), KEYPRESS(0, 0, 'q'), KEYPRESS(0, 0, 'Q'));`
  - `clear_screen` (function, line 299) `clear_screen(COLOR_NORMAL);`
  - `console_query_mode` (function, line 301) `console_query_mode(&x_max, &y_max);`
  - `query_screen_resolution` (function, line 302) `query_screen_resolution(&screen_width, &screen_height);`
  - `graphics_mode` (function, line 504) `graphics_mode(false);`
  - `log_error_status` (function, line 517) `log_error_status(err, "Error switching console mode: %m");`
  - `strlen16` (function, line 574) `strlen16(config->entries[i]->title_show), line_width - padding * 2);`
  - `print_at` (function, line 609) `print_at(x_start, y_start + i - idx_first, i == idx_highlight ? COLOR_HIGHLIGHT : COLOR_ENTRY, lines[i]);`
  - `free` (function, line 636) `free(status);`
  - `efivar_unset` (function, line 953) `else efivar_unset(MAKE_GUID_PTR(LOADER), u"LoaderEntryPreferred", EFI_VARIABLE_NON_VOLATILE);`
  - `efivar_set_uint64_str16` (function, line 965) `else efivar_set_uint64_str16(MAKE_GUID_PTR(LOADER), u"LoaderConfigConsoleMode", config->console_mode_efivar, EFI_VARIABLE_NON_VOLATILE);`
  - `efivar_set_str16` (function, line 977) `case TIMEOUT_MENU_FORCE: efivar_set_str16(MAKE_GUID_PTR(LOADER), u"LoaderConfigTimeout", u"menu-force", EFI_VARIABLE_NON_VOLATILE);`
  - `strv_free` (function, line 1038) `strv_free(entry->initrd);`
  - `mfree` (function, line 1042) `return mfree(entry);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1045) `DEFINE_TRIVIAL_CLEANUP_FUNC(BootEntry *, boot_entry_free);`
  - `log_warning_status` (function, line 1076) `log_warning_status(err, "Error parsing 'timeout' smbios option, ignoring: %s", value);`
  - `log_warning` (function, line 1105) `log_warning("Unsupported special entry identifier, ignoring: %s", value);`
  - `LESS_BY` (function, line 1276) `LESS_BY(tries_left, 1u), MIN(tries_done + 1, (uint64_t) INT_MAX), suffix);`
  - `strcpy16` (function, line 1315) `strcpy16(file_info->FileName, entry->next_name);`
  - `strtolower16` (function, line 1513) `strtolower16(entry->id);`
  - `TAKE_PTR` (function, line 1517) `TAKE_PTR(entry);`
  - `POINTER_TO_PHYSICAL_ADDRESS` (function, line 1580) `POINTER_TO_PHYSICAL_ADDRESS(content), content_size, LOADER_CONF_EVENT_TAG_ID, u"loader.conf", /* ret_measured= */ NULL);`
  - `CMP` (function, line 1796) `return CMP(a->tries_done, b->tries_done);`
  - `pe_locate_profile_sections` (function, line 2010) `pe_locate_profile_sections( section_table, n_section_table, section_names, /* profile= */ UINT_MAX, /* validate_base= */ 0, vector);`
  - `EFI_SIZE_TO_PAGES` (function, line 2149) `EFI_SIZE_TO_PAGES(BLOCK_IO_BUFFER_SIZE), block_io->Media->IoAlign, /* On 32-bit allocate below 4G boundary as we can't easily access anything above that. * 64-bit platforms don't suffer this limitatio`
  - `MAKE_GUID_PTR` (function, line 2196) `MAKE_GUID_PTR(EFI_GLOBAL_VARIABLE), u"BootNext", boot_order + i, sizeof(boot_order[i]), EFI_VARIABLE_NON_VOLATILE);`
  - `memcpy` (function, line 2301) `memcpy(sections, base_sections, sizeof(sections));`
  - `assert_se` (function, line 2588) `assert_se(INC_SAFE(&size, *(i + 1) ? ALIGN4(inc) : inc));`
  - `memzero` (function, line 2629) `memzero(p, pad);`
  - `reconnect_all_drivers` (function, line 2754) `reconnect_all_drivers();`
  - `log_info` (function, line 2784) `log_info("Unable to boot remote UKI %ls, is networking available?", entry->url);`
  - `efivar_set_time_usec` (function, line 2854) `efivar_set_time_usec(MAKE_GUID_PTR(LOADER), u"LoaderTimeExecUSec", 0);`
  - `secure_boot_enroll_at` (function, line 2947) `return secure_boot_enroll_at(root_dir, entry->directory, /* force= */ true, /* action= */ ENROLL_ACTION_REBOOT, ENROLL_TIMEOUT_DEFAULT);`
  - `sort_pointer_array` (function, line 3107) `sort_pointer_array((void **) config->entries, config->n_entries, (compare_pointer_func_t) boot_entry_compare);`
  - `open_volume` (function, line 3151) `else return open_volume(loaded_image->DeviceHandle, ret_dir);`
  - `log_set_max_level_from_smbios` (function, line 3164) `log_set_max_level_from_smbios();`
  - `shim_retain_protocol` (function, line 3191) `shim_retain_protocol();`
  - `export_common_variables` (function, line 3192) `export_common_variables(loaded_image);`
  - `SD_MAGIC` (macro, line 41) `#define SD_MAGIC`
  - `LOADER_TYPE_ALLOW_EDITOR` (macro, line 68) `#define LOADER_TYPE_ALLOW_EDITOR(t)`
  - `LOADER_TYPE_ALLOW_EDITOR_IN_SB` (macro, line 71) `#define LOADER_TYPE_ALLOW_EDITOR_IN_SB(t)`
  - `LOADER_TYPE_MAY_AUTO_SELECT` (macro, line 74) `#define LOADER_TYPE_MAY_AUTO_SELECT(t)`
  - `LOADER_TYPE_BUMP_COUNTERS` (macro, line 77) `#define LOADER_TYPE_BUMP_COUNTERS(t)`
  - `LOADER_TYPE_PROCESS_RANDOM_SEED` (macro, line 80) `#define LOADER_TYPE_PROCESS_RANDOM_SEED(t)`
  - `LOADER_TYPE_SAVE_ENTRY` (macro, line 83) `#define LOADER_TYPE_SAVE_ENTRY(t)`
  - `BLOCK_IO_BUFFER_SIZE` (macro, line 2144) `#define BLOCK_IO_BUFFER_SIZE`
- Depends on: `src/boot/bcd.h`, `src/boot/console.h`, `src/boot/device-path-util.h`, `src/boot/devicetree.h`, `src/boot/drivers.h`, `src/boot/efi-efivars.h`, `src/boot/efi-log.h`, `src/boot/efi-string-table.h`, `src/boot/export-vars.h`, `src/boot/graphics.h`, `src/boot/initrd.h`, `src/boot/line-edit.h`, `src/boot/measure.h`, `src/boot/part-discovery.h`, `src/boot/pe.h`, `src/boot/proto/block-io.h`, `src/boot/proto/load-file.h`, `src/boot/proto/simple-text-io.h`, `src/boot/random-seed.h`, `src/boot/secure-boot.h`, `src/boot/shim.h`, `src/boot/smbios.h`, `src/boot/sysfail.h`, `src/boot/ticks.h`, `src/boot/url-discovery.h`, `src/boot/util.h`, `src/boot/vmm.h`, `src/fundamental/bootspec-fundamental.h`, `src/fundamental/efivars-fundamental.h`, `src/fundamental/iovec-util-fundamental.h`, `src/fundamental/memory-util-fundamental.h`, `src/fundamental/sbat.h`, `src/fundamental/strv-fundamental.h`, `src/fundamental/tpm2-pcr.h`, `src/fundamental/uki.h`

## src/boot/chid.c
- Layer: utility
- Doc: SPDX-License-Identifier: BSD-3-Clause
- Language: c
- Symbols:
  - `SmbiosInfo` (struct, line 62)
  - `smbios_info_populate` (function, line 65) `static void smbios_info_populate(SmbiosInfo *ret_info)`
  - `smbios_info_done` (function, line 81) `static void smbios_info_done(SmbiosInfo *info)`
  - `populate_board_chids` (function, line 86) `static EFI_STATUS populate_board_chids(EFI_GUID ret_chids[static CHID_TYPES_MAX])`
  - `chid_match` (function, line 98) `EFI_STATUS chid_match(const void *hwid_buffer, size_t hwid_length, uint32_t match_type, const Dev...`
  - `FOREACH_ELEMENT` (function, line 134) `FOREACH_ELEMENT(i, priority)
                FOREACH_ARRAY(dev, devices, n_devices)`
  - `Copyright` (function, line 5) `* Copyright (c) 2024 Nikita Travkin <nikita@trvn.ru> * * https://github.com/TravMurav/dtbloader/blob/main/src/chid.c */ /* * Based on Linaro dtbloader implementation. * Copyright (c) 2019, Linaro. All`
  - `xstrn8_to_16` (function, line 57) `return xstrn8_to_16(str, len);`
  - `assert` (function, line 67) `assert(ret_info);`
  - `smbios_raw_info_get_cached` (function, line 70) `smbios_raw_info_get_cached(&raw);`
  - `edid_get_discovered_panel_id` (function, line 78) `edid_get_discovered_panel_id(&ret_info->smbios_fields[CHID_EDID_PANEL]);`
  - `chid_calculate` (function, line 94) `chid_calculate((const char16_t *const *) info.smbios_fields, ret_chids);`
- Depends on: `src/boot/chid.h`, `src/boot/edid.h`, `src/boot/efi-log.h`, `src/boot/efi-string.h`, `src/boot/smbios.h`, `src/boot/util.h`, `src/fundamental/chid-fundamental.h`

## src/boot/chid.h
- Layer: utility
- Doc: SPDX-License-Identifier: BSD-3-Clause
- Language: h
- Symbols:
  - `Device` (struct, line 31)
  - `descriptor` (type_alias, line 30) `typedef struct Device { uint32_t descriptor;`
  - `device_get_name` (function, line 61) `static inline const char* device_get_name(const void *base, const Device *device)`
  - `device_get_compatible` (function, line 76) `static inline const char* device_get_compatible(const void *base, const Device *device)`
  - `device_get_fwid` (function, line 88) `static inline const char* device_get_fwid(const void *base, const Device *device)`
  - `chid_match` (function, line 100) `EFI_STATUS chid_match( const void *hwid_buffer, size_t hwid_length, uint32_t match_type, const Device **ret_device);`
  - `DEVICE_SIZE_FROM_DESCRIPTOR` (macro, line 22) `#define DEVICE_SIZE_FROM_DESCRIPTOR(u)`
  - `DEVICE_TYPE_FROM_DESCRIPTOR` (macro, line 24) `#define DEVICE_TYPE_FROM_DESCRIPTOR(u)`
  - `DEVICE_MAKE_DESCRIPTOR` (macro, line 25) `#define DEVICE_MAKE_DESCRIPTOR(type, size)`
  - `DEVICE_DESCRIPTOR_DEVICETREE` (macro, line 26) `#define DEVICE_DESCRIPTOR_DEVICETREE`
  - `DEVICE_DESCRIPTOR_UEFI_FW` (macro, line 28) `#define DEVICE_DESCRIPTOR_UEFI_FW`
  - `DEVICE_DESCRIPTOR_EOL` (macro, line 29) `#define DEVICE_DESCRIPTOR_EOL`
- Depends on: `src/boot/efi.h`, `src/fundamental/chid-fundamental.h`
- Imported by: `src/boot/chid.c`, `src/boot/pe.c`, `src/boot/test-chid-match.c`

## src/boot/console.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `event_closep` (function, line 12) `static void event_closep(EFI_EVENT *event)`
  - `what` (function, line 29) `* device will just freeze no matter what (even though it *reported* being ready).
 * Also, multip...`
  - `change_mode` (function, line 166) `static EFI_STATUS change_mode(int64_t mode)`
  - `query_screen_resolution` (function, line 189) `EFI_STATUS query_screen_resolution(uint32_t *ret_w, uint32_t *ret_h)`
  - `get_auto_mode` (function, line 205) `static int64_t get_auto_mode(void)`
  - `next_mode` (function, line 252) `static int next_mode(int64_t mode, int64_t direction)`
  - `console_set_mode` (function, line 269) `EFI_STATUS console_set_mode(int64_t mode)`
  - `console_query_mode` (function, line 321) `EFI_STATUS console_query_mode(size_t *x_max, size_t *y_max)`
  - `MAKE_GUID_PTR` (function, line 48) `MAKE_GUID_PTR(EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL), NULL, (void **) &extraInEx);`
  - `MIN` (function, line 89) `MIN(timeout_usec, watchdog_ping_usec) * 10);`
  - `log_wait` (function, line 174) `log_wait();`
  - `assert` (function, line 254) `assert(IN_SET(direction, 1, -1));`
  - `assert_not_reached` (function, line 265) `assert_not_reached();`
  - `SYSTEM_FONT_WIDTH` (macro, line 6) `#define SYSTEM_FONT_WIDTH`
  - `SYSTEM_FONT_HEIGHT` (macro, line 8) `#define SYSTEM_FONT_HEIGHT`
  - `HORIZONTAL_MAX_OK` (macro, line 9) `#define HORIZONTAL_MAX_OK`
  - `VERTICAL_MAX_OK` (macro, line 10) `#define VERTICAL_MAX_OK`
  - `VIEWPORT_RATIO` (macro, line 11) `#define VIEWPORT_RATIO`
- Depends on: `src/boot/console.h`, `src/boot/efi-log.h`, `src/boot/proto/graphics-output.h`

## src/boot/console.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `console_key_read` (function, line 34) `EFI_STATUS console_key_read(uint64_t *ret_key, uint64_t timeout_usec);`
  - `console_set_mode` (function, line 36) `EFI_STATUS console_set_mode(int64_t mode);`
  - `console_query_mode` (function, line 37) `EFI_STATUS console_query_mode(size_t *x_max, size_t *y_max);`
  - `query_screen_resolution` (function, line 38) `EFI_STATUS query_screen_resolution(uint32_t *ret_width, uint32_t *ret_height);`
  - `KEYPRESS` (macro, line 13) `#define KEYPRESS(keys, scan, uni)`
  - `KEYCHAR` (macro, line 15) `#define KEYCHAR(k)`
  - `CHAR_CTRL` (macro, line 16) `#define CHAR_CTRL(c)`
- Depends on: `src/boot/efi.h`, `src/boot/proto/simple-text-io.h`
- Imported by: `src/boot/boot.c`, `src/boot/console.c`, `src/boot/line-edit.c`, `src/boot/secure-boot.c`

## src/boot/cpio.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_cpio_word` (function, line 9) `static char *write_cpio_word(char *p, uint32_t v)`
  - `mangle_filename` (function, line 22) `static char *mangle_filename(char *p, const char16_t *f)`
  - `pad4` (function, line 41) `static char *pad4(char *p, const char *start)`
  - `pack_cpio_one` (function, line 54) `static EFI_STATUS pack_cpio_one(
                const char16_t *fname,
                const voi...`
  - `pack_cpio_dir` (function, line 161) `static EFI_STATUS pack_cpio_dir(
                const char *path,
                uint32_t acces...`
  - `pack_cpio_prefix` (function, line 227) `static EFI_STATUS pack_cpio_prefix(
                const char *path,
                uint32_t di...`
  - `pack_cpio_trailer` (function, line 270) `static EFI_STATUS pack_cpio_trailer(
                void **cpio_buffer,
                size_t *...`
  - `pack_cpio` (function, line 304) `EFI_STATUS pack_cpio(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
                co...`
  - `pack_cpio_literal` (function, line 452) `EFI_STATUS pack_cpio_literal(
                const void *data,
                size_t data_size,...`
  - `assert` (function, line 12) `assert(p);`
  - `assert_cc` (function, line 296) `assert_cc(sizeof(trailer) % 4 == 0);`
  - `memcpy` (function, line 299) `memcpy((uint8_t*) *cpio_buffer + *cpio_buffer_size, trailer, sizeof(trailer));`
  - `sort_pointer_array` (function, line 399) `sort_pointer_array((void**) items, n_items, (compare_pointer_func_t) strcmp16);`
  - `log_error_status` (function, line 413) `log_error_status(err, "Failed to read %ls, ignoring: %m", items[i]);`
- Depends on: `src/boot/cpio.h`, `src/boot/efi-log.h`, `src/boot/measure.h`, `src/boot/util.h`, `src/fundamental/iovec-util-fundamental.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/cpio.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pack_cpio` (function, line 6) `EFI_STATUS pack_cpio( EFI_LOADED_IMAGE_PROTOCOL *loaded_image, const char16_t *dropin_dir, const char16_t *match_suffix, const char16_t *exclude_suffix, const char *target_dir_prefix, uint32_t dir_mod`
  - `pack_cpio_literal` (function, line 19) `EFI_STATUS pack_cpio_literal( const void *data, size_t data_size, const char *target_dir_prefix, const char16_t *target_filename, uint32_t dir_mode, uint32_t access_mode, uint32_t tpm_pcr, const char1`
- Depends on: `src/boot/efi.h`, `src/boot/proto/loaded-image.h`
- Imported by: `src/boot/cpio.c`, `src/boot/stub.c`

## src/boot/device-path-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_path_find_end_node` (function, line 7) `static const EFI_DEVICE_PATH *device_path_find_end_node(const EFI_DEVICE_PATH *dp)`
  - `make_file_device_path` (function, line 13) `EFI_STATUS make_file_device_path(EFI_HANDLE device, const char16_t *file, EFI_DEVICE_PATH **ret_dp)`
  - `make_url_device_path` (function, line 46) `EFI_STATUS make_url_device_path(const char16_t *url, EFI_DEVICE_PATH **ret)`
  - `device_path_to_str_internal` (function, line 78) `static char16_t *device_path_to_str_internal(const EFI_DEVICE_PATH *dp)`
  - `device_path_to_str` (function, line 116) `EFI_STATUS device_path_to_str(const EFI_DEVICE_PATH *dp, char16_t **ret)`
  - `device_path_startswith` (function, line 138) `bool device_path_startswith(const EFI_DEVICE_PATH *dp, const EFI_DEVICE_PATH *start)`
  - `device_path_replace_node` (function, line 157) `EFI_DEVICE_PATH *device_path_replace_node(
                const EFI_DEVICE_PATH *path, const EFI...`
  - `device_path_size` (function, line 179) `size_t device_path_size(const EFI_DEVICE_PATH *dp)`
  - `device_path_dup` (function, line 188) `EFI_DEVICE_PATH *device_path_dup(const EFI_DEVICE_PATH *dp)`
  - `assert` (function, line 17) `assert(file);`
  - `memcpy` (function, line 40) `memcpy(file_dp->PathName, file, file_size);`
  - `strempty` (function, line 93) `strempty(old), old ? "\\" : "", ((FILEPATH_DEVICE_PATH *) node)->PathName);`
  - `xmemdup` (function, line 190) `return xmemdup(ASSERT_PTR(dp), device_path_size(dp));`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-string.h`, `src/boot/util.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/device-path-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `device_path_next_node` (function, line 13) `static inline EFI_DEVICE_PATH *device_path_next_node(const EFI_DEVICE_PATH *dp)`
  - `device_path_is_end` (function, line 18) `static inline bool device_path_is_end(const EFI_DEVICE_PATH *dp)`
  - `make_file_device_path` (function, line 6) `EFI_STATUS make_file_device_path(EFI_HANDLE device, const char16_t *file, EFI_DEVICE_PATH **ret_dp);`
  - `make_url_device_path` (function, line 8) `EFI_STATUS make_url_device_path(const char16_t *url, EFI_DEVICE_PATH **ret);`
  - `device_path_to_str` (function, line 9) `EFI_STATUS device_path_to_str(const EFI_DEVICE_PATH *dp, char16_t **ret);`
  - `device_path_startswith` (function, line 10) `bool device_path_startswith(const EFI_DEVICE_PATH *dp, const EFI_DEVICE_PATH *start);`
  - `device_path_replace_node` (function, line 11) `EFI_DEVICE_PATH *device_path_replace_node( const EFI_DEVICE_PATH *path, const EFI_DEVICE_PATH *node, const EFI_DEVICE_PATH *new_node);`
  - `assert` (function, line 15) `assert(dp);`
  - `device_path_size` (function, line 30) `size_t device_path_size(const EFI_DEVICE_PATH *dp);`
  - `device_path_dup` (function, line 32) `EFI_DEVICE_PATH *device_path_dup(const EFI_DEVICE_PATH *dp);`
  - `DEVICE_PATH_END_NODE` (macro, line 23) `#define DEVICE_PATH_END_NODE`
- Depends on: `src/boot/efi.h`, `src/boot/proto/device-path.h`
- Imported by: `src/boot/boot.c`, `src/boot/device-path-util.c`, `src/boot/drivers.c`, `src/boot/export-vars.c`, `src/boot/linux.c`, `src/boot/part-discovery.c`, `src/boot/shim.c`, `src/boot/stub.c`, `src/boot/url-discovery.c`, `src/boot/util.c`, `src/boot/vmm.c`

## src/boot/devicetree.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `devicetree_allocate` (function, line 8) `static EFI_STATUS devicetree_allocate(struct devicetree_state *state, size_t size)`
  - `devicetree_allocated` (function, line 22) `static size_t devicetree_allocated(const struct devicetree_state *state)`
  - `devicetree_fixup` (function, line 27) `static EFI_STATUS devicetree_fixup(struct devicetree_state *state, size_t len)`
  - `devicetree_install` (function, line 64) `EFI_STATUS devicetree_install(struct devicetree_state *state, EFI_FILE *root_dir, char16_t *name)`
  - `devicetree_get_compatible` (function, line 108) `static const char* devicetree_get_compatible(const void *dtb)`
  - `firmware_devicetree_exists` (function, line 177) `bool firmware_devicetree_exists(void)`
  - `devicetree_match` (function, line 200) `EFI_STATUS devicetree_match(const void *uki_dtb, size_t uki_dtb_length)`
  - `devicetree_match_by_compatible` (function, line 211) `EFI_STATUS devicetree_match_by_compatible(const void *uki_dtb, size_t uki_dtb_length, const char ...`
  - `devicetree_install_from_memory` (function, line 232) `EFI_STATUS devicetree_install_from_memory(
                struct devicetree_state *state, const ...`
  - `devicetree_cleanup` (function, line 259) `void devicetree_cleanup(struct devicetree_state *state)`
  - `assert` (function, line 12) `assert(state);`
  - `memcpy` (function, line 51) `memcpy(PHYSICAL_ADDRESS_TO_POINTER(state->addr), oldptr, len);`
  - `MAKE_GUID_PTR` (function, line 106) `MAKE_GUID_PTR(EFI_DTB_TABLE), PHYSICAL_ADDRESS_TO_POINTER(state->addr));`
  - `FDT_V1_SIZE` (macro, line 6) `#define FDT_V1_SIZE`
- Depends on: `src/boot/devicetree.h`, `src/boot/proto/dt-fixup.h`, `src/boot/util.h`

## src/boot/devicetree.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `devicetree_state` (struct, line 6)
  - `FdtHeader` (struct, line 20)
  - `magic` (type_alias, line 19) `typedef struct FdtHeader { uint32_t magic;`
  - `firmware_devicetree_exists` (function, line 32) `bool firmware_devicetree_exists(void);`
  - `devicetree_match` (function, line 34) `EFI_STATUS devicetree_match(const void *uki_dtb, size_t uki_dtb_length);`
  - `devicetree_match_by_compatible` (function, line 35) `EFI_STATUS devicetree_match_by_compatible(const void *uki_dtb, size_t uki_dtb_length, const char *compat);`
  - `devicetree_install` (function, line 36) `EFI_STATUS devicetree_install(struct devicetree_state *state, EFI_FILE *root_dir, char16_t *name);`
  - `devicetree_install_from_memory` (function, line 37) `EFI_STATUS devicetree_install_from_memory( struct devicetree_state *state, const void *dtb_buffer, size_t dtb_length);`
  - `devicetree_cleanup` (function, line 39) `void devicetree_cleanup(struct devicetree_state *state);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/devicetree.c`, `src/boot/pe.c`, `src/boot/stub.c`

## src/boot/drivers.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_one_driver` (function, line 8) `static EFI_STATUS load_one_driver(
                EFI_HANDLE parent_image,
                EFI_L...`
  - `reconnect_all_drivers` (function, line 52) `EFI_STATUS reconnect_all_drivers(void)`
  - `load_drivers` (function, line 80) `EFI_STATUS load_drivers(
                EFI_HANDLE parent_image,
                EFI_LOADED_IMAG...`
  - `assert` (function, line 18) `assert(parent_image);`
  - `TAKE_PTR` (function, line 48) `TAKE_PTR(image);`
  - `FOREACH_ARRAY` (function, line 67) `FOREACH_ARRAY(h, handles, n_handles) /* Some firmware gives us some bogus handles (or they might become bad due to * reconnecting everything). Security policy may also prevent us from doing so too. * `
- Depends on: `src/boot/device-path-util.h`, `src/boot/drivers.h`, `src/boot/efi-log.h`, `src/boot/util.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/drivers.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reconnect_all_drivers` (function, line 6) `EFI_STATUS reconnect_all_drivers(void);`
  - `load_drivers` (function, line 8) `EFI_STATUS load_drivers( EFI_HANDLE parent_image, EFI_LOADED_IMAGE_PROTOCOL *loaded_image, EFI_FILE *root_dir);`
- Depends on: `src/boot/efi.h`, `src/boot/proto/loaded-image.h`
- Imported by: `src/boot/boot.c`, `src/boot/drivers.c`, `src/boot/vmm.c`

## src/boot/edid.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `edid_get_discovered_panel_id` (function, line 6) `EFI_STATUS edid_get_discovered_panel_id(char16_t **ret_panel)`
  - `assert` (function, line 8) `assert(ret_panel);`
- Depends on: `src/boot/edid.h`, `src/boot/proto/edid-discovered.h`, `src/boot/util.h`

## src/boot/edid.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `edid_get_discovered_panel_id` (function, line 6) `EFI_STATUS edid_get_discovered_panel_id(char16_t **ret_panel);`
- Depends on: `src/boot/efi.h`, `src/fundamental/edid-fundamental.h`
- Imported by: `src/boot/chid.c`, `src/boot/edid.c`, `src/boot/test-chid-match.c`

## src/boot/efi-efivars.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `efivar_set_raw` (function, line 7) `EFI_STATUS efivar_set_raw(const EFI_GUID *vendor, const char16_t *name, const void *buf, size_t s...`
  - `efivar_set_str16` (function, line 16) `EFI_STATUS efivar_set_str16(const EFI_GUID *vendor, const char16_t *name, const char16_t *value, ...`
  - `efivar_set_uint64_str16` (function, line 23) `EFI_STATUS efivar_set_uint64_str16(const EFI_GUID *vendor, const char16_t *name, uint64_t i, uint...`
  - `efivar_set_uint32_le` (function, line 31) `EFI_STATUS efivar_set_uint32_le(const EFI_GUID *vendor, const char16_t *name, uint32_t value, uin...`
  - `efivar_set_uint64_le` (function, line 45) `EFI_STATUS efivar_set_uint64_le(const EFI_GUID *vendor, const char16_t *name, uint64_t value, uin...`
  - `efivar_unset` (function, line 63) `EFI_STATUS efivar_unset(const EFI_GUID *vendor, const char16_t *name, uint32_t flags)`
  - `efivar_get_str16` (function, line 78) `EFI_STATUS efivar_get_str16(const EFI_GUID *vendor, const char16_t *name, char16_t **ret)`
  - `efivar_get_uint64_str16` (function, line 114) `EFI_STATUS efivar_get_uint64_str16(const EFI_GUID *vendor, const char16_t *name, uint64_t *ret)`
  - `efivar_get_uint32_le` (function, line 134) `EFI_STATUS efivar_get_uint32_le(const EFI_GUID *vendor, const char16_t *name, uint32_t *ret)`
  - `efivar_get_uint64_le` (function, line 156) `EFI_STATUS efivar_get_uint64_le(const EFI_GUID *vendor, const char16_t *name, uint64_t *ret)`
  - `efivar_get_raw_full` (function, line 179) `EFI_STATUS efivar_get_raw_full(
                const EFI_GUID *vendor,
                const cha...`
  - `efivar_get_boolean_u8` (function, line 212) `EFI_STATUS efivar_get_boolean_u8(const EFI_GUID *vendor, const char16_t *name, bool *ret)`
  - `efivar_set_time_usec` (function, line 230) `void efivar_set_time_usec(const EFI_GUID *vendor, const char16_t *name, uint64_t usec)`
  - `get_os_indications_supported` (function, line 243) `uint64_t get_os_indications_supported(void)`
  - `assert` (function, line 9) `assert(vendor);`
  - `write` (function, line 71) `* in an extra write (and thus wear out). So check and clear only if needed. */ err = efivar_get_raw(vendor, name, NULL, NULL);`
  - `memcpy` (function, line 107) `memcpy(val, buf, size);`
- Depends on: `src/boot/efi-efivars.h`, `src/boot/efi-string.h`, `src/boot/ticks.h`, `src/boot/util.h`

## src/boot/efi-efivars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `efivar_get_raw` (function, line 26) `static inline EFI_STATUS efivar_get_raw(const EFI_GUID *vendor, const char16_t *name, void **ret_...`
  - `efivar_set_str16` (function, line 14) `EFI_STATUS efivar_set_str16(const EFI_GUID *vendor, const char16_t *name, const char16_t *value, uint32_t flags);`
  - `efivar_set_raw` (function, line 16) `EFI_STATUS efivar_set_raw(const EFI_GUID *vendor, const char16_t *name, const void *buf, size_t size, uint32_t flags);`
  - `efivar_set_uint64_str16` (function, line 17) `EFI_STATUS efivar_set_uint64_str16(const EFI_GUID *vendor, const char16_t *name, uint64_t i, uint32_t flags);`
  - `efivar_set_uint32_le` (function, line 18) `EFI_STATUS efivar_set_uint32_le(const EFI_GUID *vendor, const char16_t *name, uint32_t value, uint32_t flags);`
  - `efivar_set_uint64_le` (function, line 19) `EFI_STATUS efivar_set_uint64_le(const EFI_GUID *vendor, const char16_t *name, uint64_t value, uint32_t flags);`
  - `efivar_set_time_usec` (function, line 20) `void efivar_set_time_usec(const EFI_GUID *vendor, const char16_t *name, uint64_t usec);`
  - `efivar_unset` (function, line 21) `EFI_STATUS efivar_unset(const EFI_GUID *vendor, const char16_t *name, uint32_t flags);`
  - `efivar_get_str16` (function, line 23) `EFI_STATUS efivar_get_str16(const EFI_GUID *vendor, const char16_t *name, char16_t **ret);`
  - `efivar_get_raw_full` (function, line 25) `EFI_STATUS efivar_get_raw_full(const EFI_GUID *vendor, const char16_t *name, uint32_t *ret_attributes, void **ret_data, size_t *ret_size);`
  - `efivar_get_uint64_str16` (function, line 29) `EFI_STATUS efivar_get_uint64_str16(const EFI_GUID *vendor, const char16_t *name, uint64_t *ret);`
  - `efivar_get_uint32_le` (function, line 30) `EFI_STATUS efivar_get_uint32_le(const EFI_GUID *vendor, const char16_t *name, uint32_t *ret);`
  - `efivar_get_uint64_le` (function, line 31) `EFI_STATUS efivar_get_uint64_le(const EFI_GUID *vendor, const char16_t *name, uint64_t *ret);`
  - `efivar_get_boolean_u8` (function, line 32) `EFI_STATUS efivar_get_boolean_u8(const EFI_GUID *vendor, const char16_t *name, bool *ret);`
  - `get_os_indications_supported` (function, line 33) `uint64_t get_os_indications_supported(void);`
  - `LOADER_GUID` (macro, line 12) `#define LOADER_GUID`
- Depends on: `src/boot/efi.h`, `src/fundamental/efivars-fundamental.h`
- Imported by: `src/boot/boot-secret.c`, `src/boot/boot.c`, `src/boot/efi-efivars.c`, `src/boot/export-vars.c`, `src/boot/random-seed.c`, `src/boot/secure-boot.c`, `src/boot/shim.c`, `src/boot/stub.c`, `src/boot/vmm.c`

## src/boot/efi-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `efifw_validate_header` (function, line 5) `static bool efifw_validate_header(
                const void *blob,
                size_t blob_...`
  - `efi_firmware_match_by_fwid` (function, line 59) `EFI_STATUS efi_firmware_match_by_fwid(
                const void *blob,
                size_t b...`
  - `assert` (function, line 64) `assert(blob);`
- Depends on: `src/boot/efi-firmware.h`, `src/boot/efi-string.h`

## src/boot/efi-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EfiFwHeader` (struct, line 15)
  - `magic` (type_alias, line 15) `typedef struct EfiFwHeader { uint32_t magic;`
  - `efi_firmware_match_by_fwid` (function, line 29) `EFI_STATUS efi_firmware_match_by_fwid(const void *blob, size_t blob_len, const char *fwid);`
  - `FWHEADERMAGIC` (macro, line 5) `#define FWHEADERMAGIC`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/efi-firmware.c`, `src/boot/pe.c`

## src/boot/efi-log.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_get_max_level` (function, line 36) `LogLevel log_get_max_level(void)`
  - `log_set_max_level` (function, line 40) `int log_set_max_level(LogLevel level)`
  - `log_set_max_level_from_string` (function, line 48) `int log_set_max_level_from_string(const char *e)`
  - `log_set_max_level_from_smbios` (function, line 61) `void log_set_max_level_from_smbios(void)`
  - `freeze` (function, line 76) `void freeze(void)`
  - `panic` (function, line 81) `_noreturn_ static void panic(const char16_t *message)`
  - `efi_assert` (function, line 89) `void efi_assert(const char *expr, const char *file, unsigned line, const char *function)`
  - `log_internal` (function, line 101) `EFI_STATUS log_internal(EFI_STATUS status, LogLevel log_level, const char *format, ...)`
  - `log_wait` (function, line 126) `void log_wait(void)`
  - `__stack_chk_guard_init` (function, line 141) `void __stack_chk_guard_init(void)`
  - `__stack_chk_fail` (function, line 155) `void __stack_chk_fail(void)`
  - `__stack_chk_fail_local` (function, line 158) `void __stack_chk_fail_local(void)`
  - `abort` (function, line 165) `void abort(void)`
  - `__aeabi_idiv0` (function, line 175) `int __aeabi_idiv0(int return_value)`
  - `__aeabi_ldiv0` (function, line 179) `long long __aeabi_ldiv0(long long return_value)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 34) `DEFINE_STRING_TABLE_LOOKUP(log_level, LogLevel);`
  - `assert` (function, line 42) `assert(level >= 0 && level < _LOG_MAX);`
  - `log_error` (function, line 98) `log_error("systemd-boot: Assertion '%s' failed at %s:%u@%s, halting.", expr, file, line, function);`
  - `va_start` (function, line 116) `va_start(ap, format);`
  - `vprintf_status` (function, line 117) `vprintf_status(status, format, ap);`
  - `va_end` (function, line 118) `va_end(ap);`
- Depends on: `src/boot/efi-log.h`, `src/boot/efi-string-table.h`, `src/boot/proto/rng.h`, `src/boot/smbios.h`, `src/boot/util.h`, `src/boot/vmm.h`

## src/boot/efi-log.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogLevel` (enum, line 21)
  - `__has_attribute` (function, line 9) `__has_attribute(no_stack_protector) && \ (defined(__SSP__) || \ defined(__SSP_ALL__) || \ defined(__SSP_STRONG__) || \ defined(__SSP_EXPLICIT__)) # define STACK_PROTECTOR_RANDOM 1 __attribute__((no_st`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 33) `DECLARE_STRING_TABLE_LOOKUP(log_level, LogLevel);`
  - `log_set_max_level` (function, line 37) `int log_set_max_level(LogLevel level);`
  - `log_set_max_level_from_string` (function, line 38) `int log_set_max_level_from_string(const char *e);`
  - `log_set_max_level_from_smbios` (function, line 39) `void log_set_max_level_from_smbios(void);`
  - `freeze` (function, line 40) `_noreturn_ void freeze(void);`
  - `log_wait` (function, line 42) `void log_wait(void);`
  - `log_debug` (function, line 68) `log_debug("%ls[%zu]: %ls", prefix, size, hex);`
  - `STACK_PROTECTOR_RANDOM` (macro, line 14) `#  define STACK_PROTECTOR_RANDOM`
  - `STACK_PROTECTOR_RANDOM` (macro, line 17) `#  define STACK_PROTECTOR_RANDOM`
  - `__stack_chk_guard_init` (macro, line 18) `#  define __stack_chk_guard_init()`
  - `log_full` (macro, line 44) `#define log_full(status, log_level, format, ...)`
  - `log_debug` (macro, line 47) `#define log_debug(...)`
  - `log_info` (macro, line 49) `#define log_info(...)`
  - `log_notice` (macro, line 50) `#define log_notice(...)`
  - `log_warning` (macro, line 51) `#define log_warning(...)`
  - `log_error` (macro, line 52) `#define log_error(...)`
  - `log_emergency` (macro, line 53) `#define log_emergency(...)`
  - `log_debug_status` (macro, line 54) `#define log_debug_status(status, ...)`
  - `log_info_status` (macro, line 56) `#define log_info_status(status, ...)`
  - `log_notice_status` (macro, line 57) `#define log_notice_status(status, ...)`
  - `log_warning_status` (macro, line 58) `#define log_warning_status(status, ...)`
  - `log_error_status` (macro, line 59) `#define log_error_status(status, ...)`
  - `log_emergency_status` (macro, line 60) `#define log_emergency_status(status, ...)`
  - `log_oom` (macro, line 61) `#define log_oom()`
  - `log_hexdump` (macro, line 65) `#define log_hexdump(prefix, data, size)`
- Depends on: `src/boot/efi-string.h`, `src/boot/efi.h`, `src/boot/proto/simple-text-io.h`
- Imported by: `src/boot/boot-secret.c`, `src/boot/boot.c`, `src/boot/chid.c`, `src/boot/console.c`, `src/boot/cpio.c`, `src/boot/drivers.c`, `src/boot/efi-log.c`, `src/boot/graphics.c`, `src/boot/linux.c`, `src/boot/linux_x86.c`, `src/boot/measure.c`, `src/boot/pe.c`, `src/boot/random-seed.c`, `src/boot/secure-boot.c`, `src/boot/stub.c`, `src/boot/ubsan.c`, `src/boot/util.c`

## src/boot/efi-string-table.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `assert` (function, line 9) `assert(i >= 0 && i < (type) ELEMENTSOF(name##_table));`
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 6) `#define _DEFINE_STRING_TABLE_LOOKUP_TO_STRING(name,type,scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 12) `#define _DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(name, type, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP` (macro, line 22) `#define _DEFINE_STRING_TABLE_LOOKUP(name, type, scope)`
  - `DEFINE_STRING_TABLE_LOOKUP` (macro, line 26) `#define DEFINE_STRING_TABLE_LOOKUP(name, type)`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 28) `#define DEFINE_STRING_TABLE_LOOKUP_TO_STRING(name,type)`
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 29) `#define DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(name, type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (macro, line 30) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP(name, type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 31) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(name,type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 32) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(name, type)`
- Depends on: `src/boot/efi-string.h`, `src/fundamental/macro-fundamental.h`
- Imported by: `src/boot/boot.c`, `src/boot/efi-log.c`, `src/boot/secure-boot.c`

## src/boot/efi-string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SpecifierContext` (struct, line 590)
  - `FormatContext` (struct, line 610)
  - `this` (function, line 19) `* userspace does not allow for this (strlen8(NULL) returns 0 like strlen_ptr(NULL) for example). ...`
  - `name` (function, line 47) `type* name(type *s)`
  - `name` (function, line 59) `int name(const type *s1, const type *s2, size_t n)`
  - `name` (function, line 86) `type *name(type * restrict dest, const type * restrict src)`
  - `name` (function, line 108) `type *name(const type *s, type c)`
  - `name` (function, line 125) `type *name(const type *s, size_t n)`
  - `utf8_to_unichar` (function, line 142) `static unsigned utf8_to_unichar(const char *utf8, size_t n, char32_t *c)`
  - `xstrn8_to_16` (function, line 192) `char16_t *xstrn8_to_16(const char *str8, size_t n)`
  - `xstrn16_to_ascii` (function, line 219) `char *xstrn16_to_ascii(const char16_t *str16, size_t n)`
  - `startswith8` (function, line 243) `char* startswith8(const char *s, const char *prefix)`
  - `efi_fnmatch_prefix` (function, line 258) `static bool efi_fnmatch_prefix(const char16_t *p, const char16_t *h, const char16_t **ret_p, cons...`
  - `efi_fnmatch` (function, line 351) `bool efi_fnmatch(const char16_t *pattern, const char16_t *haystack)`
  - `name` (function, line 392) `bool name(const type *s, uint64_t *ret_u, const type **ret_tail)`
  - `parse_boolean` (function, line 422) `bool parse_boolean(const char *v, bool *ret)`
  - `line_get_key_value` (function, line 443) `char* line_get_key_value(char *s, const char *sep, size_t *pos, char **ret_key, char **ret_value)`
  - `hexdump` (function, line 511) `char16_t *hexdump(const void *data, size_t size)`
  - `status_to_string` (function, line 581) `static const char *status_to_string(EFI_STATUS status)`
  - `grow_buf` (function, line 621) `static void grow_buf(FormatContext *ctx, size_t need)`
  - `push_padding` (function, line 641) `static void push_padding(FormatContext *ctx, char pad, size_t len)`
  - `push_str` (function, line 649) `static bool push_str(FormatContext *ctx, SpecifierContext *sp)`
  - `push_num` (function, line 677) `static bool push_num(FormatContext *ctx, SpecifierContext *sp, uint64_t u)`
  - `handle_format_specifier` (function, line 747) `static bool handle_format_specifier(FormatContext *ctx, SpecifierContext *sp)`
  - `output_string_safe` (function, line 922) `static void output_string_safe(EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *this, const char16_t *s)`
  - `printf_status` (function, line 1023) `void printf_status(EFI_STATUS status, const char *format, ...)`
  - `vprintf_status` (function, line 1030) `void vprintf_status(EFI_STATUS status, const char *format, va_list ap)`
  - `xasprintf_status` (function, line 1034) `char16_t *xasprintf_status(EFI_STATUS status, const char *format, ...)`
  - `xvasprintf_status` (function, line 1042) `char16_t *xvasprintf_status(EFI_STATUS status, const char *format, va_list ap)`
  - `memchr` (function, line 1067) `void *memchr(const void *p, int c, size_t n)`
  - `memcmp` (function, line 1079) `int memcmp(const void *p1, const void *p2, size_t n)`
  - `memcpy` (function, line 1099) `void *memcpy(void * restrict dest, const void * restrict src, size_t n)`
  - `memset` (function, line 1126) `void *memset(void *p, int c, size_t n)`
  - `strspn16` (function, line 1148) `size_t strspn16(const char16_t *p, const char16_t *good)`
  - `strcspn16` (function, line 1160) `size_t strcspn16(const char16_t *p, const char16_t *bad)`
  - `DEFINE_STRNLEN` (function, line 36) `DEFINE_STRNLEN(char, strnlen8);`
  - `typeof` (function, line 42) `typeof(c) _c = (c);`
  - `DEFINE_STRTOLOWER` (function, line 54) `DEFINE_STRTOLOWER(char, strtolower8);`
  - `DEFINE_STRNCASECMP` (function, line 79) `DEFINE_STRNCASECMP(char, strncmp8, false);`
  - `DEFINE_STRCPY` (function, line 103) `DEFINE_STRCPY(char, strcpy8);`
  - `DEFINE_STRCHR` (function, line 120) `DEFINE_STRCHR(char, strchr8);`
  - `DEFINE_STRNDUP` (function, line 139) `DEFINE_STRNDUP(char, xstrndup8, strnlen8);`
  - `assert` (function, line 146) `assert(utf8);`
  - `TAKE_PTR` (function, line 241) `return TAKE_PTR(str8);`
  - `DEFINE_PARSE_NUMBER` (function, line 419) `DEFINE_PARSE_NUMBER(char, parse_number8);`
  - `assert_se` (function, line 624) `assert_se(INC_SAFE(&need, ctx->n));`
  - `free` (function, line 637) `free(ctx->dyn_buf);`
  - `assert_cc` (function, line 755) `assert_cc(sizeof(int) == 4);`
  - `assert_not_reached` (function, line 915) `default: assert_not_reached();`
  - `set_attribute_safe` (function, line 938) `set_attribute_safe(saved_attribute);`
  - `va_copy` (function, line 976) `va_copy(ctx.ap, ap);`
  - `va_end` (function, line 1002) `va_end(ctx.ap);`
  - `mfree` (function, line 1020) `return mfree(ctx.dyn_buf);`
  - `va_start` (function, line 1026) `va_start(ap, format);`
  - `printf_internal` (function, line 1027) `printf_internal(status, format, ap, false);`
  - `xnew` (macro, line 13) `#  define xnew(t, n)`
  - `xmalloc` (macro, line 14) `#  define xmalloc(n)`
  - `DEFINE_STRNLEN` (macro, line 22) `#define DEFINE_STRNLEN(type, name)`
  - `TOLOWER` (macro, line 39) `#define TOLOWER(c)`
  - `DEFINE_STRTOLOWER` (macro, line 45) `#define DEFINE_STRTOLOWER(type, name)`
  - `DEFINE_STRNCASECMP` (macro, line 57) `#define DEFINE_STRNCASECMP(type, name, tolower)`
  - `DEFINE_STRCPY` (macro, line 84) `#define DEFINE_STRCPY(type, name)`
  - `DEFINE_STRCHR` (macro, line 106) `#define DEFINE_STRCHR(type, name)`
  - `DEFINE_STRNDUP` (macro, line 123) `#define DEFINE_STRNDUP(type, name, len_func)`
  - `DEFINE_PARSE_NUMBER` (macro, line 390) `#define DEFINE_PARSE_NUMBER(type, name)`
  - `NOERR` (macro, line 541) `#define NOERR(err)`
  - `NULLSTR` (macro, line 742) `#  define NULLSTR`
  - `wcsnlen` (macro, line 743) `#  define wcsnlen`
  - `NULLSTR` (macro, line 745) `#  define NULLSTR`
  - `memchr` (macro, line 1062) `#  define memchr`
  - `memcmp` (macro, line 1063) `#  define memcmp`
  - `memcpy` (macro, line 1064) `#  define memcpy`
  - `memset` (macro, line 1065) `#  define memset`
- Depends on: `src/basic/alloc-util.h`, `src/boot/efi-string.h`, `src/boot/proto/simple-text-io.h`, `src/boot/util.h`, `src/fundamental/string-util-fundamental.h`, `src/include/musl/stdlib.h`

## src/boot/efi-string.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strlen8` (function, line 8) `static inline size_t strlen8(const char *s)`
  - `strlen16` (function, line 12) `static inline size_t strlen16(const char16_t *s)`
  - `strsize8` (function, line 16) `static inline size_t strsize8(const char *s)`
  - `strsize16` (function, line 20) `static inline size_t strsize16(const char16_t *s)`
  - `strcmp8` (function, line 32) `static inline int strcmp8(const char *s1, const char *s2)`
  - `strcmp16` (function, line 36) `static inline int strcmp16(const char16_t *s1, const char16_t *s2)`
  - `strcasecmp8` (function, line 40) `static inline int strcasecmp8(const char *s1, const char *s2)`
  - `strcasecmp16` (function, line 44) `static inline int strcasecmp16(const char16_t *s1, const char16_t *s2)`
  - `strneq8` (function, line 48) `static inline bool strneq8(const char *s1, const char *s2, size_t n)`
  - `strneq16` (function, line 52) `static inline bool strneq16(const char16_t *s1, const char16_t *s2, size_t n)`
  - `streq8` (function, line 56) `static inline bool streq8(const char *s1, const char *s2)`
  - `streq16` (function, line 60) `static inline bool streq16(const char16_t *s1, const char16_t *s2)`
  - `strncaseeq8` (function, line 64) `static inline int strncaseeq8(const char *s1, const char *s2, size_t n)`
  - `strncaseeq16` (function, line 68) `static inline int strncaseeq16(const char16_t *s1, const char16_t *s2, size_t n)`
  - `strcaseeq8` (function, line 72) `static inline bool strcaseeq8(const char *s1, const char *s2)`
  - `strcaseeq16` (function, line 76) `static inline bool strcaseeq16(const char16_t *s1, const char16_t *s2)`
  - `xstrdup8` (function, line 89) `static inline char* xstrdup8(const char *s)`
  - `xstrdup16` (function, line 93) `static inline char16_t *xstrdup16(const char16_t *s)`
  - `xstr8_to_16` (function, line 99) `static inline char16_t *xstr8_to_16(const char *str8)`
  - `xstr16_to_ascii` (function, line 104) `static inline char *xstr16_to_ascii(const char16_t *str16)`
  - `mempcpy` (function, line 173) `static inline void *mempcpy(void * restrict dest, const void * restrict src, size_t n)`
  - `strnlen8` (function, line 5) `size_t strnlen8(const char *s, size_t n);`
  - `strnlen16` (function, line 7) `size_t strnlen16(const char16_t *s, size_t n);`
  - `strtolower8` (function, line 24) `char* strtolower8(char *s);`
  - `strtolower16` (function, line 26) `char16_t* strtolower16(char16_t *s);`
  - `strncmp8` (function, line 27) `int strncmp8(const char *s1, const char *s2, size_t n);`
  - `strncmp16` (function, line 29) `int strncmp16(const char16_t *s1, const char16_t *s2, size_t n);`
  - `strncasecmp8` (function, line 30) `int strncasecmp8(const char *s1, const char *s2, size_t n);`
  - `strncasecmp16` (function, line 31) `int strncasecmp16(const char16_t *s1, const char16_t *s2, size_t n);`
  - `strcpy8` (function, line 80) `char* strcpy8(char * restrict dest, const char * restrict src);`
  - `strcpy16` (function, line 82) `char16_t *strcpy16(char16_t * restrict dest, const char16_t * restrict src);`
  - `strchr8` (function, line 83) `char* strchr8(const char *s, char c);`
  - `strchr16` (function, line 85) `char16_t *strchr16(const char16_t *s, char16_t c);`
  - `xstrndup8` (function, line 86) `char* xstrndup8(const char *s, size_t n);`
  - `xstrndup16` (function, line 88) `char16_t *xstrndup16(const char16_t *s, size_t n);`
  - `xstrn8_to_16` (function, line 97) `char16_t *xstrn8_to_16(const char *str8, size_t n);`
  - `xstrn16_to_ascii` (function, line 102) `char *xstrn16_to_ascii(const char16_t *str16, size_t n);`
  - `startswith8` (function, line 107) `char* startswith8(const char *s, const char *prefix);`
  - `strspn16` (function, line 109) `size_t strspn16(const char16_t *p, const char16_t *good);`
  - `strcspn16` (function, line 111) `size_t strcspn16(const char16_t *p, const char16_t *bad);`
  - `efi_fnmatch` (function, line 112) `bool efi_fnmatch(const char16_t *pattern, const char16_t *haystack);`
  - `parse_number8` (function, line 114) `bool parse_number8(const char *s, uint64_t *ret_u, const char **ret_tail);`
  - `parse_number16` (function, line 116) `bool parse_number16(const char16_t *s, uint64_t *ret_u, const char16_t **ret_tail);`
  - `parse_boolean` (function, line 117) `bool parse_boolean(const char *v, bool *ret);`
  - `line_get_key_value` (function, line 119) `char* line_get_key_value(char *s, const char *sep, size_t *pos, char **ret_key, char **ret_value);`
  - `hexdump` (function, line 121) `char16_t *hexdump(const void *data, size_t size);`
  - `_gnu_printf_` (function, line 129) `_gnu_printf_(2, 3) void printf_status(EFI_STATUS status, const char *format, ...);`
  - `memcpy` (function, line 177) `memcpy(dest, src, n);`
  - `efi_memchr` (function, line 183) `void *efi_memchr(const void *p, int c, size_t n);`
  - `efi_memcmp` (function, line 184) `int efi_memcmp(const void *p1, const void *p2, size_t n);`
  - `efi_memcpy` (function, line 185) `void *efi_memcpy(void * restrict dest, const void * restrict src, size_t n);`
  - `efi_memset` (function, line 186) `void *efi_memset(void *p, int c, size_t n);`
  - `_gnu_printf_` (macro, line 125) `#  define _gnu_printf_(a, b)`
  - `_gnu_printf_` (macro, line 127) `#  define _gnu_printf_(a, b)`
  - `printf` (macro, line 136) `#  define printf(...)`
  - `xasprintf` (macro, line 137) `#  define xasprintf(...)`
  - `PRI64_PREFIX` (macro, line 143) `#    define PRI64_PREFIX`
  - `PRI64_PREFIX` (macro, line 145) `#    define PRI64_PREFIX`
  - `PRI64_PREFIX` (macro, line 147) `#    define PRI64_PREFIX`
  - `PRIi32` (macro, line 151) `#  define PRIi32`
  - `PRIu32` (macro, line 153) `#  define PRIu32`
  - `PRIx32` (macro, line 154) `#  define PRIx32`
  - `PRIX32` (macro, line 155) `#  define PRIX32`
  - `PRIiPTR` (macro, line 156) `#  define PRIiPTR`
  - `PRIuPTR` (macro, line 157) `#  define PRIuPTR`
  - `PRIxPTR` (macro, line 158) `#  define PRIxPTR`
  - `PRIXPTR` (macro, line 159) `#  define PRIXPTR`
  - `PRIi64` (macro, line 160) `#  define PRIi64`
  - `PRIu64` (macro, line 161) `#  define PRIu64`
  - `PRIx64` (macro, line 162) `#  define PRIx64`
  - `PRIX64` (macro, line 163) `#  define PRIX64`
  - `memchr` (macro, line 169) `#  define memchr`
  - `memcmp` (macro, line 170) `#  define memcmp`
  - `memcpy` (macro, line 171) `#  define memcpy`
  - `memset` (macro, line 172) `#  define memset`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/bcd.c`, `src/boot/chid.c`, `src/boot/device-path-util.c`, `src/boot/efi-efivars.c`, `src/boot/efi-firmware.c`, `src/boot/efi-log.h`, `src/boot/efi-string-table.h`, `src/boot/efi-string.c`, `src/boot/fuzz-efi-osrel.c`, `src/boot/fuzz-efi-printf.c`, `src/boot/fuzz-efi-string.c`, `src/boot/secure-boot.c`, `src/boot/smbios.c`, `src/boot/test-chid-match.c`, `src/boot/test-efi-string.c`, `src/boot/url-discovery.c`, `src/boot/util.c`, `src/boot/vmm.c`, `src/fundamental/chid-fundamental.c`, `src/fundamental/edid-fundamental.h`, `src/fundamental/memory-util-fundamental.h`, `src/fundamental/sha1-fundamental.c`, `src/fundamental/sha256-fundamental.c`, `src/fundamental/string-util-fundamental.h`

## src/boot/efi.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec` (struct, line 54)
  - `EFI_TIME_CAPABILITIES` (struct, line 241)
  - `EFI_TABLE_HEADER` (struct, line 247)
  - `EFI_BOOT_SERVICES` (struct, line 255)
  - `EFI_RUNTIME_SERVICES` (struct, line 394)
  - `EFI_SYSTEM_RESOURCE_ENTRY` (struct, line 447)
  - `EFI_SYSTEM_RESOURCE_TABLE` (struct, line 457)
  - `wchar_t` (type_alias, line 20) `typedef __WCHAR_TYPE__ wchar_t;`
  - `char16_t` (type_alias, line 21) `typedef __CHAR16_TYPE__ char16_t;`
  - `char32_t` (type_alias, line 22) `typedef __CHAR32_TYPE__ char32_t;`
  - `EFI_STATUS` (type_alias, line 57) `typedef size_t EFI_STATUS;`
  - `ssize_t` (type_alias, line 58) `typedef intptr_t ssize_t;`
  - `EFI_HANDLE` (type_alias, line 59) `typedef void* EFI_HANDLE;`
  - `EFI_EVENT` (type_alias, line 61) `typedef void* EFI_EVENT;`
  - `EFI_TPL` (type_alias, line 62) `typedef size_t EFI_TPL;`
  - `EFI_LBA` (type_alias, line 63) `typedef uint64_t EFI_LBA;`
  - `EFI_PHYSICAL_ADDRESS` (type_alias, line 64) `typedef uint64_t EFI_PHYSICAL_ADDRESS;`
  - `EFI_FILE` (type_alias, line 189) `typedef struct EFI_FILE_PROTOCOL EFI_FILE;`
  - `EFI_DEVICE_PATH` (type_alias, line 190) `typedef struct EFI_DEVICE_PATH_PROTOCOL EFI_DEVICE_PATH;`
  - `EFI_SIMPLE_TEXT_INPUT_PROTOCOL` (type_alias, line 191) `typedef struct EFI_SIMPLE_TEXT_INPUT_PROTOCOL EFI_SIMPLE_TEXT_INPUT_PROTOCOL;`
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` (type_alias, line 193) `typedef struct EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL;`
  - `EFI_STATUS` (function, line 259) `EFI_STATUS (EFIAPI *AllocatePages)( EFI_ALLOCATE_TYPE Type, EFI_MEMORY_TYPE MemoryType, size_t Pages, EFI_PHYSICAL_ADDRESS *Memory);`
  - `void` (function, line 383) `void (EFIAPI *CopyMem)( void *Destination, void *Source, size_t Length);`
  - `ST` (variable, line 463) `extern EFI_SYSTEM_TABLE *ST;`
  - `BS` (variable, line 465) `extern EFI_BOOT_SERVICES *BS;`
  - `RT` (variable, line 466) `extern EFI_RUNTIME_SERVICES *RT;`
  - `EFIAPI` (macro, line 67) `#  define EFIAPI`
  - `EFIAPI` (macro, line 69) `#  define EFIAPI`
  - `EFI_ERROR_MASK` (macro, line 73) `#  define EFI_ERROR_MASK`
  - `EFI_ERROR_MASK` (macro, line 75) `#  define EFI_ERROR_MASK`
  - `EFI_STATUS_IS_ERROR` (macro, line 79) `#define EFI_STATUS_IS_ERROR(s)`
  - `EFIWARN` (macro, line 81) `#define EFIWARN(s)`
  - `EFIERR` (macro, line 83) `#define EFIERR(s)`
  - `EFI_SUCCESS` (macro, line 84) `#define EFI_SUCCESS`
  - `EFI_WARN_UNKNOWN_GLYPH` (macro, line 86) `#define EFI_WARN_UNKNOWN_GLYPH`
  - `EFI_WARN_DELETE_FAILURE` (macro, line 87) `#define EFI_WARN_DELETE_FAILURE`
  - `EFI_WARN_WRITE_FAILURE` (macro, line 88) `#define EFI_WARN_WRITE_FAILURE`
  - `EFI_WARN_BUFFER_TOO_SMALL` (macro, line 89) `#define EFI_WARN_BUFFER_TOO_SMALL`
  - `EFI_WARN_STALE_DATA` (macro, line 90) `#define EFI_WARN_STALE_DATA`
  - `EFI_WARN_FILE_SYSTEM` (macro, line 91) `#define EFI_WARN_FILE_SYSTEM`
  - `EFI_WARN_RESET_REQUIRED` (macro, line 92) `#define EFI_WARN_RESET_REQUIRED`
  - `EFI_LOAD_ERROR` (macro, line 93) `#define EFI_LOAD_ERROR`
  - `EFI_INVALID_PARAMETER` (macro, line 95) `#define EFI_INVALID_PARAMETER`
  - `EFI_UNSUPPORTED` (macro, line 96) `#define EFI_UNSUPPORTED`
  - `EFI_BAD_BUFFER_SIZE` (macro, line 97) `#define EFI_BAD_BUFFER_SIZE`
  - `EFI_BUFFER_TOO_SMALL` (macro, line 98) `#define EFI_BUFFER_TOO_SMALL`
  - `EFI_NOT_READY` (macro, line 99) `#define EFI_NOT_READY`
  - `EFI_DEVICE_ERROR` (macro, line 100) `#define EFI_DEVICE_ERROR`
  - `EFI_WRITE_PROTECTED` (macro, line 101) `#define EFI_WRITE_PROTECTED`
  - `EFI_OUT_OF_RESOURCES` (macro, line 102) `#define EFI_OUT_OF_RESOURCES`
  - `EFI_VOLUME_CORRUPTED` (macro, line 103) `#define EFI_VOLUME_CORRUPTED`
  - `EFI_VOLUME_FULL` (macro, line 104) `#define EFI_VOLUME_FULL`
  - `EFI_NO_MEDIA` (macro, line 105) `#define EFI_NO_MEDIA`
  - `EFI_MEDIA_CHANGED` (macro, line 106) `#define EFI_MEDIA_CHANGED`
  - `EFI_NOT_FOUND` (macro, line 107) `#define EFI_NOT_FOUND`
  - `EFI_ACCESS_DENIED` (macro, line 108) `#define EFI_ACCESS_DENIED`
  - `EFI_NO_RESPONSE` (macro, line 109) `#define EFI_NO_RESPONSE`
  - `EFI_NO_MAPPING` (macro, line 110) `#define EFI_NO_MAPPING`
  - `EFI_TIMEOUT` (macro, line 111) `#define EFI_TIMEOUT`
  - `EFI_NOT_STARTED` (macro, line 112) `#define EFI_NOT_STARTED`
  - `EFI_ALREADY_STARTED` (macro, line 113) `#define EFI_ALREADY_STARTED`
  - `EFI_ABORTED` (macro, line 114) `#define EFI_ABORTED`
  - `EFI_ICMP_ERROR` (macro, line 115) `#define EFI_ICMP_ERROR`
  - `EFI_TFTP_ERROR` (macro, line 116) `#define EFI_TFTP_ERROR`
  - `EFI_PROTOCOL_ERROR` (macro, line 117) `#define EFI_PROTOCOL_ERROR`
  - `EFI_INCOMPATIBLE_VERSION` (macro, line 118) `#define EFI_INCOMPATIBLE_VERSION`
  - `EFI_SECURITY_VIOLATION` (macro, line 119) `#define EFI_SECURITY_VIOLATION`
  - `EFI_CRC_ERROR` (macro, line 120) `#define EFI_CRC_ERROR`
  - `EFI_END_OF_MEDIA` (macro, line 121) `#define EFI_END_OF_MEDIA`
  - `EFI_ERROR_RESERVED_29` (macro, line 122) `#define EFI_ERROR_RESERVED_29`
  - `EFI_ERROR_RESERVED_30` (macro, line 123) `#define EFI_ERROR_RESERVED_30`
  - `EFI_END_OF_FILE` (macro, line 124) `#define EFI_END_OF_FILE`
  - `EFI_INVALID_LANGUAGE` (macro, line 125) `#define EFI_INVALID_LANGUAGE`
  - `EFI_COMPROMISED_DATA` (macro, line 126) `#define EFI_COMPROMISED_DATA`
  - `EFI_IP_ADDRESS_CONFLICT` (macro, line 127) `#define EFI_IP_ADDRESS_CONFLICT`
  - `EFI_HTTP_ERROR` (macro, line 128) `#define EFI_HTTP_ERROR`
  - `EFI_GLOBAL_VARIABLE_GUID` (macro, line 132) `#define EFI_GLOBAL_VARIABLE_GUID`
  - `EFI_FILE_INFO_GUID` (macro, line 133) `#define EFI_FILE_INFO_GUID`
  - `EFI_CUSTOM_MODE_ENABLE_GUID` (macro, line 134) `#define EFI_CUSTOM_MODE_ENABLE_GUID`
  - `EFI_SYSTEM_RESOURCE_TABLE_GUID` (macro, line 137) `#define EFI_SYSTEM_RESOURCE_TABLE_GUID`
  - `ESRT_FW_TYPE_UNKNOWN` (macro, line 141) `#define ESRT_FW_TYPE_UNKNOWN`
  - `ESRT_FW_TYPE_SYSTEMFIRMWARE` (macro, line 142) `#define ESRT_FW_TYPE_SYSTEMFIRMWARE`
  - `ESRT_FW_TYPE_DEVICEFIRMWARE` (macro, line 143) `#define ESRT_FW_TYPE_DEVICEFIRMWARE`
  - `ESRT_FW_TYPE_UEFIDRIVER` (macro, line 144) `#define ESRT_FW_TYPE_UEFIDRIVER`
  - `LAST_ATTEMPT_STATUS_SUCCESS` (macro, line 145) `#define LAST_ATTEMPT_STATUS_SUCCESS`
  - `EVT_TIMER` (macro, line 147) `#define EVT_TIMER`
  - `EVT_RUNTIME` (macro, line 149) `#define EVT_RUNTIME`
  - `EVT_NOTIFY_WAIT` (macro, line 150) `#define EVT_NOTIFY_WAIT`
  - `EVT_NOTIFY_SIGNAL` (macro, line 151) `#define EVT_NOTIFY_SIGNAL`
  - `EVT_SIGNAL_EXIT_BOOT_SERVICES` (macro, line 152) `#define EVT_SIGNAL_EXIT_BOOT_SERVICES`
  - `EVT_SIGNAL_VIRTUAL_ADDRESS_CHANGE` (macro, line 153) `#define EVT_SIGNAL_VIRTUAL_ADDRESS_CHANGE`
  - `EFI_OPEN_PROTOCOL_BY_HANDLE_PROTOCOL` (macro, line 154) `#define EFI_OPEN_PROTOCOL_BY_HANDLE_PROTOCOL`
  - `EFI_OPEN_PROTOCOL_GET_PROTOCOL` (macro, line 156) `#define EFI_OPEN_PROTOCOL_GET_PROTOCOL`
  - `EFI_OPEN_PROTOCOL_TEST_PROTOCOL` (macro, line 157) `#define EFI_OPEN_PROTOCOL_TEST_PROTOCOL`
  - `EFI_OPEN_PROTOCOL_BY_CHILD_CONTROLLER` (macro, line 158) `#define EFI_OPEN_PROTOCOL_BY_CHILD_CONTROLLER`
  - `EFI_OPEN_PROTOCOL_BY_DRIVER` (macro, line 159) `#define EFI_OPEN_PROTOCOL_BY_DRIVER`
  - `EFI_OPEN_PROTOCOL_EXCLUSIVE` (macro, line 160) `#define EFI_OPEN_PROTOCOL_EXCLUSIVE`
  - `EFI_VARIABLE_NON_VOLATILE` (macro, line 161) `#define EFI_VARIABLE_NON_VOLATILE`
  - `EFI_VARIABLE_BOOTSERVICE_ACCESS` (macro, line 163) `#define EFI_VARIABLE_BOOTSERVICE_ACCESS`
  - `EFI_VARIABLE_RUNTIME_ACCESS` (macro, line 164) `#define EFI_VARIABLE_RUNTIME_ACCESS`
  - `EFI_VARIABLE_HARDWARE_ERROR_RECORD` (macro, line 165) `#define EFI_VARIABLE_HARDWARE_ERROR_RECORD`
  - `EFI_VARIABLE_AUTHENTICATED_WRITE_ACCESS` (macro, line 166) `#define EFI_VARIABLE_AUTHENTICATED_WRITE_ACCESS`
  - `EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS` (macro, line 167) `#define EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS`
  - `EFI_VARIABLE_APPEND_WRITE` (macro, line 168) `#define EFI_VARIABLE_APPEND_WRITE`
  - `EFI_VARIABLE_ENHANCED_AUTHENTICATED_ACCESS` (macro, line 169) `#define EFI_VARIABLE_ENHANCED_AUTHENTICATED_ACCESS`
  - `EFI_TIME_ADJUST_DAYLIGHT` (macro, line 170) `#define EFI_TIME_ADJUST_DAYLIGHT`
  - `EFI_TIME_IN_DAYLIGHT` (macro, line 172) `#define EFI_TIME_IN_DAYLIGHT`
  - `EFI_UNSPECIFIED_TIMEZONE` (macro, line 173) `#define EFI_UNSPECIFIED_TIMEZONE`
  - `EFI_OS_INDICATIONS_BOOT_TO_FW_UI` (macro, line 174) `#define EFI_OS_INDICATIONS_BOOT_TO_FW_UI`
  - `EFI_OS_INDICATIONS_TIMESTAMP_REVOCATION` (macro, line 176) `#define EFI_OS_INDICATIONS_TIMESTAMP_REVOCATION`
  - `EFI_OS_INDICATIONS_FILE_CAPSULE_DELIVERY_SUPPORTED` (macro, line 177) `#define EFI_OS_INDICATIONS_FILE_CAPSULE_DELIVERY_SUPPORTED`
  - `EFI_OS_INDICATIONS_FMP_CAPSULE_SUPPORTED` (macro, line 178) `#define EFI_OS_INDICATIONS_FMP_CAPSULE_SUPPORTED`
  - `EFI_OS_INDICATIONS_CAPSULE_RESULT_VAR_SUPPORTED` (macro, line 179) `#define EFI_OS_INDICATIONS_CAPSULE_RESULT_VAR_SUPPORTED`
  - `EFI_OS_INDICATIONS_START_OS_RECOVERY` (macro, line 180) `#define EFI_OS_INDICATIONS_START_OS_RECOVERY`
  - `EFI_OS_INDICATIONS_START_PLATFORM_RECOVERY` (macro, line 181) `#define EFI_OS_INDICATIONS_START_PLATFORM_RECOVERY`
  - `EFI_OS_INDICATIONS_JSON_CONFIG_DATA_REFRESH` (macro, line 182) `#define EFI_OS_INDICATIONS_JSON_CONFIG_DATA_REFRESH`
  - `EFI_PAGE_SIZE` (macro, line 183) `#define EFI_PAGE_SIZE`
  - `EFI_SIZE_TO_PAGES` (macro, line 185) `#define EFI_SIZE_TO_PAGES(s)`
- Depends on: `src/fundamental/assert-fundamental.h`, `src/fundamental/cleanup-fundamental.h`, `src/fundamental/efi-fundamental.h`, `src/fundamental/macro-fundamental.h`, `src/fundamental/string-table-fundamental.h`, `src/include/uapi/linux/limits.h`, `src/include/uapi/linux/stddef.h`
- Imported by: `src/boot/addon.c`, `src/boot/bcd.h`, `src/boot/boot-secret.h`, `src/boot/chid.h`, `src/boot/console.h`, `src/boot/cpio.h`, `src/boot/device-path-util.h`, `src/boot/devicetree.h`, `src/boot/drivers.h`, `src/boot/edid.h`, `src/boot/efi-efivars.h`, `src/boot/efi-firmware.h`, `src/boot/efi-log.h`, `src/boot/efi-string.h`, `src/boot/graphics.h`, `src/boot/initrd.h`, `src/boot/line-edit.h`, `src/boot/linux.h`, `src/boot/measure.h`, `src/boot/part-discovery.h`, `src/boot/pe.h`, `src/boot/proto/block-io.h`, `src/boot/proto/cc-measurement.h`, `src/boot/proto/console-control.h`, `src/boot/proto/device-path.h`, `src/boot/proto/dt-fixup.h`, `src/boot/proto/edid-discovered.h`, `src/boot/proto/file-io.h`, `src/boot/proto/graphics-output.h`, `src/boot/proto/load-file.h`, `src/boot/proto/loaded-image.h`, `src/boot/proto/memory-attribute.h`, `src/boot/proto/rng.h`, `src/boot/proto/security-arch.h`, `src/boot/proto/shell-parameters.h`, `src/boot/proto/simple-text-io.h`, `src/boot/proto/tcg.h`, `src/boot/random-seed.h`, `src/boot/secure-boot.h`, `src/boot/shim.h`, `src/boot/smbios.h`, `src/boot/splash.h`, `src/boot/sysfail.h`, `src/boot/ticks.h`, `src/boot/url-discovery.h`, `src/boot/util.h`, `src/boot/vmm.h`, `src/fundamental/chid-fundamental.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/export-vars.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `export_common_variables` (function, line 10) `void export_common_variables(EFI_LOADED_IMAGE_PROTOCOL *loaded_image)`
  - `assert` (function, line 12) `assert(loaded_image);`
  - `efivar_set_str16` (function, line 46) `efivar_set_str16(MAKE_GUID_PTR(LOADER), u"LoaderFirmwareInfo", s, 0);`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-efivars.h`, `src/boot/export-vars.h`, `src/boot/measure.h`, `src/boot/part-discovery.h`, `src/boot/url-discovery.h`, `src/boot/util.h`

## src/boot/export-vars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `export_common_variables` (function, line 5) `void export_common_variables(EFI_LOADED_IMAGE_PROTOCOL *loaded_image);`
- Depends on: `src/boot/proto/loaded-image.h`
- Imported by: `src/boot/boot.c`, `src/boot/export-vars.c`, `src/boot/stub.c`

## src/boot/fuzz-bcd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 14) `fuzz_setup_logging();`
  - `assert_se` (function, line 18) `assert_se(p);`
  - `DO_NOT_OPTIMIZE` (function, line 22) `DO_NOT_OPTIMIZE(title && char16_strlen(title));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/utf8.h`, `src/boot/bcd.h`, `src/fuzz/fuzz.h`

## src/boot/fuzz-efi-osrel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 14) `fuzz_setup_logging();`
  - `assert_se` (function, line 18) `assert_se(p);`
  - `SEP_LEN` (macro, line 6) `#define SEP_LEN`
- Depends on: `src/basic/alloc-util.h`, `src/boot/efi-string.h`, `src/fuzz/fuzz.h`

## src/boot/fuzz-efi-printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Input` (struct, line 7)
  - `LLVMFuzzerTestOneInput` (function, line 36) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `DO_NOT_OPTIMIZE` (function, line 34) `DO_NOT_OPTIMIZE(_ret);`
  - `fuzz_setup_logging` (function, line 43) `fuzz_setup_logging();`
  - `PRINTF_ONE` (function, line 45) `PRINTF_ONE(i->status, "%*.*s", i->field_width, (int) len, i->str);`
  - `PRINTF_ONE` (macro, line 30) `#define PRINTF_ONE(...)`
- Depends on: `src/basic/alloc-util.h`, `src/boot/efi-string.h`, `src/fuzz/fuzz.h`

## src/boot/fuzz-efi-string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memdup_str16` (function, line 6) `static char16_t *memdup_str16(const uint8_t *data, size_t size)`
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `DO_NOT_OPTIMIZE` (function, line 31) `DO_NOT_OPTIMIZE(parse_number8(str8, &(uint64_t)`
  - `DO_NOT_OPTIMIZE` (function, line 35) `DO_NOT_OPTIMIZE(parse_number16(str16, &(uint64_t)`
  - `assert_se` (function, line 9) `assert_se(ret);`
  - `fuzz_setup_logging` (function, line 17) `fuzz_setup_logging();`
  - `memcpy` (function, line 21) `memcpy(&len, data, sizeof(len));`
- Depends on: `src/basic/alloc-util.h`, `src/boot/efi-string.h`, `src/fuzz/fuzz.h`

## src/boot/generate-hwids-section.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Depends on: `src/ukify/ukify.py`

## src/boot/graphics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `graphics_mode` (function, line 11) `EFI_STATUS graphics_mode(bool on)`
  - `log_wait` (function, line 33) `log_wait();`
- Depends on: `src/boot/efi-log.h`, `src/boot/graphics.h`, `src/boot/proto/console-control.h`, `src/boot/proto/simple-text-io.h`

## src/boot/graphics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `graphics_mode` (function, line 9) `EFI_STATUS graphics_mode(bool on);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/graphics.c`, `src/boot/splash.c`, `src/boot/stub.c`

## src/boot/initrd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `initrd_loader` (struct, line 13)
  - `initrd_load_file` (function, line 39) `static EFIAPI EFI_STATUS initrd_load_file(
                EFI_LOAD_FILE_PROTOCOL *this,
        ...`
  - `initrd_register` (function, line 67) `EFI_STATUS initrd_register(
                const struct iovec *initrd,
                EFI_HANDL...`
  - `initrd_unregister` (function, line 110) `EFI_STATUS initrd_unregister(EFI_HANDLE initrd_handle)`
  - `memcpy` (function, line 62) `memcpy(buffer, loader->data.iov_base, loader->data.iov_len);`
  - `assert` (function, line 76) `assert(ret_initrd_handle);`
  - `free` (function, line 133) `free(loader);`
  - `LINUX_INITRD_MEDIA_GUID` (macro, line 8) `#define LINUX_INITRD_MEDIA_GUID`
- Depends on: `src/boot/initrd.h`, `src/boot/proto/device-path.h`, `src/boot/proto/load-file.h`, `src/boot/util.h`, `src/fundamental/iovec-util-fundamental.h`

## src/boot/initrd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cleanup_initrd` (function, line 11) `static inline void cleanup_initrd(EFI_HANDLE *initrd_handle)`
  - `initrd_register` (function, line 5) `EFI_STATUS initrd_register( const struct iovec *initrd, EFI_HANDLE *ret_initrd_handle);`
  - `initrd_unregister` (function, line 9) `EFI_STATUS initrd_unregister(EFI_HANDLE initrd_handle);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/initrd.c`, `src/boot/linux.c`

## src/boot/line-edit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cursor_left` (function, line 7) `static void cursor_left(size_t *cursor, size_t *first)`
  - `cursor_right` (function, line 17) `static void cursor_right(size_t *cursor, size_t *first, size_t x_max, size_t len)`
  - `line_edit` (function, line 27) `bool line_edit(char16_t **line_in, size_t x_max, size_t y_pos)`
  - `KEYPRESS` (function, line 108) `case KEYPRESS(0, SCAN_UP, 0):
                case KEYPRESS(EFI_ALT_PRESSED, 0, 'b'):
           ...`
  - `KEYPRESS` (function, line 199) `case KEYPRESS(0, 0, '\n'):
                case KEYPRESS(0, 0, '\r'):
                case KEYPRE...`
  - `assert` (function, line 9) `assert(cursor);`
  - `strcpy16` (function, line 40) `strcpy16(line, strempty(*line_in));`
  - `memcpy` (function, line 48) `memcpy(print, line + first, j * sizeof(char16_t));`
  - `print_at` (function, line 56) `print_at(1, y_pos, COLOR_EDIT, print);`
  - `free` (function, line 205) `free(*line_in);`
- Depends on: `src/boot/console.h`, `src/boot/line-edit.h`, `src/boot/util.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/line-edit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `line_edit` (function, line 5) `bool line_edit(char16_t **line_in, size_t x_max, size_t y_pos);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/line-edit.c`

## src/boot/linux.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ValidationContext` (struct, line 28)
  - `validate_payload` (function, line 33) `static bool validate_payload(
                const void *ctx, const EFI_DEVICE_PATH *device_path...`
  - `load_via_boot_services` (function, line 49) `static EFI_STATUS load_via_boot_services(
                EFI_HANDLE parent,
                EFI_...`
  - `memory_mark_ro_x` (function, line 115) `static EFI_STATUS memory_mark_ro_x(EFI_MEMORY_ATTRIBUTE_PROTOCOL *memory_proto, struct iovec *nx_...`
  - `memory_mark_rw_nx` (function, line 138) `static EFI_STATUS memory_mark_rw_nx(EFI_MEMORY_ATTRIBUTE_PROTOCOL *memory_proto, struct iovec *nx...`
  - `linux_exec` (function, line 155) `EFI_STATUS linux_exec(
                EFI_HANDLE parent_image,
                const char16_t *c...`
  - `FOREACH_ARRAY` (function, line 272) `FOREACH_ARRAY(h, headers, n_headers)`
  - `log_wait` (function, line 102) `log_wait();`
  - `log_error_status` (function, line 112) `return log_error_status(err, "Error starting kernel image with shim: %m");`
  - `assert` (function, line 118) `assert(memory_proto);`
  - `memcpy` (function, line 288) `memcpy(loaded_kernel + h->VirtualAddress, (const uint8_t*)kernel->iov_base + h->PointerToRawData, h->SizeOfRawData);`
  - `memzero` (function, line 291) `memzero(loaded_kernel + h->VirtualAddress + h->SizeOfRawData, h->VirtualSize - h->SizeOfRawData);`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-log.h`, `src/boot/initrd.h`, `src/boot/linux.h`, `src/boot/pe.h`, `src/boot/proto/device-path.h`, `src/boot/proto/loaded-image.h`, `src/boot/proto/memory-attribute.h`, `src/boot/secure-boot.h`, `src/boot/shim.h`, `src/boot/util.h`

## src/boot/linux.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `linux_exec` (function, line 6) `EFI_STATUS linux_exec( EFI_HANDLE parent, const char16_t *cmdline, const struct iovec *kernel, const struct iovec *initrd);`
  - `linux_exec_efi_handover` (function, line 12) `EFI_STATUS linux_exec_efi_handover( EFI_HANDLE parent, const char16_t *cmdline, const struct iovec *kernel, const struct iovec *initrd, size_t kernel_size_in_memory);`
- Depends on: `src/boot/efi.h`, `src/fundamental/iovec-util-fundamental.h`
- Imported by: `src/boot/linux.c`, `src/boot/linux_x86.c`, `src/boot/stub.c`

## src/boot/linux_x86.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `linux_efi_handover` (function, line 102) `static void linux_efi_handover(EFI_HANDLE parent, uintptr_t kernel, BootParams *params)`
  - `linux_exec_efi_handover` (function, line 123) `EFI_STATUS linux_exec_efi_handover(
                EFI_HANDLE parent,
                const char...`
  - `void` (function, line 99) `typedef void (*handover_f)(void *parent, EFI_SYSTEM_TABLE *table, BootParams *params) __regparm0__ __attribute__((sysv_abi));`
  - `assert` (function, line 104) `assert(params);`
  - `handover` (function, line 121) `handover(parent, ST, params);`
  - `FLAGS_SET` (function, line 153) `FLAGS_SET(image_params->hdr.xloadflags, XLF_CAN_BE_LOADED_ABOVE_4G);`
  - `EFI_SIZE_TO_PAGES` (function, line 167) `EFI_SIZE_TO_PAGES(MAX(kernel_size_in_memory, kernel->iov_len)), UINT32_MAX);`
  - `PHYSICAL_ADDRESS_TO_POINTER` (function, line 170) `PHYSICAL_ADDRESS_TO_POINTER(linux_relocated.addr), kernel->iov_base, kernel->iov_len);`
  - `field` (function, line 197) `* offset of the header field and the target from the jump field (which we split for this reason). */ memcpy(&boot_params->hdr, &image_params->hdr, offsetof(SetupHeader, header) + image_params->hdr.set`
  - `log_wait` (function, line 233) `log_wait();`
  - `KERNEL_SECTOR_SIZE` (macro, line 18) `#define KERNEL_SECTOR_SIZE`
  - `BOOT_FLAG_MAGIC` (macro, line 20) `#define BOOT_FLAG_MAGIC`
  - `SETUP_MAGIC` (macro, line 21) `#define SETUP_MAGIC`
  - `SETUP_VERSION_2_11` (macro, line 22) `#define SETUP_VERSION_2_11`
  - `SETUP_VERSION_2_12` (macro, line 23) `#define SETUP_VERSION_2_12`
  - `SETUP_VERSION_2_15` (macro, line 24) `#define SETUP_VERSION_2_15`
  - `CMDLINE_PTR_MAX` (macro, line 25) `#define CMDLINE_PTR_MAX`
  - `__regparm0__` (macro, line 95) `#  define __regparm0__`
  - `__regparm0__` (macro, line 97) `#  define __regparm0__`
- Depends on: `src/boot/efi-log.h`, `src/boot/linux.h`, `src/boot/util.h`, `src/fundamental/macro-fundamental.h`, `src/fundamental/memory-util-fundamental.h`

## src/boot/measure.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `event` (union, line 20)
  - `tpm2_measure_to_pcr_and_tagged_event_log` (function, line 11) `static EFI_STATUS tpm2_measure_to_pcr_and_tagged_event_log(
                EFI_TCG2_PROTOCOL *tc...`
  - `tpm2_measure_to_pcr_and_ipl_event_log` (function, line 52) `static EFI_STATUS tpm2_measure_to_pcr_and_ipl_event_log(
                EFI_TCG2_PROTOCOL *tcg,
...`
  - `cc_measure_to_mr_and_ipl_event_log` (function, line 89) `static EFI_STATUS cc_measure_to_mr_and_ipl_event_log(
                EFI_CC_MEASUREMENT_PROTOCOL...`
  - `cc_interface_check` (function, line 131) `static EFI_CC_MEASUREMENT_PROTOCOL *cc_interface_check(void)`
  - `tcg2_interface_check` (function, line 152) `static EFI_TCG2_PROTOCOL* tcg2_interface_check(EFI_TCG2_VERSION *ret_version)`
  - `tpm_present` (function, line 185) `bool tpm_present(void)`
  - `tpm_get_active_pcr_banks` (function, line 189) `uint32_t tpm_get_active_pcr_banks(void)`
  - `tcg2_log_ipl_event` (function, line 214) `static EFI_STATUS tcg2_log_ipl_event(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, size_t buffe...`
  - `tcg2_log_tagged_event` (function, line 234) `static EFI_STATUS tcg2_log_tagged_event(
                uint32_t pcrindex,
                EFI_P...`
  - `cc_log_event` (function, line 261) `static EFI_STATUS cc_log_event(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, size_t buffer_size...`
  - `tpm_log_ipl_event` (function, line 281) `EFI_STATUS tpm_log_ipl_event(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, size_t buffer_size, ...`
  - `tpm_log_tagged_event` (function, line 312) `EFI_STATUS tpm_log_tagged_event(
                uint32_t pcrindex,
                EFI_PHYSICAL_...`
  - `tpm_log_ipl_event_ascii` (function, line 352) `EFI_STATUS tpm_log_ipl_event_ascii(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, size_t buffer_...`
  - `tpm_log_load_options` (function, line 361) `EFI_STATUS tpm_log_load_options(const char16_t *load_options, bool *ret_measured)`
  - `assert` (function, line 25) `assert(tcg);`
  - `memcpy` (function, line 44) `memcpy(event->tcg_tagged_event.Event, description, desc_len);`
  - `registers` (function, line 106) `* how the TPM PCR registers are mapped to the CC measurement * registers (MR) in the vendor implementation. */ err = cc->MapPcrToMrIndex(cc, pcrindex, &mr);`
  - `log_debug` (function, line 201) `log_debug("TCG protocol too old for GetActivePcrBanks(), returning wildcard bank information.");`
  - `log_warning_status` (function, line 208) `log_warning_status(err, "Failed to get TPM2 active PCR banks, assuming none: %m");`
  - `POINTER_TO_PHYSICAL_ADDRESS` (function, line 369) `POINTER_TO_PHYSICAL_ADDRESS(load_options), strsize16(load_options), load_options, ret_measured);`
- Depends on: `src/boot/efi-log.h`, `src/boot/measure.h`, `src/boot/proto/cc-measurement.h`, `src/boot/proto/tcg.h`, `src/boot/util.h`, `src/fundamental/tpm2-pcr.h`

## src/boot/measure.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `tpm_present` (function, line 27) `static inline bool tpm_present(void)`
  - `tpm_get_active_pcr_banks` (function, line 31) `static inline uint32_t tpm_get_active_pcr_banks(void)`
  - `tpm_log_ipl_event` (function, line 35) `static inline EFI_STATUS tpm_log_ipl_event(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, size_t...`
  - `tpm_log_ipl_event_ascii` (function, line 41) `static inline EFI_STATUS tpm_log_ipl_event_ascii(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, ...`
  - `tpm_log_tagged_event` (function, line 47) `static inline EFI_STATUS tpm_log_tagged_event(uint32_t pcrindex, EFI_PHYSICAL_ADDRESS buffer, siz...`
  - `tpm_log_load_options` (function, line 53) `static inline EFI_STATUS tpm_log_load_options(const char16_t *load_options, bool *ret_measured)`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/cpio.c`, `src/boot/export-vars.c`, `src/boot/measure.c`, `src/boot/stub.c`

## src/boot/part-discovery.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `EFI_PARTITION_ENTRY` (struct, line 9)
  - `verify_gpt` (function, line 32) `static bool verify_gpt(/* const */ GptHeader *h, EFI_LBA lba_expected)`
  - `try_gpt` (function, line 72) `static EFI_STATUS try_gpt(
                const EFI_GUID *type,
                EFI_BLOCK_IO_PRO...`
  - `find_device` (function, line 175) `static EFI_STATUS find_device(const EFI_GUID *type, EFI_HANDLE *device, EFI_DEVICE_PATH **ret_dev...`
  - `partition_open` (function, line 263) `EFI_STATUS partition_open(const EFI_GUID *type, EFI_HANDLE *device, EFI_HANDLE *ret_device,
     ...`
  - `disk_get_part_uuid` (function, line 293) `char16_t *disk_get_part_uuid(EFI_HANDLE *handle)`
  - `assert` (function, line 36) `assert(h);`
  - `EFI_SIZE_TO_PAGES` (function, line 95) `EFI_SIZE_TO_PAGES(sizeof(GptHeader)), block_io->Media->IoAlign, /* On 32-bit allocate below 4G boundary as we can't easily access anything above that. * 64-bit platforms don't suffer this limitation, `
  - `memcpy` (function, line 166) `memcpy(ret_hd->Signature, &entry->UniquePartitionGUID, sizeof(ret_hd->Signature));`
  - `xasprintf` (function, line 314) `return xasprintf(GUID_FORMAT_STR, GUID_FORMAT_VAL(hd->SignatureGuid));`
- Depends on: `src/boot/device-path-util.h`, `src/boot/part-discovery.h`, `src/boot/proto/block-io.h`, `src/boot/proto/device-path.h`, `src/boot/util.h`

## src/boot/part-discovery.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `partition_open` (function, line 10) `EFI_STATUS partition_open(const EFI_GUID *type, EFI_HANDLE *device, EFI_HANDLE *ret_device, EFI_FILE **ret_root_dir);`
  - `disk_get_part_uuid` (function, line 12) `char16_t *disk_get_part_uuid(EFI_HANDLE *handle);`
  - `XBOOTLDR_GUID` (macro, line 5) `#define XBOOTLDR_GUID`
  - `ESP_GUID` (macro, line 8) `#define ESP_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/export-vars.c`, `src/boot/part-discovery.c`, `src/boot/stub.c`

## src/boot/pe.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DosFileHeader` (struct, line 39)
  - `CoffFileHeader` (struct, line 61)
  - `PeImageDataDirectory` (struct, line 74)
  - `PeOptionalHeader` (struct, line 81)
  - `PeFileHeader` (struct, line 135)
  - `Magic` (type_alias, line 38) `typedef struct DosFileHeader { uint8_t Magic[2];`
  - `Machine` (type_alias, line 60) `typedef struct CoffFileHeader { uint16_t Machine;`
  - `VirtualAddress` (type_alias, line 73) `typedef struct PeImageDataDirectory { uint32_t VirtualAddress;`
  - `Magic` (type_alias, line 80) `typedef struct PeOptionalHeader { uint16_t Magic;`
  - `Magic` (type_alias, line 134) `typedef struct PeFileHeader { uint8_t Magic[4];`
  - `verify_dos` (function, line 142) `static bool verify_dos(const DosFileHeader *dos)`
  - `verify_pe` (function, line 152) `static bool verify_pe(
                const DosFileHeader *dos,
                const PeFileHead...`
  - `section_table_offset` (function, line 168) `static size_t section_table_offset(const DosFileHeader *dos, const PeFileHeader *pe)`
  - `pe_section_name_equal` (function, line 175) `static bool pe_section_name_equal(const char *a, const char *b)`
  - `pe_use_this_dtb` (function, line 195) `static bool pe_use_this_dtb(
                const void *dtb,
                size_t dtb_size,
  ...`
  - `pe_use_this_firmware` (function, line 228) `static bool pe_use_this_firmware(
                const void *efifw,
                size_t efifw...`
  - `pe_locate_sections_internal` (function, line 255) `static void pe_locate_sections_internal(
                const PeSectionHeader section_table[],
 ...`
  - `FOREACH_ARRAY` (function, line 274) `FOREACH_ARRAY(j, section_table, n_section_table)`
  - `looking_for_dtbauto` (function, line 347) `static bool looking_for_dtbauto(const char *const section_names[])`
  - `pe_locate_sections` (function, line 356) `static void pe_locate_sections(
                const PeSectionHeader section_table[],
          ...`
  - `get_compatibility_entry_address` (function, line 415) `static uint32_t get_compatibility_entry_address(const DosFileHeader *dos, const PeFileHeader *pe)`
  - `pe_kernel_info` (function, line 462) `EFI_STATUS pe_kernel_info(const void *base, uint32_t *ret_entry_point, uint32_t *ret_compat_entry...`
  - `pe_kernel_check_no_relocation` (function, line 515) `EFI_STATUS pe_kernel_check_no_relocation(const void *base)`
  - `pe_kernel_check_nx_compat` (function, line 543) `bool pe_kernel_check_nx_compat(const void *base)`
  - `pe_section_table_from_base` (function, line 555) `EFI_STATUS pe_section_table_from_base(
                const void *base,
                const Pe...`
  - `pe_memory_locate_sections` (function, line 584) `EFI_STATUS pe_memory_locate_sections(
                const void *base,
                const cha...`
  - `pe_section_table_from_file` (function, line 611) `EFI_STATUS pe_section_table_from_file(
                EFI_FILE *handle,
                PeSectio...`
  - `pe_section_table_find_profile_start` (function, line 671) `static const PeSectionHeader* pe_section_table_find_profile_start(
                const PeSectio...`
  - `FOREACH_ARRAY` (function, line 683) `FOREACH_ARRAY(p, section_table, n_section_table)`
  - `pe_section_table_find_profile_length` (function, line 700) `static size_t pe_section_table_find_profile_length(
                const PeSectionHeader *sectio...`
  - `pe_locate_profile_sections` (function, line 729) `EFI_STATUS pe_locate_profile_sections(
                const PeSectionHeader section_table[],
   ...`
  - `assert` (function, line 144) `assert(dos);`
  - `memcmp` (function, line 147) `return memcmp(dos->Magic, DOS_FILE_MAGIC, STRLEN(DOS_FILE_MAGIC)) == 0 && dos->ExeHeader >= sizeof(DosFileHeader) && (size_t) dos->ExeHeader <= SIZE_MAX - sizeof(PeFileHeader);`
  - `log_full` (function, line 399) `log_full(err, err == EFI_NOT_FOUND ? LOG_DEBUG : LOG_ERR, "HWID matching failed, no DT blob will be selected: %m");`
  - `assert_not_reached` (function, line 534) `default: assert_not_reached();`
  - `assert_cc` (function, line 572) `assert_cc(sizeof(pe->FileHeader.NumberOfSections) == sizeof(uint16_t));`
  - `DOS_FILE_MAGIC` (macro, line 9) `#define DOS_FILE_MAGIC`
  - `PE_FILE_MAGIC` (macro, line 11) `#define PE_FILE_MAGIC`
  - `IMAGE_DLLCHARACTERISTICS_NX_COMPAT` (macro, line 12) `#define IMAGE_DLLCHARACTERISTICS_NX_COMPAT`
  - `TARGET_MACHINE_TYPE` (macro, line 15) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE_COMPATIBILITY` (macro, line 16) `#  define TARGET_MACHINE_TYPE_COMPATIBILITY`
  - `TARGET_MACHINE_TYPE` (macro, line 18) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 20) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 22) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 24) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 26) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 28) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE` (macro, line 30) `#  define TARGET_MACHINE_TYPE`
  - `TARGET_MACHINE_TYPE_COMPATIBILITY` (macro, line 36) `#  define TARGET_MACHINE_TYPE_COMPATIBILITY`
  - `OPTHDR32_MAGIC` (macro, line 70) `#define OPTHDR32_MAGIC`
  - `OPTHDR64_MAGIC` (macro, line 72) `#define OPTHDR64_MAGIC`
  - `IMAGE_NUMBEROF_DIRECTORY_ENTRIES` (macro, line 78) `#define IMAGE_NUMBEROF_DIRECTORY_ENTRIES`
  - `SECTION_TABLE_BYTES_MAX` (macro, line 140) `#define SECTION_TABLE_BYTES_MAX`
  - `BASE_RELOCATION_TABLE_DATA_DIRECTORY_ENTRY` (macro, line 508) `#define BASE_RELOCATION_TABLE_DATA_DIRECTORY_ENTRY`
- Depends on: `src/boot/chid.h`, `src/boot/devicetree.h`, `src/boot/efi-firmware.h`, `src/boot/efi-log.h`, `src/boot/pe.h`, `src/boot/util.h`

## src/boot/pe.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PeSectionHeader` (struct, line 11)
  - `PeSectionVector` (struct, line 26)
  - `Name` (type_alias, line 11) `typedef struct PeSectionHeader { uint8_t Name[8];`
  - `memory_size` (type_alias, line 26) `typedef struct PeSectionVector { size_t memory_size;`
  - `PE_SECTION_VECTOR_IS_SET` (function, line 32) `static inline bool PE_SECTION_VECTOR_IS_SET(const PeSectionVector *v)`
  - `pe_section_table_from_base` (function, line 36) `EFI_STATUS pe_section_table_from_base( const void *base, const PeSectionHeader **ret_section_table, size_t *ret_n_section_table);`
  - `pe_section_table_from_file` (function, line 41) `EFI_STATUS pe_section_table_from_file( EFI_FILE *handle, PeSectionHeader **ret_section_table, size_t *ret_n_section_table);`
  - `pe_locate_profile_sections` (function, line 46) `EFI_STATUS pe_locate_profile_sections( const PeSectionHeader section_table[], size_t n_section_table, const char* const section_names[], unsigned profile, size_t validate_base, PeSectionVector section`
  - `pe_memory_locate_sections` (function, line 54) `EFI_STATUS pe_memory_locate_sections( const void *base, const char *const section_names[], PeSectionVector sections[]);`
  - `pe_kernel_info` (function, line 59) `EFI_STATUS pe_kernel_info(const void *base, uint32_t *ret_entry_point, uint32_t *ret_compat_entry_point, size_t *ret_size_in_memory);`
  - `pe_kernel_check_no_relocation` (function, line 61) `EFI_STATUS pe_kernel_check_no_relocation(const void *base);`
  - `pe_kernel_check_nx_compat` (function, line 63) `bool pe_kernel_check_nx_compat(const void *base);`
  - `PE_CODE` (macro, line 7) `#define PE_CODE`
  - `PE_EXECUTE` (macro, line 8) `#define PE_EXECUTE`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot-secret.h`, `src/boot/boot.c`, `src/boot/linux.c`, `src/boot/pe.c`, `src/boot/stub.c`

## src/boot/random-seed.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_rng` (function, line 23) `static EFI_STATUS acquire_rng(void *ret, size_t size)`
  - `acquire_system_token` (function, line 46) `static EFI_STATUS acquire_system_token(void **ret, size_t *ret_size)`
  - `validate_sha256` (function, line 70) `static void validate_sha256(void)`
  - `process_random_seed` (function, line 111) `EFI_STATUS process_random_seed(EFI_FILE *root_dir)`
  - `sha256_process_bytes` (function, line 270) `sha256_process_bytes(&(const uint8_t)`
  - `sha256_process_bytes` (function, line 325) `sha256_process_bytes(&(const uint8_t)`
  - `assert` (function, line 27) `assert(ret);`
  - `FOREACH_ELEMENT` (function, line 106) `FOREACH_ELEMENT(i, array) assert(memcmp(SHA256_DIRECT(i->string, strlen8(i->string)), i->hash, HASH_VALUE_SIZE) == 0);`
  - `CLEANUP_ERASE` (function, line 125) `CLEANUP_ERASE(random_bytes);`
  - `assert_cc` (function, line 131) `assert_cc(DESIRED_SEED_SIZE == HASH_VALUE_SIZE);`
  - `sha256_init_ctx` (function, line 136) `sha256_init_ctx(&hash);`
  - `explicit_bzero_safe` (function, line 185) `explicit_bzero_safe(system_token, size);`
  - `log_error_status` (function, line 237) `return log_error_status(EFI_PROTOCOL_ERROR, "Short read on random seed file.");`
  - `sha256_finish_ctx` (function, line 265) `sha256_finish_ctx(&hash, hash_key);`
  - `offsetof` (function, line 316) `offsetof(struct linux_efi_random_seed, seed) + DESIRED_SEED_SIZE, (void **) &new_seed_table);`
  - `TAKE_PTR` (function, line 332) `TAKE_PTR(new_seed_table);`
  - `free` (function, line 338) `free(previous_seed_table);`
  - `RANDOM_MAX_SIZE_MIN` (macro, line 11) `#define RANDOM_MAX_SIZE_MIN`
  - `RANDOM_MAX_SIZE_MAX` (macro, line 13) `#define RANDOM_MAX_SIZE_MAX`
  - `HASH_VALUE_SIZE` (macro, line 16) `#define HASH_VALUE_SIZE`
  - `DESIRED_SEED_SIZE` (macro, line 19) `#define DESIRED_SEED_SIZE`
  - `HASH_LABEL` (macro, line 22) `#define HASH_LABEL`
- Depends on: `src/boot/efi-efivars.h`, `src/boot/efi-log.h`, `src/boot/proto/rng.h`, `src/boot/random-seed.h`, `src/boot/secure-boot.h`, `src/boot/util.h`, `src/fundamental/memory-util-fundamental.h`, `src/fundamental/sha256-fundamental.h`

## src/boot/random-seed.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `linux_efi_random_seed` (struct, line 6)
  - `process_random_seed` (function, line 13) `EFI_STATUS process_random_seed(EFI_FILE *root_dir);`
  - `LINUX_EFI_RANDOM_SEED_TABLE_GUID` (macro, line 10) `#define LINUX_EFI_RANDOM_SEED_TABLE_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot-secret.c`, `src/boot/boot.c`, `src/boot/random-seed.c`, `src/boot/stub.c`

## src/boot/secure-boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SecurityOverride` (struct, line 218)
  - `secure_boot_enabled` (function, line 12) `bool secure_boot_enabled(void)`
  - `secure_boot_mode` (function, line 21) `SecureBootMode secure_boot_mode(void)`
  - `custom_mode_enabled` (function, line 54) `static bool custom_mode_enabled(void)`
  - `set_custom_mode` (function, line 61) `static EFI_STATUS set_custom_mode(bool enable)`
  - `secure_boot_enroll_at` (function, line 74) `EFI_STATUS secure_boot_enroll_at(EFI_FILE *root_dir, const char16_t *path, bool force,
          ...`
  - `FOREACH_ELEMENT` (function, line 145) `FOREACH_ELEMENT(sb_var, sb_vars)`
  - `FOREACH_ELEMENT` (function, line 176) `FOREACH_ELEMENT(sb_var, sb_vars)`
  - `security_hook` (function, line 227) `static EFIAPI EFI_STATUS security_hook(
                const EFI_SECURITY_ARCH_PROTOCOL *this,
 ...`
  - `security2_hook` (function, line 242) `static EFIAPI EFI_STATUS security2_hook(
                const EFI_SECURITY2_ARCH_PROTOCOL *this,...`
  - `uninstall_security_override` (function, line 264) `* must be removed with uninstall_security_override() after LoadImage() has been called.
 *
 * Thi...`
  - `security_override_available` (function, line 300) `bool security_override_available(void)`
  - `uninstall_security_override` (function, line 308) `void uninstall_security_override(void)`
  - `decode_secure_boot_mode` (function, line 36) `return decode_secure_boot_mode(secure, audit, deployed, setup, moksb);`
  - `assert` (function, line 77) `assert(root_dir);`
  - `clear_screen` (function, line 82) `clear_screen(COLOR_NORMAL);`
  - `printf` (function, line 91) `printf("Enrolling secure boot keys from directory: %ls\n", path);`
  - `log_error_status` (function, line 148) `log_error_status(err, "Failed to read file %ls\\%ls: %m", path, sb_var->filename);`
  - `EFI_TIME` (function, line 154) `* The buffer should be EFI_TIME (16 bytes), followed by * EFI_VARIABLE_AUTHENTICATION_2 header. First header field is the size. If the * size covers only the header itself (8 bytes) plus the signature`
  - `console_key_read` (function, line 201) `console_key_read(/* ret_key= */ NULL, /* timeout_usec= */ 2 * 1000 * 1000);`
  - `assert_not_reached` (function, line 209) `assert_not_reached();`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 327) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(secure_boot_enroll, secure_boot_enroll);`
- Depends on: `src/boot/console.h`, `src/boot/efi-efivars.h`, `src/boot/efi-log.h`, `src/boot/efi-string-table.h`, `src/boot/efi-string.h`, `src/boot/proto/security-arch.h`, `src/boot/secure-boot.h`, `src/boot/util.h`, `src/boot/vmm.h`

## src/boot/secure-boot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `secure_boot_enabled` (function, line 27) `bool secure_boot_enabled(void);`
  - `secure_boot_mode` (function, line 29) `SecureBootMode secure_boot_mode(void);`
  - `secure_boot_enroll_at` (function, line 30) `EFI_STATUS secure_boot_enroll_at(EFI_FILE *root_dir, const char16_t *path, bool force, secure_boot_enroll_action action, uint64_t timeout_sec);`
  - `bool` (function, line 33) `typedef bool (*security_validator_t)( const void *ctx, const EFI_DEVICE_PATH *device_path, const void *file_buffer, size_t file_size);`
  - `install_security_override` (function, line 39) `void install_security_override(security_validator_t validator, const void *validator_ctx);`
  - `uninstall_security_override` (function, line 41) `void uninstall_security_override(void);`
  - `security_override_available` (function, line 42) `bool security_override_available(void);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 43) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(secure_boot_enroll, secure_boot_enroll);`
- Depends on: `src/boot/efi.h`, `src/fundamental/efivars-fundamental.h`
- Imported by: `src/boot/boot.c`, `src/boot/linux.c`, `src/boot/random-seed.c`, `src/boot/secure-boot.c`, `src/boot/shim.c`, `src/boot/stub.c`

## src/boot/shim.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ShimLock` (struct, line 23)
  - `shim_loaded` (function, line 35) `bool shim_loaded(void)`
  - `shim_loader_available` (function, line 43) `bool shim_loader_available(void)`
  - `shim_validate` (function, line 48) `static bool shim_validate(
                const void *ctx, const EFI_DEVICE_PATH *device_path, c...`
  - `shim_load_image` (function, line 90) `EFI_STATUS shim_load_image(
                EFI_HANDLE parent,
                const EFI_DEVICE_P...`
  - `shim_retain_protocol` (function, line 126) `void shim_retain_protocol(void)`
  - `__sysv_abi__` (function, line 24) `EFI_STATUS __sysv_abi__ (*shim_verify) (const void *buffer, uint32_t size);`
  - `MAKE_GUID_PTR` (function, line 62) `MAKE_GUID_PTR(EFI_SIMPLE_FILE_SYSTEM_PROTOCOL), &file_dp, &device_handle);`
  - `assert` (function, line 96) `assert(device_path);`
  - `available` (function, line 102) `* shim image loader protocol is available (shim v16 and newer), then it will have overridden * BS->LoadImage() and friends in the system table, so no specific helper is needed, and the standard * BS->`
  - `__sysv_abi__` (macro, line 18) `#define __sysv_abi__`
  - `__sysv_abi__` (macro, line 20) `#define __sysv_abi__`
  - `SHIM_IMAGE_LOADER_GUID` (macro, line 32) `#define SHIM_IMAGE_LOADER_GUID`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-efivars.h`, `src/boot/secure-boot.h`, `src/boot/shim.h`, `src/boot/util.h`

## src/boot/shim.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `shim_loaded` (function, line 13) `bool shim_loaded(void);`
  - `shim_loader_available` (function, line 15) `bool shim_loader_available(void);`
  - `shim_load_image` (function, line 16) `EFI_STATUS shim_load_image(EFI_HANDLE parent, const EFI_DEVICE_PATH *device_path, bool boot_policy, EFI_HANDLE *ret_image);`
  - `shim_retain_protocol` (function, line 17) `void shim_retain_protocol(void);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/linux.c`, `src/boot/shim.c`, `src/boot/stub.c`

## src/boot/smbios.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `find_smbios_configuration_table` (function, line 84) `static const void* find_smbios_configuration_table(uint64_t *ret_size)`
  - `get_smbios_table` (function, line 105) `static const SmbiosHeader* get_smbios_table(uint8_t type, size_t min_size, uint64_t *ret_size_left)`
  - `smbios_in_hypervisor` (function, line 171) `bool smbios_in_hypervisor(void)`
  - `smbios_find_oem_string` (function, line 181) `const char* smbios_find_oem_string(const char *name, const char *after)`
  - `smbios_get_string` (function, line 208) `static const char* smbios_get_string(const SmbiosHeader *header, size_t nr, uint64_t left)`
  - `smbios_raw_info_populate` (function, line 231) `void smbios_raw_info_populate(RawSmbiosInfo *ret_info)`
  - `smbios_raw_info_get_cached` (function, line 259) `void smbios_raw_info_get_cached(RawSmbiosInfo *ret_info)`
  - `assert` (function, line 86) `assert(ret_size);`
  - `PHYSICAL_ADDRESS_TO_POINTER` (function, line 92) `return PHYSICAL_ADDRESS_TO_POINTER(entry3->table_address);`
  - `FLAGS_SET` (function, line 179) `return FLAGS_SET(type0->bios_characteristics_ext[1], 1 << 4);`
  - `SMBIOS_TABLE_GUID` (macro, line 6) `#define SMBIOS_TABLE_GUID`
  - `SMBIOS3_TABLE_GUID` (macro, line 9) `#define SMBIOS3_TABLE_GUID`
- Depends on: `src/boot/efi-string.h`, `src/boot/smbios.h`, `src/boot/util.h`

## src/boot/smbios.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawSmbiosInfo` (struct, line 10)
  - `smbios_in_hypervisor` (function, line 5) `bool smbios_in_hypervisor(void);`
  - `smbios_find_oem_string` (function, line 7) `const char* smbios_find_oem_string(const char *name, const char *after);`
  - `smbios_raw_info_populate` (function, line 18) `void smbios_raw_info_populate(RawSmbiosInfo *ret_info);`
  - `smbios_raw_info_get_cached` (function, line 20) `void smbios_raw_info_get_cached(RawSmbiosInfo *ret_info);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/chid.c`, `src/boot/efi-log.c`, `src/boot/smbios.c`, `src/boot/stub.c`, `src/boot/test-chid-match.c`, `src/boot/vmm.c`

## src/boot/splash.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bmp_file` (struct, line 10)
  - `bmp_dib` (struct, line 19)
  - `bmp_map` (struct, line 41)
  - `Channels` (enum, line 129)
  - `bmp_parse_header` (function, line 47) `static EFI_STATUS bmp_parse_header(
                const uint8_t *bmp,
                size_t si...`
  - `read_channel_maks` (function, line 130) `static void read_channel_maks(
                const struct bmp_dib *dib,
                uint32_...`
  - `bmp_to_blt` (function, line 174) `static EFI_STATUS bmp_to_blt(
                EFI_GRAPHICS_OUTPUT_BLT_PIXEL *buf,
               ...`
  - `graphics_splash` (function, line 270) `EFI_STATUS graphics_splash(const uint8_t *content, size_t len)`
  - `assert` (function, line 54) `assert(bmp);`
  - `unaligned_read_ne32` (function, line 244) `unaligned_read_ne32(in);`
  - `SIZEOF_BMP_DIB` (macro, line 36) `#define SIZEOF_BMP_DIB`
  - `SIZEOF_BMP_DIB_RGB` (macro, line 38) `#define SIZEOF_BMP_DIB_RGB`
  - `SIZEOF_BMP_DIB_RGBA` (macro, line 39) `#define SIZEOF_BMP_DIB_RGBA`
- Depends on: `src/boot/graphics.h`, `src/boot/proto/graphics-output.h`, `src/boot/splash.h`, `src/boot/util.h`, `src/fundamental/logarithm.h`, `src/fundamental/unaligned-fundamental.h`

## src/boot/splash.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `graphics_splash` (function, line 5) `EFI_STATUS graphics_splash(const uint8_t *content, size_t len);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/splash.c`, `src/boot/stub.c`

## src/boot/stub.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NamedAddon` (struct, line 401)
  - `pe_section_to_str16` (function, line 57) `static char16_t* pe_section_to_str16(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
  ...`
  - `pe_section_to_str8` (function, line 70) `static char *pe_section_to_str8(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
       ...`
  - `combine_measured_flag` (function, line 83) `static void combine_measured_flag(int *value, int measured)`
  - `combine_initrds` (function, line 104) `static EFI_STATUS combine_initrds(
                const struct iovec initrds[], size_t n_initrds...`
  - `FOREACH_ARRAY` (function, line 113) `FOREACH_ARRAY(i, initrds, n_initrds)`
  - `FOREACH_ARRAY` (function, line 125) `FOREACH_ARRAY(i, initrds, n_initrds)`
  - `export_stub_variables` (function, line 146) `static void export_stub_variables(EFI_LOADED_IMAGE_PROTOCOL *loaded_image, unsigned profile)`
  - `parse_profile_from_cmdline` (function, line 189) `static bool parse_profile_from_cmdline(char16_t **cmdline, unsigned *ret_profile)`
  - `parse_profile_from_argument` (function, line 223) `static bool parse_profile_from_argument(const char16_t *arg, unsigned *ret_profile)`
  - `process_arguments` (function, line 245) `static void process_arguments(
                EFI_HANDLE stub_image,
                EFI_LOADED_...`
  - `load_addons_from_dir` (function, line 310) `static EFI_STATUS load_addons_from_dir(
                EFI_FILE *root,
                const cha...`
  - `cmdline_append_and_measure_addons` (function, line 374) `static void cmdline_append_and_measure_addons(
                char16_t *cmdline_addon,
         ...`
  - `named_addon_done` (function, line 405) `static void named_addon_done(NamedAddon *a)`
  - `named_addon_free_many` (function, line 412) `static void named_addon_free_many(NamedAddon *a, size_t n)`
  - `install_addon_devicetrees` (function, line 421) `static void install_addon_devicetrees(
                struct devicetree_state *dt_state,
       ...`
  - `FOREACH_ARRAY` (function, line 433) `FOREACH_ARRAY(a, addons, n_addons)`
  - `iovec_array_extend` (function, line 459) `static inline void iovec_array_extend(struct iovec **arr, size_t *n_arr, struct iovec elem)`
  - `measure_and_append_initrd_addons` (function, line 470) `static void measure_and_append_initrd_addons(
                struct iovec **all_initrds,
       ...`
  - `FOREACH_ARRAY` (function, line 484) `FOREACH_ARRAY(i, initrd_addons, n_initrd_addons)`
  - `measure_and_append_ucode_addons` (function, line 506) `static void measure_and_append_ucode_addons(
                struct iovec **all_initrds,
        ...`
  - `extend_initrds` (function, line 544) `static void extend_initrds(
                const struct iovec initrds[static _INITRD_MAX],
     ...`
  - `load_addons` (function, line 557) `static EFI_STATUS load_addons(
                EFI_HANDLE stub_image,
                EFI_LOADED_...`
  - `refresh_random_seed` (function, line 729) `static void refresh_random_seed(EFI_LOADED_IMAGE_PROTOCOL *loaded_image)`
  - `measure_sections` (function, line 752) `static void measure_sections(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
          ...`
  - `cmdline_append_and_measure_smbios` (function, line 794) `static void cmdline_append_and_measure_smbios(char16_t **cmdline, int *parameters_measured)`
  - `initrds_free` (function, line 825) `static void initrds_free(struct iovec (*initrds)[_INITRD_MAX])`
  - `generate_sidecar_initrds` (function, line 834) `static void generate_sidecar_initrds(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
  ...`
  - `generate_embedded_initrds` (function, line 928) `static void generate_embedded_initrds(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
 ...`
  - `FOREACH_ELEMENT` (function, line 964) `FOREACH_ELEMENT(t, table)`
  - `generate_boot_secret_initrd` (function, line 982) `static void generate_boot_secret_initrd(
                const uint8_t boot_secret[static BOOT_SE...`
  - `lookup_embedded_initrds` (function, line 1005) `static void lookup_embedded_initrds(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
   ...`
  - `export_pcr_variables` (function, line 1025) `static void export_pcr_variables(
                int sections_measured,
                int para...`
  - `install_embedded_devicetree` (function, line 1044) `static void install_embedded_devicetree(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,...`
  - `load_all_addons` (function, line 1073) `static void load_all_addons(
                EFI_HANDLE image,
                EFI_LOADED_IMAGE_P...`
  - `display_splash` (function, line 1132) `static void display_splash(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
            ...`
  - `find_sections` (function, line 1145) `static EFI_STATUS find_sections(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
       ...`
  - `settle_command_line` (function, line 1191) `static void settle_command_line(
                EFI_LOADED_IMAGE_PROTOCOL *loaded_image,
       ...`
  - `measure_profile` (function, line 1227) `static void measure_profile(unsigned profile, int *parameters_measured)`
  - `run` (function, line 1244) `static EFI_STATUS run(EFI_HANDLE image)`
  - `DECLARE_SBAT_PADDED` (function, line 55) `DECLARE_SBAT_PADDED(SBAT_STUB_SECTION_TEXT);`
  - `assert` (function, line 61) `assert(loaded_image);`
  - `xstrn8_to_16` (function, line 67) `return xstrn8_to_16((const char *) loaded_image->ImageBase + section->memory_offset, section->memory_size);`
  - `xstrndup8` (function, line 80) `return xstrndup8((const char *)loaded_image->ImageBase + section->memory_offset, section->memory_size);`
  - `memzero` (function, line 134) `memzero(p, pad);`
  - `free_and_xstrdup16` (function, line 215) `free_and_xstrdup16(cmdline, tail);`
  - `iovec_done` (function, line 410) `iovec_done(&a->blob);`
  - `free` (function, line 418) `free(a);`
  - `log_error_status` (function, line 437) `log_error_status(err, "Error loading addon devicetree, ignoring: %m");`
  - `POINTER_TO_PHYSICAL_ADDRESS` (function, line 444) `POINTER_TO_PHYSICAL_ADDRESS(a->blob.iov_base), a->blob.iov_len, DEVICETREE_ADDON_EVENT_TAG_ID, a->filename, &m);`
  - `sort_pointer_array` (function, line 600) `sort_pointer_array((void**) items, n_items, (compare_pointer_func_t) strcmp16);`
  - `MAKE_GUID_PTR` (function, line 626) `MAKE_GUID_PTR(EFI_LOADED_IMAGE_PROTOCOL), (void **) &loaded_addon);`
  - `log_debug` (function, line 644) `log_debug("No applicable .cmdline/.dtb/.dtbauto/.initrd/.ucode sections found in %ls, ignoring.", items[i]);`
  - `log_error` (function, line 651) `log_error("%ls is a UKI, not an addon, ignoring.", items[i]);`
  - `graphics_splash` (function, line 1142) `graphics_splash((const uint8_t*) loaded_image->ImageBase + sections[UNIFIED_SECTION_SPLASH].memory_offset, sections[UNIFIED_SECTION_SPLASH].memory_size);`
  - `log_set_max_level_from_smbios` (function, line 1259) `log_set_max_level_from_smbios();`
  - `CLEANUP_ERASE` (function, line 1285) `CLEANUP_ERASE(boot_secret);`
  - `CLEANUP_ARRAY` (function, line 1295) `CLEANUP_ARRAY(dt_addons, n_dt_addons, named_addon_free_many);`
  - `export_common_variables` (function, line 1306) `export_common_variables(loaded_image);`
  - `graphics_mode` (function, line 1356) `graphics_mode(false);`
- Depends on: `src/boot/boot-secret.h`, `src/boot/cpio.h`, `src/boot/device-path-util.h`, `src/boot/devicetree.h`, `src/boot/efi-efivars.h`, `src/boot/efi-log.h`, `src/boot/export-vars.h`, `src/boot/graphics.h`, `src/boot/linux.h`, `src/boot/measure.h`, `src/boot/part-discovery.h`, `src/boot/pe.h`, `src/boot/proto/shell-parameters.h`, `src/boot/random-seed.h`, `src/boot/secure-boot.h`, `src/boot/shim.h`, `src/boot/smbios.h`, `src/boot/splash.h`, `src/boot/url-discovery.h`, `src/boot/util.h`, `src/boot/vmm.h`, `src/fundamental/iovec-util-fundamental.h`, `src/fundamental/memory-util-fundamental.h`, `src/fundamental/sbat.h`, `src/fundamental/tpm2-pcr.h`, `src/fundamental/uki.h`

## src/boot/sysfail.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `firmware_update_has_failed` (function, line 5) `static bool firmware_update_has_failed(void)`
  - `sysfail_check` (function, line 22) `SysFailType sysfail_check(void)`
  - `sysfail_get_error_str` (function, line 29) `const char16_t* sysfail_get_error_str(SysFailType fail_type)`
  - `assert_not_reached` (function, line 36) `default: assert_not_reached();`
- Depends on: `src/boot/sysfail.h`, `src/boot/util.h`

## src/boot/sysfail.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SysFailType` (enum, line 6)
  - `sysfail_check` (function, line 11) `SysFailType sysfail_check(void);`
  - `sysfail_get_error_str` (function, line 13) `const char16_t* sysfail_get_error_str(SysFailType fail_type);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/sysfail.c`

## src/boot/test-bcd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_bcd` (function, line 13) `static void load_bcd(const char *path, void **ret_bcd, size_t *ret_bcd_len)`
  - `test_get_bcd_title_one` (function, line 22) `static void test_get_bcd_title_one(
                const char *path,
                const char1...`
  - `TEST` (function, line 42) `TEST(get_bcd_title)`
  - `TEST` (function, line 55) `TEST(base_block)`
  - `TEST` (function, line 92) `TEST(bad_bcd)`
  - `TEST` (function, line 138) `TEST(argv_bcds)`
  - `assert_se` (function, line 17) `assert_se(get_testdata_dir(path, &fn) >= 0);`
  - `log_info` (function, line 30) `log_info("/* %s(%s) */", __func__, path);`
  - `DEFINE_TEST_MAIN` (function, line 162) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/compress.h`, `src/basic/fileio.h`, `src/basic/utf8.h`, `src/boot/bcd.c`, `src/boot/bcd.h`, `src/shared/tests.h`

## src/boot/test-chid-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `smbios_raw_info_get_cached` (function, line 78) `void smbios_raw_info_get_cached(RawSmbiosInfo *ret_info)`
  - `edid_get_discovered_panel_id` (function, line 84) `EFI_STATUS edid_get_discovered_panel_id(char16_t **ret_panel)`
  - `TEST` (function, line 93) `TEST(chid_match)`
  - `intro` (function, line 108) `static int intro(void)`
  - `assert` (function, line 79) `assert(ret_info);`
  - `ASSERT_EQ` (function, line 100) `ASSERT_EQ(chid_match(hwids_section_data, hwids_section_len, info[i].device_type, &dev), EFI_SUCCESS);`
  - `ASSERT_NOT_NULL` (function, line 101) `ASSERT_NOT_NULL(dev);`
  - `ASSERT_STREQ` (function, line 103) `ASSERT_STREQ(device_get_name(hwids_section_data, dev), results[i].name);`
  - `log_tests_skipped` (function, line 113) `return log_tests_skipped("cannot run CHID calculation on big-endian machine");`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 116) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_INFO, intro);`
  - `hwids_section_data` (variable, line 8) `extern uint8_t hwids_section_data[];`
  - `hwids_section_len` (variable, line 10) `extern size_t hwids_section_len;`
- Depends on: `src/boot/chid.h`, `src/boot/edid.h`, `src/boot/efi-string.h`, `src/boot/smbios.h`, `src/shared/tests.h`

## src/boot/test-efi-string.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 10) `TEST(strlen8)`
  - `TEST` (function, line 19) `TEST(strlen16)`
  - `TEST` (function, line 28) `TEST(strnlen8)`
  - `TEST` (function, line 38) `TEST(strnlen16)`
  - `TEST` (function, line 48) `TEST(strsize8)`
  - `TEST` (function, line 57) `TEST(strsize16)`
  - `TEST` (function, line 66) `TEST(strtolower8)`
  - `TEST` (function, line 79) `TEST(strtolower16)`
  - `TEST` (function, line 92) `TEST(strncmp8)`
  - `ASSERT_EQ` (function, line 113) `ASSERT_EQ(strncmp8((char[])`
  - `ASSERT_EQ` (function, line 115) `ASSERT_EQ(strncmp8((char[])`
  - `ASSERT_LT` (function, line 116) `ASSERT_LT(strncmp8((char[])`
  - `ASSERT_GT` (function, line 117) `ASSERT_GT(strncmp8((char[])`
  - `TEST` (function, line 119) `TEST(strncmp16)`
  - `ASSERT_EQ` (function, line 141) `ASSERT_EQ(strncmp16((char16_t[])`
  - `ASSERT_LT` (function, line 143) `ASSERT_LT(strncmp16((char16_t[])`
  - `ASSERT_GT` (function, line 144) `ASSERT_GT(strncmp16((char16_t[])`
  - `TEST` (function, line 146) `TEST(strncasecmp8)`
  - `ASSERT_EQ` (function, line 167) `ASSERT_EQ(strncasecmp8((char[])`
  - `ASSERT_EQ` (function, line 169) `ASSERT_EQ(strncasecmp8((char[])`
  - `ASSERT_LT` (function, line 170) `ASSERT_LT(strncasecmp8((char[])`
  - `ASSERT_GT` (function, line 171) `ASSERT_GT(strncasecmp8((char[])`
  - `TEST` (function, line 173) `TEST(strncasecmp16)`
  - `ASSERT_EQ` (function, line 194) `ASSERT_EQ(strncasecmp16((char16_t[])`
  - `ASSERT_LT` (function, line 196) `ASSERT_LT(strncasecmp16((char16_t[])`
  - `ASSERT_GT` (function, line 197) `ASSERT_GT(strncasecmp16((char16_t[])`
  - `TEST` (function, line 199) `TEST(strcpy8)`
  - `TEST` (function, line 212) `TEST(strcpy16)`
  - `TEST` (function, line 225) `TEST(strchr8)`
  - `TEST` (function, line 238) `TEST(strchr16)`
  - `TEST` (function, line 251) `TEST(xstrndup8)`
  - `TEST` (function, line 274) `TEST(xstrdup8)`
  - `TEST` (function, line 292) `TEST(xstrndup16)`
  - `TEST` (function, line 315) `TEST(xstrdup16)`
  - `TEST` (function, line 333) `TEST(xstrn8_to_16)`
  - `TEST` (function, line 369) `TEST(xstrn16_to_ascii)`
  - `TEST` (function, line 400) `TEST(startswith8)`
  - `TEST_FNMATCH_ONE_FULL` (function, line 421) `TEST_FNMATCH_ONE_FULL(pattern, haystack, expect, false)

#ifdef __GLIBC__
#define TEST_FNMATCH_ON...`
  - `TEST` (function, line 489) `TEST(parse_number8)`
  - `TEST` (function, line 516) `TEST(parse_number16)`
  - `TEST` (function, line 543) `TEST(parse_boolean)`
  - `TEST` (function, line 575) `TEST(line_get_key_value)`
  - `ASSERT_NULL` (function, line 589) `ASSERT_NULL(line_get_key_value((char[])`
  - `ASSERT_NULL` (function, line 591) `ASSERT_NULL(line_get_key_value((char[])`
  - `TEST` (function, line 634) `TEST(hexdump)`
  - `ASSERT_NOT_NULL` (function, line 649) `ASSERT_NOT_NULL(hex = hexdump((uint8_t[])`
  - `_printf_` (function, line 654) `_printf_(1, 2) static void test_printf_one(const char *format, ...)`
  - `TEST` (function, line 682) `TEST(xvasprintf_status)`
  - `test_printf_one` (function, line 726) `test_printf_one("%.6s", (char[])`
  - `test_printf_one` (function, line 728) `test_printf_one("%.6ls", (wchar_t[])`
  - `TEST` (function, line 804) `TEST(efi_memchr)`
  - `TEST` (function, line 817) `TEST(efi_memcmp)`
  - `TEST` (function, line 835) `TEST(efi_memcpy)`
  - `TEST` (function, line 854) `TEST(efi_memset)`
  - `TEST` (function, line 869) `TEST(efi_strspn)`
  - `TEST` (function, line 879) `TEST(efi_strcspn)`
  - `ASSERT_PTR_EQ` (function, line 71) `ASSERT_PTR_EQ(strtolower8(s), s);`
  - `ASSERT_TRUE` (function, line 204) `ASSERT_TRUE(streq8(buf, "123"));`
  - `free` (function, line 260) `free(s);`
  - `TEST_FNMATCH_ONE` (function, line 434) `TEST_FNMATCH_ONE("", "", true);`
  - `TEST_FNMATCH_ONE_MAY_SKIP_LIBC` (function, line 464) `TEST_FNMATCH_ONE_MAY_SKIP_LIBC("[1\\]] [1\\]]", "1 ]", true);`
  - `ASSERT_FALSE` (function, line 493) `ASSERT_FALSE(parse_number8(NULL, &u, NULL));`
  - `printf` (function, line 630) `printf("%s = %s\n", key, value);`
  - `va_start` (function, line 658) `va_start(ap, format);`
  - `va_copy` (function, line 660) `va_copy(ap_efi, ap);`
  - `ASSERT_OK` (function, line 663) `ASSERT_OK(r = vasprintf(&buf, format, ap));`
  - `log_info` (function, line 664) `log_info("/* %s(%s) -> \"%.100s\" */", __func__, format, buf);`
  - `va_end` (function, line 678) `va_end(ap);`
  - `DEFINE_TEST_MAIN` (function, line 892) `DEFINE_TEST_MAIN(LOG_INFO);`
  - `TEST_FNMATCH_ONE_FULL` (macro, line 412) `#define TEST_FNMATCH_ONE_FULL(pattern, haystack, expect, skip_libc)`
  - `TEST_FNMATCH_ONE` (macro, line 419) `#define TEST_FNMATCH_ONE(pattern, haystack, expect)`
  - `TEST_FNMATCH_ONE_MAY_SKIP_LIBC` (macro, line 424) `#define TEST_FNMATCH_ONE_MAY_SKIP_LIBC(pattern, haystack, expect)`
  - `TEST_FNMATCH_ONE_MAY_SKIP_LIBC` (macro, line 429) `#define TEST_FNMATCH_ONE_MAY_SKIP_LIBC(pattern, haystack, expect)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/fileio.h`, `src/boot/efi-string.h`, `src/shared/tests.h`

## src/boot/ticks.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ticks_read_arch` (function, line 8) `static uint64_t ticks_read_arch(void)`
  - `ticks_freq_arch` (function, line 18) `static uint64_t ticks_freq_arch(void)`
  - `ticks_read_arch` (function, line 52) `static uint64_t ticks_read_arch(void)`
  - `ticks_freq_arch` (function, line 58) `static uint64_t ticks_freq_arch(void)`
  - `ticks_read_arch` (function, line 66) `static uint64_t ticks_read_arch(void)`
  - `ticks_freq_arch` (function, line 70) `static uint64_t ticks_freq_arch(void)`
  - `ticks_freq` (function, line 76) `static uint64_t ticks_freq(void)`
  - `time_usec` (function, line 99) `uint64_t time_usec(void)`
  - `__builtin_ia32_rdtsc` (function, line 15) `return __builtin_ia32_rdtsc();`
  - `__cpuid` (function, line 32) `__cpuid(0x15, denominator, numerator, crystal_hz, edx);`
  - `volatile` (function, line 55) `asm volatile("mrs %0, cntvct_el0" : "=r"(val));`
- Depends on: `src/boot/ticks.h`, `src/boot/vmm.h`

## src/boot/ticks.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `time_usec` (function, line 5) `uint64_t time_usec(void);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/efi-efivars.c`, `src/boot/ticks.c`

## src/boot/ubsan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SourceLocation` (struct, line 5)
  - `log_error` (function, line 18) `log_error("systemd-boot: %s in %s@%u:%u", \ __func__, \ location->filename, \ location->line, \ location->column);`
  - `freeze` (function, line 23) `freeze();`
  - `UNARY_HANDLER` (function, line 28) `UNARY_HANDLER(load_invalid_value);`
  - `BINARY_HANDLER` (function, line 34) `BINARY_HANDLER(add_overflow);`
  - `HANDLER` (function, line 42) `HANDLER(builtin_unreachable, SourceLocation *location);`
  - `HANDLER` (macro, line 14) `#define HANDLER(name, ...)`
  - `UNARY_HANDLER` (macro, line 25) `#define UNARY_HANDLER(name)`
  - `BINARY_HANDLER` (macro, line 27) `#define BINARY_HANDLER(name)`
- Depends on: `src/boot/efi-log.h`

## src/boot/url-discovery.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `disk_get_url` (function, line 7) `char16_t *disk_get_url(EFI_HANDLE *handle)`
  - `xstrn8_to_16` (function, line 26) `return xstrn8_to_16(udp->Uri, dp->Length);`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-string.h`, `src/boot/proto/device-path.h`, `src/boot/url-discovery.h`

## src/boot/url-discovery.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `disk_get_url` (function, line 5) `char16_t *disk_get_url(EFI_HANDLE *handle);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/export-vars.c`, `src/boot/stub.c`, `src/boot/url-discovery.c`

## src/boot/util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `free` (function, line 16) `void free(void *p)`
  - `convert_efi_path` (function, line 29) `void convert_efi_path(char16_t *path)`
  - `xstr8_to_path` (function, line 47) `char16_t *xstr8_to_path(const char *str8)`
  - `shall_be_whitespace` (function, line 54) `static bool shall_be_whitespace(char16_t c)`
  - `mangle_stub_cmdline` (function, line 58) `char16_t* mangle_stub_cmdline(char16_t *cmdline)`
  - `chunked_read` (function, line 84) `EFI_STATUS chunked_read(EFI_FILE *file, size_t *size, void *buf)`
  - `file_handle_read` (function, line 122) `EFI_STATUS file_handle_read(
                EFI_FILE *handle,
                uint64_t offset,
 ...`
  - `file_read` (function, line 175) `EFI_STATUS file_read(
                EFI_FILE *dir,
                const char16_t *name,
      ...`
  - `set_attribute_safe` (function, line 197) `void set_attribute_safe(size_t attr)`
  - `print_at` (function, line 208) `void print_at(size_t x, size_t y, size_t attr, const char16_t *str)`
  - `clear_screen` (function, line 215) `void clear_screen(size_t attr)`
  - `sort_pointer_array` (function, line 221) `void sort_pointer_array(
                void **array,
                size_t n_members,
        ...`
  - `get_file_info` (function, line 247) `EFI_STATUS get_file_info(EFI_FILE *handle, EFI_FILE_INFO **ret, size_t *ret_size)`
  - `readdir` (function, line 274) `EFI_STATUS readdir(
                EFI_FILE *handle,
                EFI_FILE_INFO **buffer,
   ...`
  - `is_ascii` (function, line 315) `bool is_ascii(const char16_t *f)`
  - `strv_free` (function, line 326) `char16_t **strv_free(char16_t **l)`
  - `open_directory` (function, line 336) `EFI_STATUS open_directory(
                EFI_FILE *root,
                const char16_t *path,
...`
  - `__attribute__` (function, line 363) `__attribute__((noinline)) void notify_debugger(const char *identity, volatile bool wait)`
  - `inb` (function, line 385) `static uint8_t inb(uint16_t port)`
  - `outb` (function, line 390) `static void outb(uint16_t port, uint8_t value)`
  - `beep` (function, line 394) `void beep(unsigned beep_count)`
  - `open_volume` (function, line 434) `EFI_STATUS open_volume(EFI_HANDLE device, EFI_FILE **ret_file)`
  - `find_configuration_table` (function, line 453) `void *find_configuration_table(const EFI_GUID *guid)`
  - `remove_boot_count` (function, line 461) `static void remove_boot_count(char16_t *path)`
  - `get_extra_dir` (function, line 489) `char16_t *get_extra_dir(const EFI_DEVICE_PATH *file_path)`
  - `xmalloc` (function, line 513) `void *xmalloc(size_t size)`
  - `xmalloc_aligned_pages` (function, line 519) `Pages xmalloc_aligned_pages(
                EFI_ALLOCATE_TYPE type,
                EFI_MEMORY_T...`
  - `free_and_xstrdup16` (function, line 564) `bool free_and_xstrdup16(char16_t **p, const char16_t *s)`
  - `url_replace_last_component` (function, line 585) `char16_t *url_replace_last_component(const char16_t *url, const char16_t *filename)`
  - `assert_se` (function, line 24) `assert_se(BS->FreePool(p) == EFI_SUCCESS);`
  - `assert` (function, line 31) `assert(path);`
  - `memzero` (function, line 167) `memzero(buf + size, extra);`
  - `log_wait` (function, line 217) `log_wait();`
  - `mfree` (function, line 333) `return mfree(l);`
  - `printf` (function, line 366) `printf("%s@%p %s\n", identity, __executable_start, GIT_VERSION);`
  - `volatile` (function, line 377) `asm volatile("wfi");`
  - `strcpy16` (function, line 486) `strcpy16(prefix_end, tail);`
  - `xasprintf` (function, line 511) `return xasprintf("%ls.extra.d", file_path_str);`
  - `FILE_READ_MAX` (macro, line 15) `#define FILE_READ_MAX`
- Depends on: `src/boot/device-path-util.h`, `src/boot/efi-log.h`, `src/boot/efi-string.h`, `src/boot/proto/device-path.h`, `src/boot/proto/simple-text-io.h`, `src/boot/util.h`, `src/fundamental/memory-util-fundamental.h`, `src/fundamental/string-util-fundamental.h`

## src/boot/util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Pages` (struct, line 73)
  - `freep` (function, line 17) `static inline void freep(void *p)`
  - `_alloc_` (function, line 26) `_malloc_ _alloc_(1) _returns_nonnull_ _warn_unused_result_
static inline void *xcalloc(size_t size)`
  - `_alloc_` (function, line 33) `_malloc_ _alloc_(1, 2) _returns_nonnull_ _warn_unused_result_
static inline void *xcalloc_multipl...`
  - `_alloc_` (function, line 39) `_malloc_ _alloc_(1, 2) _returns_nonnull_ _warn_unused_result_
static inline void *xmalloc_multipl...`
  - `_alloc_` (function, line 47) `_malloc_ _alloc_(3) _returns_nonnull_ _warn_unused_result_
static inline void *xrealloc(void *p, ...`
  - `_alloc_` (function, line 62) `_malloc_ _alloc_(2) _returns_nonnull_ _warn_unused_result_
static inline void* xmemdup(const void...`
  - `cleanup_pages` (function, line 77) `static inline void cleanup_pages(Pages *p)`
  - `xmalloc_pages` (function, line 89) `static inline Pages xmalloc_pages(
                EFI_ALLOCATE_TYPE type, EFI_MEMORY_TYPE memory...`
  - `xmalloc_initrd_pages` (function, line 105) `static inline Pages xmalloc_initrd_pages(size_t n_pages)`
  - `file_closep` (function, line 142) `static inline void file_closep(EFI_FILE **handle)`
  - `unload_imagep` (function, line 151) `static inline void unload_imagep(EFI_HANDLE *image)`
  - `POINTER_TO_PHYSICAL_ADDRESS` (function, line 185) `static inline EFI_PHYSICAL_ADDRESS POINTER_TO_PHYSICAL_ADDRESS(const void *p)`
  - `PHYSICAL_ADDRESS_TO_POINTER` (function, line 188) `static inline void *PHYSICAL_ADDRESS_TO_POINTER(EFI_PHYSICAL_ADDRESS addr)`
  - `efi_main` (function, line 217) `EFIAPI EFI_STATUS efi_main(EFI_HANDLE image, EFI_SYSTEM_TABLE *system_table)`
  - `beep` (function, line 231) `static inline void beep(unsigned beep_count)`
  - `efi_guid_equal` (function, line 235) `static inline bool efi_guid_equal(const EFI_GUID *a, const EFI_GUID *b)`
  - `free` (function, line 15) `void free(void *p);`
  - `memzero` (function, line 30) `memzero(t, size);`
  - `assert_se` (function, line 36) `assert_se(MUL_ASSIGN_SAFE(&size, n));`
  - `xcalloc` (function, line 37) `return xcalloc(size);`
  - `xmalloc` (function, line 43) `return xmalloc(size);`
  - `assert` (function, line 49) `assert(p || old_size == 0);`
  - `memcpy` (function, line 56) `memcpy(t, p, size);`
  - `free_and_xstrdup16` (function, line 70) `bool free_and_xstrdup16(char16_t **p, const char16_t *s);`
  - `xmalloc_aligned_pages` (function, line 98) `Pages xmalloc_aligned_pages( EFI_ALLOCATE_TYPE type, EFI_MEMORY_TYPE memory_type, size_t n_pages, size_t alignment, EFI_PHYSICAL_ADDRESS addr);`
  - `convert_efi_path` (function, line 134) `void convert_efi_path(char16_t *path);`
  - `xstr8_to_path` (function, line 136) `char16_t *xstr8_to_path(const char *str8);`
  - `mangle_stub_cmdline` (function, line 137) `char16_t *mangle_stub_cmdline(char16_t *cmdline);`
  - `chunked_read` (function, line 138) `EFI_STATUS chunked_read(EFI_FILE *file, size_t *size, void *buf);`
  - `file_read` (function, line 140) `EFI_STATUS file_read(EFI_FILE *dir, const char16_t *name, uint64_t offset, size_t size, char **ret, size_t *ret_size);`
  - `file_handle_read` (function, line 141) `EFI_STATUS file_handle_read(EFI_FILE *handle, uint64_t offset, size_t size, char **ret, size_t *ret_size);`
  - `set_attribute_safe` (function, line 161) `void set_attribute_safe(size_t attr);`
  - `print_at` (function, line 163) `void print_at(size_t x, size_t y, size_t attr, const char16_t *str);`
  - `clear_screen` (function, line 164) `void clear_screen(size_t attr);`
  - `int` (function, line 165) `typedef int (*compare_pointer_func_t)(const void *a, const void *b);`
  - `sort_pointer_array` (function, line 167) `void sort_pointer_array(void **array, size_t n_members, compare_pointer_func_t compare);`
  - `get_file_info` (function, line 168) `EFI_STATUS get_file_info(EFI_FILE *handle, EFI_FILE_INFO **ret, size_t *ret_size);`
  - `readdir` (function, line 170) `EFI_STATUS readdir(EFI_FILE *handle, EFI_FILE_INFO **buffer, size_t *buffer_size);`
  - `is_ascii` (function, line 171) `bool is_ascii(const char16_t *f);`
  - `strv_free` (function, line 173) `char16_t **strv_free(char16_t **l);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 175) `DEFINE_TRIVIAL_CLEANUP_FUNC(char16_t**, strv_free);`
  - `open_directory` (function, line 179) `EFI_STATUS open_directory(EFI_FILE *root_dir, const char16_t *path, EFI_FILE **ret);`
  - `notify_debugger` (function, line 198) `void notify_debugger(const char *identity, bool wait);`
  - `__stack_chk_guard_init` (function, line 221) `__stack_chk_guard_init();`
  - `log_wait` (function, line 224) `log_wait();`
  - `open_volume` (function, line 233) `EFI_STATUS open_volume(EFI_HANDLE device, EFI_FILE **ret_file);`
  - `find_configuration_table` (function, line 239) `void *find_configuration_table(const EFI_GUID *guid);`
  - `get_extra_dir` (function, line 241) `char16_t *get_extra_dir(const EFI_DEVICE_PATH *file_path);`
  - `url_replace_last_component` (function, line 263) `char16_t *url_replace_last_component(const char16_t *url, const char16_t *filename);`
  - `__executable_start` (variable, line 12) `extern uint8_t __executable_start[];`
  - `_cleanup_free_` (macro, line 21) `#define _cleanup_free_`
  - `xnew` (macro, line 67) `#define xnew(type, n)`
  - `xnew0` (macro, line 69) `#define xnew0(type, n)`
  - `_cleanup_pages_` (macro, line 87) `#define _cleanup_pages_`
  - `_cleanup_file_close_` (macro, line 149) `#define _cleanup_file_close_`
  - `GUID_FORMAT_STR` (macro, line 158) `#define GUID_FORMAT_STR`
  - `GUID_FORMAT_VAL` (macro, line 159) `#define GUID_FORMAT_VAL(g)`
  - `_cleanup_strv_free_` (macro, line 177) `#define _cleanup_strv_free_`
  - `_realign_stack_` (macro, line 206) `#  define _realign_stack_`
  - `_realign_stack_` (macro, line 208) `#  define _realign_stack_`
  - `DEFINE_EFI_MAIN_FUNCTION` (macro, line 210) `#define DEFINE_EFI_MAIN_FUNCTION(func, identity, wait_for_debugger)`
  - `be16toh` (macro, line 245) `#  define be16toh(x)`
  - `be32toh` (macro, line 246) `#  define be32toh(x)`
  - `le16toh` (macro, line 247) `#  define le16toh(x)`
  - `le32toh` (macro, line 248) `#  define le32toh(x)`
  - `bswap_16` (macro, line 252) `#define bswap_16(x)`
  - `bswap_32` (macro, line 254) `#define bswap_32(x)`
  - `xnew0` (macro, line 259) `#define xnew0(type, n)`
- Depends on: `src/basic/alloc-util.h`, `src/boot/efi.h`, `src/boot/proto/file-io.h`, `src/fundamental/memory-util-fundamental.h`
- Imported by: `src/boot/boot-secret.c`, `src/boot/boot.c`, `src/boot/chid.c`, `src/boot/cpio.c`, `src/boot/device-path-util.c`, `src/boot/devicetree.c`, `src/boot/drivers.c`, `src/boot/edid.c`, `src/boot/efi-efivars.c`, `src/boot/efi-log.c`, `src/boot/efi-string.c`, `src/boot/export-vars.c`, `src/boot/initrd.c`, `src/boot/line-edit.c`, `src/boot/linux.c`, `src/boot/linux_x86.c`, `src/boot/measure.c`, `src/boot/part-discovery.c`, `src/boot/pe.c`, `src/boot/random-seed.c`, `src/boot/secure-boot.c`, `src/boot/shim.c`, `src/boot/smbios.c`, `src/boot/splash.c`, `src/boot/stub.c`, `src/boot/sysfail.c`, `src/boot/util.c`, `src/boot/vmm.c`, `src/fundamental/chid-fundamental.c`, `src/fundamental/edid-fundamental.h`

## src/boot/vmm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_direct_boot` (function, line 24) `bool is_direct_boot(EFI_HANDLE device)`
  - `order` (function, line 52) `*
 * Recent OVMF builds store the qemu boot order (as specified using the bootindex property on t...`
  - `cpuid_in_hypervisor` (function, line 120) `static bool cpuid_in_hypervisor(void)`
  - `in_hypervisor` (function, line 137) `bool in_hypervisor(void)`
  - `cpuid_leaf` (function, line 148) `static uint32_t cpuid_leaf(uint32_t eax, char ret_sig[static 13], bool swapped)`
  - `msr` (function, line 162) `static uint64_t msr(uint32_t index)`
  - `detect_hyperv_cvm` (function, line 174) `static bool detect_hyperv_cvm(uint32_t isoltype)`
  - `detect_sev` (function, line 198) `static bool detect_sev(void)`
  - `detect_tdx` (function, line 226) `static bool detect_tdx(void)`
  - `is_confidential_vm` (function, line 247) `bool is_confidential_vm(void)`
  - `assert` (function, line 66) `assert(ret_vmm_dev);`
  - `assert_not_reached` (function, line 118) `assert_not_reached();`
  - `__cpuid_count` (function, line 154) `else __cpuid_count(eax, 0, eax, sig[0], sig[1], sig[2]);`
  - `memcpy` (function, line 156) `memcpy(ret_sig, sig, sizeof(sig));`
  - `volatile` (function, line 167) `asm volatile ("rdmsr" : "=a"(low), "=d"(high) : "c"(index) : "memory");`
  - `__cpuid` (function, line 186) `__cpuid(CPUID_HYPERV_FEATURES, eax, ebx, ecx, edx);`
  - `QEMU_KERNEL_LOADER_FS_MEDIA_GUID` (macro, line 16) `#define QEMU_KERNEL_LOADER_FS_MEDIA_GUID`
  - `VMM_BOOT_ORDER_GUID` (macro, line 19) `#define VMM_BOOT_ORDER_GUID`
- Depends on: `src/boot/device-path-util.h`, `src/boot/drivers.h`, `src/boot/efi-efivars.h`, `src/boot/efi-string.h`, `src/boot/proto/device-path.h`, `src/boot/smbios.h`, `src/boot/util.h`, `src/boot/vmm.h`, `src/fundamental/confidential-virt-fundamental.h`

## src/boot/vmm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `is_direct_boot` (function, line 5) `bool is_direct_boot(EFI_HANDLE device);`
  - `vmm_open` (function, line 7) `EFI_STATUS vmm_open(EFI_HANDLE *ret_vmm_dev, EFI_FILE **ret_vmm_dir);`
  - `in_hypervisor` (function, line 8) `bool in_hypervisor(void);`
  - `is_confidential_vm` (function, line 10) `bool is_confidential_vm(void);`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/efi-log.c`, `src/boot/secure-boot.c`, `src/boot/stub.c`, `src/boot/ticks.c`, `src/boot/vmm.c`
