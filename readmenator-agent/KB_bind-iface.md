# Subsystem: bind-iface

## src/core/bpf/bind-iface/bind-iface-skel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13) `#define bpf_object__open_skeleton`
  - `bpf_object__load_skeleton` (macro, line 14) `#define bpf_object__load_skeleton`
  - `bpf_object__destroy_skeleton` (macro, line 15) `#define bpf_object__destroy_skeleton`
- Depends on: `src/shared/bpf-dlopen.h`
- Imported by: `src/core/bpf-bind-iface.c`

## src/core/bpf/bind-iface/bind-iface.bpf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SEC` (function, line 11) `SEC("cgroup/sock_create")
int sd_bind_interface(struct bpf_sock *ctx)`
- Depends on: `src/include/uapi/linux/bpf.h`
