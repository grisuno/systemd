# Subsystem: socket-bind

## src/core/bpf/socket-bind/socket-bind-api.bpf.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `socket_bind_rule` (struct, line 49)
  - `SOCKET_BIND_MAX_RULES` (macro, line 55)
  - `SOCKET_BIND_RULE_AF_MATCH_NOTHING` (macro, line 57)

## src/core/bpf/socket-bind/socket-bind-skel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13)
  - `bpf_object__load_skeleton` (macro, line 14)
  - `bpf_object__destroy_skeleton` (macro, line 15)

## src/core/bpf/socket-bind/socket-bind.bpf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_bind_map_t` (struct, line 23)
  - `match_af` (function, line 36) `static __always_inline bool match_af(
                __u8 address_family, const struct socket_bi...`
  - `match_protocol` (function, line 41) `static __always_inline bool match_protocol(
                __u32 protocol, const struct socket_b...`
  - `match_user_port` (function, line 46) `static __always_inline bool match_user_port(
                __u16 port, const struct socket_bind...`
  - `match` (function, line 52) `static __always_inline bool match(
                __u8 address_family,
                __u32 pro...`
  - `match_rules` (function, line 65) `static __always_inline bool match_rules(
                struct bpf_sock_addr *ctx,
             ...`
  - `bind_socket` (function, line 87) `static __always_inline int bind_socket(struct bpf_sock_addr *ctx)`
  - `SEC` (function, line 97) `SEC("cgroup/bind4")
int sd_bind4(struct bpf_sock_addr *ctx)`
  - `SEC` (function, line 105) `SEC("cgroup/bind6")
int sd_bind6(struct bpf_sock_addr *ctx)`
