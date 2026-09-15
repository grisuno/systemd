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
  - `assert` (function, line 30) `assert(network);`
  - `network_dump` (function, line 42) `network_dump(network, f);`
  - `netdev_dump` (function, line 76) `netdev_dump(netdev, f);`
  - `link_dump` (function, line 107) `link_dump(link, f);`
  - `HASHMAP_FOREACH` (function, line 137) `HASHMAP_FOREACH(network, context->networks_by_name) RET_GATHER(r, network_save(network, p));`
  - `printf` (function, line 151) `printf("%s [OPTIONS...] [-- KERNEL_CMDLINE]\n" " -h --help Show this help\n" " --version Show package version\n" " --root=PATH Operate on an alternate filesystem root\n", program_invocation_short_name`
  - `version` (function, line 182) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 192) `default: assert_not_reached();`
  - `log_setup` (function, line 203) `log_setup();`
  - `umask` (function, line 205) `umask(0022);`
  - `RET_GATHER` (function, line 239) `RET_GATHER(ret, context_save(&context));`
  - `DEFINE_MAIN_FUNCTION` (function, line 252) `DEFINE_MAIN_FUNCTION(run);`
  - `NETWORK_UNIT_DIRECTORY` (macro, line 20) `#define NETWORK_UNIT_DIRECTORY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/network/generator/network-generator.h`, `src/shared/creds-util.h`, `src/shared/generator.h`, `src/shared/main-func.h`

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
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 60) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(dracut_dhcp_type, DHCPType);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 76) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(networkd_dhcp_type, DHCPType);`
  - `mfree` (function, line 105) `return mfree(address);`
  - `assert` (function, line 118) `assert(network);`
  - `LIST_PREPEND` (function, line 133) `LIST_PREPEND(addresses, network->addresses, address);`
  - `free` (function, line 193) `free(network->ifname);`
  - `strv_free` (function, line 196) `strv_free(network->dns);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 210) `DEFINE_TRIVIAL_CLEANUP_FUNC(Network*, network_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 212) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( network_hash_ops, char, string_hash_func, string_compare_func, Network, network_free);`
  - `TAKE_PTR` (function, line 249) `TAKE_PTR(network);`
  - `hashmap_get` (function, line 257) `return hashmap_get(context->networks_by_name, ifname);`
  - `HW_ADDR_TO_STR_FULL` (function, line 402) `HW_ADDR_TO_STR_FULL(mac, HW_ADDR_TO_STRING_NO_COLON));`
  - `free_and_strdup` (function, line 471) `return free_and_strdup(&network->hostname, hostname);`
  - `strv_extend` (function, line 586) `return strv_extend(&network->dns, dns);`
  - `assert_se` (function, line 1314) `assert_se(hashmap_remove(context->networks_by_name, "") == all);`
  - `hashmap_free` (function, line 1323) `hashmap_free(context->networks_by_name);`
  - `fprintf` (function, line 1332) `fprintf(f, "\n[Address]\n" "Address=%s\n", IN_ADDR_PREFIX_TO_STRING(address->family, &address->address, address->prefixlen));`
  - `fputs` (function, line 1346) `fputs("\n[Route]\n", f);`
  - `STRV_FOREACH` (function, line 1400) `STRV_FOREACH(v, network->vlan) fprintf(f, "VLAN=%s\n", *v);`
  - `fputstrv` (function, line 1467) `fputstrv(f, link->policies, " ", NULL);`
  - `fputc` (function, line 1468) `fputc('\n', f);`
  - `memstream_finalize` (function, line 1490) `return memstream_finalize(&m, ret, NULL);`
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
  - `LIST_FIELDS` (function, line 40) `LIST_FIELDS(Address, addresses);`
  - `LIST_HEAD` (function, line 73) `LIST_HEAD(Address, addresses);`
  - `parse_cmdline_item` (function, line 105) `int parse_cmdline_item(const char *key, const char *value, void *data);`
  - `context_merge_networks` (function, line 107) `int context_merge_networks(Context *context);`
  - `context_clear` (function, line 108) `void context_clear(Context *context);`
  - `network_get` (function, line 109) `Network *network_get(Context *context, const char *ifname);`
  - `network_dump` (function, line 111) `void network_dump(Network *network, FILE *f);`
  - `network_format` (function, line 112) `int network_format(Network *network, char **ret);`
  - `netdev_get` (function, line 113) `NetDev *netdev_get(Context *context, const char *ifname);`
  - `netdev_dump` (function, line 115) `void netdev_dump(NetDev *netdev, FILE *f);`
  - `netdev_format` (function, line 116) `int netdev_format(NetDev *netdev, char **ret);`
  - `link_get` (function, line 117) `Link *link_get(Context *context, const char *filename);`
  - `link_dump` (function, line 119) `void link_dump(Link *link, FILE *f);`
  - `link_format` (function, line 120) `int link_format(Link *link, char **ret);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/include/musl/stdio.h`
- Imported by: `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/network/generator/test-network-generator.c`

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
  - `log_debug` (function, line 10) `log_debug("/* %s(%s=%s) */", __func__, key, value);`
  - `ASSERT_OK` (function, line 12) `ASSERT_OK(parse_cmdline_item(key, value, &context));`
  - `ASSERT_NOT_NULL` (function, line 14) `ASSERT_NOT_NULL((network = network_get(&context, ifname)));`
  - `ASSERT_STREQ` (function, line 16) `ASSERT_STREQ(output, expected);`
  - `test_setup_logging` (function, line 64) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/network/generator/network-generator.h`, `src/shared/tests.h`
