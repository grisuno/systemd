# Subsystem: network

## src/network/fuzz-netdev-parser.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 16) `fuzz_setup_logging();`
  - `assert_se` (function, line 18) `assert_se(fmkostemp_safe(netdev_config, "r+", &f) == 0);`
  - `fflush` (function, line 22) `fflush(f);`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/network/networkd-manager.h`

## src/network/fuzz-network-parser.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 15) `fuzz_setup_logging();`
  - `assert_se` (function, line 17) `assert_se(fmkostemp_safe(network_config, "r+", &f) == 0);`
  - `fflush` (function, line 21) `fflush(f);`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/network/networkd-manager.h`

## src/network/networkctl-address-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_address_labels` (function, line 12) `static int dump_address_labels(sd_netlink *rtnl)`
  - `verb_list_address_labels` (function, line 91) `int verb_list_address_labels(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 18) `assert(rtnl);`
  - `assert_se` (function, line 43) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `log_error_errno` (function, line 58) `log_error_errno(r, "Failed to get netlink message, ignoring: %m");`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/network/networkctl-address-label.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-address-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_address_labels` (function, line 5) `int verb_list_address_labels(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-address-label.c`, `src/network/networkctl.c`

## src/network/networkctl-config-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ReloadFlags` (enum, line 35)
  - `LinkConfigType` (enum, line 40)
  - `get_config_files_by_name` (function, line 55) `static int get_config_files_by_name(
                const char *name,
                bool allow...`
  - `STRV_FOREACH` (function, line 67) `STRV_FOREACH(i, NETWORK_DIRS)`
  - `get_dropin_by_name` (function, line 120) `static int get_dropin_by_name(
                const char *name,
                char * const *dr...`
  - `STRV_FOREACH` (function, line 128) `STRV_FOREACH(i, dropins)
                if (path_equal_filename(*i, name))`
  - `get_network_files_by_link` (function, line 144) `static int get_network_files_by_link(
                const char *link,
                int ifind...`
  - `get_netdev_files_by_link` (function, line 177) `static int get_netdev_files_by_link(
                const char *link,
                int ifinde...`
  - `get_link_files_by_link` (function, line 210) `static int get_link_files_by_link(const char *link, bool ignore_missing, char **ret_path, char **...`
  - `get_config_files_by_link_config` (function, line 251) `static int get_config_files_by_link_config(
                const char *ifname,
                L...`
  - `parse_link_config` (function, line 288) `static int parse_link_config(const char *link_config, char **ret_ifname, LinkConfigType *ret_type)`
  - `add_config_to_edit` (function, line 322) `static int add_config_to_edit(
                EditFileContext *context,
                const ch...`
  - `reload_daemons` (function, line 392) `static int reload_daemons(ReloadFlags flags)`
  - `verb_edit` (function, line 419) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 443) `STRV_FOREACH(name, args)`
  - `cat_files_by_link_one` (function, line 519) `static int cat_files_by_link_one(
                const char *ifname,
                LinkConfigT...`
  - `cat_files_by_link_config` (function, line 553) `static int cat_files_by_link_config(const char *link_config, sd_netlink **rtnl, bool *first)`
  - `verb_cat` (function, line 579) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 591) `STRV_FOREACH(name, args)`
  - `verb_mask` (function, line 632) `int verb_mask(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 640) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `verb_unmask` (function, line 696) `int verb_unmask(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 700) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 53) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(link_config_type, LinkConfigType);`
  - `assert` (function, line 64) `assert(filename_is_valid(name));`
  - `assert_not_reached` (function, line 283) `else assert_not_reached();`
  - `edit_files_add` (function, line 389) `return edit_files_add(context, dropin_path, old_dropin, comment_paths);`
  - `log_debug` (function, line 403) `log_debug("System is not booted with systemd or is running in chroot, skipping reload.");`
  - `RET_GATHER` (function, line 413) `else RET_GATHER(ret, reload_networkd());`
  - `log_error_errno` (function, line 484) `else return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Network config of unknown type: %s", *name);`
  - `pager_open` (function, line 584) `pager_open(arg_pager_flags);`
  - `log_info` (function, line 691) `log_info("Successfully created symlink '%s' to /dev/null.", symlink_path);`
  - `log_debug_errno` (function, line 717) `log_debug_errno(r, "Network configuration '%s' doesn't exist, skipping.", *name);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkctl-config-file.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/edit-util.h`, `src/shared/mkdir-label.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/selinux-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-device.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/networkctl-config-file.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_edit` (function, line 5) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_cat` (function, line 7) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_mask` (function, line 8) `int verb_mask(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_unmask` (function, line 10) `int verb_unmask(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-config-file.c`, `src/network/networkctl.c`

## src/network/networkctl-description.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_manager_description` (function, line 15) `static int dump_manager_description(sd_varlink *vl)`
  - `dump_link_description` (function, line 31) `static int dump_link_description(sd_varlink *vl, char * const *patterns)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 48) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(v, "Interfaces"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 63) `JSON_VARIANT_ARRAY_FOREACH(a, sd_json_variant_by_key(i, "AlternativeNames"))
                    ...`
  - `dump_description` (function, line 98) `int dump_description(int argc, char *argv[])`
  - `assert` (function, line 19) `assert(vl);`
  - `xsprintf` (function, line 57) `xsprintf(ifindex_str, "%" PRIi64, index);`
  - `sd_json_variant_dump` (function, line 75) `sd_json_variant_dump(i, arg_json_format_flags, NULL, NULL);`
  - `log_error_errno` (function, line 88) `else return log_error_errno(SYNTHETIC_ERRNO(ENODEV), "Interface \"%s\" not found.", patterns[pos]);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/systemd/sd-varlink.h`

## src/network/networkctl-description.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_description` (function, line 3) `int dump_description(int argc, char *argv[]);`
- Imported by: `src/network/networkctl-description.c`, `src/network/networkctl-list.c`, `src/network/networkctl-status-link.c`

## src/network/networkctl-dump-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_list` (function, line 18) `int dump_list(Table *table, const char *key, char * const *l)`
  - `ieee_oui` (function, line 38) `int ieee_oui(sd_hwdb *hwdb, const struct ether_addr *mac, char **ret)`
  - `get_gateway_description` (function, line 67) `static int get_gateway_description(
                sd_netlink *rtnl,
                sd_hwdb *hw...`
  - `dump_gateways` (function, line 176) `int dump_gateways(sd_netlink *rtnl, sd_hwdb *hwdb, Table *table, int ifindex)`
  - `FOREACH_ARRAY` (function, line 188) `FOREACH_ARRAY(local, local_addrs, n)`
  - `dump_addresses` (function, line 210) `int dump_addresses(
                sd_netlink *rtnl,
                sd_dhcp_lease *lease,
     ...`
  - `FOREACH_ARRAY` (function, line 231) `FOREACH_ARRAY(local, local_addrs, n)`
  - `assert` (function, line 21) `assert(table);`
  - `xsprintf` (function, line 52) `xsprintf(modalias, "OUI:" ETHER_ADDR_FORMAT_STR, ETHER_ADDR_FORMAT_VAL(*mac));`
  - `log_error_errno` (function, line 105) `log_error_errno(r, "Failed to get netlink message, ignoring: %m");`
  - `log_error` (function, line 116) `log_error("Got unexpected netlink message type %u, ignoring.", type);`
  - `assert_not_reached` (function, line 155) `default: assert_not_reached();`
  - `IN_ADDR_TO_STRING` (function, line 198) `IN_ADDR_TO_STRING(local->family, &local->address), description ? " (" : "", strempty(description), description ? ")" : "", ifindex <= 0 ? " on " : "", ifindex <= 0 ? FORMAT_IFNAME_FULL(local->ifindex,`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/format-ifname.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkctl-dump-util.h`, `src/shared/format-table.h`, `src/shared/local-addresses.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-hwdb.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-dump-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_list` (function, line 5) `int dump_list(Table *table, const char *key, char * const *l);`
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
  - `get_output_flags` (function, line 13) `static OutputFlags get_output_flags(void)`
  - `show_logs` (function, line 20) `int show_logs(int ifindex, const char *ifname)`
  - `assert` (function, line 24) `assert(ifindex == 0 || ifname);`
  - `show_journal` (function, line 57) `return show_journal( stdout, j, OUTPUT_SHORT, 0, 0, arg_lines, get_output_flags() | OUTPUT_BEGIN_NEWLINE, NULL);`
- Depends on: `src/basic/ansi-color.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/network/networkctl-journal.h`, `src/network/networkctl.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/systemd/sd-journal.h`

## src/network/networkctl-journal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `show_logs` (function, line 3) `int show_logs(int ifindex, const char *ifname);`
- Imported by: `src/network/networkctl-journal.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`

## src/network/networkctl-link-info.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_info_array_free` (function, line 24) `LinkInfo* link_info_array_free(LinkInfo *array)`
  - `link_info_compare` (function, line 37) `static int link_info_compare(const LinkInfo *a, const LinkInfo *b)`
  - `decode_netdev` (function, line 41) `static int decode_netdev(sd_netlink_message *m, LinkInfo *info)`
  - `decode_link` (function, line 157) `static int decode_link(
                sd_netlink_message *m,
                LinkInfo *info,
  ...`
  - `STRV_FOREACH` (function, line 201) `STRV_FOREACH(p, altnames)
                                if (strv_fnmatch_full(patterns, *p, 0, ...`
  - `acquire_link_bitrates` (function, line 280) `static int acquire_link_bitrates(LinkInfo *link)`
  - `acquire_ether_link_info` (function, line 308) `static void acquire_ether_link_info(int *fd, LinkInfo *link)`
  - `acquire_wlan_link_info` (function, line 321) `static void acquire_wlan_link_info(LinkInfo *link)`
  - `acquire_link_info` (function, line 354) `int acquire_link_info(sd_varlink *vl, sd_netlink *rtnl, char * const *patterns, LinkInfo **ret)`
  - `sd_device_unref` (function, line 27) `sd_device_unref(array[i].sd_device);`
  - `sd_json_variant_unref` (function, line 28) `sd_json_variant_unref(array[i].description);`
  - `free` (function, line 29) `free(array[i].netdev_kind);`
  - `strv_free` (function, line 32) `strv_free(array[i].alternative_names);`
  - `mfree` (function, line 34) `return mfree(array);`
  - `CMP` (function, line 39) `return CMP(a->ifindex, b->ifindex);`
  - `assert` (function, line 44) `assert(m);`
  - `xsprintf` (function, line 196) `xsprintf(str, "%i", ifindex);`
  - `strscpy` (function, line 217) `strscpy(info->name, sizeof info->name, name);`
  - `ethtool_get_permanent_hw_addr` (function, line 228) `ethtool_get_permanent_hw_addr(NULL, info->name, &info->permanent_hw_address) >= 0) && !hw_addr_is_null(&info->permanent_hw_address) && !hw_addr_equal(&info->permanent_hw_address, &info->hw_address);`
  - `log_debug_errno` (function, line 336) `log_debug_errno(r, "Failed to open generic netlink socket: %m");`
  - `log_error_errno` (function, line 417) `else return log_error_errno(SYNTHETIC_ERRNO(ENODEV), "Interface \"%s\" not found.", patterns[pos]);`
  - `typesafe_qsort` (function, line 421) `typesafe_qsort(links, c, link_info_compare);`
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
  - `link_info_array_free` (function, line 133) `LinkInfo* link_info_array_free(LinkInfo *array);`
  - `acquire_link_info` (function, line 136) `int acquire_link_info(sd_varlink *vl, sd_netlink *rtnl, char * const *patterns, LinkInfo **ret);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/nl80211.h`, `src/shared/ethtool-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-link-info.c`, `src/network/networkctl-list.c`, `src/network/networkctl-status-link.c`

## src/network/networkctl-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_list_links` (function, line 14) `int verb_list_links(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 54) `FOREACH_ARRAY(link, links, c)`
  - `pager_open` (function, line 33) `pager_open(arg_pager_flags);`
  - `table_set_header` (function, line 42) `table_set_header(table, arg_legend);`
  - `table_set_ersatz_string` (function, line 44) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `assert_se` (function, line 45) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `operational_state_to_color` (function, line 61) `operational_state_to_color(link->name, operational_state, &on_color_operational, NULL);`
  - `setup_state_to_color` (function, line 64) `setup_state_to_color(setup_state, &on_color_setup, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-link-info.h`, `src/network/networkctl-list.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/shared/netif-util.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`

## src/network/networkctl-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_links` (function, line 5) `int verb_list_links(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `interface_info_done` (function, line 23) `static void interface_info_done(InterfaceInfo *p)`
  - `dump_lldp_neighbors` (function, line 60) `int dump_lldp_neighbors(sd_varlink *vl, Table *table, int ifindex)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 79) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 90) `JSON_VARIANT_ARRAY_FOREACH(neighbor, info.v)`
  - `lldp_capabilities_to_string` (function, line 113) `static char* lldp_capabilities_to_string(uint64_t x)`
  - `lldp_capabilities_legend` (function, line 131) `static void lldp_capabilities_legend(uint16_t x)`
  - `interface_match_pattern` (function, line 163) `static bool interface_match_pattern(const InterfaceInfo *info, char * const *patterns)`
  - `dump_lldp_neighbors_json` (function, line 184) `static int dump_lldp_neighbors_json(sd_json_variant *reply, char * const *patterns)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 197) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `verb_link_lldp_status` (function, line 221) `int verb_link_lldp_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 268) `JSON_VARIANT_ARRAY_FOREACH(i, sd_json_variant_by_key(reply, "Neighbors"))`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 279) `JSON_VARIANT_ARRAY_FOREACH(neighbor, info.v)`
  - `strv_free` (function, line 27) `strv_free(p->altnames);`
  - `sd_json_variant_unref` (function, line 29) `sd_json_variant_unref(p->v);`
  - `assert` (function, line 65) `assert(vl);`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 74) `SD_JSON_BUILD_PAIR_INTEGER("InterfaceIndex", ifindex));`
  - `strna` (function, line 98) `strna(neighbor_info.system_name), isempty(neighbor_info.system_description) ? "" : " (", strempty(neighbor_info.system_description), isempty(neighbor_info.system_description) ? "" : ")", strna(neighbo`
  - `dump_list` (function, line 110) `return dump_list(table, "Connected To", buf);`
  - `printf` (function, line 150) `printf("\nCapability Flags:\n");`
  - `puts` (function, line 161) `puts("");`
  - `xsprintf` (function, line 174) `xsprintf(str, "%i", info->ifindex);`
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 214) `SD_JSON_BUILD_PAIR_CONDITION(sd_json_variant_is_blank_array(array), "Neighbors", SD_JSON_BUILD_EMPTY_ARRAY), SD_JSON_BUILD_PAIR_CONDITION(!sd_json_variant_is_blank_array(array), "Neighbors", SD_JSON_B`
  - `sd_json_variant_dump` (function, line 218) `return sd_json_variant_dump(v, arg_json_format_flags, NULL, NULL);`
  - `pager_open` (function, line 241) `pager_open(arg_pager_flags);`
  - `table_set_header` (function, line 257) `table_set_header(table, arg_legend);`
  - `table_set_ersatz_string` (function, line 259) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `table_set_sort` (function, line 260) `table_set_sort(table, (size_t) 0, (size_t) 2);`
  - `table_hide_column_from_display` (function, line 261) `table_hide_column_from_display(table, (size_t) 0);`
  - `assert_se` (function, line 264) `assert_se(cell = table_get_cell(table, 0, 7));`
  - `table_set_minimum_width` (function, line 265) `table_set_minimum_width(table, cell, 11);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`

## src/network/networkctl-lldp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dump_lldp_neighbors` (function, line 5) `int dump_lldp_neighbors(sd_varlink *vl, Table *table, int ifindex);`
  - `verb_link_lldp_status` (function, line 7) `int verb_link_lldp_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl.c`

## src/network/networkctl-misc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LinkVarlinkAction` (struct, line 78)
  - `parse_interfaces` (function, line 20) `static int parse_interfaces(sd_netlink **rtnl, char *argv[], OrderedSet **ret)`
  - `STRV_FOREACH` (function, line 30) `STRV_FOREACH(s, strv_skip(argv, 1))`
  - `verb_link_delete` (function, line 45) `int verb_link_delete(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `ORDERED_SET_FOREACH` (function, line 56) `ORDERED_SET_FOREACH(p, indexes)`
  - `verb_link_varlink_simple_method` (function, line 74) `int verb_link_varlink_simple_method(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ELEMENT` (function, line 94) `FOREACH_ELEMENT(i, link_varlink_action_table)
                if (streq(argv[0], i->verb))`
  - `verb_reload` (function, line 124) `int verb_reload(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_persistent_storage` (function, line 128) `int verb_persistent_storage(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 25) `assert(ret);`
  - `RET_GATHER` (function, line 66) `RET_GATHER(ret, r);`
  - `log_error_errno` (function, line 67) `log_error_errno(r, "Failed to delete interface %s: %m", FORMAT_IFNAME_FULL(index, FORMAT_IFNAME_IFINDEX));`
  - `reload_networkd` (function, line 126) `return reload_networkd();`
  - `TAKE_FD` (function, line 153) `TAKE_FD(fd);`
  - `varlink_callbo_and_log` (function, line 156) `return varlink_callbo_and_log( vl, "io.systemd.Network.SetPersistentStorage", /* reply= */ NULL, SD_JSON_BUILD_PAIR_BOOLEAN("Ready", ready));`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-ifname.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-misc.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bus-util.h`, `src/shared/polkit-agent.h`, `src/systemd/sd-netlink.h`

## src/network/networkctl-misc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_link_delete` (function, line 5) `int verb_link_delete(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `lease_info_done` (function, line 46) `static void lease_info_done(LeaseInfo *p)`
  - `dump_dhcp_leases` (function, line 52) `static int dump_dhcp_leases(Table *table, const char *prefix, const LinkInfo *link)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 75) `JSON_VARIANT_ARRAY_FOREACH(lease, leases)`
  - `dump_ifindexes` (function, line 103) `static int dump_ifindexes(Table *table, const char *prefix, const int *ifindexes)`
  - `dump_statistics` (function, line 140) `static int dump_statistics(Table *table, const LinkInfo *info)`
  - `dump_hw_address` (function, line 166) `static int dump_hw_address(Table *table, sd_hwdb *hwdb, const char *field, const struct hw_addr_d...`
  - `table_add_string_line` (function, line 192) `static int table_add_string_line(Table *table, const char *key, const char *value)`
  - `format_config_files` (function, line 210) `static int format_config_files(char ***files, const char *main_config)`
  - `STRV_FOREACH` (function, line 213) `STRV_FOREACH(d, *files)`
  - `link_status_one` (function, line 230) `static int link_status_one(
                sd_netlink *rtnl,
                sd_hwdb *hwdb,
    ...`
  - `verb_link_status` (function, line 909) `int verb_link_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 947) `FOREACH_ARRAY(i, links, c)`
  - `assert` (function, line 48) `assert(p);`
  - `iovec_done` (function, line 49) `iovec_done(&p->client_id);`
  - `strempty` (function, line 89) `strempty(client_id), client_id ? ")" : "");`
  - `dump_list` (function, line 100) `return dump_list(table, prefix, buf);`
  - `DUMP_STATS_ONE` (function, line 152) `DUMP_STATS_ONE("Rx Packets", rx_packets);`
  - `HW_ADDR_TO_STR` (function, line 183) `HW_ADDR_TO_STR(addr), description ? " (" : "", strempty(description), description ? ")" : "");`
  - `free_and_replace` (function, line 221) `free_and_replace(*d, s);`
  - `operational_state_to_color` (function, line 253) `operational_state_to_color(info->name, operational_state, &on_color_operational, &off_color_operational);`
  - `online_state_to_color` (function, line 256) `online_state_to_color(online_state, &on_color_online, NULL);`
  - `setup_state_to_color` (function, line 259) `setup_state_to_color(setup_state, &on_color_setup, &off_color_setup);`
  - `xsprintf` (function, line 297) `xsprintf(lease_file, "/run/systemd/netif/leases/%i", info->ifindex);`
  - `strv_sort` (function, line 374) `strv_sort(info->alternative_names);`
  - `strcpy` (function, line 569) `else strcpy(ttl, "auto");`
  - `ipvlan_mode_to_string` (function, line 712) `ipvlan_mode_to_string(info->ipvlan_mode), p);`
  - `strnull` (function, line 728) `strnull(esc), ETHER_ADDR_TO_STR(&info->bssid));`
  - `FORMAT_BYTES_FULL` (function, line 740) `FORMAT_BYTES_FULL(info->tx_bitrate, 0), FORMAT_BYTES_FULL(info->rx_bitrate, 0));`
  - `printf` (function, line 899) `printf("%s%s%s %d: %s\n", on_color_operational, glyph(GLYPH_BLACK_CIRCLE), off_color_operational, info->ifindex, info->name);`
  - `show_logs` (function, line 906) `return show_logs(info->ifindex, info->name);`
  - `pager_open` (function, line 920) `pager_open(arg_pager_flags);`
  - `RET_GATHER` (function, line 950) `RET_GATHER(r, link_status_one(rtnl, hwdb, vl, i));`
  - `DUMP_STATS_ONE` (macro, line 128) `#define DUMP_STATS_ONE(name, val_name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd-network/network-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkctl-description.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-journal.h`, `src/network/networkctl-link-info.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-status-link.h`, `src/network/networkctl-status-system.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bond-util.h`, `src/shared/bridge-util.h`, `src/shared/format-table.h`, `src/shared/geneve-util.h`, `src/shared/ipvlan-util.h`, `src/shared/macvlan-util.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-dhcp-client-id.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-hwdb.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-network.h`, `src/systemd/sd-varlink.h`

## src/network/networkctl-status-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_link_status` (function, line 5) `int verb_link_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-status-link.c`, `src/network/networkctl.c`

## src/network/networkctl-status-system.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ifindex_str_compare_func` (function, line 18) `static int ifindex_str_compare_func(char * const *a, char * const *b)`
  - `get_netifs` (function, line 32) `static int get_netifs(char **ret)`
  - `system_status` (function, line 57) `int system_status(sd_netlink *rtnl, sd_hwdb *hwdb)`
  - `strcmp_ptr` (function, line 29) `return strcmp_ptr(*a, *b);`
  - `assert` (function, line 37) `assert(ret);`
  - `typesafe_qsort` (function, line 47) `typesafe_qsort(netifs, strv_length(netifs), ifindex_str_compare_func);`
  - `operational_state_to_color` (function, line 68) `operational_state_to_color(NULL, operational_state, &on_color_operational, &off_color_operational);`
  - `online_state_to_color` (function, line 71) `online_state_to_color(online_state, &on_color_online, NULL);`
  - `printf` (function, line 121) `printf("%s%s%s Interfaces: %s\n", on_color_operational, glyph(GLYPH_BLACK_CIRCLE), off_color_operational, strna(netifs_joined));`
  - `show_logs` (function, line 129) `return show_logs(0, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkctl-dump-util.h`, `src/network/networkctl-journal.h`, `src/network/networkctl-status-system.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/format-table.h`, `src/systemd/sd-network.h`

## src/network/networkctl-status-system.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `system_status` (function, line 5) `int system_status(sd_netlink *rtnl, sd_hwdb *hwdb);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`

## src/network/networkctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_connect_networkd` (function, line 15) `int varlink_connect_networkd(sd_varlink **ret_varlink)`
  - `reload_networkd` (function, line 62) `int reload_networkd(void)`
  - `reload_udevd` (function, line 79) `int reload_udevd(void)`
  - `networkd_is_running` (function, line 96) `bool networkd_is_running(void)`
  - `operational_state_to_color` (function, line 115) `void operational_state_to_color(const char *name, const char *state, const char **on, const char ...`
  - `setup_state_to_color` (function, line 135) `void setup_state_to_color(const char *state, const char **on, const char **off)`
  - `online_state_to_color` (function, line 159) `void online_state_to_color(const char *state, const char **on, const char **off)`
  - `acquire_link_description` (function, line 178) `int acquire_link_description(sd_varlink *vl, int ifindex, sd_json_variant **ret)`
  - `json_variant_find_object` (function, line 198) `int json_variant_find_object(sd_json_variant *v, char * const *object_names, sd_json_variant **ret)`
  - `STRV_FOREACH` (function, line 205) `STRV_FOREACH(name, object_names)`
  - `varlink_callbo_and_log` (function, line 72) `return varlink_callbo_and_log( vl, "io.systemd.service.Reload", /* reply= */ NULL, SD_JSON_BUILD_PAIR_BOOLEAN("allowInteractiveAuthentication", arg_ask_password));`
  - `log_debug` (function, line 86) `log_debug("systemd-udevd is not running, skipping reload.");`
  - `varlink_call_and_log` (function, line 93) `return varlink_call_and_log(vl, "io.systemd.service.Reload", /* parameters= */ NULL, /* reply= */ NULL);`
  - `assert` (function, line 181) `assert(vl);`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 191) `SD_JSON_BUILD_PAIR_INTEGER("InterfaceIndex", ifindex));`
- Depends on: `src/basic/ansi-color.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkctl-util.h`, `src/network/networkctl.h`, `src/shared/bus-util.h`, `src/shared/polkit-agent.h`

## src/network/networkctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_connect_networkd` (function, line 5) `int varlink_connect_networkd(sd_varlink **ret_varlink);`
  - `reload_networkd` (function, line 7) `int reload_networkd(void);`
  - `reload_udevd` (function, line 8) `int reload_udevd(void);`
  - `networkd_is_running` (function, line 9) `bool networkd_is_running(void);`
  - `operational_state_to_color` (function, line 10) `void operational_state_to_color(const char *name, const char *state, const char **on, const char **off);`
  - `setup_state_to_color` (function, line 12) `void setup_state_to_color(const char *state, const char **on, const char **off);`
  - `online_state_to_color` (function, line 13) `void online_state_to_color(const char *state, const char **on, const char **off);`
  - `acquire_link_description` (function, line 14) `int acquire_link_description(sd_varlink *vl, int ifindex, sd_json_variant **ret);`
  - `json_variant_find_object` (function, line 16) `int json_variant_find_object(sd_json_variant *v, char * const *object_names, sd_json_variant **ret);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-list.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`

## src/network/networkctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 40) `static int help(void)`
  - `parse_argv` (function, line 94) `static int parse_argv(int argc, char *argv[])`
  - `networkctl_main` (function, line 223) `static int networkctl_main(int argc, char *argv[])`
  - `run` (function, line 247) `static int run(int argc, char* argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 38) `STATIC_DESTRUCTOR_REGISTER(arg_drop_in, freep);`
  - `printf` (function, line 48) `printf("%s [OPTIONS...] COMMAND\n\n" "%sQuery and control the networking subsystem.%s\n" "\nCommands:\n" " list [PATTERN...] List links\n" " status [PATTERN...] Show link status\n" " lldp [PATTERN...]`
  - `assert` (function, line 127) `assert(argc >= 0);`
  - `version` (function, line 137) `case ARG_VERSION: return version();`
  - `free_and_replace` (function, line 175) `free_and_replace(arg_drop_in, conf);`
  - `assert_not_reached` (function, line 215) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 244) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 250) `log_setup();`
  - `journal_browse_prepare` (function, line 256) `journal_browse_prepare();`
  - `DEFINE_MAIN_FUNCTION` (function, line 261) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/network/networkctl-address-label.h`, `src/network/networkctl-config-file.h`, `src/network/networkctl-list.h`, `src/network/networkctl-lldp.h`, `src/network/networkctl-misc.h`, `src/network/networkctl-status-link.h`, `src/network/networkctl.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`

## src/network/networkctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_pager_flags` (variable, line 6) `extern PagerFlags arg_pager_flags;`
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
  - `ipv6_token_hash_func` (function, line 50) `static void ipv6_token_hash_func(const IPv6Token *p, struct siphash *state)`
  - `ipv6_token_compare_func` (function, line 56) `static int ipv6_token_compare_func(const IPv6Token *a, const IPv6Token *b)`
  - `ipv6_token_new` (function, line 86) `static int ipv6_token_new(AddressGenerationType type, const struct in6_addr *addr, const sd_id128...`
  - `ipv6_token_add` (function, line 109) `static int ipv6_token_add(Set **tokens, AddressGenerationType type, const struct in6_addr *addr, ...`
  - `ipv6_token_put_by_addr` (function, line 122) `static int ipv6_token_put_by_addr(Hashmap **tokens_by_address, const struct in6_addr *addr, IPv6T...`
  - `ipv6_token_type_put_by_addr` (function, line 145) `static int ipv6_token_type_put_by_addr(Hashmap **tokens_by_addr, const struct in6_addr *addr, Add...`
  - `generate_eui64_address` (function, line 159) `static int generate_eui64_address(const Link *link, const struct in6_addr *prefix, struct in6_add...`
  - `stable_private_address_is_valid` (function, line 192) `static bool stable_private_address_is_valid(const struct in6_addr *addr)`
  - `generate_stable_private_address_one` (function, line 209) `static void generate_stable_private_address_one(
                Link *link,
                cons...`
  - `generate_stable_private_address` (function, line 248) `static int generate_stable_private_address(
                Link *link,
                const sd_...`
  - `generate_addresses` (function, line 308) `static int generate_addresses(
                Link *link,
                Set *tokens,
         ...`
  - `SET_FOREACH` (function, line 330) `SET_FOREACH(j, tokens)`
  - `dhcp_pd_generate_addresses` (function, line 383) `int dhcp_pd_generate_addresses(Link *link, const struct in6_addr *prefix, Hashmap **ret)`
  - `ndisc_generate_addresses` (function, line 387) `int ndisc_generate_addresses(Link *link, const struct in6_addr *prefix, uint8_t prefixlen, Hashma...`
  - `radv_generate_addresses` (function, line 391) `int radv_generate_addresses(Link *link, Set *tokens, const struct in6_addr *prefix, uint8_t prefi...`
  - `regenerate_address` (function, line 395) `int regenerate_address(Address *address, Link *link)`
  - `config_parse_address_generation_type` (function, line 428) `int config_parse_address_generation_type(
                const char *unit,
                const...`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 47) `DEFINE_TRIVIAL_REF_UNREF_FUNC(IPv6Token, ipv6_token, mfree);`
  - `siphash24_compress_typesafe` (function, line 52) `siphash24_compress_typesafe(p->type, state);`
  - `id128_hash_func` (function, line 54) `id128_hash_func(&p->secret_key, state);`
  - `id128_compare_func` (function, line 67) `return id128_compare_func(&a->secret_key, &b->secret_key);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 70) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( ipv6_token_hash_ops, IPv6Token, ipv6_token_hash_func, ipv6_token_compare_func, ipv6_token_unref);`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 77) `DEFINE_PRIVATE_HASH_OPS_FULL( ipv6_token_by_addr_hash_ops, struct in6_addr, in6_addr_hash_func, in6_addr_compare_func, free, IPv6Token, ipv6_token_unref);`
  - `assert` (function, line 89) `assert(type >= 0 && type < _ADDRESS_GENERATION_TYPE_MAX);`
  - `set_ensure_consume` (function, line 119) `return set_ensure_consume(tokens, &ipv6_token_hash_ops, p);`
  - `TAKE_PTR` (function, line 140) `TAKE_PTR(copy);`
  - `ipv6_token_ref` (function, line 142) `ipv6_token_ref(token);`
  - `memcpy` (function, line 164) `memcpy(ret->s6_addr, prefix, 8);`
  - `log_link_debug_errno` (function, line 183) `default: return log_link_debug_errno(link, SYNTHETIC_ERRNO(EINVAL), "Token=eui64 is not supported for interface type %s, ignoring.", strna(arphrd_to_name(link->iftype)));`
  - `siphash24_init` (function, line 227) `siphash24_init(&state, secret_key->bytes);`
  - `siphash24_compress` (function, line 229) `siphash24_compress(prefix, 8, &state);`
  - `siphash24_compress_string` (function, line 231) `siphash24_compress_string(link->ifname, &state);`
  - `in6_addr_mask` (function, line 329) `in6_addr_mask(&masked, prefixlen);`
  - `assert_not_reached` (function, line 351) `default: assert_not_reached();`
  - `log_syntax` (function, line 480) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Invalid IPv6 token mode in %s=, ignoring assignment: %s", lvalue, rvalue);`
  - `memzero` (function, line 525) `memzero(buffer.in6.s6_addr, 8);`
  - `DAD_CONFLICTS_IDGEN_RETRIES_RFC7217` (macro, line 18) `#define DAD_CONFLICTS_IDGEN_RETRIES_RFC7217`
  - `SUBNET_ROUTER_ANYCAST_ADDRESS` (macro, line 22) `#define SUBNET_ROUTER_ANYCAST_ADDRESS`
  - `SUBNET_ROUTER_ANYCAST_PREFIXLEN` (macro, line 23) `#define SUBNET_ROUTER_ANYCAST_PREFIXLEN`
  - `RESERVED_INTERFACE_IDENTIFIERS_ADDRESS` (macro, line 24) `#define RESERVED_INTERFACE_IDENTIFIERS_ADDRESS`
  - `RESERVED_INTERFACE_IDENTIFIERS_PREFIXLEN` (macro, line 25) `#define RESERVED_INTERFACE_IDENTIFIERS_PREFIXLEN`
  - `RESERVED_SUBNET_ANYCAST_ADDRESSES` (macro, line 26) `#define RESERVED_SUBNET_ANYCAST_ADDRESSES`
  - `RESERVED_SUBNET_ANYCAST_PREFIXLEN` (macro, line 27) `#define RESERVED_SUBNET_ANYCAST_PREFIXLEN`
  - `DHCP_PD_APP_ID` (macro, line 28) `#define DHCP_PD_APP_ID`
  - `NDISC_APP_ID` (macro, line 30) `#define NDISC_APP_ID`
  - `RADV_APP_ID` (macro, line 31) `#define RADV_APP_ID`
- Depends on: `src/basic/alloc-util.h`, `src/basic/arphrd-util.h`, `src/basic/hash-funcs.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/systemd/sd-id128.h`

## src/network/networkd-address-generation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 5) `DECLARE_TRIVIAL_REF_UNREF_FUNC(IPv6Token, ipv6_token);`
  - `dhcp_pd_generate_addresses` (function, line 7) `int dhcp_pd_generate_addresses(Link *link, const struct in6_addr *prefix, Hashmap **ret);`
  - `ndisc_generate_addresses` (function, line 9) `int ndisc_generate_addresses(Link *link, const struct in6_addr *prefix, uint8_t prefixlen, Hashmap **ret);`
  - `radv_generate_addresses` (function, line 10) `int radv_generate_addresses(Link *link, Set *tokens, const struct in6_addr *prefix, uint8_t prefixlen, Hashmap **ret);`
  - `regenerate_address` (function, line 11) `int regenerate_address(Address *address, Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 13) `CONFIG_PARSER_PROTOTYPE(config_parse_address_generation_type);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-generation.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-radv.c`

## src/network/networkd-address-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_label_free` (function, line 18) `AddressLabel *address_label_free(AddressLabel *label)`
  - `address_label_new_static` (function, line 46) `static int address_label_new_static(
                Manager *manager,
                Network *n...`
  - `link_address_label_configure_handler` (function, line 94) `static int link_address_label_configure_handler(
                sd_netlink *rtnl,
              ...`
  - `manager_address_label_configure_handler` (function, line 122) `static int manager_address_label_configure_handler(
                sd_netlink *rtnl,
           ...`
  - `address_label_fill_message` (function, line 149) `static int address_label_fill_message(AddressLabel *label, sd_netlink_message *m)`
  - `link_address_label_configure` (function, line 166) `static int link_address_label_configure(AddressLabel *label, Link *link, Request *req)`
  - `manager_address_label_configure` (function, line 189) `static int manager_address_label_configure(AddressLabel *label, Manager *manager, Request *req)`
  - `link_address_label_process_request` (function, line 209) `static int link_address_label_process_request(Request *req, Link *link, void *userdata)`
  - `manager_address_label_process_request` (function, line 230) `static int manager_address_label_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_address_labels` (function, line 245) `int link_request_static_address_labels(Link *link)`
  - `HASHMAP_FOREACH` (function, line 254) `HASHMAP_FOREACH(label, link->network->address_labels_by_section)`
  - `manager_request_static_address_labels` (function, line 275) `int manager_request_static_address_labels(Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 283) `HASHMAP_FOREACH(label, manager->address_labels_by_section)`
  - `address_label_section_verify` (function, line 311) `static int address_label_section_verify(AddressLabel *label)`
  - `drop_invalid_address_labels` (function, line 327) `static void drop_invalid_address_labels(Hashmap *address_labels_by_section)`
  - `network_drop_invalid_address_labels` (function, line 335) `void network_drop_invalid_address_labels(Network *network)`
  - `manager_drop_invalid_address_labels` (function, line 340) `void manager_drop_invalid_address_labels(Manager *manager)`
  - `config_parse_ipv6_address_label_prefix` (function, line 345) `static int config_parse_ipv6_address_label_prefix(
                const char *unit,
            ...`
  - `config_parse_ipv6_address_label` (function, line 385) `static int config_parse_ipv6_address_label(
                const char *unit,
                con...`
  - `config_parse_ipv6_address_label_section` (function, line 418) `int config_parse_ipv6_address_label_section(
                const char *unit,
                co...`
  - `assert` (function, line 24) `assert(label->section);`
  - `hashmap_remove` (function, line 25) `hashmap_remove(label->network->address_labels_by_section, label->section);`
  - `config_section_free` (function, line 32) `config_section_free(label->section);`
  - `mfree` (function, line 34) `return mfree(label);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 36) `DEFINE_SECTION_CLEANUP_FUNCTIONS(AddressLabel, address_label_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 38) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( address_label_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, AddressLabel, address_label_free);`
  - `log_link_message_warning_errno` (function, line 109) `log_link_message_warning_errno(link, m, r, "Could not set address label");`
  - `link_enter_failed` (function, line 110) `link_enter_failed(link);`
  - `log_link_debug` (function, line 115) `log_link_debug(link, "Addresses label set.");`
  - `link_check_ready` (function, line 117) `link_check_ready(link);`
  - `log_message_warning_errno` (function, line 138) `log_message_warning_errno(m, r, "Could not set address label");`
  - `log_debug` (function, line 143) `log_debug("Addresses label set.");`
  - `sd_netlink_message_append_in6_addr` (function, line 163) `return sd_netlink_message_append_in6_addr(m, IFA_ADDRESS, &label->prefix);`
  - `request_call_netlink_async` (function, line 186) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `link_set_state` (function, line 270) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_section_warning_errno` (function, line 305) `log_section_warning_errno( \ _label ? _label->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [IPv6AddressLabel] section.", \ ##__VA_ARGS__);`
  - `log_syntax` (function, line 374) `log_syntax(unit, LOG_WARNING, filename, line, 0, "The prefix length of IPv4 mapped address for address label must be equal to or smaller than 96, " "ignoring assignment: %s", rvalue);`
  - `TAKE_PTR` (function, line 458) `TAKE_PTR(label);`
  - `log_label_section` (macro, line 301) `#define log_label_section(label, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_addr.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/network/networkd-address-label.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-address-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AddressLabel` (struct, line 8)
  - `IPv6AddressLabelConfParserType` (enum, line 27)
  - `address_label_free` (function, line 18) `AddressLabel *address_label_free(AddressLabel *label);`
  - `network_drop_invalid_address_labels` (function, line 20) `void network_drop_invalid_address_labels(Network *network);`
  - `manager_drop_invalid_address_labels` (function, line 22) `void manager_drop_invalid_address_labels(Manager *manager);`
  - `link_request_static_address_labels` (function, line 23) `int link_request_static_address_labels(Link *link);`
  - `manager_request_static_address_labels` (function, line 25) `int manager_request_static_address_labels(Manager *manager);`
  - `assert_cc` (function, line 36) `assert_cc(IPV6_ADDRESS_LABEL_BY_MANAGER >= _IPV6_ADDRESS_LABEL_CONF_PARSER_MAX);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 38) `CONFIG_PARSER_PROTOTYPE(config_parse_ipv6_address_label_section);`
- Depends on: `src/include/override/netinet/in.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-label.c`, `src/network/networkd-conf.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.c`

## src/network/networkd-address-pool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_pool_new` (function, line 13) `static int address_pool_new(
                Manager *m,
                int family,
            ...`
  - `address_pool_new_from_string` (function, line 44) `static int address_pool_new_from_string(
                Manager *m,
                int family,
...`
  - `address_pool_setup_default` (function, line 63) `int address_pool_setup_default(Manager *m)`
  - `address_intersect` (function, line 88) `static bool address_intersect(
                const Address *a,
                int family,
    ...`
  - `address_pool_prefix_is_taken` (function, line 103) `static bool address_pool_prefix_is_taken(
                AddressPool *p,
                const u...`
  - `ORDERED_SET_FOREACH` (function, line 130) `ORDERED_SET_FOREACH(req, p->manager->request_queue)`
  - `address_pool_acquire_one` (function, line 140) `static int address_pool_acquire_one(AddressPool *p, int family, unsigned prefixlen, union in_addr...`
  - `address_pool_acquire` (function, line 172) `int address_pool_acquire(Manager *m, int family, unsigned prefixlen, union in_addr_union *found)`
  - `ORDERED_SET_FOREACH` (function, line 181) `ORDERED_SET_FOREACH(p, m->address_pools)`
  - `assert` (function, line 22) `assert(m);`
  - `TAKE_PTR` (function, line 40) `TAKE_PTR(p);`
  - `in_addr_prefix_intersect` (function, line 100) `return in_addr_prefix_intersect(family, u, prefixlen, &a->in_addr, a->prefixlen);`
  - `log_debug` (function, line 163) `log_debug("Found range %s", IN_ADDR_PREFIX_TO_STRING(p->family, &u, prefixlen));`
  - `RANDOM_PREFIX_TRIAL_MAX` (macro, line 11) `#define RANDOM_PREFIX_TRIAL_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`

## src/network/networkd-address-pool.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AddressPool` (struct, line 7)
  - `address_pool_setup_default` (function, line 14) `int address_pool_setup_default(Manager *m);`
  - `address_pool_acquire` (function, line 16) `int address_pool_acquire(Manager *m, int family, unsigned prefixlen, union in_addr_union *found);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-manager.c`

## src/network/networkd-address.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_flags_to_string_alloc` (function, line 75) `int address_flags_to_string_alloc(uint32_t flags, int family, char **ret)`
  - `address_state_from_scope` (function, line 106) `static LinkAddressState address_state_from_scope(uint8_t scope)`
  - `link_get_address_states` (function, line 119) `void link_get_address_states(
                Link *link,
                LinkAddressState *ret_i...`
  - `SET_FOREACH` (function, line 130) `SET_FOREACH(address, link->addresses)`
  - `address_new` (function, line 172) `int address_new(Address **ret)`
  - `address_new_static` (function, line 193) `int address_new_static(Network *network, const char *filename, unsigned section_line, Address **ret)`
  - `address_detach_impl` (function, line 234) `static Address* address_detach_impl(Address *address)`
  - `address_detach` (function, line 259) `static void address_detach(Address *address)`
  - `address_free` (function, line 265) `static Address* address_free(Address *address)`
  - `address_lifetime_is_valid` (function, line 281) `static bool address_lifetime_is_valid(const Address *a)`
  - `address_is_ready` (function, line 289) `bool address_is_ready(const Address *a)`
  - `link_check_addresses_ready` (function, line 308) `bool link_check_addresses_ready(Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 316) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 336) `SET_FOREACH(a, link->addresses)`
  - `link_mark_addresses` (function, line 352) `void link_mark_addresses(Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 357) `SET_FOREACH(a, link->addresses)`
  - `address_get_broadcast` (function, line 365) `static int address_get_broadcast(const Address *a, Link *link, struct in_addr *ret)`
  - `address_set_broadcast` (function, line 416) `static void address_set_broadcast(Address *a, Link *link)`
  - `address_set_cinfo` (function, line 421) `static void address_set_cinfo(Manager *m, const Address *a, struct ifa_cacheinfo *cinfo)`
  - `address_set_lifetime` (function, line 436) `static void address_set_lifetime(Manager *m, Address *a, const struct ifa_cacheinfo *cinfo)`
  - `address_is_static_null` (function, line 449) `static bool address_is_static_null(const Address *address)`
  - `address_ipv4_prefix` (function, line 462) `static int address_ipv4_prefix(const Address *a, struct in_addr *ret)`
  - `address_hash_func` (function, line 479) `void address_hash_func(const Address *a, struct siphash *state)`
  - `address_compare_func` (function, line 508) `int address_compare_func(const Address *a1, const Address *a2)`
  - `address_can_update` (function, line 550) `bool address_can_update(const Address *existing, const Address *requesting)`
  - `address_dup` (function, line 625) `int address_dup(const Address *src, Address **ret)`
  - `address_set_masquerade` (function, line 665) `static int address_set_masquerade(Address *address, bool add)`
  - `address_modify_nft_set_context` (function, line 702) `static void address_modify_nft_set_context(Address *address, bool add, NFTSetContext *nft_set_con...`
  - `FOREACH_ARRAY` (function, line 711) `FOREACH_ARRAY(nft_set, nft_set_context->sets, nft_set_context->n_sets)`
  - `address_modify_nft_set` (function, line 747) `static void address_modify_nft_set(Address *address, bool add)`
  - `address_attach` (function, line 777) `static int address_attach(Link *link, Address *address)`
  - `address_update` (function, line 795) `static int address_update(Address *address)`
  - `address_removed_maybe_kernel_dad` (function, line 833) `static int address_removed_maybe_kernel_dad(Link *link, Address *address)`
  - `address_drop` (function, line 873) `static int address_drop(Address *in, bool removed_by_us)`
  - `address_match_null` (function, line 908) `static bool address_match_null(const Address *a, const Address *null_address)`
  - `address_get_request` (function, line 929) `static int address_get_request(Link *link, const Address *address, Request **ret)`
  - `address_get` (function, line 970) `int address_get(Link *link, const Address *in, Address **ret)`
  - `address_get_harder` (function, line 997) `int address_get_harder(Link *link, const Address *in, Address **ret)`
  - `link_get_address_full` (function, line 1017) `int link_get_address_full(
                Link *link,
                int family,
              ...`
  - `SET_FOREACH` (function, line 1070) `SET_FOREACH(a, link->addresses)`
  - `manager_get_address_full` (function, line 1092) `int manager_get_address_full(
                Manager *manager,
                int family,
     ...`
  - `HASHMAP_FOREACH` (function, line 1106) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `format_lifetime` (function, line 1117) `const char* format_lifetime(char *buf, size_t l, usec_t lifetime_usec)`
  - `log_address_debug` (function, line 1130) `void log_address_debug(const Address *address, const char *str, const Link *link)`
  - `address_forget` (function, line 1163) `static void address_forget(Link *link, Address *address, bool removed_by_us, const char *msg)`
  - `address_set_netlink_message` (function, line 1180) `static int address_set_netlink_message(const Address *address, sd_netlink_message *m, Link *link)`
  - `address_remove_handler` (function, line 1209) `static int address_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `address_remove` (function, line 1234) `int address_remove(Address *address, Link *link)`
  - `address_remove_and_cancel` (function, line 1271) `int address_remove_and_cancel(Address *address, Link *link)`
  - `link_address_is_dynamic` (function, line 1298) `bool link_address_is_dynamic(const Link *link, const Address *address)`
  - `SET_FOREACH` (function, line 1316) `SET_FOREACH(route, link->manager->routes)`
  - `link_drop_ipv6ll_addresses` (function, line 1339) `int link_drop_ipv6ll_addresses(Link *link)`
  - `link_drop_unmanaged_addresses` (function, line 1423) `int link_drop_unmanaged_addresses(Link *link)`
  - `SET_FOREACH` (function, line 1432) `SET_FOREACH(address, link->addresses)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1462) `ORDERED_HASHMAP_FOREACH(address, link->network->addresses_by_section)`
  - `SET_FOREACH` (function, line 1476) `SET_FOREACH(address, link->addresses)`
  - `link_drop_static_addresses` (function, line 1485) `int link_drop_static_addresses(Link *link)`
  - `SET_FOREACH` (function, line 1491) `SET_FOREACH(address, link->addresses)`
  - `address_configure_handler_internal` (function, line 1507) `int address_configure_handler_internal(sd_netlink_message *m, Link *link, Address *address)`
  - `address_configure` (function, line 1526) `static int address_configure(const Address *address, const struct ifa_cacheinfo *c, Link *link, R...`
  - `address_acquire` (function, line 1580) `static int address_acquire(Link *link, const Address *address, union in_addr_union *ret)`
  - `address_requeue_request` (function, line 1610) `static int address_requeue_request(Request *req, Link *link, const Address *address)`
  - `address_process_request` (function, line 1647) `static int address_process_request(Request *req, Link *link, Address *address)`
  - `link_request_address` (function, line 1701) `int link_request_address(
                Link *link,
                const Address *address,
   ...`
  - `static_address_handler` (function, line 1757) `static int static_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_request_static_address` (function, line 1776) `int link_request_static_address(Link *link, const Address *address)`
  - `link_request_static_addresses` (function, line 1785) `int link_request_static_addresses(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1794) `ORDERED_HASHMAP_FOREACH(a, link->network->addresses_by_section)`
  - `manager_rtnl_process_address` (function, line 1815) `int manager_rtnl_process_address(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `config_parse_broadcast` (function, line 2040) `static int config_parse_broadcast(
                const char *unit,
                const char *...`
  - `config_parse_address` (function, line 2085) `static int config_parse_address(
                const char *unit,
                const char *fi...`
  - `config_parse_address_label` (function, line 2128) `static int config_parse_address_label(
                const char *unit,
                const ch...`
  - `config_parse_address_lifetime` (function, line 2156) `static int config_parse_address_lifetime(
                const char *unit,
                const...`
  - `config_parse_address_scope` (function, line 2184) `static int config_parse_address_scope(
                const char *unit,
                const ch...`
  - `config_parse_address_dad` (function, line 2214) `static int config_parse_address_dad(
                const char *unit,
                const char...`
  - `config_parse_address_section` (function, line 2252) `int config_parse_address_section(
                const char *unit,
                const char *f...`
  - `address_section_adjust_broadcast` (function, line 2328) `static void address_section_adjust_broadcast(Address *address)`
  - `address_section_verify` (function, line 2360) `int address_section_verify(Address *address)`
  - `network_drop_invalid_addresses` (function, line 2437) `int network_drop_invalid_addresses(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 2444) `ORDERED_HASHMAP_FOREACH(address, network->addresses_by_section)`
  - `assert` (function, line 92) `assert(IN_SET(family, AF_INET, AF_INET6));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 151) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( address_hash_ops_detach, Address, address_hash_func, address_compare_func, address_detach);`
  - `DEFINE_HASH_OPS` (function, line 158) `DEFINE_HASH_OPS( address_hash_ops, Address, address_hash_func, address_compare_func);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 164) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( address_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, Address, address_detach);`
  - `ordered_hashmap_remove` (function, line 241) `ordered_hashmap_remove(address->network->addresses_by_section, address->section);`
  - `set_remove` (function, line 251) `set_remove(address->link->addresses, address);`
  - `address_unref` (function, line 262) `address_unref(address_detach_impl(address));`
  - `config_section_free` (function, line 271) `config_section_free(address->section);`
  - `free` (function, line 273) `free(address->label);`
  - `ipv6_token_unref` (function, line 275) `ipv6_token_unref(address->token);`
  - `nft_set_context_clear` (function, line 276) `nft_set_context_clear(&address->nft_set_context);`
  - `mfree` (function, line 277) `return mfree(address);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 279) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Address, address, address_free);`
  - `address_mark` (function, line 361) `address_mark(a);`
  - `in4_addr_is_set` (function, line 413) `return in4_addr_is_set(&b_addr);`
  - `assert_se` (function, line 419) `assert_se(address_get_broadcast(a, link, &a->broadcast) >= 0);`
  - `siphash24_compress_typesafe` (function, line 482) `siphash24_compress_typesafe(a->family, state);`
  - `assert_not_reached` (function, line 503) `default: assert_not_reached();`
  - `memcmp` (function, line 530) `return memcmp(&a1->in_addr.in, &a2->in_addr.in, sizeof(a1->in_addr.in));`
  - `log_debug` (function, line 740) `else log_debug("%s NFT set entry: family %s, table %s, set %s, IP address %s", add ? "Added" : "Deleted", nfproto_to_string(nft_set->nfproto), nft_set->table, nft_set->set, IN_ADDR_PREFIX_TO_STRING(ad`
  - `address_ref` (function, line 792) `address_ref(address);`
  - `address_add_netlabel` (function, line 818) `address_add_netlabel(address);`
  - `link_update_operstate` (function, line 828) `link_update_operstate(link, /* also_update_master= */ true);`
  - `link_check_ready` (function, line 830) `link_check_ready(link);`
  - `log_link_info` (function, line 848) `log_link_info(link, "Address %s with tentative flag is removed, maybe a duplicated address is assigned on another node or link?", IN6_ADDR_TO_STRING(&address->in_addr.in6));`
  - `_cleanup_` (function, line 875) `_cleanup_(address_unrefp) Address *address = address_ref(ASSERT_PTR(in));`
  - `address_del_netlabel` (function, line 884) `address_del_netlabel(address);`
  - `ipv4acd_detach` (function, line 891) `ipv4acd_detach(link, address);`
  - `link_enter_failed` (function, line 899) `link_enter_failed(link);`
  - `sprintf` (function, line 1124) `sprintf(buf, "for ");`
  - `log_link_debug` (function, line 1151) `log_link_debug(link, "%s %s address (%s): %s%s%s/%u%s%s (valid %s, preferred %s), flags: %s, scope: %s%s%s", str, strna(network_config_source_to_string(address->source)), strna(state), IN_ADDR_TO_STRI`
  - `address_enter_removed` (function, line 1175) `address_enter_removed(address);`
  - `log_link_message_full_errno` (function, line 1224) `log_link_message_full_errno(link, m, (r == -EADDRNOTAVAIL || !address->link) ? LOG_DEBUG : LOG_WARNING, r, "Could not drop address");`
  - `address_enter_removing` (function, line 1263) `address_enter_removing(address);`
  - `request_ref` (function, line 1286) `request_ref(req);`
  - `request_detach` (function, line 1288) `request_detach(req);`
  - `address_cancel_requesting` (function, line 1289) `address_cancel_requesting(address);`
  - `log_link_debug_errno` (function, line 1376) `log_link_debug_errno(link, r, "rtnl: received address message without valid ifindex, ignoring: %m");`
  - `address_unmark` (function, line 1472) `address_unmark(existing);`
  - `RET_GATHER` (function, line 1479) `RET_GATHER(r, address_remove(address, link));`
  - `log_link_message_warning_errno` (function, line 1517) `log_link_message_warning_errno(link, m, r, "Failed to set %s address %s", network_config_source_to_string(address->source), IN_ADDR_TO_STRING(address->family, &address->in_addr));`
  - `request_call_netlink_async` (function, line 1577) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `TAKE_PTR` (function, line 1643) `TAKE_PTR(tmp);`
  - `address_enter_configuring` (function, line 1694) `address_enter_configuring(address);`
  - `address_enter_requesting` (function, line 1749) `address_enter_requesting(tmp);`
  - `link_set_state` (function, line 1810) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_warning_errno` (function, line 1834) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 1837) `log_warning("rtnl: received unexpected message type %u when processing address, ignoring.", type);`
  - `log_link_warning` (function, line 1870) `log_link_warning(link, "rtnl: received address message without family, ignoring.");`
  - `log_link_warning_errno` (function, line 1879) `log_link_warning_errno(link, r, "rtnl: received address message without prefixlen, ignoring: %m");`
  - `ipv6_token_ref` (function, line 1977) `ipv6_token_ref(a->token);`
  - `address_enter_configured` (function, line 2017) `address_enter_configured(address);`
  - `log_syntax` (function, line 2119) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Address is incompatible, ignoring assignment: %s", rvalue);`
  - `log_section_warning` (function, line 2323) `log_section_warning( \ _address ? _address->section : NULL, \ fmt " Ignoring Broadcast= setting in the [Address] section.", \ ##__VA_ARGS__);`
  - `log_section_warning_errno` (function, line 2354) `log_section_warning_errno( \ _address ? _address->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [Address] section.", \ ##__VA_ARGS__);`
  - `log_address_section` (function, line 2424) `return log_address_section(address, "unexpected address flags \"%s\" were configured.", strna(str));`
  - `ADDRESSES_PER_LINK_MAX` (macro, line 39) `#define ADDRESSES_PER_LINK_MAX`
  - `STATIC_ADDRESSES_PER_NETWORK_MAX` (macro, line 41) `#define STATIC_ADDRESSES_PER_NETWORK_MAX`
  - `KNOWN_FLAGS` (macro, line 42) `#define KNOWN_FLAGS`
  - `IPV6ONLY_FLAGS` (macro, line 58) `#define IPV6ONLY_FLAGS`
  - `UNMANAGED_FLAGS` (macro, line 68) `#define UNMANAGED_FLAGS`
  - `log_broadcast` (macro, line 2319) `#define log_broadcast(address, fmt, ...)`
  - `log_address_section` (macro, line 2350) `#define log_address_section(address, fmt, ...)`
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
  - `int` (function, line 8) `typedef int (*address_ready_callback_t)(Address *address);`
  - `log_address_debug` (function, line 66) `void log_address_debug(const Address *address, const char *str, const Link *link);`
  - `address_flags_to_string_alloc` (function, line 75) `int address_flags_to_string_alloc(uint32_t flags, int family, char **ret);`
  - `link_get_address_states` (function, line 77) `void link_get_address_states( Link *link, LinkAddressState *ret_ipv4, LinkAddressState *ret_ipv6, LinkAddressState *ret_all);`
  - `address_hash_func` (function, line 83) `void address_hash_func(const Address *a, struct siphash *state);`
  - `address_compare_func` (function, line 85) `int address_compare_func(const Address *a1, const Address *a2);`
  - `address_can_update` (function, line 87) `bool address_can_update(const Address *existing, const Address *requesting);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 89) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Address, address);`
  - `address_new` (function, line 91) `int address_new(Address **ret);`
  - `address_new_static` (function, line 93) `int address_new_static(Network *network, const char *filename, unsigned section_line, Address **ret);`
  - `address_get` (function, line 94) `int address_get(Link *link, const Address *in, Address **ret);`
  - `address_get_harder` (function, line 95) `int address_get_harder(Link *link, const Address *in, Address **ret);`
  - `address_configure_handler_internal` (function, line 96) `int address_configure_handler_internal(sd_netlink_message *m, Link *link, Address *address);`
  - `address_remove` (function, line 97) `int address_remove(Address *address, Link *link);`
  - `address_remove_and_cancel` (function, line 98) `int address_remove_and_cancel(Address *address, Link *link);`
  - `address_dup` (function, line 99) `int address_dup(const Address *src, Address **ret);`
  - `address_is_ready` (function, line 100) `bool address_is_ready(const Address *a);`
  - `link_check_addresses_ready` (function, line 101) `bool link_check_addresses_ready(Link *link, NetworkConfigSource source);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 102) `DEFINE_SECTION_CLEANUP_FUNCTIONS(Address, address_unref);`
  - `link_drop_static_addresses` (function, line 104) `int link_drop_static_addresses(Link *link);`
  - `link_drop_unmanaged_addresses` (function, line 106) `int link_drop_unmanaged_addresses(Link *link);`
  - `link_drop_ipv6ll_addresses` (function, line 107) `int link_drop_ipv6ll_addresses(Link *link);`
  - `link_address_is_dynamic` (function, line 108) `bool link_address_is_dynamic(const Link *link, const Address *address);`
  - `link_get_address_full` (function, line 109) `int link_get_address_full( Link *link, int family, const union in_addr_union *address, const union in_addr_union *peer, /* optional, can be NULL */ unsigned char prefixlen, /* optional, can be 0 */ Ad`
  - `assert` (function, line 121) `assert(address);`
  - `manager_get_address_full` (function, line 124) `int manager_get_address_full( Manager *manager, int family, const union in_addr_union *address, const union in_addr_union *peer, unsigned char prefixlen, Address **ret);`
  - `link_request_address` (function, line 134) `int link_request_address( Link *link, const Address *address, unsigned *message_counter, address_netlink_handler_t netlink_handler, Request **ret);`
  - `link_request_static_address` (function, line 141) `int link_request_static_address(Link *link, const Address *address);`
  - `link_request_static_addresses` (function, line 142) `int link_request_static_addresses(Link *link);`
  - `manager_rtnl_process_address` (function, line 143) `int manager_rtnl_process_address(sd_netlink *nl, sd_netlink_message *message, Manager *m);`
  - `address_section_verify` (function, line 145) `int address_section_verify(Address *address);`
  - `network_drop_invalid_addresses` (function, line 147) `int network_drop_invalid_addresses(Network *network);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 148) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(Address, address);`
  - `link_mark_addresses` (function, line 150) `void link_mark_addresses(Link *link, NetworkConfigSource source);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 172) `CONFIG_PARSER_PROTOTYPE(config_parse_address_section);`
  - `address_hash_ops` (variable, line 86) `extern const struct hash_ops address_hash_ops;`
  - `FORMAT_LIFETIME` (macro, line 73) `#define FORMAT_LIFETIME(lifetime)`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`, `src/shared/firewall-util.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/netdev-util.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-network.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-wwan.c`, `src/network/test-networkd-address.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-bridge-fdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bridge_fdb_free` (function, line 26) `static BridgeFDB* bridge_fdb_free(BridgeFDB *fdb)`
  - `bridge_fdb_new_static` (function, line 48) `static int bridge_fdb_new_static(
                Network *network,
                const char *f...`
  - `bridge_fdb_configure_handler` (function, line 99) `static int bridge_fdb_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `bridge_fdb_configure_message` (function, line 123) `static int bridge_fdb_configure_message(const BridgeFDB *fdb, Link *link, sd_netlink_message *req)`
  - `bridge_fdb_configure` (function, line 169) `static int bridge_fdb_configure(BridgeFDB *fdb, Link *link, Request *req)`
  - `bridge_fdb_is_ready_to_configure` (function, line 189) `static bool bridge_fdb_is_ready_to_configure(BridgeFDB *fdb, Link *link)`
  - `bridge_fdb_process_request` (function, line 214) `static int bridge_fdb_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_bridge_fdb` (function, line 231) `int link_request_static_bridge_fdb(Link *link)`
  - `HASHMAP_FOREACH` (function, line 240) `HASHMAP_FOREACH(fdb, link->network->bridge_fdb_entries_by_section)`
  - `network_drop_invalid_bridge_fdb_entries` (function, line 264) `void network_drop_invalid_bridge_fdb_entries(Network *network)`
  - `config_parse_fdb_hwaddr` (function, line 276) `int config_parse_fdb_hwaddr(
                const char *unit,
                const char *filena...`
  - `config_parse_fdb_vlan_id` (function, line 313) `int config_parse_fdb_vlan_id(
                const char *unit,
                const char *filen...`
  - `config_parse_fdb_destination` (function, line 348) `int config_parse_fdb_destination(
                const char *unit,
                const char *f...`
  - `config_parse_fdb_vxlan_vni` (function, line 386) `int config_parse_fdb_vxlan_vni(
                const char *unit,
                const char *fil...`
  - `config_parse_fdb_ntf_flags` (function, line 443) `int config_parse_fdb_ntf_flags(
                const char *unit,
                const char *fil...`
  - `config_parse_fdb_interface` (function, line 484) `int config_parse_fdb_interface(
                const char *unit,
                const char *fil...`
  - `assert` (function, line 32) `assert(fdb->section);`
  - `hashmap_remove` (function, line 33) `hashmap_remove(fdb->network->bridge_fdb_entries_by_section, fdb->section);`
  - `config_section_free` (function, line 35) `config_section_free(fdb->section);`
  - `free` (function, line 37) `free(fdb->outgoing_ifname);`
  - `mfree` (function, line 39) `return mfree(fdb);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 41) `DEFINE_SECTION_CLEANUP_FUNCTIONS(BridgeFDB, bridge_fdb_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 43) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( bridge_fdb_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, BridgeFDB, bridge_fdb_free);`
  - `log_link_message_warning_errno` (function, line 108) `log_link_message_warning_errno(link, m, r, "Could not add bridge FDB entry");`
  - `link_enter_failed` (function, line 109) `link_enter_failed(link);`
  - `log_link_debug` (function, line 114) `log_link_debug(link, "Bridge FDB entries set");`
  - `link_check_ready` (function, line 116) `link_check_ready(link);`
  - `request_call_netlink_async` (function, line 186) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `link_set_state` (function, line 259) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_syntax` (function, line 304) `log_syntax(unit, LOG_WARNING, filename, line, r, "Not a valid MAC address, ignoring assignment: %s", rvalue);`
  - `TAKE_PTR` (function, line 307) `TAKE_PTR(fdb);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 441) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(ntf_flags, NeighborCacheEntryFlags);`
  - `STATIC_BRIDGE_FDB_ENTRIES_PER_NETWORK_MAX` (macro, line 24) `#define STATIC_BRIDGE_FDB_ENTRIES_PER_NETWORK_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/vxlan.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-fdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BridgeFDB` (struct, line 23)
  - `NeighborCacheEntryFlags` (enum, line 14)
  - `network_drop_invalid_bridge_fdb_entries` (function, line 38) `void network_drop_invalid_bridge_fdb_entries(Network *network);`
  - `link_request_static_bridge_fdb` (function, line 40) `int link_request_static_bridge_fdb(Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 42) `CONFIG_PARSER_PROTOTYPE(config_parse_fdb_hwaddr);`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/neighbour.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-bridge-fdb.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-bridge-mdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bridge_mdb_free` (function, line 19) `static BridgeMDB* bridge_mdb_free(BridgeMDB *mdb)`
  - `bridge_mdb_new_static` (function, line 40) `static int bridge_mdb_new_static(
                Network *network,
                const char *f...`
  - `bridge_mdb_configure_handler` (function, line 90) `static int bridge_mdb_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `bridge_mdb_configure` (function, line 113) `static int bridge_mdb_configure(BridgeMDB *mdb, Link *link, Request *req)`
  - `bridge_mdb_is_ready_to_configure` (function, line 172) `static bool bridge_mdb_is_ready_to_configure(Link *link)`
  - `bridge_mdb_process_request` (function, line 204) `static int bridge_mdb_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_static_bridge_mdb` (function, line 221) `int link_request_static_bridge_mdb(Link *link)`
  - `HASHMAP_FOREACH` (function, line 236) `HASHMAP_FOREACH(mdb, link->network->bridge_mdb_entries_by_section)`
  - `bridge_mdb_verify` (function, line 261) `static int bridge_mdb_verify(BridgeMDB *mdb)`
  - `network_drop_invalid_bridge_mdb_entries` (function, line 312) `void network_drop_invalid_bridge_mdb_entries(Network *network)`
  - `config_parse_mdb_vlan_id` (function, line 324) `int config_parse_mdb_vlan_id(
                const char *unit,
                const char *filen...`
  - `config_parse_mdb_group_address` (function, line 361) `int config_parse_mdb_group_address(
                const char *unit,
                const char ...`
  - `assert` (function, line 25) `assert(mdb->section);`
  - `hashmap_remove` (function, line 26) `hashmap_remove(mdb->network->bridge_mdb_entries_by_section, mdb->section);`
  - `config_section_free` (function, line 28) `config_section_free(mdb->section);`
  - `mfree` (function, line 30) `return mfree(mdb);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 33) `DEFINE_SECTION_CLEANUP_FUNCTIONS(BridgeMDB, bridge_mdb_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 35) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( bridge_mdb_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, BridgeMDB, bridge_mdb_free);`
  - `log_link_message_warning_errno` (function, line 99) `log_link_message_warning_errno(link, m, r, "Could not add MDB entry");`
  - `link_enter_failed` (function, line 100) `link_enter_failed(link);`
  - `link_check_ready` (function, line 106) `link_check_ready(link);`
  - `memcpy` (function, line 137) `case BRIDGE_MDB_ENTRY_TYPE_L2: memcpy(entry.addr.u.mac_addr, &mdb->l2_addr.ether_addr_octet, ETH_ALEN);`
  - `assert_not_reached` (function, line 152) `default: assert_not_reached();`
  - `request_call_netlink_async` (function, line 169) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `log_link_debug` (function, line 255) `log_link_debug(link, "Setting bridge MDB entries.");`
  - `link_set_state` (function, line 256) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_warning_errno` (function, line 303) `default: return log_warning_errno(SYNTHETIC_ERRNO(EINVAL), "%s: [BridgeMDB] section without MulticastGroupAddress= field configured. " "Ignoring [BridgeMDB] section from line %u.", mdb->section->filen`
  - `TAKE_PTR` (function, line 355) `TAKE_PTR(mdb);`
  - `log_syntax` (function, line 393) `log_syntax(unit, LOG_WARNING, filename, line, r, "Cannot parse multicast group address as either L2 MAC, IPv4 or IPv6, ignoring: %m");`
  - `STATIC_BRIDGE_MDB_ENTRIES_PER_NETWORK_MAX` (macro, line 17) `#define STATIC_BRIDGE_MDB_ENTRIES_PER_NETWORK_MAX`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_bridge.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-mdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BridgeMDB` (struct, line 16)
  - `BridgeMDBEntryType` (enum, line 9)
  - `network_drop_invalid_bridge_mdb_entries` (function, line 28) `void network_drop_invalid_bridge_mdb_entries(Network *network);`
  - `link_request_static_bridge_mdb` (function, line 30) `int link_request_static_bridge_mdb(Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 32) `CONFIG_PARSER_PROTOTYPE(config_parse_mdb_group_address);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-bridge-mdb.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-bridge-vlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_bit_set` (function, line 18) `static bool is_bit_set(unsigned nr, const uint32_t *addr)`
  - `set_bit` (function, line 23) `static void set_bit(unsigned nr, uint32_t *addr)`
  - `add_single` (function, line 28) `static int add_single(sd_netlink_message *m, uint16_t id, bool untagged, bool is_pvid, char **str)`
  - `sd_netlink_message_append_data` (function, line 40) `return sd_netlink_message_append_data(m, IFLA_BRIDGE_VLAN_INFO,
                                 ...`
  - `add_range` (function, line 49) `static int add_range(sd_netlink_message *m, uint16_t begin, uint16_t end, bool untagged, char **str)`
  - `link_get_pvid` (function, line 85) `static uint16_t link_get_pvid(Link *link, bool *ret_untagged)`
  - `bridge_vlan_append_set_info` (function, line 107) `static int bridge_vlan_append_set_info(Link *link, sd_netlink_message *m)`
  - `bridge_vlan_append_del_info` (function, line 189) `static int bridge_vlan_append_del_info(Link *link, sd_netlink_message *m)`
  - `bridge_vlan_set_message` (function, line 233) `int bridge_vlan_set_message(Link *link, sd_netlink_message *m, bool is_set)`
  - `link_update_bridge_vlan` (function, line 269) `int link_update_bridge_vlan(Link *link, sd_netlink_message *m)`
  - `network_adjust_bridge_vlan` (function, line 328) `void network_adjust_bridge_vlan(Network *network)`
  - `config_parse_bridge_vlan_id` (function, line 339) `int config_parse_bridge_vlan_id(
                const char *unit,
                const char *fi...`
  - `config_parse_bridge_vlan_id_range` (function, line 381) `int config_parse_bridge_vlan_id_range(
                const char *unit,
                const ch...`
  - `assert` (function, line 20) `assert(nr < BRIDGE_VLAN_BITMAP_MAX);`
  - `assert_cc` (function, line 183) `assert_cc(BRIDGE_VLAN_BITMAP_MAX > VLANID_MAX);`
  - `log_link_debug` (function, line 185) `log_link_debug(link, "Setting Bridge VLAN IDs: %s", strna(str));`
  - `memzero` (function, line 291) `memzero(link->bridge_vlan_bitmap, sizeof(link->bridge_vlan_bitmap));`
  - `log_syntax` (function, line 372) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=, ignoring: %s", lvalue, rvalue);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_bridge.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-bridge-vlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_adjust_bridge_vlan` (function, line 17) `void network_adjust_bridge_vlan(Network *network);`
  - `bridge_vlan_set_message` (function, line 19) `int bridge_vlan_set_message(Link *link, sd_netlink_message *m, bool is_set);`
  - `link_update_bridge_vlan` (function, line 21) `int link_update_bridge_vlan(Link *link, sd_netlink_message *m);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 23) `CONFIG_PARSER_PROTOTYPE(config_parse_bridge_vlan_id);`
  - `BRIDGE_VLAN_BITMAP_MAX` (macro, line 10) `#define BRIDGE_VLAN_BITMAP_MAX`
  - `BRIDGE_VLAN_BITMAP_LEN` (macro, line 12) `#define BRIDGE_VLAN_BITMAP_LEN`
  - `BRIDGE_VLAN_KEEP_PVID` (macro, line 13) `#define BRIDGE_VLAN_KEEP_PVID`
  - `BRIDGE_VLAN_REMOVE_PVID` (macro, line 15) `#define BRIDGE_VLAN_REMOVE_PVID`
- Depends on: `src/network/networkd-forward.h`, `src/shared/vlan-util.h`
- Imported by: `src/network/networkd-bridge-vlan.c`, `src/network/networkd-link.c`, `src/network/networkd-link.h`, `src/network/networkd-network.h`

## src/network/networkd-can.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `can_set_netlink_message` (function, line 14) `int can_set_netlink_message(Link *link, sd_netlink_message *m)`
  - `config_parse_can_bitrate` (function, line 133) `int config_parse_can_bitrate(
                const char *unit,
                const char *filen...`
  - `config_parse_can_time_quanta` (function, line 172) `int config_parse_can_time_quanta(
                const char *unit,
                const char *f...`
  - `config_parse_can_restart_usec` (function, line 209) `int config_parse_can_restart_usec(
                const char *unit,
                const char *...`
  - `config_parse_can_control_mode` (function, line 246) `int config_parse_can_control_mode(
                const char *unit,
                const char *...`
  - `config_parse_can_termination` (function, line 285) `int config_parse_can_termination(
                const char *unit,
                const char *f...`
  - `assert` (function, line 17) `assert(link);`
  - `log_link_debug` (function, line 36) `log_link_debug(link, "Setting bitrate = %u bit/s", bt.bitrate);`
  - `log_syntax` (function, line 156) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse can bitrate '%s', ignoring: %m", rvalue);`
  - `SET_FLAG` (function, line 282) `SET_FLAG(network->can_control_mode_flags, mask, r);`
  - `parse_boolean` (function, line 312) `* between parse_boolean() and safe_atou16() when Termination=0. However, Termination=1 must be * treated as 1 ohm, instead of true (and then the default ohm value). So, we need to parse the * string w`
  - `CAN_TERMINATION_DEFAULT_OHM_VALUE` (macro, line 12) `#define CAN_TERMINATION_DEFAULT_OHM_VALUE`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/can/netlink.h`, `src/network/networkd-can.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-can.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `can_set_netlink_message` (function, line 5) `int can_set_netlink_message(Link *link, sd_netlink_message *m);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 7) `CONFIG_PARSER_PROTOTYPE(config_parse_can_bitrate);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-can.c`, `src/network/networkd-setlink.c`

## src/network/networkd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_parse_config_file` (function, line 11) `int manager_parse_config_file(Manager *m)`
  - `assert` (function, line 14) `assert(m);`
  - `log_warning` (function, line 33) `log_warning("SpeedMeterIntervalSec= is too small, using %s.", FORMAT_TIMESPAN(SPEED_METER_MINIMUM_TIME_INTERVAL, USEC_PER_SEC));`
  - `manager_drop_invalid_address_labels` (function, line 37) `manager_drop_invalid_address_labels(m);`
- Depends on: `src/network/networkd-address-label.h`, `src/network/networkd-conf.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/shared/conf-parser.h`

## src/network/networkd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_parse_config_file` (function, line 9) `int manager_parse_config_file(Manager *m);`
  - `networkd_gperf_lookup` (function, line 11) `const struct ConfigPerfItem* networkd_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-conf.c`, `src/network/networkd.c`

## src/network/networkd-dhcp-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_vrf_table` (function, line 33) `static uint32_t link_get_vrf_table(Link *link)`
  - `link_get_dhcp4_route_table` (function, line 40) `uint32_t link_get_dhcp4_route_table(Link *link)`
  - `link_get_ndisc_route_table` (function, line 52) `uint32_t link_get_ndisc_route_table(Link *link)`
  - `link_dhcp_enabled` (function, line 61) `bool link_dhcp_enabled(Link *link, int family)`
  - `network_adjust_dhcp` (function, line 86) `void network_adjust_dhcp(Network *network)`
  - `duid_needs_product_uuid` (function, line 112) `static bool duid_needs_product_uuid(const DUID *duid)`
  - `link_get_duid` (function, line 120) `const DUID *link_get_duid(Link *link, int family)`
  - `get_product_uuid_handler` (function, line 145) `static int get_product_uuid_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_request_product_uuid` (function, line 185) `int manager_request_product_uuid(Manager *m)`
  - `dhcp_configure_duid` (function, line 221) `int dhcp_configure_duid(Link *link, const DUID *duid)`
  - `address_is_filtered` (function, line 249) `bool address_is_filtered(int family, const union in_addr_union *address, uint8_t prefixlen, Set *...`
  - `link_get_captive_portal` (function, line 273) `int link_get_captive_portal(Link *link, const char **ret)`
  - `SET_FOREACH` (function, line 302) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `config_parse_dhcp` (function, line 341) `int config_parse_dhcp(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_dhcp_route_metric` (function, line 386) `int config_parse_dhcp_route_metric(
                const char *unit,
                const char ...`
  - `config_parse_ndisc_route_metric` (function, line 437) `int config_parse_ndisc_route_metric(
                const char *unit,
                const char...`
  - `config_parse_dhcp_send_hostname` (function, line 495) `int config_parse_dhcp_send_hostname(
                const char *unit,
                const char...`
  - `config_parse_dhcp_or_ra_route_table` (function, line 546) `int config_parse_dhcp_or_ra_route_table(
                const char *unit,
                const ...`
  - `config_parse_iaid` (function, line 590) `int config_parse_iaid(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_dhcp_user_or_vendor_class` (function, line 637) `int config_parse_dhcp_user_or_vendor_class(
                const char *unit,
                con...`
  - `config_parse_dhcp_send_option` (function, line 697) `int config_parse_dhcp_send_option(
                const char *unit,
                const char *...`
  - `config_parse_dhcp_request_options` (function, line 934) `int config_parse_dhcp_request_options(
                const char *unit,
                const ch...`
  - `config_parse_duid_type` (function, line 1019) `int config_parse_duid_type(
                const char *unit,
                const char *filenam...`
  - `config_parse_manager_duid_type` (function, line 1098) `int config_parse_manager_duid_type(
                const char *unit,
                const char ...`
  - `config_parse_network_duid_type` (function, line 1122) `int config_parse_network_duid_type(
                const char *unit,
                const char ...`
  - `config_parse_duid_rawdata` (function, line 1145) `int config_parse_duid_rawdata(
                const char *unit,
                const char *file...`
  - `config_parse_manager_duid_rawdata` (function, line 1218) `int config_parse_manager_duid_rawdata(
                const char *unit,
                const ch...`
  - `config_parse_network_duid_rawdata` (function, line 1242) `int config_parse_network_duid_rawdata(
                const char *unit,
                const ch...`
  - `config_parse_uplink` (function, line 1265) `int config_parse_uplink(
                const char *unit,
                const char *filename,
...`
  - `assert` (function, line 35) `assert(link);`
  - `log_warning` (function, line 96) `log_warning("%s: Cannot enable DHCP= when Bond= is specified, disabling DHCP=.", network->filename);`
  - `SET_FLAG` (function, line 106) `SET_FLAG(network->dhcp, ADDRESS_FAMILY_IPV6, false);`
  - `network_adjust_dhcp4` (function, line 108) `network_adjust_dhcp4(network);`
  - `network_adjust_dhcp_prefix_delegation` (function, line 110) `network_adjust_dhcp_prefix_delegation(network);`
  - `log_warning_errno` (function, line 162) `log_warning_errno(r, "Could not get product UUID. Falling back to use machine-app-specific ID as DUID-UUID: %s", bus_error_message(e, r));`
  - `log_debug` (function, line 177) `log_debug("Successfully obtained product UUID");`
  - `memcpy` (function, line 179) `memcpy(&manager->duid_product_uuid.raw_data, a, sz);`
  - `log_link_warning_errno` (function, line 240) `log_link_warning_errno(link, r, "Failed to get product UUID. Falling back to use machine-app-specific ID as DUID-UUID: %m");`
  - `config_parse_address_family` (function, line 362) `* config_parse_address_family(), except that it * understands some old names for the enum values */ s = address_family_from_string(rvalue);`
  - `log_syntax` (function, line 373) `log_syntax(unit, LOG_WARNING, filename, line, s, "Failed to parse DHCP option, ignoring: %s", rvalue);`
  - `assert_not_reached` (function, line 431) `default: assert_not_reached();`
  - `TAKE_PTR` (function, line 909) `TAKE_PTR(opt6);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1009) `DEFINE_STRING_TABLE_LOOKUP(dhcp_option_data_type, DHCPOptionDataType);`
  - `assert_cc` (function, line 1210) `assert_cc(sizeof(raw_data) == sizeof(duid->raw_data));`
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
  - `link_get_dhcp4_route_table` (function, line 41) `uint32_t link_get_dhcp4_route_table(Link *link);`
  - `link_get_ndisc_route_table` (function, line 43) `uint32_t link_get_ndisc_route_table(Link *link);`
  - `link_dhcp_enabled` (function, line 44) `bool link_dhcp_enabled(Link *link, int family);`
  - `network_adjust_dhcp` (function, line 52) `void network_adjust_dhcp(Network *network);`
  - `link_get_duid` (function, line 54) `const DUID *link_get_duid(Link *link, int family);`
  - `dhcp_configure_duid` (function, line 62) `int dhcp_configure_duid(Link *link, const DUID *duid);`
  - `manager_request_product_uuid` (function, line 64) `int manager_request_product_uuid(Manager *m);`
  - `link_get_captive_portal` (function, line 73) `int link_get_captive_portal(Link *link, const char **ret);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 75) `DECLARE_STRING_TABLE_LOOKUP(dhcp_option_data_type, DHCPOptionDataType);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 77) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp);`
  - `UPLINK_INDEX_AUTO` (macro, line 11) `#define UPLINK_INDEX_AUTO`
  - `UPLINK_INDEX_NONE` (macro, line 12) `#define UPLINK_INDEX_NONE`
  - `UPLINK_INDEX_SELF` (macro, line 13) `#define UPLINK_INDEX_SELF`
  - `DHCP_ROUTE_METRIC` (macro, line 14) `#define DHCP_ROUTE_METRIC`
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
  - `link_dhcp_pd_is_enabled` (function, line 31) `bool link_dhcp_pd_is_enabled(Link *link)`
  - `dhcp_pd_is_uplink` (function, line 40) `bool dhcp_pd_is_uplink(Link *link, Link *target, bool accept_auto)`
  - `link_remove_dhcp_pd_subnet_prefix` (function, line 61) `static void link_remove_dhcp_pd_subnet_prefix(Link *link, const struct in6_addr *prefix)`
  - `link_add_dhcp_pd_subnet_prefix` (function, line 75) `static int link_add_dhcp_pd_subnet_prefix(Link *link, const struct in6_addr *prefix)`
  - `link_get_by_dhcp_pd_subnet_prefix` (function, line 95) `static int link_get_by_dhcp_pd_subnet_prefix(Manager *manager, const struct in6_addr *prefix, Lin...`
  - `dhcp_pd_get_assigned_subnet_prefix` (function, line 110) `static int dhcp_pd_get_assigned_subnet_prefix(Link *link, const struct in6_addr *pd_prefix, uint8...`
  - `SET_FOREACH` (function, line 121) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 140) `SET_FOREACH(route, link->manager->routes)`
  - `dhcp_pd_route_modify_nft_set` (function, line 159) `static void dhcp_pd_route_modify_nft_set(Route *route, Link *link, bool add)`
  - `FOREACH_ARRAY` (function, line 182) `FOREACH_ARRAY(nft_set, nft_set_context->sets, nft_set_context->n_sets)`
  - `dhcp_pd_remove` (function, line 216) `int dhcp_pd_remove(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 231) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 252) `SET_FOREACH(address, link->addresses)`
  - `dhcp_pd_address_ready_callback` (function, line 277) `static int dhcp_pd_address_ready_callback(Address *address)`
  - `dhcp_pd_check_ready` (function, line 290) `static int dhcp_pd_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 305) `SET_FOREACH(address, link->addresses)`
  - `dhcp_pd_route_handler` (function, line 336) `static int dhcp_pd_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `dhcp_pd_request_route` (function, line 357) `static int dhcp_pd_request_route(Link *link, const struct in6_addr *prefix, usec_t lifetime_usec)`
  - `dhcp_pd_address_handler` (function, line 398) `static int dhcp_pd_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `log_dhcp_pd_address` (function, line 415) `static void log_dhcp_pd_address(Link *link, const Address *address)`
  - `dhcp_pd_request_address_one` (function, line 430) `static int dhcp_pd_request_address_one(Address *address, Link *link)`
  - `dhcp_pd_reconfigure_address` (function, line 446) `int dhcp_pd_reconfigure_address(Address *address, Link *link)`
  - `dhcp_pd_request_address` (function, line 468) `static int dhcp_pd_request_address(
                Link *link,
                const struct in6_...`
  - `HASHMAP_FOREACH_KEY` (function, line 491) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `dhcp_pd_calculate_subnet_prefix` (function, line 519) `static int dhcp_pd_calculate_subnet_prefix(
                const struct in6_addr *pd_prefix,
   ...`
  - `dhcp_pd_get_preferred_subnet_prefix` (function, line 545) `static int dhcp_pd_get_preferred_subnet_prefix(
                Link *link,
                const...`
  - `dhcp_pd_assign_subnet_prefix` (function, line 604) `static int dhcp_pd_assign_subnet_prefix(
                Link *link,
                const struct...`
  - `dhcp_pd_prepare` (function, line 651) `static int dhcp_pd_prepare(Link *link)`
  - `dhcp_pd_finalize` (function, line 667) `static int dhcp_pd_finalize(Link *link)`
  - `dhcp_pd_mark_unreachable_route` (function, line 688) `static void dhcp_pd_mark_unreachable_route(Manager *manager, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 693) `SET_FOREACH(route, manager->routes)`
  - `dhcp_pd_remove_unreachable_route` (function, line 706) `static int dhcp_pd_remove_unreachable_route(Manager *manager, NetworkConfigSource source, bool on...`
  - `SET_FOREACH` (function, line 713) `SET_FOREACH(route, manager->routes)`
  - `dhcp_pd_prefix_lost` (function, line 730) `static void dhcp_pd_prefix_lost(Link *uplink, NetworkConfigSource source)`
  - `HASHMAP_FOREACH` (function, line 737) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp4_pd_prefix_lost` (function, line 751) `void dhcp4_pd_prefix_lost(Link *uplink)`
  - `dhcp6_pd_prefix_lost` (function, line 764) `void dhcp6_pd_prefix_lost(Link *uplink)`
  - `dhcp4_unreachable_route_handler` (function, line 768) `static int dhcp4_unreachable_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req,...`
  - `dhcp6_unreachable_route_handler` (function, line 786) `static int dhcp6_unreachable_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req,...`
  - `dhcp_request_unreachable_route` (function, line 804) `static int dhcp_request_unreachable_route(
                Link *link,
                const stru...`
  - `dhcp4_request_unreachable_route` (function, line 870) `static int dhcp4_request_unreachable_route(
                Link *link,
                const str...`
  - `dhcp6_request_unreachable_route` (function, line 887) `static int dhcp6_request_unreachable_route(
                Link *link,
                const str...`
  - `dhcp_pd_prefix_add` (function, line 904) `static int dhcp_pd_prefix_add(Link *link, const struct in6_addr *prefix, uint8_t prefixlen)`
  - `dhcp4_pd_request_default_gateway_on_6rd_tunnel` (function, line 938) `static int dhcp4_pd_request_default_gateway_on_6rd_tunnel(Link *link, const struct in_addr *br_ad...`
  - `dhcp4_calculate_pd_prefix` (function, line 976) `static void dhcp4_calculate_pd_prefix(
                const struct in_addr *ipv4address,
       ...`
  - `dhcp4_pd_assign_subnet_prefix` (function, line 1002) `static int dhcp4_pd_assign_subnet_prefix(Link *link, Link *uplink)`
  - `dhcp4_pd_6rd_tunnel_create_handler` (function, line 1049) `static int dhcp4_pd_6rd_tunnel_create_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `dhcp4_pd_prefix_acquired` (function, line 1070) `int dhcp4_pd_prefix_acquired(Link *uplink)`
  - `HASHMAP_FOREACH` (function, line 1128) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp6_pd_assign_subnet_prefixes` (function, line 1147) `static int dhcp6_pd_assign_subnet_prefixes(Link *link, Link *uplink)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1158) `FOREACH_DHCP6_PD_PREFIX(uplink->dhcp6_lease)`
  - `dhcp6_pd_prefix_acquired` (function, line 1190) `int dhcp6_pd_prefix_acquired(Link *uplink)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1207) `FOREACH_DHCP6_PD_PREFIX(uplink->dhcp6_lease)`
  - `HASHMAP_FOREACH` (function, line 1239) `HASHMAP_FOREACH(link, uplink->manager->links_by_index)`
  - `dhcp4_pd_uplink_is_ready` (function, line 1258) `static bool dhcp4_pd_uplink_is_ready(Link *link)`
  - `dhcp6_pd_uplink_is_ready` (function, line 1279) `static bool dhcp6_pd_uplink_is_ready(Link *link)`
  - `dhcp_pd_find_uplink` (function, line 1300) `int dhcp_pd_find_uplink(Link *link, Link **ret)`
  - `HASHMAP_FOREACH` (function, line 1332) `HASHMAP_FOREACH(uplink, link->manager->links_by_index)`
  - `dhcp_request_prefix_delegation` (function, line 1348) `int dhcp_request_prefix_delegation(Link *link)`
  - `link_drop_dhcp_pd_config` (function, line 1369) `int link_drop_dhcp_pd_config(Link *link, Network *network)`
  - `network_adjust_dhcp_prefix_delegation` (function, line 1398) `void network_adjust_dhcp_prefix_delegation(Network *network)`
  - `FOREACH_ARRAY` (function, line 1410) `FOREACH_ARRAY(nft_set, network->dhcp_pd_nft_set_context.sets, network->dhcp_pd_nft_set_context.n_...`
  - `config_parse_dhcp_pd_subnet_id` (function, line 1419) `int config_parse_dhcp_pd_subnet_id(
                const char *unit,
                const char ...`
  - `config_parse_dhcp_pd_prefix_route_type` (function, line 1463) `int config_parse_dhcp_pd_prefix_route_type(
                const char *unit,
                con...`
  - `assert` (function, line 33) `assert(link);`
  - `hashmap_remove2` (function, line 71) `hashmap_remove2(link->manager->links_by_dhcp_pd_subnet_prefix, prefix, &key);`
  - `free` (function, line 73) `free(key);`
  - `in6_addr_mask` (function, line 132) `in6_addr_mask(&prefix, 64);`
  - `assert_not_reached` (function, line 200) `default: assert_not_reached();`
  - `log_debug` (function, line 209) `else log_debug("%s NFT set entry: family %s, table %s, set %s, IP prefix %s", add ? "Added" : "Deleted", nfproto_to_string(nft_set->nfproto), nft_set->table, nft_set->set, IN_ADDR_PREFIX_TO_STRING(rou`
  - `RET_GATHER` (function, line 247) `RET_GATHER(ret, route_remove_and_cancel(route, link->manager));`
  - `log_link_debug` (function, line 298) `log_link_debug(link, "%s(): DHCP-PD addresses and routes are not set.", __func__);`
  - `link_check_ready` (function, line 332) `link_check_ready(link);`
  - `route_unmark` (function, line 389) `else route_unmark(existing);`
  - `log_link_full` (function, line 424) `log_link_full(link, log_level, "DHCP-PD address %s (valid %s, preferred %s)", IN6_ADDR_PREFIX_TO_STRING(&address->in_addr.in6, address->prefixlen), FORMAT_LIFETIME(address->lifetime_valid_usec), FORMA`
  - `address_unmark` (function, line 441) `else address_unmark(existing);`
  - `link_request_address` (function, line 443) `return link_request_address(link, address, &link->dhcp_pd_messages, dhcp_pd_address_handler, NULL);`
  - `SET_FLAG` (function, line 504) `SET_FLAG(address->flags, IFA_F_MANAGETEMPADDR, link->network->dhcp_pd_manage_temporary_address);`
  - `link_mark_addresses` (function, line 661) `link_mark_addresses(link, NETWORK_CONFIG_SOURCE_DHCP_PD);`
  - `manager_mark_routes` (function, line 663) `manager_mark_routes(link->manager, link, NETWORK_CONFIG_SOURCE_DHCP_PD);`
  - `route_mark` (function, line 702) `route_mark(route);`
  - `set_clear` (function, line 748) `set_clear(uplink->dhcp_pd_prefixes);`
  - `log_link_message_warning_errno` (function, line 1063) `log_link_message_warning_errno(link, m, r, "Failed to create tunnel device for DHCPv4 6rd");`
  - `link_enter_failed` (function, line 1064) `link_enter_failed(link);`
  - `sd_dhcp_lease_has_6rd` (function, line 1276) `return sd_dhcp_lease_has_6rd(link->dhcp_lease);`
  - `sd_dhcp6_lease_has_pd_prefix` (function, line 1297) `return sd_dhcp6_lease_has_pd_prefix(link->dhcp6_lease);`
  - `log_warning` (function, line 1413) `log_warning("%s: In [DHCPPrefixDelegation] section, when Assign= is disabled, " "NFTSet=address:... is not supported and will be ignored.", network->filename);`
  - `log_syntax` (function, line 1447) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=, ignoring assignment: %s", lvalue, rvalue);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/ipv6_route.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/network/netdev/tunnel.h`, `src/network/networkd-address-generation.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-radv.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/shared/in-addr-prefix-util.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-radv.h`

## src/network/networkd-dhcp-prefix-delegation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_dhcp_pd_is_enabled` (function, line 5) `bool link_dhcp_pd_is_enabled(Link *link);`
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
  - `CONFIG_PARSER_PROTOTYPE` (function, line 18) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp_pd_subnet_id);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link.c`, `src/network/networkd-radv.c`

## src/network/networkd-dhcp-server-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_leases` (function, line 13) `static int property_get_leases(
                sd_bus *bus,
                const char *path,
  ...`
  - `HASHMAP_FOREACH` (function, line 39) `HASHMAP_FOREACH(lease, s->bound_leases_by_client_id)`
  - `dhcp_server_emit_changed_strv` (function, line 76) `static int dhcp_server_emit_changed_strv(Link *link, char **properties)`
  - `dhcp_server_callback` (function, line 95) `void dhcp_server_callback(sd_dhcp_server *s, uint64_t event, void *data)`
  - `assert` (function, line 26) `assert(reply);`
  - `sd_bus_message_close_container` (function, line 73) `return sd_bus_message_close_container(reply);`
  - `sd_bus_emit_properties_changed_strv` (function, line 88) `return sd_bus_emit_properties_changed_strv( link->manager->bus, path, "org.freedesktop.network1.DHCPServer", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-dhcp-server-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_server_callback` (function, line 7) `void dhcp_server_callback(sd_dhcp_server *server, uint64_t event, void *data);`
  - `dhcp_server_object` (variable, line 5) `extern const BusObjectImplementation dhcp_server_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp-server-static-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp_static_lease_free` (function, line 11) `static DHCPStaticLease* dhcp_static_lease_free(DHCPStaticLease *static_lease)`
  - `dhcp_static_lease_new` (function, line 31) `static int dhcp_static_lease_new(DHCPStaticLease **ret)`
  - `lease_new_static` (function, line 44) `static int lease_new_static(Network *network, const char *filename, unsigned section_line, DHCPSt...`
  - `static_lease_verify` (function, line 79) `static int static_lease_verify(DHCPStaticLease *static_lease)`
  - `network_drop_invalid_static_leases` (function, line 102) `void network_drop_invalid_static_leases(Network *network)`
  - `config_parse_dhcp_static_lease_address` (function, line 112) `int config_parse_dhcp_static_lease_address(
                const char *unit,
                con...`
  - `config_parse_dhcp_static_lease_hwaddr` (function, line 161) `int config_parse_dhcp_static_lease_hwaddr(
                const char *unit,
                cons...`
  - `config_parse_dhcp_static_lease_hostname` (function, line 220) `int config_parse_dhcp_static_lease_hostname(
                const char *unit,
                co...`
  - `config_section_free` (function, line 18) `config_section_free(static_lease->section);`
  - `free` (function, line 20) `free(static_lease->client_id);`
  - `mfree` (function, line 22) `return mfree(static_lease);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 24) `DEFINE_SECTION_CLEANUP_FUNCTIONS(DHCPStaticLease, dhcp_static_lease_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 26) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( static_lease_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, DHCPStaticLease, dhcp_static_lease_free);`
  - `assert` (function, line 34) `assert(ret);`
  - `HASHMAP_FOREACH` (function, line 107) `HASHMAP_FOREACH(static_lease, network->dhcp_static_leases_by_section) if (static_lease_verify(static_lease) < 0) dhcp_static_lease_free(static_lease);`
  - `TAKE_PTR` (function, line 140) `TAKE_PTR(lease);`
  - `log_syntax` (function, line 146) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse IPv4 address for DHCPv4 static lease, ignoring assignment: %s", rvalue);`
  - `memcpy` (function, line 212) `memcpy(c + 1, &hwaddr, ETH_ALEN);`
  - `free_and_replace` (function, line 213) `free_and_replace(lease->client_id, c);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`

## src/network/networkd-dhcp-server-static-lease.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPStaticLease` (struct, line 9)
  - `network_drop_invalid_static_leases` (function, line 18) `void network_drop_invalid_static_leases(Network *network);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 20) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp_static_lease_address);`
- Depends on: `src/include/override/netinet/in.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-network.c`

## src/network/networkd-dhcp-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_dhcp4_server_enabled` (function, line 36) `static bool link_dhcp4_server_enabled(Link *link)`
  - `network_adjust_dhcp_server` (function, line 51) `int network_adjust_dhcp_server(Network *network, Set **addresses)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 74) `ORDERED_HASHMAP_FOREACH(address, network->addresses_by_section)`
  - `link_get_dhcp_server_persist_leases` (function, line 156) `static DHCPServerPersistLeases link_get_dhcp_server_persist_leases(Link *link)`
  - `link_get_dhcp_server_lease_file` (function, line 170) `static int link_get_dhcp_server_lease_file(Link *link, int *ret_dir_fd, char **ret_path)`
  - `address_acquire_from_dhcp_server_leases_file` (function, line 210) `int address_acquire_from_dhcp_server_leases_file(Link *link, const Address *address, union in_add...`
  - `link_start_dhcp4_server` (function, line 260) `int link_start_dhcp4_server(Link *link)`
  - `manager_toggle_dhcp4_server_state` (function, line 299) `void manager_toggle_dhcp4_server_state(Manager *manager, bool start)`
  - `HASHMAP_FOREACH` (function, line 305) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `dhcp_server_find_uplink` (function, line 326) `static int dhcp_server_find_uplink(Link *link, Link **ret)`
  - `link_push_uplink_to_dhcp_server` (function, line 346) `static int link_push_uplink_to_dhcp_server(
                Link *link,
                sd_dhcp_l...`
  - `STRV_FOREACH` (function, line 395) `STRV_FOREACH(i, link->network->ntp)`
  - `dhcp4_server_parse_dns_server_string_and_warn` (function, line 452) `static int dhcp4_server_parse_dns_server_string_and_warn(
                const char *string,
   ...`
  - `dhcp4_server_set_dns_from_resolve_conf` (function, line 491) `static int dhcp4_server_set_dns_from_resolve_conf(Link *link)`
  - `dhcp_server_set_domain` (function, line 533) `static int dhcp_server_set_domain(Link *link)`
  - `dhcp4_server_configure` (function, line 563) `static int dhcp4_server_configure(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 719) `ORDERED_HASHMAP_FOREACH(p, link->network->dhcp_server_send_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 727) `ORDERED_HASHMAP_FOREACH(p, link->network->dhcp_server_send_vendor_options)`
  - `HASHMAP_FOREACH` (function, line 735) `HASHMAP_FOREACH(static_lease, link->network->dhcp_static_leases_by_section)`
  - `dhcp_server_is_ready_to_configure` (function, line 755) `static bool dhcp_server_is_ready_to_configure(Link *link)`
  - `dhcp_server_process_request` (function, line 787) `static int dhcp_server_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp_server` (function, line 802) `int link_request_dhcp_server(Link *link)`
  - `config_parse_dhcp_server_relay_agent_suboption` (function, line 821) `int config_parse_dhcp_server_relay_agent_suboption(
                const char *unit,
           ...`
  - `config_parse_dhcp_server_emit` (function, line 853) `int config_parse_dhcp_server_emit(
                const char *unit,
                const char *...`
  - `config_parse_dhcp_server_address` (function, line 915) `int config_parse_dhcp_server_address(
                const char *unit,
                const cha...`
  - `config_parse_dhcp_server_ipv6_only_preferred` (function, line 960) `int config_parse_dhcp_server_ipv6_only_preferred(
                const char *unit,
             ...`
  - `assert` (function, line 38) `assert(link);`
  - `log_warning` (function, line 62) `log_warning("%s: DHCPServer= is enabled for bond slave. Disabling DHCP server.", network->filename);`
  - `assert_not_reached` (function, line 206) `default: assert_not_reached();`
  - `log_link_debug` (function, line 295) `log_link_debug(link, "Offering DHCPv4 leases");`
  - `sd_dhcp_server_set_servers` (function, line 449) `return sd_dhcp_server_set_servers(s, what, addresses, n_addresses);`
  - `log_warning_errno` (function, line 471) `log_warning_errno(r, "Failed to parse DNS server address '%s', ignoring: %m", word);`
  - `sd_dhcp_server_set_dns` (function, line 530) `return sd_dhcp_server_set_dns(link->dhcp_server, addresses, n_addresses);`
  - `sd_dhcp_server_set_domain_name` (function, line 560) `return sd_dhcp_server_set_domain_name(link->dhcp_server, domain);`
  - `manager_notify_hook_filters` (function, line 750) `manager_notify_hook_filters(link->manager);`
  - `log_syntax` (function, line 847) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Failed to parse %s=%s'. Invalid format, ignoring.", lvalue, rvalue);`
  - `free_and_strdup` (function, line 851) `return free_and_strdup(suboption_value, empty_to_null(p));`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 1008) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN( dhcp_server_persist_leases, DHCPServerPersistLeases, DHCP_SERVER_PERSIST_LEASES_YES);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 1013) `DEFINE_CONFIG_PARSE_ENUM( config_parse_dhcp_server_persist_leases, dhcp_server_persist_leases, DHCPServerPersistLeases);`
- Depends on: `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/network-common.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route-util.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`, `src/shared/hostname-setup.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-dhcp-server.h`

## src/network/networkd-dhcp-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPServerPersistLeases` (enum, line 6)
  - `network_adjust_dhcp_server` (function, line 13) `int network_adjust_dhcp_server(Network *network, Set **addresses);`
  - `address_acquire_from_dhcp_server_leases_file` (function, line 15) `int address_acquire_from_dhcp_server_leases_file(Link *link, const Address *address, union in_addr_union *ret);`
  - `link_request_dhcp_server` (function, line 16) `int link_request_dhcp_server(Link *link);`
  - `link_start_dhcp4_server` (function, line 17) `int link_start_dhcp4_server(Link *link);`
  - `manager_toggle_dhcp4_server_state` (function, line 19) `void manager_toggle_dhcp4_server_state(Manager *manager, bool start);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 20) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp_server_relay_agent_suboption);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-link.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-network.h`

## src/network/networkd-dhcp4-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dhcp_client_state` (function, line 13) `static int property_get_dhcp_client_state(
                sd_bus *bus,
                const cha...`
  - `dhcp_client_emit_changed` (function, line 34) `static int dhcp_client_emit_changed(Link *link, char **properties)`
  - `dhcp_client_callback_bus` (function, line 53) `int dhcp_client_callback_bus(sd_dhcp_client *c, int event, void *userdata)`
  - `assert` (function, line 25) `assert(reply);`
  - `sd_bus_message_append` (function, line 31) `return sd_bus_message_append(reply, "s", dhcp_state_to_string(dhcp_client_get_state(c)));`
  - `sd_bus_emit_properties_changed_strv` (function, line 46) `return sd_bus_emit_properties_changed_strv( link->manager->bus, path, "org.freedesktop.network1.DHCPv4Client", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp-client.h`

## src/network/networkd-dhcp4-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_client_callback_bus` (function, line 7) `int dhcp_client_callback_bus(sd_dhcp_client *client, int event, void *userdata);`
  - `dhcp_client_object` (variable, line 5) `extern const BusObjectImplementation dhcp_client_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp4.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_adjust_dhcp4` (function, line 39) `void network_adjust_dhcp4(Network *network)`
  - `dhcp4_prefix_covers` (function, line 71) `static int dhcp4_prefix_covers(
                Link *link,
                const struct in_addr ...`
  - `dhcp4_get_router` (function, line 95) `static int dhcp4_get_router(Link *link, struct in_addr *ret)`
  - `FOREACH_ARRAY` (function, line 109) `FOREACH_ARRAY(router, routers, r)`
  - `dhcp4_get_classless_static_or_static_routes` (function, line 120) `static int dhcp4_get_classless_static_or_static_routes(Link *link, sd_dhcp_route ***ret_routes, s...`
  - `dhcp4_find_gateway_for_destination` (function, line 153) `static int dhcp4_find_gateway_for_destination(
                Link *link,
                const ...`
  - `FOREACH_ARRAY` (function, line 197) `FOREACH_ARRAY(e, routes, n_routes)`
  - `dhcp4_remove_address_and_routes` (function, line 245) `static int dhcp4_remove_address_and_routes(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 253) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 264) `SET_FOREACH(address, link->addresses)`
  - `dhcp4_address_get` (function, line 276) `static int dhcp4_address_get(Link *link, Address **ret)`
  - `SET_FOREACH` (function, line 281) `SET_FOREACH(address, link->addresses)`
  - `dhcp4_address_ready_callback` (function, line 295) `static int dhcp4_address_ready_callback(Address *address)`
  - `dhcp4_check_ready` (function, line 305) `int dhcp4_check_ready(Link *link)`
  - `dhcp4_route_handler` (function, line 347) `static int dhcp4_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link,...`
  - `dhcp4_request_route` (function, line 365) `static int dhcp4_request_route(Route *route, Link *link)`
  - `prefixroute_by_kernel` (function, line 414) `static bool prefixroute_by_kernel(Link *link)`
  - `dhcp4_request_prefix_route` (function, line 419) `static int dhcp4_request_prefix_route(Link *link, Route *rt)`
  - `dhcp4_request_route_to_gateway` (function, line 451) `static int dhcp4_request_route_to_gateway(Link *link, const Route *rt)`
  - `dhcp4_request_route_auto` (function, line 483) `static int dhcp4_request_route_auto(
                Route *route,
                Link *link,
  ...`
  - `dhcp4_request_classless_static_or_static_routes` (function, line 559) `static int dhcp4_request_classless_static_or_static_routes(Link *link)`
  - `FOREACH_ARRAY` (function, line 576) `FOREACH_ARRAY(e, routes, n_routes)`
  - `dhcp4_request_default_gateway` (function, line 604) `static int dhcp4_request_default_gateway(Link *link)`
  - `dhcp4_request_semi_static_routes` (function, line 651) `static int dhcp4_request_semi_static_routes(Link *link)`
  - `HASHMAP_FOREACH` (function, line 659) `HASHMAP_FOREACH(rt, link->network->routes_by_section)`
  - `dhcp4_request_routes_to_servers` (function, line 712) `static int dhcp4_request_routes_to_servers(
                Link *link,
                const str...`
  - `FOREACH_ARRAY` (function, line 724) `FOREACH_ARRAY(dst, servers, n_servers)`
  - `dhcp4_request_routes_to_dns` (function, line 755) `static int dhcp4_request_routes_to_dns(Link *link)`
  - `dhcp4_request_routes_to_ntp` (function, line 776) `static int dhcp4_request_routes_to_ntp(Link *link)`
  - `dhcp4_request_routes` (function, line 797) `static int dhcp4_request_routes(Link *link)`
  - `dhcp_reset_mtu` (function, line 830) `static int dhcp_reset_mtu(Link *link)`
  - `dhcp_reset_hostname` (function, line 845) `static int dhcp_reset_hostname(Link *link)`
  - `dhcp4_lease_lost` (function, line 869) `int dhcp4_lease_lost(Link *link)`
  - `dhcp4_address_handler` (function, line 902) `static int dhcp4_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `dhcp4_request_address` (function, line 919) `static int dhcp4_request_address(Link *link, bool announce)`
  - `dhcp4_request_address_and_routes` (function, line 1019) `static int dhcp4_request_address_and_routes(Link *link, bool announce)`
  - `dhcp_lease_renew` (function, line 1043) `static int dhcp_lease_renew(sd_dhcp_client *client, Link *link)`
  - `dhcp_lease_acquired` (function, line 1072) `static int dhcp_lease_acquired(sd_dhcp_client *client, Link *link)`
  - `dhcp_lease_ip_change` (function, line 1144) `static int dhcp_lease_ip_change(sd_dhcp_client *client, Link *link)`
  - `dhcp_server_is_filtered` (function, line 1154) `static int dhcp_server_is_filtered(Link *link, sd_dhcp_client *client)`
  - `dhcp4_handler` (function, line 1185) `static int dhcp4_handler(sd_dhcp_client *client, int event, void *userdata)`
  - `dhcp4_set_hostname` (function, line 1287) `static int dhcp4_set_hostname(Link *link)`
  - `dhcp4_set_client_identifier` (function, line 1316) `static int dhcp4_set_client_identifier(Link *link)`
  - `dhcp4_set_request_address` (function, line 1391) `static int dhcp4_set_request_address(Link *link)`
  - `SET_FOREACH` (function, line 1399) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 1420) `SET_FOREACH(a, link->addresses)`
  - `link_needs_dhcp_broadcast` (function, line 1436) `static bool link_needs_dhcp_broadcast(Link *link)`
  - `link_dhcp4_ipv6_only_mode` (function, line 1466) `static bool link_dhcp4_ipv6_only_mode(Link *link)`
  - `dhcp4_configure` (function, line 1478) `static int dhcp4_configure(Link *link)`
  - `SET_FOREACH` (function, line 1613) `SET_FOREACH(request_options, link->network->dhcp_request_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1621) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp_client_send_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1629) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp_client_send_vendor_options)`
  - `dhcp4_update_mac` (function, line 1699) `int dhcp4_update_mac(Link *link)`
  - `dhcp4_update_ipv6_connectivity` (function, line 1734) `int dhcp4_update_ipv6_connectivity(Link *link)`
  - `dhcp4_start_full` (function, line 1758) `int dhcp4_start_full(Link *link, bool set_ipv6_connectivity)`
  - `dhcp4_renew` (function, line 1795) `int dhcp4_renew(Link *link)`
  - `dhcp4_configure_duid` (function, line 1814) `static int dhcp4_configure_duid(Link *link)`
  - `dhcp4_process_request` (function, line 1824) `static int dhcp4_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp4_client` (function, line 1849) `int link_request_dhcp4_client(Link *link)`
  - `link_should_drop_dhcp4_config` (function, line 1868) `static bool link_should_drop_dhcp4_config(Link *link, Network *network)`
  - `link_drop_dhcp4_config` (function, line 1887) `int link_drop_dhcp4_config(Link *link, Network *network)`
  - `config_parse_dhcp_max_attempts` (function, line 1914) `int config_parse_dhcp_max_attempts(
                const char *unit,
                const char ...`
  - `config_parse_dhcp_ip_service_type` (function, line 1961) `int config_parse_dhcp_ip_service_type(
                const char *unit,
                const ch...`
  - `config_parse_dhcp_socket_priority` (function, line 1994) `int config_parse_dhcp_socket_priority(
                const char *unit,
                const ch...`
  - `config_parse_dhcp_fallback_lease_lifetime` (function, line 2030) `int config_parse_dhcp_fallback_lease_lifetime(
                const char *unit,
                ...`
  - `config_parse_dhcp_label` (function, line 2067) `int config_parse_dhcp_label(
                const char *unit,
                const char *filena...`
  - `assert` (function, line 41) `assert(network);`
  - `log_warning` (function, line 56) `log_warning("%s: ClientIdentifier= is set, although Anonymize=yes. Using ClientIdentifier=mac.", network->filename);`
  - `in4_addr_prefix_covers_full` (function, line 92) `return in4_addr_prefix_covers_full(&prefix, prefixlen, in_prefix, in_prefixlen);`
  - `RET_GATHER` (function, line 261) `RET_GATHER(ret, route_remove_and_cancel(route, link->manager));`
  - `log_link_debug` (function, line 313) `log_link_debug(link, "%s(): DHCPv4 address and routes are not set.", __func__);`
  - `link_check_ready` (function, line 343) `link_check_ready(link);`
  - `route_unmark` (function, line 409) `else route_unmark(existing);`
  - `link_request_route` (function, line 411) `return link_request_route(link, route, &link->dhcp4_messages, dhcp4_route_handler);`
  - `log_link_debug_errno` (function, line 672) `log_link_debug_errno(link, r, "DHCP: Cannot find suitable gateway for destination %s of semi-static route, ignoring: %m", IN4_ADDR_PREFIX_TO_STRING(&rt->dst.in, rt->dst_prefixlen));`
  - `log_link_info` (function, line 876) `log_link_info(link, "DHCP lease lost");`
  - `link_dirty` (function, line 890) `link_dirty(link);`
  - `link_request_static_routes` (function, line 899) `return link_request_static_routes(link, true);`
  - `log_struct` (function, line 970) `else log_struct(LOG_INFO, LOG_LINK_INTERFACE(link), LOG_LINK_MESSAGE(link, "DHCPv4 address "IPV4_ADDRESS_FMT_STR"/%u acquired from "IPV4_ADDRESS_FMT_STR, IPV4_ADDRESS_FMT_VAL(address), prefixlen, IPV4`
  - `SET_FLAG` (function, line 995) `SET_FLAG(addr->flags, IFA_F_NOPREFIXROUTE, !prefixroute_by_kernel(link));`
  - `address_unmark` (function, line 1009) `else address_unmark(existing);`
  - `link_mark_addresses` (function, line 1024) `link_mark_addresses(link, NETWORK_CONFIG_SOURCE_DHCP4);`
  - `manager_mark_routes` (function, line 1026) `manager_mark_routes(link->manager, link, NETWORK_CONFIG_SOURCE_DHCP4);`
  - `link_set_state` (function, line 1037) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `dhcp4_pd_prefix_lost` (function, line 1067) `dhcp4_pd_prefix_lost(link);`
  - `sd_dhcp_lease_unref` (function, line 1083) `sd_dhcp_lease_unref(link->dhcp_lease);`
  - `log_link_notice` (function, line 1199) `log_link_notice(link, "DHCPv4 connection considered critical, ignoring request to reconfigure it.");`
  - `link_enter_failed` (function, line 1212) `link_enter_failed(link);`
  - `log_link_warning` (function, line 1281) `else log_link_warning(link, "DHCP unknown event: %i", event);`
  - `assert_not_reached` (function, line 1385) `default: assert_not_reached();`
  - `sd_dhcp_client_set_request_address` (function, line 1407) `return sd_dhcp_client_set_request_address(link->dhcp_client, &a->in_addr.in);`
  - `sd_dhcp_client_send_renew` (function, line 1812) `return sd_dhcp_client_send_renew(link->dhcp_client);`
  - `dhcp_configure_duid` (function, line 1821) `return dhcp_configure_duid(link, link_get_dhcp4_duid(link));`
  - `unref` (function, line 1910) `* it will be unref()ed later when a new lease is acquired. */ link->dhcp_client = sd_dhcp_client_unref(link->dhcp_client);`
  - `log_syntax` (function, line 1946) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse DHCP maximum attempts, ignoring: %s", rvalue);`
  - `free_and_strdup_warn` (function, line 2096) `return free_and_strdup_warn(label, rvalue);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 2104) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(dhcp_client_identifier, DHCPClientIdentifier);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/ip.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/libsystemd/sd-device/device-private.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/conf-parser.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-dhcp-protocol.h`, `src/systemd/sd-ipv4ll.h`

## src/network/networkd-dhcp4.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPClientIdentifier` (enum, line 6)
  - `dhcp4_start` (function, line 17) `static inline int dhcp4_start(Link *link)`
  - `network_adjust_dhcp4` (function, line 12) `void network_adjust_dhcp4(Network *network);`
  - `dhcp4_update_mac` (function, line 14) `int dhcp4_update_mac(Link *link);`
  - `dhcp4_update_ipv6_connectivity` (function, line 15) `int dhcp4_update_ipv6_connectivity(Link *link);`
  - `dhcp4_start_full` (function, line 16) `int dhcp4_start_full(Link *link, bool set_ipv6_connectivity);`
  - `dhcp4_renew` (function, line 20) `int dhcp4_renew(Link *link);`
  - `dhcp4_lease_lost` (function, line 21) `int dhcp4_lease_lost(Link *link);`
  - `dhcp4_check_ready` (function, line 22) `int dhcp4_check_ready(Link *link);`
  - `link_request_dhcp4_client` (function, line 23) `int link_request_dhcp4_client(Link *link);`
  - `link_drop_dhcp4_config` (function, line 25) `int link_drop_dhcp4_config(Link *link, Network *network);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 26) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp_client_identifier);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan.c`

## src/network/networkd-dhcp6-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_dhcp6_client_state` (function, line 13) `static int property_get_dhcp6_client_state(
                sd_bus *bus,
                const ch...`
  - `dhcp6_client_emit_changed_strv` (function, line 34) `static int dhcp6_client_emit_changed_strv(Link *link, char **properties)`
  - `dhcp6_client_callback_bus` (function, line 53) `void dhcp6_client_callback_bus(sd_dhcp6_client *c, int event, void *userdata)`
  - `assert` (function, line 25) `assert(reply);`
  - `sd_bus_message_append` (function, line 31) `return sd_bus_message_append(reply, "s", dhcp6_state_to_string(dhcp6_client_get_state(c)));`
  - `sd_bus_emit_properties_changed_strv` (function, line 46) `return sd_bus_emit_properties_changed_strv( link->manager->bus, path, "org.freedesktop.network1.DHCPv6Client", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-dhcp6-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp6_client_callback_bus` (function, line 7) `void dhcp6_client_callback_bus(sd_dhcp6_client *client, int event, void *userdata);`
  - `dhcp6_client_object` (variable, line 5) `extern const BusObjectImplementation dhcp6_client_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-dhcp6.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_dhcp6_with_address_enabled` (function, line 31) `bool link_dhcp6_with_address_enabled(Link *link)`
  - `link_get_dhcp6_client_start_mode` (function, line 38) `static DHCP6ClientStartMode link_get_dhcp6_client_start_mode(Link *link)`
  - `dhcp6_remove` (function, line 56) `static int dhcp6_remove(Link *link, bool only_marked)`
  - `SET_FOREACH` (function, line 67) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 76) `SET_FOREACH(address, link->addresses)`
  - `dhcp6_address_ready_callback` (function, line 88) `static int dhcp6_address_ready_callback(Address *address)`
  - `dhcp6_check_ready` (function, line 101) `int dhcp6_check_ready(Link *link)`
  - `dhcp6_address_handler` (function, line 140) `static int dhcp6_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `verify_dhcp6_address` (function, line 157) `static int verify_dhcp6_address(Link *link, const Address *address)`
  - `dhcp6_request_address` (function, line 193) `static int dhcp6_request_address(
                Link *link,
                const struct in6_ad...`
  - `dhcp6_address_acquired` (function, line 237) `static int dhcp6_address_acquired(Link *link)`
  - `FOREACH_DHCP6_ADDRESS` (function, line 252) `FOREACH_DHCP6_ADDRESS(link->dhcp6_lease)`
  - `dhcp6_request_hostname` (function, line 275) `static int dhcp6_request_hostname(Link *link)`
  - `dhcp6_lease_ip_acquired` (function, line 305) `static int dhcp6_lease_ip_acquired(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_lease_information_acquired` (function, line 351) `static int dhcp6_lease_information_acquired(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_lease_lost` (function, line 368) `static int dhcp6_lease_lost(Link *link)`
  - `dhcp6_handler` (function, line 391) `static void dhcp6_handler(sd_dhcp6_client *client, int event, void *userdata)`
  - `dhcp6_start_on_ra` (function, line 425) `int dhcp6_start_on_ra(Link *link, bool information_request)`
  - `dhcp6_start` (function, line 484) `int dhcp6_start(Link *link)`
  - `dhcp6_set_hostname` (function, line 531) `static int dhcp6_set_hostname(sd_dhcp6_client *client, Link *link)`
  - `dhcp6_set_identifier` (function, line 560) `static int dhcp6_set_identifier(Link *link, sd_dhcp6_client *client)`
  - `dhcp6_configure` (function, line 605) `static int dhcp6_configure(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 636) `ORDERED_HASHMAP_FOREACH(send_option, link->network->dhcp6_client_send_options)`
  - `SET_FOREACH` (function, line 703) `SET_FOREACH(request_options, link->network->dhcp6_request_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 727) `ORDERED_HASHMAP_FOREACH(vendor_option, link->network->dhcp6_client_send_vendor_options)`
  - `dhcp6_update_mac` (function, line 779) `int dhcp6_update_mac(Link *link)`
  - `dhcp6_process_request` (function, line 809) `static int dhcp6_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_dhcp6_client` (function, line 838) `int link_request_dhcp6_client(Link *link)`
  - `link_drop_dhcp6_config` (function, line 857) `int link_drop_dhcp6_config(Link *link, Network *network)`
  - `link_serialize_dhcp6_client` (function, line 881) `int link_serialize_dhcp6_client(Link *link, FILE *f)`
  - `config_parse_dhcp6_pd_prefix_hint` (function, line 902) `int config_parse_dhcp6_pd_prefix_hint(
                const char *unit,
                const ch...`
  - `assert` (function, line 40) `assert(link);`
  - `RET_GATHER` (function, line 73) `RET_GATHER(ret, route_remove_and_cancel(route, link->manager));`
  - `log_link_debug` (function, line 109) `log_link_debug(link, "%s(): DHCPv6 addresses and routes are not set.", __func__);`
  - `link_check_ready` (function, line 136) `link_check_ready(link);`
  - `log_link_full` (function, line 167) `log_link_full(link, /* Downgrade the log level if the address already exists or has been requested. */ existing ? LOG_DEBUG : LOG_INFO, "DHCPv6 address %s (valid %s, preferred %s)", IN6_ADDR_PREFIX_TO`
  - `address_unmark` (function, line 227) `else address_unmark(existing);`
  - `link_mark_addresses` (function, line 310) `link_mark_addresses(link, NETWORK_CONFIG_SOURCE_DHCP6);`
  - `dhcp6_pd_prefix_lost` (function, line 334) `dhcp6_pd_prefix_lost(link);`
  - `unref_and_replace_full` (function, line 362) `unref_and_replace_full(link->dhcp6_lease, lease, sd_dhcp6_lease_ref, sd_dhcp6_lease_unref);`
  - `link_dirty` (function, line 364) `link_dirty(link);`
  - `log_link_info` (function, line 377) `log_link_info(link, "DHCPv6 lease lost");`
  - `log_link_warning` (function, line 419) `else log_link_warning(link, "DHCPv6 unknown event: %d", event);`
  - `unref` (function, line 877) `* it will be unref()ed later when a new lease is acquired. */ link->dhcp6_client = sd_dhcp6_client_unref(link->dhcp6_client);`
  - `log_syntax` (function, line 926) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=%s, ignoring assignment.", lvalue, rvalue);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 942) `DEFINE_CONFIG_PARSE_ENUM(config_parse_dhcp6_client_start_mode, dhcp6_client_start_mode, DHCP6ClientStartMode);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 950) `DEFINE_STRING_TABLE_LOOKUP(dhcp6_client_start_mode, DHCP6ClientStartMode);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/if_addr.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-prefix-delegation.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ntp.h`, `src/network/networkd-queue.h`, `src/network/networkd-route.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/conf-parser.h`, `src/shared/hostname-setup.h`, `src/systemd/sd-dhcp6-protocol.h`

## src/network/networkd-dhcp6.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCP6ClientStartMode` (enum, line 6)
  - `link_dhcp6_with_address_enabled` (function, line 13) `bool link_dhcp6_with_address_enabled(Link *link);`
  - `dhcp6_check_ready` (function, line 15) `int dhcp6_check_ready(Link *link);`
  - `dhcp6_update_mac` (function, line 16) `int dhcp6_update_mac(Link *link);`
  - `dhcp6_start` (function, line 17) `int dhcp6_start(Link *link);`
  - `dhcp6_start_on_ra` (function, line 18) `int dhcp6_start_on_ra(Link *link, bool information_request);`
  - `link_request_dhcp6_client` (function, line 19) `int link_request_dhcp6_client(Link *link);`
  - `link_drop_dhcp6_config` (function, line 21) `int link_drop_dhcp6_config(Link *link, Network *network);`
  - `link_serialize_dhcp6_client` (function, line 22) `int link_serialize_dhcp6_client(Link *link, FILE *f);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 24) `CONFIG_PARSER_PROTOTYPE(config_parse_dhcp6_pd_prefix_hint);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 28) `DECLARE_STRING_TABLE_LOOKUP(dhcp6_client_start_mode, DHCP6ClientStartMode);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan.c`

## src/network/networkd-dns.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_use_domains` (function, line 16) `UseDomains link_get_use_domains(Link *link, NetworkConfigSource proto)`
  - `link_get_use_dns` (function, line 65) `bool link_get_use_dns(Link *link, NetworkConfigSource proto)`
  - `link_get_use_dnr` (function, line 102) `bool link_get_use_dnr(Link *link, NetworkConfigSource proto)`
  - `config_parse_domains` (function, line 133) `int config_parse_domains(
                const char *unit,
                const char *filename,...`
  - `config_parse_dns` (function, line 210) `int config_parse_dns(
                const char *unit,
                const char *filename,
   ...`
  - `config_parse_dnssec_negative_trust_anchors` (function, line 269) `int config_parse_dnssec_negative_trust_anchors(
                const char *unit,
               ...`
  - `assert` (function, line 19) `assert(link);`
  - `assert_not_reached` (function, line 42) `default: assert_not_reached();`
  - `log_syntax` (function, line 168) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to extract search or route domain, ignoring: %s", rvalue);`
  - `in_addr_full_free` (function, line 232) `in_addr_full_free(n->dns[i]);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 326) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(use_domains, UseDomains, USE_DOMAINS_YES);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hostname-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/network/networkd-dns.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/dns-domain.h`

## src/network/networkd-dns.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UseDomains` (enum, line 7)
  - `link_get_use_domains` (function, line 14) `UseDomains link_get_use_domains(Link *link, NetworkConfigSource proto);`
  - `link_get_use_dns` (function, line 16) `bool link_get_use_dns(Link *link, NetworkConfigSource proto);`
  - `link_get_use_dnr` (function, line 17) `bool link_get_use_dnr(Link *link, NetworkConfigSource proto);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 18) `DECLARE_STRING_TABLE_LOOKUP(use_domains, UseDomains);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 20) `CONFIG_PARSER_PROTOTYPE(config_parse_domains);`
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
  - `link_ipv4acd_supported` (function, line 26) `bool link_ipv4acd_supported(Link *link)`
  - `address_ipv4acd_enabled` (function, line 53) `static bool address_ipv4acd_enabled(Link *link, const Address *address)`
  - `link_ipv4acd_enabled` (function, line 70) `bool link_ipv4acd_enabled(Link *link)`
  - `ipv4acd_bound` (function, line 82) `bool ipv4acd_bound(Link *link, const Address *address)`
  - `static_ipv4acd_address_remove` (function, line 98) `static int static_ipv4acd_address_remove(Link *link, Address *address, bool on_conflict)`
  - `dhcp4_address_on_conflict` (function, line 121) `static int dhcp4_address_on_conflict(Link *link)`
  - `on_acd` (function, line 144) `static void on_acd(sd_ipv4acd *acd, int event, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 153) `HASHMAP_FOREACH_KEY(val, key, link->ipv4acd_by_address)
                if (val == acd)`
  - `ipv4acd_check_mac` (function, line 193) `static int ipv4acd_check_mac(sd_ipv4acd *acd, const struct ether_addr *mac, void *userdata)`
  - `ipv4acd_start_one` (function, line 207) `static int ipv4acd_start_one(Link *link, sd_ipv4acd *acd)`
  - `ipv4acd_configure` (function, line 220) `int ipv4acd_configure(Link *link, const Address *address)`
  - `ipv4acd_detach` (function, line 298) `void ipv4acd_detach(Link *link, const Address *address)`
  - `ipv4acd_update_mac` (function, line 310) `int ipv4acd_update_mac(Link *link)`
  - `HASHMAP_FOREACH` (function, line 321) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_start` (function, line 330) `int ipv4acd_start(Link *link)`
  - `HASHMAP_FOREACH` (function, line 336) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_stop` (function, line 345) `int ipv4acd_stop(Link *link)`
  - `HASHMAP_FOREACH` (function, line 351) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `ipv4acd_set_ifname` (function, line 360) `int ipv4acd_set_ifname(Link *link)`
  - `HASHMAP_FOREACH` (function, line 366) `HASHMAP_FOREACH(acd, link->ipv4acd_by_address)`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 17) `DEFINE_PRIVATE_HASH_OPS_FULL( ipv4acd_hash_ops, Address, address_hash_func, address_compare_func, address_unref, sd_ipv4acd, sd_ipv4acd_unref);`
  - `assert` (function, line 28) `assert(link);`
  - `log_link_debug` (function, line 110) `else log_link_debug(link, "Removing address %s, as the ACD client is stopped.", IN4_ADDR_TO_STRING(&address->in_addr.in));`
  - `log_link_warning` (function, line 127) `log_link_warning(link, "Dropping DHCPv4 lease, as an address conflict was detected.");`
  - `assert_not_reached` (function, line 188) `default: assert_not_reached();`
  - `sd_ipv4acd_start` (function, line 217) `return sd_ipv4acd_start(acd, /* reset_conflicts= */ true);`
  - `TAKE_PTR` (function, line 293) `TAKE_PTR(a);`
  - `sd_ipv4acd_unref` (function, line 307) `sd_ipv4acd_unref(hashmap_remove2(link->ipv4acd_by_address, address, (void**) &a));`
  - `address_unref` (function, line 308) `address_unref(a);`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/netdev/ipvlan.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-ipv4acd.h`

## src/network/networkd-ipv4acd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_ipv4acd_supported` (function, line 5) `bool link_ipv4acd_supported(Link *link);`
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
  - `link_ipv4ll_enabled` (function, line 19) `bool link_ipv4ll_enabled(Link *link)`
  - `address_new_from_ipv4ll` (function, line 34) `static int address_new_from_ipv4ll(Link *link, Address **ret)`
  - `ipv4ll_address_lost` (function, line 62) `static int ipv4ll_address_lost(Link *link)`
  - `ipv4ll_address_handler` (function, line 82) `static int ipv4ll_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `ipv4ll_address_claimed` (function, line 99) `static int ipv4ll_address_claimed(sd_ipv4ll *ll, Link *link)`
  - `ipv4ll_handler` (function, line 124) `static void ipv4ll_handler(sd_ipv4ll *ll, int event, void *userdata)`
  - `ipv4ll_check_mac` (function, line 167) `static int ipv4ll_check_mac(sd_ipv4ll *ll, const struct ether_addr *mac, void *userdata)`
  - `ipv4ll_set_address` (function, line 181) `static int ipv4ll_set_address(Link *link)`
  - `SET_FOREACH` (function, line 191) `SET_FOREACH(a, link->addresses)`
  - `SET_FOREACH` (function, line 206) `SET_FOREACH(a, link->addresses)`
  - `ipv4ll_configure` (function, line 226) `int ipv4ll_configure(Link *link)`
  - `ipv4ll_start` (function, line 277) `int ipv4ll_start(Link *link)`
  - `link_drop_ipv4ll_config` (function, line 305) `int link_drop_ipv4ll_config(Link *link, Network *network)`
  - `SET_FOREACH` (function, line 322) `SET_FOREACH(a, link->addresses)`
  - `ipv4ll_update_mac` (function, line 334) `int ipv4ll_update_mac(Link *link)`
  - `config_parse_ipv4ll` (function, line 347) `int config_parse_ipv4ll(
                const char *unit,
                const char *filename,
...`
  - `config_parse_ipv4ll_address` (function, line 388) `int config_parse_ipv4ll_address(
                const char *unit,
                const char *fi...`
  - `assert` (function, line 21) `assert(link);`
  - `log_link_debug` (function, line 76) `log_link_debug(link, "IPv4 link-local release "IPV4_ADDRESS_FMT_STR, IPV4_ADDRESS_FMT_VAL(address->in_addr.in));`
  - `address_remove_and_cancel` (function, line 79) `return address_remove_and_cancel(address, link);`
  - `link_check_ready` (function, line 95) `link_check_ready(link);`
  - `link_request_address` (function, line 121) `return link_request_address(link, address, NULL, ipv4ll_address_handler, NULL);`
  - `link_enter_failed` (function, line 138) `link_enter_failed(link);`
  - `log_link_warning_errno` (function, line 151) `log_link_warning_errno(link, r, "Could not acquire IPv4 link-local address: %m");`
  - `log_link_error_errno` (function, line 158) `log_link_error_errno(link, r, "Failed to configure ipv4ll address: %m");`
  - `log_link_warning` (function, line 163) `default: log_link_warning(link, "IPv4 link-local unknown event: %d", event);`
  - `sd_ipv4ll_set_address` (function, line 196) `return sd_ipv4ll_set_address(link->ipv4ll, &a->in_addr.in);`
  - `sd_ipv4ll_set_check_mac_callback` (function, line 274) `return sd_ipv4ll_set_check_mac_callback(link->ipv4ll, ipv4ll_check_mac, link->manager);`
  - `RET_GATHER` (function, line 327) `RET_GATHER(ret, address_remove_and_cancel(a, link));`
  - `sd_ipv4ll_set_mac` (function, line 344) `return sd_ipv4ll_set_mac(link->ipv4ll, &link->hw_addr.ether);`
  - `config_parse_address_family` (function, line 368) `* config_parse_address_family(), except that it * applies only to IPv4 */ r = parse_boolean(rvalue);`
  - `log_syntax` (function, line 373) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=%s, ignoring assignment. " "Note that the setting %s= is deprecated, please use LinkLocalAddressing= instead.", lvalue, rvalue, lva`
  - `SET_FLAG` (function, line 379) `SET_FLAG(*link_local, ADDRESS_FAMILY_IPV4, r);`
- Depends on: `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-address.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/shared/netif-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ipv4ll.h`

## src/network/networkd-ipv4ll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_ipv4ll_enabled` (function, line 7) `bool link_ipv4ll_enabled(Link *link);`
  - `ipv4ll_configure` (function, line 9) `int ipv4ll_configure(Link *link);`
  - `ipv4ll_start` (function, line 11) `int ipv4ll_start(Link *link);`
  - `link_drop_ipv4ll_config` (function, line 12) `int link_drop_ipv4ll_config(Link *link, Network *network);`
  - `ipv4ll_update_mac` (function, line 13) `int ipv4ll_update_mac(Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 14) `CONFIG_PARSER_PROTOTYPE(config_parse_ipv4ll);`
  - `IPV4LL_ROUTE_METRIC` (macro, line 5) `#define IPV4LL_ROUTE_METRIC`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-link.c`, `src/network/networkd-route.c`, `src/network/networkd-setlink.c`

## src/network/networkd-ipv6-proxy-ndp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_adjust_ipv6_proxy_ndp` (function, line 15) `void network_adjust_ipv6_proxy_ndp(Network *network)`
  - `ipv6_proxy_ndp_address_configure_handler` (function, line 35) `static int ipv6_proxy_ndp_address_configure_handler(
                sd_netlink *rtnl,
          ...`
  - `ipv6_proxy_ndp_address_configure` (function, line 62) `static int ipv6_proxy_ndp_address_configure(const struct in6_addr *address, Link *link, Request *...`
  - `ipv6_proxy_ndp_address_process_request` (function, line 87) `static int ipv6_proxy_ndp_address_process_request(Request *req, Link *link, struct in6_addr *addr...`
  - `link_request_static_ipv6_proxy_ndp_addresses` (function, line 104) `int link_request_static_ipv6_proxy_ndp_addresses(Link *link)`
  - `SET_FOREACH` (function, line 113) `SET_FOREACH(address, link->network->ipv6_proxy_ndp_addresses)`
  - `config_parse_ipv6_proxy_ndp_address` (function, line 137) `int config_parse_ipv6_proxy_ndp_address(
                const char *unit,
                const ...`
  - `assert` (function, line 17) `assert(network);`
  - `log_once` (function, line 23) `log_once(LOG_WARNING, "%s: IPv6 proxy NDP addresses are set, but IPv6 is not supported by kernel, " "Ignoring IPv6 proxy NDP addresses.", network->filename);`
  - `log_warning` (function, line 31) `log_warning("%s: IPv6ProxyNDP= is disabled. Ignoring IPv6ProxyNDPAddress=.", network->filename);`
  - `log_link_debug` (function, line 53) `log_link_debug(link, "IPv6 proxy NDP addresses set.");`
  - `link_check_ready` (function, line 55) `link_check_ready(link);`
  - `request_call_netlink_async` (function, line 84) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `link_set_state` (function, line 132) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_syntax` (function, line 165) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse IPv6 proxy NDP address, ignoring: %s", rvalue);`
- Depends on: `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/network/networkd-ipv6-proxy-ndp.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-ipv6-proxy-ndp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_adjust_ipv6_proxy_ndp` (function, line 5) `void network_adjust_ipv6_proxy_ndp(Network *network);`
  - `link_request_static_ipv6_proxy_ndp_addresses` (function, line 7) `int link_request_static_ipv6_proxy_ndp_addresses(Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 9) `CONFIG_PARSER_PROTOTYPE(config_parse_ipv6_proxy_ndp_address);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`

## src/network/networkd-ipv6ll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_ipv6ll_enabled` (function, line 20) `bool link_ipv6ll_enabled(Link *link)`
  - `link_ipv6ll_enabled_harder` (function, line 44) `bool link_ipv6ll_enabled_harder(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 58) `ORDERED_HASHMAP_FOREACH(a, link->network->addresses_by_section)`
  - `link_get_ipv6ll_addrgen_mode` (function, line 69) `IPv6LinkLocalAddressGenMode link_get_ipv6ll_addrgen_mode(Link *link)`
  - `ipv6ll_addrgen_mode_fill_message` (function, line 84) `int ipv6ll_addrgen_mode_fill_message(sd_netlink_message *message, IPv6LinkLocalAddressGenMode mode)`
  - `link_update_ipv6ll_addrgen_mode` (function, line 113) `int link_update_ipv6ll_addrgen_mode(Link *link, sd_netlink_message *message)`
  - `link_set_ipv6ll_stable_secret` (function, line 175) `int link_set_ipv6ll_stable_secret(Link *link)`
  - `link_set_ipv6ll_addrgen_mode` (function, line 214) `int link_set_ipv6ll_addrgen_mode(Link *link, IPv6LinkLocalAddressGenMode mode)`
  - `assert` (function, line 22) `assert(link);`
  - `log_link_debug` (function, line 157) `log_link_debug(link, "Received invalid IPv6 link-local address generation mode (%u), ignoring.", mode);`
  - `memcpy` (function, line 200) `memcpy(a.s6_addr, &v, sizeof(v));`
  - `assert_cc` (function, line 207) `assert_cc(sizeof(v) * 2 == sizeof(a.s6_addr));`
  - `sysctl_write_ip_property` (function, line 210) `return sysctl_write_ip_property(AF_INET6, link->ifname, "stable_secret", IN6_ADDR_TO_STRING(&a), manager_get_sysctl_shadow(link->manager));`
  - `sysctl_write_ip_property_uint32` (function, line 222) `return sysctl_write_ip_property_uint32(AF_INET6, link->ifname, "addr_gen_mode", mode, manager_get_sysctl_shadow(link->manager));`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 232) `DEFINE_STRING_TABLE_LOOKUP(ipv6_link_local_address_gen_mode, IPv6LinkLocalAddressGenMode);`
  - `STABLE_SECRET_APP_ID_1` (macro, line 172) `#define STABLE_SECRET_APP_ID_1`
  - `STABLE_SECRET_APP_ID_2` (macro, line 174) `#define STABLE_SECRET_APP_ID_2`
- Depends on: `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/networkd-address.h`, `src/network/networkd-ipv6ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-ipv6ll.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPv6LinkLocalAddressGenMode` (enum, line 8)
  - `link_ipv6ll_enabled` (function, line 16) `bool link_ipv6ll_enabled(Link *link);`
  - `link_ipv6ll_enabled_harder` (function, line 18) `bool link_ipv6ll_enabled_harder(Link *link);`
  - `link_get_ipv6ll_addrgen_mode` (function, line 19) `IPv6LinkLocalAddressGenMode link_get_ipv6ll_addrgen_mode(Link *link);`
  - `ipv6ll_addrgen_mode_fill_message` (function, line 21) `int ipv6ll_addrgen_mode_fill_message(sd_netlink_message *message, IPv6LinkLocalAddressGenMode mode);`
  - `link_update_ipv6ll_addrgen_mode` (function, line 22) `int link_update_ipv6ll_addrgen_mode(Link *link, sd_netlink_message *message);`
  - `link_set_ipv6ll_stable_secret` (function, line 23) `int link_set_ipv6ll_stable_secret(Link *link);`
  - `link_set_ipv6ll_addrgen_mode` (function, line 25) `int link_set_ipv6ll_addrgen_mode(Link *link, IPv6LinkLocalAddressGenMode mode);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 26) `DECLARE_STRING_TABLE_LOOKUP(ipv6_link_local_address_gen_mode, IPv6LinkLocalAddressGenMode);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 28) `CONFIG_PARSER_PROTOTYPE(config_parse_ipv6_link_local_address_gen_mode);`
- Depends on: `src/include/uapi/linux/if_link.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-ipv6ll.c`, `src/network/networkd-link.h`, `src/network/networkd-network.h`

## src/network/networkd-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_append_json` (function, line 37) `static int address_append_json(Address *address, bool serializing, sd_json_variant **array)`
  - `addresses_append_json` (function, line 90) `int addresses_append_json(Link *link, bool serializing, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 98) `SET_FOREACH(address, link->addresses)`
  - `neighbor_append_json` (function, line 116) `static int neighbor_append_json(Neighbor *n, sd_json_variant **array)`
  - `neighbors_append_json` (function, line 136) `static int neighbors_append_json(Set *neighbors, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 143) `SET_FOREACH(neighbor, neighbors)`
  - `nexthop_group_build_json` (function, line 152) `static int nexthop_group_build_json(NextHop *nexthop, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 160) `HASHMAP_FOREACH(g, nexthop->group)`
  - `nexthop_append_json` (function, line 173) `static int nexthop_append_json(NextHop *n, bool serializing, sd_json_variant **array)`
  - `nexthops_append_json` (function, line 224) `int nexthops_append_json(Manager *manager, int ifindex, sd_json_variant **v)`
  - `HASHMAP_FOREACH` (function, line 232) `HASHMAP_FOREACH(nexthop, manager->nexthops_by_id)`
  - `route_append_json` (function, line 255) `static int route_append_json(Route *route, bool serializing, sd_json_variant **array)`
  - `routes_append_json` (function, line 333) `int routes_append_json(Manager *manager, int ifindex, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 341) `SET_FOREACH(route, manager->routes)`
  - `routing_policy_rule_append_json` (function, line 364) `static int routing_policy_rule_append_json(RoutingPolicyRule *rule, sd_json_variant **array)`
  - `routing_policy_rules_append_json` (function, line 422) `static int routing_policy_rules_append_json(Set *rules, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 429) `SET_FOREACH(rule, rules)`
  - `network_append_json` (function, line 438) `static int network_append_json(Network *network, sd_json_variant **v)`
  - `netdev_append_json` (function, line 459) `static int netdev_append_json(NetDev *netdev, sd_json_variant **v)`
  - `device_append_json` (function, line 471) `static int device_append_json(sd_device *device, sd_json_variant **v)`
  - `dns_append_json_one` (function, line 503) `static int dns_append_json_one(Link *link, const struct in_addr_full *a, NetworkConfigSource s, c...`
  - `dns_append_json` (function, line 522) `static int dns_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 599) `SET_FOREACH(a, link->ndisc_rdnss)`
  - `dnr_append_json_one` (function, line 614) `static int dnr_append_json_one(Link *link, const struct sd_dns_resolver *res, NetworkConfigSource...`
  - `FOREACH_ARRAY` (function, line 623) `FOREACH_ARRAY(addr, res->addrs, res->n_addrs)`
  - `dnr_append_json` (function, line 650) `static int dnr_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 707) `SET_FOREACH(a, link->ndisc_dnr)`
  - `server_append_json_one_addr` (function, line 721) `static int server_append_json_one_addr(int family, const union in_addr_union *a, NetworkConfigSou...`
  - `server_append_json_one_fqdn` (function, line 742) `static int server_append_json_one_fqdn(int family, const char *fqdn, NetworkConfigSource s, const...`
  - `server_append_json_one_string` (function, line 754) `static int server_append_json_one_string(const char *str, NetworkConfigSource s, sd_json_variant ...`
  - `ntp_append_json` (function, line 766) `static int ntp_append_json(Link *link, sd_json_variant **v)`
  - `STRV_FOREACH` (function, line 776) `STRV_FOREACH(p, link->ntp ?: link->network->ntp)`
  - `domain_append_json` (function, line 841) `static int domain_append_json(int family, const char *domain, NetworkConfigSource s, const union ...`
  - `sip_append_json` (function, line 853) `static int sip_append_json(Link *link, sd_json_variant **v)`
  - `domains_append_json` (function, line 922) `static int domains_append_json(Link *link, bool is_route, sd_json_variant **v)`
  - `ORDERED_SET_FOREACH` (function, line 941) `ORDERED_SET_FOREACH(domain, link_domains ?: network_domains)`
  - `SET_FOREACH` (function, line 987) `SET_FOREACH(a, link->ndisc_dnssl)`
  - `nta_append_json` (function, line 1000) `static int nta_append_json(const char *nta, NetworkConfigSource s, sd_json_variant **array)`
  - `ntas_append_json` (function, line 1010) `static int ntas_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 1021) `SET_FOREACH(nta, link->dnssec_negative_trust_anchors ?: link->network->dnssec_negative_trust_anch...`
  - `dns_misc_append_json` (function, line 1032) `static int dns_misc_append_json(Link *link, sd_json_variant **v)`
  - `captive_portal_append_json` (function, line 1096) `static int captive_portal_append_json(Link *link, sd_json_variant **v)`
  - `pref64_append_json` (function, line 1110) `static int pref64_append_json(Link *link, sd_json_variant **v)`
  - `SET_FOREACH` (function, line 1121) `SET_FOREACH(i, link->ndisc_pref64)`
  - `dhcp_server_append_json` (function, line 1139) `static int dhcp_server_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_vendor_options_append_json` (function, line 1167) `static int dhcp6_client_vendor_options_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1180) `FOREACH_ARRAY(option, options, n_vendor_options)`
  - `dhcp6_client_lease_append_json` (function, line 1193) `static int dhcp6_client_lease_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_pd_append_json` (function, line 1227) `static int dhcp6_client_pd_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_DHCP6_PD_PREFIX` (function, line 1239) `FOREACH_DHCP6_PD_PREFIX(link->dhcp6_lease)`
  - `dhcp6_client_duid_append_json` (function, line 1274) `static int dhcp6_client_duid_append_json(Link *link, sd_json_variant **v)`
  - `dhcp6_client_append_json` (function, line 1297) `static int dhcp6_client_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_lease_append_json` (function, line 1326) `static int dhcp_client_lease_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_pd_append_json` (function, line 1366) `static int dhcp_client_pd_append_json(Link *link, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1392) `FOREACH_ARRAY(br_address, br_addresses, n_br_addresses)`
  - `dhcp_client_private_options_append_json` (function, line 1411) `static int dhcp_client_private_options_append_json(Link *link, sd_json_variant **v)`
  - `LIST_FOREACH` (function, line 1421) `LIST_FOREACH(options, option, link->dhcp_lease->private_options)`
  - `dhcp_client_id_append_json` (function, line 1433) `static int dhcp_client_id_append_json(Link *link, sd_json_variant **v)`
  - `dhcp_client_append_json` (function, line 1456) `static int dhcp_client_append_json(Link *link, sd_json_variant **v)`
  - `lldp_tx_append_json` (function, line 1485) `static int lldp_tx_append_json(Link *link, sd_json_variant **v)`
  - `link_build_json` (function, line 1502) `int link_build_json(Link *link, sd_json_variant **ret)`
  - `links_append_json` (function, line 1660) `static int links_append_json(Manager *manager, sd_json_variant **v)`
  - `FOREACH_ARRAY` (function, line 1673) `FOREACH_ARRAY(link, links, n_links)`
  - `manager_build_json` (function, line 1688) `int manager_build_json(Manager *manager, sd_json_variant **ret)`
  - `assert` (function, line 41) `assert(address);`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 47) `SD_JSON_BUILD_PAIR_INTEGER("Family", address->family), JSON_BUILD_PAIR_IN_ADDR_WITH_STRING("Address", address->family, &address->in_addr), JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL("Peer", address-`
  - `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING_NON_NULL` (function, line 73) `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING_NON_NULL("Broadcast", &address->broadcast), SD_JSON_BUILD_PAIR_UNSIGNED("Scope", address->scope), SD_JSON_BUILD_PAIR_STRING("ScopeString", scope), SD_JSON_BUILD_PA`
  - `sd_json_variant_append_array` (function, line 87) `return sd_json_variant_append_array(array, v);`
  - `log_address_debug` (function, line 105) `log_address_debug(address, "Serializing", link);`
  - `json_variant_set_field_non_null` (function, line 113) `return json_variant_set_field_non_null(v, "Addresses", array);`
  - `sd_json_variant_append_arraybo` (function, line 127) `return sd_json_variant_append_arraybo( array, SD_JSON_BUILD_PAIR_INTEGER("Family", n->dst_addr.family), JSON_BUILD_PAIR_IN_ADDR_WITH_STRING("Destination", n->dst_addr.family, &n->dst_addr.address), JS`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 164) `SD_JSON_BUILD_PAIR_UNSIGNED("ID", g->id), SD_JSON_BUILD_PAIR_UNSIGNED("Weight", g->weight+1));`
  - `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL` (function, line 212) `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL("Gateway", n->family, &n->gw.address), SD_JSON_BUILD_PAIR_UNSIGNED("Flags", n->flags), SD_JSON_BUILD_PAIR_STRING("FlagsString", strempty(flags)), SD_JSON_B`
  - `log_nexthop_debug` (function, line 244) `log_nexthop_debug(nexthop, "Serializing", manager);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 318) `SD_JSON_BUILD_PAIR_STRING("ScopeString", scope), SD_JSON_BUILD_PAIR_STRING("ProtocolString", protocol), SD_JSON_BUILD_PAIR_STRING("TypeString", route_type_to_string(route->type)), SD_JSON_BUILD_PAIR_S`
  - `log_route_debug` (function, line 353) `log_route_debug(route, "Serializing", manager);`
  - `sd_json_variant_merge_objectbo` (function, line 444) `return sd_json_variant_merge_objectbo( v, SD_JSON_BUILD_PAIR_STRING("NetworkFile", network->filename), SD_JSON_BUILD_PAIR_STRV("NetworkFileDropins", network->dropins), SD_JSON_BUILD_PAIR_BOOLEAN("Requ`
  - `JSON_BUILD_IN_ADDR` (function, line 627) `JSON_BUILD_IN_ADDR(res->family, addr));`
  - `sd_json_variant_append_arrayb` (function, line 637) `return sd_json_variant_append_arrayb( array, SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_INTEGER("Family", res->family), SD_JSON_BUILD_PAIR_INTEGER("Priority", res->priority), JSON_BUILD_PAIR_VARIANT_NON`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 1076) `SD_JSON_BUILD_PAIR_BOOLEAN("DNSDefaultRoute", t), SD_JSON_BUILD_PAIR_STRING("ConfigSource", network_config_source_to_string(source)));`
  - `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING` (function, line 1125) `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING("Prefix", &i->prefix), SD_JSON_BUILD_PAIR_UNSIGNED("PrefixLength", i->prefix_len), JSON_BUILD_PAIR_FINITE_USEC("LifetimeUSec", i->lifetime_usec), JSON_BUILD_PAIR_I`
  - `JSON_BUILD_PAIR_FINITE_USEC` (function, line 1219) `JSON_BUILD_PAIR_FINITE_USEC("Timeout1USec", t1), JSON_BUILD_PAIR_FINITE_USEC("Timeout2USec", t2), JSON_BUILD_PAIR_FINITE_USEC("LeaseTimestampUSec", ts));`
  - `JSON_BUILD_PAIR_IN6_ADDR` (function, line 1263) `JSON_BUILD_PAIR_IN6_ADDR("Prefix", &prefix), JSON_BUILD_PAIR_STRING_NON_EMPTY("PrefixString", prefix_str), SD_JSON_BUILD_PAIR_UNSIGNED("PrefixLength", prefix_len), JSON_BUILD_PAIR_FINITE_USEC("Preferr`
  - `link_get_bit_rates` (function, line 1645) `link_get_bit_rates(link, &tx, &rx);`
  - `SD_JSON_BUILD_PAIR` (function, line 1649) `SD_JSON_BUILD_PAIR("BitRates", SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_UNSIGNED("TxBitRate", tx), SD_JSON_BUILD_PAIR_UNSIGNED("RxBitRate", rx))));`
- Depends on: `src/basic/extract-word.h`, `src/basic/in-addr-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-json.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-ntp.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-wwan.h`, `src/shared/ip-protocol-list.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/shared/wifi-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`

## src/network/networkd-json.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `addresses_append_json` (function, line 5) `int addresses_append_json(Link *link, bool serializing, sd_json_variant **v);`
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
  - `property_get_bit_rates` (function, line 35) `static int property_get_bit_rates(
                sd_bus *bus,
                const char *path,...`
  - `verify_managed_link` (function, line 55) `static int verify_managed_link(Link *l, sd_bus_error *error)`
  - `bus_link_method_set_ntp_servers` (function, line 64) `int bus_link_method_set_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 79) `STRV_FOREACH(i, ntp)`
  - `bus_link_method_set_dns_servers_internal` (function, line 107) `static int bus_link_method_set_dns_servers_internal(sd_bus_message *message, void *userdata, sd_b...`
  - `bus_link_method_set_dns_servers` (function, line 157) `int bus_link_method_set_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_servers_ex` (function, line 161) `int bus_link_method_set_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_domains` (function, line 165) `int bus_link_method_set_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_default_route` (function, line 247) `int bus_link_method_set_default_route(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_llmnr` (function, line 283) `int bus_link_method_set_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_mdns` (function, line 329) `int bus_link_method_set_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dns_over_tls` (function, line 375) `int bus_link_method_set_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec` (function, line 421) `int bus_link_method_set_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_set_dnssec_negative_trust_anchors` (function, line 467) `int bus_link_method_set_dnssec_negative_trust_anchors(sd_bus_message *message, void *userdata, sd...`
  - `STRV_FOREACH` (function, line 483) `STRV_FOREACH(i, ntas)`
  - `STRV_FOREACH` (function, line 497) `STRV_FOREACH(i, ntas)`
  - `bus_link_method_revert_ntp` (function, line 523) `int bus_link_method_revert_ntp(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_revert_dns` (function, line 552) `int bus_link_method_revert_dns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_force_renew` (function, line 582) `int bus_link_method_force_renew(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_renew` (function, line 611) `int bus_link_method_renew(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_reconfigure` (function, line 638) `int bus_link_method_reconfigure(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_link_method_describe` (function, line 662) `int bus_link_method_describe(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `link_bus_path` (function, line 786) `char* link_bus_path(Link *link)`
  - `link_node_enumerator` (function, line 804) `int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_err...`
  - `HASHMAP_FOREACH` (function, line 818) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `link_object_find` (function, line 834) `int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void *...`
  - `link_send_changed_strv` (function, line 872) `int link_send_changed_strv(Link *link, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 29) `BUS_DEFINE_PROPERTY_GET_ENUM(property_get_operational_state, link_operstate, LinkOperationalState);`
  - `assert` (function, line 47) `assert(bus);`
  - `link_get_bit_rates` (function, line 50) `link_get_bit_rates(link, &tx, &rx);`
  - `sd_bus_message_append` (function, line 52) `return sd_bus_message_append(reply, "(tt)", tx, rx);`
  - `strv_free_and_replace` (function, line 98) `strv_free_and_replace(l->ntp, ntp);`
  - `sd_bus_reply_method_return` (function, line 104) `return sd_bus_reply_method_return(message, NULL);`
  - `in_addr_full_free` (function, line 139) `in_addr_full_free(l->dns[i]);`
  - `free_and_replace` (function, line 140) `free_and_replace(l->dns, dns);`
  - `free` (function, line 153) `free(dns);`
  - `ordered_set_free` (function, line 235) `ordered_set_free(l->search_domains);`
  - `set_free_and_replace` (function, line 514) `set_free_and_replace(l->dnssec_negative_trust_anchors, ns);`
  - `link_ntp_settings_clear` (function, line 543) `link_ntp_settings_clear(l);`
  - `link_dns_settings_clear` (function, line 573) `link_dns_settings_clear(l);`
  - `sd_bus_message_send` (function, line 687) `return sd_bus_message_send(reply);`
  - `sd_bus_emit_properties_changed_strv` (function, line 886) `return sd_bus_emit_properties_changed_strv( link->manager->bus, p, "org.freedesktop.network1.Link", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-json.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-state-file.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/dns-domain.h`, `src/shared/resolve-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-dhcp-server.h`

## src/network/networkd-link-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_bus_path` (function, line 7) `char* link_bus_path(Link *link);`
  - `link_node_enumerator` (function, line 9) `int link_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `link_object_find` (function, line 10) `int link_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `link_send_changed_strv` (function, line 11) `int link_send_changed_strv(Link *link, char **properties);`
  - `property_get_operational_state` (function, line 13) `int property_get_operational_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_carrier_state` (function, line 15) `int property_get_carrier_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_address_state` (function, line 16) `int property_get_address_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `property_get_online_state` (function, line 17) `int property_get_online_state(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *error);`
  - `bus_link_method_set_ntp_servers` (function, line 18) `int bus_link_method_set_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error *error);`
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
  - `link_object` (variable, line 5) `extern const BusObjectImplementation link_object;`
  - `link_send_changed` (macro, line 12) `#define link_send_changed(link, ...)`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager-bus.c`

## src/network/networkd-link-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dispatch_link` (function, line 14) `int dispatch_link(sd_varlink *vlink, sd_json_variant *parameters, Manager *manager, DispatchLinkF...`
  - `vl_method_link_describe` (function, line 70) `int vl_method_link_describe(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_link_up_or_down` (function, line 91) `static int vl_method_link_up_or_down(sd_varlink *vlink, sd_json_variant *parameters, Manager *man...`
  - `vl_method_link_up` (function, line 119) `int vl_method_link_up(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t f...`
  - `vl_method_link_down` (function, line 123) `int vl_method_link_down(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `vl_method_link_renew` (function, line 127) `int vl_method_link_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `vl_method_link_force_renew` (function, line 157) `int vl_method_link_force_renew(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_link_reconfigure` (function, line 189) `int vl_method_link_reconfigure(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_...`
  - `assert` (function, line 33) `assert(vlink);`
  - `FLAGS_SET` (function, line 41) `FLAGS_SET(flags, DISPATCH_LINK_POLKIT) ? dispatch_polkit_table : dispatch_table, &info);`
  - `sd_varlink_replybo` (function, line 86) `return sd_varlink_replybo( vlink, SD_JSON_BUILD_PAIR_VARIANT("Interface", v));`
  - `link_up_or_down_now_by_varlink` (function, line 116) `return link_up_or_down_now_by_varlink(link, up, vlink);`
  - `sd_varlink_reply` (function, line 154) `return sd_varlink_reply(vlink, NULL);`
- Depends on: `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-json.h`, `src/network/networkd-link-varlink.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-setlink.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-link-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DispatchLinkFlag` (enum, line 6)
  - `dispatch_link` (function, line 10) `int dispatch_link(sd_varlink *vlink, sd_json_variant *parameters, Manager *manager, DispatchLinkFlag flags, Link **ret);`
  - `vl_method_link_describe` (function, line 12) `int vl_method_link_describe(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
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
  - `link_required_operstate_for_online` (function, line 77) `void link_required_operstate_for_online(Link *link, LinkOperationalStateRange *ret)`
  - `link_required_family_for_online` (function, line 106) `AddressFamily link_required_family_for_online(Link *link)`
  - `link_ipv6_enabled` (function, line 124) `bool link_ipv6_enabled(Link *link)`
  - `link_has_ipv6_connectivity` (function, line 148) `bool link_has_ipv6_connectivity(Link *link)`
  - `link_is_ready_to_configure_one` (function, line 174) `static bool link_is_ready_to_configure_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_configure` (function, line 200) `bool link_is_ready_to_configure(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_configure_by_name` (function, line 204) `bool link_is_ready_to_configure_by_name(Manager *manager, const char *name, bool allow_unmanaged)`
  - `link_ntp_settings_clear` (function, line 215) `void link_ntp_settings_clear(Link *link)`
  - `link_dns_settings_clear` (function, line 219) `void link_dns_settings_clear(Link *link)`
  - `link_free_engines` (function, line 238) `static void link_free_engines(Link *link)`
  - `link_free` (function, line 265) `static Link* link_free(Link *link)`
  - `link_get_by_index` (function, line 316) `int link_get_by_index(Manager *m, int ifindex, Link **ret)`
  - `link_get_by_name` (function, line 333) `int link_get_by_name(Manager *m, const char *ifname, Link **ret)`
  - `link_get_by_hw_addr` (function, line 348) `int link_get_by_hw_addr(Manager *m, const struct hw_addr_data *hw_addr, Link **ret)`
  - `link_get_master` (function, line 363) `int link_get_master(Link *link, Link **ret)`
  - `link_set_state` (function, line 374) `void link_set_state(Link *link, LinkState state)`
  - `link_stop_engines` (function, line 390) `int link_stop_engines(Link *link, bool may_keep_dynamic)`
  - `link_enter_failed` (function, line 450) `void link_enter_failed(Link *link)`
  - `link_check_ready` (function, line 473) `void link_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 545) `SET_FOREACH(a, link->addresses)`
  - `link_request_static_configs` (function, line 618) `static int link_request_static_configs(Link *link)`
  - `link_request_stacked_netdevs` (function, line 664) `int link_request_stacked_netdevs(Link *link, NetDevLocalAddressType type)`
  - `HASHMAP_FOREACH` (function, line 677) `HASHMAP_FOREACH(netdev, link->network->stacked_netdevs)`
  - `link_acquire_dynamic_ipv6_conf` (function, line 694) `static int link_acquire_dynamic_ipv6_conf(Link *link)`
  - `link_acquire_dynamic_ipv4_conf` (function, line 714) `static int link_acquire_dynamic_ipv4_conf(Link *link)`
  - `link_acquire_dynamic_conf` (function, line 753) `static int link_acquire_dynamic_conf(Link *link)`
  - `link_ipv6ll_gained` (function, line 794) `int link_ipv6ll_gained(Link *link)`
  - `link_handle_bound_to_list` (function, line 816) `int link_handle_bound_to_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 828) `HASHMAP_FOREACH(l, link->bound_to_links)
                if (link_has_carrier(l))`
  - `link_handle_bound_by_list` (function, line 842) `static int link_handle_bound_by_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 850) `HASHMAP_FOREACH(l, link->bound_by_links)`
  - `link_put_carrier` (function, line 859) `static int link_put_carrier(Link *link, Link *carrier, Hashmap **h)`
  - `link_new_bound_by_list` (function, line 880) `static int link_new_bound_by_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 890) `HASHMAP_FOREACH(carrier, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 904) `HASHMAP_FOREACH(carrier, link->bound_by_links)`
  - `link_new_bound_to_list` (function, line 913) `static int link_new_bound_to_list(Link *link)`
  - `HASHMAP_FOREACH` (function, line 929) `HASHMAP_FOREACH(carrier, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 937) `HASHMAP_FOREACH(carrier, link->bound_to_links)`
  - `link_free_bound_to_list` (function, line 946) `static void link_free_bound_to_list(Link *link)`
  - `link_free_bound_by_list` (function, line 963) `static void link_free_bound_by_list(Link *link)`
  - `link_append_to_master` (function, line 982) `static int link_append_to_master(Link *link)`
  - `link_drop_from_master` (function, line 1001) `static void link_drop_from_master(Link *link)`
  - `link_drop_requests` (function, line 1015) `static int link_drop_requests(Link *link)`
  - `ORDERED_SET_FOREACH` (function, line 1022) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `link_drop` (function, line 1069) `static Link *link_drop(Link *link)`
  - `link_drop_unmanaged_config` (function, line 1112) `static int link_drop_unmanaged_config(Link *link)`
  - `link_drop_static_config` (function, line 1128) `static int link_drop_static_config(Link *link)`
  - `link_drop_dynamic_config` (function, line 1143) `static int link_drop_dynamic_config(Link *link, Network *network)`
  - `link_configure` (function, line 1174) `static int link_configure(Link *link)`
  - `link_get_network` (function, line 1306) `static int link_get_network(Link *link, Network **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1314) `ORDERED_HASHMAP_FOREACH(network, link->manager->networks)`
  - `link_enter_unmanaged` (function, line 1360) `static void link_enter_unmanaged(Link *link)`
  - `link_managed_by_us` (function, line 1389) `static int link_managed_by_us(Link *link)`
  - `link_reconfigure_impl` (function, line 1415) `int link_reconfigure_impl(Link *link, LinkReconfigurationFlag flags)`
  - `link_reconfiguration_data_free` (function, line 1516) `static LinkReconfigurationData* link_reconfiguration_data_free(LinkReconfigurationData *data)`
  - `link_reconfiguration_data_destroy_callback` (function, line 1529) `static void link_reconfiguration_data_destroy_callback(LinkReconfigurationData *data)`
  - `link_reconfigure_handler` (function, line 1562) `static int link_reconfigure_handler(sd_netlink *rtnl, sd_netlink_message *m, LinkReconfigurationD...`
  - `link_reconfigure_full` (function, line 1579) `int link_reconfigure_full(Link *link, LinkReconfigurationFlag flags, sd_bus_message *message, sd_...`
  - `link_initialized_and_synced` (function, line 1635) `static int link_initialized_and_synced(Link *link)`
  - `link_initialized_handler` (function, line 1657) `static int link_initialized_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_initialized` (function, line 1671) `static int link_initialized(Link *link, sd_device *device)`
  - `link_check_initialized` (function, line 1714) `int link_check_initialized(Link *link)`
  - `manager_udev_process_link` (function, line 1750) `int manager_udev_process_link(Manager *m, sd_device *device, sd_device_action_t action)`
  - `link_carrier_gained` (function, line 1793) `static int link_carrier_gained(Link *link)`
  - `link_carrier_lost_impl` (function, line 1863) `static int link_carrier_lost_impl(Link *link)`
  - `link_carrier_lost_handler` (function, line 1884) `static int link_carrier_lost_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_carrier_lost` (function, line 1897) `static int link_carrier_lost(Link *link)`
  - `link_admin_state_up` (function, line 1952) `static int link_admin_state_up(Link *link)`
  - `link_admin_state_down` (function, line 1975) `static int link_admin_state_down(Link *link)`
  - `link_is_enslaved` (function, line 1994) `static bool link_is_enslaved(Link *link)`
  - `link_update_operstate` (function, line 2004) `void link_update_operstate(Link *link, bool also_update_master)`
  - `SET_FOREACH` (function, line 2029) `SET_FOREACH(slave, link->slaves)`
  - `link_has_carrier` (function, line 2151) `bool link_has_carrier(Link *link)`
  - `link_is_up` (function, line 2156) `bool link_is_up(Link *link)`
  - `link_multicast_enabled` (function, line 2161) `bool link_multicast_enabled(Link *link)`
  - `link_update_flags` (function, line 2177) `static int link_update_flags(Link *link, sd_netlink_message *message)`
  - `link_update_master` (function, line 2267) `static int link_update_master(Link *link, sd_netlink_message *message)`
  - `link_update_driver` (function, line 2305) `static int link_update_driver(Link *link, sd_netlink_message *message)`
  - `link_update_permanent_hardware_address` (function, line 2351) `static int link_update_permanent_hardware_address(Link *link, sd_netlink_message *message)`
  - `link_update_hardware_address` (function, line 2373) `static int link_update_hardware_address(Link *link, sd_netlink_message *message)`
  - `link_update_mtu` (function, line 2456) `static int link_update_mtu(Link *link, sd_netlink_message *message)`
  - `link_update_alternative_names` (function, line 2520) `static int link_update_alternative_names(Link *link, sd_netlink_message *message)`
  - `STRV_FOREACH` (function, line 2543) `STRV_FOREACH(n, link->alternative_names)`
  - `link_update_name` (function, line 2552) `static int link_update_name(Link *link, sd_netlink_message *message)`
  - `link_update` (function, line 2648) `static int link_update(Link *link, sd_netlink_message *message)`
  - `link_drop_or_unref` (function, line 2703) `static Link *link_drop_or_unref(Link *link)`
  - `link_new` (function, line 2713) `static int link_new(Manager *manager, sd_netlink_message *message, Link **ret)`
  - `manager_rtnl_process_link` (function, line 2812) `int manager_rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *message, Manager *manager)`
  - `link_getlink_handler_internal` (function, line 2942) `int link_getlink_handler_internal(sd_netlink *rtnl, sd_netlink_message *m, Link *link, const char...`
  - `link_call_getlink` (function, line 2979) `int link_call_getlink(Link *link, link_netlink_message_handler_t callback)`
  - `link_flags_to_string_alloc` (function, line 3013) `int link_flags_to_string_alloc(uint32_t flags, char **ret)`
  - `link_has_local_lease_domain` (function, line 3060) `bool link_has_local_lease_domain(Link *link)`
  - `assert` (function, line 79) `assert(link);`
  - `link_get_address_states` (function, line 153) `link_get_address_states(link, NULL, &ipv6_address_state, NULL);`
  - `link_has_default_gateway` (function, line 164) `return link_has_default_gateway(link, AF_INET6);`
  - `assert_not_reached` (function, line 169) `default: assert_not_reached();`
  - `check_ready_for_all_sr_iov_ports` (function, line 202) `return check_ready_for_all_sr_iov_ports(link, allow_unmanaged, link_is_ready_to_configure_one);`
  - `in_addr_full_free` (function, line 223) `in_addr_full_free(link->dns[i]);`
  - `ndisc_flush` (function, line 261) `ndisc_flush(link);`
  - `set_free` (function, line 282) `set_free(link->sr_iov_virt_port_ifindices);`
  - `free` (function, line 284) `free(link->ifname);`
  - `strv_free` (function, line 285) `strv_free(link->alternative_names);`
  - `unlink_and_free` (function, line 290) `unlink_and_free(link->lease_file);`
  - `sd_device_unref` (function, line 293) `sd_device_unref(link->dev);`
  - `netdev_unref` (function, line 295) `netdev_unref(link->netdev);`
  - `hashmap_free` (function, line 296) `hashmap_free(link->bound_to_links);`
  - `network_unref` (function, line 301) `network_unref(link->network);`
  - `sd_event_source_disable_unref` (function, line 303) `sd_event_source_disable_unref(link->carrier_lost_timer);`
  - `mfree` (function, line 306) `return mfree(link);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 309) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Link, link, link_free);`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 311) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( link_hash_ops, void, trivial_hash_func, trivial_compare_func, Link, link_unref);`
  - `log_link_debug` (function, line 380) `log_link_debug(link, "State changed: %s -> %s", link_state_to_string(link->state), link_state_to_string(state));`
  - `link_send_changed` (function, line 386) `link_send_changed(link, "AdministrativeState");`
  - `link_dirty` (function, line 388) `link_dirty(link);`
  - `FLAGS_SET` (function, line 402) `FLAGS_SET(link->network->keep_configuration, KEEP_CONFIGURATION_DYNAMIC_ON_STOP));`
  - `log_link_warning` (function, line 456) `log_link_warning(link, "Failed");`
  - `log_link_info` (function, line 465) `log_link_info(link, "Trying to reconfigure the interface.");`
  - `link_ipv4ll_enabled` (function, line 566) `link_ipv4ll_enabled(link) && link->ipv4ll_address_configured && link_check_addresses_ready(link, NETWORK_CONFIG_SOURCE_IPV4LL);`
  - `link_dhcp4_enabled` (function, line 569) `link_dhcp4_enabled(link) && link->dhcp4_configured && link_check_addresses_ready(link, NETWORK_CONFIG_SOURCE_DHCP4);`
  - `link_dhcp6_enabled` (function, line 572) `link_dhcp6_enabled(link) && link->dhcp6_configured && (!link->network->dhcp6_use_address || link_check_addresses_ready(link, NETWORK_CONFIG_SOURCE_DHCP6));`
  - `link_dhcp_pd_is_enabled` (function, line 576) `link_dhcp_pd_is_enabled(link) && link->dhcp_pd_configured && (!link->network->dhcp_pd_assign || link_check_addresses_ready(link, NETWORK_CONFIG_SOURCE_DHCP_PD));`
  - `link_ndisc_enabled` (function, line 580) `link_ndisc_enabled(link) && link->ndisc_configured && (!link->network->ndisc_use_autonomous_prefix || link_check_addresses_ready(link, NETWORK_CONFIG_SOURCE_NDISC));`
  - `radv_start` (function, line 774) `* below will be called in radv_start(). */ r = dhcp_request_prefix_delegation(link);`
  - `link_ref` (function, line 997) `link_ref(link);`
  - `link_unref` (function, line 1012) `link_unref(set_remove(master->slaves, link));`
  - `request_detach` (function, line 1063) `request_detach(req);`
  - `link_clear_sr_iov_ifindices` (function, line 1087) `link_clear_sr_iov_ifindices(link);`
  - `link_clean` (function, line 1094) `link_clean(link);`
  - `hashmap_remove` (function, line 1099) `hashmap_remove(link->manager->links_by_name, link->ifname);`
  - `hashmap_remove_value` (function, line 1102) `hashmap_remove_value(link->manager->links_by_hw_addr, &link->hw_addr, link);`
  - `assert_se` (function, line 1105) `assert_se(hashmap_remove(link->manager->links_by_index, INT_TO_PTR(link->ifindex)) == link);`
  - `RET_GATHER` (function, line 1121) `RET_GATHER(r, link_drop_unmanaged_nexthops(link));`
  - `link_request_to_activate` (function, line 1205) `return link_request_to_activate(link);`
  - `log_link_full` (function, line 1345) `log_link_full(link, warn ? LOG_WARNING : LOG_DEBUG, "Found matching .network file%s: %s", warn ? ", based on potentially unpredictable interface name" : "", network->filename);`
  - `log_link_debug_errno` (function, line 1357) `return log_link_debug_errno(link, SYNTHETIC_ERRNO(ENOENT), "No matching .network found.");`
  - `link_assign_netdev` (function, line 1422) `link_assign_netdev(link);`
  - `_cleanup_` (function, line 1470) `_cleanup_(network_unrefp) Network *old_network = TAKE_PTR(link->network);`
  - `sd_bus_message_unref` (function, line 1522) `sd_bus_message_unref(data->message);`
  - `sd_varlink_unref` (function, line 1523) `sd_varlink_unref(data->varlink);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1527) `DEFINE_TRIVIAL_CLEANUP_FUNC(LinkReconfigurationData*, link_reconfiguration_data_free);`
  - `TAKE_PTR` (function, line 1620) `TAKE_PTR(data);`
  - `log_link_warning_errno` (function, line 1629) `failed: log_link_warning_errno(link, r, "Failed to reconfigure interface: %m");`
  - `device_unref_and_replace` (function, line 1680) `device_unref_and_replace(link->dev, device);`
  - `log_device_debug_errno` (function, line 1765) `log_device_debug_errno(device, r, "Failed to get link from ifindex %i, ignoring: %m", ifindex);`
  - `log_device_debug` (function, line 1780) `log_device_debug(device, "Device is renaming, waiting for the interface to be renamed.");`
  - `event_reset_time_relative` (function, line 1940) `return event_reset_time_relative(link->manager->event, &link->carrier_lost_timer, CLOCK_BOOTTIME, usec, 0, link_carrier_lost_handler, link, 0, "link-carrier-loss", true);`
  - `link_request_to_bring_up_or_down` (function, line 1966) `return link_request_to_bring_up_or_down(link, /* up= */ false);`
  - `link_forget_nexthops` (function, line 1980) `link_forget_nexthops(link);`
  - `link_forget_routes` (function, line 1982) `link_forget_routes(link);`
  - `netif_has_carrier` (function, line 2154) `return netif_has_carrier(link->kernel_operstate, link->flags);`
  - `strv_free_and_replace` (function, line 2541) `strv_free_and_replace(link->alternative_names, altnames);`
  - `log_warning_errno` (function, line 2834) `log_warning_errno(r, "rtnl: Could not get message type, ignoring: %m");`
  - `log_warning` (function, line 2837) `log_warning("rtnl: Received unexpected message type %u when processing link, ignoring.", type);`
  - `log_netdev_warning_errno` (function, line 2865) `log_netdev_warning_errno(netdev, r, "Could not process new link message for netdev, ignoring: %m");`
  - `netdev_enter_failed` (function, line 2866) `netdev_enter_failed(netdev);`
  - `netdev_drop` (function, line 2933) `netdev_drop(netdev);`
  - `log_link_message_warning_errno` (function, line 2956) `log_link_message_warning_errno(link, m, r, "%s", error_msg);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 3011) `DEFINE_STRING_TABLE_LOOKUP(link_state, LinkState);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 3058) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(kernel_operstate, int);`
  - `FLAG_STRING` (macro, line 2172) `#define FLAG_STRING(string, flag, old, new)`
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
  - `int` (function, line 204) `typedef int (*link_netlink_message_handler_t)(sd_netlink*, sd_netlink_message*, Link*);`
  - `link_is_ready_to_configure` (function, line 206) `bool link_is_ready_to_configure(Link *link, bool allow_unmanaged);`
  - `link_is_ready_to_configure_by_name` (function, line 208) `bool link_is_ready_to_configure_by_name(Manager *manager, const char *name, bool allow_unmanaged);`
  - `link_ntp_settings_clear` (function, line 209) `void link_ntp_settings_clear(Link *link);`
  - `link_dns_settings_clear` (function, line 211) `void link_dns_settings_clear(Link *link);`
  - `link_get_by_index` (function, line 215) `int link_get_by_index(Manager *m, int ifindex, Link **ret);`
  - `link_get_by_name` (function, line 217) `int link_get_by_name(Manager *m, const char *ifname, Link **ret);`
  - `link_get_by_hw_addr` (function, line 218) `int link_get_by_hw_addr(Manager *m, const struct hw_addr_data *hw_addr, Link **ret);`
  - `link_get_master` (function, line 219) `int link_get_master(Link *link, Link **ret);`
  - `link_getlink_handler_internal` (function, line 220) `int link_getlink_handler_internal(sd_netlink *rtnl, sd_netlink_message *m, Link *link, const char *error_msg);`
  - `link_call_getlink` (function, line 222) `int link_call_getlink(Link *link, link_netlink_message_handler_t callback);`
  - `link_handle_bound_to_list` (function, line 223) `int link_handle_bound_to_list(Link *link);`
  - `link_enter_failed` (function, line 224) `void link_enter_failed(Link *link);`
  - `link_set_state` (function, line 226) `void link_set_state(Link *link, LinkState state);`
  - `link_check_ready` (function, line 227) `void link_check_ready(Link *link);`
  - `link_update_operstate` (function, line 228) `void link_update_operstate(Link *link, bool also_update_master);`
  - `link_has_carrier` (function, line 230) `bool link_has_carrier(Link *link);`
  - `link_is_up` (function, line 232) `bool link_is_up(Link *link);`
  - `link_multicast_enabled` (function, line 233) `bool link_multicast_enabled(Link *link);`
  - `link_ipv6_enabled` (function, line 234) `bool link_ipv6_enabled(Link *link);`
  - `link_ipv6ll_gained` (function, line 236) `int link_ipv6ll_gained(Link *link);`
  - `link_has_ipv6_connectivity` (function, line 237) `bool link_has_ipv6_connectivity(Link *link);`
  - `link_stop_engines` (function, line 238) `int link_stop_engines(Link *link, bool may_keep_dynamic);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 240) `DECLARE_STRING_TABLE_LOOKUP(link_state, LinkState);`
  - `link_request_stacked_netdevs` (function, line 242) `int link_request_stacked_netdevs(Link *link, NetDevLocalAddressType type);`
  - `link_reconfigure_impl` (function, line 244) `int link_reconfigure_impl(Link *link, LinkReconfigurationFlag flags);`
  - `link_reconfigure_full` (function, line 246) `int link_reconfigure_full(Link *link, LinkReconfigurationFlag flags, sd_bus_message *message, sd_varlink *varlink, unsigned *counter);`
  - `link_check_initialized` (function, line 250) `int link_check_initialized(Link *link);`
  - `manager_udev_process_link` (function, line 252) `int manager_udev_process_link(Manager *m, sd_device *device, sd_device_action_t action);`
  - `manager_rtnl_process_link` (function, line 254) `int manager_rtnl_process_link(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (function, line 255) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK(link_flags, uint32_t);`
  - `link_required_operstate_for_online` (function, line 258) `void link_required_operstate_for_online(Link *link, LinkOperationalStateRange *ret);`
  - `link_required_family_for_online` (function, line 260) `AddressFamily link_required_family_for_online(Link *link);`
  - `link_has_local_lease_domain` (function, line 261) `bool link_has_local_lease_domain(Link *link);`
  - `link_hash_ops` (variable, line 202) `extern const struct hash_ops link_hash_ops;`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/ratelimit.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-forward.h`, `src/network/networkd-ipv6ll.h`, `src/shared/resolve-util.h`
- Imported by: `src/network/netdev/bond.c`, `src/network/netdev/hsr.c`, `src/network/netdev/ipoib.c`, `src/network/netdev/ipvlan.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macvlan.c`, `src/network/netdev/netdev-util.c`, `src/network/netdev/tunnel.h`, `src/network/netdev/vxlan.c`, `src/network/netdev/xfrm.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-speed-meter.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/tc/htb.c`, `src/network/tc/netem.c`, `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`, `src/network/tc/teql.c`

## src/network/networkd-lldp-rx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_lldp_rx_enabled` (function, line 25) `static bool link_lldp_rx_enabled(Link *link)`
  - `lldp_rx_handler` (function, line 46) `static void lldp_rx_handler(sd_lldp_rx *lldp_rx, sd_lldp_rx_event_t event, sd_lldp_neighbor *n, v...`
  - `link_lldp_rx_configure` (function, line 62) `int link_lldp_rx_configure(Link *link)`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 15) `DEFINE_CONFIG_PARSE_ENUM(config_parse_lldp_mode, lldp_mode, LLDPMode);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 23) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(lldp_mode, LLDPMode, LLDP_MODE_YES);`
  - `assert` (function, line 27) `assert(link);`
  - `log_link_debug` (function, line 53) `log_link_debug(link, "Received LLDP datagram from previously unknown neighbor, restarting 'fast' LLDP transmission.");`
- Depends on: `src/basic/string-table.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-lldp-rx.h`

## src/network/networkd-lldp-rx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LLDPMode` (enum, line 6)
  - `link_lldp_rx_configure` (function, line 13) `int link_lldp_rx_configure(Link *link);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 15) `DECLARE_STRING_TABLE_LOOKUP(lldp_mode, LLDPMode);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 17) `CONFIG_PARSER_PROTOTYPE(config_parse_lldp_mode);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-lldp-rx.c`, `src/network/networkd-network.h`, `src/network/test-network-tables.c`

## src/network/networkd-lldp-tx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_lldp_tx_enabled` (function, line 17) `static bool link_lldp_tx_enabled(Link *link)`
  - `link_lldp_tx_configure` (function, line 36) `int link_lldp_tx_configure(Link *link)`
  - `link_lldp_tx_update_capabilities` (function, line 95) `int link_lldp_tx_update_capabilities(Link *link)`
  - `config_parse_lldp_multicast_mode` (function, line 133) `int config_parse_lldp_multicast_mode(
                const char *unit,
                const cha...`
  - `assert` (function, line 19) `assert(link);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 131) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(lldp_multicast_mode, sd_lldp_multicast_mode_t);`
  - `log_syntax` (function, line 167) `log_syntax(unit, LOG_WARNING, filename, line, m, "Failed to parse %s=, ignoring assignment: %s", lvalue, rvalue);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/network/netdev/vlan.h`, `src/network/networkd-link.h`, `src/network/networkd-lldp-tx.h`, `src/network/networkd-manager.h`, `src/network/networkd-sysctl.h`, `src/systemd/sd-lldp-tx.h`

## src/network/networkd-lldp-tx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_lldp_tx_configure` (function, line 5) `int link_lldp_tx_configure(Link *link);`
  - `link_lldp_tx_update_capabilities` (function, line 7) `int link_lldp_tx_update_capabilities(Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 8) `CONFIG_PARSER_PROTOTYPE(config_parse_lldp_multicast_mode);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-sysctl.c`

## src/network/networkd-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_list_links` (function, line 23) `static int method_list_links(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 37) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `method_get_link_by_name` (function, line 60) `static int method_get_link_by_name(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_link_by_index` (function, line 90) `static int method_get_link_by_index(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `call_link_method` (function, line 120) `static int call_link_method(Manager *m, sd_bus_message *message, sd_bus_message_handler_t handler...`
  - `bus_method_set_link_ntp_servers` (function, line 139) `static int bus_method_set_link_ntp_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers` (function, line 143) `static int bus_method_set_link_dns_servers(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_method_set_link_dns_servers_ex` (function, line 147) `static int bus_method_set_link_dns_servers_ex(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `bus_method_set_link_domains` (function, line 151) `static int bus_method_set_link_domains(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_default_route` (function, line 155) `static int bus_method_set_link_default_route(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_method_set_link_llmnr` (function, line 159) `static int bus_method_set_link_llmnr(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_mdns` (function, line 163) `static int bus_method_set_link_mdns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dns_over_tls` (function, line 167) `static int bus_method_set_link_dns_over_tls(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `bus_method_set_link_dnssec` (function, line 171) `static int bus_method_set_link_dnssec(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_set_link_dnssec_negative_trust_anchors` (function, line 175) `static int bus_method_set_link_dnssec_negative_trust_anchors(sd_bus_message *message, void *userd...`
  - `bus_method_revert_link_ntp` (function, line 179) `static int bus_method_revert_link_ntp(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_revert_link_dns` (function, line 183) `static int bus_method_revert_link_dns(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_renew_link` (function, line 187) `static int bus_method_renew_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_force_renew_link` (function, line 191) `static int bus_method_force_renew_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reconfigure_link` (function, line 195) `static int bus_method_reconfigure_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_reload` (function, line 199) `static int bus_method_reload(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_describe_link` (function, line 227) `static int bus_method_describe_link(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_method_describe` (function, line 231) `static int bus_method_describe(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `property_get_namespace_id` (function, line 259) `static int property_get_namespace_id(
                sd_bus *bus,
                const char *pa...`
  - `property_get_namespace_nsid` (function, line 287) `static int property_get_namespace_nsid(
                sd_bus *bus,
                const char *...`
  - `manager_send_changed_strv` (function, line 433) `int manager_send_changed_strv(Manager *manager, char **properties)`
  - `empty_to_root` (function, line 49) `empty_to_root(path));`
  - `sd_bus_message_send` (function, line 57) `return sd_bus_message_send(reply);`
  - `assert` (function, line 124) `assert(m);`
  - `handler` (function, line 136) `return handler(message, l, error);`
  - `sd_bus_reply_method_return` (function, line 224) `return sd_bus_reply_method_return(message, NULL);`
  - `log_warning_errno` (function, line 280) `log_warning_errno(errno, "Failed to stat network namespace, ignoring: %m");`
  - `sd_bus_message_append` (function, line 284) `return sd_bus_message_append(reply, "t", id);`
  - `sd_bus_emit_properties_changed_strv` (function, line 440) `return sd_bus_emit_properties_changed_strv( manager->bus, "/org/freedesktop/network1", "org.freedesktop.network1.Manager", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/network/networkd-dhcp-server-bus.h`, `src/network/networkd-dhcp4-bus.h`, `src/network/networkd-dhcp6-bus.h`, `src/network/networkd-json.h`, `src/network/networkd-link-bus.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-network-bus.h`, `src/shared/bus-message-util.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/network/networkd-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_send_changed_strv` (function, line 7) `int manager_send_changed_strv(Manager *m, char **properties);`
  - `manager_object` (variable, line 5) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-bus.c`, `src/network/networkd-manager.c`, `src/network/networkd-state-file.c`, `src/network/networkd.c`

## src/network/networkd-manager-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vl_method_describe` (function, line 25) `static int vl_method_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `vl_method_get_states` (function, line 44) `static int vl_method_get_states(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_get_namespace_id` (function, line 64) `static int vl_method_get_namespace_id(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `link_append_lldp_neighbors` (function, line 96) `static int link_append_lldp_neighbors(Link *link, sd_json_variant *v, sd_json_variant **array)`
  - `vl_method_get_lldp_neighbors` (function, line 109) `static int vl_method_get_lldp_neighbors(sd_varlink *vlink, sd_json_variant *parameters, sd_varlin...`
  - `HASHMAP_FOREACH` (function, line 135) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `vl_method_set_persistent_storage` (function, line 158) `static int vl_method_set_persistent_storage(sd_varlink *vlink, sd_json_variant *parameters, sd_va...`
  - `vl_method_reload` (function, line 238) `static int vl_method_reload(sd_varlink *vlink, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `manager_varlink_init` (function, line 270) `int manager_varlink_init(Manager *m, int fd)`
  - `assert` (function, line 30) `assert(parameters);`
  - `sd_varlink_reply` (function, line 41) `return sd_varlink_reply(link, v);`
  - `sd_varlink_replybo` (function, line 54) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_STRING("AddressState", link_address_state_to_string(m->address_state)), SD_JSON_BUILD_PAIR_STRING("IPv4AddressState", link_address_state_to_string(m`
  - `sd_json_variant_append_arraybo` (function, line 100) `return sd_json_variant_append_arraybo( array, SD_JSON_BUILD_PAIR_INTEGER("InterfaceIndex", link->ifindex), SD_JSON_BUILD_PAIR_STRING("InterfaceName", link->ifname), JSON_BUILD_PAIR_STRV_NON_EMPTY("Int`
  - `log_warning` (function, line 193) `log_warning("The persistent storage is on read-only filesystem.");`
  - `sd_varlink_error` (function, line 194) `return sd_varlink_error(vlink, "io.systemd.Network.StorageReadOnly", NULL);`
  - `close_and_replace` (function, line 229) `close_and_replace(manager->persistent_storage_fd, fd);`
  - `manager_toggle_dhcp4_server_state` (function, line 233) `manager_toggle_dhcp4_server_state(manager, ready);`
  - `TAKE_FD` (function, line 325) `TAKE_FD(fd_close);`
- Depends on: `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/stat-util.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-json.h`, `src/network/networkd-link-varlink.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-varlink.h`, `src/network/networkd-manager.h`, `src/shared/bus-polkit.h`, `src/shared/varlink-io.systemd.Network.Link.h`, `src/shared/varlink-io.systemd.Network.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-manager-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 5) `int manager_varlink_init(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`

## src/network/networkd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_prepare_for_sleep` (function, line 63) `static int match_prepare_for_sleep(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `on_connected` (function, line 87) `static int on_connected(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_connect_bus` (function, line 105) `static int manager_connect_bus(Manager *m)`
  - `manager_process_uevent` (function, line 156) `static int manager_process_uevent(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_connect_udev` (function, line 180) `static int manager_connect_udev(Manager *m)`
  - `manager_listen_fds` (function, line 215) `static int manager_listen_fds(Manager *m, int *ret_rtnl_fd, int *ret_varlink_fd, int *ret_varlink...`
  - `manager_connect_genl` (function, line 278) `static int manager_connect_genl(Manager *m)`
  - `manager_connect_nfnl` (function, line 309) `static int manager_connect_nfnl(Manager *m)`
  - `manager_setup_rtnl_filter` (function, line 331) `static int manager_setup_rtnl_filter(Manager *manager)`
  - `manager_connect_rtnl` (function, line 365) `static int manager_connect_rtnl(Manager *m, int fd)`
  - `manager_post_handler` (function, line 461) `static int manager_post_handler(sd_event_source *s, void *userdata)`
  - `manager_stop` (function, line 495) `static int manager_stop(Manager *manager, ManagerState state)`
  - `signal_terminate_callback` (function, line 524) `static int signal_terminate_callback(sd_event_source *s, const struct signalfd_siginfo *si, void ...`
  - `signal_restart_callback` (function, line 528) `static int signal_restart_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `signal_reload_callback` (function, line 532) `static int signal_reload_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *us...`
  - `manager_set_keep_configuration` (function, line 540) `static int manager_set_keep_configuration(Manager *m)`
  - `manager_setup` (function, line 566) `int manager_setup(Manager *m)`
  - `persistent_storage_open` (function, line 653) `static int persistent_storage_open(void)`
  - `manager_new` (function, line 676) `int manager_new(Manager **ret, bool test_mode)`
  - `manager_free` (function, line 713) `Manager* manager_free(Manager *m)`
  - `manager_start` (function, line 790) `int manager_start(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 820) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 838) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `manager_load_config` (function, line 848) `int manager_load_config(Manager *m)`
  - `manager_enumerate_internal` (function, line 875) `int manager_enumerate_internal(
                Manager *m,
                sd_netlink *nl,
     ...`
  - `manager_enumerate_links` (function, line 905) `static int manager_enumerate_links(Manager *m)`
  - `manager_enumerate_qdisc` (function, line 933) `static int manager_enumerate_qdisc(Manager *m)`
  - `manager_enumerate_tclass` (function, line 947) `static int manager_enumerate_tclass(Manager *m)`
  - `manager_enumerate_addresses` (function, line 962) `static int manager_enumerate_addresses(Manager *m)`
  - `manager_enumerate_neighbors` (function, line 976) `static int manager_enumerate_neighbors(Manager *m)`
  - `manager_enumerate_routes` (function, line 990) `static int manager_enumerate_routes(Manager *m)`
  - `manager_enumerate_rules` (function, line 1007) `static int manager_enumerate_rules(Manager *m)`
  - `manager_enumerate_nexthop` (function, line 1024) `static int manager_enumerate_nexthop(Manager *m)`
  - `manager_enumerate_nl80211_wiphy` (function, line 1041) `static int manager_enumerate_nl80211_wiphy(Manager *m)`
  - `manager_enumerate_nl80211_config` (function, line 1055) `static int manager_enumerate_nl80211_config(Manager *m)`
  - `manager_enumerate_nl80211_mlme` (function, line 1069) `static int manager_enumerate_nl80211_mlme(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1076) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `manager_enumerate` (function, line 1098) `int manager_enumerate(Manager *m)`
  - `set_hostname_handler` (function, line 1167) `static int set_hostname_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_set_hostname` (function, line 1182) `int manager_set_hostname(Manager *m, const char *hostname)`
  - `set_timezone_handler` (function, line 1212) `static int set_timezone_handler(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `manager_set_timezone` (function, line 1227) `int manager_set_timezone(Manager *m, const char *tz)`
  - `manager_reload` (function, line 1259) `int manager_reload(Manager *m, sd_bus_message *message, sd_varlink *varlink)`
  - `assert` (function, line 68) `assert(message);`
  - `bus_log_parse_error` (function, line 73) `bus_log_parse_error(r);`
  - `log_debug` (function, line 79) `log_debug("Coming back from suspend, reconfiguring all connections...");`
  - `close_and_notify_warn` (function, line 267) `else close_and_notify_warn(fd, names[i]);`
  - `log_warning_errno` (function, line 317) `log_warning_errno(r, "Failed to open nftables netlink socket. IPMasquerade= and NFTSet= settings will not be applied. Ignoring: %m");`
  - `sd_netlink_attach_filter` (function, line 362) `return sd_netlink_attach_filter(manager->rtnl, ELEMENTSOF(filter), filter);`
  - `TAKE_FD` (function, line 380) `TAKE_FD(fd_close);`
  - `sd_event_exit` (function, line 487) `return sd_event_exit(sd_event_source_get_event(s), 0);`
  - `assert_not_reached` (function, line 488) `default: assert_not_reached();`
  - `manager_remove_sysctl_monitor` (function, line 717) `manager_remove_sysctl_monitor(m);`
  - `free` (function, line 719) `free(m->state_file);`
  - `netdev_detach` (function, line 738) `netdev_detach(n);`
  - `ordered_set_free` (function, line 745) `ordered_set_free(m->address_pools);`
  - `hashmap_free` (function, line 747) `hashmap_free(m->route_table_names_by_number);`
  - `set_free` (function, line 750) `set_free(m->rules);`
  - `sd_bus_slot_unref` (function, line 752) `sd_bus_slot_unref(m->slot_mm);`
  - `sd_netlink_unref` (function, line 755) `sd_netlink_unref(m->rtnl);`
  - `sd_resolve_unref` (function, line 759) `sd_resolve_unref(m->resolve);`
  - `sd_event_source_unref` (function, line 767) `sd_event_source_unref(m->speed_meter_event_source);`
  - `sd_event_unref` (function, line 769) `sd_event_unref(m->event);`
  - `sd_device_monitor_unref` (function, line 770) `sd_device_monitor_unref(m->device_monitor);`
  - `sd_bus_flush_close_unref` (function, line 778) `sd_bus_flush_close_unref(m->bus);`
  - `safe_close` (function, line 782) `safe_close(m->ethtool_fd);`
  - `mfree` (function, line 787) `return mfree(m);`
  - `manager_set_sysctl` (function, line 810) `manager_set_sysctl(m);`
  - `log_link_warning_errno` (function, line 827) `log_link_warning_errno(link, r, "Failed to check if link is initialized: %m");`
  - `link_enter_failed` (function, line 828) `link_enter_failed(link);`
  - `manager_clear_unmanaged_tuntap_fds` (function, line 857) `manager_clear_unmanaged_tuntap_fds(m);`
  - `RET_GATHER` (function, line 900) `RET_GATHER(r, process(nl, reply_one, m));`
  - `log_debug_errno` (function, line 1272) `log_debug_errno(r, "Failed to reload .netdev files: %m");`
  - `RCVBUF_SIZE` (macro, line 62) `#define RCVBUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/filter.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/tuntap.h`, `src/network/networkd-address-label.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager-varlink.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-queue.h`, `src/network/networkd-resolve-hook.h`, `src/network/networkd-route.h`, `src/network/networkd-routing-policy-rule.h`, `src/network/networkd-serialize.h`, `src/network/networkd-speed-meter.h`, `src/network/networkd-state-file.h`, `src/network/networkd-varlink-metrics.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wiphy.h`, `src/network/networkd-wwan-bus.h`, `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/mount-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-resolve.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 16)
  - `ManagerState` (enum, line 7)
  - `manager_get_sysctl_shadow` (function, line 155) `static inline Hashmap** manager_get_sysctl_shadow(Manager *manager)`
  - `manager_new` (function, line 135) `int manager_new(Manager **ret, bool test_mode);`
  - `manager_free` (function, line 137) `Manager* manager_free(Manager *m);`
  - `manager_setup` (function, line 138) `int manager_setup(Manager *m);`
  - `manager_start` (function, line 140) `int manager_start(Manager *m);`
  - `manager_load_config` (function, line 141) `int manager_load_config(Manager *m);`
  - `manager_enumerate_internal` (function, line 143) `int manager_enumerate_internal( Manager *m, sd_netlink *nl, sd_netlink_message *req, int (*process)(sd_netlink *, sd_netlink_message *, Manager *));`
  - `manager_enumerate` (function, line 149) `int manager_enumerate(Manager *m);`
  - `manager_set_hostname` (function, line 150) `int manager_set_hostname(Manager *m, const char *hostname);`
  - `manager_set_timezone` (function, line 152) `int manager_set_timezone(Manager *m, const char *tz);`
  - `manager_reload` (function, line 153) `int manager_reload(Manager *m, sd_bus_message *message, sd_varlink *varlink);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 163) `DEFINE_TRIVIAL_CLEANUP_FUNC(Manager*, manager_free);`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-network.h`
- Imported by: `src/network/fuzz-netdev-parser.c`, `src/network/fuzz-network-parser.c`, `src/network/netdev/batadv.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-conf.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-network-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-speed-meter.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/networkd.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`, `src/network/test-network.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-ndisc.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_dnssl_domain` (function, line 48) `char* ndisc_dnssl_domain(const NDiscDNSSL *n)`
  - `link_ndisc_enabled` (function, line 52) `bool link_ndisc_enabled(Link *link)`
  - `network_adjust_ndisc` (function, line 90) `void network_adjust_ndisc(Network *network)`
  - `ndisc_address_ready_callback` (function, line 112) `static int ndisc_address_ready_callback(Address *address)`
  - `ndisc_check_ready` (function, line 125) `static int ndisc_check_ready(Link *link)`
  - `SET_FOREACH` (function, line 136) `SET_FOREACH(address, link->addresses)`
  - `ndisc_remove_unused_nexthop` (function, line 164) `static int ndisc_remove_unused_nexthop(Link *link, NextHop *nexthop)`
  - `ORDERED_SET_FOREACH` (function, line 185) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `ndisc_remove_unused_nexthop_by_id` (function, line 200) `static int ndisc_remove_unused_nexthop_by_id(Link *link, uint32_t id)`
  - `ndisc_remove_unused_nexthops` (function, line 214) `static int ndisc_remove_unused_nexthops(Link *link)`
  - `ndisc_generate_nexthop_id` (function, line 229) `static uint32_t ndisc_generate_nexthop_id(const NextHop *nexthop, Link *link, sd_id128_t app_id, ...`
  - `ndisc_nexthop_equal` (function, line 246) `static bool ndisc_nexthop_equal(const NextHop *a, const NextHop *b)`
  - `ndisc_take_nexthop_id` (function, line 264) `static bool ndisc_take_nexthop_id(NextHop *nexthop, const NextHop *existing, Manager *manager)`
  - `ndisc_nexthop_find_id` (function, line 279) `static int ndisc_nexthop_find_id(NextHop *nexthop, Link *link)`
  - `ORDERED_SET_FOREACH` (function, line 305) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `ndisc_nexthop_new` (function, line 316) `static int ndisc_nexthop_new(const Route *route, Link *link, NextHop **ret)`
  - `ndisc_nexthop_acquire_id` (function, line 343) `static int ndisc_nexthop_acquire_id(NextHop *nexthop, Link *link)`
  - `ndisc_nexthop_handler` (function, line 380) `static int ndisc_nexthop_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `ndisc_request_nexthop` (function, line 397) `static int ndisc_request_nexthop(NextHop *nexthop, Link *link)`
  - `ndisc_set_route_nexthop` (function, line 419) `static int ndisc_set_route_nexthop(Route *route, Link *link, bool request)`
  - `ndisc_route_handler` (function, line 451) `static int ndisc_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link,...`
  - `ndisc_set_route_priority` (function, line 469) `static void ndisc_set_route_priority(Link *link, Route *route)`
  - `ndisc_request_route` (function, line 491) `static int ndisc_request_route(Route *route, Link *link)`
  - `FOREACH_ARGUMENT` (function, line 509) `FOREACH_ARGUMENT(pref, SD_NDISC_PREFERENCE_LOW, SD_NDISC_PREFERENCE_MEDIUM, SD_NDISC_PREFERENCE_H...`
  - `ndisc_route_prepare` (function, line 581) `static void ndisc_route_prepare(Route *route, Link *link)`
  - `ndisc_router_route_prepare` (function, line 591) `static int ndisc_router_route_prepare(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_request_router_route` (function, line 604) `static int ndisc_request_router_route(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_remove_route` (function, line 618) `static int ndisc_remove_route(Route *route, Link *link)`
  - `FOREACH_ARGUMENT` (function, line 631) `FOREACH_ARGUMENT(pref, SD_NDISC_PREFERENCE_LOW, SD_NDISC_PREFERENCE_MEDIUM, SD_NDISC_PREFERENCE_H...`
  - `ndisc_remove_router_route` (function, line 668) `static int ndisc_remove_router_route(Route *route, Link *link, sd_ndisc_router *rt)`
  - `ndisc_address_handler` (function, line 682) `static int ndisc_address_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `ndisc_request_address` (function, line 699) `static int ndisc_request_address(Address *address, Link *link)`
  - `ndisc_reconfigure_address` (function, line 743) `int ndisc_reconfigure_address(Address *address, Link *link)`
  - `ndisc_redirect_route_new` (function, line 765) `static int ndisc_redirect_route_new(sd_ndisc_redirect *rd, Route **ret)`
  - `ndisc_remove_redirect_route` (function, line 802) `static int ndisc_remove_redirect_route(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_redirect_hash_func` (function, line 818) `static void ndisc_redirect_hash_func(const sd_ndisc_redirect *x, struct siphash *state)`
  - `ndisc_redirect_compare_func` (function, line 829) `static int ndisc_redirect_compare_func(const sd_ndisc_redirect *x, const sd_ndisc_redirect *y)`
  - `ndisc_redirect_equal` (function, line 848) `static int ndisc_redirect_equal(sd_ndisc_redirect *x, sd_ndisc_redirect *y)`
  - `ndisc_redirect_drop_conflict` (function, line 877) `static int ndisc_redirect_drop_conflict(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_redirect_verify_sender` (function, line 895) `static int ndisc_redirect_verify_sender(Link *link, sd_ndisc_redirect *rd)`
  - `HASHMAP_FOREACH` (function, line 951) `HASHMAP_FOREACH(rt, link->ndisc_routers_by_sender)`
  - `ndisc_redirect_handler` (function, line 966) `static int ndisc_redirect_handler(Link *link, sd_ndisc_redirect *rd)`
  - `ndisc_drop_redirect` (function, line 1020) `static int ndisc_drop_redirect(Link *link, const struct in6_addr *router)`
  - `SET_FOREACH` (function, line 1027) `SET_FOREACH(rd, link->ndisc_redirects)`
  - `ndisc_update_redirect_sender` (function, line 1045) `static int ndisc_update_redirect_sender(Link *link, const struct in6_addr *original_address, cons...`
  - `SET_FOREACH` (function, line 1054) `SET_FOREACH(rd, link->ndisc_redirects)`
  - `ndisc_router_drop_default` (function, line 1071) `static int ndisc_router_drop_default(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH` (function, line 1098) `HASHMAP_FOREACH(route_gw, link->network->routes_by_section)`
  - `ndisc_router_process_default` (function, line 1119) `static int ndisc_router_process_default(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH` (function, line 1172) `HASHMAP_FOREACH(route_gw, link->network->routes_by_section)`
  - `ndisc_update_router_address` (function, line 1204) `static int ndisc_update_router_address(Link *link, const struct in6_addr *original_address, const...`
  - `ndisc_drop_router_one` (function, line 1233) `static int ndisc_drop_router_one(Link *link, sd_ndisc_router *rt, usec_t timestamp_usec)`
  - `ndisc_drop_routers` (function, line 1255) `static int ndisc_drop_routers(Link *link, const struct in6_addr *router, usec_t timestamp_usec)`
  - `ndisc_remember_router` (function, line 1275) `static int ndisc_remember_router(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_reachable_time` (function, line 1297) `static int ndisc_router_process_reachable_time(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_retransmission_time` (function, line 1331) `static int ndisc_router_process_retransmission_time(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_hop_limit` (function, line 1365) `static int ndisc_router_process_hop_limit(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_mtu` (function, line 1401) `static int ndisc_router_process_mtu(Link *link, sd_ndisc_router *rt)`
  - `ndisc_address_set_lifetime` (function, line 1425) `static int ndisc_address_set_lifetime(Address *address, Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_autonomous_prefix` (function, line 1484) `static int ndisc_router_process_autonomous_prefix(Link *link, sd_ndisc_router *rt)`
  - `HASHMAP_FOREACH_KEY` (function, line 1538) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `ndisc_router_process_onlink_prefix` (function, line 1565) `static int ndisc_router_process_onlink_prefix(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_process_prefix` (function, line 1627) `static int ndisc_router_process_prefix(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_router_process_route` (function, line 1689) `static int ndisc_router_process_route(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_rdnss_hash_func` (function, line 1768) `static void ndisc_rdnss_hash_func(const NDiscRDNSS *x, struct siphash *state)`
  - `ndisc_rdnss_compare_func` (function, line 1772) `static int ndisc_rdnss_compare_func(const NDiscRDNSS *a, const NDiscRDNSS *b)`
  - `ndisc_router_process_rdnss` (function, line 1783) `static int ndisc_router_process_rdnss(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_dnssl_hash_func` (function, line 1863) `static void ndisc_dnssl_hash_func(const NDiscDNSSL *x, struct siphash *state)`
  - `ndisc_dnssl_compare_func` (function, line 1867) `static int ndisc_dnssl_compare_func(const NDiscDNSSL *a, const NDiscDNSSL *b)`
  - `ndisc_router_process_dnssl` (function, line 1878) `static int ndisc_router_process_dnssl(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `STRV_FOREACH` (function, line 1907) `STRV_FOREACH(j, l)`
  - `ndisc_captive_portal_free` (function, line 1955) `static NDiscCaptivePortal* ndisc_captive_portal_free(NDiscCaptivePortal *x)`
  - `ndisc_captive_portal_hash_func` (function, line 1965) `static void ndisc_captive_portal_hash_func(const NDiscCaptivePortal *x, struct siphash *state)`
  - `ndisc_captive_portal_compare_func` (function, line 1970) `static int ndisc_captive_portal_compare_func(const NDiscCaptivePortal *a, const NDiscCaptivePorta...`
  - `ndisc_router_process_captive_portal` (function, line 1983) `static int ndisc_router_process_captive_portal(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_captive_portal_free` (function, line 2024) `ndisc_captive_portal_free(set_remove(link->ndisc_captive_portals,
                               ...`
  - `ndisc_pref64_hash_func` (function, line 2074) `static void ndisc_pref64_hash_func(const NDiscPREF64 *x, struct siphash *state)`
  - `ndisc_pref64_compare_func` (function, line 2081) `static int ndisc_pref64_compare_func(const NDiscPREF64 *a, const NDiscPREF64 *b)`
  - `ndisc_router_process_pref64` (function, line 2101) `static int ndisc_router_process_pref64(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `free` (function, line 2137) `free(set_remove(link->ndisc_pref64,
                                &(NDiscPREF64)`
  - `ndisc_dnr_free` (function, line 2182) `static NDiscDNR* ndisc_dnr_free(NDiscDNR *x)`
  - `ndisc_dnr_compare_func` (function, line 2192) `static int ndisc_dnr_compare_func(const NDiscDNR *a, const NDiscDNR *b)`
  - `ndisc_dnr_hash_func` (function, line 2203) `static void ndisc_dnr_hash_func(const NDiscDNR *x, struct siphash *state)`
  - `sd_dns_resolver_copy` (function, line 2216) `static int sd_dns_resolver_copy(const sd_dns_resolver *a, sd_dns_resolver *b)`
  - `ndisc_router_process_encrypted_dns` (function, line 2253) `static int ndisc_router_process_encrypted_dns(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_router_process_options` (function, line 2331) `static int ndisc_router_process_options(Link *link, sd_ndisc_router *rt, bool zero_lifetime)`
  - `ndisc_drop_outdated` (function, line 2391) `static int ndisc_drop_outdated(Link *link, const struct in6_addr *router, usec_t timestamp_usec)`
  - `SET_FOREACH` (function, line 2415) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2438) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 2453) `SET_FOREACH(rdnss, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 2464) `SET_FOREACH(dnssl, link->ndisc_dnssl)`
  - `SET_FOREACH` (function, line 2475) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `SET_FOREACH` (function, line 2486) `SET_FOREACH(p64, link->ndisc_pref64)`
  - `SET_FOREACH` (function, line 2498) `SET_FOREACH(dnr, link->ndisc_dnr)`
  - `ndisc_expire_handler` (function, line 2516) `static int ndisc_expire_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ndisc_setup_expire` (function, line 2529) `static int ndisc_setup_expire(Link *link)`
  - `HASHMAP_FOREACH` (function, line 2545) `HASHMAP_FOREACH(rt, link->ndisc_routers_by_sender)`
  - `SET_FOREACH` (function, line 2553) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2566) `SET_FOREACH(address, link->addresses)`
  - `ndisc_start_dhcp6_client` (function, line 2602) `static int ndisc_start_dhcp6_client(Link *link, sd_ndisc_router *rt)`
  - `ndisc_router_handler` (function, line 2645) `static int ndisc_router_handler(Link *link, sd_ndisc_router *rt)`
  - `ndisc_neighbor_handle_non_router_message` (function, line 2738) `static int ndisc_neighbor_handle_non_router_message(Link *link, sd_ndisc_neighbor *na)`
  - `ndisc_neighbor_handle_router_message` (function, line 2765) `static int ndisc_neighbor_handle_router_message(Link *link, sd_ndisc_neighbor *na)`
  - `SET_FOREACH` (function, line 2801) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 2815) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 2826) `SET_FOREACH(rdnss, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 2834) `SET_FOREACH(dnssl, link->ndisc_dnssl)`
  - `SET_FOREACH` (function, line 2842) `SET_FOREACH(cp, link->ndisc_captive_portals)`
  - `SET_FOREACH` (function, line 2850) `SET_FOREACH(p64, link->ndisc_pref64)`
  - `SET_FOREACH` (function, line 2858) `SET_FOREACH(dnr, link->ndisc_dnr)`
  - `ndisc_neighbor_handler` (function, line 2867) `static int ndisc_neighbor_handler(Link *link, sd_ndisc_neighbor *na)`
  - `ndisc_handler` (function, line 2886) `static void ndisc_handler(sd_ndisc *nd, sd_ndisc_event_t event, void *message, void *userdata)`
  - `ndisc_configure` (function, line 2933) `static int ndisc_configure(Link *link)`
  - `ndisc_start` (function, line 2969) `int ndisc_start(Link *link)`
  - `ndisc_process_request` (function, line 2996) `static int ndisc_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_ndisc` (function, line 3017) `int link_request_ndisc(Link *link)`
  - `link_drop_ndisc_config` (function, line 3036) `int link_drop_ndisc_config(Link *link, Network *network)`
  - `SET_FOREACH` (function, line 3094) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 3118) `SET_FOREACH(address, link->addresses)`
  - `ndisc_stop` (function, line 3133) `int ndisc_stop(Link *link)`
  - `ndisc_flush` (function, line 3141) `void ndisc_flush(Link *link)`
  - `assert` (function, line 54) `assert(link);`
  - `log_link_debug` (function, line 133) `log_link_debug(link, "%s(): SLAAC addresses and routes are not set.", __func__);`
  - `link_check_ready` (function, line 160) `link_check_ready(link);`
  - `siphash24_init` (function, line 235) `siphash24_init(&state, app_id.bytes);`
  - `siphash24_compress_typesafe` (function, line 236) `siphash24_compress_typesafe(nexthop->protocol, &state);`
  - `siphash24_compress_string` (function, line 237) `siphash24_compress_string(link->ifname, &state);`
  - `log_nexthop_debug` (function, line 274) `log_nexthop_debug(existing, "Found matching", manager);`
  - `log_link_debug_errno` (function, line 376) `return log_link_debug_errno(link, SYNTHETIC_ERRNO(EBUSY), "Cannot find free nexthop ID for %s.", IN6_ADDR_TO_STRING(&nexthop->gw.address.in6));`
  - `route_adjust_nexthops` (function, line 447) `finalize: return route_adjust_nexthops(route, link);`
  - `assert_not_reached` (function, line 487) `default: assert_not_reached();`
  - `sd_ndisc_router_get_sender_address` (function, line 601) `return sd_ndisc_router_get_sender_address(rt, &route->provider.in6);`
  - `RET_GATHER` (function, line 653) `RET_GATHER(ret, route_remove_and_cancel(existing, link->manager));`
  - `memcmp` (function, line 838) `return memcmp(&dest_x, &dest_y, sizeof(dest_x));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 841) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( ndisc_redirect_hash_ops, sd_ndisc_redirect, ndisc_redirect_hash_func, ndisc_redirect_compare_func, sd_ndisc_redirect_unref);`
  - `in6_addr_equal` (function, line 874) `return in6_addr_equal(&a, &b);`
  - `sd_ndisc_redirect_ref` (function, line 999) `sd_ndisc_redirect_ref(rd);`
  - `sd_ndisc_redirect_unref` (function, line 1039) `sd_ndisc_redirect_unref(set_remove(link->ndisc_redirects, rd));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 1196) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( ndisc_router_hash_ops, struct in6_addr, in6_addr_hash_func, in6_addr_compare_func, sd_ndisc_router, sd_ndisc_router_unref);`
  - `TAKE_PTR` (function, line 1229) `TAKE_PTR(rt);`
  - `sd_ndisc_router_unref` (function, line 1250) `sd_ndisc_router_unref(hashmap_remove(link->ndisc_routers_by_sender, &rt->packet->sender_address));`
  - `sd_ndisc_router_ref` (function, line 1293) `sd_ndisc_router_ref(rt);`
  - `authenticated` (function, line 1466) `* obtained has been authenticated (e.g., via Secure Neighbor Discovery [RFC3971]). If the Router * Advertisement was authenticated, the valid lifetime of the corresponding address should be set * to t`
  - `strcmp` (function, line 1869) `return strcmp(ndisc_dnssl_domain(a), ndisc_dnssl_domain(b));`
  - `strcpy` (function, line 1915) `strcpy(ndisc_dnssl_domain(s), *j);`
  - `mfree` (function, line 1961) `return mfree(x);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1963) `DEFINE_TRIVIAL_CLEANUP_FUNC(NDiscCaptivePortal*, ndisc_captive_portal_free);`
  - `strcmp_ptr` (function, line 1974) `return strcmp_ptr(a->captive_portal, b->captive_portal);`
  - `link_dirty` (function, line 2070) `link_dirty(link);`
  - `sd_dns_resolver_done` (function, line 2186) `sd_dns_resolver_done(&x->resolver);`
  - `siphash24_compress_resolver` (function, line 2206) `siphash24_compress_resolver(&x->resolver, state);`
  - `log_link_warning` (function, line 2302) `log_link_warning(link, "Too many Encrypted DNS records received. Only first %u records will be used.", NDISC_ENCRYPTED_DNS_MAX);`
  - `assert_se` (function, line 2522) `assert_se(sd_event_now(link->manager->event, CLOCK_BOOTTIME, &now_usec) >= 0);`
  - `_cleanup_` (function, line 2759) `_cleanup_(sd_ndisc_router_unrefp) sd_ndisc_router *rt = hashmap_remove(link->ndisc_routers_by_sender, &address);`
  - `link_enter_failed` (function, line 2899) `link_enter_failed(link);`
  - `log_link_warning_errno` (function, line 2915) `log_link_warning_errno(link, r, "Failed to process Redirect message: %m");`
  - `sd_ndisc_stop` (function, line 3138) `return sd_ndisc_stop(link->ndisc);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 3164) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(ndisc_start_dhcp6_client, IPv6AcceptRAStartDHCP6Client, IPV6_ACCEPT_RA_START_DHCP6_CLIENT_YES);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 3166) `DEFINE_CONFIG_PARSE_ENUM(config_parse_ndisc_start_dhcp6_client, ndisc_start_dhcp6_client, IPv6AcceptRAStartDHCP6Client);`
  - `NDISC_DNSSL_MAX` (macro, line 36) `#define NDISC_DNSSL_MAX`
  - `NDISC_RDNSS_MAX` (macro, line 38) `#define NDISC_RDNSS_MAX`
  - `NDISC_ENCRYPTED_DNS_MAX` (macro, line 39) `#define NDISC_ENCRYPTED_DNS_MAX`
  - `NDISC_CAPTIVE_PORTAL_MAX` (macro, line 42) `#define NDISC_CAPTIVE_PORTAL_MAX`
  - `NDISC_PREF64_MAX` (macro, line 45) `#define NDISC_PREF64_MAX`
  - `NDISC_NEXTHOP_APP_ID` (macro, line 227) `#define NDISC_NEXTHOP_APP_ID`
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
  - `ndisc_dnssl_domain` (function, line 55) `char* ndisc_dnssl_domain(const NDiscDNSSL *n);`
  - `link_ndisc_enabled` (function, line 57) `bool link_ndisc_enabled(Link *link);`
  - `network_adjust_ndisc` (function, line 59) `void network_adjust_ndisc(Network *network);`
  - `ndisc_start` (function, line 61) `int ndisc_start(Link *link);`
  - `ndisc_stop` (function, line 63) `int ndisc_stop(Link *link);`
  - `ndisc_flush` (function, line 64) `void ndisc_flush(Link *link);`
  - `link_request_ndisc` (function, line 65) `int link_request_ndisc(Link *link);`
  - `link_drop_ndisc_config` (function, line 67) `int link_drop_ndisc_config(Link *link, Network *network);`
  - `ndisc_reconfigure_address` (function, line 68) `int ndisc_reconfigure_address(Address *address, Link *link);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 69) `CONFIG_PARSER_PROTOTYPE(config_parse_ndisc_start_dhcp6_client);`
- Depends on: `src/include/override/netinet/in.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-network.h`, `src/network/networkd-sysctl.c`, `src/network/networkd-wwan.c`

## src/network/networkd-neighbor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `neighbor_detach_impl` (function, line 20) `static Neighbor* neighbor_detach_impl(Neighbor *neighbor)`
  - `neighbor_detach` (function, line 40) `static void neighbor_detach(Neighbor *neighbor)`
  - `neighbor_free` (function, line 44) `static Neighbor* neighbor_free(Neighbor *neighbor)`
  - `neighbor_new` (function, line 81) `static int neighbor_new(Neighbor **ret)`
  - `neighbor_new_static` (function, line 98) `static int neighbor_new_static(Network *network, const char *filename, unsigned section_line, Nei...`
  - `neighbor_dup` (function, line 134) `static int neighbor_dup(const Neighbor *neighbor, Neighbor **ret)`
  - `neighbor_hash_func` (function, line 154) `static void neighbor_hash_func(const Neighbor *neighbor, struct siphash *state)`
  - `neighbor_compare_func` (function, line 168) `static int neighbor_compare_func(const Neighbor *a, const Neighbor *b)`
  - `neighbor_get_request` (function, line 182) `static int neighbor_get_request(Link *link, const Neighbor *neighbor, Request **ret)`
  - `neighbor_get` (function, line 206) `int neighbor_get(Link *link, const Neighbor *in, Neighbor **ret)`
  - `neighbor_attach` (function, line 221) `static int neighbor_attach(Link *link, Neighbor *neighbor)`
  - `log_neighbor_debug` (function, line 239) `static void log_neighbor_debug(const Neighbor *neighbor, const char *str, const Link *link)`
  - `neighbor_forget` (function, line 257) `static void neighbor_forget(Link *link, Neighbor *neighbor, const char *msg)`
  - `neighbor_configure` (function, line 274) `static int neighbor_configure(Neighbor *neighbor, Link *link, Request *req)`
  - `neighbor_process_request` (function, line 307) `static int neighbor_process_request(Request *req, Link *link, Neighbor *neighbor)`
  - `static_neighbor_configure_handler` (function, line 329) `static int static_neighbor_configure_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *re...`
  - `link_request_neighbor` (function, line 351) `static int link_request_neighbor(Link *link, const Neighbor *neighbor)`
  - `link_request_static_neighbors` (function, line 402) `int link_request_static_neighbors(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 412) `ORDERED_HASHMAP_FOREACH(neighbor, link->network->neighbors_by_section)`
  - `neighbor_remove_handler` (function, line 429) `static int neighbor_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `neighbor_remove` (function, line 455) `int neighbor_remove(Neighbor *neighbor, Link *link)`
  - `link_drop_unmanaged_neighbors` (function, line 486) `int link_drop_unmanaged_neighbors(Link *link)`
  - `SET_FOREACH` (function, line 495) `SET_FOREACH(neighbor, link->neighbors)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 507) `ORDERED_HASHMAP_FOREACH(neighbor, link->network->neighbors_by_section)`
  - `SET_FOREACH` (function, line 515) `SET_FOREACH(neighbor, link->neighbors)`
  - `link_drop_static_neighbors` (function, line 524) `int link_drop_static_neighbors(Link *link)`
  - `SET_FOREACH` (function, line 530) `SET_FOREACH(neighbor, link->neighbors)`
  - `manager_rtnl_process_neighbor` (function, line 545) `int manager_rtnl_process_neighbor(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `neighbor_section_verify` (function, line 676) `static int neighbor_section_verify(Neighbor *neighbor)`
  - `network_drop_invalid_neighbors` (function, line 700) `int network_drop_invalid_neighbors(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 707) `ORDERED_HASHMAP_FOREACH(neighbor, network->neighbors_by_section)`
  - `config_parse_neighbor_section` (function, line 746) `int config_parse_neighbor_section(
                const char *unit,
                const char *...`
  - `assert` (function, line 22) `assert(neighbor);`
  - `ordered_hashmap_remove` (function, line 27) `ordered_hashmap_remove(neighbor->network->neighbors_by_section, neighbor->section);`
  - `set_remove` (function, line 33) `set_remove(neighbor->link->neighbors, neighbor);`
  - `neighbor_unref` (function, line 42) `neighbor_unref(neighbor_detach_impl(neighbor));`
  - `config_section_free` (function, line 50) `config_section_free(neighbor->section);`
  - `mfree` (function, line 52) `return mfree(neighbor);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 54) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Neighbor, neighbor, neighbor_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 60) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( neighbor_hash_ops_detach, Neighbor, neighbor_hash_func, neighbor_compare_func, neighbor_detach);`
  - `DEFINE_PRIVATE_HASH_OPS` (function, line 67) `DEFINE_PRIVATE_HASH_OPS( neighbor_hash_ops, Neighbor, neighbor_hash_func, neighbor_compare_func);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 73) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( neighbor_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, Neighbor, neighbor_detach);`
  - `siphash24_compress_typesafe` (function, line 157) `siphash24_compress_typesafe(neighbor->dst_addr.family, state);`
  - `neigh_lookup` (function, line 165) `* See neigh_lookup() in the kernel. */ in_addr_hash_func(&neighbor->dst_addr.address, neighbor->dst_addr.family, state);`
  - `memcmp` (function, line 179) `return memcmp(&a->dst_addr.address, &b->dst_addr.address, FAMILY_ADDRESS_SIZE(a->dst_addr.family));`
  - `neighbor_ref` (function, line 236) `neighbor_ref(neighbor);`
  - `log_link_debug` (function, line 250) `log_link_debug(link, "%s %s neighbor (%s): lladdr: %s, dst: %s", str, strna(network_config_source_to_string(neighbor->source)), strna(state), HW_ADDR_TO_STR(&neighbor->ll_addr), IN_ADDR_TO_STRING(neig`
  - `neighbor_enter_removed` (function, line 269) `neighbor_enter_removed(neighbor);`
  - `request_call_netlink_async` (function, line 304) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `neighbor_enter_configuring` (function, line 322) `neighbor_enter_configuring(neighbor);`
  - `log_link_message_warning_errno` (function, line 338) `log_link_message_warning_errno(link, m, r, "Could not set neighbor");`
  - `link_enter_failed` (function, line 339) `link_enter_failed(link);`
  - `link_check_ready` (function, line 346) `link_check_ready(link);`
  - `neighbor_enter_requesting` (function, line 394) `neighbor_enter_requesting(tmp);`
  - `TAKE_PTR` (function, line 398) `TAKE_PTR(tmp);`
  - `link_set_state` (function, line 424) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_link_message_full_errno` (function, line 445) `log_link_message_full_errno(link, m, (r == -ESRCH || !neighbor->link) ? LOG_DEBUG : LOG_WARNING, r, "Could not remove neighbor");`
  - `neighbor_enter_removing` (function, line 482) `neighbor_enter_removing(neighbor);`
  - `neighbor_mark` (function, line 502) `neighbor_mark(neighbor);`
  - `RET_GATHER` (function, line 518) `RET_GATHER(r, neighbor_remove(neighbor, link));`
  - `log_warning_errno` (function, line 564) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 567) `log_warning("rtnl: received unexpected message type %u when processing neighbor, ignoring.", type);`
  - `log_link_warning` (function, line 605) `log_link_warning(link, "rtnl: received neighbor message without family, ignoring.");`
  - `log_link_warning_errno` (function, line 617) `log_link_warning_errno(link, r, "rtnl: received neighbor message without valid address, ignoring: %m");`
  - `neighbor_enter_configured` (function, line 658) `neighbor_enter_configured(neighbor);`
  - `log_section_warning_errno` (function, line 670) `log_section_warning_errno( \ _neighbor ? _neighbor->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [Neighbor] section.", \ ##__VA_ARGS__);`
  - `log_neighbor_section` (macro, line 666) `#define log_neighbor_section(neighbor, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-neighbor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Neighbor` (struct, line 9)
  - `NeighborConfParserType` (enum, line 38)
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 21) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Neighbor, neighbor);`
  - `neighbor_get` (function, line 23) `int neighbor_get(Link *link, const Neighbor *in, Neighbor **ret);`
  - `neighbor_remove` (function, line 25) `int neighbor_remove(Neighbor *neighbor, Link *link);`
  - `network_drop_invalid_neighbors` (function, line 26) `int network_drop_invalid_neighbors(Network *network);`
  - `link_drop_static_neighbors` (function, line 28) `int link_drop_static_neighbors(Link *link);`
  - `link_drop_unmanaged_neighbors` (function, line 30) `int link_drop_unmanaged_neighbors(Link *link);`
  - `link_request_static_neighbors` (function, line 31) `int link_request_static_neighbors(Link *link);`
  - `manager_rtnl_process_neighbor` (function, line 33) `int manager_rtnl_process_neighbor(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 35) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(Neighbor, neighbor);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 44) `CONFIG_PARSER_PROTOTYPE(config_parse_neighbor_section);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`

## src/network/networkd-netlabel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlabel_handler` (function, line 11) `static int netlabel_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `netlabel_command` (function, line 29) `static int netlabel_command(uint16_t command, const char *label, const Address *address)`
  - `address_add_netlabel` (function, line 99) `void address_add_netlabel(const Address *address)`
  - `address_del_netlabel` (function, line 116) `void address_del_netlabel(const Address *address)`
  - `assert_se` (function, line 14) `assert_se(rtnl);`
  - `log_link_message_warning_errno` (function, line 21) `log_link_message_warning_errno(link, m, r, "NetLabel operation failed, ignoring");`
  - `log_link_debug` (function, line 24) `log_link_debug(link, "NetLabel operation successful");`
  - `assert` (function, line 33) `assert(command != NLBL_UNLABEL_C_UNSPEC && command < __NLBL_UNLABEL_C_MAX);`
  - `link_ref` (function, line 95) `link_ref(address->link);`
- Depends on: `src/basic/missing-network.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-netlabel.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-netlabel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `address_add_netlabel` (function, line 5) `void address_add_netlabel(const Address *address);`
  - `address_del_netlabel` (function, line 7) `void address_del_netlabel(const Address *address);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-address.c`, `src/network/networkd-netlabel.c`

## src/network/networkd-network-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_hw_addrs` (function, line 12) `static int property_get_hw_addrs(
                sd_bus *bus,
                const char *path,
...`
  - `SET_FOREACH` (function, line 35) `SET_FOREACH(p, s)`
  - `network_bus_path` (function, line 58) `static char *network_bus_path(Network *network)`
  - `network_node_enumerator` (function, line 72) `int network_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 82) `ORDERED_HASHMAP_FOREACH(network, m->networks)`
  - `network_object_find` (function, line 99) `int network_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
  - `assert` (function, line 25) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 41) `return sd_bus_message_close_container(reply);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/network/networkd-manager.h`, `src/network/networkd-network-bus.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/network/networkd-network-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `network_node_enumerator` (function, line 7) `int network_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `network_object_find` (function, line 9) `int network_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `network_object` (variable, line 5) `extern const BusObjectImplementation network_object;`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager-bus.c`, `src/network/networkd-network-bus.c`

## src/network/networkd-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_resolve_netdev_one` (function, line 51) `static int network_resolve_netdev_one(Network *network, const char *name, NetDevKind kind, NetDev...`
  - `network_resolve_stacked_netdevs` (function, line 100) `static int network_resolve_stacked_netdevs(Network *network)`
  - `HASHMAP_FOREACH_KEY` (function, line 106) `HASHMAP_FOREACH_KEY(kind, name, network->stacked_netdev_names)`
  - `network_verify` (function, line 125) `int network_verify(Network *network)`
  - `HASHMAP_FOREACH` (function, line 205) `HASHMAP_FOREACH(netdev, network->stacked_netdevs)`
  - `network_load_one` (function, line 322) `int network_load_one(Manager *manager, OrderedHashmap **networks, const char *filename)`
  - `network_load` (function, line 617) `int network_load(Manager *manager, OrderedHashmap **ret)`
  - `network_netdev_equal` (function, line 636) `static bool network_netdev_equal(Network *a, Network *b)`
  - `network_reload` (function, line 658) `int network_reload(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 669) `ORDERED_HASHMAP_FOREACH(n, new_networks)`
  - `manager_build_dhcp_pd_subnet_ids` (function, line 708) `int manager_build_dhcp_pd_subnet_ids(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 716) `ORDERED_HASHMAP_FOREACH(n, manager->networks)`
  - `network_free` (function, line 734) `static Network *network_free(Network *network)`
  - `network_get_by_name` (function, line 867) `int network_get_by_name(Manager *manager, const char *name, Network **ret)`
  - `network_has_static_ipv6_configurations` (function, line 883) `bool network_has_static_ipv6_configurations(Network *network)`
  - `config_parse_stacked_netdev` (function, line 927) `int config_parse_stacked_netdev(
                const char *unit,
                const char *fi...`
  - `config_parse_required_for_online` (function, line 984) `int config_parse_required_for_online(
                const char *unit,
                const cha...`
  - `config_parse_link_group` (function, line 1028) `int config_parse_link_group(
                const char *unit,
                const char *filena...`
  - `config_parse_ignore_carrier_loss` (function, line 1070) `int config_parse_ignore_carrier_loss(
                const char *unit,
                const cha...`
  - `config_parse_keep_configuration` (function, line 1114) `int config_parse_keep_configuration(
                const char *unit,
                const char...`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 41) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( network_hash_ops, char, string_hash_func, string_compare_func, Network, network_unref);`
  - `assert` (function, line 60) `assert(network);`
  - `TAKE_PTR` (function, line 119) `TAKE_PTR(netdev);`
  - `log_warning` (function, line 183) `log_warning("%s: Cannot enable LinkLocalAddressing= when Bond= is specified, disabling LinkLocalAddressing=.", network->filename);`
  - `network_adjust_ipv6_proxy_ndp` (function, line 231) `network_adjust_ipv6_proxy_ndp(network);`
  - `network_adjust_ndisc` (function, line 233) `network_adjust_ndisc(network);`
  - `network_adjust_dhcp` (function, line 234) `network_adjust_dhcp(network);`
  - `network_adjust_radv` (function, line 235) `network_adjust_radv(network);`
  - `network_adjust_bridge_vlan` (function, line 236) `network_adjust_bridge_vlan(network);`
  - `log_debug` (function, line 284) `log_debug("%s: Setting RequiredForOnline=no because ActivationPolicy=%s.", network->filename, activation_policy_to_string(network->activation_policy));`
  - `network_drop_invalid_routes` (function, line 302) `network_drop_invalid_routes(network);`
  - `network_drop_invalid_bridge_fdb_entries` (function, line 306) `network_drop_invalid_bridge_fdb_entries(network);`
  - `network_drop_invalid_bridge_mdb_entries` (function, line 307) `network_drop_invalid_bridge_mdb_entries(network);`
  - `network_drop_invalid_address_labels` (function, line 311) `network_drop_invalid_address_labels(network);`
  - `network_drop_invalid_routing_policy_rules` (function, line 312) `network_drop_invalid_routing_policy_rules(network);`
  - `network_drop_invalid_qdisc` (function, line 313) `network_drop_invalid_qdisc(network);`
  - `network_drop_invalid_tclass` (function, line 314) `network_drop_invalid_tclass(network);`
  - `network_drop_invalid_static_leases` (function, line 318) `network_drop_invalid_static_leases(network);`
  - `STRV_MAKE_CONST` (function, line 523) `STRV_MAKE_CONST(filename), NETWORK_DIRS, dropin_dirname, /* root= */ NULL, /* root_fd= */ -EBADF, "Match\0" "Link\0" "SR-IOV\0" "Network\0" "Address\0" "Neighbor\0" "IPv6AddressLabel\0" "RoutingPolicy`
  - `log_syntax` (function, line 614) `log_syntax(/* unit= */ NULL, LOG_DEBUG, filename, /* config_line= */ 0, /* error= */ 0, "Successfully loaded.");`
  - `STRV_FOREACH` (function, line 629) `STRV_FOREACH(f, files) (void) network_load_one(manager, &networks, *f);`
  - `network_ref` (function, line 691) `network_ref(old);`
  - `network_unref` (function, line 693) `network_unref(n);`
  - `ordered_hashmap_free_and_replace` (function, line 695) `ordered_hashmap_free_and_replace(manager->networks, new_networks);`
  - `set_clear` (function, line 714) `set_clear(manager->dhcp_pd_subnet_ids);`
  - `free` (function, line 738) `free(network->name);`
  - `strv_free` (function, line 742) `strv_free(network->dropins);`
  - `hashmap_free` (function, line 743) `hashmap_free(network->stats_by_path);`
  - `net_match_clear` (function, line 746) `net_match_clear(&network->match);`
  - `condition_free_list` (function, line 747) `condition_free_list(network->conditions);`
  - `in_addr_full_free` (function, line 757) `in_addr_full_free(network->dns[i]);`
  - `ordered_set_free` (function, line 759) `ordered_set_free(network->search_domains);`
  - `set_free` (function, line 761) `set_free(network->dnssec_negative_trust_anchors);`
  - `ordered_hashmap_free` (function, line 773) `ordered_hashmap_free(network->dhcp_server_send_options);`
  - `nft_set_context_clear` (function, line 789) `nft_set_context_clear(&network->dhcp_nft_set_context);`
  - `netdev_unref` (function, line 833) `netdev_unref(network->bridge);`
  - `mfree` (function, line 862) `return mfree(network);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 865) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Network, network, network_free);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 1153) `DEFINE_CONFIG_PARSE_ENUM(config_parse_required_family_for_online, link_required_address_family, AddressFamily);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 1163) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(keep_configuration, KeepConfiguration, KEEP_CONFIGURATION_YES);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1174) `DEFINE_STRING_TABLE_LOOKUP(activation_policy, ActivationPolicy);`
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
  - `LIST_HEAD` (function, line 68) `LIST_HEAD(Condition, conditions);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 432) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Network, network);`
  - `network_load` (function, line 435) `int network_load(Manager *manager, OrderedHashmap **ret);`
  - `network_reload` (function, line 437) `int network_reload(Manager *manager);`
  - `network_load_one` (function, line 438) `int network_load_one(Manager *manager, OrderedHashmap **networks, const char *filename);`
  - `network_verify` (function, line 439) `int network_verify(Network *network);`
  - `manager_build_dhcp_pd_subnet_ids` (function, line 440) `int manager_build_dhcp_pd_subnet_ids(Manager *manager);`
  - `network_get_by_name` (function, line 442) `int network_get_by_name(Manager *manager, const char *name, Network **ret);`
  - `network_apply_anonymize_if_set` (function, line 444) `void network_apply_anonymize_if_set(Network *network);`
  - `network_has_static_ipv6_configurations` (function, line 445) `bool network_has_static_ipv6_configurations(Network *network);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 447) `CONFIG_PARSER_PROTOTYPE(config_parse_stacked_netdev);`
  - `network_network_gperf_lookup` (function, line 456) `const struct ConfigPerfItem* network_network_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 458) `DECLARE_STRING_TABLE_LOOKUP(keep_configuration, KeepConfiguration);`
- Depends on: `src/libsystemd/sd-network/network-util.h`, `src/network/netdev/bridge.h`, `src/network/netdev/ipoib.h`, `src/network/networkd-bridge-vlan.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-server.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-dns.h`, `src/network/networkd-forward.h`, `src/network/networkd-ipv6ll.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-radv.h`, `src/network/networkd-sysctl.h`, `src/network/networkd-wwan-bus.h`, `src/shared/firewall-util.h`, `src/shared/net-condition.h`, `src/shared/resolve-util.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-lldp-tx.h`
- Imported by: `src/network/netdev/ipoib.c`, `src/network/netdev/macvlan.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-manager.h`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/tc/qdisc.c`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`, `src/network/test-networkd-conf.c`

## src/network/networkd-nexthop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nexthop_detach_from_group_members` (function, line 28) `static void nexthop_detach_from_group_members(NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 35) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_attach_to_group_members` (function, line 44) `static void nexthop_attach_to_group_members(NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 53) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_detach_impl` (function, line 70) `static NextHop* nexthop_detach_impl(NextHop *nexthop)`
  - `nexthop_detach` (function, line 94) `static void nexthop_detach(NextHop *nexthop)`
  - `nexthop_free` (function, line 98) `static NextHop* nexthop_free(NextHop *nexthop)`
  - `nexthop_new` (function, line 130) `int nexthop_new(NextHop **ret)`
  - `nexthop_new_static` (function, line 147) `static int nexthop_new_static(Network *network, const char *filename, unsigned section_line, Next...`
  - `nexthop_hash_func` (function, line 184) `static void nexthop_hash_func(const NextHop *nexthop, struct siphash *state)`
  - `nexthop_compare_func` (function, line 191) `static int nexthop_compare_func(const NextHop *a, const NextHop *b)`
  - `nexthop_compare_full` (function, line 198) `static int nexthop_compare_full(const NextHop *a, const NextHop *b)`
  - `HASHMAP_FOREACH` (function, line 221) `HASHMAP_FOREACH(ga, a->group)`
  - `nexthop_dup` (function, line 251) `static int nexthop_dup(const NextHop *src, NextHop **ret)`
  - `HASHMAP_FOREACH` (function, line 272) `HASHMAP_FOREACH(nhg, src->group)`
  - `nexthop_bound_to_link` (function, line 290) `static bool nexthop_bound_to_link(const NextHop *nexthop)`
  - `nexthop_get_by_id` (function, line 295) `int nexthop_get_by_id(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_get` (function, line 312) `static int nexthop_get(Link *link, const NextHop *in, NextHop **ret)`
  - `HASHMAP_FOREACH` (function, line 329) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `nexthop_get_request_by_id` (function, line 348) `int nexthop_get_request_by_id(Manager *manager, uint32_t id, Request **ret)`
  - `nexthop_get_request` (function, line 372) `static int nexthop_get_request(Link *link, const NextHop *in, Request **ret)`
  - `ORDERED_SET_FOREACH` (function, line 389) `ORDERED_SET_FOREACH(req, link->manager->request_queue)`
  - `nexthop_add_new` (function, line 412) `static int nexthop_add_new(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_acquire_id` (function, line 439) `static int nexthop_acquire_id(Manager *manager, NextHop *nexthop)`
  - `nexthop_to_string` (function, line 467) `static int nexthop_to_string(const NextHop *nexthop, Manager *manager, char **ret)`
  - `log_nexthop_debug` (function, line 489) `void log_nexthop_debug(const NextHop *nexthop, const char *str, Manager *manager)`
  - `nexthop_forget_dependents` (function, line 508) `static void nexthop_forget_dependents(NextHop *nexthop, Manager *manager)`
  - `nexthop_forget` (function, line 532) `static void nexthop_forget(Manager *manager, NextHop *nexthop, const char *msg)`
  - `nexthop_remove_handler` (function, line 550) `static int nexthop_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `nexthop_remove` (function, line 572) `int nexthop_remove(NextHop *nexthop, Manager *manager)`
  - `nexthop_remove_and_cancel` (function, line 605) `int nexthop_remove_and_cancel(NextHop *nexthop, Manager *manager)`
  - `nexthop_configure` (function, line 632) `static int nexthop_configure(NextHop *nexthop, Link *link, Request *req)`
  - `nexthop_configure_handler_internal` (function, line 696) `int nexthop_configure_handler_internal(sd_netlink_message *m, Link *link, NextHop *nexthop)`
  - `static_nexthop_handler` (function, line 716) `static int static_nexthop_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `nexthop_is_ready` (function, line 734) `int nexthop_is_ready(Manager *manager, uint32_t id, NextHop **ret)`
  - `nexthop_is_ready_to_configure` (function, line 763) `static bool nexthop_is_ready_to_configure(Link *link, const NextHop *nexthop)`
  - `HASHMAP_FOREACH` (function, line 795) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_process_request` (function, line 803) `static int nexthop_process_request(Request *req, Link *link, NextHop *nexthop)`
  - `link_request_nexthop` (function, line 826) `int link_request_nexthop(
                Link *link,
                const NextHop *nexthop,
   ...`
  - `link_request_static_nexthops` (function, line 885) `int link_request_static_nexthops(Link *link, bool only_ipv4)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 894) `ORDERED_HASHMAP_FOREACH(nh, link->network->nexthops_by_section)`
  - `nexthop_can_update` (function, line 914) `static bool nexthop_can_update(const NextHop *assigned_nexthop, const NextHop *requested_nexthop)`
  - `link_drop_nexthops` (function, line 939) `int link_drop_nexthops(Link *link, bool only_static)`
  - `HASHMAP_FOREACH` (function, line 949) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 969) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 975) `ORDERED_HASHMAP_FOREACH(nexthop, other->network->nexthops_by_section)`
  - `HASHMAP_FOREACH` (function, line 991) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `link_forget_nexthops` (function, line 1000) `void link_forget_nexthops(Link *link)`
  - `HASHMAP_FOREACH` (function, line 1011) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 1021) `HASHMAP_FOREACH(nexthop, link->manager->nexthops_by_id)`
  - `HASHMAP_FOREACH` (function, line 1027) `HASHMAP_FOREACH(nhg, nexthop->group)`
  - `nexthop_update_group` (function, line 1041) `static int nexthop_update_group(NextHop *nexthop, sd_netlink_message *message)`
  - `manager_rtnl_process_nexthop` (function, line 1098) `int manager_rtnl_process_nexthop(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `log_nexthop_debug` (function, line 1143) `else
                        log_nexthop_debug(&(const NextHop)`
  - `log_nexthop_debug` (function, line 1156) `log_nexthop_debug(&(const NextHop)`
  - `nexthop_section_verify` (function, line 1240) `static int nexthop_section_verify(NextHop *nh)`
  - `network_drop_invalid_nexthops` (function, line 1293) `int network_drop_invalid_nexthops(Network *network)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1301) `ORDERED_HASHMAP_FOREACH(nh, network->nexthops_by_section)`
  - `manager_build_nexthop_ids` (function, line 1336) `int manager_build_nexthop_ids(Manager *manager)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1347) `ORDERED_HASHMAP_FOREACH(network, manager->networks)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1350) `ORDERED_HASHMAP_FOREACH(nh, network->nexthops_by_section)`
  - `config_parse_nexthop_family` (function, line 1363) `static int config_parse_nexthop_family(
                const char *unit,
                const c...`
  - `config_parse_nexthop_group` (function, line 1389) `static int config_parse_nexthop_group(
                const char *unit,
                const ch...`
  - `config_parse_nexthop_section` (function, line 1473) `int config_parse_nexthop_section(
                const char *unit,
                const char *f...`
  - `assert` (function, line 30) `assert(nexthop);`
  - `set_remove` (function, line 40) `set_remove(nh->nexthops, UINT32_TO_PTR(nexthop->id));`
  - `ordered_hashmap_remove` (function, line 77) `ordered_hashmap_remove(nexthop->network->nexthops_by_section, nexthop->section);`
  - `hashmap_remove` (function, line 86) `hashmap_remove(nexthop->manager->nexthops_by_id, UINT32_TO_PTR(nexthop->id));`
  - `nexthop_unref` (function, line 96) `nexthop_unref(nexthop_detach_impl(nexthop));`
  - `config_section_free` (function, line 104) `config_section_free(nexthop->section);`
  - `hashmap_free` (function, line 106) `hashmap_free(nexthop->group);`
  - `set_free` (function, line 107) `set_free(nexthop->nexthops);`
  - `mfree` (function, line 109) `return mfree(nexthop);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 112) `DEFINE_TRIVIAL_REF_UNREF_FUNC(NextHop, nexthop, nexthop_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 114) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( nexthop_hash_ops, void, trivial_hash_func, trivial_compare_func, NextHop, nexthop_detach);`
  - `siphash24_compress_typesafe` (function, line 188) `siphash24_compress_typesafe(nexthop->id, state);`
  - `CMP` (function, line 195) `return CMP(a->id, b->id);`
  - `TAKE_PTR` (function, line 435) `TAKE_PTR(nexthop);`
  - `log_link_debug` (function, line 504) `log_link_debug(link, "%s %s nexthop (%s): %s", str, strna(network_config_source_to_string(nexthop->source)), strna(state), strna(nexthop_str));`
  - `_cleanup_` (function, line 517) `_cleanup_(route_unrefp) Route *route = set_steal_first(nexthop->routes);`
  - `route_enter_removed` (function, line 524) `route_enter_removed(route);`
  - `log_route_debug` (function, line 526) `log_route_debug(route, "Forgetting silently removed", manager);`
  - `route_detach` (function, line 527) `route_detach(route);`
  - `nexthop_enter_removed` (function, line 544) `nexthop_enter_removed(nexthop);`
  - `log_message_full_errno` (function, line 562) `log_message_full_errno(m, (r == -ENOENT || !nexthop->manager) ? LOG_DEBUG : LOG_WARNING, r, "Could not drop nexthop, ignoring");`
  - `nexthop_enter_removing` (function, line 601) `nexthop_enter_removing(nexthop);`
  - `request_ref` (function, line 620) `request_ref(req);`
  - `request_detach` (function, line 622) `request_detach(req);`
  - `nexthop_cancel_requesting` (function, line 623) `nexthop_cancel_requesting(nexthop);`
  - `request_call_netlink_async` (function, line 693) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `log_link_message_warning_errno` (function, line 708) `log_link_message_warning_errno(link, m, r, "Failed to set %s nexthop (%s)", network_config_source_to_string(nexthop->source), strna(str));`
  - `link_enter_failed` (function, line 710) `link_enter_failed(link);`
  - `link_check_ready` (function, line 729) `link_check_ready(link);`
  - `gateway_is_ready` (function, line 786) `return gateway_is_ready(link, FLAGS_SET(nexthop->flags, RTNH_F_ONLINK), nexthop->family, &nexthop->gw.address);`
  - `nexthop_enter_configuring` (function, line 819) `nexthop_enter_configuring(nexthop);`
  - `nexthop_enter_requesting` (function, line 877) `nexthop_enter_requesting(tmp);`
  - `link_set_state` (function, line 909) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `nexthop_mark` (function, line 964) `nexthop_mark(nexthop);`
  - `nexthop_unmark` (function, line 986) `nexthop_unmark(existing);`
  - `RET_GATHER` (function, line 994) `RET_GATHER(r, nexthop_remove(nexthop, link->manager));`
  - `assert_se` (function, line 1030) `assert_se(hashmap_remove(nexthop->group, UINT32_TO_PTR(nhg->id)) == nhg);`
  - `free` (function, line 1032) `free(nhg);`
  - `log_debug` (function, line 1070) `log_debug("rtnl: received nexthop message with invalid ID in group, ignoring.");`
  - `log_debug_errno` (function, line 1087) `log_debug_errno(r, "Failed to store nexthop group, ignoring: %m");`
  - `hashmap_free_and_replace` (function, line 1093) `hashmap_free_and_replace(nexthop->group, h);`
  - `log_warning_errno` (function, line 1117) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 1120) `log_warning("rtnl: received unexpected message type %u when processing nexthop, ignoring.", type);`
  - `nexthop_enter_configured` (function, line 1222) `nexthop_enter_configured(nexthop);`
  - `log_section_warning_errno` (function, line 1234) `log_section_warning_errno( \ _nexthop ? _nexthop->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [NextHop] section.", \ ##__VA_ARGS__);`
  - `log_section_warning` (function, line 1284) `log_section_warning(nh->section, "Nexthop with Gateway= specified, but no static address configured. Enabling OnLink= option.");`
  - `log_syntax_parse_error` (function, line 1384) `else return log_syntax_parse_error(unit, filename, line, 0, lvalue, rvalue);`
  - `log_syntax` (function, line 1431) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse weight for nexthop group, ignoring assignment: %s:%s", word, sep);`
  - `log_nexthop_section` (macro, line 1230) `#define log_nexthop_section(nexthop, fmt, ...)`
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
  - `int` (function, line 10) `typedef int (*nexthop_netlink_handler_t)( sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, NextHop *nexthop);`
  - `log_nexthop_debug` (function, line 47) `void log_nexthop_debug(const NextHop *nexthop, const char *str, Manager *manager);`
  - `nexthop_new` (function, line 49) `int nexthop_new(NextHop **ret);`
  - `nexthop_ref` (function, line 51) `NextHop* nexthop_ref(NextHop *nexthop);`
  - `nexthop_unref` (function, line 52) `NextHop* nexthop_unref(NextHop *nexthop);`
  - `nexthop_remove` (function, line 54) `int nexthop_remove(NextHop *nexthop, Manager *manager);`
  - `nexthop_remove_and_cancel` (function, line 56) `int nexthop_remove_and_cancel(NextHop *nexthop, Manager *manager);`
  - `network_drop_invalid_nexthops` (function, line 57) `int network_drop_invalid_nexthops(Network *network);`
  - `link_drop_nexthops` (function, line 59) `int link_drop_nexthops(Link *link, bool only_static);`
  - `link_forget_nexthops` (function, line 67) `void link_forget_nexthops(Link *link);`
  - `nexthop_configure_handler_internal` (function, line 68) `int nexthop_configure_handler_internal(sd_netlink_message *m, Link *link, NextHop *nexthop);`
  - `link_request_nexthop` (function, line 70) `int link_request_nexthop( Link *link, const NextHop *nexthop, unsigned *message_counter, nexthop_netlink_handler_t netlink_handler);`
  - `link_request_static_nexthops` (function, line 75) `int link_request_static_nexthops(Link *link, bool only_ipv4);`
  - `nexthop_get_by_id` (function, line 76) `int nexthop_get_by_id(Manager *manager, uint32_t id, NextHop **ret);`
  - `nexthop_get_request_by_id` (function, line 78) `int nexthop_get_request_by_id(Manager *manager, uint32_t id, Request **ret);`
  - `nexthop_is_ready` (function, line 79) `int nexthop_is_ready(Manager *manager, uint32_t id, NextHop **ret);`
  - `manager_rtnl_process_nexthop` (function, line 80) `int manager_rtnl_process_nexthop(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `manager_build_nexthop_ids` (function, line 81) `int manager_build_nexthop_ids(Manager *manager);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 82) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(NextHop, nexthop);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 95) `CONFIG_PARSER_PROTOTYPE(config_parse_nexthop_section);`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`

## src/network/networkd-ntp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_use_ntp` (function, line 14) `bool link_get_use_ntp(Link *link, NetworkConfigSource proto)`
  - `config_parse_ntp` (function, line 47) `int config_parse_ntp(
                const char *unit,
                const char *filename,
   ...`
  - `assert` (function, line 17) `assert(link);`
  - `assert_not_reached` (function, line 32) `default: assert_not_reached();`
  - `log_syntax` (function, line 79) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to extract NTP server name, ignoring: %s", rvalue);`
  - `MAX_NTP_SERVERS` (macro, line 13) `#define MAX_NTP_SERVERS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/shared/dns-domain.h`

## src/network/networkd-ntp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_get_use_ntp` (function, line 5) `bool link_get_use_ntp(Link *link, NetworkConfigSource proto);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 7) `CONFIG_PARSER_PROTOTYPE(config_parse_ntp);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-ntp.c`, `src/network/networkd-state-file.c`

## src/network/networkd-queue.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `request_detach_impl` (function, line 16) `static Request* request_detach_impl(Request *req)`
  - `request_detach` (function, line 27) `void request_detach(Request *req)`
  - `request_free` (function, line 31) `static Request *request_free(Request *req)`
  - `request_destroy_callback` (function, line 52) `static void request_destroy_callback(Request *req)`
  - `request_hash_func` (function, line 59) `static void request_hash_func(const Request *req, struct siphash *state)`
  - `request_compare_func` (function, line 82) `static int request_compare_func(const struct Request *a, const struct Request *b)`
  - `request_new` (function, line 129) `static int request_new(
                Manager *manager,
                Link *link,
           ...`
  - `netdev_queue_request` (function, line 201) `int netdev_queue_request(
                NetDev *netdev,
                request_process_func_t ...`
  - `link_queue_request_full` (function, line 222) `int link_queue_request_full(
                Link *link,
                RequestType type,
      ...`
  - `manager_queue_request_full` (function, line 241) `int manager_queue_request_full(
                Manager *manager,
                RequestType typ...`
  - `link_requeue_request` (function, line 258) `int link_requeue_request(Link *link, Request *req, void *userdata, Request **ret)`
  - `manager_process_requests` (function, line 275) `int manager_process_requests(Manager *manager)`
  - `ORDERED_SET_FOREACH` (function, line 287) `ORDERED_SET_FOREACH(req, manager->request_queue)`
  - `request_netlink_handler` (function, line 327) `static int request_netlink_handler(sd_netlink *nl, sd_netlink_message *m, Request *req)`
  - `request_call_netlink_async` (function, line 345) `int request_call_netlink_async(sd_netlink *nl, sd_netlink_message *m, Request *req)`
  - `remove_request_free` (function, line 404) `static RemoveRequest* remove_request_free(RemoveRequest *req)`
  - `remove_request_add` (function, line 430) `int remove_request_add(
                Manager *manager,
                Link *link,
           ...`
  - `manager_process_remove_requests` (function, line 477) `int manager_process_remove_requests(Manager *manager)`
  - `assert` (function, line 18) `assert(req);`
  - `ordered_set_remove` (function, line 22) `ordered_set_remove(req->manager->request_queue, req);`
  - `request_unref` (function, line 29) `request_unref(request_detach_impl(req));`
  - `link_unref` (function, line 45) `link_unref(req->link);`
  - `mfree` (function, line 47) `return mfree(req);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 50) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Request, request, request_free);`
  - `siphash24_compress_typesafe` (function, line 63) `siphash24_compress_typesafe(req->type, state);`
  - `siphash24_compress_boolean` (function, line 70) `siphash24_compress_boolean(req->link, state);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 122) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( request_hash_ops, Request, request_hash_func, request_compare_func, request_detach);`
  - `TAKE_PTR` (function, line 197) `TAKE_PTR(req);`
  - `netdev_ref` (function, line 218) `netdev_ref(netdev);`
  - `_cleanup_` (function, line 300) `_unused_ _cleanup_(request_unrefp) Request *req_unref = request_ref(req);`
  - `link_enter_failed` (function, line 309) `link_enter_failed(link);`
  - `request_ref` (function, line 356) `request_ref(req);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 402) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(request_type, RequestType);`
  - `sd_netlink_unref` (function, line 416) `sd_netlink_unref(req->netlink);`
  - `sd_netlink_message_unref` (function, line 417) `sd_netlink_message_unref(req->message);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 421) `DEFINE_TRIVIAL_CLEANUP_FUNC(RemoveRequest*, remove_request_free);`
  - `log_link_warning_errno` (function, line 497) `log_link_warning_errno(link, r, "Failed to call netlink message: %m");`
  - `REPLY_CALLBACK_COUNT_THRESHOLD` (macro, line 14) `#define REPLY_CALLBACK_COUNT_THRESHOLD`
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
  - `link_queue_request` (function, line 121) `static inline int link_queue_request(
                Link *link,
                RequestType typ...`
  - `int` (function, line 6) `typedef int (*request_process_func_t)(Request *req, Link *link, void *userdata);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 85) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Request, request);`
  - `request_detach` (function, line 88) `void request_detach(Request *req);`
  - `netdev_queue_request` (function, line 90) `int netdev_queue_request( NetDev *netdev, request_process_func_t process, Request **ret);`
  - `link_queue_request_full` (function, line 95) `int link_queue_request_full( Link *link, RequestType type, void *userdata, mfree_func_t free_func, hash_func_t hash_func, compare_func_t compare_func, request_process_func_t process, unsigned *counter`
  - `manager_queue_request_full` (function, line 107) `int manager_queue_request_full( Manager *manager, RequestType type, void *userdata, mfree_func_t free_func, hash_func_t hash_func, compare_func_t compare_func, request_process_func_t process, unsigned`
  - `link_requeue_request` (function, line 119) `int link_requeue_request(Link *link, Request *req, void *userdata, Request **ret);`
  - `typeof` (function, line 134) `typeof(userdata) (*_f)(typeof(userdata)) = (free_func);`
  - `void` (function, line 135) `void (*_h)(const typeof(*userdata)*, struct siphash*) = (hash_func);`
  - `manager_process_requests` (function, line 149) `int manager_process_requests(Manager *manager);`
  - `request_call_netlink_async` (function, line 151) `int request_call_netlink_async(sd_netlink *nl, sd_netlink_message *m, Request *req);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 152) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(request_type, RequestType);`
  - `remove_request_add` (function, line 167) `int remove_request_add( Manager *manager, Link *link, void *userdata, /* This is unref()ed when the call failed. */ mfree_func_t unref_func, sd_netlink *netlink, sd_netlink_message *message, remove_re`
  - `_remove_request_add` (function, line 194) `_remove_request_add(_link->manager, _link, data, name, \ nl, m, handler);`
  - `link_queue_request_safe` (macro, line 131) `#define link_queue_request_safe(link, type, userdata, free_func, hash_func, compare_func, process, counter, netlink_handler, ret)`
  - `_remove_request_add` (macro, line 176) `#define _remove_request_add(manager, link, data, name, nl, m, handler)`
  - `link_remove_request_add` (macro, line 189) `#define link_remove_request_add(link, data, name, nl, m, handler)`
  - `manager_remove_request_add` (macro, line 197) `#define manager_remove_request_add(manager, data, name, nl, m, handler)`
- Depends on: `src/network/networkd-forward.h`, `src/shared/netif-sriov.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`

## src/network/networkd-radv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_radv_enabled` (function, line 30) `bool link_radv_enabled(Link *link)`
  - `prefix_free` (function, line 42) `static Prefix* prefix_free(Prefix *prefix)`
  - `prefix_new_static` (function, line 64) `static int prefix_new_static(Network *network, const char *filename, unsigned section_line, Prefi...`
  - `route_prefix_free` (function, line 107) `static RoutePrefix* route_prefix_free(RoutePrefix *prefix)`
  - `route_prefix_new_static` (function, line 128) `static int route_prefix_new_static(Network *network, const char *filename, unsigned section_line,...`
  - `prefix64_free` (function, line 168) `static Prefix64* prefix64_free(Prefix64 *prefix)`
  - `prefix64_new_static` (function, line 189) `static int prefix64_new_static(Network *network, const char *filename, unsigned section_line, Pre...`
  - `link_request_radv_addresses` (function, line 229) `int link_request_radv_addresses(Link *link)`
  - `HASHMAP_FOREACH` (function, line 238) `HASHMAP_FOREACH(p, link->network->prefixes_by_section)`
  - `HASHMAP_FOREACH_KEY` (function, line 254) `HASHMAP_FOREACH_KEY(token, a, tokens_by_address)`
  - `link_reconfigure_radv_address` (function, line 276) `int link_reconfigure_radv_address(Address *address, Link *link)`
  - `network_get_ipv6_dns` (function, line 299) `static int network_get_ipv6_dns(Network *network, struct in6_addr **ret_addresses, size_t *ret_size)`
  - `radv_set_dns` (function, line 332) `static int radv_set_dns(Link *link, Link *uplink)`
  - `radv_set_domains` (function, line 383) `static int radv_set_domains(Link *link, Link *uplink)`
  - `radv_find_uplink` (function, line 421) `static int radv_find_uplink(Link *link, Link **ret)`
  - `radv_configure` (function, line 447) `static int radv_configure(Link *link)`
  - `HASHMAP_FOREACH` (function, line 505) `HASHMAP_FOREACH(p, link->network->prefixes_by_section)`
  - `HASHMAP_FOREACH` (function, line 520) `HASHMAP_FOREACH(q, link->network->route_prefixes_by_section)`
  - `HASHMAP_FOREACH` (function, line 533) `HASHMAP_FOREACH(n, link->network->pref64_prefixes_by_section)`
  - `radv_update_mac` (function, line 566) `int radv_update_mac(Link *link)`
  - `radv_is_ready_to_configure` (function, line 578) `static int radv_is_ready_to_configure(Link *link)`
  - `radv_process_request` (function, line 623) `static int radv_process_request(Request *req, Link *link, void *userdata)`
  - `link_request_radv` (function, line 647) `int link_request_radv(Link *link)`
  - `link_drop_radv_config` (function, line 666) `int link_drop_radv_config(Link *link, Network *network)`
  - `radv_start` (function, line 682) `int radv_start(Link *link)`
  - `radv_add_prefix` (function, line 714) `int radv_add_prefix(
                Link *link,
                const struct in6_addr *prefix,
 ...`
  - `prefix_section_verify` (function, line 753) `static int prefix_section_verify(Prefix *p)`
  - `route_prefix_section_verify` (function, line 794) `static int route_prefix_section_verify(RoutePrefix *p)`
  - `network_adjust_radv` (function, line 807) `void network_adjust_radv(Network *network)`
  - `config_parse_prefix` (function, line 866) `int config_parse_prefix(
                const char *unit,
                const char *filename,
...`
  - `config_parse_prefix_boolean` (function, line 906) `int config_parse_prefix_boolean(
                const char *unit,
                const char *fi...`
  - `config_parse_prefix_lifetime` (function, line 949) `int config_parse_prefix_lifetime(
                const char *unit,
                const char *f...`
  - `config_parse_prefix_metric` (function, line 999) `int config_parse_prefix_metric(
                const char *unit,
                const char *fil...`
  - `config_parse_prefix_token` (function, line 1036) `int config_parse_prefix_token(
                const char *unit,
                const char *file...`
  - `config_parse_route_prefix` (function, line 1070) `int config_parse_route_prefix(
                const char *unit,
                const char *file...`
  - `config_parse_route_prefix_lifetime` (function, line 1110) `int config_parse_route_prefix_lifetime(
                const char *unit,
                const c...`
  - `config_parse_route_prefix_preference` (function, line 1155) `int config_parse_route_prefix_preference(
                const char *unit,
                const...`
  - `config_parse_pref64_prefix` (function, line 1186) `int config_parse_pref64_prefix(
                const char *unit,
                const char *fil...`
  - `config_parse_pref64_prefix_lifetime` (function, line 1234) `int config_parse_pref64_prefix_lifetime(
                const char *unit,
                const ...`
  - `config_parse_radv_dns` (function, line 1279) `int config_parse_radv_dns(
                const char *unit,
                const char *filename...`
  - `config_parse_radv_search_domains` (function, line 1343) `int config_parse_radv_search_domains(
                const char *unit,
                const cha...`
  - `config_parse_router_prefix_delegation` (function, line 1412) `int config_parse_router_prefix_delegation(
                const char *unit,
                cons...`
  - `config_parse_router_lifetime` (function, line 1457) `int config_parse_router_lifetime(
                const char *unit,
                const char *f...`
  - `config_parse_router_uint32_msec_usec` (function, line 1508) `int config_parse_router_uint32_msec_usec(
                const char *unit,
                const...`
  - `config_parse_router_preference` (function, line 1551) `int config_parse_router_preference(
                const char *unit,
                const char ...`
  - `config_parse_router_home_agent_lifetime` (function, line 1577) `int config_parse_router_home_agent_lifetime(
                const char *unit,
                co...`
  - `assert` (function, line 32) `assert(link);`
  - `hashmap_remove` (function, line 49) `hashmap_remove(prefix->network->prefixes_by_section, prefix->section);`
  - `config_section_free` (function, line 51) `config_section_free(prefix->section);`
  - `set_free` (function, line 53) `set_free(prefix->tokens);`
  - `mfree` (function, line 54) `return mfree(prefix);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 57) `DEFINE_SECTION_CLEANUP_FUNCTIONS(Prefix, prefix_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 59) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( prefix_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, Prefix, prefix_free);`
  - `link_set_state` (function, line 294) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `sd_radv_add_rdnss` (function, line 374) `set_dns: return sd_radv_add_rdnss( link->radv, n_dns, dns, link->network->router_dns_lifetime_usec, /* valid_until= */ USEC_INFINITY);`
  - `sd_radv_add_dnssl` (function, line 414) `return sd_radv_add_dnssl( link->radv, s, link->network->router_dns_lifetime_usec, /* valid_until= */ USEC_INFINITY);`
  - `sd_radv_set_mac` (function, line 575) `return sd_radv_set_mac(link->radv, &link->hw_addr.ether);`
  - `log_link_debug` (function, line 642) `log_link_debug(link, "IPv6 Router Advertisement engine is configured%s.", link_has_carrier(link) ? " and started" : "");`
  - `sd_radv_start` (function, line 712) `return sd_radv_start(link->radv);`
  - `log_info` (function, line 774) `log_info("%s:%u: Unusual prefix length %u (> 64) is specified in [IPv6Prefix] section from line %s%s.", p->section->filename, p->section->line, p->prefix.prefixlen, p->assign ? ", refusing to assign a`
  - `log_syntax` (function, line 895) `log_syntax(unit, LOG_WARNING, filename, line, r, "Prefix is invalid, ignoring assignment: %s", rvalue);`
  - `TAKE_PTR` (function, line 902) `TAKE_PTR(p);`
  - `assert_not_reached` (function, line 993) `else assert_not_reached();`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 1407) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN( radv_prefix_delegation, RADVPrefixDelegation, RADV_PREFIX_DELEGATION_BOTH);`
  - `log_syntax_parse_error` (function, line 1572) `else return log_syntax_parse_error(unit, filename, line, 0, lvalue, rvalue);`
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
  - `network_adjust_radv` (function, line 44) `void network_adjust_radv(Network *network);`
  - `link_request_radv_addresses` (function, line 46) `int link_request_radv_addresses(Link *link);`
  - `link_reconfigure_radv_address` (function, line 48) `int link_reconfigure_radv_address(Address *address, Link *link);`
  - `link_radv_enabled` (function, line 49) `bool link_radv_enabled(Link *link);`
  - `radv_start` (function, line 51) `int radv_start(Link *link);`
  - `radv_update_mac` (function, line 52) `int radv_update_mac(Link *link);`
  - `radv_add_prefix` (function, line 53) `int radv_add_prefix(Link *link, const struct in6_addr *prefix, uint8_t prefix_len, usec_t lifetime_preferred_usec, usec_t lifetime_valid_usec);`
  - `link_request_radv` (function, line 55) `int link_request_radv(Link *link);`
  - `link_drop_radv_config` (function, line 57) `int link_drop_radv_config(Link *link, Network *network);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 58) `DECLARE_STRING_TABLE_LOOKUP(radv_prefix_delegation, RADVPrefixDelegation);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 60) `CONFIG_PARSER_PROTOTYPE(config_parse_router_prefix_delegation);`
- Depends on: `src/libsystemd-network/ndisc-option.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-link.c`, `src/network/networkd-network.c`, `src/network/networkd-network.h`, `src/network/networkd-radv.c`, `src/network/test-network-tables.c`

## src/network/networkd-resolve-hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_make_domain_array` (function, line 23) `static int manager_make_domain_array(Manager *m, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 32) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `SET_FOREACH` (function, line 43) `SET_FOREACH(s, domains)`
  - `manager_notify_hook_filters` (function, line 55) `int manager_notify_hook_filters(Manager *m)`
  - `vl_method_query_filter` (function, line 77) `static int vl_method_query_filter(
                sd_varlink *link,
                sd_json_vari...`
  - `vl_method_resolve_record` (function, line 114) `static int vl_method_resolve_record(
                sd_varlink *link,
                sd_json_va...`
  - `DNS_QUESTION_FOREACH` (function, line 137) `DNS_QUESTION_FOREACH(key, p.question)`
  - `HASHMAP_FOREACH` (function, line 141) `HASHMAP_FOREACH(l, m->links_by_index)`
  - `on_resolve_hook_disconnect` (function, line 200) `static void on_resolve_hook_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_varlink_init_resolve_hook` (function, line 207) `int manager_varlink_init_resolve_hook(Manager *m, int fd)`
  - `assert` (function, line 26) `assert(m);`
  - `sd_varlink_ref` (function, line 104) `sd_varlink_ref(link);`
  - `sd_varlink_reply` (function, line 187) `return sd_varlink_reply(link, /* parameters= */ NULL);`
  - `sd_varlink_replybo` (function, line 194) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_INTEGER("rcode", DNS_RCODE_SUCCESS), SD_JSON_BUILD_PAIR_VARIANT("answer", ja));`
  - `log_debug` (function, line 219) `log_debug("systemd-networkd-resolve-hook.socket seems to be disabled, not installing varlink server.");`
  - `log_warning_errno` (function, line 248) `log_warning_errno(r, "Failed to bind to systemd-resolved hook varlink socket, ignoring: %m");`
  - `TAKE_FD` (function, line 255) `TAKE_FD(fd_close);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/set.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-resolve-hook.h`, `src/shared/dns-answer.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/shared/dns-question.h`, `src/shared/dns-rr.h`, `src/shared/resolve-hook-util.h`, `src/shared/varlink-io.systemd.Resolve.Hook.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-resolve-hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_notify_hook_filters` (function, line 5) `int manager_notify_hook_filters(Manager *m);`
  - `manager_varlink_init_resolve_hook` (function, line 7) `int manager_varlink_init_resolve_hook(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-server.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-resolve-hook.c`

## src/network/networkd-route-metric.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_metric_done` (function, line 14) `void route_metric_done(RouteMetric *metric)`
  - `route_metric_copy` (function, line 22) `int route_metric_copy(const RouteMetric *src, RouteMetric *dest)`
  - `route_metric_hash_func` (function, line 49) `void route_metric_hash_func(const RouteMetric *metric, struct siphash *state)`
  - `route_metric_compare_func` (function, line 57) `int route_metric_compare_func(const RouteMetric *a, const RouteMetric *b)`
  - `route_metric_can_update` (function, line 70) `bool route_metric_can_update(const RouteMetric *a, const RouteMetric *b, bool expiration_by_kernel)`
  - `route_metric_set_full` (function, line 88) `int route_metric_set_full(RouteMetric *metric, uint16_t attr, uint32_t value, bool force)`
  - `route_metric_unset` (function, line 127) `static void route_metric_unset(RouteMetric *metric, uint16_t attr)`
  - `route_metric_get` (function, line 136) `uint32_t route_metric_get(const RouteMetric *metric, uint16_t attr)`
  - `route_metric_set_netlink_message` (function, line 145) `int route_metric_set_netlink_message(const RouteMetric *metric, sd_netlink_message *m)`
  - `route_metric_read_netlink_message` (function, line 183) `int route_metric_read_netlink_message(RouteMetric *metric, sd_netlink_message *m)`
  - `config_parse_route_metric_advmss` (function, line 220) `static int config_parse_route_metric_advmss(
                const char *unit,
                co...`
  - `config_parse_route_metric_hop_limit` (function, line 252) `static int config_parse_route_metric_hop_limit(
                const char *unit,
               ...`
  - `config_parse_tcp_window` (function, line 283) `int config_parse_tcp_window(
                const char *unit,
                const char *filena...`
  - `config_parse_route_metric_tcp_rto` (function, line 314) `static int config_parse_route_metric_tcp_rto(
                const char *unit,
                c...`
  - `config_parse_route_metric_boolean` (function, line 347) `static int config_parse_route_metric_boolean(
                const char *unit,
                c...`
  - `config_parse_route_metric` (function, line 372) `int config_parse_route_metric(
                const char *unit,
                const char *file...`
  - `assert` (function, line 16) `assert(metric);`
  - `free` (function, line 17) `free(metric->metrics);`
  - `strdup_to` (function, line 46) `return strdup_to(&dest->tcp_congestion_control_algo, src->tcp_congestion_control_algo);`
  - `siphash24_compress_typesafe` (function, line 52) `siphash24_compress_typesafe(metric->n_metrics, state);`
  - `siphash24_compress_safe` (function, line 54) `siphash24_compress_safe(metric->metrics, sizeof(uint32_t) * metric->n_metrics, state);`
  - `siphash24_compress_string` (function, line 55) `siphash24_compress_string(metric->tcp_congestion_control_algo, state);`
  - `strcmp_ptr` (function, line 67) `return strcmp_ptr(a->tcp_congestion_control_algo, b->tcp_congestion_control_algo);`
  - `streq_ptr` (function, line 85) `return streq_ptr(a->tcp_congestion_control_algo, b->tcp_congestion_control_algo);`
  - `assert_se` (function, line 133) `assert_se(route_metric_set_full(metric, attr, 0, /* force= */ false) >= 0);`
  - `free_and_replace` (function, line 205) `free_and_replace(metric->tcp_congestion_control_algo, p);`
  - `log_syntax` (function, line 244) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Invalid %s=, ignoring assignment: %s", lvalue, rvalue);`
  - `TAKE_PTR` (function, line 401) `TAKE_PTR(route);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-route-metric.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-route-metric.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteMetric` (struct, line 6)
  - `n_metrics` (type_alias, line 5) `typedef struct RouteMetric { size_t n_metrics;`
  - `route_metric_set` (function, line 26) `static inline int route_metric_set(RouteMetric *metric, uint16_t attr, uint32_t value)`
  - `route_metric_done` (function, line 17) `void route_metric_done(RouteMetric *metric);`
  - `route_metric_copy` (function, line 19) `int route_metric_copy(const RouteMetric *src, RouteMetric *dest);`
  - `route_metric_hash_func` (function, line 20) `void route_metric_hash_func(const RouteMetric *metric, struct siphash *state);`
  - `route_metric_compare_func` (function, line 22) `int route_metric_compare_func(const RouteMetric *a, const RouteMetric *b);`
  - `route_metric_can_update` (function, line 23) `bool route_metric_can_update(const RouteMetric *a, const RouteMetric *b, bool expiration_by_kernel);`
  - `route_metric_set_full` (function, line 24) `int route_metric_set_full(RouteMetric *metric, uint16_t attr, uint32_t value, bool force);`
  - `route_metric_get` (function, line 29) `uint32_t route_metric_get(const RouteMetric *metric, uint16_t attr);`
  - `route_metric_set_netlink_message` (function, line 30) `int route_metric_set_netlink_message(const RouteMetric *metric, sd_netlink_message *m);`
  - `route_metric_read_netlink_message` (function, line 32) `int route_metric_read_netlink_message(RouteMetric *metric, sd_netlink_message *message);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 33) `CONFIG_PARSER_PROTOTYPE(config_parse_route_metric);`
  - `ROUTE_METRIC_NULL` (macro, line 15) `#define ROUTE_METRIC_NULL`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-route-metric.c`, `src/network/networkd-route.h`

## src/network/networkd-route-nexthop.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_detach_from_nexthop` (function, line 25) `void route_detach_from_nexthop(Route *route)`
  - `route_attach_to_nexthop` (function, line 40) `void route_attach_to_nexthop(Route *route)`
  - `route_nexthop_done` (function, line 67) `static void route_nexthop_done(RouteNextHop *nh)`
  - `route_nexthop_free` (function, line 73) `RouteNextHop* route_nexthop_free(RouteNextHop *nh)`
  - `route_nexthops_done` (function, line 82) `void route_nexthops_done(Route *route)`
  - `route_nexthop_hash_func_full` (function, line 89) `static void route_nexthop_hash_func_full(const RouteNextHop *nh, struct siphash *state, bool with...`
  - `route_nexthop_compare_func_full` (function, line 109) `static int route_nexthop_compare_func_full(const RouteNextHop *a, const RouteNextHop *b, bool wit...`
  - `route_nexthop_hash_func` (function, line 146) `static void route_nexthop_hash_func(const RouteNextHop *nh, struct siphash *state)`
  - `route_nexthop_compare_func` (function, line 150) `static int route_nexthop_compare_func(const RouteNextHop *a, const RouteNextHop *b)`
  - `route_n_nexthops` (function, line 161) `static size_t route_n_nexthops(const Route *route)`
  - `route_nexthops_hash_func` (function, line 171) `void route_nexthops_hash_func(const Route *route, struct siphash *state)`
  - `route_nexthops_compare_func` (function, line 193) `int route_nexthops_compare_func(const Route *a, const Route *b)`
  - `ORDERED_SET_FOREACH` (function, line 215) `ORDERED_SET_FOREACH(nh, a->nexthops)`
  - `route_nexthop_copy` (function, line 223) `static int route_nexthop_copy(const RouteNextHop *src, RouteNextHop *dest)`
  - `route_nexthop_dup` (function, line 235) `static int route_nexthop_dup(const RouteNextHop *src, RouteNextHop **ret)`
  - `route_nexthops_copy` (function, line 254) `int route_nexthops_copy(const Route *src, const RouteNextHop *nh, Route *dest)`
  - `ORDERED_SET_FOREACH` (function, line 269) `ORDERED_SET_FOREACH(nh, src->nexthops)`
  - `multipath_routes_needs_adjust` (function, line 287) `static bool multipath_routes_needs_adjust(const Route *route)`
  - `route_nexthops_needs_adjust` (function, line 298) `bool route_nexthops_needs_adjust(const Route *route)`
  - `route_nexthop_set_ifindex` (function, line 315) `static bool route_nexthop_set_ifindex(RouteNextHop *nh, Link *link)`
  - `route_adjust_nexthops` (function, line 334) `int route_adjust_nexthops(Route *route, Link *link)`
  - `route_nexthop_get_link` (function, line 398) `int route_nexthop_get_link(Manager *manager, const RouteNextHop *nh, Link **ret)`
  - `route_nexthop_is_ready_to_configure` (function, line 410) `static bool route_nexthop_is_ready_to_configure(const RouteNextHop *nh, Manager *manager, bool on...`
  - `route_nexthops_is_ready_to_configure` (function, line 430) `int route_nexthops_is_ready_to_configure(const Route *route, Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 444) `HASHMAP_FOREACH(nhg, nh->group)`
  - `route_nexthops_to_string` (function, line 467) `int route_nexthops_to_string(const Route *route, char **ret)`
  - `ORDERED_SET_FOREACH` (function, line 513) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `append_nexthop_one` (function, line 533) `static int append_nexthop_one(const Route *route, const RouteNextHop *nh, struct rtattr **rta, si...`
  - `netlink_message_append_multipath_route` (function, line 594) `static int netlink_message_append_multipath_route(const Route *route, sd_netlink_message *message)`
  - `ORDERED_SET_FOREACH` (function, line 620) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `route_nexthops_set_netlink_message` (function, line 634) `int route_nexthops_set_netlink_message(const Route *route, sd_netlink_message *message)`
  - `route_parse_nexthops` (function, line 673) `static int route_parse_nexthops(Route *route, const struct rtnexthop *rtnh, size_t size)`
  - `route_nexthops_read_netlink_message` (function, line 759) `int route_nexthops_read_netlink_message(Route *route, sd_netlink_message *message)`
  - `route_section_verify_nexthops` (function, line 832) `int route_section_verify_nexthops(Route *route)`
  - `config_parse_gateway` (function, line 943) `int config_parse_gateway(
                const char *unit,
                const char *filename,...`
  - `config_parse_route_nexthop` (function, line 998) `int config_parse_route_nexthop(
                const char *unit,
                const char *fil...`
  - `config_parse_multipath_route` (function, line 1030) `int config_parse_multipath_route(
                const char *unit,
                const char *f...`
  - `assert` (function, line 28) `assert(route);`
  - `route_unref` (function, line 37) `route_unref(set_remove(nh->routes, route));`
  - `route_ref` (function, line 64) `route_ref(route);`
  - `free` (function, line 70) `free(nh->ifname);`
  - `mfree` (function, line 79) `return mfree(nh);`
  - `ordered_set_free` (function, line 87) `ordered_set_free(route->nexthops);`
  - `siphash24_compress_typesafe` (function, line 95) `siphash24_compress_typesafe(nh->family, state);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 154) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( route_nexthop_hash_ops, RouteNextHop, route_nexthop_hash_func, route_nexthop_compare_func, route_nexthop_free);`
  - `ordered_set_size` (function, line 168) `return ordered_set_size(route->nexthops);`
  - `CMP` (function, line 207) `case 0: return CMP(a->nexthop_id, b->nexthop_id);`
  - `strdup_to` (function, line 232) `return strdup_to(&dest->ifname, src->ifindex > 0 ? NULL : src->ifname);`
  - `TAKE_PTR` (function, line 281) `TAKE_PTR(nh_dup);`
  - `gateway_is_ready` (function, line 427) `return gateway_is_ready(link, onlink, nh->family, &nh->gw);`
  - `assert_not_reached` (function, line 585) `assert_not_reached();`
  - `sd_netlink_message_append_data` (function, line 631) `return sd_netlink_message_append_data(message, RTA_MULTIPATH, RTA_DATA(rta), RTA_PAYLOAD(rta));`
  - `sd_netlink_message_append_u32` (function, line 668) `return sd_netlink_message_append_u32(message, RTA_OIF, route->nexthop.ifindex);`
  - `memcpy` (function, line 718) `memcpy(&nh->gw, RTA_DATA(attr), FAMILY_ADDRESS_SIZE(nh->family));`
  - `log_section_warning_errno` (function, line 826) `log_section_warning_errno( \ _route ? _route->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [Route] section.", \ ##__VA_ARGS__);`
  - `log_section_warning` (function, line 843) `case AF_UNSPEC: log_section_warning(route->section, "Deprecated value \"_dhcp\" is specified for Gateway=. " "Please use \"_dhcp4\" or \"_ipv6ra\" instead. Assuming \"_dhcp4\".");`
  - `log_route_section` (function, line 859) `default: return log_route_section(route, "Invalid route family.");`
  - `_cleanup_` (function, line 932) `_cleanup_(route_nexthop_freep) RouteNextHop *nh = ordered_set_steal_first(route->nexthops);`
  - `log_syntax` (function, line 1023) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Invalid nexthop ID, ignoring assignment: %s", rvalue);`
  - `log_route_section` (macro, line 822) `#define log_route_section(route, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-route-nexthop.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteNextHop` (struct, line 7)
  - `family` (type_alias, line 6) `typedef struct RouteNextHop { int family;`
  - `route_detach_from_nexthop` (function, line 17) `void route_detach_from_nexthop(Route *route);`
  - `route_attach_to_nexthop` (function, line 19) `void route_attach_to_nexthop(Route *route);`
  - `route_nexthop_free` (function, line 20) `RouteNextHop* route_nexthop_free(RouteNextHop *nh);`
  - `route_nexthops_done` (function, line 23) `void route_nexthops_done(Route *route);`
  - `route_nexthops_hash_func` (function, line 25) `void route_nexthops_hash_func(const Route *route, struct siphash *state);`
  - `route_nexthops_compare_func` (function, line 27) `int route_nexthops_compare_func(const Route *a, const Route *b);`
  - `route_nexthops_copy` (function, line 28) `int route_nexthops_copy(const Route *src, const RouteNextHop *nh, Route *dest);`
  - `route_nexthops_needs_adjust` (function, line 30) `bool route_nexthops_needs_adjust(const Route *route);`
  - `route_adjust_nexthops` (function, line 31) `int route_adjust_nexthops(Route *route, Link *link);`
  - `route_nexthop_get_link` (function, line 32) `int route_nexthop_get_link(Manager *manager, const RouteNextHop *nh, Link **ret);`
  - `route_nexthops_is_ready_to_configure` (function, line 34) `int route_nexthops_is_ready_to_configure(const Route *route, Manager *manager);`
  - `route_nexthops_to_string` (function, line 35) `int route_nexthops_to_string(const Route *route, char **ret);`
  - `route_nexthops_set_netlink_message` (function, line 37) `int route_nexthops_set_netlink_message(const Route *route, sd_netlink_message *message);`
  - `route_nexthops_read_netlink_message` (function, line 39) `int route_nexthops_read_netlink_message(Route *route, sd_netlink_message *message);`
  - `route_section_verify_nexthops` (function, line 40) `int route_section_verify_nexthops(Route *route);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 42) `CONFIG_PARSER_PROTOTYPE(config_parse_gateway);`
  - `ROUTE_NEXTHOP_NULL` (macro, line 15) `#define ROUTE_NEXTHOP_NULL`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.h`, `src/network/test-networkd-conf.c`

## src/network/networkd-route-util.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `routes_max` (function, line 22) `unsigned routes_max(void)`
  - `route_type_is_reject` (function, line 46) `bool route_type_is_reject(uint8_t type)`
  - `route_is_reject` (function, line 50) `bool route_is_reject(const Route *route)`
  - `route_lifetime_is_valid` (function, line 54) `static bool route_lifetime_is_valid(const Route *route)`
  - `link_find_default_gateway` (function, line 62) `bool link_find_default_gateway(Link *link, int family, Route **gw)`
  - `SET_FOREACH` (function, line 69) `SET_FOREACH(route, link->manager->routes)`
  - `manager_find_uplink` (function, line 108) `int manager_find_uplink(Manager *m, int family, Link *exclude, Link **ret)`
  - `HASHMAP_FOREACH` (function, line 118) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `gateway_is_ready` (function, line 134) `bool gateway_is_ready(Link *link, bool onlink, int family, const union in_addr_union *gw)`
  - `SET_FOREACH` (function, line 156) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 177) `SET_FOREACH(a, link->addresses)`
  - `link_address_is_reachable_internal` (function, line 192) `static int link_address_is_reachable_internal(
                Link *link,
                int fa...`
  - `SET_FOREACH` (function, line 206) `SET_FOREACH(route, link->manager->routes)`
  - `link_address_is_reachable` (function, line 246) `int link_address_is_reachable(
                Link *link,
                int family,
          ...`
  - `manager_address_is_reachable` (function, line 287) `int manager_address_is_reachable(
                Manager *manager,
                int family,
 ...`
  - `HASHMAP_FOREACH` (function, line 301) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `route_flags_to_string_alloc` (function, line 400) `int route_flags_to_string_alloc(uint32_t flags, char **ret)`
  - `manager_get_route_table_from_string` (function, line 431) `int manager_get_route_table_from_string(const Manager *m, const char *s, uint32_t *ret)`
  - `manager_get_route_table_to_string` (function, line 462) `int manager_get_route_table_to_string(const Manager *m, uint32_t table, bool append_num, char **ret)`
  - `config_parse_route_table_names` (function, line 492) `int config_parse_route_table_names(
                const char *unit,
                const char ...`
  - `MAX` (function, line 43) `MAX(ROUTES_DEFAULT_MAX_PER_FAMILY, val6);`
  - `IN_SET` (function, line 48) `return IN_SET(type, RTN_UNREACHABLE, RTN_PROHIBIT, RTN_BLACKHOLE, RTN_THROW);`
  - `assert` (function, line 56) `assert(route);`
  - `link_get_by_index` (function, line 131) `return link_get_by_index(m, gw->nexthop.ifindex, ret);`
  - `assert_cc` (function, line 354) `assert_cc(__RTN_MAX <= UCHAR_MAX);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_FALLBACK` (function, line 365) `DEFINE_STRING_TABLE_LOOKUP_WITH_FALLBACK(route_scope, int, UINT8_MAX);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 429) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(route_table, int);`
  - `log_syntax` (function, line 527) `log_syntax(unit, LOG_WARNING, filename, line, r, "Invalid RouteTable=, ignoring assignment: %s", rvalue);`
  - `hashmap_remove` (function, line 597) `hashmap_remove(m->route_table_numbers_by_name, name);`
  - `TAKE_PTR` (function, line 610) `TAKE_PTR(name);`
  - `ROUTES_DEFAULT_MAX_PER_FAMILY` (macro, line 20) `#define ROUTES_DEFAULT_MAX_PER_FAMILY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/sysctl-util.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`

## src/network/networkd-route-util.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_has_default_gateway` (function, line 12) `static inline bool link_has_default_gateway(Link *link, int family)`
  - `routes_max` (function, line 5) `unsigned routes_max(void);`
  - `route_type_is_reject` (function, line 7) `bool route_type_is_reject(uint8_t type);`
  - `route_is_reject` (function, line 9) `bool route_is_reject(const Route *route);`
  - `link_find_default_gateway` (function, line 10) `bool link_find_default_gateway(Link *link, int family, Route **gw);`
  - `manager_find_uplink` (function, line 15) `int manager_find_uplink(Manager *m, int family, Link *exclude, Link **ret);`
  - `gateway_is_ready` (function, line 17) `bool gateway_is_ready(Link *link, bool onlink, int family, const union in_addr_union *gw);`
  - `link_address_is_reachable` (function, line 19) `int link_address_is_reachable( Link *link, int family, const union in_addr_union *address, const union in_addr_union *prefsrc, /* optional */ Address **ret);`
  - `manager_address_is_reachable` (function, line 26) `int manager_address_is_reachable( Manager *manager, int family, const union in_addr_union *address, const union in_addr_union *prefsrc, /* optional */ Address **ret);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 33) `DECLARE_STRING_TABLE_LOOKUP(route_type, int);`
  - `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 35) `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING(route_scope, int);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (function, line 43) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK(route_flags, uint32_t);`
  - `manager_get_route_table_from_string` (function, line 45) `int manager_get_route_table_from_string(const Manager *m, const char *s, uint32_t *ret);`
  - `manager_get_route_table_to_string` (function, line 47) `int manager_get_route_table_to_string(const Manager *m, uint32_t table, bool append_num, char **ret);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 48) `CONFIG_PARSER_PROTOTYPE(config_parse_route_table_names);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/test-network.c`

## src/network/networkd-route.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `route_detach_impl` (function, line 31) `static Route* route_detach_impl(Route *route)`
  - `route_detach` (function, line 58) `void route_detach(Route *route)`
  - `route_free` (function, line 62) `static Route* route_free(Route *route)`
  - `route_hash_func` (function, line 78) `static void route_hash_func(const Route *route, struct siphash *state)`
  - `route_compare_func` (function, line 135) `static int route_compare_func(const Route *a, const Route *b)`
  - `route_new` (function, line 244) `int route_new(Route **ret)`
  - `route_new_static` (function, line 267) `int route_new_static(Network *network, const char *filename, unsigned section_line, Route **ret)`
  - `route_attach` (function, line 307) `static int route_attach(Manager *manager, Route *route)`
  - `route_get` (function, line 325) `int route_get(Manager *manager, const Route *route, Route **ret)`
  - `route_get_link` (function, line 341) `static int route_get_link(Manager *manager, const Route *route, Link **ret)`
  - `route_is_bound_to_link` (function, line 360) `bool route_is_bound_to_link(const Route *route, Link *link)`
  - `route_get_request` (function, line 372) `int route_get_request(Manager *manager, const Route *route, Request **ret)`
  - `route_dup` (function, line 393) `int route_dup(const Route *src, const RouteNextHop *nh, Route **ret)`
  - `route_to_string` (function, line 427) `static int route_to_string(const Route *route, Manager *manager, char **ret)`
  - `log_route_debug` (function, line 464) `void log_route_debug(const Route *route, const char *str, Manager *manager)`
  - `route_forget` (function, line 483) `static void route_forget(Manager *manager, Route *route, const char *msg)`
  - `route_set_netlink_message` (function, line 500) `static int route_set_netlink_message(const Route *route, sd_netlink_message *m)`
  - `route_remove_handler` (function, line 586) `static int route_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequest *rreq)`
  - `route_remove` (function, line 611) `int route_remove(Route *route, Manager *manager)`
  - `route_remove_and_cancel` (function, line 646) `int route_remove_and_cancel(Route *route, Manager *manager)`
  - `route_expire_handler` (function, line 672) `static int route_expire_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `route_setup_timer` (function, line 691) `static int route_setup_timer(Route *route, const struct rta_cacheinfo *cacheinfo)`
  - `route_update_by_request` (function, line 718) `static int route_update_by_request(Route *route, Request *req)`
  - `route_update_on_existing_one` (function, line 731) `static int route_update_on_existing_one(Request *req, Route *requested)`
  - `route_update_on_existing` (function, line 763) `static int route_update_on_existing(Request *req)`
  - `ORDERED_SET_FOREACH` (function, line 779) `ORDERED_SET_FOREACH(nh, rt->nexthops)`
  - `route_configure_handler_internal` (function, line 793) `int route_configure_handler_internal(sd_netlink_message *m, Request *req, Route *route)`
  - `route_configure` (function, line 827) `static int route_configure(const Route *route, uint32_t lifetime_sec, Link *link, Request *req)`
  - `route_requeue_request` (function, line 855) `static int route_requeue_request(Request *req, Link *link, const Route *route)`
  - `route_is_ready_to_configure` (function, line 904) `static int route_is_ready_to_configure(const Route *route, Link *link)`
  - `route_process_request` (function, line 924) `static int route_process_request(Request *req, Link *link, Route *route)`
  - `link_request_route_one` (function, line 966) `static int link_request_route_one(
                Link *link,
                const Route *route...`
  - `link_request_route` (function, line 1014) `int link_request_route(
                Link *link,
                const Route *route,
         ...`
  - `ORDERED_SET_FOREACH` (function, line 1032) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `static_route_handler` (function, line 1040) `static int static_route_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_request_wireguard_routes` (function, line 1060) `static int link_request_wireguard_routes(Link *link, bool only_ipv4)`
  - `SET_FOREACH` (function, line 1071) `SET_FOREACH(route, w->routes)`
  - `link_request_static_routes` (function, line 1083) `int link_request_static_routes(Link *link, bool only_ipv4)`
  - `HASHMAP_FOREACH` (function, line 1092) `HASHMAP_FOREACH(route, link->network->routes_by_section)`
  - `process_route_one` (function, line 1119) `static int process_route_one(
                Manager *manager,
                uint16_t type,
  ...`
  - `manager_rtnl_process_route` (function, line 1222) `int manager_rtnl_process_route(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `ORDERED_SET_FOREACH` (function, line 1370) `ORDERED_SET_FOREACH(nh, tmp->nexthops)`
  - `manager_mark_routes` (function, line 1384) `void manager_mark_routes(Manager *manager, Link *link, NetworkConfigSource source)`
  - `SET_FOREACH` (function, line 1389) `SET_FOREACH(route, manager->routes)`
  - `route_by_kernel` (function, line 1406) `static bool route_by_kernel(const Route *route)`
  - `route_can_update` (function, line 1423) `bool route_can_update(Manager *manager, const Route *existing, const Route *requesting)`
  - `link_unmark_route` (function, line 1521) `static int link_unmark_route(Link *link, const Route *route, const RouteNextHop *nh)`
  - `link_drop_routes` (function, line 1547) `int link_drop_routes(Link *link, bool only_static)`
  - `SET_FOREACH` (function, line 1557) `SET_FOREACH(route, link->manager->routes)`
  - `HASHMAP_FOREACH` (function, line 1592) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 1598) `HASHMAP_FOREACH(route, other->network->routes_by_section)`
  - `ORDERED_SET_FOREACH` (function, line 1610) `ORDERED_SET_FOREACH(nh, route->nexthops)`
  - `SET_FOREACH` (function, line 1621) `SET_FOREACH(route, w->routes)`
  - `SET_FOREACH` (function, line 1631) `SET_FOREACH(route, link->manager->routes)`
  - `link_forget_routes` (function, line 1640) `void link_forget_routes(Link *link)`
  - `SET_FOREACH` (function, line 1652) `SET_FOREACH(route, link->manager->routes)`
  - `network_add_ipv4ll_route` (function, line 1665) `int network_add_ipv4ll_route(Network *network)`
  - `network_add_default_route_on_device` (function, line 1700) `int network_add_default_route_on_device(Network *network)`
  - `config_parse_preferred_src` (function, line 1728) `static int config_parse_preferred_src(
                const char *unit,
                const ch...`
  - `config_parse_route_destination` (function, line 1768) `static int config_parse_route_destination(
                const char *unit,
                cons...`
  - `config_parse_route_priority` (function, line 1808) `static int config_parse_route_priority(
                const char *unit,
                const c...`
  - `config_parse_route_scope` (function, line 1833) `static int config_parse_route_scope(
                const char *unit,
                const char...`
  - `config_parse_route_table` (function, line 1859) `static int config_parse_route_table(
                const char *unit,
                const char...`
  - `config_parse_route_preference` (function, line 1885) `static int config_parse_route_preference(
                const char *unit,
                const...`
  - `config_parse_route_protocol` (function, line 1914) `static int config_parse_route_protocol(
                const char *unit,
                const c...`
  - `config_parse_route_type` (function, line 1939) `static int config_parse_route_type(
                const char *unit,
                const char ...`
  - `config_parse_route_section` (function, line 1964) `int config_parse_route_section(
                const char *unit,
                const char *fil...`
  - `route_section_verify` (function, line 2037) `int route_section_verify(Route *route)`
  - `network_drop_invalid_routes` (function, line 2090) `void network_drop_invalid_routes(Network *network)`
  - `assert` (function, line 33) `assert(route);`
  - `hashmap_remove` (function, line 38) `hashmap_remove(route->network->routes_by_section, route->section);`
  - `route_detach_from_nexthop` (function, line 44) `route_detach_from_nexthop(route);`
  - `set_remove` (function, line 45) `set_remove(route->manager->routes, route);`
  - `route_unref` (function, line 60) `route_unref(route_detach_impl(route));`
  - `config_section_free` (function, line 68) `config_section_free(route->section);`
  - `route_nexthops_done` (function, line 70) `route_nexthops_done(route);`
  - `route_metric_done` (function, line 71) `route_metric_done(&route->metric);`
  - `sd_event_source_disable_unref` (function, line 72) `sd_event_source_disable_unref(route->expire);`
  - `mfree` (function, line 73) `return mfree(route);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 76) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Route, route, route_free);`
  - `siphash24_compress_typesafe` (function, line 81) `siphash24_compress_typesafe(route->family, state);`
  - `fib_table_insert` (function, line 87) `* See fib_table_insert(), fib_find_node(), and fib_find_alias() in net/ipv4/fib_trie.c of the kernel. */ siphash24_compress_typesafe(route->table, state);`
  - `in_addr_hash_func` (function, line 89) `in_addr_hash_func(&route->dst, route->family, state);`
  - `route_nexthops_hash_func` (function, line 104) `route_nexthops_hash_func(route, state);`
  - `route_metric_hash_func` (function, line 107) `route_metric_hash_func(&route->metric, state);`
  - `fib6_add` (function, line 112) `* See fib6_add() and fib6_add_1() in net/ipv6/ip6_fib.c of the kernel. */ siphash24_compress_typesafe(route->table, state);`
  - `assert_not_reached` (function, line 130) `default: assert_not_reached();`
  - `route_metric_compare_func` (function, line 188) `return route_metric_compare_func(&a->metric, &b->metric);`
  - `route_nexthops_compare_func` (function, line 215) `return route_nexthops_compare_func(a, b);`
  - `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 222) `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR( route_hash_ops, Route, route_hash_func, route_compare_func, route_detach);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 236) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( route_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, Route, route_detach);`
  - `link_get_by_index` (function, line 354) `return link_get_by_index(manager, nh->ifindex, ret);`
  - `route_nexthop_get_link` (function, line 357) `return route_nexthop_get_link(manager, &route->nexthop, ret);`
  - `log_link_debug` (function, line 479) `log_link_debug(link, "%s %s route (%s): %s", str, strna(network_config_source_to_string(route->source)), strna(state), strna(route_str));`
  - `route_enter_removed` (function, line 495) `route_enter_removed(route);`
  - `log_message_full_errno` (function, line 598) `log_message_full_errno(m, (r == -ESRCH || /* the route is already removed? */ (r == -EINVAL && route->nexthop_id != 0) || /* The nexthop is already removed? */ !route->manager) ? /* already detached? `
  - `route_enter_removing` (function, line 642) `route_enter_removing(route);`
  - `request_ref` (function, line 660) `request_ref(req);`
  - `request_detach` (function, line 662) `request_detach(req);`
  - `route_cancel_requesting` (function, line 663) `route_cancel_requesting(route);`
  - `log_link_warning_errno` (function, line 684) `log_link_warning_errno(link, r, "Could not remove route: %m");`
  - `route_enter_configured` (function, line 759) `route_enter_configured(existing);`
  - `link_enter_failed` (function, line 810) `link_enter_failed(link);`
  - `log_link_message_warning_errno` (function, line 819) `log_link_message_warning_errno(link, m, r, "Failed to configure %s route (%s)", network_config_source_to_string(route->source), strna(str));`
  - `request_call_netlink_async` (function, line 852) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `route_adjust_nexthops` (function, line 888) `* As commented in route_adjust_nexthops(), we need to configure the adjusted type, * otherwise we cannot remove the route on reconfigure or so. If we request the new Route object * without detaching t`
  - `TAKE_PTR` (function, line 900) `TAKE_PTR(tmp);`
  - `route_nexthops_is_ready_to_configure` (function, line 921) `return route_nexthops_is_ready_to_configure(route, link->manager);`
  - `assert_se` (function, line 941) `assert_se(sd_event_now(link->manager->event, CLOCK_BOOTTIME, &now_usec) >= 0);`
  - `route_enter_configuring` (function, line 960) `route_enter_configuring(route);`
  - `route_enter_requesting` (function, line 1006) `route_enter_requesting(tmp);`
  - `link_check_ready` (function, line 1055) `link_check_ready(link);`
  - `link_set_state` (function, line 1114) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `route_attach_to_nexthop` (function, line 1189) `route_attach_to_nexthop(route);`
  - `log_warning_errno` (function, line 1242) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 1245) `log_warning("rtnl: received unexpected message type %u when processing route, ignoring.", type);`
  - `log_debug` (function, line 1259) `log_debug("rtnl: received route message with invalid family '%i', ignoring.", tmp->family);`
  - `route_mark` (function, line 1402) `route_mark(route);`
  - `route_unmark` (function, line 1543) `route_unmark(existing);`
  - `RET_GATHER` (function, line 1634) `RET_GATHER(r, route_remove(route, link->manager));`
  - `log_syntax_parse_error` (function, line 1908) `else return log_syntax_parse_error(unit, filename, line, 0, lvalue, rvalue);`
  - `log_syntax` (function, line 2024) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to allocate route, ignoring assignment: %m");`
  - `log_section_warning` (function, line 2080) `log_section_warning(route->section, "Scope= is specified for IPv6 route. It will be ignored.");`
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
  - `int` (function, line 9) `typedef int (*route_netlink_handler_t)( sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, Route *route);`
  - `log_route_debug` (function, line 71) `void log_route_debug(const Route *route, const char *str, Manager *manager);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 76) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Route, route);`
  - `route_detach` (function, line 79) `void route_detach(Route *route);`
  - `route_new` (function, line 81) `int route_new(Route **ret);`
  - `route_new_static` (function, line 83) `int route_new_static(Network *network, const char *filename, unsigned section_line, Route **ret);`
  - `route_dup` (function, line 84) `int route_dup(const Route *src, const RouteNextHop *nh, Route **ret);`
  - `route_configure_handler_internal` (function, line 85) `int route_configure_handler_internal(sd_netlink_message *m, Request *req, Route *route);`
  - `route_remove` (function, line 87) `int route_remove(Route *route, Manager *manager);`
  - `route_remove_and_cancel` (function, line 88) `int route_remove_and_cancel(Route *route, Manager *manager);`
  - `route_get` (function, line 89) `int route_get(Manager *manager, const Route *route, Route **ret);`
  - `route_is_bound_to_link` (function, line 91) `bool route_is_bound_to_link(const Route *route, Link *link);`
  - `route_get_request` (function, line 92) `int route_get_request(Manager *manager, const Route *route, Request **ret);`
  - `route_can_update` (function, line 93) `bool route_can_update(Manager *manager, const Route *existing, const Route *requesting);`
  - `link_drop_routes` (function, line 95) `int link_drop_routes(Link *link, bool only_static);`
  - `link_forget_routes` (function, line 103) `void link_forget_routes(Link *link);`
  - `link_request_route` (function, line 104) `int link_request_route( Link *link, const Route *route, unsigned *message_counter, route_netlink_handler_t netlink_handler);`
  - `link_request_static_routes` (function, line 110) `int link_request_static_routes(Link *link, bool only_ipv4);`
  - `manager_rtnl_process_route` (function, line 111) `int manager_rtnl_process_route(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `network_add_ipv4ll_route` (function, line 113) `int network_add_ipv4ll_route(Network *network);`
  - `network_add_default_route_on_device` (function, line 115) `int network_add_default_route_on_device(Network *network);`
  - `network_drop_invalid_routes` (function, line 116) `void network_drop_invalid_routes(Network *network);`
  - `route_section_verify` (function, line 117) `int route_section_verify(Route *route);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 118) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(Route, route);`
  - `manager_mark_routes` (function, line 120) `void manager_mark_routes(Manager *manager, Link *link, NetworkConfigSource source);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 148) `CONFIG_PARSER_PROTOTYPE(config_parse_route_section);`
  - `route_hash_ops` (variable, line 73) `extern const struct hash_ops route_hash_ops;`
  - `route_hash_ops_unref` (variable, line 75) `extern const struct hash_ops route_hash_ops_unref;`
- Depends on: `src/basic/in-addr-util.h`, `src/network/networkd-forward.h`, `src/network/networkd-route-metric.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-util.h`
- Imported by: `src/network/netdev/wireguard.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-serialize.c`, `src/network/networkd-wwan.c`

## src/network/networkd-routing-policy-rule.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `routing_policy_rule_detach_impl` (function, line 38) `static RoutingPolicyRule* routing_policy_rule_detach_impl(RoutingPolicyRule *rule)`
  - `routing_policy_rule_detach` (function, line 58) `static void routing_policy_rule_detach(RoutingPolicyRule *rule)`
  - `routing_policy_rule_free` (function, line 63) `static RoutingPolicyRule* routing_policy_rule_free(RoutingPolicyRule *rule)`
  - `routing_policy_rule_new` (function, line 98) `static int routing_policy_rule_new(RoutingPolicyRule **ret)`
  - `routing_policy_rule_new_static` (function, line 120) `static int routing_policy_rule_new_static(Network *network, const char *filename, unsigned sectio...`
  - `routing_policy_rule_dup` (function, line 157) `static int routing_policy_rule_dup(const RoutingPolicyRule *src, int family, RoutingPolicyRule **...`
  - `routing_policy_rule_hash_func` (function, line 193) `static void routing_policy_rule_hash_func(const RoutingPolicyRule *rule, struct siphash *state)`
  - `routing_policy_rule_compare_func_full` (function, line 225) `static int routing_policy_rule_compare_func_full(const RoutingPolicyRule *a, const RoutingPolicyR...`
  - `routing_policy_rule_compare_func` (function, line 332) `static int routing_policy_rule_compare_func(const RoutingPolicyRule *a, const RoutingPolicyRule *b)`
  - `routing_policy_rule_equal` (function, line 336) `static bool routing_policy_rule_equal(const RoutingPolicyRule *a, const RoutingPolicyRule *b, int...`
  - `routing_policy_rule_can_update` (function, line 353) `static bool routing_policy_rule_can_update(const RoutingPolicyRule *existing, const RoutingPolicy...`
  - `routing_policy_rule_get` (function, line 373) `static int routing_policy_rule_get(Manager *m, const RoutingPolicyRule *in, int family, RoutingPo...`
  - `SET_FOREACH` (function, line 391) `SET_FOREACH(rule, m->rules)
                if (routing_policy_rule_equal(in, rule, family, rule-...`
  - `routing_policy_rule_get_request` (function, line 401) `static int routing_policy_rule_get_request(Manager *m, const RoutingPolicyRule *in, int family, R...`
  - `ORDERED_SET_FOREACH` (function, line 426) `ORDERED_SET_FOREACH(req, m->request_queue)`
  - `routing_policy_rule_attach` (function, line 442) `static int routing_policy_rule_attach(Manager *m, RoutingPolicyRule *rule)`
  - `routing_policy_rule_acquire_priority` (function, line 461) `static int routing_policy_rule_acquire_priority(Manager *manager, RoutingPolicyRule *rule)`
  - `SET_FOREACH` (function, line 478) `SET_FOREACH(tmp, manager->rules)`
  - `ORDERED_SET_FOREACH` (function, line 490) `ORDERED_SET_FOREACH(req, manager->request_queue)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 503) `ORDERED_HASHMAP_FOREACH(network, manager->networks)
                HASHMAP_FOREACH(tmp, network-...`
  - `log_routing_policy_rule_debug` (function, line 526) `static void log_routing_policy_rule_debug(const RoutingPolicyRule *rule, const char *str, const L...`
  - `routing_policy_rule_forget` (function, line 551) `static void routing_policy_rule_forget(Manager *manager, RoutingPolicyRule *rule, const char *msg)`
  - `routing_policy_rule_set_netlink_message` (function, line 568) `static int routing_policy_rule_set_netlink_message(const RoutingPolicyRule *rule, sd_netlink_mess...`
  - `routing_policy_rule_remove_handler` (function, line 711) `static int routing_policy_rule_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, RemoveRequ...`
  - `routing_policy_rule_remove` (function, line 733) `static int routing_policy_rule_remove(RoutingPolicyRule *rule, Manager *manager)`
  - `routing_policy_rule_configure` (function, line 768) `static int routing_policy_rule_configure(RoutingPolicyRule *rule, Link *link, Request *req)`
  - `manager_unmark_routing_policy_rule` (function, line 793) `static void manager_unmark_routing_policy_rule(Manager *m, const RoutingPolicyRule *rule, int fam...`
  - `link_drop_routing_policy_rules` (function, line 810) `int link_drop_routing_policy_rules(Link *link, bool only_static)`
  - `SET_FOREACH` (function, line 819) `SET_FOREACH(rule, link->manager->rules)`
  - `HASHMAP_FOREACH` (function, line 836) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `HASHMAP_FOREACH` (function, line 842) `HASHMAP_FOREACH(rule, other->network->rules_by_section)`
  - `SET_FOREACH` (function, line 855) `SET_FOREACH(rule, link->manager->rules)`
  - `routing_policy_rule_is_ready_to_configure` (function, line 864) `static int routing_policy_rule_is_ready_to_configure(const RoutingPolicyRule *rule, Link *link)`
  - `routing_policy_rule_process_request` (function, line 889) `static int routing_policy_rule_process_request(Request *req, Link *link, RoutingPolicyRule *rule)`
  - `static_routing_policy_rule_configure_handler` (function, line 912) `static int static_routing_policy_rule_configure_handler(
                sd_netlink *rtnl,
      ...`
  - `link_request_routing_policy_rule` (function, line 948) `static int link_request_routing_policy_rule(Link *link, const RoutingPolicyRule *rule, int family)`
  - `link_request_static_routing_policy_rule` (function, line 1003) `static int link_request_static_routing_policy_rule(Link *link, const RoutingPolicyRule *rule)`
  - `link_request_static_routing_policy_rules` (function, line 1025) `int link_request_static_routing_policy_rules(Link *link)`
  - `HASHMAP_FOREACH` (function, line 1034) `HASHMAP_FOREACH(rule, link->network->rules_by_section)`
  - `manager_rtnl_process_rule` (function, line 1051) `int manager_rtnl_process_rule(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `parse_fwmark_fwmask` (function, line 1295) `static int parse_fwmark_fwmask(const char *s, uint32_t *ret_fwmark, uint32_t *ret_fwmask)`
  - `config_parse_routing_policy_rule_priority` (function, line 1329) `static int config_parse_routing_policy_rule_priority(
                const char *unit,
         ...`
  - `config_parse_routing_policy_rule_goto` (function, line 1360) `static int config_parse_routing_policy_rule_goto(
                const char *unit,
             ...`
  - `config_parse_routing_policy_rule_table` (function, line 1394) `static int config_parse_routing_policy_rule_table(
                const char *unit,
            ...`
  - `config_parse_routing_policy_rule_fwmark` (function, line 1423) `static int config_parse_routing_policy_rule_fwmark(
                const char *unit,
           ...`
  - `config_parse_routing_policy_rule_port_range` (function, line 1449) `static int config_parse_routing_policy_rule_port_range(
                const char *unit,
       ...`
  - `config_parse_routing_policy_rule_uid_range` (function, line 1475) `static int config_parse_routing_policy_rule_uid_range(
                const char *unit,
        ...`
  - `config_parse_routing_policy_rule_suppress` (function, line 1507) `static int config_parse_routing_policy_rule_suppress(
                const char *unit,
         ...`
  - `config_parse_routing_policy_rule_action` (function, line 1545) `static int config_parse_routing_policy_rule_action(
                const char *unit,
           ...`
  - `config_parse_routing_policy_rule` (function, line 1579) `int config_parse_routing_policy_rule(
                const char *unit,
                const cha...`
  - `routing_policy_rule_section_verify` (function, line 1642) `static int routing_policy_rule_section_verify(RoutingPolicyRule *rule)`
  - `network_drop_invalid_routing_policy_rules` (function, line 1683) `void network_drop_invalid_routing_policy_rules(Network *network)`
  - `assert_cc` (function, line 35) `assert_cc(__FR_ACT_MAX <= UINT8_MAX);`
  - `assert` (function, line 40) `assert(rule);`
  - `hashmap_remove` (function, line 45) `hashmap_remove(rule->network->rules_by_section, rule->section);`
  - `set_remove` (function, line 51) `set_remove(rule->manager->rules, rule);`
  - `routing_policy_rule_unref` (function, line 61) `routing_policy_rule_unref(routing_policy_rule_detach_impl(rule));`
  - `config_section_free` (function, line 69) `config_section_free(rule->section);`
  - `free` (function, line 71) `free(rule->iif);`
  - `mfree` (function, line 73) `return mfree(rule);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 76) `DEFINE_TRIVIAL_REF_UNREF_FUNC(RoutingPolicyRule, routing_policy_rule, routing_policy_rule_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 78) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( routing_policy_rule_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, RoutingPolicyRule, routing_policy_rule_detach`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 89) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( routing_policy_rule_hash_ops_detach, RoutingPolicyRule, routing_policy_rule_hash_func, routing_policy_rule_compare_func, routing_policy_rule_detach);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 96) `DEFINE_SECTION_CLEANUP_FUNCTIONS(RoutingPolicyRule, routing_policy_rule_unref);`
  - `siphash24_compress_typesafe` (function, line 198) `siphash24_compress_typesafe(rule->family, state);`
  - `siphash24_compress_string` (function, line 202) `siphash24_compress_string(rule->iif, state);`
  - `in_addr_hash_func` (function, line 222) `in_addr_hash_func(&rule->from.address, rule->family, state);`
  - `routing_policy_rule_ref` (function, line 458) `routing_policy_rule_ref(rule);`
  - `log_link_debug` (function, line 542) `log_link_debug(link, "%s %s routing policy rule (%s): priority: %"PRIu32", %s -> %s, iif: %s, oif: %s, table: %s", str, strna(network_config_source_to_string(rule->source)), strna(state), rule->priori`
  - `routing_policy_rule_enter_removed` (function, line 563) `routing_policy_rule_enter_removed(rule);`
  - `log_message_full_errno` (function, line 723) `log_message_full_errno(m, (r == -ENOENT || !rule->manager) ? LOG_DEBUG : LOG_WARNING, r, "Could not drop routing policy rule, ignoring");`
  - `routing_policy_rule_enter_removing` (function, line 764) `routing_policy_rule_enter_removing(rule);`
  - `request_call_netlink_async` (function, line 790) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `routing_policy_rule_unmark` (function, line 807) `routing_policy_rule_unmark(existing);`
  - `routing_policy_rule_mark` (function, line 830) `routing_policy_rule_mark(rule);`
  - `RET_GATHER` (function, line 858) `RET_GATHER(r, routing_policy_rule_remove(rule, link->manager));`
  - `routing_policy_rule_enter_configuring` (function, line 905) `routing_policy_rule_enter_configuring(rule);`
  - `routing_policy_rule_enter_configured` (function, line 932) `routing_policy_rule_enter_configured(existing);`
  - `log_link_message_warning_errno` (function, line 935) `log_link_message_warning_errno(link, m, r, "Could not add routing policy rule");`
  - `link_enter_failed` (function, line 936) `link_enter_failed(link);`
  - `link_check_ready` (function, line 943) `link_check_ready(link);`
  - `routing_policy_rule_enter_requesting` (function, line 995) `routing_policy_rule_enter_requesting(tmp);`
  - `TAKE_PTR` (function, line 999) `TAKE_PTR(tmp);`
  - `link_set_state` (function, line 1046) `link_set_state(link, LINK_STATE_CONFIGURING);`
  - `log_warning_errno` (function, line 1069) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 1072) `log_warning("rtnl: received unexpected message type %u when processing rule, ignoring.", type);`
  - `log_oom` (function, line 1079) `log_oom();`
  - `log_debug` (function, line 1088) `log_debug("rtnl: received rule message with invalid family %d, ignoring.", tmp->family);`
  - `log_syntax` (function, line 1353) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse RPDB rule priority, ignoring: %s", rvalue);`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 1573) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT( config_parse_routing_policy_rule_family, routing_policy_rule_address_family, AddressFamily, ADDRESS_FAMILY_NO);`
  - `log_section_warning_errno` (function, line 1636) `log_section_warning_errno( \ _rule ? _rule->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [RoutingPolicyRule] section.", \ ##__VA_ARGS__);`
  - `log_rule_section` (macro, line 1632) `#define log_rule_section(rule, fmt, ...)`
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
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 48) `DECLARE_STRING_TABLE_LOOKUP(fr_act_type, int);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 50) `DECLARE_TRIVIAL_REF_UNREF_FUNC(RoutingPolicyRule, routing_policy_rule);`
  - `network_drop_invalid_routing_policy_rules` (function, line 52) `void network_drop_invalid_routing_policy_rules(Network *network);`
  - `link_request_static_routing_policy_rules` (function, line 54) `int link_request_static_routing_policy_rules(Link *link);`
  - `manager_rtnl_process_rule` (function, line 56) `int manager_rtnl_process_rule(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `link_drop_routing_policy_rules` (function, line 58) `int link_drop_routing_policy_rules(Link *link, bool only_static);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 66) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(RoutingPolicyRule, routing_policy_rule);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 92) `CONFIG_PARSER_PROTOTYPE(config_parse_routing_policy_rule);`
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
  - `manager_serialize` (function, line 21) `int manager_serialize(Manager *manager)`
  - `HASHMAP_FOREACH` (function, line 31) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `manager_set_serialization_fd` (function, line 88) `int manager_set_serialization_fd(Manager *manager, int fd, const char *name)`
  - `json_dispatch_address_family` (function, line 105) `static int json_dispatch_address_family(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `address_param_done` (function, line 136) `static void address_param_done(AddressParam *p)`
  - `link_deserialize_address` (function, line 144) `static int link_deserialize_address(Link *link, sd_json_variant *v)`
  - `manager_deserialize_link` (function, line 206) `static int manager_deserialize_link(Manager *manager, sd_json_variant *v)`
  - `nexthop_param_done` (function, line 249) `static void nexthop_param_done(NextHopParam *p)`
  - `manager_deserialize_nexthop` (function, line 255) `static int manager_deserialize_nexthop(Manager *manager, sd_json_variant *v)`
  - `route_param_done` (function, line 310) `static void route_param_done(RouteParam *p)`
  - `manager_deserialize_route` (function, line 323) `static int manager_deserialize_route(Manager *manager, sd_json_variant *v)`
  - `manager_deserialize` (function, line 433) `int manager_deserialize(Manager *manager)`
  - `assert` (function, line 25) `assert(manager);`
  - `log_debug` (function, line 27) `log_debug("Serializing...");`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 40) `SD_JSON_BUILD_PAIR_INTEGER("Index", link->ifindex));`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 103) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_network_config_source, NetworkConfigSource, network_config_source_from_string);`
  - `assert_return` (function, line 109) `assert_return(variant, -EINVAL);`
  - `iovec_done` (function, line 139) `iovec_done(&p->address);`
  - `memcpy_safe` (function, line 185) `memcpy_safe(&tmp.in_addr, p.address.iov_base, p.address.iov_len);`
  - `log_link_debug_errno` (function, line 192) `log_link_debug_errno(link, r, "Cannot find deserialized address %s: %m", IN_ADDR_PREFIX_TO_STRING(tmp.family, &tmp.in_addr, tmp.prefixlen));`
  - `log_address_debug` (function, line 202) `log_address_debug(address, "Deserialized", link);`
  - `log_debug_errno` (function, line 232) `log_debug_errno(r, "No interface with deserialized ifindex (%i) found: %m", p.ifindex);`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 237) `JSON_VARIANT_ARRAY_FOREACH(i, p.addresses) RET_GATHER(ret, link_deserialize_address(link, i));`
  - `log_nexthop_debug` (function, line 295) `log_nexthop_debug(nexthop, "Deserialized", manager);`
  - `free` (function, line 313) `free(p->route.metric.metrics);`
  - `log_route_debug` (function, line 420) `log_route_debug(&p.route, "Cannot find deserialized", manager);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/network/networkd-address.h`, `src/network/networkd-json.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-nexthop.h`, `src/network/networkd-route.h`, `src/network/networkd-serialize.h`, `src/shared/daemon-util.h`

## src/network/networkd-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_serialize` (function, line 5) `int manager_serialize(Manager *manager);`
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
  - `get_link_default_handler` (function, line 29) `static int get_link_default_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `get_link_master_handler` (function, line 33) `static int get_link_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `get_link_update_flag_handler` (function, line 39) `static int get_link_update_flag_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `set_link_handler_internal` (function, line 48) `static int set_link_handler_internal(
                sd_netlink *rtnl,
                sd_netlin...`
  - `link_set_addrgen_mode_handler` (function, line 89) `static int link_set_addrgen_mode_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, L...`
  - `link_set_bond_handler` (function, line 105) `static int link_set_bond_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *lin...`
  - `link_set_bridge_handler` (function, line 109) `static int link_set_bridge_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_set_bridge_vlan_handler` (function, line 113) `static int link_set_bridge_vlan_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `link_del_bridge_vlan_handler` (function, line 126) `static int link_del_bridge_vlan_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Li...`
  - `link_set_can_handler` (function, line 130) `static int link_set_can_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_set_flags_handler` (function, line 134) `static int link_set_flags_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_group_handler` (function, line 138) `static int link_set_group_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_ipoib_handler` (function, line 142) `static int link_set_ipoib_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *li...`
  - `link_set_mac_handler` (function, line 146) `static int link_set_mac_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_set_mac_allow_retry_handler` (function, line 150) `static int link_set_mac_allow_retry_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req...`
  - `link_set_master_handler` (function, line 174) `static int link_set_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_unset_master_handler` (function, line 178) `static int link_unset_master_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link ...`
  - `link_set_mtu_handler` (function, line 183) `static int link_set_mtu_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link...`
  - `link_get_arp` (function, line 187) `static int link_get_arp(Link *link)`
  - `link_configure_fill_message` (function, line 211) `static int link_configure_fill_message(
                Link *link,
                sd_netlink_me...`
  - `link_configure` (function, line 453) `static int link_configure(Link *link, Request *req)`
  - `netdev_is_ready` (function, line 481) `static bool netdev_is_ready(NetDev *netdev)`
  - `link_adjust_mtu` (function, line 492) `static uint32_t link_adjust_mtu(Link *link, uint32_t mtu)`
  - `link_is_ready_to_set_link` (function, line 529) `static int link_is_ready_to_set_link(Link *link, Request *req)`
  - `link_process_set_link` (function, line 691) `static int link_process_set_link(Request *req, Link *link, void *userdata)`
  - `link_request_set_link` (function, line 710) `static int link_request_set_link(
                Link *link,
                RequestType type,
 ...`
  - `link_request_to_set_addrgen_mode` (function, line 737) `int link_request_to_set_addrgen_mode(Link *link)`
  - `link_request_to_set_bond` (function, line 775) `int link_request_to_set_bond(Link *link)`
  - `link_request_to_set_bridge` (function, line 796) `int link_request_to_set_bridge(Link *link)`
  - `link_request_to_set_bridge_vlan` (function, line 818) `int link_request_to_set_bridge_vlan(Link *link)`
  - `link_request_to_set_can` (function, line 859) `int link_request_to_set_can(Link *link)`
  - `link_request_to_set_flags` (function, line 874) `int link_request_to_set_flags(Link *link)`
  - `link_request_to_set_group` (function, line 889) `int link_request_to_set_group(Link *link)`
  - `link_request_to_set_mac` (function, line 901) `int link_request_to_set_mac(Link *link, bool allow_retry)`
  - `link_request_to_set_ipoib` (function, line 924) `int link_request_to_set_ipoib(Link *link)`
  - `link_request_to_set_master` (function, line 940) `int link_request_to_set_master(Link *link)`
  - `link_request_to_set_mtu` (function, line 969) `int link_request_to_set_mtu(Link *link, uint32_t mtu)`
  - `link_reduces_vlan_mtu` (function, line 988) `static bool link_reduces_vlan_mtu(Link *link)`
  - `link_get_requested_mtu_by_stacked_netdevs` (function, line 993) `static uint32_t link_get_requested_mtu_by_stacked_netdevs(Link *link)`
  - `link_configure_mtu` (function, line 1009) `int link_configure_mtu(Link *link)`
  - `link_up_dsa_slave` (function, line 1029) `static int link_up_dsa_slave(Link *link)`
  - `up_or_down` (function, line 1064) `static const char* up_or_down(bool up)`
  - `link_up_or_down_handler` (function, line 1068) `static int link_up_or_down_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *l...`
  - `link_up_or_down` (function, line 1101) `static int link_up_or_down(Link *link, bool up, Request *req)`
  - `link_is_ready_to_activate_one` (function, line 1125) `static bool link_is_ready_to_activate_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_activate` (function, line 1140) `static bool link_is_ready_to_activate(Link *link, bool up)`
  - `link_process_activation` (function, line 1153) `static int link_process_activation(Request *req, Link *link, void *userdata)`
  - `link_request_to_activate` (function, line 1170) `int link_request_to_activate(Link *link)`
  - `link_is_ready_to_bring_up_or_down` (function, line 1213) `static bool link_is_ready_to_bring_up_or_down(Link *link, bool up)`
  - `link_process_up_or_down` (function, line 1246) `static int link_process_up_or_down(Request *req, Link *link, void *userdata)`
  - `link_request_to_bring_up_or_down` (function, line 1263) `int link_request_to_bring_up_or_down(Link *link, bool up)`
  - `link_up_or_down_now_handler` (function, line 1281) `static int link_up_or_down_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link, bool up)`
  - `link_up_now_handler` (function, line 1307) `static int link_up_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_down_now_handler` (function, line 1311) `static int link_down_now_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_up_or_down_now` (function, line 1315) `int link_up_or_down_now(Link *link, bool up)`
  - `set_link_varlink_context_free` (function, line 1350) `static SetLinkVarlinkContext* set_link_varlink_context_free(SetLinkVarlinkContext *ctx)`
  - `set_link_varlink_context_destroy` (function, line 1363) `static void set_link_varlink_context_destroy(SetLinkVarlinkContext *ctx)`
  - `link_up_or_down_now_varlink_handler` (function, line 1367) `static int link_up_or_down_now_varlink_handler(sd_netlink *rtnl, sd_netlink_message *m, SetLinkVa...`
  - `link_up_or_down_now_by_varlink` (function, line 1401) `int link_up_or_down_now_by_varlink(Link *link, bool up, sd_varlink *vlink)`
  - `link_down_slave_links` (function, line 1441) `int link_down_slave_links(Link *link)`
  - `SET_FOREACH` (function, line 1447) `SET_FOREACH(slave, link->slaves)`
  - `link_remove_handler` (function, line 1456) `static int link_remove_handler(sd_netlink *rtnl, sd_netlink_message *m, Link *link)`
  - `link_remove` (function, line 1472) `int link_remove(Link *link)`
  - `link_getlink_handler_internal` (function, line 31) `return link_getlink_handler_internal(rtnl, m, link, "Failed to sync link information");`
  - `assert` (function, line 41) `assert(link);`
  - `log_link_message_warning_errno` (function, line 65) `log_link_message_warning_errno(link, m, r, "Failed to set %s%s", request_type_to_string(req->type), ignore ? ", ignoring" : "");`
  - `log_link_debug` (function, line 73) `log_link_debug(link, "%s set.", request_type_to_string(req->type));`
  - `link_enter_failed` (function, line 79) `link_enter_failed(link);`
  - `log_link_warning_errno` (function, line 99) `log_link_warning_errno(link, r, "Failed to drop IPv6LL addresses: %m");`
  - `log_link_message_debug_errno` (function, line 162) `log_link_message_debug_errno(link, m, r, "Failed to set MAC address, retrying again");`
  - `SET_FLAG` (function, line 398) `SET_FLAG(ifi_flags, IFF_NOARP, arp == 0);`
  - `assert_not_reached` (function, line 447) `default: assert_not_reached();`
  - `request_call_netlink_async` (function, line 478) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `log_link_warning` (function, line 516) `log_link_warning(link, "Bumping the requested MTU %"PRIu32" to %s (%"PRIu32")", mtu, origin, min_mtu);`
  - `streq_ptr` (function, line 991) `return streq_ptr(link->kind, "macsec");`
  - `HASHMAP_FOREACH` (function, line 997) `HASHMAP_FOREACH(dev, link->network->stacked_netdevs) if (dev->kind == NETDEV_KIND_VLAN && dev->mtu > 0) /* See vlan_dev_change_mtu() in kernel. */ mtu = MAX(mtu, link_reduces_vlan_mtu(link) ? dev->mtu`
  - `log_link_notice` (function, line 1022) `log_link_notice(link, "Bumping MTU bytes from %"PRIu32" to %"PRIu32" because of stacked device. " "If it is not desired, then please explicitly specify MTUBytes= setting.", link->mtu, mtu);`
  - `link_check_ready` (function, line 1096) `link_check_ready(link);`
  - `INT_TO_PTR` (function, line 1203) `INT_TO_PTR(up), NULL, NULL, NULL, link_process_activation, &link->set_flags_messages, link_up_or_down_handler, NULL);`
  - `link_ref` (function, line 1341) `link_ref(link);`
  - `mfree` (function, line 1359) `return mfree(ctx);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1361) `DEFINE_TRIVIAL_CLEANUP_FUNC(SetLinkVarlinkContext*, set_link_varlink_context_free);`
  - `_cleanup_` (function, line 1419) `_cleanup_(set_link_varlink_context_freep) SetLinkVarlinkContext *ctx = new(SetLinkVarlinkContext, 1);`
  - `TAKE_PTR` (function, line 1436) `TAKE_PTR(ctx);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/missing-network.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/networkd-address.h`, `src/network/networkd-can.h`, `src/network/networkd-ipv4acd.h`, `src/network/networkd-ipv4ll.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-setlink.h`, `src/network/networkd-sriov.h`, `src/network/networkd-wiphy.h`, `src/shared/netif-util.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-setlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_up_now` (function, line 26) `static inline int link_up_now(Link *link)`
  - `link_down_now` (function, line 29) `static inline int link_down_now(Link *link)`
  - `link_request_to_set_addrgen_mode` (function, line 5) `int link_request_to_set_addrgen_mode(Link *link);`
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
  - `link_configure_mtu` (function, line 17) `int link_configure_mtu(Link *link);`
  - `link_request_to_activate` (function, line 19) `int link_request_to_activate(Link *link);`
  - `link_request_to_bring_up_or_down` (function, line 21) `int link_request_to_bring_up_or_down(Link *link, bool up);`
  - `link_up_or_down_now` (function, line 23) `int link_up_or_down_now(Link *link, bool up);`
  - `link_up_or_down_now_by_varlink` (function, line 25) `int link_up_or_down_now_by_varlink(Link *link, bool up, sd_varlink *vlink);`
  - `link_down_slave_links` (function, line 32) `int link_down_slave_links(Link *link);`
  - `link_remove` (function, line 34) `int link_remove(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-link.c`, `src/network/networkd-setlink.c`, `src/network/networkd-wwan.c`

## src/network/networkd-speed-meter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_message` (function, line 10) `static int process_message(Manager *manager, sd_netlink_message *message)`
  - `speed_meter_handler` (function, line 41) `static int speed_meter_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_get_bit_rates` (function, line 88) `void link_get_bit_rates(Link *link, uint64_t *ret_tx, uint64_t *ret_rx)`
  - `manager_start_speed_meter` (function, line 120) `int manager_start_speed_meter(Manager *manager)`
  - `assert` (function, line 48) `assert(s);`
  - `log_warning_errno` (function, line 67) `log_warning_errno(r, "Failed to allocate RTM_GETLINK netlink message, ignoring: %m");`
- Depends on: `src/basic/hashmap.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-speed-meter.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-speed-meter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_get_bit_rates` (function, line 11) `void link_get_bit_rates(Link *link, uint64_t *ret_tx, uint64_t *ret_rx);`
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
  - `sr_iov_handler` (function, line 15) `static int sr_iov_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, SRIO...`
  - `sr_iov_configure` (function, line 36) `static int sr_iov_configure(SRIOV *sr_iov, Link *link, Request *req)`
  - `sr_iov_process_request` (function, line 65) `static int sr_iov_process_request(Request *req, Link *link, SRIOV *sr_iov)`
  - `link_request_sr_iov_vfs` (function, line 85) `int link_request_sr_iov_vfs(Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 94) `ORDERED_HASHMAP_FOREACH(sr_iov, link->network->sr_iov_by_section)`
  - `find_ifindex_from_pci_dev_port` (function, line 126) `static int find_ifindex_from_pci_dev_port(sd_device *pci_dev, const char *dev_port)`
  - `manager_update_sr_iov_ifindices` (function, line 169) `static int manager_update_sr_iov_ifindices(Manager *manager, int phys_port_ifindex, int virt_port...`
  - `link_set_sr_iov_phys_port` (function, line 213) `static int link_set_sr_iov_phys_port(Link *link, sd_device *pci_dev, const char *dev_port)`
  - `link_set_sr_iov_virt_ports` (function, line 236) `static int link_set_sr_iov_virt_ports(Link *link, sd_device *pci_dev, const char *dev_port)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 247) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(pci_dev, child, name)`
  - `link_set_sr_iov_ifindices` (function, line 266) `int link_set_sr_iov_ifindices(Link *link)`
  - `link_clear_sr_iov_ifindices` (function, line 301) `void link_clear_sr_iov_ifindices(Link *link)`
  - `check_ready_for_all_sr_iov_ports` (function, line 324) `bool check_ready_for_all_sr_iov_ports(
                Link *link,
                bool allow_unm...`
  - `SET_FOREACH` (function, line 354) `SET_FOREACH(v, phys_link->sr_iov_virt_port_ifindices)`
  - `assert` (function, line 18) `assert(m);`
  - `log_link_debug` (function, line 29) `log_link_debug(link, "Applied settings for SR-IOV virtual functions.");`
  - `link_check_ready` (function, line 31) `link_check_ready(link);`
  - `request_call_netlink_async` (function, line 62) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `set_clear` (function, line 245) `set_clear(link->sr_iov_virt_port_ifindices);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-sriov.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-sriov.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `link_request_sr_iov_vfs` (function, line 6) `int link_request_sr_iov_vfs(Link *link);`
  - `link_set_sr_iov_ifindices` (function, line 8) `int link_set_sr_iov_ifindices(Link *link);`
  - `link_clear_sr_iov_ifindices` (function, line 10) `void link_clear_sr_iov_ifindices(Link *link);`
  - `check_ready_for_all_sr_iov_ports` (function, line 11) `bool check_ready_for_all_sr_iov_ports( Link *link, bool allow_unmanaged, /* for the main target */ bool (check_one)(Link *link, bool allow_unmanaged));`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-link.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`

## src/network/networkd-state-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ordered_set_put_dns_servers` (function, line 32) `static int ordered_set_put_dns_servers(OrderedSet **s, int ifindex, struct in_addr_full **dns, un...`
  - `FOREACH_ARRAY` (function, line 38) `FOREACH_ARRAY(a, dns, n)`
  - `ordered_set_put_in4_addrv` (function, line 56) `static int ordered_set_put_in4_addrv(
                OrderedSet **s,
                const struc...`
  - `FOREACH_ARRAY` (function, line 67) `FOREACH_ARRAY(a, addresses, n)`
  - `ordered_set_put_in6_addrv` (function, line 79) `static int ordered_set_put_in6_addrv(
                OrderedSet **s,
                const struc...`
  - `FOREACH_ARRAY` (function, line 89) `FOREACH_ARRAY(a, addresses, n)`
  - `link_put_dns` (function, line 98) `static int link_put_dns(Link *link, OrderedSet **s)`
  - `SET_FOREACH` (function, line 182) `SET_FOREACH(a, link->ndisc_rdnss)`
  - `SET_FOREACH` (function, line 192) `SET_FOREACH(a, link->ndisc_dnr)`
  - `link_put_ntp` (function, line 210) `static int link_put_ntp(Link *link, OrderedSet **s)`
  - `link_put_sip` (function, line 257) `static int link_put_sip(Link *link, OrderedSet **s)`
  - `link_put_domains` (function, line 297) `static int link_put_domains(Link *link, bool is_route, OrderedSet **s)`
  - `SET_FOREACH` (function, line 350) `SET_FOREACH(a, link->ndisc_dnssl)`
  - `manager_save` (function, line 360) `int manager_save(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 378) `HASHMAP_FOREACH(link, m->links_by_index)`
  - `print_link_hashmap` (function, line 518) `static void print_link_hashmap(FILE *f, const char *prefix, Hashmap* h)`
  - `HASHMAP_FOREACH` (function, line 530) `HASHMAP_FOREACH(link, h)`
  - `link_save_dns` (function, line 540) `static void link_save_dns(Link *link, FILE *f, struct in_addr_full **dns, unsigned n_dns, bool *s...`
  - `serialize_addresses` (function, line 563) `static void serialize_addresses(
                FILE *f,
                const char *lvalue,
   ...`
  - `serialize_resolvers` (function, line 614) `static void serialize_resolvers(
                FILE *f,
                const char *lvalue,
   ...`
  - `link_save_domains` (function, line 669) `static void link_save_domains(Link *link, FILE *f, OrderedSet *static_domains, UseDomains use_dom...`
  - `serialize_config_files` (function, line 708) `static int serialize_config_files(FILE *f, const char *prefix, const char *main_config, char * co...`
  - `STRV_FOREACH` (function, line 719) `STRV_FOREACH(d, dropins)`
  - `link_save` (function, line 732) `static int link_save(Link *link)`
  - `link_dirty` (function, line 987) `void link_dirty(Link *link)`
  - `link_clean` (function, line 1013) `void link_clean(Link *link)`
  - `link_save_and_clean_full` (function, line 1022) `int link_save_and_clean_full(Link *link, bool also_save_manager)`
  - `manager_clean_all` (function, line 1039) `int manager_clean_all(Manager *manager)`
  - `SET_FOREACH` (function, line 1053) `SET_FOREACH(link, manager->dirty_links)`
  - `assert` (function, line 35) `assert(s);`
  - `CLEANUP_ARRAY` (function, line 139) `CLEANUP_ARRAY(dot_servers, n, in_addr_full_array_free);`
  - `fprintf` (function, line 440) `fprintf(f, "# This is private data. Do not parse.\n" "OPER_STATE=%s\n" "CARRIER_STATE=%s\n" "ADDRESS_STATE=%s\n" "IPV4_ADDRESS_STATE=%s\n" "IPV6_ADDRESS_STATE=%s\n", operstate_str, carrier_state_str, `
  - `ordered_set_print` (function, line 453) `ordered_set_print(f, "DNS=", dns);`
  - `fputs` (function, line 528) `fputs(prefix, f);`
  - `fputc` (function, line 537) `fputc('\n', f);`
  - `fputstrv` (function, line 585) `fputstrv(f, addresses, NULL, space);`
  - `ORDERED_SET_FOREACH` (function, line 677) `ORDERED_SET_FOREACH(p, static_domains) fputs_with_separator(f, p, NULL, &space);`
  - `fputs_with_separator` (function, line 725) `fputs_with_separator(f, escaped, ":", &space);`
  - `link_required_operstate_for_online` (function, line 789) `link_required_operstate_for_online(link, &st);`
  - `link_ref` (function, line 1010) `link_ref(link);`
  - `link_unref` (function, line 1019) `link_unref(set_remove(link->manager->dirty_links, link));`
  - `RET_GATHER` (function, line 1049) `RET_GATHER(ret, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/override/net/if.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/network-internal.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-link.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-ntp.h`, `src/network/networkd-state-file.h`, `src/network/networkd-wwan.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp6-lease.h`

## src/network/networkd-state-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_save_and_clean` (function, line 9) `static inline int link_save_and_clean(Link *link)`
  - `link_dirty` (function, line 5) `void link_dirty(Link *link);`
  - `link_clean` (function, line 7) `void link_clean(Link *link);`
  - `link_save_and_clean_full` (function, line 8) `int link_save_and_clean_full(Link *link, bool also_save_manager);`
  - `manager_save` (function, line 12) `int manager_save(Manager *m);`
  - `manager_clean_all` (function, line 14) `int manager_clean_all(Manager *manager);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-state-file.c`

## src/network/networkd-sysctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sysctl_monitor_bpf_free` (function, line 35) `static struct sysctl_monitor_bpf* sysctl_monitor_bpf_free(struct sysctl_monitor_bpf *obj)`
  - `sysctl_event_handler` (function, line 42) `static int sysctl_event_handler(void *ctx, void *data, size_t data_sz)`
  - `on_ringbuf_io` (function, line 89) `static int on_ringbuf_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_install_sysctl_monitor` (function, line 100) `int manager_install_sysctl_monitor(Manager *manager)`
  - `manager_remove_sysctl_monitor` (function, line 166) `void manager_remove_sysctl_monitor(Manager *manager)`
  - `link_clear_sysctl_shadows` (function, line 177) `int link_clear_sysctl_shadows(Link *link)`
  - `HASHMAP_FOREACH_KEY` (function, line 192) `HASHMAP_FOREACH_KEY(value, key, link->manager->sysctl_shadow)
                if (path_startswith...`
  - `manager_set_ip_forwarding` (function, line 203) `static void manager_set_ip_forwarding(Manager *manager, int family)`
  - `manager_set_sysctl` (function, line 229) `void manager_set_sysctl(Manager *manager)`
  - `link_is_configured_for_family` (function, line 237) `static bool link_is_configured_for_family(Link *link, int family)`
  - `link_update_ipv6_sysctl` (function, line 258) `static int link_update_ipv6_sysctl(Link *link)`
  - `link_set_proxy_arp` (function, line 271) `static int link_set_proxy_arp(Link *link)`
  - `link_set_proxy_arp_pvlan` (function, line 284) `static int link_set_proxy_arp_pvlan(Link *link)`
  - `link_get_ip_forwarding` (function, line 297) `int link_get_ip_forwarding(Link *link, int family)`
  - `link_set_ip_forwarding_impl` (function, line 320) `static int link_set_ip_forwarding_impl(Link *link, int family)`
  - `link_reapply_ip_forwarding` (function, line 342) `static int link_reapply_ip_forwarding(Link *link, int family)`
  - `link_set_ip_forwarding` (function, line 368) `static int link_set_ip_forwarding(Link *link, int family)`
  - `HASHMAP_FOREACH` (function, line 391) `HASHMAP_FOREACH(other, link->manager->links_by_index)`
  - `link_set_ipv4_rp_filter` (function, line 403) `static int link_set_ipv4_rp_filter(Link *link)`
  - `link_set_ipv4_force_igmp_version` (function, line 416) `static int link_set_ipv4_force_igmp_version(Link *link)`
  - `link_set_ipv6_privacy_extensions` (function, line 428) `static int link_set_ipv6_privacy_extensions(Link *link)`
  - `link_set_ipv6_accept_ra` (function, line 448) `static int link_set_ipv6_accept_ra(Link *link)`
  - `link_set_ipv6_dad_transmits` (function, line 458) `static int link_set_ipv6_dad_transmits(Link *link)`
  - `link_set_ipv6_hop_limit` (function, line 471) `static int link_set_ipv6_hop_limit(Link *link)`
  - `link_set_ipv6_retransmission_time` (function, line 484) `static int link_set_ipv6_retransmission_time(Link *link)`
  - `link_set_ipv6_proxy_ndp` (function, line 503) `static int link_set_ipv6_proxy_ndp(Link *link)`
  - `link_set_ipv6_mtu` (function, line 520) `int link_set_ipv6_mtu(Link *link, int log_level)`
  - `link_set_ipv6_mtu_async_impl` (function, line 563) `static int link_set_ipv6_mtu_async_impl(Link *link)`
  - `ipv6_mtu_wait_synced_handler` (function, line 626) `static int ipv6_mtu_wait_synced_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `link_set_ipv6_mtu_async` (function, line 631) `int link_set_ipv6_mtu_async(Link *link)`
  - `link_set_ipv4_accept_local` (function, line 638) `static int link_set_ipv4_accept_local(Link *link)`
  - `link_set_ipv4_route_localnet` (function, line 651) `static int link_set_ipv4_route_localnet(Link *link)`
  - `link_set_ipv4_promote_secondaries` (function, line 664) `static int link_set_ipv4_promote_secondaries(Link *link)`
  - `link_set_mpls_input` (function, line 679) `static int link_set_mpls_input(Link *link)`
  - `link_set_sysctl` (function, line 692) `int link_set_sysctl(Link *link)`
  - `config_parse_ip_forward_deprecated` (function, line 791) `int config_parse_ip_forward_deprecated(
                const char *unit,
                const c...`
  - `sysctl_monitor_bpf__destroy` (function, line 37) `sysctl_monitor_bpf__destroy(obj);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 40) `DEFINE_TRIVIAL_CLEANUP_FUNC(struct sysctl_monitor_bpf *, sysctl_monitor_bpf_free);`
  - `log_warning_errno` (function, line 58) `log_warning_errno(we->errorcode, "Sysctl monitor BPF returned error: %m");`
  - `log_oom_warning` (function, line 64) `log_oom_warning();`
  - `assert` (function, line 108) `assert(manager);`
  - `assert_se` (function, line 195) `assert_se(hashmap_remove_value(link->manager->sysctl_shadow, key, value));`
  - `free` (function, line 196) `free(key);`
  - `sysctl_write_ip_property_boolean` (function, line 268) `return sysctl_write_ip_property_boolean(AF_INET6, link->ifname, "disable_ipv6", false, manager_get_sysctl_shadow(link->manager));`
  - `ndisc_flush` (function, line 362) `ndisc_flush(link);`
  - `log_link_notice` (function, line 384) `log_link_notice(link, "IPMasquerade= is enabled on the interface, enabling the global IPv6Forwarding= setting, which may affect NDisc and DHCPv6 client on other interfaces.");`
  - `sysctl_write_ip_property_int` (function, line 413) `return sysctl_write_ip_property_int(AF_INET, link->ifname, "rp_filter", link->network->ipv4_rp_filter, manager_get_sysctl_shadow(link->manager));`
  - `sysctl_write_ip_property` (function, line 455) `return sysctl_write_ip_property(AF_INET6, link->ifname, "accept_ra", "0", manager_get_sysctl_shadow(link->manager));`
  - `sysctl_write_ip_neighbor_property_uint32` (function, line 500) `return sysctl_write_ip_neighbor_property_uint32(AF_INET6, link->ifname, "retrans_time_ms", retrans_time_ms, manager_get_sysctl_shadow(link->manager));`
  - `log_link_debug` (function, line 535) `log_link_debug(link, "Waiting for IPv6 MTU is synced to link MTU, delaying to set IPv6 MTU.");`
  - `log_link_full` (function, line 549) `log_link_full(link, log_level, "Reducing requested IPv6 MTU %"PRIu32" to the interface's maximum MTU %"PRIu32".", mtu, link->max_mtu);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 778) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(ipv6_privacy_extensions, IPv6PrivacyExtensions, IPV6_PRIVACY_EXTENSIONS_YES);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 788) `DEFINE_STRING_TABLE_LOOKUP(ip_reverse_path_filter, IPReversePathFilter);`
  - `log_syntax` (function, line 805) `log_syntax(unit, LOG_WARNING, filename, line, 0, "IPForward= setting is deprecated. " "Please use IPv4Forwarding= and/or IPv6Forwarding= in networkd.conf for global setting, " "and the same settings i`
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
  - `manager_set_sysctl` (function, line 34) `void manager_set_sysctl(Manager *manager);`
  - `link_get_ip_forwarding` (function, line 36) `int link_get_ip_forwarding(Link *link, int family);`
  - `link_set_sysctl` (function, line 38) `int link_set_sysctl(Link *link);`
  - `link_set_ipv6_mtu` (function, line 39) `int link_set_ipv6_mtu(Link *link, int log_level);`
  - `link_set_ipv6_mtu_async` (function, line 40) `int link_set_ipv6_mtu_async(Link *link);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 41) `DECLARE_STRING_TABLE_LOOKUP(ipv6_privacy_extensions, IPv6PrivacyExtensions);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 45) `CONFIG_PARSER_PROTOTYPE(config_parse_ipv6_privacy_extensions);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.h`, `src/network/networkd-sysctl.c`, `src/network/test-network-tables.c`

## src/network/networkd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `network_config_state_to_string_alloc` (function, line 32) `int network_config_state_to_string_alloc(NetworkConfigState s, char **ret)`
  - `link_local_address_family_from_string` (function, line 103) `AddressFamily link_local_address_family_from_string(const char *s)`
  - `link_should_mark_config` (function, line 119) `bool link_should_mark_config(Link *link, bool only_static, NetworkConfigSource source, uint8_t pr...`
  - `config_parse_ip_masquerade` (function, line 155) `int config_parse_ip_masquerade(
                const char *unit,
                const char *fil...`
  - `config_parse_mud_url` (function, line 198) `int config_parse_mud_url(
                const char *unit,
                const char *filename,...`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 30) `DEFINE_STRING_TABLE_LOOKUP(network_config_source, NetworkConfigSource);`
  - `assert` (function, line 42) `assert(ret);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 101) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(address_family, AddressFamily, ADDRESS_FAMILY_YES);`
  - `address_family_from_string` (function, line 109) `return address_family_from_string(s);`
  - `log_syntax` (function, line 190) `log_syntax(unit, LOG_WARNING, filename, line, a, "Failed to parse IPMasquerade= setting, ignoring assignment: %s", rvalue);`
  - `free_and_replace` (function, line 236) `return free_and_replace(*url, unescaped);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/escape.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/rtnetlink.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/web-util.h`

## src/network/networkd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetworkConfigSource` (enum, line 8)
  - `NetworkConfigState` (enum, line 22)
  - `sec_to_usec` (function, line 31) `static inline usec_t sec_to_usec(uint32_t sec, usec_t timestamp_usec)`
  - `sec16_to_usec` (function, line 38) `static inline usec_t sec16_to_usec(uint16_t sec, usec_t timestamp_usec)`
  - `usec_to_sec` (function, line 42) `static inline uint32_t usec_to_sec(usec_t usec, usec_t now_usec)`
  - `usec_add` (function, line 36) `usec_add(timestamp_usec, sec * USEC_PER_SEC);`
  - `MIN` (function, line 44) `return MIN(DIV_ROUND_UP(usec_sub_unsigned(usec, now_usec), USEC_PER_SEC), UINT32_MAX);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 46) `CONFIG_PARSER_PROTOTYPE(config_parse_link_local_address_family);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 50) `DECLARE_STRING_TABLE_LOOKUP(network_config_source, NetworkConfigSource);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (function, line 52) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK(network_config_state, NetworkConfigState);`
  - `assert` (function, line 61) `assert(t);`
  - `FLAGS_SET` (function, line 87) `return FLAGS_SET(t->state, NETWORK_CONFIG_STATE_REQUESTING);`
  - `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 128) `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING(link_local_address_family, AddressFamily);`
  - `link_should_mark_config` (function, line 140) `bool link_should_mark_config(Link *link, bool only_static, NetworkConfigSource source, uint8_t protocol);`
  - `log_link_full_errno` (function, line 155) `log_link_full_errno(link_u, level_u, error_u, format ": %s%s %m", ##__VA_ARGS__, \ error_msg, error_msg[length - 1] == '.' ? "" : ".") : \ log_link_full_errno(link_u, level_u, error_u, format ": %m", `
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (macro, line 54) `#define DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(type, name)`
  - `_log_link_message_full_errno` (macro, line 142) `#define _log_link_message_full_errno(link, link_u, message, error_msg, length, level, level_u, error, error_u, format, ...)`
  - `log_link_message_full_errno` (macro, line 159) `#define log_link_message_full_errno(link, message, level, error, format, ...)`
  - `log_link_message_error_errno` (macro, line 163) `#define log_link_message_error_errno(link, m, err, fmt, ...)`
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
  - `link_metric_build_json` (function, line 18) `static int link_metric_build_json(
                MetricFamilyContext *context,
                ...`
  - `HASHMAP_FOREACH` (function, line 30) `HASHMAP_FOREACH(link, manager->links_by_index)`
  - `link_get_address_state` (function, line 39) `static const char* link_get_address_state(const Link *l)`
  - `link_get_admin_state` (function, line 43) `static const char* link_get_admin_state(const Link *l)`
  - `link_get_carrier_state` (function, line 47) `static const char* link_get_carrier_state(const Link *l)`
  - `link_get_ipv4_address_state` (function, line 51) `static const char* link_get_ipv4_address_state(const Link *l)`
  - `link_get_ipv6_address_state` (function, line 55) `static const char* link_get_ipv6_address_state(const Link *l)`
  - `link_get_oper_state` (function, line 59) `static const char* link_get_oper_state(const Link *l)`
  - `link_address_state_build_json` (function, line 63) `static int link_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_admin_state_build_json` (function, line 67) `static int link_admin_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_carrier_state_build_json` (function, line 71) `static int link_carrier_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_ipv4_address_state_build_json` (function, line 75) `static int link_ipv4_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_ipv6_address_state_build_json` (function, line 79) `static int link_ipv6_address_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `link_oper_state_build_json` (function, line 83) `static int link_oper_state_build_json(MetricFamilyContext *ctx, void *userdata)`
  - `managed_interfaces_build_json` (function, line 87) `static int managed_interfaces_build_json(MetricFamilyContext *context, void *userdata)`
  - `vl_method_metrics_describe` (function, line 148) `static int vl_method_metrics_describe(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_metrics_list` (function, line 152) `static int vl_method_metrics_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `manager_varlink_metrics_init` (function, line 156) `int manager_varlink_metrics_init(Manager *m, int fd)`
  - `assert` (function, line 27) `assert(context);`
  - `link_address_state_to_string` (function, line 41) `return link_address_state_to_string(ASSERT_PTR(l)->address_state);`
  - `link_state_to_string` (function, line 45) `return link_state_to_string(ASSERT_PTR(l)->state);`
  - `link_carrier_state_to_string` (function, line 49) `return link_carrier_state_to_string(ASSERT_PTR(l)->carrier_state);`
  - `link_operstate_to_string` (function, line 61) `return link_operstate_to_string(ASSERT_PTR(l)->operstate);`
  - `metric_build_send_unsigned` (function, line 98) `return metric_build_send_unsigned(context, /* object= */ NULL, count, /* fields= */ NULL);`
  - `metrics_method_describe` (function, line 150) `return metrics_method_describe(network_metric_family_table, link, parameters, flags, userdata);`
  - `metrics_method_list` (function, line 154) `return metrics_method_list(network_metric_family_table, link, parameters, flags, userdata);`
  - `log_debug` (function, line 167) `log_debug("systemd-networkd-varlink-metrics.socket seems to be disabled, not installing metrics varlink server.");`
  - `log_warning_errno` (function, line 189) `log_warning_errno(r, "Failed to bind to metrics varlink socket, ignoring: %m");`
  - `TAKE_FD` (function, line 196) `TAKE_FD(fd_close);`
  - `METRIC_IO_SYSTEMD_NETWORK_PREFIX` (macro, line 14) `#define METRIC_IO_SYSTEMD_NETWORK_PREFIX`
- Depends on: `src/basic/argv-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-varlink-metrics.h`, `src/shared/metrics.h`, `src/systemd/sd-varlink.h`

## src/network/networkd-varlink-metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_metrics_init` (function, line 5) `int manager_varlink_metrics_init(Manager *m, int fd);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-varlink-metrics.c`

## src/network/networkd-wifi.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_wlan_interface` (function, line 17) `int link_get_wlan_interface(Link *link)`
  - `manager_genl_process_nl80211_config` (function, line 42) `int manager_genl_process_nl80211_config(sd_netlink *genl, sd_netlink_message *message, Manager *m...`
  - `manager_genl_process_nl80211_mlme` (function, line 172) `int manager_genl_process_nl80211_mlme(sd_netlink *genl, sd_netlink_message *message, Manager *man...`
  - `assert` (function, line 21) `assert(link);`
  - `log_link_debug` (function, line 36) `log_link_debug(link, "No reply received to request for information about wifi interface, ignoring.");`
  - `log_debug_errno` (function, line 66) `log_debug_errno(r, "nl80211: failed to determine genl family, ignoring: %m");`
  - `log_debug` (function, line 70) `log_debug("nl80211: received message of unexpected genl family '%s', ignoring.", family);`
  - `set_remove` (function, line 109) `set_remove(manager->new_wlan_ifindices, INT_TO_PTR(ifindex));`
  - `log_link_debug_errno` (function, line 116) `log_link_debug_errno(link, r, "nl80211: received %s(%u) message without valid interface name, ignoring: %m", strna(nl80211_cmd_to_string(cmd)), cmd);`
  - `free_and_replace` (function, line 158) `free_and_replace(link->ssid, ssid);`
  - `assert_not_reached` (function, line 165) `default: assert_not_reached();`
  - `log_link_warning_errno` (function, line 279) `log_link_warning_errno(link, r, "Failed to update wireless LAN interface: %m");`
  - `link_enter_failed` (function, line 280) `link_enter_failed(link);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/uapi/linux/nl80211.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wifi.h`, `src/network/networkd-wiphy.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-wifi.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_genl_process_nl80211_config` (function, line 5) `int manager_genl_process_nl80211_config(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `manager_genl_process_nl80211_mlme` (function, line 7) `int manager_genl_process_nl80211_mlme(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `link_get_wlan_interface` (function, line 8) `int link_get_wlan_interface(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-wifi.c`

## src/network/networkd-wiphy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wiphy_free` (function, line 20) `static Wiphy* wiphy_free(Wiphy *w)`
  - `wiphy_new` (function, line 44) `static int wiphy_new(Manager *manager, sd_netlink_message *message, Wiphy **ret)`
  - `wiphy_get_by_index` (function, line 88) `int wiphy_get_by_index(Manager *manager, uint32_t index, Wiphy **ret)`
  - `wiphy_get_by_name` (function, line 103) `int wiphy_get_by_name(Manager *manager, const char *name, Wiphy **ret)`
  - `link_get_wiphy` (function, line 119) `static int link_get_wiphy(Link *link, Wiphy **ret)`
  - `rfkill_get_state` (function, line 154) `static int rfkill_get_state(sd_device *dev)`
  - `wiphy_rfkilled` (function, line 177) `static int wiphy_rfkilled(Wiphy *w)`
  - `link_rfkilled` (function, line 221) `int link_rfkilled(Link *link)`
  - `wiphy_update_name` (function, line 236) `static int wiphy_update_name(Wiphy *w, sd_netlink_message *message)`
  - `wiphy_update_device` (function, line 268) `static int wiphy_update_device(Wiphy *w)`
  - `wiphy_update_rfkill` (function, line 295) `static int wiphy_update_rfkill(Wiphy *w)`
  - `wiphy_update` (function, line 346) `static int wiphy_update(Wiphy *w)`
  - `manager_genl_process_nl80211_wiphy` (function, line 366) `int manager_genl_process_nl80211_wiphy(sd_netlink *genl, sd_netlink_message *message, Manager *ma...`
  - `manager_udev_process_wiphy` (function, line 452) `int manager_udev_process_wiphy(Manager *m, sd_device *device, sd_device_action_t action)`
  - `manager_udev_process_rfkill` (function, line 474) `int manager_udev_process_rfkill(Manager *m, sd_device *device, sd_device_action_t action)`
  - `hashmap_remove_value` (function, line 26) `hashmap_remove_value(w->manager->wiphy_by_index, UINT32_TO_PTR(w->index), w);`
  - `sd_device_unref` (function, line 30) `sd_device_unref(w->dev);`
  - `free` (function, line 33) `free(w->name);`
  - `mfree` (function, line 35) `return mfree(w);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 37) `DEFINE_TRIVIAL_CLEANUP_FUNC(Wiphy*, wiphy_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 39) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( wiphy_hash_ops, void, trivial_hash_func, trivial_compare_func, Wiphy, wiphy_free);`
  - `assert` (function, line 50) `assert(manager);`
  - `log_wiphy_debug` (function, line 79) `log_wiphy_debug(w, "Saved new wiphy: index=%"PRIu32, w->index);`
  - `TAKE_PTR` (function, line 84) `TAKE_PTR(w);`
  - `device_clear_sysattr_cache` (function, line 161) `device_clear_sysattr_cache(dev);`
  - `assert_not_reached` (function, line 214) `default: assert_not_reached();`
  - `log_debug_errno` (function, line 388) `log_debug_errno(r, "nl80211: failed to determine genl family, ignoring: %m");`
  - `log_debug` (function, line 392) `log_debug("nl80211: Received message of unexpected genl family '%s', ignoring.", family);`
  - `log_warning_errno` (function, line 416) `log_warning_errno(r, "Failed to save new wiphy, ignoring: %m");`
  - `log_wiphy_warning_errno` (function, line 422) `log_wiphy_warning_errno(w, r, "Failed to update wiphy name, ignoring: %m");`
  - `log_device_debug_errno` (function, line 468) `log_device_debug_errno(device, r, "Failed to get Wiphy object, ignoring: %m");`
  - `device_unref_and_replace` (function, line 471) `return device_unref_and_replace(w->dev, action == SD_DEVICE_REMOVE ? NULL : device);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wiphy.h`, `src/shared/udev-util.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/networkd-wiphy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Wiphy` (struct, line 16)
  - `RFKillState` (enum, line 7)
  - `wiphy_get_by_index` (function, line 26) `int wiphy_get_by_index(Manager *manager, uint32_t index, Wiphy **ret);`
  - `wiphy_get_by_name` (function, line 28) `int wiphy_get_by_name(Manager *manager, const char *name, Wiphy **ret);`
  - `link_rfkilled` (function, line 29) `int link_rfkilled(Link *link);`
  - `manager_genl_process_nl80211_wiphy` (function, line 31) `int manager_genl_process_nl80211_wiphy(sd_netlink *genl, sd_netlink_message *message, Manager *manager);`
  - `manager_udev_process_wiphy` (function, line 33) `int manager_udev_process_wiphy(Manager *m, sd_device *device, sd_device_action_t action);`
  - `manager_udev_process_rfkill` (function, line 34) `int manager_udev_process_rfkill(Manager *m, sd_device *device, sd_device_action_t action);`
  - `log_interface_full_errno_zerook` (function, line 39) `log_interface_full_errno_zerook(_w ? _w->name : NULL, level, error, __VA_ARGS__);`
  - `ASSERT_NON_ZERO` (function, line 45) `ASSERT_NON_ZERO(_error);`
  - `log_wiphy_full_errno_zerook` (function, line 46) `log_wiphy_full_errno_zerook(w, level, _error, __VA_ARGS__);`
  - `log_wiphy_full_errno_zerook` (macro, line 35) `#define log_wiphy_full_errno_zerook(w, level, error, ...)`
  - `log_wiphy_full_errno` (macro, line 41) `#define log_wiphy_full_errno(w, level, error, ...)`
  - `log_wiphy_full` (macro, line 48) `#define log_wiphy_full(w, level, ...)`
  - `log_wiphy_debug` (macro, line 50) `#define log_wiphy_debug(w, ...)`
  - `log_wiphy_info` (macro, line 52) `#define log_wiphy_info(w, ...)`
  - `log_wiphy_notice` (macro, line 53) `#define log_wiphy_notice(w, ...)`
  - `log_wiphy_warning` (macro, line 54) `#define log_wiphy_warning(w, ...)`
  - `log_wiphy_error` (macro, line 55) `#define log_wiphy_error(w, ...)`
  - `log_wiphy_debug_errno` (macro, line 56) `#define log_wiphy_debug_errno(w, error, ...)`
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
  - `map_name` (function, line 75) `static int map_name(
                sd_bus *bus,
                const char *member,
           ...`
  - `map_dns` (function, line 102) `static int map_dns(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_in_addr` (function, line 131) `static int map_in_addr(
                sd_bus *bus,
                const char *member,
        ...`
  - `map_in4` (function, line 153) `static int map_in4(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_in6` (function, line 163) `static int map_in6(
                sd_bus *bus,
                const char *member,
            ...`
  - `map_prefixlen` (function, line 173) `static int map_prefixlen(
                sd_bus *bus,
                const char *member,
      ...`
  - `map_prefixlen4` (function, line 201) `static int map_prefixlen4(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_prefixlen6` (function, line 211) `static int map_prefixlen6(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_ip4_config` (function, line 221) `static int map_ip4_config(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_ip6_config` (function, line 251) `static int map_ip6_config(
                sd_bus *bus,
                const char *member,
     ...`
  - `map_properties` (function, line 281) `static int map_properties(
                sd_bus *bus,
                const char *member,
     ...`
  - `bus_message_contains_properties` (function, line 296) `static int bus_message_contains_properties(
                sd_bus_message *m,
                co...`
  - `bearer_get_all_handler` (function, line 347) `static int bearer_get_all_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `bearer_initialize` (function, line 426) `static int bearer_initialize(Bearer *b)`
  - `bearer_new_and_initialize` (function, line 452) `static int bearer_new_and_initialize(Modem *modem, const char *path)`
  - `modem_connect_handler` (function, line 475) `static int modem_connect_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `bus_call_method_async_props` (function, line 508) `static int bus_call_method_async_props(
                sd_bus *bus,
                sd_bus_slot ...`
  - `modem_simple_connect` (function, line 586) `static void modem_simple_connect(Modem *modem)`
  - `modem_simple_disconnect` (function, line 639) `static void modem_simple_disconnect(Modem *modem)`
  - `on_periodic_timer` (function, line 661) `static int on_periodic_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 671) `HASHMAP_FOREACH(modem, manager->modems_by_path)`
  - `reset_timer` (function, line 696) `static int reset_timer(Manager *m, sd_event *e, sd_event_source **s)`
  - `setup_periodic_timer` (function, line 710) `static int setup_periodic_timer(Manager *m, sd_event *event)`
  - `link_modem_reconfigure` (function, line 724) `int link_modem_reconfigure(Link *link)`
  - `modem_on_state_change` (function, line 747) `static int modem_on_state_change(
                Modem *modem,
                MMModemState old_...`
  - `bearer_properties_changed_handler` (function, line 793) `static int bearer_properties_changed_handler(
                sd_bus_message *message,
          ...`
  - `modem_map_bearers` (function, line 829) `static int modem_map_bearers(
                sd_bus *bus,
                const char *member,
  ...`
  - `STRV_FOREACH` (function, line 844) `STRV_FOREACH(path, paths)`
  - `modem_map_ports` (function, line 852) `static int modem_map_ports(
                sd_bus *bus,
                const char *member,
    ...`
  - `modem_properties_changed_signal` (function, line 883) `static int modem_properties_changed_signal(
                sd_bus_message *message,
            ...`
  - `modem_properties_changed_installed` (function, line 938) `static int modem_properties_changed_installed(
                sd_bus_message *message,
         ...`
  - `modem_match_properties_changed` (function, line 952) `static int modem_match_properties_changed(Modem *modem, const char *path)`
  - `modem_add` (function, line 969) `static int modem_add(Manager *m, const char *path, sd_bus_message *message, sd_bus_error *ret_error)`
  - `modem_remove` (function, line 1003) `static void modem_remove(Manager *m, const char *path)`
  - `enumerate_modems_handler` (function, line 1015) `static int enumerate_modems_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_er...`
  - `enumerate_modems` (function, line 1081) `static int enumerate_modems(Manager *manager)`
  - `interface_add_remove_signal` (function, line 1106) `static int interface_add_remove_signal(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `name_owner_changed_signal` (function, line 1131) `static int name_owner_changed_signal(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_match_mm_signals` (function, line 1159) `int manager_match_mm_signals(Manager *manager)`
  - `list_names_handler` (function, line 1222) `static int list_names_handler(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `manager_notify_mm_bus_connected` (function, line 1245) `int manager_notify_mm_bus_connected(Manager *m)`
  - `assert` (function, line 86) `assert(m);`
  - `bearer_set_name` (function, line 99) `return bearer_set_name(b, s);`
  - `in_addr_from_string` (function, line 150) `return in_addr_from_string(family, s, addr);`
  - `bus_message_map_all_properties` (function, line 248) `return bus_message_map_all_properties(m, map, /* flags= */ 0, error, userdata);`
  - `log_full_errno` (function, line 375) `log_full_errno(removed ? LOG_DEBUG : LOG_WARNING, r, "Could not get properties of bearer \"%s\": %s", b->path, bus_error_message(e, r));`
  - `bearer_drop` (function, line 378) `bearer_drop(b);`
  - `bearer_update_link` (function, line 423) `return bearer_update_link(b);`
  - `log_warning_errno` (function, line 465) `return log_warning_errno(r, "Failed to allocate new bearer \"%s\": %m", path);`
  - `TAKE_PTR` (function, line 471) `TAKE_PTR(b);`
  - `log_error_errno` (function, line 487) `log_error_errno(r, "Could not connect modem %s %s: %s", modem->manufacturer, modem->model, bus_error_message(e, r));`
  - `log_debug_errno` (function, line 499) `log_debug_errno(r, "Received connection of %s %s from ModemManager, but bearer not found, ignoring: %m", modem->manufacturer, modem->model);`
  - `log_debug` (function, line 503) `log_debug("ModemManager: %s %s connected, bearer is at %s", modem->manufacturer, modem->model, new_bearer);`
  - `sd_bus_call_async` (function, line 583) `return sd_bus_call_async(bus, slot, m, callback, userdata, 0);`
  - `log_info` (function, line 620) `log_info("ModemManager: starting simple connect on %s %s interface %s", modem->manufacturer, modem->model, modem->port_name);`
  - `to` (function, line 632) `* If we failed to (re)start the connection now then rely on the periodic * timer and wait when it retries the connection attempt. */ if (r < 0) log_warning_errno(r, "Could not start modem connection %`
  - `event_reset_time_relative` (function, line 698) `return event_reset_time_relative( e, s, CLOCK_MONOTONIC, RECONNECT_TIMEOUT_USEC, /* accuracy= */ 0, on_periodic_timer, m, /* priority= */ 0, "modem-periodic-timer-event-source", /* force_reset= */ fal`
  - `sd_event_source_set_floating` (function, line 721) `return sd_event_source_set_floating(s, true);`
  - `log_error` (function, line 768) `log_error("ModemManager: cannot schedule reconnect for %s %s, modem is in failed state: %s", modem->manufacturer, modem->model, modem->state_fail_reason < __MM_MODEM_STATE_FAILED_REASON_MAX ? modem_st`
  - `modem_free` (function, line 1013) `modem_free(modem);`
  - `bus_log_parse_error` (function, line 1143) `bus_log_parse_error(r);`
  - `hashmap_clear` (function, line 1154) `hashmap_clear(manager->modems_by_path);`
  - `RECONNECT_TIMEOUT_USEC` (macro, line 64) `#define RECONNECT_TIMEOUT_USEC`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-event/event-util.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-wwan-bus.h`, `src/network/networkd-wwan.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`

## src/network/networkd-wwan-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 3) `typedef struct Manager Manager;`
  - `Link` (type_alias, line 5) `typedef struct Link Link;`
  - `manager_notify_mm_bus_connected` (function, line 85) `int manager_notify_mm_bus_connected(Manager *manager);`
  - `manager_match_mm_signals` (function, line 87) `int manager_match_mm_signals(Manager *manager);`
  - `link_modem_reconfigure` (function, line 88) `int link_modem_reconfigure(Link *link);`
- Imported by: `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.h`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.h`

## src/network/networkd-wwan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bearer_free` (function, line 22) `Bearer* bearer_free(Bearer *b)`
  - `bearer_new` (function, line 52) `int bearer_new(Modem *modem, const char *path, Bearer **ret)`
  - `bearer_set_name` (function, line 86) `int bearer_set_name(Bearer *b, const char *name)`
  - `bearer_get_by_path` (function, line 128) `int bearer_get_by_path(Manager *manager, const char *path, Modem **ret_modem, Bearer **ret_bearer)`
  - `HASHMAP_FOREACH` (function, line 135) `HASHMAP_FOREACH(modem, manager->modems_by_path)`
  - `modem_free` (function, line 150) `Modem* modem_free(Modem *modem)`
  - `modem_new` (function, line 180) `int modem_new(Manager *m, const char *path, Modem **ret)`
  - `modem_get_by_path` (function, line 215) `int modem_get_by_path(Manager *m, const char *path, Modem **ret)`
  - `link_get_modem` (function, line 231) `int link_get_modem(Link *link, Modem **ret)`
  - `HASHMAP_FOREACH` (function, line 238) `HASHMAP_FOREACH(modem, link->manager->modems_by_path)
                if (modem->port_name && str...`
  - `link_get_bearer` (function, line 247) `int link_get_bearer(Link *link, Bearer **ret)`
  - `HASHMAP_FOREACH` (function, line 254) `HASHMAP_FOREACH(modem, link->manager->modems_by_path)`
  - `link_dhcp_enabled_by_bearer` (function, line 269) `int link_dhcp_enabled_by_bearer(Link *link, int family)`
  - `bearer_address_handler` (function, line 289) `static int bearer_address_handler(
                sd_netlink *rtnl,
                sd_netlink_m...`
  - `link_request_bearer_address` (function, line 312) `static int link_request_bearer_address(
                Link *link,
                int family,
 ...`
  - `bearer_route_handler` (function, line 351) `static int bearer_route_handler(
                sd_netlink *rtnl,
                sd_netlink_mes...`
  - `link_request_bearer_route` (function, line 374) `static int link_request_bearer_route(
                Link *link,
                int family,
   ...`
  - `link_apply_bearer_impl` (function, line 423) `static int link_apply_bearer_impl(Link *link, Bearer *b)`
  - `SET_FOREACH` (function, line 435) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 441) `SET_FOREACH(route, link->manager->routes)`
  - `SET_FOREACH` (function, line 510) `SET_FOREACH(address, link->addresses)`
  - `SET_FOREACH` (function, line 521) `SET_FOREACH(route, link->manager->routes)`
  - `link_apply_bearer` (function, line 547) `int link_apply_bearer(Link *link)`
  - `bearer_update_link` (function, line 562) `int bearer_update_link(Bearer *b)`
  - `bearer_drop` (function, line 597) `void bearer_drop(Bearer *b)`
  - `config_parse_mm_route_metric` (function, line 608) `int config_parse_mm_route_metric(
                const char *unit,
                const char *f...`
  - `config_parse_mm_allowed_auth` (function, line 640) `int config_parse_mm_allowed_auth(
                const char *unit,
                const char *f...`
  - `FOREACH_ELEMENT` (function, line 686) `FOREACH_ELEMENT(i, allowed_auth_map)
                        if (streq(auth, i->str))`
  - `config_parse_mm_ip_family` (function, line 698) `int config_parse_mm_ip_family(
                const char *unit,
                const char *file...`
  - `FOREACH_ELEMENT` (function, line 730) `FOREACH_ELEMENT(i, ip_family_map)
                if (streq(rvalue, i->str))`
  - `sd_bus_slot_unref` (function, line 33) `sd_bus_slot_unref(b->slot_getall);`
  - `free` (function, line 35) `free(b->path);`
  - `in_addr_full_array_free` (function, line 39) `in_addr_full_array_free(b->dns, b->n_dns);`
  - `mfree` (function, line 41) `return mfree(b);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 44) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( bearer_hash_ops, char, string_hash_func, string_compare_func, Bearer, bearer_free);`
  - `assert` (function, line 57) `assert(modem);`
  - `TAKE_PTR` (function, line 83) `TAKE_PTR(b);`
  - `hashmap_remove_value` (function, line 122) `hashmap_remove_value(old->modem->bearers_by_name, name, old);`
  - `hashmap_ensure_put` (function, line 125) `return hashmap_ensure_put(&b->modem->bearers_by_name, &bearer_hash_ops, b->name, b);`
  - `hashmap_free` (function, line 154) `hashmap_free(modem->bearers_by_name);`
  - `link_check_ready` (function, line 307) `link_check_ready(link);`
  - `address_unmark` (function, line 341) `else address_unmark(existing);`
  - `route_unmark` (function, line 414) `else route_unmark(existing);`
  - `address_mark` (function, line 438) `address_mark(address);`
  - `route_mark` (function, line 445) `route_mark(route);`
  - `log_syntax_parse_error` (function, line 736) `return log_syntax_parse_error(unit, filename, line, -EINVAL, lvalue, rvalue);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/network/networkd-address.h`, `src/network/networkd-dhcp4.h`, `src/network/networkd-dhcp6.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-ndisc.h`, `src/network/networkd-route.h`, `src/network/networkd-setlink.h`, `src/network/networkd-wwan.h`, `src/shared/bus-util.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-ndisc.h`

## src/network/networkd-wwan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bearer` (struct, line 11)
  - `Modem` (struct, line 38)
  - `Modem` (type_alias, line 8) `typedef struct Modem Modem;`
  - `bearer_new` (function, line 57) `int bearer_new(Modem *modem, const char *path, Bearer **ret);`
  - `bearer_free` (function, line 59) `Bearer* bearer_free(Bearer *b);`
  - `bearer_set_name` (function, line 61) `int bearer_set_name(Bearer *b, const char *name);`
  - `bearer_get_by_path` (function, line 63) `int bearer_get_by_path(Manager *manager, const char *path, Modem **ret_modem, Bearer **ret_bearer);`
  - `link_get_bearer` (function, line 65) `int link_get_bearer(Link *link, Bearer **ret);`
  - `link_dhcp_enabled_by_bearer` (function, line 66) `int link_dhcp_enabled_by_bearer(Link *link, int family);`
  - `link_apply_bearer` (function, line 68) `int link_apply_bearer(Link *link);`
  - `bearer_update_link` (function, line 70) `int bearer_update_link(Bearer *b);`
  - `bearer_drop` (function, line 71) `void bearer_drop(Bearer *b);`
  - `modem_new` (function, line 72) `int modem_new(Manager *m, const char *path, Modem **ret);`
  - `modem_free` (function, line 74) `Modem* modem_free(Modem *modem);`
  - `modem_get_by_path` (function, line 76) `int modem_get_by_path(Manager *m, const char *path, Modem **ret);`
  - `link_get_modem` (function, line 78) `int link_get_modem(Link *link, Modem **ret);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 79) `CONFIG_PARSER_PROTOTYPE(config_parse_mm_allowed_auth);`
- Depends on: `src/basic/in-addr-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/networkd-wwan-bus.h`, `src/shared/conf-parser-forward.h`
- Imported by: `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`, `src/network/networkd-state-file.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`

## src/network/networkd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 21) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 26) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 31) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 36) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 118) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/capability-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/network/networkd-conf.h`, `src/network/networkd-manager-bus.h`, `src/network/networkd-manager.h`, `src/network/networkd-serialize.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/systemd/sd-event.h`

## src/network/test-network-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 21) `int main(int argc, char **argv)`
  - `test_setup_logging` (function, line 23) `test_setup_logging(LOG_DEBUG);`
  - `test_table` (function, line 24) `test_table(BondAdSelect, bond_ad_select, NETDEV_BOND_AD_SELECT);`
  - `test_table_sparse` (function, line 34) `test_table_sparse(DHCP6MessageType, dhcp6_message_type, DHCP6_MESSAGE_TYPE);`
  - `assert_cc` (function, line 52) `assert_cc(sizeof(sd_lldp_rx_event_t) == sizeof(int64_t));`
- Depends on: `src/include/override/net/if.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd-network/ndisc-internal.h`, `src/network/netdev/tunnel.h`, `src/network/networkd-dns.h`, `src/network/networkd-lldp-rx.h`, `src/network/networkd-radv.h`, `src/network/networkd-sysctl.h`, `src/shared/bond-util.h`, `src/shared/ethtool-util.h`, `src/shared/ipvlan-util.h`, `src/shared/macvlan-util.h`, `src/shared/test-tables.h`, `src/shared/tests.h`, `src/systemd/sd-dhcp-lease.h`

## src/network/test-network.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 14) `TEST(deserialize_in_addr)`
  - `TEST` (function, line 43) `TEST(deserialize_dhcp_routes)`
  - `test_route_tables_one` (function, line 88) `static void test_route_tables_one(Manager *manager, const char *name, uint32_t number)`
  - `TEST` (function, line 114) `TEST(route_tables)`
  - `TEST` (function, line 152) `TEST(manager_enumerate)`
  - `TEST` (function, line 166) `TEST(dhcp_hostname_shorten_overlong)`
  - `ASSERT_ERROR` (function, line 20) `ASSERT_ERROR(in_addr_from_string(AF_INET, "0:0:0:0:0:FFFF:204.152.189.116", &a), EINVAL);`
  - `ASSERT_OK` (function, line 23) `ASSERT_OK(in_addr_from_string(AF_INET, "192.168.0.1", &a));`
  - `ASSERT_OK_EQ` (function, line 30) `ASSERT_OK_EQ(deserialize_in_addrs(&addresses, addresses_string), 3);`
  - `ASSERT_NOT_NULL` (function, line 32) `ASSERT_NOT_NULL(addresses);`
  - `ASSERT_TRUE` (function, line 33) `ASSERT_TRUE(in4_addr_equal(&a.in, &addresses[0]));`
  - `ASSERT_EQ` (function, line 49) `ASSERT_EQ(size, 0U);`
  - `ASSERT_NULL` (function, line 50) `ASSERT_NULL(routes);`
  - `ASSERT_STREQ` (function, line 94) `ASSERT_STREQ(hashmap_get(manager->route_table_names_by_number, UINT32_TO_PTR(number)), name);`
  - `ASSERT_FALSE` (function, line 130) `ASSERT_FALSE(hashmap_contains(manager->route_table_numbers_by_name, "ddd"));`
  - `ASSERT_OK_ZERO` (function, line 171) `ASSERT_OK_ZERO(shorten_overlong("name1", &s));`
  - `ASSERT_OK_POSITIVE` (function, line 181) `ASSERT_OK_POSITIVE(shorten_overlong("name1.test-dhcp-this-one-here-is-a-very-very-long-domain.example.com", &s));`
  - `DEFINE_TEST_MAIN` (function, line 194) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/network-internal.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/shared/hostname-setup.h`, `src/shared/tests.h`

## src/network/test-networkd-address.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_FORMAT_LIFETIME_one` (function, line 6) `static void test_FORMAT_LIFETIME_one(usec_t lifetime, const char *expected)`
  - `TEST` (function, line 14) `TEST(FORMAT_LIFETIME)`
  - `log_debug` (function, line 9) `log_debug(USEC_FMT " → \"%s\" (expected \"%s\")", lifetime, t, strna(expected));`
  - `DEFINE_TEST_MAIN` (function, line 27) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/time-util.h`, `src/network/networkd-address.h`, `src/shared/tests.h`

## src/network/test-networkd-conf.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_config_parse_duid_type_one` (function, line 14) `static void test_config_parse_duid_type_one(const char *rvalue, DUIDType expected, usec_t expecte...`
  - `TEST` (function, line 23) `TEST(config_parse_duid_type)`
  - `test_config_parse_duid_rawdata_one` (function, line 37) `static void test_config_parse_duid_rawdata_one(const char *rvalue, const DUID* expected)`
  - `test_config_parse_ether_addr_one` (function, line 49) `static void test_config_parse_ether_addr_one(const char *rvalue, const struct ether_addr* expected)`
  - `test_config_parse_ether_addrs_one` (function, line 60) `static void test_config_parse_ether_addrs_one(const char *rvalue, const struct ether_addr* list, ...`
  - `TEST` (function, line 106) `TEST(config_parse_duid_rawdata)`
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
  - `TEST` (function, line 122) `TEST(config_parse_ether_addr)`
  - `test_config_parse_address_one` (function, line 186) `static void test_config_parse_address_one(const char *rvalue, int family, unsigned n_addresses, c...`
  - `TEST` (function, line 212) `TEST(config_parse_address)`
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
  - `TEST` (function, line 239) `TEST(config_parse_match_ifnames)`
  - `TEST` (function, line 249) `TEST(config_parse_match_strv)`
  - `parse_mpr` (function, line 267) `static int parse_mpr(const char *rvalue, OrderedSet **nexthops)`
  - `test_config_parse_multipath_route_one` (function, line 272) `static void test_config_parse_multipath_route_one(const char *rvalue, int expected_ret, size_t ex...`
  - `test_config_parse_multipath_route_verify` (function, line 279) `static void test_config_parse_multipath_route_verify(
                const char *rvalue,
       ...`
  - `TEST` (function, line 309) `TEST(config_parse_multipath_route)`
  - `ASSERT_OK` (function, line 17) `ASSERT_OK(config_parse_duid_type("network", "filename", 1, "section", 1, "lvalue", 0, rvalue, &actual, NULL));`
  - `ASSERT_EQ` (function, line 19) `ASSERT_EQ(actual.type, expected);`
  - `ASSERT_STREQ` (function, line 46) `ASSERT_STREQ(strna(d), strna(e));`
  - `ASSERT_NOT_NULL` (function, line 55) `ASSERT_NOT_NULL(actual);`
  - `ASSERT_NULL` (function, line 58) `ASSERT_NULL(actual);`
  - `ASSERT_TRUE` (function, line 72) `ASSERT_TRUE(set_isempty(s));`
  - `assert_se` (function, line 190) `assert_se(manager_new(&manager, /* test_mode= */ true) >= 0);`
  - `config_parse_multipath_route` (function, line 269) `return config_parse_multipath_route( "network", "filename", 1, "section", 1, "MultiPathRoute", 0, rvalue, nexthops, NULL);`
  - `ASSERT_OK_EQ` (function, line 275) `ASSERT_OK_EQ(parse_mpr(rvalue, &nexthops), expected_ret);`
  - `ASSERT_FALSE` (function, line 302) `ASSERT_FALSE(in_addr_is_set(nh->family, &nh->gw));`
  - `DEFINE_TEST_MAIN` (function, line 426) `DEFINE_TEST_MAIN(LOG_INFO);`
  - `STR_OK` (macro, line 75) `#define STR_OK`
  - `STR_TOO_LONG` (macro, line 85) `#define STR_TOO_LONG`
  - `BYTES_OK` (macro, line 95) `#define BYTES_OK`
- Depends on: `src/basic/hexdecoct.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/network/networkd-address.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-route-nexthop.h`, `src/shared/conf-parser.h`, `src/shared/net-condition.h`, `src/shared/tests.h`

## src/network/test-networkd-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(network_config_state_to_string_alloc)`
  - `assert_se` (function, line 9) `assert_se(network_config_state_to_string_alloc(i, &x) == 0);`
  - `log_debug` (function, line 11) `log_debug("%u → %s", i, x);`
  - `DEFINE_TEST_MAIN` (function, line 18) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/network/networkd-util.h`, `src/shared/tests.h`
