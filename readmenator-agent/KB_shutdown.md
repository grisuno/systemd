# Subsystem: shutdown

## src/shutdown/detach-dm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DeviceMapper` (struct, line 21)
  - `device_mapper_free` (function, line 27) `static void device_mapper_free(DeviceMapper **head, DeviceMapper *m)`
  - `device_mapper_list_free` (function, line 37) `static void device_mapper_list_free(DeviceMapper **head)`
  - `dm_list_get` (function, line 44) `static int dm_list_get(DeviceMapper **head)`
  - `FOREACH_DEVICE` (function, line 66) `FOREACH_DEVICE(e, d)`
  - `delete_dm` (function, line 95) `static int delete_dm(DeviceMapper *m)`
  - `RET_NERRNO` (function, line 114) `return RET_NERRNO(ioctl(fd, DM_DEV_REMOVE, &(struct dm_ioctl)`
  - `dm_points_list_detach` (function, line 125) `static int dm_points_list_detach(DeviceMapper **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 135) `LIST_FOREACH(device_mapper, m, *head)`
  - `dm_detach_all` (function, line 158) `int dm_detach_all(bool *changed, bool last_try)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/include/uapi/linux/dm-ioctl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-dm.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-dm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dm_detach_all` (function, line 10) `int dm_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-dm.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-loopback.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LoopbackDevice` (struct, line 24)
  - `loopback_device_free` (function, line 30) `static void loopback_device_free(LoopbackDevice **head, LoopbackDevice *m)`
  - `loopback_device_list_free` (function, line 40) `static void loopback_device_list_free(LoopbackDevice **head)`
  - `loopback_list_get` (function, line 47) `static int loopback_list_get(LoopbackDevice **head)`
  - `FOREACH_DEVICE` (function, line 73) `FOREACH_DEVICE(e, d)`
  - `delete_loopback` (function, line 102) `static int delete_loopback(const char *device)`
  - `loopback_points_list_detach` (function, line 180) `static int loopback_points_list_detach(LoopbackDevice **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 193) `LIST_FOREACH(loopback_device, m, *head)`
  - `loopback_detach_all` (function, line 217) `int loopback_detach_all(bool *changed, bool last_try)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-loopback.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-loopback.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `loopback_detach_all` (function, line 10) `int loopback_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-loopback.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-md.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RaidDevice` (struct, line 23)
  - `raid_device_free` (function, line 29) `static void raid_device_free(RaidDevice **head, RaidDevice *m)`
  - `raid_device_list_free` (function, line 39) `static void raid_device_list_free(RaidDevice **head)`
  - `md_list_get` (function, line 46) `static int md_list_get(RaidDevice **head)`
  - `FOREACH_DEVICE` (function, line 73) `FOREACH_DEVICE(e, d)`
  - `delete_md` (function, line 126) `static int delete_md(RaidDevice *m)`
  - `md_points_list_detach` (function, line 151) `static int md_points_list_detach(RaidDevice **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 161) `LIST_FOREACH(raid_device, m, *head)`
  - `md_detach_all` (function, line 185) `int md_detach_all(bool *changed, bool last_try)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/basic/string-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-md.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-md.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `md_detach_all` (function, line 10) `int md_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-swap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `swap_device_free` (function, line 15) `static void swap_device_free(SwapDevice **head, SwapDevice *m)`
  - `swap_devices_list_free` (function, line 25) `void swap_devices_list_free(SwapDevice **head)`
  - `swap_list_get` (function, line 32) `int swap_list_get(const char *swaps, SwapDevice **head)`
  - `swap_points_list_off` (function, line 83) `static int swap_points_list_off(SwapDevice **head, bool *changed)`
  - `LIST_FOREACH` (function, line 89) `LIST_FOREACH(swap_device, m, *head)`
  - `swapoff_all` (function, line 107) `int swapoff_all(bool *changed)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/core/swap.h`, `src/shared/libmount-util.h`, `src/shutdown/detach-swap.h`

## src/shutdown/detach-swap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SwapDevice` (struct, line 14)
  - `swapoff_all` (function, line 11) `int swapoff_all(bool *changed);`
  - `swap_list_get` (function, line 19) `int swap_list_get(const char *swaps, SwapDevice **head);`
  - `swap_devices_list_free` (function, line 20) `void swap_devices_list_free(SwapDevice **head);`
- Depends on: `src/basic/list.h`, `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-swap.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`

## src/shutdown/shutdown.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 59) `static int parse_argv(int argc, char *argv[])`
  - `switch_root_initramfs` (function, line 165) `static int switch_root_initramfs(void)`
  - `sync_making_progress` (function, line 188) `static int sync_making_progress(unsigned long long *prev_dirty)`
  - `sync_with_progress` (function, line 224) `int sync_with_progress(int fd)`
  - `bump_sysctl_printk_log_level` (function, line 275) `static void bump_sysctl_printk_log_level(int min_level)`
  - `init_watchdog` (function, line 285) `static void init_watchdog(void)`
  - `notify_supervisor` (function, line 308) `static void notify_supervisor(void)`
  - `main` (function, line 330) `int main(int argc, char *argv[])`
  - `sync` (function, line 168) `* * Disable sync() during switch-root, we after all sync'ed here plenty, and a dumb sync (as opposed * to the "smart" sync() we did here that looks at progress parameters) would defeat much of our * e`
  - `freeze` (function, line 360) `* or an error is encountered and we freeze(), the user can still initiate a force reboot * through kernel. */ (void) reboot(RB_ENABLE_CAD);`
  - `SYNC_PROGRESS_ATTEMPTS` (macro, line 52) `#define SYNC_PROGRESS_ATTEMPTS`
  - `SYNC_TIMEOUT_USEC` (macro, line 53) `#define SYNC_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/getopt-defs.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/mount.h`, `src/shared/async.h`, `src/shared/binfmt-util.h`, `src/shared/cgroup-setup.h`, `src/shared/coredump-util.h`, `src/shared/exec-util.h`, `src/shared/killall.h`, `src/shared/printk-util.h`, `src/shared/reboot-util.h`, `src/shared/switch-root.h`, `src/shared/watchdog.h`, `src/shutdown/detach-dm.h`, `src/shutdown/detach-loopback.h`, `src/shutdown/detach-md.h`, `src/shutdown/detach-swap.h`, `src/shutdown/shutdown.h`, `src/shutdown/umount.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`

## src/shutdown/shutdown.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sync_with_progress` (function, line 4) `int sync_with_progress(int fd);`
- Imported by: `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`

## src/shutdown/test-umount.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_mount_points_list_one` (function, line 11) `static void test_mount_points_list_one(const char *fname)`
  - `TEST` (function, line 34) `TEST(mount_points_list)`
  - `test_swap_list_one` (function, line 41) `static void test_swap_list_one(const char *fname)`
  - `TEST` (function, line 63) `TEST(swap_list)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/shared/tests.h`, `src/shutdown/detach-swap.h`, `src/shutdown/umount.h`

## src/shutdown/umount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mount_point_free` (function, line 35) `static void mount_point_free(MountPoint **head, MountPoint *m)`
  - `mount_points_list_free` (function, line 46) `void mount_points_list_free(MountPoint **head)`
  - `mount_points_list_get` (function, line 53) `int mount_points_list_get(FILE *f, MountPoint **head)`
  - `nonunmountable_path` (function, line 178) `static bool nonunmountable_path(const char *path)`
  - `log_umount_blockers` (function, line 185) `static void log_umount_blockers(const char *mnt)`
  - `FOREACH_DIRENT_ALL` (function, line 193) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `FOREACH_DIRENT` (function, line 213) `FOREACH_DIRENT(fd_de, fd_dir, break)`
  - `remount_with_timeout` (function, line 251) `static int remount_with_timeout(MountPoint *m, bool last_try)`
  - `umount_with_timeout` (function, line 313) `static int umount_with_timeout(MountPoint *m, bool last_try)`
  - `mount_points_list_umount` (function, line 384) `static int mount_points_list_umount(MountPoint **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 391) `LIST_FOREACH(mount_point, m, *head)`
  - `umount_all_once` (function, line 482) `static int umount_all_once(bool *changed, bool last_try)`
  - `umount_all` (function, line 496) `int umount_all(bool *changed, bool last_try)`
  - `mount_option_mangle` (function, line 88) `* * Even if there are duplicates later in mount_option_mangle() they shouldn't hurt anyways as * they override each other. */ if (!strextend_with_separator(&options, ",", sym_mnt_fs_get_vfs_options(fs`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/virt.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/shared/fstab-util.h`, `src/shared/libmount-util.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shutdown/umount.h`

## src/shutdown/umount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MountPoint` (struct, line 14)
  - `umount_all` (function, line 11) `int umount_all(bool *changed, bool last_try);`
  - `mount_points_list_get` (function, line 24) `int mount_points_list_get(FILE *f, MountPoint **head);`
  - `mount_points_list_free` (function, line 25) `void mount_points_list_free(MountPoint **head);`
- Depends on: `src/basic/list.h`, `src/shared/shared-forward.h`
- Imported by: `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`
