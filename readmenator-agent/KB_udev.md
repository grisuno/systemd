# Subsystem: udev

## src/udev/fuzz-udev-rule-parse-value.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/udev/fuzz-udev-rules.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/udev/generate-keyboard-keys-gperf.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/udev/generate-keyboard-keys-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/udev/test-udev-builtin.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(udev_builtin_cmd_to_ptr)`

## src/udev/test-udev-format.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_resolve_subsys_kernel_one` (function, line 8) `static void test_udev_resolve_subsys_kernel_one(const char *str, bool read_value, int retval, con...`
  - `TEST` (function, line 19) `TEST(udev_resolve_subsys_kernel)`
  - `intro` (function, line 38) `static int intro(void)`

## src/udev/test-udev-manager.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(devpath_conflict)`

## src/udev/test-udev-node.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_node_escape_path_one` (function, line 6) `static void test_udev_node_escape_path_one(const char *path, const char *expected)`
  - `TEST` (function, line 16) `TEST(udev_node_escape_path)`

## src/udev/test-udev-rule-runner.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fakefs` (struct, line 59)
  - `device_new_from_synthetic_event` (function, line 28) `static int device_new_from_synthetic_event(sd_device **ret, const char *syspath, const char *action)`
  - `fake_filesystems` (function, line 57) `static int fake_filesystems(void)`
  - `FOREACH_ELEMENT` (function, line 76) `FOREACH_ELEMENT(fakefs, fakefss)`
  - `run` (function, line 86) `static int run(int argc, char *argv[])`

## src/udev/test-udev-rules.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_rule_parse_value_one` (function, line 6) `static void test_udev_rule_parse_value_one(const char *in, const char *expected_value, bool expec...`
  - `TEST` (function, line 32) `TEST(udev_rule_parse_value)`

## src/udev/test-udev-spawn.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_event_spawn_core` (function, line 17) `static void test_event_spawn_core(bool with_pidfd, const char *cmd, char *result_buf, size_t buf_...`
  - `test_event_spawn_cat` (function, line 30) `static void test_event_spawn_cat(bool with_pidfd, size_t buf_size)`
  - `test_event_spawn_self` (function, line 52) `static void test_event_spawn_self(const char *self, const char *arg, bool with_pidfd)`
  - `test1` (function, line 71) `static void test1(void)`
  - `test2` (function, line 76) `static void test2(void)`
  - `main` (function, line 86) `int main(int argc, char *argv[])`
  - `BUF_SIZE` (macro, line 15)

## src/udev/udev-builtin-blkid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `print_property` (function, line 33) `static void print_property(UdevEvent *event, const char *name, const char *value)`
  - `find_gpt_root` (function, line 124) `static int find_gpt_root(UdevEvent *event, blkid_probe pr, const char *loop_backing_fname)`
  - `probe_superblocks` (function, line 318) `static int probe_superblocks(blkid_probe pr)`
  - `read_loopback_backing_inode` (function, line 352) `static int read_loopback_backing_inode(
                sd_device *dev,
                int fd,
 ...`
  - `builtin_blkid` (function, line 423) `static int builtin_blkid(UdevEvent *event, int argc, char *argv[])`

## src/udev/udev-builtin-btrfs.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_btrfs` (function, line 12) `static int builtin_btrfs(UdevEvent *event, int argc, char *argv[])`

## src/udev/udev-builtin-dissect_image.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `acquire_image_policy` (function, line 22) `static int acquire_image_policy(ImagePolicy **ret)`
  - `acquire_verity_settings` (function, line 50) `static int acquire_verity_settings(VeritySettings *ret)`
  - `acquire_image_filter` (function, line 85) `static int acquire_image_filter(ImageFilter **ret)`
  - `verb_probe` (function, line 106) `static int verb_probe(UdevEvent *event, sd_device *dev)`
  - `FOREACH_ELEMENT` (function, line 247) `FOREACH_ELEMENT(p, image->partitions)`
  - `verb_copy` (function, line 332) `static int verb_copy(UdevEvent *event, sd_device *dev)`
  - `FOREACH_STRING` (function, line 368) `FOREACH_STRING(f,
                       "_DESIGNATOR", "_ARCHITECTURE",
                       "...`
  - `builtin_dissect_image` (function, line 398) `static int builtin_dissect_image(UdevEvent *event, int argc, char *argv[])`
  - `builtin_dissect_image_init` (function, line 414) `static int builtin_dissect_image_init(void)`
  - `builtin_dissect_image_exit` (function, line 432) `static void builtin_dissect_image_exit(void)`

## src/udev/udev-builtin-factory_reset.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_factory_reset` (function, line 12) `static int builtin_factory_reset(UdevEvent *event, int argc, char *argv[])`

## src/udev/udev-builtin-hwdb.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_builtin_hwdb_lookup` (function, line 17) `int udev_builtin_hwdb_lookup(
                UdevEvent *event,
                const char *prefi...`
  - `SD_HWDB_FOREACH_PROPERTY` (function, line 37) `SD_HWDB_FOREACH_PROPERTY(hwdb, modalias, key, value)`
  - `modalias_usb` (function, line 49) `static const char* modalias_usb(sd_device *dev, char *s, size_t size)`
  - `udev_builtin_hwdb_search` (function, line 67) `static int udev_builtin_hwdb_search(
                UdevEvent *event,
                sd_device ...`
  - `builtin_hwdb` (function, line 129) `static int builtin_hwdb(UdevEvent *event, int argc, char *argv[])`
  - `builtin_hwdb_init` (function, line 198) `static int builtin_hwdb_init(void)`
  - `builtin_hwdb_exit` (function, line 213) `static void builtin_hwdb_exit(void)`
  - `builtin_hwdb_should_reload` (function, line 219) `static bool builtin_hwdb_should_reload(void)`

## src/udev/udev-builtin-input_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `range` (struct, line 27)
  - `abs_size_mm` (function, line 37) `static int abs_size_mm(const struct input_absinfo *absinfo)`
  - `extract_info` (function, line 42) `static void extract_info(UdevEvent *event)`
  - `get_cap_mask` (function, line 75) `static void get_cap_mask(
                sd_device *pdev,
                const char *attr,
    ...`
  - `get_input_id` (function, line 131) `static struct input_id get_input_id(sd_device *dev)`
  - `test_pointers` (function, line 149) `static bool test_pointers(
                UdevEvent *event,
                const struct input_i...`
  - `range` (function, line 218) `* with more than 16 buttons runs into the joystick range (e.g. Mad
         * Catz Mad Catz M.M.O...`
  - `test_key` (function, line 333) `static bool test_key(
                UdevEvent *event,
                const unsigned long *bitm...`
  - `builtin_input_id` (function, line 375) `static int builtin_input_id(UdevEvent *event, int argc, char *argv[])`
  - `BITS_PER_LONG` (macro, line 20)
  - `NBITS` (macro, line 21)
  - `OFF` (macro, line 22)
  - `BIT` (macro, line 23)
  - `LONG` (macro, line 24)
  - `test_bit` (macro, line 25)

## src/udev/udev-builtin-keyboard.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `install_force_release` (function, line 19) `static int install_force_release(sd_device *dev, const unsigned *release, unsigned release_count)`
  - `map_keycode` (function, line 56) `static int map_keycode(sd_device *dev, int fd, int scancode, const char *keycode)`
  - `parse_token` (function, line 88) `static const char* parse_token(const char *current, int32_t *val_out)`
  - `override_abs` (function, line 108) `static int override_abs(sd_device *dev, int fd, unsigned evcode, const char *value)`
  - `set_trackpoint_sensitivity` (function, line 132) `static int set_trackpoint_sensitivity(sd_device *dev, const char *value)`
  - `builtin_keyboard` (function, line 160) `static int builtin_keyboard(UdevEvent *event, int argc, char *argv[])`
  - `FOREACH_DEVICE_PROPERTY` (function, line 176) `FOREACH_DEVICE_PROPERTY(dev, key, value)
                if (startswith(key, "KEYBOARD_KEY_"))`

## src/udev/udev-builtin-kmod.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_kmod` (function, line 15) `static int builtin_kmod(UdevEvent *event, int argc, char *argv[])`
  - `builtin_kmod_init` (function, line 50) `static int builtin_kmod_init(void)`
  - `builtin_kmod_exit` (function, line 65) `static void builtin_kmod_exit(void)`
  - `builtin_kmod_should_reload` (function, line 74) `static bool builtin_kmod_should_reload(void)`

## src/udev/udev-builtin-net_driver.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_driver_set_driver` (function, line 10) `static int builtin_net_driver_set_driver(UdevEvent *event, int argc, char **argv)`

## src/udev/udev-builtin-net_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_invalid_device_attr` (function, line 39) `static int log_invalid_device_attr(sd_device *dev, const char *attr, const char *value)`
  - `device_get_parent_skip_virtio` (function, line 45) `static int device_get_parent_skip_virtio(sd_device *dev, sd_device **ret)`
  - `get_matching_parent` (function, line 70) `static int get_matching_parent(
                sd_device *dev,
                char * const *par...`
  - `get_first_syspath_component` (function, line 100) `static int get_first_syspath_component(sd_device *dev, const char *prefix, char **ret)`
  - `get_virtfn_info` (function, line 129) `static int get_virtfn_info(sd_device *pcidev, sd_device **ret_physfn_pcidev, char **ret_suffix)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 149) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(physfn_pcidev, child, name)`
  - `get_port_specifier` (function, line 175) `static int get_port_specifier(sd_device *dev, char **ret)`
  - `is_valid_onboard_index` (function, line 233) `static bool is_valid_onboard_index(unsigned idx)`
  - `pci_get_onboard_index` (function, line 243) `static int pci_get_onboard_index(sd_device *dev, unsigned *ret)`
  - `names_pci_onboard` (function, line 269) `static int names_pci_onboard(UdevEvent *event, sd_device *pci_dev, const char *prefix, const char...`
  - `names_pci_onboard_label` (function, line 298) `static int names_pci_onboard_label(UdevEvent *event, sd_device *pci_dev, const char *prefix)`
  - `is_pci_multifunction` (function, line 325) `static int is_pci_multifunction(sd_device *dev)`
  - `is_pci_ari_enabled` (function, line 351) `static bool is_pci_ari_enabled(sd_device *dev)`
  - `is_pci_bridge` (function, line 357) `static bool is_pci_bridge(sd_device *dev)`
  - `parse_hotplug_slot_from_function_id` (function, line 381) `static int parse_hotplug_slot_from_function_id(sd_device *dev, int slots_dirfd, uint32_t *ret)`
  - `pci_get_hotplug_slot_from_address` (function, line 429) `static int pci_get_hotplug_slot_from_address(
                sd_device *dev,
                sd_...`
  - `FOREACH_DIRENT_ALL` (function, line 449) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `pci_get_hotplug_slot` (function, line 482) `static int pci_get_hotplug_slot(sd_device *dev, uint32_t *ret)`
  - `get_device_firmware_node_sun` (function, line 539) `static int get_device_firmware_node_sun(sd_device *dev, uint32_t *ret)`
  - `pci_get_slot_from_firmware_node_sun` (function, line 561) `static int pci_get_slot_from_firmware_node_sun(sd_device *dev, uint32_t *ret)`
  - `get_pci_slot_specifiers` (function, line 591) `static int get_pci_slot_specifiers(
                sd_device *dev,
                char **ret_do...`
  - `names_pci_slot` (function, line 648) `static int names_pci_slot(UdevEvent *event, sd_device *pci_dev, const char *prefix, const char *s...`
  - `names_vio` (function, line 697) `static int names_vio(UdevEvent *event, const char *prefix)`
  - `names_platform` (function, line 741) `static int names_platform(UdevEvent *event, const char *prefix)`
  - `names_devicetree_alias_prefix` (function, line 802) `static int names_devicetree_alias_prefix(UdevEvent *event, const char *prefix, const char *alias_...`
  - `FOREACH_DEVICE_SYSATTR` (function, line 870) `FOREACH_DEVICE_SYSATTR(aliases_dev, alias)`
  - `names_devicetree` (function, line 913) `static int names_devicetree(UdevEvent *event, const char *prefix)`
  - `names_pci` (function, line 940) `static int names_pci(UdevEvent *event, const char *prefix)`
  - `get_usb_specifier` (function, line 963) `static int get_usb_specifier(sd_device *dev, char **ret)`
  - `names_usb` (function, line 1022) `static int names_usb(UdevEvent *event, const char *prefix)`
  - `get_bcma_specifier` (function, line 1055) `static int get_bcma_specifier(sd_device *dev, char **ret)`
  - `names_bcma` (function, line 1085) `static int names_bcma(UdevEvent *event, const char *prefix)`
  - `names_ccw` (function, line 1107) `static int names_ccw(UdevEvent *event, const char *prefix)`
  - `ieee_oui` (function, line 1156) `static int ieee_oui(UdevEvent *event, const struct hw_addr_data *hw_addr)`
  - `names_mac` (function, line 1181) `static int names_mac(UdevEvent *event, const char *prefix)`
  - `names_netdevsim` (function, line 1234) `static int names_netdevsim(UdevEvent *event, const char *prefix)`
  - `names_xen` (function, line 1272) `static int names_xen(UdevEvent *event, const char *prefix)`
  - `get_ifname_prefix` (function, line 1312) `static int get_ifname_prefix(sd_device *dev, const char **ret)`
  - `device_is_stacked` (function, line 1357) `static int device_is_stacked(sd_device *dev)`
  - `builtin_net_id` (function, line 1373) `static int builtin_net_id(UdevEvent *event, int argc, char *argv[])`
  - `builtin_net_id_init` (function, line 1407) `static int builtin_net_id_init(void)`
  - `ONBOARD_14BIT_INDEX_MAX` (macro, line 36)
  - `ONBOARD_16BIT_INDEX_MAX` (macro, line 38)
  - `PCI_HEADER_TYPE_MULTIFUNC` (macro, line 345)

## src/udev/udev-builtin-net_setup_link.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_setup_link` (function, line 11) `static int builtin_net_setup_link(UdevEvent *event, int argc, char **argv)`
  - `builtin_net_setup_link_init` (function, line 69) `static int builtin_net_setup_link_init(void)`
  - `builtin_net_setup_link_exit` (function, line 87) `static void builtin_net_setup_link_exit(void)`
  - `builtin_net_setup_link_should_reload` (function, line 92) `static bool builtin_net_setup_link_should_reload(void)`

## src/udev/udev-builtin-path_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `_printf_` (function, line 22) `_printf_(2,3)
static void path_prepend(char **path, const char *fmt, ...)`
  - `format_lun_number` (function, line 55) `static int format_lun_number(sd_device *dev, char **path)`
  - `skip_subsystem` (function, line 71) `static sd_device* skip_subsystem(sd_device *dev, const char *subsys)`
  - `handle_scsi_fibre_channel` (function, line 96) `static sd_device* handle_scsi_fibre_channel(sd_device *parent, char **path)`
  - `handle_scsi_sas_wide_port` (function, line 119) `static sd_device* handle_scsi_sas_wide_port(sd_device *parent, char **path)`
  - `handle_scsi_sas` (function, line 144) `static sd_device* handle_scsi_sas(sd_device *parent, char **path)`
  - `handle_scsi_iscsi` (function, line 203) `static sd_device* handle_scsi_iscsi(sd_device *parent, char **path)`
  - `handle_scsi_ata` (function, line 246) `static sd_device* handle_scsi_ata(sd_device *parent, char **path, char **compat_path)`
  - `handle_scsi_default` (function, line 288) `static sd_device* handle_scsi_default(sd_device *parent, char **path)`
  - `FOREACH_DIRENT_ALL` (function, line 335) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `handle_scsi_hyperv` (function, line 362) `static sd_device* handle_scsi_hyperv(sd_device *parent, char **path, size_t guid_str_len)`
  - `handle_scsi` (function, line 397) `static sd_device* handle_scsi(sd_device *parent, char **path, char **compat_path, bool *supported...`
  - `handle_cciss` (function, line 440) `static sd_device* handle_cciss(sd_device *parent, char **path)`
  - `handle_scsi_tape` (function, line 453) `static void handle_scsi_tape(sd_device *dev, char **path)`
  - `get_usb_revision` (function, line 469) `static int get_usb_revision(sd_device *dev)`
  - `handle_usb` (function, line 511) `static sd_device* handle_usb(sd_device *parent, char **path)`
  - `handle_bcma` (function, line 549) `static sd_device* handle_bcma(sd_device *parent, char **path)`
  - `handle_ap` (function, line 564) `static sd_device* handle_ap(sd_device *parent, char **path)`
  - `find_real_nvme_parent` (function, line 582) `static int find_real_nvme_parent(sd_device *dev, sd_device **ret)`
  - `add_id_with_usb_revision` (function, line 628) `static void add_id_with_usb_revision(UdevEvent *event, char *path)`
  - `add_id_tag` (function, line 651) `static void add_id_tag(UdevEvent *event, const char *path)`
  - `builtin_path_id` (function, line 682) `static int builtin_path_id(UdevEvent *event, int argc, char *argv[])`

## src/udev/udev-builtin-tpm2_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_tpm2_id` (function, line 7) `static int builtin_tpm2_id(UdevEvent *event, int argc, char *argv[])`

## src/udev/udev-builtin-uaccess.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_uaccess` (function, line 16) `static int builtin_uaccess(UdevEvent *event, int argc, char *argv[])`
  - `FOREACH_DEVICE_CURRENT_TAG` (function, line 67) `FOREACH_DEVICE_CURRENT_TAG(dev, tag)
                if (startswith(tag, "xaccess-"))`
  - `STRV_FOREACH` (function, line 77) `STRV_FOREACH(s, sessions)`
  - `STRV_FOREACH` (function, line 102) `STRV_FOREACH(id, extra_devices)`

## src/udev/udev-builtin-usb_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `usb_interface_descriptor` (struct, line 134)
  - `set_usb_mass_storage_ifsubtype` (function, line 69) `static int set_usb_mass_storage_ifsubtype(char *to, const char *from, size_t len)`
  - `set_scsi_type` (function, line 96) `static void set_scsi_type(char *to, const char *from, size_t len)`
  - `dev_if_packed_info` (function, line 125) `static int dev_if_packed_info(sd_device *dev, char *ifs_str, size_t len)`
  - `builtin_usb_id` (function, line 217) `static int builtin_usb_id(UdevEvent *event, int argc, char *argv[])`
  - `USB_DT_DEVICE` (macro, line 122)
  - `USB_DT_INTERFACE` (macro, line 124)

## src/udev/udev-builtin.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_builtin_init` (function, line 40) `void udev_builtin_init(void)`
  - `udev_builtin_exit` (function, line 46) `void udev_builtin_exit(void)`
  - `udev_builtin_should_reload` (function, line 52) `UdevReloadFlags udev_builtin_should_reload(void)`
  - `udev_builtin_reload` (function, line 65) `void udev_builtin_reload(UdevReloadFlags flags)`
  - `udev_builtin_list` (function, line 76) `void udev_builtin_list(void)`
  - `udev_builtin_name` (function, line 82) `const char* udev_builtin_name(UdevBuiltinCommand cmd)`
  - `udev_builtin_run_once` (function, line 91) `bool udev_builtin_run_once(UdevBuiltinCommand cmd)`
  - `udev_builtin_lookup` (function, line 100) `UdevBuiltinCommand udev_builtin_lookup(const char *command)`
  - `udev_builtin_run` (function, line 114) `int udev_builtin_run(UdevEvent *event, UdevBuiltinCommand cmd, const char *command)`
  - `udev_builtin_add_property` (function, line 135) `int udev_builtin_add_property(UdevEvent *event, const char *key, const char *val)`
  - `udev_builtin_add_propertyf` (function, line 159) `int udev_builtin_add_propertyf(UdevEvent *event, const char *key, const char *valf, ...)`
  - `udev_builtin_import_property` (function, line 177) `int udev_builtin_import_property(UdevEvent *event, const char *key)`

## src/udev/udev-builtin.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevBuiltin` (struct, line 7)
  - `udev_builtin_exitp` (function, line 56) `static inline void udev_builtin_exitp(bool *p)`
  - `UDEV_BUILTIN_CMD_TO_PTR` (macro, line 16)
  - `PTR_TO_UDEV_BUILTIN_CMD` (macro, line 22)
  - `_UDEV_BUILTIN_DESTRUCTOR` (macro, line 60)
  - `UDEV_BUILTIN_DESTRUCTOR` (macro, line 62)

## src/udev/udev-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `manager_parse_udev_config` (function, line 36) `static void manager_parse_udev_config(UdevConfig *config)`
  - `parse_proc_cmdline_item` (function, line 61) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `help` (function, line 150) `static int help(void)`
  - `parse_argv` (function, line 176) `static int parse_argv(int argc, char *argv[], UdevConfig *config)`
  - `manager_merge_config_log_level` (function, line 282) `static void manager_merge_config_log_level(Manager *manager)`
  - `manager_merge_config` (function, line 293) `static void manager_merge_config(Manager *manager)`
  - `udev_config_set_default_children_max` (function, line 307) `static void udev_config_set_default_children_max(UdevConfig *config)`
  - `manager_set_children_max` (function, line 329) `void manager_set_children_max(Manager *manager, unsigned n)`
  - `manager_set_log_level` (function, line 340) `void manager_set_log_level(Manager *manager, int log_level)`
  - `manager_set_trace` (function, line 356) `void manager_set_trace(Manager *manager, bool enable)`
  - `manager_adjust_config` (function, line 371) `static void manager_adjust_config(UdevConfig *config)`
  - `manager_set_environment_one` (function, line 395) `static int manager_set_environment_one(Manager *manager, const char *s)`
  - `manager_set_environment` (function, line 430) `void manager_set_environment(Manager *manager, char * const *v)`
  - `STRV_FOREACH` (function, line 436) `STRV_FOREACH(s, v)`
  - `manager_load` (function, line 447) `int manager_load(Manager *manager, int argc, char *argv[])`
  - `manager_needs_reload` (function, line 473) `static UdevReloadFlags manager_needs_reload(Manager *manager, const UdevConfig *old)`
  - `manager_reload_config` (function, line 491) `UdevReloadFlags manager_reload_config(Manager *manager)`
  - `manager_revert_config` (function, line 504) `UdevReloadFlags manager_revert_config(Manager *manager)`
  - `manager_serialize_config` (function, line 522) `int manager_serialize_config(Manager *manager)`
  - `HASHMAP_FOREACH_KEY` (function, line 550) `HASHMAP_FOREACH_KEY(v, k, manager->properties)`
  - `manager_deserialize_config` (function, line 568) `int manager_deserialize_config(Manager *manager, int *fd)`
  - `extra_timeout_usec` (function, line 629) `static usec_t extra_timeout_usec(void)`
  - `manager_kill_worker_timeout` (function, line 657) `usec_t manager_kill_worker_timeout(Manager *manager)`
  - `WORKER_NUM_MAX` (macro, line 28)
  - `MERGE_NON_NEGATIVE` (macro, line 259)
  - `MERGE_NON_ZERO` (macro, line 267)
  - `MERGE_BOOL` (macro, line 275)

## src/udev/udev-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevConfig` (struct, line 9)
  - `UDEV_CONFIG_INIT` (macro, line 19)

## src/udev/udev-ctrl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UdevCtrlMessageWire` (struct, line 22)
  - `UdevCtrl` (struct, line 29)
  - `udev_ctrl_new_from_fd` (function, line 43) `int udev_ctrl_new_from_fd(UdevCtrl **ret, int fd)`
  - `udev_ctrl_enable_receiving` (function, line 87) `int udev_ctrl_enable_receiving(UdevCtrl *uctrl)`
  - `udev_ctrl_disconnect` (function, line 104) `static void udev_ctrl_disconnect(UdevCtrl *uctrl)`
  - `udev_ctrl_free` (function, line 112) `static UdevCtrl *udev_ctrl_free(UdevCtrl *uctrl)`
  - `udev_ctrl_attach_event` (function, line 126) `int udev_ctrl_attach_event(UdevCtrl *uctrl, sd_event *event)`
  - `udev_ctrl_get_event_source` (function, line 143) `sd_event_source *udev_ctrl_get_event_source(UdevCtrl *uctrl)`
  - `udev_ctrl_disconnect_and_listen_again` (function, line 149) `static void udev_ctrl_disconnect_and_listen_again(UdevCtrl *uctrl)`
  - `udev_ctrl_connection_event_handler` (function, line 158) `static int udev_ctrl_connection_event_handler(sd_event_source *s, int fd, uint32_t revents, void ...`
  - `udev_ctrl_event_handler` (function, line 226) `static int udev_ctrl_event_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `udev_ctrl_start` (function, line 267) `int udev_ctrl_start(UdevCtrl *uctrl, udev_ctrl_handler_t callback, void *userdata)`
  - `udev_ctrl_send` (function, line 294) `int udev_ctrl_send(UdevCtrl *uctrl, UdevCtrlMessageType type, const void *data)`
  - `udev_ctrl_wait` (function, line 319) `int udev_ctrl_wait(UdevCtrl *uctrl, usec_t timeout)`
  - `UDEV_CTRL_MAGIC` (macro, line 20)

## src/udev/udev-ctrl.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_ctrl_new` (function, line 27) `static inline int udev_ctrl_new(UdevCtrl **ret)`
  - `udev_ctrl_send_set_log_level` (function, line 40) `static inline int udev_ctrl_send_set_log_level(UdevCtrl *uctrl, int priority)`
  - `udev_ctrl_send_stop_exec_queue` (function, line 43) `static inline int udev_ctrl_send_stop_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_start_exec_queue` (function, line 47) `static inline int udev_ctrl_send_start_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_reload` (function, line 51) `static inline int udev_ctrl_send_reload(UdevCtrl *uctrl)`
  - `udev_ctrl_send_set_env` (function, line 55) `static inline int udev_ctrl_send_set_env(UdevCtrl *uctrl, const char *key)`
  - `udev_ctrl_send_set_children_max` (function, line 59) `static inline int udev_ctrl_send_set_children_max(UdevCtrl *uctrl, int count)`
  - `udev_ctrl_send_ping` (function, line 63) `static inline int udev_ctrl_send_ping(UdevCtrl *uctrl)`
  - `udev_ctrl_send_exit` (function, line 67) `static inline int udev_ctrl_send_exit(UdevCtrl *uctrl)`

## src/udev/udev-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UDEV_NAME_SIZE` (macro, line 6)
  - `UDEV_PATH_SIZE` (macro, line 8)
  - `UDEV_LINE_SIZE` (macro, line 9)
  - `udev_property_name_is_valid` (macro, line 92)
  - `udev_property_value_is_valid` (macro, line 93)
  - `udev_property_assignment_is_valid` (macro, line 94)

## src/udev/udev-dump.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `event_cache_written_value` (function, line 17) `static void event_cache_written_value(Hashmap **values, const char *attr, const char *value)`
  - `event_cache_written_sysattr` (function, line 27) `void event_cache_written_sysattr(UdevEvent *event, const char *attr, const char *value)`
  - `event_cache_written_sysctl` (function, line 31) `void event_cache_written_sysctl(UdevEvent *event, const char *attr, const char *value)`
  - `dump_event_json` (function, line 35) `static int dump_event_json(UdevEvent *event, sd_json_format_flags_t flags, FILE *f)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 163) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 184) `ORDERED_HASHMAP_FOREACH_KEY(label, name, event->seclabel_list)`
  - `HASHMAP_FOREACH_KEY` (function, line 233) `HASHMAP_FOREACH_KEY(value, key, event->written_sysattrs)`
  - `HASHMAP_FOREACH_KEY` (function, line 247) `HASHMAP_FOREACH_KEY(value, key, event->written_sysctls)`
  - `FOREACH_DEVICE_TAG` (function, line 261) `FOREACH_DEVICE_TAG(dev, tag)`
  - `FOREACH_DEVICE_CURRENT_TAG` (function, line 274) `FOREACH_DEVICE_CURRENT_TAG(dev, tag)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 297) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`
  - `dump_event` (function, line 312) `int dump_event(UdevEvent *event, sd_json_format_flags_t flags, FILE *f)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 452) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`

## src/udev/udev-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udev-error.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_add_errno` (function, line 10) `int device_add_errno(sd_device *dev, int error)`
  - `device_add_exit_status` (function, line 30) `int device_add_exit_status(sd_device *dev, int status)`
  - `device_add_signal` (function, line 42) `int device_add_signal(sd_device *dev, int signo)`
  - `device_broadcast_on_error` (function, line 57) `int device_broadcast_on_error(sd_device *dev, sd_device_monitor *monitor)`

## src/udev/udev-error.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udev-event.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `udev_event_new` (function, line 24) `UdevEvent* udev_event_new(sd_device *dev, UdevWorker *worker, EventMode mode)`
  - `udev_event_free` (function, line 51) `static UdevEvent* udev_event_free(UdevEvent *event)`
  - `device_rename` (function, line 71) `static int device_rename(sd_device *device, const char *name)`
  - `rename_netif` (function, line 113) `static int rename_netif(UdevEvent *event)`
  - `assign_altnames` (function, line 231) `static int assign_altnames(UdevEvent *event)`
  - `update_devnode` (function, line 263) `static int update_devnode(UdevEvent *event)`
  - `event_execute_rules_on_remove` (function, line 303) `static int event_execute_rules_on_remove(UdevEvent *event, UdevRules *rules)`
  - `update_clone` (function, line 331) `static int update_clone(UdevEvent *event)`
  - `udev_event_execute_rules` (function, line 362) `int udev_event_execute_rules(UdevEvent *event, UdevRules *rules)`

## src/udev/udev-event.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevEvent` (struct, line 11)
  - `EVENT_MODE_DESTRUCTIVE` (function, line 52) `static inline bool EVENT_MODE_DESTRUCTIVE(UdevEvent *event)`

## src/udev/udev-format.c
- Layer: data_access
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `subst_map_entry` (struct, line 37)
  - `format_type_to_string` (function, line 63) `static const char* format_type_to_string(FormatSubstitutionType t)`
  - `format_type_to_char` (function, line 70) `static char format_type_to_char(FormatSubstitutionType t)`
  - `get_subst_type` (function, line 77) `static int get_subst_type(const char **str, bool strict, FormatSubstitutionType *ret_type, char r...`
  - `safe_atou_optional_plus` (function, line 136) `static int safe_atou_optional_plus(const char *s, unsigned *ret)`
  - `udev_event_subst_format` (function, line 156) `static ssize_t udev_event_subst_format(
                UdevEvent *event,
                FormatS...`
  - `FOREACH_DEVICE_DEVLINK` (function, line 334) `case FORMAT_SUBST_LINKS:
                FOREACH_DEVICE_DEVLINK(dev, link)`
  - `udev_event_apply_format` (function, line 378) `size_t udev_event_apply_format(
                UdevEvent *event,
                const char *src...`
  - `udev_check_format` (function, line 445) `int udev_check_format(const char *value, size_t *offset, const char **hint)`
  - `udev_resolve_subsys_kernel` (function, line 489) `int udev_resolve_subsys_kernel(const char *string, char *result, size_t maxsize, bool read_value)`

## src/udev/udev-format.h
- Layer: data_access
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UDEV_ALLOWED_CHARS_INPUT` (macro, line 5)

## src/udev/udev-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/udev/udev-manager-ctrl.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `on_ctrl_msg` (function, line 13) `static int on_ctrl_msg(UdevCtrl *uctrl, UdevCtrlMessageType type, const UdevCtrlMessageValue *val...`
  - `manager_init_ctrl` (function, line 75) `int manager_init_ctrl(Manager *manager, int fd)`
  - `manager_start_ctrl` (function, line 103) `int manager_start_ctrl(Manager *manager)`

## src/udev/udev-manager-ctrl.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udev-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Event` (struct, line 59)
  - `Worker` (struct, line 97)
  - `event_unset_whole_disk` (function, line 107) `static void event_unset_whole_disk(Event *event)`
  - `event_free` (function, line 135) `static Event* event_free(Event *event)`
  - `event_enter_processed` (function, line 158) `static Event* event_enter_processed(Event *event)`
  - `worker_free` (function, line 171) `static Worker* worker_free(Worker *worker)`
  - `manager_free` (function, line 195) `Manager* manager_free(Manager *manager)`
  - `manager_new` (function, line 232) `Manager* manager_new(void)`
  - `manager_kill_workers` (function, line 251) `void manager_kill_workers(Manager *manager, int signo)`
  - `HASHMAP_FOREACH` (function, line 256) `HASHMAP_FOREACH(worker, manager->workers)`
  - `on_kill_workers_event` (function, line 261) `static int on_kill_workers_event(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_reset_kill_workers_timer` (function, line 270) `int manager_reset_kill_workers_timer(Manager *manager)`
  - `manager_exit` (function, line 299) `void manager_exit(Manager *manager)`
  - `notify_ready` (function, line 328) `void notify_ready(Manager *manager)`
  - `manager_reload` (function, line 342) `void manager_reload(Manager *manager, bool force)`
  - `manager_revert` (function, line 386) `void manager_revert(Manager *manager)`
  - `on_worker_timeout_kill` (function, line 397) `static int on_worker_timeout_kill(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_worker_timeout_warning` (function, line 409) `static int on_worker_timeout_warning(sd_event_source *s, uint64_t usec, void *userdata)`
  - `worker_attach_event` (function, line 417) `static void worker_attach_event(Worker *worker, Event *event)`
  - `worker_detach_event` (function, line 456) `static Event* worker_detach_event(Worker *worker)`
  - `on_worker_exit` (function, line 472) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `worker_new` (function, line 512) `static int worker_new(Worker **ret, Manager *manager, sd_device_monitor *worker_monitor, PidRef *...`
  - `worker_spawn` (function, line 553) `static int worker_spawn(Manager *manager, Event *event)`
  - `event_run` (function, line 610) `static int event_run(Event *event)`
  - `HASHMAP_FOREACH` (function, line 618) `HASHMAP_FOREACH(worker, manager->workers)`
  - `devpath_conflict` (function, line 642) `bool devpath_conflict(const char *a, const char *b)`
  - `event_find_blocker` (function, line 655) `static void event_find_blocker(Event *event)`
  - `LIST_FOREACH_BACKWARDS` (function, line 667) `LIST_FOREACH_BACKWARDS(event, e, (event->blocker ?: event)->event_prev)`
  - `manager_can_process_event` (function, line 689) `static bool manager_can_process_event(Manager *manager)`
  - `event_queue_start` (function, line 719) `static int event_queue_start(Manager *manager)`
  - `LIST_FOREACH` (function, line 739) `LIST_FOREACH(event, event, manager->events)`
  - `on_requeue_locked_events` (function, line 761) `static int on_requeue_locked_events(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_requeue_locked_events` (function, line 766) `static int manager_requeue_locked_events(Manager *manager)`
  - `manager_requeue_locked_events_by_device` (function, line 802) `int manager_requeue_locked_events_by_device(Manager *manager, sd_device *dev)`
  - `locked_event_compare` (function, line 831) `static int locked_event_compare(const Event *x, const Event *y)`
  - `event_enter_locked` (function, line 835) `static int event_enter_locked(Event *event, const char *whole_disk)`
  - `event_queue_insert` (function, line 888) `static int event_queue_insert(Manager *manager, sd_device *dev)`
  - `LIST_FOREACH_BACKWARDS` (function, line 949) `LIST_FOREACH_BACKWARDS(event, e, manager->last_event)`
  - `manager_serialize_events` (function, line 977) `static int manager_serialize_events(Manager *manager)`
  - `LIST_FOREACH` (function, line 994) `LIST_FOREACH(event, event, manager->events)`
  - `manager_deserialize_events` (function, line 1017) `static int manager_deserialize_events(Manager *manager, int *fd)`
  - `on_uevent` (function, line 1079) `static int on_uevent(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `manager_init_device_monitor` (function, line 1099) `static int manager_init_device_monitor(Manager *manager, int fd)`
  - `manager_start_device_monitor` (function, line 1127) `static int manager_start_device_monitor(Manager *manager)`
  - `on_worker_notify` (function, line 1153) `static int on_worker_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_start_worker_notify` (function, line 1231) `static int manager_start_worker_notify(Manager *manager)`
  - `on_sigterm` (function, line 1249) `static int on_sigterm(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_sighup` (function, line 1257) `static int on_sighup(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_create_queue_file` (function, line 1265) `int manager_create_queue_file(Manager *manager)`
  - `manager_unlink_queue_file` (function, line 1281) `static int manager_unlink_queue_file(Manager *manager)`
  - `on_post_exit` (function, line 1304) `static int on_post_exit(Manager *manager)`
  - `on_post` (function, line 1323) `static int on_post(sd_event_source *s, void *userdata)`
  - `manager_setup_signal` (function, line 1354) `static int manager_setup_signal(
                Manager *manager,
                sd_event *even...`
  - `manager_setup_event` (function, line 1385) `static int manager_setup_event(Manager *manager)`
  - `manager_listen_fds` (function, line 1430) `static int manager_listen_fds(Manager *manager, int *ret_varlink_fd)`
  - `manager_main` (function, line 1470) `int manager_main(Manager *manager)`
  - `EVENT_REQUEUE_INTERVAL_USEC` (macro, line 47)
  - `EVENT_REQUEUE_TIMEOUT_USEC` (macro, line 49)

## src/udev/udev-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 37)
  - `EVENT_PRIORITY_SIGTERM` (macro, line 13)
  - `EVENT_PRIORITY_DEVICE_MONITOR` (macro, line 16)
  - `EVENT_PRIORITY_INOTIFY_WATCH` (macro, line 19)
  - `EVENT_PRIORITY_WORKER_NOTIFY` (macro, line 22)
  - `EVENT_PRIORITY_WORKER_EXIT` (macro, line 25)
  - `EVENT_PRIORITY_WORKER_TIMER` (macro, line 27)
  - `EVENT_PRIORITY_SIGHUP` (macro, line 30)
  - `EVENT_PRIORITY_VARLINK` (macro, line 32)
  - `EVENT_PRIORITY_CONTROL` (macro, line 33)
  - `EVENT_PRIORITY_REQUEUE_EVENT` (macro, line 35)

## src/udev/udev-node.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `node_remove_symlink` (function, line 35) `static int node_remove_symlink(sd_device *dev, const char *slink)`
  - `node_create_symlink` (function, line 46) `static int node_create_symlink(sd_device *dev, const char *devnode, const char *slink)`
  - `stack_directory_read_one` (function, line 80) `static int stack_directory_read_one(int dirfd, const char *id, char **devnode, int *priority)`
  - `stack_directory_find_prioritized_devnode` (function, line 163) `static int stack_directory_find_prioritized_devnode(sd_device *dev, int dirfd, bool add, char **ret)`
  - `FOREACH_DIRENT` (function, line 200) `FOREACH_DIRENT(de, dir, break)`
  - `link_search_and_update` (function, line 215) `static int link_search_and_update(sd_device *dev, const char *slink, int dirfd, bool add)`
  - `stack_directory_update` (function, line 233) `static int stack_directory_update(sd_device *dev, int fd, bool add)`
  - `udev_node_escape_path` (function, line 279) `size_t udev_node_escape_path(const char *src, char *dest, size_t size)`
  - `stack_directory_get_name` (function, line 321) `static int stack_directory_get_name(const char *slink, char **ret)`
  - `stack_directory_open_and_lock` (function, line 346) `static int stack_directory_open_and_lock(
                sd_device *dev,
                const c...`
  - `FOREACH_STRING` (function, line 368) `FOREACH_STRING(s, "/run/udev/links/", "/run/udev/links.lock/")`
  - `node_get_current` (function, line 399) `static int node_get_current(const char *slink, int dirfd, char **ret_id, int *ret_prio)`
  - `link_update` (function, line 431) `static int link_update(sd_device *dev, const char *slink, bool add)`
  - `device_get_devpath_by_devnum` (function, line 550) `static int device_get_devpath_by_devnum(sd_device *dev, char **ret)`
  - `udev_node_update` (function, line 568) `int udev_node_update(sd_device *dev, sd_device *dev_old)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 577) `FOREACH_DEVICE_DEVLINK(dev_old, devlink)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 594) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `udev_node_remove` (function, line 613) `int udev_node_remove(sd_device *dev)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 621) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `udev_node_apply_permissions_impl` (function, line 636) `static int udev_node_apply_permissions_impl(
                sd_device *dev, /* can be NULL, only...`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 693) `ORDERED_HASHMAP_FOREACH_KEY(label, name, seclabel_list)`
  - `udev_node_apply_permissions` (function, line 734) `int udev_node_apply_permissions(
                sd_device *dev,
                bool apply_mac,
...`
  - `static_node_apply_permissions` (function, line 765) `int static_node_apply_permissions(
                const char *name,
                mode_t mode,...`
  - `STRV_FOREACH` (function, line 810) `STRV_FOREACH(t, tags)`
  - `UDEV_NODE_HASH_KEY` (macro, line 33)

## src/udev/udev-node.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udev-rules.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `UdevRuleToken` (struct, line 176)
  - `UdevRuleLine` (struct, line 190)
  - `UdevRuleFile` (struct, line 205)
  - `UdevRules` (struct, line 214)
  - `ASSERT_PTR` (function, line 223) `ASSERT_PTR(ASSERT_PTR(ASSERT_PTR(line)->rule_file)->rules)

static bool token_is_for_parents(Udev...`
  - `_log_event_line` (function, line 408) `_log_event_line(event, UNIQ_T(e, UNIQ), line, __VA_ARGS__)

/* Mainly used when parsing .rules fi...`
  - `udev_rule_line_clear_tokens` (function, line 467) `static void udev_rule_line_clear_tokens(UdevRuleLine *rule_line)`
  - `udev_rule_line_free` (function, line 474) `static UdevRuleLine* udev_rule_line_free(UdevRuleLine *rule_line)`
  - `udev_rule_file_free` (function, line 490) `static UdevRuleFile* udev_rule_file_free(UdevRuleFile *rule_file)`
  - `udev_rules_free` (function, line 506) `UdevRules* udev_rules_free(UdevRules *rules)`
  - `rule_resolve_user` (function, line 519) `static int rule_resolve_user(UdevRuleLine *rule_line, const char *name, uid_t *ret)`
  - `rule_resolve_group` (function, line 560) `static int rule_resolve_group(UdevRuleLine *rule_line, const char *name, gid_t *ret)`
  - `rule_get_substitution_type` (function, line 601) `static UdevRuleSubstituteType rule_get_substitution_type(const char *str)`
  - `type_has_nulstr_value` (function, line 611) `static bool type_has_nulstr_value(UdevRuleTokenType type)`
  - `rule_line_add_token` (function, line 615) `static int rule_line_add_token(
                UdevRuleLine *rule_line,
                UdevRule...`
  - `check_value_format_and_warn` (function, line 738) `static void check_value_format_and_warn(UdevRuleLine *line, const char *key, const char *value, b...`
  - `check_attr_format_and_warn` (function, line 748) `static int check_attr_format_and_warn(UdevRuleLine *line, const char *key, const char *value)`
  - `parse_token` (function, line 759) `static int parse_token(
                UdevRuleLine *rule_line,
                const char *key,...`
  - `parse_operator` (function, line 1215) `static UdevRuleOperatorType parse_operator(const char *op)`
  - `check_token_delimiters` (function, line 1234) `static void check_token_delimiters(UdevRuleLine *rule_line, const char *line)`
  - `udev_rule_parse_value` (function, line 1279) `int udev_rule_parse_value(char *str, char **ret_value, char **ret_endpos, bool *ret_is_case_insen...`
  - `parse_line` (function, line 1353) `static int parse_line(char **line, char **ret_key, char **ret_attr, UdevRuleOperatorType *ret_op,...`
  - `check_tokens_order` (function, line 1408) `static void check_tokens_order(UdevRuleLine *rule_line)`
  - `sort_tokens` (function, line 1422) `static void sort_tokens(UdevRuleLine *rule_line)`
  - `rule_add_line` (function, line 1439) `static int rule_add_line(UdevRuleFile *rule_file, const char *line, unsigned line_nr, bool extra_...`
  - `rule_resolve_goto` (function, line 1499) `static void rule_resolve_goto(UdevRuleFile *rule_file)`
  - `LIST_FOREACH` (function, line 1504) `LIST_FOREACH(rule_lines, line, rule_file->rule_lines)`
  - `LIST_FOREACH` (function, line 1507) `LIST_FOREACH(rule_lines, i, line->rule_lines_next)
                        if (streq_ptr(i->label...`
  - `token_data_is_string` (function, line 1533) `static bool token_data_is_string(UdevRuleTokenType type)`
  - `token_type_and_data_eq` (function, line 1545) `static bool token_type_and_data_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `nulstr_eq` (function, line 1553) `static bool nulstr_eq(const char *a, const char *b)`
  - `token_type_and_value_eq` (function, line 1565) `static bool token_type_and_value_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `conflicting_op` (function, line 1581) `static bool conflicting_op(UdevRuleOperatorType a, UdevRuleOperatorType b)`
  - `tokens_eq` (function, line 1588) `static bool tokens_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `nulstr_tokens_conflict` (function, line 1596) `static bool nulstr_tokens_conflict(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `NULSTR_FOREACH` (function, line 1618) `NULSTR_FOREACH(i, a->value)`
  - `NULSTR_FOREACH` (function, line 1622) `NULSTR_FOREACH(j, b->value)`
  - `udev_check_unused_labels` (function, line 1634) `static void udev_check_unused_labels(UdevRuleLine *line)`
  - `udev_check_conflicts_duplicates` (function, line 1642) `static void udev_check_conflicts_duplicates(UdevRuleLine *line)`
  - `LIST_FOREACH` (function, line 1647) `LIST_FOREACH(tokens, token, line->tokens)
                LIST_FOREACH(tokens, i, token->tokens_n...`
  - `udev_check_rule_line` (function, line 1674) `static void udev_check_rule_line(UdevRuleLine *line)`
  - `udev_rules_parse_file` (function, line 1679) `int udev_rules_parse_file(UdevRules *rules, const ConfFile *c, bool extra_checks, UdevRuleFile **...`
  - `udev_rule_file_get_issues` (function, line 1800) `unsigned udev_rule_file_get_issues(UdevRuleFile *rule_file)`
  - `udev_rules_new` (function, line 1806) `UdevRules* udev_rules_new(ResolveNameTiming resolve_name_timing)`
  - `udev_rules_load` (function, line 1820) `int udev_rules_load(UdevRules **ret_rules, ResolveNameTiming resolve_name_timing, char * const *e...`
  - `FOREACH_ARRAY` (function, line 1849) `FOREACH_ARRAY(i, files, n_files)`
  - `udev_rules_should_reload` (function, line 1861) `bool udev_rules_should_reload(UdevRules *rules)`
  - `apply_format_full` (function, line 1882) `static bool apply_format_full(
                UdevEvent *event,
                UdevRuleToken *t...`
  - `apply_format_value` (function, line 1910) `static bool apply_format_value(
                UdevEvent *event,
                UdevRuleToken *...`
  - `apply_format_attr` (function, line 1920) `static bool apply_format_attr(
                UdevEvent *event,
                UdevRuleToken *t...`
  - `token_match_string` (function, line 1930) `static bool token_match_string(UdevEvent *event, UdevRuleToken *token, const char *str, bool log_...`
  - `NULSTR_FOREACH` (function, line 1960) `case MATCH_TYPE_PLAIN:
                NULSTR_FOREACH(i, value)
                        if (case_...`
  - `NULSTR_FOREACH` (function, line 1973) `case MATCH_TYPE_GLOB:
                NULSTR_FOREACH(i, value)
                        if ((fnmat...`
  - `NULSTR_FOREACH` (function, line 2010) `NULSTR_FOREACH(i, value)`
  - `token_match_attr` (function, line 2030) `static bool token_match_attr(UdevRuleToken *token, sd_device *dev, UdevEvent *event)`
  - `get_property_from_string` (function, line 2085) `static int get_property_from_string(char *line, char **ret_key, char **ret_value)`
  - `attr_subst_subdir` (function, line 2130) `static int attr_subst_subdir(char attr[static UDEV_PATH_SIZE])`
  - `FOREACH_DIRENT_ALL` (function, line 2156) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `udev_replace_ifname_strict` (function, line 2174) `static size_t udev_replace_ifname_strict(char *str)`
  - `udev_replace_ifname` (function, line 2190) `static void udev_replace_ifname(UdevEvent *event, UdevRuleToken *token, char *buf)`
  - `udev_replace_chars_and_log` (function, line 2206) `static void udev_replace_chars_and_log(UdevEvent *event, UdevRuleToken *token, char *buf, const c...`
  - `udev_rule_apply_token_to_event` (function, line 2219) `static int udev_rule_apply_token_to_event(
                UdevRuleToken *token,
                ...`
  - `STRV_FOREACH` (function, line 2501) `STRV_FOREACH(line, lines)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 2611) `FOREACH_DEVICE_PROPERTY(parent, key, val)`
  - `udev_rule_apply_parent_token_to_event` (function, line 3165) `static int udev_rule_apply_parent_token_to_event(UdevRuleToken *head_token, UdevEvent *event)`
  - `LIST_FOREACH` (function, line 3189) `LIST_FOREACH(tokens, token, head_token)`
  - `udev_rule_apply_line_to_event` (function, line 3217) `static int udev_rule_apply_line_to_event(
                UdevRuleLine *line,
                Ude...`
  - `LIST_FOREACH` (function, line 3250) `LIST_FOREACH(tokens, token, line->tokens)`
  - `udev_rules_apply_to_event` (function, line 3276) `int udev_rules_apply_to_event(UdevRules *rules, UdevEvent *event)`
  - `LIST_FOREACH` (function, line 3282) `LIST_FOREACH(rule_files, file, rules->rule_files)
                LIST_FOREACH_WITH_NEXT(rule_lin...`
  - `udev_rule_line_apply_static_dev_perms` (function, line 3292) `static int udev_rule_line_apply_static_dev_perms(UdevRuleLine *rule_line)`
  - `udev_rules_apply_static_dev_perms` (function, line 3324) `int udev_rules_apply_static_dev_perms(UdevRules *rules)`
  - `LIST_FOREACH` (function, line 3329) `LIST_FOREACH(rule_files, file, rules->rule_files)
                LIST_FOREACH(rule_lines, line, ...`
  - `RULES_DIRS` (macro, line 59)
  - `_TK_M_MAX` (macro, line 129)
  - `_TK_A_MIN` (macro, line 131)
  - `LINE_GET_RULES` (macro, line 221)
  - `log_udev_event_syntax` (macro, line 230)
  - `_log_udev_rule_file_full` (macro, line 250)
  - `log_udev_rule_file_full` (macro, line 265)
  - `_log_udev_rule_line_full` (macro, line 268)
  - `log_udev_rule_line_full` (macro, line 278)
  - `_log_event_full_errno_zerook` (macro, line 283)
  - `log_event_full_errno_zerook` (macro, line 294)
  - `_log_event_full_errno` (macro, line 297)
  - `log_event_full_errno` (macro, line 306)
  - `log_event_full` (macro, line 309)
  - `log_event_debug` (macro, line 311)
  - `log_event_info` (macro, line 313)
  - `log_event_notice` (macro, line 314)
  - `log_event_warning` (macro, line 315)
  - `log_event_error` (macro, line 316)
  - `log_event_debug_errno` (macro, line 317)
  - `log_event_info_errno` (macro, line 319)
  - `log_event_notice_errno` (macro, line 320)
  - `log_event_warning_errno` (macro, line 321)
  - `log_event_error_errno` (macro, line 322)
  - `_log_event_trace_errno` (macro, line 323)
  - `log_event_trace_errno` (macro, line 332)
  - `_log_event_trace` (macro, line 335)
  - `log_event_trace` (macro, line 344)
  - `_log_event_result` (macro, line 347)
  - `log_event_result` (macro, line 356)
  - `log_event_done` (macro, line 359)
  - `_log_event_final_set` (macro, line 365)
  - `log_event_final_set` (macro, line 375)
  - `_log_event_truncated` (macro, line 378)
  - `log_event_truncated` (macro, line 392)
  - `_log_event_line` (macro, line 395)
  - `log_event_line` (macro, line 406)
  - `log_file_full_errno_zerook` (macro, line 411)
  - `log_file_error` (macro, line 413)
  - `log_line_full_errno_zerook` (macro, line 416)
  - `log_line_full_errno` (macro, line 419)
  - `log_line_full` (macro, line 422)
  - `log_line_debug` (macro, line 424)
  - `log_line_info` (macro, line 426)
  - `log_line_notice` (macro, line 427)
  - `log_line_warning` (macro, line 428)
  - `log_line_error` (macro, line 429)
  - `log_line_debug_errno` (macro, line 430)
  - `log_line_info_errno` (macro, line 432)
  - `log_line_notice_errno` (macro, line 433)
  - `log_line_warning_errno` (macro, line 434)
  - `log_line_error_errno` (macro, line 435)
  - `_log_line_invalid_token` (macro, line 436)
  - `log_line_invalid_op` (macro, line 440)
  - `log_line_invalid_attr` (macro, line 442)
  - `log_line_invalid_prefix` (macro, line 443)
  - `log_line_invalid_attr_format` (macro, line 444)
  - `log_line_invalid_value` (macro, line 449)

## src/udev/udev-rules.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_rules_free_and_replace` (macro, line 14)

## src/udev/udev-spawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Spawn` (struct, line 30)
  - `on_spawn_io` (function, line 47) `static int on_spawn_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_spawn_timeout` (function, line 125) `static int on_spawn_timeout(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_spawn_timeout_warning` (function, line 138) `static int on_spawn_timeout_warning(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_spawn_exit` (function, line 148) `static int on_spawn_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `spawn_wait` (function, line 175) `static int spawn_wait(Spawn *spawn)`
  - `udev_event_spawn` (function, line 228) `int udev_event_spawn(
                UdevEvent *event,
                bool accept_failure,
    ...`
  - `udev_event_execute_run` (function, line 360) `void udev_event_execute_run(UdevEvent *event)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 367) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`

## src/udev/udev-spawn.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_warn_timeout` (function, line 17) `static inline usec_t udev_warn_timeout(usec_t timeout_usec)`
  - `READ_END` (macro, line 5)
  - `WRITE_END` (macro, line 7)

## src/udev/udev-trace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SDT_USE_VARIADIC` (macro, line 5)
  - `DEVICE_TRACE_POINT` (macro, line 22)
  - `DEVICE_TRACE_POINT` (macro, line 35)

## src/udev/udev-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vl_method_reload` (function, line 16) `static int vl_method_reload(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_set_log_level` (function, line 32) `static int vl_method_set_log_level(sd_varlink *link, sd_json_variant *parameters, sd_varlink_meth...`
  - `vl_method_set_trace` (function, line 51) `static int vl_method_set_trace(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_set_children_max` (function, line 71) `static int vl_method_set_children_max(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_set_environment` (function, line 91) `static int vl_method_set_environment(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_revert` (function, line 111) `static int vl_method_revert(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_start_stop_exec_queue` (function, line 126) `static int vl_method_start_stop_exec_queue(sd_varlink *link, sd_json_variant *parameters, sd_varl...`
  - `vl_method_exit` (function, line 154) `static int vl_method_exit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `manager_start_varlink_server` (function, line 171) `int manager_start_varlink_server(Manager *manager, int fd)`
  - `udev_varlink_connect` (function, line 226) `int udev_varlink_connect(sd_varlink **ret, usec_t timeout)`
  - `UDEV_VARLINK_ADDRESS` (macro, line 14)

## src/udev/udev-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/udev/udev-watch.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_new_from_watch_handle_at` (function, line 40) `static int device_new_from_watch_handle_at(sd_device **ret, int dirfd, int wd)`
  - `udev_watch_dump` (function, line 63) `void udev_watch_dump(void)`
  - `FOREACH_DIRENT` (function, line 73) `FOREACH_DIRENT(de, dir, break)`
  - `SET_FOREACH` (function, line 125) `SET_FOREACH(w, pending_wds)`
  - `on_synthesized_events_clear` (function, line 145) `static int on_synthesized_events_clear(sd_event_source *s, uint64_t usec, void *userdata)`
  - `synthesize_change_one` (function, line 158) `static int synthesize_change_one(Manager *manager, sd_device *dev)`
  - `synthesize_change_child_handler` (function, line 212) `static int synthesize_change_child_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `synthesize_change` (function, line 220) `static int synthesize_change(Manager *manager, sd_device *dev)`
  - `manager_process_inotify` (function, line 266) `static int manager_process_inotify(Manager *manager, const struct inotify_event *e)`
  - `on_inotify` (function, line 298) `static int on_inotify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `udev_watch_restore` (function, line 318) `static int udev_watch_restore(Manager *manager)`
  - `FOREACH_DIRENT` (function, line 338) `FOREACH_DIRENT(de, dir, break)`
  - `manager_init_inotify` (function, line 363) `int manager_init_inotify(Manager *manager, int fd)`
  - `manager_start_inotify` (function, line 399) `int manager_start_inotify(Manager *manager)`
  - `udev_watch_clear_by_wd` (function, line 426) `static int udev_watch_clear_by_wd(sd_device *dev, int dirfd, int wd)`
  - `udev_watch_clear` (function, line 471) `static int udev_watch_clear(sd_device *dev, int dirfd, int *ret_wd)`
  - `manager_add_watch` (function, line 540) `int manager_add_watch(Manager *manager, sd_device *dev)`
  - `manager_remove_watch` (function, line 602) `int manager_remove_watch(Manager *manager, sd_device *dev)`
  - `on_sigusr1` (function, line 627) `static int on_sigusr1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `notify_and_wait_signal` (function, line 643) `static int notify_and_wait_signal(UdevWorker *worker, sd_device *dev, const char *msg)`
  - `udev_watch_begin` (function, line 669) `int udev_watch_begin(UdevWorker *worker, sd_device *dev)`
  - `udev_watch_end` (function, line 679) `int udev_watch_end(UdevWorker *worker, sd_device *dev)`

## src/udev/udev-watch.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udev-worker.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `udev_worker_done` (function, line 28) `void udev_worker_done(UdevWorker *worker)`
  - `udev_get_whole_disk` (function, line 38) `int udev_get_whole_disk(sd_device *dev, sd_device **ret_device, const char **ret_devname)`
  - `worker_lock_whole_disk` (function, line 85) `static int worker_lock_whole_disk(UdevWorker *worker, sd_device *dev, int *ret_fd)`
  - `worker_mark_block_device_read_only` (function, line 147) `static int worker_mark_block_device_read_only(sd_device *dev)`
  - `worker_process_device` (function, line 193) `static int worker_process_device(UdevWorker *worker, sd_device *dev)`
  - `worker_device_monitor_handler` (function, line 276) `static int worker_device_monitor_handler(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `udev_worker_main` (function, line 311) `int udev_worker_main(UdevWorker *worker, sd_device *dev)`

## src/udev/udev-worker.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevWorker` (struct, line 10)
  - `DEFAULT_WORKER_TIMEOUT_USEC` (macro, line 6)
  - `MIN_WORKER_TIMEOUT_USEC` (macro, line 8)

## src/udev/udevadm-cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 20) `static int help(void)`
  - `parse_argv` (function, line 44) `static int parse_argv(int argc, char *argv[])`
  - `verb_cat_main` (function, line 94) `int verb_cat_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `arg_has_control_commands` (function, line 35) `static bool arg_has_control_commands(void)`
  - `help` (function, line 48) `static int help(void)`
  - `parse_argv` (function, line 70) `static int parse_argv(int argc, char *argv[])`
  - `send_control_commands_via_ctrl` (function, line 198) `static int send_control_commands_via_ctrl(void)`
  - `STRV_FOREACH` (function, line 237) `STRV_FOREACH(env, arg_env)`
  - `send_control_commands` (function, line 262) `static int send_control_commands(void)`
  - `verb_control_main` (function, line 333) `int verb_control_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 15) `static int help(void)`
  - `parse_argv` (function, line 32) `static int parse_argv(int argc, char *argv[])`
  - `verb_hwdb_main` (function, line 80) `int verb_hwdb_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-info.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `SysAttr` (struct, line 118)
  - `skip_attribute` (function, line 103) `static bool skip_attribute(const char *name)`
  - `sysattr_compare` (function, line 122) `static int sysattr_compare(const SysAttr *a, const SysAttr *b)`
  - `print_all_attributes` (function, line 129) `static int print_all_attributes(sd_device *device, bool is_parent)`
  - `FOREACH_DEVICE_SYSATTR` (function, line 156) `FOREACH_DEVICE_SYSATTR(device, name)`
  - `print_device_chain` (function, line 198) `static int print_device_chain(sd_device *device)`
  - `print_all_attributes_in_json` (function, line 225) `static int print_all_attributes_in_json(sd_device *device, bool is_parent)`
  - `FOREACH_DEVICE_SYSATTR` (function, line 258) `FOREACH_DEVICE_SYSATTR(device, name)`
  - `FOREACH_ARRAY` (function, line 294) `FOREACH_ARRAY(i, sysattrs, n_items)`
  - `print_device_chain_in_json` (function, line 307) `static int print_device_chain_in_json(sd_device *device)`
  - `print_record` (function, line 328) `static int print_record(sd_device *device, const char *prefix)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 395) `FOREACH_DEVICE_DEVLINK(device, link)`
  - `record_to_json` (function, line 415) `static int record_to_json(sd_device *device, sd_json_variant **ret)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 451) `FOREACH_DEVICE_PROPERTY(device, key, val)`
  - `stat_device` (function, line 461) `static int stat_device(void)`
  - `add_match_parent` (function, line 480) `static int add_match_parent(sd_device_enumerator *e, const char *s, const char *prefix)`
  - `setup_matches` (function, line 498) `static int setup_matches(sd_device_enumerator *e)`
  - `STRV_FOREACH` (function, line 503) `STRV_FOREACH(n, arg_name_match)`
  - `STRV_FOREACH` (function, line 509) `STRV_FOREACH(p, arg_parent_match)`
  - `STRV_FOREACH` (function, line 515) `STRV_FOREACH(s, arg_subsystem_match)`
  - `STRV_FOREACH` (function, line 521) `STRV_FOREACH(s, arg_subsystem_nomatch)`
  - `STRV_FOREACH` (function, line 527) `STRV_FOREACH(a, arg_attr_match)`
  - `STRV_FOREACH` (function, line 539) `STRV_FOREACH(a, arg_attr_nomatch)`
  - `STRV_FOREACH` (function, line 551) `STRV_FOREACH(p, arg_property_match)`
  - `STRV_FOREACH` (function, line 563) `STRV_FOREACH(t, arg_tag_match)`
  - `STRV_FOREACH` (function, line 569) `STRV_FOREACH(s, arg_sysname_match)`
  - `export_devices` (function, line 584) `static int export_devices(void)`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 605) `FOREACH_DEVICE_AND_SUBSYSTEM(e, d)
                if (sd_json_format_enabled(arg_json_format_fla...`
  - `cleanup_dir` (function, line 620) `static void cleanup_dir(DIR *dir, mode_t mask, int depth)`
  - `FOREACH_DIRENT_ALL` (function, line 626) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_dir_after_db_cleanup` (function, line 657) `static void cleanup_dir_after_db_cleanup(DIR *dir, DIR *datadir)`
  - `FOREACH_DIRENT_ALL` (function, line 660) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_dirs_after_db_cleanup` (function, line 673) `static void cleanup_dirs_after_db_cleanup(DIR *dir, DIR *datadir)`
  - `FOREACH_DIRENT_ALL` (function, line 677) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_db` (function, line 699) `static int cleanup_db(void)`
  - `query_device` (function, line 724) `static int query_device(QueryType query, sd_device* device)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 746) `FOREACH_DEVICE_DEVLINK(device, devlink)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 767) `case QUERY_PROPERTY:
                FOREACH_DEVICE_PROPERTY(device, key, value)`
  - `help` (function, line 801) `static int help(void)`
  - `output_tree_device` (function, line 856) `static int output_tree_device(
                sd_device *device,
                const char *str...`
  - `draw_tree` (function, line 886) `static int draw_tree(
                sd_device *parent,
                sd_device *const array[]...`
  - `print_tree` (function, line 952) `static int print_tree(sd_device* below)`
  - `parse_argv` (function, line 1007) `static int parse_argv(int argc, char *argv[])`
  - `verb_info_main` (function, line 1277) `int verb_info_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1302) `STRV_FOREACH(p, arg_devices)`
  - `TREE_DEPTH_MAX` (macro, line 92)

## src/udev/udevadm-lock.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 34) `static int help(void)`
  - `parse_argv` (function, line 61) `static int parse_argv(int argc, char *argv[])`
  - `find_devno` (function, line 144) `static int find_devno(
                dev_t **devnos,
                size_t *n_devnos,
        ...`
  - `lock_device` (function, line 177) `static int lock_device(
                const char *path,
                dev_t devno,
          ...`
  - `verb_lock_main` (function, line 230) `int verb_lock_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 241) `STRV_FOREACH(i, arg_devices)`
  - `STRV_FOREACH` (function, line 247) `STRV_FOREACH(i, arg_backing)`

## src/udev/udevadm-monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_monitor_handler` (function, line 29) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `setup_monitor` (function, line 62) `static int setup_monitor(MonitorNetlinkGroup sender, sd_event *event, sd_device_monitor **ret)`
  - `HASHMAP_FOREACH_KEY` (function, line 75) `HASHMAP_FOREACH_KEY(devtype, subsystem, arg_subsystem_filter)`
  - `SET_FOREACH` (function, line 82) `SET_FOREACH(tag, arg_tag_filter)`
  - `help` (function, line 98) `static int help(void)`
  - `parse_argv` (function, line 113) `static int parse_argv(int argc, char *argv[])`
  - `verb_monitor_main` (function, line 189) `int verb_monitor_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-settle.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 29) `static int help(void)`
  - `parse_argv` (function, line 41) `static int parse_argv(int argc, char *argv[])`
  - `emit_deprecation_warning` (function, line 88) `static int emit_deprecation_warning(void)`
  - `check` (function, line 158) `static bool check(void)`
  - `on_inotify` (function, line 177) `static int on_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `verb_settle_main` (function, line 186) `int verb_settle_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-test-builtin.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 16) `static int help(void)`
  - `parse_argv` (function, line 30) `static int parse_argv(int argc, char *argv[])`
  - `verb_builtin_main` (function, line 65) `int verb_builtin_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-test.c
- Layer: testing
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 34) `static int help(void)`
  - `parse_argv` (function, line 50) `static int parse_argv(int argc, char *argv[])`
  - `maybe_insert_empty_line` (function, line 117) `static void maybe_insert_empty_line(void)`
  - `verb_test_main` (function, line 131) `int verb_test_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-trigger.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `exec_list` (function, line 73) `static int exec_list(
                sd_device_enumerator *e,
                sd_device_action_t...`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 85) `FOREACH_DEVICE_AND_SUBSYSTEM(e, d)`
  - `device_monitor_handler` (function, line 161) `static int device_monitor_handler(sd_device_monitor *m, sd_device *dev, void *userdata)`
  - `add_device_match` (function, line 199) `static int add_device_match(sd_device_enumerator *e, const char *s, const char *prefix)`
  - `setup_matches` (function, line 217) `static int setup_matches(sd_device_enumerator *e)`
  - `STRV_FOREACH` (function, line 222) `STRV_FOREACH(d, arg_devices)`
  - `STRV_FOREACH` (function, line 228) `STRV_FOREACH(n, arg_name_match)`
  - `STRV_FOREACH` (function, line 234) `STRV_FOREACH(p, arg_parent_match)`
  - `STRV_FOREACH` (function, line 240) `STRV_FOREACH(s, arg_subsystem_match)`
  - `STRV_FOREACH` (function, line 246) `STRV_FOREACH(s, arg_subsystem_nomatch)`
  - `STRV_FOREACH` (function, line 252) `STRV_FOREACH(a, arg_attr_match)`
  - `STRV_FOREACH` (function, line 264) `STRV_FOREACH(a, arg_attr_nomatch)`
  - `STRV_FOREACH` (function, line 276) `STRV_FOREACH(p, arg_property_match)`
  - `STRV_FOREACH` (function, line 288) `STRV_FOREACH(t, arg_tag_match)`
  - `STRV_FOREACH` (function, line 294) `STRV_FOREACH(s, arg_sysname_match)`
  - `STRV_FOREACH` (function, line 300) `STRV_FOREACH(p, arg_prioritized_subsystems)`
  - `help` (function, line 321) `static int help(void)`
  - `parse_argv` (function, line 357) `static int parse_argv(int argc, char *argv[])`
  - `verb_trigger_main` (function, line 536) `int verb_trigger_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `find_device_from_unit` (function, line 27) `static int find_device_from_unit(const char *unit_name, sd_device **ret)`
  - `find_device` (function, line 71) `int find_device(const char *id, const char *prefix, sd_device **ret)`
  - `find_device_with_action` (function, line 100) `int find_device_with_action(const char *id, sd_device_action_t action, sd_device **ret)`
  - `parse_device_action` (function, line 124) `int parse_device_action(const char *str, sd_device_action_t *ret)`
  - `parse_resolve_name_timing` (function, line 140) `int parse_resolve_name_timing(const char *str, ResolveNameTiming *ret)`
  - `parse_key_value_argument` (function, line 155) `int parse_key_value_argument(const char *str, bool require_value, char **key, char **value)`
  - `udev_ping_via_ctrl` (function, line 178) `static int udev_ping_via_ctrl(usec_t timeout_usec, bool ignore_connection_failure)`
  - `udev_ping` (function, line 202) `int udev_ping(usec_t timeout_usec, bool ignore_connection_failure)`
  - `search_rules_file_in_conf_dirs` (function, line 221) `static int search_rules_file_in_conf_dirs(const char *s, const char *root, ConfFile ***files, siz...`
  - `STRV_FOREACH` (function, line 243) `STRV_FOREACH(p, CONF_PATHS_STRV("udev/rules.d"))`
  - `search_rules_file` (function, line 270) `static int search_rules_file(const char *s, const char *root, ConfFile ***files, size_t *n_files)`
  - `search_rules_files` (function, line 318) `int search_rules_files(char * const *a, const char *root, ConfFile ***ret_files, size_t *ret_n_fi...`
  - `STRV_FOREACH` (function, line 339) `STRV_FOREACH(s, a)`

## src/udev/udevadm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udevadm-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 49) `static int parse_argv(int argc, char *argv[])`
  - `verify_rules_file` (function, line 103) `static int verify_rules_file(UdevRules *rules, const ConfFile *c)`
  - `verify_rules` (function, line 127) `static int verify_rules(UdevRules *rules, ConfFile * const *files, size_t n_files)`
  - `FOREACH_ARRAY` (function, line 134) `FOREACH_ARRAY(i, files, n_files)`
  - `verb_verify_main` (function, line 158) `int verb_verify_main(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/udev/udevadm-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `check_device` (function, line 46) `static int check_device(const char *path)`
  - `check` (function, line 73) `static bool check(void)`
  - `STRV_FOREACH` (function, line 84) `STRV_FOREACH(p, arg_devices)`
  - `check_and_exit` (function, line 99) `static int check_and_exit(sd_event *event)`
  - `device_monitor_handler` (function, line 115) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `STRV_FOREACH` (function, line 139) `STRV_FOREACH(p, arg_devices)`
  - `setup_monitor` (function, line 174) `static int setup_monitor(sd_event *event, MonitorNetlinkGroup group, const char *description, sd_...`
  - `on_inotify` (function, line 201) `static int on_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `setup_inotify` (function, line 205) `static int setup_inotify(sd_event *event)`
  - `setup_timer` (function, line 225) `static int setup_timer(sd_event *event)`
  - `on_periodic_timer` (function, line 248) `static int on_periodic_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `reset_timer` (function, line 275) `static int reset_timer(sd_event *e, sd_event_source **s)`
  - `setup_periodic_timer` (function, line 280) `static int setup_periodic_timer(sd_event *event)`
  - `help` (function, line 298) `static int help(void)`
  - `parse_argv` (function, line 312) `static int parse_argv(int argc, char *argv[])`
  - `verb_wait_main` (function, line 378) `int verb_wait_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 387) `STRV_FOREACH(p, arg_devices)`

## src/udev/udevadm.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 15) `static int help(void)`
  - `parse_argv` (function, line 49) `static int parse_argv(int argc, char *argv[])`
  - `print_version` (function, line 87) `int print_version(void)`
  - `verb_version_main` (function, line 93) `static int verb_version_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_help_main` (function, line 97) `static int verb_help_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `udevadm_main` (function, line 101) `static int udevadm_main(int argc, char *argv[])`
  - `run` (function, line 123) `static int run(int argc, char *argv[])`

## src/udev/udevadm.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/udev/udevd.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `run_udevd` (function, line 27) `int run_udevd(int argc, char *argv[])`

## src/udev/udevd.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
