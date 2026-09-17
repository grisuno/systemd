# Subsystem: resolve

## src/resolve/fuzz-dns-packet.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/shared/dns-packet.h`

## src/resolve/fuzz-etc-hosts.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/resolve/resolved-etc-hosts.h`

## src/resolve/fuzz-resource-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/fuzz/fuzz.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/systemd/sd-json.h`

## src/resolve/resolvconf-compat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupType` (enum, line 17)
  - `resolvconf_help` (function, line 23) `static int resolvconf_help(void)`
  - `parse_nameserver` (function, line 57) `static int parse_nameserver(const char *string)`
  - `parse_search_domain` (function, line 80) `static int parse_search_domain(const char *string)`
  - `parse_stdin` (function, line 103) `static int parse_stdin(LookupType lookup_type)`
  - `resolvconf_parse_argv` (function, line 172) `int resolvconf_parse_argv(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/resolve/resolvconf-compat.h`, `src/resolve/resolvectl.h`, `src/shared/pretty-print.h`

## src/resolve/resolvconf-compat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolvconf_parse_argv` (function, line 4) `int resolvconf_parse_argv(int argc, char *argv[]);`
- Imported by: `src/resolve/resolvconf-compat.c`, `src/resolve/resolvectl.c`

## src/resolve/resolvectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `statistics` (struct, line 1189)
  - `transactions` (struct, line 1206)
  - `cache` (struct, line 1229)
  - `dnsssec` (struct, line 1246)
  - `MonitorQueryParams` (struct, line 2640)
  - `item_info` (struct, line 2804)
  - `scope_info` (struct, line 2863)
  - `server_state` (struct, line 2974)
  - `RawType` (enum, line 74)
  - `StatusMode` (enum, line 97)
  - `acquire_bus` (function, line 125) `static int acquire_bus(sd_bus **ret)`
  - `ifname_mangle_full` (function, line 141) `int ifname_mangle_full(const char *s, bool drop_protocol_specifier)`
  - `print_source` (function, line 211) `static void print_source(uint64_t flags, usec_t rtt)`
  - `print_ifindex_comment` (function, line 251) `static void print_ifindex_comment(int printed_so_far, int ifindex)`
  - `resolve_host_error` (function, line 267) `static int resolve_host_error(const char *name, int r, const sd_bus_error *error)`
  - `resolve_host` (function, line 274) `static int resolve_host(sd_bus *bus, const char *name)`
  - `resolve_address` (function, line 373) `static int resolve_address(sd_bus *bus, int family, const union in_addr_union *address, int ifindex)`
  - `output_rr_packet` (function, line 470) `static int output_rr_packet(const void *d, size_t l, int ifindex)`
  - `idna_candidate` (function, line 519) `static int idna_candidate(const char *name, char **ret)`
  - `single_label_nonsynthetic` (function, line 538) `static bool single_label_nonsynthetic(const char *name)`
  - `resolve_record` (function, line 561) `static int resolve_record(sd_bus *bus, const char *name, uint16_t class, uint16_t type, bool warn...`
  - `resolve_rfc4501` (function, line 680) `static int resolve_rfc4501(sd_bus *bus, const char *name)`
  - `verb_query` (function, line 790) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 803) `else
                STRV_FOREACH(p, strv_skip(argv, 1))`
  - `resolve_service` (function, line 821) `static int resolve_service(sd_bus *bus, const char *name, const char *type, const char *domain)`
  - `verb_service` (function, line 1000) `static int verb_service(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `resolve_openpgp` (function, line 1020) `static int resolve_openpgp(sd_bus *bus, const char *address)`
  - `verb_openpgp` (function, line 1082) `static int verb_openpgp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `resolve_tlsa` (function, line 1103) `static int resolve_tlsa(sd_bus *bus, const char *family, const char *address)`
  - `service_family_is_valid` (function, line 1135) `static bool service_family_is_valid(const char *s)`
  - `verb_tlsa` (function, line 1139) `static int verb_tlsa(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_statistics` (function, line 1166) `static int verb_show_statistics(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reset_statistics` (function, line 1331) `static int verb_reset_statistics(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_flush_caches` (function, line 1356) `static int verb_flush_caches(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reset_server_features` (function, line 1372) `static int verb_reset_server_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `status_print_strv` (function, line 1388) `static int status_print_strv(DNSConfiguration *c,  char **p)`
  - `STRV_FOREACH` (function, line 1403) `STRV_FOREACH(i, p)`
  - `status_print_string` (function, line 1421) `static void status_print_string(DNSConfiguration *c, const char *p)`
  - `status_print_header` (function, line 1441) `static void status_print_header(DNSConfiguration *c)`
  - `dump_list` (function, line 1459) `static int dump_list(Table *table, const char *field, char * const *l)`
  - `strv_extend_extended_bool` (function, line 1474) `static int strv_extend_extended_bool(char ***strv, const char *name, const char *value)`
  - `status_json_filter_fields` (function, line 1486) `static int status_json_filter_fields(sd_json_variant **configuration, StatusMode mode)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1499) `JSON_VARIANT_ARRAY_FOREACH(w, *configuration)`
  - `status_json_filter_links` (function, line 1516) `static int status_json_filter_links(sd_json_variant **configuration, char **links)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1535) `JSON_VARIANT_ARRAY_FOREACH(w, *configuration)`
  - `varlink_dump_dns_configuration` (function, line 1560) `static int varlink_dump_dns_configuration(sd_json_variant **ret)`
  - `format_dns_server_one` (function, line 1586) `static int format_dns_server_one(DNSConfiguration *configuration, DNSServer *s, char **ret)`
  - `format_dns_servers` (function, line 1614) `static int format_dns_servers(DNSConfiguration *configuration, OrderedSet *servers, char ***ret)`
  - `ORDERED_SET_FOREACH` (function, line 1621) `ORDERED_SET_FOREACH(s, servers)`
  - `format_search_domains` (function, line 1637) `static int format_search_domains(DNSConfiguration *configuration, OrderedSet *domains, char ***ret)`
  - `ORDERED_SET_FOREACH` (function, line 1644) `ORDERED_SET_FOREACH(d, domains)`
  - `format_protocol_status` (function, line 1666) `static int format_protocol_status(DNSConfiguration *configuration, char ***ret)`
  - `format_scopes_string` (function, line 1701) `static int format_scopes_string(DNSConfiguration *configuration, char **ret)`
  - `SET_FOREACH` (function, line 1712) `SET_FOREACH(scope, configuration->dns_scopes)`
  - `print_configuration` (function, line 1742) `static int print_configuration(DNSConfiguration *configuration, StatusMode mode, bool *empty_line)`
  - `status_full` (function, line 1903) `static int status_full(StatusMode mode, char **links)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1927) `JSON_VARIANT_ARRAY_FOREACH(w, v)`
  - `ORDERED_SET_FOREACH` (function, line 1956) `ORDERED_SET_FOREACH(c, link_configs)`
  - `ORDERED_SET_FOREACH` (function, line 1962) `ORDERED_SET_FOREACH(c, delegate_configs)`
  - `status_all` (function, line 1971) `static int status_all(StatusMode mode)`
  - `status_ifindex` (function, line 1975) `static int status_ifindex(int ifindex, StatusMode mode)`
  - `verb_status` (function, line 1988) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_dns` (function, line 1992) `static int call_dns(sd_bus *bus, char **dns, const BusLocator *locator, sd_bus_error *error, bool...`
  - `verb_dns` (function, line 2065) `static int verb_dns(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_domain` (function, line 2104) `static int call_domain(sd_bus *bus, char **domain, const BusLocator *locator, sd_bus_error *error)`
  - `verb_domain` (function, line 2150) `static int verb_domain(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_default_route` (function, line 2189) `static int verb_default_route(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_llmnr` (function, line 2233) `static int verb_llmnr(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_mdns` (function, line 2291) `static int verb_mdns(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dns_over_tls` (function, line 2355) `static int verb_dns_over_tls(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dnssec` (function, line 2401) `static int verb_dnssec(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_nta` (function, line 2441) `static int call_nta(sd_bus *bus, char **nta, const BusLocator *locator,  sd_bus_error *error)`
  - `verb_nta` (function, line 2462) `static int verb_nta(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_revert_link` (function, line 2520) `static int verb_revert_link(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_log_level` (function, line 2557) `static int verb_log_level(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_question` (function, line 2570) `static int print_question(char prefix, const char *color, sd_json_variant *question)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2576) `JSON_VARIANT_ARRAY_FOREACH(q, question)`
  - `print_answer` (function, line 2597) `static int print_answer(sd_json_variant *answer)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2601) `JSON_VARIANT_ARRAY_FOREACH(a, answer)`
  - `monitor_query_params_done` (function, line 2652) `static void monitor_query_params_done(MonitorQueryParams *p)`
  - `monitor_query_dump` (function, line 2660) `static void monitor_query_dump(sd_json_variant *v)`
  - `monitor_reply` (function, line 2712) `static int monitor_reply(
                sd_varlink *link,
                sd_json_variant *para...`
  - `verb_monitor` (function, line 2753) `static int verb_monitor(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `dump_cache_item` (function, line 2802) `static int dump_cache_item(sd_json_variant *item)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2835) `JSON_VARIANT_ARRAY_FOREACH(i, item_info.rrs)`
  - `dump_cache_scope` (function, line 2861) `static int dump_cache_scope(sd_json_variant *scope)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2911) `JSON_VARIANT_ARRAY_FOREACH(i, scope_info.cache)`
  - `verb_show_cache` (function, line 2927) `static int verb_show_cache(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2958) `JSON_VARIANT_ARRAY_FOREACH(i, d)`
  - `dump_server_state` (function, line 2970) `static int dump_server_state(sd_json_variant *server)`
  - `verb_show_server_state` (function, line 3107) `static int verb_show_server_state(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 3138) `JSON_VARIANT_ARRAY_FOREACH(i, d)`
  - `help_protocol_types` (function, line 3150) `static void help_protocol_types(void)`
  - `help_dns_types` (function, line 3162) `static void help_dns_types(void)`
  - `help_dns_classes` (function, line 3169) `static void help_dns_classes(void)`
  - `compat_help` (function, line 3176) `static int compat_help(void)`
  - `native_help` (function, line 3235) `static int native_help(void)`
  - `verb_help` (function, line 3314) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `compat_parse_argv` (function, line 3318) `static int compat_parse_argv(int argc, char *argv[])`
  - `native_parse_argv` (function, line 3633) `static int native_parse_argv(int argc, char *argv[])`
  - `native_main` (function, line 3911) `static int native_main(int argc, char *argv[])`
  - `translate` (function, line 3943) `static int translate(const char *verb, const char *single_arg, size_t num_args, char **args)`
  - `compat_main` (function, line 3963) `static int compat_main(int argc, char *argv[])`
  - `run` (function, line 4060) `static int run(int argc, char **argv)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/format-ifname.h`, `src/basic/hostname-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolvconf-compat.h`, `src/resolve/resolvectl.h`, `src/resolve/resolved-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/dns-configuration.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/shared/verb-log-control.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-varlink.h`

## src/resolve/resolvectl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExecutionMode` (enum, line 6)
  - `ifname_mangle` (function, line 29) `static inline int ifname_mangle(const char *s)`
  - `ifname_resolvconf_mangle` (function, line 32) `static inline int ifname_resolvconf_mangle(const char *s)`
  - `ifname_mangle_full` (function, line 28) `int ifname_mangle_full(const char *s, bool drop_protocol_specifier);`
  - `arg_mode` (variable, line 22) `extern ExecutionMode arg_mode;`
  - `arg_set_dns` (variable, line 23) `extern char **arg_set_dns;`
  - `arg_set_domain` (variable, line 24) `extern char **arg_set_domain;`
  - `arg_disable_default_route` (variable, line 25) `extern bool arg_disable_default_route;`
  - `arg_ifindex_permissive` (variable, line 26) `extern bool arg_ifindex_permissive;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/resolve/resolvconf-compat.c`, `src/resolve/resolvectl.c`

## src/resolve/resolved-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_query_new_for_bus` (function, line 48) `static int dns_query_new_for_bus(
                Manager *m,
                DnsQuery **ret,
   ...`
  - `query_on_bus_track` (function, line 66) `static int query_on_bus_track(sd_bus_track *t, void *userdata)`
  - `dns_query_bus_track` (function, line 79) `static int dns_query_bus_track(DnsQuery *q, sd_bus_message *m)`
  - `dns_query_steal_request` (function, line 98) `static sd_bus_message *dns_query_steal_request(DnsQuery *q)`
  - `_sd_printf_` (function, line 109) `_sd_printf_(3, 4) static int reply_method_errorf(
                DnsQuery *query,
              ...`
  - `_sd_printf_` (function, line 133) `_sd_printf_(3, 4) static int reply_method_errnof(
                DnsQuery *query,
              ...`
  - `reply_query_state` (function, line 160) `static int reply_query_state(DnsQuery *q)`
  - `append_address` (function, line 248) `static int append_address(sd_bus_message *reply, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_hostname_complete` (function, line 288) `static void bus_method_resolve_hostname_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 328) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `parse_as_address` (function, line 380) `static int parse_as_address(sd_bus_message *m, int ifindex, const char *hostname, int family, uin...`
  - `bus_client_log` (function, line 445) `void bus_client_log(sd_bus_message *m, const char *what)`
  - `bus_method_resolve_hostname` (function, line 470) `static int bus_method_resolve_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_resolve_address_complete` (function, line 536) `static void bus_method_resolve_address_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 574) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_address` (function, line 619) `static int bus_method_resolve_address(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_message_append_rr` (function, line 677) `static int bus_message_append_rr(sd_bus_message *m, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_record_complete` (function, line 705) `static void bus_method_resolve_record_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 744) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_record` (function, line 781) `static int bus_method_resolve_record(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `append_srv` (function, line 853) `static int append_srv(DnsQuery *q, sd_bus_message *reply, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 869) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 886) `DNS_ANSWER_FOREACH(zz, aux->answer)`
  - `LIST_FOREACH` (function, line 927) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 945) `DNS_ANSWER_FOREACH_IFINDEX(zz, ifindex, aux->answer)`
  - `append_txt` (function, line 985) `static int append_txt(sd_bus_message *reply, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 995) `LIST_FOREACH(items, i, rr->txt.items)`
  - `resolve_service_all_complete` (function, line 1008) `static void resolve_service_all_complete(DnsQuery *query)`
  - `LIST_FOREACH` (function, line 1029) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 1089) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 1121) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `resolve_service_hostname_complete` (function, line 1165) `static void resolve_service_hostname_complete(DnsQuery *q)`
  - `resolve_service_hostname` (function, line 1185) `static int resolve_service_hostname(DnsQuery *q, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_service_complete` (function, line 1231) `static void bus_method_resolve_service_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 1261) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_service` (function, line 1312) `static int bus_method_resolve_service(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_dns_server_append` (function, line 1391) `int bus_dns_server_append(
                sd_bus_message *reply,
                DnsServer *s,
 ...`
  - `bus_property_get_dns_servers_internal` (function, line 1449) `static int bus_property_get_dns_servers_internal(
                sd_bus *bus,
                co...`
  - `LIST_FOREACH` (function, line 1469) `LIST_FOREACH(servers, s, m->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1475) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, s, l->dns_servers)`
  - `bus_property_get_dns_servers` (function, line 1485) `static int bus_property_get_dns_servers(
                sd_bus *bus,
                const char ...`
  - `bus_property_get_dns_servers_ex` (function, line 1496) `static int bus_property_get_dns_servers_ex(
                sd_bus *bus,
                const ch...`
  - `bus_property_get_fallback_dns_servers_internal` (function, line 1507) `static int bus_property_get_fallback_dns_servers_internal(
                sd_bus *bus,
         ...`
  - `LIST_FOREACH` (function, line 1526) `LIST_FOREACH(servers, s, *f)`
  - `bus_property_get_fallback_dns_servers` (function, line 1535) `static int bus_property_get_fallback_dns_servers(
                sd_bus *bus,
                co...`
  - `bus_property_get_fallback_dns_servers_ex` (function, line 1546) `static int bus_property_get_fallback_dns_servers_ex(
                sd_bus *bus,
               ...`
  - `bus_property_get_current_dns_server_internal` (function, line 1557) `static int bus_property_get_current_dns_server_internal(
                sd_bus *bus,
           ...`
  - `bus_property_get_current_dns_server` (function, line 1577) `static int bus_property_get_current_dns_server(
                sd_bus *bus,
                cons...`
  - `bus_property_get_current_dns_server_ex` (function, line 1588) `static int bus_property_get_current_dns_server_ex(
                sd_bus *bus,
                c...`
  - `bus_property_get_domains` (function, line 1599) `static int bus_property_get_domains(
                sd_bus *bus,
                const char *pat...`
  - `LIST_FOREACH` (function, line 1618) `LIST_FOREACH(domains, d, m->search_domains)`
  - `HASHMAP_FOREACH` (function, line 1624) `HASHMAP_FOREACH(l, m->links)`
  - `LIST_FOREACH` (function, line 1625) `LIST_FOREACH(domains, d, l->search_domains)`
  - `bus_property_get_transaction_statistics` (function, line 1635) `static int bus_property_get_transaction_statistics(
                sd_bus *bus,
                ...`
  - `bus_property_get_cache_statistics` (function, line 1653) `static int bus_property_get_cache_statistics(
                sd_bus *bus,
                const ...`
  - `LIST_FOREACH` (function, line 1667) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `bus_property_get_dnssec_statistics` (function, line 1676) `static int bus_property_get_dnssec_statistics(
                sd_bus *bus,
                const...`
  - `bus_property_get_resolv_conf_mode` (function, line 1701) `static int bus_property_get_resolv_conf_mode(
                sd_bus *bus,
                const ...`
  - `bus_method_reset_statistics` (function, line 1723) `static int bus_method_reset_statistics(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `get_any_link` (function, line 1735) `static int get_any_link(Manager *m, int ifindex, Link **ret, sd_bus_error *error)`
  - `call_link_method` (function, line 1749) `static int call_link_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handler...`
  - `bus_method_set_link_dns_servers` (function, line 1768) `static int bus_method_set_link_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers_ex` (function, line 1772) `static int bus_method_set_link_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `bus_method_set_link_domains` (function, line 1776) `static int bus_method_set_link_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_default_route` (function, line 1780) `static int bus_method_set_link_default_route(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_method_set_link_llmnr` (function, line 1784) `static int bus_method_set_link_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_mdns` (function, line 1788) `static int bus_method_set_link_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dns_over_tls` (function, line 1792) `static int bus_method_set_link_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `bus_method_set_link_dnssec` (function, line 1796) `static int bus_method_set_link_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dnssec_negative_trust_anchors` (function, line 1800) `static int bus_method_set_link_dnssec_negative_trust_anchors(sd_bus_message *message, void *userd...`
  - `bus_method_revert_link` (function, line 1804) `static int bus_method_revert_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_get_link` (function, line 1808) `static int bus_method_get_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_flush_caches` (function, line 1831) `static int bus_method_flush_caches(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reset_server_features` (function, line 1843) `static int bus_method_reset_server_features(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `dnssd_registered_service_on_bus_track` (function, line 1856) `static int dnssd_registered_service_on_bus_track(sd_bus_track *t, void *userdata)`
  - `bus_method_register_service` (function, line 1867) `static int bus_method_register_service(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `call_dnssd_method` (function, line 2043) `static int call_dnssd_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handle...`
  - `bus_method_unregister_service` (function, line 2070) `static int bus_method_unregister_service(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `bus_method_get_delegate` (function, line 2078) `static int bus_method_get_delegate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_list_delegates` (function, line 2101) `static int bus_method_list_delegates(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2117) `HASHMAP_FOREACH(d, m->delegates)`
  - `match_prepare_for_sleep` (function, line 2297) `static int match_prepare_for_sleep(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_connect_bus` (function, line 2324) `int manager_connect_bus(Manager *m)`
  - `manager_send_changed_strv` (function, line 2366) `int manager_send_changed_strv(Manager *manager, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 1696) `static BUS_DEFINE_PROPERTY_GET_ENUM(bus_property_get_dns_stub_listener_mode, dns_stub_listener_mode, DnsStubListenerMode);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 1697) `static BUS_DEFINE_PROPERTY_GET(bus_property_get_dnssec_supported, "b", Manager, manager_dnssec_supported);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 1698) `static BUS_DEFINE_PROPERTY_GET2(bus_property_get_dnssec_mode, "s", Manager, manager_get_dnssec_mode, dnssec_mode_to_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-delegate-bus.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnssd-bus.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link-bus.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_connect_bus` (function, line 8) `int manager_connect_bus(Manager *m);`
  - `manager_send_changed_strv` (function, line 9) `int manager_send_changed_strv(Manager *manager, char **properties);`
  - `bus_dns_server_append` (function, line 11) `int bus_dns_server_append(sd_bus_message *reply, DnsServer *s, bool with_ifindex, bool extended);`
  - `bus_property_get_resolve_support` (function, line 12) `int bus_property_get_resolve_support(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `bus_client_log` (function, line 16) `void bus_client_log(sd_bus_message *m, const char *what);`
  - `manager_object` (variable, line 6) `extern const BusObjectImplementation manager_object;`
  - `manager_send_changed` (macro, line 10) `#define manager_send_changed(manager, ...)`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved.c`

## src/resolve/resolved-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ProcCmdlineInfo` (struct, line 201)
  - `config_parse_dns_servers` (function, line 21) `int config_parse_dns_servers(
                const char *unit,
                const char *filen...`
  - `config_parse_search_domains` (function, line 63) `int config_parse_search_domains(
                const char *unit,
                const char *fi...`
  - `config_parse_dns_stub_listener_extra` (function, line 102) `int config_parse_dns_stub_listener_extra(
                const char *unit,
                const...`
  - `read_credentials` (function, line 168) `static void read_credentials(Manager *m)`
  - `proc_cmdline_callback` (function, line 211) `static int proc_cmdline_callback(const char *key, const char *value, void *data)`
  - `read_proc_cmdline` (function, line 258) `static void read_proc_cmdline(Manager *m)`
  - `manager_parse_config_file` (function, line 268) `int manager_parse_config_file(Manager *m)`
  - `config_parse_record_types` (function, line 307) `int config_parse_record_types(
                const char *unit,
                const char *file...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/proc-cmdline.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/creds-util.h`, `src/shared/dns-type.h`, `src/shared/socket-netlink.h`

## src/resolve/resolved-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResolveConfigSource` (enum, line 6)
  - `manager_parse_config_file` (function, line 14) `int manager_parse_config_file(Manager *m);`
  - `resolved_gperf_lookup` (function, line 16) `const struct ConfigPerfItem* resolved_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-dns-browse-services.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BrowseServiceUpdateEvent` (enum, line 19)
  - `mdns_calculate_next_query_delay` (function, line 38) `static usec_t mdns_calculate_next_query_delay(usec_t current_delay)`
  - `DNS_RECORD_TTL_STATE_TO_PERCENT` (function, line 50) `static inline int DNS_RECORD_TTL_STATE_TO_PERCENT(DnsRecordTTLState ttl_state)`
  - `mdns_maintenance_next_time` (function, line 63) `static usec_t mdns_maintenance_next_time(usec_t until, uint32_t ttl, DnsRecordTTLState ttl_state)`
  - `mdns_maintenance_jitter` (function, line 77) `static usec_t mdns_maintenance_jitter(uint32_t ttl)`
  - `mdns_maintenance_query_complete` (function, line 81) `static void mdns_maintenance_query_complete(DnsQuery *q)`
  - `mdns_maintenance_query` (function, line 106) `static int mdns_maintenance_query(sd_event_source *s, uint64_t usec, void *userdata)`
  - `dns_add_new_service` (function, line 158) `int dns_add_new_service(DnsServiceBrowser *sb, DnsResourceRecord *rr, int owner_family, int ifind...`
  - `dns_remove_service` (function, line 226) `void dns_remove_service(DnsServiceBrowser *sb, DnssdDiscoveredService *service)`
  - `dns_service_free` (function, line 234) `DnssdDiscoveredService *dns_service_free(DnssdDiscoveredService *service)`
  - `mdns_service_update` (function, line 250) `int mdns_service_update(DnssdDiscoveredService *service, DnsResourceRecord *rr, usec_t t, usec_t ...`
  - `dns_service_match_and_update` (function, line 270) `bool dns_service_match_and_update(DnssdDiscoveredService *services, DnsResourceRecord *rr, int ow...`
  - `LIST_FOREACH` (function, line 277) `LIST_FOREACH(dns_services, service, services)
                if (dns_resource_record_equal(servi...`
  - `dns_browse_services_purge` (function, line 291) `void dns_browse_services_purge(Manager *m, int family)`
  - `HASHMAP_FOREACH` (function, line 300) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `mdns_manage_services_answer` (function, line 319) `int mdns_manage_services_answer(DnsServiceBrowser *sb, DnsAnswer *answer, int owner_family)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 327) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `LIST_FOREACH` (function, line 397) `LIST_FOREACH(dns_services, service, sb->dns_services)`
  - `mdns_browser_revisit_cache` (function, line 483) `int mdns_browser_revisit_cache(DnsServiceBrowser *sb, int owner_family)`
  - `LIST_FOREACH` (function, line 492) `LIST_FOREACH(scopes, scope, sb->manager->dns_scopes)`
  - `mdns_notify_browsers_goodbye` (function, line 550) `int mdns_notify_browsers_goodbye(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 557) `HASHMAP_FOREACH(sb, scope->manager->dns_service_browsers)`
  - `mdns_notify_browsers_unsolicited_updates` (function, line 569) `int mdns_notify_browsers_unsolicited_updates(Manager *m, DnsAnswer *answer, int owner_family)`
  - `HASHMAP_FOREACH` (function, line 578) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `mdns_browse_service_query_complete` (function, line 596) `static void mdns_browse_service_query_complete(DnsQuery *q)`
  - `mdns_next_query_schedule` (function, line 625) `static int mdns_next_query_schedule(sd_event_source *s, uint64_t usec, void *userdata)`
  - `dns_browse_services_restart` (function, line 679) `void dns_browse_services_restart(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 687) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `dns_subscribe_browse_service` (function, line 708) `int dns_subscribe_browse_service(
                Manager *m, sd_varlink *link, const char *domai...`
  - `dns_service_browser_free` (function, line 789) `DnsServiceBrowser *dns_service_browser_free(DnsServiceBrowser *sb)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-domain.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`

## src/resolve/resolved-dns-browse-services.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnssdDiscoveredService` (struct, line 27)
  - `DnsServiceBrowser` (struct, line 40)
  - `DnsRecordTTLState` (enum, line 17)
  - `DnsServiceBrowser` (type_alias, line 9) `typedef struct DnsServiceBrowser DnsServiceBrowser;`
  - `DnssdDiscoveredService` (type_alias, line 11) `typedef struct DnssdDiscoveredService DnssdDiscoveredService;`
  - `DnsQuery` (type_alias, line 12) `typedef struct DnsQuery DnsQuery;`
  - `DnsScope` (type_alias, line 13) `typedef struct DnsScope DnsScope;`
  - `Manager` (type_alias, line 14) `typedef struct Manager Manager;`
  - `dns_service_browser_free` (function, line 55) `DnsServiceBrowser *dns_service_browser_free(DnsServiceBrowser *sb);`
  - `dns_remove_service` (function, line 56) `void dns_remove_service(DnsServiceBrowser *sb, DnssdDiscoveredService *service);`
  - `dns_service_free` (function, line 57) `DnssdDiscoveredService *dns_service_free(DnssdDiscoveredService *service);`
  - `dns_browse_services_purge` (function, line 62) `void dns_browse_services_purge(Manager *m, int family);`
  - `dns_browse_services_restart` (function, line 63) `void dns_browse_services_restart(Manager *m);`
  - `dns_service_match_and_update` (function, line 68) `bool dns_service_match_and_update(DnssdDiscoveredService *services, DnsResourceRecord *rr, int owner_family, usec_t until);`
  - `mdns_manage_services_answer` (function, line 69) `int mdns_manage_services_answer(DnsServiceBrowser *sb, DnsAnswer *answer, int owner_family);`
  - `dns_add_new_service` (function, line 70) `int dns_add_new_service(DnsServiceBrowser *sb, DnsResourceRecord *rr, int owner_family, int ifindex, usec_t until);`
  - `mdns_service_update` (function, line 71) `int mdns_service_update(DnssdDiscoveredService *service, DnsResourceRecord *rr, usec_t t, usec_t until);`
  - `mdns_browser_revisit_cache` (function, line 72) `int mdns_browser_revisit_cache(DnsServiceBrowser *sb, int owner_family);`
  - `dns_subscribe_browse_service` (function, line 73) `int dns_subscribe_browse_service( Manager *m, sd_varlink *link, const char *domain, const char *type, int ifindex, uint64_t flags);`
  - `mdns_notify_browsers_unsolicited_updates` (function, line 80) `int mdns_notify_browsers_unsolicited_updates(Manager *m, DnsAnswer *answer, int owner_family);`
  - `mdns_notify_browsers_goodbye` (function, line 81) `int mdns_notify_browsers_goodbye(DnsScope *scope);`
- Depends on: `src/shared/dns-answer.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-varlink.c`

## src/resolve/resolved-dns-cache.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DnsCacheItem` (struct, line 47)
  - `DnsCacheItemType` (enum, line 40)
  - `DnsCacheItem` (type_alias, line 38) `typedef struct DnsCacheItem DnsCacheItem;`
  - `dns_cache_item_type_to_string` (function, line 76) `static const char *dns_cache_item_type_to_string(DnsCacheItem *item)`
  - `dns_cache_item_free` (function, line 97) `static DnsCacheItem* dns_cache_item_free(DnsCacheItem *i)`
  - `dns_cache_item_unlink_and_free` (function, line 109) `static void dns_cache_item_unlink_and_free(DnsCache *c, DnsCacheItem *i)`
  - `dns_cache_remove_by_rr` (function, line 130) `static bool dns_cache_remove_by_rr(DnsCache *c, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 135) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_remove_by_key` (function, line 148) `static bool dns_cache_remove_by_key(DnsCache *c, DnsResourceKey *key)`
  - `LIST_FOREACH` (function, line 158) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_flush` (function, line 166) `void dns_cache_flush(DnsCache *c)`
  - `dns_cache_make_space` (function, line 181) `static void dns_cache_make_space(DnsCache *c, unsigned add)`
  - `dns_cache_prune` (function, line 212) `void dns_cache_prune(DnsCache *c)`
  - `dns_cache_expiry_in_one_second` (function, line 253) `bool dns_cache_expiry_in_one_second(DnsCache *c, usec_t t)`
  - `dns_cache_item_prioq_compare_func` (function, line 269) `static int dns_cache_item_prioq_compare_func(const void *a, const void *b)`
  - `dns_cache_init` (function, line 275) `static int dns_cache_init(DnsCache *c)`
  - `dns_cache_link_item` (function, line 291) `static int dns_cache_link_item(DnsCache *c, DnsCacheItem *i)`
  - `dns_cache_get` (function, line 330) `static DnsCacheItem* dns_cache_get(DnsCache *c, DnsResourceRecord *rr)`
  - `calculate_until_valid` (function, line 341) `static usec_t calculate_until_valid(
                DnsResourceRecord *rr,
                uint3...`
  - `calculate_until` (function, line 380) `static usec_t calculate_until(
                usec_t until_valid,
                usec_t stale_r...`
  - `dns_cache_item_update_positive` (function, line 387) `static void dns_cache_item_update_positive(
                DnsCache *c,
                DnsCache...`
  - `dns_cache_put_positive` (function, line 438) `static int dns_cache_put_positive(
                DnsCache *c,
                DnsProtocol proto...`
  - `dns_special_use_domain_invalid_answer` (function, line 559) `static bool dns_special_use_domain_invalid_answer(DnsResourceKey *key, int rcode)`
  - `dns_cache_put_negative` (function, line 572) `static int dns_cache_put_negative(
                DnsCache *c,
                DnsResourceKey *k...`
  - `dns_cache_remove_previous` (function, line 678) `static void dns_cache_remove_previous(
                DnsCache *c,
                DnsResourceKe...`
  - `rr_eligible` (function, line 708) `static bool rr_eligible(DnsResourceRecord *rr)`
  - `dns_cache_put` (function, line 730) `int dns_cache_put(
                DnsCache *c,
                DnsCacheMode cache_mode,
        ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 794) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 910) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_cache_get_by_key_follow_cname_dname_nsec` (function, line 920) `static DnsCacheItem *dns_cache_get_by_key_follow_cname_dname_nsec(
                DnsCache *c,
 ...`
  - `answer_add_clamp_ttl` (function, line 979) `static int answer_add_clamp_ttl(
                DnsAnswer **answer,
                DnsResourceR...`
  - `dns_cache_lookup` (function, line 1032) `int dns_cache_lookup(
                DnsCache *c,
                DnsResourceKey *key,
         ...`
  - `LIST_FOREACH` (function, line 1084) `LIST_FOREACH(by_key, j, first)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 1151) `DNS_ANSWER_FOREACH_ITEM(item, j->answer)`
  - `dns_cache_check_conflicts` (function, line 1296) `int dns_cache_check_conflicts(DnsCache *cache, DnsResourceRecord *rr, int owner_family, const uni...`
  - `LIST_FOREACH` (function, line 1313) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_export_shared_to_packet` (function, line 1332) `int dns_cache_export_shared_to_packet(DnsCache *cache, DnsPacket *p, usec_t ts, unsigned max_rr)`
  - `HASHMAP_FOREACH` (function, line 1341) `HASHMAP_FOREACH(i, cache->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_cache_dump` (function, line 1404) `void dns_cache_dump(DnsCache *cache, FILE *f)`
  - `HASHMAP_FOREACH` (function, line 1413) `HASHMAP_FOREACH(i, cache->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_cache_dump_to_json` (function, line 1439) `int dns_cache_dump_to_json(DnsCache *cache, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 1447) `HASHMAP_FOREACH(i, cache->by_key)`
  - `LIST_FOREACH` (function, line 1457) `LIST_FOREACH(by_key, j, i)`
  - `dns_cache_is_empty` (function, line 1516) `bool dns_cache_is_empty(DnsCache *cache)`
  - `dns_cache_size` (function, line 1523) `unsigned dns_cache_size(DnsCache *cache)`
  - `CACHE_MAX` (macro, line 23) `#define CACHE_MAX`
  - `CACHE_TTL_MAX_USEC` (macro, line 26) `#define CACHE_TTL_MAX_USEC`
  - `CACHE_STALE_TTL_MAX_USEC` (macro, line 29) `#define CACHE_STALE_TTL_MAX_USEC`
  - `CACHE_TTL_STRANGE_RCODE_USEC` (macro, line 33) `#define CACHE_TTL_STRANGE_RCODE_USEC`
  - `CACHEABLE_QUERY_FLAGS` (macro, line 35) `#define CACHEABLE_QUERY_FLAGS`
  - `DNS_CACHE_ITEM_IS_PRIMARY` (macro, line 74) `#define DNS_CACHE_ITEM_IS_PRIMARY(item)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/format-ifname.h`, `src/basic/log.h`, `src/basic/prioq.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/bitmap.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/resolve-util.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-dns-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsCache` (struct, line 6)
  - `dns_cache_flush` (function, line 13) `void dns_cache_flush(DnsCache *c);`
  - `dns_cache_prune` (function, line 14) `void dns_cache_prune(DnsCache *c);`
  - `dns_cache_put` (function, line 16) `int dns_cache_put( DnsCache *c, DnsCacheMode cache_mode, DnsProtocol protocol, DnsResourceKey *key, int rcode, DnsAnswer *answer, DnsPacket *full_packet, uint64_t query_flags, DnssecResult dnssec_resu`
  - `dns_cache_lookup` (function, line 31) `int dns_cache_lookup( DnsCache *c, DnsResourceKey *key, uint64_t query_flags, int *ret_rcode, DnsAnswer **ret_answer, DnsPacket **ret_full_packet, uint64_t *ret_query_flags, DnssecResult *ret_dnssec_r`
  - `dns_cache_check_conflicts` (function, line 41) `int dns_cache_check_conflicts(DnsCache *cache, DnsResourceRecord *rr, int owner_family, const union in_addr_union *owner_address);`
  - `dns_cache_dump` (function, line 43) `void dns_cache_dump(DnsCache *cache, FILE *f);`
  - `dns_cache_dump_to_json` (function, line 44) `int dns_cache_dump_to_json(DnsCache *cache, sd_json_variant **ret);`
  - `dns_cache_is_empty` (function, line 46) `bool dns_cache_is_empty(DnsCache *cache);`
  - `dns_cache_size` (function, line 48) `unsigned dns_cache_size(DnsCache *cache);`
  - `dns_cache_export_shared_to_packet` (function, line 50) `int dns_cache_export_shared_to_packet(DnsCache *cache, DnsPacket *p, usec_t ts, unsigned max_rr);`
  - `dns_cache_expiry_in_one_second` (function, line 52) `bool dns_cache_expiry_in_one_second(DnsCache *c, usec_t t);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/test-dns-cache.c`

## src/resolve/resolved-dns-delegate-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dns` (function, line 17) `static int property_get_dns(
                sd_bus *bus,
                const char *path,
     ...`
  - `LIST_FOREACH` (function, line 35) `LIST_FOREACH(servers, s, d->dns_servers)`
  - `property_get_current_dns_server` (function, line 44) `static int property_get_current_dns_server(
                sd_bus *bus,
                const ch...`
  - `property_get_domains` (function, line 60) `static int property_get_domains(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 78) `LIST_FOREACH(domains, d, delegate->search_domains)`
  - `dns_delegate_object_find` (function, line 87) `static int dns_delegate_object_find(sd_bus *bus, const char *path, const char *interface, void *u...`
  - `dns_delegate_bus_path` (function, line 107) `char* dns_delegate_bus_path(const DnsDelegate *d)`
  - `dns_delegate_node_enumerator` (function, line 118) `static int dns_delegate_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***no...`
  - `HASHMAP_FOREACH` (function, line 128) `HASHMAP_FOREACH(d, m->delegates)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-delegate-bus.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-manager.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dns-delegate-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_delegate_bus_path` (function, line 8) `char* dns_delegate_bus_path(const DnsDelegate *d);`
  - `dns_delegate_object` (variable, line 6) `extern const BusObjectImplementation dns_delegate_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`

## src/resolve/resolved-dns-delegate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_delegate_new` (function, line 33) `int dns_delegate_new(Manager *m, const char *id, DnsDelegate **ret)`
  - `dns_delegate_free` (function, line 81) `DnsDelegate *dns_delegate_free(DnsDelegate *d)`
  - `dns_delegate_set_dns_server` (function, line 102) `DnsServer* dns_delegate_set_dns_server(DnsDelegate *d, DnsServer *s)`
  - `dns_delegate_get_dns_server` (function, line 121) `DnsServer *dns_delegate_get_dns_server(DnsDelegate *d)`
  - `dns_delegate_next_dns_server` (function, line 130) `void dns_delegate_next_dns_server(DnsDelegate *d, DnsServer *if_current)`
  - `dns_delegate_load` (function, line 159) `static int dns_delegate_load(Manager *m, const char *path)`
  - `manager_load_delegates` (function, line 205) `int manager_load_delegates(Manager *m)`
  - `config_parse_delegate_dns_servers` (function, line 221) `int config_parse_delegate_dns_servers(
                const char *unit,
                const ch...`
  - `config_parse_delegate_domains` (function, line 306) `int config_parse_delegate_domains(
                const char *unit,
                const char *...`
  - `manager_mark_dns_servers` (function, line 282) `* manager_mark_dns_servers() and manager_flush_marked_dns_servers(). */ dns_server_move_back_and_unmark(s);`
  - `DNS_DELEGATES_MAX` (macro, line 22) `#define DNS_DELEGATES_MAX`
  - `DNS_DELEGATE_SEARCH_DIRS` (macro, line 23) `#define DNS_DELEGATE_SEARCH_DIRS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/socket-netlink.h`

## src/resolve/resolved-dns-delegate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsDelegate` (struct, line 13)
  - `dns_delegate_new` (function, line 33) `int dns_delegate_new(Manager *m, const char *id, DnsDelegate **ret);`
  - `dns_delegate_free` (function, line 34) `DnsDelegate *dns_delegate_free(DnsDelegate *d);`
  - `dns_delegate_set_dns_server` (function, line 38) `DnsServer* dns_delegate_set_dns_server(DnsDelegate *d, DnsServer *s);`
  - `dns_delegate_get_dns_server` (function, line 39) `DnsServer *dns_delegate_get_dns_server(DnsDelegate *d);`
  - `dns_delegate_next_dns_server` (function, line 40) `void dns_delegate_next_dns_server(DnsDelegate *d, DnsServer *if_current);`
  - `manager_load_delegates` (function, line 42) `int manager_load_delegates(Manager *m);`
  - `resolved_dns_delegate_gperf_lookup` (function, line 44) `const struct ConfigPerfItem* resolved_dns_delegate_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `DELEGATE_SEARCH_DOMAINS_MAX` (macro, line 7) `#define DELEGATE_SEARCH_DOMAINS_MAX`
  - `DELEGATE_DNS_SERVERS_MAX` (macro, line 8) `#define DELEGATE_DNS_SERVERS_MAX`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-dns-dnssec.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rr_compare` (function, line 50) `static int rr_compare(DnsResourceRecord * const *a, DnsResourceRecord * const *b)`
  - `dnssec_rsa_verify_raw` (function, line 71) `static int dnssec_rsa_verify_raw(
                const EVP_MD *hash_algorithm,
                c...`
  - `dnssec_rsa_verify` (function, line 134) `static int dnssec_rsa_verify(
                const EVP_MD *hash_algorithm,
                const...`
  - `dnssec_ecdsa_verify_raw` (function, line 190) `static int dnssec_ecdsa_verify_raw(
                const EVP_MD *hash_algorithm,
               ...`
  - `dnssec_ecdsa_verify` (function, line 264) `static int dnssec_ecdsa_verify(
                const EVP_MD *hash_algorithm,
                int...`
  - `dnssec_eddsa_verify_raw` (function, line 308) `static int dnssec_eddsa_verify_raw(
                int curve,
                const uint8_t *sig...`
  - `dnssec_eddsa_verify` (function, line 354) `static int dnssec_eddsa_verify(
                int algorithm,
                const void *data, ...`
  - `md_add_uint8` (function, line 381) `static int md_add_uint8(EVP_MD_CTX *ctx, uint8_t v)`
  - `md_add_uint16` (function, line 385) `static int md_add_uint16(EVP_MD_CTX *ctx, uint16_t v)`
  - `fwrite_uint8` (function, line 390) `static void fwrite_uint8(FILE *fp, uint8_t v)`
  - `fwrite_uint16` (function, line 394) `static void fwrite_uint16(FILE *fp, uint16_t v)`
  - `fwrite_uint32` (function, line 399) `static void fwrite_uint32(FILE *fp, uint32_t v)`
  - `dnssec_rrsig_prepare` (function, line 404) `static int dnssec_rrsig_prepare(DnsResourceRecord *rrsig)`
  - `dnssec_rrsig_expired` (function, line 456) `static int dnssec_rrsig_expired(DnsResourceRecord *rrsig, usec_t realtime)`
  - `algorithm_to_implementation_id` (function, line 492) `static const EVP_MD* algorithm_to_implementation_id(uint8_t algorithm)`
  - `dnssec_fix_rrset_ttl` (function, line 521) `static void dnssec_fix_rrset_ttl(
                DnsResourceRecord *list[],
                unsi...`
  - `dnssec_rrset_serialize_sig` (function, line 547) `static int dnssec_rrset_serialize_sig(
                DnsResourceRecord *rrsig,
                ...`
  - `dnssec_rrset_verify_sig` (function, line 614) `static int dnssec_rrset_verify_sig(
                DnsResourceRecord *rrsig,
                Dns...`
  - `dnssec_verify_rrset` (function, line 689) `int dnssec_verify_rrset(
                DnsAnswer *a,
                const DnsResourceKey *key,...`
  - `DNS_ANSWER_FOREACH` (function, line 781) `DNS_ANSWER_FOREACH(rr, a)`
  - `dnssec_rrsig_match_dnskey` (function, line 832) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok)`
  - `dnssec_key_match_rrsig` (function, line 862) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig)`
  - `dnssec_verify_rrset_search` (function, line 878) `int dnssec_verify_rrset_search(
                DnsAnswer *a,
                const DnsResourceKe...`
  - `DNS_ANSWER_FOREACH` (function, line 900) `DNS_ANSWER_FOREACH(rrsig, a)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 914) `DNS_ANSWER_FOREACH_FLAGS(dnskey, flags, validated_dnskeys)`
  - `dnssec_has_rrsig` (function, line 1017) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key)`
  - `DNS_ANSWER_FOREACH` (function, line 1023) `DNS_ANSWER_FOREACH(rr, a)`
  - `digest_to_hash_md` (function, line 1034) `static const EVP_MD* digest_to_hash_md(uint8_t algorithm)`
  - `dnssec_verify_dnskey_by_ds` (function, line 1054) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke)`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 1130) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1141) `DNS_ANSWER_FOREACH_FLAGS(ds, flags, validated_ds)`
  - `nsec3_hash_to_hash_md` (function, line 1176) `static const EVP_MD* nsec3_hash_to_hash_md(uint8_t algorithm)`
  - `dnssec_nsec3_hash` (function, line 1190) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret)`
  - `nsec3_is_good` (function, line 1252) `static int nsec3_is_good(DnsResourceRecord *rr, DnsResourceRecord *nsec3)`
  - `nsec3_hashed_domain_format` (function, line 1314) `static int nsec3_hashed_domain_format(const uint8_t *hashed, size_t hashed_size, const char *zone...`
  - `nsec3_hashed_domain_make` (function, line 1335) `static int nsec3_hashed_domain_make(DnsResourceRecord *nsec3, const char *domain, const char *zon...`
  - `dnssec_test_nsec3` (function, line 1361) `static int dnssec_test_nsec3(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bo...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1379) `DNS_ANSWER_FOREACH_FLAGS(zone_rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1418) `DNS_ANSWER_FOREACH_FLAGS(enclosure_rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1515) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_nsec_wildcard_equal` (function, line 1615) `static int dnssec_nsec_wildcard_equal(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_in_path` (function, line 1638) `static int dnssec_nsec_in_path(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_from_parent_zone` (function, line 1674) `static int dnssec_nsec_from_parent_zone(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_covers` (function, line 1700) `static int dnssec_nsec_covers(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_generate_wildcard` (function, line 1721) `static int dnssec_nsec_generate_wildcard(DnsResourceRecord *rr, const char *name, char **wc)`
  - `dnssec_nsec_test` (function, line 1765) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *auth...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1779) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1876) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_nsec_test_enclosed` (function, line 1917) `static int dnssec_nsec_test_enclosed(DnsAnswer *answer, uint16_t type, const char *name, const ch...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1928) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_test_positive_wildcard_nsec3` (function, line 2010) `static int dnssec_test_positive_wildcard_nsec3(
                DnsAnswer *answer,
              ...`
  - `dnssec_test_positive_wildcard_nsec` (function, line 2047) `static int dnssec_test_positive_wildcard_nsec(
                DnsAnswer *answer,
               ...`
  - `dnssec_test_positive_wildcard` (function, line 2123) `int dnssec_test_positive_wildcard(
                DnsAnswer *answer,
                const char ...`
  - `dnssec_verify_rrset` (function, line 2148) `int dnssec_verify_rrset(
                DnsAnswer *a,
                const DnsResourceKey *key,...`
  - `dnssec_rrsig_match_dnskey` (function, line 2159) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok)`
  - `dnssec_key_match_rrsig` (function, line 2164) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig)`
  - `dnssec_verify_rrset_search` (function, line 2169) `int dnssec_verify_rrset_search(
                DnsAnswer *a,
                const DnsResourceKe...`
  - `dnssec_has_rrsig` (function, line 2180) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key)`
  - `dnssec_verify_dnskey_by_ds` (function, line 2185) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke)`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 2190) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds)`
  - `dnssec_nsec3_hash` (function, line 2195) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret)`
  - `dnssec_nsec_test` (function, line 2200) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *auth...`
  - `dnssec_test_positive_wildcard` (function, line 2205) `int dnssec_test_positive_wildcard(
                DnsAnswer *answer,
                const char ...`
  - `VERIFY_RRS_MAX` (macro, line 27) `#define VERIFY_RRS_MAX`
  - `MAX_KEY_SIZE` (macro, line 28) `#define MAX_KEY_SIZE`
  - `SKEW_MAX` (macro, line 31) `#define SKEW_MAX`
  - `NSEC3_ITERATIONS_MAX` (macro, line 35) `#define NSEC3_ITERATIONS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/memstream-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/bitmap.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/openssl-util.h`

## src/resolve/resolved-dns-dnssec.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnssecResult` (enum, line 6)
  - `DnssecVerdict` (enum, line 30)
  - `DnssecNsecResult` (enum, line 64)
  - `dnssec_rrsig_match_dnskey` (function, line 51) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok);`
  - `dnssec_key_match_rrsig` (function, line 52) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig);`
  - `dnssec_verify_rrset` (function, line 54) `int dnssec_verify_rrset(DnsAnswer *answer, const DnsResourceKey *key, DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, usec_t realtime, DnssecResult *result);`
  - `dnssec_verify_rrset_search` (function, line 55) `int dnssec_verify_rrset_search(DnsAnswer *answer, const DnsResourceKey *key, DnsAnswer *validated_dnskeys, usec_t realtime, DnssecResult *result, DnsResourceRecord **rrsig);`
  - `dnssec_verify_dnskey_by_ds` (function, line 57) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke);`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 58) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds);`
  - `dnssec_has_rrsig` (function, line 60) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key);`
  - `dnssec_nsec3_hash` (function, line 62) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret);`
  - `dnssec_nsec_test` (function, line 74) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *authenticated, uint32_t *ttl);`
  - `dnssec_test_positive_wildcard` (function, line 76) `int dnssec_test_positive_wildcard(DnsAnswer *a, const char *name, const char *source, const char *zone, bool *authenticated);`
  - `DNSSEC_CANONICAL_HOSTNAME_MAX` (macro, line 40) `#define DNSSEC_CANONICAL_HOSTNAME_MAX`
  - `DNSSEC_HASH_SIZE_MAX` (macro, line 43) `#define DNSSEC_HASH_SIZE_MAX`
  - `DNSSEC_INVALID_MAX` (macro, line 46) `#define DNSSEC_INVALID_MAX`
  - `DNSSEC_VALIDATION_MAX` (macro, line 49) `#define DNSSEC_VALIDATION_MAX`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-cache.c`, `src/resolve/test-dnssec.c`, `src/resolve/test-resolve-tables.c`

## src/resolve/resolved-dns-query.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RefuseRecordTypeResult` (enum, line 539)
  - `dns_query_candidate_new` (function, line 36) `static int dns_query_candidate_new(DnsQueryCandidate **ret, DnsQuery *q, DnsScope *s)`
  - `dns_query_candidate_stop` (function, line 60) `static void dns_query_candidate_stop(DnsQueryCandidate *c)`
  - `dns_query_candidate_abandon` (function, line 76) `static void dns_query_candidate_abandon(DnsQueryCandidate *c)`
  - `dns_query_candidate_unlink` (function, line 93) `static DnsQueryCandidate* dns_query_candidate_unlink(DnsQueryCandidate *c)`
  - `dns_query_candidate_free` (function, line 111) `static DnsQueryCandidate* dns_query_candidate_free(DnsQueryCandidate *c)`
  - `dns_query_candidate_next_search_domain` (function, line 128) `static int dns_query_candidate_next_search_domain(DnsQueryCandidate *c)`
  - `dns_query_candidate_add_transaction` (function, line 155) `static int dns_query_candidate_add_transaction(
                DnsQueryCandidate *c,
           ...`
  - `dns_query_candidate_go` (function, line 204) `static int dns_query_candidate_go(DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 218) `SET_FOREACH(t, c->transactions)`
  - `dns_query_candidate_state` (function, line 243) `static DnsTransactionState dns_query_candidate_state(DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 252) `SET_FOREACH(t, c->transactions)

                switch (t->state)`
  - `dns_query_candidate_setup_transactions` (function, line 284) `static int dns_query_candidate_setup_transactions(DnsQueryCandidate *c)`
  - `DNS_QUESTION_FOREACH` (function, line 314) `DNS_QUESTION_FOREACH(key, question)`
  - `on_candidate_timeout` (function, line 346) `static int on_candidate_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_query_candidate_has_partially_succeeded` (function, line 358) `static bool dns_query_candidate_has_partially_succeeded(DnsQueryCandidate *c)`
  - `dns_query_candidate_notify` (function, line 368) `void dns_query_candidate_notify(DnsQueryCandidate *c)`
  - `dns_query_stop` (function, line 429) `static void dns_query_stop(DnsQuery *q)`
  - `dns_query_abandon` (function, line 438) `static void dns_query_abandon(DnsQuery *q)`
  - `dns_query_unlink_candidates` (function, line 448) `static void dns_query_unlink_candidates(DnsQuery *q)`
  - `dns_query_reset_answer` (function, line 457) `static void dns_query_reset_answer(DnsQuery *q)`
  - `dns_query_free` (function, line 473) `DnsQuery *dns_query_free(DnsQuery *q)`
  - `test_refuse_record_types` (function, line 545) `static RefuseRecordTypeResult test_refuse_record_types(Set *refuse_record_types, DnsQuestion *que...`
  - `manager_validate_and_mangle_question` (function, line 565) `static int manager_validate_and_mangle_question(Manager *manager, DnsQuestion **question, DnsQues...`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 598) `DNS_QUESTION_FOREACH_ITEM(item, *question)`
  - `dns_query_new` (function, line 611) `int dns_query_new(
                Manager *m,
                DnsQuery **ret,
                Dn...`
  - `DNS_QUESTION_FOREACH` (function, line 723) `DNS_QUESTION_FOREACH(key, question_idna)`
  - `dns_query_make_auxiliary` (function, line 746) `int dns_query_make_auxiliary(DnsQuery *q, DnsQuery *auxiliary_for)`
  - `dns_query_complete` (function, line 769) `void dns_query_complete(DnsQuery *q, DnsTransactionState state)`
  - `on_query_timeout` (function, line 786) `static int on_query_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_query_add_candidate` (function, line 795) `static int dns_query_add_candidate(DnsQuery *q, DnsScope *s)`
  - `dns_query_synthesize_reply` (function, line 824) `static int dns_query_synthesize_reply(DnsQuery *q, DnsTransactionState *state)`
  - `dns_query_try_etc_hosts` (function, line 884) `static int dns_query_try_etc_hosts(DnsQuery *q)`
  - `dns_query_try_static_records` (function, line 914) `static int dns_query_try_static_records(DnsQuery *q)`
  - `dns_query_go_scopes` (function, line 941) `static int dns_query_go_scopes(DnsQuery *q)`
  - `LIST_FOREACH` (function, line 952) `LIST_FOREACH(scopes, s, q->manager->dns_scopes)`
  - `LIST_FOREACH` (function, line 979) `LIST_FOREACH(scopes, s, first->scopes_next)`
  - `LIST_FOREACH` (function, line 1008) `LIST_FOREACH(candidates_by_query, c, q->candidates)`
  - `on_hook_complete` (function, line 1026) `static void on_hook_complete(HookQuery *hq, int rcode, DnsAnswer *answer, void *userdata)`
  - `dns_query_go` (function, line 1059) `int dns_query_go(DnsQuery *q)`
  - `dns_query_accept` (function, line 1100) `static void dns_query_accept(DnsQuery *q, DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 1129) `SET_FOREACH(t, c->transactions)`
  - `dns_query_ready` (function, line 1226) `void dns_query_ready(DnsQuery *q)`
  - `LIST_FOREACH` (function, line 1244) `LIST_FOREACH(candidates_by_query, c, q->candidates)`
  - `dns_query_collect_question` (function, line 1282) `static int dns_query_collect_question(DnsQuery *q, DnsQuestion *question)`
  - `dns_query_cname_redirect` (function, line 1302) `static int dns_query_cname_redirect(DnsQuery *q, const DnsResourceRecord *cname)`
  - `dns_query_process_cname_one` (function, line 1375) `int dns_query_process_cname_one(DnsQuery *q)`
  - `DNS_QUESTION_FOREACH` (function, line 1418) `DNS_QUESTION_FOREACH(k, question)`
  - `DNS_ANSWER_FOREACH` (function, line 1421) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 1443) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `dns_query_process_cname_many` (function, line 1472) `int dns_query_process_cname_many(DnsQuery *q)`
  - `dns_query_question_for_protocol` (function, line 1528) `DnsQuestion* dns_query_question_for_protocol(DnsQuery *q, DnsProtocol protocol)`
  - `dns_query_string` (function, line 1548) `const char* dns_query_string(DnsQuery *q)`
  - `dns_query_fully_authenticated` (function, line 1573) `bool dns_query_fully_authenticated(DnsQuery *q)`
  - `dns_query_fully_confidential` (function, line 1579) `bool dns_query_fully_confidential(DnsQuery *q)`
  - `dns_query_fully_authoritative` (function, line 1585) `bool dns_query_fully_authoritative(DnsQuery *q)`
  - `validate_and_mangle_query_flags` (function, line 1600) `int validate_and_mangle_query_flags(
                Manager *manager,
                uint64_t *...`
  - `dns_query_reply_flags_make` (function, line 1657) `uint64_t dns_query_reply_flags_make(DnsQuery *q)`
  - `incomplete` (function, line 1508) `* with a CNAME chain that ultimately is incomplete (i.e. a non-empty but truncated * CNAME chain) then we better follow up ourselves and ask for the rest of the * chain. This is particular relevant si`
  - `QUERIES_MAX` (macro, line 29) `#define QUERIES_MAX`
  - `AUXILIARY_QUERIES_MAX` (macro, line 30) `#define AUXILIARY_QUERIES_MAX`
  - `CNAME_REDIRECTS_MAX` (macro, line 31) `#define CNAME_REDIRECTS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-hook.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-static-records.h`, `src/resolve/resolved-timeouts.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-varlink.h`

## src/resolve/resolved-dns-query.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsQueryCandidate` (struct, line 11)
  - `DnsQuery` (struct, line 28)
  - `n_ref` (type_alias, line 10) `typedef struct DnsQueryCandidate { unsigned n_ref;`
  - `dns_query_candidate_notify` (function, line 136) `void dns_query_candidate_notify(DnsQueryCandidate *c);`
  - `dns_query_new` (function, line 138) `int dns_query_new(Manager *m, DnsQuery **ret, DnsQuestion *question_utf8, DnsQuestion *question_idna, DnsPacket *question_bypass, int ifindex, uint64_t flags);`
  - `dns_query_free` (function, line 139) `DnsQuery *dns_query_free(DnsQuery *q);`
  - `dns_query_make_auxiliary` (function, line 141) `int dns_query_make_auxiliary(DnsQuery *q, DnsQuery *auxiliary_for);`
  - `dns_query_go` (function, line 143) `int dns_query_go(DnsQuery *q);`
  - `dns_query_ready` (function, line 144) `void dns_query_ready(DnsQuery *q);`
  - `dns_query_process_cname_one` (function, line 146) `int dns_query_process_cname_one(DnsQuery *q);`
  - `dns_query_process_cname_many` (function, line 147) `int dns_query_process_cname_many(DnsQuery *q);`
  - `dns_query_complete` (function, line 149) `void dns_query_complete(DnsQuery *q, DnsTransactionState state);`
  - `dns_query_question_for_protocol` (function, line 151) `DnsQuestion* dns_query_question_for_protocol(DnsQuery *q, DnsProtocol protocol);`
  - `dns_query_string` (function, line 153) `const char* dns_query_string(DnsQuery *q);`
  - `dns_query_fully_authenticated` (function, line 157) `bool dns_query_fully_authenticated(DnsQuery *q);`
  - `dns_query_fully_confidential` (function, line 158) `bool dns_query_fully_confidential(DnsQuery *q);`
  - `dns_query_fully_authoritative` (function, line 159) `bool dns_query_fully_authoritative(DnsQuery *q);`
  - `validate_and_mangle_query_flags` (function, line 161) `int validate_and_mangle_query_flags(Manager *manager, uint64_t *flags, const char *name, uint64_t ok);`
  - `dns_query_reply_flags_make` (function, line 163) `uint64_t dns_query_reply_flags_make(DnsQuery *q);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`

## src/resolve/resolved-dns-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_scope_new` (function, line 47) `int dns_scope_new(
                Manager *m,
                DnsScope **ret,
                Dn...`
  - `dns_scope_abort_transactions` (function, line 119) `static void dns_scope_abort_transactions(DnsScope *s)`
  - `dns_scope_free` (function, line 137) `DnsScope* dns_scope_free(DnsScope *s)`
  - `dns_scope_get_dns_server` (function, line 174) `DnsServer *dns_scope_get_dns_server(DnsScope *s)`
  - `dns_scope_get_n_dns_servers` (function, line 189) `unsigned dns_scope_get_n_dns_servers(DnsScope *s)`
  - `dns_scope_next_dns_server` (function, line 204) `void dns_scope_next_dns_server(DnsScope *s, DnsServer *if_current)`
  - `dns_scope_packet_received` (function, line 221) `void dns_scope_packet_received(DnsScope *s, usec_t rtt)`
  - `dns_scope_packet_lost` (function, line 231) `void dns_scope_packet_lost(DnsScope *s, usec_t usec)`
  - `dns_scope_emit_one` (function, line 238) `static int dns_scope_emit_one(DnsScope *s, int fd, int family, DnsPacket *p)`
  - `dns_scope_emit_udp` (function, line 371) `int dns_scope_emit_udp(DnsScope *s, int fd, int af, DnsPacket *p)`
  - `dns_scope_socket` (function, line 396) `static int dns_scope_socket(
                DnsScope *s,
                int type,
             ...`
  - `dns_scope_socket_udp` (function, line 559) `int dns_scope_socket_udp(DnsScope *s, DnsServer *server)`
  - `dns_scope_socket_tcp` (function, line 563) `int dns_scope_socket_tcp(DnsScope *s, int family, const union in_addr_union *address, DnsServer *...`
  - `match_link_local_reverse_lookups` (function, line 571) `static DnsScopeMatch match_link_local_reverse_lookups(const char *domain)`
  - `match_subnet_reverse_lookups` (function, line 586) `static DnsScopeMatch match_subnet_reverse_lookups(
                DnsScope *s,
                c...`
  - `LIST_FOREACH` (function, line 621) `LIST_FOREACH(addresses, a, s->link->addresses)`
  - `dns_refuse_special_use_domain` (function, line 653) `static bool dns_refuse_special_use_domain(const char *domain, DnsQuestion *question)`
  - `dns_scope_good_domain` (function, line 674) `DnsScopeMatch dns_scope_good_domain(
                DnsScope *s,
                DnsQuery *q,
  ...`
  - `DNS_QUESTION_FOREACH` (function, line 763) `DNS_QUESTION_FOREACH(t, question)
                                if (!IN_SET(t->type, DNS_TYPE_A...`
  - `LIST_FOREACH` (function, line 780) `LIST_FOREACH(domains, d, dns_scope_get_search_domains(s))`
  - `dns_scope_good_key` (function, line 901) `bool dns_scope_good_key(DnsScope *s, const DnsResourceKey *key)`
  - `dns_scope_multicast_membership` (function, line 945) `static int dns_scope_multicast_membership(DnsScope *s, bool b, struct in_addr in, struct in6_addr...`
  - `dns_scope_llmnr_membership` (function, line 999) `int dns_scope_llmnr_membership(DnsScope *s, bool b)`
  - `dns_scope_mdns_membership` (function, line 1008) `int dns_scope_mdns_membership(DnsScope *s, bool b)`
  - `dns_scope_make_reply_packet` (function, line 1017) `int dns_scope_make_reply_packet(
                DnsScope *s,
                uint16_t id,
      ...`
  - `dns_scope_verify_conflicts` (function, line 1079) `static void dns_scope_verify_conflicts(DnsScope *s, DnsPacket *p)`
  - `dns_scope_process_query` (function, line 1093) `void dns_scope_process_query(DnsScope *s, DnsStream *stream, DnsPacket *p)`
  - `dns_scope_find_transaction` (function, line 1196) `DnsTransaction *dns_scope_find_transaction(
                DnsScope *scope,
                DnsR...`
  - `LIST_FOREACH` (function, line 1208) `LIST_FOREACH(transactions_by_key, t, first)`
  - `dns_scope_make_conflict_packet` (function, line 1242) `static int dns_scope_make_conflict_packet(
                DnsScope *s,
                DnsResour...`
  - `on_conflict_dispatch` (function, line 1289) `static int on_conflict_dispatch(sd_event_source *es, usec_t usec, void *userdata)`
  - `dns_scope_notify_conflict` (function, line 1320) `int dns_scope_notify_conflict(DnsScope *scope, DnsResourceRecord *rr)`
  - `dns_scope_check_conflicts` (function, line 1356) `void dns_scope_check_conflicts(DnsScope *scope, DnsPacket *p)`
  - `DNS_ANSWER_FOREACH` (function, line 1388) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `dns_scope_dump` (function, line 1409) `void dns_scope_dump(DnsScope *s, FILE *f)`
  - `dns_scope_get_search_domains` (function, line 1457) `DnsSearchDomain *dns_scope_get_search_domains(DnsScope *s)`
  - `dns_scope_name_wants_search_domain` (function, line 1471) `bool dns_scope_name_wants_search_domain(DnsScope *s, const char *name)`
  - `dns_scope_network_good` (function, line 1490) `bool dns_scope_network_good(DnsScope *s)`
  - `dns_scope_ifindex` (function, line 1505) `int dns_scope_ifindex(DnsScope *s)`
  - `dns_scope_ifname` (function, line 1514) `const char* dns_scope_ifname(DnsScope *s)`
  - `on_announcement_timeout` (function, line 1523) `static int on_announcement_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_scope_announce` (function, line 1534) `int dns_scope_announce(DnsScope *scope, bool goodbye)`
  - `HASHMAP_FOREACH` (function, line 1567) `HASHMAP_FOREACH(z, scope->zone.by_key)`
  - `HASHMAP_FOREACH` (function, line 1600) `HASHMAP_FOREACH(z, scope->zone.by_key)
                LIST_FOREACH (by_key, i, z)`
  - `SET_FOREACH` (function, line 1618) `SET_FOREACH(service_type, types)`
  - `dns_scope_add_dnssd_registered_services` (function, line 1673) `int dns_scope_add_dnssd_registered_services(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 1684) `HASHMAP_FOREACH(service, scope->manager->dnssd_registered_services)`
  - `LIST_FOREACH` (function, line 1701) `LIST_FOREACH(items, txt_data, service->txt_data_items)`
  - `dns_scope_remove_dnssd_registered_services` (function, line 1711) `int dns_scope_remove_dnssd_registered_services(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 1727) `HASHMAP_FOREACH(service, scope->manager->dnssd_registered_services)`
  - `dns_scope_has_route_only_domains` (function, line 1738) `static bool dns_scope_has_route_only_domains(DnsScope *scope)`
  - `LIST_FOREACH` (function, line 1757) `LIST_FOREACH(domains, domain, first)`
  - `dns_scope_is_default_route` (function, line 1772) `bool dns_scope_is_default_route(DnsScope *scope)`
  - `dns_scope_to_json` (function, line 1802) `int dns_scope_to_json(DnsScope *scope, bool with_cache, sd_json_variant **ret)`
  - `dns_type_suitable_for_protocol` (function, line 1830) `int dns_type_suitable_for_protocol(uint16_t type, DnsProtocol protocol)`
  - `dns_question_types_suitable_for_protocol` (function, line 1876) `int dns_question_types_suitable_for_protocol(DnsQuestion *q, DnsProtocol protocol)`
  - `DNS_QUESTION_FOREACH` (function, line 1883) `DNS_QUESTION_FOREACH(key, q)`
  - `connect` (function, line 565) `* for calling connect() or sendmsg(). This is required by TCP * Fast Open, to be able to send the initial SYN packet along * with the first data packet. */ return dns_scope_socket(s, SOCK_STREAM, fami`
  - `MULTICAST_RATELIMIT_INTERVAL_USEC` (macro, line 40) `#define MULTICAST_RATELIMIT_INTERVAL_USEC`
  - `MULTICAST_RATELIMIT_BURST` (macro, line 41) `#define MULTICAST_RATELIMIT_BURST`
  - `MULTICAST_RESEND_TIMEOUT_MIN_USEC` (macro, line 44) `#define MULTICAST_RESEND_TIMEOUT_MIN_USEC`
  - `MULTICAST_RESEND_TIMEOUT_MAX_USEC` (macro, line 45) `#define MULTICAST_RESEND_TIMEOUT_MAX_USEC`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-timeouts.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-dns-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsScope` (struct, line 31)
  - `DnsScopeMatch` (enum, line 13)
  - `DnsScopeOrigin` (enum, line 23)
  - `dns_scope_new` (function, line 77) `int dns_scope_new(Manager *m, DnsScope **ret, DnsScopeOrigin origin, Link *link, DnsDelegate *delegate, DnsProtocol protocol, int family);`
  - `dns_scope_free` (function, line 78) `DnsScope* dns_scope_free(DnsScope *s);`
  - `dns_scope_packet_received` (function, line 80) `void dns_scope_packet_received(DnsScope *s, usec_t rtt);`
  - `dns_scope_packet_lost` (function, line 81) `void dns_scope_packet_lost(DnsScope *s, usec_t usec);`
  - `dns_scope_emit_udp` (function, line 83) `int dns_scope_emit_udp(DnsScope *s, int fd, int af, DnsPacket *p);`
  - `dns_scope_socket_tcp` (function, line 84) `int dns_scope_socket_tcp(DnsScope *s, int family, const union in_addr_union *address, DnsServer *server, uint16_t port, union sockaddr_union *ret_socket_address);`
  - `dns_scope_socket_udp` (function, line 85) `int dns_scope_socket_udp(DnsScope *s, DnsServer *server);`
  - `dns_scope_good_key` (function, line 88) `bool dns_scope_good_key(DnsScope *s, const DnsResourceKey *key);`
  - `dns_scope_get_dns_server` (function, line 90) `DnsServer *dns_scope_get_dns_server(DnsScope *s);`
  - `dns_scope_get_n_dns_servers` (function, line 91) `unsigned dns_scope_get_n_dns_servers(DnsScope *s);`
  - `dns_scope_next_dns_server` (function, line 92) `void dns_scope_next_dns_server(DnsScope *s, DnsServer *if_current);`
  - `dns_scope_llmnr_membership` (function, line 94) `int dns_scope_llmnr_membership(DnsScope *s, bool b);`
  - `dns_scope_mdns_membership` (function, line 95) `int dns_scope_mdns_membership(DnsScope *s, bool b);`
  - `dns_scope_make_reply_packet` (function, line 97) `int dns_scope_make_reply_packet(DnsScope *s, uint16_t id, int rcode, DnsQuestion *q, DnsAnswer *answer, DnsAnswer *soa, bool tentative, DnsPacket **ret);`
  - `dns_scope_process_query` (function, line 98) `void dns_scope_process_query(DnsScope *s, DnsStream *stream, DnsPacket *p);`
  - `dns_scope_find_transaction` (function, line 100) `DnsTransaction *dns_scope_find_transaction(DnsScope *scope, DnsResourceKey *key, uint64_t query_flags);`
  - `dns_scope_notify_conflict` (function, line 102) `int dns_scope_notify_conflict(DnsScope *scope, DnsResourceRecord *rr);`
  - `dns_scope_check_conflicts` (function, line 103) `void dns_scope_check_conflicts(DnsScope *scope, DnsPacket *p);`
  - `dns_scope_dump` (function, line 105) `void dns_scope_dump(DnsScope *s, FILE *f);`
  - `dns_scope_get_search_domains` (function, line 107) `DnsSearchDomain *dns_scope_get_search_domains(DnsScope *s);`
  - `dns_scope_name_wants_search_domain` (function, line 109) `bool dns_scope_name_wants_search_domain(DnsScope *s, const char *name);`
  - `dns_scope_network_good` (function, line 111) `bool dns_scope_network_good(DnsScope *s);`
  - `dns_scope_ifindex` (function, line 113) `int dns_scope_ifindex(DnsScope *s);`
  - `dns_scope_ifname` (function, line 114) `const char* dns_scope_ifname(DnsScope *s);`
  - `dns_scope_announce` (function, line 116) `int dns_scope_announce(DnsScope *scope, bool goodbye);`
  - `dns_scope_add_dnssd_registered_services` (function, line 118) `int dns_scope_add_dnssd_registered_services(DnsScope *scope);`
  - `dns_scope_remove_dnssd_registered_services` (function, line 119) `int dns_scope_remove_dnssd_registered_services(DnsScope *scope);`
  - `dns_scope_is_default_route` (function, line 121) `bool dns_scope_is_default_route(DnsScope *scope);`
  - `dns_scope_to_json` (function, line 123) `int dns_scope_to_json(DnsScope *scope, bool with_cache, sd_json_variant **ret);`
  - `dns_type_suitable_for_protocol` (function, line 125) `int dns_type_suitable_for_protocol(uint16_t type, DnsProtocol protocol);`
  - `dns_question_types_suitable_for_protocol` (function, line 126) `int dns_question_types_suitable_for_protocol(DnsQuestion *q, DnsProtocol protocol);`
- Depends on: `src/basic/dns-def.h`, `src/basic/list.h`, `src/basic/ratelimit.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-zone.c`, `src/resolve/test-resolved-link.c`

## src/resolve/resolved-dns-search-domain.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_search_domain_new` (function, line 12) `int dns_search_domain_new(
                Manager *m,
                DnsSearchDomain **ret,
   ...`
  - `dns_search_domain_free` (function, line 86) `static DnsSearchDomain* dns_search_domain_free(DnsSearchDomain *d)`
  - `dns_search_domain_unlink` (function, line 95) `void dns_search_domain_unlink(DnsSearchDomain *d)`
  - `dns_search_domain_move_back_and_unmark` (function, line 130) `void dns_search_domain_move_back_and_unmark(DnsSearchDomain *d)`
  - `dns_search_domain_unlink_all` (function, line 170) `void dns_search_domain_unlink_all(DnsSearchDomain *first)`
  - `dns_search_domain_unlink_marked` (function, line 182) `bool dns_search_domain_unlink_marked(DnsSearchDomain *first)`
  - `dns_search_domain_mark_all` (function, line 200) `void dns_search_domain_mark_all(DnsSearchDomain *first)`
  - `dns_search_domain_find` (function, line 208) `int dns_search_domain_find(DnsSearchDomain *first, const char *name, DnsSearchDomain **ret)`
  - `LIST_FOREACH` (function, line 214) `LIST_FOREACH(domains, d, first)`
  - `dns_search_domain_dump_to_json` (function, line 229) `int dns_search_domain_dump_to_json(DnsSearchDomain *domain, sd_json_variant **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-domain.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-dns-search-domain.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsSearchDomain` (struct, line 13)
  - `DnsSearchDomainType` (enum, line 7)
  - `DNS_SEARCH_DOMAIN_NAME` (function, line 50) `static inline const char* DNS_SEARCH_DOMAIN_NAME(DnsSearchDomain *d)`
  - `dns_search_domain_new` (function, line 31) `int dns_search_domain_new( Manager *m, DnsSearchDomain **ret, DnsSearchDomainType type, Link *link, DnsDelegate *delegate, const char *name);`
  - `dns_search_domain_unlink` (function, line 41) `void dns_search_domain_unlink(DnsSearchDomain *d);`
  - `dns_search_domain_move_back_and_unmark` (function, line 42) `void dns_search_domain_move_back_and_unmark(DnsSearchDomain *d);`
  - `dns_search_domain_unlink_all` (function, line 44) `void dns_search_domain_unlink_all(DnsSearchDomain *first);`
  - `dns_search_domain_unlink_marked` (function, line 45) `bool dns_search_domain_unlink_marked(DnsSearchDomain *first);`
  - `dns_search_domain_mark_all` (function, line 46) `void dns_search_domain_mark_all(DnsSearchDomain *first);`
  - `dns_search_domain_find` (function, line 48) `int dns_search_domain_find(DnsSearchDomain *first, const char *name, DnsSearchDomain **ret);`
  - `dns_search_domain_dump_to_json` (function, line 56) `int dns_search_domain_dump_to_json(DnsSearchDomain *domain, sd_json_variant **ret);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`

## src/resolve/resolved-dns-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_server_new` (function, line 37) `int dns_server_new(
                Manager *m,
                DnsServer **ret,
                ...`
  - `dns_server_free` (function, line 137) `static DnsServer* dns_server_free(DnsServer *s)`
  - `dns_server_unlink` (function, line 154) `void dns_server_unlink(DnsServer *s)`
  - `dns_server_move_back_and_unmark` (function, line 214) `void dns_server_move_back_and_unmark(DnsServer *s)`
  - `dns_server_verified` (function, line 263) `static void dns_server_verified(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_reset_counters` (function, line 279) `static void dns_server_reset_counters(DnsServer *s)`
  - `lookups` (function, line 295) `*
         * This is particularly important to deal with certain Belkin routers which break OPT f...`
  - `dns_server_packet_lost` (function, line 336) `void dns_server_packet_lost(DnsServer *s, int protocol, DnsServerFeatureLevel level)`
  - `dns_server_packet_truncated` (function, line 353) `void dns_server_packet_truncated(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_rrsig_missing` (function, line 364) `void dns_server_packet_rrsig_missing(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_bad_opt` (function, line 377) `void dns_server_packet_bad_opt(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_rcode_downgrade` (function, line 390) `void dns_server_packet_rcode_downgrade(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_invalid` (function, line 407) `void dns_server_packet_invalid(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_do_off` (function, line 418) `void dns_server_packet_do_off(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_udp_fragmented` (function, line 429) `void dns_server_packet_udp_fragmented(DnsServer *s, size_t fragsize)`
  - `dns_server_grace_period_expired` (function, line 442) `static bool dns_server_grace_period_expired(DnsServer *s)`
  - `dns_server_possible_feature_level` (function, line 461) `DnsServerFeatureLevel dns_server_possible_feature_level(DnsServer *s)`
  - `DNS_SERVER_FEATURE_LEVEL_IS_TLS` (function, line 512) `DNS_SERVER_FEATURE_LEVEL_IS_TLS(s->possible_feature_level) &&
                           dns_serv...`
  - `DNS_SERVER_FEATURE_LEVEL_IS_EDNS0` (function, line 537) `DNS_SERVER_FEATURE_LEVEL_IS_EDNS0(s->possible_feature_level) &&
                           dns_se...`
  - `DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC` (function, line 559) `DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC(s->possible_feature_level) &&
                           dns_s...`
  - `DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC` (function, line 570) `DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC(s->possible_feature_level) &&
                           dns_s...`
  - `DNS_SERVER_FEATURE_LEVEL_IS_UDP` (function, line 585) `DNS_SERVER_FEATURE_LEVEL_IS_UDP(s->possible_feature_level) &&
                           ((s->pos...`
  - `DNS_SERVER_FEATURE_LEVEL_IS_UDP` (function, line 605) `DNS_SERVER_FEATURE_LEVEL_IS_UDP(s->possible_feature_level) &&
                           (!DNS_SE...`
  - `dns_server_adjust_opt` (function, line 637) `int dns_server_adjust_opt(DnsServer *server, DnsPacket *packet, DnsServerFeatureLevel level)`
  - `dns_server_ifindex` (function, line 691) `int dns_server_ifindex(const DnsServer *s)`
  - `dns_server_port` (function, line 709) `uint16_t dns_server_port(const DnsServer *s)`
  - `dns_server_string` (function, line 718) `const char* dns_server_string(DnsServer *server)`
  - `dns_server_string_full` (function, line 727) `const char* dns_server_string_full(DnsServer *server)`
  - `dns_server_dnssec_supported` (function, line 742) `bool dns_server_dnssec_supported(DnsServer *server)`
  - `dns_server_warn_downgrade` (function, line 766) `void dns_server_warn_downgrade(DnsServer *server)`
  - `dns_server_get_mtu` (function, line 782) `size_t dns_server_get_mtu(DnsServer *s)`
  - `dns_server_hash_func` (function, line 791) `static void dns_server_hash_func(const DnsServer *s, struct siphash *state)`
  - `dns_server_compare_func` (function, line 801) `static int dns_server_compare_func(const DnsServer *x, const DnsServer *y)`
  - `dns_server_unlink_all` (function, line 825) `void dns_server_unlink_all(DnsServer *first)`
  - `dns_server_unlink_on_reload` (function, line 837) `void dns_server_unlink_on_reload(DnsServer *server)`
  - `dns_server_unlink_marked` (function, line 848) `bool dns_server_unlink_marked(DnsServer *server)`
  - `dns_server_mark_all` (function, line 867) `void dns_server_mark_all(DnsServer *server)`
  - `dns_server_find` (function, line 874) `DnsServer *dns_server_find(DnsServer *first, int family, const union in_addr_union *in_addr, uint...`
  - `manager_add_dns_server_by_string` (function, line 886) `static int manager_add_dns_server_by_string(Manager *m, DnsServerType type, const char *word)`
  - `manager_parse_dns_server_string_and_warn` (function, line 932) `int manager_parse_dns_server_string_and_warn(Manager *m, DnsServerType type, const char *string)`
  - `manager_add_search_domain_by_string` (function, line 951) `static int manager_add_search_domain_by_string(Manager *m, const char *domain)`
  - `manager_parse_search_domains_and_warn` (function, line 989) `int manager_parse_search_domains_and_warn(Manager *m, const char *string)`
  - `manager_get_first_dns_server` (function, line 1008) `DnsServer *manager_get_first_dns_server(Manager *m, DnsServerType t)`
  - `manager_set_dns_server` (function, line 1024) `DnsServer *manager_set_dns_server(Manager *m, DnsServer *s)`
  - `manager_search_default_route_dns_server` (function, line 1048) `static bool manager_search_default_route_dns_server(Manager *m)`
  - `LIST_FOREACH` (function, line 1051) `LIST_FOREACH(scopes, scope, m->dns_scopes)`
  - `manager_get_dns_server` (function, line 1068) `DnsServer *manager_get_dns_server(Manager *m)`
  - `manager_next_dns_server` (function, line 1095) `void manager_next_dns_server(Manager *m, DnsServer *if_current)`
  - `dns_server_get_dnssec_mode` (function, line 1120) `DnssecMode dns_server_get_dnssec_mode(DnsServer *s)`
  - `dns_server_get_dns_over_tls_mode` (function, line 1129) `DnsOverTlsMode dns_server_get_dns_over_tls_mode(DnsServer *s)`
  - `dns_server_flush_cache` (function, line 1138) `void dns_server_flush_cache(DnsServer *s)`
  - `dns_server_reset_features` (function, line 1161) `void dns_server_reset_features(DnsServer *s)`
  - `dns_server_reset_features_all` (function, line 1183) `void dns_server_reset_features_all(DnsServer *s)`
  - `dns_server_dump` (function, line 1188) `void dns_server_dump(DnsServer *s, FILE *f)`
  - `dns_server_unref_stream` (function, line 1243) `void dns_server_unref_stream(DnsServer *s)`
  - `dns_server_scope` (function, line 1257) `DnsScope *dns_server_scope(DnsServer *s)`
  - `dns_server_dump_state_to_json` (function, line 1288) `int dns_server_dump_state_to_json(DnsServer *server, sd_json_variant **ret)`
  - `dns_server_is_accessible` (function, line 1313) `int dns_server_is_accessible(DnsServer *s)`
  - `dns_server_reset_accessible_all` (function, line 1354) `void dns_server_reset_accessible_all(DnsServer *first)`
  - `dns_server_dump_configuration_to_json` (function, line 1359) `int dns_server_dump_configuration_to_json(DnsServer *server, sd_json_variant **ret)`
  - `layout` (function, line 527) `* level that actually has an influence on the packet layout (and not just the * transport). */ log_debug("Got invalid packet from server, downgrading protocol...");`
  - `manager_mark_dns_servers` (function, line 913) `* manager_mark_dns_servers() and manager_flush_marked_dns_servers(). */ dns_server_move_back_and_unmark(s);`
  - `DNS_SERVER_FEATURE_GRACE_PERIOD_MAX_USEC` (macro, line 31) `#define DNS_SERVER_FEATURE_GRACE_PERIOD_MAX_USEC`
  - `DNS_SERVER_FEATURE_GRACE_PERIOD_MIN_USEC` (macro, line 32) `#define DNS_SERVER_FEATURE_GRACE_PERIOD_MIN_USEC`
  - `DNS_SERVER_FEATURE_RETRY_ATTEMPTS` (macro, line 35) `#define DNS_SERVER_FEATURE_RETRY_ATTEMPTS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/resolve/resolved-dns-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsServer` (struct, line 41)
  - `DnsServerType` (enum, line 10)
  - `DnsServerFeatureLevel` (enum, line 21)
  - `dns_server_is_fallback` (function, line 179) `static inline bool dns_server_is_fallback(DnsServer *s)`
  - `dns_server_reset_accessible` (function, line 187) `static inline void dns_server_reset_accessible(DnsServer *s)`
  - `dns_server_new` (function, line 102) `int dns_server_new( Manager *m, DnsServer **ret, DnsServerType type, Link *link, DnsDelegate *delegate, int family, const union in_addr_union *in_addr, uint16_t port, int ifindex, const char *server_n`
  - `dns_server_unlink` (function, line 117) `void dns_server_unlink(DnsServer *s);`
  - `dns_server_move_back_and_unmark` (function, line 118) `void dns_server_move_back_and_unmark(DnsServer *s);`
  - `dns_server_packet_received` (function, line 120) `void dns_server_packet_received(DnsServer *s, int protocol, DnsServerFeatureLevel level, size_t fragsize);`
  - `dns_server_packet_lost` (function, line 121) `void dns_server_packet_lost(DnsServer *s, int protocol, DnsServerFeatureLevel level);`
  - `dns_server_packet_truncated` (function, line 122) `void dns_server_packet_truncated(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_rrsig_missing` (function, line 123) `void dns_server_packet_rrsig_missing(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_bad_opt` (function, line 124) `void dns_server_packet_bad_opt(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_rcode_downgrade` (function, line 125) `void dns_server_packet_rcode_downgrade(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_invalid` (function, line 126) `void dns_server_packet_invalid(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_do_off` (function, line 127) `void dns_server_packet_do_off(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_udp_fragmented` (function, line 128) `void dns_server_packet_udp_fragmented(DnsServer *s, size_t fragsize);`
  - `dns_server_adjust_opt` (function, line 132) `int dns_server_adjust_opt(DnsServer *server, DnsPacket *packet, DnsServerFeatureLevel level);`
  - `dns_server_string` (function, line 134) `const char* dns_server_string(DnsServer *server);`
  - `dns_server_string_full` (function, line 135) `const char* dns_server_string_full(DnsServer *server);`
  - `dns_server_ifindex` (function, line 136) `int dns_server_ifindex(const DnsServer *s);`
  - `dns_server_port` (function, line 137) `uint16_t dns_server_port(const DnsServer *s);`
  - `dns_server_dnssec_supported` (function, line 139) `bool dns_server_dnssec_supported(DnsServer *server);`
  - `dns_server_warn_downgrade` (function, line 141) `void dns_server_warn_downgrade(DnsServer *server);`
  - `dns_server_find` (function, line 143) `DnsServer *dns_server_find(DnsServer *first, int family, const union in_addr_union *in_addr, uint16_t port, int ifindex, const char *name);`
  - `dns_server_unlink_all` (function, line 145) `void dns_server_unlink_all(DnsServer *first);`
  - `dns_server_unlink_on_reload` (function, line 146) `void dns_server_unlink_on_reload(DnsServer *server);`
  - `dns_server_unlink_marked` (function, line 147) `bool dns_server_unlink_marked(DnsServer *first);`
  - `dns_server_mark_all` (function, line 148) `void dns_server_mark_all(DnsServer *server);`
  - `manager_parse_search_domains_and_warn` (function, line 150) `int manager_parse_search_domains_and_warn(Manager *m, const char *string);`
  - `manager_parse_dns_server_string_and_warn` (function, line 151) `int manager_parse_dns_server_string_and_warn(Manager *m, DnsServerType type, const char *string);`
  - `manager_get_first_dns_server` (function, line 153) `DnsServer *manager_get_first_dns_server(Manager *m, DnsServerType t);`
  - `manager_set_dns_server` (function, line 155) `DnsServer *manager_set_dns_server(Manager *m, DnsServer *s);`
  - `manager_get_dns_server` (function, line 156) `DnsServer *manager_get_dns_server(Manager *m);`
  - `manager_next_dns_server` (function, line 157) `void manager_next_dns_server(Manager *m, DnsServer *if_current);`
  - `dns_server_get_mtu` (function, line 162) `size_t dns_server_get_mtu(DnsServer *s);`
  - `dns_server_flush_cache` (function, line 168) `void dns_server_flush_cache(DnsServer *s);`
  - `dns_server_reset_features` (function, line 170) `void dns_server_reset_features(DnsServer *s);`
  - `dns_server_reset_features_all` (function, line 171) `void dns_server_reset_features_all(DnsServer *s);`
  - `dns_server_dump` (function, line 173) `void dns_server_dump(DnsServer *s, FILE *f);`
  - `dns_server_unref_stream` (function, line 175) `void dns_server_unref_stream(DnsServer *s);`
  - `dns_server_scope` (function, line 177) `DnsScope *dns_server_scope(DnsServer *s);`
  - `dns_server_dump_state_to_json` (function, line 183) `int dns_server_dump_state_to_json(DnsServer *server, sd_json_variant **ret);`
  - `dns_server_dump_configuration_to_json` (function, line 184) `int dns_server_dump_configuration_to_json(DnsServer *server, sd_json_variant **ret);`
  - `dns_server_is_accessible` (function, line 186) `int dns_server_is_accessible(DnsServer *s);`
  - `dns_server_reset_accessible_all` (function, line 190) `void dns_server_reset_accessible_all(DnsServer *first);`
  - `dns_server_hash_ops` (variable, line 166) `extern const struct hash_ops dns_server_hash_ops;`
  - `DNS_SERVER_FEATURE_LEVEL_WORST` (macro, line 32) `#define DNS_SERVER_FEATURE_LEVEL_WORST`
  - `DNS_SERVER_FEATURE_LEVEL_BEST` (macro, line 33) `#define DNS_SERVER_FEATURE_LEVEL_BEST`
  - `DNS_SERVER_FEATURE_LEVEL_IS_EDNS0` (macro, line 34) `#define DNS_SERVER_FEATURE_LEVEL_IS_EDNS0(x)`
  - `DNS_SERVER_FEATURE_LEVEL_IS_TLS` (macro, line 35) `#define DNS_SERVER_FEATURE_LEVEL_IS_TLS(x)`
  - `DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC` (macro, line 36) `#define DNS_SERVER_FEATURE_LEVEL_IS_DNSSEC(x)`
  - `DNS_SERVER_FEATURE_LEVEL_IS_UDP` (macro, line 37) `#define DNS_SERVER_FEATURE_LEVEL_IS_UDP(x)`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-resolved-link.c`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-dns-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_stream_stop` (function, line 25) `static void dns_stream_stop(DnsStream *s)`
  - `dns_stream_update_io` (function, line 36) `static int dns_stream_update_io(DnsStream *s)`
  - `dns_stream_complete` (function, line 68) `static int dns_stream_complete(DnsStream *s, int error)`
  - `dns_stream_identify` (function, line 98) `static int dns_stream_identify(DnsStream *s)`
  - `CMSG_FOREACH` (function, line 149) `CMSG_FOREACH(cmsg, &mh)`
  - `dns_stream_writev` (function, line 213) `ssize_t dns_stream_writev(DnsStream *s, const struct iovec *iov, size_t iovcnt, int flags)`
  - `dns_stream_read` (function, line 259) `static ssize_t dns_stream_read(DnsStream *s, void *buf, size_t count)`
  - `on_stream_timeout` (function, line 276) `static int on_stream_timeout(sd_event_source *es, usec_t usec, void *userdata)`
  - `dns_stream_take_read_packet` (function, line 282) `static DnsPacket *dns_stream_take_read_packet(DnsStream *s)`
  - `on_stream_io` (function, line 305) `static int on_stream_io(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `dns_stream_free` (function, line 480) `static DnsStream *dns_stream_free(DnsStream *s)`
  - `dns_stream_new` (function, line 511) `int dns_stream_new(
                Manager *m,
                DnsStream **ret,
                ...`
  - `dns_stream_write_packet` (function, line 587) `int dns_stream_write_packet(DnsStream *s, DnsPacket *p)`
  - `dns_stream_detach` (function, line 602) `void dns_stream_detach(DnsStream *s)`
  - `dns_stream_disconnect_all` (function, line 621) `int dns_stream_disconnect_all(Manager *m)`
  - `LIST_FOREACH` (function, line 635) `LIST_FOREACH(streams, s, m->dns_streams)`
  - `DNS_STREAMS_MAX` (macro, line 21) `#define DNS_STREAMS_MAX`
  - `DNS_QUERIES_PER_STREAM` (macro, line 23) `#define DNS_QUERIES_PER_STREAM`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-dns-stream.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsStream` (struct, line 42)
  - `DnsStreamType` (enum, line 24)
  - `DNS_STREAM_QUEUED` (function, line 112) `static inline bool DNS_STREAM_QUEUED(DnsStream *s)`
  - `dns_stream_new` (function, line 92) `int dns_stream_new( Manager *m, DnsStream **ret, DnsStreamType type, DnsProtocol protocol, int fd, const union sockaddr_union *tfo_address, int (on_packet)(DnsStream*, DnsPacket*), int (complete)(DnsS`
  - `dns_stream_connect_tls` (function, line 103) `int dns_stream_connect_tls(DnsStream *s, void *tls_session);`
  - `dns_stream_write_packet` (function, line 109) `int dns_stream_write_packet(DnsStream *s, DnsPacket *p);`
  - `dns_stream_writev` (function, line 110) `ssize_t dns_stream_writev(DnsStream *s, const struct iovec *iov, size_t iovcnt, int flags);`
  - `dns_stream_detach` (function, line 121) `void dns_stream_detach(DnsStream *s);`
  - `dns_stream_disconnect_all` (function, line 122) `int dns_stream_disconnect_all(Manager *m);`
  - `DNS_STREAM_DEFAULT_TIMEOUT_USEC` (macro, line 13) `#define DNS_STREAM_DEFAULT_TIMEOUT_USEC`
  - `DNS_STREAM_STUB_TIMEOUT_USEC` (macro, line 16) `#define DNS_STREAM_STUB_TIMEOUT_USEC`
  - `DNS_STREAM_OPPORTUNISTIC_TLS_TIMEOUT_USEC` (macro, line 19) `#define DNS_STREAM_OPPORTUNISTIC_TLS_TIMEOUT_USEC`
  - `DNS_STREAM_ESTABLISHED_TIMEOUT_USEC` (macro, line 22) `#define DNS_STREAM_ESTABLISHED_TIMEOUT_USEC`
  - `DNS_STREAM_WRITE_TLS_DATA` (macro, line 33) `#define DNS_STREAM_WRITE_TLS_DATA`
- Depends on: `src/basic/list.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-manager.h`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-dns-stub.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_stub_listener_extra_hash_func` (function, line 43) `static void dns_stub_listener_extra_hash_func(const DnsStubListenerExtra *a, struct siphash *state)`
  - `dns_stub_listener_extra_compare_func` (function, line 52) `static int dns_stub_listener_extra_compare_func(const DnsStubListenerExtra *a, const DnsStubListe...`
  - `dns_stub_listener_extra_new` (function, line 80) `int dns_stub_listener_extra_new(
                Manager *m,
                DnsStubListenerExtra...`
  - `dns_stub_listener_extra_free` (function, line 98) `DnsStubListenerExtra *dns_stub_listener_extra_free(DnsStubListenerExtra *p)`
  - `stub_packet_hash_func` (function, line 110) `static void stub_packet_hash_func(const DnsPacket *p, struct siphash *state)`
  - `stub_packet_compare_func` (function, line 123) `static int stub_packet_compare_func(const DnsPacket *x, const DnsPacket *y)`
  - `reply_add_with_rrsig` (function, line 151) `static int reply_add_with_rrsig(
                DnsAnswer **reply,
                DnsResourceRe...`
  - `dns_stub_collect_answer_by_question` (function, line 176) `static int dns_stub_collect_answer_by_question(
                DnsAnswer **reply,
              ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 189) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_stub_collect_answer_by_section` (function, line 221) `static int dns_stub_collect_answer_by_section(
                DnsAnswer **reply,
               ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 237) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_stub_assign_sections` (function, line 264) `static int dns_stub_assign_sections(
                DnsQuery *q,
                DnsQuestion *qu...`
  - `dns_stub_make_reply_packet` (function, line 336) `static int dns_stub_make_reply_packet(
                DnsPacket **ret,
                size_t ma...`
  - `dns_stub_add_reply_packet_body` (function, line 369) `static int dns_stub_add_reply_packet_body(
                DnsPacket *p,
                DnsAnswe...`
  - `nsid_string` (function, line 420) `static const char *nsid_string(void)`
  - `dns_stub_finish_reply_packet` (function, line 448) `static int dns_stub_finish_reply_packet(
                DnsPacket *p,
                uint16_t i...`
  - `address_is_proxy` (function, line 500) `static bool address_is_proxy(int family, const union in_addr_union *a)`
  - `find_socket_fd` (function, line 511) `static int find_socket_fd(
                Manager *m,
                DnsStubListenerExtra *l,
 ...`
  - `dns_stub_send` (function, line 528) `static int dns_stub_send(
                Manager *m,
                DnsStubListenerExtra *l,
  ...`
  - `dns_stub_reply_with_edns0_do` (function, line 573) `static int dns_stub_reply_with_edns0_do(DnsQuery *q)`
  - `dns_stub_suppress_duplicate_section_rrs` (function, line 586) `static void dns_stub_suppress_duplicate_section_rrs(DnsQuery *q)`
  - `dns_stub_send_reply` (function, line 604) `static int dns_stub_send_reply(
                DnsQuery *q,
                int rcode)`
  - `dns_stub_send_failure` (function, line 655) `static int dns_stub_send_failure(
                Manager *m,
                DnsStubListenerExtr...`
  - `dns_stub_patch_bypass_reply_packet` (function, line 697) `static int dns_stub_patch_bypass_reply_packet(
                DnsPacket **ret,       /* Where to...`
  - `dns_stub_query_complete` (function, line 755) `static void dns_stub_query_complete(DnsQuery *query)`
  - `dns_stub_stream_complete` (function, line 893) `static int dns_stub_stream_complete(DnsStream *s, int error)`
  - `dns_stub_process_query` (function, line 914) `static void dns_stub_process_query(Manager *m, DnsStubListenerExtra *l, DnsStream *s, DnsPacket *p)`
  - `on_dns_stub_packet_internal` (function, line 1056) `static int on_dns_stub_packet_internal(sd_event_source *s, int fd, uint32_t revents, Manager *m, ...`
  - `on_dns_stub_packet` (function, line 1074) `static int on_dns_stub_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_packet_extra` (function, line 1078) `static int on_dns_stub_packet_extra(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_stream_packet` (function, line 1084) `static int on_dns_stub_stream_packet(DnsStream *s, DnsPacket *p)`
  - `on_dns_stub_stream_internal` (function, line 1099) `static int on_dns_stub_stream_internal(sd_event_source *s, int fd, uint32_t revents, Manager *m, ...`
  - `on_dns_stub_stream` (function, line 1125) `static int on_dns_stub_stream(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_stream_extra` (function, line 1129) `static int on_dns_stub_stream_extra(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_dns_stub_common_socket_options` (function, line 1135) `static int set_dns_stub_common_socket_options(int fd, int family)`
  - `set_dns_stub_common_tcp_socket_options` (function, line 1156) `static int set_dns_stub_common_tcp_socket_options(int fd)`
  - `manager_dns_stub_fd` (function, line 1172) `static int manager_dns_stub_fd(
                Manager *m,
                int family,
         ...`
  - `manager_dns_stub_fd_extra` (function, line 1264) `static int manager_dns_stub_fd_extra(Manager *m, DnsStubListenerExtra *l, int type)`
  - `manager_dns_stub_start` (function, line 1372) `int manager_dns_stub_start(Manager *m)`
  - `FOREACH_ELEMENT` (function, line 1397) `FOREACH_ELEMENT(s, stub_sockets)`
  - `ORDERED_SET_FOREACH` (function, line 1438) `ORDERED_SET_FOREACH(l, m->dns_extra_stub_listeners)`
  - `manager_dns_stub_stop` (function, line 1449) `void manager_dns_stub_stop(Manager *m)`
  - `though` (function, line 278) `* come with section information though (for example, because they were synthesized locally, and not * from a DNS packet). To deal with that we extend the assignment logic a bit: anything from the * 'a`
  - `packets` (function, line 588) `* because we built up the sections from multiple reply packets (one from each CNAME/DNAME chain * element). E.g. it could be that an RR that was included in the first reply's additional section * ends`
  - `ADVERTISE_DATAGRAM_SIZE_MAX` (macro, line 35) `#define ADVERTISE_DATAGRAM_SIZE_MAX`
  - `ADVERTISE_EXTRA_DATAGRAM_SIZE_MAX` (macro, line 38) `#define ADVERTISE_EXTRA_DATAGRAM_SIZE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/resolve-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`

## src/resolve/resolved-dns-stub.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsStubListenerExtra` (struct, line 16)
  - `DnsStubListenerMode` (enum, line 7)
  - `dns_stub_listener_extra_port` (function, line 35) `static inline uint16_t dns_stub_listener_extra_port(DnsStubListenerExtra *p)`
  - `dns_stub_listener_extra_new` (function, line 33) `int dns_stub_listener_extra_new(Manager *m, DnsStubListenerExtra **ret);`
  - `dns_stub_listener_extra_free` (function, line 34) `DnsStubListenerExtra *dns_stub_listener_extra_free(DnsStubListenerExtra *p);`
  - `manager_dns_stub_stop` (function, line 41) `void manager_dns_stub_stop(Manager *m);`
  - `manager_dns_stub_start` (function, line 42) `int manager_dns_stub_start(Manager *m);`
  - `dns_stub_listener_extra_hash_ops` (variable, line 31) `extern const struct hash_ops dns_stub_listener_extra_hash_ops;`
- Depends on: `src/basic/in-addr-util.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.c`

## src/resolve/resolved-dns-synthesize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_synthesize_family` (function, line 20) `int dns_synthesize_family(uint64_t flags)`
  - `dns_synthesize_protocol` (function, line 38) `DnsProtocol dns_synthesize_protocol(uint64_t flags)`
  - `synthesize_localhost_rr` (function, line 56) `static int synthesize_localhost_rr(Manager *m, const DnsResourceKey *key, DnsAnswer **answer)`
  - `answer_add_ptr` (function, line 98) `static int answer_add_ptr(DnsAnswer **answer, const char *from, const char *to, int ifindex, DnsA...`
  - `synthesize_localhost_ptr` (function, line 112) `static int synthesize_localhost_ptr(Manager *m, const DnsResourceKey *key, DnsAnswer **answer)`
  - `answer_add_addresses_rr` (function, line 132) `static int answer_add_addresses_rr(
                DnsAnswer **answer,
                const cha...`
  - `answer_add_addresses_ptr` (function, line 163) `static int answer_add_addresses_ptr(
                DnsAnswer **answer,
                const ch...`
  - `synthesize_system_hostname_rr` (function, line 207) `static int synthesize_system_hostname_rr(Manager *m, const DnsResourceKey *key, int ifindex, DnsA...`
  - `synthesize_system_hostname_ptr` (function, line 249) `static int synthesize_system_hostname_ptr(Manager *m, int af, const union in_addr_union *address,...`
  - `synthesize_gateway_rr` (function, line 310) `static int synthesize_gateway_rr(
                Manager *m,
                const DnsResourceKe...`
  - `synthesize_dns_stub_rr` (function, line 354) `static int synthesize_dns_stub_rr(
                Manager *m,
                const DnsResourceK...`
  - `synthesize_dns_stub_ptr` (function, line 387) `static int synthesize_dns_stub_ptr(
                Manager *m,
                int af,
         ...`
  - `synthesize_gateway_ptr` (function, line 431) `static int synthesize_gateway_ptr(
                Manager *m,
                int af,
          ...`
  - `shall_synthesize_own_hostname_rrs` (function, line 452) `bool shall_synthesize_own_hostname_rrs(void)`
  - `dns_synthesize_answer` (function, line 466) `int dns_synthesize_answer(
                Manager *m,
                DnsQuestion *q,
          ...`
  - `DNS_QUESTION_FOREACH` (function, line 480) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_name_equal` (function, line 546) `dns_name_equal(name, "2.0.0.127.in-addr.arpa") == 0 &&
                            dns_name_equal...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/socket-util.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/local-addresses.h`, `src/shared/resolved-def.h`

## src/resolve/resolved-dns-synthesize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_synthesize_family` (function, line 6) `int dns_synthesize_family(uint64_t flags);`
  - `dns_synthesize_answer` (function, line 9) `int dns_synthesize_answer(Manager *m, DnsQuestion *q, int ifindex, DnsAnswer **ret);`
  - `shall_synthesize_own_hostname_rrs` (function, line 11) `bool shall_synthesize_own_hostname_rrs(void);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-synthesize.c`

## src/resolve/resolved-dns-transaction.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_transaction_reset_answer` (function, line 37) `static void dns_transaction_reset_answer(DnsTransaction *t)`
  - `dns_transaction_flush_dnssec_transactions` (function, line 52) `static void dns_transaction_flush_dnssec_transactions(DnsTransaction *t)`
  - `dns_transaction_close_connection` (function, line 64) `static void dns_transaction_close_connection(
                DnsTransaction *t,
                ...`
  - `dns_transaction_stop_timeout` (function, line 110) `static void dns_transaction_stop_timeout(DnsTransaction *t)`
  - `dns_transaction_free` (function, line 116) `DnsTransaction* dns_transaction_free(DnsTransaction *t)`
  - `dns_transaction_gc` (function, line 188) `DnsTransaction* dns_transaction_gc(DnsTransaction *t)`
  - `pick_new_id` (function, line 210) `static uint16_t pick_new_id(Manager *m)`
  - `key_ok` (function, line 226) `static int key_ok(
                DnsScope *scope,
                DnsResourceKey *key)`
  - `dns_transaction_new` (function, line 249) `int dns_transaction_new(
                DnsTransaction **ret,
                DnsScope *s,
     ...`
  - `DNS_QUESTION_FOREACH` (function, line 276) `DNS_QUESTION_FOREACH(qk, bypass->question)`
  - `dns_transaction_shuffle_id` (function, line 345) `static void dns_transaction_shuffle_id(DnsTransaction *t)`
  - `dns_transaction_tentative` (function, line 361) `static void dns_transaction_tentative(DnsTransaction *t, DnsPacket *p)`
  - `dns_transaction_complete` (function, line 405) `void dns_transaction_complete(DnsTransaction *t, DnsTransactionState state)`
  - `dns_transaction_complete_errno` (function, line 472) `static void dns_transaction_complete_errno(DnsTransaction *t, int error)`
  - `dns_transaction_pick_server` (function, line 480) `static int dns_transaction_pick_server(DnsTransaction *t)`
  - `dns_transaction_retry` (function, line 519) `static void dns_transaction_retry(DnsTransaction *t, bool next_server)`
  - `dns_transaction_limited_retry` (function, line 540) `static bool dns_transaction_limited_retry(DnsTransaction *t)`
  - `dns_transaction_maybe_restart` (function, line 552) `static int dns_transaction_maybe_restart(DnsTransaction *t)`
  - `on_transaction_stream_error` (function, line 582) `static void on_transaction_stream_error(DnsTransaction *t, int error)`
  - `dns_transaction_on_stream_packet` (function, line 602) `static int dns_transaction_on_stream_packet(DnsTransaction *t, DnsStream *s, DnsPacket *p)`
  - `on_stream_complete` (function, line 636) `static int on_stream_complete(DnsStream *s, int error)`
  - `on_stream_packet` (function, line 668) `static int on_stream_packet(DnsStream *s, DnsPacket *p)`
  - `dns_transaction_port` (function, line 685) `static uint16_t dns_transaction_port(DnsTransaction *t)`
  - `dns_transaction_emit_tcp` (function, line 694) `static int dns_transaction_emit_tcp(DnsTransaction *t)`
  - `dns_transaction_cache_answer` (function, line 822) `static void dns_transaction_cache_answer(DnsTransaction *t)`
  - `dns_transaction_dnssec_is_live` (function, line 859) `static bool dns_transaction_dnssec_is_live(DnsTransaction *t)`
  - `dns_transaction_dnssec_ready` (function, line 871) `static int dns_transaction_dnssec_ready(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 880) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_process_dnssec` (function, line 958) `static void dns_transaction_process_dnssec(DnsTransaction *t)`
  - `dns_transaction_has_positive_answer` (function, line 1027) `static int dns_transaction_has_positive_answer(DnsTransaction *t, DnsAnswerFlags *flags)`
  - `dns_transaction_fix_rcode` (function, line 1046) `static int dns_transaction_fix_rcode(DnsTransaction *t)`
  - `dns_transaction_process_reply` (function, line 1076) `void dns_transaction_process_reply(DnsTransaction *t, DnsPacket *p, bool encrypted)`
  - `DNS_PACKET_IS_FRAGMENTED` (function, line 1179) `DNS_PACKET_IS_FRAGMENTED(p))`
  - `on_dns_packet` (function, line 1460) `static int on_dns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `dns_transaction_emit_udp` (function, line 1510) `static int dns_transaction_emit_udp(DnsTransaction *t)`
  - `on_transaction_timeout` (function, line 1569) `static int on_transaction_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_transaction_setup_timeout` (function, line 1606) `static int dns_transaction_setup_timeout(
                DnsTransaction *t,
                usec...`
  - `transaction_get_resend_timeout` (function, line 1633) `static usec_t transaction_get_resend_timeout(DnsTransaction *t)`
  - `dns_transaction_randomize_answer` (function, line 1662) `static void dns_transaction_randomize_answer(DnsTransaction *t)`
  - `dns_transaction_prepare` (function, line 1686) `static int dns_transaction_prepare(DnsTransaction *t, usec_t ts)`
  - `dns_packet_append_zone` (function, line 1862) `static int dns_packet_append_zone(DnsPacket *p, DnsTransaction *t, DnsResourceKey *k, unsigned *n...`
  - `mdns_make_dummy_packet` (function, line 1881) `static int mdns_make_dummy_packet(DnsTransaction *t, DnsPacket **ret_packet, Set **ret_keys)`
  - `LIST_FOREACH` (function, line 1919) `LIST_FOREACH(transactions_by_scope, other, t->scope->transactions)`
  - `dns_transaction_make_packet_mdns` (function, line 1990) `static int dns_transaction_make_packet_mdns(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 2023) `SET_FOREACH(k, keys)`
  - `SET_FOREACH` (function, line 2044) `SET_FOREACH(k, keys)`
  - `dns_transaction_make_packet` (function, line 2055) `static int dns_transaction_make_packet(DnsTransaction *t)`
  - `dns_transaction_go` (function, line 2095) `int dns_transaction_go(DnsTransaction *t)`
  - `dns_transaction_find_cyclic` (function, line 2236) `static int dns_transaction_find_cyclic(DnsTransaction *t, DnsTransaction *aux)`
  - `SET_FOREACH` (function, line 2248) `SET_FOREACH(n, aux->dnssec_transactions)`
  - `dns_transaction_add_dnssec_transaction` (function, line 2257) `static int dns_transaction_add_dnssec_transaction(DnsTransaction *t, DnsResourceKey *key, DnsTran...`
  - `dns_transaction_request_dnssec_rr_full` (function, line 2309) `static int dns_transaction_request_dnssec_rr_full(DnsTransaction *t, DnsResourceKey *key, DnsTran...`
  - `dns_transaction_request_dnssec_rr` (function, line 2352) `static int dns_transaction_request_dnssec_rr(DnsTransaction *t, DnsResourceKey *key)`
  - `dns_transaction_negative_trust_anchor_lookup` (function, line 2358) `static int dns_transaction_negative_trust_anchor_lookup(DnsTransaction *t, const char *name)`
  - `dns_transaction_has_negative_answer` (function, line 2377) `static int dns_transaction_has_negative_answer(DnsTransaction *t)`
  - `dns_transaction_is_primary_response` (function, line 2399) `static int dns_transaction_is_primary_response(DnsTransaction *t, DnsResourceRecord *rr)`
  - `dns_transaction_dnssec_supported` (function, line 2416) `static bool dns_transaction_dnssec_supported(DnsTransaction *t)`
  - `dns_transaction_dnssec_supported_full` (function, line 2438) `static bool dns_transaction_dnssec_supported_full(DnsTransaction *t)`
  - `dns_transaction_request_dnssec_keys` (function, line 2455) `int dns_transaction_request_dnssec_keys(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 2486) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_key` (function, line 2803) `DnsResourceKey* dns_transaction_key(DnsTransaction *t)`
  - `dns_transaction_notify` (function, line 2817) `void dns_transaction_notify(DnsTransaction *t, DnsTransaction *source)`
  - `dns_transaction_validate_dnskey_by_ds` (function, line 2829) `static int dns_transaction_validate_dnskey_by_ds(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 2839) `DNS_ANSWER_FOREACH_ITEM(item, t->answer)`
  - `dns_transaction_requires_rrsig` (function, line 2861) `static int dns_transaction_requires_rrsig(DnsTransaction *t, DnsResourceRecord *rr)`
  - `SET_FOREACH` (function, line 2893) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `SET_FOREACH` (function, line 2934) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `SET_FOREACH` (function, line 2978) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_in_private_tld` (function, line 3002) `static int dns_transaction_in_private_tld(DnsTransaction *t, const DnsResourceKey *key)`
  - `SET_FOREACH` (function, line 3040) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_requires_nsec` (function, line 3061) `static int dns_transaction_requires_nsec(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 3102) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_dnskey_authenticated` (function, line 3126) `static int dns_transaction_dnskey_authenticated(DnsTransaction *t, DnsResourceRecord *rr)`
  - `DNS_ANSWER_FOREACH` (function, line 3141) `DNS_ANSWER_FOREACH(rrsig, t->answer)`
  - `SET_FOREACH` (function, line 3150) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_known_signed` (function, line 3193) `static int dns_transaction_known_signed(DnsTransaction *t, DnsResourceRecord *rr)`
  - `dns_transaction_check_revoked_trust_anchors` (function, line 3204) `static int dns_transaction_check_revoked_trust_anchors(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 3215) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_invalidate_revoked_keys` (function, line 3224) `static int dns_transaction_invalidate_revoked_keys(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 3238) `DNS_ANSWER_FOREACH(rr, t->validated_keys)`
  - `dns_transaction_copy_validated` (function, line 3257) `static int dns_transaction_copy_validated(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 3265) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dnssec_validate_records` (function, line 3293) `static int dnssec_validate_records(
                DnsTransaction *t,
                Phase phas...`
  - `DNS_ANSWER_FOREACH` (function, line 3307) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_validate_dnssec` (function, line 3588) `int dns_transaction_validate_dnssec(DnsTransaction *t)`
  - `recvmsg` (function, line 1473) `* next recvmsg(). Treat this like a lost packet. */ log_debug_errno(r, "Connection failure for DNS UDP packet: %m");`
  - `authenticated` (function, line 3132) `* the specified RRset is authenticated (i.e. has a matching * DS RR). */ r = dns_transaction_negative_trust_anchor_lookup(t, dns_resource_key_name(rr->key));`
  - `TRANSACTIONS_MAX` (macro, line 35) `#define TRANSACTIONS_MAX`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/resolved-timeouts.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/resolve/resolved-dns-transaction.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsTransaction` (struct, line 44)
  - `DnsTransactionState` (enum, line 10)
  - `DnsTransactionSource` (enum, line 35)
  - `dns_transaction_source_to_query_flags` (function, line 160) `static inline uint64_t dns_transaction_source_to_query_flags(DnsTransactionSource s)`
  - `dns_transaction_new` (function, line 143) `int dns_transaction_new(DnsTransaction **ret, DnsScope *s, DnsResourceKey *key, DnsPacket *bypass, uint64_t flags);`
  - `dns_transaction_free` (function, line 144) `DnsTransaction* dns_transaction_free(DnsTransaction *t);`
  - `dns_transaction_gc` (function, line 146) `DnsTransaction* dns_transaction_gc(DnsTransaction *t);`
  - `dns_transaction_go` (function, line 149) `int dns_transaction_go(DnsTransaction *t);`
  - `dns_transaction_process_reply` (function, line 151) `void dns_transaction_process_reply(DnsTransaction *t, DnsPacket *p, bool encrypted);`
  - `dns_transaction_complete` (function, line 152) `void dns_transaction_complete(DnsTransaction *t, DnsTransactionState state);`
  - `dns_transaction_notify` (function, line 154) `void dns_transaction_notify(DnsTransaction *t, DnsTransaction *source);`
  - `dns_transaction_validate_dnssec` (function, line 155) `int dns_transaction_validate_dnssec(DnsTransaction *t);`
  - `dns_transaction_request_dnssec_keys` (function, line 156) `int dns_transaction_request_dnssec_keys(DnsTransaction *t);`
  - `dns_transaction_key` (function, line 158) `DnsResourceKey* dns_transaction_key(DnsTransaction *t);`
  - `DNS_TRANSACTION_IS_LIVE` (macro, line 33) `#define DNS_TRANSACTION_IS_LIVE(state)`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-forward.h`, `src/shared/resolved-def.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`

## src/resolve/resolved-dns-trust-anchor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_trust_anchor_knows_domain_positive` (function, line 43) `static bool dns_trust_anchor_knows_domain_positive(DnsTrustAnchor *d, const char *name)`
  - `add_root_ksk` (function, line 54) `static int add_root_ksk(
                DnsAnswer *answer,
                DnsResourceKey *key,
...`
  - `dns_trust_anchor_add_builtin_positive` (function, line 85) `static int dns_trust_anchor_add_builtin_positive(DnsTrustAnchor *d)`
  - `dns_trust_anchor_add_builtin_negative` (function, line 121) `static int dns_trust_anchor_add_builtin_negative(DnsTrustAnchor *d)`
  - `NULSTR_FOREACH` (function, line 211) `NULSTR_FOREACH(name, private_domains)`
  - `dns_trust_anchor_load_positive` (function, line 223) `static int dns_trust_anchor_load_positive(DnsTrustAnchor *d, const char *path, unsigned line, con...`
  - `dns_trust_anchor_load_negative` (function, line 396) `static int dns_trust_anchor_load_negative(DnsTrustAnchor *d, const char *path, unsigned line, con...`
  - `dns_trust_anchor_load_files` (function, line 428) `static int dns_trust_anchor_load_files(
                DnsTrustAnchor *d,
                const ...`
  - `STRV_FOREACH` (function, line 444) `STRV_FOREACH(f, files)`
  - `dns_trust_anchor_dump` (function, line 483) `static int dns_trust_anchor_dump(DnsTrustAnchor *d)`
  - `HASHMAP_FOREACH` (function, line 492) `HASHMAP_FOREACH(a, d->positive_by_key)`
  - `dns_trust_anchor_load` (function, line 518) `int dns_trust_anchor_load(DnsTrustAnchor *d)`
  - `dns_trust_anchor_flush` (function, line 541) `void dns_trust_anchor_flush(DnsTrustAnchor *d)`
  - `dns_trust_anchor_lookup_positive` (function, line 549) `int dns_trust_anchor_lookup_positive(DnsTrustAnchor *d, const DnsResourceKey *key, DnsAnswer **ret)`
  - `dns_trust_anchor_lookup_negative` (function, line 568) `int dns_trust_anchor_lookup_negative(DnsTrustAnchor *d, const char *name)`
  - `dns_trust_anchor_revoked_put` (function, line 598) `static int dns_trust_anchor_revoked_put(DnsTrustAnchor *d, DnsResourceRecord *rr)`
  - `dns_trust_anchor_remove_revoked` (function, line 612) `static int dns_trust_anchor_remove_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr)`
  - `dns_trust_anchor_check_revoked_one` (function, line 658) `static int dns_trust_anchor_check_revoked_one(DnsTrustAnchor *d, DnsResourceRecord *revoked_dnskey)`
  - `DNS_ANSWER_FOREACH` (function, line 673) `DNS_ANSWER_FOREACH(anchor, a)`
  - `DNS_ANSWER_FOREACH` (function, line 704) `DNS_ANSWER_FOREACH(anchor, a)`
  - `dns_trust_anchor_check_revoked` (function, line 724) `int dns_trust_anchor_check_revoked(DnsTrustAnchor *d, DnsResourceRecord *dnskey, DnsAnswer *rrs)`
  - `DNS_ANSWER_FOREACH` (function, line 749) `DNS_ANSWER_FOREACH(rrsig, rrs)`
  - `dns_trust_anchor_is_revoked` (function, line 780) `int dns_trust_anchor_is_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-trust-anchor.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-rr.h`, `src/systemd/sd-messages.h`

## src/resolve/resolved-dns-trust-anchor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsTrustAnchor` (struct, line 8)
  - `dns_trust_anchor_load` (function, line 14) `int dns_trust_anchor_load(DnsTrustAnchor *d);`
  - `dns_trust_anchor_flush` (function, line 15) `void dns_trust_anchor_flush(DnsTrustAnchor *d);`
  - `dns_trust_anchor_lookup_positive` (function, line 17) `int dns_trust_anchor_lookup_positive(DnsTrustAnchor *d, const DnsResourceKey* key, DnsAnswer **ret);`
  - `dns_trust_anchor_lookup_negative` (function, line 18) `int dns_trust_anchor_lookup_negative(DnsTrustAnchor *d, const char *name);`
  - `dns_trust_anchor_check_revoked` (function, line 20) `int dns_trust_anchor_check_revoked(DnsTrustAnchor *d, DnsResourceRecord *dnskey, DnsAnswer *rrs);`
  - `dns_trust_anchor_is_revoked` (function, line 21) `int dns_trust_anchor_is_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-manager.h`

## src/resolve/resolved-dns-zone.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_zone_item_probe_stop` (function, line 23) `void dns_zone_item_probe_stop(DnsZoneItem *i)`
  - `dns_zone_item_free` (function, line 37) `static DnsZoneItem* dns_zone_item_free(DnsZoneItem *i)`
  - `dns_zone_item_remove_and_free` (function, line 48) `static void dns_zone_item_remove_and_free(DnsZone *z, DnsZoneItem *i)`
  - `dns_zone_flush` (function, line 73) `void dns_zone_flush(DnsZone *z)`
  - `dns_zone_get` (function, line 88) `DnsZoneItem* dns_zone_get(DnsZone *z, DnsResourceRecord *rr)`
  - `dns_zone_remove_rr` (function, line 99) `void dns_zone_remove_rr(DnsZone *z, DnsResourceRecord *rr)`
  - `dns_zone_remove_rrs_by_key` (function, line 112) `int dns_zone_remove_rrs_by_key(DnsZone *z, DnsResourceKey *key)`
  - `dns_zone_init` (function, line 128) `static int dns_zone_init(DnsZone *z)`
  - `dns_zone_link_item` (function, line 144) `static int dns_zone_link_item(DnsZone *z, DnsZoneItem *i)`
  - `dns_zone_item_probe_start` (function, line 171) `static int dns_zone_item_probe_start(DnsZoneItem *i)`
  - `dns_zone_put` (function, line 222) `int dns_zone_put(DnsZone *z, DnsScope *s, DnsResourceRecord *rr, bool probe)`
  - `dns_zone_add_authenticated_answer` (function, line 288) `static int dns_zone_add_authenticated_answer(DnsAnswer *a, DnsZoneItem *i, int ifindex)`
  - `dns_zone_lookup` (function, line 306) `int dns_zone_lookup(DnsZone *z, DnsResourceKey *key, int ifindex, DnsAnswer **ret_answer, DnsAnsw...`
  - `LIST_FOREACH` (function, line 331) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 357) `LIST_FOREACH(by_key, j, first)`
  - `LIST_FOREACH` (function, line 367) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 398) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 428) `LIST_FOREACH(by_key, j, first)`
  - `LIST_FOREACH` (function, line 446) `LIST_FOREACH(by_name, j, first)`
  - `dns_zone_item_conflict` (function, line 492) `void dns_zone_item_conflict(DnsZoneItem *i)`
  - `dns_zone_item_notify` (function, line 512) `void dns_zone_item_notify(DnsZoneItem *i)`
  - `dns_zone_item_verify` (function, line 557) `static int dns_zone_item_verify(DnsZoneItem *i)`
  - `dns_zone_check_conflicts` (function, line 578) `int dns_zone_check_conflicts(DnsZone *zone, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 605) `LIST_FOREACH(by_name, i, first)`
  - `dns_zone_verify_conflicts` (function, line 616) `int dns_zone_verify_conflicts(DnsZone *zone, DnsResourceKey *key)`
  - `LIST_FOREACH` (function, line 629) `LIST_FOREACH(by_name, i, first)`
  - `dns_zone_verify_all` (function, line 637) `void dns_zone_verify_all(DnsZone *zone)`
  - `dns_zone_dump` (function, line 647) `void dns_zone_dump(DnsZone *zone, FILE *f)`
  - `HASHMAP_FOREACH` (function, line 656) `HASHMAP_FOREACH(i, zone->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_zone_is_empty` (function, line 672) `bool dns_zone_is_empty(DnsZone *zone)`
  - `dns_zone_contains_name` (function, line 679) `bool dns_zone_contains_name(DnsZone *z, const char *name)`
  - `LIST_FOREACH` (function, line 686) `LIST_FOREACH(by_name, i, first)`
  - `DNS_RESOURCE_KEY_CONST` (function, line 182) `&DNS_RESOURCE_KEY_CONST(i->rr->key->class, DNS_TYPE_ANY, dns_resource_key_name(i->rr->key)), SD_RESOLVED_NO_CACHE|SD_RESOLVED_NO_ZONE);`
  - `ZONE_MAX` (macro, line 21) `#define ZONE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`

## src/resolve/resolved-dns-zone.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsZone` (struct, line 7)
  - `DnsZoneItem` (struct, line 25)
  - `DnsZoneItemState` (enum, line 18)
  - `dns_zone_flush` (function, line 41) `void dns_zone_flush(DnsZone *z);`
  - `dns_zone_put` (function, line 43) `int dns_zone_put(DnsZone *z, DnsScope *s, DnsResourceRecord *rr, bool probe);`
  - `dns_zone_get` (function, line 44) `DnsZoneItem* dns_zone_get(DnsZone *z, DnsResourceRecord *rr);`
  - `dns_zone_remove_rr` (function, line 45) `void dns_zone_remove_rr(DnsZone *z, DnsResourceRecord *rr);`
  - `dns_zone_remove_rrs_by_key` (function, line 46) `int dns_zone_remove_rrs_by_key(DnsZone *z, DnsResourceKey *key);`
  - `dns_zone_lookup` (function, line 48) `int dns_zone_lookup(DnsZone *z, DnsResourceKey *key, int ifindex, DnsAnswer **answer, DnsAnswer **soa, bool *tentative);`
  - `dns_zone_item_conflict` (function, line 50) `void dns_zone_item_conflict(DnsZoneItem *i);`
  - `dns_zone_item_notify` (function, line 51) `void dns_zone_item_notify(DnsZoneItem *i);`
  - `dns_zone_check_conflicts` (function, line 53) `int dns_zone_check_conflicts(DnsZone *zone, DnsResourceRecord *rr);`
  - `dns_zone_verify_conflicts` (function, line 54) `int dns_zone_verify_conflicts(DnsZone *zone, DnsResourceKey *key);`
  - `dns_zone_verify_all` (function, line 56) `void dns_zone_verify_all(DnsZone *zone);`
  - `dns_zone_item_probe_stop` (function, line 58) `void dns_zone_item_probe_stop(DnsZoneItem *i);`
  - `dns_zone_dump` (function, line 60) `void dns_zone_dump(DnsZone *zone, FILE *f);`
  - `dns_zone_is_empty` (function, line 61) `bool dns_zone_is_empty(DnsZone *zone);`
  - `dns_zone_contains_name` (function, line 62) `bool dns_zone_contains_name(DnsZone *z, const char *name);`
  - `LLMNR_DEFAULT_TTL` (macro, line 13) `#define LLMNR_DEFAULT_TTL`
  - `MDNS_DEFAULT_TTL` (macro, line 16) `#define MDNS_DEFAULT_TTL`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/test-dns-zone.c`

## src/resolve/resolved-dnssd-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_dnssd_method_unregister` (function, line 17) `int bus_dnssd_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 40) `HASHMAP_FOREACH(l, m->links)`
  - `dnssd_object_find` (function, line 73) `static int dnssd_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata...`
  - `dnssd_node_enumerator` (function, line 96) `static int dnssd_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd...`
  - `HASHMAP_FOREACH` (function, line 111) `HASHMAP_FOREACH(service, m->dnssd_registered_services)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dnssd-bus.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dnssd-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_dnssd_method_unregister` (function, line 9) `int bus_dnssd_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `dnssd_object` (variable, line 7) `extern const BusObjectImplementation dnssd_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dnssd-bus.c`

## src/resolve/resolved-dnssd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dnssd_txtdata_free` (function, line 26) `DnssdTxtData *dnssd_txtdata_free(DnssdTxtData *txt_data)`
  - `dnssd_txtdata_free_all` (function, line 36) `DnssdTxtData *dnssd_txtdata_free_all(DnssdTxtData *txt_data)`
  - `dnssd_registered_service_free` (function, line 49) `DnssdRegisteredService *dnssd_registered_service_free(DnssdRegisteredService *service)`
  - `dnssd_registered_service_clear_on_reload` (function, line 71) `void dnssd_registered_service_clear_on_reload(Hashmap *services)`
  - `HASHMAP_FOREACH` (function, line 74) `HASHMAP_FOREACH(service, services)
                if (service->config_source == RESOLVE_CONFIG_S...`
  - `dnssd_id_from_path` (function, line 81) `static int dnssd_id_from_path(const char *path, char **ret_id)`
  - `dnssd_registered_service_load` (function, line 102) `static int dnssd_registered_service_load(Manager *manager, const char *path)`
  - `specifier_dnssd_hostname` (function, line 176) `static int specifier_dnssd_hostname(char specifier, const void *data, const char *root, const voi...`
  - `dnssd_render_instance_name` (function, line 184) `int dnssd_render_instance_name(Manager *m, DnssdRegisteredService *s, char **ret)`
  - `dnssd_load` (function, line 219) `int dnssd_load(Manager *manager)`
  - `STRV_FOREACH_BACKWARDS` (function, line 232) `STRV_FOREACH_BACKWARDS(f, files)`
  - `dnssd_update_rrs` (function, line 241) `int dnssd_update_rrs(DnssdRegisteredService *s)`
  - `LIST_FOREACH` (function, line 274) `LIST_FOREACH(items, txt_data, s->txt_data_items)`
  - `dnssd_txt_item_new_from_string` (function, line 331) `int dnssd_txt_item_new_from_string(const char *key, const char *value, DnsTxtItem **ret_item)`
  - `dnssd_txt_item_new_from_data` (function, line 356) `int dnssd_txt_item_new_from_data(const char *key, const void *data, const size_t size, DnsTxtItem...`
  - `dnssd_signal_conflict` (function, line 381) `int dnssd_signal_conflict(Manager *manager, const char *name)`
  - `HASHMAP_FOREACH` (function, line 388) `HASHMAP_FOREACH(s, manager->dnssd_registered_services)`
  - `config_parse_dnssd_name` (function, line 416) `int config_parse_dnssd_name(
                const char *unit,
                const char *filena...`
  - `config_parse_dnssd_type` (function, line 470) `int config_parse_dnssd_type(
                const char *unit,
                const char *filena...`
  - `config_parse_dnssd_subtype` (function, line 506) `int config_parse_dnssd_subtype(
                const char *unit,
                const char *fil...`
  - `config_parse_dnssd_txt` (function, line 537) `int config_parse_dnssd_txt(
                const char *unit,
                const char *filenam...`
  - `DNSSD_SERVICE_DIRS` (macro, line 24) `#define DNSSD_SERVICE_DIRS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/dns-rr.h`, `src/shared/specifier.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dnssd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnssdTxtData` (struct, line 14)
  - `DnssdRegisteredService` (struct, line 22)
  - `dnssd_registered_service_free` (function, line 49) `DnssdRegisteredService *dnssd_registered_service_free(DnssdRegisteredService *service);`
  - `dnssd_txtdata_free` (function, line 50) `DnssdTxtData *dnssd_txtdata_free(DnssdTxtData *txt_data);`
  - `dnssd_txtdata_free_all` (function, line 51) `DnssdTxtData *dnssd_txtdata_free_all(DnssdTxtData *txt_data);`
  - `dnssd_registered_service_clear_on_reload` (function, line 52) `void dnssd_registered_service_clear_on_reload(Hashmap *services);`
  - `dnssd_render_instance_name` (function, line 57) `int dnssd_render_instance_name(Manager *m, DnssdRegisteredService *s, char **ret);`
  - `dnssd_load` (function, line 58) `int dnssd_load(Manager *manager);`
  - `dnssd_txt_item_new_from_string` (function, line 59) `int dnssd_txt_item_new_from_string(const char *key, const char *value, DnsTxtItem **ret_item);`
  - `dnssd_txt_item_new_from_data` (function, line 60) `int dnssd_txt_item_new_from_data(const char *key, const void *data, size_t size, DnsTxtItem **ret_item);`
  - `dnssd_update_rrs` (function, line 61) `int dnssd_update_rrs(DnssdRegisteredService *s);`
  - `dnssd_signal_conflict` (function, line 62) `int dnssd_signal_conflict(Manager *manager, const char *name);`
  - `resolved_dnssd_gperf_lookup` (function, line 64) `const struct ConfigPerfItem* resolved_dnssd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-dnstls.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dnstls_error_string` (function, line 19) `static char *dnstls_error_string(int ssl_error, char *buf, size_t count)`
  - `dnstls_error_string` (function, line 30) `dnstls_error_string((error), (char[DNSTLS_ERROR_BUFSIZE])`
  - `dnstls_flush_write_buffer` (function, line 32) `static int dnstls_flush_write_buffer(DnsStream *stream)`
  - `dnstls_stream_connect_tls` (function, line 66) `int dnstls_stream_connect_tls(DnsStream *stream, DnsServer *server)`
  - `dnstls_stream_free` (function, line 141) `void dnstls_stream_free(DnsStream *stream)`
  - `dnstls_stream_on_io` (function, line 149) `int dnstls_stream_on_io(DnsStream *stream, uint32_t revents)`
  - `dnstls_stream_shutdown` (function, line 227) `int dnstls_stream_shutdown(DnsStream *stream, int error)`
  - `dnstls_stream_write` (function, line 290) `static ssize_t dnstls_stream_write(DnsStream *stream, const char *buf, size_t count)`
  - `dnstls_stream_writev` (function, line 319) `ssize_t dnstls_stream_writev(DnsStream *stream, const struct iovec *iov, size_t iovcnt)`
  - `dnstls_stream_read` (function, line 342) `ssize_t dnstls_stream_read(DnsStream *stream, void *buf, size_t count)`
  - `dnstls_server_free` (function, line 385) `void dnstls_server_free(DnsServer *server)`
  - `dnstls_manager_init` (function, line 392) `int dnstls_manager_init(Manager *manager)`
  - `dnstls_manager_free` (function, line 419) `void dnstls_manager_free(Manager *manager)`
  - `renegotiate` (function, line 357) `* OpenSSL needs to renegotiate (so we want to get an EPOLLIN event), or * There is no more application data is available, so we can just return And apparently there's no nice way to distinguish betwee`
  - `DNSTLS_ERROR_BUFSIZE` (macro, line 28) `#define DNSTLS_ERROR_BUFSIZE`
  - `DNSTLS_ERROR_STRING` (macro, line 29) `#define DNSTLS_ERROR_STRING(error)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-manager.h`, `src/shared/openssl-util.h`

## src/resolve/resolved-dnstls.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsTlsManagerData` (struct, line 14)
  - `DnsTlsServerData` (struct, line 18)
  - `DnsTlsStreamData` (struct, line 22)
  - `handshake` (type_alias, line 21) `typedef struct DnsTlsStreamData { int handshake;`
  - `dnstls_stream_connect_tls` (function, line 32) `int dnstls_stream_connect_tls(DnsStream *stream, DnsServer *server);`
  - `dnstls_stream_free` (function, line 33) `void dnstls_stream_free(DnsStream *stream);`
  - `dnstls_stream_on_io` (function, line 34) `int dnstls_stream_on_io(DnsStream *stream, uint32_t revents);`
  - `dnstls_stream_shutdown` (function, line 35) `int dnstls_stream_shutdown(DnsStream *stream, int error);`
  - `dnstls_stream_writev` (function, line 36) `ssize_t dnstls_stream_writev(DnsStream *stream, const struct iovec *iov, size_t iovcnt);`
  - `dnstls_stream_read` (function, line 37) `ssize_t dnstls_stream_read(DnsStream *stream, void *buf, size_t count);`
  - `dnstls_server_free` (function, line 39) `void dnstls_server_free(DnsServer *server);`
  - `dnstls_manager_init` (function, line 41) `int dnstls_manager_init(Manager *manager);`
  - `dnstls_manager_free` (function, line 42) `void dnstls_manager_free(Manager *manager);`
  - `DNSTLS_STREAM_CLOSED` (macro, line 30) `#define DNSTLS_STREAM_CLOSED`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-etc-hosts.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `etc_hosts_item_by_address_free` (function, line 27) `static EtcHostsItemByAddress *etc_hosts_item_by_address_free(EtcHostsItemByAddress *item)`
  - `etc_hosts_item_by_name_free` (function, line 45) `static EtcHostsItemByName *etc_hosts_item_by_name_free(EtcHostsItemByName *item)`
  - `etc_hosts_clear` (function, line 64) `void etc_hosts_clear(EtcHosts *hosts)`
  - `manager_etc_hosts_flush` (function, line 72) `void manager_etc_hosts_flush(Manager *m)`
  - `parse_line` (function, line 78) `static int parse_line(EtcHosts *hosts, unsigned nr, const char *line)`
  - `strip_localhost` (function, line 219) `static void strip_localhost(EtcHosts *hosts)`
  - `FOREACH_ELEMENT` (function, line 245) `FOREACH_ELEMENT(local_in_addr, local_in_addrs)`
  - `SET_FOREACH` (function, line 256) `SET_FOREACH(name, item->names)
                        if (!is_localhost(name))`
  - `SET_FOREACH` (function, line 268) `SET_FOREACH(name, item->names)`
  - `SET_FOREACH` (function, line 278) `SET_FOREACH(a, n->addresses)
                                if (!in_addr_is_localhost(a->family,...`
  - `etc_hosts_parse` (function, line 299) `int etc_hosts_parse(EtcHosts *hosts, FILE *f)`
  - `manager_etc_hosts_read` (function, line 338) `static int manager_etc_hosts_read(Manager *m)`
  - `answer_add_ptr` (function, line 391) `static int answer_add_ptr(DnsAnswer *answer, DnsResourceKey *key, const char *name)`
  - `answer_add_cname` (function, line 405) `static int answer_add_cname(DnsAnswer *answer, const char *name, const char *cname)`
  - `answer_add_addr` (function, line 419) `static int answer_add_addr(DnsAnswer *answer, const char *name, const struct in_addr_data *a)`
  - `etc_hosts_lookup_by_address` (function, line 430) `static int etc_hosts_lookup_by_address(
                EtcHosts *hosts,
                DnsQuest...`
  - `DNS_QUESTION_FOREACH` (function, line 454) `DNS_QUESTION_FOREACH(t, q)`
  - `SET_FOREACH` (function, line 482) `SET_FOREACH(n, item->names)`
  - `etc_hosts_lookup_by_name` (function, line 495) `static int etc_hosts_lookup_by_name(
                EtcHosts *hosts,
                DnsQuestion...`
  - `DNS_QUESTION_FOREACH` (function, line 524) `DNS_QUESTION_FOREACH(t, q)`
  - `SET_FOREACH` (function, line 545) `SET_FOREACH(a, item ? item->addresses : NULL)`
  - `manager_etc_hosts_lookup` (function, line 573) `int manager_etc_hosts_lookup(Manager *m, DnsQuestion *q, DnsAnswer **answer)`
  - `ETC_HOSTS_RECHECK_USEC` (macro, line 25) `#define ETC_HOSTS_RECHECK_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-etc-hosts.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EtcHosts` (struct, line 7)
  - `EtcHostsItemByAddress` (struct, line 13)
  - `EtcHostsItemByName` (struct, line 19)
  - `address` (type_alias, line 12) `typedef struct EtcHostsItemByAddress { struct in_addr_data address;`
  - `etc_hosts_parse` (function, line 24) `int etc_hosts_parse(EtcHosts *hosts, FILE *f);`
  - `etc_hosts_clear` (function, line 25) `void etc_hosts_clear(EtcHosts *hosts);`
  - `manager_etc_hosts_flush` (function, line 27) `void manager_etc_hosts_flush(Manager *m);`
  - `manager_etc_hosts_lookup` (function, line 28) `int manager_etc_hosts_lookup(Manager *m, DnsQuestion* q, DnsAnswer **answer);`
- Depends on: `src/basic/in-addr-util.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/fuzz-etc-hosts.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-manager.h`, `src/resolve/test-resolved-etc-hosts.c`

## src/resolve/resolved-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsAnswer` (type_alias, line 17) `typedef struct DnsAnswer DnsAnswer;`
  - `DnsDelegate` (type_alias, line 19) `typedef struct DnsDelegate DnsDelegate;`
  - `DnsPacket` (type_alias, line 20) `typedef struct DnsPacket DnsPacket;`
  - `DnsQuery` (type_alias, line 21) `typedef struct DnsQuery DnsQuery;`
  - `DnsQueryCandidate` (type_alias, line 22) `typedef struct DnsQueryCandidate DnsQueryCandidate;`
  - `DnsQuestion` (type_alias, line 23) `typedef struct DnsQuestion DnsQuestion;`
  - `DnsResourceKey` (type_alias, line 24) `typedef struct DnsResourceKey DnsResourceKey;`
  - `DnsResourceRecord` (type_alias, line 25) `typedef struct DnsResourceRecord DnsResourceRecord;`
  - `DnsScope` (type_alias, line 26) `typedef struct DnsScope DnsScope;`
  - `DnssdService` (type_alias, line 27) `typedef struct DnssdService DnssdService;`
  - `DnssdTxtData` (type_alias, line 28) `typedef struct DnssdTxtData DnssdTxtData;`
  - `DnsSearchDomain` (type_alias, line 29) `typedef struct DnsSearchDomain DnsSearchDomain;`
  - `DnsServer` (type_alias, line 30) `typedef struct DnsServer DnsServer;`
  - `DnsStream` (type_alias, line 31) `typedef struct DnsStream DnsStream;`
  - `DnsStubListenerExtra` (type_alias, line 32) `typedef struct DnsStubListenerExtra DnsStubListenerExtra;`
  - `DnsSvcParam` (type_alias, line 33) `typedef struct DnsSvcParam DnsSvcParam;`
  - `DnsTransaction` (type_alias, line 34) `typedef struct DnsTransaction DnsTransaction;`
  - `DnsTxtItem` (type_alias, line 35) `typedef struct DnsTxtItem DnsTxtItem;`
  - `DnsZoneItem` (type_alias, line 36) `typedef struct DnsZoneItem DnsZoneItem;`
  - `HookQuery` (type_alias, line 37) `typedef struct HookQuery HookQuery;`
  - `Link` (type_alias, line 38) `typedef struct Link Link;`
  - `LinkAddress` (type_alias, line 39) `typedef struct LinkAddress LinkAddress;`
  - `Manager` (type_alias, line 40) `typedef struct Manager Manager;`
  - `SocketGraveyard` (type_alias, line 41) `typedef struct SocketGraveyard SocketGraveyard;`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/resolve/resolved-bus.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-delegate-bus.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dns-trust-anchor.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd-bus.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-hook.h`, `src/resolve/resolved-link-bus.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-resolv-conf.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/resolved-static-records.h`, `src/resolve/resolved-varlink.h`

## src/resolve/resolved-hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Hook` (struct, line 27)
  - `HookQuery` (struct, line 452)
  - `HookQueryCandidate` (struct, line 471)
  - `QueryReplyParameters` (struct, line 595)
  - `n_ref` (type_alias, line 27) `typedef struct Hook { unsigned n_ref;`
  - `HookQuery` (type_alias, line 447) `typedef struct HookQuery HookQuery;`
  - `HookQueryCandidate` (type_alias, line 449) `typedef struct HookQueryCandidate HookQueryCandidate;`
  - `rcode` (type_alias, line 594) `typedef struct QueryReplyParameters { int rcode;`
  - `hook_free` (function, line 48) `static Hook* hook_free(Hook *h)`
  - `hook_unlink` (function, line 64) `static Hook *hook_unlink(Hook *h)`
  - `dispatch_filter_domains` (function, line 78) `static int dispatch_filter_domains(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 92) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `hook_reset_filter` (function, line 105) `static void hook_reset_filter(Hook *h)`
  - `on_filter_reply` (function, line 115) `static int on_filter_reply(
                sd_varlink *link,
                sd_json_variant *pa...`
  - `hook_varlink_connect` (function, line 181) `static int hook_varlink_connect(Hook *h, int64_t priority, sd_varlink **ret)`
  - `hook_acquire_filter` (function, line 216) `static int hook_acquire_filter(Hook *h)`
  - `hook_test_filter` (function, line 251) `static int hook_test_filter(Hook *h, DnsQuestion *question)`
  - `hook_compare` (function, line 287) `static int hook_compare(const Hook *a, const Hook *b)`
  - `hook_recycle_varlink` (function, line 294) `static void hook_recycle_varlink(Hook *h, sd_varlink *vl)`
  - `manager_gc_hooks` (function, line 318) `static void manager_gc_hooks(Manager *m, usec_t seen_usec)`
  - `HASHMAP_FOREACH` (function, line 322) `HASHMAP_FOREACH(h, m->hooks)`
  - `manager_hook_add` (function, line 336) `static int manager_hook_add(Manager *m, const char *p, usec_t seen_usec)`
  - `manager_hook_discover` (function, line 380) `static int manager_hook_discover(Manager *m)`
  - `hook_query_candidate_free` (function, line 478) `static HookQueryCandidate* hook_query_candidate_free(HookQueryCandidate *c)`
  - `hook_query_free` (function, line 493) `HookQuery* hook_query_free(HookQuery *hq)`
  - `hook_query_ready` (function, line 511) `static void hook_query_ready(HookQuery *hq)`
  - `LIST_FOREACH` (function, line 515) `LIST_FOREACH(candidates, c, hq->candidates)
                if (c->link)`
  - `dispatch_rcode` (function, line 531) `static int dispatch_rcode(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `dispatch_answer` (function, line 548) `static int dispatch_answer(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 564) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `query_reply_parameters_done` (function, line 600) `static void query_reply_parameters_done(QueryReplyParameters *p)`
  - `on_query_reply` (function, line 606) `static int on_query_reply(
                sd_varlink *link,
                sd_json_variant *par...`
  - `dns_questions_to_json` (function, line 683) `static int dns_questions_to_json(DnsQuestion *a, DnsQuestion *b, sd_json_variant **ret)`
  - `DNS_QUESTION_FOREACH` (function, line 694) `DNS_QUESTION_FOREACH(key, a)`
  - `DNS_QUESTION_FOREACH` (function, line 706) `DNS_QUESTION_FOREACH(key, b)`
  - `hook_query_add_candidate` (function, line 725) `static int hook_query_add_candidate(HookQuery *hq, Hook *h)`
  - `use_hooks` (function, line 791) `static bool use_hooks(void)`
  - `manager_hook_query` (function, line 809) `int manager_hook_query(
                Manager *m,
                DnsQuestion *question_idna,
 ...`
  - `HASHMAP_FOREACH` (function, line 833) `HASHMAP_FOREACH(h, m->hooks)`
  - `HOOK_IDLE_CONNECTIONS_MAX` (macro, line 24) `#define HOOK_IDLE_CONNECTIONS_MAX`
- Depends on: `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/iovec-util.h`, `src/basic/ratelimit.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-hook.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-domain.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/resolve/resolved-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_hook_query` (function, line 8) `int manager_hook_query(Manager *m, DnsQuestion *question_idna, DnsQuestion *question_utf8, HookCompleteCallback complete_cb, void *userdata, HookQuery **ret);`
  - `hook_query_free` (function, line 10) `HookQuery* hook_query_free(HookQuery *hq);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-hook.c`

## src/resolve/resolved-link-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dns_over_tls_mode` (function, line 39) `static int property_get_dns_over_tls_mode(
                sd_bus *bus,
                const cha...`
  - `property_get_dns_internal` (function, line 55) `static int property_get_dns_internal(
                sd_bus *bus,
                const char *pa...`
  - `LIST_FOREACH` (function, line 74) `LIST_FOREACH(servers, s, l->dns_servers)`
  - `property_get_dns` (function, line 83) `static int property_get_dns(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_dns_ex` (function, line 94) `static int property_get_dns_ex(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_current_dns_server_internal` (function, line 105) `static int property_get_current_dns_server_internal(
                sd_bus *bus,
               ...`
  - `property_get_current_dns_server` (function, line 125) `static int property_get_current_dns_server(
                sd_bus *bus,
                const ch...`
  - `property_get_current_dns_server_ex` (function, line 136) `static int property_get_current_dns_server_ex(
                sd_bus *bus,
                const...`
  - `property_get_domains` (function, line 147) `static int property_get_domains(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 165) `LIST_FOREACH(domains, d, l->search_domains)`
  - `property_get_scopes_mask` (function, line 174) `static int property_get_scopes_mask(
                sd_bus *bus,
                const char *pat...`
  - `verify_unmanaged_link` (function, line 197) `static int verify_unmanaged_link(Link *l, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_internal` (function, line 208) `static int bus_link_method_set_dns_servers_internal(sd_bus_message *message, void *userdata, sd_b...`
  - `bus_link_method_set_dns_servers` (function, line 300) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_ex` (function, line 304) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_domains` (function, line 308) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_default_route` (function, line 425) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_llmnr` (function, line 463) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_mdns` (function, line 515) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_over_tls` (function, line 567) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec` (function, line 617) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 667) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd...`
  - `STRV_FOREACH` (function, line 684) `STRV_FOREACH(i, ntas)`
  - `bus_link_method_revert` (function, line 727) `int bus_link_method_revert(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `link_object_find` (function, line 765) `static int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `link_bus_path` (function, line 792) `char* link_bus_path(const Link *link)`
  - `link_node_enumerator` (function, line 807) `static int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 821) `HASHMAP_FOREACH(link, m->links)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 33) `static BUS_DEFINE_PROPERTY_GET(property_get_dnssec_supported, "b", Link, link_dnssec_supported);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 34) `static BUS_DEFINE_PROPERTY_GET2(property_get_dnssec_mode, "s", Link, link_get_dnssec_mode, dnssec_mode_to_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link-bus.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/dns-domain.h`, `src/shared/log-link.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-link-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_bus_path` (function, line 8) `char* link_bus_path(const Link *link);`
  - `bus_link_method_set_dns_servers` (function, line 10) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_servers_ex` (function, line 11) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_domains` (function, line 12) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_default_route` (function, line 13) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_llmnr` (function, line 14) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_mdns` (function, line 15) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_over_tls` (function, line 16) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec` (function, line 17) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 18) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_revert` (function, line 19) `int bus_link_method_revert(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `link_object` (variable, line 6) `extern const BusObjectImplementation link_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-link-bus.c`

## src/resolve/resolved-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_new` (function, line 37) `int link_new(Manager *m, Link **ret, int ifindex)`
  - `link_flush_settings` (function, line 74) `void link_flush_settings(Link *l)`
  - `link_free` (function, line 89) `Link *link_free(Link *l)`
  - `link_allocate_scopes` (function, line 117) `void link_allocate_scopes(Link *l)`
  - `link_add_rrs` (function, line 197) `void link_add_rrs(Link *l, bool force_remove)`
  - `link_process_rtnl` (function, line 234) `int link_process_rtnl(Link *l, sd_netlink_message *m)`
  - `link_update_dns_server_one` (function, line 261) `static int link_update_dns_server_one(Link *l, const char *str)`
  - `link_update_dns_servers` (function, line 292) `static int link_update_dns_servers(Link *l)`
  - `STRV_FOREACH` (function, line 308) `STRV_FOREACH(nameserver, nameservers)`
  - `link_update_default_route` (function, line 325) `static int link_update_default_route(Link *l)`
  - `link_update_llmnr_support` (function, line 346) `static int link_update_llmnr_support(Link *l)`
  - `link_update_mdns_support` (function, line 368) `static int link_update_mdns_support(Link *l)`
  - `link_set_dns_over_tls_mode` (function, line 390) `void link_set_dns_over_tls_mode(Link *l, DnsOverTlsMode mode)`
  - `link_update_dns_over_tls_mode` (function, line 407) `static int link_update_dns_over_tls_mode(Link *l)`
  - `link_set_dnssec_mode` (function, line 429) `void link_set_dnssec_mode(Link *l, DnssecMode mode)`
  - `link_update_dnssec_mode` (function, line 449) `static int link_update_dnssec_mode(Link *l)`
  - `link_update_dnssec_negative_trust_anchors` (function, line 472) `static int link_update_dnssec_negative_trust_anchors(Link *l)`
  - `link_update_search_domain_one` (function, line 495) `static int link_update_search_domain_one(Link *l, const char *name, bool route_only)`
  - `link_update_search_domains` (function, line 517) `static int link_update_search_domains(Link *l)`
  - `STRV_FOREACH` (function, line 541) `STRV_FOREACH(i, sdomains)`
  - `STRV_FOREACH` (function, line 547) `STRV_FOREACH(i, rdomains)`
  - `link_is_managed` (function, line 561) `static int link_is_managed(Link *l)`
  - `link_enter_unmanaged` (function, line 576) `static void link_enter_unmanaged(Link *l)`
  - `link_read_settings` (function, line 586) `static void link_read_settings(Link *l)`
  - `link_update` (function, line 652) `int link_update(Link *l)`
  - `link_has_link_local_dns` (function, line 680) `static bool link_has_link_local_dns(Link *l, int family)`
  - `link_relevant` (function, line 692) `bool link_relevant(Link *l, int family, bool local_multicast)`
  - `link_find_address` (function, line 737) `LinkAddress *link_find_address(Link *l, int family, const union in_addr_union *in_addr)`
  - `link_set_dns_server` (function, line 753) `DnsServer* link_set_dns_server(Link *l, DnsServer *s)`
  - `link_get_dns_server` (function, line 772) `DnsServer *link_get_dns_server(Link *l)`
  - `link_next_dns_server` (function, line 781) `void link_next_dns_server(Link *l, DnsServer *if_current)`
  - `link_set_default_route` (function, line 805) `void link_set_default_route(Link *l, bool b)`
  - `link_get_dns_over_tls_mode` (function, line 819) `DnsOverTlsMode link_get_dns_over_tls_mode(Link *l)`
  - `link_get_dnssec_mode` (function, line 828) `DnssecMode link_get_dnssec_mode(Link *l)`
  - `link_dnssec_supported` (function, line 837) `bool link_dnssec_supported(Link *l)`
  - `link_get_llmnr_support` (function, line 852) `ResolveSupport link_get_llmnr_support(Link *link)`
  - `link_get_mdns_support` (function, line 861) `ResolveSupport link_get_mdns_support(Link *link)`
  - `link_get_default_route` (function, line 870) `bool link_get_default_route(Link *l)`
  - `link_address_new` (function, line 884) `int link_address_new(Link *l,
                LinkAddress **ret,
                int family,
    ...`
  - `link_address_free` (function, line 915) `LinkAddress *link_address_free(LinkAddress *a)`
  - `link_address_add_rrs` (function, line 962) `void link_address_add_rrs(LinkAddress *a, bool force_remove)`
  - `link_address_update_rtnl` (function, line 1190) `int link_address_update_rtnl(LinkAddress *a, sd_netlink_message *m)`
  - `link_address_relevant` (function, line 1209) `bool link_address_relevant(LinkAddress *a, bool allow_link_local)`
  - `link_needs_save` (function, line 1221) `static bool link_needs_save(Link *l)`
  - `link_save_user` (function, line 1248) `int link_save_user(Link *l)`
  - `LIST_FOREACH` (function, line 1295) `LIST_FOREACH(servers, server, l->dns_servers)`
  - `LIST_FOREACH` (function, line 1313) `LIST_FOREACH(domains, domain, l->search_domains)`
  - `SET_FOREACH` (function, line 1331) `SET_FOREACH(nta, l->dnssec_negative_trust_anchors)`
  - `link_load_user` (function, line 1361) `int link_load_user(Link *l)`
  - `link_remove_user` (function, line 1481) `void link_remove_user(Link *l)`
  - `link_negative_trust_anchor_lookup` (function, line 1488) `bool link_negative_trust_anchor_lookup(Link *l, const char *name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/uapi/linux/if.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/log-link.h`, `src/shared/netif-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/resolve/resolved-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LinkAddress` (struct, line 15)
  - `Link` (struct, line 34)
  - `link_new` (function, line 78) `int link_new(Manager *m, Link **ret, int ifindex);`
  - `link_free` (function, line 79) `Link *link_free(Link *l);`
  - `link_process_rtnl` (function, line 80) `int link_process_rtnl(Link *l, sd_netlink_message *m);`
  - `link_update` (function, line 81) `int link_update(Link *l);`
  - `link_relevant` (function, line 82) `bool link_relevant(Link *l, int family, bool local_multicast);`
  - `link_find_address` (function, line 83) `LinkAddress* link_find_address(Link *l, int family, const union in_addr_union *in_addr);`
  - `link_add_rrs` (function, line 84) `void link_add_rrs(Link *l, bool force_remove);`
  - `link_flush_settings` (function, line 86) `void link_flush_settings(Link *l);`
  - `link_set_dnssec_mode` (function, line 87) `void link_set_dnssec_mode(Link *l, DnssecMode mode);`
  - `link_set_dns_over_tls_mode` (function, line 88) `void link_set_dns_over_tls_mode(Link *l, DnsOverTlsMode mode);`
  - `link_allocate_scopes` (function, line 89) `void link_allocate_scopes(Link *l);`
  - `link_set_dns_server` (function, line 91) `DnsServer* link_set_dns_server(Link *l, DnsServer *s);`
  - `link_get_dns_server` (function, line 92) `DnsServer* link_get_dns_server(Link *l);`
  - `link_next_dns_server` (function, line 93) `void link_next_dns_server(Link *l, DnsServer *if_current);`
  - `link_set_default_route` (function, line 94) `void link_set_default_route(Link *l, bool b);`
  - `link_dnssec_supported` (function, line 97) `bool link_dnssec_supported(Link *l);`
  - `link_get_default_route` (function, line 104) `bool link_get_default_route(Link *l);`
  - `link_save_user` (function, line 106) `int link_save_user(Link *l);`
  - `link_load_user` (function, line 107) `int link_load_user(Link *l);`
  - `link_remove_user` (function, line 108) `void link_remove_user(Link *l);`
  - `link_address_new` (function, line 110) `int link_address_new(Link *l, LinkAddress **ret, int family, const union in_addr_union *in_addr, const union in_addr_union *in_addr_broadcast);`
  - `link_address_free` (function, line 115) `LinkAddress *link_address_free(LinkAddress *a);`
  - `link_address_update_rtnl` (function, line 116) `int link_address_update_rtnl(LinkAddress *a, sd_netlink_message *m);`
  - `link_address_relevant` (function, line 117) `bool link_address_relevant(LinkAddress *l, bool allow_link_local);`
  - `link_address_add_rrs` (function, line 118) `void link_address_add_rrs(LinkAddress *a, bool force_remove);`
  - `link_negative_trust_anchor_lookup` (function, line 120) `bool link_negative_trust_anchor_lookup(Link *l, const char *name);`
  - `LINK_SEARCH_DOMAINS_MAX` (macro, line 12) `#define LINK_SEARCH_DOMAINS_MAX`
  - `LINK_DNS_SERVERS_MAX` (macro, line 13) `#define LINK_DNS_SERVERS_MAX`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/libsystemd/sd-network/network-util.h`, `src/resolve/resolved-forward.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`, `src/resolve/test-resolved-link.c`

## src/resolve/resolved-llmnr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_llmnr_stop` (function, line 19) `void manager_llmnr_stop(Manager *m)`
  - `manager_llmnr_maybe_stop` (function, line 35) `void manager_llmnr_maybe_stop(Manager *m)`
  - `manager_llmnr_start` (function, line 48) `int manager_llmnr_start(Manager *m)`
  - `on_llmnr_packet` (function, line 92) `static int on_llmnr_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_llmnr_common_socket_options` (function, line 134) `static int set_llmnr_common_socket_options(int fd, int family)`
  - `set_llmnr_common_udp_socket_options` (function, line 148) `static int set_llmnr_common_udp_socket_options(int fd, int family)`
  - `manager_llmnr_ipv4_udp_fd` (function, line 159) `int manager_llmnr_ipv4_udp_fd(Manager *m)`
  - `manager_llmnr_ipv6_udp_fd` (function, line 229) `int manager_llmnr_ipv6_udp_fd(Manager *m)`
  - `on_llmnr_stream_packet` (function, line 299) `static int on_llmnr_stream_packet(DnsStream *s, DnsPacket *p)`
  - `on_llmnr_stream` (function, line 319) `static int on_llmnr_stream(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_llmnr_common_tcp_socket_options` (function, line 343) `static int set_llmnr_common_tcp_socket_options(int fd, int family)`
  - `manager_llmnr_ipv4_tcp_fd` (function, line 362) `int manager_llmnr_ipv4_tcp_fd(Manager *m)`
  - `manager_llmnr_ipv6_tcp_fd` (function, line 428) `int manager_llmnr_ipv6_tcp_fd(Manager *m)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-llmnr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_llmnr_ipv4_udp_fd` (function, line 8) `int manager_llmnr_ipv4_udp_fd(Manager *m);`
  - `manager_llmnr_ipv6_udp_fd` (function, line 9) `int manager_llmnr_ipv6_udp_fd(Manager *m);`
  - `manager_llmnr_ipv4_tcp_fd` (function, line 10) `int manager_llmnr_ipv4_tcp_fd(Manager *m);`
  - `manager_llmnr_ipv6_tcp_fd` (function, line 11) `int manager_llmnr_ipv6_tcp_fd(Manager *m);`
  - `manager_llmnr_stop` (function, line 13) `void manager_llmnr_stop(Manager *m);`
  - `manager_llmnr_maybe_stop` (function, line 14) `void manager_llmnr_maybe_stop(Manager *m);`
  - `manager_llmnr_start` (function, line 15) `int manager_llmnr_start(Manager *m);`
  - `LLMNR_PORT` (macro, line 6) `#define LLMNR_PORT`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_process_link` (function, line 63) `static int manager_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_process_address` (function, line 135) `static int manager_process_address(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_process_route` (function, line 221) `static int manager_process_route(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_rtnl_listen` (function, line 253) `static int manager_rtnl_listen(Manager *m)`
  - `on_network_event` (function, line 328) `static int on_network_event(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 335) `HASHMAP_FOREACH(l, m->links)`
  - `manager_network_monitor_listen` (function, line 351) `static int manager_network_monitor_listen(Manager *m)`
  - `on_clock_change` (function, line 383) `static int on_clock_change(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `manager_clock_change_listen` (function, line 401) `static int manager_clock_change_listen(Manager *m)`
  - `determine_hostnames` (function, line 415) `static int determine_hostnames(char **full_hostname, char **llmnr_hostname, char **mdns_hostname)`
  - `fallback_hostname` (function, line 437) `static char* fallback_hostname(void)`
  - `make_fallback_hostnames` (function, line 453) `static int make_fallback_hostnames(char **full_hostname, char **llmnr_hostname, char **mdns_hostn...`
  - `on_hostname_change` (function, line 488) `static int on_hostname_change(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_watch_hostname` (function, line 518) `static int manager_watch_hostname(Manager *m)`
  - `manager_sigusr1` (function, line 555) `static int manager_sigusr1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_sigusr2` (function, line 586) `static int manager_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_sigrtmin1` (function, line 597) `static int manager_sigrtmin1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_memory_pressure` (function, line 607) `static int manager_memory_pressure(sd_event_source *s, void *userdata)`
  - `manager_memory_pressure_listen` (function, line 618) `static int manager_memory_pressure_listen(Manager *m)`
  - `manager_set_defaults` (function, line 631) `static void manager_set_defaults(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 649) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_new` (function, line 714) `int manager_new(Manager **ret)`
  - `manager_start` (function, line 826) `int manager_start(Manager *m)`
  - `manager_free` (function, line 842) `Manager* manager_free(Manager *m)`
  - `manager_recv` (function, line 936) `int manager_recv(Manager *m, int fd, DnsProtocol protocol, DnsPacket **ret)`
  - `CMSG_FOREACH` (function, line 991) `CMSG_FOREACH(cmsg, &mh)`
  - `sendmsg_loop` (function, line 1065) `int sendmsg_loop(int fd, struct msghdr *mh, int flags)`
  - `write_loop` (function, line 1092) `static int write_loop(int fd, void *message, size_t length)`
  - `manager_write` (function, line 1119) `int manager_write(Manager *m, int fd, DnsPacket *p)`
  - `manager_ipv4_send` (function, line 1135) `static int manager_ipv4_send(
                Manager *m,
                int fd,
               ...`
  - `manager_ipv6_send` (function, line 1190) `static int manager_ipv6_send(
                Manager *m,
                int fd,
               ...`
  - `dns_question_to_json` (function, line 1246) `static int dns_question_to_json(DnsQuestion *q, sd_json_variant **ret)`
  - `DNS_QUESTION_FOREACH` (function, line 1253) `DNS_QUESTION_FOREACH(key, q)`
  - `manager_monitor_send` (function, line 1269) `int manager_monitor_send(Manager *m, DnsQuery *q)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 1306) `DNS_ANSWER_FOREACH_ITEM(rri, q->answer)`
  - `manager_send` (function, line 1356) `int manager_send(
                Manager *m,
                int fd,
                int ifindex...`
  - `manager_find_mtu` (function, line 1390) `uint32_t manager_find_mtu(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1397) `HASHMAP_FOREACH(l, m->links)`
  - `manager_find_ifindex` (function, line 1418) `int manager_find_ifindex(Manager *m, int family, const union in_addr_union *in_addr)`
  - `manager_refresh_rrs` (function, line 1436) `void manager_refresh_rrs(Manager *m)`
  - `manager_next_random_name` (function, line 1459) `static int manager_next_random_name(const char *old, char **ret_new)`
  - `manager_next_hostname` (function, line 1495) `int manager_next_hostname(Manager *m)`
  - `manager_find_link_address` (function, line 1520) `LinkAddress* manager_find_link_address(Manager *m, int family, const union in_addr_union *in_addr)`
  - `HASHMAP_FOREACH` (function, line 1531) `HASHMAP_FOREACH(l, m->links)`
  - `manager_packet_from_local_address` (function, line 1542) `bool manager_packet_from_local_address(Manager *m, DnsPacket *p)`
  - `manager_packet_from_our_transaction` (function, line 1551) `bool manager_packet_from_our_transaction(Manager *m, DnsPacket *p)`
  - `manager_find_scope_from_protocol` (function, line 1567) `DnsScope* manager_find_scope_from_protocol(Manager *m, int ifindex, DnsProtocol protocol, int fam...`
  - `manager_verify_all` (function, line 1600) `void manager_verify_all(Manager *m)`
  - `manager_is_own_hostname` (function, line 1607) `int manager_is_own_hostname(Manager *m, const char *name)`
  - `manager_compile_dns_servers` (function, line 1631) `int manager_compile_dns_servers(Manager *m, OrderedSet **servers)`
  - `LIST_FOREACH` (function, line 1643) `LIST_FOREACH(servers, s, m->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1652) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, s, l->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1663) `HASHMAP_FOREACH(d, m->delegates)
                LIST_FOREACH(servers, s, d->dns_servers)`
  - `LIST_FOREACH` (function, line 1674) `LIST_FOREACH(servers, s, m->fallback_dns_servers)`
  - `manager_compile_search_domains` (function, line 1691) `int manager_compile_search_domains(Manager *m, OrderedSet **domains, int filter_route)`
  - `LIST_FOREACH` (function, line 1701) `LIST_FOREACH(domains, d, m->search_domains)`
  - `HASHMAP_FOREACH` (function, line 1715) `HASHMAP_FOREACH(delegate, m->delegates)
                LIST_FOREACH(domains, d, delegate->search...`
  - `HASHMAP_FOREACH` (function, line 1730) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(domains, d, l->search_domains)`
  - `manager_get_dnssec_mode` (function, line 1747) `DnssecMode manager_get_dnssec_mode(Manager *m)`
  - `manager_dnssec_supported` (function, line 1756) `bool manager_dnssec_supported(Manager *m)`
  - `manager_get_dns_over_tls_mode` (function, line 1776) `DnsOverTlsMode manager_get_dns_over_tls_mode(Manager *m)`
  - `manager_dnssec_verdict` (function, line 1785) `void manager_dnssec_verdict(Manager *m, DnssecVerdict verdict, const DnsResourceKey *key)`
  - `manager_routable` (function, line 1801) `bool manager_routable(Manager *m)`
  - `manager_flush_caches` (function, line 1815) `void manager_flush_caches(Manager *m, int log_level)`
  - `manager_reset_server_features` (function, line 1827) `void manager_reset_server_features(Manager *m)`
  - `manager_cleanup_saved_user` (function, line 1843) `void manager_cleanup_saved_user(Manager *m)`
  - `FOREACH_DIRENT_ALL` (function, line 1861) `FOREACH_DIRENT_ALL(de, d, log_error_errno(errno, "Failed to read interface directory: %m"))`
  - `manager_next_dnssd_names` (function, line 1890) `bool manager_next_dnssd_names(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1897) `HASHMAP_FOREACH(s, m->dnssd_registered_services)`
  - `manager_server_is_stub` (function, line 1922) `bool manager_server_is_stub(Manager *m, DnsServer *s)`
  - `socket_disable_pmtud` (function, line 1946) `int socket_disable_pmtud(int fd, int af)`
  - `dns_manager_dump_statistics_json` (function, line 2006) `int dns_manager_dump_statistics_json(Manager *m, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2012) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `dns_manager_reset_statistics` (function, line 2040) `void dns_manager_reset_statistics(Manager *m)`
  - `dns_configuration_json_append` (function, line 2055) `static int dns_configuration_json_append(
                const char *ifname,
                int...`
  - `SET_FOREACH` (function, line 2090) `SET_FOREACH(scope, dns_scopes)`
  - `LIST_FOREACH` (function, line 2102) `LIST_FOREACH(servers, s, dns_servers)`
  - `LIST_FOREACH` (function, line 2114) `LIST_FOREACH(domains, d, search_domains)`
  - `LIST_FOREACH` (function, line 2126) `LIST_FOREACH(servers, s, fallback_dns_servers)`
  - `global_dns_configuration_json_append` (function, line 2160) `static int global_dns_configuration_json_append(Manager *m, sd_json_variant **configuration)`
  - `link_dns_configuration_json_append` (function, line 2191) `static int link_dns_configuration_json_append(Link *l, sd_json_variant **configuration)`
  - `delegate_dns_configuration_json_append` (function, line 2248) `static int delegate_dns_configuration_json_append(DnsDelegate *d, sd_json_variant **configuration)`
  - `manager_dump_dns_configuration_json` (function, line 2279) `int manager_dump_dns_configuration_json(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 2294) `HASHMAP_FOREACH(l, m->links)`
  - `HASHMAP_FOREACH` (function, line 2301) `HASHMAP_FOREACH(d, m->delegates)`
  - `manager_send_dns_configuration_changed` (function, line 2310) `int manager_send_dns_configuration_changed(Manager *m, Link *l, bool reset)`
  - `manager_start_dns_configuration_monitor` (function, line 2342) `int manager_start_dns_configuration_monitor(Manager *m)`
  - `manager_stop_dns_configuration_monitor` (function, line 2371) `void manager_stop_dns_configuration_monitor(Manager *m)`
  - `link_update` (function, line 125) `* link_update(). Just reset the global DNS servers. */ (void) manager_send_dns_configuration_changed(m, NULL, /* reset= */ true);`
  - `link_allocate_scopes` (function, line 690) `* link_allocate_scopes() in on_network_event() re-creates them. */ HASHMAP_FOREACH(l, m->links) l->unicast_scope = dns_scope_free(l->unicast_scope);`
  - `changes` (function, line 695) `* into account any changes (e.g.: enable/disable DNSSEC). */ r = on_network_event(/* source= */ NULL, -EBADF, /* revents= */ 0, m);`
  - `IPv6` (function, line 1479) `* on IPv6 (or vice versa), and pick the same hostname * replacement hostname, ad infinitum. We still want the * numbers to go up monotonically, hence we just add a random * value 1..10 */ random_bytes`
  - `possible` (function, line 1974) `* * There are multiple conflicting goals: we want to allow the largest datagrams possible (for * efficiency reasons), but not have fragmentation (for security reasons), nor use PMTUD (for * security r`
  - `SEND_TIMEOUT_USEC` (macro, line 61) `#define SEND_TIMEOUT_USEC`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memstream-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-resolv-conf.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/resolved-static-records.h`, `src/resolve/resolved-util.h`, `src/resolve/resolved-varlink.h`, `src/shared/daemon-util.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/resolve/resolved-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 20)
  - `manager_find_scope` (function, line 200) `static inline DnsScope* manager_find_scope(Manager *m, DnsPacket *p)`
  - `manager_new` (function, line 175) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 176) `Manager* manager_free(Manager *m);`
  - `manager_start` (function, line 178) `int manager_start(Manager *m);`
  - `manager_find_mtu` (function, line 180) `uint32_t manager_find_mtu(Manager *m);`
  - `manager_monitor_send` (function, line 182) `int manager_monitor_send(Manager *m, DnsQuery *q);`
  - `sendmsg_loop` (function, line 184) `int sendmsg_loop(int fd, struct msghdr *mh, int flags);`
  - `manager_write` (function, line 185) `int manager_write(Manager *m, int fd, DnsPacket *p);`
  - `manager_send` (function, line 186) `int manager_send(Manager *m, int fd, int ifindex, int family, const union in_addr_union *destination, uint16_t port, const union in_addr_union *source, DnsPacket *p);`
  - `manager_recv` (function, line 187) `int manager_recv(Manager *m, int fd, DnsProtocol protocol, DnsPacket **ret);`
  - `manager_find_ifindex` (function, line 189) `int manager_find_ifindex(Manager *m, int family, const union in_addr_union *in_addr);`
  - `manager_find_link_address` (function, line 190) `LinkAddress* manager_find_link_address(Manager *m, int family, const union in_addr_union *in_addr);`
  - `manager_refresh_rrs` (function, line 192) `void manager_refresh_rrs(Manager *m);`
  - `manager_next_hostname` (function, line 193) `int manager_next_hostname(Manager *m);`
  - `manager_packet_from_local_address` (function, line 195) `bool manager_packet_from_local_address(Manager *m, DnsPacket *p);`
  - `manager_packet_from_our_transaction` (function, line 196) `bool manager_packet_from_our_transaction(Manager *m, DnsPacket *p);`
  - `manager_find_scope_from_protocol` (function, line 198) `DnsScope* manager_find_scope_from_protocol(Manager *m, int ifindex, DnsProtocol protocol, int family);`
  - `manager_verify_all` (function, line 206) `void manager_verify_all(Manager *m);`
  - `manager_is_own_hostname` (function, line 213) `int manager_is_own_hostname(Manager *m, const char *name);`
  - `manager_compile_dns_servers` (function, line 215) `int manager_compile_dns_servers(Manager *m, OrderedSet **servers);`
  - `manager_compile_search_domains` (function, line 216) `int manager_compile_search_domains(Manager *m, OrderedSet **domains, int filter_route);`
  - `manager_dnssec_supported` (function, line 219) `bool manager_dnssec_supported(Manager *m);`
  - `manager_dnssec_verdict` (function, line 223) `void manager_dnssec_verdict(Manager *m, DnssecVerdict verdict, const DnsResourceKey *key);`
  - `manager_routable` (function, line 225) `bool manager_routable(Manager *m);`
  - `manager_flush_caches` (function, line 227) `void manager_flush_caches(Manager *m, int log_level);`
  - `manager_reset_server_features` (function, line 228) `void manager_reset_server_features(Manager *m);`
  - `manager_cleanup_saved_user` (function, line 230) `void manager_cleanup_saved_user(Manager *m);`
  - `manager_next_dnssd_names` (function, line 232) `bool manager_next_dnssd_names(Manager *m);`
  - `manager_server_is_stub` (function, line 234) `bool manager_server_is_stub(Manager *m, DnsServer *s);`
  - `socket_disable_pmtud` (function, line 236) `int socket_disable_pmtud(int fd, int af);`
  - `dns_manager_dump_statistics_json` (function, line 238) `int dns_manager_dump_statistics_json(Manager *m, sd_json_variant **ret);`
  - `dns_manager_reset_statistics` (function, line 240) `void dns_manager_reset_statistics(Manager *m);`
  - `manager_dump_dns_configuration_json` (function, line 242) `int manager_dump_dns_configuration_json(Manager *m, sd_json_variant **ret);`
  - `manager_send_dns_configuration_changed` (function, line 243) `int manager_send_dns_configuration_changed(Manager *m, Link *l, bool reset);`
  - `manager_start_dns_configuration_monitor` (function, line 245) `int manager_start_dns_configuration_monitor(Manager *m);`
  - `manager_stop_dns_configuration_monitor` (function, line 246) `void manager_stop_dns_configuration_monitor(Manager *m);`
  - `MANAGER_SEARCH_DOMAINS_MAX` (macro, line 17) `#define MANAGER_SEARCH_DOMAINS_MAX`
  - `MANAGER_DNS_SERVERS_MAX` (macro, line 18) `#define MANAGER_DNS_SERVERS_MAX`
  - `EXTRA_CMSG_SPACE` (macro, line 211) `#define EXTRA_CMSG_SPACE`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-trust-anchor.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-forward.h`, `src/shared/common-signal.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-socket-graveyard.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-varlink.c`, `src/resolve/resolved.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`, `src/resolve/test-dns-synthesize.c`, `src/resolve/test-dns-zone.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-link.c`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-mdns.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_mdns_stop` (function, line 25) `void manager_mdns_stop(Manager *m)`
  - `manager_mdns_maybe_stop` (function, line 35) `void manager_mdns_maybe_stop(Manager *m)`
  - `manager_mdns_start` (function, line 48) `int manager_mdns_start(Manager *m)`
  - `mdns_rr_compare` (function, line 80) `static int mdns_rr_compare(DnsResourceRecord * const *a, DnsResourceRecord * const *b)`
  - `proposed_rrs_cmp` (function, line 117) `static int proposed_rrs_cmp(DnsResourceRecord **x, unsigned x_size, DnsResourceRecord **y, unsign...`
  - `mdns_packet_extract_matching_rrs` (function, line 131) `static int mdns_packet_extract_matching_rrs(DnsPacket *p, DnsResourceKey *key, DnsResourceRecord ...`
  - `DNS_ANSWER_FOREACH` (function, line 143) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 164) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `mdns_do_tiebreak` (function, line 183) `static int mdns_do_tiebreak(DnsResourceKey *key, DnsAnswer *answer, DnsPacket *p)`
  - `mdns_should_reply_using_unicast` (function, line 209) `static bool mdns_should_reply_using_unicast(DnsPacket *p)`
  - `sender_on_local_subnet` (function, line 238) `static bool sender_on_local_subnet(DnsScope *s, DnsPacket *p)`
  - `LIST_FOREACH` (function, line 246) `LIST_FOREACH(addresses, a, s->link->addresses)`
  - `mdns_scope_process_query` (function, line 262) `static int mdns_scope_process_query(DnsScope *s, DnsPacket *p)`
  - `DNS_QUESTION_FOREACH` (function, line 292) `DNS_QUESTION_FOREACH(key, p->question)`
  - `DNS_ANSWER_FOREACH` (function, line 313) `DNS_ANSWER_FOREACH(rr, answer)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 339) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `mdns_goodbye_callback` (function, line 374) `static int mdns_goodbye_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_mdns_packet` (function, line 405) `static int on_mdns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `DNS_ANSWER_FOREACH` (function, line 453) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `LIST_FOREACH` (function, line 506) `LIST_FOREACH(transactions_by_scope, t, scope->transactions)`
  - `manager_mdns_ipv4_fd` (function, line 553) `int manager_mdns_ipv4_fd(Manager *m)`
  - `manager_mdns_ipv6_fd` (function, line 628) `int manager_mdns_ipv6_fd(Manager *m)`
  - `CLEAR_CACHE_FLUSH` (macro, line 23) `#define CLEAR_CACHE_FLUSH(x)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-mdns.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_mdns_ipv4_fd` (function, line 9) `int manager_mdns_ipv4_fd(Manager *m);`
  - `manager_mdns_ipv6_fd` (function, line 10) `int manager_mdns_ipv6_fd(Manager *m);`
  - `manager_mdns_stop` (function, line 12) `void manager_mdns_stop(Manager *m);`
  - `manager_mdns_maybe_stop` (function, line 13) `void manager_mdns_maybe_stop(Manager *m);`
  - `manager_mdns_start` (function, line 14) `int manager_mdns_start(Manager *m);`
  - `MDNS_PORT` (macro, line 6) `#define MDNS_PORT`
  - `MDNS_ANNOUNCE_DELAY` (macro, line 7) `#define MDNS_ANNOUNCE_DELAY`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`

## src/resolve/resolved-resolv-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_check_resolv_conf` (function, line 26) `int manager_check_resolv_conf(const Manager *m)`
  - `file_is_our_own` (function, line 54) `static bool file_is_our_own(const struct stat *st)`
  - `FOREACH_STRING` (function, line 57) `FOREACH_STRING(path,
                       PRIVATE_UPLINK_RESOLV_CONF,
                       PR...`
  - `manager_read_resolv_conf` (function, line 73) `int manager_read_resolv_conf(Manager *m)`
  - `write_resolv_conf_server` (function, line 203) `static void write_resolv_conf_server(DnsServer *s, FILE *f, unsigned *count)`
  - `write_resolv_conf_search` (function, line 238) `static void write_resolv_conf_search(
                OrderedSet *domains,
                FILE *f)`
  - `ORDERED_SET_FOREACH` (function, line 248) `ORDERED_SET_FOREACH(domain, domains)`
  - `write_uplink_resolv_conf_contents` (function, line 256) `static int write_uplink_resolv_conf_contents(FILE *f, OrderedSet *dns, OrderedSet *domains)`
  - `write_stub_resolv_conf_contents` (function, line 294) `static int write_stub_resolv_conf_contents(FILE *f, OrderedSet *dns, OrderedSet *domains)`
  - `manager_write_resolv_conf` (function, line 327) `int manager_write_resolv_conf(Manager *m)`
  - `resolv_conf_mode` (function, line 392) `int resolv_conf_mode(void)`
  - `implementations` (function, line 173) `* network managing implementations (like NetworkManager), * that when connecting to a VPN place both the VPN DNS * servers and the local ones in /etc/resolv.conf. Without * resetting the DNS server to`
  - `it` (function, line 224) `* domains to it (which is a privacy violation, will most probably fail anyway, and adds unnecessary load) */ scope = dns_server_scope(s);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/tmpfile-util-label.h`

## src/resolve/resolved-resolv-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResolvConfMode` (enum, line 10)
  - `manager_check_resolv_conf` (function, line 6) `int manager_check_resolv_conf(const Manager *m);`
  - `manager_read_resolv_conf` (function, line 7) `int manager_read_resolv_conf(Manager *m);`
  - `manager_write_resolv_conf` (function, line 8) `int manager_write_resolv_conf(Manager *m);`
  - `resolv_conf_mode` (function, line 20) `int resolv_conf_mode(void);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved.c`

## src/resolve/resolved-socket-graveyard.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_socket_graveyard_process` (function, line 23) `* whenever any code runs manager_socket_graveyard_process() — which the DNS transaction code does...`
  - `manager_socket_graveyard_process` (function, line 53) `void manager_socket_graveyard_process(Manager *m)`
  - `manager_socket_graveyard_clear` (function, line 71) `void manager_socket_graveyard_clear(Manager *m)`
  - `on_io_event` (function, line 78) `static int on_io_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_socket_graveyard_make_room` (function, line 89) `static void manager_socket_graveyard_make_room(Manager *m)`
  - `manager_add_socket_to_graveyard` (function, line 96) `int manager_add_socket_to_graveyard(Manager *m, int fd)`
  - `SOCKET_GRAVEYARD_USEC` (macro, line 11) `#define SOCKET_GRAVEYARD_USEC`
  - `SOCKET_GRAVEYARD_MAX` (macro, line 12) `#define SOCKET_GRAVEYARD_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/fundamental/assert-fundamental.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-socket-graveyard.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-socket-graveyard.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketGraveyard` (struct, line 7)
  - `manager_socket_graveyard_process` (function, line 14) `void manager_socket_graveyard_process(Manager *m);`
  - `manager_socket_graveyard_clear` (function, line 15) `void manager_socket_graveyard_clear(Manager *m);`
  - `manager_add_socket_to_graveyard` (function, line 17) `int manager_add_socket_to_graveyard(Manager *m, int fd);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-socket-graveyard.c`

## src/resolve/resolved-static-records.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_static_record_file_item` (function, line 50) `static int load_static_record_file_item(sd_json_variant *rj, Hashmap **records)`
  - `load_static_record_file` (function, line 77) `static int load_static_record_file(const ConfFile *cf, Hashmap **records, Set **stats)`
  - `manager_static_records_read` (function, line 134) `static int manager_static_records_read(Manager *m)`
  - `FOREACH_ARRAY` (function, line 167) `FOREACH_ARRAY(f, files, n_files)
                        if (!set_contains(m->static_records_stat...`
  - `manager_static_records_lookup` (function, line 193) `int manager_static_records_lookup(Manager *m, DnsQuestion *q, DnsAnswer **answer)`
  - `manager_static_records_flush` (function, line 220) `void manager_static_records_flush(Manager *m)`
  - `delegation` (function, line 30) `* regarding delegation (i.e. the RRs defined here have no effect on subdomains), which is probably nicer for * one-off mappings of domains to specific resources. Or in other words, this is supposed to`
  - `STATIC_RECORDS_RECHECK_USEC` (macro, line 40) `#define STATIC_RECORDS_RECHECK_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-static-records.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-static-records.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_static_records_flush` (function, line 6) `void manager_static_records_flush(Manager *m);`
  - `manager_static_records_lookup` (function, line 7) `int manager_static_records_lookup(Manager *m, DnsQuestion* q, DnsAnswer **answer);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-static-records.c`

## src/resolve/resolved-timeouts.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_transaction_attempts_max` (function, line 35) `static inline unsigned dns_transaction_attempts_max(DnsProtocol p, uint64_t query_flags)`
  - `LLMNR_JITTER_INTERVAL_USEC` (macro, line 8) `#define LLMNR_JITTER_INTERVAL_USEC`
  - `MDNS_PROBING_INTERVAL_USEC` (macro, line 11) `#define MDNS_PROBING_INTERVAL_USEC`
  - `DNS_TRANSACTION_ATTEMPTS_MAX` (macro, line 14) `#define DNS_TRANSACTION_ATTEMPTS_MAX`
  - `LLMNR_TRANSACTION_ATTEMPTS_MAX` (macro, line 17) `#define LLMNR_TRANSACTION_ATTEMPTS_MAX`
  - `MDNS_TRANSACTION_ATTEMPTS_MAX` (macro, line 20) `#define MDNS_TRANSACTION_ATTEMPTS_MAX`
  - `MDNS_TRANSACTION_CONTINUOUS_QUERY_MAX` (macro, line 33) `#define MDNS_TRANSACTION_CONTINUOUS_QUERY_MAX`
  - `TRANSACTION_UDP_TIMEOUT_USEC` (macro, line 53) `#define TRANSACTION_UDP_TIMEOUT_USEC`
  - `TRANSACTION_TCP_TIMEOUT_USEC` (macro, line 58) `#define TRANSACTION_TCP_TIMEOUT_USEC`
  - `CANDIDATE_EXPEDITED_TIMEOUT_USEC` (macro, line 62) `#define CANDIDATE_EXPEDITED_TIMEOUT_USEC`
- Depends on: `src/basic/time-util.h`, `src/shared/resolved-def.h`
- Imported by: `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-transaction.c`

## src/resolve/resolved-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resolve_system_hostname` (function, line 13) `int resolve_system_hostname(char **full_hostname, char **first_label)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/utf8.h`, `src/resolve/resolved-util.h`, `src/shared/dns-domain.h`, `src/shared/hostname-setup.h`, `src/shared/idn-util.h`

## src/resolve/resolved-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolve_system_hostname` (function, line 4) `int resolve_system_hostname(char **full_hostname, char **first_label);`
- Imported by: `src/resolve/resolvectl.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-util.c`

## src/resolve/resolved-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 36)
  - `LookupParametersResolveService` (struct, line 46)
  - `LookupParamatersBrowseServices` (struct, line 55)
  - `ifindex` (type_alias, line 35) `typedef struct LookupParameters { int ifindex;`
  - `lookup_parameters_destroy` (function, line 62) `static void lookup_parameters_destroy(LookupParameters *p)`
  - `dns_query_new_for_varlink` (function, line 68) `static int dns_query_new_for_varlink(
                Manager *m,
                DnsQuery **ret,...`
  - `reply_query_state` (function, line 86) `static int reply_query_state(DnsQuery *q)`
  - `vl_on_disconnect` (function, line 157) `static void vl_on_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `vl_on_notification_disconnect` (function, line 182) `static void vl_on_notification_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `find_addr_records` (function, line 205) `static int find_addr_records(
                sd_json_variant **array,
                DnsQuestio...`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 214) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_hostname_complete` (function, line 254) `static void vl_method_resolve_hostname_complete(DnsQuery *query)`
  - `parse_as_address` (function, line 304) `static int parse_as_address(sd_varlink *link, LookupParameters *p)`
  - `vl_method_resolve_hostname` (function, line 342) `static int vl_method_resolve_hostname(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_resolve_address_complete` (function, line 412) `static void vl_method_resolve_address_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 437) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_address` (function, line 472) `static int vl_method_resolve_address(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `append_txt` (function, line 535) `static int append_txt(sd_json_variant **txt, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 545) `LIST_FOREACH(items, i, rr->txt.items)`
  - `append_srv` (function, line 563) `static int append_srv(
                DnsQuery *q,
                DnsResourceRecord *rr,
      ...`
  - `LIST_FOREACH` (function, line 584) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 601) `DNS_ANSWER_FOREACH(zz, aux->answer)`
  - `LIST_FOREACH` (function, line 649) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `take_vl_link_aux_query` (function, line 682) `static sd_varlink* take_vl_link_aux_query(DnsQuery *aux)`
  - `resolve_service_all_complete` (function, line 692) `static void resolve_service_all_complete(DnsQuery *query)`
  - `LIST_FOREACH` (function, line 712) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 760) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 780) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `resolve_service_hostname_complete` (function, line 820) `static void resolve_service_hostname_complete(DnsQuery *q)`
  - `resolve_service_hostname` (function, line 840) `static int resolve_service_hostname(DnsQuery *q, DnsResourceRecord *rr, int ifindex)`
  - `vl_method_resolve_service_complete` (function, line 884) `static void vl_method_resolve_service_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 910) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_service` (function, line 955) `static int vl_method_resolve_service(sd_varlink* link, sd_json_variant* parameters, sd_varlink_me...`
  - `vl_method_resolve_record_complete` (function, line 1042) `static void vl_method_resolve_record_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 1069) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_record` (function, line 1111) `static int vl_method_resolve_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `verify_polkit` (function, line 1185) `static int verify_polkit(sd_varlink *link, sd_json_variant *parameters, const char *action)`
  - `vl_method_browse_services` (function, line 1203) `static int vl_method_browse_services(sd_varlink* link, sd_json_variant* parameters, sd_varlink_me...`
  - `vl_method_subscribe_query_results` (function, line 1235) `static int vl_method_subscribe_query_results(sd_varlink *link, sd_json_variant *parameters, sd_va...`
  - `vl_method_dump_cache` (function, line 1261) `static int vl_method_dump_cache(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `LIST_FOREACH` (function, line 1272) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `dns_server_dump_state_to_json_list` (function, line 1293) `static int dns_server_dump_state_to_json_list(DnsServer *server, sd_json_variant **list)`
  - `vl_method_dump_server_state` (function, line 1307) `static int vl_method_dump_server_state(sd_varlink *link, sd_json_variant *parameters, sd_varlink_...`
  - `LIST_FOREACH` (function, line 1317) `LIST_FOREACH(servers, server, m->dns_servers)`
  - `LIST_FOREACH` (function, line 1323) `LIST_FOREACH(servers, server, m->fallback_dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1329) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, server, l->dns_servers)`
  - `vl_method_dump_statistics` (function, line 1345) `static int vl_method_dump_statistics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_reset_statistics` (function, line 1363) `static int vl_method_reset_statistics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_subscribe_dns_configuration` (function, line 1376) `static int vl_method_subscribe_dns_configuration(sd_varlink *link, sd_json_variant *parameters, s...`
  - `vl_method_dump_dns_configuration` (function, line 1412) `static int vl_method_dump_dns_configuration(sd_varlink *link, sd_json_variant *parameters, sd_var...`
  - `varlink_monitor_server_init` (function, line 1435) `static int varlink_monitor_server_init(Manager *m)`
  - `varlink_main_server_init` (function, line 1485) `static int varlink_main_server_init(Manager *m)`
  - `manager_varlink_init` (function, line 1540) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 1554) `void manager_varlink_done(Manager *m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-varlink.h`, `src/shared/bus-polkit.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/socket-netlink.h`, `src/shared/varlink-io.systemd.Resolve.Monitor.h`, `src/shared/varlink-io.systemd.Resolve.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 6) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`

## src/resolve/resolved.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 22) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/capability-util.h`, `src/basic/log.h`, `src/basic/user-util.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`

## src/resolve/test-dns-answer.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 80) `TEST(dns_answer_match_key_multiple)`
  - `TEST` (function, line 179) `TEST(dns_answer_find_soa_multi)`
  - `prepare_answer` (function, line 286) `static DnsAnswer* prepare_answer(void)`
  - `STRV_FOREACH` (function, line 292) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 303) `TEST(dns_answer_remove_by_key)`
  - `STRV_FOREACH` (function, line 328) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 345) `TEST(dns_answer_remove_by_rr)`
  - `STRV_FOREACH` (function, line 350) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 374) `TEST(dns_answer_remove_by_answer_keys)`
- Depends on: `src/basic/memstream-util.h`, `src/basic/strv.h`, `src/shared/dns-answer.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-cache.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PutArgs` (struct, line 27)
  - `cache_mode` (type_alias, line 26) `typedef struct PutArgs { DnsCacheMode cache_mode;`
  - `new_cache` (function, line 23) `static DnsCache new_cache(void)`
  - `mk_put_args` (function, line 42) `static PutArgs mk_put_args(void)`
  - `cache_put` (function, line 62) `static int cache_put(DnsCache *cache, PutArgs *args)`
  - `dns_cache_unrefp` (function, line 81) `static void dns_cache_unrefp(DnsCache *cache)`
  - `put_args_unrefp` (function, line 85) `static void put_args_unrefp(PutArgs *args)`
  - `checked_strdup` (function, line 93) `static char* checked_strdup(const char *str)`
  - `answer_add_a` (function, line 99) `static void answer_add_a(PutArgs *args, DnsResourceKey *key, int addr, int ttl, DnsAnswerFlags fl...`
  - `answer_add_cname` (function, line 109) `static void answer_add_cname(PutArgs *args, DnsResourceKey *key, const char *alias, int ttl, DnsA...`
  - `answer_add_opt` (function, line 119) `static void answer_add_opt(PutArgs *args, DnsResourceKey *key, int ttl, DnsAnswerFlags flags)`
  - `TEST` (function, line 151) `TEST(dns_a_success_non_matching_type_is_cached)`
  - `TEST` (function, line 168) `TEST(dns_a_success_non_matching_name_is_cached)`
  - `TEST` (function, line 185) `TEST(dns_a_success_mdns_no_key_is_cached)`
  - `TEST` (function, line 201) `TEST(dns_a_success_mdns_update_existing)`
  - `TEST` (function, line 227) `TEST(dns_a_success_mdns_zero_ttl_removes_existing)`
  - `TEST` (function, line 253) `TEST(dns_a_success_mdns_same_key_different_payloads)`
  - `TEST` (function, line 277) `TEST(dns_a_success_escaped_key_returns_error)`
  - `TEST` (function, line 294) `TEST(dns_a_success_empty_answer_is_not_cached)`
  - `TEST` (function, line 306) `TEST(dns_a_success_any_class_is_not_cached)`
  - `TEST` (function, line 319) `TEST(dns_a_success_any_type_not_cached)`
  - `TEST` (function, line 332) `TEST(dns_a_success_opt_not_cached)`
  - `TEST` (function, line 345) `TEST(dns_a_nxdomain_is_cached)`
  - `TEST` (function, line 358) `TEST(dns_a_nxdomain_no_soa_not_cached)`
  - `TEST` (function, line 370) `TEST(dns_a_nxdomain_any_class_is_not_cached)`
  - `TEST` (function, line 383) `TEST(dns_a_nxdomain_any_type_not_cached)`
  - `TEST` (function, line 396) `TEST(dns_a_nxdomain_opt_not_cached)`
  - `TEST` (function, line 409) `TEST(dns_a_servfail_is_cached)`
  - `TEST` (function, line 421) `TEST(dns_a_refused_is_not_cached)`
  - `TEST` (function, line 433) `TEST(dns_a_success_zero_ttl_is_not_cached)`
  - `TEST` (function, line 446) `TEST(dns_a_success_zero_ttl_removes_existing_entry)`
  - `TEST` (function, line 467) `TEST(dns_a_success_not_cacheable_is_not_cached)`
  - `TEST` (function, line 480) `TEST(dns_a_to_cname_success_is_cached)`
  - `TEST` (function, line 497) `TEST(dns_a_to_cname_success_escaped_name_returns_error)`
  - `TEST` (function, line 540) `TEST(dns_cache_lookup_success)`
  - `TEST` (function, line 577) `TEST(dns_cache_lookup_clamp_ttl)`
  - `TEST` (function, line 614) `TEST(dns_cache_lookup_returns_most_recent_response)`
  - `TEST` (function, line 664) `TEST(dns_cache_lookup_retains_multiple_answers_from_one_response)`
  - `TEST` (function, line 709) `TEST(dns_cache_lookup_nxdomain)`
  - `TEST` (function, line 752) `TEST(dns_cache_lookup_any_always_misses)`
  - `TEST` (function, line 783) `TEST(dns_cache_lookup_mdns_multiple_shared_responses_are_cached)`
  - `TEST` (function, line 839) `TEST(dns_cache_lookup_mdns_multiple_unshared_responses_are_not_cached)`
  - `TEST` (function, line 954) `TEST(dns_cache_check_conflicts_same_key_different_owner)`
  - `TEST` (function, line 971) `TEST(dns_cache_check_conflicts_different_key)`
  - `TEST` (function, line 1043) `TEST(dns_cache_export_shared_to_packet_multi)`
  - `check_dump_contents` (function, line 1135) `static void check_dump_contents(FILE *f, const char **expected, size_t n)`
  - `TEST` (function, line 1153) `TEST(dns_cache_dump_single_a)`
  - `TEST` (function, line 1176) `TEST(dns_cache_dump_a_with_cname)`
  - `BY_IDX` (macro, line 129) `#define BY_IDX(json, idx)`
  - `BY_KEY` (macro, line 130) `#define BY_KEY(json, key)`
  - `INTVAL` (macro, line 131) `#define INTVAL(json)`
  - `STRVAL` (macro, line 132) `#define STRVAL(json)`
- Depends on: `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/socket.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-dns-packet-append.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 44) `TEST(packet_set_flags_dns_checking_disabled)`
  - `TEST` (function, line 63) `TEST(packet_set_flags_llmnr)`
  - `TEST` (function, line 82) `TEST(packet_set_flags_mdns_not_truncated)`
  - `TEST` (function, line 101) `TEST(packet_set_flags_mdns_truncated)`
  - `TEST` (function, line 134) `TEST(packet_new_query_checking_disabled)`
  - `TEST` (function, line 180) `TEST(packet_append_key_single_soa_any_class)`
  - `TEST` (function, line 306) `TEST(packet_append_opt_change_max_udp)`
  - `TEST` (function, line 334) `TEST(packet_append_opt_dnssec_ok)`
  - `TEST` (function, line 362) `TEST(packet_append_opt_rcode)`
  - `TEST` (function, line 390) `TEST(packet_append_opt_nsid)`
  - `TEST` (function, line 422) `TEST(packet_append_key_and_opt)`
  - `TEST` (function, line 462) `TEST(packet_truncate_opt)`
  - `TEST` (function, line 530) `TEST(packet_patch_max_udp_size_no_opt)`
  - `TEST` (function, line 645) `TEST(packet_append_answer_single_ns)`
  - `TEST` (function, line 688) `TEST(packet_append_answer_single_cname)`
  - `TEST` (function, line 731) `TEST(packet_append_answer_single_hinfo)`
  - `TEST` (function, line 775) `TEST(packet_append_answer_single_ptr)`
  - `TEST` (function, line 823) `TEST(packet_append_answer_single_mx)`
  - `TEST` (function, line 868) `TEST(packet_append_answer_single_txt)`
  - `TEST` (function, line 923) `TEST(packet_append_answer_single_loc)`
  - `TEST` (function, line 977) `TEST(packet_append_answer_single_srv)`
  - `TEST` (function, line 1030) `TEST(packet_append_answer_single_naptr)`
  - `TEST` (function, line 1094) `TEST(packet_append_answer_rrsig_with_a)`
  - `add_svcb_param` (function, line 1176) `static DnsSvcParam* add_svcb_param(DnsResourceRecord *rr, uint16_t key, const char *value, size_t...`
  - `TEST` (function, line 1190) `TEST(packet_append_answer_single_svcb)`
  - `dump_packet_data` (function, line 1271) `static void dump_packet_data(DnsPacket *packet)`
  - `TEST` (function, line 1279) `TEST(packet_append_key_name_too_long)`
  - `BIT_QR` (macro, line 12) `#define BIT_QR`
  - `BIT_AA` (macro, line 13) `#define BIT_AA`
  - `BIT_TC` (macro, line 14) `#define BIT_TC`
  - `BIT_RD` (macro, line 15) `#define BIT_RD`
  - `BIT_RA` (macro, line 17) `#define BIT_RA`
  - `BIT_AD` (macro, line 18) `#define BIT_AD`
  - `BIT_CD` (macro, line 19) `#define BIT_CD`
- Depends on: `src/basic/list.h`, `src/basic/log.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-packet-extract.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 23) `TEST(packet_header_query_basic)`
  - `TEST` (function, line 56) `TEST(packet_header_query_status_recursion_desired)`
  - `TEST` (function, line 89) `TEST(packet_header_reply_authoritative)`
  - `TEST` (function, line 122) `TEST(packet_header_reply_nxdomain)`
  - `TEST` (function, line 155) `TEST(packet_header_reply_recursive_non_authoritative)`
  - `TEST` (function, line 188) `TEST(packet_header_reply_delegate)`
  - `TEST` (function, line 221) `TEST(packet_header_reply_dnssec_bits)`
  - `TEST` (function, line 281) `TEST(packet_validate_query_no_qr_bit)`
  - `TEST` (function, line 304) `TEST(packet_validate_query_bad_opcode)`
  - `TEST` (function, line 327) `TEST(packet_validate_query_truncated)`
  - `TEST` (function, line 353) `TEST(packet_validate_query_no_questions)`
  - `TEST` (function, line 373) `TEST(packet_validate_query_too_many_questions)`
  - `TEST` (function, line 403) `TEST(packet_validate_query_with_anwser)`
  - `TEST` (function, line 436) `TEST(packet_validate_query_llmnr_with_authority)`
  - `TEST` (function, line 467) `TEST(packet_validate_query_mdns_valid_rcode)`
  - `TEST` (function, line 490) `TEST(packet_validate_query_mdns_bad_rcode)`
  - `TEST` (function, line 517) `TEST(packet_query_single)`
  - `TEST` (function, line 548) `TEST(packet_query_multi)`
  - `TEST` (function, line 592) `TEST(packet_query_multi_compressed_domain_1)`
  - `TEST` (function, line 635) `TEST(packet_query_multi_compressed_domain_2)`
  - `TEST` (function, line 677) `TEST(packet_query_single_missing_bytes)`
  - `TEST` (function, line 701) `TEST(packet_query_single_unknown_class)`
  - `TEST` (function, line 730) `TEST(packet_query_single_unknown_type)`
  - `TEST` (function, line 759) `TEST(packet_query_single_bad_type)`
  - `TEST` (function, line 783) `TEST(packet_query_single_long_domain)`
  - `TEST` (function, line 832) `TEST(packet_query_single_long_label)`
  - `TEST` (function, line 862) `TEST(packet_query_single_invalid_label)`
  - `TEST` (function, line 891) `TEST(packet_query_single_extra_bytes)`
  - `TEST` (function, line 921) `TEST(packet_query_single_domain_overflow)`
  - `TEST` (function, line 945) `TEST(packet_query_single_domain_underflow)`
  - `TEST` (function, line 969) `TEST(packet_query_single_domain_missing_root)`
  - `TEST` (function, line 993) `TEST(packet_query_missing_question)`
  - `TEST` (function, line 1017) `TEST(packet_query_extra_question)`
  - `TEST` (function, line 1051) `TEST(packet_query_bad_compression)`
  - `TEST` (function, line 1079) `TEST(packet_query_bad_compression_2)`
  - `TEST` (function, line 1107) `TEST(packet_query_bad_compression_3)`
  - `TEST` (function, line 1136) `TEST(packet_query_bad_compression_4)`
  - `TEST` (function, line 1164) `TEST(packet_query_bad_compression_5)`
  - `TEST` (function, line 1192) `TEST(packet_query_bad_compression_6)`
  - `TEST` (function, line 1237) `TEST(packet_validate_reply_no_qr_bit)`
  - `TEST` (function, line 1254) `TEST(packet_validate_reply_bad_opcode)`
  - `TEST` (function, line 1271) `TEST(packet_validate_reply_mdns_success_rcode)`
  - `TEST` (function, line 1288) `TEST(packet_validate_reply_mdns_bad_rcode)`
  - `TEST` (function, line 1305) `TEST(packet_validate_reply_llmnr_with_questions)`
  - `TEST` (function, line 1328) `TEST(packet_validate_reply_llmnr_no_questions)`
  - `TEST` (function, line 1369) `TEST(packet_is_reply_for_too_many_questions)`
  - `TEST` (function, line 1403) `TEST(packet_is_reply_for_match_question)`
  - `TEST` (function, line 1430) `TEST(packet_is_reply_for_no_match_question)`
  - `TEST` (function, line 1457) `TEST(packet_is_reply_for_extract_failure)`
  - `TEST` (function, line 1487) `TEST(packet_reply_cannot_use_class_any)`
  - `TEST` (function, line 1515) `TEST(packet_reply_cannot_use_type_any)`
  - `check_answer_contains` (function, line 1547) `static void check_answer_contains(DnsPacket *packet, DnsResourceRecord *rr, DnsAnswerFlags flags)`
  - `TEST` (function, line 1556) `TEST(packet_reply_a_single)`
  - `TEST` (function, line 1592) `TEST(packet_reply_a_zero_ip)`
  - `TEST` (function, line 1628) `TEST(packet_reply_a_multi)`
  - `TEST` (function, line 1680) `TEST(packet_reply_a_bad_rdata_size)`
  - `TEST` (function, line 1708) `TEST(packet_reply_a_rdata_truncated)`
  - `TEST` (function, line 1740) `TEST(packet_reply_ns_single)`
  - `TEST` (function, line 1778) `TEST(packet_reply_ns_multi)`
  - `TEST` (function, line 1848) `TEST(packet_reply_ns_domain_underflows_rdata)`
  - `TEST` (function, line 1879) `TEST(packet_reply_ns_domain_overflows_rdata)`
  - `TEST` (function, line 1910) `TEST(packet_reply_ns_domain_overflows_rdata_compressed)`
  - `TEST` (function, line 1939) `TEST(packet_reply_ns_domain_unterminated)`
  - `check_cname_reply_compression` (function, line 1974) `static void check_cname_reply_compression(const uint8_t *data, size_t len)`
  - `TEST` (function, line 2011) `TEST(packet_reply_cname_uncompressed)`
  - `TEST` (function, line 2048) `TEST(packet_reply_cname_partial_compression)`
  - `TEST` (function, line 2081) `TEST(packet_reply_cname_full_compression)`
  - `TEST` (function, line 2115) `TEST(packet_reply_soa_basic)`
  - `TEST` (function, line 2166) `TEST(packet_reply_soa_rdata_overflow)`
  - `TEST` (function, line 2202) `TEST(packet_reply_soa_rdata_underminated_domain)`
  - `TEST` (function, line 2240) `TEST(packet_reply_soa_rdata_missing_field)`
  - `TEST` (function, line 2276) `TEST(packet_reply_soa_rdata_partial_final_field)`
  - `TEST` (function, line 2316) `TEST(packet_reply_hinfo_basic)`
  - `TEST` (function, line 2355) `TEST(packet_reply_hinfo_overflow)`
  - `TEST` (function, line 2384) `TEST(packet_reply_hinfo_valid_utf8)`
  - `TEST` (function, line 2423) `TEST(packet_reply_hinfo_invalid_utf8)`
  - `TEST` (function, line 2456) `TEST(packet_reply_txt)`
  - `TEST` (function, line 2506) `TEST(packet_reply_txt_empty)`
  - `TEST` (function, line 2542) `TEST(packet_reply_txt_overflow_rdata)`
  - `TEST` (function, line 2575) `TEST(packet_reply_loc_basic)`
  - `TEST` (function, line 2624) `TEST(packet_reply_loc_bad_version)`
  - `TEST` (function, line 2674) `TEST(packet_reply_srv_with_a)`
  - `TEST` (function, line 2739) `TEST(packet_reply_srv_compression)`
  - `TEST` (function, line 2800) `TEST(packet_reply_srv_allow_non_srv_names)`
  - `TEST` (function, line 2849) `TEST(packet_reply_naptr_basic)`
  - `TEST` (function, line 2908) `TEST(packet_reply_naptr_compressed_replace)`
  - `TEST` (function, line 2953) `TEST(packet_reply_opt_no_do_empty)`
  - `TEST` (function, line 2992) `TEST(packet_reply_opt_multiple)`
  - `TEST` (function, line 3028) `TEST(packet_reply_opt_not_root)`
  - `TEST` (function, line 3057) `TEST(packet_reply_opt_wrong_section)`
  - `TEST` (function, line 3085) `TEST(packet_query_opt_version_ok)`
  - `TEST` (function, line 3123) `TEST(packet_reply_opt_version_bad)`
  - `TEST` (function, line 3151) `TEST(packet_reply_opt_with_do)`
  - `TEST` (function, line 3189) `TEST(packet_reply_opt_with_data)`
  - `TEST` (function, line 3243) `TEST(packet_reply_opt_bad_data_size)`
  - `TEST` (function, line 3277) `TEST(packet_query_opt_with_rfc6975_data)`
  - `TEST` (function, line 3321) `TEST(packet_reply_opt_with_rfc6975_data)`
  - `TEST` (function, line 3385) `TEST(packet_ede_rcode_ede_option_code)`
  - `TEST` (function, line 3420) `TEST(packet_ede_rcode_ede_valid_utf8)`
  - `TEST` (function, line 3455) `TEST(packet_ede_rcode_ede_invalid_utf8)`
  - `TEST` (function, line 3490) `TEST(packet_ede_rcode_non_ede_code)`
  - `TEST` (function, line 3523) `TEST(packet_ede_rcode_malformed_ede_payload)`
  - `TEST` (function, line 3587) `TEST(packet_has_nsid_request_match_empty_option)`
  - `TEST` (function, line 3616) `TEST(packet_has_nsid_request_match_multiple)`
  - `TEST` (function, line 3647) `TEST(packet_has_nsid_request_match_not_empty)`
  - `TEST` (function, line 3681) `TEST(packet_reply_rrsig_for_a)`
  - `TEST` (function, line 3758) `TEST(packet_reply_rrsig_no_compression)`
  - `TEST` (function, line 3802) `TEST(packet_reply_rrsig_signature_underflow)`
  - `TEST` (function, line 3848) `TEST(packet_reply_rrsig_signer_overflow)`
  - `add_svcb_param` (function, line 3898) `static DnsSvcParam* add_svcb_param(DnsResourceRecord *rr, uint16_t key, const char *value, size_t...`
  - `TEST` (function, line 3912) `TEST(packet_reply_svcb_alias_mode)`
  - `TEST` (function, line 3956) `TEST(packet_reply_svcb_compressed_target)`
  - `TEST` (function, line 3991) `TEST(packet_reply_svcb_alias_mode_same_owner_and_target)`
  - `TEST` (function, line 4038) `TEST(packet_reply_svcb_alias_mode_with_param)`
  - `TEST` (function, line 4086) `TEST(packet_reply_svcb_service_mode)`
  - `TEST` (function, line 4165) `TEST(packet_reply_svcb_service_mode_unknown_param)`
  - `TEST` (function, line 4213) `TEST(packet_reply_svcb_service_mode_duplicate_key)`
  - `TEST` (function, line 4253) `TEST(packet_reply_svcb_service_mode_key_bad_order)`
  - `TEST` (function, line 4292) `TEST(packet_reply_svcb_service_mode_alpn_too_long)`
  - `TEST` (function, line 4330) `TEST(packet_reply_svcb_service_mode_alpn_too_short)`
  - `TEST` (function, line 4368) `TEST(packet_reply_svcb_service_mode_valid_alpn_overflows_rdata)`
  - `TEST` (function, line 4406) `TEST(packet_reply_svcb_service_mode_valid_alpn_and_port_overflows_rdata)`
  - `TEST` (function, line 4447) `TEST(packet_reply_svcb_service_mode_bad_no_default_alpn)`
  - `TEST` (function, line 4484) `TEST(packet_reply_svcb_service_mode_port_too_long)`
  - `TEST` (function, line 4521) `TEST(packet_reply_svcb_service_mode_port_too_short)`
  - `TEST` (function, line 4558) `TEST(packet_reply_svcb_service_mode_bad_ipv4hint)`
  - `TEST` (function, line 4595) `TEST(packet_reply_svcb_service_mode_bad_ipv6hint)`
  - `TEST` (function, line 4658) `TEST(packet_equal_no_match)`
  - `TEST` (function, line 4775) `TEST(overlong_domain)`
  - `BIT_QR` (macro, line 10) `#define BIT_QR`
  - `BIT_AA` (macro, line 11) `#define BIT_AA`
  - `BIT_TC` (macro, line 12) `#define BIT_TC`
  - `BIT_RD` (macro, line 13) `#define BIT_RD`
  - `BIT_RA` (macro, line 15) `#define BIT_RA`
  - `BIT_AD` (macro, line 16) `#define BIT_AD`
  - `BIT_CD` (macro, line 17) `#define BIT_CD`
- Depends on: `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-packet.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_rr_copy` (function, line 18) `static void verify_rr_copy(DnsResourceRecord *rr)`
  - `hash` (function, line 31) `static uint64_t hash(DnsResourceRecord *rr)`
  - `test_packet_from_file` (function, line 39) `static void test_packet_from_file(const char* filename, bool canonical)`
  - `test_dns_resource_record_get_cname_target` (function, line 89) `static void test_dns_resource_record_get_cname_target(void)`
  - `main` (function, line 122) `int main(int argc, char **argv)`
  - `HASH_KEY` (macro, line 16) `#define HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/siphash24.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-id128.h`

## src/resolve/test-dns-query.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GoConfig` (struct, line 726)
  - `GoEnvironment` (struct, line 742)
  - `has_scope` (type_alias, line 725) `typedef struct GoConfig { bool has_scope;`
  - `manager` (type_alias, line 741) `typedef struct GoEnvironment { Manager manager;`
  - `checked_strdup` (function, line 20) `static char* checked_strdup(const char *str)`
  - `TEST` (function, line 42) `TEST(dns_query_new_multi_question_same_domain)`
  - `TEST` (function, line 65) `TEST(dns_query_new_multi_question_different_domain)`
  - `TEST` (function, line 104) `TEST(dns_query_new_different_utf8_and_idna)`
  - `TEST` (function, line 120) `TEST(dns_query_new_bypass_ok)`
  - `TEST` (function, line 140) `TEST(dns_query_new_bypass_conflict)`
  - `TEST` (function, line 165) `TEST(dns_query_new_too_many_questions)`
  - `TEST` (function, line 243) `TEST(dns_query_process_cname_one_success_exact_match)`
  - `TEST` (function, line 273) `TEST(dns_query_process_cname_one_success_no_match)`
  - `TEST` (function, line 303) `TEST(dns_query_process_cname_one_success_match_cname)`
  - `TEST` (function, line 355) `TEST(dns_query_process_cname_one_success_flags)`
  - `TEST` (function, line 392) `TEST(dns_query_process_cname_one_success_match_dname)`
  - `TEST` (function, line 491) `TEST(dns_query_process_cname_one_success_match_dname_utf8_different)`
  - `TEST` (function, line 651) `TEST(dns_query_string_question_idna)`
  - `TEST` (function, line 666) `TEST(dns_query_string_question_bypass)`
  - `TEST` (function, line 684) `TEST(dns_query_string_request_address)`
  - `mk_go_config` (function, line 733) `static GoConfig mk_go_config(void)`
  - `go_env_teardown` (function, line 758) `static void go_env_teardown(GoEnvironment *env)`
  - `go_env_setup` (function, line 773) `static void go_env_setup(GoEnvironment *env, GoConfig *cfg)`
  - `exercise_dns_query_go` (function, line 823) `static void exercise_dns_query_go(GoConfig *cfg, void (*check_query)(DnsQuery *query))`
  - `check_query_no_servers` (function, line 865) `static void check_query_no_servers(DnsQuery *query)`
  - `TEST` (function, line 872) `TEST(dns_query_go)`
  - `intro` (function, line 895) `static int intro(void)`
  - `MAX_QUERIES` (macro, line 163) `#define MAX_QUERIES`
- Depends on: `src/include/musl/stdlib.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`

## src/resolve/test-dns-question.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ARGUMENT` (function, line 588) `FOREACH_ARGUMENT(type, DNS_TYPE_A, DNS_TYPE_AAAA, DNS_TYPE_TXT)`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/memstream-util.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-rr.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_to_json_from_json` (function, line 10) `static void test_to_json_from_json(DnsResourceRecord *rr)`
  - `TEST` (function, line 84) `TEST(dns_resource_key_new_redirect_cname_no_match)`
  - `TEST` (function, line 103) `TEST(dns_resource_key_new_redirect_dname)`
  - `TEST` (function, line 122) `TEST(dns_resource_key_new_redirect_dname_no_match)`
  - `TEST` (function, line 162) `TEST(dns_resource_key_new_append_suffix_not_root)`
  - `TEST` (function, line 178) `TEST(dns_resource_key_is_address)`
  - `TEST` (function, line 202) `TEST(dns_resource_key_is_dnssd_ptr)`
  - `TEST` (function, line 241) `TEST(dns_resource_key_is_dnssd_two_label_ptr)`
  - `TEST` (function, line 293) `TEST(dns_resource_key_equal_equal_name)`
  - `TEST` (function, line 305) `TEST(dns_resource_key_equal_case_insensitive_name)`
  - `TEST` (function, line 317) `TEST(dns_resource_key_equal_trailing_dot)`
  - `TEST` (function, line 329) `TEST(dns_resource_key_equal_different_names)`
  - `TEST` (function, line 341) `TEST(dns_resource_key_equal_different_classes)`
  - `TEST` (function, line 353) `TEST(dns_resource_key_equal_different_types)`
  - `TEST` (function, line 381) `TEST(dns_resource_key_match_rr_any_class)`
  - `TEST` (function, line 393) `TEST(dns_resource_key_match_rr_any_type)`
  - `TEST` (function, line 405) `TEST(dns_resource_key_match_rr_different_type)`
  - `TEST` (function, line 417) `TEST(dns_resource_key_match_rr_different_name)`
  - `TEST` (function, line 429) `TEST(dns_resource_key_match_rr_case_insensitive_name)`
  - `TEST` (function, line 441) `TEST(dns_resource_key_match_rr_escape_error)`
  - `TEST` (function, line 453) `TEST(dns_resource_key_match_rr_search_domain)`
  - `TEST` (function, line 465) `TEST(dns_resource_key_match_rr_no_search_domain)`
  - `TEST` (function, line 477) `TEST(dns_resource_key_match_rr_different_search_domain)`
  - `TEST` (function, line 504) `TEST(dns_resource_key_match_cname_or_dname_any_class)`
  - `TEST` (function, line 515) `TEST(dns_resource_key_match_cname_or_dname_bad_type)`
  - `TEST` (function, line 526) `TEST(dns_resource_key_match_cname_or_dname_case_insensitive_cname)`
  - `TEST` (function, line 537) `TEST(dns_resource_key_match_cname_or_dname_prefix_cname)`
  - `TEST` (function, line 548) `TEST(dns_resource_key_match_cname_or_dname_suffix_cname)`
  - `TEST` (function, line 559) `TEST(dns_resource_key_match_cname_or_dname_search_domain_cname_pass)`
  - `TEST` (function, line 570) `TEST(dns_resource_key_match_cname_or_dname_search_domain_cname_fail)`
  - `TEST` (function, line 581) `TEST(dns_resource_key_match_cname_or_dname_case_insensitive_dname)`
  - `TEST` (function, line 592) `TEST(dns_resource_key_match_cname_or_dname_prefix_dname)`
  - `TEST` (function, line 603) `TEST(dns_resource_key_match_cname_or_dname_suffix_dname)`
  - `TEST` (function, line 614) `TEST(dns_resource_key_match_cname_or_dname_search_domain_dname_pass)`
  - `TEST` (function, line 625) `TEST(dns_resource_key_match_cname_or_dname_search_domain_dname_fail)`
  - `TEST` (function, line 651) `TEST(dns_resource_key_no_match_soa_any_class)`
  - `TEST` (function, line 662) `TEST(dns_resource_key_no_match_soa_bad_type)`
  - `TEST` (function, line 673) `TEST(dns_resource_key_match_soa_child_domain)`
  - `TEST` (function, line 684) `TEST(dns_resource_key_no_match_soa_parent_domain)`
  - `TEST` (function, line 714) `TEST(dns_resource_key_from_json)`
  - `TEST` (function, line 747) `TEST(dns_resource_key_reduce_same_values)`
  - `TEST` (function, line 761) `TEST(dns_resource_key_reduce_different_values)`
  - `TEST` (function, line 775) `TEST(dns_resource_key_reduce_refcount)`
  - `TEST` (function, line 819) `TEST(dns_resource_record_new_address_ipv6)`
  - `TEST` (function, line 867) `TEST(dns_resource_record_equal_equal_name)`
  - `TEST` (function, line 877) `TEST(dns_resource_record_equal_case_insensitive_name)`
  - `TEST` (function, line 887) `TEST(dns_resource_record_equal_trailing_dot)`
  - `TEST` (function, line 897) `TEST(dns_resource_record_equal_different_names)`
  - `TEST` (function, line 907) `TEST(dns_resource_record_equal_different_classes)`
  - `TEST` (function, line 917) `TEST(dns_resource_record_equal_different_types)`
  - `TEST` (function, line 943) `TEST(dns_resource_record_equal_a_fail)`
  - `TEST` (function, line 956) `TEST(dns_resource_record_equal_aaaa_copy)`
  - `TEST` (function, line 968) `TEST(dns_resource_record_equal_aaaa_fail)`
  - `TEST` (function, line 997) `TEST(dns_resource_record_equal_ns_fail)`
  - `TEST` (function, line 1029) `TEST(dns_resource_record_equal_cname_fail)`
  - `TEST` (function, line 1059) `TEST(dns_resource_record_equal_dname_fail)`
  - `TEST` (function, line 1095) `TEST(dns_resource_record_equal_soa_bad_mname)`
  - `TEST` (function, line 1115) `TEST(dns_resource_record_equal_soa_bad_rname)`
  - `TEST` (function, line 1135) `TEST(dns_resource_record_equal_soa_bad_serial)`
  - `TEST` (function, line 1154) `TEST(dns_resource_record_equal_soa_bad_refresh)`
  - `TEST` (function, line 1173) `TEST(dns_resource_record_equal_soa_bad_retry)`
  - `TEST` (function, line 1192) `TEST(dns_resource_record_equal_soa_bad_expire)`
  - `TEST` (function, line 1211) `TEST(dns_resource_record_equal_soa_bad_minimum)`
  - `TEST` (function, line 1248) `TEST(dns_resource_record_equal_ptr_fail)`
  - `TEST` (function, line 1279) `TEST(dns_resource_record_equal_hinfo_case_insensitive)`
  - `TEST` (function, line 1296) `TEST(dns_resource_record_equal_hinfo_bad_cpu)`
  - `TEST` (function, line 1311) `TEST(dns_resource_record_equal_hinfo_bad_os)`
  - `TEST` (function, line 1343) `TEST(dns_resource_record_equal_mx_bad_priority)`
  - `TEST` (function, line 1357) `TEST(dns_resource_record_equal_mx_bad_exchange)`
  - `TEST` (function, line 1394) `TEST(dns_resource_record_equal_txt_missing)`
  - `TEST` (function, line 1414) `TEST(dns_resource_record_equal_txt_different_text)`
  - `TEST` (function, line 1458) `TEST(dns_resource_record_equal_loc_bad_size)`
  - `TEST` (function, line 1477) `TEST(dns_resource_record_equal_loc_bad_horiz_pre)`
  - `TEST` (function, line 1496) `TEST(dns_resource_record_equal_loc_vert_pre)`
  - `TEST` (function, line 1515) `TEST(dns_resource_record_equal_loc_bad_latitude)`
  - `TEST` (function, line 1534) `TEST(dns_resource_record_equal_loc_bad_longitude)`
  - `TEST` (function, line 1553) `TEST(dns_resource_record_equal_loc_bad_altitude)`
  - `TEST` (function, line 1591) `TEST(dns_resource_record_equal_srv_bad_name)`
  - `TEST` (function, line 1608) `TEST(dns_resource_record_equal_srv_bad_priority)`
  - `TEST` (function, line 1624) `TEST(dns_resource_record_equal_srv_bad_weight)`
  - `TEST` (function, line 1640) `TEST(dns_resource_record_equal_srv_bad_port)`
  - `TEST` (function, line 1677) `TEST(dns_resource_record_equal_naptr_bad_order)`
  - `TEST` (function, line 1695) `TEST(dns_resource_record_equal_naptr_bad_preference)`
  - `TEST` (function, line 1713) `TEST(dns_resource_record_equal_naptr_bad_flags)`
  - `TEST` (function, line 1732) `TEST(dns_resource_record_equal_naptr_bad_services)`
  - `TEST` (function, line 1751) `TEST(dns_resource_record_equal_naptr_bad_regexp)`
  - `TEST` (function, line 1770) `TEST(dns_resource_record_equal_naptr_bad_replacement)`
  - `TEST` (function, line 1818) `TEST(dns_resource_record_equal_rrsig_bad_type_covered)`
  - `TEST` (function, line 1844) `TEST(dns_resource_record_equal_rrsig_bad_algorithm)`
  - `TEST` (function, line 1870) `TEST(dns_resource_record_equal_rrsig_bad_labels)`
  - `TEST` (function, line 1896) `TEST(dns_resource_record_equal_rrsig_bad_original_ttl)`
  - `TEST` (function, line 1922) `TEST(dns_resource_record_equal_rrsig_bad_expiration)`
  - `TEST` (function, line 1948) `TEST(dns_resource_record_equal_rrsig_bad_inception)`
  - `TEST` (function, line 1974) `TEST(dns_resource_record_equal_rrsig_bad_key_tag)`
  - `TEST` (function, line 2000) `TEST(dns_resource_record_equal_rrsig_bad_signer)`
  - `TEST` (function, line 2027) `TEST(dns_resource_record_equal_rrsig_bad_signature)`
  - `TEST` (function, line 2071) `TEST(dns_resource_record_equal_svcb_copy)`
  - `TEST` (function, line 2087) `TEST(dns_resource_record_equal_svcb_bad_priority)`
  - `TEST` (function, line 2101) `TEST(dns_resource_record_equal_svcb_bad_target_name)`
  - `TEST` (function, line 2116) `TEST(dns_resource_record_equal_svcb_param_missing)`
  - `TEST` (function, line 2135) `TEST(dns_resource_record_equal_svcb_param_extra)`
  - `TEST` (function, line 2154) `TEST(dns_resource_record_equal_svcb_param_different)`
  - `TEST` (function, line 2187) `TEST(dns_resource_record_to_string_aaaa)`
  - `TEST` (function, line 2201) `TEST(dns_resource_record_to_string_ns)`
  - `TEST` (function, line 2213) `TEST(dns_resource_record_to_string_cname)`
  - `TEST` (function, line 2225) `TEST(dns_resource_record_to_string_soa)`
  - `TEST` (function, line 2243) `TEST(dns_resource_record_to_string_ptr)`
  - `TEST` (function, line 2256) `TEST(dns_resource_record_to_string_hinfo)`
  - `TEST` (function, line 2269) `TEST(dns_resource_record_to_string_mx)`
  - `TEST` (function, line 2282) `TEST(dns_resource_record_to_string_srv)`
  - `TEST` (function, line 2298) `TEST(dns_resource_record_to_string_svcb)`
  - `TEST` (function, line 2391) `TEST(dns_resource_record_signer)`
  - `TEST` (function, line 2401) `TEST(dns_resource_record_is_signer)`
  - `TEST` (function, line 2411) `TEST(dns_resource_record_source)`
  - `TEST` (function, line 2421) `TEST(dns_resource_record_is_synthetic)`
  - `TEST` (function, line 2464) `TEST(dns_resource_record_clamp_ttl_copy)`
  - `test_from_json` (function, line 2482) `static void test_from_json(const char *text, int expected)`
  - `TEST` (function, line 2489) `TEST(from_bad_json)`
- Depends on: `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-dns-search-domain.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_domains` (function, line 9) `static void check_domains(DnsSearchDomain *head, char * const *expected)`
  - `LIST_FOREACH` (function, line 14) `LIST_FOREACH(domains, d, head)`
  - `TEST` (function, line 38) `TEST(dns_search_domain_new_system_limit)`
  - `TEST` (function, line 56) `TEST(dns_search_domain_new_link)`
  - `TEST` (function, line 71) `TEST(dns_search_domain_new_link_limit)`
  - `TEST` (function, line 116) `TEST(dns_search_domain_unlink_link)`
- Depends on: `src/basic/strv.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/tests.h`

## src/resolve/test-dns-synthesize.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 56) `TEST(dns_synthesize_answer_reverse)`
  - `TEST` (function, line 77) `TEST(dns_synthesize_answer_localhost)`
  - `TEST` (function, line 101) `TEST(dns_synthesize_answer_own_hostname)`
  - `TEST` (function, line 126) `TEST(dns_synthesize_answer_stub)`
  - `TEST` (function, line 149) `TEST(dns_synthesize_answer_localhost_ptr)`
  - `TEST` (function, line 174) `TEST(dns_synthesize_answer_address)`
  - `TEST` (function, line 199) `TEST(dns_synthesize_answer_address_local_hostname)`
  - `TEST` (function, line 249) `TEST(dns_synthesize_answer_address_local_dns_stub)`
  - `TEST` (function, line 277) `TEST(dns_synthesize_answer_address_local_dns_proxy)`
- Depends on: `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`

## src/resolve/test-dns-zone.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_scope_freep` (function, line 12) `static void dns_scope_freep(DnsScope **s)`
  - `TEST` (function, line 46) `TEST(dns_zone_put_any_class_is_invalid)`
  - `TEST` (function, line 64) `TEST(dns_zone_put_any_type_is_invalid)`
  - `TEST` (function, line 111) `TEST(dns_zone_remove_rr_match_one)`
  - `TEST` (function, line 144) `TEST(dns_zone_remove_rr_different_payload)`
  - `TEST` (function, line 243) `TEST(dns_zone_lookup_match_a)`
  - `TEST` (function, line 265) `TEST(dns_zone_lookup_match_cname)`
  - `TEST` (function, line 287) `TEST(dns_zone_lookup_match_any)`
  - `TEST` (function, line 318) `TEST(dns_zone_lookup_match_any_apex)`
  - `TEST` (function, line 344) `TEST(dns_zone_lookup_match_nothing)`
  - `TEST` (function, line 364) `TEST(dns_zone_lookup_match_nothing_with_soa)`
- Depends on: `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dnssec-complex.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_random` (function, line 17) `static void prefix_random(const char *name, char **ret)`
  - `test_rr_lookup` (function, line 38) `static void test_rr_lookup(sd_bus *bus, const char *name, uint16_t type, const char *result)`
  - `test_hostname_lookup` (function, line 66) `static void test_hostname_lookup(sd_bus *bus, const char *name, int family, const char *result)`
  - `main` (function, line 97) `int main(int argc, char* argv[])`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/random-util.h`, `src/basic/string-util.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-locator.h`, `src/shared/dns-type.h`, `src/shared/resolved-def.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/resolve/test-dnssec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 16) `TEST(dnssec_verify_dns_key)`
  - `TEST` (function, line 89) `TEST(dnssec_verify_rfc8080_ed25519_example1)`
  - `TEST` (function, line 177) `TEST(dnssec_verify_rfc8080_ed25519_example2)`
  - `TEST` (function, line 265) `TEST(dnssec_verify_rfc6605_example1)`
  - `TEST` (function, line 352) `TEST(dnssec_verify_rfc6605_example2)`
  - `TEST` (function, line 446) `TEST(dnssec_verify_rrset)`
  - `TEST` (function, line 524) `TEST(dnssec_verify_rrset2)`
  - `TEST` (function, line 615) `TEST(dnssec_verify_rrset3)`
  - `TEST` (function, line 744) `TEST(dnssec_nsec3_hash)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/bitmap.h`, `src/shared/dns-answer.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`

## src/resolve/test-resolve-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 9) `int main(int argc, char **argv)`
- Depends on: `src/resolve/resolved-dns-dnssec.h`, `src/shared/dns-packet.h`, `src/shared/dns-type.h`, `src/shared/test-tables.h`, `src/shared/tests.h`

## src/resolve/test-resolved-dummy-server.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server_recv` (function, line 24) `static int server_recv(int fd, DnsPacket **ret)`
  - `CMSG_FOREACH` (function, line 78) `CMSG_FOREACH(cmsg, &mh)`
  - `server_ipv4_send` (function, line 146) `static int server_ipv4_send(
                int fd,
                const struct in_addr *destin...`
  - `make_reply_packet` (function, line 178) `static int make_reply_packet(DnsPacket *packet, DnsPacket **ret)`
  - `reply_append_edns` (function, line 200) `static int reply_append_edns(DnsPacket *packet, DnsPacket *reply, const char *extra_text, size_t ...`
  - `server_fail` (function, line 321) `static void server_fail(DnsPacket *packet, DnsPacket *reply, int rcode)`
  - `server_handle_edns_bogus_dnssec` (function, line 329) `static int server_handle_edns_bogus_dnssec(DnsPacket *packet, DnsPacket *reply)`
  - `server_handle_edns_extra_text` (function, line 336) `static int server_handle_edns_extra_text(DnsPacket *packet, DnsPacket *reply)`
  - `server_handle_edns_invalid_code` (function, line 343) `static int server_handle_edns_invalid_code(DnsPacket *packet, DnsPacket *reply, const char *extra...`
  - `server_handle_edns_code_zero` (function, line 351) `static int server_handle_edns_code_zero(DnsPacket *packet, DnsPacket *reply)`
  - `on_dns_packet` (function, line 359) `static int on_dns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `run` (function, line 418) `static int run(int argc, char *argv[])`
  - `ADVERTISE_DATAGRAM_SIZE_MAX` (macro, line 21) `#define ADVERTISE_DATAGRAM_SIZE_MAX`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-type.h`, `src/shared/main-func.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/resolve/test-resolved-etc-hosts.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 18) `TEST(parse_etc_hosts_system)`
  - `set_contains` (function, line 38) `set_contains(_set, in_addr_4(_address_str))

#define has_6(_set, ...)                            ...`
  - `test_parse_file_one` (function, line 140) `static void test_parse_file_one(const char *fname)`
  - `TEST` (function, line 150) `TEST(parse_file)`
  - `in_addr_4` (macro, line 31) `#define in_addr_4(_address_str)`
  - `in_addr_6` (macro, line 34) `#define in_addr_6(...)`
  - `has_4` (macro, line 37) `#define has_4(_set, _address_str)`
  - `has_6` (macro, line 40) `#define has_6(_set, ...)`
- Depends on: `src/basic/argv-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/override/netinet/in.h`, `src/include/override/sys/socket.h`, `src/resolve/resolved-etc-hosts.h`, `src/shared/tests.h`

## src/resolve/test-resolved-link.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LinkAllocEnv` (struct, line 137)
  - `manager` (type_alias, line 136) `typedef struct LinkAllocEnv { Manager manager;`
  - `link_alloc_env_teardown` (function, line 150) `static void link_alloc_env_teardown(LinkAllocEnv *env)`
  - `link_alloc_env_setup` (function, line 159) `static void link_alloc_env_setup(LinkAllocEnv *env, int family, DnsServerType server_type)`
  - `TEST` (function, line 194) `TEST(link_allocate_scopes_resets_manager_dns_server)`
  - `TEST` (function, line 223) `TEST(link_allocate_scopes_unicast)`
  - `TEST` (function, line 255) `TEST(link_allocate_scopes_llmnr_ipv4)`
  - `TEST` (function, line 276) `TEST(link_allocate_scopes_llmnr_ipv6)`
  - `TEST` (function, line 297) `TEST(link_allocate_scopes_mdns_ipv4)`
  - `TEST` (function, line 318) `TEST(link_allocate_scopes_mdns_ipv6)`
- Depends on: `src/include/uapi/linux/if.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/resolve/test-resolved-packet.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 12) `TEST(dns_packet_new)`
  - `TEST` (function, line 31) `TEST(naptr)`
  - `DNS_ANSWER_FOREACH` (function, line 195) `DNS_ANSWER_FOREACH(rr, p->answer)`
- Depends on: `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-resolved-stream.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `receive_and_check_question` (function, line 60) `static void receive_and_check_question(int fd, const uint8_t *expected_question,
                ...`
  - `send_answer` (function, line 76) `static void send_answer(int fd, const uint8_t *answer, size_t answer_size)`
  - `send_answers_together` (function, line 82) `static void send_answers_together(int fd,
                                  const uint8_t *answer...`
  - `server_handle` (function, line 94) `static void server_handle(int fd)`
  - `tcp_dns_server` (function, line 107) `static void *tcp_dns_server(void *p)`
  - `assert_se` (function, line 111) `assert_se(setsockopt(bindfd, SOL_SOCKET, SO_REUSEADDR, &(int)`
  - `tls_dns_server` (function, line 123) `static void *tls_dns_server(void *p)`
  - `send_simple_question` (function, line 180) `static void send_simple_question(DnsStream *stream, uint16_t type)`
  - `on_stream_packet` (function, line 198) `static int on_stream_packet(DnsStream *stream, DnsPacket *p)`
  - `on_stream_complete_do_nothing` (function, line 204) `static int on_stream_complete_do_nothing(DnsStream *s, int error)`
  - `test_dns_stream` (function, line 208) `static void test_dns_stream(bool tls)`
  - `try_isolate_network` (function, line 329) `static int try_isolate_network(void)`
  - `main` (function, line 377) `int main(int argc, char **argv)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/override/net/if.h`, `src/include/override/signal.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`
