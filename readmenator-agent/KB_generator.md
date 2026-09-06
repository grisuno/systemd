# Subsystem: generator

## src/network/generator/network-generator-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_save` (function, line 24) `static int network_save(Network *network, const char *dest_dir)`
  - `netdev_save` (function, line 58) `static int netdev_save(NetDev *netdev, const char *dest_dir)`
  - `link_save` (function, line 89) `static int link_save(Link *link, const char *dest_dir)`
  - `context_save` (function, line 123) `static int context_save(Context *context)`
  - `help` (function, line 149) `static int help(void)`
  - `parse_argv` (function, line 159) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 199) `static int run(int argc, char *argv[])`
  - `NETWORK_UNIT_DIRECTORY` (macro, line 20)

## src/network/generator/network-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_free` (function, line 98) `static Address* address_free(Address *address)`
  - `address_new` (function, line 108) `static int address_new(
                Network *network,
                int family,
           ...`
  - `route_free` (function, line 142) `static Route* route_free(Route *route)`
  - `route_new` (function, line 152) `static int route_new(
                Network *network,
                int family,
             ...`
  - `network_free` (function, line 186) `static Network* network_free(Network *network)`
  - `network_new` (function, line 217) `static int network_new(Context *context, const char *name, Network **ret)`
  - `network_get` (function, line 253) `Network* network_get(Context *context, const char *ifname)`
  - `network_acquire` (function, line 259) `static int network_acquire(Context *context, const char *ifname, Network **ret)`
  - `netdev_free` (function, line 274) `static NetDev* netdev_free(NetDev *netdev)`
  - `netdev_new` (function, line 290) `static int netdev_new(Context *context, const char *_kind, const char *_ifname, NetDev **ret)`
  - `netdev_get` (function, line 330) `NetDev* netdev_get(Context *context, const char *ifname)`
  - `netdev_acquire` (function, line 336) `static int netdev_acquire(Context *context, const char *kind, const char *name, NetDev **ret)`
  - `link_free` (function, line 355) `static Link* link_free(Link *link)`
  - `link_new` (function, line 373) `static int link_new(
                Context *context,
                const char *name,
        ...`
  - `link_get` (function, line 427) `Link* link_get(Context *context, const char *filename)`
  - `network_set_dhcp_type` (function, line 433) `static int network_set_dhcp_type(Context *context, const char *ifname, const char *dhcp_type)`
  - `network_set_hostname` (function, line 454) `static int network_set_hostname(Context *context, const char *ifname, const char *hostname)`
  - `network_set_mtu` (function, line 474) `static int network_set_mtu(Context *context, const char *ifname, const char *mtu)`
  - `network_set_mac_address` (function, line 495) `static int network_set_mac_address(Context *context, const char *ifname, const char *mac)`
  - `network_set_address` (function, line 516) `static int network_set_address(
                Context *context,
                const char *ifn...`
  - `network_set_route` (function, line 542) `static int network_set_route(
                Context *context,
                const char *ifnam...`
  - `network_set_dns` (function, line 568) `static int network_set_dns(Context *context, const char *ifname, const char *dns)`
  - `network_set_dhcp_use_dns` (function, line 589) `static int network_set_dhcp_use_dns(Context *context, const char *ifname, bool value)`
  - `network_set_vlan` (function, line 605) `static int network_set_vlan(Context *context, const char *ifname, const char *value)`
  - `network_set_bridge` (function, line 621) `static int network_set_bridge(Context *context, const char *ifname, const char *value)`
  - `network_set_bond` (function, line 637) `static int network_set_bond(Context *context, const char *ifname, const char *value)`
  - `network_set_ntp` (function, line 653) `static int network_set_ntp(Context *context, const char *ifname, const char *value)`
  - `parse_cmdline_ip_mtu_mac` (function, line 674) `static int parse_cmdline_ip_mtu_mac(Context *context, const char *ifname, const char *value)`
  - `extract_ip_address_str` (function, line 695) `static int extract_ip_address_str(int family, const char **ptr, char **ret)`
  - `extract_ip_address` (function, line 734) `static int extract_ip_address(int family, const char **ptr, union in_addr_union *ret)`
  - `extract_netmask_or_prefixlen` (function, line 762) `static int extract_netmask_or_prefixlen(int family, const char **ptr, unsigned char *ret)`
  - `parse_cmdline_ip_address` (function, line 799) `static int parse_cmdline_ip_address(Context *context, int family, const char *value)`
  - `parse_cmdline_ip_interface` (function, line 908) `static int parse_cmdline_ip_interface(Context *context, const char *value)`
  - `parse_cmdline_ip` (function, line 936) `static int parse_cmdline_ip(Context *context, const char *key, const char *value)`
  - `parse_cmdline_rd_route` (function, line 965) `static int parse_cmdline_rd_route(Context *context, const char *key, const char *value)`
  - `parse_cmdline_nameserver` (function, line 996) `static int parse_cmdline_nameserver(Context *context, const char *key, const char *value)`
  - `parse_cmdline_rd_peerdns` (function, line 1006) `static int parse_cmdline_rd_peerdns(Context *context, const char *key, const char *value)`
  - `extract_vlan_id` (function, line 1019) `static int extract_vlan_id(const char *vlan_name, uint16_t *ret)`
  - `parse_cmdline_vlan` (function, line 1037) `static int parse_cmdline_vlan(Context *context, const char *key, const char *value)`
  - `parse_cmdline_bridge` (function, line 1066) `static int parse_cmdline_bridge(Context *context, const char *key, const char *value)`
  - `parse_cmdline_bond` (function, line 1103) `static int parse_cmdline_bond(Context *context, const char *key, const char *value)`
  - `parse_cmdline_ifname` (function, line 1158) `static int parse_cmdline_ifname(Context *context, const char *key, const char *value)`
  - `parse_cmdline_ifname_policy` (function, line 1190) `static int parse_cmdline_ifname_policy(Context *context, const char *key, const char *value)`
  - `parse_cmdline_item` (function, line 1252) `int parse_cmdline_item(const char *key, const char *value, void *data)`
  - `context_merge_networks` (function, line 1279) `int context_merge_networks(Context *context)`
  - `HASHMAP_FOREACH` (function, line 1297) `HASHMAP_FOREACH(network, context->networks_by_name)`
  - `LIST_FOREACH` (function, line 1307) `LIST_FOREACH(routes, route, all->routes)`
  - `context_clear` (function, line 1319) `void context_clear(Context *context)`
  - `address_dump` (function, line 1328) `static int address_dump(Address *address, FILE *f)`
  - `route_dump` (function, line 1342) `static int route_dump(Route *route, FILE *f)`
  - `network_dump` (function, line 1357) `void network_dump(Network *network, FILE *f)`
  - `netdev_dump` (function, line 1427) `void netdev_dump(NetDev *netdev, FILE *f)`
  - `link_dump` (function, line 1448) `void link_dump(Link *link, FILE *f)`
  - `network_format` (function, line 1477) `int network_format(Network *network, char **ret)`
  - `netdev_format` (function, line 1493) `int netdev_format(NetDev *netdev, char **ret)`
  - `link_format` (function, line 1509) `int link_format(Link *link, char **ret)`

## src/network/generator/network-generator.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Address` (struct, line 34)
  - `Route` (struct, line 44)
  - `Network` (struct, line 54)
  - `NetDev` (struct, line 78)
  - `Link` (struct, line 88)
  - `Context` (struct, line 100)

## src/network/generator/test-network-generator.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_network_one` (function, line 5) `static void test_network_one(const char *ifname, const char *key, const char *value, const char *...`
  - `test_network_two` (function, line 18) `static void test_network_two(const char *ifname,
                             const char *key1, c...`
  - `test_netdev_one` (function, line 36) `static void test_netdev_one(const char *ifname, const char *key, const char *value, const char *e...`
  - `test_link_one` (function, line 49) `static void test_link_one(const char *filename, const char *key, const char *value, const char *e...`
  - `main` (function, line 62) `int main(int argc, char *argv[])`
