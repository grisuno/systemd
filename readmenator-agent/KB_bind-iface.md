# Subsystem: bind-iface

## src/core/bpf/bind-iface/bind-iface-skel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13)
  - `bpf_object__load_skeleton` (macro, line 14)
  - `bpf_object__destroy_skeleton` (macro, line 15)

## src/core/bpf/bind-iface/bind-iface.bpf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SEC` (function, line 11) `SEC("cgroup/sock_create")
int sd_bind_interface(struct bpf_sock *ctx)`
