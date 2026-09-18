# Subsystem: wait-online

## src/network/wait-online/wait-online-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_free` (function, line 16) `static Link* link_free(Link *l)`
  - `link_new` (function, line 44) `static int link_new(Manager *m, Link **ret, int ifindex, const char *ifname)`
  - `link_update_name` (function, line 84) `static int link_update_name(Link *l, sd_netlink_message *m)`
  - `link_update_altnames` (function, line 128) `static int link_update_altnames(Link *l, sd_netlink_message *m)`
  - `STRV_FOREACH` (function, line 152) `STRV_FOREACH(n, l->altnames)`
  - `link_update_rtnl` (function, line 161) `static int link_update_rtnl(Link *l, sd_netlink_message *m)`
  - `rtnl_process_link` (function, line 183) `int rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `link_update_monitor` (function, line 252) `int link_update_monitor(Link *l)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-ifname.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/wait-online/wait-online-link.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/dns-configuration.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/wait-online/wait-online-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Link` (struct, line 10)
  - `DNSConfiguration` (type_alias, line 6) `typedef struct DNSConfiguration DNSConfiguration;`
  - `Manager` (type_alias, line 8) `typedef struct Manager Manager;`
  - `rtnl_process_link` (function, line 28) `int rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata);`
  - `link_update_monitor` (function, line 29) `int link_update_monitor(Link *l);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`

## src/network/wait-online/wait-online-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_in_command_line_interfaces` (function, line 21) `static bool link_in_command_line_interfaces(Link *link, Manager *m)`
  - `manager_ignore_link` (function, line 35) `static bool manager_ignore_link(Manager *m, Link *link)`
  - `get_state_range` (function, line 62) `static const LinkOperationalStateRange* get_state_range(Manager *m, Link *l, const LinkOperationa...`
  - `manager_link_is_online` (function, line 75) `static int manager_link_is_online(Manager *m, Link *l, const LinkOperationalStateRange *range)`
  - `manager_configured` (function, line 167) `bool manager_configured(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 176) `HASHMAP_FOREACH_KEY(range, ifname, m->command_line_interfaces_by_name)`
  - `HASHMAP_FOREACH` (function, line 207) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `on_rtnl_event` (function, line 238) `static int on_rtnl_event(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `manager_rtnl_listen` (function, line 252) `static int manager_rtnl_listen(Manager *m)`
  - `on_network_event` (function, line 297) `static int on_network_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 304) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `manager_network_monitor_listen` (function, line 317) `static int manager_network_monitor_listen(Manager *m)`
  - `on_dns_configuration_event` (function, line 344) `static int on_dns_configuration_event(
                sd_varlink *link,
                sd_json_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 377) `JSON_VARIANT_ARRAY_FOREACH(v, configurations)`
  - `manager_dns_configuration_listen` (function, line 413) `static int manager_dns_configuration_listen(Manager *m)`
  - `manager_new` (function, line 455) `int manager_new(Manager **ret,
                Hashmap *command_line_interfaces_by_name,
        ...`
  - `manager_free` (function, line 513) `Manager* manager_free(Manager *m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/wait-online/wait-online-link.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/dns-configuration.h`, `src/shared/log-link.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`, `src/systemd/sd-varlink.h`

## src/network/wait-online/wait-online-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `DNSConfiguration` (type_alias, line 6) `typedef struct DNSConfiguration DNSConfiguration;`
  - `Link` (type_alias, line 8) `typedef struct Link Link;`
  - `manager_free` (function, line 36) `Manager* manager_free(Manager *m);`
  - `manager_new` (function, line 37) `int manager_new(Manager **ret, Hashmap *command_line_interfaces_by_name, char **ignored_interfaces, LinkOperationalStateRange required_operstate, AddressFamily required_family, bool any, usec_t timeou`
  - `manager_configured` (function, line 44) `bool manager_configured(Manager *m);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/network/wait-online/wait-online.c`

## src/network/wait-online/wait-online.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 33) `static int help(void)`
  - `parse_interface_with_operstate_range` (function, line 63) `static int parse_interface_with_operstate_range(const char *str)`
  - `parse_argv` (function, line 107) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 204) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/network/wait-online/wait-online-manager.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemd/sd-event.h`
