# Subsystem: timesync

## src/timesync/test-timesync.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 9) `TEST(manager_parse_string)`
  - `assert_se` (function, line 15) `assert_se(manager_new(&m) == 0);`
  - `DEFINE_TEST_MAIN` (function, line 27) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/shared/tests.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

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
  - `assert` (function, line 30) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 43) `return sd_bus_message_close_container(reply);`
  - `manager_flush_runtime_servers` (function, line 77) `manager_flush_runtime_servers(m);`
  - `log_error_errno` (function, line 84) `return log_error_errno(r, "Failed to add runtime server '%s': %m", *name);`
  - `manager_set_server_name` (function, line 90) `manager_set_server_name(m, NULL);`
  - `sd_bus_reply_method_return` (function, line 92) `return sd_bus_reply_method_return(message, NULL);`
  - `sd_bus_message_append` (function, line 109) `return sd_bus_message_append(reply, "s", *s ? (*s)->string : NULL);`
  - `FAMILY_ADDRESS_SIZE` (function, line 146) `FAMILY_ADDRESS_SIZE(a->sockaddr.sa.sa_family));`
  - `NTP_FIELD_LEAP` (function, line 180) `NTP_FIELD_LEAP(m->ntpmsg.field), NTP_FIELD_VERSION(m->ntpmsg.field), NTP_FIELD_MODE(m->ntpmsg.field), m->ntpmsg.stratum, m->ntpmsg.precision, ntp_ts_short_to_usec(&m->ntpmsg.root_delay), ntp_ts_short_`
  - `timespec_load` (function, line 195) `timespec_load(&m->origin_time), ntp_ts_to_usec(&m->ntpmsg.recv_time), ntp_ts_to_usec(&m->ntpmsg.trans_time), timespec_load(&m->dest_time), m->spike, m->packet_count, (usec_t) (m->samples_jitter * USEC`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/dns-domain.h`, `src/systemd/sd-bus.h`, `src/timesync/timesyncd-bus.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_connect_bus` (function, line 7) `int manager_connect_bus(Manager *m);`
  - `manager_object` (variable, line 5) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd.c`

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
  - `assert` (function, line 16) `assert(m);`
  - `log_error` (function, line 39) `log_error("Invalid NTP server name or address, ignoring: %s", word);`
  - `manager_flush_server_names` (function, line 88) `manager_flush_server_names(m, ltype);`
  - `log_syntax` (function, line 99) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse NTP server string '%s', ignoring: %m", rvalue);`
  - `log_warning` (function, line 122) `log_warning("Invalid PollIntervalMinSec=. Using default value.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `timesyncd_gperf_lookup` (function, line 5) `const struct ConfigPerfItem* timesyncd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `manager_parse_server_string` (function, line 7) `int manager_parse_server_string(Manager *m, ServerType type, const char *string);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 9) `CONFIG_PARSER_PROTOTYPE(config_parse_servers);`
  - `manager_parse_config_file` (function, line 11) `int manager_parse_config_file(Manager *m);`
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
  - `be16toh` (function, line 72) `return be16toh(ts->sec) + (be16toh(ts->frac) / 65536.0);`
  - `be32toh` (function, line 76) `return be32toh(ts->sec) + ((double)be32toh(ts->frac) / UINT_MAX);`
  - `assert` (function, line 86) `assert(m->current_server_name);`
  - `server_address_pretty` (function, line 89) `server_address_pretty(m->current_server_address, &pretty);`
  - `log_info` (function, line 91) `log_info("Timed out waiting for reply from %s (%s).", strna(pretty), m->current_server_name->string);`
  - `log_warning_errno` (function, line 119) `log_warning_errno(r, "Failed to set up connection socket: %m");`
  - `random_bytes` (function, line 128) `random_bytes(&m->request_nonce, sizeof(m->request_nonce));`
  - `assert_se` (function, line 137) `assert_se(clock_gettime(CLOCK_BOOTTIME, &m->trans_time_mon) >= 0);`
  - `log_debug` (function, line 143) `log_debug("Sent NTP request to %s (%s).", strna(pretty), m->current_server_name->string);`
  - `log_debug_errno` (function, line 145) `log_debug_errno(errno, "Sending NTP request to %s (%s) failed: %m", strna(pretty), m->current_server_name->string);`
  - `now` (function, line 165) `now(CLOCK_BOOTTIME) + TIMEOUT_USEC, 0, manager_timeout, m);`
  - `sd_event_source_set_enabled` (function, line 194) `return sd_event_source_set_enabled(m->event_timer, SD_EVENT_ONESHOT);`
  - `sd_event_add_time_relative` (function, line 197) `return sd_event_add_time_relative( m->event, &m->event_timer, CLOCK_BOOTTIME, next, 0, manager_timer, m);`
  - `FOREACH_ELEMENT` (function, line 338) `FOREACH_ELEMENT(sample, m->samples) j += pow(sample->offset - m->samples[idx_min].offset, 2);`
  - `log_warning` (function, line 424) `log_warning("Server connection returned error.");`
  - `triple_timestamp_now` (function, line 571) `triple_timestamp_now(&dts);`
  - `log_struct` (function, line 620) `log_struct(LOG_INFO, LOG_MESSAGE("Initial clock synchronization to %s.", FORMAT_TIMESTAMP_STYLE(dts.realtime, TIMESTAMP_US)), LOG_MESSAGE_ID(SD_MESSAGE_TIME_SYNC_STR), LOG_ITEM("MONOTONIC_USEC=" USEC_`
  - `sd_event_add_io` (function, line 664) `return sd_event_add_io(m->event, &m->event_receive, m->server_socket, EPOLLIN, manager_receive_response, m);`
  - `assert_return` (function, line 680) `assert_return(m->current_server_name, -EHOSTUNREACH);`
  - `log_error` (function, line 772) `log_error("Failed to find suitable address for host %s.", m->current_server_name->string);`
  - `res_init` (function, line 873) `res_init();`
  - `server_name_flush_addresses` (function, line 876) `server_name_flush_addresses(m->current_server_name);`
  - `sd_event_source_unref` (function, line 951) `sd_event_source_unref(m->event_retry);`
  - `sd_network_monitor_unref` (function, line 955) `sd_network_monitor_unref(m->network_monitor);`
  - `sd_resolve_unref` (function, line 960) `sd_resolve_unref(m->resolve);`
  - `sd_event_unref` (function, line 962) `sd_event_unref(m->event);`
  - `sd_bus_flush_close_unref` (function, line 963) `sd_bus_flush_close_unref(m->bus);`
  - `hashmap_free` (function, line 965) `hashmap_free(m->polkit_registry);`
  - `mfree` (function, line 967) `return mfree(m);`
  - `log_error_errno` (function, line 995) `log_error_errno(r, "Failed to check validity of NTP server name or address '%s': %m", *i);`
  - `log_oom` (function, line 1012) `log_oom();`
  - `server_name_free` (function, line 1022) `server_name_free(n);`
  - `sd_network_monitor_flush` (function, line 1045) `sd_network_monitor_flush(m->network_monitor);`
  - `log_full` (function, line 1059) `log_full(m->talking ? LOG_INFO : LOG_DEBUG, "No network connectivity, watching for changes.");`
  - `sd_bus_emit_properties_changed_strv` (function, line 1240) `return sd_bus_emit_properties_changed_strv( manager->bus, "/org/freedesktop/timesync1", "org.freedesktop.timesync1.Manager", properties);`
  - `ADJ_SETOFFSET` (macro, line 41) `#define ADJ_SETOFFSET`
  - `NTP_ACCURACY_SEC` (macro, line 45) `#define NTP_ACCURACY_SEC`
  - `NTP_MAX_ADJUST` (macro, line 52) `#define NTP_MAX_ADJUST`
  - `NTP_ROOT_DISTANCE_MAX_USEC` (macro, line 55) `#define NTP_ROOT_DISTANCE_MAX_USEC`
  - `NTP_MAX_MISSED_REPLIES` (macro, line 58) `#define NTP_MAX_MISSED_REPLIES`
  - `RATELIMIT_INTERVAL_USEC` (macro, line 59) `#define RATELIMIT_INTERVAL_USEC`
  - `RATELIMIT_BURST` (macro, line 61) `#define RATELIMIT_BURST`
  - `TIMEOUT_USEC` (macro, line 62) `#define TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/ratelimit.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/ip.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-resolve/resolve-private.h`, `src/shared/clock-util.h`, `src/shared/common-signal.h`, `src/shared/dns-domain.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-network.h`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`

## src/timesync/timesyncd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 24)
  - `LIST_HEAD` (function, line 28) `LIST_HEAD(ServerName, system_servers);`
  - `manager_new` (function, line 109) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 111) `Manager* manager_free(Manager *m);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 112) `DEFINE_TRIVIAL_CLEANUP_FUNC(Manager*, manager_free);`
  - `manager_set_server_name` (function, line 114) `void manager_set_server_name(Manager *m, ServerName *n);`
  - `manager_set_server_address` (function, line 116) `void manager_set_server_address(Manager *m, ServerAddress *a);`
  - `manager_flush_server_names` (function, line 117) `void manager_flush_server_names(Manager *m, ServerType t);`
  - `manager_flush_runtime_servers` (function, line 118) `void manager_flush_runtime_servers(Manager *m);`
  - `manager_connect` (function, line 119) `int manager_connect(Manager *m);`
  - `manager_disconnect` (function, line 121) `void manager_disconnect(Manager *m);`
  - `manager_setup_save_time_event` (function, line 122) `int manager_setup_save_time_event(Manager *m);`
  - `bus_manager_emit_ntp_server_changed` (function, line 124) `int bus_manager_emit_ntp_server_changed(Manager *m);`
  - `NTP_POLL_INTERVAL_MIN_USEC` (macro, line 14) `#define NTP_POLL_INTERVAL_MIN_USEC`
  - `NTP_POLL_INTERVAL_MAX_USEC` (macro, line 15) `#define NTP_POLL_INTERVAL_MAX_USEC`
  - `NTP_RETRY_INTERVAL_MIN_USEC` (macro, line 16) `#define NTP_RETRY_INTERVAL_MIN_USEC`
  - `NTP_RETRY_INTERVAL_MAX_USEC` (macro, line 18) `#define NTP_RETRY_INTERVAL_MAX_USEC`
  - `DEFAULT_CONNECTION_RETRY_USEC` (macro, line 19) `#define DEFAULT_CONNECTION_RETRY_USEC`
  - `DEFAULT_SAVE_TIME_INTERVAL_USEC` (macro, line 21) `#define DEFAULT_SAVE_TIME_INTERVAL_USEC`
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
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 15) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(server_type, ServerType);`
  - `assert` (function, line 25) `assert(n);`
  - `memcpy` (function, line 39) `memcpy(&a->sockaddr, sockaddr, socklen);`
  - `LIST_INSERT_AFTER` (function, line 43) `LIST_INSERT_AFTER(addresses, n->addresses, tail, a);`
  - `LIST_REMOVE` (function, line 56) `LIST_REMOVE(addresses, a->name->addresses, a);`
  - `mfree` (function, line 61) `return mfree(a);`
  - `free` (function, line 102) `free(n);`
  - `LIST_APPEND` (function, line 107) `case SERVER_SYSTEM: LIST_APPEND(names, m->system_servers, n);`
  - `assert_not_reached` (function, line 119) `default: assert_not_reached();`
  - `log_debug` (function, line 131) `log_debug("Added new %s server %s.", server_type_to_string(type), string);`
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
  - `LIST_FIELDS` (function, line 22) `LIST_FIELDS(ServerAddress, addresses);`
  - `LIST_HEAD` (function, line 33) `LIST_HEAD(ServerAddress, addresses);`
  - `server_address_new` (function, line 37) `int server_address_new(ServerName *n, ServerAddress **ret, const union sockaddr_union *sockaddr, socklen_t socklen);`
  - `server_address_free` (function, line 39) `ServerAddress* server_address_free(ServerAddress *a);`
  - `sockaddr_pretty` (function, line 41) `return sockaddr_pretty(&a->sockaddr.sa, a->socklen, true, true, pretty);`
  - `server_name_new` (function, line 43) `int server_name_new(Manager *m, ServerName **ret, ServerType type,const char *string);`
  - `server_name_free` (function, line 45) `ServerName *server_name_free(ServerName *n);`
  - `server_name_flush_addresses` (function, line 46) `void server_name_flush_addresses(ServerName *n);`
- Depends on: `src/basic/list.h`, `src/basic/socket-util.h`, `src/timesync/timesyncd-forward.h`
- Imported by: `src/timesync/test-timesync.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.c`

## src/timesync/timesyncd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `advance_tstamp` (function, line 25) `static int advance_tstamp(int fd, usec_t epoch)`
  - `load_clock_timestamp` (function, line 71) `static int load_clock_timestamp(void)`
  - `run` (function, line 124) `static int run(int argc, char *argv[])`
  - `assert` (function, line 27) `assert(fd >= 0);`
  - `timespec_store` (function, line 47) `timespec_store(&ts[0], c);`
  - `log_warning_errno` (function, line 53) `log_warning_errno(errno, "Unable to update mtime of timestamp file, ignoring: %m");`
  - `log_debug` (function, line 61) `log_debug("Successfully touched timestamp file.");`
  - `log_struct` (function, line 114) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_TIME_BUMP_STR), LOG_ITEM("REALTIME_USEC=" USEC_FMT, epoch + 1), LOG_ITEM("DIRECTION=forwards"), LOG_MESSAGE("System clock time advanced to %s: %s", epoch`
  - `log_set_facility` (function, line 129) `log_set_facility(LOG_CRON);`
  - `log_setup` (function, line 131) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 135) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 140) `umask(0022);`
  - `log_info` (function, line 159) `log_info("The system is configured to read the RTC time in the local time zone. " "This mode cannot be fully supported. All system time to RTC updates are disabled.");`
  - `DEFINE_MAIN_FUNCTION` (function, line 199) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/clock-util.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`, `src/timesync/timesyncd-bus.h`, `src/timesync/timesyncd-conf.h`, `src/timesync/timesyncd-manager.h`

## src/timesync/wait-sync.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ClockState` (struct, line 18)
  - `timerfd_fd` (type_alias, line 17) `typedef struct ClockState { int timerfd_fd;`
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
  - `log_warning_errno` (function, line 85) `return log_warning_errno(errno, "Lost access to inotify: %m");`
  - `FOREACH_INOTIFY_EVENT_WARN` (function, line 88) `FOREACH_INOTIFY_EVENT_WARN(e, buffer, l) process_inotify_event(event, sp, e);`
  - `adjtimex` (function, line 107) `* value of adjtimex(2), which supports the NTP time adjustment protocol. * * The kernel determines whether the clock is synchronized using driver-specific tests, based on time * information passed by `
  - `log_error_errno` (function, line 130) `log_error_errno(r, "Failed to create timerfd: %m");`
  - `log_info` (function, line 145) `log_info("adjtime state %i status %x time %s", sp->adjtime_state, (unsigned) tx.status, FORMAT_TIMESTAMP_STYLE(t, TIMESTAMP_US_UTC) ?: "unrepresentable");`
  - `DEFINE_MAIN_FUNCTION` (function, line 229) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/inotify-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`
