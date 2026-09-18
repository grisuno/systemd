# Subsystem: restrict-fs

## src/core/bpf/restrict-fs/restrict-fs-skel.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__open_skeleton` (macro, line 13) `#define bpf_object__open_skeleton`
  - `bpf_object__load_skeleton` (macro, line 14) `#define bpf_object__load_skeleton`
  - `bpf_object__destroy_skeleton` (macro, line 15) `#define bpf_object__destroy_skeleton`
- Depends on: `src/shared/bpf-dlopen.h`
- Imported by: `src/core/bpf-restrict-fs.c`

## src/core/bpf/restrict-fs/restrict-fs.bpf.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `super_block` (struct, line 18)
  - `inode` (struct, line 22)
  - `file` (struct, line 26)
  - `SEC` (function, line 39) `SEC("lsm/file_open")
int BPF_PROG(restrict_filesystems, struct file *file, int ret)`
- Depends on: `src/include/uapi/linux/bpf.h`, `src/include/uapi/linux/sched/types.h`, `src/include/uapi/linux/stddef.h`
