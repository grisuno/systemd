# Subsystem: timesync

## src/timesync/test-timesync.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 9) `TEST(manager_parse_string)`

## src/timesync/timesyncd-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_servers` (function, line 18) `static int property_get_servers(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 37) `LIST_FOREACH(names, p, *s)`
  - `method_set_runtime_servers` (function, line 46) `static int method_set_runtime_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 57) `STRV_FOREACH(name, msg_names)`
  - `STRV_FOREACH` (function, line 79) `STRV_FOREACH(name, msg_names)`
  - `property_get_current_server_name` (function, line 95) `static int property_get_current_server_name(
                sd_bus *bus,
                const c...`
  - `property_get_current_server_address` (function, line 112) `static int property_get_current_server_address(
                sd_bus *bus,
                cons...`
  - `ntp_ts_short_to_usec` (function, line 152) `static usec_t ntp_ts_short_to_usec(const struct ntp_ts_short *ts)`
  - `ntp_ts_to_usec` (function, line 156) `static usec_t ntp_ts_to_usec(const struct ntp_ts *ts)`
  - `property_get_ntp_message` (function, line 160) `static int property_get_ntp_message(
                sd_bus *bus,
                const char *pat...`
  - `manager_connect_bus` (function, line 232) `int manager_connect_bus(Manager *m)`

## src/timesync/timesyncd-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/timesync/timesyncd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_parse_server_string` (function, line 12) `int manager_parse_server_string(Manager *m, ServerType type, const char *string)`
  - `LIST_FOREACH` (function, line 44) `LIST_FOREACH(names, n, first)
                        if (streq_ptr(n->string, word))`
  - `manager_parse_fallback_string` (function, line 60) `int manager_parse_fallback_string(Manager *m, const char *string)`
  - `config_parse_servers` (function, line 67) `int config_parse_servers(
                const char *unit,
                const char *filename,...`
  - `manager_parse_config_file` (function, line 106) `int manager_parse_config_file(Manager *m)`

## src/timesync/timesyncd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/timesync/timesyncd-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/timesync/timesyncd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ntp_ts_short_to_d` (function, line 70) `static double ntp_ts_short_to_d(const struct ntp_ts_short *ts)`
  - `ntp_ts_to_d` (function, line 74) `static double ntp_ts_to_d(const struct ntp_ts *ts)`
  - `ts_to_d` (function, line 78) `static double ts_to_d(const struct timespec *ts)`
  - `manager_timeout` (function, line 82) `static int manager_timeout(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_send_request` (function, line 95) `static int manager_send_request(Manager *m)`
  - `manager_timer` (function, line 173) `static int manager_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_arm_timer` (function, line 179) `static int manager_arm_timer(Manager *m, usec_t next)`
  - `manager_clock_watch` (function, line 205) `static int manager_clock_watch(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `manager_clock_watch_setup` (function, line 226) `static int manager_clock_watch_setup(Manager *m)`
  - `manager_adjust_clock` (function, line 239) `static int manager_adjust_clock(Manager *m, double offset, int leap_sec)`
  - `manager_sample_spike_detection` (function, line 310) `static bool manager_sample_spike_detection(Manager *m, double offset, double delay)`
  - `manager_adjust_poll` (function, line 363) `static void manager_adjust_poll(Manager *m, double offset, bool spike)`
  - `manager_receive_response` (function, line 393) `static int manager_receive_response(sd_event_source *source, int fd, uint32_t revents, void *user...`
  - `manager_listen_setup` (function, line 636) `static int manager_listen_setup(Manager *m)`
  - `manager_listen_stop` (function, line 667) `static void manager_listen_stop(Manager *m)`
  - `manager_begin` (function, line 674) `static int manager_begin(Manager *m)`
  - `manager_set_server_name` (function, line 698) `void manager_set_server_name(Manager *m, ServerName *n)`
  - `manager_set_server_address` (function, line 713) `void manager_set_server_address(Manager *m, ServerAddress *a)`
  - `manager_resolve_handler` (function, line 734) `static int manager_resolve_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, Manag...`
  - `manager_retry_connect` (function, line 782) `static int manager_retry_connect(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_connect` (function, line 788) `int manager_connect(Manager *m)`
  - `manager_disconnect` (function, line 899) `void manager_disconnect(Manager *m)`
  - `manager_flush_server_names` (function, line 915) `void manager_flush_server_names(Manager *m, ServerType t)`
  - `manager_flush_runtime_servers` (function, line 934) `void manager_flush_runtime_servers(Manager *m)`
  - `manager_free` (function, line 941) `Manager* manager_free(Manager *m)`
  - `manager_network_read_link_servers` (function, line 970) `static bool manager_network_read_link_servers(Manager *m)`
  - `STRV_FOREACH` (function, line 989) `STRV_FOREACH(i, ntp)`
  - `LIST_FOREACH` (function, line 1001) `LIST_FOREACH(names, n, m->link_servers)
                        if (streq(n->string, *i))`
  - `LIST_FOREACH` (function, line 1019) `LIST_FOREACH(names, n, m->link_servers)
                if (n->marked)`
  - `manager_is_connected` (function, line 1032) `static bool manager_is_connected(Manager *m)`
  - `manager_network_event_handler` (function, line 1040) `static int manager_network_event_handler(sd_event_source *s, int fd, uint32_t revents, void *user...`
  - `manager_network_monitor_listen` (function, line 1077) `static int manager_network_monitor_listen(Manager *m)`
  - `manager_new` (function, line 1105) `int manager_new(Manager **ret)`
  - `manager_save_time_handler` (function, line 1177) `static int manager_save_time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_setup_save_time_event` (function, line 1184) `int manager_setup_save_time_event(Manager *m)`
  - `manager_save_time_and_rearm` (function, line 1210) `static int manager_save_time_and_rearm(Manager *m, usec_t t)`
  - `ntp_server_emit_changed_strv` (function, line 1233) `static int ntp_server_emit_changed_strv(Manager *manager, char **properties)`
  - `on_deferred_ntp_server` (function, line 1247) `static int on_deferred_ntp_server(sd_event_source *s, void *userdata)`
  - `bus_manager_emit_ntp_server_changed` (function, line 1271) `int bus_manager_emit_ntp_server_changed(Manager *m)`
  - `ADJ_SETOFFSET` (macro, line 41)
  - `NTP_ACCURACY_SEC` (macro, line 45)
  - `NTP_MAX_ADJUST` (macro, line 52)
  - `NTP_ROOT_DISTANCE_MAX_USEC` (macro, line 55)
  - `NTP_MAX_MISSED_REPLIES` (macro, line 58)
  - `RATELIMIT_INTERVAL_USEC` (macro, line 59)
  - `RATELIMIT_BURST` (macro, line 61)
  - `TIMEOUT_USEC` (macro, line 62)

## src/timesync/timesyncd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 24)
  - `NTP_POLL_INTERVAL_MIN_USEC` (macro, line 14)
  - `NTP_POLL_INTERVAL_MAX_USEC` (macro, line 15)
  - `NTP_RETRY_INTERVAL_MIN_USEC` (macro, line 16)
  - `NTP_RETRY_INTERVAL_MAX_USEC` (macro, line 18)
  - `DEFAULT_CONNECTION_RETRY_USEC` (macro, line 19)
  - `DEFAULT_SAVE_TIME_INTERVAL_USEC` (macro, line 21)

## src/timesync/timesyncd-ntp-message.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ntp_ts` (struct, line 24)
  - `ntp_ts_short` (struct, line 29)
  - `ntp_msg` (struct, line 34)
  - `NTP_LEAP_PLUSSEC` (macro, line 8)
  - `NTP_LEAP_MINUSSEC` (macro, line 9)
  - `NTP_LEAP_NOTINSYNC` (macro, line 10)
  - `NTP_MODE_CLIENT` (macro, line 11)
  - `NTP_MODE_SERVER` (macro, line 12)
  - `NTP_FIELD_LEAP` (macro, line 13)
  - `NTP_FIELD_VERSION` (macro, line 14)
  - `NTP_FIELD_MODE` (macro, line 15)
  - `NTP_FIELD` (macro, line 16)
  - `OFFSET_1900_1970` (macro, line 22)

## src/timesync/timesyncd-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server_address_new` (function, line 17) `int server_address_new(
                ServerName *n,
                ServerAddress **ret,
     ...`
  - `server_address_free` (function, line 50) `ServerAddress* server_address_free(ServerAddress *a)`
  - `enable_ntp_server_defer_event` (function, line 64) `static int enable_ntp_server_defer_event(Manager *m, ServerType type)`
  - `server_name_new` (function, line 79) `int server_name_new(
                Manager *m,
                ServerName **ret,
              ...`
  - `server_name_free` (function, line 139) `ServerName *server_name_free(ServerName *n)`
  - `server_name_flush_addresses` (function, line 173) `void server_name_flush_addresses(ServerName *n)`

## src/timesync/timesyncd-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ServerAddress` (struct, line 17)
  - `ServerName` (struct, line 26)
  - `server_address_pretty` (function, line 40) `static inline int server_address_pretty(ServerAddress *a, char **pretty)`

## src/timesync/timesyncd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `advance_tstamp` (function, line 25) `static int advance_tstamp(int fd, usec_t epoch)`
  - `load_clock_timestamp` (function, line 71) `static int load_clock_timestamp(void)`
  - `run` (function, line 124) `static int run(int argc, char *argv[])`

## src/timesync/wait-sync.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ClockState` (struct, line 18)
  - `clock_state_release_timerfd` (function, line 28) `static void clock_state_release_timerfd(ClockState *sp)`
  - `clock_state_release` (function, line 33) `static void clock_state_release(ClockState *sp)`
  - `update_notify_run_systemd_timesync` (function, line 41) `static int update_notify_run_systemd_timesync(ClockState *sp)`
  - `timerfd_handler` (function, line 46) `static int timerfd_handler(sd_event_source *s,
                           int fd,
               ...`
  - `process_inotify_event` (function, line 55) `static void process_inotify_event(sd_event *event, ClockState *sp, struct inotify_event *e)`
  - `inotify_handler` (function, line 71) `static int inotify_handler(sd_event_source *s,
                           int fd,
               ...`
  - `clock_state_update` (function, line 93) `static int clock_state_update(
                ClockState *sp,
                sd_event *event)`
  - `run` (function, line 172) `static int run(int argc, char * argv[])`
