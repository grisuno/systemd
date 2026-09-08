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
  - `assert` (function, line 117) `assert(i);`
  - `assert_se` (function, line 123) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `table_set_ersatz_string` (function, line 126) `table_set_ersatz_string(table, TABLE_ERSATZ_UNSET);`
  - `printf` (function, line 413) `printf("%s\n", s);`
  - `log_full_errno` (function, line 494) `log_full_errno(sd_bus_error_has_names( &error, BUS_ERROR_NO_PRODUCT_UUID, SD_BUS_ERROR_INTERACTIVE_AUTHORIZATION_REQUIRED, SD_BUS_ERROR_UNKNOWN_METHOD) ? LOG_DEBUG : LOG_WARNING, r, "Failed to query p`
  - `sd_bus_error_free` (function, line 500) `sd_bus_error_free(&error);`
  - `sd_json_variant_dump` (function, line 573) `sd_json_variant_dump(v, arg_json_format_flags, NULL, NULL);`
  - `version` (function, line 794) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 838) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 863) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 870) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 872) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 884) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/string.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/hostname-setup.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`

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
  - `assert` (function, line 103) `assert(c);`
  - `hashmap_free` (function, line 120) `hashmap_free(c->polkit_registry);`
  - `sd_event_unref` (function, line 121) `sd_event_unref(c->event);`
  - `sd_bus_flush_close_unref` (function, line 122) `sd_bus_flush_close_unref(c->bus);`
  - `sd_varlink_server_unref` (function, line 123) `sd_varlink_server_unref(c->varlink_server);`
  - `sd_device_unref` (function, line 124) `sd_device_unref(c->device_dmi);`
  - `context_reset_many` (function, line 138) `context_reset_many(c, PROP_STATIC_HOSTNAME, PROP_STATIC_HOSTNAME_SUBSTITUTED_WILDCARDS);`
  - `log_warning_errno` (function, line 239) `log_warning_errno(l, "Failed to unescape fancy OS name, ignoring: %m");`
  - `log_warning` (function, line 242) `log_warning("Unescaped fancy OS name contains invalid UTF-8, ignoring.");`
  - `free_and_replace` (function, line 245) `free_and_replace(os_fancy_name, unescaped);`
  - `free` (function, line 249) `free(os_fancy_name);`
  - `log_debug` (function, line 269) `log_debug("Honouring $SYSTEMD_HOSTNAME_FORCE_DMI override: %s", yes_no(r));`
  - `log_debug_errno` (function, line 294) `log_debug_errno(r, "Failed to open /sys/class/dmi/id/ device, ignoring: %m");`
  - `utf8_is_valid` (function, line 345) `return utf8_is_valid(s);`
  - `strdup_to` (function, line 366) `return strdup_to(ret, s);`
  - `int` (function, line 428) `int (*getter)(Context *c, char **ret);`
  - `nulstr_get` (function, line 560) `return nulstr_get( "vm\0" "container\0" "desktop\0" "laptop\0" "convertible\0" "server\0" "tablet\0" "handset\0" "watch\0" "embedded\0", chassis);`
  - `in_charset` (function, line 577) `return in_charset(deployment, VALID_DEPLOYMENT_CHARS);`
  - `strdup` (function, line 770) `return strdup("computer");`
  - `log_info` (function, line 816) `log_info("Hostname set to <%s> (%s)", hn, hostname_source_to_string(hns));`
  - `hostname_update_source_hint` (function, line 817) `hostname_update_source_hint(hn, hns);`
  - `TAKE_PTR` (function, line 844) `TAKE_PTR(s);`
  - `etc_machine_info` (function, line 897) `etc_machine_info(), /* headers= */ NULL, l, WRITE_ENV_FILE_LABEL);`
  - `sd_bus_message_append` (function, line 926) `return sd_bus_message_append(reply, "s", from_dmi ?: c->data[prop]);`
  - `is` (function, line 1173) `* object is (which encapsulates the vtable registration), and then query the 'userdata' field * directly off it. */ assert_se(slot = sd_bus_get_current_slot(bus));`
  - `assert_se` (function, line 1176) `assert_se(c = sd_bus_slot_get_userdata(slot));`
  - `bus_property_get_id128` (function, line 1300) `return bus_property_get_id128(bus, path, interface, property, reply, &id, error);`
  - `sd_bus_reply_method_return` (function, line 1409) `return sd_bus_reply_method_return(m, NULL);`
  - `log_error_errno` (function, line 1457) `log_error_errno(r, "Failed to write static hostname: %m");`
  - `sd_bus_error_set_errnof` (function, line 1462) `return sd_bus_error_set_errnof(error, r, "Failed to set static hostname: %m");`
  - `sd_bus_message_get_bus` (function, line 1550) `sd_bus_message_get_bus(m), "/org/freedesktop/hostname1", "org.freedesktop.hostname1", prop == PROP_PRETTY_HOSTNAME ? "PrettyHostname" : prop == PROP_DEPLOYMENT ? "Deployment" : prop == PROP_LOCATION ?`
  - `log_full_errno` (function, line 1610) `else log_full_errno(r == -ENOENT ? LOG_DEBUG : LOG_WARNING, r, "Failed to read product UUID, ignoring: %m");`
  - `sd_bus_error_set` (function, line 1613) `return sd_bus_error_set(error, BUS_ERROR_NO_PRODUCT_UUID, "Failed to read product UUID from firmware.");`
  - `sd_bus_message_send` (function, line 1625) `return sd_bus_message_send(reply);`
  - `logic` (function, line 1691) `* fallback logic (e.g. DMI/chassis-based synthesis) is not applied here. For custom/unknown * fields, fall back to reading the file directly. */ context_read_machine_info(c);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 1786) `SD_JSON_BUILD_PAIR_STRING("Hostname", hn ?: dhn), SD_JSON_BUILD_PAIR_STRING("StaticHostname", c->data[PROP_STATIC_HOSTNAME_SUBSTITUTED_WILDCARDS]), SD_JSON_BUILD_PAIR_STRING("PrettyHostname", c->data[`
  - `sd_varlink_reply` (function, line 2021) `return sd_varlink_reply(link, v);`
  - `sd_varlink_server_current_connections` (function, line 2073) `return sd_varlink_server_current_connections(c->varlink_server) == 0 && hashmap_isempty(c->polkit_registry);`
  - `log_setup` (function, line 2083) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 2088) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 2094) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2147) `DEFINE_MAIN_FUNCTION(run);`
  - `VALID_DEPLOYMENT_CHARS` (macro, line 51) `#define VALID_DEPLOYMENT_CHARS`
  - `context_reset_many` (macro, line 112) `#define context_reset_many(c, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/constants.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/hostname-setup.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/shared/varlink-io.systemd.Hostname.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`
