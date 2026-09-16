# Subsystem: shutdown

## src/shutdown/detach-dm.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DeviceMapper` (struct, line 21)
  - `device_mapper_free` (function, line 26) `static void device_mapper_free(DeviceMapper **head, DeviceMapper *m)`
  - `device_mapper_list_free` (function, line 36) `static void device_mapper_list_free(DeviceMapper **head)`
  - `dm_list_get` (function, line 43) `static int dm_list_get(DeviceMapper **head)`
  - `FOREACH_DEVICE` (function, line 65) `FOREACH_DEVICE(e, d)`
  - `delete_dm` (function, line 94) `static int delete_dm(DeviceMapper *m)`
  - `RET_NERRNO` (function, line 113) `return RET_NERRNO(ioctl(fd, DM_DEV_REMOVE, &(struct dm_ioctl)`
  - `dm_points_list_detach` (function, line 124) `static int dm_points_list_detach(DeviceMapper **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 134) `LIST_FOREACH(device_mapper, m, *head)`
  - `dm_detach_all` (function, line 157) `int dm_detach_all(bool *changed, bool last_try)`
  - `LIST_FIELDS` (function, line 24) `LIST_FIELDS(struct DeviceMapper, device_mapper);`
  - `assert` (function, line 28) `assert(head);`
  - `LIST_REMOVE` (function, line 30) `LIST_REMOVE(device_mapper, *head, m);`
  - `free` (function, line 32) `free(m->path);`
  - `LIST_PREPEND` (function, line 88) `LIST_PREPEND(device_mapper, *head, m);`
  - `log_debug` (function, line 138) `log_debug("Not detaching DM %s that backs the OS itself, skipping.", m->path);`
  - `log_info` (function, line 142) `log_info("Detaching DM %s (" DEVNUM_FORMAT_STR ").", m->path, DEVNUM_FORMAT_VAL(m->devnum));`
  - `log_full_errno` (function, line 146) `log_full_errno(last_try ? LOG_ERR : LOG_INFO, r, "Could not detach DM %s: %m", m->path);`
  - `_cleanup_` (function, line 159) `_cleanup_(device_mapper_list_free) LIST_HEAD(DeviceMapper, dm_list_head);`
  - `LIST_HEAD_INIT` (function, line 163) `LIST_HEAD_INIT(dm_list_head);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/include/uapi/linux/dm-ioctl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-dm.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-dm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dm_detach_all` (function, line 9) `int dm_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-dm.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-loopback.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LoopbackDevice` (struct, line 24)
  - `loopback_device_free` (function, line 29) `static void loopback_device_free(LoopbackDevice **head, LoopbackDevice *m)`
  - `loopback_device_list_free` (function, line 39) `static void loopback_device_list_free(LoopbackDevice **head)`
  - `loopback_list_get` (function, line 46) `static int loopback_list_get(LoopbackDevice **head)`
  - `FOREACH_DEVICE` (function, line 72) `FOREACH_DEVICE(e, d)`
  - `delete_loopback` (function, line 101) `static int delete_loopback(const char *device)`
  - `loopback_points_list_detach` (function, line 179) `static int loopback_points_list_detach(LoopbackDevice **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 192) `LIST_FOREACH(loopback_device, m, *head)`
  - `loopback_detach_all` (function, line 216) `int loopback_detach_all(bool *changed, bool last_try)`
  - `LIST_FIELDS` (function, line 27) `LIST_FIELDS(struct LoopbackDevice, loopback_device);`
  - `assert` (function, line 31) `assert(head);`
  - `LIST_REMOVE` (function, line 33) `LIST_REMOVE(loopback_device, *head, m);`
  - `free` (function, line 35) `free(m->path);`
  - `LIST_PREPEND` (function, line 95) `LIST_PREPEND(loopback_device, *head, lb);`
  - `log_debug_errno` (function, line 111) `log_debug_errno(errno, "Tried to open loopback device '%s', but device disappeared by now, ignoring: %m", device);`
  - `VALGRIND_MAKE_MEM_DEFINED` (function, line 138) `VALGRIND_MAKE_MEM_DEFINED(&info, sizeof(info));`
  - `log_debug` (function, line 151) `log_debug("Successfully set LO_FLAGS_AUTOCLEAR flag for loop device %s.", device);`
  - `log_info` (function, line 200) `log_info("Detaching loopback %s.", m->path);`
  - `log_full_errno` (function, line 204) `log_full_errno(last_try ? LOG_ERR : LOG_INFO, r, "Could not detach loopback %s: %m", m->path);`
  - `_cleanup_` (function, line 218) `_cleanup_(loopback_device_list_free) LIST_HEAD(LoopbackDevice, loopback_list_head);`
  - `LIST_HEAD_INIT` (function, line 222) `LIST_HEAD_INIT(loopback_list_head);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-loopback.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-loopback.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `loopback_detach_all` (function, line 9) `int loopback_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-loopback.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-md.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RaidDevice` (struct, line 23)
  - `raid_device_free` (function, line 28) `static void raid_device_free(RaidDevice **head, RaidDevice *m)`
  - `raid_device_list_free` (function, line 38) `static void raid_device_list_free(RaidDevice **head)`
  - `md_list_get` (function, line 45) `static int md_list_get(RaidDevice **head)`
  - `FOREACH_DEVICE` (function, line 72) `FOREACH_DEVICE(e, d)`
  - `delete_md` (function, line 125) `static int delete_md(RaidDevice *m)`
  - `md_points_list_detach` (function, line 150) `static int md_points_list_detach(RaidDevice **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 160) `LIST_FOREACH(raid_device, m, *head)`
  - `md_detach_all` (function, line 184) `int md_detach_all(bool *changed, bool last_try)`
  - `LIST_FIELDS` (function, line 26) `LIST_FIELDS(struct RaidDevice, raid_device);`
  - `assert` (function, line 30) `assert(head);`
  - `LIST_REMOVE` (function, line 32) `LIST_REMOVE(raid_device, *head, m);`
  - `free` (function, line 34) `free(m->path);`
  - `log_device_warning_errno` (function, line 81) `log_device_warning_errno(d, r, "Failed to get name of enumerated device, ignoring: %m");`
  - `log_device_debug` (function, line 103) `log_device_debug(d, "Skipping MD device '%s' because it is a container MD device.", dn);`
  - `LIST_PREPEND` (function, line 119) `LIST_PREPEND(raid_device, *head, m);`
  - `log_debug_errno` (function, line 136) `log_debug_errno(errno, "Tried to open MD device '%s', but device disappeared by now, ignoring: %m", m->path);`
  - `log_debug` (function, line 164) `log_debug("Not detaching MD %s that backs the OS itself, skipping.", m->path);`
  - `log_info` (function, line 168) `log_info("Stopping MD %s (" DEVNUM_FORMAT_STR ").", m->path, DEVNUM_FORMAT_VAL(m->devnum));`
  - `log_full_errno` (function, line 172) `log_full_errno(last_try ? LOG_ERR : LOG_INFO, r, "Could not stop MD %s: %m", m->path);`
  - `_cleanup_` (function, line 186) `_cleanup_(raid_device_list_free) LIST_HEAD(RaidDevice, md_list_head);`
  - `LIST_HEAD_INIT` (function, line 190) `LIST_HEAD_INIT(md_list_head);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/list.h`, `src/basic/string-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shutdown/detach-md.h`, `src/shutdown/shutdown.h`, `src/systemd/sd-device.h`

## src/shutdown/detach-md.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `md_detach_all` (function, line 9) `int md_detach_all(bool *changed, bool last_try);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`

## src/shutdown/detach-swap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `swap_device_free` (function, line 14) `static void swap_device_free(SwapDevice **head, SwapDevice *m)`
  - `swap_devices_list_free` (function, line 24) `void swap_devices_list_free(SwapDevice **head)`
  - `swap_list_get` (function, line 31) `int swap_list_get(const char *swaps, SwapDevice **head)`
  - `swap_points_list_off` (function, line 82) `static int swap_points_list_off(SwapDevice **head, bool *changed)`
  - `LIST_FOREACH` (function, line 88) `LIST_FOREACH(swap_device, m, *head)`
  - `swapoff_all` (function, line 106) `int swapoff_all(bool *changed)`
  - `assert` (function, line 16) `assert(head);`
  - `LIST_REMOVE` (function, line 18) `LIST_REMOVE(swap_device, *head, m);`
  - `free` (function, line 20) `free(m->path);`
  - `LIST_PREPEND` (function, line 76) `LIST_PREPEND(swap_device, *head, TAKE_PTR(swap));`
  - `log_info` (function, line 90) `log_info("Deactivating swap %s.", m->path);`
  - `log_warning_errno` (function, line 95) `log_warning_errno(r, "Could not deactivate swap %s: %m", m->path);`
  - `_cleanup_` (function, line 108) `_cleanup_(swap_devices_list_free) LIST_HEAD(SwapDevice, swap_list_head);`
  - `LIST_HEAD_INIT` (function, line 112) `LIST_HEAD_INIT(swap_list_head);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/core/swap.h`, `src/shared/libmount-util.h`, `src/shutdown/detach-swap.h`

## src/shutdown/detach-swap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SwapDevice` (struct, line 14)
  - `swapoff_all` (function, line 10) `int swapoff_all(bool *changed);`
  - `LIST_FIELDS` (function, line 16) `LIST_FIELDS(struct SwapDevice, swap_device);`
  - `swap_list_get` (function, line 18) `int swap_list_get(const char *swaps, SwapDevice **head);`
  - `swap_devices_list_free` (function, line 20) `void swap_devices_list_free(SwapDevice **head);`
- Depends on: `src/basic/list.h`, `src/shared/shared-forward.h`
- Imported by: `src/shutdown/detach-swap.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`

## src/shutdown/shutdown.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 58) `static int parse_argv(int argc, char *argv[])`
  - `switch_root_initramfs` (function, line 164) `static int switch_root_initramfs(void)`
  - `sync_making_progress` (function, line 188) `static int sync_making_progress(unsigned long long *prev_dirty)`
  - `sync_with_progress` (function, line 223) `int sync_with_progress(int fd)`
  - `bump_sysctl_printk_log_level` (function, line 274) `static void bump_sysctl_printk_log_level(int min_level)`
  - `init_watchdog` (function, line 284) `static void init_watchdog(void)`
  - `notify_supervisor` (function, line 307) `static void notify_supervisor(void)`
  - `main` (function, line 329) `int main(int argc, char *argv[])`
  - `assert` (function, line 72) `assert(argc >= 1);`
  - `log_show_color` (function, line 106) `log_show_color(true);`
  - `log_show_location` (function, line 116) `log_show_location(true);`
  - `log_show_time` (function, line 127) `log_show_time(true);`
  - `log_warning` (function, line 148) `else log_warning("Got extraneous arguments, ignoring.");`
  - `assert_not_reached` (function, line 154) `default: assert_not_reached();`
  - `sync` (function, line 167) `* * Disable sync() during switch-root, we after all sync'ed here plenty, and a dumb sync (as opposed * to the "smart" sync() we did here that looks at progress parameters) would defeat much of our * e`
  - `log_info` (function, line 247) `log_info("Syncing %s.", what);`
  - `log_set_target` (function, line 347) `log_set_target(LOG_TARGET_CONSOLE);`
  - `log_set_prohibit_ipc` (function, line 349) `log_set_prohibit_ipc(true);`
  - `log_parse_environment` (function, line 350) `log_parse_environment();`
  - `log_error` (function, line 353) `log_error("Not executed by init (PID 1). Refusing to operate.");`
  - `log_set_always_reopen_console` (function, line 356) `log_set_always_reopen_console(true);`
  - `freeze` (function, line 360) `* or an error is encountered and we freeze(), the user can still initiate a force reboot * through kernel. */ (void) reboot(RB_ENABLE_CAD);`
  - `log_open` (function, line 367) `log_open();`
  - `umask` (function, line 369) `umask(0022);`
  - `disable_coredumps` (function, line 419) `disable_coredumps();`
  - `broadcast_signal` (function, line 424) `broadcast_signal(SIGTERM, true, true, arg_timeout);`
  - `log_error_errno` (function, line 452) `else log_error_errno(r, "Unable to unmount file systems: %m");`
  - `log_debug` (function, line 530) `log_debug("Couldn't finalize remaining %s%s%s%s%s trying again.", need_umount ? " file systems," : "", need_swapoff ? " swap devices," : "", need_loop_detach ? " loop devices," : "", need_dm_detach ? `
  - `watchdog_close` (function, line 543) `watchdog_close(/* disarm= */ false);`
  - `watchdog_free_device` (function, line 544) `watchdog_free_device();`
  - `execv` (function, line 573) `execv("/shutdown", argv);`
  - `log_debug_errno` (function, line 623) `log_debug_errno(errno, "Failed to execute '" KEXEC "' binary, proceeding with reboot(RB_KEXEC): %m");`
  - `_exit` (function, line 627) `_exit(EXIT_FAILURE);`
  - `log_struct_errno` (function, line 662) `error: log_struct_errno(LOG_EMERG, r, LOG_MESSAGE("Critical error while doing system shutdown: %m"), LOG_MESSAGE_ID(SD_MESSAGE_SHUTDOWN_ERROR_STR));`
  - `SYNC_PROGRESS_ATTEMPTS` (macro, line 51) `#define SYNC_PROGRESS_ATTEMPTS`
  - `SYNC_TIMEOUT_USEC` (macro, line 53) `#define SYNC_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/getopt-defs.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/mount.h`, `src/shared/async.h`, `src/shared/binfmt-util.h`, `src/shared/cgroup-setup.h`, `src/shared/coredump-util.h`, `src/shared/exec-util.h`, `src/shared/killall.h`, `src/shared/printk-util.h`, `src/shared/reboot-util.h`, `src/shared/switch-root.h`, `src/shared/watchdog.h`, `src/shutdown/detach-dm.h`, `src/shutdown/detach-loopback.h`, `src/shutdown/detach-md.h`, `src/shutdown/detach-swap.h`, `src/shutdown/shutdown.h`, `src/shutdown/umount.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`

## src/shutdown/shutdown.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sync_with_progress` (function, line 3) `int sync_with_progress(int fd);`
- Imported by: `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`

## src/shutdown/test-umount.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_mount_points_list_one` (function, line 10) `static void test_mount_points_list_one(const char *fname)`
  - `TEST` (function, line 33) `TEST(mount_points_list)`
  - `test_swap_list_one` (function, line 40) `static void test_swap_list_one(const char *fname)`
  - `TEST` (function, line 62) `TEST(swap_list)`
  - `_cleanup_` (function, line 12) `_cleanup_(mount_points_list_free) LIST_HEAD(MountPoint, mp_list_head);`
  - `log_info` (function, line 14) `log_info("/* %s(\"%s\") */", __func__, fname ?: "/proc/self/mountinfo");`
  - `assert_se` (function, line 19) `assert_se(get_testdata_dir(fname, &testdata_fname) >= 0);`
  - `ASSERT_NOT_NULL` (function, line 20) `ASSERT_NOT_NULL((f = fopen(testdata_fname, "re")));`
  - `LIST_HEAD_INIT` (function, line 22) `LIST_HEAD_INIT(mp_list_head);`
  - `LIST_FOREACH` (function, line 25) `LIST_FOREACH(mount_point, m, mp_list_head) log_debug("path=%s o=%s f=0x%lx try-ro=%s", m->path, strempty(m->remount_options), m->remount_flags, yes_no(m->try_remount_ro));`
  - `DEFINE_TEST_MAIN` (function, line 67) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/shared/tests.h`, `src/shutdown/detach-swap.h`, `src/shutdown/umount.h`

## src/shutdown/umount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mount_point_free` (function, line 34) `static void mount_point_free(MountPoint **head, MountPoint *m)`
  - `mount_points_list_free` (function, line 45) `void mount_points_list_free(MountPoint **head)`
  - `mount_points_list_get` (function, line 52) `int mount_points_list_get(FILE *f, MountPoint **head)`
  - `nonunmountable_path` (function, line 177) `static bool nonunmountable_path(const char *path)`
  - `log_umount_blockers` (function, line 184) `static void log_umount_blockers(const char *mnt)`
  - `FOREACH_DIRENT_ALL` (function, line 192) `FOREACH_DIRENT_ALL(de, dir, break)`
  - `FOREACH_DIRENT` (function, line 213) `FOREACH_DIRENT(fd_de, fd_dir, break)`
  - `remount_with_timeout` (function, line 250) `static int remount_with_timeout(MountPoint *m, bool last_try)`
  - `umount_with_timeout` (function, line 312) `static int umount_with_timeout(MountPoint *m, bool last_try)`
  - `mount_points_list_umount` (function, line 384) `static int mount_points_list_umount(MountPoint **head, bool *changed, bool last_try)`
  - `LIST_FOREACH` (function, line 390) `LIST_FOREACH(mount_point, m, *head)`
  - `umount_all_once` (function, line 481) `static int umount_all_once(bool *changed, bool last_try)`
  - `umount_all` (function, line 495) `int umount_all(bool *changed, bool last_try)`
  - `assert` (function, line 36) `assert(head);`
  - `LIST_REMOVE` (function, line 38) `LIST_REMOVE(mount_point, *head, m);`
  - `free` (function, line 40) `free(m->path);`
  - `mount_option_mangle` (function, line 87) `* * Even if there are duplicates later in mount_option_mangle() they shouldn't hurt anyways as * they override each other. */ if (!strextend_with_separator(&options, ",", sym_mnt_fs_get_vfs_options(fs`
  - `log_warning_errno` (function, line 127) `log_warning_errno(r, "mnt_fs_get_propagation() failed for %s, ignoring: %m", path);`
  - `TAKE_PTR` (function, line 169) `TAKE_PTR(remount_options);`
  - `LIST_PREPEND` (function, line 171) `LIST_PREPEND(mount_point, *head, TAKE_PTR(m));`
  - `PATH_IN_SET` (function, line 180) `return PATH_IN_SET(path, "/", "/usr") || path_startswith(path, "/run/initramfs");`
  - `log_info` (function, line 272) `log_info("Remounting '%s' read-only with options '%s'.", m->path, strempty(m->remount_options));`
  - `report_errno_and_exit` (function, line 282) `report_errno_and_exit(pfd[1], r);`
  - `SYNTHETIC_ERRNO` (function, line 303) `SYNTHETIC_ERRNO(EPROTO), "Remounting '%s' failed abnormally, child process " PID_FMT " aborted or exited non-zero.", m->path, pidref.pid);`
  - `pidref_done` (function, line 306) `pidref_done(&pidref);`
  - `log_full_errno` (function, line 346) `log_full_errno(last_try ? LOG_ERR : LOG_INFO, r, "Failed to unmount %s: %m", m->path);`
  - `xsprintf` (function, line 450) `xsprintf(newpath, "/run/shutdown/mounts/%016" PRIx64, random_u64());`
  - `_cleanup_` (function, line 483) `_cleanup_(mount_points_list_free) LIST_HEAD(MountPoint, mp_list_head);`
  - `LIST_HEAD_INIT` (function, line 487) `LIST_HEAD_INIT(mp_list_head);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/virt.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/shared/fstab-util.h`, `src/shared/libmount-util.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shutdown/umount.h`

## src/shutdown/umount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MountPoint` (struct, line 14)
  - `umount_all` (function, line 10) `int umount_all(bool *changed, bool last_try);`
  - `LIST_FIELDS` (function, line 21) `LIST_FIELDS(struct MountPoint, mount_point);`
  - `mount_points_list_get` (function, line 23) `int mount_points_list_get(FILE *f, MountPoint **head);`
  - `mount_points_list_free` (function, line 25) `void mount_points_list_free(MountPoint **head);`
- Depends on: `src/basic/list.h`, `src/shared/shared-forward.h`
- Imported by: `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`
