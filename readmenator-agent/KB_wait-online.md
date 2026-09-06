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

## src/network/wait-online/wait-online-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Link` (struct, line 10)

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

## src/network/wait-online/wait-online-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)

## src/network/wait-online/wait-online.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 32) `static int help(void)`
  - `parse_interface_with_operstate_range` (function, line 62) `static int parse_interface_with_operstate_range(const char *str)`
  - `parse_argv` (function, line 106) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 203) `static int run(int argc, char *argv[])`
