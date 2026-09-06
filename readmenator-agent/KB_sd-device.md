# Subsystem: sd-device

## src/libsystemd/sd-device/device-enumerator-private.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FOREACH_DEVICE_AND_SUBSYSTEM` (macro, line 26)

## src/libsystemd/sd-device/device-enumerator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_device_enumerator` (struct, line 39)
  - `sd_device_enumerator_new` (function, line 63) `_public_ int sd_device_enumerator_new(sd_device_enumerator **ret)`
  - `device_unref_many` (function, line 84) `static void device_unref_many(sd_device **devices, size_t n)`
  - `device_enumerator_unref_devices` (function, line 91) `static void device_enumerator_unref_devices(sd_device_enumerator *enumerator)`
  - `device_enumerator_free` (function, line 100) `static sd_device_enumerator* device_enumerator_free(sd_device_enumerator *enumerator)`
  - `device_enumerator_add_prioritized_subsystem` (function, line 123) `int device_enumerator_add_prioritized_subsystem(sd_device_enumerator *enumerator, const char *sub...`
  - `sd_device_enumerator_add_match_subsystem` (function, line 141) `_public_ int sd_device_enumerator_add_match_subsystem(sd_device_enumerator *enumerator, const cha...`
  - `sd_device_enumerator_add_match_sysattr` (function, line 162) `_public_ int sd_device_enumerator_add_match_sysattr(sd_device_enumerator *enumerator, const char ...`
  - `sd_device_enumerator_add_match_property` (function, line 183) `_public_ int sd_device_enumerator_add_match_property(sd_device_enumerator *enumerator, const char...`
  - `sd_device_enumerator_add_match_property_required` (function, line 198) `_public_ int sd_device_enumerator_add_match_property_required(sd_device_enumerator *enumerator, c...`
  - `device_enumerator_add_match_sysname` (function, line 213) `static int device_enumerator_add_match_sysname(sd_device_enumerator *enumerator, const char *sysn...`
  - `sd_device_enumerator_add_match_sysname` (function, line 228) `_public_ int sd_device_enumerator_add_match_sysname(sd_device_enumerator *enumerator, const char ...`
  - `sd_device_enumerator_add_nomatch_sysname` (function, line 232) `_public_ int sd_device_enumerator_add_nomatch_sysname(sd_device_enumerator *enumerator, const cha...`
  - `sd_device_enumerator_add_match_tag` (function, line 236) `_public_ int sd_device_enumerator_add_match_tag(sd_device_enumerator *enumerator, const char *tag)`
  - `device_enumerator_add_match_parent_incremental` (function, line 251) `int device_enumerator_add_match_parent_incremental(sd_device_enumerator *enumerator, sd_device *p...`
  - `sd_device_enumerator_add_match_parent` (function, line 271) `_public_ int sd_device_enumerator_add_match_parent(sd_device_enumerator *enumerator, sd_device *p...`
  - `sd_device_enumerator_allow_uninitialized` (function, line 280) `_public_ int sd_device_enumerator_allow_uninitialized(sd_device_enumerator *enumerator)`
  - `sd_device_enumerator_add_all_parents` (function, line 290) `_public_ int sd_device_enumerator_add_all_parents(sd_device_enumerator *enumerator)`
  - `device_enumerator_add_match_is_initialized` (function, line 299) `int device_enumerator_add_match_is_initialized(sd_device_enumerator *enumerator, MatchInitialized...`
  - `sound_device_compare` (function, line 310) `static int sound_device_compare(const char *devpath_a, const char *devpath_b)`
  - `devpath_is_late_block` (function, line 342) `static bool devpath_is_late_block(const char *devpath)`
  - `device_compare` (function, line 348) `static int device_compare(sd_device * const *a, sd_device * const *b)`
  - `enumerator_sort_devices` (function, line 372) `static int enumerator_sort_devices(sd_device_enumerator *enumerator)`
  - `STRV_FOREACH` (function, line 387) `STRV_FOREACH(prioritized_subsystem, enumerator->prioritized_subsystems)`
  - `HASHMAP_FOREACH_KEY` (function, line 393) `HASHMAP_FOREACH_KEY(device, syspath, enumerator->devices_by_syspath)`
  - `device_enumerator_add_device` (function, line 482) `int device_enumerator_add_device(sd_device_enumerator *enumerator, sd_device *device)`
  - `match_property` (function, line 505) `static bool match_property(Hashmap *properties, sd_device *device, bool match_all)`
  - `HASHMAP_FOREACH_KEY` (function, line 516) `HASHMAP_FOREACH_KEY(value_patterns, property_pattern, properties)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 519) `FOREACH_DEVICE_PROPERTY(device, property, value)`
  - `match_tag` (function, line 539) `static bool match_tag(sd_device_enumerator *enumerator, sd_device *device)`
  - `match_sysname` (function, line 552) `static bool match_sysname(sd_device_enumerator *enumerator, const char *sysname)`
  - `match_initialized` (function, line 559) `static int match_initialized(sd_device_enumerator *enumerator, sd_device *device)`
  - `match_subsystem` (function, line 591) `static bool match_subsystem(sd_device_enumerator *enumerator, const char *subsystem)`
  - `test_matches` (function, line 600) `static int test_matches(
                sd_device_enumerator *enumerator,
                sd_dev...`
  - `enumerator_add_parent_devices` (function, line 660) `static int enumerator_add_parent_devices(
                sd_device_enumerator *enumerator,
     ...`
  - `device_enumerator_add_parent_devices` (function, line 689) `int device_enumerator_add_parent_devices(sd_device_enumerator *enumerator, sd_device *device)`
  - `relevant_sysfs_subdir` (function, line 693) `static bool relevant_sysfs_subdir(const struct dirent *de)`
  - `enumerator_scan_dir_and_add_devices` (function, line 704) `static int enumerator_scan_dir_and_add_devices(
                sd_device_enumerator *enumerator,...`
  - `FOREACH_DIRENT_ALL` (function, line 734) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `enumerator_scan_dir` (function, line 777) `static int enumerator_scan_dir(
                sd_device_enumerator *enumerator,
               ...`
  - `FOREACH_DIRENT_ALL` (function, line 797) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `enumerator_scan_devices_tag` (function, line 814) `static int enumerator_scan_devices_tag(sd_device_enumerator *enumerator, const char *tag)`
  - `FOREACH_DIRENT_ALL` (function, line 834) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `enumerator_scan_devices_tags` (function, line 867) `static int enumerator_scan_devices_tags(sd_device_enumerator *enumerator)`
  - `SET_FOREACH` (function, line 873) `SET_FOREACH(tag, enumerator->match_tag)`
  - `parent_add_child` (function, line 884) `static int parent_add_child(sd_device_enumerator *enumerator, const char *path, MatchFlag flags)`
  - `parent_crawl_children` (function, line 902) `static int parent_crawl_children(sd_device_enumerator *enumerator, const char *path, Set **stack)`
  - `FOREACH_DIRENT_ALL` (function, line 918) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `enumerator_scan_devices_children` (function, line 948) `static int enumerator_scan_devices_children(sd_device_enumerator *enumerator)`
  - `SET_FOREACH` (function, line 955) `SET_FOREACH(path, enumerator->match_parent)`
  - `enumerator_scan_devices_all` (function, line 978) `static int enumerator_scan_devices_all(sd_device_enumerator *enumerator)`
  - `device_enumerator_scan_devices` (function, line 992) `int device_enumerator_scan_devices(sd_device_enumerator *enumerator)`
  - `sd_device_enumerator_get_device_first` (function, line 1023) `_public_ sd_device* sd_device_enumerator_get_device_first(sd_device_enumerator *enumerator)`
  - `sd_device_enumerator_get_device_next` (function, line 1040) `_public_ sd_device* sd_device_enumerator_get_device_next(sd_device_enumerator *enumerator)`
  - `device_enumerator_scan_subsystems` (function, line 1052) `int device_enumerator_scan_subsystems(sd_device_enumerator *enumerator)`
  - `sd_device_enumerator_get_subsystem_first` (function, line 1090) `_public_ sd_device* sd_device_enumerator_get_subsystem_first(sd_device_enumerator *enumerator)`
  - `sd_device_enumerator_get_subsystem_next` (function, line 1107) `_public_ sd_device* sd_device_enumerator_get_subsystem_next(sd_device_enumerator *enumerator)`
  - `device_enumerator_scan_devices_and_subsystems` (function, line 1119) `int device_enumerator_scan_devices_and_subsystems(sd_device_enumerator *enumerator)`
  - `device_enumerator_get_first` (function, line 1163) `sd_device* device_enumerator_get_first(sd_device_enumerator *enumerator)`
  - `device_enumerator_get_next` (function, line 1180) `sd_device* device_enumerator_get_next(sd_device_enumerator *enumerator)`
  - `device_enumerator_get_devices` (function, line 1191) `sd_device** device_enumerator_get_devices(sd_device_enumerator *enumerator, size_t *ret_n_devices)`

## src/libsystemd/sd-device/device-filter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_match_strv` (function, line 11) `int update_match_strv(Hashmap **match_strv, const char *key, const char *value, bool clear_on_null)`
  - `device_match_sysattr_value` (function, line 69) `static bool device_match_sysattr_value(sd_device *device, const char *sysattr, char * const *patt...`
  - `device_match_sysattr` (function, line 81) `bool device_match_sysattr(sd_device *device, Hashmap *match_sysattr, Hashmap *nomatch_sysattr)`
  - `device_match_parent` (function, line 98) `bool device_match_parent(sd_device *device, Set *match_parent, Set *nomatch_parent)`

## src/libsystemd/sd-device/device-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-device/device-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_device` (struct, line 11)
  - `device_add_property_internal` (function, line 107) `static inline int device_add_property_internal(sd_device *device, const char *key, const char *va...`
  - `LATEST_UDEV_DATABASE_VERSION` (macro, line 8)

## src/libsystemd/sd-device/device-monitor-private.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-device/device-monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_device_monitor` (struct, line 42)
  - `monitor_netlink_header` (struct, line 72)
  - `monitor_set_nl_address` (function, line 90) `static int monitor_set_nl_address(sd_device_monitor *m)`
  - `device_monitor_get_address` (function, line 106) `int device_monitor_get_address(sd_device_monitor *m, union sockaddr_union *ret)`
  - `device_monitor_allow_unicast_sender` (function, line 114) `int device_monitor_allow_unicast_sender(sd_device_monitor *m, sd_device_monitor *sender)`
  - `sd_device_monitor_set_receive_buffer_size` (function, line 121) `_public_ int sd_device_monitor_set_receive_buffer_size(sd_device_monitor *m, size_t size)`
  - `sd_device_monitor_get_fd` (function, line 127) `_public_ int sd_device_monitor_get_fd(sd_device_monitor *m)`
  - `sd_device_monitor_get_events` (function, line 133) `_public_ int sd_device_monitor_get_events(sd_device_monitor *m)`
  - `sd_device_monitor_get_timeout` (function, line 140) `_public_ int sd_device_monitor_get_timeout(sd_device_monitor *m, uint64_t *ret)`
  - `device_monitor_new_full` (function, line 149) `int device_monitor_new_full(sd_device_monitor **ret, MonitorNetlinkGroup group, int fd)`
  - `sd_device_monitor_new` (function, line 264) `_public_ int sd_device_monitor_new(sd_device_monitor **ret)`
  - `sd_device_monitor_is_running` (function, line 268) `_public_ int sd_device_monitor_is_running(sd_device_monitor *m)`
  - `device_monitor_update_multicast_groups` (function, line 275) `static int device_monitor_update_multicast_groups(sd_device_monitor *m, bool add)`
  - `sd_device_monitor_stop` (function, line 295) `_public_ int sd_device_monitor_stop(sd_device_monitor *m)`
  - `device_monitor_event_handler` (function, line 321) `static int device_monitor_event_handler(sd_event_source *s, int fd, uint32_t revents, void *userd...`
  - `sd_device_monitor_start` (function, line 338) `_public_ int sd_device_monitor_start(sd_device_monitor *m, sd_device_monitor_handler_t callback, ...`
  - `sd_device_monitor_detach_event` (function, line 388) `_public_ int sd_device_monitor_detach_event(sd_device_monitor *m)`
  - `sd_device_monitor_attach_event` (function, line 397) `_public_ int sd_device_monitor_attach_event(sd_device_monitor *m, sd_event *event)`
  - `sd_device_monitor_get_event` (function, line 414) `_public_ sd_event* sd_device_monitor_get_event(sd_device_monitor *m)`
  - `sd_device_monitor_get_event_source` (function, line 420) `_public_ sd_event_source* sd_device_monitor_get_event_source(sd_device_monitor *m)`
  - `sd_device_monitor_set_description` (function, line 426) `_public_ int sd_device_monitor_set_description(sd_device_monitor *m, const char *description)`
  - `sd_device_monitor_get_description` (function, line 441) `_public_ int sd_device_monitor_get_description(sd_device_monitor *m, const char **ret)`
  - `device_monitor_free` (function, line 449) `static sd_device_monitor* device_monitor_free(sd_device_monitor *m)`
  - `check_subsystem_filter` (function, line 470) `static int check_subsystem_filter(sd_device_monitor *m, sd_device *device)`
  - `HASHMAP_FOREACH_KEY` (function, line 480) `HASHMAP_FOREACH_KEY(d, s, m->subsystem_filter)`
  - `check_tag_filter` (function, line 489) `static bool check_tag_filter(sd_device_monitor *m, sd_device *device)`
  - `passes_filter` (function, line 505) `static int passes_filter(sd_device_monitor *m, sd_device *device)`
  - `check_sender_uid` (function, line 524) `static bool check_sender_uid(sd_device_monitor *m, uid_t uid)`
  - `sd_device_monitor_receive` (function, line 552) `_public_ int sd_device_monitor_receive(sd_device_monitor *m, sd_device **ret)`
  - `string_hash32` (function, line 684) `static uint32_t string_hash32(const char *str)`
  - `string_bloom64` (function, line 690) `static uint64_t string_bloom64(const char *str)`
  - `device_monitor_send` (function, line 700) `int device_monitor_send(
                sd_device_monitor *m,
                const union sockad...`
  - `bpf_stmt` (function, line 783) `static void bpf_stmt(struct sock_filter *ins, unsigned *i,
                     unsigned short co...`
  - `bpf_jmp` (function, line 791) `static void bpf_jmp(struct sock_filter *ins, unsigned *i,
                    unsigned short code...`
  - `sd_device_monitor_filter_update` (function, line 802) `_public_ int sd_device_monitor_filter_update(sd_device_monitor *m)`
  - `SET_FOREACH` (function, line 832) `SET_FOREACH(tag, m->tag_filter)`
  - `HASHMAP_FOREACH_KEY` (function, line 859) `HASHMAP_FOREACH_KEY(devtype, subsystem, m->subsystem_filter)`
  - `sd_device_monitor_filter_add_match_subsystem_devtype` (function, line 902) `_public_ int sd_device_monitor_filter_add_match_subsystem_devtype(sd_device_monitor *m, const cha...`
  - `sd_device_monitor_filter_add_match_tag` (function, line 918) `_public_ int sd_device_monitor_filter_add_match_tag(sd_device_monitor *m, const char *tag)`
  - `sd_device_monitor_filter_add_match_sysattr` (function, line 932) `_public_ int sd_device_monitor_filter_add_match_sysattr(sd_device_monitor *m, const char *sysattr...`
  - `sd_device_monitor_filter_add_match_parent` (function, line 947) `_public_ int sd_device_monitor_filter_add_match_parent(sd_device_monitor *m, sd_device *device, i...`
  - `sd_device_monitor_filter_remove` (function, line 968) `_public_ int sd_device_monitor_filter_remove(sd_device_monitor *m)`
  - `log_monitor` (macro, line 32)
  - `log_monitor_errno` (macro, line 35)
  - `log_device_monitor` (macro, line 37)
  - `log_device_monitor_errno` (macro, line 39)
  - `UDEV_MONITOR_MAGIC` (macro, line 69)

## src/libsystemd/sd-device/device-private.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_add_property` (function, line 31) `int device_add_property(sd_device *device, const char *key, const char *value)`
  - `device_add_propertyf` (function, line 50) `int device_add_propertyf(sd_device *device, const char *key, const char *format, ...)`
  - `device_set_devlink_priority` (function, line 71) `void device_set_devlink_priority(sd_device *device, int priority)`
  - `device_set_is_initialized` (function, line 77) `void device_set_is_initialized(sd_device *device)`
  - `device_ensure_usec_initialized` (function, line 83) `int device_ensure_usec_initialized(sd_device *device, sd_device *device_old)`
  - `device_get_properties_generation` (function, line 96) `uint64_t device_get_properties_generation(sd_device *device)`
  - `device_get_tags_generation` (function, line 102) `uint64_t device_get_tags_generation(sd_device *device)`
  - `device_get_devlinks_generation` (function, line 108) `uint64_t device_get_devlinks_generation(sd_device *device)`
  - `device_get_devnode_mode` (function, line 114) `int device_get_devnode_mode(sd_device *device, mode_t *ret)`
  - `device_get_devnode_uid` (function, line 136) `int device_get_devnode_uid(sd_device *device, uid_t *ret)`
  - `device_set_devuid` (function, line 158) `int device_set_devuid(sd_device *device, const char *uid)`
  - `device_get_devnode_gid` (function, line 178) `int device_get_devnode_gid(sd_device *device, gid_t *ret)`
  - `device_set_devgid` (function, line 200) `int device_set_devgid(sd_device *device, const char *gid)`
  - `device_set_action` (function, line 220) `int device_set_action(sd_device *device, sd_device_action_t a)`
  - `device_set_action_from_string` (function, line 235) `static int device_set_action_from_string(sd_device *device, const char *action)`
  - `device_set_seqnum` (function, line 248) `static int device_set_seqnum(sd_device *device, const char *str)`
  - `device_amend` (function, line 270) `static int device_amend(sd_device *device, const char *key, const char *value)`
  - `device_append` (function, line 386) `static int device_append(
                sd_device *device,
                char *key,
         ...`
  - `device_seal` (function, line 429) `void device_seal(sd_device *device)`
  - `device_verify` (function, line 435) `static int device_verify(sd_device *device)`
  - `device_new_from_strv` (function, line 459) `int device_new_from_strv(sd_device **ret, char **strv)`
  - `STRV_FOREACH` (function, line 471) `STRV_FOREACH(key, strv)`
  - `device_new_from_nulstr` (function, line 492) `int device_new_from_nulstr(sd_device **ret, char *nulstr, size_t len)`
  - `device_update_properties_bufs` (function, line 541) `static int device_update_properties_bufs(sd_device *device)`
  - `FOREACH_DEVICE_PROPERTY` (function, line 559) `FOREACH_DEVICE_PROPERTY(device, prop, val)`
  - `device_get_properties_nulstr` (function, line 591) `int device_get_properties_nulstr(sd_device *device, const char **ret_nulstr, size_t *ret_len)`
  - `device_get_properties_strv` (function, line 608) `int device_get_properties_strv(sd_device *device, char ***ret)`
  - `device_get_devlink_priority` (function, line 623) `int device_get_devlink_priority(sd_device *device, int *ret)`
  - `device_clone_with_db` (function, line 638) `int device_clone_with_db(sd_device *device, sd_device **ret)`
  - `device_copy_all_tags` (function, line 695) `int device_copy_all_tags(sd_device *dest, sd_device *src)`
  - `FOREACH_DEVICE_TAG` (function, line 703) `FOREACH_DEVICE_TAG(src, tag)`
  - `device_cleanup_tags` (function, line 712) `int device_cleanup_tags(sd_device *device, sd_device *original)`
  - `device_cleanup_devlinks` (function, line 731) `void device_cleanup_devlinks(sd_device *device)`
  - `device_remove_tag` (function, line 739) `void device_remove_tag(sd_device *device, const char *tag)`
  - `device_tag` (function, line 748) `static int device_tag(sd_device *device, const char *tag, bool add)`
  - `device_tag_index` (function, line 771) `int device_tag_index(sd_device *device, bool add)`
  - `device_has_info` (function, line 780) `static bool device_has_info(sd_device *device)`
  - `device_should_have_db` (function, line 801) `bool device_should_have_db(sd_device *device)`
  - `device_set_db_persist` (function, line 816) `void device_set_db_persist(sd_device *device)`
  - `device_get_db_path` (function, line 822) `static int device_get_db_path(sd_device *device, char **ret)`
  - `device_has_db` (function, line 842) `int device_has_db(sd_device *device)`
  - `device_update_db` (function, line 855) `int device_update_db(sd_device *device)`
  - `device_delete_db` (function, line 937) `int device_delete_db(sd_device *device)`
  - `device_read_db_internal` (function, line 953) `int device_read_db_internal(sd_device *device, bool force)`

## src/libsystemd/sd-device/device-private.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `device_get_sysattr_unsigned` (function, line 21) `static inline int device_get_sysattr_unsigned(sd_device *device, const char *sysattr, unsigned *r...`
  - `device_read_db` (function, line 69) `static inline int device_read_db(sd_device *device)`

## src/libsystemd/sd-device/device-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `devname_from_devnum` (function, line 9) `int devname_from_devnum(mode_t mode, dev_t devnum, char **ret)`
  - `devname_from_stat_rdev` (function, line 30) `int devname_from_stat_rdev(const struct stat *st, char **ret)`
  - `device_open_from_devnum` (function, line 35) `int device_open_from_devnum(mode_t mode, dev_t devnum, int flags, char **ret_devname)`
  - `add_string_field` (function, line 63) `static int add_string_field(
                sd_device *device,
                const char *field...`
  - `device_make_log_fields` (function, line 86) `char** device_make_log_fields(sd_device *device)`
  - `device_in_subsystem_strv` (function, line 138) `int device_in_subsystem_strv(sd_device *device, char * const *subsystems)`
  - `device_is_devtype` (function, line 152) `int device_is_devtype(sd_device *device, const char *devtype)`
  - `device_is_subsystem_devtype` (function, line 166) `int device_is_subsystem_devtype(sd_device *device, const char *subsystem, const char *devtype)`
  - `device_sysname_startswith_strv` (function, line 181) `int device_sysname_startswith_strv(sd_device *device, char * const *prefixes, const char **ret_su...`
  - `device_get_seat` (function, line 197) `int device_get_seat(sd_device *device, const char **ret)`
  - `device_property_can_set` (function, line 212) `bool device_property_can_set(const char *property)`

## src/libsystemd/sd-device/device-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `device_unref_and_replace` (macro, line 8)
  - `FOREACH_DEVICE_PROPERTY` (macro, line 11)
  - `FOREACH_DEVICE_TAG` (macro, line 16)
  - `FOREACH_DEVICE_CURRENT_TAG` (macro, line 21)
  - `FOREACH_DEVICE_SYSATTR` (macro, line 26)
  - `FOREACH_DEVICE_DEVLINK` (macro, line 31)
  - `_FOREACH_DEVICE_CHILD` (macro, line 36)
  - `FOREACH_DEVICE_CHILD` (macro, line 41)
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (macro, line 44)
  - `FOREACH_DEVICE` (macro, line 47)
  - `FOREACH_SUBSYSTEM` (macro, line 52)
  - `log_device_full_errno_zerook` (macro, line 57)
  - `log_device_full_errno` (macro, line 70)
  - `log_device_full` (macro, line 77)
  - `log_device_debug` (macro, line 79)
  - `log_device_info` (macro, line 81)
  - `log_device_notice` (macro, line 82)
  - `log_device_warning` (macro, line 83)
  - `log_device_error` (macro, line 84)
  - `log_device_debug_errno` (macro, line 85)
  - `log_device_info_errno` (macro, line 87)
  - `log_device_notice_errno` (macro, line 88)
  - `log_device_warning_errno` (macro, line 89)
  - `log_device_error_errno` (macro, line 90)
  - `device_in_subsystem` (macro, line 99)
  - `device_sysname_startswith` (macro, line 109)

## src/libsystemd/sd-device/sd-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SysAttrCacheEntry` (struct, line 2391)
  - `device_new_aux` (function, line 34) `int device_new_aux(sd_device **ret)`
  - `device_free` (function, line 55) `static sd_device* device_free(sd_device *device)`
  - `property_is_valid` (function, line 84) `static bool property_is_valid(const char *key, const char *value)`
  - `device_add_property_aux` (function, line 103) `int device_add_property_aux(sd_device *device, const char *key, const char *value, bool db)`
  - `device_set_syspath` (function, line 158) `int device_set_syspath(sd_device *device, const char *_syspath, bool verify)`
  - `device_new_from_syspath` (function, line 276) `static int device_new_from_syspath(sd_device **ret, const char *syspath, bool strict)`
  - `sd_device_new_from_syspath` (function, line 298) `_public_ int sd_device_new_from_syspath(sd_device **ret, const char *syspath)`
  - `device_new_from_mode_and_devnum` (function, line 302) `int device_new_from_mode_and_devnum(sd_device **ret, mode_t mode, dev_t devnum)`
  - `sd_device_new_from_devnum` (function, line 346) `_public_ int sd_device_new_from_devnum(sd_device **ret, char type, dev_t devnum)`
  - `device_new_from_main_ifname` (function, line 353) `static int device_new_from_main_ifname(sd_device **ret, const char *ifname)`
  - `sd_device_new_from_ifname` (function, line 363) `_public_ int sd_device_new_from_ifname(sd_device **ret, const char *ifname)`
  - `sd_device_new_from_ifindex` (function, line 383) `_public_ int sd_device_new_from_ifindex(sd_device **ret, int ifindex)`
  - `device_new_from_path_join` (function, line 411) `static int device_new_from_path_join(
                sd_device **device,
                const c...`
  - `sd_device_new_from_subsystem_sysname` (function, line 487) `_public_ int sd_device_new_from_subsystem_sysname(
                sd_device **ret,
             ...`
  - `FOREACH_STRING` (function, line 511) `FOREACH_STRING(s, "/sys/bus/", "/sys/class/")`
  - `sd_device_new_from_stat_rdev` (function, line 560) `_public_ int sd_device_new_from_stat_rdev(sd_device **ret, const struct stat *st)`
  - `device_new_from_devname` (function, line 567) `static int device_new_from_devname(sd_device **ret, const char *devname, bool strict)`
  - `sd_device_new_from_devname` (function, line 601) `_public_ int sd_device_new_from_devname(sd_device **ret, const char *devname)`
  - `sd_device_new_from_path` (function, line 605) `_public_ int sd_device_new_from_path(sd_device **ret, const char *path)`
  - `device_set_devtype` (function, line 615) `int device_set_devtype(sd_device *device, const char *devtype)`
  - `device_set_ifindex` (function, line 633) `int device_set_ifindex(sd_device *device, const char *name)`
  - `mangle_devname` (function, line 652) `static int mangle_devname(const char *p, char **ret)`
  - `device_set_devname` (function, line 678) `int device_set_devname(sd_device *device, const char *devname)`
  - `device_set_devmode` (function, line 696) `int device_set_devmode(sd_device *device, const char *_devmode)`
  - `device_set_devnum` (function, line 719) `int device_set_devnum(sd_device *device, const char *major, const char *minor)`
  - `device_set_diskseq` (function, line 757) `int device_set_diskseq(sd_device *device, const char *str)`
  - `handle_uevent_line` (function, line 779) `static int handle_uevent_line(
                sd_device *device,
                const char *key...`
  - `device_read_uevent_file` (function, line 820) `int device_read_uevent_file(sd_device *device)`
  - `STRV_FOREACH` (function, line 846) `STRV_FOREACH(s, v)`
  - `sd_device_get_ifindex` (function, line 882) `_public_ int sd_device_get_ifindex(sd_device *device, int *ifindex)`
  - `device_get_ifname` (function, line 900) `int device_get_ifname(sd_device *device, const char **ret)`
  - `sd_device_new_from_device_id` (function, line 915) `_public_ int sd_device_new_from_device_id(sd_device **ret, const char *id)`
  - `sd_device_get_syspath` (function, line 972) `_public_ int sd_device_get_syspath(sd_device *device, const char **ret)`
  - `device_enumerate_children_internal` (function, line 988) `static int device_enumerate_children_internal(sd_device *device, const char *subdir, Set **stack,...`
  - `FOREACH_DIRENT_ALL` (function, line 1000) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `device_enumerate_children` (function, line 1045) `static int device_enumerate_children(sd_device *device)`
  - `sd_device_get_child_first` (function, line 1076) `_public_ sd_device* sd_device_get_child_first(sd_device *device, const char **ret_suffix)`
  - `sd_device_get_child_next` (function, line 1094) `_public_ sd_device* sd_device_get_child_next(sd_device *device, const char **ret_suffix)`
  - `sd_device_new_child` (function, line 1103) `_public_ int sd_device_new_child(sd_device **ret, sd_device *device, const char *suffix)`
  - `device_new_from_child` (function, line 1134) `static int device_new_from_child(sd_device **ret, sd_device *child)`
  - `sd_device_get_parent` (function, line 1164) `_public_ int sd_device_get_parent(sd_device *device, sd_device **ret)`
  - `device_set_subsystem` (function, line 1185) `int device_set_subsystem(sd_device *device, const char *subsystem)`
  - `device_set_drivers_subsystem` (function, line 1205) `int device_set_drivers_subsystem(sd_device *device)`
  - `sd_device_get_subsystem` (function, line 1240) `_public_ int sd_device_get_subsystem(sd_device *device, const char **ret)`
  - `sd_device_get_driver_subsystem` (function, line 1282) `_public_ int sd_device_get_driver_subsystem(sd_device *device, const char **ret)`
  - `sd_device_get_devtype` (function, line 1301) `_public_ int sd_device_get_devtype(sd_device *device, const char **ret)`
  - `sd_device_get_parent_with_subsystem_devtype` (function, line 1319) `_public_ int sd_device_get_parent_with_subsystem_devtype(sd_device *device, const char *subsystem...`
  - `sd_device_get_devnum` (function, line 1342) `_public_ int sd_device_get_devnum(sd_device *device, dev_t *devnum)`
  - `device_set_driver` (function, line 1360) `int device_set_driver(sd_device *device, const char *driver)`
  - `sd_device_get_driver` (function, line 1380) `_public_ int sd_device_get_driver(sd_device *device, const char **ret)`
  - `sd_device_get_devpath` (function, line 1411) `_public_ int sd_device_get_devpath(sd_device *device, const char **ret)`
  - `sd_device_get_devname` (function, line 1423) `_public_ int sd_device_get_devname(sd_device *device, const char **ret)`
  - `device_set_sysname_and_sysnum` (function, line 1442) `static int device_set_sysname_and_sysnum(sd_device *device)`
  - `sd_device_get_sysname` (function, line 1468) `_public_ int sd_device_get_sysname(sd_device *device, const char **ret)`
  - `sd_device_get_sysnum` (function, line 1484) `_public_ int sd_device_get_sysnum(sd_device *device, const char **ret)`
  - `device_get_sysnum_unsigned` (function, line 1503) `int device_get_sysnum_unsigned(sd_device *device, unsigned *ret)`
  - `sd_device_get_action` (function, line 1523) `_public_ int sd_device_get_action(sd_device *device, sd_device_action_t *ret)`
  - `sd_device_get_seqnum` (function, line 1535) `_public_ int sd_device_get_seqnum(sd_device *device, uint64_t *ret)`
  - `sd_device_get_diskseq` (function, line 1547) `_public_ int sd_device_get_diskseq(sd_device *device, uint64_t *ret)`
  - `is_valid_tag` (function, line 1565) `static bool is_valid_tag(const char *tag)`
  - `device_add_tag` (function, line 1571) `int device_add_tag(sd_device *device, const char *tag, bool both)`
  - `device_add_devlink` (function, line 1602) `int device_add_devlink(sd_device *device, const char *devlink)`
  - `device_remove_devlink` (function, line 1623) `int device_remove_devlink(sd_device *device, const char *devlink)`
  - `device_has_devlink` (function, line 1643) `bool device_has_devlink(sd_device *device, const char *devlink)`
  - `device_add_property_internal_from_string` (function, line 1650) `static int device_add_property_internal_from_string(sd_device *device, const char *str)`
  - `device_set_usec_initialized` (function, line 1675) `int device_set_usec_initialized(sd_device *device, usec_t when)`
  - `handle_db_line` (function, line 1691) `static int handle_db_line(sd_device *device, char key, const char *value)`
  - `sd_device_get_device_id` (function, line 1739) `_public_ int sd_device_get_device_id(sd_device *device, const char **ret)`
  - `device_read_db_internal_filename` (function, line 1803) `int device_read_db_internal_filename(sd_device *device, const char *filename)`
  - `sd_device_get_is_initialized` (function, line 1884) `_public_ int sd_device_get_is_initialized(sd_device *device)`
  - `sd_device_get_usec_initialized` (function, line 1899) `_public_ int sd_device_get_usec_initialized(sd_device *device, uint64_t *ret)`
  - `sd_device_get_usec_since_initialized` (function, line 1919) `_public_ int sd_device_get_usec_since_initialized(sd_device *device, uint64_t *ret)`
  - `sd_device_get_tag_first` (function, line 1940) `_public_ const char* sd_device_get_tag_first(sd_device *device)`
  - `sd_device_get_tag_next` (function, line 1954) `_public_ const char* sd_device_get_tag_next(sd_device *device)`
  - `device_database_supports_current_tags` (function, line 1968) `static bool device_database_supports_current_tags(sd_device *device)`
  - `sd_device_get_current_tag_first` (function, line 1980) `_public_ const char* sd_device_get_current_tag_first(sd_device *device)`
  - `sd_device_get_current_tag_next` (function, line 1997) `_public_ const char* sd_device_get_current_tag_next(sd_device *device)`
  - `sd_device_get_devlink_first` (function, line 2014) `_public_ const char* sd_device_get_devlink_first(sd_device *device)`
  - `sd_device_get_devlink_next` (function, line 2028) `_public_ const char* sd_device_get_devlink_next(sd_device *device)`
  - `device_properties_prepare` (function, line 2042) `int device_properties_prepare(sd_device *device)`
  - `sd_device_get_property_first` (function, line 2101) `_public_ const char* sd_device_get_property_first(sd_device *device, const char **_value)`
  - `sd_device_get_property_next` (function, line 2118) `_public_ const char* sd_device_get_property_next(sd_device *device, const char **_value)`
  - `device_sysattrs_read_all_internal` (function, line 2135) `static int device_sysattrs_read_all_internal(sd_device *device, const char *subdir, Set **stack)`
  - `FOREACH_DIRENT_ALL` (function, line 2159) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `device_sysattrs_read_all` (function, line 2205) `static int device_sysattrs_read_all(sd_device *device)`
  - `sd_device_get_sysattr_first` (function, line 2235) `_public_ const char* sd_device_get_sysattr_first(sd_device *device)`
  - `sd_device_get_sysattr_next` (function, line 2250) `_public_ const char* sd_device_get_sysattr_next(sd_device *device)`
  - `sd_device_has_tag` (function, line 2262) `_public_ int sd_device_has_tag(sd_device *device, const char *tag)`
  - `sd_device_has_current_tag` (function, line 2271) `_public_ int sd_device_has_current_tag(sd_device *device, const char *tag)`
  - `sd_device_get_property_value` (function, line 2283) `_public_ int sd_device_get_property_value(sd_device *device, const char *key, const char **ret_va...`
  - `device_get_property_bool` (function, line 2303) `int device_get_property_bool(sd_device *device, const char *key)`
  - `device_get_property_int` (function, line 2317) `int device_get_property_int(sd_device *device, const char *key, int *ret)`
  - `device_get_property_uint` (function, line 2337) `int device_get_property_uint(sd_device *device, const char *key, unsigned *ret)`
  - `sd_device_get_trigger_uuid` (function, line 2358) `_public_ int sd_device_get_trigger_uuid(sd_device *device, sd_id128_t *ret)`
  - `device_clear_sysattr_cache` (function, line 2386) `void device_clear_sysattr_cache(sd_device *device)`
  - `sysattr_cache_entry_free` (function, line 2398) `static SysAttrCacheEntry* sysattr_cache_entry_free(SysAttrCacheEntry *p)`
  - `device_cache_sysattr_value_full` (function, line 2413) `static int device_cache_sysattr_value_full(sd_device *device, char *key, char *value, size_t size...`
  - `device_cache_sysattr_value` (function, line 2464) `int device_cache_sysattr_value(sd_device *device, char *key, char *value, int error)`
  - `device_get_cached_sysattr_value` (function, line 2468) `static int device_get_cached_sysattr_value(sd_device *device, const char *key, const char **ret_v...`
  - `device_chase` (function, line 2489) `int device_chase(sd_device *device, const char *path, ChaseFlags flags, char **ret_resolved, int ...`
  - `sd_device_get_sysattr_value_with_size` (function, line 2536) `_public_ int sd_device_get_sysattr_value_with_size(sd_device *device, const char *sysattr, const ...`
  - `sd_device_get_sysattr_value` (function, line 2630) `_public_ int sd_device_get_sysattr_value(sd_device *device, const char *sysattr, const char **ret...`
  - `device_get_sysattr_int` (function, line 2634) `int device_get_sysattr_int(sd_device *device, const char *sysattr, int *ret_value)`
  - `device_get_sysattr_unsigned_full` (function, line 2653) `int device_get_sysattr_unsigned_full(sd_device *device, const char *sysattr, unsigned base, unsig...`
  - `device_get_sysattr_u32` (function, line 2672) `int device_get_sysattr_u32(sd_device *device, const char *sysattr, uint32_t *ret_value)`
  - `device_get_sysattr_u64` (function, line 2691) `int device_get_sysattr_u64(sd_device *device, const char *sysattr, uint64_t *ret_value)`
  - `device_get_sysattr_bool` (function, line 2710) `int device_get_sysattr_bool(sd_device *device, const char *sysattr)`
  - `device_remove_cached_sysattr_value` (function, line 2724) `static int device_remove_cached_sysattr_value(sd_device *device, const char *sysattr)`
  - `sd_device_set_sysattr_value` (function, line 2739) `_public_ int sd_device_set_sysattr_value(sd_device *device, const char *sysattr, const char *value)`
  - `sd_device_set_sysattr_valuef` (function, line 2788) `_public_ int sd_device_set_sysattr_valuef(sd_device *device, const char *sysattr, const char *for...`
  - `sd_device_trigger` (function, line 2809) `_public_ int sd_device_trigger(sd_device *device, sd_device_action_t action)`
  - `sd_device_trigger_with_uuid` (function, line 2813) `_public_ int sd_device_trigger_with_uuid(
                sd_device *device,
                sd_d...`
  - `sd_device_open` (function, line 2843) `_public_ int sd_device_open(sd_device *device, int flags)`
  - `device_opendir` (function, line 2919) `int device_opendir(sd_device *device, const char *subdir, DIR **ret)`

## src/libsystemd/sd-device/test-device-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 8) `TEST(log_device_full)`
  - `TEST` (function, line 22) `TEST(device_in_subsystem_devtype_sysname_startswith)`
  - `FOREACH_DEVICE` (function, line 29) `FOREACH_DEVICE(e, d)`
  - `intro` (function, line 209) `static int intro(void)`

## src/libsystemd/sd-device/test-sd-device-monitor.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prepare_loopback` (function, line 19) `static void prepare_loopback(sd_device **ret)`
  - `prepare_sda` (function, line 30) `static int prepare_sda(sd_device **ret)`
  - `monitor_handler` (function, line 45) `static int monitor_handler(sd_device_monitor *m, sd_device *d, void *userdata)`
  - `prepare_monitor` (function, line 54) `static void prepare_monitor(sd_device_monitor **ret_server, sd_device_monitor **ret_client, union...`
  - `send_by_enumerator` (function, line 70) `static void send_by_enumerator(
                sd_device_monitor *monitor_server,
              ...`
  - `FOREACH_DEVICE` (function, line 79) `FOREACH_DEVICE(e, d)`
  - `TEST` (function, line 102) `TEST(sd_device_monitor_is_running)`
  - `TEST` (function, line 115) `TEST(sd_device_monitor_start_stop)`
  - `TEST` (function, line 152) `TEST(refuse_invalid_device)`
  - `test_send_receive_one` (function, line 171) `static void test_send_receive_one(sd_device *device, bool subsystem_filter, bool tag_filter, bool...`
  - `TEST` (function, line 201) `TEST(sd_device_monitor_send_receive)`
  - `TEST` (function, line 227) `TEST(sd_device_monitor_filter_add_match_subsystem_devtype)`
  - `TEST` (function, line 253) `TEST(sd_device_monitor_filter_add_match_tag)`
  - `TEST` (function, line 277) `TEST(sd_device_monitor_filter_add_match_sysattr)`
  - `TEST` (function, line 304) `TEST(sd_device_monitor_add_match_parent)`
  - `TEST` (function, line 338) `TEST(sd_device_monitor_filter_remove)`
  - `TEST` (function, line 362) `TEST(sd_device_monitor_receive)`
  - `intro` (function, line 403) `static int intro(void)`

## src/libsystemd/sd-device/test-sd-device-thread.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `thread` (function, line 16) `static void* thread(void *p)`
  - `main` (function, line 24) `int main(int argc, char *argv[])`
  - `handle_error_errno` (macro, line 9)

## src/libsystemd/sd-device/test-sd-device.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 32) `TEST(mdio_bus)`
  - `FOREACH_ELEMENT` (function, line 77) `FOREACH_ELEMENT(t, table)`
  - `FOREACH_ELEMENT` (function, line 87) `FOREACH_ELEMENT(t, table)`
  - `test_sd_device_one` (function, line 98) `static void test_sd_device_one(sd_device *d)`
  - `exclude_problematic_devices` (function, line 309) `static void exclude_problematic_devices(sd_device_enumerator *e)`
  - `TEST` (function, line 323) `TEST(sd_device_enumerator_devices)`
  - `TEST` (function, line 334) `TEST(sd_device_enumerator_subsystems)`
  - `test_sd_device_enumerator_filter_subsystem_one` (function, line 343) `static void test_sd_device_enumerator_filter_subsystem_one(
                const char *subsystem...`
  - `FOREACH_DEVICE` (function, line 357) `FOREACH_DEVICE(e, d)`
  - `HASHMAP_FOREACH` (function, line 372) `HASHMAP_FOREACH(dev, h)`
  - `test_sd_device_enumerator_filter_subsystem_trial` (function, line 388) `static bool test_sd_device_enumerator_filter_subsystem_trial(void)`
  - `FOREACH_DEVICE` (function, line 399) `FOREACH_DEVICE(e, d)`
  - `test_sd_device_enumerator_filter_subsystem_trial_many` (function, line 443) `static bool test_sd_device_enumerator_filter_subsystem_trial_many(void)`
  - `on_inotify` (function, line 453) `static int on_inotify(sd_event_source *s, const struct inotify_event *event, void *userdata)`
  - `TEST` (function, line 460) `TEST(sd_device_enumerator_filter_subsystem)`
  - `TEST` (function, line 484) `TEST(sd_device_enumerator_add_match_sysattr)`
  - `TEST` (function, line 505) `TEST(sd_device_enumerator_add_match_property)`
  - `TEST` (function, line 525) `TEST(sd_device_enumerator_add_match_property_required)`
  - `check_parent_match` (function, line 550) `static void check_parent_match(sd_device_enumerator *e, sd_device *dev)`
  - `FOREACH_DEVICE` (function, line 556) `FOREACH_DEVICE(e, d)`
  - `TEST` (function, line 574) `TEST(sd_device_enumerator_add_match_parent)`
  - `FOREACH_DEVICE` (function, line 587) `FOREACH_DEVICE(e, dev)`
  - `TEST` (function, line 621) `TEST(sd_device_enumerator_add_all_parents)`
  - `FOREACH_DEVICE` (function, line 637) `FOREACH_DEVICE(e, dev)`
  - `FOREACH_DEVICE` (function, line 648) `FOREACH_DEVICE(e, dev)`
  - `TEST` (function, line 659) `TEST(sd_device_get_child)`
  - `FOREACH_DEVICE` (function, line 672) `FOREACH_DEVICE(e, dev)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 690) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(parent, child, suffix)`
  - `TEST` (function, line 711) `TEST(sd_device_new_from_nulstr)`
  - `NULSTR_FOREACH` (function, line 730) `NULSTR_FOREACH(devlink, devlinks)`
  - `NULSTR_FOREACH` (function, line 758) `NULSTR_FOREACH(devlink, devlinks)`
  - `TEST` (function, line 764) `TEST(sd_device_new_from_path)`
  - `FOREACH_DEVICE` (function, line 778) `FOREACH_DEVICE(e, dev)`
  - `test_devname_from_devnum_one` (function, line 811) `static void test_devname_from_devnum_one(const char *path)`
  - `TEST` (function, line 829) `TEST(devname_from_devnum)`
  - `TEST` (function, line 843) `TEST(device_add_property)`
  - `intro` (function, line 891) `static int intro(void)`
