# Subsystem: override

## src/include/override/fcntl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `F_DUPFD_QUERY` (macro, line 8) `#define F_DUPFD_QUERY`
  - `F_SEAL_EXEC` (macro, line 13) `#define F_SEAL_EXEC`
  - `AT_HANDLE_FID` (macro, line 18) `#define AT_HANDLE_FID`
  - `AT_HANDLE_MNT_ID_UNIQUE` (macro, line 23) `#define AT_HANDLE_MNT_ID_UNIQUE`
- Imported by: `src/basic/chattr-util.c`, `src/basic/confidential-virt.c`, `src/basic/dirent-util.c`, `src/basic/efivars.c`, `src/basic/fd-util.c`, `src/basic/fd-util.h`, `src/basic/fileio.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/log.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/random-util.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/sync-util.c`, `src/basic/terminal-util.c`, `src/basic/user-util.c`, `src/basic/xattr-util.c`, `src/bootctl/bootctl-unlink.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/dbus-service.c`, `src/core/efi-random.c`, `src/core/execute.c`, `src/core/ima-setup.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/show-status.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/coredump/coredumpctl.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/getty-generator/getty-generator.c`, `src/growfs/growfs.c`, `src/growfs/makefs.c`, `src/import/pull-job.c`, `src/import/test-qcow2.c`, `src/include/override/sys/mount.h`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-upload.c`, `src/journal/cat.c`, `src/journal/journald-console.c`, `src/journal/journald-kmsg.c`, `src/libsystemd-network/fuzz-dhcp-server-relay.c`, `src/libsystemd-network/fuzz-dhcp-server.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/login/inhibit.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/test-inhibit.c`, `src/login/test-session-properties.c`, `src/mstack/mstack-tool.c`, `src/network/netdev/tuntap.c`, `src/nspawn/nspawn-setuid.c`, `src/nsresourced/nsresourcework.c`, `src/portable/portabled-image-bus.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolved-manager.c`, `src/resolve/test-resolved-stream.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/shared/acpi-fpdt.c`, `src/shared/ask-password-api.c`, `src/shared/barrier.c`, `src/shared/base-filesystem.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-util.c`, `src/shared/chown-recursive.c`, `src/shared/clean-ipc.c`, `src/shared/condition.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/dm-util.c`, `src/shared/fdset.c`, `src/shared/install.c`, `src/shared/loop-util.c`, `src/shared/machine-id-setup.c`, `src/shared/ptyfwd.c`, `src/shared/rm-rf.c`, `src/shared/seccomp-util.c`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/smack-util.c`, `src/shared/socket-forward.c`, `src/shared/switch-root.c`, `src/shared/watchdog.c`, `src/shutdown/umount.c`, `src/sleep/sleep.c`, `src/sysext/sysext.c`, `src/systemd/sd-json.h`, `src/sysupdate/sysupdate-resource.c`, `src/test/test-acl-util.c`, `src/test/test-async.c`, `src/test/test-bpf-token.c`, `src/test/test-btrfs-physical-offset.c`, `src/test/test-btrfs.c`, `src/test/test-data-fd-util.c`, `src/test/test-fd-util.c`, `src/test/test-fdset.c`, `src/test/test-fiemap.c`, `src/test/test-fileio.c`, `src/test/test-id128.c`, `src/test/test-io-util.c`, `src/test/test-journal-importer.c`, `src/test/test-loop-block.c`, `src/test/test-mempress.c`, `src/test/test-namespace.c`, `src/test/test-ns.c`, `src/test/test-process-util.c`, `src/test/test-seccomp.c`, `src/test/test-sigbus.c`, `src/test/test-socket-util.c`, `src/test/test-stat-util.c`, `src/test/test-terminal-util.c`, `src/test/test-varlink.c`, `src/test/test-xattr-util.c`, `src/timedate/hwclock-util.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/ata_id/ata_id.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/fido_id/fido_id.c`, `src/udev/mtd_probe/mtd_probe.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udevadm-info.c`, `src/udev/v4l_id/v4l_id.c`, `src/vconsole/vconsole-setup.c`

## src/include/override/sched.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `__clone2` (function, line 44) `int __clone2(int (*fn)(void *), void *stack_base, size_t stack_size, int flags, void *arg);`
  - `missing_sched_setattr` (function, line 55) `int missing_sched_setattr(pid_t pid, struct sched_attr *attr, unsigned flags);`
  - `CLONE_NEWTIME` (macro, line 17) `#  define CLONE_NEWTIME`
  - `PF_KTHREAD` (macro, line 24) `#  define PF_KTHREAD`
  - `TASK_COMM_LEN` (macro, line 35) `#  define TASK_COMM_LEN`
  - `HAVE_CLONE` (macro, line 45) `#define HAVE_CLONE`
  - `HAVE_CLONE` (macro, line 49) `#define HAVE_CLONE`
  - `sched_setattr` (macro, line 56) `#  define sched_setattr`
  - `SCHED_EXT` (macro, line 62) `#  define SCHED_EXT`
- Depends on: `src/include/uapi/linux/sched/types.h`
- Imported by: `src/basic/argv-util.c`, `src/basic/memfd-util.c`, `src/basic/namespace-util.c`, `src/basic/raw-clone.c`, `src/basic/raw-clone.h`, `src/basic/uid-range.c`, `src/core/exec-invoke.c`, `src/core/load-fragment.c`, `src/core/namespace.c`, `src/home/homework-mount.c`, `src/import/import-common.c`, `src/journal/journalctl-filter.c`, `src/libc/sched.c`, `src/libsystemd/sd-bus/test-bus-benchmark.c`, `src/machine/machine.c`, `src/nspawn/nspawn-mount.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/portable/portable.c`, `src/shared/async.c`, `src/shared/cpu-set-util.h`, `src/shared/hostname-setup.c`, `src/shared/nsflags.h`, `src/shared/nsresource.c`, `src/shared/numa-util.c`, `src/shared/seccomp-util.c`, `src/test/test-argv-util.c`, `src/test/test-hostname-setup.c`, `src/test/test-loopback.c`, `src/test/test-mountpoint-util.c`, `src/test/test-namespace.c`, `src/test/test-sched-prio.c`, `src/test/test-sizeof.c`, `src/vmspawn/vmspawn.c`

## src/include/override/signal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `missing_rt_tgsigqueueinfo` (function, line 7) `int missing_rt_tgsigqueueinfo(pid_t tgid, pid_t tid, int sig, siginfo_t *info);`
  - `rt_tgsigqueueinfo` (macro, line 8) `#  define rt_tgsigqueueinfo`
- Imported by: `man/notify-selfcontained-example.c`, `src/basic/cgroup-util.c`, `src/basic/lock-util.c`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/sigbus.c`, `src/basic/signal-util.h`, `src/basic/terminal-util.c`, `src/cgtop/cgtop.c`, `src/core/mount.c`, `src/include/override/sys/pidfd.h`, `src/libc/signal.c`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/login/logind-session.c`, `src/modules-load/modules-load.c`, `src/resolve/test-resolved-stream.c`, `src/shared/exit-status.c`, `src/shared/killall.c`, `src/shared/logs-show.c`, `src/shared/ptyfwd.c`, `src/systemctl/systemctl.c`, `src/systemd/sd-event.h`, `src/test/test-parse-argument.c`, `src/udev/udevadm-test.c`

## src/include/override/unistd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `missing_pivot_root` (function, line 7) `int missing_pivot_root(const char *new_root, const char *put_old);`
  - `pivot_root` (macro, line 8) `#  define pivot_root`
