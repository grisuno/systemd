# Subsystem: udev

## src/udev/fuzz-udev-rule-parse-value.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 15) `fuzz_setup_logging();`
  - `assert_se` (function, line 17) `assert_se(str = malloc(size + 1));`
  - `memcpy` (function, line 19) `memcpy(str, data, size);`
- Depends on: `src/basic/alloc-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/string.h`, `src/udev/udev-rules.h`

## src/udev/fuzz-udev-rules.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 20) `fuzz_setup_logging();`
  - `assert_se` (function, line 22) `assert_se(fmkostemp_safe(filename, "r+", &f) == 0);`
  - `fflush` (function, line 26) `fflush(f);`
  - `ASSERT_OK` (function, line 31) `ASSERT_OK(conf_file_new(filename, /* root= */ NULL, CONF_FILES_REGULAR, &c));`
  - `log_info_errno` (function, line 34) `log_info_errno(r, "Parsing %s: %m", filename);`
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
  - `TEST` (function, line 5) `TEST(udev_builtin_cmd_to_ptr)`
  - `assert_se` (function, line 9) `assert_se(UDEV_BUILTIN_CMD_TO_PTR(UDEV_BUILTIN_BLKID));`
  - `DEFINE_TEST_MAIN` (function, line 19) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/shared/tests.h`, `src/udev/udev-builtin.h`

## src/udev/test-udev-format.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_resolve_subsys_kernel_one` (function, line 8) `static void test_udev_resolve_subsys_kernel_one(const char *str, bool read_value, int retval, con...`
  - `TEST` (function, line 19) `TEST(udev_resolve_subsys_kernel)`
  - `intro` (function, line 38) `static int intro(void)`
  - `log_info` (function, line 14) `log_info("\"%s\" → expect: \"%s\", %d, actual: \"%s\", %d", str, strnull(expected), retval, result, r);`
  - `assert_se` (function, line 15) `assert_se(r == retval);`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 45) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/string-util.h`, `src/shared/tests.h`, `src/udev/udev-format.h`

## src/udev/test-udev-manager.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(devpath_conflict)`
  - `assert_se` (function, line 7) `assert_se(!devpath_conflict(NULL, NULL));`
  - `DEFINE_TEST_MAIN` (function, line 18) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/shared/tests.h`, `src/udev/udev-manager.h`

## src/udev/test-udev-node.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_node_escape_path_one` (function, line 6) `static void test_udev_node_escape_path_one(const char *path, const char *expected)`
  - `TEST` (function, line 16) `TEST(udev_node_escape_path)`
  - `log_debug` (function, line 12) `log_debug("udev_node_escape_path(%s) -> %s (expected: %s)", path, buf, expected);`
  - `assert_se` (function, line 13) `assert_se(r == strlen(expected));`
  - `memset` (function, line 27) `memset(a, 'a', sizeof(a) - 1);`
  - `memcpy` (function, line 29) `memcpy(a, "/disk/by-id/", strlen("/disk/by-id/"));`
  - `char_array_0` (function, line 30) `char_array_0(a);`
  - `strcpy` (function, line 34) `strcpy(b + sizeof(b) - 12, "N3YhcCqFeID");`
  - `DEFINE_TEST_MAIN` (function, line 50) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/log.h`, `src/shared/tests.h`, `src/udev/udev-node.h`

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
  - `assert` (function, line 33) `assert(ret);`
  - `test_setup_logging` (function, line 93) `test_setup_logging(LOG_INFO);`
  - `mac_selinux_retest` (function, line 109) `mac_selinux_retest();`
  - `log_debug` (function, line 118) `log_debug("version %s", GIT_VERSION);`
  - `usleep_safe` (function, line 134) `usleep_safe(us);`
  - `assert_se` (function, line 136) `assert_se(udev_rules_load(&rules, RESOLVE_NAME_EARLY, /* extra= */ NULL) == 0);`
  - `udev_event_execute_rules` (function, line 173) `udev_event_execute_rules(event, rules);`
  - `udev_event_execute_run` (function, line 175) `udev_event_execute_run(event);`
  - `DEFINE_MAIN_FUNCTION` (function, line 179) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/selinux-util.h`, `src/shared/tests.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`

## src/udev/test-udev-rules.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_udev_rule_parse_value_one` (function, line 6) `static void test_udev_rule_parse_value_one(const char *in, const char *expected_value, bool expec...`
  - `TEST` (function, line 32) `TEST(udev_rule_parse_value)`
  - `log_info` (function, line 12) `log_info("/* %s (%s, %s, %d) */", __func__, in, strnull(expected_value), expected_retval);`
  - `assert_se` (function, line 14) `assert_se(str = strdup(in));`
  - `DEFINE_TEST_MAIN` (function, line 94) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/string-util.h`, `src/shared/tests.h`, `src/udev/udev-rules.h`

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
  - `ASSERT_OK_ERRNO` (function, line 21) `ASSERT_OK_ERRNO(setenv("SYSTEMD_PIDFD", yes_no(with_pidfd), 1));`
  - `ASSERT_OK` (function, line 23) `ASSERT_OK(sd_device_new_from_syspath(&dev, "/sys/class/net/lo"));`
  - `ASSERT_NOT_NULL` (function, line 25) `ASSERT_NOT_NULL((event = udev_event_new(dev, NULL, EVENT_TEST_SPAWN)));`
  - `ASSERT_OK_ZERO` (function, line 26) `ASSERT_OK_ZERO(udev_event_spawn(event, false, cmd, result_buf, buf_size, NULL));`
  - `log_debug` (function, line 35) `log_debug("/* %s(%s) */", __func__, yes_no(with_pidfd));`
  - `strv_print` (function, line 45) `strv_print(lines);`
  - `ASSERT_TRUE` (function, line 48) `ASSERT_TRUE(strv_contains(lines, "INTERFACE=lo"));`
  - `fprintf` (function, line 73) `fprintf(stdout, "aaa\nbbb");`
  - `memset` (function, line 81) `memset(buf, 'a', sizeof(buf) - 1);`
  - `char_array_0` (function, line 83) `char_array_0(buf);`
  - `fputs` (function, line 84) `fputs(buf, stderr);`
  - `assert_not_reached` (function, line 98) `else assert_not_reached();`
  - `test_setup_logging` (function, line 103) `test_setup_logging(LOG_DEBUG);`
  - `assert_se` (function, line 110) `assert_se(path_make_absolute_cwd(argv[0], &self) >= 0);`
  - `path_simplify` (function, line 112) `path_simplify(self);`
  - `BUF_SIZE` (macro, line 15) `#define BUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/shared/tests.h`, `src/systemd/sd-device.h`, `src/udev/udev-event.h`, `src/udev/udev-spawn.h`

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
  - `assert` (function, line 36) `assert(event);`
  - `udev_builtin_add_property` (function, line 43) `udev_builtin_add_property(event, "ID_FS_TYPE", value);`
  - `sym_blkid_safe_string` (function, line 52) `sym_blkid_safe_string(value, s, sizeof(s));`
  - `sym_blkid_encode_string` (function, line 54) `sym_blkid_encode_string(value, s, sizeof(s));`
  - `strscpyl` (function, line 70) `strscpyl(s, sizeof(s), "ID_FS_", name + 2, NULL);`
  - `log_device_debug` (function, line 152) `log_device_debug(dev, "Invoked on device '%s' which is not a whole-disk block device, ignoring.", devnode);`
  - `log_device_debug_errno` (function, line 197) `log_device_debug_errno(dev, r, "Unable to determine current root block device, skipping gpt-auto probing: %m");`
  - `sym_blkid_probe_enable_partitions` (function, line 327) `sym_blkid_probe_enable_partitions(pr, 1);`
  - `sym_blkid_probe_enable_superblocks` (function, line 337) `sym_blkid_probe_enable_superblocks(pr, 0);`
  - `sym_blkid_probe_set_partitions_flags` (function, line 346) `sym_blkid_probe_set_partitions_flags(pr, BLKID_PARTS_ENTRY_DETAILS);`
  - `sym_blkid_do_safeprobe` (function, line 349) `return sym_blkid_do_safeprobe(pr);`
  - `VALGRIND_MAKE_MEM_DEFINED` (function, line 392) `VALGRIND_MAKE_MEM_DEFINED(&info, sizeof(info));`
  - `sym_blkid_probe_set_superblocks_flags` (function, line 478) `sym_blkid_probe_set_superblocks_flags(pr, BLKID_SUBLKS_LABEL | BLKID_SUBLKS_UUID | BLKID_SUBLKS_TYPE | BLKID_SUBLKS_SECTYPE | #ifdef BLKID_SUBLKS_FSINFO /* since util-linux 2.39 */ BLKID_SUBLKS_FSINFO`
  - `udev_builtin_add_propertyf` (function, line 546) `udev_builtin_add_propertyf(event, "ID_LOOP_BACKING_DEVICE", DEVNUM_FORMAT_STR, DEVNUM_FORMAT_VAL(backing_devno));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blkid-util.h`, `src/shared/blockdev-util.h`, `src/shared/efi-loader.h`, `src/shared/gpt.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-btrfs.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_btrfs` (function, line 12) `static int builtin_btrfs(UdevEvent *event, int argc, char *argv[])`
  - `log_device_debug` (function, line 32) `log_device_debug(dev, "Running in test mode, skipping execution of 'btrfs' builtin command.");`
  - `udev_builtin_add_property` (function, line 42) `udev_builtin_add_property(event, "ID_BTRFS_READY", "0");`
  - `log_device_debug_errno` (function, line 45) `return log_device_debug_errno(dev, errno, "Failed to open %s: %m", "/dev/btrfs-control");`
  - `strncpy` (function, line 50) `strncpy(args.name, node, sizeof(args.name)-1);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/btrfs.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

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
  - `assert` (function, line 25) `assert(ret);`
  - `log_debug` (function, line 45) `log_debug("Loaded image policy: %s", strna(s));`
  - `log_device_debug` (function, line 123) `log_device_debug(dev, "Must be invoked on whole block device (was invoked in '%s), ignoring.", devnode);`
  - `ELEMENTSOF` (function, line 181) `ELEMENTSOF(ignore_designators), &image_policy_mangled);`
  - `log_device_debug_errno` (function, line 194) `log_device_debug_errno(dev, SYNTHETIC_ERRNO(ERFKILL), "Couldn't dissect block device with regular policy '%s', retrying with policy where root/usr are set to ignore '%s'.", a, b);`
  - `log_device_warning_errno` (function, line 410) `return log_device_warning_errno( dev, SYNTHETIC_ERRNO(EINVAL), "%s: unknown verb '%s'", argv[0], argv[1]);`
  - `verity_settings_done` (function, line 435) `verity_settings_done(&arg_verity_settings);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-factory_reset.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_factory_reset` (function, line 12) `static int builtin_factory_reset(UdevEvent *event, int argc, char *argv[])`
  - `log_device_debug_errno` (function, line 23) `log_device_debug_errno(dev, f, "Unable to detect factory reset mode, ignoring: %m");`
  - `udev_builtin_add_property` (function, line 26) `return udev_builtin_add_property(event, "ID_FACTORY_RESET", factory_reset_mode_to_string(f));`
- Depends on: `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/factory-reset.h`, `src/udev/udev-builtin.h`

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
  - `assert` (function, line 79) `assert(event);`
  - `log_device_debug` (function, line 113) `log_device_debug(dev, "hwdb modalias key: \"%s\"", modalias);`
  - `log_debug` (function, line 207) `log_debug("Loaded hardware database.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/hwdb-util.h`, `src/systemd/sd-hwdb.h`, `src/udev/udev-builtin.h`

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
  - `assert` (function, line 47) `assert(event);`
  - `xsprintf` (function, line 61) `xsprintf(width, "%d", abs_size_mm(&xabsinfo));`
  - `udev_builtin_add_property` (function, line 64) `udev_builtin_add_property(event, "ID_INPUT_WIDTH_MM", width);`
  - `log_device_debug` (function, line 92) `log_device_debug(pdev, "%s raw kernel attribute: %s", attr, text);`
  - `memzero` (function, line 93) `memzero(bitmask, bitmask_size);`
  - `assert_cc` (function, line 124) `assert_cc(sizeof(unsigned long) == 4 || sizeof(unsigned long) == 8);`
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
  - `install_force_release` (function, line 19) `static int install_force_release(sd_device *dev, const unsigned *release, unsigned release_count)`
  - `map_keycode` (function, line 56) `static int map_keycode(sd_device *dev, int fd, int scancode, const char *keycode)`
  - `parse_token` (function, line 88) `static const char* parse_token(const char *current, int32_t *val_out)`
  - `override_abs` (function, line 108) `static int override_abs(sd_device *dev, int fd, unsigned evcode, const char *value)`
  - `set_trackpoint_sensitivity` (function, line 132) `static int set_trackpoint_sensitivity(sd_device *dev, const char *value)`
  - `builtin_keyboard` (function, line 160) `static int builtin_keyboard(UdevEvent *event, int argc, char *argv[])`
  - `FOREACH_DEVICE_PROPERTY` (function, line 176) `FOREACH_DEVICE_PROPERTY(dev, key, value)
                if (startswith(key, "KEYBOARD_KEY_"))`
  - `keyboard_lookup_key` (function, line 16) `static const struct key_name *keyboard_lookup_key(const char *str, GPERF_LEN_TYPE len);`
  - `assert` (function, line 27) `assert(dev);`
  - `log_device_debug` (function, line 48) `log_device_debug(atkbd, "keyboard: updating force-release list with '%s'", codes);`
  - `xsprintf` (function, line 151) `xsprintf(val_s, "%d", val_i);`
  - `log_device_warning_errno` (function, line 185) `log_device_warning_errno(dev, r, "Failed to parse scan code from \"%s\", ignoring: %m", key);`
  - `log_device_full_errno` (function, line 205) `log_device_full_errno(dev, ignore ? LOG_DEBUG : LOG_WARNING, fd, "Failed to open device '%s'%s: %m", node, ignore ? ", ignoring" : "");`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/input.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-kmod.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_kmod` (function, line 15) `static int builtin_kmod(UdevEvent *event, int argc, char *argv[])`
  - `builtin_kmod_init` (function, line 50) `static int builtin_kmod_init(void)`
  - `builtin_kmod_exit` (function, line 65) `static void builtin_kmod_exit(void)`
  - `builtin_kmod_should_reload` (function, line 74) `static bool builtin_kmod_should_reload(void)`
  - `log_device_debug` (function, line 21) `log_device_debug(dev, "Running in test mode, skipping execution of 'kmod' builtin command.");`
  - `log_debug` (function, line 59) `log_debug("Loaded kernel module index.");`
- Depends on: `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/module-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-net_driver.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_driver_set_driver` (function, line 10) `static int builtin_net_driver_set_driver(UdevEvent *event, int argc, char **argv)`
  - `log_device_debug_errno` (function, line 24) `log_device_debug_errno(dev, r, "Querying driver name via ethtool API is not supported by device '%s', ignoring: %m", ifname);`
  - `udev_builtin_add_property` (function, line 33) `return udev_builtin_add_property(event, "ID_NET_DRIVER", driver);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/ethtool-util.h`, `src/udev/udev-builtin.h`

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
  - `log_device_debug_errno` (function, line 42) `return log_device_debug_errno(dev, SYNTHETIC_ERRNO(EINVAL), "Invalid %s value '%s'.", attr, strnull(escaped));`
  - `assert` (function, line 48) `assert(dev);`
  - `log_device_debug` (function, line 291) `log_device_debug(dev, "PCI onboard index identifier: index=%u port=%s %s %s", idx, strna(port), glyph(GLYPH_ARROW_RIGHT), empty_to_na(str));`
  - `rewinddir` (function, line 447) `rewinddir(dir);`
  - `ascii_strlower` (function, line 784) `ascii_strlower(vendor);`
  - `string_replace_char` (function, line 999) `string_replace_char(ports, '.', 'u');`
  - `xsprintf` (function, line 1170) `xsprintf(str, "OUI:%02X%02X%02X%02X%02X%02X", hw_addr->bytes[0], hw_addr->bytes[1], hw_addr->bytes[2], hw_addr->bytes[3], hw_addr->bytes[4], hw_addr->bytes[5]);`
  - `udev_builtin_hwdb_lookup` (function, line 1178) `return udev_builtin_hwdb_lookup(event, NULL, str, NULL);`
  - `udev_builtin_add_property` (function, line 1226) `udev_builtin_add_property(event, "ID_NET_NAME_MAC", str);`
  - `naming_scheme` (function, line 1410) `naming_scheme();`
  - `ONBOARD_14BIT_INDEX_MAX` (macro, line 36) `#define ONBOARD_14BIT_INDEX_MAX`
  - `ONBOARD_16BIT_INDEX_MAX` (macro, line 38) `#define ONBOARD_16BIT_INDEX_MAX`
  - `PCI_HEADER_TYPE_MULTIFUNC` (macro, line 345) `#define PCI_HEADER_TYPE_MULTIFUNC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/netdevice.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/netif-naming-scheme.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-net_setup_link.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `builtin_net_setup_link` (function, line 11) `static int builtin_net_setup_link(UdevEvent *event, int argc, char **argv)`
  - `builtin_net_setup_link_init` (function, line 69) `static int builtin_net_setup_link_init(void)`
  - `builtin_net_setup_link_exit` (function, line 87) `static void builtin_net_setup_link_exit(void)`
  - `builtin_net_setup_link_should_reload` (function, line 92) `static bool builtin_net_setup_link_should_reload(void)`
  - `log_device_debug` (function, line 26) `log_device_debug(dev, "Not applying .link settings on '%s' uevent.", device_action_to_string(action));`
  - `log_device_debug_errno` (function, line 47) `log_device_debug_errno(dev, r, "Link vanished while getting information, ignoring.");`
  - `log_debug` (function, line 83) `log_debug("Loaded link configuration context.");`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/netif-naming-scheme.h`, `src/udev/net/link-config.h`, `src/udev/udev-builtin.h`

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
  - `va_start` (function, line 28) `va_start(va, fmt);`
  - `va_end` (function, line 31) `va_end(va);`
  - `log_oom` (function, line 33) `log_oom();`
  - `exit` (function, line 34) `exit(EX_OSERR);`
  - `free_and_replace` (function, line 45) `free_and_replace(*path, new);`
  - `path_prepend` (function, line 67) `path_prepend(path, "lun-0x%04x%04x00000000", lun & 0xffff, (lun >> 16) & 0xffff);`
  - `assert` (function, line 74) `assert(dev);`
  - `two` (function, line 533) `* * xHCI host controllers may register two (or more?) USB root hubs for USB 2.0 and USB 3.0, and the * sysname, whose host number replaced with 0, of a device under the hubs may conflict with others. `
  - `log_device_debug_errno` (function, line 540) `log_device_debug_errno(parent, r, "Failed to get the USB revision number, ignoring: %m");`
  - `kernel` (function, line 589) `* NVMe multipathing is enabled in the kernel (/sys/module/nvme_core/parameters/multipath is Y), * then the syspath is something like the following: * /sys/devices/virtual/nvme-subsystem/nvme-subsys0/n`
  - `nvme_alloc_ns` (function, line 605) `* See nvme_alloc_ns() and nvme_init_ctrl() in drivers/nvme/host/core.c for more details. */ end = startswith(sysname, "nvme");`
  - `memmove` (function, line 649) `memmove(p - 1, p + 1, strlen(p + 1) + 1);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin-tpm2_id.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `builtin_tpm2_id` (function, line 7) `static int builtin_tpm2_id(UdevEvent *event, int argc, char *argv[])`
- Depends on: `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/tpm2-util.h`, `src/udev/udev-builtin.h`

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
  - `log_device_debug` (function, line 25) `log_device_debug(dev, "Running in test mode, skipping execution of 'uaccess' builtin command.");`
  - `umask` (function, line 28) `umask(0022);`
  - `log_device_full_errno` (function, line 38) `log_device_full_errno(dev, ignore ? LOG_DEBUG : LOG_WARNING, fd, "Failed to open device node%s: %m", ignore ? ", ignoring" : "");`
  - `log_device_debug_errno` (function, line 82) `log_device_debug_errno(dev, r, "Failed to query state for session %s, ignoring: %m", *s);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/login-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/acl-util.h`, `src/systemd/sd-login.h`, `src/udev/udev-builtin.h`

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
  - `strncpy` (function, line 66) `strncpy(to, type, len);`
  - `strscpy` (function, line 92) `strscpy(to, len, type);`
  - `assert` (function, line 159) `assert((size_t) size <= sizeof buf);`
  - `set_usb_iftype` (function, line 266) `set_usb_iftype(type_str, if_class_num, sizeof(type_str)-1);`
  - `log_device_debug` (function, line 267) `log_device_debug(dev_interface, "if_class:%u protocol:%i", if_class_num, protocol);`
  - `log_device_debug_errno` (function, line 287) `log_device_debug_errno(dev, r, "Unable to find parent SCSI device");`
  - `encode_devnode_name` (function, line 303) `encode_devnode_name(scsi_vendor, vendor_str_enc, sizeof(vendor_str_enc));`
  - `udev_replace_whitespace` (function, line 304) `udev_replace_whitespace(scsi_vendor, vendor_str, sizeof(vendor_str)-1);`
  - `udev_replace_chars` (function, line 305) `udev_replace_chars(vendor_str, NULL);`
  - `sprintf` (function, line 335) `sprintf(instance_str, "%d:%d", target, lun);`
  - `udev_builtin_add_property` (function, line 406) `udev_builtin_add_property(event, "ID_BUS", "usb");`
  - `USB_DT_DEVICE` (macro, line 122) `#define USB_DT_DEVICE`
  - `USB_DT_INTERFACE` (macro, line 124) `#define USB_DT_INTERFACE`
- Depends on: `src/basic/device-nodes.h`, `src/basic/fd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/udev-util.h`, `src/udev/udev-builtin.h`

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
  - `FOREACH_ELEMENT` (function, line 42) `FOREACH_ELEMENT(b, builtins) if (*b && (*b)->init) (*b)->init();`
  - `assert` (function, line 84) `assert(cmd >= 0 && cmd < _UDEV_BUILTIN_MAX);`
  - `printf` (function, line 153) `else printf("%s (removed)\n", key);`
  - `va_start` (function, line 168) `va_start(ap, valf);`
  - `va_end` (function, line 171) `va_end(ap);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`

## src/udev/udev-builtin.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevBuiltin` (struct, line 7)
  - `udev_builtin_exitp` (function, line 56) `static inline void udev_builtin_exitp(bool *p)`
  - `int` (function, line 9) `int (*cmd)(UdevEvent *event, int argc, char *argv[]);`
  - `void` (function, line 12) `void (*exit)(void);`
  - `bool` (function, line 13) `bool (*should_reload)(void);`
  - `udev_builtin_init` (function, line 53) `void udev_builtin_init(void);`
  - `udev_builtin_exit` (function, line 55) `void udev_builtin_exit(void);`
  - `_UDEV_BUILTIN_DESTRUCTOR` (function, line 63) `_UDEV_BUILTIN_DESTRUCTOR(UNIQ_T(builtin_destructor, UNIQ)) UdevBuiltinCommand udev_builtin_lookup(const char *command);`
  - `udev_builtin_name` (function, line 66) `const char* udev_builtin_name(UdevBuiltinCommand cmd);`
  - `udev_builtin_run_once` (function, line 67) `bool udev_builtin_run_once(UdevBuiltinCommand cmd);`
  - `udev_builtin_run` (function, line 68) `int udev_builtin_run(UdevEvent *event, UdevBuiltinCommand cmd, const char *command);`
  - `udev_builtin_list` (function, line 69) `void udev_builtin_list(void);`
  - `udev_builtin_should_reload` (function, line 70) `UdevReloadFlags udev_builtin_should_reload(void);`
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
  - `UDEV_BUILTIN_CMD_TO_PTR` (macro, line 16) `#define UDEV_BUILTIN_CMD_TO_PTR(u)`
  - `PTR_TO_UDEV_BUILTIN_CMD` (macro, line 22) `#define PTR_TO_UDEV_BUILTIN_CMD(p)`
  - `_UDEV_BUILTIN_DESTRUCTOR` (macro, line 60) `#define _UDEV_BUILTIN_DESTRUCTOR(u)`
  - `UDEV_BUILTIN_DESTRUCTOR` (macro, line 62) `#define UDEV_BUILTIN_DESTRUCTOR`
- Depends on: `src/udev/udev-event.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/net/link-config.c`, `src/udev/test-udev-builtin.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-factory_reset.c`, `src/udev/udev-builtin-hwdb.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-kmod.c`, `src/udev/udev-builtin-net_driver.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-net_setup_link.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-tpm2_id.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-builtin.c`, `src/udev/udev-dump.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`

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
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 34) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_resolve_name_timing, resolve_name_timing, ResolveNameTiming);`
  - `assert` (function, line 38) `assert(config);`
  - `printf` (function, line 158) `printf("%s [OPTIONS...]\n\n" "Rule-based manager for device events and files.\n\n" " -h --help Print this message\n" " -V --version Print version of the program\n" " -d --daemon Detach and run in the `
  - `assert_not_reached` (function, line 251) `default: assert_not_reached();`
  - `MERGE_BOOL` (function, line 285) `MERGE_BOOL(trace);`
  - `MERGE_NON_NEGATIVE` (function, line 290) `else MERGE_NON_NEGATIVE(log_level, default_log_level);`
  - `MERGE_NON_ZERO` (function, line 302) `MERGE_NON_ZERO(exec_delay_usec, 0);`
  - `log_debug` (function, line 327) `log_debug("Set children_max to %u", config->children_max);`
  - `notify_ready` (function, line 337) `notify_ready(manager);`
  - `log_set_max_level` (function, line 352) `log_set_max_level(manager->config.log_level);`
  - `manager_kill_workers` (function, line 354) `manager_kill_workers(manager, SIGTERM);`
  - `TAKE_PTR` (function, line 425) `TAKE_PTR(key);`
  - `usec_add` (function, line 665) `return usec_add(manager->config.timeout_usec, extra_timeout_usec());`
  - `WORKER_NUM_MAX` (macro, line 28) `#define WORKER_NUM_MAX`
  - `MERGE_NON_NEGATIVE` (macro, line 259) `#define MERGE_NON_NEGATIVE(name, default_value)`
  - `MERGE_NON_ZERO` (macro, line 267) `#define MERGE_NON_ZERO(name, default_value)`
  - `MERGE_BOOL` (macro, line 275) `#define MERGE_BOOL(name)`
- Depends on: `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/conf-parser.h`, `src/shared/cpu-set-util.h`, `src/shared/daemon-util.h`, `src/shared/pretty-print.h`, `src/shared/serialize.h`, `src/shared/udev-util.h`, `src/udev/udev-config.h`, `src/udev/udev-manager.h`, `src/udev/udev-rules.h`, `src/udev/udev-worker.h`

## src/udev/udev-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevConfig` (struct, line 9)
  - `log_level` (type_alias, line 8) `typedef struct UdevConfig { int log_level;`
  - `manager_set_children_max` (function, line 25) `void manager_set_children_max(Manager *manager, unsigned n);`
  - `manager_set_log_level` (function, line 27) `void manager_set_log_level(Manager *manager, int log_level);`
  - `manager_set_trace` (function, line 28) `void manager_set_trace(Manager *manager, bool enable);`
  - `manager_set_environment` (function, line 29) `void manager_set_environment(Manager *manager, char * const *v);`
  - `manager_load` (function, line 30) `int manager_load(Manager *manager, int argc, char *argv[]);`
  - `manager_reload_config` (function, line 32) `UdevReloadFlags manager_reload_config(Manager *manager);`
  - `manager_revert_config` (function, line 33) `UdevReloadFlags manager_revert_config(Manager *manager);`
  - `manager_serialize_config` (function, line 34) `int manager_serialize_config(Manager *manager);`
  - `manager_deserialize_config` (function, line 36) `int manager_deserialize_config(Manager *manager, int *fd);`
  - `manager_kill_worker_timeout` (function, line 37) `usec_t manager_kill_worker_timeout(Manager *manager);`
  - `arg_daemonize` (variable, line 6) `extern bool arg_daemonize;`
  - `UDEV_CONFIG_INIT` (macro, line 19) `#define UDEV_CONFIG_INIT`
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
  - `assert` (function, line 48) `assert(ret);`
  - `sd_event_source_unref` (function, line 117) `sd_event_source_unref(uctrl->event_source);`
  - `safe_close` (function, line 119) `safe_close(uctrl->sock);`
  - `sd_event_unref` (function, line 120) `sd_event_unref(uctrl->event);`
  - `mfree` (function, line 122) `return mfree(uctrl);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 124) `DEFINE_TRIVIAL_REF_UNREF_FUNC(UdevCtrl, udev_ctrl, udev_ctrl_free);`
  - `assert_return` (function, line 129) `assert_return(uctrl, -EINVAL);`
  - `udev_ctrl_unref` (function, line 152) `udev_ctrl_unref(uctrl);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 156) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(UdevCtrl*, udev_ctrl_disconnect_and_listen_again, NULL);`
  - `log_warning_errno` (function, line 183) `log_warning_errno(size, "Got message with truncated control data (unexpected fds sent?), ignoring.");`
  - `cmsg_close_all` (function, line 192) `cmsg_close_all(&smsg);`
  - `log_warning` (function, line 196) `log_warning("Received message with invalid length, ignoring");`
  - `log_error_errno` (function, line 237) `return log_error_errno(errno, "Failed to accept ctrl connection: %m");`
  - `log_error` (function, line 249) `log_error("Invalid sender uid "UID_FMT", closing connection", ucred.uid);`
  - `strscpy` (function, line 304) `strscpy(ctrl_msg_wire.value.buf, sizeof(ctrl_msg_wire.value.buf), data);`
  - `sd_event_loop` (function, line 360) `return sd_event_loop(uctrl->event);`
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
  - `udev_ctrl_send_stop_exec_queue` (function, line 43) `static inline int udev_ctrl_send_stop_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_start_exec_queue` (function, line 47) `static inline int udev_ctrl_send_start_exec_queue(UdevCtrl *uctrl)`
  - `udev_ctrl_send_reload` (function, line 51) `static inline int udev_ctrl_send_reload(UdevCtrl *uctrl)`
  - `udev_ctrl_send_set_env` (function, line 55) `static inline int udev_ctrl_send_set_env(UdevCtrl *uctrl, const char *key)`
  - `udev_ctrl_send_set_children_max` (function, line 59) `static inline int udev_ctrl_send_set_children_max(UdevCtrl *uctrl, int count)`
  - `udev_ctrl_send_ping` (function, line 63) `static inline int udev_ctrl_send_ping(UdevCtrl *uctrl)`
  - `udev_ctrl_send_exit` (function, line 67) `static inline int udev_ctrl_send_exit(UdevCtrl *uctrl)`
  - `int` (function, line 22) `typedef int (*udev_ctrl_handler_t)(UdevCtrl *udev_ctrl, UdevCtrlMessageType type, const UdevCtrlMessageValue *value, void *userdata);`
  - `udev_ctrl_new_from_fd` (function, line 25) `int udev_ctrl_new_from_fd(UdevCtrl **ret, int fd);`
  - `udev_ctrl_enable_receiving` (function, line 30) `int udev_ctrl_enable_receiving(UdevCtrl *uctrl);`
  - `udev_ctrl_attach_event` (function, line 33) `int udev_ctrl_attach_event(UdevCtrl *uctrl, sd_event *event);`
  - `udev_ctrl_start` (function, line 34) `int udev_ctrl_start(UdevCtrl *uctrl, udev_ctrl_handler_t callback, void *userdata);`
  - `udev_ctrl_get_event_source` (function, line 35) `sd_event_source *udev_ctrl_get_event_source(UdevCtrl *uctrl);`
  - `udev_ctrl_wait` (function, line 36) `int udev_ctrl_wait(UdevCtrl *uctrl, usec_t timeout);`
  - `udev_ctrl_send` (function, line 38) `int udev_ctrl_send(UdevCtrl *uctrl, UdevCtrlMessageType type, const void *data);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 71) `DEFINE_TRIVIAL_CLEANUP_FUNC(UdevCtrl*, udev_ctrl_unref);`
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
  - `UDEV_NAME_SIZE` (macro, line 6) `#define UDEV_NAME_SIZE`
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
  - `assert` (function, line 19) `assert(values);`
  - `free` (function, line 22) `free(hashmap_remove2(*values, attr, &key));`
  - `xsprintf` (function, line 155) `xsprintf(mode_str, "%04o", mode & ~S_IFMT);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 187) `SD_JSON_BUILD_PAIR_STRING("name", name), SD_JSON_BUILD_PAIR_STRING("label", label));`
  - `sd_json_variant_dump` (function, line 309) `return sd_json_variant_dump(v, flags, f, /* prefix= */ NULL);`
  - `fprintf` (function, line 338) `fprintf(f, "%sSubsystem:%s\n %s%s%s%s\n", ansi_highlight(), ansi_normal(), subsys, driver_subsys ? " (" : "", strempty(driver_subsys), driver_subsys ? ")" : "");`
  - `fputstrv` (function, line 407) `fputstrv(f, strv_sort(event->altnames), "\n ", &space);`
  - `fputs` (function, line 408) `fputs("\n", f);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/devnum-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`

## src/udev/udev-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `event_cache_written_sysattr` (function, line 5) `void event_cache_written_sysattr(UdevEvent *event, const char *attr, const char *value);`
  - `event_cache_written_sysctl` (function, line 7) `void event_cache_written_sysctl(UdevEvent *event, const char *attr, const char *value);`
  - `dump_event` (function, line 8) `int dump_event(UdevEvent *event, sd_json_format_flags_t flags, FILE *f);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-dump.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-test.c`

## src/udev/udev-error.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `device_add_errno` (function, line 10) `int device_add_errno(sd_device *dev, int error)`
  - `device_add_exit_status` (function, line 30) `int device_add_exit_status(sd_device *dev, int status)`
  - `device_add_signal` (function, line 42) `int device_add_signal(sd_device *dev, int signo)`
  - `device_broadcast_on_error` (function, line 57) `int device_broadcast_on_error(sd_device *dev, sd_device_monitor *monitor)`
  - `assert` (function, line 13) `assert(dev);`
  - `RET_GATHER` (function, line 22) `RET_GATHER(r, device_add_propertyf(dev, "UDEV_WORKER_ERRNO", "%i", error));`
  - `log_device_warning_errno` (function, line 73) `return log_device_warning_errno(dev, r, "Failed to broadcast event (SEQNUM=%"PRIu64") to libudev listeners: %m", seqnum);`
- Depends on: `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/signal-util.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-error.h`

## src/udev/udev-error.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `device_add_errno` (function, line 5) `int device_add_errno(sd_device *dev, int error);`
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
  - `udev_event_new` (function, line 24) `UdevEvent* udev_event_new(sd_device *dev, UdevWorker *worker, EventMode mode)`
  - `udev_event_free` (function, line 51) `static UdevEvent* udev_event_free(UdevEvent *event)`
  - `device_rename` (function, line 71) `static int device_rename(sd_device *device, const char *name)`
  - `rename_netif` (function, line 113) `static int rename_netif(UdevEvent *event)`
  - `assign_altnames` (function, line 231) `static int assign_altnames(UdevEvent *event)`
  - `update_devnode` (function, line 263) `static int update_devnode(UdevEvent *event)`
  - `event_execute_rules_on_remove` (function, line 303) `static int event_execute_rules_on_remove(UdevEvent *event, UdevRules *rules)`
  - `update_clone` (function, line 331) `static int update_clone(UdevEvent *event)`
  - `udev_event_execute_rules` (function, line 362) `int udev_event_execute_rules(UdevEvent *event, UdevRules *rules)`
  - `assert` (function, line 28) `assert(dev);`
  - `sd_device_unref` (function, line 55) `sd_device_unref(event->dev);`
  - `sd_netlink_unref` (function, line 58) `sd_netlink_unref(event->rtnl);`
  - `ordered_hashmap_free` (function, line 59) `ordered_hashmap_free(event->run_list);`
  - `hashmap_free` (function, line 61) `hashmap_free(event->written_sysattrs);`
  - `free` (function, line 63) `free(event->program_result);`
  - `strv_free` (function, line 65) `strv_free(event->altnames);`
  - `mfree` (function, line 66) `return mfree(event);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 69) `DEFINE_TRIVIAL_REF_UNREF_FUNC(UdevEvent, udev_event, udev_event_free);`
  - `device_add_property_internal` (function, line 110) `return device_add_property_internal(device, "INTERFACE", name);`
  - `log_device_warning` (function, line 138) `log_device_warning(dev, "Invalid network interface name, ignoring: %s", event->name);`
  - `log_device_warning_errno` (function, line 165) `log_device_warning_errno(event->dev_db_clone, r, "Failed to update properties with new name '%s': %m", event->name);`
  - `rtnl_set_link_name` (function, line 178) `* before calling rtnl_set_link_name(). Otherwise, clients (e.g., systemd-networkd) may receive * RTM_NEWLINK netlink message before the database is updated. */ r = device_add_property(event->dev_db_cl`
  - `log_device_debug_errno` (function, line 194) `log_device_debug_errno(event->dev_db_clone, r, "Failed to update database under /run/udev/data/: %m");`
  - `log_device_info` (function, line 201) `log_device_info(event->dev_db_clone, "Network interface '%s' is already up, cannot rename to '%s'.", old_sysname, event->name);`
  - `log_device_error_errno` (function, line 206) `log_device_error_errno(event->dev_db_clone, r, "Failed to rename network interface %i from '%s' to '%s': %m", ifindex, old_sysname, event->name);`
  - `log_device_debug` (function, line 211) `log_device_debug(dev, "Network interface %i is renamed from '%s' to '%s'", ifindex, old_sysname, event->name);`
  - `strv_remove` (function, line 254) `strv_remove(event->altnames, s);`
  - `udev_node_update` (function, line 300) `return udev_node_update(dev, event->dev_db_clone);`
  - `DEVICE_TRACE_POINT` (function, line 391) `DEVICE_TRACE_POINT(rules_start, dev);`
  - `device_set_is_initialized` (function, line 438) `device_set_is_initialized(dev);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-internal.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/netif-naming-scheme.h`, `src/shared/udev-util.h`, `src/systemd/sd-netlink.h`, `src/udev/udev-event.h`, `src/udev/udev-node.h`, `src/udev/udev-rules.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-event.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevEvent` (struct, line 11)
  - `n_ref` (type_alias, line 10) `typedef struct UdevEvent { unsigned n_ref;`
  - `EVENT_MODE_DESTRUCTIVE` (function, line 52) `static inline bool EVENT_MODE_DESTRUCTIVE(UdevEvent *event)`
  - `udev_event_new` (function, line 46) `UdevEvent* udev_event_new(sd_device *dev, UdevWorker *worker, EventMode mode);`
  - `udev_event_execute_rules` (function, line 50) `int udev_event_execute_rules(UdevEvent *event, UdevRules *rules);`
  - `assert` (function, line 54) `assert(event);`
  - `IN_SET` (function, line 55) `return IN_SET(event->event_mode, EVENT_UDEV_WORKER, EVENT_TEST_RULE_RUNNER);`
- Depends on: `src/udev/udev-def.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-test.c`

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
  - `assert` (function, line 81) `assert(str);`
  - `strnscpy` (function, line 126) `strnscpy(ret_attr, UDEV_PATH_SIZE, start, len);`
  - `strpcpy_full` (function, line 176) `strpcpy_full(&s, l, val, &truncated);`
  - `strpcpyf_full` (function, line 217) `strpcpyf_full(&s, l, &truncated, "%u", r < 0 ? 0 : type == FORMAT_SUBST_MAJOR ? major(devnum) : minor(devnum));`
  - `log_device_debug` (function, line 251) `log_device_debug(dev, "requested part of result string not found");`
  - `strnpcpy_full` (function, line 262) `strnpcpy_full(&s, l, start, p - start, &truncated);`
  - `delete_trailing_chars` (function, line 293) `delete_trailing_chars(vbuf, NULL);`
  - `strpcpyl_full` (function, line 338) `else strpcpyl_full(&s, l, &truncated, " ", link + STRLEN("/dev/"), NULL);`
  - `assert_not_reached` (function, line 362) `default: assert_not_reached();`
  - `log_device_warning_errno` (function, line 404) `log_device_warning_errno(event->dev, r, "Invalid format string, ignoring: %s", src);`
  - `log_debug` (function, line 542) `log_debug("value '[%s/%s]%s' is '%s'", subsys, sysname, attr, result);`
  - `strscpyl` (function, line 547) `strscpyl(result, maxsize, val, attr ? "/" : NULL, attr ?: NULL, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strxcpyx.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/udev-util.h`, `src/udev/udev-event.h`, `src/udev/udev-format.h`, `src/udev/udev-worker.h`

## src/udev/udev-format.h
- Layer: data_access
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_event_apply_format` (function, line 7) `size_t udev_event_apply_format( UdevEvent *event, const char *src, char *dest, size_t size, bool replace_whitespace, bool *ret_truncated);`
  - `udev_check_format` (function, line 15) `int udev_check_format(const char *value, size_t *offset, const char **hint);`
  - `udev_resolve_subsys_kernel` (function, line 16) `int udev_resolve_subsys_kernel(const char *string, char *result, size_t maxsize, bool read_value);`
  - `UDEV_ALLOWED_CHARS_INPUT` (macro, line 5) `#define UDEV_ALLOWED_CHARS_INPUT`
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
  - `manager_init_ctrl` (function, line 75) `int manager_init_ctrl(Manager *manager, int fd)`
  - `manager_start_ctrl` (function, line 103) `int manager_start_ctrl(Manager *manager)`
  - `assert` (function, line 15) `assert(value);`
  - `log_debug` (function, line 21) `log_debug("Received invalid udev control message (SET_LOG_LEVEL, %i), ignoring.", value->intval);`
  - `manager_set_log_level` (function, line 26) `manager_set_log_level(manager, value->intval);`
  - `manager_reload` (function, line 41) `manager_reload(manager, /* force= */ true);`
  - `manager_set_environment` (function, line 50) `manager_set_environment(manager, STRV_MAKE(value->buf));`
  - `manager_set_children_max` (function, line 59) `manager_set_children_max(manager, value->intval);`
  - `manager_exit` (function, line 67) `manager_exit(manager);`
  - `uevents` (function, line 127) `* after fully processing the pending uevents (including the synthetic ones we may create due to * inotify events). */ r = sd_event_source_set_priority(udev_ctrl_get_event_source(manager->ctrl), EVENT_`
- Depends on: `src/basic/log.h`, `src/basic/syslog-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-manager-ctrl.h`, `src/udev/udev-manager.h`

## src/udev/udev-manager-ctrl.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `manager_init_ctrl` (function, line 5) `int manager_init_ctrl(Manager *manager, int fd);`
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
  - `LIST_FIELDS` (function, line 82) `LIST_FIELDS(Event, same_disk);`
  - `assert_se` (function, line 122) `assert_se(hashmap_remove(manager->locked_events_by_disk, event->whole_disk) == event);`
  - `prioq_remove` (function, line 142) `prioq_remove(event->manager->locked_events_by_time, event, &event->locked_event_prioq_index);`
  - `LIST_REMOVE` (function, line 146) `LIST_REMOVE(event, event->manager->events, event);`
  - `event_unref` (function, line 151) `event_unref(event->blocker);`
  - `sd_device_unref` (function, line 153) `sd_device_unref(event->dev);`
  - `mfree` (function, line 155) `return mfree(event);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 169) `DEFINE_TRIVIAL_CLEANUP_FUNC(Event*, event_enter_processed);`
  - `sd_event_source_disable_unref` (function, line 178) `sd_event_source_disable_unref(worker->child_event_source);`
  - `sd_event_source_unref` (function, line 180) `sd_event_source_unref(worker->timeout_warning_event_source);`
  - `pidref_done` (function, line 182) `pidref_done(&worker->pidref);`
  - `udev_builtin_exit` (function, line 199) `udev_builtin_exit();`
  - `hashmap_free` (function, line 201) `hashmap_free(manager->properties);`
  - `udev_rules_free` (function, line 203) `udev_rules_free(manager->rules);`
  - `prioq_free` (function, line 208) `prioq_free(manager->locked_events_by_time);`
  - `safe_close` (function, line 212) `safe_close(manager->inotify_fd);`
  - `free` (function, line 214) `free(manager->worker_notify_socket_path);`
  - `sd_device_monitor_unref` (function, line 216) `sd_device_monitor_unref(manager->monitor);`
  - `udev_ctrl_unref` (function, line 218) `udev_ctrl_unref(manager->ctrl);`
  - `sd_varlink_server_unref` (function, line 220) `sd_varlink_server_unref(manager->varlink_server);`
  - `set_free` (function, line 223) `set_free(manager->synthesize_change_child_event_sources);`
  - `sd_event_unref` (function, line 227) `sd_event_unref(manager->event);`
  - `assert` (function, line 253) `assert(manager);`
  - `log_debug` (function, line 264) `log_debug("Cleaning up idle workers.");`
  - `mac_selinux_maybe_reload` (function, line 356) `mac_selinux_maybe_reload();`
  - `udev_builtin_reload` (function, line 373) `udev_builtin_reload(flags);`
  - `udev_rules_free_and_replace` (function, line 380) `else udev_rules_free_and_replace(manager->rules, rules);`
  - `log_device_error` (function, line 405) `log_device_error(event->dev, "Worker ["PID_FMT"] processing SEQNUM=%"PRIu64" killed.", worker->pidref.pid, event->seqnum);`
  - `log_device_warning` (function, line 413) `log_device_warning(event->dev, "Worker ["PID_FMT"] processing SEQNUM=%"PRIu64" is taking a long time.", worker->pidref.pid, event->seqnum);`
  - `udev_warn_timeout` (function, line 436) `udev_warn_timeout(manager->config.timeout_usec), USEC_PER_SEC, on_worker_timeout_warning, worker, EVENT_PRIORITY_WORKER_TIMER, "worker-timeout-warn", /* force_reset= */ true);`
  - `manager_kill_worker_timeout` (function, line 448) `manager_kill_worker_timeout(manager), USEC_PER_SEC, on_worker_timeout_kill, worker, EVENT_PRIORITY_WORKER_TIMER, "worker-timeout-kill", /* force_reset= */ true);`
  - `_cleanup_` (function, line 474) `_cleanup_(worker_freep) Worker *worker = ASSERT_PTR(userdata);`
  - `log_device_debug` (function, line 483) `log_device_debug(dev, "Worker ["PID_FMT"] exited.", si->si_pid);`
  - `assert_not_reached` (function, line 504) `default: assert_not_reached();`
  - `log_error_errno` (function, line 578) `return log_error_errno(r, "Failed to fork() worker: %m");`
  - `_exit` (function, line 591) `_exit(EXIT_FAILURE);`
  - `log_close` (function, line 596) `log_close();`
  - `log_device_uevent` (function, line 614) `log_device_uevent(event->dev, "Device ready for processing");`
  - `log_device_error_errno` (function, line 624) `log_device_error_errno(event->dev, r, "Worker ["PID_FMT"] did not accept message, killing the worker: %m", worker->pidref.pid);`
  - `unref_and_replace_full` (function, line 680) `unref_and_replace_full(event->blocker, e, event_ref, event_unref);`
  - `CMP` (function, line 833) `return CMP(x->requeue_next_usec, y->requeue_next_usec);`
  - `LIST_PREPEND` (function, line 872) `LIST_PREPEND(same_disk, first, event);`
  - `log_oom` (function, line 877) `return log_oom();`
  - `LIST_INSERT_AFTER` (function, line 963) `LIST_INSERT_AFTER(event, manager->events, prev, event);`
  - `TAKE_PTR` (function, line 972) `TAKE_PTR(event);`
  - `log_device_warning_errno` (function, line 1000) `log_device_warning_errno(event->dev, r, "Failed to save event to socket storage, ignoring: %m");`
  - `TAKE_FD` (function, line 1041) `TAKE_FD(*fd);`
  - `log_warning_errno` (function, line 1060) `log_warning_errno(r, "Failed to receive device from event storage, ignoring: %m");`
  - `DEVICE_TRACE_POINT` (function, line 1083) `DEVICE_TRACE_POINT(kernel_uevent_received, dev);`
  - `device_ensure_usec_initialized` (function, line 1087) `device_ensure_usec_initialized(dev, NULL);`
  - `log_warning` (function, line 1171) `log_warning("Received notify datagram of unknown process ["PID_FMT"], ignoring.", sender.pid);`
  - `udev_watch_dump` (function, line 1319) `udev_watch_dump();`
  - `sd_event_exit` (function, line 1321) `return sd_event_exit(manager->event, 0);`
  - `udev_builtin_init` (function, line 1515) `udev_builtin_init();`
  - `EVENT_REQUEUE_INTERVAL_USEC` (macro, line 47) `#define EVENT_REQUEUE_INTERVAL_USEC`
  - `EVENT_REQUEUE_TIMEOUT_USEC` (macro, line 49) `#define EVENT_REQUEUE_TIMEOUT_USEC`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/notify-recv.h`, `src/shared/selinux-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-varlink.h`, `src/udev/udev-builtin.h`, `src/udev/udev-config.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-error.h`, `src/udev/udev-manager-ctrl.h`, `src/udev/udev-manager.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-varlink.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 37)
  - `LIST_HEAD` (function, line 40) `LIST_HEAD(Event, events);`
  - `manager_new` (function, line 78) `Manager* manager_new(void);`
  - `manager_free` (function, line 80) `Manager* manager_free(Manager *manager);`
  - `manager_main` (function, line 82) `int manager_main(Manager *manager);`
  - `manager_reload` (function, line 84) `void manager_reload(Manager *manager, bool force);`
  - `manager_revert` (function, line 85) `void manager_revert(Manager *manager);`
  - `manager_exit` (function, line 86) `void manager_exit(Manager *manager);`
  - `notify_ready` (function, line 87) `void notify_ready(Manager *manager);`
  - `manager_kill_workers` (function, line 89) `void manager_kill_workers(Manager *manager, int signo);`
  - `manager_reset_kill_workers_timer` (function, line 91) `int manager_reset_kill_workers_timer(Manager *manager);`
  - `devpath_conflict` (function, line 92) `bool devpath_conflict(const char *a, const char *b);`
  - `manager_requeue_locked_events_by_device` (function, line 94) `int manager_requeue_locked_events_by_device(Manager *manager, sd_device *dev);`
  - `manager_create_queue_file` (function, line 96) `int manager_create_queue_file(Manager *manager);`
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
  - `assert` (function, line 37) `assert(dev);`
  - `log_device_debug_errno` (function, line 66) `return log_device_debug_errno(dev, errno, "Failed to lstat() '%s': %m", slink);`
  - `log_device_debug` (function, line 76) `log_device_debug(dev, "Successfully created symlink '%s' to '%s'", slink, devnode);`
  - `memcpy` (function, line 292) `memcpy(&dest[j], "\\x2f", 4);`
  - `strdup_to` (function, line 343) `return strdup_to(ret, name_enc);`
  - `device_path_make_major_minor` (function, line 565) `return device_path_make_major_minor(r > 0 ? S_IFBLK : S_IFCHR, devnum, ret);`
  - `log_device_error` (function, line 717) `log_device_error(dev, "SECLABEL: unknown subsystem, ignoring '%s'='%s'", name, label);`
  - `log_full_errno` (function, line 789) `log_full_errno(ignore ? LOG_DEBUG : LOG_WARNING, errno, "Failed to open device node '%s'%s: %m", devnode, ignore ? ", ignoring" : "");`
  - `log_warning` (function, line 799) `log_warning("%s is neither block nor character device, ignoring.", devnode);`
  - `UDEV_NODE_HASH_KEY` (macro, line 33) `#define UDEV_NODE_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/label-util.h`, `src/shared/mkdir-label.h`, `src/shared/selinux-util.h`, `src/shared/smack-util.h`, `src/systemd/sd-id128.h`, `src/udev/udev-node.h`

## src/udev/udev-node.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_node_apply_permissions` (function, line 5) `int udev_node_apply_permissions( sd_device *dev, bool apply_mac, mode_t mode, uid_t uid, gid_t gid, OrderedHashmap *seclabel_list);`
  - `static_node_apply_permissions` (function, line 13) `int static_node_apply_permissions( const char *name, mode_t mode, uid_t uid, gid_t gid, char **tags);`
  - `udev_node_remove` (function, line 19) `int udev_node_remove(sd_device *dev);`
  - `udev_node_update` (function, line 21) `int udev_node_update(sd_device *dev, sd_device *dev_old);`
  - `udev_node_escape_path` (function, line 22) `size_t udev_node_escape_path(const char *src, char *dest, size_t size);`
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
  - `assert_cc` (function, line 87) `assert_cc(_MATCH_TYPE_MAX <= _MATCH_TYPE_MASK);`
  - `LIST_FIELDS` (function, line 187) `LIST_FIELDS(UdevRuleToken, tokens);`
  - `LIST_HEAD` (function, line 201) `LIST_HEAD(UdevRuleToken, tokens);`
  - `log_struct` (function, line 241) `log_struct(_level, \ LOG_MESSAGE("%s:%u %s:" fmt, \ strna(_token->rule_line->rule_file ? _token->rule_line->rule_file->filename : NULL), \ _token->rule_line->line_number, \ _token->token_str, \ __VA_A`
  - `log_device_full_errno_zerook` (function, line 260) `log_device_full_errno_zerook( \ device_u, level_u, error, "%s:%u " fmt, \ strna(file_u ? file_u->filename : NULL), \ line_nr, ##__VA_ARGS__);`
  - `log_udev_rule_file_full` (function, line 273) `log_udev_rule_file_full( \ device, \ line_u->rule_file, line_u->line_number, \ __VA_ARGS__);`
  - `log_udev_rule_line_full` (function, line 288) `log_udev_rule_line_full( \ token_is_for_parents(token_u) ? event_u->dev_parent : event_u->dev, \ token_u->rule_line, \ level, error, "%s: " fmt, \ token_u->token_str, ##__VA_ARGS__);`
  - `ASSERT_NON_ZERO` (function, line 301) `ASSERT_NON_ZERO(error_u);`
  - `log_event_full_errno_zerook` (function, line 302) `log_event_full_errno_zerook( \ event, token, level, error_u, \ __VA_ARGS__);`
  - `log_event_trace` (function, line 352) `log_event_trace(event, token, "%s", \ result_u ? "PASS" : "FAIL");`
  - `log_event_debug` (function, line 384) `log_event_debug(event, token_u, \ "The %s is truncated while substituting into \"%s\", assuming the token fails.", \ what, (const char*) format) : \ log_event_warning( \ event, token_u, \ "The %s is t`
  - `mfree` (function, line 462) `return mfree(token);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 465) `DEFINE_TRIVIAL_CLEANUP_FUNC(UdevRuleToken*, udev_rule_token_free);`
  - `assert` (function, line 469) `assert(rule_line);`
  - `free` (function, line 483) `free(rule_line->line);`
  - `hashmap_free` (function, line 513) `hashmap_free(rules->known_users);`
  - `TAKE_PTR` (function, line 555) `TAKE_PTR(n);`
  - `SET_FLAG` (function, line 698) `SET_FLAG(match_type, MATCH_CASE_INSENSITIVE, is_case_insensitive);`
  - `LIST_APPEND` (function, line 715) `LIST_APPEND(tokens, rule_line->tokens, token);`
  - `log_line_warning` (function, line 815) `log_line_warning(rule_line, "%s key takes '==', '!=', '=', or ':=' operator, assuming '='.", key);`
  - `log_line_debug` (function, line 1006) `log_line_debug(rule_line, "Found builtin command '%s' for %s, replacing attribute.", value, key);`
  - `log_line_invalid_attr` (function, line 1024) `else return log_line_invalid_attr(rule_line, key);`
  - `log_line_error_errno` (function, line 1209) `return log_line_error_errno(rule_line, SYNTHETIC_ERRNO(EINVAL), "Invalid key '%s'.", key);`
  - `log_line_notice` (function, line 1276) `log_line_notice(rule_line, "style: whitespace between tokens is expected.");`
  - `memcpy` (function, line 1340) `memcpy(str, unescaped, l + 1);`
  - `LIST_REMOVE` (function, line 1434) `LIST_REMOVE(tokens, old_tokens, min_token);`
  - `log_line_error` (function, line 1516) `log_line_error(line, "GOTO=\"%s\" has no matching label, ignoring.", line->goto_label);`
  - `IN_SET` (function, line 1535) `return IN_SET(type, TK_M_ENV, TK_M_CONST, TK_M_ATTR, TK_M_SYSCTL, TK_M_PARENTS_ATTR, TK_A_SECLABEL, TK_A_ENV, TK_A_ATTR, TK_A_SYSCTL);`
  - `log_warning_errno` (function, line 1695) `return log_warning_errno(errno, "Failed to open %s, ignoring: %m", c->original_path);`
  - `log_debug` (function, line 1704) `log_debug("Reading rules file: %s", c->original_path);`
  - `CLEANUP_ARRAY` (function, line 1842) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `log_event_truncated` (function, line 1901) `log_event_truncated(event, token, what, format);`
  - `assert_not_reached` (function, line 1980) `default: assert_not_reached();`
  - `log_event_trace_errno` (function, line 2053) `log_event_trace_errno(event, token, r, "Cannot read sysfs attribute%s%s%s: %m", name != token->data ? " \"" : "", name != token->data ? name : "", name != token->data ? "\"" : "");`
  - `strscpy` (function, line 2062) `strscpy(vbuf, sizeof(vbuf), value);`
  - `strscpyl_full` (function, line 2160) `strscpyl_full(p, size, &truncated, de->d_name, tail, NULL);`
  - `strcpy` (function, line 2167) `strcpy(attr, buf);`
  - `FOREACH_DEVICE_DEVLINK` (function, line 2265) `case TK_M_DEVLINK: FOREACH_DEVICE_DEVLINK(dev, val) if (token_match_string(event, token, strempty(startswith(val, "/dev/")), /* log_result= */ false) == (token->op == OP_MATCH)) return log_event_resul`
  - `log_event_result` (function, line 2269) `return log_event_result(event, token, token->op == OP_NOMATCH);`
  - `FOREACH_DEVICE_CURRENT_TAG` (function, line 2294) `case TK_M_TAG: case TK_M_PARENTS_TAG: FOREACH_DEVICE_CURRENT_TAG(dev, val) if (token_match_string(event, token, val, /* log_result= */ false) == (token->op == OP_MATCH)) return log_event_result(event,`
  - `strscpy_full` (function, line 2361) `strscpy_full(tmp, sizeof(tmp), buf, &truncated);`
  - `delete_trailing_chars` (function, line 2404) `delete_trailing_chars(result, "\n");`
  - `log_event_debug_errno` (function, line 2433) `log_event_debug_errno(event, token, r, "Failed to read \"%s\", ignoring: %m", buf);`
  - `log_event_warning_errno` (function, line 2497) `log_event_warning_errno(event, token, r, "Failed to extract lines from result of command \"%s\", ignoring: %m", buf);`
  - `log_event_info` (function, line 2629) `log_event_info(event, token, "Dumping current state:");`
  - `log_device_info` (function, line 2643) `else log_device_info(dev, "%s", buf);`
  - `log_event_done` (function, line 2651) `return log_event_done(event, token);`
  - `device_set_db_persist` (function, line 2656) `case TK_A_OPTIONS_DB_PERSIST: device_set_db_persist(dev);`
  - `device_set_devlink_priority` (function, line 2670) `case TK_A_OPTIONS_DEVLINK_PRIORITY: device_set_devlink_priority(dev, PTR_TO_INT(token->data));`
  - `log_event_warning` (function, line 2870) `log_event_warning(event, token, "The buffer for the property is full, refusing to append new property \"%s=%s\".", name, token->value);`
  - `device_remove_tag` (function, line 2896) `device_remove_tag(dev, buf);`
  - `log_event_error_errno` (function, line 3038) `log_event_error_errno(event, token, r, "Could not find file matches \"%s\", ignoring: %m", buf);`
  - `event_cache_written_sysattr` (function, line 3062) `event_cache_written_sysattr(event, resolved, value);`
  - `sysctl_normalize` (function, line 3099) `sysctl_normalize(buf);`
  - `event_cache_written_sysctl` (function, line 3108) `event_cache_written_sysctl(event, buf, value);`
  - `log_event_line` (function, line 3182) `log_event_line(event, line, "Checking conditions for parent devices (including self): %s", strna(joined));`
  - `DEVICE_TRACE_POINT` (function, line 3248) `DEVICE_TRACE_POINT(rules_apply_line, event->dev, line->rule_file->filename, line->line_number);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 3345) `DEFINE_STRING_TABLE_LOOKUP(resolve_name_timing, ResolveNameTiming);`
  - `RULES_DIRS` (macro, line 59) `#define RULES_DIRS`
  - `_TK_M_MAX` (macro, line 129) `#define _TK_M_MAX`
  - `_TK_A_MIN` (macro, line 131) `#define _TK_A_MIN`
  - `LINE_GET_RULES` (macro, line 221) `#define LINE_GET_RULES(line)`
  - `log_udev_event_syntax` (macro, line 230) `#define log_udev_event_syntax(event, token, level, message_id, fmt, ...)`
  - `_log_udev_rule_file_full` (macro, line 250) `#define _log_udev_rule_file_full(device, device_u, file, file_u, line_nr, level, level_u, error, fmt, ...)`
  - `log_udev_rule_file_full` (macro, line 265) `#define log_udev_rule_file_full(device, file, line_nr, level, error, fmt, ...)`
  - `_log_udev_rule_line_full` (macro, line 268) `#define _log_udev_rule_line_full(device, line, line_u, ...)`
  - `log_udev_rule_line_full` (macro, line 278) `#define log_udev_rule_line_full(device, line, ...)`
  - `_log_event_full_errno_zerook` (macro, line 283) `#define _log_event_full_errno_zerook(event, event_u, token, token_u, level, error, fmt, ...)`
  - `log_event_full_errno_zerook` (macro, line 294) `#define log_event_full_errno_zerook(event, token, ...)`
  - `_log_event_full_errno` (macro, line 297) `#define _log_event_full_errno(event, token, level, error, error_u, ...)`
  - `log_event_full_errno` (macro, line 306) `#define log_event_full_errno(event, token, level, error, ...)`
  - `log_event_full` (macro, line 309) `#define log_event_full(event, token, level, ...)`
  - `log_event_debug` (macro, line 311) `#define log_event_debug(event, token, ...)`
  - `log_event_info` (macro, line 313) `#define log_event_info(event, token, ...)`
  - `log_event_notice` (macro, line 314) `#define log_event_notice(event, token, ...)`
  - `log_event_warning` (macro, line 315) `#define log_event_warning(event, token, ...)`
  - `log_event_error` (macro, line 316) `#define log_event_error(event, token, ...)`
  - `log_event_debug_errno` (macro, line 317) `#define log_event_debug_errno(event, token, error, ...)`
  - `log_event_info_errno` (macro, line 319) `#define log_event_info_errno(event, token, error, ...)`
  - `log_event_notice_errno` (macro, line 320) `#define log_event_notice_errno(event, token, error, ...)`
  - `log_event_warning_errno` (macro, line 321) `#define log_event_warning_errno(event, token, error, ...)`
  - `log_event_error_errno` (macro, line 322) `#define log_event_error_errno(event, token, error, ...)`
  - `_log_event_trace_errno` (macro, line 323) `#define _log_event_trace_errno(event, event_u, ...)`
  - `log_event_trace_errno` (macro, line 332) `#define log_event_trace_errno(event, ...)`
  - `_log_event_trace` (macro, line 335) `#define _log_event_trace(event, event_u, ...)`
  - `log_event_trace` (macro, line 344) `#define log_event_trace(event, ...)`
  - `_log_event_result` (macro, line 347) `#define _log_event_result(event, token, result, result_u)`
  - `log_event_result` (macro, line 356) `#define log_event_result(event, token, result)`
  - `log_event_done` (macro, line 359) `#define log_event_done(event, token)`
  - `_log_event_final_set` (macro, line 365) `#define _log_event_final_set(event, token, token_u)`
  - `log_event_final_set` (macro, line 375) `#define log_event_final_set(event, token)`
  - `_log_event_truncated` (macro, line 378) `#define _log_event_truncated(event, token, token_u, what, format)`
  - `log_event_truncated` (macro, line 392) `#define log_event_truncated(event, token, what, format)`
  - `_log_event_line` (macro, line 395) `#define _log_event_line(event, event_u, line, ...)`
  - `log_event_line` (macro, line 406) `#define log_event_line(event, line, ...)`
  - `log_file_full_errno_zerook` (macro, line 411) `#define log_file_full_errno_zerook(...)`
  - `log_file_error` (macro, line 413) `#define log_file_error(file, line_nr, ...)`
  - `log_line_full_errno_zerook` (macro, line 416) `#define log_line_full_errno_zerook(...)`
  - `log_line_full_errno` (macro, line 419) `#define log_line_full_errno(line, level, error, ...)`
  - `log_line_full` (macro, line 422) `#define log_line_full(line, level, ...)`
  - `log_line_debug` (macro, line 424) `#define log_line_debug(line, ...)`
  - `log_line_info` (macro, line 426) `#define log_line_info(line, ...)`
  - `log_line_notice` (macro, line 427) `#define log_line_notice(line, ...)`
  - `log_line_warning` (macro, line 428) `#define log_line_warning(line, ...)`
  - `log_line_error` (macro, line 429) `#define log_line_error(line, ...)`
  - `log_line_debug_errno` (macro, line 430) `#define log_line_debug_errno(line, error, ...)`
  - `log_line_info_errno` (macro, line 432) `#define log_line_info_errno(line, error, ...)`
  - `log_line_notice_errno` (macro, line 433) `#define log_line_notice_errno(line, error, ...)`
  - `log_line_warning_errno` (macro, line 434) `#define log_line_warning_errno(line, error, ...)`
  - `log_line_error_errno` (macro, line 435) `#define log_line_error_errno(line, error, ...)`
  - `_log_line_invalid_token` (macro, line 436) `#define _log_line_invalid_token(line, key, type)`
  - `log_line_invalid_op` (macro, line 440) `#define log_line_invalid_op(line, key)`
  - `log_line_invalid_attr` (macro, line 442) `#define log_line_invalid_attr(line, key)`
  - `log_line_invalid_prefix` (macro, line 443) `#define log_line_invalid_prefix(line, key)`
  - `log_line_invalid_attr_format` (macro, line 444) `#define log_line_invalid_attr_format(line, key, attr, offset, hint)`
  - `log_line_invalid_value` (macro, line 449) `#define log_line_invalid_value(line, key, value, offset, hint)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/confidential-virt.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/memstream-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/sysctl-util.h`, `src/basic/syslog-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/conf-parser.h`, `src/shared/netif-naming-scheme.h`, `src/shared/udev-util.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`, `src/udev/udev-format.h`, `src/udev/udev-node.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-rules.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_rule_parse_value` (function, line 6) `int udev_rule_parse_value(char *str, char **ret_value, char **ret_endpos, bool *ret_is_case_insensitive);`
  - `udev_rules_parse_file` (function, line 8) `int udev_rules_parse_file(UdevRules *rules, const ConfFile *c, bool extra_checks, UdevRuleFile **ret);`
  - `udev_rule_file_get_issues` (function, line 9) `unsigned udev_rule_file_get_issues(UdevRuleFile *rule_file);`
  - `udev_rules_new` (function, line 10) `UdevRules* udev_rules_new(ResolveNameTiming resolve_name_timing);`
  - `udev_rules_load` (function, line 11) `int udev_rules_load(UdevRules **ret_rules, ResolveNameTiming resolve_name_timing, char * const *extra);`
  - `udev_rules_free` (function, line 12) `UdevRules* udev_rules_free(UdevRules *rules);`
  - `udev_rules_should_reload` (function, line 15) `bool udev_rules_should_reload(UdevRules *rules);`
  - `udev_rules_apply_to_event` (function, line 17) `int udev_rules_apply_to_event(UdevRules *rules, UdevEvent *event);`
  - `udev_rules_apply_static_dev_perms` (function, line 18) `int udev_rules_apply_static_dev_perms(UdevRules *rules);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 19) `DECLARE_STRING_TABLE_LOOKUP(resolve_name_timing, ResolveNameTiming);`
  - `udev_rules_free_and_replace` (macro, line 14) `#define udev_rules_free_and_replace(a, b)`
- Depends on: `src/udev/udev-def.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/fuzz-udev-rule-parse-value.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-rules.c`, `src/udev/udev-config.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`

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
  - `assert` (function, line 55) `assert(fd == spawn->fd_stdout || fd == spawn->fd_stderr);`
  - `log_device_full_errno` (function, line 74) `log_device_full_errno(spawn->device, ERRNO_IS_TRANSIENT(errno) ? LOG_DEBUG : LOG_WARNING, errno, "Failed to read %s of '%s', ignoring: %m", fd == spawn->fd_stdout ? "stdout" : "stderr", spawn->cmd);`
  - `log_device_warning_errno` (function, line 85) `log_device_warning_errno(spawn->device, r, "Failed to disable %s event source of '%s': %m", fd == spawn->fd_stdout ? "stdout" : "stderr", spawn->cmd);`
  - `log_device_warning` (function, line 97) `log_device_warning(spawn->device, "Truncating stdout of '%s' up to %zu byte.", spawn->cmd, spawn->result_size - 1);`
  - `STRV_FOREACH` (function, line 117) `STRV_FOREACH(q, v) log_device_debug(spawn->device, "'%s'(%s) '%s'", spawn->cmd, fd == spawn->fd_stdout ? "out" : "err", *q);`
  - `DEVICE_TRACE_POINT` (function, line 128) `DEVICE_TRACE_POINT(spawn_timeout, spawn->device, spawn->cmd);`
  - `log_device_error` (function, line 130) `log_device_error(spawn->device, "Spawned process '%s' ["PID_FMT"] timed out after %s, killing.", spawn->cmd, spawn->pidref.pid, FORMAT_TIMESPAN(spawn->timeout_usec, USEC_PER_SEC));`
  - `log_device_full` (function, line 157) `else log_device_full(spawn->device, spawn->accept_failure ? LOG_DEBUG : LOG_WARNING, "Process '%s' failed with exit code %i.", spawn->cmd, si->si_status);`
  - `sd_event_exit` (function, line 171) `sd_event_exit(sd_event_source_get_event(s), ret);`
  - `usec_add` (function, line 192) `usec_add(spawn->cmd_birth_usec, spawn->timeout_warn_usec), USEC_PER_SEC, on_spawn_timeout_warning, spawn);`
  - `sd_event_loop` (function, line 225) `return sd_event_loop(e);`
  - `log_device_debug` (function, line 247) `log_device_debug(event->dev, "Running in test mode, skipping execution of '%s'.", cmd);`
  - `free_and_replace` (function, line 293) `free_and_replace(argv[0], program);`
  - `_exit` (function, line 325) `_exit(EXIT_FAILURE);`
- Depends on: `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/exec-util.h`, `src/systemd/sd-event.h`, `src/udev/udev-builtin.h`, `src/udev/udev-event.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-worker.h`

## src/udev/udev-spawn.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_warn_timeout` (function, line 17) `static inline usec_t udev_warn_timeout(usec_t timeout_usec)`
  - `udev_event_spawn` (function, line 8) `int udev_event_spawn( UdevEvent *event, bool accept_failure, const char *cmd, char *result, size_t result_size, bool *ret_truncated);`
  - `udev_event_execute_run` (function, line 16) `void udev_event_execute_run(UdevEvent *event);`
  - `DIV_ROUND_UP` (function, line 21) `return DIV_ROUND_UP(timeout_usec, 3);`
  - `READ_END` (macro, line 5) `#define READ_END`
  - `WRITE_END` (macro, line 7) `#define WRITE_END`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-worker.c`

## src/udev/udev-trace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `STAP_PROBEV` (function, line 32) `STAP_PROBEV(udev, name, device_action_to_string(_a), _n, _p, _s __VA_OPT__(,) __VA_ARGS__);`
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
  - `assert` (function, line 19) `assert(link);`
  - `log_debug` (function, line 27) `log_debug("Received io.systemd.service.Reload()");`
  - `manager_reload` (function, line 29) `manager_reload(userdata, /* force= */ true);`
  - `sd_varlink_reply` (function, line 30) `return sd_varlink_reply(link, NULL);`
  - `manager_set_log_level` (function, line 48) `manager_set_log_level(userdata, level);`
  - `manager_set_trace` (function, line 68) `manager_set_trace(userdata, enable);`
  - `manager_set_children_max` (function, line 88) `manager_set_children_max(userdata, n);`
  - `manager_set_environment` (function, line 108) `manager_set_environment(userdata, v);`
  - `manager_revert` (function, line 123) `manager_revert(manager);`
  - `on_post` (function, line 148) `* on_post() -> event_queue_start(). */ if (manager->stop_exec_queue) (void) manager_reset_kill_workers_timer(manager);`
  - `_cleanup_` (function, line 165) `_unused_ _cleanup_(sd_varlink_flush_close_unrefp) sd_varlink *v = sd_varlink_ref(link);`
  - `manager_exit` (function, line 168) `manager_exit(userdata);`
  - `uevents` (function, line 185) `* after fully processing the pending uevents (including the synthetic ones we may create due to * inotify events). */ r = sd_varlink_server_attach_event(v, manager->event, EVENT_PRIORITY_VARLINK);`
  - `TAKE_FD` (function, line 197) `TAKE_FD(fd_close);`
  - `UDEV_VARLINK_ADDRESS` (macro, line 14) `#define UDEV_VARLINK_ADDRESS`
- Depends on: `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/varlink-io.systemd.Udev.h`, `src/shared/varlink-io.systemd.service.h`, `src/udev/udev-manager.h`, `src/udev/udev-varlink.h`

## src/udev/udev-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_start_varlink_server` (function, line 5) `int manager_start_varlink_server(Manager *manager, int fd);`
  - `udev_varlink_connect` (function, line 7) `int udev_varlink_connect(sd_varlink **ret, usec_t timeout);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-manager.c`, `src/udev/udev-varlink.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-util.c`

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
  - `assert` (function, line 45) `assert(ret);`
  - `xsprintf` (function, line 52) `xsprintf(path_wd, "%d", wd);`
  - `sd_device_new_from_device_id` (function, line 60) `return sd_device_new_from_device_id(ret, id);`
  - `log_warning_errno` (function, line 89) `log_warning_errno(r, "Found broken inotify watch, failed to read symlink %s, ignoring: %m", de->d_name);`
  - `log_warning` (function, line 107) `log_warning("Found broken inotify watch %s on %s (%s), broken symlink chain: %s → %s → %s", wd, strna(devnode), de->d_name, de->d_name, wd, id);`
  - `log_debug` (function, line 111) `log_debug("Found inotify watch %s on %s (%s).", wd, strna(devnode), de->d_name);`
  - `free` (function, line 113) `free(set_remove(pending_wds, wd));`
  - `TAKE_PTR` (function, line 121) `TAKE_PTR(wd);`
  - `log_device_debug` (function, line 168) `log_device_debug(dev, "device is closed, synthesising 'change' on %s", strna(syspath));`
  - `DEVICE_TRACE_POINT` (function, line 175) `DEVICE_TRACE_POINT(synthetic_change_event, dev);`
  - `sd_event_source_unref` (function, line 216) `sd_event_source_unref(set_remove(manager->synthesize_change_child_event_sources, s));`
  - `_exit` (function, line 249) `_exit(EXIT_SUCCESS);`
  - `log_debug_errno` (function, line 255) `log_debug_errno(r, "Failed to add child event source for "PID_FMT", ignoring: %m", pidref.pid);`
  - `log_error_errno` (function, line 309) `return log_error_errno(errno, "Failed to read inotify fd: %m");`
  - `FOREACH_INOTIFY_EVENT_WARN` (function, line 312) `FOREACH_INOTIFY_EVENT_WARN(e, buffer, l) (void) manager_process_inotify(manager, e);`
  - `rm_rf_safe` (function, line 326) `rm_rf_safe(old);`
  - `log_full_errno` (function, line 352) `log_full_errno(ERRNO_IS_NEG_DEVICE_ABSENT(r) ? LOG_DEBUG : LOG_WARNING, r, "Failed to create sd_device object from saved watch handle '%i', ignoring: %m", wd);`
  - `log_device_debug_errno` (function, line 447) `log_device_debug_errno(dev, r, "Failed to read '/run/udev/watch/%s': %m", wd_str);`
  - `sd_event_exit` (function, line 640) `return sd_event_exit(sd_event_source_get_event(s), 0);`
  - `sd_event_loop` (function, line 666) `return sd_event_loop(e);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/inotify-util.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/blockdev-util.h`, `src/shared/daemon-util.h`, `src/shared/reread-partition-table.h`, `src/shared/rm-rf.h`, `src/shared/udev-util.h`, `src/udev/udev-manager.h`, `src/udev/udev-trace.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-watch.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `udev_watch_dump` (function, line 5) `void udev_watch_dump(void);`
  - `manager_init_inotify` (function, line 7) `int manager_init_inotify(Manager *manager, int fd);`
  - `manager_start_inotify` (function, line 9) `int manager_start_inotify(Manager *manager);`
  - `manager_add_watch` (function, line 10) `int manager_add_watch(Manager *manager, sd_device *dev);`
  - `manager_remove_watch` (function, line 12) `int manager_remove_watch(Manager *manager, sd_device *dev);`
  - `udev_watch_begin` (function, line 13) `int udev_watch_begin(UdevWorker *worker, sd_device *dev);`
  - `udev_watch_end` (function, line 15) `int udev_watch_end(UdevWorker *worker, sd_device *dev);`
- Depends on: `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-manager.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`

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
  - `assert` (function, line 30) `assert(worker);`
  - `sd_event_unref` (function, line 31) `sd_event_unref(worker->event);`
  - `sd_netlink_unref` (function, line 33) `sd_netlink_unref(worker->rtnl);`
  - `sd_device_monitor_unref` (function, line 34) `sd_device_monitor_unref(worker->monitor);`
  - `hashmap_free` (function, line 35) `hashmap_free(worker->properties);`
  - `udev_rules_free` (function, line 36) `udev_rules_free(worker->rules);`
  - `log_device_debug_errno` (function, line 116) `log_device_debug_errno(dev, fd, "Failed to open '%s'%s: %m", whole_disk, ignore ? ", ignoring" : "");`
  - `log_device_warning_errno` (function, line 132) `log_device_warning_errno(dev, r, "Failed to send notification message to manager process: %m");`
  - `log_device_debug` (function, line 138) `log_device_debug(dev, "Successfully took flock(LOCK_SH) for %s, it will be released after the event has been processed.", whole_disk);`
  - `log_device_full_errno` (function, line 180) `log_device_full_errno(dev, ignore ? LOG_DEBUG : LOG_WARNING, fd, "Failed to open device node '%s'%s: %m", node, ignore ? ", ignoring" : "");`
  - `log_device_info` (function, line 189) `log_device_info(dev, "Successfully marked block device '%s' read-only.", node);`
  - `log_device_uevent` (function, line 199) `log_device_uevent(dev, "Processing device");`
  - `_cleanup_` (function, line 221) `_cleanup_(udev_event_unrefp) UdevEvent *udev_event = udev_event_new(dev, worker, EVENT_UDEV_WORKER);`
  - `udev_event_execute_run` (function, line 233) `udev_event_execute_run(udev_event);`
  - `log_set_max_level` (function, line 307) `log_set_max_level(worker->config.log_level);`
  - `DEVICE_TRACE_POINT` (function, line 318) `DEVICE_TRACE_POINT(worker_spawned, dev, getpid_cached());`
- Depends on: `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/process-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`, `src/udev/udev-error.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udev-spawn.h`, `src/udev/udev-trace.h`, `src/udev/udev-watch.h`, `src/udev/udev-worker.h`

## src/udev/udev-worker.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `UdevWorker` (struct, line 10)
  - `udev_worker_done` (function, line 22) `void udev_worker_done(UdevWorker *worker);`
  - `udev_worker_main` (function, line 24) `int udev_worker_main(UdevWorker *worker, sd_device *dev);`
  - `udev_get_whole_disk` (function, line 25) `int udev_get_whole_disk(sd_device *dev, sd_device **ret_device, const char **ret_devname);`
  - `DEFAULT_WORKER_TIMEOUT_USEC` (macro, line 6) `#define DEFAULT_WORKER_TIMEOUT_USEC`
  - `MIN_WORKER_TIMEOUT_USEC` (macro, line 8) `#define MIN_WORKER_TIMEOUT_USEC`
- Depends on: `src/udev/udev-config.h`, `src/udev/udev-forward.h`
- Imported by: `src/udev/udev-config.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`

## src/udev/udevadm-cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 20) `static int help(void)`
  - `parse_argv` (function, line 44) `static int parse_argv(int argc, char *argv[])`
  - `verb_cat_main` (function, line 94) `int verb_cat_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 18) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `printf` (function, line 28) `printf("%s cat [OPTIONS] [FILE...]\n" "\n%sShow udev rules files.%s\n\n" " -h --help Show this help\n" " -V --version Show package version\n" " --root=PATH Operate on an alternate filesystem root\n" "`
  - `assert` (function, line 61) `assert(argc >= 0);`
  - `print_version` (function, line 70) `return print_version();`
  - `assert_not_reached` (function, line 84) `default: assert_not_reached();`
  - `CLEANUP_ARRAY` (function, line 107) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `cat_files_full` (function, line 115) `return cat_files_full(/* file= */ NULL, files, n_files, arg_cat_flags);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 33) `STATIC_DESTRUCTOR_REGISTER(arg_env, strv_freep);`
  - `printf` (function, line 50) `printf("%s control OPTION\n\n" "Control the udev daemon.\n\n" " -h --help Show this help\n" " -V --version Show package version\n" " -e --exit Instruct the daemon to cleanup and exit\n" " -l --log-lev`
  - `assert` (function, line 101) `assert(argc >= 0);`
  - `print_version` (function, line 176) `return print_version();`
  - `assert_not_reached` (function, line 183) `default: assert_not_reached();`
  - `log_debug_errno` (function, line 269) `log_debug_errno(r, "Failed to connect to udev via varlink, falling back to use legacy control socket, ignoring: %m");`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 286) `SD_JSON_BUILD_PAIR_INTEGER("level", arg_log_level));`
  - `SD_JSON_BUILD_PAIR_STRV` (function, line 306) `SD_JSON_BUILD_PAIR_STRV("assignments", arg_env));`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 313) `SD_JSON_BUILD_PAIR_UNSIGNED("number", arg_max_children));`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 326) `SD_JSON_BUILD_PAIR_BOOLEAN("enable", arg_trace));`
  - `log_info` (function, line 338) `log_info("Running in chroot, ignoring request.");`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/creds-util.h`, `src/shared/parse-argument.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-varlink.h`, `src/udev/udevadm.h`

## src/udev/udevadm-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 15) `static int help(void)`
  - `parse_argv` (function, line 32) `static int parse_argv(int argc, char *argv[])`
  - `verb_hwdb_main` (function, line 80) `int verb_hwdb_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `printf` (function, line 17) `printf("%s hwdb [OPTIONS]\n\n" " -h --help Print this message\n" " -V --version Print version of the program\n" " -u --update Update the hardware database\n" " -s --strict When updating, return non-ze`
  - `print_version` (function, line 69) `return print_version();`
  - `assert_not_reached` (function, line 74) `default: assert_not_reached();`
  - `log_notice` (function, line 91) `log_notice("udevadm hwdb is deprecated. Use systemd-hwdb instead.");`
- Depends on: `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/hwdb-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-info.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `SysAttr` (struct, line 118)
  - `ActionType` (enum, line 36)
  - `QueryType` (enum, line 45)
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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 77) `STATIC_DESTRUCTOR_REGISTER(arg_properties, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 101) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(query_type, QueryType);`
  - `assert` (function, line 105) `assert(name);`
  - `STR_IN_SET` (function, line 108) `return STR_IN_SET(name, "uevent", "dev", "modalias", "resource", "driver", "subsystem", "module");`
  - `strcmp` (function, line 126) `return strcmp(a->name, b->name);`
  - `printf` (function, line 143) `printf(" looking at %sdevice '%s':\n", is_parent ? "parent " : "", strempty(value));`
  - `typesafe_qsort` (function, line 190) `typesafe_qsort(sysattrs, n_items, sysattr_compare);`
  - `sd_json_variant_dump` (function, line 304) `return sd_json_variant_dump(v, arg_json_format_flags, stdout, NULL);`
  - `assert_se` (function, line 355) `assert_se(sd_device_get_devpath(device, &str) >= 0);`
  - `puts` (function, line 753) `puts("");`
  - `assert_not_reached` (function, line 796) `default: assert_not_reached();`
  - `log_warning` (function, line 910) `log_warning("Eliding tree below '%s', too deep.", strna(parent_path));`
  - `log_info` (function, line 996) `log_info("No items.");`
  - `log_error_errno` (function, line 1107) `else return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unknown query type '%s'", optarg);`
  - `print_version` (function, line 1158) `return print_version();`
  - `pager_open` (function, line 1290) `pager_open(arg_pager_flags);`
  - `RET_GATHER` (function, line 1311) `RET_GATHER(ret, r);`
  - `sd_device_unref` (function, line 1326) `sd_device_unref(device);`
  - `TREE_DEPTH_MAX` (macro, line 92) `#define TREE_DEPTH_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/sort-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/udev-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 30) `STATIC_DESTRUCTOR_REGISTER(arg_devices, strv_freep);`
  - `printf` (function, line 42) `printf("%s [OPTIONS...] COMMAND\n" "%s [OPTIONS...] --print\n" "\n%sLock a block device and run a command.%s\n\n" " -h --help Print this message\n" " -V --version Print version of the program\n" " -d `
  - `assert` (function, line 75) `assert(argc >= 0);`
  - `print_version` (function, line 90) `return print_version();`
  - `path_simplify` (function, line 100) `path_simplify(s);`
  - `strv_uniq` (function, line 105) `strv_uniq(*l);`
  - `assert_not_reached` (function, line 122) `default: assert_not_reached();`
  - `log_debug` (function, line 164) `log_debug("Device %u:%u already listed for locking, ignoring.", major(devt), minor(devt));`
  - `typesafe_qsort` (function, line 174) `typesafe_qsort(*devnos, *n_devnos, devt_compare_func);`
  - `log_info` (function, line 208) `log_info("Device '%s' is currently locked, waiting%s", path, glyph(GLYPH_ELLIPSIS));`
  - `TAKE_FD` (function, line 227) `return TAKE_FD(fd);`
  - `execvp` (function, line 302) `execvp(arg_cmdline[0], arg_cmdline);`
  - `log_open` (function, line 304) `log_open();`
  - `log_error_errno` (function, line 305) `log_error_errno(errno, "Failed to execute %s: %m", arg_cmdline[0]);`
  - `_exit` (function, line 306) `_exit(EXIT_FAILURE);`
  - `pidref_wait_for_terminate_and_check` (function, line 308) `return pidref_wait_for_terminate_and_check(arg_cmdline[0], &pidref, 0);`
- Depends on: `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/lock-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/sort-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/fdset.h`, `src/shared/pretty-print.h`, `src/udev/udevadm.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 26) `STATIC_DESTRUCTOR_REGISTER(arg_tag_filter, set_freep);`
  - `assert` (function, line 35) `assert(device);`
  - `assert_se` (function, line 42) `assert_se(clock_gettime(CLOCK_MONOTONIC, &ts) == 0);`
  - `printf` (function, line 44) `printf("%-6s[%"PRI_TIME".%06"PRI_NSEC"] %-8s %s (%s)\n", group == MONITOR_GROUP_UDEV ? "UDEV" : "KERNEL", ts.tv_sec, (nsec_t)ts.tv_nsec/1000, strna(device_action_to_string(action)), devpath, subsystem`
  - `FOREACH_DEVICE_PROPERTY` (function, line 52) `FOREACH_DEVICE_PROPERTY(device, key, value) printf("%s=%s\n", key, value);`
  - `fflush` (function, line 57) `fflush(stdout);`
  - `TAKE_PTR` (function, line 161) `TAKE_PTR(subsystem);`
  - `print_version` (function, line 173) `return print_version();`
  - `assert_not_reached` (function, line 178) `default: assert_not_reached();`
  - `log_info` (function, line 200) `log_info("Running in chroot, ignoring request.");`
  - `setlinebuf` (function, line 205) `setlinebuf(stdout);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/udev/udevadm.h`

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
  - `printf` (function, line 31) `printf("%s settle [OPTIONS]\n\n" "Wait for pending udev events.\n\n" " -h --help Show this help\n" " -V --version Show package version\n" " -t --timeout=SEC Maximum time to wait for events\n" " -E --e`
  - `print_version` (function, line 70) `return print_version();`
  - `log_info_errno` (function, line 76) `return log_info_errno(SYNTHETIC_ERRNO(EINVAL), "Option -%c no longer supported.", c);`
  - `assert_not_reached` (function, line 81) `default: assert_not_reached();`
  - `log_debug_errno` (function, line 97) `log_debug_errno(r, "Failed to determine unit we run in, ignoring: %m");`
  - `log_struct` (function, line 149) `log_struct(LOG_NOTICE, LOG_MESSAGE("systemd-udev-settle.service is deprecated. Please fix %s not to pull it in.", t), LOG_ITEM("OFFENDING_UNITS=%s", t), LOG_MESSAGE_ID(SD_MESSAGE_SYSTEMD_UDEV_SETTLE_D`
  - `assert` (function, line 179) `assert(s);`
  - `log_info` (function, line 196) `log_info("Running in chroot, ignoring request.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/bus-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-login.h`, `src/systemd/sd-messages.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-test-builtin.c
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 16) `static int help(void)`
  - `parse_argv` (function, line 30) `static int parse_argv(int argc, char *argv[])`
  - `verb_builtin_main` (function, line 65) `int verb_builtin_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `printf` (function, line 18) `printf("%s test-builtin [OPTIONS] COMMAND DEVPATH\n\n" "Test a built-in command.\n\n" " -h --help Print this message\n" " -V --version Print version of the program\n" " -a --action=ACTION|help Set act`
  - `udev_builtin_list` (function, line 25) `udev_builtin_list();`
  - `print_version` (function, line 49) `return print_version();`
  - `assert_not_reached` (function, line 54) `default: assert_not_reached();`
  - `log_set_max_level` (function, line 71) `log_set_max_level(LOG_DEBUG);`
  - `log_setup` (function, line 73) `log_setup();`
  - `udev_builtin_init` (function, line 78) `udev_builtin_init();`
- Depends on: `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/udev/udev-builtin.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-test.c
- Layer: testing
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `help` (function, line 34) `static int help(void)`
  - `parse_argv` (function, line 50) `static int parse_argv(int argc, char *argv[])`
  - `maybe_insert_empty_line` (function, line 117) `static void maybe_insert_empty_line(void)`
  - `verb_test_main` (function, line 131) `int verb_test_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 32) `STATIC_DESTRUCTOR_REGISTER(arg_extra_rules_dir, strv_freep);`
  - `printf` (function, line 36) `printf("%s test [OPTIONS] DEVPATH\n\n" "Test an event run.\n\n" " -h --help Show this help\n" " -V --version Show package version\n" " -a --action=ACTION|help Set action string\n" " -N --resolve-names`
  - `print_version` (function, line 102) `return print_version();`
  - `assert_not_reached` (function, line 107) `default: assert_not_reached();`
  - `fputs` (function, line 128) `fputs("\n", stderr);`
  - `log_set_max_level` (function, line 138) `log_set_max_level(LOG_DEBUG);`
  - `log_setup` (function, line 140) `log_setup();`
  - `log_info` (function, line 145) `log_info("This program is for debugging only, it does not run any program\n" "specified by a RUN key. It may show incorrect results, because\n" "some values may be different, or not available at a sim`
  - `assert_se` (function, line 149) `assert_se(sigprocmask(SIG_SETMASK, NULL, &sigmask_orig) >= 0);`
  - `udev_builtin_init` (function, line 154) `udev_builtin_init();`
  - `device_seal` (function, line 170) `device_seal(dev);`
  - `udev_event_execute_rules` (function, line 182) `udev_event_execute_rules(event, rules);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/signal.h`, `src/libsystemd/sd-device/device-private.h`, `src/shared/parse-argument.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/udev/udev-builtin.h`, `src/udev/udev-dump.h`, `src/udev/udev-event.h`, `src/udev/udev-rules.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 53) `STATIC_DESTRUCTOR_REGISTER(arg_devices, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 71) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(scan_type, ScanType);`
  - `assert` (function, line 81) `assert(e);`
  - `log_debug_errno` (function, line 90) `log_debug_errno(r, "Failed to get syspath of enumerated devices, ignoring: %m");`
  - `log_device_full_errno` (function, line 131) `log_device_full_errno(d, level, r, "Failed to write '%s' to '%s/uevent'%s: %m", action_str, syspath, ignore ? ", ignoring" : "");`
  - `log_device_debug` (function, line 142) `log_device_debug(d, "Triggered device with action '%s'.", action_str);`
  - `log_device_debug_errno` (function, line 171) `log_device_debug_errno(dev, r, "Got uevent without UUID, ignoring: %m");`
  - `printf` (function, line 187) `else printf("settle %s\n", syspath);`
  - `print_version` (function, line 517) `return print_version();`
  - `assert_not_reached` (function, line 524) `default: assert_not_reached();`
  - `log_info` (function, line 545) `log_info("Running in chroot, ignoring request.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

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
  - `log_debug_errno` (function, line 43) `log_debug_errno(r, "Failed to open connection to systemd, using unit name as syspath: %m");`
  - `sd_device_new_from_path` (function, line 49) `return sd_device_new_from_path(ret, path);`
  - `sd_device_new_from_syspath` (function, line 68) `return sd_device_new_from_syspath(ret, syspath);`
  - `assert` (function, line 73) `assert(id);`
  - `free_and_replace` (function, line 173) `free_and_replace(*key, k);`
  - `log_full_errno` (function, line 190) `log_full_errno(ignore ? LOG_DEBUG : LOG_ERR, r, "Failed to connect to udev daemon%s: %m", ignore ? ", ignoring" : "");`
  - `log_warning_errno` (function, line 253) `log_warning_errno(r, "File '%s%s' is a mask, ignoring.", empty_to_root(root), skip_leading_slash(path));`
  - `TAKE_PTR` (function, line 263) `TAKE_PTR(c);`
  - `CLEANUP_ARRAY` (function, line 304) `CLEANUP_ARRAY(f, n, conf_file_free_many);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`, `src/udev/udev-ctrl.h`, `src/udev/udev-rules.h`, `src/udev/udev-varlink.h`, `src/udev/udevadm-util.h`

## src/udev/udevadm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `find_device` (function, line 8) `int find_device(const char *id, const char *prefix, sd_device **ret);`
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
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 49) `static int parse_argv(int argc, char *argv[])`
  - `verify_rules_file` (function, line 103) `static int verify_rules_file(UdevRules *rules, const ConfFile *c)`
  - `verify_rules` (function, line 127) `static int verify_rules(UdevRules *rules, ConfFile * const *files, size_t n_files)`
  - `FOREACH_ARRAY` (function, line 134) `FOREACH_ARRAY(i, files, n_files)`
  - `verb_verify_main` (function, line 158) `int verb_verify_main(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 22) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `printf` (function, line 32) `printf("%s verify [OPTIONS] [FILE...]\n" "\n%sVerify udev rules files.%s\n\n" " -h --help Show this help\n" " -V --version Show package version\n" " -N --resolve-names=early|late|never When to resolve`
  - `assert` (function, line 67) `assert(argc >= 0);`
  - `print_version` (function, line 76) `return print_version();`
  - `assert_not_reached` (function, line 97) `default: assert_not_reached();`
  - `RET_GATHER` (function, line 141) `RET_GATHER(ret, r);`
  - `CLEANUP_ARRAY` (function, line 173) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/udev/udev-rules.h`, `src/udev/udevadm-util.h`, `src/udev/udevadm.h`

## src/udev/udevadm-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `WaitUntil` (enum, line 24)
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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 36) `STATIC_DESTRUCTOR_REGISTER(arg_devices, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 44) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(wait_until, WaitUntil);`
  - `assert` (function, line 50) `assert(path);`
  - `log_device_warning_errno` (function, line 136) `log_device_warning_errno(device, r, "Failed to get sysname of received device, ignoring: %m");`
  - `log_warning_errno` (function, line 148) `log_warning_errno(r, "Failed to extract filename from \"%s\", ignoring: %m", *p);`
  - `FOREACH_DEVICE_DEVLINK` (function, line 167) `FOREACH_DEVICE_DEVLINK(device, link) if (path_strv_contains(arg_devices, link)) return check_and_exit(sd_device_monitor_get_event(monitor));`
  - `sd_event_source_set_floating` (function, line 222) `return sd_event_source_set_floating(s, true);`
  - `log_debug` (function, line 265) `log_debug("All requested devices popped up without receiving kernel uevents.");`
  - `sd_event_exit` (function, line 266) `return sd_event_exit(e, 0);`
  - `event_reset_time_relative` (function, line 277) `return event_reset_time_relative(e, s, CLOCK_BOOTTIME, 250 * USEC_PER_MSEC, 0, on_periodic_timer, NULL, 0, "periodic-timer-event-source", false);`
  - `printf` (function, line 300) `printf("%s wait [OPTIONS] DEVICE [DEVICE…]\n\n" "Wait for devices or device symlinks being created.\n\n" " -h --help Print this message\n" " -V --version Print version of the program\n" " -t --timeout`
  - `print_version` (function, line 356) `return print_version();`
  - `assert_not_reached` (function, line 363) `default: assert_not_reached();`
  - `path_simplify` (function, line 389) `path_simplify(*p);`
- Depends on: `src/basic/fs-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-event.h`, `src/udev/udevadm.h`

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
  - `printf` (function, line 37) `printf("%s [--help] [--version] [--debug] COMMAND [COMMAND OPTIONS]\n\n" "Send control commands or test the device manager.\n\n" "Commands:\n", program_invocation_short_name);`
  - `FOREACH_ELEMENT` (function, line 42) `FOREACH_ELEMENT(desc, short_descriptions) printf(" %-12s %s\n", (*desc)[0], (*desc)[1]);`
  - `assert` (function, line 58) `assert(argc >= 0);`
  - `log_set_max_level` (function, line 69) `log_set_max_level(LOG_DEBUG);`
  - `assert_not_reached` (function, line 80) `default: assert_not_reached();`
  - `puts` (function, line 90) `puts(PROJECT_VERSION_STR);`
  - `dispatch_verb` (function, line 120) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 131) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 143) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/shared/verbs.h`, `src/udev/udevadm.h`, `src/udev/udevd.h`

## src/udev/udevadm.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `verb_cat_main` (function, line 5) `int verb_cat_main(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `print_version` (function, line 18) `int print_version(void);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/udevadm-cat.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-hwdb.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-verify.c`, `src/udev/udevadm-wait.c`, `src/udev/udevadm.c`

## src/udev/udevd.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `run_udevd` (function, line 27) `int run_udevd(int argc, char *argv[])`
  - `log_setup` (function, line 31) `log_setup();`
  - `umask` (function, line 47) `umask(022);`
  - `log_info` (function, line 69) `log_info("Starting systemd-udevd version " GIT_VERSION);`
  - `terminal_detach_session` (function, line 87) `terminal_detach_session();`
  - `manager_main` (function, line 89) `return manager_main(manager);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/terminal-util.h`, `src/shared/acl-util.h`, `src/shared/blkid-util.h`, `src/shared/label-util.h`, `src/shared/libmount-util.h`, `src/shared/module-util.h`, `src/shared/tpm2-util.h`, `src/udev/udev-config.h`, `src/udev/udev-manager.h`, `src/udev/udevd.h`

## src/udev/udevd.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `run_udevd` (function, line 3) `int run_udevd(int argc, char *argv[]);`
- Imported by: `src/udev/udevadm.c`, `src/udev/udevd.c`
