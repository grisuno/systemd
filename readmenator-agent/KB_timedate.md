# Subsystem: timedate

## src/timedate/hwclock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hwclock_get` (function, line 11) `int hwclock_get(struct tm *tm /* input + output! */)`
  - `hwclock_set` (function, line 32) `int hwclock_set(const struct tm *tm)`

## src/timedate/hwclock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/timedate/timedatectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 46)
  - `NTPStatusInfo` (struct, line 352)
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
  - `NULL_ADJTIME_UTC` (macro, line 48)
  - `NULL_ADJTIME_LOCAL` (macro, line 50)
  - `UNIT_LIST_DIRS` (macro, line 51)
  - `SET_NTP_IN_FLIGHT_MAX` (macro, line 53)
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 76)
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 81)
