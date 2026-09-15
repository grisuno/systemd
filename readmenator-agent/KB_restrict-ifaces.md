# Subsystem: restrict-ifaces

## src/core/bpf/restrict-ifaces/restrict-ifaces-skel.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13) `#define bpf_object__open_skeleton`
  - `bpf_object__load_skeleton` (macro, line 14) `#define bpf_object__load_skeleton`
  - `bpf_object__destroy_skeleton` (macro, line 15) `#define bpf_object__destroy_skeleton`
- Depends on: `src/shared/bpf-dlopen.h`
- Imported by: `src/core/bpf-restrict-ifaces.c`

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
  - `__uint` (function, line 15) `__uint(type, BPF_MAP_TYPE_HASH);`
  - `__type` (function, line 16) `__type(key, __u32);`
  - `DROP` (macro, line 19) `#define DROP`
  - `PASS` (macro, line 21) `#define PASS`
- Depends on: `src/include/uapi/linux/bpf.h`
