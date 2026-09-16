# Subsystem: sd-netlink

## src/libsystemd/sd-netlink/netlink-genl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GenericNetlinkFamily` (struct, line 15)
  - `genl_family_free` (function, line 32) `static GenericNetlinkFamily *genl_family_free(GenericNetlinkFamily *f)`
  - `genl_clear_family` (function, line 61) `void genl_clear_family(sd_netlink *nl)`
  - `genl_family_new_unsupported` (function, line 68) `static int genl_family_new_unsupported(
                sd_netlink *nl,
                const cha...`
  - `genl_family_new` (function, line 104) `static int genl_family_new(
                sd_netlink *nl,
                const char *expected_...`
  - `genl_family_get_policy_set` (function, line 220) `static const NLAPolicySet *genl_family_get_policy_set(const GenericNetlinkFamily *family)`
  - `genl_message_new` (function, line 229) `static int genl_message_new(
                sd_netlink *nl,
                const GenericNetlink...`
  - `genl_family_get_by_name_internal` (function, line 262) `static int genl_family_get_by_name_internal(
                sd_netlink *nl,
                cons...`
  - `genl_family_get_by_name` (function, line 298) `static int genl_family_get_by_name(sd_netlink *nl, const char *name, const GenericNetlinkFamily *...`
  - `genl_family_get_by_id` (function, line 329) `static int genl_family_get_by_id(sd_netlink *nl, uint16_t id, const GenericNetlinkFamily **ret)`
  - `genl_get_policy_set_and_header_size` (function, line 350) `int genl_get_policy_set_and_header_size(
                sd_netlink *nl,
                uint16_t...`
  - `sd_genl_message_new` (function, line 380) `int sd_genl_message_new(sd_netlink *nl, const char *family_name, uint8_t cmd, sd_netlink_message ...`
  - `sd_genl_message_get_family_name` (function, line 396) `int sd_genl_message_get_family_name(sd_netlink *nl, sd_netlink_message *m, const char **ret)`
  - `sd_genl_message_get_command` (function, line 418) `int sd_genl_message_get_command(sd_netlink *nl, sd_netlink_message *m, uint8_t *ret)`
  - `genl_family_get_multicast_group_id_by_name` (function, line 448) `static int genl_family_get_multicast_group_id_by_name(const GenericNetlinkFamily *f, const char *...`
  - `sd_genl_add_match` (function, line 463) `int sd_genl_add_match(
                sd_netlink *nl,
                sd_netlink_slot **ret_slot...`
  - `sd_genl_socket_open` (function, line 498) `int sd_genl_socket_open(sd_netlink **ret)`
  - `free` (function, line 43) `free(f->name);`
  - `hashmap_free` (function, line 45) `hashmap_free(f->multicast_group_by_name);`
  - `mfree` (function, line 46) `return mfree(f);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 49) `DEFINE_TRIVIAL_CLEANUP_FUNC(GenericNetlinkFamily*, genl_family_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 51) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( genl_family_hash_ops_by_name, char, string_hash_func, string_compare_func, GenericNetlinkFamily, genl_family_free);`
  - `assert` (function, line 63) `assert(nl);`
  - `TAKE_PTR` (function, line 101) `TAKE_PTR(f);`
  - `log_debug` (function, line 189) `log_debug("sd-netlink: received multicast group '%s' for generic netlink family '%s' with id == 0, ignoring", group_name, f->name);`
  - `hashmap_remove` (function, line 212) `hashmap_remove(nl->genl_family_by_id, UINT_TO_PTR(f->id));`
  - `genl_get_policy_set_by_name` (function, line 226) `return genl_get_policy_set_by_name(family->name);`
  - `assert_return` (function, line 384) `assert_return(nl, -EINVAL);`
  - `netlink_add_match_internal` (function, line 494) `return netlink_add_match_internal(nl, ret_slot, &multicast_group_id, 1, f->id, command, callback, destroy_callback, userdata, description);`
  - `netlink_open_family` (function, line 500) `return netlink_open_family(ret, NETLINK_GENERIC);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/uapi/linux/genetlink.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-genl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `genl_clear_family` (function, line 7) `void genl_clear_family(sd_netlink *nl);`
  - `CTRL_GENL_NAME` (macro, line 5) `#define CTRL_GENL_NAME`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-types-genl.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`

## src/libsystemd/sd-netlink/netlink-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reply_callback` (struct, line 17)
  - `match_callback` (struct, line 24)
  - `sd_netlink_slot` (struct, line 40)
  - `NetlinkIgnoredSerial` (struct, line 58)
  - `sd_netlink` (struct, line 63)
  - `netlink_attribute` (struct, line 106)
  - `netlink_container` (struct, line 112)
  - `sd_netlink_message` (struct, line 119)
  - `NetlinkSlotType` (enum, line 34)
  - `n_ref` (type_alias, line 39) `typedef struct sd_netlink_slot { unsigned n_ref;`
  - `serial` (type_alias, line 57) `typedef struct NetlinkIgnoredSerial { uint32_t serial;`
  - `n_ref` (type_alias, line 62) `typedef struct sd_netlink { unsigned n_ref;`
  - `n_ref` (type_alias, line 118) `typedef struct sd_netlink_message { unsigned n_ref;`
  - `message_get_serial` (function, line 143) `static inline uint32_t message_get_serial(sd_netlink_message *m)`
  - `LIST_FIELDS` (function, line 30) `LIST_FIELDS(struct match_callback, match_callbacks);`
  - `LIST_HEAD` (function, line 90) `LIST_HEAD(struct match_callback, match_callbacks);`
  - `message_new_empty` (function, line 132) `int message_new_empty(sd_netlink *nl, sd_netlink_message **ret);`
  - `message_new_full` (function, line 134) `int message_new_full( sd_netlink *nl, uint16_t nlmsg_type, uint16_t nlmsg_flags, const NLAPolicySet *policy_set, size_t header_size, sd_netlink_message **ret);`
  - `message_new` (function, line 141) `int message_new(sd_netlink *nl, sd_netlink_message **ret, uint16_t type, uint16_t flags);`
  - `message_new_synthetic_error` (function, line 142) `int message_new_synthetic_error(sd_netlink *nl, int error, uint32_t serial, sd_netlink_message **ret);`
  - `assert` (function, line 145) `assert(m);`
  - `message_seal` (function, line 148) `void message_seal(sd_netlink_message *m);`
  - `netlink_open_family` (function, line 150) `int netlink_open_family(sd_netlink **ret, int family);`
  - `netlink_pid_changed` (function, line 152) `bool netlink_pid_changed(sd_netlink *nl);`
  - `socket_bind` (function, line 153) `int socket_bind(sd_netlink *nl);`
  - `socket_broadcast_group_ref` (function, line 155) `int socket_broadcast_group_ref(sd_netlink *nl, unsigned group);`
  - `socket_broadcast_group_unref` (function, line 156) `int socket_broadcast_group_unref(sd_netlink *nl, unsigned group);`
  - `socket_write_message` (function, line 157) `int socket_write_message(sd_netlink *nl, sd_netlink_message *m);`
  - `socket_read_message` (function, line 158) `int socket_read_message(sd_netlink *nl);`
  - `netlink_add_match_internal` (function, line 159) `int netlink_add_match_internal( sd_netlink *nl, sd_netlink_slot **ret_slot, const uint32_t *groups, size_t n_groups, uint16_t type, uint8_t cmd, sd_netlink_message_handler_t callback, sd_netlink_destr`
  - `_cleanup_` (function, line 174) `_cleanup_(sd_netlink_unrefp) _unused_ sd_netlink *_dont_destroy_##nl = sd_netlink_ref(nl) bool nfproto_is_valid(int nfproto);`
  - `sd_nfnl_socket_open` (function, line 180) `int sd_nfnl_socket_open(sd_netlink **ret);`
  - `sd_nfnl_send_batch` (function, line 181) `int sd_nfnl_send_batch( sd_netlink *nfnl, sd_netlink_message **messages, size_t n_messages, uint32_t **ret_serials);`
  - `sd_nfnl_call_batch` (function, line 186) `int sd_nfnl_call_batch( sd_netlink *nfnl, sd_netlink_message **messages, size_t n_messages, uint64_t usec);`
  - `sd_nfnl_message_new` (function, line 191) `int sd_nfnl_message_new( sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, uint16_t subsys, uint16_t msg_type, uint16_t flags);`
  - `sd_nfnl_nft_message_new_table` (function, line 198) `int sd_nfnl_nft_message_new_table(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, const char *table);`
  - `sd_nfnl_nft_message_new_basechain` (function, line 200) `int sd_nfnl_nft_message_new_basechain(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, const char *table, const char *chain, const char *type, uint8_t hook, int prio);`
  - `sd_nfnl_nft_message_new_rule` (function, line 203) `int sd_nfnl_nft_message_new_rule(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, const char *table, const char *chain);`
  - `sd_nfnl_nft_message_new_set` (function, line 205) `int sd_nfnl_nft_message_new_set(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, const char *table, const char *set_name, uint32_t set_id, uint32_t klen);`
  - `sd_nfnl_nft_message_new_setelems` (function, line 208) `int sd_nfnl_nft_message_new_setelems(sd_netlink *nfnl, sd_netlink_message **ret, int add, int nfproto, const char *table, const char *set_name);`
  - `sd_nfnl_nft_message_append_setelem` (function, line 210) `int sd_nfnl_nft_message_append_setelem(sd_netlink_message *m, uint32_t index, const void *key, size_t key_len, const void *data, size_t data_len, uint32_t flags);`
  - `NETLINK_DEFAULT_TIMEOUT_USEC` (macro, line 10) `#define NETLINK_DEFAULT_TIMEOUT_USEC`
  - `NETLINK_RQUEUE_MAX` (macro, line 12) `#define NETLINK_RQUEUE_MAX`
  - `NETLINK_CONTAINER_DEPTH` (macro, line 14) `#define NETLINK_CONTAINER_DEPTH`
  - `NETLINK_DONT_DESTROY` (macro, line 173) `#define NETLINK_DONT_DESTROY(nl)`
- Depends on: `src/basic/list.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-netlink/netlink-types.h`
- Imported by: `src/core/cgroup.c`, `src/core/unit.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-message-rtnl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-types.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/network/networkd-manager.c`, `src/nspawn/nspawn.c`, `src/resolve/test-resolved-link.c`, `src/shared/firewall-util.c`, `src/test/test-firewall-util.c`, `src/test/test-nft-set.c`

## src/libsystemd/sd-netlink/netlink-message-nfnl.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nfproto_is_valid` (function, line 13) `bool nfproto_is_valid(int nfproto)`
  - `sd_nfnl_message_new` (function, line 24) `int sd_nfnl_message_new(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, uint16_t subsys,...`
  - `nfnl_message_set_res_id` (function, line 48) `static int nfnl_message_set_res_id(sd_netlink_message *m, uint16_t res_id)`
  - `nfnl_message_get_subsys` (function, line 60) `static int nfnl_message_get_subsys(sd_netlink_message *m, uint16_t *ret)`
  - `nfnl_message_new_batch` (function, line 75) `static int nfnl_message_new_batch(sd_netlink *nfnl, sd_netlink_message **ret, uint16_t subsys, ui...`
  - `sd_nfnl_send_batch` (function, line 95) `int sd_nfnl_send_batch(
                sd_netlink *nfnl,
                sd_netlink_message **me...`
  - `sd_nfnl_call_batch` (function, line 181) `int sd_nfnl_call_batch(
                sd_netlink *nfnl,
                sd_netlink_message **me...`
  - `sd_nfnl_nft_message_new_basechain` (function, line 231) `int sd_nfnl_nft_message_new_basechain(
                sd_netlink *nfnl,
                sd_netli...`
  - `sd_nfnl_nft_message_new_table` (function, line 280) `int sd_nfnl_nft_message_new_table(
                sd_netlink *nfnl,
                sd_netlink_m...`
  - `sd_nfnl_nft_message_new_rule` (function, line 301) `int sd_nfnl_nft_message_new_rule(
                sd_netlink *nfnl,
                sd_netlink_me...`
  - `sd_nfnl_nft_message_new_set` (function, line 327) `int sd_nfnl_nft_message_new_set(
                sd_netlink *nfnl,
                sd_netlink_mes...`
  - `sd_nfnl_nft_message_new_setelems` (function, line 363) `int sd_nfnl_nft_message_new_setelems(
                sd_netlink *nfnl,
                sd_netlin...`
  - `sd_nfnl_nft_message_append_setelem` (function, line 393) `int sd_nfnl_nft_message_append_setelem(
                sd_netlink_message *m,
                ui...`
  - `sd_nfnl_socket_open` (function, line 431) `int sd_nfnl_socket_open(sd_netlink **ret)`
  - `IN_SET` (function, line 15) `return IN_SET(nfproto, NFPROTO_UNSPEC, NFPROTO_INET, NFPROTO_IPV4, NFPROTO_ARP, NFPROTO_NETDEV, NFPROTO_BRIDGE, NFPROTO_IPV6);`
  - `assert_return` (function, line 28) `assert_return(nfnl, -EINVAL);`
  - `assert` (function, line 51) `assert(m);`
  - `netlink_seal_message` (function, line 133) `netlink_seal_message(nfnl, batch_begin);`
  - `sd_netlink_message_close_container` (function, line 424) `return sd_netlink_message_close_container(m);`
  - `netlink_open_family` (function, line 433) `return netlink_open_family(ret, NETLINK_NETFILTER);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/iovec-util.h`, `src/include/uapi/linux/netfilter.h`, `src/include/uapi/linux/netfilter/nf_tables.h`, `src/include/uapi/linux/netfilter/nfnetlink.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-message-rtnl.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rtnl_message_type_is_neigh` (function, line 12) `static bool rtnl_message_type_is_neigh(uint16_t type)`
  - `rtnl_message_type_is_route` (function, line 16) `static bool rtnl_message_type_is_route(uint16_t type)`
  - `rtnl_message_type_is_nexthop` (function, line 20) `static bool rtnl_message_type_is_nexthop(uint16_t type)`
  - `rtnl_message_type_is_link` (function, line 24) `static bool rtnl_message_type_is_link(uint16_t type)`
  - `rtnl_message_type_is_addr` (function, line 30) `static bool rtnl_message_type_is_addr(uint16_t type)`
  - `rtnl_message_type_is_addrlabel` (function, line 34) `static bool rtnl_message_type_is_addrlabel(uint16_t type)`
  - `rtnl_message_type_is_routing_policy_rule` (function, line 38) `static bool rtnl_message_type_is_routing_policy_rule(uint16_t type)`
  - `rtnl_message_type_is_traffic_control` (function, line 42) `static bool rtnl_message_type_is_traffic_control(uint16_t type)`
  - `rtnl_message_type_is_mdb` (function, line 48) `static bool rtnl_message_type_is_mdb(uint16_t type)`
  - `rtnl_message_type_is_nsid` (function, line 52) `static bool rtnl_message_type_is_nsid(uint16_t type)`
  - `DEFINE_RTNL_MESSAGE_SETTER` (function, line 84) `DEFINE_RTNL_MESSAGE_SETTER(addr, struct ifaddrmsg, element, name, value_type)
#define DEFINE_RTNL...`
  - `sd_rtnl_message_link_set_flags` (function, line 142) `int sd_rtnl_message_link_set_flags(sd_netlink_message *m, uint32_t flags, uint32_t change)`
  - `sd_rtnl_message_addrlabel_set_prefixlen` (function, line 189) `int sd_rtnl_message_addrlabel_set_prefixlen(sd_netlink_message *m, uint8_t prefixlen)`
  - `sd_rtnl_message_new_route` (function, line 224) `int sd_rtnl_message_new_route(
                sd_netlink *rtnl,
                sd_netlink_messa...`
  - `sd_rtnl_message_new_nexthop` (function, line 254) `int sd_rtnl_message_new_nexthop(sd_netlink *rtnl, sd_netlink_message **ret,
                     ...`
  - `sd_rtnl_message_new_neigh` (function, line 292) `int sd_rtnl_message_new_neigh(
                sd_netlink *rtnl,
                sd_netlink_messa...`
  - `sd_rtnl_message_new_link` (function, line 326) `int sd_rtnl_message_new_link(sd_netlink *rtnl, sd_netlink_message **ret, uint16_t nlmsg_type, int...`
  - `sd_rtnl_message_new_addr` (function, line 351) `int sd_rtnl_message_new_addr(
                sd_netlink *rtnl,
                sd_netlink_messag...`
  - `sd_rtnl_message_new_addr_update` (function, line 380) `int sd_rtnl_message_new_addr_update(
                sd_netlink *rtnl,
                sd_netlink...`
  - `sd_rtnl_message_get_family` (function, line 396) `int sd_rtnl_message_get_family(sd_netlink_message *m, int *ret)`
  - `sd_rtnl_message_new_addrlabel` (function, line 423) `int sd_rtnl_message_new_addrlabel(
                sd_netlink *rtnl,
                sd_netlink_m...`
  - `sd_rtnl_message_new_routing_policy_rule` (function, line 451) `int sd_rtnl_message_new_routing_policy_rule(
                sd_netlink *rtnl,
                sd...`
  - `sd_rtnl_message_new_traffic_control` (function, line 476) `int sd_rtnl_message_new_traffic_control(
                sd_netlink *rtnl,
                sd_net...`
  - `sd_rtnl_message_new_mdb` (function, line 505) `int sd_rtnl_message_new_mdb(
                sd_netlink *rtnl,
                sd_netlink_message...`
  - `sd_rtnl_message_new_nsid` (function, line 531) `int sd_rtnl_message_new_nsid(
                sd_netlink *rtnl,
                sd_netlink_messag...`
  - `IN_SET` (function, line 14) `return IN_SET(type, RTM_NEWNEIGH, RTM_GETNEIGH, RTM_DELNEIGH);`
  - `assert_return` (function, line 59) `assert_return(m, -EINVAL);`
  - `DEFINE_RTNL_MESSAGE_GETTER` (function, line 113) `DEFINE_RTNL_MESSAGE_GETTER(addr, struct ifaddrmsg, element, name, value_type) #define DEFINE_RTNL_MESSAGE_LINK_GETTER(element, name, value_type) \ DEFINE_RTNL_MESSAGE_GETTER(link, struct ifinfomsg, el`
  - `DEFINE_RTNL_MESSAGE_LINK_GETTER` (function, line 135) `DEFINE_RTNL_MESSAGE_LINK_GETTER(ifi_index, ifindex, int);`
  - `DEFINE_RTNL_MESSAGE_ROUTE_GETTER` (function, line 158) `DEFINE_RTNL_MESSAGE_ROUTE_GETTER(rtm_family, family, int);`
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_GETTER` (function, line 175) `DEFINE_RTNL_MESSAGE_NEXTHOP_GETTER(nh_family, family, int);`
  - `DEFINE_RTNL_MESSAGE_NEIGH_GETTER` (function, line 180) `DEFINE_RTNL_MESSAGE_NEIGH_GETTER(ndm_ifindex, ifindex, int);`
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_GETTER` (function, line 187) `DEFINE_RTNL_MESSAGE_ADDRLABEL_GETTER(ifal_prefixlen, prefixlen, uint8_t);`
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_GETTER` (function, line 206) `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_GETTER(family, family, int);`
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_GETTER` (function, line 220) `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_GETTER(tcm_ifindex, ifindex, int);`
  - `assert_not_reached` (function, line 272) `default: assert_not_reached();`
  - `assert` (function, line 400) `assert(m->hdr);`
  - `DEFINE_RTNL_MESSAGE_SETTER` (macro, line 56) `#define DEFINE_RTNL_MESSAGE_SETTER(class, header_type, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_PREFIXLEN_SETTER` (macro, line 67) `#define DEFINE_RTNL_MESSAGE_PREFIXLEN_SETTER(class, header_type, family_element, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDR_SETTER` (macro, line 82) `#define DEFINE_RTNL_MESSAGE_ADDR_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_LINK_SETTER` (macro, line 85) `#define DEFINE_RTNL_MESSAGE_LINK_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTE_SETTER` (macro, line 87) `#define DEFINE_RTNL_MESSAGE_ROUTE_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_SETTER` (macro, line 89) `#define DEFINE_RTNL_MESSAGE_NEXTHOP_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEIGH_SETTER` (macro, line 91) `#define DEFINE_RTNL_MESSAGE_NEIGH_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_SETTER` (macro, line 93) `#define DEFINE_RTNL_MESSAGE_ADDRLABEL_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_SETTER` (macro, line 95) `#define DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_SETTER` (macro, line 97) `#define DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_GETTER` (macro, line 99) `#define DEFINE_RTNL_MESSAGE_GETTER(class, header_type, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDR_GETTER` (macro, line 111) `#define DEFINE_RTNL_MESSAGE_ADDR_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_LINK_GETTER` (macro, line 114) `#define DEFINE_RTNL_MESSAGE_LINK_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTE_GETTER` (macro, line 116) `#define DEFINE_RTNL_MESSAGE_ROUTE_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_GETTER` (macro, line 118) `#define DEFINE_RTNL_MESSAGE_NEXTHOP_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEIGH_GETTER` (macro, line 120) `#define DEFINE_RTNL_MESSAGE_NEIGH_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_GETTER` (macro, line 122) `#define DEFINE_RTNL_MESSAGE_ADDRLABEL_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_GETTER` (macro, line 124) `#define DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_GETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_GETTER` (macro, line 126) `#define DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_GETTER(element, name, value_type)`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/fib_rules.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/include/uapi/linux/if_bridge.h`, `src/include/uapi/linux/nexthop.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-message.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `message_new_empty` (function, line 19) `int message_new_empty(sd_netlink *nl, sd_netlink_message **ret)`
  - `message_new_full` (function, line 42) `int message_new_full(
                sd_netlink *nl,
                uint16_t nlmsg_type,
      ...`
  - `message_new` (function, line 79) `int message_new(sd_netlink *nl, sd_netlink_message **ret, uint16_t nlmsg_type, uint16_t nlmsg_flags)`
  - `message_new_synthetic_error` (function, line 94) `int message_new_synthetic_error(sd_netlink *nl, int error, uint32_t serial, sd_netlink_message **...`
  - `sd_netlink_message_set_request_dump` (function, line 113) `int sd_netlink_message_set_request_dump(sd_netlink_message *m, int dump)`
  - `sd_netlink_message_unref` (function, line 129) `sd_netlink_message* sd_netlink_message_unref(sd_netlink_message *m)`
  - `sd_netlink_message_get_type` (function, line 146) `int sd_netlink_message_get_type(sd_netlink_message *m, uint16_t *ret)`
  - `sd_netlink_message_set_flags` (function, line 155) `int sd_netlink_message_set_flags(sd_netlink_message *m, uint16_t flags)`
  - `sd_netlink_message_is_broadcast` (function, line 164) `int sd_netlink_message_is_broadcast(sd_netlink_message *m)`
  - `add_rtattr` (function, line 172) `static int add_rtattr(sd_netlink_message *m, uint16_t attr_type, const void *data, size_t data_le...`
  - `message_attribute_has_type` (function, line 213) `static int message_attribute_has_type(sd_netlink_message *m, size_t *ret_size, uint16_t attr_type...`
  - `sd_netlink_message_append_string` (function, line 230) `int sd_netlink_message_append_string(sd_netlink_message *m, uint16_t attr_type, const char *data)`
  - `sd_netlink_message_append_strv` (function, line 256) `int sd_netlink_message_append_strv(sd_netlink_message *m, uint16_t attr_type, const char* const *...`
  - `STRV_FOREACH` (function, line 268) `STRV_FOREACH(p, data)`
  - `sd_netlink_message_append_flag` (function, line 284) `int sd_netlink_message_append_flag(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_append_u8` (function, line 302) `int sd_netlink_message_append_u8(sd_netlink_message *m, uint16_t attr_type, uint8_t data)`
  - `sd_netlink_message_append_u16` (function, line 319) `int sd_netlink_message_append_u16(sd_netlink_message *m, uint16_t attr_type, uint16_t data)`
  - `sd_netlink_message_append_u32` (function, line 336) `int sd_netlink_message_append_u32(sd_netlink_message *m, uint16_t attr_type, uint32_t data)`
  - `sd_netlink_message_append_u64` (function, line 353) `int sd_netlink_message_append_u64(sd_netlink_message *m, uint16_t attr_type, uint64_t data)`
  - `sd_netlink_message_append_s8` (function, line 370) `int sd_netlink_message_append_s8(sd_netlink_message *m, uint16_t attr_type, int8_t data)`
  - `sd_netlink_message_append_s16` (function, line 387) `int sd_netlink_message_append_s16(sd_netlink_message *m, uint16_t attr_type, int16_t data)`
  - `sd_netlink_message_append_s32` (function, line 404) `int sd_netlink_message_append_s32(sd_netlink_message *m, uint16_t attr_type, int32_t data)`
  - `sd_netlink_message_append_s64` (function, line 421) `int sd_netlink_message_append_s64(sd_netlink_message *m, uint16_t attr_type, int64_t data)`
  - `sd_netlink_message_append_data` (function, line 438) `int sd_netlink_message_append_data(sd_netlink_message *m, uint16_t attr_type, const void *data, s...`
  - `sd_netlink_message_append_container_data` (function, line 451) `int sd_netlink_message_append_container_data(
                sd_netlink_message *m,
            ...`
  - `netlink_message_append_in_addr_union` (function, line 474) `int netlink_message_append_in_addr_union(sd_netlink_message *m, uint16_t attr_type, int family, c...`
  - `sd_netlink_message_append_in_addr` (function, line 493) `int sd_netlink_message_append_in_addr(sd_netlink_message *m, uint16_t attr_type, const struct in_...`
  - `sd_netlink_message_append_in6_addr` (function, line 497) `int sd_netlink_message_append_in6_addr(sd_netlink_message *m, uint16_t attr_type, const struct in...`
  - `netlink_message_append_sockaddr_union` (function, line 501) `int netlink_message_append_sockaddr_union(sd_netlink_message *m, uint16_t attr_type, const union ...`
  - `sd_netlink_message_append_sockaddr_in` (function, line 520) `int sd_netlink_message_append_sockaddr_in(sd_netlink_message *m, uint16_t attr_type, const struct...`
  - `sd_netlink_message_append_sockaddr_in6` (function, line 524) `int sd_netlink_message_append_sockaddr_in6(sd_netlink_message *m, uint16_t attr_type, const struc...`
  - `sd_netlink_message_append_ether_addr` (function, line 528) `int sd_netlink_message_append_ether_addr(sd_netlink_message *m, uint16_t attr_type, const struct ...`
  - `netlink_message_append_hw_addr` (function, line 546) `int netlink_message_append_hw_addr(sd_netlink_message *m, uint16_t attr_type, const struct hw_add...`
  - `sd_netlink_message_append_cache_info` (function, line 565) `int sd_netlink_message_append_cache_info(sd_netlink_message *m, uint16_t attr_type, const struct ...`
  - `sd_netlink_message_open_container` (function, line 583) `int sd_netlink_message_open_container(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_open_container_union` (function, line 632) `int sd_netlink_message_open_container_union(sd_netlink_message *m, uint16_t attr_type, const char...`
  - `sd_netlink_message_close_container` (function, line 671) `int sd_netlink_message_close_container(sd_netlink_message *m)`
  - `sd_netlink_message_open_array` (function, line 683) `int sd_netlink_message_open_array(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_cancel_array` (function, line 701) `int sd_netlink_message_cancel_array(sd_netlink_message *m)`
  - `netlink_message_read_internal` (function, line 721) `static int netlink_message_read_internal(
                sd_netlink_message *m,
                ...`
  - `netlink_message_read_impl` (function, line 757) `static int netlink_message_read_impl(
                sd_netlink_message *m,
                uint...`
  - `sd_netlink_message_read` (function, line 797) `int sd_netlink_message_read(sd_netlink_message *m, uint16_t attr_type, size_t size, void *ret)`
  - `sd_netlink_message_read_data` (function, line 806) `int sd_netlink_message_read_data(sd_netlink_message *m, uint16_t attr_type, size_t *ret_size, voi...`
  - `sd_netlink_message_read_string_strdup` (function, line 832) `int sd_netlink_message_read_string_strdup(sd_netlink_message *m, uint16_t attr_type, char **ret)`
  - `sd_netlink_message_read_string` (function, line 845) `int sd_netlink_message_read_string(sd_netlink_message *m, uint16_t attr_type, const char **ret)`
  - `sd_netlink_message_read_u8` (function, line 868) `int sd_netlink_message_read_u8(sd_netlink_message *m, uint16_t attr_type, uint8_t *ret)`
  - `sd_netlink_message_read_u16` (function, line 877) `int sd_netlink_message_read_u16(sd_netlink_message *m, uint16_t attr_type, uint16_t *ret)`
  - `sd_netlink_message_read_u32` (function, line 897) `int sd_netlink_message_read_u32(sd_netlink_message *m, uint16_t attr_type, uint32_t *ret)`
  - `sd_netlink_message_read_u64` (function, line 917) `int sd_netlink_message_read_u64(sd_netlink_message *m, uint16_t attr_type, uint64_t *ret)`
  - `sd_netlink_message_read_ether_addr` (function, line 937) `int sd_netlink_message_read_ether_addr(sd_netlink_message *m, uint16_t attr_type, struct ether_ad...`
  - `netlink_message_read_hw_addr` (function, line 946) `int netlink_message_read_hw_addr(sd_netlink_message *m, uint16_t attr_type, struct hw_addr_data *...`
  - `sd_netlink_message_read_cache_info` (function, line 964) `int sd_netlink_message_read_cache_info(sd_netlink_message *m, uint16_t attr_type, struct ifa_cach...`
  - `netlink_message_read_in_addr_union` (function, line 973) `int netlink_message_read_in_addr_union(sd_netlink_message *m, uint16_t attr_type, int family, uni...`
  - `sd_netlink_message_read_in_addr` (function, line 992) `int sd_netlink_message_read_in_addr(sd_netlink_message *m, uint16_t attr_type, struct in_addr *ret)`
  - `sd_netlink_message_read_in6_addr` (function, line 1001) `int sd_netlink_message_read_in6_addr(sd_netlink_message *m, uint16_t attr_type, struct in6_addr *...`
  - `sd_netlink_message_has_flag` (function, line 1010) `int sd_netlink_message_has_flag(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_read_strv` (function, line 1031) `int sd_netlink_message_read_strv(sd_netlink_message *m, uint16_t container_type, uint16_t attr_ty...`
  - `netlink_container_parse` (function, line 1092) `static int netlink_container_parse(
                sd_netlink_message *m,
                struct...`
  - `sd_netlink_message_enter_container` (function, line 1128) `int sd_netlink_message_enter_container(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_enter_array` (function, line 1215) `int sd_netlink_message_enter_array(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_exit_container` (function, line 1244) `int sd_netlink_message_exit_container(sd_netlink_message *m)`
  - `sd_netlink_message_get_max_attribute` (function, line 1258) `int sd_netlink_message_get_max_attribute(sd_netlink_message *m, uint16_t *ret)`
  - `sd_netlink_message_is_error` (function, line 1267) `int sd_netlink_message_is_error(sd_netlink_message *m)`
  - `sd_netlink_message_get_errno` (function, line 1274) `int sd_netlink_message_get_errno(sd_netlink_message *m)`
  - `netlink_message_parse_error` (function, line 1288) `static int netlink_message_parse_error(sd_netlink_message *m)`
  - `sd_netlink_message_rewind` (function, line 1309) `int sd_netlink_message_rewind(sd_netlink_message *m, sd_netlink *nl)`
  - `message_seal` (function, line 1348) `void message_seal(sd_netlink_message *m)`
  - `sd_netlink_message_next` (function, line 1354) `sd_netlink_message* sd_netlink_message_next(sd_netlink_message *m)`
  - `assert` (function, line 22) `assert(nl);`
  - `assert_return` (function, line 84) `assert_return(nl, -EINVAL);`
  - `SET_FLAG` (function, line 122) `SET_FLAG(m->hdr->nlmsg_flags, NLM_F_DUMP, dump);`
  - `DEFINE_TRIVIAL_REF_FUNC` (function, line 127) `DEFINE_TRIVIAL_REF_FUNC(sd_netlink_message, sd_netlink_message);`
  - `free` (function, line 133) `free(m->hdr);`
  - `rtattr_append_attribute_internal` (function, line 199) `rtattr_append_attribute_internal(rta, attr_type, data, data_length);`
  - `GET_CONTAINER` (function, line 204) `GET_CONTAINER(m, i)->rta_len += RTA_SPACE(data_length);`
  - `policy_set_union_get_policy_set_by_family` (function, line 613) `policy_set_union_get_policy_set_by_family( policy_set_union, family);`
  - `policy_set_get_policy_set` (function, line 618) `policy_set_get_policy_set( m->containers[m->n_containers].policy_set, attr_type);`
  - `policy_set_union_get_policy_set_by_string` (function, line 652) `policy_set_union_get_policy_set_by_string( policy_set_union, key);`
  - `RTA_PAYLOAD` (function, line 754) `return RTA_PAYLOAD(rta);`
  - `strdup_to` (function, line 842) `return strdup_to(ret, s);`
  - `policy_set_union_get_match_attribute` (function, line 1162) `policy_set_union_get_match_attribute(policy_set_union), &key);`
  - `assert_not_reached` (function, line 1189) `default: assert_not_reached();`
  - `GET_CONTAINER` (macro, line 17) `#define GET_CONTAINER(m, i)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/netinet/in.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-slot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlink_slot_allocate` (function, line 11) `int netlink_slot_allocate(
                sd_netlink *nl,
                bool floating,
       ...`
  - `netlink_slot_disconnect` (function, line 51) `void netlink_slot_disconnect(sd_netlink_slot *slot, bool unref)`
  - `netlink_slot_free` (function, line 93) `static sd_netlink_slot* netlink_slot_free(sd_netlink_slot *slot)`
  - `sd_netlink_slot_get_netlink` (function, line 107) `sd_netlink* sd_netlink_slot_get_netlink(sd_netlink_slot *slot)`
  - `sd_netlink_slot_get_userdata` (function, line 113) `void* sd_netlink_slot_get_userdata(sd_netlink_slot *slot)`
  - `sd_netlink_slot_set_userdata` (function, line 119) `void* sd_netlink_slot_set_userdata(sd_netlink_slot *slot, void *userdata)`
  - `sd_netlink_slot_get_destroy_callback` (function, line 130) `int sd_netlink_slot_get_destroy_callback(sd_netlink_slot *slot, sd_netlink_destroy_t *ret)`
  - `sd_netlink_slot_set_destroy_callback` (function, line 139) `int sd_netlink_slot_set_destroy_callback(sd_netlink_slot *slot, sd_netlink_destroy_t callback)`
  - `sd_netlink_slot_get_floating` (function, line 146) `int sd_netlink_slot_get_floating(sd_netlink_slot *slot)`
  - `sd_netlink_slot_set_floating` (function, line 152) `int sd_netlink_slot_set_floating(sd_netlink_slot *slot, int b)`
  - `sd_netlink_slot_get_description` (function, line 174) `int sd_netlink_slot_get_description(sd_netlink_slot *slot, const char **ret)`
  - `sd_netlink_slot_set_description` (function, line 183) `int sd_netlink_slot_set_description(sd_netlink_slot *slot, const char *description)`
  - `assert` (function, line 22) `assert(nl);`
  - `LIST_PREPEND` (function, line 44) `LIST_PREPEND(slots, nl->slots, slot);`
  - `LIST_REMOVE` (function, line 70) `case NETLINK_MATCH_CALLBACK: LIST_REMOVE(match_callbacks, nl->match_callbacks, &slot->match_callback);`
  - `assert_not_reached` (function, line 80) `default: assert_not_reached();`
  - `free` (function, line 101) `free(slot->description);`
  - `mfree` (function, line 103) `return mfree(slot);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 105) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_netlink_slot, sd_netlink_slot, netlink_slot_free);`
  - `assert_return` (function, line 109) `assert_return(slot, NULL);`
  - `sd_netlink_slot_ref` (function, line 165) `sd_netlink_slot_ref(slot);`
  - `sd_netlink_unref` (function, line 166) `sd_netlink_unref(slot->netlink);`
  - `sd_netlink_ref` (function, line 168) `sd_netlink_ref(slot->netlink);`
  - `sd_netlink_slot_unref` (function, line 169) `sd_netlink_slot_unref(slot);`
  - `free_and_strdup` (function, line 186) `return free_and_strdup(&slot->description, description);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/prioq.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-slot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `netlink_slot_allocate` (function, line 6) `int netlink_slot_allocate( sd_netlink *nl, bool floating, NetlinkSlotType type, size_t extra, void *userdata, const char *description, sd_netlink_slot **ret);`
  - `netlink_slot_disconnect` (function, line 15) `void netlink_slot_disconnect(sd_netlink_slot *slot, bool unref);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-netlink/netlink-internal.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/sd-netlink.c`

## src/libsystemd/sd-netlink/netlink-sock-diag.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_sock_diag_socket_open` (function, line 8) `int sd_sock_diag_socket_open(sd_netlink **ret)`
  - `sd_sock_diag_message_new_unix` (function, line 12) `int sd_sock_diag_message_new_unix(
                sd_netlink *sdnl,
                sd_netlink_m...`
  - `netlink_open_family` (function, line 10) `return netlink_open_family(ret, NETLINK_SOCK_DIAG);`
  - `assert_return` (function, line 22) `assert_return(sdnl, -EINVAL);`
- Depends on: `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.h`

## src/libsystemd/sd-netlink/netlink-sock-diag.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_sock_diag_socket_open` (function, line 7) `int sd_sock_diag_socket_open(sd_netlink **ret);`
  - `sd_sock_diag_message_new_unix` (function, line 9) `int sd_sock_diag_message_new_unix(sd_netlink *sdnl, sd_netlink_message **ret, ino_t inode, uint64_t cookie, uint32_t show);`
- Depends on: `src/systemd/sd-netlink.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-sock-diag.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/shared/socket-netlink.c`

## src/libsystemd/sd-netlink/netlink-socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `broadcast_groups_get` (function, line 14) `static int broadcast_groups_get(sd_netlink *nl)`
  - `socket_bind` (function, line 39) `int socket_bind(sd_netlink *nl)`
  - `broadcast_group_get_ref` (function, line 59) `static unsigned broadcast_group_get_ref(sd_netlink *nl, unsigned group)`
  - `broadcast_group_set_ref` (function, line 65) `static int broadcast_group_set_ref(sd_netlink *nl, unsigned group, unsigned n_ref)`
  - `broadcast_group_join` (function, line 71) `static int broadcast_group_join(sd_netlink *nl, unsigned group)`
  - `socket_broadcast_group_ref` (function, line 80) `int socket_broadcast_group_ref(sd_netlink *nl, unsigned group)`
  - `socket_broadcast_group_unref` (function, line 101) `int socket_broadcast_group_unref(sd_netlink *nl, unsigned group)`
  - `socket_write_message` (function, line 127) `int socket_write_message(sd_netlink *nl, sd_netlink_message *m)`
  - `socket_recv_message` (function, line 143) `static int socket_recv_message(int fd, void *buf, size_t buf_size, uint32_t *ret_mcast_group, boo...`
  - `netlink_queue_received_message` (function, line 217) `static int netlink_queue_received_message(sd_netlink *nl, sd_netlink_message *m)`
  - `netlink_queue_partially_received_message` (function, line 275) `static int netlink_queue_partially_received_message(sd_netlink *nl, sd_netlink_message *m)`
  - `parse_message_one` (function, line 296) `static int parse_message_one(sd_netlink *nl, uint32_t group, const struct nlmsghdr *hdr, sd_netli...`
  - `socket_read_message` (function, line 356) `int socket_read_message(sd_netlink *nl)`
  - `assert` (function, line 19) `assert(nl);`
  - `PTR_TO_UINT` (function, line 62) `return PTR_TO_UINT(hashmap_get(nl->broadcast_group_refs, UINT_TO_PTR(group)));`
  - `hashmap_ensure_replace` (function, line 68) `return hashmap_ensure_replace(&nl->broadcast_group_refs, NULL, UINT_TO_PTR(group), UINT_TO_PTR(n_ref));`
  - `setsockopt_int` (function, line 78) `return setsockopt_int(nl->fd, SOL_NETLINK, NETLINK_ADD_MEMBERSHIP, group);`
  - `log_debug` (function, line 179) `log_debug("sd-netlink: ignoring message from PID %"PRIu32, sender.nl.nl_pid);`
  - `recvmsg_safe` (function, line 183) `* recvmsg_safe() returns in case the payload or cdata is truncated. Given we just * want to drop the message we also don't care if its payload or cdata was * truncated. */ n = recvmsg_safe(fd, &msg, 0`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 212) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( netlink_message_hash_ops, void, trivial_hash_func, trivial_compare_func, sd_netlink_message, sd_netlink_message_unref);`
  - `free` (function, line 230) `free(s);`
  - `sd_netlink_message_ref` (function, line 242) `sd_netlink_message_ref(m);`
  - `sd_netlink_message_unref` (function, line 268) `sd_netlink_message_unref(ordered_set_remove(nl->rqueue, m));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/socket-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-types-genl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `genl_get_policy_set_by_name` (function, line 249) `const NLAPolicySet *genl_get_policy_set_by_name(const char *name)`
  - `DEFINE_POLICY_SET` (function, line 23) `DEFINE_POLICY_SET(genl_ctrl_mcast_group);`
  - `policy_set_union_get_policy_set_by_string` (function, line 251) `return policy_set_union_get_policy_set_by_string(&genl_policy_set_union, name);`
- Depends on: `src/basic/missing-network.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/batman_adv.h`, `src/include/uapi/linux/fou.h`, `src/include/uapi/linux/genetlink.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_ether.h`, `src/include/uapi/linux/if_macsec.h`, `src/include/uapi/linux/l2tp.h`, `src/include/uapi/linux/nl80211.h`, `src/include/uapi/linux/wireguard.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLAPolicy` (struct, line 7)
  - `NLAPolicySet` (struct, line 16)
  - `NLAPolicySetUnionElement` (struct, line 21)
  - `NLAPolicySetUnion` (struct, line 29)
  - `family` (type_alias, line 20) `typedef struct NLAPolicySetUnionElement { union { int family;`
  - `BUILD_POLICY_WITH_SIZE` (macro, line 34) `#define BUILD_POLICY_WITH_SIZE(t, n)`
  - `BUILD_POLICY` (macro, line 37) `#define BUILD_POLICY(t)`
  - `BUILD_POLICY_NESTED_WITH_SIZE` (macro, line 39) `#define BUILD_POLICY_NESTED_WITH_SIZE(name, n)`
  - `BUILD_POLICY_NESTED` (macro, line 41) `#define BUILD_POLICY_NESTED(name)`
  - `_BUILD_POLICY_NESTED_UNION` (macro, line 43) `#define _BUILD_POLICY_NESTED_UNION(name, by)`
  - `BUILD_POLICY_NESTED_UNION_BY_STRING` (macro, line 45) `#define BUILD_POLICY_NESTED_UNION_BY_STRING(name)`
  - `BUILD_POLICY_NESTED_UNION_BY_FAMILY` (macro, line 47) `#define BUILD_POLICY_NESTED_UNION_BY_FAMILY(name)`
  - `_BUILD_POLICY_SET` (macro, line 49) `#define _BUILD_POLICY_SET(name)`
  - `DEFINE_POLICY_SET` (macro, line 52) `#define DEFINE_POLICY_SET(name)`
  - `BUILD_UNION_ELEMENT_BY_STRING` (macro, line 54) `# define BUILD_UNION_ELEMENT_BY_STRING(s, name)`
  - `BUILD_UNION_ELEMENT_BY_FAMILY` (macro, line 57) `# define BUILD_UNION_ELEMENT_BY_FAMILY(f, name)`
  - `DEFINE_POLICY_SET_UNION` (macro, line 59) `#define DEFINE_POLICY_SET_UNION(name, attr)`
- Depends on: `src/libsystemd/sd-netlink/netlink-types.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-types-genl.c`, `src/libsystemd/sd-netlink/netlink-types-nfnl.c`, `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/libsystemd/sd-netlink/netlink-types-sdnl.c`, `src/libsystemd/sd-netlink/netlink-types.c`

## src/libsystemd/sd-netlink/netlink-types-nfnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nfnl_get_policy` (function, line 186) `const NLAPolicy *nfnl_get_policy(uint16_t nlmsg_type)`
  - `DEFINE_POLICY_SET` (function, line 14) `DEFINE_POLICY_SET(nfnl_nft_table);`
  - `DEFINE_POLICY_SET_UNION` (function, line 107) `DEFINE_POLICY_SET_UNION(nfnl_expr_data, NFTA_EXPR_NAME);`
  - `policy_set_get_policy` (function, line 193) `return policy_set_get_policy(subsys, NFNL_MSG_TYPE(nlmsg_type));`
- Depends on: `src/include/uapi/linux/if.h`, `src/include/uapi/linux/netfilter/nf_tables.h`, `src/include/uapi/linux/netfilter/nfnetlink.h`, `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types-rtnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rtnl_get_policy` (function, line 1244) `const NLAPolicy *rtnl_get_policy(uint16_t nlmsg_type)`
  - `assert_cc` (function, line 44) `assert_cc(_BOND_ARP_TARGETS_MAX == BOND_MAX_ARP_TARGETS);`
  - `DEFINE_POLICY_SET` (function, line 78) `DEFINE_POLICY_SET(rtnl_bond_arp_ip_target);`
  - `DEFINE_IPTUN_TYPES` (function, line 273) `DEFINE_IPTUN_TYPES(iptun, U32);`
  - `DEFINE_POLICY_SET_UNION` (function, line 447) `DEFINE_POLICY_SET_UNION(rtnl_link_info_data, IFLA_INFO_KIND);`
  - `policy_set_get_policy` (function, line 1246) `return policy_set_get_policy(&rtnl_policy_set, nlmsg_type);`
  - `DEFINE_IPTUN_TYPES` (macro, line 250) `#define DEFINE_IPTUN_TYPES(name, flags_type)`
- Depends on: `src/basic/missing-network.h`, `src/include/override/netinet/in.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/batman_adv.h`, `src/include/uapi/linux/can/netlink.h`, `src/include/uapi/linux/can/vxcan.h`, `src/include/uapi/linux/cfm_bridge.h`, `src/include/uapi/linux/fib_rules.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_addr.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/include/uapi/linux/if_bridge.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/if_tunnel.h`, `src/include/uapi/linux/net_namespace.h`, `src/include/uapi/linux/nexthop.h`, `src/include/uapi/linux/pkt_sched.h`, `src/include/uapi/linux/rtnetlink.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types-sdnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sdnl_get_policy` (function, line 30) `const NLAPolicy *sdnl_get_policy(uint16_t nlmsg_type, uint16_t flags)`
  - `DEFINE_POLICY_SET` (function, line 17) `DEFINE_POLICY_SET(sdnl_req);`
  - `policy_set_get_policy` (function, line 35) `return policy_set_get_policy(&sdnl_msg_policy_set, nlmsg_type);`
- Depends on: `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`

## src/libsystemd/sd-netlink/netlink-types.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `policy_get_type` (function, line 28) `NLAType policy_get_type(const NLAPolicy *policy)`
  - `policy_get_size` (function, line 32) `size_t policy_get_size(const NLAPolicy *policy)`
  - `policy_get_policy_set` (function, line 36) `const NLAPolicySet *policy_get_policy_set(const NLAPolicy *policy)`
  - `policy_get_policy_set_union` (function, line 43) `const NLAPolicySetUnion *policy_get_policy_set_union(const NLAPolicy *policy)`
  - `netlink_get_policy_set_and_header_size` (function, line 50) `int netlink_get_policy_set_and_header_size(
                sd_netlink *nl,
                uint1...`
  - `policy_set_get_policy` (function, line 92) `const NLAPolicy *policy_set_get_policy(const NLAPolicySet *policy_set, uint16_t attr_type)`
  - `policy_set_get_policy_set` (function, line 109) `const NLAPolicySet *policy_set_get_policy_set(const NLAPolicySet *policy_set, uint16_t attr_type)`
  - `policy_set_get_policy_set_union` (function, line 119) `const NLAPolicySetUnion *policy_set_get_policy_set_union(const NLAPolicySet *policy_set, uint16_t...`
  - `policy_set_union_get_match_attribute` (function, line 129) `uint16_t policy_set_union_get_match_attribute(const NLAPolicySetUnion *policy_set_union)`
  - `policy_set_union_get_policy_set_by_string` (function, line 135) `const NLAPolicySet *policy_set_union_get_policy_set_by_string(const NLAPolicySetUnion *policy_set...`
  - `policy_set_union_get_policy_set_by_family` (function, line 147) `const NLAPolicySet *policy_set_union_get_policy_set_by_family(const NLAPolicySetUnion *policy_set...`
  - `DEFINE_POLICY_SET` (function, line 12) `DEFINE_POLICY_SET(empty);`
  - `assert` (function, line 38) `assert(policy);`
  - `ASSERT_PTR` (function, line 40) `return ASSERT_PTR(policy->policy_set);`
  - `genl_get_policy_set_and_header_size` (function, line 72) `case NETLINK_GENERIC: return genl_get_policy_set_and_header_size(nl, type, ret_policy_set, ret_header_size);`
- Depends on: `src/basic/string-util.h`, `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLAType` (enum, line 6)
  - `NLAPolicy` (type_alias, line 31) `typedef struct NLAPolicy NLAPolicy;`
  - `NLAPolicySet` (type_alias, line 33) `typedef struct NLAPolicySet NLAPolicySet;`
  - `NLAPolicySetUnion` (type_alias, line 34) `typedef struct NLAPolicySetUnion NLAPolicySetUnion;`
  - `rtnl_get_policy` (function, line 35) `const NLAPolicy *rtnl_get_policy(uint16_t nlmsg_type);`
  - `nfnl_get_policy` (function, line 37) `const NLAPolicy *nfnl_get_policy(uint16_t nlmsg_type);`
  - `sdnl_get_policy` (function, line 38) `const NLAPolicy *sdnl_get_policy(uint16_t nlmsg_type, uint16_t nlmsg_flags);`
  - `genl_get_policy_set_by_name` (function, line 39) `const NLAPolicySet *genl_get_policy_set_by_name(const char *name);`
  - `genl_get_policy_set_and_header_size` (function, line 40) `int genl_get_policy_set_and_header_size( sd_netlink *nl, uint16_t id, const NLAPolicySet **ret_policy_set, size_t *ret_header_size);`
  - `policy_get_type` (function, line 45) `NLAType policy_get_type(const NLAPolicy *policy);`
  - `policy_get_size` (function, line 47) `size_t policy_get_size(const NLAPolicy *policy);`
  - `policy_get_policy_set` (function, line 48) `const NLAPolicySet *policy_get_policy_set(const NLAPolicy *policy);`
  - `policy_get_policy_set_union` (function, line 49) `const NLAPolicySetUnion *policy_get_policy_set_union(const NLAPolicy *policy);`
  - `netlink_get_policy_set_and_header_size` (function, line 50) `int netlink_get_policy_set_and_header_size( sd_netlink *nl, uint16_t type, uint16_t flags, const NLAPolicySet **ret_policy_set, size_t *ret_header_size);`
  - `policy_set_get_policy` (function, line 57) `const NLAPolicy *policy_set_get_policy(const NLAPolicySet *policy_set, uint16_t attr_type);`
  - `policy_set_get_policy_set` (function, line 59) `const NLAPolicySet *policy_set_get_policy_set(const NLAPolicySet *policy_set, uint16_t attr_type);`
  - `policy_set_get_policy_set_union` (function, line 60) `const NLAPolicySetUnion *policy_set_get_policy_set_union(const NLAPolicySet *policy_set, uint16_t attr_type);`
  - `policy_set_union_get_match_attribute` (function, line 61) `uint16_t policy_set_union_get_match_attribute(const NLAPolicySetUnion *policy_set_union);`
  - `policy_set_union_get_policy_set_by_string` (function, line 62) `const NLAPolicySet *policy_set_union_get_policy_set_by_string(const NLAPolicySetUnion *policy_set_union, const char *string);`
  - `policy_set_union_get_policy_set_by_family` (function, line 63) `const NLAPolicySet *policy_set_union_get_policy_set_by_family(const NLAPolicySetUnion *policy_set_union, int family);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-types-internal.h`, `src/libsystemd/sd-netlink/netlink-types-sdnl.c`

## src/libsystemd/sd-netlink/netlink-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_newlink_message` (function, line 18) `static int parse_newlink_message(
                  sd_netlink_message *message,
                ...`
  - `rtnl_resolve_ifname_full` (function, line 59) `int rtnl_resolve_ifname_full(
                  sd_netlink **rtnl,
                  ResolveInter...`
  - `rtnl_resolve_interface_or_warn` (function, line 137) `int rtnl_resolve_interface_or_warn(sd_netlink **rtnl, const char *name)`
  - `set_link_name` (function, line 148) `static int set_link_name(sd_netlink *rtnl, int ifindex, const char *name)`
  - `rtnl_rename_link` (function, line 169) `int rtnl_rename_link(sd_netlink **rtnl, const char *orig_name, const char *new_name)`
  - `rtnl_set_link_name` (function, line 200) `int rtnl_set_link_name(sd_netlink **rtnl, int ifindex, const char *name, char* const *alternative...`
  - `STRV_FOREACH` (function, line 240) `STRV_FOREACH(a, alternative_names)`
  - `rtnl_set_link_properties` (function, line 284) `int rtnl_set_link_properties(
                sd_netlink **rtnl,
                int ifindex,
   ...`
  - `rtnl_update_link_alternative_names` (function, line 379) `static int rtnl_update_link_alternative_names(
                sd_netlink **rtnl,
               ...`
  - `rtnl_set_link_alternative_names` (function, line 426) `int rtnl_set_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names)`
  - `rtnl_delete_link_alternative_names` (function, line 430) `int rtnl_delete_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_n...`
  - `rtnl_set_link_alternative_names_by_ifname` (function, line 434) `int rtnl_set_link_alternative_names_by_ifname(
                sd_netlink **rtnl,
               ...`
  - `rtnl_get_link_info_full` (function, line 484) `int rtnl_get_link_info_full(
                sd_netlink **rtnl,
                int ifindex,
    ...`
  - `rtnl_log_parse_error` (function, line 584) `int rtnl_log_parse_error(int r)`
  - `rtnl_log_create_error` (function, line 588) `int rtnl_log_create_error(int r)`
  - `rtattr_append_attribute_internal` (function, line 592) `void rtattr_append_attribute_internal(struct rtattr *rta, unsigned short type, const void *data, ...`
  - `rtattr_append_attribute` (function, line 618) `int rtattr_append_attribute(struct rtattr **rta, unsigned short type, const void *data, size_t da...`
  - `netlink_pid_changed` (function, line 649) `bool netlink_pid_changed(sd_netlink *nl)`
  - `socket_open` (function, line 655) `static int socket_open(int family)`
  - `netlink_open_family` (function, line 665) `int netlink_open_family(sd_netlink **ret, int family)`
  - `serial_used` (function, line 681) `static bool serial_used(sd_netlink *nl, uint32_t serial)`
  - `netlink_seal_message` (function, line 690) `void netlink_seal_message(sd_netlink *nl, sd_netlink_message *m)`
  - `socket_writev_message` (function, line 712) `static int socket_writev_message(sd_netlink *nl, sd_netlink_message **m, size_t msgcount)`
  - `sd_netlink_sendv` (function, line 738) `int sd_netlink_sendv(
                sd_netlink *nl,
                sd_netlink_message **messag...`
  - `assert` (function, line 26) `assert(message);`
  - `rtnl_get_ifname_full` (function, line 131) `return rtnl_get_ifname_full(rtnl, ifindex, ret_name, ret_altnames);`
  - `sd_netlink_call` (function, line 166) `return sd_netlink_call(rtnl, message, 0, NULL);`
  - `strv_sort` (function, line 257) `strv_sort(new_altnames);`
  - `log_error_errno` (function, line 586) `return log_error_errno(r, "Failed to parse netlink message: %m");`
  - `memzero` (function, line 616) `memzero(padding, padding_length);`
  - `fork` (function, line 652) `* keeping it around over a fork(). Let's complain. */ return ASSERT_PTR(nl)->original_pid != getpid_cached();`
  - `fd_move_above_stdio` (function, line 662) `return fd_move_above_stdio(fd);`
  - `TAKE_FD` (function, line 677) `TAKE_FD(fd);`
  - `hashmap_contains` (function, line 684) `return hashmap_contains(nl->reply_callbacks, UINT32_TO_PTR(serial)) || hashmap_contains(nl->rqueue_by_serial, UINT32_TO_PTR(serial)) || hashmap_contains(nl->rqueue_partial_by_serial, UINT32_TO_PTR(ser`
  - `message_seal` (function, line 710) `message_seal(m);`
  - `assert_return` (function, line 747) `assert_return(nl, -EINVAL);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteVia` (struct, line 13)
  - `ResolveInterfaceNameFlag` (enum, line 78)
  - `family` (type_alias, line 13) `typedef struct RouteVia { uint16_t family;`
  - `rtnl_get_ifname_full` (function, line 28) `static inline int rtnl_get_ifname_full(sd_netlink **rtnl, int ifindex, char **ret_name, char ***r...`
  - `rtnl_get_ifname` (function, line 41) `static inline int rtnl_get_ifname(sd_netlink **rtnl, int ifindex, char **ret)`
  - `rtnl_get_link_alternative_names` (function, line 44) `static inline int rtnl_get_link_alternative_names(sd_netlink **rtnl, int ifindex, char ***ret)`
  - `rtnl_get_link_info` (function, line 47) `static inline int rtnl_get_link_info(
                sd_netlink **rtnl,
                int ifin...`
  - `rtnl_get_link_hw_addr` (function, line 67) `static inline int rtnl_get_link_hw_addr(sd_netlink **rtnl, int ifindex, struct hw_addr_data *ret)`
  - `rtnl_resolve_link_alternative_name` (function, line 91) `static inline int rtnl_resolve_link_alternative_name(sd_netlink **rtnl, const char *name, char **...`
  - `rtnl_resolve_ifname` (function, line 94) `static inline int rtnl_resolve_ifname(sd_netlink **rtnl, const char *name)`
  - `rtnl_resolve_interface` (function, line 97) `static inline int rtnl_resolve_interface(sd_netlink **rtnl, const char *name)`
  - `rtnl_append_link_alternative_names` (function, line 107) `static inline int rtnl_append_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const ...`
  - `rtnl_get_link_info_full` (function, line 17) `int rtnl_get_link_info_full( sd_netlink **rtnl, int ifindex, char **ret_name, char ***ret_altnames, unsigned short *ret_iftype, unsigned *ret_flags, char **ret_kind, struct hw_addr_data *ret_hw_addr, `
  - `rtnl_resolve_ifname_full` (function, line 84) `int rtnl_resolve_ifname_full( sd_netlink **rtnl, ResolveInterfaceNameFlag flags, const char *name, char **ret_name, char ***ret_altnames);`
  - `rtnl_resolve_interface_or_warn` (function, line 100) `int rtnl_resolve_interface_or_warn(sd_netlink **rtnl, const char *name);`
  - `rtnl_set_link_alternative_names` (function, line 101) `int rtnl_set_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names);`
  - `rtnl_set_link_alternative_names_by_ifname` (function, line 103) `int rtnl_set_link_alternative_names_by_ifname(sd_netlink **rtnl, const char *ifname, char* const *alternative_names);`
  - `rtnl_delete_link_alternative_names` (function, line 104) `int rtnl_delete_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names);`
  - `rtnl_rename_link` (function, line 105) `int rtnl_rename_link(sd_netlink **rtnl, const char *orig_name, const char *new_name);`
  - `rtnl_set_link_name` (function, line 106) `int rtnl_set_link_name(sd_netlink **rtnl, int ifindex, const char *name, char* const* alternative_names);`
  - `rtnl_set_link_properties` (function, line 110) `int rtnl_set_link_properties( sd_netlink **rtnl, int ifindex, const char *alias, const struct hw_addr_data *hw_addr, uint32_t txqueues, uint32_t rxqueues, uint32_t txqueuelen, uint32_t mtu, uint32_t g`
  - `rtnl_log_parse_error` (function, line 122) `int rtnl_log_parse_error(int r);`
  - `rtnl_log_create_error` (function, line 124) `int rtnl_log_create_error(int r);`
  - `sd_netlink_call_async` (function, line 130) `sd_netlink_call_async(nl, ret_slot, message, \ (sd_netlink_message_handler_t) _callback_, \ (sd_netlink_destroy_t) _destroy_, \ userdata, 0, __func__);`
  - `sd_netlink_add_match` (function, line 140) `sd_netlink_add_match(nl, ret_slot, match, \ (sd_netlink_message_handler_t) _callback_, \ (sd_netlink_destroy_t) _destroy_, \ userdata, description);`
  - `sd_genl_add_match` (function, line 150) `sd_genl_add_match(nl, ret_slot, family, group, cmd, \ (sd_netlink_message_handler_t) _callback_, \ (sd_netlink_destroy_t) _destroy_, \ userdata, description);`
  - `netlink_message_append_hw_addr` (function, line 155) `int netlink_message_append_hw_addr(sd_netlink_message *m, unsigned short type, const struct hw_addr_data *data);`
  - `netlink_message_append_in_addr_union` (function, line 157) `int netlink_message_append_in_addr_union(sd_netlink_message *m, unsigned short type, int family, const union in_addr_union *data);`
  - `netlink_message_append_sockaddr_union` (function, line 158) `int netlink_message_append_sockaddr_union(sd_netlink_message *m, unsigned short type, const union sockaddr_union *data);`
  - `netlink_message_read_hw_addr` (function, line 159) `int netlink_message_read_hw_addr(sd_netlink_message *m, unsigned short type, struct hw_addr_data *ret);`
  - `netlink_message_read_in_addr_union` (function, line 161) `int netlink_message_read_in_addr_union(sd_netlink_message *m, unsigned short type, int family, union in_addr_union *ret);`
  - `rtattr_append_attribute_internal` (function, line 162) `void rtattr_append_attribute_internal(struct rtattr *rta, unsigned short type, const void *data, size_t data_length);`
  - `rtattr_append_attribute` (function, line 164) `int rtattr_append_attribute(struct rtattr **rta, unsigned short type, const void *data, size_t data_length);`
  - `netlink_seal_message` (function, line 165) `void netlink_seal_message(sd_netlink *nl, sd_netlink_message *m);`
  - `netlink_get_reply_callback_count` (function, line 167) `size_t netlink_get_reply_callback_count(sd_netlink *nl);`
  - `sd_netlink_sendv` (function, line 171) `int sd_netlink_sendv(sd_netlink *nl, sd_netlink_message **messages, size_t msgcount, uint32_t **ret_serial);`
  - `RTA_FLAGS` (macro, line 8) `#define RTA_FLAGS(rta)`
  - `RTA_TYPE` (macro, line 10) `#define RTA_TYPE(rta)`
  - `netlink_call_async` (macro, line 125) `#define netlink_call_async(nl, ret_slot, message, callback, destroy_callback, userdata)`
  - `netlink_add_match` (macro, line 135) `#define netlink_add_match(nl, ret_slot, match, callback, destroy_callback, userdata, description)`
  - `genl_add_match` (macro, line 145) `#define genl_add_match(nl, ret_slot, family, group, cmd, callback, destroy_callback, userdata, description)`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/bpf-restrict-ifaces.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/network/netdev/batadv.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/veth.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-misc.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/nspawn/nspawn-network.c`, `src/nsresourced/nsresourcework.c`, `src/nss-resolve/nss-resolve.c`, `src/resolve/resolvectl.c`, `src/shared/local-addresses.c`, `src/shared/socket-netlink.c`, `src/test/test-local-addresses.c`, `src/udev/net/link-config.c`, `src/udev/udev-event.c`

## src/libsystemd/sd-netlink/sd-netlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlink_new` (function, line 29) `static int netlink_new(sd_netlink **ret)`
  - `sd_netlink_open_fd` (function, line 74) `int sd_netlink_open_fd(sd_netlink **ret, int fd)`
  - `sd_netlink_open` (function, line 112) `int sd_netlink_open(sd_netlink **ret)`
  - `sd_netlink_increase_rxbuf` (function, line 116) `int sd_netlink_increase_rxbuf(sd_netlink *nl, size_t size)`
  - `netlink_free` (function, line 123) `static sd_netlink *netlink_free(sd_netlink *nl)`
  - `netlink_now` (function, line 156) `static usec_t netlink_now(sd_netlink *nl, clock_t clock)`
  - `timespan_to_timestamp` (function, line 166) `static usec_t timespan_to_timestamp(sd_netlink *nl, usec_t usec)`
  - `netlink_trim_ignored_serials` (function, line 194) `static void netlink_trim_ignored_serials(sd_netlink *nl)`
  - `HASHMAP_FOREACH` (function, line 200) `HASHMAP_FOREACH(s, nl->ignored_serials)`
  - `sd_netlink_ignore_serial` (function, line 212) `int sd_netlink_ignore_serial(sd_netlink *nl, uint32_t serial, uint64_t timeout_usec)`
  - `sd_netlink_send` (function, line 246) `int sd_netlink_send(
                sd_netlink *nl,
                sd_netlink_message *message,...`
  - `dispatch_rqueue` (function, line 270) `static int dispatch_rqueue(sd_netlink *nl, sd_netlink_message **ret)`
  - `process_timeout` (function, line 294) `static int process_timeout(sd_netlink *nl)`
  - `process_reply` (function, line 331) `static int process_reply(sd_netlink *nl, sd_netlink_message *m)`
  - `process_match` (function, line 371) `static int process_match(sd_netlink *nl, sd_netlink_message *m)`
  - `LIST_FOREACH` (function, line 390) `LIST_FOREACH(match_callbacks, c, nl->match_callbacks)`
  - `process_running` (function, line 423) `static int process_running(sd_netlink *nl, sd_netlink_message **ret)`
  - `sd_netlink_process` (function, line 463) `int sd_netlink_process(sd_netlink *nl, sd_netlink_message **ret)`
  - `netlink_poll` (function, line 478) `static int netlink_poll(sd_netlink *nl, bool need_more, usec_t timeout_usec)`
  - `sd_netlink_wait` (function, line 512) `int sd_netlink_wait(sd_netlink *nl, uint64_t timeout_usec)`
  - `timeout_compare` (function, line 527) `static int timeout_compare(const void *a, const void *b)`
  - `netlink_get_reply_callback_count` (function, line 533) `size_t netlink_get_reply_callback_count(sd_netlink *nl)`
  - `sd_netlink_call_async` (function, line 540) `int sd_netlink_call_async(
                sd_netlink *nl,
                sd_netlink_slot **ret_...`
  - `sd_netlink_read` (function, line 605) `int sd_netlink_read(
                sd_netlink *nl,
                uint32_t serial,
           ...`
  - `sd_netlink_call` (function, line 675) `int sd_netlink_call(
                sd_netlink *nl,
                sd_netlink_message *message,...`
  - `sd_netlink_get_events` (function, line 695) `int sd_netlink_get_events(sd_netlink *nl)`
  - `sd_netlink_get_timeout` (function, line 702) `int sd_netlink_get_timeout(sd_netlink *nl, uint64_t *ret)`
  - `io_callback` (function, line 724) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `time_callback` (function, line 735) `static int time_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `prepare_callback` (function, line 746) `static int prepare_callback(sd_event_source *s, void *userdata)`
  - `sd_netlink_attach_event` (function, line 778) `int sd_netlink_attach_event(sd_netlink *nl, sd_event *event, int64_t priority)`
  - `sd_netlink_detach_event` (function, line 830) `int sd_netlink_detach_event(sd_netlink *nl)`
  - `sd_netlink_get_event` (function, line 843) `sd_event* sd_netlink_get_event(sd_netlink *nl)`
  - `netlink_add_match_internal` (function, line 849) `int netlink_add_match_internal(
                sd_netlink *nl,
                sd_netlink_slot *...`
  - `sd_netlink_add_match` (function, line 899) `int sd_netlink_add_match(
                sd_netlink *rtnl,
                sd_netlink_slot **ret...`
  - `sd_netlink_attach_filter` (function, line 969) `int sd_netlink_attach_filter(sd_netlink *nl, size_t len, const struct sock_filter *filter)`
  - `assert_return` (function, line 32) `assert_return(ret, -EINVAL);`
  - `netlink_open_family` (function, line 114) `return netlink_open_family(ret, NETLINK_ROUTE);`
  - `fd_increase_rxbuf` (function, line 120) `return fd_increase_rxbuf(nl->fd, size);`
  - `assert` (function, line 126) `assert(nl);`
  - `hashmap_free` (function, line 128) `hashmap_free(nl->ignored_serials);`
  - `ordered_set_free` (function, line 130) `ordered_set_free(nl->rqueue);`
  - `free` (function, line 134) `free(nl->rbuffer);`
  - `netlink_slot_disconnect` (function, line 138) `netlink_slot_disconnect(s, true);`
  - `prioq_free` (function, line 141) `prioq_free(nl->reply_callbacks_prioq);`
  - `sd_event_source_unref` (function, line 142) `sd_event_source_unref(nl->io_event_source);`
  - `sd_event_unref` (function, line 145) `sd_event_unref(nl->event);`
  - `genl_clear_family` (function, line 148) `genl_clear_family(nl);`
  - `safe_close` (function, line 150) `safe_close(nl->fd);`
  - `mfree` (function, line 152) `return mfree(nl);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 154) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_netlink, sd_netlink, netlink_free);`
  - `now` (function, line 163) `return now(clock);`
  - `usec_add` (function, line 191) `return usec_add(netlink_now(nl, CLOCK_MONOTONIC), usec);`
  - `TAKE_PTR` (function, line 242) `TAKE_PTR(s);`
  - `netlink_seal_message` (function, line 258) `netlink_seal_message(nl, message);`
  - `assert_se` (function, line 313) `assert_se(prioq_pop(nl->reply_callbacks_prioq) == c);`
  - `hashmap_remove` (function, line 315) `hashmap_remove(nl->reply_callbacks, UINT32_TO_PTR(c->serial));`
  - `_cleanup_` (function, line 355) `_cleanup_(sd_netlink_slot_unrefp) sd_netlink_slot *slot = sd_netlink_slot_ref(container_of(c, sd_netlink_slot, reply_callback));`
  - `NETLINK_DONT_DESTROY` (function, line 465) `NETLINK_DONT_DESTROY(nl);`
  - `CMP` (function, line 530) `return CMP(x->timeout, y->timeout);`
  - `hashmap_size` (function, line 537) `return hashmap_size(nl->reply_callbacks);`
  - `sd_netlink_message_unref` (function, line 629) `sd_netlink_message_unref(ordered_set_remove(nl->rqueue, m));`
  - `LIST_PREPEND` (function, line 887) `LIST_PREPEND(match_callbacks, nl->match_callbacks, &slot->match_callback);`
  - `REPLY_CALLBACKS_MAX` (macro, line 28) `#define REPLY_CALLBACKS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/include/uapi/linux/filter.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/test-netlink.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_async_object` (struct, line 235)
  - `TEST` (function, line 30) `TEST(message_newlink_bridge)`
  - `TEST` (function, line 51) `TEST(message_getlink)`
  - `TEST` (function, line 90) `TEST(message_address)`
  - `TEST` (function, line 116) `TEST(message_route)`
  - `link_handler` (function, line 142) `static int link_handler(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 157) `TEST(netlink_event_loop)`
  - `test_async_destroy` (function, line 181) `static void test_async_destroy(void *userdata)`
  - `TEST` (function, line 184) `TEST(netlink_call_async)`
  - `test_async_object_free` (function, line 239) `static struct test_async_object *test_async_object_free(struct test_async_object *t)`
  - `link_handler2` (function, line 249) `static int link_handler2(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `test_async_object_destroy` (function, line 265) `static void test_async_object_destroy(void *userdata)`
  - `TEST` (function, line 274) `TEST(async_destroy_callback)`
  - `pipe_handler` (function, line 329) `static int pipe_handler(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 339) `TEST(pipe)`
  - `TEST` (function, line 364) `TEST(message_container)`
  - `TEST` (function, line 398) `TEST(sd_netlink_add_match)`
  - `TEST` (function, line 414) `TEST(dump_addresses)`
  - `TEST` (function, line 445) `TEST(sd_netlink_message_get_errno)`
  - `TEST` (function, line 455) `TEST(message_array)`
  - `TEST` (function, line 496) `TEST(message_strv)`
  - `genl_ctrl_match_callback` (function, line 529) `static int genl_ctrl_match_callback(sd_netlink *genl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 564) `TEST(genl)`
  - `remove_dummy_interfacep` (function, line 606) `static void remove_dummy_interfacep(int *ifindex)`
  - `TEST` (function, line 619) `TEST(rtnl_set_link_name)`
  - `TEST` (function, line 705) `TEST(sock_diag_unix)`
  - `ASSERT_OK` (function, line 35) `ASSERT_OK(sd_netlink_open(&rtnl));`
  - `ASSERT_EQ` (function, line 48) `ASSERT_EQ(cost, 10U);`
  - `ASSERT_OK_EQ` (function, line 67) `ASSERT_OK_EQ(sd_netlink_call(rtnl, message, 0, &reply), 1);`
  - `ASSERT_NULL` (function, line 139) `ASSERT_NULL(req = sd_netlink_message_unref(req));`
  - `ASSERT_NOT_NULL` (function, line 145) `ASSERT_NOT_NULL(rtnl);`
  - `ASSERT_STREQ` (function, line 148) `ASSERT_STREQ(userdata, "foo");`
  - `log_info` (function, line 153) `log_info("%s: got link info about %s", __func__, data);`
  - `ASSERT_PTR_EQ` (function, line 201) `ASSERT_PTR_EQ(sd_netlink_slot_get_netlink(slot), rtnl);`
  - `ASSERT_OK_ZERO` (function, line 213) `ASSERT_OK_ZERO(sd_netlink_slot_get_destroy_callback(slot, &destroy_callback));`
  - `free` (function, line 242) `free(t->ifname);`
  - `mfree` (function, line 244) `return mfree(t);`
  - `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC` (function, line 246) `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC(struct test_async_object, test_async_object, test_async_object_free);`
  - `test_async_object_unref` (function, line 272) `test_async_object_unref(t);`
  - `log_info_errno` (function, line 336) `log_info_errno(r, "%d left in pipe. got reply: %m", *counter);`
  - `ASSERT_FAIL` (function, line 395) `ASSERT_FAIL(sd_netlink_message_read_u32(m, IFLA_LINKINFO, &u32_data));`
  - `ASSERT_GT` (function, line 438) `ASSERT_GT(ifindex, 0);`
  - `ASSERT_TRUE` (function, line 440) `ASSERT_TRUE(IN_SET(family, AF_INET, AF_INET6));`
  - `ASSERT_ERROR` (function, line 453) `ASSERT_ERROR(sd_netlink_message_get_errno(m), ETIMEDOUT);`
  - `xsprintf` (function, line 467) `xsprintf(name, "hoge%" PRIu32, id);`
  - `message_seal` (function, line 475) `message_seal(m);`
  - `log_debug` (function, line 548) `log_debug("%s: %s (id=%"PRIu16") family is %s.", __func__, name, id, cmd == CTRL_CMD_NEWFAMILY ? "added" : "removed");`
  - `ASSERT_FALSE` (function, line 675) `ASSERT_FALSE(strv_contains(alternative_names, "test-shortname"));`
  - `ASSERT_OK_ERRNO` (function, line 714) `ASSERT_OK_ERRNO(listen(unix_fd, 123));`
  - `DEFINE_TEST_MAIN` (function, line 731) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/missing-network.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/override/net/if.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/fou.h`, `src/include/uapi/linux/genetlink.h`, `src/include/uapi/linux/if_macsec.h`, `src/include/uapi/linux/l2tp.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`
