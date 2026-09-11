# Subsystem: wait-online

## src/network/wait-online/wait-online-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_free` (function, line 15) `static Link* link_free(Link *l)`
  - `link_new` (function, line 43) `static int link_new(Manager *m, Link **ret, int ifindex, const char *ifname)`
  - `link_update_name` (function, line 83) `static int link_update_name(Link *l, sd_netlink_message *m)`
  - `link_update_altnames` (function, line 127) `static int link_update_altnames(Link *l, sd_netlink_message *m)`
  - `STRV_FOREACH` (function, line 151) `STRV_FOREACH(n, l->altnames)`
  - `link_update_rtnl` (function, line 160) `static int link_update_rtnl(Link *l, sd_netlink_message *m)`
  - `rtnl_process_link` (function, line 182) `int rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `link_update_monitor` (function, line 251) `int link_update_monitor(Link *l)`
  - `hashmap_remove` (function, line 22) `hashmap_remove(l->manager->links_by_index, INT_TO_PTR(l->ifindex));`
  - `dns_configuration_free` (function, line 28) `dns_configuration_free(l->dns_configuration);`
  - `free` (function, line 30) `free(l->state);`
  - `strv_free` (function, line 33) `strv_free(l->altnames);`
  - `mfree` (function, line 34) `return mfree(l);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 36) `DEFINE_TRIVIAL_CLEANUP_FUNC(Link*, link_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 38) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( link_hash_ops_by_index, void, trivial_hash_func, trivial_compare_func, Link, link_free);`
  - `assert` (function, line 48) `assert(m);`
  - `TAKE_PTR` (function, line 79) `TAKE_PTR(l);`
  - `log_link_debug` (function, line 109) `log_link_debug(l, "New interface name '%s' received from the kernel does not correspond " "with the name currently configured on the actual interface '%s'. Ignoring.", ifname, ifname_from_index);`
  - `strv_free_and_replace` (function, line 149) `strv_free_and_replace(l->altnames, altnames);`
  - `log_warning_errno` (function, line 195) `log_warning_errno(r, "rtnl: Could not get message type, ignoring: %m");`
  - `log_warning` (function, line 204) `log_warning("rtnl: received link message with invalid ifindex %d, ignoring", ifindex);`
  - `log_debug` (function, line 220) `log_debug("Found link %s(%i)", ifname, ifindex);`
  - `free_and_replace` (function, line 327) `else free_and_replace(l->state, state);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-ifname.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/wait-online/wait-online-link.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/dns-configuration.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/wait-online/wait-online-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Link` (struct, line 10)
  - `DNSConfiguration` (type_alias, line 6) `typedef struct DNSConfiguration DNSConfiguration;`
  - `Manager` (type_alias, line 8) `typedef struct Manager Manager;`
  - `rtnl_process_link` (function, line 27) `int rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata);`
  - `link_update_monitor` (function, line 29) `int link_update_monitor(Link *l);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`

## src/network/wait-online/wait-online-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_in_command_line_interfaces` (function, line 20) `static bool link_in_command_line_interfaces(Link *link, Manager *m)`
  - `manager_ignore_link` (function, line 34) `static bool manager_ignore_link(Manager *m, Link *link)`
  - `get_state_range` (function, line 61) `static const LinkOperationalStateRange* get_state_range(Manager *m, Link *l, const LinkOperationa...`
  - `manager_link_is_online` (function, line 74) `static int manager_link_is_online(Manager *m, Link *l, const LinkOperationalStateRange *range)`
  - `manager_configured` (function, line 166) `bool manager_configured(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 176) `HASHMAP_FOREACH_KEY(range, ifname, m->command_line_interfaces_by_name)`
  - `HASHMAP_FOREACH` (function, line 207) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `on_rtnl_event` (function, line 237) `static int on_rtnl_event(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_rtnl_listen` (function, line 251) `static int manager_rtnl_listen(Manager *m)`
  - `on_network_event` (function, line 296) `static int on_network_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 303) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `manager_network_monitor_listen` (function, line 316) `static int manager_network_monitor_listen(Manager *m)`
  - `on_dns_configuration_event` (function, line 343) `static int on_dns_configuration_event(
                sd_varlink *link,
                sd_json_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 376) `JSON_VARIANT_ARRAY_FOREACH(v, configurations)`
  - `manager_dns_configuration_listen` (function, line 412) `static int manager_dns_configuration_listen(Manager *m)`
  - `manager_new` (function, line 454) `int manager_new(Manager **ret,
                Hashmap *command_line_interfaces_by_name,
        ...`
  - `manager_free` (function, line 512) `Manager* manager_free(Manager *m)`
  - `assert` (function, line 22) `assert(link);`
  - `assert_not_reached` (function, line 72) `assert_not_reached();`
  - `log_link_debug` (function, line 105) `log_link_debug(l, "link is not managed by networkd.");`
  - `log_link_debug_errno` (function, line 111) `return log_link_debug_errno(l, SYNTHETIC_ERRNO(EBUSY), "link is being processed by networkd: setup state is %s.", l->state);`
  - `log_debug` (function, line 184) `log_debug("still waiting for %s", ifname);`
  - `sd_network_monitor_flush` (function, line 301) `sd_network_monitor_flush(m->network_monitor);`
  - `log_warning` (function, line 363) `log_warning("DNS configuration event error, ignoring: %s", error_id);`
  - `hashmap_clear` (function, line 375) `hashmap_clear(m->dns_configuration_by_link_index);`
  - `log_warning_errno` (function, line 382) `log_warning_errno(r, "Failed to get DNS configuration JSON, ignoring: %m");`
  - `INT_TO_PTR` (function, line 394) `INT_TO_PTR(c->ifindex), c);`
  - `TAKE_PTR` (function, line 400) `TAKE_PTR(c);`
  - `free_and_replace_full` (function, line 404) `free_and_replace_full(m->dns_configuration, c, dns_configuration_free);`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 446) `SD_JSON_BUILD_PAIR_BOOLEAN("allowInteractiveAuthentication", false));`
  - `sd_event_set_watchdog` (function, line 493) `sd_event_set_watchdog(m->event, true);`
  - `hashmap_free` (function, line 518) `hashmap_free(m->links_by_index);`
  - `sd_event_source_unref` (function, line 520) `sd_event_source_unref(m->network_monitor_event_source);`
  - `sd_network_monitor_unref` (function, line 522) `sd_network_monitor_unref(m->network_monitor);`
  - `sd_netlink_unref` (function, line 524) `sd_netlink_unref(m->rtnl);`
  - `sd_event_unref` (function, line 525) `sd_event_unref(m->event);`
  - `sd_varlink_unref` (function, line 526) `sd_varlink_unref(m->varlink_client);`
  - `dns_configuration_free` (function, line 527) `dns_configuration_free(m->dns_configuration);`
  - `mfree` (function, line 530) `return mfree(m);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/wait-online/wait-online-link.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/dns-configuration.h`, `src/shared/log-link.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`, `src/systemd/sd-varlink.h`

## src/network/wait-online/wait-online-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `DNSConfiguration` (type_alias, line 6) `typedef struct DNSConfiguration DNSConfiguration;`
  - `Link` (type_alias, line 8) `typedef struct Link Link;`
  - `manager_free` (function, line 35) `Manager* manager_free(Manager *m);`
  - `manager_new` (function, line 37) `int manager_new(Manager **ret, Hashmap *command_line_interfaces_by_name, char **ignored_interfaces, LinkOperationalStateRange required_operstate, AddressFamily required_family, bool any, usec_t timeou`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 41) `DEFINE_TRIVIAL_CLEANUP_FUNC(Manager*, manager_free);`
  - `manager_configured` (function, line 43) `bool manager_configured(Manager *m);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/network/wait-online/wait-online.c`

## src/network/wait-online/wait-online.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 32) `static int help(void)`
  - `parse_interface_with_operstate_range` (function, line 62) `static int parse_interface_with_operstate_range(const char *str)`
  - `parse_argv` (function, line 106) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 203) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 29) `STATIC_DESTRUCTOR_REGISTER(arg_interfaces, hashmap_freep);`
  - `printf` (function, line 40) `printf("%s [OPTIONS...]\n\n" "Block until network is configured.\n\n" " -h --help Show this help\n" " --version Print version string\n" " -q --quiet Do not show status information\n" " -i --interface=`
  - `assert` (function, line 68) `assert(str);`
  - `TAKE_PTR` (function, line 101) `TAKE_PTR(ifname);`
  - `version` (function, line 148) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 196) `default: assert_not_reached();`
  - `log_setup` (function, line 208) `log_setup();`
  - `umask` (function, line 210) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 249) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemd/sd-event.h`
