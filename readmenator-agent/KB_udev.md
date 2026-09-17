# Subsystem: udev

## src/udev/fuzz-udev-rule-parse-value.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 9) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/string.h`, `src/udev/udev-rules.h`

## src/udev/fuzz-udev-rules.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 12) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/conf-files.h`, `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/shared/tests.h`, `src/udev/udev-rules.h`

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
  - `TEST` (function, line 6) `TEST(udev_builtin_cmd_to_ptr)`
- Depends on: `src/shared/tests.h`, `src/udev/udev-builtin.h`

## src/udev/test-udev-format.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_resolve_subsys_kernel_one` (function, line 9) `static void test_udev_resolve_subsys_kernel_one(const char *str, bool read_value, int retval, con...`
  - `TEST` (function, line 20) `TEST(udev_resolve_subsys_kernel)`
  - `intro` (function, line 39) `static int intro(void)`
- Depends on: `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/string-util.h`, `src/shared/tests.h`, `src/udev/udev-format.h`

## src/udev/test-udev-manager.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(devpath_conflict)`
- Depends on: `src/shared/tests.h`, `src/udev/udev-manager.h`

## src/udev/test-udev-node.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_node_escape_path_one` (function, line 7) `static void test_udev_node_escape_path_one(const char *path, const char *expected)`
  - `TEST` (function, line 17) `TEST(udev_node_escape_path)`
- Depends on: `src/basic/log.h`, `src/shared/tests.h`, `src/udev/udev-node.h`

## src/udev/test-udev-rule-runner.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fakefs` (struct, line 59)
  - `device_new_from_synthetic_event` (function, line 29) `static int device_new_from_synthetic_event(sd_device **ret, const char *syspath, const char *action)`
  - `fake_filesystems` (function, line 58) `static int fake_filesystems(void)`
  - `FOREACH_ELEMENT` (function, line 77) `FOREACH_ELEMENT(fakefs, fakefss)`
  - `run` (function, line 87) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/selinux-util.h`, `src/shared/tests.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`

## src/udev/test-udev-rules.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_rule_parse_value_one` (function, line 7) `static void test_udev_rule_parse_value_one(const char *in, const char *expected_value, bool expec...`
  - `TEST` (function, line 33) `TEST(udev_rule_parse_value)`
- Depends on: `src/basic/string-util.h`, `src/shared/tests.h`, `src/udev/udev-rules.h`

## src/udev/test-udev-spawn.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_event_spawn_core` (function, line 18) `static void test_event_spawn_core(bool with_pidfd, const char *cmd, char *result_buf, size_t buf_...`
  - `test_event_spawn_cat` (function, line 31) `static void test_event_spawn_cat(bool with_pidfd, size_t buf_size)`
  - `test_event_spawn_self` (function, line 53) `static void test_event_spawn_self(const char *self, const char *arg, bool with_pidfd)`
  - `test1` (function, line 72) `static void test1(void)`
  - `test2` (function, line 77) `static void test2(void)`
  - `main` (function, line 87) `int main(int argc, char *argv[])`
  - `BUF_SIZE` (macro, line 16) `#define BUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/shared/tests.h`, `src/systemd/sd-device.h`, `src/udev/udev-event.h`, `src/udev/udev-spawn.h`

## src/udev/udev-builtin-blkid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `print_property` (function, line 34) `static void print_property(UdevEvent *event, const char *name, const char *value)`
  - `find_gpt_root` (function, line 125) `static int find_gpt_root(UdevEvent *event, blkid_probe pr, const char *loop_backing_fname)`
  - `probe_superblocks` (function, line 319) `static int probe_superblocks(blkid_probe pr)`
  - `read_loopback_backing_inode` (function, line 353) `static int read_loopback_backing_inode(
                sd_device *dev,
                int fd,
 ...`
  - `builtin_blkid` (function, line 424) `static int builtin_blkid(UdevEvent *event, int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blkid-util.h`, `src/shared/blockdev-util.h`, `src/shared/efi-loader.h`, `src/shared/gpt.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-btrfs.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_btrfs` (function, line 13) `static int builtin_btrfs(UdevEvent *event, int argc, char *argv[])`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/btrfs.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-dissect_image.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `acquire_image_policy` (function, line 23) `static int acquire_image_policy(ImagePolicy **ret)`
  - `acquire_verity_settings` (function, line 51) `static int acquire_verity_settings(VeritySettings *ret)`
  - `acquire_image_filter` (function, line 86) `static int acquire_image_filter(ImageFilter **ret)`
  - `verb_probe` (function, line 107) `static int verb_probe(UdevEvent *event, sd_device *dev)`
  - `FOREACH_ELEMENT` (function, line 247) `FOREACH_ELEMENT(p, image->partitions)`
  - `verb_copy` (function, line 333) `static int verb_copy(UdevEvent *event, sd_device *dev)`
  - `FOREACH_STRING` (function, line 369) `FOREACH_STRING(f,
                       "_DESIGNATOR", "_ARCHITECTURE",
                       "...`
  - `builtin_dissect_image` (function, line 399) `static int builtin_dissect_image(UdevEvent *event, int argc, char *argv[])`
  - `builtin_dissect_image_init` (function, line 415) `static int builtin_dissect_image_init(void)`
  - `builtin_dissect_image_exit` (function, line 433) `static void builtin_dissect_image_exit(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-factory_reset.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_factory_reset` (function, line 13) `static int builtin_factory_reset(UdevEvent *event, int argc, char *argv[])`
- Depends on: `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/factory-reset.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-hwdb.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_builtin_hwdb_lookup` (function, line 18) `int udev_builtin_hwdb_lookup(
                UdevEvent *event,
                const char *prefi...`
  - `SD_HWDB_FOREACH_PROPERTY` (function, line 38) `SD_HWDB_FOREACH_PROPERTY(hwdb, modalias, key, value)`
  - `modalias_usb` (function, line 50) `static const char* modalias_usb(sd_device *dev, char *s, size_t size)`
  - `udev_builtin_hwdb_search` (function, line 68) `static int udev_builtin_hwdb_search(
                UdevEvent *event,
                sd_device ...`
  - `builtin_hwdb` (function, line 130) `static int builtin_hwdb(UdevEvent *event, int argc, char *argv[])`
  - `builtin_hwdb_init` (function, line 198) `static int builtin_hwdb_init(void)`
  - `builtin_hwdb_exit` (function, line 213) `static void builtin_hwdb_exit(void)`
  - `builtin_hwdb_should_reload` (function, line 219) `static bool builtin_hwdb_should_reload(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/hwdb-util.h`, `src/systemd/sd-hwdb.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-input_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `range` (struct, line 27)
  - `abs_size_mm` (function, line 38) `static int abs_size_mm(const struct input_absinfo *absinfo)`
  - `extract_info` (function, line 43) `static void extract_info(UdevEvent *event)`
  - `get_cap_mask` (function, line 75) `static void get_cap_mask(
                sd_device *pdev,
                const char *attr,
    ...`
  - `get_input_id` (function, line 132) `static struct input_id get_input_id(sd_device *dev)`
  - `test_pointers` (function, line 149) `static bool test_pointers(
                UdevEvent *event,
                const struct input_i...`
  - `range` (function, line 218) `* with more than 16 buttons runs into the joystick range (e.g. Mad
         * Catz Mad Catz M.M.O...`
  - `test_key` (function, line 333) `static bool test_key(
                UdevEvent *event,
                const unsigned long *bitm...`
  - `builtin_input_id` (function, line 376) `static int builtin_input_id(UdevEvent *event, int argc, char *argv[])`
  - `BITS_PER_LONG` (macro, line 20) `#define BITS_PER_LONG`
  - `NBITS` (macro, line 21) `#define NBITS(x)`
  - `OFF` (macro, line 22) `#define OFF(x)`
  - `BIT` (macro, line 23) `#define BIT(x)`
  - `LONG` (macro, line 24) `#define LONG(x)`
  - `test_bit` (macro, line 25) `#define test_bit(bit, array)`
- Depends on: `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/input.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-keyboard.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `install_force_release` (function, line 20) `static int install_force_release(sd_device *dev, const unsigned *release, unsigned release_count)`
  - `map_keycode` (function, line 57) `static int map_keycode(sd_device *dev, int fd, int scancode, const char *keycode)`
  - `parse_token` (function, line 89) `static const char* parse_token(const char *current, int32_t *val_out)`
  - `override_abs` (function, line 109) `static int override_abs(sd_device *dev, int fd, unsigned evcode, const char *value)`
  - `set_trackpoint_sensitivity` (function, line 133) `static int set_trackpoint_sensitivity(sd_device *dev, const char *value)`
  - `builtin_keyboard` (function, line 161) `static int builtin_keyboard(UdevEvent *event, int argc, char *argv[])`
  - `FOREACH_DEVICE_PROPERTY` (function, line 177) `FOREACH_DEVICE_PROPERTY(dev, key, value)
                if (startswith(key, "KEYBOARD_KEY_"))`
  - `keyboard_lookup_key` (function, line 17) `static const struct key_name *keyboard_lookup_key(const char *str, GPERF_LEN_TYPE len);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/input.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-kmod.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_kmod` (function, line 16) `static int builtin_kmod(UdevEvent *event, int argc, char *argv[])`
  - `builtin_kmod_init` (function, line 50) `static int builtin_kmod_init(void)`
  - `builtin_kmod_exit` (function, line 65) `static void builtin_kmod_exit(void)`
  - `builtin_kmod_should_reload` (function, line 74) `static bool builtin_kmod_should_reload(void)`
- Depends on: `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/module-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-net_driver.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_driver_set_driver` (function, line 11) `static int builtin_net_driver_set_driver(UdevEvent *event, int argc, char **argv)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/ethtool-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-net_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_invalid_device_attr` (function, line 40) `static int log_invalid_device_attr(sd_device *dev, const char *attr, const char *value)`
  - `device_get_parent_skip_virtio` (function, line 46) `static int device_get_parent_skip_virtio(sd_device *dev, sd_device **ret)`
  - `get_matching_parent` (function, line 71) `static int get_matching_parent(
                sd_device *dev,
                char * const *par...`
  - `get_first_syspath_component` (function, line 101) `static int get_first_syspath_component(sd_device *dev, const char *prefix, char **ret)`
  - `get_virtfn_info` (function, line 130) `static int get_virtfn_info(sd_device *pcidev, sd_device **ret_physfn_pcidev, char **ret_suffix)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 149) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(physfn_pcidev, child, name)`
  - `get_port_specifier` (function, line 176) `static int get_port_specifier(sd_device *dev, char **ret)`
  - `is_valid_onboard_index` (function, line 234) `static bool is_valid_onboard_index(unsigned idx)`
  - `pci_get_onboard_index` (function, line 244) `static int pci_get_onboard_index(sd_device *dev, unsigned *ret)`
  - `names_pci_onboard` (function, line 270) `static int names_pci_onboard(UdevEvent *event, sd_device *pci_dev, const char *prefix, const char...`
  - `names_pci_onboard_label` (function, line 299) `static int names_pci_onboard_label(UdevEvent *event, sd_device *pci_dev, const char *prefix)`
  - `is_pci_multifunction` (function, line 325) `static int is_pci_multifunction(sd_device *dev)`
  - `is_pci_ari_enabled` (function, line 352) `static bool is_pci_ari_enabled(sd_device *dev)`
  - `is_pci_bridge` (function, line 358) `static bool is_pci_bridge(sd_device *dev)`
  - `parse_hotplug_slot_from_function_id` (function, line 382) `static int parse_hotplug_slot_from_function_id(sd_device *dev, int slots_dirfd, uint32_t *ret)`
  - `pci_get_hotplug_slot_from_address` (function, line 430) `static int pci_get_hotplug_slot_from_address(
                sd_device *dev,
                sd_...`
  - `FOREACH_DIRENT_ALL` (function, line 449) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `pci_get_hotplug_slot` (function, line 483) `static int pci_get_hotplug_slot(sd_device *dev, uint32_t *ret)`
  - `get_device_firmware_node_sun` (function, line 540) `static int get_device_firmware_node_sun(sd_device *dev, uint32_t *ret)`
  - `pci_get_slot_from_firmware_node_sun` (function, line 562) `static int pci_get_slot_from_firmware_node_sun(sd_device *dev, uint32_t *ret)`
  - `get_pci_slot_specifiers` (function, line 592) `static int get_pci_slot_specifiers(
                sd_device *dev,
                char **ret_do...`
  - `names_pci_slot` (function, line 649) `static int names_pci_slot(UdevEvent *event, sd_device *pci_dev, const char *prefix, const char *s...`
  - `names_vio` (function, line 698) `static int names_vio(UdevEvent *event, const char *prefix)`
  - `names_platform` (function, line 742) `static int names_platform(UdevEvent *event, const char *prefix)`
  - `names_devicetree_alias_prefix` (function, line 803) `static int names_devicetree_alias_prefix(UdevEvent *event, const char *prefix, const char *alias_...`
  - `FOREACH_DEVICE_SYSATTR` (function, line 871) `FOREACH_DEVICE_SYSATTR(aliases_dev, alias)`
  - `names_devicetree` (function, line 914) `static int names_devicetree(UdevEvent *event, const char *prefix)`
  - `names_pci` (function, line 941) `static int names_pci(UdevEvent *event, const char *prefix)`
  - `get_usb_specifier` (function, line 964) `static int get_usb_specifier(sd_device *dev, char **ret)`
  - `names_usb` (function, line 1023) `static int names_usb(UdevEvent *event, const char *prefix)`
  - `get_bcma_specifier` (function, line 1056) `static int get_bcma_specifier(sd_device *dev, char **ret)`
  - `names_bcma` (function, line 1086) `static int names_bcma(UdevEvent *event, const char *prefix)`
  - `names_ccw` (function, line 1108) `static int names_ccw(UdevEvent *event, const char *prefix)`
  - `ieee_oui` (function, line 1156) `static int ieee_oui(UdevEvent *event, const struct hw_addr_data *hw_addr)`
  - `names_mac` (function, line 1182) `static int names_mac(UdevEvent *event, const char *prefix)`
  - `names_netdevsim` (function, line 1235) `static int names_netdevsim(UdevEvent *event, const char *prefix)`
  - `names_xen` (function, line 1273) `static int names_xen(UdevEvent *event, const char *prefix)`
  - `get_ifname_prefix` (function, line 1313) `static int get_ifname_prefix(sd_device *dev, const char **ret)`
  - `device_is_stacked` (function, line 1358) `static int device_is_stacked(sd_device *dev)`
  - `builtin_net_id` (function, line 1374) `static int builtin_net_id(UdevEvent *event, int argc, char *argv[])`
  - `builtin_net_id_init` (function, line 1408) `static int builtin_net_id_init(void)`
  - `ONBOARD_14BIT_INDEX_MAX` (macro, line 37) `#define ONBOARD_14BIT_INDEX_MAX`
  - `ONBOARD_16BIT_INDEX_MAX` (macro, line 38) `#define ONBOARD_16BIT_INDEX_MAX`
  - `PCI_HEADER_TYPE_MULTIFUNC` (macro, line 345) `#define PCI_HEADER_TYPE_MULTIFUNC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/netdevice.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/netif-naming-scheme.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-net_setup_link.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_setup_link` (function, line 12) `static int builtin_net_setup_link(UdevEvent *event, int argc, char **argv)`
  - `builtin_net_setup_link_init` (function, line 70) `static int builtin_net_setup_link_init(void)`
  - `builtin_net_setup_link_exit` (function, line 88) `static void builtin_net_setup_link_exit(void)`
  - `builtin_net_setup_link_should_reload` (function, line 93) `static bool builtin_net_setup_link_should_reload(void)`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/netif-naming-scheme.h`, `src/udev/net/link-config.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-path_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `_printf_` (function, line 23) `_printf_(2,3)
static void path_prepend(char **path, const char *fmt, ...)`
  - `format_lun_number` (function, line 55) `static int format_lun_number(sd_device *dev, char **path)`
  - `skip_subsystem` (function, line 72) `static sd_device* skip_subsystem(sd_device *dev, const char *subsys)`
  - `handle_scsi_fibre_channel` (function, line 97) `static sd_device* handle_scsi_fibre_channel(sd_device *parent, char **path)`
  - `handle_scsi_sas_wide_port` (function, line 120) `static sd_device* handle_scsi_sas_wide_port(sd_device *parent, char **path)`
  - `handle_scsi_sas` (function, line 145) `static sd_device* handle_scsi_sas(sd_device *parent, char **path)`
  - `handle_scsi_iscsi` (function, line 204) `static sd_device* handle_scsi_iscsi(sd_device *parent, char **path)`
  - `handle_scsi_ata` (function, line 247) `static sd_device* handle_scsi_ata(sd_device *parent, char **path, char **compat_path)`
  - `handle_scsi_default` (function, line 289) `static sd_device* handle_scsi_default(sd_device *parent, char **path)`
  - `FOREACH_DIRENT_ALL` (function, line 336) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `handle_scsi_hyperv` (function, line 363) `static sd_device* handle_scsi_hyperv(sd_device *parent, char **path, size_t guid_str_len)`
  - `handle_scsi` (function, line 398) `static sd_device* handle_scsi(sd_device *parent, char **path, char **compat_path, bool *supported...`
  - `handle_cciss` (function, line 441) `static sd_device* handle_cciss(sd_device *parent, char **path)`
  - `handle_scsi_tape` (function, line 454) `static void handle_scsi_tape(sd_device *dev, char **path)`
  - `get_usb_revision` (function, line 470) `static int get_usb_revision(sd_device *dev)`
  - `handle_usb` (function, line 512) `static sd_device* handle_usb(sd_device *parent, char **path)`
  - `handle_bcma` (function, line 550) `static sd_device* handle_bcma(sd_device *parent, char **path)`
  - `handle_ap` (function, line 564) `static sd_device* handle_ap(sd_device *parent, char **path)`
  - `find_real_nvme_parent` (function, line 583) `static int find_real_nvme_parent(sd_device *dev, sd_device **ret)`
  - `add_id_with_usb_revision` (function, line 629) `static void add_id_with_usb_revision(UdevEvent *event, char *path)`
  - `add_id_tag` (function, line 652) `static void add_id_tag(UdevEvent *event, const char *path)`
  - `builtin_path_id` (function, line 683) `static int builtin_path_id(UdevEvent *event, int argc, char *argv[])`
  - `two` (function, line 534) `* * xHCI host controllers may register two (or more?) USB root hubs for USB 2.0 and USB 3.0, and the * sysname, whose host number replaced with 0, of a device under the hubs may conflict with others. `
  - `kernel` (function, line 589) `* NVMe multipathing is enabled in the kernel (/sys/module/nvme_core/parameters/multipath is Y), * then the syspath is something like the following: * /sys/devices/virtual/nvme-subsystem/nvme-subsys0/n`
  - `nvme_alloc_ns` (function, line 605) `* See nvme_alloc_ns() and nvme_init_ctrl() in drivers/nvme/host/core.c for more details. */ end = startswith(sysname, "nvme");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-tpm2_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_tpm2_id` (function, line 8) `static int builtin_tpm2_id(UdevEvent *event, int argc, char *argv[])`
- Depends on: `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/tpm2-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-uaccess.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_uaccess` (function, line 17) `static int builtin_uaccess(UdevEvent *event, int argc, char *argv[])`
  - `FOREACH_DEVICE_CURRENT_TAG` (function, line 67) `FOREACH_DEVICE_CURRENT_TAG(dev, tag)
                if (startswith(tag, "xaccess-"))`
  - `STRV_FOREACH` (function, line 78) `STRV_FOREACH(s, sessions)`
  - `STRV_FOREACH` (function, line 102) `STRV_FOREACH(id, extra_devices)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/login-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/acl-util.h`, `src/systemd/sd-login.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-usb_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `usb_interface_descriptor` (struct, line 134)
  - `set_usb_mass_storage_ifsubtype` (function, line 70) `static int set_usb_mass_storage_ifsubtype(char *to, const char *from, size_t len)`
  - `set_scsi_type` (function, line 97) `static void set_scsi_type(char *to, const char *from, size_t len)`
  - `dev_if_packed_info` (function, line 126) `static int dev_if_packed_info(sd_device *dev, char *ifs_str, size_t len)`
  - `builtin_usb_id` (function, line 217) `static int builtin_usb_id(UdevEvent *event, int argc, char *argv[])`
  - `USB_DT_DEVICE` (macro, line 123) `#define USB_DT_DEVICE`
  - `USB_DT_INTERFACE` (macro, line 124) `#define USB_DT_INTERFACE`
- Depends on: `src/basic/device-nodes.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/udev-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_builtin_init` (function, line 41) `void udev_builtin_init(void)`
  - `udev_builtin_exit` (function, line 47) `void udev_builtin_exit(void)`
  - `udev_builtin_should_reload` (function, line 53) `UdevReloadFlags udev_builtin_should_reload(void)`
  - `udev_builtin_reload` (function, line 66) `void udev_builtin_reload(UdevReloadFlags flags)`
  - `udev_builtin_list` (function, line 77) `void udev_builtin_list(void)`
  - `udev_builtin_name` (function, line 83) `const char* udev_builtin_name(UdevBuiltinCommand cmd)`
  - `udev_builtin_run_once` (function, line 92) `bool udev_builtin_run_once(UdevBuiltinCommand cmd)`
  - `udev_builtin_lookup` (function, line 101) `UdevBuiltinCommand udev_builtin_lookup(const char *command)`
  - `udev_builtin_run` (function, line 115) `int udev_builtin_run(UdevEvent *event, UdevBuiltinCommand cmd, const char *command)`
  - `udev_builtin_add_property` (function, line 136) `int udev_builtin_add_property(UdevEvent *event, const char *key, const char *val)`
  - `udev_builtin_add_propertyf` (function, line 160) `int udev_builtin_add_propertyf(UdevEvent *event, const char *key, const char *valf, ...)`
  - `udev_builtin_import_property` (function, line 178) `int udev_builtin_import_property(UdevEvent *event, const char *key)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevBuiltin` (struct, line 7)
  - `udev_builtin_exitp` (function, line 56) `static inline void udev_builtin_exitp(bool *p)`
  - `udev_builtin_init` (function, line 54) `void udev_builtin_init(void);`
  - `udev_builtin_exit` (function, line 55) `void udev_builtin_exit(void);`
  - `udev_builtin_name` (function, line 66) `const char* udev_builtin_name(UdevBuiltinCommand cmd);`
  - `udev_builtin_run_once` (function, line 67) `bool udev_builtin_run_once(UdevBuiltinCommand cmd);`
  - `udev_builtin_run` (function, line 68) `int udev_builtin_run(UdevEvent *event, UdevBuiltinCommand cmd, const char *command);`
  - `udev_builtin_list` (function, line 69) `void udev_builtin_list(void);`
  - `udev_builtin_reload` (function, line 71) `void udev_builtin_reload(UdevReloadFlags flags);`
  - `udev_builtin_add_property` (function, line 72) `int udev_builtin_add_property(UdevEvent *event, const char *key, const char *val);`
  - `udev_builtin_add_propertyf` (function, line 73) `int udev_builtin_add_propertyf(UdevEvent *event, const char *key, const char *valf, ...) _printf_(3, 4);`
  - `udev_builtin_import_property` (function, line 74) `int udev_builtin_import_property(UdevEvent *event, const char *key);`
  - `udev_builtin_hwdb_lookup` (function, line 75) `int udev_builtin_hwdb_lookup(UdevEvent *event, const char *prefix, const char *modalias, const char *filter);`
  - `udev_builtin_blkid` (variable, line 31) `extern const UdevBuiltin udev_builtin_blkid;`
  - `udev_builtin_btrfs` (variable, line 33) `extern const UdevBuiltin udev_builtin_btrfs;`
  - `udev_builtin_dissect_image` (variable, line 34) `extern const UdevBuiltin udev_builtin_dissect_image;`
  - `udev_builtin_factory_reset` (variable, line 35) `extern const UdevBuiltin udev_builtin_factory_reset;`
  - `udev_builtin_hwdb` (variable, line 36) `extern const UdevBuiltin udev_builtin_hwdb;`
  - `udev_builtin_input_id` (variable, line 37) `extern const UdevBuiltin udev_builtin_input_id;`
  - `udev_builtin_keyboard` (variable, line 38) `extern const UdevBuiltin udev_builtin_keyboard;`
  - `udev_builtin_kmod` (variable, line 40) `extern const UdevBuiltin udev_builtin_kmod;`
  - `udev_builtin_net_driver` (variable, line 42) `extern const UdevBuiltin udev_builtin_net_driver;`
  - `udev_builtin_net_id` (variable, line 43) `extern const UdevBuiltin udev_builtin_net_id;`
  - `udev_builtin_net_setup_link` (variable, line 44) `extern const UdevBuiltin udev_builtin_net_setup_link;`
  - `udev_builtin_path_id` (variable, line 45) `extern const UdevBuiltin udev_builtin_path_id;`
  - `udev_builtin_tpm2_id` (variable, line 47) `extern const UdevBuiltin udev_builtin_tpm2_id;`
  - `udev_builtin_uaccess` (variable, line 50) `extern const UdevBuiltin udev_builtin_uaccess;`
  - `udev_builtin_usb_id` (variable, line 52) `extern const UdevBuiltin udev_builtin_usb_id;`
  - `UDEV_BUILTIN_CMD_TO_PTR` (macro, line 17) `#define UDEV_BUILTIN_CMD_TO_PTR(u)`
  - `PTR_TO_UDEV_BUILTIN_CMD` (macro, line 23) `#define PTR_TO_UDEV_BUILTIN_CMD(p)`
  - `_UDEV_BUILTIN_DESTRUCTOR` (macro, line 60) `#define _UDEV_BUILTIN_DESTRUCTOR(u)`
  - `UDEV_BUILTIN_DESTRUCTOR` (macro, line 62) `#define UDEV_BUILTIN_DESTRUCTOR`
- Depends on: `src/udev/udev-event.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/net/link-config.c`, `src/udev/test-udev-builtin.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-factory_reset.c`, `src/udev/udev-builtin-hwdb.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-kmod.c`, `src/udev/udev-builtin-net_driver.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-net_setup_link.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-tpm2_id.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-builtin.c`, `src/udev/udev-dump.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`

## src/udev/udev-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `manager_parse_udev_config` (function, line 37) `static void manager_parse_udev_config(UdevConfig *config)`
  - `parse_proc_cmdline_item` (function, line 61) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `help` (function, line 151) `static int help(void)`
  - `parse_argv` (function, line 177) `static int parse_argv(int argc, char *argv[], UdevConfig *config)`
  - `manager_merge_config_log_level` (function, line 283) `static void manager_merge_config_log_level(Manager *manager)`
  - `manager_merge_config` (function, line 294) `static void manager_merge_config(Manager *manager)`
  - `udev_config_set_default_children_max` (function, line 308) `static void udev_config_set_default_children_max(UdevConfig *config)`
  - `manager_set_children_max` (function, line 330) `void manager_set_children_max(Manager *manager, unsigned n)`
  - `manager_set_log_level` (function, line 341) `void manager_set_log_level(Manager *manager, int log_level)`
  - `manager_set_trace` (function, line 357) `void manager_set_trace(Manager *manager, bool enable)`
  - `manager_adjust_config` (function, line 372) `static void manager_adjust_config(UdevConfig *config)`
  - `manager_set_environment_one` (function, line 396) `static int manager_set_environment_one(Manager *manager, const char *s)`
  - `manager_set_environment` (function, line 431) `void manager_set_environment(Manager *manager, char * const *v)`
  - `STRV_FOREACH` (function, line 437) `STRV_FOREACH(s, v)`
  - `manager_load` (function, line 448) `int manager_load(Manager *manager, int argc, char *argv[])`
  - `manager_needs_reload` (function, line 474) `static UdevReloadFlags manager_needs_reload(Manager *manager, const UdevConfig *old)`
  - `manager_reload_config` (function, line 492) `UdevReloadFlags manager_reload_config(Manager *manager)`
  - `manager_revert_config` (function, line 505) `UdevReloadFlags manager_revert_config(Manager *manager)`
  - `manager_serialize_config` (function, line 523) `int manager_serialize_config(Manager *manager)`
  - `HASHMAP_FOREACH_KEY` (function, line 550) `HASHMAP_FOREACH_KEY(v, k, manager->properties)`
  - `manager_deserialize_config` (function, line 569) `int manager_deserialize_config(Manager *manager, int *fd)`
  - `extra_timeout_usec` (function, line 630) `static usec_t extra_timeout_usec(void)`
  - `manager_kill_worker_timeout` (function, line 658) `usec_t manager_kill_worker_timeout(Manager *manager)`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 35) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_resolve_name_timing, resolve_name_timing, ResolveNameTiming);`
  - `WORKER_NUM_MAX` (macro, line 29) `#define WORKER_NUM_MAX`
  - `MERGE_NON_NEGATIVE` (macro, line 260) `#define MERGE_NON_NEGATIVE(name, default_value)`
  - `MERGE_NON_ZERO` (macro, line 268) `#define MERGE_NON_ZERO(name, default_value)`
  - `MERGE_BOOL` (macro, line 276) `#define MERGE_BOOL(name)`
- Depends on: `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/conf-parser.h`, `src/shared/cpu-set-util.h`, `src/shared/daemon-util.h`, `src/shared/pretty-print.h`, `src/shared/serialize.h`, `src/shared/udev-util.h`, `src/udev/udev-config.h`, `src/udev/udev-manager.h`, `src/udev/udev-rules.h`, `src/udev/udev-worker.h`

## src/udev/udev-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevConfig` (struct, line 9)
  - `log_level` (type_alias, line 8) `typedef struct UdevConfig { int log_level;`
  - `manager_set_children_max` (function, line 26) `void manager_set_children_max(Manager *manager, unsigned n);`
  - `manager_set_log_level` (function, line 27) `void manager_set_log_level(Manager *manager, int log_level);`
  - `manager_set_trace` (function, line 28) `void manager_set_trace(Manager *manager, bool enable);`
  - `manager_set_environment` (function, line 29) `void manager_set_environment(Manager *manager, char * const *v);`
  - `manager_load` (function, line 31) `int manager_load(Manager *manager, int argc, char *argv[]);`
  - `manager_serialize_config` (function, line 35) `int manager_serialize_config(Manager *manager);`
  - `manager_deserialize_config` (function, line 36) `int manager_deserialize_config(Manager *manager, int *fd);`
  - `manager_kill_worker_timeout` (function, line 38) `usec_t manager_kill_worker_timeout(Manager *manager);`
  - `arg_daemonize` (variable, line 7) `extern bool arg_daemonize;`
  - `UDEV_CONFIG_INIT` (macro, line 20) `#define UDEV_CONFIG_INIT`
- Depends on: `src/udev/udev-def.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-config.c`, `src/udev/udev-manager.c`, `src/udev/udev-manager.h`, `src/udev/udev-worker.h`, `src/udev/udevd.c`

## src/udev/udev-ctrl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UdevCtrlMessageWire` (struct, line 22)
  - `UdevCtrl` (struct, line 29)
  - `version` (type_alias, line 21) `typedef struct UdevCtrlMessageWire { char version[16];`
  - `udev_ctrl_new_from_fd` (function, line 44) `int udev_ctrl_new_from_fd(UdevCtrl **ret, int fd)`
  - `udev_ctrl_enable_receiving` (function, line 88) `int udev_ctrl_enable_receiving(UdevCtrl *uctrl)`
  - `udev_ctrl_disconnect` (function, line 105) `static void udev_ctrl_disconnect(UdevCtrl *uctrl)`
  - `udev_ctrl_free` (function, line 113) `static UdevCtrl *udev_ctrl_free(UdevCtrl *uctrl)`
  - `udev_ctrl_attach_event` (function, line 127) `int udev_ctrl_attach_event(UdevCtrl *uctrl, sd_event *event)`
  - `udev_ctrl_get_event_source` (function, line 144) `sd_event_source *udev_ctrl_get_event_source(UdevCtrl *uctrl)`
  - `udev_ctrl_disconnect_and_listen_again` (function, line 150) `static void udev_ctrl_disconnect_and_listen_again(UdevCtrl *uctrl)`
  - `udev_ctrl_connection_event_handler` (function, line 159) `static int udev_ctrl_connection_event_handler(sd_event_source *s, int fd, uint32_t revents, void ...`
  - `udev_ctrl_event_handler` (function, line 227) `static int udev_ctrl_event_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `udev_ctrl_start` (function, line 268) `int udev_ctrl_start(UdevCtrl *uctrl, udev_ctrl_handler_t callback, void *userdata)`
  - `udev_ctrl_send` (function, line 295) `int udev_ctrl_send(UdevCtrl *uctrl, UdevCtrlMessageType type, const void *data)`
  - `udev_ctrl_wait` (function, line 320) `int udev_ctrl_wait(UdevCtrl *uctrl, usec_t timeout)`
  - `UDEV_CTRL_MAGIC` (macro, line 20) `#define UDEV_CTRL_MAGIC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/strxcpyx.h`, `src/systemd/sd-event.h`, `src/udev/udev-ctrl.h`

## src/udev/udev-ctrl.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevCtrlMessageType` (enum, line 6)
  - `UdevCtrlMessageValue` (union, line 18)
  - `udev_ctrl_new` (function, line 27) `static inline int udev_ctrl_new(UdevCtrl **ret)`
  - `udev_ctrl_send_set_log_level` (function, line 40) `static inline int udev_ctrl_send_set_log_level(UdevCtrl *uctrl, int priority)`
  - `udev_ctrl_send_stop_exec_queue` (function, line 44) `static inline int udev_ctrl_send_stop_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_start_exec_queue` (function, line 48) `static inline int udev_ctrl_send_start_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_reload` (function, line 52) `static inline int udev_ctrl_send_reload(UdevCtrl *uctrl)`
  - `udev_ctrl_send_set_env` (function, line 56) `static inline int udev_ctrl_send_set_env(UdevCtrl *uctrl, const char *key)`
  - `udev_ctrl_send_set_children_max` (function, line 60) `static inline int udev_ctrl_send_set_children_max(UdevCtrl *uctrl, int count)`
  - `udev_ctrl_send_ping` (function, line 64) `static inline int udev_ctrl_send_ping(UdevCtrl *uctrl)`
  - `udev_ctrl_send_exit` (function, line 68) `static inline int udev_ctrl_send_exit(UdevCtrl *uctrl)`
  - `udev_ctrl_new_from_fd` (function, line 26) `int udev_ctrl_new_from_fd(UdevCtrl **ret, int fd);`
  - `udev_ctrl_enable_receiving` (function, line 31) `int udev_ctrl_enable_receiving(UdevCtrl *uctrl);`
  - `udev_ctrl_attach_event` (function, line 33) `int udev_ctrl_attach_event(UdevCtrl *uctrl, sd_event *event);`
  - `udev_ctrl_start` (function, line 34) `int udev_ctrl_start(UdevCtrl *uctrl, udev_ctrl_handler_t callback, void *userdata);`
  - `udev_ctrl_get_event_source` (function, line 35) `sd_event_source *udev_ctrl_get_event_source(UdevCtrl *uctrl);`
  - `udev_ctrl_wait` (function, line 37) `int udev_ctrl_wait(UdevCtrl *uctrl, usec_t timeout);`
  - `udev_ctrl_send` (function, line 39) `int udev_ctrl_send(UdevCtrl *uctrl, UdevCtrlMessageType type, const void *data);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-ctrl.c`, `src/udev/udev-manager-ctrl.c`, `src/udev/udev-manager.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-util.c`

## src/udev/udev-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `EventMode` (enum, line 11)
  - `UdevRuleEscapeType` (enum, line 21)
  - `ResolveNameTiming` (enum, line 29)
  - `UdevBuiltinCommand` (enum, line 37)
  - `UdevReloadFlags` (enum, line 65)
  - `UDEV_NAME_SIZE` (macro, line 7) `#define UDEV_NAME_SIZE`
  - `UDEV_PATH_SIZE` (macro, line 8) `#define UDEV_PATH_SIZE`
  - `UDEV_LINE_SIZE` (macro, line 9) `#define UDEV_LINE_SIZE`
  - `udev_property_name_is_valid` (macro, line 92) `#define udev_property_name_is_valid(x)`
  - `udev_property_value_is_valid` (macro, line 93) `#define udev_property_value_is_valid(x)`
  - `udev_property_assignment_is_valid` (macro, line 94) `#define udev_property_assignment_is_valid(x)`
- Depends on: `src/basic/env-util.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-config.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udevadm-util.h`

## src/udev/udev-dump.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `event_cache_written_value` (function, line 18) `static void event_cache_written_value(Hashmap **values, const char *attr, const char *value)`
  - `event_cache_written_sysattr` (function, line 28) `void event_cache_written_sysattr(UdevEvent *event, const char *attr, const char *value)`
  - `event_cache_written_sysctl` (function, line 32) `void event_cache_written_sysctl(UdevEvent *event, const char *attr, const char *value)`
  - `dump_event_json` (function, line 36) `static int dump_event_json(UdevEvent *event, sd_json_format_flags_t flags, FILE *f)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 163) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 184) `ORDERED_HASHMAP_FOREACH_KEY(label, name, event->seclabel_list)`
  - `HASHMAP_FOREACH_KEY` (function, line 233) `HASHMAP_FOREACH_KEY(value, key, event->written_sysattrs)`
  - `HASHMAP_FOREACH_KEY` (function, line 247) `HASHMAP_FOREACH_KEY(value, key, event->written_sysctls)`
  - `FOREACH_DEVICE_TAG` (function, line 261) `FOREACH_DEVICE_TAG(dev, tag)`
  - `FOREACH_DEVICE_CURRENT_TAG` (function, line 275) `FOREACH_DEVICE_CURRENT_TAG(dev, tag)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 297) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`
  - `dump_event` (function, line 313) `int dump_event(UdevEvent *event, sd_json_format_flags_t flags, FILE *f)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 452) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/devnum-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`

## src/udev/udev-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `event_cache_written_sysattr` (function, line 6) `void event_cache_written_sysattr(UdevEvent *event, const char *attr, const char *value);`
  - `event_cache_written_sysctl` (function, line 7) `void event_cache_written_sysctl(UdevEvent *event, const char *attr, const char *value);`
  - `dump_event` (function, line 8) `int dump_event(UdevEvent *event, sd_json_format_flags_t flags, FILE *f);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-dump.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-test.c`

## src/udev/udev-error.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_add_errno` (function, line 11) `int device_add_errno(sd_device *dev, int error)`
  - `device_add_exit_status` (function, line 31) `int device_add_exit_status(sd_device *dev, int status)`
  - `device_add_signal` (function, line 43) `int device_add_signal(sd_device *dev, int signo)`
  - `device_broadcast_on_error` (function, line 58) `int device_broadcast_on_error(sd_device *dev, sd_device_monitor *monitor)`
- Depends on: `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/signal-util.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-error.h`

## src/udev/udev-error.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `device_add_errno` (function, line 6) `int device_add_errno(sd_device *dev, int error);`
  - `device_add_exit_status` (function, line 7) `int device_add_exit_status(sd_device *dev, int status);`
  - `device_add_signal` (function, line 8) `int device_add_signal(sd_device *dev, int signo);`
  - `device_broadcast_on_error` (function, line 9) `int device_broadcast_on_error(sd_device *dev, sd_device_monitor *monitor);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-error.c`, `src/udev/udev-manager.c`, `src/udev/udev-worker.c`

## src/udev/udev-event.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `udev_event_new` (function, line 25) `UdevEvent* udev_event_new(sd_device *dev, UdevWorker *worker, EventMode mode)`
  - `udev_event_free` (function, line 52) `static UdevEvent* udev_event_free(UdevEvent *event)`
  - `device_rename` (function, line 72) `static int device_rename(sd_device *device, const char *name)`
  - `rename_netif` (function, line 114) `static int rename_netif(UdevEvent *event)`
  - `assign_altnames` (function, line 232) `static int assign_altnames(UdevEvent *event)`
  - `update_devnode` (function, line 264) `static int update_devnode(UdevEvent *event)`
  - `event_execute_rules_on_remove` (function, line 304) `static int event_execute_rules_on_remove(UdevEvent *event, UdevRules *rules)`
  - `update_clone` (function, line 332) `static int update_clone(UdevEvent *event)`
  - `udev_event_execute_rules` (function, line 363) `int udev_event_execute_rules(UdevEvent *event, UdevRules *rules)`
  - `rtnl_set_link_name` (function, line 178) `* before calling rtnl_set_link_name(). Otherwise, clients (e.g., systemd-networkd) may receive * RTM_NEWLINK netlink message before the database is updated. */ r = device_add_property(event->dev_db_cl`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-internal.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/netif-naming-scheme.h`, `src/shared/udev-util.h`, `src/systemd/sd-netlink.h`, `src/udev/udev-event.h`, `src/udev/udev-node.h`, `src/udev/udev-rules.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-event.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevEvent` (struct, line 11)
  - `n_ref` (type_alias, line 10) `typedef struct UdevEvent { unsigned n_ref;`
  - `EVENT_MODE_DESTRUCTIVE` (function, line 53) `static inline bool EVENT_MODE_DESTRUCTIVE(UdevEvent *event)`
  - `udev_event_new` (function, line 47) `UdevEvent* udev_event_new(sd_device *dev, UdevWorker *worker, EventMode mode);`
  - `udev_event_execute_rules` (function, line 51) `int udev_event_execute_rules(UdevEvent *event, UdevRules *rules);`
- Depends on: `src/udev/udev-def.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-test.c`

## src/udev/udev-format.c
- Layer: data_access
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `subst_map_entry` (struct, line 37)
  - `format_type_to_string` (function, line 64) `static const char* format_type_to_string(FormatSubstitutionType t)`
  - `format_type_to_char` (function, line 71) `static char format_type_to_char(FormatSubstitutionType t)`
  - `get_subst_type` (function, line 78) `static int get_subst_type(const char **str, bool strict, FormatSubstitutionType *ret_type, char r...`
  - `safe_atou_optional_plus` (function, line 137) `static int safe_atou_optional_plus(const char *s, unsigned *ret)`
  - `udev_event_subst_format` (function, line 157) `static ssize_t udev_event_subst_format(
                UdevEvent *event,
                FormatS...`
  - `FOREACH_DEVICE_DEVLINK` (function, line 335) `case FORMAT_SUBST_LINKS:
                FOREACH_DEVICE_DEVLINK(dev, link)`
  - `udev_event_apply_format` (function, line 379) `size_t udev_event_apply_format(
                UdevEvent *event,
                const char *src...`
  - `udev_check_format` (function, line 446) `int udev_check_format(const char *value, size_t *offset, const char **hint)`
  - `udev_resolve_subsys_kernel` (function, line 490) `int udev_resolve_subsys_kernel(const char *string, char *result, size_t maxsize, bool read_value)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/udev-util.h`, `src/udev/udev-event.h`, `src/udev/udev-format.h`, `src/udev/udev-worker.h`

## src/udev/udev-format.h
- Layer: data_access
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_event_apply_format` (function, line 8) `size_t udev_event_apply_format( UdevEvent *event, const char *src, char *dest, size_t size, bool replace_whitespace, bool *ret_truncated);`
  - `udev_check_format` (function, line 15) `int udev_check_format(const char *value, size_t *offset, const char **hint);`
  - `udev_resolve_subsys_kernel` (function, line 17) `int udev_resolve_subsys_kernel(const char *string, char *result, size_t maxsize, bool read_value);`
  - `UDEV_ALLOWED_CHARS_INPUT` (macro, line 6) `#define UDEV_ALLOWED_CHARS_INPUT`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-format.c`, `src/udev/udev-format.c`, `src/udev/udev-rules.c`

## src/udev/udev-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UdevCtrl` (type_alias, line 7) `typedef struct UdevCtrl UdevCtrl;`
  - `UdevEvent` (type_alias, line 9) `typedef struct UdevEvent UdevEvent;`
  - `Manager` (type_alias, line 10) `typedef struct Manager Manager;`
  - `Event` (type_alias, line 11) `typedef struct Event Event;`
  - `UdevRules` (type_alias, line 12) `typedef struct UdevRules UdevRules;`
  - `Worker` (type_alias, line 13) `typedef struct Worker Worker;`
  - `UdevWorker` (type_alias, line 14) `typedef struct UdevWorker UdevWorker;`
  - `UdevRuleFile` (type_alias, line 15) `typedef struct UdevRuleFile UdevRuleFile;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/udev-builtin.h`, `src/udev/udev-config.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-def.h`, `src/udev/udev-dump.h`, `src/udev/udev-error.h`, `src/udev/udev-event.h`, `src/udev/udev-format.h`, `src/udev/udev-manager-ctrl.h`, `src/udev/udev-manager.h`, `src/udev/udev-node.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-varlink.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-manager-ctrl.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `on_ctrl_msg` (function, line 13) `static int on_ctrl_msg(UdevCtrl *uctrl, UdevCtrlMessageType type, const UdevCtrlMessageValue *val...`
  - `manager_init_ctrl` (function, line 76) `int manager_init_ctrl(Manager *manager, int fd)`
  - `manager_start_ctrl` (function, line 104) `int manager_start_ctrl(Manager *manager)`
  - `uevents` (function, line 127) `* after fully processing the pending uevents (including the synthetic ones we may create due to * inotify events). */ r = sd_event_source_set_priority(udev_ctrl_get_event_source(manager->ctrl), EVENT_`
- Depends on: `src/basic/log.h`, `src/basic/syslog-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-manager-ctrl.h`, `src/udev/udev-manager.h`

## src/udev/udev-manager-ctrl.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `manager_init_ctrl` (function, line 6) `int manager_init_ctrl(Manager *manager, int fd);`
  - `manager_start_ctrl` (function, line 7) `int manager_start_ctrl(Manager *manager);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-manager-ctrl.c`, `src/udev/udev-manager.c`

## src/udev/udev-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Event` (struct, line 59)
  - `Worker` (struct, line 97)
  - `EventState` (enum, line 51)
  - `WorkerState` (enum, line 90)
  - `n_ref` (type_alias, line 58) `typedef struct Event { /* All events that have not been processed (state != EVENT_PROCESSED) are referenced by the Manager. * Additionally, an event may be referenced by events blocked by this event. See event_find_blocker(). */ unsigned n_ref;`
  - `event_unset_whole_disk` (function, line 108) `static void event_unset_whole_disk(Event *event)`
  - `event_free` (function, line 136) `static Event* event_free(Event *event)`
  - `event_enter_processed` (function, line 159) `static Event* event_enter_processed(Event *event)`
  - `worker_free` (function, line 172) `static Worker* worker_free(Worker *worker)`
  - `manager_free` (function, line 196) `Manager* manager_free(Manager *manager)`
  - `manager_new` (function, line 233) `Manager* manager_new(void)`
  - `manager_kill_workers` (function, line 252) `void manager_kill_workers(Manager *manager, int signo)`
  - `HASHMAP_FOREACH` (function, line 256) `HASHMAP_FOREACH(worker, manager->workers)`
  - `on_kill_workers_event` (function, line 262) `static int on_kill_workers_event(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_reset_kill_workers_timer` (function, line 271) `int manager_reset_kill_workers_timer(Manager *manager)`
  - `manager_exit` (function, line 300) `void manager_exit(Manager *manager)`
  - `notify_ready` (function, line 329) `void notify_ready(Manager *manager)`
  - `manager_reload` (function, line 342) `void manager_reload(Manager *manager, bool force)`
  - `manager_revert` (function, line 387) `void manager_revert(Manager *manager)`
  - `on_worker_timeout_kill` (function, line 398) `static int on_worker_timeout_kill(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_worker_timeout_warning` (function, line 410) `static int on_worker_timeout_warning(sd_event_source *s, uint64_t usec, void *userdata)`
  - `worker_attach_event` (function, line 418) `static void worker_attach_event(Worker *worker, Event *event)`
  - `worker_detach_event` (function, line 457) `static Event* worker_detach_event(Worker *worker)`
  - `on_worker_exit` (function, line 473) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `worker_new` (function, line 513) `static int worker_new(Worker **ret, Manager *manager, sd_device_monitor *worker_monitor, PidRef *...`
  - `worker_spawn` (function, line 554) `static int worker_spawn(Manager *manager, Event *event)`
  - `event_run` (function, line 611) `static int event_run(Event *event)`
  - `HASHMAP_FOREACH` (function, line 618) `HASHMAP_FOREACH(worker, manager->workers)`
  - `devpath_conflict` (function, line 643) `bool devpath_conflict(const char *a, const char *b)`
  - `event_find_blocker` (function, line 656) `static void event_find_blocker(Event *event)`
  - `LIST_FOREACH_BACKWARDS` (function, line 667) `LIST_FOREACH_BACKWARDS(event, e, (event->blocker ?: event)->event_prev)`
  - `manager_can_process_event` (function, line 690) `static bool manager_can_process_event(Manager *manager)`
  - `event_queue_start` (function, line 720) `static int event_queue_start(Manager *manager)`
  - `LIST_FOREACH` (function, line 740) `LIST_FOREACH(event, event, manager->events)`
  - `on_requeue_locked_events` (function, line 762) `static int on_requeue_locked_events(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_requeue_locked_events` (function, line 767) `static int manager_requeue_locked_events(Manager *manager)`
  - `manager_requeue_locked_events_by_device` (function, line 803) `int manager_requeue_locked_events_by_device(Manager *manager, sd_device *dev)`
  - `locked_event_compare` (function, line 832) `static int locked_event_compare(const Event *x, const Event *y)`
  - `event_enter_locked` (function, line 836) `static int event_enter_locked(Event *event, const char *whole_disk)`
  - `event_queue_insert` (function, line 889) `static int event_queue_insert(Manager *manager, sd_device *dev)`
  - `LIST_FOREACH_BACKWARDS` (function, line 949) `LIST_FOREACH_BACKWARDS(event, e, manager->last_event)`
  - `manager_serialize_events` (function, line 978) `static int manager_serialize_events(Manager *manager)`
  - `LIST_FOREACH` (function, line 994) `LIST_FOREACH(event, event, manager->events)`
  - `manager_deserialize_events` (function, line 1018) `static int manager_deserialize_events(Manager *manager, int *fd)`
  - `on_uevent` (function, line 1080) `static int on_uevent(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `manager_init_device_monitor` (function, line 1100) `static int manager_init_device_monitor(Manager *manager, int fd)`
  - `manager_start_device_monitor` (function, line 1128) `static int manager_start_device_monitor(Manager *manager)`
  - `on_worker_notify` (function, line 1154) `static int on_worker_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_start_worker_notify` (function, line 1232) `static int manager_start_worker_notify(Manager *manager)`
  - `on_sigterm` (function, line 1250) `static int on_sigterm(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_sighup` (function, line 1258) `static int on_sighup(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_create_queue_file` (function, line 1266) `int manager_create_queue_file(Manager *manager)`
  - `manager_unlink_queue_file` (function, line 1282) `static int manager_unlink_queue_file(Manager *manager)`
  - `on_post_exit` (function, line 1305) `static int on_post_exit(Manager *manager)`
  - `on_post` (function, line 1324) `static int on_post(sd_event_source *s, void *userdata)`
  - `manager_setup_signal` (function, line 1355) `static int manager_setup_signal(
                Manager *manager,
                sd_event *even...`
  - `manager_setup_event` (function, line 1386) `static int manager_setup_event(Manager *manager)`
  - `manager_listen_fds` (function, line 1431) `static int manager_listen_fds(Manager *manager, int *ret_varlink_fd)`
  - `manager_main` (function, line 1471) `int manager_main(Manager *manager)`
  - `EVENT_REQUEUE_INTERVAL_USEC` (macro, line 48) `#define EVENT_REQUEUE_INTERVAL_USEC`
  - `EVENT_REQUEUE_TIMEOUT_USEC` (macro, line 49) `#define EVENT_REQUEUE_TIMEOUT_USEC`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/notify-recv.h`, `src/shared/selinux-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-varlink.h`, `src/udev/udev-builtin.h`, `src/udev/udev-config.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-error.h`, `src/udev/udev-manager-ctrl.h`, `src/udev/udev-manager.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-varlink.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 37)
  - `manager_new` (function, line 79) `Manager* manager_new(void);`
  - `manager_free` (function, line 80) `Manager* manager_free(Manager *manager);`
  - `manager_main` (function, line 83) `int manager_main(Manager *manager);`
  - `manager_reload` (function, line 84) `void manager_reload(Manager *manager, bool force);`
  - `manager_revert` (function, line 85) `void manager_revert(Manager *manager);`
  - `manager_exit` (function, line 86) `void manager_exit(Manager *manager);`
  - `notify_ready` (function, line 88) `void notify_ready(Manager *manager);`
  - `manager_kill_workers` (function, line 90) `void manager_kill_workers(Manager *manager, int signo);`
  - `manager_reset_kill_workers_timer` (function, line 91) `int manager_reset_kill_workers_timer(Manager *manager);`
  - `devpath_conflict` (function, line 93) `bool devpath_conflict(const char *a, const char *b);`
  - `manager_requeue_locked_events_by_device` (function, line 95) `int manager_requeue_locked_events_by_device(Manager *manager, sd_device *dev);`
  - `manager_create_queue_file` (function, line 97) `int manager_create_queue_file(Manager *manager);`
  - `EVENT_PRIORITY_SIGTERM` (macro, line 13) `#define EVENT_PRIORITY_SIGTERM`
  - `EVENT_PRIORITY_DEVICE_MONITOR` (macro, line 16) `#define EVENT_PRIORITY_DEVICE_MONITOR`
  - `EVENT_PRIORITY_INOTIFY_WATCH` (macro, line 19) `#define EVENT_PRIORITY_INOTIFY_WATCH`
  - `EVENT_PRIORITY_WORKER_NOTIFY` (macro, line 22) `#define EVENT_PRIORITY_WORKER_NOTIFY`
  - `EVENT_PRIORITY_WORKER_EXIT` (macro, line 25) `#define EVENT_PRIORITY_WORKER_EXIT`
  - `EVENT_PRIORITY_WORKER_TIMER` (macro, line 27) `#define EVENT_PRIORITY_WORKER_TIMER`
  - `EVENT_PRIORITY_SIGHUP` (macro, line 30) `#define EVENT_PRIORITY_SIGHUP`
  - `EVENT_PRIORITY_VARLINK` (macro, line 32) `#define EVENT_PRIORITY_VARLINK`
  - `EVENT_PRIORITY_CONTROL` (macro, line 33) `#define EVENT_PRIORITY_CONTROL`
  - `EVENT_PRIORITY_REQUEUE_EVENT` (macro, line 35) `#define EVENT_PRIORITY_REQUEUE_EVENT`
- Depends on: `src/basic/list.h`, `src/systemd/sd-event.h`, `src/udev/udev-config.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-manager.c`, `src/udev/udev-config.c`, `src/udev/udev-manager-ctrl.c`, `src/udev/udev-manager.c`, `src/udev/udev-varlink.c`, `src/udev/udev-watch.c`, `src/udev/udevd.c`

## src/udev/udev-node.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `node_remove_symlink` (function, line 36) `static int node_remove_symlink(sd_device *dev, const char *slink)`
  - `node_create_symlink` (function, line 47) `static int node_create_symlink(sd_device *dev, const char *devnode, const char *slink)`
  - `stack_directory_read_one` (function, line 81) `static int stack_directory_read_one(int dirfd, const char *id, char **devnode, int *priority)`
  - `stack_directory_find_prioritized_devnode` (function, line 164) `static int stack_directory_find_prioritized_devnode(sd_device *dev, int dirfd, bool add, char **ret)`
  - `FOREACH_DIRENT` (function, line 201) `FOREACH_DIRENT(de, dir, break)`
  - `link_search_and_update` (function, line 216) `static int link_search_and_update(sd_device *dev, const char *slink, int dirfd, bool add)`
  - `stack_directory_update` (function, line 234) `static int stack_directory_update(sd_device *dev, int fd, bool add)`
  - `udev_node_escape_path` (function, line 280) `size_t udev_node_escape_path(const char *src, char *dest, size_t size)`
  - `stack_directory_get_name` (function, line 322) `static int stack_directory_get_name(const char *slink, char **ret)`
  - `stack_directory_open_and_lock` (function, line 347) `static int stack_directory_open_and_lock(
                sd_device *dev,
                const c...`
  - `FOREACH_STRING` (function, line 369) `FOREACH_STRING(s, "/run/udev/links/", "/run/udev/links.lock/")`
  - `node_get_current` (function, line 400) `static int node_get_current(const char *slink, int dirfd, char **ret_id, int *ret_prio)`
  - `link_update` (function, line 432) `static int link_update(sd_device *dev, const char *slink, bool add)`
  - `device_get_devpath_by_devnum` (function, line 551) `static int device_get_devpath_by_devnum(sd_device *dev, char **ret)`
  - `udev_node_update` (function, line 569) `int udev_node_update(sd_device *dev, sd_device *dev_old)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 577) `FOREACH_DEVICE_DEVLINK(dev_old, devlink)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 594) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `udev_node_remove` (function, line 614) `int udev_node_remove(sd_device *dev)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 621) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `udev_node_apply_permissions_impl` (function, line 637) `static int udev_node_apply_permissions_impl(
                sd_device *dev, /* can be NULL, only...`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 693) `ORDERED_HASHMAP_FOREACH_KEY(label, name, seclabel_list)`
  - `udev_node_apply_permissions` (function, line 735) `int udev_node_apply_permissions(
                sd_device *dev,
                bool apply_mac,
...`
  - `static_node_apply_permissions` (function, line 766) `int static_node_apply_permissions(
                const char *name,
                mode_t mode,...`
  - `STRV_FOREACH` (function, line 810) `STRV_FOREACH(t, tags)`
  - `UDEV_NODE_HASH_KEY` (macro, line 34) `#define UDEV_NODE_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/label-util.h`, `src/shared/mkdir-label.h`, `src/shared/selinux-util.h`, `src/shared/smack-util.h`, `src/systemd/sd-id128.h`, `src/udev/udev-node.h`

## src/udev/udev-node.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_node_apply_permissions` (function, line 6) `int udev_node_apply_permissions( sd_device *dev, bool apply_mac, mode_t mode, uid_t uid, gid_t gid, OrderedHashmap *seclabel_list);`
  - `static_node_apply_permissions` (function, line 13) `int static_node_apply_permissions( const char *name, mode_t mode, uid_t uid, gid_t gid, char **tags);`
  - `udev_node_remove` (function, line 20) `int udev_node_remove(sd_device *dev);`
  - `udev_node_update` (function, line 21) `int udev_node_update(sd_device *dev, sd_device *dev_old);`
  - `udev_node_escape_path` (function, line 23) `size_t udev_node_escape_path(const char *src, char *dest, size_t size);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-node.c`, `src/udev/udev-event.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`

## src/udev/udev-rules.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `UdevRuleToken` (struct, line 176)
  - `UdevRuleLine` (struct, line 190)
  - `UdevRuleFile` (struct, line 205)
  - `UdevRules` (struct, line 214)
  - `UdevRuleFile` (type_alias, line 171) `typedef struct UdevRuleFile UdevRuleFile;`
  - `UdevRuleLine` (type_alias, line 173) `typedef struct UdevRuleLine UdevRuleLine;`
  - `UdevRuleToken` (type_alias, line 174) `typedef struct UdevRuleToken UdevRuleToken;`
  - `ASSERT_PTR` (function, line 223) `ASSERT_PTR(ASSERT_PTR(ASSERT_PTR(line)->rule_file)->rules)

static bool token_is_for_parents(Udev...`
  - `_log_event_line` (function, line 408) `_log_event_line(event, UNIQ_T(e, UNIQ), line, __VA_ARGS__)

/* Mainly used when parsing .rules fi...`
  - `udev_rule_line_clear_tokens` (function, line 468) `static void udev_rule_line_clear_tokens(UdevRuleLine *rule_line)`
  - `udev_rule_line_free` (function, line 475) `static UdevRuleLine* udev_rule_line_free(UdevRuleLine *rule_line)`
  - `udev_rule_file_free` (function, line 491) `static UdevRuleFile* udev_rule_file_free(UdevRuleFile *rule_file)`
  - `udev_rules_free` (function, line 507) `UdevRules* udev_rules_free(UdevRules *rules)`
  - `rule_resolve_user` (function, line 520) `static int rule_resolve_user(UdevRuleLine *rule_line, const char *name, uid_t *ret)`
  - `rule_resolve_group` (function, line 561) `static int rule_resolve_group(UdevRuleLine *rule_line, const char *name, gid_t *ret)`
  - `rule_get_substitution_type` (function, line 602) `static UdevRuleSubstituteType rule_get_substitution_type(const char *str)`
  - `type_has_nulstr_value` (function, line 612) `static bool type_has_nulstr_value(UdevRuleTokenType type)`
  - `rule_line_add_token` (function, line 616) `static int rule_line_add_token(
                UdevRuleLine *rule_line,
                UdevRule...`
  - `check_value_format_and_warn` (function, line 739) `static void check_value_format_and_warn(UdevRuleLine *line, const char *key, const char *value, b...`
  - `check_attr_format_and_warn` (function, line 749) `static int check_attr_format_and_warn(UdevRuleLine *line, const char *key, const char *value)`
  - `parse_token` (function, line 760) `static int parse_token(
                UdevRuleLine *rule_line,
                const char *key,...`
  - `parse_operator` (function, line 1216) `static UdevRuleOperatorType parse_operator(const char *op)`
  - `check_token_delimiters` (function, line 1235) `static void check_token_delimiters(UdevRuleLine *rule_line, const char *line)`
  - `udev_rule_parse_value` (function, line 1280) `int udev_rule_parse_value(char *str, char **ret_value, char **ret_endpos, bool *ret_is_case_insen...`
  - `parse_line` (function, line 1354) `static int parse_line(char **line, char **ret_key, char **ret_attr, UdevRuleOperatorType *ret_op,...`
  - `check_tokens_order` (function, line 1409) `static void check_tokens_order(UdevRuleLine *rule_line)`
  - `sort_tokens` (function, line 1423) `static void sort_tokens(UdevRuleLine *rule_line)`
  - `rule_add_line` (function, line 1440) `static int rule_add_line(UdevRuleFile *rule_file, const char *line, unsigned line_nr, bool extra_...`
  - `rule_resolve_goto` (function, line 1500) `static void rule_resolve_goto(UdevRuleFile *rule_file)`
  - `LIST_FOREACH` (function, line 1504) `LIST_FOREACH(rule_lines, line, rule_file->rule_lines)`
  - `LIST_FOREACH` (function, line 1508) `LIST_FOREACH(rule_lines, i, line->rule_lines_next)
                        if (streq_ptr(i->label...`
  - `token_data_is_string` (function, line 1534) `static bool token_data_is_string(UdevRuleTokenType type)`
  - `token_type_and_data_eq` (function, line 1546) `static bool token_type_and_data_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `nulstr_eq` (function, line 1554) `static bool nulstr_eq(const char *a, const char *b)`
  - `token_type_and_value_eq` (function, line 1566) `static bool token_type_and_value_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `conflicting_op` (function, line 1582) `static bool conflicting_op(UdevRuleOperatorType a, UdevRuleOperatorType b)`
  - `tokens_eq` (function, line 1588) `static bool tokens_eq(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `nulstr_tokens_conflict` (function, line 1597) `static bool nulstr_tokens_conflict(const UdevRuleToken *a, const UdevRuleToken *b)`
  - `NULSTR_FOREACH` (function, line 1618) `NULSTR_FOREACH(i, a->value)`
  - `NULSTR_FOREACH` (function, line 1622) `NULSTR_FOREACH(j, b->value)`
  - `udev_check_unused_labels` (function, line 1635) `static void udev_check_unused_labels(UdevRuleLine *line)`
  - `udev_check_conflicts_duplicates` (function, line 1643) `static void udev_check_conflicts_duplicates(UdevRuleLine *line)`
  - `LIST_FOREACH` (function, line 1648) `LIST_FOREACH(tokens, token, line->tokens)
                LIST_FOREACH(tokens, i, token->tokens_n...`
  - `udev_check_rule_line` (function, line 1675) `static void udev_check_rule_line(UdevRuleLine *line)`
  - `udev_rules_parse_file` (function, line 1680) `int udev_rules_parse_file(UdevRules *rules, const ConfFile *c, bool extra_checks, UdevRuleFile **...`
  - `udev_rule_file_get_issues` (function, line 1801) `unsigned udev_rule_file_get_issues(UdevRuleFile *rule_file)`
  - `udev_rules_new` (function, line 1807) `UdevRules* udev_rules_new(ResolveNameTiming resolve_name_timing)`
  - `udev_rules_load` (function, line 1821) `int udev_rules_load(UdevRules **ret_rules, ResolveNameTiming resolve_name_timing, char * const *e...`
  - `FOREACH_ARRAY` (function, line 1850) `FOREACH_ARRAY(i, files, n_files)`
  - `udev_rules_should_reload` (function, line 1862) `bool udev_rules_should_reload(UdevRules *rules)`
  - `apply_format_full` (function, line 1883) `static bool apply_format_full(
                UdevEvent *event,
                UdevRuleToken *t...`
  - `apply_format_value` (function, line 1911) `static bool apply_format_value(
                UdevEvent *event,
                UdevRuleToken *...`
  - `apply_format_attr` (function, line 1921) `static bool apply_format_attr(
                UdevEvent *event,
                UdevRuleToken *t...`
  - `token_match_string` (function, line 1931) `static bool token_match_string(UdevEvent *event, UdevRuleToken *token, const char *str, bool log_...`
  - `NULSTR_FOREACH` (function, line 1961) `case MATCH_TYPE_PLAIN:
                NULSTR_FOREACH(i, value)
                        if (case_...`
  - `NULSTR_FOREACH` (function, line 1974) `case MATCH_TYPE_GLOB:
                NULSTR_FOREACH(i, value)
                        if ((fnmat...`
  - `NULSTR_FOREACH` (function, line 2011) `NULSTR_FOREACH(i, value)`
  - `token_match_attr` (function, line 2031) `static bool token_match_attr(UdevRuleToken *token, sd_device *dev, UdevEvent *event)`
  - `get_property_from_string` (function, line 2086) `static int get_property_from_string(char *line, char **ret_key, char **ret_value)`
  - `attr_subst_subdir` (function, line 2131) `static int attr_subst_subdir(char attr[static UDEV_PATH_SIZE])`
  - `FOREACH_DIRENT_ALL` (function, line 2157) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `udev_replace_ifname_strict` (function, line 2175) `static size_t udev_replace_ifname_strict(char *str)`
  - `udev_replace_ifname` (function, line 2191) `static void udev_replace_ifname(UdevEvent *event, UdevRuleToken *token, char *buf)`
  - `udev_replace_chars_and_log` (function, line 2207) `static void udev_replace_chars_and_log(UdevEvent *event, UdevRuleToken *token, char *buf, const c...`
  - `udev_rule_apply_token_to_event` (function, line 2220) `static int udev_rule_apply_token_to_event(
                UdevRuleToken *token,
                ...`
  - `STRV_FOREACH` (function, line 2502) `STRV_FOREACH(line, lines)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 2611) `FOREACH_DEVICE_PROPERTY(parent, key, val)`
  - `udev_rule_apply_parent_token_to_event` (function, line 3166) `static int udev_rule_apply_parent_token_to_event(UdevRuleToken *head_token, UdevEvent *event)`
  - `LIST_FOREACH` (function, line 3189) `LIST_FOREACH(tokens, token, head_token)`
  - `udev_rule_apply_line_to_event` (function, line 3218) `static int udev_rule_apply_line_to_event(
                UdevRuleLine *line,
                Ude...`
  - `LIST_FOREACH` (function, line 3251) `LIST_FOREACH(tokens, token, line->tokens)`
  - `udev_rules_apply_to_event` (function, line 3277) `int udev_rules_apply_to_event(UdevRules *rules, UdevEvent *event)`
  - `LIST_FOREACH` (function, line 3283) `LIST_FOREACH(rule_files, file, rules->rule_files)
                LIST_FOREACH_WITH_NEXT(rule_lin...`
  - `udev_rule_line_apply_static_dev_perms` (function, line 3293) `static int udev_rule_line_apply_static_dev_perms(UdevRuleLine *rule_line)`
  - `udev_rules_apply_static_dev_perms` (function, line 3325) `int udev_rules_apply_static_dev_perms(UdevRules *rules)`
  - `LIST_FOREACH` (function, line 3330) `LIST_FOREACH(rule_files, file, rules->rule_files)
                LIST_FOREACH(rule_lines, line, ...`
  - `RULES_DIRS` (macro, line 60) `#define RULES_DIRS`
  - `_TK_M_MAX` (macro, line 130) `#define _TK_M_MAX`
  - `_TK_A_MIN` (macro, line 131) `#define _TK_A_MIN`
  - `LINE_GET_RULES` (macro, line 222) `#define LINE_GET_RULES(line)`
  - `log_udev_event_syntax` (macro, line 231) `#define log_udev_event_syntax(event, token, level, message_id, fmt, ...)`
  - `_log_udev_rule_file_full` (macro, line 251) `#define _log_udev_rule_file_full(device, device_u, file, file_u, line_nr, level, level_u, error, fmt, ...)`
  - `log_udev_rule_file_full` (macro, line 266) `#define log_udev_rule_file_full(device, file, line_nr, level, error, fmt, ...)`
  - `_log_udev_rule_line_full` (macro, line 269) `#define _log_udev_rule_line_full(device, line, line_u, ...)`
  - `log_udev_rule_line_full` (macro, line 279) `#define log_udev_rule_line_full(device, line, ...)`
  - `_log_event_full_errno_zerook` (macro, line 283) `#define _log_event_full_errno_zerook(event, event_u, token, token_u, level, error, fmt, ...)`
  - `log_event_full_errno_zerook` (macro, line 295) `#define log_event_full_errno_zerook(event, token, ...)`
  - `_log_event_full_errno` (macro, line 298) `#define _log_event_full_errno(event, token, level, error, error_u, ...)`
  - `log_event_full_errno` (macro, line 307) `#define log_event_full_errno(event, token, level, error, ...)`
  - `log_event_full` (macro, line 310) `#define log_event_full(event, token, level, ...)`
  - `log_event_debug` (macro, line 312) `#define log_event_debug(event, token, ...)`
  - `log_event_info` (macro, line 313) `#define log_event_info(event, token, ...)`
  - `log_event_notice` (macro, line 314) `#define log_event_notice(event, token, ...)`
  - `log_event_warning` (macro, line 315) `#define log_event_warning(event, token, ...)`
  - `log_event_error` (macro, line 316) `#define log_event_error(event, token, ...)`
  - `log_event_debug_errno` (macro, line 318) `#define log_event_debug_errno(event, token, error, ...)`
  - `log_event_info_errno` (macro, line 319) `#define log_event_info_errno(event, token, error, ...)`
  - `log_event_notice_errno` (macro, line 320) `#define log_event_notice_errno(event, token, error, ...)`
  - `log_event_warning_errno` (macro, line 321) `#define log_event_warning_errno(event, token, error, ...)`
  - `log_event_error_errno` (macro, line 322) `#define log_event_error_errno(event, token, error, ...)`
  - `_log_event_trace_errno` (macro, line 324) `#define _log_event_trace_errno(event, event_u, ...)`
  - `log_event_trace_errno` (macro, line 333) `#define log_event_trace_errno(event, ...)`
  - `_log_event_trace` (macro, line 336) `#define _log_event_trace(event, event_u, ...)`
  - `log_event_trace` (macro, line 345) `#define log_event_trace(event, ...)`
  - `_log_event_result` (macro, line 348) `#define _log_event_result(event, token, result, result_u)`
  - `log_event_result` (macro, line 357) `#define log_event_result(event, token, result)`
  - `log_event_done` (macro, line 360) `#define log_event_done(event, token)`
  - `_log_event_final_set` (macro, line 366) `#define _log_event_final_set(event, token, token_u)`
  - `log_event_final_set` (macro, line 376) `#define log_event_final_set(event, token)`
  - `_log_event_truncated` (macro, line 379) `#define _log_event_truncated(event, token, token_u, what, format)`
  - `log_event_truncated` (macro, line 393) `#define log_event_truncated(event, token, what, format)`
  - `_log_event_line` (macro, line 396) `#define _log_event_line(event, event_u, line, ...)`
  - `log_event_line` (macro, line 407) `#define log_event_line(event, line, ...)`
  - `log_file_full_errno_zerook` (macro, line 411) `#define log_file_full_errno_zerook(...)`
  - `log_file_error` (macro, line 414) `#define log_file_error(file, line_nr, ...)`
  - `log_line_full_errno_zerook` (macro, line 417) `#define log_line_full_errno_zerook(...)`
  - `log_line_full_errno` (macro, line 420) `#define log_line_full_errno(line, level, error, ...)`
  - `log_line_full` (macro, line 423) `#define log_line_full(line, level, ...)`
  - `log_line_debug` (macro, line 425) `#define log_line_debug(line, ...)`
  - `log_line_info` (macro, line 426) `#define log_line_info(line, ...)`
  - `log_line_notice` (macro, line 427) `#define log_line_notice(line, ...)`
  - `log_line_warning` (macro, line 428) `#define log_line_warning(line, ...)`
  - `log_line_error` (macro, line 429) `#define log_line_error(line, ...)`
  - `log_line_debug_errno` (macro, line 431) `#define log_line_debug_errno(line, error, ...)`
  - `log_line_info_errno` (macro, line 432) `#define log_line_info_errno(line, error, ...)`
  - `log_line_notice_errno` (macro, line 433) `#define log_line_notice_errno(line, error, ...)`
  - `log_line_warning_errno` (macro, line 434) `#define log_line_warning_errno(line, error, ...)`
  - `log_line_error_errno` (macro, line 435) `#define log_line_error_errno(line, error, ...)`
  - `_log_line_invalid_token` (macro, line 437) `#define _log_line_invalid_token(line, key, type)`
  - `log_line_invalid_op` (macro, line 441) `#define log_line_invalid_op(line, key)`
  - `log_line_invalid_attr` (macro, line 442) `#define log_line_invalid_attr(line, key)`
  - `log_line_invalid_prefix` (macro, line 443) `#define log_line_invalid_prefix(line, key)`
  - `log_line_invalid_attr_format` (macro, line 445) `#define log_line_invalid_attr_format(line, key, attr, offset, hint)`
  - `log_line_invalid_value` (macro, line 449) `#define log_line_invalid_value(line, key, value, offset, hint)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/confidential-virt.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/memstream-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/sysctl-util.h`, `src/basic/syslog-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/conf-parser.h`, `src/shared/netif-naming-scheme.h`, `src/shared/udev-util.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`, `src/udev/udev-format.h`, `src/udev/udev-node.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-rules.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_rule_parse_value` (function, line 7) `int udev_rule_parse_value(char *str, char **ret_value, char **ret_endpos, bool *ret_is_case_insensitive);`
  - `udev_rules_parse_file` (function, line 8) `int udev_rules_parse_file(UdevRules *rules, const ConfFile *c, bool extra_checks, UdevRuleFile **ret);`
  - `udev_rule_file_get_issues` (function, line 9) `unsigned udev_rule_file_get_issues(UdevRuleFile *rule_file);`
  - `udev_rules_new` (function, line 10) `UdevRules* udev_rules_new(ResolveNameTiming resolve_name_timing);`
  - `udev_rules_load` (function, line 11) `int udev_rules_load(UdevRules **ret_rules, ResolveNameTiming resolve_name_timing, char * const *extra);`
  - `udev_rules_free` (function, line 12) `UdevRules* udev_rules_free(UdevRules *rules);`
  - `udev_rules_should_reload` (function, line 16) `bool udev_rules_should_reload(UdevRules *rules);`
  - `udev_rules_apply_to_event` (function, line 17) `int udev_rules_apply_to_event(UdevRules *rules, UdevEvent *event);`
  - `udev_rules_apply_static_dev_perms` (function, line 18) `int udev_rules_apply_static_dev_perms(UdevRules *rules);`
  - `udev_rules_free_and_replace` (macro, line 14) `#define udev_rules_free_and_replace(a, b)`
- Depends on: `src/udev/udev-def.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/fuzz-udev-rule-parse-value.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-rules.c`, `src/udev/udev-config.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`

## src/udev/udev-spawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Spawn` (struct, line 30)
  - `on_spawn_io` (function, line 48) `static int on_spawn_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_spawn_timeout` (function, line 126) `static int on_spawn_timeout(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_spawn_timeout_warning` (function, line 139) `static int on_spawn_timeout_warning(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_spawn_exit` (function, line 149) `static int on_spawn_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `spawn_wait` (function, line 176) `static int spawn_wait(Spawn *spawn)`
  - `udev_event_spawn` (function, line 229) `int udev_event_spawn(
                UdevEvent *event,
                bool accept_failure,
    ...`
  - `udev_event_execute_run` (function, line 361) `void udev_event_execute_run(UdevEvent *event)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 368) `ORDERED_HASHMAP_FOREACH_KEY(val, command, event->run_list)`
- Depends on: `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/exec-util.h`, `src/systemd/sd-event.h`, `src/udev/udev-builtin.h`, `src/udev/udev-event.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-spawn.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_warn_timeout` (function, line 18) `static inline usec_t udev_warn_timeout(usec_t timeout_usec)`
  - `udev_event_spawn` (function, line 9) `int udev_event_spawn( UdevEvent *event, bool accept_failure, const char *cmd, char *result, size_t result_size, bool *ret_truncated);`
  - `udev_event_execute_run` (function, line 16) `void udev_event_execute_run(UdevEvent *event);`
  - `READ_END` (macro, line 6) `#define READ_END`
  - `WRITE_END` (macro, line 7) `#define WRITE_END`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-worker.c`

## src/udev/udev-trace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SDT_USE_VARIADIC` (macro, line 5) `#define SDT_USE_VARIADIC`
  - `DEVICE_TRACE_POINT` (macro, line 22) `#define DEVICE_TRACE_POINT(name, dev, ...)`
  - `DEVICE_TRACE_POINT` (macro, line 35) `#define DEVICE_TRACE_POINT(name, dev, ...)`
- Depends on: `src/basic/errno-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`

## src/udev/udev-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vl_method_reload` (function, line 17) `static int vl_method_reload(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_set_log_level` (function, line 33) `static int vl_method_set_log_level(sd_varlink *link, sd_json_variant *parameters, sd_varlink_meth...`
  - `vl_method_set_trace` (function, line 52) `static int vl_method_set_trace(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_set_children_max` (function, line 72) `static int vl_method_set_children_max(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_set_environment` (function, line 92) `static int vl_method_set_environment(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_revert` (function, line 112) `static int vl_method_revert(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_start_stop_exec_queue` (function, line 127) `static int vl_method_start_stop_exec_queue(sd_varlink *link, sd_json_variant *parameters, sd_varl...`
  - `vl_method_exit` (function, line 155) `static int vl_method_exit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `manager_start_varlink_server` (function, line 172) `int manager_start_varlink_server(Manager *manager, int fd)`
  - `udev_varlink_connect` (function, line 227) `int udev_varlink_connect(sd_varlink **ret, usec_t timeout)`
  - `on_post` (function, line 148) `* on_post() -> event_queue_start(). */ if (manager->stop_exec_queue) (void) manager_reset_kill_workers_timer(manager);`
  - `uevents` (function, line 185) `* after fully processing the pending uevents (including the synthetic ones we may create due to * inotify events). */ r = sd_varlink_server_attach_event(v, manager->event, EVENT_PRIORITY_VARLINK);`
  - `UDEV_VARLINK_ADDRESS` (macro, line 15) `#define UDEV_VARLINK_ADDRESS`
- Depends on: `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/varlink-io.systemd.Udev.h`, `src/shared/varlink-io.systemd.service.h`, `src/udev/udev-manager.h`, `src/udev/udev-varlink.h`

## src/udev/udev-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_start_varlink_server` (function, line 6) `int manager_start_varlink_server(Manager *manager, int fd);`
  - `udev_varlink_connect` (function, line 7) `int udev_varlink_connect(sd_varlink **ret, usec_t timeout);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-manager.c`, `src/udev/udev-varlink.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-util.c`

## src/udev/udev-watch.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_new_from_watch_handle_at` (function, line 41) `static int device_new_from_watch_handle_at(sd_device **ret, int dirfd, int wd)`
  - `udev_watch_dump` (function, line 64) `void udev_watch_dump(void)`
  - `FOREACH_DIRENT` (function, line 73) `FOREACH_DIRENT(de, dir, break)`
  - `SET_FOREACH` (function, line 125) `SET_FOREACH(w, pending_wds)`
  - `on_synthesized_events_clear` (function, line 146) `static int on_synthesized_events_clear(sd_event_source *s, uint64_t usec, void *userdata)`
  - `synthesize_change_one` (function, line 159) `static int synthesize_change_one(Manager *manager, sd_device *dev)`
  - `synthesize_change_child_handler` (function, line 213) `static int synthesize_change_child_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `synthesize_change` (function, line 221) `static int synthesize_change(Manager *manager, sd_device *dev)`
  - `manager_process_inotify` (function, line 267) `static int manager_process_inotify(Manager *manager, const struct inotify_event *e)`
  - `on_inotify` (function, line 299) `static int on_inotify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `udev_watch_restore` (function, line 319) `static int udev_watch_restore(Manager *manager)`
  - `FOREACH_DIRENT` (function, line 339) `FOREACH_DIRENT(de, dir, break)`
  - `manager_init_inotify` (function, line 364) `int manager_init_inotify(Manager *manager, int fd)`
  - `manager_start_inotify` (function, line 400) `int manager_start_inotify(Manager *manager)`
  - `udev_watch_clear_by_wd` (function, line 427) `static int udev_watch_clear_by_wd(sd_device *dev, int dirfd, int wd)`
  - `udev_watch_clear` (function, line 472) `static int udev_watch_clear(sd_device *dev, int dirfd, int *ret_wd)`
  - `manager_add_watch` (function, line 541) `int manager_add_watch(Manager *manager, sd_device *dev)`
  - `manager_remove_watch` (function, line 603) `int manager_remove_watch(Manager *manager, sd_device *dev)`
  - `on_sigusr1` (function, line 628) `static int on_sigusr1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `notify_and_wait_signal` (function, line 644) `static int notify_and_wait_signal(UdevWorker *worker, sd_device *dev, const char *msg)`
  - `udev_watch_begin` (function, line 670) `int udev_watch_begin(UdevWorker *worker, sd_device *dev)`
  - `udev_watch_end` (function, line 680) `int udev_watch_end(UdevWorker *worker, sd_device *dev)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/inotify-util.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/blockdev-util.h`, `src/shared/daemon-util.h`, `src/shared/reread-partition-table.h`, `src/shared/rm-rf.h`, `src/shared/udev-util.h`, `src/udev/udev-manager.h`, `src/udev/udev-trace.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-watch.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_watch_dump` (function, line 6) `void udev_watch_dump(void);`
  - `manager_init_inotify` (function, line 8) `int manager_init_inotify(Manager *manager, int fd);`
  - `manager_start_inotify` (function, line 9) `int manager_start_inotify(Manager *manager);`
  - `manager_add_watch` (function, line 11) `int manager_add_watch(Manager *manager, sd_device *dev);`
  - `manager_remove_watch` (function, line 12) `int manager_remove_watch(Manager *manager, sd_device *dev);`
  - `udev_watch_begin` (function, line 14) `int udev_watch_begin(UdevWorker *worker, sd_device *dev);`
  - `udev_watch_end` (function, line 15) `int udev_watch_end(UdevWorker *worker, sd_device *dev);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-manager.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`

## src/udev/udev-worker.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `udev_worker_done` (function, line 29) `void udev_worker_done(UdevWorker *worker)`
  - `udev_get_whole_disk` (function, line 39) `int udev_get_whole_disk(sd_device *dev, sd_device **ret_device, const char **ret_devname)`
  - `worker_lock_whole_disk` (function, line 86) `static int worker_lock_whole_disk(UdevWorker *worker, sd_device *dev, int *ret_fd)`
  - `worker_mark_block_device_read_only` (function, line 148) `static int worker_mark_block_device_read_only(sd_device *dev)`
  - `worker_process_device` (function, line 194) `static int worker_process_device(UdevWorker *worker, sd_device *dev)`
  - `worker_device_monitor_handler` (function, line 277) `static int worker_device_monitor_handler(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `udev_worker_main` (function, line 312) `int udev_worker_main(UdevWorker *worker, sd_device *dev)`
- Depends on: `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/process-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`, `src/udev/udev-error.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-worker.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevWorker` (struct, line 10)
  - `udev_worker_done` (function, line 23) `void udev_worker_done(UdevWorker *worker);`
  - `udev_worker_main` (function, line 24) `int udev_worker_main(UdevWorker *worker, sd_device *dev);`
  - `udev_get_whole_disk` (function, line 26) `int udev_get_whole_disk(sd_device *dev, sd_device **ret_device, const char **ret_devname);`
  - `DEFAULT_WORKER_TIMEOUT_USEC` (macro, line 7) `#define DEFAULT_WORKER_TIMEOUT_USEC`
  - `MIN_WORKER_TIMEOUT_USEC` (macro, line 8) `#define MIN_WORKER_TIMEOUT_USEC`
- Depends on: `src/udev/udev-config.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-config.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`

## src/udev/udevadm-cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 21) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `verb_cat_main` (function, line 95) `int verb_cat_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `arg_has_control_commands` (function, line 36) `static bool arg_has_control_commands(void)`
  - `help` (function, line 49) `static int help(void)`
  - `parse_argv` (function, line 71) `static int parse_argv(int argc, char *argv[])`
  - `send_control_commands_via_ctrl` (function, line 199) `static int send_control_commands_via_ctrl(void)`
  - `STRV_FOREACH` (function, line 238) `STRV_FOREACH(env, arg_env)`
  - `send_control_commands` (function, line 263) `static int send_control_commands(void)`
  - `verb_control_main` (function, line 334) `int verb_control_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/creds-util.h`, `src/shared/parse-argument.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-varlink.h`, `src/udev/udevadm.h`

## src/udev/udevadm-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 16) `static int help(void)`
  - `parse_argv` (function, line 33) `static int parse_argv(int argc, char *argv[])`
  - `verb_hwdb_main` (function, line 81) `int verb_hwdb_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/hwdb-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-info.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `SysAttr` (struct, line 118)
  - `ActionType` (enum, line 36)
  - `QueryType` (enum, line 45)
  - `skip_attribute` (function, line 104) `static bool skip_attribute(const char *name)`
  - `sysattr_compare` (function, line 123) `static int sysattr_compare(const SysAttr *a, const SysAttr *b)`
  - `print_all_attributes` (function, line 130) `static int print_all_attributes(sd_device *device, bool is_parent)`
  - `FOREACH_DEVICE_SYSATTR` (function, line 157) `FOREACH_DEVICE_SYSATTR(device, name)`
  - `print_device_chain` (function, line 199) `static int print_device_chain(sd_device *device)`
  - `print_all_attributes_in_json` (function, line 226) `static int print_all_attributes_in_json(sd_device *device, bool is_parent)`
  - `FOREACH_DEVICE_SYSATTR` (function, line 259) `FOREACH_DEVICE_SYSATTR(device, name)`
  - `FOREACH_ARRAY` (function, line 295) `FOREACH_ARRAY(i, sysattrs, n_items)`
  - `print_device_chain_in_json` (function, line 308) `static int print_device_chain_in_json(sd_device *device)`
  - `print_record` (function, line 329) `static int print_record(sd_device *device, const char *prefix)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 396) `FOREACH_DEVICE_DEVLINK(device, link)`
  - `record_to_json` (function, line 416) `static int record_to_json(sd_device *device, sd_json_variant **ret)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 452) `FOREACH_DEVICE_PROPERTY(device, key, val)`
  - `stat_device` (function, line 462) `static int stat_device(void)`
  - `add_match_parent` (function, line 481) `static int add_match_parent(sd_device_enumerator *e, const char *s, const char *prefix)`
  - `setup_matches` (function, line 499) `static int setup_matches(sd_device_enumerator *e)`
  - `STRV_FOREACH` (function, line 504) `STRV_FOREACH(n, arg_name_match)`
  - `STRV_FOREACH` (function, line 510) `STRV_FOREACH(p, arg_parent_match)`
  - `STRV_FOREACH` (function, line 516) `STRV_FOREACH(s, arg_subsystem_match)`
  - `STRV_FOREACH` (function, line 522) `STRV_FOREACH(s, arg_subsystem_nomatch)`
  - `STRV_FOREACH` (function, line 528) `STRV_FOREACH(a, arg_attr_match)`
  - `STRV_FOREACH` (function, line 540) `STRV_FOREACH(a, arg_attr_nomatch)`
  - `STRV_FOREACH` (function, line 552) `STRV_FOREACH(p, arg_property_match)`
  - `STRV_FOREACH` (function, line 564) `STRV_FOREACH(t, arg_tag_match)`
  - `STRV_FOREACH` (function, line 570) `STRV_FOREACH(s, arg_sysname_match)`
  - `export_devices` (function, line 585) `static int export_devices(void)`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 606) `FOREACH_DEVICE_AND_SUBSYSTEM(e, d)
                if (sd_json_format_enabled(arg_json_format_fla...`
  - `cleanup_dir` (function, line 621) `static void cleanup_dir(DIR *dir, mode_t mask, int depth)`
  - `FOREACH_DIRENT_ALL` (function, line 627) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_dir_after_db_cleanup` (function, line 657) `static void cleanup_dir_after_db_cleanup(DIR *dir, DIR *datadir)`
  - `FOREACH_DIRENT_ALL` (function, line 661) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_dirs_after_db_cleanup` (function, line 674) `static void cleanup_dirs_after_db_cleanup(DIR *dir, DIR *datadir)`
  - `FOREACH_DIRENT_ALL` (function, line 678) `FOREACH_DIRENT_ALL(dent, dir, break)`
  - `cleanup_db` (function, line 700) `static int cleanup_db(void)`
  - `query_device` (function, line 725) `static int query_device(QueryType query, sd_device* device)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 747) `FOREACH_DEVICE_DEVLINK(device, devlink)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 769) `case QUERY_PROPERTY:
                FOREACH_DEVICE_PROPERTY(device, key, value)`
  - `help` (function, line 802) `static int help(void)`
  - `output_tree_device` (function, line 857) `static int output_tree_device(
                sd_device *device,
                const char *str...`
  - `draw_tree` (function, line 887) `static int draw_tree(
                sd_device *parent,
                sd_device *const array[]...`
  - `print_tree` (function, line 953) `static int print_tree(sd_device* below)`
  - `parse_argv` (function, line 1008) `static int parse_argv(int argc, char *argv[])`
  - `verb_info_main` (function, line 1278) `int verb_info_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1302) `STRV_FOREACH(p, arg_devices)`
  - `TREE_DEPTH_MAX` (macro, line 92) `#define TREE_DEPTH_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/sort-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/udev-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-lock.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 35) `static int help(void)`
  - `parse_argv` (function, line 62) `static int parse_argv(int argc, char *argv[])`
  - `find_devno` (function, line 145) `static int find_devno(
                dev_t **devnos,
                size_t *n_devnos,
        ...`
  - `lock_device` (function, line 178) `static int lock_device(
                const char *path,
                dev_t devno,
          ...`
  - `verb_lock_main` (function, line 231) `int verb_lock_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 242) `STRV_FOREACH(i, arg_devices)`
  - `STRV_FOREACH` (function, line 248) `STRV_FOREACH(i, arg_backing)`
- Depends on: `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/lock-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/sort-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/fdset.h`, `src/shared/pretty-print.h`, `src/udev/udevadm.h`

## src/udev/udevadm-monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_monitor_handler` (function, line 30) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `setup_monitor` (function, line 63) `static int setup_monitor(MonitorNetlinkGroup sender, sd_event *event, sd_device_monitor **ret)`
  - `HASHMAP_FOREACH_KEY` (function, line 76) `HASHMAP_FOREACH_KEY(devtype, subsystem, arg_subsystem_filter)`
  - `SET_FOREACH` (function, line 83) `SET_FOREACH(tag, arg_tag_filter)`
  - `help` (function, line 99) `static int help(void)`
  - `parse_argv` (function, line 114) `static int parse_argv(int argc, char *argv[])`
  - `verb_monitor_main` (function, line 190) `int verb_monitor_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/udev/udevadm.h`

## src/udev/udevadm-settle.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 30) `static int help(void)`
  - `parse_argv` (function, line 42) `static int parse_argv(int argc, char *argv[])`
  - `emit_deprecation_warning` (function, line 89) `static int emit_deprecation_warning(void)`
  - `check` (function, line 159) `static bool check(void)`
  - `on_inotify` (function, line 178) `static int on_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `verb_settle_main` (function, line 187) `int verb_settle_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/bus-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-login.h`, `src/systemd/sd-messages.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-test-builtin.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 17) `static int help(void)`
  - `parse_argv` (function, line 31) `static int parse_argv(int argc, char *argv[])`
  - `verb_builtin_main` (function, line 66) `int verb_builtin_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-test.c
- Layer: testing
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 35) `static int help(void)`
  - `parse_argv` (function, line 51) `static int parse_argv(int argc, char *argv[])`
  - `maybe_insert_empty_line` (function, line 118) `static void maybe_insert_empty_line(void)`
  - `verb_test_main` (function, line 132) `int verb_test_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/signal.h`, `src/libsystemd/sd-device/device-private.h`, `src/shared/parse-argument.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-trigger.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `exec_list` (function, line 74) `static int exec_list(
                sd_device_enumerator *e,
                sd_device_action_t...`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 85) `FOREACH_DEVICE_AND_SUBSYSTEM(e, d)`
  - `device_monitor_handler` (function, line 162) `static int device_monitor_handler(sd_device_monitor *m, sd_device *dev, void *userdata)`
  - `add_device_match` (function, line 200) `static int add_device_match(sd_device_enumerator *e, const char *s, const char *prefix)`
  - `setup_matches` (function, line 218) `static int setup_matches(sd_device_enumerator *e)`
  - `STRV_FOREACH` (function, line 223) `STRV_FOREACH(d, arg_devices)`
  - `STRV_FOREACH` (function, line 229) `STRV_FOREACH(n, arg_name_match)`
  - `STRV_FOREACH` (function, line 235) `STRV_FOREACH(p, arg_parent_match)`
  - `STRV_FOREACH` (function, line 241) `STRV_FOREACH(s, arg_subsystem_match)`
  - `STRV_FOREACH` (function, line 247) `STRV_FOREACH(s, arg_subsystem_nomatch)`
  - `STRV_FOREACH` (function, line 253) `STRV_FOREACH(a, arg_attr_match)`
  - `STRV_FOREACH` (function, line 265) `STRV_FOREACH(a, arg_attr_nomatch)`
  - `STRV_FOREACH` (function, line 277) `STRV_FOREACH(p, arg_property_match)`
  - `STRV_FOREACH` (function, line 289) `STRV_FOREACH(t, arg_tag_match)`
  - `STRV_FOREACH` (function, line 295) `STRV_FOREACH(s, arg_sysname_match)`
  - `STRV_FOREACH` (function, line 301) `STRV_FOREACH(p, arg_prioritized_subsystems)`
  - `help` (function, line 322) `static int help(void)`
  - `parse_argv` (function, line 358) `static int parse_argv(int argc, char *argv[])`
  - `verb_trigger_main` (function, line 537) `int verb_trigger_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `find_device_from_unit` (function, line 28) `static int find_device_from_unit(const char *unit_name, sd_device **ret)`
  - `find_device` (function, line 72) `int find_device(const char *id, const char *prefix, sd_device **ret)`
  - `find_device_with_action` (function, line 101) `int find_device_with_action(const char *id, sd_device_action_t action, sd_device **ret)`
  - `parse_device_action` (function, line 126) `int parse_device_action(const char *str, sd_device_action_t *ret)`
  - `parse_resolve_name_timing` (function, line 141) `int parse_resolve_name_timing(const char *str, ResolveNameTiming *ret)`
  - `parse_key_value_argument` (function, line 156) `int parse_key_value_argument(const char *str, bool require_value, char **key, char **value)`
  - `udev_ping_via_ctrl` (function, line 179) `static int udev_ping_via_ctrl(usec_t timeout_usec, bool ignore_connection_failure)`
  - `udev_ping` (function, line 203) `int udev_ping(usec_t timeout_usec, bool ignore_connection_failure)`
  - `search_rules_file_in_conf_dirs` (function, line 222) `static int search_rules_file_in_conf_dirs(const char *s, const char *root, ConfFile ***files, siz...`
  - `STRV_FOREACH` (function, line 244) `STRV_FOREACH(p, CONF_PATHS_STRV("udev/rules.d"))`
  - `search_rules_file` (function, line 271) `static int search_rules_file(const char *s, const char *root, ConfFile ***files, size_t *n_files)`
  - `search_rules_files` (function, line 319) `int search_rules_files(char * const *a, const char *root, ConfFile ***ret_files, size_t *ret_n_fi...`
  - `STRV_FOREACH` (function, line 339) `STRV_FOREACH(s, a)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-rules.h`, `src/udev/udev-varlink.h`, `src/udev/udevadm-util.h`

## src/udev/udevadm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `find_device` (function, line 9) `int find_device(const char *id, const char *prefix, sd_device **ret);`
  - `find_device_with_action` (function, line 10) `int find_device_with_action(const char *id, sd_device_action_t action, sd_device **ret);`
  - `parse_device_action` (function, line 11) `int parse_device_action(const char *str, sd_device_action_t *ret);`
  - `parse_resolve_name_timing` (function, line 12) `int parse_resolve_name_timing(const char *str, ResolveNameTiming *ret);`
  - `parse_key_value_argument` (function, line 13) `int parse_key_value_argument(const char *str, bool require_value, char **key, char **value);`
  - `udev_ping` (function, line 14) `int udev_ping(usec_t timeout, bool ignore_connection_failure);`
  - `search_rules_files` (function, line 15) `int search_rules_files(char * const *a, const char *root, ConfFile ***ret_files, size_t *ret_n_files);`
- Depends on: `src/shared/shared-forward.h`, `src/systemd/sd-device.h`, `src/udev/udev-def.h`
- Imported by: `src/udev/udevadm-cat.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`

## src/udev/udevadm-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 25) `static int help(void)`
  - `parse_argv` (function, line 50) `static int parse_argv(int argc, char *argv[])`
  - `verify_rules_file` (function, line 104) `static int verify_rules_file(UdevRules *rules, const ConfFile *c)`
  - `verify_rules` (function, line 128) `static int verify_rules(UdevRules *rules, ConfFile * const *files, size_t n_files)`
  - `FOREACH_ARRAY` (function, line 135) `FOREACH_ARRAY(i, files, n_files)`
  - `verb_verify_main` (function, line 159) `int verb_verify_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/udev/udev-rules.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `WaitUntil` (enum, line 24)
  - `check_device` (function, line 47) `static int check_device(const char *path)`
  - `check` (function, line 74) `static bool check(void)`
  - `STRV_FOREACH` (function, line 85) `STRV_FOREACH(p, arg_devices)`
  - `check_and_exit` (function, line 100) `static int check_and_exit(sd_event *event)`
  - `device_monitor_handler` (function, line 116) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `STRV_FOREACH` (function, line 140) `STRV_FOREACH(p, arg_devices)`
  - `setup_monitor` (function, line 175) `static int setup_monitor(sd_event *event, MonitorNetlinkGroup group, const char *description, sd_...`
  - `on_inotify` (function, line 202) `static int on_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `setup_inotify` (function, line 206) `static int setup_inotify(sd_event *event)`
  - `setup_timer` (function, line 226) `static int setup_timer(sd_event *event)`
  - `on_periodic_timer` (function, line 249) `static int on_periodic_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `reset_timer` (function, line 276) `static int reset_timer(sd_event *e, sd_event_source **s)`
  - `setup_periodic_timer` (function, line 281) `static int setup_periodic_timer(sd_event *event)`
  - `help` (function, line 299) `static int help(void)`
  - `parse_argv` (function, line 313) `static int parse_argv(int argc, char *argv[])`
  - `verb_wait_main` (function, line 379) `int verb_wait_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 388) `STRV_FOREACH(p, arg_devices)`
- Depends on: `src/basic/fs-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-event.h`, `src/udev/udevadm.h`

## src/udev/udevadm.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 16) `static int help(void)`
  - `parse_argv` (function, line 50) `static int parse_argv(int argc, char *argv[])`
  - `print_version` (function, line 88) `int print_version(void)`
  - `verb_version_main` (function, line 94) `static int verb_version_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_help_main` (function, line 98) `static int verb_help_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `udevadm_main` (function, line 102) `static int udevadm_main(int argc, char *argv[])`
  - `run` (function, line 124) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/shared/verbs.h`, `src/udev/udevadm.h`, `src/udev/udevd.h`

## src/udev/udevadm.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `verb_cat_main` (function, line 6) `int verb_cat_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_info_main` (function, line 7) `int verb_info_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_trigger_main` (function, line 8) `int verb_trigger_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_settle_main` (function, line 9) `int verb_settle_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_control_main` (function, line 10) `int verb_control_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_monitor_main` (function, line 11) `int verb_monitor_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_hwdb_main` (function, line 12) `int verb_hwdb_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_test_main` (function, line 13) `int verb_test_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_builtin_main` (function, line 14) `int verb_builtin_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_verify_main` (function, line 15) `int verb_verify_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_wait_main` (function, line 16) `int verb_wait_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_lock_main` (function, line 17) `int verb_lock_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `print_version` (function, line 19) `int print_version(void);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/udevadm-cat.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-hwdb.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-verify.c`, `src/udev/udevadm-wait.c`, `src/udev/udevadm.c`

## src/udev/udevd.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `run_udevd` (function, line 28) `int run_udevd(int argc, char *argv[])`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/terminal-util.h`, `src/shared/acl-util.h`, `src/shared/blkid-util.h`, `src/shared/label-util.h`, `src/shared/libmount-util.h`, `src/shared/module-util.h`, `src/shared/tpm2-util.h`, `src/udev/udev-config.h`, `src/udev/udev-manager.h`, `src/udev/udevd.h`

## src/udev/udevd.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `run_udevd` (function, line 4) `int run_udevd(int argc, char *argv[]);`
- Imported by: `src/udev/udevadm.c`, `src/udev/udevd.c`
