# Subsystem: machine

## src/machine/image-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_image_method_remove` (function, line 26) `int bus_image_method_remove(
                sd_bus_message *message,
                void *userd...`
  - `bus_image_method_rename` (function, line 86) `int bus_image_method_rename(
                sd_bus_message *message,
                void *userd...`
  - `bus_image_method_clone` (function, line 132) `int bus_image_method_clone(
                sd_bus_message *message,
                void *userda...`
  - `bus_image_method_mark_read_only` (function, line 201) `int bus_image_method_mark_read_only(
                sd_bus_message *message,
                voi...`
  - `bus_image_method_set_limit` (function, line 243) `int bus_image_method_set_limit(
                sd_bus_message *message,
                void *us...`
  - `bus_image_method_get_hostname` (function, line 287) `int bus_image_method_get_hostname(
                sd_bus_message *message,
                void ...`
  - `bus_image_method_get_machine_id` (function, line 305) `int bus_image_method_get_machine_id(
                sd_bus_message *message,
                voi...`
  - `bus_image_method_get_machine_info` (function, line 335) `int bus_image_method_get_machine_info(
                sd_bus_message *message,
                v...`
  - `bus_image_method_get_os_release` (function, line 353) `int bus_image_method_get_os_release(
                sd_bus_message *message,
                voi...`
  - `image_object_find` (function, line 371) `static int image_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata...`
  - `image_bus_path` (function, line 401) `char* image_bus_path(const char *name)`
  - `image_node_enumerator` (function, line 413) `static int image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd...`
  - `HASHMAP_FOREACH` (function, line 429) `HASHMAP_FOREACH(image, images)`

## src/machine/image-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/image-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ImageUpdateParameters` (struct, line 21)
  - `vl_method_update_image` (function, line 33) `int vl_method_update_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_clone_image` (function, line 104) `int vl_method_clone_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `vl_method_remove_image` (function, line 178) `int vl_method_remove_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_set_pool_limit` (function, line 246) `int vl_method_set_pool_limit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `clean_pool_list_one_image` (function, line 296) `static int clean_pool_list_one_image(sd_varlink *link, const char *name, uint64_t usage_exclusive...`
  - `clean_pool_done_internal` (function, line 316) `static int clean_pool_done_internal(Operation *operation, FILE *file, int child_error)`
  - `clean_pool_done` (function, line 357) `static int clean_pool_done(Operation *operation, int child_error, sd_bus_error *error)`
  - `vl_method_clean_pool` (function, line 381) `int vl_method_clean_pool(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `IMAGE_UPDATE_PARAMETERS_NULL` (macro, line 27)

## src/machine/image-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VARLINK_ERROR_MACHINE_IMAGE_NO_SUCH_IMAGE` (macro, line 5)
  - `VARLINK_ERROR_MACHINE_IMAGE_TOO_MANY_OPERATIONS` (macro, line 7)
  - `VARLINK_ERROR_MACHINE_IMAGE_NOT_SUPPORTED` (macro, line 8)

## src/machine/image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clean_pool_read_first_entry` (function, line 20) `int clean_pool_read_first_entry(FILE *file, int child_error, sd_bus_error *error)`
  - `clean_pool_read_next_entry` (function, line 64) `int clean_pool_read_next_entry(FILE *file, char **ret_name, uint64_t *ret_usage)`
  - `image_clean_pool_operation` (function, line 95) `int image_clean_pool_operation(Manager *manager, ImageCleanPoolMode mode, Operation **ret_operation)`
  - `HASHMAP_FOREACH` (function, line 137) `HASHMAP_FOREACH(image, images)`

## src/machine/image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machine-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_netif` (function, line 32) `static int property_get_netif(
                sd_bus *bus,
                const char *path,
   ...`
  - `bus_machine_method_unregister` (function, line 51) `int bus_machine_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_terminate` (function, line 85) `int bus_machine_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_kill` (function, line 119) `int bus_machine_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_addresses` (function, line 171) `int bus_machine_method_get_addresses(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_ssh_info` (function, line 220) `int bus_machine_method_get_ssh_info(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_os_release` (function, line 241) `int bus_machine_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_pty` (function, line 259) `int bus_machine_method_open_pty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_login` (function, line 303) `int bus_machine_method_open_login(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_shell` (function, line 352) `int bus_machine_method_open_shell(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_bind_mount` (function, line 462) `int bus_machine_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_copy` (function, line 533) `int bus_machine_method_copy(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_root_directory` (function, line 616) `int bus_machine_method_open_root_directory(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_machine_method_get_uid_shift` (function, line 652) `int bus_machine_method_get_uid_shift(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `machine_object_find` (function, line 677) `static int machine_object_find(sd_bus *bus, const char *path, const char *interface, void *userda...`
  - `machine_bus_path` (function, line 728) `char* machine_bus_path(Machine *m)`
  - `machine_node_enumerator` (function, line 740) `static int machine_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, ...`
  - `HASHMAP_FOREACH` (function, line 750) `HASHMAP_FOREACH(machine, m->machines)`
  - `machine_send_signal` (function, line 875) `int machine_send_signal(Machine *m, const char *signal_name)`
  - `machine_send_create_reply` (function, line 891) `int machine_send_create_reply(Machine *m, sd_bus_error *error)`

## src/machine/machine-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machine-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machine-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MachineKillParameters` (struct, line 361)
  - `MachineOpenParameters` (struct, line 450)
  - `MachineMapParameters` (struct, line 648)
  - `MachineMountParameters` (struct, line 806)
  - `MachineCopyParameters` (struct, line 903)
  - `machine_name` (function, line 28) `static int machine_name(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flag...`
  - `machine_pidref` (function, line 49) `static int machine_pidref(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `machine_ifindices` (function, line 71) `static int machine_ifindices(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 89) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `machine_cid` (function, line 108) `static int machine_cid(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags...`
  - `vl_method_register` (function, line 125) `int vl_method_register(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `lookup_machine_by_name` (function, line 225) `static int lookup_machine_by_name(sd_varlink *link, Manager *manager, const char *machine_name, M...`
  - `lookup_machine_by_pidref` (function, line 244) `static int lookup_machine_by_pidref(sd_varlink *link, Manager *manager, const PidRef *pidref, Mac...`
  - `lookup_machine_by_name_or_pidref` (function, line 272) `int lookup_machine_by_name_or_pidref(sd_varlink *link, Manager *manager, const char *machine_name...`
  - `vl_method_unregister_internal` (function, line 308) `int vl_method_unregister_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `vl_method_terminate_internal` (function, line 334) `int vl_method_terminate_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `machine_kill_paramaters_done` (function, line 367) `static void machine_kill_paramaters_done(MachineKillParameters *p)`
  - `vl_method_kill` (function, line 373) `int vl_method_kill(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags...`
  - `machine_open_paramaters_done` (function, line 459) `static void machine_open_paramaters_done(MachineOpenParameters *p)`
  - `machine_open_polkit_action` (function, line 466) `inline static const char* machine_open_polkit_action(MachineOpenMode mode, MachineClass class)`
  - `machine_open_polkit_details` (function, line 479) `inline static char** machine_open_polkit_details(MachineOpenMode mode, const char *machine_name, ...`
  - `vl_method_open` (function, line 502) `int vl_method_open(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags...`
  - `machine_map_paramaters_done` (function, line 654) `static void machine_map_paramaters_done(MachineMapParameters *p)`
  - `vl_method_map_from` (function, line 659) `int vl_method_map_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `vl_method_map_to` (function, line 726) `int vl_method_map_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t fla...`
  - `machine_mount_paramaters_done` (function, line 814) `static void machine_mount_paramaters_done(MachineMountParameters *p)`
  - `vl_method_bind_mount` (function, line 820) `int vl_method_bind_mount(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `machine_copy_paramaters_done` (function, line 910) `static void machine_copy_paramaters_done(MachineCopyParameters *p)`
  - `copy_done` (function, line 916) `static int copy_done(Operation *operation, int ret, sd_bus_error *error)`
  - `vl_method_copy_internal` (function, line 930) `int vl_method_copy_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_open_root_directory_internal` (function, line 998) `int vl_method_open_root_directory_internal(sd_varlink *link, sd_json_variant *parameters, sd_varl...`

## src/machine/machine-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE` (macro, line 7)
  - `VARLINK_ERROR_MACHINE_EXISTS` (macro, line 9)
  - `VARLINK_ERROR_MACHINE_NO_PRIVATE_NETWORKING` (macro, line 10)
  - `VARLINK_ERROR_MACHINE_NO_OS_RELEASE_INFORMATION` (macro, line 11)
  - `VARLINK_ERROR_MACHINE_NO_UID_SHIFT` (macro, line 12)
  - `VARLINK_ERROR_MACHINE_NOT_AVAILABLE` (macro, line 13)
  - `VARLINK_ERROR_MACHINE_NOT_SUPPORTED` (macro, line 14)
  - `VARLINK_ERROR_MACHINE_TOO_MANY_OPERATIONS` (macro, line 15)
  - `VARLINK_ERROR_MACHINE_NO_IPC` (macro, line 16)
  - `VARLINK_ERROR_MACHINE_NO_SUCH_USER` (macro, line 17)
  - `VARLINK_ERROR_MACHINE_NO_SUCH_GROUP` (macro, line 18)
  - `VARLINK_ERROR_MACHINE_USER_IN_HOST_RANGE` (macro, line 19)
  - `VARLINK_ERROR_MACHINE_GROUP_IN_HOST_RANGE` (macro, line 20)
  - `VARLINK_DISPATCH_MACHINE_LOOKUP_FIELDS` (macro, line 21)

## src/machine/machine.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `machine_new` (function, line 48) `int machine_new(MachineClass class, const char *name, Machine **ret)`
  - `machine_link` (function, line 79) `int machine_link(Manager *manager, Machine *machine)`
  - `machine_free` (function, line 107) `Machine* machine_free(Machine *m)`
  - `machine_save` (function, line 160) `int machine_save(Machine *m)`
  - `FOREACH_ARRAY` (function, line 235) `FOREACH_ARRAY(ifi, m->netif, m->n_netif)`
  - `machine_unlink` (function, line 266) `static void machine_unlink(Machine *m)`
  - `parse_pid_and_pidfdid` (function, line 278) `static void parse_pid_and_pidfdid(
                PidRef *pidref,
                const char *pi...`
  - `machine_load` (function, line 310) `int machine_load(Machine *m)`
  - `machine_start_scope` (function, line 415) `static int machine_start_scope(
                Machine *machine,
                bool allow_pidf...`
  - `machine_ensure_scope` (function, line 527) `static int machine_ensure_scope(Machine *m, sd_bus_message *properties, sd_bus_error *error)`
  - `machine_dispatch_leader_pidfd` (function, line 550) `static int machine_dispatch_leader_pidfd(sd_event_source *s, int fd, unsigned revents, void *user...`
  - `machine_dispatch_supervisor_pidfd` (function, line 559) `static int machine_dispatch_supervisor_pidfd(sd_event_source *s, int fd, unsigned revents, void *...`
  - `machine_watch_pidfd` (function, line 568) `static int machine_watch_pidfd(Machine *m, PidRef *pidref, sd_event_source **source, sd_event_io_...`
  - `machine_dispatch_cgroup_empty` (function, line 592) `static int machine_dispatch_cgroup_empty(sd_event_source *s, const struct inotify_event *event, v...`
  - `machine_watch_cgroup` (function, line 608) `static int machine_watch_cgroup(Machine *m)`
  - `machine_start` (function, line 629) `int machine_start(Machine *m, sd_bus_message *properties, sd_bus_error *error)`
  - `machine_stop` (function, line 682) `int machine_stop(Machine *m)`
  - `machine_finalize` (function, line 718) `int machine_finalize(Machine *m)`
  - `machine_may_gc` (function, line 744) `bool machine_may_gc(Machine *m, bool drop_not_started)`
  - `machine_add_to_gc_queue` (function, line 794) `void machine_add_to_gc_queue(Machine *m)`
  - `machine_get_state` (function, line 806) `MachineState machine_get_state(Machine *m)`
  - `machine_kill` (function, line 821) `int machine_kill(Machine *m, KillWhom whom, int signo)`
  - `machine_openpt` (function, line 848) `int machine_openpt(Machine *m, int flags, char **ret_peer)`
  - `machine_bus_new` (function, line 867) `static int machine_bus_new(Machine *m, sd_bus_error *error, sd_bus **ret)`
  - `machine_start_getty` (function, line 910) `int machine_start_getty(Machine *m, const char *ptmx_name, sd_bus_error *error)`
  - `machine_start_shell` (function, line 937) `int machine_start_shell(
                Machine *m,
                int ptmx_fd,
               ...`
  - `machine_default_shell_args` (function, line 1103) `char** machine_default_shell_args(const char *user)`
  - `machine_copy_from_to_operation` (function, line 1133) `int machine_copy_from_to_operation(
                Manager *manager,
                Machine *ma...`
  - `machine_release_unit` (function, line 1256) `void machine_release_unit(Machine *m)`
  - `machine_get_uid_shift` (function, line 1286) `int machine_get_uid_shift(Machine *m, uid_t *ret)`
  - `machine_owns_uid_internal` (function, line 1380) `static int machine_owns_uid_internal(
                Machine *machine,
                const cha...`
  - `machine_owns_uid` (function, line 1445) `int machine_owns_uid(Machine *machine, uid_t uid, uid_t *ret_internal_uid)`
  - `machine_owns_gid` (function, line 1449) `int machine_owns_gid(Machine *machine, gid_t gid, gid_t *ret_internal_gid)`
  - `machine_translate_uid_internal` (function, line 1453) `static int machine_translate_uid_internal(
                Machine *machine,
                cons...`
  - `machine_translate_uid` (function, line 1508) `int machine_translate_uid(Machine *machine, gid_t uid, gid_t *ret_host_uid)`
  - `machine_translate_gid` (function, line 1512) `int machine_translate_gid(Machine *machine, gid_t gid, gid_t *ret_host_gid)`
  - `machine_open_root_directory` (function, line 1516) `int machine_open_root_directory(Machine *machine)`

## src/machine/machine.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Machine` (struct, line 36)
  - `should_acquire_metadata` (function, line 161) `inline static bool should_acquire_metadata(AcquireMetadata am)`
  - `machine_default_shell_path` (macro, line 130)

## src/machine/machinectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MachineStatusInfo` (struct, line 507)
  - `ImageStatusInfo` (struct, line 858)
  - `PoolStatusInfo` (struct, line 967)
  - `get_output_flags` (function, line 111) `static OutputFlags get_output_flags(void)`
  - `call_get_os_release` (function, line 119) `static int call_get_os_release(sd_bus *bus, const char *method, const char *name, const char *que...`
  - `NULSTR_FOREACH` (function, line 150) `NULSTR_FOREACH(i, query)`
  - `FOREACH_ARRAY` (function, line 168) `FOREACH_ARRAY(i, res, n_fields)`
  - `call_get_addresses` (function, line 177) `static int call_get_addresses(
                sd_bus *bus,
                const char *name,
   ...`
  - `show_table` (function, line 248) `static int show_table(Table *table, const char *word)`
  - `verb_list_machines` (function, line 279) `static int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 356) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_unit_cgroup` (function, line 416) `static int show_unit_cgroup(
                sd_bus *bus,
                const char *unit,
     ...`
  - `print_os_release` (function, line 464) `static int print_os_release(sd_bus *bus, const char *method, const char *name, const char *prefix)`
  - `print_uid_shift` (function, line 482) `static int print_uid_shift(sd_bus *bus, const char *name)`
  - `machine_status_info_done` (function, line 524) `static void machine_status_info_done(MachineStatusInfo *info)`
  - `print_process_info` (function, line 532) `static void print_process_info(const char *field, pid_t pid, uint64_t pidfdid)`
  - `print_machine_status_info` (function, line 558) `static void print_machine_status_info(sd_bus *bus, MachineStatusInfo *i)`
  - `map_netif` (function, line 656) `static int map_netif(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, voi...`
  - `show_machine_info` (function, line 677) `static int show_machine_info(const char *verb, sd_bus *bus, const char *path, bool *new_line)`
  - `show_machine_properties` (function, line 728) `static int show_machine_properties(sd_bus *bus, const char *path, bool *new_line)`
  - `verb_show_machine` (function, line 747) `static int verb_show_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_image_hostname` (function, line 787) `static int print_image_hostname(sd_bus *bus, const char *name)`
  - `print_image_machine_id` (function, line 806) `static int print_image_machine_id(sd_bus *bus, const char *name)`
  - `print_image_machine_info` (function, line 825) `static int print_image_machine_info(sd_bus *bus, const char *name)`
  - `print_image_status_info` (function, line 870) `static void print_image_status_info(sd_bus *bus, ImageStatusInfo *i)`
  - `show_image_info` (function, line 921) `static int show_image_info(sd_bus *bus, const char *path, bool *new_line)`
  - `print_pool_status_info` (function, line 972) `static void print_pool_status_info(sd_bus *bus, PoolStatusInfo *i)`
  - `show_pool_info` (function, line 983) `static int show_pool_info(sd_bus *bus)`
  - `show_image_properties` (function, line 1019) `static int show_image_properties(sd_bus *bus, const char *path, bool *new_line)`
  - `verb_show_image` (function, line 1038) `static int verb_show_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_machine` (function, line 1082) `static int verb_kill_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reboot_machine` (function, line 1107) `static int verb_reboot_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_poweroff_machine` (function, line 1120) `static int verb_poweroff_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_terminate_machine` (function, line 1127) `static int verb_terminate_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `select_copy_method` (function, line 1143) `static const char *select_copy_method(bool copy_from, bool force)`
  - `verb_copy_files` (function, line 1150) `static int verb_copy_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_bind_mount` (function, line 1205) `static int verb_bind_mount(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_machine_removed` (function, line 1230) `static int on_machine_removed(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `process_forward` (function, line 1249) `static int process_forward(sd_event *event, sd_bus_slot *machine_removed_slot, int master, PTYFor...`
  - `parse_machine_uid` (function, line 1303) `static int parse_machine_uid(const char *spec, const char **machine, char **uid)`
  - `verb_login_machine` (function, line 1338) `static int verb_login_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_shell_machine` (function, line 1389) `static int verb_shell_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_STRING` (function, line 1412) `FOREACH_STRING(v, "TERM=", "COLORTERM=", "NO_COLOR=")`
  - `normalize_nspawn_filename` (function, line 1477) `static int normalize_nspawn_filename(const char *name, char **ret_file)`
  - `get_settings_path` (function, line 1497) `static int get_settings_path(const char *name, char **ret_path)`
  - `FOREACH_STRING` (function, line 1501) `FOREACH_STRING(i, "/etc/systemd/nspawn", "/run/systemd/nspawn", "/var/lib/machines")`
  - `verb_edit_settings` (function, line 1517) `static int verb_edit_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1535) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_cat_settings` (function, line 1587) `static int verb_cat_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1599) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_remove_image` (function, line 1638) `static int verb_remove_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_rename_image` (function, line 1665) `static int verb_rename_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_clone_image` (function, line 1685) `static int verb_clone_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_read_only_image` (function, line 1709) `static int verb_read_only_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `image_exists` (function, line 1731) `static int image_exists(sd_bus *bus, const char *name)`
  - `make_service_name` (function, line 1749) `static int make_service_name(const char *name, char **ret)`
  - `verb_start_machine` (function, line 1767) `static int verb_start_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable_machine` (function, line 1823) `static int verb_enable_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_set_limit` (function, line 1919) `static int verb_set_limit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_clean_images` (function, line 1949) `static int verb_clean_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `chainload_importctl` (function, line 2003) `static int chainload_importctl(int argc, char *argv[])`
  - `help` (function, line 2050) `static int help(void)`
  - `verb_help` (function, line 2139) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 2143) `static int parse_argv(int argc, char *argv[])`
  - `disabled` (function, line 2226) `* reordering disabled (i.e. with the "-" prefix in the option string), looking for the first
    ...`
  - `machinectl_main` (function, line 2447) `static int machinectl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 2485) `static int run(int argc, char *argv[])`

## src/machine/machined-core.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_get_machine_by_pidref` (function, line 23) `int manager_get_machine_by_pidref(Manager *m, const PidRef *pidref, Machine **ret)`
  - `manager_add_machine` (function, line 61) `int manager_add_machine(Manager *m, const char *name, Machine **ret)`
  - `manager_find_machine_for_uid` (function, line 87) `int manager_find_machine_for_uid(Manager *m, uid_t uid, Machine **ret_machine, uid_t *ret_interna...`
  - `HASHMAP_FOREACH` (function, line 97) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_find_machine_for_gid` (function, line 122) `int manager_find_machine_for_gid(Manager *m, gid_t gid, Machine **ret_machine, gid_t *ret_interna...`
  - `HASHMAP_FOREACH` (function, line 129) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_gc` (function, line 154) `void manager_gc(Manager *m, bool drop_not_started)`
  - `on_deferred_gc` (function, line 180) `static int on_deferred_gc(sd_event_source *s, void *userdata)`
  - `manager_enqueue_gc` (function, line 185) `void manager_enqueue_gc(Manager *m)`
  - `machine_get_addresses` (function, line 209) `int machine_get_addresses(Machine *machine, struct local_address **ret_addresses)`
  - `FOREACH_ARRAY` (function, line 273) `FOREACH_ARRAY(a, addresses, n)`
  - `machine_get_os_release` (function, line 328) `int machine_get_os_release(Machine *machine, char ***ret_os_release)`
  - `image_flush_cache` (function, line 424) `static int image_flush_cache(sd_event_source *s, void *userdata)`
  - `manager_acquire_image` (function, line 433) `int manager_acquire_image(Manager *m, const char *name, Image **ret)`
  - `rename_image_and_update_cache` (function, line 478) `int rename_image_and_update_cache(Manager *m, Image *image, const char* new_name)`
  - `EXIT_NOT_FOUND` (macro, line 326)

## src/machine/machined-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_pool_path` (function, line 39) `static int property_get_pool_path(
                sd_bus *bus,
                const char *path,...`
  - `property_get_pool_usage` (function, line 59) `static int property_get_pool_usage(
                sd_bus *bus,
                const char *path...`
  - `property_get_pool_limit` (function, line 79) `static int property_get_pool_limit(
                sd_bus *bus,
                const char *path...`
  - `method_get_machine` (function, line 99) `static int method_get_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image` (function, line 123) `static int method_get_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_by_pid` (function, line 148) `static int method_get_machine_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_machines` (function, line 194) `static int method_list_machines(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 210) `HASHMAP_FOREACH(machine, m->machines)`
  - `machine_add_from_params` (function, line 233) `static int machine_add_from_params(
                Manager *manager,
                sd_bus_mess...`
  - `method_create_or_register_machine` (function, line 384) `static int method_create_or_register_machine(
                Manager *manager,
                s...`
  - `method_create_or_register_machine_ex` (function, line 488) `static int method_create_or_register_machine_ex(
                Manager *manager,
              ...`
  - `method_create_machine` (function, line 675) `static int method_create_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_register_machine` (function, line 707) `static int method_register_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `redirect_method_to_machine` (function, line 773) `static int redirect_method_to_machine(sd_bus_message *message, Manager *m, sd_bus_error *error, s...`
  - `method_unregister_machine` (function, line 793) `static int method_unregister_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_machine` (function, line 797) `static int method_terminate_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_machine` (function, line 801) `static int method_kill_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_addresses` (function, line 805) `static int method_get_machine_addresses(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_get_machine_ssh_info` (function, line 809) `static int method_get_machine_ssh_info(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_os_release` (function, line 813) `static int method_get_machine_os_release(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_list_images` (function, line 817) `static int method_list_images(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 839) `HASHMAP_FOREACH(image, images)`
  - `method_open_machine_pty` (function, line 864) `static int method_open_machine_pty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_login` (function, line 868) `static int method_open_machine_login(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_shell` (function, line 872) `static int method_open_machine_shell(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_bind_mount_machine` (function, line 876) `static int method_bind_mount_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_copy_machine` (function, line 880) `static int method_copy_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_root_directory` (function, line 884) `static int method_open_machine_root_directory(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_get_machine_uid_shift` (function, line 888) `static int method_get_machine_uid_shift(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `redirect_method_to_image` (function, line 892) `static int redirect_method_to_image(sd_bus_message *message, Manager *m, sd_bus_error *error, sd_...`
  - `method_remove_image` (function, line 917) `static int method_remove_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_rename_image` (function, line 921) `static int method_rename_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_clone_image` (function, line 925) `static int method_clone_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_mark_image_read_only` (function, line 929) `static int method_mark_image_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_hostname` (function, line 933) `static int method_get_image_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_machine_id` (function, line 937) `static int method_get_image_machine_id(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_machine_info` (function, line 941) `static int method_get_image_machine_info(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_get_image_os_release` (function, line 945) `static int method_get_image_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `clean_pool_done` (function, line 949) `static int clean_pool_done(Operation *operation, int child_error, sd_bus_error *error)`
  - `method_clean_pool` (function, line 998) `static int method_clean_pool(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_pool_limit` (function, line 1049) `static int method_set_pool_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_image_limit` (function, line 1098) `static int method_set_image_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_map_from_machine_user` (function, line 1102) `static int method_map_from_machine_user(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_map_to_machine_user` (function, line 1133) `static int method_map_to_machine_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_map_from_machine_group` (function, line 1161) `static int method_map_from_machine_group(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_map_to_machine_group` (function, line 1192) `static int method_map_to_machine_group(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_job_removed` (function, line 1456) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_properties_changed` (function, line 1497) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_unit_removed` (function, line 1526) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_reloading` (function, line 1548) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_unref_unit` (function, line 1572) `int manager_unref_unit(
                Manager *m,
                const char *unit,
           ...`
  - `manager_stop_unit` (function, line 1583) `int manager_stop_unit(Manager *manager, const char *unit, sd_bus_error *error, char **job)`
  - `manager_kill_unit` (function, line 1623) `int manager_kill_unit(Manager *manager, const char *unit, const char *subgroup, int signo, sd_bus...`
  - `manager_unit_is_active` (function, line 1633) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *reterr_error)`
  - `manager_job_is_active` (function, line 1681) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *reterr_error)`

## src/machine/machined-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machined-resolve-hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_make_machine_array` (function, line 20) `static int manager_make_machine_array(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 29) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_notify_hook_filters` (function, line 46) `int manager_notify_hook_filters(Manager *m)`
  - `vl_method_query_filter` (function, line 68) `int vl_method_query_filter(
                sd_varlink *link,
                sd_json_variant *pa...`
  - `vl_method_resolve_record` (function, line 105) `int vl_method_resolve_record(
                sd_varlink *link,
                sd_json_variant *...`
  - `DNS_QUESTION_FOREACH` (function, line 132) `DNS_QUESTION_FOREACH(key, p.question)`
  - `FOREACH_ARRAY` (function, line 148) `FOREACH_ARRAY(address, addresses, n_addresses)`

## src/machine/machined-resolve-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machined-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 35)
  - `MachineLookupParameters` (struct, line 502)
  - `params` (struct, line 664)
  - `build_user_json` (function, line 44) `static int build_user_json(const char *user_name, uid_t uid, const char *real_name, sd_json_varia...`
  - `user_match_lookup_parameters` (function, line 63) `static bool user_match_lookup_parameters(LookupParameters *p, const char *name, uid_t uid)`
  - `user_lookup_uid` (function, line 75) `static int user_lookup_uid(Manager *m, uid_t uid, char **ret_name, char **ret_real_name)`
  - `user_lookup_name` (function, line 114) `static int user_lookup_name(Manager *m, const char *name, uid_t *ret_uid, char **ret_real_name)`
  - `vl_method_get_user_record` (function, line 164) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 216) `static int build_group_json(const char *group_name, gid_t gid, const char *description, sd_json_v...`
  - `group_match_lookup_parameters` (function, line 231) `static bool group_match_lookup_parameters(LookupParameters *p, const char *name, gid_t gid)`
  - `group_lookup_gid` (function, line 243) `static int group_lookup_gid(Manager *m, gid_t gid, char **ret_name, char **ret_description)`
  - `group_lookup_name` (function, line 280) `static int group_lookup_name(Manager *m, const char *name, gid_t *ret_gid, char **ret_description)`
  - `vl_method_get_group_record` (function, line 330) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 382) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `json_build_local_addresses` (function, line 407) `static int json_build_local_addresses(const struct local_address *addresses, size_t n_addresses, ...`
  - `FOREACH_ARRAY` (function, line 414) `FOREACH_ARRAY(a, addresses, n_addresses)`
  - `list_machine_one_and_maybe_read_metadata` (function, line 428) `static int list_machine_one_and_maybe_read_metadata(sd_varlink *link, Machine *m, AcquireMetadata...`
  - `machine_lookup_parameters_done` (function, line 507) `static void machine_lookup_parameters_done(MachineLookupParameters *p)`
  - `vl_method_list` (function, line 515) `static int vl_method_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `HASHMAP_FOREACH` (function, line 556) `HASHMAP_FOREACH(machine, m->machines)`
  - `lookup_machine_and_call_method` (function, line 564) `static int lookup_machine_and_call_method(sd_varlink *link, sd_json_variant *parameters, sd_varli...`
  - `vl_method_unregister` (function, line 594) `static int vl_method_unregister(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_terminate` (function, line 598) `static int vl_method_terminate(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_copy_from` (function, line 602) `static int vl_method_copy_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_copy_to` (function, line 606) `static int vl_method_copy_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_open_root_directory` (function, line 610) `static int vl_method_open_root_directory(sd_varlink *link, sd_json_variant *parameters, sd_varlin...`
  - `list_image_one_and_maybe_read_metadata` (function, line 614) `static int list_image_one_and_maybe_read_metadata(Manager *m, sd_varlink *link, Image *image, Acq...`
  - `vl_method_list_images` (function, line 661) `static int vl_method_list_images(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `HASHMAP_FOREACH` (function, line 712) `HASHMAP_FOREACH(image, images)`
  - `manager_varlink_init_userdb` (function, line 720) `static int manager_varlink_init_userdb(Manager *m)`
  - `manager_varlink_init_machine` (function, line 761) `static int manager_varlink_init_machine(Manager *m)`
  - `on_resolve_hook_disconnect` (function, line 842) `static void on_resolve_hook_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_varlink_init_resolve_hook` (function, line 849) `static int manager_varlink_init_resolve_hook(Manager *m)`
  - `manager_varlink_init` (function, line 895) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 913) `void manager_varlink_done(Manager *m)`

## src/machine/machined-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/machine/machined.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 43) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_unref` (function, line 88) `static Manager* manager_unref(Manager *m)`
  - `manager_add_host_machine` (function, line 125) `static int manager_add_host_machine(Manager *m)`
  - `manager_enumerate_machines` (function, line 179) `static int manager_enumerate_machines(Manager *m)`
  - `FOREACH_DIRENT` (function, line 198) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_connect_bus` (function, line 226) `static int manager_connect_bus(Manager *m)`
  - `manager_startup` (function, line 297) `static int manager_startup(Manager *m)`
  - `check_idle` (function, line 326) `static bool check_idle(void *userdata)`
  - `run` (function, line 344) `static int run(int argc, char *argv[])`

## src/machine/machined.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)

## src/machine/operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `read_operation_errno` (function, line 19) `static int read_operation_errno(const siginfo_t *si, Operation *o)`
  - `operation_done` (function, line 41) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 99) `int operation_new(Manager *manager, Machine *machine, PidRef *child, int errno_fd, Operation **ret)`
  - `operation_free` (function, line 141) `Operation *operation_free(Operation *o)`
  - `operation_attach_bus_reply` (function, line 166) `void operation_attach_bus_reply(Operation *op, sd_bus_message *message)`
  - `operation_attach_varlink_reply` (function, line 175) `void operation_attach_varlink_reply(Operation *op, sd_varlink *link)`

## src/machine/operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 10)
  - `operation_new_with_bus_reply` (function, line 32) `static inline int operation_new_with_bus_reply(
                Manager *manager,
               ...`
  - `operation_new_with_varlink_reply` (function, line 55) `static inline int operation_new_with_varlink_reply(
                Manager *manager,
           ...`
  - `OPERATIONS_MAX` (macro, line 7)

## src/machine/test-machine-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char **argv)`
