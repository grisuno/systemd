# Subsystem: boot

## src/boot/addon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `efi_main` (function, line 13) `EFIAPI EFI_STATUS efi_main(EFI_HANDLE image, EFI_SYSTEM_TABLE *system_table)`

## src/boot/bcd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SubkeyFastEntry` (struct, line 71)
  - `get_subkey` (function, line 107) `static const Key *get_subkey(const uint8_t *bcd, uint32_t bcd_len, uint32_t offset, const char *n...`
  - `get_key_value` (function, line 161) `static const KeyValue *get_key_value(const uint8_t *bcd, uint32_t bcd_len, const Key *key, const ...`
  - `get_bcd_title` (function, line 221) `char16_t *get_bcd_title(uint8_t *bcd, size_t bcd_len)`
  - `HIVE_CELL_OFFSET` (macro, line 47)
  - `BAD_OFFSET` (macro, line 95)
  - `BAD_STRUCT` (macro, line 98)
  - `BAD_ARRAY` (macro, line 101)

## src/boot/bcd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `BOOT_SECRET_MIXIN_PATH` (macro, line 9)

## src/boot/boot-secret.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BOOT_SECRET_SIZE` (macro, line 7)

## src/boot/boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BootEntry` (struct, line 100)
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
  - `SD_MAGIC` (macro, line 41)
  - `LOADER_TYPE_ALLOW_EDITOR` (macro, line 68)
  - `LOADER_TYPE_ALLOW_EDITOR_IN_SB` (macro, line 71)
  - `LOADER_TYPE_MAY_AUTO_SELECT` (macro, line 74)
  - `LOADER_TYPE_BUMP_COUNTERS` (macro, line 77)
  - `LOADER_TYPE_PROCESS_RANDOM_SEED` (macro, line 80)
  - `LOADER_TYPE_SAVE_ENTRY` (macro, line 83)
  - `BLOCK_IO_BUFFER_SIZE` (macro, line 2144)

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

## src/boot/chid.h
- Layer: utility
- Doc: SPDX-License-Identifier: BSD-3-Clause
- Language: h
- Symbols:
  - `Device` (struct, line 31)
  - `device_get_name` (function, line 61) `static inline const char* device_get_name(const void *base, const Device *device)`
  - `device_get_compatible` (function, line 76) `static inline const char* device_get_compatible(const void *base, const Device *device)`
  - `device_get_fwid` (function, line 88) `static inline const char* device_get_fwid(const void *base, const Device *device)`
  - `DEVICE_SIZE_FROM_DESCRIPTOR` (macro, line 22)
  - `DEVICE_TYPE_FROM_DESCRIPTOR` (macro, line 24)
  - `DEVICE_MAKE_DESCRIPTOR` (macro, line 25)
  - `DEVICE_DESCRIPTOR_DEVICETREE` (macro, line 26)
  - `DEVICE_DESCRIPTOR_UEFI_FW` (macro, line 28)
  - `DEVICE_DESCRIPTOR_EOL` (macro, line 29)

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
  - `SYSTEM_FONT_WIDTH` (macro, line 6)
  - `SYSTEM_FONT_HEIGHT` (macro, line 8)
  - `HORIZONTAL_MAX_OK` (macro, line 9)
  - `VERTICAL_MAX_OK` (macro, line 10)
  - `VIEWPORT_RATIO` (macro, line 11)

## src/boot/console.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `KEYPRESS` (macro, line 13)
  - `KEYCHAR` (macro, line 15)
  - `CHAR_CTRL` (macro, line 16)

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

## src/boot/cpio.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/boot/device-path-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `device_path_next_node` (function, line 13) `static inline EFI_DEVICE_PATH *device_path_next_node(const EFI_DEVICE_PATH *dp)`
  - `device_path_is_end` (function, line 18) `static inline bool device_path_is_end(const EFI_DEVICE_PATH *dp)`
  - `DEVICE_PATH_END_NODE` (macro, line 23)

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
  - `FDT_V1_SIZE` (macro, line 6)

## src/boot/devicetree.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `devicetree_state` (struct, line 6)
  - `FdtHeader` (struct, line 20)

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

## src/boot/drivers.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/boot/edid.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `edid_get_discovered_panel_id` (function, line 6) `EFI_STATUS edid_get_discovered_panel_id(char16_t **ret_panel)`

## src/boot/edid.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/boot/efi-efivars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `efivar_get_raw` (function, line 26) `static inline EFI_STATUS efivar_get_raw(const EFI_GUID *vendor, const char16_t *name, void **ret_...`
  - `LOADER_GUID` (macro, line 12)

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

## src/boot/efi-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EfiFwHeader` (struct, line 15)
  - `FWHEADERMAGIC` (macro, line 5)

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

## src/boot/efi-log.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `STACK_PROTECTOR_RANDOM` (macro, line 14)
  - `STACK_PROTECTOR_RANDOM` (macro, line 17)
  - `__stack_chk_guard_init` (macro, line 18)
  - `log_full` (macro, line 44)
  - `log_debug` (macro, line 47)
  - `log_info` (macro, line 49)
  - `log_notice` (macro, line 50)
  - `log_warning` (macro, line 51)
  - `log_error` (macro, line 52)
  - `log_emergency` (macro, line 53)
  - `log_debug_status` (macro, line 54)
  - `log_info_status` (macro, line 56)
  - `log_notice_status` (macro, line 57)
  - `log_warning_status` (macro, line 58)
  - `log_error_status` (macro, line 59)
  - `log_emergency_status` (macro, line 60)
  - `log_oom` (macro, line 61)
  - `log_hexdump` (macro, line 65)

## src/boot/efi-string-table.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 6)
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 12)
  - `_DEFINE_STRING_TABLE_LOOKUP` (macro, line 22)
  - `DEFINE_STRING_TABLE_LOOKUP` (macro, line 26)
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 28)
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 29)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (macro, line 30)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 31)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 32)

## src/boot/efi-string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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
  - `xnew` (macro, line 13)
  - `xmalloc` (macro, line 14)
  - `DEFINE_STRNLEN` (macro, line 22)
  - `TOLOWER` (macro, line 39)
  - `DEFINE_STRTOLOWER` (macro, line 45)
  - `DEFINE_STRNCASECMP` (macro, line 57)
  - `DEFINE_STRCPY` (macro, line 84)
  - `DEFINE_STRCHR` (macro, line 106)
  - `DEFINE_STRNDUP` (macro, line 123)
  - `DEFINE_PARSE_NUMBER` (macro, line 390)
  - `NOERR` (macro, line 541)
  - `NULLSTR` (macro, line 742)
  - `wcsnlen` (macro, line 743)
  - `NULLSTR` (macro, line 745)
  - `memchr` (macro, line 1062)
  - `memcmp` (macro, line 1063)
  - `memcpy` (macro, line 1064)
  - `memset` (macro, line 1065)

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
  - `_gnu_printf_` (macro, line 125)
  - `_gnu_printf_` (macro, line 127)
  - `printf` (macro, line 136)
  - `xasprintf` (macro, line 137)
  - `PRI64_PREFIX` (macro, line 143)
  - `PRI64_PREFIX` (macro, line 145)
  - `PRI64_PREFIX` (macro, line 147)
  - `PRIi32` (macro, line 151)
  - `PRIu32` (macro, line 153)
  - `PRIx32` (macro, line 154)
  - `PRIX32` (macro, line 155)
  - `PRIiPTR` (macro, line 156)
  - `PRIuPTR` (macro, line 157)
  - `PRIxPTR` (macro, line 158)
  - `PRIXPTR` (macro, line 159)
  - `PRIi64` (macro, line 160)
  - `PRIu64` (macro, line 161)
  - `PRIx64` (macro, line 162)
  - `PRIX64` (macro, line 163)
  - `memchr` (macro, line 169)
  - `memcmp` (macro, line 170)
  - `memcpy` (macro, line 171)
  - `memset` (macro, line 172)

## src/boot/efi.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec` (struct, line 54)
  - `EFIAPI` (macro, line 67)
  - `EFIAPI` (macro, line 69)
  - `EFI_ERROR_MASK` (macro, line 73)
  - `EFI_ERROR_MASK` (macro, line 75)
  - `EFI_STATUS_IS_ERROR` (macro, line 79)
  - `EFIWARN` (macro, line 81)
  - `EFIERR` (macro, line 83)
  - `EFI_SUCCESS` (macro, line 84)
  - `EFI_WARN_UNKNOWN_GLYPH` (macro, line 86)
  - `EFI_WARN_DELETE_FAILURE` (macro, line 87)
  - `EFI_WARN_WRITE_FAILURE` (macro, line 88)
  - `EFI_WARN_BUFFER_TOO_SMALL` (macro, line 89)
  - `EFI_WARN_STALE_DATA` (macro, line 90)
  - `EFI_WARN_FILE_SYSTEM` (macro, line 91)
  - `EFI_WARN_RESET_REQUIRED` (macro, line 92)
  - `EFI_LOAD_ERROR` (macro, line 93)
  - `EFI_INVALID_PARAMETER` (macro, line 95)
  - `EFI_UNSUPPORTED` (macro, line 96)
  - `EFI_BAD_BUFFER_SIZE` (macro, line 97)
  - `EFI_BUFFER_TOO_SMALL` (macro, line 98)
  - `EFI_NOT_READY` (macro, line 99)
  - `EFI_DEVICE_ERROR` (macro, line 100)
  - `EFI_WRITE_PROTECTED` (macro, line 101)
  - `EFI_OUT_OF_RESOURCES` (macro, line 102)
  - `EFI_VOLUME_CORRUPTED` (macro, line 103)
  - `EFI_VOLUME_FULL` (macro, line 104)
  - `EFI_NO_MEDIA` (macro, line 105)
  - `EFI_MEDIA_CHANGED` (macro, line 106)
  - `EFI_NOT_FOUND` (macro, line 107)
  - `EFI_ACCESS_DENIED` (macro, line 108)
  - `EFI_NO_RESPONSE` (macro, line 109)
  - `EFI_NO_MAPPING` (macro, line 110)
  - `EFI_TIMEOUT` (macro, line 111)
  - `EFI_NOT_STARTED` (macro, line 112)
  - `EFI_ALREADY_STARTED` (macro, line 113)
  - `EFI_ABORTED` (macro, line 114)
  - `EFI_ICMP_ERROR` (macro, line 115)
  - `EFI_TFTP_ERROR` (macro, line 116)
  - `EFI_PROTOCOL_ERROR` (macro, line 117)
  - `EFI_INCOMPATIBLE_VERSION` (macro, line 118)
  - `EFI_SECURITY_VIOLATION` (macro, line 119)
  - `EFI_CRC_ERROR` (macro, line 120)
  - `EFI_END_OF_MEDIA` (macro, line 121)
  - `EFI_ERROR_RESERVED_29` (macro, line 122)
  - `EFI_ERROR_RESERVED_30` (macro, line 123)
  - `EFI_END_OF_FILE` (macro, line 124)
  - `EFI_INVALID_LANGUAGE` (macro, line 125)
  - `EFI_COMPROMISED_DATA` (macro, line 126)
  - `EFI_IP_ADDRESS_CONFLICT` (macro, line 127)
  - `EFI_HTTP_ERROR` (macro, line 128)
  - `EFI_GLOBAL_VARIABLE_GUID` (macro, line 132)
  - `EFI_FILE_INFO_GUID` (macro, line 133)
  - `EFI_CUSTOM_MODE_ENABLE_GUID` (macro, line 134)
  - `EFI_SYSTEM_RESOURCE_TABLE_GUID` (macro, line 137)
  - `ESRT_FW_TYPE_UNKNOWN` (macro, line 141)
  - `ESRT_FW_TYPE_SYSTEMFIRMWARE` (macro, line 142)
  - `ESRT_FW_TYPE_DEVICEFIRMWARE` (macro, line 143)
  - `ESRT_FW_TYPE_UEFIDRIVER` (macro, line 144)
  - `LAST_ATTEMPT_STATUS_SUCCESS` (macro, line 145)
  - `EVT_TIMER` (macro, line 147)
  - `EVT_RUNTIME` (macro, line 149)
  - `EVT_NOTIFY_WAIT` (macro, line 150)
  - `EVT_NOTIFY_SIGNAL` (macro, line 151)
  - `EVT_SIGNAL_EXIT_BOOT_SERVICES` (macro, line 152)
  - `EVT_SIGNAL_VIRTUAL_ADDRESS_CHANGE` (macro, line 153)
  - `EFI_OPEN_PROTOCOL_BY_HANDLE_PROTOCOL` (macro, line 154)
  - `EFI_OPEN_PROTOCOL_GET_PROTOCOL` (macro, line 156)
  - `EFI_OPEN_PROTOCOL_TEST_PROTOCOL` (macro, line 157)
  - `EFI_OPEN_PROTOCOL_BY_CHILD_CONTROLLER` (macro, line 158)
  - `EFI_OPEN_PROTOCOL_BY_DRIVER` (macro, line 159)
  - `EFI_OPEN_PROTOCOL_EXCLUSIVE` (macro, line 160)
  - `EFI_VARIABLE_NON_VOLATILE` (macro, line 161)
  - `EFI_VARIABLE_BOOTSERVICE_ACCESS` (macro, line 163)
  - `EFI_VARIABLE_RUNTIME_ACCESS` (macro, line 164)
  - `EFI_VARIABLE_HARDWARE_ERROR_RECORD` (macro, line 165)
  - `EFI_VARIABLE_AUTHENTICATED_WRITE_ACCESS` (macro, line 166)
  - `EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS` (macro, line 167)
  - `EFI_VARIABLE_APPEND_WRITE` (macro, line 168)
  - `EFI_VARIABLE_ENHANCED_AUTHENTICATED_ACCESS` (macro, line 169)
  - `EFI_TIME_ADJUST_DAYLIGHT` (macro, line 170)
  - `EFI_TIME_IN_DAYLIGHT` (macro, line 172)
  - `EFI_UNSPECIFIED_TIMEZONE` (macro, line 173)
  - `EFI_OS_INDICATIONS_BOOT_TO_FW_UI` (macro, line 174)
  - `EFI_OS_INDICATIONS_TIMESTAMP_REVOCATION` (macro, line 176)
  - `EFI_OS_INDICATIONS_FILE_CAPSULE_DELIVERY_SUPPORTED` (macro, line 177)
  - `EFI_OS_INDICATIONS_FMP_CAPSULE_SUPPORTED` (macro, line 178)
  - `EFI_OS_INDICATIONS_CAPSULE_RESULT_VAR_SUPPORTED` (macro, line 179)
  - `EFI_OS_INDICATIONS_START_OS_RECOVERY` (macro, line 180)
  - `EFI_OS_INDICATIONS_START_PLATFORM_RECOVERY` (macro, line 181)
  - `EFI_OS_INDICATIONS_JSON_CONFIG_DATA_REFRESH` (macro, line 182)
  - `EFI_PAGE_SIZE` (macro, line 183)
  - `EFI_SIZE_TO_PAGES` (macro, line 185)

## src/boot/export-vars.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `export_common_variables` (function, line 10) `void export_common_variables(EFI_LOADED_IMAGE_PROTOCOL *loaded_image)`

## src/boot/export-vars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/boot/fuzz-bcd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/boot/fuzz-efi-osrel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `SEP_LEN` (macro, line 6)

## src/boot/fuzz-efi-printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 36) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `PRINTF_ONE` (macro, line 30)

## src/boot/fuzz-efi-string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memdup_str16` (function, line 6) `static char16_t *memdup_str16(const uint8_t *data, size_t size)`
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `DO_NOT_OPTIMIZE` (function, line 31) `DO_NOT_OPTIMIZE(parse_number8(str8, &(uint64_t)`
  - `DO_NOT_OPTIMIZE` (function, line 35) `DO_NOT_OPTIMIZE(parse_number16(str16, &(uint64_t)`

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

## src/boot/graphics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `LINUX_INITRD_MEDIA_GUID` (macro, line 8)

## src/boot/initrd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cleanup_initrd` (function, line 11) `static inline void cleanup_initrd(EFI_HANDLE *initrd_handle)`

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

## src/boot/line-edit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/boot/linux.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/boot/linux.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/boot/linux_x86.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `linux_efi_handover` (function, line 102) `static void linux_efi_handover(EFI_HANDLE parent, uintptr_t kernel, BootParams *params)`
  - `linux_exec_efi_handover` (function, line 123) `EFI_STATUS linux_exec_efi_handover(
                EFI_HANDLE parent,
                const char...`
  - `KERNEL_SECTOR_SIZE` (macro, line 18)
  - `BOOT_FLAG_MAGIC` (macro, line 20)
  - `SETUP_MAGIC` (macro, line 21)
  - `SETUP_VERSION_2_11` (macro, line 22)
  - `SETUP_VERSION_2_12` (macro, line 23)
  - `SETUP_VERSION_2_15` (macro, line 24)
  - `CMDLINE_PTR_MAX` (macro, line 25)
  - `__regparm0__` (macro, line 95)
  - `__regparm0__` (macro, line 97)

## src/boot/measure.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/boot/part-discovery.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_gpt` (function, line 32) `static bool verify_gpt(/* const */ GptHeader *h, EFI_LBA lba_expected)`
  - `try_gpt` (function, line 72) `static EFI_STATUS try_gpt(
                const EFI_GUID *type,
                EFI_BLOCK_IO_PRO...`
  - `find_device` (function, line 175) `static EFI_STATUS find_device(const EFI_GUID *type, EFI_HANDLE *device, EFI_DEVICE_PATH **ret_dev...`
  - `partition_open` (function, line 263) `EFI_STATUS partition_open(const EFI_GUID *type, EFI_HANDLE *device, EFI_HANDLE *ret_device,
     ...`
  - `disk_get_part_uuid` (function, line 293) `char16_t *disk_get_part_uuid(EFI_HANDLE *handle)`

## src/boot/part-discovery.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XBOOTLDR_GUID` (macro, line 5)
  - `ESP_GUID` (macro, line 8)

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
  - `DOS_FILE_MAGIC` (macro, line 9)
  - `PE_FILE_MAGIC` (macro, line 11)
  - `IMAGE_DLLCHARACTERISTICS_NX_COMPAT` (macro, line 12)
  - `TARGET_MACHINE_TYPE` (macro, line 15)
  - `TARGET_MACHINE_TYPE_COMPATIBILITY` (macro, line 16)
  - `TARGET_MACHINE_TYPE` (macro, line 18)
  - `TARGET_MACHINE_TYPE` (macro, line 20)
  - `TARGET_MACHINE_TYPE` (macro, line 22)
  - `TARGET_MACHINE_TYPE` (macro, line 24)
  - `TARGET_MACHINE_TYPE` (macro, line 26)
  - `TARGET_MACHINE_TYPE` (macro, line 28)
  - `TARGET_MACHINE_TYPE` (macro, line 30)
  - `TARGET_MACHINE_TYPE_COMPATIBILITY` (macro, line 36)
  - `OPTHDR32_MAGIC` (macro, line 70)
  - `OPTHDR64_MAGIC` (macro, line 72)
  - `IMAGE_NUMBEROF_DIRECTORY_ENTRIES` (macro, line 78)
  - `SECTION_TABLE_BYTES_MAX` (macro, line 140)
  - `BASE_RELOCATION_TABLE_DATA_DIRECTORY_ENTRY` (macro, line 508)

## src/boot/pe.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PeSectionHeader` (struct, line 11)
  - `PeSectionVector` (struct, line 26)
  - `PE_SECTION_VECTOR_IS_SET` (function, line 32) `static inline bool PE_SECTION_VECTOR_IS_SET(const PeSectionVector *v)`
  - `PE_CODE` (macro, line 7)
  - `PE_EXECUTE` (macro, line 8)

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
  - `RANDOM_MAX_SIZE_MIN` (macro, line 11)
  - `RANDOM_MAX_SIZE_MAX` (macro, line 13)
  - `HASH_VALUE_SIZE` (macro, line 16)
  - `DESIRED_SEED_SIZE` (macro, line 19)
  - `HASH_LABEL` (macro, line 22)

## src/boot/random-seed.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `linux_efi_random_seed` (struct, line 6)
  - `LINUX_EFI_RANDOM_SEED_TABLE_GUID` (macro, line 10)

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

## src/boot/secure-boot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `__sysv_abi__` (macro, line 18)
  - `__sysv_abi__` (macro, line 20)
  - `SHIM_IMAGE_LOADER_GUID` (macro, line 32)

## src/boot/shim.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `SMBIOS_TABLE_GUID` (macro, line 6)
  - `SMBIOS3_TABLE_GUID` (macro, line 9)

## src/boot/smbios.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawSmbiosInfo` (struct, line 10)

## src/boot/splash.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bmp_file` (struct, line 10)
  - `bmp_dib` (struct, line 19)
  - `bmp_map` (struct, line 41)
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
  - `SIZEOF_BMP_DIB` (macro, line 36)
  - `SIZEOF_BMP_DIB_RGB` (macro, line 38)
  - `SIZEOF_BMP_DIB_RGBA` (macro, line 39)

## src/boot/splash.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/boot/sysfail.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `firmware_update_has_failed` (function, line 5) `static bool firmware_update_has_failed(void)`
  - `sysfail_check` (function, line 22) `SysFailType sysfail_check(void)`
  - `sysfail_get_error_str` (function, line 29) `const char16_t* sysfail_get_error_str(SysFailType fail_type)`

## src/boot/sysfail.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/boot/test-chid-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `smbios_raw_info_get_cached` (function, line 78) `void smbios_raw_info_get_cached(RawSmbiosInfo *ret_info)`
  - `edid_get_discovered_panel_id` (function, line 84) `EFI_STATUS edid_get_discovered_panel_id(char16_t **ret_panel)`
  - `TEST` (function, line 93) `TEST(chid_match)`
  - `intro` (function, line 108) `static int intro(void)`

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
  - `TEST_FNMATCH_ONE_FULL` (macro, line 412)
  - `TEST_FNMATCH_ONE` (macro, line 419)
  - `TEST_FNMATCH_ONE_MAY_SKIP_LIBC` (macro, line 424)
  - `TEST_FNMATCH_ONE_MAY_SKIP_LIBC` (macro, line 429)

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

## src/boot/ticks.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/boot/ubsan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HANDLER` (macro, line 14)
  - `UNARY_HANDLER` (macro, line 25)
  - `BINARY_HANDLER` (macro, line 27)

## src/boot/url-discovery.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `disk_get_url` (function, line 7) `char16_t *disk_get_url(EFI_HANDLE *handle)`

## src/boot/url-discovery.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `FILE_READ_MAX` (macro, line 15)

## src/boot/util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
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
  - `_cleanup_free_` (macro, line 21)
  - `xnew` (macro, line 67)
  - `xnew0` (macro, line 69)
  - `_cleanup_pages_` (macro, line 87)
  - `_cleanup_file_close_` (macro, line 149)
  - `GUID_FORMAT_STR` (macro, line 158)
  - `GUID_FORMAT_VAL` (macro, line 159)
  - `_cleanup_strv_free_` (macro, line 177)
  - `_realign_stack_` (macro, line 206)
  - `_realign_stack_` (macro, line 208)
  - `DEFINE_EFI_MAIN_FUNCTION` (macro, line 210)
  - `be16toh` (macro, line 245)
  - `be32toh` (macro, line 246)
  - `le16toh` (macro, line 247)
  - `le32toh` (macro, line 248)
  - `bswap_16` (macro, line 252)
  - `bswap_32` (macro, line 254)
  - `xnew0` (macro, line 259)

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
  - `QEMU_KERNEL_LOADER_FS_MEDIA_GUID` (macro, line 16)
  - `VMM_BOOT_ORDER_GUID` (macro, line 19)

## src/boot/vmm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
