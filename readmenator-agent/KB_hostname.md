# Subsystem: hostname

## src/hostname/hostnamectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 43)
  - `chassis_string_to_glyph` (function, line 76) `static const char* chassis_string_to_glyph(const char *chassis)`
  - `os_support_end_color` (function, line 96) `static const char *os_support_end_color(usec_t n, usec_t eol)`
  - `print_status_info` (function, line 113) `static int print_status_info(StatusInfo *i)`
  - `get_one_name` (function, line 385) `static int get_one_name(sd_bus *bus, const char* attr, char **ret)`
  - `show_all_names` (function, line 418) `static int show_all_names(sd_bus *bus)`
  - `get_hostname_based_on_flag` (function, line 539) `static int get_hostname_based_on_flag(sd_bus *bus)`
  - `verb_show_status` (function, line 552) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `set_simple_string_internal` (function, line 584) `static int set_simple_string_internal(sd_bus *bus, sd_bus_error *error, const char *target, const...`
  - `set_simple_string` (function, line 600) `static int set_simple_string(sd_bus *bus, const char *target, const char *method, const char *value)`
  - `verb_set_hostname` (function, line 604) `static int verb_set_hostname(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_hostname` (function, line 690) `static int verb_get_or_set_hostname(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_get_or_set_icon_name` (function, line 695) `static int verb_get_or_set_icon_name(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_chassis` (function, line 700) `static int verb_get_or_set_chassis(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_deployment` (function, line 705) `static int verb_get_or_set_deployment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_location` (function, line 710) `static int verb_get_or_set_location(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 715) `static int help(void)`
  - `verb_help` (function, line 755) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 759) `static int parse_argv(int argc, char *argv[])`
  - `hostnamectl_main` (function, line 846) `static int hostnamectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 867) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/string.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/hostname-setup.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`

## src/hostname/hostnamed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 84)
  - `context_reset` (function, line 102) `static void context_reset(Context *c, uint64_t mask)`
  - `context_reset` (function, line 114) `context_reset((c), INDEXES_TO_MASK(uint64_t, __VA_ARGS__))

static void context_destroy(Context *c)`
  - `context_read_etc_hostname` (function, line 129) `static void context_read_etc_hostname(Context *c)`
  - `context_read_machine_info` (function, line 161) `static void context_read_machine_info(Context *c)`
  - `context_read_os_release` (function, line 197) `static void context_read_os_release(Context *c)`
  - `use_dmi_data` (function, line 264) `static bool use_dmi_data(void)`
  - `context_acquire_dmi_device` (function, line 283) `static int context_acquire_dmi_device(Context *c)`
  - `context_acquire_acpi_device` (function, line 303) `static int context_acquire_acpi_device(Context *c)`
  - `context_acquire_device_tree` (function, line 320) `static int context_acquire_device_tree(Context *c)`
  - `string_is_safe_for_dbus` (function, line 337) `static bool string_is_safe_for_dbus(const char *s)`
  - `get_dmi_property` (function, line 349) `static int get_dmi_property(Context *c, const char *key, char **ret)`
  - `get_dmi_properties` (function, line 370) `static int get_dmi_properties(Context *c, const char * const * keys, char **ret)`
  - `STRV_FOREACH` (function, line 376) `STRV_FOREACH(k, keys)`
  - `get_chassis_asset_tag` (function, line 385) `static int get_chassis_asset_tag(Context *c, char **ret)`
  - `get_hardware_vendor` (function, line 389) `static int get_hardware_vendor(Context *c, char **ret)`
  - `get_hardware_model` (function, line 393) `static int get_hardware_model(Context *c, char **ret)`
  - `get_hardware_sku` (function, line 397) `static int get_hardware_sku(Context *c, char **ret)`
  - `get_hardware_version` (function, line 418) `static int get_hardware_version(Context *c, char **ret)`
  - `FOREACH_ARGUMENT` (function, line 429) `FOREACH_ARGUMENT(getter, get_hardware_model, get_hardware_sku)`
  - `get_sysattr` (function, line 445) `static int get_sysattr(sd_device *device, const char *key, char **ret)`
  - `get_dmi_sysattr` (function, line 465) `static int get_dmi_sysattr(Context *c, const char *key, char **ret)`
  - `get_device_tree_sysattr` (function, line 469) `static int get_device_tree_sysattr(Context *c, const char *key, char **ret)`
  - `get_hardware_serial` (function, line 473) `static int get_hardware_serial(Context *c, char **ret)`
  - `FOREACH_STRING` (function, line 479) `FOREACH_STRING(attr, "product_serial", "board_serial")`
  - `get_firmware_version` (function, line 488) `static int get_firmware_version(Context *c, char **ret)`
  - `get_firmware_vendor` (function, line 492) `static int get_firmware_vendor(Context *c, char **ret)`
  - `get_firmware_date` (function, line 496) `static int get_firmware_date(Context *c, usec_t *ret)`
  - `valid_chassis` (function, line 558) `static const char* valid_chassis(const char *chassis)`
  - `valid_deployment` (function, line 575) `static bool valid_deployment(const char *deployment)`
  - `fallback_chassis_by_virtualization` (function, line 581) `static const char* fallback_chassis_by_virtualization(void)`
  - `fallback_chassis_by_dmi` (function, line 596) `static const char* fallback_chassis_by_dmi(Context *c)`
  - `fallback_chassis_by_acpi` (function, line 661) `static const char* fallback_chassis_by_acpi(Context *c)`
  - `fallback_chassis_by_device_tree` (function, line 707) `static const char* fallback_chassis_by_device_tree(Context *c)`
  - `fallback_chassis` (function, line 733) `static const char* fallback_chassis(Context *c)`
  - `context_get_chassis` (function, line 743) `static char* context_get_chassis(Context *c)`
  - `context_fallback_icon_name` (function, line 762) `static char* context_fallback_icon_name(Context *c)`
  - `context_update_kernel_hostname` (function, line 774) `static int context_update_kernel_hostname(
                Context *c,
                const char...`
  - `unset_statp` (function, line 824) `static void unset_statp(struct stat **p)`
  - `context_write_data_static_hostname` (function, line 831) `static int context_write_data_static_hostname(Context *c)`
  - `context_write_data_machine_info` (function, line 857) `static int context_write_data_machine_info(Context *c)`
  - `property_get_hardware_property` (function, line 908) `static int property_get_hardware_property(
                sd_bus_message *reply,
               ...`
  - `property_get_hardware_vendor` (function, line 930) `static int property_get_hardware_vendor(
                sd_bus *bus,
                const char ...`
  - `property_get_hardware_model` (function, line 942) `static int property_get_hardware_model(
                sd_bus *bus,
                const char *...`
  - `property_get_hardware_sku` (function, line 954) `static int property_get_hardware_sku(
                sd_bus *bus,
                const char *pa...`
  - `property_get_hardware_version` (function, line 966) `static int property_get_hardware_version(
                sd_bus *bus,
                const char...`
  - `property_get_firmware_version` (function, line 978) `static int property_get_firmware_version(
                sd_bus *bus,
                const char...`
  - `property_get_firmware_vendor` (function, line 995) `static int property_get_firmware_vendor(
                sd_bus *bus,
                const char ...`
  - `property_get_firmware_date` (function, line 1012) `static int property_get_firmware_date(
                sd_bus *bus,
                const char *p...`
  - `property_get_chassis_asset_tag` (function, line 1029) `static int property_get_chassis_asset_tag(
                sd_bus *bus,
                const cha...`
  - `property_get_hostname` (function, line 1046) `static int property_get_hostname(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_static_hostname` (function, line 1071) `static int property_get_static_hostname(
                sd_bus *bus,
                const char ...`
  - `property_get_default_hostname` (function, line 1087) `static int property_get_default_hostname(
                sd_bus *bus,
                const char...`
  - `context_determine_hostname_source` (function, line 1105) `static void context_determine_hostname_source(Context *c)`
  - `property_get_hostname_source` (function, line 1137) `static int property_get_hostname_source(
                sd_bus *bus,
                const char ...`
  - `property_get_machine_info_field` (function, line 1154) `static int property_get_machine_info_field(
                sd_bus *bus,
                const ch...`
  - `property_get_os_release_field` (function, line 1183) `static int property_get_os_release_field(
                sd_bus *bus,
                const char...`
  - `property_get_os_support_end` (function, line 1204) `static int property_get_os_support_end(
                sd_bus *bus,
                const char *...`
  - `property_get_icon_name` (function, line 1224) `static int property_get_icon_name(
                sd_bus *bus,
                const char *path,...`
  - `property_get_chassis` (function, line 1250) `static int property_get_chassis(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_uname_field` (function, line 1269) `static int property_get_uname_field(
                sd_bus *bus,
                const char *pat...`
  - `property_get_machine_id` (function, line 1285) `static int property_get_machine_id(
                sd_bus *bus,
                const char *path...`
  - `property_get_boot_id` (function, line 1304) `static int property_get_boot_id(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_vsock_cid` (function, line 1323) `static int property_get_vsock_cid(
                sd_bus *bus,
                const char *path,...`
  - `validate_and_substitute_hostname` (function, line 1339) `static int validate_and_substitute_hostname(const char *name, char **ret_substituted, sd_bus_erro...`
  - `method_set_hostname` (function, line 1364) `static int method_set_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_static_hostname` (function, line 1413) `static int method_set_static_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `set_machine_info` (function, line 1478) `static int set_machine_info(Context *c, sd_bus_message *m, int prop, sd_bus_message_handler_t cb,...`
  - `method_set_pretty_hostname` (function, line 1561) `static int method_set_pretty_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_icon_name` (function, line 1565) `static int method_set_icon_name(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_chassis` (function, line 1569) `static int method_set_chassis(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_deployment` (function, line 1573) `static int method_set_deployment(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_location` (function, line 1577) `static int method_set_location(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_product_uuid` (function, line 1581) `static int method_get_product_uuid(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_hardware_serial` (function, line 1629) `static int method_get_hardware_serial(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_machine_info` (function, line 1655) `static int method_get_machine_info(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `FOREACH_ELEMENT` (function, line 1687) `FOREACH_ELEMENT(e, field_table)
                if (streq(field, e->name))`
  - `build_describe_response` (function, line 1714) `static int build_describe_response(Context *c, bool privileged, sd_json_variant **ret)`
  - `method_describe` (function, line 1829) `static int method_describe(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 1960) `static int connect_bus(Context *c)`
  - `vl_method_describe` (function, line 1990) `static int vl_method_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `connect_varlink` (function, line 2025) `static int connect_varlink(Context *c)`
  - `context_check_idle` (function, line 2071) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 2078) `static int run(int argc, char *argv[])`
  - `is` (function, line 1173) `* object is (which encapsulates the vtable registration), and then query the 'userdata' field * directly off it. */ assert_se(slot = sd_bus_get_current_slot(bus));`
  - `logic` (function, line 1691) `* fallback logic (e.g. DMI/chassis-based synthesis) is not applied here. For custom/unknown * fields, fall back to reading the file directly. */ context_read_machine_info(c);`
  - `VALID_DEPLOYMENT_CHARS` (macro, line 52) `#define VALID_DEPLOYMENT_CHARS`
  - `context_reset_many` (macro, line 113) `#define context_reset_many(c, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/constants.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/hostname-setup.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/shared/varlink-io.systemd.Hostname.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`
