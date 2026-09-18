# Subsystem: network

## src/network/fuzz-netdev-parser.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/network/networkd-manager.h`

## src/network/fuzz-network-parser.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/network/networkd-manager.h`

## src/network/networkctl-address-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_address_labels` (function, line 13) `static int dump_address_labels(sd_netlink *rtnl)`
  - `verb_list_address_labels` (function, line 92) `int verb_list_address_labels(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/network/networkctl-address-label.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-address-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_address_labels` (function, line 6) `int verb_list_address_labels(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-address-label.c`, `src/network/networkctl.c`

## src/network/networkctl-config-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ReloadFlags` (enum, line 35)
  - `LinkConfigType` (enum, line 40)
  - `get_config_files_by_name` (function, line 56) `static int get_config_files_by_name(
                const char *name,
                bool allow...`
  - `STRV_FOREACH` (function, line 68) `STRV_FOREACH(i, NETWORK_DIRS)`
  - `get_dropin_by_name` (function, line 121) `static int get_dropin_by_name(
                const char *name,
                char * const *dr...`
  - `STRV_FOREACH` (function, line 129) `STRV_FOREACH(i, dropins)
                if (path_equal_filename(*i, name))`
  - `get_network_files_by_link` (function, line 145) `static int get_network_files_by_link(
                const char *link,
                int ifind...`
  - `get_netdev_files_by_link` (function, line 178) `static int get_netdev_files_by_link(
                const char *link,
                int ifinde...`
  - `get_link_files_by_link` (function, line 211) `static int get_link_files_by_link(const char *link, bool ignore_missing, char **ret_path, char **...`
  - `get_config_files_by_link_config` (function, line 252) `static int get_config_files_by_link_config(
                const char *ifname,
                L...`
  - `parse_link_config` (function, line 289) `static int parse_link_config(const char *link_config, char **ret_ifname, LinkConfigType *ret_type)`
  - `add_config_to_edit` (function, line 323) `static int add_config_to_edit(
                EditFileContext *context,
                const ch...`
  - `reload_daemons` (function, line 393) `static int reload_daemons(ReloadFlags flags)`
  - `verb_edit` (function, line 420) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 444) `STRV_FOREACH(name, args)`
  - `cat_files_by_link_one` (function, line 520) `static int cat_files_by_link_one(
                const char *ifname,
                LinkConfigT...`
  - `cat_files_by_link_config` (function, line 554) `static int cat_files_by_link_config(const char *link_config, sd_netlink **rtnl, bool *first)`
  - `verb_cat` (function, line 580) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 591) `STRV_FOREACH(name, args)`
  - `verb_mask` (function, line 633) `int verb_mask(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 641) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_unmask` (function, line 697) `int verb_unmask(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 701) `STRV_FOREACH(name, strv_skip(argv, 1))`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkctl-config-file.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/edit-util.h`, `src/shared/mkdir-label.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/selinux-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-device.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/networkctl-config-file.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_edit` (function, line 6) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_cat` (function, line 7) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_mask` (function, line 9) `int verb_mask(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_unmask` (function, line 10) `int verb_unmask(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-config-file.c`, `src/network/networkctl.c`

## src/network/networkctl-description.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_manager_description` (function, line 16) `static int dump_manager_description(sd_varlink *vl)`
  - `dump_link_description` (function, line 32) `static int dump_link_description(sd_varlink *vl, char * const *patterns)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 49) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(v, "Interfaces"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 64) `JSON_VARIANT_ARRAY_FOREACH(a, sd_json_variant_by_key(i, "AlternativeNames"))
                    ...`
  - `dump_description` (function, line 99) `int dump_description(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/systemd/sd-varlink.h`

## src/network/networkctl-description.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_description` (function, line 4) `int dump_description(int argc, char *argv[]);`
- Imported by: `src/network/networkctl-description.c`, `src/network/networkctl-list.c`, `src/network/networkctl-status-link.c`

## src/network/networkctl-dump-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_list` (function, line 19) `int dump_list(Table *table, const char *key, char * const *l)`
  - `ieee_oui` (function, line 38) `int ieee_oui(sd_hwdb *hwdb, const struct ether_addr *mac, char **ret)`
  - `get_gateway_description` (function, line 68) `static int get_gateway_description(
                sd_netlink *rtnl,
                sd_hwdb *hw...`
  - `dump_gateways` (function, line 177) `int dump_gateways(sd_netlink *rtnl, sd_hwdb *hwdb, Table *table, int ifindex)`
  - `FOREACH_ARRAY` (function, line 189) `FOREACH_ARRAY(local, local_addrs, n)`
  - `dump_addresses` (function, line 211) `int dump_addresses(
                sd_netlink *rtnl,
                sd_dhcp_lease *lease,
     ...`
  - `FOREACH_ARRAY` (function, line 232) `FOREACH_ARRAY(local, local_addrs, n)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/format-ifname.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkctl-dump-util.h`, `src/shared/format-table.h`, `src/shared/local-addresses.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-hwdb.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-dump-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_list` (function, line 6) `int dump_list(Table *table, const char *key, char * const *l);`
  - `ieee_oui` (function, line 7) `int ieee_oui(sd_hwdb *hwdb, const struct ether_addr *mac, char **ret);`
  - `dump_gateways` (function, line 8) `int dump_gateways(sd_netlink *rtnl, sd_hwdb *hwdb, Table *table, int ifindex);`
  - `dump_addresses` (function, line 9) `int dump_addresses(sd_netlink *rtnl, sd_dhcp_lease *lease, Table *table, int ifindex);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-dump-util.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`

## src/network/networkctl-journal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_output_flags` (function, line 14) `static OutputFlags get_output_flags(void)`
  - `show_logs` (function, line 21) `int show_logs(int ifindex, const char *ifname)`
- Depends on: `src/basic/ansi-color.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/network/networkctl-journal.h`, `src/network/networkctl.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/systemd/sd-journal.h`

## src/network/networkctl-journal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `show_logs` (function, line 4) `int show_logs(int ifindex, const char *ifname);`
- Imported by: `src/network/networkctl-journal.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`

## src/network/networkctl-link-info.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_info_array_free` (function, line 25) `LinkInfo* link_info_array_free(LinkInfo *array)`
  - `link_info_compare` (function, line 38) `static int link_info_compare(const LinkInfo *a, const LinkInfo *b)`
  - `decode_netdev` (function, line 42) `static int decode_netdev(sd_netlink_message *m, LinkInfo *info)`
  - `decode_link` (function, line 158) `static int decode_link(
                sd_netlink_message *m,
                LinkInfo *info,
  ...`
  - `STRV_FOREACH` (function, line 202) `STRV_FOREACH(p, altnames)
                                if (strv_fnmatch_full(patterns, *p, 0, ...`
  - `acquire_link_bitrates` (function, line 281) `static int acquire_link_bitrates(LinkInfo *link)`
  - `acquire_ether_link_info` (function, line 309) `static void acquire_ether_link_info(int *fd, LinkInfo *link)`
  - `acquire_wlan_link_info` (function, line 322) `static void acquire_wlan_link_info(LinkInfo *link)`
  - `acquire_link_info` (function, line 355) `int acquire_link_info(sd_varlink *vl, sd_netlink *rtnl, char * const *patterns, LinkInfo **ret)`
  - `RCVBUF_SIZE` (macro, line 23) `#define RCVBUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/glob-util.h`, `src/basic/sort-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/include/uapi/linux/if_tunnel.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkctl-link-info.h`, `src/network/networkctl-util.h`, `src/shared/wifi-util.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-link-info.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxLanInfo` (struct, line 13)
  - `LinkInfo` (struct, line 34)
  - `vni` (type_alias, line 12) `typedef struct VxLanInfo { uint32_t vni;`
  - `name` (type_alias, line 33) `typedef struct LinkInfo { char name[IFNAMSIZ+1];`
  - `link_info_array_free` (function, line 134) `LinkInfo* link_info_array_free(LinkInfo *array);`
  - `acquire_link_info` (function, line 137) `int acquire_link_info(sd_varlink *vl, sd_netlink *rtnl, char * const *patterns, LinkInfo **ret);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/nl80211.h`, `src/shared/ethtool-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-link-info.c`, `src/network/networkctl-list.c`, `src/network/networkctl-status-link.c`

## src/network/networkctl-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_list_links` (function, line 15) `int verb_list_links(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 55) `FOREACH_ARRAY(link, links, c)`
- Depends on: `src/basic/alloc-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-link-info.h`, `src/network/networkctl-list.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/shared/netif-util.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/networkctl-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_links` (function, line 6) `int verb_list_links(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-list.c`, `src/network/networkctl.c`

## src/network/networkctl-lldp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InterfaceInfo` (struct, line 17)
  - `LLDPNeighborInfo` (struct, line 40)
  - `ifindex` (type_alias, line 16) `typedef struct InterfaceInfo { int ifindex;`
  - `interface_info_done` (function, line 24) `static void interface_info_done(InterfaceInfo *p)`
  - `dump_lldp_neighbors` (function, line 61) `int dump_lldp_neighbors(sd_varlink *vl, Table *table, int ifindex)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 79) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 90) `JSON_VARIANT_ARRAY_FOREACH(neighbor, info.v)`
  - `lldp_capabilities_to_string` (function, line 114) `static char* lldp_capabilities_to_string(uint64_t x)`
  - `lldp_capabilities_legend` (function, line 132) `static void lldp_capabilities_legend(uint16_t x)`
  - `interface_match_pattern` (function, line 164) `static bool interface_match_pattern(const InterfaceInfo *info, char * const *patterns)`
  - `dump_lldp_neighbors_json` (function, line 185) `static int dump_lldp_neighbors_json(sd_json_variant *reply, char * const *patterns)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 197) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `verb_link_lldp_status` (function, line 222) `int verb_link_lldp_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 268) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 279) `JSON_VARIANT_ARRAY_FOREACH(neighbor, info.v)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`

## src/network/networkctl-lldp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_lldp_neighbors` (function, line 6) `int dump_lldp_neighbors(sd_varlink *vl, Table *table, int ifindex);`
  - `verb_link_lldp_status` (function, line 7) `int verb_link_lldp_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl.c`

## src/network/networkctl-misc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LinkVarlinkAction` (struct, line 78)
  - `parse_interfaces` (function, line 21) `static int parse_interfaces(sd_netlink **rtnl, char *argv[], OrderedSet **ret)`
  - `STRV_FOREACH` (function, line 31) `STRV_FOREACH(s, strv_skip(argv, 1))`
  - `verb_link_delete` (function, line 46) `int verb_link_delete(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `ORDERED_SET_FOREACH` (function, line 56) `ORDERED_SET_FOREACH(p, indexes)`
  - `verb_link_varlink_simple_method` (function, line 75) `int verb_link_varlink_simple_method(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ELEMENT` (function, line 94) `FOREACH_ELEMENT(i, link_varlink_action_table)
                if (streq(argv[0], i->verb))`
  - `verb_reload` (function, line 125) `int verb_reload(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_persistent_storage` (function, line 129) `int verb_persistent_storage(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-ifname.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-misc.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bus-util.h`, `src/shared/polkit-agent.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-misc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_link_delete` (function, line 6) `int verb_link_delete(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_link_varlink_simple_method` (function, line 7) `int verb_link_varlink_simple_method(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_reload` (function, line 8) `int verb_reload(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_persistent_storage` (function, line 9) `int verb_persistent_storage(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-misc.c`, `src/network/networkctl.c`

## src/network/networkctl-status-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LeaseInfo` (struct, line 42)
  - `lease_info_done` (function, line 47) `static void lease_info_done(LeaseInfo *p)`
  - `dump_dhcp_leases` (function, line 53) `static int dump_dhcp_leases(Table *table, const char *prefix, const LinkInfo *link)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 75) `JSON_VARIANT_ARRAY_FOREACH(lease, leases)`
  - `dump_ifindexes` (function, line 104) `static int dump_ifindexes(Table *table, const char *prefix, const int *ifindexes)`
  - `dump_statistics` (function, line 141) `static int dump_statistics(Table *table, const LinkInfo *info)`
  - `dump_hw_address` (function, line 167) `static int dump_hw_address(Table *table, sd_hwdb *hwdb, const char *field, const struct hw_addr_d...`
  - `table_add_string_line` (function, line 193) `static int table_add_string_line(Table *table, const char *key, const char *value)`
  - `format_config_files` (function, line 211) `static int format_config_files(char ***files, const char *main_config)`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(d, *files)`
  - `link_status_one` (function, line 231) `static int link_status_one(
                sd_netlink *rtnl,
                sd_hwdb *hwdb,
    ...`
  - `verb_link_status` (function, line 910) `int verb_link_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 947) `FOREACH_ARRAY(i, links, c)`
  - `DUMP_STATS_ONE` (macro, line 129) `#define DUMP_STATS_ONE(name, val_name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd-network/network-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-journal.h`, `src/network/networkctl-link-info.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-status-link.h`, `src/network/networkctl-status-system.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bond-util.h`, `src/shared/bridge-util.h`, `src/shared/format-table.h`, `src/shared/geneve-util.h`, `src/shared/ipvlan-util.h`, `src/shared/macvlan-util.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-dhcp-client-id.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-hwdb.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`, `src/systemd/sd-varlink.h`

## src/network/networkctl-status-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_link_status` (function, line 6) `int verb_link_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-status-link.c`, `src/network/networkctl.c`

## src/network/networkctl-status-system.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ifindex_str_compare_func` (function, line 19) `static int ifindex_str_compare_func(char * const *a, char * const *b)`
  - `get_netifs` (function, line 33) `static int get_netifs(char **ret)`
  - `system_status` (function, line 58) `int system_status(sd_netlink *rtnl, sd_hwdb *hwdb)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-journal.h`, `src/network/networkctl-status-system.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/systemd/sd-network.h`

## src/network/networkctl-status-system.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `system_status` (function, line 6) `int system_status(sd_netlink *rtnl, sd_hwdb *hwdb);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`

## src/network/networkctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_connect_networkd` (function, line 16) `int varlink_connect_networkd(sd_varlink **ret_varlink)`
  - `reload_networkd` (function, line 63) `int reload_networkd(void)`
  - `reload_udevd` (function, line 80) `int reload_udevd(void)`
  - `networkd_is_running` (function, line 97) `bool networkd_is_running(void)`
  - `operational_state_to_color` (function, line 116) `void operational_state_to_color(const char *name, const char *state, const char **on, const char ...`
  - `setup_state_to_color` (function, line 136) `void setup_state_to_color(const char *state, const char **on, const char **off)`
  - `online_state_to_color` (function, line 160) `void online_state_to_color(const char *state, const char **on, const char **off)`
  - `acquire_link_description` (function, line 179) `int acquire_link_description(sd_varlink *vl, int ifindex, sd_json_variant **ret)`
  - `json_variant_find_object` (function, line 199) `int json_variant_find_object(sd_json_variant *v, char * const *object_names, sd_json_variant **ret)`
  - `STRV_FOREACH` (function, line 206) `STRV_FOREACH(name, object_names)`
- Depends on: `src/basic/ansi-color.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bus-util.h`, `src/shared/polkit-agent.h`

## src/network/networkctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_connect_networkd` (function, line 6) `int varlink_connect_networkd(sd_varlink **ret_varlink);`
  - `reload_networkd` (function, line 7) `int reload_networkd(void);`
  - `reload_udevd` (function, line 8) `int reload_udevd(void);`
  - `networkd_is_running` (function, line 9) `bool networkd_is_running(void);`
  - `operational_state_to_color` (function, line 11) `void operational_state_to_color(const char *name, const char *state, const char **on, const char **off);`
  - `setup_state_to_color` (function, line 12) `void setup_state_to_color(const char *state, const char **on, const char **off);`
  - `online_state_to_color` (function, line 13) `void online_state_to_color(const char *state, const char **on, const char **off);`
  - `acquire_link_description` (function, line 15) `int acquire_link_description(sd_varlink *vl, int ifindex, sd_json_variant **ret);`
  - `json_variant_find_object` (function, line 16) `int json_variant_find_object(sd_json_variant *v, char * const *object_names, sd_json_variant **ret);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-list.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`

## src/network/networkctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 41) `static int help(void)`
  - `parse_argv` (function, line 95) `static int parse_argv(int argc, char *argv[])`
  - `networkctl_main` (function, line 224) `static int networkctl_main(int argc, char *argv[])`
  - `run` (function, line 248) `static int run(int argc, char* argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/network/networkctl-address-label.h`, `src/network/networkctl-config-file.h`, `src/network/networkctl-list.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-misc.h`, `src/network/networkctl-status-link.h`, `src/network/networkctl.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`

## src/network/networkctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_pager_flags` (variable, line 7) `extern PagerFlags arg_pager_flags;`
  - `arg_legend` (variable, line 8) `extern bool arg_legend;`
  - `arg_no_reload` (variable, line 9) `extern bool arg_no_reload;`
  - `arg_all` (variable, line 10) `extern bool arg_all;`
  - `arg_stats` (variable, line 11) `extern bool arg_stats;`
  - `arg_full` (variable, line 12) `extern bool arg_full;`
  - `arg_runtime` (variable, line 13) `extern bool arg_runtime;`
  - `arg_stdin` (variable, line 14) `extern bool arg_stdin;`
  - `arg_lines` (variable, line 15) `extern unsigned arg_lines;`
  - `arg_drop_in` (variable, line 16) `extern char *arg_drop_in;`
  - `arg_json_format_flags` (variable, line 17) `extern sd_json_format_flags_t arg_json_format_flags;`
  - `arg_ask_password` (variable, line 18) `extern bool arg_ask_password;`
- Depends on: `src/shared/pager.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-address-label.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-journal.c`, `src/network/networkctl-list.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`, `src/network/networkctl.c`

## src/network/networkd-address-generation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `IPv6Token` (struct, line 41)
  - `AddressGenerationType` (enum, line 33)
  - `ipv6_token_hash_func` (function, line 51) `static void ipv6_token_hash_func(const IPv6Token *p, struct siphash *state)`
  - `ipv6_token_compare_func` (function, line 57) `static int ipv6_token_compare_func(const IPv6Token *a, const IPv6Token *b)`
  - `ipv6_token_new` (function, line 87) `static int ipv6_token_new(AddressGenerationType type, const struct in6_addr *addr, const sd_id128...`
  - `ipv6_token_add` (function, line 110) `static int ipv6_token_add(Set **tokens, AddressGenerationType type, const struct in6_addr *addr, ...`
  - `ipv6_token_put_by_addr` (function, line 123) `static int ipv6_token_put_by_addr(Hashmap **tokens_by_address, const struct in6_addr *addr, IPv6T...`
  - `ipv6_token_type_put_by_addr` (function, line 146) `static int ipv6_token_type_put_by_addr(Hashmap **tokens_by_addr, const struct in6_addr *addr, Add...`
  - `generate_eui64_address` (function, line 160) `static int generate_eui64_address(const Link *link, const struct in6_addr *prefix, struct in6_add...`
  - `stable_private_address_is_valid` (function, line 193) `static bool stable_private_address_is_valid(const struct in6_addr *addr)`
  - `generate_stable_private_address_one` (function, line 210) `static void generate_stable_private_address_one(
                Link *link,
                cons...`
  - `generate_stable_private_address` (function, line 249) `static int generate_stable_private_address(
                Link *link,
                const sd_...`
  - `generate_addresses` (function, line 309) `static int generate_addresses(
                Link *link,
                Set *tokens,
         ...`
  - `SET_FOREACH` (function, line 331) `SET_FOREACH(j, tokens)`
  - `dhcp_pd_generate_addresses` (function, line 384) `int dhcp_pd_generate_addresses(Link *link, const struct in6_addr *prefix, Hashmap **ret)`
  - `ndisc_generate_addresses` (function, line 388) `int ndisc_generate_addresses(Link *link, const struct in6_addr *prefix, uint8_t prefixlen, Hashma...`
  - `radv_generate_addresses` (function, line 392) `int radv_generate_addresses(Link *link, Set *tokens, const struct in6_addr *prefix, uint8_t prefi...`
  - `regenerate_address` (function, line 396) `int regenerate_address(Address *address, Link *link)`
  - `config_parse_address_generation_type` (function, line 429) `int config_parse_address_generation_type(
                const char *unit,
                const...`
  - `DAD_CONFLICTS_IDGEN_RETRIES_RFC7217` (macro, line 19) `#define DAD_CONFLICTS_IDGEN_RETRIES_RFC7217`
  - `SUBNET_ROUTER_ANYCAST_ADDRESS` (macro, line 22) `#define SUBNET_ROUTER_ANYCAST_ADDRESS`
  - `SUBNET_ROUTER_ANYCAST_PREFIXLEN` (macro, line 23) `#define SUBNET_ROUTER_ANYCAST_PREFIXLEN`
  - `RESERVED_INTERFACE_IDENTIFIERS_ADDRESS` (macro, line 24) `#define RESERVED_INTERFACE_IDENTIFIERS_ADDRESS`
  - `RESERVED_INTERFACE_IDENTIFIERS_PREFIXLEN` (macro, line 25) `#define RESERVED_INTERFACE_IDENTIFIERS_PREFIXLEN`
  - `RESERVED_SUBNET_ANYCAST_ADDRESSES` (macro, line 26) `#define RESERVED_SUBNET_ANYCAST_ADDRESSES`
  - `RESERVED_SUBNET_ANYCAST_PREFIXLEN` (macro, line 27) `#define RESERVED_SUBNET_ANYCAST_PREFIXLEN`
  - `DHCP_PD_APP_ID` (macro, line 29) `#define DHCP_PD_APP_ID`
  - `NDISC_APP_ID` (macro, line 30) `#define NDISC_APP_ID`
  - `RADV_APP_ID` (macro, line 31) `#define RADV_APP_ID`
- Depends on: `src/basic/alloc-util.h`, `src/basic/arphrd-util.h`, `src/basic/hash-funcs.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/systemd/sd-id128.h`

## src/network/networkd-address-generation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_pd_generate_addresses` (function, line 8) `int dhcp_pd_generate_addresses(Link *link, const struct in6_addr *prefix, Hashmap **ret);`
  - `ndisc_generate_addresses` (function, line 9) `int ndisc_generate_addresses(Link *link, const struct in6_addr *prefix, uint8_t prefixlen, Hashmap **ret);`
  - `radv_generate_addresses` (function, line 10) `int radv_generate_addresses(Link *link, Set *tokens, const struct in6_addr *prefix, uint8_t prefixlen, Hashmap **ret);`
  - `regenerate_address` (function, line 12) `int regenerate_address(Address *address, Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-generation.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-radv.c`

## src/network/networkd-address-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_label_free` (function, line 19) `AddressLabel *address_label_free(AddressLabel *label)`
  - `address_label_new_static` (function, line 47) `static int address_label_new_static(
                Manager *manager,
                Network *n...`
  - `link_address_label_configure_handler` (function, line 95) `static int link_address_label_configure_handler(
                sd_netlink *rtnl,
              ...`
  - `manager_address_label_configure_handler` (function, line 123) `static int manager_address_label_configure_handler(
                sd_netlink *rtnl,
           ...`
  - `address_label_fill_message` (function, line 150) `static int address_label_fill_message(AddressLabel *label, sd_netlink_message *m)`
  - `link_address_label_configure` (function, line 167) `static int link_address_label_configure(AddressLabel *label, Link *link, Request *req)`
  - `manager_address_label_configure` (function, line 190) `static int manager_address_label_configure(AddressLabel *label, Manager *manager, Request *req)`
  - `link_address_label_process_request` (function, line 210) `static int link_address_label_process_request(Request *req, Link *link, void *userdata)`
  - `manager_address_label_process_request` (function, line 231) `static int manager_address_label_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_address_labels` (function, line 246) `int link_request_static_address_labels(Link *link)`
  - `HASHMAP_FOREACH` (function, line 255) `HASHMAP_FOREACH(label, link->network->address_labels_by_section)`
  - `manager_request_static_address_labels` (function, line 276) `int manager_request_static_address_labels(Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 284) `HASHMAP_FOREACH(label, manager->address_labels_by_section)`
  - `address_label_section_verify` (function, line 312) `static int address_label_section_verify(AddressLabel *label)`
  - `drop_invalid_address_labels` (function, line 328) `static void drop_invalid_address_labels(Hashmap *address_labels_by_section)`
  - `network_drop_invalid_address_labels` (function, line 336) `void network_drop_invalid_address_labels(Network *network)`
  - `manager_drop_invalid_address_labels` (function, line 341) `void manager_drop_invalid_address_labels(Manager *manager)`
  - `config_parse_ipv6_address_label_prefix` (function, line 346) `static int config_parse_ipv6_address_label_prefix(
                const char *unit,
            ...`
  - `config_parse_ipv6_address_label` (function, line 386) `static int config_parse_ipv6_address_label(
                const char *unit,
                con...`
  - `config_parse_ipv6_address_label_section` (function, line 419) `int config_parse_ipv6_address_label_section(
                const char *unit,
                co...`
  - `log_label_section` (macro, line 302) `#define log_label_section(label, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_addr.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/network/networkd-address-label.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-address-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AddressLabel` (struct, line 8)
  - `IPv6AddressLabelConfParserType` (enum, line 27)
  - `address_label_free` (function, line 19) `AddressLabel *address_label_free(AddressLabel *label);`
  - `network_drop_invalid_address_labels` (function, line 21) `void network_drop_invalid_address_labels(Network *network);`
  - `manager_drop_invalid_address_labels` (function, line 22) `void manager_drop_invalid_address_labels(Manager *manager);`
  - `link_request_static_address_labels` (function, line 24) `int link_request_static_address_labels(Link *link);`
  - `manager_request_static_address_labels` (function, line 25) `int manager_request_static_address_labels(Manager *manager);`
- Depends on: `src/include/override/netinet/in.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-label.c`, `src/network/networkd-conf.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.c`

## src/network/networkd-address-pool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_pool_new` (function, line 14) `static int address_pool_new(
                Manager *m,
                int family,
            ...`
  - `address_pool_new_from_string` (function, line 45) `static int address_pool_new_from_string(
                Manager *m,
                int family,
...`
  - `address_pool_setup_default` (function, line 64) `int address_pool_setup_default(Manager *m)`
  - `address_intersect` (function, line 89) `static bool address_intersect(
                const Address *a,
                int family,
    ...`
  - `address_pool_prefix_is_taken` (function, line 104) `static bool address_pool_prefix_is_taken(
                AddressPool *p,
                const u...`
  - `ORDERED_SET_FOREACH` (function, line 130) `ORDERED_SET_FOREACH(req, p->manager->request_queue)`
  - `address_pool_acquire_one` (function, line 141) `static int address_pool_acquire_one(AddressPool *p, int family, unsigned prefixlen, union in_addr...`
  - `address_pool_acquire` (function, line 173) `int address_pool_acquire(Manager *m, int family, unsigned prefixlen, union in_addr_union *found)`
  - `ORDERED_SET_FOREACH` (function, line 182) `ORDERED_SET_FOREACH(p, m->address_pools)`
  - `RANDOM_PREFIX_TRIAL_MAX` (macro, line 12) `#define RANDOM_PREFIX_TRIAL_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`

## src/network/networkd-address-pool.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AddressPool` (struct, line 7)
  - `address_pool_setup_default` (function, line 15) `int address_pool_setup_default(Manager *m);`
  - `address_pool_acquire` (function, line 16) `int address_pool_acquire(Manager *m, int family, unsigned prefixlen, union in_addr_union *found);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-manager.c`

## src/network/networkd-address.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_flags_to_string_alloc` (function, line 76) `int address_flags_to_string_alloc(uint32_t flags, int family, char **ret)`
  - `address_state_from_scope` (function, line 107) `static LinkAddressState address_state_from_scope(uint8_t scope)`
  - `link_get_address_states` (function, line 120) `void link_get_address_states(
                Link *link,
                LinkAddressState *ret_i...`
  - `SET_FOREACH` (function, line 131) `SET_FOREACH(address, link->addresses)`
  - `address_new` (function, line 173) `int address_new(Address **ret)`
  - `address_new_static` (function, line 194) `int address_new_static(Network *network, const char *filename, unsigned section_line, Address **ret)`
  - `address_detach_impl` (function, line 235) `static Address* address_detach_impl(Address *address)`
  - `address_detach` (function, line 260) `static void address_detach(Address *address)`
  - `address_free` (function, line 266) `static Address* address_free(Address *address)`
  - `address_lifetime_is_valid` (function, line 282) `static bool address_lifetime_is_valid(const Address *a)`
  - `address_is_ready` (function, line 290) `bool address_is_ready(const Address *a)`
  - `link_check_addresses_ready` (function, line 309) `bool link_check_addresses_ready(Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 317) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 336) `SET_FOREACH(a, link->addresses)`
  - `link_mark_addresses` (function, line 353) `void link_mark_addresses(Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 358) `SET_FOREACH(a, link->addresses)`
  - `address_get_broadcast` (function, line 366) `static int address_get_broadcast(const Address *a, Link *link, struct in_addr *ret)`
  - `address_set_broadcast` (function, line 417) `static void address_set_broadcast(Address *a, Link *link)`
  - `address_set_cinfo` (function, line 422) `static void address_set_cinfo(Manager *m, const Address *a, struct ifa_cacheinfo *cinfo)`
  - `address_set_lifetime` (function, line 437) `static void address_set_lifetime(Manager *m, Address *a, const struct ifa_cacheinfo *cinfo)`
  - `address_is_static_null` (function, line 450) `static bool address_is_static_null(const Address *address)`
  - `address_ipv4_prefix` (function, line 463) `static int address_ipv4_prefix(const Address *a, struct in_addr *ret)`
  - `address_hash_func` (function, line 480) `void address_hash_func(const Address *a, struct siphash *state)`
  - `address_compare_func` (function, line 509) `int address_compare_func(const Address *a1, const Address *a2)`
  - `address_can_update` (function, line 551) `bool address_can_update(const Address *existing, const Address *requesting)`
  - `address_dup` (function, line 626) `int address_dup(const Address *src, Address **ret)`
  - `address_set_masquerade` (function, line 666) `static int address_set_masquerade(Address *address, bool add)`
  - `address_modify_nft_set_context` (function, line 703) `static void address_modify_nft_set_context(Address *address, bool add, NFTSetContext *nft_set_con...`
  - `FOREACH_ARRAY` (function, line 712) `FOREACH_ARRAY(nft_set, nft_set_context->sets, nft_set_context->n_sets)`
  - `address_modify_nft_set` (function, line 748) `static void address_modify_nft_set(Address *address, bool add)`
  - `address_attach` (function, line 778) `static int address_attach(Link *link, Address *address)`
  - `address_update` (function, line 796) `static int address_update(Address *address)`
  - `address_removed_maybe_kernel_dad` (function, line 834) `static int address_removed_maybe_kernel_dad(Link *link, Address *address)`
  - `address_drop` (function, line 874) `static int address_drop(Address *in, bool removed_by_us)`
  - `address_match_null` (function, line 909) `static bool address_match_null(const Address *a, const Address *null_address)`
  - `address_get_request` (function, line 930) `static int address_get_request(Link *link, const Address *address, Request **ret)`
  - `address_get` (function, line 971) `int address_get(Link *link, const Address *in, Address **ret)`
  - `address_get_harder` (function, line 998) `int address_get_harder(Link *link, const Address *in, Address **ret)`
  - `link_get_address_full` (function, line 1018) `int link_get_address_full(
                Link *link,
                int family,
              ...`
  - `SET_FOREACH` (function, line 1071) `SET_FOREACH(a, link->addresses)`
  - `manager_get_address_full` (function, line 1093) `int manager_get_address_full(
                Manager *manager,
                int family,
     ...`
  - `HASHMAP_FOREACH` (function, line 1107) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `format_lifetime` (function, line 1118) `const char* format_lifetime(char *buf, size_t l, usec_t lifetime_usec)`
  - `log_address_debug` (function, line 1131) `void log_address_debug(const Address *address, const char *str, const Link *link)`
  - `address_forget` (function, line 1164) `static void address_forget(Link *link, Address *address, bool removed_by_us, const char *msg)`
  - `address_set_netlink_message` (function, line 1181) `static int address_set_netlink_message(const Address *address, sd_netlink_message *m, Link *link)`
  - `address_remove_handler` (function, line 1210) `static int address_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `address_remove` (function, line 1235) `int address_remove(Address *address, Link *link)`
  - `address_remove_and_cancel` (function, line 1272) `int address_remove_and_cancel(Address *address, Link *link)`
  - `link_address_is_dynamic` (function, line 1299) `bool link_address_is_dynamic(const Link *link, const Address *address)`
  - `SET_FOREACH` (function, line 1316) `SET_FOREACH(route, link->manager->routes)`
  - `link_drop_ipv6ll_addresses` (function, line 1340) `int link_drop_ipv6ll_addresses(Link *link)`
  - `link_drop_unmanaged_addresses` (function, line 1424) `int link_drop_unmanaged_addresses(Link *link)`
  - `SET_FOREACH` (function, line 1432) `SET_FOREACH(address, link->addresses)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1462) `ORDERED_HASHMAP_FOREACH(address, link->network->addresses_by_section)`
  - `SET_FOREACH` (function, line 1476) `SET_FOREACH(address, link->addresses)`
  - `link_drop_static_addresses` (function, line 1486) `int link_drop_static_addresses(Link *link)`
  - `SET_FOREACH` (function, line 1492) `SET_FOREACH(address, link->addresses)`
  - `address_configure_handler_internal` (function, line 1508) `int address_configure_handler_internal(sd_netlink_message *m, Link *link, Address *address)`
  - `address_configure` (function, line 1527) `static int address_configure(const Address *address, const struct ifa_cacheinfo *c, Link *link, R...`
  - `address_acquire` (function, line 1581) `static int address_acquire(Link *link, const Address *address, union in_addr_union *ret)`
  - `address_requeue_request` (function, line 1611) `static int address_requeue_request(Request *req, Link *link, const Address *address)`
  - `address_process_request` (function, line 1648) `static int address_process_request(Request *req, Link *link, Address *address)`
  - `link_request_address` (function, line 1702) `int link_request_address(
                Link *link,
                const Address *address,
   ...`
  - `static_address_handler` (function, line 1758) `static int static_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_request_static_address` (function, line 1777) `int link_request_static_address(Link *link, const Address *address)`
  - `link_request_static_addresses` (function, line 1786) `int link_request_static_addresses(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1795) `ORDERED_HASHMAP_FOREACH(a, link->network->addresses_by_section)`
  - `manager_rtnl_process_address` (function, line 1816) `int manager_rtnl_process_address(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `config_parse_broadcast` (function, line 2041) `static int config_parse_broadcast(
                const char *unit,
                const char *...`
  - `config_parse_address` (function, line 2086) `static int config_parse_address(
                const char *unit,
                const char *fi...`
  - `config_parse_address_label` (function, line 2129) `static int config_parse_address_label(
                const char *unit,
                const ch...`
  - `config_parse_address_lifetime` (function, line 2157) `static int config_parse_address_lifetime(
                const char *unit,
                const...`
  - `config_parse_address_scope` (function, line 2185) `static int config_parse_address_scope(
                const char *unit,
                const ch...`
  - `config_parse_address_dad` (function, line 2215) `static int config_parse_address_dad(
                const char *unit,
                const char...`
  - `config_parse_address_section` (function, line 2253) `int config_parse_address_section(
                const char *unit,
                const char *f...`
  - `address_section_adjust_broadcast` (function, line 2329) `static void address_section_adjust_broadcast(Address *address)`
  - `address_section_verify` (function, line 2361) `int address_section_verify(Address *address)`
  - `network_drop_invalid_addresses` (function, line 2438) `int network_drop_invalid_addresses(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 2445) `ORDERED_HASHMAP_FOREACH(address, network->addresses_by_section)`
  - `ADDRESSES_PER_LINK_MAX` (macro, line 40) `#define ADDRESSES_PER_LINK_MAX`
  - `STATIC_ADDRESSES_PER_NETWORK_MAX` (macro, line 41) `#define STATIC_ADDRESSES_PER_NETWORK_MAX`
  - `KNOWN_FLAGS` (macro, line 43) `#define KNOWN_FLAGS`
  - `IPV6ONLY_FLAGS` (macro, line 58) `#define IPV6ONLY_FLAGS`
  - `UNMANAGED_FLAGS` (macro, line 68) `#define UNMANAGED_FLAGS`
  - `log_broadcast` (macro, line 2320) `#define log_broadcast(address, fmt, ...)`
  - `log_address_section` (macro, line 2351) `#define log_address_section(address, fmt, ...)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/errno-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/logarithm.h`, `src/include/musl/stdio.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-netlabel.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/shared/firewall-util.h`, `src/shared/in-addr-prefix-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-address.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Address` (struct, line 17)
  - `AddressConfParserType` (enum, line 153)
  - `format_lifetime` (function, line 74) `format_lifetime((char[FORMAT_TIMESPAN_MAX+STRLEN("for ")])`
  - `link_get_address` (function, line 117) `static inline int link_get_address(Link *link, int family, const union in_addr_union *address, Ad...`
  - `link_get_ipv6_address` (function, line 120) `static inline int link_get_ipv6_address(Link *link, const struct in6_addr *address, Address **ret)`
  - `link_get_address` (function, line 122) `return link_get_address(link, AF_INET6, &(union in_addr_union)`
  - `manager_get_address` (function, line 131) `static inline int manager_get_address(Manager *manager, int family, const union in_addr_union *ad...`
  - `log_address_debug` (function, line 67) `void log_address_debug(const Address *address, const char *str, const Link *link);`
  - `address_flags_to_string_alloc` (function, line 76) `int address_flags_to_string_alloc(uint32_t flags, int family, char **ret);`
  - `link_get_address_states` (function, line 78) `void link_get_address_states( Link *link, LinkAddressState *ret_ipv4, LinkAddressState *ret_ipv6, LinkAddressState *ret_all);`
  - `address_hash_func` (function, line 84) `void address_hash_func(const Address *a, struct siphash *state);`
  - `address_compare_func` (function, line 85) `int address_compare_func(const Address *a1, const Address *a2);`
  - `address_can_update` (function, line 88) `bool address_can_update(const Address *existing, const Address *requesting);`
  - `address_new` (function, line 92) `int address_new(Address **ret);`
  - `address_new_static` (function, line 93) `int address_new_static(Network *network, const char *filename, unsigned section_line, Address **ret);`
  - `address_get` (function, line 94) `int address_get(Link *link, const Address *in, Address **ret);`
  - `address_get_harder` (function, line 95) `int address_get_harder(Link *link, const Address *in, Address **ret);`
  - `address_configure_handler_internal` (function, line 96) `int address_configure_handler_internal(sd_netlink_message *m, Link *link, Address *address);`
  - `address_remove` (function, line 97) `int address_remove(Address *address, Link *link);`
  - `address_remove_and_cancel` (function, line 98) `int address_remove_and_cancel(Address *address, Link *link);`
  - `address_dup` (function, line 99) `int address_dup(const Address *src, Address **ret);`
  - `address_is_ready` (function, line 100) `bool address_is_ready(const Address *a);`
  - `link_check_addresses_ready` (function, line 101) `bool link_check_addresses_ready(Link *link, NetworkConfigSource source);`
  - `link_drop_static_addresses` (function, line 105) `int link_drop_static_addresses(Link *link);`
  - `link_drop_unmanaged_addresses` (function, line 106) `int link_drop_unmanaged_addresses(Link *link);`
  - `link_drop_ipv6ll_addresses` (function, line 107) `int link_drop_ipv6ll_addresses(Link *link);`
  - `link_address_is_dynamic` (function, line 108) `bool link_address_is_dynamic(const Link *link, const Address *address);`
  - `link_get_address_full` (function, line 110) `int link_get_address_full( Link *link, int family, const union in_addr_union *address, const union in_addr_union *peer, /* optional, can be NULL */ unsigned char prefixlen, /* optional, can be 0 */ Ad`
  - `manager_get_address_full` (function, line 124) `int manager_get_address_full( Manager *manager, int family, const union in_addr_union *address, const union in_addr_union *peer, unsigned char prefixlen, Address **ret);`
  - `link_request_address` (function, line 135) `int link_request_address( Link *link, const Address *address, unsigned *message_counter, address_netlink_handler_t netlink_handler, Request **ret);`
  - `link_request_static_address` (function, line 141) `int link_request_static_address(Link *link, const Address *address);`
  - `link_request_static_addresses` (function, line 142) `int link_request_static_addresses(Link *link);`
  - `manager_rtnl_process_address` (function, line 144) `int manager_rtnl_process_address(sd_netlink *nl, sd_netlink_message *message, Manager *m);`
  - `address_section_verify` (function, line 146) `int address_section_verify(Address *address);`
  - `network_drop_invalid_addresses` (function, line 147) `int network_drop_invalid_addresses(Network *network);`
  - `link_mark_addresses` (function, line 151) `void link_mark_addresses(Link *link, NetworkConfigSource source);`
  - `address_hash_ops` (variable, line 86) `extern const struct hash_ops address_hash_ops;`
  - `FORMAT_LIFETIME` (macro, line 73) `#define FORMAT_LIFETIME(lifetime)`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`, `src/shared/firewall-util.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/netdev-util.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-network.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-wwan.c`, `src/network/test-networkd-address.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-bridge-fdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bridge_fdb_free` (function, line 27) `static BridgeFDB* bridge_fdb_free(BridgeFDB *fdb)`
  - `bridge_fdb_new_static` (function, line 49) `static int bridge_fdb_new_static(
                Network *network,
                const char *f...`
  - `bridge_fdb_configure_handler` (function, line 100) `static int bridge_fdb_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `bridge_fdb_configure_message` (function, line 123) `static int bridge_fdb_configure_message(const BridgeFDB *fdb, Link *link, sd_netlink_message *req)`
  - `bridge_fdb_configure` (function, line 170) `static int bridge_fdb_configure(BridgeFDB *fdb, Link *link, Request *req)`
  - `bridge_fdb_is_ready_to_configure` (function, line 190) `static bool bridge_fdb_is_ready_to_configure(BridgeFDB *fdb, Link *link)`
  - `bridge_fdb_process_request` (function, line 215) `static int bridge_fdb_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_bridge_fdb` (function, line 232) `int link_request_static_bridge_fdb(Link *link)`
  - `HASHMAP_FOREACH` (function, line 241) `HASHMAP_FOREACH(fdb, link->network->bridge_fdb_entries_by_section)`
  - `network_drop_invalid_bridge_fdb_entries` (function, line 265) `void network_drop_invalid_bridge_fdb_entries(Network *network)`
  - `config_parse_fdb_hwaddr` (function, line 276) `int config_parse_fdb_hwaddr(
                const char *unit,
                const char *filena...`
  - `config_parse_fdb_vlan_id` (function, line 313) `int config_parse_fdb_vlan_id(
                const char *unit,
                const char *filen...`
  - `config_parse_fdb_destination` (function, line 349) `int config_parse_fdb_destination(
                const char *unit,
                const char *f...`
  - `config_parse_fdb_vxlan_vni` (function, line 387) `int config_parse_fdb_vxlan_vni(
                const char *unit,
                const char *fil...`
  - `config_parse_fdb_ntf_flags` (function, line 444) `int config_parse_fdb_ntf_flags(
                const char *unit,
                const char *fil...`
  - `config_parse_fdb_interface` (function, line 485) `int config_parse_fdb_interface(
                const char *unit,
                const char *fil...`
  - `STATIC_BRIDGE_FDB_ENTRIES_PER_NETWORK_MAX` (macro, line 25) `#define STATIC_BRIDGE_FDB_ENTRIES_PER_NETWORK_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/vxlan.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-fdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BridgeFDB` (struct, line 23)
  - `NeighborCacheEntryFlags` (enum, line 14)
  - `network_drop_invalid_bridge_fdb_entries` (function, line 39) `void network_drop_invalid_bridge_fdb_entries(Network *network);`
  - `link_request_static_bridge_fdb` (function, line 41) `int link_request_static_bridge_fdb(Link *link);`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/neighbour.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-bridge-fdb.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-bridge-mdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bridge_mdb_free` (function, line 20) `static BridgeMDB* bridge_mdb_free(BridgeMDB *mdb)`
  - `bridge_mdb_new_static` (function, line 41) `static int bridge_mdb_new_static(
                Network *network,
                const char *f...`
  - `bridge_mdb_configure_handler` (function, line 91) `static int bridge_mdb_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `bridge_mdb_configure` (function, line 113) `static int bridge_mdb_configure(BridgeMDB *mdb, Link *link, Request *req)`
  - `bridge_mdb_is_ready_to_configure` (function, line 173) `static bool bridge_mdb_is_ready_to_configure(Link *link)`
  - `bridge_mdb_process_request` (function, line 205) `static int bridge_mdb_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_bridge_mdb` (function, line 222) `int link_request_static_bridge_mdb(Link *link)`
  - `HASHMAP_FOREACH` (function, line 237) `HASHMAP_FOREACH(mdb, link->network->bridge_mdb_entries_by_section)`
  - `bridge_mdb_verify` (function, line 262) `static int bridge_mdb_verify(BridgeMDB *mdb)`
  - `network_drop_invalid_bridge_mdb_entries` (function, line 313) `void network_drop_invalid_bridge_mdb_entries(Network *network)`
  - `config_parse_mdb_vlan_id` (function, line 324) `int config_parse_mdb_vlan_id(
                const char *unit,
                const char *filen...`
  - `config_parse_mdb_group_address` (function, line 361) `int config_parse_mdb_group_address(
                const char *unit,
                const char ...`
  - `STATIC_BRIDGE_MDB_ENTRIES_PER_NETWORK_MAX` (macro, line 18) `#define STATIC_BRIDGE_MDB_ENTRIES_PER_NETWORK_MAX`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_bridge.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-mdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BridgeMDB` (struct, line 16)
  - `BridgeMDBEntryType` (enum, line 9)
  - `network_drop_invalid_bridge_mdb_entries` (function, line 29) `void network_drop_invalid_bridge_mdb_entries(Network *network);`
  - `link_request_static_bridge_mdb` (function, line 31) `int link_request_static_bridge_mdb(Link *link);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-bridge-mdb.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-bridge-vlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_bit_set` (function, line 19) `static bool is_bit_set(unsigned nr, const uint32_t *addr)`
  - `set_bit` (function, line 24) `static void set_bit(unsigned nr, uint32_t *addr)`
  - `add_single` (function, line 29) `static int add_single(sd_netlink_message *m, uint16_t id, bool untagged, bool is_pvid, char **str)`
  - `sd_netlink_message_append_data` (function, line 41) `return sd_netlink_message_append_data(m, IFLA_BRIDGE_VLAN_INFO,
                                 ...`
  - `add_range` (function, line 50) `static int add_range(sd_netlink_message *m, uint16_t begin, uint16_t end, bool untagged, char **str)`
  - `link_get_pvid` (function, line 86) `static uint16_t link_get_pvid(Link *link, bool *ret_untagged)`
  - `bridge_vlan_append_set_info` (function, line 108) `static int bridge_vlan_append_set_info(Link *link, sd_netlink_message *m)`
  - `bridge_vlan_append_del_info` (function, line 190) `static int bridge_vlan_append_del_info(Link *link, sd_netlink_message *m)`
  - `bridge_vlan_set_message` (function, line 234) `int bridge_vlan_set_message(Link *link, sd_netlink_message *m, bool is_set)`
  - `link_update_bridge_vlan` (function, line 270) `int link_update_bridge_vlan(Link *link, sd_netlink_message *m)`
  - `network_adjust_bridge_vlan` (function, line 329) `void network_adjust_bridge_vlan(Network *network)`
  - `config_parse_bridge_vlan_id` (function, line 340) `int config_parse_bridge_vlan_id(
                const char *unit,
                const char *fi...`
  - `config_parse_bridge_vlan_id_range` (function, line 382) `int config_parse_bridge_vlan_id_range(
                const char *unit,
                const ch...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_bridge.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-vlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_adjust_bridge_vlan` (function, line 18) `void network_adjust_bridge_vlan(Network *network);`
  - `bridge_vlan_set_message` (function, line 20) `int bridge_vlan_set_message(Link *link, sd_netlink_message *m, bool is_set);`
  - `link_update_bridge_vlan` (function, line 22) `int link_update_bridge_vlan(Link *link, sd_netlink_message *m);`
  - `BRIDGE_VLAN_BITMAP_MAX` (macro, line 11) `#define BRIDGE_VLAN_BITMAP_MAX`
  - `BRIDGE_VLAN_BITMAP_LEN` (macro, line 12) `#define BRIDGE_VLAN_BITMAP_LEN`
  - `BRIDGE_VLAN_KEEP_PVID` (macro, line 14) `#define BRIDGE_VLAN_KEEP_PVID`
  - `BRIDGE_VLAN_REMOVE_PVID` (macro, line 15) `#define BRIDGE_VLAN_REMOVE_PVID`
- Depends on: `src/network/networkd-forward.h`, `src/shared/vlan-util.h`
- Imported by: `src/network/networkd-bridge-vlan.c`, `src/network/networkd-link.c`, `src/network/networkd-link.h`, `src/network/networkd-network.h`

## src/network/networkd-can.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `can_set_netlink_message` (function, line 15) `int can_set_netlink_message(Link *link, sd_netlink_message *m)`
  - `config_parse_can_bitrate` (function, line 134) `int config_parse_can_bitrate(
                const char *unit,
                const char *filen...`
  - `config_parse_can_time_quanta` (function, line 173) `int config_parse_can_time_quanta(
                const char *unit,
                const char *f...`
  - `config_parse_can_restart_usec` (function, line 210) `int config_parse_can_restart_usec(
                const char *unit,
                const char *...`
  - `config_parse_can_control_mode` (function, line 247) `int config_parse_can_control_mode(
                const char *unit,
                const char *...`
  - `config_parse_can_termination` (function, line 286) `int config_parse_can_termination(
                const char *unit,
                const char *f...`
  - `parse_boolean` (function, line 312) `* between parse_boolean() and safe_atou16() when Termination=0. However, Termination=1 must be * treated as 1 ohm, instead of true (and then the default ohm value). So, we need to parse the * string w`
  - `CAN_TERMINATION_DEFAULT_OHM_VALUE` (macro, line 13) `#define CAN_TERMINATION_DEFAULT_OHM_VALUE`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/can/netlink.h`, `src/network/networkd-can.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-can.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `can_set_netlink_message` (function, line 6) `int can_set_netlink_message(Link *link, sd_netlink_message *m);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-can.c`, `src/network/networkd-setlink.c`

## src/network/networkd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_parse_config_file` (function, line 12) `int manager_parse_config_file(Manager *m)`
- Depends on: `src/network/networkd-address-label.h`, `src/network/networkd-conf.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/shared/conf-parser.h`

## src/network/networkd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_parse_config_file` (function, line 10) `int manager_parse_config_file(Manager *m);`
  - `networkd_gperf_lookup` (function, line 12) `const struct ConfigPerfItem* networkd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-conf.c`, `src/network/networkd.c`

## src/network/networkd-dhcp-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_vrf_table` (function, line 34) `static uint32_t link_get_vrf_table(Link *link)`
  - `link_get_dhcp4_route_table` (function, line 41) `uint32_t link_get_dhcp4_route_table(Link *link)`
  - `link_get_ndisc_route_table` (function, line 53) `uint32_t link_get_ndisc_route_table(Link *link)`
  - `link_dhcp_enabled` (function, line 62) `bool link_dhcp_enabled(Link *link, int family)`
  - `network_adjust_dhcp` (function, line 87) `void network_adjust_dhcp(Network *network)`
  - `duid_needs_product_uuid` (function, line 113) `static bool duid_needs_product_uuid(const DUID *duid)`
  - `link_get_duid` (function, line 121) `const DUID *link_get_duid(Link *link, int family)`
  - `get_product_uuid_handler` (function, line 146) `static int get_product_uuid_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_request_product_uuid` (function, line 186) `int manager_request_product_uuid(Manager *m)`
  - `dhcp_configure_duid` (function, line 222) `int dhcp_configure_duid(Link *link, const DUID *duid)`
  - `address_is_filtered` (function, line 250) `bool address_is_filtered(int family, const union in_addr_union *address, uint8_t prefixlen, Set *...`
  - `link_get_captive_portal` (function, line 274) `int link_get_captive_portal(Link *link, const char **ret)`
  - `SET_FOREACH` (function, line 303) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `config_parse_dhcp` (function, line 342) `int config_parse_dhcp(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_dhcp_route_metric` (function, line 387) `int config_parse_dhcp_route_metric(
                const char *unit,
                const char ...`
  - `config_parse_ndisc_route_metric` (function, line 438) `int config_parse_ndisc_route_metric(
                const char *unit,
                const char...`
  - `config_parse_dhcp_send_hostname` (function, line 496) `int config_parse_dhcp_send_hostname(
                const char *unit,
                const char...`
  - `config_parse_dhcp_or_ra_route_table` (function, line 547) `int config_parse_dhcp_or_ra_route_table(
                const char *unit,
                const ...`
  - `config_parse_iaid` (function, line 591) `int config_parse_iaid(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_dhcp_user_or_vendor_class` (function, line 638) `int config_parse_dhcp_user_or_vendor_class(
                const char *unit,
                con...`
  - `config_parse_dhcp_send_option` (function, line 698) `int config_parse_dhcp_send_option(
                const char *unit,
                const char *...`
  - `config_parse_dhcp_request_options` (function, line 935) `int config_parse_dhcp_request_options(
                const char *unit,
                const ch...`
  - `config_parse_duid_type` (function, line 1020) `int config_parse_duid_type(
                const char *unit,
                const char *filenam...`
  - `config_parse_manager_duid_type` (function, line 1099) `int config_parse_manager_duid_type(
                const char *unit,
                const char ...`
  - `config_parse_network_duid_type` (function, line 1123) `int config_parse_network_duid_type(
                const char *unit,
                const char ...`
  - `config_parse_duid_rawdata` (function, line 1146) `int config_parse_duid_rawdata(
                const char *unit,
                const char *file...`
  - `config_parse_manager_duid_rawdata` (function, line 1219) `int config_parse_manager_duid_rawdata(
                const char *unit,
                const ch...`
  - `config_parse_network_duid_rawdata` (function, line 1243) `int config_parse_network_duid_rawdata(
                const char *unit,
                const ch...`
  - `config_parse_uplink` (function, line 1266) `int config_parse_uplink(
                const char *unit,
                const char *filename,
...`
  - `config_parse_address_family` (function, line 362) `* config_parse_address_family(), except that it * understands some old names for the enum values */ s = address_family_from_string(rvalue);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/hexdecoct.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/network/netdev/vrf.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-route-util.h`, `src/shared/bus-locator.h`, `src/shared/in-addr-prefix-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp6-lease.h`, `src/systemd/sd-dhcp6-option.h`

## src/network/networkd-dhcp-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DUID` (struct, line 32)
  - `DHCPOptionDataType` (enum, line 21)
  - `type` (type_alias, line 31) `typedef struct DUID { /* Value of Type in [DHCP] section */ DUIDType type;`
  - `link_dhcp4_enabled` (function, line 46) `static inline bool link_dhcp4_enabled(Link *link)`
  - `link_dhcp6_enabled` (function, line 49) `static inline bool link_dhcp6_enabled(Link *link)`
  - `link_get_dhcp4_duid` (function, line 56) `static inline const DUID *link_get_dhcp4_duid(Link *link)`
  - `link_get_dhcp6_duid` (function, line 59) `static inline const DUID *link_get_dhcp6_duid(Link *link)`
  - `in4_address_is_filtered` (function, line 67) `static inline bool in4_address_is_filtered(const struct in_addr *address, Set *allow_list, Set *d...`
  - `address_is_filtered` (function, line 68) `return address_is_filtered(AF_INET, &(union in_addr_union)`
  - `in6_prefix_is_filtered` (function, line 70) `static inline bool in6_prefix_is_filtered(const struct in6_addr *prefix, uint8_t prefixlen, Set *...`
  - `address_is_filtered` (function, line 71) `return address_is_filtered(AF_INET6, &(union in_addr_union)`
  - `link_get_dhcp4_route_table` (function, line 42) `uint32_t link_get_dhcp4_route_table(Link *link);`
  - `link_get_ndisc_route_table` (function, line 43) `uint32_t link_get_ndisc_route_table(Link *link);`
  - `link_dhcp_enabled` (function, line 45) `bool link_dhcp_enabled(Link *link, int family);`
  - `network_adjust_dhcp` (function, line 53) `void network_adjust_dhcp(Network *network);`
  - `link_get_duid` (function, line 55) `const DUID *link_get_duid(Link *link, int family);`
  - `dhcp_configure_duid` (function, line 63) `int dhcp_configure_duid(Link *link, const DUID *duid);`
  - `manager_request_product_uuid` (function, line 64) `int manager_request_product_uuid(Manager *m);`
  - `link_get_captive_portal` (function, line 74) `int link_get_captive_portal(Link *link, const char **ret);`
  - `UPLINK_INDEX_AUTO` (macro, line 11) `#define UPLINK_INDEX_AUTO`
  - `UPLINK_INDEX_NONE` (macro, line 12) `#define UPLINK_INDEX_NONE`
  - `UPLINK_INDEX_SELF` (macro, line 13) `#define UPLINK_INDEX_SELF`
  - `DHCP_ROUTE_METRIC` (macro, line 15) `#define DHCP_ROUTE_METRIC`
  - `IPV6RA_ROUTE_METRIC_HIGH` (macro, line 16) `#define IPV6RA_ROUTE_METRIC_HIGH`
  - `IPV6RA_ROUTE_METRIC_MEDIUM` (macro, line 17) `#define IPV6RA_ROUTE_METRIC_MEDIUM`
  - `IPV6RA_ROUTE_METRIC_LOW` (macro, line 18) `#define IPV6RA_ROUTE_METRIC_LOW`
  - `DHCP6PD_ROUTE_METRIC` (macro, line 19) `#define DHCP6PD_ROUTE_METRIC`
- Depends on: `src/basic/in-addr-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-common.c`, `src/network/networkd-json.c`, `src/network/networkd-network.c`, `src/network/networkd-network.h`, `src/network/networkd-state-file.c`

## src/network/networkd-dhcp-prefix-delegation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_dhcp_pd_is_enabled` (function, line 32) `bool link_dhcp_pd_is_enabled(Link *link)`
  - `dhcp_pd_is_uplink` (function, line 41) `bool dhcp_pd_is_uplink(Link *link, Link *target, bool accept_auto)`
  - `link_remove_dhcp_pd_subnet_prefix` (function, line 62) `static void link_remove_dhcp_pd_subnet_prefix(Link *link, const struct in6_addr *prefix)`
  - `link_add_dhcp_pd_subnet_prefix` (function, line 76) `static int link_add_dhcp_pd_subnet_prefix(Link *link, const struct in6_addr *prefix)`
  - `link_get_by_dhcp_pd_subnet_prefix` (function, line 96) `static int link_get_by_dhcp_pd_subnet_prefix(Manager *manager, const struct in6_addr *prefix, Lin...`
  - `dhcp_pd_get_assigned_subnet_prefix` (function, line 111) `static int dhcp_pd_get_assigned_subnet_prefix(Link *link, const struct in6_addr *pd_prefix, uint8...`
  - `SET_FOREACH` (function, line 122) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 141) `SET_FOREACH(route, link->manager->routes)`
  - `dhcp_pd_route_modify_nft_set` (function, line 160) `static void dhcp_pd_route_modify_nft_set(Route *route, Link *link, bool add)`
  - `FOREACH_ARRAY` (function, line 183) `FOREACH_ARRAY(nft_set, nft_set_context->sets, nft_set_context->n_sets)`
  - `dhcp_pd_remove` (function, line 217) `int dhcp_pd_remove(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 232) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 253) `SET_FOREACH(address, link->addresses)`
  - `dhcp_pd_address_ready_callback` (function, line 278) `static int dhcp_pd_address_ready_callback(Address *address)`
  - `dhcp_pd_check_ready` (function, line 291) `static int dhcp_pd_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 306) `SET_FOREACH(address, link->addresses)`
  - `dhcp_pd_route_handler` (function, line 337) `static int dhcp_pd_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `dhcp_pd_request_route` (function, line 358) `static int dhcp_pd_request_route(Link *link, const struct in6_addr *prefix, usec_t lifetime_usec)`
  - `dhcp_pd_address_handler` (function, line 399) `static int dhcp_pd_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `log_dhcp_pd_address` (function, line 416) `static void log_dhcp_pd_address(Link *link, const Address *address)`
  - `dhcp_pd_request_address_one` (function, line 431) `static int dhcp_pd_request_address_one(Address *address, Link *link)`
  - `dhcp_pd_reconfigure_address` (function, line 447) `int dhcp_pd_reconfigure_address(Address *address, Link *link)`
  - `dhcp_pd_request_address` (function, line 469) `static int dhcp_pd_request_address(
                Link *link,
                const struct in6_...`
  - `HASHMAP_FOREACH_KEY` (function, line 491) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `dhcp_pd_calculate_subnet_prefix` (function, line 520) `static int dhcp_pd_calculate_subnet_prefix(
                const struct in6_addr *pd_prefix,
   ...`
  - `dhcp_pd_get_preferred_subnet_prefix` (function, line 546) `static int dhcp_pd_get_preferred_subnet_prefix(
                Link *link,
                const...`
  - `dhcp_pd_assign_subnet_prefix` (function, line 605) `static int dhcp_pd_assign_subnet_prefix(
                Link *link,
                const struct...`
  - `dhcp_pd_prepare` (function, line 652) `static int dhcp_pd_prepare(Link *link)`
  - `dhcp_pd_finalize` (function, line 668) `static int dhcp_pd_finalize(Link *link)`
  - `dhcp_pd_mark_unreachable_route` (function, line 689) `static void dhcp_pd_mark_unreachable_route(Manager *manager, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 693) `SET_FOREACH(route, manager->routes)`
  - `dhcp_pd_remove_unreachable_route` (function, line 707) `static int dhcp_pd_remove_unreachable_route(Manager *manager, NetworkConfigSource source, bool on...`
  - `SET_FOREACH` (function, line 713) `SET_FOREACH(route, manager->routes)`
  - `dhcp_pd_prefix_lost` (function, line 731) `static void dhcp_pd_prefix_lost(Link *uplink, NetworkConfigSource source)`
  - `HASHMAP_FOREACH` (function, line 738) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp4_pd_prefix_lost` (function, line 752) `void dhcp4_pd_prefix_lost(Link *uplink)`
  - `dhcp6_pd_prefix_lost` (function, line 765) `void dhcp6_pd_prefix_lost(Link *uplink)`
  - `dhcp4_unreachable_route_handler` (function, line 769) `static int dhcp4_unreachable_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req,...`
  - `dhcp6_unreachable_route_handler` (function, line 787) `static int dhcp6_unreachable_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req,...`
  - `dhcp_request_unreachable_route` (function, line 805) `static int dhcp_request_unreachable_route(
                Link *link,
                const stru...`
  - `dhcp4_request_unreachable_route` (function, line 871) `static int dhcp4_request_unreachable_route(
                Link *link,
                const str...`
  - `dhcp6_request_unreachable_route` (function, line 888) `static int dhcp6_request_unreachable_route(
                Link *link,
                const str...`
  - `dhcp_pd_prefix_add` (function, line 905) `static int dhcp_pd_prefix_add(Link *link, const struct in6_addr *prefix, uint8_t prefixlen)`
  - `dhcp4_pd_request_default_gateway_on_6rd_tunnel` (function, line 939) `static int dhcp4_pd_request_default_gateway_on_6rd_tunnel(Link *link, const struct in_addr *br_ad...`
  - `dhcp4_calculate_pd_prefix` (function, line 977) `static void dhcp4_calculate_pd_prefix(
                const struct in_addr *ipv4address,
       ...`
  - `dhcp4_pd_assign_subnet_prefix` (function, line 1003) `static int dhcp4_pd_assign_subnet_prefix(Link *link, Link *uplink)`
  - `dhcp4_pd_6rd_tunnel_create_handler` (function, line 1050) `static int dhcp4_pd_6rd_tunnel_create_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `dhcp4_pd_prefix_acquired` (function, line 1071) `int dhcp4_pd_prefix_acquired(Link *uplink)`
  - `HASHMAP_FOREACH` (function, line 1128) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp6_pd_assign_subnet_prefixes` (function, line 1148) `static int dhcp6_pd_assign_subnet_prefixes(Link *link, Link *uplink)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1159) `FOREACH_DHCP6_PD_PREFIX(uplink->dhcp6_lease)`
  - `dhcp6_pd_prefix_acquired` (function, line 1191) `int dhcp6_pd_prefix_acquired(Link *uplink)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1207) `FOREACH_DHCP6_PD_PREFIX(uplink->dhcp6_lease)`
  - `HASHMAP_FOREACH` (function, line 1239) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp4_pd_uplink_is_ready` (function, line 1259) `static bool dhcp4_pd_uplink_is_ready(Link *link)`
  - `dhcp6_pd_uplink_is_ready` (function, line 1280) `static bool dhcp6_pd_uplink_is_ready(Link *link)`
  - `dhcp_pd_find_uplink` (function, line 1301) `int dhcp_pd_find_uplink(Link *link, Link **ret)`
  - `HASHMAP_FOREACH` (function, line 1333) `HASHMAP_FOREACH(uplink, link->manager->links_by_index)`
  - `dhcp_request_prefix_delegation` (function, line 1349) `int dhcp_request_prefix_delegation(Link *link)`
  - `link_drop_dhcp_pd_config` (function, line 1370) `int link_drop_dhcp_pd_config(Link *link, Network *network)`
  - `network_adjust_dhcp_prefix_delegation` (function, line 1399) `void network_adjust_dhcp_prefix_delegation(Network *network)`
  - `FOREACH_ARRAY` (function, line 1411) `FOREACH_ARRAY(nft_set, network->dhcp_pd_nft_set_context.sets, network->dhcp_pd_nft_set_context.n_...`
  - `config_parse_dhcp_pd_subnet_id` (function, line 1420) `int config_parse_dhcp_pd_subnet_id(
                const char *unit,
                const char ...`
  - `config_parse_dhcp_pd_prefix_route_type` (function, line 1464) `int config_parse_dhcp_pd_prefix_route_type(
                const char *unit,
                con...`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/ipv6_route.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/network/netdev/tunnel.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-radv.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/shared/in-addr-prefix-util.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-radv.h`

## src/network/networkd-dhcp-prefix-delegation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_dhcp_pd_is_enabled` (function, line 6) `bool link_dhcp_pd_is_enabled(Link *link);`
  - `dhcp_pd_is_uplink` (function, line 7) `bool dhcp_pd_is_uplink(Link *link, Link *target, bool accept_auto);`
  - `dhcp_pd_find_uplink` (function, line 8) `int dhcp_pd_find_uplink(Link *link, Link **ret);`
  - `dhcp_pd_remove` (function, line 9) `int dhcp_pd_remove(Link *link, bool only_marked);`
  - `dhcp_request_prefix_delegation` (function, line 10) `int dhcp_request_prefix_delegation(Link *link);`
  - `link_drop_dhcp_pd_config` (function, line 11) `int link_drop_dhcp_pd_config(Link *link, Network *network);`
  - `dhcp4_pd_prefix_acquired` (function, line 12) `int dhcp4_pd_prefix_acquired(Link *uplink);`
  - `dhcp6_pd_prefix_acquired` (function, line 13) `int dhcp6_pd_prefix_acquired(Link *uplink);`
  - `dhcp4_pd_prefix_lost` (function, line 14) `void dhcp4_pd_prefix_lost(Link *uplink);`
  - `dhcp6_pd_prefix_lost` (function, line 15) `void dhcp6_pd_prefix_lost(Link *uplink);`
  - `dhcp_pd_reconfigure_address` (function, line 16) `int dhcp_pd_reconfigure_address(Address *address, Link *link);`
  - `network_adjust_dhcp_prefix_delegation` (function, line 17) `void network_adjust_dhcp_prefix_delegation(Network *network);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link.c`, `src/network/networkd-radv.c`

## src/network/networkd-dhcp-server-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_leases` (function, line 14) `static int property_get_leases(
                sd_bus *bus,
                const char *path,
  ...`
  - `HASHMAP_FOREACH` (function, line 40) `HASHMAP_FOREACH(lease, s->bound_leases_by_client_id)`
  - `dhcp_server_emit_changed_strv` (function, line 77) `static int dhcp_server_emit_changed_strv(Link *link, char **properties)`
  - `dhcp_server_callback` (function, line 96) `void dhcp_server_callback(sd_dhcp_server *s, uint64_t event, void *data)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-dhcp-server-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_server_callback` (function, line 8) `void dhcp_server_callback(sd_dhcp_server *server, uint64_t event, void *data);`
  - `dhcp_server_object` (variable, line 6) `extern const BusObjectImplementation dhcp_server_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp-server-static-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp_static_lease_free` (function, line 12) `static DHCPStaticLease* dhcp_static_lease_free(DHCPStaticLease *static_lease)`
  - `dhcp_static_lease_new` (function, line 32) `static int dhcp_static_lease_new(DHCPStaticLease **ret)`
  - `lease_new_static` (function, line 45) `static int lease_new_static(Network *network, const char *filename, unsigned section_line, DHCPSt...`
  - `static_lease_verify` (function, line 80) `static int static_lease_verify(DHCPStaticLease *static_lease)`
  - `network_drop_invalid_static_leases` (function, line 103) `void network_drop_invalid_static_leases(Network *network)`
  - `config_parse_dhcp_static_lease_address` (function, line 113) `int config_parse_dhcp_static_lease_address(
                const char *unit,
                con...`
  - `config_parse_dhcp_static_lease_hwaddr` (function, line 162) `int config_parse_dhcp_static_lease_hwaddr(
                const char *unit,
                cons...`
  - `config_parse_dhcp_static_lease_hostname` (function, line 221) `int config_parse_dhcp_static_lease_hostname(
                const char *unit,
                co...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`

## src/network/networkd-dhcp-server-static-lease.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPStaticLease` (struct, line 9)
  - `network_drop_invalid_static_leases` (function, line 19) `void network_drop_invalid_static_leases(Network *network);`
- Depends on: `src/include/override/netinet/in.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-network.c`

## src/network/networkd-dhcp-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_dhcp4_server_enabled` (function, line 37) `static bool link_dhcp4_server_enabled(Link *link)`
  - `network_adjust_dhcp_server` (function, line 52) `int network_adjust_dhcp_server(Network *network, Set **addresses)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 75) `ORDERED_HASHMAP_FOREACH(address, network->addresses_by_section)`
  - `link_get_dhcp_server_persist_leases` (function, line 157) `static DHCPServerPersistLeases link_get_dhcp_server_persist_leases(Link *link)`
  - `link_get_dhcp_server_lease_file` (function, line 171) `static int link_get_dhcp_server_lease_file(Link *link, int *ret_dir_fd, char **ret_path)`
  - `address_acquire_from_dhcp_server_leases_file` (function, line 211) `int address_acquire_from_dhcp_server_leases_file(Link *link, const Address *address, union in_add...`
  - `link_start_dhcp4_server` (function, line 261) `int link_start_dhcp4_server(Link *link)`
  - `manager_toggle_dhcp4_server_state` (function, line 300) `void manager_toggle_dhcp4_server_state(Manager *manager, bool start)`
  - `HASHMAP_FOREACH` (function, line 306) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `dhcp_server_find_uplink` (function, line 327) `static int dhcp_server_find_uplink(Link *link, Link **ret)`
  - `link_push_uplink_to_dhcp_server` (function, line 347) `static int link_push_uplink_to_dhcp_server(
                Link *link,
                sd_dhcp_l...`
  - `STRV_FOREACH` (function, line 396) `STRV_FOREACH(i, link->network->ntp)`
  - `dhcp4_server_parse_dns_server_string_and_warn` (function, line 453) `static int dhcp4_server_parse_dns_server_string_and_warn(
                const char *string,
   ...`
  - `dhcp4_server_set_dns_from_resolve_conf` (function, line 492) `static int dhcp4_server_set_dns_from_resolve_conf(Link *link)`
  - `dhcp_server_set_domain` (function, line 534) `static int dhcp_server_set_domain(Link *link)`
  - `dhcp4_server_configure` (function, line 564) `static int dhcp4_server_configure(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 720) `ORDERED_HASHMAP_FOREACH(p, link->network->dhcp_server_send_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 728) `ORDERED_HASHMAP_FOREACH(p, link->network->dhcp_server_send_vendor_options)`
  - `HASHMAP_FOREACH` (function, line 736) `HASHMAP_FOREACH(static_lease, link->network->dhcp_static_leases_by_section)`
  - `dhcp_server_is_ready_to_configure` (function, line 756) `static bool dhcp_server_is_ready_to_configure(Link *link)`
  - `dhcp_server_process_request` (function, line 788) `static int dhcp_server_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp_server` (function, line 803) `int link_request_dhcp_server(Link *link)`
  - `config_parse_dhcp_server_relay_agent_suboption` (function, line 822) `int config_parse_dhcp_server_relay_agent_suboption(
                const char *unit,
           ...`
  - `config_parse_dhcp_server_emit` (function, line 854) `int config_parse_dhcp_server_emit(
                const char *unit,
                const char *...`
  - `config_parse_dhcp_server_address` (function, line 916) `int config_parse_dhcp_server_address(
                const char *unit,
                const cha...`
  - `config_parse_dhcp_server_ipv6_only_preferred` (function, line 961) `int config_parse_dhcp_server_ipv6_only_preferred(
                const char *unit,
             ...`
- Depends on: `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/network-common.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route-util.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/hostname-setup.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-dhcp-server.h`

## src/network/networkd-dhcp-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPServerPersistLeases` (enum, line 6)
  - `network_adjust_dhcp_server` (function, line 14) `int network_adjust_dhcp_server(Network *network, Set **addresses);`
  - `address_acquire_from_dhcp_server_leases_file` (function, line 15) `int address_acquire_from_dhcp_server_leases_file(Link *link, const Address *address, union in_addr_union *ret);`
  - `link_request_dhcp_server` (function, line 16) `int link_request_dhcp_server(Link *link);`
  - `link_start_dhcp4_server` (function, line 18) `int link_start_dhcp4_server(Link *link);`
  - `manager_toggle_dhcp4_server_state` (function, line 19) `void manager_toggle_dhcp4_server_state(Manager *manager, bool start);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-link.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-network.h`

## src/network/networkd-dhcp4-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dhcp_client_state` (function, line 14) `static int property_get_dhcp_client_state(
                sd_bus *bus,
                const cha...`
  - `dhcp_client_emit_changed` (function, line 35) `static int dhcp_client_emit_changed(Link *link, char **properties)`
  - `dhcp_client_callback_bus` (function, line 54) `int dhcp_client_callback_bus(sd_dhcp_client *c, int event, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp-client.h`

## src/network/networkd-dhcp4-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_client_callback_bus` (function, line 8) `int dhcp_client_callback_bus(sd_dhcp_client *client, int event, void *userdata);`
  - `dhcp_client_object` (variable, line 6) `extern const BusObjectImplementation dhcp_client_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp4.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_adjust_dhcp4` (function, line 40) `void network_adjust_dhcp4(Network *network)`
  - `dhcp4_prefix_covers` (function, line 72) `static int dhcp4_prefix_covers(
                Link *link,
                const struct in_addr ...`
  - `dhcp4_get_router` (function, line 96) `static int dhcp4_get_router(Link *link, struct in_addr *ret)`
  - `FOREACH_ARRAY` (function, line 110) `FOREACH_ARRAY(router, routers, r)`
  - `dhcp4_get_classless_static_or_static_routes` (function, line 121) `static int dhcp4_get_classless_static_or_static_routes(Link *link, sd_dhcp_route ***ret_routes, s...`
  - `dhcp4_find_gateway_for_destination` (function, line 154) `static int dhcp4_find_gateway_for_destination(
                Link *link,
                const ...`
  - `FOREACH_ARRAY` (function, line 197) `FOREACH_ARRAY(e, routes, n_routes)`
  - `dhcp4_remove_address_and_routes` (function, line 246) `static int dhcp4_remove_address_and_routes(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 254) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 265) `SET_FOREACH(address, link->addresses)`
  - `dhcp4_address_get` (function, line 277) `static int dhcp4_address_get(Link *link, Address **ret)`
  - `SET_FOREACH` (function, line 282) `SET_FOREACH(address, link->addresses)`
  - `dhcp4_address_ready_callback` (function, line 296) `static int dhcp4_address_ready_callback(Address *address)`
  - `dhcp4_check_ready` (function, line 306) `int dhcp4_check_ready(Link *link)`
  - `dhcp4_route_handler` (function, line 348) `static int dhcp4_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link,...`
  - `dhcp4_request_route` (function, line 366) `static int dhcp4_request_route(Route *route, Link *link)`
  - `prefixroute_by_kernel` (function, line 415) `static bool prefixroute_by_kernel(Link *link)`
  - `dhcp4_request_prefix_route` (function, line 420) `static int dhcp4_request_prefix_route(Link *link, Route *rt)`
  - `dhcp4_request_route_to_gateway` (function, line 452) `static int dhcp4_request_route_to_gateway(Link *link, const Route *rt)`
  - `dhcp4_request_route_auto` (function, line 484) `static int dhcp4_request_route_auto(
                Route *route,
                Link *link,
  ...`
  - `dhcp4_request_classless_static_or_static_routes` (function, line 560) `static int dhcp4_request_classless_static_or_static_routes(Link *link)`
  - `FOREACH_ARRAY` (function, line 577) `FOREACH_ARRAY(e, routes, n_routes)`
  - `dhcp4_request_default_gateway` (function, line 605) `static int dhcp4_request_default_gateway(Link *link)`
  - `dhcp4_request_semi_static_routes` (function, line 652) `static int dhcp4_request_semi_static_routes(Link *link)`
  - `HASHMAP_FOREACH` (function, line 660) `HASHMAP_FOREACH(rt, link->network->routes_by_section)`
  - `dhcp4_request_routes_to_servers` (function, line 713) `static int dhcp4_request_routes_to_servers(
                Link *link,
                const str...`
  - `FOREACH_ARRAY` (function, line 725) `FOREACH_ARRAY(dst, servers, n_servers)`
  - `dhcp4_request_routes_to_dns` (function, line 756) `static int dhcp4_request_routes_to_dns(Link *link)`
  - `dhcp4_request_routes_to_ntp` (function, line 777) `static int dhcp4_request_routes_to_ntp(Link *link)`
  - `dhcp4_request_routes` (function, line 798) `static int dhcp4_request_routes(Link *link)`
  - `dhcp_reset_mtu` (function, line 831) `static int dhcp_reset_mtu(Link *link)`
  - `dhcp_reset_hostname` (function, line 846) `static int dhcp_reset_hostname(Link *link)`
  - `dhcp4_lease_lost` (function, line 870) `int dhcp4_lease_lost(Link *link)`
  - `dhcp4_address_handler` (function, line 903) `static int dhcp4_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `dhcp4_request_address` (function, line 920) `static int dhcp4_request_address(Link *link, bool announce)`
  - `dhcp4_request_address_and_routes` (function, line 1020) `static int dhcp4_request_address_and_routes(Link *link, bool announce)`
  - `dhcp_lease_renew` (function, line 1044) `static int dhcp_lease_renew(sd_dhcp_client *client, Link *link)`
  - `dhcp_lease_acquired` (function, line 1073) `static int dhcp_lease_acquired(sd_dhcp_client *client, Link *link)`
  - `dhcp_lease_ip_change` (function, line 1145) `static int dhcp_lease_ip_change(sd_dhcp_client *client, Link *link)`
  - `dhcp_server_is_filtered` (function, line 1155) `static int dhcp_server_is_filtered(Link *link, sd_dhcp_client *client)`
  - `dhcp4_handler` (function, line 1186) `static int dhcp4_handler(sd_dhcp_client *client, int event, void *userdata)`
  - `dhcp4_set_hostname` (function, line 1288) `static int dhcp4_set_hostname(Link *link)`
  - `dhcp4_set_client_identifier` (function, line 1317) `static int dhcp4_set_client_identifier(Link *link)`
  - `dhcp4_set_request_address` (function, line 1392) `static int dhcp4_set_request_address(Link *link)`
  - `SET_FOREACH` (function, line 1399) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 1421) `SET_FOREACH(a, link->addresses)`
  - `link_needs_dhcp_broadcast` (function, line 1437) `static bool link_needs_dhcp_broadcast(Link *link)`
  - `link_dhcp4_ipv6_only_mode` (function, line 1467) `static bool link_dhcp4_ipv6_only_mode(Link *link)`
  - `dhcp4_configure` (function, line 1479) `static int dhcp4_configure(Link *link)`
  - `SET_FOREACH` (function, line 1614) `SET_FOREACH(request_options, link->network->dhcp_request_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1622) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp_client_send_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1630) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp_client_send_vendor_options)`
  - `dhcp4_update_mac` (function, line 1700) `int dhcp4_update_mac(Link *link)`
  - `dhcp4_update_ipv6_connectivity` (function, line 1735) `int dhcp4_update_ipv6_connectivity(Link *link)`
  - `dhcp4_start_full` (function, line 1759) `int dhcp4_start_full(Link *link, bool set_ipv6_connectivity)`
  - `dhcp4_renew` (function, line 1796) `int dhcp4_renew(Link *link)`
  - `dhcp4_configure_duid` (function, line 1815) `static int dhcp4_configure_duid(Link *link)`
  - `dhcp4_process_request` (function, line 1825) `static int dhcp4_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp4_client` (function, line 1850) `int link_request_dhcp4_client(Link *link)`
  - `link_should_drop_dhcp4_config` (function, line 1869) `static bool link_should_drop_dhcp4_config(Link *link, Network *network)`
  - `link_drop_dhcp4_config` (function, line 1888) `int link_drop_dhcp4_config(Link *link, Network *network)`
  - `config_parse_dhcp_max_attempts` (function, line 1915) `int config_parse_dhcp_max_attempts(
                const char *unit,
                const char ...`
  - `config_parse_dhcp_ip_service_type` (function, line 1962) `int config_parse_dhcp_ip_service_type(
                const char *unit,
                const ch...`
  - `config_parse_dhcp_socket_priority` (function, line 1995) `int config_parse_dhcp_socket_priority(
                const char *unit,
                const ch...`
  - `config_parse_dhcp_fallback_lease_lifetime` (function, line 2031) `int config_parse_dhcp_fallback_lease_lifetime(
                const char *unit,
                ...`
  - `config_parse_dhcp_label` (function, line 2068) `int config_parse_dhcp_label(
                const char *unit,
                const char *filena...`
  - `unref` (function, line 1910) `* it will be unref()ed later when a new lease is acquired. */ link->dhcp_client = sd_dhcp_client_unref(link->dhcp_client);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/ip.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/libsystemd/sd-device/device-private.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/conf-parser.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-dhcp-protocol.h`, `src/systemd/sd-ipv4ll.h`

## src/network/networkd-dhcp4.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPClientIdentifier` (enum, line 6)
  - `dhcp4_start` (function, line 17) `static inline int dhcp4_start(Link *link)`
  - `network_adjust_dhcp4` (function, line 13) `void network_adjust_dhcp4(Network *network);`
  - `dhcp4_update_mac` (function, line 14) `int dhcp4_update_mac(Link *link);`
  - `dhcp4_update_ipv6_connectivity` (function, line 15) `int dhcp4_update_ipv6_connectivity(Link *link);`
  - `dhcp4_start_full` (function, line 16) `int dhcp4_start_full(Link *link, bool set_ipv6_connectivity);`
  - `dhcp4_renew` (function, line 20) `int dhcp4_renew(Link *link);`
  - `dhcp4_lease_lost` (function, line 21) `int dhcp4_lease_lost(Link *link);`
  - `dhcp4_check_ready` (function, line 22) `int dhcp4_check_ready(Link *link);`
  - `link_request_dhcp4_client` (function, line 24) `int link_request_dhcp4_client(Link *link);`
  - `link_drop_dhcp4_config` (function, line 25) `int link_drop_dhcp4_config(Link *link, Network *network);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan.c`

## src/network/networkd-dhcp6-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dhcp6_client_state` (function, line 14) `static int property_get_dhcp6_client_state(
                sd_bus *bus,
                const ch...`
  - `dhcp6_client_emit_changed_strv` (function, line 35) `static int dhcp6_client_emit_changed_strv(Link *link, char **properties)`
  - `dhcp6_client_callback_bus` (function, line 54) `void dhcp6_client_callback_bus(sd_dhcp6_client *c, int event, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-dhcp6-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp6_client_callback_bus` (function, line 8) `void dhcp6_client_callback_bus(sd_dhcp6_client *client, int event, void *userdata);`
  - `dhcp6_client_object` (variable, line 6) `extern const BusObjectImplementation dhcp6_client_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp6.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_dhcp6_with_address_enabled` (function, line 32) `bool link_dhcp6_with_address_enabled(Link *link)`
  - `link_get_dhcp6_client_start_mode` (function, line 39) `static DHCP6ClientStartMode link_get_dhcp6_client_start_mode(Link *link)`
  - `dhcp6_remove` (function, line 57) `static int dhcp6_remove(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 68) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 77) `SET_FOREACH(address, link->addresses)`
  - `dhcp6_address_ready_callback` (function, line 89) `static int dhcp6_address_ready_callback(Address *address)`
  - `dhcp6_check_ready` (function, line 102) `int dhcp6_check_ready(Link *link)`
  - `dhcp6_address_handler` (function, line 141) `static int dhcp6_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `verify_dhcp6_address` (function, line 158) `static int verify_dhcp6_address(Link *link, const Address *address)`
  - `dhcp6_request_address` (function, line 194) `static int dhcp6_request_address(
                Link *link,
                const struct in6_ad...`
  - `dhcp6_address_acquired` (function, line 238) `static int dhcp6_address_acquired(Link *link)`
  - `FOREACH_DHCP6_ADDRESS` (function, line 253) `FOREACH_DHCP6_ADDRESS(link->dhcp6_lease)`
  - `dhcp6_request_hostname` (function, line 276) `static int dhcp6_request_hostname(Link *link)`
  - `dhcp6_lease_ip_acquired` (function, line 306) `static int dhcp6_lease_ip_acquired(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_lease_information_acquired` (function, line 352) `static int dhcp6_lease_information_acquired(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_lease_lost` (function, line 369) `static int dhcp6_lease_lost(Link *link)`
  - `dhcp6_handler` (function, line 392) `static void dhcp6_handler(sd_dhcp6_client *client, int event, void *userdata)`
  - `dhcp6_start_on_ra` (function, line 426) `int dhcp6_start_on_ra(Link *link, bool information_request)`
  - `dhcp6_start` (function, line 485) `int dhcp6_start(Link *link)`
  - `dhcp6_set_hostname` (function, line 532) `static int dhcp6_set_hostname(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_set_identifier` (function, line 561) `static int dhcp6_set_identifier(Link *link, sd_dhcp6_client *client)`
  - `dhcp6_configure` (function, line 606) `static int dhcp6_configure(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 637) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp6_client_send_options)`
  - `SET_FOREACH` (function, line 704) `SET_FOREACH(request_options, link->network->dhcp6_request_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 728) `ORDERED_HASHMAP_FOREACH(vendor_option, link->network->dhcp6_client_send_vendor_options)`
  - `dhcp6_update_mac` (function, line 780) `int dhcp6_update_mac(Link *link)`
  - `dhcp6_process_request` (function, line 810) `static int dhcp6_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp6_client` (function, line 839) `int link_request_dhcp6_client(Link *link)`
  - `link_drop_dhcp6_config` (function, line 858) `int link_drop_dhcp6_config(Link *link, Network *network)`
  - `link_serialize_dhcp6_client` (function, line 882) `int link_serialize_dhcp6_client(Link *link, FILE *f)`
  - `config_parse_dhcp6_pd_prefix_hint` (function, line 903) `int config_parse_dhcp6_pd_prefix_hint(
                const char *unit,
                const ch...`
  - `unref` (function, line 877) `* it will be unref()ed later when a new lease is acquired. */ link->dhcp6_client = sd_dhcp6_client_unref(link->dhcp6_client);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/if_addr.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-route.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/conf-parser.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-dhcp6-protocol.h`

## src/network/networkd-dhcp6.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCP6ClientStartMode` (enum, line 6)
  - `link_dhcp6_with_address_enabled` (function, line 14) `bool link_dhcp6_with_address_enabled(Link *link);`
  - `dhcp6_check_ready` (function, line 15) `int dhcp6_check_ready(Link *link);`
  - `dhcp6_update_mac` (function, line 16) `int dhcp6_update_mac(Link *link);`
  - `dhcp6_start` (function, line 17) `int dhcp6_start(Link *link);`
  - `dhcp6_start_on_ra` (function, line 18) `int dhcp6_start_on_ra(Link *link, bool information_request);`
  - `link_request_dhcp6_client` (function, line 20) `int link_request_dhcp6_client(Link *link);`
  - `link_drop_dhcp6_config` (function, line 21) `int link_drop_dhcp6_config(Link *link, Network *network);`
  - `link_serialize_dhcp6_client` (function, line 23) `int link_serialize_dhcp6_client(Link *link, FILE *f);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan.c`

## src/network/networkd-dns.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_use_domains` (function, line 17) `UseDomains link_get_use_domains(Link *link, NetworkConfigSource proto)`
  - `link_get_use_dns` (function, line 66) `bool link_get_use_dns(Link *link, NetworkConfigSource proto)`
  - `link_get_use_dnr` (function, line 103) `bool link_get_use_dnr(Link *link, NetworkConfigSource proto)`
  - `config_parse_domains` (function, line 134) `int config_parse_domains(
                const char *unit,
                const char *filename,...`
  - `config_parse_dns` (function, line 211) `int config_parse_dns(
                const char *unit,
                const char *filename,
   ...`
  - `config_parse_dnssec_negative_trust_anchors` (function, line 270) `int config_parse_dnssec_negative_trust_anchors(
                const char *unit,
               ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hostname-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/network/networkd-dns.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`

## src/network/networkd-dns.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UseDomains` (enum, line 7)
  - `link_get_use_dns` (function, line 16) `bool link_get_use_dns(Link *link, NetworkConfigSource proto);`
  - `link_get_use_dnr` (function, line 17) `bool link_get_use_dnr(Link *link, NetworkConfigSource proto);`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-dns.c`, `src/network/networkd-network.h`, `src/network/test-network-tables.c`

## src/network/networkd-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Address` (type_alias, line 11) `typedef struct Address Address;`
  - `IPv6Token` (type_alias, line 13) `typedef struct IPv6Token IPv6Token;`
  - `Link` (type_alias, line 14) `typedef struct Link Link;`
  - `Manager` (type_alias, line 15) `typedef struct Manager Manager;`
  - `NetDev` (type_alias, line 16) `typedef struct NetDev NetDev;`
  - `Network` (type_alias, line 17) `typedef struct Network Network;`
  - `NextHop` (type_alias, line 18) `typedef struct NextHop NextHop;`
  - `Request` (type_alias, line 19) `typedef struct Request Request;`
  - `Route` (type_alias, line 20) `typedef struct Route Route;`
  - `Wireguard` (type_alias, line 21) `typedef struct Wireguard Wireguard;`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev-util.h`, `src/network/netdev/netdev.h`, `src/network/netdev/wireguard.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address-label.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-can.h`, `src/network/networkd-conf.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-dns.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-ipv6-proxy-ndp.h`, `src/network/networkd-ipv6ll.h`, `src/network/networkd-json.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link-varlink.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-lldp-tx.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager-varlink.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-netlabel.h`, `src/network/networkd-network-bus.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-radv.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route-metric.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-serialize.h`, `src/network/networkd-setlink.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-sriov.h`, `src/network/networkd-state-file.h`, `src/network/networkd-sysctl.h`, `src/network/networkd-util.h`, `src/network/networkd-varlink-metrics.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wiphy.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc.h`, `src/network/tc/tclass.h`

## src/network/networkd-ipv4acd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_ipv4acd_supported` (function, line 27) `bool link_ipv4acd_supported(Link *link)`
  - `address_ipv4acd_enabled` (function, line 54) `static bool address_ipv4acd_enabled(Link *link, const Address *address)`
  - `link_ipv4acd_enabled` (function, line 71) `bool link_ipv4acd_enabled(Link *link)`
  - `ipv4acd_bound` (function, line 83) `bool ipv4acd_bound(Link *link, const Address *address)`
  - `static_ipv4acd_address_remove` (function, line 99) `static int static_ipv4acd_address_remove(Link *link, Address *address, bool on_conflict)`
  - `dhcp4_address_on_conflict` (function, line 122) `static int dhcp4_address_on_conflict(Link *link)`
  - `on_acd` (function, line 145) `static void on_acd(sd_ipv4acd *acd, int event, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 153) `HASHMAP_FOREACH_KEY(val, key, link->ipv4acd_by_address)
                if (val == acd)`
  - `ipv4acd_check_mac` (function, line 194) `static int ipv4acd_check_mac(sd_ipv4acd *acd, const struct ether_addr *mac, void *userdata)`
  - `ipv4acd_start_one` (function, line 208) `static int ipv4acd_start_one(Link *link, sd_ipv4acd *acd)`
  - `ipv4acd_configure` (function, line 221) `int ipv4acd_configure(Link *link, const Address *address)`
  - `ipv4acd_detach` (function, line 299) `void ipv4acd_detach(Link *link, const Address *address)`
  - `ipv4acd_update_mac` (function, line 311) `int ipv4acd_update_mac(Link *link)`
  - `HASHMAP_FOREACH` (function, line 322) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_start` (function, line 331) `int ipv4acd_start(Link *link)`
  - `HASHMAP_FOREACH` (function, line 337) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_stop` (function, line 346) `int ipv4acd_stop(Link *link)`
  - `HASHMAP_FOREACH` (function, line 352) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_set_ifname` (function, line 361) `int ipv4acd_set_ifname(Link *link)`
  - `HASHMAP_FOREACH` (function, line 367) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/netdev/ipvlan.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-ipv4acd.h`

## src/network/networkd-ipv4acd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_ipv4acd_supported` (function, line 6) `bool link_ipv4acd_supported(Link *link);`
  - `link_ipv4acd_enabled` (function, line 7) `bool link_ipv4acd_enabled(Link *link);`
  - `ipv4acd_bound` (function, line 8) `bool ipv4acd_bound(Link *link, const Address *address);`
  - `ipv4acd_configure` (function, line 9) `int ipv4acd_configure(Link *link, const Address *address);`
  - `ipv4acd_detach` (function, line 10) `void ipv4acd_detach(Link *link, const Address *address);`
  - `ipv4acd_update_mac` (function, line 11) `int ipv4acd_update_mac(Link *link);`
  - `ipv4acd_start` (function, line 12) `int ipv4acd_start(Link *link);`
  - `ipv4acd_stop` (function, line 13) `int ipv4acd_stop(Link *link);`
  - `ipv4acd_set_ifname` (function, line 14) `int ipv4acd_set_ifname(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-link.c`, `src/network/networkd-setlink.c`

## src/network/networkd-ipv4ll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_ipv4ll_enabled` (function, line 20) `bool link_ipv4ll_enabled(Link *link)`
  - `address_new_from_ipv4ll` (function, line 35) `static int address_new_from_ipv4ll(Link *link, Address **ret)`
  - `ipv4ll_address_lost` (function, line 63) `static int ipv4ll_address_lost(Link *link)`
  - `ipv4ll_address_handler` (function, line 83) `static int ipv4ll_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `ipv4ll_address_claimed` (function, line 100) `static int ipv4ll_address_claimed(sd_ipv4ll *ll, Link *link)`
  - `ipv4ll_handler` (function, line 125) `static void ipv4ll_handler(sd_ipv4ll *ll, int event, void *userdata)`
  - `ipv4ll_check_mac` (function, line 168) `static int ipv4ll_check_mac(sd_ipv4ll *ll, const struct ether_addr *mac, void *userdata)`
  - `ipv4ll_set_address` (function, line 182) `static int ipv4ll_set_address(Link *link)`
  - `SET_FOREACH` (function, line 191) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 207) `SET_FOREACH(a, link->addresses)`
  - `ipv4ll_configure` (function, line 227) `int ipv4ll_configure(Link *link)`
  - `ipv4ll_start` (function, line 278) `int ipv4ll_start(Link *link)`
  - `link_drop_ipv4ll_config` (function, line 306) `int link_drop_ipv4ll_config(Link *link, Network *network)`
  - `SET_FOREACH` (function, line 322) `SET_FOREACH(a, link->addresses)`
  - `ipv4ll_update_mac` (function, line 335) `int ipv4ll_update_mac(Link *link)`
  - `config_parse_ipv4ll` (function, line 348) `int config_parse_ipv4ll(
                const char *unit,
                const char *filename,
...`
  - `config_parse_ipv4ll_address` (function, line 389) `int config_parse_ipv4ll_address(
                const char *unit,
                const char *fi...`
  - `config_parse_address_family` (function, line 368) `* config_parse_address_family(), except that it * applies only to IPv4 */ r = parse_boolean(rvalue);`
- Depends on: `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-address.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/netif-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ipv4ll.h`

## src/network/networkd-ipv4ll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_ipv4ll_enabled` (function, line 8) `bool link_ipv4ll_enabled(Link *link);`
  - `ipv4ll_configure` (function, line 10) `int ipv4ll_configure(Link *link);`
  - `ipv4ll_start` (function, line 11) `int ipv4ll_start(Link *link);`
  - `link_drop_ipv4ll_config` (function, line 12) `int link_drop_ipv4ll_config(Link *link, Network *network);`
  - `ipv4ll_update_mac` (function, line 13) `int ipv4ll_update_mac(Link *link);`
  - `IPV4LL_ROUTE_METRIC` (macro, line 6) `#define IPV4LL_ROUTE_METRIC`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-link.c`, `src/network/networkd-route.c`, `src/network/networkd-setlink.c`

## src/network/networkd-ipv6-proxy-ndp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_adjust_ipv6_proxy_ndp` (function, line 16) `void network_adjust_ipv6_proxy_ndp(Network *network)`
  - `ipv6_proxy_ndp_address_configure_handler` (function, line 36) `static int ipv6_proxy_ndp_address_configure_handler(
                sd_netlink *rtnl,
          ...`
  - `ipv6_proxy_ndp_address_configure` (function, line 62) `static int ipv6_proxy_ndp_address_configure(const struct in6_addr *address, Link *link, Request *...`
  - `ipv6_proxy_ndp_address_process_request` (function, line 88) `static int ipv6_proxy_ndp_address_process_request(Request *req, Link *link, struct in6_addr *addr...`
  - `link_request_static_ipv6_proxy_ndp_addresses` (function, line 105) `int link_request_static_ipv6_proxy_ndp_addresses(Link *link)`
  - `SET_FOREACH` (function, line 114) `SET_FOREACH(address, link->network->ipv6_proxy_ndp_addresses)`
  - `config_parse_ipv6_proxy_ndp_address` (function, line 138) `int config_parse_ipv6_proxy_ndp_address(
                const char *unit,
                const ...`
- Depends on: `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/network/networkd-ipv6-proxy-ndp.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-ipv6-proxy-ndp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_adjust_ipv6_proxy_ndp` (function, line 6) `void network_adjust_ipv6_proxy_ndp(Network *network);`
  - `link_request_static_ipv6_proxy_ndp_addresses` (function, line 8) `int link_request_static_ipv6_proxy_ndp_addresses(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-ipv6ll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_ipv6ll_enabled` (function, line 21) `bool link_ipv6ll_enabled(Link *link)`
  - `link_ipv6ll_enabled_harder` (function, line 45) `bool link_ipv6ll_enabled_harder(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 58) `ORDERED_HASHMAP_FOREACH(a, link->network->addresses_by_section)`
  - `link_get_ipv6ll_addrgen_mode` (function, line 70) `IPv6LinkLocalAddressGenMode link_get_ipv6ll_addrgen_mode(Link *link)`
  - `ipv6ll_addrgen_mode_fill_message` (function, line 85) `int ipv6ll_addrgen_mode_fill_message(sd_netlink_message *message, IPv6LinkLocalAddressGenMode mode)`
  - `link_update_ipv6ll_addrgen_mode` (function, line 114) `int link_update_ipv6ll_addrgen_mode(Link *link, sd_netlink_message *message)`
  - `link_set_ipv6ll_stable_secret` (function, line 176) `int link_set_ipv6ll_stable_secret(Link *link)`
  - `link_set_ipv6ll_addrgen_mode` (function, line 215) `int link_set_ipv6ll_addrgen_mode(Link *link, IPv6LinkLocalAddressGenMode mode)`
  - `STABLE_SECRET_APP_ID_1` (macro, line 173) `#define STABLE_SECRET_APP_ID_1`
  - `STABLE_SECRET_APP_ID_2` (macro, line 174) `#define STABLE_SECRET_APP_ID_2`
- Depends on: `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/networkd-address.h`, `src/network/networkd-ipv6ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-ipv6ll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPv6LinkLocalAddressGenMode` (enum, line 8)
  - `link_ipv6ll_enabled` (function, line 17) `bool link_ipv6ll_enabled(Link *link);`
  - `link_ipv6ll_enabled_harder` (function, line 18) `bool link_ipv6ll_enabled_harder(Link *link);`
  - `ipv6ll_addrgen_mode_fill_message` (function, line 21) `int ipv6ll_addrgen_mode_fill_message(sd_netlink_message *message, IPv6LinkLocalAddressGenMode mode);`
  - `link_update_ipv6ll_addrgen_mode` (function, line 22) `int link_update_ipv6ll_addrgen_mode(Link *link, sd_netlink_message *message);`
  - `link_set_ipv6ll_stable_secret` (function, line 24) `int link_set_ipv6ll_stable_secret(Link *link);`
  - `link_set_ipv6ll_addrgen_mode` (function, line 25) `int link_set_ipv6ll_addrgen_mode(Link *link, IPv6LinkLocalAddressGenMode mode);`
- Depends on: `src/include/uapi/linux/if_link.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-ipv6ll.c`, `src/network/networkd-link.h`, `src/network/networkd-network.h`

## src/network/networkd-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_append_json` (function, line 38) `static int address_append_json(Address *address, bool serializing, sd_json_variant **array)`
  - `addresses_append_json` (function, line 91) `int addresses_append_json(Link *link, bool serializing, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 99) `SET_FOREACH(address, link->addresses)`
  - `neighbor_append_json` (function, line 117) `static int neighbor_append_json(Neighbor *n, sd_json_variant **array)`
  - `neighbors_append_json` (function, line 137) `static int neighbors_append_json(Set *neighbors, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 144) `SET_FOREACH(neighbor, neighbors)`
  - `nexthop_group_build_json` (function, line 153) `static int nexthop_group_build_json(NextHop *nexthop, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 161) `HASHMAP_FOREACH(g, nexthop->group)`
  - `nexthop_append_json` (function, line 174) `static int nexthop_append_json(NextHop *n, bool serializing, sd_json_variant **array)`
  - `nexthops_append_json` (function, line 225) `int nexthops_append_json(Manager *manager, int ifindex, sd_json_variant **v)`
  - `HASHMAP_FOREACH` (function, line 233) `HASHMAP_FOREACH(nexthop, manager->nexthops_by_id)`
  - `route_append_json` (function, line 256) `static int route_append_json(Route *route, bool serializing, sd_json_variant **array)`
  - `routes_append_json` (function, line 334) `int routes_append_json(Manager *manager, int ifindex, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 342) `SET_FOREACH(route, manager->routes)`
  - `routing_policy_rule_append_json` (function, line 365) `static int routing_policy_rule_append_json(RoutingPolicyRule *rule, sd_json_variant **array)`
  - `routing_policy_rules_append_json` (function, line 423) `static int routing_policy_rules_append_json(Set *rules, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 430) `SET_FOREACH(rule, rules)`
  - `network_append_json` (function, line 439) `static int network_append_json(Network *network, sd_json_variant **v)`
  - `netdev_append_json` (function, line 460) `static int netdev_append_json(NetDev *netdev, sd_json_variant **v)`
  - `device_append_json` (function, line 472) `static int device_append_json(sd_device *device, sd_json_variant **v)`
  - `dns_append_json_one` (function, line 504) `static int dns_append_json_one(Link *link, const struct in_addr_full *a, NetworkConfigSource s, c...`
  - `dns_append_json` (function, line 523) `static int dns_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 600) `SET_FOREACH(a, link->ndisc_rdnss)`
  - `dnr_append_json_one` (function, line 615) `static int dnr_append_json_one(Link *link, const struct sd_dns_resolver *res, NetworkConfigSource...`
  - `FOREACH_ARRAY` (function, line 624) `FOREACH_ARRAY(addr, res->addrs, res->n_addrs)`
  - `dnr_append_json` (function, line 651) `static int dnr_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 708) `SET_FOREACH(a, link->ndisc_dnr)`
  - `server_append_json_one_addr` (function, line 722) `static int server_append_json_one_addr(int family, const union in_addr_union *a, NetworkConfigSou...`
  - `server_append_json_one_fqdn` (function, line 743) `static int server_append_json_one_fqdn(int family, const char *fqdn, NetworkConfigSource s, const...`
  - `server_append_json_one_string` (function, line 755) `static int server_append_json_one_string(const char *str, NetworkConfigSource s, sd_json_variant ...`
  - `ntp_append_json` (function, line 767) `static int ntp_append_json(Link *link, sd_json_variant **v)`
  - `STRV_FOREACH` (function, line 777) `STRV_FOREACH(p, link->ntp ?: link->network->ntp)`
  - `domain_append_json` (function, line 842) `static int domain_append_json(int family, const char *domain, NetworkConfigSource s, const union ...`
  - `sip_append_json` (function, line 854) `static int sip_append_json(Link *link, sd_json_variant **v)`
  - `domains_append_json` (function, line 923) `static int domains_append_json(Link *link, bool is_route, sd_json_variant **v)`
  - `ORDERED_SET_FOREACH` (function, line 942) `ORDERED_SET_FOREACH(domain, link_domains ?: network_domains)`
  - `SET_FOREACH` (function, line 988) `SET_FOREACH(a, link->ndisc_dnssl)`
  - `nta_append_json` (function, line 1001) `static int nta_append_json(const char *nta, NetworkConfigSource s, sd_json_variant **array)`
  - `ntas_append_json` (function, line 1011) `static int ntas_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 1022) `SET_FOREACH(nta, link->dnssec_negative_trust_anchors ?: link->network->dnssec_negative_trust_anch...`
  - `dns_misc_append_json` (function, line 1033) `static int dns_misc_append_json(Link *link, sd_json_variant **v)`
  - `captive_portal_append_json` (function, line 1097) `static int captive_portal_append_json(Link *link, sd_json_variant **v)`
  - `pref64_append_json` (function, line 1111) `static int pref64_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 1122) `SET_FOREACH(i, link->ndisc_pref64)`
  - `dhcp_server_append_json` (function, line 1140) `static int dhcp_server_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_vendor_options_append_json` (function, line 1168) `static int dhcp6_client_vendor_options_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1181) `FOREACH_ARRAY(option, options, n_vendor_options)`
  - `dhcp6_client_lease_append_json` (function, line 1194) `static int dhcp6_client_lease_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_pd_append_json` (function, line 1228) `static int dhcp6_client_pd_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1240) `FOREACH_DHCP6_PD_PREFIX(link->dhcp6_lease)`
  - `dhcp6_client_duid_append_json` (function, line 1275) `static int dhcp6_client_duid_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_append_json` (function, line 1298) `static int dhcp6_client_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_lease_append_json` (function, line 1327) `static int dhcp_client_lease_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_pd_append_json` (function, line 1367) `static int dhcp_client_pd_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1393) `FOREACH_ARRAY(br_address, br_addresses, n_br_addresses)`
  - `dhcp_client_private_options_append_json` (function, line 1412) `static int dhcp_client_private_options_append_json(Link *link, sd_json_variant **v)`
  - `LIST_FOREACH` (function, line 1422) `LIST_FOREACH(options, option, link->dhcp_lease->private_options)`
  - `dhcp_client_id_append_json` (function, line 1434) `static int dhcp_client_id_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_append_json` (function, line 1457) `static int dhcp_client_append_json(Link *link, sd_json_variant **v)`
  - `lldp_tx_append_json` (function, line 1486) `static int lldp_tx_append_json(Link *link, sd_json_variant **v)`
  - `link_build_json` (function, line 1503) `int link_build_json(Link *link, sd_json_variant **ret)`
  - `links_append_json` (function, line 1661) `static int links_append_json(Manager *manager, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1674) `FOREACH_ARRAY(link, links, n_links)`
  - `manager_build_json` (function, line 1689) `int manager_build_json(Manager *manager, sd_json_variant **ret)`
- Depends on: `src/basic/extract-word.h`, `src/basic/in-addr-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-json.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-ntp.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-wwan.h`, `src/shared/ip-protocol-list.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/shared/wifi-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`

## src/network/networkd-json.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `addresses_append_json` (function, line 6) `int addresses_append_json(Link *link, bool serializing, sd_json_variant **v);`
  - `nexthops_append_json` (function, line 7) `int nexthops_append_json(Manager *manager, int ifindex, sd_json_variant **v);`
  - `routes_append_json` (function, line 8) `int routes_append_json(Manager *manager, int ifindex, sd_json_variant **v);`
  - `link_build_json` (function, line 9) `int link_build_json(Link *link, sd_json_variant **ret);`
  - `manager_build_json` (function, line 10) `int manager_build_json(Manager *manager, sd_json_variant **ret);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-serialize.c`

## src/network/networkd-link-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_bit_rates` (function, line 36) `static int property_get_bit_rates(
                sd_bus *bus,
                const char *path,...`
  - `verify_managed_link` (function, line 56) `static int verify_managed_link(Link *l, sd_bus_error *error)`
  - `bus_link_method_set_ntp_servers` (function, line 65) `int bus_link_method_set_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 80) `STRV_FOREACH(i, ntp)`
  - `bus_link_method_set_dns_servers_internal` (function, line 108) `static int bus_link_method_set_dns_servers_internal(sd_bus_message *message, void *userdata, sd_b...`
  - `bus_link_method_set_dns_servers` (function, line 158) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_ex` (function, line 162) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_domains` (function, line 166) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_default_route` (function, line 248) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_llmnr` (function, line 284) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_mdns` (function, line 330) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_over_tls` (function, line 376) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec` (function, line 422) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 468) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd...`
  - `STRV_FOREACH` (function, line 484) `STRV_FOREACH(i, ntas)`
  - `STRV_FOREACH` (function, line 498) `STRV_FOREACH(i, ntas)`
  - `bus_link_method_revert_ntp` (function, line 524) `int bus_link_method_revert_ntp(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_revert_dns` (function, line 553) `int bus_link_method_revert_dns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_force_renew` (function, line 583) `int bus_link_method_force_renew(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_renew` (function, line 612) `int bus_link_method_renew(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_reconfigure` (function, line 639) `int bus_link_method_reconfigure(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_describe` (function, line 663) `int bus_link_method_describe(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `link_bus_path` (function, line 787) `char* link_bus_path(Link *link)`
  - `link_node_enumerator` (function, line 805) `int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_err...`
  - `HASHMAP_FOREACH` (function, line 819) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `link_object_find` (function, line 835) `int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void *...`
  - `link_send_changed_strv` (function, line 873) `int link_send_changed_strv(Link *link, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 34) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_administrative_state, link_state, LinkState);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-json.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-state-file.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/dns-domain.h`, `src/shared/resolve-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp-server.h`

## src/network/networkd-link-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_bus_path` (function, line 8) `char* link_bus_path(Link *link);`
  - `link_node_enumerator` (function, line 9) `int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `link_object_find` (function, line 10) `int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `link_send_changed_strv` (function, line 11) `int link_send_changed_strv(Link *link, char **properties);`
  - `property_get_operational_state` (function, line 14) `int property_get_operational_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_carrier_state` (function, line 15) `int property_get_carrier_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_address_state` (function, line 16) `int property_get_address_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_online_state` (function, line 17) `int property_get_online_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_ntp_servers` (function, line 19) `int bus_link_method_set_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_servers` (function, line 20) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_servers_ex` (function, line 21) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_domains` (function, line 22) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_default_route` (function, line 23) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_llmnr` (function, line 24) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_mdns` (function, line 25) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dns_over_tls` (function, line 26) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec` (function, line 27) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 28) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_revert_ntp` (function, line 29) `int bus_link_method_revert_ntp(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_revert_dns` (function, line 30) `int bus_link_method_revert_dns(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_renew` (function, line 31) `int bus_link_method_renew(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_force_renew` (function, line 32) `int bus_link_method_force_renew(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_reconfigure` (function, line 33) `int bus_link_method_reconfigure(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_link_method_describe` (function, line 34) `int bus_link_method_describe(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `link_object` (variable, line 6) `extern const BusObjectImplementation link_object;`
  - `link_send_changed` (macro, line 12) `#define link_send_changed(link, ...)`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-link-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dispatch_link` (function, line 15) `int dispatch_link(sd_varlink *vlink, sd_json_variant *parameters, Manager *manager, DispatchLinkF...`
  - `vl_method_link_describe` (function, line 71) `int vl_method_link_describe(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_link_up_or_down` (function, line 92) `static int vl_method_link_up_or_down(sd_varlink *vlink, sd_json_variant *parameters, Manager *man...`
  - `vl_method_link_up` (function, line 120) `int vl_method_link_up(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `vl_method_link_down` (function, line 124) `int vl_method_link_down(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `vl_method_link_renew` (function, line 128) `int vl_method_link_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `vl_method_link_force_renew` (function, line 158) `int vl_method_link_force_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_link_reconfigure` (function, line 190) `int vl_method_link_reconfigure(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_...`
- Depends on: `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-json.h`, `src/network/networkd-link-varlink.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-setlink.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-link-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DispatchLinkFlag` (enum, line 6)
  - `dispatch_link` (function, line 11) `int dispatch_link(sd_varlink *vlink, sd_json_variant *parameters, Manager *manager, DispatchLinkFlag flags, Link **ret);`
  - `vl_method_link_describe` (function, line 13) `int vl_method_link_describe(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_link_up` (function, line 14) `int vl_method_link_up(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_link_down` (function, line 15) `int vl_method_link_down(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_link_renew` (function, line 16) `int vl_method_link_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_link_force_renew` (function, line 17) `int vl_method_link_force_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_link_reconfigure` (function, line 18) `int vl_method_link_reconfigure(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link-varlink.c`, `src/network/networkd-manager-varlink.c`

## src/network/networkd-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LinkReconfigurationData` (struct, line 1508)
  - `link_required_operstate_for_online` (function, line 78) `void link_required_operstate_for_online(Link *link, LinkOperationalStateRange *ret)`
  - `link_required_family_for_online` (function, line 107) `AddressFamily link_required_family_for_online(Link *link)`
  - `link_ipv6_enabled` (function, line 125) `bool link_ipv6_enabled(Link *link)`
  - `link_has_ipv6_connectivity` (function, line 149) `bool link_has_ipv6_connectivity(Link *link)`
  - `link_is_ready_to_configure_one` (function, line 175) `static bool link_is_ready_to_configure_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_configure` (function, line 201) `bool link_is_ready_to_configure(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_configure_by_name` (function, line 205) `bool link_is_ready_to_configure_by_name(Manager *manager, const char *name, bool allow_unmanaged)`
  - `link_ntp_settings_clear` (function, line 216) `void link_ntp_settings_clear(Link *link)`
  - `link_dns_settings_clear` (function, line 220) `void link_dns_settings_clear(Link *link)`
  - `link_free_engines` (function, line 239) `static void link_free_engines(Link *link)`
  - `link_free` (function, line 266) `static Link* link_free(Link *link)`
  - `link_get_by_index` (function, line 317) `int link_get_by_index(Manager *m, int ifindex, Link **ret)`
  - `link_get_by_name` (function, line 334) `int link_get_by_name(Manager *m, const char *ifname, Link **ret)`
  - `link_get_by_hw_addr` (function, line 349) `int link_get_by_hw_addr(Manager *m, const struct hw_addr_data *hw_addr, Link **ret)`
  - `link_get_master` (function, line 364) `int link_get_master(Link *link, Link **ret)`
  - `link_set_state` (function, line 375) `void link_set_state(Link *link, LinkState state)`
  - `link_stop_engines` (function, line 391) `int link_stop_engines(Link *link, bool may_keep_dynamic)`
  - `link_enter_failed` (function, line 451) `void link_enter_failed(Link *link)`
  - `link_check_ready` (function, line 474) `void link_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 545) `SET_FOREACH(a, link->addresses)`
  - `link_request_static_configs` (function, line 619) `static int link_request_static_configs(Link *link)`
  - `link_request_stacked_netdevs` (function, line 665) `int link_request_stacked_netdevs(Link *link, NetDevLocalAddressType type)`
  - `HASHMAP_FOREACH` (function, line 678) `HASHMAP_FOREACH(netdev, link->network->stacked_netdevs)`
  - `link_acquire_dynamic_ipv6_conf` (function, line 695) `static int link_acquire_dynamic_ipv6_conf(Link *link)`
  - `link_acquire_dynamic_ipv4_conf` (function, line 715) `static int link_acquire_dynamic_ipv4_conf(Link *link)`
  - `link_acquire_dynamic_conf` (function, line 754) `static int link_acquire_dynamic_conf(Link *link)`
  - `link_ipv6ll_gained` (function, line 795) `int link_ipv6ll_gained(Link *link)`
  - `link_handle_bound_to_list` (function, line 817) `int link_handle_bound_to_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 829) `HASHMAP_FOREACH(l, link->bound_to_links)
                if (link_has_carrier(l))`
  - `link_handle_bound_by_list` (function, line 843) `static int link_handle_bound_by_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 851) `HASHMAP_FOREACH(l, link->bound_by_links)`
  - `link_put_carrier` (function, line 860) `static int link_put_carrier(Link *link, Link *carrier, Hashmap **h)`
  - `link_new_bound_by_list` (function, line 881) `static int link_new_bound_by_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 891) `HASHMAP_FOREACH(carrier, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 905) `HASHMAP_FOREACH(carrier, link->bound_by_links)`
  - `link_new_bound_to_list` (function, line 914) `static int link_new_bound_to_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 930) `HASHMAP_FOREACH(carrier, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 938) `HASHMAP_FOREACH(carrier, link->bound_to_links)`
  - `link_free_bound_to_list` (function, line 947) `static void link_free_bound_to_list(Link *link)`
  - `link_free_bound_by_list` (function, line 964) `static void link_free_bound_by_list(Link *link)`
  - `link_append_to_master` (function, line 983) `static int link_append_to_master(Link *link)`
  - `link_drop_from_master` (function, line 1002) `static void link_drop_from_master(Link *link)`
  - `link_drop_requests` (function, line 1016) `static int link_drop_requests(Link *link)`
  - `ORDERED_SET_FOREACH` (function, line 1023) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `link_drop` (function, line 1070) `static Link *link_drop(Link *link)`
  - `link_drop_unmanaged_config` (function, line 1113) `static int link_drop_unmanaged_config(Link *link)`
  - `link_drop_static_config` (function, line 1129) `static int link_drop_static_config(Link *link)`
  - `link_drop_dynamic_config` (function, line 1144) `static int link_drop_dynamic_config(Link *link, Network *network)`
  - `link_configure` (function, line 1175) `static int link_configure(Link *link)`
  - `link_get_network` (function, line 1307) `static int link_get_network(Link *link, Network **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1315) `ORDERED_HASHMAP_FOREACH(network, link->manager->networks)`
  - `link_enter_unmanaged` (function, line 1361) `static void link_enter_unmanaged(Link *link)`
  - `link_managed_by_us` (function, line 1390) `static int link_managed_by_us(Link *link)`
  - `link_reconfigure_impl` (function, line 1416) `int link_reconfigure_impl(Link *link, LinkReconfigurationFlag flags)`
  - `link_reconfiguration_data_free` (function, line 1517) `static LinkReconfigurationData* link_reconfiguration_data_free(LinkReconfigurationData *data)`
  - `link_reconfiguration_data_destroy_callback` (function, line 1530) `static void link_reconfiguration_data_destroy_callback(LinkReconfigurationData *data)`
  - `link_reconfigure_handler` (function, line 1563) `static int link_reconfigure_handler(sd_netlink *rtnl, sd_netlink_message *m, LinkReconfigurationD...`
  - `link_reconfigure_full` (function, line 1580) `int link_reconfigure_full(Link *link, LinkReconfigurationFlag flags, sd_bus_message *message, sd_...`
  - `link_initialized_and_synced` (function, line 1636) `static int link_initialized_and_synced(Link *link)`
  - `link_initialized_handler` (function, line 1658) `static int link_initialized_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_initialized` (function, line 1672) `static int link_initialized(Link *link, sd_device *device)`
  - `link_check_initialized` (function, line 1715) `int link_check_initialized(Link *link)`
  - `manager_udev_process_link` (function, line 1751) `int manager_udev_process_link(Manager *m, sd_device *device, sd_device_action_t action)`
  - `link_carrier_gained` (function, line 1794) `static int link_carrier_gained(Link *link)`
  - `link_carrier_lost_impl` (function, line 1864) `static int link_carrier_lost_impl(Link *link)`
  - `link_carrier_lost_handler` (function, line 1885) `static int link_carrier_lost_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_carrier_lost` (function, line 1898) `static int link_carrier_lost(Link *link)`
  - `link_admin_state_up` (function, line 1953) `static int link_admin_state_up(Link *link)`
  - `link_admin_state_down` (function, line 1976) `static int link_admin_state_down(Link *link)`
  - `link_is_enslaved` (function, line 1995) `static bool link_is_enslaved(Link *link)`
  - `link_update_operstate` (function, line 2005) `void link_update_operstate(Link *link, bool also_update_master)`
  - `SET_FOREACH` (function, line 2030) `SET_FOREACH(slave, link->slaves)`
  - `link_has_carrier` (function, line 2152) `bool link_has_carrier(Link *link)`
  - `link_is_up` (function, line 2157) `bool link_is_up(Link *link)`
  - `link_multicast_enabled` (function, line 2162) `bool link_multicast_enabled(Link *link)`
  - `link_update_flags` (function, line 2178) `static int link_update_flags(Link *link, sd_netlink_message *message)`
  - `link_update_master` (function, line 2268) `static int link_update_master(Link *link, sd_netlink_message *message)`
  - `link_update_driver` (function, line 2306) `static int link_update_driver(Link *link, sd_netlink_message *message)`
  - `link_update_permanent_hardware_address` (function, line 2352) `static int link_update_permanent_hardware_address(Link *link, sd_netlink_message *message)`
  - `link_update_hardware_address` (function, line 2374) `static int link_update_hardware_address(Link *link, sd_netlink_message *message)`
  - `link_update_mtu` (function, line 2457) `static int link_update_mtu(Link *link, sd_netlink_message *message)`
  - `link_update_alternative_names` (function, line 2521) `static int link_update_alternative_names(Link *link, sd_netlink_message *message)`
  - `STRV_FOREACH` (function, line 2544) `STRV_FOREACH(n, link->alternative_names)`
  - `link_update_name` (function, line 2553) `static int link_update_name(Link *link, sd_netlink_message *message)`
  - `link_update` (function, line 2649) `static int link_update(Link *link, sd_netlink_message *message)`
  - `link_drop_or_unref` (function, line 2704) `static Link *link_drop_or_unref(Link *link)`
  - `link_new` (function, line 2714) `static int link_new(Manager *manager, sd_netlink_message *message, Link **ret)`
  - `manager_rtnl_process_link` (function, line 2813) `int manager_rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *message, Manager *manager)`
  - `link_getlink_handler_internal` (function, line 2943) `int link_getlink_handler_internal(sd_netlink *rtnl, sd_netlink_message *m, Link *link, const char...`
  - `link_call_getlink` (function, line 2980) `int link_call_getlink(Link *link, link_netlink_message_handler_t callback)`
  - `link_flags_to_string_alloc` (function, line 3014) `int link_flags_to_string_alloc(uint32_t flags, char **ret)`
  - `link_has_local_lease_domain` (function, line 3061) `bool link_has_local_lease_domain(Link *link)`
  - `radv_start` (function, line 774) `* below will be called in radv_start(). */ r = dhcp_request_prefix_delegation(link);`
  - `FLAG_STRING` (macro, line 2173) `#define FLAG_STRING(string, flag, old, new)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/arphrd-util.h`, `src/basic/bitfield.h`, `src/basic/errno-util.h`, `src/basic/format-ifname.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/logarithm.h`, `src/include/override/net/if.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/netdevice.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address-label.h`, `src/network/networkd-address.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-ipv6-proxy-ndp.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-tx.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-radv.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-setlink.h`, `src/network/networkd-sriov.h`, `src/network/networkd-state-file.h`, `src/network/networkd-sysctl.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wwan-bus.h`, `src/network/tc/tc.h`, `src/shared/dns-domain.h`, `src/shared/ethtool-util.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-dhcp6-lease.h`, `src/systemd/sd-ipv4ll.h`, `src/systemd/sd-lldp-rx.h`, `src/systemd/sd-ndisc.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-radv.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Link` (struct, line 31)
  - `LinkState` (enum, line 14)
  - `LinkReconfigurationFlag` (enum, line 26)
  - `link_reconfigure` (function, line 247) `static inline int link_reconfigure(Link *link, LinkReconfigurationFlag flags)`
  - `link_is_ready_to_configure` (function, line 207) `bool link_is_ready_to_configure(Link *link, bool allow_unmanaged);`
  - `link_is_ready_to_configure_by_name` (function, line 208) `bool link_is_ready_to_configure_by_name(Manager *manager, const char *name, bool allow_unmanaged);`
  - `link_ntp_settings_clear` (function, line 210) `void link_ntp_settings_clear(Link *link);`
  - `link_dns_settings_clear` (function, line 211) `void link_dns_settings_clear(Link *link);`
  - `link_get_by_index` (function, line 216) `int link_get_by_index(Manager *m, int ifindex, Link **ret);`
  - `link_get_by_name` (function, line 217) `int link_get_by_name(Manager *m, const char *ifname, Link **ret);`
  - `link_get_by_hw_addr` (function, line 218) `int link_get_by_hw_addr(Manager *m, const struct hw_addr_data *hw_addr, Link **ret);`
  - `link_get_master` (function, line 219) `int link_get_master(Link *link, Link **ret);`
  - `link_getlink_handler_internal` (function, line 221) `int link_getlink_handler_internal(sd_netlink *rtnl, sd_netlink_message *m, Link *link, const char *error_msg);`
  - `link_call_getlink` (function, line 222) `int link_call_getlink(Link *link, link_netlink_message_handler_t callback);`
  - `link_handle_bound_to_list` (function, line 223) `int link_handle_bound_to_list(Link *link);`
  - `link_enter_failed` (function, line 225) `void link_enter_failed(Link *link);`
  - `link_set_state` (function, line 226) `void link_set_state(Link *link, LinkState state);`
  - `link_check_ready` (function, line 227) `void link_check_ready(Link *link);`
  - `link_update_operstate` (function, line 229) `void link_update_operstate(Link *link, bool also_update_master);`
  - `link_has_carrier` (function, line 231) `bool link_has_carrier(Link *link);`
  - `link_is_up` (function, line 232) `bool link_is_up(Link *link);`
  - `link_multicast_enabled` (function, line 233) `bool link_multicast_enabled(Link *link);`
  - `link_ipv6_enabled` (function, line 235) `bool link_ipv6_enabled(Link *link);`
  - `link_ipv6ll_gained` (function, line 236) `int link_ipv6ll_gained(Link *link);`
  - `link_has_ipv6_connectivity` (function, line 237) `bool link_has_ipv6_connectivity(Link *link);`
  - `link_stop_engines` (function, line 239) `int link_stop_engines(Link *link, bool may_keep_dynamic);`
  - `link_request_stacked_netdevs` (function, line 243) `int link_request_stacked_netdevs(Link *link, NetDevLocalAddressType type);`
  - `link_reconfigure_impl` (function, line 245) `int link_reconfigure_impl(Link *link, LinkReconfigurationFlag flags);`
  - `link_reconfigure_full` (function, line 246) `int link_reconfigure_full(Link *link, LinkReconfigurationFlag flags, sd_bus_message *message, sd_varlink *varlink, unsigned *counter);`
  - `link_check_initialized` (function, line 251) `int link_check_initialized(Link *link);`
  - `manager_udev_process_link` (function, line 253) `int manager_udev_process_link(Manager *m, sd_device *device, sd_device_action_t action);`
  - `manager_rtnl_process_link` (function, line 254) `int manager_rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `link_required_operstate_for_online` (function, line 259) `void link_required_operstate_for_online(Link *link, LinkOperationalStateRange *ret);`
  - `link_has_local_lease_domain` (function, line 262) `bool link_has_local_lease_domain(Link *link);`
  - `link_hash_ops` (variable, line 203) `extern const struct hash_ops link_hash_ops;`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/ratelimit.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-forward.h`, `src/network/networkd-ipv6ll.h`, `src/shared/resolve-util.h`
- Imported by: `src/network/netdev/bond.c`, `src/network/netdev/hsr.c`, `src/network/netdev/ipoib.c`, `src/network/netdev/ipvlan.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macvlan.c`, `src/network/netdev/netdev-util.c`, `src/network/netdev/tunnel.h`, `src/network/netdev/vxlan.c`, `src/network/netdev/xfrm.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-speed-meter.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/tc/htb.c`, `src/network/tc/netem.c`, `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`, `src/network/tc/teql.c`

## src/network/networkd-lldp-rx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_lldp_rx_enabled` (function, line 26) `static bool link_lldp_rx_enabled(Link *link)`
  - `lldp_rx_handler` (function, line 47) `static void lldp_rx_handler(sd_lldp_rx *lldp_rx, sd_lldp_rx_event_t event, sd_lldp_neighbor *n, v...`
  - `link_lldp_rx_configure` (function, line 63) `int link_lldp_rx_configure(Link *link)`
- Depends on: `src/basic/string-table.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-lldp-rx.h`

## src/network/networkd-lldp-rx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LLDPMode` (enum, line 6)
  - `link_lldp_rx_configure` (function, line 14) `int link_lldp_rx_configure(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-lldp-rx.c`, `src/network/networkd-network.h`, `src/network/test-network-tables.c`

## src/network/networkd-lldp-tx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_lldp_tx_enabled` (function, line 18) `static bool link_lldp_tx_enabled(Link *link)`
  - `link_lldp_tx_configure` (function, line 37) `int link_lldp_tx_configure(Link *link)`
  - `link_lldp_tx_update_capabilities` (function, line 96) `int link_lldp_tx_update_capabilities(Link *link)`
  - `config_parse_lldp_multicast_mode` (function, line 134) `int config_parse_lldp_multicast_mode(
                const char *unit,
                const cha...`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/netdev/vlan.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-tx.h`, `src/network/networkd-manager.h`, `src/network/networkd-sysctl.h`, `src/systemd/sd-lldp-tx.h`

## src/network/networkd-lldp-tx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_lldp_tx_configure` (function, line 6) `int link_lldp_tx_configure(Link *link);`
  - `link_lldp_tx_update_capabilities` (function, line 7) `int link_lldp_tx_update_capabilities(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-sysctl.c`

## src/network/networkd-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_list_links` (function, line 24) `static int method_list_links(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 38) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `method_get_link_by_name` (function, line 61) `static int method_get_link_by_name(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_link_by_index` (function, line 91) `static int method_get_link_by_index(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `call_link_method` (function, line 121) `static int call_link_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handler...`
  - `bus_method_set_link_ntp_servers` (function, line 140) `static int bus_method_set_link_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers` (function, line 144) `static int bus_method_set_link_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers_ex` (function, line 148) `static int bus_method_set_link_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `bus_method_set_link_domains` (function, line 152) `static int bus_method_set_link_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_default_route` (function, line 156) `static int bus_method_set_link_default_route(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_method_set_link_llmnr` (function, line 160) `static int bus_method_set_link_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_mdns` (function, line 164) `static int bus_method_set_link_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dns_over_tls` (function, line 168) `static int bus_method_set_link_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `bus_method_set_link_dnssec` (function, line 172) `static int bus_method_set_link_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dnssec_negative_trust_anchors` (function, line 176) `static int bus_method_set_link_dnssec_negative_trust_anchors(sd_bus_message *message, void *userd...`
  - `bus_method_revert_link_ntp` (function, line 180) `static int bus_method_revert_link_ntp(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_revert_link_dns` (function, line 184) `static int bus_method_revert_link_dns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_renew_link` (function, line 188) `static int bus_method_renew_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_force_renew_link` (function, line 192) `static int bus_method_force_renew_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reconfigure_link` (function, line 196) `static int bus_method_reconfigure_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reload` (function, line 200) `static int bus_method_reload(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_describe_link` (function, line 228) `static int bus_method_describe_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_describe` (function, line 232) `static int bus_method_describe(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `property_get_namespace_id` (function, line 260) `static int property_get_namespace_id(
                sd_bus *bus,
                const char *pa...`
  - `property_get_namespace_nsid` (function, line 288) `static int property_get_namespace_nsid(
                sd_bus *bus,
                const char *...`
  - `manager_send_changed_strv` (function, line 434) `int manager_send_changed_strv(Manager *manager, char **properties)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-json.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-network-bus.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/network/networkd-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_send_changed_strv` (function, line 8) `int manager_send_changed_strv(Manager *m, char **properties);`
  - `manager_object` (variable, line 6) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-bus.c`, `src/network/networkd-manager.c`, `src/network/networkd-state-file.c`, `src/network/networkd.c`

## src/network/networkd-manager-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vl_method_describe` (function, line 26) `static int vl_method_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `vl_method_get_states` (function, line 45) `static int vl_method_get_states(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_get_namespace_id` (function, line 65) `static int vl_method_get_namespace_id(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `link_append_lldp_neighbors` (function, line 97) `static int link_append_lldp_neighbors(Link *link, sd_json_variant *v, sd_json_variant **array)`
  - `vl_method_get_lldp_neighbors` (function, line 110) `static int vl_method_get_lldp_neighbors(sd_varlink *vlink, sd_json_variant *parameters, sd_varlin...`
  - `HASHMAP_FOREACH` (function, line 135) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `vl_method_set_persistent_storage` (function, line 159) `static int vl_method_set_persistent_storage(sd_varlink *vlink, sd_json_variant *parameters, sd_va...`
  - `vl_method_reload` (function, line 239) `static int vl_method_reload(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `manager_varlink_init` (function, line 271) `int manager_varlink_init(Manager *m, int fd)`
- Depends on: `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/stat-util.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-json.h`, `src/network/networkd-link-varlink.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-varlink.h`, `src/network/networkd-manager.h`, `src/shared/bus-polkit.h`, `src/shared/varlink-io.systemd.Network.Link.h`, `src/shared/varlink-io.systemd.Network.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-manager-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 6) `int manager_varlink_init(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`

## src/network/networkd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_prepare_for_sleep` (function, line 64) `static int match_prepare_for_sleep(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `on_connected` (function, line 88) `static int on_connected(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_connect_bus` (function, line 106) `static int manager_connect_bus(Manager *m)`
  - `manager_process_uevent` (function, line 157) `static int manager_process_uevent(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_connect_udev` (function, line 181) `static int manager_connect_udev(Manager *m)`
  - `manager_listen_fds` (function, line 216) `static int manager_listen_fds(Manager *m, int *ret_rtnl_fd, int *ret_varlink_fd, int *ret_varlink...`
  - `manager_connect_genl` (function, line 279) `static int manager_connect_genl(Manager *m)`
  - `manager_connect_nfnl` (function, line 310) `static int manager_connect_nfnl(Manager *m)`
  - `manager_setup_rtnl_filter` (function, line 332) `static int manager_setup_rtnl_filter(Manager *manager)`
  - `manager_connect_rtnl` (function, line 366) `static int manager_connect_rtnl(Manager *m, int fd)`
  - `manager_post_handler` (function, line 462) `static int manager_post_handler(sd_event_source *s, void *userdata)`
  - `manager_stop` (function, line 496) `static int manager_stop(Manager *manager, ManagerState state)`
  - `signal_terminate_callback` (function, line 525) `static int signal_terminate_callback(sd_event_source *s, const struct signalfd_siginfo *si, void ...`
  - `signal_restart_callback` (function, line 529) `static int signal_restart_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `signal_reload_callback` (function, line 533) `static int signal_reload_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *us...`
  - `manager_set_keep_configuration` (function, line 541) `static int manager_set_keep_configuration(Manager *m)`
  - `manager_setup` (function, line 567) `int manager_setup(Manager *m)`
  - `persistent_storage_open` (function, line 654) `static int persistent_storage_open(void)`
  - `manager_new` (function, line 677) `int manager_new(Manager **ret, bool test_mode)`
  - `manager_free` (function, line 714) `Manager* manager_free(Manager *m)`
  - `manager_start` (function, line 791) `int manager_start(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 821) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 839) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `manager_load_config` (function, line 849) `int manager_load_config(Manager *m)`
  - `manager_enumerate_internal` (function, line 876) `int manager_enumerate_internal(
                Manager *m,
                sd_netlink *nl,
     ...`
  - `manager_enumerate_links` (function, line 906) `static int manager_enumerate_links(Manager *m)`
  - `manager_enumerate_qdisc` (function, line 934) `static int manager_enumerate_qdisc(Manager *m)`
  - `manager_enumerate_tclass` (function, line 948) `static int manager_enumerate_tclass(Manager *m)`
  - `manager_enumerate_addresses` (function, line 963) `static int manager_enumerate_addresses(Manager *m)`
  - `manager_enumerate_neighbors` (function, line 977) `static int manager_enumerate_neighbors(Manager *m)`
  - `manager_enumerate_routes` (function, line 991) `static int manager_enumerate_routes(Manager *m)`
  - `manager_enumerate_rules` (function, line 1008) `static int manager_enumerate_rules(Manager *m)`
  - `manager_enumerate_nexthop` (function, line 1025) `static int manager_enumerate_nexthop(Manager *m)`
  - `manager_enumerate_nl80211_wiphy` (function, line 1042) `static int manager_enumerate_nl80211_wiphy(Manager *m)`
  - `manager_enumerate_nl80211_config` (function, line 1056) `static int manager_enumerate_nl80211_config(Manager *m)`
  - `manager_enumerate_nl80211_mlme` (function, line 1070) `static int manager_enumerate_nl80211_mlme(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1077) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `manager_enumerate` (function, line 1099) `int manager_enumerate(Manager *m)`
  - `set_hostname_handler` (function, line 1168) `static int set_hostname_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_set_hostname` (function, line 1183) `int manager_set_hostname(Manager *m, const char *hostname)`
  - `set_timezone_handler` (function, line 1213) `static int set_timezone_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_set_timezone` (function, line 1228) `int manager_set_timezone(Manager *m, const char *tz)`
  - `manager_reload` (function, line 1260) `int manager_reload(Manager *m, sd_bus_message *message, sd_varlink *varlink)`
  - `RCVBUF_SIZE` (macro, line 62) `#define RCVBUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/filter.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/tuntap.h`, `src/network/networkd-address-label.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager-varlink.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-serialize.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-state-file.h`, `src/network/networkd-varlink-metrics.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wiphy.h`, `src/network/networkd-wwan-bus.h`, `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/mount-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-resolve.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 16)
  - `ManagerState` (enum, line 7)
  - `manager_get_sysctl_shadow` (function, line 156) `static inline Hashmap** manager_get_sysctl_shadow(Manager *manager)`
  - `manager_new` (function, line 136) `int manager_new(Manager **ret, bool test_mode);`
  - `manager_free` (function, line 137) `Manager* manager_free(Manager *m);`
  - `manager_setup` (function, line 139) `int manager_setup(Manager *m);`
  - `manager_start` (function, line 140) `int manager_start(Manager *m);`
  - `manager_load_config` (function, line 142) `int manager_load_config(Manager *m);`
  - `manager_enumerate_internal` (function, line 144) `int manager_enumerate_internal( Manager *m, sd_netlink *nl, sd_netlink_message *req, int (*process)(sd_netlink *, sd_netlink_message *, Manager *));`
  - `manager_enumerate` (function, line 149) `int manager_enumerate(Manager *m);`
  - `manager_set_hostname` (function, line 151) `int manager_set_hostname(Manager *m, const char *hostname);`
  - `manager_set_timezone` (function, line 152) `int manager_set_timezone(Manager *m, const char *tz);`
  - `manager_reload` (function, line 154) `int manager_reload(Manager *m, sd_bus_message *message, sd_varlink *varlink);`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-network.h`
- Imported by: `src/network/fuzz-netdev-parser.c`, `src/network/fuzz-network-parser.c`, `src/network/netdev/batadv.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-conf.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-network-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-speed-meter.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/networkd.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`, `src/network/test-network.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-ndisc.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_dnssl_domain` (function, line 49) `char* ndisc_dnssl_domain(const NDiscDNSSL *n)`
  - `link_ndisc_enabled` (function, line 53) `bool link_ndisc_enabled(Link *link)`
  - `network_adjust_ndisc` (function, line 91) `void network_adjust_ndisc(Network *network)`
  - `ndisc_address_ready_callback` (function, line 113) `static int ndisc_address_ready_callback(Address *address)`
  - `ndisc_check_ready` (function, line 126) `static int ndisc_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 137) `SET_FOREACH(address, link->addresses)`
  - `ndisc_remove_unused_nexthop` (function, line 165) `static int ndisc_remove_unused_nexthop(Link *link, NextHop *nexthop)`
  - `ORDERED_SET_FOREACH` (function, line 185) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `ndisc_remove_unused_nexthop_by_id` (function, line 201) `static int ndisc_remove_unused_nexthop_by_id(Link *link, uint32_t id)`
  - `ndisc_remove_unused_nexthops` (function, line 215) `static int ndisc_remove_unused_nexthops(Link *link)`
  - `ndisc_generate_nexthop_id` (function, line 230) `static uint32_t ndisc_generate_nexthop_id(const NextHop *nexthop, Link *link, sd_id128_t app_id, ...`
  - `ndisc_nexthop_equal` (function, line 247) `static bool ndisc_nexthop_equal(const NextHop *a, const NextHop *b)`
  - `ndisc_take_nexthop_id` (function, line 265) `static bool ndisc_take_nexthop_id(NextHop *nexthop, const NextHop *existing, Manager *manager)`
  - `ndisc_nexthop_find_id` (function, line 280) `static int ndisc_nexthop_find_id(NextHop *nexthop, Link *link)`
  - `ORDERED_SET_FOREACH` (function, line 306) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `ndisc_nexthop_new` (function, line 317) `static int ndisc_nexthop_new(const Route *route, Link *link, NextHop **ret)`
  - `ndisc_nexthop_acquire_id` (function, line 344) `static int ndisc_nexthop_acquire_id(NextHop *nexthop, Link *link)`
  - `ndisc_nexthop_handler` (function, line 381) `static int ndisc_nexthop_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `ndisc_request_nexthop` (function, line 398) `static int ndisc_request_nexthop(NextHop *nexthop, Link *link)`
  - `ndisc_set_route_nexthop` (function, line 420) `static int ndisc_set_route_nexthop(Route *route, Link *link, bool request)`
  - `ndisc_route_handler` (function, line 452) `static int ndisc_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link,...`
  - `ndisc_set_route_priority` (function, line 470) `static void ndisc_set_route_priority(Link *link, Route *route)`
  - `ndisc_request_route` (function, line 492) `static int ndisc_request_route(Route *route, Link *link)`
  - `FOREACH_ARGUMENT` (function, line 509) `FOREACH_ARGUMENT(pref, SD_NDISC_PREFERENCE_LOW, SD_NDISC_PREFERENCE_MEDIUM, SD_NDISC_PREFERENCE_H...`
  - `ndisc_route_prepare` (function, line 582) `static void ndisc_route_prepare(Route *route, Link *link)`
  - `ndisc_router_route_prepare` (function, line 592) `static int ndisc_router_route_prepare(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_request_router_route` (function, line 605) `static int ndisc_request_router_route(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_remove_route` (function, line 619) `static int ndisc_remove_route(Route *route, Link *link)`
  - `FOREACH_ARGUMENT` (function, line 631) `FOREACH_ARGUMENT(pref, SD_NDISC_PREFERENCE_LOW, SD_NDISC_PREFERENCE_MEDIUM, SD_NDISC_PREFERENCE_H...`
  - `ndisc_remove_router_route` (function, line 669) `static int ndisc_remove_router_route(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_address_handler` (function, line 683) `static int ndisc_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `ndisc_request_address` (function, line 700) `static int ndisc_request_address(Address *address, Link *link)`
  - `ndisc_reconfigure_address` (function, line 744) `int ndisc_reconfigure_address(Address *address, Link *link)`
  - `ndisc_redirect_route_new` (function, line 766) `static int ndisc_redirect_route_new(sd_ndisc_redirect *rd, Route **ret)`
  - `ndisc_remove_redirect_route` (function, line 803) `static int ndisc_remove_redirect_route(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_redirect_hash_func` (function, line 819) `static void ndisc_redirect_hash_func(const sd_ndisc_redirect *x, struct siphash *state)`
  - `ndisc_redirect_compare_func` (function, line 830) `static int ndisc_redirect_compare_func(const sd_ndisc_redirect *x, const sd_ndisc_redirect *y)`
  - `ndisc_redirect_equal` (function, line 849) `static int ndisc_redirect_equal(sd_ndisc_redirect *x, sd_ndisc_redirect *y)`
  - `ndisc_redirect_drop_conflict` (function, line 878) `static int ndisc_redirect_drop_conflict(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_redirect_verify_sender` (function, line 896) `static int ndisc_redirect_verify_sender(Link *link, sd_ndisc_redirect *rd)`
  - `HASHMAP_FOREACH` (function, line 951) `HASHMAP_FOREACH(rt, link->ndisc_routers_by_sender)`
  - `ndisc_redirect_handler` (function, line 967) `static int ndisc_redirect_handler(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_drop_redirect` (function, line 1021) `static int ndisc_drop_redirect(Link *link, const struct in6_addr *router)`
  - `SET_FOREACH` (function, line 1027) `SET_FOREACH(rd, link->ndisc_redirects)`
  - `ndisc_update_redirect_sender` (function, line 1046) `static int ndisc_update_redirect_sender(Link *link, const struct in6_addr *original_address, cons...`
  - `SET_FOREACH` (function, line 1054) `SET_FOREACH(rd, link->ndisc_redirects)`
  - `ndisc_router_drop_default` (function, line 1072) `static int ndisc_router_drop_default(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH` (function, line 1098) `HASHMAP_FOREACH(route_gw, link->network->routes_by_section)`
  - `ndisc_router_process_default` (function, line 1120) `static int ndisc_router_process_default(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH` (function, line 1172) `HASHMAP_FOREACH(route_gw, link->network->routes_by_section)`
  - `ndisc_update_router_address` (function, line 1205) `static int ndisc_update_router_address(Link *link, const struct in6_addr *original_address, const...`
  - `ndisc_drop_router_one` (function, line 1234) `static int ndisc_drop_router_one(Link *link, sd_ndisc_router *rt, usec_t timestamp_usec)`
  - `ndisc_drop_routers` (function, line 1256) `static int ndisc_drop_routers(Link *link, const struct in6_addr *router, usec_t timestamp_usec)`
  - `ndisc_remember_router` (function, line 1276) `static int ndisc_remember_router(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_reachable_time` (function, line 1298) `static int ndisc_router_process_reachable_time(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_retransmission_time` (function, line 1332) `static int ndisc_router_process_retransmission_time(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_hop_limit` (function, line 1366) `static int ndisc_router_process_hop_limit(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_mtu` (function, line 1402) `static int ndisc_router_process_mtu(Link *link, sd_ndisc_router *rt)`
  - `ndisc_address_set_lifetime` (function, line 1426) `static int ndisc_address_set_lifetime(Address *address, Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_autonomous_prefix` (function, line 1485) `static int ndisc_router_process_autonomous_prefix(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH_KEY` (function, line 1538) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `ndisc_router_process_onlink_prefix` (function, line 1566) `static int ndisc_router_process_onlink_prefix(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_prefix` (function, line 1628) `static int ndisc_router_process_prefix(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_router_process_route` (function, line 1690) `static int ndisc_router_process_route(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_rdnss_hash_func` (function, line 1769) `static void ndisc_rdnss_hash_func(const NDiscRDNSS *x, struct siphash *state)`
  - `ndisc_rdnss_compare_func` (function, line 1773) `static int ndisc_rdnss_compare_func(const NDiscRDNSS *a, const NDiscRDNSS *b)`
  - `ndisc_router_process_rdnss` (function, line 1784) `static int ndisc_router_process_rdnss(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_dnssl_hash_func` (function, line 1864) `static void ndisc_dnssl_hash_func(const NDiscDNSSL *x, struct siphash *state)`
  - `ndisc_dnssl_compare_func` (function, line 1868) `static int ndisc_dnssl_compare_func(const NDiscDNSSL *a, const NDiscDNSSL *b)`
  - `ndisc_router_process_dnssl` (function, line 1879) `static int ndisc_router_process_dnssl(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `STRV_FOREACH` (function, line 1908) `STRV_FOREACH(j, l)`
  - `ndisc_captive_portal_free` (function, line 1956) `static NDiscCaptivePortal* ndisc_captive_portal_free(NDiscCaptivePortal *x)`
  - `ndisc_captive_portal_hash_func` (function, line 1966) `static void ndisc_captive_portal_hash_func(const NDiscCaptivePortal *x, struct siphash *state)`
  - `ndisc_captive_portal_compare_func` (function, line 1971) `static int ndisc_captive_portal_compare_func(const NDiscCaptivePortal *a, const NDiscCaptivePorta...`
  - `ndisc_router_process_captive_portal` (function, line 1984) `static int ndisc_router_process_captive_portal(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_captive_portal_free` (function, line 2024) `ndisc_captive_portal_free(set_remove(link->ndisc_captive_portals,
                               ...`
  - `ndisc_pref64_hash_func` (function, line 2075) `static void ndisc_pref64_hash_func(const NDiscPREF64 *x, struct siphash *state)`
  - `ndisc_pref64_compare_func` (function, line 2082) `static int ndisc_pref64_compare_func(const NDiscPREF64 *a, const NDiscPREF64 *b)`
  - `ndisc_router_process_pref64` (function, line 2102) `static int ndisc_router_process_pref64(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `free` (function, line 2137) `free(set_remove(link->ndisc_pref64,
                                &(NDiscPREF64)`
  - `ndisc_dnr_free` (function, line 2183) `static NDiscDNR* ndisc_dnr_free(NDiscDNR *x)`
  - `ndisc_dnr_compare_func` (function, line 2193) `static int ndisc_dnr_compare_func(const NDiscDNR *a, const NDiscDNR *b)`
  - `ndisc_dnr_hash_func` (function, line 2204) `static void ndisc_dnr_hash_func(const NDiscDNR *x, struct siphash *state)`
  - `sd_dns_resolver_copy` (function, line 2217) `static int sd_dns_resolver_copy(const sd_dns_resolver *a, sd_dns_resolver *b)`
  - `ndisc_router_process_encrypted_dns` (function, line 2254) `static int ndisc_router_process_encrypted_dns(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_router_process_options` (function, line 2332) `static int ndisc_router_process_options(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_drop_outdated` (function, line 2392) `static int ndisc_drop_outdated(Link *link, const struct in6_addr *router, usec_t timestamp_usec)`
  - `SET_FOREACH` (function, line 2416) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2439) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 2454) `SET_FOREACH(rdnss, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 2465) `SET_FOREACH(dnssl, link->ndisc_dnssl)`
  - `SET_FOREACH` (function, line 2476) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `SET_FOREACH` (function, line 2487) `SET_FOREACH(p64, link->ndisc_pref64)`
  - `SET_FOREACH` (function, line 2499) `SET_FOREACH(dnr, link->ndisc_dnr)`
  - `ndisc_expire_handler` (function, line 2517) `static int ndisc_expire_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ndisc_setup_expire` (function, line 2530) `static int ndisc_setup_expire(Link *link)`
  - `HASHMAP_FOREACH` (function, line 2545) `HASHMAP_FOREACH(rt, link->ndisc_routers_by_sender)`
  - `SET_FOREACH` (function, line 2554) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2567) `SET_FOREACH(address, link->addresses)`
  - `ndisc_start_dhcp6_client` (function, line 2603) `static int ndisc_start_dhcp6_client(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_handler` (function, line 2646) `static int ndisc_router_handler(Link *link, sd_ndisc_router *rt)`
  - `ndisc_neighbor_handle_non_router_message` (function, line 2739) `static int ndisc_neighbor_handle_non_router_message(Link *link, sd_ndisc_neighbor *na)`
  - `ndisc_neighbor_handle_router_message` (function, line 2766) `static int ndisc_neighbor_handle_router_message(Link *link, sd_ndisc_neighbor *na)`
  - `SET_FOREACH` (function, line 2801) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2815) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 2826) `SET_FOREACH(rdnss, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 2834) `SET_FOREACH(dnssl, link->ndisc_dnssl)`
  - `SET_FOREACH` (function, line 2842) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `SET_FOREACH` (function, line 2850) `SET_FOREACH(p64, link->ndisc_pref64)`
  - `SET_FOREACH` (function, line 2858) `SET_FOREACH(dnr, link->ndisc_dnr)`
  - `ndisc_neighbor_handler` (function, line 2868) `static int ndisc_neighbor_handler(Link *link, sd_ndisc_neighbor *na)`
  - `ndisc_handler` (function, line 2887) `static void ndisc_handler(sd_ndisc *nd, sd_ndisc_event_t event, void *message, void *userdata)`
  - `ndisc_configure` (function, line 2934) `static int ndisc_configure(Link *link)`
  - `ndisc_start` (function, line 2970) `int ndisc_start(Link *link)`
  - `ndisc_process_request` (function, line 2997) `static int ndisc_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_ndisc` (function, line 3018) `int link_request_ndisc(Link *link)`
  - `link_drop_ndisc_config` (function, line 3037) `int link_drop_ndisc_config(Link *link, Network *network)`
  - `SET_FOREACH` (function, line 3094) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 3118) `SET_FOREACH(address, link->addresses)`
  - `ndisc_stop` (function, line 3134) `int ndisc_stop(Link *link)`
  - `ndisc_flush` (function, line 3142) `void ndisc_flush(Link *link)`
  - `authenticated` (function, line 1466) `* obtained has been authenticated (e.g., via Secure Neighbor Discovery [RFC3971]). If the Router * Advertisement was authenticated, the valid lifetime of the corresponding address should be set * to t`
  - `NDISC_DNSSL_MAX` (macro, line 37) `#define NDISC_DNSSL_MAX`
  - `NDISC_RDNSS_MAX` (macro, line 38) `#define NDISC_RDNSS_MAX`
  - `NDISC_ENCRYPTED_DNS_MAX` (macro, line 39) `#define NDISC_ENCRYPTED_DNS_MAX`
  - `NDISC_CAPTIVE_PORTAL_MAX` (macro, line 42) `#define NDISC_CAPTIVE_PORTAL_MAX`
  - `NDISC_PREF64_MAX` (macro, line 45) `#define NDISC_PREF64_MAX`
  - `NDISC_NEXTHOP_APP_ID` (macro, line 228) `#define NDISC_NEXTHOP_APP_ID`
- Depends on: `src/basic/errno-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd/sd-event/event-util.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-route.h`, `src/network/networkd-state-file.h`, `src/network/networkd-sysctl.h`, `src/shared/conf-parser.h`, `src/systemd/sd-ndisc.h`

## src/network/networkd-ndisc.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NDiscRDNSS` (struct, line 17)
  - `NDiscDNSSL` (struct, line 25)
  - `NDiscCaptivePortal` (struct, line 33)
  - `NDiscPREF64` (struct, line 41)
  - `NDiscDNR` (struct, line 50)
  - `IPv6AcceptRAStartDHCP6Client` (enum, line 9)
  - `router` (type_alias, line 16) `typedef struct NDiscRDNSS { struct in6_addr router;`
  - `router` (type_alias, line 24) `typedef struct NDiscDNSSL { struct in6_addr router;`
  - `router` (type_alias, line 32) `typedef struct NDiscCaptivePortal { struct in6_addr router;`
  - `router` (type_alias, line 40) `typedef struct NDiscPREF64 { struct in6_addr router;`
  - `router` (type_alias, line 49) `typedef struct NDiscDNR { struct in6_addr router;`
  - `ndisc_dnssl_domain` (function, line 56) `char* ndisc_dnssl_domain(const NDiscDNSSL *n);`
  - `link_ndisc_enabled` (function, line 58) `bool link_ndisc_enabled(Link *link);`
  - `network_adjust_ndisc` (function, line 60) `void network_adjust_ndisc(Network *network);`
  - `ndisc_start` (function, line 62) `int ndisc_start(Link *link);`
  - `ndisc_stop` (function, line 63) `int ndisc_stop(Link *link);`
  - `ndisc_flush` (function, line 64) `void ndisc_flush(Link *link);`
  - `link_request_ndisc` (function, line 66) `int link_request_ndisc(Link *link);`
  - `link_drop_ndisc_config` (function, line 67) `int link_drop_ndisc_config(Link *link, Network *network);`
  - `ndisc_reconfigure_address` (function, line 68) `int ndisc_reconfigure_address(Address *address, Link *link);`
- Depends on: `src/include/override/netinet/in.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-network.h`, `src/network/networkd-sysctl.c`, `src/network/networkd-wwan.c`

## src/network/networkd-neighbor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `neighbor_detach_impl` (function, line 21) `static Neighbor* neighbor_detach_impl(Neighbor *neighbor)`
  - `neighbor_detach` (function, line 41) `static void neighbor_detach(Neighbor *neighbor)`
  - `neighbor_free` (function, line 45) `static Neighbor* neighbor_free(Neighbor *neighbor)`
  - `neighbor_new` (function, line 82) `static int neighbor_new(Neighbor **ret)`
  - `neighbor_new_static` (function, line 99) `static int neighbor_new_static(Network *network, const char *filename, unsigned section_line, Nei...`
  - `neighbor_dup` (function, line 135) `static int neighbor_dup(const Neighbor *neighbor, Neighbor **ret)`
  - `neighbor_hash_func` (function, line 155) `static void neighbor_hash_func(const Neighbor *neighbor, struct siphash *state)`
  - `neighbor_compare_func` (function, line 169) `static int neighbor_compare_func(const Neighbor *a, const Neighbor *b)`
  - `neighbor_get_request` (function, line 183) `static int neighbor_get_request(Link *link, const Neighbor *neighbor, Request **ret)`
  - `neighbor_get` (function, line 207) `int neighbor_get(Link *link, const Neighbor *in, Neighbor **ret)`
  - `neighbor_attach` (function, line 222) `static int neighbor_attach(Link *link, Neighbor *neighbor)`
  - `log_neighbor_debug` (function, line 240) `static void log_neighbor_debug(const Neighbor *neighbor, const char *str, const Link *link)`
  - `neighbor_forget` (function, line 258) `static void neighbor_forget(Link *link, Neighbor *neighbor, const char *msg)`
  - `neighbor_configure` (function, line 275) `static int neighbor_configure(Neighbor *neighbor, Link *link, Request *req)`
  - `neighbor_process_request` (function, line 308) `static int neighbor_process_request(Request *req, Link *link, Neighbor *neighbor)`
  - `static_neighbor_configure_handler` (function, line 330) `static int static_neighbor_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *re...`
  - `link_request_neighbor` (function, line 352) `static int link_request_neighbor(Link *link, const Neighbor *neighbor)`
  - `link_request_static_neighbors` (function, line 403) `int link_request_static_neighbors(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 413) `ORDERED_HASHMAP_FOREACH(neighbor, link->network->neighbors_by_section)`
  - `neighbor_remove_handler` (function, line 430) `static int neighbor_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `neighbor_remove` (function, line 456) `int neighbor_remove(Neighbor *neighbor, Link *link)`
  - `link_drop_unmanaged_neighbors` (function, line 487) `int link_drop_unmanaged_neighbors(Link *link)`
  - `SET_FOREACH` (function, line 495) `SET_FOREACH(neighbor, link->neighbors)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 507) `ORDERED_HASHMAP_FOREACH(neighbor, link->network->neighbors_by_section)`
  - `SET_FOREACH` (function, line 515) `SET_FOREACH(neighbor, link->neighbors)`
  - `link_drop_static_neighbors` (function, line 525) `int link_drop_static_neighbors(Link *link)`
  - `SET_FOREACH` (function, line 531) `SET_FOREACH(neighbor, link->neighbors)`
  - `manager_rtnl_process_neighbor` (function, line 546) `int manager_rtnl_process_neighbor(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `neighbor_section_verify` (function, line 677) `static int neighbor_section_verify(Neighbor *neighbor)`
  - `network_drop_invalid_neighbors` (function, line 701) `int network_drop_invalid_neighbors(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 708) `ORDERED_HASHMAP_FOREACH(neighbor, network->neighbors_by_section)`
  - `config_parse_neighbor_section` (function, line 747) `int config_parse_neighbor_section(
                const char *unit,
                const char *...`
  - `neigh_lookup` (function, line 165) `* See neigh_lookup() in the kernel. */ in_addr_hash_func(&neighbor->dst_addr.address, neighbor->dst_addr.family, state);`
  - `log_neighbor_section` (macro, line 667) `#define log_neighbor_section(neighbor, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-neighbor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Neighbor` (struct, line 9)
  - `NeighborConfParserType` (enum, line 38)
  - `neighbor_get` (function, line 24) `int neighbor_get(Link *link, const Neighbor *in, Neighbor **ret);`
  - `neighbor_remove` (function, line 25) `int neighbor_remove(Neighbor *neighbor, Link *link);`
  - `network_drop_invalid_neighbors` (function, line 27) `int network_drop_invalid_neighbors(Network *network);`
  - `link_drop_static_neighbors` (function, line 29) `int link_drop_static_neighbors(Link *link);`
  - `link_drop_unmanaged_neighbors` (function, line 30) `int link_drop_unmanaged_neighbors(Link *link);`
  - `link_request_static_neighbors` (function, line 32) `int link_request_static_neighbors(Link *link);`
  - `manager_rtnl_process_neighbor` (function, line 34) `int manager_rtnl_process_neighbor(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`

## src/network/networkd-netlabel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlabel_handler` (function, line 12) `static int netlabel_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `netlabel_command` (function, line 30) `static int netlabel_command(uint16_t command, const char *label, const Address *address)`
  - `address_add_netlabel` (function, line 100) `void address_add_netlabel(const Address *address)`
  - `address_del_netlabel` (function, line 117) `void address_del_netlabel(const Address *address)`
- Depends on: `src/basic/missing-network.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-netlabel.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-netlabel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `address_add_netlabel` (function, line 6) `void address_add_netlabel(const Address *address);`
  - `address_del_netlabel` (function, line 7) `void address_del_netlabel(const Address *address);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-netlabel.c`

## src/network/networkd-network-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_hw_addrs` (function, line 13) `static int property_get_hw_addrs(
                sd_bus *bus,
                const char *path,
...`
  - `SET_FOREACH` (function, line 36) `SET_FOREACH(p, s)`
  - `network_bus_path` (function, line 59) `static char *network_bus_path(Network *network)`
  - `network_node_enumerator` (function, line 73) `int network_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 83) `ORDERED_HASHMAP_FOREACH(network, m->networks)`
  - `network_object_find` (function, line 100) `int network_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/network/networkd-manager.h`, `src/network/networkd-network-bus.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-network-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_node_enumerator` (function, line 8) `int network_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `network_object_find` (function, line 9) `int network_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `network_object` (variable, line 6) `extern const BusObjectImplementation network_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-bus.c`, `src/network/networkd-network-bus.c`

## src/network/networkd-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_resolve_netdev_one` (function, line 52) `static int network_resolve_netdev_one(Network *network, const char *name, NetDevKind kind, NetDev...`
  - `network_resolve_stacked_netdevs` (function, line 101) `static int network_resolve_stacked_netdevs(Network *network)`
  - `HASHMAP_FOREACH_KEY` (function, line 107) `HASHMAP_FOREACH_KEY(kind, name, network->stacked_netdev_names)`
  - `network_verify` (function, line 126) `int network_verify(Network *network)`
  - `HASHMAP_FOREACH` (function, line 206) `HASHMAP_FOREACH(netdev, network->stacked_netdevs)`
  - `network_load_one` (function, line 323) `int network_load_one(Manager *manager, OrderedHashmap **networks, const char *filename)`
  - `network_load` (function, line 618) `int network_load(Manager *manager, OrderedHashmap **ret)`
  - `network_netdev_equal` (function, line 637) `static bool network_netdev_equal(Network *a, Network *b)`
  - `network_reload` (function, line 659) `int network_reload(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 670) `ORDERED_HASHMAP_FOREACH(n, new_networks)`
  - `manager_build_dhcp_pd_subnet_ids` (function, line 709) `int manager_build_dhcp_pd_subnet_ids(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 717) `ORDERED_HASHMAP_FOREACH(n, manager->networks)`
  - `network_free` (function, line 735) `static Network *network_free(Network *network)`
  - `network_get_by_name` (function, line 868) `int network_get_by_name(Manager *manager, const char *name, Network **ret)`
  - `network_has_static_ipv6_configurations` (function, line 884) `bool network_has_static_ipv6_configurations(Network *network)`
  - `config_parse_stacked_netdev` (function, line 928) `int config_parse_stacked_netdev(
                const char *unit,
                const char *fi...`
  - `config_parse_required_for_online` (function, line 985) `int config_parse_required_for_online(
                const char *unit,
                const cha...`
  - `config_parse_link_group` (function, line 1029) `int config_parse_link_group(
                const char *unit,
                const char *filena...`
  - `config_parse_ignore_carrier_loss` (function, line 1071) `int config_parse_ignore_carrier_loss(
                const char *unit,
                const cha...`
  - `config_parse_keep_configuration` (function, line 1115) `int config_parse_keep_configuration(
                const char *unit,
                const char...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/in-addr-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/netdev/macvlan.h`, `src/network/networkd-address-label.h`, `src/network/networkd-address.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-ipv6-proxy-ndp.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-radv.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/condition.h`, `src/shared/conf-parser.h`, `src/shared/net-condition.h`, `src/shared/netif-sriov.h`

## src/network/networkd-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetworkDHCPServerEmitAddress` (struct, line 49)
  - `Network` (struct, line 55)
  - `KeepConfiguration` (enum, line 27)
  - `ActivationPolicy` (enum, line 38)
  - `emit` (type_alias, line 48) `typedef struct NetworkDHCPServerEmitAddress { bool emit;`
  - `network_load` (function, line 436) `int network_load(Manager *manager, OrderedHashmap **ret);`
  - `network_reload` (function, line 437) `int network_reload(Manager *manager);`
  - `network_load_one` (function, line 438) `int network_load_one(Manager *manager, OrderedHashmap **networks, const char *filename);`
  - `network_verify` (function, line 439) `int network_verify(Network *network);`
  - `manager_build_dhcp_pd_subnet_ids` (function, line 441) `int manager_build_dhcp_pd_subnet_ids(Manager *manager);`
  - `network_get_by_name` (function, line 443) `int network_get_by_name(Manager *manager, const char *name, Network **ret);`
  - `network_apply_anonymize_if_set` (function, line 444) `void network_apply_anonymize_if_set(Network *network);`
  - `network_has_static_ipv6_configurations` (function, line 446) `bool network_has_static_ipv6_configurations(Network *network);`
  - `network_network_gperf_lookup` (function, line 457) `const struct ConfigPerfItem* network_network_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/network/netdev/bridge.h`, `src/network/netdev/ipoib.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-dns.h`, `src/network/networkd-forward.h`, `src/network/networkd-ipv6ll.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-radv.h`, `src/network/networkd-sysctl.h`, `src/network/networkd-wwan-bus.h`, `src/shared/firewall-util.h`, `src/shared/net-condition.h`, `src/shared/resolve-util.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-lldp-tx.h`
- Imported by: `src/network/netdev/ipoib.c`, `src/network/netdev/macvlan.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/tc/qdisc.c`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-nexthop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nexthop_detach_from_group_members` (function, line 29) `static void nexthop_detach_from_group_members(NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 35) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_attach_to_group_members` (function, line 45) `static void nexthop_attach_to_group_members(NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 53) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_detach_impl` (function, line 71) `static NextHop* nexthop_detach_impl(NextHop *nexthop)`
  - `nexthop_detach` (function, line 95) `static void nexthop_detach(NextHop *nexthop)`
  - `nexthop_free` (function, line 99) `static NextHop* nexthop_free(NextHop *nexthop)`
  - `nexthop_new` (function, line 131) `int nexthop_new(NextHop **ret)`
  - `nexthop_new_static` (function, line 148) `static int nexthop_new_static(Network *network, const char *filename, unsigned section_line, Next...`
  - `nexthop_hash_func` (function, line 185) `static void nexthop_hash_func(const NextHop *nexthop, struct siphash *state)`
  - `nexthop_compare_func` (function, line 192) `static int nexthop_compare_func(const NextHop *a, const NextHop *b)`
  - `nexthop_compare_full` (function, line 199) `static int nexthop_compare_full(const NextHop *a, const NextHop *b)`
  - `HASHMAP_FOREACH` (function, line 222) `HASHMAP_FOREACH(ga, a->group)`
  - `nexthop_dup` (function, line 252) `static int nexthop_dup(const NextHop *src, NextHop **ret)`
  - `HASHMAP_FOREACH` (function, line 273) `HASHMAP_FOREACH(nhg, src->group)`
  - `nexthop_bound_to_link` (function, line 291) `static bool nexthop_bound_to_link(const NextHop *nexthop)`
  - `nexthop_get_by_id` (function, line 296) `int nexthop_get_by_id(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_get` (function, line 313) `static int nexthop_get(Link *link, const NextHop *in, NextHop **ret)`
  - `HASHMAP_FOREACH` (function, line 330) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `nexthop_get_request_by_id` (function, line 349) `int nexthop_get_request_by_id(Manager *manager, uint32_t id, Request **ret)`
  - `nexthop_get_request` (function, line 373) `static int nexthop_get_request(Link *link, const NextHop *in, Request **ret)`
  - `ORDERED_SET_FOREACH` (function, line 390) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `nexthop_add_new` (function, line 413) `static int nexthop_add_new(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_acquire_id` (function, line 440) `static int nexthop_acquire_id(Manager *manager, NextHop *nexthop)`
  - `nexthop_to_string` (function, line 468) `static int nexthop_to_string(const NextHop *nexthop, Manager *manager, char **ret)`
  - `log_nexthop_debug` (function, line 490) `void log_nexthop_debug(const NextHop *nexthop, const char *str, Manager *manager)`
  - `nexthop_forget_dependents` (function, line 509) `static void nexthop_forget_dependents(NextHop *nexthop, Manager *manager)`
  - `nexthop_forget` (function, line 533) `static void nexthop_forget(Manager *manager, NextHop *nexthop, const char *msg)`
  - `nexthop_remove_handler` (function, line 551) `static int nexthop_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `nexthop_remove` (function, line 573) `int nexthop_remove(NextHop *nexthop, Manager *manager)`
  - `nexthop_remove_and_cancel` (function, line 606) `int nexthop_remove_and_cancel(NextHop *nexthop, Manager *manager)`
  - `nexthop_configure` (function, line 633) `static int nexthop_configure(NextHop *nexthop, Link *link, Request *req)`
  - `nexthop_configure_handler_internal` (function, line 697) `int nexthop_configure_handler_internal(sd_netlink_message *m, Link *link, NextHop *nexthop)`
  - `static_nexthop_handler` (function, line 717) `static int static_nexthop_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `nexthop_is_ready` (function, line 735) `int nexthop_is_ready(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_is_ready_to_configure` (function, line 764) `static bool nexthop_is_ready_to_configure(Link *link, const NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 795) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_process_request` (function, line 804) `static int nexthop_process_request(Request *req, Link *link, NextHop *nexthop)`
  - `link_request_nexthop` (function, line 827) `int link_request_nexthop(
                Link *link,
                const NextHop *nexthop,
   ...`
  - `link_request_static_nexthops` (function, line 886) `int link_request_static_nexthops(Link *link, bool only_ipv4)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 895) `ORDERED_HASHMAP_FOREACH(nh, link->network->nexthops_by_section)`
  - `nexthop_can_update` (function, line 915) `static bool nexthop_can_update(const NextHop *assigned_nexthop, const NextHop *requested_nexthop)`
  - `link_drop_nexthops` (function, line 940) `int link_drop_nexthops(Link *link, bool only_static)`
  - `HASHMAP_FOREACH` (function, line 949) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 969) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 976) `ORDERED_HASHMAP_FOREACH(nexthop, other->network->nexthops_by_section)`
  - `HASHMAP_FOREACH` (function, line 991) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `link_forget_nexthops` (function, line 1001) `void link_forget_nexthops(Link *link)`
  - `HASHMAP_FOREACH` (function, line 1011) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 1021) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 1027) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_update_group` (function, line 1042) `static int nexthop_update_group(NextHop *nexthop, sd_netlink_message *message)`
  - `manager_rtnl_process_nexthop` (function, line 1099) `int manager_rtnl_process_nexthop(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `log_nexthop_debug` (function, line 1144) `else
                        log_nexthop_debug(&(const NextHop)`
  - `log_nexthop_debug` (function, line 1156) `log_nexthop_debug(&(const NextHop)`
  - `nexthop_section_verify` (function, line 1241) `static int nexthop_section_verify(NextHop *nh)`
  - `network_drop_invalid_nexthops` (function, line 1294) `int network_drop_invalid_nexthops(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1302) `ORDERED_HASHMAP_FOREACH(nh, network->nexthops_by_section)`
  - `manager_build_nexthop_ids` (function, line 1337) `int manager_build_nexthop_ids(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1348) `ORDERED_HASHMAP_FOREACH(network, manager->networks)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1351) `ORDERED_HASHMAP_FOREACH(nh, network->nexthops_by_section)`
  - `config_parse_nexthop_family` (function, line 1364) `static int config_parse_nexthop_family(
                const char *unit,
                const c...`
  - `config_parse_nexthop_group` (function, line 1390) `static int config_parse_nexthop_group(
                const char *unit,
                const ch...`
  - `config_parse_nexthop_section` (function, line 1474) `int config_parse_nexthop_section(
                const char *unit,
                const char *f...`
  - `log_nexthop_section` (macro, line 1231) `#define log_nexthop_section(nexthop, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/override/net/if.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-nexthop.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NextHop` (struct, line 18)
  - `NextHopConfParserType` (enum, line 85)
  - `link_drop_unmanaged_nexthops` (function, line 61) `static inline int link_drop_unmanaged_nexthops(Link *link)`
  - `link_drop_static_nexthops` (function, line 64) `static inline int link_drop_static_nexthops(Link *link)`
  - `log_nexthop_debug` (function, line 48) `void log_nexthop_debug(const NextHop *nexthop, const char *str, Manager *manager);`
  - `nexthop_new` (function, line 50) `int nexthop_new(NextHop **ret);`
  - `nexthop_ref` (function, line 51) `NextHop* nexthop_ref(NextHop *nexthop);`
  - `nexthop_unref` (function, line 52) `NextHop* nexthop_unref(NextHop *nexthop);`
  - `nexthop_remove` (function, line 55) `int nexthop_remove(NextHop *nexthop, Manager *manager);`
  - `nexthop_remove_and_cancel` (function, line 56) `int nexthop_remove_and_cancel(NextHop *nexthop, Manager *manager);`
  - `network_drop_invalid_nexthops` (function, line 58) `int network_drop_invalid_nexthops(Network *network);`
  - `link_drop_nexthops` (function, line 60) `int link_drop_nexthops(Link *link, bool only_static);`
  - `link_forget_nexthops` (function, line 67) `void link_forget_nexthops(Link *link);`
  - `nexthop_configure_handler_internal` (function, line 69) `int nexthop_configure_handler_internal(sd_netlink_message *m, Link *link, NextHop *nexthop);`
  - `link_request_nexthop` (function, line 70) `int link_request_nexthop( Link *link, const NextHop *nexthop, unsigned *message_counter, nexthop_netlink_handler_t netlink_handler);`
  - `link_request_static_nexthops` (function, line 75) `int link_request_static_nexthops(Link *link, bool only_ipv4);`
  - `nexthop_get_by_id` (function, line 77) `int nexthop_get_by_id(Manager *manager, uint32_t id, NextHop **ret);`
  - `nexthop_get_request_by_id` (function, line 78) `int nexthop_get_request_by_id(Manager *manager, uint32_t id, Request **ret);`
  - `nexthop_is_ready` (function, line 79) `int nexthop_is_ready(Manager *manager, uint32_t id, NextHop **ret);`
  - `manager_rtnl_process_nexthop` (function, line 80) `int manager_rtnl_process_nexthop(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `manager_build_nexthop_ids` (function, line 81) `int manager_build_nexthop_ids(Manager *manager);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`

## src/network/networkd-ntp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_use_ntp` (function, line 15) `bool link_get_use_ntp(Link *link, NetworkConfigSource proto)`
  - `config_parse_ntp` (function, line 48) `int config_parse_ntp(
                const char *unit,
                const char *filename,
   ...`
  - `MAX_NTP_SERVERS` (macro, line 13) `#define MAX_NTP_SERVERS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/shared/dns-domain.h`

## src/network/networkd-ntp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_get_use_ntp` (function, line 6) `bool link_get_use_ntp(Link *link, NetworkConfigSource proto);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-ntp.c`, `src/network/networkd-state-file.c`

## src/network/networkd-queue.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `request_detach_impl` (function, line 17) `static Request* request_detach_impl(Request *req)`
  - `request_detach` (function, line 28) `void request_detach(Request *req)`
  - `request_free` (function, line 32) `static Request *request_free(Request *req)`
  - `request_destroy_callback` (function, line 53) `static void request_destroy_callback(Request *req)`
  - `request_hash_func` (function, line 60) `static void request_hash_func(const Request *req, struct siphash *state)`
  - `request_compare_func` (function, line 83) `static int request_compare_func(const struct Request *a, const struct Request *b)`
  - `request_new` (function, line 130) `static int request_new(
                Manager *manager,
                Link *link,
           ...`
  - `netdev_queue_request` (function, line 202) `int netdev_queue_request(
                NetDev *netdev,
                request_process_func_t ...`
  - `link_queue_request_full` (function, line 223) `int link_queue_request_full(
                Link *link,
                RequestType type,
      ...`
  - `manager_queue_request_full` (function, line 242) `int manager_queue_request_full(
                Manager *manager,
                RequestType typ...`
  - `link_requeue_request` (function, line 259) `int link_requeue_request(Link *link, Request *req, void *userdata, Request **ret)`
  - `manager_process_requests` (function, line 276) `int manager_process_requests(Manager *manager)`
  - `ORDERED_SET_FOREACH` (function, line 288) `ORDERED_SET_FOREACH(req, manager->request_queue)`
  - `request_netlink_handler` (function, line 328) `static int request_netlink_handler(sd_netlink *nl, sd_netlink_message *m, Request *req)`
  - `request_call_netlink_async` (function, line 346) `int request_call_netlink_async(sd_netlink *nl, sd_netlink_message *m, Request *req)`
  - `remove_request_free` (function, line 405) `static RemoveRequest* remove_request_free(RemoveRequest *req)`
  - `remove_request_add` (function, line 431) `int remove_request_add(
                Manager *manager,
                Link *link,
           ...`
  - `manager_process_remove_requests` (function, line 478) `int manager_process_remove_requests(Manager *manager)`
  - `REPLY_CALLBACK_COUNT_THRESHOLD` (macro, line 15) `#define REPLY_CALLBACK_COUNT_THRESHOLD`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/netdev.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-queue.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Request` (struct, line 54)
  - `RemoveRequest` (struct, line 158)
  - `RequestType` (enum, line 10)
  - `n_ref` (type_alias, line 53) `typedef struct Request { unsigned n_ref;`
  - `RemoveRequest` (type_alias, line 154) `typedef struct RemoveRequest RemoveRequest;`
  - `link_queue_request` (function, line 122) `static inline int link_queue_request(
                Link *link,
                RequestType typ...`
  - `request_detach` (function, line 89) `void request_detach(Request *req);`
  - `netdev_queue_request` (function, line 91) `int netdev_queue_request( NetDev *netdev, request_process_func_t process, Request **ret);`
  - `link_queue_request_full` (function, line 96) `int link_queue_request_full( Link *link, RequestType type, void *userdata, mfree_func_t free_func, hash_func_t hash_func, compare_func_t compare_func, request_process_func_t process, unsigned *counter`
  - `manager_queue_request_full` (function, line 108) `int manager_queue_request_full( Manager *manager, RequestType type, void *userdata, mfree_func_t free_func, hash_func_t hash_func, compare_func_t compare_func, request_process_func_t process, unsigned`
  - `link_requeue_request` (function, line 120) `int link_requeue_request(Link *link, Request *req, void *userdata, Request **ret);`
  - `manager_process_requests` (function, line 150) `int manager_process_requests(Manager *manager);`
  - `request_call_netlink_async` (function, line 151) `int request_call_netlink_async(sd_netlink *nl, sd_netlink_message *m, Request *req);`
  - `remove_request_add` (function, line 168) `int remove_request_add( Manager *manager, Link *link, void *userdata, /* This is unref()ed when the call failed. */ mfree_func_t unref_func, sd_netlink *netlink, sd_netlink_message *message, remove_re`
  - `link_queue_request_safe` (macro, line 132) `#define link_queue_request_safe(link, type, userdata, free_func, hash_func, compare_func, process, counter, netlink_handler, ret)`
  - `_remove_request_add` (macro, line 177) `#define _remove_request_add(manager, link, data, name, nl, m, handler)`
  - `link_remove_request_add` (macro, line 190) `#define link_remove_request_add(link, data, name, nl, m, handler)`
  - `manager_remove_request_add` (macro, line 198) `#define manager_remove_request_add(manager, data, name, nl, m, handler)`
- Depends on: `src/network/networkd-forward.h`, `src/shared/netif-sriov.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`

## src/network/networkd-radv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_radv_enabled` (function, line 31) `bool link_radv_enabled(Link *link)`
  - `prefix_free` (function, line 43) `static Prefix* prefix_free(Prefix *prefix)`
  - `prefix_new_static` (function, line 65) `static int prefix_new_static(Network *network, const char *filename, unsigned section_line, Prefi...`
  - `route_prefix_free` (function, line 108) `static RoutePrefix* route_prefix_free(RoutePrefix *prefix)`
  - `route_prefix_new_static` (function, line 129) `static int route_prefix_new_static(Network *network, const char *filename, unsigned section_line,...`
  - `prefix64_free` (function, line 169) `static Prefix64* prefix64_free(Prefix64 *prefix)`
  - `prefix64_new_static` (function, line 190) `static int prefix64_new_static(Network *network, const char *filename, unsigned section_line, Pre...`
  - `link_request_radv_addresses` (function, line 230) `int link_request_radv_addresses(Link *link)`
  - `HASHMAP_FOREACH` (function, line 239) `HASHMAP_FOREACH(p, link->network->prefixes_by_section)`
  - `HASHMAP_FOREACH_KEY` (function, line 254) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `link_reconfigure_radv_address` (function, line 277) `int link_reconfigure_radv_address(Address *address, Link *link)`
  - `network_get_ipv6_dns` (function, line 300) `static int network_get_ipv6_dns(Network *network, struct in6_addr **ret_addresses, size_t *ret_size)`
  - `radv_set_dns` (function, line 333) `static int radv_set_dns(Link *link, Link *uplink)`
  - `radv_set_domains` (function, line 384) `static int radv_set_domains(Link *link, Link *uplink)`
  - `radv_find_uplink` (function, line 422) `static int radv_find_uplink(Link *link, Link **ret)`
  - `radv_configure` (function, line 448) `static int radv_configure(Link *link)`
  - `HASHMAP_FOREACH` (function, line 505) `HASHMAP_FOREACH(p, link->network->prefixes_by_section)`
  - `HASHMAP_FOREACH` (function, line 520) `HASHMAP_FOREACH(q, link->network->route_prefixes_by_section)`
  - `HASHMAP_FOREACH` (function, line 533) `HASHMAP_FOREACH(n, link->network->pref64_prefixes_by_section)`
  - `radv_update_mac` (function, line 567) `int radv_update_mac(Link *link)`
  - `radv_is_ready_to_configure` (function, line 579) `static int radv_is_ready_to_configure(Link *link)`
  - `radv_process_request` (function, line 624) `static int radv_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_radv` (function, line 648) `int link_request_radv(Link *link)`
  - `link_drop_radv_config` (function, line 667) `int link_drop_radv_config(Link *link, Network *network)`
  - `radv_start` (function, line 683) `int radv_start(Link *link)`
  - `radv_add_prefix` (function, line 715) `int radv_add_prefix(
                Link *link,
                const struct in6_addr *prefix,
 ...`
  - `prefix_section_verify` (function, line 754) `static int prefix_section_verify(Prefix *p)`
  - `route_prefix_section_verify` (function, line 795) `static int route_prefix_section_verify(RoutePrefix *p)`
  - `network_adjust_radv` (function, line 808) `void network_adjust_radv(Network *network)`
  - `config_parse_prefix` (function, line 867) `int config_parse_prefix(
                const char *unit,
                const char *filename,
...`
  - `config_parse_prefix_boolean` (function, line 907) `int config_parse_prefix_boolean(
                const char *unit,
                const char *fi...`
  - `config_parse_prefix_lifetime` (function, line 950) `int config_parse_prefix_lifetime(
                const char *unit,
                const char *f...`
  - `config_parse_prefix_metric` (function, line 1000) `int config_parse_prefix_metric(
                const char *unit,
                const char *fil...`
  - `config_parse_prefix_token` (function, line 1037) `int config_parse_prefix_token(
                const char *unit,
                const char *file...`
  - `config_parse_route_prefix` (function, line 1071) `int config_parse_route_prefix(
                const char *unit,
                const char *file...`
  - `config_parse_route_prefix_lifetime` (function, line 1111) `int config_parse_route_prefix_lifetime(
                const char *unit,
                const c...`
  - `config_parse_route_prefix_preference` (function, line 1156) `int config_parse_route_prefix_preference(
                const char *unit,
                const...`
  - `config_parse_pref64_prefix` (function, line 1187) `int config_parse_pref64_prefix(
                const char *unit,
                const char *fil...`
  - `config_parse_pref64_prefix_lifetime` (function, line 1235) `int config_parse_pref64_prefix_lifetime(
                const char *unit,
                const ...`
  - `config_parse_radv_dns` (function, line 1280) `int config_parse_radv_dns(
                const char *unit,
                const char *filename...`
  - `config_parse_radv_search_domains` (function, line 1344) `int config_parse_radv_search_domains(
                const char *unit,
                const cha...`
  - `config_parse_router_prefix_delegation` (function, line 1413) `int config_parse_router_prefix_delegation(
                const char *unit,
                cons...`
  - `config_parse_router_lifetime` (function, line 1458) `int config_parse_router_lifetime(
                const char *unit,
                const char *f...`
  - `config_parse_router_uint32_msec_usec` (function, line 1509) `int config_parse_router_uint32_msec_usec(
                const char *unit,
                const...`
  - `config_parse_router_preference` (function, line 1552) `int config_parse_router_preference(
                const char *unit,
                const char ...`
  - `config_parse_router_home_agent_lifetime` (function, line 1578) `int config_parse_router_home_agent_lifetime(
                const char *unit,
                co...`
- Depends on: `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd-network/radv-internal.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-radv.h`, `src/network/networkd-route-util.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/systemd/sd-radv.h`

## src/network/networkd-radv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Prefix` (struct, line 20)
  - `RoutePrefix` (struct, line 31)
  - `Prefix64` (struct, line 38)
  - `RADVPrefixDelegation` (enum, line 11)
  - `network_adjust_radv` (function, line 45) `void network_adjust_radv(Network *network);`
  - `link_request_radv_addresses` (function, line 47) `int link_request_radv_addresses(Link *link);`
  - `link_reconfigure_radv_address` (function, line 48) `int link_reconfigure_radv_address(Address *address, Link *link);`
  - `link_radv_enabled` (function, line 50) `bool link_radv_enabled(Link *link);`
  - `radv_start` (function, line 51) `int radv_start(Link *link);`
  - `radv_update_mac` (function, line 52) `int radv_update_mac(Link *link);`
  - `radv_add_prefix` (function, line 53) `int radv_add_prefix(Link *link, const struct in6_addr *prefix, uint8_t prefix_len, usec_t lifetime_preferred_usec, usec_t lifetime_valid_usec);`
  - `link_request_radv` (function, line 56) `int link_request_radv(Link *link);`
  - `link_drop_radv_config` (function, line 57) `int link_drop_radv_config(Link *link, Network *network);`
- Depends on: `src/libsystemd-network/ndisc-option.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`, `src/network/networkd-network.h`, `src/network/networkd-radv.c`, `src/network/test-network-tables.c`

## src/network/networkd-resolve-hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_make_domain_array` (function, line 24) `static int manager_make_domain_array(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 32) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `SET_FOREACH` (function, line 43) `SET_FOREACH(s, domains)`
  - `manager_notify_hook_filters` (function, line 56) `int manager_notify_hook_filters(Manager *m)`
  - `vl_method_query_filter` (function, line 78) `static int vl_method_query_filter(
                sd_varlink *link,
                sd_json_vari...`
  - `vl_method_resolve_record` (function, line 115) `static int vl_method_resolve_record(
                sd_varlink *link,
                sd_json_va...`
  - `DNS_QUESTION_FOREACH` (function, line 137) `DNS_QUESTION_FOREACH(key, p.question)`
  - `HASHMAP_FOREACH` (function, line 141) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `on_resolve_hook_disconnect` (function, line 201) `static void on_resolve_hook_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_varlink_init_resolve_hook` (function, line 208) `int manager_varlink_init_resolve_hook(Manager *m, int fd)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/set.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-resolve-hook.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/resolve-hook-util.h`, `src/shared/varlink-io.systemd.Resolve.Hook.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-resolve-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_notify_hook_filters` (function, line 6) `int manager_notify_hook_filters(Manager *m);`
  - `manager_varlink_init_resolve_hook` (function, line 7) `int manager_varlink_init_resolve_hook(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-resolve-hook.c`

## src/network/networkd-route-metric.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_metric_done` (function, line 15) `void route_metric_done(RouteMetric *metric)`
  - `route_metric_copy` (function, line 23) `int route_metric_copy(const RouteMetric *src, RouteMetric *dest)`
  - `route_metric_hash_func` (function, line 50) `void route_metric_hash_func(const RouteMetric *metric, struct siphash *state)`
  - `route_metric_compare_func` (function, line 58) `int route_metric_compare_func(const RouteMetric *a, const RouteMetric *b)`
  - `route_metric_can_update` (function, line 71) `bool route_metric_can_update(const RouteMetric *a, const RouteMetric *b, bool expiration_by_kernel)`
  - `route_metric_set_full` (function, line 89) `int route_metric_set_full(RouteMetric *metric, uint16_t attr, uint32_t value, bool force)`
  - `route_metric_unset` (function, line 128) `static void route_metric_unset(RouteMetric *metric, uint16_t attr)`
  - `route_metric_get` (function, line 137) `uint32_t route_metric_get(const RouteMetric *metric, uint16_t attr)`
  - `route_metric_set_netlink_message` (function, line 146) `int route_metric_set_netlink_message(const RouteMetric *metric, sd_netlink_message *m)`
  - `route_metric_read_netlink_message` (function, line 184) `int route_metric_read_netlink_message(RouteMetric *metric, sd_netlink_message *m)`
  - `config_parse_route_metric_advmss` (function, line 221) `static int config_parse_route_metric_advmss(
                const char *unit,
                co...`
  - `config_parse_route_metric_hop_limit` (function, line 253) `static int config_parse_route_metric_hop_limit(
                const char *unit,
               ...`
  - `config_parse_tcp_window` (function, line 284) `int config_parse_tcp_window(
                const char *unit,
                const char *filena...`
  - `config_parse_route_metric_tcp_rto` (function, line 315) `static int config_parse_route_metric_tcp_rto(
                const char *unit,
                c...`
  - `config_parse_route_metric_boolean` (function, line 348) `static int config_parse_route_metric_boolean(
                const char *unit,
                c...`
  - `config_parse_route_metric` (function, line 373) `int config_parse_route_metric(
                const char *unit,
                const char *file...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-route-metric.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-route-metric.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteMetric` (struct, line 6)
  - `n_metrics` (type_alias, line 5) `typedef struct RouteMetric { size_t n_metrics;`
  - `route_metric_set` (function, line 26) `static inline int route_metric_set(RouteMetric *metric, uint16_t attr, uint32_t value)`
  - `route_metric_done` (function, line 18) `void route_metric_done(RouteMetric *metric);`
  - `route_metric_copy` (function, line 19) `int route_metric_copy(const RouteMetric *src, RouteMetric *dest);`
  - `route_metric_hash_func` (function, line 21) `void route_metric_hash_func(const RouteMetric *metric, struct siphash *state);`
  - `route_metric_compare_func` (function, line 22) `int route_metric_compare_func(const RouteMetric *a, const RouteMetric *b);`
  - `route_metric_can_update` (function, line 23) `bool route_metric_can_update(const RouteMetric *a, const RouteMetric *b, bool expiration_by_kernel);`
  - `route_metric_set_full` (function, line 25) `int route_metric_set_full(RouteMetric *metric, uint16_t attr, uint32_t value, bool force);`
  - `route_metric_get` (function, line 29) `uint32_t route_metric_get(const RouteMetric *metric, uint16_t attr);`
  - `route_metric_set_netlink_message` (function, line 31) `int route_metric_set_netlink_message(const RouteMetric *metric, sd_netlink_message *m);`
  - `route_metric_read_netlink_message` (function, line 32) `int route_metric_read_netlink_message(RouteMetric *metric, sd_netlink_message *message);`
  - `ROUTE_METRIC_NULL` (macro, line 16) `#define ROUTE_METRIC_NULL`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-route-metric.c`, `src/network/networkd-route.h`

## src/network/networkd-route-nexthop.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_detach_from_nexthop` (function, line 26) `void route_detach_from_nexthop(Route *route)`
  - `route_attach_to_nexthop` (function, line 41) `void route_attach_to_nexthop(Route *route)`
  - `route_nexthop_done` (function, line 68) `static void route_nexthop_done(RouteNextHop *nh)`
  - `route_nexthop_free` (function, line 74) `RouteNextHop* route_nexthop_free(RouteNextHop *nh)`
  - `route_nexthops_done` (function, line 83) `void route_nexthops_done(Route *route)`
  - `route_nexthop_hash_func_full` (function, line 90) `static void route_nexthop_hash_func_full(const RouteNextHop *nh, struct siphash *state, bool with...`
  - `route_nexthop_compare_func_full` (function, line 110) `static int route_nexthop_compare_func_full(const RouteNextHop *a, const RouteNextHop *b, bool wit...`
  - `route_nexthop_hash_func` (function, line 147) `static void route_nexthop_hash_func(const RouteNextHop *nh, struct siphash *state)`
  - `route_nexthop_compare_func` (function, line 151) `static int route_nexthop_compare_func(const RouteNextHop *a, const RouteNextHop *b)`
  - `route_n_nexthops` (function, line 162) `static size_t route_n_nexthops(const Route *route)`
  - `route_nexthops_hash_func` (function, line 172) `void route_nexthops_hash_func(const Route *route, struct siphash *state)`
  - `route_nexthops_compare_func` (function, line 194) `int route_nexthops_compare_func(const Route *a, const Route *b)`
  - `ORDERED_SET_FOREACH` (function, line 215) `ORDERED_SET_FOREACH(nh, a->nexthops)`
  - `route_nexthop_copy` (function, line 224) `static int route_nexthop_copy(const RouteNextHop *src, RouteNextHop *dest)`
  - `route_nexthop_dup` (function, line 236) `static int route_nexthop_dup(const RouteNextHop *src, RouteNextHop **ret)`
  - `route_nexthops_copy` (function, line 255) `int route_nexthops_copy(const Route *src, const RouteNextHop *nh, Route *dest)`
  - `ORDERED_SET_FOREACH` (function, line 270) `ORDERED_SET_FOREACH(nh, src->nexthops)`
  - `multipath_routes_needs_adjust` (function, line 288) `static bool multipath_routes_needs_adjust(const Route *route)`
  - `route_nexthops_needs_adjust` (function, line 299) `bool route_nexthops_needs_adjust(const Route *route)`
  - `route_nexthop_set_ifindex` (function, line 316) `static bool route_nexthop_set_ifindex(RouteNextHop *nh, Link *link)`
  - `route_adjust_nexthops` (function, line 335) `int route_adjust_nexthops(Route *route, Link *link)`
  - `route_nexthop_get_link` (function, line 399) `int route_nexthop_get_link(Manager *manager, const RouteNextHop *nh, Link **ret)`
  - `route_nexthop_is_ready_to_configure` (function, line 411) `static bool route_nexthop_is_ready_to_configure(const RouteNextHop *nh, Manager *manager, bool on...`
  - `route_nexthops_is_ready_to_configure` (function, line 431) `int route_nexthops_is_ready_to_configure(const Route *route, Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 445) `HASHMAP_FOREACH(nhg, nh->group)`
  - `route_nexthops_to_string` (function, line 468) `int route_nexthops_to_string(const Route *route, char **ret)`
  - `ORDERED_SET_FOREACH` (function, line 513) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `append_nexthop_one` (function, line 534) `static int append_nexthop_one(const Route *route, const RouteNextHop *nh, struct rtattr **rta, si...`
  - `netlink_message_append_multipath_route` (function, line 595) `static int netlink_message_append_multipath_route(const Route *route, sd_netlink_message *message)`
  - `ORDERED_SET_FOREACH` (function, line 620) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `route_nexthops_set_netlink_message` (function, line 635) `int route_nexthops_set_netlink_message(const Route *route, sd_netlink_message *message)`
  - `route_parse_nexthops` (function, line 674) `static int route_parse_nexthops(Route *route, const struct rtnexthop *rtnh, size_t size)`
  - `route_nexthops_read_netlink_message` (function, line 760) `int route_nexthops_read_netlink_message(Route *route, sd_netlink_message *message)`
  - `route_section_verify_nexthops` (function, line 833) `int route_section_verify_nexthops(Route *route)`
  - `config_parse_gateway` (function, line 944) `int config_parse_gateway(
                const char *unit,
                const char *filename,...`
  - `config_parse_route_nexthop` (function, line 999) `int config_parse_route_nexthop(
                const char *unit,
                const char *fil...`
  - `config_parse_multipath_route` (function, line 1031) `int config_parse_multipath_route(
                const char *unit,
                const char *f...`
  - `log_route_section` (macro, line 823) `#define log_route_section(route, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-route-nexthop.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteNextHop` (struct, line 7)
  - `family` (type_alias, line 6) `typedef struct RouteNextHop { int family;`
  - `route_detach_from_nexthop` (function, line 18) `void route_detach_from_nexthop(Route *route);`
  - `route_attach_to_nexthop` (function, line 19) `void route_attach_to_nexthop(Route *route);`
  - `route_nexthop_free` (function, line 21) `RouteNextHop* route_nexthop_free(RouteNextHop *nh);`
  - `route_nexthops_done` (function, line 24) `void route_nexthops_done(Route *route);`
  - `route_nexthops_hash_func` (function, line 26) `void route_nexthops_hash_func(const Route *route, struct siphash *state);`
  - `route_nexthops_compare_func` (function, line 27) `int route_nexthops_compare_func(const Route *a, const Route *b);`
  - `route_nexthops_copy` (function, line 29) `int route_nexthops_copy(const Route *src, const RouteNextHop *nh, Route *dest);`
  - `route_nexthops_needs_adjust` (function, line 30) `bool route_nexthops_needs_adjust(const Route *route);`
  - `route_adjust_nexthops` (function, line 31) `int route_adjust_nexthops(Route *route, Link *link);`
  - `route_nexthop_get_link` (function, line 33) `int route_nexthop_get_link(Manager *manager, const RouteNextHop *nh, Link **ret);`
  - `route_nexthops_is_ready_to_configure` (function, line 34) `int route_nexthops_is_ready_to_configure(const Route *route, Manager *manager);`
  - `route_nexthops_to_string` (function, line 36) `int route_nexthops_to_string(const Route *route, char **ret);`
  - `route_nexthops_set_netlink_message` (function, line 38) `int route_nexthops_set_netlink_message(const Route *route, sd_netlink_message *message);`
  - `route_nexthops_read_netlink_message` (function, line 39) `int route_nexthops_read_netlink_message(Route *route, sd_netlink_message *message);`
  - `route_section_verify_nexthops` (function, line 41) `int route_section_verify_nexthops(Route *route);`
  - `ROUTE_NEXTHOP_NULL` (macro, line 16) `#define ROUTE_NEXTHOP_NULL`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.h`, `src/network/test-networkd-conf.c`

## src/network/networkd-route-util.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `routes_max` (function, line 23) `unsigned routes_max(void)`
  - `route_type_is_reject` (function, line 47) `bool route_type_is_reject(uint8_t type)`
  - `route_is_reject` (function, line 51) `bool route_is_reject(const Route *route)`
  - `route_lifetime_is_valid` (function, line 55) `static bool route_lifetime_is_valid(const Route *route)`
  - `link_find_default_gateway` (function, line 63) `bool link_find_default_gateway(Link *link, int family, Route **gw)`
  - `SET_FOREACH` (function, line 70) `SET_FOREACH(route, link->manager->routes)`
  - `manager_find_uplink` (function, line 109) `int manager_find_uplink(Manager *m, int family, Link *exclude, Link **ret)`
  - `HASHMAP_FOREACH` (function, line 119) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `gateway_is_ready` (function, line 135) `bool gateway_is_ready(Link *link, bool onlink, int family, const union in_addr_union *gw)`
  - `SET_FOREACH` (function, line 157) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 177) `SET_FOREACH(a, link->addresses)`
  - `link_address_is_reachable_internal` (function, line 193) `static int link_address_is_reachable_internal(
                Link *link,
                int fa...`
  - `SET_FOREACH` (function, line 207) `SET_FOREACH(route, link->manager->routes)`
  - `link_address_is_reachable` (function, line 247) `int link_address_is_reachable(
                Link *link,
                int family,
          ...`
  - `manager_address_is_reachable` (function, line 288) `int manager_address_is_reachable(
                Manager *manager,
                int family,
 ...`
  - `HASHMAP_FOREACH` (function, line 302) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `route_flags_to_string_alloc` (function, line 401) `int route_flags_to_string_alloc(uint32_t flags, char **ret)`
  - `manager_get_route_table_from_string` (function, line 432) `int manager_get_route_table_from_string(const Manager *m, const char *s, uint32_t *ret)`
  - `manager_get_route_table_to_string` (function, line 463) `int manager_get_route_table_to_string(const Manager *m, uint32_t table, bool append_num, char **ret)`
  - `config_parse_route_table_names` (function, line 493) `int config_parse_route_table_names(
                const char *unit,
                const char ...`
  - `ROUTES_DEFAULT_MAX_PER_FAMILY` (macro, line 21) `#define ROUTES_DEFAULT_MAX_PER_FAMILY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/sysctl-util.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`

## src/network/networkd-route-util.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_has_default_gateway` (function, line 12) `static inline bool link_has_default_gateway(Link *link, int family)`
  - `routes_max` (function, line 6) `unsigned routes_max(void);`
  - `route_type_is_reject` (function, line 8) `bool route_type_is_reject(uint8_t type);`
  - `route_is_reject` (function, line 9) `bool route_is_reject(const Route *route);`
  - `link_find_default_gateway` (function, line 11) `bool link_find_default_gateway(Link *link, int family, Route **gw);`
  - `manager_find_uplink` (function, line 16) `int manager_find_uplink(Manager *m, int family, Link *exclude, Link **ret);`
  - `gateway_is_ready` (function, line 18) `bool gateway_is_ready(Link *link, bool onlink, int family, const union in_addr_union *gw);`
  - `link_address_is_reachable` (function, line 20) `int link_address_is_reachable( Link *link, int family, const union in_addr_union *address, const union in_addr_union *prefsrc, /* optional */ Address **ret);`
  - `manager_address_is_reachable` (function, line 27) `int manager_address_is_reachable( Manager *manager, int family, const union in_addr_union *address, const union in_addr_union *prefsrc, /* optional */ Address **ret);`
  - `manager_get_route_table_from_string` (function, line 46) `int manager_get_route_table_from_string(const Manager *m, const char *s, uint32_t *ret);`
  - `manager_get_route_table_to_string` (function, line 47) `int manager_get_route_table_to_string(const Manager *m, uint32_t table, bool append_num, char **ret);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/test-network.c`

## src/network/networkd-route.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_detach_impl` (function, line 32) `static Route* route_detach_impl(Route *route)`
  - `route_detach` (function, line 59) `void route_detach(Route *route)`
  - `route_free` (function, line 63) `static Route* route_free(Route *route)`
  - `route_hash_func` (function, line 79) `static void route_hash_func(const Route *route, struct siphash *state)`
  - `route_compare_func` (function, line 136) `static int route_compare_func(const Route *a, const Route *b)`
  - `route_new` (function, line 245) `int route_new(Route **ret)`
  - `route_new_static` (function, line 268) `int route_new_static(Network *network, const char *filename, unsigned section_line, Route **ret)`
  - `route_attach` (function, line 308) `static int route_attach(Manager *manager, Route *route)`
  - `route_get` (function, line 326) `int route_get(Manager *manager, const Route *route, Route **ret)`
  - `route_get_link` (function, line 342) `static int route_get_link(Manager *manager, const Route *route, Link **ret)`
  - `route_is_bound_to_link` (function, line 361) `bool route_is_bound_to_link(const Route *route, Link *link)`
  - `route_get_request` (function, line 373) `int route_get_request(Manager *manager, const Route *route, Request **ret)`
  - `route_dup` (function, line 394) `int route_dup(const Route *src, const RouteNextHop *nh, Route **ret)`
  - `route_to_string` (function, line 428) `static int route_to_string(const Route *route, Manager *manager, char **ret)`
  - `log_route_debug` (function, line 465) `void log_route_debug(const Route *route, const char *str, Manager *manager)`
  - `route_forget` (function, line 484) `static void route_forget(Manager *manager, Route *route, const char *msg)`
  - `route_set_netlink_message` (function, line 501) `static int route_set_netlink_message(const Route *route, sd_netlink_message *m)`
  - `route_remove_handler` (function, line 587) `static int route_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `route_remove` (function, line 612) `int route_remove(Route *route, Manager *manager)`
  - `route_remove_and_cancel` (function, line 647) `int route_remove_and_cancel(Route *route, Manager *manager)`
  - `route_expire_handler` (function, line 673) `static int route_expire_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `route_setup_timer` (function, line 692) `static int route_setup_timer(Route *route, const struct rta_cacheinfo *cacheinfo)`
  - `route_update_by_request` (function, line 719) `static int route_update_by_request(Route *route, Request *req)`
  - `route_update_on_existing_one` (function, line 732) `static int route_update_on_existing_one(Request *req, Route *requested)`
  - `route_update_on_existing` (function, line 764) `static int route_update_on_existing(Request *req)`
  - `ORDERED_SET_FOREACH` (function, line 779) `ORDERED_SET_FOREACH(nh, rt->nexthops)`
  - `route_configure_handler_internal` (function, line 794) `int route_configure_handler_internal(sd_netlink_message *m, Request *req, Route *route)`
  - `route_configure` (function, line 828) `static int route_configure(const Route *route, uint32_t lifetime_sec, Link *link, Request *req)`
  - `route_requeue_request` (function, line 856) `static int route_requeue_request(Request *req, Link *link, const Route *route)`
  - `route_is_ready_to_configure` (function, line 905) `static int route_is_ready_to_configure(const Route *route, Link *link)`
  - `route_process_request` (function, line 925) `static int route_process_request(Request *req, Link *link, Route *route)`
  - `link_request_route_one` (function, line 967) `static int link_request_route_one(
                Link *link,
                const Route *route...`
  - `link_request_route` (function, line 1015) `int link_request_route(
                Link *link,
                const Route *route,
         ...`
  - `ORDERED_SET_FOREACH` (function, line 1032) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `static_route_handler` (function, line 1041) `static int static_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_request_wireguard_routes` (function, line 1061) `static int link_request_wireguard_routes(Link *link, bool only_ipv4)`
  - `SET_FOREACH` (function, line 1072) `SET_FOREACH(route, w->routes)`
  - `link_request_static_routes` (function, line 1084) `int link_request_static_routes(Link *link, bool only_ipv4)`
  - `HASHMAP_FOREACH` (function, line 1093) `HASHMAP_FOREACH(route, link->network->routes_by_section)`
  - `process_route_one` (function, line 1120) `static int process_route_one(
                Manager *manager,
                uint16_t type,
  ...`
  - `manager_rtnl_process_route` (function, line 1223) `int manager_rtnl_process_route(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `ORDERED_SET_FOREACH` (function, line 1370) `ORDERED_SET_FOREACH(nh, tmp->nexthops)`
  - `manager_mark_routes` (function, line 1385) `void manager_mark_routes(Manager *manager, Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 1390) `SET_FOREACH(route, manager->routes)`
  - `route_by_kernel` (function, line 1407) `static bool route_by_kernel(const Route *route)`
  - `route_can_update` (function, line 1424) `bool route_can_update(Manager *manager, const Route *existing, const Route *requesting)`
  - `link_unmark_route` (function, line 1522) `static int link_unmark_route(Link *link, const Route *route, const RouteNextHop *nh)`
  - `link_drop_routes` (function, line 1548) `int link_drop_routes(Link *link, bool only_static)`
  - `SET_FOREACH` (function, line 1557) `SET_FOREACH(route, link->manager->routes)`
  - `HASHMAP_FOREACH` (function, line 1592) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 1599) `HASHMAP_FOREACH(route, other->network->routes_by_section)`
  - `ORDERED_SET_FOREACH` (function, line 1610) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `SET_FOREACH` (function, line 1622) `SET_FOREACH(route, w->routes)`
  - `SET_FOREACH` (function, line 1631) `SET_FOREACH(route, link->manager->routes)`
  - `link_forget_routes` (function, line 1641) `void link_forget_routes(Link *link)`
  - `SET_FOREACH` (function, line 1652) `SET_FOREACH(route, link->manager->routes)`
  - `network_add_ipv4ll_route` (function, line 1666) `int network_add_ipv4ll_route(Network *network)`
  - `network_add_default_route_on_device` (function, line 1701) `int network_add_default_route_on_device(Network *network)`
  - `config_parse_preferred_src` (function, line 1729) `static int config_parse_preferred_src(
                const char *unit,
                const ch...`
  - `config_parse_route_destination` (function, line 1769) `static int config_parse_route_destination(
                const char *unit,
                cons...`
  - `config_parse_route_priority` (function, line 1809) `static int config_parse_route_priority(
                const char *unit,
                const c...`
  - `config_parse_route_scope` (function, line 1834) `static int config_parse_route_scope(
                const char *unit,
                const char...`
  - `config_parse_route_table` (function, line 1860) `static int config_parse_route_table(
                const char *unit,
                const char...`
  - `config_parse_route_preference` (function, line 1886) `static int config_parse_route_preference(
                const char *unit,
                const...`
  - `config_parse_route_protocol` (function, line 1915) `static int config_parse_route_protocol(
                const char *unit,
                const c...`
  - `config_parse_route_type` (function, line 1940) `static int config_parse_route_type(
                const char *unit,
                const char ...`
  - `config_parse_route_section` (function, line 1965) `int config_parse_route_section(
                const char *unit,
                const char *fil...`
  - `route_section_verify` (function, line 2038) `int route_section_verify(Route *route)`
  - `network_drop_invalid_routes` (function, line 2091) `void network_drop_invalid_routes(Network *network)`
  - `fib_table_insert` (function, line 87) `* See fib_table_insert(), fib_find_node(), and fib_find_alias() in net/ipv4/fib_trie.c of the kernel. */ siphash24_compress_typesafe(route->table, state);`
  - `fib6_add` (function, line 112) `* See fib6_add() and fib6_add_1() in net/ipv6/ip6_fib.c of the kernel. */ siphash24_compress_typesafe(route->table, state);`
  - `route_adjust_nexthops` (function, line 888) `* As commented in route_adjust_nexthops(), we need to configure the adjusted type, * otherwise we cannot remove the route on reconfigure or so. If we request the new Route object * without detaching t`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/override/net/if.h`, `src/include/uapi/linux/ipv6_route.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/vrf.h`, `src/network/networkd-address.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-ndisc-protocol.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-route.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Route` (struct, line 17)
  - `RouteConfParserType` (enum, line 122)
  - `link_drop_static_routes` (function, line 97) `static inline int link_drop_static_routes(Link *link)`
  - `link_drop_unmanaged_routes` (function, line 100) `static inline int link_drop_unmanaged_routes(Link *link)`
  - `log_route_debug` (function, line 72) `void log_route_debug(const Route *route, const char *str, Manager *manager);`
  - `route_detach` (function, line 80) `void route_detach(Route *route);`
  - `route_new` (function, line 82) `int route_new(Route **ret);`
  - `route_new_static` (function, line 83) `int route_new_static(Network *network, const char *filename, unsigned section_line, Route **ret);`
  - `route_dup` (function, line 84) `int route_dup(const Route *src, const RouteNextHop *nh, Route **ret);`
  - `route_configure_handler_internal` (function, line 86) `int route_configure_handler_internal(sd_netlink_message *m, Request *req, Route *route);`
  - `route_remove` (function, line 87) `int route_remove(Route *route, Manager *manager);`
  - `route_remove_and_cancel` (function, line 88) `int route_remove_and_cancel(Route *route, Manager *manager);`
  - `route_get` (function, line 90) `int route_get(Manager *manager, const Route *route, Route **ret);`
  - `route_is_bound_to_link` (function, line 91) `bool route_is_bound_to_link(const Route *route, Link *link);`
  - `route_get_request` (function, line 92) `int route_get_request(Manager *manager, const Route *route, Request **ret);`
  - `route_can_update` (function, line 94) `bool route_can_update(Manager *manager, const Route *existing, const Route *requesting);`
  - `link_drop_routes` (function, line 96) `int link_drop_routes(Link *link, bool only_static);`
  - `link_forget_routes` (function, line 103) `void link_forget_routes(Link *link);`
  - `link_request_route` (function, line 105) `int link_request_route( Link *link, const Route *route, unsigned *message_counter, route_netlink_handler_t netlink_handler);`
  - `link_request_static_routes` (function, line 110) `int link_request_static_routes(Link *link, bool only_ipv4);`
  - `manager_rtnl_process_route` (function, line 112) `int manager_rtnl_process_route(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `network_add_ipv4ll_route` (function, line 114) `int network_add_ipv4ll_route(Network *network);`
  - `network_add_default_route_on_device` (function, line 115) `int network_add_default_route_on_device(Network *network);`
  - `network_drop_invalid_routes` (function, line 116) `void network_drop_invalid_routes(Network *network);`
  - `route_section_verify` (function, line 117) `int route_section_verify(Route *route);`
  - `manager_mark_routes` (function, line 120) `void manager_mark_routes(Manager *manager, Link *link, NetworkConfigSource source);`
  - `route_hash_ops` (variable, line 74) `extern const struct hash_ops route_hash_ops;`
  - `route_hash_ops_unref` (variable, line 75) `extern const struct hash_ops route_hash_ops_unref;`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-route-metric.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-util.h`
- Imported by: `src/network/netdev/wireguard.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`, `src/network/networkd-wwan.c`

## src/network/networkd-routing-policy-rule.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `routing_policy_rule_detach_impl` (function, line 39) `static RoutingPolicyRule* routing_policy_rule_detach_impl(RoutingPolicyRule *rule)`
  - `routing_policy_rule_detach` (function, line 59) `static void routing_policy_rule_detach(RoutingPolicyRule *rule)`
  - `routing_policy_rule_free` (function, line 64) `static RoutingPolicyRule* routing_policy_rule_free(RoutingPolicyRule *rule)`
  - `routing_policy_rule_new` (function, line 99) `static int routing_policy_rule_new(RoutingPolicyRule **ret)`
  - `routing_policy_rule_new_static` (function, line 121) `static int routing_policy_rule_new_static(Network *network, const char *filename, unsigned sectio...`
  - `routing_policy_rule_dup` (function, line 158) `static int routing_policy_rule_dup(const RoutingPolicyRule *src, int family, RoutingPolicyRule **...`
  - `routing_policy_rule_hash_func` (function, line 194) `static void routing_policy_rule_hash_func(const RoutingPolicyRule *rule, struct siphash *state)`
  - `routing_policy_rule_compare_func_full` (function, line 226) `static int routing_policy_rule_compare_func_full(const RoutingPolicyRule *a, const RoutingPolicyR...`
  - `routing_policy_rule_compare_func` (function, line 333) `static int routing_policy_rule_compare_func(const RoutingPolicyRule *a, const RoutingPolicyRule *b)`
  - `routing_policy_rule_equal` (function, line 337) `static bool routing_policy_rule_equal(const RoutingPolicyRule *a, const RoutingPolicyRule *b, int...`
  - `routing_policy_rule_can_update` (function, line 354) `static bool routing_policy_rule_can_update(const RoutingPolicyRule *existing, const RoutingPolicy...`
  - `routing_policy_rule_get` (function, line 374) `static int routing_policy_rule_get(Manager *m, const RoutingPolicyRule *in, int family, RoutingPo...`
  - `SET_FOREACH` (function, line 392) `SET_FOREACH(rule, m->rules)
                if (routing_policy_rule_equal(in, rule, family, rule-...`
  - `routing_policy_rule_get_request` (function, line 402) `static int routing_policy_rule_get_request(Manager *m, const RoutingPolicyRule *in, int family, R...`
  - `ORDERED_SET_FOREACH` (function, line 427) `ORDERED_SET_FOREACH(req, m->request_queue)`
  - `routing_policy_rule_attach` (function, line 443) `static int routing_policy_rule_attach(Manager *m, RoutingPolicyRule *rule)`
  - `routing_policy_rule_acquire_priority` (function, line 462) `static int routing_policy_rule_acquire_priority(Manager *manager, RoutingPolicyRule *rule)`
  - `SET_FOREACH` (function, line 479) `SET_FOREACH(tmp, manager->rules)`
  - `ORDERED_SET_FOREACH` (function, line 490) `ORDERED_SET_FOREACH(req, manager->request_queue)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 504) `ORDERED_HASHMAP_FOREACH(network, manager->networks)
                HASHMAP_FOREACH(tmp, network-...`
  - `log_routing_policy_rule_debug` (function, line 527) `static void log_routing_policy_rule_debug(const RoutingPolicyRule *rule, const char *str, const L...`
  - `routing_policy_rule_forget` (function, line 552) `static void routing_policy_rule_forget(Manager *manager, RoutingPolicyRule *rule, const char *msg)`
  - `routing_policy_rule_set_netlink_message` (function, line 569) `static int routing_policy_rule_set_netlink_message(const RoutingPolicyRule *rule, sd_netlink_mess...`
  - `routing_policy_rule_remove_handler` (function, line 712) `static int routing_policy_rule_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequ...`
  - `routing_policy_rule_remove` (function, line 734) `static int routing_policy_rule_remove(RoutingPolicyRule *rule, Manager *manager)`
  - `routing_policy_rule_configure` (function, line 769) `static int routing_policy_rule_configure(RoutingPolicyRule *rule, Link *link, Request *req)`
  - `manager_unmark_routing_policy_rule` (function, line 794) `static void manager_unmark_routing_policy_rule(Manager *m, const RoutingPolicyRule *rule, int fam...`
  - `link_drop_routing_policy_rules` (function, line 811) `int link_drop_routing_policy_rules(Link *link, bool only_static)`
  - `SET_FOREACH` (function, line 819) `SET_FOREACH(rule, link->manager->rules)`
  - `HASHMAP_FOREACH` (function, line 836) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 843) `HASHMAP_FOREACH(rule, other->network->rules_by_section)`
  - `SET_FOREACH` (function, line 855) `SET_FOREACH(rule, link->manager->rules)`
  - `routing_policy_rule_is_ready_to_configure` (function, line 865) `static int routing_policy_rule_is_ready_to_configure(const RoutingPolicyRule *rule, Link *link)`
  - `routing_policy_rule_process_request` (function, line 890) `static int routing_policy_rule_process_request(Request *req, Link *link, RoutingPolicyRule *rule)`
  - `static_routing_policy_rule_configure_handler` (function, line 913) `static int static_routing_policy_rule_configure_handler(
                sd_netlink *rtnl,
      ...`
  - `link_request_routing_policy_rule` (function, line 949) `static int link_request_routing_policy_rule(Link *link, const RoutingPolicyRule *rule, int family)`
  - `link_request_static_routing_policy_rule` (function, line 1004) `static int link_request_static_routing_policy_rule(Link *link, const RoutingPolicyRule *rule)`
  - `link_request_static_routing_policy_rules` (function, line 1026) `int link_request_static_routing_policy_rules(Link *link)`
  - `HASHMAP_FOREACH` (function, line 1035) `HASHMAP_FOREACH(rule, link->network->rules_by_section)`
  - `manager_rtnl_process_rule` (function, line 1052) `int manager_rtnl_process_rule(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `parse_fwmark_fwmask` (function, line 1296) `static int parse_fwmark_fwmask(const char *s, uint32_t *ret_fwmark, uint32_t *ret_fwmask)`
  - `config_parse_routing_policy_rule_priority` (function, line 1330) `static int config_parse_routing_policy_rule_priority(
                const char *unit,
         ...`
  - `config_parse_routing_policy_rule_goto` (function, line 1361) `static int config_parse_routing_policy_rule_goto(
                const char *unit,
             ...`
  - `config_parse_routing_policy_rule_table` (function, line 1395) `static int config_parse_routing_policy_rule_table(
                const char *unit,
            ...`
  - `config_parse_routing_policy_rule_fwmark` (function, line 1424) `static int config_parse_routing_policy_rule_fwmark(
                const char *unit,
           ...`
  - `config_parse_routing_policy_rule_port_range` (function, line 1450) `static int config_parse_routing_policy_rule_port_range(
                const char *unit,
       ...`
  - `config_parse_routing_policy_rule_uid_range` (function, line 1476) `static int config_parse_routing_policy_rule_uid_range(
                const char *unit,
        ...`
  - `config_parse_routing_policy_rule_suppress` (function, line 1508) `static int config_parse_routing_policy_rule_suppress(
                const char *unit,
         ...`
  - `config_parse_routing_policy_rule_action` (function, line 1546) `static int config_parse_routing_policy_rule_action(
                const char *unit,
           ...`
  - `config_parse_routing_policy_rule` (function, line 1580) `int config_parse_routing_policy_rule(
                const char *unit,
                const cha...`
  - `routing_policy_rule_section_verify` (function, line 1643) `static int routing_policy_rule_section_verify(RoutingPolicyRule *rule)`
  - `network_drop_invalid_routing_policy_rules` (function, line 1684) `void network_drop_invalid_routing_policy_rules(Network *network)`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 1574) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT( config_parse_routing_policy_rule_family, routing_policy_rule_address_family, AddressFamily, ADDRESS_FAMILY_NO);`
  - `log_rule_section` (macro, line 1633) `#define log_rule_section(rule, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/user-util.h`, `src/include/uapi/linux/fib_rules.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-route-util.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-routing-policy-rule.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RoutingPolicyRule` (struct, line 10)
  - `RoutingPolicyRuleConfParserType` (enum, line 69)
  - `link_drop_unmanaged_routing_policy_rules` (function, line 60) `static inline int link_drop_unmanaged_routing_policy_rules(Link *link)`
  - `link_drop_static_routing_policy_rules` (function, line 63) `static inline int link_drop_static_routing_policy_rules(Link *link)`
  - `network_drop_invalid_routing_policy_rules` (function, line 53) `void network_drop_invalid_routing_policy_rules(Network *network);`
  - `link_request_static_routing_policy_rules` (function, line 55) `int link_request_static_routing_policy_rules(Link *link);`
  - `manager_rtnl_process_rule` (function, line 57) `int manager_rtnl_process_rule(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `link_drop_routing_policy_rules` (function, line 59) `int link_drop_routing_policy_rules(Link *link, bool only_static);`
- Depends on: `src/include/uapi/linux/fib_rules.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`, `src/shared/in-addr-prefix-util.h`
- Imported by: `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/network/networkd-routing-policy-rule.c`

## src/network/networkd-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `AddressParam` (struct, line 128)
  - `LinkParam` (struct, line 208)
  - `NextHopParam` (struct, line 243)
  - `RouteParam` (struct, line 300)
  - `family` (type_alias, line 127) `typedef struct AddressParam { int family;`
  - `ifindex` (type_alias, line 208) `typedef struct LinkParam { int ifindex;`
  - `id` (type_alias, line 242) `typedef struct NextHopParam { uint32_t id;`
  - `route` (type_alias, line 299) `typedef struct RouteParam { Route route;`
  - `manager_serialize` (function, line 22) `int manager_serialize(Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 31) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `manager_set_serialization_fd` (function, line 89) `int manager_set_serialization_fd(Manager *manager, int fd, const char *name)`
  - `json_dispatch_address_family` (function, line 106) `static int json_dispatch_address_family(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `address_param_done` (function, line 137) `static void address_param_done(AddressParam *p)`
  - `link_deserialize_address` (function, line 145) `static int link_deserialize_address(Link *link, sd_json_variant *v)`
  - `manager_deserialize_link` (function, line 207) `static int manager_deserialize_link(Manager *manager, sd_json_variant *v)`
  - `nexthop_param_done` (function, line 250) `static void nexthop_param_done(NextHopParam *p)`
  - `manager_deserialize_nexthop` (function, line 256) `static int manager_deserialize_nexthop(Manager *manager, sd_json_variant *v)`
  - `route_param_done` (function, line 311) `static void route_param_done(RouteParam *p)`
  - `manager_deserialize_route` (function, line 324) `static int manager_deserialize_route(Manager *manager, sd_json_variant *v)`
  - `manager_deserialize` (function, line 434) `int manager_deserialize(Manager *manager)`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 104) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_network_config_source, NetworkConfigSource, network_config_source_from_string);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-address.h`, `src/network/networkd-json.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-route.h`, `src/network/networkd-serialize.h`, `src/shared/daemon-util.h`

## src/network/networkd-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_serialize` (function, line 6) `int manager_serialize(Manager *manager);`
  - `manager_set_serialization_fd` (function, line 7) `int manager_set_serialization_fd(Manager *manager, int fd, const char *name);`
  - `manager_deserialize` (function, line 8) `int manager_deserialize(Manager *manager);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-serialize.c`, `src/network/networkd.c`

## src/network/networkd-setlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SetLinkVarlinkContext` (struct, line 1345)
  - `get_link_default_handler` (function, line 30) `static int get_link_default_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `get_link_master_handler` (function, line 34) `static int get_link_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `get_link_update_flag_handler` (function, line 40) `static int get_link_update_flag_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `set_link_handler_internal` (function, line 49) `static int set_link_handler_internal(
                sd_netlink *rtnl,
                sd_netlin...`
  - `link_set_addrgen_mode_handler` (function, line 90) `static int link_set_addrgen_mode_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, L...`
  - `link_set_bond_handler` (function, line 106) `static int link_set_bond_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `link_set_bridge_handler` (function, line 110) `static int link_set_bridge_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_set_bridge_vlan_handler` (function, line 114) `static int link_set_bridge_vlan_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `link_del_bridge_vlan_handler` (function, line 127) `static int link_del_bridge_vlan_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `link_set_can_handler` (function, line 131) `static int link_set_can_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_set_flags_handler` (function, line 135) `static int link_set_flags_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_group_handler` (function, line 139) `static int link_set_group_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_ipoib_handler` (function, line 143) `static int link_set_ipoib_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_mac_handler` (function, line 147) `static int link_set_mac_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_set_mac_allow_retry_handler` (function, line 151) `static int link_set_mac_allow_retry_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req...`
  - `link_set_master_handler` (function, line 175) `static int link_set_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_unset_master_handler` (function, line 179) `static int link_unset_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link ...`
  - `link_set_mtu_handler` (function, line 184) `static int link_set_mtu_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_get_arp` (function, line 188) `static int link_get_arp(Link *link)`
  - `link_configure_fill_message` (function, line 212) `static int link_configure_fill_message(
                Link *link,
                sd_netlink_me...`
  - `link_configure` (function, line 454) `static int link_configure(Link *link, Request *req)`
  - `netdev_is_ready` (function, line 482) `static bool netdev_is_ready(NetDev *netdev)`
  - `link_adjust_mtu` (function, line 493) `static uint32_t link_adjust_mtu(Link *link, uint32_t mtu)`
  - `link_is_ready_to_set_link` (function, line 530) `static int link_is_ready_to_set_link(Link *link, Request *req)`
  - `link_process_set_link` (function, line 692) `static int link_process_set_link(Request *req, Link *link, void *userdata)`
  - `link_request_set_link` (function, line 711) `static int link_request_set_link(
                Link *link,
                RequestType type,
 ...`
  - `link_request_to_set_addrgen_mode` (function, line 738) `int link_request_to_set_addrgen_mode(Link *link)`
  - `link_request_to_set_bond` (function, line 776) `int link_request_to_set_bond(Link *link)`
  - `link_request_to_set_bridge` (function, line 797) `int link_request_to_set_bridge(Link *link)`
  - `link_request_to_set_bridge_vlan` (function, line 819) `int link_request_to_set_bridge_vlan(Link *link)`
  - `link_request_to_set_can` (function, line 860) `int link_request_to_set_can(Link *link)`
  - `link_request_to_set_flags` (function, line 875) `int link_request_to_set_flags(Link *link)`
  - `link_request_to_set_group` (function, line 890) `int link_request_to_set_group(Link *link)`
  - `link_request_to_set_mac` (function, line 902) `int link_request_to_set_mac(Link *link, bool allow_retry)`
  - `link_request_to_set_ipoib` (function, line 925) `int link_request_to_set_ipoib(Link *link)`
  - `link_request_to_set_master` (function, line 941) `int link_request_to_set_master(Link *link)`
  - `link_request_to_set_mtu` (function, line 970) `int link_request_to_set_mtu(Link *link, uint32_t mtu)`
  - `link_reduces_vlan_mtu` (function, line 989) `static bool link_reduces_vlan_mtu(Link *link)`
  - `link_get_requested_mtu_by_stacked_netdevs` (function, line 994) `static uint32_t link_get_requested_mtu_by_stacked_netdevs(Link *link)`
  - `link_configure_mtu` (function, line 1010) `int link_configure_mtu(Link *link)`
  - `link_up_dsa_slave` (function, line 1030) `static int link_up_dsa_slave(Link *link)`
  - `up_or_down` (function, line 1065) `static const char* up_or_down(bool up)`
  - `link_up_or_down_handler` (function, line 1069) `static int link_up_or_down_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_up_or_down` (function, line 1102) `static int link_up_or_down(Link *link, bool up, Request *req)`
  - `link_is_ready_to_activate_one` (function, line 1126) `static bool link_is_ready_to_activate_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_activate` (function, line 1141) `static bool link_is_ready_to_activate(Link *link, bool up)`
  - `link_process_activation` (function, line 1154) `static int link_process_activation(Request *req, Link *link, void *userdata)`
  - `link_request_to_activate` (function, line 1171) `int link_request_to_activate(Link *link)`
  - `link_is_ready_to_bring_up_or_down` (function, line 1214) `static bool link_is_ready_to_bring_up_or_down(Link *link, bool up)`
  - `link_process_up_or_down` (function, line 1247) `static int link_process_up_or_down(Request *req, Link *link, void *userdata)`
  - `link_request_to_bring_up_or_down` (function, line 1264) `int link_request_to_bring_up_or_down(Link *link, bool up)`
  - `link_up_or_down_now_handler` (function, line 1282) `static int link_up_or_down_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link, bool up)`
  - `link_up_now_handler` (function, line 1308) `static int link_up_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_down_now_handler` (function, line 1312) `static int link_down_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_up_or_down_now` (function, line 1316) `int link_up_or_down_now(Link *link, bool up)`
  - `set_link_varlink_context_free` (function, line 1351) `static SetLinkVarlinkContext* set_link_varlink_context_free(SetLinkVarlinkContext *ctx)`
  - `set_link_varlink_context_destroy` (function, line 1364) `static void set_link_varlink_context_destroy(SetLinkVarlinkContext *ctx)`
  - `link_up_or_down_now_varlink_handler` (function, line 1368) `static int link_up_or_down_now_varlink_handler(sd_netlink *rtnl, sd_netlink_message *m, SetLinkVa...`
  - `link_up_or_down_now_by_varlink` (function, line 1402) `int link_up_or_down_now_by_varlink(Link *link, bool up, sd_varlink *vlink)`
  - `link_down_slave_links` (function, line 1442) `int link_down_slave_links(Link *link)`
  - `SET_FOREACH` (function, line 1448) `SET_FOREACH(slave, link->slaves)`
  - `link_remove_handler` (function, line 1457) `static int link_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_remove` (function, line 1473) `int link_remove(Link *link)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address.h`, `src/network/networkd-can.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-setlink.h`, `src/network/networkd-sriov.h`, `src/network/networkd-wiphy.h`, `src/shared/netif-util.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-setlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_up_now` (function, line 26) `static inline int link_up_now(Link *link)`
  - `link_down_now` (function, line 29) `static inline int link_down_now(Link *link)`
  - `link_request_to_set_addrgen_mode` (function, line 6) `int link_request_to_set_addrgen_mode(Link *link);`
  - `link_request_to_set_bond` (function, line 7) `int link_request_to_set_bond(Link *link);`
  - `link_request_to_set_bridge` (function, line 8) `int link_request_to_set_bridge(Link *link);`
  - `link_request_to_set_bridge_vlan` (function, line 9) `int link_request_to_set_bridge_vlan(Link *link);`
  - `link_request_to_set_can` (function, line 10) `int link_request_to_set_can(Link *link);`
  - `link_request_to_set_flags` (function, line 11) `int link_request_to_set_flags(Link *link);`
  - `link_request_to_set_group` (function, line 12) `int link_request_to_set_group(Link *link);`
  - `link_request_to_set_mac` (function, line 13) `int link_request_to_set_mac(Link *link, bool allow_retry);`
  - `link_request_to_set_ipoib` (function, line 14) `int link_request_to_set_ipoib(Link *link);`
  - `link_request_to_set_master` (function, line 15) `int link_request_to_set_master(Link *link);`
  - `link_request_to_set_mtu` (function, line 16) `int link_request_to_set_mtu(Link *link, uint32_t mtu);`
  - `link_configure_mtu` (function, line 18) `int link_configure_mtu(Link *link);`
  - `link_request_to_activate` (function, line 20) `int link_request_to_activate(Link *link);`
  - `link_request_to_bring_up_or_down` (function, line 22) `int link_request_to_bring_up_or_down(Link *link, bool up);`
  - `link_up_or_down_now` (function, line 24) `int link_up_or_down_now(Link *link, bool up);`
  - `link_up_or_down_now_by_varlink` (function, line 25) `int link_up_or_down_now_by_varlink(Link *link, bool up, sd_varlink *vlink);`
  - `link_down_slave_links` (function, line 33) `int link_down_slave_links(Link *link);`
  - `link_remove` (function, line 34) `int link_remove(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-setlink.c`, `src/network/networkd-wwan.c`

## src/network/networkd-speed-meter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_message` (function, line 11) `static int process_message(Manager *manager, sd_netlink_message *message)`
  - `speed_meter_handler` (function, line 42) `static int speed_meter_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_get_bit_rates` (function, line 89) `void link_get_bit_rates(Link *link, uint64_t *ret_tx, uint64_t *ret_rx)`
  - `manager_start_speed_meter` (function, line 121) `int manager_start_speed_meter(Manager *manager)`
- Depends on: `src/basic/hashmap.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-speed-meter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_get_bit_rates` (function, line 12) `void link_get_bit_rates(Link *link, uint64_t *ret_tx, uint64_t *ret_rx);`
  - `manager_start_speed_meter` (function, line 13) `int manager_start_speed_meter(Manager *m);`
  - `SPEED_METER_DEFAULT_TIME_INTERVAL` (macro, line 9) `#define SPEED_METER_DEFAULT_TIME_INTERVAL`
  - `SPEED_METER_MINIMUM_TIME_INTERVAL` (macro, line 10) `#define SPEED_METER_MINIMUM_TIME_INTERVAL`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-conf.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-manager.c`, `src/network/networkd-speed-meter.c`

## src/network/networkd-sriov.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `sr_iov_handler` (function, line 16) `static int sr_iov_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, SRIO...`
  - `sr_iov_configure` (function, line 37) `static int sr_iov_configure(SRIOV *sr_iov, Link *link, Request *req)`
  - `sr_iov_process_request` (function, line 66) `static int sr_iov_process_request(Request *req, Link *link, SRIOV *sr_iov)`
  - `link_request_sr_iov_vfs` (function, line 86) `int link_request_sr_iov_vfs(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 95) `ORDERED_HASHMAP_FOREACH(sr_iov, link->network->sr_iov_by_section)`
  - `find_ifindex_from_pci_dev_port` (function, line 127) `static int find_ifindex_from_pci_dev_port(sd_device *pci_dev, const char *dev_port)`
  - `manager_update_sr_iov_ifindices` (function, line 170) `static int manager_update_sr_iov_ifindices(Manager *manager, int phys_port_ifindex, int virt_port...`
  - `link_set_sr_iov_phys_port` (function, line 214) `static int link_set_sr_iov_phys_port(Link *link, sd_device *pci_dev, const char *dev_port)`
  - `link_set_sr_iov_virt_ports` (function, line 237) `static int link_set_sr_iov_virt_ports(Link *link, sd_device *pci_dev, const char *dev_port)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 248) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(pci_dev, child, name)`
  - `link_set_sr_iov_ifindices` (function, line 267) `int link_set_sr_iov_ifindices(Link *link)`
  - `link_clear_sr_iov_ifindices` (function, line 302) `void link_clear_sr_iov_ifindices(Link *link)`
  - `check_ready_for_all_sr_iov_ports` (function, line 325) `bool check_ready_for_all_sr_iov_ports(
                Link *link,
                bool allow_unm...`
  - `SET_FOREACH` (function, line 354) `SET_FOREACH(v, phys_link->sr_iov_virt_port_ifindices)`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-sriov.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-sriov.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `link_request_sr_iov_vfs` (function, line 7) `int link_request_sr_iov_vfs(Link *link);`
  - `link_set_sr_iov_ifindices` (function, line 9) `int link_set_sr_iov_ifindices(Link *link);`
  - `link_clear_sr_iov_ifindices` (function, line 10) `void link_clear_sr_iov_ifindices(Link *link);`
  - `check_ready_for_all_sr_iov_ports` (function, line 12) `bool check_ready_for_all_sr_iov_ports( Link *link, bool allow_unmanaged, /* for the main target */ bool (check_one)(Link *link, bool allow_unmanaged));`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-link.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`

## src/network/networkd-state-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ordered_set_put_dns_servers` (function, line 33) `static int ordered_set_put_dns_servers(OrderedSet **s, int ifindex, struct in_addr_full **dns, un...`
  - `FOREACH_ARRAY` (function, line 39) `FOREACH_ARRAY(a, dns, n)`
  - `ordered_set_put_in4_addrv` (function, line 57) `static int ordered_set_put_in4_addrv(
                OrderedSet **s,
                const struc...`
  - `FOREACH_ARRAY` (function, line 68) `FOREACH_ARRAY(a, addresses, n)`
  - `ordered_set_put_in6_addrv` (function, line 80) `static int ordered_set_put_in6_addrv(
                OrderedSet **s,
                const struc...`
  - `FOREACH_ARRAY` (function, line 90) `FOREACH_ARRAY(a, addresses, n)`
  - `link_put_dns` (function, line 99) `static int link_put_dns(Link *link, OrderedSet **s)`
  - `SET_FOREACH` (function, line 183) `SET_FOREACH(a, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 193) `SET_FOREACH(a, link->ndisc_dnr)`
  - `link_put_ntp` (function, line 211) `static int link_put_ntp(Link *link, OrderedSet **s)`
  - `link_put_sip` (function, line 258) `static int link_put_sip(Link *link, OrderedSet **s)`
  - `link_put_domains` (function, line 298) `static int link_put_domains(Link *link, bool is_route, OrderedSet **s)`
  - `SET_FOREACH` (function, line 351) `SET_FOREACH(a, link->ndisc_dnssl)`
  - `manager_save` (function, line 361) `int manager_save(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 378) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `print_link_hashmap` (function, line 519) `static void print_link_hashmap(FILE *f, const char *prefix, Hashmap* h)`
  - `HASHMAP_FOREACH` (function, line 530) `HASHMAP_FOREACH(link, h)`
  - `link_save_dns` (function, line 541) `static void link_save_dns(Link *link, FILE *f, struct in_addr_full **dns, unsigned n_dns, bool *s...`
  - `serialize_addresses` (function, line 564) `static void serialize_addresses(
                FILE *f,
                const char *lvalue,
   ...`
  - `serialize_resolvers` (function, line 615) `static void serialize_resolvers(
                FILE *f,
                const char *lvalue,
   ...`
  - `link_save_domains` (function, line 670) `static void link_save_domains(Link *link, FILE *f, OrderedSet *static_domains, UseDomains use_dom...`
  - `serialize_config_files` (function, line 709) `static int serialize_config_files(FILE *f, const char *prefix, const char *main_config, char * co...`
  - `STRV_FOREACH` (function, line 719) `STRV_FOREACH(d, dropins)`
  - `link_save` (function, line 733) `static int link_save(Link *link)`
  - `link_dirty` (function, line 988) `void link_dirty(Link *link)`
  - `link_clean` (function, line 1014) `void link_clean(Link *link)`
  - `link_save_and_clean_full` (function, line 1023) `int link_save_and_clean_full(Link *link, bool also_save_manager)`
  - `manager_clean_all` (function, line 1040) `int manager_clean_all(Manager *manager)`
  - `SET_FOREACH` (function, line 1053) `SET_FOREACH(link, manager->dirty_links)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/override/net/if.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/network-internal.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp6-lease.h`

## src/network/networkd-state-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_save_and_clean` (function, line 9) `static inline int link_save_and_clean(Link *link)`
  - `link_dirty` (function, line 6) `void link_dirty(Link *link);`
  - `link_clean` (function, line 7) `void link_clean(Link *link);`
  - `link_save_and_clean_full` (function, line 8) `int link_save_and_clean_full(Link *link, bool also_save_manager);`
  - `manager_save` (function, line 13) `int manager_save(Manager *m);`
  - `manager_clean_all` (function, line 14) `int manager_clean_all(Manager *manager);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-state-file.c`

## src/network/networkd-sysctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sysctl_monitor_bpf_free` (function, line 36) `static struct sysctl_monitor_bpf* sysctl_monitor_bpf_free(struct sysctl_monitor_bpf *obj)`
  - `sysctl_event_handler` (function, line 43) `static int sysctl_event_handler(void *ctx, void *data, size_t data_sz)`
  - `on_ringbuf_io` (function, line 90) `static int on_ringbuf_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_install_sysctl_monitor` (function, line 101) `int manager_install_sysctl_monitor(Manager *manager)`
  - `manager_remove_sysctl_monitor` (function, line 167) `void manager_remove_sysctl_monitor(Manager *manager)`
  - `link_clear_sysctl_shadows` (function, line 178) `int link_clear_sysctl_shadows(Link *link)`
  - `HASHMAP_FOREACH_KEY` (function, line 193) `HASHMAP_FOREACH_KEY(value, key, link->manager->sysctl_shadow)
                if (path_startswith...`
  - `manager_set_ip_forwarding` (function, line 204) `static void manager_set_ip_forwarding(Manager *manager, int family)`
  - `manager_set_sysctl` (function, line 230) `void manager_set_sysctl(Manager *manager)`
  - `link_is_configured_for_family` (function, line 238) `static bool link_is_configured_for_family(Link *link, int family)`
  - `link_update_ipv6_sysctl` (function, line 259) `static int link_update_ipv6_sysctl(Link *link)`
  - `link_set_proxy_arp` (function, line 272) `static int link_set_proxy_arp(Link *link)`
  - `link_set_proxy_arp_pvlan` (function, line 285) `static int link_set_proxy_arp_pvlan(Link *link)`
  - `link_get_ip_forwarding` (function, line 298) `int link_get_ip_forwarding(Link *link, int family)`
  - `link_set_ip_forwarding_impl` (function, line 321) `static int link_set_ip_forwarding_impl(Link *link, int family)`
  - `link_reapply_ip_forwarding` (function, line 343) `static int link_reapply_ip_forwarding(Link *link, int family)`
  - `link_set_ip_forwarding` (function, line 369) `static int link_set_ip_forwarding(Link *link, int family)`
  - `HASHMAP_FOREACH` (function, line 391) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `link_set_ipv4_rp_filter` (function, line 404) `static int link_set_ipv4_rp_filter(Link *link)`
  - `link_set_ipv4_force_igmp_version` (function, line 417) `static int link_set_ipv4_force_igmp_version(Link *link)`
  - `link_set_ipv6_privacy_extensions` (function, line 429) `static int link_set_ipv6_privacy_extensions(Link *link)`
  - `link_set_ipv6_accept_ra` (function, line 449) `static int link_set_ipv6_accept_ra(Link *link)`
  - `link_set_ipv6_dad_transmits` (function, line 459) `static int link_set_ipv6_dad_transmits(Link *link)`
  - `link_set_ipv6_hop_limit` (function, line 472) `static int link_set_ipv6_hop_limit(Link *link)`
  - `link_set_ipv6_retransmission_time` (function, line 485) `static int link_set_ipv6_retransmission_time(Link *link)`
  - `link_set_ipv6_proxy_ndp` (function, line 504) `static int link_set_ipv6_proxy_ndp(Link *link)`
  - `link_set_ipv6_mtu` (function, line 521) `int link_set_ipv6_mtu(Link *link, int log_level)`
  - `link_set_ipv6_mtu_async_impl` (function, line 564) `static int link_set_ipv6_mtu_async_impl(Link *link)`
  - `ipv6_mtu_wait_synced_handler` (function, line 627) `static int ipv6_mtu_wait_synced_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_set_ipv6_mtu_async` (function, line 632) `int link_set_ipv6_mtu_async(Link *link)`
  - `link_set_ipv4_accept_local` (function, line 639) `static int link_set_ipv4_accept_local(Link *link)`
  - `link_set_ipv4_route_localnet` (function, line 652) `static int link_set_ipv4_route_localnet(Link *link)`
  - `link_set_ipv4_promote_secondaries` (function, line 665) `static int link_set_ipv4_promote_secondaries(Link *link)`
  - `link_set_mpls_input` (function, line 680) `static int link_set_mpls_input(Link *link)`
  - `link_set_sysctl` (function, line 693) `int link_set_sysctl(Link *link)`
  - `config_parse_ip_forward_deprecated` (function, line 792) `int config_parse_ip_forward_deprecated(
                const char *unit,
                const c...`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/sysctl-util.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd/sd-event/event-util.h`, `src/network/bpf/sysctl-monitor/sysctl-monitor-skel.h`, `src/network/bpf/sysctl-monitor/sysctl-write-event.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-tx.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-network.h`, `src/network/networkd-sysctl.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/conf-parser.h`, `src/systemd/sd-messages.h`

## src/network/networkd-sysctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPv6PrivacyExtensions` (enum, line 6)
  - `IPReversePathFilter` (enum, line 16)
  - `IPv4ForceIgmpVersion` (enum, line 50)
  - `manager_install_sysctl_monitor` (function, line 30) `static inline int manager_install_sysctl_monitor(Manager *manager)`
  - `manager_remove_sysctl_monitor` (function, line 31) `static inline void manager_remove_sysctl_monitor(Manager *manager)`
  - `link_clear_sysctl_shadows` (function, line 32) `static inline int link_clear_sysctl_shadows(Link *link)`
  - `manager_set_sysctl` (function, line 35) `void manager_set_sysctl(Manager *manager);`
  - `link_get_ip_forwarding` (function, line 37) `int link_get_ip_forwarding(Link *link, int family);`
  - `link_set_sysctl` (function, line 38) `int link_set_sysctl(Link *link);`
  - `link_set_ipv6_mtu` (function, line 39) `int link_set_ipv6_mtu(Link *link, int log_level);`
  - `link_set_ipv6_mtu_async` (function, line 40) `int link_set_ipv6_mtu_async(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.h`, `src/network/networkd-sysctl.c`, `src/network/test-network-tables.c`

## src/network/networkd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_config_state_to_string_alloc` (function, line 33) `int network_config_state_to_string_alloc(NetworkConfigState s, char **ret)`
  - `link_local_address_family_from_string` (function, line 104) `AddressFamily link_local_address_family_from_string(const char *s)`
  - `link_should_mark_config` (function, line 120) `bool link_should_mark_config(Link *link, bool only_static, NetworkConfigSource source, uint8_t pr...`
  - `config_parse_ip_masquerade` (function, line 156) `int config_parse_ip_masquerade(
                const char *unit,
                const char *fil...`
  - `config_parse_mud_url` (function, line 199) `int config_parse_mud_url(
                const char *unit,
                const char *filename,...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/escape.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/web-util.h`

## src/network/networkd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetworkConfigSource` (enum, line 8)
  - `NetworkConfigState` (enum, line 22)
  - `sec_to_usec` (function, line 32) `static inline usec_t sec_to_usec(uint32_t sec, usec_t timestamp_usec)`
  - `sec16_to_usec` (function, line 39) `static inline usec_t sec16_to_usec(uint16_t sec, usec_t timestamp_usec)`
  - `usec_to_sec` (function, line 43) `static inline uint32_t usec_to_sec(usec_t usec, usec_t now_usec)`
  - `link_should_mark_config` (function, line 141) `bool link_should_mark_config(Link *link, bool only_static, NetworkConfigSource source, uint8_t protocol);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (macro, line 55) `#define DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(type, name)`
  - `_log_link_message_full_errno` (macro, line 143) `#define _log_link_message_full_errno(link, link_u, message, error_msg, length, level, level_u, error, error_u, format, ...)`
  - `log_link_message_full_errno` (macro, line 161) `#define log_link_message_full_errno(link, message, level, error, format, ...)`
  - `log_link_message_error_errno` (macro, line 164) `#define log_link_message_error_errno(link, m, err, fmt, ...)`
  - `log_link_message_warning_errno` (macro, line 165) `#define log_link_message_warning_errno(link, m, err, fmt, ...)`
  - `log_link_message_notice_errno` (macro, line 166) `#define log_link_message_notice_errno(link, m, err, fmt, ...)`
  - `log_link_message_info_errno` (macro, line 167) `#define log_link_message_info_errno(link, m, err, fmt, ...)`
  - `log_link_message_debug_errno` (macro, line 168) `#define log_link_message_debug_errno(link, m, err, fmt, ...)`
  - `log_message_full_errno` (macro, line 169) `#define log_message_full_errno(m, level, err, fmt, ...)`
  - `log_message_error_errno` (macro, line 170) `#define log_message_error_errno(m, err, fmt, ...)`
  - `log_message_warning_errno` (macro, line 171) `#define log_message_warning_errno(m, err, fmt, ...)`
  - `log_message_notice_errno` (macro, line 172) `#define log_message_notice_errno(m, err, fmt, ...)`
  - `log_message_info_errno` (macro, line 173) `#define log_message_info_errno(m, err, fmt, ...)`
  - `log_message_debug_errno` (macro, line 174) `#define log_message_debug_errno(m, err, fmt, ...)`
- Depends on: `src/basic/time-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/wireguard.c`, `src/network/networkd-address.h`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-dns.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-util.c`, `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/network/test-networkd-util.c`

## src/network/networkd-varlink-metrics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_metric_build_json` (function, line 19) `static int link_metric_build_json(
                MetricFamilyContext *context,
                ...`
  - `HASHMAP_FOREACH` (function, line 31) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `link_get_address_state` (function, line 40) `static const char* link_get_address_state(const Link *l)`
  - `link_get_admin_state` (function, line 44) `static const char* link_get_admin_state(const Link *l)`
  - `link_get_carrier_state` (function, line 48) `static const char* link_get_carrier_state(const Link *l)`
  - `link_get_ipv4_address_state` (function, line 52) `static const char* link_get_ipv4_address_state(const Link *l)`
  - `link_get_ipv6_address_state` (function, line 56) `static const char* link_get_ipv6_address_state(const Link *l)`
  - `link_get_oper_state` (function, line 60) `static const char* link_get_oper_state(const Link *l)`
  - `link_address_state_build_json` (function, line 64) `static int link_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_admin_state_build_json` (function, line 68) `static int link_admin_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_carrier_state_build_json` (function, line 72) `static int link_carrier_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_ipv4_address_state_build_json` (function, line 76) `static int link_ipv4_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_ipv6_address_state_build_json` (function, line 80) `static int link_ipv6_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_oper_state_build_json` (function, line 84) `static int link_oper_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `managed_interfaces_build_json` (function, line 88) `static int managed_interfaces_build_json(MetricFamilyContext *context, void *userdata)`
  - `vl_method_metrics_describe` (function, line 149) `static int vl_method_metrics_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_metrics_list` (function, line 153) `static int vl_method_metrics_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `manager_varlink_metrics_init` (function, line 157) `int manager_varlink_metrics_init(Manager *m, int fd)`
  - `METRIC_IO_SYSTEMD_NETWORK_PREFIX` (macro, line 15) `#define METRIC_IO_SYSTEMD_NETWORK_PREFIX`
- Depends on: `src/basic/argv-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-varlink-metrics.h`, `src/shared/metrics.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-varlink-metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_metrics_init` (function, line 6) `int manager_varlink_metrics_init(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-varlink-metrics.c`

## src/network/networkd-wifi.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_wlan_interface` (function, line 18) `int link_get_wlan_interface(Link *link)`
  - `manager_genl_process_nl80211_config` (function, line 43) `int manager_genl_process_nl80211_config(sd_netlink *genl, sd_netlink_message *message, Manager *m...`
  - `manager_genl_process_nl80211_mlme` (function, line 173) `int manager_genl_process_nl80211_mlme(sd_netlink *genl, sd_netlink_message *message, Manager *man...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/uapi/linux/nl80211.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wiphy.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-wifi.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_genl_process_nl80211_config` (function, line 6) `int manager_genl_process_nl80211_config(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `manager_genl_process_nl80211_mlme` (function, line 7) `int manager_genl_process_nl80211_mlme(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `link_get_wlan_interface` (function, line 8) `int link_get_wlan_interface(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-wifi.c`

## src/network/networkd-wiphy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wiphy_free` (function, line 21) `static Wiphy* wiphy_free(Wiphy *w)`
  - `wiphy_new` (function, line 45) `static int wiphy_new(Manager *manager, sd_netlink_message *message, Wiphy **ret)`
  - `wiphy_get_by_index` (function, line 89) `int wiphy_get_by_index(Manager *manager, uint32_t index, Wiphy **ret)`
  - `wiphy_get_by_name` (function, line 104) `int wiphy_get_by_name(Manager *manager, const char *name, Wiphy **ret)`
  - `link_get_wiphy` (function, line 120) `static int link_get_wiphy(Link *link, Wiphy **ret)`
  - `rfkill_get_state` (function, line 155) `static int rfkill_get_state(sd_device *dev)`
  - `wiphy_rfkilled` (function, line 178) `static int wiphy_rfkilled(Wiphy *w)`
  - `link_rfkilled` (function, line 222) `int link_rfkilled(Link *link)`
  - `wiphy_update_name` (function, line 237) `static int wiphy_update_name(Wiphy *w, sd_netlink_message *message)`
  - `wiphy_update_device` (function, line 269) `static int wiphy_update_device(Wiphy *w)`
  - `wiphy_update_rfkill` (function, line 296) `static int wiphy_update_rfkill(Wiphy *w)`
  - `wiphy_update` (function, line 347) `static int wiphy_update(Wiphy *w)`
  - `manager_genl_process_nl80211_wiphy` (function, line 367) `int manager_genl_process_nl80211_wiphy(sd_netlink *genl, sd_netlink_message *message, Manager *ma...`
  - `manager_udev_process_wiphy` (function, line 453) `int manager_udev_process_wiphy(Manager *m, sd_device *device, sd_device_action_t action)`
  - `manager_udev_process_rfkill` (function, line 475) `int manager_udev_process_rfkill(Manager *m, sd_device *device, sd_device_action_t action)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wiphy.h`, `src/shared/udev-util.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-wiphy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Wiphy` (struct, line 16)
  - `RFKillState` (enum, line 7)
  - `wiphy_get_by_index` (function, line 27) `int wiphy_get_by_index(Manager *manager, uint32_t index, Wiphy **ret);`
  - `wiphy_get_by_name` (function, line 28) `int wiphy_get_by_name(Manager *manager, const char *name, Wiphy **ret);`
  - `link_rfkilled` (function, line 30) `int link_rfkilled(Link *link);`
  - `manager_genl_process_nl80211_wiphy` (function, line 32) `int manager_genl_process_nl80211_wiphy(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `manager_udev_process_wiphy` (function, line 33) `int manager_udev_process_wiphy(Manager *m, sd_device *device, sd_device_action_t action);`
  - `manager_udev_process_rfkill` (function, line 34) `int manager_udev_process_rfkill(Manager *m, sd_device *device, sd_device_action_t action);`
  - `log_wiphy_full_errno_zerook` (macro, line 36) `#define log_wiphy_full_errno_zerook(w, level, error, ...)`
  - `log_wiphy_full_errno` (macro, line 42) `#define log_wiphy_full_errno(w, level, error, ...)`
  - `log_wiphy_full` (macro, line 49) `#define log_wiphy_full(w, level, ...)`
  - `log_wiphy_debug` (macro, line 51) `#define log_wiphy_debug(w, ...)`
  - `log_wiphy_info` (macro, line 52) `#define log_wiphy_info(w, ...)`
  - `log_wiphy_notice` (macro, line 53) `#define log_wiphy_notice(w, ...)`
  - `log_wiphy_warning` (macro, line 54) `#define log_wiphy_warning(w, ...)`
  - `log_wiphy_error` (macro, line 55) `#define log_wiphy_error(w, ...)`
  - `log_wiphy_debug_errno` (macro, line 57) `#define log_wiphy_debug_errno(w, error, ...)`
  - `log_wiphy_info_errno` (macro, line 58) `#define log_wiphy_info_errno(w, error, ...)`
  - `log_wiphy_notice_errno` (macro, line 59) `#define log_wiphy_notice_errno(w, error, ...)`
  - `log_wiphy_warning_errno` (macro, line 60) `#define log_wiphy_warning_errno(w, error, ...)`
  - `log_wiphy_error_errno` (macro, line 61) `#define log_wiphy_error_errno(w, error, ...)`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/wlan.c`, `src/network/networkd-manager.c`, `src/network/networkd-setlink.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`

## src/network/networkd-wwan-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `map_name` (function, line 76) `static int map_name(
                sd_bus *bus,
                const char *member,
           ...`
  - `map_dns` (function, line 103) `static int map_dns(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_in_addr` (function, line 132) `static int map_in_addr(
                sd_bus *bus,
                const char *member,
        ...`
  - `map_in4` (function, line 154) `static int map_in4(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_in6` (function, line 164) `static int map_in6(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_prefixlen` (function, line 174) `static int map_prefixlen(
                sd_bus *bus,
                const char *member,
      ...`
  - `map_prefixlen4` (function, line 202) `static int map_prefixlen4(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_prefixlen6` (function, line 212) `static int map_prefixlen6(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_ip4_config` (function, line 222) `static int map_ip4_config(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_ip6_config` (function, line 252) `static int map_ip6_config(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_properties` (function, line 282) `static int map_properties(
                sd_bus *bus,
                const char *member,
     ...`
  - `bus_message_contains_properties` (function, line 297) `static int bus_message_contains_properties(
                sd_bus_message *m,
                co...`
  - `bearer_get_all_handler` (function, line 348) `static int bearer_get_all_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `bearer_initialize` (function, line 427) `static int bearer_initialize(Bearer *b)`
  - `bearer_new_and_initialize` (function, line 453) `static int bearer_new_and_initialize(Modem *modem, const char *path)`
  - `modem_connect_handler` (function, line 476) `static int modem_connect_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `bus_call_method_async_props` (function, line 509) `static int bus_call_method_async_props(
                sd_bus *bus,
                sd_bus_slot ...`
  - `modem_simple_connect` (function, line 587) `static void modem_simple_connect(Modem *modem)`
  - `modem_simple_disconnect` (function, line 640) `static void modem_simple_disconnect(Modem *modem)`
  - `on_periodic_timer` (function, line 662) `static int on_periodic_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 672) `HASHMAP_FOREACH(modem, manager->modems_by_path)`
  - `reset_timer` (function, line 697) `static int reset_timer(Manager *m, sd_event *e, sd_event_source **s)`
  - `setup_periodic_timer` (function, line 711) `static int setup_periodic_timer(Manager *m, sd_event *event)`
  - `link_modem_reconfigure` (function, line 725) `int link_modem_reconfigure(Link *link)`
  - `modem_on_state_change` (function, line 748) `static int modem_on_state_change(
                Modem *modem,
                MMModemState old_...`
  - `bearer_properties_changed_handler` (function, line 794) `static int bearer_properties_changed_handler(
                sd_bus_message *message,
          ...`
  - `modem_map_bearers` (function, line 830) `static int modem_map_bearers(
                sd_bus *bus,
                const char *member,
  ...`
  - `STRV_FOREACH` (function, line 845) `STRV_FOREACH(path, paths)`
  - `modem_map_ports` (function, line 853) `static int modem_map_ports(
                sd_bus *bus,
                const char *member,
    ...`
  - `modem_properties_changed_signal` (function, line 884) `static int modem_properties_changed_signal(
                sd_bus_message *message,
            ...`
  - `modem_properties_changed_installed` (function, line 939) `static int modem_properties_changed_installed(
                sd_bus_message *message,
         ...`
  - `modem_match_properties_changed` (function, line 953) `static int modem_match_properties_changed(Modem *modem, const char *path)`
  - `modem_add` (function, line 970) `static int modem_add(Manager *m, const char *path, sd_bus_message *message, sd_bus_error *ret_error)`
  - `modem_remove` (function, line 1004) `static void modem_remove(Manager *m, const char *path)`
  - `enumerate_modems_handler` (function, line 1016) `static int enumerate_modems_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_er...`
  - `enumerate_modems` (function, line 1082) `static int enumerate_modems(Manager *manager)`
  - `interface_add_remove_signal` (function, line 1107) `static int interface_add_remove_signal(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `name_owner_changed_signal` (function, line 1132) `static int name_owner_changed_signal(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_match_mm_signals` (function, line 1160) `int manager_match_mm_signals(Manager *manager)`
  - `list_names_handler` (function, line 1223) `static int list_names_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_notify_mm_bus_connected` (function, line 1246) `int manager_notify_mm_bus_connected(Manager *m)`
  - `to` (function, line 632) `* If we failed to (re)start the connection now then rely on the periodic * timer and wait when it retries the connection attempt. */ if (r < 0) log_warning_errno(r, "Could not start modem connection %`
  - `RECONNECT_TIMEOUT_USEC` (macro, line 65) `#define RECONNECT_TIMEOUT_USEC`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-event/event-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wwan-bus.h`, `src/network/networkd-wwan.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`

## src/network/networkd-wwan-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 3) `typedef struct Manager Manager;`
  - `Link` (type_alias, line 5) `typedef struct Link Link;`
  - `manager_notify_mm_bus_connected` (function, line 86) `int manager_notify_mm_bus_connected(Manager *manager);`
  - `manager_match_mm_signals` (function, line 87) `int manager_match_mm_signals(Manager *manager);`
  - `link_modem_reconfigure` (function, line 88) `int link_modem_reconfigure(Link *link);`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.h`

## src/network/networkd-wwan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bearer_free` (function, line 23) `Bearer* bearer_free(Bearer *b)`
  - `bearer_new` (function, line 53) `int bearer_new(Modem *modem, const char *path, Bearer **ret)`
  - `bearer_set_name` (function, line 87) `int bearer_set_name(Bearer *b, const char *name)`
  - `bearer_get_by_path` (function, line 129) `int bearer_get_by_path(Manager *manager, const char *path, Modem **ret_modem, Bearer **ret_bearer)`
  - `HASHMAP_FOREACH` (function, line 136) `HASHMAP_FOREACH(modem, manager->modems_by_path)`
  - `modem_free` (function, line 151) `Modem* modem_free(Modem *modem)`
  - `modem_new` (function, line 181) `int modem_new(Manager *m, const char *path, Modem **ret)`
  - `modem_get_by_path` (function, line 216) `int modem_get_by_path(Manager *m, const char *path, Modem **ret)`
  - `link_get_modem` (function, line 232) `int link_get_modem(Link *link, Modem **ret)`
  - `HASHMAP_FOREACH` (function, line 239) `HASHMAP_FOREACH(modem, link->manager->modems_by_path)
                if (modem->port_name && str...`
  - `link_get_bearer` (function, line 248) `int link_get_bearer(Link *link, Bearer **ret)`
  - `HASHMAP_FOREACH` (function, line 255) `HASHMAP_FOREACH(modem, link->manager->modems_by_path)`
  - `link_dhcp_enabled_by_bearer` (function, line 270) `int link_dhcp_enabled_by_bearer(Link *link, int family)`
  - `bearer_address_handler` (function, line 290) `static int bearer_address_handler(
                sd_netlink *rtnl,
                sd_netlink_m...`
  - `link_request_bearer_address` (function, line 313) `static int link_request_bearer_address(
                Link *link,
                int family,
 ...`
  - `bearer_route_handler` (function, line 352) `static int bearer_route_handler(
                sd_netlink *rtnl,
                sd_netlink_mes...`
  - `link_request_bearer_route` (function, line 375) `static int link_request_bearer_route(
                Link *link,
                int family,
   ...`
  - `link_apply_bearer_impl` (function, line 424) `static int link_apply_bearer_impl(Link *link, Bearer *b)`
  - `SET_FOREACH` (function, line 435) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 442) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 510) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 522) `SET_FOREACH(route, link->manager->routes)`
  - `link_apply_bearer` (function, line 548) `int link_apply_bearer(Link *link)`
  - `bearer_update_link` (function, line 563) `int bearer_update_link(Bearer *b)`
  - `bearer_drop` (function, line 598) `void bearer_drop(Bearer *b)`
  - `config_parse_mm_route_metric` (function, line 609) `int config_parse_mm_route_metric(
                const char *unit,
                const char *f...`
  - `config_parse_mm_allowed_auth` (function, line 641) `int config_parse_mm_allowed_auth(
                const char *unit,
                const char *f...`
  - `FOREACH_ELEMENT` (function, line 686) `FOREACH_ELEMENT(i, allowed_auth_map)
                        if (streq(auth, i->str))`
  - `config_parse_mm_ip_family` (function, line 699) `int config_parse_mm_ip_family(
                const char *unit,
                const char *file...`
  - `FOREACH_ELEMENT` (function, line 731) `FOREACH_ELEMENT(i, ip_family_map)
                if (streq(rvalue, i->str))`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/network/networkd-wwan.h`, `src/shared/bus-util.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-ndisc.h`

## src/network/networkd-wwan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bearer` (struct, line 11)
  - `Modem` (struct, line 38)
  - `Modem` (type_alias, line 8) `typedef struct Modem Modem;`
  - `bearer_new` (function, line 58) `int bearer_new(Modem *modem, const char *path, Bearer **ret);`
  - `bearer_free` (function, line 59) `Bearer* bearer_free(Bearer *b);`
  - `bearer_set_name` (function, line 62) `int bearer_set_name(Bearer *b, const char *name);`
  - `bearer_get_by_path` (function, line 64) `int bearer_get_by_path(Manager *manager, const char *path, Modem **ret_modem, Bearer **ret_bearer);`
  - `link_get_bearer` (function, line 65) `int link_get_bearer(Link *link, Bearer **ret);`
  - `link_dhcp_enabled_by_bearer` (function, line 67) `int link_dhcp_enabled_by_bearer(Link *link, int family);`
  - `link_apply_bearer` (function, line 69) `int link_apply_bearer(Link *link);`
  - `bearer_update_link` (function, line 70) `int bearer_update_link(Bearer *b);`
  - `bearer_drop` (function, line 71) `void bearer_drop(Bearer *b);`
  - `modem_new` (function, line 73) `int modem_new(Manager *m, const char *path, Modem **ret);`
  - `modem_free` (function, line 74) `Modem* modem_free(Modem *modem);`
  - `modem_get_by_path` (function, line 77) `int modem_get_by_path(Manager *m, const char *path, Modem **ret);`
  - `link_get_modem` (function, line 78) `int link_get_modem(Link *link, Modem **ret);`
- Depends on: `src/basic/in-addr-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-wwan-bus.h`, `src/shared/conf-parser-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-state-file.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`

## src/network/networkd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 22) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/capability-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/network/networkd-conf.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-serialize.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`

## src/network/test-network-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 22) `int main(int argc, char **argv)`
- Depends on: `src/include/override/net/if.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd-network/ndisc-internal.h`, `src/network/netdev/tunnel.h`, `src/network/networkd-dns.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-radv.h`, `src/network/networkd-sysctl.h`, `src/shared/bond-util.h`, `src/shared/ethtool-util.h`, `src/shared/ipvlan-util.h`, `src/shared/macvlan-util.h`, `src/shared/test-tables.h`, `src/shared/tests.h`, `src/systemd/sd-dhcp-lease.h`

## src/network/test-network.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 15) `TEST(deserialize_in_addr)`
  - `TEST` (function, line 44) `TEST(deserialize_dhcp_routes)`
  - `test_route_tables_one` (function, line 89) `static void test_route_tables_one(Manager *manager, const char *name, uint32_t number)`
  - `TEST` (function, line 115) `TEST(route_tables)`
  - `TEST` (function, line 153) `TEST(manager_enumerate)`
  - `TEST` (function, line 167) `TEST(dhcp_hostname_shorten_overlong)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/network-internal.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/shared/hostname-setup.h`, `src/shared/tests.h`

## src/network/test-networkd-address.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_FORMAT_LIFETIME_one` (function, line 7) `static void test_FORMAT_LIFETIME_one(usec_t lifetime, const char *expected)`
  - `TEST` (function, line 15) `TEST(FORMAT_LIFETIME)`
- Depends on: `src/basic/time-util.h`, `src/network/networkd-address.h`, `src/shared/tests.h`

## src/network/test-networkd-conf.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_config_parse_duid_type_one` (function, line 15) `static void test_config_parse_duid_type_one(const char *rvalue, DUIDType expected, usec_t expecte...`
  - `TEST` (function, line 24) `TEST(config_parse_duid_type)`
  - `test_config_parse_duid_rawdata_one` (function, line 38) `static void test_config_parse_duid_rawdata_one(const char *rvalue, const DUID* expected)`
  - `test_config_parse_ether_addr_one` (function, line 50) `static void test_config_parse_ether_addr_one(const char *rvalue, const struct ether_addr* expected)`
  - `test_config_parse_ether_addrs_one` (function, line 61) `static void test_config_parse_ether_addrs_one(const char *rvalue, const struct ether_addr* list, ...`
  - `TEST` (function, line 107) `TEST(config_parse_duid_rawdata)`
  - `test_config_parse_duid_rawdata_one` (function, line 108) `test_config_parse_duid_rawdata_one("", &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 109) `test_config_parse_duid_rawdata_one("00:11:22:33:44:55:66:77",
                                   ...`
  - `test_config_parse_duid_rawdata_one` (function, line 111) `test_config_parse_duid_rawdata_one("00:11:22:",
                                           &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 113) `test_config_parse_duid_rawdata_one("000:11:22", &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 114) `test_config_parse_duid_rawdata_one("00:111:22", &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 115) `test_config_parse_duid_rawdata_one("0:1:2:3:4:5:6:7",
                                           ...`
  - `test_config_parse_duid_rawdata_one` (function, line 117) `test_config_parse_duid_rawdata_one("11::", &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 118) `test_config_parse_duid_rawdata_one("abcdef", &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 119) `test_config_parse_duid_rawdata_one(STR_TOO_LONG, &(DUID)`
  - `test_config_parse_duid_rawdata_one` (function, line 120) `test_config_parse_duid_rawdata_one(STR_OK, &(DUID)`
  - `TEST` (function, line 123) `TEST(config_parse_ether_addr)`
  - `test_config_parse_address_one` (function, line 187) `static void test_config_parse_address_one(const char *rvalue, int family, unsigned n_addresses, c...`
  - `TEST` (function, line 213) `TEST(config_parse_address)`
  - `test_config_parse_address_one` (function, line 217) `test_config_parse_address_one("1.2.3.4", AF_INET, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 218) `test_config_parse_address_one("1.2.3.4/0", AF_INET, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 219) `test_config_parse_address_one("1.2.3.4/1", AF_INET, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 220) `test_config_parse_address_one("1.2.3.4/2", AF_INET, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 221) `test_config_parse_address_one("1.2.3.4/32", AF_INET, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 228) `test_config_parse_address_one("::1", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 229) `test_config_parse_address_one("::1/0", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 230) `test_config_parse_address_one("::1/1", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 231) `test_config_parse_address_one("::1/2", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 232) `test_config_parse_address_one("::1/32", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 233) `test_config_parse_address_one("::1/33", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 234) `test_config_parse_address_one("::1/64", AF_INET6, 1, &(union in_addr_union)`
  - `test_config_parse_address_one` (function, line 235) `test_config_parse_address_one("::1/128", AF_INET6, 1, &(union in_addr_union)`
  - `TEST` (function, line 240) `TEST(config_parse_match_ifnames)`
  - `TEST` (function, line 250) `TEST(config_parse_match_strv)`
  - `parse_mpr` (function, line 268) `static int parse_mpr(const char *rvalue, OrderedSet **nexthops)`
  - `test_config_parse_multipath_route_one` (function, line 273) `static void test_config_parse_multipath_route_one(const char *rvalue, int expected_ret, size_t ex...`
  - `test_config_parse_multipath_route_verify` (function, line 280) `static void test_config_parse_multipath_route_verify(
                const char *rvalue,
       ...`
  - `TEST` (function, line 310) `TEST(config_parse_multipath_route)`
  - `STR_OK` (macro, line 76) `#define STR_OK`
  - `STR_TOO_LONG` (macro, line 85) `#define STR_TOO_LONG`
  - `BYTES_OK` (macro, line 96) `#define BYTES_OK`
- Depends on: `src/basic/hexdecoct.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/network/networkd-address.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-route-nexthop.h`, `src/shared/conf-parser.h`, `src/shared/net-condition.h`, `src/shared/tests.h`

## src/network/test-networkd-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(network_config_state_to_string_alloc)`
- Depends on: `src/network/networkd-util.h`, `src/shared/tests.h`
