# Subsystem: machine

## src/machine/image-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_image_method_remove` (function, line 27) `int bus_image_method_remove(
                sd_bus_message *message,
                void *userd...`
  - `bus_image_method_rename` (function, line 87) `int bus_image_method_rename(
                sd_bus_message *message,
                void *userd...`
  - `bus_image_method_clone` (function, line 133) `int bus_image_method_clone(
                sd_bus_message *message,
                void *userda...`
  - `bus_image_method_mark_read_only` (function, line 202) `int bus_image_method_mark_read_only(
                sd_bus_message *message,
                voi...`
  - `bus_image_method_set_limit` (function, line 244) `int bus_image_method_set_limit(
                sd_bus_message *message,
                void *us...`
  - `bus_image_method_get_hostname` (function, line 288) `int bus_image_method_get_hostname(
                sd_bus_message *message,
                void ...`
  - `bus_image_method_get_machine_id` (function, line 306) `int bus_image_method_get_machine_id(
                sd_bus_message *message,
                voi...`
  - `bus_image_method_get_machine_info` (function, line 336) `int bus_image_method_get_machine_info(
                sd_bus_message *message,
                v...`
  - `bus_image_method_get_os_release` (function, line 354) `int bus_image_method_get_os_release(
                sd_bus_message *message,
                voi...`
  - `image_object_find` (function, line 372) `static int image_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata...`
  - `image_bus_path` (function, line 402) `char* image_bus_path(const char *name)`
  - `image_node_enumerator` (function, line 414) `static int image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd...`
  - `HASHMAP_FOREACH` (function, line 429) `HASHMAP_FOREACH(image, images)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 25) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, image_type, ImageType);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/os-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/machine/image-dbus.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/systemd/sd-bus.h`

## src/machine/image-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `image_bus_path` (function, line 8) `char* image_bus_path(const char *name);`
  - `bus_image_method_remove` (function, line 10) `int bus_image_method_remove(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_rename` (function, line 11) `int bus_image_method_rename(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_clone` (function, line 12) `int bus_image_method_clone(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_mark_read_only` (function, line 13) `int bus_image_method_mark_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_set_limit` (function, line 14) `int bus_image_method_set_limit(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_hostname` (function, line 15) `int bus_image_method_get_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_machine_id` (function, line 16) `int bus_image_method_get_machine_id(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_machine_info` (function, line 17) `int bus_image_method_get_machine_info(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_os_release` (function, line 18) `int bus_image_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `image_object` (variable, line 6) `extern const BusObjectImplementation image_object;`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-dbus.c`, `src/machine/machined-dbus.c`

## src/machine/image-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ImageUpdateParameters` (struct, line 21)
  - `vl_method_update_image` (function, line 34) `int vl_method_update_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_clone_image` (function, line 105) `int vl_method_clone_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `vl_method_remove_image` (function, line 179) `int vl_method_remove_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_set_pool_limit` (function, line 247) `int vl_method_set_pool_limit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `clean_pool_list_one_image` (function, line 297) `static int clean_pool_list_one_image(sd_varlink *link, const char *name, uint64_t usage_exclusive...`
  - `clean_pool_done_internal` (function, line 317) `static int clean_pool_done_internal(Operation *operation, FILE *file, int child_error)`
  - `clean_pool_done` (function, line 358) `static int clean_pool_done(Operation *operation, int child_error, sd_bus_error *error)`
  - `vl_method_clean_pool` (function, line 382) `int vl_method_clean_pool(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 380) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_image_clean_pool_mode, ImageCleanPoolMode, image_clean_pool_mode_from_string);`
  - `IMAGE_UPDATE_PARAMETERS_NULL` (macro, line 28) `#define IMAGE_UPDATE_PARAMETERS_NULL`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/process-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/machine/image-varlink.h`, `src/machine/image.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/machine/image-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_update_image` (function, line 10) `int vl_method_update_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_clone_image` (function, line 11) `int vl_method_clone_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_remove_image` (function, line 12) `int vl_method_remove_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_set_pool_limit` (function, line 13) `int vl_method_set_pool_limit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_clean_pool` (function, line 14) `int vl_method_clean_pool(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MACHINE_IMAGE_NO_SUCH_IMAGE` (macro, line 6) `#define VARLINK_ERROR_MACHINE_IMAGE_NO_SUCH_IMAGE`
  - `VARLINK_ERROR_MACHINE_IMAGE_TOO_MANY_OPERATIONS` (macro, line 7) `#define VARLINK_ERROR_MACHINE_IMAGE_TOO_MANY_OPERATIONS`
  - `VARLINK_ERROR_MACHINE_IMAGE_NOT_SUPPORTED` (macro, line 8) `#define VARLINK_ERROR_MACHINE_IMAGE_NOT_SUPPORTED`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-varlink.c`, `src/machine/machined-varlink.c`

## src/machine/image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clean_pool_read_first_entry` (function, line 21) `int clean_pool_read_first_entry(FILE *file, int child_error, sd_bus_error *error)`
  - `clean_pool_read_next_entry` (function, line 65) `int clean_pool_read_next_entry(FILE *file, char **ret_name, uint64_t *ret_usage)`
  - `image_clean_pool_operation` (function, line 96) `int image_clean_pool_operation(Manager *manager, ImageCleanPoolMode mode, Operation **ret_operation)`
  - `HASHMAP_FOREACH` (function, line 137) `HASHMAP_FOREACH(image, images)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/tmpfile-util.h`, `src/machine/image.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`

## src/machine/image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImageCleanPoolMode` (enum, line 6)
  - `image_clean_pool_operation` (function, line 15) `int image_clean_pool_operation(Manager *manager, ImageCleanPoolMode mode, Operation **ret_operation);`
  - `clean_pool_read_first_entry` (function, line 16) `int clean_pool_read_first_entry(FILE *file, int child_error, sd_bus_error *error);`
  - `clean_pool_read_next_entry` (function, line 17) `int clean_pool_read_next_entry(FILE *file, char **ret_name, uint64_t *ret_usage);`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machined-dbus.c`

## src/machine/machine-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_netif` (function, line 33) `static int property_get_netif(
                sd_bus *bus,
                const char *path,
   ...`
  - `bus_machine_method_unregister` (function, line 52) `int bus_machine_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_terminate` (function, line 86) `int bus_machine_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_kill` (function, line 120) `int bus_machine_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_addresses` (function, line 172) `int bus_machine_method_get_addresses(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_ssh_info` (function, line 221) `int bus_machine_method_get_ssh_info(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_get_os_release` (function, line 242) `int bus_machine_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_pty` (function, line 260) `int bus_machine_method_open_pty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_login` (function, line 304) `int bus_machine_method_open_login(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_shell` (function, line 353) `int bus_machine_method_open_shell(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_bind_mount` (function, line 463) `int bus_machine_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_copy` (function, line 534) `int bus_machine_method_copy(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_machine_method_open_root_directory` (function, line 617) `int bus_machine_method_open_root_directory(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_machine_method_get_uid_shift` (function, line 653) `int bus_machine_method_get_uid_shift(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `machine_object_find` (function, line 678) `static int machine_object_find(sd_bus *bus, const char *path, const char *interface, void *userda...`
  - `machine_bus_path` (function, line 729) `char* machine_bus_path(Machine *m)`
  - `machine_node_enumerator` (function, line 741) `static int machine_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, ...`
  - `HASHMAP_FOREACH` (function, line 751) `HASHMAP_FOREACH(machine, m->machines)`
  - `machine_send_signal` (function, line 876) `int machine_send_signal(Machine *m, const char *signal_name)`
  - `machine_send_create_reply` (function, line 892) `int machine_send_create_reply(Machine *m, sd_bus_error *error)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 30) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_class, machine_class, MachineClass);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 31) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", Machine, machine_get_state, machine_state_to_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/machine/machine-dbus.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/copy.h`, `src/shared/local-addresses.h`, `src/shared/mount-util.h`, `src/systemd/sd-bus.h`

## src/machine/machine-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `machine_bus_path` (function, line 13) `char* machine_bus_path(Machine *m);`
  - `bus_machine_method_unregister` (function, line 15) `int bus_machine_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_terminate` (function, line 16) `int bus_machine_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_kill` (function, line 17) `int bus_machine_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_get_addresses` (function, line 18) `int bus_machine_method_get_addresses(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_get_ssh_info` (function, line 19) `int bus_machine_method_get_ssh_info(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_get_os_release` (function, line 20) `int bus_machine_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_open_pty` (function, line 21) `int bus_machine_method_open_pty(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_open_login` (function, line 22) `int bus_machine_method_open_login(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_open_shell` (function, line 23) `int bus_machine_method_open_shell(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_bind_mount` (function, line 24) `int bus_machine_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_copy` (function, line 25) `int bus_machine_method_copy(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_open_root_directory` (function, line 26) `int bus_machine_method_open_root_directory(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_machine_method_get_uid_shift` (function, line 27) `int bus_machine_method_get_uid_shift(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `machine_send_signal` (function, line 29) `int machine_send_signal(Machine *m, const char *signal_name);`
  - `machine_send_create_reply` (function, line 30) `int machine_send_create_reply(Machine *m, sd_bus_error *error);`
  - `machine_object` (variable, line 11) `extern const BusObjectImplementation machine_object;`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machine-dbus.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`

## src/machine/machine-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Machine` (type_alias, line 7) `typedef struct Machine Machine;`
  - `Manager` (type_alias, line 9) `typedef struct Manager Manager;`
  - `Operation` (type_alias, line 10) `typedef struct Operation Operation;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/machine/image-dbus.h`, `src/machine/image-varlink.h`, `src/machine/image.h`, `src/machine/machine-dbus.h`, `src/machine/machine-varlink.h`, `src/machine/machine.h`, `src/machine/machined-dbus.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined-varlink.h`, `src/machine/machined.h`, `src/machine/operation.h`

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
  - `MachineOpenMode` (enum, line 433)
  - `machine_name` (function, line 29) `static int machine_name(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flag...`
  - `machine_pidref` (function, line 50) `static int machine_pidref(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `machine_ifindices` (function, line 72) `static int machine_ifindices(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 89) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `machine_cid` (function, line 109) `static int machine_cid(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags...`
  - `vl_method_register` (function, line 126) `int vl_method_register(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `lookup_machine_by_name` (function, line 226) `static int lookup_machine_by_name(sd_varlink *link, Manager *manager, const char *machine_name, M...`
  - `lookup_machine_by_pidref` (function, line 245) `static int lookup_machine_by_pidref(sd_varlink *link, Manager *manager, const PidRef *pidref, Mac...`
  - `lookup_machine_by_name_or_pidref` (function, line 273) `int lookup_machine_by_name_or_pidref(sd_varlink *link, Manager *manager, const char *machine_name...`
  - `vl_method_unregister_internal` (function, line 309) `int vl_method_unregister_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `vl_method_terminate_internal` (function, line 335) `int vl_method_terminate_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `machine_kill_paramaters_done` (function, line 368) `static void machine_kill_paramaters_done(MachineKillParameters *p)`
  - `vl_method_kill` (function, line 374) `int vl_method_kill(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags...`
  - `machine_open_paramaters_done` (function, line 460) `static void machine_open_paramaters_done(MachineOpenParameters *p)`
  - `machine_open_polkit_action` (function, line 467) `inline static const char* machine_open_polkit_action(MachineOpenMode mode, MachineClass class)`
  - `machine_open_polkit_details` (function, line 480) `inline static char** machine_open_polkit_details(MachineOpenMode mode, const char *machine_name, ...`
  - `vl_method_open` (function, line 503) `int vl_method_open(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags...`
  - `machine_map_paramaters_done` (function, line 655) `static void machine_map_paramaters_done(MachineMapParameters *p)`
  - `vl_method_map_from` (function, line 660) `int vl_method_map_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `vl_method_map_to` (function, line 727) `int vl_method_map_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t fla...`
  - `machine_mount_paramaters_done` (function, line 815) `static void machine_mount_paramaters_done(MachineMountParameters *p)`
  - `vl_method_bind_mount` (function, line 821) `int vl_method_bind_mount(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `machine_copy_paramaters_done` (function, line 911) `static void machine_copy_paramaters_done(MachineCopyParameters *p)`
  - `copy_done` (function, line 917) `static int copy_done(Operation *operation, int ret, sd_bus_error *error)`
  - `vl_method_copy_internal` (function, line 931) `int vl_method_copy_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_open_root_directory_internal` (function, line 999) `int vl_method_open_root_directory_internal(sd_varlink *link, sd_json_variant *parameters, sd_varl...`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 27) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_machine_class, MachineClass, machine_class_from_string);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/machine-varlink.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-polkit.h`, `src/shared/copy.h`, `src/shared/mount-util.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/machine/machine-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lookup_machine_by_name_or_pidref` (function, line 35) `int lookup_machine_by_name_or_pidref(sd_varlink *link, Manager *manager, const char *machine_name, const PidRef *pidref, Machine **ret_machine);`
  - `vl_method_register` (function, line 37) `int vl_method_register(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_unregister_internal` (function, line 38) `int vl_method_unregister_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_terminate_internal` (function, line 39) `int vl_method_terminate_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_kill` (function, line 40) `int vl_method_kill(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_open` (function, line 41) `int vl_method_open(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_map_from` (function, line 42) `int vl_method_map_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_map_to` (function, line 43) `int vl_method_map_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_bind_mount` (function, line 44) `int vl_method_bind_mount(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_copy_internal` (function, line 45) `int vl_method_copy_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata, bool copy_from);`
  - `vl_method_open_root_directory_internal` (function, line 46) `int vl_method_open_root_directory_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE` (macro, line 8) `#define VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE`
  - `VARLINK_ERROR_MACHINE_EXISTS` (macro, line 9) `#define VARLINK_ERROR_MACHINE_EXISTS`
  - `VARLINK_ERROR_MACHINE_NO_PRIVATE_NETWORKING` (macro, line 10) `#define VARLINK_ERROR_MACHINE_NO_PRIVATE_NETWORKING`
  - `VARLINK_ERROR_MACHINE_NO_OS_RELEASE_INFORMATION` (macro, line 11) `#define VARLINK_ERROR_MACHINE_NO_OS_RELEASE_INFORMATION`
  - `VARLINK_ERROR_MACHINE_NO_UID_SHIFT` (macro, line 12) `#define VARLINK_ERROR_MACHINE_NO_UID_SHIFT`
  - `VARLINK_ERROR_MACHINE_NOT_AVAILABLE` (macro, line 13) `#define VARLINK_ERROR_MACHINE_NOT_AVAILABLE`
  - `VARLINK_ERROR_MACHINE_NOT_SUPPORTED` (macro, line 14) `#define VARLINK_ERROR_MACHINE_NOT_SUPPORTED`
  - `VARLINK_ERROR_MACHINE_TOO_MANY_OPERATIONS` (macro, line 15) `#define VARLINK_ERROR_MACHINE_TOO_MANY_OPERATIONS`
  - `VARLINK_ERROR_MACHINE_NO_IPC` (macro, line 16) `#define VARLINK_ERROR_MACHINE_NO_IPC`
  - `VARLINK_ERROR_MACHINE_NO_SUCH_USER` (macro, line 17) `#define VARLINK_ERROR_MACHINE_NO_SUCH_USER`
  - `VARLINK_ERROR_MACHINE_NO_SUCH_GROUP` (macro, line 18) `#define VARLINK_ERROR_MACHINE_NO_SUCH_GROUP`
  - `VARLINK_ERROR_MACHINE_USER_IN_HOST_RANGE` (macro, line 19) `#define VARLINK_ERROR_MACHINE_USER_IN_HOST_RANGE`
  - `VARLINK_ERROR_MACHINE_GROUP_IN_HOST_RANGE` (macro, line 20) `#define VARLINK_ERROR_MACHINE_GROUP_IN_HOST_RANGE`
  - `VARLINK_DISPATCH_MACHINE_LOOKUP_FIELDS` (macro, line 22) `#define VARLINK_DISPATCH_MACHINE_LOOKUP_FIELDS(t)`
- Depends on: `src/machine/machine-forward.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/machine/machine-varlink.c`, `src/machine/machined-varlink.c`

## src/machine/machine.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `machine_new` (function, line 49) `int machine_new(MachineClass class, const char *name, Machine **ret)`
  - `machine_link` (function, line 80) `int machine_link(Manager *manager, Machine *machine)`
  - `machine_free` (function, line 108) `Machine* machine_free(Machine *m)`
  - `machine_save` (function, line 161) `int machine_save(Machine *m)`
  - `FOREACH_ARRAY` (function, line 235) `FOREACH_ARRAY(ifi, m->netif, m->n_netif)`
  - `machine_unlink` (function, line 267) `static void machine_unlink(Machine *m)`
  - `parse_pid_and_pidfdid` (function, line 279) `static void parse_pid_and_pidfdid(
                PidRef *pidref,
                const char *pi...`
  - `machine_load` (function, line 311) `int machine_load(Machine *m)`
  - `machine_start_scope` (function, line 416) `static int machine_start_scope(
                Machine *machine,
                bool allow_pidf...`
  - `machine_ensure_scope` (function, line 528) `static int machine_ensure_scope(Machine *m, sd_bus_message *properties, sd_bus_error *error)`
  - `machine_dispatch_leader_pidfd` (function, line 551) `static int machine_dispatch_leader_pidfd(sd_event_source *s, int fd, unsigned revents, void *user...`
  - `machine_dispatch_supervisor_pidfd` (function, line 560) `static int machine_dispatch_supervisor_pidfd(sd_event_source *s, int fd, unsigned revents, void *...`
  - `machine_watch_pidfd` (function, line 569) `static int machine_watch_pidfd(Machine *m, PidRef *pidref, sd_event_source **source, sd_event_io_...`
  - `machine_dispatch_cgroup_empty` (function, line 593) `static int machine_dispatch_cgroup_empty(sd_event_source *s, const struct inotify_event *event, v...`
  - `machine_watch_cgroup` (function, line 609) `static int machine_watch_cgroup(Machine *m)`
  - `machine_start` (function, line 630) `int machine_start(Machine *m, sd_bus_message *properties, sd_bus_error *error)`
  - `machine_stop` (function, line 683) `int machine_stop(Machine *m)`
  - `machine_finalize` (function, line 719) `int machine_finalize(Machine *m)`
  - `machine_may_gc` (function, line 745) `bool machine_may_gc(Machine *m, bool drop_not_started)`
  - `machine_add_to_gc_queue` (function, line 795) `void machine_add_to_gc_queue(Machine *m)`
  - `machine_get_state` (function, line 807) `MachineState machine_get_state(Machine *m)`
  - `machine_kill` (function, line 822) `int machine_kill(Machine *m, KillWhom whom, int signo)`
  - `machine_openpt` (function, line 849) `int machine_openpt(Machine *m, int flags, char **ret_peer)`
  - `machine_bus_new` (function, line 868) `static int machine_bus_new(Machine *m, sd_bus_error *error, sd_bus **ret)`
  - `machine_start_getty` (function, line 911) `int machine_start_getty(Machine *m, const char *ptmx_name, sd_bus_error *error)`
  - `machine_start_shell` (function, line 938) `int machine_start_shell(
                Machine *m,
                int ptmx_fd,
               ...`
  - `machine_default_shell_args` (function, line 1104) `char** machine_default_shell_args(const char *user)`
  - `machine_copy_from_to_operation` (function, line 1134) `int machine_copy_from_to_operation(
                Manager *manager,
                Machine *ma...`
  - `machine_release_unit` (function, line 1257) `void machine_release_unit(Machine *m)`
  - `machine_get_uid_shift` (function, line 1287) `int machine_get_uid_shift(Machine *m, uid_t *ret)`
  - `machine_owns_uid_internal` (function, line 1381) `static int machine_owns_uid_internal(
                Machine *machine,
                const cha...`
  - `machine_owns_uid` (function, line 1446) `int machine_owns_uid(Machine *machine, uid_t uid, uid_t *ret_internal_uid)`
  - `machine_owns_gid` (function, line 1450) `int machine_owns_gid(Machine *machine, gid_t gid, gid_t *ret_internal_gid)`
  - `machine_translate_uid_internal` (function, line 1454) `static int machine_translate_uid_internal(
                Machine *machine,
                cons...`
  - `machine_translate_uid` (function, line 1509) `int machine_translate_uid(Machine *machine, gid_t uid, gid_t *ret_host_uid)`
  - `machine_translate_gid` (function, line 1513) `int machine_translate_gid(Machine *machine, gid_t gid, gid_t *ret_host_gid)`
  - `machine_open_root_directory` (function, line 1517) `int machine_open_root_directory(Machine *machine)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-range.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/override/sched.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/machine/machine-dbus.h`, `src/machine/machine.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/mkdir-label.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/machine/machine.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Machine` (struct, line 36)
  - `MachineState` (enum, line 12)
  - `MachineClass` (enum, line 20)
  - `KillWhom` (enum, line 28)
  - `AcquireMetadata` (enum, line 152)
  - `container` (type_alias, line 35) `typedef struct Machine { /* Note: machine objects registered with the --system instance can be allocated by privileged *and* * unprivileged clients. We generally do this to make DNS-style name resolution work, and since * that's a system-wide concept, the machine registrations need to be system-wide too. * * polkit manages access to machines registered by unprivileged clients. The general rule should be * that local users (i.e. those with a seat) may register machines, and do basic interaction with * their own machines without having to authenticate as administrator – however any more complex * (such as: copying files in + out of a container;`
  - `should_acquire_metadata` (function, line 161) `inline static bool should_acquire_metadata(AcquireMetadata am)`
  - `machine_new` (function, line 103) `int machine_new(MachineClass class, const char *name, Machine **ret);`
  - `machine_link` (function, line 104) `int machine_link(Manager *manager, Machine *machine);`
  - `machine_free` (function, line 105) `Machine* machine_free(Machine *m);`
  - `machine_may_gc` (function, line 106) `bool machine_may_gc(Machine *m, bool drop_not_started);`
  - `machine_add_to_gc_queue` (function, line 107) `void machine_add_to_gc_queue(Machine *m);`
  - `machine_start` (function, line 108) `int machine_start(Machine *m, sd_bus_message *properties, sd_bus_error *error);`
  - `machine_stop` (function, line 109) `int machine_stop(Machine *m);`
  - `machine_finalize` (function, line 110) `int machine_finalize(Machine *m);`
  - `machine_save` (function, line 111) `int machine_save(Machine *m);`
  - `machine_load` (function, line 112) `int machine_load(Machine *m);`
  - `machine_kill` (function, line 113) `int machine_kill(Machine *m, KillWhom whom, int signo);`
  - `machine_release_unit` (function, line 117) `void machine_release_unit(Machine *m);`
  - `machine_openpt` (function, line 127) `int machine_openpt(Machine *m, int flags, char **ret_peer);`
  - `machine_start_getty` (function, line 128) `int machine_start_getty(Machine *m, const char *ptmx_name, sd_bus_error *error);`
  - `machine_start_shell` (function, line 129) `int machine_start_shell(Machine *m, int ptmx_fd, const char *ptmx_name, const char *user, const char *path, char **args, char **env, sd_bus_error *error);`
  - `machine_default_shell_args` (function, line 131) `char** machine_default_shell_args(const char *user);`
  - `machine_copy_from_to_operation` (function, line 133) `int machine_copy_from_to_operation( Manager *manager, Machine *machine, const char *host_path, const char *container_path, bool copy_from_container, CopyFlags copy_flags, Operation **ret);`
  - `machine_get_uid_shift` (function, line 142) `int machine_get_uid_shift(Machine *m, uid_t *ret);`
  - `machine_owns_uid` (function, line 144) `int machine_owns_uid(Machine *m, uid_t host_uid, uid_t *ret_internal_uid);`
  - `machine_owns_gid` (function, line 145) `int machine_owns_gid(Machine *m, gid_t host_gid, gid_t *ret_internal_gid);`
  - `machine_translate_uid` (function, line 147) `int machine_translate_uid(Machine *m, uid_t internal_uid, uid_t *ret_host_uid);`
  - `machine_translate_gid` (function, line 148) `int machine_translate_gid(Machine *m, gid_t internal_gid, gid_t *ret_host_gid);`
  - `machine_open_root_directory` (function, line 150) `int machine_open_root_directory(Machine *machine);`
  - `machine_default_shell_path` (macro, line 130) `#define machine_default_shell_path()`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/time-util.h`, `src/machine/machine-forward.h`, `src/shared/copy.h`, `src/systemd/sd-id128.h`
- Imported by: `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/machine/operation.c`, `src/machine/test-machine-tables.c`

## src/machine/machinectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MachineStatusInfo` (struct, line 507)
  - `ImageStatusInfo` (struct, line 858)
  - `PoolStatusInfo` (struct, line 967)
  - `MachineRunner` (enum, line 64)
  - `get_output_flags` (function, line 112) `static OutputFlags get_output_flags(void)`
  - `call_get_os_release` (function, line 120) `static int call_get_os_release(sd_bus *bus, const char *method, const char *name, const char *que...`
  - `NULSTR_FOREACH` (function, line 150) `NULSTR_FOREACH(i, query)`
  - `FOREACH_ARRAY` (function, line 168) `FOREACH_ARRAY(i, res, n_fields)`
  - `call_get_addresses` (function, line 178) `static int call_get_addresses(
                sd_bus *bus,
                const char *name,
   ...`
  - `show_table` (function, line 249) `static int show_table(Table *table, const char *word)`
  - `verb_list_machines` (function, line 280) `static int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 357) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_unit_cgroup` (function, line 417) `static int show_unit_cgroup(
                sd_bus *bus,
                const char *unit,
     ...`
  - `print_os_release` (function, line 465) `static int print_os_release(sd_bus *bus, const char *method, const char *name, const char *prefix)`
  - `print_uid_shift` (function, line 483) `static int print_uid_shift(sd_bus *bus, const char *name)`
  - `machine_status_info_done` (function, line 525) `static void machine_status_info_done(MachineStatusInfo *info)`
  - `print_process_info` (function, line 533) `static void print_process_info(const char *field, pid_t pid, uint64_t pidfdid)`
  - `print_machine_status_info` (function, line 559) `static void print_machine_status_info(sd_bus *bus, MachineStatusInfo *i)`
  - `map_netif` (function, line 657) `static int map_netif(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, voi...`
  - `show_machine_info` (function, line 678) `static int show_machine_info(const char *verb, sd_bus *bus, const char *path, bool *new_line)`
  - `show_machine_properties` (function, line 729) `static int show_machine_properties(sd_bus *bus, const char *path, bool *new_line)`
  - `verb_show_machine` (function, line 748) `static int verb_show_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_image_hostname` (function, line 788) `static int print_image_hostname(sd_bus *bus, const char *name)`
  - `print_image_machine_id` (function, line 807) `static int print_image_machine_id(sd_bus *bus, const char *name)`
  - `print_image_machine_info` (function, line 826) `static int print_image_machine_info(sd_bus *bus, const char *name)`
  - `print_image_status_info` (function, line 871) `static void print_image_status_info(sd_bus *bus, ImageStatusInfo *i)`
  - `show_image_info` (function, line 922) `static int show_image_info(sd_bus *bus, const char *path, bool *new_line)`
  - `print_pool_status_info` (function, line 973) `static void print_pool_status_info(sd_bus *bus, PoolStatusInfo *i)`
  - `show_pool_info` (function, line 984) `static int show_pool_info(sd_bus *bus)`
  - `show_image_properties` (function, line 1020) `static int show_image_properties(sd_bus *bus, const char *path, bool *new_line)`
  - `verb_show_image` (function, line 1039) `static int verb_show_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_machine` (function, line 1083) `static int verb_kill_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reboot_machine` (function, line 1108) `static int verb_reboot_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_poweroff_machine` (function, line 1121) `static int verb_poweroff_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_terminate_machine` (function, line 1128) `static int verb_terminate_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `select_copy_method` (function, line 1144) `static const char *select_copy_method(bool copy_from, bool force)`
  - `verb_copy_files` (function, line 1151) `static int verb_copy_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_bind_mount` (function, line 1206) `static int verb_bind_mount(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_machine_removed` (function, line 1231) `static int on_machine_removed(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `process_forward` (function, line 1250) `static int process_forward(sd_event *event, sd_bus_slot *machine_removed_slot, int master, PTYFor...`
  - `parse_machine_uid` (function, line 1304) `static int parse_machine_uid(const char *spec, const char **machine, char **uid)`
  - `verb_login_machine` (function, line 1339) `static int verb_login_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_shell_machine` (function, line 1390) `static int verb_shell_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_STRING` (function, line 1412) `FOREACH_STRING(v, "TERM=", "COLORTERM=", "NO_COLOR=")`
  - `normalize_nspawn_filename` (function, line 1478) `static int normalize_nspawn_filename(const char *name, char **ret_file)`
  - `get_settings_path` (function, line 1498) `static int get_settings_path(const char *name, char **ret_path)`
  - `FOREACH_STRING` (function, line 1502) `FOREACH_STRING(i, "/etc/systemd/nspawn", "/run/systemd/nspawn", "/var/lib/machines")`
  - `verb_edit_settings` (function, line 1518) `static int verb_edit_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1536) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_cat_settings` (function, line 1588) `static int verb_cat_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1600) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_remove_image` (function, line 1639) `static int verb_remove_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_rename_image` (function, line 1666) `static int verb_rename_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_clone_image` (function, line 1686) `static int verb_clone_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_read_only_image` (function, line 1710) `static int verb_read_only_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `image_exists` (function, line 1732) `static int image_exists(sd_bus *bus, const char *name)`
  - `make_service_name` (function, line 1750) `static int make_service_name(const char *name, char **ret)`
  - `verb_start_machine` (function, line 1768) `static int verb_start_machine(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable_machine` (function, line 1824) `static int verb_enable_machine(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_set_limit` (function, line 1920) `static int verb_set_limit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_clean_images` (function, line 1950) `static int verb_clean_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `chainload_importctl` (function, line 2004) `static int chainload_importctl(int argc, char *argv[])`
  - `help` (function, line 2051) `static int help(void)`
  - `verb_help` (function, line 2140) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 2144) `static int parse_argv(int argc, char *argv[])`
  - `disabled` (function, line 2226) `* reordering disabled (i.e. with the "-" prefix in the option string), looking for the first
    ...`
  - `machinectl_main` (function, line 2448) `static int machinectl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 2486) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/env-util.h`, `src/basic/format-ifname.h`, `src/basic/format-util.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/override/net/if.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/machine/machine-dbus.h`, `src/shared/ask-password-agent.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/cgroup-show.h`, `src/shared/edit-util.h`, `src/shared/format-table.h`, `src/shared/import-util.h`, `src/shared/label-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/osc-context.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

## src/machine/machined-core.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_get_machine_by_pidref` (function, line 24) `int manager_get_machine_by_pidref(Manager *m, const PidRef *pidref, Machine **ret)`
  - `manager_add_machine` (function, line 62) `int manager_add_machine(Manager *m, const char *name, Machine **ret)`
  - `manager_find_machine_for_uid` (function, line 88) `int manager_find_machine_for_uid(Manager *m, uid_t uid, Machine **ret_machine, uid_t *ret_interna...`
  - `HASHMAP_FOREACH` (function, line 98) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_find_machine_for_gid` (function, line 123) `int manager_find_machine_for_gid(Manager *m, gid_t gid, Machine **ret_machine, gid_t *ret_interna...`
  - `HASHMAP_FOREACH` (function, line 130) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_gc` (function, line 155) `void manager_gc(Manager *m, bool drop_not_started)`
  - `on_deferred_gc` (function, line 181) `static int on_deferred_gc(sd_event_source *s, void *userdata)`
  - `manager_enqueue_gc` (function, line 186) `void manager_enqueue_gc(Manager *m)`
  - `machine_get_addresses` (function, line 210) `int machine_get_addresses(Machine *machine, struct local_address **ret_addresses)`
  - `FOREACH_ARRAY` (function, line 274) `FOREACH_ARRAY(a, addresses, n)`
  - `machine_get_os_release` (function, line 329) `int machine_get_os_release(Machine *machine, char ***ret_os_release)`
  - `image_flush_cache` (function, line 425) `static int image_flush_cache(sd_event_source *s, void *userdata)`
  - `manager_acquire_image` (function, line 434) `int manager_acquire_image(Manager *m, const char *name, Image **ret)`
  - `rename_image_and_update_cache` (function, line 479) `int rename_image_and_update_cache(Manager *m, Image *image, const char* new_name)`
  - `EXIT_NOT_FOUND` (macro, line 327) `#define EXIT_NOT_FOUND`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/local-addresses.h`, `src/systemd/sd-event.h`

## src/machine/machined-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_pool_path` (function, line 40) `static int property_get_pool_path(
                sd_bus *bus,
                const char *path,...`
  - `property_get_pool_usage` (function, line 60) `static int property_get_pool_usage(
                sd_bus *bus,
                const char *path...`
  - `property_get_pool_limit` (function, line 80) `static int property_get_pool_limit(
                sd_bus *bus,
                const char *path...`
  - `method_get_machine` (function, line 100) `static int method_get_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image` (function, line 124) `static int method_get_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_by_pid` (function, line 149) `static int method_get_machine_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_machines` (function, line 195) `static int method_list_machines(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 211) `HASHMAP_FOREACH(machine, m->machines)`
  - `machine_add_from_params` (function, line 234) `static int machine_add_from_params(
                Manager *manager,
                sd_bus_mess...`
  - `method_create_or_register_machine` (function, line 385) `static int method_create_or_register_machine(
                Manager *manager,
                s...`
  - `method_create_or_register_machine_ex` (function, line 489) `static int method_create_or_register_machine_ex(
                Manager *manager,
              ...`
  - `method_create_machine` (function, line 676) `static int method_create_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_register_machine` (function, line 708) `static int method_register_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `redirect_method_to_machine` (function, line 774) `static int redirect_method_to_machine(sd_bus_message *message, Manager *m, sd_bus_error *error, s...`
  - `method_unregister_machine` (function, line 794) `static int method_unregister_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_machine` (function, line 798) `static int method_terminate_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_machine` (function, line 802) `static int method_kill_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_addresses` (function, line 806) `static int method_get_machine_addresses(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_get_machine_ssh_info` (function, line 810) `static int method_get_machine_ssh_info(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_machine_os_release` (function, line 814) `static int method_get_machine_os_release(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_list_images` (function, line 818) `static int method_list_images(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 839) `HASHMAP_FOREACH(image, images)`
  - `method_open_machine_pty` (function, line 865) `static int method_open_machine_pty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_login` (function, line 869) `static int method_open_machine_login(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_shell` (function, line 873) `static int method_open_machine_shell(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_bind_mount_machine` (function, line 877) `static int method_bind_mount_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_copy_machine` (function, line 881) `static int method_copy_machine(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_open_machine_root_directory` (function, line 885) `static int method_open_machine_root_directory(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_get_machine_uid_shift` (function, line 889) `static int method_get_machine_uid_shift(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `redirect_method_to_image` (function, line 893) `static int redirect_method_to_image(sd_bus_message *message, Manager *m, sd_bus_error *error, sd_...`
  - `method_remove_image` (function, line 918) `static int method_remove_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_rename_image` (function, line 922) `static int method_rename_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_clone_image` (function, line 926) `static int method_clone_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_mark_image_read_only` (function, line 930) `static int method_mark_image_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_hostname` (function, line 934) `static int method_get_image_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_machine_id` (function, line 938) `static int method_get_image_machine_id(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_machine_info` (function, line 942) `static int method_get_image_machine_info(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_get_image_os_release` (function, line 946) `static int method_get_image_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `clean_pool_done` (function, line 950) `static int clean_pool_done(Operation *operation, int child_error, sd_bus_error *error)`
  - `method_clean_pool` (function, line 999) `static int method_clean_pool(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_pool_limit` (function, line 1050) `static int method_set_pool_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_image_limit` (function, line 1099) `static int method_set_image_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_map_from_machine_user` (function, line 1103) `static int method_map_from_machine_user(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_map_to_machine_user` (function, line 1134) `static int method_map_to_machine_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_map_from_machine_group` (function, line 1162) `static int method_map_from_machine_group(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_map_to_machine_group` (function, line 1193) `static int method_map_to_machine_group(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_job_removed` (function, line 1457) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_properties_changed` (function, line 1498) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_unit_removed` (function, line 1527) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_reloading` (function, line 1549) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_unref_unit` (function, line 1573) `int manager_unref_unit(
                Manager *m,
                const char *unit,
           ...`
  - `manager_stop_unit` (function, line 1584) `int manager_stop_unit(Manager *manager, const char *unit, sd_bus_error *error, char **job)`
  - `manager_kill_unit` (function, line 1624) `int manager_kill_unit(Manager *manager, const char *unit, const char *subgroup, int signo, sd_bus...`
  - `manager_unit_is_active` (function, line 1634) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *reterr_error)`
  - `manager_job_is_active` (function, line 1682) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *reterr_error)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/machine/image-dbus.h`, `src/machine/image.h`, `src/machine/machine-dbus.h`, `src/machine/machine.h`, `src/machine/machined-dbus.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`

## src/machine/machined-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_object` (variable, line 6) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machined-dbus.c`, `src/machine/machined.c`

## src/machine/machined-resolve-hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_make_machine_array` (function, line 21) `static int manager_make_machine_array(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 29) `HASHMAP_FOREACH(machine, m->machines)`
  - `manager_notify_hook_filters` (function, line 47) `int manager_notify_hook_filters(Manager *m)`
  - `vl_method_query_filter` (function, line 69) `int vl_method_query_filter(
                sd_varlink *link,
                sd_json_variant *pa...`
  - `vl_method_resolve_record` (function, line 106) `int vl_method_resolve_record(
                sd_varlink *link,
                sd_json_variant *...`
  - `DNS_QUESTION_FOREACH` (function, line 132) `DNS_QUESTION_FOREACH(key, p.question)`
  - `FOREACH_ARRAY` (function, line 148) `FOREACH_ARRAY(address, addresses, n_addresses)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/machine.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/local-addresses.h`, `src/shared/resolve-hook-util.h`, `src/systemd/sd-json.h`

## src/machine/machined-resolve-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_query_filter` (function, line 6) `int vl_method_query_filter(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_resolve_record` (function, line 7) `int vl_method_resolve_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `manager_notify_hook_filters` (function, line 9) `int manager_notify_hook_filters(Manager *m);`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machine.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`

## src/machine/machined-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 35)
  - `MachineLookupParameters` (struct, line 502)
  - `params` (struct, line 664)
  - `build_user_json` (function, line 45) `static int build_user_json(const char *user_name, uid_t uid, const char *real_name, sd_json_varia...`
  - `user_match_lookup_parameters` (function, line 64) `static bool user_match_lookup_parameters(LookupParameters *p, const char *name, uid_t uid)`
  - `user_lookup_uid` (function, line 76) `static int user_lookup_uid(Manager *m, uid_t uid, char **ret_name, char **ret_real_name)`
  - `user_lookup_name` (function, line 115) `static int user_lookup_name(Manager *m, const char *name, uid_t *ret_uid, char **ret_real_name)`
  - `vl_method_get_user_record` (function, line 165) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 217) `static int build_group_json(const char *group_name, gid_t gid, const char *description, sd_json_v...`
  - `group_match_lookup_parameters` (function, line 232) `static bool group_match_lookup_parameters(LookupParameters *p, const char *name, gid_t gid)`
  - `group_lookup_gid` (function, line 244) `static int group_lookup_gid(Manager *m, gid_t gid, char **ret_name, char **ret_description)`
  - `group_lookup_name` (function, line 281) `static int group_lookup_name(Manager *m, const char *name, gid_t *ret_gid, char **ret_description)`
  - `vl_method_get_group_record` (function, line 331) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 383) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `json_build_local_addresses` (function, line 408) `static int json_build_local_addresses(const struct local_address *addresses, size_t n_addresses, ...`
  - `FOREACH_ARRAY` (function, line 415) `FOREACH_ARRAY(a, addresses, n_addresses)`
  - `list_machine_one_and_maybe_read_metadata` (function, line 429) `static int list_machine_one_and_maybe_read_metadata(sd_varlink *link, Machine *m, AcquireMetadata...`
  - `machine_lookup_parameters_done` (function, line 508) `static void machine_lookup_parameters_done(MachineLookupParameters *p)`
  - `vl_method_list` (function, line 516) `static int vl_method_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `HASHMAP_FOREACH` (function, line 556) `HASHMAP_FOREACH(machine, m->machines)`
  - `lookup_machine_and_call_method` (function, line 565) `static int lookup_machine_and_call_method(sd_varlink *link, sd_json_variant *parameters, sd_varli...`
  - `vl_method_unregister` (function, line 595) `static int vl_method_unregister(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_terminate` (function, line 599) `static int vl_method_terminate(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_copy_from` (function, line 603) `static int vl_method_copy_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_copy_to` (function, line 607) `static int vl_method_copy_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_open_root_directory` (function, line 611) `static int vl_method_open_root_directory(sd_varlink *link, sd_json_variant *parameters, sd_varlin...`
  - `list_image_one_and_maybe_read_metadata` (function, line 615) `static int list_image_one_and_maybe_read_metadata(Manager *m, sd_varlink *link, Image *image, Acq...`
  - `vl_method_list_images` (function, line 662) `static int vl_method_list_images(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `HASHMAP_FOREACH` (function, line 712) `HASHMAP_FOREACH(image, images)`
  - `manager_varlink_init_userdb` (function, line 721) `static int manager_varlink_init_userdb(Manager *m)`
  - `manager_varlink_init_machine` (function, line 762) `static int manager_varlink_init_machine(Manager *m)`
  - `on_resolve_hook_disconnect` (function, line 843) `static void on_resolve_hook_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_varlink_init_resolve_hook` (function, line 850) `static int manager_varlink_init_resolve_hook(Manager *m)`
  - `manager_varlink_init` (function, line 896) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 914) `void manager_varlink_done(Manager *m)`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 514) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_acquire_metadata, AcquireMetadata, acquire_metadata_from_string);`
- Depends on: `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/image-varlink.h`, `src/machine/machine-varlink.h`, `src/machine/machine.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined-varlink.h`, `src/machine/machined.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/shared/local-addresses.h`, `src/shared/varlink-io.systemd.Machine.h`, `src/shared/varlink-io.systemd.MachineImage.h`, `src/shared/varlink-io.systemd.Resolve.Hook.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/machine/machined-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 6) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machined-varlink.c`, `src/machine/machined.c`

## src/machine/machined.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 44) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_unref` (function, line 89) `static Manager* manager_unref(Manager *m)`
  - `manager_add_host_machine` (function, line 126) `static int manager_add_host_machine(Manager *m)`
  - `manager_enumerate_machines` (function, line 180) `static int manager_enumerate_machines(Manager *m)`
  - `FOREACH_DIRENT` (function, line 199) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_connect_bus` (function, line 227) `static int manager_connect_bus(Manager *m)`
  - `manager_startup` (function, line 298) `static int manager_startup(Manager *m)`
  - `check_idle` (function, line 327) `static bool check_idle(void *userdata)`
  - `run` (function, line 345) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/include/musl/string.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/machine/machine.h`, `src/machine/machined-dbus.h`, `src/machine/machined-varlink.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/machine/machined.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)
  - `manager_add_machine` (function, line 42) `int manager_add_machine(Manager *m, const char *name, Machine **ret);`
  - `manager_get_machine_by_pidref` (function, line 43) `int manager_get_machine_by_pidref(Manager *m, const PidRef *pidref, Machine **ret);`
  - `match_reloading` (function, line 45) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_unit_removed` (function, line 46) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_properties_changed` (function, line 47) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_job_removed` (function, line 48) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `manager_stop_unit` (function, line 50) `int manager_stop_unit(Manager *manager, const char *unit, sd_bus_error *error, char **job);`
  - `manager_kill_unit` (function, line 51) `int manager_kill_unit(Manager *manager, const char *unit, const char *subgroup, int signo, sd_bus_error *error);`
  - `manager_unref_unit` (function, line 52) `int manager_unref_unit(Manager *m, const char *unit, sd_bus_error *error);`
  - `manager_unit_is_active` (function, line 53) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *reterr_error);`
  - `manager_job_is_active` (function, line 54) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *reterr_error);`
  - `manager_find_machine_for_uid` (function, line 56) `int manager_find_machine_for_uid(Manager *m, uid_t host_uid, Machine **ret_machine, uid_t *ret_internal_uid);`
  - `manager_find_machine_for_gid` (function, line 57) `int manager_find_machine_for_gid(Manager *m, gid_t host_gid, Machine **ret_machine, gid_t *ret_internal_gid);`
  - `manager_gc` (function, line 59) `void manager_gc(Manager *m, bool drop_not_started);`
  - `manager_enqueue_gc` (function, line 60) `void manager_enqueue_gc(Manager *m);`
  - `machine_get_addresses` (function, line 62) `int machine_get_addresses(Machine* machine, struct local_address **ret_addresses);`
  - `machine_get_os_release` (function, line 63) `int machine_get_os_release(Machine *machine, char ***ret_os_release);`
  - `manager_acquire_image` (function, line 64) `int manager_acquire_image(Manager *m, const char *name, Image **ret);`
  - `rename_image_and_update_cache` (function, line 65) `int rename_image_and_update_cache(Manager *m, Image *image, const char* new_name);`
- Depends on: `src/basic/list.h`, `src/basic/runtime-scope.h`, `src/machine/machine-forward.h`
- Imported by: `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/machine/operation.c`

## src/machine/operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `read_operation_errno` (function, line 20) `static int read_operation_errno(const siginfo_t *si, Operation *o)`
  - `operation_done` (function, line 42) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 100) `int operation_new(Manager *manager, Machine *machine, PidRef *child, int errno_fd, Operation **ret)`
  - `operation_free` (function, line 142) `Operation *operation_free(Operation *o)`
  - `operation_attach_bus_reply` (function, line 167) `void operation_attach_bus_reply(Operation *op, sd_bus_message *message)`
  - `operation_attach_varlink_reply` (function, line 176) `void operation_attach_varlink_reply(Operation *op, sd_varlink *link)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/machine/operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 10)
  - `operation_new_with_bus_reply` (function, line 33) `static inline int operation_new_with_bus_reply(
                Manager *manager,
               ...`
  - `operation_new_with_varlink_reply` (function, line 56) `static inline int operation_new_with_varlink_reply(
                Manager *manager,
           ...`
  - `operation_new` (function, line 27) `int operation_new(Manager *manager, Machine *machine, PidRef *child, int errno_fd, Operation **ret);`
  - `operation_free` (function, line 28) `Operation *operation_free(Operation *o);`
  - `operation_attach_bus_reply` (function, line 30) `void operation_attach_bus_reply(Operation *op, sd_bus_message *message);`
  - `operation_attach_varlink_reply` (function, line 31) `void operation_attach_varlink_reply(Operation *op, sd_varlink *link);`
  - `OPERATIONS_MAX` (macro, line 8) `#define OPERATIONS_MAX`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/machine/machine-forward.h`
- Imported by: `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-dbus.c`, `src/machine/machined.c`, `src/machine/operation.c`

## src/machine/test-machine-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char **argv)`
- Depends on: `src/machine/machine.h`, `src/shared/test-tables.h`, `src/shared/tests.h`
