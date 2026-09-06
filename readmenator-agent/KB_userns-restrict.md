# Subsystem: userns-restrict

## src/nsresourced/bpf/userns-restrict/userns-restrict-skel.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_object__attach_skeleton` (macro, line 13)
  - `bpf_object__destroy_skeleton` (macro, line 14)
  - `bpf_object__load_skeleton` (macro, line 15)
  - `bpf_object__open_skeleton` (macro, line 16)

## src/nsresourced/bpf/userns-restrict/userns-restrict.bpf.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mnt_id_map` (struct, line 51)
  - `real_mount` (function, line 76) `static inline struct mount *real_mount(struct vfsmount *mnt)`
  - `uid_is_dynamic` (function, line 80) `static inline bool uid_is_dynamic(uid_t uid)`
  - `uid_is_container` (function, line 84) `static inline bool uid_is_container(uid_t uid)`
  - `uid_is_transient` (function, line 88) `static inline bool uid_is_transient(uid_t uid)`
  - `userns_owns_mount` (function, line 92) `static int userns_owns_mount(struct user_namespace *userns, struct vfsmount *v)`
  - `validate_mount` (function, line 118) `static int validate_mount(struct vfsmount *v, int ret)`
  - `SEC` (function, line 172) `SEC("lsm/path_chown")
int BPF_PROG(userns_restrict_path_chown, struct path *path, unsigned long l...`
  - `SEC` (function, line 224) `SEC("lsm/path_mkdir")
int BPF_PROG(userns_restrict_path_mkdir, struct path *dir, struct dentry *d...`
  - `SEC` (function, line 236) `SEC("lsm/path_symlink")
int BPF_PROG(userns_restrict_path_symlink, const struct path *dir, struct...`
  - `SEC` (function, line 241) `SEC("lsm/path_link")
int BPF_PROG(userns_restrict_path_link, struct dentry *old_dentry, const str...`
  - `SEC` (function, line 246) `SEC("lsm/task_fix_setgroups")
int BPF_PROG(userns_restrict_task_fix_setgroups, struct cred *new_c...`
  - `SEC` (function, line 278) `SEC("kprobe/retire_userns_sysctls")
int BPF_KPROBE(userns_restrict_retire_userns_sysctls, struct ...`
  - `CONTAINER_UID_MIN` (macro, line 22)
  - `CONTAINER_UID_MAX` (macro, line 24)
  - `USER_NAMESPACE_DEPTH_MAX` (macro, line 49)
