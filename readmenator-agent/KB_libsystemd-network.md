# Subsystem: libsystemd-network

## src/libsystemd-network/arp-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `arp_update_filter` (function, line 15) `int arp_update_filter(int fd, const struct in_addr *a, const struct ether_addr *mac)`
  - `arp_network_bind_raw_socket` (function, line 67) `int arp_network_bind_raw_socket(int ifindex, const struct in_addr *a, const struct ether_addr *mac)`
  - `arp_send_packet` (function, line 95) `int arp_send_packet(
                int fd,
                int ifindex,
                const s...`
  - `assert` (function, line 59) `assert(fd >= 0);`
  - `TAKE_FD` (function, line 92) `return TAKE_FD(s);`
  - `memcpy` (function, line 125) `memcpy(&arp.arp_sha, ha, ETH_ALEN);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/socket-util.h`, `src/basic/unaligned.h`, `src/include/musl/netinet/if_ether.h`, `src/include/uapi/linux/filter.h`, `src/libsystemd-network/arp-util.h`

## src/libsystemd-network/arp-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arp_send_probe` (function, line 19) `static inline int arp_send_probe(
                int fd,
                int ifindex,
          ...`
  - `arp_send_announcement` (function, line 26) `static inline int arp_send_announcement(
                int fd,
                int ifindex,
   ...`
  - `arp_update_filter` (function, line 9) `int arp_update_filter(int fd, const struct in_addr *a, const struct ether_addr *mac);`
  - `arp_network_bind_raw_socket` (function, line 11) `int arp_network_bind_raw_socket(int ifindex, const struct in_addr *a, const struct ether_addr *mac);`
  - `arp_send_packet` (function, line 12) `int arp_send_packet( int fd, int ifindex, const struct in_addr *pa, const struct ether_addr *ha, bool announce);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/test-ipv4ll.c`

## src/libsystemd-network/dhcp-client-id-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_client_id` (struct, line 19)
  - `size` (type_alias, line 18) `typedef struct sd_dhcp_client_id { size_t size;`
  - `client_id_size_is_valid` (function, line 50) `static inline bool client_id_size_is_valid(size_t size)`
  - `client_id_data_size_is_valid` (function, line 54) `static inline bool client_id_data_size_is_valid(size_t size)`
  - `assert_cc` (function, line 48) `assert_cc(sizeof_field(sd_dhcp_client_id, id) <= MAX_CLIENT_ID_LEN);`
  - `client_id_hash_func` (function, line 58) `void client_id_hash_func(const sd_dhcp_client_id *client_id, struct siphash *state);`
  - `client_id_compare_func` (function, line 60) `int client_id_compare_func(const sd_dhcp_client_id *a, const sd_dhcp_client_id *b);`
  - `json_dispatch_client_id` (function, line 61) `int json_dispatch_client_id(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `MIN_CLIENT_ID_LEN` (macro, line 14) `#define MIN_CLIENT_ID_LEN`
  - `MAX_CLIENT_ID_LEN` (macro, line 15) `#define MAX_CLIENT_ID_LEN`
  - `MIN_CLIENT_ID_DATA_LEN` (macro, line 16) `#define MIN_CLIENT_ID_DATA_LEN`
  - `MAX_CLIENT_ID_DATA_LEN` (macro, line 17) `#define MAX_CLIENT_ID_DATA_LEN`
- Depends on: `src/basic/sparse-endian.h`, `src/include/uapi/linux/if_ether.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-client-id.h`
- Imported by: `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-client.c`

## src/libsystemd-network/dhcp-client-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPState` (enum, line 9)
  - `sd_dhcp_client` (type_alias, line 24) `typedef struct sd_dhcp_client sd_dhcp_client;`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 22) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(dhcp_state, DHCPState);`
  - `dhcp_client_set_state_callback` (function, line 26) `int dhcp_client_set_state_callback( sd_dhcp_client *client, sd_dhcp_client_callback_t cb, void *userdata);`
  - `dhcp_client_get_state` (function, line 31) `int dhcp_client_get_state(sd_dhcp_client *client);`
  - `DHCP_CLIENT_DONT_DESTROY` (macro, line 36) `#define DHCP_CLIENT_DONT_DESTROY(client)`
  - `log_dhcp_client_errno` (macro, line 38) `#define log_dhcp_client_errno(client, error, fmt, ...)`
  - `log_dhcp_client` (macro, line 44) `#define log_dhcp_client(client, fmt, ...)`
- Depends on: `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-client.h`
- Imported by: `src/libsystemd-network/sd-dhcp-client.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`

## src/libsystemd-network/dhcp-duid-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `duid` (struct, line 32)
  - `sd_dhcp_duid` (struct, line 63)
  - `DUIDType` (enum, line 13)
  - `size` (type_alias, line 62) `typedef struct sd_dhcp_duid { size_t size;`
  - `duid_size_is_valid` (function, line 70) `static inline bool duid_size_is_valid(size_t size)`
  - `duid_data_size_is_valid` (function, line 74) `static inline bool duid_data_size_is_valid(size_t size)`
  - `assert_cc` (function, line 60) `assert_cc(sizeof(struct duid) == MAX_DUID_LEN);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 78) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(duid_type, DUIDType);`
  - `dhcp_duid_to_string_internal` (function, line 80) `int dhcp_duid_to_string_internal(uint16_t type, const void *data, size_t data_size, char **ret);`
  - `dhcp_identifier_set_iaid` (function, line 81) `int dhcp_identifier_set_iaid( sd_device *dev, const struct hw_addr_data *hw_addr, bool legacy_unstable_byteorder, void *ret);`
  - `SYSTEMD_PEN` (macro, line 10) `#define SYSTEMD_PEN`
  - `MIN_DUID_DATA_LEN` (macro, line 26) `#define MIN_DUID_DATA_LEN`
  - `MAX_DUID_DATA_LEN` (macro, line 27) `#define MAX_DUID_DATA_LEN`
  - `MIN_DUID_LEN` (macro, line 28) `#define MIN_DUID_LEN`
  - `MAX_DUID_LEN` (macro, line 29) `#define MAX_DUID_LEN`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-duid.h`, `src/systemd/sd-id128.h`
- Imported by: `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/network/networkd-dhcp-common.h`

## src/libsystemd-network/dhcp-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_route` (struct, line 15)
  - `sd_dhcp_raw_option` (struct, line 21)
  - `sd_dhcp_lease` (struct, line 29)
  - `LIST_FIELDS` (function, line 22) `LIST_FIELDS(struct sd_dhcp_raw_option, options);`
  - `LIST_HEAD` (function, line 86) `LIST_HEAD(struct sd_dhcp_raw_option, private_options);`
  - `dhcp_lease_new` (function, line 89) `int dhcp_lease_new(sd_dhcp_lease **ret);`
  - `dhcp_lease_parse_options` (function, line 91) `int dhcp_lease_parse_options(uint8_t code, uint8_t len, const void *option, void *userdata);`
  - `dhcp_lease_parse_search_domains` (function, line 93) `int dhcp_lease_parse_search_domains(const uint8_t *option, size_t len, char ***domains);`
  - `dhcp_lease_insert_private_option` (function, line 94) `int dhcp_lease_insert_private_option(sd_dhcp_lease *lease, uint8_t tag, const void *data, uint8_t len);`
  - `dhcp_lease_set_timestamp` (function, line 95) `void dhcp_lease_set_timestamp(sd_dhcp_lease *lease, const triple_timestamp *timestamp);`
  - `dhcp_lease_set_default_subnet_mask` (function, line 97) `int dhcp_lease_set_default_subnet_mask(sd_dhcp_lease *lease);`
  - `dhcp_lease_set_client_id` (function, line 98) `int dhcp_lease_set_client_id(sd_dhcp_lease *lease, const sd_dhcp_client_id *client_id);`
  - `dhcp_lease_unref_and_replace` (macro, line 99) `#define dhcp_lease_unref_and_replace(a, b)`
- Depends on: `src/basic/list.h`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-lease.h`
- Imported by: `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/test-sd-dhcp-lease.c`, `src/network/networkd-json.c`, `src/network/test-network.c`

## src/libsystemd-network/dhcp-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_bind_raw_socket` (function, line 19) `static int _bind_raw_socket(
                int ifindex,
                union sockaddr_union *l...`
  - `dhcp_network_bind_raw_socket` (function, line 143) `int dhcp_network_bind_raw_socket(
                int ifindex,
                union sockaddr_uni...`
  - `dhcp_network_bind_udp_socket` (function, line 187) `int dhcp_network_bind_udp_socket(int ifindex, be32_t address, uint16_t port, int ip_service_type)`
  - `dhcp_network_send_raw_socket` (function, line 245) `int dhcp_network_send_raw_socket(
                int s,
                const union sockaddr_uni...`
  - `dhcp_network_send_udp_socket` (function, line 264) `int dhcp_network_send_udp_socket(
                int s,
                be32_t address,
        ...`
  - `assert` (function, line 30) `assert(ifindex > 0);`
  - `assert_not_reached` (function, line 46) `default: assert_not_reached();`
  - `memcpy` (function, line 135) `memcpy(link->ll.sll_addr, bcast_addr->bytes, bcast_addr->length);`
  - `TAKE_FD` (function, line 140) `return TAKE_FD(s);`
  - `on` (function, line 229) `DHCP server sits on(BindToInterface option). */ r = setsockopt_int(s, IPPROTO_IP, IP_PKTINFO, true);`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/socket-util.h`, `src/basic/unaligned.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/filter.h`, `src/include/uapi/linux/if_infiniband.h`, `src/include/uapi/linux/if_packet.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-protocol.h`

## src/libsystemd-network/dhcp-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp_network_bind_raw_socket` (function, line 6) `int dhcp_network_bind_raw_socket( int ifindex, union sockaddr_union *link, uint32_t xid, const struct hw_addr_data *hw_addr, const struct hw_addr_data *bcast_addr, uint16_t arp_type, uint16_t port, bo`
  - `dhcp_network_bind_udp_socket` (function, line 17) `int dhcp_network_bind_udp_socket( int ifindex, be32_t address, uint16_t port, int ip_service_type);`
  - `dhcp_network_send_raw_socket` (function, line 22) `int dhcp_network_send_raw_socket( int s, const union sockaddr_union *link, const void *packet, size_t len);`
  - `dhcp_network_send_udp_socket` (function, line 27) `int dhcp_network_send_udp_socket( int s, be32_t address, uint16_t port, const void *packet, size_t len);`
- Depends on: `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/fuzz-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/test-dhcp-client.c`

## src/libsystemd-network/dhcp-option.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp_option_append_tlv` (function, line 20) `static int dhcp_option_append_tlv(uint8_t options[], size_t size, size_t *offset, uint8_t code, s...`
  - `option_append` (function, line 37) `static int option_append(uint8_t options[], size_t size, size_t *offset,
                        ...`
  - `STRV_FOREACH` (function, line 71) `STRV_FOREACH(s, (const char* const*) optval)`
  - `STRV_FOREACH` (function, line 87) `STRV_FOREACH(s, (const char* const*) optval)`
  - `ORDERED_SET_FOREACH` (function, line 129) `ORDERED_SET_FOREACH(p, s)`
  - `option_length` (function, line 170) `static int option_length(uint8_t *options, size_t length, size_t offset)`
  - `dhcp_option_find_option` (function, line 186) `int dhcp_option_find_option(uint8_t *options, size_t length, uint8_t code, size_t *ret_offset)`
  - `dhcp_option_remove_option` (function, line 205) `int dhcp_option_remove_option(uint8_t *options, size_t length, uint8_t option_code)`
  - `dhcp_option_append` (function, line 219) `int dhcp_option_append(DHCPMessage *message, size_t size, size_t *offset,
                       ...`
  - `parse_options` (function, line 292) `static int parse_options(const uint8_t options[], size_t buflen, uint8_t *overload,
             ...`
  - `dhcp_option_parse` (function, line 372) `int dhcp_option_parse(DHCPMessage *message, size_t len, dhcp_option_callback_t cb, void *userdata...`
  - `dhcp_option_parse_string` (function, line 411) `int dhcp_option_parse_string(const uint8_t *option, size_t len, char **ret)`
  - `dhcp_option_parse_hostname` (function, line 436) `int dhcp_option_parse_hostname(const uint8_t *option, size_t len, char **ret)`
  - `dhcp_option_free` (function, line 465) `static sd_dhcp_option* dhcp_option_free(sd_dhcp_option *i)`
  - `sd_dhcp_option_new` (function, line 473) `int sd_dhcp_option_new(uint8_t option, const void *data, size_t length, sd_dhcp_option **ret)`
  - `assert` (function, line 21) `assert(options);`
  - `memcpy_safe` (function, line 32) `memcpy_safe(&options[*offset + 2], optval, optlen);`
  - `memcpy` (function, line 92) `memcpy(&options[*offset + 1], *s, len);`
  - `strlen` (function, line 148) `strlen(server->agent_circuit_id), server->agent_circuit_id);`
  - `memmove` (function, line 215) `memmove(options + offset, options + offset + r, length - offset - r);`
  - `free_and_replace` (function, line 345) `free_and_replace(*error_message, string);`
  - `free` (function, line 469) `free(i->data);`
  - `mfree` (function, line 471) `return mfree(i);`
  - `assert_return` (function, line 475) `assert_return(ret, -EINVAL);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 496) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp_option, sd_dhcp_option, dhcp_option_free);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hostname-util.h`, `src/basic/memory-util.h`, `src/basic/ordered-set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/shared/dns-domain.h`

## src/libsystemd-network/dhcp-option.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_option` (struct, line 10)
  - `DHCPServerData` (struct, line 20)
  - `dhcp_option_append` (function, line 24) `int dhcp_option_append( DHCPMessage *message, size_t size, size_t *offset, uint8_t overload, uint8_t code, size_t optlen, const void *optval);`
  - `dhcp_option_find_option` (function, line 33) `int dhcp_option_find_option(uint8_t *options, size_t length, uint8_t wanted_code, size_t *ret_offset);`
  - `dhcp_option_remove_option` (function, line 34) `int dhcp_option_remove_option(uint8_t *options, size_t length, uint8_t option_code);`
  - `int` (function, line 35) `typedef int (*dhcp_option_callback_t)(uint8_t code, uint8_t len, const void *option, void *userdata);`
  - `dhcp_option_parse` (function, line 37) `int dhcp_option_parse( DHCPMessage *message, size_t len, dhcp_option_callback_t cb, void *userdata, char **ret_error_message);`
  - `dhcp_option_parse_string` (function, line 44) `int dhcp_option_parse_string(const uint8_t *option, size_t len, char **ret);`
  - `dhcp_option_parse_hostname` (function, line 46) `int dhcp_option_parse_hostname(const uint8_t *option, size_t len, char **ret);`
  - `dhcp_option_hash_ops` (variable, line 17) `extern const struct hash_ops dhcp_option_hash_ops;`
- Depends on: `src/basic/hash-funcs.h`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-option.h`
- Imported by: `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp-packet.c`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-dhcp-option.c`, `src/network/networkd-dhcp-common.c`

## src/libsystemd-network/dhcp-packet.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bootp_message_init` (function, line 15) `int bootp_message_init(
                DHCPMessage *message,
                uint8_t op,
       ...`
  - `dhcp_message_init` (function, line 50) `int dhcp_message_init(
                DHCPMessage *message,
                uint8_t op,
        ...`
  - `dhcp_packet_checksum` (function, line 81) `uint16_t dhcp_packet_checksum(uint8_t *buf, size_t len)`
  - `dhcp_packet_append_ip_headers` (function, line 116) `void dhcp_packet_append_ip_headers(DHCPPacket *packet, be32_t source_addr,
                      ...`
  - `dhcp_packet_verify_headers` (function, line 145) `int dhcp_packet_verify_headers(DHCPPacket *packet, size_t len, bool checksum, uint16_t port)`
  - `assert` (function, line 23) `assert(message);`
  - `memcpy_safe` (function, line 43) `memcpy_safe(message->chaddr, chaddr, message->hlen);`
  - `memcpy` (function, line 102) `memcpy(&buf_tail, buf_64, len % sizeof(uint64_t));`
  - `DHCP_CLIENT_MIN_OPTIONS_SIZE` (macro, line 13) `#define DHCP_CLIENT_MIN_OPTIONS_SIZE`
- Depends on: `src/basic/log.h`, `src/basic/memory-util.h`, `src/include/musl/string.h`, `src/include/override/net/if_arp.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`

## src/libsystemd-network/dhcp-packet.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bootp_message_init` (function, line 6) `int bootp_message_init( DHCPMessage *message, uint8_t op, uint32_t xid, uint16_t arp_type, uint8_t hlen, const uint8_t *chaddr);`
  - `dhcp_message_init` (function, line 14) `int dhcp_message_init( DHCPMessage *message, uint8_t op, uint32_t xid, uint16_t arp_type, uint8_t hlen, const uint8_t *chaddr, uint8_t type, size_t optlen, size_t *ret_optoffset);`
  - `dhcp_packet_checksum` (function, line 25) `uint16_t dhcp_packet_checksum(uint8_t *buf, size_t len);`
  - `dhcp_packet_append_ip_headers` (function, line 27) `void dhcp_packet_append_ip_headers( DHCPPacket *packet, be32_t source_addr, uint16_t source, be32_t destination_addr, uint16_t destination, uint16_t len, int ip_service_type);`
  - `dhcp_packet_verify_headers` (function, line 36) `int dhcp_packet_verify_headers(DHCPPacket *packet, size_t len, bool checksum, uint16_t port);`
- Depends on: `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/dhcp-packet.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-dhcp-option.c`

## src/libsystemd-network/dhcp-protocol.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPMessage` (struct, line 38)
  - `DHCPPacket` (struct, line 45)
  - `DHCPMessage` (type_alias, line 42) `typedef struct DHCPMessage DHCPMessage;`
  - `DHCPPacket` (type_alias, line 50) `typedef struct DHCPPacket DHCPPacket;`
  - `MIN_V6ONLY_WAIT_USEC` (macro, line 19) `#define MIN_V6ONLY_WAIT_USEC`
  - `DHCP_MESSAGE_HEADER_DEFINITION` (macro, line 20) `#define DHCP_MESSAGE_HEADER_DEFINITION`
  - `DHCP_IP_SIZE` (macro, line 52) `#define DHCP_IP_SIZE`
  - `DHCP_IP_UDP_SIZE` (macro, line 54) `#define DHCP_IP_UDP_SIZE`
  - `DHCP_HEADER_SIZE` (macro, line 55) `#define DHCP_HEADER_SIZE`
  - `DHCP_MIN_MESSAGE_SIZE` (macro, line 56) `#define DHCP_MIN_MESSAGE_SIZE`
  - `DHCP_MIN_OPTIONS_SIZE` (macro, line 57) `#define DHCP_MIN_OPTIONS_SIZE`
  - `DHCP_MIN_PACKET_SIZE` (macro, line 58) `#define DHCP_MIN_PACKET_SIZE`
  - `DHCP_MAGIC_COOKIE` (macro, line 59) `#define DHCP_MAGIC_COOKIE`
  - `DHCP_MAX_FQDN_LENGTH` (macro, line 96) `#define DHCP_MAX_FQDN_LENGTH`
- Depends on: `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/include/uapi/linux/ip.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-protocol.h`
- Imported by: `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/network/networkd-dhcp-server.c`

## src/libsystemd-network/dhcp-server-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_server` (struct, line 28)
  - `DHCPRequest` (struct, line 84)
  - `DHCPRawOption` (enum, line 17)
  - `n_ref` (type_alias, line 27) `typedef struct sd_dhcp_server { unsigned n_ref;`
  - `dhcp_server_handle_message` (function, line 101) `int dhcp_server_handle_message(sd_dhcp_server *server, DHCPMessage *message, size_t length, const triple_timestamp *timestamp);`
  - `dhcp_server_send_packet` (function, line 104) `int dhcp_server_send_packet(sd_dhcp_server *server, DHCPRequest *req, DHCPPacket *packet, int type, size_t optoffset);`
  - `log_dhcp_server_errno` (macro, line 107) `#define log_dhcp_server_errno(server, error, fmt, ...)`
  - `log_dhcp_server` (macro, line 113) `#define log_dhcp_server(server, fmt, ...)`
- Depends on: `src/basic/sparse-endian.h`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-dhcp-server.h`
- Imported by: `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/test-dhcp-server.c`

## src/libsystemd-network/dhcp-server-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_server_lease` (struct, line 10)
  - `n_ref` (type_alias, line 9) `typedef struct sd_dhcp_server_lease { unsigned n_ref;`
  - `dhcp_server_put_lease` (function, line 27) `int dhcp_server_put_lease(sd_dhcp_server *server, sd_dhcp_server_lease *lease, bool is_static);`
  - `dhcp_server_set_lease` (function, line 29) `int dhcp_server_set_lease(sd_dhcp_server *server, be32_t address, DHCPRequest *req, usec_t expiration);`
  - `dhcp_server_cleanup_expired_leases` (function, line 31) `int dhcp_server_cleanup_expired_leases(sd_dhcp_server *server);`
  - `dhcp_server_get_static_lease` (function, line 32) `sd_dhcp_server_lease* dhcp_server_get_static_lease(sd_dhcp_server *server, const DHCPRequest *req);`
  - `dhcp_server_bound_leases_append_json` (function, line 34) `int dhcp_server_bound_leases_append_json(sd_dhcp_server *server, sd_json_variant **v);`
  - `dhcp_server_static_leases_append_json` (function, line 36) `int dhcp_server_static_leases_append_json(sd_dhcp_server *server, sd_json_variant **v);`
  - `dhcp_server_save_leases` (function, line 37) `int dhcp_server_save_leases(sd_dhcp_server *server);`
  - `dhcp_server_load_leases` (function, line 39) `int dhcp_server_load_leases(sd_dhcp_server *server);`
  - `dhcp_server_leases_file_get_server_address` (function, line 40) `int dhcp_server_leases_file_get_server_address( int dir_fd, const char *path, struct in_addr *ret_address, uint8_t *ret_prefixlen);`
  - `dhcp_server_lease_hash_ops` (variable, line 25) `extern const struct hash_ops dhcp_server_lease_hash_ops;`
- Depends on: `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp-server-lease.h`
- Imported by: `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-json.c`

## src/libsystemd-network/dhcp6-client-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dhcp6_client_set_state_callback` (function, line 6) `int dhcp6_client_set_state_callback( sd_dhcp6_client *client, sd_dhcp6_client_callback_t cb, void *userdata);`
  - `dhcp6_client_get_state` (function, line 11) `int dhcp6_client_get_state(sd_dhcp6_client *client);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp6-client.h`
- Imported by: `src/libsystemd-network/sd-dhcp6-client.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dhcp6.c`

## src/libsystemd-network/dhcp6-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp6_client` (struct, line 27)
  - `DHCP6RequestIA` (enum, line 21)
  - `dhcp6_network_bind_udp_socket` (function, line 80) `int dhcp6_network_bind_udp_socket(int ifindex, const struct in6_addr *address);`
  - `dhcp6_network_send_udp_socket` (function, line 82) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *address, const void *packet, size_t len);`
  - `dhcp6_client_send_message` (function, line 83) `int dhcp6_client_send_message(sd_dhcp6_client *client);`
  - `dhcp6_client_set_transaction_id` (function, line 85) `int dhcp6_client_set_transaction_id(sd_dhcp6_client *client, uint32_t transaction_id);`
  - `log_dhcp6_client_errno` (macro, line 86) `#define log_dhcp6_client_errno(client, error, fmt, ...)`
  - `log_dhcp6_client` (macro, line 92) `#define log_dhcp6_client(client, fmt, ...)`
- Depends on: `src/basic/sparse-endian.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp6-client.h`
- Imported by: `src/libsystemd-network/dhcp6-network.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/fuzz-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/test-dhcp6-client.c`

## src/libsystemd-network/dhcp6-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp6_lease` (struct, line 15)
  - `dhcp6_lease_set_clientid` (function, line 54) `int dhcp6_lease_set_clientid(sd_dhcp6_lease *lease, const uint8_t *id, size_t len);`
  - `dhcp6_lease_get_clientid` (function, line 56) `int dhcp6_lease_get_clientid(sd_dhcp6_lease *lease, uint8_t **ret_id, size_t *ret_len);`
  - `dhcp6_lease_set_serverid` (function, line 57) `int dhcp6_lease_set_serverid(sd_dhcp6_lease *lease, const uint8_t *id, size_t len);`
  - `dhcp6_lease_get_serverid` (function, line 58) `int dhcp6_lease_get_serverid(sd_dhcp6_lease *lease, uint8_t **ret_id, size_t *ret_len);`
  - `dhcp6_lease_set_preference` (function, line 59) `int dhcp6_lease_set_preference(sd_dhcp6_lease *lease, uint8_t preference);`
  - `dhcp6_lease_get_preference` (function, line 60) `int dhcp6_lease_get_preference(sd_dhcp6_lease *lease, uint8_t *ret);`
  - `dhcp6_lease_set_rapid_commit` (function, line 61) `int dhcp6_lease_set_rapid_commit(sd_dhcp6_lease *lease);`
  - `dhcp6_lease_get_rapid_commit` (function, line 62) `int dhcp6_lease_get_rapid_commit(sd_dhcp6_lease *lease, bool *ret);`
  - `dhcp6_lease_add_dns` (function, line 63) `int dhcp6_lease_add_dns(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_add_domains` (function, line 65) `int dhcp6_lease_add_domains(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_add_ntp` (function, line 66) `int dhcp6_lease_add_ntp(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_add_sntp` (function, line 67) `int dhcp6_lease_add_sntp(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_add_sip_addrs` (function, line 68) `int dhcp6_lease_add_sip_addrs(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_add_sip_domains` (function, line 69) `int dhcp6_lease_add_sip_domains(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_set_fqdn` (function, line 70) `int dhcp6_lease_set_fqdn(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_set_captive_portal` (function, line 71) `int dhcp6_lease_set_captive_portal(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen);`
  - `dhcp6_lease_new` (function, line 72) `int dhcp6_lease_new(sd_dhcp6_lease **ret);`
  - `dhcp6_lease_new_from_message` (function, line 74) `int dhcp6_lease_new_from_message( sd_dhcp6_client *client, const DHCP6Message *message, size_t len, const triple_timestamp *timestamp, const struct in6_addr *server_address, sd_dhcp6_lease **ret);`
  - `_FOREACH_DHCP6_ADDRESS` (function, line 87) `_FOREACH_DHCP6_ADDRESS(lease, UNIQ_T(i, UNIQ)) #define _FOREACH_DHCP6_PD_PREFIX(lease, it) \ for (int it = sd_dhcp6_lease_pd_iterator_reset(lease);`
  - `_FOREACH_DHCP6_ADDRESS` (macro, line 81) `#define _FOREACH_DHCP6_ADDRESS(lease, it)`
  - `FOREACH_DHCP6_ADDRESS` (macro, line 86) `#define FOREACH_DHCP6_ADDRESS(lease)`
  - `_FOREACH_DHCP6_PD_PREFIX` (macro, line 88) `#define _FOREACH_DHCP6_PD_PREFIX(lease, it)`
  - `FOREACH_DHCP6_PD_PREFIX` (macro, line 93) `#define FOREACH_DHCP6_PD_PREFIX(lease)`
- Depends on: `src/basic/time-util.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp6-lease.h`
- Imported by: `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-json.c`

## src/libsystemd-network/dhcp6-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_network_bind_udp_socket` (function, line 14) `int dhcp6_network_bind_udp_socket(int ifindex, const struct in6_addr *local_address)`
  - `dhcp6_network_send_udp_socket` (function, line 53) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *server_address, const void *packe...`
  - `assert` (function, line 24) `assert(ifindex > 0);`
  - `TAKE_FD` (function, line 50) `return TAKE_FD(s);`
- Depends on: `src/basic/fd-util.h`, `src/basic/socket-util.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-protocol.h`

## src/libsystemd-network/dhcp6-option.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_option_can_request` (function, line 28) `bool dhcp6_option_can_request(uint16_t option)`
  - `option_append_hdr` (function, line 222) `static int option_append_hdr(uint8_t **buf, size_t *offset, uint16_t optcode, size_t optlen)`
  - `dhcp6_option_append` (function, line 243) `int dhcp6_option_append(
                uint8_t **buf,
                size_t *offset,
         ...`
  - `dhcp6_option_append_vendor_option` (function, line 264) `int dhcp6_option_append_vendor_option(uint8_t **buf, size_t *offset, OrderedSet *vendor_options)`
  - `ORDERED_SET_FOREACH` (function, line 272) `ORDERED_SET_FOREACH(options, vendor_options)`
  - `option_append_ia_address` (function, line 295) `static int option_append_ia_address(uint8_t **buf, size_t *offset, const struct iaaddr *address)`
  - `option_append_pd_prefix` (function, line 309) `static int option_append_pd_prefix(uint8_t **buf, size_t *offset, const struct iapdprefix *prefix)`
  - `dhcp6_option_append_ia` (function, line 327) `int dhcp6_option_append_ia(uint8_t **buf, size_t *offset, const DHCP6IA *ia)`
  - `LIST_FOREACH` (function, line 365) `LIST_FOREACH(addresses, addr, ia->addresses)`
  - `dhcp6_option_append_fqdn` (function, line 377) `int dhcp6_option_append_fqdn(uint8_t **buf, size_t *offset, const char *fqdn)`
  - `dhcp6_option_append_user_class` (function, line 407) `int dhcp6_option_append_user_class(uint8_t **buf, size_t *offset, char * const *user_class)`
  - `STRV_FOREACH` (function, line 418) `STRV_FOREACH(s, user_class)`
  - `dhcp6_option_append_vendor_class` (function, line 435) `int dhcp6_option_append_vendor_class(uint8_t **buf, size_t *offset, char * const *vendor_class)`
  - `STRV_FOREACH` (function, line 453) `STRV_FOREACH(s, vendor_class)`
  - `dhcp6_option_parse` (function, line 470) `int dhcp6_option_parse(
                const uint8_t *buf,
                size_t buflen,
      ...`
  - `dhcp6_option_parse_status` (function, line 505) `int dhcp6_option_parse_status(const uint8_t *data, size_t data_len, char **ret_status_message)`
  - `dhcp6_option_parse_string` (function, line 537) `int dhcp6_option_parse_string(const uint8_t *data, size_t data_len, char **ret)`
  - `dhcp6_option_parse_ia_options` (function, line 555) `static int dhcp6_option_parse_ia_options(sd_dhcp6_client *client, const uint8_t *buf, size_t buflen)`
  - `dhcp6_option_parse_ia_address` (function, line 594) `static int dhcp6_option_parse_ia_address(sd_dhcp6_client *client, DHCP6IA *ia, const uint8_t *dat...`
  - `dhcp6_option_parse_ia_pdprefix` (function, line 638) `static int dhcp6_option_parse_ia_pdprefix(sd_dhcp6_client *client, DHCP6IA *ia, const uint8_t *da...`
  - `dhcp6_option_parse_ia` (function, line 682) `int dhcp6_option_parse_ia(
                sd_dhcp6_client *client,
                be32_t iaid,
...`
  - `dhcp6_option_parse_addresses` (function, line 808) `int dhcp6_option_parse_addresses(
                const uint8_t *optval,
                size_t o...`
  - `dhcp6_option_parse_domainname` (function, line 830) `int dhcp6_option_parse_domainname(const uint8_t *optval, size_t optlen, char **ret)`
  - `dhcp6_option_parse_domainname_list` (function, line 849) `int dhcp6_option_parse_domainname_list(const uint8_t *optval, size_t optlen, char ***ret)`
  - `dhcp6_option_free` (function, line 879) `static sd_dhcp6_option* dhcp6_option_free(sd_dhcp6_option *i)`
  - `sd_dhcp6_option_new` (function, line 887) `int sd_dhcp6_option_new(uint16_t option, const void *data, size_t length, uint32_t enterprise_ide...`
  - `assert` (function, line 224) `assert(buf);`
  - `unaligned_write_be16` (function, line 236) `unaligned_write_be16(*buf + *offset + offsetof(DHCP6Option, code), optcode);`
  - `memcpy_safe` (function, line 258) `memcpy_safe(*buf + *offset, optval, optlen);`
  - `unaligned_write_be32` (function, line 282) `unaligned_write_be32(p, options->enterprise_identifier);`
  - `memcpy` (function, line 286) `memcpy(p + 8, options->data, options->length);`
  - `assert_not_reached` (function, line 356) `default: assert_not_reached();`
  - `free_and_replace` (function, line 552) `return free_and_replace(*ret, string);`
  - `log_dhcp6_client` (function, line 587) `default: log_dhcp6_client(client, "Received an unknown sub option %u in IA address or PD prefix, ignoring.", code);`
  - `LIST_PREPEND` (function, line 634) `LIST_PREPEND(addresses, ia->addresses, TAKE_PTR(a));`
  - `free` (function, line 883) `free(i->data);`
  - `mfree` (function, line 885) `return mfree(i);`
  - `assert_return` (function, line 889) `assert_return(ret, -EINVAL);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 911) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp6_option, sd_dhcp6_option, dhcp6_option_free);`
  - `DHCP6_OPTION_IA_NA_LEN` (macro, line 24) `#define DHCP6_OPTION_IA_NA_LEN`
  - `DHCP6_OPTION_IA_PD_LEN` (macro, line 26) `#define DHCP6_OPTION_IA_PD_LEN`
  - `DHCP6_OPTION_IA_TA_LEN` (macro, line 27) `#define DHCP6_OPTION_IA_TA_LEN`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/escape.h`, `src/basic/memory-util.h`, `src/basic/ordered-set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/network-common.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-dhcp6-option.h`

## src/libsystemd-network/dhcp6-option.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp6_option` (struct, line 12)
  - `DHCP6Option` (struct, line 24)
  - `iaaddr` (struct, line 31)
  - `iapdprefix` (struct, line 38)
  - `DHCP6Address` (struct, line 47)
  - `ia_header` (struct, line 56)
  - `DHCP6IA` (struct, line 62)
  - `n_ref` (type_alias, line 11) `typedef struct sd_dhcp6_option { unsigned n_ref;`
  - `code` (type_alias, line 24) `typedef struct DHCP6Option { be16_t code;`
  - `DHCP6Address` (type_alias, line 44) `typedef struct DHCP6Address DHCP6Address;`
  - `type` (type_alias, line 61) `typedef struct DHCP6IA { uint16_t type;`
  - `LIST_FIELDS` (function, line 48) `LIST_FIELDS(DHCP6Address, addresses);`
  - `LIST_HEAD` (function, line 65) `LIST_HEAD(DHCP6Address, addresses);`
  - `dhcp6_ia_clear_addresses` (function, line 68) `void dhcp6_ia_clear_addresses(DHCP6IA *ia);`
  - `dhcp6_ia_free` (function, line 70) `DHCP6IA *dhcp6_ia_free(DHCP6IA *ia);`
  - `dhcp6_option_can_request` (function, line 72) `bool dhcp6_option_can_request(uint16_t option);`
  - `dhcp6_option_append` (function, line 74) `int dhcp6_option_append(uint8_t **buf, size_t *offset, uint16_t code, size_t optlen, const void *optval);`
  - `dhcp6_option_append_ia` (function, line 77) `int dhcp6_option_append_ia(uint8_t **buf, size_t *offset, const DHCP6IA *ia);`
  - `dhcp6_option_append_fqdn` (function, line 78) `int dhcp6_option_append_fqdn(uint8_t **buf, size_t *offset, const char *fqdn);`
  - `dhcp6_option_append_user_class` (function, line 79) `int dhcp6_option_append_user_class(uint8_t **buf, size_t *offset, char * const *user_class);`
  - `dhcp6_option_append_vendor_class` (function, line 80) `int dhcp6_option_append_vendor_class(uint8_t **buf, size_t *offset, char * const *vendor_class);`
  - `dhcp6_option_append_vendor_option` (function, line 81) `int dhcp6_option_append_vendor_option(uint8_t **buf, size_t *offset, OrderedSet *vendor_options);`
  - `dhcp6_option_parse` (function, line 82) `int dhcp6_option_parse( const uint8_t *buf, size_t buflen, size_t *offset, uint16_t *ret_option_code, size_t *ret_option_data_len, const uint8_t **ret_option_data);`
  - `dhcp6_option_parse_status` (function, line 90) `int dhcp6_option_parse_status(const uint8_t *data, size_t data_len, char **ret_status_message);`
  - `dhcp6_option_parse_string` (function, line 91) `int dhcp6_option_parse_string(const uint8_t *data, size_t data_len, char **ret);`
  - `dhcp6_option_parse_ia` (function, line 92) `int dhcp6_option_parse_ia( sd_dhcp6_client *client, be32_t iaid, uint16_t option_code, size_t option_data_len, const uint8_t *option_data, DHCP6IA **ret);`
  - `dhcp6_option_parse_addresses` (function, line 99) `int dhcp6_option_parse_addresses( const uint8_t *optval, size_t optlen, struct in6_addr **addrs, size_t *count);`
  - `dhcp6_option_parse_domainname_list` (function, line 104) `int dhcp6_option_parse_domainname_list(const uint8_t *optval, size_t optlen, char ***ret);`
  - `dhcp6_option_parse_domainname` (function, line 105) `int dhcp6_option_parse_domainname(const uint8_t *optval, size_t optlen, char **ret);`
  - `dhcp6_option_hash_ops` (variable, line 20) `extern const struct hash_ops dhcp6_option_hash_ops;`
- Depends on: `src/basic/list.h`, `src/basic/sparse-endian.h`, `src/include/override/netinet/in.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dhcp6-option.h`
- Imported by: `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/dhcp6-option.c`, `src/network/networkd-dhcp-common.c`

## src/libsystemd-network/dhcp6-protocol.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_message_status_to_errno` (function, line 88) `int dhcp6_message_status_to_errno(DHCP6Status s)`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 16) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(dhcp6_state, DHCP6State);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 58) `DEFINE_STRING_TABLE_LOOKUP(dhcp6_message_type, DHCP6MessageType);`
- Depends on: `src/basic/string-table.h`, `src/libsystemd-network/dhcp6-protocol.h`

## src/libsystemd-network/dhcp6-protocol.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCP6Message` (struct, line 11)
  - `DHCP6State` (enum, line 51)
  - `DHCP6MessageType` (enum, line 65)
  - `DHCP6NTPSubOption` (enum, line 107)
  - `DHCP6Status` (enum, line 119)
  - `DHCP6FQDNFlag` (enum, line 147)
  - `DHCP6Message` (type_alias, line 21) `typedef struct DHCP6Message DHCP6Message;`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 152) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(dhcp6_state, DHCP6State);`
  - `dhcp6_message_status_to_errno` (function, line 156) `int dhcp6_message_status_to_errno(DHCP6Status s);`
  - `DHCP6_MIN_OPTIONS_SIZE` (macro, line 23) `#define DHCP6_MIN_OPTIONS_SIZE`
  - `IN6_ADDR_ALL_DHCP6_RELAY_AGENTS_AND_SERVERS` (macro, line 26) `#define IN6_ADDR_ALL_DHCP6_RELAY_AGENTS_AND_SERVERS`
  - `DHCP6_INF_TIMEOUT` (macro, line 37) `#define DHCP6_INF_TIMEOUT`
  - `DHCP6_INF_MAX_RT` (macro, line 39) `#define DHCP6_INF_MAX_RT`
  - `DHCP6_SOL_MAX_DELAY` (macro, line 40) `#define DHCP6_SOL_MAX_DELAY`
  - `DHCP6_SOL_TIMEOUT` (macro, line 41) `#define DHCP6_SOL_TIMEOUT`
  - `DHCP6_SOL_MAX_RT` (macro, line 42) `#define DHCP6_SOL_MAX_RT`
  - `DHCP6_REQ_TIMEOUT` (macro, line 43) `#define DHCP6_REQ_TIMEOUT`
  - `DHCP6_REQ_MAX_RT` (macro, line 44) `#define DHCP6_REQ_MAX_RT`
  - `DHCP6_REQ_MAX_RC` (macro, line 45) `#define DHCP6_REQ_MAX_RC`
  - `DHCP6_REN_TIMEOUT` (macro, line 46) `#define DHCP6_REN_TIMEOUT`
  - `DHCP6_REN_MAX_RT` (macro, line 47) `#define DHCP6_REN_MAX_RT`
  - `DHCP6_REB_TIMEOUT` (macro, line 48) `#define DHCP6_REB_TIMEOUT`
  - `DHCP6_REB_MAX_RT` (macro, line 49) `#define DHCP6_REB_MAX_RT`
- Depends on: `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/dhcp6-network.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/dhcp6-protocol.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/test-network-tables.c`

## src/libsystemd-network/dns-resolver-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dns_resolver` (struct, line 11)
  - `priority` (type_alias, line 11) `typedef struct sd_dns_resolver { uint16_t priority;`
  - `siphash24_compress_resolver` (function, line 21) `void siphash24_compress_resolver(const sd_dns_resolver *res, struct siphash *state);`
  - `dns_resolver_transports_to_strv` (function, line 23) `int dns_resolver_transports_to_strv(sd_dns_alpn_flags transports, char ***ret);`
  - `dns_resolvers_to_dot_addrs` (function, line 25) `int dns_resolvers_to_dot_addrs(const sd_dns_resolver *resolvers, size_t n_resolvers, struct in_addr_full ***ret_addrs, size_t *ret_n_addrs);`
  - `dns_resolver_prio_compare` (function, line 28) `int dns_resolver_prio_compare(const sd_dns_resolver *a, const sd_dns_resolver *b);`
  - `dnr_parse_svc_params` (function, line 30) `int dnr_parse_svc_params(const uint8_t *option, size_t len, sd_dns_resolver *resolver);`
  - `dns_resolvers_to_dot_strv` (function, line 32) `int dns_resolvers_to_dot_strv(const sd_dns_resolver *resolvers, size_t n_resolvers, char ***ret_names);`
  - `sd_dns_resolver_done` (function, line 34) `void sd_dns_resolver_done(sd_dns_resolver *res);`
  - `dns_resolver_done_many` (function, line 36) `void dns_resolver_done_many(sd_dns_resolver *resolvers, size_t n);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-dns-resolver.h`
- Imported by: `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/network/networkd-ndisc.h`, `src/network/networkd-state-file.c`

## src/libsystemd-network/fuzz-dhcp-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp_network_bind_raw_socket` (function, line 11) `int dhcp_network_bind_raw_socket(
                int ifindex,
                union sockaddr_uni...`
  - `dhcp_network_send_raw_socket` (function, line 25) `int dhcp_network_send_raw_socket(int s, const union sockaddr_union *link, const void *packet, siz...`
  - `dhcp_network_bind_udp_socket` (function, line 29) `int dhcp_network_bind_udp_socket(int ifindex, be32_t address, uint16_t port, int ip_service_type)`
  - `dhcp_network_send_udp_socket` (function, line 33) `int dhcp_network_send_udp_socket(int s, be32_t address, uint16_t port, const void *packet, size_t...`
  - `LLVMFuzzerTestOneInput` (function, line 37) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `ASSERT_OK_ERRNO` (function, line 22) `return ASSERT_OK_ERRNO(socket(AF_INET, SOCK_DGRAM | SOCK_CLOEXEC | SOCK_NONBLOCK, 0));`
  - `fuzz_setup_logging` (function, line 43) `fuzz_setup_logging();`
  - `ASSERT_OK` (function, line 47) `ASSERT_OK(sd_event_new(&e));`
  - `ASSERT_NOT_NULL` (function, line 48) `ASSERT_NOT_NULL(e);`
- Depends on: `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/include/override/sys/socket.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/network-internal.h`, `src/libsystemd-network/sd-dhcp-client.c`, `src/shared/tests.h`

## src/libsystemd-network/fuzz-dhcp-server-relay.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sendto` (function, line 7) `ssize_t sendto(int __fd, const void *__buf, size_t __n, int flags, const struct sockaddr *__addr,...`
  - `sendmsg` (function, line 11) `ssize_t sendmsg(int __fd, const struct msghdr *__message, int flags)`
  - `LLVMFuzzerTestOneInput` (function, line 15) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 24) `fuzz_setup_logging();`
  - `assert_se` (function, line 26) `assert_se(sd_dhcp_server_new(&server, 1) >= 0);`
  - `memcpy` (function, line 38) `memcpy(message, data, size);`
- Depends on: `src/fuzz/fuzz.h`, `src/include/override/fcntl.h`, `src/libsystemd-network/sd-dhcp-server.c`

## src/libsystemd-network/fuzz-dhcp-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sendto` (function, line 12) `ssize_t sendto(int __fd, const void *__buf, size_t __n, int flags, const struct sockaddr *__addr,...`
  - `sendmsg` (function, line 15) `ssize_t sendmsg(int __fd, const struct msghdr *__message, int flags)`
  - `add_lease` (function, line 19) `static int add_lease(sd_dhcp_server *server, const struct in_addr *server_address, uint8_t i)`
  - `add_static_lease` (function, line 52) `static int add_static_lease(sd_dhcp_server *server, uint8_t i)`
  - `sd_dhcp_server_set_static_lease` (function, line 57) `return sd_dhcp_server_set_static_lease(
                        server,
                        &...`
  - `LLVMFuzzerTestOneInput` (function, line 65) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `assert` (function, line 23) `assert(server);`
  - `TAKE_PTR` (function, line 48) `TAKE_PTR(lease);`
  - `ELEMENTSOF` (function, line 62) `ELEMENTSOF(id), /* hostname= */ NULL);`
  - `fuzz_setup_logging` (function, line 75) `fuzz_setup_logging();`
  - `assert_se` (function, line 77) `assert_se(duped = memdup(data, size));`
- Depends on: `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/include/override/fcntl.h`, `src/include/override/net/if_arp.h`, `src/libsystemd-network/sd-dhcp-server.c`, `src/shared/rm-rf.h`

## src/libsystemd-network/fuzz-dhcp6-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_network_send_udp_socket` (function, line 14) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *server_address, const void *packe...`
  - `dhcp6_network_bind_udp_socket` (function, line 18) `int dhcp6_network_bind_udp_socket(int index, const struct in6_addr *local_address)`
  - `fuzz_client` (function, line 23) `static void fuzz_client(sd_dhcp6_client *client, const uint8_t *data, size_t size, DHCP6State state)`
  - `LLVMFuzzerTestOneInput` (function, line 67) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `assert_se` (function, line 20) `assert_se(socketpair(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC | SOCK_NONBLOCK, 0, test_dhcp_fd) >= 0);`
  - `TAKE_FD` (function, line 21) `return TAKE_FD(test_dhcp_fd[0]);`
  - `assert_not_reached` (function, line 53) `default: assert_not_reached();`
  - `dhcp6_client_send_message` (function, line 60) `dhcp6_client_send_message(client);`
  - `fuzz_setup_logging` (function, line 77) `fuzz_setup_logging();`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdlib.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-event.h`

## src/libsystemd-network/fuzz-lldp-rx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 17) `int lldp_network_bind_raw_socket(int ifindex)`
  - `LLVMFuzzerTestOneInput` (function, line 24) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 34) `fuzz_setup_logging();`
  - `assert_se` (function, line 36) `assert_se(sd_event_new(&e) == 0);`
- Depends on: `src/basic/fd-util.h`, `src/basic/memstream-util.h`, `src/fuzz/fuzz.h`, `src/include/override/sys/socket.h`, `src/libsystemd-network/lldp-network.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-lldp-rx.h`

## src/libsystemd-network/fuzz-ndisc-rs.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_with_sd_ndisc` (function, line 16) `static void test_with_sd_ndisc(const uint8_t *data, size_t size)`
  - `test_with_sd_radv` (function, line 36) `static void test_with_sd_radv(const uint8_t *data, size_t size)`
  - `test_with_icmp6_packet` (function, line 58) `static void test_with_icmp6_packet(const uint8_t *data, size_t size)`
  - `LLVMFuzzerTestOneInput` (function, line 85) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `assert_se` (function, line 23) `assert_se(sd_event_new(&e) >= 0);`
  - `TAKE_FD` (function, line 34) `TAKE_FD(test_fd[0]);`
  - `fuzz_setup_logging` (function, line 89) `fuzz_setup_logging();`
- Depends on: `src/basic/fd-util.h`, `src/basic/set.h`, `src/fuzz/fuzz.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-test-util.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-option.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ndisc.h`, `src/systemd/sd-radv.h`

## src/libsystemd-network/icmp6-packet.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `icmp6_packet_new` (function, line 13) `static ICMP6Packet* icmp6_packet_new(size_t size)`
  - `icmp6_packet_set_sender_address` (function, line 29) `int icmp6_packet_set_sender_address(ICMP6Packet *p, const struct in6_addr *addr)`
  - `icmp6_packet_get_sender_address` (function, line 40) `int icmp6_packet_get_sender_address(ICMP6Packet *p, struct in6_addr *ret)`
  - `icmp6_packet_get_timestamp` (function, line 51) `int icmp6_packet_get_timestamp(ICMP6Packet *p, clockid_t clock, usec_t *ret)`
  - `icmp6_packet_get_header` (function, line 65) `const struct icmp6_hdr* icmp6_packet_get_header(ICMP6Packet *p)`
  - `icmp6_packet_get_type` (function, line 74) `int icmp6_packet_get_type(ICMP6Packet *p)`
  - `icmp6_packet_verify` (function, line 82) `static int icmp6_packet_verify(ICMP6Packet *p)`
  - `icmp6_packet_receive` (function, line 98) `int icmp6_packet_receive(int fd, ICMP6Packet **ret)`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 11) `DEFINE_TRIVIAL_REF_UNREF_FUNC(ICMP6Packet, icmp6_packet, mfree);`
  - `assert` (function, line 31) `assert(p);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-util.h`

## src/libsystemd-network/icmp6-packet.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ICMP6Packet` (struct, line 9)
  - `n_ref` (type_alias, line 8) `typedef struct ICMP6Packet { unsigned n_ref;`
  - `icmp6_packet_ref` (function, line 18) `ICMP6Packet* icmp6_packet_ref(ICMP6Packet *p);`
  - `icmp6_packet_unref` (function, line 20) `ICMP6Packet* icmp6_packet_unref(ICMP6Packet *p);`
  - `icmp6_packet_set_sender_address` (function, line 26) `int icmp6_packet_set_sender_address(ICMP6Packet *p, const struct in6_addr *addr);`
  - `icmp6_packet_get_sender_address` (function, line 28) `int icmp6_packet_get_sender_address(ICMP6Packet *p, struct in6_addr *ret);`
  - `icmp6_packet_get_timestamp` (function, line 29) `int icmp6_packet_get_timestamp(ICMP6Packet *p, clockid_t clock, usec_t *ret);`
  - `icmp6_packet_get_header` (function, line 30) `const struct icmp6_hdr* icmp6_packet_get_header(ICMP6Packet *p);`
  - `icmp6_packet_get_type` (function, line 31) `int icmp6_packet_get_type(ICMP6Packet *p);`
  - `icmp6_packet_receive` (function, line 32) `int icmp6_packet_receive(int fd, ICMP6Packet **ret);`
  - `ICMP6_MAX_NORMAL_PAYLOAD_SIZE` (macro, line 25) `#define ICMP6_MAX_NORMAL_PAYLOAD_SIZE`
- Depends on: `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-rs.c`

## src/libsystemd-network/icmp6-test-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `icmp6_bind` (function, line 19) `int icmp6_bind(int ifindex, bool is_router)`
  - `icmp6_send` (function, line 26) `int icmp6_send(int fd, const struct in6_addr *dst, const struct iovec *iov, size_t n_iov)`
  - `icmp6_receive` (function, line 30) `int icmp6_receive(
                int fd,
                void *buffer,
                size_t s...`
  - `writev` (function, line 28) `return writev(fd, iov, n_iov);`
  - `assert_se` (function, line 37) `assert_se(read(fd, buffer, size) == (ssize_t) size);`
- Depends on: `src/basic/fd-util.h`, `src/basic/time-util.h`, `src/libsystemd-network/icmp6-test-util.h`, `src/libsystemd-network/icmp6-util.h`

## src/libsystemd-network/icmp6-test-util.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `test_fd` (variable, line 3) `extern int test_fd[2];`
- Imported by: `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/icmp6-test-util.c`, `src/libsystemd-network/test-ndisc-ra.c`, `src/libsystemd-network/test-ndisc-rs.c`

## src/libsystemd-network/icmp6-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `icmp6_bind` (function, line 16) `int icmp6_bind(int ifindex, bool is_router)`
  - `icmp6_send` (function, line 85) `int icmp6_send(int fd, const struct in6_addr *dst, const struct iovec *iov, size_t n_iov)`
  - `icmp6_receive` (function, line 105) `int icmp6_receive(
                int fd,
                void *buffer,
                size_t s...`
  - `assert` (function, line 22) `assert(ifindex > 0);`
  - `ICMP6_FILTER_SETBLOCKALL` (function, line 24) `ICMP6_FILTER_SETBLOCKALL(&filter);`
  - `ICMP6_FILTER_SETPASS` (function, line 31) `ICMP6_FILTER_SETPASS(ND_ROUTER_SOLICIT, &filter);`
  - `TAKE_FD` (function, line 82) `return TAKE_FD(s);`
- Depends on: `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/socket-util.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/network-common.h`

## src/libsystemd-network/icmp6-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `icmp6_bind` (function, line 23) `int icmp6_bind(int ifindex, bool is_router);`
  - `icmp6_send` (function, line 25) `int icmp6_send(int fd, const struct in6_addr *dst, const struct iovec *iov, size_t n_iov);`
  - `icmp6_receive` (function, line 26) `int icmp6_receive( int fd, void *buffer, size_t size, struct in6_addr *ret_sender, triple_timestamp *ret_timestamp);`
  - `IN6_ADDR_ALL_ROUTERS_MULTICAST` (macro, line 11) `#define IN6_ADDR_ALL_ROUTERS_MULTICAST`
  - `IN6_ADDR_ALL_NODES_MULTICAST` (macro, line 17) `#define IN6_ADDR_ALL_NODES_MULTICAST`
- Depends on: `src/include/override/netinet/in.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/icmp6-test-util.c`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-send.c`

## src/libsystemd-network/lldp-neighbor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_neighbor_id_hash_func` (function, line 16) `static void lldp_neighbor_id_hash_func(const LLDPNeighborID *id, struct siphash *state)`
  - `lldp_neighbor_id_compare_func` (function, line 26) `int lldp_neighbor_id_compare_func(const LLDPNeighborID *x, const LLDPNeighborID *y)`
  - `lldp_neighbor_prioq_compare_func` (function, line 42) `int lldp_neighbor_prioq_compare_func(const sd_lldp_neighbor *x, const sd_lldp_neighbor *y)`
  - `sd_lldp_neighbor_ref` (function, line 49) `sd_lldp_neighbor *sd_lldp_neighbor_ref(sd_lldp_neighbor *n)`
  - `lldp_neighbor_free` (function, line 59) `static sd_lldp_neighbor *lldp_neighbor_free(sd_lldp_neighbor *n)`
  - `sd_lldp_neighbor_unref` (function, line 74) `sd_lldp_neighbor *sd_lldp_neighbor_unref(sd_lldp_neighbor *n)`
  - `lldp_neighbor_unlink` (function, line 91) `sd_lldp_neighbor *lldp_neighbor_unlink(sd_lldp_neighbor *n)`
  - `lldp_neighbor_new` (function, line 117) `sd_lldp_neighbor *lldp_neighbor_new(size_t raw_size)`
  - `parse_string` (function, line 133) `static int parse_string(sd_lldp_rx *lldp_rx, char **s, const void *q, size_t n)`
  - `lldp_neighbor_parse` (function, line 168) `int lldp_neighbor_parse(sd_lldp_neighbor *n)`
  - `lldp_neighbor_start_ttl` (function, line 342) `void lldp_neighbor_start_ttl(sd_lldp_neighbor *n)`
  - `lldp_neighbor_equal` (function, line 361) `bool lldp_neighbor_equal(const sd_lldp_neighbor *a, const sd_lldp_neighbor *b)`
  - `sd_lldp_neighbor_get_source_address` (function, line 374) `int sd_lldp_neighbor_get_source_address(sd_lldp_neighbor *n, struct ether_addr* address)`
  - `sd_lldp_neighbor_get_destination_address` (function, line 382) `int sd_lldp_neighbor_get_destination_address(sd_lldp_neighbor *n, struct ether_addr* address)`
  - `sd_lldp_neighbor_get_chassis_id` (function, line 390) `int sd_lldp_neighbor_get_chassis_id(sd_lldp_neighbor *n, uint8_t *type, const void **ret, size_t ...`
  - `format_mac_address` (function, line 405) `static int format_mac_address(const void *data, size_t sz, char **ret)`
  - `format_network_address` (function, line 424) `static int format_network_address(const void *data, size_t sz, char **ret)`
  - `sd_lldp_neighbor_get_chassis_id_as_string` (function, line 443) `int sd_lldp_neighbor_get_chassis_id_as_string(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_port_id` (function, line 499) `int sd_lldp_neighbor_get_port_id(sd_lldp_neighbor *n, uint8_t *type, const void **ret, size_t *size)`
  - `sd_lldp_neighbor_get_port_id_as_string` (function, line 514) `int sd_lldp_neighbor_get_port_id_as_string(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_ttl` (function, line 569) `int sd_lldp_neighbor_get_ttl(sd_lldp_neighbor *n, uint16_t *ret_sec)`
  - `sd_lldp_neighbor_get_system_name` (function, line 577) `int sd_lldp_neighbor_get_system_name(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_system_description` (function, line 588) `int sd_lldp_neighbor_get_system_description(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_port_description` (function, line 599) `int sd_lldp_neighbor_get_port_description(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_mud_url` (function, line 610) `int sd_lldp_neighbor_get_mud_url(sd_lldp_neighbor *n, const char **ret)`
  - `sd_lldp_neighbor_get_system_capabilities` (function, line 621) `int sd_lldp_neighbor_get_system_capabilities(sd_lldp_neighbor *n, uint16_t *ret)`
  - `sd_lldp_neighbor_get_enabled_capabilities` (function, line 632) `int sd_lldp_neighbor_get_enabled_capabilities(sd_lldp_neighbor *n, uint16_t *ret)`
  - `sd_lldp_neighbor_get_port_vlan_id` (function, line 643) `int sd_lldp_neighbor_get_port_vlan_id(sd_lldp_neighbor *n, uint16_t *ret)`
  - `sd_lldp_neighbor_tlv_rewind` (function, line 654) `int sd_lldp_neighbor_tlv_rewind(sd_lldp_neighbor *n)`
  - `sd_lldp_neighbor_tlv_next` (function, line 663) `int sd_lldp_neighbor_tlv_next(sd_lldp_neighbor *n)`
  - `sd_lldp_neighbor_tlv_get_type` (function, line 682) `int sd_lldp_neighbor_tlv_get_type(sd_lldp_neighbor *n, uint8_t *type)`
  - `sd_lldp_neighbor_tlv_is_type` (function, line 696) `int sd_lldp_neighbor_tlv_is_type(sd_lldp_neighbor *n, uint8_t type)`
  - `sd_lldp_neighbor_tlv_get_oui` (function, line 709) `int sd_lldp_neighbor_tlv_get_oui(sd_lldp_neighbor *n, uint8_t oui[static 3], uint8_t *subtype)`
  - `sd_lldp_neighbor_tlv_is_oui` (function, line 738) `int sd_lldp_neighbor_tlv_is_oui(sd_lldp_neighbor *n, const uint8_t oui[static 3], uint8_t subtype)`
  - `sd_lldp_neighbor_tlv_get_raw` (function, line 751) `int sd_lldp_neighbor_tlv_get_raw(sd_lldp_neighbor *n, const void **ret, size_t *size)`
  - `sd_lldp_neighbor_get_timestamp` (function, line 773) `int sd_lldp_neighbor_get_timestamp(sd_lldp_neighbor *n, clockid_t clock, uint64_t *ret)`
  - `lldp_neighbor_build_json` (function, line 786) `int lldp_neighbor_build_json(sd_lldp_neighbor *n, sd_json_variant **ret)`
  - `assert` (function, line 18) `assert(id);`
  - `siphash24_compress_safe` (function, line 20) `siphash24_compress_safe(id->chassis_id, id->chassis_id_size, state);`
  - `siphash24_compress_typesafe` (function, line 22) `siphash24_compress_typesafe(id->chassis_id_size, state);`
  - `memcmp_nn` (function, line 30) `return memcmp_nn(x->chassis_id, x->chassis_id_size, y->chassis_id, y->chassis_id_size) ?: memcmp_nn(x->port_id, x->port_id_size, y->port_id, y->port_id_size);`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 34) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( lldp_neighbor_hash_ops, LLDPNeighborID, lldp_neighbor_id_hash_func, lldp_neighbor_id_compare_func, sd_lldp_neighbor, lldp_neighbor_unlink);`
  - `CMP` (function, line 46) `return CMP(x->until, y->until);`
  - `free` (function, line 63) `free(n->id.port_id);`
  - `mfree` (function, line 72) `return mfree(n);`
  - `hashmap_clear` (function, line 103) `* because we are used as destructor call for hashmap_clear() and thus sometimes are called to de-register * ourselves from the hashtable and sometimes are called after we already are de-registered. */`
  - `assert_se` (function, line 107) `assert_se(prioq_remove(n->lldp_rx->neighbor_by_expiry, n, &n->prioq_idx) >= 0);`
  - `log_lldp_rx` (function, line 142) `log_lldp_rx(lldp_rx, "Found duplicate string, ignoring field.");`
  - `free_and_replace` (function, line 163) `free_and_replace(*s, k);`
  - `memcpy` (function, line 180) `memcpy(&h, LLDP_NEIGHBOR_RAW(n), sizeof(h));`
  - `assert_return` (function, line 376) `assert_return(n, -EINVAL);`
  - `sd_json_buildo` (function, line 806) `return sd_json_buildo( ret, JSON_BUILD_PAIR_STRING_NON_EMPTY("ChassisID", chassis_id), SD_JSON_BUILD_PAIR_BYTE_ARRAY("RawChassisID", n->id.chassis_id, n->id.chassis_id_size), JSON_BUILD_PAIR_STRING_NO`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/prioq.h`, `src/basic/siphash24.h`, `src/basic/unaligned.h`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd/sd-json/json-util.h`

## src/libsystemd-network/lldp-neighbor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LLDPNeighborID` (struct, line 12)
  - `sd_lldp_neighbor` (struct, line 21)
  - `LLDP_NEIGHBOR_RAW` (function, line 62) `static inline void *LLDP_NEIGHBOR_RAW(const sd_lldp_neighbor *n)`
  - `LLDP_NEIGHBOR_TLV_TYPE` (function, line 66) `static inline uint8_t LLDP_NEIGHBOR_TLV_TYPE(const sd_lldp_neighbor *n)`
  - `LLDP_NEIGHBOR_TLV_LENGTH` (function, line 70) `static inline size_t LLDP_NEIGHBOR_TLV_LENGTH(const sd_lldp_neighbor *n)`
  - `LLDP_NEIGHBOR_TLV_DATA` (function, line 77) `static inline void* LLDP_NEIGHBOR_TLV_DATA(const sd_lldp_neighbor *n)`
  - `lldp_neighbor_id_compare_func` (function, line 83) `int lldp_neighbor_id_compare_func(const LLDPNeighborID *x, const LLDPNeighborID *y);`
  - `lldp_neighbor_prioq_compare_func` (function, line 84) `int lldp_neighbor_prioq_compare_func(const sd_lldp_neighbor *x, const sd_lldp_neighbor *y);`
  - `lldp_neighbor_unlink` (function, line 85) `sd_lldp_neighbor *lldp_neighbor_unlink(sd_lldp_neighbor *n);`
  - `lldp_neighbor_new` (function, line 87) `sd_lldp_neighbor *lldp_neighbor_new(size_t raw_size);`
  - `lldp_neighbor_parse` (function, line 88) `int lldp_neighbor_parse(sd_lldp_neighbor *n);`
  - `lldp_neighbor_start_ttl` (function, line 89) `void lldp_neighbor_start_ttl(sd_lldp_neighbor *n);`
  - `lldp_neighbor_equal` (function, line 90) `bool lldp_neighbor_equal(const sd_lldp_neighbor *a, const sd_lldp_neighbor *b);`
  - `lldp_neighbor_build_json` (function, line 91) `int lldp_neighbor_build_json(sd_lldp_neighbor *n, sd_json_variant **ret);`
  - `lldp_neighbor_hash_ops` (variable, line 81) `extern const struct hash_ops lldp_neighbor_hash_ops;`
- Depends on: `src/basic/memory-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-lldp-rx.h`
- Imported by: `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/test-lldp-rx.c`

## src/libsystemd-network/lldp-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 8) `int lldp_network_bind_raw_socket(int ifindex)`
  - `assert` (function, line 39) `assert(ifindex > 0);`
  - `htobe16` (function, line 43) `htobe16(ETH_P_LLDP));`
  - `TAKE_FD` (function, line 66) `return TAKE_FD(fd);`
- Depends on: `src/basic/fd-util.h`, `src/basic/socket-util.h`, `src/include/uapi/linux/filter.h`, `src/libsystemd-network/lldp-network.h`

## src/libsystemd-network/lldp-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 3) `int lldp_network_bind_raw_socket(int ifindex);`
- Imported by: `src/libsystemd-network/fuzz-lldp-rx.c`, `src/libsystemd-network/lldp-network.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/test-lldp-rx.c`

## src/libsystemd-network/lldp-rx-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_lldp_rx` (struct, line 11)
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 35) `DECLARE_STRING_TABLE_LOOKUP(lldp_rx_event, sd_lldp_rx_event_t);`
  - `lldp_rx_build_neighbors_json` (function, line 37) `int lldp_rx_build_neighbors_json(sd_lldp_rx *lldp_rx, sd_json_variant **ret);`
  - `log_lldp_rx_errno` (macro, line 39) `#define log_lldp_rx_errno(lldp_rx, error, fmt, ...)`
  - `log_lldp_rx` (macro, line 45) `#define log_lldp_rx(lldp_rx, fmt, ...)`
- Depends on: `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-lldp-rx.h`
- Imported by: `src/libsystemd-network/fuzz-lldp-rx.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/network/networkd-manager-varlink.c`, `src/network/test-network-tables.c`

## src/libsystemd-network/ndisc-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc` (struct, line 22)
  - `n_ref` (type_alias, line 21) `typedef struct sd_ndisc { unsigned n_ref;`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 44) `DECLARE_STRING_TABLE_LOOKUP(ndisc_event, sd_ndisc_event_t);`
  - `NDISC_ROUTER_SOLICITATION_INTERVAL` (macro, line 17) `#define NDISC_ROUTER_SOLICITATION_INTERVAL`
  - `NDISC_MAX_ROUTER_SOLICITATION_INTERVAL` (macro, line 19) `#define NDISC_MAX_ROUTER_SOLICITATION_INTERVAL`
  - `NDISC_MAX_ROUTER_SOLICITATIONS` (macro, line 20) `#define NDISC_MAX_ROUTER_SOLICITATIONS`
  - `log_ndisc_errno` (macro, line 46) `#define log_ndisc_errno(ndisc, error, fmt, ...)`
  - `log_ndisc` (macro, line 52) `#define log_ndisc(ndisc, fmt, ...)`
- Depends on: `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ndisc.h`
- Imported by: `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/network/test-network-tables.c`

## src/libsystemd-network/ndisc-neighbor-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_neighbor` (struct, line 8)
  - `n_ref` (type_alias, line 7) `typedef struct sd_ndisc_neighbor { unsigned n_ref;`
  - `ndisc_neighbor_new` (function, line 18) `sd_ndisc_neighbor* ndisc_neighbor_new(ICMP6Packet *packet);`
  - `ndisc_neighbor_parse` (function, line 20) `int ndisc_neighbor_parse(sd_ndisc *nd, sd_ndisc_neighbor *na);`
- Depends on: `src/include/uapi/linux/in6.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc.c`

## src/libsystemd-network/ndisc-option.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_option_parse` (function, line 31) `int ndisc_option_parse(
                ICMP6Packet *p,
                size_t offset,
          ...`
  - `ndisc_option_new` (function, line 68) `static sd_ndisc_option* ndisc_option_new(uint8_t type, size_t offset)`
  - `ndisc_raw_done` (function, line 80) `static void ndisc_raw_done(sd_ndisc_raw *raw)`
  - `ndisc_rdnss_done` (function, line 87) `static void ndisc_rdnss_done(sd_ndisc_rdnss *rdnss)`
  - `ndisc_dnssl_done` (function, line 94) `static void ndisc_dnssl_done(sd_ndisc_dnssl *dnssl)`
  - `ndisc_dnr_done` (function, line 101) `static void ndisc_dnr_done(sd_ndisc_dnr *dnr)`
  - `ndisc_option_free` (function, line 108) `sd_ndisc_option* ndisc_option_free(sd_ndisc_option *option)`
  - `ndisc_option_compare_func` (function, line 137) `static int ndisc_option_compare_func(const sd_ndisc_option *x, const sd_ndisc_option *y)`
  - `ndisc_option_hash_func` (function, line 189) `static void ndisc_option_hash_func(const sd_ndisc_option *option, struct siphash *state)`
  - `ndisc_option_consume` (function, line 236) `static int ndisc_option_consume(Set **options, sd_ndisc_option *p)`
  - `ndisc_option_build_raw` (function, line 248) `static int ndisc_option_build_raw(const sd_ndisc_option *option, uint8_t **ret)`
  - `ndisc_option_add_link_layer_address` (function, line 261) `int ndisc_option_add_link_layer_address(Set **options, uint8_t type, size_t offset, const struct ...`
  - `ndisc_option_parse_link_layer_address` (function, line 292) `static int ndisc_option_parse_link_layer_address(Set **options, size_t offset, size_t len, const ...`
  - `ndisc_option_build_link_layer_address` (function, line 311) `static int ndisc_option_build_link_layer_address(const sd_ndisc_option *option, uint8_t **ret)`
  - `ndisc_option_add_prefix_internal` (function, line 330) `int ndisc_option_add_prefix_internal(
                Set **options,
                size_t offse...`
  - `ndisc_option_parse_prefix` (function, line 397) `static int ndisc_option_parse_prefix(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_prefix` (function, line 421) `static int ndisc_option_build_prefix(const sd_ndisc_option *option, usec_t timestamp, uint8_t **ret)`
  - `ndisc_option_add_redirected_header` (function, line 452) `int ndisc_option_add_redirected_header(Set **options, size_t offset, const struct ip6_hdr *hdr)`
  - `ndisc_option_parse_redirected_header` (function, line 479) `static int ndisc_option_parse_redirected_header(Set **options, size_t offset, size_t len, const u...`
  - `ndisc_option_build_redirected_header` (function, line 492) `static int ndisc_option_build_redirected_header(const sd_ndisc_option *option, uint8_t **ret)`
  - `ndisc_option_add_mtu` (function, line 518) `int ndisc_option_add_mtu(Set **options, size_t offset, uint32_t mtu)`
  - `ndisc_option_parse_mtu` (function, line 542) `static int ndisc_option_parse_mtu(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_mtu` (function, line 556) `static int ndisc_option_build_mtu(const sd_ndisc_option *option, uint8_t **ret)`
  - `ndisc_option_add_home_agent_internal` (function, line 577) `int ndisc_option_add_home_agent_internal(
                Set **options,
                size_t o...`
  - `ndisc_option_parse_home_agent` (function, line 615) `static int ndisc_option_parse_home_agent(Set **options, size_t offset, size_t len, const uint8_t ...`
  - `ndisc_option_build_home_agent` (function, line 632) `static int ndisc_option_build_home_agent(const sd_ndisc_option *option, usec_t timestamp, uint8_t...`
  - `ndisc_option_add_route_internal` (function, line 657) `int ndisc_option_add_route_internal(
                Set **options,
                size_t offset...`
  - `ndisc_option_parse_route` (function, line 715) `static int ndisc_option_parse_route(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_route` (function, line 742) `static int ndisc_option_build_route(const sd_ndisc_option *option, usec_t timestamp, uint8_t **ret)`
  - `ndisc_option_add_rdnss_internal` (function, line 767) `int ndisc_option_add_rdnss_internal(
                Set **options,
                size_t offset...`
  - `ndisc_option_parse_rdnss` (function, line 799) `static int ndisc_option_parse_rdnss(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_rdnss` (function, line 815) `static int ndisc_option_build_rdnss(const sd_ndisc_option *option, usec_t timestamp, uint8_t **ret)`
  - `ndisc_option_add_flags_extension` (function, line 839) `int ndisc_option_add_flags_extension(Set **options, size_t offset, uint64_t flags)`
  - `ndisc_option_parse_flags_extension` (function, line 863) `static int ndisc_option_parse_flags_extension(Set **options, size_t offset, size_t len, const uin...`
  - `ndisc_option_build_flags_extension` (function, line 877) `static int ndisc_option_build_flags_extension(const sd_ndisc_option *option, uint8_t **ret)`
  - `ndisc_option_add_dnssl_internal` (function, line 894) `int ndisc_option_add_dnssl_internal(
                Set **options,
                size_t offset...`
  - `STRV_FOREACH` (function, line 908) `STRV_FOREACH(s, domains)`
  - `ndisc_option_parse_dnssl` (function, line 934) `static int ndisc_option_parse_dnssl(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_dnssl` (function, line 1005) `static int ndisc_option_build_dnssl(const sd_ndisc_option *option, usec_t timestamp, uint8_t **ret)`
  - `STRV_FOREACH` (function, line 1033) `STRV_FOREACH(s, option->dnssl.domains)`
  - `ndisc_option_add_captive_portal` (function, line 1049) `int ndisc_option_add_captive_portal(Set **options, size_t offset, const char *portal)`
  - `ndisc_option_parse_captive_portal` (function, line 1079) `static int ndisc_option_parse_captive_portal(Set **options, size_t offset, size_t len, const uint...`
  - `ndisc_option_build_captive_portal` (function, line 1105) `static int ndisc_option_build_captive_portal(const sd_ndisc_option *option, uint8_t **ret)`
  - `pref64_prefix_length_to_plc` (function, line 1138) `int pref64_prefix_length_to_plc(uint8_t prefixlen, uint8_t *ret)`
  - `pref64_lifetime_and_plc_parse` (function, line 1149) `static int pref64_lifetime_and_plc_parse(uint16_t lifetime_and_plc, uint8_t *ret_prefixlen, usec_...`
  - `ndisc_option_add_prefix64_internal` (function, line 1161) `int ndisc_option_add_prefix64_internal(
                Set **options,
                size_t off...`
  - `ndisc_option_parse_prefix64` (function, line 1214) `static int ndisc_option_parse_prefix64(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_option_build_prefix64` (function, line 1239) `static int ndisc_option_build_prefix64(const sd_ndisc_option *option, usec_t timestamp, uint8_t *...`
  - `ndisc_option_add_encrypted_dns_internal` (function, line 1268) `int ndisc_option_add_encrypted_dns_internal(
                Set **options,
                size_...`
  - `ndisc_get_dns_name` (function, line 1289) `static int ndisc_get_dns_name(const uint8_t *optval, size_t optlen, char **ret)`
  - `ndisc_option_parse_encrypted_dns` (function, line 1306) `static int ndisc_option_parse_encrypted_dns(Set **options, size_t offset, size_t len, const uint8...`
  - `ndisc_option_build_encrypted_dns` (function, line 1414) `static int ndisc_option_build_encrypted_dns(const sd_ndisc_option *option, usec_t timestamp, uint...`
  - `FOREACH_ARRAY` (function, line 1474) `FOREACH_ARRAY(addr, res->addrs, res->n_addrs)`
  - `STRV_FOREACH` (function, line 1501) `STRV_FOREACH(alpn, alpns)`
  - `ndisc_option_parse_default` (function, line 1550) `static int ndisc_option_parse_default(Set **options, size_t offset, size_t len, const uint8_t *opt)`
  - `ndisc_header_size` (function, line 1562) `static int ndisc_header_size(uint8_t icmp6_type)`
  - `ndisc_parse_options` (function, line 1579) `int ndisc_parse_options(ICMP6Packet *packet, Set **ret_options)`
  - `ndisc_option_get` (function, line 1673) `sd_ndisc_option* ndisc_option_get(Set *options, const sd_ndisc_option *p)`
  - `ndisc_option_get_by_type` (function, line 1677) `sd_ndisc_option* ndisc_option_get_by_type(Set *options, uint8_t type)`
  - `ndisc_option_get` (function, line 1679) `return ndisc_option_get(options, &(const sd_ndisc_option)`
  - `ndisc_option_get_mac` (function, line 1681) `int ndisc_option_get_mac(Set *options, uint8_t type, struct ether_addr *ret)`
  - `ndisc_option_remove` (function, line 1693) `void ndisc_option_remove(Set *options, const sd_ndisc_option *p)`
  - `ndisc_send` (function, line 1697) `int ndisc_send(int fd, const struct in6_addr *dst, const struct icmp6_hdr *hdr, Set *options, use...`
  - `FOREACH_ARRAY` (function, line 1729) `FOREACH_ARRAY(p, list, n)`
  - `assert` (function, line 38) `assert(p);`
  - `assert_cc` (function, line 49) `assert_cc(alignof(struct nd_opt_hdr) == 1);`
  - `free` (function, line 84) `free(raw->bytes);`
  - `strv_free` (function, line 98) `strv_free(dnssl->domains);`
  - `sd_dns_resolver_unref` (function, line 105) `sd_dns_resolver_unref(dnr->resolver);`
  - `mfree` (function, line 134) `return mfree(option);`
  - `memcmp_nn` (function, line 149) `case 0: return memcmp_nn(x->raw.bytes, x->raw.length, y->raw.bytes, y->raw.length);`
  - `memcmp` (function, line 167) `return memcmp(&x->prefix.address, &y->prefix.address, sizeof(struct in6_addr));`
  - `trivial_compare_func` (function, line 186) `return trivial_compare_func(x, y);`
  - `siphash24_compress_typesafe` (function, line 193) `siphash24_compress_typesafe(option->type, state);`
  - `siphash24_compress` (function, line 197) `case 0: siphash24_compress(option->raw.bytes, option->raw.length, state);`
  - `trivial_hash_func` (function, line 224) `default: trivial_hash_func(option, state);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 229) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( ndisc_option_hash_ops, sd_ndisc_option, ndisc_option_hash_func, ndisc_option_compare_func, ndisc_option_free);`
  - `set_ensure_consume` (function, line 245) `return set_ensure_consume(options, &ndisc_option_hash_ops, p);`
  - `ndisc_option_remove_by_type` (function, line 267) `ndisc_option_remove_by_type(*options, type);`
  - `memcpy` (function, line 304) `memcpy(&mac, opt + 2, sizeof(struct ether_addr));`
  - `in6_addr_mask` (function, line 349) `in6_addr_mask(&addr, prefixlen);`
  - `ndisc_option_add_prefix` (function, line 416) `return ndisc_option_add_prefix(options, offset, flags, pi->nd_opt_pi_prefix_len, &pi->nd_opt_pi_prefix, valid, pref);`
  - `usec_sub_unsigned` (function, line 434) `usec_sub_unsigned(option->prefix.valid_until, timestamp));`
  - `ndisc_option_add_home_agent` (function, line 626) `return ndisc_option_add_home_agent( options, offset, be16toh(p->nd_opt_home_agent_info_preference), be16_sec_to_usec(p->nd_opt_home_agent_info_lifetime, /* max_as_infinity= */ false));`
  - `memcpy_safe` (function, line 737) `memcpy_safe(&prefix, opt + 8, len - 8);`
  - `ndisc_option_add_route` (function, line 739) `return ndisc_option_add_route(options, offset, preference, prefixlen, &prefix, lifetime);`
  - `ndisc_option_add_rdnss` (function, line 812) `return ndisc_option_add_rdnss(options, offset, n_addrs, (const struct in6_addr*) (opt + 8), lifetime);`
  - `unaligned_write_be64` (function, line 886) `unaligned_write_be64(buf, (option->extended_flags & UINT64_C(0x00ffffffffffff00)) << 8);`
  - `ndisc_option_add_dnssl` (function, line 1002) `return ndisc_option_add_dnssl(options, offset, l, lifetime);`
  - `memzero` (function, line 1043) `memzero(p, remaining);`
  - `free_and_strdup` (function, line 1063) `return free_and_strdup(&p->captive_portal, portal);`
  - `ndisc_option_add_prefix64` (function, line 1236) `return ndisc_option_add_prefix64(options, offset, prefixlen, &prefix, lifetime);`
  - `unaligned_write_be16` (function, line 1262) `unaligned_write_be16(buf + 2, lifetime | code);`
  - `ndisc_option_add_encrypted_dns` (function, line 1411) `return ndisc_option_add_encrypted_dns(options, offset, new_res, lifetime);`
  - `dns_resolver_transports_to_strv` (function, line 1484) `dns_resolver_transports_to_strv(res->transports, &alpns);`
  - `set_get` (function, line 1675) `return set_get(options, ASSERT_PTR(p));`
  - `CLEANUP_ARRAY` (function, line 1713) `CLEANUP_ARRAY(iov, n_iov, iovec_array_free);`
  - `TAKE_PTR` (function, line 1797) `TAKE_PTR(buf);`
  - `icmp6_send` (function, line 1799) `return icmp6_send(fd, dst, iov, n_iov);`
  - `MAX_OPTIONS` (macro, line 30) `#define MAX_OPTIONS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/ether-addr-util.h`, `src/basic/hash-funcs.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/network-common.h`, `src/shared/dns-domain.h`, `src/shared/dns-packet.h`, `src/systemd/sd-ndisc-protocol.h`

## src/libsystemd-network/ndisc-option.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_raw` (struct, line 12)
  - `sd_ndisc_prefix` (struct, line 18)
  - `sd_ndisc_home_agent` (struct, line 29)
  - `sd_ndisc_route` (struct, line 35)
  - `sd_ndisc_rdnss` (struct, line 43)
  - `sd_ndisc_dnssl` (struct, line 50)
  - `sd_ndisc_prefix64` (struct, line 56)
  - `sd_ndisc_dnr` (struct, line 63)
  - `sd_ndisc_option` (struct, line 69)
  - `nd_opt_prefix64_info` (struct, line 107)
  - `PrefixLengthCode` (enum, line 95)
  - `flags` (type_alias, line 18) `typedef struct sd_ndisc_prefix { uint8_t flags;`
  - `preference` (type_alias, line 28) `typedef struct sd_ndisc_home_agent { uint16_t preference;`
  - `preference` (type_alias, line 34) `typedef struct sd_ndisc_route { uint8_t preference;`
  - `n_addresses` (type_alias, line 42) `typedef struct sd_ndisc_rdnss { size_t n_addresses;`
  - `prefixlen` (type_alias, line 55) `typedef struct sd_ndisc_prefix64 { uint8_t prefixlen;`
  - `type` (type_alias, line 68) `typedef struct sd_ndisc_option { uint8_t type;`
  - `ndisc_option_remove_by_type` (function, line 132) `static inline void ndisc_option_remove_by_type(Set *options, uint8_t type)`
  - `ndisc_option_remove` (function, line 133) `ndisc_option_remove(options, &(const sd_ndisc_option)`
  - `ndisc_option_set_link_layer_address` (function, line 141) `static inline int ndisc_option_set_link_layer_address(
                Set **options,
           ...`
  - `ndisc_option_add_prefix` (function, line 157) `static inline int ndisc_option_add_prefix(
                Set **options,
                size_t ...`
  - `ndisc_option_set_prefix` (function, line 169) `static inline int ndisc_option_set_prefix(
                Set **options,
                uint8_t...`
  - `ndisc_option_set_mtu` (function, line 190) `static inline int ndisc_option_set_mtu(
                Set **options,
                uint32_t mtu)`
  - `ndisc_option_add_home_agent` (function, line 201) `static inline int ndisc_option_add_home_agent(
                Set **options,
                siz...`
  - `ndisc_option_set_home_agent` (function, line 208) `static inline int ndisc_option_set_home_agent(
                Set **options,
                uin...`
  - `ndisc_option_add_route` (function, line 223) `static inline int ndisc_option_add_route(
                Set **options,
                size_t o...`
  - `ndisc_option_set_route` (function, line 232) `static inline int ndisc_option_set_route(
                Set **options,
                uint8_t ...`
  - `ndisc_option_add_rdnss` (function, line 248) `static inline int ndisc_option_add_rdnss(
                Set **options,
                size_t o...`
  - `ndisc_option_set_rdnss` (function, line 256) `static inline int ndisc_option_set_rdnss(
                Set **options,
                size_t n...`
  - `ndisc_option_add_dnssl` (function, line 274) `static inline int ndisc_option_add_dnssl(
                Set **options,
                size_t o...`
  - `ndisc_option_set_dnssl` (function, line 281) `static inline int ndisc_option_set_dnssl(
                Set **options,
                char * c...`
  - `ndisc_option_set_captive_portal` (function, line 292) `static inline int ndisc_option_set_captive_portal(
                Set **options,
               ...`
  - `ndisc_option_add_prefix64` (function, line 304) `static inline int ndisc_option_add_prefix64(
                Set **options,
                size_...`
  - `ndisc_option_set_prefix64` (function, line 312) `static inline int ndisc_option_set_prefix64(
                Set **options,
                uint8...`
  - `ndisc_option_add_encrypted_dns` (function, line 327) `static inline int ndisc_option_add_encrypted_dns(
                Set **options,
                ...`
  - `ndisc_option_set_encrypted_dns` (function, line 334) `static inline int ndisc_option_set_encrypted_dns(
                Set **options,
                ...`
  - `pref64_prefix_length_to_plc` (function, line 113) `int pref64_prefix_length_to_plc(uint8_t prefixlen, uint8_t *ret);`
  - `ndisc_option_free` (function, line 115) `sd_ndisc_option* ndisc_option_free(sd_ndisc_option *option);`
  - `ndisc_option_parse` (function, line 117) `int ndisc_option_parse( ICMP6Packet *p, size_t offset, uint8_t *ret_type, size_t *ret_len, const uint8_t **ret_opt);`
  - `ndisc_parse_options` (function, line 124) `int ndisc_parse_options(ICMP6Packet *p, Set **ret_options);`
  - `ndisc_option_get` (function, line 126) `sd_ndisc_option* ndisc_option_get(Set *options, const sd_ndisc_option *p);`
  - `ndisc_option_get_by_type` (function, line 128) `sd_ndisc_option* ndisc_option_get_by_type(Set *options, uint8_t type);`
  - `ndisc_option_get_mac` (function, line 129) `int ndisc_option_get_mac(Set *options, uint8_t type, struct ether_addr *ret);`
  - `ndisc_option_add_link_layer_address` (function, line 135) `int ndisc_option_add_link_layer_address( Set **options, uint8_t type, size_t offset, const struct ether_addr *mac);`
  - `ndisc_option_add_prefix_internal` (function, line 147) `int ndisc_option_add_prefix_internal( Set **options, size_t offset, uint8_t flags, uint8_t prefixlen, const struct in6_addr *address, usec_t valid_lifetime, usec_t preferred_lifetime, usec_t valid_unt`
  - `ndisc_option_add_redirected_header` (function, line 182) `int ndisc_option_add_redirected_header( Set **options, size_t offset, const struct ip6_hdr *hdr);`
  - `ndisc_option_add_mtu` (function, line 186) `int ndisc_option_add_mtu( Set **options, size_t offset, uint32_t mtu);`
  - `ndisc_option_add_home_agent_internal` (function, line 195) `int ndisc_option_add_home_agent_internal( Set **options, size_t offset, uint16_t preference, usec_t lifetime, usec_t valid_until);`
  - `ndisc_option_add_route_internal` (function, line 215) `int ndisc_option_add_route_internal( Set **options, size_t offset, uint8_t preference, uint8_t prefixlen, const struct in6_addr *prefix, usec_t lifetime, usec_t valid_until);`
  - `ndisc_option_add_rdnss_internal` (function, line 241) `int ndisc_option_add_rdnss_internal( Set **options, size_t offset, size_t n_addresses, const struct in6_addr *addresses, usec_t lifetime, usec_t valid_until);`
  - `ndisc_option_add_flags_extension` (function, line 264) `int ndisc_option_add_flags_extension( Set **options, size_t offset, uint64_t flags);`
  - `ndisc_option_add_dnssl_internal` (function, line 268) `int ndisc_option_add_dnssl_internal( Set **options, size_t offset, char * const *domains, usec_t lifetime, usec_t valid_until);`
  - `ndisc_option_add_captive_portal` (function, line 288) `int ndisc_option_add_captive_portal( Set **options, size_t offset, const char *portal);`
  - `ndisc_option_add_prefix64_internal` (function, line 297) `int ndisc_option_add_prefix64_internal( Set **options, size_t offset, uint8_t prefixlen, const struct in6_addr *prefix, usec_t lifetime, usec_t valid_until);`
  - `ndisc_option_add_encrypted_dns_internal` (function, line 320) `int ndisc_option_add_encrypted_dns_internal( Set **options, size_t offset, sd_dns_resolver *res, usec_t lifetime, usec_t valid_until);`
  - `ndisc_send` (function, line 342) `int ndisc_send(int fd, const struct in6_addr *dst, const struct icmp6_hdr *hdr, Set *options, usec_t timestamp);`
  - `PREF64_SCALED_LIFETIME_MASK` (macro, line 91) `#define PREF64_SCALED_LIFETIME_MASK`
  - `PREF64_PLC_MASK` (macro, line 92) `#define PREF64_PLC_MASK`
  - `PREF64_MAX_LIFETIME_USEC` (macro, line 93) `#define PREF64_MAX_LIFETIME_USEC`
- Depends on: `src/basic/time-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-dns-resolver.h`
- Imported by: `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/network/networkd-radv.h`

## src/libsystemd-network/ndisc-redirect-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_redirect` (struct, line 8)
  - `n_ref` (type_alias, line 7) `typedef struct sd_ndisc_redirect { unsigned n_ref;`
  - `ndisc_redirect_new` (function, line 18) `sd_ndisc_redirect* ndisc_redirect_new(ICMP6Packet *packet);`
  - `ndisc_redirect_parse` (function, line 20) `int ndisc_redirect_parse(sd_ndisc *nd, sd_ndisc_redirect *rd);`
- Depends on: `src/include/uapi/linux/in6.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc.c`

## src/libsystemd-network/ndisc-router-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_router` (struct, line 14)
  - `n_ref` (type_alias, line 13) `typedef struct sd_ndisc_router { unsigned n_ref;`
  - `ndisc_router_new` (function, line 32) `sd_ndisc_router* ndisc_router_new(ICMP6Packet *packet);`
  - `ndisc_router_parse` (function, line 34) `int ndisc_router_parse(sd_ndisc *nd, sd_ndisc_router *rt);`
  - `ndisc_router_flags_to_string` (function, line 35) `int ndisc_router_flags_to_string(uint64_t flags, char **ret);`
- Depends on: `src/basic/iterator.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/ndisc-option.h`, `src/systemd/sd-ndisc.h`
- Imported by: `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-radv.c`

## src/libsystemd-network/ndisc-router-solicit-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_router_solicit` (struct, line 6)
  - `n_ref` (type_alias, line 5) `typedef struct sd_ndisc_router_solicit { unsigned n_ref;`
  - `ndisc_router_solicit_new` (function, line 13) `sd_ndisc_router_solicit* ndisc_router_solicit_new(ICMP6Packet *packet);`
  - `ndisc_router_solicit_parse` (function, line 15) `int ndisc_router_solicit_parse(sd_radv *ra, sd_ndisc_router_solicit *rs);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-radv.c`

## src/libsystemd-network/network-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_ifname` (function, line 8) `int get_ifname(int ifindex, char **ifname)`
  - `unaligned_be32_sec_to_usec` (function, line 19) `usec_t unaligned_be32_sec_to_usec(const void *p, bool max_as_infinity)`
  - `be32_sec_to_usec` (function, line 28) `usec_t be32_sec_to_usec(be32_t t, bool max_as_infinity)`
  - `be32_msec_to_usec` (function, line 37) `usec_t be32_msec_to_usec(be32_t t, bool max_as_infinity)`
  - `be16_sec_to_usec` (function, line 46) `usec_t be16_sec_to_usec(be16_t t, bool max_as_infinity)`
  - `usec_to_be32_sec` (function, line 55) `be32_t usec_to_be32_sec(usec_t t)`
  - `usec_to_be32_msec` (function, line 68) `be32_t usec_to_be32_msec(usec_t t)`
  - `usec_to_be16_sec` (function, line 78) `be16_t usec_to_be16_sec(usec_t t)`
  - `time_span_to_stamp` (function, line 88) `usec_t time_span_to_stamp(usec_t span, usec_t base)`
  - `network_test_mode_enabled` (function, line 98) `bool network_test_mode_enabled(void)`
  - `triple_timestamp_from_cmsg` (function, line 116) `triple_timestamp* triple_timestamp_from_cmsg(triple_timestamp *t, struct msghdr *mh)`
  - `assert` (function, line 10) `assert(ifname);`
  - `format_ifname_alloc` (function, line 16) `return format_ifname_alloc(ifindex, ifname);`
  - `htobe32` (function, line 65) `return htobe32((uint32_t) DIV_ROUND_UP(t, USEC_PER_SEC));`
  - `htobe16` (function, line 85) `return htobe16((uint16_t) DIV_ROUND_UP(t, USEC_PER_SEC));`
  - `usec_add` (function, line 95) `return usec_add(base, span);`
  - `triple_timestamp_now` (function, line 124) `return triple_timestamp_now(t);`
- Depends on: `src/basic/env-util.h`, `src/basic/format-ifname.h`, `src/basic/socket-util.h`, `src/basic/unaligned.h`, `src/libsystemd-network/network-common.h`

## src/libsystemd-network/network-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `triple_timestamp_from_cmsg` (function, line 48) `triple_timestamp_from_cmsg(&(triple_timestamp)`
  - `log_interface_full_errno_zerook` (function, line 18) `log_interface_full_errno_zerook( \ _n, LOG_DEBUG, _e, prefix fmt, \ ##__VA_ARGS__);`
  - `ASSERT_NON_ZERO` (function, line 28) `ASSERT_NON_ZERO(_error);`
  - `log_interface_prefix_full_errno_zerook` (function, line 29) `log_interface_prefix_full_errno_zerook( \ prefix, type, val, _error, fmt, ##__VA_ARGS__);`
  - `get_ifname` (function, line 32) `int get_ifname(int ifindex, char **ifname);`
  - `unaligned_be32_sec_to_usec` (function, line 34) `usec_t unaligned_be32_sec_to_usec(const void *p, bool max_as_infinity);`
  - `be32_sec_to_usec` (function, line 36) `usec_t be32_sec_to_usec(be32_t t, bool max_as_infinity);`
  - `be32_msec_to_usec` (function, line 37) `usec_t be32_msec_to_usec(be32_t t, bool max_as_infinity);`
  - `be16_sec_to_usec` (function, line 38) `usec_t be16_sec_to_usec(be16_t t, bool max_as_infinity);`
  - `usec_to_be32_sec` (function, line 39) `be32_t usec_to_be32_sec(usec_t t);`
  - `usec_to_be32_msec` (function, line 40) `be32_t usec_to_be32_msec(usec_t t);`
  - `usec_to_be16_sec` (function, line 41) `be16_t usec_to_be16_sec(usec_t t);`
  - `time_span_to_stamp` (function, line 42) `usec_t time_span_to_stamp(usec_t span, usec_t base);`
  - `network_test_mode_enabled` (function, line 43) `bool network_test_mode_enabled(void);`
  - `log_interface_prefix_full_errno_zerook` (macro, line 8) `#define log_interface_prefix_full_errno_zerook(prefix, type, val, error, fmt, ...)`
  - `log_interface_prefix_full_errno` (macro, line 24) `#define log_interface_prefix_full_errno(prefix, type, val, error, fmt, ...)`
  - `TRIPLE_TIMESTAMP_FROM_CMSG` (macro, line 47) `#define TRIPLE_TIMESTAMP_FROM_CMSG(mh)`
- Depends on: `src/basic/sparse-endian.h`, `src/basic/time-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/shared/log-link.h`
- Imported by: `src/libsystemd-network/dhcp-client-internal.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-common.c`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/network/networkd-dhcp-server.c`

## src/libsystemd-network/network-internal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `serialize_in_addrs` (function, line 16) `size_t serialize_in_addrs(FILE *f,
                          const struct in_addr *addresses,
   ...`
  - `deserialize_in_addrs` (function, line 43) `int deserialize_in_addrs(struct in_addr **ret, const char *string)`
  - `serialize_in6_addrs` (function, line 75) `void serialize_in6_addrs(FILE *f, const struct in6_addr *addresses, size_t size, bool *with_leadi...`
  - `deserialize_in6_addrs` (function, line 92) `int deserialize_in6_addrs(struct in6_addr **ret, const char *string)`
  - `serialize_dnr` (function, line 124) `int serialize_dnr(FILE *f, const sd_dns_resolver *dnr, size_t n_dnr, bool *with_leading_space)`
  - `coalesce_dnr` (function, line 142) `static int coalesce_dnr(sd_dns_resolver *dnr, size_t n_dnr, int family, const char *auth_name,
  ...`
  - `FOREACH_ARRAY` (function, line 151) `FOREACH_ARRAY(res, dnr, n_dnr)`
  - `deserialize_dnr` (function, line 164) `int deserialize_dnr(sd_dns_resolver **ret, const char *string)`
  - `serialize_dhcp_routes` (function, line 217) `void serialize_dhcp_routes(FILE *f, const char *key, sd_dhcp_route **routes, size_t size)`
  - `deserialize_dhcp_routes` (function, line 242) `int deserialize_dhcp_routes(struct sd_dhcp_route **ret, size_t *ret_size, const char *string)`
  - `serialize_dhcp_option` (function, line 310) `int serialize_dhcp_option(FILE *f, const char *key, const void *data, size_t size)`
  - `assert` (function, line 22) `assert(f);`
  - `fputs` (function, line 36) `fputs(IN4_ADDR_TO_STRING(&addresses[i]), f);`
  - `CLEANUP_ARRAY` (function, line 172) `CLEANUP_ARRAY(dnr, n, dns_resolver_done_many);`
  - `fprintf` (function, line 223) `fprintf(f, "%s=", key);`
  - `assert_se` (function, line 229) `assert_se(sd_dhcp_route_get_destination(routes[i], &dest) >= 0);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/network-internal.h`

## src/libsystemd-network/network-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_route` (struct, line 21)
  - `sd_dhcp_lease` (struct, line 22)
  - `serialize_in_addrs` (function, line 5) `size_t serialize_in_addrs(FILE *f, const struct in_addr *addresses, size_t size, bool *with_leading_space, bool (*predicate)(const struct in_addr *addr));`
  - `deserialize_in_addrs` (function, line 11) `int deserialize_in_addrs(struct in_addr **ret, const char *string);`
  - `serialize_in6_addrs` (function, line 12) `void serialize_in6_addrs(FILE *f, const struct in6_addr *addresses, size_t size, bool *with_leading_space);`
  - `deserialize_in6_addrs` (function, line 15) `int deserialize_in6_addrs(struct in6_addr **ret, const char *string);`
  - `serialize_dnr` (function, line 16) `int serialize_dnr(FILE *f, const sd_dns_resolver *dnr, size_t n_dnr, bool *with_leading_space);`
  - `deserialize_dnr` (function, line 18) `int deserialize_dnr(sd_dns_resolver **ret, const char *string);`
  - `serialize_dhcp_routes` (function, line 23) `void serialize_dhcp_routes(FILE *f, const char *key, struct sd_dhcp_route **routes, size_t size);`
  - `deserialize_dhcp_routes` (function, line 25) `int deserialize_dhcp_routes(struct sd_dhcp_route **ret, size_t *ret_size, const char *string);`
  - `serialize_dhcp_option` (function, line 28) `int serialize_dhcp_option(FILE *f, const char *key, const void *data, size_t size);`
  - `dhcp_lease_save` (function, line 29) `int dhcp_lease_save(sd_dhcp_lease *lease, const char *lease_file);`
  - `dhcp_lease_load` (function, line 31) `int dhcp_lease_load(sd_dhcp_lease **ret, const char *lease_file);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/fuzz-dhcp-client.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-state-file.c`, `src/network/test-network.c`

## src/libsystemd-network/radv-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_radv` (struct, line 79)
  - `RAdvState` (enum, line 74)
  - `RADV_MIN_MAX_TIMEOUT_USEC` (macro, line 19) `#define RADV_MIN_MAX_TIMEOUT_USEC`
  - `RADV_MAX_MAX_TIMEOUT_USEC` (macro, line 20) `#define RADV_MAX_MAX_TIMEOUT_USEC`
  - `RADV_DEFAULT_MAX_TIMEOUT_USEC` (macro, line 21) `#define RADV_DEFAULT_MAX_TIMEOUT_USEC`
  - `RADV_MIN_MIN_TIMEOUT_USEC` (macro, line 28) `#define RADV_MIN_MIN_TIMEOUT_USEC`
  - `RADV_MIN_ROUTER_LIFETIME_USEC` (macro, line 38) `#define RADV_MIN_ROUTER_LIFETIME_USEC`
  - `RADV_MAX_ROUTER_LIFETIME_USEC` (macro, line 39) `#define RADV_MAX_ROUTER_LIFETIME_USEC`
  - `RADV_DEFAULT_ROUTER_LIFETIME_USEC` (macro, line 40) `#define RADV_DEFAULT_ROUTER_LIFETIME_USEC`
  - `RADV_MAX_UINT32_MSEC_USEC` (macro, line 44) `#define RADV_MAX_UINT32_MSEC_USEC`
  - `RADV_MAX_REACHABLE_TIME_USEC` (macro, line 45) `#define RADV_MAX_REACHABLE_TIME_USEC`
  - `RADV_MAX_RETRANSMIT_USEC` (macro, line 46) `#define RADV_MAX_RETRANSMIT_USEC`
  - `RADV_DEFAULT_PREFERRED_LIFETIME_USEC` (macro, line 50) `#define RADV_DEFAULT_PREFERRED_LIFETIME_USEC`
  - `RADV_DEFAULT_VALID_LIFETIME_USEC` (macro, line 51) `#define RADV_DEFAULT_VALID_LIFETIME_USEC`
  - `RADV_MAX_INITIAL_RTR_ADVERT_INTERVAL_USEC` (macro, line 58) `#define RADV_MAX_INITIAL_RTR_ADVERT_INTERVAL_USEC`
  - `RADV_MAX_INITIAL_RTR_ADVERTISEMENTS` (macro, line 59) `#define RADV_MAX_INITIAL_RTR_ADVERTISEMENTS`
  - `RADV_MAX_FINAL_RTR_ADVERTISEMENTS` (macro, line 60) `#define RADV_MAX_FINAL_RTR_ADVERTISEMENTS`
  - `RADV_MIN_DELAY_BETWEEN_RAS` (macro, line 61) `#define RADV_MIN_DELAY_BETWEEN_RAS`
  - `RADV_MAX_RA_DELAY_TIME_USEC` (macro, line 62) `#define RADV_MAX_RA_DELAY_TIME_USEC`
  - `RADV_PREF64_DEFAULT_LIFETIME_USEC` (macro, line 65) `#define RADV_PREF64_DEFAULT_LIFETIME_USEC`
  - `RADV_RDNSS_MAX_LIFETIME_USEC` (macro, line 66) `#define RADV_RDNSS_MAX_LIFETIME_USEC`
  - `RADV_DNSSL_MAX_LIFETIME_USEC` (macro, line 68) `#define RADV_DNSSL_MAX_LIFETIME_USEC`
  - `RADV_HOME_AGENT_MAX_LIFETIME_USEC` (macro, line 72) `#define RADV_HOME_AGENT_MAX_LIFETIME_USEC`
  - `log_radv_errno` (macro, line 104) `#define log_radv_errno(radv, error, fmt, ...)`
  - `log_radv` (macro, line 110) `#define log_radv(radv, fmt, ...)`
- Depends on: `src/basic/time-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-ra.c`, `src/network/networkd-network.c`, `src/network/networkd-radv.c`

## src/libsystemd-network/sd-dhcp-client-id.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_dhcp_client_id_clear` (function, line 11) `int sd_dhcp_client_id_clear(sd_dhcp_client_id *client_id)`
  - `sd_dhcp_client_id_is_set` (function, line 18) `int sd_dhcp_client_id_is_set(const sd_dhcp_client_id *client_id)`
  - `sd_dhcp_client_id_get` (function, line 25) `int sd_dhcp_client_id_get(const sd_dhcp_client_id *client_id, uint8_t *ret_type, const void **ret...`
  - `sd_dhcp_client_id_get_raw` (function, line 37) `int sd_dhcp_client_id_get_raw(const sd_dhcp_client_id *client_id, const void **ret_data, size_t *...`
  - `sd_dhcp_client_id_set` (function, line 49) `int sd_dhcp_client_id_set(
                sd_dhcp_client_id *client_id,
                uint8_t ...`
  - `sd_dhcp_client_id_set_raw` (function, line 68) `int sd_dhcp_client_id_set_raw(
                sd_dhcp_client_id *client_id,
                cons...`
  - `sd_dhcp_client_id_set_iaid_duid` (function, line 87) `int sd_dhcp_client_id_set_iaid_duid(
                sd_dhcp_client_id *client_id,
              ...`
  - `sd_dhcp_client_id_to_string` (function, line 104) `int sd_dhcp_client_id_to_string(const sd_dhcp_client_id *client_id, char **ret)`
  - `sd_dhcp_client_id_to_string_from_raw` (function, line 155) `int sd_dhcp_client_id_to_string_from_raw(const void *data, size_t data_size, char **ret)`
  - `client_id_hash_func` (function, line 169) `void client_id_hash_func(const sd_dhcp_client_id *client_id, struct siphash *state)`
  - `client_id_compare_func` (function, line 177) `int client_id_compare_func(const sd_dhcp_client_id *a, const sd_dhcp_client_id *b)`
  - `json_dispatch_client_id` (function, line 184) `int json_dispatch_client_id(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `assert_return` (function, line 13) `assert_return(client_id, -EINVAL);`
  - `client_id_size_is_valid` (function, line 22) `return client_id_size_is_valid(client_id->size);`
  - `memcpy` (function, line 63) `memcpy(client_id->id.data, data, data_size);`
  - `unaligned_write_be32` (function, line 98) `unaligned_write_be32(&client_id->id.ns.iaid, iaid);`
  - `assert_not_reached` (function, line 146) `default: assert_not_reached();`
  - `assert` (function, line 171) `assert(sd_dhcp_client_id_is_set(client_id));`
  - `siphash24_compress_typesafe` (function, line 173) `siphash24_compress_typesafe(client_id->size, state);`
  - `siphash24_compress` (function, line 175) `siphash24_compress(client_id->raw, client_id->size, state);`
  - `memcmp_nn` (function, line 181) `return memcmp_nn(a->raw, a->size, b->raw, b->size);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/iovec-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/basic/utf8.h`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd/sd-json/json-util.h`

## src/libsystemd-network/sd-dhcp-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_dhcp_client` (struct, line 47)
  - `dhcp_client_set_state_callback` (function, line 155) `int dhcp_client_set_state_callback(
                sd_dhcp_client *client,
                sd_dh...`
  - `sd_dhcp_client_set_callback` (function, line 168) `int sd_dhcp_client_set_callback(
                sd_dhcp_client *client,
                sd_dhcp_...`
  - `sd_dhcp_client_set_request_broadcast` (function, line 181) `int sd_dhcp_client_set_request_broadcast(sd_dhcp_client *client, int broadcast)`
  - `sd_dhcp_client_set_request_option` (function, line 190) `int sd_dhcp_client_set_request_option(sd_dhcp_client *client, uint8_t option)`
  - `client_request_contains` (function, line 210) `static int client_request_contains(sd_dhcp_client *client, uint8_t option)`
  - `sd_dhcp_client_set_request_address` (function, line 216) `int sd_dhcp_client_set_request_address(
                sd_dhcp_client *client,
                c...`
  - `sd_dhcp_client_set_ifindex` (function, line 231) `int sd_dhcp_client_set_ifindex(sd_dhcp_client *client, int ifindex)`
  - `sd_dhcp_client_set_ifname` (function, line 240) `int sd_dhcp_client_set_ifname(sd_dhcp_client *client, const char *ifname)`
  - `sd_dhcp_client_get_ifname` (function, line 250) `int sd_dhcp_client_get_ifname(sd_dhcp_client *client, const char **ret)`
  - `sd_dhcp_client_set_mac` (function, line 265) `int sd_dhcp_client_set_mac(
                sd_dhcp_client *client,
                const uint8_t...`
  - `sd_dhcp_client_get_client_id` (function, line 314) `int sd_dhcp_client_get_client_id(sd_dhcp_client *client, const sd_dhcp_client_id **ret)`
  - `sd_dhcp_client_set_client_id` (function, line 325) `int sd_dhcp_client_set_client_id(
                sd_dhcp_client *client,
                uint8_t...`
  - `dhcp_client_set_iaid_duid` (function, line 350) `static int dhcp_client_set_iaid_duid(
                sd_dhcp_client *client,
                boo...`
  - `sd_dhcp_client_set_iaid_duid_llt` (function, line 371) `int sd_dhcp_client_set_iaid_duid_llt(
                sd_dhcp_client *client,
                boo...`
  - `sd_dhcp_client_set_iaid_duid_ll` (function, line 390) `int sd_dhcp_client_set_iaid_duid_ll(
                sd_dhcp_client *client,
                bool...`
  - `sd_dhcp_client_set_iaid_duid_en` (function, line 408) `int sd_dhcp_client_set_iaid_duid_en(
                sd_dhcp_client *client,
                bool...`
  - `sd_dhcp_client_set_iaid_duid_uuid` (function, line 426) `int sd_dhcp_client_set_iaid_duid_uuid(
                sd_dhcp_client *client,
                bo...`
  - `sd_dhcp_client_set_iaid_duid_raw` (function, line 444) `int sd_dhcp_client_set_iaid_duid_raw(
                sd_dhcp_client *client,
                boo...`
  - `sd_dhcp_client_set_rapid_commit` (function, line 466) `int sd_dhcp_client_set_rapid_commit(sd_dhcp_client *client, bool rapid_commit)`
  - `sd_dhcp_client_set_hostname` (function, line 473) `int sd_dhcp_client_set_hostname(
                sd_dhcp_client *client,
                const ch...`
  - `sd_dhcp_client_set_vendor_class_identifier` (function, line 488) `int sd_dhcp_client_set_vendor_class_identifier(
                sd_dhcp_client *client,
         ...`
  - `sd_dhcp_client_set_mud_url` (function, line 498) `int sd_dhcp_client_set_mud_url(
                sd_dhcp_client *client,
                const cha...`
  - `sd_dhcp_client_set_user_class` (function, line 511) `int sd_dhcp_client_set_user_class(
                sd_dhcp_client *client,
                char *...`
  - `STRV_FOREACH` (function, line 521) `STRV_FOREACH(p, user_class)`
  - `sd_dhcp_client_set_client_port` (function, line 535) `int sd_dhcp_client_set_client_port(
                sd_dhcp_client *client,
                uint1...`
  - `sd_dhcp_client_set_port` (function, line 547) `int sd_dhcp_client_set_port(
                sd_dhcp_client *client,
                uint16_t port)`
  - `sd_dhcp_client_set_mtu` (function, line 559) `int sd_dhcp_client_set_mtu(sd_dhcp_client *client, uint32_t mtu)`
  - `sd_dhcp_client_set_max_attempts` (function, line 571) `int sd_dhcp_client_set_max_attempts(sd_dhcp_client *client, uint64_t max_attempts)`
  - `sd_dhcp_client_add_option` (function, line 580) `int sd_dhcp_client_add_option(sd_dhcp_client *client, sd_dhcp_option *v)`
  - `sd_dhcp_client_add_vendor_option` (function, line 595) `int sd_dhcp_client_add_vendor_option(sd_dhcp_client *client, sd_dhcp_option *v)`
  - `sd_dhcp_client_get_lease` (function, line 615) `int sd_dhcp_client_get_lease(sd_dhcp_client *client, sd_dhcp_lease **ret)`
  - `sd_dhcp_client_set_service_type` (function, line 627) `int sd_dhcp_client_set_service_type(sd_dhcp_client *client, int type)`
  - `sd_dhcp_client_set_socket_priority` (function, line 636) `int sd_dhcp_client_set_socket_priority(sd_dhcp_client *client, int socket_priority)`
  - `sd_dhcp_client_set_fallback_lease_lifetime` (function, line 646) `int sd_dhcp_client_set_fallback_lease_lifetime(sd_dhcp_client *client, uint64_t fallback_lease_li...`
  - `sd_dhcp_client_set_bootp` (function, line 657) `int sd_dhcp_client_set_bootp(sd_dhcp_client *client, int bootp)`
  - `sd_dhcp_client_set_send_release` (function, line 666) `int sd_dhcp_client_set_send_release(sd_dhcp_client *client, int enable)`
  - `client_set_state` (function, line 674) `static void client_set_state(sd_dhcp_client *client, DHCPState state)`
  - `dhcp_client_get_state` (function, line 689) `int dhcp_client_get_state(sd_dhcp_client *client)`
  - `client_notify` (function, line 695) `static int client_notify(sd_dhcp_client *client, int event)`
  - `client_initialize` (function, line 704) `static void client_initialize(sd_dhcp_client *client)`
  - `client_stop` (function, line 726) `static void client_stop(sd_dhcp_client *client, int error)`
  - `client_compute_request_timeout` (function, line 757) `static usec_t client_compute_request_timeout(uint64_t attempt)`
  - `cmp_uint8` (function, line 777) `static int cmp_uint8(const uint8_t *a, const uint8_t *b)`
  - `client_message_init` (function, line 781) `static int client_message_init(
                sd_dhcp_client *client,
                uint8_t t...`
  - `client_append_fqdn_option` (function, line 940) `static int client_append_fqdn_option(
                DHCPMessage *message,
                size_...`
  - `dhcp_client_send_raw` (function, line 962) `static int dhcp_client_send_raw(
                sd_dhcp_client *client,
                DHCPPack...`
  - `client_append_common_discover_request_options` (function, line 974) `static int client_append_common_discover_request_options(sd_dhcp_client *client, DHCPPacket *pack...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1025) `ORDERED_HASHMAP_FOREACH(j, client->extra_options)`
  - `client_send_dhcp_discover` (function, line 1044) `static int client_send_dhcp_discover(sd_dhcp_client *client)`
  - `client_send_bootp_discover` (function, line 1097) `static int client_send_bootp_discover(sd_dhcp_client *client)`
  - `client_send_request` (function, line 1134) `static int client_send_request(sd_dhcp_client *client)`
  - `client_timeout_resend` (function, line 1256) `static int client_timeout_resend(
                sd_event_source *s,
                uint64_t us...`
  - `client_initialize_io_events` (function, line 1394) `static int client_initialize_io_events(
                sd_dhcp_client *client,
                s...`
  - `client_initialize_time_events` (function, line 1422) `static int client_initialize_time_events(sd_dhcp_client *client)`
  - `client_initialize_events` (function, line 1441) `static int client_initialize_events(sd_dhcp_client *client, sd_event_io_handler_t io_callback)`
  - `client_start_delayed` (function, line 1454) `static int client_start_delayed(sd_dhcp_client *client)`
  - `client_start` (function, line 1482) `static int client_start(sd_dhcp_client *client)`
  - `client_timeout_expire` (function, line 1489) `static int client_timeout_expire(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_timeout_t2` (function, line 1512) `static int client_timeout_t2(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_timeout_t1` (function, line 1541) `static int client_timeout_t1(sd_event_source *s, uint64_t usec, void *userdata)`
  - `dhcp_option_parse_and_verify` (function, line 1560) `static int dhcp_option_parse_and_verify(
                sd_dhcp_client *client,
                ...`
  - `bootp_option_parse_and_verify` (function, line 1635) `static int bootp_option_parse_and_verify(
                sd_dhcp_client *client,
               ...`
  - `client_parse_message` (function, line 1673) `static int client_parse_message(
                sd_dhcp_client *client,
                DHCPMess...`
  - `client_handle_offer_or_rapid_ack` (function, line 1722) `static int client_handle_offer_or_rapid_ack(sd_dhcp_client *client, DHCPMessage *message, size_t ...`
  - `client_enter_requesting_now` (function, line 1749) `static int client_enter_requesting_now(sd_dhcp_client *client)`
  - `client_enter_requesting_delayed` (function, line 1763) `static int client_enter_requesting_delayed(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_enter_requesting` (function, line 1775) `static int client_enter_requesting(sd_dhcp_client *client)`
  - `lease_equal` (function, line 1803) `static bool lease_equal(const sd_dhcp_lease *a, const sd_dhcp_lease *b)`
  - `client_handle_ack` (function, line 1820) `static int client_handle_ack(sd_dhcp_client *client, DHCPMessage *message, size_t len, const trip...`
  - `client_set_lease_timeouts` (function, line 1846) `static int client_set_lease_timeouts(sd_dhcp_client *client)`
  - `client_enter_bound_now` (function, line 1953) `static int client_enter_bound_now(sd_dhcp_client *client, int notify_event)`
  - `client_enter_bound_delayed` (function, line 1991) `static int client_enter_bound_delayed(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_enter_bound` (function, line 2003) `static int client_enter_bound(sd_dhcp_client *client, int notify_event)`
  - `client_restart` (function, line 2039) `static int client_restart(sd_dhcp_client *client)`
  - `client_verify_message_header` (function, line 2058) `static int client_verify_message_header(sd_dhcp_client *client, DHCPMessage *message, size_t len)`
  - `client_handle_message` (function, line 2103) `static int client_handle_message(sd_dhcp_client *client, DHCPMessage *message, size_t len, const ...`
  - `client_receive_message_udp` (function, line 2164) `static int client_receive_message_udp(
                sd_event_source *s,
                int fd...`
  - `client_receive_message_raw` (function, line 2217) `static int client_receive_message_raw(
                sd_event_source *s,
                int fd...`
  - `sd_dhcp_client_send_renew` (function, line 2281) `int sd_dhcp_client_send_renew(sd_dhcp_client *client)`
  - `sd_dhcp_client_is_running` (function, line 2293) `int sd_dhcp_client_is_running(sd_dhcp_client *client)`
  - `sd_dhcp_client_start` (function, line 2300) `int sd_dhcp_client_start(sd_dhcp_client *client)`
  - `client_send_release_or_decline` (function, line 2337) `static int client_send_release_or_decline(sd_dhcp_client *client, uint8_t type)`
  - `sd_dhcp_client_send_decline` (function, line 2419) `int sd_dhcp_client_send_decline(sd_dhcp_client *client)`
  - `sd_dhcp_client_stop` (function, line 2437) `int sd_dhcp_client_stop(sd_dhcp_client *client)`
  - `sd_dhcp_client_set_ipv6_connectivity` (function, line 2450) `int sd_dhcp_client_set_ipv6_connectivity(sd_dhcp_client *client, int have)`
  - `sd_dhcp_client_interrupt_ipv6_only_mode` (function, line 2464) `int sd_dhcp_client_interrupt_ipv6_only_mode(sd_dhcp_client *client)`
  - `sd_dhcp_client_attach_event` (function, line 2476) `int sd_dhcp_client_attach_event(sd_dhcp_client *client, sd_event *event, int64_t priority)`
  - `sd_dhcp_client_detach_event` (function, line 2496) `int sd_dhcp_client_detach_event(sd_dhcp_client *client)`
  - `sd_dhcp_client_get_event` (function, line 2505) `sd_event* sd_dhcp_client_get_event(sd_dhcp_client *client)`
  - `sd_dhcp_client_attach_device` (function, line 2511) `int sd_dhcp_client_attach_device(sd_dhcp_client *client, sd_device *dev)`
  - `dhcp_client_free` (function, line 2517) `static sd_dhcp_client* dhcp_client_free(sd_dhcp_client *client)`
  - `sd_dhcp_client_new` (function, line 2547) `int sd_dhcp_client_new(sd_dhcp_client **ret, int anonymize)`
  - `assert_return` (function, line 160) `assert_return(client, -EINVAL);`
  - `set_ensure_put` (function, line 207) `return set_ensure_put(&client->req_opts, NULL, UINT8_TO_PTR(option));`
  - `assert` (function, line 212) `assert(client);`
  - `set_contains` (function, line 213) `return set_contains(client->req_opts, UINT8_TO_PTR(option));`
  - `free_and_strdup` (function, line 247) `return free_and_strdup(&client->ifname, ifname);`
  - `assert_cc` (function, line 295) `assert_cc(sizeof(default_eth_hwaddr) == ETH_ALEN);`
  - `hw_addr_set` (function, line 309) `hw_addr_set(&client->hw_addr, hw_addr, addr_len);`
  - `sd_dhcp_client_id_set` (function, line 347) `return sd_dhcp_client_id_set(&client->client_id, type, data, data_len);`
  - `sd_dhcp_client_id_set_iaid_duid` (function, line 368) `return sd_dhcp_client_id_set_iaid_duid(&client->client_id, iaid, duid);`
  - `strv_free_and_replace` (function, line 532) `return strv_free_and_replace(client->user_class, s);`
  - `sd_dhcp_option_ref` (function, line 591) `sd_dhcp_option_ref(v);`
  - `log_dhcp_client` (function, line 680) `log_dhcp_client(client, "State changed: %s -> %s", dhcp_state_to_string(client->state), dhcp_state_to_string(state));`
  - `DHCP_CLIENT_DONT_DESTROY` (function, line 729) `DHCP_CLIENT_DONT_DESTROY(client);`
  - `log_dhcp_client_errno` (function, line 741) `log_dhcp_client_errno(client, error, "FAILED: %m");`
  - `usec_sub_signed` (function, line 759) `return usec_sub_signed(timeout, RFC2131_RANDOM_FUZZ);`
  - `MAX` (function, line 775) `return MAX(usec_sub_unsigned(expire, now_usec) / 2, 60 * USEC_PER_SEC);`
  - `CMP` (function, line 779) `return CMP(*a, *b);`
  - `SET_FOREACH` (function, line 886) `SET_FOREACH(val, client->req_opts) opts[i++] = PTR_TO_UINT8(val);`
  - `typesafe_qsort` (function, line 892) `typesafe_qsort(opts, n_opts, cmp_uint8);`
  - `dhcp_packet_append_ip_headers` (function, line 967) `dhcp_packet_append_ip_headers(packet, INADDR_ANY, client->port, INADDR_BROADCAST, client->server_port, len, client->ip_service_type);`
  - `dhcp_network_send_raw_socket` (function, line 970) `return dhcp_network_send_raw_socket(client->fd, &client->link, packet, len);`
  - `strlen` (function, line 992) `strlen(client->hostname), client->hostname);`
  - `memzero` (function, line 1123) `memzero(&discover->dhcp.options[optoffset], optlen - optoffset);`
  - `assert_not_reached` (function, line 1316) `default: assert_not_reached();`
  - `sd_event_source_disable_unref` (function, line 1417) `sd_event_source_disable_unref(client->receive_message);`
  - `event_reset_time_relative` (function, line 1428) `return event_reset_time_relative( client->event, &client->timeout_resend, CLOCK_BOOTTIME, client->start_delay, /* accuracy= */ 0, client_timeout_resend, client, client->event_priority, "dhcp4-resend-t`
  - `dhcp_lease_set_timestamp` (function, line 1733) `dhcp_lease_set_timestamp(lease, timestamp);`
  - `dhcp_lease_unref_and_replace` (function, line 1735) `dhcp_lease_unref_and_replace(client->lease, lease);`
  - `event_reset_time` (function, line 1756) `return event_reset_time(client->event, &client->timeout_resend, CLOCK_BOOTTIME, 0, 0, client_timeout_resend, client, client->event_priority, "dhcp4-resend-timer", /* force_reset= */ true);`
  - `close_and_replace` (function, line 1981) `close_and_replace(client->fd, r);`
  - `device_unref_and_replace` (function, line 2514) `return device_unref_and_replace(client->dev, dev);`
  - `sd_device_unref` (function, line 2532) `sd_device_unref(client->dev);`
  - `set_free` (function, line 2534) `set_free(client->req_opts);`
  - `free` (function, line 2536) `free(client->hostname);`
  - `ordered_hashmap_free` (function, line 2540) `ordered_hashmap_free(client->extra_options);`
  - `mfree` (function, line 2543) `return mfree(client);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 2545) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp_client, sd_dhcp_client, dhcp_client_free);`
  - `_cleanup_` (function, line 2554) `_cleanup_(sd_dhcp_client_unrefp) sd_dhcp_client *client = new(sd_dhcp_client, 1);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 2603) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(dhcp_state, DHCPState);`
  - `MAX_MAC_ADDR_LEN` (macro, line 38) `#define MAX_MAC_ADDR_LEN`
  - `RESTART_AFTER_NAK_MIN_USEC` (macro, line 40) `#define RESTART_AFTER_NAK_MIN_USEC`
  - `RESTART_AFTER_NAK_MAX_USEC` (macro, line 42) `#define RESTART_AFTER_NAK_MAX_USEC`
  - `TRANSIENT_FAILURE_ATTEMPTS` (macro, line 43) `#define TRANSIENT_FAILURE_ATTEMPTS`
  - `RFC2131_RANDOM_FUZZ` (macro, line 750) `#define RFC2131_RANDOM_FUZZ`
  - `T1_DEFAULT` (macro, line 765) `#define T1_DEFAULT(lifetime)`
  - `T2_DEFAULT` (macro, line 766) `#define T2_DEFAULT(lifetime)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/iovec-util.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/if_infiniband.h`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/dns-domain.h`, `src/shared/web-util.h`, `src/systemd/sd-dhcp-client.h`
- Imported by: `src/libsystemd-network/fuzz-dhcp-client.c`

## src/libsystemd-network/sd-dhcp-duid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_dhcp_duid_clear` (function, line 29) `int sd_dhcp_duid_clear(sd_dhcp_duid *duid)`
  - `sd_dhcp_duid_is_set` (function, line 36) `int sd_dhcp_duid_is_set(const sd_dhcp_duid *duid)`
  - `sd_dhcp_duid_get` (function, line 43) `int sd_dhcp_duid_get(const sd_dhcp_duid *duid, uint16_t *ret_type, const void **ret_data, size_t ...`
  - `sd_dhcp_duid_get_raw` (function, line 55) `int sd_dhcp_duid_get_raw(const sd_dhcp_duid *duid, const void **ret_data, size_t *ret_size)`
  - `sd_dhcp_duid_set` (function, line 67) `int sd_dhcp_duid_set(
                sd_dhcp_duid *duid,
                uint16_t duid_type,
   ...`
  - `sd_dhcp_duid_set_raw` (function, line 86) `int sd_dhcp_duid_set_raw(
                sd_dhcp_duid *duid,
                const void *data,
 ...`
  - `sd_dhcp_duid_set_llt` (function, line 105) `int sd_dhcp_duid_set_llt(
                sd_dhcp_duid *duid,
                const void *hw_addr...`
  - `sd_dhcp_duid_set_ll` (function, line 135) `int sd_dhcp_duid_set_ll(
                sd_dhcp_duid *duid,
                const void *hw_addr,...`
  - `sd_dhcp_duid_set_en` (function, line 159) `int sd_dhcp_duid_set_en(sd_dhcp_duid *duid)`
  - `sd_dhcp_duid_set_uuid` (function, line 195) `int sd_dhcp_duid_set_uuid(sd_dhcp_duid *duid)`
  - `dhcp_duid_to_string_internal` (function, line 212) `int dhcp_duid_to_string_internal(uint16_t type, const void *data, size_t data_size, char **ret)`
  - `sd_dhcp_duid_to_string` (function, line 238) `int sd_dhcp_duid_to_string(const sd_dhcp_duid *duid, char **ret)`
  - `dhcp_identifier_set_iaid` (function, line 254) `int dhcp_identifier_set_iaid(
                sd_device *dev,
                const struct hw_add...`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 27) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(duid_type, DUIDType);`
  - `assert_return` (function, line 31) `assert_return(duid, -EINVAL);`
  - `duid_size_is_valid` (function, line 40) `return duid_size_is_valid(duid->size);`
  - `unaligned_write_be16` (function, line 79) `unaligned_write_be16(&duid->duid.type, duid_type);`
  - `memcpy` (function, line 81) `memcpy(duid->duid.data, data, data_size);`
  - `unaligned_write_be32` (function, line 129) `unaligned_write_be32(&duid->duid.llt.time, time_from_2000y);`
  - `assert` (function, line 216) `assert(data);`
  - `unaligned_write_ne32` (function, line 287) `unaligned_write_ne32(ret, id32);`
  - `HASH_KEY` (macro, line 16) `#define HASH_KEY`
  - `APPLICATION_ID` (macro, line 18) `#define APPLICATION_ID`
  - `USEC_2000` (macro, line 19) `#define USEC_2000`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/include/musl/stdio.h`, `src/include/override/net/if_arp.h`, `src/include/uapi/linux/if_infiniband.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/network-common.h`, `src/shared/netif-util.h`

## src/libsystemd-network/sd-dhcp-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp_lease_set_timestamp` (function, line 34) `void dhcp_lease_set_timestamp(sd_dhcp_lease *lease, const triple_timestamp *timestamp)`
  - `sd_dhcp_lease_get_timestamp` (function, line 43) `int sd_dhcp_lease_get_timestamp(sd_dhcp_lease *lease, clockid_t clock, uint64_t *ret)`
  - `sd_dhcp_lease_get_address` (function, line 56) `int sd_dhcp_lease_get_address(sd_dhcp_lease *lease, struct in_addr *addr)`
  - `sd_dhcp_lease_get_broadcast` (function, line 67) `int sd_dhcp_lease_get_broadcast(sd_dhcp_lease *lease, struct in_addr *addr)`
  - `sd_dhcp_lease_get_lifetime` (function, line 78) `int sd_dhcp_lease_get_lifetime(sd_dhcp_lease *lease, uint64_t *ret)`
  - `sd_dhcp_lease_get_t1` (function, line 89) `int sd_dhcp_lease_get_t1(sd_dhcp_lease *lease, uint64_t *ret)`
  - `sd_dhcp_lease_get_t2` (function, line 100) `int sd_dhcp_lease_get_t2(sd_dhcp_lease *lease, uint64_t *ret)`
  - `sd_dhcp_lease_get_mtu` (function, line 138) `int sd_dhcp_lease_get_mtu(sd_dhcp_lease *lease, uint16_t *mtu)`
  - `sd_dhcp_lease_get_servers` (function, line 149) `int sd_dhcp_lease_get_servers(
                sd_dhcp_lease *lease,
                sd_dhcp_leas...`
  - `sd_dhcp_lease_get_dns` (function, line 167) `int sd_dhcp_lease_get_dns(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_ntp` (function, line 171) `int sd_dhcp_lease_get_ntp(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_sip` (function, line 174) `int sd_dhcp_lease_get_sip(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_pop3` (function, line 177) `int sd_dhcp_lease_get_pop3(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_smtp` (function, line 180) `int sd_dhcp_lease_get_smtp(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_lpr` (function, line 183) `int sd_dhcp_lease_get_lpr(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_domainname` (function, line 186) `int sd_dhcp_lease_get_domainname(sd_dhcp_lease *lease, const char **domainname)`
  - `sd_dhcp_lease_get_hostname` (function, line 197) `int sd_dhcp_lease_get_hostname(sd_dhcp_lease *lease, const char **hostname)`
  - `sd_dhcp_lease_get_root_path` (function, line 213) `int sd_dhcp_lease_get_root_path(sd_dhcp_lease *lease, const char **root_path)`
  - `sd_dhcp_lease_get_captive_portal` (function, line 224) `int sd_dhcp_lease_get_captive_portal(sd_dhcp_lease *lease, const char **ret)`
  - `sd_dhcp_lease_get_dnr` (function, line 235) `int sd_dhcp_lease_get_dnr(sd_dhcp_lease *lease, sd_dns_resolver **ret_resolvers)`
  - `sd_dhcp_lease_get_router` (function, line 246) `int sd_dhcp_lease_get_router(sd_dhcp_lease *lease, const struct in_addr **addr)`
  - `sd_dhcp_lease_get_netmask` (function, line 257) `int sd_dhcp_lease_get_netmask(sd_dhcp_lease *lease, struct in_addr *addr)`
  - `sd_dhcp_lease_get_prefix` (function, line 268) `int sd_dhcp_lease_get_prefix(sd_dhcp_lease *lease, struct in_addr *ret_prefix, uint8_t *ret_prefi...`
  - `sd_dhcp_lease_get_server_identifier` (function, line 296) `int sd_dhcp_lease_get_server_identifier(sd_dhcp_lease *lease, struct in_addr *addr)`
  - `sd_dhcp_lease_get_next_server` (function, line 307) `int sd_dhcp_lease_get_next_server(sd_dhcp_lease *lease, struct in_addr *addr)`
  - `dhcp_lease_get_routes` (function, line 323) `static int dhcp_lease_get_routes(sd_dhcp_route *routes, size_t n_routes, sd_dhcp_route ***ret)`
  - `sd_dhcp_lease_get_static_routes` (function, line 344) `int sd_dhcp_lease_get_static_routes(sd_dhcp_lease *lease, sd_dhcp_route ***ret)`
  - `sd_dhcp_lease_get_classless_routes` (function, line 350) `int sd_dhcp_lease_get_classless_routes(sd_dhcp_lease *lease, sd_dhcp_route ***ret)`
  - `sd_dhcp_lease_get_search_domains` (function, line 356) `int sd_dhcp_lease_get_search_domains(sd_dhcp_lease *lease, char ***domains)`
  - `sd_dhcp_lease_get_6rd` (function, line 371) `int sd_dhcp_lease_get_6rd(
                sd_dhcp_lease *lease,
                uint8_t *ret_ipv...`
  - `sd_dhcp_lease_has_6rd` (function, line 398) `int sd_dhcp_lease_has_6rd(sd_dhcp_lease *lease)`
  - `sd_dhcp_lease_get_vendor_specific` (function, line 402) `int sd_dhcp_lease_get_vendor_specific(sd_dhcp_lease *lease, const void **data, size_t *data_len)`
  - `dhcp_lease_free` (function, line 415) `static sd_dhcp_lease *dhcp_lease_free(sd_dhcp_lease *lease)`
  - `lease_parse_be32_seconds` (function, line 447) `static int lease_parse_be32_seconds(const uint8_t *option, size_t len, bool max_as_infinity, usec...`
  - `lease_parse_u16` (function, line 458) `static int lease_parse_u16(const uint8_t *option, size_t len, uint16_t *ret, uint16_t min)`
  - `lease_parse_be32` (function, line 472) `static int lease_parse_be32(const uint8_t *option, size_t len, be32_t *ret)`
  - `lease_parse_domain` (function, line 483) `static int lease_parse_domain(const uint8_t *option, size_t len, char **domain)`
  - `lease_parse_fqdn` (function, line 511) `static int lease_parse_fqdn(const uint8_t *option, size_t len, char **fqdn)`
  - `lease_parse_captive_portal` (function, line 563) `static int lease_parse_captive_portal(const uint8_t *option, size_t len, char **uri)`
  - `lease_parse_in_addrs` (function, line 579) `static int lease_parse_in_addrs(const uint8_t *option, size_t len, struct in_addr **addresses, si...`
  - `lease_parse_sip_server` (function, line 602) `static int lease_parse_sip_server(const uint8_t *option, size_t len, struct in_addr **sips, size_...`
  - `lease_parse_dns_name` (function, line 623) `static int lease_parse_dns_name(const uint8_t *optval, size_t optlen, char **ret)`
  - `lease_parse_dnr` (function, line 640) `static int lease_parse_dnr(const uint8_t *option, size_t len, sd_dns_resolver **dnr, size_t *n_dnr)`
  - `lease_parse_static_routes` (function, line 756) `static int lease_parse_static_routes(sd_dhcp_lease *lease, const uint8_t *option, size_t len)`
  - `lease_parse_classless_routes` (function, line 800) `static int lease_parse_classless_routes(sd_dhcp_lease *lease, const uint8_t *option, size_t len)`
  - `lease_parse_6rd` (function, line 843) `static int lease_parse_6rd(sd_dhcp_lease *lease, const uint8_t *option, size_t len)`
  - `dhcp_lease_parse_options` (function, line 898) `int dhcp_lease_parse_options(uint8_t code, uint8_t len, const void *option, void *userdata)`
  - `dhcp_lease_parse_search_domains` (function, line 1143) `int dhcp_lease_parse_search_domains(const uint8_t *option, size_t len, char ***domains)`
  - `dhcp_lease_insert_private_option` (function, line 1233) `int dhcp_lease_insert_private_option(sd_dhcp_lease *lease, uint8_t tag, const void *data, uint8_t...`
  - `LIST_FOREACH` (function, line 1238) `LIST_FOREACH(options, cur, lease->private_options)`
  - `dhcp_lease_new` (function, line 1265) `int dhcp_lease_new(sd_dhcp_lease **ret)`
  - `dhcp_lease_save` (function, line 1278) `int dhcp_lease_save(sd_dhcp_lease *lease, const char *lease_file)`
  - `LIST_FOREACH` (function, line 1427) `LIST_FOREACH(options, option, lease->private_options)`
  - `private_options_free` (function, line 1449) `static char **private_options_free(char **options)`
  - `dhcp_lease_load` (function, line 1460) `int dhcp_lease_load(sd_dhcp_lease **ret, const char *lease_file)`
  - `dhcp_lease_set_default_subnet_mask` (function, line 1753) `int dhcp_lease_set_default_subnet_mask(sd_dhcp_lease *lease)`
  - `sd_dhcp_lease_get_client_id` (function, line 1778) `int sd_dhcp_lease_get_client_id(sd_dhcp_lease *lease, const sd_dhcp_client_id **ret)`
  - `dhcp_lease_set_client_id` (function, line 1790) `int dhcp_lease_set_client_id(sd_dhcp_lease *lease, const sd_dhcp_client_id *client_id)`
  - `sd_dhcp_lease_get_timezone` (function, line 1801) `int sd_dhcp_lease_get_timezone(sd_dhcp_lease *lease, const char **ret)`
  - `sd_dhcp_route_get_destination` (function, line 1812) `int sd_dhcp_route_get_destination(sd_dhcp_route *route, struct in_addr *destination)`
  - `sd_dhcp_route_get_destination_prefix_length` (function, line 1820) `int sd_dhcp_route_get_destination_prefix_length(sd_dhcp_route *route, uint8_t *length)`
  - `sd_dhcp_route_get_gateway` (function, line 1828) `int sd_dhcp_route_get_gateway(sd_dhcp_route *route, struct in_addr *gateway)`
  - `assert` (function, line 36) `assert(lease);`
  - `triple_timestamp_now` (function, line 40) `else triple_timestamp_now(&lease->timestamp);`
  - `assert_return` (function, line 45) `assert_return(lease, -EINVAL);`
  - `DEFINE_GET_TIMESTAMP` (function, line 134) `DEFINE_GET_TIMESTAMP(lifetime);`
  - `free` (function, line 422) `free(option->data);`
  - `dns_resolver_done_many` (function, line 436) `dns_resolver_done_many(lease->dnr, lease->n_dnr);`
  - `strv_free` (function, line 441) `strv_free(lease->search_domains);`
  - `mfree` (function, line 443) `return mfree(lease);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 445) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp_lease, sd_dhcp_lease, dhcp_lease_free);`
  - `memcpy` (function, line 479) `memcpy(ret, option, 4);`
  - `free_and_replace` (function, line 508) `return free_and_replace(*domain, normalized);`
  - `CLEANUP_ARRAY` (function, line 645) `CLEANUP_ARRAY(res_list, n_resolvers, dns_resolver_done_many);`
  - `log_debug` (function, line 692) `log_debug("Received ADN-only DNRv4 option, ignoring.");`
  - `sd_dns_resolver_done` (function, line 693) `sd_dns_resolver_done(&res);`
  - `typesafe_qsort` (function, line 747) `typesafe_qsort(res_list, n_resolvers, dns_resolver_prio_compare);`
  - `assert_se` (function, line 769) `assert_se(lease_parse_be32(option, 4, &dst.s_addr) >= 0);`
  - `log_debug_errno` (function, line 1009) `log_debug_errno(r, "Failed to parse domain name, ignoring: %m");`
  - `strv_free_and_replace` (function, line 1228) `strv_free_and_replace(*domains, names);`
  - `LIST_INSERT_BEFORE` (function, line 1261) `LIST_INSERT_BEFORE(options, lease->private_options, before, option);`
  - `fprintf` (function, line 1301) `fprintf(f, "# This is private data. Do not parse.\n");`
  - `fputs` (function, line 1315) `fputs("ROUTER=", f);`
  - `serialize_in_addrs` (function, line 1316) `serialize_in_addrs(f, addresses, r, NULL, NULL);`
  - `fputc` (function, line 1317) `fputc('\n', f);`
  - `serialize_dnr` (function, line 1359) `serialize_dnr(f, resolvers, r, NULL);`
  - `fputstrv` (function, line 1384) `fputstrv(f, search_domains, NULL, NULL);`
  - `xsprintf` (function, line 1430) `xsprintf(key, "OPTION_%" PRIu8, option->tag);`
  - `free_many_charp` (function, line 1453) `free_many_charp(options, SD_DHCP_OPTION_PRIVATE_LAST - SD_DHCP_OPTION_PRIVATE_BASE + 1);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1458) `DEFINE_TRIVIAL_CLEANUP_FUNC(char**, private_options_free);`
  - `DEFINE_GET_TIMESTAMP` (macro, line 111) `#define DEFINE_GET_TIMESTAMP(name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/parse-util.h`, `src/basic/sort-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/unaligned.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd-network/network-internal.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp-lease.h`

## src/libsystemd-network/sd-dhcp-server-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SavedInfo` (struct, line 467)
  - `boot_id` (type_alias, line 466) `typedef struct SavedInfo { sd_id128_t boot_id;`
  - `dhcp_server_lease_free` (function, line 21) `static sd_dhcp_server_lease* dhcp_server_lease_free(sd_dhcp_server_lease *lease)`
  - `dhcp_server_put_lease` (function, line 46) `int dhcp_server_put_lease(sd_dhcp_server *server, sd_dhcp_server_lease *lease, bool is_static)`
  - `dhcp_server_set_lease` (function, line 67) `int dhcp_server_set_lease(sd_dhcp_server *server, be32_t address, DHCPRequest *req, usec_t expira...`
  - `dhcp_server_cleanup_expired_leases` (function, line 126) `int dhcp_server_cleanup_expired_leases(sd_dhcp_server *server)`
  - `HASHMAP_FOREACH` (function, line 137) `HASHMAP_FOREACH(lease, server->bound_leases_by_client_id)
                if (lease->expiration <...`
  - `dhcp_server_get_static_lease` (function, line 146) `sd_dhcp_server_lease* dhcp_server_get_static_lease(sd_dhcp_server *server, const DHCPRequest *req)`
  - `sd_dhcp_server_set_static_lease` (function, line 180) `int sd_dhcp_server_set_static_lease(
                sd_dhcp_server *server,
                cons...`
  - `dhcp_server_lease_append_json` (function, line 239) `static int dhcp_server_lease_append_json(sd_dhcp_server_lease *lease, sd_json_variant **ret)`
  - `sd_json_buildo` (function, line 243) `return sd_json_buildo(
                        ret,
                        SD_JSON_BUILD_PAIR_BY...`
  - `dhcp_server_bound_leases_append_json` (function, line 253) `int dhcp_server_bound_leases_append_json(sd_dhcp_server *server, sd_json_variant **v)`
  - `HASHMAP_FOREACH` (function, line 270) `HASHMAP_FOREACH(lease, server->bound_leases_by_client_id)`
  - `dhcp_server_static_leases_append_json` (function, line 294) `int dhcp_server_static_leases_append_json(sd_dhcp_server *server, sd_json_variant **v)`
  - `HASHMAP_FOREACH` (function, line 302) `HASHMAP_FOREACH(lease, server->static_leases_by_client_id)`
  - `dhcp_server_save_leases` (function, line 317) `int dhcp_server_save_leases(sd_dhcp_server *server)`
  - `SD_JSON_BUILD_PAIR_ID128` (function, line 341) `SD_JSON_BUILD_PAIR_ID128("BootID", boot_id),
                        JSON_BUILD_PAIR_IN4_ADDR("Ad...`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 343) `SD_JSON_BUILD_PAIR_UNSIGNED("PrefixLength",
                                                    i...`
  - `json_dispatch_chaddr` (function, line 378) `static int json_dispatch_chaddr(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_dhcp_lease` (function, line 394) `static int json_dispatch_dhcp_lease(sd_dhcp_server *server, sd_json_variant *v, bool use_boottime)`
  - `saved_info_done` (function, line 473) `static void saved_info_done(SavedInfo *info)`
  - `load_leases_file` (function, line 480) `static int load_leases_file(int dir_fd, const char *path, SavedInfo *ret)`
  - `dhcp_server_load_leases` (function, line 510) `int dhcp_server_load_leases(sd_dhcp_server *server)`
  - `dhcp_server_leases_file_get_server_address` (function, line 545) `int dhcp_server_leases_file_get_server_address(
                int dir_fd,
                const...`
  - `hashmap_remove_value` (function, line 27) `hashmap_remove_value(lease->server->bound_leases_by_address, UINT32_TO_PTR(lease->address), lease);`
  - `free` (function, line 32) `free(lease->hostname);`
  - `mfree` (function, line 34) `return mfree(lease);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 36) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp_server_lease, sd_dhcp_server_lease, dhcp_server_lease_free);`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 38) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( dhcp_server_lease_hash_ops, sd_dhcp_client_id, client_id_hash_func, client_id_compare_func, sd_dhcp_server_lease, sd_dhcp_server_lease_unref);`
  - `assert` (function, line 49) `assert(server);`
  - `TAKE_PTR` (function, line 90) `TAKE_PTR(lease);`
  - `memcpy` (function, line 110) `memcpy(lease->chaddr, req->message->chaddr, req->message->hlen);`
  - `log_dhcp_server` (function, line 140) `log_dhcp_server(server, "CLEAN (0x%x)", be32toh(lease->address));`
  - `sd_dhcp_server_lease_unref` (function, line 141) `sd_dhcp_server_lease_unref(lease);`
  - `assert_return` (function, line 191) `assert_return(server, -EINVAL);`
  - `JSON_BUILD_PAIR_STRING_NON_EMPTY` (function, line 248) `JSON_BUILD_PAIR_STRING_NON_EMPTY("Hostname", lease->hostname), SD_JSON_BUILD_PAIR_UNSIGNED("HardwareAddressType", lease->htype), SD_JSON_BUILD_PAIR_UNSIGNED("HardwareAddressLength", lease->hlen), SD_J`
  - `json_variant_set_field_non_null` (function, line 291) `return json_variant_set_field_non_null(v, "Leases", array);`
  - `CLEANUP_TMPFILE_AT` (function, line 362) `CLEANUP_TMPFILE_AT(server->lease_dir_fd, temp_path);`
  - `sd_json_variant_unref` (function, line 477) `sd_json_variant_unref(info->leases);`
  - `sd_json_dispatch` (function, line 507) `return sd_json_dispatch(v, dispatch_lease_file_table, SD_JSON_ALLOW_EXTENSIONS, ret);`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 536) `JSON_VARIANT_ARRAY_FOREACH(i, info.leases) RET_GATHER(r, json_dispatch_dhcp_lease(server, i, /* use_boottime= */ sd_id128_equal(info.boot_id, boot_id)));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/mkdir.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/dns-domain.h`, `src/systemd/sd-event.h`

## src/libsystemd-network/sd-dhcp-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server_on_lease_change` (function, line 32) `static void server_on_lease_change(sd_dhcp_server *server)`
  - `sd_dhcp_server_configure_pool` (function, line 50) `int sd_dhcp_server_configure_pool(
                sd_dhcp_server *server,
                const ...`
  - `sd_dhcp_server_is_running` (function, line 107) `int sd_dhcp_server_is_running(sd_dhcp_server *server)`
  - `sd_dhcp_server_is_in_relay_mode` (function, line 114) `int sd_dhcp_server_is_in_relay_mode(sd_dhcp_server *server)`
  - `dhcp_server_free` (function, line 120) `static sd_dhcp_server *dhcp_server_free(sd_dhcp_server *server)`
  - `sd_dhcp_server_new` (function, line 155) `int sd_dhcp_server_new(sd_dhcp_server **ret, int ifindex)`
  - `sd_dhcp_server_set_ifname` (function, line 185) `int sd_dhcp_server_set_ifname(sd_dhcp_server *server, const char *ifname)`
  - `sd_dhcp_server_get_ifname` (function, line 195) `int sd_dhcp_server_get_ifname(sd_dhcp_server *server, const char **ret)`
  - `sd_dhcp_server_attach_event` (function, line 210) `int sd_dhcp_server_attach_event(sd_dhcp_server *server, sd_event *event, int64_t priority)`
  - `sd_dhcp_server_detach_event` (function, line 229) `int sd_dhcp_server_detach_event(sd_dhcp_server *server)`
  - `sd_dhcp_server_get_event` (function, line 237) `sd_event *sd_dhcp_server_get_event(sd_dhcp_server *server)`
  - `sd_dhcp_server_set_boot_server_address` (function, line 243) `int sd_dhcp_server_set_boot_server_address(sd_dhcp_server *server, const struct in_addr *address)`
  - `sd_dhcp_server_set_boot_server_name` (function, line 254) `int sd_dhcp_server_set_boot_server_name(sd_dhcp_server *server, const char *name)`
  - `sd_dhcp_server_set_boot_filename` (function, line 270) `int sd_dhcp_server_set_boot_filename(sd_dhcp_server *server, const char *filename)`
  - `sd_dhcp_server_stop` (function, line 279) `int sd_dhcp_server_stop(sd_dhcp_server *server)`
  - `dhcp_request_contains` (function, line 300) `static bool dhcp_request_contains(DHCPRequest *req, uint8_t option)`
  - `dhcp_server_send_unicast_raw` (function, line 309) `static int dhcp_server_send_unicast_raw(
                sd_dhcp_server *server,
                ...`
  - `dhcp_server_send_udp` (function, line 343) `static int dhcp_server_send_udp(sd_dhcp_server *server, be32_t destination,
                     ...`
  - `requested_broadcast` (function, line 398) `static bool requested_broadcast(DHCPMessage *message)`
  - `dhcp_server_send` (function, line 403) `static int dhcp_server_send(
                sd_dhcp_server *server,
                uint8_t hlen...`
  - `dhcp_server_send_packet` (function, line 429) `int dhcp_server_send_packet(sd_dhcp_server *server,
                            DHCPRequest *req,...`
  - `server_message_init` (function, line 499) `static int server_message_init(
                sd_dhcp_server *server,
                DHCPPacke...`
  - `dhcp_server_append_static_hostname` (function, line 536) `static int dhcp_server_append_static_hostname(
                sd_dhcp_server *server,
          ...`
  - `server_send_offer_or_ack` (function, line 594) `static int server_send_offer_or_ack(
                sd_dhcp_server *server,
                DHCP...`
  - `ORDERED_SET_FOREACH` (function, line 710) `ORDERED_SET_FOREACH(j, server->extra_options)`
  - `server_send_nak_or_ignore` (function, line 742) `static int server_send_nak_or_ignore(sd_dhcp_server *server, bool init_reboot, DHCPRequest *req)`
  - `server_send_forcerenew` (function, line 766) `static int server_send_forcerenew(
                sd_dhcp_server *server,
                be32_t...`
  - `parse_request` (function, line 802) `static int parse_request(uint8_t code, uint8_t len, const void *option, void *userdata)`
  - `dhcp_request_free` (function, line 860) `static DHCPRequest* dhcp_request_free(DHCPRequest *req)`
  - `ensure_sane_request` (function, line 870) `static int ensure_sane_request(sd_dhcp_server *server, DHCPRequest *req, DHCPMessage *message)`
  - `request_set_timestamp` (function, line 929) `static void request_set_timestamp(DHCPRequest *req, const triple_timestamp *timestamp)`
  - `request_get_lifetime_timestamp` (function, line 938) `static int request_get_lifetime_timestamp(DHCPRequest *req, clockid_t clock, usec_t *ret)`
  - `address_is_in_pool` (function, line 954) `static bool address_is_in_pool(sd_dhcp_server *server, be32_t address)`
  - `append_agent_information_option` (function, line 973) `static int append_agent_information_option(sd_dhcp_server *server, DHCPMessage *message, size_t o...`
  - `dhcp_server_relay_message` (function, line 994) `static int dhcp_server_relay_message(sd_dhcp_server *server, DHCPMessage *message, size_t opt_len...`
  - `server_ack_request` (function, line 1050) `static int server_ack_request(sd_dhcp_server *server, DHCPRequest *req, be32_t address)`
  - `address_available` (function, line 1077) `static bool address_available(sd_dhcp_server *server, be32_t address)`
  - `dhcp_server_handle_message` (function, line 1090) `int dhcp_server_handle_message(sd_dhcp_server *server, DHCPMessage *message, size_t length, const...`
  - `relay_agent_information_length` (function, line 1288) `static size_t relay_agent_information_length(const char* agent_circuit_id, const char* agent_remo...`
  - `server_receive_message` (function, line 1297) `static int server_receive_message(sd_event_source *s, int fd,
                                  u...`
  - `dhcp_server_update_lease_servers` (function, line 1362) `static void dhcp_server_update_lease_servers(sd_dhcp_server *server)`
  - `sd_dhcp_server_start` (function, line 1374) `int sd_dhcp_server_start(sd_dhcp_server *server)`
  - `sd_dhcp_server_forcerenew` (function, line 1448) `int sd_dhcp_server_forcerenew(sd_dhcp_server *server)`
  - `sd_dhcp_server_set_bind_to_interface` (function, line 1463) `int sd_dhcp_server_set_bind_to_interface(sd_dhcp_server *server, int enabled)`
  - `sd_dhcp_server_set_timezone` (function, line 1475) `int sd_dhcp_server_set_timezone(sd_dhcp_server *server, const char *tz)`
  - `sd_dhcp_server_set_domain_name` (function, line 1491) `int sd_dhcp_server_set_domain_name(sd_dhcp_server *server, const char *domain_name)`
  - `sd_dhcp_server_set_max_lease_time` (function, line 1507) `int sd_dhcp_server_set_max_lease_time(sd_dhcp_server *server, uint64_t t)`
  - `sd_dhcp_server_set_default_lease_time` (function, line 1514) `int sd_dhcp_server_set_default_lease_time(sd_dhcp_server *server, uint64_t t)`
  - `sd_dhcp_server_set_ipv6_only_preferred_usec` (function, line 1521) `int sd_dhcp_server_set_ipv6_only_preferred_usec(sd_dhcp_server *server, uint64_t t)`
  - `sd_dhcp_server_set_rapid_commit` (function, line 1534) `int sd_dhcp_server_set_rapid_commit(sd_dhcp_server *server, int enabled)`
  - `sd_dhcp_server_set_servers` (function, line 1541) `int sd_dhcp_server_set_servers(
                sd_dhcp_server *server,
                sd_dhcp_l...`
  - `sd_dhcp_server_set_dns` (function, line 1570) `int sd_dhcp_server_set_dns(sd_dhcp_server *server, const struct in_addr dns[], size_t n)`
  - `sd_dhcp_server_set_ntp` (function, line 1574) `int sd_dhcp_server_set_ntp(sd_dhcp_server *server, const struct in_addr ntp[], size_t n)`
  - `sd_dhcp_server_set_sip` (function, line 1577) `int sd_dhcp_server_set_sip(sd_dhcp_server *server, const struct in_addr sip[], size_t n)`
  - `sd_dhcp_server_set_pop3` (function, line 1580) `int sd_dhcp_server_set_pop3(sd_dhcp_server *server, const struct in_addr pop3[], size_t n)`
  - `sd_dhcp_server_set_smtp` (function, line 1583) `int sd_dhcp_server_set_smtp(sd_dhcp_server *server, const struct in_addr smtp[], size_t n)`
  - `sd_dhcp_server_set_lpr` (function, line 1586) `int sd_dhcp_server_set_lpr(sd_dhcp_server *server, const struct in_addr lpr[], size_t n)`
  - `sd_dhcp_server_set_router` (function, line 1589) `int sd_dhcp_server_set_router(sd_dhcp_server *server, const struct in_addr *router)`
  - `sd_dhcp_server_add_option` (function, line 1603) `int sd_dhcp_server_add_option(sd_dhcp_server *server, sd_dhcp_option *v)`
  - `sd_dhcp_server_add_vendor_option` (function, line 1617) `int sd_dhcp_server_add_vendor_option(sd_dhcp_server *server, sd_dhcp_option *v)`
  - `sd_dhcp_server_set_callback` (function, line 1632) `int sd_dhcp_server_set_callback(sd_dhcp_server *server, sd_dhcp_server_callback_t cb, void *userd...`
  - `sd_dhcp_server_set_relay_target` (function, line 1641) `int sd_dhcp_server_set_relay_target(sd_dhcp_server *server, const struct in_addr *address)`
  - `sd_dhcp_server_set_relay_agent_information` (function, line 1652) `int sd_dhcp_server_set_relay_agent_information(
                sd_dhcp_server *server,
         ...`
  - `sd_dhcp_server_set_lease_file` (function, line 1680) `int sd_dhcp_server_set_lease_file(sd_dhcp_server *server, int dir_fd, const char *path)`
  - `find_lease_address` (function, line 1714) `static int find_lease_address(Hashmap *h, const char *name, struct in_addr *ret)`
  - `HASHMAP_FOREACH` (function, line 1721) `HASHMAP_FOREACH(lease, h)`
  - `sd_dhcp_server_get_lease_address_by_name` (function, line 1736) `int sd_dhcp_server_get_lease_address_by_name(sd_dhcp_server *server, const char *name, struct in_...`
  - `assert` (function, line 35) `assert(server);`
  - `assert_return` (function, line 60) `assert_return(server, -EINVAL);`
  - `assert_se` (function, line 65) `assert_se(in4_addr_prefixlen_to_netmask(&netmask_addr, prefixlen));`
  - `in4_addr_is_set` (function, line 117) `return in4_addr_is_set(&server->relay_target);`
  - `sd_event_unref` (function, line 125) `sd_event_unref(server->event);`
  - `free` (function, line 127) `free(server->boot_server_name);`
  - `ordered_set_free` (function, line 140) `ordered_set_free(server->extra_options);`
  - `safe_close` (function, line 146) `safe_close(server->lease_dir_fd);`
  - `mfree` (function, line 151) `return mfree(server);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 153) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp_server, sd_dhcp_server, dhcp_server_free);`
  - `free_and_strdup` (function, line 192) `return free_and_strdup(&server->ifname, ifname);`
  - `memchr` (function, line 306) `return memchr(req->parameter_request_list, option, req->parameter_request_list_len);`
  - `memcpy` (function, line 331) `memcpy(link.ll.sll_addr, chaddr, hlen);`
  - `dhcp_packet_append_ip_headers` (function, line 336) `dhcp_packet_append_ip_headers(packet, server->address, DHCP_PORT_SERVER, packet->dhcp.yiaddr, DHCP_PORT_CLIENT, len, -1);`
  - `dhcp_network_send_raw_socket` (function, line 340) `return dhcp_network_send_raw_socket(server->fd_raw, &link, packet, len);`
  - `be32toh` (function, line 522) `be32toh(req->message->xid), req->message->htype, req->message->hlen, req->message->chaddr, type, req->max_optlen, &optoffset);`
  - `dhcp_option_append` (function, line 584) `return dhcp_option_append( &packet->dhcp, req->max_optlen, offset, /* overload= */ 0, SD_DHCP_OPTION_FQDN, 3 + r, buffer);`
  - `strlen` (function, line 652) `strlen(server->boot_server_name), server->boot_server_name);`
  - `log_dhcp_server` (function, line 762) `log_dhcp_server(server, "NAK (0x%x)", be32toh(req->message->xid));`
  - `free_and_replace` (function, line 844) `else free_and_replace(req->hostname, p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 868) `DEFINE_TRIVIAL_CLEANUP_FUNC(DHCPRequest*, dhcp_request_free);`
  - `triple_timestamp_now` (function, line 935) `else triple_timestamp_now(&req->timestamp);`
  - `siphash24_init` (function, line 1157) `siphash24_init(&state, HASH_KEY.bytes);`
  - `client_id_hash_func` (function, line 1159) `client_id_hash_func(&req->client_id, &state);`
  - `sd_dhcp_server_lease_unref` (function, line 1278) `sd_dhcp_server_lease_unref(existing_lease);`
  - `log_dhcp_server_errno` (function, line 1320) `log_dhcp_server_errno(server, datagram_size, "Failed to determine datagram size to read, ignoring: %m");`
  - `sd_dhcp_option_ref` (function, line 1613) `sd_dhcp_option_ref(v);`
  - `close_and_replace` (function, line 1709) `close_and_replace(server->lease_dir_fd, fd);`
  - `DHCP_DEFAULT_LEASE_TIME_USEC` (macro, line 29) `#define DHCP_DEFAULT_LEASE_TIME_USEC`
  - `DHCP_MAX_LEASE_TIME_USEC` (macro, line 31) `#define DHCP_MAX_LEASE_TIME_USEC`
  - `HASH_KEY` (macro, line 1088) `#define HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/memory-util.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/network-common.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`
- Imported by: `src/libsystemd-network/fuzz-dhcp-server-relay.c`, `src/libsystemd-network/fuzz-dhcp-server.c`

## src/libsystemd-network/sd-dhcp6-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_dhcp6_client_set_callback` (function, line 37) `int sd_dhcp6_client_set_callback(
                sd_dhcp6_client *client,
                sd_dhc...`
  - `dhcp6_client_set_state_callback` (function, line 50) `int dhcp6_client_set_state_callback(
                sd_dhcp6_client *client,
                sd_...`
  - `sd_dhcp6_client_set_ifindex` (function, line 63) `int sd_dhcp6_client_set_ifindex(sd_dhcp6_client *client, int ifindex)`
  - `sd_dhcp6_client_set_ifname` (function, line 72) `int sd_dhcp6_client_set_ifname(sd_dhcp6_client *client, const char *ifname)`
  - `sd_dhcp6_client_get_ifname` (function, line 82) `int sd_dhcp6_client_get_ifname(sd_dhcp6_client *client, const char **ret)`
  - `sd_dhcp6_client_set_local_address` (function, line 97) `int sd_dhcp6_client_set_local_address(
                sd_dhcp6_client *client,
                c...`
  - `sd_dhcp6_client_set_mac` (function, line 111) `int sd_dhcp6_client_set_mac(
                sd_dhcp6_client *client,
                const uint8...`
  - `sd_dhcp6_client_set_prefix_delegation_hint` (function, line 140) `int sd_dhcp6_client_set_prefix_delegation_hint(
                sd_dhcp6_client *client,
        ...`
  - `sd_dhcp6_client_add_vendor_option` (function, line 171) `int sd_dhcp6_client_add_vendor_option(sd_dhcp6_client *client, sd_dhcp6_option *v)`
  - `client_ensure_duid` (function, line 192) `static int client_ensure_duid(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_set_duid_llt` (function, line 207) `int sd_dhcp6_client_set_duid_llt(sd_dhcp6_client *client, uint64_t llt_time)`
  - `sd_dhcp6_client_set_duid_ll` (function, line 219) `int sd_dhcp6_client_set_duid_ll(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_set_duid_en` (function, line 232) `int sd_dhcp6_client_set_duid_en(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_set_duid_uuid` (function, line 245) `int sd_dhcp6_client_set_duid_uuid(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_set_duid_raw` (function, line 258) `int sd_dhcp6_client_set_duid_raw(sd_dhcp6_client *client, uint16_t duid_type, const uint8_t *duid...`
  - `sd_dhcp6_client_set_duid` (function, line 272) `int sd_dhcp6_client_set_duid(sd_dhcp6_client *client, const sd_dhcp_duid *duid)`
  - `sd_dhcp6_client_get_duid` (function, line 281) `int sd_dhcp6_client_get_duid(sd_dhcp6_client *client, const sd_dhcp_duid **ret)`
  - `sd_dhcp6_client_get_duid_as_string` (function, line 292) `int sd_dhcp6_client_get_duid_as_string(sd_dhcp6_client *client, char **ret)`
  - `sd_dhcp6_client_set_iaid` (function, line 302) `int sd_dhcp6_client_set_iaid(sd_dhcp6_client *client, uint32_t iaid)`
  - `client_ensure_iaid` (function, line 313) `static int client_ensure_iaid(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_get_iaid` (function, line 335) `int sd_dhcp6_client_get_iaid(sd_dhcp6_client *client, uint32_t *iaid)`
  - `sd_dhcp6_client_set_fqdn` (function, line 347) `int sd_dhcp6_client_set_fqdn(
                sd_dhcp6_client *client,
                const char...`
  - `sd_dhcp6_client_set_information_request` (function, line 362) `int sd_dhcp6_client_set_information_request(sd_dhcp6_client *client, int enabled)`
  - `sd_dhcp6_client_get_information_request` (function, line 371) `int sd_dhcp6_client_get_information_request(sd_dhcp6_client *client, int *enabled)`
  - `be16_compare_func` (function, line 380) `static int be16_compare_func(const be16_t *a, const be16_t *b)`
  - `sd_dhcp6_client_set_request_option` (function, line 384) `int sd_dhcp6_client_set_request_option(sd_dhcp6_client *client, uint16_t option)`
  - `sd_dhcp6_client_set_request_mud_url` (function, line 407) `int sd_dhcp6_client_set_request_mud_url(sd_dhcp6_client *client, const char *mudurl)`
  - `sd_dhcp6_client_set_request_user_class` (function, line 417) `int sd_dhcp6_client_set_request_user_class(sd_dhcp6_client *client, char * const *user_class)`
  - `STRV_FOREACH` (function, line 424) `STRV_FOREACH(p, user_class)`
  - `sd_dhcp6_client_set_request_vendor_class` (function, line 438) `int sd_dhcp6_client_set_request_vendor_class(sd_dhcp6_client *client, char * const *vendor_class)`
  - `STRV_FOREACH` (function, line 445) `STRV_FOREACH(p, vendor_class)`
  - `sd_dhcp6_client_get_prefix_delegation` (function, line 459) `int sd_dhcp6_client_get_prefix_delegation(sd_dhcp6_client *client, int *delegation)`
  - `sd_dhcp6_client_set_prefix_delegation` (function, line 468) `int sd_dhcp6_client_set_prefix_delegation(sd_dhcp6_client *client, int delegation)`
  - `sd_dhcp6_client_get_address_request` (function, line 477) `int sd_dhcp6_client_get_address_request(sd_dhcp6_client *client, int *request)`
  - `sd_dhcp6_client_set_address_request` (function, line 486) `int sd_dhcp6_client_set_address_request(sd_dhcp6_client *client, int request)`
  - `dhcp6_client_set_transaction_id` (function, line 495) `int dhcp6_client_set_transaction_id(sd_dhcp6_client *client, uint32_t transaction_id)`
  - `sd_dhcp6_client_set_rapid_commit` (function, line 506) `int sd_dhcp6_client_set_rapid_commit(sd_dhcp6_client *client, int enable)`
  - `sd_dhcp6_client_set_send_release` (function, line 514) `int sd_dhcp6_client_set_send_release(sd_dhcp6_client *client, int enable)`
  - `sd_dhcp6_client_get_lease` (function, line 521) `int sd_dhcp6_client_get_lease(sd_dhcp6_client *client, sd_dhcp6_lease **ret)`
  - `sd_dhcp6_client_add_option` (function, line 533) `int sd_dhcp6_client_add_option(sd_dhcp6_client *client, sd_dhcp6_option *v)`
  - `client_set_state` (function, line 547) `static void client_set_state(sd_dhcp6_client *client, DHCP6State state)`
  - `dhcp6_client_get_state` (function, line 562) `int dhcp6_client_get_state(sd_dhcp6_client *client)`
  - `client_notify` (function, line 568) `static void client_notify(sd_dhcp6_client *client, int event)`
  - `client_cleanup` (function, line 575) `static void client_cleanup(sd_dhcp6_client *client)`
  - `client_stop` (function, line 594) `static void client_stop(sd_dhcp6_client *client, int error)`
  - `client_append_common_options_in_managed_mode` (function, line 604) `static int client_append_common_options_in_managed_mode(
                sd_dhcp6_client *client,...`
  - `client_message_type_from_state` (function, line 657) `static DHCP6MessageType client_message_type_from_state(sd_dhcp6_client *client)`
  - `client_append_oro` (function, line 678) `static int client_append_oro(sd_dhcp6_client *client, uint8_t **buf, size_t *offset)`
  - `client_append_mudurl` (function, line 730) `static int client_append_mudurl(sd_dhcp6_client *client, uint8_t **buf, size_t *offset)`
  - `dhcp6_client_send_message` (function, line 746) `int dhcp6_client_send_message(sd_dhcp6_client *client)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 827) `ORDERED_HASHMAP_FOREACH(j, client->extra_options)`
  - `client_timeout_compute_random` (function, line 851) `static usec_t client_timeout_compute_random(usec_t val)`
  - `client_timeout_resend` (function, line 855) `static int client_timeout_resend(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_start_transaction` (function, line 942) `static int client_start_transaction(sd_dhcp6_client *client, DHCP6State state)`
  - `client_timeout_expire` (function, line 998) `static int client_timeout_expire(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_timeout_t2` (function, line 1019) `static int client_timeout_t2(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_timeout_t1` (function, line 1032) `static int client_timeout_t1(sd_event_source *s, uint64_t usec, void *userdata)`
  - `client_enter_bound_state` (function, line 1044) `static int client_enter_bound_state(sd_dhcp6_client *client)`
  - `log_invalid_message_type` (function, line 1126) `static int log_invalid_message_type(sd_dhcp6_client *client, const DHCP6Message *message)`
  - `client_process_information` (function, line 1141) `static int client_process_information(
                sd_dhcp6_client *client,
                D...`
  - `client_process_reply` (function, line 1175) `static int client_process_reply(
                sd_dhcp6_client *client,
                DHCP6Me...`
  - `client_process_advertise_or_rapid_commit_reply` (function, line 1217) `static int client_process_advertise_or_rapid_commit_reply(
                sd_dhcp6_client *clien...`
  - `client_receive_message` (function, line 1286) `static int client_receive_message(
                sd_event_source *s,
                int fd, ui...`
  - `client_send_release` (function, line 1381) `static int client_send_release(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_stop` (function, line 1399) `int sd_dhcp6_client_stop(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_is_running` (function, line 1420) `int sd_dhcp6_client_is_running(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_start` (function, line 1427) `int sd_dhcp6_client_start(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_attach_event` (function, line 1494) `int sd_dhcp6_client_attach_event(sd_dhcp6_client *client, sd_event *event, int64_t priority)`
  - `sd_dhcp6_client_detach_event` (function, line 1514) `int sd_dhcp6_client_detach_event(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_get_event` (function, line 1523) `sd_event *sd_dhcp6_client_get_event(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_attach_device` (function, line 1529) `int sd_dhcp6_client_attach_device(sd_dhcp6_client *client, sd_device *dev)`
  - `dhcp6_client_free` (function, line 1535) `static sd_dhcp6_client *dhcp6_client_free(sd_dhcp6_client *client)`
  - `sd_dhcp6_client_new` (function, line 1567) `int sd_dhcp6_client_new(sd_dhcp6_client **ret)`
  - `_cleanup_` (function, line 34) `_cleanup_(sd_dhcp6_client_unrefp) _unused_ sd_dhcp6_client *_dont_destroy_##client = sd_dhcp6_client_ref(client) static int client_start_transaction(sd_dhcp6_client *client, DHCP6State state);`
  - `assert_return` (function, line 42) `assert_return(client, -EINVAL);`
  - `free_and_strdup` (function, line 79) `return free_and_strdup(&client->ifname, ifname);`
  - `hw_addr_set` (function, line 136) `hw_addr_set(&client->hw_addr, addr, addr_len);`
  - `dhcp6_ia_clear_addresses` (function, line 153) `dhcp6_ia_clear_addresses(&client->ia_pd);`
  - `LIST_PREPEND` (function, line 167) `LIST_PREPEND(addresses, client->ia_pd.addresses, TAKE_PTR(prefix));`
  - `ordered_set_clear` (function, line 180) `ordered_set_clear(client->vendor_options);`
  - `sd_dhcp6_option_ref` (function, line 187) `sd_dhcp6_option_ref(v);`
  - `assert` (function, line 194) `assert(client);`
  - `sd_dhcp_duid_to_string` (function, line 299) `return sd_dhcp_duid_to_string(&client->duid, ret);`
  - `CMP` (function, line 382) `return CMP(be16toh(*a), be16toh(*b));`
  - `typesafe_qsort` (function, line 404) `typesafe_qsort(client->req_opts, client->n_req_opts, be16_compare_func);`
  - `strv_free_and_replace` (function, line 435) `return strv_free_and_replace(client->user_class, s);`
  - `SET_FLAG` (function, line 472) `SET_FLAG(client->request_ia, DHCP6_REQUEST_IA_PD, delegation);`
  - `assert_se` (function, line 498) `assert_se(network_test_mode_enabled());`
  - `log_dhcp6_client` (function, line 553) `log_dhcp6_client(client, "State changed: %s -> %s", dhcp6_state_to_string(client->state), dhcp6_state_to_string(state));`
  - `DHCP6_CLIENT_DONT_DESTROY` (function, line 596) `DHCP6_CLIENT_DONT_DESTROY(client);`
  - `assert_not_reached` (function, line 674) `default: assert_not_reached();`
  - `memcpy_safe` (function, line 695) `memcpy_safe(p, client->req_opts, n * sizeof(be16_t));`
  - `dhcp6_option_append` (function, line 727) `return dhcp6_option_append(buf, offset, SD_DHCP6_OPTION_ORO, n * sizeof(be16_t), req_opts);`
  - `usec_sub_unsigned` (function, line 853) `return usec_sub_unsigned(val, random_u64_range(val / 10));`
  - `event_source_disable` (function, line 1077) `event_source_disable(client->timeout_t1);`
  - `log_dhcp6_client_errno` (function, line 1137) `else return log_dhcp6_client_errno(client, SYNTHETIC_ERRNO(EINVAL), "Received unsupported message type %u, ignoring.", message->type);`
  - `sd_dhcp6_lease_unref` (function, line 1163) `sd_dhcp6_lease_unref(client->lease);`
  - `triple_timestamp_from_cmsg` (function, line 1348) `triple_timestamp_from_cmsg(&t, &msg);`
  - `device_unref_and_replace` (function, line 1532) `return device_unref_and_replace(client->dev, dev);`
  - `sd_event_source_disable_unref` (function, line 1541) `sd_event_source_disable_unref(client->receive_message);`
  - `sd_event_unref` (function, line 1547) `sd_event_unref(client->event);`
  - `sd_device_unref` (function, line 1550) `sd_device_unref(client->dev);`
  - `free` (function, line 1552) `free(client->req_opts);`
  - `ordered_hashmap_free` (function, line 1557) `ordered_hashmap_free(client->extra_options);`
  - `ordered_set_free` (function, line 1558) `ordered_set_free(client->vendor_options);`
  - `strv_free` (function, line 1559) `strv_free(client->user_class);`
  - `mfree` (function, line 1562) `return mfree(client);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 1565) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp6_client, sd_dhcp6_client, dhcp6_client_free);`
  - `DHCP6_CLIENT_DONT_DESTROY` (macro, line 32) `#define DHCP6_CLIENT_DONT_DESTROY(client)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/ordered-set.h`, `src/basic/random-util.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_infiniband.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/dns-domain.h`, `src/shared/web-util.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-dhcp6-option.h`

## src/libsystemd-network/sd-dhcp6-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_lease_set_timestamp` (function, line 22) `static void dhcp6_lease_set_timestamp(sd_dhcp6_lease *lease, const triple_timestamp *timestamp)`
  - `sd_dhcp6_lease_get_timestamp` (function, line 31) `int sd_dhcp6_lease_get_timestamp(sd_dhcp6_lease *lease, clockid_t clock, uint64_t *ret)`
  - `dhcp6_lease_set_lifetime` (function, line 44) `static void dhcp6_lease_set_lifetime(sd_dhcp6_lease *lease)`
  - `dhcp6_lease_set_server_address` (function, line 120) `static void dhcp6_lease_set_server_address(sd_dhcp6_lease *lease, const struct in6_addr *server_a...`
  - `sd_dhcp6_lease_get_server_address` (function, line 129) `int sd_dhcp6_lease_get_server_address(sd_dhcp6_lease *lease, struct in6_addr *ret)`
  - `dhcp6_ia_clear_addresses` (function, line 137) `void dhcp6_ia_clear_addresses(DHCP6IA *ia)`
  - `dhcp6_ia_free` (function, line 146) `DHCP6IA *dhcp6_ia_free(DHCP6IA *ia)`
  - `dhcp6_lease_set_clientid` (function, line 155) `int dhcp6_lease_set_clientid(sd_dhcp6_lease *lease, const uint8_t *id, size_t len)`
  - `dhcp6_lease_get_clientid` (function, line 173) `int dhcp6_lease_get_clientid(sd_dhcp6_lease *lease, uint8_t **ret_id, size_t *ret_len)`
  - `dhcp6_lease_set_serverid` (function, line 187) `int dhcp6_lease_set_serverid(sd_dhcp6_lease *lease, const uint8_t *id, size_t len)`
  - `dhcp6_lease_get_serverid` (function, line 205) `int dhcp6_lease_get_serverid(sd_dhcp6_lease *lease, uint8_t **ret_id, size_t *ret_len)`
  - `dhcp6_lease_set_preference` (function, line 218) `int dhcp6_lease_set_preference(sd_dhcp6_lease *lease, uint8_t preference)`
  - `dhcp6_lease_get_preference` (function, line 225) `int dhcp6_lease_get_preference(sd_dhcp6_lease *lease, uint8_t *ret)`
  - `dhcp6_lease_set_rapid_commit` (function, line 233) `int dhcp6_lease_set_rapid_commit(sd_dhcp6_lease *lease)`
  - `dhcp6_lease_get_rapid_commit` (function, line 240) `int dhcp6_lease_get_rapid_commit(sd_dhcp6_lease *lease, bool *ret)`
  - `sd_dhcp6_lease_get_address` (function, line 248) `int sd_dhcp6_lease_get_address(sd_dhcp6_lease *lease, struct in6_addr *ret)`
  - `sd_dhcp6_lease_get_address_lifetime` (function, line 259) `int sd_dhcp6_lease_get_address_lifetime(
                sd_dhcp6_lease *lease,
                u...`
  - `sd_dhcp6_lease_address_iterator_reset` (function, line 280) `int sd_dhcp6_lease_address_iterator_reset(sd_dhcp6_lease *lease)`
  - `sd_dhcp6_lease_address_iterator_next` (function, line 288) `int sd_dhcp6_lease_address_iterator_next(sd_dhcp6_lease *lease)`
  - `sd_dhcp6_lease_has_address` (function, line 296) `int sd_dhcp6_lease_has_address(sd_dhcp6_lease *lease)`
  - `sd_dhcp6_lease_get_pd_prefix` (function, line 300) `int sd_dhcp6_lease_get_pd_prefix(
                sd_dhcp6_lease *lease,
                struct i...`
  - `sd_dhcp6_lease_get_pd_lifetime` (function, line 321) `int sd_dhcp6_lease_get_pd_lifetime(
                sd_dhcp6_lease *lease,
                uint64...`
  - `sd_dhcp6_lease_pd_iterator_reset` (function, line 342) `int sd_dhcp6_lease_pd_iterator_reset(sd_dhcp6_lease *lease)`
  - `sd_dhcp6_lease_pd_iterator_next` (function, line 350) `int sd_dhcp6_lease_pd_iterator_next(sd_dhcp6_lease *lease)`
  - `sd_dhcp6_lease_has_pd_prefix` (function, line 391) `int sd_dhcp6_lease_has_pd_prefix(sd_dhcp6_lease *lease)`
  - `dhcp6_lease_add_dns` (function, line 395) `int dhcp6_lease_add_dns(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_dns` (function, line 405) `int sd_dhcp6_lease_get_dns(sd_dhcp6_lease *lease, const struct in6_addr **ret)`
  - `dhcp6_lease_add_domains` (function, line 417) `int dhcp6_lease_add_domains(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_domains` (function, line 434) `int sd_dhcp6_lease_get_domains(sd_dhcp6_lease *lease, char ***ret)`
  - `dhcp6_lease_add_dnr` (function, line 445) `static int dhcp6_lease_add_dnr(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_dnr` (function, line 531) `int sd_dhcp6_lease_get_dnr(sd_dhcp6_lease *lease, sd_dns_resolver **ret)`
  - `dhcp6_lease_add_ntp` (function, line 542) `int dhcp6_lease_add_ntp(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `dhcp6_lease_add_sntp` (function, line 590) `int dhcp6_lease_add_sntp(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_ntp_addrs` (function, line 601) `int sd_dhcp6_lease_get_ntp_addrs(sd_dhcp6_lease *lease, const struct in6_addr **ret)`
  - `sd_dhcp6_lease_get_ntp_fqdn` (function, line 620) `int sd_dhcp6_lease_get_ntp_fqdn(sd_dhcp6_lease *lease, char ***ret)`
  - `dhcp6_lease_add_sip_addrs` (function, line 631) `int dhcp6_lease_add_sip_addrs(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_sip_addrs` (function, line 641) `int sd_dhcp6_lease_get_sip_addrs(sd_dhcp6_lease *lease, const struct in6_addr **ret)`
  - `dhcp6_lease_add_sip_domains` (function, line 653) `int dhcp6_lease_add_sip_domains(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_sip_domains` (function, line 670) `int sd_dhcp6_lease_get_sip_domains(sd_dhcp6_lease *lease, char ***ret)`
  - `dhcp6_lease_set_fqdn` (function, line 681) `int dhcp6_lease_set_fqdn(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_fqdn` (function, line 703) `int sd_dhcp6_lease_get_fqdn(sd_dhcp6_lease *lease, const char **ret)`
  - `dhcp6_lease_set_captive_portal` (function, line 714) `int dhcp6_lease_set_captive_portal(sd_dhcp6_lease *lease, const uint8_t *optval, size_t optlen)`
  - `sd_dhcp6_lease_get_captive_portal` (function, line 731) `int sd_dhcp6_lease_get_captive_portal(sd_dhcp6_lease *lease, const char **ret)`
  - `sd_dhcp6_lease_get_vendor_options` (function, line 742) `int sd_dhcp6_lease_get_vendor_options(sd_dhcp6_lease *lease, sd_dhcp6_option ***ret)`
  - `dhcp6_lease_insert_vendor_option` (function, line 763) `static int dhcp6_lease_insert_vendor_option(
                sd_dhcp6_lease *lease,
             ...`
  - `dhcp6_lease_add_vendor_option` (function, line 791) `static int dhcp6_lease_add_vendor_option(sd_dhcp6_lease *lease, const uint8_t *optval, size_t opt...`
  - `dhcp6_lease_parse_message` (function, line 819) `static int dhcp6_lease_parse_message(
                sd_dhcp6_client *client,
                sd...`
  - `dhcp6_lease_free` (function, line 1067) `static sd_dhcp6_lease *dhcp6_lease_free(sd_dhcp6_lease *lease)`
  - `dhcp6_lease_new` (function, line 1093) `int dhcp6_lease_new(sd_dhcp6_lease **ret)`
  - `dhcp6_lease_new_from_message` (function, line 1110) `int dhcp6_lease_new_from_message(
                sd_dhcp6_client *client,
                const ...`
  - `assert` (function, line 24) `assert(lease);`
  - `triple_timestamp_now` (function, line 28) `else triple_timestamp_now(&lease->timestamp);`
  - `assert_return` (function, line 33) `assert_return(lease, -EINVAL);`
  - `LIST_FOREACH` (function, line 54) `LIST_FOREACH(addresses, a, lease->ia_na->addresses) min_valid_lt = MIN(min_valid_lt, be32_sec_to_usec(a->iaaddr.lifetime_valid, /* max_as_infinity= */ true));`
  - `DEFINE_GET_TIME_FUNCTIONS` (function, line 116) `DEFINE_GET_TIME_FUNCTIONS(t1, lifetime_t1);`
  - `mfree` (function, line 152) `return mfree(ia);`
  - `free_and_replace` (function, line 167) `free_and_replace(lease->clientid, clientid);`
  - `DEFINE_GET_TIMESTAMP2` (function, line 388) `DEFINE_GET_TIMESTAMP2(address);`
  - `dhcp6_option_parse_addresses` (function, line 402) `return dhcp6_option_parse_addresses(optval, optlen, &lease->dns, &lease->dns_count);`
  - `strv_extend_strv_consume` (function, line 431) `return strv_extend_strv_consume(&lease->domains, TAKE_PTR(domains), /* filter_duplicates= */ true);`
  - `strv_length` (function, line 443) `return strv_length(lease->domains);`
  - `typesafe_qsort` (function, line 526) `typesafe_qsort(lease->dnr, lease->n_dnr, dns_resolver_prio_compare);`
  - `set_size` (function, line 760) `return set_size(lease->vendor_options);`
  - `set_ensure_consume` (function, line 788) `return set_ensure_consume(&lease->vendor_options, &dhcp6_option_hash_ops, TAKE_PTR(option));`
  - `log_dhcp6_client` (function, line 841) `log_dhcp6_client(client, "Ignoring %zu invalid byte(s) at the end of the packet", len - offset);`
  - `log_dhcp6_client_errno` (function, line 909) `log_dhcp6_client_errno(client, r, "Failed to parse IA_NA option, ignoring: %m");`
  - `free_and_replace_full` (function, line 917) `free_and_replace_full(lease->ia_na, ia, dhcp6_ia_free);`
  - `set_free` (function, line 1071) `set_free(lease->vendor_options);`
  - `free` (function, line 1073) `free(lease->sorted_vendor_options);`
  - `dns_resolver_done_many` (function, line 1079) `dns_resolver_done_many(lease->dnr, lease->n_dnr);`
  - `strv_free` (function, line 1082) `strv_free(lease->domains);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 1091) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_dhcp6_lease, sd_dhcp6_lease, dhcp6_lease_free);`
  - `IRT_DEFAULT` (macro, line 19) `#define IRT_DEFAULT`
  - `IRT_MINIMUM` (macro, line 21) `#define IRT_MINIMUM`
  - `DEFINE_GET_TIME_FUNCTIONS` (macro, line 78) `#define DEFINE_GET_TIME_FUNCTIONS(name, val)`
  - `DEFINE_GET_TIMESTAMP2` (macro, line 358) `#define DEFINE_GET_TIMESTAMP2(name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/network-common.h`, `src/shared/dns-domain.h`, `src/systemd/sd-dhcp6-option.h`

## src/libsystemd-network/sd-dns-resolver.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_dns_resolver_done` (function, line 12) `void sd_dns_resolver_done(sd_dns_resolver *res)`
  - `sd_dns_resolver_unref` (function, line 20) `sd_dns_resolver *sd_dns_resolver_unref(sd_dns_resolver *res)`
  - `dns_resolver_done_many` (function, line 28) `void dns_resolver_done_many(sd_dns_resolver resolvers[], size_t n)`
  - `dns_resolver_prio_compare` (function, line 37) `int dns_resolver_prio_compare(const sd_dns_resolver *a, const sd_dns_resolver *b)`
  - `sd_dns_resolver_get_priority` (function, line 41) `int sd_dns_resolver_get_priority(sd_dns_resolver *res, uint16_t *ret_priority)`
  - `sd_dns_resolver_get_adn` (function, line 49) `int sd_dns_resolver_get_adn(sd_dns_resolver *res, const char **ret_adn)`
  - `sd_dns_resolver_get_inet_addresses` (function, line 61) `int sd_dns_resolver_get_inet_addresses(sd_dns_resolver *res, const struct in_addr **ret_addrs, si...`
  - `sd_dns_resolver_get_inet6_addresses` (function, line 84) `int sd_dns_resolver_get_inet6_addresses(sd_dns_resolver *res, const struct in6_addr **ret_addrs, ...`
  - `sd_dns_resolver_get_alpn` (function, line 107) `int sd_dns_resolver_get_alpn(sd_dns_resolver *res, sd_dns_alpn_flags *ret_alpn)`
  - `sd_dns_resolver_get_port` (function, line 119) `int sd_dns_resolver_get_port(sd_dns_resolver *res, uint16_t *ret_port)`
  - `sd_dns_resolver_get_dohpath` (function, line 128) `int sd_dns_resolver_get_dohpath(sd_dns_resolver *res, const char **ret_dohpath)`
  - `siphash24_compress_resolver` (function, line 140) `void siphash24_compress_resolver(const sd_dns_resolver *res, struct siphash *state)`
  - `dns_resolver_transports_to_strv` (function, line 155) `int dns_resolver_transports_to_strv(sd_dns_alpn_flags transports, char ***ret)`
  - `dnr_parse_svc_params` (function, line 181) `int dnr_parse_svc_params(const uint8_t *option, size_t len, sd_dns_resolver *resolver)`
  - `dns_resolvers_to_dot_addrs` (function, line 300) `int dns_resolvers_to_dot_addrs(const sd_dns_resolver *resolvers, size_t n_resolvers,
            ...`
  - `FOREACH_ARRAY` (function, line 310) `FOREACH_ARRAY(res, resolvers, n_resolvers)`
  - `FOREACH_ARRAY` (function, line 314) `FOREACH_ARRAY(i, res->addrs, res->n_addrs)`
  - `dns_resolvers_to_dot_strv` (function, line 340) `int dns_resolvers_to_dot_strv(const sd_dns_resolver *resolvers, size_t n_resolvers, char ***ret_n...`
  - `FOREACH_ARRAY` (function, line 355) `FOREACH_ARRAY(addr, addrs, n)`
  - `assert` (function, line 14) `assert(res);`
  - `mfree` (function, line 26) `return mfree(res);`
  - `free` (function, line 34) `free(resolvers);`
  - `CMP` (function, line 39) `return CMP(ASSERT_PTR(a)->priority, ASSERT_PTR(b)->priority);`
  - `assert_return` (function, line 43) `assert_return(res, -EINVAL);`
  - `siphash24_compress_typesafe` (function, line 143) `siphash24_compress_typesafe(res->priority, state);`
  - `siphash24_compress_string` (function, line 147) `siphash24_compress_string(res->auth_name, state);`
  - `free_and_replace` (function, line 297) `free_and_replace(resolver->dohpath, dohpath);`
  - `CLEANUP_ARRAY` (function, line 309) `CLEANUP_ARRAY(addrs, n, in_addr_full_array_free);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/shared/dns-packet.h`, `src/shared/socket-netlink.h`

## src/libsystemd-network/sd-ipv4acd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_ipv4acd` (struct, line 58)
  - `IPv4ACDState` (enum, line 46)
  - `ipv4acd_set_state` (function, line 112) `static void ipv4acd_set_state(sd_ipv4acd *acd, IPv4ACDState st, bool reset_counter)`
  - `ipv4acd_reset` (function, line 127) `static void ipv4acd_reset(sd_ipv4acd *acd)`
  - `ipv4acd_free` (function, line 138) `static sd_ipv4acd *ipv4acd_free(sd_ipv4acd *acd)`
  - `sd_ipv4acd_new` (function, line 150) `int sd_ipv4acd_new(sd_ipv4acd **ret)`
  - `ipv4acd_client_notify` (function, line 172) `static void ipv4acd_client_notify(sd_ipv4acd *acd, int event)`
  - `sd_ipv4acd_stop` (function, line 181) `int sd_ipv4acd_stop(sd_ipv4acd *acd)`
  - `ipv4acd_set_next_wakeup` (function, line 203) `static int ipv4acd_set_next_wakeup(sd_ipv4acd *acd, usec_t usec, usec_t random_usec)`
  - `ipv4acd_on_timeout` (function, line 222) `static int ipv4acd_on_timeout(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ipv4acd_arp_conflict` (function, line 321) `static bool ipv4acd_arp_conflict(sd_ipv4acd *acd, const struct ether_arp *arp, bool announced)`
  - `ipv4acd_on_conflict` (function, line 354) `static void ipv4acd_on_conflict(sd_ipv4acd *acd)`
  - `ipv4acd_on_packet` (function, line 365) `static int ipv4acd_on_packet(
                sd_event_source *s,
                int fd,
       ...`
  - `sd_ipv4acd_set_ifindex` (function, line 437) `int sd_ipv4acd_set_ifindex(sd_ipv4acd *acd, int ifindex)`
  - `sd_ipv4acd_get_ifindex` (function, line 447) `int sd_ipv4acd_get_ifindex(sd_ipv4acd *acd)`
  - `sd_ipv4acd_set_ifname` (function, line 454) `int sd_ipv4acd_set_ifname(sd_ipv4acd *acd, const char *ifname)`
  - `sd_ipv4acd_set_timeout` (function, line 464) `int sd_ipv4acd_set_timeout(sd_ipv4acd *acd, uint64_t usec)`
  - `sd_ipv4acd_get_ifname` (function, line 477) `int sd_ipv4acd_get_ifname(sd_ipv4acd *acd, const char **ret)`
  - `sd_ipv4acd_set_mac` (function, line 492) `int sd_ipv4acd_set_mac(sd_ipv4acd *acd, const struct ether_addr *addr)`
  - `sd_ipv4acd_detach_event` (function, line 514) `int sd_ipv4acd_detach_event(sd_ipv4acd *acd)`
  - `sd_ipv4acd_attach_event` (function, line 522) `int sd_ipv4acd_attach_event(sd_ipv4acd *acd, sd_event *event, int64_t priority)`
  - `sd_ipv4acd_set_callback` (function, line 541) `int sd_ipv4acd_set_callback(sd_ipv4acd *acd, sd_ipv4acd_callback_t cb, void *userdata)`
  - `sd_ipv4acd_set_check_mac_callback` (function, line 550) `int sd_ipv4acd_set_check_mac_callback(sd_ipv4acd *acd, sd_ipv4acd_check_mac_callback_t cb, void *...`
  - `sd_ipv4acd_set_address` (function, line 558) `int sd_ipv4acd_set_address(sd_ipv4acd *acd, const struct in_addr *address)`
  - `sd_ipv4acd_get_address` (function, line 590) `int sd_ipv4acd_get_address(sd_ipv4acd *acd, struct in_addr *address)`
  - `sd_ipv4acd_is_running` (function, line 599) `int sd_ipv4acd_is_running(sd_ipv4acd *acd)`
  - `sd_ipv4acd_is_bound` (function, line 606) `int sd_ipv4acd_is_bound(sd_ipv4acd *acd)`
  - `sd_ipv4acd_start` (function, line 612) `int sd_ipv4acd_start(sd_ipv4acd *acd, bool reset_conflicts)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 110) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(ipv4acd_state, IPv4ACDState);`
  - `assert` (function, line 114) `assert(acd);`
  - `sd_event_source_unref` (function, line 143) `sd_event_source_unref(acd->timer_event_source);`
  - `free` (function, line 145) `free(acd->ifname);`
  - `mfree` (function, line 146) `return mfree(acd);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 148) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_ipv4acd, sd_ipv4acd, ipv4acd_free);`
  - `assert_return` (function, line 153) `assert_return(ret, -EINVAL);`
  - `log_ipv4acd` (function, line 194) `log_ipv4acd(acd, "STOPPED");`
  - `assert_se` (function, line 213) `assert_se(sd_event_now(acd->event, CLOCK_BOOTTIME, &time_now) >= 0);`
  - `event_reset_time` (function, line 215) `return event_reset_time(acd->event, &acd->timer_event_source, CLOCK_BOOTTIME, time_now + next_timeout, 0, ipv4acd_on_timeout, acd, acd->event_priority, "ipv4acd-timer", true);`
  - `log_ipv4acd_errno` (function, line 256) `log_ipv4acd_errno(acd, r, "Failed to send ARP probe: %m");`
  - `assert_not_reached` (function, line 310) `default: assert_not_reached();`
  - `free_and_strdup` (function, line 461) `return free_and_strdup(&acd->ifname, ifname);`
  - `CLAMP` (function, line 473) `CLAMP(usec, 1U * USEC_PER_MSEC, 1U * USEC_PER_MINUTE), TOTAL_TIME_UNITS);`
  - `IN_SET` (function, line 609) `return IN_SET(acd->state, IPV4ACD_STATE_ANNOUNCING, IPV4ACD_STATE_RUNNING);`
  - `close_and_replace` (function, line 632) `close_and_replace(acd->fd, r);`
  - `PROBE_WAIT` (macro, line 27) `#define PROBE_WAIT`
  - `PROBE_MIN` (macro, line 28) `#define PROBE_MIN`
  - `PROBE_MAX` (macro, line 29) `#define PROBE_MAX`
  - `ANNOUNCE_WAIT` (macro, line 30) `#define ANNOUNCE_WAIT`
  - `TOTAL_TIME_UNITS` (macro, line 31) `#define TOTAL_TIME_UNITS`
  - `ANNOUNCE_INTERVAL_USEC` (macro, line 34) `#define ANNOUNCE_INTERVAL_USEC`
  - `RATE_LIMIT_INTERVAL_USEC` (macro, line 35) `#define RATE_LIMIT_INTERVAL_USEC`
  - `DEFEND_INTERVAL_USEC` (macro, line 36) `#define DEFEND_INTERVAL_USEC`
  - `PROBE_NUM` (macro, line 39) `#define PROBE_NUM`
  - `ANNOUNCE_NUM` (macro, line 40) `#define ANNOUNCE_NUM`
  - `MAX_CONFLICTS` (macro, line 41) `#define MAX_CONFLICTS`
  - `DEFAULT_ACD_TIMEOUT_USEC` (macro, line 44) `#define DEFAULT_ACD_TIMEOUT_USEC`
  - `log_ipv4acd_errno` (macro, line 89) `#define log_ipv4acd_errno(acd, error, fmt, ...)`
  - `log_ipv4acd` (macro, line 95) `#define log_ipv4acd(acd, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/netinet/if_ether.h`, `src/include/musl/stdio.h`, `src/libsystemd-network/arp-util.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-ipv4acd.h`

## src/libsystemd-network/sd-ipv4ll.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_ipv4ll` (struct, line 23)
  - `ipv4ll_free` (function, line 60) `static sd_ipv4ll *ipv4ll_free(sd_ipv4ll *ll)`
  - `sd_ipv4ll_new` (function, line 69) `int sd_ipv4ll_new(sd_ipv4ll **ret)`
  - `sd_ipv4ll_stop` (function, line 98) `int sd_ipv4ll_stop(sd_ipv4ll *ll)`
  - `sd_ipv4ll_set_ifindex` (function, line 105) `int sd_ipv4ll_set_ifindex(sd_ipv4ll *ll, int ifindex)`
  - `sd_ipv4ll_get_ifindex` (function, line 113) `int sd_ipv4ll_get_ifindex(sd_ipv4ll *ll)`
  - `sd_ipv4ll_set_ifname` (function, line 120) `int sd_ipv4ll_set_ifname(sd_ipv4ll *ll, const char *ifname)`
  - `sd_ipv4ll_get_ifname` (function, line 127) `int sd_ipv4ll_get_ifname(sd_ipv4ll *ll, const char **ret)`
  - `sd_ipv4ll_set_mac` (function, line 133) `int sd_ipv4ll_set_mac(sd_ipv4ll *ll, const struct ether_addr *addr)`
  - `sd_ipv4ll_set_timeout` (function, line 148) `int sd_ipv4ll_set_timeout(sd_ipv4ll *ll, uint64_t usec)`
  - `sd_ipv4ll_detach_event` (function, line 154) `int sd_ipv4ll_detach_event(sd_ipv4ll *ll)`
  - `sd_ipv4ll_attach_event` (function, line 160) `int sd_ipv4ll_attach_event(sd_ipv4ll *ll, sd_event *event, int64_t priority)`
  - `sd_ipv4ll_set_callback` (function, line 166) `int sd_ipv4ll_set_callback(sd_ipv4ll *ll, sd_ipv4ll_callback_t cb, void *userdata)`
  - `sd_ipv4ll_set_check_mac_callback` (function, line 175) `int sd_ipv4ll_set_check_mac_callback(sd_ipv4ll *ll, sd_ipv4ll_check_mac_callback_t cb, void *user...`
  - `sd_ipv4ll_get_address` (function, line 184) `int sd_ipv4ll_get_address(sd_ipv4ll *ll, struct in_addr *address)`
  - `sd_ipv4ll_set_address_seed` (function, line 196) `int sd_ipv4ll_set_address_seed(sd_ipv4ll *ll, uint64_t seed)`
  - `sd_ipv4ll_is_running` (function, line 206) `int sd_ipv4ll_is_running(sd_ipv4ll *ll)`
  - `sd_ipv4ll_set_address` (function, line 213) `int sd_ipv4ll_set_address(sd_ipv4ll *ll, const struct in_addr *address)`
  - `ipv4ll_pick_address` (function, line 231) `static int ipv4ll_pick_address(sd_ipv4ll *ll)`
  - `sd_ipv4ll_set_address` (function, line 250) `return sd_ipv4ll_set_address(ll, &(struct in_addr)`
  - `ipv4ll_start_internal` (function, line 255) `static int ipv4ll_start_internal(sd_ipv4ll *ll, bool reset_generation)`
  - `sd_ipv4ll_start` (function, line 291) `int sd_ipv4ll_start(sd_ipv4ll *ll)`
  - `sd_ipv4ll_restart` (function, line 300) `int sd_ipv4ll_restart(sd_ipv4ll *ll)`
  - `ipv4ll_client_notify` (function, line 306) `static void ipv4ll_client_notify(sd_ipv4ll *ll, int event)`
  - `ipv4ll_on_acd` (function, line 313) `void ipv4ll_on_acd(sd_ipv4acd *acd, int event, void *userdata)`
  - `ipv4ll_check_mac` (function, line 357) `static int ipv4ll_check_mac(sd_ipv4acd *acd, const struct ether_addr *mac, void *userdata)`
  - `log_interface_prefix_full_errno` (function, line 48) `log_interface_prefix_full_errno( \ "IPv4LL: ", \ sd_ipv4ll, ll, \ error, fmt, ##__VA_ARGS__) #define log_ipv4ll(ll, fmt, ...) \ log_interface_prefix_full_errno_zerook( \ "IPv4LL: ", \ sd_ipv4ll, ll, \`
  - `assert` (function, line 62) `assert(ll);`
  - `sd_ipv4acd_unref` (function, line 63) `sd_ipv4acd_unref(ll->acd);`
  - `mfree` (function, line 65) `return mfree(ll);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 67) `DEFINE_TRIVIAL_REF_UNREF_FUNC(sd_ipv4ll, sd_ipv4ll, ipv4ll_free);`
  - `assert_return` (function, line 73) `assert_return(ret, -EINVAL);`
  - `sd_ipv4acd_stop` (function, line 102) `return sd_ipv4acd_stop(ll->acd);`
  - `sd_ipv4acd_set_ifindex` (function, line 110) `return sd_ipv4acd_set_ifindex(ll->acd, ifindex);`
  - `sd_ipv4acd_get_ifindex` (function, line 117) `return sd_ipv4acd_get_ifindex(ll->acd);`
  - `sd_ipv4acd_set_ifname` (function, line 124) `return sd_ipv4acd_set_ifname(ll->acd, ifname);`
  - `sd_ipv4acd_get_ifname` (function, line 130) `return sd_ipv4acd_get_ifname(ll->acd, ret);`
  - `sd_ipv4acd_set_timeout` (function, line 151) `return sd_ipv4acd_set_timeout(ll->acd, usec);`
  - `sd_ipv4acd_detach_event` (function, line 157) `return sd_ipv4acd_detach_event(ll->acd);`
  - `sd_ipv4acd_attach_event` (function, line 163) `return sd_ipv4acd_attach_event(ll->acd, event, priority);`
  - `sd_ipv4acd_is_running` (function, line 210) `return sd_ipv4acd_is_running(ll->acd);`
  - `IN_SET` (function, line 247) `IN_SET(be32toh(addr) & 0x0000FF00U, 0x0000U, 0xFF00U));`
  - `log_ipv4ll` (function, line 248) `log_ipv4ll(ll, "Picked new IP address %s.", IN4_ADDR_TO_STRING((const struct in_addr*) &addr));`
  - `IPV4LL_DONT_DESTROY` (function, line 316) `IPV4LL_DONT_DESTROY(ll);`
  - `assert_not_reached` (function, line 347) `default: assert_not_reached();`
  - `IPV4LL_NETWORK` (macro, line 16) `#define IPV4LL_NETWORK`
  - `IPV4LL_NETMASK` (macro, line 18) `#define IPV4LL_NETMASK`
  - `IPV4LL_DONT_DESTROY` (macro, line 19) `#define IPV4LL_DONT_DESTROY(ll)`
  - `log_ipv4ll_errno` (macro, line 46) `#define log_ipv4ll_errno(ll, error, fmt, ...)`
  - `log_ipv4ll` (macro, line 52) `#define log_ipv4ll(ll, fmt, ...)`
  - `PICK_HASH_KEY` (macro, line 229) `#define PICK_HASH_KEY`
  - `MAC_HASH_KEY` (macro, line 253) `#define MAC_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/basic/siphash24.h`, `src/basic/sparse-endian.h`, `src/libsystemd-network/network-common.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-ipv4acd.h`, `src/systemd/sd-ipv4ll.h`

## src/libsystemd-network/sd-lldp-rx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_rx_flush_neighbors` (function, line 36) `static void lldp_rx_flush_neighbors(sd_lldp_rx *lldp_rx)`
  - `lldp_rx_callback` (function, line 42) `static void lldp_rx_callback(sd_lldp_rx *lldp_rx, sd_lldp_rx_event_t event, sd_lldp_neighbor *n)`
  - `lldp_rx_make_space` (function, line 53) `static int lldp_rx_make_space(sd_lldp_rx *lldp_rx, size_t extra)`
  - `lldp_rx_keep_neighbor` (function, line 89) `static bool lldp_rx_keep_neighbor(sd_lldp_rx *lldp_rx, sd_lldp_neighbor *n)`
  - `lldp_rx_add_neighbor` (function, line 114) `static int lldp_rx_add_neighbor(sd_lldp_rx *lldp_rx, sd_lldp_neighbor *n)`
  - `lldp_rx_handle_datagram` (function, line 177) `static int lldp_rx_handle_datagram(sd_lldp_rx *lldp_rx, sd_lldp_neighbor *n)`
  - `lldp_rx_receive_datagram` (function, line 195) `static int lldp_rx_receive_datagram(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `lldp_rx_reset` (function, line 241) `static void lldp_rx_reset(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_is_running` (function, line 249) `int sd_lldp_rx_is_running(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_start` (function, line 256) `int sd_lldp_rx_start(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_stop` (function, line 290) `int sd_lldp_rx_stop(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_attach_event` (function, line 302) `int sd_lldp_rx_attach_event(sd_lldp_rx *lldp_rx, sd_event *event, int64_t priority)`
  - `sd_lldp_rx_detach_event` (function, line 322) `int sd_lldp_rx_detach_event(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_get_event` (function, line 332) `sd_event* sd_lldp_rx_get_event(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_set_callback` (function, line 338) `int sd_lldp_rx_set_callback(sd_lldp_rx *lldp_rx, sd_lldp_rx_callback_t cb, void *userdata)`
  - `sd_lldp_rx_set_ifindex` (function, line 347) `int sd_lldp_rx_set_ifindex(sd_lldp_rx *lldp_rx, int ifindex)`
  - `sd_lldp_rx_set_ifname` (function, line 356) `int sd_lldp_rx_set_ifname(sd_lldp_rx *lldp_rx, const char *ifname)`
  - `sd_lldp_rx_get_ifname` (function, line 366) `int sd_lldp_rx_get_ifname(sd_lldp_rx *lldp_rx, const char **ret)`
  - `lldp_rx_free` (function, line 381) `static sd_lldp_rx *lldp_rx_free(sd_lldp_rx *lldp_rx)`
  - `sd_lldp_rx_new` (function, line 399) `int sd_lldp_rx_new(sd_lldp_rx **ret)`
  - `on_timer_event` (function, line 419) `static int on_timer_event(sd_event_source *s, uint64_t usec, void *userdata)`
  - `lldp_rx_start_timer` (function, line 438) `static int lldp_rx_start_timer(sd_lldp_rx *lldp_rx, sd_lldp_neighbor *neighbor)`
  - `neighbor_compare_func` (function, line 458) `static int neighbor_compare_func(sd_lldp_neighbor * const *a, sd_lldp_neighbor * const *b)`
  - `sd_lldp_rx_get_neighbors` (function, line 467) `int sd_lldp_rx_get_neighbors(sd_lldp_rx *lldp_rx, sd_lldp_neighbor ***ret)`
  - `lldp_rx_build_neighbors_json` (function, line 496) `int lldp_rx_build_neighbors_json(sd_lldp_rx *lldp_rx, sd_json_variant **ret)`
  - `HASHMAP_FOREACH` (function, line 505) `HASHMAP_FOREACH(n, lldp_rx->neighbor_by_id)`
  - `sd_lldp_rx_set_neighbors_max` (function, line 520) `int sd_lldp_rx_set_neighbors_max(sd_lldp_rx *lldp_rx, uint64_t m)`
  - `sd_lldp_rx_match_capabilities` (function, line 530) `int sd_lldp_rx_match_capabilities(sd_lldp_rx *lldp_rx, uint16_t mask)`
  - `sd_lldp_rx_set_filter_address` (function, line 539) `int sd_lldp_rx_set_filter_address(sd_lldp_rx *lldp_rx, const struct ether_addr *addr)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 34) `DEFINE_STRING_TABLE_LOOKUP(lldp_rx_event, sd_lldp_rx_event_t);`
  - `assert` (function, line 38) `assert(lldp_rx);`
  - `hashmap_clear` (function, line 39) `hashmap_clear(lldp_rx->neighbor_by_id);`
  - `log_lldp_rx` (function, line 49) `log_lldp_rx(lldp_rx, "Invoking callback for '%s' event.", lldp_rx_event_to_string(event));`
  - `sd_lldp_neighbor_ref` (function, line 69) `sd_lldp_neighbor_ref(n);`
  - `lldp_neighbor_unlink` (function, line 80) `remove_one: lldp_neighbor_unlink(n);`
  - `assert_se` (function, line 160) `assert_se(hashmap_remove(lldp_rx->neighbor_by_id, &n->id) == n);`
  - `log_lldp_rx_errno` (function, line 208) `log_lldp_rx_errno(lldp_rx, space, "Failed to determine datagram size to read, ignoring: %m");`
  - `log_oom_debug` (function, line 214) `log_oom_debug();`
  - `triple_timestamp_now` (function, line 235) `else triple_timestamp_now(&n->timestamp);`
  - `assert_return` (function, line 259) `assert_return(lldp_rx, -EINVAL);`
  - `free_and_strdup` (function, line 363) `return free_and_strdup(&lldp_rx->ifname, ifname);`
  - `hashmap_free` (function, line 391) `hashmap_free(lldp_rx->neighbor_by_id);`
  - `prioq_free` (function, line 393) `prioq_free(lldp_rx->neighbor_by_expiry);`
  - `free` (function, line 394) `free(lldp_rx->ifname);`
  - `mfree` (function, line 395) `return mfree(lldp_rx);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 397) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_lldp_rx, sd_lldp_rx, lldp_rx_free);`
  - `event_reset_time` (function, line 451) `return event_reset_time(lldp_rx->event, &lldp_rx->timer_event_source, CLOCK_BOOTTIME, n->until, 0, on_timer_event, lldp_rx, lldp_rx->event_priority, "lldp-rx-timer", true);`
  - `lldp_neighbor_id_compare_func` (function, line 464) `return lldp_neighbor_id_compare_func(&(*a)->id, &(*b)->id);`
  - `typesafe_qsort` (function, line 491) `typesafe_qsort(l, k, neighbor_compare_func);`
  - `zero` (function, line 548) `else zero(lldp_rx->filter_address);`
  - `LLDP_DEFAULT_NEIGHBORS_MAX` (macro, line 25) `#define LLDP_DEFAULT_NEIGHBORS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/memory-util.h`, `src/basic/prioq.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/lldp-network.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-json.h`, `src/systemd/sd-lldp-rx.h`

## src/libsystemd-network/sd-lldp-tx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_lldp_tx` (struct, line 47)
  - `log_interface_prefix_full_errno` (function, line 72) `log_interface_prefix_full_errno(                \
                "LLDP Tx: ",                   ...`
  - `sd_lldp_tx_new` (function, line 98) `int sd_lldp_tx_new(sd_lldp_tx **ret)`
  - `sd_lldp_tx_set_ifindex` (function, line 116) `int sd_lldp_tx_set_ifindex(sd_lldp_tx *lldp_tx, int ifindex)`
  - `sd_lldp_tx_set_ifname` (function, line 124) `int sd_lldp_tx_set_ifname(sd_lldp_tx *lldp_tx, const char *ifname)`
  - `sd_lldp_tx_get_ifname` (function, line 134) `int sd_lldp_tx_get_ifname(sd_lldp_tx *lldp_tx, const char **ret)`
  - `sd_lldp_tx_set_multicast_mode` (function, line 149) `int sd_lldp_tx_set_multicast_mode(sd_lldp_tx *lldp_tx, sd_lldp_multicast_mode_t mode)`
  - `sd_lldp_tx_set_hwaddr` (function, line 157) `int sd_lldp_tx_set_hwaddr(sd_lldp_tx *lldp_tx, const struct ether_addr *hwaddr)`
  - `sd_lldp_tx_set_capabilities` (function, line 165) `int sd_lldp_tx_set_capabilities(sd_lldp_tx *lldp_tx, uint16_t supported, uint16_t enabled)`
  - `sd_lldp_tx_set_port_description` (function, line 174) `int sd_lldp_tx_set_port_description(sd_lldp_tx *lldp_tx, const char *port_description)`
  - `sd_lldp_tx_set_hostname` (function, line 184) `int sd_lldp_tx_set_hostname(sd_lldp_tx *lldp_tx, const char *hostname)`
  - `sd_lldp_tx_set_pretty_hostname` (function, line 194) `int sd_lldp_tx_set_pretty_hostname(sd_lldp_tx *lldp_tx, const char *pretty_hostname)`
  - `sd_lldp_tx_set_mud_url` (function, line 204) `int sd_lldp_tx_set_mud_url(sd_lldp_tx *lldp_tx, const char *mud_url)`
  - `sd_lldp_tx_set_vlan_id` (function, line 221) `int sd_lldp_tx_set_vlan_id(sd_lldp_tx *lldp_tx, uint16_t vlan_id)`
  - `lldp_tx_calculate_maximum_packet_size` (function, line 228) `static size_t lldp_tx_calculate_maximum_packet_size(sd_lldp_tx *lldp_tx, const char *hostname, co...`
  - `packet_append_tlv_header` (function, line 255) `static int packet_append_tlv_header(uint8_t *packet, size_t packet_size, size_t *offset, uint8_t ...`
  - `packet_append_prefixed_string` (function, line 289) `static int packet_append_prefixed_string(
                uint8_t *packet,
                size_t...`
  - `packet_append_string` (function, line 327) `static int packet_append_string(
                uint8_t *packet,
                size_t packet_s...`
  - `lldp_tx_get_machine_id` (function, line 337) `static int lldp_tx_get_machine_id(sd_id128_t *ret)`
  - `lldp_tx_create_packet` (function, line 353) `static int lldp_tx_create_packet(sd_lldp_tx *lldp_tx, size_t *ret_packet_size, uint8_t **ret_packet)`
  - `lldp_tx_send_packet` (function, line 488) `static int lldp_tx_send_packet(sd_lldp_tx *lldp_tx, size_t packet_size, const uint8_t *packet)`
  - `lldp_tx_send` (function, line 520) `static int lldp_tx_send(sd_lldp_tx *lldp_tx)`
  - `sd_lldp_tx_attach_event` (function, line 534) `int sd_lldp_tx_attach_event(sd_lldp_tx *lldp_tx, sd_event *event, int64_t priority)`
  - `sd_lldp_tx_detach_event` (function, line 553) `int sd_lldp_tx_detach_event(sd_lldp_tx *lldp_tx)`
  - `lldp_tx_get_delay` (function, line 561) `static usec_t lldp_tx_get_delay(sd_lldp_tx *lldp_tx)`
  - `lldp_tx_reset_timer` (function, line 568) `static int lldp_tx_reset_timer(sd_lldp_tx *lldp_tx)`
  - `on_timer_event` (function, line 584) `static int on_timer_event(sd_event_source *s, uint64_t usec, void *userdata)`
  - `sd_lldp_tx_is_running` (function, line 602) `int sd_lldp_tx_is_running(sd_lldp_tx *lldp_tx)`
  - `sd_lldp_tx_stop` (function, line 617) `int sd_lldp_tx_stop(sd_lldp_tx *lldp_tx)`
  - `sd_lldp_tx_start` (function, line 629) `int sd_lldp_tx_start(sd_lldp_tx *lldp_tx)`
  - `sd_lldp_tx_describe` (function, line 666) `int sd_lldp_tx_describe(sd_lldp_tx *lldp_tx, sd_json_variant **ret)`
  - `free` (function, line 87) `free(lldp_tx->port_description);`
  - `mfree` (function, line 94) `return mfree(lldp_tx);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 96) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_lldp_tx, sd_lldp_tx, lldp_tx_free);`
  - `assert_return` (function, line 101) `assert_return(ret, -EINVAL);`
  - `free_and_strdup` (function, line 131) `return free_and_strdup(&lldp_tx->ifname, ifname);`
  - `assert` (function, line 230) `assert(lldp_tx);`
  - `memcpy_safe` (function, line 318) `memcpy_safe(packet + *offset, prefix, prefix_len);`
  - `memcpy` (function, line 321) `memcpy(packet + *offset, str, len);`
  - `sd_id128_get_machine_app_specific` (function, line 350) `return sd_id128_get_machine_app_specific(LLDP_APP_ID, ret);`
  - `SD_ID128_TO_STRING` (function, line 404) `SD_ID128_TO_STRING(machine_id));`
  - `unaligned_write_be16` (function, line 417) `unaligned_write_be16(packet + offset, LLDP_TX_TTL);`
  - `usec_add` (function, line 564) `return usec_add(lldp_tx->fast_tx > 0 ? LLDP_FAST_TX_INTERVAL_USEC : LLDP_TX_INTERVAL_USEC, (usec_t) random_u64() % LLDP_TX_JITTER_USEC);`
  - `sd_event_source_set_enabled` (function, line 581) `return sd_event_source_set_enabled(lldp_tx->timer_event_source, SD_EVENT_ONESHOT);`
  - `sd_json_buildo` (function, line 709) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_ID128("ChassisID", machine_id), SD_JSON_BUILD_PAIR_BYTE_ARRAY("RawChassisID", chassis_id, chassis_id_len), SD_JSON_BUILD_PAIR_STRING("PortID", lldp_tx->i`
  - `LLDP_APP_ID` (macro, line 21) `#define LLDP_APP_ID`
  - `LLDP_FAST_TX_INIT` (macro, line 25) `#define LLDP_FAST_TX_INIT`
  - `LLDP_TX_HOLD` (macro, line 28) `#define LLDP_TX_HOLD`
  - `LLDP_TX_JITTER_USEC` (macro, line 31) `#define LLDP_TX_JITTER_USEC`
  - `LLDP_TX_INTERVAL_USEC` (macro, line 34) `#define LLDP_TX_INTERVAL_USEC`
  - `LLDP_FAST_TX_INTERVAL_USEC` (macro, line 37) `#define LLDP_FAST_TX_INTERVAL_USEC`
  - `LLDP_TX_TTL` (macro, line 38) `#define LLDP_TX_TTL`
  - `log_lldp_tx_errno` (macro, line 70) `#define log_lldp_tx_errno(lldp_tx, error, fmt, ...)`
  - `log_lldp_tx` (macro, line 76) `#define log_lldp_tx(lldp_tx, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hostname-util.h`, `src/basic/random-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/hostname-setup.h`, `src/shared/web-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-lldp-tx.h`

## src/libsystemd-network/sd-ndisc-neighbor.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_neighbor_free` (function, line 14) `static sd_ndisc_neighbor* ndisc_neighbor_free(sd_ndisc_neighbor *na)`
  - `ndisc_neighbor_new` (function, line 25) `sd_ndisc_neighbor* ndisc_neighbor_new(ICMP6Packet *packet)`
  - `ndisc_neighbor_parse` (function, line 42) `int ndisc_neighbor_parse(sd_ndisc *nd, sd_ndisc_neighbor *na)`
  - `sd_ndisc_neighbor_get_sender_address` (function, line 79) `int sd_ndisc_neighbor_get_sender_address(sd_ndisc_neighbor *na, struct in6_addr *ret)`
  - `sd_ndisc_neighbor_get_target_address` (function, line 85) `int sd_ndisc_neighbor_get_target_address(sd_ndisc_neighbor *na, struct in6_addr *ret)`
  - `sd_ndisc_neighbor_get_target_mac` (function, line 97) `int sd_ndisc_neighbor_get_target_mac(sd_ndisc_neighbor *na, struct ether_addr *ret)`
  - `sd_ndisc_neighbor_get_flags` (function, line 103) `int sd_ndisc_neighbor_get_flags(sd_ndisc_neighbor *na, uint32_t *ret)`
  - `sd_ndisc_neighbor_is_router` (function, line 111) `int sd_ndisc_neighbor_is_router(sd_ndisc_neighbor *na)`
  - `sd_ndisc_neighbor_is_solicited` (function, line 117) `int sd_ndisc_neighbor_is_solicited(sd_ndisc_neighbor *na)`
  - `sd_ndisc_neighbor_is_override` (function, line 123) `int sd_ndisc_neighbor_is_override(sd_ndisc_neighbor *na)`
  - `icmp6_packet_unref` (function, line 18) `icmp6_packet_unref(na->packet);`
  - `set_free` (function, line 20) `set_free(na->options);`
  - `mfree` (function, line 21) `return mfree(na);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 23) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_ndisc_neighbor, sd_ndisc_neighbor, ndisc_neighbor_free);`
  - `assert` (function, line 28) `assert(packet);`
  - `assert_return` (function, line 81) `assert_return(na, -EINVAL);`
  - `icmp6_packet_get_sender_address` (function, line 82) `return icmp6_packet_get_sender_address(na->packet, ret);`
  - `ndisc_option_get_mac` (function, line 100) `return ndisc_option_get_mac(na->options, SD_NDISC_OPTION_TARGET_LL_ADDRESS, ret);`
  - `FLAGS_SET` (function, line 114) `return FLAGS_SET(na->flags, ND_NA_FLAG_ROUTER);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/in-addr-util.h`, `src/basic/set.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-neighbor-internal.h`, `src/libsystemd-network/ndisc-option.h`, `src/systemd/sd-ndisc.h`

## src/libsystemd-network/sd-ndisc-redirect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_redirect_free` (function, line 14) `static sd_ndisc_redirect* ndisc_redirect_free(sd_ndisc_redirect *rd)`
  - `ndisc_redirect_new` (function, line 25) `sd_ndisc_redirect* ndisc_redirect_new(ICMP6Packet *packet)`
  - `ndisc_redirect_parse` (function, line 42) `int ndisc_redirect_parse(sd_ndisc *nd, sd_ndisc_redirect *rd)`
  - `sd_ndisc_redirect_set_sender_address` (function, line 79) `int sd_ndisc_redirect_set_sender_address(sd_ndisc_redirect *rd, const struct in6_addr *addr)`
  - `sd_ndisc_redirect_get_sender_address` (function, line 85) `int sd_ndisc_redirect_get_sender_address(sd_ndisc_redirect *rd, struct in6_addr *ret)`
  - `sd_ndisc_redirect_get_target_address` (function, line 91) `int sd_ndisc_redirect_get_target_address(sd_ndisc_redirect *rd, struct in6_addr *ret)`
  - `sd_ndisc_redirect_get_destination_address` (function, line 102) `int sd_ndisc_redirect_get_destination_address(sd_ndisc_redirect *rd, struct in6_addr *ret)`
  - `sd_ndisc_redirect_get_target_mac` (function, line 113) `int sd_ndisc_redirect_get_target_mac(sd_ndisc_redirect *rd, struct ether_addr *ret)`
  - `sd_ndisc_redirect_get_redirected_header` (function, line 119) `int sd_ndisc_redirect_get_redirected_header(sd_ndisc_redirect *rd, struct ip6_hdr *ret)`
  - `icmp6_packet_unref` (function, line 18) `icmp6_packet_unref(rd->packet);`
  - `set_free` (function, line 20) `set_free(rd->options);`
  - `mfree` (function, line 21) `return mfree(rd);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 23) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_ndisc_redirect, sd_ndisc_redirect, ndisc_redirect_free);`
  - `assert` (function, line 28) `assert(packet);`
  - `Address` (function, line 68) `* as the ICMP Destination Address (when redirected to the on-link destination). */ if (!in6_addr_is_link_local(&rd->target_address) && !in6_addr_equal(&rd->target_address, &rd->destination_address)) r`
  - `assert_return` (function, line 81) `assert_return(rd, -EINVAL);`
  - `icmp6_packet_set_sender_address` (function, line 82) `return icmp6_packet_set_sender_address(rd->packet, addr);`
  - `icmp6_packet_get_sender_address` (function, line 88) `return icmp6_packet_get_sender_address(rd->packet, ret);`
  - `ndisc_option_get_mac` (function, line 116) `return ndisc_option_get_mac(rd->options, SD_NDISC_OPTION_TARGET_LL_ADDRESS, ret);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/in-addr-util.h`, `src/basic/set.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/ndisc-redirect-internal.h`, `src/systemd/sd-ndisc.h`

## src/libsystemd-network/sd-ndisc-router-solicit.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_router_solicit_free` (function, line 15) `static sd_ndisc_router_solicit* ndisc_router_solicit_free(sd_ndisc_router_solicit *rs)`
  - `ndisc_router_solicit_new` (function, line 26) `sd_ndisc_router_solicit* ndisc_router_solicit_new(ICMP6Packet *packet)`
  - `ndisc_router_solicit_parse` (function, line 43) `int ndisc_router_solicit_parse(sd_radv *ra, sd_ndisc_router_solicit *rs)`
  - `sd_ndisc_router_solicit_get_sender_address` (function, line 75) `int sd_ndisc_router_solicit_get_sender_address(sd_ndisc_router_solicit *rs, struct in6_addr *ret)`
  - `sd_ndisc_router_solicit_get_sender_mac` (function, line 81) `int sd_ndisc_router_solicit_get_sender_mac(sd_ndisc_router_solicit *rs, struct ether_addr *ret)`
  - `icmp6_packet_unref` (function, line 19) `icmp6_packet_unref(rs->packet);`
  - `set_free` (function, line 21) `set_free(rs->options);`
  - `mfree` (function, line 22) `return mfree(rs);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 24) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_ndisc_router_solicit, sd_ndisc_router_solicit, ndisc_router_solicit_free);`
  - `assert` (function, line 29) `assert(packet);`
  - `assert_return` (function, line 77) `assert_return(rs, -EINVAL);`
  - `icmp6_packet_get_sender_address` (function, line 78) `return icmp6_packet_get_sender_address(rs->packet, ret);`
  - `ndisc_option_get_mac` (function, line 84) `return ndisc_option_get_mac(rs->options, SD_NDISC_OPTION_SOURCE_LL_ADDRESS, ret);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/set.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/ndisc-router-solicit-internal.h`, `src/libsystemd-network/radv-internal.h`, `src/systemd/sd-ndisc-protocol.h`, `src/systemd/sd-ndisc-router-solicit.h`, `src/systemd/sd-radv.h`

## src/libsystemd-network/sd-ndisc-router.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_router_free` (function, line 16) `static sd_ndisc_router* ndisc_router_free(sd_ndisc_router *rt)`
  - `ndisc_router_new` (function, line 27) `sd_ndisc_router* ndisc_router_new(ICMP6Packet *packet)`
  - `sd_ndisc_router_set_sender_address` (function, line 45) `int sd_ndisc_router_set_sender_address(sd_ndisc_router *rt, const struct in6_addr *addr)`
  - `sd_ndisc_router_get_sender_address` (function, line 51) `int sd_ndisc_router_get_sender_address(sd_ndisc_router *rt, struct in6_addr *ret)`
  - `sd_ndisc_router_get_timestamp` (function, line 57) `int sd_ndisc_router_get_timestamp(sd_ndisc_router *rt, clockid_t clock, uint64_t *ret)`
  - `ndisc_router_parse` (function, line 97) `int ndisc_router_parse(sd_ndisc *nd, sd_ndisc_router *rt)`
  - `sd_ndisc_router_get_hop_limit` (function, line 135) `int sd_ndisc_router_get_hop_limit(sd_ndisc_router *rt, uint8_t *ret)`
  - `sd_ndisc_router_get_reachable_time` (function, line 143) `int sd_ndisc_router_get_reachable_time(sd_ndisc_router *rt, uint64_t *ret)`
  - `sd_ndisc_router_get_retransmission_time` (function, line 151) `int sd_ndisc_router_get_retransmission_time(sd_ndisc_router *rt, uint64_t *ret)`
  - `sd_ndisc_router_get_flags` (function, line 159) `int sd_ndisc_router_get_flags(sd_ndisc_router *rt, uint64_t *ret)`
  - `ndisc_router_flags_to_string` (function, line 169) `int ndisc_router_flags_to_string(uint64_t flags, char **ret)`
  - `sd_ndisc_router_get_lifetime` (function, line 190) `int sd_ndisc_router_get_lifetime(sd_ndisc_router *rt, uint64_t *ret)`
  - `sd_ndisc_router_get_preference` (function, line 199) `int sd_ndisc_router_get_preference(sd_ndisc_router *rt, uint8_t *ret)`
  - `sd_ndisc_router_get_sender_mac` (function, line 216) `int sd_ndisc_router_get_sender_mac(sd_ndisc_router *rt, struct ether_addr *ret)`
  - `sd_ndisc_router_get_mtu` (function, line 222) `int sd_ndisc_router_get_mtu(sd_ndisc_router *rt, uint32_t *ret)`
  - `sd_ndisc_router_get_captive_portal` (function, line 234) `int sd_ndisc_router_get_captive_portal(sd_ndisc_router *rt, const char **ret)`
  - `sd_ndisc_router_option_rewind` (function, line 246) `int sd_ndisc_router_option_rewind(sd_ndisc_router *rt)`
  - `sd_ndisc_router_option_next` (function, line 253) `int sd_ndisc_router_option_next(sd_ndisc_router *rt)`
  - `sd_ndisc_router_option_get_type` (function, line 259) `int sd_ndisc_router_option_get_type(sd_ndisc_router *rt, uint8_t *ret)`
  - `sd_ndisc_router_option_is_type` (function, line 270) `int sd_ndisc_router_option_is_type(sd_ndisc_router *rt, uint8_t type)`
  - `sd_ndisc_router_option_get_raw` (function, line 283) `int sd_ndisc_router_option_get_raw(sd_ndisc_router *rt, const uint8_t **ret, size_t *ret_size)`
  - `sd_ndisc_router_rdnss_get_addresses` (function, line 325) `int sd_ndisc_router_rdnss_get_addresses(sd_ndisc_router *rt, const struct in6_addr **ret)`
  - `icmp6_packet_unref` (function, line 20) `icmp6_packet_unref(rt->packet);`
  - `set_free` (function, line 22) `set_free(rt->options);`
  - `mfree` (function, line 23) `return mfree(rt);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 25) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_ndisc_router, sd_ndisc_router, ndisc_router_free);`
  - `assert` (function, line 30) `assert(packet);`
  - `assert_return` (function, line 47) `assert_return(rt, -EINVAL);`
  - `icmp6_packet_set_sender_address` (function, line 48) `return icmp6_packet_set_sender_address(rt->packet, addr);`
  - `icmp6_packet_get_sender_address` (function, line 54) `return icmp6_packet_get_sender_address(rt->packet, ret);`
  - `icmp6_packet_get_timestamp` (function, line 61) `return icmp6_packet_get_timestamp(rt->packet, clock, ret);`
  - `DEFINE_GET_TIMESTAMP` (function, line 88) `DEFINE_GET_TIMESTAMP(get_lifetime);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 214) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(ndisc_router_preference, int);`
  - `ndisc_option_get_mac` (function, line 219) `return ndisc_option_get_mac(rt->options, SD_NDISC_OPTION_SOURCE_LL_ADDRESS, ret);`
  - `set_iterate` (function, line 256) `return set_iterate(rt->options, &rt->iterator, (void**) &rt->current_option);`
  - `ndisc_option_parse` (function, line 289) `return ndisc_option_parse(rt->packet, rt->current_option->offset, NULL, ret_size, ret);`
  - `DEFINE_GETTER` (function, line 312) `DEFINE_GETTER(prefix, SD_NDISC_OPTION_PREFIX_INFORMATION, flags, uint8_t);`
  - `DEFINE_GET_TIMESTAMP` (macro, line 64) `#define DEFINE_GET_TIMESTAMP(name)`
  - `DEFINE_GETTER` (macro, line 292) `#define DEFINE_GETTER(name, type, element, element_type)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-router-internal.h`, `src/systemd/sd-ndisc.h`

## src/libsystemd-network/sd-ndisc.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ndisc_callback` (function, line 39) `static void ndisc_callback(sd_ndisc *ndisc, sd_ndisc_event_t event, void *message)`
  - `sd_ndisc_is_running` (function, line 50) `int sd_ndisc_is_running(sd_ndisc *nd)`
  - `sd_ndisc_set_callback` (function, line 57) `int sd_ndisc_set_callback(
                sd_ndisc *nd,
                sd_ndisc_callback_t call...`
  - `sd_ndisc_set_ifindex` (function, line 70) `int sd_ndisc_set_ifindex(sd_ndisc *nd, int ifindex)`
  - `sd_ndisc_set_ifname` (function, line 79) `int sd_ndisc_set_ifname(sd_ndisc *nd, const char *ifname)`
  - `sd_ndisc_get_ifname` (function, line 89) `int sd_ndisc_get_ifname(sd_ndisc *nd, const char **ret)`
  - `sd_ndisc_set_link_local_address` (function, line 104) `int sd_ndisc_set_link_local_address(sd_ndisc *nd, const struct in6_addr *addr)`
  - `sd_ndisc_set_mac` (function, line 116) `int sd_ndisc_set_mac(sd_ndisc *nd, const struct ether_addr *mac_addr)`
  - `sd_ndisc_attach_event` (function, line 127) `int sd_ndisc_attach_event(sd_ndisc *nd, sd_event *event, int64_t priority)`
  - `sd_ndisc_detach_event` (function, line 147) `int sd_ndisc_detach_event(sd_ndisc *nd)`
  - `sd_ndisc_get_event` (function, line 156) `sd_event *sd_ndisc_get_event(sd_ndisc *nd)`
  - `ndisc_reset` (function, line 162) `static void ndisc_reset(sd_ndisc *nd)`
  - `ndisc_free` (function, line 172) `static sd_ndisc *ndisc_free(sd_ndisc *nd)`
  - `sd_ndisc_new` (function, line 187) `int sd_ndisc_new(sd_ndisc **ret)`
  - `ndisc_handle_router` (function, line 206) `static int ndisc_handle_router(sd_ndisc *nd, ICMP6Packet *packet)`
  - `ndisc_handle_neighbor` (function, line 263) `static int ndisc_handle_neighbor(sd_ndisc *nd, ICMP6Packet *packet)`
  - `ndisc_handle_redirect` (function, line 296) `static int ndisc_handle_redirect(sd_ndisc *nd, ICMP6Packet *packet)`
  - `ndisc_recv` (function, line 336) `static int ndisc_recv(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `ndisc_send_router_solicitation` (function, line 388) `static int ndisc_send_router_solicitation(sd_ndisc *nd)`
  - `ndisc_timeout_compute_random` (function, line 407) `static usec_t ndisc_timeout_compute_random(usec_t val)`
  - `ndisc_timeout` (function, line 413) `static int ndisc_timeout(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ndisc_timeout_no_ra` (function, line 455) `static int ndisc_timeout_no_ra(sd_event_source *s, uint64_t usec, void *userdata)`
  - `sd_ndisc_stop` (function, line 468) `int sd_ndisc_stop(sd_ndisc *nd)`
  - `ndisc_setup_recv_event` (function, line 481) `static int ndisc_setup_recv_event(sd_ndisc *nd)`
  - `ndisc_setup_timer` (function, line 509) `static int ndisc_setup_timer(sd_ndisc *nd)`
  - `sd_ndisc_start` (function, line 534) `int sd_ndisc_start(sd_ndisc *nd)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 37) `DEFINE_STRING_TABLE_LOOKUP(ndisc_event, sd_ndisc_event_t);`
  - `assert` (function, line 41) `assert(ndisc);`
  - `log_ndisc` (function, line 46) `log_ndisc(ndisc, "Invoking callback for '%s' event.", ndisc_event_to_string(event));`
  - `assert_return` (function, line 62) `assert_return(nd, -EINVAL);`
  - `free_and_strdup` (function, line 86) `return free_and_strdup(&nd->ifname, ifname);`
  - `zero` (function, line 111) `else zero(nd->link_local_addr);`
  - `sd_event_source_unref` (function, line 177) `sd_event_source_unref(nd->timeout_event_source);`
  - `free` (function, line 181) `free(nd->ifname);`
  - `mfree` (function, line 183) `return mfree(nd);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 185) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_ndisc, sd_ndisc, ndisc_free);`
  - `log_ndisc_errno` (function, line 347) `log_ndisc_errno(nd, r, "Failed to receive ICMPv6 packet, ignoring: %m");`
  - `ndisc_send` (function, line 404) `return ndisc_send(nd->fd, &IN6_ADDR_ALL_ROUTERS_MULTICAST, &header.nd_rs_hdr, options, USEC_INFINITY);`
  - `assert_se` (function, line 421) `assert_se(sd_event_now(nd->event, CLOCK_BOOTTIME, &time_now) >= 0);`
  - `NDISC_TIMEOUT_NO_RA_USEC` (macro, line 28) `#define NDISC_TIMEOUT_NO_RA_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-neighbor-internal.h`, `src/libsystemd-network/ndisc-redirect-internal.h`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-ndisc.h`

## src/libsystemd-network/sd-radv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_radv_new` (function, line 29) `int sd_radv_new(sd_radv **ret)`
  - `sd_radv_attach_event` (function, line 49) `int sd_radv_attach_event(sd_radv *ra, sd_event *event, int64_t priority)`
  - `sd_radv_detach_event` (function, line 68) `int sd_radv_detach_event(sd_radv *ra)`
  - `sd_radv_get_event` (function, line 75) `sd_event *sd_radv_get_event(sd_radv *ra)`
  - `sd_radv_is_running` (function, line 81) `int sd_radv_is_running(sd_radv *ra)`
  - `radv_reset` (function, line 88) `static void radv_reset(sd_radv *ra)`
  - `radv_free` (function, line 98) `static sd_radv *radv_free(sd_radv *ra)`
  - `router_lifetime_is_valid` (function, line 117) `static bool router_lifetime_is_valid(usec_t lifetime_usec)`
  - `radv_send_router_on_stop` (function, line 124) `static int radv_send_router_on_stop(sd_radv *ra)`
  - `radv_send_router` (function, line 150) `static int radv_send_router(sd_radv *ra, const struct in6_addr *dst)`
  - `radv_process_packet` (function, line 178) `static int radv_process_packet(sd_radv *ra, ICMP6Packet *packet)`
  - `radv_recv` (function, line 215) `static int radv_recv(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `radv_timeout` (function, line 232) `static int radv_timeout(sd_event_source *s, uint64_t usec, void *userdata)`
  - `sd_radv_send` (function, line 241) `int sd_radv_send(sd_radv *ra)`
  - `sd_radv_stop` (function, line 296) `int sd_radv_stop(sd_radv *ra)`
  - `radv_setup_recv_event` (function, line 318) `static int radv_setup_recv_event(sd_radv *ra)`
  - `sd_radv_start` (function, line 346) `int sd_radv_start(sd_radv *ra)`
  - `sd_radv_set_ifindex` (function, line 380) `int sd_radv_set_ifindex(sd_radv *ra, int ifindex)`
  - `sd_radv_set_ifname` (function, line 389) `int sd_radv_set_ifname(sd_radv *ra, const char *ifname)`
  - `sd_radv_get_ifname` (function, line 399) `int sd_radv_get_ifname(sd_radv *ra, const char **ret)`
  - `sd_radv_set_link_local_address` (function, line 414) `int sd_radv_set_link_local_address(sd_radv *ra, const struct in6_addr *addr)`
  - `sd_radv_set_hop_limit` (function, line 428) `int sd_radv_set_hop_limit(sd_radv *ra, uint8_t hop_limit)`
  - `sd_radv_set_reachable_time` (function, line 435) `int sd_radv_set_reachable_time(sd_radv *ra, uint64_t usec)`
  - `sd_radv_set_retransmit` (function, line 442) `int sd_radv_set_retransmit(sd_radv *ra, uint64_t usec)`
  - `sd_radv_set_router_lifetime` (function, line 449) `int sd_radv_set_router_lifetime(sd_radv *ra, uint64_t usec)`
  - `sd_radv_set_managed_information` (function, line 459) `int sd_radv_set_managed_information(sd_radv *ra, int b)`
  - `sd_radv_set_other_information` (function, line 466) `int sd_radv_set_other_information(sd_radv *ra, int b)`
  - `sd_radv_set_preference` (function, line 473) `int sd_radv_set_preference(sd_radv *ra, uint8_t preference)`
  - `sd_radv_set_mac` (function, line 486) `int sd_radv_set_mac(sd_radv *ra, const struct ether_addr *mac_addr)`
  - `sd_radv_unset_mac` (function, line 492) `void sd_radv_unset_mac(sd_radv *ra)`
  - `sd_radv_add_prefix` (function, line 499) `int sd_radv_add_prefix(
                sd_radv *ra,
                const struct in6_addr *prefi...`
  - `SET_FOREACH` (function, line 514) `SET_FOREACH(opt, ra->options)`
  - `sd_radv_remove_prefix` (function, line 540) `void sd_radv_remove_prefix(
                sd_radv *ra,
                const struct in6_addr *p...`
  - `ndisc_option_remove` (function, line 548) `ndisc_option_remove(ra->options,
                            &(sd_ndisc_option)`
  - `sd_radv_set_mtu` (function, line 556) `int sd_radv_set_mtu(sd_radv *ra, uint32_t mtu)`
  - `sd_radv_unset_mtu` (function, line 563) `void sd_radv_unset_mtu(sd_radv *ra)`
  - `sd_radv_set_home_agent` (function, line 570) `int sd_radv_set_home_agent(sd_radv *ra, uint16_t preference, uint64_t lifetime_usec, uint64_t val...`
  - `sd_radv_unset_home_agent` (function, line 577) `void sd_radv_unset_home_agent(sd_radv *ra)`
  - `sd_radv_add_route` (function, line 585) `int sd_radv_add_route(
                sd_radv *ra,
                const struct in6_addr *prefix...`
  - `sd_radv_remove_route` (function, line 605) `void sd_radv_remove_route(
                sd_radv *ra,
                const struct in6_addr *pr...`
  - `ndisc_option_remove` (function, line 613) `ndisc_option_remove(ra->options,
                            &(sd_ndisc_option)`
  - `sd_radv_add_rdnss` (function, line 621) `int sd_radv_add_rdnss(
                sd_radv *ra,
                size_t n_dns,
               ...`
  - `sd_radv_clear_rdnss` (function, line 639) `void sd_radv_clear_rdnss(sd_radv *ra)`
  - `sd_radv_add_dnssl` (function, line 649) `int sd_radv_add_dnssl(
                sd_radv *ra,
                char * const *domains,
      ...`
  - `sd_radv_clear_dnssl` (function, line 664) `void sd_radv_clear_dnssl(sd_radv *ra)`
  - `sd_radv_set_captive_portal` (function, line 674) `int sd_radv_set_captive_portal(sd_radv *ra, const char *portal)`
  - `sd_radv_unset_captive_portal` (function, line 681) `void sd_radv_unset_captive_portal(sd_radv *ra)`
  - `sd_radv_add_prefix64` (function, line 688) `int sd_radv_add_prefix64(
                sd_radv *ra,
                const struct in6_addr *pre...`
  - `sd_radv_remove_prefix64` (function, line 706) `void sd_radv_remove_prefix64(
                sd_radv *ra,
                const struct in6_addr ...`
  - `ndisc_option_remove` (function, line 714) `ndisc_option_remove(ra->options,
                            &(sd_ndisc_option)`
  - `assert_return` (function, line 32) `assert_return(ret, -EINVAL);`
  - `assert` (function, line 90) `assert(ra);`
  - `sd_event_source_unref` (function, line 104) `sd_event_source_unref(ra->timeout_event_source);`
  - `free` (function, line 109) `free(ra->ifname);`
  - `set_free` (function, line 110) `set_free(ra->options);`
  - `mfree` (function, line 112) `return mfree(ra);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 115) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_radv, sd_radv, radv_free);`
  - `assert_cc` (function, line 119) `assert_cc(RADV_MAX_ROUTER_LIFETIME_USEC <= UINT16_MAX * USEC_PER_SEC);`
  - `ndisc_send` (function, line 147) `return ndisc_send(ra->fd, &IN6_ADDR_ALL_NODES_MULTICAST, &adv.nd_ra_hdr, options, time_now);`
  - `log_radv` (function, line 211) `log_radv(ra, "Sent solicited Router Advertisement to %s.", IN6_ADDR_TO_STRING(&src));`
  - `log_radv_errno` (function, line 225) `log_radv_errno(ra, r, "Failed to receive ICMPv6 packet, ignoring: %m");`
  - `event_reset_time` (function, line 288) `return event_reset_time( ra->event, &ra->timeout_event_source, CLOCK_BOOTTIME, usec_add(time_now, timeout), MSEC_PER_SEC, radv_timeout, ra, ra->event_priority, "radv-timeout", true);`
  - `more` (function, line 306) `* the router SHOULD transmit one or more (but not more than MAX_FINAL_RTR_ADVERTISEMENTS) final * multicast Router Advertisements on the interface with a Router Lifetime field of zero. */ r = radv_sen`
  - `free_and_strdup` (function, line 396) `return free_and_strdup(&ra->ifname, ifname);`
  - `zero` (function, line 421) `else zero(ra->ipv6ll);`
  - `SET_FLAG` (function, line 462) `SET_FLAG(ra->flags, ND_RA_FLAG_MANAGED, b);`
  - `ndisc_option_set_link_layer_address` (function, line 489) `return ndisc_option_set_link_layer_address(&ra->options, SD_NDISC_OPTION_SOURCE_LL_ADDRESS, mac_addr);`
  - `ndisc_option_remove_by_type` (function, line 496) `ndisc_option_remove_by_type(ra->options, SD_NDISC_OPTION_SOURCE_LL_ADDRESS);`
  - `ndisc_option_set_prefix` (function, line 529) `return ndisc_option_set_prefix( &ra->options, flags, prefixlen, prefix, valid_lifetime_usec, preferred_lifetime_usec, valid_until, preferred_until);`
  - `ndisc_option_set_mtu` (function, line 560) `return ndisc_option_set_mtu(&ra->options, mtu);`
  - `ndisc_option_set_home_agent` (function, line 575) `return ndisc_option_set_home_agent(&ra->options, preference, lifetime_usec, valid_until);`
  - `ndisc_option_set_route` (function, line 596) `return ndisc_option_set_route( &ra->options, preference, prefixlen, prefix, lifetime_usec, valid_until);`
  - `ndisc_option_set_rdnss` (function, line 631) `return ndisc_option_set_rdnss( &ra->options, n_dns, dns, lifetime_usec, valid_until);`
  - `ndisc_option_set_dnssl` (function, line 657) `return ndisc_option_set_dnssl( &ra->options, domains, lifetime_usec, valid_until);`
  - `ndisc_option_set_captive_portal` (function, line 678) `return ndisc_option_set_captive_portal(&ra->options, portal);`
  - `ndisc_option_set_prefix64` (function, line 698) `return ndisc_option_set_prefix64( &ra->options, prefixlen, prefix, lifetime_usec, valid_until);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/ipv6.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/ndisc-router-solicit-internal.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-ndisc-protocol.h`, `src/systemd/sd-ndisc-router-solicit.h`, `src/systemd/sd-radv.h`

## src/libsystemd-network/test-acd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acd_handler` (function, line 12) `static void acd_handler(sd_ipv4acd *acd, int event, void *userdata)`
  - `client_run` (function, line 30) `static int client_run(int ifindex, const struct in_addr *pa, const struct ether_addr *ha, sd_even...`
  - `test_acd` (function, line 52) `static int test_acd(const char *ifname, const char *address)`
  - `main` (function, line 79) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 14) `assert_se(acd);`
  - `log_info` (function, line 17) `case SD_IPV4ACD_EVENT_BIND: log_info("bound");`
  - `log_error` (function, line 23) `case SD_IPV4ACD_EVENT_STOP: log_error("the client was stopped");`
  - `assert_not_reached` (function, line 26) `default: assert_not_reached();`
  - `test_setup_logging` (function, line 81) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ipv4acd.h`, `src/systemd/sd-netlink.h`

## src/libsystemd-network/test-dhcp-client.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bootp_addr_data` (struct, line 35)
  - `TEST` (function, line 46) `TEST(dhcp_client_setters)`
  - `TEST` (function, line 92) `TEST(dhcp_client_anonymize)`
  - `TEST` (function, line 109) `TEST(dhcp_packet_checksum)`
  - `TEST` (function, line 119) `TEST(dhcp_identifier_set_iaid)`
  - `check_options` (function, line 136) `static int check_options(uint8_t code, uint8_t len, const void *option, void *userdata)`
  - `dhcp_network_send_raw_socket` (function, line 161) `int dhcp_network_send_raw_socket(int s, const union sockaddr_union *link, const void *packet, siz...`
  - `dhcp_network_bind_raw_socket` (function, line 201) `int dhcp_network_bind_raw_socket(
                int ifindex,
                union sockaddr_uni...`
  - `dhcp_network_bind_udp_socket` (function, line 216) `int dhcp_network_bind_udp_socket(int ifindex, be32_t address, uint16_t port, int ip_service_type)`
  - `dhcp_network_send_udp_socket` (function, line 220) `int dhcp_network_send_udp_socket(int s, be32_t address, uint16_t port, const void *packet, size_t...`
  - `test_discover_message_verify` (function, line 224) `static void test_discover_message_verify(size_t size, struct DHCPMessage *dhcp)`
  - `TEST` (function, line 229) `TEST(discover_message)`
  - `test_addr_acq_acquired` (function, line 344) `static int test_addr_acq_acquired(sd_dhcp_client *client, int event, void *userdata)`
  - `test_addr_acq_recv_request` (function, line 369) `static void test_addr_acq_recv_request(size_t size, DHCPMessage *request)`
  - `test_addr_acq_recv_discover` (function, line 392) `static void test_addr_acq_recv_discover(size_t size, DHCPMessage *discover)`
  - `TEST` (function, line 416) `TEST(addr_acq)`
  - `test_bootp_acquired` (function, line 551) `static int test_bootp_acquired(sd_dhcp_client *client, int event, void *userdata)`
  - `test_bootp_recv_request` (function, line 572) `static void test_bootp_recv_request(size_t size, DHCPMessage *request)`
  - `test_bootp_one` (function, line 591) `static void test_bootp_one(void)`
  - `TEST` (function, line 626) `TEST(bootp)`
  - `FOREACH_ELEMENT` (function, line 628) `FOREACH_ELEMENT(i, bootp_addr_data)`
  - `intro` (function, line 633) `static int intro(void)`
  - `void` (function, line 33) `typedef void (*test_callback_recv_t)(size_t size, DHCPMessage *dhcp);`
  - `ASSERT_OK` (function, line 50) `ASSERT_OK(sd_dhcp_client_new(&client, /* anonymize= */ false));`
  - `ASSERT_NOT_NULL` (function, line 51) `ASSERT_NOT_NULL(client);`
  - `ASSERT_RETURN_EXPECTED_SE` (function, line 52) `ASSERT_RETURN_EXPECTED_SE(sd_dhcp_client_set_request_option(NULL, 0) == -EINVAL);`
  - `ASSERT_OK_POSITIVE` (function, line 62) `ASSERT_OK_POSITIVE(sd_dhcp_client_set_hostname(client, "host"));`
  - `ASSERT_OK_ZERO` (function, line 64) `ASSERT_OK_ZERO(sd_dhcp_client_set_hostname(client, "host"));`
  - `ASSERT_ERROR` (function, line 67) `ASSERT_ERROR(sd_dhcp_client_set_hostname(client, "~host"), EINVAL);`
  - `default` (function, line 85) `* Options not set by default (using or not anonymize) are option 17 * (SD_DHCP_OPTION_ROOT_PATH) and 42 (SD_DHCP_OPTION_NTP_SERVER) */ ASSERT_OK_POSITIVE(sd_dhcp_client_set_request_option(client, 17))`
  - `ASSERT_EQ` (function, line 116) `ASSERT_EQ(dhcp_packet_checksum(buf, 20), be16toh(0x78ae));`
  - `ASSERT_GT` (function, line 167) `ASSERT_GT(len, sizeof(DHCPPacket));`
  - `ASSERT_NE` (function, line 192) `ASSERT_NE(discover->dhcp.xid, 0u);`
  - `callback_recv` (function, line 197) `callback_recv(len - sizeof(struct iphdr) - sizeof(struct udphdr), &discover->dhcp);`
  - `ASSERT_OK_ERRNO` (function, line 212) `ASSERT_OK_ERRNO(socketpair(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC | SOCK_NONBLOCK, 0, test_fd));`
  - `ASSERT_OK_EQ` (function, line 226) `ASSERT_OK_EQ(dhcp_option_parse(dhcp, size, check_options, NULL, NULL), DHCP_DISCOVER);`
  - `log_debug` (function, line 227) `log_debug(" recv DHCP Discover 0x%08x", be32toh(dhcp->xid));`
  - `ASSERT_NULL` (function, line 251) `ASSERT_NULL(client = sd_dhcp_client_unref(client));`
  - `ASSERT_TRUE` (function, line 347) `ASSERT_TRUE(IN_SET(event, SD_DHCP_CLIENT_EVENT_IP_ACQUIRE, SD_DHCP_CLIENT_EVENT_SELECTING));`
  - `log_info` (function, line 363) `log_info(" DHCP address acquired");`
  - `memcpy` (function, line 380) `memcpy(&test_addr_acq_ack[26], &udp_check, sizeof(udp_check));`
  - `ASSERT_OK_EQ_ERRNO` (function, line 386) `ASSERT_OK_EQ_ERRNO(write(test_fd[1], test_addr_acq_ack, sizeof(test_addr_acq_ack)), (ssize_t) sizeof(test_addr_acq_ack));`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 638) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/net/if_arp.h`, `src/include/override/sys/socket.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/shared/tests.h`, `src/systemd/sd-dhcp-client.h`, `src/systemd/sd-dhcp-lease.h`, `src/systemd/sd-event.h`

## src/libsystemd-network/test-dhcp-option.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `option_desc` (struct, line 13)
  - `dhcp_type` (function, line 52) `static const char *dhcp_type(int type)`
  - `test_invalid_buffer_length` (function, line 73) `static void test_invalid_buffer_length(void)`
  - `test_message_init` (function, line 80) `static void test_message_init(void)`
  - `assert_se` (function, line 88) `assert_se(dhcp_message_init(message, BOOTREQUEST, 0x12345678,
                                   ...`
  - `create_message` (function, line 105) `static DHCPMessage *create_message(uint8_t *options, uint16_t optlen,
                uint8_t *fi...`
  - `test_ignore_opts` (function, line 121) `static void test_ignore_opts(uint8_t *descoption, int *descpos, int *desclen)`
  - `test_options_cb` (function, line 141) `static int test_options_cb(uint8_t code, uint8_t len, const void *option, void *userdata)`
  - `test_options` (function, line 227) `static void test_options(struct option_desc *desc)`
  - `test_option_removal` (function, line 270) `static void test_option_removal(struct option_desc *desc)`
  - `test_option_set` (function, line 289) `static void test_option_set(void)`
  - `main` (function, line 360) `int main(int argc, char *argv[])`
  - `FOREACH_ELEMENT` (function, line 373) `FOREACH_ELEMENT(desc, option_tests)`
  - `memcpy_safe` (function, line 114) `memcpy_safe(&message->options, options, optlen);`
  - `test_setup_logging` (function, line 362) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/memory-util.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/net/if_arp.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/shared/tests.h`

## src/libsystemd-network/test-dhcp-server.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_pool` (function, line 15) `static void test_pool(struct in_addr *address, unsigned size, int ret)`
  - `test_basic` (function, line 26) `static int test_basic(bool bind_to_interface)`
  - `test_message_handler` (function, line 82) `static void test_message_handler(void)`
  - `ASSERT_OK` (function, line 223) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 255) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `client_id_hash_helper` (function, line 289) `static uint64_t client_id_hash_helper(sd_dhcp_client_id *id, uint8_t key[HASH_KEY_SIZE])`
  - `test_client_id_hash` (function, line 298) `static void test_client_id_hash(void)`
  - `test_static_lease` (function, line 332) `static void test_static_lease(void)`
  - `ASSERT_OK` (function, line 339) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_ERROR` (function, line 347) `ASSERT_ERROR(sd_dhcp_server_set_static_lease(
                                     server,
      ...`
  - `ASSERT_ERROR` (function, line 355) `ASSERT_ERROR(sd_dhcp_server_set_static_lease(
                                     server,
      ...`
  - `ASSERT_ERROR` (function, line 363) `ASSERT_ERROR(sd_dhcp_server_set_static_lease(
                                     server,
      ...`
  - `ASSERT_OK` (function, line 370) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 378) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 385) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 392) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 399) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `ASSERT_OK` (function, line 406) `ASSERT_OK(sd_dhcp_server_set_static_lease(
                        server,
                      ...`
  - `test_domain_name` (function, line 413) `static void test_domain_name(void)`
  - `main` (function, line 451) `int main(int argc, char *argv[])`
  - `ASSERT_RETURN_IS_CRITICAL` (function, line 23) `else ASSERT_RETURN_IS_CRITICAL(false, ASSERT_ERROR(sd_dhcp_server_configure_pool(server, address, 8, 0, size), -ret));`
  - `log_debug` (function, line 37) `log_debug("/* %s(bind_to_interface=%s) */", __func__, yes_no(bind_to_interface));`
  - `ASSERT_NOT_NULL` (function, line 44) `ASSERT_NOT_NULL(server);`
  - `ASSERT_RETURN_EXPECTED` (function, line 48) `ASSERT_RETURN_EXPECTED(ASSERT_ERROR(sd_dhcp_server_attach_event(server, event, 0), EBUSY));`
  - `ASSERT_TRUE` (function, line 49) `ASSERT_TRUE(sd_dhcp_server_get_event(server) == event);`
  - `ASSERT_NULL` (function, line 51) `ASSERT_NULL(sd_dhcp_server_get_event(server));`
  - `ASSERT_OK_EQ` (function, line 154) `ASSERT_OK_EQ(r, DHCP_OFFER);`
  - `ASSERT_OK_ZERO` (function, line 172) `ASSERT_OK_ZERO(dhcp_server_handle_message(server, (DHCPMessage*)&test, sizeof(test), NULL));`
  - `siphash24_init` (function, line 292) `siphash24_init(&state, key);`
  - `client_id_hash_func` (function, line 294) `client_id_hash_func(id, &state);`
  - `htole64` (function, line 295) `return htole64(siphash24_finalize(&state));`
  - `memcpy` (function, line 311) `memcpy(a.raw, "abcd", 4);`
  - `ASSERT_EQ` (function, line 314) `ASSERT_EQ(client_id_compare_func(&a, &b), 0);`
  - `ASSERT_NE` (function, line 318) `ASSERT_NE(client_id_compare_func(&a, &b), 0);`
  - `ASSERT_OK_POSITIVE` (function, line 422) `ASSERT_OK_POSITIVE(sd_dhcp_server_set_domain_name(server, "example.com"));`
  - `test_setup_logging` (function, line 454) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/hashmap.h`, `src/basic/siphash24.h`, `src/include/override/net/if_arp.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/shared/tests.h`, `src/systemd/sd-dhcp-server.h`, `src/systemd/sd-event.h`

## src/libsystemd-network/test-dhcp6-client.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 93) `TEST(client_basic)`
  - `TEST` (function, line 160) `TEST(parse_domain)`
  - `TEST` (function, line 195) `TEST(option)`
  - `TEST` (function, line 259) `TEST(option_status)`
  - `TEST` (function, line 383) `TEST(client_parse_message_issue_22099)`
  - `TEST` (function, line 450) `TEST(client_parse_message_issue_24002)`
  - `test_client_verify_information_request` (function, line 854) `static void test_client_verify_information_request(const DHCP6Message *msg, size_t len)`
  - `test_client_verify_solicit` (function, line 862) `static void test_client_verify_solicit(const DHCP6Message *msg, size_t len)`
  - `test_client_verify_release` (function, line 870) `static void test_client_verify_release(const DHCP6Message *msg, size_t len)`
  - `test_client_verify_request` (function, line 880) `static void test_client_verify_request(const DHCP6Message *msg, size_t len)`
  - `test_lease_common` (function, line 890) `static void test_lease_common(sd_dhcp6_client *client)`
  - `test_lease_managed` (function, line 941) `static void test_lease_managed(sd_dhcp6_client *client)`
  - `test_client_callback` (function, line 991) `static void test_client_callback(sd_dhcp6_client *client, int event, void *userdata)`
  - `dhcp6_network_send_udp_socket` (function, line 1055) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *a, const void *packet, size_t len)`
  - `dhcp6_network_bind_udp_socket` (function, line 1099) `int dhcp6_network_bind_udp_socket(int ifindex, const struct in6_addr *a)`
  - `TEST` (function, line 1108) `TEST(dhcp6_client)`
  - `assert_se` (function, line 1123) `assert_se(sd_dhcp6_client_set_iaid(client, unaligned_read_be32((uint8_t[])`
  - `intro` (function, line 1147) `static int intro(void)`
  - `ASSERT_OK` (function, line 173) `ASSERT_OK(dhcp6_option_parse_domainname(data, 5, &domain));`
  - `ASSERT_STREQ` (function, line 174) `ASSERT_STREQ(domain, "test");`
  - `memcpy` (function, line 228) `memcpy(buf, packet + i, sizeof(packet) - i);`
  - `free` (function, line 243) `free(buf);`
  - `log_debug` (function, line 856) `log_debug("/* %s */", __func__);`
  - `assert_not_reached` (function, line 1027) `default: assert_not_reached();`
  - `TAKE_FD` (function, line 1106) `return TAKE_FD(test_fd[0]);`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 1152) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
  - `DHCP6_CLIENT_EVENT_TEST_ADVERTISED` (macro, line 26) `#define DHCP6_CLIENT_EVENT_TEST_ADVERTISED`
  - `IA_ID_BYTES` (macro, line 28) `#define IA_ID_BYTES`
  - `IA_NA_ADDRESS1_BYTES` (macro, line 30) `#define IA_NA_ADDRESS1_BYTES`
  - `IA_NA_ADDRESS2_BYTES` (macro, line 32) `#define IA_NA_ADDRESS2_BYTES`
  - `IA_PD_PREFIX1_BYTES` (macro, line 34) `#define IA_PD_PREFIX1_BYTES`
  - `IA_PD_PREFIX2_BYTES` (macro, line 36) `#define IA_PD_PREFIX2_BYTES`
  - `DNS1_BYTES` (macro, line 38) `#define DNS1_BYTES`
  - `DNS2_BYTES` (macro, line 40) `#define DNS2_BYTES`
  - `SNTP1_BYTES` (macro, line 42) `#define SNTP1_BYTES`
  - `SNTP2_BYTES` (macro, line 44) `#define SNTP2_BYTES`
  - `NTP1_BYTES` (macro, line 46) `#define NTP1_BYTES`
  - `NTP2_BYTES` (macro, line 48) `#define NTP2_BYTES`
  - `SIP1_BYTES` (macro, line 50) `#define SIP1_BYTES`
  - `SIP2_BYTES` (macro, line 52) `#define SIP2_BYTES`
  - `CLIENT_ID_BYTES` (macro, line 54) `#define CLIENT_ID_BYTES`
  - `SERVER_ID_BYTES` (macro, line 56) `#define SERVER_ID_BYTES`
  - `VENDOR_SUBOPTION_BYTES` (macro, line 58) `#define VENDOR_SUBOPTION_BYTES`
- Depends on: `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/net/if_arp.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/shared/tests.h`, `src/systemd/sd-dhcp6-client.h`, `src/systemd/sd-dhcp6-protocol.h`, `src/systemd/sd-event.h`

## src/libsystemd-network/test-ipv4ll-manual.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ll_handler` (function, line 14) `static void ll_handler(sd_ipv4ll *ll, int event, void *userdata)`
  - `client_run` (function, line 35) `static int client_run(int ifindex, const char *seed_str, const struct in_addr *start_address, con...`
  - `test_ll` (function, line 67) `static int test_ll(const char *ifname, const char *seed, const struct in_addr *start_address)`
  - `main` (function, line 91) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 16) `assert_se(ll);`
  - `log_info` (function, line 22) `case SD_IPV4LL_EVENT_BIND: log_info("bound %s", strna(pretty));`
  - `log_error` (function, line 28) `case SD_IPV4LL_EVENT_STOP: log_error("the client was stopped with address %s", strna(pretty));`
  - `assert_not_reached` (function, line 31) `default: assert_not_reached();`
  - `test_setup_logging` (function, line 93) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ipv4ll.h`, `src/systemd/sd-netlink.h`

## src/libsystemd-network/test-ipv4ll.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `basic_request_handler` (function, line 24) `static void basic_request_handler(sd_ipv4ll *ll, int event, void *userdata)`
  - `arp_send_packet` (function, line 39) `int arp_send_packet(
                int fd,
                int ifindex,
                const s...`
  - `arp_update_filter` (function, line 59) `int arp_update_filter(int fd, const struct in_addr *a, const struct ether_addr *eth_mac)`
  - `arp_network_bind_raw_socket` (function, line 63) `int arp_network_bind_raw_socket(int ifindex, const struct in_addr *a, const struct ether_addr *et...`
  - `test_public_api_setters` (function, line 70) `static void test_public_api_setters(sd_event *e)`
  - `test_basic_request` (function, line 120) `static void test_basic_request(sd_event *e, const struct in_addr *start_address)`
  - `main` (function, line 185) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 26) `assert_se(userdata == basic_request_handler_userdata);`
  - `ASSERT_RETURN_EXPECTED_SE` (function, line 83) `ASSERT_RETURN_EXPECTED_SE(sd_ipv4ll_attach_event(NULL, NULL, 0) == -EINVAL);`
  - `sd_event_run` (function, line 148) `sd_event_run(e, UINT64_MAX);`
  - `sd_ipv4ll_stop` (function, line 177) `sd_ipv4ll_stop(ll);`
  - `safe_close` (function, line 183) `safe_close(test_fd[1]);`
  - `test_setup_logging` (function, line 189) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/include/musl/netinet/if_ether.h`, `src/include/musl/stdio.h`, `src/libsystemd-network/arp-util.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ipv4ll.h`

## src/libsystemd-network/test-lldp-rx.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 23) `int lldp_network_bind_raw_socket(int ifindex)`
  - `lldp_rx_handler` (function, line 30) `static void lldp_rx_handler(sd_lldp_rx *lldp_rx, sd_lldp_rx_event_t event, sd_lldp_neighbor *n, v...`
  - `start_lldp_rx` (function, line 34) `static int start_lldp_rx(sd_lldp_rx **lldp_rx, sd_event *e, sd_lldp_rx_callback_t cb, void *cb_data)`
  - `stop_lldp_rx` (function, line 60) `static int stop_lldp_rx(sd_lldp_rx *lldp_rx)`
  - `test_receive_basic_packet` (function, line 77) `static void test_receive_basic_packet(sd_event *e)`
  - `test_receive_incomplete_packet` (function, line 140) `static void test_receive_incomplete_packet(sd_event *e)`
  - `test_receive_oui_packet` (function, line 167) `static void test_receive_oui_packet(sd_event *e)`
  - `test_multiple_neighbors_sorted` (function, line 233) `static void test_multiple_neighbors_sorted(sd_event *e)`
  - `test_receive_oui_vlanid_packet` (function, line 362) `static void test_receive_oui_vlanid_packet(sd_event *e)`
  - `main` (function, line 417) `int main(int argc, char *argv[])`
  - `sd_lldp_rx_unref` (function, line 71) `sd_lldp_rx_unref(lldp_rx);`
  - `safe_close` (function, line 73) `safe_close(test_fd[1]);`
  - `assert_se` (function, line 106) `assert_se(start_lldp_rx(&lldp_rx, e, lldp_rx_handler, NULL) == 0);`
  - `sd_event_run` (function, line 109) `sd_event_run(e, 0);`
  - `sd_lldp_neighbor_unref` (function, line 134) `sd_lldp_neighbor_unref(neighbors[0]);`
  - `free` (function, line 136) `free(neighbors);`
  - `ASSERT_OK` (function, line 397) `ASSERT_OK(start_lldp_rx(&lldp_rx, e, lldp_rx_handler, NULL));`
  - `ASSERT_OK_EQ_ERRNO` (function, line 398) `ASSERT_OK_EQ_ERRNO(write(test_fd[1], frame, sizeof(frame)), (ssize_t)sizeof(frame));`
  - `ASSERT_EQ` (function, line 401) `ASSERT_EQ(lldp_rx_handler_calls, 1);`
  - `ASSERT_OK_EQ` (function, line 402) `ASSERT_OK_EQ(sd_lldp_rx_get_neighbors(lldp_rx, &neighbors), 1);`
  - `ASSERT_NOT_NULL` (function, line 408) `ASSERT_NOT_NULL(v = sd_json_variant_by_key(neighbor_json, "VlanID"));`
  - `test_setup_logging` (function, line 420) `test_setup_logging(LOG_DEBUG);`
  - `TEST_LLDP_PORT` (macro, line 16) `#define TEST_LLDP_PORT`
  - `TEST_LLDP_TYPE_SYSTEM_NAME` (macro, line 18) `#define TEST_LLDP_TYPE_SYSTEM_NAME`
  - `TEST_LLDP_TYPE_SYSTEM_DESC` (macro, line 19) `#define TEST_LLDP_TYPE_SYSTEM_DESC`
- Depends on: `src/basic/fd-util.h`, `src/include/musl/stdio.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/if_ether.h`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/lldp-network.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-lldp-rx.h`

## src/libsystemd-network/test-ndisc-ra.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 71) `TEST(radv)`
  - `dump_message` (function, line 154) `static void dump_message(const uint8_t *buf, size_t len)`
  - `verify_message` (function, line 173) `static void verify_message(const uint8_t *buf, size_t len)`
  - `radv_recv` (function, line 223) `static int radv_recv(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 247) `TEST(ra)`
  - `FOREACH_ARRAY` (function, line 270) `FOREACH_ARRAY(p, prefix, ELEMENTSOF(prefix))`
  - `assert_se` (function, line 74) `assert_se(sd_radv_new(&ra) >= 0);`
  - `ASSERT_RETURN_EXPECTED_SE` (function, line 77) `ASSERT_RETURN_EXPECTED_SE(sd_radv_set_ifindex(NULL, 0) < 0);`
  - `sd_radv_unset_mac` (function, line 123) `sd_radv_unset_mac(ra);`
  - `sd_radv_unset_mtu` (function, line 130) `sd_radv_unset_mtu(ra);`
  - `sd_radv_clear_rdnss` (function, line 137) `sd_radv_clear_rdnss(ra);`
  - `sd_radv_clear_dnssl` (function, line 144) `sd_radv_clear_dnssl(ra);`
  - `sd_radv_unset_home_agent` (function, line 149) `sd_radv_unset_home_agent(ra);`
  - `assert` (function, line 156) `assert(len >= sizeof(struct nd_router_advert));`
  - `printf` (function, line 157) `printf("Received Router Advertisement with lifetime %i sec\n", (buf[6] << 8) + buf[7]);`
  - `DEFINE_TEST_MAIN` (function, line 305) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/in-addr-util.h`, `src/basic/socket-util.h`, `src/libsystemd-network/icmp6-test-util.h`, `src/libsystemd-network/radv-internal.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`, `src/systemd/sd-ndisc-protocol.h`, `src/systemd/sd-radv.h`

## src/libsystemd-network/test-ndisc-rs.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `router_dump` (function, line 24) `static void router_dump(sd_ndisc_router *rt)`
  - `send_ra` (function, line 161) `static int send_ra(uint8_t flags)`
  - `test_callback_ra` (function, line 193) `static void test_callback_ra(sd_ndisc *nd, sd_ndisc_event_t event, void *message, void *userdata)`
  - `on_recv_rs` (function, line 229) `static int on_recv_rs(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 236) `TEST(rs)`
  - `send_ra_invalid_domain` (function, line 272) `static int send_ra_invalid_domain(uint8_t flags)`
  - `on_recv_rs_invalid_domain` (function, line 315) `static int on_recv_rs_invalid_domain(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 322) `TEST(invalid_domain)`
  - `neighbor_dump` (function, line 352) `static void neighbor_dump(sd_ndisc_neighbor *na)`
  - `send_na` (function, line 373) `static int send_na(uint32_t flags)`
  - `test_callback_na` (function, line 392) `static void test_callback_na(sd_ndisc *nd, sd_ndisc_event_t event, void *message, void *userdata)`
  - `on_recv_rs_na` (function, line 428) `static int on_recv_rs_na(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 435) `TEST(na)`
  - `on_recv_rs_timeout` (function, line 465) `static int on_recv_rs_timeout(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 514) `TEST(timeout)`
  - `assert_se` (function, line 33) `assert_se(rt);`
  - `log_info` (function, line 35) `log_info("--");`
  - `STRV_FOREACH` (function, line 148) `STRV_FOREACH(s, l) log_info("Domain: %s", *s);`
  - `log_debug` (function, line 188) `log_debug("%s: Sent RA with flag 0x%02x", __func__, flags);`
  - `sd_event_exit` (function, line 227) `sd_event_exit(e, 0);`
  - `DEFINE_TEST_MAIN` (function, line 543) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/strv.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-test-util.h`, `src/libsystemd-network/ndisc-internal.h`, `src/shared/tests.h`, `src/systemd/sd-ndisc.h`

## src/libsystemd-network/test-ndisc-send.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_icmp6_type` (function, line 47) `static int parse_icmp6_type(const char *str)`
  - `parse_preference` (function, line 61) `static int parse_preference(const char *str)`
  - `parse_argv` (function, line 73) `static int parse_argv(int argc, char *argv[])`
  - `send_icmp6` (function, line 320) `static int send_icmp6(int fd, const struct icmp6_hdr *hdr)`
  - `send_router_solicit` (function, line 354) `static int send_router_solicit(int fd)`
  - `send_router_advertisement` (function, line 364) `static int send_router_advertisement(int fd)`
  - `send_neighbor_solicit` (function, line 382) `static int send_neighbor_solicit(int fd)`
  - `send_neighbor_advertisement` (function, line 393) `static int send_neighbor_advertisement(int fd)`
  - `send_redirect` (function, line 405) `static int send_redirect(int fd)`
  - `run` (function, line 417) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 45) `STATIC_DESTRUCTOR_REGISTER(arg_redirected_header, freep);`
  - `assert` (function, line 128) `assert(argc >= 0);`
  - `version` (function, line 135) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 172) `SET_FLAG(arg_ra_flags, ND_RA_FLAG_MANAGED, r);`
  - `assert_not_reached` (function, line 284) `default: assert_not_reached();`
  - `ndisc_send` (function, line 351) `return ndisc_send(fd, &arg_dest.in6, hdr, options, now(CLOCK_BOOTTIME));`
  - `log_setup` (function, line 421) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 449) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/main-func.h`, `src/systemd/sd-ndisc-protocol.h`, `src/systemd/sd-netlink.h`

## src/libsystemd-network/test-sd-dhcp-lease.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 25) `TEST(dhcp_lease_parse_search_domains_ptr)`
  - `TEST` (function, line 38) `TEST(dhcp_lease_parse_search_domains_labels_and_ptr)`
  - `TEST` (function, line 54) `TEST(dhcp_lease_parse_search_domains_no_data)`
  - `TEST` (function, line 62) `TEST(dhcp_lease_parse_search_domains_loops)`
  - `TEST` (function, line 71) `TEST(dhcp_lease_parse_search_domains_wrong_len)`
  - `assert_se` (function, line 21) `assert_se(r == 2);`
  - `DEFINE_TEST_MAIN` (function, line 81) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/strv.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/shared/tests.h`
