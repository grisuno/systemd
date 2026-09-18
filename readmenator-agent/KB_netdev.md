# Subsystem: netdev

## src/network/netdev/bareudp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `netdev_bare_udp_fill_message_create` (function, line 22) `static int netdev_bare_udp_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_bare_udp_verify` (function, line 45) `static int netdev_bare_udp_verify(NetDev *netdev, const char *filename)`
  - `bare_udp_init` (function, line 61) `static void bare_udp_init(NetDev *netdev)`
- Depends on: `src/basic/string-table.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/bareudp.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/bareudp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `BareUDP` (struct, line 17)
  - `BareUDPProtocol` (enum, line 8)
  - `meta` (type_alias, line 16) `typedef struct BareUDP { NetDev meta;`
  - `bare_udp_vtable` (variable, line 26) `extern const NetDevVTable bare_udp_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bareudp.c`, `src/network/netdev/netdev.c`

## src/network/netdev/batadv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `batadv_init` (function, line 14) `static void batadv_init(NetDev *n)`
  - `config_parse_badadv_bandwidth` (function, line 53) `int config_parse_badadv_bandwidth (
                const char *unit,
                const char ...`
  - `netdev_batman_set_handler` (function, line 92) `static int netdev_batman_set_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_batadv_post_create_message` (function, line 109) `static int netdev_batadv_post_create_message(NetDev *netdev, sd_netlink_message *message)`
  - `netdev_batadv_post_create` (function, line 156) `static int netdev_batadv_post_create(NetDev *netdev, Link *link)`
  - `netdev_batadv_fill_message_create` (function, line 183) `static int netdev_batadv_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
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
  - `batadv_vtable` (variable, line 43) `extern const NetDevVTable batadv_vtable;`
  - `BATADV_GENL_NAME` (macro, line 10) `#define BATADV_GENL_NAME`
- Depends on: `src/include/uapi/linux/batman_adv.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/batadv.c`, `src/network/netdev/netdev.c`

## src/network/netdev/bond.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_bond_fill_message_create` (function, line 62) `static int netdev_bond_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `ORDERED_SET_FOREACH` (function, line 237) `ORDERED_SET_FOREACH(val, b->arp_ip_targets)`
  - `config_parse_arp_ip_target_address` (function, line 251) `int config_parse_arp_ip_target_address(
                const char *unit,
                const c...`
  - `config_parse_ad_actor_sys_prio` (function, line 318) `int config_parse_ad_actor_sys_prio(
                const char *unit,
                const char ...`
  - `config_parse_ad_user_port_key` (function, line 343) `int config_parse_ad_user_port_key(
                const char *unit,
                const char *...`
  - `config_parse_ad_actor_system` (function, line 368) `int config_parse_ad_actor_system(
                const char *unit,
                const char *f...`
  - `bond_done` (function, line 407) `static void bond_done(NetDev *netdev)`
  - `bond_init` (function, line 413) `static void bond_init(NetDev *netdev)`
  - `notifications` (function, line 43) `* Number of peer notifications (gratuitous ARPs and * unsolicited IPv6 Neighbor Advertisements) to be issued after a * failover event. */ #define GRATUITOUS_ARP_MIN 0 #define GRATUITOUS_ARP_MAX 255 #d`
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
  - `bond_vtable` (variable, line 46) `extern const NetDevVTable bond_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/bond-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bond.c`, `src/network/netdev/netdev.c`

## src/network/netdev/bridge.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_bridge_set_handler` (function, line 32) `static int netdev_bridge_set_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_bridge_post_create_message` (function, line 49) `static int netdev_bridge_post_create_message(NetDev *netdev, sd_netlink_message *req)`
  - `netdev_bridge_post_create` (function, line 169) `static int netdev_bridge_post_create(NetDev *netdev, Link *link)`
  - `config_parse_bridge_igmp_version` (function, line 196) `int config_parse_bridge_igmp_version(
                const char *unit,
                const cha...`
  - `config_parse_bridge_port_priority` (function, line 226) `int config_parse_bridge_port_priority(
                const char *unit,
                const ch...`
  - `config_parse_bridge_fdb_max_learned` (function, line 250) `int config_parse_bridge_fdb_max_learned(
                const char *unit,
                const ...`
  - `bridge_init` (function, line 284) `static void bridge_init(NetDev *netdev)`
  - `bridge_can_set_mac` (function, line 298) `static bool bridge_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_bridge.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/bridge.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/bridge.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bridge` (struct, line 10)
  - `MulticastRouter` (enum, line 32)
  - `meta` (type_alias, line 9) `typedef struct Bridge { NetDev meta;`
  - `bridge_vtable` (variable, line 42) `extern const NetDevVTable bridge_vtable;`
  - `LINK_BRIDGE_PORT_PRIORITY_INVALID` (macro, line 7) `#define LINK_BRIDGE_PORT_PRIORITY_INVALID`
  - `LINK_BRIDGE_PORT_PRIORITY_MAX` (macro, line 8) `#define LINK_BRIDGE_PORT_PRIORITY_MAX`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/bridge.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.h`

## src/network/netdev/dummy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_can_set_mac` (function, line 7) `static bool dummy_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/dummy.h`

## src/network/netdev/dummy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Dummy` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Dummy { NetDev meta;`
  - `dummy_vtable` (variable, line 12) `extern const NetDevVTable dummy_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/dummy.c`, `src/network/netdev/netdev.c`

## src/network/netdev/fou-tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_fill_fou_tunnel_message` (function, line 22) `static int netdev_fill_fou_tunnel_message(NetDev *netdev, sd_netlink_message *m)`
  - `netdev_create_fou_tunnel_message` (function, line 83) `static int netdev_create_fou_tunnel_message(NetDev *netdev, sd_netlink_message **ret)`
  - `fou_tunnel_create_handler` (function, line 102) `static int fou_tunnel_create_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_fou_tunnel_create` (function, line 122) `static int netdev_fou_tunnel_create(NetDev *netdev)`
  - `config_parse_fou_tunnel_address` (function, line 144) `int config_parse_fou_tunnel_address(
                const char *unit,
                const char...`
  - `netdev_fou_tunnel_verify` (function, line 178) `static int netdev_fou_tunnel_verify(NetDev *netdev, const char *filename)`
  - `fou_tunnel_init` (function, line 211) `static void fou_tunnel_init(NetDev *netdev)`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/fou.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/fou-tunnel.h`, `src/network/networkd-manager.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/fou-tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FouTunnel` (struct, line 18)
  - `FooOverUDPEncapType` (enum, line 10)
  - `meta` (type_alias, line 17) `typedef struct FouTunnel { NetDev meta;`
  - `foutnl_vtable` (variable, line 35) `extern const NetDevVTable foutnl_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/fou.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/fou-tunnel.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.h`

## src/network/netdev/geneve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_geneve_fill_message_create` (function, line 25) `static int netdev_geneve_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `config_parse_geneve_vni` (function, line 99) `int config_parse_geneve_vni(
                const char *unit,
                const char *filena...`
  - `config_parse_geneve_address` (function, line 124) `int config_parse_geneve_address(
                const char *unit,
                const char *fi...`
  - `config_parse_geneve_flow_label` (function, line 165) `int config_parse_geneve_flow_label(
                const char *unit,
                const char ...`
  - `config_parse_geneve_ttl` (function, line 203) `int config_parse_geneve_ttl(
                const char *unit,
                const char *filena...`
  - `netdev_geneve_verify` (function, line 239) `static int netdev_geneve_verify(NetDev *netdev, const char *filename)`
  - `geneve_can_set_mac` (function, line 251) `static bool geneve_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `geneve_init` (function, line 255) `static void geneve_init(NetDev *netdev)`
  - `GENEVE_FLOW_LABEL_MAX_MASK` (macro, line 13) `#define GENEVE_FLOW_LABEL_MAX_MASK`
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
  - `geneve_vtable` (variable, line 45) `extern const NetDevVTable geneve_vtable;`
  - `GENEVE_VID_MAX` (macro, line 10) `#define GENEVE_VID_MAX`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/geneve.c`, `src/network/netdev/netdev.c`

## src/network/netdev/hsr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hsr_get_port_links` (function, line 22) `static int hsr_get_port_links(NetDev *netdev, Link **ret1, Link **ret2)`
  - `netdev_hsr_fill_message_create` (function, line 43) `static int netdev_hsr_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_hsr_config_verify` (function, line 77) `static int netdev_hsr_config_verify(NetDev *netdev, const char *filename)`
  - `netdev_hsr_is_ready_to_create` (function, line 99) `static int netdev_hsr_is_ready_to_create(NetDev *netdev, Link *link)`
  - `netdev_hsr_done` (function, line 103) `static void netdev_hsr_done(NetDev *netdev)`
  - `netdev_hsr_init` (function, line 109) `static void netdev_hsr_init(NetDev *netdev)`
- Depends on: `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/hsr.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/hsr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Hsr` (struct, line 15)
  - `HsrProtocol` (enum, line 8)
  - `meta` (type_alias, line 14) `typedef struct Hsr { NetDev meta;`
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
  - `ifb_vtable` (variable, line 13) `extern const NetDevVTable ifb_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/ifb.c`, `src/network/netdev/netdev.c`

## src/network/netdev/ipoib.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_ipoib_init` (function, line 19) `static void netdev_ipoib_init(NetDev *netdev)`
  - `netdev_ipoib_fill_message_create` (function, line 26) `static int netdev_ipoib_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `ipoib_set_netlink_message` (function, line 54) `int ipoib_set_netlink_message(Link *link, sd_netlink_message *m)`
  - `config_parse_ipoib_pkey` (function, line 100) `int config_parse_ipoib_pkey(
                const char *unit,
                const char *filena...`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/ipoib.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/ipoib.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPoIB` (struct, line 13)
  - `IPoIBMode` (enum, line 6)
  - `meta` (type_alias, line 12) `typedef struct IPoIB { NetDev meta;`
  - `ipoib_set_netlink_message` (function, line 24) `int ipoib_set_netlink_message(Link *link, sd_netlink_message *m);`
  - `ipoib_vtable` (variable, line 22) `extern const NetDevVTable ipoib_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/ipoib.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.h`

## src/network/netdev/ipvlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_ipvlan_fill_message_create` (function, line 15) `static int netdev_ipvlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `ipvlan_can_set_mac` (function, line 38) `static bool ipvlan_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `ipvlan_init` (function, line 45) `static void ipvlan_init(NetDev *netdev)`
  - `link_get_ipvlan_mode` (function, line 76) `IPVlanMode link_get_ipvlan_mode(Link *link)`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/ipvlan.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/shared/ipvlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/ipvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPVlan` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct IPVlan { NetDev meta;`
  - `ipvlan_vtable` (variable, line 17) `extern const NetDevVTable ipvlan_vtable;`
  - `ipvtap_vtable` (variable, line 18) `extern const NetDevVTable ipvtap_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/ipvlan-util.h`
- Imported by: `src/network/netdev/ipvlan.c`, `src/network/netdev/netdev.c`, `src/network/networkd-ipv4acd.c`

## src/network/netdev/l2tp-tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `l2tp_session_free` (function, line 46) `static L2tpSession* l2tp_session_free(L2tpSession *s)`
  - `l2tp_session_new_static` (function, line 65) `static int l2tp_session_new_static(L2tpTunnel *t, const char *filename, unsigned section_line, L2...`
  - `netdev_l2tp_create_message_tunnel` (function, line 103) `static int netdev_l2tp_create_message_tunnel(NetDev *netdev, union in_addr_union *local_address, ...`
  - `netdev_l2tp_create_message_session` (function, line 193) `static int netdev_l2tp_create_message_session(NetDev *netdev, L2tpSession *session, sd_netlink_me...`
  - `link_get_l2tp_local_address` (function, line 256) `static int link_get_l2tp_local_address(Link *link, L2tpTunnel *t, union in_addr_union *ret)`
  - `SET_FOREACH` (function, line 262) `SET_FOREACH(a, link->addresses)`
  - `l2tp_get_local_address` (function, line 287) `static int l2tp_get_local_address(NetDev *netdev, union in_addr_union *ret)`
  - `HASHMAP_FOREACH` (function, line 353) `HASHMAP_FOREACH(link, netdev->manager->links_by_index)`
  - `l2tp_session_destroy_callback` (function, line 364) `static void l2tp_session_destroy_callback(L2tpSession *session)`
  - `l2tp_create_session_handler` (function, line 371) `static int l2tp_create_session_handler(sd_netlink *rtnl, sd_netlink_message *m, L2tpSession *sess...`
  - `l2tp_create_session` (function, line 393) `static int l2tp_create_session(NetDev *netdev, L2tpSession *session)`
  - `l2tp_create_tunnel_handler` (function, line 415) `static int l2tp_create_tunnel_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `l2tp_create_tunnel` (function, line 440) `static int l2tp_create_tunnel(NetDev *netdev)`
  - `netdev_l2tp_is_ready_to_create` (function, line 471) `static int netdev_l2tp_is_ready_to_create(NetDev *netdev, Link *link)`
  - `config_parse_l2tp_tunnel_local_address` (function, line 475) `int config_parse_l2tp_tunnel_local_address(
                const char *unit,
                con...`
  - `config_parse_l2tp_tunnel_remote_address` (function, line 569) `int config_parse_l2tp_tunnel_remote_address(
                const char *unit,
                co...`
  - `config_parse_l2tp_tunnel_id` (function, line 623) `int config_parse_l2tp_tunnel_id(
                const char *unit,
                const char *fi...`
  - `config_parse_l2tp_session_id` (function, line 647) `int config_parse_l2tp_session_id(
                const char *unit,
                const char *f...`
  - `config_parse_l2tp_session_l2spec` (function, line 685) `int config_parse_l2tp_session_l2spec(
                const char *unit,
                const cha...`
  - `config_parse_l2tp_session_name` (function, line 725) `int config_parse_l2tp_session_name(
                const char *unit,
                const char ...`
  - `l2tp_tunnel_init` (function, line 765) `static void l2tp_tunnel_init(NetDev *netdev)`
  - `l2tp_session_verify` (function, line 783) `static int l2tp_session_verify(L2tpSession *session, Set **names)`
  - `netdev_l2tp_tunnel_verify` (function, line 811) `static int netdev_l2tp_tunnel_verify(NetDev *netdev, const char *filename)`
  - `netdev_l2tp_tunnel_attach` (function, line 840) `static int netdev_l2tp_tunnel_attach(NetDev *netdev)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 845) `ORDERED_HASHMAP_FOREACH(session, t->sessions_by_section)`
  - `netdev_l2tp_tunnel_detach` (function, line 856) `static void netdev_l2tp_tunnel_detach(NetDev *netdev)`
  - `netdev_l2tp_tunnel_set_ifindex` (function, line 864) `static int netdev_l2tp_tunnel_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 872) `ORDERED_HASHMAP_FOREACH(session, t->sessions_by_section)
                if (streq(session->name,...`
  - `netdev_l2tp_tunnel_get_ifindex` (function, line 899) `static int netdev_l2tp_tunnel_get_ifindex(NetDev *netdev, const char *name)`
  - `l2tp_tunnel_done` (function, line 912) `static void l2tp_tunnel_done(NetDev *netdev)`
  - `log_session` (macro, line 773) `#define log_session(session, fmt, ...)`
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
  - `l2tptnl_vtable` (variable, line 72) `extern const NetDevVTable l2tptnl_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/l2tp.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/netdev.c`

## src/network/netdev/macsec.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `security_association_clear` (function, line 28) `static void security_association_clear(SecurityAssociation *sa)`
  - `macsec_receive_association_free` (function, line 37) `static ReceiveAssociation* macsec_receive_association_free(ReceiveAssociation *c)`
  - `macsec_receive_association_new_static` (function, line 57) `static int macsec_receive_association_new_static(MACsec *s, const char *filename, unsigned sectio...`
  - `macsec_receive_channel_free` (function, line 95) `static ReceiveChannel* macsec_receive_channel_free(ReceiveChannel *c)`
  - `macsec_receive_channel_new` (function, line 124) `static int macsec_receive_channel_new(MACsec *s, uint64_t sci, ReceiveChannel **ret)`
  - `macsec_receive_channel_new_static` (function, line 142) `static int macsec_receive_channel_new_static(MACsec *s, const char *filename, unsigned section_li...`
  - `macsec_transmit_association_free` (function, line 176) `static TransmitAssociation* macsec_transmit_association_free(TransmitAssociation *a)`
  - `macsec_transmit_association_new_static` (function, line 196) `static int macsec_transmit_association_new_static(MACsec *s, const char *filename, unsigned secti...`
  - `netdev_macsec_create_message` (function, line 234) `static int netdev_macsec_create_message(NetDev *netdev, int command, sd_netlink_message **ret)`
  - `netdev_macsec_fill_message_sci` (function, line 255) `static int netdev_macsec_fill_message_sci(NetDev *netdev, MACsecSCI *sci, sd_netlink_message *m)`
  - `netdev_macsec_fill_message_sa` (function, line 277) `static int netdev_macsec_fill_message_sa(NetDev *netdev, SecurityAssociation *a, sd_netlink_messa...`
  - `macsec_receive_association_handler` (function, line 321) `static int macsec_receive_association_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *ne...`
  - `netdev_macsec_configure_receive_association` (function, line 344) `static int netdev_macsec_configure_receive_association(NetDev *netdev, ReceiveAssociation *a)`
  - `macsec_receive_channel_handler` (function, line 376) `static int macsec_receive_channel_handler(sd_netlink *rtnl, sd_netlink_message *m, ReceiveChannel...`
  - `receive_channel_destroy_callback` (function, line 412) `static void receive_channel_destroy_callback(ReceiveChannel *c)`
  - `netdev_macsec_configure_receive_channel` (function, line 419) `static int netdev_macsec_configure_receive_channel(NetDev *netdev, ReceiveChannel *c)`
  - `macsec_transmit_association_handler` (function, line 447) `static int macsec_transmit_association_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *n...`
  - `netdev_macsec_configure_transmit_association` (function, line 470) `static int netdev_macsec_configure_transmit_association(NetDev *netdev, TransmitAssociation *a)`
  - `netdev_macsec_configure` (function, line 498) `static int netdev_macsec_configure(NetDev *netdev, Link *link)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 504) `ORDERED_HASHMAP_FOREACH(a, s->transmit_associations_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 510) `ORDERED_HASHMAP_FOREACH(c, s->receive_channels)`
  - `netdev_macsec_fill_message_create` (function, line 519) `static int netdev_macsec_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `config_parse_macsec_port` (function, line 552) `int config_parse_macsec_port(
                const char *unit,
                const char *filen...`
  - `config_parse_macsec_hw_address` (function, line 613) `int config_parse_macsec_hw_address(
                const char *unit,
                const char ...`
  - `config_parse_macsec_packet_number` (function, line 657) `int config_parse_macsec_packet_number(
                const char *unit,
                const ch...`
  - `config_parse_macsec_key` (function, line 709) `int config_parse_macsec_key(
                const char *unit,
                const char *filena...`
  - `config_parse_macsec_key_file` (function, line 768) `int config_parse_macsec_key_file(
                const char *unit,
                const char *f...`
  - `config_parse_macsec_key_id` (function, line 821) `int config_parse_macsec_key_id(
                const char *unit,
                const char *fil...`
  - `config_parse_macsec_sa_activate` (function, line 879) `int config_parse_macsec_sa_activate(
                const char *unit,
                const char...`
  - `config_parse_macsec_use_for_encoding` (function, line 927) `int config_parse_macsec_use_for_encoding(
                const char *unit,
                const...`
  - `macsec_read_key_file` (function, line 975) `static int macsec_read_key_file(NetDev *netdev, SecurityAssociation *sa)`
  - `macsec_receive_channel_verify` (function, line 1010) `static int macsec_receive_channel_verify(ReceiveChannel *c)`
  - `macsec_transmit_association_verify` (function, line 1050) `static int macsec_transmit_association_verify(TransmitAssociation *t)`
  - `macsec_receive_association_verify` (function, line 1081) `static int macsec_receive_association_verify(ReceiveAssociation *a)`
  - `netdev_macsec_verify` (function, line 1146) `static int netdev_macsec_verify(NetDev *netdev, const char *filename)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1157) `ORDERED_HASHMAP_FOREACH(c, v->receive_channels_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1166) `ORDERED_HASHMAP_FOREACH(a, v->transmit_associations_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1201) `ORDERED_HASHMAP_FOREACH(n, v->receive_associations_by_section)`
  - `macsec_init` (function, line 1210) `static void macsec_init(NetDev *netdev)`
  - `macsec_done` (function, line 1216) `static void macsec_done(NetDev *netdev)`
  - `SECURITY_ASSOCIATION_NULL` (macro, line 22) `#define SECURITY_ASSOCIATION_NULL`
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
  - `netdev_macvlan_fill_message_create` (function, line 23) `static int netdev_macvlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `SET_FOREACH` (function, line 43) `SET_FOREACH(mac_addr, m->match_source_mac)`
  - `config_parse_macvlan_broadcast_queue_size` (function, line 82) `int config_parse_macvlan_broadcast_queue_size(
                const char *unit,
                ...`
  - `config_parse_macvlan_broadcast_queue_threshold` (function, line 113) `int config_parse_macvlan_broadcast_queue_threshold(
                const char *unit,
           ...`
  - `macvlan_done` (function, line 160) `static void macvlan_done(NetDev *netdev)`
  - `macvlan_init` (function, line 166) `static void macvlan_init(NetDev *netdev)`
- Depends on: `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/macvlan.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/shared/conf-parser.h`, `src/shared/macvlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/macvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MacVlan` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct MacVlan { NetDev meta;`
  - `macvlan_vtable` (variable, line 19) `extern const NetDevVTable macvlan_vtable;`
  - `macvtap_vtable` (variable, line 20) `extern const NetDevVTable macvtap_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/macvlan-util.h`
- Imported by: `src/network/netdev/macvlan.c`, `src/network/netdev/netdev.c`, `src/network/networkd-network.c`

## src/network/netdev/netdev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_local_address` (function, line 20) `int link_get_local_address(
                Link *link,
                NetDevLocalAddressType ty...`
  - `SET_FOREACH` (function, line 51) `SET_FOREACH(a, link->addresses)`
- Depends on: `src/basic/set.h`, `src/basic/string-table.h`, `src/network/netdev/netdev-util.h`, `src/network/networkd-address.h`, `src/network/networkd-link.h`

## src/network/netdev/netdev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetDevLocalAddressType` (enum, line 6)
  - `link_get_local_address` (function, line 19) `int link_get_local_address( Link *link, NetDevLocalAddressType type, int family, int *ret_family, union in_addr_union *ret_address);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev-util.c`, `src/network/netdev/netdev.h`, `src/network/netdev/tunnel.c`

## src/network/netdev/netdev.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_is_managed` (function, line 138) `bool netdev_is_managed(NetDev *netdev)`
  - `netdev_is_stacked_and_independent` (function, line 145) `static bool netdev_is_stacked_and_independent(NetDev *netdev)`
  - `netdev_is_stacked` (function, line 181) `static bool netdev_is_stacked(NetDev *netdev)`
  - `netdev_detach_name` (function, line 193) `NetDev* netdev_detach_name(NetDev *netdev, const char *name)`
  - `netdev_detach_impl` (function, line 202) `static NetDev* netdev_detach_impl(NetDev *netdev)`
  - `netdev_detach` (function, line 216) `void netdev_detach(NetDev *netdev)`
  - `netdev_free` (function, line 222) `static NetDev* netdev_free(NetDev *netdev)`
  - `netdev_drop` (function, line 251) `void netdev_drop(NetDev *netdev)`
  - `netdev_attach_name_full` (function, line 275) `static int netdev_attach_name_full(NetDev *netdev, const char *name, Hashmap **netdevs)`
  - `netdev_attach_name` (function, line 300) `int netdev_attach_name(NetDev *netdev, const char *name)`
  - `netdev_attach` (function, line 307) `static int netdev_attach(NetDev *netdev)`
  - `netdev_get` (function, line 326) `int netdev_get(Manager *manager, const char *name, NetDev **ret)`
  - `link_assign_netdev` (function, line 342) `void link_assign_netdev(Link *link)`
  - `netdev_enter_failed` (function, line 392) `void netdev_enter_failed(NetDev *netdev)`
  - `netdev_enter_ready` (function, line 396) `int netdev_enter_ready(NetDev *netdev)`
  - `netdev_needs_reconfigure` (function, line 413) `bool netdev_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `netdev_create_handler` (function, line 425) `static int netdev_create_handler(sd_netlink *rtnl, sd_netlink_message *m, NetDev *netdev)`
  - `netdev_set_ifindex_internal` (function, line 445) `int netdev_set_ifindex_internal(NetDev *netdev, int ifindex)`
  - `netdev_set_ifindex_impl` (function, line 462) `static int netdev_set_ifindex_impl(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_set_ifindex` (function, line 478) `int netdev_set_ifindex(NetDev *netdev, sd_netlink_message *message)`
  - `netdev_generate_hw_addr` (function, line 545) `int netdev_generate_hw_addr(
                NetDev *netdev,
                Link *parent,
      ...`
  - `netdev_can_set_mac` (function, line 627) `static bool netdev_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `netdev_can_set_mtu` (function, line 657) `static bool netdev_can_set_mtu(NetDev *netdev, uint32_t mtu)`
  - `netdev_create_message` (function, line 681) `static int netdev_create_message(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `independent_netdev_create` (function, line 746) `static int independent_netdev_create(NetDev *netdev)`
  - `stacked_netdev_create` (function, line 783) `static int stacked_netdev_create(NetDev *netdev, Link *link, Request *req)`
  - `link_is_ready_to_create_stacked_netdev_one` (function, line 809) `static bool link_is_ready_to_create_stacked_netdev_one(Link *link, bool allow_unmanaged)`
  - `link_is_ready_to_create_stacked_netdev` (function, line 829) `static bool link_is_ready_to_create_stacked_netdev(Link *link)`
  - `netdev_is_ready_to_create` (function, line 834) `static int netdev_is_ready_to_create(NetDev *netdev, Link *link)`
  - `stacked_netdev_process_request` (function, line 846) `static int stacked_netdev_process_request(Request *req, Link *link, void *userdata)`
  - `create_stacked_netdev_handler` (function, line 888) `static int create_stacked_netdev_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, L...`
  - `link_request_stacked_netdev` (function, line 918) `int link_request_stacked_netdev(Link *link, NetDev *netdev)`
  - `independent_netdev_process_request` (function, line 948) `static int independent_netdev_process_request(Request *req, Link *link, void *userdata)`
  - `netdev_request_to_create` (function, line 977) `static int netdev_request_to_create(NetDev *netdev)`
  - `netdev_load_one` (function, line 1002) `int netdev_load_one(Manager *manager, const char *filename, NetDev **ret)`
  - `netdev_load` (function, line 1101) `int netdev_load(Manager *manager)`
  - `STRV_FOREACH` (function, line 1111) `STRV_FOREACH(f, files)`
  - `netdev_reload` (function, line 1129) `int netdev_reload(Manager *manager)`
  - `STRV_FOREACH` (function, line 1140) `STRV_FOREACH(f, files)`
  - `config_parse_netdev_kind` (function, line 1203) `int config_parse_netdev_kind(
                const char *unit,
                const char *filen...`
  - `config_parse_netdev_hw_addr` (function, line 1238) `int config_parse_netdev_hw_addr(
                const char *unit,
                const char *fi...`
  - `bd039b5ea2a91ea707ee8539df26456bd5be80af` (function, line 686) `* bd039b5ea2a91ea707ee8539df26456bd5be80af (v6.2) will refuse the netlink message even if * the name is unchanged. */ r = sd_netlink_message_append_string(m, IFLA_IFNAME, netdev->ifname);`
  - `HASH_KEY` (macro, line 543) `#define HASH_KEY`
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
  - `netdev_get_create_type` (function, line 246) `static inline NetDevCreateType netdev_get_create_type(NetDev *netdev)`
  - `netdev_attach_name` (function, line 218) `int netdev_attach_name(NetDev *netdev, const char *name);`
  - `netdev_detach_name` (function, line 219) `NetDev* netdev_detach_name(NetDev *netdev, const char *name);`
  - `netdev_detach` (function, line 220) `void netdev_detach(NetDev *netdev);`
  - `netdev_set_ifindex_internal` (function, line 221) `int netdev_set_ifindex_internal(NetDev *netdev, int ifindex);`
  - `netdev_load` (function, line 223) `int netdev_load(Manager *manager);`
  - `netdev_reload` (function, line 224) `int netdev_reload(Manager *manager);`
  - `netdev_load_one` (function, line 225) `int netdev_load_one(Manager *manager, const char *filename, NetDev **ret);`
  - `netdev_drop` (function, line 226) `void netdev_drop(NetDev *netdev);`
  - `netdev_enter_failed` (function, line 227) `void netdev_enter_failed(NetDev *netdev);`
  - `netdev_enter_ready` (function, line 228) `int netdev_enter_ready(NetDev *netdev);`
  - `netdev_is_managed` (function, line 234) `bool netdev_is_managed(NetDev *netdev);`
  - `netdev_get` (function, line 235) `int netdev_get(Manager *manager, const char *name, NetDev **ret);`
  - `link_assign_netdev` (function, line 236) `void link_assign_netdev(Link *link);`
  - `netdev_set_ifindex` (function, line 237) `int netdev_set_ifindex(NetDev *netdev, sd_netlink_message *message);`
  - `netdev_generate_hw_addr` (function, line 238) `int netdev_generate_hw_addr(NetDev *netdev, Link *parent, const char *name, const struct hw_addr_data *hw_addr, struct hw_addr_data *ret);`
  - `netdev_needs_reconfigure` (function, line 241) `bool netdev_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type);`
  - `link_request_stacked_netdev` (function, line 242) `int link_request_stacked_netdev(Link *link, NetDev *netdev);`
  - `network_netdev_gperf_lookup` (function, line 257) `const struct ConfigPerfItem* network_netdev_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `netdev_vtable` (variable, line 201) `extern const NetDevVTable * const netdev_vtable[_NETDEV_KIND_MAX];`
  - `HW_ADDR_NONE` (macro, line 11) `#define HW_ADDR_NONE`
  - `NETDEV_COMMON_SECTIONS` (macro, line 13) `#define NETDEV_COMMON_SECTIONS`
  - `NETDEV_OTHER_SECTIONS` (macro, line 15) `#define NETDEV_OTHER_SECTIONS`
  - `NETDEV_VTABLE` (macro, line 203) `#define NETDEV_VTABLE(n)`
  - `DEFINE_NETDEV_CAST` (macro, line 206) `#define DEFINE_NETDEV_CAST(UPPERCASE, MixedCase)`
  - `NETDEV` (macro, line 216) `#define NETDEV(n)`
  - `log_netdev_syntax` (macro, line 261) `#define log_netdev_syntax(netdev, level, message_id, fmt, ...)`
  - `log_netdev_full_errno_zerook` (macro, line 271) `#define log_netdev_full_errno_zerook(netdev, level, error, ...)`
  - `log_netdev_full_errno` (macro, line 277) `#define log_netdev_full_errno(netdev, level, error, ...)`
  - `log_netdev_full` (macro, line 284) `#define log_netdev_full(netdev, level, ...)`
  - `log_netdev_debug` (macro, line 286) `#define log_netdev_debug(netdev, ...)`
  - `log_netdev_info` (macro, line 287) `#define log_netdev_info(netdev, ...)`
  - `log_netdev_notice` (macro, line 288) `#define log_netdev_notice(netdev, ...)`
  - `log_netdev_warning` (macro, line 289) `#define log_netdev_warning(netdev, ...)`
  - `log_netdev_error` (macro, line 290) `#define log_netdev_error(netdev, ...)`
  - `log_netdev_debug_errno` (macro, line 292) `#define log_netdev_debug_errno(netdev, error, ...)`
  - `log_netdev_info_errno` (macro, line 293) `#define log_netdev_info_errno(netdev, error, ...)`
  - `log_netdev_notice_errno` (macro, line 294) `#define log_netdev_notice_errno(netdev, error, ...)`
  - `log_netdev_warning_errno` (macro, line 295) `#define log_netdev_warning_errno(netdev, error, ...)`
  - `log_netdev_error_errno` (macro, line 296) `#define log_netdev_error_errno(netdev, error, ...)`
  - `LOG_NETDEV_MESSAGE` (macro, line 298) `#define LOG_NETDEV_MESSAGE(netdev, fmt, ...)`
  - `LOG_NETDEV_INTERFACE` (macro, line 299) `#define LOG_NETDEV_INTERFACE(netdev)`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/list.h`, `src/network/netdev/netdev-util.h`, `src/network/networkd-forward.h`, `src/shared/log-link.h`
- Imported by: `src/network/netdev/bareudp.h`, `src/network/netdev/batadv.h`, `src/network/netdev/bond.h`, `src/network/netdev/bridge.h`, `src/network/netdev/dummy.h`, `src/network/netdev/fou-tunnel.h`, `src/network/netdev/geneve.h`, `src/network/netdev/hsr.h`, `src/network/netdev/ifb.h`, `src/network/netdev/ipoib.h`, `src/network/netdev/ipvlan.h`, `src/network/netdev/l2tp-tunnel.h`, `src/network/netdev/macsec.h`, `src/network/netdev/macvlan.h`, `src/network/netdev/netdev.c`, `src/network/netdev/nlmon.h`, `src/network/netdev/tunnel.h`, `src/network/netdev/tuntap.h`, `src/network/netdev/vcan.h`, `src/network/netdev/veth.h`, `src/network/netdev/vlan.h`, `src/network/netdev/vrf.h`, `src/network/netdev/vxcan.h`, `src/network/netdev/vxlan.h`, `src/network/netdev/wireguard.h`, `src/network/netdev/wlan.h`, `src/network/netdev/xfrm.h`, `src/network/networkd-queue.c`

## src/network/netdev/nlmon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_nlmon_verify` (function, line 7) `static int netdev_nlmon_verify(NetDev *netdev, const char *filename)`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/nlmon.h`

## src/network/netdev/nlmon.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLMon` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct NLMon { NetDev meta;`
  - `nlmon_vtable` (variable, line 12) `extern const NetDevVTable nlmon_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/nlmon.c`

## src/network/netdev/tunnel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp4_pd_create_6rd_tunnel_name` (function, line 48) `static int dhcp4_pd_create_6rd_tunnel_name(Link *link)`
  - `dhcp4_pd_create_6rd_tunnel` (function, line 103) `int dhcp4_pd_create_6rd_tunnel(Link *link, link_netlink_message_handler_t callback)`
  - `tunnel_get_local_address` (function, line 190) `static int tunnel_get_local_address(Tunnel *t, Link *link, union in_addr_union *ret)`
  - `netdev_ipip_sit_fill_message_create` (function, line 202) `static int netdev_ipip_sit_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_gre_erspan_fill_message_create` (function, line 292) `static int netdev_gre_erspan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_ip6gre_fill_message_create` (function, line 439) `static int netdev_ip6gre_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_vti_fill_message_create` (function, line 530) `static int netdev_vti_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_ip6tnl_fill_message_create` (function, line 575) `static int netdev_ip6tnl_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_tunnel_is_ready_to_create` (function, line 645) `static int netdev_tunnel_is_ready_to_create(NetDev *netdev, Link *link)`
  - `netdev_tunnel_verify` (function, line 656) `static int netdev_tunnel_verify(NetDev *netdev, const char *filename)`
  - `tunnel_needs_reconfigure` (function, line 739) `static bool tunnel_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `unset_local` (function, line 747) `static int unset_local(Tunnel *t)`
  - `config_parse_tunnel_local_address` (function, line 761) `int config_parse_tunnel_local_address(
                const char *unit,
                const ch...`
  - `unset_remote` (function, line 815) `static int unset_remote(Tunnel *t)`
  - `config_parse_tunnel_remote_address` (function, line 829) `int config_parse_tunnel_remote_address(
                const char *unit,
                const c...`
  - `config_parse_tunnel_key` (function, line 873) `int config_parse_tunnel_key(
                const char *unit,
                const char *filena...`
  - `config_parse_ipv6_flowlabel` (function, line 907) `int config_parse_ipv6_flowlabel(
                const char *unit,
                const char *fi...`
  - `config_parse_encap_limit` (function, line 944) `int config_parse_encap_limit(
                const char *unit,
                const char *filen...`
  - `config_parse_6rd_prefix` (function, line 979) `int config_parse_6rd_prefix(
                const char *unit,
                const char *filena...`
  - `config_parse_erspan_version` (function, line 1016) `int config_parse_erspan_version(
                const char *unit,
                const char *fi...`
  - `config_parse_erspan_index` (function, line 1045) `int config_parse_erspan_index(
                const char *unit,
                const char *file...`
  - `config_parse_erspan_direction` (function, line 1074) `int config_parse_erspan_direction(
                const char *unit,
                const char *...`
  - `config_parse_erspan_hwid` (function, line 1103) `int config_parse_erspan_hwid(
                const char *unit,
                const char *filen...`
  - `netdev_tunnel_init` (function, line 1132) `static void netdev_tunnel_init(NetDev *netdev)`
  - `tunnel_can_set_mac` (function, line 1150) `static bool tunnel_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `DEFAULT_IPV6_TTL` (macro, line 23) `#define DEFAULT_IPV6_TTL`
  - `IP6_FLOWINFO_FLOWLABEL` (macro, line 24) `#define IP6_FLOWINFO_FLOWLABEL`
  - `IP6_TNL_F_ALLOW_LOCAL_REMOTE` (macro, line 25) `#define IP6_TNL_F_ALLOW_LOCAL_REMOTE`
  - `HASH_KEY` (macro, line 27) `#define HASH_KEY`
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
  - `TUNNEL` (function, line 85) `static inline Tunnel* TUNNEL(NetDev *netdev)`
  - `dhcp4_pd_create_6rd_tunnel` (function, line 72) `int dhcp4_pd_create_6rd_tunnel(Link *link, link_netlink_message_handler_t callback);`
  - `ipip_vtable` (variable, line 114) `extern const NetDevVTable ipip_vtable;`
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
  - `TUNTAP` (function, line 26) `static TunTap* TUNTAP(NetDev *netdev)`
  - `manager_add_tuntap_fd_impl` (function, line 41) `static int manager_add_tuntap_fd_impl(Manager *m, int fd, const char *name)`
  - `manager_add_tuntap_fd` (function, line 61) `int manager_add_tuntap_fd(Manager *m, int fd, const char *name)`
  - `netdev_take_tuntap_fd` (function, line 78) `static int netdev_take_tuntap_fd(Manager *m, const char *ifname)`
  - `netdev_push_tuntap_fd` (function, line 92) `static int netdev_push_tuntap_fd(NetDev *netdev, int fd)`
  - `manager_close_and_notify_tuntap_fd` (function, line 111) `static void manager_close_and_notify_tuntap_fd(Manager *m, const char *ifname)`
  - `manager_clear_unmanaged_tuntap_fds` (function, line 120) `void manager_clear_unmanaged_tuntap_fds(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 126) `HASHMAP_FOREACH_KEY(p, name, m->tuntap_fds_by_name)`
  - `netdev_create_tuntap` (function, line 136) `static int netdev_create_tuntap(NetDev *netdev)`
  - `tuntap_drop` (function, line 201) `static void tuntap_drop(NetDev *netdev)`
  - `tuntap_done` (function, line 207) `static void tuntap_done(NetDev *netdev)`
  - `tuntap_init` (function, line 214) `static void tuntap_init(NetDev *netdev)`
  - `tuntap_verify` (function, line 221) `static int tuntap_verify(NetDev *netdev, const char *filename)`
  - `TUN_DEV` (macro, line 24) `#define TUN_DEV`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/override/net/if.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/if_tun.h`, `src/network/netdev/tuntap.h`, `src/network/networkd-manager.h`, `src/shared/daemon-util.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/systemd/sd-messages.h`

## src/network/netdev/tuntap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TunTap` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct TunTap { NetDev meta;`
  - `manager_add_tuntap_fd` (function, line 25) `int manager_add_tuntap_fd(Manager *m, int fd, const char *name);`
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
  - `vcan_vtable` (variable, line 12) `extern const NetDevVTable vcan_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vcan.c`

## src/network/netdev/veth.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_veth_fill_message_create` (function, line 12) `static int netdev_veth_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_veth_verify` (function, line 54) `static int netdev_veth_verify(NetDev *netdev, const char *filename)`
  - `netdev_veth_attach` (function, line 71) `static int netdev_veth_attach(NetDev *netdev)`
  - `netdev_veth_detach` (function, line 78) `static void netdev_veth_detach(NetDev *netdev)`
  - `netdev_veth_set_ifindex` (function, line 84) `static int netdev_veth_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_veth_get_ifindex` (function, line 119) `static int netdev_veth_get_ifindex(NetDev *netdev, const char *name)`
  - `veth_done` (function, line 133) `static void veth_done(NetDev *netdev)`
- Depends on: `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/veth.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/veth.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Veth` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct Veth { NetDev meta;`
  - `veth_vtable` (variable, line 15) `extern const NetDevVTable veth_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/veth.c`

## src/network/netdev/vlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vlan_fill_message_create` (function, line 17) `static int netdev_vlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `SET_FOREACH` (function, line 66) `SET_FOREACH(m, v->egress_qos_maps)`
  - `SET_FOREACH` (function, line 84) `SET_FOREACH(m, v->ingress_qos_maps)`
  - `vlan_qos_maps_hash_func` (function, line 98) `static void vlan_qos_maps_hash_func(const struct ifla_vlan_qos_mapping *x, struct siphash *state)`
  - `vlan_qos_maps_compare_func` (function, line 103) `static int vlan_qos_maps_compare_func(const struct ifla_vlan_qos_mapping *a, const struct ifla_vl...`
  - `config_parse_vlan_qos_maps` (function, line 120) `int config_parse_vlan_qos_maps(
                const char *unit,
                const char *fil...`
  - `netdev_vlan_verify` (function, line 182) `static int netdev_vlan_verify(NetDev *netdev, const char *filename)`
  - `vlan_done` (function, line 195) `static void vlan_done(NetDev *netdev)`
  - `vlan_init` (function, line 202) `static void vlan_init(NetDev *netdev)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_vlan.h`, `src/network/netdev/vlan.h`, `src/shared/vlan-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VLan` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct VLan { NetDev meta;`
  - `vlan_vtable` (variable, line 23) `extern const NetDevVTable vlan_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vlan.c`, `src/network/networkd-lldp-tx.c`

## src/network/netdev/vrf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vrf_fill_message_create` (function, line 9) `static int netdev_vrf_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `vrf_can_set_mac` (function, line 23) `static bool vrf_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
- Depends on: `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vrf.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vrf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Vrf` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct Vrf { NetDev meta;`
  - `vrf_vtable` (variable, line 13) `extern const NetDevVTable vrf_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vrf.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-route.c`

## src/network/netdev/vxcan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vxcan_fill_message_create` (function, line 11) `static int netdev_vxcan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_vxcan_verify` (function, line 35) `static int netdev_vxcan_verify(NetDev *netdev, const char *filename)`
  - `netdev_vxcan_attach` (function, line 51) `static int netdev_vxcan_attach(NetDev *netdev)`
  - `netdev_vxcan_detach` (function, line 58) `static void netdev_vxcan_detach(NetDev *netdev)`
  - `netdev_vxcan_set_ifindex` (function, line 64) `static int netdev_vxcan_set_ifindex(NetDev *netdev, const char *name, int ifindex)`
  - `netdev_vxcan_get_ifindex` (function, line 98) `static int netdev_vxcan_get_ifindex(NetDev *netdev, const char *name)`
  - `vxcan_done` (function, line 112) `static void vxcan_done(NetDev *netdev)`
- Depends on: `src/basic/string-util.h`, `src/include/uapi/linux/can/vxcan.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vxcan.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vxcan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxCan` (struct, line 6)
  - `meta` (type_alias, line 5) `typedef struct VxCan { NetDev meta;`
  - `vxcan_vtable` (variable, line 15) `extern const NetDevVTable vxcan_vtable;`
- Depends on: `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vxcan.c`

## src/network/netdev/vxlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vxlan_get_local_address` (function, line 25) `static int vxlan_get_local_address(VxLan *v, Link *link, int *ret_family, union in_addr_union *re...`
  - `netdev_vxlan_fill_message_create` (function, line 39) `static int netdev_vxlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `vxlan_can_set_mac` (function, line 209) `static bool vxlan_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `vxlan_can_set_mtu` (function, line 213) `static bool vxlan_can_set_mtu(NetDev *netdev, uint32_t mtu)`
  - `config_parse_vxlan_address` (function, line 220) `int config_parse_vxlan_address(
                const char *unit,
                const char *fil...`
  - `config_parse_port_range` (function, line 299) `int config_parse_port_range(
                const char *unit,
                const char *filena...`
  - `config_parse_flow_label` (function, line 326) `int config_parse_flow_label(
                const char *unit,
                const char *filena...`
  - `config_parse_vxlan_ttl` (function, line 364) `int config_parse_vxlan_ttl(
                const char *unit,
                const char *filenam...`
  - `netdev_vxlan_verify` (function, line 400) `static int netdev_vxlan_verify(NetDev *netdev, const char *filename)`
  - `vxlan_needs_reconfigure` (function, line 438) `static bool vxlan_needs_reconfigure(NetDev *netdev, NetDevLocalAddressType type)`
  - `netdev_vxlan_is_ready_to_create` (function, line 446) `static int netdev_vxlan_is_ready_to_create(NetDev *netdev, Link *link)`
  - `vxlan_init` (function, line 455) `static void vxlan_init(NetDev *netdev)`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/vxlan.h`, `src/network/networkd-link.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/vxlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxLan` (struct, line 20)
  - `VxLanDF` (enum, line 12)
  - `meta` (type_alias, line 19) `typedef struct VxLan { NetDev meta;`
  - `vxlan_vtable` (variable, line 66) `extern const NetDevVTable vxlan_vtable;`
  - `VXLAN_VID_MAX` (macro, line 9) `#define VXLAN_VID_MAX`
  - `VXLAN_FLOW_LABEL_MAX_MASK` (macro, line 10) `#define VXLAN_FLOW_LABEL_MAX_MASK`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/if_link.h`, `src/network/netdev/netdev.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/vxlan.c`, `src/network/networkd-bridge-fdb.c`

## src/network/netdev/wireguard.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wireguard_peer_clear_ipmasks` (function, line 39) `static void wireguard_peer_clear_ipmasks(WireguardPeer *peer)`
  - `wireguard_peer_free` (function, line 45) `static WireguardPeer* wireguard_peer_free(WireguardPeer *peer)`
  - `wireguard_peer_new_static` (function, line 79) `static int wireguard_peer_new_static(Wireguard *w, const char *filename, unsigned section_line, W...`
  - `wireguard_set_ipmask_one` (function, line 119) `static int wireguard_set_ipmask_one(NetDev *netdev, sd_netlink_message *message, const WireguardI...`
  - `wireguard_set_peer_one` (function, line 158) `static int wireguard_set_peer_one(NetDev *netdev, sd_netlink_message *message, const WireguardPee...`
  - `LIST_FOREACH` (function, line 204) `LIST_FOREACH(ipmasks, mask, start)`
  - `wireguard_set_interface` (function, line 233) `static int wireguard_set_interface(NetDev *netdev)`
  - `LIST_FOREACH` (function, line 280) `LIST_FOREACH(peers, peer, peer_start)`
  - `on_resolve_retry` (function, line 305) `static int on_resolve_retry(sd_event_source *s, usec_t usec, void *userdata)`
  - `peer_next_resolve_usec` (function, line 322) `static usec_t peer_next_resolve_usec(WireguardPeer *peer)`
  - `wireguard_peer_resolve_handler` (function, line 335) `static int wireguard_peer_resolve_handler(
              sd_resolve_query *q,
              int r...`
  - `peer_resolve_endpoint` (function, line 395) `static int peer_resolve_endpoint(WireguardPeer *peer)`
  - `wireguard_resolve_endpoints` (function, line 439) `static void wireguard_resolve_endpoints(NetDev *netdev)`
  - `netdev_wireguard_post_create` (function, line 448) `static int netdev_wireguard_post_create(NetDev *netdev, Link *link)`
  - `config_parse_wireguard_listen_port` (function, line 456) `int config_parse_wireguard_listen_port(
                const char *unit,
                const c...`
  - `wireguard_decode_key_and_warn` (function, line 488) `static int wireguard_decode_key_and_warn(
                const char *rvalue,
                uin...`
  - `config_parse_wireguard_private_key` (function, line 546) `int config_parse_wireguard_private_key(
                const char *unit,
                const c...`
  - `config_parse_wireguard_private_key_file` (function, line 563) `int config_parse_wireguard_private_key_file(
                const char *unit,
                co...`
  - `config_parse_wireguard_peer_key` (function, line 593) `int config_parse_wireguard_peer_key(
                const char *unit,
                const char...`
  - `config_parse_wireguard_peer_key_file` (function, line 623) `int config_parse_wireguard_peer_key_file(
                const char *unit,
                const...`
  - `config_parse_wireguard_allowed_ips` (function, line 673) `int config_parse_wireguard_allowed_ips(
                const char *unit,
                const c...`
  - `config_parse_wireguard_endpoint` (function, line 751) `int config_parse_wireguard_endpoint(
                const char *unit,
                const char...`
  - `config_parse_wireguard_keepalive` (function, line 864) `int config_parse_wireguard_keepalive(
                const char *unit,
                const cha...`
  - `config_parse_wireguard_route_table` (function, line 905) `int config_parse_wireguard_route_table(
                const char *unit,
                const c...`
  - `config_parse_wireguard_peer_route_table` (function, line 941) `int config_parse_wireguard_peer_route_table(
                const char *unit,
                co...`
  - `config_parse_wireguard_route_priority` (function, line 992) `int config_parse_wireguard_route_priority(
                const char *unit,
                cons...`
  - `config_parse_wireguard_peer_route_priority` (function, line 1026) `int config_parse_wireguard_peer_route_priority(
                const char *unit,
               ...`
  - `wireguard_init` (function, line 1072) `static void wireguard_init(NetDev *netdev)`
  - `wireguard_done` (function, line 1078) `static void wireguard_done(NetDev *netdev)`
  - `wireguard_read_key_file` (function, line 1089) `static int wireguard_read_key_file(const char *filename, uint8_t dest[static WG_KEY_LEN])`
  - `wireguard_peer_verify` (function, line 1117) `static int wireguard_peer_verify(WireguardPeer *peer)`
  - `wireguard_read_default_key_cred` (function, line 1149) `static int wireguard_read_default_key_cred(NetDev *netdev, const char *filename)`
  - `wireguard_verify` (function, line 1198) `static int wireguard_verify(NetDev *netdev, const char *filename)`
  - `LIST_FOREACH` (function, line 1214) `LIST_FOREACH(peers, peer, w->peers)`
  - `LIST_FOREACH` (function, line 1223) `LIST_FOREACH(ipmasks, ipmask, peer->ipmasks)`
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
  - `wireguard_vtable` (variable, line 68) `extern const NetDevVTable wireguard_vtable;`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/basic/socket-util.h`, `src/include/uapi/linux/wireguard.h`, `src/network/netdev/netdev.h`, `src/network/networkd-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/wireguard.c`

## src/network/netdev/wlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wlan_done` (function, line 15) `static void wlan_done(NetDev *netdev)`
  - `wlan_init` (function, line 21) `static void wlan_init(NetDev *netdev)`
  - `wlan_get_wiphy` (function, line 28) `static int wlan_get_wiphy(NetDev *netdev, Wiphy **ret)`
  - `wlan_is_ready_to_create` (function, line 40) `static int wlan_is_ready_to_create(NetDev *netdev, Link *link)`
  - `wlan_fill_message` (function, line 44) `static int wlan_fill_message(NetDev *netdev, sd_netlink_message *m)`
  - `wlan_create_handler` (function, line 80) `static int wlan_create_handler(sd_netlink *genl, sd_netlink_message *m, NetDev *netdev)`
  - `wlan_create` (function, line 101) `static int wlan_create(NetDev *netdev)`
  - `wlan_verify` (function, line 126) `static int wlan_verify(NetDev *netdev, const char *filename)`
  - `config_parse_wiphy` (function, line 144) `int config_parse_wiphy(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_wlan_iftype` (function, line 183) `int config_parse_wlan_iftype(
                const char *unit,
                const char *filen...`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/override/net/if_arp.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/network/netdev/wlan.h`, `src/network/networkd-manager.h`, `src/network/networkd-wiphy.h`, `src/shared/wifi-util.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/wlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WLan` (struct, line 9)
  - `meta` (type_alias, line 8) `typedef struct WLan { NetDev meta;`
  - `wlan_vtable` (variable, line 19) `extern const NetDevVTable wlan_vtable;`
- Depends on: `src/include/uapi/linux/nl80211.h`, `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/wlan.c`

## src/network/netdev/xfrm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xfrm_fill_message_create` (function, line 11) `static int xfrm_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *message)`
  - `xfrm_verify` (function, line 30) `static int xfrm_verify(NetDev *netdev, const char *filename)`
- Depends on: `src/basic/missing-network.h`, `src/include/uapi/linux/if_arp.h`, `src/network/netdev/xfrm.h`, `src/network/networkd-link.h`, `src/systemd/sd-netlink.h`

## src/network/netdev/xfrm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Xfrm` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Xfrm { NetDev meta;`
  - `xfrm_vtable` (variable, line 15) `extern const NetDevVTable xfrm_vtable;`
- Depends on: `src/network/netdev/netdev.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/netdev/netdev.c`, `src/network/netdev/xfrm.c`
