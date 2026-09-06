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

## src/libsystemd/sd-netlink/netlink-genl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CTRL_GENL_NAME` (macro, line 5)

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
  - `message_get_serial` (function, line 143) `static inline uint32_t message_get_serial(sd_netlink_message *m)`
  - `NETLINK_DEFAULT_TIMEOUT_USEC` (macro, line 10)
  - `NETLINK_RQUEUE_MAX` (macro, line 12)
  - `NETLINK_CONTAINER_DEPTH` (macro, line 14)
  - `NETLINK_DONT_DESTROY` (macro, line 173)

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
  - `DEFINE_RTNL_MESSAGE_SETTER` (macro, line 56)
  - `DEFINE_RTNL_MESSAGE_PREFIXLEN_SETTER` (macro, line 67)
  - `DEFINE_RTNL_MESSAGE_ADDR_SETTER` (macro, line 82)
  - `DEFINE_RTNL_MESSAGE_LINK_SETTER` (macro, line 85)
  - `DEFINE_RTNL_MESSAGE_ROUTE_SETTER` (macro, line 87)
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_SETTER` (macro, line 89)
  - `DEFINE_RTNL_MESSAGE_NEIGH_SETTER` (macro, line 91)
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_SETTER` (macro, line 93)
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_SETTER` (macro, line 95)
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_SETTER` (macro, line 97)
  - `DEFINE_RTNL_MESSAGE_GETTER` (macro, line 99)
  - `DEFINE_RTNL_MESSAGE_ADDR_GETTER` (macro, line 111)
  - `DEFINE_RTNL_MESSAGE_LINK_GETTER` (macro, line 114)
  - `DEFINE_RTNL_MESSAGE_ROUTE_GETTER` (macro, line 116)
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_GETTER` (macro, line 118)
  - `DEFINE_RTNL_MESSAGE_NEIGH_GETTER` (macro, line 120)
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_GETTER` (macro, line 122)
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_GETTER` (macro, line 124)
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_GETTER` (macro, line 126)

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
  - `GET_CONTAINER` (macro, line 17)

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

## src/libsystemd/sd-netlink/netlink-slot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-netlink/netlink-sock-diag.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_sock_diag_socket_open` (function, line 8) `int sd_sock_diag_socket_open(sd_netlink **ret)`
  - `sd_sock_diag_message_new_unix` (function, line 12) `int sd_sock_diag_message_new_unix(
                sd_netlink *sdnl,
                sd_netlink_m...`

## src/libsystemd/sd-netlink/netlink-sock-diag.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/libsystemd/sd-netlink/netlink-types-genl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `genl_get_policy_set_by_name` (function, line 249) `const NLAPolicySet *genl_get_policy_set_by_name(const char *name)`

## src/libsystemd/sd-netlink/netlink-types-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NLAPolicy` (struct, line 7)
  - `NLAPolicySet` (struct, line 16)
  - `NLAPolicySetUnionElement` (struct, line 21)
  - `NLAPolicySetUnion` (struct, line 29)
  - `BUILD_POLICY_WITH_SIZE` (macro, line 34)
  - `BUILD_POLICY` (macro, line 37)
  - `BUILD_POLICY_NESTED_WITH_SIZE` (macro, line 39)
  - `BUILD_POLICY_NESTED` (macro, line 41)
  - `_BUILD_POLICY_NESTED_UNION` (macro, line 43)
  - `BUILD_POLICY_NESTED_UNION_BY_STRING` (macro, line 45)
  - `BUILD_POLICY_NESTED_UNION_BY_FAMILY` (macro, line 47)
  - `_BUILD_POLICY_SET` (macro, line 49)
  - `DEFINE_POLICY_SET` (macro, line 52)
  - `BUILD_UNION_ELEMENT_BY_STRING` (macro, line 54)
  - `BUILD_UNION_ELEMENT_BY_FAMILY` (macro, line 57)
  - `DEFINE_POLICY_SET_UNION` (macro, line 59)

## src/libsystemd/sd-netlink/netlink-types-nfnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nfnl_get_policy` (function, line 186) `const NLAPolicy *nfnl_get_policy(uint16_t nlmsg_type)`

## src/libsystemd/sd-netlink/netlink-types-rtnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rtnl_get_policy` (function, line 1244) `const NLAPolicy *rtnl_get_policy(uint16_t nlmsg_type)`
  - `DEFINE_IPTUN_TYPES` (macro, line 250)

## src/libsystemd/sd-netlink/netlink-types-sdnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sdnl_get_policy` (function, line 30) `const NLAPolicy *sdnl_get_policy(uint16_t nlmsg_type, uint16_t flags)`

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

## src/libsystemd/sd-netlink/netlink-types.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/libsystemd/sd-netlink/netlink-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteVia` (struct, line 13)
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
  - `RTA_FLAGS` (macro, line 8)
  - `RTA_TYPE` (macro, line 10)
  - `netlink_call_async` (macro, line 125)
  - `netlink_add_match` (macro, line 135)
  - `genl_add_match` (macro, line 145)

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
  - `REPLY_CALLBACKS_MAX` (macro, line 28)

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
