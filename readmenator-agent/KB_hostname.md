# Subsystem: hostname

## src/hostname/hostnamectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 43)
  - `chassis_string_to_glyph` (function, line 75) `static const char* chassis_string_to_glyph(const char *chassis)`
  - `os_support_end_color` (function, line 95) `static const char *os_support_end_color(usec_t n, usec_t eol)`
  - `print_status_info` (function, line 112) `static int print_status_info(StatusInfo *i)`
  - `get_one_name` (function, line 384) `static int get_one_name(sd_bus *bus, const char* attr, char **ret)`
  - `show_all_names` (function, line 417) `static int show_all_names(sd_bus *bus)`
  - `get_hostname_based_on_flag` (function, line 538) `static int get_hostname_based_on_flag(sd_bus *bus)`
  - `verb_show_status` (function, line 551) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `set_simple_string_internal` (function, line 583) `static int set_simple_string_internal(sd_bus *bus, sd_bus_error *error, const char *target, const...`
  - `set_simple_string` (function, line 599) `static int set_simple_string(sd_bus *bus, const char *target, const char *method, const char *value)`
  - `verb_set_hostname` (function, line 603) `static int verb_set_hostname(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_hostname` (function, line 689) `static int verb_get_or_set_hostname(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_get_or_set_icon_name` (function, line 694) `static int verb_get_or_set_icon_name(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_chassis` (function, line 699) `static int verb_get_or_set_chassis(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_deployment` (function, line 704) `static int verb_get_or_set_deployment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_or_set_location` (function, line 709) `static int verb_get_or_set_location(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 714) `static int help(void)`
  - `verb_help` (function, line 754) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 758) `static int parse_argv(int argc, char *argv[])`
  - `hostnamectl_main` (function, line 845) `static int hostnamectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 866) `static int run(int argc, char *argv[])`

## src/hostname/hostnamed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 84)
  - `context_reset` (function, line 101) `static void context_reset(Context *c, uint64_t mask)`
  - `context_reset` (function, line 114) `context_reset((c), INDEXES_TO_MASK(uint64_t, __VA_ARGS__))

static void context_destroy(Context *c)`
  - `context_read_etc_hostname` (function, line 128) `static void context_read_etc_hostname(Context *c)`
  - `context_read_machine_info` (function, line 160) `static void context_read_machine_info(Context *c)`
  - `context_read_os_release` (function, line 196) `static void context_read_os_release(Context *c)`
  - `use_dmi_data` (function, line 263) `static bool use_dmi_data(void)`
  - `context_acquire_dmi_device` (function, line 282) `static int context_acquire_dmi_device(Context *c)`
  - `context_acquire_acpi_device` (function, line 302) `static int context_acquire_acpi_device(Context *c)`
  - `context_acquire_device_tree` (function, line 319) `static int context_acquire_device_tree(Context *c)`
  - `string_is_safe_for_dbus` (function, line 336) `static bool string_is_safe_for_dbus(const char *s)`
  - `get_dmi_property` (function, line 348) `static int get_dmi_property(Context *c, const char *key, char **ret)`
  - `get_dmi_properties` (function, line 369) `static int get_dmi_properties(Context *c, const char * const * keys, char **ret)`
  - `STRV_FOREACH` (function, line 375) `STRV_FOREACH(k, keys)`
  - `get_chassis_asset_tag` (function, line 384) `static int get_chassis_asset_tag(Context *c, char **ret)`
  - `get_hardware_vendor` (function, line 388) `static int get_hardware_vendor(Context *c, char **ret)`
  - `get_hardware_model` (function, line 392) `static int get_hardware_model(Context *c, char **ret)`
  - `get_hardware_sku` (function, line 396) `static int get_hardware_sku(Context *c, char **ret)`
  - `get_hardware_version` (function, line 417) `static int get_hardware_version(Context *c, char **ret)`
  - `FOREACH_ARGUMENT` (function, line 429) `FOREACH_ARGUMENT(getter, get_hardware_model, get_hardware_sku)`
  - `get_sysattr` (function, line 444) `static int get_sysattr(sd_device *device, const char *key, char **ret)`
  - `get_dmi_sysattr` (function, line 464) `static int get_dmi_sysattr(Context *c, const char *key, char **ret)`
  - `get_device_tree_sysattr` (function, line 468) `static int get_device_tree_sysattr(Context *c, const char *key, char **ret)`
  - `get_hardware_serial` (function, line 472) `static int get_hardware_serial(Context *c, char **ret)`
  - `FOREACH_STRING` (function, line 478) `FOREACH_STRING(attr, "product_serial", "board_serial")`
  - `get_firmware_version` (function, line 487) `static int get_firmware_version(Context *c, char **ret)`
  - `get_firmware_vendor` (function, line 491) `static int get_firmware_vendor(Context *c, char **ret)`
  - `get_firmware_date` (function, line 495) `static int get_firmware_date(Context *c, usec_t *ret)`
  - `valid_chassis` (function, line 557) `static const char* valid_chassis(const char *chassis)`
  - `valid_deployment` (function, line 574) `static bool valid_deployment(const char *deployment)`
  - `fallback_chassis_by_virtualization` (function, line 580) `static const char* fallback_chassis_by_virtualization(void)`
  - `fallback_chassis_by_dmi` (function, line 595) `static const char* fallback_chassis_by_dmi(Context *c)`
  - `fallback_chassis_by_acpi` (function, line 660) `static const char* fallback_chassis_by_acpi(Context *c)`
  - `fallback_chassis_by_device_tree` (function, line 706) `static const char* fallback_chassis_by_device_tree(Context *c)`
  - `fallback_chassis` (function, line 732) `static const char* fallback_chassis(Context *c)`
  - `context_get_chassis` (function, line 742) `static char* context_get_chassis(Context *c)`
  - `context_fallback_icon_name` (function, line 761) `static char* context_fallback_icon_name(Context *c)`
  - `context_update_kernel_hostname` (function, line 773) `static int context_update_kernel_hostname(
                Context *c,
                const char...`
  - `unset_statp` (function, line 823) `static void unset_statp(struct stat **p)`
  - `context_write_data_static_hostname` (function, line 830) `static int context_write_data_static_hostname(Context *c)`
  - `context_write_data_machine_info` (function, line 856) `static int context_write_data_machine_info(Context *c)`
  - `property_get_hardware_property` (function, line 907) `static int property_get_hardware_property(
                sd_bus_message *reply,
               ...`
  - `property_get_hardware_vendor` (function, line 929) `static int property_get_hardware_vendor(
                sd_bus *bus,
                const char ...`
  - `property_get_hardware_model` (function, line 941) `static int property_get_hardware_model(
                sd_bus *bus,
                const char *...`
  - `property_get_hardware_sku` (function, line 953) `static int property_get_hardware_sku(
                sd_bus *bus,
                const char *pa...`
  - `property_get_hardware_version` (function, line 965) `static int property_get_hardware_version(
                sd_bus *bus,
                const char...`
  - `property_get_firmware_version` (function, line 977) `static int property_get_firmware_version(
                sd_bus *bus,
                const char...`
  - `property_get_firmware_vendor` (function, line 994) `static int property_get_firmware_vendor(
                sd_bus *bus,
                const char ...`
  - `property_get_firmware_date` (function, line 1011) `static int property_get_firmware_date(
                sd_bus *bus,
                const char *p...`
  - `property_get_chassis_asset_tag` (function, line 1028) `static int property_get_chassis_asset_tag(
                sd_bus *bus,
                const cha...`
  - `property_get_hostname` (function, line 1045) `static int property_get_hostname(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_static_hostname` (function, line 1070) `static int property_get_static_hostname(
                sd_bus *bus,
                const char ...`
  - `property_get_default_hostname` (function, line 1086) `static int property_get_default_hostname(
                sd_bus *bus,
                const char...`
  - `context_determine_hostname_source` (function, line 1104) `static void context_determine_hostname_source(Context *c)`
  - `property_get_hostname_source` (function, line 1136) `static int property_get_hostname_source(
                sd_bus *bus,
                const char ...`
  - `property_get_machine_info_field` (function, line 1153) `static int property_get_machine_info_field(
                sd_bus *bus,
                const ch...`
  - `property_get_os_release_field` (function, line 1182) `static int property_get_os_release_field(
                sd_bus *bus,
                const char...`
  - `property_get_os_support_end` (function, line 1203) `static int property_get_os_support_end(
                sd_bus *bus,
                const char *...`
  - `property_get_icon_name` (function, line 1223) `static int property_get_icon_name(
                sd_bus *bus,
                const char *path,...`
  - `property_get_chassis` (function, line 1249) `static int property_get_chassis(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_uname_field` (function, line 1268) `static int property_get_uname_field(
                sd_bus *bus,
                const char *pat...`
  - `property_get_machine_id` (function, line 1284) `static int property_get_machine_id(
                sd_bus *bus,
                const char *path...`
  - `property_get_boot_id` (function, line 1303) `static int property_get_boot_id(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_vsock_cid` (function, line 1322) `static int property_get_vsock_cid(
                sd_bus *bus,
                const char *path,...`
  - `validate_and_substitute_hostname` (function, line 1338) `static int validate_and_substitute_hostname(const char *name, char **ret_substituted, sd_bus_erro...`
  - `method_set_hostname` (function, line 1363) `static int method_set_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_static_hostname` (function, line 1412) `static int method_set_static_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `set_machine_info` (function, line 1477) `static int set_machine_info(Context *c, sd_bus_message *m, int prop, sd_bus_message_handler_t cb,...`
  - `method_set_pretty_hostname` (function, line 1560) `static int method_set_pretty_hostname(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_icon_name` (function, line 1564) `static int method_set_icon_name(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_chassis` (function, line 1568) `static int method_set_chassis(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_deployment` (function, line 1572) `static int method_set_deployment(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_location` (function, line 1576) `static int method_set_location(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_product_uuid` (function, line 1580) `static int method_get_product_uuid(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_hardware_serial` (function, line 1628) `static int method_get_hardware_serial(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_get_machine_info` (function, line 1654) `static int method_get_machine_info(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `FOREACH_ELEMENT` (function, line 1686) `FOREACH_ELEMENT(e, field_table)
                if (streq(field, e->name))`
  - `build_describe_response` (function, line 1713) `static int build_describe_response(Context *c, bool privileged, sd_json_variant **ret)`
  - `method_describe` (function, line 1828) `static int method_describe(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 1959) `static int connect_bus(Context *c)`
  - `vl_method_describe` (function, line 1989) `static int vl_method_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `connect_varlink` (function, line 2024) `static int connect_varlink(Context *c)`
  - `context_check_idle` (function, line 2070) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 2077) `static int run(int argc, char *argv[])`
  - `VALID_DEPLOYMENT_CHARS` (macro, line 51)
  - `context_reset_many` (macro, line 112)
