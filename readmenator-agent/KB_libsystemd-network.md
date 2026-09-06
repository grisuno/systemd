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

## src/libsystemd-network/dhcp-client-id-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_client_id` (struct, line 19)
  - `client_id_size_is_valid` (function, line 50) `static inline bool client_id_size_is_valid(size_t size)`
  - `client_id_data_size_is_valid` (function, line 54) `static inline bool client_id_data_size_is_valid(size_t size)`
  - `MIN_CLIENT_ID_LEN` (macro, line 14)
  - `MAX_CLIENT_ID_LEN` (macro, line 15)
  - `MIN_CLIENT_ID_DATA_LEN` (macro, line 16)
  - `MAX_CLIENT_ID_DATA_LEN` (macro, line 17)

## src/libsystemd-network/dhcp-client-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCP_CLIENT_DONT_DESTROY` (macro, line 36)
  - `log_dhcp_client_errno` (macro, line 38)
  - `log_dhcp_client` (macro, line 44)

## src/libsystemd-network/dhcp-duid-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `duid` (struct, line 32)
  - `sd_dhcp_duid` (struct, line 63)
  - `duid_size_is_valid` (function, line 70) `static inline bool duid_size_is_valid(size_t size)`
  - `duid_data_size_is_valid` (function, line 74) `static inline bool duid_data_size_is_valid(size_t size)`
  - `SYSTEMD_PEN` (macro, line 10)
  - `MIN_DUID_DATA_LEN` (macro, line 26)
  - `MAX_DUID_DATA_LEN` (macro, line 27)
  - `MIN_DUID_LEN` (macro, line 28)
  - `MAX_DUID_LEN` (macro, line 29)

## src/libsystemd-network/dhcp-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_route` (struct, line 15)
  - `sd_dhcp_raw_option` (struct, line 21)
  - `sd_dhcp_lease` (struct, line 29)
  - `dhcp_lease_unref_and_replace` (macro, line 99)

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

## src/libsystemd-network/dhcp-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/libsystemd-network/dhcp-option.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_option` (struct, line 10)
  - `DHCPServerData` (struct, line 20)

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
  - `DHCP_CLIENT_MIN_OPTIONS_SIZE` (macro, line 13)

## src/libsystemd-network/dhcp-packet.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd-network/dhcp-protocol.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCPMessage` (struct, line 38)
  - `DHCPPacket` (struct, line 45)
  - `MIN_V6ONLY_WAIT_USEC` (macro, line 19)
  - `DHCP_MESSAGE_HEADER_DEFINITION` (macro, line 20)
  - `DHCP_IP_SIZE` (macro, line 52)
  - `DHCP_IP_UDP_SIZE` (macro, line 54)
  - `DHCP_HEADER_SIZE` (macro, line 55)
  - `DHCP_MIN_MESSAGE_SIZE` (macro, line 56)
  - `DHCP_MIN_OPTIONS_SIZE` (macro, line 57)
  - `DHCP_MIN_PACKET_SIZE` (macro, line 58)
  - `DHCP_MAGIC_COOKIE` (macro, line 59)
  - `DHCP_MAX_FQDN_LENGTH` (macro, line 96)

## src/libsystemd-network/dhcp-server-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_server` (struct, line 28)
  - `DHCPRequest` (struct, line 84)
  - `log_dhcp_server_errno` (macro, line 107)
  - `log_dhcp_server` (macro, line 113)

## src/libsystemd-network/dhcp-server-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_server_lease` (struct, line 10)

## src/libsystemd-network/dhcp6-client-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd-network/dhcp6-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp6_client` (struct, line 27)
  - `log_dhcp6_client_errno` (macro, line 86)
  - `log_dhcp6_client` (macro, line 92)

## src/libsystemd-network/dhcp6-lease-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp6_lease` (struct, line 15)
  - `_FOREACH_DHCP6_ADDRESS` (macro, line 81)
  - `FOREACH_DHCP6_ADDRESS` (macro, line 86)
  - `_FOREACH_DHCP6_PD_PREFIX` (macro, line 88)
  - `FOREACH_DHCP6_PD_PREFIX` (macro, line 93)

## src/libsystemd-network/dhcp6-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_network_bind_udp_socket` (function, line 14) `int dhcp6_network_bind_udp_socket(int ifindex, const struct in6_addr *local_address)`
  - `dhcp6_network_send_udp_socket` (function, line 53) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *server_address, const void *packe...`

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
  - `DHCP6_OPTION_IA_NA_LEN` (macro, line 24)
  - `DHCP6_OPTION_IA_PD_LEN` (macro, line 26)
  - `DHCP6_OPTION_IA_TA_LEN` (macro, line 27)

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

## src/libsystemd-network/dhcp6-protocol.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_message_status_to_errno` (function, line 88) `int dhcp6_message_status_to_errno(DHCP6Status s)`

## src/libsystemd-network/dhcp6-protocol.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DHCP6Message` (struct, line 11)
  - `DHCP6_MIN_OPTIONS_SIZE` (macro, line 23)
  - `IN6_ADDR_ALL_DHCP6_RELAY_AGENTS_AND_SERVERS` (macro, line 26)
  - `DHCP6_INF_TIMEOUT` (macro, line 37)
  - `DHCP6_INF_MAX_RT` (macro, line 39)
  - `DHCP6_SOL_MAX_DELAY` (macro, line 40)
  - `DHCP6_SOL_TIMEOUT` (macro, line 41)
  - `DHCP6_SOL_MAX_RT` (macro, line 42)
  - `DHCP6_REQ_TIMEOUT` (macro, line 43)
  - `DHCP6_REQ_MAX_RT` (macro, line 44)
  - `DHCP6_REQ_MAX_RC` (macro, line 45)
  - `DHCP6_REN_TIMEOUT` (macro, line 46)
  - `DHCP6_REN_MAX_RT` (macro, line 47)
  - `DHCP6_REB_TIMEOUT` (macro, line 48)
  - `DHCP6_REB_MAX_RT` (macro, line 49)

## src/libsystemd-network/dns-resolver-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dns_resolver` (struct, line 11)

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

## src/libsystemd-network/fuzz-dhcp-server-relay.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sendto` (function, line 7) `ssize_t sendto(int __fd, const void *__buf, size_t __n, int flags, const struct sockaddr *__addr,...`
  - `sendmsg` (function, line 11) `ssize_t sendmsg(int __fd, const struct msghdr *__message, int flags)`
  - `LLVMFuzzerTestOneInput` (function, line 15) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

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

## src/libsystemd-network/fuzz-dhcp6-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dhcp6_network_send_udp_socket` (function, line 14) `int dhcp6_network_send_udp_socket(int s, const struct in6_addr *server_address, const void *packe...`
  - `dhcp6_network_bind_udp_socket` (function, line 18) `int dhcp6_network_bind_udp_socket(int index, const struct in6_addr *local_address)`
  - `fuzz_client` (function, line 23) `static void fuzz_client(sd_dhcp6_client *client, const uint8_t *data, size_t size, DHCP6State state)`
  - `LLVMFuzzerTestOneInput` (function, line 67) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/libsystemd-network/fuzz-lldp-rx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 17) `int lldp_network_bind_raw_socket(int ifindex)`
  - `LLVMFuzzerTestOneInput` (function, line 24) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/libsystemd-network/fuzz-ndisc-rs.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_with_sd_ndisc` (function, line 16) `static void test_with_sd_ndisc(const uint8_t *data, size_t size)`
  - `test_with_sd_radv` (function, line 36) `static void test_with_sd_radv(const uint8_t *data, size_t size)`
  - `test_with_icmp6_packet` (function, line 58) `static void test_with_icmp6_packet(const uint8_t *data, size_t size)`
  - `LLVMFuzzerTestOneInput` (function, line 85) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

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

## src/libsystemd-network/icmp6-packet.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ICMP6Packet` (struct, line 9)
  - `ICMP6_MAX_NORMAL_PAYLOAD_SIZE` (macro, line 25)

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

## src/libsystemd-network/icmp6-test-util.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/libsystemd-network/icmp6-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IN6_ADDR_ALL_ROUTERS_MULTICAST` (macro, line 11)
  - `IN6_ADDR_ALL_NODES_MULTICAST` (macro, line 17)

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

## src/libsystemd-network/lldp-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lldp_network_bind_raw_socket` (function, line 8) `int lldp_network_bind_raw_socket(int ifindex)`

## src/libsystemd-network/lldp-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd-network/lldp-rx-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_lldp_rx` (struct, line 11)
  - `log_lldp_rx_errno` (macro, line 39)
  - `log_lldp_rx` (macro, line 45)

## src/libsystemd-network/ndisc-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc` (struct, line 22)
  - `NDISC_ROUTER_SOLICITATION_INTERVAL` (macro, line 17)
  - `NDISC_MAX_ROUTER_SOLICITATION_INTERVAL` (macro, line 19)
  - `NDISC_MAX_ROUTER_SOLICITATIONS` (macro, line 20)
  - `log_ndisc_errno` (macro, line 46)
  - `log_ndisc` (macro, line 52)

## src/libsystemd-network/ndisc-neighbor-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_neighbor` (struct, line 8)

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
  - `MAX_OPTIONS` (macro, line 30)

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
  - `PREF64_SCALED_LIFETIME_MASK` (macro, line 91)
  - `PREF64_PLC_MASK` (macro, line 92)
  - `PREF64_MAX_LIFETIME_USEC` (macro, line 93)

## src/libsystemd-network/ndisc-redirect-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_redirect` (struct, line 8)

## src/libsystemd-network/ndisc-router-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_router` (struct, line 14)

## src/libsystemd-network/ndisc-router-solicit-internal.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_ndisc_router_solicit` (struct, line 6)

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

## src/libsystemd-network/network-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `triple_timestamp_from_cmsg` (function, line 48) `triple_timestamp_from_cmsg(&(triple_timestamp)`
  - `log_interface_prefix_full_errno_zerook` (macro, line 8)
  - `log_interface_prefix_full_errno` (macro, line 24)
  - `TRIPLE_TIMESTAMP_FROM_CMSG` (macro, line 47)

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

## src/libsystemd-network/network-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_dhcp_route` (struct, line 21)
  - `sd_dhcp_lease` (struct, line 22)

## src/libsystemd-network/radv-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_radv` (struct, line 79)
  - `RADV_MIN_MAX_TIMEOUT_USEC` (macro, line 19)
  - `RADV_MAX_MAX_TIMEOUT_USEC` (macro, line 20)
  - `RADV_DEFAULT_MAX_TIMEOUT_USEC` (macro, line 21)
  - `RADV_MIN_MIN_TIMEOUT_USEC` (macro, line 28)
  - `RADV_MIN_ROUTER_LIFETIME_USEC` (macro, line 38)
  - `RADV_MAX_ROUTER_LIFETIME_USEC` (macro, line 39)
  - `RADV_DEFAULT_ROUTER_LIFETIME_USEC` (macro, line 40)
  - `RADV_MAX_UINT32_MSEC_USEC` (macro, line 44)
  - `RADV_MAX_REACHABLE_TIME_USEC` (macro, line 45)
  - `RADV_MAX_RETRANSMIT_USEC` (macro, line 46)
  - `RADV_DEFAULT_PREFERRED_LIFETIME_USEC` (macro, line 50)
  - `RADV_DEFAULT_VALID_LIFETIME_USEC` (macro, line 51)
  - `RADV_MAX_INITIAL_RTR_ADVERT_INTERVAL_USEC` (macro, line 58)
  - `RADV_MAX_INITIAL_RTR_ADVERTISEMENTS` (macro, line 59)
  - `RADV_MAX_FINAL_RTR_ADVERTISEMENTS` (macro, line 60)
  - `RADV_MIN_DELAY_BETWEEN_RAS` (macro, line 61)
  - `RADV_MAX_RA_DELAY_TIME_USEC` (macro, line 62)
  - `RADV_PREF64_DEFAULT_LIFETIME_USEC` (macro, line 65)
  - `RADV_RDNSS_MAX_LIFETIME_USEC` (macro, line 66)
  - `RADV_DNSSL_MAX_LIFETIME_USEC` (macro, line 68)
  - `RADV_HOME_AGENT_MAX_LIFETIME_USEC` (macro, line 72)
  - `log_radv_errno` (macro, line 104)
  - `log_radv` (macro, line 110)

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
  - `MAX_MAC_ADDR_LEN` (macro, line 38)
  - `RESTART_AFTER_NAK_MIN_USEC` (macro, line 40)
  - `RESTART_AFTER_NAK_MAX_USEC` (macro, line 42)
  - `TRANSIENT_FAILURE_ATTEMPTS` (macro, line 43)
  - `RFC2131_RANDOM_FUZZ` (macro, line 750)
  - `T1_DEFAULT` (macro, line 765)
  - `T2_DEFAULT` (macro, line 766)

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
  - `HASH_KEY` (macro, line 16)
  - `APPLICATION_ID` (macro, line 18)
  - `USEC_2000` (macro, line 19)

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
  - `DEFINE_GET_TIMESTAMP` (macro, line 111)

## src/libsystemd-network/sd-dhcp-server-lease.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SavedInfo` (struct, line 467)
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
  - `DHCP_DEFAULT_LEASE_TIME_USEC` (macro, line 29)
  - `DHCP_MAX_LEASE_TIME_USEC` (macro, line 31)
  - `HASH_KEY` (macro, line 1088)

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
  - `DHCP6_CLIENT_DONT_DESTROY` (macro, line 32)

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
  - `IRT_DEFAULT` (macro, line 19)
  - `IRT_MINIMUM` (macro, line 21)
  - `DEFINE_GET_TIME_FUNCTIONS` (macro, line 78)
  - `DEFINE_GET_TIMESTAMP2` (macro, line 358)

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

## src/libsystemd-network/sd-ipv4acd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_ipv4acd` (struct, line 58)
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
  - `PROBE_WAIT` (macro, line 27)
  - `PROBE_MIN` (macro, line 28)
  - `PROBE_MAX` (macro, line 29)
  - `ANNOUNCE_WAIT` (macro, line 30)
  - `TOTAL_TIME_UNITS` (macro, line 31)
  - `ANNOUNCE_INTERVAL_USEC` (macro, line 34)
  - `RATE_LIMIT_INTERVAL_USEC` (macro, line 35)
  - `DEFEND_INTERVAL_USEC` (macro, line 36)
  - `PROBE_NUM` (macro, line 39)
  - `ANNOUNCE_NUM` (macro, line 40)
  - `MAX_CONFLICTS` (macro, line 41)
  - `DEFAULT_ACD_TIMEOUT_USEC` (macro, line 44)
  - `log_ipv4acd_errno` (macro, line 89)
  - `log_ipv4acd` (macro, line 95)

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
  - `IPV4LL_NETWORK` (macro, line 16)
  - `IPV4LL_NETMASK` (macro, line 18)
  - `IPV4LL_DONT_DESTROY` (macro, line 19)
  - `log_ipv4ll_errno` (macro, line 46)
  - `log_ipv4ll` (macro, line 52)
  - `PICK_HASH_KEY` (macro, line 229)
  - `MAC_HASH_KEY` (macro, line 253)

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
  - `LLDP_DEFAULT_NEIGHBORS_MAX` (macro, line 25)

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
  - `LLDP_APP_ID` (macro, line 21)
  - `LLDP_FAST_TX_INIT` (macro, line 25)
  - `LLDP_TX_HOLD` (macro, line 28)
  - `LLDP_TX_JITTER_USEC` (macro, line 31)
  - `LLDP_TX_INTERVAL_USEC` (macro, line 34)
  - `LLDP_FAST_TX_INTERVAL_USEC` (macro, line 37)
  - `LLDP_TX_TTL` (macro, line 38)
  - `log_lldp_tx_errno` (macro, line 70)
  - `log_lldp_tx` (macro, line 76)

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
  - `DEFINE_GET_TIMESTAMP` (macro, line 64)
  - `DEFINE_GETTER` (macro, line 292)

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
  - `NDISC_TIMEOUT_NO_RA_USEC` (macro, line 28)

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

## src/libsystemd-network/test-acd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acd_handler` (function, line 12) `static void acd_handler(sd_ipv4acd *acd, int event, void *userdata)`
  - `client_run` (function, line 30) `static int client_run(int ifindex, const struct in_addr *pa, const struct ether_addr *ha, sd_even...`
  - `test_acd` (function, line 52) `static int test_acd(const char *ifname, const char *address)`
  - `main` (function, line 79) `int main(int argc, char *argv[])`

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
  - `DHCP6_CLIENT_EVENT_TEST_ADVERTISED` (macro, line 26)
  - `IA_ID_BYTES` (macro, line 28)
  - `IA_NA_ADDRESS1_BYTES` (macro, line 30)
  - `IA_NA_ADDRESS2_BYTES` (macro, line 32)
  - `IA_PD_PREFIX1_BYTES` (macro, line 34)
  - `IA_PD_PREFIX2_BYTES` (macro, line 36)
  - `DNS1_BYTES` (macro, line 38)
  - `DNS2_BYTES` (macro, line 40)
  - `SNTP1_BYTES` (macro, line 42)
  - `SNTP2_BYTES` (macro, line 44)
  - `NTP1_BYTES` (macro, line 46)
  - `NTP2_BYTES` (macro, line 48)
  - `SIP1_BYTES` (macro, line 50)
  - `SIP2_BYTES` (macro, line 52)
  - `CLIENT_ID_BYTES` (macro, line 54)
  - `SERVER_ID_BYTES` (macro, line 56)
  - `VENDOR_SUBOPTION_BYTES` (macro, line 58)

## src/libsystemd-network/test-ipv4ll-manual.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ll_handler` (function, line 14) `static void ll_handler(sd_ipv4ll *ll, int event, void *userdata)`
  - `client_run` (function, line 35) `static int client_run(int ifindex, const char *seed_str, const struct in_addr *start_address, con...`
  - `test_ll` (function, line 67) `static int test_ll(const char *ifname, const char *seed, const struct in_addr *start_address)`
  - `main` (function, line 91) `int main(int argc, char *argv[])`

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
  - `TEST_LLDP_PORT` (macro, line 16)
  - `TEST_LLDP_TYPE_SYSTEM_NAME` (macro, line 18)
  - `TEST_LLDP_TYPE_SYSTEM_DESC` (macro, line 19)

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
