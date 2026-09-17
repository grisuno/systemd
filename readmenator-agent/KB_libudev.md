# Subsystem: libudev

## src/libudev/libudev-device-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `udev_device` (struct, line 8)
  - `udev_device_new` (function, line 10) `struct udev_device* udev_device_new(struct udev *udev, sd_device *device);`
  - `udev_device_get_sd_device` (function, line 11) `sd_device* udev_device_get_sd_device(struct udev_device *udev_device);`
- Depends on: `src/libudev/libudev.h`, `src/shared/shared-forward.h`
- Imported by: `src/libudev/libudev-device.c`, `src/libudev/libudev-enumerate.c`, `src/libudev/libudev-monitor.c`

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
  - `udev_device_new` (function, line 187) `struct udev_device* udev_device_new(struct udev *udev, sd_device *device)`
  - `udev_device_new_from_syspath` (function, line 241) `_public_ struct udev_device* udev_device_new_from_syspath(struct udev *udev, const char *syspath)`
  - `udev_device_new_from_devnum` (function, line 268) `_public_ struct udev_device* udev_device_new_from_devnum(struct udev *udev, char type, dev_t devnum)`
  - `udev_device_new_from_device_id` (function, line 297) `_public_ struct udev_device* udev_device_new_from_device_id(struct udev *udev, const char *id)`
  - `udev_device_new_from_subsystem_sysname` (function, line 323) `_public_ struct udev_device* udev_device_new_from_subsystem_sysname(struct udev *udev, const char...`
  - `udev_device_new_from_environment` (function, line 348) `_public_ struct udev_device* udev_device_new_from_environment(struct udev *udev)`
  - `device_new_from_parent` (function, line 359) `static struct udev_device* device_new_from_parent(struct udev_device *child)`
  - `udev_device_get_parent` (function, line 390) `_public_ struct udev_device* udev_device_get_parent(struct udev_device *udev_device)`
  - `udev_device_get_parent_with_subsystem_devtype` (function, line 423) `_public_ struct udev_device* udev_device_get_parent_with_subsystem_devtype(
                struc...`
  - `udev_device_get_udev` (function, line 458) `_public_ struct udev* udev_device_get_udev(struct udev_device *udev_device)`
  - `udev_device_free` (function, line 464) `static struct udev_device* udev_device_free(struct udev_device *udev_device)`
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
  - `udev_device_get_current_tags_list_entry` (function, line 841) `_public_ struct udev_list_entry* udev_device_get_current_tags_list_entry(struct udev_device *udev...`
  - `udev_device_has_tag` (function, line 868) `_public_ int udev_device_has_tag(struct udev_device *udev_device, const char *tag)`
  - `udev_device_has_current_tag` (function, line 874) `_public_ int udev_device_has_current_tag(struct udev_device *udev_device, const char *tag)`
  - `udev_device_get_sd_device` (function, line 880) `sd_device* udev_device_get_sd_device(struct udev_device *udev_device)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libudev/libudev-device-internal.h`, `src/libudev/libudev-list-internal.h`, `src/libudev/libudev.h`, `src/systemd/sd-device.h`

## src/libudev/libudev-enumerate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_enumerate` (struct, line 25)
  - `udev_enumerate_new` (function, line 42) `_public_ struct udev_enumerate* udev_enumerate_new(struct udev *udev)`
  - `udev_enumerate_free` (function, line 74) `static struct udev_enumerate* udev_enumerate_free(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_get_udev` (function, line 110) `_public_ struct udev* udev_enumerate_get_udev(struct udev_enumerate *udev_enumerate)`
  - `udev_enumerate_get_list_entry` (function, line 124) `_public_ struct udev_list_entry* udev_enumerate_get_list_entry(struct udev_enumerate *udev_enumer...`
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (function, line 134) `FOREACH_DEVICE_AND_SUBSYSTEM(udev_enumerate->enumerator, device)`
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
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libudev/libudev-device-internal.h`, `src/libudev/libudev-list-internal.h`, `src/libudev/libudev.h`, `src/systemd/sd-device.h`

## src/libudev/libudev-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_hwdb` (struct, line 21)
  - `udev_hwdb_new` (function, line 35) `_public_ struct udev_hwdb* udev_hwdb_new(struct udev *udev)`
  - `udev_hwdb_free` (function, line 62) `static struct udev_hwdb* udev_hwdb_free(struct udev_hwdb *hwdb)`
  - `udev_hwdb_get_properties_list_entry` (function, line 103) `_public_ struct udev_list_entry* udev_hwdb_get_properties_list_entry(struct udev_hwdb *hwdb, cons...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/libudev/libudev-list-internal.h`, `src/systemd/sd-hwdb.h`

## src/libudev/libudev-list-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `udev_list` (struct, line 8)
  - `udev_list_new` (function, line 10) `struct udev_list* udev_list_new(bool unique);`
  - `udev_list_cleanup` (function, line 11) `void udev_list_cleanup(struct udev_list *list);`
  - `udev_list_free` (function, line 12) `struct udev_list* udev_list_free(struct udev_list *list);`
  - `udev_list_get_entry` (function, line 15) `struct udev_list_entry* udev_list_get_entry(struct udev_list *list);`
  - `udev_list_entry_add` (function, line 16) `struct udev_list_entry* udev_list_entry_add(struct udev_list *list, const char *name, const char *value);`
- Depends on: `src/libudev/libudev.h`, `src/shared/shared-forward.h`
- Imported by: `src/libudev/libudev-device.c`, `src/libudev/libudev-enumerate.c`, `src/libudev/libudev-hwdb.c`, `src/libudev/libudev-list.c`, `src/libudev/test-libudev.c`

## src/libudev/libudev-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_list_entry` (struct, line 22)
  - `udev_list` (struct, line 30)
  - `udev_list_entry_free` (function, line 37) `static struct udev_list_entry* udev_list_entry_free(struct udev_list_entry *entry)`
  - `udev_list_new` (function, line 62) `struct udev_list* udev_list_new(bool unique)`
  - `udev_list_entry_add` (function, line 76) `struct udev_list_entry* udev_list_entry_add(struct udev_list *list, const char *name, const char ...`
  - `udev_list_cleanup` (function, line 107) `void udev_list_cleanup(struct udev_list *list)`
  - `udev_list_free` (function, line 119) `struct udev_list* udev_list_free(struct udev_list *list)`
  - `udev_list_get_entry` (function, line 129) `struct udev_list_entry* udev_list_get_entry(struct udev_list *list)`
  - `udev_list_entry_get_next` (function, line 167) `_public_ struct udev_list_entry* udev_list_entry_get_next(struct udev_list_entry *list_entry)`
  - `udev_list_entry_get_by_name` (function, line 184) `_public_ struct udev_list_entry* udev_list_entry_get_by_name(struct udev_list_entry *list_entry, ...`
  - `udev_list_entry_get_name` (function, line 200) `_public_ const char* udev_list_entry_get_name(struct udev_list_entry *list_entry)`
  - `udev_list_entry_get_value` (function, line 214) `_public_ const char* udev_list_entry_get_value(struct udev_list_entry *list_entry)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/string-util.h`, `src/libudev/libudev-list-internal.h`

## src/libudev/libudev-monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_monitor` (struct, line 27)
  - `monitor_netlink_group_from_string` (function, line 33) `static MonitorNetlinkGroup monitor_netlink_group_from_string(const char *name)`
  - `udev_monitor_new_from_netlink` (function, line 65) `_public_ struct udev_monitor* udev_monitor_new_from_netlink(struct udev *udev, const char *name)`
  - `udev_monitor_filter_update` (function, line 101) `_public_ int udev_monitor_filter_update(struct udev_monitor *udev_monitor)`
  - `udev_monitor_enable_receiving` (function, line 115) `_public_ int udev_monitor_enable_receiving(struct udev_monitor *udev_monitor)`
  - `udev_monitor_set_receive_buffer_size` (function, line 129) `_public_ int udev_monitor_set_receive_buffer_size(struct udev_monitor *udev_monitor, int size)`
  - `udev_monitor_free` (function, line 135) `static struct udev_monitor* udev_monitor_free(struct udev_monitor *udev_monitor)`
  - `udev_monitor_get_udev` (function, line 171) `_public_ struct udev* udev_monitor_get_udev(struct udev_monitor *udev_monitor)`
  - `udev_monitor_get_fd` (function, line 185) `_public_ int udev_monitor_get_fd(struct udev_monitor *udev_monitor)`
  - `udev_monitor_receive_sd_device` (function, line 191) `static int udev_monitor_receive_sd_device(struct udev_monitor *udev_monitor, sd_device **ret)`
  - `udev_monitor_get_fd` (function, line 229) `* the file descriptor returned by udev_monitor_get_fd() should to be used to
 * wake up when new ...`
  - `udev_monitor_filter_add_match_subsystem_devtype` (function, line 264) `_public_ int udev_monitor_filter_add_match_subsystem_devtype(struct udev_monitor *udev_monitor, c...`
  - `udev_monitor_filter_add_match_tag` (function, line 285) `_public_ int udev_monitor_filter_add_match_tag(struct udev_monitor *udev_monitor, const char *tag)`
  - `udev_monitor_filter_remove` (function, line 302) `_public_ int udev_monitor_filter_remove(struct udev_monitor *udev_monitor)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/io-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libudev/libudev-device-internal.h`, `src/libudev/libudev.h`, `src/systemd/sd-device.h`

## src/libudev/libudev-queue.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_queue` (struct, line 28)
  - `udev_queue_new` (function, line 43) `_public_ struct udev_queue* udev_queue_new(struct udev *udev)`
  - `udev_queue_free` (function, line 59) `static struct udev_queue* udev_queue_free(struct udev_queue *udev_queue)`
  - `udev_queue_is_empty` (function, line 66) `static int udev_queue_is_empty(void)`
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
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/libudev/libudev.h`

## src/libudev/libudev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `udev_util_encode_string` (function, line 27) `_public_ int udev_util_encode_string(const char *str, char *str_enc, size_t len)`
- Depends on: `src/basic/device-nodes.h`, `src/libudev/libudev.h`, `src/shared/shared-forward.h`

## src/libudev/libudev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/libudev/libudev.h`, `src/shared/shared-forward.h`
- Imported by: `src/libudev/test-libudev.c`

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
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/libudev/libudev.h`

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
  - `udev_ref` (function, line 21) `struct udev* udev_ref(struct udev *p);`
  - `udev_unref` (function, line 22) `struct udev* udev_unref(struct udev *udev);`
  - `udev_new` (function, line 23) `struct udev* udev_new(void);`
  - `udev_set_log_fn` (function, line 24) `void udev_set_log_fn( struct udev *udev, void (*log_fn)(struct udev *udev, int priority, const char *file, int line, const char *fn, const char *format, va_list args)) __attribute__((__deprecated__));`
  - `udev_get_log_priority` (function, line 33) `int udev_get_log_priority(struct udev *udev) __attribute__((__deprecated__));`
  - `udev_set_log_priority` (function, line 34) `void udev_set_log_priority(struct udev *udev, int priority) __attribute__((__deprecated__));`
  - `udev_get_userdata` (function, line 35) `void* udev_get_userdata(struct udev *udev);`
  - `udev_set_userdata` (function, line 36) `void udev_set_userdata(struct udev *udev, void *userdata);`
  - `udev_list_entry_get_next` (function, line 44) `struct udev_list_entry* udev_list_entry_get_next(struct udev_list_entry *list_entry);`
  - `udev_list_entry_get_by_name` (function, line 45) `struct udev_list_entry* udev_list_entry_get_by_name(struct udev_list_entry *list_entry, const char *name);`
  - `udev_list_entry_get_name` (function, line 46) `const char* udev_list_entry_get_name(struct udev_list_entry *list_entry);`
  - `udev_list_entry_get_value` (function, line 47) `const char* udev_list_entry_get_value(struct udev_list_entry *list_entry);`
  - `udev_device_ref` (function, line 66) `struct udev_device* udev_device_ref(struct udev_device *p);`
  - `udev_device_unref` (function, line 67) `struct udev_device* udev_device_unref(struct udev_device *p);`
  - `udev_device_get_udev` (function, line 68) `struct udev* udev_device_get_udev(struct udev_device *udev_device);`
  - `udev_device_new_from_syspath` (function, line 69) `struct udev_device* udev_device_new_from_syspath(struct udev *udev, const char *syspath);`
  - `udev_device_new_from_devnum` (function, line 70) `struct udev_device* udev_device_new_from_devnum(struct udev *udev, char type, dev_t devnum);`
  - `udev_device_new_from_subsystem_sysname` (function, line 71) `struct udev_device* udev_device_new_from_subsystem_sysname(struct udev *udev, const char *subsystem, const char *sysname);`
  - `udev_device_new_from_device_id` (function, line 72) `struct udev_device* udev_device_new_from_device_id(struct udev *udev, const char *id);`
  - `udev_device_new_from_environment` (function, line 73) `struct udev_device* udev_device_new_from_environment(struct udev *udev);`
  - `udev_device_get_parent` (function, line 75) `struct udev_device* udev_device_get_parent(struct udev_device *udev_device);`
  - `udev_device_get_parent_with_subsystem_devtype` (function, line 76) `struct udev_device* udev_device_get_parent_with_subsystem_devtype( struct udev_device *udev_device, const char *subsystem, const char *devtype);`
  - `udev_device_get_devpath` (function, line 81) `const char* udev_device_get_devpath(struct udev_device *udev_device);`
  - `udev_device_get_subsystem` (function, line 82) `const char* udev_device_get_subsystem(struct udev_device *udev_device);`
  - `udev_device_get_devtype` (function, line 83) `const char* udev_device_get_devtype(struct udev_device *udev_device);`
  - `udev_device_get_syspath` (function, line 84) `const char* udev_device_get_syspath(struct udev_device *udev_device);`
  - `udev_device_get_sysname` (function, line 85) `const char* udev_device_get_sysname(struct udev_device *udev_device);`
  - `udev_device_get_sysnum` (function, line 86) `const char* udev_device_get_sysnum(struct udev_device *udev_device);`
  - `udev_device_get_devnode` (function, line 87) `const char* udev_device_get_devnode(struct udev_device *udev_device);`
  - `udev_device_get_is_initialized` (function, line 88) `int udev_device_get_is_initialized(struct udev_device *udev_device);`
  - `udev_device_get_devlinks_list_entry` (function, line 89) `struct udev_list_entry* udev_device_get_devlinks_list_entry(struct udev_device *udev_device);`
  - `udev_device_get_properties_list_entry` (function, line 90) `struct udev_list_entry* udev_device_get_properties_list_entry(struct udev_device *udev_device);`
  - `udev_device_get_tags_list_entry` (function, line 91) `struct udev_list_entry* udev_device_get_tags_list_entry(struct udev_device *udev_device);`
  - `udev_device_get_current_tags_list_entry` (function, line 92) `struct udev_list_entry* udev_device_get_current_tags_list_entry(struct udev_device *udev_device);`
  - `udev_device_get_sysattr_list_entry` (function, line 93) `struct udev_list_entry* udev_device_get_sysattr_list_entry(struct udev_device *udev_device);`
  - `udev_device_get_property_value` (function, line 94) `const char* udev_device_get_property_value(struct udev_device *udev_device, const char *key);`
  - `udev_device_get_driver` (function, line 95) `const char* udev_device_get_driver(struct udev_device *udev_device);`
  - `udev_device_get_devnum` (function, line 96) `dev_t udev_device_get_devnum(struct udev_device *udev_device);`
  - `udev_device_get_action` (function, line 97) `const char* udev_device_get_action(struct udev_device *udev_device);`
  - `udev_device_get_seqnum` (function, line 98) `unsigned long long int udev_device_get_seqnum(struct udev_device *udev_device);`
  - `udev_device_get_usec_since_initialized` (function, line 99) `unsigned long long int udev_device_get_usec_since_initialized(struct udev_device *udev_device);`
  - `udev_device_get_sysattr_value` (function, line 100) `const char* udev_device_get_sysattr_value(struct udev_device *udev_device, const char *sysattr);`
  - `udev_device_set_sysattr_value` (function, line 101) `int udev_device_set_sysattr_value(struct udev_device *udev_device, const char *sysattr, const char *value);`
  - `udev_device_has_tag` (function, line 102) `int udev_device_has_tag(struct udev_device *udev_device, const char *tag);`
  - `udev_device_has_current_tag` (function, line 103) `int udev_device_has_current_tag(struct udev_device *udev_device, const char *tag);`
  - `udev_monitor_ref` (function, line 111) `struct udev_monitor* udev_monitor_ref(struct udev_monitor *p);`
  - `udev_monitor_unref` (function, line 112) `struct udev_monitor* udev_monitor_unref(struct udev_monitor *p);`
  - `udev_monitor_get_udev` (function, line 113) `struct udev* udev_monitor_get_udev(struct udev_monitor *udev_monitor);`
  - `udev_monitor_new_from_netlink` (function, line 115) `struct udev_monitor* udev_monitor_new_from_netlink(struct udev *udev, const char *name);`
  - `udev_monitor_enable_receiving` (function, line 117) `int udev_monitor_enable_receiving(struct udev_monitor *udev_monitor);`
  - `udev_monitor_set_receive_buffer_size` (function, line 118) `int udev_monitor_set_receive_buffer_size(struct udev_monitor *udev_monitor, int size);`
  - `udev_monitor_get_fd` (function, line 119) `int udev_monitor_get_fd(struct udev_monitor *udev_monitor);`
  - `udev_monitor_receive_device` (function, line 120) `struct udev_device* udev_monitor_receive_device(struct udev_monitor *udev_monitor);`
  - `udev_monitor_filter_add_match_subsystem_devtype` (function, line 122) `int udev_monitor_filter_add_match_subsystem_devtype( struct udev_monitor *udev_monitor, const char *subsystem, const char *devtype);`
  - `udev_monitor_filter_add_match_tag` (function, line 126) `int udev_monitor_filter_add_match_tag(struct udev_monitor *udev_monitor, const char *tag);`
  - `udev_monitor_filter_update` (function, line 127) `int udev_monitor_filter_update(struct udev_monitor *udev_monitor);`
  - `udev_monitor_filter_remove` (function, line 128) `int udev_monitor_filter_remove(struct udev_monitor *udev_monitor);`
  - `udev_enumerate_ref` (function, line 136) `struct udev_enumerate* udev_enumerate_ref(struct udev_enumerate *p);`
  - `udev_enumerate_unref` (function, line 137) `struct udev_enumerate* udev_enumerate_unref(struct udev_enumerate *p);`
  - `udev_enumerate_get_udev` (function, line 138) `struct udev* udev_enumerate_get_udev(struct udev_enumerate *udev_enumerate);`
  - `udev_enumerate_new` (function, line 139) `struct udev_enumerate* udev_enumerate_new(struct udev *udev);`
  - `udev_enumerate_add_match_subsystem` (function, line 141) `int udev_enumerate_add_match_subsystem(struct udev_enumerate *udev_enumerate, const char *subsystem);`
  - `udev_enumerate_add_nomatch_subsystem` (function, line 142) `int udev_enumerate_add_nomatch_subsystem(struct udev_enumerate *udev_enumerate, const char *subsystem);`
  - `udev_enumerate_add_match_sysattr` (function, line 143) `int udev_enumerate_add_match_sysattr(struct udev_enumerate *udev_enumerate, const char *sysattr, const char *value);`
  - `udev_enumerate_add_nomatch_sysattr` (function, line 144) `int udev_enumerate_add_nomatch_sysattr(struct udev_enumerate *udev_enumerate, const char *sysattr, const char *value);`
  - `udev_enumerate_add_match_property` (function, line 145) `int udev_enumerate_add_match_property(struct udev_enumerate *udev_enumerate, const char *property, const char *value);`
  - `udev_enumerate_add_match_sysname` (function, line 146) `int udev_enumerate_add_match_sysname(struct udev_enumerate *udev_enumerate, const char *sysname);`
  - `udev_enumerate_add_match_tag` (function, line 147) `int udev_enumerate_add_match_tag(struct udev_enumerate *udev_enumerate, const char *tag);`
  - `udev_enumerate_add_match_parent` (function, line 148) `int udev_enumerate_add_match_parent(struct udev_enumerate *udev_enumerate, struct udev_device *parent);`
  - `udev_enumerate_add_match_is_initialized` (function, line 149) `int udev_enumerate_add_match_is_initialized(struct udev_enumerate *udev_enumerate);`
  - `udev_enumerate_add_syspath` (function, line 150) `int udev_enumerate_add_syspath(struct udev_enumerate *udev_enumerate, const char *syspath);`
  - `udev_enumerate_scan_devices` (function, line 152) `int udev_enumerate_scan_devices(struct udev_enumerate *udev_enumerate);`
  - `udev_enumerate_scan_subsystems` (function, line 153) `int udev_enumerate_scan_subsystems(struct udev_enumerate *udev_enumerate);`
  - `udev_enumerate_get_list_entry` (function, line 155) `struct udev_list_entry* udev_enumerate_get_list_entry(struct udev_enumerate *udev_enumerate);`
  - `udev_queue_ref` (function, line 163) `struct udev_queue* udev_queue_ref(struct udev_queue *p);`
  - `udev_queue_unref` (function, line 164) `struct udev_queue* udev_queue_unref(struct udev_queue *p);`
  - `udev_queue_get_udev` (function, line 165) `struct udev* udev_queue_get_udev(struct udev_queue *udev_queue);`
  - `udev_queue_new` (function, line 166) `struct udev_queue* udev_queue_new(struct udev *udev);`
  - `udev_queue_get_kernel_seqnum` (function, line 167) `unsigned long long int udev_queue_get_kernel_seqnum(struct udev_queue *udev_queue) __attribute__((__deprecated__));`
  - `udev_queue_get_udev_seqnum` (function, line 168) `unsigned long long int udev_queue_get_udev_seqnum(struct udev_queue *udev_queue) __attribute__((__deprecated__));`
  - `udev_queue_get_udev_is_active` (function, line 169) `int udev_queue_get_udev_is_active(struct udev_queue *udev_queue);`
  - `udev_queue_get_queue_is_empty` (function, line 170) `int udev_queue_get_queue_is_empty(struct udev_queue *udev_queue);`
  - `udev_queue_get_seqnum_is_finished` (function, line 171) `int udev_queue_get_seqnum_is_finished(struct udev_queue *udev_queue, unsigned long long int seqnum) __attribute__((__deprecated__));`
  - `udev_queue_get_seqnum_sequence_is_finished` (function, line 172) `int udev_queue_get_seqnum_sequence_is_finished( struct udev_queue *udev_queue, unsigned long long int start, unsigned long long int end) __attribute__((__deprecated__));`
  - `udev_queue_get_fd` (function, line 176) `int udev_queue_get_fd(struct udev_queue *udev_queue);`
  - `udev_queue_flush` (function, line 177) `int udev_queue_flush(struct udev_queue *udev_queue);`
  - `udev_queue_get_queued_list_entry` (function, line 178) `struct udev_list_entry* udev_queue_get_queued_list_entry(struct udev_queue *udev_queue) __attribute__((__deprecated__));`
  - `udev_hwdb_new` (function, line 186) `struct udev_hwdb* udev_hwdb_new(struct udev *udev);`
  - `udev_hwdb_ref` (function, line 187) `struct udev_hwdb* udev_hwdb_ref(struct udev_hwdb *p);`
  - `udev_hwdb_unref` (function, line 188) `struct udev_hwdb* udev_hwdb_unref(struct udev_hwdb *p);`
  - `udev_hwdb_get_properties_list_entry` (function, line 189) `struct udev_list_entry* udev_hwdb_get_properties_list_entry(struct udev_hwdb *hwdb, const char *modalias, unsigned flags);`
  - `udev_util_encode_string` (function, line 196) `int udev_util_encode_string(const char *str, char *str_enc, size_t len);`
  - `udev` (variable, line 11) `extern "C" { #endif /* * udev - library context * * reads the udev config and system environment * allows custom logging */ struct udev;`
  - `_LIBUDEV_H_` (macro, line 4) `#define _LIBUDEV_H_`
  - `udev_list_entry_foreach` (macro, line 55) `#define udev_list_entry_foreach(list_entry, first_entry)`
- Depends on: `src/include/uapi/linux/sched/types.h`
- Imported by: `src/libudev/libudev-device-internal.h`, `src/libudev/libudev-device.c`, `src/libudev/libudev-enumerate.c`, `src/libudev/libudev-list-internal.h`, `src/libudev/libudev-monitor.c`, `src/libudev/libudev-queue.c`, `src/libudev/libudev-util.c`, `src/libudev/libudev-util.h`, `src/libudev/libudev.c`, `src/libudev/test-udev-device-thread.c`

## src/libudev/test-libudev.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_device` (function, line 19) `static void print_device(struct udev_device *device)`
  - `udev_list_entry_foreach` (function, line 64) `udev_list_entry_foreach(list_entry, udev_device_get_devlinks_list_entry(device))`
  - `udev_list_entry_foreach` (function, line 72) `udev_list_entry_foreach(list_entry, udev_device_get_properties_list_entry(device))`
  - `test_device` (function, line 90) `static void test_device(struct udev *udev, const char *syspath)`
  - `test_device_parents` (function, line 101) `static void test_device_parents(struct udev *udev, const char *syspath)`
  - `test_device_devnum` (function, line 125) `static void test_device_devnum(struct udev *udev)`
  - `test_device_subsys_name` (function, line 138) `static void test_device_subsys_name(struct udev *udev, const char *subsys, const char *dev)`
  - `enumerate_print_list` (function, line 149) `static int enumerate_print_list(struct udev_enumerate *enumerate)`
  - `udev_list_entry_foreach` (function, line 153) `udev_list_entry_foreach(list_entry, udev_enumerate_get_list_entry(enumerate))`
  - `test_monitor` (function, line 170) `static void test_monitor(struct udev *udev)`
  - `test_queue` (function, line 228) `static void test_queue(struct udev *udev)`
  - `test_enumerate` (function, line 241) `static int test_enumerate(struct udev *udev, const char *subsystem)`
  - `test_hwdb` (function, line 329) `static void test_hwdb(struct udev *udev, const char *modalias)`
  - `test_list` (function, line 349) `static void test_list(void)`
  - `parse_args` (function, line 407) `static int parse_args(int argc, char *argv[], const char **syspath, const char **subsystem)`
  - `run` (function, line 455) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/devnum-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/libudev/libudev-list-internal.h`, `src/libudev/libudev-util.h`, `src/shared/main-func.h`, `src/shared/tests.h`

## src/libudev/test-udev-device-thread.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `thread` (function, line 17) `static void* thread(void *p)`
  - `main` (function, line 25) `int main(int argc, char *argv[])`
  - `handle_error_errno` (macro, line 10) `#define handle_error_errno(error, msg)`
- Depends on: `src/include/musl/stdio.h`, `src/libudev/libudev.h`, `src/shared/tests.h`
