# Subsystem: libudev

## src/libudev/libudev-device-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `udev_device` (struct, line 8)

## src/libudev/libudev-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_device` (struct, line 30)
  - `udev_device_get_seqnum` (function, line 65) `_public_ unsigned long long udev_device_get_seqnum(struct udev_device *udev_device)`
  - `udev_device_get_devnum` (function, line 84) `_public_ dev_t udev_device_get_devnum(struct udev_device *udev_device)`
  - `udev_device_get_driver` (function, line 107) `_public_ const char* udev_device_get_driver(struct udev_device *udev_device)`
  - `udev_device_get_devtype` (function, line 128) `_public_ const char* udev_device_get_devtype(struct udev_device *udev_device)`
  - `udev_device_get_subsystem` (function, line 152) `_public_ const char* udev_device_get_subsystem(struct udev_device *udev_device)`
  - `udev_device_get_property_value` (function, line 174) `_public_ const char* udev_device_get_property_value(struct udev_device *udev_device, const char *...`
  - `udev_device_new` (function, line 186) `struct udev_device* udev_device_new(struct udev *udev, sd_device *device)`
  - `udev_device_new_from_syspath` (function, line 241) `_public_ struct udev_device* udev_device_new_from_syspath(struct udev *udev, const char *syspath)`
  - `udev_device_new_from_devnum` (function, line 268) `_public_ struct udev_device* udev_device_new_from_devnum(struct udev *udev, char type, dev_t devnum)`
  - `udev_device_new_from_device_id` (function, line 297) `_public_ struct udev_device* udev_device_new_from_device_id(struct udev *udev, const char *id)`
  - `udev_device_new_from_subsystem_sysname` (function, line 323) `_public_ struct udev_device* udev_device_new_from_subsystem_sysname(struct udev *udev, const char...`
  - `udev_device_new_from_environment` (function, line 348) `_public_ struct udev_device* udev_device_new_from_environment(struct udev *udev)`
  - `device_new_from_parent` (function, line 358) `static struct udev_device* device_new_from_parent(struct udev_device *child)`
  - `udev_device_get_parent` (function, line 390) `_public_ struct udev_device* udev_device_get_parent(struct udev_device *udev_device)`
  - `udev_device_get_parent_with_subsystem_devtype` (function, line 423) `_public_ struct udev_device* udev_device_get_parent_with_subsystem_devtype(
                struc...`
  - `udev_device_get_udev` (function, line 458) `_public_ struct udev* udev_device_get_udev(struct udev_device *udev_device)`
  - `udev_device_free` (function, line 463) `static struct udev_device* udev_device_free(struct udev_device *udev_device)`
  - `udev_device_get_devpath` (function, line 508) `_public_ const char* udev_device_get_devpath(struct udev_device *udev_device)`
  - `udev_device_get_syspath` (function, line 530) `_public_ const char* udev_device_get_syspath(struct udev_device *udev_device)`
  - `udev_device_get_sysname` (function, line 551) `_public_ const char* udev_device_get_sysname(struct udev_device *udev_device)`
  - `udev_device_get_sysnum` (function, line 572) `_public_ const char* udev_device_get_sysnum(struct udev_device *udev_device)`
  - `udev_device_get_devnode` (function, line 596) `_public_ const char* udev_device_get_devnode(struct udev_device *udev_device)`
  - `udev_list_entry_get_next` (function, line 615) `* udev_list_entry_get_next(), which returns #NULL if no more entries exist.
 * The devlink path c...`
  - `udev_list_entry_get_name` (function, line 647) `* can be retrieved from the list entry by udev_list_entry_get_name(),
 * the property value by ud...`
  - `udev_device_get_action` (function, line 680) `_public_ const char* udev_device_get_action(struct udev_device *udev_device)`
  - `udev_device_get_usec_since_initialized` (function, line 703) `_public_ unsigned long long int udev_device_get_usec_since_initialized(struct udev_device *udev_d...`
  - `udev_device_get_sysattr_value` (function, line 726) `_public_ const char* udev_device_get_sysattr_value(struct udev_device *udev_device, const char *s...`
  - `udev_device_set_sysattr_value` (function, line 749) `_public_ int udev_device_set_sysattr_value(struct udev_device *udev_device, const char *sysattr, ...`
  - `udev_device_get_sysattr_list_entry` (function, line 771) `_public_ struct udev_list_entry* udev_device_get_sysattr_list_entry(struct udev_device *udev_device)`
  - `udev_device_get_is_initialized` (function, line 800) `_public_ int udev_device_get_is_initialized(struct udev_device *udev_device)`
  - `udev_device_get_current_tags_list_entry` (function, line 840) `_public_ struct udev_list_entry* udev_device_get_current_tags_list_entry(struct udev_device *udev...`
  - `udev_device_has_tag` (function, line 868) `_public_ int udev_device_has_tag(struct udev_device *udev_device, const char *tag)`
  - `udev_device_has_current_tag` (function, line 873) `_public_ int udev_device_has_current_tag(struct udev_device *udev_device, const char *tag)`
  - `udev_device_get_sd_device` (function, line 879) `sd_device* udev_device_get_sd_device(struct udev_device *udev_device)`

## src/libudev/libudev-enumerate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_enumerate` (struct, line 25)
  - `udev_enumerate_new` (function, line 42) `_public_ struct udev_enumerate* udev_enumerate_new(struct udev *udev)`
  - `udev_enumerate_free` (function, line 73) `static struct udev_enumerate* udev_enumerate_free(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_get_udev` (function, line 110) `_public_ struct udev* udev_enumerate_get_udev(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_get_list_entry` (function, line 124) `_public_ struct udev_list_entry* udev_enumerate_get_list_entry(struct udev_enumerate *udev_enumer...`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 133) `FOREACH_DEVICE_AND_SUBSYSTEM(udev_enumerate->enumerator, device)`
  - `udev_enumerate_add_match_subsystem` (function, line 165) `_public_ int udev_enumerate_add_match_subsystem(struct udev_enumerate *udev_enumerate, const char...`
  - `udev_enumerate_add_nomatch_subsystem` (function, line 190) `_public_ int udev_enumerate_add_nomatch_subsystem(struct udev_enumerate *udev_enumerate, const ch...`
  - `udev_enumerate_add_match_sysattr` (function, line 216) `_public_ int udev_enumerate_add_match_sysattr(struct udev_enumerate *udev_enumerate, const char *...`
  - `udev_enumerate_add_nomatch_sysattr` (function, line 242) `_public_ int udev_enumerate_add_nomatch_sysattr(struct udev_enumerate *udev_enumerate, const char...`
  - `udev_enumerate_add_match_property` (function, line 268) `_public_ int udev_enumerate_add_match_property(struct udev_enumerate *udev_enumerate, const char ...`
  - `udev_enumerate_add_match_tag` (function, line 293) `_public_ int udev_enumerate_add_match_tag(struct udev_enumerate *udev_enumerate, const char *tag)`
  - `udev_enumerate_add_match_parent` (function, line 319) `_public_ int udev_enumerate_add_match_parent(struct udev_enumerate *udev_enumerate, struct udev_d...`
  - `udev_enumerate_add_match_is_initialized` (function, line 353) `_public_ int udev_enumerate_add_match_is_initialized(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_add_match_sysname` (function, line 375) `_public_ int udev_enumerate_add_match_sysname(struct udev_enumerate *udev_enumerate, const char *...`
  - `udev_enumerate_add_syspath` (function, line 400) `_public_ int udev_enumerate_add_syspath(struct udev_enumerate *udev_enumerate, const char *syspath)`
  - `udev_enumerate_scan_devices` (function, line 430) `_public_ int udev_enumerate_scan_devices(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_scan_subsystems` (function, line 444) `_public_ int udev_enumerate_scan_subsystems(struct udev_enumerate *udev_enumerate)`

## src/libudev/libudev-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_hwdb` (struct, line 21)
  - `udev_hwdb_new` (function, line 35) `_public_ struct udev_hwdb* udev_hwdb_new(struct udev *udev)`
  - `udev_hwdb_free` (function, line 61) `static struct udev_hwdb* udev_hwdb_free(struct udev_hwdb *hwdb)`
  - `udev_hwdb_get_properties_list_entry` (function, line 103) `_public_ struct udev_list_entry* udev_hwdb_get_properties_list_entry(struct udev_hwdb *hwdb, cons...`

## src/libudev/libudev-list-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `udev_list` (struct, line 8)

## src/libudev/libudev-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_list_entry` (struct, line 22)
  - `udev_list` (struct, line 30)
  - `udev_list_entry_free` (function, line 36) `static struct udev_list_entry* udev_list_entry_free(struct udev_list_entry *entry)`
  - `udev_list_new` (function, line 61) `struct udev_list* udev_list_new(bool unique)`
  - `udev_list_entry_add` (function, line 75) `struct udev_list_entry* udev_list_entry_add(struct udev_list *list, const char *name, const char ...`
  - `udev_list_cleanup` (function, line 106) `void udev_list_cleanup(struct udev_list *list)`
  - `udev_list_free` (function, line 118) `struct udev_list* udev_list_free(struct udev_list *list)`
  - `udev_list_get_entry` (function, line 128) `struct udev_list_entry* udev_list_get_entry(struct udev_list *list)`
  - `udev_list_entry_get_next` (function, line 167) `_public_ struct udev_list_entry* udev_list_entry_get_next(struct udev_list_entry *list_entry)`
  - `udev_list_entry_get_by_name` (function, line 184) `_public_ struct udev_list_entry* udev_list_entry_get_by_name(struct udev_list_entry *list_entry, ...`
  - `udev_list_entry_get_name` (function, line 200) `_public_ const char* udev_list_entry_get_name(struct udev_list_entry *list_entry)`
  - `udev_list_entry_get_value` (function, line 214) `_public_ const char* udev_list_entry_get_value(struct udev_list_entry *list_entry)`

## src/libudev/libudev-monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_monitor` (struct, line 27)
  - `monitor_netlink_group_from_string` (function, line 32) `static MonitorNetlinkGroup monitor_netlink_group_from_string(const char *name)`
  - `udev_monitor_new_from_netlink` (function, line 65) `_public_ struct udev_monitor* udev_monitor_new_from_netlink(struct udev *udev, const char *name)`
  - `udev_monitor_filter_update` (function, line 101) `_public_ int udev_monitor_filter_update(struct udev_monitor *udev_monitor)`
  - `udev_monitor_enable_receiving` (function, line 115) `_public_ int udev_monitor_enable_receiving(struct udev_monitor *udev_monitor)`
  - `udev_monitor_set_receive_buffer_size` (function, line 129) `_public_ int udev_monitor_set_receive_buffer_size(struct udev_monitor *udev_monitor, int size)`
  - `udev_monitor_free` (function, line 134) `static struct udev_monitor* udev_monitor_free(struct udev_monitor *udev_monitor)`
  - `udev_monitor_get_udev` (function, line 171) `_public_ struct udev* udev_monitor_get_udev(struct udev_monitor *udev_monitor)`
  - `udev_monitor_get_fd` (function, line 185) `_public_ int udev_monitor_get_fd(struct udev_monitor *udev_monitor)`
  - `udev_monitor_receive_sd_device` (function, line 190) `static int udev_monitor_receive_sd_device(struct udev_monitor *udev_monitor, sd_device **ret)`
  - `udev_monitor_get_fd` (function, line 229) `* the file descriptor returned by udev_monitor_get_fd() should to be used to
 * wake up when new ...`
  - `udev_monitor_filter_add_match_subsystem_devtype` (function, line 264) `_public_ int udev_monitor_filter_add_match_subsystem_devtype(struct udev_monitor *udev_monitor, c...`
  - `udev_monitor_filter_add_match_tag` (function, line 285) `_public_ int udev_monitor_filter_add_match_tag(struct udev_monitor *udev_monitor, const char *tag)`
  - `udev_monitor_filter_remove` (function, line 302) `_public_ int udev_monitor_filter_remove(struct udev_monitor *udev_monitor)`

## src/libudev/libudev-queue.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_queue` (struct, line 28)
  - `udev_queue_new` (function, line 43) `_public_ struct udev_queue* udev_queue_new(struct udev *udev)`
  - `udev_queue_free` (function, line 58) `static struct udev_queue* udev_queue_free(struct udev_queue *udev_queue)`
  - `udev_queue_is_empty` (function, line 65) `static int udev_queue_is_empty(void)`
  - `udev_queue_get_udev` (function, line 99) `_public_ struct udev* udev_queue_get_udev(struct udev_queue *udev_queue)`
  - `udev_queue_get_kernel_seqnum` (function, line 113) `_public_ unsigned long long int udev_queue_get_kernel_seqnum(struct udev_queue *udev_queue)`
  - `udev_queue_get_udev_seqnum` (function, line 125) `_public_ unsigned long long int udev_queue_get_udev_seqnum(struct udev_queue *udev_queue)`
  - `udev_queue_get_udev_is_active` (function, line 137) `_public_ int udev_queue_get_udev_is_active(struct udev_queue *udev_queue)`
  - `udev_queue_get_queue_is_empty` (function, line 149) `_public_ int udev_queue_get_queue_is_empty(struct udev_queue *udev_queue)`
  - `udev_queue_get_seqnum_sequence_is_finished` (function, line 163) `_public_ int udev_queue_get_seqnum_sequence_is_finished(
                struct udev_queue *udev_...`
  - `udev_queue_get_seqnum_is_finished` (function, line 180) `_public_ int udev_queue_get_seqnum_is_finished(struct udev_queue *udev_queue, unsigned long long ...`
  - `udev_queue_get_queued_list_entry` (function, line 192) `_public_ struct udev_list_entry* udev_queue_get_queued_list_entry(struct udev_queue *udev_queue)`
  - `udev_queue_get_fd` (function, line 202) `_public_ int udev_queue_get_fd(struct udev_queue *udev_queue)`
  - `udev_queue_flush` (function, line 226) `_public_ int udev_queue_flush(struct udev_queue *udev_queue)`

## src/libudev/libudev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_util_encode_string` (function, line 27) `_public_ int udev_util_encode_string(const char *str, char *str_enc, size_t len)`

## src/libudev/libudev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libudev/libudev.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev` (struct, line 21)
  - `udev_get_userdata` (function, line 35) `_public_ void* udev_get_userdata(struct udev *udev)`
  - `udev_set_userdata` (function, line 48) `_public_ void udev_set_userdata(struct udev *udev, void *userdata)`
  - `udev_new` (function, line 65) `_public_ struct udev* udev_new(void)`
  - `udev_unref` (function, line 98) `_public_ struct udev* udev_unref(struct udev *udev)`
  - `udev_set_log_fn` (function, line 121) `_public_ void udev_set_log_fn(
                struct udev *udev,
                void (*log_fn)(...`
  - `udev_get_log_priority` (function, line 140) `_public_ int udev_get_log_priority(struct udev *udev)`
  - `udev_set_log_priority` (function, line 152) `_public_ void udev_set_log_priority(struct udev *udev, int priority)`

## src/libudev/libudev.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `udev` (struct, line 20)
  - `udev_list_entry` (struct, line 43)
  - `udev_device` (struct, line 65)
  - `udev_monitor` (struct, line 110)
  - `udev_enumerate` (struct, line 135)
  - `udev_queue` (struct, line 162)
  - `udev_hwdb` (struct, line 185)
  - `_LIBUDEV_H_` (macro, line 4)
  - `udev_list_entry_foreach` (macro, line 55)

## src/libudev/test-libudev.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_device` (function, line 18) `static void print_device(struct udev_device *device)`
  - `udev_list_entry_foreach` (function, line 64) `udev_list_entry_foreach(list_entry, udev_device_get_devlinks_list_entry(device))`
  - `udev_list_entry_foreach` (function, line 72) `udev_list_entry_foreach(list_entry, udev_device_get_properties_list_entry(device))`
  - `test_device` (function, line 89) `static void test_device(struct udev *udev, const char *syspath)`
  - `test_device_parents` (function, line 100) `static void test_device_parents(struct udev *udev, const char *syspath)`
  - `test_device_devnum` (function, line 124) `static void test_device_devnum(struct udev *udev)`
  - `test_device_subsys_name` (function, line 137) `static void test_device_subsys_name(struct udev *udev, const char *subsys, const char *dev)`
  - `enumerate_print_list` (function, line 148) `static int enumerate_print_list(struct udev_enumerate *enumerate)`
  - `udev_list_entry_foreach` (function, line 152) `udev_list_entry_foreach(list_entry, udev_enumerate_get_list_entry(enumerate))`
  - `test_monitor` (function, line 169) `static void test_monitor(struct udev *udev)`
  - `test_queue` (function, line 227) `static void test_queue(struct udev *udev)`
  - `test_enumerate` (function, line 240) `static int test_enumerate(struct udev *udev, const char *subsystem)`
  - `test_hwdb` (function, line 328) `static void test_hwdb(struct udev *udev, const char *modalias)`
  - `test_list` (function, line 348) `static void test_list(void)`
  - `parse_args` (function, line 406) `static int parse_args(int argc, char *argv[], const char **syspath, const char **subsystem)`
  - `run` (function, line 454) `static int run(int argc, char *argv[])`

## src/libudev/test-udev-device-thread.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `thread` (function, line 16) `static void* thread(void *p)`
  - `main` (function, line 24) `int main(int argc, char *argv[])`
  - `handle_error_errno` (macro, line 9)
