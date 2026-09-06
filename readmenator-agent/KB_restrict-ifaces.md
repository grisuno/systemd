# Subsystem: restrict-ifaces

## src/core/bpf/restrict-ifaces/restrict-ifaces-skel.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13)
  - `bpf_object__load_skeleton` (macro, line 14)
  - `bpf_object__destroy_skeleton` (macro, line 15)

## src/core/bpf/restrict-ifaces/restrict-ifaces.bpf.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `restrict_network_interfaces_impl` (function, line 22) `static __always_inline int restrict_network_interfaces_impl(const struct __sk_buff *sk)`
  - `SEC` (function, line 41) `SEC("cgroup_skb/egress")
int sd_restrictif_e(const struct __sk_buff *sk)`
  - `SEC` (function, line 46) `SEC("cgroup_skb/ingress")
int sd_restrictif_i(const struct __sk_buff *sk)`
  - `DROP` (macro, line 19)
  - `PASS` (macro, line 21)
