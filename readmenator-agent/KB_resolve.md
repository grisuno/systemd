# Subsystem: resolve

## src/resolve/fuzz-dns-packet.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 5) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 11) `fuzz_setup_logging();`
  - `assert_se` (function, line 13) `assert_se(dns_packet_new(&p, DNS_PROTOCOL_DNS, 0, DNS_PACKET_SIZE_MAX) >= 0);`
  - `memzero` (function, line 20) `memzero(DNS_PACKET_DATA(p) + size, DNS_PACKET_HEADER_SIZE - size);`
- Depends on: `src/fuzz/fuzz.h`, `src/shared/dns-packet.h`

## src/resolve/fuzz-etc-hosts.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 10) `fuzz_setup_logging();`
  - `assert_se` (function, line 14) `assert_se(f);`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/resolve/resolved-etc-hosts.h`

## src/resolve/fuzz-resource-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 22) `fuzz_setup_logging();`
  - `assert_se` (function, line 24) `assert_se(copy = dns_resource_record_copy(rr));`
- Depends on: `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/fuzz/fuzz.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/systemd/sd-json.h`

## src/resolve/resolvconf-compat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupType` (enum, line 17)
  - `resolvconf_help` (function, line 22) `static int resolvconf_help(void)`
  - `parse_nameserver` (function, line 56) `static int parse_nameserver(const char *string)`
  - `parse_search_domain` (function, line 79) `static int parse_search_domain(const char *string)`
  - `parse_stdin` (function, line 102) `static int parse_stdin(LookupType lookup_type)`
  - `resolvconf_parse_argv` (function, line 171) `int resolvconf_parse_argv(int argc, char *argv[])`
  - `printf` (function, line 30) `printf("%1$s -a INTERFACE < FILE\n" "%1$s -d INTERFACE\n" "\n" "Register DNS server and domain configuration with systemd-resolved.\n\n" " -h --help Show this help\n" " --version Show package version\`
  - `assert` (function, line 59) `assert(string);`
  - `log_syntax` (function, line 133) `log_syntax(NULL, LOG_DEBUG, "stdin", n, 0, "Ignoring resolv.conf line: %s", line);`
  - `assert_not_reached` (function, line 153) `default: assert_not_reached();`
  - `version` (function, line 212) `case ARG_VERSION: return version();`
  - `log_debug` (function, line 240) `log_debug("Switch -%c ignored.", c);`
  - `log_info` (function, line 246) `log_info("Switch -%c ignored.", c);`
  - `log_error_errno` (function, line 257) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Switch -%c not supported.", c);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/resolve/resolvconf-compat.h`, `src/resolve/resolvectl.h`, `src/shared/pretty-print.h`

## src/resolve/resolvconf-compat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolvconf_parse_argv` (function, line 3) `int resolvconf_parse_argv(int argc, char *argv[]);`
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
  - `acquire_bus` (function, line 124) `static int acquire_bus(sd_bus **ret)`
  - `ifname_mangle_full` (function, line 140) `int ifname_mangle_full(const char *s, bool drop_protocol_specifier)`
  - `print_source` (function, line 210) `static void print_source(uint64_t flags, usec_t rtt)`
  - `print_ifindex_comment` (function, line 250) `static void print_ifindex_comment(int printed_so_far, int ifindex)`
  - `resolve_host_error` (function, line 266) `static int resolve_host_error(const char *name, int r, const sd_bus_error *error)`
  - `resolve_host` (function, line 273) `static int resolve_host(sd_bus *bus, const char *name)`
  - `resolve_address` (function, line 372) `static int resolve_address(sd_bus *bus, int family, const union in_addr_union *address, int ifindex)`
  - `output_rr_packet` (function, line 469) `static int output_rr_packet(const void *d, size_t l, int ifindex)`
  - `idna_candidate` (function, line 518) `static int idna_candidate(const char *name, char **ret)`
  - `single_label_nonsynthetic` (function, line 537) `static bool single_label_nonsynthetic(const char *name)`
  - `resolve_record` (function, line 560) `static int resolve_record(sd_bus *bus, const char *name, uint16_t class, uint16_t type, bool warn...`
  - `resolve_rfc4501` (function, line 679) `static int resolve_rfc4501(sd_bus *bus, const char *name)`
  - `verb_query` (function, line 789) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 801) `else
                STRV_FOREACH(p, strv_skip(argv, 1))`
  - `resolve_service` (function, line 820) `static int resolve_service(sd_bus *bus, const char *name, const char *type, const char *domain)`
  - `verb_service` (function, line 999) `static int verb_service(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `resolve_openpgp` (function, line 1020) `static int resolve_openpgp(sd_bus *bus, const char *address)`
  - `verb_openpgp` (function, line 1081) `static int verb_openpgp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `resolve_tlsa` (function, line 1102) `static int resolve_tlsa(sd_bus *bus, const char *family, const char *address)`
  - `service_family_is_valid` (function, line 1134) `static bool service_family_is_valid(const char *s)`
  - `verb_tlsa` (function, line 1138) `static int verb_tlsa(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_statistics` (function, line 1165) `static int verb_show_statistics(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reset_statistics` (function, line 1330) `static int verb_reset_statistics(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_flush_caches` (function, line 1355) `static int verb_flush_caches(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reset_server_features` (function, line 1371) `static int verb_reset_server_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `status_print_strv` (function, line 1387) `static int status_print_strv(DNSConfiguration *c,  char **p)`
  - `STRV_FOREACH` (function, line 1402) `STRV_FOREACH(i, p)`
  - `status_print_string` (function, line 1420) `static void status_print_string(DNSConfiguration *c, const char *p)`
  - `status_print_header` (function, line 1440) `static void status_print_header(DNSConfiguration *c)`
  - `dump_list` (function, line 1458) `static int dump_list(Table *table, const char *field, char * const *l)`
  - `strv_extend_extended_bool` (function, line 1473) `static int strv_extend_extended_bool(char ***strv, const char *name, const char *value)`
  - `status_json_filter_fields` (function, line 1485) `static int status_json_filter_fields(sd_json_variant **configuration, StatusMode mode)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1498) `JSON_VARIANT_ARRAY_FOREACH(w, *configuration)`
  - `status_json_filter_links` (function, line 1515) `static int status_json_filter_links(sd_json_variant **configuration, char **links)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1534) `JSON_VARIANT_ARRAY_FOREACH(w, *configuration)`
  - `varlink_dump_dns_configuration` (function, line 1559) `static int varlink_dump_dns_configuration(sd_json_variant **ret)`
  - `format_dns_server_one` (function, line 1585) `static int format_dns_server_one(DNSConfiguration *configuration, DNSServer *s, char **ret)`
  - `format_dns_servers` (function, line 1613) `static int format_dns_servers(DNSConfiguration *configuration, OrderedSet *servers, char ***ret)`
  - `ORDERED_SET_FOREACH` (function, line 1621) `ORDERED_SET_FOREACH(s, servers)`
  - `format_search_domains` (function, line 1636) `static int format_search_domains(DNSConfiguration *configuration, OrderedSet *domains, char ***ret)`
  - `ORDERED_SET_FOREACH` (function, line 1644) `ORDERED_SET_FOREACH(d, domains)`
  - `format_protocol_status` (function, line 1665) `static int format_protocol_status(DNSConfiguration *configuration, char ***ret)`
  - `format_scopes_string` (function, line 1700) `static int format_scopes_string(DNSConfiguration *configuration, char **ret)`
  - `SET_FOREACH` (function, line 1712) `SET_FOREACH(scope, configuration->dns_scopes)`
  - `print_configuration` (function, line 1741) `static int print_configuration(DNSConfiguration *configuration, StatusMode mode, bool *empty_line)`
  - `status_full` (function, line 1902) `static int status_full(StatusMode mode, char **links)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1927) `JSON_VARIANT_ARRAY_FOREACH(w, v)`
  - `ORDERED_SET_FOREACH` (function, line 1956) `ORDERED_SET_FOREACH(c, link_configs)`
  - `ORDERED_SET_FOREACH` (function, line 1961) `ORDERED_SET_FOREACH(c, delegate_configs)`
  - `status_all` (function, line 1970) `static int status_all(StatusMode mode)`
  - `status_ifindex` (function, line 1974) `static int status_ifindex(int ifindex, StatusMode mode)`
  - `verb_status` (function, line 1987) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_dns` (function, line 1991) `static int call_dns(sd_bus *bus, char **dns, const BusLocator *locator, sd_bus_error *error, bool...`
  - `verb_dns` (function, line 2064) `static int verb_dns(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_domain` (function, line 2103) `static int call_domain(sd_bus *bus, char **domain, const BusLocator *locator, sd_bus_error *error)`
  - `verb_domain` (function, line 2149) `static int verb_domain(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_default_route` (function, line 2188) `static int verb_default_route(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_llmnr` (function, line 2232) `static int verb_llmnr(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_mdns` (function, line 2290) `static int verb_mdns(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dns_over_tls` (function, line 2354) `static int verb_dns_over_tls(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dnssec` (function, line 2400) `static int verb_dnssec(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `call_nta` (function, line 2440) `static int call_nta(sd_bus *bus, char **nta, const BusLocator *locator,  sd_bus_error *error)`
  - `verb_nta` (function, line 2461) `static int verb_nta(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_revert_link` (function, line 2519) `static int verb_revert_link(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_log_level` (function, line 2556) `static int verb_log_level(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_question` (function, line 2569) `static int print_question(char prefix, const char *color, sd_json_variant *question)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2575) `JSON_VARIANT_ARRAY_FOREACH(q, question)`
  - `print_answer` (function, line 2596) `static int print_answer(sd_json_variant *answer)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2600) `JSON_VARIANT_ARRAY_FOREACH(a, answer)`
  - `monitor_query_params_done` (function, line 2651) `static void monitor_query_params_done(MonitorQueryParams *p)`
  - `monitor_query_dump` (function, line 2659) `static void monitor_query_dump(sd_json_variant *v)`
  - `monitor_reply` (function, line 2711) `static int monitor_reply(
                sd_varlink *link,
                sd_json_variant *para...`
  - `verb_monitor` (function, line 2752) `static int verb_monitor(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `dump_cache_item` (function, line 2801) `static int dump_cache_item(sd_json_variant *item)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2834) `JSON_VARIANT_ARRAY_FOREACH(i, item_info.rrs)`
  - `dump_cache_scope` (function, line 2860) `static int dump_cache_scope(sd_json_variant *scope)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2910) `JSON_VARIANT_ARRAY_FOREACH(i, scope_info.cache)`
  - `verb_show_cache` (function, line 2926) `static int verb_show_cache(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2957) `JSON_VARIANT_ARRAY_FOREACH(i, d)`
  - `dump_server_state` (function, line 2969) `static int dump_server_state(sd_json_variant *server)`
  - `verb_show_server_state` (function, line 3106) `static int verb_show_server_state(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 3137) `JSON_VARIANT_ARRAY_FOREACH(i, d)`
  - `help_protocol_types` (function, line 3149) `static void help_protocol_types(void)`
  - `help_dns_types` (function, line 3161) `static void help_dns_types(void)`
  - `help_dns_classes` (function, line 3168) `static void help_dns_classes(void)`
  - `compat_help` (function, line 3175) `static int compat_help(void)`
  - `native_help` (function, line 3234) `static int native_help(void)`
  - `verb_help` (function, line 3313) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `compat_parse_argv` (function, line 3317) `static int compat_parse_argv(int argc, char *argv[])`
  - `native_parse_argv` (function, line 3632) `static int native_parse_argv(int argc, char *argv[])`
  - `native_main` (function, line 3910) `static int native_main(int argc, char *argv[])`
  - `translate` (function, line 3942) `static int translate(const char *verb, const char *single_arg, size_t num_args, char **args)`
  - `compat_main` (function, line 3962) `static int compat_main(int argc, char *argv[])`
  - `run` (function, line 4059) `static int run(int argc, char **argv)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 91) `STATIC_DESTRUCTOR_REGISTER(arg_ifname, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 122) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(status_mode_json_field, StatusMode);`
  - `assert` (function, line 128) `assert(ret);`
  - `log_warning` (function, line 181) `log_warning("Found multiple interfaces (%s) matching with '%s'. Using '%s' (ifindex=%i).", strna(joined), s, found[0], ifindex_longest_name);`
  - `log_debug_errno` (function, line 198) `log_debug_errno(r, "Interface '%s' not found, but -f specified, ignoring: %m", s);`
  - `log_error_errno` (function, line 201) `return log_error_errno(r, "Failed to resolve interface \"%s\": %m", s);`
  - `free_and_strdup_warn` (function, line 208) `return free_and_strdup_warn(&arg_ifname, found ? found[0] : s);`
  - `printf` (function, line 220) `printf("\n%s-- Information acquired via", ansi_grey());`
  - `FORMAT_TIMESPAN` (function, line 232) `FORMAT_TIMESPAN(rtt, 100), ansi_normal(), ansi_grey(), yes_no(flags & SD_RESOLVED_AUTHENTICATED), yes_no(flags & SD_RESOLVED_CONFIDENTIAL), ansi_normal());`
  - `log_debug` (function, line 287) `log_debug("Resolving %s (family %s, interface %s).", name, af_to_name(arg_family) ?: "*", isempty(arg_ifname) ? "*" : arg_ifname);`
  - `assert_cc` (function, line 314) `assert_cc(sizeof(int) == sizeof(int32_t));`
  - `sd_bus_error_free` (function, line 320) `sd_bus_error_free(&error);`
  - `ansi_highlight` (function, line 341) `ansi_highlight(), pretty, ansi_normal());`
  - `fputc` (function, line 344) `fputc('\n', stdout);`
  - `fwrite` (function, line 502) `fwrite(data, 1, k, stdout);`
  - `log_warning_errno` (function, line 554) `log_warning_errno(r, "Failed to determine the hostname: %m");`
  - `fflush` (function, line 666) `fflush(stdout);`
  - `fprintf` (function, line 667) `fprintf(stderr, "\n%s" "WARNING: The resources shown contain cryptographic key data which could not be\n" " authenticated. It is not suitable to authenticate any communication.\n" " This is usually in`
  - `RET_GATHER` (function, line 813) `else RET_GATHER(ret, resolve_host(bus, *p));`
  - `strshorten` (function, line 1039) `strshorten(hashed, 56);`
  - `STR_IN_SET` (function, line 1136) `return STR_IN_SET(s, "tcp", "udp", "sctp");`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 1182) `SD_JSON_BUILD_PAIR_BOOLEAN("allowInteractiveAuthentication", arg_ask_password));`
  - `strv_extendf` (function, line 1482) `return strv_extendf(strv, "%s=%s", name, value ?: "???");`
  - `JSON_BUILD_PAIR_VARIANT_NON_NULL` (function, line 1504) `JSON_BUILD_PAIR_VARIANT_NON_NULL("ifname", sd_json_variant_by_key(w, "ifname")), JSON_BUILD_PAIR_VARIANT_NON_NULL("ifindex", sd_json_variant_by_key(w, "ifindex")), JSON_BUILD_PAIR_VARIANT_NON_NULL("de`
  - `JSON_VARIANT_REPLACE` (function, line 1511) `JSON_VARIANT_REPLACE(*configuration, TAKE_PTR(v));`
  - `TAKE_PTR` (function, line 1580) `TAKE_PTR(reply);`
  - `pager_open` (function, line 1747) `pager_open(arg_pager_flags);`
  - `sd_json_variant_dump` (function, line 1920) `return sd_json_variant_dump(v, arg_json_format_flags, /* f= */ NULL, /* prefix= */ NULL);`
  - `sd_bus_call` (function, line 2146) `return sd_bus_call(bus, req, 0, error, NULL);`
  - `verb_log_control_common` (function, line 2566) `return verb_log_control_common(bus, "org.freedesktop.resolve1", argv[0], argc == 2 ? argv[1] : NULL);`
  - `sd_json_variant_unref` (function, line 2654) `sd_json_variant_unref(p->question);`
  - `puts` (function, line 2706) `puts("");`
  - `log_error` (function, line 2727) `else log_error("Varlink error: %s", error_id);`
  - `assert_se` (function, line 3024) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `DUMP_STRING_TABLE` (function, line 3165) `DUMP_STRING_TABLE(dns_type, int, _DNS_TYPE_MAX);`
  - `version` (function, line 3389) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 3506) `SET_FLAG(arg_flags, SD_RESOLVED_NO_CNAME, r == 0);`
  - `assert_not_reached` (function, line 3604) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 3939) `return dispatch_verb(argc, argv, verbs, /* userdata= */ NULL);`
  - `setlocale` (function, line 4063) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 4065) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 4083) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/format-ifname.h`, `src/basic/hostname-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolvconf-compat.h`, `src/resolve/resolvectl.h`, `src/resolve/resolved-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/dns-configuration.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/shared/verb-log-control.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-varlink.h`

## src/resolve/resolvectl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExecutionMode` (enum, line 6)
  - `ifname_mangle` (function, line 29) `static inline int ifname_mangle(const char *s)`
  - `ifname_resolvconf_mangle` (function, line 32) `static inline int ifname_resolvconf_mangle(const char *s)`
  - `ifname_mangle_full` (function, line 27) `int ifname_mangle_full(const char *s, bool drop_protocol_specifier);`
  - `arg_mode` (variable, line 21) `extern ExecutionMode arg_mode;`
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
  - `dns_query_new_for_bus` (function, line 47) `static int dns_query_new_for_bus(
                Manager *m,
                DnsQuery **ret,
   ...`
  - `query_on_bus_track` (function, line 65) `static int query_on_bus_track(sd_bus_track *t, void *userdata)`
  - `dns_query_bus_track` (function, line 78) `static int dns_query_bus_track(DnsQuery *q, sd_bus_message *m)`
  - `dns_query_steal_request` (function, line 97) `static sd_bus_message *dns_query_steal_request(DnsQuery *q)`
  - `_sd_printf_` (function, line 108) `_sd_printf_(3, 4) static int reply_method_errorf(
                DnsQuery *query,
              ...`
  - `_sd_printf_` (function, line 132) `_sd_printf_(3, 4) static int reply_method_errnof(
                DnsQuery *query,
              ...`
  - `reply_query_state` (function, line 159) `static int reply_query_state(DnsQuery *q)`
  - `append_address` (function, line 247) `static int append_address(sd_bus_message *reply, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_hostname_complete` (function, line 287) `static void bus_method_resolve_hostname_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 327) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `parse_as_address` (function, line 379) `static int parse_as_address(sd_bus_message *m, int ifindex, const char *hostname, int family, uin...`
  - `bus_client_log` (function, line 444) `void bus_client_log(sd_bus_message *m, const char *what)`
  - `bus_method_resolve_hostname` (function, line 469) `static int bus_method_resolve_hostname(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_resolve_address_complete` (function, line 535) `static void bus_method_resolve_address_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 573) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_address` (function, line 618) `static int bus_method_resolve_address(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_message_append_rr` (function, line 676) `static int bus_message_append_rr(sd_bus_message *m, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_record_complete` (function, line 704) `static void bus_method_resolve_record_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 743) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_record` (function, line 780) `static int bus_method_resolve_record(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `append_srv` (function, line 852) `static int append_srv(DnsQuery *q, sd_bus_message *reply, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 869) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 885) `DNS_ANSWER_FOREACH(zz, aux->answer)`
  - `LIST_FOREACH` (function, line 927) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 944) `DNS_ANSWER_FOREACH_IFINDEX(zz, ifindex, aux->answer)`
  - `append_txt` (function, line 984) `static int append_txt(sd_bus_message *reply, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 994) `LIST_FOREACH(items, i, rr->txt.items)`
  - `resolve_service_all_complete` (function, line 1007) `static void resolve_service_all_complete(DnsQuery *query)`
  - `LIST_FOREACH` (function, line 1028) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 1088) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 1120) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `resolve_service_hostname_complete` (function, line 1164) `static void resolve_service_hostname_complete(DnsQuery *q)`
  - `resolve_service_hostname` (function, line 1184) `static int resolve_service_hostname(DnsQuery *q, DnsResourceRecord *rr, int ifindex)`
  - `bus_method_resolve_service_complete` (function, line 1230) `static void bus_method_resolve_service_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 1260) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `bus_method_resolve_service` (function, line 1311) `static int bus_method_resolve_service(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_dns_server_append` (function, line 1390) `int bus_dns_server_append(
                sd_bus_message *reply,
                DnsServer *s,
 ...`
  - `bus_property_get_dns_servers_internal` (function, line 1448) `static int bus_property_get_dns_servers_internal(
                sd_bus *bus,
                co...`
  - `LIST_FOREACH` (function, line 1468) `LIST_FOREACH(servers, s, m->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1474) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, s, l->dns_servers)`
  - `bus_property_get_dns_servers` (function, line 1484) `static int bus_property_get_dns_servers(
                sd_bus *bus,
                const char ...`
  - `bus_property_get_dns_servers_ex` (function, line 1495) `static int bus_property_get_dns_servers_ex(
                sd_bus *bus,
                const ch...`
  - `bus_property_get_fallback_dns_servers_internal` (function, line 1506) `static int bus_property_get_fallback_dns_servers_internal(
                sd_bus *bus,
         ...`
  - `LIST_FOREACH` (function, line 1525) `LIST_FOREACH(servers, s, *f)`
  - `bus_property_get_fallback_dns_servers` (function, line 1534) `static int bus_property_get_fallback_dns_servers(
                sd_bus *bus,
                co...`
  - `bus_property_get_fallback_dns_servers_ex` (function, line 1545) `static int bus_property_get_fallback_dns_servers_ex(
                sd_bus *bus,
               ...`
  - `bus_property_get_current_dns_server_internal` (function, line 1556) `static int bus_property_get_current_dns_server_internal(
                sd_bus *bus,
           ...`
  - `bus_property_get_current_dns_server` (function, line 1576) `static int bus_property_get_current_dns_server(
                sd_bus *bus,
                cons...`
  - `bus_property_get_current_dns_server_ex` (function, line 1587) `static int bus_property_get_current_dns_server_ex(
                sd_bus *bus,
                c...`
  - `bus_property_get_domains` (function, line 1598) `static int bus_property_get_domains(
                sd_bus *bus,
                const char *pat...`
  - `LIST_FOREACH` (function, line 1617) `LIST_FOREACH(domains, d, m->search_domains)`
  - `HASHMAP_FOREACH` (function, line 1623) `HASHMAP_FOREACH(l, m->links)`
  - `LIST_FOREACH` (function, line 1625) `LIST_FOREACH(domains, d, l->search_domains)`
  - `bus_property_get_transaction_statistics` (function, line 1634) `static int bus_property_get_transaction_statistics(
                sd_bus *bus,
                ...`
  - `bus_property_get_cache_statistics` (function, line 1652) `static int bus_property_get_cache_statistics(
                sd_bus *bus,
                const ...`
  - `LIST_FOREACH` (function, line 1666) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `bus_property_get_dnssec_statistics` (function, line 1675) `static int bus_property_get_dnssec_statistics(
                sd_bus *bus,
                const...`
  - `bus_property_get_resolv_conf_mode` (function, line 1700) `static int bus_property_get_resolv_conf_mode(
                sd_bus *bus,
                const ...`
  - `bus_method_reset_statistics` (function, line 1722) `static int bus_method_reset_statistics(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `get_any_link` (function, line 1734) `static int get_any_link(Manager *m, int ifindex, Link **ret, sd_bus_error *error)`
  - `call_link_method` (function, line 1748) `static int call_link_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handler...`
  - `bus_method_set_link_dns_servers` (function, line 1767) `static int bus_method_set_link_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers_ex` (function, line 1771) `static int bus_method_set_link_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `bus_method_set_link_domains` (function, line 1775) `static int bus_method_set_link_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_default_route` (function, line 1779) `static int bus_method_set_link_default_route(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_method_set_link_llmnr` (function, line 1783) `static int bus_method_set_link_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_mdns` (function, line 1787) `static int bus_method_set_link_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dns_over_tls` (function, line 1791) `static int bus_method_set_link_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `bus_method_set_link_dnssec` (function, line 1795) `static int bus_method_set_link_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dnssec_negative_trust_anchors` (function, line 1799) `static int bus_method_set_link_dnssec_negative_trust_anchors(sd_bus_message *message, void *userd...`
  - `bus_method_revert_link` (function, line 1803) `static int bus_method_revert_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_get_link` (function, line 1807) `static int bus_method_get_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_flush_caches` (function, line 1830) `static int bus_method_flush_caches(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reset_server_features` (function, line 1842) `static int bus_method_reset_server_features(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `dnssd_registered_service_on_bus_track` (function, line 1855) `static int dnssd_registered_service_on_bus_track(sd_bus_track *t, void *userdata)`
  - `bus_method_register_service` (function, line 1866) `static int bus_method_register_service(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `call_dnssd_method` (function, line 2042) `static int call_dnssd_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handle...`
  - `bus_method_unregister_service` (function, line 2069) `static int bus_method_unregister_service(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `bus_method_get_delegate` (function, line 2077) `static int bus_method_get_delegate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_list_delegates` (function, line 2100) `static int bus_method_list_delegates(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2117) `HASHMAP_FOREACH(d, m->delegates)`
  - `match_prepare_for_sleep` (function, line 2296) `static int match_prepare_for_sleep(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_connect_bus` (function, line 2323) `int manager_connect_bus(Manager *m)`
  - `manager_send_changed_strv` (function, line 2365) `int manager_send_changed_strv(Manager *manager, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 45) `BUS_DEFINE_PROPERTY_GET_ENUM(bus_property_get_resolve_support, resolve_support, ResolveSupport);`
  - `assert` (function, line 68) `assert(t);`
  - `log_debug` (function, line 73) `log_debug("Client of active query vanished, aborting query.");`
  - `dns_query_complete` (function, line 75) `dns_query_complete(q, DNS_TRANSACTION_ABORTED);`
  - `TAKE_PTR` (function, line 106) `return TAKE_PTR(q->bus_request);`
  - `va_start` (function, line 125) `va_start(ap, format);`
  - `va_end` (function, line 128) `va_end(ap);`
  - `reply_method_errorf` (function, line 164) `case DNS_TRANSACTION_NO_SERVERS: return reply_method_errorf(q, BUS_ERROR_NO_NAME_SERVERS, "No appropriate name servers or networks for name found");`
  - `reply_method_errnof` (function, line 176) `case DNS_TRANSACTION_ERRNO: return reply_method_errnof(q, q->answer_errno, "Lookup failed due to system error: %m");`
  - `sd_bus_error_setf` (function, line 227) `sd_bus_error_setf(&error, n, "Could not resolve '%s', server or network returned error: %s%s%s%s%s%s", dns_query_string(q), rc, q->answer_ede_rcode >= 0 ? " (" : "", q->answer_ede_rcode >= 0 ? FORMAT_`
  - `sd_bus_reply_method_error` (function, line 235) `return sd_bus_reply_method_error(req, &error);`
  - `assert_not_reached` (function, line 238) `case DNS_TRANSACTION_NULL: case DNS_TRANSACTION_PENDING: case DNS_TRANSACTION_VALIDATING: case DNS_TRANSACTION_SUCCESS: default: assert_not_reached();`
  - `dns_query_reply_flags_make` (function, line 366) `dns_query_reply_flags_make(q));`
  - `log_error_errno` (function, line 375) `log_error_errno(r, "Failed to send hostname reply: %m");`
  - `SD_RESOLVED_FLAGS_MAKE` (function, line 437) `SD_RESOLVED_FLAGS_MAKE(dns_synthesize_protocol(flags), ff, true, true) | SD_RESOLVED_SYNTHETIC);`
  - `sd_bus_send` (function, line 441) `return sd_bus_send(sd_bus_message_get_bus(m), reply, NULL);`
  - `assert_cc` (function, line 480) `assert_cc(sizeof(int) == sizeof(int32_t));`
  - `IN_ADDR_TO_STRING` (function, line 597) `IN_ADDR_TO_STRING(q->request_family, &q->request_address));`
  - `sd_bus_message_close_container` (function, line 701) `return sd_bus_message_close_container(m);`
  - `sd_bus_message_append` (function, line 1404) `else return sd_bus_message_append(reply, "(iiay)", 0, AF_UNSPEC, 0);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 1697) `static BUS_DEFINE_PROPERTY_GET(bus_property_get_dnssec_supported, "b", Manager, manager_dnssec_supported);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 1698) `static BUS_DEFINE_PROPERTY_GET2(bus_property_get_dnssec_mode, "s", Manager, manager_get_dnssec_mode, dnssec_mode_to_string);`
  - `log_warning_errno` (function, line 1716) `log_warning_errno(r, "Failed to test /etc/resolv.conf mode, ignoring: %m");`
  - `dns_manager_reset_statistics` (function, line 1729) `dns_manager_reset_statistics(m);`
  - `sd_bus_reply_method_return` (function, line 1731) `return sd_bus_reply_method_return(message, NULL);`
  - `handler` (function, line 1764) `return handler(message, l, error);`
  - `manager_flush_caches` (function, line 1837) `manager_flush_caches(m, LOG_INFO);`
  - `manager_reset_server_features` (function, line 1851) `manager_reset_server_features(m);`
  - `dnssd_registered_service_free` (function, line 1862) `dnssd_registered_service_free(s);`
  - `LIST_INSERT_AFTER` (function, line 1964) `LIST_INSERT_AFTER(items, txt_data->txts, last, i);`
  - `LIST_PREPEND` (function, line 1981) `LIST_PREPEND(items, service->txt_data_items, txt_data);`
  - `manager_refresh_rrs` (function, line 2037) `manager_refresh_rrs(m);`
  - `sd_bus_message_send` (function, line 2132) `return sd_bus_message_send(reply);`
  - `bus_log_parse_error` (function, line 2305) `bus_log_parse_error(r);`
  - `manager_verify_all` (function, line 2319) `manager_verify_all(m);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-delegate-bus.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnssd-bus.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link-bus.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_connect_bus` (function, line 7) `int manager_connect_bus(Manager *m);`
  - `manager_send_changed_strv` (function, line 9) `int manager_send_changed_strv(Manager *manager, char **properties);`
  - `bus_dns_server_append` (function, line 11) `int bus_dns_server_append(sd_bus_message *reply, DnsServer *s, bool with_ifindex, bool extended);`
  - `bus_property_get_resolve_support` (function, line 12) `int bus_property_get_resolve_support(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `bus_client_log` (function, line 15) `void bus_client_log(sd_bus_message *m, const char *what);`
  - `manager_object` (variable, line 5) `extern const BusObjectImplementation manager_object;`
  - `manager_send_changed` (macro, line 10) `#define manager_send_changed(manager, ...)`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved.c`

## src/resolve/resolved-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ProcCmdlineInfo` (struct, line 201)
  - `config_parse_dns_servers` (function, line 20) `int config_parse_dns_servers(
                const char *unit,
                const char *filen...`
  - `config_parse_search_domains` (function, line 62) `int config_parse_search_domains(
                const char *unit,
                const char *fi...`
  - `config_parse_dns_stub_listener_extra` (function, line 101) `int config_parse_dns_stub_listener_extra(
                const char *unit,
                const...`
  - `read_credentials` (function, line 167) `static void read_credentials(Manager *m)`
  - `proc_cmdline_callback` (function, line 210) `static int proc_cmdline_callback(const char *key, const char *value, void *data)`
  - `read_proc_cmdline` (function, line 257) `static void read_proc_cmdline(Manager *m)`
  - `manager_parse_config_file` (function, line 267) `int manager_parse_config_file(Manager *m)`
  - `config_parse_record_types` (function, line 306) `int config_parse_record_types(
                const char *unit,
                const char *file...`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 18) `DEFINE_CONFIG_PARSE_ENUM(config_parse_dns_stub_listener_mode, dns_stub_listener_mode, DnsStubListenerMode);`
  - `assert` (function, line 35) `assert(filename);`
  - `log_syntax` (function, line 47) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse DNS server string '%s', ignoring.", rvalue);`
  - `TAKE_PTR` (function, line 162) `TAKE_PTR(stub);`
  - `dns_server_unlink_all` (function, line 228) `dns_server_unlink_all(manager_get_first_dns_server(info->manager, DNS_SERVER_SYSTEM));`
  - `dns_search_domain_unlink_all` (function, line 244) `dns_search_domain_unlink_all(info->manager->search_domains);`
  - `log_warning` (function, line 293) `log_warning("DNSSEC option cannot be enabled or set to allow-downgrade when systemd-resolved is built without openssl. Turning off DNSSEC support.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/proc-cmdline.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/creds-util.h`, `src/shared/dns-type.h`, `src/shared/socket-netlink.h`

## src/resolve/resolved-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResolveConfigSource` (enum, line 6)
  - `manager_parse_config_file` (function, line 13) `int manager_parse_config_file(Manager *m);`
  - `resolved_gperf_lookup` (function, line 15) `const struct ConfigPerfItem* resolved_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 17) `CONFIG_PARSER_PROTOTYPE(config_parse_dns_servers);`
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
  - `mdns_maintenance_next_time` (function, line 62) `static usec_t mdns_maintenance_next_time(usec_t until, uint32_t ttl, DnsRecordTTLState ttl_state)`
  - `mdns_maintenance_jitter` (function, line 77) `static usec_t mdns_maintenance_jitter(uint32_t ttl)`
  - `mdns_maintenance_query_complete` (function, line 80) `static void mdns_maintenance_query_complete(DnsQuery *q)`
  - `mdns_maintenance_query` (function, line 105) `static int mdns_maintenance_query(sd_event_source *s, uint64_t usec, void *userdata)`
  - `dns_add_new_service` (function, line 157) `int dns_add_new_service(DnsServiceBrowser *sb, DnsResourceRecord *rr, int owner_family, int ifind...`
  - `dns_remove_service` (function, line 225) `void dns_remove_service(DnsServiceBrowser *sb, DnssdDiscoveredService *service)`
  - `dns_service_free` (function, line 233) `DnssdDiscoveredService *dns_service_free(DnssdDiscoveredService *service)`
  - `mdns_service_update` (function, line 249) `int mdns_service_update(DnssdDiscoveredService *service, DnsResourceRecord *rr, usec_t t, usec_t ...`
  - `dns_service_match_and_update` (function, line 269) `bool dns_service_match_and_update(DnssdDiscoveredService *services, DnsResourceRecord *rr, int ow...`
  - `LIST_FOREACH` (function, line 276) `LIST_FOREACH(dns_services, service, services)
                if (dns_resource_record_equal(servi...`
  - `dns_browse_services_purge` (function, line 290) `void dns_browse_services_purge(Manager *m, int family)`
  - `HASHMAP_FOREACH` (function, line 300) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `mdns_manage_services_answer` (function, line 318) `int mdns_manage_services_answer(DnsServiceBrowser *sb, DnsAnswer *answer, int owner_family)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 327) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `LIST_FOREACH` (function, line 397) `LIST_FOREACH(dns_services, service, sb->dns_services)`
  - `mdns_browser_revisit_cache` (function, line 482) `int mdns_browser_revisit_cache(DnsServiceBrowser *sb, int owner_family)`
  - `LIST_FOREACH` (function, line 492) `LIST_FOREACH(scopes, scope, sb->manager->dns_scopes)`
  - `mdns_notify_browsers_goodbye` (function, line 549) `int mdns_notify_browsers_goodbye(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 556) `HASHMAP_FOREACH(sb, scope->manager->dns_service_browsers)`
  - `mdns_notify_browsers_unsolicited_updates` (function, line 568) `int mdns_notify_browsers_unsolicited_updates(Manager *m, DnsAnswer *answer, int owner_family)`
  - `HASHMAP_FOREACH` (function, line 577) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `mdns_browse_service_query_complete` (function, line 595) `static void mdns_browse_service_query_complete(DnsQuery *q)`
  - `mdns_next_query_schedule` (function, line 624) `static int mdns_next_query_schedule(sd_event_source *s, uint64_t usec, void *userdata)`
  - `dns_browse_services_restart` (function, line 678) `void dns_browse_services_restart(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 686) `HASHMAP_FOREACH(sb, m->dns_service_browsers)`
  - `dns_subscribe_browse_service` (function, line 707) `int dns_subscribe_browse_service(
                Manager *m, sd_varlink *link, const char *domai...`
  - `dns_service_browser_free` (function, line 788) `DnsServiceBrowser *dns_service_browser_free(DnsServiceBrowser *sb)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 30) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(browse_service_update_event, BrowseServiceUpdateEvent);`
  - `assert` (function, line 39) `assert(current_delay <= 60 * 60 * USEC_PER_SEC);`
  - `usec_sub_unsigned` (function, line 70) `return usec_sub_unsigned(until, (100 - percent) * ttl * USEC_PER_SEC / 100);`
  - `random_u64_range` (function, line 78) `return random_u64_range(2 * ttl * USEC_PER_SEC / 100);`
  - `TAKE_PTR` (function, line 153) `TAKE_PTR(q);`
  - `LIST_PREPEND` (function, line 181) `LIST_PREPEND(dns_services, sb->dns_services, s);`
  - `usec_add` (function, line 213) `usec_add(next_time, jitter), /* accuracy= */ 0, mdns_maintenance_query, s);`
  - `LIST_REMOVE` (function, line 229) `LIST_REMOVE(dns_services, sb->dns_services, service);`
  - `dnssd_discovered_service_unref` (function, line 231) `dnssd_discovered_service_unref(service);`
  - `mfree` (function, line 244) `return mfree(service);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 247) `DEFINE_TRIVIAL_REF_UNREF_FUNC(DnssdDiscoveredService, dnssd_discovered_service, dns_service_free);`
  - `sd_event_source_set_time` (function, line 263) `return sd_event_source_set_time(service->schedule_event, usec_add(next_time, jitter));`
  - `log_error_errno` (function, line 337) `log_error_errno(r, "Failed to split DNS service name: %m");`
  - `log_debug` (function, line 362) `log_debug("Add into the list %s, %s, %s, %s, %d", strna(name), strna(type), strna(domain), strna(af_to_ipv4_ipv6(owner_family)), ifindex);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 372) `SD_JSON_BUILD_PAIR_STRING( "updateFlag", browse_service_update_event_to_string( BROWSE_SERVICE_UPDATE_ADDED)), SD_JSON_BUILD_PAIR_INTEGER("family", owner_family), SD_JSON_BUILD_PAIR_CONDITION( !isempt`
  - `sd_varlink_error_errno` (function, line 478) `finish: return sd_varlink_error_errno(sb->link, r);`
  - `dns_cache_prune` (function, line 500) `dns_cache_prune(&scope->cache);`
  - `assert_se` (function, line 631) `assert_se(sb = dns_service_browser_ref(userdata));`
  - `sd_varlink_set_userdata` (function, line 649) `sd_varlink_set_userdata(sb->link, q);`
  - `SET_FLAG` (function, line 657) `SET_FLAG(sb->flags, SD_RESOLVED_NO_CACHE, true);`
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
  - `LIST_FIELDS` (function, line 37) `LIST_FIELDS(DnssdDiscoveredService, dns_services);`
  - `LIST_HEAD` (function, line 52) `LIST_HEAD(DnssdDiscoveredService, dns_services);`
  - `dns_service_browser_free` (function, line 54) `DnsServiceBrowser *dns_service_browser_free(DnsServiceBrowser *sb);`
  - `dns_remove_service` (function, line 56) `void dns_remove_service(DnsServiceBrowser *sb, DnssdDiscoveredService *service);`
  - `dns_service_free` (function, line 57) `DnssdDiscoveredService *dns_service_free(DnssdDiscoveredService *service);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 58) `DECLARE_TRIVIAL_REF_UNREF_FUNC(DnsServiceBrowser, dns_service_browser);`
  - `dns_browse_services_purge` (function, line 61) `void dns_browse_services_purge(Manager *m, int family);`
  - `dns_browse_services_restart` (function, line 63) `void dns_browse_services_restart(Manager *m);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 64) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsServiceBrowser *, dns_service_browser_unref);`
  - `dns_service_match_and_update` (function, line 67) `bool dns_service_match_and_update(DnssdDiscoveredService *services, DnsResourceRecord *rr, int owner_family, usec_t until);`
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
  - `dns_cache_item_type_to_string` (function, line 75) `static const char *dns_cache_item_type_to_string(DnsCacheItem *item)`
  - `dns_cache_item_free` (function, line 96) `static DnsCacheItem* dns_cache_item_free(DnsCacheItem *i)`
  - `dns_cache_item_unlink_and_free` (function, line 108) `static void dns_cache_item_unlink_and_free(DnsCache *c, DnsCacheItem *i)`
  - `dns_cache_remove_by_rr` (function, line 129) `static bool dns_cache_remove_by_rr(DnsCache *c, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 135) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_remove_by_key` (function, line 147) `static bool dns_cache_remove_by_key(DnsCache *c, DnsResourceKey *key)`
  - `LIST_FOREACH` (function, line 157) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_flush` (function, line 165) `void dns_cache_flush(DnsCache *c)`
  - `dns_cache_make_space` (function, line 180) `static void dns_cache_make_space(DnsCache *c, unsigned add)`
  - `dns_cache_prune` (function, line 211) `void dns_cache_prune(DnsCache *c)`
  - `dns_cache_expiry_in_one_second` (function, line 252) `bool dns_cache_expiry_in_one_second(DnsCache *c, usec_t t)`
  - `dns_cache_item_prioq_compare_func` (function, line 268) `static int dns_cache_item_prioq_compare_func(const void *a, const void *b)`
  - `dns_cache_init` (function, line 274) `static int dns_cache_init(DnsCache *c)`
  - `dns_cache_link_item` (function, line 290) `static int dns_cache_link_item(DnsCache *c, DnsCacheItem *i)`
  - `dns_cache_get` (function, line 329) `static DnsCacheItem* dns_cache_get(DnsCache *c, DnsResourceRecord *rr)`
  - `calculate_until_valid` (function, line 340) `static usec_t calculate_until_valid(
                DnsResourceRecord *rr,
                uint3...`
  - `calculate_until` (function, line 379) `static usec_t calculate_until(
                usec_t until_valid,
                usec_t stale_r...`
  - `dns_cache_item_update_positive` (function, line 386) `static void dns_cache_item_update_positive(
                DnsCache *c,
                DnsCache...`
  - `dns_cache_put_positive` (function, line 437) `static int dns_cache_put_positive(
                DnsCache *c,
                DnsProtocol proto...`
  - `dns_special_use_domain_invalid_answer` (function, line 559) `static bool dns_special_use_domain_invalid_answer(DnsResourceKey *key, int rcode)`
  - `dns_cache_put_negative` (function, line 571) `static int dns_cache_put_negative(
                DnsCache *c,
                DnsResourceKey *k...`
  - `dns_cache_remove_previous` (function, line 677) `static void dns_cache_remove_previous(
                DnsCache *c,
                DnsResourceKe...`
  - `rr_eligible` (function, line 707) `static bool rr_eligible(DnsResourceRecord *rr)`
  - `dns_cache_put` (function, line 729) `int dns_cache_put(
                DnsCache *c,
                DnsCacheMode cache_mode,
        ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 794) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 909) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_cache_get_by_key_follow_cname_dname_nsec` (function, line 919) `static DnsCacheItem *dns_cache_get_by_key_follow_cname_dname_nsec(
                DnsCache *c,
 ...`
  - `answer_add_clamp_ttl` (function, line 978) `static int answer_add_clamp_ttl(
                DnsAnswer **answer,
                DnsResourceR...`
  - `dns_cache_lookup` (function, line 1031) `int dns_cache_lookup(
                DnsCache *c,
                DnsResourceKey *key,
         ...`
  - `LIST_FOREACH` (function, line 1083) `LIST_FOREACH(by_key, j, first)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 1150) `DNS_ANSWER_FOREACH_ITEM(item, j->answer)`
  - `dns_cache_check_conflicts` (function, line 1295) `int dns_cache_check_conflicts(DnsCache *cache, DnsResourceRecord *rr, int owner_family, const uni...`
  - `LIST_FOREACH` (function, line 1313) `LIST_FOREACH(by_key, i, first)`
  - `dns_cache_export_shared_to_packet` (function, line 1331) `int dns_cache_export_shared_to_packet(DnsCache *cache, DnsPacket *p, usec_t ts, unsigned max_rr)`
  - `HASHMAP_FOREACH` (function, line 1340) `HASHMAP_FOREACH(i, cache->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_cache_dump` (function, line 1403) `void dns_cache_dump(DnsCache *cache, FILE *f)`
  - `HASHMAP_FOREACH` (function, line 1412) `HASHMAP_FOREACH(i, cache->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_cache_dump_to_json` (function, line 1438) `int dns_cache_dump_to_json(DnsCache *cache, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 1446) `HASHMAP_FOREACH(i, cache->by_key)`
  - `LIST_FOREACH` (function, line 1456) `LIST_FOREACH(by_key, j, i)`
  - `dns_cache_is_empty` (function, line 1515) `bool dns_cache_is_empty(DnsCache *cache)`
  - `dns_cache_size` (function, line 1522) `unsigned dns_cache_size(DnsCache *cache)`
  - `LIST_FIELDS` (function, line 65) `LIST_FIELDS(DnsCacheItem, by_key);`
  - `assert` (function, line 77) `assert(item);`
  - `dns_rcode_to_string` (function, line 89) `case DNS_CACHE_RCODE: return dns_rcode_to_string(item->rcode);`
  - `dns_resource_record_unref` (function, line 100) `dns_resource_record_unref(i->rr);`
  - `dns_resource_key_unref` (function, line 102) `dns_resource_key_unref(i->key);`
  - `dns_answer_unref` (function, line 103) `dns_answer_unref(i->answer);`
  - `dns_packet_unref` (function, line 104) `dns_packet_unref(i->full_packet);`
  - `mfree` (function, line 105) `return mfree(i);`
  - `LIST_REMOVE` (function, line 118) `LIST_REMOVE(by_key, first, i);`
  - `hashmap_remove` (function, line 122) `else hashmap_remove(c->by_key, i->key);`
  - `prioq_remove` (function, line 124) `prioq_remove(c->by_expiry, i, &i->prioq_idx);`
  - `log_debug` (function, line 235) `log_debug("Removing %scache entry for %s (expired "USEC_FMT"s ago)", i->shared_owner ? "shared " : "", dns_resource_key_to_string(i->key, key_str, sizeof key_str), (t - i->until) / USEC_PER_SEC);`
  - `CMP` (function, line 271) `return CMP(x->until, y->until);`
  - `dns_resource_key_reduce` (function, line 310) `dns_resource_key_reduce(&first->key, &i->key);`
  - `LIST_PREPEND` (function, line 316) `LIST_PREPEND(by_key, first, i);`
  - `assert_se` (function, line 318) `assert_se(hashmap_replace(c->by_key, first->key, first) >= 0);`
  - `DNS_RR_REPLACE` (function, line 415) `DNS_RR_REPLACE(i->rr, dns_resource_record_ref(rr));`
  - `DNS_RESOURCE_KEY_REPLACE` (function, line 417) `DNS_RESOURCE_KEY_REPLACE(i->key, dns_resource_key_ref(rr->key));`
  - `DNS_ANSWER_REPLACE` (function, line 419) `DNS_ANSWER_REPLACE(i->answer, dns_answer_ref(answer));`
  - `DNS_PACKET_REPLACE` (function, line 421) `DNS_PACKET_REPLACE(i->full_packet, dns_packet_ref(full_packet));`
  - `prioq_reshuffle` (function, line 434) `prioq_reshuffle(c->by_expiry, i, &i->prioq_idx);`
  - `_cleanup_` (function, line 513) `_cleanup_(dns_cache_item_freep) DnsCacheItem *i = new(DnsCacheItem, 1);`
  - `TAKE_PTR` (function, line 553) `TAKE_PTR(i);`
  - `bitmap_isset` (function, line 719) `bitmap_isset(rr->nsec.types, DNS_TYPE_SOA);`
  - `usec_add` (function, line 1137) `: usec_add(current, CACHE_STALE_TTL_MAX_USEC);`
  - `FLAGS_SET` (function, line 1171) `FLAGS_SET(j->query_flags, SD_RESOLVED_AUTHENTICATED) ? DNS_ANSWER_AUTHENTICATED : 0, NULL, query_flags, until, current);`
  - `DNS_PACKET_HEADER` (function, line 1359) `DNS_PACKET_HEADER(p)->ancount = htobe16(ancount);`
  - `fputc` (function, line 1415) `fputc('\t', f);`
  - `log_oom` (function, line 1422) `log_oom();`
  - `fputs` (function, line 1425) `fputs(t, f);`
  - `SD_JSON_BUILD_PAIR_VARIANT` (function, line 1472) `SD_JSON_BUILD_PAIR_VARIANT("rr", rj), SD_JSON_BUILD_PAIR_BASE64("raw", j->rr->wire_format, j->rr->wire_format_size));`
  - `hashmap_isempty` (function, line 1519) `return hashmap_isempty(cache->by_key);`
  - `hashmap_size` (function, line 1526) `return hashmap_size(cache->by_key);`
  - `CACHE_MAX` (macro, line 23) `#define CACHE_MAX`
  - `CACHE_TTL_MAX_USEC` (macro, line 26) `#define CACHE_TTL_MAX_USEC`
  - `CACHE_STALE_TTL_MAX_USEC` (macro, line 29) `#define CACHE_STALE_TTL_MAX_USEC`
  - `CACHE_TTL_STRANGE_RCODE_USEC` (macro, line 33) `#define CACHE_TTL_STRANGE_RCODE_USEC`
  - `CACHEABLE_QUERY_FLAGS` (macro, line 34) `#define CACHEABLE_QUERY_FLAGS`
  - `DNS_CACHE_ITEM_IS_PRIMARY` (macro, line 74) `#define DNS_CACHE_ITEM_IS_PRIMARY(item)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/format-ifname.h`, `src/basic/log.h`, `src/basic/prioq.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/bitmap.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/resolve-util.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-dns-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsCache` (struct, line 6)
  - `dns_cache_flush` (function, line 12) `void dns_cache_flush(DnsCache *c);`
  - `dns_cache_prune` (function, line 14) `void dns_cache_prune(DnsCache *c);`
  - `dns_cache_put` (function, line 15) `int dns_cache_put( DnsCache *c, DnsCacheMode cache_mode, DnsProtocol protocol, DnsResourceKey *key, int rcode, DnsAnswer *answer, DnsPacket *full_packet, uint64_t query_flags, DnssecResult dnssec_resu`
  - `dns_cache_lookup` (function, line 30) `int dns_cache_lookup( DnsCache *c, DnsResourceKey *key, uint64_t query_flags, int *ret_rcode, DnsAnswer **ret_answer, DnsPacket **ret_full_packet, uint64_t *ret_query_flags, DnssecResult *ret_dnssec_r`
  - `dns_cache_check_conflicts` (function, line 40) `int dns_cache_check_conflicts(DnsCache *cache, DnsResourceRecord *rr, int owner_family, const union in_addr_union *owner_address);`
  - `dns_cache_dump` (function, line 42) `void dns_cache_dump(DnsCache *cache, FILE *f);`
  - `dns_cache_dump_to_json` (function, line 44) `int dns_cache_dump_to_json(DnsCache *cache, sd_json_variant **ret);`
  - `dns_cache_is_empty` (function, line 45) `bool dns_cache_is_empty(DnsCache *cache);`
  - `dns_cache_size` (function, line 47) `unsigned dns_cache_size(DnsCache *cache);`
  - `dns_cache_export_shared_to_packet` (function, line 49) `int dns_cache_export_shared_to_packet(DnsCache *cache, DnsPacket *p, usec_t ts, unsigned max_rr);`
  - `dns_cache_expiry_in_one_second` (function, line 51) `bool dns_cache_expiry_in_one_second(DnsCache *c, usec_t t);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/test-dns-cache.c`

## src/resolve/resolved-dns-delegate-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dns` (function, line 16) `static int property_get_dns(
                sd_bus *bus,
                const char *path,
     ...`
  - `LIST_FOREACH` (function, line 34) `LIST_FOREACH(servers, s, d->dns_servers)`
  - `property_get_current_dns_server` (function, line 43) `static int property_get_current_dns_server(
                sd_bus *bus,
                const ch...`
  - `property_get_domains` (function, line 59) `static int property_get_domains(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 77) `LIST_FOREACH(domains, d, delegate->search_domains)`
  - `dns_delegate_object_find` (function, line 86) `static int dns_delegate_object_find(sd_bus *bus, const char *path, const char *interface, void *u...`
  - `dns_delegate_bus_path` (function, line 106) `char* dns_delegate_bus_path(const DnsDelegate *d)`
  - `dns_delegate_node_enumerator` (function, line 117) `static int dns_delegate_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***no...`
  - `HASHMAP_FOREACH` (function, line 128) `HASHMAP_FOREACH(d, m->delegates)`
  - `assert` (function, line 28) `assert(reply);`
  - `sd_bus_message_close_container` (function, line 40) `return sd_bus_message_close_container(reply);`
  - `bus_dns_server_append` (function, line 56) `return bus_dns_server_append(reply, d->current_dns_server, /* with_ifindex= */ true, /* extended= */ true);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-delegate-bus.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-manager.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dns-delegate-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_delegate_bus_path` (function, line 7) `char* dns_delegate_bus_path(const DnsDelegate *d);`
  - `dns_delegate_object` (variable, line 5) `extern const BusObjectImplementation dns_delegate_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`

## src/resolve/resolved-dns-delegate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_delegate_new` (function, line 32) `int dns_delegate_new(Manager *m, const char *id, DnsDelegate **ret)`
  - `dns_delegate_free` (function, line 80) `DnsDelegate *dns_delegate_free(DnsDelegate *d)`
  - `dns_delegate_set_dns_server` (function, line 101) `DnsServer* dns_delegate_set_dns_server(DnsDelegate *d, DnsServer *s)`
  - `dns_delegate_get_dns_server` (function, line 120) `DnsServer *dns_delegate_get_dns_server(DnsDelegate *d)`
  - `dns_delegate_next_dns_server` (function, line 129) `void dns_delegate_next_dns_server(DnsDelegate *d, DnsServer *if_current)`
  - `dns_delegate_load` (function, line 158) `static int dns_delegate_load(Manager *m, const char *path)`
  - `manager_load_delegates` (function, line 204) `int manager_load_delegates(Manager *m)`
  - `config_parse_delegate_dns_servers` (function, line 220) `int config_parse_delegate_dns_servers(
                const char *unit,
                const ch...`
  - `config_parse_delegate_domains` (function, line 305) `int config_parse_delegate_domains(
                const char *unit,
                const char *...`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 24) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( dns_delegate_hash_ops, char, string_hash_func, string_compare_func, DnsDelegate, dns_delegate_free);`
  - `assert` (function, line 35) `assert(m);`
  - `_cleanup_` (function, line 45) `_cleanup_(dns_delegate_freep) DnsDelegate *d = new(DnsDelegate, 1);`
  - `log_debug` (function, line 71) `log_debug("New delegate '%s'.", id);`
  - `TAKE_PTR` (function, line 76) `TAKE_PTR(d);`
  - `dns_server_unlink_all` (function, line 88) `dns_server_unlink_all(d->dns_servers);`
  - `dns_search_domain_unlink_all` (function, line 90) `dns_search_domain_unlink_all(d->search_domains);`
  - `dns_scope_free` (function, line 91) `dns_scope_free(d->scope);`
  - `free` (function, line 96) `free(d->id);`
  - `mfree` (function, line 98) `return mfree(d);`
  - `dns_server_unref` (function, line 110) `dns_server_unref(d->current_dns_server);`
  - `STRV_MAKE_CONST` (function, line 188) `STRV_MAKE_CONST(path), DNS_DELEGATE_SEARCH_DIRS, dropin_dirname, "Delegate\0", config_item_perf_lookup, resolved_dns_delegate_gperf_lookup, /* flags= */ 0, d);`
  - `log_info` (function, line 198) `log_info("Successfully loaded delegate '%s'.", d->id);`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(f, files) (void) dns_delegate_load(m, *f);`
  - `log_syntax` (function, line 251) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse DNS server string '%s', ignoring.", rvalue);`
  - `manager_mark_dns_servers` (function, line 282) `* manager_mark_dns_servers() and manager_flush_marked_dns_servers(). */ dns_server_move_back_and_unmark(s);`
  - `DNS_DELEGATES_MAX` (macro, line 21) `#define DNS_DELEGATES_MAX`
  - `DNS_DELEGATE_SEARCH_DIRS` (macro, line 23) `#define DNS_DELEGATE_SEARCH_DIRS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/socket-netlink.h`

## src/resolve/resolved-dns-delegate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsDelegate` (struct, line 13)
  - `LIST_HEAD` (function, line 16) `LIST_HEAD(DnsServer, dns_servers);`
  - `LIST_FIELDS` (function, line 29) `LIST_FIELDS(DnsDelegate, delegates);`
  - `dns_delegate_new` (function, line 32) `int dns_delegate_new(Manager *m, const char *id, DnsDelegate **ret);`
  - `dns_delegate_free` (function, line 34) `DnsDelegate *dns_delegate_free(DnsDelegate *d);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 35) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsDelegate*, dns_delegate_free);`
  - `dns_delegate_set_dns_server` (function, line 37) `DnsServer* dns_delegate_set_dns_server(DnsDelegate *d, DnsServer *s);`
  - `dns_delegate_get_dns_server` (function, line 39) `DnsServer *dns_delegate_get_dns_server(DnsDelegate *d);`
  - `dns_delegate_next_dns_server` (function, line 40) `void dns_delegate_next_dns_server(DnsDelegate *d, DnsServer *if_current);`
  - `manager_load_delegates` (function, line 41) `int manager_load_delegates(Manager *m);`
  - `resolved_dns_delegate_gperf_lookup` (function, line 43) `const struct ConfigPerfItem* resolved_dns_delegate_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 45) `CONFIG_PARSER_PROTOTYPE(config_parse_delegate_dns_servers);`
  - `DELEGATE_SEARCH_DOMAINS_MAX` (macro, line 6) `#define DELEGATE_SEARCH_DOMAINS_MAX`
  - `DELEGATE_DNS_SERVERS_MAX` (macro, line 8) `#define DELEGATE_DNS_SERVERS_MAX`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-dns-dnssec.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rr_compare` (function, line 49) `static int rr_compare(DnsResourceRecord * const *a, DnsResourceRecord * const *b)`
  - `dnssec_rsa_verify_raw` (function, line 70) `static int dnssec_rsa_verify_raw(
                const EVP_MD *hash_algorithm,
                c...`
  - `dnssec_rsa_verify` (function, line 133) `static int dnssec_rsa_verify(
                const EVP_MD *hash_algorithm,
                const...`
  - `dnssec_ecdsa_verify_raw` (function, line 189) `static int dnssec_ecdsa_verify_raw(
                const EVP_MD *hash_algorithm,
               ...`
  - `dnssec_ecdsa_verify` (function, line 263) `static int dnssec_ecdsa_verify(
                const EVP_MD *hash_algorithm,
                int...`
  - `dnssec_eddsa_verify_raw` (function, line 307) `static int dnssec_eddsa_verify_raw(
                int curve,
                const uint8_t *sig...`
  - `dnssec_eddsa_verify` (function, line 353) `static int dnssec_eddsa_verify(
                int algorithm,
                const void *data, ...`
  - `md_add_uint8` (function, line 380) `static int md_add_uint8(EVP_MD_CTX *ctx, uint8_t v)`
  - `md_add_uint16` (function, line 384) `static int md_add_uint16(EVP_MD_CTX *ctx, uint16_t v)`
  - `fwrite_uint8` (function, line 389) `static void fwrite_uint8(FILE *fp, uint8_t v)`
  - `fwrite_uint16` (function, line 393) `static void fwrite_uint16(FILE *fp, uint16_t v)`
  - `fwrite_uint32` (function, line 398) `static void fwrite_uint32(FILE *fp, uint32_t v)`
  - `dnssec_rrsig_prepare` (function, line 403) `static int dnssec_rrsig_prepare(DnsResourceRecord *rrsig)`
  - `dnssec_rrsig_expired` (function, line 455) `static int dnssec_rrsig_expired(DnsResourceRecord *rrsig, usec_t realtime)`
  - `algorithm_to_implementation_id` (function, line 491) `static const EVP_MD* algorithm_to_implementation_id(uint8_t algorithm)`
  - `dnssec_fix_rrset_ttl` (function, line 520) `static void dnssec_fix_rrset_ttl(
                DnsResourceRecord *list[],
                unsi...`
  - `dnssec_rrset_serialize_sig` (function, line 546) `static int dnssec_rrset_serialize_sig(
                DnsResourceRecord *rrsig,
                ...`
  - `dnssec_rrset_verify_sig` (function, line 613) `static int dnssec_rrset_verify_sig(
                DnsResourceRecord *rrsig,
                Dns...`
  - `dnssec_verify_rrset` (function, line 688) `int dnssec_verify_rrset(
                DnsAnswer *a,
                const DnsResourceKey *key,...`
  - `DNS_ANSWER_FOREACH` (function, line 780) `DNS_ANSWER_FOREACH(rr, a)`
  - `dnssec_rrsig_match_dnskey` (function, line 831) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok)`
  - `dnssec_key_match_rrsig` (function, line 861) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig)`
  - `dnssec_verify_rrset_search` (function, line 877) `int dnssec_verify_rrset_search(
                DnsAnswer *a,
                const DnsResourceKe...`
  - `DNS_ANSWER_FOREACH` (function, line 900) `DNS_ANSWER_FOREACH(rrsig, a)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 914) `DNS_ANSWER_FOREACH_FLAGS(dnskey, flags, validated_dnskeys)`
  - `dnssec_has_rrsig` (function, line 1016) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key)`
  - `DNS_ANSWER_FOREACH` (function, line 1022) `DNS_ANSWER_FOREACH(rr, a)`
  - `digest_to_hash_md` (function, line 1033) `static const EVP_MD* digest_to_hash_md(uint8_t algorithm)`
  - `dnssec_verify_dnskey_by_ds` (function, line 1053) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke)`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 1129) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1140) `DNS_ANSWER_FOREACH_FLAGS(ds, flags, validated_ds)`
  - `nsec3_hash_to_hash_md` (function, line 1175) `static const EVP_MD* nsec3_hash_to_hash_md(uint8_t algorithm)`
  - `dnssec_nsec3_hash` (function, line 1189) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret)`
  - `nsec3_is_good` (function, line 1251) `static int nsec3_is_good(DnsResourceRecord *rr, DnsResourceRecord *nsec3)`
  - `nsec3_hashed_domain_format` (function, line 1313) `static int nsec3_hashed_domain_format(const uint8_t *hashed, size_t hashed_size, const char *zone...`
  - `nsec3_hashed_domain_make` (function, line 1334) `static int nsec3_hashed_domain_make(DnsResourceRecord *nsec3, const char *domain, const char *zon...`
  - `dnssec_test_nsec3` (function, line 1361) `static int dnssec_test_nsec3(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bo...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1379) `DNS_ANSWER_FOREACH_FLAGS(zone_rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1417) `DNS_ANSWER_FOREACH_FLAGS(enclosure_rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1514) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_nsec_wildcard_equal` (function, line 1614) `static int dnssec_nsec_wildcard_equal(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_in_path` (function, line 1637) `static int dnssec_nsec_in_path(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_from_parent_zone` (function, line 1673) `static int dnssec_nsec_from_parent_zone(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_covers` (function, line 1699) `static int dnssec_nsec_covers(DnsResourceRecord *rr, const char *name)`
  - `dnssec_nsec_generate_wildcard` (function, line 1720) `static int dnssec_nsec_generate_wildcard(DnsResourceRecord *rr, const char *name, char **wc)`
  - `dnssec_nsec_test` (function, line 1764) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *auth...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1778) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1875) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_nsec_test_enclosed` (function, line 1916) `static int dnssec_nsec_test_enclosed(DnsAnswer *answer, uint16_t type, const char *name, const ch...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1927) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, answer)`
  - `dnssec_test_positive_wildcard_nsec3` (function, line 2009) `static int dnssec_test_positive_wildcard_nsec3(
                DnsAnswer *answer,
              ...`
  - `dnssec_test_positive_wildcard_nsec` (function, line 2046) `static int dnssec_test_positive_wildcard_nsec(
                DnsAnswer *answer,
               ...`
  - `dnssec_test_positive_wildcard` (function, line 2122) `int dnssec_test_positive_wildcard(
                DnsAnswer *answer,
                const char ...`
  - `dnssec_verify_rrset` (function, line 2147) `int dnssec_verify_rrset(
                DnsAnswer *a,
                const DnsResourceKey *key,...`
  - `dnssec_rrsig_match_dnskey` (function, line 2158) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok)`
  - `dnssec_key_match_rrsig` (function, line 2163) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig)`
  - `dnssec_verify_rrset_search` (function, line 2168) `int dnssec_verify_rrset_search(
                DnsAnswer *a,
                const DnsResourceKe...`
  - `dnssec_has_rrsig` (function, line 2179) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key)`
  - `dnssec_verify_dnskey_by_ds` (function, line 2184) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke)`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 2189) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds)`
  - `dnssec_nsec3_hash` (function, line 2194) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret)`
  - `dnssec_nsec_test` (function, line 2199) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *auth...`
  - `dnssec_test_positive_wildcard` (function, line 2204) `int dnssec_test_positive_wildcard(
                DnsAnswer *answer,
                const char ...`
  - `assert` (function, line 56) `assert(x);`
  - `CMP` (function, line 67) `return CMP(DNS_RESOURCE_RECORD_RDATA_SIZE(x), DNS_RESOURCE_RECORD_RDATA_SIZE(y));`
  - `memcpy` (function, line 297) `memcpy(q+1, dnskey->dnskey.key, key_size*2);`
  - `EVP_MD_CTX_set_pkey_ctx` (function, line 340) `EVP_MD_CTX_set_pkey_ctx(ctx, pctx);`
  - `EVP_DigestUpdate` (function, line 382) `return EVP_DigestUpdate(ctx, &v, sizeof(v));`
  - `fwrite` (function, line 391) `fwrite(&v, sizeof(v), 1, fp);`
  - `EVP_sha1` (function, line 501) `case DNSSEC_ALGORITHM_RSASHA1: case DNSSEC_ALGORITHM_RSASHA1_NSEC3_SHA1: return EVP_sha1();`
  - `EVP_sha256` (function, line 505) `case DNSSEC_ALGORITHM_RSASHA256: case DNSSEC_ALGORITHM_ECDSAP256SHA256: return EVP_sha256();`
  - `EVP_sha384` (function, line 509) `case DNSSEC_ALGORITHM_ECDSAP384SHA384: return EVP_sha384();`
  - `EVP_sha512` (function, line 512) `case DNSSEC_ALGORITHM_RSASHA512: return EVP_sha512();`
  - `memstream_finalize` (function, line 610) `return memstream_finalize(&m, ret_sig_data, ret_sig_size);`
  - `_cleanup_` (function, line 644) `_cleanup_(EVP_MD_CTX_freep) EVP_MD_CTX *ctx = EVP_MD_CTX_new();`
  - `assert_not_reached` (function, line 683) `default: assert_not_reached();`
  - `typesafe_qsort` (function, line 803) `typesafe_qsort(list, n, rr_compare);`
  - `dns_name_equal` (function, line 858) `return dns_name_equal(dns_resource_key_name(dnskey->key), rrsig->rrsig.signer);`
  - `dns_name_endswith` (function, line 1634) `return dns_name_endswith(name, n);`
  - `dns_name_between` (function, line 1717) `return dns_name_between(dns_resource_key_name(rr->key), name, rr->nsec.next_domain_name);`
  - `VERIFY_RRS_MAX` (macro, line 26) `#define VERIFY_RRS_MAX`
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
  - `dnssec_rrsig_match_dnskey` (function, line 50) `int dnssec_rrsig_match_dnskey(DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, bool revoked_ok);`
  - `dnssec_key_match_rrsig` (function, line 52) `int dnssec_key_match_rrsig(const DnsResourceKey *key, DnsResourceRecord *rrsig);`
  - `dnssec_verify_rrset` (function, line 53) `int dnssec_verify_rrset(DnsAnswer *answer, const DnsResourceKey *key, DnsResourceRecord *rrsig, DnsResourceRecord *dnskey, usec_t realtime, DnssecResult *result);`
  - `dnssec_verify_rrset_search` (function, line 55) `int dnssec_verify_rrset_search(DnsAnswer *answer, const DnsResourceKey *key, DnsAnswer *validated_dnskeys, usec_t realtime, DnssecResult *result, DnsResourceRecord **rrsig);`
  - `dnssec_verify_dnskey_by_ds` (function, line 56) `int dnssec_verify_dnskey_by_ds(DnsResourceRecord *dnskey, DnsResourceRecord *ds, bool mask_revoke);`
  - `dnssec_verify_dnskey_by_ds_search` (function, line 58) `int dnssec_verify_dnskey_by_ds_search(DnsResourceRecord *dnskey, DnsAnswer *validated_ds);`
  - `dnssec_has_rrsig` (function, line 59) `int dnssec_has_rrsig(DnsAnswer *a, const DnsResourceKey *key);`
  - `dnssec_nsec3_hash` (function, line 61) `int dnssec_nsec3_hash(DnsResourceRecord *nsec3, const char *name, void *ret);`
  - `dnssec_nsec_test` (function, line 73) `int dnssec_nsec_test(DnsAnswer *answer, DnsResourceKey *key, DnssecNsecResult *result, bool *authenticated, uint32_t *ttl);`
  - `dnssec_test_positive_wildcard` (function, line 75) `int dnssec_test_positive_wildcard(DnsAnswer *a, const char *name, const char *source, const char *zone, bool *authenticated);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 77) `DECLARE_STRING_TABLE_LOOKUP(dnssec_result, DnssecResult);`
  - `DNSSEC_CANONICAL_HOSTNAME_MAX` (macro, line 39) `#define DNSSEC_CANONICAL_HOSTNAME_MAX`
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
  - `dns_query_candidate_new` (function, line 35) `static int dns_query_candidate_new(DnsQueryCandidate **ret, DnsQuery *q, DnsScope *s)`
  - `dns_query_candidate_stop` (function, line 59) `static void dns_query_candidate_stop(DnsQueryCandidate *c)`
  - `dns_query_candidate_abandon` (function, line 75) `static void dns_query_candidate_abandon(DnsQueryCandidate *c)`
  - `dns_query_candidate_unlink` (function, line 92) `static DnsQueryCandidate* dns_query_candidate_unlink(DnsQueryCandidate *c)`
  - `dns_query_candidate_free` (function, line 110) `static DnsQueryCandidate* dns_query_candidate_free(DnsQueryCandidate *c)`
  - `dns_query_candidate_next_search_domain` (function, line 127) `static int dns_query_candidate_next_search_domain(DnsQueryCandidate *c)`
  - `dns_query_candidate_add_transaction` (function, line 154) `static int dns_query_candidate_add_transaction(
                DnsQueryCandidate *c,
           ...`
  - `dns_query_candidate_go` (function, line 203) `static int dns_query_candidate_go(DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 218) `SET_FOREACH(t, c->transactions)`
  - `dns_query_candidate_state` (function, line 242) `static DnsTransactionState dns_query_candidate_state(DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 251) `SET_FOREACH(t, c->transactions)

                switch (t->state)`
  - `dns_query_candidate_setup_transactions` (function, line 283) `static int dns_query_candidate_setup_transactions(DnsQueryCandidate *c)`
  - `DNS_QUESTION_FOREACH` (function, line 314) `DNS_QUESTION_FOREACH(key, question)`
  - `on_candidate_timeout` (function, line 345) `static int on_candidate_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_query_candidate_has_partially_succeeded` (function, line 357) `static bool dns_query_candidate_has_partially_succeeded(DnsQueryCandidate *c)`
  - `dns_query_candidate_notify` (function, line 367) `void dns_query_candidate_notify(DnsQueryCandidate *c)`
  - `dns_query_stop` (function, line 428) `static void dns_query_stop(DnsQuery *q)`
  - `dns_query_abandon` (function, line 437) `static void dns_query_abandon(DnsQuery *q)`
  - `dns_query_unlink_candidates` (function, line 447) `static void dns_query_unlink_candidates(DnsQuery *q)`
  - `dns_query_reset_answer` (function, line 456) `static void dns_query_reset_answer(DnsQuery *q)`
  - `dns_query_free` (function, line 472) `DnsQuery *dns_query_free(DnsQuery *q)`
  - `test_refuse_record_types` (function, line 544) `static RefuseRecordTypeResult test_refuse_record_types(Set *refuse_record_types, DnsQuestion *que...`
  - `manager_validate_and_mangle_question` (function, line 564) `static int manager_validate_and_mangle_question(Manager *manager, DnsQuestion **question, DnsQues...`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 598) `DNS_QUESTION_FOREACH_ITEM(item, *question)`
  - `dns_query_new` (function, line 610) `int dns_query_new(
                Manager *m,
                DnsQuery **ret,
                Dn...`
  - `DNS_QUESTION_FOREACH` (function, line 723) `DNS_QUESTION_FOREACH(key, question_idna)`
  - `dns_query_make_auxiliary` (function, line 745) `int dns_query_make_auxiliary(DnsQuery *q, DnsQuery *auxiliary_for)`
  - `dns_query_complete` (function, line 768) `void dns_query_complete(DnsQuery *q, DnsTransactionState state)`
  - `on_query_timeout` (function, line 785) `static int on_query_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_query_add_candidate` (function, line 794) `static int dns_query_add_candidate(DnsQuery *q, DnsScope *s)`
  - `dns_query_synthesize_reply` (function, line 823) `static int dns_query_synthesize_reply(DnsQuery *q, DnsTransactionState *state)`
  - `dns_query_try_etc_hosts` (function, line 883) `static int dns_query_try_etc_hosts(DnsQuery *q)`
  - `dns_query_try_static_records` (function, line 913) `static int dns_query_try_static_records(DnsQuery *q)`
  - `dns_query_go_scopes` (function, line 940) `static int dns_query_go_scopes(DnsQuery *q)`
  - `LIST_FOREACH` (function, line 952) `LIST_FOREACH(scopes, s, q->manager->dns_scopes)`
  - `LIST_FOREACH` (function, line 978) `LIST_FOREACH(scopes, s, first->scopes_next)`
  - `LIST_FOREACH` (function, line 1008) `LIST_FOREACH(candidates_by_query, c, q->candidates)`
  - `on_hook_complete` (function, line 1025) `static void on_hook_complete(HookQuery *hq, int rcode, DnsAnswer *answer, void *userdata)`
  - `dns_query_go` (function, line 1058) `int dns_query_go(DnsQuery *q)`
  - `dns_query_accept` (function, line 1099) `static void dns_query_accept(DnsQuery *q, DnsQueryCandidate *c)`
  - `SET_FOREACH` (function, line 1128) `SET_FOREACH(t, c->transactions)`
  - `dns_query_ready` (function, line 1225) `void dns_query_ready(DnsQuery *q)`
  - `LIST_FOREACH` (function, line 1243) `LIST_FOREACH(candidates_by_query, c, q->candidates)`
  - `dns_query_collect_question` (function, line 1281) `static int dns_query_collect_question(DnsQuery *q, DnsQuestion *question)`
  - `dns_query_cname_redirect` (function, line 1301) `static int dns_query_cname_redirect(DnsQuery *q, const DnsResourceRecord *cname)`
  - `dns_query_process_cname_one` (function, line 1374) `int dns_query_process_cname_one(DnsQuery *q)`
  - `DNS_QUESTION_FOREACH` (function, line 1417) `DNS_QUESTION_FOREACH(k, question)`
  - `DNS_ANSWER_FOREACH` (function, line 1420) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 1443) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `dns_query_process_cname_many` (function, line 1471) `int dns_query_process_cname_many(DnsQuery *q)`
  - `dns_query_question_for_protocol` (function, line 1527) `DnsQuestion* dns_query_question_for_protocol(DnsQuery *q, DnsProtocol protocol)`
  - `dns_query_string` (function, line 1547) `const char* dns_query_string(DnsQuery *q)`
  - `dns_query_fully_authenticated` (function, line 1572) `bool dns_query_fully_authenticated(DnsQuery *q)`
  - `dns_query_fully_confidential` (function, line 1578) `bool dns_query_fully_confidential(DnsQuery *q)`
  - `dns_query_fully_authoritative` (function, line 1584) `bool dns_query_fully_authoritative(DnsQuery *q)`
  - `validate_and_mangle_query_flags` (function, line 1599) `int validate_and_mangle_query_flags(
                Manager *manager,
                uint64_t *...`
  - `dns_query_reply_flags_make` (function, line 1656) `uint64_t dns_query_reply_flags_make(DnsQuery *q)`
  - `assert_cc` (function, line 32) `assert_cc(AUXILIARY_QUERIES_MAX < UINT8_MAX);`
  - `assert` (function, line 38) `assert(ret);`
  - `LIST_PREPEND` (function, line 52) `LIST_PREPEND(candidates_by_query, q->candidates, c);`
  - `set_remove` (function, line 70) `set_remove(t->notify_query_candidates, c);`
  - `dns_transaction_gc` (function, line 72) `dns_transaction_gc(t);`
  - `LIST_REMOVE` (function, line 99) `LIST_REMOVE(candidates_by_query, c->query->candidates, c);`
  - `set_free` (function, line 119) `set_free(c->transactions);`
  - `dns_search_domain_unref` (function, line 121) `dns_search_domain_unref(c->search_domain);`
  - `mfree` (function, line 122) `return mfree(c);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 125) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(DnsQueryCandidate, dns_query_candidate, dns_query_candidate_free);`
  - `TAKE_PTR` (function, line 199) `TAKE_PTR(t);`
  - `log_debug` (function, line 351) `log_debug("Accepting incomplete query candidate after expedited timeout on partial success.");`
  - `event_source_disable` (function, line 431) `event_source_disable(q->timeout_event_source);`
  - `dns_question_unref` (function, line 489) `dns_question_unref(q->question_idna);`
  - `dns_packet_unref` (function, line 492) `dns_packet_unref(q->question_bypass);`
  - `sd_bus_message_unref` (function, line 496) `sd_bus_message_unref(q->bus_request);`
  - `sd_bus_track_unref` (function, line 498) `sd_bus_track_unref(q->bus_track);`
  - `sd_varlink_set_userdata` (function, line 501) `sd_varlink_set_userdata(q->varlink_request, NULL);`
  - `sd_varlink_unref` (function, line 502) `sd_varlink_unref(q->varlink_request);`
  - `dns_answer_unref` (function, line 513) `dns_answer_unref(q->reply_answer);`
  - `free` (function, line 522) `free(q->request_address_string);`
  - `dnssd_discovered_service_unref` (function, line 524) `dnssd_discovered_service_unref(q->dnsservice_request);`
  - `dns_service_browser_unref` (function, line 526) `dns_service_browser_unref(q->service_browser_request);`
  - `hook_query_free` (function, line 528) `hook_query_free(q->hook_query);`
  - `_cleanup_` (function, line 593) `_cleanup_(dns_question_unrefp) DnsQuestion *new_question = dns_question_new(dns_question_size(*question));`
  - `DNS_ANSWER_REPLACE` (function, line 1144) `DNS_ANSWER_REPLACE(q->answer, dns_answer_ref(t->answer));`
  - `DNS_PACKET_REPLACE` (function, line 1150) `DNS_PACKET_REPLACE(q->answer_full_packet, dns_packet_ref(t->received));`
  - `SET_FLAG` (function, line 1203) `SET_FLAG(q->answer_query_flags, SD_RESOLVED_AUTHENTICATED, has_authenticated && !has_non_authenticated);`
  - `incomplete` (function, line 1508) `* with a CNAME chain that ultimately is incomplete (i.e. a non-empty but truncated * CNAME chain) then we better follow up ourselves and ask for the rest of the * chain. This is particular relevant si`
  - `dns_question_first_name` (function, line 1569) `return dns_question_first_name(q->question_idna);`
  - `SD_RESOLVED_FLAGS_MAKE` (function, line 1659) `return SD_RESOLVED_FLAGS_MAKE(q->answer_protocol, q->answer_family, dns_query_fully_authenticated(q), dns_query_fully_confidential(q)) | (q->answer_query_flags & (SD_RESOLVED_FROM_MASK|SD_RESOLVED_SYN`
  - `QUERIES_MAX` (macro, line 28) `#define QUERIES_MAX`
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
  - `LIST_FIELDS` (function, line 23) `LIST_FIELDS(DnsQueryCandidate, candidates_by_query);`
  - `LIST_HEAD` (function, line 63) `LIST_HEAD(DnsQuery, auxiliary_queries);`
  - `void` (function, line 117) `void (*complete)(DnsQuery* q);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 132) `DECLARE_TRIVIAL_REF_UNREF_FUNC(DnsQueryCandidate, dns_query_candidate);`
  - `dns_query_candidate_notify` (function, line 135) `void dns_query_candidate_notify(DnsQueryCandidate *c);`
  - `dns_query_new` (function, line 137) `int dns_query_new(Manager *m, DnsQuery **ret, DnsQuestion *question_utf8, DnsQuestion *question_idna, DnsPacket *question_bypass, int ifindex, uint64_t flags);`
  - `dns_query_free` (function, line 139) `DnsQuery *dns_query_free(DnsQuery *q);`
  - `dns_query_make_auxiliary` (function, line 140) `int dns_query_make_auxiliary(DnsQuery *q, DnsQuery *auxiliary_for);`
  - `dns_query_go` (function, line 142) `int dns_query_go(DnsQuery *q);`
  - `dns_query_ready` (function, line 144) `void dns_query_ready(DnsQuery *q);`
  - `dns_query_process_cname_one` (function, line 145) `int dns_query_process_cname_one(DnsQuery *q);`
  - `dns_query_process_cname_many` (function, line 147) `int dns_query_process_cname_many(DnsQuery *q);`
  - `dns_query_complete` (function, line 148) `void dns_query_complete(DnsQuery *q, DnsTransactionState state);`
  - `dns_query_question_for_protocol` (function, line 150) `DnsQuestion* dns_query_question_for_protocol(DnsQuery *q, DnsProtocol protocol);`
  - `dns_query_string` (function, line 152) `const char* dns_query_string(DnsQuery *q);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 154) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsQuery*, dns_query_free);`
  - `dns_query_fully_authenticated` (function, line 156) `bool dns_query_fully_authenticated(DnsQuery *q);`
  - `dns_query_fully_confidential` (function, line 158) `bool dns_query_fully_confidential(DnsQuery *q);`
  - `dns_query_fully_authoritative` (function, line 159) `bool dns_query_fully_authoritative(DnsQuery *q);`
  - `validate_and_mangle_query_flags` (function, line 160) `int validate_and_mangle_query_flags(Manager *manager, uint64_t *flags, const char *name, uint64_t ok);`
  - `dns_query_reply_flags_make` (function, line 162) `uint64_t dns_query_reply_flags_make(DnsQuery *q);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`

## src/resolve/resolved-dns-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_scope_new` (function, line 46) `int dns_scope_new(
                Manager *m,
                DnsScope **ret,
                Dn...`
  - `dns_scope_abort_transactions` (function, line 118) `static void dns_scope_abort_transactions(DnsScope *s)`
  - `dns_scope_free` (function, line 136) `DnsScope* dns_scope_free(DnsScope *s)`
  - `dns_scope_get_dns_server` (function, line 173) `DnsServer *dns_scope_get_dns_server(DnsScope *s)`
  - `dns_scope_get_n_dns_servers` (function, line 188) `unsigned dns_scope_get_n_dns_servers(DnsScope *s)`
  - `dns_scope_next_dns_server` (function, line 203) `void dns_scope_next_dns_server(DnsScope *s, DnsServer *if_current)`
  - `dns_scope_packet_received` (function, line 220) `void dns_scope_packet_received(DnsScope *s, usec_t rtt)`
  - `dns_scope_packet_lost` (function, line 230) `void dns_scope_packet_lost(DnsScope *s, usec_t usec)`
  - `dns_scope_emit_one` (function, line 237) `static int dns_scope_emit_one(DnsScope *s, int fd, int family, DnsPacket *p)`
  - `dns_scope_emit_udp` (function, line 370) `int dns_scope_emit_udp(DnsScope *s, int fd, int af, DnsPacket *p)`
  - `dns_scope_socket` (function, line 395) `static int dns_scope_socket(
                DnsScope *s,
                int type,
             ...`
  - `dns_scope_socket_udp` (function, line 558) `int dns_scope_socket_udp(DnsScope *s, DnsServer *server)`
  - `dns_scope_socket_tcp` (function, line 562) `int dns_scope_socket_tcp(DnsScope *s, int family, const union in_addr_union *address, DnsServer *...`
  - `match_link_local_reverse_lookups` (function, line 570) `static DnsScopeMatch match_link_local_reverse_lookups(const char *domain)`
  - `match_subnet_reverse_lookups` (function, line 585) `static DnsScopeMatch match_subnet_reverse_lookups(
                DnsScope *s,
                c...`
  - `LIST_FOREACH` (function, line 620) `LIST_FOREACH(addresses, a, s->link->addresses)`
  - `dns_refuse_special_use_domain` (function, line 653) `static bool dns_refuse_special_use_domain(const char *domain, DnsQuestion *question)`
  - `dns_scope_good_domain` (function, line 673) `DnsScopeMatch dns_scope_good_domain(
                DnsScope *s,
                DnsQuery *q,
  ...`
  - `DNS_QUESTION_FOREACH` (function, line 762) `DNS_QUESTION_FOREACH(t, question)
                                if (!IN_SET(t->type, DNS_TYPE_A...`
  - `LIST_FOREACH` (function, line 780) `LIST_FOREACH(domains, d, dns_scope_get_search_domains(s))`
  - `dns_scope_good_key` (function, line 900) `bool dns_scope_good_key(DnsScope *s, const DnsResourceKey *key)`
  - `dns_scope_multicast_membership` (function, line 944) `static int dns_scope_multicast_membership(DnsScope *s, bool b, struct in_addr in, struct in6_addr...`
  - `dns_scope_llmnr_membership` (function, line 998) `int dns_scope_llmnr_membership(DnsScope *s, bool b)`
  - `dns_scope_mdns_membership` (function, line 1007) `int dns_scope_mdns_membership(DnsScope *s, bool b)`
  - `dns_scope_make_reply_packet` (function, line 1016) `int dns_scope_make_reply_packet(
                DnsScope *s,
                uint16_t id,
      ...`
  - `dns_scope_verify_conflicts` (function, line 1078) `static void dns_scope_verify_conflicts(DnsScope *s, DnsPacket *p)`
  - `dns_scope_process_query` (function, line 1092) `void dns_scope_process_query(DnsScope *s, DnsStream *stream, DnsPacket *p)`
  - `dns_scope_find_transaction` (function, line 1195) `DnsTransaction *dns_scope_find_transaction(
                DnsScope *scope,
                DnsR...`
  - `LIST_FOREACH` (function, line 1208) `LIST_FOREACH(transactions_by_key, t, first)`
  - `dns_scope_make_conflict_packet` (function, line 1241) `static int dns_scope_make_conflict_packet(
                DnsScope *s,
                DnsResour...`
  - `on_conflict_dispatch` (function, line 1288) `static int on_conflict_dispatch(sd_event_source *es, usec_t usec, void *userdata)`
  - `dns_scope_notify_conflict` (function, line 1319) `int dns_scope_notify_conflict(DnsScope *scope, DnsResourceRecord *rr)`
  - `dns_scope_check_conflicts` (function, line 1355) `void dns_scope_check_conflicts(DnsScope *scope, DnsPacket *p)`
  - `DNS_ANSWER_FOREACH` (function, line 1387) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `dns_scope_dump` (function, line 1408) `void dns_scope_dump(DnsScope *s, FILE *f)`
  - `dns_scope_get_search_domains` (function, line 1456) `DnsSearchDomain *dns_scope_get_search_domains(DnsScope *s)`
  - `dns_scope_name_wants_search_domain` (function, line 1470) `bool dns_scope_name_wants_search_domain(DnsScope *s, const char *name)`
  - `dns_scope_network_good` (function, line 1489) `bool dns_scope_network_good(DnsScope *s)`
  - `dns_scope_ifindex` (function, line 1504) `int dns_scope_ifindex(DnsScope *s)`
  - `dns_scope_ifname` (function, line 1513) `const char* dns_scope_ifname(DnsScope *s)`
  - `on_announcement_timeout` (function, line 1522) `static int on_announcement_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_scope_announce` (function, line 1533) `int dns_scope_announce(DnsScope *scope, bool goodbye)`
  - `HASHMAP_FOREACH` (function, line 1567) `HASHMAP_FOREACH(z, scope->zone.by_key)`
  - `HASHMAP_FOREACH` (function, line 1600) `HASHMAP_FOREACH(z, scope->zone.by_key)
                LIST_FOREACH (by_key, i, z)`
  - `SET_FOREACH` (function, line 1618) `SET_FOREACH(service_type, types)`
  - `dns_scope_add_dnssd_registered_services` (function, line 1672) `int dns_scope_add_dnssd_registered_services(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 1683) `HASHMAP_FOREACH(service, scope->manager->dnssd_registered_services)`
  - `LIST_FOREACH` (function, line 1700) `LIST_FOREACH(items, txt_data, service->txt_data_items)`
  - `dns_scope_remove_dnssd_registered_services` (function, line 1710) `int dns_scope_remove_dnssd_registered_services(DnsScope *scope)`
  - `HASHMAP_FOREACH` (function, line 1726) `HASHMAP_FOREACH(service, scope->manager->dnssd_registered_services)`
  - `dns_scope_has_route_only_domains` (function, line 1737) `static bool dns_scope_has_route_only_domains(DnsScope *scope)`
  - `LIST_FOREACH` (function, line 1756) `LIST_FOREACH(domains, domain, first)`
  - `dns_scope_is_default_route` (function, line 1771) `bool dns_scope_is_default_route(DnsScope *scope)`
  - `dns_scope_to_json` (function, line 1801) `int dns_scope_to_json(DnsScope *scope, bool with_cache, sd_json_variant **ret)`
  - `dns_type_suitable_for_protocol` (function, line 1829) `int dns_type_suitable_for_protocol(uint16_t type, DnsProtocol protocol)`
  - `dns_question_types_suitable_for_protocol` (function, line 1875) `int dns_question_types_suitable_for_protocol(DnsQuestion *q, DnsProtocol protocol)`
  - `DNS_QUESTION_FOREACH` (function, line 1882) `DNS_QUESTION_FOREACH(key, q)`
  - `assert` (function, line 57) `assert(m);`
  - `LIST_PREPEND` (function, line 102) `LIST_PREPEND(scopes, m->dns_scopes, s);`
  - `log_debug` (function, line 107) `log_debug("New scope on link %s, protocol %s, family %s, origin %s, delegate %s", link ? link->ifname : "*", dns_protocol_to_string(protocol), family == AF_UNSPEC ? "*" : af_to_name(family), dns_scope`
  - `dns_transaction_free` (function, line 132) `dns_transaction_free(t);`
  - `hashmap_free` (function, line 154) `hashmap_free(s->transactions_by_key);`
  - `ordered_hashmap_free` (function, line 156) `ordered_hashmap_free(s->conflict_queue);`
  - `sd_event_source_disable_unref` (function, line 158) `sd_event_source_disable_unref(s->conflict_event_source);`
  - `dns_cache_flush` (function, line 163) `dns_cache_flush(&s->cache);`
  - `dns_zone_flush` (function, line 165) `dns_zone_flush(&s->zone);`
  - `dns_browse_services_purge` (function, line 168) `dns_browse_services_purge(s->manager, s->family);`
  - `LIST_REMOVE` (function, line 169) `LIST_REMOVE(scopes, s->manager->dns_scopes, s);`
  - `mfree` (function, line 171) `return mfree(s);`
  - `link_get_dns_server` (function, line 182) `return link_get_dns_server(s->link);`
  - `dns_delegate_get_dns_server` (function, line 184) `return dns_delegate_get_dns_server(s->delegate);`
  - `manager_get_dns_server` (function, line 185) `else return manager_get_dns_server(s->manager);`
  - `manager_next_dns_server` (function, line 217) `else manager_next_dns_server(s->manager, if_current);`
  - `dns_packet_set_flags` (function, line 383) `dns_packet_set_flags(p, true, true);`
  - `TAKE_FD` (function, line 555) `return TAKE_FD(fd);`
  - `connect` (function, line 565) `* for calling connect() or sendmsg(). This is required by TCP * Fast Open, to be able to send the initial SYN packet along * with the first data packet. */ return dns_scope_socket(s, SOCK_STREAM, fami`
  - `assert_not_reached` (function, line 895) `default: assert_not_reached();`
  - `DNS_PACKET_HEADER` (function, line 1048) `DNS_PACKET_HEADER(p)->flags = htobe16(DNS_PACKET_MAKE_FLAGS( 1 /* qr */, 0 /* opcode */, c_or_aa, 0 /* tc */, tentative, 0 /* (ra) */, 0 /* (ad) */, 0 /* (cd) */, rcode));`
  - `log_debug_errno` (function, line 1120) `log_debug_errno(r, "Failed to extract resource records from incoming packet: %m");`
  - `log_error_errno` (function, line 1308) `log_error_errno(r, "Failed to make conflict packet: %m");`
  - `dns_resource_key_ref` (function, line 1334) `dns_resource_key_ref(rr->key);`
  - `dns_resource_record_ref` (function, line 1336) `dns_resource_record_ref(rr);`
  - `random_u64_range` (function, line 1345) `random_u64_range(LLMNR_JITTER_INTERVAL_USEC), 0, on_conflict_dispatch, scope);`
  - `fputs` (function, line 1414) `fputs("[Scope protocol=", f);`
  - `dns_zone_dump` (function, line 1448) `dns_zone_dump(&s->zone, f);`
  - `dns_cache_dump` (function, line 1453) `dns_cache_dump(&s->cache, f);`
  - `manager_routable` (function, line 1501) `return manager_routable(s->manager);`
  - `dns_zone_remove_rr` (function, line 1728) `dns_zone_remove_rr(&scope->zone, service->ptr_rr);`
  - `sd_json_buildo` (function, line 1814) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_STRING("protocol", dns_protocol_to_string(scope->protocol)), SD_JSON_BUILD_PAIR_CONDITION(scope->family != AF_UNSPEC, "family", SD_JSON_BUILD_INTEGER(sco`
  - `IN_SET` (function, line 1849) `case DNS_PROTOCOL_LLMNR: return IN_SET(type, DNS_TYPE_ANY, DNS_TYPE_A, DNS_TYPE_AAAA, DNS_TYPE_CNAME, DNS_TYPE_PTR, DNS_TYPE_TXT);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1897) `DEFINE_STRING_TABLE_LOOKUP(dns_scope_origin, DnsScopeOrigin);`
  - `MULTICAST_RATELIMIT_INTERVAL_USEC` (macro, line 39) `#define MULTICAST_RATELIMIT_INTERVAL_USEC`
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
  - `LIST_HEAD` (function, line 60) `LIST_HEAD(DnsQueryCandidate, query_candidates);`
  - `LIST_FIELDS` (function, line 71) `LIST_FIELDS(DnsScope, scopes);`
  - `dns_scope_new` (function, line 76) `int dns_scope_new(Manager *m, DnsScope **ret, DnsScopeOrigin origin, Link *link, DnsDelegate *delegate, DnsProtocol protocol, int family);`
  - `dns_scope_free` (function, line 78) `DnsScope* dns_scope_free(DnsScope *s);`
  - `dns_scope_packet_received` (function, line 79) `void dns_scope_packet_received(DnsScope *s, usec_t rtt);`
  - `dns_scope_packet_lost` (function, line 81) `void dns_scope_packet_lost(DnsScope *s, usec_t usec);`
  - `dns_scope_emit_udp` (function, line 82) `int dns_scope_emit_udp(DnsScope *s, int fd, int af, DnsPacket *p);`
  - `dns_scope_socket_tcp` (function, line 84) `int dns_scope_socket_tcp(DnsScope *s, int family, const union in_addr_union *address, DnsServer *server, uint16_t port, union sockaddr_union *ret_socket_address);`
  - `dns_scope_socket_udp` (function, line 85) `int dns_scope_socket_udp(DnsScope *s, DnsServer *server);`
  - `dns_scope_good_domain` (function, line 86) `DnsScopeMatch dns_scope_good_domain(DnsScope *s, DnsQuery *q, uint64_t query_flags);`
  - `dns_scope_good_key` (function, line 88) `bool dns_scope_good_key(DnsScope *s, const DnsResourceKey *key);`
  - `dns_scope_get_dns_server` (function, line 89) `DnsServer *dns_scope_get_dns_server(DnsScope *s);`
  - `dns_scope_get_n_dns_servers` (function, line 91) `unsigned dns_scope_get_n_dns_servers(DnsScope *s);`
  - `dns_scope_next_dns_server` (function, line 92) `void dns_scope_next_dns_server(DnsScope *s, DnsServer *if_current);`
  - `dns_scope_llmnr_membership` (function, line 93) `int dns_scope_llmnr_membership(DnsScope *s, bool b);`
  - `dns_scope_mdns_membership` (function, line 95) `int dns_scope_mdns_membership(DnsScope *s, bool b);`
  - `dns_scope_make_reply_packet` (function, line 96) `int dns_scope_make_reply_packet(DnsScope *s, uint16_t id, int rcode, DnsQuestion *q, DnsAnswer *answer, DnsAnswer *soa, bool tentative, DnsPacket **ret);`
  - `dns_scope_process_query` (function, line 98) `void dns_scope_process_query(DnsScope *s, DnsStream *stream, DnsPacket *p);`
  - `dns_scope_find_transaction` (function, line 99) `DnsTransaction *dns_scope_find_transaction(DnsScope *scope, DnsResourceKey *key, uint64_t query_flags);`
  - `dns_scope_notify_conflict` (function, line 101) `int dns_scope_notify_conflict(DnsScope *scope, DnsResourceRecord *rr);`
  - `dns_scope_check_conflicts` (function, line 103) `void dns_scope_check_conflicts(DnsScope *scope, DnsPacket *p);`
  - `dns_scope_dump` (function, line 104) `void dns_scope_dump(DnsScope *s, FILE *f);`
  - `dns_scope_get_search_domains` (function, line 106) `DnsSearchDomain *dns_scope_get_search_domains(DnsScope *s);`
  - `dns_scope_name_wants_search_domain` (function, line 108) `bool dns_scope_name_wants_search_domain(DnsScope *s, const char *name);`
  - `dns_scope_network_good` (function, line 110) `bool dns_scope_network_good(DnsScope *s);`
  - `dns_scope_ifindex` (function, line 112) `int dns_scope_ifindex(DnsScope *s);`
  - `dns_scope_ifname` (function, line 114) `const char* dns_scope_ifname(DnsScope *s);`
  - `dns_scope_announce` (function, line 115) `int dns_scope_announce(DnsScope *scope, bool goodbye);`
  - `dns_scope_add_dnssd_registered_services` (function, line 117) `int dns_scope_add_dnssd_registered_services(DnsScope *scope);`
  - `dns_scope_remove_dnssd_registered_services` (function, line 119) `int dns_scope_remove_dnssd_registered_services(DnsScope *scope);`
  - `dns_scope_is_default_route` (function, line 120) `bool dns_scope_is_default_route(DnsScope *scope);`
  - `dns_scope_to_json` (function, line 122) `int dns_scope_to_json(DnsScope *scope, bool with_cache, sd_json_variant **ret);`
  - `dns_type_suitable_for_protocol` (function, line 124) `int dns_type_suitable_for_protocol(uint16_t type, DnsProtocol protocol);`
  - `dns_question_types_suitable_for_protocol` (function, line 126) `int dns_question_types_suitable_for_protocol(DnsQuestion *q, DnsProtocol protocol);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 127) `DECLARE_STRING_TABLE_LOOKUP(dns_scope_origin, DnsScopeOrigin);`
- Depends on: `src/basic/dns-def.h`, `src/basic/list.h`, `src/basic/ratelimit.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-zone.c`, `src/resolve/test-resolved-link.c`

## src/resolve/resolved-dns-search-domain.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_search_domain_new` (function, line 11) `int dns_search_domain_new(
                Manager *m,
                DnsSearchDomain **ret,
   ...`
  - `dns_search_domain_free` (function, line 85) `static DnsSearchDomain* dns_search_domain_free(DnsSearchDomain *d)`
  - `dns_search_domain_unlink` (function, line 94) `void dns_search_domain_unlink(DnsSearchDomain *d)`
  - `dns_search_domain_move_back_and_unmark` (function, line 129) `void dns_search_domain_move_back_and_unmark(DnsSearchDomain *d)`
  - `dns_search_domain_unlink_all` (function, line 169) `void dns_search_domain_unlink_all(DnsSearchDomain *first)`
  - `dns_search_domain_unlink_marked` (function, line 181) `bool dns_search_domain_unlink_marked(DnsSearchDomain *first)`
  - `dns_search_domain_mark_all` (function, line 199) `void dns_search_domain_mark_all(DnsSearchDomain *first)`
  - `dns_search_domain_find` (function, line 207) `int dns_search_domain_find(DnsSearchDomain *first, const char *name, DnsSearchDomain **ret)`
  - `LIST_FOREACH` (function, line 213) `LIST_FOREACH(domains, d, first)`
  - `dns_search_domain_dump_to_json` (function, line 228) `int dns_search_domain_dump_to_json(DnsSearchDomain *domain, sd_json_variant **ret)`
  - `assert` (function, line 23) `assert(m);`
  - `LIST_APPEND` (function, line 59) `LIST_APPEND(domains, link->search_domains, d);`
  - `assert_not_reached` (function, line 73) `default: assert_not_reached();`
  - `free` (function, line 88) `free(d->name);`
  - `mfree` (function, line 90) `return mfree(d);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 92) `DEFINE_TRIVIAL_REF_UNREF_FUNC(DnsSearchDomain, dns_search_domain, dns_search_domain_free);`
  - `LIST_REMOVE` (function, line 107) `LIST_REMOVE(domains, d->link->search_domains, d);`
  - `dns_search_domain_unref` (function, line 126) `dns_search_domain_unref(d);`
  - `LIST_INSERT_AFTER` (function, line 149) `LIST_INSERT_AFTER(domains, d->link->search_domains, tail, d);`
  - `sd_json_buildo` (function, line 239) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_STRING("name", domain->name), SD_JSON_BUILD_PAIR_BOOLEAN("routeOnly", domain->route_only), SD_JSON_BUILD_PAIR_CONDITION(ifindex > 0, "ifindex", SD_JSON_B`
- Depends on: `src/basic/alloc-util.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-domain.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-dns-search-domain.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsSearchDomain` (struct, line 13)
  - `DnsSearchDomainType` (enum, line 7)
  - `DNS_SEARCH_DOMAIN_NAME` (function, line 49) `static inline const char* DNS_SEARCH_DOMAIN_NAME(DnsSearchDomain *d)`
  - `LIST_FIELDS` (function, line 28) `LIST_FIELDS(DnsSearchDomain, domains);`
  - `dns_search_domain_new` (function, line 30) `int dns_search_domain_new( Manager *m, DnsSearchDomain **ret, DnsSearchDomainType type, Link *link, DnsDelegate *delegate, const char *name);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 38) `DECLARE_TRIVIAL_REF_UNREF_FUNC(DnsSearchDomain, dns_search_domain);`
  - `dns_search_domain_unlink` (function, line 40) `void dns_search_domain_unlink(DnsSearchDomain *d);`
  - `dns_search_domain_move_back_and_unmark` (function, line 42) `void dns_search_domain_move_back_and_unmark(DnsSearchDomain *d);`
  - `dns_search_domain_unlink_all` (function, line 43) `void dns_search_domain_unlink_all(DnsSearchDomain *first);`
  - `dns_search_domain_unlink_marked` (function, line 45) `bool dns_search_domain_unlink_marked(DnsSearchDomain *first);`
  - `dns_search_domain_mark_all` (function, line 46) `void dns_search_domain_mark_all(DnsSearchDomain *first);`
  - `dns_search_domain_find` (function, line 47) `int dns_search_domain_find(DnsSearchDomain *first, const char *name, DnsSearchDomain **ret);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 53) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsSearchDomain*, dns_search_domain_unref);`
  - `dns_search_domain_dump_to_json` (function, line 55) `int dns_search_domain_dump_to_json(DnsSearchDomain *domain, sd_json_variant **ret);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`

## src/resolve/resolved-dns-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_server_new` (function, line 36) `int dns_server_new(
                Manager *m,
                DnsServer **ret,
                ...`
  - `dns_server_free` (function, line 136) `static DnsServer* dns_server_free(DnsServer *s)`
  - `dns_server_unlink` (function, line 153) `void dns_server_unlink(DnsServer *s)`
  - `dns_server_move_back_and_unmark` (function, line 213) `void dns_server_move_back_and_unmark(DnsServer *s)`
  - `dns_server_verified` (function, line 262) `static void dns_server_verified(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_reset_counters` (function, line 278) `static void dns_server_reset_counters(DnsServer *s)`
  - `lookups` (function, line 294) `*
         * This is particularly important to deal with certain Belkin routers which break OPT f...`
  - `dns_server_packet_lost` (function, line 335) `void dns_server_packet_lost(DnsServer *s, int protocol, DnsServerFeatureLevel level)`
  - `dns_server_packet_truncated` (function, line 352) `void dns_server_packet_truncated(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_rrsig_missing` (function, line 363) `void dns_server_packet_rrsig_missing(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_bad_opt` (function, line 376) `void dns_server_packet_bad_opt(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_rcode_downgrade` (function, line 389) `void dns_server_packet_rcode_downgrade(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_invalid` (function, line 406) `void dns_server_packet_invalid(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_do_off` (function, line 417) `void dns_server_packet_do_off(DnsServer *s, DnsServerFeatureLevel level)`
  - `dns_server_packet_udp_fragmented` (function, line 428) `void dns_server_packet_udp_fragmented(DnsServer *s, size_t fragsize)`
  - `dns_server_grace_period_expired` (function, line 441) `static bool dns_server_grace_period_expired(DnsServer *s)`
  - `dns_server_possible_feature_level` (function, line 460) `DnsServerFeatureLevel dns_server_possible_feature_level(DnsServer *s)`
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
  - `dns_server_adjust_opt` (function, line 636) `int dns_server_adjust_opt(DnsServer *server, DnsPacket *packet, DnsServerFeatureLevel level)`
  - `dns_server_ifindex` (function, line 690) `int dns_server_ifindex(const DnsServer *s)`
  - `dns_server_port` (function, line 708) `uint16_t dns_server_port(const DnsServer *s)`
  - `dns_server_string` (function, line 717) `const char* dns_server_string(DnsServer *server)`
  - `dns_server_string_full` (function, line 726) `const char* dns_server_string_full(DnsServer *server)`
  - `dns_server_dnssec_supported` (function, line 741) `bool dns_server_dnssec_supported(DnsServer *server)`
  - `dns_server_warn_downgrade` (function, line 765) `void dns_server_warn_downgrade(DnsServer *server)`
  - `dns_server_get_mtu` (function, line 781) `size_t dns_server_get_mtu(DnsServer *s)`
  - `dns_server_hash_func` (function, line 790) `static void dns_server_hash_func(const DnsServer *s, struct siphash *state)`
  - `dns_server_compare_func` (function, line 800) `static int dns_server_compare_func(const DnsServer *x, const DnsServer *y)`
  - `dns_server_unlink_all` (function, line 824) `void dns_server_unlink_all(DnsServer *first)`
  - `dns_server_unlink_on_reload` (function, line 836) `void dns_server_unlink_on_reload(DnsServer *server)`
  - `dns_server_unlink_marked` (function, line 847) `bool dns_server_unlink_marked(DnsServer *server)`
  - `dns_server_mark_all` (function, line 866) `void dns_server_mark_all(DnsServer *server)`
  - `dns_server_find` (function, line 873) `DnsServer *dns_server_find(DnsServer *first, int family, const union in_addr_union *in_addr, uint...`
  - `manager_add_dns_server_by_string` (function, line 885) `static int manager_add_dns_server_by_string(Manager *m, DnsServerType type, const char *word)`
  - `manager_parse_dns_server_string_and_warn` (function, line 931) `int manager_parse_dns_server_string_and_warn(Manager *m, DnsServerType type, const char *string)`
  - `manager_add_search_domain_by_string` (function, line 950) `static int manager_add_search_domain_by_string(Manager *m, const char *domain)`
  - `manager_parse_search_domains_and_warn` (function, line 988) `int manager_parse_search_domains_and_warn(Manager *m, const char *string)`
  - `manager_get_first_dns_server` (function, line 1007) `DnsServer *manager_get_first_dns_server(Manager *m, DnsServerType t)`
  - `manager_set_dns_server` (function, line 1023) `DnsServer *manager_set_dns_server(Manager *m, DnsServer *s)`
  - `manager_search_default_route_dns_server` (function, line 1047) `static bool manager_search_default_route_dns_server(Manager *m)`
  - `LIST_FOREACH` (function, line 1050) `LIST_FOREACH(scopes, scope, m->dns_scopes)`
  - `manager_get_dns_server` (function, line 1067) `DnsServer *manager_get_dns_server(Manager *m)`
  - `manager_next_dns_server` (function, line 1094) `void manager_next_dns_server(Manager *m, DnsServer *if_current)`
  - `dns_server_get_dnssec_mode` (function, line 1119) `DnssecMode dns_server_get_dnssec_mode(DnsServer *s)`
  - `dns_server_get_dns_over_tls_mode` (function, line 1128) `DnsOverTlsMode dns_server_get_dns_over_tls_mode(DnsServer *s)`
  - `dns_server_flush_cache` (function, line 1137) `void dns_server_flush_cache(DnsServer *s)`
  - `dns_server_reset_features` (function, line 1160) `void dns_server_reset_features(DnsServer *s)`
  - `dns_server_reset_features_all` (function, line 1182) `void dns_server_reset_features_all(DnsServer *s)`
  - `dns_server_dump` (function, line 1187) `void dns_server_dump(DnsServer *s, FILE *f)`
  - `dns_server_unref_stream` (function, line 1242) `void dns_server_unref_stream(DnsServer *s)`
  - `dns_server_scope` (function, line 1256) `DnsScope *dns_server_scope(DnsServer *s)`
  - `dns_server_dump_state_to_json` (function, line 1287) `int dns_server_dump_state_to_json(DnsServer *server, sd_json_variant **ret)`
  - `dns_server_is_accessible` (function, line 1312) `int dns_server_is_accessible(DnsServer *s)`
  - `dns_server_reset_accessible_all` (function, line 1353) `void dns_server_reset_accessible_all(DnsServer *first)`
  - `dns_server_dump_configuration_to_json` (function, line 1358) `int dns_server_dump_configuration_to_json(DnsServer *server, sd_json_variant **ret)`
  - `assert` (function, line 52) `assert(m);`
  - `LIST_APPEND` (function, line 101) `LIST_APPEND(servers, link->dns_servers, s);`
  - `assert_not_reached` (function, line 120) `default: assert_not_reached();`
  - `dnstls_server_free` (function, line 143) `dnstls_server_free(s);`
  - `free` (function, line 145) `free(s->server_string);`
  - `mfree` (function, line 149) `return mfree(s);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 151) `DEFINE_TRIVIAL_REF_UNREF_FUNC(DnsServer, dns_server, dns_server_free);`
  - `LIST_REMOVE` (function, line 170) `LIST_REMOVE(servers, s->link->dns_servers, s);`
  - `dns_server_unref` (function, line 210) `dns_server_unref(s);`
  - `LIST_INSERT_AFTER` (function, line 236) `LIST_INSERT_AFTER(servers, s->link->dns_servers, tail, s);`
  - `log_debug` (function, line 270) `log_debug("Verified we get a response at feature level %s from DNS server %s.", dns_server_feature_level_to_string(level), strna(dns_server_string_full(s)));`
  - `assert_se` (function, line 275) `assert_se(sd_event_now(s->manager->event, CLOCK_BOOTTIME, &s->verified_usec) >= 0);`
  - `log_info` (function, line 490) `log_info("Grace period over, resuming full feature set (%s) for DNS server %s.", dns_server_feature_level_to_string(s->possible_feature_level), strna(dns_server_string_full(s)));`
  - `layout` (function, line 527) `* level that actually has an influence on the packet layout (and not just the * transport). */ log_debug("Got invalid packet from server, downgrading protocol...");`
  - `log_full` (function, line 627) `log_full(log_level, "Using degraded feature set %s instead of %s for DNS server %s.", dns_server_feature_level_to_string(s->possible_feature_level), dns_server_feature_level_to_string(p), strna(dns_se`
  - `dns_packet_append_opt` (function, line 687) `return dns_packet_append_opt(packet, packet_size, edns_do, /* include_rfc6975= */ true, NULL, 0, NULL);`
  - `log_struct` (function, line 771) `log_struct(LOG_NOTICE, LOG_MESSAGE_ID(SD_MESSAGE_DNSSEC_DOWNGRADE_STR), LOG_MESSAGE("Server %s does not support DNSSEC, downgrading to non-DNSSEC mode.", strna(dns_server_string_full(server))), LOG_IT`
  - `manager_find_mtu` (function, line 787) `return manager_find_mtu(s->manager);`
  - `siphash24_compress_typesafe` (function, line 793) `siphash24_compress_typesafe(s->family, state);`
  - `in_addr_hash_func` (function, line 795) `in_addr_hash_func(&s->address, s->family, state);`
  - `siphash24_compress_string` (function, line 798) `siphash24_compress_string(s->server_name, state);`
  - `strcmp_ptr` (function, line 819) `return strcmp_ptr(x->server_name, y->server_name);`
  - `DEFINE_HASH_OPS` (function, line 822) `DEFINE_HASH_OPS(dns_server_hash_ops, DnsServer, dns_server_hash_func, dns_server_compare_func);`
  - `manager_mark_dns_servers` (function, line 913) `* manager_mark_dns_servers() and manager_flush_marked_dns_servers(). */ dns_server_move_back_and_unmark(s);`
  - `manager_read_resolv_conf` (function, line 1072) `manager_read_resolv_conf(m);`
  - `manager_get_dnssec_mode` (function, line 1125) `return manager_get_dnssec_mode(s->manager);`
  - `manager_get_dns_over_tls_mode` (function, line 1134) `return manager_get_dns_over_tls_mode(s->manager);`
  - `dns_cache_flush` (function, line 1157) `dns_cache_flush(&scope->cache);`
  - `fputs` (function, line 1193) `fputs("[Server ", f);`
  - `fputc` (function, line 1210) `fputc('\n', f);`
  - `fprintf` (function, line 1223) `fprintf(f, "\tMaximum UDP fragment size received: %zu\n" "\tFailed UDP attempts: %u\n" "\tFailed TCP attempts: %u\n" "\tSeen truncated packet: %s\n" "\tSeen OPT RR getting lost: %s\n" "\tSeen RRSIG RR`
  - `dns_stream_unref` (function, line 1254) `dns_stream_unref(ref);`
  - `sd_json_buildo` (function, line 1292) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_STRING("Server", strna(dns_server_string_full(server))), SD_JSON_BUILD_PAIR_STRING("Type", strna(dns_server_type_to_string(server->type))), SD_JSON_BUILD`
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
  - `dns_server_is_fallback` (function, line 178) `static inline bool dns_server_is_fallback(DnsServer *s)`
  - `dns_server_reset_accessible` (function, line 187) `static inline void dns_server_reset_accessible(DnsServer *s)`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 18) `DECLARE_STRING_TABLE_LOOKUP(dns_server_type, DnsServerType);`
  - `LIST_FIELDS` (function, line 93) `LIST_FIELDS(DnsServer, servers);`
  - `dns_server_new` (function, line 101) `int dns_server_new( Manager *m, DnsServer **ret, DnsServerType type, Link *link, DnsDelegate *delegate, int family, const union in_addr_union *in_addr, uint16_t port, int ifindex, const char *server_n`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 114) `DECLARE_TRIVIAL_REF_UNREF_FUNC(DnsServer, dns_server);`
  - `dns_server_unlink` (function, line 116) `void dns_server_unlink(DnsServer *s);`
  - `dns_server_move_back_and_unmark` (function, line 118) `void dns_server_move_back_and_unmark(DnsServer *s);`
  - `dns_server_packet_received` (function, line 119) `void dns_server_packet_received(DnsServer *s, int protocol, DnsServerFeatureLevel level, size_t fragsize);`
  - `dns_server_packet_lost` (function, line 121) `void dns_server_packet_lost(DnsServer *s, int protocol, DnsServerFeatureLevel level);`
  - `dns_server_packet_truncated` (function, line 122) `void dns_server_packet_truncated(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_rrsig_missing` (function, line 123) `void dns_server_packet_rrsig_missing(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_bad_opt` (function, line 124) `void dns_server_packet_bad_opt(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_rcode_downgrade` (function, line 125) `void dns_server_packet_rcode_downgrade(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_invalid` (function, line 126) `void dns_server_packet_invalid(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_do_off` (function, line 127) `void dns_server_packet_do_off(DnsServer *s, DnsServerFeatureLevel level);`
  - `dns_server_packet_udp_fragmented` (function, line 128) `void dns_server_packet_udp_fragmented(DnsServer *s, size_t fragsize);`
  - `dns_server_possible_feature_level` (function, line 129) `DnsServerFeatureLevel dns_server_possible_feature_level(DnsServer *s);`
  - `dns_server_adjust_opt` (function, line 131) `int dns_server_adjust_opt(DnsServer *server, DnsPacket *packet, DnsServerFeatureLevel level);`
  - `dns_server_string` (function, line 133) `const char* dns_server_string(DnsServer *server);`
  - `dns_server_string_full` (function, line 135) `const char* dns_server_string_full(DnsServer *server);`
  - `dns_server_ifindex` (function, line 136) `int dns_server_ifindex(const DnsServer *s);`
  - `dns_server_port` (function, line 137) `uint16_t dns_server_port(const DnsServer *s);`
  - `dns_server_dnssec_supported` (function, line 138) `bool dns_server_dnssec_supported(DnsServer *server);`
  - `dns_server_warn_downgrade` (function, line 140) `void dns_server_warn_downgrade(DnsServer *server);`
  - `dns_server_find` (function, line 142) `DnsServer *dns_server_find(DnsServer *first, int family, const union in_addr_union *in_addr, uint16_t port, int ifindex, const char *name);`
  - `dns_server_unlink_all` (function, line 144) `void dns_server_unlink_all(DnsServer *first);`
  - `dns_server_unlink_on_reload` (function, line 146) `void dns_server_unlink_on_reload(DnsServer *server);`
  - `dns_server_unlink_marked` (function, line 147) `bool dns_server_unlink_marked(DnsServer *first);`
  - `dns_server_mark_all` (function, line 148) `void dns_server_mark_all(DnsServer *server);`
  - `manager_parse_search_domains_and_warn` (function, line 149) `int manager_parse_search_domains_and_warn(Manager *m, const char *string);`
  - `manager_parse_dns_server_string_and_warn` (function, line 151) `int manager_parse_dns_server_string_and_warn(Manager *m, DnsServerType type, const char *string);`
  - `manager_get_first_dns_server` (function, line 152) `DnsServer *manager_get_first_dns_server(Manager *m, DnsServerType t);`
  - `manager_set_dns_server` (function, line 154) `DnsServer *manager_set_dns_server(Manager *m, DnsServer *s);`
  - `manager_get_dns_server` (function, line 156) `DnsServer *manager_get_dns_server(Manager *m);`
  - `manager_next_dns_server` (function, line 157) `void manager_next_dns_server(Manager *m, DnsServer *if_current);`
  - `dns_server_get_dnssec_mode` (function, line 158) `DnssecMode dns_server_get_dnssec_mode(DnsServer *s);`
  - `dns_server_get_dns_over_tls_mode` (function, line 160) `DnsOverTlsMode dns_server_get_dns_over_tls_mode(DnsServer *s);`
  - `dns_server_get_mtu` (function, line 161) `size_t dns_server_get_mtu(DnsServer *s);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 163) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsServer*, dns_server_unref);`
  - `dns_server_flush_cache` (function, line 167) `void dns_server_flush_cache(DnsServer *s);`
  - `dns_server_reset_features` (function, line 169) `void dns_server_reset_features(DnsServer *s);`
  - `dns_server_reset_features_all` (function, line 171) `void dns_server_reset_features_all(DnsServer *s);`
  - `dns_server_dump` (function, line 172) `void dns_server_dump(DnsServer *s, FILE *f);`
  - `dns_server_unref_stream` (function, line 174) `void dns_server_unref_stream(DnsServer *s);`
  - `dns_server_scope` (function, line 176) `DnsScope *dns_server_scope(DnsServer *s);`
  - `dns_server_dump_state_to_json` (function, line 182) `int dns_server_dump_state_to_json(DnsServer *server, sd_json_variant **ret);`
  - `dns_server_dump_configuration_to_json` (function, line 184) `int dns_server_dump_configuration_to_json(DnsServer *server, sd_json_variant **ret);`
  - `dns_server_is_accessible` (function, line 185) `int dns_server_is_accessible(DnsServer *s);`
  - `dns_server_reset_accessible_all` (function, line 190) `void dns_server_reset_accessible_all(DnsServer *first);`
  - `dns_server_hash_ops` (variable, line 165) `extern const struct hash_ops dns_server_hash_ops;`
  - `DNS_SERVER_FEATURE_LEVEL_WORST` (macro, line 31) `#define DNS_SERVER_FEATURE_LEVEL_WORST`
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
  - `dns_stream_stop` (function, line 24) `static void dns_stream_stop(DnsStream *s)`
  - `dns_stream_update_io` (function, line 35) `static int dns_stream_update_io(DnsStream *s)`
  - `dns_stream_complete` (function, line 67) `static int dns_stream_complete(DnsStream *s, int error)`
  - `dns_stream_identify` (function, line 97) `static int dns_stream_identify(DnsStream *s)`
  - `CMSG_FOREACH` (function, line 148) `CMSG_FOREACH(cmsg, &mh)`
  - `dns_stream_writev` (function, line 212) `ssize_t dns_stream_writev(DnsStream *s, const struct iovec *iov, size_t iovcnt, int flags)`
  - `dns_stream_read` (function, line 258) `static ssize_t dns_stream_read(DnsStream *s, void *buf, size_t count)`
  - `on_stream_timeout` (function, line 275) `static int on_stream_timeout(sd_event_source *es, usec_t usec, void *userdata)`
  - `dns_stream_take_read_packet` (function, line 281) `static DnsPacket *dns_stream_take_read_packet(DnsStream *s)`
  - `on_stream_io` (function, line 304) `static int on_stream_io(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `dns_stream_free` (function, line 479) `static DnsStream *dns_stream_free(DnsStream *s)`
  - `dns_stream_new` (function, line 510) `int dns_stream_new(
                Manager *m,
                DnsStream **ret,
                ...`
  - `dns_stream_write_packet` (function, line 586) `int dns_stream_write_packet(DnsStream *s, DnsPacket *p)`
  - `dns_stream_detach` (function, line 601) `void dns_stream_detach(DnsStream *s)`
  - `dns_stream_disconnect_all` (function, line 620) `int dns_stream_disconnect_all(Manager *m)`
  - `LIST_FOREACH` (function, line 634) `LIST_FOREACH(streams, s, m->dns_streams)`
  - `assert` (function, line 26) `assert(s);`
  - `dns_packet_unref` (function, line 44) `dns_packet_unref(s->write_packet);`
  - `sd_event_source_set_io_events` (function, line 64) `return sd_event_source_set_io_events(s->io_event_source, f);`
  - `_cleanup_` (function, line 69) `_cleanup_(dns_stream_unrefp) _unused_ DnsStream *ref = dns_stream_ref(s);`
  - `dns_stream_unref` (function, line 93) `dns_stream_unref(s);`
  - `TAKE_PTR` (function, line 302) `return TAKE_PTR(s->read_packet);`
  - `iovec_increment` (function, line 349) `iovec_increment(iov, ELEMENTSOF(iov), s->n_written);`
  - `DNS_PACKET_DATA` (function, line 430) `DNS_PACKET_DATA(s->read_packet) + s->n_read - sizeof(s->read_size), sizeof(s->read_size) + be16toh(s->read_size) - s->n_read);`
  - `LIST_REMOVE` (function, line 488) `LIST_REMOVE(streams, s->manager->dns_streams, s);`
  - `ORDERED_SET_FOREACH` (function, line 496) `ORDERED_SET_FOREACH(p, s->write_queue) dns_packet_unref(ordered_set_remove(s->write_queue, p));`
  - `dns_server_unref` (function, line 502) `dns_server_unref(s->server);`
  - `ordered_set_free` (function, line 503) `ordered_set_free(s->write_queue);`
  - `mfree` (function, line 505) `return mfree(s);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 508) `DEFINE_TRIVIAL_REF_UNREF_FUNC(DnsStream, dns_stream, dns_stream_free);`
  - `LIST_PREPEND` (function, line 568) `LIST_PREPEND(streams, m->dns_streams, s);`
  - `dns_packet_ref` (function, line 596) `dns_packet_ref(p);`
  - `dns_server_unref_stream` (function, line 610) `dns_server_unref_stream(s->server);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 613) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( dns_stream_hash_ops, void, trivial_hash_func, trivial_compare_func, dns_stream_unref);`
  - `log_info` (function, line 628) `log_info("Closing all remaining TCP connections.");`
  - `dns_stream_ref` (function, line 641) `dns_stream_ref(s);`
  - `DNS_STREAMS_MAX` (macro, line 20) `#define DNS_STREAMS_MAX`
  - `DNS_QUERIES_PER_STREAM` (macro, line 22) `#define DNS_QUERIES_PER_STREAM`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/time-util.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-dns-stream.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsStream` (struct, line 42)
  - `DnsStreamType` (enum, line 24)
  - `DNS_STREAM_QUEUED` (function, line 111) `static inline bool DNS_STREAM_QUEUED(DnsStream *s)`
  - `int` (function, line 76) `int (*on_packet)(DnsStream *s, DnsPacket *p);`
  - `LIST_HEAD` (function, line 79) `LIST_HEAD(DnsTransaction, transactions);`
  - `LIST_FIELDS` (function, line 88) `LIST_FIELDS(DnsStream, streams);`
  - `dns_stream_new` (function, line 91) `int dns_stream_new( Manager *m, DnsStream **ret, DnsStreamType type, DnsProtocol protocol, int fd, const union sockaddr_union *tfo_address, int (on_packet)(DnsStream*, DnsPacket*), int (complete)(DnsS`
  - `dns_stream_connect_tls` (function, line 103) `int dns_stream_connect_tls(DnsStream *s, void *tls_session);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 106) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsStream*, dns_stream_unref);`
  - `dns_stream_write_packet` (function, line 108) `int dns_stream_write_packet(DnsStream *s, DnsPacket *p);`
  - `dns_stream_writev` (function, line 110) `ssize_t dns_stream_writev(DnsStream *s, const struct iovec *iov, size_t iovcnt, int flags);`
  - `assert` (function, line 113) `assert(s);`
  - `dns_stream_detach` (function, line 120) `void dns_stream_detach(DnsStream *s);`
  - `dns_stream_disconnect_all` (function, line 122) `int dns_stream_disconnect_all(Manager *m);`
  - `DNS_STREAM_DEFAULT_TIMEOUT_USEC` (macro, line 13) `#define DNS_STREAM_DEFAULT_TIMEOUT_USEC`
  - `DNS_STREAM_STUB_TIMEOUT_USEC` (macro, line 16) `#define DNS_STREAM_STUB_TIMEOUT_USEC`
  - `DNS_STREAM_OPPORTUNISTIC_TLS_TIMEOUT_USEC` (macro, line 19) `#define DNS_STREAM_OPPORTUNISTIC_TLS_TIMEOUT_USEC`
  - `DNS_STREAM_ESTABLISHED_TIMEOUT_USEC` (macro, line 22) `#define DNS_STREAM_ESTABLISHED_TIMEOUT_USEC`
  - `DNS_STREAM_WRITE_TLS_DATA` (macro, line 32) `#define DNS_STREAM_WRITE_TLS_DATA`
- Depends on: `src/basic/list.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-forward.h`, `src/shared/dns-packet.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-manager.h`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-dns-stub.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_stub_listener_extra_hash_func` (function, line 42) `static void dns_stub_listener_extra_hash_func(const DnsStubListenerExtra *a, struct siphash *state)`
  - `dns_stub_listener_extra_compare_func` (function, line 51) `static int dns_stub_listener_extra_compare_func(const DnsStubListenerExtra *a, const DnsStubListe...`
  - `dns_stub_listener_extra_new` (function, line 79) `int dns_stub_listener_extra_new(
                Manager *m,
                DnsStubListenerExtra...`
  - `dns_stub_listener_extra_free` (function, line 97) `DnsStubListenerExtra *dns_stub_listener_extra_free(DnsStubListenerExtra *p)`
  - `stub_packet_hash_func` (function, line 109) `static void stub_packet_hash_func(const DnsPacket *p, struct siphash *state)`
  - `stub_packet_compare_func` (function, line 122) `static int stub_packet_compare_func(const DnsPacket *x, const DnsPacket *y)`
  - `reply_add_with_rrsig` (function, line 150) `static int reply_add_with_rrsig(
                DnsAnswer **reply,
                DnsResourceRe...`
  - `dns_stub_collect_answer_by_question` (function, line 175) `static int dns_stub_collect_answer_by_question(
                DnsAnswer **reply,
              ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 188) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_stub_collect_answer_by_section` (function, line 220) `static int dns_stub_collect_answer_by_section(
                DnsAnswer **reply,
               ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 236) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_stub_assign_sections` (function, line 263) `static int dns_stub_assign_sections(
                DnsQuery *q,
                DnsQuestion *qu...`
  - `dns_stub_make_reply_packet` (function, line 335) `static int dns_stub_make_reply_packet(
                DnsPacket **ret,
                size_t ma...`
  - `dns_stub_add_reply_packet_body` (function, line 368) `static int dns_stub_add_reply_packet_body(
                DnsPacket *p,
                DnsAnswe...`
  - `nsid_string` (function, line 419) `static const char *nsid_string(void)`
  - `dns_stub_finish_reply_packet` (function, line 447) `static int dns_stub_finish_reply_packet(
                DnsPacket *p,
                uint16_t i...`
  - `address_is_proxy` (function, line 499) `static bool address_is_proxy(int family, const union in_addr_union *a)`
  - `find_socket_fd` (function, line 510) `static int find_socket_fd(
                Manager *m,
                DnsStubListenerExtra *l,
 ...`
  - `dns_stub_send` (function, line 527) `static int dns_stub_send(
                Manager *m,
                DnsStubListenerExtra *l,
  ...`
  - `dns_stub_reply_with_edns0_do` (function, line 572) `static int dns_stub_reply_with_edns0_do(DnsQuery *q)`
  - `dns_stub_suppress_duplicate_section_rrs` (function, line 585) `static void dns_stub_suppress_duplicate_section_rrs(DnsQuery *q)`
  - `dns_stub_send_reply` (function, line 603) `static int dns_stub_send_reply(
                DnsQuery *q,
                int rcode)`
  - `dns_stub_send_failure` (function, line 654) `static int dns_stub_send_failure(
                Manager *m,
                DnsStubListenerExtr...`
  - `dns_stub_patch_bypass_reply_packet` (function, line 696) `static int dns_stub_patch_bypass_reply_packet(
                DnsPacket **ret,       /* Where to...`
  - `dns_stub_query_complete` (function, line 754) `static void dns_stub_query_complete(DnsQuery *query)`
  - `dns_stub_stream_complete` (function, line 892) `static int dns_stub_stream_complete(DnsStream *s, int error)`
  - `dns_stub_process_query` (function, line 913) `static void dns_stub_process_query(Manager *m, DnsStubListenerExtra *l, DnsStream *s, DnsPacket *p)`
  - `on_dns_stub_packet_internal` (function, line 1055) `static int on_dns_stub_packet_internal(sd_event_source *s, int fd, uint32_t revents, Manager *m, ...`
  - `on_dns_stub_packet` (function, line 1073) `static int on_dns_stub_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_packet_extra` (function, line 1077) `static int on_dns_stub_packet_extra(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_stream_packet` (function, line 1083) `static int on_dns_stub_stream_packet(DnsStream *s, DnsPacket *p)`
  - `on_dns_stub_stream_internal` (function, line 1098) `static int on_dns_stub_stream_internal(sd_event_source *s, int fd, uint32_t revents, Manager *m, ...`
  - `on_dns_stub_stream` (function, line 1124) `static int on_dns_stub_stream(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_dns_stub_stream_extra` (function, line 1128) `static int on_dns_stub_stream_extra(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_dns_stub_common_socket_options` (function, line 1134) `static int set_dns_stub_common_socket_options(int fd, int family)`
  - `set_dns_stub_common_tcp_socket_options` (function, line 1155) `static int set_dns_stub_common_tcp_socket_options(int fd)`
  - `manager_dns_stub_fd` (function, line 1171) `static int manager_dns_stub_fd(
                Manager *m,
                int family,
         ...`
  - `manager_dns_stub_fd_extra` (function, line 1263) `static int manager_dns_stub_fd_extra(Manager *m, DnsStubListenerExtra *l, int type)`
  - `manager_dns_stub_start` (function, line 1371) `int manager_dns_stub_start(Manager *m)`
  - `FOREACH_ELEMENT` (function, line 1396) `FOREACH_ELEMENT(s, stub_sockets)`
  - `ORDERED_SET_FOREACH` (function, line 1437) `ORDERED_SET_FOREACH(l, m->dns_extra_stub_listeners)`
  - `manager_dns_stub_stop` (function, line 1448) `void manager_dns_stub_stop(Manager *m)`
  - `assert` (function, line 44) `assert(a);`
  - `siphash24_compress_typesafe` (function, line 45) `siphash24_compress_typesafe(a->mode, state);`
  - `in_addr_hash_func` (function, line 48) `in_addr_hash_func(&a->address, a->family, state);`
  - `CMP` (function, line 69) `return CMP(a->port, b->port);`
  - `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 72) `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR( dns_stub_listener_extra_hash_ops, DnsStubListenerExtra, dns_stub_listener_extra_hash_func, dns_stub_listener_extra_compare_func, dns_stub_listener_extra_free);`
  - `hashmap_free` (function, line 104) `hashmap_free(p->queries_by_packet);`
  - `mfree` (function, line 106) `return mfree(p);`
  - `siphash24_compress` (function, line 118) `siphash24_compress(DNS_PACKET_HEADER(p), sizeof(DnsPacketHeader), state);`
  - `memcmp` (function, line 145) `return memcmp(DNS_PACKET_HEADER(x), DNS_PACKET_HEADER(y), sizeof(DnsPacketHeader));`
  - `DEFINE_PRIVATE_HASH_OPS` (function, line 148) `DEFINE_PRIVATE_HASH_OPS(stub_packet_hash_ops, DnsPacket, stub_packet_hash_func, stub_packet_compare_func);`
  - `though` (function, line 278) `* come with section information though (for example, because they were synthesized locally, and not * from a DNS packet). To deal with that we extend the assignment logic a bit: anything from the * 'a`
  - `DNS_PACKET_HEADER` (function, line 362) `DNS_PACKET_HEADER(p)->qdcount = htobe16(dns_question_size(q));`
  - `SD_ID128_MAKE` (function, line 437) `SD_ID128_MAKE(ed,d3,12,5d,16,b9,41,f9,a1,49,5f,ab,15,62,ab,27), &id);`
  - `log_debug_errno` (function, line 440) `log_debug_errno(r, "Failed to determine machine ID, ignoring: %m");`
  - `xsprintf` (function, line 443) `xsprintf(buffer, SD_ID128_FORMAT_STR ".resolved.systemd.io", SD_ID128_FORMAT_VAL(id));`
  - `dns_packet_do` (function, line 579) `return dns_packet_do(q->request_packet) && (q->answer_dnssec_result >= 0 || /* we did proper DNSSEC validation … */ dns_query_fully_authenticated(q) || /* … or we considered it authentic otherwise … *`
  - `packets` (function, line 588) `* because we built up the sections from multiple reply packets (one from each CNAME/DNAME chain * element). E.g. it could be that an RR that was included in the first reply's additional section * ends`
  - `dns_answer_remove_by_answer_keys` (function, line 600) `dns_answer_remove_by_answer_keys(&q->reply_additional, q->reply_answer);`
  - `dns_packet_payload_size_max` (function, line 618) `dns_packet_payload_size_max(q->request_packet), q->request_packet->question, &truncated);`
  - `DNS_PACKET_ID` (function, line 638) `DNS_PACKET_ID(q->request_packet), rcode, truncated, dns_query_fully_authoritative(q), DNS_PACKET_RD(q->request_packet), !!q->request_packet->opt, edns0_do, (DNS_PACKET_AD(q->request_packet) || dns_pac`
  - `log_debug` (function, line 737) `log_debug("Artificially truncating stub response, as advertised size of client is smaller than upstream one.");`
  - `dns_packet_truncate` (function, line 738) `dns_packet_truncate(c, dns_packet_payload_size_max(request));`
  - `FLAGS_SET` (function, line 773) `FLAGS_SET(q->answer_query_flags, SD_RESOLVED_AUTHENTICATED));`
  - `dns_query_question_for_protocol` (function, line 788) `dns_query_question_for_protocol(q, DNS_PROTOCOL_DNS), dns_stub_reply_with_edns0_do(q));`
  - `TAKE_PTR` (function, line 827) `TAKE_PTR(q);`
  - `assert_not_reached` (function, line 884) `case DNS_TRANSACTION_NULL: case DNS_TRANSACTION_PENDING: case DNS_TRANSACTION_VALIDATING: default: assert_not_reached();`
  - `dns_query_free` (function, line 904) `dns_query_free(q);`
  - `dns_stream_unref` (function, line 910) `dns_stream_unref(s);`
  - `log_warning` (function, line 930) `log_warning("Got packet on unexpected (i.e. non-localhost) IP range, ignoring.");`
  - `log_oom` (function, line 980) `log_oom();`
  - `log_error_errno` (function, line 1018) `log_error_errno(r, "Failed to generate query object: %m");`
  - `safe_close` (function, line 1114) `safe_close(cfd);`
  - `TAKE_FD` (function, line 1260) `return TAKE_FD(fd);`
  - `log_warning_errno` (function, line 1365) `return log_warning_errno(r, r == -EADDRINUSE ? "Another process is already listening on %s socket %s: %m" : "Failed to listen on %s socket %s: %m", type == SOCK_DGRAM ? "UDP" : "TCP", strnull(pretty))`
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
  - `dns_stub_listener_extra_new` (function, line 32) `int dns_stub_listener_extra_new(Manager *m, DnsStubListenerExtra **ret);`
  - `dns_stub_listener_extra_free` (function, line 34) `DnsStubListenerExtra *dns_stub_listener_extra_free(DnsStubListenerExtra *p);`
  - `assert` (function, line 36) `assert(p);`
  - `manager_dns_stub_stop` (function, line 40) `void manager_dns_stub_stop(Manager *m);`
  - `manager_dns_stub_start` (function, line 42) `int manager_dns_stub_start(Manager *m);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 43) `DECLARE_STRING_TABLE_LOOKUP(dns_stub_listener_mode, DnsStubListenerMode);`
  - `dns_stub_listener_extra_hash_ops` (variable, line 30) `extern const struct hash_ops dns_stub_listener_extra_hash_ops;`
- Depends on: `src/basic/in-addr-util.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.c`

## src/resolve/resolved-dns-synthesize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_synthesize_family` (function, line 19) `int dns_synthesize_family(uint64_t flags)`
  - `dns_synthesize_protocol` (function, line 37) `DnsProtocol dns_synthesize_protocol(uint64_t flags)`
  - `synthesize_localhost_rr` (function, line 55) `static int synthesize_localhost_rr(Manager *m, const DnsResourceKey *key, DnsAnswer **answer)`
  - `answer_add_ptr` (function, line 97) `static int answer_add_ptr(DnsAnswer **answer, const char *from, const char *to, int ifindex, DnsA...`
  - `synthesize_localhost_ptr` (function, line 111) `static int synthesize_localhost_ptr(Manager *m, const DnsResourceKey *key, DnsAnswer **answer)`
  - `answer_add_addresses_rr` (function, line 131) `static int answer_add_addresses_rr(
                DnsAnswer **answer,
                const cha...`
  - `answer_add_addresses_ptr` (function, line 162) `static int answer_add_addresses_ptr(
                DnsAnswer **answer,
                const ch...`
  - `synthesize_system_hostname_rr` (function, line 206) `static int synthesize_system_hostname_rr(Manager *m, const DnsResourceKey *key, int ifindex, DnsA...`
  - `synthesize_system_hostname_ptr` (function, line 248) `static int synthesize_system_hostname_ptr(Manager *m, int af, const union in_addr_union *address,...`
  - `synthesize_gateway_rr` (function, line 309) `static int synthesize_gateway_rr(
                Manager *m,
                const DnsResourceKe...`
  - `synthesize_dns_stub_rr` (function, line 353) `static int synthesize_dns_stub_rr(
                Manager *m,
                const DnsResourceK...`
  - `synthesize_dns_stub_ptr` (function, line 386) `static int synthesize_dns_stub_ptr(
                Manager *m,
                int af,
         ...`
  - `synthesize_gateway_ptr` (function, line 430) `static int synthesize_gateway_ptr(
                Manager *m,
                int af,
          ...`
  - `shall_synthesize_own_hostname_rrs` (function, line 451) `bool shall_synthesize_own_hostname_rrs(void)`
  - `dns_synthesize_answer` (function, line 465) `int dns_synthesize_answer(
                Manager *m,
                DnsQuestion *q,
          ...`
  - `DNS_QUESTION_FOREACH` (function, line 479) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_name_equal` (function, line 546) `dns_name_equal(name, "2.0.0.127.in-addr.arpa") == 0 &&
                            dns_name_equal...`
  - `assert` (function, line 58) `assert(m);`
  - `dns_answer_add` (function, line 108) `return dns_answer_add(*answer, rr, ifindex, flags, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/socket-util.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/local-addresses.h`, `src/shared/resolved-def.h`

## src/resolve/resolved-dns-synthesize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_synthesize_family` (function, line 5) `int dns_synthesize_family(uint64_t flags);`
  - `dns_synthesize_protocol` (function, line 7) `DnsProtocol dns_synthesize_protocol(uint64_t flags);`
  - `dns_synthesize_answer` (function, line 8) `int dns_synthesize_answer(Manager *m, DnsQuestion *q, int ifindex, DnsAnswer **ret);`
  - `shall_synthesize_own_hostname_rrs` (function, line 10) `bool shall_synthesize_own_hostname_rrs(void);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-synthesize.c`

## src/resolve/resolved-dns-transaction.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_transaction_reset_answer` (function, line 36) `static void dns_transaction_reset_answer(DnsTransaction *t)`
  - `dns_transaction_flush_dnssec_transactions` (function, line 51) `static void dns_transaction_flush_dnssec_transactions(DnsTransaction *t)`
  - `dns_transaction_close_connection` (function, line 63) `static void dns_transaction_close_connection(
                DnsTransaction *t,
                ...`
  - `dns_transaction_stop_timeout` (function, line 109) `static void dns_transaction_stop_timeout(DnsTransaction *t)`
  - `dns_transaction_free` (function, line 115) `DnsTransaction* dns_transaction_free(DnsTransaction *t)`
  - `dns_transaction_gc` (function, line 187) `DnsTransaction* dns_transaction_gc(DnsTransaction *t)`
  - `pick_new_id` (function, line 209) `static uint16_t pick_new_id(Manager *m)`
  - `key_ok` (function, line 225) `static int key_ok(
                DnsScope *scope,
                DnsResourceKey *key)`
  - `dns_transaction_new` (function, line 248) `int dns_transaction_new(
                DnsTransaction **ret,
                DnsScope *s,
     ...`
  - `DNS_QUESTION_FOREACH` (function, line 275) `DNS_QUESTION_FOREACH(qk, bypass->question)`
  - `dns_transaction_shuffle_id` (function, line 344) `static void dns_transaction_shuffle_id(DnsTransaction *t)`
  - `dns_transaction_tentative` (function, line 360) `static void dns_transaction_tentative(DnsTransaction *t, DnsPacket *p)`
  - `dns_transaction_complete` (function, line 404) `void dns_transaction_complete(DnsTransaction *t, DnsTransactionState state)`
  - `dns_transaction_complete_errno` (function, line 471) `static void dns_transaction_complete_errno(DnsTransaction *t, int error)`
  - `dns_transaction_pick_server` (function, line 479) `static int dns_transaction_pick_server(DnsTransaction *t)`
  - `dns_transaction_retry` (function, line 518) `static void dns_transaction_retry(DnsTransaction *t, bool next_server)`
  - `dns_transaction_limited_retry` (function, line 539) `static bool dns_transaction_limited_retry(DnsTransaction *t)`
  - `dns_transaction_maybe_restart` (function, line 551) `static int dns_transaction_maybe_restart(DnsTransaction *t)`
  - `on_transaction_stream_error` (function, line 581) `static void on_transaction_stream_error(DnsTransaction *t, int error)`
  - `dns_transaction_on_stream_packet` (function, line 601) `static int dns_transaction_on_stream_packet(DnsTransaction *t, DnsStream *s, DnsPacket *p)`
  - `on_stream_complete` (function, line 635) `static int on_stream_complete(DnsStream *s, int error)`
  - `on_stream_packet` (function, line 667) `static int on_stream_packet(DnsStream *s, DnsPacket *p)`
  - `dns_transaction_port` (function, line 684) `static uint16_t dns_transaction_port(DnsTransaction *t)`
  - `dns_transaction_emit_tcp` (function, line 693) `static int dns_transaction_emit_tcp(DnsTransaction *t)`
  - `dns_transaction_cache_answer` (function, line 821) `static void dns_transaction_cache_answer(DnsTransaction *t)`
  - `dns_transaction_dnssec_is_live` (function, line 858) `static bool dns_transaction_dnssec_is_live(DnsTransaction *t)`
  - `dns_transaction_dnssec_ready` (function, line 870) `static int dns_transaction_dnssec_ready(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 879) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_process_dnssec` (function, line 957) `static void dns_transaction_process_dnssec(DnsTransaction *t)`
  - `dns_transaction_has_positive_answer` (function, line 1026) `static int dns_transaction_has_positive_answer(DnsTransaction *t, DnsAnswerFlags *flags)`
  - `dns_transaction_fix_rcode` (function, line 1045) `static int dns_transaction_fix_rcode(DnsTransaction *t)`
  - `dns_transaction_process_reply` (function, line 1075) `void dns_transaction_process_reply(DnsTransaction *t, DnsPacket *p, bool encrypted)`
  - `DNS_PACKET_IS_FRAGMENTED` (function, line 1179) `DNS_PACKET_IS_FRAGMENTED(p))`
  - `on_dns_packet` (function, line 1459) `static int on_dns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `dns_transaction_emit_udp` (function, line 1509) `static int dns_transaction_emit_udp(DnsTransaction *t)`
  - `on_transaction_timeout` (function, line 1568) `static int on_transaction_timeout(sd_event_source *s, usec_t usec, void *userdata)`
  - `dns_transaction_setup_timeout` (function, line 1605) `static int dns_transaction_setup_timeout(
                DnsTransaction *t,
                usec...`
  - `transaction_get_resend_timeout` (function, line 1632) `static usec_t transaction_get_resend_timeout(DnsTransaction *t)`
  - `dns_transaction_randomize_answer` (function, line 1661) `static void dns_transaction_randomize_answer(DnsTransaction *t)`
  - `dns_transaction_prepare` (function, line 1685) `static int dns_transaction_prepare(DnsTransaction *t, usec_t ts)`
  - `dns_packet_append_zone` (function, line 1861) `static int dns_packet_append_zone(DnsPacket *p, DnsTransaction *t, DnsResourceKey *k, unsigned *n...`
  - `mdns_make_dummy_packet` (function, line 1880) `static int mdns_make_dummy_packet(DnsTransaction *t, DnsPacket **ret_packet, Set **ret_keys)`
  - `LIST_FOREACH` (function, line 1918) `LIST_FOREACH(transactions_by_scope, other, t->scope->transactions)`
  - `dns_transaction_make_packet_mdns` (function, line 1989) `static int dns_transaction_make_packet_mdns(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 2023) `SET_FOREACH(k, keys)`
  - `SET_FOREACH` (function, line 2044) `SET_FOREACH(k, keys)`
  - `dns_transaction_make_packet` (function, line 2054) `static int dns_transaction_make_packet(DnsTransaction *t)`
  - `dns_transaction_go` (function, line 2094) `int dns_transaction_go(DnsTransaction *t)`
  - `dns_transaction_find_cyclic` (function, line 2235) `static int dns_transaction_find_cyclic(DnsTransaction *t, DnsTransaction *aux)`
  - `SET_FOREACH` (function, line 2247) `SET_FOREACH(n, aux->dnssec_transactions)`
  - `dns_transaction_add_dnssec_transaction` (function, line 2256) `static int dns_transaction_add_dnssec_transaction(DnsTransaction *t, DnsResourceKey *key, DnsTran...`
  - `dns_transaction_request_dnssec_rr_full` (function, line 2308) `static int dns_transaction_request_dnssec_rr_full(DnsTransaction *t, DnsResourceKey *key, DnsTran...`
  - `dns_transaction_request_dnssec_rr` (function, line 2351) `static int dns_transaction_request_dnssec_rr(DnsTransaction *t, DnsResourceKey *key)`
  - `dns_transaction_negative_trust_anchor_lookup` (function, line 2357) `static int dns_transaction_negative_trust_anchor_lookup(DnsTransaction *t, const char *name)`
  - `dns_transaction_has_negative_answer` (function, line 2376) `static int dns_transaction_has_negative_answer(DnsTransaction *t)`
  - `dns_transaction_is_primary_response` (function, line 2398) `static int dns_transaction_is_primary_response(DnsTransaction *t, DnsResourceRecord *rr)`
  - `dns_transaction_dnssec_supported` (function, line 2415) `static bool dns_transaction_dnssec_supported(DnsTransaction *t)`
  - `dns_transaction_dnssec_supported_full` (function, line 2437) `static bool dns_transaction_dnssec_supported_full(DnsTransaction *t)`
  - `dns_transaction_request_dnssec_keys` (function, line 2454) `int dns_transaction_request_dnssec_keys(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 2485) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_key` (function, line 2802) `DnsResourceKey* dns_transaction_key(DnsTransaction *t)`
  - `dns_transaction_notify` (function, line 2816) `void dns_transaction_notify(DnsTransaction *t, DnsTransaction *source)`
  - `dns_transaction_validate_dnskey_by_ds` (function, line 2828) `static int dns_transaction_validate_dnskey_by_ds(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 2838) `DNS_ANSWER_FOREACH_ITEM(item, t->answer)`
  - `dns_transaction_requires_rrsig` (function, line 2860) `static int dns_transaction_requires_rrsig(DnsTransaction *t, DnsResourceRecord *rr)`
  - `SET_FOREACH` (function, line 2893) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `SET_FOREACH` (function, line 2933) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `SET_FOREACH` (function, line 2977) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_in_private_tld` (function, line 3001) `static int dns_transaction_in_private_tld(DnsTransaction *t, const DnsResourceKey *key)`
  - `SET_FOREACH` (function, line 3039) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_requires_nsec` (function, line 3060) `static int dns_transaction_requires_nsec(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 3101) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_dnskey_authenticated` (function, line 3125) `static int dns_transaction_dnskey_authenticated(DnsTransaction *t, DnsResourceRecord *rr)`
  - `DNS_ANSWER_FOREACH` (function, line 3140) `DNS_ANSWER_FOREACH(rrsig, t->answer)`
  - `SET_FOREACH` (function, line 3149) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dns_transaction_known_signed` (function, line 3192) `static int dns_transaction_known_signed(DnsTransaction *t, DnsResourceRecord *rr)`
  - `dns_transaction_check_revoked_trust_anchors` (function, line 3203) `static int dns_transaction_check_revoked_trust_anchors(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 3214) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_invalidate_revoked_keys` (function, line 3223) `static int dns_transaction_invalidate_revoked_keys(DnsTransaction *t)`
  - `DNS_ANSWER_FOREACH` (function, line 3237) `DNS_ANSWER_FOREACH(rr, t->validated_keys)`
  - `dns_transaction_copy_validated` (function, line 3256) `static int dns_transaction_copy_validated(DnsTransaction *t)`
  - `SET_FOREACH` (function, line 3264) `SET_FOREACH(dt, t->dnssec_transactions)`
  - `dnssec_validate_records` (function, line 3292) `static int dnssec_validate_records(
                DnsTransaction *t,
                Phase phas...`
  - `DNS_ANSWER_FOREACH` (function, line 3306) `DNS_ANSWER_FOREACH(rr, t->answer)`
  - `dns_transaction_validate_dnssec` (function, line 3587) `int dns_transaction_validate_dnssec(DnsTransaction *t)`
  - `assert` (function, line 38) `assert(t);`
  - `set_remove` (function, line 58) `set_remove(z->notify_transactions, t);`
  - `LIST_REMOVE` (function, line 76) `LIST_REMOVE(transactions_by_stream, t->stream->transactions, t);`
  - `dns_packet_unref` (function, line 79) `dns_packet_unref(ordered_set_remove(t->stream->write_queue, t->sent));`
  - `TAKE_FD` (function, line 103) `else TAKE_FD(t->dns_udp_fd);`
  - `log_debug` (function, line 123) `log_debug("Freeing transaction %" PRIu16 ".", t->id);`
  - `dns_server_unref` (function, line 131) `dns_server_unref(t->server);`
  - `hashmap_remove` (function, line 142) `else hashmap_remove(t->scope->transactions_by_key, t->key);`
  - `set_free` (function, line 154) `set_free(t->notify_query_candidates);`
  - `dns_answer_unref` (function, line 178) `dns_answer_unref(t->validated_keys);`
  - `dns_resource_key_unref` (function, line 180) `dns_resource_key_unref(t->key);`
  - `mfree` (function, line 182) `return mfree(t);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 185) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnsTransaction*, dns_transaction_free);`
  - `assert_cc` (function, line 215) `assert_cc(TRANSACTIONS_MAX < 0xFFFF);`
  - `random_bytes` (function, line 217) `do random_bytes(&new_id, sizeof(new_id));`
  - `LIST_PREPEND` (function, line 324) `LIST_PREPEND(transactions_by_key, first, t);`
  - `TAKE_PTR` (function, line 340) `TAKE_PTR(t);`
  - `assert_se` (function, line 352) `assert_se(hashmap_remove_and_put(t->scope->manager->dns_transactions, UINT_TO_PTR(t->id), UINT_TO_PTR(new_id), t) >= 0);`
  - `dns_zone_item_probe_stop` (function, line 394) `dns_zone_item_probe_stop(z);`
  - `dns_zone_item_conflict` (function, line 398) `dns_zone_item_conflict(z);`
  - `dns_resource_key_to_string` (function, line 415) `dns_resource_key_to_string(dns_transaction_key(t), key_str, sizeof key_str);`
  - `log_struct` (function, line 416) `log_struct(LOG_NOTICE, LOG_MESSAGE_ID(SD_MESSAGE_DNSSEC_FAILURE_STR), LOG_MESSAGE("DNSSEC validation failed for question %s: %s", key_str, dnssec_result_to_string(t->answer_dnssec_result)), LOG_ITEM("`
  - `SET_FOREACH_MOVE` (function, line 453) `SET_FOREACH_MOVE(c, t->notify_query_candidates_done, t->notify_query_candidates) dns_query_candidate_notify(c);`
  - `SWAP_TWO` (function, line 456) `SWAP_TWO(t->notify_query_candidates, t->notify_query_candidates_done);`
  - `dns_scope_check_conflicts` (function, line 618) `dns_scope_check_conflicts(t->scope, p);`
  - `log_debug_errno` (function, line 640) `log_debug_errno(error, "Connection failure for DNS TCP stream: %m");`
  - `dns_server_packet_lost` (function, line 646) `dns_server_packet_lost(t->server, IPPROTO_TCP, t->current_feature_level);`
  - `dns_server_unref_stream` (function, line 795) `dns_server_unref_stream(t->server);`
  - `dns_cache_put` (function, line 842) `dns_cache_put(&t->scope->cache, t->scope->manager->enable_cache, t->scope->protocol, dns_transaction_key(t), t->answer_rcode, t->answer, /* If neither DO nor EDE is set, the full packet isn't useful t`
  - `assert_not_reached` (function, line 1142) `default: assert_not_reached();`
  - `dns_server_packet_invalid` (function, line 1230) `dns_server_packet_invalid(t->server, t->current_feature_level);`
  - `dns_scope_packet_received` (function, line 1363) `case DNS_PROTOCOL_LLMNR: case DNS_PROTOCOL_MDNS: dns_scope_packet_received(t->scope, p->timestamp - t->start_usec);`
  - `dns_server_packet_received` (function, line 1392) `dns_server_packet_received(t->server, p->ipproto, t->current_feature_level, dns_packet_size_unfragmented(p));`
  - `DNS_ANSWER_REPLACE` (function, line 1419) `DNS_ANSWER_REPLACE(t->answer, dns_answer_ref(p->answer));`
  - `SET_FLAG` (function, line 1422) `SET_FLAG(t->answer_query_flags, SD_RESOLVED_AUTHENTICATED, false);`
  - `recvmsg` (function, line 1473) `* next recvmsg(). Treat this like a lost packet. */ log_debug_errno(r, "Connection failure for DNS UDP packet: %m");`
  - `manager_socket_graveyard_process` (function, line 1536) `manager_socket_graveyard_process(t->scope->manager);`
  - `safe_close` (function, line 1544) `safe_close(fd);`
  - `dns_scope_packet_lost` (function, line 1587) `case DNS_PROTOCOL_LLMNR: case DNS_PROTOCOL_MDNS: dns_scope_packet_lost(t->scope, usec - t->start_usec);`
  - `dns_answer_randomize` (function, line 1682) `dns_answer_randomize(t->answer);`
  - `dns_cache_prune` (function, line 1796) `dns_cache_prune(&t->scope->cache);`
  - `dns_packet_append_answer` (function, line 1877) `return dns_packet_append_answer(p, answer, nscount);`
  - `dns_packet_truncate` (function, line 1944) `dns_packet_truncate(p, saved_packet_size);`
  - `DNS_PACKET_HEADER` (function, line 1975) `DNS_PACKET_HEADER(p)->qdcount = htobe16(qdcount);`
  - `dns_scope_next_dns_server` (function, line 2191) `dns_scope_next_dns_server(t->scope, t->server);`
  - `link_negative_trust_anchor_lookup` (function, line 2373) `return link_negative_trust_anchor_lookup(t->scope->link, name);`
  - `dns_resource_key_match_cname_or_dname` (function, line 2412) `return dns_resource_key_match_cname_or_dname(dns_transaction_key(t), rr->key, NULL);`
  - `dns_server_dnssec_supported` (function, line 2434) `return dns_server_dnssec_supported(t->server);`
  - `_cleanup_` (function, line 2548) `_cleanup_(dns_resource_key_unrefp) DnsResourceKey *ds = dns_resource_key_new(rr->key->class, DNS_TYPE_DS, dns_resource_key_name(dnskey));`
  - `dns_question_first_key` (function, line 2813) `return dns_question_first_key(t->bypass->question);`
  - `dns_answer_match_key` (function, line 2912) `return dns_answer_match_key(dt->answer, dns_transaction_key(dt), NULL);`
  - `log_info` (function, line 3091) `log_info("Detected a negative query %s in a private DNS zone, permitting unsigned response.", dns_resource_key_to_string(dns_transaction_key(t), key_str, sizeof key_str));`
  - `authenticated` (function, line 3132) `* the specified RRset is authenticated (i.e. has a matching * DS RR). */ r = dns_transaction_negative_trust_anchor_lookup(t, dns_resource_key_name(rr->key));`
  - `dns_name_is_root` (function, line 3201) `dns_name_is_root(dns_resource_key_name(rr->key));`
  - `manager_dnssec_verdict` (function, line 3373) `manager_dnssec_verdict(t->scope->manager, DNSSEC_SECURE, rr->key);`
  - `dns_resource_key_name` (function, line 3401) `dns_resource_key_name(rr->key), source, rrsig->rrsig.signer, &authenticated);`
  - `dns_server_packet_rrsig_missing` (function, line 3452) `dns_server_packet_rrsig_missing(t->server, t->current_feature_level);`
  - `TRANSACTIONS_MAX` (macro, line 34) `#define TRANSACTIONS_MAX`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/resolved-timeouts.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/resolve/resolved-dns-transaction.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsTransaction` (struct, line 44)
  - `DnsTransactionState` (enum, line 10)
  - `DnsTransactionSource` (enum, line 35)
  - `dns_transaction_source_to_query_flags` (function, line 159) `static inline uint64_t dns_transaction_source_to_query_flags(DnsTransactionSource s)`
  - `LIST_FIELDS` (function, line 135) `LIST_FIELDS(DnsTransaction, transactions_by_scope);`
  - `dns_transaction_new` (function, line 142) `int dns_transaction_new(DnsTransaction **ret, DnsScope *s, DnsResourceKey *key, DnsPacket *bypass, uint64_t flags);`
  - `dns_transaction_free` (function, line 144) `DnsTransaction* dns_transaction_free(DnsTransaction *t);`
  - `dns_transaction_gc` (function, line 145) `DnsTransaction* dns_transaction_gc(DnsTransaction *t);`
  - `dns_transaction_go` (function, line 148) `int dns_transaction_go(DnsTransaction *t);`
  - `dns_transaction_process_reply` (function, line 150) `void dns_transaction_process_reply(DnsTransaction *t, DnsPacket *p, bool encrypted);`
  - `dns_transaction_complete` (function, line 152) `void dns_transaction_complete(DnsTransaction *t, DnsTransactionState state);`
  - `dns_transaction_notify` (function, line 153) `void dns_transaction_notify(DnsTransaction *t, DnsTransaction *source);`
  - `dns_transaction_validate_dnssec` (function, line 155) `int dns_transaction_validate_dnssec(DnsTransaction *t);`
  - `dns_transaction_request_dnssec_keys` (function, line 156) `int dns_transaction_request_dnssec_keys(DnsTransaction *t);`
  - `dns_transaction_key` (function, line 157) `DnsResourceKey* dns_transaction_key(DnsTransaction *t);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 180) `DECLARE_STRING_TABLE_LOOKUP(dns_transaction_state, DnsTransactionState);`
  - `DNS_TRANSACTION_IS_LIVE` (macro, line 32) `#define DNS_TRANSACTION_IS_LIVE(state)`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-forward.h`, `src/shared/resolved-def.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`

## src/resolve/resolved-dns-trust-anchor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_trust_anchor_knows_domain_positive` (function, line 42) `static bool dns_trust_anchor_knows_domain_positive(DnsTrustAnchor *d, const char *name)`
  - `add_root_ksk` (function, line 53) `static int add_root_ksk(
                DnsAnswer *answer,
                DnsResourceKey *key,
...`
  - `dns_trust_anchor_add_builtin_positive` (function, line 84) `static int dns_trust_anchor_add_builtin_positive(DnsTrustAnchor *d)`
  - `dns_trust_anchor_add_builtin_negative` (function, line 120) `static int dns_trust_anchor_add_builtin_negative(DnsTrustAnchor *d)`
  - `NULSTR_FOREACH` (function, line 210) `NULSTR_FOREACH(name, private_domains)`
  - `dns_trust_anchor_load_positive` (function, line 222) `static int dns_trust_anchor_load_positive(DnsTrustAnchor *d, const char *path, unsigned line, con...`
  - `dns_trust_anchor_load_negative` (function, line 395) `static int dns_trust_anchor_load_negative(DnsTrustAnchor *d, const char *path, unsigned line, con...`
  - `dns_trust_anchor_load_files` (function, line 427) `static int dns_trust_anchor_load_files(
                DnsTrustAnchor *d,
                const ...`
  - `STRV_FOREACH` (function, line 443) `STRV_FOREACH(f, files)`
  - `dns_trust_anchor_dump` (function, line 482) `static int dns_trust_anchor_dump(DnsTrustAnchor *d)`
  - `HASHMAP_FOREACH` (function, line 492) `HASHMAP_FOREACH(a, d->positive_by_key)`
  - `dns_trust_anchor_load` (function, line 517) `int dns_trust_anchor_load(DnsTrustAnchor *d)`
  - `dns_trust_anchor_flush` (function, line 540) `void dns_trust_anchor_flush(DnsTrustAnchor *d)`
  - `dns_trust_anchor_lookup_positive` (function, line 548) `int dns_trust_anchor_lookup_positive(DnsTrustAnchor *d, const DnsResourceKey *key, DnsAnswer **ret)`
  - `dns_trust_anchor_lookup_negative` (function, line 567) `int dns_trust_anchor_lookup_negative(DnsTrustAnchor *d, const char *name)`
  - `dns_trust_anchor_revoked_put` (function, line 597) `static int dns_trust_anchor_revoked_put(DnsTrustAnchor *d, DnsResourceRecord *rr)`
  - `dns_trust_anchor_remove_revoked` (function, line 611) `static int dns_trust_anchor_remove_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr)`
  - `dns_trust_anchor_check_revoked_one` (function, line 657) `static int dns_trust_anchor_check_revoked_one(DnsTrustAnchor *d, DnsResourceRecord *revoked_dnskey)`
  - `DNS_ANSWER_FOREACH` (function, line 672) `DNS_ANSWER_FOREACH(anchor, a)`
  - `DNS_ANSWER_FOREACH` (function, line 703) `DNS_ANSWER_FOREACH(anchor, a)`
  - `dns_trust_anchor_check_revoked` (function, line 723) `int dns_trust_anchor_check_revoked(DnsTrustAnchor *d, DnsResourceRecord *dnskey, DnsAnswer *rrs)`
  - `DNS_ANSWER_FOREACH` (function, line 749) `DNS_ANSWER_FOREACH(rrsig, rrs)`
  - `dns_trust_anchor_is_revoked` (function, line 779) `int dns_trust_anchor_is_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr)`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 23) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( dns_answer_hash_ops_by_key, DnsResourceKey, dns_resource_key_hash_func, dns_resource_key_compare_func, DnsAnswer, dns_answer_unref);`
  - `assert` (function, line 44) `assert(d);`
  - `hashmap_contains` (function, line 48) `return hashmap_contains(d->positive_by_key, &DNS_RESOURCE_KEY_CONST(DNS_CLASS_IN, DNS_TYPE_DNSKEY, name)) || hashmap_contains(d->positive_by_key, &DNS_RESOURCE_KEY_CONST(DNS_CLASS_IN, DNS_TYPE_DS, nam`
  - `TAKE_PTR` (function, line 116) `TAKE_PTR(answer);`
  - `log_warning` (function, line 242) `log_warning("Domain name %s is invalid, at line %s:%u, ignoring line.", domain, path, line);`
  - `log_warning_errno` (function, line 268) `log_warning_errno(r, "Failed to parse DS parameters on line %s:%u: %m", path, line);`
  - `log_info` (function, line 491) `log_info("Positive Trust Anchors:");`
  - `log_struct` (function, line 635) `log_struct(LOG_WARNING, LOG_MESSAGE_ID(SD_MESSAGE_DNSSEC_TRUST_ANCHOR_REVOKED_STR), LOG_MESSAGE("DNSSEC trust anchor %s has been revoked.\n" "Please update the trust anchor, or upgrade your operating `
  - `assert_se` (function, line 643) `assert_se(hashmap_remove(d->positive_by_key, rr->key) == old_answer);`
  - `dns_answer_unref` (function, line 644) `dns_answer_unref(old_answer);`
  - `set_contains` (function, line 785) `return set_contains(d->revoked_by_rr, rr);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-trust-anchor.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-rr.h`, `src/systemd/sd-messages.h`

## src/resolve/resolved-dns-trust-anchor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsTrustAnchor` (struct, line 8)
  - `dns_trust_anchor_load` (function, line 13) `int dns_trust_anchor_load(DnsTrustAnchor *d);`
  - `dns_trust_anchor_flush` (function, line 15) `void dns_trust_anchor_flush(DnsTrustAnchor *d);`
  - `dns_trust_anchor_lookup_positive` (function, line 16) `int dns_trust_anchor_lookup_positive(DnsTrustAnchor *d, const DnsResourceKey* key, DnsAnswer **ret);`
  - `dns_trust_anchor_lookup_negative` (function, line 18) `int dns_trust_anchor_lookup_negative(DnsTrustAnchor *d, const char *name);`
  - `dns_trust_anchor_check_revoked` (function, line 19) `int dns_trust_anchor_check_revoked(DnsTrustAnchor *d, DnsResourceRecord *dnskey, DnsAnswer *rrs);`
  - `dns_trust_anchor_is_revoked` (function, line 21) `int dns_trust_anchor_is_revoked(DnsTrustAnchor *d, DnsResourceRecord *rr);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-manager.h`

## src/resolve/resolved-dns-zone.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_zone_item_probe_stop` (function, line 22) `void dns_zone_item_probe_stop(DnsZoneItem *i)`
  - `dns_zone_item_free` (function, line 36) `static DnsZoneItem* dns_zone_item_free(DnsZoneItem *i)`
  - `dns_zone_item_remove_and_free` (function, line 47) `static void dns_zone_item_remove_and_free(DnsZone *z, DnsZoneItem *i)`
  - `dns_zone_flush` (function, line 72) `void dns_zone_flush(DnsZone *z)`
  - `dns_zone_get` (function, line 87) `DnsZoneItem* dns_zone_get(DnsZone *z, DnsResourceRecord *rr)`
  - `dns_zone_remove_rr` (function, line 98) `void dns_zone_remove_rr(DnsZone *z, DnsResourceRecord *rr)`
  - `dns_zone_remove_rrs_by_key` (function, line 111) `int dns_zone_remove_rrs_by_key(DnsZone *z, DnsResourceKey *key)`
  - `dns_zone_init` (function, line 127) `static int dns_zone_init(DnsZone *z)`
  - `dns_zone_link_item` (function, line 143) `static int dns_zone_link_item(DnsZone *z, DnsZoneItem *i)`
  - `dns_zone_item_probe_start` (function, line 170) `static int dns_zone_item_probe_start(DnsZoneItem *i)`
  - `dns_zone_put` (function, line 221) `int dns_zone_put(DnsZone *z, DnsScope *s, DnsResourceRecord *rr, bool probe)`
  - `dns_zone_add_authenticated_answer` (function, line 287) `static int dns_zone_add_authenticated_answer(DnsAnswer *a, DnsZoneItem *i, int ifindex)`
  - `dns_zone_lookup` (function, line 305) `int dns_zone_lookup(DnsZone *z, DnsResourceKey *key, int ifindex, DnsAnswer **ret_answer, DnsAnsw...`
  - `LIST_FOREACH` (function, line 331) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 357) `LIST_FOREACH(by_key, j, first)`
  - `LIST_FOREACH` (function, line 367) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 398) `LIST_FOREACH(by_name, j, first)`
  - `LIST_FOREACH` (function, line 428) `LIST_FOREACH(by_key, j, first)`
  - `LIST_FOREACH` (function, line 446) `LIST_FOREACH(by_name, j, first)`
  - `dns_zone_item_conflict` (function, line 491) `void dns_zone_item_conflict(DnsZoneItem *i)`
  - `dns_zone_item_notify` (function, line 511) `void dns_zone_item_notify(DnsZoneItem *i)`
  - `dns_zone_item_verify` (function, line 556) `static int dns_zone_item_verify(DnsZoneItem *i)`
  - `dns_zone_check_conflicts` (function, line 577) `int dns_zone_check_conflicts(DnsZone *zone, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 604) `LIST_FOREACH(by_name, i, first)`
  - `dns_zone_verify_conflicts` (function, line 615) `int dns_zone_verify_conflicts(DnsZone *zone, DnsResourceKey *key)`
  - `LIST_FOREACH` (function, line 628) `LIST_FOREACH(by_name, i, first)`
  - `dns_zone_verify_all` (function, line 636) `void dns_zone_verify_all(DnsZone *zone)`
  - `dns_zone_dump` (function, line 646) `void dns_zone_dump(DnsZone *zone, FILE *f)`
  - `HASHMAP_FOREACH` (function, line 655) `HASHMAP_FOREACH(i, zone->by_key)
                LIST_FOREACH(by_key, j, i)`
  - `dns_zone_is_empty` (function, line 671) `bool dns_zone_is_empty(DnsZone *zone)`
  - `dns_zone_contains_name` (function, line 678) `bool dns_zone_contains_name(DnsZone *z, const char *name)`
  - `LIST_FOREACH` (function, line 685) `LIST_FOREACH(by_name, i, first)`
  - `assert` (function, line 25) `assert(i);`
  - `set_remove` (function, line 31) `set_remove(t->notify_zone_items, i);`
  - `dns_transaction_gc` (function, line 34) `dns_transaction_gc(t);`
  - `dns_resource_record_unref` (function, line 42) `dns_resource_record_unref(i->rr);`
  - `mfree` (function, line 43) `return mfree(i);`
  - `LIST_REMOVE` (function, line 57) `LIST_REMOVE(by_key, first, i);`
  - `hashmap_remove` (function, line 60) `else hashmap_remove(z->by_key, i->rr->key);`
  - `DNS_ANSWER_FOREACH` (function, line 121) `DNS_ANSWER_FOREACH(rr, answer) dns_zone_remove_rr(z, rr);`
  - `LIST_PREPEND` (function, line 150) `LIST_PREPEND(by_key, first, i);`
  - `assert_se` (function, line 151) `assert_se(hashmap_replace(z->by_key, first->rr->key, first) >= 0);`
  - `DNS_RESOURCE_KEY_CONST` (function, line 182) `&DNS_RESOURCE_KEY_CONST(i->rr->key->class, DNS_TYPE_ANY, dns_resource_key_name(i->rr->key)), SD_RESOLVED_NO_CACHE|SD_RESOLVED_NO_ZONE);`
  - `dns_answer_add` (function, line 302) `return dns_answer_add(a, i->rr, ifindex, flags, NULL);`
  - `log_info` (function, line 497) `log_info("Detected conflict on %s", strna(dns_resource_record_to_string(i->rr)));`
  - `log_debug` (function, line 534) `log_debug("Got a successful probe for not yet established RR, we lost.");`
  - `log_error_errno` (function, line 570) `log_error_errno(r, "Failed to start probing for verifying RR: %m");`
  - `log_oom` (function, line 662) `log_oom();`
  - `fputc` (function, line 665) `fputc('\t', f);`
  - `fputs` (function, line 667) `fputs(t, f);`
  - `hashmap_isempty` (function, line 675) `return hashmap_isempty(zone->by_key);`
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
  - `LIST_FIELDS` (function, line 34) `LIST_FIELDS(DnsZoneItem, by_key);`
  - `dns_zone_flush` (function, line 40) `void dns_zone_flush(DnsZone *z);`
  - `dns_zone_put` (function, line 42) `int dns_zone_put(DnsZone *z, DnsScope *s, DnsResourceRecord *rr, bool probe);`
  - `dns_zone_get` (function, line 44) `DnsZoneItem* dns_zone_get(DnsZone *z, DnsResourceRecord *rr);`
  - `dns_zone_remove_rr` (function, line 45) `void dns_zone_remove_rr(DnsZone *z, DnsResourceRecord *rr);`
  - `dns_zone_remove_rrs_by_key` (function, line 46) `int dns_zone_remove_rrs_by_key(DnsZone *z, DnsResourceKey *key);`
  - `dns_zone_lookup` (function, line 47) `int dns_zone_lookup(DnsZone *z, DnsResourceKey *key, int ifindex, DnsAnswer **answer, DnsAnswer **soa, bool *tentative);`
  - `dns_zone_item_conflict` (function, line 49) `void dns_zone_item_conflict(DnsZoneItem *i);`
  - `dns_zone_item_notify` (function, line 51) `void dns_zone_item_notify(DnsZoneItem *i);`
  - `dns_zone_check_conflicts` (function, line 52) `int dns_zone_check_conflicts(DnsZone *zone, DnsResourceRecord *rr);`
  - `dns_zone_verify_conflicts` (function, line 54) `int dns_zone_verify_conflicts(DnsZone *zone, DnsResourceKey *key);`
  - `dns_zone_verify_all` (function, line 55) `void dns_zone_verify_all(DnsZone *zone);`
  - `dns_zone_item_probe_stop` (function, line 57) `void dns_zone_item_probe_stop(DnsZoneItem *i);`
  - `dns_zone_dump` (function, line 59) `void dns_zone_dump(DnsZone *zone, FILE *f);`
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
  - `bus_dnssd_method_unregister` (function, line 16) `int bus_dnssd_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 39) `HASHMAP_FOREACH(l, m->links)`
  - `dnssd_object_find` (function, line 72) `static int dnssd_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata...`
  - `dnssd_node_enumerator` (function, line 95) `static int dnssd_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd...`
  - `HASHMAP_FOREACH` (function, line 110) `HASHMAP_FOREACH(service, m->dnssd_registered_services)`
  - `assert` (function, line 22) `assert(message);`
  - `dns_zone_remove_rr` (function, line 45) `dns_zone_remove_rr(&l->mdns_ipv4_scope->zone, s->ptr_rr);`
  - `LIST_FOREACH` (function, line 49) `LIST_FOREACH(items, txt_data, s->txt_data_items) dns_zone_remove_rr(&l->mdns_ipv4_scope->zone, txt_data->rr);`
  - `dnssd_registered_service_free` (function, line 65) `dnssd_registered_service_free(s);`
  - `manager_refresh_rrs` (function, line 67) `manager_refresh_rrs(m);`
  - `sd_bus_reply_method_return` (function, line 69) `return sd_bus_reply_method_return(message, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dnssd-bus.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dnssd-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_dnssd_method_unregister` (function, line 8) `int bus_dnssd_method_unregister(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `dnssd_object` (variable, line 6) `extern const BusObjectImplementation dnssd_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dnssd-bus.c`

## src/resolve/resolved-dnssd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dnssd_txtdata_free` (function, line 25) `DnssdTxtData *dnssd_txtdata_free(DnssdTxtData *txt_data)`
  - `dnssd_txtdata_free_all` (function, line 35) `DnssdTxtData *dnssd_txtdata_free_all(DnssdTxtData *txt_data)`
  - `dnssd_registered_service_free` (function, line 48) `DnssdRegisteredService *dnssd_registered_service_free(DnssdRegisteredService *service)`
  - `dnssd_registered_service_clear_on_reload` (function, line 70) `void dnssd_registered_service_clear_on_reload(Hashmap *services)`
  - `HASHMAP_FOREACH` (function, line 73) `HASHMAP_FOREACH(service, services)
                if (service->config_source == RESOLVE_CONFIG_S...`
  - `dnssd_id_from_path` (function, line 80) `static int dnssd_id_from_path(const char *path, char **ret_id)`
  - `dnssd_registered_service_load` (function, line 101) `static int dnssd_registered_service_load(Manager *manager, const char *path)`
  - `specifier_dnssd_hostname` (function, line 175) `static int specifier_dnssd_hostname(char specifier, const void *data, const char *root, const voi...`
  - `dnssd_render_instance_name` (function, line 183) `int dnssd_render_instance_name(Manager *m, DnssdRegisteredService *s, char **ret)`
  - `dnssd_load` (function, line 218) `int dnssd_load(Manager *manager)`
  - `STRV_FOREACH_BACKWARDS` (function, line 231) `STRV_FOREACH_BACKWARDS(f, files)`
  - `dnssd_update_rrs` (function, line 240) `int dnssd_update_rrs(DnssdRegisteredService *s)`
  - `LIST_FOREACH` (function, line 273) `LIST_FOREACH(items, txt_data, s->txt_data_items)`
  - `dnssd_txt_item_new_from_string` (function, line 330) `int dnssd_txt_item_new_from_string(const char *key, const char *value, DnsTxtItem **ret_item)`
  - `dnssd_txt_item_new_from_data` (function, line 355) `int dnssd_txt_item_new_from_data(const char *key, const void *data, const size_t size, DnsTxtItem...`
  - `dnssd_signal_conflict` (function, line 380) `int dnssd_signal_conflict(Manager *manager, const char *name)`
  - `HASHMAP_FOREACH` (function, line 387) `HASHMAP_FOREACH(s, manager->dnssd_registered_services)`
  - `config_parse_dnssd_name` (function, line 415) `int config_parse_dnssd_name(
                const char *unit,
                const char *filena...`
  - `config_parse_dnssd_type` (function, line 469) `int config_parse_dnssd_type(
                const char *unit,
                const char *filena...`
  - `config_parse_dnssd_subtype` (function, line 505) `int config_parse_dnssd_subtype(
                const char *unit,
                const char *fil...`
  - `config_parse_dnssd_txt` (function, line 536) `int config_parse_dnssd_txt(
                const char *unit,
                const char *filenam...`
  - `dns_resource_record_unref` (function, line 29) `dns_resource_record_unref(txt_data->rr);`
  - `dns_txt_item_free_all` (function, line 31) `dns_txt_item_free_all(txt_data->txts);`
  - `mfree` (function, line 32) `return mfree(txt_data);`
  - `free` (function, line 61) `free(service->path);`
  - `hashmap_remove` (function, line 76) `hashmap_remove(services, service->id);`
  - `assert` (function, line 83) `assert(path);`
  - `STRV_MAKE_CONST` (function, line 128) `STRV_MAKE_CONST(path), DNSSD_SERVICE_DIRS, dropin_dirname, "Service\0", config_item_perf_lookup, resolved_dnssd_gperf_lookup, CONFIG_PARSE_WARN, service);`
  - `LIST_PREPEND` (function, line 156) `LIST_PREPEND(items, service->txt_data_items, txt_data);`
  - `TAKE_PTR` (function, line 158) `TAKE_PTR(txt_data);`
  - `strdup_to` (function, line 180) `return strdup_to(ret, m->llmnr_hostname);`
  - `memcpy` (function, line 343) `memcpy(i->data, key, strlen(key));`
  - `log_syntax` (function, line 455) `log_syntax(unit, LOG_WARNING, filename, line, r, "Invalid service instance name template '%s', ignoring assignment: %m", rvalue);`
  - `free_and_strdup_warn` (function, line 466) `return free_and_strdup_warn(&s->name_template, rvalue);`
  - `assert_not_reached` (function, line 620) `default: assert_not_reached();`
  - `LIST_INSERT_AFTER` (function, line 624) `LIST_INSERT_AFTER(items, txt_data->txts, last, i);`
  - `DNSSD_SERVICE_DIRS` (macro, line 23) `#define DNSSD_SERVICE_DIRS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-manager.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/dns-rr.h`, `src/shared/specifier.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-dnssd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnssdTxtData` (struct, line 14)
  - `DnssdRegisteredService` (struct, line 22)
  - `LIST_HEAD` (function, line 16) `LIST_HEAD(DnsTxtItem, txts);`
  - `LIST_FIELDS` (function, line 18) `LIST_FIELDS(DnssdTxtData, items);`
  - `dnssd_registered_service_free` (function, line 48) `DnssdRegisteredService *dnssd_registered_service_free(DnssdRegisteredService *service);`
  - `dnssd_txtdata_free` (function, line 50) `DnssdTxtData *dnssd_txtdata_free(DnssdTxtData *txt_data);`
  - `dnssd_txtdata_free_all` (function, line 51) `DnssdTxtData *dnssd_txtdata_free_all(DnssdTxtData *txt_data);`
  - `dnssd_registered_service_clear_on_reload` (function, line 52) `void dnssd_registered_service_clear_on_reload(Hashmap *services);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 53) `DEFINE_TRIVIAL_CLEANUP_FUNC(DnssdRegisteredService*, dnssd_registered_service_free);`
  - `dnssd_render_instance_name` (function, line 56) `int dnssd_render_instance_name(Manager *m, DnssdRegisteredService *s, char **ret);`
  - `dnssd_load` (function, line 58) `int dnssd_load(Manager *manager);`
  - `dnssd_txt_item_new_from_string` (function, line 59) `int dnssd_txt_item_new_from_string(const char *key, const char *value, DnsTxtItem **ret_item);`
  - `dnssd_txt_item_new_from_data` (function, line 60) `int dnssd_txt_item_new_from_data(const char *key, const void *data, size_t size, DnsTxtItem **ret_item);`
  - `dnssd_update_rrs` (function, line 61) `int dnssd_update_rrs(DnssdRegisteredService *s);`
  - `dnssd_signal_conflict` (function, line 62) `int dnssd_signal_conflict(Manager *manager, const char *name);`
  - `resolved_dnssd_gperf_lookup` (function, line 63) `const struct ConfigPerfItem* resolved_dnssd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 65) `CONFIG_PARSER_PROTOTYPE(config_parse_dnssd_name);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-dnstls.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dnstls_error_string` (function, line 18) `static char *dnstls_error_string(int ssl_error, char *buf, size_t count)`
  - `dnstls_error_string` (function, line 30) `dnstls_error_string((error), (char[DNSTLS_ERROR_BUFSIZE])`
  - `dnstls_flush_write_buffer` (function, line 31) `static int dnstls_flush_write_buffer(DnsStream *stream)`
  - `dnstls_stream_connect_tls` (function, line 65) `int dnstls_stream_connect_tls(DnsStream *stream, DnsServer *server)`
  - `dnstls_stream_free` (function, line 140) `void dnstls_stream_free(DnsStream *stream)`
  - `dnstls_stream_on_io` (function, line 148) `int dnstls_stream_on_io(DnsStream *stream, uint32_t revents)`
  - `dnstls_stream_shutdown` (function, line 226) `int dnstls_stream_shutdown(DnsStream *stream, int error)`
  - `dnstls_stream_write` (function, line 289) `static ssize_t dnstls_stream_write(DnsStream *stream, const char *buf, size_t count)`
  - `dnstls_stream_writev` (function, line 318) `ssize_t dnstls_stream_writev(DnsStream *stream, const struct iovec *iov, size_t iovcnt)`
  - `dnstls_stream_read` (function, line 341) `ssize_t dnstls_stream_read(DnsStream *stream, void *buf, size_t count)`
  - `dnstls_server_free` (function, line 384) `void dnstls_server_free(DnsServer *server)`
  - `dnstls_manager_init` (function, line 391) `int dnstls_manager_init(Manager *manager)`
  - `dnstls_manager_free` (function, line 418) `void dnstls_manager_free(Manager *manager)`
  - `assert` (function, line 20) `assert(buf || count == 0);`
  - `snprintf` (function, line 23) `else snprintf(buf, count, "SSL_get_error()=%d", ssl_error);`
  - `BIO_reset` (function, line 57) `BIO_reset(SSL_get_wbio(stream->dnstls_data.ssl));`
  - `BIO_get_mem_ptr` (function, line 82) `BIO_get_mem_ptr(wb, &stream->dnstls_data.write_buffer);`
  - `SSL_set_connect_state` (function, line 89) `SSL_set_connect_state(s);`
  - `SSL_set_bio` (function, line 94) `SSL_set_bio(s, TAKE_PTR(rb), TAKE_PTR(wb));`
  - `SSL_set_verify` (function, line 98) `SSL_set_verify(s, SSL_VERIFY_PEER, NULL);`
  - `X509_VERIFY_PARAM_set_hostflags` (function, line 102) `X509_VERIFY_PARAM_set_hostflags(v, X509_CHECK_FLAG_NO_PARTIAL_WILDCARDS);`
  - `ERR_clear_error` (function, line 119) `ERR_clear_error();`
  - `SSL_free` (function, line 134) `SSL_free(TAKE_PTR(stream->dnstls_data.ssl));`
  - `log_debug` (function, line 188) `log_debug("Failed to invoke SSL_shutdown, ignoring: %s", DNSTLS_ERROR_STRING(error));`
  - `dns_stream_unref` (function, line 197) `dns_stream_unref(stream);`
  - `log_debug_errno` (function, line 213) `return log_debug_errno(SYNTHETIC_ERRNO(ECONNREFUSED), "Failed to invoke SSL_do_handshake: %s", DNSTLS_ERROR_STRING(error));`
  - `dns_stream_ref` (function, line 251) `dns_stream_ref(stream);`
  - `memcpy` (function, line 337) `memcpy(buf + pos, iov[i].iov_base, iov[i].iov_len);`
  - `renegotiate` (function, line 357) `* OpenSSL needs to renegotiate (so we want to get an EPOLLIN event), or * There is no more application data is available, so we can just return And apparently there's no nice way to distinguish betwee`
  - `DNSTLS_ERROR_BUFSIZE` (macro, line 27) `#define DNSTLS_ERROR_BUFSIZE`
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
  - `dnstls_stream_connect_tls` (function, line 31) `int dnstls_stream_connect_tls(DnsStream *stream, DnsServer *server);`
  - `dnstls_stream_free` (function, line 33) `void dnstls_stream_free(DnsStream *stream);`
  - `dnstls_stream_on_io` (function, line 34) `int dnstls_stream_on_io(DnsStream *stream, uint32_t revents);`
  - `dnstls_stream_shutdown` (function, line 35) `int dnstls_stream_shutdown(DnsStream *stream, int error);`
  - `dnstls_stream_writev` (function, line 36) `ssize_t dnstls_stream_writev(DnsStream *stream, const struct iovec *iov, size_t iovcnt);`
  - `dnstls_stream_read` (function, line 37) `ssize_t dnstls_stream_read(DnsStream *stream, void *buf, size_t count);`
  - `dnstls_server_free` (function, line 38) `void dnstls_server_free(DnsServer *server);`
  - `dnstls_manager_init` (function, line 40) `int dnstls_manager_init(Manager *manager);`
  - `dnstls_manager_free` (function, line 42) `void dnstls_manager_free(Manager *manager);`
  - `DNSTLS_STREAM_CLOSED` (macro, line 29) `#define DNSTLS_STREAM_CLOSED`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-etc-hosts.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `etc_hosts_item_by_address_free` (function, line 26) `static EtcHostsItemByAddress *etc_hosts_item_by_address_free(EtcHostsItemByAddress *item)`
  - `etc_hosts_item_by_name_free` (function, line 44) `static EtcHostsItemByName *etc_hosts_item_by_name_free(EtcHostsItemByName *item)`
  - `etc_hosts_clear` (function, line 63) `void etc_hosts_clear(EtcHosts *hosts)`
  - `manager_etc_hosts_flush` (function, line 71) `void manager_etc_hosts_flush(Manager *m)`
  - `parse_line` (function, line 77) `static int parse_line(EtcHosts *hosts, unsigned nr, const char *line)`
  - `strip_localhost` (function, line 218) `static void strip_localhost(EtcHosts *hosts)`
  - `FOREACH_ELEMENT` (function, line 244) `FOREACH_ELEMENT(local_in_addr, local_in_addrs)`
  - `SET_FOREACH` (function, line 256) `SET_FOREACH(name, item->names)
                        if (!is_localhost(name))`
  - `SET_FOREACH` (function, line 268) `SET_FOREACH(name, item->names)`
  - `SET_FOREACH` (function, line 278) `SET_FOREACH(a, n->addresses)
                                if (!in_addr_is_localhost(a->family,...`
  - `etc_hosts_parse` (function, line 298) `int etc_hosts_parse(EtcHosts *hosts, FILE *f)`
  - `manager_etc_hosts_read` (function, line 337) `static int manager_etc_hosts_read(Manager *m)`
  - `answer_add_ptr` (function, line 390) `static int answer_add_ptr(DnsAnswer *answer, DnsResourceKey *key, const char *name)`
  - `answer_add_cname` (function, line 404) `static int answer_add_cname(DnsAnswer *answer, const char *name, const char *cname)`
  - `answer_add_addr` (function, line 418) `static int answer_add_addr(DnsAnswer *answer, const char *name, const struct in_addr_data *a)`
  - `etc_hosts_lookup_by_address` (function, line 429) `static int etc_hosts_lookup_by_address(
                EtcHosts *hosts,
                DnsQuest...`
  - `DNS_QUESTION_FOREACH` (function, line 453) `DNS_QUESTION_FOREACH(t, q)`
  - `SET_FOREACH` (function, line 481) `SET_FOREACH(n, item->names)`
  - `etc_hosts_lookup_by_name` (function, line 494) `static int etc_hosts_lookup_by_name(
                EtcHosts *hosts,
                DnsQuestion...`
  - `DNS_QUESTION_FOREACH` (function, line 524) `DNS_QUESTION_FOREACH(t, q)`
  - `SET_FOREACH` (function, line 544) `SET_FOREACH(a, item ? item->addresses : NULL)`
  - `manager_etc_hosts_lookup` (function, line 572) `int manager_etc_hosts_lookup(Manager *m, DnsQuestion *q, DnsAnswer **answer)`
  - `set_free` (function, line 30) `set_free(item->names);`
  - `mfree` (function, line 32) `return mfree(item);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 34) `DEFINE_TRIVIAL_CLEANUP_FUNC(EtcHostsItemByAddress*, etc_hosts_item_by_address_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 36) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( by_address_hash_ops, struct in_addr_data, in_addr_data_hash_func, in_addr_data_compare_func, EtcHostsItemByAddress, etc_hosts_item_by_address_free);`
  - `free` (function, line 48) `free(item->name);`
  - `assert` (function, line 65) `assert(hosts);`
  - `log_warning_errno` (function, line 95) `log_warning_errno(r, "/etc/hosts:%u: address '%s' is invalid, ignoring: %m", nr, address_str);`
  - `log_warning` (function, line 145) `else log_warning("/etc/hosts:%u: hostname \"%s\" is not valid, ignoring.", nr, name);`
  - `TAKE_PTR` (function, line 210) `TAKE_PTR(name);`
  - `assert_se` (function, line 293) `assert_se(hashmap_remove(hosts->by_address, local_in_addr) == item);`
  - `dns_answer_add` (function, line 401) `return dns_answer_add(answer, rr, 0, DNS_ANSWER_AUTHENTICATED, NULL);`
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
  - `etc_hosts_parse` (function, line 23) `int etc_hosts_parse(EtcHosts *hosts, FILE *f);`
  - `etc_hosts_clear` (function, line 25) `void etc_hosts_clear(EtcHosts *hosts);`
  - `manager_etc_hosts_flush` (function, line 26) `void manager_etc_hosts_flush(Manager *m);`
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
  - `hook_free` (function, line 47) `static Hook* hook_free(Hook *h)`
  - `hook_unlink` (function, line 63) `static Hook *hook_unlink(Hook *h)`
  - `dispatch_filter_domains` (function, line 77) `static int dispatch_filter_domains(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 92) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `hook_reset_filter` (function, line 104) `static void hook_reset_filter(Hook *h)`
  - `on_filter_reply` (function, line 114) `static int on_filter_reply(
                sd_varlink *link,
                sd_json_variant *pa...`
  - `hook_varlink_connect` (function, line 180) `static int hook_varlink_connect(Hook *h, int64_t priority, sd_varlink **ret)`
  - `hook_acquire_filter` (function, line 215) `static int hook_acquire_filter(Hook *h)`
  - `hook_test_filter` (function, line 250) `static int hook_test_filter(Hook *h, DnsQuestion *question)`
  - `hook_compare` (function, line 286) `static int hook_compare(const Hook *a, const Hook *b)`
  - `hook_recycle_varlink` (function, line 293) `static void hook_recycle_varlink(Hook *h, sd_varlink *vl)`
  - `manager_gc_hooks` (function, line 317) `static void manager_gc_hooks(Manager *m, usec_t seen_usec)`
  - `HASHMAP_FOREACH` (function, line 322) `HASHMAP_FOREACH(h, m->hooks)`
  - `manager_hook_add` (function, line 335) `static int manager_hook_add(Manager *m, const char *p, usec_t seen_usec)`
  - `manager_hook_discover` (function, line 379) `static int manager_hook_discover(Manager *m)`
  - `hook_query_candidate_free` (function, line 477) `static HookQueryCandidate* hook_query_candidate_free(HookQueryCandidate *c)`
  - `hook_query_free` (function, line 492) `HookQuery* hook_query_free(HookQuery *hq)`
  - `hook_query_ready` (function, line 510) `static void hook_query_ready(HookQuery *hq)`
  - `LIST_FOREACH` (function, line 515) `LIST_FOREACH(candidates, c, hq->candidates)
                if (c->link)`
  - `dispatch_rcode` (function, line 530) `static int dispatch_rcode(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `dispatch_answer` (function, line 547) `static int dispatch_answer(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 564) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `query_reply_parameters_done` (function, line 599) `static void query_reply_parameters_done(QueryReplyParameters *p)`
  - `on_query_reply` (function, line 605) `static int on_query_reply(
                sd_varlink *link,
                sd_json_variant *par...`
  - `dns_questions_to_json` (function, line 682) `static int dns_questions_to_json(DnsQuestion *a, DnsQuestion *b, sd_json_variant **ret)`
  - `DNS_QUESTION_FOREACH` (function, line 694) `DNS_QUESTION_FOREACH(key, a)`
  - `DNS_QUESTION_FOREACH` (function, line 706) `DNS_QUESTION_FOREACH(key, b)`
  - `hook_query_add_candidate` (function, line 724) `static int hook_query_add_candidate(HookQuery *hq, Hook *h)`
  - `use_hooks` (function, line 790) `static bool use_hooks(void)`
  - `manager_hook_query` (function, line 808) `int manager_hook_query(
                Manager *m,
                DnsQuestion *question_idna,
 ...`
  - `HASHMAP_FOREACH` (function, line 833) `HASHMAP_FOREACH(h, m->hooks)`
  - `free` (function, line 51) `free(h->socket_path);`
  - `sd_varlink_unref` (function, line 53) `sd_varlink_unref(h->filter_link);`
  - `set_free` (function, line 54) `set_free(h->idle_links);`
  - `mfree` (function, line 57) `return mfree(h);`
  - `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC` (function, line 60) `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC(Hook, hook, hook_free);`
  - `hook_unref` (function, line 74) `return hook_unref(h);`
  - `assert` (function, line 106) `assert(h);`
  - `log_debug` (function, line 133) `log_debug("Connection terminated while querying filter of hook '%s', trying to reconnect.", h->socket_path);`
  - `log_warning` (function, line 141) `log_warning("Connection terminated while querying filter of hook '%s', and reconnection attempts failed too quickly, giving up.", h->socket_path);`
  - `log_debug_errno` (function, line 190) `log_debug_errno(r, "Socket '%s' is not connectible, probably stale, ignoring: %m", h->socket_path);`
  - `sd_varlink_set_userdata` (function, line 234) `sd_varlink_set_userdata(v, h);`
  - `path_compare` (function, line 291) `return path_compare(a->socket_path, b->socket_path);`
  - `sd_varlink_ref` (function, line 314) `else sd_varlink_ref(vl);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 330) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( hook_hash_ops, char, string_hash_func, string_compare_func, Hook, hook_unlink);`
  - `_cleanup_` (function, line 351) `_cleanup_(hook_unrefp) Hook *h = new(Hook, 1);`
  - `hook_ref` (function, line 367) `hook_ref(h);`
  - `LIST_HEAD` (function, line 463) `LIST_HEAD(HookQueryCandidate, candidates);`
  - `void` (function, line 466) `void (*complete)(HookQuery *q, int answer_rcode, DnsAnswer *answer, void *userdata);`
  - `LIST_FIELDS` (function, line 475) `LIST_FIELDS(HookQueryCandidate, candidates);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 490) `DEFINE_TRIVIAL_CLEANUP_FUNC(HookQueryCandidate*, hook_query_candidate_free);`
  - `dns_question_unref` (function, line 500) `dns_question_unref(hq->question_utf8);`
  - `dns_answer_unref` (function, line 503) `dns_answer_unref(hq->answer);`
  - `log_notice` (function, line 624) `log_notice("Query on hook '%s' failed with error '%s', ignoring.", qc->hook->socket_path, error_id);`
  - `SD_JSON_BUILD_PAIR_VARIANT` (function, line 771) `SD_JSON_BUILD_PAIR_VARIANT("question", jq));`
  - `LIST_PREPEND` (function, line 782) `LIST_PREPEND(candidates, hq->candidates, qc);`
  - `TAKE_PTR` (function, line 785) `TAKE_PTR(qc);`
  - `log_warning_errno` (function, line 836) `log_warning_errno( r, "Failed to test if hook '%s' matches IDNA question (%s), assuming not.", h->socket_path, dns_question_first_name(question_idna));`
  - `HOOK_IDLE_CONNECTIONS_MAX` (macro, line 24) `#define HOOK_IDLE_CONNECTIONS_MAX`
- Depends on: `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/iovec-util.h`, `src/basic/ratelimit.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-hook.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-domain.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/resolve/resolved-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `void` (function, line 5) `typedef void (HookCompleteCallback)(HookQuery *q, int rcode, DnsAnswer *answer, void *userdata);`
  - `manager_hook_query` (function, line 7) `int manager_hook_query(Manager *m, DnsQuestion *question_idna, DnsQuestion *question_utf8, HookCompleteCallback complete_cb, void *userdata, HookQuery **ret);`
  - `hook_query_free` (function, line 9) `HookQuery* hook_query_free(HookQuery *hq);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-hook.c`

## src/resolve/resolved-link-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dns_over_tls_mode` (function, line 38) `static int property_get_dns_over_tls_mode(
                sd_bus *bus,
                const cha...`
  - `property_get_dns_internal` (function, line 54) `static int property_get_dns_internal(
                sd_bus *bus,
                const char *pa...`
  - `LIST_FOREACH` (function, line 73) `LIST_FOREACH(servers, s, l->dns_servers)`
  - `property_get_dns` (function, line 82) `static int property_get_dns(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_dns_ex` (function, line 93) `static int property_get_dns_ex(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_current_dns_server_internal` (function, line 104) `static int property_get_current_dns_server_internal(
                sd_bus *bus,
               ...`
  - `property_get_current_dns_server` (function, line 124) `static int property_get_current_dns_server(
                sd_bus *bus,
                const ch...`
  - `property_get_current_dns_server_ex` (function, line 135) `static int property_get_current_dns_server_ex(
                sd_bus *bus,
                const...`
  - `property_get_domains` (function, line 146) `static int property_get_domains(
                sd_bus *bus,
                const char *path,
 ...`
  - `LIST_FOREACH` (function, line 164) `LIST_FOREACH(domains, d, l->search_domains)`
  - `property_get_scopes_mask` (function, line 173) `static int property_get_scopes_mask(
                sd_bus *bus,
                const char *pat...`
  - `verify_unmanaged_link` (function, line 196) `static int verify_unmanaged_link(Link *l, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_internal` (function, line 207) `static int bus_link_method_set_dns_servers_internal(sd_bus_message *message, void *userdata, sd_b...`
  - `bus_link_method_set_dns_servers` (function, line 299) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_ex` (function, line 303) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_domains` (function, line 307) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_default_route` (function, line 424) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_llmnr` (function, line 462) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_mdns` (function, line 514) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_over_tls` (function, line 566) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec` (function, line 616) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 666) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd...`
  - `STRV_FOREACH` (function, line 683) `STRV_FOREACH(i, ntas)`
  - `bus_link_method_revert` (function, line 726) `int bus_link_method_revert(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `link_object_find` (function, line 764) `static int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `link_bus_path` (function, line 791) `char* link_bus_path(const Link *link)`
  - `link_node_enumerator` (function, line 806) `static int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 820) `HASHMAP_FOREACH(link, m->links)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 32) `static BUS_DEFINE_PROPERTY_GET(property_get_dnssec_supported, "b", Link, link_dnssec_supported);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 34) `static BUS_DEFINE_PROPERTY_GET2(property_get_dnssec_mode, "s", Link, link_get_dnssec_mode, dnssec_mode_to_string);`
  - `assert` (function, line 49) `assert(reply);`
  - `sd_bus_message_append` (function, line 51) `return sd_bus_message_append(reply, "s", dns_over_tls_mode_to_string(link_get_dns_over_tls_mode(l)));`
  - `sd_bus_message_close_container` (function, line 79) `return sd_bus_message_close_container(reply);`
  - `bus_dns_server_append` (function, line 121) `return bus_dns_server_append(reply, s, false, extended);`
  - `bus_client_log` (function, line 252) `bus_client_log(message, "DNS server change");`
  - `dns_server_mark_all` (function, line 254) `dns_server_mark_all(l->dns_servers);`
  - `dns_server_unlink_all` (function, line 266) `dns_server_unlink_all(l->dns_servers);`
  - `link_allocate_scopes` (function, line 277) `link_allocate_scopes(l);`
  - `log_link_info` (function, line 286) `else log_link_info(l, "Bus client reset DNS server list.");`
  - `in_addr_full_free` (function, line 294) `in_addr_full_free(dns[i]);`
  - `free` (function, line 295) `free(dns);`
  - `dns_search_domain_mark_all` (function, line 371) `dns_search_domain_mark_all(l->search_domains);`
  - `sd_bus_reply_method_return` (function, line 417) `return sd_bus_reply_method_return(message, NULL);`
  - `dns_search_domain_unlink_all` (function, line 419) `clear: dns_search_domain_unlink_all(l->search_domains);`
  - `link_set_default_route` (function, line 453) `link_set_default_route(l, b);`
  - `link_add_rrs` (function, line 503) `link_add_rrs(l, false);`
  - `manager_llmnr_maybe_stop` (function, line 506) `manager_llmnr_maybe_stop(l->manager);`
  - `manager_mdns_maybe_stop` (function, line 558) `manager_mdns_maybe_stop(l->manager);`
  - `link_set_dns_over_tls_mode` (function, line 605) `link_set_dns_over_tls_mode(l, mode);`
  - `link_set_dnssec_mode` (function, line 655) `link_set_dnssec_mode(l, mode);`
  - `set_free_and_replace` (function, line 714) `set_free_and_replace(l->dnssec_negative_trust_anchors, ns);`
  - `link_flush_settings` (function, line 749) `link_flush_settings(l);`
  - `xsprintf` (function, line 797) `xsprintf(ifindex, "%i", link->ifindex);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link-bus.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/dns-domain.h`, `src/shared/log-link.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`

## src/resolve/resolved-link-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_bus_path` (function, line 7) `char* link_bus_path(const Link *link);`
  - `bus_link_method_set_dns_servers` (function, line 9) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_servers_ex` (function, line 11) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_domains` (function, line 12) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_default_route` (function, line 13) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_llmnr` (function, line 14) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_mdns` (function, line 15) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_over_tls` (function, line 16) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec` (function, line 17) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 18) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_revert` (function, line 19) `int bus_link_method_revert(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `link_object` (variable, line 5) `extern const BusObjectImplementation link_object;`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-link-bus.c`

## src/resolve/resolved-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_new` (function, line 36) `int link_new(Manager *m, Link **ret, int ifindex)`
  - `link_flush_settings` (function, line 73) `void link_flush_settings(Link *l)`
  - `link_free` (function, line 88) `Link *link_free(Link *l)`
  - `link_allocate_scopes` (function, line 116) `void link_allocate_scopes(Link *l)`
  - `link_add_rrs` (function, line 196) `void link_add_rrs(Link *l, bool force_remove)`
  - `link_process_rtnl` (function, line 233) `int link_process_rtnl(Link *l, sd_netlink_message *m)`
  - `link_update_dns_server_one` (function, line 260) `static int link_update_dns_server_one(Link *l, const char *str)`
  - `link_update_dns_servers` (function, line 291) `static int link_update_dns_servers(Link *l)`
  - `STRV_FOREACH` (function, line 307) `STRV_FOREACH(nameserver, nameservers)`
  - `link_update_default_route` (function, line 324) `static int link_update_default_route(Link *l)`
  - `link_update_llmnr_support` (function, line 345) `static int link_update_llmnr_support(Link *l)`
  - `link_update_mdns_support` (function, line 367) `static int link_update_mdns_support(Link *l)`
  - `link_set_dns_over_tls_mode` (function, line 389) `void link_set_dns_over_tls_mode(Link *l, DnsOverTlsMode mode)`
  - `link_update_dns_over_tls_mode` (function, line 406) `static int link_update_dns_over_tls_mode(Link *l)`
  - `link_set_dnssec_mode` (function, line 428) `void link_set_dnssec_mode(Link *l, DnssecMode mode)`
  - `link_update_dnssec_mode` (function, line 448) `static int link_update_dnssec_mode(Link *l)`
  - `link_update_dnssec_negative_trust_anchors` (function, line 471) `static int link_update_dnssec_negative_trust_anchors(Link *l)`
  - `link_update_search_domain_one` (function, line 494) `static int link_update_search_domain_one(Link *l, const char *name, bool route_only)`
  - `link_update_search_domains` (function, line 516) `static int link_update_search_domains(Link *l)`
  - `STRV_FOREACH` (function, line 540) `STRV_FOREACH(i, sdomains)`
  - `STRV_FOREACH` (function, line 546) `STRV_FOREACH(i, rdomains)`
  - `link_is_managed` (function, line 560) `static int link_is_managed(Link *l)`
  - `link_enter_unmanaged` (function, line 575) `static void link_enter_unmanaged(Link *l)`
  - `link_read_settings` (function, line 585) `static void link_read_settings(Link *l)`
  - `link_update` (function, line 651) `int link_update(Link *l)`
  - `link_has_link_local_dns` (function, line 679) `static bool link_has_link_local_dns(Link *l, int family)`
  - `link_relevant` (function, line 691) `bool link_relevant(Link *l, int family, bool local_multicast)`
  - `link_find_address` (function, line 736) `LinkAddress *link_find_address(Link *l, int family, const union in_addr_union *in_addr)`
  - `link_set_dns_server` (function, line 752) `DnsServer* link_set_dns_server(Link *l, DnsServer *s)`
  - `link_get_dns_server` (function, line 771) `DnsServer *link_get_dns_server(Link *l)`
  - `link_next_dns_server` (function, line 780) `void link_next_dns_server(Link *l, DnsServer *if_current)`
  - `link_set_default_route` (function, line 804) `void link_set_default_route(Link *l, bool b)`
  - `link_get_dns_over_tls_mode` (function, line 818) `DnsOverTlsMode link_get_dns_over_tls_mode(Link *l)`
  - `link_get_dnssec_mode` (function, line 827) `DnssecMode link_get_dnssec_mode(Link *l)`
  - `link_dnssec_supported` (function, line 836) `bool link_dnssec_supported(Link *l)`
  - `link_get_llmnr_support` (function, line 851) `ResolveSupport link_get_llmnr_support(Link *link)`
  - `link_get_mdns_support` (function, line 860) `ResolveSupport link_get_mdns_support(Link *link)`
  - `link_get_default_route` (function, line 869) `bool link_get_default_route(Link *l)`
  - `link_address_new` (function, line 883) `int link_address_new(Link *l,
                LinkAddress **ret,
                int family,
    ...`
  - `link_address_free` (function, line 914) `LinkAddress *link_address_free(LinkAddress *a)`
  - `link_address_add_rrs` (function, line 961) `void link_address_add_rrs(LinkAddress *a, bool force_remove)`
  - `link_address_update_rtnl` (function, line 1189) `int link_address_update_rtnl(LinkAddress *a, sd_netlink_message *m)`
  - `link_address_relevant` (function, line 1208) `bool link_address_relevant(LinkAddress *a, bool allow_link_local)`
  - `link_needs_save` (function, line 1220) `static bool link_needs_save(Link *l)`
  - `link_save_user` (function, line 1247) `int link_save_user(Link *l)`
  - `LIST_FOREACH` (function, line 1295) `LIST_FOREACH(servers, server, l->dns_servers)`
  - `LIST_FOREACH` (function, line 1313) `LIST_FOREACH(domains, domain, l->search_domains)`
  - `SET_FOREACH` (function, line 1331) `SET_FOREACH(nta, l->dnssec_negative_trust_anchors)`
  - `link_load_user` (function, line 1360) `int link_load_user(Link *l)`
  - `link_remove_user` (function, line 1480) `void link_remove_user(Link *l)`
  - `link_negative_trust_anchor_lookup` (function, line 1487) `bool link_negative_trust_anchor_lookup(Link *l, const char *name)`
  - `assert` (function, line 40) `assert(m);`
  - `TAKE_PTR` (function, line 69) `TAKE_PTR(l);`
  - `dns_server_unlink_all` (function, line 82) `dns_server_unlink_all(l->dns_servers);`
  - `dns_search_domain_unlink_all` (function, line 84) `dns_search_domain_unlink_all(l->search_domains);`
  - `dns_scope_announce` (function, line 94) `dns_scope_announce(l->mdns_ipv4_scope, true);`
  - `dns_scope_free` (function, line 104) `dns_scope_free(l->unicast_scope);`
  - `free` (function, line 110) `free(l->state_file);`
  - `mfree` (function, line 113) `return mfree(l);`
  - `dns_server_reset_features_all` (function, line 130) `dns_server_reset_features_all(l->manager->fallback_dns_servers);`
  - `dns_browse_services_restart` (function, line 180) `dns_browse_services_restart(l->manager);`
  - `dns_server_move_back_and_unmark` (function, line 285) `dns_server_move_back_and_unmark(s);`
  - `dns_server_new` (function, line 288) `return dns_server_new(l->manager, /* ret= */ NULL, DNS_SERVER_LINK, l, /* delegate= */ NULL, family, &a, port, 0, name, RESOLVE_CONFIG_SOURCE_NETWORKD);`
  - `dns_server_mark_all` (function, line 305) `dns_server_mark_all(l->dns_servers);`
  - `dns_server_unlink_marked` (function, line 313) `dns_server_unlink_marked(l->dns_servers);`
  - `dns_server_reset_accessible_all` (function, line 315) `dns_server_reset_accessible_all(l->dns_servers);`
  - `dns_search_domain_mark_all` (function, line 538) `dns_search_domain_mark_all(l->search_domains);`
  - `dns_search_domain_unlink_marked` (function, line 552) `dns_search_domain_unlink_marked(l->search_domains);`
  - `dns_server_unref` (function, line 761) `dns_server_unref(l->current_dns_server);`
  - `manager_get_dns_over_tls_mode` (function, line 824) `return manager_get_dns_over_tls_mode(l->manager);`
  - `manager_get_dnssec_mode` (function, line 833) `return manager_get_dnssec_mode(l->manager);`
  - `MIN` (function, line 857) `return MIN(link->llmnr_support, link->manager->llmnr_support);`
  - `LIST_PREPEND` (function, line 905) `LIST_PREPEND(addresses, l->addresses, a);`
  - `LIST_REMOVE` (function, line 920) `LIST_REMOVE(addresses, a->link->addresses, a);`
  - `dns_resource_record_unref` (function, line 953) `dns_resource_record_unref(a->llmnr_address_rr);`
  - `log_link_debug_errno` (function, line 1185) `fail: log_link_debug_errno(a->link, r, "Failed to update address RRs, ignoring: %m");`
  - `fputs` (function, line 1271) `fputs("# This is private data. Do not parse.\n", f);`
  - `fputc` (function, line 1308) `fputc('\n', f);`
  - `log_link_error_errno` (function, line 1357) `return log_link_error_errno(l, r, "Failed to save link data %s: %m", l->state_file);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/uapi/linux/if.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/log-link.h`, `src/shared/netif-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/resolve/resolved-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LinkAddress` (struct, line 15)
  - `Link` (struct, line 34)
  - `LIST_FIELDS` (function, line 30) `LIST_FIELDS(LinkAddress, addresses);`
  - `LIST_HEAD` (function, line 39) `LIST_HEAD(LinkAddress, addresses);`
  - `link_new` (function, line 77) `int link_new(Manager *m, Link **ret, int ifindex);`
  - `link_free` (function, line 79) `Link *link_free(Link *l);`
  - `link_process_rtnl` (function, line 80) `int link_process_rtnl(Link *l, sd_netlink_message *m);`
  - `link_update` (function, line 81) `int link_update(Link *l);`
  - `link_relevant` (function, line 82) `bool link_relevant(Link *l, int family, bool local_multicast);`
  - `link_find_address` (function, line 83) `LinkAddress* link_find_address(Link *l, int family, const union in_addr_union *in_addr);`
  - `link_add_rrs` (function, line 84) `void link_add_rrs(Link *l, bool force_remove);`
  - `link_flush_settings` (function, line 85) `void link_flush_settings(Link *l);`
  - `link_set_dnssec_mode` (function, line 87) `void link_set_dnssec_mode(Link *l, DnssecMode mode);`
  - `link_set_dns_over_tls_mode` (function, line 88) `void link_set_dns_over_tls_mode(Link *l, DnsOverTlsMode mode);`
  - `link_allocate_scopes` (function, line 89) `void link_allocate_scopes(Link *l);`
  - `link_set_dns_server` (function, line 90) `DnsServer* link_set_dns_server(Link *l, DnsServer *s);`
  - `link_get_dns_server` (function, line 92) `DnsServer* link_get_dns_server(Link *l);`
  - `link_next_dns_server` (function, line 93) `void link_next_dns_server(Link *l, DnsServer *if_current);`
  - `link_set_default_route` (function, line 94) `void link_set_default_route(Link *l, bool b);`
  - `link_get_dnssec_mode` (function, line 95) `DnssecMode link_get_dnssec_mode(Link *l);`
  - `link_dnssec_supported` (function, line 97) `bool link_dnssec_supported(Link *l);`
  - `link_get_dns_over_tls_mode` (function, line 98) `DnsOverTlsMode link_get_dns_over_tls_mode(Link *l);`
  - `link_get_llmnr_support` (function, line 100) `ResolveSupport link_get_llmnr_support(Link *link);`
  - `link_get_mdns_support` (function, line 102) `ResolveSupport link_get_mdns_support(Link *link);`
  - `link_get_default_route` (function, line 103) `bool link_get_default_route(Link *l);`
  - `link_save_user` (function, line 105) `int link_save_user(Link *l);`
  - `link_load_user` (function, line 107) `int link_load_user(Link *l);`
  - `link_remove_user` (function, line 108) `void link_remove_user(Link *l);`
  - `link_address_new` (function, line 109) `int link_address_new(Link *l, LinkAddress **ret, int family, const union in_addr_union *in_addr, const union in_addr_union *in_addr_broadcast);`
  - `link_address_free` (function, line 115) `LinkAddress *link_address_free(LinkAddress *a);`
  - `link_address_update_rtnl` (function, line 116) `int link_address_update_rtnl(LinkAddress *a, sd_netlink_message *m);`
  - `link_address_relevant` (function, line 117) `bool link_address_relevant(LinkAddress *l, bool allow_link_local);`
  - `link_address_add_rrs` (function, line 118) `void link_address_add_rrs(LinkAddress *a, bool force_remove);`
  - `link_negative_trust_anchor_lookup` (function, line 119) `bool link_negative_trust_anchor_lookup(Link *l, const char *name);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 121) `DEFINE_TRIVIAL_CLEANUP_FUNC(Link*, link_free);`
  - `LINK_SEARCH_DOMAINS_MAX` (macro, line 11) `#define LINK_SEARCH_DOMAINS_MAX`
  - `LINK_DNS_SERVERS_MAX` (macro, line 13) `#define LINK_DNS_SERVERS_MAX`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/libsystemd/sd-network/network-util.h`, `src/resolve/resolved-forward.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`, `src/resolve/test-resolved-link.c`

## src/resolve/resolved-llmnr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_llmnr_stop` (function, line 18) `void manager_llmnr_stop(Manager *m)`
  - `manager_llmnr_maybe_stop` (function, line 34) `void manager_llmnr_maybe_stop(Manager *m)`
  - `manager_llmnr_start` (function, line 47) `int manager_llmnr_start(Manager *m)`
  - `on_llmnr_packet` (function, line 91) `static int on_llmnr_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_llmnr_common_socket_options` (function, line 133) `static int set_llmnr_common_socket_options(int fd, int family)`
  - `set_llmnr_common_udp_socket_options` (function, line 147) `static int set_llmnr_common_udp_socket_options(int fd, int family)`
  - `manager_llmnr_ipv4_udp_fd` (function, line 158) `int manager_llmnr_ipv4_udp_fd(Manager *m)`
  - `manager_llmnr_ipv6_udp_fd` (function, line 228) `int manager_llmnr_ipv6_udp_fd(Manager *m)`
  - `on_llmnr_stream_packet` (function, line 298) `static int on_llmnr_stream_packet(DnsStream *s, DnsPacket *p)`
  - `on_llmnr_stream` (function, line 318) `static int on_llmnr_stream(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `set_llmnr_common_tcp_socket_options` (function, line 342) `static int set_llmnr_common_tcp_socket_options(int fd, int family)`
  - `manager_llmnr_ipv4_tcp_fd` (function, line 361) `int manager_llmnr_ipv4_tcp_fd(Manager *m)`
  - `manager_llmnr_ipv6_tcp_fd` (function, line 427) `int manager_llmnr_ipv6_tcp_fd(Manager *m)`
  - `assert` (function, line 20) `assert(m);`
  - `log_warning` (function, line 83) `eaddrinuse: log_warning("Another LLMNR responder prohibits binding the socket to the same port. Turning off LLMNR support.");`
  - `log_debug` (function, line 111) `log_debug("Got LLMNR UDP packet on unknown scope. Ignoring.");`
  - `dns_scope_check_conflicts` (function, line 117) `dns_scope_check_conflicts(scope, p);`
  - `dns_scope_process_query` (function, line 126) `dns_scope_process_query(scope, NULL, p);`
  - `safe_close` (function, line 336) `safe_close(cfd);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-llmnr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_llmnr_ipv4_udp_fd` (function, line 7) `int manager_llmnr_ipv4_udp_fd(Manager *m);`
  - `manager_llmnr_ipv6_udp_fd` (function, line 9) `int manager_llmnr_ipv6_udp_fd(Manager *m);`
  - `manager_llmnr_ipv4_tcp_fd` (function, line 10) `int manager_llmnr_ipv4_tcp_fd(Manager *m);`
  - `manager_llmnr_ipv6_tcp_fd` (function, line 11) `int manager_llmnr_ipv6_tcp_fd(Manager *m);`
  - `manager_llmnr_stop` (function, line 12) `void manager_llmnr_stop(Manager *m);`
  - `manager_llmnr_maybe_stop` (function, line 14) `void manager_llmnr_maybe_stop(Manager *m);`
  - `manager_llmnr_start` (function, line 15) `int manager_llmnr_start(Manager *m);`
  - `LLMNR_PORT` (macro, line 5) `#define LLMNR_PORT`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`

## src/resolve/resolved-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_process_link` (function, line 62) `static int manager_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_process_address` (function, line 134) `static int manager_process_address(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_process_route` (function, line 220) `static int manager_process_route(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_rtnl_listen` (function, line 252) `static int manager_rtnl_listen(Manager *m)`
  - `on_network_event` (function, line 327) `static int on_network_event(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 334) `HASHMAP_FOREACH(l, m->links)`
  - `manager_network_monitor_listen` (function, line 350) `static int manager_network_monitor_listen(Manager *m)`
  - `on_clock_change` (function, line 382) `static int on_clock_change(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `manager_clock_change_listen` (function, line 400) `static int manager_clock_change_listen(Manager *m)`
  - `determine_hostnames` (function, line 414) `static int determine_hostnames(char **full_hostname, char **llmnr_hostname, char **mdns_hostname)`
  - `fallback_hostname` (function, line 436) `static char* fallback_hostname(void)`
  - `make_fallback_hostnames` (function, line 452) `static int make_fallback_hostnames(char **full_hostname, char **llmnr_hostname, char **mdns_hostn...`
  - `on_hostname_change` (function, line 487) `static int on_hostname_change(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_watch_hostname` (function, line 517) `static int manager_watch_hostname(Manager *m)`
  - `manager_sigusr1` (function, line 554) `static int manager_sigusr1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_sigusr2` (function, line 585) `static int manager_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_sigrtmin1` (function, line 596) `static int manager_sigrtmin1(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_memory_pressure` (function, line 606) `static int manager_memory_pressure(sd_event_source *s, void *userdata)`
  - `manager_memory_pressure_listen` (function, line 617) `static int manager_memory_pressure_listen(Manager *m)`
  - `manager_set_defaults` (function, line 630) `static void manager_set_defaults(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 648) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_new` (function, line 713) `int manager_new(Manager **ret)`
  - `manager_start` (function, line 825) `int manager_start(Manager *m)`
  - `manager_free` (function, line 841) `Manager* manager_free(Manager *m)`
  - `manager_recv` (function, line 935) `int manager_recv(Manager *m, int fd, DnsProtocol protocol, DnsPacket **ret)`
  - `CMSG_FOREACH` (function, line 990) `CMSG_FOREACH(cmsg, &mh)`
  - `sendmsg_loop` (function, line 1064) `int sendmsg_loop(int fd, struct msghdr *mh, int flags)`
  - `write_loop` (function, line 1091) `static int write_loop(int fd, void *message, size_t length)`
  - `manager_write` (function, line 1118) `int manager_write(Manager *m, int fd, DnsPacket *p)`
  - `manager_ipv4_send` (function, line 1134) `static int manager_ipv4_send(
                Manager *m,
                int fd,
               ...`
  - `manager_ipv6_send` (function, line 1189) `static int manager_ipv6_send(
                Manager *m,
                int fd,
               ...`
  - `dns_question_to_json` (function, line 1245) `static int dns_question_to_json(DnsQuestion *q, sd_json_variant **ret)`
  - `DNS_QUESTION_FOREACH` (function, line 1252) `DNS_QUESTION_FOREACH(key, q)`
  - `manager_monitor_send` (function, line 1268) `int manager_monitor_send(Manager *m, DnsQuery *q)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 1305) `DNS_ANSWER_FOREACH_ITEM(rri, q->answer)`
  - `manager_send` (function, line 1355) `int manager_send(
                Manager *m,
                int fd,
                int ifindex...`
  - `manager_find_mtu` (function, line 1389) `uint32_t manager_find_mtu(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1396) `HASHMAP_FOREACH(l, m->links)`
  - `manager_find_ifindex` (function, line 1417) `int manager_find_ifindex(Manager *m, int family, const union in_addr_union *in_addr)`
  - `manager_refresh_rrs` (function, line 1435) `void manager_refresh_rrs(Manager *m)`
  - `manager_next_random_name` (function, line 1458) `static int manager_next_random_name(const char *old, char **ret_new)`
  - `manager_next_hostname` (function, line 1494) `int manager_next_hostname(Manager *m)`
  - `manager_find_link_address` (function, line 1519) `LinkAddress* manager_find_link_address(Manager *m, int family, const union in_addr_union *in_addr)`
  - `HASHMAP_FOREACH` (function, line 1530) `HASHMAP_FOREACH(l, m->links)`
  - `manager_packet_from_local_address` (function, line 1541) `bool manager_packet_from_local_address(Manager *m, DnsPacket *p)`
  - `manager_packet_from_our_transaction` (function, line 1550) `bool manager_packet_from_our_transaction(Manager *m, DnsPacket *p)`
  - `manager_find_scope_from_protocol` (function, line 1566) `DnsScope* manager_find_scope_from_protocol(Manager *m, int ifindex, DnsProtocol protocol, int fam...`
  - `manager_verify_all` (function, line 1599) `void manager_verify_all(Manager *m)`
  - `manager_is_own_hostname` (function, line 1606) `int manager_is_own_hostname(Manager *m, const char *name)`
  - `manager_compile_dns_servers` (function, line 1630) `int manager_compile_dns_servers(Manager *m, OrderedSet **servers)`
  - `LIST_FOREACH` (function, line 1643) `LIST_FOREACH(servers, s, m->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1652) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, s, l->dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1663) `HASHMAP_FOREACH(d, m->delegates)
                LIST_FOREACH(servers, s, d->dns_servers)`
  - `LIST_FOREACH` (function, line 1674) `LIST_FOREACH(servers, s, m->fallback_dns_servers)`
  - `manager_compile_search_domains` (function, line 1691) `int manager_compile_search_domains(Manager *m, OrderedSet **domains, int filter_route)`
  - `LIST_FOREACH` (function, line 1700) `LIST_FOREACH(domains, d, m->search_domains)`
  - `HASHMAP_FOREACH` (function, line 1715) `HASHMAP_FOREACH(delegate, m->delegates)
                LIST_FOREACH(domains, d, delegate->search...`
  - `HASHMAP_FOREACH` (function, line 1730) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(domains, d, l->search_domains)`
  - `manager_get_dnssec_mode` (function, line 1746) `DnssecMode manager_get_dnssec_mode(Manager *m)`
  - `manager_dnssec_supported` (function, line 1755) `bool manager_dnssec_supported(Manager *m)`
  - `manager_get_dns_over_tls_mode` (function, line 1775) `DnsOverTlsMode manager_get_dns_over_tls_mode(Manager *m)`
  - `manager_dnssec_verdict` (function, line 1784) `void manager_dnssec_verdict(Manager *m, DnssecVerdict verdict, const DnsResourceKey *key)`
  - `manager_routable` (function, line 1800) `bool manager_routable(Manager *m)`
  - `manager_flush_caches` (function, line 1814) `void manager_flush_caches(Manager *m, int log_level)`
  - `manager_reset_server_features` (function, line 1826) `void manager_reset_server_features(Manager *m)`
  - `manager_cleanup_saved_user` (function, line 1842) `void manager_cleanup_saved_user(Manager *m)`
  - `FOREACH_DIRENT_ALL` (function, line 1860) `FOREACH_DIRENT_ALL(de, d, log_error_errno(errno, "Failed to read interface directory: %m"))`
  - `manager_next_dnssd_names` (function, line 1889) `bool manager_next_dnssd_names(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1896) `HASHMAP_FOREACH(s, m->dnssd_registered_services)`
  - `manager_server_is_stub` (function, line 1921) `bool manager_server_is_stub(Manager *m, DnsServer *s)`
  - `socket_disable_pmtud` (function, line 1945) `int socket_disable_pmtud(int fd, int af)`
  - `dns_manager_dump_statistics_json` (function, line 2005) `int dns_manager_dump_statistics_json(Manager *m, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2011) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `dns_manager_reset_statistics` (function, line 2039) `void dns_manager_reset_statistics(Manager *m)`
  - `dns_configuration_json_append` (function, line 2054) `static int dns_configuration_json_append(
                const char *ifname,
                int...`
  - `SET_FOREACH` (function, line 2089) `SET_FOREACH(scope, dns_scopes)`
  - `LIST_FOREACH` (function, line 2101) `LIST_FOREACH(servers, s, dns_servers)`
  - `LIST_FOREACH` (function, line 2113) `LIST_FOREACH(domains, d, search_domains)`
  - `LIST_FOREACH` (function, line 2125) `LIST_FOREACH(servers, s, fallback_dns_servers)`
  - `global_dns_configuration_json_append` (function, line 2159) `static int global_dns_configuration_json_append(Manager *m, sd_json_variant **configuration)`
  - `link_dns_configuration_json_append` (function, line 2190) `static int link_dns_configuration_json_append(Link *l, sd_json_variant **configuration)`
  - `delegate_dns_configuration_json_append` (function, line 2247) `static int delegate_dns_configuration_json_append(DnsDelegate *d, sd_json_variant **configuration)`
  - `manager_dump_dns_configuration_json` (function, line 2278) `int manager_dump_dns_configuration_json(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 2294) `HASHMAP_FOREACH(l, m->links)`
  - `HASHMAP_FOREACH` (function, line 2301) `HASHMAP_FOREACH(d, m->delegates)`
  - `manager_send_dns_configuration_changed` (function, line 2309) `int manager_send_dns_configuration_changed(Manager *m, Link *l, bool reset)`
  - `manager_start_dns_configuration_monitor` (function, line 2341) `int manager_start_dns_configuration_monitor(Manager *m)`
  - `manager_stop_dns_configuration_monitor` (function, line 2370) `void manager_stop_dns_configuration_monitor(Manager *m)`
  - `assert` (function, line 68) `assert(rtnl);`
  - `log_debug` (function, line 109) `log_debug("Removing link %i/%s", l->ifindex, l->ifname);`
  - `link_remove_user` (function, line 110) `link_remove_user(l);`
  - `link_free` (function, line 111) `link_free(l);`
  - `manager_write_resolv_conf` (function, line 114) `manager_write_resolv_conf(m);`
  - `manager_llmnr_maybe_stop` (function, line 121) `manager_llmnr_maybe_stop(m);`
  - `manager_mdns_maybe_stop` (function, line 122) `manager_mdns_maybe_stop(m);`
  - `link_update` (function, line 125) `* link_update(). Just reset the global DNS servers. */ (void) manager_send_dns_configuration_changed(m, NULL, /* reset= */ true);`
  - `log_warning_errno` (function, line 129) `fail: log_warning_errno(r, "Failed to process RTNL link message: %m");`
  - `sd_netlink_message_read_in_addr` (function, line 163) `case AF_INET: sd_netlink_message_read_in_addr(mm, IFA_BROADCAST, &broadcast.in);`
  - `link_address_free` (function, line 206) `case RTM_DELADDR: link_address_free(a);`
  - `log_warning` (function, line 238) `log_warning("Unexpected message type %u when processing route, ignoring.", type);`
  - `sd_network_monitor_flush` (function, line 332) `sd_network_monitor_flush(m->network_monitor);`
  - `log_info` (function, line 393) `log_info("Clock change detected. Flushing caches.");`
  - `TAKE_PTR` (function, line 449) `return TAKE_PTR(n);`
  - `free_and_replace` (function, line 507) `free_and_replace(m->full_hostname, full_hostname);`
  - `memstream_dump` (function, line 582) `return memstream_dump(LOG_INFO, &ms);`
  - `sd_event_trim_memory` (function, line 613) `sd_event_trim_memory();`
  - `dns_server_unlink_on_reload` (function, line 655) `dns_server_unlink_on_reload(m->dns_servers);`
  - `manager_dns_stub_stop` (function, line 659) `manager_dns_stub_stop(m);`
  - `dnssd_registered_service_clear_on_reload` (function, line 660) `dnssd_registered_service_clear_on_reload(m->dnssd_registered_services);`
  - `dns_trust_anchor_flush` (function, line 663) `dns_trust_anchor_flush(&m->trust_anchor);`
  - `manager_etc_hosts_flush` (function, line 664) `manager_etc_hosts_flush(m);`
  - `manager_static_records_flush` (function, line 665) `manager_static_records_flush(m);`
  - `link_allocate_scopes` (function, line 690) `* link_allocate_scopes() in on_network_event() re-creates them. */ HASHMAP_FOREACH(l, m->links) l->unicast_scope = dns_scope_free(l->unicast_scope);`
  - `changes` (function, line 695) `* into account any changes (e.g.: enable/disable DNSSEC). */ r = on_network_event(/* source= */ NULL, -EBADF, /* revents= */ 0, m);`
  - `dns_server_unlink_all` (function, line 849) `dns_server_unlink_all(m->dns_servers);`
  - `dns_search_domain_unlink_all` (function, line 852) `dns_search_domain_unlink_all(m->search_domains);`
  - `dnstls_manager_free` (function, line 871) `dnstls_manager_free(m);`
  - `set_free` (function, line 873) `set_free(m->refuse_record_types);`
  - `hashmap_free` (function, line 875) `hashmap_free(m->links);`
  - `sd_event_source_unref` (function, line 877) `sd_event_source_unref(m->network_event_source);`
  - `sd_network_monitor_unref` (function, line 879) `sd_network_monitor_unref(m->network_monitor);`
  - `sd_netlink_slot_unref` (function, line 880) `sd_netlink_slot_unref(m->netlink_new_route_slot);`
  - `sd_netlink_unref` (function, line 883) `sd_netlink_unref(m->rtnl);`
  - `sd_json_variant_unref` (function, line 886) `sd_json_variant_unref(m->dns_configuration_json);`
  - `manager_llmnr_stop` (function, line 888) `manager_llmnr_stop(m);`
  - `manager_mdns_stop` (function, line 890) `manager_mdns_stop(m);`
  - `manager_varlink_done` (function, line 892) `manager_varlink_done(m);`
  - `manager_socket_graveyard_clear` (function, line 896) `manager_socket_graveyard_clear(m);`
  - `ordered_set_free` (function, line 898) `ordered_set_free(m->dns_extra_stub_listeners);`
  - `sd_bus_flush_close_unref` (function, line 902) `sd_bus_flush_close_unref(m->bus);`
  - `dns_resource_key_unref` (function, line 904) `dns_resource_key_unref(m->llmnr_host_ipv4_key);`
  - `safe_close` (function, line 911) `safe_close(m->hostname_fd);`
  - `sd_event_unref` (function, line 912) `sd_event_unref(m->event);`
  - `free` (function, line 914) `free(m->full_hostname);`
  - `mfree` (function, line 932) `return mfree(m);`
  - `dns_question_unref` (function, line 1291) `dns_question_unref(merged);`
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 1319) `SD_JSON_BUILD_PAIR_CONDITION(!!v, "rr", SD_JSON_BUILD_VARIANT(v)), SD_JSON_BUILD_PAIR_BASE64("raw", rri->rr->wire_format, rri->rr->wire_format_size), SD_JSON_BUILD_PAIR_CONDITION(rri->ifindex > 0, "if`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 1328) `SD_JSON_BUILD_PAIR_STRING("state", dns_transaction_state_to_string(q->state)), SD_JSON_BUILD_PAIR_CONDITION(q->state == DNS_TRANSACTION_DNSSEC_FAILED, "result", SD_JSON_BUILD_STRING(dnssec_result_to_s`
  - `IPv6` (function, line 1479) `* on IPv6 (or vice versa), and pick the same hostname * replacement hostname, ad infinitum. We still want the * numbers to go up monotonically, hence we just add a random * value 1..10 */ random_bytes`
  - `dns_browse_services_purge` (function, line 1820) `dns_browse_services_purge(m, AF_UNSPEC);`
  - `dns_browse_services_restart` (function, line 1822) `dns_browse_services_restart(m);`
  - `log_full` (function, line 1823) `log_full(log_level, "Flushed all caches.");`
  - `dns_server_reset_features_all` (function, line 1828) `dns_server_reset_features_all(m->dns_servers);`
  - `possible` (function, line 1973) `* * There are multiple conflicting goals: we want to allow the largest datagrams possible (for * efficiency reasons), but not have fragmentation (for security reasons), nor use PMTUD (for * security r`
  - `sd_json_buildo` (function, line 2017) `return sd_json_buildo(ret, SD_JSON_BUILD_PAIR("transactions", SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_UNSIGNED("currentTransactions", hashmap_size(m->dns_transactions)), SD_JSON_BUILD_PAIR_UNSIGNED("`
  - `zero` (function, line 2052) `zero(m->n_dnssec_verdict);`
  - `sd_json_variant_append_arraybo` (function, line 2137) `return sd_json_variant_append_arraybo( configuration, JSON_BUILD_PAIR_STRING_NON_EMPTY("ifname", ifname), SD_JSON_BUILD_PAIR_CONDITION(ifindex > 0, "ifindex", SD_JSON_BUILD_UNSIGNED(ifindex)), JSON_BU`
  - `dns_server_reset_accessible_all` (function, line 2320) `dns_server_reset_accessible_all(m->dns_servers);`
  - `JSON_VARIANT_REPLACE` (function, line 2332) `JSON_VARIANT_REPLACE(m->dns_configuration_json, TAKE_PTR(configuration));`
  - `SEND_TIMEOUT_USEC` (macro, line 60) `#define SEND_TIMEOUT_USEC`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memstream-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-conf.h`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-llmnr.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/resolve/resolved-resolv-conf.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/resolved-static-records.h`, `src/resolve/resolved-util.h`, `src/resolve/resolved-varlink.h`, `src/shared/daemon-util.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/resolve/resolved-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 20)
  - `manager_find_scope` (function, line 199) `static inline DnsScope* manager_find_scope(Manager *m, DnsPacket *p)`
  - `LIST_HEAD` (function, line 47) `LIST_HEAD(DnsQuery, dns_queries);`
  - `manager_new` (function, line 174) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 176) `Manager* manager_free(Manager *m);`
  - `manager_start` (function, line 177) `int manager_start(Manager *m);`
  - `manager_find_mtu` (function, line 179) `uint32_t manager_find_mtu(Manager *m);`
  - `manager_monitor_send` (function, line 181) `int manager_monitor_send(Manager *m, DnsQuery *q);`
  - `sendmsg_loop` (function, line 183) `int sendmsg_loop(int fd, struct msghdr *mh, int flags);`
  - `manager_write` (function, line 185) `int manager_write(Manager *m, int fd, DnsPacket *p);`
  - `manager_send` (function, line 186) `int manager_send(Manager *m, int fd, int ifindex, int family, const union in_addr_union *destination, uint16_t port, const union in_addr_union *source, DnsPacket *p);`
  - `manager_recv` (function, line 187) `int manager_recv(Manager *m, int fd, DnsProtocol protocol, DnsPacket **ret);`
  - `manager_find_ifindex` (function, line 188) `int manager_find_ifindex(Manager *m, int family, const union in_addr_union *in_addr);`
  - `manager_find_link_address` (function, line 190) `LinkAddress* manager_find_link_address(Manager *m, int family, const union in_addr_union *in_addr);`
  - `manager_refresh_rrs` (function, line 191) `void manager_refresh_rrs(Manager *m);`
  - `manager_next_hostname` (function, line 193) `int manager_next_hostname(Manager *m);`
  - `manager_packet_from_local_address` (function, line 194) `bool manager_packet_from_local_address(Manager *m, DnsPacket *p);`
  - `manager_packet_from_our_transaction` (function, line 196) `bool manager_packet_from_our_transaction(Manager *m, DnsPacket *p);`
  - `manager_find_scope_from_protocol` (function, line 197) `DnsScope* manager_find_scope_from_protocol(Manager *m, int ifindex, DnsProtocol protocol, int family);`
  - `assert` (function, line 201) `assert(m);`
  - `manager_verify_all` (function, line 205) `void manager_verify_all(Manager *m);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 207) `DEFINE_TRIVIAL_CLEANUP_FUNC(Manager*, manager_free);`
  - `manager_is_own_hostname` (function, line 212) `int manager_is_own_hostname(Manager *m, const char *name);`
  - `manager_compile_dns_servers` (function, line 214) `int manager_compile_dns_servers(Manager *m, OrderedSet **servers);`
  - `manager_compile_search_domains` (function, line 216) `int manager_compile_search_domains(Manager *m, OrderedSet **domains, int filter_route);`
  - `manager_get_dnssec_mode` (function, line 217) `DnssecMode manager_get_dnssec_mode(Manager *m);`
  - `manager_dnssec_supported` (function, line 219) `bool manager_dnssec_supported(Manager *m);`
  - `manager_get_dns_over_tls_mode` (function, line 220) `DnsOverTlsMode manager_get_dns_over_tls_mode(Manager *m);`
  - `manager_dnssec_verdict` (function, line 222) `void manager_dnssec_verdict(Manager *m, DnssecVerdict verdict, const DnsResourceKey *key);`
  - `manager_routable` (function, line 224) `bool manager_routable(Manager *m);`
  - `manager_flush_caches` (function, line 226) `void manager_flush_caches(Manager *m, int log_level);`
  - `manager_reset_server_features` (function, line 228) `void manager_reset_server_features(Manager *m);`
  - `manager_cleanup_saved_user` (function, line 229) `void manager_cleanup_saved_user(Manager *m);`
  - `manager_next_dnssd_names` (function, line 231) `bool manager_next_dnssd_names(Manager *m);`
  - `manager_server_is_stub` (function, line 233) `bool manager_server_is_stub(Manager *m, DnsServer *s);`
  - `socket_disable_pmtud` (function, line 235) `int socket_disable_pmtud(int fd, int af);`
  - `dns_manager_dump_statistics_json` (function, line 237) `int dns_manager_dump_statistics_json(Manager *m, sd_json_variant **ret);`
  - `dns_manager_reset_statistics` (function, line 239) `void dns_manager_reset_statistics(Manager *m);`
  - `manager_dump_dns_configuration_json` (function, line 241) `int manager_dump_dns_configuration_json(Manager *m, sd_json_variant **ret);`
  - `manager_send_dns_configuration_changed` (function, line 243) `int manager_send_dns_configuration_changed(Manager *m, Link *l, bool reset);`
  - `manager_start_dns_configuration_monitor` (function, line 244) `int manager_start_dns_configuration_monitor(Manager *m);`
  - `manager_stop_dns_configuration_monitor` (function, line 246) `void manager_stop_dns_configuration_monitor(Manager *m);`
  - `MANAGER_SEARCH_DOMAINS_MAX` (macro, line 16) `#define MANAGER_SEARCH_DOMAINS_MAX`
  - `MANAGER_DNS_SERVERS_MAX` (macro, line 18) `#define MANAGER_DNS_SERVERS_MAX`
  - `EXTRA_CMSG_SPACE` (macro, line 211) `#define EXTRA_CMSG_SPACE`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-dns-trust-anchor.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-forward.h`, `src/shared/common-signal.h`, `src/shared/resolve-util.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-socket-graveyard.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-varlink.c`, `src/resolve/resolved.c`, `src/resolve/test-dns-query.c`, `src/resolve/test-dns-search-domain.c`, `src/resolve/test-dns-synthesize.c`, `src/resolve/test-dns-zone.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-link.c`, `src/resolve/test-resolved-stream.c`

## src/resolve/resolved-mdns.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_mdns_stop` (function, line 24) `void manager_mdns_stop(Manager *m)`
  - `manager_mdns_maybe_stop` (function, line 34) `void manager_mdns_maybe_stop(Manager *m)`
  - `manager_mdns_start` (function, line 47) `int manager_mdns_start(Manager *m)`
  - `mdns_rr_compare` (function, line 79) `static int mdns_rr_compare(DnsResourceRecord * const *a, DnsResourceRecord * const *b)`
  - `proposed_rrs_cmp` (function, line 116) `static int proposed_rrs_cmp(DnsResourceRecord **x, unsigned x_size, DnsResourceRecord **y, unsign...`
  - `mdns_packet_extract_matching_rrs` (function, line 130) `static int mdns_packet_extract_matching_rrs(DnsPacket *p, DnsResourceKey *key, DnsResourceRecord ...`
  - `DNS_ANSWER_FOREACH` (function, line 143) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 164) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `mdns_do_tiebreak` (function, line 182) `static int mdns_do_tiebreak(DnsResourceKey *key, DnsAnswer *answer, DnsPacket *p)`
  - `mdns_should_reply_using_unicast` (function, line 208) `static bool mdns_should_reply_using_unicast(DnsPacket *p)`
  - `sender_on_local_subnet` (function, line 237) `static bool sender_on_local_subnet(DnsScope *s, DnsPacket *p)`
  - `LIST_FOREACH` (function, line 245) `LIST_FOREACH(addresses, a, s->link->addresses)`
  - `mdns_scope_process_query` (function, line 261) `static int mdns_scope_process_query(DnsScope *s, DnsPacket *p)`
  - `DNS_QUESTION_FOREACH` (function, line 291) `DNS_QUESTION_FOREACH(key, p->question)`
  - `DNS_ANSWER_FOREACH` (function, line 313) `DNS_ANSWER_FOREACH(rr, answer)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 338) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `mdns_goodbye_callback` (function, line 373) `static int mdns_goodbye_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_mdns_packet` (function, line 404) `static int on_mdns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `DNS_ANSWER_FOREACH` (function, line 452) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `LIST_FOREACH` (function, line 506) `LIST_FOREACH(transactions_by_scope, t, scope->transactions)`
  - `manager_mdns_ipv4_fd` (function, line 552) `int manager_mdns_ipv4_fd(Manager *m)`
  - `manager_mdns_ipv6_fd` (function, line 627) `int manager_mdns_ipv6_fd(Manager *m)`
  - `assert` (function, line 26) `assert(m);`
  - `log_warning` (function, line 71) `eaddrinuse: log_warning("Another mDNS responder prohibits binding the socket to the same port. Turning off mDNS support.");`
  - `log_warning_errno` (function, line 98) `log_warning_errno(r, "Can't wire-format RR: %m");`
  - `CMP` (function, line 113) `return CMP(DNS_RESOURCE_RECORD_RDATA_SIZE(x), DNS_RESOURCE_RECORD_RDATA_SIZE(y));`
  - `assert_return` (function, line 140) `assert_return(DNS_PACKET_NSCOUNT(p) > 0, -EINVAL);`
  - `typesafe_qsort` (function, line 176) `typesafe_qsort(list, size, mdns_rr_compare);`
  - `log_debug` (function, line 288) `log_debug("Sender wants a unicast reply, but is not on a local subnet. Ignoring.");`
  - `dns_cache_prune` (function, line 382) `dns_cache_prune(&scope->cache);`
  - `dns_scope_check_conflicts` (function, line 450) `dns_scope_check_conflicts(scope, p);`
  - `dns_cache_put` (function, line 488) `dns_cache_put( &scope->cache, scope->manager->enable_cache, DNS_PROTOCOL_MDNS, /* key= */ NULL, dns_packet_rcode(p), p->answer, /* full_packet= */ NULL, /* query_flags= */ false, _DNSSEC_RESULT_INVALI`
  - `dns_transaction_process_reply` (function, line 519) `dns_transaction_process_reply(t, p, false);`
  - `log_debug_errno` (function, line 544) `log_debug_errno(r, "mDNS query processing failed: %m");`
  - `CLEAR_CACHE_FLUSH` (macro, line 22) `#define CLEAR_CACHE_FLUSH(x)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-mdns.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-mdns.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_mdns_ipv4_fd` (function, line 8) `int manager_mdns_ipv4_fd(Manager *m);`
  - `manager_mdns_ipv6_fd` (function, line 10) `int manager_mdns_ipv6_fd(Manager *m);`
  - `manager_mdns_stop` (function, line 11) `void manager_mdns_stop(Manager *m);`
  - `manager_mdns_maybe_stop` (function, line 13) `void manager_mdns_maybe_stop(Manager *m);`
  - `manager_mdns_start` (function, line 14) `int manager_mdns_start(Manager *m);`
  - `MDNS_PORT` (macro, line 5) `#define MDNS_PORT`
  - `MDNS_ANNOUNCE_DELAY` (macro, line 7) `#define MDNS_ANNOUNCE_DELAY`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`

## src/resolve/resolved-resolv-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_check_resolv_conf` (function, line 25) `int manager_check_resolv_conf(const Manager *m)`
  - `file_is_our_own` (function, line 53) `static bool file_is_our_own(const struct stat *st)`
  - `FOREACH_STRING` (function, line 56) `FOREACH_STRING(path,
                       PRIVATE_UPLINK_RESOLV_CONF,
                       PR...`
  - `manager_read_resolv_conf` (function, line 72) `int manager_read_resolv_conf(Manager *m)`
  - `write_resolv_conf_server` (function, line 202) `static void write_resolv_conf_server(DnsServer *s, FILE *f, unsigned *count)`
  - `write_resolv_conf_search` (function, line 237) `static void write_resolv_conf_search(
                OrderedSet *domains,
                FILE *f)`
  - `ORDERED_SET_FOREACH` (function, line 247) `ORDERED_SET_FOREACH(domain, domains)`
  - `write_uplink_resolv_conf_contents` (function, line 255) `static int write_uplink_resolv_conf_contents(FILE *f, OrderedSet *dns, OrderedSet *domains)`
  - `write_stub_resolv_conf_contents` (function, line 293) `static int write_stub_resolv_conf_contents(FILE *f, OrderedSet *dns, OrderedSet *domains)`
  - `manager_write_resolv_conf` (function, line 326) `int manager_write_resolv_conf(Manager *m)`
  - `resolv_conf_mode` (function, line 391) `int resolv_conf_mode(void)`
  - `assert` (function, line 28) `assert(m);`
  - `log_warning_errno` (function, line 40) `return log_warning_errno(errno, "Failed to stat /etc/resolv.conf: %m");`
  - `dns_server_mark_all` (function, line 119) `dns_server_mark_all(m->dns_servers);`
  - `dns_search_domain_mark_all` (function, line 121) `dns_search_domain_mark_all(m->search_domains);`
  - `log_error_errno` (function, line 129) `log_error_errno(r, "Failed to read /etc/resolv.conf: %m");`
  - `log_syntax` (function, line 159) `log_syntax(NULL, LOG_DEBUG, "/etc/resolv.conf", n, 0, "Ignoring resolv.conf line: %s", line);`
  - `dns_server_unlink_marked` (function, line 168) `dns_server_unlink_marked(m->dns_servers);`
  - `dns_search_domain_unlink_marked` (function, line 169) `dns_search_domain_unlink_marked(m->search_domains);`
  - `implementations` (function, line 173) `* network managing implementations (like NetworkManager), * that when connecting to a VPN place both the VPN DNS * servers and the local ones in /etc/resolv.conf. Without * resetting the DNS server to`
  - `dns_server_reset_features_all` (function, line 193) `dns_server_reset_features_all(m->dns_servers);`
  - `dns_server_unlink_all` (function, line 196) `clear: dns_server_unlink_all(m->dns_servers);`
  - `dns_search_domain_unlink_all` (function, line 199) `dns_search_domain_unlink_all(m->search_domains);`
  - `log_warning` (function, line 211) `log_warning("Out of memory, or invalid DNS address. Ignoring server.");`
  - `log_debug` (function, line 218) `log_debug("DNS server %s with non-standard UDP port number, suppressing from generated resolv.conf.", dns_server_string(s));`
  - `it` (function, line 224) `* domains to it (which is a privacy violation, will most probably fail anyway, and adds unnecessary load) */ scope = dns_server_scope(s);`
  - `fprintf` (function, line 234) `fprintf(f, "nameserver %s\n", dns_server_string(s));`
  - `fputs` (function, line 245) `fputs("search", f);`
  - `fputc` (function, line 249) `fputc(' ', f);`
  - `fflush_and_check` (function, line 290) `return fflush_and_check(f);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/tmpfile-util-label.h`

## src/resolve/resolved-resolv-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResolvConfMode` (enum, line 10)
  - `manager_check_resolv_conf` (function, line 5) `int manager_check_resolv_conf(const Manager *m);`
  - `manager_read_resolv_conf` (function, line 7) `int manager_read_resolv_conf(Manager *m);`
  - `manager_write_resolv_conf` (function, line 8) `int manager_write_resolv_conf(Manager *m);`
  - `resolv_conf_mode` (function, line 19) `int resolv_conf_mode(void);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 21) `DECLARE_STRING_TABLE_LOOKUP(resolv_conf_mode, ResolvConfMode);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved.c`

## src/resolve/resolved-socket-graveyard.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_socket_graveyard_process` (function, line 23) `* whenever any code runs manager_socket_graveyard_process() — which the DNS transaction code does...`
  - `manager_socket_graveyard_process` (function, line 52) `void manager_socket_graveyard_process(Manager *m)`
  - `manager_socket_graveyard_clear` (function, line 70) `void manager_socket_graveyard_clear(Manager *m)`
  - `on_io_event` (function, line 77) `static int on_io_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_socket_graveyard_make_room` (function, line 88) `static void manager_socket_graveyard_make_room(Manager *m)`
  - `manager_add_socket_to_graveyard` (function, line 95) `int manager_add_socket_to_graveyard(Manager *m, int fd)`
  - `assert` (function, line 31) `assert(g->manager->n_socket_graveyard > 0);`
  - `LIST_REMOVE` (function, line 36) `LIST_REMOVE(graveyard, g->manager->socket_graveyard, g);`
  - `log_debug` (function, line 44) `log_debug("Closing graveyard socket fd %i", sd_event_source_get_io_fd(g->io_event_source));`
  - `sd_event_source_disable_unref` (function, line 45) `sd_event_source_disable_unref(g->io_event_source);`
  - `mfree` (function, line 47) `return mfree(g);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 50) `DEFINE_TRIVIAL_CLEANUP_FUNC(SocketGraveyard*, socket_graveyard_free);`
  - `socket_graveyard_free` (function, line 66) `socket_graveyard_free(g);`
  - `LIST_PREPEND` (function, line 113) `LIST_PREPEND(graveyard, m->socket_graveyard, g);`
  - `assert_se` (function, line 119) `assert_se(sd_event_now(m->event, CLOCK_BOOTTIME, &g->deadline) >= 0);`
  - `TAKE_PTR` (function, line 134) `TAKE_PTR(g);`
  - `SOCKET_GRAVEYARD_USEC` (macro, line 10) `#define SOCKET_GRAVEYARD_USEC`
  - `SOCKET_GRAVEYARD_MAX` (macro, line 12) `#define SOCKET_GRAVEYARD_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/fundamental/assert-fundamental.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-socket-graveyard.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-socket-graveyard.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketGraveyard` (struct, line 7)
  - `LIST_FIELDS` (function, line 11) `LIST_FIELDS(SocketGraveyard, graveyard);`
  - `manager_socket_graveyard_process` (function, line 13) `void manager_socket_graveyard_process(Manager *m);`
  - `manager_socket_graveyard_clear` (function, line 15) `void manager_socket_graveyard_clear(Manager *m);`
  - `manager_add_socket_to_graveyard` (function, line 16) `int manager_add_socket_to_graveyard(Manager *m, int fd);`
- Depends on: `src/basic/list.h`, `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-socket-graveyard.c`

## src/resolve/resolved-static-records.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_static_record_file_item` (function, line 49) `static int load_static_record_file_item(sd_json_variant *rj, Hashmap **records)`
  - `load_static_record_file` (function, line 76) `static int load_static_record_file(const ConfFile *cf, Hashmap **records, Set **stats)`
  - `manager_static_records_read` (function, line 133) `static int manager_static_records_read(Manager *m)`
  - `FOREACH_ARRAY` (function, line 167) `FOREACH_ARRAY(f, files, n_files)
                        if (!set_contains(m->static_records_stat...`
  - `manager_static_records_lookup` (function, line 192) `int manager_static_records_lookup(Manager *m, DnsQuestion *q, DnsAnswer **answer)`
  - `manager_static_records_flush` (function, line 219) `void manager_static_records_flush(Manager *m)`
  - `delegation` (function, line 30) `* regarding delegation (i.e. the RRs defined here have no effect on subdomains), which is probably nicer for * one-off mappings of domains to specific resources. Or in other words, this is supposed to`
  - `_cleanup_` (function, line 57) `_cleanup_(dns_answer_unrefp) DnsAnswer *a = hashmap_remove(*records, dns_resource_key_name(rr->key));`
  - `TAKE_PTR` (function, line 70) `TAKE_PTR(a);`
  - `log_debug` (function, line 72) `log_debug("Added static resource record: %s", dns_resource_record_to_string(rr));`
  - `assert` (function, line 79) `assert(cf);`
  - `log_warning_errno` (function, line 100) `log_warning_errno(r, "Failed to open '%s', skipping: %m", cf->result);`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 118) `JSON_VARIANT_ARRAY_FOREACH(i, j) RET_GATHER(ret, load_static_record_file_item(i, records));`
  - `log_warning` (function, line 127) `log_warning("JSON file '%s' contains neither array nor object, skipping.", cf->result);`
  - `assert_se` (function, line 138) `assert_se(sd_event_now(m->event, CLOCK_BOOTTIME, &ts) >= 0);`
  - `CLEANUP_ARRAY` (function, line 148) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `CONF_PATHS_NULSTR` (function, line 154) `CONF_PATHS_NULSTR("systemd/resolve/static.d/"), &files, &n_files);`
  - `hashmap_free` (function, line 183) `hashmap_free(m->static_records);`
  - `set_free` (function, line 186) `set_free(m->static_records_stat);`
  - `STATIC_RECORDS_RECHECK_USEC` (macro, line 40) `#define STATIC_RECORDS_RECHECK_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-static-records.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/systemd/sd-json.h`

## src/resolve/resolved-static-records.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_static_records_flush` (function, line 5) `void manager_static_records_flush(Manager *m);`
  - `manager_static_records_lookup` (function, line 7) `int manager_static_records_lookup(Manager *m, DnsQuestion* q, DnsAnswer **answer);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-static-records.c`

## src/resolve/resolved-timeouts.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_transaction_attempts_max` (function, line 34) `static inline unsigned dns_transaction_attempts_max(DnsProtocol p, uint64_t query_flags)`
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
  - `resolve_system_hostname` (function, line 12) `int resolve_system_hostname(char **full_hostname, char **first_label)`
  - `assert` (function, line 44) `assert(utf8_is_valid(utf8));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/utf8.h`, `src/resolve/resolved-util.h`, `src/shared/dns-domain.h`, `src/shared/hostname-setup.h`, `src/shared/idn-util.h`

## src/resolve/resolved-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolve_system_hostname` (function, line 3) `int resolve_system_hostname(char **full_hostname, char **first_label);`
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
  - `lookup_parameters_destroy` (function, line 61) `static void lookup_parameters_destroy(LookupParameters *p)`
  - `dns_query_new_for_varlink` (function, line 67) `static int dns_query_new_for_varlink(
                Manager *m,
                DnsQuery **ret,...`
  - `reply_query_state` (function, line 85) `static int reply_query_state(DnsQuery *q)`
  - `vl_on_disconnect` (function, line 156) `static void vl_on_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `vl_on_notification_disconnect` (function, line 181) `static void vl_on_notification_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `find_addr_records` (function, line 204) `static int find_addr_records(
                sd_json_variant **array,
                DnsQuestio...`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 213) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_hostname_complete` (function, line 253) `static void vl_method_resolve_hostname_complete(DnsQuery *query)`
  - `parse_as_address` (function, line 303) `static int parse_as_address(sd_varlink *link, LookupParameters *p)`
  - `vl_method_resolve_hostname` (function, line 341) `static int vl_method_resolve_hostname(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_resolve_address_complete` (function, line 411) `static void vl_method_resolve_address_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 436) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_address` (function, line 471) `static int vl_method_resolve_address(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `append_txt` (function, line 534) `static int append_txt(sd_json_variant **txt, DnsResourceRecord *rr)`
  - `LIST_FOREACH` (function, line 544) `LIST_FOREACH(items, i, rr->txt.items)`
  - `append_srv` (function, line 562) `static int append_srv(
                DnsQuery *q,
                DnsResourceRecord *rr,
      ...`
  - `LIST_FOREACH` (function, line 584) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 600) `DNS_ANSWER_FOREACH(zz, aux->answer)`
  - `LIST_FOREACH` (function, line 648) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `take_vl_link_aux_query` (function, line 681) `static sd_varlink* take_vl_link_aux_query(DnsQuery *aux)`
  - `resolve_service_all_complete` (function, line 691) `static void resolve_service_all_complete(DnsQuery *query)`
  - `LIST_FOREACH` (function, line 711) `LIST_FOREACH(auxiliary_queries, aux, q->auxiliary_queries)`
  - `DNS_ANSWER_FOREACH` (function, line 759) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `DNS_ANSWER_FOREACH` (function, line 779) `DNS_ANSWER_FOREACH(rr, q->answer)`
  - `resolve_service_hostname_complete` (function, line 819) `static void resolve_service_hostname_complete(DnsQuery *q)`
  - `resolve_service_hostname` (function, line 839) `static int resolve_service_hostname(DnsQuery *q, DnsResourceRecord *rr, int ifindex)`
  - `vl_method_resolve_service_complete` (function, line 883) `static void vl_method_resolve_service_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 909) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_service` (function, line 954) `static int vl_method_resolve_service(sd_varlink* link, sd_json_variant* parameters, sd_varlink_me...`
  - `vl_method_resolve_record_complete` (function, line 1041) `static void vl_method_resolve_record_complete(DnsQuery *query)`
  - `DNS_ANSWER_FOREACH_IFINDEX` (function, line 1069) `DNS_ANSWER_FOREACH_IFINDEX(rr, ifindex, q->answer)`
  - `vl_method_resolve_record` (function, line 1110) `static int vl_method_resolve_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `verify_polkit` (function, line 1184) `static int verify_polkit(sd_varlink *link, sd_json_variant *parameters, const char *action)`
  - `vl_method_browse_services` (function, line 1202) `static int vl_method_browse_services(sd_varlink* link, sd_json_variant* parameters, sd_varlink_me...`
  - `vl_method_subscribe_query_results` (function, line 1234) `static int vl_method_subscribe_query_results(sd_varlink *link, sd_json_variant *parameters, sd_va...`
  - `vl_method_dump_cache` (function, line 1260) `static int vl_method_dump_cache(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `LIST_FOREACH` (function, line 1271) `LIST_FOREACH(scopes, s, m->dns_scopes)`
  - `dns_server_dump_state_to_json_list` (function, line 1292) `static int dns_server_dump_state_to_json_list(DnsServer *server, sd_json_variant **list)`
  - `vl_method_dump_server_state` (function, line 1306) `static int vl_method_dump_server_state(sd_varlink *link, sd_json_variant *parameters, sd_varlink_...`
  - `LIST_FOREACH` (function, line 1316) `LIST_FOREACH(servers, server, m->dns_servers)`
  - `LIST_FOREACH` (function, line 1322) `LIST_FOREACH(servers, server, m->fallback_dns_servers)`
  - `HASHMAP_FOREACH` (function, line 1328) `HASHMAP_FOREACH(l, m->links)
                LIST_FOREACH(servers, server, l->dns_servers)`
  - `vl_method_dump_statistics` (function, line 1344) `static int vl_method_dump_statistics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `vl_method_reset_statistics` (function, line 1362) `static int vl_method_reset_statistics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_subscribe_dns_configuration` (function, line 1375) `static int vl_method_subscribe_dns_configuration(sd_varlink *link, sd_json_variant *parameters, s...`
  - `vl_method_dump_dns_configuration` (function, line 1411) `static int vl_method_dump_dns_configuration(sd_varlink *link, sd_json_variant *parameters, sd_var...`
  - `varlink_monitor_server_init` (function, line 1434) `static int varlink_monitor_server_init(Manager *m)`
  - `varlink_main_server_init` (function, line 1484) `static int varlink_main_server_init(Manager *m)`
  - `manager_varlink_init` (function, line 1539) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 1553) `void manager_varlink_done(Manager *m)`
  - `assert` (function, line 63) `assert(p);`
  - `iovec_done` (function, line 64) `iovec_done(&p->address);`
  - `sd_varlink_error` (function, line 92) `case DNS_TRANSACTION_NO_SERVERS: return sd_varlink_error(q->varlink_request, "io.systemd.Resolve.NoNameServers", NULL);`
  - `sd_varlink_error_errno` (function, line 104) `case DNS_TRANSACTION_ERRNO: return sd_varlink_error_errno(q->varlink_request, q->answer_errno);`
  - `sd_varlink_errorbo` (function, line 110) `case DNS_TRANSACTION_DNSSEC_FAILED: return sd_varlink_errorbo(q->varlink_request, "io.systemd.Resolve.DNSSECValidationFailed", SD_JSON_BUILD_PAIR_STRING("result", dnssec_result_to_string(q->answer_dns`
  - `assert_not_reached` (function, line 147) `case DNS_TRANSACTION_NULL: case DNS_TRANSACTION_PENDING: case DNS_TRANSACTION_VALIDATING: case DNS_TRANSACTION_SUCCESS: default: assert_not_reached();`
  - `dns_service_browser_unref` (function, line 169) `dns_service_browser_unref(sb);`
  - `log_debug` (function, line 177) `log_debug("Client of active query vanished, aborting query.");`
  - `dns_query_complete` (function, line 179) `dns_query_complete(q, DNS_TRANSACTION_ABORTED);`
  - `sd_varlink_unref` (function, line 191) `sd_varlink_unref(removed_link);`
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 237) `SD_JSON_BUILD_PAIR_CONDITION(ifindex > 0, "ifindex", SD_JSON_BUILD_INTEGER(ifindex)), SD_JSON_BUILD_PAIR_INTEGER("family", family), SD_JSON_BUILD_PAIR_BYTE_ARRAY("address", p, FAMILY_ADDRESS_SIZE(fami`
  - `TAKE_PTR` (function, line 274) `TAKE_PTR(q);`
  - `SD_JSON_BUILD_PAIR_VARIANT` (function, line 294) `SD_JSON_BUILD_PAIR_VARIANT("addresses", array), SD_JSON_BUILD_PAIR_STRING("name", normalized), SD_JSON_BUILD_PAIR_INTEGER("flags", dns_query_reply_flags_make(q)));`
  - `log_full_errno` (function, line 299) `log_full_errno(ERRNO_IS_DISCONNECT(r) ? LOG_DEBUG : LOG_ERR, r, "Failed to send hostname reply: %m");`
  - `sd_varlink_replybo` (function, line 328) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR("addresses", SD_JSON_BUILD_ARRAY( SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_CONDITION(ifindex > 0, "ifindex", SD_JSON_BUILD_INTEGER(ifindex)), SD_JSO`
  - `sd_varlink_set_userdata` (function, line 400) `sd_varlink_set_userdata(link, q);`
  - `memcpy` (function, line 511) `memcpy(&a, p.address.iov_base, p.address.iov_len);`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 627) `SD_JSON_BUILD_PAIR_UNSIGNED("priority", rr->srv.priority), SD_JSON_BUILD_PAIR_UNSIGNED("weight", rr->srv.weight), SD_JSON_BUILD_PAIR_UNSIGNED("port", rr->srv.port), SD_JSON_BUILD_PAIR_STRING("hostname`
  - `log_error_errno` (function, line 815) `log_error_errno(r, "Failed to resolve service: %m");`
  - `_cleanup_` (function, line 1155) `_cleanup_(dns_question_unrefp) DnsQuestion *question = dns_question_new(1);`
  - `varlink_verify_polkit_async` (function, line 1194) `return varlink_verify_polkit_async( link, m->bus, action, /* details= */ NULL, &m->polkit_registry);`
  - `sd_varlink_ref` (function, line 1254) `sd_varlink_ref(link);`
  - `sd_json_variant_append_array` (function, line 1303) `return sd_json_variant_append_array(list, j);`
  - `sd_varlink_replyb` (function, line 1359) `return sd_varlink_replyb(link, SD_JSON_BUILD_VARIANT(j));`
  - `dns_manager_reset_statistics` (function, line 1370) `dns_manager_reset_statistics(m);`
  - `log_debug_errno` (function, line 1408) `return log_debug_errno(r, "Failed to subscribe client to DNS configuration monitor: %m");`
  - `dns_server_reset_accessible_all` (function, line 1423) `dns_server_reset_accessible_all(m->dns_servers);`
  - `sd_varlink_reply` (function, line 1431) `return sd_varlink_reply(link, configuration);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/resolve/resolved-dns-browse-services.h`, `src/resolve/resolved-dns-dnssec.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-varlink.h`, `src/shared/bus-polkit.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/socket-netlink.h`, `src/shared/varlink-io.systemd.Resolve.Monitor.h`, `src/shared/varlink-io.systemd.Resolve.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`

## src/resolve/resolved-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 5) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
- Depends on: `src/resolve/resolved-forward.h`
- Imported by: `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`

## src/resolve/resolved.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 21) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 26) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 31) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 37) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 89) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/capability-util.h`, `src/basic/log.h`, `src/basic/user-util.h`, `src/resolve/resolved-bus.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-resolv-conf.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`

## src/resolve/test-dns-answer.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 79) `TEST(dns_answer_match_key_multiple)`
  - `TEST` (function, line 178) `TEST(dns_answer_find_soa_multi)`
  - `prepare_answer` (function, line 285) `static DnsAnswer* prepare_answer(void)`
  - `STRV_FOREACH` (function, line 292) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 302) `TEST(dns_answer_remove_by_key)`
  - `STRV_FOREACH` (function, line 328) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 344) `TEST(dns_answer_remove_by_rr)`
  - `STRV_FOREACH` (function, line 350) `STRV_FOREACH(h, hosts)`
  - `TEST` (function, line 373) `TEST(dns_answer_remove_by_answer_keys)`
  - `ASSERT_NOT_NULL` (function, line 17) `ASSERT_NOT_NULL(answer = dns_answer_new(0));`
  - `ASSERT_OK_POSITIVE` (function, line 22) `ASSERT_OK_POSITIVE(dns_answer_add(answer, rr, 1, DNS_ANSWER_CACHEABLE, /* rrsig= */ NULL));`
  - `ASSERT_TRUE` (function, line 23) `ASSERT_TRUE(dns_answer_contains(answer, rr));`
  - `ASSERT_EQ` (function, line 42) `ASSERT_EQ(dns_answer_size(answer), 1u);`
  - `dns_resource_key_unref` (function, line 52) `dns_resource_key_unref(key);`
  - `ASSERT_OK_ZERO` (function, line 61) `ASSERT_OK_ZERO(dns_answer_match_key(answer, key, /* ret_flags= */ NULL));`
  - `ASSERT_ERROR` (function, line 76) `ASSERT_ERROR(dns_answer_match_key(answer, key, /* ret_flags= */ NULL), EINVAL);`
  - `dns_resource_record_unref` (function, line 90) `dns_resource_record_unref(rr);`
  - `ASSERT_NULL` (function, line 131) `ASSERT_NULL(rr);`
  - `ASSERT_PTR_EQ` (function, line 174) `ASSERT_PTR_EQ(rr, POINTER_MAX);`
  - `ASSERT_OK` (function, line 219) `ASSERT_OK(dns_answer_merge(a, a, &ret));`
  - `TAKE_PTR` (function, line 299) `return TAKE_PTR(answer);`
  - `_cleanup_` (function, line 304) `_cleanup_(dns_answer_unrefp) DnsAnswer *answer = prepare_answer();`
  - `dns_answer_dump` (function, line 643) `dns_answer_dump(answer, f);`
  - `dns_answer_order_by_scope` (function, line 684) `dns_answer_order_by_scope(answer, /* prefer_link_local= */ true);`
  - `memstream_done` (function, line 695) `memstream_done(&ms);`
  - `DEFINE_TEST_MAIN` (function, line 707) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/memstream-util.h`, `src/basic/strv.h`, `src/shared/dns-answer.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-cache.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PutArgs` (struct, line 27)
  - `cache_mode` (type_alias, line 26) `typedef struct PutArgs { DnsCacheMode cache_mode;`
  - `new_cache` (function, line 22) `static DnsCache new_cache(void)`
  - `mk_put_args` (function, line 41) `static PutArgs mk_put_args(void)`
  - `cache_put` (function, line 61) `static int cache_put(DnsCache *cache, PutArgs *args)`
  - `dns_cache_unrefp` (function, line 80) `static void dns_cache_unrefp(DnsCache *cache)`
  - `put_args_unrefp` (function, line 84) `static void put_args_unrefp(PutArgs *args)`
  - `checked_strdup` (function, line 92) `static char* checked_strdup(const char *str)`
  - `answer_add_a` (function, line 98) `static void answer_add_a(PutArgs *args, DnsResourceKey *key, int addr, int ttl, DnsAnswerFlags fl...`
  - `answer_add_cname` (function, line 108) `static void answer_add_cname(PutArgs *args, DnsResourceKey *key, const char *alias, int ttl, DnsA...`
  - `answer_add_opt` (function, line 118) `static void answer_add_opt(PutArgs *args, DnsResourceKey *key, int ttl, DnsAnswerFlags flags)`
  - `TEST` (function, line 150) `TEST(dns_a_success_non_matching_type_is_cached)`
  - `TEST` (function, line 167) `TEST(dns_a_success_non_matching_name_is_cached)`
  - `TEST` (function, line 184) `TEST(dns_a_success_mdns_no_key_is_cached)`
  - `TEST` (function, line 200) `TEST(dns_a_success_mdns_update_existing)`
  - `TEST` (function, line 226) `TEST(dns_a_success_mdns_zero_ttl_removes_existing)`
  - `TEST` (function, line 252) `TEST(dns_a_success_mdns_same_key_different_payloads)`
  - `TEST` (function, line 276) `TEST(dns_a_success_escaped_key_returns_error)`
  - `TEST` (function, line 293) `TEST(dns_a_success_empty_answer_is_not_cached)`
  - `TEST` (function, line 305) `TEST(dns_a_success_any_class_is_not_cached)`
  - `TEST` (function, line 318) `TEST(dns_a_success_any_type_not_cached)`
  - `TEST` (function, line 331) `TEST(dns_a_success_opt_not_cached)`
  - `TEST` (function, line 344) `TEST(dns_a_nxdomain_is_cached)`
  - `TEST` (function, line 357) `TEST(dns_a_nxdomain_no_soa_not_cached)`
  - `TEST` (function, line 369) `TEST(dns_a_nxdomain_any_class_is_not_cached)`
  - `TEST` (function, line 382) `TEST(dns_a_nxdomain_any_type_not_cached)`
  - `TEST` (function, line 395) `TEST(dns_a_nxdomain_opt_not_cached)`
  - `TEST` (function, line 408) `TEST(dns_a_servfail_is_cached)`
  - `TEST` (function, line 420) `TEST(dns_a_refused_is_not_cached)`
  - `TEST` (function, line 432) `TEST(dns_a_success_zero_ttl_is_not_cached)`
  - `TEST` (function, line 445) `TEST(dns_a_success_zero_ttl_removes_existing_entry)`
  - `TEST` (function, line 466) `TEST(dns_a_success_not_cacheable_is_not_cached)`
  - `TEST` (function, line 479) `TEST(dns_a_to_cname_success_is_cached)`
  - `TEST` (function, line 496) `TEST(dns_a_to_cname_success_escaped_name_returns_error)`
  - `TEST` (function, line 539) `TEST(dns_cache_lookup_success)`
  - `TEST` (function, line 576) `TEST(dns_cache_lookup_clamp_ttl)`
  - `TEST` (function, line 613) `TEST(dns_cache_lookup_returns_most_recent_response)`
  - `TEST` (function, line 663) `TEST(dns_cache_lookup_retains_multiple_answers_from_one_response)`
  - `TEST` (function, line 708) `TEST(dns_cache_lookup_nxdomain)`
  - `TEST` (function, line 751) `TEST(dns_cache_lookup_any_always_misses)`
  - `TEST` (function, line 782) `TEST(dns_cache_lookup_mdns_multiple_shared_responses_are_cached)`
  - `TEST` (function, line 838) `TEST(dns_cache_lookup_mdns_multiple_unshared_responses_are_not_cached)`
  - `TEST` (function, line 953) `TEST(dns_cache_check_conflicts_same_key_different_owner)`
  - `TEST` (function, line 970) `TEST(dns_cache_check_conflicts_different_key)`
  - `TEST` (function, line 1042) `TEST(dns_cache_export_shared_to_packet_multi)`
  - `check_dump_contents` (function, line 1134) `static void check_dump_contents(FILE *f, const char **expected, size_t n)`
  - `TEST` (function, line 1152) `TEST(dns_cache_dump_single_a)`
  - `TEST` (function, line 1175) `TEST(dns_cache_dump_a_with_cname)`
  - `ASSERT_NOT_NULL` (function, line 57) `ASSERT_NOT_NULL(put_args.answer);`
  - `dns_cache_put` (function, line 65) `return dns_cache_put(cache, args->cache_mode, args->protocol, args->key, args->rcode, args->answer, args->full_packet, args->query_flags, args->dnssec_result, args->nsec_ttl, args->owner_family, &args`
  - `dns_cache_flush` (function, line 82) `dns_cache_flush(cache);`
  - `dns_resource_key_unref` (function, line 87) `dns_resource_key_unref(args->key);`
  - `dns_answer_unref` (function, line 89) `dns_answer_unref(args->answer);`
  - `dns_packet_unref` (function, line 90) `dns_packet_unref(args->full_packet);`
  - `dns_answer_add` (function, line 106) `dns_answer_add(args->answer, rr, 1, flags, NULL);`
  - `_cleanup_` (function, line 139) `_cleanup_(dns_cache_unrefp) DnsCache cache = new_cache();`
  - `ASSERT_OK` (function, line 146) `ASSERT_OK(cache_put(&cache, &put_args));`
  - `ASSERT_FALSE` (function, line 148) `ASSERT_FALSE(dns_cache_is_empty(&cache));`
  - `ASSERT_EQ` (function, line 223) `ASSERT_EQ(dns_cache_size(&cache), 1u);`
  - `ASSERT_TRUE` (function, line 249) `ASSERT_TRUE(dns_cache_is_empty(&cache));`
  - `ASSERT_ERROR` (function, line 289) `ASSERT_ERROR(cache_put(&cache, &put_args), EINVAL);`
  - `dns_answer_add_soa` (function, line 352) `dns_answer_add_soa(put_args.answer, "example.com", 3600, 0);`
  - `ASSERT_OK_POSITIVE` (function, line 561) `ASSERT_OK_POSITIVE(dns_cache_lookup(&cache, key, query_flags, &ret_rcode, &ret_answer, &ret_full_packet, &ret_query_flags, NULL));`
  - `dns_resource_record_unref` (function, line 655) `dns_resource_record_unref(rr);`
  - `dns_cache_prune` (function, line 915) `dns_cache_prune(&cache);`
  - `sleep` (function, line 919) `sleep(2);`
  - `dns_packet_new` (function, line 1019) `dns_packet_new(&packet, DNS_PROTOCOL_MDNS, 0, DNS_PACKET_SIZE_MAX);`
  - `ASSERT_NULL` (function, line 1120) `ASSERT_NULL(packet->more->more);`
  - `strcmp` (function, line 1131) `return strcmp(*(const char **)a, *(const char **)b);`
  - `rewind` (function, line 1137) `rewind(f);`
  - `ASSERT_GT` (function, line 1141) `ASSERT_GT(length, 0u);`
  - `qsort` (function, line 1143) `qsort(actual, n, sizeof(char *), cmpstring);`
  - `ASSERT_STREQ` (function, line 1147) `ASSERT_STREQ(actual[i], expected[i]);`
  - `free` (function, line 1150) `free(actual[i]);`
  - `fmkostemp_safe` (function, line 1167) `fmkostemp_safe(p, "r+", &f);`
  - `dns_cache_dump` (function, line 1168) `dns_cache_dump(&cache, f);`
  - `sd_json_variant_unref` (function, line 1250) `sd_json_variant_unref(expected);`
  - `sprintf` (function, line 1252) `sprintf(str, "[192, 168, 1, 127]");`
  - `DEFINE_TEST_MAIN` (function, line 1260) `DEFINE_TEST_MAIN(LOG_DEBUG);`
  - `BY_IDX` (macro, line 128) `#define BY_IDX(json, idx)`
  - `BY_KEY` (macro, line 130) `#define BY_KEY(json, key)`
  - `INTVAL` (macro, line 131) `#define INTVAL(json)`
  - `STRVAL` (macro, line 132) `#define STRVAL(json)`
- Depends on: `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/socket.h`, `src/resolve/resolved-dns-cache.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/resolve-util.h`, `src/shared/resolved-def.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-dns-packet-append.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 43) `TEST(packet_set_flags_dns_checking_disabled)`
  - `TEST` (function, line 62) `TEST(packet_set_flags_llmnr)`
  - `TEST` (function, line 81) `TEST(packet_set_flags_mdns_not_truncated)`
  - `TEST` (function, line 100) `TEST(packet_set_flags_mdns_truncated)`
  - `TEST` (function, line 133) `TEST(packet_new_query_checking_disabled)`
  - `TEST` (function, line 179) `TEST(packet_append_key_single_soa_any_class)`
  - `TEST` (function, line 305) `TEST(packet_append_opt_change_max_udp)`
  - `TEST` (function, line 333) `TEST(packet_append_opt_dnssec_ok)`
  - `TEST` (function, line 361) `TEST(packet_append_opt_rcode)`
  - `TEST` (function, line 389) `TEST(packet_append_opt_nsid)`
  - `TEST` (function, line 421) `TEST(packet_append_key_and_opt)`
  - `TEST` (function, line 461) `TEST(packet_truncate_opt)`
  - `TEST` (function, line 529) `TEST(packet_patch_max_udp_size_no_opt)`
  - `TEST` (function, line 644) `TEST(packet_append_answer_single_ns)`
  - `TEST` (function, line 687) `TEST(packet_append_answer_single_cname)`
  - `TEST` (function, line 730) `TEST(packet_append_answer_single_hinfo)`
  - `TEST` (function, line 774) `TEST(packet_append_answer_single_ptr)`
  - `TEST` (function, line 822) `TEST(packet_append_answer_single_mx)`
  - `TEST` (function, line 867) `TEST(packet_append_answer_single_txt)`
  - `TEST` (function, line 922) `TEST(packet_append_answer_single_loc)`
  - `TEST` (function, line 976) `TEST(packet_append_answer_single_srv)`
  - `TEST` (function, line 1029) `TEST(packet_append_answer_single_naptr)`
  - `TEST` (function, line 1093) `TEST(packet_append_answer_rrsig_with_a)`
  - `add_svcb_param` (function, line 1175) `static DnsSvcParam* add_svcb_param(DnsResourceRecord *rr, uint16_t key, const char *value, size_t...`
  - `TEST` (function, line 1189) `TEST(packet_append_answer_single_svcb)`
  - `dump_packet_data` (function, line 1270) `static void dump_packet_data(DnsPacket *packet)`
  - `TEST` (function, line 1278) `TEST(packet_append_key_name_too_long)`
  - `ASSERT_OK` (function, line 27) `ASSERT_OK(dns_packet_new(&packet, DNS_PROTOCOL_DNS, 0, DNS_PACKET_SIZE_MAX));`
  - `ASSERT_NOT_NULL` (function, line 29) `ASSERT_NOT_NULL(packet);`
  - `dns_packet_set_flags` (function, line 30) `dns_packet_set_flags(packet, /* dnssec_checking_disabled= */ false, /* truncated= */ false);`
  - `ASSERT_EQ` (function, line 31) `ASSERT_EQ(DNS_PACKET_QR(packet), 0);`
  - `DNS_PACKET_ID` (function, line 154) `DNS_PACKET_ID(packet) = htobe16(42);`
  - `DNS_PACKET_HEADER` (function, line 156) `DNS_PACKET_HEADER(packet)->flags = htobe16(DNS_PACKET_MAKE_FLAGS(0, 0, 0, 0, 1, 0, 0, 0, DNS_RCODE_SUCCESS));`
  - `dns_resource_key_unref` (function, line 162) `dns_resource_key_unref(key);`
  - `ASSERT_TRUE` (function, line 478) `ASSERT_TRUE(dns_packet_truncate_opt(packet));`
  - `ASSERT_FALSE` (function, line 538) `ASSERT_FALSE(dns_packet_patch_max_udp_size(packet, 4097));`
  - `dns_answer_add` (function, line 566) `dns_answer_add(answer, rr, 1, 0, NULL);`
  - `dns_resource_record_unref` (function, line 567) `dns_resource_record_unref(rr);`
  - `memcpy` (function, line 881) `memcpy(item->data, "hi", 3);`
  - `LIST_APPEND` (function, line 882) `LIST_APPEND(items, rr->txt.items, item);`
  - `assert` (function, line 1272) `assert(packet);`
  - `fprintf` (function, line 1273) `fprintf(stderr, "packet bytes:");`
  - `log_debug` (function, line 1292) `log_debug("r = %d, size = %zu", r, packet->size);`
  - `BIT_QR` (macro, line 11) `#define BIT_QR`
  - `BIT_AA` (macro, line 13) `#define BIT_AA`
  - `BIT_TC` (macro, line 14) `#define BIT_TC`
  - `BIT_RD` (macro, line 15) `#define BIT_RD`
  - `BIT_RA` (macro, line 16) `#define BIT_RA`
  - `BIT_AD` (macro, line 18) `#define BIT_AD`
  - `BIT_CD` (macro, line 19) `#define BIT_CD`
- Depends on: `src/basic/list.h`, `src/basic/log.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-packet-extract.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 22) `TEST(packet_header_query_basic)`
  - `TEST` (function, line 55) `TEST(packet_header_query_status_recursion_desired)`
  - `TEST` (function, line 88) `TEST(packet_header_reply_authoritative)`
  - `TEST` (function, line 121) `TEST(packet_header_reply_nxdomain)`
  - `TEST` (function, line 154) `TEST(packet_header_reply_recursive_non_authoritative)`
  - `TEST` (function, line 187) `TEST(packet_header_reply_delegate)`
  - `TEST` (function, line 220) `TEST(packet_header_reply_dnssec_bits)`
  - `TEST` (function, line 280) `TEST(packet_validate_query_no_qr_bit)`
  - `TEST` (function, line 303) `TEST(packet_validate_query_bad_opcode)`
  - `TEST` (function, line 326) `TEST(packet_validate_query_truncated)`
  - `TEST` (function, line 352) `TEST(packet_validate_query_no_questions)`
  - `TEST` (function, line 372) `TEST(packet_validate_query_too_many_questions)`
  - `TEST` (function, line 402) `TEST(packet_validate_query_with_anwser)`
  - `TEST` (function, line 435) `TEST(packet_validate_query_llmnr_with_authority)`
  - `TEST` (function, line 466) `TEST(packet_validate_query_mdns_valid_rcode)`
  - `TEST` (function, line 489) `TEST(packet_validate_query_mdns_bad_rcode)`
  - `TEST` (function, line 516) `TEST(packet_query_single)`
  - `TEST` (function, line 547) `TEST(packet_query_multi)`
  - `TEST` (function, line 591) `TEST(packet_query_multi_compressed_domain_1)`
  - `TEST` (function, line 634) `TEST(packet_query_multi_compressed_domain_2)`
  - `TEST` (function, line 676) `TEST(packet_query_single_missing_bytes)`
  - `TEST` (function, line 700) `TEST(packet_query_single_unknown_class)`
  - `TEST` (function, line 729) `TEST(packet_query_single_unknown_type)`
  - `TEST` (function, line 758) `TEST(packet_query_single_bad_type)`
  - `TEST` (function, line 782) `TEST(packet_query_single_long_domain)`
  - `TEST` (function, line 831) `TEST(packet_query_single_long_label)`
  - `TEST` (function, line 861) `TEST(packet_query_single_invalid_label)`
  - `TEST` (function, line 890) `TEST(packet_query_single_extra_bytes)`
  - `TEST` (function, line 920) `TEST(packet_query_single_domain_overflow)`
  - `TEST` (function, line 944) `TEST(packet_query_single_domain_underflow)`
  - `TEST` (function, line 968) `TEST(packet_query_single_domain_missing_root)`
  - `TEST` (function, line 992) `TEST(packet_query_missing_question)`
  - `TEST` (function, line 1016) `TEST(packet_query_extra_question)`
  - `TEST` (function, line 1050) `TEST(packet_query_bad_compression)`
  - `TEST` (function, line 1078) `TEST(packet_query_bad_compression_2)`
  - `TEST` (function, line 1106) `TEST(packet_query_bad_compression_3)`
  - `TEST` (function, line 1135) `TEST(packet_query_bad_compression_4)`
  - `TEST` (function, line 1163) `TEST(packet_query_bad_compression_5)`
  - `TEST` (function, line 1191) `TEST(packet_query_bad_compression_6)`
  - `TEST` (function, line 1236) `TEST(packet_validate_reply_no_qr_bit)`
  - `TEST` (function, line 1253) `TEST(packet_validate_reply_bad_opcode)`
  - `TEST` (function, line 1270) `TEST(packet_validate_reply_mdns_success_rcode)`
  - `TEST` (function, line 1287) `TEST(packet_validate_reply_mdns_bad_rcode)`
  - `TEST` (function, line 1304) `TEST(packet_validate_reply_llmnr_with_questions)`
  - `TEST` (function, line 1327) `TEST(packet_validate_reply_llmnr_no_questions)`
  - `TEST` (function, line 1368) `TEST(packet_is_reply_for_too_many_questions)`
  - `TEST` (function, line 1402) `TEST(packet_is_reply_for_match_question)`
  - `TEST` (function, line 1429) `TEST(packet_is_reply_for_no_match_question)`
  - `TEST` (function, line 1456) `TEST(packet_is_reply_for_extract_failure)`
  - `TEST` (function, line 1486) `TEST(packet_reply_cannot_use_class_any)`
  - `TEST` (function, line 1514) `TEST(packet_reply_cannot_use_type_any)`
  - `check_answer_contains` (function, line 1546) `static void check_answer_contains(DnsPacket *packet, DnsResourceRecord *rr, DnsAnswerFlags flags)`
  - `TEST` (function, line 1555) `TEST(packet_reply_a_single)`
  - `TEST` (function, line 1591) `TEST(packet_reply_a_zero_ip)`
  - `TEST` (function, line 1627) `TEST(packet_reply_a_multi)`
  - `TEST` (function, line 1679) `TEST(packet_reply_a_bad_rdata_size)`
  - `TEST` (function, line 1707) `TEST(packet_reply_a_rdata_truncated)`
  - `TEST` (function, line 1739) `TEST(packet_reply_ns_single)`
  - `TEST` (function, line 1777) `TEST(packet_reply_ns_multi)`
  - `TEST` (function, line 1847) `TEST(packet_reply_ns_domain_underflows_rdata)`
  - `TEST` (function, line 1878) `TEST(packet_reply_ns_domain_overflows_rdata)`
  - `TEST` (function, line 1909) `TEST(packet_reply_ns_domain_overflows_rdata_compressed)`
  - `TEST` (function, line 1938) `TEST(packet_reply_ns_domain_unterminated)`
  - `check_cname_reply_compression` (function, line 1973) `static void check_cname_reply_compression(const uint8_t *data, size_t len)`
  - `TEST` (function, line 2010) `TEST(packet_reply_cname_uncompressed)`
  - `TEST` (function, line 2047) `TEST(packet_reply_cname_partial_compression)`
  - `TEST` (function, line 2080) `TEST(packet_reply_cname_full_compression)`
  - `TEST` (function, line 2114) `TEST(packet_reply_soa_basic)`
  - `TEST` (function, line 2165) `TEST(packet_reply_soa_rdata_overflow)`
  - `TEST` (function, line 2201) `TEST(packet_reply_soa_rdata_underminated_domain)`
  - `TEST` (function, line 2239) `TEST(packet_reply_soa_rdata_missing_field)`
  - `TEST` (function, line 2275) `TEST(packet_reply_soa_rdata_partial_final_field)`
  - `TEST` (function, line 2315) `TEST(packet_reply_hinfo_basic)`
  - `TEST` (function, line 2354) `TEST(packet_reply_hinfo_overflow)`
  - `TEST` (function, line 2383) `TEST(packet_reply_hinfo_valid_utf8)`
  - `TEST` (function, line 2422) `TEST(packet_reply_hinfo_invalid_utf8)`
  - `TEST` (function, line 2455) `TEST(packet_reply_txt)`
  - `TEST` (function, line 2505) `TEST(packet_reply_txt_empty)`
  - `TEST` (function, line 2541) `TEST(packet_reply_txt_overflow_rdata)`
  - `TEST` (function, line 2574) `TEST(packet_reply_loc_basic)`
  - `TEST` (function, line 2623) `TEST(packet_reply_loc_bad_version)`
  - `TEST` (function, line 2673) `TEST(packet_reply_srv_with_a)`
  - `TEST` (function, line 2738) `TEST(packet_reply_srv_compression)`
  - `TEST` (function, line 2799) `TEST(packet_reply_srv_allow_non_srv_names)`
  - `TEST` (function, line 2848) `TEST(packet_reply_naptr_basic)`
  - `TEST` (function, line 2907) `TEST(packet_reply_naptr_compressed_replace)`
  - `TEST` (function, line 2952) `TEST(packet_reply_opt_no_do_empty)`
  - `TEST` (function, line 2991) `TEST(packet_reply_opt_multiple)`
  - `TEST` (function, line 3027) `TEST(packet_reply_opt_not_root)`
  - `TEST` (function, line 3056) `TEST(packet_reply_opt_wrong_section)`
  - `TEST` (function, line 3084) `TEST(packet_query_opt_version_ok)`
  - `TEST` (function, line 3122) `TEST(packet_reply_opt_version_bad)`
  - `TEST` (function, line 3150) `TEST(packet_reply_opt_with_do)`
  - `TEST` (function, line 3188) `TEST(packet_reply_opt_with_data)`
  - `TEST` (function, line 3242) `TEST(packet_reply_opt_bad_data_size)`
  - `TEST` (function, line 3276) `TEST(packet_query_opt_with_rfc6975_data)`
  - `TEST` (function, line 3320) `TEST(packet_reply_opt_with_rfc6975_data)`
  - `TEST` (function, line 3384) `TEST(packet_ede_rcode_ede_option_code)`
  - `TEST` (function, line 3419) `TEST(packet_ede_rcode_ede_valid_utf8)`
  - `TEST` (function, line 3454) `TEST(packet_ede_rcode_ede_invalid_utf8)`
  - `TEST` (function, line 3489) `TEST(packet_ede_rcode_non_ede_code)`
  - `TEST` (function, line 3522) `TEST(packet_ede_rcode_malformed_ede_payload)`
  - `TEST` (function, line 3586) `TEST(packet_has_nsid_request_match_empty_option)`
  - `TEST` (function, line 3615) `TEST(packet_has_nsid_request_match_multiple)`
  - `TEST` (function, line 3646) `TEST(packet_has_nsid_request_match_not_empty)`
  - `TEST` (function, line 3680) `TEST(packet_reply_rrsig_for_a)`
  - `TEST` (function, line 3757) `TEST(packet_reply_rrsig_no_compression)`
  - `TEST` (function, line 3801) `TEST(packet_reply_rrsig_signature_underflow)`
  - `TEST` (function, line 3847) `TEST(packet_reply_rrsig_signer_overflow)`
  - `add_svcb_param` (function, line 3897) `static DnsSvcParam* add_svcb_param(DnsResourceRecord *rr, uint16_t key, const char *value, size_t...`
  - `TEST` (function, line 3911) `TEST(packet_reply_svcb_alias_mode)`
  - `TEST` (function, line 3955) `TEST(packet_reply_svcb_compressed_target)`
  - `TEST` (function, line 3990) `TEST(packet_reply_svcb_alias_mode_same_owner_and_target)`
  - `TEST` (function, line 4037) `TEST(packet_reply_svcb_alias_mode_with_param)`
  - `TEST` (function, line 4085) `TEST(packet_reply_svcb_service_mode)`
  - `TEST` (function, line 4164) `TEST(packet_reply_svcb_service_mode_unknown_param)`
  - `TEST` (function, line 4212) `TEST(packet_reply_svcb_service_mode_duplicate_key)`
  - `TEST` (function, line 4252) `TEST(packet_reply_svcb_service_mode_key_bad_order)`
  - `TEST` (function, line 4291) `TEST(packet_reply_svcb_service_mode_alpn_too_long)`
  - `TEST` (function, line 4329) `TEST(packet_reply_svcb_service_mode_alpn_too_short)`
  - `TEST` (function, line 4367) `TEST(packet_reply_svcb_service_mode_valid_alpn_overflows_rdata)`
  - `TEST` (function, line 4405) `TEST(packet_reply_svcb_service_mode_valid_alpn_and_port_overflows_rdata)`
  - `TEST` (function, line 4446) `TEST(packet_reply_svcb_service_mode_bad_no_default_alpn)`
  - `TEST` (function, line 4483) `TEST(packet_reply_svcb_service_mode_port_too_long)`
  - `TEST` (function, line 4520) `TEST(packet_reply_svcb_service_mode_port_too_short)`
  - `TEST` (function, line 4557) `TEST(packet_reply_svcb_service_mode_bad_ipv4hint)`
  - `TEST` (function, line 4594) `TEST(packet_reply_svcb_service_mode_bad_ipv6hint)`
  - `TEST` (function, line 4657) `TEST(packet_equal_no_match)`
  - `TEST` (function, line 4774) `TEST(overlong_domain)`
  - `ASSERT_OK` (function, line 25) `ASSERT_OK(dns_packet_new(&packet, DNS_PROTOCOL_DNS, 0, DNS_PACKET_SIZE_MAX));`
  - `ASSERT_NOT_NULL` (function, line 27) `ASSERT_NOT_NULL(packet);`
  - `dns_packet_truncate` (function, line 28) `dns_packet_truncate(packet, 0);`
  - `ASSERT_EQ` (function, line 36) `ASSERT_EQ(be16toh(DNS_PACKET_ID(packet)), 66);`
  - `ASSERT_FALSE` (function, line 277) `ASSERT_FALSE(dns_packet_validate_query(packet));`
  - `ASSERT_TRUE` (function, line 300) `ASSERT_TRUE(dns_packet_validate_query(packet));`
  - `ASSERT_ERROR` (function, line 323) `ASSERT_ERROR(dns_packet_validate_query(packet), EBADMSG);`
  - `dns_resource_key_unref` (function, line 584) `dns_resource_key_unref(key);`
  - `dns_resource_record_unref` (function, line 1669) `dns_resource_record_unref(rr);`
  - `memcpy` (function, line 2493) `memcpy(item->data, "hi", 3);`
  - `LIST_APPEND` (function, line 2494) `LIST_APPEND(items, rr->txt.items, item);`
  - `dns_txt_item_new_empty` (function, line 2536) `dns_txt_item_new_empty(&rr->txt.items);`
  - `ASSERT_NULL` (function, line 3025) `ASSERT_NULL(packet->opt);`
  - `ASSERT_STREQ` (function, line 3417) `ASSERT_STREQ(ret_ede_msg, "DNSSEC bogus");`
  - `BIT_QR` (macro, line 9) `#define BIT_QR`
  - `BIT_AA` (macro, line 11) `#define BIT_AA`
  - `BIT_TC` (macro, line 12) `#define BIT_TC`
  - `BIT_RD` (macro, line 13) `#define BIT_RD`
  - `BIT_RA` (macro, line 14) `#define BIT_RA`
  - `BIT_AD` (macro, line 16) `#define BIT_AD`
  - `BIT_CD` (macro, line 17) `#define BIT_CD`
- Depends on: `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-packet.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_rr_copy` (function, line 17) `static void verify_rr_copy(DnsResourceRecord *rr)`
  - `hash` (function, line 30) `static uint64_t hash(DnsResourceRecord *rr)`
  - `test_packet_from_file` (function, line 38) `static void test_packet_from_file(const char* filename, bool canonical)`
  - `test_dns_resource_record_get_cname_target` (function, line 88) `static void test_dns_resource_record_get_cname_target(void)`
  - `main` (function, line 121) `int main(int argc, char **argv)`
  - `assert_se` (function, line 21) `assert_se(copy = dns_resource_record_copy(rr));`
  - `siphash24_init` (function, line 33) `siphash24_init(&state, HASH_KEY.bytes);`
  - `dns_resource_record_hash_func` (function, line 35) `dns_resource_record_hash_func(rr, &state);`
  - `siphash24_finalize` (function, line 36) `return siphash24_finalize(&state);`
  - `log_info` (function, line 46) `log_info("============== %s %s==============", filename, canonical ? "canonical " : "");`
  - `puts` (function, line 68) `puts(s);`
  - `test_setup_logging` (function, line 125) `test_setup_logging(LOG_DEBUG);`
  - `ASSERT_OK` (function, line 132) `ASSERT_OK(get_testdata_dir("test-resolve/*.pkts", &pkts_glob));`
  - `HASH_KEY` (macro, line 15) `#define HASH_KEY`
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
  - `checked_strdup` (function, line 19) `static char* checked_strdup(const char *str)`
  - `TEST` (function, line 41) `TEST(dns_query_new_multi_question_same_domain)`
  - `TEST` (function, line 64) `TEST(dns_query_new_multi_question_different_domain)`
  - `TEST` (function, line 103) `TEST(dns_query_new_different_utf8_and_idna)`
  - `TEST` (function, line 119) `TEST(dns_query_new_bypass_ok)`
  - `TEST` (function, line 139) `TEST(dns_query_new_bypass_conflict)`
  - `TEST` (function, line 164) `TEST(dns_query_new_too_many_questions)`
  - `TEST` (function, line 242) `TEST(dns_query_process_cname_one_success_exact_match)`
  - `TEST` (function, line 272) `TEST(dns_query_process_cname_one_success_no_match)`
  - `TEST` (function, line 302) `TEST(dns_query_process_cname_one_success_match_cname)`
  - `TEST` (function, line 354) `TEST(dns_query_process_cname_one_success_flags)`
  - `TEST` (function, line 391) `TEST(dns_query_process_cname_one_success_match_dname)`
  - `TEST` (function, line 490) `TEST(dns_query_process_cname_one_success_match_dname_utf8_different)`
  - `TEST` (function, line 650) `TEST(dns_query_string_question_idna)`
  - `TEST` (function, line 665) `TEST(dns_query_string_question_bypass)`
  - `TEST` (function, line 683) `TEST(dns_query_string_request_address)`
  - `mk_go_config` (function, line 732) `static GoConfig mk_go_config(void)`
  - `go_env_teardown` (function, line 757) `static void go_env_teardown(GoEnvironment *env)`
  - `go_env_setup` (function, line 772) `static void go_env_setup(GoEnvironment *env, GoConfig *cfg)`
  - `exercise_dns_query_go` (function, line 822) `static void exercise_dns_query_go(GoConfig *cfg, void (*check_query)(DnsQuery *query))`
  - `check_query_no_servers` (function, line 864) `static void check_query_no_servers(DnsQuery *query)`
  - `TEST` (function, line 871) `TEST(dns_query_go)`
  - `intro` (function, line 894) `static int intro(void)`
  - `ASSERT_NOT_NULL` (function, line 22) `ASSERT_NOT_NULL(copy);`
  - `ASSERT_OK` (function, line 34) `ASSERT_OK(dns_question_new_address(&question, AF_INET, "www.example.com", false));`
  - `dns_resource_key_unref` (function, line 54) `dns_resource_key_unref(key);`
  - `ASSERT_ERROR` (function, line 83) `ASSERT_ERROR(dns_query_new(&manager, &query, question, NULL, NULL, 1, 0), EINVAL);`
  - `ASSERT_NULL` (function, line 85) `ASSERT_NULL(query);`
  - `DNS_PACKET_HEADER` (function, line 133) `DNS_PACKET_HEADER(packet)->qdcount = htobe16(dns_question_size(question));`
  - `dns_question_unref` (function, line 176) `dns_question_unref(question);`
  - `dns_query_free` (function, line 187) `dns_query_free(queries[i]);`
  - `ASSERT_EQ` (function, line 216) `ASSERT_EQ(q1->n_auxiliary_queries, 2u);`
  - `ASSERT_TRUE` (function, line 218) `ASSERT_TRUE(q1->auxiliary_queries == q3);`
  - `dns_answer_add` (function, line 265) `dns_answer_add(query->answer, rr, 1, 0, NULL);`
  - `dns_resource_record_unref` (function, line 266) `dns_resource_record_unref(rr);`
  - `ASSERT_FALSE` (function, line 331) `ASSERT_FALSE(dns_query_fully_authenticated(query));`
  - `ASSERT_GT` (function, line 335) `ASSERT_GT(query->flags & SD_RESOLVED_NO_SEARCH, 0u);`
  - `ASSERT_STREQ` (function, line 648) `ASSERT_STREQ(str, "utf8.example.com");`
  - `dns_search_domain_unref` (function, line 762) `dns_search_domain_unref(env->search_domains[i]);`
  - `dns_server_unref` (function, line 763) `dns_server_unref(env->server);`
  - `free` (function, line 766) `free(env->server_name);`
  - `dns_scope_free` (function, line 767) `dns_scope_free(env->scope);`
  - `sd_event_unref` (function, line 768) `sd_event_unref(env->manager.event);`
  - `ASSERT_OK_ERRNO` (function, line 897) `ASSERT_OK_ERRNO(setenv("SYSTEMD_RESOLVED_HOOK", "0", /* overwrite= */ false));`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 900) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
  - `MAX_QUERIES` (macro, line 162) `#define MAX_QUERIES`
- Depends on: `src/include/musl/stdlib.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`

## src/resolve/test-dns-question.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ARGUMENT` (function, line 588) `FOREACH_ARGUMENT(type, DNS_TYPE_A, DNS_TYPE_AAAA, DNS_TYPE_TXT)`
  - `ASSERT_NOT_NULL` (function, line 17) `ASSERT_NOT_NULL(key = dns_resource_key_new(DNS_CLASS_IN, DNS_TYPE_A, "www.example.com"));`
  - `ASSERT_EQ` (function, line 21) `ASSERT_EQ(dns_question_size(question), 0u);`
  - `ASSERT_TRUE` (function, line 22) `ASSERT_TRUE(dns_question_isempty(question));`
  - `ASSERT_ERROR` (function, line 26) `ASSERT_ERROR(dns_question_add(question, key, /* flags= */ 0), ENOSPC);`
  - `ASSERT_OK_ZERO` (function, line 27) `ASSERT_OK_ZERO(dns_question_contains_key(question, key));`
  - `ASSERT_OK` (function, line 34) `ASSERT_OK(dns_question_add(question, key, /* flags= */ 0));`
  - `ASSERT_OK_POSITIVE` (function, line 35) `ASSERT_OK_POSITIVE(dns_question_contains_key(question, key));`
  - `ASSERT_FALSE` (function, line 37) `ASSERT_FALSE(dns_question_isempty(question));`
  - `ASSERT_NULL` (function, line 115) `ASSERT_NULL(question);`
  - `dns_resource_key_unref` (function, line 194) `dns_resource_key_unref(key);`
  - `dns_resource_record_unref` (function, line 280) `dns_resource_record_unref(rr);`
  - `dns_question_unref` (function, line 318) `dns_question_unref(question);`
  - `dns_question_dump` (function, line 598) `dns_question_dump(question, f);`
  - `ASSERT_STREQ` (function, line 600) `ASSERT_STREQ(buf, "\twww.example.com IN A\n" "\twww.example.com IN AAAA\n" "\twww.example.com IN TXT\n");`
  - `ASSERT_PTR_EQ` (function, line 653) `ASSERT_PTR_EQ(ret, a);`
  - `DEFINE_TEST_MAIN` (function, line 707) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/memstream-util.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dns-rr.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_to_json_from_json` (function, line 9) `static void test_to_json_from_json(DnsResourceRecord *rr)`
  - `TEST` (function, line 83) `TEST(dns_resource_key_new_redirect_cname_no_match)`
  - `TEST` (function, line 102) `TEST(dns_resource_key_new_redirect_dname)`
  - `TEST` (function, line 121) `TEST(dns_resource_key_new_redirect_dname_no_match)`
  - `TEST` (function, line 161) `TEST(dns_resource_key_new_append_suffix_not_root)`
  - `TEST` (function, line 177) `TEST(dns_resource_key_is_address)`
  - `TEST` (function, line 201) `TEST(dns_resource_key_is_dnssd_ptr)`
  - `TEST` (function, line 240) `TEST(dns_resource_key_is_dnssd_two_label_ptr)`
  - `TEST` (function, line 292) `TEST(dns_resource_key_equal_equal_name)`
  - `TEST` (function, line 304) `TEST(dns_resource_key_equal_case_insensitive_name)`
  - `TEST` (function, line 316) `TEST(dns_resource_key_equal_trailing_dot)`
  - `TEST` (function, line 328) `TEST(dns_resource_key_equal_different_names)`
  - `TEST` (function, line 340) `TEST(dns_resource_key_equal_different_classes)`
  - `TEST` (function, line 352) `TEST(dns_resource_key_equal_different_types)`
  - `TEST` (function, line 380) `TEST(dns_resource_key_match_rr_any_class)`
  - `TEST` (function, line 392) `TEST(dns_resource_key_match_rr_any_type)`
  - `TEST` (function, line 404) `TEST(dns_resource_key_match_rr_different_type)`
  - `TEST` (function, line 416) `TEST(dns_resource_key_match_rr_different_name)`
  - `TEST` (function, line 428) `TEST(dns_resource_key_match_rr_case_insensitive_name)`
  - `TEST` (function, line 440) `TEST(dns_resource_key_match_rr_escape_error)`
  - `TEST` (function, line 452) `TEST(dns_resource_key_match_rr_search_domain)`
  - `TEST` (function, line 464) `TEST(dns_resource_key_match_rr_no_search_domain)`
  - `TEST` (function, line 476) `TEST(dns_resource_key_match_rr_different_search_domain)`
  - `TEST` (function, line 503) `TEST(dns_resource_key_match_cname_or_dname_any_class)`
  - `TEST` (function, line 514) `TEST(dns_resource_key_match_cname_or_dname_bad_type)`
  - `TEST` (function, line 525) `TEST(dns_resource_key_match_cname_or_dname_case_insensitive_cname)`
  - `TEST` (function, line 536) `TEST(dns_resource_key_match_cname_or_dname_prefix_cname)`
  - `TEST` (function, line 547) `TEST(dns_resource_key_match_cname_or_dname_suffix_cname)`
  - `TEST` (function, line 558) `TEST(dns_resource_key_match_cname_or_dname_search_domain_cname_pass)`
  - `TEST` (function, line 569) `TEST(dns_resource_key_match_cname_or_dname_search_domain_cname_fail)`
  - `TEST` (function, line 580) `TEST(dns_resource_key_match_cname_or_dname_case_insensitive_dname)`
  - `TEST` (function, line 591) `TEST(dns_resource_key_match_cname_or_dname_prefix_dname)`
  - `TEST` (function, line 602) `TEST(dns_resource_key_match_cname_or_dname_suffix_dname)`
  - `TEST` (function, line 613) `TEST(dns_resource_key_match_cname_or_dname_search_domain_dname_pass)`
  - `TEST` (function, line 624) `TEST(dns_resource_key_match_cname_or_dname_search_domain_dname_fail)`
  - `TEST` (function, line 650) `TEST(dns_resource_key_no_match_soa_any_class)`
  - `TEST` (function, line 661) `TEST(dns_resource_key_no_match_soa_bad_type)`
  - `TEST` (function, line 672) `TEST(dns_resource_key_match_soa_child_domain)`
  - `TEST` (function, line 683) `TEST(dns_resource_key_no_match_soa_parent_domain)`
  - `TEST` (function, line 713) `TEST(dns_resource_key_from_json)`
  - `TEST` (function, line 746) `TEST(dns_resource_key_reduce_same_values)`
  - `TEST` (function, line 760) `TEST(dns_resource_key_reduce_different_values)`
  - `TEST` (function, line 774) `TEST(dns_resource_key_reduce_refcount)`
  - `TEST` (function, line 818) `TEST(dns_resource_record_new_address_ipv6)`
  - `TEST` (function, line 866) `TEST(dns_resource_record_equal_equal_name)`
  - `TEST` (function, line 876) `TEST(dns_resource_record_equal_case_insensitive_name)`
  - `TEST` (function, line 886) `TEST(dns_resource_record_equal_trailing_dot)`
  - `TEST` (function, line 896) `TEST(dns_resource_record_equal_different_names)`
  - `TEST` (function, line 906) `TEST(dns_resource_record_equal_different_classes)`
  - `TEST` (function, line 916) `TEST(dns_resource_record_equal_different_types)`
  - `TEST` (function, line 942) `TEST(dns_resource_record_equal_a_fail)`
  - `TEST` (function, line 955) `TEST(dns_resource_record_equal_aaaa_copy)`
  - `TEST` (function, line 967) `TEST(dns_resource_record_equal_aaaa_fail)`
  - `TEST` (function, line 996) `TEST(dns_resource_record_equal_ns_fail)`
  - `TEST` (function, line 1028) `TEST(dns_resource_record_equal_cname_fail)`
  - `TEST` (function, line 1058) `TEST(dns_resource_record_equal_dname_fail)`
  - `TEST` (function, line 1094) `TEST(dns_resource_record_equal_soa_bad_mname)`
  - `TEST` (function, line 1114) `TEST(dns_resource_record_equal_soa_bad_rname)`
  - `TEST` (function, line 1134) `TEST(dns_resource_record_equal_soa_bad_serial)`
  - `TEST` (function, line 1153) `TEST(dns_resource_record_equal_soa_bad_refresh)`
  - `TEST` (function, line 1172) `TEST(dns_resource_record_equal_soa_bad_retry)`
  - `TEST` (function, line 1191) `TEST(dns_resource_record_equal_soa_bad_expire)`
  - `TEST` (function, line 1210) `TEST(dns_resource_record_equal_soa_bad_minimum)`
  - `TEST` (function, line 1247) `TEST(dns_resource_record_equal_ptr_fail)`
  - `TEST` (function, line 1278) `TEST(dns_resource_record_equal_hinfo_case_insensitive)`
  - `TEST` (function, line 1295) `TEST(dns_resource_record_equal_hinfo_bad_cpu)`
  - `TEST` (function, line 1310) `TEST(dns_resource_record_equal_hinfo_bad_os)`
  - `TEST` (function, line 1342) `TEST(dns_resource_record_equal_mx_bad_priority)`
  - `TEST` (function, line 1356) `TEST(dns_resource_record_equal_mx_bad_exchange)`
  - `TEST` (function, line 1393) `TEST(dns_resource_record_equal_txt_missing)`
  - `TEST` (function, line 1413) `TEST(dns_resource_record_equal_txt_different_text)`
  - `TEST` (function, line 1457) `TEST(dns_resource_record_equal_loc_bad_size)`
  - `TEST` (function, line 1476) `TEST(dns_resource_record_equal_loc_bad_horiz_pre)`
  - `TEST` (function, line 1495) `TEST(dns_resource_record_equal_loc_vert_pre)`
  - `TEST` (function, line 1514) `TEST(dns_resource_record_equal_loc_bad_latitude)`
  - `TEST` (function, line 1533) `TEST(dns_resource_record_equal_loc_bad_longitude)`
  - `TEST` (function, line 1552) `TEST(dns_resource_record_equal_loc_bad_altitude)`
  - `TEST` (function, line 1590) `TEST(dns_resource_record_equal_srv_bad_name)`
  - `TEST` (function, line 1607) `TEST(dns_resource_record_equal_srv_bad_priority)`
  - `TEST` (function, line 1623) `TEST(dns_resource_record_equal_srv_bad_weight)`
  - `TEST` (function, line 1639) `TEST(dns_resource_record_equal_srv_bad_port)`
  - `TEST` (function, line 1676) `TEST(dns_resource_record_equal_naptr_bad_order)`
  - `TEST` (function, line 1694) `TEST(dns_resource_record_equal_naptr_bad_preference)`
  - `TEST` (function, line 1712) `TEST(dns_resource_record_equal_naptr_bad_flags)`
  - `TEST` (function, line 1731) `TEST(dns_resource_record_equal_naptr_bad_services)`
  - `TEST` (function, line 1750) `TEST(dns_resource_record_equal_naptr_bad_regexp)`
  - `TEST` (function, line 1769) `TEST(dns_resource_record_equal_naptr_bad_replacement)`
  - `TEST` (function, line 1817) `TEST(dns_resource_record_equal_rrsig_bad_type_covered)`
  - `TEST` (function, line 1843) `TEST(dns_resource_record_equal_rrsig_bad_algorithm)`
  - `TEST` (function, line 1869) `TEST(dns_resource_record_equal_rrsig_bad_labels)`
  - `TEST` (function, line 1895) `TEST(dns_resource_record_equal_rrsig_bad_original_ttl)`
  - `TEST` (function, line 1921) `TEST(dns_resource_record_equal_rrsig_bad_expiration)`
  - `TEST` (function, line 1947) `TEST(dns_resource_record_equal_rrsig_bad_inception)`
  - `TEST` (function, line 1973) `TEST(dns_resource_record_equal_rrsig_bad_key_tag)`
  - `TEST` (function, line 1999) `TEST(dns_resource_record_equal_rrsig_bad_signer)`
  - `TEST` (function, line 2026) `TEST(dns_resource_record_equal_rrsig_bad_signature)`
  - `TEST` (function, line 2070) `TEST(dns_resource_record_equal_svcb_copy)`
  - `TEST` (function, line 2086) `TEST(dns_resource_record_equal_svcb_bad_priority)`
  - `TEST` (function, line 2100) `TEST(dns_resource_record_equal_svcb_bad_target_name)`
  - `TEST` (function, line 2115) `TEST(dns_resource_record_equal_svcb_param_missing)`
  - `TEST` (function, line 2134) `TEST(dns_resource_record_equal_svcb_param_extra)`
  - `TEST` (function, line 2153) `TEST(dns_resource_record_equal_svcb_param_different)`
  - `TEST` (function, line 2186) `TEST(dns_resource_record_to_string_aaaa)`
  - `TEST` (function, line 2200) `TEST(dns_resource_record_to_string_ns)`
  - `TEST` (function, line 2212) `TEST(dns_resource_record_to_string_cname)`
  - `TEST` (function, line 2224) `TEST(dns_resource_record_to_string_soa)`
  - `TEST` (function, line 2242) `TEST(dns_resource_record_to_string_ptr)`
  - `TEST` (function, line 2255) `TEST(dns_resource_record_to_string_hinfo)`
  - `TEST` (function, line 2268) `TEST(dns_resource_record_to_string_mx)`
  - `TEST` (function, line 2281) `TEST(dns_resource_record_to_string_srv)`
  - `TEST` (function, line 2297) `TEST(dns_resource_record_to_string_svcb)`
  - `TEST` (function, line 2390) `TEST(dns_resource_record_signer)`
  - `TEST` (function, line 2400) `TEST(dns_resource_record_is_signer)`
  - `TEST` (function, line 2410) `TEST(dns_resource_record_source)`
  - `TEST` (function, line 2420) `TEST(dns_resource_record_is_synthetic)`
  - `TEST` (function, line 2463) `TEST(dns_resource_record_clamp_ttl_copy)`
  - `test_from_json` (function, line 2481) `static void test_from_json(const char *text, int expected)`
  - `TEST` (function, line 2488) `TEST(from_bad_json)`
  - `ASSERT_OK` (function, line 12) `ASSERT_OK(dns_resource_record_to_json(rr, &j));`
  - `ASSERT_TRUE` (function, line 16) `ASSERT_TRUE(dns_resource_record_equal(rr, rr2));`
  - `ASSERT_STREQ` (function, line 32) `ASSERT_STREQ(ptr, "defghi");`
  - `ASSERT_EQ` (function, line 35) `ASSERT_EQ(size, 6u);`
  - `ASSERT_NULL` (function, line 40) `ASSERT_NULL(ptr);`
  - `ASSERT_NOT_NULL` (function, line 54) `ASSERT_NOT_NULL(key);`
  - `dns_resource_key_unref` (function, line 158) `dns_resource_key_unref(source);`
  - `ASSERT_FALSE` (function, line 170) `ASSERT_FALSE(target == source);`
  - `ASSERT_ERROR` (function, line 449) `ASSERT_ERROR(dns_resource_key_match_rr(key, rr, NULL), EINVAL);`
  - `_cleanup_` (function, line 700) `_cleanup_(dns_resource_key_unrefp) DnsResourceKey *key = dns_resource_key_new(DNS_CLASS_IN, DNS_TYPE_CNAME, "www.example.com");`
  - `free` (function, line 1006) `free(b->ns.name);`
  - `memcpy` (function, line 1387) `memcpy(a->txt.items->data, data, len);`
  - `dns_txt_item_free_all` (function, line 1409) `dns_txt_item_free_all(b->txt.items);`
  - `dns_txt_item_new_empty` (function, line 1410) `dns_txt_item_new_empty(&b->txt.items);`
  - `LIST_APPEND` (function, line 2066) `LIST_APPEND(params, rr->svcb.params, param);`
  - `add_svcb_param` (function, line 2078) `add_svcb_param(a, DNS_SVC_PARAM_KEY_ALPN, "\x09websocket", 10);`
  - `prepare_rrsig` (function, line 2394) `prepare_rrsig(&rr);`
  - `dns_resource_record_unref` (function, line 2460) `dns_resource_record_unref(rr);`
  - `log_notice` (function, line 2483) `log_notice("Trying to parse as JSON RR: %s", text);`
  - `DEFINE_TEST_MAIN` (function, line 2502) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-dns-search-domain.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_domains` (function, line 8) `static void check_domains(DnsSearchDomain *head, char * const *expected)`
  - `LIST_FOREACH` (function, line 14) `LIST_FOREACH(domains, d, head)`
  - `TEST` (function, line 37) `TEST(dns_search_domain_new_system_limit)`
  - `TEST` (function, line 55) `TEST(dns_search_domain_new_link)`
  - `TEST` (function, line 70) `TEST(dns_search_domain_new_link_limit)`
  - `TEST` (function, line 115) `TEST(dns_search_domain_unlink_link)`
  - `ASSERT_NOT_NULL` (function, line 10) `ASSERT_NOT_NULL(head);`
  - `ASSERT_LT` (function, line 15) `ASSERT_LT(i, n);`
  - `ASSERT_STREQ` (function, line 16) `ASSERT_STREQ(DNS_SEARCH_DOMAIN_NAME(d), expected[i]);`
  - `ASSERT_EQ` (function, line 19) `ASSERT_EQ(i, n);`
  - `ASSERT_OK` (function, line 30) `ASSERT_OK(dns_search_domain_new(&manager, &sd, DNS_SEARCH_DOMAIN_SYSTEM, /* link= */ NULL, /* delegate= */ NULL, "local"));`
  - `ASSERT_TRUE` (function, line 33) `ASSERT_TRUE(sd->linked);`
  - `ASSERT_ERROR` (function, line 49) `ASSERT_ERROR(dns_search_domain_new(&manager, &sd, DNS_SEARCH_DOMAIN_SYSTEM, /* link= */ NULL, /* delegate= */ NULL, "local"), E2BIG);`
  - `ASSERT_NULL` (function, line 50) `ASSERT_NULL(sd);`
  - `dns_search_domain_unlink_all` (function, line 51) `dns_search_domain_unlink_all(manager.search_domains);`
  - `dns_search_domain_unlink` (function, line 109) `dns_search_domain_unlink(TAKE_PTR(sd2));`
  - `ASSERT_FALSE` (function, line 158) `ASSERT_FALSE(sd1->marked);`
  - `dns_search_domain_mark_all` (function, line 162) `dns_search_domain_mark_all(sd1);`
  - `dns_search_domain_move_back_and_unmark` (function, line 186) `dns_search_domain_move_back_and_unmark(sd1);`
  - `TAKE_PTR` (function, line 225) `TAKE_PTR(sd2);`
  - `ASSERT_OK_POSITIVE` (function, line 254) `ASSERT_OK_POSITIVE(dns_search_domain_find(sd1, "local", &ret));`
  - `ASSERT_PTR_EQ` (function, line 256) `ASSERT_PTR_EQ(ret, sd1);`
  - `ASSERT_OK_ZERO` (function, line 263) `ASSERT_OK_ZERO(dns_search_domain_find(sd1, "co.uk", &ret));`
  - `DEFINE_TEST_MAIN` (function, line 267) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/strv.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/tests.h`

## src/resolve/test-dns-synthesize.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 55) `TEST(dns_synthesize_answer_reverse)`
  - `TEST` (function, line 76) `TEST(dns_synthesize_answer_localhost)`
  - `TEST` (function, line 100) `TEST(dns_synthesize_answer_own_hostname)`
  - `TEST` (function, line 125) `TEST(dns_synthesize_answer_stub)`
  - `TEST` (function, line 148) `TEST(dns_synthesize_answer_localhost_ptr)`
  - `TEST` (function, line 173) `TEST(dns_synthesize_answer_address)`
  - `TEST` (function, line 198) `TEST(dns_synthesize_answer_address_local_hostname)`
  - `TEST` (function, line 248) `TEST(dns_synthesize_answer_address_local_dns_stub)`
  - `TEST` (function, line 276) `TEST(dns_synthesize_answer_address_local_dns_proxy)`
  - `ASSERT_EQ` (function, line 19) `ASSERT_EQ(dns_synthesize_family(flags), AF_UNSPEC);`
  - `ASSERT_NOT_NULL` (function, line 42) `ASSERT_NOT_NULL(question);`
  - `ASSERT_OK` (function, line 46) `ASSERT_OK(dns_question_add(question, key, 0));`
  - `ASSERT_FALSE` (function, line 51) `ASSERT_FALSE(dns_synthesize_answer(&manager, question, 0, &answer));`
  - `ASSERT_TRUE` (function, line 53) `ASSERT_TRUE(dns_answer_isempty(answer));`
  - `ASSERT_ERROR` (function, line 72) `ASSERT_ERROR(dns_synthesize_answer(&manager, question, 0, &answer), ENXIO);`
  - `dns_resource_record_unref` (function, line 225) `dns_resource_record_unref(rr);`
  - `DEFINE_TEST_MAIN` (function, line 304) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/resolve/resolved-dns-synthesize.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`

## src/resolve/test-dns-zone.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_scope_freep` (function, line 11) `static void dns_scope_freep(DnsScope **s)`
  - `TEST` (function, line 45) `TEST(dns_zone_put_any_class_is_invalid)`
  - `TEST` (function, line 63) `TEST(dns_zone_put_any_type_is_invalid)`
  - `TEST` (function, line 110) `TEST(dns_zone_remove_rr_match_one)`
  - `TEST` (function, line 143) `TEST(dns_zone_remove_rr_different_payload)`
  - `TEST` (function, line 242) `TEST(dns_zone_lookup_match_a)`
  - `TEST` (function, line 264) `TEST(dns_zone_lookup_match_cname)`
  - `TEST` (function, line 286) `TEST(dns_zone_lookup_match_any)`
  - `TEST` (function, line 317) `TEST(dns_zone_lookup_match_any_apex)`
  - `TEST` (function, line 343) `TEST(dns_zone_lookup_match_nothing)`
  - `TEST` (function, line 363) `TEST(dns_zone_lookup_match_nothing_with_soa)`
  - `ASSERT_OK` (function, line 27) `ASSERT_OK(dns_scope_new(&manager, &scope, DNS_SCOPE_GLOBAL, /* link= */ NULL, /* delegate= */ NULL, DNS_PROTOCOL_DNS, AF_INET));`
  - `ASSERT_NOT_NULL` (function, line 29) `ASSERT_NOT_NULL(scope);`
  - `ASSERT_TRUE` (function, line 34) `ASSERT_TRUE(dns_zone_is_empty(zone));`
  - `ASSERT_FALSE` (function, line 38) `ASSERT_FALSE(dns_zone_is_empty(zone));`
  - `ASSERT_EQ` (function, line 43) `ASSERT_EQ((int)item->state, DNS_ZONE_ITEM_ESTABLISHED);`
  - `dns_scope_new` (function, line 51) `dns_scope_new(&manager, &scope, DNS_SCOPE_GLOBAL, /* link= */ NULL, /* delegate= */ NULL, DNS_PROTOCOL_DNS, AF_INET);`
  - `ASSERT_ERROR` (function, line 58) `ASSERT_ERROR(dns_zone_put(zone, scope, rr, 0), EINVAL);`
  - `dns_zone_remove_rr` (function, line 107) `dns_zone_remove_rr(zone, rr_out);`
  - `ASSERT_NULL` (function, line 108) `ASSERT_NULL(dns_zone_get(zone, rr_in));`
  - `dns_resource_record_unref` (function, line 126) `dns_resource_record_unref(rr_in);`
  - `dns_zone_put` (function, line 186) `dns_zone_put(zone, scope, rr1, 0);`
  - `dns_resource_key_unref` (function, line 201) `dns_resource_key_unref(key);`
  - `add_zone_rrs` (function, line 252) `add_zone_rrs(scope);`
  - `DEFINE_TEST_MAIN` (function, line 389) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/dns-type.h`, `src/shared/tests.h`

## src/resolve/test-dnssec-complex.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_random` (function, line 16) `static void prefix_random(const char *name, char **ret)`
  - `test_rr_lookup` (function, line 37) `static void test_rr_lookup(sd_bus *bus, const char *name, uint16_t type, const char *result)`
  - `test_hostname_lookup` (function, line 65) `static void test_hostname_lookup(sd_bus *bus, const char *name, int family, const char *result)`
  - `main` (function, line 96) `int main(int argc, char* argv[])`
  - `assert_se` (function, line 26) `assert_se(asprintf(&b, "x%" PRIu64 "x", random_u64()));`
  - `free` (function, line 30) `free(m);`
  - `log_info` (function, line 59) `log_info("[OK] %s/%s resulted in <%s>.", name, dns_type_to_string(type), error.name);`
  - `test_setup_logging` (function, line 106) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/random-util.h`, `src/basic/string-util.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-locator.h`, `src/shared/dns-type.h`, `src/shared/resolved-def.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/resolve/test-dnssec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 15) `TEST(dnssec_verify_dns_key)`
  - `TEST` (function, line 88) `TEST(dnssec_verify_rfc8080_ed25519_example1)`
  - `TEST` (function, line 176) `TEST(dnssec_verify_rfc8080_ed25519_example2)`
  - `TEST` (function, line 264) `TEST(dnssec_verify_rfc6605_example1)`
  - `TEST` (function, line 351) `TEST(dnssec_verify_rfc6605_example2)`
  - `TEST` (function, line 445) `TEST(dnssec_verify_rrset)`
  - `TEST` (function, line 523) `TEST(dnssec_verify_rrset2)`
  - `TEST` (function, line 614) `TEST(dnssec_verify_rrset3)`
  - `TEST` (function, line 743) `TEST(dnssec_nsec3_hash)`
  - `assert_se` (function, line 49) `assert_se(ds1);`
  - `log_info` (function, line 57) `log_info("DS1: %s", strna(dns_resource_record_to_string(ds1)));`
  - `DEFINE_TEST_MAIN` (function, line 775) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/resolve/resolved-dns-dnssec.h`, `src/shared/bitmap.h`, `src/shared/dns-answer.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`

## src/resolve/test-resolve-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 8) `int main(int argc, char **argv)`
  - `test_setup_logging` (function, line 11) `test_setup_logging(LOG_DEBUG);`
  - `test_table` (function, line 13) `test_table(DnsProtocol, dns_protocol, DNS_PROTOCOL);`
  - `test_table_sparse` (function, line 17) `test_table_sparse(int, dns_rcode, DNS_RCODE);`
  - `log_info` (function, line 20) `log_info("/* DNS_TYPE */");`
  - `assert_se` (function, line 26) `assert_se(s == NULL || strlen(s) < _DNS_TYPE_STRING_MAX);`
- Depends on: `src/resolve/resolved-dns-dnssec.h`, `src/shared/dns-packet.h`, `src/shared/dns-type.h`, `src/shared/test-tables.h`, `src/shared/tests.h`

## src/resolve/test-resolved-dummy-server.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server_recv` (function, line 24) `static int server_recv(int fd, DnsPacket **ret)`
  - `CMSG_FOREACH` (function, line 77) `CMSG_FOREACH(cmsg, &mh)`
  - `server_ipv4_send` (function, line 146) `static int server_ipv4_send(
                int fd,
                const struct in_addr *destin...`
  - `make_reply_packet` (function, line 177) `static int make_reply_packet(DnsPacket *packet, DnsPacket **ret)`
  - `reply_append_edns` (function, line 199) `static int reply_append_edns(DnsPacket *packet, DnsPacket *reply, const char *extra_text, size_t ...`
  - `server_fail` (function, line 320) `static void server_fail(DnsPacket *packet, DnsPacket *reply, int rcode)`
  - `server_handle_edns_bogus_dnssec` (function, line 328) `static int server_handle_edns_bogus_dnssec(DnsPacket *packet, DnsPacket *reply)`
  - `server_handle_edns_extra_text` (function, line 335) `static int server_handle_edns_extra_text(DnsPacket *packet, DnsPacket *reply)`
  - `server_handle_edns_invalid_code` (function, line 342) `static int server_handle_edns_invalid_code(DnsPacket *packet, DnsPacket *reply, const char *extra...`
  - `server_handle_edns_code_zero` (function, line 350) `static int server_handle_edns_code_zero(DnsPacket *packet, DnsPacket *reply)`
  - `on_dns_packet` (function, line 358) `static int on_dns_packet(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `run` (function, line 417) `static int run(int argc, char *argv[])`
  - `assert` (function, line 42) `assert(fd >= 0);`
  - `log_debug` (function, line 135) `log_debug("Received DNS UDP packet of size %zu, ifindex=%i, ttl=%u, fragsize=%zu, sender=%s, destination=%s", p->size, p->ifindex, p->ttl, p->fragsize, IN_ADDR_TO_STRING(p->family, &p->sender), IN_ADD`
  - `sendmsg_loop` (function, line 174) `return sendmsg_loop(fd, &mh, 0);`
  - `DNS_PACKET_HEADER` (function, line 192) `DNS_PACKET_HEADER(p)->id = DNS_PACKET_ID(packet);`
  - `assert_cc` (function, line 346) `assert_cc(_DNS_EDE_RCODE_MAX_DEFINED < UINT16_MAX);`
  - `log_debug_errno` (function, line 369) `log_debug_errno(r, "Failed to receive packet, ignoring: %m");`
  - `log_info` (function, line 386) `log_info("Processing question for name '%s'", name);`
  - `dns_question_dump` (function, line 387) `dns_question_dump(packet->question, stdout);`
  - `log_setup` (function, line 422) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 453) `DEFINE_MAIN_FUNCTION(run);`
  - `ADVERTISE_DATAGRAM_SIZE_MAX` (macro, line 21) `#define ADVERTISE_DATAGRAM_SIZE_MAX`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-type.h`, `src/shared/main-func.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/resolve/test-resolved-etc-hosts.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 17) `TEST(parse_etc_hosts_system)`
  - `set_contains` (function, line 38) `set_contains(_set, in_addr_4(_address_str))

#define has_6(_set, ...)                            ...`
  - `test_parse_file_one` (function, line 139) `static void test_parse_file_one(const char *fname)`
  - `TEST` (function, line 149) `TEST(parse_file)`
  - `assert_se` (function, line 23) `assert_se(errno == ENOENT);`
  - `fputs` (function, line 55) `fputs("1.2.3.4 some.where\n" "1.2.3.5 some.where\n" "1.2.3.6 dash dash-dash.where-dash\n" "1.2.3.7 bad-dash- -bad-dash -bad-dash.bad-\n" "1.2.3.8\n" "1.2.3.9 before.comment # within.comment\n" "1.2.3.`
  - `rewind` (function, line 73) `rewind(f);`
  - `FOREACH_STRING` (function, line 94) `FOREACH_STRING(s, "bad-dash-", "-bad-dash", "-bad-dash.bad-") ASSERT_FALSE(hashmap_contains(hosts.by_name, s));`
  - `ASSERT_FALSE` (function, line 103) `ASSERT_FALSE(hashmap_contains(hosts.by_name, "within.comment"));`
  - `log_info` (function, line 143) `log_info("/* %s(\"%s\") */", __func__, fname);`
  - `DEFINE_TEST_MAIN` (function, line 154) `DEFINE_TEST_MAIN(LOG_DEBUG);`
  - `in_addr_4` (macro, line 30) `#define in_addr_4(_address_str)`
  - `in_addr_6` (macro, line 33) `#define in_addr_6(...)`
  - `has_4` (macro, line 36) `#define has_4(_set, _address_str)`
  - `has_6` (macro, line 39) `#define has_6(_set, ...)`
- Depends on: `src/basic/argv-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/override/netinet/in.h`, `src/include/override/sys/socket.h`, `src/resolve/resolved-etc-hosts.h`, `src/shared/tests.h`

## src/resolve/test-resolved-link.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LinkAllocEnv` (struct, line 137)
  - `manager` (type_alias, line 136) `typedef struct LinkAllocEnv { Manager manager;`
  - `link_alloc_env_teardown` (function, line 149) `static void link_alloc_env_teardown(LinkAllocEnv *env)`
  - `link_alloc_env_setup` (function, line 158) `static void link_alloc_env_setup(LinkAllocEnv *env, int family, DnsServerType server_type)`
  - `TEST` (function, line 193) `TEST(link_allocate_scopes_resets_manager_dns_server)`
  - `TEST` (function, line 222) `TEST(link_allocate_scopes_unicast)`
  - `TEST` (function, line 254) `TEST(link_allocate_scopes_llmnr_ipv4)`
  - `TEST` (function, line 275) `TEST(link_allocate_scopes_llmnr_ipv6)`
  - `TEST` (function, line 296) `TEST(link_allocate_scopes_mdns_ipv4)`
  - `TEST` (function, line 317) `TEST(link_allocate_scopes_mdns_ipv6)`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 15) `DEFINE_TRIVIAL_CLEANUP_FUNC(LinkAddress*, link_address_free);`
  - `ASSERT_OK` (function, line 25) `ASSERT_OK(link_new(&manager, &link, 1));`
  - `ASSERT_NOT_NULL` (function, line 27) `ASSERT_NOT_NULL(link);`
  - `message_seal` (function, line 48) `message_seal(msg);`
  - `ASSERT_FALSE` (function, line 66) `ASSERT_FALSE(link_relevant(link, AF_INET, true));`
  - `ASSERT_TRUE` (function, line 88) `ASSERT_TRUE(link_relevant(link, AF_INET, true));`
  - `ASSERT_NULL` (function, line 130) `ASSERT_NULL(ret_addr);`
  - `free` (function, line 152) `free(env->server_name);`
  - `link_address_free` (function, line 154) `link_address_free(env->address);`
  - `dns_server_unref` (function, line 155) `dns_server_unref(env->server);`
  - `sd_event_unref` (function, line 156) `sd_event_unref(env->manager.event);`
  - `link_allocate_scopes` (function, line 203) `link_allocate_scopes(env.link);`
  - `ASSERT_EQ` (function, line 207) `ASSERT_EQ(env.manager.dns_servers->verified_feature_level, _DNS_SERVER_FEATURE_LEVEL_INVALID);`
- Depends on: `src/include/uapi/linux/if.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/resolve/test-resolved-packet.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(dns_packet_new)`
  - `TEST` (function, line 30) `TEST(naptr)`
  - `DNS_ANSWER_FOREACH` (function, line 195) `DNS_ANSWER_FOREACH(rr, p->answer)`
  - `assert_se` (function, line 18) `assert_se(dns_packet_new(&p, DNS_PROTOCOL_DNS, i, DNS_PACKET_SIZE_MAX) == 0);`
  - `log_debug` (function, line 20) `log_debug("dns_packet_new: %zu → %zu", i, p->allocated);`
  - `memcpy` (function, line 186) `memcpy(DNS_PACKET_DATA(p), buf, sz);`
  - `printf` (function, line 199) `printf("%s\n", s);`
  - `assert` (function, line 208) `assert(streq(joined, twilio_reply_string));`
  - `DEFINE_TEST_MAIN` (function, line 216) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/shared/dns-answer.h`, `src/shared/dns-packet.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-json.h`

## src/resolve/test-resolved-stream.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `receive_and_check_question` (function, line 60) `static void receive_and_check_question(int fd, const uint8_t *expected_question,
                ...`
  - `send_answer` (function, line 75) `static void send_answer(int fd, const uint8_t *answer, size_t answer_size)`
  - `send_answers_together` (function, line 82) `static void send_answers_together(int fd,
                                  const uint8_t *answer...`
  - `server_handle` (function, line 93) `static void server_handle(int fd)`
  - `tcp_dns_server` (function, line 106) `static void *tcp_dns_server(void *p)`
  - `assert_se` (function, line 111) `assert_se(setsockopt(bindfd, SOL_SOCKET, SO_REUSEADDR, &(int)`
  - `tls_dns_server` (function, line 123) `static void *tls_dns_server(void *p)`
  - `send_simple_question` (function, line 179) `static void send_simple_question(DnsStream *stream, uint16_t type)`
  - `on_stream_packet` (function, line 197) `static int on_stream_packet(DnsStream *stream, DnsPacket *p)`
  - `on_stream_complete_do_nothing` (function, line 203) `static int on_stream_complete_do_nothing(DnsStream *s, int error)`
  - `test_dns_stream` (function, line 207) `static void test_dns_stream(bool tls)`
  - `try_isolate_network` (function, line 328) `static int try_isolate_network(void)`
  - `main` (function, line 376) `int main(int argc, char **argv)`
  - `memcpy` (function, line 89) `memcpy(answer, answer1, answer1_size);`
  - `execlp` (function, line 156) `execlp("openssl", "openssl", "s_server", "-accept", bind_str, "-key", key_path, "-cert", cert_path, "-quiet", "-naccept", "1", NULL);`
  - `log_error` (function, line 159) `log_error("exec failed, is something wrong with the 'openssl' command?");`
  - `_exit` (function, line 160) `_exit(EXIT_FAILURE);`
  - `DNS_PACKET_HEADER` (function, line 190) `DNS_PACKET_HEADER(p)->qdcount = htobe16(dns_question_size(question));`
  - `log_info` (function, line 218) `log_info("test-resolved-stream: Started %s test", tls ? "TLS" : "TCP");`
  - `usleep_safe` (function, line 250) `usleep_safe(EVENT_TIMEOUT_USEC / 100);`
  - `dns_packet_unref` (function, line 283) `dns_packet_unref(TAKE_PTR(received_packets[0]));`
  - `log_warning_errno` (function, line 341) `log_warning_errno(errno, "test-resolved-stream: Can't create user and network ns, running on host: %m");`
  - `test_setup_logging` (function, line 384) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/override/net/if.h`, `src/include/override/signal.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dnstls.h`, `src/resolve/resolved-manager.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`
