# Subsystem: sysctl-monitor

## src/network/bpf/sysctl-monitor/sysctl-monitor-skel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__destroy_skeleton` (macro, line 13)
  - `bpf_object__load_skeleton` (macro, line 14)
  - `bpf_object__open_skeleton` (macro, line 15)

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

## src/network/bpf/sysctl-monitor/sysctl-write-event.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sysctl_write_event` (struct, line 15)
  - `TASK_COMM_LEN` (macro, line 6)
