# Subsystem: sd-netlink

## src/libsystemd/sd-netlink/netlink-genl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GenericNetlinkFamily` (struct, line 15)
  - `genl_family_free` (function, line 33) `static GenericNetlinkFamily *genl_family_free(GenericNetlinkFamily *f)`
  - `genl_clear_family` (function, line 62) `void genl_clear_family(sd_netlink *nl)`
  - `genl_family_new_unsupported` (function, line 69) `static int genl_family_new_unsupported(
                sd_netlink *nl,
                const cha...`
  - `genl_family_new` (function, line 105) `static int genl_family_new(
                sd_netlink *nl,
                const char *expected_...`
  - `genl_family_get_policy_set` (function, line 221) `static const NLAPolicySet *genl_family_get_policy_set(const GenericNetlinkFamily *family)`
  - `genl_message_new` (function, line 230) `static int genl_message_new(
                sd_netlink *nl,
                const GenericNetlink...`
  - `genl_family_get_by_name_internal` (function, line 263) `static int genl_family_get_by_name_internal(
                sd_netlink *nl,
                cons...`
  - `genl_family_get_by_name` (function, line 299) `static int genl_family_get_by_name(sd_netlink *nl, const char *name, const GenericNetlinkFamily *...`
  - `genl_family_get_by_id` (function, line 330) `static int genl_family_get_by_id(sd_netlink *nl, uint16_t id, const GenericNetlinkFamily **ret)`
  - `genl_get_policy_set_and_header_size` (function, line 351) `int genl_get_policy_set_and_header_size(
                sd_netlink *nl,
                uint16_t...`
  - `sd_genl_message_new` (function, line 381) `int sd_genl_message_new(sd_netlink *nl, const char *family_name, uint8_t cmd, sd_netlink_message ...`
  - `sd_genl_message_get_family_name` (function, line 397) `int sd_genl_message_get_family_name(sd_netlink *nl, sd_netlink_message *m, const char **ret)`
  - `sd_genl_message_get_command` (function, line 419) `int sd_genl_message_get_command(sd_netlink *nl, sd_netlink_message *m, uint8_t *ret)`
  - `genl_family_get_multicast_group_id_by_name` (function, line 449) `static int genl_family_get_multicast_group_id_by_name(const GenericNetlinkFamily *f, const char *...`
  - `sd_genl_add_match` (function, line 464) `int sd_genl_add_match(
                sd_netlink *nl,
                sd_netlink_slot **ret_slot...`
  - `sd_genl_socket_open` (function, line 499) `int sd_genl_socket_open(sd_netlink **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/uapi/linux/genetlink.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-genl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `genl_clear_family` (function, line 8) `void genl_clear_family(sd_netlink *nl);`
  - `CTRL_GENL_NAME` (macro, line 6) `#define CTRL_GENL_NAME`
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
  - `message_get_serial` (function, line 144) `static inline uint32_t message_get_serial(sd_netlink_message *m)`
  - `message_new_empty` (function, line 133) `int message_new_empty(sd_netlink *nl, sd_netlink_message **ret);`
  - `message_new_full` (function, line 134) `int message_new_full( sd_netlink *nl, uint16_t nlmsg_type, uint16_t nlmsg_flags, const NLAPolicySet *policy_set, size_t header_size, sd_netlink_message **ret);`
  - `message_new` (function, line 141) `int message_new(sd_netlink *nl, sd_netlink_message **ret, uint16_t type, uint16_t flags);`
  - `message_new_synthetic_error` (function, line 142) `int message_new_synthetic_error(sd_netlink *nl, int error, uint32_t serial, sd_netlink_message **ret);`
  - `message_seal` (function, line 149) `void message_seal(sd_netlink_message *m);`
  - `netlink_open_family` (function, line 151) `int netlink_open_family(sd_netlink **ret, int family);`
  - `netlink_pid_changed` (function, line 152) `bool netlink_pid_changed(sd_netlink *nl);`
  - `socket_bind` (function, line 154) `int socket_bind(sd_netlink *nl);`
  - `socket_broadcast_group_ref` (function, line 155) `int socket_broadcast_group_ref(sd_netlink *nl, unsigned group);`
  - `socket_broadcast_group_unref` (function, line 156) `int socket_broadcast_group_unref(sd_netlink *nl, unsigned group);`
  - `socket_write_message` (function, line 157) `int socket_write_message(sd_netlink *nl, sd_netlink_message *m);`
  - `socket_read_message` (function, line 158) `int socket_read_message(sd_netlink *nl);`
  - `netlink_add_match_internal` (function, line 160) `int netlink_add_match_internal( sd_netlink *nl, sd_netlink_slot **ret_slot, const uint32_t *groups, size_t n_groups, uint16_t type, uint8_t cmd, sd_netlink_message_handler_t callback, sd_netlink_destr`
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
  - `NETLINK_DEFAULT_TIMEOUT_USEC` (macro, line 11) `#define NETLINK_DEFAULT_TIMEOUT_USEC`
  - `NETLINK_RQUEUE_MAX` (macro, line 13) `#define NETLINK_RQUEUE_MAX`
  - `NETLINK_CONTAINER_DEPTH` (macro, line 15) `#define NETLINK_CONTAINER_DEPTH`
  - `NETLINK_DONT_DESTROY` (macro, line 173) `#define NETLINK_DONT_DESTROY(nl)`
- Depends on: `src/basic/list.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-netlink/netlink-types.h`
- Imported by: `src/core/cgroup.c`, `src/core/unit.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-message-rtnl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-types.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/network/networkd-manager.c`, `src/nspawn/nspawn.c`, `src/resolve/test-resolved-link.c`, `src/shared/firewall-util.c`, `src/test/test-firewall-util.c`, `src/test/test-nft-set.c`

## src/libsystemd/sd-netlink/netlink-message-nfnl.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nfproto_is_valid` (function, line 14) `bool nfproto_is_valid(int nfproto)`
  - `sd_nfnl_message_new` (function, line 25) `int sd_nfnl_message_new(sd_netlink *nfnl, sd_netlink_message **ret, int nfproto, uint16_t subsys,...`
  - `nfnl_message_set_res_id` (function, line 49) `static int nfnl_message_set_res_id(sd_netlink_message *m, uint16_t res_id)`
  - `nfnl_message_get_subsys` (function, line 61) `static int nfnl_message_get_subsys(sd_netlink_message *m, uint16_t *ret)`
  - `nfnl_message_new_batch` (function, line 76) `static int nfnl_message_new_batch(sd_netlink *nfnl, sd_netlink_message **ret, uint16_t subsys, ui...`
  - `sd_nfnl_send_batch` (function, line 96) `int sd_nfnl_send_batch(
                sd_netlink *nfnl,
                sd_netlink_message **me...`
  - `sd_nfnl_call_batch` (function, line 182) `int sd_nfnl_call_batch(
                sd_netlink *nfnl,
                sd_netlink_message **me...`
  - `sd_nfnl_nft_message_new_basechain` (function, line 232) `int sd_nfnl_nft_message_new_basechain(
                sd_netlink *nfnl,
                sd_netli...`
  - `sd_nfnl_nft_message_new_table` (function, line 281) `int sd_nfnl_nft_message_new_table(
                sd_netlink *nfnl,
                sd_netlink_m...`
  - `sd_nfnl_nft_message_new_rule` (function, line 302) `int sd_nfnl_nft_message_new_rule(
                sd_netlink *nfnl,
                sd_netlink_me...`
  - `sd_nfnl_nft_message_new_set` (function, line 328) `int sd_nfnl_nft_message_new_set(
                sd_netlink *nfnl,
                sd_netlink_mes...`
  - `sd_nfnl_nft_message_new_setelems` (function, line 364) `int sd_nfnl_nft_message_new_setelems(
                sd_netlink *nfnl,
                sd_netlin...`
  - `sd_nfnl_nft_message_append_setelem` (function, line 394) `int sd_nfnl_nft_message_append_setelem(
                sd_netlink_message *m,
                ui...`
  - `sd_nfnl_socket_open` (function, line 432) `int sd_nfnl_socket_open(sd_netlink **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/iovec-util.h`, `src/include/uapi/linux/netfilter.h`, `src/include/uapi/linux/netfilter/nf_tables.h`, `src/include/uapi/linux/netfilter/nfnetlink.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-message-rtnl.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rtnl_message_type_is_neigh` (function, line 13) `static bool rtnl_message_type_is_neigh(uint16_t type)`
  - `rtnl_message_type_is_route` (function, line 17) `static bool rtnl_message_type_is_route(uint16_t type)`
  - `rtnl_message_type_is_nexthop` (function, line 21) `static bool rtnl_message_type_is_nexthop(uint16_t type)`
  - `rtnl_message_type_is_link` (function, line 25) `static bool rtnl_message_type_is_link(uint16_t type)`
  - `rtnl_message_type_is_addr` (function, line 31) `static bool rtnl_message_type_is_addr(uint16_t type)`
  - `rtnl_message_type_is_addrlabel` (function, line 35) `static bool rtnl_message_type_is_addrlabel(uint16_t type)`
  - `rtnl_message_type_is_routing_policy_rule` (function, line 39) `static bool rtnl_message_type_is_routing_policy_rule(uint16_t type)`
  - `rtnl_message_type_is_traffic_control` (function, line 43) `static bool rtnl_message_type_is_traffic_control(uint16_t type)`
  - `rtnl_message_type_is_mdb` (function, line 49) `static bool rtnl_message_type_is_mdb(uint16_t type)`
  - `rtnl_message_type_is_nsid` (function, line 53) `static bool rtnl_message_type_is_nsid(uint16_t type)`
  - `DEFINE_RTNL_MESSAGE_SETTER` (function, line 84) `DEFINE_RTNL_MESSAGE_SETTER(addr, struct ifaddrmsg, element, name, value_type)
#define DEFINE_RTNL...`
  - `sd_rtnl_message_link_set_flags` (function, line 143) `int sd_rtnl_message_link_set_flags(sd_netlink_message *m, uint32_t flags, uint32_t change)`
  - `sd_rtnl_message_addrlabel_set_prefixlen` (function, line 190) `int sd_rtnl_message_addrlabel_set_prefixlen(sd_netlink_message *m, uint8_t prefixlen)`
  - `sd_rtnl_message_new_route` (function, line 225) `int sd_rtnl_message_new_route(
                sd_netlink *rtnl,
                sd_netlink_messa...`
  - `sd_rtnl_message_new_nexthop` (function, line 255) `int sd_rtnl_message_new_nexthop(sd_netlink *rtnl, sd_netlink_message **ret,
                     ...`
  - `sd_rtnl_message_new_neigh` (function, line 293) `int sd_rtnl_message_new_neigh(
                sd_netlink *rtnl,
                sd_netlink_messa...`
  - `sd_rtnl_message_new_link` (function, line 327) `int sd_rtnl_message_new_link(sd_netlink *rtnl, sd_netlink_message **ret, uint16_t nlmsg_type, int...`
  - `sd_rtnl_message_new_addr` (function, line 352) `int sd_rtnl_message_new_addr(
                sd_netlink *rtnl,
                sd_netlink_messag...`
  - `sd_rtnl_message_new_addr_update` (function, line 381) `int sd_rtnl_message_new_addr_update(
                sd_netlink *rtnl,
                sd_netlink...`
  - `sd_rtnl_message_get_family` (function, line 397) `int sd_rtnl_message_get_family(sd_netlink_message *m, int *ret)`
  - `sd_rtnl_message_new_addrlabel` (function, line 424) `int sd_rtnl_message_new_addrlabel(
                sd_netlink *rtnl,
                sd_netlink_m...`
  - `sd_rtnl_message_new_routing_policy_rule` (function, line 452) `int sd_rtnl_message_new_routing_policy_rule(
                sd_netlink *rtnl,
                sd...`
  - `sd_rtnl_message_new_traffic_control` (function, line 477) `int sd_rtnl_message_new_traffic_control(
                sd_netlink *rtnl,
                sd_net...`
  - `sd_rtnl_message_new_mdb` (function, line 506) `int sd_rtnl_message_new_mdb(
                sd_netlink *rtnl,
                sd_netlink_message...`
  - `sd_rtnl_message_new_nsid` (function, line 532) `int sd_rtnl_message_new_nsid(
                sd_netlink *rtnl,
                sd_netlink_messag...`
  - `DEFINE_RTNL_MESSAGE_SETTER` (macro, line 57) `#define DEFINE_RTNL_MESSAGE_SETTER(class, header_type, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_PREFIXLEN_SETTER` (macro, line 68) `#define DEFINE_RTNL_MESSAGE_PREFIXLEN_SETTER(class, header_type, family_element, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDR_SETTER` (macro, line 83) `#define DEFINE_RTNL_MESSAGE_ADDR_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_LINK_SETTER` (macro, line 85) `#define DEFINE_RTNL_MESSAGE_LINK_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTE_SETTER` (macro, line 87) `#define DEFINE_RTNL_MESSAGE_ROUTE_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEXTHOP_SETTER` (macro, line 89) `#define DEFINE_RTNL_MESSAGE_NEXTHOP_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_NEIGH_SETTER` (macro, line 91) `#define DEFINE_RTNL_MESSAGE_NEIGH_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDRLABEL_SETTER` (macro, line 93) `#define DEFINE_RTNL_MESSAGE_ADDRLABEL_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_SETTER` (macro, line 95) `#define DEFINE_RTNL_MESSAGE_ROUTING_POLICY_RULE_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_SETTER` (macro, line 97) `#define DEFINE_RTNL_MESSAGE_TRAFFIC_CONTROL_SETTER(element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_GETTER` (macro, line 100) `#define DEFINE_RTNL_MESSAGE_GETTER(class, header_type, element, name, value_type)`
  - `DEFINE_RTNL_MESSAGE_ADDR_GETTER` (macro, line 112) `#define DEFINE_RTNL_MESSAGE_ADDR_GETTER(element, name, value_type)`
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
  - `message_new_empty` (function, line 20) `int message_new_empty(sd_netlink *nl, sd_netlink_message **ret)`
  - `message_new_full` (function, line 43) `int message_new_full(
                sd_netlink *nl,
                uint16_t nlmsg_type,
      ...`
  - `message_new` (function, line 80) `int message_new(sd_netlink *nl, sd_netlink_message **ret, uint16_t nlmsg_type, uint16_t nlmsg_flags)`
  - `message_new_synthetic_error` (function, line 95) `int message_new_synthetic_error(sd_netlink *nl, int error, uint32_t serial, sd_netlink_message **...`
  - `sd_netlink_message_set_request_dump` (function, line 114) `int sd_netlink_message_set_request_dump(sd_netlink_message *m, int dump)`
  - `sd_netlink_message_unref` (function, line 130) `sd_netlink_message* sd_netlink_message_unref(sd_netlink_message *m)`
  - `sd_netlink_message_get_type` (function, line 147) `int sd_netlink_message_get_type(sd_netlink_message *m, uint16_t *ret)`
  - `sd_netlink_message_set_flags` (function, line 156) `int sd_netlink_message_set_flags(sd_netlink_message *m, uint16_t flags)`
  - `sd_netlink_message_is_broadcast` (function, line 165) `int sd_netlink_message_is_broadcast(sd_netlink_message *m)`
  - `add_rtattr` (function, line 172) `static int add_rtattr(sd_netlink_message *m, uint16_t attr_type, const void *data, size_t data_le...`
  - `message_attribute_has_type` (function, line 214) `static int message_attribute_has_type(sd_netlink_message *m, size_t *ret_size, uint16_t attr_type...`
  - `sd_netlink_message_append_string` (function, line 231) `int sd_netlink_message_append_string(sd_netlink_message *m, uint16_t attr_type, const char *data)`
  - `sd_netlink_message_append_strv` (function, line 257) `int sd_netlink_message_append_strv(sd_netlink_message *m, uint16_t attr_type, const char* const *...`
  - `STRV_FOREACH` (function, line 269) `STRV_FOREACH(p, data)`
  - `sd_netlink_message_append_flag` (function, line 285) `int sd_netlink_message_append_flag(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_append_u8` (function, line 303) `int sd_netlink_message_append_u8(sd_netlink_message *m, uint16_t attr_type, uint8_t data)`
  - `sd_netlink_message_append_u16` (function, line 320) `int sd_netlink_message_append_u16(sd_netlink_message *m, uint16_t attr_type, uint16_t data)`
  - `sd_netlink_message_append_u32` (function, line 337) `int sd_netlink_message_append_u32(sd_netlink_message *m, uint16_t attr_type, uint32_t data)`
  - `sd_netlink_message_append_u64` (function, line 354) `int sd_netlink_message_append_u64(sd_netlink_message *m, uint16_t attr_type, uint64_t data)`
  - `sd_netlink_message_append_s8` (function, line 371) `int sd_netlink_message_append_s8(sd_netlink_message *m, uint16_t attr_type, int8_t data)`
  - `sd_netlink_message_append_s16` (function, line 388) `int sd_netlink_message_append_s16(sd_netlink_message *m, uint16_t attr_type, int16_t data)`
  - `sd_netlink_message_append_s32` (function, line 405) `int sd_netlink_message_append_s32(sd_netlink_message *m, uint16_t attr_type, int32_t data)`
  - `sd_netlink_message_append_s64` (function, line 422) `int sd_netlink_message_append_s64(sd_netlink_message *m, uint16_t attr_type, int64_t data)`
  - `sd_netlink_message_append_data` (function, line 439) `int sd_netlink_message_append_data(sd_netlink_message *m, uint16_t attr_type, const void *data, s...`
  - `sd_netlink_message_append_container_data` (function, line 452) `int sd_netlink_message_append_container_data(
                sd_netlink_message *m,
            ...`
  - `netlink_message_append_in_addr_union` (function, line 475) `int netlink_message_append_in_addr_union(sd_netlink_message *m, uint16_t attr_type, int family, c...`
  - `sd_netlink_message_append_in_addr` (function, line 494) `int sd_netlink_message_append_in_addr(sd_netlink_message *m, uint16_t attr_type, const struct in_...`
  - `sd_netlink_message_append_in6_addr` (function, line 498) `int sd_netlink_message_append_in6_addr(sd_netlink_message *m, uint16_t attr_type, const struct in...`
  - `netlink_message_append_sockaddr_union` (function, line 502) `int netlink_message_append_sockaddr_union(sd_netlink_message *m, uint16_t attr_type, const union ...`
  - `sd_netlink_message_append_sockaddr_in` (function, line 521) `int sd_netlink_message_append_sockaddr_in(sd_netlink_message *m, uint16_t attr_type, const struct...`
  - `sd_netlink_message_append_sockaddr_in6` (function, line 525) `int sd_netlink_message_append_sockaddr_in6(sd_netlink_message *m, uint16_t attr_type, const struc...`
  - `sd_netlink_message_append_ether_addr` (function, line 529) `int sd_netlink_message_append_ether_addr(sd_netlink_message *m, uint16_t attr_type, const struct ...`
  - `netlink_message_append_hw_addr` (function, line 547) `int netlink_message_append_hw_addr(sd_netlink_message *m, uint16_t attr_type, const struct hw_add...`
  - `sd_netlink_message_append_cache_info` (function, line 566) `int sd_netlink_message_append_cache_info(sd_netlink_message *m, uint16_t attr_type, const struct ...`
  - `sd_netlink_message_open_container` (function, line 584) `int sd_netlink_message_open_container(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_open_container_union` (function, line 633) `int sd_netlink_message_open_container_union(sd_netlink_message *m, uint16_t attr_type, const char...`
  - `sd_netlink_message_close_container` (function, line 672) `int sd_netlink_message_close_container(sd_netlink_message *m)`
  - `sd_netlink_message_open_array` (function, line 684) `int sd_netlink_message_open_array(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_cancel_array` (function, line 702) `int sd_netlink_message_cancel_array(sd_netlink_message *m)`
  - `netlink_message_read_internal` (function, line 722) `static int netlink_message_read_internal(
                sd_netlink_message *m,
                ...`
  - `netlink_message_read_impl` (function, line 758) `static int netlink_message_read_impl(
                sd_netlink_message *m,
                uint...`
  - `sd_netlink_message_read` (function, line 798) `int sd_netlink_message_read(sd_netlink_message *m, uint16_t attr_type, size_t size, void *ret)`
  - `sd_netlink_message_read_data` (function, line 807) `int sd_netlink_message_read_data(sd_netlink_message *m, uint16_t attr_type, size_t *ret_size, voi...`
  - `sd_netlink_message_read_string_strdup` (function, line 833) `int sd_netlink_message_read_string_strdup(sd_netlink_message *m, uint16_t attr_type, char **ret)`
  - `sd_netlink_message_read_string` (function, line 846) `int sd_netlink_message_read_string(sd_netlink_message *m, uint16_t attr_type, const char **ret)`
  - `sd_netlink_message_read_u8` (function, line 869) `int sd_netlink_message_read_u8(sd_netlink_message *m, uint16_t attr_type, uint8_t *ret)`
  - `sd_netlink_message_read_u16` (function, line 878) `int sd_netlink_message_read_u16(sd_netlink_message *m, uint16_t attr_type, uint16_t *ret)`
  - `sd_netlink_message_read_u32` (function, line 898) `int sd_netlink_message_read_u32(sd_netlink_message *m, uint16_t attr_type, uint32_t *ret)`
  - `sd_netlink_message_read_u64` (function, line 918) `int sd_netlink_message_read_u64(sd_netlink_message *m, uint16_t attr_type, uint64_t *ret)`
  - `sd_netlink_message_read_ether_addr` (function, line 938) `int sd_netlink_message_read_ether_addr(sd_netlink_message *m, uint16_t attr_type, struct ether_ad...`
  - `netlink_message_read_hw_addr` (function, line 947) `int netlink_message_read_hw_addr(sd_netlink_message *m, uint16_t attr_type, struct hw_addr_data *...`
  - `sd_netlink_message_read_cache_info` (function, line 965) `int sd_netlink_message_read_cache_info(sd_netlink_message *m, uint16_t attr_type, struct ifa_cach...`
  - `netlink_message_read_in_addr_union` (function, line 974) `int netlink_message_read_in_addr_union(sd_netlink_message *m, uint16_t attr_type, int family, uni...`
  - `sd_netlink_message_read_in_addr` (function, line 993) `int sd_netlink_message_read_in_addr(sd_netlink_message *m, uint16_t attr_type, struct in_addr *ret)`
  - `sd_netlink_message_read_in6_addr` (function, line 1002) `int sd_netlink_message_read_in6_addr(sd_netlink_message *m, uint16_t attr_type, struct in6_addr *...`
  - `sd_netlink_message_has_flag` (function, line 1011) `int sd_netlink_message_has_flag(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_read_strv` (function, line 1032) `int sd_netlink_message_read_strv(sd_netlink_message *m, uint16_t container_type, uint16_t attr_ty...`
  - `netlink_container_parse` (function, line 1093) `static int netlink_container_parse(
                sd_netlink_message *m,
                struct...`
  - `sd_netlink_message_enter_container` (function, line 1129) `int sd_netlink_message_enter_container(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_enter_array` (function, line 1216) `int sd_netlink_message_enter_array(sd_netlink_message *m, uint16_t attr_type)`
  - `sd_netlink_message_exit_container` (function, line 1245) `int sd_netlink_message_exit_container(sd_netlink_message *m)`
  - `sd_netlink_message_get_max_attribute` (function, line 1259) `int sd_netlink_message_get_max_attribute(sd_netlink_message *m, uint16_t *ret)`
  - `sd_netlink_message_is_error` (function, line 1268) `int sd_netlink_message_is_error(sd_netlink_message *m)`
  - `sd_netlink_message_get_errno` (function, line 1275) `int sd_netlink_message_get_errno(sd_netlink_message *m)`
  - `netlink_message_parse_error` (function, line 1289) `static int netlink_message_parse_error(sd_netlink_message *m)`
  - `sd_netlink_message_rewind` (function, line 1310) `int sd_netlink_message_rewind(sd_netlink_message *m, sd_netlink *nl)`
  - `message_seal` (function, line 1349) `void message_seal(sd_netlink_message *m)`
  - `sd_netlink_message_next` (function, line 1355) `sd_netlink_message* sd_netlink_message_next(sd_netlink_message *m)`
  - `GET_CONTAINER` (macro, line 18) `#define GET_CONTAINER(m, i)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/netinet/in.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-slot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlink_slot_allocate` (function, line 12) `int netlink_slot_allocate(
                sd_netlink *nl,
                bool floating,
       ...`
  - `netlink_slot_disconnect` (function, line 52) `void netlink_slot_disconnect(sd_netlink_slot *slot, bool unref)`
  - `netlink_slot_free` (function, line 94) `static sd_netlink_slot* netlink_slot_free(sd_netlink_slot *slot)`
  - `sd_netlink_slot_get_netlink` (function, line 108) `sd_netlink* sd_netlink_slot_get_netlink(sd_netlink_slot *slot)`
  - `sd_netlink_slot_get_userdata` (function, line 114) `void* sd_netlink_slot_get_userdata(sd_netlink_slot *slot)`
  - `sd_netlink_slot_set_userdata` (function, line 120) `void* sd_netlink_slot_set_userdata(sd_netlink_slot *slot, void *userdata)`
  - `sd_netlink_slot_get_destroy_callback` (function, line 131) `int sd_netlink_slot_get_destroy_callback(sd_netlink_slot *slot, sd_netlink_destroy_t *ret)`
  - `sd_netlink_slot_set_destroy_callback` (function, line 140) `int sd_netlink_slot_set_destroy_callback(sd_netlink_slot *slot, sd_netlink_destroy_t callback)`
  - `sd_netlink_slot_get_floating` (function, line 147) `int sd_netlink_slot_get_floating(sd_netlink_slot *slot)`
  - `sd_netlink_slot_set_floating` (function, line 153) `int sd_netlink_slot_set_floating(sd_netlink_slot *slot, int b)`
  - `sd_netlink_slot_get_description` (function, line 175) `int sd_netlink_slot_get_description(sd_netlink_slot *slot, const char **ret)`
  - `sd_netlink_slot_set_description` (function, line 184) `int sd_netlink_slot_set_description(sd_netlink_slot *slot, const char *description)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/prioq.h`, `src/basic/string-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-slot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `netlink_slot_allocate` (function, line 7) `int netlink_slot_allocate( sd_netlink *nl, bool floating, NetlinkSlotType type, size_t extra, void *userdata, const char *description, sd_netlink_slot **ret);`
  - `netlink_slot_disconnect` (function, line 15) `void netlink_slot_disconnect(sd_netlink_slot *slot, bool unref);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-netlink/netlink-internal.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/sd-netlink.c`

## src/libsystemd/sd-netlink/netlink-sock-diag.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_sock_diag_socket_open` (function, line 9) `int sd_sock_diag_socket_open(sd_netlink **ret)`
  - `sd_sock_diag_message_new_unix` (function, line 13) `int sd_sock_diag_message_new_unix(
                sd_netlink *sdnl,
                sd_netlink_m...`
- Depends on: `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.h`

## src/libsystemd/sd-netlink/netlink-sock-diag.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_sock_diag_socket_open` (function, line 8) `int sd_sock_diag_socket_open(sd_netlink **ret);`
  - `sd_sock_diag_message_new_unix` (function, line 9) `int sd_sock_diag_message_new_unix(sd_netlink *sdnl, sd_netlink_message **ret, ino_t inode, uint64_t cookie, uint32_t show);`
- Depends on: `src/systemd/sd-netlink.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-sock-diag.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/shared/socket-netlink.c`

## src/libsystemd/sd-netlink/netlink-socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `broadcast_groups_get` (function, line 15) `static int broadcast_groups_get(sd_netlink *nl)`
  - `socket_bind` (function, line 40) `int socket_bind(sd_netlink *nl)`
  - `broadcast_group_get_ref` (function, line 60) `static unsigned broadcast_group_get_ref(sd_netlink *nl, unsigned group)`
  - `broadcast_group_set_ref` (function, line 66) `static int broadcast_group_set_ref(sd_netlink *nl, unsigned group, unsigned n_ref)`
  - `broadcast_group_join` (function, line 72) `static int broadcast_group_join(sd_netlink *nl, unsigned group)`
  - `socket_broadcast_group_ref` (function, line 81) `int socket_broadcast_group_ref(sd_netlink *nl, unsigned group)`
  - `socket_broadcast_group_unref` (function, line 102) `int socket_broadcast_group_unref(sd_netlink *nl, unsigned group)`
  - `socket_write_message` (function, line 127) `int socket_write_message(sd_netlink *nl, sd_netlink_message *m)`
  - `socket_recv_message` (function, line 144) `static int socket_recv_message(int fd, void *buf, size_t buf_size, uint32_t *ret_mcast_group, boo...`
  - `netlink_queue_received_message` (function, line 218) `static int netlink_queue_received_message(sd_netlink *nl, sd_netlink_message *m)`
  - `netlink_queue_partially_received_message` (function, line 276) `static int netlink_queue_partially_received_message(sd_netlink *nl, sd_netlink_message *m)`
  - `parse_message_one` (function, line 297) `static int parse_message_one(sd_netlink *nl, uint32_t group, const struct nlmsghdr *hdr, sd_netli...`
  - `socket_read_message` (function, line 356) `int socket_read_message(sd_netlink *nl)`
  - `recvmsg_safe` (function, line 183) `* recvmsg_safe() returns in case the payload or cdata is truncated. Given we just * want to drop the message we also don't care if its payload or cdata was * truncated. */ n = recvmsg_safe(fd, &msg, 0`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/socket-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-types-genl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `genl_get_policy_set_by_name` (function, line 250) `const NLAPolicySet *genl_get_policy_set_by_name(const char *name)`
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
  - `BUILD_POLICY_WITH_SIZE` (macro, line 35) `#define BUILD_POLICY_WITH_SIZE(t, n)`
  - `BUILD_POLICY` (macro, line 37) `#define BUILD_POLICY(t)`
  - `BUILD_POLICY_NESTED_WITH_SIZE` (macro, line 39) `#define BUILD_POLICY_NESTED_WITH_SIZE(name, n)`
  - `BUILD_POLICY_NESTED` (macro, line 41) `#define BUILD_POLICY_NESTED(name)`
  - `_BUILD_POLICY_NESTED_UNION` (macro, line 43) `#define _BUILD_POLICY_NESTED_UNION(name, by)`
  - `BUILD_POLICY_NESTED_UNION_BY_STRING` (macro, line 45) `#define BUILD_POLICY_NESTED_UNION_BY_STRING(name)`
  - `BUILD_POLICY_NESTED_UNION_BY_FAMILY` (macro, line 47) `#define BUILD_POLICY_NESTED_UNION_BY_FAMILY(name)`
  - `_BUILD_POLICY_SET` (macro, line 50) `#define _BUILD_POLICY_SET(name)`
  - `DEFINE_POLICY_SET` (macro, line 52) `#define DEFINE_POLICY_SET(name)`
  - `BUILD_UNION_ELEMENT_BY_STRING` (macro, line 55) `# define BUILD_UNION_ELEMENT_BY_STRING(s, name)`
  - `BUILD_UNION_ELEMENT_BY_FAMILY` (macro, line 57) `# define BUILD_UNION_ELEMENT_BY_FAMILY(f, name)`
  - `DEFINE_POLICY_SET_UNION` (macro, line 60) `#define DEFINE_POLICY_SET_UNION(name, attr)`
- Depends on: `src/libsystemd/sd-netlink/netlink-types.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-types-genl.c`, `src/libsystemd/sd-netlink/netlink-types-nfnl.c`, `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/libsystemd/sd-netlink/netlink-types-sdnl.c`, `src/libsystemd/sd-netlink/netlink-types.c`

## src/libsystemd/sd-netlink/netlink-types-nfnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nfnl_get_policy` (function, line 187) `const NLAPolicy *nfnl_get_policy(uint16_t nlmsg_type)`
- Depends on: `src/include/uapi/linux/if.h`, `src/include/uapi/linux/netfilter/nf_tables.h`, `src/include/uapi/linux/netfilter/nfnetlink.h`, `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types-rtnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rtnl_get_policy` (function, line 1245) `const NLAPolicy *rtnl_get_policy(uint16_t nlmsg_type)`
  - `DEFINE_IPTUN_TYPES` (macro, line 250) `#define DEFINE_IPTUN_TYPES(name, flags_type)`
- Depends on: `src/basic/missing-network.h`, `src/include/override/netinet/in.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/batman_adv.h`, `src/include/uapi/linux/can/netlink.h`, `src/include/uapi/linux/can/vxcan.h`, `src/include/uapi/linux/cfm_bridge.h`, `src/include/uapi/linux/fib_rules.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_addr.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/include/uapi/linux/if_bridge.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/if_tunnel.h`, `src/include/uapi/linux/net_namespace.h`, `src/include/uapi/linux/nexthop.h`, `src/include/uapi/linux/pkt_sched.h`, `src/include/uapi/linux/rtnetlink.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`

## src/libsystemd/sd-netlink/netlink-types-sdnl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sdnl_get_policy` (function, line 31) `const NLAPolicy *sdnl_get_policy(uint16_t nlmsg_type, uint16_t flags)`
- Depends on: `src/include/uapi/linux/netlink.h`, `src/libsystemd/sd-netlink/netlink-types-internal.h`, `src/libsystemd/sd-netlink/netlink-types.h`

## src/libsystemd/sd-netlink/netlink-types.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `policy_get_type` (function, line 29) `NLAType policy_get_type(const NLAPolicy *policy)`
  - `policy_get_size` (function, line 33) `size_t policy_get_size(const NLAPolicy *policy)`
  - `policy_get_policy_set` (function, line 37) `const NLAPolicySet *policy_get_policy_set(const NLAPolicy *policy)`
  - `policy_get_policy_set_union` (function, line 44) `const NLAPolicySetUnion *policy_get_policy_set_union(const NLAPolicy *policy)`
  - `netlink_get_policy_set_and_header_size` (function, line 51) `int netlink_get_policy_set_and_header_size(
                sd_netlink *nl,
                uint1...`
  - `policy_set_get_policy` (function, line 93) `const NLAPolicy *policy_set_get_policy(const NLAPolicySet *policy_set, uint16_t attr_type)`
  - `policy_set_get_policy_set` (function, line 110) `const NLAPolicySet *policy_set_get_policy_set(const NLAPolicySet *policy_set, uint16_t attr_type)`
  - `policy_set_get_policy_set_union` (function, line 120) `const NLAPolicySetUnion *policy_set_get_policy_set_union(const NLAPolicySet *policy_set, uint16_t...`
  - `policy_set_union_get_match_attribute` (function, line 130) `uint16_t policy_set_union_get_match_attribute(const NLAPolicySetUnion *policy_set_union)`
  - `policy_set_union_get_policy_set_by_string` (function, line 136) `const NLAPolicySet *policy_set_union_get_policy_set_by_string(const NLAPolicySetUnion *policy_set...`
  - `policy_set_union_get_policy_set_by_family` (function, line 148) `const NLAPolicySet *policy_set_union_get_policy_set_by_family(const NLAPolicySetUnion *policy_set...`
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
  - `rtnl_get_policy` (function, line 36) `const NLAPolicy *rtnl_get_policy(uint16_t nlmsg_type);`
  - `nfnl_get_policy` (function, line 37) `const NLAPolicy *nfnl_get_policy(uint16_t nlmsg_type);`
  - `sdnl_get_policy` (function, line 38) `const NLAPolicy *sdnl_get_policy(uint16_t nlmsg_type, uint16_t nlmsg_flags);`
  - `genl_get_policy_set_by_name` (function, line 39) `const NLAPolicySet *genl_get_policy_set_by_name(const char *name);`
  - `genl_get_policy_set_and_header_size` (function, line 40) `int genl_get_policy_set_and_header_size( sd_netlink *nl, uint16_t id, const NLAPolicySet **ret_policy_set, size_t *ret_header_size);`
  - `policy_get_size` (function, line 47) `size_t policy_get_size(const NLAPolicy *policy);`
  - `policy_get_policy_set` (function, line 48) `const NLAPolicySet *policy_get_policy_set(const NLAPolicy *policy);`
  - `policy_get_policy_set_union` (function, line 49) `const NLAPolicySetUnion *policy_get_policy_set_union(const NLAPolicy *policy);`
  - `netlink_get_policy_set_and_header_size` (function, line 51) `int netlink_get_policy_set_and_header_size( sd_netlink *nl, uint16_t type, uint16_t flags, const NLAPolicySet **ret_policy_set, size_t *ret_header_size);`
  - `policy_set_get_policy` (function, line 58) `const NLAPolicy *policy_set_get_policy(const NLAPolicySet *policy_set, uint16_t attr_type);`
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
  - `parse_newlink_message` (function, line 19) `static int parse_newlink_message(
                  sd_netlink_message *message,
                ...`
  - `rtnl_resolve_ifname_full` (function, line 60) `int rtnl_resolve_ifname_full(
                  sd_netlink **rtnl,
                  ResolveInter...`
  - `rtnl_resolve_interface_or_warn` (function, line 138) `int rtnl_resolve_interface_or_warn(sd_netlink **rtnl, const char *name)`
  - `set_link_name` (function, line 149) `static int set_link_name(sd_netlink *rtnl, int ifindex, const char *name)`
  - `rtnl_rename_link` (function, line 170) `int rtnl_rename_link(sd_netlink **rtnl, const char *orig_name, const char *new_name)`
  - `rtnl_set_link_name` (function, line 201) `int rtnl_set_link_name(sd_netlink **rtnl, int ifindex, const char *name, char* const *alternative...`
  - `STRV_FOREACH` (function, line 240) `STRV_FOREACH(a, alternative_names)`
  - `rtnl_set_link_properties` (function, line 285) `int rtnl_set_link_properties(
                sd_netlink **rtnl,
                int ifindex,
   ...`
  - `rtnl_update_link_alternative_names` (function, line 380) `static int rtnl_update_link_alternative_names(
                sd_netlink **rtnl,
               ...`
  - `rtnl_set_link_alternative_names` (function, line 427) `int rtnl_set_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names)`
  - `rtnl_delete_link_alternative_names` (function, line 431) `int rtnl_delete_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_n...`
  - `rtnl_set_link_alternative_names_by_ifname` (function, line 435) `int rtnl_set_link_alternative_names_by_ifname(
                sd_netlink **rtnl,
               ...`
  - `rtnl_get_link_info_full` (function, line 485) `int rtnl_get_link_info_full(
                sd_netlink **rtnl,
                int ifindex,
    ...`
  - `rtnl_log_parse_error` (function, line 585) `int rtnl_log_parse_error(int r)`
  - `rtnl_log_create_error` (function, line 589) `int rtnl_log_create_error(int r)`
  - `rtattr_append_attribute_internal` (function, line 593) `void rtattr_append_attribute_internal(struct rtattr *rta, unsigned short type, const void *data, ...`
  - `rtattr_append_attribute` (function, line 619) `int rtattr_append_attribute(struct rtattr **rta, unsigned short type, const void *data, size_t da...`
  - `netlink_pid_changed` (function, line 650) `bool netlink_pid_changed(sd_netlink *nl)`
  - `socket_open` (function, line 656) `static int socket_open(int family)`
  - `netlink_open_family` (function, line 666) `int netlink_open_family(sd_netlink **ret, int family)`
  - `serial_used` (function, line 682) `static bool serial_used(sd_netlink *nl, uint32_t serial)`
  - `netlink_seal_message` (function, line 691) `void netlink_seal_message(sd_netlink *nl, sd_netlink_message *m)`
  - `socket_writev_message` (function, line 713) `static int socket_writev_message(sd_netlink *nl, sd_netlink_message **m, size_t msgcount)`
  - `sd_netlink_sendv` (function, line 739) `int sd_netlink_sendv(
                sd_netlink *nl,
                sd_netlink_message **messag...`
  - `fork` (function, line 652) `* keeping it around over a fork(). Let's complain. */ return ASSERT_PTR(nl)->original_pid != getpid_cached();`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/netlink-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RouteVia` (struct, line 13)
  - `ResolveInterfaceNameFlag` (enum, line 78)
  - `family` (type_alias, line 13) `typedef struct RouteVia { uint16_t family;`
  - `rtnl_get_ifname_full` (function, line 29) `static inline int rtnl_get_ifname_full(sd_netlink **rtnl, int ifindex, char **ret_name, char ***r...`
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
  - `rtnl_get_link_info_full` (function, line 18) `int rtnl_get_link_info_full( sd_netlink **rtnl, int ifindex, char **ret_name, char ***ret_altnames, unsigned short *ret_iftype, unsigned *ret_flags, char **ret_kind, struct hw_addr_data *ret_hw_addr, `
  - `rtnl_resolve_ifname_full` (function, line 85) `int rtnl_resolve_ifname_full( sd_netlink **rtnl, ResolveInterfaceNameFlag flags, const char *name, char **ret_name, char ***ret_altnames);`
  - `rtnl_resolve_interface_or_warn` (function, line 100) `int rtnl_resolve_interface_or_warn(sd_netlink **rtnl, const char *name);`
  - `rtnl_set_link_alternative_names` (function, line 102) `int rtnl_set_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names);`
  - `rtnl_set_link_alternative_names_by_ifname` (function, line 103) `int rtnl_set_link_alternative_names_by_ifname(sd_netlink **rtnl, const char *ifname, char* const *alternative_names);`
  - `rtnl_delete_link_alternative_names` (function, line 104) `int rtnl_delete_link_alternative_names(sd_netlink **rtnl, int ifindex, char* const *alternative_names);`
  - `rtnl_rename_link` (function, line 105) `int rtnl_rename_link(sd_netlink **rtnl, const char *orig_name, const char *new_name);`
  - `rtnl_set_link_name` (function, line 106) `int rtnl_set_link_name(sd_netlink **rtnl, int ifindex, const char *name, char* const* alternative_names);`
  - `rtnl_set_link_properties` (function, line 111) `int rtnl_set_link_properties( sd_netlink **rtnl, int ifindex, const char *alias, const struct hw_addr_data *hw_addr, uint32_t txqueues, uint32_t rxqueues, uint32_t txqueuelen, uint32_t mtu, uint32_t g`
  - `rtnl_log_parse_error` (function, line 123) `int rtnl_log_parse_error(int r);`
  - `rtnl_log_create_error` (function, line 124) `int rtnl_log_create_error(int r);`
  - `netlink_message_append_hw_addr` (function, line 156) `int netlink_message_append_hw_addr(sd_netlink_message *m, unsigned short type, const struct hw_addr_data *data);`
  - `netlink_message_append_in_addr_union` (function, line 157) `int netlink_message_append_in_addr_union(sd_netlink_message *m, unsigned short type, int family, const union in_addr_union *data);`
  - `netlink_message_append_sockaddr_union` (function, line 158) `int netlink_message_append_sockaddr_union(sd_netlink_message *m, unsigned short type, const union sockaddr_union *data);`
  - `netlink_message_read_hw_addr` (function, line 160) `int netlink_message_read_hw_addr(sd_netlink_message *m, unsigned short type, struct hw_addr_data *ret);`
  - `netlink_message_read_in_addr_union` (function, line 161) `int netlink_message_read_in_addr_union(sd_netlink_message *m, unsigned short type, int family, union in_addr_union *ret);`
  - `rtattr_append_attribute_internal` (function, line 163) `void rtattr_append_attribute_internal(struct rtattr *rta, unsigned short type, const void *data, size_t data_length);`
  - `rtattr_append_attribute` (function, line 164) `int rtattr_append_attribute(struct rtattr **rta, unsigned short type, const void *data, size_t data_length);`
  - `netlink_seal_message` (function, line 166) `void netlink_seal_message(sd_netlink *nl, sd_netlink_message *m);`
  - `netlink_get_reply_callback_count` (function, line 168) `size_t netlink_get_reply_callback_count(sd_netlink *nl);`
  - `sd_netlink_sendv` (function, line 171) `int sd_netlink_sendv(sd_netlink *nl, sd_netlink_message **messages, size_t msgcount, uint32_t **ret_serial);`
  - `RTA_FLAGS` (macro, line 9) `#define RTA_FLAGS(rta)`
  - `RTA_TYPE` (macro, line 10) `#define RTA_TYPE(rta)`
  - `netlink_call_async` (macro, line 126) `#define netlink_call_async(nl, ret_slot, message, callback, destroy_callback, userdata)`
  - `netlink_add_match` (macro, line 136) `#define netlink_add_match(nl, ret_slot, match, callback, destroy_callback, userdata, description)`
  - `genl_add_match` (macro, line 146) `#define genl_add_match(nl, ret_slot, family, group, cmd, callback, destroy_callback, userdata, description)`
- Depends on: `src/basic/in-addr-util.h`, `src/include/uapi/linux/rtnetlink.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/bpf-restrict-ifaces.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/network/netdev/batadv.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/veth.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-misc.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/nspawn/nspawn-network.c`, `src/nsresourced/nsresourcework.c`, `src/nss-resolve/nss-resolve.c`, `src/resolve/resolvectl.c`, `src/shared/local-addresses.c`, `src/shared/socket-netlink.c`, `src/test/test-local-addresses.c`, `src/udev/net/link-config.c`, `src/udev/udev-event.c`

## src/libsystemd/sd-netlink/sd-netlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `netlink_new` (function, line 30) `static int netlink_new(sd_netlink **ret)`
  - `sd_netlink_open_fd` (function, line 75) `int sd_netlink_open_fd(sd_netlink **ret, int fd)`
  - `sd_netlink_open` (function, line 113) `int sd_netlink_open(sd_netlink **ret)`
  - `sd_netlink_increase_rxbuf` (function, line 117) `int sd_netlink_increase_rxbuf(sd_netlink *nl, size_t size)`
  - `netlink_free` (function, line 124) `static sd_netlink *netlink_free(sd_netlink *nl)`
  - `netlink_now` (function, line 157) `static usec_t netlink_now(sd_netlink *nl, clock_t clock)`
  - `timespan_to_timestamp` (function, line 167) `static usec_t timespan_to_timestamp(sd_netlink *nl, usec_t usec)`
  - `netlink_trim_ignored_serials` (function, line 195) `static void netlink_trim_ignored_serials(sd_netlink *nl)`
  - `HASHMAP_FOREACH` (function, line 201) `HASHMAP_FOREACH(s, nl->ignored_serials)`
  - `sd_netlink_ignore_serial` (function, line 213) `int sd_netlink_ignore_serial(sd_netlink *nl, uint32_t serial, uint64_t timeout_usec)`
  - `sd_netlink_send` (function, line 247) `int sd_netlink_send(
                sd_netlink *nl,
                sd_netlink_message *message,...`
  - `dispatch_rqueue` (function, line 271) `static int dispatch_rqueue(sd_netlink *nl, sd_netlink_message **ret)`
  - `process_timeout` (function, line 295) `static int process_timeout(sd_netlink *nl)`
  - `process_reply` (function, line 332) `static int process_reply(sd_netlink *nl, sd_netlink_message *m)`
  - `process_match` (function, line 372) `static int process_match(sd_netlink *nl, sd_netlink_message *m)`
  - `LIST_FOREACH` (function, line 391) `LIST_FOREACH(match_callbacks, c, nl->match_callbacks)`
  - `process_running` (function, line 424) `static int process_running(sd_netlink *nl, sd_netlink_message **ret)`
  - `sd_netlink_process` (function, line 464) `int sd_netlink_process(sd_netlink *nl, sd_netlink_message **ret)`
  - `netlink_poll` (function, line 479) `static int netlink_poll(sd_netlink *nl, bool need_more, usec_t timeout_usec)`
  - `sd_netlink_wait` (function, line 513) `int sd_netlink_wait(sd_netlink *nl, uint64_t timeout_usec)`
  - `timeout_compare` (function, line 528) `static int timeout_compare(const void *a, const void *b)`
  - `netlink_get_reply_callback_count` (function, line 534) `size_t netlink_get_reply_callback_count(sd_netlink *nl)`
  - `sd_netlink_call_async` (function, line 541) `int sd_netlink_call_async(
                sd_netlink *nl,
                sd_netlink_slot **ret_...`
  - `sd_netlink_read` (function, line 606) `int sd_netlink_read(
                sd_netlink *nl,
                uint32_t serial,
           ...`
  - `sd_netlink_call` (function, line 676) `int sd_netlink_call(
                sd_netlink *nl,
                sd_netlink_message *message,...`
  - `sd_netlink_get_events` (function, line 696) `int sd_netlink_get_events(sd_netlink *nl)`
  - `sd_netlink_get_timeout` (function, line 703) `int sd_netlink_get_timeout(sd_netlink *nl, uint64_t *ret)`
  - `io_callback` (function, line 725) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `time_callback` (function, line 736) `static int time_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `prepare_callback` (function, line 747) `static int prepare_callback(sd_event_source *s, void *userdata)`
  - `sd_netlink_attach_event` (function, line 779) `int sd_netlink_attach_event(sd_netlink *nl, sd_event *event, int64_t priority)`
  - `sd_netlink_detach_event` (function, line 831) `int sd_netlink_detach_event(sd_netlink *nl)`
  - `sd_netlink_get_event` (function, line 844) `sd_event* sd_netlink_get_event(sd_netlink *nl)`
  - `netlink_add_match_internal` (function, line 850) `int netlink_add_match_internal(
                sd_netlink *nl,
                sd_netlink_slot *...`
  - `sd_netlink_add_match` (function, line 900) `int sd_netlink_add_match(
                sd_netlink *rtnl,
                sd_netlink_slot **ret...`
  - `sd_netlink_attach_filter` (function, line 970) `int sd_netlink_attach_filter(sd_netlink *nl, size_t len, const struct sock_filter *filter)`
  - `REPLY_CALLBACKS_MAX` (macro, line 28) `#define REPLY_CALLBACKS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/include/uapi/linux/filter.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/libsystemd/sd-netlink/test-netlink.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_async_object` (struct, line 235)
  - `TEST` (function, line 31) `TEST(message_newlink_bridge)`
  - `TEST` (function, line 52) `TEST(message_getlink)`
  - `TEST` (function, line 91) `TEST(message_address)`
  - `TEST` (function, line 117) `TEST(message_route)`
  - `link_handler` (function, line 143) `static int link_handler(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 158) `TEST(netlink_event_loop)`
  - `test_async_destroy` (function, line 182) `static void test_async_destroy(void *userdata)`
  - `TEST` (function, line 185) `TEST(netlink_call_async)`
  - `test_async_object_free` (function, line 240) `static struct test_async_object *test_async_object_free(struct test_async_object *t)`
  - `link_handler2` (function, line 250) `static int link_handler2(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `test_async_object_destroy` (function, line 266) `static void test_async_object_destroy(void *userdata)`
  - `TEST` (function, line 275) `TEST(async_destroy_callback)`
  - `pipe_handler` (function, line 330) `static int pipe_handler(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 340) `TEST(pipe)`
  - `TEST` (function, line 365) `TEST(message_container)`
  - `TEST` (function, line 399) `TEST(sd_netlink_add_match)`
  - `TEST` (function, line 415) `TEST(dump_addresses)`
  - `TEST` (function, line 446) `TEST(sd_netlink_message_get_errno)`
  - `TEST` (function, line 456) `TEST(message_array)`
  - `TEST` (function, line 497) `TEST(message_strv)`
  - `genl_ctrl_match_callback` (function, line 530) `static int genl_ctrl_match_callback(sd_netlink *genl, sd_netlink_message *m, void *userdata)`
  - `TEST` (function, line 565) `TEST(genl)`
  - `remove_dummy_interfacep` (function, line 607) `static void remove_dummy_interfacep(int *ifindex)`
  - `TEST` (function, line 620) `TEST(rtnl_set_link_name)`
  - `TEST` (function, line 706) `TEST(sock_diag_unix)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/missing-network.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/override/net/if.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/fou.h`, `src/include/uapi/linux/genetlink.h`, `src/include/uapi/linux/if_macsec.h`, `src/include/uapi/linux/l2tp.h`, `src/include/uapi/linux/nl80211.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-sock-diag.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`
