# Subsystem: net

## src/include/override/net/if.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `if_nametoindex` (function, line 7) `extern unsigned int if_nametoindex(const char *__ifname);`
  - `if_indextoname` (function, line 9) `extern char *if_indextoname(unsigned int __ifindex, char __ifname[IF_NAMESIZE]);`
  - `IF_NAMESIZE` (macro, line 5) `#define IF_NAMESIZE`
- Depends on: `src/include/uapi/linux/if.h`
- Imported by: `src/basic/format-ifname.h`, `src/basic/socket-util.c`, `src/core/bpf-firewall.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/machine/machinectl.c`, `src/network/netdev/tuntap.c`, `src/network/networkd-address.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-state-file.c`, `src/network/test-network-tables.c`, `src/network/wait-online/wait-online-manager.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nss-myhostname/nss-myhostname.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/test-resolved-stream.c`, `src/shared/ethtool-util.c`, `src/shared/loopback-setup.c`, `src/test/test-local-addresses.c`, `src/test/test-nsresource.c`

## src/include/override/net/if_arp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/include/uapi/linux/if_arp.h`
- Imported by: `src/include/musl/netinet/if_ether.h`, `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/dhcp-packet.c`, `src/libsystemd-network/fuzz-dhcp-server.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-dhcp-option.c`, `src/libsystemd-network/test-dhcp-server.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/wlan.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-wiphy.c`, `src/udev/net/link-config.c`
