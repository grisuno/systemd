# Subsystem: netdev

## src/network/netdev/bareudp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `netdev_bare_udp_fill_message_create` (function, line 21) `static int netdev_bare_udp_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_bare_udp_verify` (function, line 44) `static int netdev_bare_udp_verify(NetDev *netdev, const char *filename)`
  - `bare_udp_init` (function, line 60) `static void bare_udp_init(NetDev *netdev)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 18) `DEFINE_STRING_TABLE_LOOKUP(bare_udp_protocol, BareUDPProtocol);`
  - `assert` (function, line 23) `assert(m);`
- Depends on: `src/basic/string-table.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/bareudp.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/bareudp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `BareUDP` (struct, line 17)
  - `BareUDPProtocol` (enum, line 8)
  - `meta` (type_alias, line 16) `typedef struct BareUDP { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 24) `DEFINE_NETDEV_CAST(BAREUDP, BareUDP);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 27) `DECLARE_STRING_TABLE_LOOKUP(bare_udp_protocol, BareUDPProtocol);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 29) `CONFIG_PARSER_PROTOTYPE(config_parse_bare_udp_iftype);`
  - `bare_udp_vtable` (variable, line 26) `extern const NetDevVTable bare_udp_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bareudp.c`, `src/network/netdev/netdev.c`

## src/network/netdev/batadv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `batadv_init` (function, line 13) `static void batadv_init(NetDev *n)`
  - `config_parse_badadv_bandwidth` (function, line 52) `int config_parse_badadv_bandwidth (
                const char *unit,
                const char ...`
  - `netdev_batman_set_handler` (function, line 92) `static int netdev_batman_set_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_batadv_post_create_message` (function, line 108) `static int netdev_batadv_post_create_message(NetDev *netdev, sd_netlink_message *message)`
  - `netdev_batadv_post_create` (function, line 155) `static int netdev_batadv_post_create(NetDev *netdev, Link *link)`
  - `netdev_batadv_fill_message_create` (function, line 182) `static int netdev_batadv_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 44) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(batadv_gateway_mode, BatadvGatewayModes);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 50) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(batadv_routing_algorithm_kernel, BatadvRoutingAlgorithm);`
  - `assert` (function, line 68) `assert(filename);`
  - `log_syntax` (function, line 75) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse '%s=', ignoring assignment: %s", lvalue, rvalue);`
  - `log_netdev_warning_errno` (function, line 100) `log_netdev_warning_errno(netdev, r, "BATADV parameters could not be set: %m");`
  - `log_netdev_debug` (function, line 103) `log_netdev_debug(netdev, "BATADV parameters set success");`
  - `netdev_ref` (function, line 177) `netdev_ref(netdev);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/batadv.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/batadv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Batadv` (struct, line 27)
  - `BatadvGatewayModes` (enum, line 12)
  - `BatadvRoutingAlgorithm` (enum, line 20)
  - `meta` (type_alias, line 26) `typedef struct Batadv { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 41) `DEFINE_NETDEV_CAST(BATADV, BatmanAdvanced);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 44) `CONFIG_PARSER_PROTOTYPE(config_parse_batadv_gateway_mode);`
  - `batadv_vtable` (variable, line 43) `extern const NetDevVTable batadv_vtable;`
  - `BATADV_GENL_NAME` (macro, line 9) `#define BATADV_GENL_NAME`
- Depends on: `src/include/uapi/linux/batman_adv.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/batadv.c`, `src/network/netdev/netdev.c`

## src/network/netdev/bond.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_bond_fill_message_create` (function, line 61) `static int netdev_bond_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `ORDERED_SET_FOREACH` (function, line 236) `ORDERED_SET_FOREACH(val, b->arp_ip_targets)`
  - `config_parse_arp_ip_target_address` (function, line 250) `int config_parse_arp_ip_target_address(
                const char *unit,
                const c...`
  - `config_parse_ad_actor_sys_prio` (function, line 317) `int config_parse_ad_actor_sys_prio(
                const char *unit,
                const char ...`
  - `config_parse_ad_user_port_key` (function, line 342) `int config_parse_ad_user_port_key(
                const char *unit,
                const char *...`
  - `config_parse_ad_actor_system` (function, line 367) `int config_parse_ad_actor_system(
                const char *unit,
                const char *f...`
  - `bond_done` (function, line 406) `static void bond_done(NetDev *netdev)`
  - `bond_init` (function, line 412) `static void bond_init(NetDev *netdev)`
  - `notifications` (function, line 43) `* Number of peer notifications (gratuitous ARPs and * unsolicited IPv6 Neighbor Advertisements) to be issued after a * failover event. */ #define GRATUITOUS_ARP_MIN 0 #define GRATUITOUS_ARP_MAX 255 #d`
  - `assert` (function, line 65) `assert(netdev->manager);`
  - `log_syntax` (function, line 284) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse Bond ARP IP target address, ignoring assignment: %s", rvalue);`
  - `config_parse_uint16_bounded` (function, line 336) `return config_parse_uint16_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 1, UINT16_MAX, true, &b->ad_actor_sys_prio);`
  - `ordered_set_free` (function, line 409) `ordered_set_free(b->arp_ip_targets);`
  - `LEARNING_PACKETS_INTERVAL_MIN_SEC` (macro, line 24) `#define LEARNING_PACKETS_INTERVAL_MIN_SEC`
  - `LEARNING_PACKETS_INTERVAL_MAX_SEC` (macro, line 25) `#define LEARNING_PACKETS_INTERVAL_MAX_SEC`
  - `RESEND_IGMP_MIN` (macro, line 30) `#define RESEND_IGMP_MIN`
  - `RESEND_IGMP_MAX` (macro, line 31) `#define RESEND_IGMP_MAX`
  - `RESEND_IGMP_DEFAULT` (macro, line 32) `#define RESEND_IGMP_DEFAULT`
  - `PACKETS_PER_SLAVE_MIN` (macro, line 38) `#define PACKETS_PER_SLAVE_MIN`
  - `PACKETS_PER_SLAVE_MAX` (macro, line 39) `#define PACKETS_PER_SLAVE_MAX`
  - `PACKETS_PER_SLAVE_DEFAULT` (macro, line 40) `#define PACKETS_PER_SLAVE_DEFAULT`
  - `GRATUITOUS_ARP_MIN` (macro, line 47) `#define GRATUITOUS_ARP_MIN`
  - `GRATUITOUS_ARP_MAX` (macro, line 48) `#define GRATUITOUS_ARP_MAX`
  - `GRATUITOUS_ARP_DEFAULT` (macro, line 49) `#define GRATUITOUS_ARP_DEFAULT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/in-addr-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/bond.h`, `src/network/networkd-link.h`, `src/shared/bond-util.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/bond.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bond` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct Bond { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 44) `DEFINE_NETDEV_CAST(BOND, Bond);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 47) `CONFIG_PARSER_PROTOTYPE(config_parse_bond_mode);`
  - `bond_vtable` (variable, line 46) `extern const NetDevVTable bond_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/bond-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bond.c`, `src/network/netdev/netdev.c`

## src/network/netdev/bridge.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_bridge_set_handler` (function, line 32) `static int netdev_bridge_set_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_bridge_post_create_message` (function, line 48) `static int netdev_bridge_post_create_message(NetDev *netdev, sd_netlink_message *req)`
  - `netdev_bridge_post_create` (function, line 168) `static int netdev_bridge_post_create(NetDev *netdev, Link *link)`
  - `config_parse_bridge_igmp_version` (function, line 195) `int config_parse_bridge_igmp_version(
                const char *unit,
                const cha...`
  - `config_parse_bridge_port_priority` (function, line 225) `int config_parse_bridge_port_priority(
                const char *unit,
                const ch...`
  - `config_parse_bridge_fdb_max_learned` (function, line 249) `int config_parse_bridge_fdb_max_learned(
                const char *unit,
                const ...`
  - `bridge_init` (function, line 283) `static void bridge_init(NetDev *netdev)`
  - `bridge_can_set_mac` (function, line 297) `static bool bridge_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `assert_cc` (function, line 15) `assert_cc((int) MULTICAST_ROUTER_NONE == (int) MDB_RTR_TYPE_DISABLED);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 27) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(multicast_router, MulticastRouter, _MULTICAST_ROUTER_INVALID);`
  - `assert` (function, line 34) `assert(netdev);`
  - `log_netdev_warning_errno` (function, line 40) `log_netdev_warning_errno(netdev, r, "Bridge parameters could not be set: %m");`
  - `log_netdev_debug` (function, line 43) `log_netdev_debug(netdev, "Bridge parameters set success");`
  - `SET_FLAG` (function, line 149) `SET_FLAG(bm.optval, 1 << BR_BOOLOPT_NO_LL_LEARN, !b->linklocal_learn);`
  - `netdev_ref` (function, line 190) `netdev_ref(netdev);`
  - `config_parse_uint8_bounded` (function, line 219) `return config_parse_uint8_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 2, 3, true, &b->igmp_version);`
  - `config_parse_uint16_bounded` (function, line 243) `return config_parse_uint16_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, LINK_BRIDGE_PORT_PRIORITY_MAX, true, prio);`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_bridge.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/bridge.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/bridge.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bridge` (struct, line 10)
  - `MulticastRouter` (enum, line 32)
  - `meta` (type_alias, line 9) `typedef struct Bridge { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 40) `DEFINE_NETDEV_CAST(BRIDGE, Bridge);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 43) `DECLARE_STRING_TABLE_LOOKUP(multicast_router, MulticastRouter);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 45) `CONFIG_PARSER_PROTOTYPE(config_parse_multicast_router);`
  - `bridge_vtable` (variable, line 42) `extern const NetDevVTable bridge_vtable;`
  - `LINK_BRIDGE_PORT_PRIORITY_INVALID` (macro, line 6) `#define LINK_BRIDGE_PORT_PRIORITY_INVALID`
  - `LINK_BRIDGE_PORT_PRIORITY_MAX` (macro, line 8) `#define LINK_BRIDGE_PORT_PRIORITY_MAX`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bridge.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.h`

## src/network/netdev/dummy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_can_set_mac` (function, line 6) `static bool dummy_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/dummy.h`

## src/network/netdev/dummy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Dummy` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Dummy { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 10) `DEFINE_NETDEV_CAST(DUMMY, Dummy);`
  - `dummy_vtable` (variable, line 12) `extern const NetDevVTable dummy_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/dummy.c`, `src/network/netdev/netdev.c`

## src/network/netdev/fou-tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_fill_fou_tunnel_message` (function, line 21) `static int netdev_fill_fou_tunnel_message(NetDev *netdev, sd_netlink_message *m)`
  - `netdev_create_fou_tunnel_message` (function, line 82) `static int netdev_create_fou_tunnel_message(NetDev *netdev, sd_netlink_message **ret)`
  - `fou_tunnel_create_handler` (function, line 101) `static int fou_tunnel_create_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_fou_tunnel_create` (function, line 121) `static int netdev_fou_tunnel_create(NetDev *netdev)`
  - `config_parse_fou_tunnel_address` (function, line 143) `int config_parse_fou_tunnel_address(
                const char *unit,
                const char...`
  - `netdev_fou_tunnel_verify` (function, line 177) `static int netdev_fou_tunnel_verify(NetDev *netdev, const char *filename)`
  - `fou_tunnel_init` (function, line 210) `static void fou_tunnel_init(NetDev *netdev)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 18) `DEFINE_STRING_TABLE_LOOKUP(fou_encap_type, FooOverUDPEncapType);`
  - `assert_not_reached` (function, line 44) `default: assert_not_reached();`
  - `assert` (function, line 86) `assert(netdev);`
  - `log_netdev_warning_errno` (function, line 112) `log_netdev_warning_errno(netdev, r, "netdev could not be created: %m");`
  - `netdev_enter_failed` (function, line 113) `netdev_enter_failed(netdev);`
  - `log_netdev_debug` (function, line 117) `log_netdev_debug(netdev, "FooOverUDP tunnel is created");`
  - `netdev_ref` (function, line 139) `netdev_ref(netdev);`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/fou.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/fou-tunnel.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/fou-tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FouTunnel` (struct, line 18)
  - `FooOverUDPEncapType` (enum, line 10)
  - `meta` (type_alias, line 17) `typedef struct FouTunnel { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 33) `DEFINE_NETDEV_CAST(FOU, FouTunnel);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 36) `DECLARE_STRING_TABLE_LOOKUP(fou_encap_type, FooOverUDPEncapType);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 38) `CONFIG_PARSER_PROTOTYPE(config_parse_fou_encap_type);`
  - `foutnl_vtable` (variable, line 35) `extern const NetDevVTable foutnl_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/fou.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/fou-tunnel.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.h`

## src/network/netdev/geneve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_geneve_fill_message_create` (function, line 24) `static int netdev_geneve_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `config_parse_geneve_vni` (function, line 98) `int config_parse_geneve_vni(
                const char *unit,
                const char *filena...`
  - `config_parse_geneve_address` (function, line 123) `int config_parse_geneve_address(
                const char *unit,
                const char *fi...`
  - `config_parse_geneve_flow_label` (function, line 164) `int config_parse_geneve_flow_label(
                const char *unit,
                const char ...`
  - `config_parse_geneve_ttl` (function, line 202) `int config_parse_geneve_ttl(
                const char *unit,
                const char *filena...`
  - `netdev_geneve_verify` (function, line 238) `static int netdev_geneve_verify(NetDev *netdev, const char *filename)`
  - `geneve_can_set_mac` (function, line 250) `static bool geneve_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `geneve_init` (function, line 254) `static void geneve_init(NetDev *netdev)`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 21) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(geneve_df, GeneveDF, NETDEV_GENEVE_DF_YES);`
  - `assert` (function, line 26) `assert(m);`
  - `config_parse_uint32_bounded` (function, line 117) `return config_parse_uint32_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, GENEVE_VID_MAX, true, &v->id);`
  - `log_syntax` (function, line 147) `log_syntax(unit, LOG_WARNING, filename, line, r, "geneve '%s' address is invalid, ignoring assignment: %s", lvalue, rvalue);`
  - `GENEVE_FLOW_LABEL_MAX_MASK` (macro, line 12) `#define GENEVE_FLOW_LABEL_MAX_MASK`
  - `DEFAULT_GENEVE_DESTINATION_PORT` (macro, line 14) `#define DEFAULT_GENEVE_DESTINATION_PORT`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/geneve.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/geneve.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Geneve` (struct, line 20)
  - `GeneveDF` (enum, line 12)
  - `meta` (type_alias, line 19) `typedef struct Geneve { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 43) `DEFINE_NETDEV_CAST(GENEVE, Geneve);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 46) `DECLARE_STRING_TABLE_LOOKUP(geneve_df, GeneveDF);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 48) `CONFIG_PARSER_PROTOTYPE(config_parse_geneve_vni);`
  - `geneve_vtable` (variable, line 45) `extern const NetDevVTable geneve_vtable;`
  - `GENEVE_VID_MAX` (macro, line 9) `#define GENEVE_VID_MAX`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/geneve.c`, `src/network/netdev/netdev.c`

## src/network/netdev/hsr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hsr_get_port_links` (function, line 21) `static int hsr_get_port_links(NetDev *netdev, Link **ret1, Link **ret2)`
  - `netdev_hsr_fill_message_create` (function, line 42) `static int netdev_hsr_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_hsr_config_verify` (function, line 76) `static int netdev_hsr_config_verify(NetDev *netdev, const char *filename)`
  - `netdev_hsr_is_ready_to_create` (function, line 98) `static int netdev_hsr_is_ready_to_create(NetDev *netdev, Link *link)`
  - `netdev_hsr_done` (function, line 102) `static void netdev_hsr_done(NetDev *netdev)`
  - `netdev_hsr_init` (function, line 108) `static void netdev_hsr_init(NetDev *netdev)`
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 18) `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(hsr_protocol, HsrProtocol);`
  - `assert` (function, line 47) `assert(m);`
  - `strv_free` (function, line 105) `strv_free(h->ports);`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/hsr.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/hsr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Hsr` (struct, line 15)
  - `HsrProtocol` (enum, line 8)
  - `meta` (type_alias, line 14) `typedef struct Hsr { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 22) `DEFINE_NETDEV_CAST(HSR, Hsr);`
  - `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 25) `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING(hsr_protocol, HsrProtocol);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 27) `CONFIG_PARSER_PROTOTYPE(config_parse_hsr_protocol);`
  - `hsr_vtable` (variable, line 24) `extern const NetDevVTable hsr_vtable;`
- Depends on: `src/include/uapi/linux/if_link.h`, `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/hsr.c`, `src/network/netdev/netdev.c`

## src/network/netdev/ifb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/ifb.h`

## src/network/netdev/ifb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `IntermediateFunctionalBlock` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct IntermediateFunctionalBlock { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 11) `DEFINE_NETDEV_CAST(IFB, IntermediateFunctionalBlock);`
  - `ifb_vtable` (variable, line 13) `extern const NetDevVTable ifb_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/ifb.c`, `src/network/netdev/netdev.c`

## src/network/netdev/ipoib.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_ipoib_init` (function, line 18) `static void netdev_ipoib_init(NetDev *netdev)`
  - `netdev_ipoib_fill_message_create` (function, line 25) `static int netdev_ipoib_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `ipoib_set_netlink_message` (function, line 53) `int ipoib_set_netlink_message(Link *link, sd_netlink_message *m)`
  - `config_parse_ipoib_pkey` (function, line 99) `int config_parse_ipoib_pkey(
                const char *unit,
                const char *filena...`
  - `assert_cc` (function, line 15) `assert_cc((int) IP_OVER_INFINIBAND_MODE_DATAGRAM == (int) IPOIB_MODE_DATAGRAM);`
  - `assert` (function, line 27) `assert(link);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 96) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(ipoib_mode, IPoIBMode);`
  - `log_syntax` (function, line 126) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse IPoIB pkey '%s', ignoring assignment: %m", rvalue);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/ipoib.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/ipoib.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPoIB` (struct, line 13)
  - `IPoIBMode` (enum, line 6)
  - `meta` (type_alias, line 12) `typedef struct IPoIB { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 20) `DEFINE_NETDEV_CAST(IPOIB, IPoIB);`
  - `ipoib_set_netlink_message` (function, line 23) `int ipoib_set_netlink_message(Link *link, sd_netlink_message *m);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 25) `CONFIG_PARSER_PROTOTYPE(config_parse_ipoib_pkey);`
  - `ipoib_vtable` (variable, line 22) `extern const NetDevVTable ipoib_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/ipoib.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.h`

## src/network/netdev/ipvlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_ipvlan_fill_message_create` (function, line 14) `static int netdev_ipvlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `ipvlan_can_set_mac` (function, line 37) `static bool ipvlan_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `ipvlan_init` (function, line 44) `static void ipvlan_init(NetDev *netdev)`
  - `link_get_ipvlan_mode` (function, line 75) `IPVlanMode link_get_ipvlan_mode(Link *link)`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 11) `DEFINE_CONFIG_PARSE_ENUM(config_parse_ipvlan_mode, ipvlan_mode, IPVlanMode);`
  - `assert` (function, line 16) `assert(netdev);`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/ipvlan.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/shared/ipvlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/ipvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPVlan` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct IPVlan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 14) `DEFINE_NETDEV_CAST(IPVLAN, IPVlan);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 19) `CONFIG_PARSER_PROTOTYPE(config_parse_ipvlan_mode);`
  - `link_get_ipvlan_mode` (function, line 22) `IPVlanMode link_get_ipvlan_mode(Link *link);`
  - `ipvlan_vtable` (variable, line 17) `extern const NetDevVTable ipvlan_vtable;`
  - `ipvtap_vtable` (variable, line 18) `extern const NetDevVTable ipvtap_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/ipvlan-util.h`
- Imported by: `src/network/netdev/ipvlan.c`, `src/network/netdev/netdev.c`, `src/network/networkd-ipv4acd.c`

## src/network/netdev/l2tp-tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `l2tp_session_free` (function, line 45) `static L2tpSession* l2tp_session_free(L2tpSession *s)`
  - `l2tp_session_new_static` (function, line 64) `static int l2tp_session_new_static(L2tpTunnel *t, const char *filename, unsigned section_line, L2...`
  - `netdev_l2tp_create_message_tunnel` (function, line 102) `static int netdev_l2tp_create_message_tunnel(NetDev *netdev, union in_addr_union *local_address, ...`
  - `netdev_l2tp_create_message_session` (function, line 192) `static int netdev_l2tp_create_message_session(NetDev *netdev, L2tpSession *session, sd_netlink_me...`
  - `link_get_l2tp_local_address` (function, line 255) `static int link_get_l2tp_local_address(Link *link, L2tpTunnel *t, union in_addr_union *ret)`
  - `SET_FOREACH` (function, line 261) `SET_FOREACH(a, link->addresses)`
  - `l2tp_get_local_address` (function, line 286) `static int l2tp_get_local_address(NetDev *netdev, union in_addr_union *ret)`
  - `HASHMAP_FOREACH` (function, line 352) `HASHMAP_FOREACH(link, netdev->manager->links_by_index)`
  - `l2tp_session_destroy_callback` (function, line 363) `static void l2tp_session_destroy_callback(L2tpSession *session)`
  - `l2tp_create_session_handler` (function, line 370) `static int l2tp_create_session_handler(sd_netlink *rtnl, sd_netlink_message *m, L2tpSession *sess...`
  - `l2tp_create_session` (function, line 392) `static int l2tp_create_session(NetDev *netdev, L2tpSession *session)`
  - `l2tp_create_tunnel_handler` (function, line 414) `static int l2tp_create_tunnel_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `l2tp_create_tunnel` (function, line 439) `static int l2tp_create_tunnel(NetDev *netdev)`
  - `netdev_l2tp_is_ready_to_create` (function, line 470) `static int netdev_l2tp_is_ready_to_create(NetDev *netdev, Link *link)`
  - `config_parse_l2tp_tunnel_local_address` (function, line 474) `int config_parse_l2tp_tunnel_local_address(
                const char *unit,
                con...`
  - `config_parse_l2tp_tunnel_remote_address` (function, line 568) `int config_parse_l2tp_tunnel_remote_address(
                const char *unit,
                co...`
  - `config_parse_l2tp_tunnel_id` (function, line 622) `int config_parse_l2tp_tunnel_id(
                const char *unit,
                const char *fi...`
  - `config_parse_l2tp_session_id` (function, line 646) `int config_parse_l2tp_session_id(
                const char *unit,
                const char *f...`
  - `config_parse_l2tp_session_l2spec` (function, line 684) `int config_parse_l2tp_session_l2spec(
                const char *unit,
                const cha...`
  - `config_parse_l2tp_session_name` (function, line 724) `int config_parse_l2tp_session_name(
                const char *unit,
                const char ...`
  - `l2tp_tunnel_init` (function, line 764) `static void l2tp_tunnel_init(NetDev *netdev)`
  - `l2tp_session_verify` (function, line 782) `static int l2tp_session_verify(L2tpSession *session, Set **names)`
  - `netdev_l2tp_tunnel_verify` (function, line 810) `static int netdev_l2tp_tunnel_verify(NetDev *netdev, const char *filename)`
  - `netdev_l2tp_tunnel_attach` (function, line 839) `static int netdev_l2tp_tunnel_attach(NetDev *netdev)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 844) `ORDERED_HASHMAP_FOREACH(session, t->sessions_by_section)`
  - `netdev_l2tp_tunnel_detach` (function, line 855) `static void netdev_l2tp_tunnel_detach(NetDev *netdev)`
  - `netdev_l2tp_tunnel_set_ifindex` (function, line 863) `static int netdev_l2tp_tunnel_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 871) `ORDERED_HASHMAP_FOREACH(session, t->sessions_by_section)
                if (streq(session->name,...`
  - `netdev_l2tp_tunnel_get_ifindex` (function, line 898) `static int netdev_l2tp_tunnel_get_ifindex(NetDev *netdev, const char *name)`
  - `l2tp_tunnel_done` (function, line 911) `static void l2tp_tunnel_done(NetDev *netdev)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 27) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(l2tp_l2spec_type, L2tpL2specType);`
  - `config_section_free` (function, line 52) `config_section_free(s->section);`
  - `free` (function, line 54) `free(s->name);`
  - `mfree` (function, line 55) `return mfree(s);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 57) `DEFINE_SECTION_CLEANUP_FUNCTIONS(L2tpSession, l2tp_session_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 59) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( l2tp_session_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, L2tpSession, l2tp_session_free);`
  - `assert` (function, line 69) `assert(t);`
  - `netdev_unref` (function, line 367) `netdev_unref(NETDEV(session->tunnel));`
  - `log_netdev_warning_errno` (function, line 385) `log_netdev_warning_errno(netdev, r, "L2TP session %s could not be created: %m", session->name);`
  - `log_netdev_debug` (function, line 388) `log_netdev_debug(netdev, "L2TP session %s created", session->name);`
  - `netdev_ref` (function, line 410) `netdev_ref(netdev);`
  - `netdev_enter_failed` (function, line 427) `netdev_enter_failed(netdev);`
  - `log_syntax` (function, line 513) `log_syntax(unit, LOG_WARNING, filename, line, 0, "Invalid L2TP Tunnel address specified in %s=, ignoring assignment: %s", lvalue, rvalue);`
  - `free_and_replace` (function, line 532) `free_and_replace(t->local_ifname, ifname);`
  - `config_parse_uint32_bounded` (function, line 640) `return config_parse_uint32_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 1, UINT32_MAX, true, id);`
  - `TAKE_PTR` (function, line 681) `TAKE_PTR(session);`
  - `log_section_warning_errno` (function, line 776) `log_section_warning_errno( \ _session ? _session->section : NULL, \ SYNTHETIC_ERRNO(EINVAL), \ fmt " Ignoring [L2TPSession] section.", \ ##__VA_ARGS__);`
  - `netdev_enter_ready` (function, line 895) `return netdev_enter_ready(netdev);`
  - `ordered_hashmap_free` (function, line 914) `ordered_hashmap_free(t->sessions_by_section);`
  - `log_session` (macro, line 772) `#define log_session(session, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/l2tp.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/l2tp-tunnel.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/l2tp-tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `L2tpSession` (struct, line 34)
  - `L2tpTunnel` (struct, line 46)
  - `L2tpL2specType` (enum, line 10)
  - `L2tpEncapType` (enum, line 17)
  - `L2tpLocalAddressType` (enum, line 24)
  - `L2tpTunnel` (type_alias, line 31) `typedef struct L2tpTunnel L2tpTunnel;`
  - `DEFINE_NETDEV_CAST` (function, line 70) `DEFINE_NETDEV_CAST(L2TP, L2tpTunnel);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 73) `CONFIG_PARSER_PROTOTYPE(config_parse_l2tp_tunnel_local_address);`
  - `l2tptnl_vtable` (variable, line 72) `extern const NetDevVTable l2tptnl_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/l2tp.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/netdev.c`

## src/network/netdev/macsec.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `security_association_clear` (function, line 27) `static void security_association_clear(SecurityAssociation *sa)`
  - `macsec_receive_association_free` (function, line 36) `static ReceiveAssociation* macsec_receive_association_free(ReceiveAssociation *c)`
  - `macsec_receive_association_new_static` (function, line 56) `static int macsec_receive_association_new_static(MACsec *s, const char *filename, unsigned sectio...`
  - `macsec_receive_channel_free` (function, line 94) `static ReceiveChannel* macsec_receive_channel_free(ReceiveChannel *c)`
  - `macsec_receive_channel_new` (function, line 123) `static int macsec_receive_channel_new(MACsec *s, uint64_t sci, ReceiveChannel **ret)`
  - `macsec_receive_channel_new_static` (function, line 141) `static int macsec_receive_channel_new_static(MACsec *s, const char *filename, unsigned section_li...`
  - `macsec_transmit_association_free` (function, line 175) `static TransmitAssociation* macsec_transmit_association_free(TransmitAssociation *a)`
  - `macsec_transmit_association_new_static` (function, line 195) `static int macsec_transmit_association_new_static(MACsec *s, const char *filename, unsigned secti...`
  - `netdev_macsec_create_message` (function, line 233) `static int netdev_macsec_create_message(NetDev *netdev, int command, sd_netlink_message **ret)`
  - `netdev_macsec_fill_message_sci` (function, line 254) `static int netdev_macsec_fill_message_sci(NetDev *netdev, MACsecSCI *sci, sd_netlink_message *m)`
  - `netdev_macsec_fill_message_sa` (function, line 276) `static int netdev_macsec_fill_message_sa(NetDev *netdev, SecurityAssociation *a, sd_netlink_messa...`
  - `macsec_receive_association_handler` (function, line 320) `static int macsec_receive_association_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *ne...`
  - `netdev_macsec_configure_receive_association` (function, line 343) `static int netdev_macsec_configure_receive_association(NetDev *netdev, ReceiveAssociation *a)`
  - `macsec_receive_channel_handler` (function, line 375) `static int macsec_receive_channel_handler(sd_netlink *rtnl, sd_netlink_message *m, ReceiveChannel...`
  - `receive_channel_destroy_callback` (function, line 411) `static void receive_channel_destroy_callback(ReceiveChannel *c)`
  - `netdev_macsec_configure_receive_channel` (function, line 418) `static int netdev_macsec_configure_receive_channel(NetDev *netdev, ReceiveChannel *c)`
  - `macsec_transmit_association_handler` (function, line 446) `static int macsec_transmit_association_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *n...`
  - `netdev_macsec_configure_transmit_association` (function, line 469) `static int netdev_macsec_configure_transmit_association(NetDev *netdev, TransmitAssociation *a)`
  - `netdev_macsec_configure` (function, line 497) `static int netdev_macsec_configure(NetDev *netdev, Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 503) `ORDERED_HASHMAP_FOREACH(a, s->transmit_associations_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 509) `ORDERED_HASHMAP_FOREACH(c, s->receive_channels)`
  - `netdev_macsec_fill_message_create` (function, line 518) `static int netdev_macsec_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `config_parse_macsec_port` (function, line 551) `int config_parse_macsec_port(
                const char *unit,
                const char *filen...`
  - `config_parse_macsec_hw_address` (function, line 612) `int config_parse_macsec_hw_address(
                const char *unit,
                const char ...`
  - `config_parse_macsec_packet_number` (function, line 656) `int config_parse_macsec_packet_number(
                const char *unit,
                const ch...`
  - `config_parse_macsec_key` (function, line 708) `int config_parse_macsec_key(
                const char *unit,
                const char *filena...`
  - `config_parse_macsec_key_file` (function, line 767) `int config_parse_macsec_key_file(
                const char *unit,
                const char *f...`
  - `config_parse_macsec_key_id` (function, line 820) `int config_parse_macsec_key_id(
                const char *unit,
                const char *fil...`
  - `config_parse_macsec_sa_activate` (function, line 878) `int config_parse_macsec_sa_activate(
                const char *unit,
                const char...`
  - `config_parse_macsec_use_for_encoding` (function, line 926) `int config_parse_macsec_use_for_encoding(
                const char *unit,
                const...`
  - `macsec_read_key_file` (function, line 974) `static int macsec_read_key_file(NetDev *netdev, SecurityAssociation *sa)`
  - `macsec_receive_channel_verify` (function, line 1009) `static int macsec_receive_channel_verify(ReceiveChannel *c)`
  - `macsec_transmit_association_verify` (function, line 1049) `static int macsec_transmit_association_verify(TransmitAssociation *t)`
  - `macsec_receive_association_verify` (function, line 1080) `static int macsec_receive_association_verify(ReceiveAssociation *a)`
  - `netdev_macsec_verify` (function, line 1145) `static int netdev_macsec_verify(NetDev *netdev, const char *filename)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1156) `ORDERED_HASHMAP_FOREACH(c, v->receive_channels_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1166) `ORDERED_HASHMAP_FOREACH(a, v->transmit_associations_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1200) `ORDERED_HASHMAP_FOREACH(n, v->receive_associations_by_section)`
  - `macsec_init` (function, line 1209) `static void macsec_init(NetDev *netdev)`
  - `macsec_done` (function, line 1215) `static void macsec_done(NetDev *netdev)`
  - `explicit_bzero_safe` (function, line 31) `explicit_bzero_safe(sa->key, sa->key_len);`
  - `free` (function, line 33) `free(sa->key);`
  - `config_section_free` (function, line 43) `config_section_free(c->section);`
  - `mfree` (function, line 46) `return mfree(c);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 49) `DEFINE_SECTION_CLEANUP_FUNCTIONS(ReceiveAssociation, macsec_receive_association_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 51) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( receive_association_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, ReceiveAssociation, macsec_receive_associa`
  - `assert` (function, line 61) `assert(s);`
  - `log_netdev_warning_errno` (function, line 332) `log_netdev_warning_errno(netdev, r, "Failed to add receive secure association: %m");`
  - `netdev_enter_failed` (function, line 334) `netdev_enter_failed(netdev);`
  - `log_netdev_debug` (function, line 338) `log_netdev_debug(netdev, "Receive secure association is configured");`
  - `netdev_ref` (function, line 370) `netdev_ref(netdev);`
  - `netdev_unref` (function, line 415) `netdev_unref(NETDEV(c->macsec));`
  - `log_syntax` (function, line 599) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse port '%s' for secure channel identifier. Ignoring assignment: %m", rvalue);`
  - `unaligned_write_be16` (function, line 604) `unaligned_write_be16(dest, port);`
  - `TAKE_PTR` (function, line 606) `TAKE_PTR(b);`
  - `free_and_replace` (function, line 759) `free_and_replace(dest->key, p);`
  - `memcpy_safe` (function, line 870) `memcpy_safe(dest, p, l);`
  - `memzero` (function, line 871) `memzero(dest + l, MACSEC_KEYID_LEN - l);`
  - `log_netdev_error` (function, line 1174) `log_netdev_error(netdev, "%s: Too many [MACsecTransmitAssociation] sections configured. " "Ignoring [MACsecTransmitAssociation] section from line %u", a->section->filename, a->section->line);`
  - `log_netdev_warning` (function, line 1186) `log_netdev_warning(netdev, "%s: Multiple security associations are set to be used for transmit channel." "Disabling UseForEncoding= in [MACsecTransmitAssociation] section from line %u", a->section->fi`
  - `ordered_hashmap_free` (function, line 1218) `ordered_hashmap_free(v->receive_channels);`
  - `SECURITY_ASSOCIATION_NULL` (macro, line 21) `#define SECURITY_ASSOCIATION_NULL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_macsec.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/macsec.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/shared/parse-helpers.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/macsec.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SecurityAssociation` (struct, line 27)
  - `TransmitAssociation` (struct, line 38)
  - `ReceiveAssociation` (struct, line 45)
  - `ReceiveChannel` (struct, line 53)
  - `MACsec` (struct, line 62)
  - `MACsecSCI` (union, line 16)
  - `MACsec` (type_alias, line 13) `typedef struct MACsec MACsec;`
  - `association_number` (type_alias, line 26) `typedef struct SecurityAssociation { uint8_t association_number;`
  - `meta` (type_alias, line 61) `typedef struct MACsec { NetDev meta;`
  - `assert_cc` (function, line 24) `assert_cc(sizeof(MACsecSCI) == sizeof(uint64_t));`
  - `DEFINE_NETDEV_CAST` (function, line 74) `DEFINE_NETDEV_CAST(MACSEC, MACsec);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 77) `CONFIG_PARSER_PROTOTYPE(config_parse_macsec_port);`
  - `macsec_vtable` (variable, line 76) `extern const NetDevVTable macsec_vtable;`
  - `MACSEC_MAX_ASSOCIATION_NUMBER` (macro, line 12) `#define MACSEC_MAX_ASSOCIATION_NUMBER`
- Depends on: `src/basic/sparse-endian.h`, `src/include/uapi/linux/if_macsec.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`

## src/network/netdev/macvlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BCQueueThreshold` (enum, line 16)
  - `netdev_macvlan_fill_message_create` (function, line 22) `static int netdev_macvlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `SET_FOREACH` (function, line 42) `SET_FOREACH(mac_addr, m->match_source_mac)`
  - `config_parse_macvlan_broadcast_queue_size` (function, line 81) `int config_parse_macvlan_broadcast_queue_size(
                const char *unit,
                ...`
  - `config_parse_macvlan_broadcast_queue_threshold` (function, line 112) `int config_parse_macvlan_broadcast_queue_threshold(
                const char *unit,
           ...`
  - `macvlan_done` (function, line 159) `static void macvlan_done(NetDev *netdev)`
  - `macvlan_init` (function, line 165) `static void macvlan_init(NetDev *netdev)`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 20) `DEFINE_CONFIG_PARSE_ENUM(config_parse_macvlan_mode, macvlan_mode, MacVlanMode);`
  - `assert` (function, line 24) `assert(netdev);`
  - `config_parse_uint32_bounded` (function, line 106) `return config_parse_uint32_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, UINT32_MAX - 1, true, &m->bc_queue_length);`
  - `log_syntax` (function, line 144) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=, ignoring assignment: %s", lvalue, rvalue);`
  - `set_free` (function, line 162) `set_free(m->match_source_mac);`
- Depends on: `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/macvlan.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/macvlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/macvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MacVlan` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct MacVlan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 16) `DEFINE_NETDEV_CAST(MACVLAN, MacVlan);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 21) `CONFIG_PARSER_PROTOTYPE(config_parse_macvlan_mode);`
  - `macvlan_vtable` (variable, line 19) `extern const NetDevVTable macvlan_vtable;`
  - `macvtap_vtable` (variable, line 20) `extern const NetDevVTable macvtap_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/macvlan-util.h`
- Imported by: `src/network/netdev/macvlan.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.c`

## src/network/netdev/netdev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_local_address` (function, line 19) `int link_get_local_address(
                Link *link,
                NetDevLocalAddressType ty...`
  - `SET_FOREACH` (function, line 50) `SET_FOREACH(a, link->addresses)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 17) `DEFINE_STRING_TABLE_LOOKUP(netdev_local_address_type, NetDevLocalAddressType);`
  - `assert` (function, line 28) `assert(link);`
  - `assert_not_reached` (function, line 44) `default: assert_not_reached();`
- Depends on: `src/basic/set.h`, `src/basic/string-table.h`, `src/network/netdev/netdev-util.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`

## src/network/netdev/netdev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetDevLocalAddressType` (enum, line 6)
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 16) `DECLARE_STRING_TABLE_LOOKUP(netdev_local_address_type, NetDevLocalAddressType);`
  - `link_get_local_address` (function, line 18) `int link_get_local_address( Link *link, NetDevLocalAddressType type, int family, int *ret_family, union in_addr_union *ret_address);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev-util.c`, `src/network/netdev/netdev.h`, `src/network/netdev/tunnel.c`

## src/network/netdev/netdev.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_is_managed` (function, line 137) `bool netdev_is_managed(NetDev *netdev)`
  - `netdev_is_stacked_and_independent` (function, line 144) `static bool netdev_is_stacked_and_independent(NetDev *netdev)`
  - `netdev_is_stacked` (function, line 180) `static bool netdev_is_stacked(NetDev *netdev)`
  - `netdev_detach_name` (function, line 192) `NetDev* netdev_detach_name(NetDev *netdev, const char *name)`
  - `netdev_detach_impl` (function, line 201) `static NetDev* netdev_detach_impl(NetDev *netdev)`
  - `netdev_detach` (function, line 215) `void netdev_detach(NetDev *netdev)`
  - `netdev_free` (function, line 221) `static NetDev* netdev_free(NetDev *netdev)`
  - `netdev_drop` (function, line 250) `void netdev_drop(NetDev *netdev)`
  - `netdev_attach_name_full` (function, line 274) `static int netdev_attach_name_full(NetDev *netdev, const char *name, Hashmap **netdevs)`
  - `netdev_attach_name` (function, line 299) `int netdev_attach_name(NetDev *netdev, const char *name)`
  - `netdev_attach` (function, line 306) `static int netdev_attach(NetDev *netdev)`
  - `netdev_get` (function, line 325) `int netdev_get(Manager *manager, const char *name, NetDev **ret)`
  - `link_assign_netdev` (function, line 341) `void link_assign_netdev(Link *link)`
  - `netdev_enter_failed` (function, line 391) `void netdev_enter_failed(NetDev *netdev)`
  - `netdev_enter_ready` (function, line 395) `int netdev_enter_ready(NetDev *netdev)`
  - `netdev_needs_reconfigure` (function, line 412) `bool netdev_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `netdev_create_handler` (function, line 425) `static int netdev_create_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_set_ifindex_internal` (function, line 444) `int netdev_set_ifindex_internal(NetDev *netdev, int ifindex)`
  - `netdev_set_ifindex_impl` (function, line 461) `static int netdev_set_ifindex_impl(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_set_ifindex` (function, line 477) `int netdev_set_ifindex(NetDev *netdev, sd_netlink_message *message)`
  - `netdev_generate_hw_addr` (function, line 544) `int netdev_generate_hw_addr(
                NetDev *netdev,
                Link *parent,
      ...`
  - `netdev_can_set_mac` (function, line 626) `static bool netdev_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `netdev_can_set_mtu` (function, line 656) `static bool netdev_can_set_mtu(NetDev *netdev, uint32_t mtu)`
  - `netdev_create_message` (function, line 680) `static int netdev_create_message(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `independent_netdev_create` (function, line 745) `static int independent_netdev_create(NetDev *netdev)`
  - `stacked_netdev_create` (function, line 782) `static int stacked_netdev_create(NetDev *netdev, Link *link, Request *req)`
  - `link_is_ready_to_create_stacked_netdev_one` (function, line 808) `static bool link_is_ready_to_create_stacked_netdev_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_create_stacked_netdev` (function, line 828) `static bool link_is_ready_to_create_stacked_netdev(Link *link)`
  - `netdev_is_ready_to_create` (function, line 833) `static int netdev_is_ready_to_create(NetDev *netdev, Link *link)`
  - `stacked_netdev_process_request` (function, line 845) `static int stacked_netdev_process_request(Request *req, Link *link, void *userdata)`
  - `create_stacked_netdev_handler` (function, line 887) `static int create_stacked_netdev_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, L...`
  - `link_request_stacked_netdev` (function, line 917) `int link_request_stacked_netdev(Link *link, NetDev *netdev)`
  - `independent_netdev_process_request` (function, line 947) `static int independent_netdev_process_request(Request *req, Link *link, void *userdata)`
  - `netdev_request_to_create` (function, line 976) `static int netdev_request_to_create(NetDev *netdev)`
  - `netdev_load_one` (function, line 1001) `int netdev_load_one(Manager *manager, const char *filename, NetDev **ret)`
  - `netdev_load` (function, line 1100) `int netdev_load(Manager *manager)`
  - `STRV_FOREACH` (function, line 1110) `STRV_FOREACH(f, files)`
  - `netdev_reload` (function, line 1128) `int netdev_reload(Manager *manager)`
  - `STRV_FOREACH` (function, line 1139) `STRV_FOREACH(f, files)`
  - `config_parse_netdev_kind` (function, line 1202) `int config_parse_netdev_kind(
                const char *unit,
                const char *filen...`
  - `config_parse_netdev_hw_addr` (function, line 1237) `int config_parse_netdev_hw_addr(
                const char *unit,
                const char *fi...`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 135) `DEFINE_STRING_TABLE_LOOKUP(netdev_kind, NetDevKind);`
  - `assert` (function, line 146) `assert(netdev);`
  - `hashmap_remove_value` (function, line 198) `return hashmap_remove_value(netdev->manager->netdevs, name, netdev);`
  - `netdev_unref` (function, line 218) `netdev_unref(netdev_detach_impl(netdev));`
  - `condition_free_list` (function, line 238) `condition_free_list(netdev->conditions);`
  - `free` (function, line 240) `free(netdev->filename);`
  - `strv_free` (function, line 241) `strv_free(netdev->dropins);`
  - `hashmap_free` (function, line 242) `hashmap_free(netdev->stats_by_path);`
  - `mfree` (function, line 245) `return mfree(netdev);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 248) `DEFINE_TRIVIAL_REF_UNREF_FUNC(NetDev, netdev, netdev_free);`
  - `log_netdev_debug` (function, line 260) `log_netdev_debug(netdev, "netdev removed");`
  - `log_link_debug` (function, line 380) `log_link_debug(link, "Found matching .netdev file: %s", netdev->filename);`
  - `link_dirty` (function, line 382) `link_dirty(link);`
  - `log_netdev_info` (function, line 404) `log_netdev_info(netdev, "netdev ready");`
  - `NETDEV_VTABLE` (function, line 419) `return NETDEV_VTABLE(netdev)->needs_reconfigure && NETDEV_VTABLE(netdev)->needs_reconfigure(netdev, type);`
  - `log_netdev_warning_errno` (function, line 437) `log_netdev_warning_errno(netdev, r, "Failed to create netdev: %m");`
  - `memcpy` (function, line 589) `memcpy(a.bytes, &result, a.length);`
  - `log_netdev_warning` (function, line 592) `log_netdev_warning(netdev, "Failed to generate persistent MAC address, ignoring.");`
  - `memzero` (function, line 605) `memzero(a.bytes, a.length - sizeof(result));`
  - `assert_not_reached` (function, line 608) `default: assert_not_reached();`
  - `bd039b5ea2a91ea707ee8539df26456bd5be80af` (function, line 686) `* bd039b5ea2a91ea707ee8539df26456bd5be80af (v6.2) will refuse the netlink message even if * the name is unchanged. */ r = sd_netlink_message_append_string(m, IFLA_IFNAME, netdev->ifname);`
  - `netdev_ref` (function, line 775) `netdev_ref(netdev);`
  - `check_ready_for_all_sr_iov_ports` (function, line 830) `return check_ready_for_all_sr_iov_ports(link, /* allow_unmanaged= */ false, link_is_ready_to_create_stacked_netdev_one);`
  - `assert_se` (function, line 874) `cancelled: assert_se(TAKE_PTR(req->counter) == &link->create_stacked_netdev_messages);`
  - `link_check_ready` (function, line 882) `link_check_ready(link);`
  - `link_enter_failed` (function, line 903) `link_enter_failed(link);`
  - `STRV_MAKE_CONST` (function, line 1034) `STRV_MAKE_CONST(filename), NETWORK_DIRS, dropin_dirname, NETDEV_COMMON_SECTIONS NETDEV_OTHER_SECTIONS, config_item_perf_lookup, network_netdev_gperf_lookup, CONFIG_PARSE_WARN, netdev_raw);`
  - `done` (function, line 1063) `so that done() will be called on destruction */ if (NETDEV_VTABLE(netdev)->init) NETDEV_VTABLE(netdev)->init(netdev);`
  - `log_syntax` (function, line 1094) `log_syntax(/* unit= */ NULL, LOG_DEBUG, filename, /* config_line= */ 0, /* error= */ 0, "Successfully loaded.");`
  - `TAKE_PTR` (function, line 1122) `TAKE_PTR(netdev);`
  - `_cleanup_` (function, line 1180) `_cleanup_(netdev_unrefp) NetDev *netdev = hashmap_steal_first(new_netdevs);`
  - `HASHMAP_FOREACH` (function, line 1197) `HASHMAP_FOREACH(link, manager->links_by_index) link_assign_netdev(link);`
  - `config_parse_hw_addr` (function, line 1258) `return config_parse_hw_addr(unit, filename, line, section, section_line, lvalue, ltype, rvalue, data, userdata);`
  - `HASH_KEY` (macro, line 542) `#define HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/arphrd-util.h`, `src/basic/conf-files.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/network/netdev/bareudp.h`, `src/network/netdev/batadv.h`, `src/network/netdev/bond.h`, `src/network/netdev/bridge.h`, `src/network/netdev/dummy.h`, `src/network/netdev/fou-tunnel.h`, `src/network/netdev/geneve.h`, `src/network/netdev/hsr.h`, `src/network/netdev/ifb.h`, `src/network/netdev/ipoib.h`, `src/network/netdev/ipvlan.h`, `src/network/netdev/l2tp-tunnel.h`, `src/network/netdev/macsec.h`, `src/network/netdev/macvlan.h`, `src/network/netdev/netdev.h`, `src/network/netdev/nlmon.h`, `src/network/netdev/tunnel.h`, `src/network/netdev/tuntap.h`, `src/network/netdev/vcan.h`, `src/network/netdev/veth.h`, `src/network/netdev/vlan.h`, `src/network/netdev/vrf.h`, `src/network/netdev/vxcan.h`, `src/network/netdev/vxlan.h`, `src/network/netdev/wireguard.h`, `src/network/netdev/wlan.h`, `src/network/netdev/xfrm.h`, `src/network/networkd-manager.h`, `src/network/networkd-queue.h`, `src/network/networkd-sriov.h`, `src/network/networkd-state-file.h`, `src/shared/condition.h`, `src/shared/conf-parser.h`, `src/shared/netif-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/netdev.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetDev` (struct, line 108)
  - `NetDevVTable` (struct, line 128)
  - `NetDevKind` (enum, line 47)
  - `NetDevState` (enum, line 91)
  - `NetDevCreateType` (enum, line 101)
  - `object_size` (type_alias, line 127) `typedef struct NetDevVTable { /* How much memory does an object of this unit type need */ size_t object_size;`
  - `UPPERCASE` (function, line 207) `static inline MixedCase* UPPERCASE(NetDev *n)`
  - `netdev_get_create_type` (function, line 245) `static inline NetDevCreateType netdev_get_create_type(NetDev *netdev)`
  - `LIST_HEAD` (function, line 116) `LIST_HEAD(Condition, conditions);`
  - `void` (function, line 140) `void (*init)(NetDev *n);`
  - `int` (function, line 150) `int (*fill_message_create)(NetDev *netdev, Link *link, sd_netlink_message *message);`
  - `bool` (function, line 178) `bool (*can_set_mac)(NetDev *netdev, const struct hw_addr_data *hw_addr);`
  - `assert` (function, line 208) `assert(n);`
  - `netdev_attach_name` (function, line 217) `int netdev_attach_name(NetDev *netdev, const char *name);`
  - `netdev_detach_name` (function, line 219) `NetDev* netdev_detach_name(NetDev *netdev, const char *name);`
  - `netdev_detach` (function, line 220) `void netdev_detach(NetDev *netdev);`
  - `netdev_set_ifindex_internal` (function, line 221) `int netdev_set_ifindex_internal(NetDev *netdev, int ifindex);`
  - `netdev_load` (function, line 222) `int netdev_load(Manager *manager);`
  - `netdev_reload` (function, line 224) `int netdev_reload(Manager *manager);`
  - `netdev_load_one` (function, line 225) `int netdev_load_one(Manager *manager, const char *filename, NetDev **ret);`
  - `netdev_drop` (function, line 226) `void netdev_drop(NetDev *netdev);`
  - `netdev_enter_failed` (function, line 227) `void netdev_enter_failed(NetDev *netdev);`
  - `netdev_enter_ready` (function, line 228) `int netdev_enter_ready(NetDev *netdev);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 229) `DECLARE_TRIVIAL_REF_UNREF_FUNC(NetDev, netdev);`
  - `netdev_is_managed` (function, line 233) `bool netdev_is_managed(NetDev *netdev);`
  - `netdev_get` (function, line 235) `int netdev_get(Manager *manager, const char *name, NetDev **ret);`
  - `link_assign_netdev` (function, line 236) `void link_assign_netdev(Link *link);`
  - `netdev_set_ifindex` (function, line 237) `int netdev_set_ifindex(NetDev *netdev, sd_netlink_message *message);`
  - `netdev_generate_hw_addr` (function, line 238) `int netdev_generate_hw_addr(NetDev *netdev, Link *parent, const char *name, const struct hw_addr_data *hw_addr, struct hw_addr_data *ret);`
  - `netdev_needs_reconfigure` (function, line 240) `bool netdev_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type);`
  - `link_request_stacked_netdev` (function, line 242) `int link_request_stacked_netdev(Link *link, NetDev *netdev);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 243) `DECLARE_STRING_TABLE_LOOKUP(netdev_kind, NetDevKind);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 252) `CONFIG_PARSER_PROTOTYPE(config_parse_netdev_kind);`
  - `network_netdev_gperf_lookup` (function, line 257) `const struct ConfigPerfItem* network_netdev_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `log_struct` (function, line 265) `log_struct(level, \ LOG_MESSAGE(fmt, __VA_ARGS__), \ LOG_MESSAGE_ID(message_id), \ LOG_ITEM("INTERFACE=%s", strempty(_ifname)));`
  - `log_interface_full_errno_zerook` (function, line 274) `log_interface_full_errno_zerook(_n ? _n->ifname : NULL, level, error, __VA_ARGS__);`
  - `ASSERT_NON_ZERO` (function, line 280) `ASSERT_NON_ZERO(_error);`
  - `log_netdev_full_errno_zerook` (function, line 281) `log_netdev_full_errno_zerook(netdev, level, _error, __VA_ARGS__);`
  - `netdev_vtable` (variable, line 200) `extern const NetDevVTable * const netdev_vtable[_NETDEV_KIND_MAX];`
  - `HW_ADDR_NONE` (macro, line 11) `#define HW_ADDR_NONE`
  - `NETDEV_COMMON_SECTIONS` (macro, line 12) `#define NETDEV_COMMON_SECTIONS`
  - `NETDEV_OTHER_SECTIONS` (macro, line 15) `#define NETDEV_OTHER_SECTIONS`
  - `NETDEV_VTABLE` (macro, line 202) `#define NETDEV_VTABLE(n)`
  - `DEFINE_NETDEV_CAST` (macro, line 206) `#define DEFINE_NETDEV_CAST(UPPERCASE, MixedCase)`
  - `NETDEV` (macro, line 216) `#define NETDEV(n)`
  - `log_netdev_syntax` (macro, line 260) `#define log_netdev_syntax(netdev, level, message_id, fmt, ...)`
  - `log_netdev_full_errno_zerook` (macro, line 270) `#define log_netdev_full_errno_zerook(netdev, level, error, ...)`
  - `log_netdev_full_errno` (macro, line 276) `#define log_netdev_full_errno(netdev, level, error, ...)`
  - `log_netdev_full` (macro, line 283) `#define log_netdev_full(netdev, level, ...)`
  - `log_netdev_debug` (macro, line 285) `#define log_netdev_debug(netdev, ...)`
  - `log_netdev_info` (macro, line 287) `#define log_netdev_info(netdev, ...)`
  - `log_netdev_notice` (macro, line 288) `#define log_netdev_notice(netdev, ...)`
  - `log_netdev_warning` (macro, line 289) `#define log_netdev_warning(netdev, ...)`
  - `log_netdev_error` (macro, line 290) `#define log_netdev_error(netdev, ...)`
  - `log_netdev_debug_errno` (macro, line 291) `#define log_netdev_debug_errno(netdev, error, ...)`
  - `log_netdev_info_errno` (macro, line 293) `#define log_netdev_info_errno(netdev, error, ...)`
  - `log_netdev_notice_errno` (macro, line 294) `#define log_netdev_notice_errno(netdev, error, ...)`
  - `log_netdev_warning_errno` (macro, line 295) `#define log_netdev_warning_errno(netdev, error, ...)`
  - `log_netdev_error_errno` (macro, line 296) `#define log_netdev_error_errno(netdev, error, ...)`
  - `LOG_NETDEV_MESSAGE` (macro, line 297) `#define LOG_NETDEV_MESSAGE(netdev, fmt, ...)`
  - `LOG_NETDEV_INTERFACE` (macro, line 299) `#define LOG_NETDEV_INTERFACE(netdev)`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/list.h`, `src/network/netdev/netdev-util.h`, `src/network/networkd-forward.h`, `src/shared/log-link.h`
- Imported by: `src/network/netdev/bareudp.h`, `src/network/netdev/batadv.h`, `src/network/netdev/bond.h`, `src/network/netdev/bridge.h`, `src/network/netdev/dummy.h`, `src/network/netdev/fou-tunnel.h`, `src/network/netdev/geneve.h`, `src/network/netdev/hsr.h`, `src/network/netdev/ifb.h`, `src/network/netdev/ipoib.h`, `src/network/netdev/ipvlan.h`, `src/network/netdev/l2tp-tunnel.h`, `src/network/netdev/macsec.h`, `src/network/netdev/macvlan.h`, `src/network/netdev/netdev.c`, `src/network/netdev/nlmon.h`, `src/network/netdev/tunnel.h`, `src/network/netdev/tuntap.h`, `src/network/netdev/vcan.h`, `src/network/netdev/veth.h`, `src/network/netdev/vlan.h`, `src/network/netdev/vrf.h`, `src/network/netdev/vxcan.h`, `src/network/netdev/vxlan.h`, `src/network/netdev/wireguard.h`, `src/network/netdev/wlan.h`, `src/network/netdev/xfrm.h`, `src/network/networkd-queue.c`

## src/network/netdev/nlmon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_nlmon_verify` (function, line 6) `static int netdev_nlmon_verify(NetDev *netdev, const char *filename)`
  - `assert` (function, line 8) `assert(netdev);`
  - `log_netdev_warning` (function, line 12) `log_netdev_warning(netdev, "%s: MACAddress= is not supported. Ignoring", filename);`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/nlmon.h`

## src/network/netdev/nlmon.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLMon` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct NLMon { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 9) `DEFINE_NETDEV_CAST(NLMON, NLMon);`
  - `nlmon_vtable` (variable, line 11) `extern const NetDevVTable nlmon_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/nlmon.c`

## src/network/netdev/tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp4_pd_create_6rd_tunnel_name` (function, line 47) `static int dhcp4_pd_create_6rd_tunnel_name(Link *link)`
  - `dhcp4_pd_create_6rd_tunnel` (function, line 102) `int dhcp4_pd_create_6rd_tunnel(Link *link, link_netlink_message_handler_t callback)`
  - `tunnel_get_local_address` (function, line 189) `static int tunnel_get_local_address(Tunnel *t, Link *link, union in_addr_union *ret)`
  - `netdev_ipip_sit_fill_message_create` (function, line 201) `static int netdev_ipip_sit_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_gre_erspan_fill_message_create` (function, line 291) `static int netdev_gre_erspan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_ip6gre_fill_message_create` (function, line 438) `static int netdev_ip6gre_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_vti_fill_message_create` (function, line 529) `static int netdev_vti_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_ip6tnl_fill_message_create` (function, line 574) `static int netdev_ip6tnl_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_tunnel_is_ready_to_create` (function, line 644) `static int netdev_tunnel_is_ready_to_create(NetDev *netdev, Link *link)`
  - `netdev_tunnel_verify` (function, line 655) `static int netdev_tunnel_verify(NetDev *netdev, const char *filename)`
  - `tunnel_needs_reconfigure` (function, line 738) `static bool tunnel_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `unset_local` (function, line 746) `static int unset_local(Tunnel *t)`
  - `config_parse_tunnel_local_address` (function, line 760) `int config_parse_tunnel_local_address(
                const char *unit,
                const ch...`
  - `unset_remote` (function, line 814) `static int unset_remote(Tunnel *t)`
  - `config_parse_tunnel_remote_address` (function, line 828) `int config_parse_tunnel_remote_address(
                const char *unit,
                const c...`
  - `config_parse_tunnel_key` (function, line 872) `int config_parse_tunnel_key(
                const char *unit,
                const char *filena...`
  - `config_parse_ipv6_flowlabel` (function, line 906) `int config_parse_ipv6_flowlabel(
                const char *unit,
                const char *fi...`
  - `config_parse_encap_limit` (function, line 943) `int config_parse_encap_limit(
                const char *unit,
                const char *filen...`
  - `config_parse_6rd_prefix` (function, line 978) `int config_parse_6rd_prefix(
                const char *unit,
                const char *filena...`
  - `config_parse_erspan_version` (function, line 1015) `int config_parse_erspan_version(
                const char *unit,
                const char *fi...`
  - `config_parse_erspan_index` (function, line 1044) `int config_parse_erspan_index(
                const char *unit,
                const char *file...`
  - `config_parse_erspan_direction` (function, line 1073) `int config_parse_erspan_direction(
                const char *unit,
                const char *...`
  - `config_parse_erspan_hwid` (function, line 1102) `int config_parse_erspan_hwid(
                const char *unit,
                const char *filen...`
  - `netdev_tunnel_init` (function, line 1131) `static void netdev_tunnel_init(NetDev *netdev)`
  - `tunnel_can_set_mac` (function, line 1149) `static bool tunnel_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 44) `DEFINE_STRING_TABLE_LOOKUP(tunnel_mode, TunnelMode);`
  - `assert` (function, line 57) `assert(link);`
  - `memcpy` (function, line 81) `memcpy(ifname, "6rd-", STRLEN("6rd-"));`
  - `assert_cc` (function, line 93) `assert_cc(STRLEN("6rd-") + 10 <= IFNAMSIZ);`
  - `link_ref` (function, line 185) `link_ref(link);`
  - `link_get_local_address` (function, line 198) `return link_get_local_address(link, t->local_type, t->family, NULL, ret);`
  - `SET_FLAG` (function, line 280) `SET_FLAG(flags, SIT_ISATAP, t->isatap);`
  - `assert_not_reached` (function, line 314) `default: assert_not_reached();`
  - `log_netdev_warning_errno` (function, line 729) `default: return log_netdev_warning_errno(netdev, SYNTHETIC_ERRNO(EINVAL), "%s tunnel does not support Mode= setting, ignoring: %s", netdev_kind_to_string(netdev->kind), tunnel_mode_to_string(t->mode))`
  - `log_syntax` (function, line 794) `log_syntax(unit, LOG_WARNING, filename, line, r, "Tunnel address \"%s\" invalid, ignoring assignment: %m", rvalue);`
  - `config_parse_uint8_bounded` (function, line 1038) `return config_parse_uint8_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, 2, true, v);`
  - `config_parse_uint32_bounded` (function, line 1067) `return config_parse_uint32_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, 0x100000 - 1, true, v);`
  - `config_parse_uint16_bounded` (function, line 1125) `return config_parse_uint16_bounded( unit, filename, line, section, section_line, lvalue, rvalue, 0, 63, true, v);`
  - `DEFAULT_IPV6_TTL` (macro, line 22) `#define DEFAULT_IPV6_TTL`
  - `IP6_FLOWINFO_FLOWLABEL` (macro, line 24) `#define IP6_FLOWINFO_FLOWLABEL`
  - `IP6_TNL_F_ALLOW_LOCAL_REMOTE` (macro, line 25) `#define IP6_TNL_F_ALLOW_LOCAL_REMOTE`
  - `HASH_KEY` (macro, line 26) `#define HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/missing-network.h`, `src/basic/parse-util.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_tunnel.h`, `src/include/uapi/linux/ip6_tunnel.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/netdev-util.h`, `src/network/netdev/tunnel.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Tunnel` (struct, line 26)
  - `TunnelMode` (enum, line 10)
  - `IPv6FlowLabel` (enum, line 20)
  - `meta` (type_alias, line 25) `typedef struct Tunnel { NetDev meta;`
  - `TUNNEL` (function, line 84) `static inline Tunnel* TUNNEL(NetDev *netdev)`
  - `dhcp4_pd_create_6rd_tunnel` (function, line 71) `int dhcp4_pd_create_6rd_tunnel(Link *link, link_netlink_message_handler_t callback);`
  - `DEFINE_NETDEV_CAST` (function, line 73) `DEFINE_NETDEV_CAST(IPIP, Tunnel);`
  - `assert` (function, line 86) `assert(netdev);`
  - `IPIP` (function, line 89) `case NETDEV_KIND_IPIP: return IPIP(netdev);`
  - `SIT` (function, line 91) `case NETDEV_KIND_SIT: return SIT(netdev);`
  - `GRE` (function, line 93) `case NETDEV_KIND_GRE: return GRE(netdev);`
  - `GRETAP` (function, line 95) `case NETDEV_KIND_GRETAP: return GRETAP(netdev);`
  - `IP6GRE` (function, line 97) `case NETDEV_KIND_IP6GRE: return IP6GRE(netdev);`
  - `IP6GRETAP` (function, line 99) `case NETDEV_KIND_IP6GRETAP: return IP6GRETAP(netdev);`
  - `VTI` (function, line 101) `case NETDEV_KIND_VTI: return VTI(netdev);`
  - `VTI6` (function, line 103) `case NETDEV_KIND_VTI6: return VTI6(netdev);`
  - `IP6TNL` (function, line 105) `case NETDEV_KIND_IP6TNL: return IP6TNL(netdev);`
  - `ERSPAN` (function, line 107) `case NETDEV_KIND_ERSPAN: return ERSPAN(netdev);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 124) `DECLARE_STRING_TABLE_LOOKUP(tunnel_mode, TunnelMode);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 126) `CONFIG_PARSER_PROTOTYPE(config_parse_tunnel_mode);`
  - `ipip_vtable` (variable, line 113) `extern const NetDevVTable ipip_vtable;`
  - `sit_vtable` (variable, line 115) `extern const NetDevVTable sit_vtable;`
  - `vti_vtable` (variable, line 116) `extern const NetDevVTable vti_vtable;`
  - `vti6_vtable` (variable, line 117) `extern const NetDevVTable vti6_vtable;`
  - `gre_vtable` (variable, line 118) `extern const NetDevVTable gre_vtable;`
  - `gretap_vtable` (variable, line 119) `extern const NetDevVTable gretap_vtable;`
  - `ip6gre_vtable` (variable, line 120) `extern const NetDevVTable ip6gre_vtable;`
  - `ip6gretap_vtable` (variable, line 121) `extern const NetDevVTable ip6gretap_vtable;`
  - `ip6tnl_vtable` (variable, line 122) `extern const NetDevVTable ip6tnl_vtable;`
  - `erspan_vtable` (variable, line 123) `extern const NetDevVTable erspan_vtable;`
- Depends on: `src/network/netdev/fou-tunnel.h`, `src/network/netdev/netdev.h`, `src/network/networkd-link.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/test-network-tables.c`

## src/network/netdev/tuntap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TUNTAP` (function, line 25) `static TunTap* TUNTAP(NetDev *netdev)`
  - `manager_add_tuntap_fd_impl` (function, line 40) `static int manager_add_tuntap_fd_impl(Manager *m, int fd, const char *name)`
  - `manager_add_tuntap_fd` (function, line 60) `int manager_add_tuntap_fd(Manager *m, int fd, const char *name)`
  - `netdev_take_tuntap_fd` (function, line 77) `static int netdev_take_tuntap_fd(Manager *m, const char *ifname)`
  - `netdev_push_tuntap_fd` (function, line 91) `static int netdev_push_tuntap_fd(NetDev *netdev, int fd)`
  - `manager_close_and_notify_tuntap_fd` (function, line 110) `static void manager_close_and_notify_tuntap_fd(Manager *m, const char *ifname)`
  - `manager_clear_unmanaged_tuntap_fds` (function, line 119) `void manager_clear_unmanaged_tuntap_fds(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 125) `HASHMAP_FOREACH_KEY(p, name, m->tuntap_fds_by_name)`
  - `netdev_create_tuntap` (function, line 135) `static int netdev_create_tuntap(NetDev *netdev)`
  - `tuntap_drop` (function, line 200) `static void tuntap_drop(NetDev *netdev)`
  - `tuntap_done` (function, line 206) `static void tuntap_done(NetDev *netdev)`
  - `tuntap_init` (function, line 213) `static void tuntap_init(NetDev *netdev)`
  - `tuntap_verify` (function, line 220) `static int tuntap_verify(NetDev *netdev, const char *filename)`
  - `assert` (function, line 27) `assert(netdev);`
  - `TAP` (function, line 30) `case NETDEV_KIND_TAP: return TAP(netdev);`
  - `TUN` (function, line 32) `case NETDEV_KIND_TUN: return TUN(netdev);`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 38) `DEFINE_PRIVATE_HASH_OPS_FULL(named_fd_hash_ops, char, string_hash_func, string_compare_func, free, void, close_fd_ptr);`
  - `TAKE_PTR` (function, line 56) `TAKE_PTR(tuntap_name);`
  - `PTR_TO_FD` (function, line 88) `return PTR_TO_FD(p);`
  - `close_and_notify_warn` (function, line 117) `close_and_notify_warn(netdev_take_tuntap_fd(m, ifname), fdname);`
  - `strncpy` (function, line 161) `strncpy(ifr.ifr_name, netdev->ifname, IFNAMSIZ-1);`
  - `netdev_enter_ready` (function, line 196) `netdev_enter_ready(netdev);`
  - `TUN_DEV` (macro, line 23) `#define TUN_DEV`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/if_tun.h`, `src/network/netdev/tuntap.h`, `src/network/networkd-manager.h`, `src/shared/daemon-util.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/systemd/sd-messages.h`

## src/network/netdev/tuntap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TunTap` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct TunTap { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 19) `DEFINE_NETDEV_CAST(TUN, TunTap);`
  - `manager_add_tuntap_fd` (function, line 24) `int manager_add_tuntap_fd(Manager *m, int fd, const char *name);`
  - `manager_clear_unmanaged_tuntap_fds` (function, line 26) `void manager_clear_unmanaged_tuntap_fds(Manager *m);`
  - `tun_vtable` (variable, line 22) `extern const NetDevVTable tun_vtable;`
  - `tap_vtable` (variable, line 23) `extern const NetDevVTable tap_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/tuntap.c`, `src/network/networkd-manager.c`

## src/network/netdev/vcan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vcan.h`

## src/network/netdev/vcan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VCan` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct VCan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 9) `DEFINE_NETDEV_CAST(VCAN, VCan);`
  - `vcan_vtable` (variable, line 11) `extern const NetDevVTable vcan_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vcan.c`

## src/network/netdev/veth.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_veth_fill_message_create` (function, line 11) `static int netdev_veth_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_veth_verify` (function, line 53) `static int netdev_veth_verify(NetDev *netdev, const char *filename)`
  - `netdev_veth_attach` (function, line 70) `static int netdev_veth_attach(NetDev *netdev)`
  - `netdev_veth_detach` (function, line 77) `static void netdev_veth_detach(NetDev *netdev)`
  - `netdev_veth_set_ifindex` (function, line 83) `static int netdev_veth_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_veth_get_ifindex` (function, line 118) `static int netdev_veth_get_ifindex(NetDev *netdev, const char *name)`
  - `veth_done` (function, line 132) `static void veth_done(NetDev *netdev)`
  - `assert` (function, line 13) `assert(!link);`
  - `log_netdev_debug` (function, line 35) `log_netdev_debug(netdev, "Using MAC address for peer: %s", HW_ADDR_TO_STR(&hw_addr));`
  - `netdev_attach_name` (function, line 75) `return netdev_attach_name(netdev, v->ifname_peer);`
  - `netdev_detach_name` (function, line 80) `netdev_detach_name(netdev, v->ifname_peer);`
  - `log_netdev_warning_errno` (function, line 109) `return log_netdev_warning_errno(netdev, SYNTHETIC_ERRNO(EINVAL), "Received netlink message with unexpected interface name %s (index=%i).", name, ifindex);`
  - `free` (function, line 135) `free(v->ifname_peer);`
- Depends on: `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/veth.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/veth.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Veth` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct Veth { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 13) `DEFINE_NETDEV_CAST(VETH, Veth);`
  - `veth_vtable` (variable, line 15) `extern const NetDevVTable veth_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/veth.c`

## src/network/netdev/vlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vlan_fill_message_create` (function, line 16) `static int netdev_vlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `SET_FOREACH` (function, line 65) `SET_FOREACH(m, v->egress_qos_maps)`
  - `SET_FOREACH` (function, line 83) `SET_FOREACH(m, v->ingress_qos_maps)`
  - `vlan_qos_maps_hash_func` (function, line 97) `static void vlan_qos_maps_hash_func(const struct ifla_vlan_qos_mapping *x, struct siphash *state)`
  - `vlan_qos_maps_compare_func` (function, line 102) `static int vlan_qos_maps_compare_func(const struct ifla_vlan_qos_mapping *a, const struct ifla_vl...`
  - `config_parse_vlan_qos_maps` (function, line 119) `int config_parse_vlan_qos_maps(
                const char *unit,
                const char *fil...`
  - `netdev_vlan_verify` (function, line 181) `static int netdev_vlan_verify(NetDev *netdev, const char *filename)`
  - `vlan_done` (function, line 194) `static void vlan_done(NetDev *netdev)`
  - `vlan_init` (function, line 201) `static void vlan_init(NetDev *netdev)`
  - `assert` (function, line 18) `assert(link);`
  - `SET_FLAG` (function, line 37) `SET_FLAG(flags.flags, VLAN_FLAG_GVRP, v->gvrp);`
  - `siphash24_compress_typesafe` (function, line 99) `siphash24_compress_typesafe(x->from, state);`
  - `CMP` (function, line 109) `return CMP(a->to, b->to);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 112) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( vlan_qos_maps_hash_ops, struct ifla_vlan_qos_mapping, vlan_qos_maps_hash_func, vlan_qos_maps_compare_func, free);`
  - `log_syntax` (function, line 153) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s, ignoring: %s", lvalue, rvalue);`
  - `log_netdev_warning` (function, line 188) `log_netdev_warning(netdev, "VLAN without valid Id (%"PRIu16") configured in %s.", v->id, filename);`
  - `set_free` (function, line 197) `set_free(v->egress_qos_maps);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_vlan.h`, `src/network/netdev/vlan.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VLan` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct VLan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 21) `DEFINE_NETDEV_CAST(VLAN, VLan);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 24) `CONFIG_PARSER_PROTOTYPE(config_parse_vlan_qos_maps);`
  - `vlan_vtable` (variable, line 23) `extern const NetDevVTable vlan_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vlan.c`, `src/network/networkd-lldp-tx.c`

## src/network/netdev/vrf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vrf_fill_message_create` (function, line 8) `static int netdev_vrf_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `vrf_can_set_mac` (function, line 22) `static bool vrf_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `assert` (function, line 10) `assert(!link);`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vrf.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vrf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Vrf` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct Vrf { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 11) `DEFINE_NETDEV_CAST(VRF, Vrf);`
  - `vrf_vtable` (variable, line 13) `extern const NetDevVTable vrf_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vrf.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-route.c`

## src/network/netdev/vxcan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vxcan_fill_message_create` (function, line 10) `static int netdev_vxcan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_vxcan_verify` (function, line 34) `static int netdev_vxcan_verify(NetDev *netdev, const char *filename)`
  - `netdev_vxcan_attach` (function, line 50) `static int netdev_vxcan_attach(NetDev *netdev)`
  - `netdev_vxcan_detach` (function, line 57) `static void netdev_vxcan_detach(NetDev *netdev)`
  - `netdev_vxcan_set_ifindex` (function, line 63) `static int netdev_vxcan_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_vxcan_get_ifindex` (function, line 97) `static int netdev_vxcan_get_ifindex(NetDev *netdev, const char *name)`
  - `vxcan_done` (function, line 111) `static void vxcan_done(NetDev *netdev)`
  - `assert` (function, line 12) `assert(!link);`
  - `netdev_attach_name` (function, line 54) `return netdev_attach_name(netdev, v->ifname_peer);`
  - `netdev_detach_name` (function, line 60) `netdev_detach_name(netdev, v->ifname_peer);`
  - `log_netdev_debug` (function, line 85) `log_netdev_debug(netdev, "Peer interface %s gained index %i.", v->ifname_peer, ifindex);`
  - `log_netdev_warning_errno` (function, line 88) `return log_netdev_warning_errno(netdev, SYNTHETIC_ERRNO(EINVAL), "Received netlink message with unexpected interface name %s (ifindex=%i).", name, ifindex);`
  - `free` (function, line 114) `free(v->ifname_peer);`
- Depends on: `src/basic/string-util.h`, `src/include/uapi/linux/can/vxcan.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vxcan.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vxcan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxCan` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct VxCan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 12) `DEFINE_NETDEV_CAST(VXCAN, VxCan);`
  - `vxcan_vtable` (variable, line 14) `extern const NetDevVTable vxcan_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vxcan.c`

## src/network/netdev/vxlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vxlan_get_local_address` (function, line 24) `static int vxlan_get_local_address(VxLan *v, Link *link, int *ret_family, union in_addr_union *re...`
  - `netdev_vxlan_fill_message_create` (function, line 38) `static int netdev_vxlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `vxlan_can_set_mac` (function, line 208) `static bool vxlan_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `vxlan_can_set_mtu` (function, line 212) `static bool vxlan_can_set_mtu(NetDev *netdev, uint32_t mtu)`
  - `config_parse_vxlan_address` (function, line 219) `int config_parse_vxlan_address(
                const char *unit,
                const char *fil...`
  - `config_parse_port_range` (function, line 298) `int config_parse_port_range(
                const char *unit,
                const char *filena...`
  - `config_parse_flow_label` (function, line 325) `int config_parse_flow_label(
                const char *unit,
                const char *filena...`
  - `config_parse_vxlan_ttl` (function, line 363) `int config_parse_vxlan_ttl(
                const char *unit,
                const char *filenam...`
  - `netdev_vxlan_verify` (function, line 399) `static int netdev_vxlan_verify(NetDev *netdev, const char *filename)`
  - `vxlan_needs_reconfigure` (function, line 437) `static bool vxlan_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `netdev_vxlan_is_ready_to_create` (function, line 445) `static int netdev_vxlan_is_ready_to_create(NetDev *netdev, Link *link)`
  - `vxlan_init` (function, line 454) `static void vxlan_init(NetDev *netdev)`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 21) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(df, VxLanDF, NETDEV_VXLAN_DF_YES);`
  - `assert` (function, line 26) `assert(v);`
  - `link_get_local_address` (function, line 35) `return link_get_local_address(link, v->local_type, v->local_family, ret_family, ret_address);`
  - `assert_not_reached` (function, line 247) `else assert_not_reached();`
  - `log_syntax` (function, line 270) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse %s=, ignoring assignment: %s", lvalue, rvalue);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vxlan.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vxlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxLan` (struct, line 20)
  - `VxLanDF` (enum, line 12)
  - `meta` (type_alias, line 19) `typedef struct VxLan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 64) `DEFINE_NETDEV_CAST(VXLAN, VxLan);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 67) `DECLARE_STRING_TABLE_LOOKUP(df, VxLanDF);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 69) `CONFIG_PARSER_PROTOTYPE(config_parse_vxlan_address);`
  - `vxlan_vtable` (variable, line 66) `extern const NetDevVTable vxlan_vtable;`
  - `VXLAN_VID_MAX` (macro, line 8) `#define VXLAN_VID_MAX`
  - `VXLAN_FLOW_LABEL_MAX_MASK` (macro, line 10) `#define VXLAN_FLOW_LABEL_MAX_MASK`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vxlan.c`, `src/network/networkd-bridge-fdb.c`

## src/network/netdev/wireguard.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wireguard_peer_clear_ipmasks` (function, line 38) `static void wireguard_peer_clear_ipmasks(WireguardPeer *peer)`
  - `wireguard_peer_free` (function, line 44) `static WireguardPeer* wireguard_peer_free(WireguardPeer *peer)`
  - `wireguard_peer_new_static` (function, line 78) `static int wireguard_peer_new_static(Wireguard *w, const char *filename, unsigned section_line, W...`
  - `wireguard_set_ipmask_one` (function, line 118) `static int wireguard_set_ipmask_one(NetDev *netdev, sd_netlink_message *message, const WireguardI...`
  - `wireguard_set_peer_one` (function, line 157) `static int wireguard_set_peer_one(NetDev *netdev, sd_netlink_message *message, const WireguardPee...`
  - `LIST_FOREACH` (function, line 203) `LIST_FOREACH(ipmasks, mask, start)`
  - `wireguard_set_interface` (function, line 232) `static int wireguard_set_interface(NetDev *netdev)`
  - `LIST_FOREACH` (function, line 280) `LIST_FOREACH(peers, peer, peer_start)`
  - `on_resolve_retry` (function, line 304) `static int on_resolve_retry(sd_event_source *s, usec_t usec, void *userdata)`
  - `peer_next_resolve_usec` (function, line 321) `static usec_t peer_next_resolve_usec(WireguardPeer *peer)`
  - `wireguard_peer_resolve_handler` (function, line 334) `static int wireguard_peer_resolve_handler(
              sd_resolve_query *q,
              int r...`
  - `peer_resolve_endpoint` (function, line 394) `static int peer_resolve_endpoint(WireguardPeer *peer)`
  - `wireguard_resolve_endpoints` (function, line 438) `static void wireguard_resolve_endpoints(NetDev *netdev)`
  - `netdev_wireguard_post_create` (function, line 447) `static int netdev_wireguard_post_create(NetDev *netdev, Link *link)`
  - `config_parse_wireguard_listen_port` (function, line 455) `int config_parse_wireguard_listen_port(
                const char *unit,
                const c...`
  - `wireguard_decode_key_and_warn` (function, line 487) `static int wireguard_decode_key_and_warn(
                const char *rvalue,
                uin...`
  - `config_parse_wireguard_private_key` (function, line 545) `int config_parse_wireguard_private_key(
                const char *unit,
                const c...`
  - `config_parse_wireguard_private_key_file` (function, line 562) `int config_parse_wireguard_private_key_file(
                const char *unit,
                co...`
  - `config_parse_wireguard_peer_key` (function, line 592) `int config_parse_wireguard_peer_key(
                const char *unit,
                const char...`
  - `config_parse_wireguard_peer_key_file` (function, line 622) `int config_parse_wireguard_peer_key_file(
                const char *unit,
                const...`
  - `config_parse_wireguard_allowed_ips` (function, line 672) `int config_parse_wireguard_allowed_ips(
                const char *unit,
                const c...`
  - `config_parse_wireguard_endpoint` (function, line 750) `int config_parse_wireguard_endpoint(
                const char *unit,
                const char...`
  - `config_parse_wireguard_keepalive` (function, line 863) `int config_parse_wireguard_keepalive(
                const char *unit,
                const cha...`
  - `config_parse_wireguard_route_table` (function, line 904) `int config_parse_wireguard_route_table(
                const char *unit,
                const c...`
  - `config_parse_wireguard_peer_route_table` (function, line 940) `int config_parse_wireguard_peer_route_table(
                const char *unit,
                co...`
  - `config_parse_wireguard_route_priority` (function, line 991) `int config_parse_wireguard_route_priority(
                const char *unit,
                cons...`
  - `config_parse_wireguard_peer_route_priority` (function, line 1025) `int config_parse_wireguard_peer_route_priority(
                const char *unit,
               ...`
  - `wireguard_init` (function, line 1071) `static void wireguard_init(NetDev *netdev)`
  - `wireguard_done` (function, line 1077) `static void wireguard_done(NetDev *netdev)`
  - `wireguard_read_key_file` (function, line 1088) `static int wireguard_read_key_file(const char *filename, uint8_t dest[static WG_KEY_LEN])`
  - `wireguard_peer_verify` (function, line 1116) `static int wireguard_peer_verify(WireguardPeer *peer)`
  - `wireguard_read_default_key_cred` (function, line 1148) `static int wireguard_read_default_key_cred(NetDev *netdev, const char *filename)`
  - `wireguard_verify` (function, line 1197) `static int wireguard_verify(NetDev *netdev, const char *filename)`
  - `LIST_FOREACH` (function, line 1213) `LIST_FOREACH(peers, peer, w->peers)`
  - `LIST_FOREACH` (function, line 1222) `LIST_FOREACH(ipmasks, ipmask, peer->ipmasks)`
  - `assert` (function, line 40) `assert(peer);`
  - `LIST_CLEAR` (function, line 41) `LIST_CLEAR(ipmasks, peer->ipmasks, free);`
  - `LIST_REMOVE` (function, line 50) `LIST_REMOVE(peers, peer->wireguard->peers, peer);`
  - `config_section_free` (function, line 55) `config_section_free(peer->section);`
  - `free` (function, line 59) `free(peer->endpoint_host);`
  - `explicit_bzero_safe` (function, line 64) `explicit_bzero_safe(peer->preshared_key, WG_KEY_LEN);`
  - `sd_event_source_disable_unref` (function, line 65) `sd_event_source_disable_unref(peer->resolve_retry_event_source);`
  - `sd_resolve_query_unref` (function, line 67) `sd_resolve_query_unref(peer->resolve_query);`
  - `mfree` (function, line 68) `return mfree(peer);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 71) `DEFINE_SECTION_CLEANUP_FUNCTIONS(WireguardPeer, wireguard_peer_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 73) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( wireguard_peer_hash_ops_by_section, ConfigSection, config_section_hash_func, config_section_compare_func, WireguardPeer, wireguard_peer_free);`
  - `LIST_PREPEND` (function, line 108) `LIST_PREPEND(peers, w->peers, peer);`
  - `log_netdev_warning` (function, line 353) `log_netdev_warning(netdev, "Failed to resolve host '%s:%s', ignoring: %s", peer->endpoint_host, peer->endpoint_port, gai_strerror(ret));`
  - `memcpy` (function, line 365) `memcpy(&peer->endpoint, ai->ai_addr, ai->ai_addrlen);`
  - `log_syntax` (function, line 480) `log_syntax(unit, LOG_WARNING, filename, line, r, "Invalid port specification, ignoring assignment: %s", rvalue);`
  - `memzero` (function, line 508) `memzero(ret, WG_KEY_LEN);`
  - `free_and_replace` (function, line 589) `return free_and_replace(w->private_key_file, path);`
  - `streq` (function, line 614) `streq(lvalue, "PublicKey") ? peer->public_key : peer->preshared_key, unit, filename, line, lvalue);`
  - `TAKE_PTR` (function, line 618) `TAKE_PTR(peer);`
  - `assert_not_reached` (function, line 652) `else assert_not_reached();`
  - `assert_se` (function, line 727) `assert_se(in_addr_mask(family, &masked, prefixlen) >= 0);`
  - `hashmap_free` (function, line 1083) `hashmap_free(w->peers_by_section);`
  - `set_free` (function, line 1085) `set_free(w->routes);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/wireguard.h`, `src/network/networkd-manager.h`, `src/network/networkd-route-util.h`, `src/network/networkd-route.h`, `src/network/networkd-util.h`, `src/shared/conf-parser.h`, `src/shared/creds-util.h`, `src/shared/dns-domain.h`, `src/shared/parse-helpers.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-resolve.h`

## src/network/netdev/wireguard.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WireguardIPmask` (struct, line 13)
  - `WireguardPeer` (struct, line 21)
  - `Wireguard` (struct, line 49)
  - `family` (type_alias, line 12) `typedef struct WireguardIPmask { uint16_t family;`
  - `meta` (type_alias, line 48) `typedef struct Wireguard { NetDev meta;`
  - `LIST_FIELDS` (function, line 17) `LIST_FIELDS(struct WireguardIPmask, ipmasks);`
  - `LIST_HEAD` (function, line 44) `LIST_HEAD(WireguardIPmask, ipmasks);`
  - `DEFINE_NETDEV_CAST` (function, line 66) `DEFINE_NETDEV_CAST(WIREGUARD, Wireguard);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 69) `CONFIG_PARSER_PROTOTYPE(config_parse_wireguard_allowed_ips);`
  - `wireguard_vtable` (variable, line 68) `extern const NetDevVTable wireguard_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/basic/socket-util.h`, `src/include/uapi/linux/wireguard.h`, `src/network/netdev/netdev.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/wireguard.c`

## src/network/netdev/wlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wlan_done` (function, line 14) `static void wlan_done(NetDev *netdev)`
  - `wlan_init` (function, line 20) `static void wlan_init(NetDev *netdev)`
  - `wlan_get_wiphy` (function, line 27) `static int wlan_get_wiphy(NetDev *netdev, Wiphy **ret)`
  - `wlan_is_ready_to_create` (function, line 39) `static int wlan_is_ready_to_create(NetDev *netdev, Link *link)`
  - `wlan_fill_message` (function, line 43) `static int wlan_fill_message(NetDev *netdev, sd_netlink_message *m)`
  - `wlan_create_handler` (function, line 79) `static int wlan_create_handler(sd_netlink *genl, sd_netlink_message *m, NetDev *netdev)`
  - `wlan_create` (function, line 100) `static int wlan_create(NetDev *netdev)`
  - `wlan_verify` (function, line 125) `static int wlan_verify(NetDev *netdev, const char *filename)`
  - `config_parse_wiphy` (function, line 143) `int config_parse_wiphy(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_wlan_iftype` (function, line 182) `int config_parse_wlan_iftype(
                const char *unit,
                const char *filen...`
  - `wiphy_get_by_index` (function, line 36) `return wiphy_get_by_index(netdev->manager, w->wiphy_index, ret);`
  - `assert` (function, line 82) `assert(netdev);`
  - `log_netdev_warning_errno` (function, line 91) `log_netdev_warning_errno(netdev, r, "WLAN interface could not be created: %m");`
  - `netdev_enter_failed` (function, line 92) `netdev_enter_failed(netdev);`
  - `log_netdev_debug` (function, line 96) `log_netdev_debug(netdev, "WLAN interface is created.");`
  - `netdev_ref` (function, line 121) `netdev_ref(netdev);`
  - `log_syntax` (function, line 210) `log_syntax(unit, LOG_WARNING, filename, line, t, "Failed to parse wlan interface type, ignoring assignment: %s", rvalue);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/wlan.h`, `src/network/networkd-manager.h`, `src/network/networkd-wiphy.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/wlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WLan` (struct, line 9)
  - `meta` (type_alias, line 8) `typedef struct WLan { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 17) `DEFINE_NETDEV_CAST(WLAN, WLan);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 20) `CONFIG_PARSER_PROTOTYPE(config_parse_wiphy);`
  - `wlan_vtable` (variable, line 19) `extern const NetDevVTable wlan_vtable;`
- Depends on: `src/include/uapi/linux/nl80211.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/wlan.c`

## src/network/netdev/xfrm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xfrm_fill_message_create` (function, line 10) `static int xfrm_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *message)`
  - `xfrm_verify` (function, line 29) `static int xfrm_verify(NetDev *netdev, const char *filename)`
  - `assert` (function, line 12) `assert(message);`
- Depends on: `src/basic/missing-network.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/xfrm.h`, `src/network/networkd-link.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/xfrm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Xfrm` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Xfrm { NetDev meta;`
  - `DEFINE_NETDEV_CAST` (function, line 13) `DEFINE_NETDEV_CAST(XFRM, Xfrm);`
  - `xfrm_vtable` (variable, line 15) `extern const NetDevVTable xfrm_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/xfrm.c`
