# Subsystem: sysctl-monitor

## src/network/bpf/sysctl-monitor/sysctl-monitor-skel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__destroy_skeleton` (macro, line 13) `#define bpf_object__destroy_skeleton`
  - `bpf_object__load_skeleton` (macro, line 14) `#define bpf_object__load_skeleton`
  - `bpf_object__open_skeleton` (macro, line 15) `#define bpf_object__open_skeleton`
- Depends on: `src/shared/bpf-dlopen.h`
- Imported by: `src/network/networkd-sysctl.c`

## src/network/bpf/sysctl-monitor/sysctl-monitor.bpf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `str` (struct, line 32)
  - `my_streq` (function, line 21) `static bool my_streq(const char *s1, const char *s2, size_t l)`
  - `cut_last` (function, line 36) `static long cut_last(u64 i, struct str *str)`
  - `chop` (function, line 59) `static void chop(char *s, size_t l)`
  - `SEC` (function, line 64) `SEC("cgroup/sysctl")
int sysctl_monitor(struct bpf_sysctl *ctx)`
  - `__uint` (function, line 11) `__uint(type, BPF_MAP_TYPE_CGROUP_ARRAY);`
  - `__type` (function, line 12) `__type(key, u32);`
  - `bpf_loop` (function, line 61) `bpf_loop(l, cut_last, &str, 0);`
- Depends on: `src/network/bpf/sysctl-monitor/sysctl-write-event.h`

## src/network/bpf/sysctl-monitor/sysctl-write-event.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sysctl_write_event` (struct, line 15)
  - `TASK_COMM_LEN` (macro, line 6) `#define TASK_COMM_LEN`
- Imported by: `src/network/bpf/sysctl-monitor/sysctl-monitor.bpf.c`, `src/network/networkd-sysctl.c`
