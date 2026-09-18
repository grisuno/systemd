# Subsystem: timesync

## src/timesync/test-timesync.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 10) `TEST(manager_parse_string)`
- Depends on: `src/shared/tests.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_servers` (function, line 19) `static int property_get_servers(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 38) `LIST_FOREACH(names, p, *s)`
  - `method_set_runtime_servers` (function, line 47) `static int method_set_runtime_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 58) `STRV_FOREACH(name, msg_names)`
  - `STRV_FOREACH` (function, line 80) `STRV_FOREACH(name, msg_names)`
  - `property_get_current_server_name` (function, line 96) `static int property_get_current_server_name(
                sd_bus *bus,
                const c...`
  - `property_get_current_server_address` (function, line 113) `static int property_get_current_server_address(
                sd_bus *bus,
                cons...`
  - `ntp_ts_short_to_usec` (function, line 153) `static usec_t ntp_ts_short_to_usec(const struct ntp_ts_short *ts)`
  - `ntp_ts_to_usec` (function, line 157) `static usec_t ntp_ts_to_usec(const struct ntp_ts *ts)`
  - `property_get_ntp_message` (function, line 161) `static int property_get_ntp_message(
                sd_bus *bus,
                const char *pat...`
  - `manager_connect_bus` (function, line 233) `int manager_connect_bus(Manager *m)`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/dns-domain.h`, `src/systemd/sd-bus.h`, `src/timesync/timesyncd-bus.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_connect_bus` (function, line 8) `int manager_connect_bus(Manager *m);`
  - `manager_object` (variable, line 6) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd.c`

## src/timesync/timesyncd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_parse_server_string` (function, line 13) `int manager_parse_server_string(Manager *m, ServerType type, const char *string)`
  - `LIST_FOREACH` (function, line 44) `LIST_FOREACH(names, n, first)
                        if (streq_ptr(n->string, word))`
  - `manager_parse_fallback_string` (function, line 61) `int manager_parse_fallback_string(Manager *m, const char *string)`
  - `config_parse_servers` (function, line 68) `int config_parse_servers(
                const char *unit,
                const char *filename,...`
  - `manager_parse_config_file` (function, line 107) `int manager_parse_config_file(Manager *m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `timesyncd_gperf_lookup` (function, line 6) `const struct ConfigPerfItem* timesyncd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `manager_parse_server_string` (function, line 8) `int manager_parse_server_string(Manager *m, ServerType type, const char *string);`
  - `manager_parse_config_file` (function, line 12) `int manager_parse_config_file(Manager *m);`
  - `manager_parse_fallback_string` (function, line 13) `int manager_parse_fallback_string(Manager *m, const char *string);`
- Depends on: `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/test-timesync.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd.c`

## src/timesync/timesyncd-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 10) `typedef struct Manager Manager;`
  - `ServerAddress` (type_alias, line 12) `typedef struct ServerAddress ServerAddress;`
  - `ServerName` (type_alias, line 13) `typedef struct ServerName ServerName;`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/timesync/timesyncd-bus.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-ntp-message.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ntp_ts_short_to_d` (function, line 71) `static double ntp_ts_short_to_d(const struct ntp_ts_short *ts)`
  - `ntp_ts_to_d` (function, line 75) `static double ntp_ts_to_d(const struct ntp_ts *ts)`
  - `ts_to_d` (function, line 79) `static double ts_to_d(const struct timespec *ts)`
  - `manager_timeout` (function, line 83) `static int manager_timeout(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_send_request` (function, line 96) `static int manager_send_request(Manager *m)`
  - `manager_timer` (function, line 174) `static int manager_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_arm_timer` (function, line 180) `static int manager_arm_timer(Manager *m, usec_t next)`
  - `manager_clock_watch` (function, line 206) `static int manager_clock_watch(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `manager_clock_watch_setup` (function, line 226) `static int manager_clock_watch_setup(Manager *m)`
  - `manager_adjust_clock` (function, line 240) `static int manager_adjust_clock(Manager *m, double offset, int leap_sec)`
  - `manager_sample_spike_detection` (function, line 311) `static bool manager_sample_spike_detection(Manager *m, double offset, double delay)`
  - `manager_adjust_poll` (function, line 364) `static void manager_adjust_poll(Manager *m, double offset, bool spike)`
  - `manager_receive_response` (function, line 394) `static int manager_receive_response(sd_event_source *source, int fd, uint32_t revents, void *user...`
  - `manager_listen_setup` (function, line 637) `static int manager_listen_setup(Manager *m)`
  - `manager_listen_stop` (function, line 668) `static void manager_listen_stop(Manager *m)`
  - `manager_begin` (function, line 675) `static int manager_begin(Manager *m)`
  - `manager_set_server_name` (function, line 699) `void manager_set_server_name(Manager *m, ServerName *n)`
  - `manager_set_server_address` (function, line 714) `void manager_set_server_address(Manager *m, ServerAddress *a)`
  - `manager_resolve_handler` (function, line 735) `static int manager_resolve_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, Manag...`
  - `manager_retry_connect` (function, line 783) `static int manager_retry_connect(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_connect` (function, line 789) `int manager_connect(Manager *m)`
  - `manager_disconnect` (function, line 900) `void manager_disconnect(Manager *m)`
  - `manager_flush_server_names` (function, line 916) `void manager_flush_server_names(Manager *m, ServerType t)`
  - `manager_flush_runtime_servers` (function, line 935) `void manager_flush_runtime_servers(Manager *m)`
  - `manager_free` (function, line 942) `Manager* manager_free(Manager *m)`
  - `manager_network_read_link_servers` (function, line 971) `static bool manager_network_read_link_servers(Manager *m)`
  - `STRV_FOREACH` (function, line 990) `STRV_FOREACH(i, ntp)`
  - `LIST_FOREACH` (function, line 1002) `LIST_FOREACH(names, n, m->link_servers)
                        if (streq(n->string, *i))`
  - `LIST_FOREACH` (function, line 1020) `LIST_FOREACH(names, n, m->link_servers)
                if (n->marked)`
  - `manager_is_connected` (function, line 1033) `static bool manager_is_connected(Manager *m)`
  - `manager_network_event_handler` (function, line 1041) `static int manager_network_event_handler(sd_event_source *s, int fd, uint32_t revents, void *user...`
  - `manager_network_monitor_listen` (function, line 1078) `static int manager_network_monitor_listen(Manager *m)`
  - `manager_new` (function, line 1106) `int manager_new(Manager **ret)`
  - `manager_save_time_handler` (function, line 1178) `static int manager_save_time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_setup_save_time_event` (function, line 1185) `int manager_setup_save_time_event(Manager *m)`
  - `manager_save_time_and_rearm` (function, line 1211) `static int manager_save_time_and_rearm(Manager *m, usec_t t)`
  - `ntp_server_emit_changed_strv` (function, line 1234) `static int ntp_server_emit_changed_strv(Manager *manager, char **properties)`
  - `on_deferred_ntp_server` (function, line 1248) `static int on_deferred_ntp_server(sd_event_source *s, void *userdata)`
  - `bus_manager_emit_ntp_server_changed` (function, line 1272) `int bus_manager_emit_ntp_server_changed(Manager *m)`
  - `ADJ_SETOFFSET` (macro, line 41) `#define ADJ_SETOFFSET`
  - `NTP_ACCURACY_SEC` (macro, line 45) `#define NTP_ACCURACY_SEC`
  - `NTP_MAX_ADJUST` (macro, line 52) `#define NTP_MAX_ADJUST`
  - `NTP_ROOT_DISTANCE_MAX_USEC` (macro, line 55) `#define NTP_ROOT_DISTANCE_MAX_USEC`
  - `NTP_MAX_MISSED_REPLIES` (macro, line 58) `#define NTP_MAX_MISSED_REPLIES`
  - `RATELIMIT_INTERVAL_USEC` (macro, line 60) `#define RATELIMIT_INTERVAL_USEC`
  - `RATELIMIT_BURST` (macro, line 61) `#define RATELIMIT_BURST`
  - `TIMEOUT_USEC` (macro, line 63) `#define TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/ratelimit.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/ip.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-resolve/resolve-private.h`, `src/shared/clock-util.h`, `src/shared/common-signal.h`, `src/shared/dns-domain.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-network.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 24)
  - `manager_new` (function, line 110) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 111) `Manager* manager_free(Manager *m);`
  - `manager_set_server_name` (function, line 115) `void manager_set_server_name(Manager *m, ServerName *n);`
  - `manager_set_server_address` (function, line 116) `void manager_set_server_address(Manager *m, ServerAddress *a);`
  - `manager_flush_server_names` (function, line 117) `void manager_flush_server_names(Manager *m, ServerType t);`
  - `manager_flush_runtime_servers` (function, line 118) `void manager_flush_runtime_servers(Manager *m);`
  - `manager_connect` (function, line 120) `int manager_connect(Manager *m);`
  - `manager_disconnect` (function, line 121) `void manager_disconnect(Manager *m);`
  - `manager_setup_save_time_event` (function, line 123) `int manager_setup_save_time_event(Manager *m);`
  - `bus_manager_emit_ntp_server_changed` (function, line 125) `int bus_manager_emit_ntp_server_changed(Manager *m);`
  - `NTP_POLL_INTERVAL_MIN_USEC` (macro, line 14) `#define NTP_POLL_INTERVAL_MIN_USEC`
  - `NTP_POLL_INTERVAL_MAX_USEC` (macro, line 15) `#define NTP_POLL_INTERVAL_MAX_USEC`
  - `NTP_RETRY_INTERVAL_MIN_USEC` (macro, line 17) `#define NTP_RETRY_INTERVAL_MIN_USEC`
  - `NTP_RETRY_INTERVAL_MAX_USEC` (macro, line 18) `#define NTP_RETRY_INTERVAL_MAX_USEC`
  - `DEFAULT_CONNECTION_RETRY_USEC` (macro, line 20) `#define DEFAULT_CONNECTION_RETRY_USEC`
  - `DEFAULT_SAVE_TIME_INTERVAL_USEC` (macro, line 22) `#define DEFAULT_SAVE_TIME_INTERVAL_USEC`
- Depends on: `src/basic/list.h`, `src/basic/ratelimit.h`, `src/basic/time-util.h`, `src/timesync/timesyncd-forward.h`, `src/timesync/timesyncd-ntp-message.h`
- Imported by: `src/timesync/test-timesync.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.c`, `src/timesync/timesyncd.c`

## src/timesync/timesyncd-ntp-message.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ntp_ts` (struct, line 24)
  - `ntp_ts_short` (struct, line 29)
  - `ntp_msg` (struct, line 34)
  - `NTP_LEAP_PLUSSEC` (macro, line 8) `#define NTP_LEAP_PLUSSEC`
  - `NTP_LEAP_MINUSSEC` (macro, line 9) `#define NTP_LEAP_MINUSSEC`
  - `NTP_LEAP_NOTINSYNC` (macro, line 10) `#define NTP_LEAP_NOTINSYNC`
  - `NTP_MODE_CLIENT` (macro, line 11) `#define NTP_MODE_CLIENT`
  - `NTP_MODE_SERVER` (macro, line 12) `#define NTP_MODE_SERVER`
  - `NTP_FIELD_LEAP` (macro, line 13) `#define NTP_FIELD_LEAP(f)`
  - `NTP_FIELD_VERSION` (macro, line 14) `#define NTP_FIELD_VERSION(f)`
  - `NTP_FIELD_MODE` (macro, line 15) `#define NTP_FIELD_MODE(f)`
  - `NTP_FIELD` (macro, line 16) `#define NTP_FIELD(l, v, m)`
  - `OFFSET_1900_1970` (macro, line 22) `#define OFFSET_1900_1970`
- Depends on: `src/basic/sparse-endian.h`, `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/timesyncd-manager.h`

## src/timesync/timesyncd-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server_address_new` (function, line 18) `int server_address_new(
                ServerName *n,
                ServerAddress **ret,
     ...`
  - `server_address_free` (function, line 51) `ServerAddress* server_address_free(ServerAddress *a)`
  - `enable_ntp_server_defer_event` (function, line 65) `static int enable_ntp_server_defer_event(Manager *m, ServerType type)`
  - `server_name_new` (function, line 80) `int server_name_new(
                Manager *m,
                ServerName **ret,
              ...`
  - `server_name_free` (function, line 140) `ServerName *server_name_free(ServerName *n)`
  - `server_name_flush_addresses` (function, line 174) `void server_name_flush_addresses(ServerName *n)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ServerAddress` (struct, line 17)
  - `ServerName` (struct, line 26)
  - `ServerType` (enum, line 8)
  - `server_address_pretty` (function, line 40) `static inline int server_address_pretty(ServerAddress *a, char **pretty)`
  - `server_address_new` (function, line 38) `int server_address_new(ServerName *n, ServerAddress **ret, const union sockaddr_union *sockaddr, socklen_t socklen);`
  - `server_address_free` (function, line 39) `ServerAddress* server_address_free(ServerAddress *a);`
  - `server_name_new` (function, line 44) `int server_name_new(Manager *m, ServerName **ret, ServerType type,const char *string);`
  - `server_name_free` (function, line 45) `ServerName *server_name_free(ServerName *n);`
  - `server_name_flush_addresses` (function, line 46) `void server_name_flush_addresses(ServerName *n);`
- Depends on: `src/basic/list.h`, `src/basic/socket-util.h`, `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/test-timesync.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.c`

## src/timesync/timesyncd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `advance_tstamp` (function, line 26) `static int advance_tstamp(int fd, usec_t epoch)`
  - `load_clock_timestamp` (function, line 72) `static int load_clock_timestamp(void)`
  - `run` (function, line 125) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/clock-util.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`, `src/timesync/timesyncd-bus.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`

## src/timesync/wait-sync.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ClockState` (struct, line 18)
  - `timerfd_fd` (type_alias, line 17) `typedef struct ClockState { int timerfd_fd;`
  - `clock_state_release_timerfd` (function, line 29) `static void clock_state_release_timerfd(ClockState *sp)`
  - `clock_state_release` (function, line 34) `static void clock_state_release(ClockState *sp)`
  - `update_notify_run_systemd_timesync` (function, line 42) `static int update_notify_run_systemd_timesync(ClockState *sp)`
  - `timerfd_handler` (function, line 47) `static int timerfd_handler(sd_event_source *s,
                           int fd,
               ...`
  - `process_inotify_event` (function, line 56) `static void process_inotify_event(sd_event *event, ClockState *sp, struct inotify_event *e)`
  - `inotify_handler` (function, line 72) `static int inotify_handler(sd_event_source *s,
                           int fd,
               ...`
  - `clock_state_update` (function, line 94) `static int clock_state_update(
                ClockState *sp,
                sd_event *event)`
  - `run` (function, line 173) `static int run(int argc, char * argv[])`
  - `adjtimex` (function, line 107) `* value of adjtimex(2), which supports the NTP time adjustment protocol. * * The kernel determines whether the clock is synchronized using driver-specific tests, based on time * information passed by `
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/inotify-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`
