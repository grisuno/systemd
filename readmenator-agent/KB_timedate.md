# Subsystem: timedate

## src/timedate/hwclock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hwclock_get` (function, line 11) `int hwclock_get(struct tm *tm /* input + output! */)`
  - `hwclock_set` (function, line 32) `int hwclock_set(const struct tm *tm)`
  - `assert` (function, line 14) `assert(tm);`
  - `RET_NERRNO` (function, line 41) `return RET_NERRNO(ioctl(fd, RTC_SET_TIME, tm));`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/timedate/hwclock-util.h`

## src/timedate/hwclock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hwclock_get` (function, line 5) `int hwclock_get(struct tm *tm);`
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
  - `print_status_info` (function, line 57) `static int print_status_info(const StatusInfo *i)`
  - `verb_show_status` (function, line 182) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_properties` (function, line 214) `static int verb_show_properties(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_time` (function, line 231) `static int verb_set_time(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_timezone` (function, line 256) `static int verb_set_timezone(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_local_rtc` (function, line 270) `static int verb_set_local_rtc(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_ntp` (function, line 301) `static int verb_set_ntp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_timezones` (function, line 329) `static int verb_list_timezones(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `ntp_status_info_clear` (function, line 373) `static void ntp_status_info_clear(NTPStatusInfo *p)`
  - `print_ntp_status_info` (function, line 388) `static int print_ntp_status_info(NTPStatusInfo *i)`
  - `map_server_address` (function, line 545) `static int map_server_address(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *e...`
  - `map_ntp_message` (function, line 589) `static int map_ntp_message(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *erro...`
  - `show_timesync_status_once` (function, line 630) `static int show_timesync_status_once(sd_bus *bus)`
  - `on_properties_changed` (function, line 674) `static int on_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `verb_show_timesync_status` (function, line 690) `static int verb_show_timesync_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_timesync_property` (function, line 727) `static int print_timesync_property(const char *name, const char *expected_value, sd_bus_message *...`
  - `verb_show_timesync` (function, line 794) `static int verb_show_timesync(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_ifindex_bus` (function, line 818) `static int parse_ifindex_bus(sd_bus *bus, const char *str)`
  - `verb_ntp_servers` (function, line 843) `static int verb_ntp_servers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_revert` (function, line 874) `static int verb_revert(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 892) `static int help(void)`
  - `verb_help` (function, line 938) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 942) `static int parse_argv(int argc, char *argv[])`
  - `timedatectl_main` (function, line 1039) `static int timedatectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 1059) `static int run(int argc, char *argv[])`
  - `assert` (function, line 66) `assert(i);`
  - `assert_se` (function, line 72) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `tzset` (function, line 85) `else tzset();`
  - `log_warning` (function, line 92) `else log_warning("Could not get time from timedated and not operating locally, ignoring.");`
  - `log_warning_errno` (function, line 98) `log_warning_errno(r, "Failed to convert system time to local time, ignoring: %m");`
  - `fflush` (function, line 171) `fflush(stdout);`
  - `pager_open` (function, line 345) `pager_open(arg_pager_flags);`
  - `strv_print` (function, line 347) `strv_print(zones);`
  - `FORMAT_TIMESPAN` (function, line 433) `FORMAT_TIMESPAN(i->poll_interval, 0), FORMAT_TIMESPAN(i->poll_min, 0), FORMAT_TIMESPAN(i->poll_max, 0));`
  - `log_error` (function, line 454) `log_error("Invalid NTP response");`
  - `memcpy` (function, line 623) `memcpy(p->reference.str, d, sz);`
  - `log_error_errno` (function, line 663) `return log_error_errno(r, "Failed to query server: %s", bus_error_message(&error, r));`
  - `fputs` (function, line 754) `fputs(name, stdout);`
  - `fputc` (function, line 755) `fputc('=', stdout);`
  - `printf` (function, line 760) `printf(" RootDelay=%s,", FORMAT_TIMESPAN(i.root_delay, 0));`
  - `bus_print_property_value` (function, line 784) `bus_print_property_value(name, expected_value, flags, str);`
  - `bus_log_parse_error` (function, line 812) `return bus_log_parse_error(r);`
  - `version` (function, line 978) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 1016) `SET_FLAG(arg_print_flags, BUS_PRINT_PROPERTY_SHOW_EMPTY, true);`
  - `assert_not_reached` (function, line 1032) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 1056) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 1063) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1065) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1079) `DEFINE_MAIN_FUNCTION(run);`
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
  - `unit_status_info_free` (function, line 92) `static UnitStatusInfo *unit_status_info_free(UnitStatusInfo *p)`
  - `context_clear` (function, line 104) `static void context_clear(Context *c)`
  - `context_add_ntp_service` (function, line 117) `static int context_add_ntp_service(Context *c, const char *s, const char *source)`
  - `context_parse_ntp_services_from_environment` (function, line 149) `static int context_parse_ntp_services_from_environment(Context *c)`
  - `context_parse_ntp_services_from_disk` (function, line 182) `static int context_parse_ntp_services_from_disk(Context *c)`
  - `STRV_FOREACH` (function, line 192) `STRV_FOREACH(f, files)`
  - `context_parse_ntp_services` (function, line 226) `static int context_parse_ntp_services(Context *c)`
  - `context_ntp_service_is_active` (function, line 236) `static int context_ntp_service_is_active(Context *c)`
  - `context_ntp_service_exists` (function, line 249) `static int context_ntp_service_exists(Context *c)`
  - `context_read_data` (function, line 262) `static int context_read_data(Context *c)`
  - `context_write_data_timezone` (function, line 281) `static int context_write_data_timezone(Context *c)`
  - `etc_adjtime` (function, line 315) `static const char* etc_adjtime(void)`
  - `context_write_data_local_rtc` (function, line 324) `static int context_write_data_local_rtc(Context *c)`
  - `context_update_ntp_status` (function, line 397) `static int context_update_ntp_status(Context *c, sd_bus *bus, sd_bus_message *m)`
  - `LIST_FOREACH` (function, line 418) `LIST_FOREACH(units, u, c->units)`
  - `match_job_removed` (function, line 446) `static int match_job_removed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `unit_start_or_stop` (function, line 485) `static int unit_start_or_stop(UnitStatusInfo *u, sd_bus *bus, sd_bus_error *error, bool start)`
  - `unit_enable_or_disable` (function, line 521) `static int unit_enable_or_disable(UnitStatusInfo *u, sd_bus *bus, sd_bus_error *error, bool enable)`
  - `ntp_synced` (function, line 569) `static bool ntp_synced(void)`
  - `property_get_rtc_time` (function, line 584) `static int property_get_rtc_time(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_can_ntp` (function, line 615) `static int property_get_can_ntp(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_ntp` (function, line 643) `static int property_get_ntp(
                sd_bus *bus,
                const char *path,
     ...`
  - `method_set_timezone` (function, line 671) `static int method_set_timezone(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_local_rtc` (function, line 748) `static int method_set_local_rtc(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_time` (function, line 847) `static int method_set_time(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_ntp` (function, line 944) `static int method_set_ntp(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `LIST_FOREACH` (function, line 1019) `else
                LIST_FOREACH(units, u, c->units)`
  - `method_list_timezones` (function, line 1049) `static int method_list_timezones(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 1117) `static int connect_bus(Context *c, sd_event *event, sd_bus **_bus)`
  - `context_check_idle` (function, line 1150) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 1156) `static int run(int argc, char *argv[])`
  - `LIST_FIELDS` (function, line 61) `LIST_FIELDS(struct UnitStatusInfo, units);`
  - `LIST_HEAD` (function, line 73) `LIST_HEAD(UnitStatusInfo, units);`
  - `LOG_CONTEXT_PUSH_KEY_VALUE` (function, line 79) `LOG_CONTEXT_PUSH_KEY_VALUE("UNIT=", u->name);`
  - `assert` (function, line 86) `assert(p);`
  - `unit_status_info_clear` (function, line 96) `unit_status_info_clear(p);`
  - `free` (function, line 98) `free(p->name);`
  - `mfree` (function, line 100) `return mfree(p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 102) `DEFINE_TRIVIAL_CLEANUP_FUNC(UnitStatusInfo*, unit_status_info_free);`
  - `hashmap_free` (function, line 109) `hashmap_free(c->polkit_registry);`
  - `sd_bus_message_unref` (function, line 110) `sd_bus_message_unref(c->cache);`
  - `set_free` (function, line 111) `set_free(c->set_ntp_calls);`
  - `sd_bus_slot_unref` (function, line 112) `sd_bus_slot_unref(c->slot_job_removed);`
  - `LIST_CLEAR` (function, line 114) `LIST_CLEAR(units, c->units, unit_status_info_free);`
  - `LOG_CONTEXT_PUSH_UNIT` (function, line 140) `LOG_CONTEXT_PUSH_UNIT(unit);`
  - `LIST_APPEND` (function, line 142) `LIST_APPEND(units, c->units, unit);`
  - `log_debug` (function, line 144) `log_debug("added from %s.", source);`
  - `TAKE_PTR` (function, line 145) `TAKE_PTR(unit);`
  - `log_error` (function, line 171) `log_error("Invalid syntax, ignoring: %s", env);`
  - `log_error_errno` (function, line 200) `log_error_errno(r, "Failed to open %s, ignoring: %m", *f);`
  - `free_and_replace` (function, line 274) `free_and_replace(c->zone, t);`
  - `symlinkat_atomic_full` (function, line 311) `return symlinkat_atomic_full(source, AT_FDCWD, etc_localtime(), !secure_getenv("SYSTEMD_ETC_LOCALTIME"));`
  - `write_string_file` (function, line 394) `return write_string_file(etc_adjtime(), w, WRITE_STRING_FILE_CREATE|WRITE_STRING_FILE_ATOMIC|WRITE_STRING_FILE_LABEL);`
  - `bus_log_parse_error` (function, line 457) `bus_log_parse_error(r);`
  - `log_full_errno_zerook` (function, line 506) `log_full_errno_zerook(r < 0 ? LOG_WARNING : LOG_DEBUG, r, "%s unit: %m", start ? "Starting" : "Stopping");`
  - `log_info` (function, line 537) `log_info("%s unit.", enable ? "Enabling" : "Disabling");`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 581) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_time, "t", now(CLOCK_REALTIME));`
  - `sd_bus_message_append` (function, line 612) `return sd_bus_message_append(reply, "t", t);`
  - `sd_bus_error_set_errnof` (function, line 710) `return sd_bus_error_set_errnof(error, r, "Failed to set time zone: %m");`
  - `tzset` (function, line 714) `tzset();`
  - `log_struct` (function, line 734) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_TIMEZONE_CHANGE_STR), LOG_ITEM("TIMEZONE=%s", c->zone), LOG_ITEM("TIMEZONE_SHORTNAME=%s", get_tzname(daylight)), LOG_ITEM("DAYLIGHT=%i", daylight), LOG_M`
  - `sd_bus_reply_method_return` (function, line 745) `return sd_bus_reply_method_return(m, NULL);`
  - `assert_se` (function, line 794) `assert_se(clock_gettime(CLOCK_REALTIME, &ts) == 0);`
  - `timespec_store` (function, line 891) `timespec_store(&ts, n);`
  - `set_ensure_consume` (function, line 1047) `return set_ensure_consume(&c->set_ntp_calls, &bus_message_hash_ops, sd_bus_message_ref(m));`
  - `sd_bus_message_send` (function, line 1068) `return sd_bus_message_send(reply);`
  - `hashmap_isempty` (function, line 1153) `return hashmap_isempty(c->polkit_registry);`
  - `log_setup` (function, line 1162) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 1167) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 1173) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1216) `DEFINE_MAIN_FUNCTION(run);`
  - `NULL_ADJTIME_UTC` (macro, line 48) `#define NULL_ADJTIME_UTC`
  - `NULL_ADJTIME_LOCAL` (macro, line 50) `#define NULL_ADJTIME_LOCAL`
  - `UNIT_LIST_DIRS` (macro, line 51) `#define UNIT_LIST_DIRS`
  - `SET_NTP_IN_FLIGHT_MAX` (macro, line 53) `#define SET_NTP_IN_FLIGHT_MAX`
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 76) `#define _LOG_CONTEXT_PUSH_UNIT(unit, u)`
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 81) `#define LOG_CONTEXT_PUSH_UNIT(unit)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/clock-util.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`, `src/timedate/hwclock-util.h`
