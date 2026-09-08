# Subsystem: libc

## src/libc/bpf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_bpf` (function, line 8) `int missing_bpf(int cmd, union bpf_attr *attr, size_t size)`
  - `syscall` (function, line 9) `return syscall(__NR_bpf, cmd, attr, size);`
- Depends on: `src/include/override/sys/bpf.h`, `src/include/override/sys/syscall.h`

## src/libc/ioprio.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_ioprio_get` (function, line 8) `int missing_ioprio_get(int which, int who)`
  - `missing_ioprio_set` (function, line 14) `int missing_ioprio_set(int which, int who, int ioprio)`
  - `syscall` (function, line 9) `return syscall(__NR_ioprio_get, which, who);`
- Depends on: `src/include/override/sys/ioprio.h`, `src/include/override/sys/syscall.h`

## src/libc/kcmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_kcmp` (function, line 8) `int missing_kcmp(pid_t pid1, pid_t pid2, int type, unsigned long idx1, unsigned long idx2)`
  - `syscall` (function, line 9) `return syscall(__NR_kcmp, pid1, pid2, type, idx1, idx2);`
- Depends on: `src/include/override/sys/kcmp.h`, `src/include/override/sys/syscall.h`

## src/libc/keyctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_keyctl` (function, line 8) `long missing_keyctl(int cmd, unsigned long arg2, unsigned long arg3, unsigned long arg4, unsigned...`
  - `missing_add_key` (function, line 14) `key_serial_t missing_add_key(const char *type, const char *description, const void *payload, size...`
  - `missing_request_key` (function, line 20) `key_serial_t missing_request_key(const char *type, const char *description, const char *callout_i...`
  - `syscall` (function, line 9) `return syscall(__NR_keyctl, cmd, arg2, arg3, arg4, arg5);`
- Depends on: `src/include/override/sys/keyctl.h`, `src/include/override/sys/syscall.h`

## src/libc/mempolicy.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_set_mempolicy` (function, line 8) `int missing_set_mempolicy(int mode, const unsigned long *nodemask, unsigned long maxnode)`
  - `missing_get_mempolicy` (function, line 14) `int missing_get_mempolicy(int *mode, unsigned long *nodemask, unsigned long maxnode, void *addr, ...`
  - `syscall` (function, line 9) `return syscall(__NR_set_mempolicy, mode, nodemask, maxnode);`
- Depends on: `src/include/override/sys/mempolicy.h`, `src/include/override/sys/syscall.h`

## src/libc/mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_fsopen` (function, line 8) `int missing_fsopen(const char *fsname, unsigned flags)`
  - `missing_fsmount` (function, line 14) `int missing_fsmount(int fd, unsigned flags, unsigned ms_flags)`
  - `missing_move_mount` (function, line 20) `int missing_move_mount(int from_dfd, const char *from_pathname, int to_dfd, const char *to_pathna...`
  - `missing_fsconfig` (function, line 26) `int missing_fsconfig(int fd, unsigned cmd, const char *key, const void *value, int aux)`
  - `missing_open_tree` (function, line 32) `int missing_open_tree(int dfd, const char *filename, unsigned flags)`
  - `missing_mount_setattr` (function, line 38) `int missing_mount_setattr(int dfd, const char *path, unsigned flags, struct mount_attr *attr, siz...`
  - `missing_open_tree_attr` (function, line 44) `int missing_open_tree_attr(int dfd, const char *filename, unsigned int flags, struct mount_attr *...`
  - `syscall` (function, line 9) `return syscall(__NR_fsopen, fsname, flags);`
- Depends on: `src/include/override/sys/mount.h`, `src/include/override/sys/syscall.h`

## src/libc/pidfd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_pidfd_open` (function, line 8) `int missing_pidfd_open(pid_t pid, unsigned flags)`
  - `missing_pidfd_send_signal` (function, line 14) `int missing_pidfd_send_signal(int fd, int sig, siginfo_t *info, unsigned flags)`
  - `syscall` (function, line 9) `return syscall(__NR_pidfd_open, pid, flags);`
- Depends on: `src/include/override/sys/pidfd.h`, `src/include/override/sys/syscall.h`

## src/libc/quota.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_quotactl_fd` (function, line 8) `int missing_quotactl_fd(int fd, int cmd, int id, void *addr)`
  - `syscall` (function, line 9) `return syscall(__NR_quotactl_fd, fd, cmd, id, addr);`
- Depends on: `src/include/override/sys/quota.h`, `src/include/override/sys/syscall.h`

## src/libc/sched.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_sched_setattr` (function, line 8) `int missing_sched_setattr(pid_t pid, struct sched_attr *attr, unsigned flags)`
  - `syscall` (function, line 9) `return syscall(__NR_sched_setattr, pid, attr, flags);`
- Depends on: `src/include/override/sched.h`, `src/include/override/sys/syscall.h`

## src/libc/signal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_rt_tgsigqueueinfo` (function, line 8) `int missing_rt_tgsigqueueinfo(pid_t tgid, pid_t tid, int sig, siginfo_t *info)`
  - `syscall` (function, line 9) `return syscall(__NR_rt_tgsigqueueinfo, tgid, tid, sig, info);`
- Depends on: `src/include/override/signal.h`, `src/include/override/sys/syscall.h`

## src/libc/stat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_fchmodat2` (function, line 8) `int missing_fchmodat2(int dirfd, const char *path, mode_t mode, int flags)`
  - `syscall` (function, line 9) `return syscall(__NR_fchmodat2, dirfd, path, mode, flags);`
- Depends on: `src/include/override/sys/syscall.h`

## src/libc/unistd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_pivot_root` (function, line 7) `int missing_pivot_root(const char *new_root, const char *put_old)`
  - `syscall` (function, line 8) `return syscall(__NR_pivot_root, new_root, put_old);`
- Depends on: `src/include/override/sys/syscall.h`

## src/libc/xattr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_setxattrat` (function, line 8) `int missing_setxattrat(int fd, const char *path, int at_flags, const char *name, const struct xat...`
  - `missing_removexattrat` (function, line 14) `int missing_removexattrat(int fd, const char *path, int at_flags, const char *name)`
  - `syscall` (function, line 9) `return syscall(__NR_setxattrat, fd, path, at_flags, name, args, size);`
- Depends on: `src/include/override/sys/syscall.h`, `src/include/override/sys/xattr.h`
