# Subsystem: timedate

## src/timedate/hwclock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hwclock_get` (function, line 12) `int hwclock_get(struct tm *tm /* input + output! */)`
  - `hwclock_set` (function, line 33) `int hwclock_set(const struct tm *tm)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/timedate/hwclock-util.h`

## src/timedate/hwclock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hwclock_get` (function, line 6) `int hwclock_get(struct tm *tm);`
  - `hwclock_set` (function, line 7) `int hwclock_set(const struct tm *tm);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/timedate/hwclock-util.c`, `src/timedate/timedated.c`

## src/timedate/timedatectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 46)
  - `NTPStatusInfo` (struct, line 352)
  - `time` (type_alias, line 45) `typedef struct StatusInfo { usec_t time;`
  - `print_status_info` (function, line 58) `static int print_status_info(const StatusInfo *i)`
  - `verb_show_status` (function, line 183) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_properties` (function, line 215) `static int verb_show_properties(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_time` (function, line 232) `static int verb_set_time(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_timezone` (function, line 257) `static int verb_set_timezone(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_local_rtc` (function, line 271) `static int verb_set_local_rtc(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_ntp` (function, line 302) `static int verb_set_ntp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_timezones` (function, line 330) `static int verb_list_timezones(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `ntp_status_info_clear` (function, line 374) `static void ntp_status_info_clear(NTPStatusInfo *p)`
  - `print_ntp_status_info` (function, line 389) `static int print_ntp_status_info(NTPStatusInfo *i)`
  - `map_server_address` (function, line 546) `static int map_server_address(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *e...`
  - `map_ntp_message` (function, line 590) `static int map_ntp_message(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *erro...`
  - `show_timesync_status_once` (function, line 631) `static int show_timesync_status_once(sd_bus *bus)`
  - `on_properties_changed` (function, line 675) `static int on_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `verb_show_timesync_status` (function, line 691) `static int verb_show_timesync_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_timesync_property` (function, line 728) `static int print_timesync_property(const char *name, const char *expected_value, sd_bus_message *...`
  - `verb_show_timesync` (function, line 795) `static int verb_show_timesync(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_ifindex_bus` (function, line 819) `static int parse_ifindex_bus(sd_bus *bus, const char *str)`
  - `verb_ntp_servers` (function, line 844) `static int verb_ntp_servers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_revert` (function, line 875) `static int verb_revert(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 893) `static int help(void)`
  - `verb_help` (function, line 939) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 943) `static int parse_argv(int argc, char *argv[])`
  - `timedatectl_main` (function, line 1040) `static int timedatectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 1060) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/runtime-scope.h`, `src/basic/sparse-endian.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/timedate/timedated.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UnitStatusInfo` (struct, line 55)
  - `Context` (struct, line 65)
  - `LOG_SET_PREFIX` (function, line 80) `LOG_SET_PREFIX(u->name)

#define LOG_CONTEXT_PUSH_UNIT(unit) \
        _LOG_CONTEXT_PUSH_UNIT(uni...`
  - `unit_status_info_free` (function, line 93) `static UnitStatusInfo *unit_status_info_free(UnitStatusInfo *p)`
  - `context_clear` (function, line 105) `static void context_clear(Context *c)`
  - `context_add_ntp_service` (function, line 118) `static int context_add_ntp_service(Context *c, const char *s, const char *source)`
  - `context_parse_ntp_services_from_environment` (function, line 150) `static int context_parse_ntp_services_from_environment(Context *c)`
  - `context_parse_ntp_services_from_disk` (function, line 183) `static int context_parse_ntp_services_from_disk(Context *c)`
  - `STRV_FOREACH` (function, line 193) `STRV_FOREACH(f, files)`
  - `context_parse_ntp_services` (function, line 227) `static int context_parse_ntp_services(Context *c)`
  - `context_ntp_service_is_active` (function, line 237) `static int context_ntp_service_is_active(Context *c)`
  - `context_ntp_service_exists` (function, line 250) `static int context_ntp_service_exists(Context *c)`
  - `context_read_data` (function, line 263) `static int context_read_data(Context *c)`
  - `context_write_data_timezone` (function, line 282) `static int context_write_data_timezone(Context *c)`
  - `etc_adjtime` (function, line 316) `static const char* etc_adjtime(void)`
  - `context_write_data_local_rtc` (function, line 325) `static int context_write_data_local_rtc(Context *c)`
  - `context_update_ntp_status` (function, line 398) `static int context_update_ntp_status(Context *c, sd_bus *bus, sd_bus_message *m)`
  - `LIST_FOREACH` (function, line 419) `LIST_FOREACH(units, u, c->units)`
  - `match_job_removed` (function, line 447) `static int match_job_removed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `unit_start_or_stop` (function, line 486) `static int unit_start_or_stop(UnitStatusInfo *u, sd_bus *bus, sd_bus_error *error, bool start)`
  - `unit_enable_or_disable` (function, line 522) `static int unit_enable_or_disable(UnitStatusInfo *u, sd_bus *bus, sd_bus_error *error, bool enable)`
  - `ntp_synced` (function, line 570) `static bool ntp_synced(void)`
  - `property_get_rtc_time` (function, line 585) `static int property_get_rtc_time(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_can_ntp` (function, line 616) `static int property_get_can_ntp(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_ntp` (function, line 644) `static int property_get_ntp(
                sd_bus *bus,
                const char *path,
     ...`
  - `method_set_timezone` (function, line 672) `static int method_set_timezone(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_local_rtc` (function, line 749) `static int method_set_local_rtc(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_time` (function, line 848) `static int method_set_time(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_ntp` (function, line 945) `static int method_set_ntp(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `LIST_FOREACH` (function, line 1020) `else
                LIST_FOREACH(units, u, c->units)`
  - `method_list_timezones` (function, line 1050) `static int method_list_timezones(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 1118) `static int connect_bus(Context *c, sd_event *event, sd_bus **_bus)`
  - `context_check_idle` (function, line 1151) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 1157) `static int run(int argc, char *argv[])`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 582) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_time, "t", now(CLOCK_REALTIME));`
  - `NULL_ADJTIME_UTC` (macro, line 49) `#define NULL_ADJTIME_UTC`
  - `NULL_ADJTIME_LOCAL` (macro, line 50) `#define NULL_ADJTIME_LOCAL`
  - `UNIT_LIST_DIRS` (macro, line 52) `#define UNIT_LIST_DIRS`
  - `SET_NTP_IN_FLIGHT_MAX` (macro, line 53) `#define SET_NTP_IN_FLIGHT_MAX`
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 77) `#define _LOG_CONTEXT_PUSH_UNIT(unit, u)`
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 82) `#define LOG_CONTEXT_PUSH_UNIT(unit)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/clock-util.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`, `src/timedate/hwclock-util.h`
