# Subsystem: generator

## src/network/generator/network-generator-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_save` (function, line 25) `static int network_save(Network *network, const char *dest_dir)`
  - `netdev_save` (function, line 59) `static int netdev_save(NetDev *netdev, const char *dest_dir)`
  - `link_save` (function, line 90) `static int link_save(Link *link, const char *dest_dir)`
  - `context_save` (function, line 124) `static int context_save(Context *context)`
  - `help` (function, line 150) `static int help(void)`
  - `parse_argv` (function, line 160) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 200) `static int run(int argc, char *argv[])`
  - `NETWORK_UNIT_DIRECTORY` (macro, line 21) `#define NETWORK_UNIT_DIRECTORY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/network/generator/network-generator.h`, `src/shared/creds-util.h`, `src/shared/generator.h`, `src/shared/main-func.h`

## src/network/generator/network-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_free` (function, line 99) `static Address* address_free(Address *address)`
  - `address_new` (function, line 109) `static int address_new(
                Network *network,
                int family,
           ...`
  - `route_free` (function, line 143) `static Route* route_free(Route *route)`
  - `route_new` (function, line 153) `static int route_new(
                Network *network,
                int family,
             ...`
  - `network_free` (function, line 187) `static Network* network_free(Network *network)`
  - `network_new` (function, line 218) `static int network_new(Context *context, const char *name, Network **ret)`
  - `network_get` (function, line 254) `Network* network_get(Context *context, const char *ifname)`
  - `network_acquire` (function, line 260) `static int network_acquire(Context *context, const char *ifname, Network **ret)`
  - `netdev_free` (function, line 275) `static NetDev* netdev_free(NetDev *netdev)`
  - `netdev_new` (function, line 291) `static int netdev_new(Context *context, const char *_kind, const char *_ifname, NetDev **ret)`
  - `netdev_get` (function, line 331) `NetDev* netdev_get(Context *context, const char *ifname)`
  - `netdev_acquire` (function, line 337) `static int netdev_acquire(Context *context, const char *kind, const char *name, NetDev **ret)`
  - `link_free` (function, line 356) `static Link* link_free(Link *link)`
  - `link_new` (function, line 374) `static int link_new(
                Context *context,
                const char *name,
        ...`
  - `link_get` (function, line 428) `Link* link_get(Context *context, const char *filename)`
  - `network_set_dhcp_type` (function, line 434) `static int network_set_dhcp_type(Context *context, const char *ifname, const char *dhcp_type)`
  - `network_set_hostname` (function, line 455) `static int network_set_hostname(Context *context, const char *ifname, const char *hostname)`
  - `network_set_mtu` (function, line 475) `static int network_set_mtu(Context *context, const char *ifname, const char *mtu)`
  - `network_set_mac_address` (function, line 496) `static int network_set_mac_address(Context *context, const char *ifname, const char *mac)`
  - `network_set_address` (function, line 517) `static int network_set_address(
                Context *context,
                const char *ifn...`
  - `network_set_route` (function, line 543) `static int network_set_route(
                Context *context,
                const char *ifnam...`
  - `network_set_dns` (function, line 569) `static int network_set_dns(Context *context, const char *ifname, const char *dns)`
  - `network_set_dhcp_use_dns` (function, line 590) `static int network_set_dhcp_use_dns(Context *context, const char *ifname, bool value)`
  - `network_set_vlan` (function, line 606) `static int network_set_vlan(Context *context, const char *ifname, const char *value)`
  - `network_set_bridge` (function, line 622) `static int network_set_bridge(Context *context, const char *ifname, const char *value)`
  - `network_set_bond` (function, line 638) `static int network_set_bond(Context *context, const char *ifname, const char *value)`
  - `network_set_ntp` (function, line 654) `static int network_set_ntp(Context *context, const char *ifname, const char *value)`
  - `parse_cmdline_ip_mtu_mac` (function, line 675) `static int parse_cmdline_ip_mtu_mac(Context *context, const char *ifname, const char *value)`
  - `extract_ip_address_str` (function, line 696) `static int extract_ip_address_str(int family, const char **ptr, char **ret)`
  - `extract_ip_address` (function, line 735) `static int extract_ip_address(int family, const char **ptr, union in_addr_union *ret)`
  - `extract_netmask_or_prefixlen` (function, line 763) `static int extract_netmask_or_prefixlen(int family, const char **ptr, unsigned char *ret)`
  - `parse_cmdline_ip_address` (function, line 800) `static int parse_cmdline_ip_address(Context *context, int family, const char *value)`
  - `parse_cmdline_ip_interface` (function, line 909) `static int parse_cmdline_ip_interface(Context *context, const char *value)`
  - `parse_cmdline_ip` (function, line 937) `static int parse_cmdline_ip(Context *context, const char *key, const char *value)`
  - `parse_cmdline_rd_route` (function, line 966) `static int parse_cmdline_rd_route(Context *context, const char *key, const char *value)`
  - `parse_cmdline_nameserver` (function, line 997) `static int parse_cmdline_nameserver(Context *context, const char *key, const char *value)`
  - `parse_cmdline_rd_peerdns` (function, line 1007) `static int parse_cmdline_rd_peerdns(Context *context, const char *key, const char *value)`
  - `extract_vlan_id` (function, line 1020) `static int extract_vlan_id(const char *vlan_name, uint16_t *ret)`
  - `parse_cmdline_vlan` (function, line 1038) `static int parse_cmdline_vlan(Context *context, const char *key, const char *value)`
  - `parse_cmdline_bridge` (function, line 1067) `static int parse_cmdline_bridge(Context *context, const char *key, const char *value)`
  - `parse_cmdline_bond` (function, line 1104) `static int parse_cmdline_bond(Context *context, const char *key, const char *value)`
  - `parse_cmdline_ifname` (function, line 1159) `static int parse_cmdline_ifname(Context *context, const char *key, const char *value)`
  - `parse_cmdline_ifname_policy` (function, line 1191) `static int parse_cmdline_ifname_policy(Context *context, const char *key, const char *value)`
  - `parse_cmdline_item` (function, line 1253) `int parse_cmdline_item(const char *key, const char *value, void *data)`
  - `context_merge_networks` (function, line 1280) `int context_merge_networks(Context *context)`
  - `HASHMAP_FOREACH` (function, line 1298) `HASHMAP_FOREACH(network, context->networks_by_name)`
  - `LIST_FOREACH` (function, line 1308) `LIST_FOREACH(routes, route, all->routes)`
  - `context_clear` (function, line 1320) `void context_clear(Context *context)`
  - `address_dump` (function, line 1329) `static int address_dump(Address *address, FILE *f)`
  - `route_dump` (function, line 1343) `static int route_dump(Route *route, FILE *f)`
  - `network_dump` (function, line 1358) `void network_dump(Network *network, FILE *f)`
  - `netdev_dump` (function, line 1428) `void netdev_dump(NetDev *netdev, FILE *f)`
  - `link_dump` (function, line 1449) `void link_dump(Link *link, FILE *f)`
  - `network_format` (function, line 1478) `int network_format(Network *network, char **ret)`
  - `netdev_format` (function, line 1494) `int netdev_format(NetDev *netdev, char **ret)`
  - `link_format` (function, line 1510) `int link_format(Link *link, char **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/generator/network-generator.h`, `src/shared/netif-naming-scheme.h`, `src/shared/vlan-util.h`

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
  - `DHCPType` (enum, line 11)
  - `Address` (type_alias, line 26) `typedef struct Address Address;`
  - `Link` (type_alias, line 28) `typedef struct Link Link;`
  - `NetDev` (type_alias, line 29) `typedef struct NetDev NetDev;`
  - `Network` (type_alias, line 30) `typedef struct Network Network;`
  - `Route` (type_alias, line 31) `typedef struct Route Route;`
  - `Context` (type_alias, line 32) `typedef struct Context Context;`
  - `parse_cmdline_item` (function, line 106) `int parse_cmdline_item(const char *key, const char *value, void *data);`
  - `context_merge_networks` (function, line 107) `int context_merge_networks(Context *context);`
  - `context_clear` (function, line 108) `void context_clear(Context *context);`
  - `network_get` (function, line 110) `Network *network_get(Context *context, const char *ifname);`
  - `network_dump` (function, line 111) `void network_dump(Network *network, FILE *f);`
  - `network_format` (function, line 112) `int network_format(Network *network, char **ret);`
  - `netdev_get` (function, line 114) `NetDev *netdev_get(Context *context, const char *ifname);`
  - `netdev_dump` (function, line 115) `void netdev_dump(NetDev *netdev, FILE *f);`
  - `netdev_format` (function, line 116) `int netdev_format(NetDev *netdev, char **ret);`
  - `link_get` (function, line 118) `Link *link_get(Context *context, const char *filename);`
  - `link_dump` (function, line 119) `void link_dump(Link *link, FILE *f);`
  - `link_format` (function, line 120) `int link_format(Link *link, char **ret);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/include/musl/stdio.h`
- Imported by: `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/network/generator/test-network-generator.c`

## src/network/generator/test-network-generator.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_network_one` (function, line 6) `static void test_network_one(const char *ifname, const char *key, const char *value, const char *...`
  - `test_network_two` (function, line 19) `static void test_network_two(const char *ifname,
                             const char *key1, c...`
  - `test_netdev_one` (function, line 37) `static void test_netdev_one(const char *ifname, const char *key, const char *value, const char *e...`
  - `test_link_one` (function, line 50) `static void test_link_one(const char *filename, const char *key, const char *value, const char *e...`
  - `main` (function, line 63) `int main(int argc, char *argv[])`
- Depends on: `src/network/generator/network-generator.h`, `src/shared/tests.h`
