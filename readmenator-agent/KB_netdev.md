# Subsystem: netdev

## src/network/netdev/bareudp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `netdev_bare_udp_fill_message_create` (function, line 21) `static int netdev_bare_udp_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `netdev_bare_udp_verify` (function, line 44) `static int netdev_bare_udp_verify(NetDev *netdev, const char *filename)`
  - `bare_udp_init` (function, line 60) `static void bare_udp_init(NetDev *netdev)`

## src/network/netdev/bareudp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `BareUDP` (struct, line 17)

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

## src/network/netdev/batadv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Batadv` (struct, line 27)
  - `BATADV_GENL_NAME` (macro, line 9)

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
  - `LEARNING_PACKETS_INTERVAL_MIN_SEC` (macro, line 24)
  - `LEARNING_PACKETS_INTERVAL_MAX_SEC` (macro, line 25)
  - `RESEND_IGMP_MIN` (macro, line 30)
  - `RESEND_IGMP_MAX` (macro, line 31)
  - `RESEND_IGMP_DEFAULT` (macro, line 32)
  - `PACKETS_PER_SLAVE_MIN` (macro, line 38)
  - `PACKETS_PER_SLAVE_MAX` (macro, line 39)
  - `PACKETS_PER_SLAVE_DEFAULT` (macro, line 40)
  - `GRATUITOUS_ARP_MIN` (macro, line 47)
  - `GRATUITOUS_ARP_MAX` (macro, line 48)
  - `GRATUITOUS_ARP_DEFAULT` (macro, line 49)

## src/network/netdev/bond.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bond` (struct, line 8)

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

## src/network/netdev/bridge.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bridge` (struct, line 10)
  - `LINK_BRIDGE_PORT_PRIORITY_INVALID` (macro, line 6)
  - `LINK_BRIDGE_PORT_PRIORITY_MAX` (macro, line 8)

## src/network/netdev/dummy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_can_set_mac` (function, line 6) `static bool dummy_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`

## src/network/netdev/dummy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Dummy` (struct, line 7)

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

## src/network/netdev/fou-tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FouTunnel` (struct, line 18)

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
  - `GENEVE_FLOW_LABEL_MAX_MASK` (macro, line 12)
  - `DEFAULT_GENEVE_DESTINATION_PORT` (macro, line 14)

## src/network/netdev/geneve.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Geneve` (struct, line 20)
  - `GENEVE_VID_MAX` (macro, line 9)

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

## src/network/netdev/hsr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Hsr` (struct, line 15)

## src/network/netdev/ifb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c

## src/network/netdev/ifb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `IntermediateFunctionalBlock` (struct, line 8)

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

## src/network/netdev/ipoib.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPoIB` (struct, line 13)

## src/network/netdev/ipvlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_ipvlan_fill_message_create` (function, line 14) `static int netdev_ipvlan_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *req)`
  - `ipvlan_can_set_mac` (function, line 37) `static bool ipvlan_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`
  - `ipvlan_init` (function, line 44) `static void ipvlan_init(NetDev *netdev)`
  - `link_get_ipvlan_mode` (function, line 75) `IPVlanMode link_get_ipvlan_mode(Link *link)`

## src/network/netdev/ipvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPVlan` (struct, line 8)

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
  - `log_session` (macro, line 772)

## src/network/netdev/l2tp-tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `L2tpSession` (struct, line 34)
  - `L2tpTunnel` (struct, line 46)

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
  - `SECURITY_ASSOCIATION_NULL` (macro, line 21)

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
  - `MACSEC_MAX_ASSOCIATION_NUMBER` (macro, line 12)

## src/network/netdev/macvlan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/network/netdev/macvlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MacVlan` (struct, line 7)

## src/network/netdev/netdev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_get_local_address` (function, line 19) `int link_get_local_address(
                Link *link,
                NetDevLocalAddressType ty...`
  - `SET_FOREACH` (function, line 50) `SET_FOREACH(a, link->addresses)`

## src/network/netdev/netdev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `HASH_KEY` (macro, line 542)

## src/network/netdev/netdev.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetDev` (struct, line 108)
  - `NetDevVTable` (struct, line 128)
  - `UPPERCASE` (function, line 207) `static inline MixedCase* UPPERCASE(NetDev *n)`
  - `netdev_get_create_type` (function, line 245) `static inline NetDevCreateType netdev_get_create_type(NetDev *netdev)`
  - `HW_ADDR_NONE` (macro, line 11)
  - `NETDEV_COMMON_SECTIONS` (macro, line 12)
  - `NETDEV_OTHER_SECTIONS` (macro, line 15)
  - `NETDEV_VTABLE` (macro, line 202)
  - `DEFINE_NETDEV_CAST` (macro, line 206)
  - `NETDEV` (macro, line 216)
  - `log_netdev_syntax` (macro, line 260)
  - `log_netdev_full_errno_zerook` (macro, line 270)
  - `log_netdev_full_errno` (macro, line 276)
  - `log_netdev_full` (macro, line 283)
  - `log_netdev_debug` (macro, line 285)
  - `log_netdev_info` (macro, line 287)
  - `log_netdev_notice` (macro, line 288)
  - `log_netdev_warning` (macro, line 289)
  - `log_netdev_error` (macro, line 290)
  - `log_netdev_debug_errno` (macro, line 291)
  - `log_netdev_info_errno` (macro, line 293)
  - `log_netdev_notice_errno` (macro, line 294)
  - `log_netdev_warning_errno` (macro, line 295)
  - `log_netdev_error_errno` (macro, line 296)
  - `LOG_NETDEV_MESSAGE` (macro, line 297)
  - `LOG_NETDEV_INTERFACE` (macro, line 299)

## src/network/netdev/nlmon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_nlmon_verify` (function, line 6) `static int netdev_nlmon_verify(NetDev *netdev, const char *filename)`

## src/network/netdev/nlmon.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLMon` (struct, line 6)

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
  - `DEFAULT_IPV6_TTL` (macro, line 22)
  - `IP6_FLOWINFO_FLOWLABEL` (macro, line 24)
  - `IP6_TNL_F_ALLOW_LOCAL_REMOTE` (macro, line 25)
  - `HASH_KEY` (macro, line 26)

## src/network/netdev/tunnel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Tunnel` (struct, line 26)
  - `TUNNEL` (function, line 84) `static inline Tunnel* TUNNEL(NetDev *netdev)`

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
  - `TUN_DEV` (macro, line 23)

## src/network/netdev/tuntap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TunTap` (struct, line 7)

## src/network/netdev/vcan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/network/netdev/vcan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VCan` (struct, line 6)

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

## src/network/netdev/veth.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Veth` (struct, line 6)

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

## src/network/netdev/vlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VLan` (struct, line 7)

## src/network/netdev/vrf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netdev_vrf_fill_message_create` (function, line 8) `static int netdev_vrf_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *m)`
  - `vrf_can_set_mac` (function, line 22) `static bool vrf_can_set_mac(NetDev *netdev, const struct hw_addr_data *hw_addr)`

## src/network/netdev/vrf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Vrf` (struct, line 6)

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

## src/network/netdev/vxcan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxCan` (struct, line 6)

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

## src/network/netdev/vxlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VxLan` (struct, line 20)
  - `VXLAN_VID_MAX` (macro, line 8)
  - `VXLAN_FLOW_LABEL_MAX_MASK` (macro, line 10)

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

## src/network/netdev/wireguard.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WireguardIPmask` (struct, line 13)
  - `WireguardPeer` (struct, line 21)
  - `Wireguard` (struct, line 49)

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

## src/network/netdev/wlan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WLan` (struct, line 9)

## src/network/netdev/xfrm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xfrm_fill_message_create` (function, line 10) `static int xfrm_fill_message_create(NetDev *netdev, Link *link, sd_netlink_message *message)`
  - `xfrm_verify` (function, line 29) `static int xfrm_verify(NetDev *netdev, const char *filename)`

## src/network/netdev/xfrm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Xfrm` (struct, line 7)
