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
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 24) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, image_type, ImageType);`
  - `assert` (function, line 37) `assert(message);`
  - `report_errno_and_exit` (function, line 71) `report_errno_and_exit(errno_pipe_fd[1], r);`
  - `TAKE_PIDREF` (function, line 79) `TAKE_PIDREF(child);`
  - `sd_bus_reply_method_return` (function, line 129) `return sd_bus_reply_method_return(message, NULL);`
  - `sd_bus_message_send` (function, line 332) `return sd_bus_message_send(reply);`
  - `bus_reply_pair_array` (function, line 350) `return bus_reply_pair_array(message, image->machine_info);`
  - `strjoin` (function, line 410) `return strjoin("/org/freedesktop/machine1/image/", e);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/os-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/machine/image-dbus.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/systemd/sd-bus.h`

## src/machine/image-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `image_bus_path` (function, line 7) `char* image_bus_path(const char *name);`
  - `bus_image_method_remove` (function, line 9) `int bus_image_method_remove(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_rename` (function, line 11) `int bus_image_method_rename(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_clone` (function, line 12) `int bus_image_method_clone(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_mark_read_only` (function, line 13) `int bus_image_method_mark_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_set_limit` (function, line 14) `int bus_image_method_set_limit(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_hostname` (function, line 15) `int bus_image_method_get_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_machine_id` (function, line 16) `int bus_image_method_get_machine_id(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_machine_info` (function, line 17) `int bus_image_method_get_machine_info(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_image_method_get_os_release` (function, line 18) `int bus_image_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `image_object` (variable, line 5) `extern const BusObjectImplementation image_object;`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-dbus.c`, `src/machine/machined-dbus.c`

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
  - `assert` (function, line 48) `assert(link);`
  - `sd_varlink_reply` (function, line 101) `return sd_varlink_reply(link, NULL);`
  - `report_errno_and_exit` (function, line 165) `report_errno_and_exit(errno_pipe_fd[1], r);`
  - `TAKE_PIDREF` (function, line 173) `TAKE_PIDREF(child);`
  - `TAKE_FD` (function, line 175) `TAKE_FD(errno_pipe_fd[0]);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 306) `SD_JSON_BUILD_PAIR_STRING("name", name), JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("usageExclusive", usage_exclusive, UINT64_MAX));`
  - `sd_varlink_error` (function, line 354) `return sd_varlink_error(operation->link, "io.systemd.MachineImage.NoSuchImage", NULL);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 379) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_image_clean_pool_mode, ImageCleanPoolMode, image_clean_pool_mode_from_string);`
  - `operation_attach_varlink_reply` (function, line 420) `operation_attach_varlink_reply(op, link);`
  - `IMAGE_UPDATE_PARAMETERS_NULL` (macro, line 27) `#define IMAGE_UPDATE_PARAMETERS_NULL`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/process-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/machine/image-varlink.h`, `src/machine/image.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/machine/image-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_update_image` (function, line 9) `int vl_method_update_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_clone_image` (function, line 11) `int vl_method_clone_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_remove_image` (function, line 12) `int vl_method_remove_image(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_set_pool_limit` (function, line 13) `int vl_method_set_pool_limit(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_clean_pool` (function, line 14) `int vl_method_clean_pool(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MACHINE_IMAGE_NO_SUCH_IMAGE` (macro, line 5) `#define VARLINK_ERROR_MACHINE_IMAGE_NO_SUCH_IMAGE`
  - `VARLINK_ERROR_MACHINE_IMAGE_TOO_MANY_OPERATIONS` (macro, line 7) `#define VARLINK_ERROR_MACHINE_IMAGE_TOO_MANY_OPERATIONS`
  - `VARLINK_ERROR_MACHINE_IMAGE_NOT_SUPPORTED` (macro, line 8) `#define VARLINK_ERROR_MACHINE_IMAGE_NOT_SUPPORTED`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-varlink.c`, `src/machine/machined-varlink.c`

## src/machine/image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clean_pool_read_first_entry` (function, line 20) `int clean_pool_read_first_entry(FILE *file, int child_error, sd_bus_error *error)`
  - `clean_pool_read_next_entry` (function, line 64) `int clean_pool_read_next_entry(FILE *file, char **ret_name, uint64_t *ret_usage)`
  - `image_clean_pool_operation` (function, line 95) `int image_clean_pool_operation(Manager *manager, ImageCleanPoolMode mode, Operation **ret_operation)`
  - `HASHMAP_FOREACH` (function, line 137) `HASHMAP_FOREACH(image, images)`
  - `assert` (function, line 25) `assert(file);`
  - `log_debug_errno` (function, line 35) `log_debug_errno(errno_or_else(EIO), "Received unexpected amount of %zu bytes: %m", n);`
  - `log_debug` (function, line 45) `log_debug("Child process exited with an error. We expected a name of the image which caused the failure in the tmp file, but it failed as well.");`
  - `sd_bus_error_set_errnof` (function, line 56) `return sd_bus_error_set_errnof(error, child_error, "Failed to remove image '%s': %m", name);`
  - `report_errno_and_exit` (function, line 126) `report_errno_and_exit(errno_pipe_fd[1], r);`
  - `_exit` (function, line 180) `_exit(EXIT_SUCCESS);`
  - `TAKE_FD` (function, line 191) `TAKE_FD(errno_pipe_fd[0]);`
  - `TAKE_PIDREF` (function, line 192) `TAKE_PIDREF(child);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 200) `DEFINE_STRING_TABLE_LOOKUP(image_clean_pool_mode, ImageCleanPoolMode);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/tmpfile-util.h`, `src/machine/image.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`

## src/machine/image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImageCleanPoolMode` (enum, line 6)
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 12) `DECLARE_STRING_TABLE_LOOKUP(image_clean_pool_mode, ImageCleanPoolMode);`
  - `image_clean_pool_operation` (function, line 14) `int image_clean_pool_operation(Manager *manager, ImageCleanPoolMode mode, Operation **ret_operation);`
  - `clean_pool_read_first_entry` (function, line 16) `int clean_pool_read_first_entry(FILE *file, int child_error, sd_bus_error *error);`
  - `clean_pool_read_next_entry` (function, line 17) `int clean_pool_read_next_entry(FILE *file, char **ret_name, uint64_t *ret_usage);`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machined-dbus.c`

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
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 29) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_class, machine_class, MachineClass);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 31) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", Machine, machine_get_state, machine_state_to_string);`
  - `assert` (function, line 43) `assert(bus);`
  - `assert_cc` (function, line 46) `assert_cc(sizeof(int) == sizeof(int32_t));`
  - `sd_bus_message_append_array` (function, line 48) `return sd_bus_message_append_array(reply, 'i', m->netif, m->n_netif * sizeof(int));`
  - `sd_bus_reply_method_return` (function, line 82) `return sd_bus_reply_method_return(message, NULL);`
  - `sd_bus_message_send` (function, line 217) `return sd_bus_message_send(reply);`
  - `bus_reply_pair_array` (function, line 256) `return bus_reply_pair_array(message, l);`
  - `operation_attach_bus_reply` (function, line 612) `operation_attach_bus_reply(op, message);`
  - `strjoin` (function, line 737) `return strjoin("/org/freedesktop/machine1/machine/", e);`
  - `sd_bus_emit_signal` (function, line 883) `return sd_bus_emit_signal( m->manager->api_bus, "/org/freedesktop/machine1", "org.freedesktop.machine1.Manager", signal_name, "so", m->name, p);`
  - `machine_save` (function, line 908) `machine_save(m);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/machine/machine-dbus.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/copy.h`, `src/shared/local-addresses.h`, `src/shared/mount-util.h`, `src/systemd/sd-bus.h`

## src/machine/machine-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `machine_bus_path` (function, line 12) `char* machine_bus_path(Machine *m);`
  - `bus_machine_method_unregister` (function, line 14) `int bus_machine_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error);`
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
  - `machine_send_signal` (function, line 28) `int machine_send_signal(Machine *m, const char *signal_name);`
  - `machine_send_create_reply` (function, line 30) `int machine_send_create_reply(Machine *m, sd_bus_error *error);`
  - `machine_object` (variable, line 10) `extern const BusObjectImplementation machine_object;`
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
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 26) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_machine_class, MachineClass, machine_class_from_string);`
  - `assert` (function, line 33) `assert(variant);`
  - `pidref_done` (function, line 65) `pidref_done(pidref);`
  - `free_and_replace` (function, line 102) `free_and_replace(m->netif, netif);`
  - `TAKE_PTR` (function, line 221) `TAKE_PTR(machine);`
  - `sd_varlink_reply` (function, line 222) `return sd_varlink_reply(link, NULL);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 446) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(machine_open_mode, MachineOpenMode);`
  - `strv_free` (function, line 463) `strv_free(p->args);`
  - `assert_not_reached` (function, line 475) `default: assert_not_reached();`
  - `strv_new` (function, line 484) `case MACHINE_OPEN_MODE_TTY: return strv_new("machine", machine_name);`
  - `TAKE_FD` (function, line 635) `TAKE_FD(ptmx_fd);`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 640) `SD_JSON_BUILD_PAIR_INTEGER("ptyFileDescriptor", ptmx_fd_idx), JSON_BUILD_PAIR_STRING_NON_EMPTY("ptyPath", ptmx_name));`
  - `JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL` (function, line 719) `JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("uid", converted_uid, UID_INVALID), JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("gid", converted_gid, GID_INVALID));`
  - `log_debug_errno` (function, line 785) `log_debug_errno(SYNTHETIC_ERRNO(ESRCH), "Mapping of UID %u and GID %u resulted in two different machines", p.uid, p.gid);`
  - `sd_varlink_error` (function, line 786) `return sd_varlink_error(link, VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE, NULL);`
  - `log_debug` (function, line 879) `log_debug("Can't bind mount on container '%s' with user namespacing applied", machine->name);`
  - `operation_attach_varlink_reply` (function, line 993) `operation_attach_varlink_reply(op, link);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/machine-varlink.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-polkit.h`, `src/shared/copy.h`, `src/shared/mount-util.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/machine/machine-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lookup_machine_by_name_or_pidref` (function, line 34) `int lookup_machine_by_name_or_pidref(sd_varlink *link, Manager *manager, const char *machine_name, const PidRef *pidref, Machine **ret_machine);`
  - `vl_method_register` (function, line 36) `int vl_method_register(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_unregister_internal` (function, line 38) `int vl_method_unregister_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_terminate_internal` (function, line 39) `int vl_method_terminate_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_kill` (function, line 40) `int vl_method_kill(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_open` (function, line 41) `int vl_method_open(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_map_from` (function, line 42) `int vl_method_map_from(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_map_to` (function, line 43) `int vl_method_map_to(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_bind_mount` (function, line 44) `int vl_method_bind_mount(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_copy_internal` (function, line 45) `int vl_method_copy_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata, bool copy_from);`
  - `vl_method_open_root_directory_internal` (function, line 46) `int vl_method_open_root_directory_internal(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE` (macro, line 7) `#define VARLINK_ERROR_MACHINE_NO_SUCH_MACHINE`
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
  - `VARLINK_DISPATCH_MACHINE_LOOKUP_FIELDS` (macro, line 21) `#define VARLINK_DISPATCH_MACHINE_LOOKUP_FIELDS(t)`
- Depends on: `src/machine/machine-forward.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/machine/machine-varlink.c`, `src/machine/machined-varlink.c`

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
  - `assert` (function, line 51) `assert(class < _MACHINE_CLASS_MAX);`
  - `free_and_replace` (function, line 95) `free_and_replace(machine->state_file, temp);`
  - `LIST_REMOVE` (function, line 117) `LIST_REMOVE(gc_queue, m->manager->machine_gc_queue, m);`
  - `pidref_done` (function, line 133) `pidref_done(&m->leader);`
  - `sd_bus_message_unref` (function, line 138) `sd_bus_message_unref(m->create_message);`
  - `free` (function, line 142) `free(m->name);`
  - `mfree` (function, line 157) `return mfree(m);`
  - `fprintf` (function, line 191) `fprintf(f, "# This is private data. Do not parse.\n" "NAME=%s\n" "UID=" UID_FMT "\n", m->name, m->uid);`
  - `env_file_fputs_assignment` (function, line 200) `env_file_fputs_assignment(f, "SCOPE=", m->unit);`
  - `fputs` (function, line 234) `fputs("NETIF=\"", f);`
  - `log_debug` (function, line 306) `log_debug("PID of %s got recycled, ignoring.", name);`
  - `log_warning_errno` (function, line 382) `log_warning_errno(r, "Failed to parse NETIF: %s", netif);`
  - `sd_bus_error_move` (function, line 513) `return sd_bus_error_move(error, &e);`
  - `free_and_strdup` (function, line 524) `return free_and_strdup(&machine->scope_job, job);`
  - `log_struct` (function, line 661) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_MACHINE_START_STR), LOG_ITEM("NAME=%s", m->name), LOG_ITEM("LEADER="PID_FMT, m->leader.pid), LOG_MESSAGE("New machine %s.", m->name));`
  - `machine_send_signal` (function, line 675) `machine_send_signal(m, "MachineNew");`
  - `log_error_errno` (function, line 710) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Don't know how to terminate machine '%s'.", m->name);`
  - `LIST_PREPEND` (function, line 800) `LIST_PREPEND(gc_queue, m->manager->machine_gc_queue, m);`
  - `manager_enqueue_gc` (function, line 803) `manager_enqueue_gc(m->manager);`
  - `pidref_kill` (function, line 831) `case KILL_LEADER: return pidref_kill(&m->leader, signo);`
  - `manager_kill_unit` (function, line 841) `return manager_kill_unit(m->manager, m->unit, m->subgroup, signo, /* error= */ NULL);`
  - `assert_not_reached` (function, line 843) `default: assert_not_reached();`
  - `openpt_allocate` (function, line 853) `case MACHINE_HOST: return openpt_allocate(flags, ret_peer);`
  - `openpt_allocate_in_namespace` (function, line 860) `return openpt_allocate_in_namespace(&m->leader, flags, ret_peer);`
  - `TAKE_PTR` (function, line 1130) `return TAKE_PTR(args);`
  - `log_debug_errno` (function, line 1201) `log_debug_errno(container_fd, "Failed to open container directory: %m");`
  - `report_errno_and_exit` (function, line 1202) `report_errno_and_exit(errno_pipe_fd[1], container_fd);`
  - `TAKE_FD` (function, line 1249) `TAKE_FD(errno_pipe_fd[0]);`
  - `TAKE_PIDREF` (function, line 1251) `TAKE_PIDREF(child);`
  - `xsprintf` (function, line 1310) `xsprintf(p, "/proc/" PID_FMT "/uid_map", m->leader.pid);`
  - `fclose` (function, line 1341) `fclose(f);`
  - `assert_cc` (function, line 1392) `assert_cc(sizeof(uid_t) == sizeof(gid_t));`
  - `_exit` (function, line 1581) `_exit(EXIT_SUCCESS);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1613) `DEFINE_STRING_TABLE_LOOKUP(machine_class, MachineClass);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 1637) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(acquire_metadata, AcquireMetadata, ACQUIRE_METADATA_YES);`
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
  - `LIST_HEAD` (function, line 97) `LIST_HEAD(Operation, operations);`
  - `LIST_FIELDS` (function, line 99) `LIST_FIELDS(Machine, gc_queue);`
  - `machine_new` (function, line 102) `int machine_new(MachineClass class, const char *name, Machine **ret);`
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
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 114) `DEFINE_TRIVIAL_CLEANUP_FUNC(Machine*, machine_free);`
  - `machine_release_unit` (function, line 116) `void machine_release_unit(Machine *m);`
  - `machine_get_state` (function, line 118) `MachineState machine_get_state(Machine *m);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 120) `DECLARE_STRING_TABLE_LOOKUP(machine_class, MachineClass);`
  - `machine_openpt` (function, line 126) `int machine_openpt(Machine *m, int flags, char **ret_peer);`
  - `machine_start_getty` (function, line 128) `int machine_start_getty(Machine *m, const char *ptmx_name, sd_bus_error *error);`
  - `machine_start_shell` (function, line 129) `int machine_start_shell(Machine *m, int ptmx_fd, const char *ptmx_name, const char *user, const char *path, char **args, char **env, sd_bus_error *error);`
  - `machine_default_shell_args` (function, line 131) `char** machine_default_shell_args(const char *user);`
  - `machine_copy_from_to_operation` (function, line 132) `int machine_copy_from_to_operation( Manager *manager, Machine *machine, const char *host_path, const char *container_path, bool copy_from_container, CopyFlags copy_flags, Operation **ret);`
  - `machine_get_uid_shift` (function, line 141) `int machine_get_uid_shift(Machine *m, uid_t *ret);`
  - `machine_owns_uid` (function, line 143) `int machine_owns_uid(Machine *m, uid_t host_uid, uid_t *ret_internal_uid);`
  - `machine_owns_gid` (function, line 145) `int machine_owns_gid(Machine *m, gid_t host_gid, gid_t *ret_internal_gid);`
  - `machine_translate_uid` (function, line 146) `int machine_translate_uid(Machine *m, uid_t internal_uid, uid_t *ret_host_uid);`
  - `machine_translate_gid` (function, line 148) `int machine_translate_gid(Machine *m, gid_t internal_gid, gid_t *ret_host_gid);`
  - `machine_open_root_directory` (function, line 149) `int machine_open_root_directory(Machine *machine);`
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
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 75) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(machine_runner, MachineRunner);`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 108) `STATIC_DESTRUCTOR_REGISTER(arg_property, strv_freep);`
  - `assert` (function, line 125) `assert(bus);`
  - `va_start` (function, line 166) `va_start(ap, query);`
  - `va_end` (function, line 173) `va_end(ap);`
  - `table_set_header` (function, line 259) `table_set_header(table, arg_legend);`
  - `printf` (function, line 273) `else printf("\n%zu %s listed.\n", table_get_rows(table) - 1, word);`
  - `pager_open` (function, line 286) `pager_open(arg_pager_flags);`
  - `table_set_ersatz_string` (function, line 297) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `show_cgroup_and_extra` (function, line 457) `show_cgroup_and_extra(cgroup, "\t\t ", c, &leader, leader > 0, get_output_flags());`
  - `log_error_errno` (function, line 460) `return log_error_errno(r, "Failed to dump process list: %s", bus_error_message(&error, r));`
  - `free` (function, line 528) `free(info->netif);`
  - `zero` (function, line 530) `zero(*info);`
  - `putchar` (function, line 555) `putchar('\n');`
  - `fputs` (function, line 565) `fputs(strna(i->name), stdout);`
  - `fputc` (function, line 607) `fputc(' ', stdout);`
  - `assert_cc` (function, line 662) `assert_cc(sizeof(int32_t) == sizeof(int));`
  - `FORMAT_TIMESTAMP` (function, line 899) `FORMAT_TIMESTAMP(i->crtime), FORMAT_TIMESTAMP_RELATIVE(i->crtime));`
  - `log_info` (function, line 1261) `else log_info("Connected to machine %s. Press ^] three times within 1s to exit session.", name);`
  - `assert_se` (function, line 1282) `assert_se(!sd_bus_slot_set_userdata(machine_removed_slot, forward));`
  - `FLAGS_SET` (function, line 1289) `FLAGS_SET(flags, PTY_FORWARD_IGNORE_VHANGUP) && !pty_forward_vhangup_honored(forward);`
  - `log_debug` (function, line 1557) `log_debug("No existing settings file for machine '%s' found, creating a new file.", *name);`
  - `do_edit_files_and_install` (function, line 1584) `return do_edit_files_and_install(&context);`
  - `ask_password_agent_open_if_enabled` (function, line 1775) `ask_password_agent_open_if_enabled(arg_transport, arg_ask_password);`
  - `strv_new` (function, line 2011) `strv_new("importctl", "--class=machine");`
  - `version` (function, line 2265) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 2276) `SET_FLAG(arg_print_flags, BUS_PRINT_PROPERTY_SHOW_EMPTY, true);`
  - `assert_not_reached` (function, line 2424) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 2482) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 2489) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 2491) `log_setup();`
  - `journal_browse_prepare` (function, line 2496) `journal_browse_prepare();`
  - `DEFINE_MAIN_FUNCTION` (function, line 2514) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/env-util.h`, `src/basic/format-ifname.h`, `src/basic/format-util.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/override/net/if.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/machine/machine-dbus.h`, `src/shared/ask-password-agent.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/cgroup-show.h`, `src/shared/edit-util.h`, `src/shared/format-table.h`, `src/shared/import-util.h`, `src/shared/label-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/osc-context.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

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
  - `assert` (function, line 27) `assert(m);`
  - `pidref_done` (function, line 52) `pidref_done(&current);`
  - `machine_free` (function, line 77) `machine_free(machine);`
  - `log_debug` (function, line 166) `log_debug("Stopping machine '%s' due to GC.", machine->name);`
  - `machine_stop` (function, line 167) `machine_stop(machine);`
  - `machine_finalize` (function, line 175) `machine_finalize(machine);`
  - `log_debug_errno` (function, line 270) `log_debug_errno(n, "Failed to get local addresses: %m");`
  - `_exit` (function, line 271) `_exit(EXIT_FAILURE);`
  - `hashmap_clear` (function, line 429) `hashmap_clear(m->image_cache);`
  - `TAKE_PTR` (function, line 474) `TAKE_PTR(image);`
  - `assert_se` (function, line 487) `assert_se(hashmap_remove_value(m->image_cache, image->name, image));`
  - `EXIT_NOT_FOUND` (macro, line 326) `#define EXIT_NOT_FOUND`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/local-addresses.h`, `src/systemd/sd-event.h`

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
  - `assert` (function, line 51) `assert(bus);`
  - `sd_bus_message_append` (function, line 56) `return sd_bus_message_append(reply, "s", strempty(poolpath));`
  - `sd_bus_reply_method_return` (function, line 120) `return sd_bus_reply_method_return(message, "o", p);`
  - `assert_cc` (function, line 158) `assert_cc(sizeof(pid_t) == sizeof(uint32_t));`
  - `strempty` (function, line 220) `strempty(machine_class_to_string(machine->class)), machine->service, p);`
  - `sd_bus_message_send` (function, line 230) `return sd_bus_message_send(reply);`
  - `sd_bus_error_set` (function, line 292) `return sd_bus_error_set(error, SD_BUS_ERROR_ACCESS_DENIED, "Only root may register machines for other users");`
  - `assert_not_reached` (function, line 301) `default: assert_not_reached();`
  - `machine_add_to_gc_queue` (function, line 379) `fail: machine_add_to_gc_queue(m);`
  - `sd_bus_error_setf` (function, line 592) `return sd_bus_error_setf(error, SD_BUS_ERROR_INVALID_ARGS, "Unknown property '%s'", key);`
  - `method` (function, line 790) `return method(message, machine, error);`
  - `image_type_to_string` (function, line 848) `image_type_to_string(image->type), image_is_read_only(image), image->crtime, image->mtime, image->usage, p);`
  - `operation_attach_bus_reply` (function, line 1044) `operation_attach_bus_reply(operation, message);`
  - `bus_log_parse_error` (function, line 1468) `bus_log_parse_error(r);`
  - `machine_send_create_reply` (function, line 1486) `machine_send_create_reply(machine, &e);`
  - `machine_save` (function, line 1490) `machine_save(machine);`
  - `log_oom` (function, line 1515) `log_oom();`
  - `log_debug` (function, line 1565) `log_debug("System manager has been reloaded, rechecking machines...");`
  - `bus_call_method` (function, line 1580) `return bus_call_method(m->api_bus, bus_systemd_mgr, "UnrefUnit", error, NULL, "s", unit);`
  - `sd_bus_error_free` (function, line 1598) `sd_bus_error_free(error);`
  - `sd_bus_error_move` (function, line 1670) `sd_bus_error_move(reterr_error, &error);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/machine/image-dbus.h`, `src/machine/image.h`, `src/machine/machine-dbus.h`, `src/machine/machine.h`, `src/machine/machined-dbus.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`

## src/machine/machined-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_object` (variable, line 5) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machined-dbus.c`, `src/machine/machined.c`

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
  - `assert` (function, line 23) `assert(m);`
  - `sd_varlink_ref` (function, line 95) `sd_varlink_ref(link);`
  - `sd_varlink_reply` (function, line 188) `return sd_varlink_reply(link, /* parameters= */ NULL);`
  - `sd_varlink_replybo` (function, line 195) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_INTEGER("rcode", DNS_RCODE_SUCCESS), SD_JSON_BUILD_PAIR_VARIANT("answer", ja));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/machine.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/local-addresses.h`, `src/shared/resolve-hook-util.h`, `src/systemd/sd-json.h`

## src/machine/machined-resolve-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_query_filter` (function, line 5) `int vl_method_query_filter(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_resolve_record` (function, line 7) `int vl_method_resolve_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `manager_notify_hook_filters` (function, line 8) `int manager_notify_hook_filters(Manager *m);`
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
  - `assert` (function, line 46) `assert(user_name);`
  - `sd_json_buildo` (function, line 49) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR("record", SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_STRING("userName", user_name), SD_JSON_BUILD_PAIR_UNSIGNED("uid", uid), SD_JSON_BUILD_PAIR_UNSIGNED("g`
  - `sd_varlink_error` (function, line 197) `else return sd_varlink_error(link, "io.systemd.UserDatabase.EnumerationNotSupported", NULL);`
  - `sd_varlink_reply` (function, line 213) `return sd_varlink_reply(link, v);`
  - `JSON_BUILD_PAIR_UNSIGNED_NON_ZERO` (function, line 418) `JSON_BUILD_PAIR_UNSIGNED_NON_ZERO("ifindex", a->ifindex), SD_JSON_BUILD_PAIR_INTEGER("family", a->family), SD_JSON_BUILD_PAIR_BYTE_ARRAY("address", &a->address.bytes, FAMILY_ADDRESS_SIZE(a->family)));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 479) `SD_JSON_BUILD_PAIR_STRING("name", m->name), SD_JSON_BUILD_PAIR_CONDITION(!sd_id128_is_null(m->id), "id", SD_JSON_BUILD_ID128(m->id)), SD_JSON_BUILD_PAIR_STRING("class", machine_class_to_string(m->clas`
  - `pidref_done` (function, line 510) `pidref_done(&p->pidref);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 513) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_acquire_metadata, AcquireMetadata, acquire_metadata_from_string);`
  - `method` (function, line 591) `return method(link, parameters, flags, machine);`
  - `vl_method_copy_internal` (function, line 604) `return vl_method_copy_internal(link, parameters, flags, userdata, /* copy_from= */ true);`
  - `JSON_BUILD_PAIR_STRING_NON_EMPTY` (function, line 651) `JSON_BUILD_PAIR_STRING_NON_EMPTY("hostname", image->hostname), SD_JSON_BUILD_PAIR_CONDITION(!sd_id128_is_null(image->machine_id), "machineId", SD_JSON_BUILD_ID128(image->machine_id)), JSON_BUILD_PAIR_`
- Depends on: `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/machine/image-varlink.h`, `src/machine/machine-varlink.h`, `src/machine/machine.h`, `src/machine/machined-resolve-hook.h`, `src/machine/machined-varlink.h`, `src/machine/machined.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/shared/local-addresses.h`, `src/shared/varlink-io.systemd.Machine.h`, `src/shared/varlink-io.systemd.MachineImage.h`, `src/shared/varlink-io.systemd.Resolve.Hook.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/machine/machined-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 5) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
- Depends on: `src/machine/machine-forward.h`
- Imported by: `src/machine/machined-varlink.c`, `src/machine/machined.c`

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
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 41) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(machine_hash_ops, char, string_hash_func, string_compare_func, Machine, machine_free);`
  - `assert` (function, line 47) `assert(ret);`
  - `hashmap_free` (function, line 97) `hashmap_free(m->machines);`
  - `sd_event_source_unref` (function, line 106) `sd_event_source_unref(m->image_cache_defer_event);`
  - `sd_event_source_disable_unref` (function, line 108) `sd_event_source_disable_unref(m->deferred_gc_event_source);`
  - `manager_varlink_done` (function, line 112) `manager_varlink_done(m);`
  - `sd_bus_flush_close_unref` (function, line 116) `sd_bus_flush_close_unref(m->api_bus);`
  - `sd_event_unref` (function, line 119) `sd_event_unref(m->event);`
  - `free` (function, line 120) `free(m->state_dir);`
  - `mfree` (function, line 122) `return mfree(m);`
  - `dual_timestamp_from_boottime` (function, line 172) `dual_timestamp_from_boottime(&t->timestamp, 0);`
  - `log_error_errno` (function, line 195) `return log_error_errno(errno, "Failed to open '%s': %m", m->state_dir);`
  - `RET_GATHER` (function, line 215) `RET_GATHER(r, log_error_errno(k, "Failed to add machine by file name %s: %m", de->d_name));`
  - `machine_add_to_gc_queue` (function, line 218) `machine_add_to_gc_queue(machine);`
  - `manager_gc` (function, line 318) `manager_gc(m, false);`
  - `HASHMAP_FOREACH` (function, line 321) `HASHMAP_FOREACH(machine, m->machines) machine_start(machine, NULL, NULL);`
  - `hashmap_isempty` (function, line 341) `return hashmap_isempty(m->machines);`
  - `log_set_facility` (function, line 349) `log_set_facility(LOG_AUTH);`
  - `log_setup` (function, line 351) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 355) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), &scope, argc, argv);`
  - `umask` (function, line 361) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 393) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/include/musl/string.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/machine/machine.h`, `src/machine/machined-dbus.h`, `src/machine/machined-varlink.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/machine/machined.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)
  - `LIST_HEAD` (function, line 25) `LIST_HEAD(Machine, machine_gc_queue);`
  - `manager_add_machine` (function, line 41) `int manager_add_machine(Manager *m, const char *name, Machine **ret);`
  - `manager_get_machine_by_pidref` (function, line 43) `int manager_get_machine_by_pidref(Manager *m, const PidRef *pidref, Machine **ret);`
  - `match_reloading` (function, line 44) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_unit_removed` (function, line 46) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_properties_changed` (function, line 47) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_job_removed` (function, line 48) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `manager_stop_unit` (function, line 49) `int manager_stop_unit(Manager *manager, const char *unit, sd_bus_error *error, char **job);`
  - `manager_kill_unit` (function, line 51) `int manager_kill_unit(Manager *manager, const char *unit, const char *subgroup, int signo, sd_bus_error *error);`
  - `manager_unref_unit` (function, line 52) `int manager_unref_unit(Manager *m, const char *unit, sd_bus_error *error);`
  - `manager_unit_is_active` (function, line 53) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *reterr_error);`
  - `manager_job_is_active` (function, line 54) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *reterr_error);`
  - `manager_find_machine_for_uid` (function, line 55) `int manager_find_machine_for_uid(Manager *m, uid_t host_uid, Machine **ret_machine, uid_t *ret_internal_uid);`
  - `manager_find_machine_for_gid` (function, line 57) `int manager_find_machine_for_gid(Manager *m, gid_t host_gid, Machine **ret_machine, gid_t *ret_internal_gid);`
  - `manager_gc` (function, line 58) `void manager_gc(Manager *m, bool drop_not_started);`
  - `manager_enqueue_gc` (function, line 60) `void manager_enqueue_gc(Manager *m);`
  - `machine_get_addresses` (function, line 61) `int machine_get_addresses(Machine* machine, struct local_address **ret_addresses);`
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
  - `read_operation_errno` (function, line 19) `static int read_operation_errno(const siginfo_t *si, Operation *o)`
  - `operation_done` (function, line 41) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 99) `int operation_new(Manager *manager, Machine *machine, PidRef *child, int errno_fd, Operation **ret)`
  - `operation_free` (function, line 141) `Operation *operation_free(Operation *o)`
  - `operation_attach_bus_reply` (function, line 166) `void operation_attach_bus_reply(Operation *op, sd_bus_message *message)`
  - `operation_attach_varlink_reply` (function, line 175) `void operation_attach_varlink_reply(Operation *op, sd_varlink *link)`
  - `assert` (function, line 22) `assert(si);`
  - `log_debug` (function, line 47) `log_debug("Operation " PID_FMT " is now complete with code=%s status=%i", o->pidref.pid, sigchld_code_to_string(si->si_code), si->si_status);`
  - `pidref_done` (function, line 51) `pidref_done(&o->pidref);`
  - `assert_not_reached` (function, line 94) `assert_not_reached();`
  - `free` (function, line 121) `free(o);`
  - `LIST_PREPEND` (function, line 124) `LIST_PREPEND(operations, manager->operations, o);`
  - `sd_event_source_unref` (function, line 145) `sd_event_source_unref(o->event_source);`
  - `safe_close` (function, line 147) `safe_close(o->errno_fd);`
  - `pidref_done_sigkill_wait` (function, line 150) `pidref_done_sigkill_wait(&o->pidref);`
  - `sd_bus_message_unref` (function, line 152) `sd_bus_message_unref(o->message);`
  - `sd_varlink_unref` (function, line 154) `sd_varlink_unref(o->link);`
  - `LIST_REMOVE` (function, line 157) `LIST_REMOVE(operations, o->manager->operations, o);`
  - `mfree` (function, line 163) `return mfree(o);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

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
  - `int` (function, line 22) `int (*done)(Operation *o, int ret, sd_bus_error *error);`
  - `LIST_FIELDS` (function, line 23) `LIST_FIELDS(Operation, operations);`
  - `operation_new` (function, line 26) `int operation_new(Manager *manager, Machine *machine, PidRef *child, int errno_fd, Operation **ret);`
  - `operation_free` (function, line 28) `Operation *operation_free(Operation *o);`
  - `operation_attach_bus_reply` (function, line 29) `void operation_attach_bus_reply(Operation *op, sd_bus_message *message);`
  - `operation_attach_varlink_reply` (function, line 31) `void operation_attach_varlink_reply(Operation *op, sd_varlink *link);`
  - `OPERATIONS_MAX` (macro, line 7) `#define OPERATIONS_MAX`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/machine/machine-forward.h`
- Imported by: `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-dbus.c`, `src/machine/machined.c`, `src/machine/operation.c`

## src/machine/test-machine-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char **argv)`
  - `test_setup_logging` (function, line 8) `test_setup_logging(LOG_DEBUG);`
  - `test_table` (function, line 9) `test_table(KillWhom, kill_whom, KILL_WHOM);`
- Depends on: `src/machine/machine.h`, `src/shared/test-tables.h`, `src/shared/tests.h`
