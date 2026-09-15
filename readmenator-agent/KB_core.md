# Subsystem: core

## src/core/all-units.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/core/automount.h`, `src/core/device.h`, `src/core/mount.h`, `src/core/path.h`, `src/core/scope.h`, `src/core/service.h`, `src/core/slice.h`, `src/core/socket.h`, `src/core/swap.h`, `src/core/target.h`, `src/core/timer.h`, `src/core/unit.h`
- Imported by: `src/analyze/analyze-verify-util.c`, `src/core/load-fragment.c`, `src/core/manager.c`, `src/core/unit.c`, `src/test/test-load-fragment.c`, `src/test/test-path.c`, `src/test/test-sched-prio.c`, `src/test/test-unit-name.c`

## src/core/apparmor-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_apparmor_setup` (function, line 17) `int mac_apparmor_setup(void)`
  - `FOREACH_STRING` (function, line 31) `FOREACH_STRING(current_file, "/proc/self/attr/apparmor/current", "/proc/self/attr/current")`
  - `log_debug` (function, line 26) `log_debug("Skipping AppArmor initialization: not supported by the kernel, disabled, or libapparmor not installed.");`
  - `log_warning` (function, line 40) `log_warning("Failed to get the current AppArmor profile of our own process, ignoring.");`
  - `log_warning_errno` (function, line 50) `log_warning_errno(errno, "Failed to get the AppArmor feature set from the kernel, ignoring: %m");`
  - `log_debug_errno` (function, line 56) `log_debug_errno(errno, "Failed to get the path of the early AppArmor policy cache directory, ignoring: %m");`
  - `log_info` (function, line 79) `log_info("Successfully loaded all binary profiles from AppArmor early policy cache (%s).", cache_dir_path);`
  - `log_error_errno` (function, line 89) `else log_error_errno(errno, "Failed to change to AppArmor profile 'systemd': %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/apparmor-setup.h`, `src/shared/apparmor-util.h`

## src/core/apparmor-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_apparmor_setup` (function, line 3) `int mac_apparmor_setup(void);`
- Imported by: `src/core/apparmor-setup.c`, `src/core/main.c`

## src/core/audit-fd.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_core_audit_fd` (function, line 9) `int get_core_audit_fd(void)`
  - `close_core_audit_fd` (function, line 22) `void close_core_audit_fd(void)`
  - `close_audit_fd` (function, line 24) `close_audit_fd(audit_fd);`
- Depends on: `src/basic/capability-util.h`, `src/core/audit-fd.h`, `src/shared/libaudit-util.h`

## src/core/audit-fd.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `get_core_audit_fd` (function, line 5) `int get_core_audit_fd(void);`
  - `close_core_audit_fd` (function, line 7) `void close_core_audit_fd(void);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/audit-fd.c`, `src/core/manager.c`, `src/core/selinux-access.c`

## src/core/automount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `automount_init` (function, line 51) `static void automount_init(Unit *u)`
  - `unmount_autofs` (function, line 61) `static void unmount_autofs(Automount *a)`
  - `automount_done` (function, line 86) `static void automount_done(Unit *u)`
  - `automount_add_trigger_dependencies` (function, line 100) `static int automount_add_trigger_dependencies(Automount *a)`
  - `automount_add_mount_dependencies` (function, line 113) `static int automount_add_mount_dependencies(Automount *a)`
  - `automount_add_default_dependencies` (function, line 126) `static int automount_add_default_dependencies(Automount *a)`
  - `automount_verify` (function, line 152) `static int automount_verify(Automount *a)`
  - `automount_set_where` (function, line 189) `static int automount_set_where(Automount *a)`
  - `automount_add_extras` (function, line 205) `static int automount_add_extras(Automount *a)`
  - `automount_load` (function, line 223) `static int automount_load(Unit *u)`
  - `automount_set_state` (function, line 244) `static void automount_set_state(Automount *a, AutomountState state)`
  - `automount_coldplug` (function, line 267) `static int automount_coldplug(Unit *u)`
  - `automount_dump` (function, line 305) `static void automount_dump(Unit *u, FILE *f, const char *prefix)`
  - `automount_enter_dead` (function, line 323) `static void automount_enter_dead(Automount *a, AutomountResult f)`
  - `open_dev_autofs` (function, line 333) `static int open_dev_autofs(Manager *m)`
  - `open_ioctl_fd` (function, line 360) `static int open_ioctl_fd(int dev_autofs_fd, const char *where, dev_t devid)`
  - `autofs_protocol` (function, line 386) `static int autofs_protocol(int dev_autofs_fd, int ioctl_fd)`
  - `autofs_set_timeout` (function, line 413) `static int autofs_set_timeout(int dev_autofs_fd, int ioctl_fd, usec_t usec)`
  - `autofs_send_ready` (function, line 431) `static int autofs_send_ready(int dev_autofs_fd, int ioctl_fd, uint32_t token, int status)`
  - `automount_send_ready` (function, line 449) `static int automount_send_ready(Automount *a, Set *tokens, int status)`
  - `automount_trigger_notify` (function, line 484) `static void automount_trigger_notify(Unit *u, Unit *other)`
  - `automount_enter_waiting` (function, line 543) `static void automount_enter_waiting(Automount *a)`
  - `asynchronous_expire` (function, line 647) `static int asynchronous_expire(int dev_autofs_fd, int ioctl_fd)`
  - `automount_dispatch_expire` (function, line 683) `static int automount_dispatch_expire(sd_event_source *source, usec_t usec, void *userdata)`
  - `automount_start_expire` (function, line 701) `static int automount_start_expire(Automount *a)`
  - `automount_stop_expire` (function, line 733) `static void automount_stop_expire(Automount *a)`
  - `automount_enter_running` (function, line 739) `static void automount_enter_running(Automount *a)`
  - `automount_start` (function, line 797) `static int automount_start(Unit *u)`
  - `automount_stop` (function, line 815) `static int automount_stop(Unit *u)`
  - `automount_serialize` (function, line 824) `static int automount_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `automount_deserialize_item` (function, line 848) `static int automount_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `automount_active_state` (function, line 908) `static UnitActiveState automount_active_state(Unit *u)`
  - `automount_sub_state_to_string` (function, line 914) `static const char *automount_sub_state_to_string(Unit *u)`
  - `automount_may_gc` (function, line 920) `static bool automount_may_gc(Unit *u)`
  - `automount_dispatch_io` (function, line 932) `static int automount_dispatch_io(sd_event_source *s, int fd, uint32_t events, void *userdata)`
  - `automount_shutdown` (function, line 1014) `static void automount_shutdown(Manager *m)`
  - `automount_reset_failed` (function, line 1020) `static void automount_reset_failed(Unit *u)`
  - `automount_supported` (function, line 1029) `static bool automount_supported(void)`
  - `automount_test_startable` (function, line 1041) `static int automount_test_startable(Unit *u)`
  - `assert` (function, line 54) `assert(u->load_state == UNIT_STUB);`
  - `unit_add_two_dependencies` (function, line 110) `return unit_add_two_dependencies(UNIT(a), UNIT_BEFORE, UNIT_TRIGGERS, x, true, UNIT_DEPENDENCY_IMPLICIT);`
  - `unit_add_mounts_for` (function, line 123) `return unit_add_mounts_for(UNIT(a), parent, UNIT_DEPENDENCY_IMPLICIT, UNIT_MOUNT_REQUIRES);`
  - `FOREACH_ELEMENT` (function, line 178) `FOREACH_ELEMENT(reserved_option, reserved_options) if (fstab_test_option(a->extra_options, *reserved_option)) return log_unit_error_errno( UNIT(a), SYNTHETIC_ERRNO(ENOEXEC), "ExtraOptions= setting may`
  - `path_simplify` (function, line 201) `path_simplify(a->where);`
  - `unit_notify` (function, line 264) `unit_notify(UNIT(a), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `fprintf` (function, line 308) `fprintf(f, "%sAutomount State: %s\n" "%sResult: %s\n" "%sWhere: %s\n" "%sExtraOptions: %s\n" "%sDirectoryMode: %04o\n" "%sTimeoutIdleUSec: %s\n", prefix, automount_state_to_string(a->state), prefix, a`
  - `unit_log_result` (function, line 329) `unit_log_result(UNIT(a), a->result == AUTOMOUNT_SUCCESS, automount_result_to_string(a->result));`
  - `init_autofs_dev_ioctl` (function, line 348) `init_autofs_dev_ioctl(&param);`
  - `log_error_errno` (function, line 353) `return log_error_errno(r, "Failed to issue AUTOFS_DEV_IOCTL_VERSION ioctl: %m");`
  - `log_debug` (function, line 355) `log_debug("Autofs kernel version %u.%u", param.ver_major, param.ver_minor);`
  - `strcpy` (function, line 375) `strcpy(param->path, where);`
  - `RET_NERRNO` (function, line 428) `return RET_NERRNO(ioctl(dev_autofs_fd, AUTOFS_DEV_IOCTL_TIMEOUT, &param));`
  - `log_unit_debug` (function, line 467) `else log_unit_debug(UNIT(a), "Sending success.");`
  - `set_clear` (function, line 556) `set_clear(a->tokens);`
  - `unit_warn_if_dir_nonempty` (function, line 564) `unit_warn_if_dir_nonempty(UNIT(a), a->where);`
  - `log_unit_warning_errno` (function, line 572) `log_unit_warning_errno(UNIT(a), errno, "Failed to allocate autofs pipe: %m");`
  - `log_oom` (function, line 588) `log_oom();`
  - `xsprintf` (function, line 591) `xsprintf(name, "systemd-"PID_FMT, getpid_cached());`
  - `_exit` (function, line 680) `_exit(EXIT_SUCCESS);`
  - `sd_event_source_set_enabled` (function, line 717) `return sd_event_source_set_enabled(a->expire_event_source, SD_EVENT_ONESHOT);`
  - `UNIT` (function, line 722) `UNIT(a)->manager->event, &a->expire_event_source, CLOCK_MONOTONIC, timeout, 0, automount_dispatch_expire, a);`
  - `log_unit_error` (function, line 750) `log_unit_error(UNIT(a), "Suppressing automount event since unit is no longer loaded.");`
  - `log_unit_info` (function, line 774) `log_unit_info(UNIT(a), "Automount point already active?");`
  - `log_unit_warning` (function, line 787) `log_unit_warning(UNIT(a), "Failed to queue mount startup job: %s", bus_error_message(&error, r));`
  - `SET_FOREACH` (function, line 836) `SET_FOREACH(p, a->tokens) (void) serialize_item_format(f, "token", "%u", PTR_TO_UINT(p));`
  - `safe_close` (function, line 901) `safe_close(a->pipe_fd);`
  - `automount_state_to_string` (function, line 917) `return automount_state_to_string(AUTOMOUNT(u)->state);`
  - `UNIT_VTABLE` (function, line 929) `return UNIT_VTABLE(t)->may_gc(t);`
  - `log_unit_error_errno` (function, line 955) `log_unit_error_errno(UNIT(a), r, "Invalid read from pipe: %m");`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1066) `DEFINE_STRING_TABLE_LOOKUP(automount_result, AutomountResult);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/io-util.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/core/automount.h`, `src/core/dbus-automount.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/mount.h`, `src/core/unit.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/auto_dev-ioctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/fstab-util.h`, `src/shared/label-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/automount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Automount` (struct, line 17)
  - `AutomountResult` (enum, line 7)
  - `meta` (type_alias, line 16) `typedef struct Automount { Unit meta;`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 40) `DECLARE_STRING_TABLE_LOOKUP(automount_result, AutomountResult);`
  - `DEFINE_CAST` (function, line 42) `DEFINE_CAST(AUTOMOUNT, Automount);`
  - `automount_vtable` (variable, line 38) `extern const UnitVTable automount_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/automount.c`, `src/core/dbus-automount.c`, `src/test/test-tables.c`

## src/core/bpf-bind-iface.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bind_iface_bpf_free` (function, line 18) `static struct bind_iface_bpf *bind_iface_bpf_free(struct bind_iface_bpf *obj)`
  - `bpf_bind_network_interface_supported` (function, line 25) `int bpf_bind_network_interface_supported(void)`
  - `bind_network_interface_install_impl` (function, line 51) `static int bind_network_interface_install_impl(Unit *u, CGroupRuntime *crt)`
  - `bpf_bind_network_interface_install` (function, line 113) `int bpf_bind_network_interface_install(Unit *u)`
  - `bpf_bind_network_interface_serialize` (function, line 128) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_bind_network_interface_supported` (function, line 142) `int bpf_bind_network_interface_supported(void)`
  - `bpf_bind_network_interface_install` (function, line 145) `int bpf_bind_network_interface_install(Unit *u)`
  - `bpf_bind_network_interface_serialize` (function, line 150) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bind_iface_bpf__destroy` (function, line 20) `bind_iface_bpf__destroy(obj);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 23) `DEFINE_TRIVIAL_CLEANUP_FUNC(struct bind_iface_bpf *, bind_iface_bpf_free);`
  - `log_debug_errno` (function, line 39) `log_debug_errno(errno, "bind-interface: Failed to open BPF object: %m");`
  - `assert` (function, line 59) `assert(u);`
  - `log_unit_warning_errno` (function, line 74) `log_unit_warning_errno(u, ifindex, "bind-interface: Couldn't find index of network interface '%s', ignoring: %m", cc->bind_network_interface);`
  - `log_unit_debug` (function, line 79) `log_unit_debug(u, "bind-interface: Found index %d for network interface '%s'", ifindex, cc->bind_network_interface);`
  - `bpf_serialize_link` (function, line 137) `return bpf_serialize_link(f, fds, "bind-iface-bpf-fd", crt->bpf_bind_network_interface_link);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/core/bpf-bind-iface.h`, `src/core/bpf/bind-iface/bind-iface-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/systemd/sd-netlink.h`

## src/core/bpf-bind-iface.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_bind_network_interface_supported` (function, line 5) `int bpf_bind_network_interface_supported(void);`
  - `bpf_bind_network_interface_install` (function, line 7) `int bpf_bind_network_interface_install(Unit *u);`
  - `bpf_bind_network_interface_serialize` (function, line 8) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/cgroup.c`

## src/core/bpf-devices.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bpf_prog_allow_list_device` (function, line 27) `static int bpf_prog_allow_list_device(
                BPFProgram *prog,
                char typ...`
  - `bpf_prog_allow_list_major` (function, line 67) `static int bpf_prog_allow_list_major(
                BPFProgram *prog,
                char type...`
  - `bpf_prog_allow_list_class` (function, line 105) `static int bpf_prog_allow_list_class(
                BPFProgram *prog,
                char type...`
  - `bpf_devices_cgroup_init` (function, line 141) `int bpf_devices_cgroup_init(
                BPFProgram **ret,
                CGroupDevicePolicy...`
  - `bpf_devices_apply_policy` (function, line 190) `int bpf_devices_apply_policy(
                BPFProgram **prog,
                CGroupDevicePoli...`
  - `allow_list_device_pattern` (function, line 256) `static int allow_list_device_pattern(
                BPFProgram *prog,
                const cha...`
  - `bpf_devices_allow_list_device` (function, line 277) `int bpf_devices_allow_list_device(
                BPFProgram *prog,
                const char *...`
  - `bpf_devices_allow_list_major` (function, line 320) `int bpf_devices_allow_list_major(
                BPFProgram *prog,
                const char *p...`
  - `bpf_devices_allow_list_static` (function, line 408) `int bpf_devices_allow_list_static(
                BPFProgram *prog,
                const char *...`
  - `NULSTR_FOREACH_PAIR` (function, line 425) `NULSTR_FOREACH_PAIR(node, acc, auto_devices)`
  - `assert` (function, line 36) `assert(prog);`
  - `log_trace` (function, line 38) `log_trace("%s: %c %u:%u %s", __func__, type, major, minor, cgroup_device_permissions_to_string(p));`
  - `bpf_program_free` (function, line 251) `bpf_program_free(*prog_installed);`
  - `log_debug_errno` (function, line 304) `log_debug_errno(errno, "Device '%s' does not exist, skipping.", node);`
  - `log_warning_errno` (function, line 307) `return log_warning_errno(errno, "Couldn't stat device %s: %m", node);`
  - `PASS_JUMP_OFF` (macro, line 20) `#define PASS_JUMP_OFF`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/core/bpf-devices.h`, `src/core/cgroup.h`, `src/include/uapi/linux/bpf.h`, `src/shared/bpf-program.h`

## src/core/bpf-devices.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_devices_cgroup_init` (function, line 5) `int bpf_devices_cgroup_init(BPFProgram **ret, CGroupDevicePolicy policy, bool allow_list);`
  - `bpf_devices_apply_policy` (function, line 7) `int bpf_devices_apply_policy( BPFProgram **prog, CGroupDevicePolicy policy, bool allow_list, const char *cgroup_path, BPFProgram **prog_installed);`
  - `bpf_devices_allow_list_device` (function, line 13) `int bpf_devices_allow_list_device(BPFProgram *prog, const char *path, const char *node, CGroupDevicePermissions p);`
  - `bpf_devices_allow_list_major` (function, line 15) `int bpf_devices_allow_list_major(BPFProgram *prog, const char *path, const char *name, char type, CGroupDevicePermissions p);`
  - `bpf_devices_allow_list_static` (function, line 16) `int bpf_devices_allow_list_static(BPFProgram *prog, const char *path);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/test/test-bpf-devices.c`

## src/core/bpf-firewall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_lookup_instructions` (function, line 37) `static int add_lookup_instructions(
                BPFProgram *p,
                int map_fd,
  ...`
  - `add_instructions_for_ip_any` (function, line 125) `static int add_instructions_for_ip_any(
                BPFProgram *p,
                int verdict)`
  - `bpf_firewall_compile_bpf` (function, line 143) `static int bpf_firewall_compile_bpf(
                Unit *u,
                const char *prog_na...`
  - `bpf_firewall_count_access_items` (function, line 343) `static int bpf_firewall_count_access_items(Set *prefixes, size_t *n_ipv4, size_t *n_ipv6)`
  - `SET_FOREACH` (function, line 349) `SET_FOREACH(a, prefixes)
                switch (a->family)`
  - `bpf_firewall_add_access_items` (function, line 367) `static int bpf_firewall_add_access_items(
                Set *prefixes,
                int ipv4...`
  - `SET_FOREACH` (function, line 381) `SET_FOREACH(a, prefixes)
                switch (a->family)`
  - `bpf_firewall_prepare_access_maps` (function, line 411) `static int bpf_firewall_prepare_access_maps(
                Unit *u,
                int verdict...`
  - `bpf_firewall_prepare_accounting_maps` (function, line 501) `static int bpf_firewall_prepare_accounting_maps(Unit *u, bool enabled, CGroupRuntime *crt)`
  - `bpf_firewall_compile` (function, line 536) `int bpf_firewall_compile(Unit *u)`
  - `load_bpf_progs_from_fs_to_set` (function, line 604) `static int load_bpf_progs_from_fs_to_set(Unit *u, char **filter_paths, Set **set)`
  - `STRV_FOREACH` (function, line 607) `STRV_FOREACH(bpf_fs_path, filter_paths)`
  - `bpf_firewall_load_custom` (function, line 627) `int bpf_firewall_load_custom(Unit *u)`
  - `attach_custom_bpf_progs` (function, line 658) `static int attach_custom_bpf_progs(Unit *u, const char *path, int attach_type, Set **set, Set **s...`
  - `SET_FOREACH_MOVE` (function, line 669) `SET_FOREACH_MOVE(prog, *set_installed, *set)`
  - `bpf_firewall_install` (function, line 677) `int bpf_firewall_install(Unit *u)`
  - `bpf_firewall_read_accounting` (function, line 743) `int bpf_firewall_read_accounting(int map_fd, uint64_t *ret_bytes, uint64_t *ret_packets)`
  - `bpf_firewall_reset_accounting` (function, line 770) `int bpf_firewall_reset_accounting(int map_fd)`
  - `emit_bpf_firewall_warning` (function, line 786) `void emit_bpf_firewall_warning(Unit *u)`
  - `bpf_firewall_close` (function, line 809) `void bpf_firewall_close(CGroupRuntime *crt)`
  - `assert` (function, line 46) `assert(p);`
  - `offsetof` (function, line 55) `offsetof(struct iphdr, saddr) : offsetof(struct iphdr, daddr);`
  - `memcpy` (function, line 387) `memcpy(key_ipv4->data, &a->address, sizeof(uint32_t));`
  - `zero` (function, line 530) `zero(crt->ip_accounting_extra);`
  - `set_clear` (function, line 606) `set_clear(*set);`
  - `bpf_map_update_element` (function, line 784) `return bpf_map_update_element(map_fd, &key, &value);`
  - `log_unit_full_errno` (function, line 801) `log_unit_full_errno(u, quiet ? LOG_DEBUG : LOG_WARNING, r, "unit configures an IP firewall, but %s.\n" "(This warning is only shown for the first unit using IP firewalling.)", getuid() != 0 ? "not run`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/memory-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/bpf-firewall.h`, `src/core/manager.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/include/override/net/if.h`, `src/include/uapi/linux/bpf.h`, `src/include/uapi/linux/if_ether.h`, `src/include/uapi/linux/ip.h`, `src/shared/bpf-program.h`, `src/shared/in-addr-prefix-util.h`

## src/core/bpf-firewall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_firewall_compile` (function, line 5) `int bpf_firewall_compile(Unit *u);`
  - `bpf_firewall_install` (function, line 7) `int bpf_firewall_install(Unit *u);`
  - `bpf_firewall_load_custom` (function, line 8) `int bpf_firewall_load_custom(Unit *u);`
  - `bpf_firewall_read_accounting` (function, line 9) `int bpf_firewall_read_accounting(int map_fd, uint64_t *ret_bytes, uint64_t *ret_packets);`
  - `bpf_firewall_reset_accounting` (function, line 11) `int bpf_firewall_reset_accounting(int map_fd);`
  - `emit_bpf_firewall_warning` (function, line 12) `void emit_bpf_firewall_warning(Unit *u);`
  - `bpf_firewall_close` (function, line 14) `void bpf_firewall_close(CGroupRuntime *crt);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-firewall.c`, `src/core/cgroup.c`, `src/test/test-bpf-firewall.c`

## src/core/bpf-foreign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BPFForeignKey` (struct, line 17)
  - `prog_id` (type_alias, line 16) `typedef struct BPFForeignKey { uint32_t prog_id;`
  - `bpf_foreign_key_new` (function, line 21) `static int bpf_foreign_key_new(uint32_t prog_id,
                enum bpf_attach_type attach_type...`
  - `bpf_foreign_key_compare_func` (function, line 42) `static int bpf_foreign_key_compare_func(const BPFForeignKey *a, const BPFForeignKey *b)`
  - `bpf_foreign_key_hash_func` (function, line 50) `static void bpf_foreign_key_hash_func(const BPFForeignKey *p, struct siphash *h)`
  - `attach_programs` (function, line 59) `static int attach_programs(Unit *u, const char *path, Hashmap* foreign_by_key, uint32_t attach_fl...`
  - `HASHMAP_FOREACH_KEY` (function, line 66) `HASHMAP_FOREACH_KEY(prog, key, foreign_by_key)`
  - `bpf_foreign_prepare` (function, line 81) `static int bpf_foreign_prepare(
                Unit *u,
                enum bpf_attach_type att...`
  - `bpf_foreign_install` (function, line 137) `int bpf_foreign_install(Unit *u)`
  - `assert` (function, line 26) `assert(ret);`
  - `CMP` (function, line 47) `return CMP(a->attach_type, b->attach_type);`
  - `siphash24_compress_typesafe` (function, line 52) `siphash24_compress_typesafe(p->prog_id, h);`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 55) `DEFINE_PRIVATE_HASH_OPS_FULL(bpf_foreign_by_key_hash_ops, BPFForeignKey, bpf_foreign_key_hash_func, bpf_foreign_key_compare_func, free, BPFProgram, bpf_program_free);`
  - `log_unit_warning_errno` (function, line 96) `log_unit_warning_errno(u, r, "bpf-foreign: foreign program %s does not exist, skipping.", bpffs_path);`
  - `TAKE_PTR` (function, line 131) `TAKE_PTR(key);`
  - `LIST_FOREACH` (function, line 157) `LIST_FOREACH(programs, p, cc->bpf_foreign_programs) RET_GATHER(ret, bpf_foreign_prepare(u, p->attach_type, p->bpffs_path));`
  - `RET_GATHER` (function, line 160) `return RET_GATHER(ret, attach_programs(u, cgroup_path, crt->bpf_foreign_by_key, BPF_F_ALLOW_MULTI));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/siphash24.h`, `src/basic/stat-util.h`, `src/core/bpf-foreign.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/include/uapi/linux/bpf.h`, `src/shared/bpf-program.h`

## src/core/bpf-foreign.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_foreign_install` (function, line 11) `int bpf_foreign_install(Unit *u);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-foreign.c`, `src/core/cgroup.c`

## src/core/bpf-restrict-fs.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `restrict_fs_bpf_free` (function, line 23) `static struct restrict_fs_bpf *restrict_fs_bpf_free(struct restrict_fs_bpf *obj)`
  - `bpf_can_link_lsm_program` (function, line 32) `static bool bpf_can_link_lsm_program(struct bpf_program *prog)`
  - `prepare_restrict_fs_bpf` (function, line 45) `static int prepare_restrict_fs_bpf(struct restrict_fs_bpf **ret_obj)`
  - `bpf_restrict_fs_supported` (function, line 83) `bool bpf_restrict_fs_supported(bool initialize)`
  - `bpf_restrict_fs_setup` (function, line 122) `int bpf_restrict_fs_setup(Manager *m)`
  - `bpf_restrict_fs_update` (function, line 147) `int bpf_restrict_fs_update(const Set *filesystems, uint64_t cgroup_id, int outer_map_fd, bool all...`
  - `SET_FOREACH` (function, line 175) `SET_FOREACH(fs, filesystems)`
  - `bpf_restrict_fs_cleanup` (function, line 202) `int bpf_restrict_fs_cleanup(Unit *u)`
  - `bpf_restrict_fs_map_fd` (function, line 232) `int bpf_restrict_fs_map_fd(Unit *unit)`
  - `bpf_restrict_fs_destroy` (function, line 242) `void bpf_restrict_fs_destroy(struct restrict_fs_bpf *prog)`
  - `bpf_restrict_fs_supported` (function, line 247) `bool bpf_restrict_fs_supported(bool initialize)`
  - `bpf_restrict_fs_setup` (function, line 250) `int bpf_restrict_fs_setup(Manager *m)`
  - `bpf_restrict_fs_update` (function, line 254) `int bpf_restrict_fs_update(const Set *filesystems, uint64_t cgroup_id, int outer_map_fd, const bo...`
  - `bpf_restrict_fs_cleanup` (function, line 258) `int bpf_restrict_fs_cleanup(Unit *u)`
  - `bpf_restrict_fs_map_fd` (function, line 262) `int bpf_restrict_fs_map_fd(Unit *unit)`
  - `bpf_restrict_fs_destroy` (function, line 266) `void bpf_restrict_fs_destroy(struct restrict_fs_bpf *prog)`
  - `bpf_restrict_fs_parse_filesystem` (function, line 271) `int bpf_restrict_fs_parse_filesystem(
                const char *name,
                Set **fil...`
  - `NULSTR_FOREACH` (function, line 293) `NULSTR_FOREACH(i, set->value)`
  - `restrict_fs_bpf__destroy` (function, line 26) `restrict_fs_bpf__destroy(obj);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 30) `DEFINE_TRIVIAL_CLEANUP_FUNC(struct restrict_fs_bpf *, restrict_fs_bpf_free);`
  - `assert` (function, line 35) `assert(prog);`
  - `log_debug_errno` (function, line 99) `log_debug_errno(r, "bpf-restrict-fs: securityfs not mounted, BPF LSM support not available.");`
  - `log_warning_errno` (function, line 103) `log_warning_errno(r, "bpf-restrict-fs: Can't determine whether the BPF LSM module is used: %m");`
  - `log_info` (function, line 107) `log_info("bpf-restrict-fs: BPF LSM hook not enabled in the kernel, BPF LSM not supported.");`
  - `log_warning` (function, line 179) `log_warning("bpf-restrict-fs: Invalid filesystem name '%s', ignoring.", fs);`
  - `log_debug` (function, line 182) `log_debug("bpf-restrict-fs: Restricting filesystem access to '%s'", fs);`
  - `sym_bpf_map__fd` (function, line 239) `return sym_bpf_map__fd(unit->manager->restrict_fs->maps.cgroup_hash);`
  - `log_syntax` (function, line 289) `log_syntax(unit, flags & FILESYSTEM_PARSE_LOG ? LOG_WARNING : LOG_DEBUG, filename, line, 0, "bpf-restrict-fs: Unknown filesystem group, ignoring: %s", name);`
  - `free` (function, line 313) `free(set_remove(*filesystems, name));`
  - `CGROUP_HASH_SIZE_MAX` (macro, line 21) `#define CGROUP_HASH_SIZE_MAX`
- Depends on: `src/basic/fd-util.h`, `src/basic/filesystems.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/core/bpf-restrict-fs.h`, `src/core/bpf/restrict-fs/restrict-fs-skel.h`, `src/core/manager.h`, `src/core/unit.h`, `src/include/musl/stdlib.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/lsm-util.h`

## src/core/bpf-restrict-fs.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FilesystemParseFlags` (enum, line 6)
  - `bpf_restrict_fs_supported` (function, line 11) `bool bpf_restrict_fs_supported(bool initialize);`
  - `bpf_restrict_fs_setup` (function, line 13) `int bpf_restrict_fs_setup(Manager *m);`
  - `bpf_restrict_fs_update` (function, line 14) `int bpf_restrict_fs_update(const Set *filesystems, uint64_t cgroup_id, int outer_map_fd, bool allow_list);`
  - `bpf_restrict_fs_cleanup` (function, line 15) `int bpf_restrict_fs_cleanup(Unit *u);`
  - `bpf_restrict_fs_map_fd` (function, line 16) `int bpf_restrict_fs_map_fd(Unit *u);`
  - `bpf_restrict_fs_destroy` (function, line 17) `void bpf_restrict_fs_destroy(struct restrict_fs_bpf *prog);`
  - `bpf_restrict_fs_parse_filesystem` (function, line 18) `int bpf_restrict_fs_parse_filesystem(const char *name, Set **filesystems, FilesystemParseFlags flags, const char *unit, const char *filename, unsigned line);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-restrict-fs.c`, `src/core/cgroup.c`, `src/core/dbus-execute.c`, `src/core/exec-invoke.c`, `src/core/load-fragment.c`, `src/core/manager.c`, `src/core/unit.c`, `src/test/test-bpf-restrict-fs.c`

## src/core/bpf-restrict-ifaces.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `restrict_ifaces_bpf_free` (function, line 20) `static struct restrict_ifaces_bpf *restrict_ifaces_bpf_free(struct restrict_ifaces_bpf *obj)`
  - `prepare_restrict_ifaces_bpf` (function, line 27) `static int prepare_restrict_ifaces_bpf(
                Unit* u,
                bool is_allow_li...`
  - `SET_FOREACH` (function, line 58) `SET_FOREACH(iface, restrict_network_interfaces)`
  - `bpf_restrict_ifaces_supported` (function, line 80) `int bpf_restrict_ifaces_supported(void)`
  - `restrict_ifaces_install_impl` (function, line 100) `static int restrict_ifaces_install_impl(Unit *u, CGroupRuntime *crt)`
  - `bpf_restrict_ifaces_install` (function, line 146) `int bpf_restrict_ifaces_install(Unit *u)`
  - `bpf_restrict_ifaces_serialize` (function, line 161) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 178) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd)`
  - `bpf_restrict_ifaces_supported` (function, line 203) `int bpf_restrict_ifaces_supported(void)`
  - `bpf_restrict_ifaces_install` (function, line 206) `int bpf_restrict_ifaces_install(Unit *u)`
  - `bpf_restrict_ifaces_serialize` (function, line 211) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 215) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd)`
  - `restrict_ifaces_bpf__destroy` (function, line 22) `restrict_ifaces_bpf__destroy(obj);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 25) `DEFINE_TRIVIAL_CLEANUP_FUNC(struct restrict_ifaces_bpf *, restrict_ifaces_bpf_free);`
  - `assert` (function, line 38) `assert(ret_object);`
  - `log_unit_warning_errno` (function, line 65) `log_unit_warning_errno(u, ifindex, "restrict-interfaces: Couldn't find index of network interface '%s', ignoring: %m", iface);`
  - `log_debug_errno` (function, line 94) `log_debug_errno(r, "restrict-interfaces: Failed to load BPF object: %m");`
  - `fdset_close` (function, line 158) `fdset_close(crt->initial_restrict_ifaces_link_fds, /* async= */ false);`
  - `bpf_serialize_link` (function, line 175) `return bpf_serialize_link(f, fds, "restrict-ifaces-bpf-fd", crt->restrict_ifaces_egress_bpf_link);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/set.h`, `src/core/bpf-restrict-ifaces.h`, `src/core/bpf/restrict-ifaces/restrict-ifaces-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/fdset.h`, `src/systemd/sd-netlink.h`

## src/core/bpf-restrict-ifaces.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_restrict_ifaces_supported` (function, line 5) `int bpf_restrict_ifaces_supported(void);`
  - `bpf_restrict_ifaces_install` (function, line 7) `int bpf_restrict_ifaces_install(Unit *u);`
  - `bpf_restrict_ifaces_serialize` (function, line 8) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds);`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 13) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-restrict-ifaces.c`, `src/core/cgroup.c`

## src/core/bpf-socket-bind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_bind_bpf_free` (function, line 16) `static struct socket_bind_bpf *socket_bind_bpf_free(struct socket_bind_bpf *obj)`
  - `update_rules_map` (function, line 25) `static int update_rules_map(
                int map_fd,
                CGroupSocketBindItem *head)`
  - `LIST_FOREACH` (function, line 42) `LIST_FOREACH(socket_bind_items, item, head)`
  - `prepare_socket_bind_bpf` (function, line 59) `static int prepare_socket_bind_bpf(
                Unit *unit,
                CGroupSocketBindI...`
  - `bpf_socket_bind_supported` (function, line 123) `int bpf_socket_bind_supported(void)`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 139) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd)`
  - `socket_bind_install_impl` (function, line 162) `static int socket_bind_install_impl(Unit *u)`
  - `bpf_socket_bind_install` (function, line 214) `int bpf_socket_bind_install(Unit *u)`
  - `bpf_socket_bind_serialize` (function, line 229) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_socket_bind_supported` (function, line 248) `int bpf_socket_bind_supported(void)`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 251) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd)`
  - `bpf_socket_bind_install` (function, line 255) `int bpf_socket_bind_install(Unit *u)`
  - `bpf_socket_bind_serialize` (function, line 260) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `socket_bind_bpf__destroy` (function, line 19) `socket_bind_bpf__destroy(obj);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 23) `DEFINE_TRIVIAL_CLEANUP_FUNC(struct socket_bind_bpf *, socket_bind_bpf_free);`
  - `assert` (function, line 31) `assert(map_fd >= 0);`
  - `log_debug_errno` (function, line 133) `log_debug_errno(r, "bpf-socket-bind: socket bind filtering is not supported: %m");`
  - `bpf_can_link_program` (function, line 136) `return bpf_can_link_program(obj->progs.sd_bind4);`
  - `fdset_close` (function, line 226) `fdset_close(crt->initial_socket_bind_link_fds, /* async= */ false);`
  - `bpf_serialize_link` (function, line 243) `return bpf_serialize_link(f, fds, "ipv6-socket-bind-bpf-link", crt->ipv6_socket_bind_link);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/core/bpf-socket-bind.h`, `src/core/bpf/socket-bind/socket-bind-api.bpf.h`, `src/core/bpf/socket-bind/socket-bind-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/fdset.h`

## src/core/bpf-socket-bind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_socket_bind_supported` (function, line 5) `int bpf_socket_bind_supported(void);`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 10) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd);`
  - `bpf_socket_bind_install` (function, line 11) `int bpf_socket_bind_install(Unit *u);`
  - `bpf_socket_bind_serialize` (function, line 13) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/test/test-socket-bind.c`

## src/core/cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cgroup_tasks_max_resolve` (function, line 68) `uint64_t cgroup_tasks_max_resolve(const CGroupTasksMax *tasks_max)`
  - `manager_owns_host_root_cgroup` (function, line 75) `bool manager_owns_host_root_cgroup(Manager *m)`
  - `unit_has_host_root_cgroup` (function, line 92) `bool unit_has_host_root_cgroup(const Unit *u)`
  - `unit_has_startup_cgroup_constraints` (function, line 105) `bool unit_has_startup_cgroup_constraints(Unit *u)`
  - `set_attribute_and_warn` (function, line 127) `static int set_attribute_and_warn(Unit *u, const char *attribute, const char *value)`
  - `cgroup_context_init` (function, line 146) `void cgroup_context_init(CGroupContext *c)`
  - `cgroup_context_free_device_allow` (function, line 192) `void cgroup_context_free_device_allow(CGroupContext *c, CGroupDeviceAllow *a)`
  - `cgroup_context_free_io_device_weight` (function, line 201) `void cgroup_context_free_io_device_weight(CGroupContext *c, CGroupIODeviceWeight *w)`
  - `cgroup_context_free_io_device_latency` (function, line 210) `void cgroup_context_free_io_device_latency(CGroupContext *c, CGroupIODeviceLatency *l)`
  - `cgroup_context_free_io_device_limit` (function, line 219) `void cgroup_context_free_io_device_limit(CGroupContext *c, CGroupIODeviceLimit *l)`
  - `cgroup_context_remove_bpf_foreign_program` (function, line 228) `void cgroup_context_remove_bpf_foreign_program(CGroupContext *c, CGroupBPFForeignProgram *p)`
  - `cgroup_context_remove_socket_bind` (function, line 237) `void cgroup_context_remove_socket_bind(CGroupSocketBindItem **head)`
  - `cgroup_context_done` (function, line 243) `void cgroup_context_done(CGroupContext *c)`
  - `unit_get_kernel_memory_limit` (function, line 284) `static int unit_get_kernel_memory_limit(Unit *u, const char *file, uint64_t *ret)`
  - `unit_compare_memory_limit` (function, line 294) `static int unit_compare_memory_limit(Unit *u, const char *property_name, uint64_t *ret_unit_value...`
  - `format_cgroup_memory_limit_comparison` (function, line 395) `static char *format_cgroup_memory_limit_comparison(Unit *u, const char *property_name, char *buf,...`
  - `cgroup_device_permissions_to_string` (function, line 426) `const char* cgroup_device_permissions_to_string(CGroupDevicePermissions p)`
  - `cgroup_device_permissions_from_string` (function, line 446) `CGroupDevicePermissions cgroup_device_permissions_from_string(const char *s)`
  - `cgroup_context_dump` (function, line 466) `void cgroup_context_dump(Unit *u, FILE* f, const char *prefix)`
  - `cgroup_context_dump_socket_bind_item` (function, line 653) `void cgroup_context_dump_socket_bind_item(const CGroupSocketBindItem *item, FILE *f)`
  - `cgroup_context_dump_socket_bind_items` (function, line 675) `void cgroup_context_dump_socket_bind_items(const CGroupSocketBindItem *items, FILE *f)`
  - `LIST_FOREACH` (function, line 678) `LIST_FOREACH(socket_bind_items, bi, items)`
  - `cgroup_context_add_device_allow` (function, line 688) `int cgroup_context_add_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p)`
  - `cgroup_context_add_or_update_device_allow` (function, line 718) `int cgroup_context_add_or_update_device_allow(CGroupContext *c, const char *dev, CGroupDevicePerm...`
  - `LIST_FOREACH` (function, line 726) `LIST_FOREACH(device_allow, b, c->device_allow)
                if (path_equal(b->path, dev))`
  - `cgroup_context_add_bpf_foreign_program` (function, line 735) `int cgroup_context_add_bpf_foreign_program(CGroupContext *c, uint32_t attach_type, const char *bp...`
  - `unit_set_xattr_graceful` (function, line 763) `static void unit_set_xattr_graceful(Unit *u, const char *name, const void *data, size_t size)`
  - `unit_remove_xattr_graceful` (function, line 778) `static void unit_remove_xattr_graceful(Unit *u, const char *name)`
  - `cgroup_oomd_xattr_apply` (function, line 793) `static void cgroup_oomd_xattr_apply(Unit *u)`
  - `cgroup_log_xattr_apply` (function, line 815) `static int cgroup_log_xattr_apply(Unit *u)`
  - `cgroup_invocation_id_xattr_apply` (function, line 861) `static void cgroup_invocation_id_xattr_apply(Unit *u)`
  - `FOREACH_STRING` (function, line 868) `FOREACH_STRING(xn, "trusted.invocation_id", "user.invocation_id")`
  - `cgroup_coredump_xattr_apply` (function, line 875) `static void cgroup_coredump_xattr_apply(Unit *u)`
  - `cgroup_delegate_xattr_apply` (function, line 890) `static void cgroup_delegate_xattr_apply(Unit *u)`
  - `FOREACH_STRING` (function, line 905) `FOREACH_STRING(xn, "trusted.delegate", "user.delegate")`
  - `cgroup_survive_xattr_apply` (function, line 912) `static void cgroup_survive_xattr_apply(Unit *u)`
  - `cgroup_xattr_apply` (function, line 921) `static void cgroup_xattr_apply(Unit *u)`
  - `lookup_block_device` (function, line 937) `static int lookup_block_device(const char *p, dev_t *ret)`
  - `cgroup_context_has_cpu_weight` (function, line 983) `static bool cgroup_context_has_cpu_weight(CGroupContext *c)`
  - `cgroup_context_has_allowed_cpus` (function, line 988) `static bool cgroup_context_has_allowed_cpus(CGroupContext *c)`
  - `cgroup_context_has_allowed_mems` (function, line 992) `static bool cgroup_context_has_allowed_mems(CGroupContext *c)`
  - `cgroup_context_cpu_weight` (function, line 996) `uint64_t cgroup_context_cpu_weight(CGroupContext *c, ManagerState state)`
  - `cgroup_context_allowed_cpus` (function, line 1008) `static CPUSet *cgroup_context_allowed_cpus(CGroupContext *c, ManagerState state)`
  - `cgroup_context_allowed_mems` (function, line 1016) `static CPUSet *cgroup_context_allowed_mems(CGroupContext *c, ManagerState state)`
  - `cgroup_cpu_adjust_period` (function, line 1024) `usec_t cgroup_cpu_adjust_period(usec_t period, usec_t quota, usec_t resolution, usec_t max_period)`
  - `cgroup_cpu_adjust_period_and_log` (function, line 1033) `static usec_t cgroup_cpu_adjust_period_and_log(Unit *u, usec_t period, usec_t quota)`
  - `cgroup_apply_cpu_weight` (function, line 1063) `static void cgroup_apply_cpu_weight(Unit *u, uint64_t weight)`
  - `cgroup_apply_cpu_idle` (function, line 1072) `static void cgroup_apply_cpu_idle(Unit *u, uint64_t weight)`
  - `cgroup_apply_cpu_quota` (function, line 1091) `static void cgroup_apply_cpu_quota(Unit *u, usec_t quota, usec_t period)`
  - `cgroup_apply_cpuset` (function, line 1105) `static void cgroup_apply_cpuset(Unit *u, const CPUSet *cpus, const char *name)`
  - `cgroup_context_has_io_config` (function, line 1117) `static bool cgroup_context_has_io_config(CGroupContext *c)`
  - `cgroup_context_io_weight` (function, line 1127) `static uint64_t cgroup_context_io_weight(CGroupContext *c, ManagerState state)`
  - `set_bfq_weight` (function, line 1136) `static int set_bfq_weight(Unit *u, dev_t dev, uint64_t io_weight)`
  - `cgroup_apply_io_device_weight` (function, line 1166) `static void cgroup_apply_io_device_weight(Unit *u, const char *dev_path, uint64_t io_weight)`
  - `cgroup_apply_io_device_latency` (function, line 1194) `static void cgroup_apply_io_device_latency(Unit *u, const char *dev_path, usec_t target)`
  - `cgroup_apply_io_device_limit` (function, line 1211) `static void cgroup_apply_io_device_limit(Unit *u, const char *dev_path, uint64_t *limits)`
  - `cgroup_context_has_memory_config` (function, line 1231) `static bool cgroup_context_has_memory_config(CGroupContext *c)`
  - `cgroup_apply_memory_limit` (function, line 1242) `static void cgroup_apply_memory_limit(Unit *u, const char *file, uint64_t v)`
  - `cgroup_apply_firewall` (function, line 1251) `static void cgroup_apply_firewall(Unit *u)`
  - `unit_modify_nft_set` (function, line 1263) `static void unit_modify_nft_set(Unit *u, bool add)`
  - `FOREACH_ARRAY` (function, line 1286) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `cgroup_apply_socket_bind` (function, line 1302) `static void cgroup_apply_socket_bind(Unit *u)`
  - `cgroup_apply_restrict_network_interfaces` (function, line 1308) `static void cgroup_apply_restrict_network_interfaces(Unit *u)`
  - `cgroup_apply_bind_network_interface` (function, line 1314) `static void cgroup_apply_bind_network_interface(Unit *u)`
  - `cgroup_apply_devices` (function, line 1320) `static int cgroup_apply_devices(Unit *u)`
  - `LIST_FOREACH` (function, line 1348) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `set_io_weight` (function, line 1392) `static void set_io_weight(Unit *u, uint64_t weight)`
  - `cgroup_context_apply` (function, line 1403) `static void cgroup_context_apply(
                Unit *u,
                CGroupMask apply_mask,...`
  - `unit_get_needs_bpf_firewall` (function, line 1567) `static bool unit_get_needs_bpf_firewall(Unit *u)`
  - `unit_get_needs_bpf_foreign_program` (function, line 1596) `static bool unit_get_needs_bpf_foreign_program(Unit *u)`
  - `unit_get_needs_socket_bind` (function, line 1607) `static bool unit_get_needs_socket_bind(Unit *u)`
  - `unit_get_needs_restrict_network_interfaces` (function, line 1618) `static bool unit_get_needs_restrict_network_interfaces(Unit *u)`
  - `unit_get_needs_bind_network_interface` (function, line 1629) `static bool unit_get_needs_bind_network_interface(Unit *u)`
  - `unit_get_cgroup_mask` (function, line 1640) `static CGroupMask unit_get_cgroup_mask(Unit *u)`
  - `unit_get_bpf_mask` (function, line 1675) `static CGroupMask unit_get_bpf_mask(Unit *u)`
  - `unit_get_own_mask` (function, line 1699) `CGroupMask unit_get_own_mask(Unit *u)`
  - `unit_get_delegate_mask` (function, line 1715) `CGroupMask unit_get_delegate_mask(Unit *u)`
  - `unit_get_subtree_mask` (function, line 1729) `static CGroupMask unit_get_subtree_mask(Unit *u)`
  - `unit_get_members_mask` (function, line 1737) `CGroupMask unit_get_members_mask(Unit *u)`
  - `unit_get_siblings_mask` (function, line 1762) `CGroupMask unit_get_siblings_mask(Unit *u)`
  - `unit_get_disable_mask` (function, line 1777) `static CGroupMask unit_get_disable_mask(Unit *u)`
  - `unit_get_ancestor_disable_mask` (function, line 1787) `static CGroupMask unit_get_ancestor_disable_mask(Unit *u)`
  - `unit_get_target_mask` (function, line 1804) `CGroupMask unit_get_target_mask(Unit *u)`
  - `unit_get_enable_mask` (function, line 1825) `CGroupMask unit_get_enable_mask(Unit *u)`
  - `unit_invalidate_cgroup_members_masks` (function, line 1840) `void unit_invalidate_cgroup_members_masks(Unit *u)`
  - `unit_default_cgroup_path` (function, line 1857) `static int unit_default_cgroup_path(const Unit *u, char **ret)`
  - `unit_set_cgroup_path` (function, line 1890) `static int unit_set_cgroup_path(Unit *u, const char *path)`
  - `unit_get_cgroup_path_with_fallback` (function, line 1923) `int unit_get_cgroup_path_with_fallback(const Unit *u, char **ret)`
  - `unit_watch_cgroup` (function, line 1934) `static int unit_watch_cgroup(Unit *u)`
  - `unit_watch_cgroup_memory` (function, line 1978) `static int unit_watch_cgroup_memory(Unit *u)`
  - `unit_update_cgroup` (function, line 2033) `static int unit_update_cgroup(
                Unit *u,
                CGroupMask target_mask,
 ...`
  - `unit_attach_pid_to_cgroup_via_bus` (function, line 2117) `static int unit_attach_pid_to_cgroup_via_bus(Unit *u, const char *cgroup_path, pid_t pid)`
  - `unit_attach_pids_to_cgroup` (function, line 2150) `int unit_attach_pids_to_cgroup(Unit *u, Set *pids, const char *suffix_path)`
  - `SET_FOREACH` (function, line 2183) `SET_FOREACH(pid, pids)`
  - `unit_remove_subcgroup` (function, line 2232) `int unit_remove_subcgroup(Unit *u, const char *suffix_path)`
  - `unit_has_mask_realized` (function, line 2271) `static bool unit_has_mask_realized(
                Unit *u,
                CGroupMask target_ma...`
  - `unit_has_mask_disables_realized` (function, line 2303) `static bool unit_has_mask_disables_realized(
                Unit *u,
                CGroupMask ...`
  - `unit_has_mask_enables_realized` (function, line 2324) `static bool unit_has_mask_enables_realized(
                Unit *u,
                CGroupMask t...`
  - `unit_add_to_cgroup_realize_queue` (function, line 2345) `void unit_add_to_cgroup_realize_queue(Unit *u)`
  - `unit_remove_from_cgroup_realize_queue` (function, line 2355) `static void unit_remove_from_cgroup_realize_queue(Unit *u)`
  - `unit_realize_cgroup_now_enable` (function, line 2368) `static int unit_realize_cgroup_now_enable(Unit *u, ManagerState state)`
  - `unit_realize_cgroup_now_disable` (function, line 2402) `static int unit_realize_cgroup_now_disable(Unit *u, ManagerState state)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2409) `UNIT_FOREACH_DEPENDENCY(m, u, UNIT_ATOM_SLICE_OF)`
  - `unit_realize_cgroup_now` (function, line 2488) `static int unit_realize_cgroup_now(Unit *u, ManagerState state)`
  - `manager_dispatch_cgroup_realize_queue` (function, line 2527) `unsigned manager_dispatch_cgroup_realize_queue(Manager *m)`
  - `unit_add_family_to_cgroup_realize_queue` (function, line 2556) `void unit_add_family_to_cgroup_realize_queue(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2582) `UNIT_FOREACH_DEPENDENCY(m, u, UNIT_ATOM_SLICE_OF)`
  - `unit_realize_cgroup` (function, line 2610) `int unit_realize_cgroup(Unit *u)`
  - `unit_release_cgroup` (function, line 2635) `void unit_release_cgroup(Unit *u, bool drop_cgroup_runtime)`
  - `unit_cgroup_is_empty` (function, line 2670) `int unit_cgroup_is_empty(Unit *u)`
  - `unit_maybe_release_cgroup` (function, line 2687) `static bool unit_maybe_release_cgroup(Unit *u)`
  - `unit_prune_cgroup_via_bus` (function, line 2711) `static int unit_prune_cgroup_via_bus(Unit *u)`
  - `unit_prune_cgroup` (function, line 2750) `void unit_prune_cgroup(Unit *u)`
  - `unit_search_main_pid` (function, line 2812) `int unit_search_main_pid(Unit *u, PidRef *ret)`
  - `on_cgroup_empty_event` (function, line 2860) `static int on_cgroup_empty_event(sd_event_source *s, void *userdata)`
  - `unit_add_to_cgroup_empty_queue` (function, line 2896) `static void unit_add_to_cgroup_empty_queue(Unit *u)`
  - `unit_remove_from_cgroup_empty_queue` (function, line 2918) `static void unit_remove_from_cgroup_empty_queue(Unit *u)`
  - `unit_check_oomd_kill` (function, line 2928) `int unit_check_oomd_kill(Unit *u)`
  - `unit_check_oom` (function, line 2979) `int unit_check_oom(Unit *u)`
  - `on_cgroup_oom_event` (function, line 3040) `static int on_cgroup_oom_event(sd_event_source *s, void *userdata)`
  - `unit_add_to_cgroup_oom_queue` (function, line 3068) `static void unit_add_to_cgroup_oom_queue(Unit *u)`
  - `unit_check_cgroup_events` (function, line 3108) `static int unit_check_cgroup_events(Unit *u)`
  - `on_cgroup_inotify_event` (function, line 3144) `static int on_cgroup_inotify_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `FOREACH_INOTIFY_EVENT_WARN` (function, line 3162) `FOREACH_INOTIFY_EVENT_WARN(e, buffer, l)`
  - `cg_bpf_mask_supported` (function, line 3187) `static int cg_bpf_mask_supported(CGroupMask *ret)`
  - `manager_setup_cgroup` (function, line 3222) `int manager_setup_cgroup(Manager *m)`
  - `manager_shutdown_cgroup` (function, line 3320) `void manager_shutdown_cgroup(Manager *m, bool delete)`
  - `manager_get_unit_by_cgroup` (function, line 3341) `Unit* manager_get_unit_by_cgroup(Manager *m, const char *cgroup)`
  - `manager_get_unit_by_pidref_cgroup` (function, line 3368) `Unit* manager_get_unit_by_pidref_cgroup(Manager *m, const PidRef *pid)`
  - `manager_get_unit_by_pidref_watching` (function, line 3379) `Unit* manager_get_unit_by_pidref_watching(Manager *m, const PidRef *pid)`
  - `manager_get_unit_by_pidref` (function, line 3398) `Unit* manager_get_unit_by_pidref(Manager *m, PidRef *pid)`
  - `unit_get_memory_available` (function, line 3427) `int unit_get_memory_available(Unit *u, uint64_t *ret)`
  - `unit_get_memory_accounting` (function, line 3467) `int unit_get_memory_accounting(Unit *u, CGroupMemoryAccountingMetric metric, uint64_t *ret)`
  - `unit_get_tasks_current` (function, line 3532) `int unit_get_tasks_current(Unit *u, uint64_t *ret)`
  - `unit_get_cpu_usage_raw` (function, line 3553) `static int unit_get_cpu_usage_raw(const Unit *u, const CGroupRuntime *crt, nsec_t *ret)`
  - `unit_get_cpu_usage` (function, line 3583) `int unit_get_cpu_usage(Unit *u, nsec_t *ret)`
  - `unit_get_ip_accounting` (function, line 3621) `int unit_get_ip_accounting(
                Unit *u,
                CGroupIPAccountingMetric met...`
  - `unit_get_effective_limit_one` (function, line 3663) `static uint64_t unit_get_effective_limit_one(Unit *u, CGroupLimitType type)`
  - `unit_get_effective_limit` (function, line 3693) `int unit_get_effective_limit(Unit *u, CGroupLimitType type, uint64_t *ret)`
  - `unit_get_io_accounting_raw` (function, line 3712) `static int unit_get_io_accounting_raw(
                const Unit *u,
                const CGrou...`
  - `unit_get_io_accounting` (function, line 3795) `int unit_get_io_accounting(
                Unit *u,
                CGroupIOAccountingMetric met...`
  - `unit_reset_cpu_accounting` (function, line 3840) `static int unit_reset_cpu_accounting(Unit *unit, CGroupRuntime *crt)`
  - `unit_reset_io_accounting` (function, line 3857) `static int unit_reset_io_accounting(Unit *unit, CGroupRuntime *crt)`
  - `cgroup_runtime_reset_memory_accounting_last` (function, line 3875) `static void cgroup_runtime_reset_memory_accounting_last(CGroupRuntime *crt)`
  - `cgroup_runtime_reset_ip_accounting` (function, line 3882) `static int cgroup_runtime_reset_ip_accounting(CGroupRuntime *crt)`
  - `unit_reset_accounting` (function, line 3898) `int unit_reset_accounting(Unit *u)`
  - `unit_invalidate_cgroup` (function, line 3915) `bool unit_invalidate_cgroup(Unit *u, CGroupMask m)`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 3938) `void unit_invalidate_cgroup_bpf_firewall(Unit *u)`
  - `unit_cgroup_catchup` (function, line 3954) `void unit_cgroup_catchup(Unit *u)`
  - `unit_cgroup_delegate` (function, line 3969) `bool unit_cgroup_delegate(Unit *u)`
  - `manager_invalidate_startup_units` (function, line 3984) `void manager_invalidate_startup_units(Manager *m)`
  - `unit_cgroup_freezer_kernel_state` (function, line 3993) `static int unit_cgroup_freezer_kernel_state(Unit *u, FreezerState *ret)`
  - `unit_cgroup_freezer_action` (function, line 4026) `int unit_cgroup_freezer_action(Unit *u, FreezerAction action)`
  - `unit_get_cpuset` (function, line 4096) `int unit_get_cpuset(Unit *u, CPUSet *cpus, const char *name)`
  - `cgroup_runtime_new` (function, line 4119) `CGroupRuntime* cgroup_runtime_new(void)`
  - `cgroup_runtime_free` (function, line 4153) `CGroupRuntime* cgroup_runtime_free(CGroupRuntime *crt)`
  - `serialize_cgroup_mask` (function, line 4217) `static int serialize_cgroup_mask(FILE *f, const char *key, CGroupMask mask)`
  - `cgroup_runtime_serialize` (function, line 4234) `int cgroup_runtime_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `cgroup_runtime_deserialize_one` (function, line 4357) `int cgroup_runtime_deserialize_one(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `system_tasks_max_scale` (function, line 72) `return system_tasks_max_scale(tasks_max->value, tasks_max->scale);`
  - `assert` (function, line 77) `assert(m);`
  - `empty_or_root` (function, line 89) `return empty_or_root(m->cgroup_root);`
  - `unit_has_name` (function, line 102) `return unit_has_name(u, SPECIAL_ROOT_SLICE);`
  - `LIST_REMOVE` (function, line 196) `LIST_REMOVE(device_allow, c->device_allow, a);`
  - `free` (function, line 198) `free(a->path);`
  - `LIST_CLEAR` (function, line 240) `LIST_CLEAR(socket_bind_items, *head, free);`
  - `cpu_set_done` (function, line 274) `cpu_set_done(&c->cpuset_cpus);`
  - `nft_set_context_clear` (function, line 281) `nft_set_context_clear(&c->nft_set_context);`
  - `cg_get_attribute_as_uint64` (function, line 291) `return cg_get_attribute_as_uint64(crt->cgroup_path, file, ret);`
  - `assert_se` (function, line 328) `assert_se(c = unit_get_cgroup_context(u));`
  - `fprintf` (function, line 492) `fprintf(f, "%sIOAccounting: %s\n" "%sMemoryAccounting: %s\n" "%sTasksAccounting: %s\n" "%sIPAccounting: %s\n" "%sCPUWeight: %" PRIu64 "\n" "%sStartupCPUWeight: %" PRIu64 "\n" "%sCPUQuotaPerSecSec: %s\`
  - `STRV_FOREACH` (function, line 621) `STRV_FOREACH(path, c->ip_filters_ingress) fprintf(f, "%sIPIngressFilterPath: %s\n", prefix, *path);`
  - `fputc` (function, line 634) `fputc('\n', f);`
  - `LIST_PREPEND` (function, line 712) `LIST_PREPEND(device_allow, c->device_allow, a);`
  - `TAKE_PTR` (function, line 714) `TAKE_PTR(a);`
  - `memcpy_safe` (function, line 855) `memcpy_safe(last, denied_patterns, denied_patterns_len);`
  - `security` (function, line 901) `* security (as users who got delegated cgroups could turn it off if they like), but this shouldn't * be a big problem given this communicates delegation state to clients, but the manager never reads *`
  - `log_warning_errno` (function, line 957) `return log_warning_errno(r, "Failed to parse major/minor from path '%s': %m", p);`
  - `MIN` (function, line 1030) `return MIN(MAX3(period, resolution, resolution * USEC_PER_SEC / quota), max_period);`
  - `log_unit_full` (function, line 1055) `log_unit_full(u, crt->warned_clamping_cpu_quota_period ? LOG_DEBUG : LOG_WARNING, "Clamping CPU interval for cpu.max: period is now %s", FORMAT_TIMESPAN(new_period, 1));`
  - `xsprintf` (function, line 1069) `xsprintf(buf, "%" PRIu64 "\n", weight);`
  - `log_oom` (function, line 1111) `log_oom();`
  - `log_debug` (function, line 1297) `else log_debug("%s NFT set entry: family %s, table %s, set %s, cgroup %" PRIu64, add? "Added" : "Deleted", nfproto_to_string(nft_set->nfproto), nft_set->table, nft_set->set, crt->cgroup_id);`
  - `log_unit_debug` (function, line 1362) `log_unit_debug(u, "Ignoring device '%s' while writing cgroup attribute.", a->path);`
  - `log_unit_warning` (function, line 1371) `log_unit_warning(u, "No devices matched by device filter.");`
  - `log_full_errno` (function, line 1382) `log_full_errno(warned ? LOG_DEBUG : LOG_WARNING, r, "Unit %s configures device ACL, but the local system doesn't seem to support the BPF-based device controller.\n" "Proceeding WITHOUT applying ACL (a`
  - `strdup_to_full` (function, line 1931) `return strdup_to_full(ret, crt->cgroup_path);`
  - `log_unit_error_errno` (function, line 1968) `return log_unit_error_errno(u, errno, "Failed to add control inotify watch descriptor for control group %s: %m", empty_to_root(crt->cgroup_path));`
  - `log_unit_info_errno` (function, line 2190) `log_unit_info_errno(u, r, "PID " PID_FMT " vanished before we could move it to target cgroup '%s', skipping: %m", pid->pid, p);`
  - `log_unit_full_errno` (function, line 2197) `log_unit_full_errno(u, again ? LOG_DEBUG : LOG_INFO, r, "Couldn't move process "PID_FMT" to%s requested cgroup '%s': %m", pid->pid, again ? " directly" : "", p);`
  - `RET_GATHER` (function, line 2216) `RET_GATHER(ret, r);`
  - `FLAGS_SET` (function, line 2322) `FLAGS_SET(crt->cgroup_enabled_mask, enable_mask & CGROUP_MASK_V2));`
  - `LIST_APPEND` (function, line 2351) `LIST_APPEND(cgroup_realize_queue, u->manager->cgroup_realize_queue, u);`
  - `siblings` (function, line 2621) `* that all our siblings (i.e. units that are in the same slice as we are) have cgroups, too. On the * other hand, when a controller is removed from realized set, it may become unnecessary in siblings `
  - `exit` (function, line 2697) `* the processes exit (e.g. the processes were in D-state and exited after the unit was marked as * failed) we need the cgroup paths to continue to be tracked by the manager so they can be looked up * `
  - `unit_add_to_gc_queue` (function, line 2886) `unit_add_to_gc_queue(u);`
  - `log_unit_struct` (function, line 2969) `else log_unit_struct(u, LOG_NOTICE, LOG_MESSAGE_ID(SD_MESSAGE_UNIT_OOMD_KILL_STR), LOG_UNIT_INVOCATION_ID(u), LOG_UNIT_MESSAGE(u, "systemd-oomd killed some process(es) in this unit."));`
  - `unit_notify_cgroup_oom` (function, line 2974) `unit_notify_cgroup_oom(u, /* managed_oom= */ true);`
  - `STRV_MAKE` (function, line 3001) `STRV_MAKE("oom_group_kill"), &oom_kill);`
  - `log_error_errno` (function, line 3090) `log_error_errno(r, "Failed to create cgroup oom event source: %m");`
  - `free_many_charp` (function, line 3140) `free_many_charp(values, ELEMENTSOF(values));`
  - `delete_trailing_chars` (function, line 3241) `delete_trailing_chars(m->cgroup_root, "/");`
  - `safe_close` (function, line 3244) `safe_close(m->pin_cgroupfs_fd);`
  - `physical_memory` (function, line 3672) `case CGROUP_LIMIT_MEMORY_MAX: case CGROUP_LIMIT_MEMORY_HIGH: return physical_memory();`
  - `system_tasks_max` (function, line 3675) `case CGROUP_LIMIT_TASKS_MAX: return system_tasks_max();`
  - `assert_not_reached` (function, line 3677) `default: assert_not_reached();`
  - `memcpy` (function, line 3791) `memcpy(ret, acc, sizeof(acc));`
  - `zero` (function, line 3862) `zero(crt->io_accounting_base);`
  - `that` (function, line 3963) `* Note that (currently) the kernel doesn't actually update cgroup * file modification times, so we can't just serialize and then check * the mtime for file(s) we are interested in. */ (void) unit_chec`
  - `unit_next_freezer_state` (function, line 4036) `unit_next_freezer_state(u, action, &next, &objective);`
  - `unit_set_freezer_state` (function, line 4091) `else unit_set_freezer_state(u, freezer_state_finish(next));`
  - `parse_cpu_set` (function, line 4116) `return parse_cpu_set(v, cpus);`
  - `fdset_free` (function, line 4157) `fdset_free(crt->initial_socket_bind_link_fds);`
  - `bpf_link_free` (function, line 4160) `bpf_link_free(crt->ipv4_socket_bind_link);`
  - `hashmap_free` (function, line 4163) `hashmap_free(crt->bpf_foreign_by_key);`
  - `bpf_program_free` (function, line 4164) `bpf_program_free(crt->bpf_device_control_installed);`
  - `bpf_firewall_close` (function, line 4176) `bpf_firewall_close(crt);`
  - `mfree` (function, line 4180) `return mfree(crt);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 4190) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(ip_accounting_metric_field, CGroupIPAccountingMetric);`
  - `serialize_item` (function, line 4231) `return serialize_item(f, key, s);`
  - `close_and_replace` (function, line 4467) `else close_and_replace(crt->initial_bind_network_interface_link_fd, fd);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 4553) `DEFINE_STRING_TABLE_LOOKUP(cgroup_device_policy, CGroupDevicePolicy);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 4562) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(cgroup_pressure_watch, CGroupPressureWatch, CGROUP_PRESSURE_WATCH_YES);`
  - `CGROUP_CPU_QUOTA_DEFAULT_PERIOD_USEC` (macro, line 59) `#define CGROUP_CPU_QUOTA_DEFAULT_PERIOD_USEC`
  - `LOG_LEVEL_CGROUP_WRITE` (macro, line 65) `#define LOG_LEVEL_CGROUP_WRITE(r)`
  - `FORMAT_CGROUP_DIFF_MAX` (macro, line 393) `#define FORMAT_CGROUP_DIFF_MAX`
  - `MATCH_DESERIALIZE` (macro, line 4302) `#define MATCH_DESERIALIZE(u, key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 4321) `#define MATCH_DESERIALIZE_IMMEDIATE(u, key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_METRIC` (macro, line 4338) `#define MATCH_DESERIALIZE_METRIC(u, key, l, v, parse_func, target)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/inotify-util.h`, `src/basic/limits-util.h`, `src/basic/mountpoint-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/bpf-bind-iface.h`, `src/core/bpf-devices.h`, `src/core/bpf-firewall.h`, `src/core/bpf-foreign.h`, `src/core/bpf-restrict-fs.h`, `src/core/bpf-restrict-ifaces.h`, `src/core/bpf-socket-bind.h`, `src/core/cgroup.h`, `src/core/manager.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/shared/blockdev-util.h`, `src/shared/bpf-link.h`, `src/shared/bpf-program.h`, `src/shared/btrfs-util.h`, `src/shared/bus-locator.h`, `src/shared/cgroup-setup.h`, `src/shared/fdset.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/ip-protocol-list.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CGroupTasksMax` (struct, line 10)
  - `CGroupDeviceAllow` (struct, line 59)
  - `CGroupIODeviceWeight` (struct, line 65)
  - `CGroupIODeviceLimit` (struct, line 71)
  - `CGroupIODeviceLatency` (struct, line 77)
  - `CGroupBPFForeignProgram` (struct, line 83)
  - `CGroupSocketBindItem` (struct, line 89)
  - `CGroupContext` (struct, line 109)
  - `CGroupRuntime` (struct, line 251)
  - `CGroupDevicePolicy` (enum, line 25)
  - `FreezerAction` (enum, line 40)
  - `CGroupDevicePermissions` (enum, line 49)
  - `CGroupPressureWatch` (enum, line 97)
  - `CGroupIPAccountingMetric` (enum, line 206)
  - `CGroupIOAccountingMetric` (enum, line 216)
  - `CGroupMemoryAccountingMetric` (enum, line 225)
  - `CGroupLimitType` (enum, line 242)
  - `value` (type_alias, line 9) `typedef struct CGroupTasksMax { /* If scale == 0, just use value;`
  - `io_accounting` (type_alias, line 109) `typedef struct CGroupContext { bool io_accounting;`
  - `cpu_usage_base` (type_alias, line 251) `typedef struct CGroupRuntime { /* Where the cpu.stat or cpuacct.usage was at the time the unit was started */ nsec_t cpu_usage_base;`
  - `cgroup_tasks_max_isset` (function, line 18) `static inline bool cgroup_tasks_max_isset(const CGroupTasksMax *tasks_max)`
  - `cgroup_context_want_memory_pressure` (function, line 355) `static inline bool cgroup_context_want_memory_pressure(const CGroupContext *c)`
  - `cgroup_context_has_device_policy` (function, line 362) `static inline bool cgroup_context_has_device_policy(const CGroupContext *c)`
  - `cgroup_tasks_max_resolve` (function, line 22) `uint64_t cgroup_tasks_max_resolve(const CGroupTasksMax *tasks_max);`
  - `LIST_FIELDS` (function, line 60) `LIST_FIELDS(CGroupDeviceAllow, device_allow);`
  - `LIST_HEAD` (function, line 136) `LIST_HEAD(CGroupIODeviceWeight, io_device_weights);`
  - `cgroup_context_cpu_weight` (function, line 337) `uint64_t cgroup_context_cpu_weight(CGroupContext *c, ManagerState state);`
  - `cgroup_cpu_adjust_period` (function, line 339) `usec_t cgroup_cpu_adjust_period(usec_t period, usec_t quota, usec_t resolution, usec_t max_period);`
  - `cgroup_context_init` (function, line 341) `void cgroup_context_init(CGroupContext *c);`
  - `cgroup_context_done` (function, line 343) `void cgroup_context_done(CGroupContext *c);`
  - `cgroup_context_dump` (function, line 344) `void cgroup_context_dump(Unit *u, FILE* f, const char *prefix);`
  - `cgroup_context_dump_socket_bind_item` (function, line 346) `void cgroup_context_dump_socket_bind_item(const CGroupSocketBindItem *item, FILE *f);`
  - `cgroup_context_dump_socket_bind_items` (function, line 347) `void cgroup_context_dump_socket_bind_items(const CGroupSocketBindItem *items, FILE *f);`
  - `cgroup_context_free_device_allow` (function, line 348) `void cgroup_context_free_device_allow(CGroupContext *c, CGroupDeviceAllow *a);`
  - `cgroup_context_free_io_device_weight` (function, line 350) `void cgroup_context_free_io_device_weight(CGroupContext *c, CGroupIODeviceWeight *w);`
  - `cgroup_context_free_io_device_limit` (function, line 351) `void cgroup_context_free_io_device_limit(CGroupContext *c, CGroupIODeviceLimit *l);`
  - `cgroup_context_free_io_device_latency` (function, line 352) `void cgroup_context_free_io_device_latency(CGroupContext *c, CGroupIODeviceLatency *l);`
  - `cgroup_context_remove_bpf_foreign_program` (function, line 353) `void cgroup_context_remove_bpf_foreign_program(CGroupContext *c, CGroupBPFForeignProgram *p);`
  - `cgroup_context_remove_socket_bind` (function, line 354) `void cgroup_context_remove_socket_bind(CGroupSocketBindItem **head);`
  - `assert` (function, line 357) `assert(c);`
  - `cgroup_context_add_device_allow` (function, line 369) `int cgroup_context_add_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p);`
  - `cgroup_context_add_or_update_device_allow` (function, line 371) `int cgroup_context_add_or_update_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p);`
  - `cgroup_context_add_bpf_foreign_program` (function, line 372) `int cgroup_context_add_bpf_foreign_program(CGroupContext *c, uint32_t attach_type, const char *path);`
  - `unit_get_own_mask` (function, line 373) `CGroupMask unit_get_own_mask(Unit *u);`
  - `unit_get_delegate_mask` (function, line 375) `CGroupMask unit_get_delegate_mask(Unit *u);`
  - `unit_get_members_mask` (function, line 376) `CGroupMask unit_get_members_mask(Unit *u);`
  - `unit_get_siblings_mask` (function, line 377) `CGroupMask unit_get_siblings_mask(Unit *u);`
  - `unit_get_target_mask` (function, line 378) `CGroupMask unit_get_target_mask(Unit *u);`
  - `unit_get_enable_mask` (function, line 380) `CGroupMask unit_get_enable_mask(Unit *u);`
  - `unit_invalidate_cgroup_members_masks` (function, line 381) `void unit_invalidate_cgroup_members_masks(Unit *u);`
  - `unit_add_family_to_cgroup_realize_queue` (function, line 383) `void unit_add_family_to_cgroup_realize_queue(Unit *u);`
  - `unit_get_cgroup_path_with_fallback` (function, line 385) `int unit_get_cgroup_path_with_fallback(const Unit *u, char **ret);`
  - `unit_realize_cgroup` (function, line 387) `int unit_realize_cgroup(Unit *u);`
  - `unit_prune_cgroup` (function, line 389) `void unit_prune_cgroup(Unit *u);`
  - `unit_add_to_cgroup_realize_queue` (function, line 390) `void unit_add_to_cgroup_realize_queue(Unit *u);`
  - `unit_cgroup_is_empty` (function, line 391) `int unit_cgroup_is_empty(Unit *u);`
  - `unit_release_cgroup` (function, line 393) `void unit_release_cgroup(Unit *u, bool drop_cgroup_runtime);`
  - `unit_check_oomd_kill` (function, line 394) `int unit_check_oomd_kill(Unit *u);`
  - `unit_check_oom` (function, line 396) `int unit_check_oom(Unit *u);`
  - `unit_attach_pids_to_cgroup` (function, line 397) `int unit_attach_pids_to_cgroup(Unit *u, Set *pids, const char *suffix_path);`
  - `unit_remove_subcgroup` (function, line 399) `int unit_remove_subcgroup(Unit *u, const char *suffix_path);`
  - `manager_setup_cgroup` (function, line 400) `int manager_setup_cgroup(Manager *m);`
  - `manager_shutdown_cgroup` (function, line 402) `void manager_shutdown_cgroup(Manager *m, bool delete);`
  - `manager_dispatch_cgroup_realize_queue` (function, line 403) `unsigned manager_dispatch_cgroup_realize_queue(Manager *m);`
  - `manager_get_unit_by_cgroup` (function, line 405) `Unit* manager_get_unit_by_cgroup(Manager *m, const char *cgroup);`
  - `manager_get_unit_by_pidref_cgroup` (function, line 407) `Unit* manager_get_unit_by_pidref_cgroup(Manager *m, const PidRef *pid);`
  - `manager_get_unit_by_pidref_watching` (function, line 408) `Unit* manager_get_unit_by_pidref_watching(Manager *m, const PidRef *pid);`
  - `manager_get_unit_by_pidref` (function, line 409) `Unit* manager_get_unit_by_pidref(Manager *m, PidRef *pid);`
  - `unit_search_main_pid` (function, line 410) `int unit_search_main_pid(Unit *u, PidRef *ret);`
  - `unit_get_memory_available` (function, line 412) `int unit_get_memory_available(Unit *u, uint64_t *ret);`
  - `unit_get_memory_accounting` (function, line 414) `int unit_get_memory_accounting(Unit *u, CGroupMemoryAccountingMetric metric, uint64_t *ret);`
  - `unit_get_tasks_current` (function, line 415) `int unit_get_tasks_current(Unit *u, uint64_t *ret);`
  - `unit_get_cpu_usage` (function, line 416) `int unit_get_cpu_usage(Unit *u, nsec_t *ret);`
  - `unit_get_io_accounting` (function, line 417) `int unit_get_io_accounting(Unit *u, CGroupIOAccountingMetric metric, uint64_t *ret);`
  - `unit_get_ip_accounting` (function, line 418) `int unit_get_ip_accounting(Unit *u, CGroupIPAccountingMetric metric, uint64_t *ret);`
  - `unit_get_effective_limit` (function, line 419) `int unit_get_effective_limit(Unit *u, CGroupLimitType type, uint64_t *ret);`
  - `unit_reset_accounting` (function, line 420) `int unit_reset_accounting(Unit *u);`
  - `manager_owns_host_root_cgroup` (function, line 428) `bool manager_owns_host_root_cgroup(Manager *m);`
  - `unit_has_host_root_cgroup` (function, line 430) `bool unit_has_host_root_cgroup(const Unit *u);`
  - `unit_has_startup_cgroup_constraints` (function, line 431) `bool unit_has_startup_cgroup_constraints(Unit *u);`
  - `unit_invalidate_cgroup` (function, line 433) `bool unit_invalidate_cgroup(Unit *u, CGroupMask m);`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 435) `void unit_invalidate_cgroup_bpf_firewall(Unit *u);`
  - `manager_invalidate_startup_units` (function, line 436) `void manager_invalidate_startup_units(Manager *m);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 438) `DECLARE_STRING_TABLE_LOOKUP(cgroup_device_policy, CGroupDevicePolicy);`
  - `unit_cgroup_catchup` (function, line 440) `void unit_cgroup_catchup(Unit *u);`
  - `unit_cgroup_delegate` (function, line 442) `bool unit_cgroup_delegate(Unit *u);`
  - `unit_get_cpuset` (function, line 444) `int unit_get_cpuset(Unit *u, CPUSet *cpus, const char *name);`
  - `unit_cgroup_freezer_action` (function, line 446) `int unit_cgroup_freezer_action(Unit *u, FreezerAction action);`
  - `cgroup_runtime_new` (function, line 450) `CGroupRuntime* cgroup_runtime_new(void);`
  - `cgroup_runtime_free` (function, line 452) `CGroupRuntime* cgroup_runtime_free(CGroupRuntime *crt);`
  - `cgroup_runtime_serialize` (function, line 454) `int cgroup_runtime_serialize(Unit *u, FILE *f, FDSet *fds);`
  - `cgroup_runtime_deserialize_one` (function, line 456) `int cgroup_runtime_deserialize_one(Unit *u, const char *key, const char *value, FDSet *fds);`
  - `CGROUP_TASKS_MAX_UNSET` (macro, line 16) `#define CGROUP_TASKS_MAX_UNSET`
  - `UNIT_CGROUP_BOOL` (macro, line 422) `#define UNIT_CGROUP_BOOL(u, name)`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/list.h`, `src/core/core-forward.h`, `src/shared/cpu-set-util.h`, `src/shared/firewall-util.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/bpf-devices.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/job.c`, `src/core/manager.h`, `src/core/mount.h`, `src/core/scope.h`, `src/core/service.h`, `src/core/slice.h`, `src/core/socket.h`, `src/core/swap.h`, `src/core/unit-serialize.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-unit.c`, `src/test/test-bpf-devices.c`, `src/test/test-cgroup-cpu.c`, `src/test/test-cgroup-mask.c`, `src/test/test-tables.c`

## src/core/clock-warp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clock_reset_timewarp` (function, line 13) `int clock_reset_timewarp(void)`
  - `clock_apply_epoch` (function, line 24) `void clock_apply_epoch(bool allow_backwards)`
  - `RET_NERRNO` (function, line 22) `return RET_NERRNO(settimeofday(NULL, &tz));`
  - `log_struct` (function, line 82) `else log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_TIME_BUMP_STR), LOG_ITEM("REALTIME_USEC=" USEC_FMT, epoch_usec), LOG_ITEM("DIRECTION=backwards"), LOG_MESSAGE("System time was further ahead than %s`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/core/clock-warp.h`, `src/shared/clock-util.h`, `src/systemd/sd-messages.h`

## src/core/clock-warp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `clock_reset_timewarp` (function, line 5) `int clock_reset_timewarp(void);`
  - `clock_apply_epoch` (function, line 7) `void clock_apply_epoch(bool allow_backwards);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/clock-warp.c`, `src/core/main.c`

## src/core/core-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `restrict_fs_bpf` (struct, line 54)
  - `ActivationDetails` (type_alias, line 22) `typedef struct ActivationDetails ActivationDetails;`
  - `BindMount` (type_alias, line 24) `typedef struct BindMount BindMount;`
  - `CGroupBPFForeignProgram` (type_alias, line 25) `typedef struct CGroupBPFForeignProgram CGroupBPFForeignProgram;`
  - `CGroupContext` (type_alias, line 26) `typedef struct CGroupContext CGroupContext;`
  - `CGroupDeviceAllow` (type_alias, line 27) `typedef struct CGroupDeviceAllow CGroupDeviceAllow;`
  - `CGroupIODeviceLatency` (type_alias, line 28) `typedef struct CGroupIODeviceLatency CGroupIODeviceLatency;`
  - `CGroupIODeviceLimit` (type_alias, line 29) `typedef struct CGroupIODeviceLimit CGroupIODeviceLimit;`
  - `CGroupIODeviceWeight` (type_alias, line 30) `typedef struct CGroupIODeviceWeight CGroupIODeviceWeight;`
  - `CGroupRuntime` (type_alias, line 31) `typedef struct CGroupRuntime CGroupRuntime;`
  - `CGroupSocketBindItem` (type_alias, line 32) `typedef struct CGroupSocketBindItem CGroupSocketBindItem;`
  - `DynamicCreds` (type_alias, line 33) `typedef struct DynamicCreds DynamicCreds;`
  - `DynamicUser` (type_alias, line 34) `typedef struct DynamicUser DynamicUser;`
  - `ExecCommand` (type_alias, line 35) `typedef struct ExecCommand ExecCommand;`
  - `ExecContext` (type_alias, line 36) `typedef struct ExecContext ExecContext;`
  - `ExecParameters` (type_alias, line 37) `typedef struct ExecParameters ExecParameters;`
  - `ExecRuntime` (type_alias, line 38) `typedef struct ExecRuntime ExecRuntime;`
  - `ExecSharedRuntime` (type_alias, line 39) `typedef struct ExecSharedRuntime ExecSharedRuntime;`
  - `Job` (type_alias, line 40) `typedef struct Job Job;`
  - `JobDependency` (type_alias, line 41) `typedef struct JobDependency JobDependency;`
  - `KillContext` (type_alias, line 42) `typedef struct KillContext KillContext;`
  - `Manager` (type_alias, line 43) `typedef struct Manager Manager;`
  - `MountImage` (type_alias, line 44) `typedef struct MountImage MountImage;`
  - `PathSpec` (type_alias, line 45) `typedef struct PathSpec PathSpec;`
  - `Scope` (type_alias, line 46) `typedef struct Scope Scope;`
  - `Service` (type_alias, line 47) `typedef struct Service Service;`
  - `Socket` (type_alias, line 48) `typedef struct Socket Socket;`
  - `SocketPeer` (type_alias, line 49) `typedef struct SocketPeer SocketPeer;`
  - `TemporaryFileSystem` (type_alias, line 50) `typedef struct TemporaryFileSystem TemporaryFileSystem;`
  - `Unit` (type_alias, line 51) `typedef struct Unit Unit;`
  - `UnitRef` (type_alias, line 52) `typedef struct UnitRef UnitRef;`
- Depends on: `src/basic/unit-def.h`, `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/core/audit-fd.h`, `src/core/automount.h`, `src/core/bpf-bind-iface.h`, `src/core/bpf-devices.h`, `src/core/bpf-firewall.h`, `src/core/bpf-foreign.h`, `src/core/bpf-restrict-fs.h`, `src/core/bpf-restrict-ifaces.h`, `src/core/bpf-socket-bind.h`, `src/core/cgroup.h`, `src/core/clock-warp.h`, `src/core/crash-handler.h`, `src/core/dbus-automount.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-job.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-mount.h`, `src/core/dbus-path.h`, `src/core/dbus-scope.h`, `src/core/dbus-service.h`, `src/core/dbus-slice.h`, `src/core/dbus-socket.h`, `src/core/dbus-swap.h`, `src/core/dbus-timer.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/device.h`, `src/core/dynamic-user.h`, `src/core/emergency-action.h`, `src/core/exec-credential.h`, `src/core/exec-invoke.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/core/generator-setup.h`, `src/core/job.h`, `src/core/kill.h`, `src/core/load-dropin.h`, `src/core/load-fragment.h`, `src/core/main.h`, `src/core/manager-dump.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/mount.h`, `src/core/namespace.h`, `src/core/path.h`, `src/core/scope.h`, `src/core/selinux-access.h`, `src/core/selinux-setup.h`, `src/core/service.h`, `src/core/show-status.h`, `src/core/slice.h`, `src/core/smack-setup.h`, `src/core/socket.h`, `src/core/swap.h`, `src/core/target.h`, `src/core/timer.h`, `src/core/transaction.h`, `src/core/unit-dependency-atom.h`, `src/core/unit-printf.h`, `src/core/unit-serialize.h`, `src/core/unit.h`, `src/core/varlink-cgroup.h`, `src/core/varlink-common.h`, `src/core/varlink-dynamic-user.h`, `src/core/varlink-manager.h`, `src/core/varlink-metrics.h`, `src/core/varlink-unit.h`, `src/core/varlink.h`

## src/core/crash-handler.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `freeze_or_exit_or_reboot` (function, line 24) `_noreturn_ void freeze_or_exit_or_reboot(void)`
  - `crash` (function, line 59) `_noreturn_ static void crash(int sig, siginfo_t *siginfo, void *context)`
  - `install_crash_handler` (function, line 196) `void install_crash_handler(void)`
  - `log_struct` (function, line 30) `log_struct(LOG_EMERG, LOG_MESSAGE("Exiting PID 1..."), LOG_MESSAGE_ID(SD_MESSAGE_CRASH_EXIT_STR));`
  - `_exit` (function, line 33) `_exit(EXIT_EXCEPTION);`
  - `log_notice` (function, line 37) `log_notice("Shutting down...");`
  - `log_struct_errno` (function, line 39) `log_struct_errno(LOG_EMERG, errno, LOG_MESSAGE("Failed to power off: %m"), LOG_MESSAGE_ID(SD_MESSAGE_CRASH_FAILED_STR));`
  - `sync` (function, line 56) `sync();`
  - `freeze` (function, line 57) `freeze();`
  - `block_dlopen` (function, line 74) `block_dlopen();`
  - `propagate_signal` (function, line 106) `propagate_signal(sig, siginfo);`
  - `assert_not_reached` (function, line 107) `assert_not_reached();`
  - `_cleanup_` (function, line 130) `_cleanup_(pidref_done) PidRef pidref = PIDREF_MAKE_FROM_PID(pid);`
  - `exit_status_to_string` (function, line 142) `exit_status_to_string(status.si_status, EXIT_STATUS_LIBC) : signal_to_string(status.si_status);`
  - `log_info` (function, line 187) `log_info("Spawned crash shell as PID "PID_FMT".", pid);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 215) `DEFINE_STRING_TABLE_LOOKUP(crash_action, CrashAction);`
- Depends on: `src/basic/constants.h`, `src/basic/dlfcn-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/raw-clone.h`, `src/basic/rlimit-util.h`, `src/basic/signal-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/virt.h`, `src/core/crash-handler.h`, `src/core/main.h`, `src/shared/exit-status.h`, `src/systemd/sd-messages.h`

## src/core/crash-handler.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CrashAction` (enum, line 6)
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 13) `DECLARE_STRING_TABLE_LOOKUP(crash_action, CrashAction);`
  - `freeze_or_exit_or_reboot` (function, line 15) `_noreturn_ void freeze_or_exit_or_reboot(void);`
  - `install_crash_handler` (function, line 17) `void install_crash_handler(void);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/crash-handler.c`, `src/core/main.c`, `src/core/main.h`

## src/core/dbus-automount.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_automount_set_transient_property` (function, line 20) `static int bus_automount_set_transient_property(
                Automount *a,
                co...`
  - `bus_automount_set_property` (function, line 50) `int bus_automount_set_property(
                Unit *u,
                const char *name,
      ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 8) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, automount_result, AutomountResult);`
  - `assert` (function, line 29) `assert(a);`
- Depends on: `src/basic/string-util.h`, `src/core/automount.h`, `src/core/dbus-automount.h`, `src/core/dbus-util.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-automount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_automount_set_property` (function, line 9) `int bus_automount_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_automount_vtable` (variable, line 7) `extern const sd_bus_vtable bus_automount_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/automount.c`, `src/core/dbus-automount.c`, `src/core/dbus.c`

## src/core/dbus-cgroup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_cgroup_mask` (function, line 33) `static int property_get_cgroup_mask(
                sd_bus *bus,
                const char *pat...`
  - `property_get_delegate_controllers` (function, line 64) `static int property_get_delegate_controllers(
                sd_bus *bus,
                const ...`
  - `property_get_cpuset` (function, line 84) `static int property_get_cpuset(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_io_device_weight` (function, line 104) `static int property_get_io_device_weight(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 123) `LIST_FOREACH(device_weights, w, c->io_device_weights)`
  - `property_get_io_device_limits` (function, line 132) `static int property_get_io_device_limits(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 151) `LIST_FOREACH(device_limits, l, c->io_device_limits)`
  - `property_get_io_device_latency` (function, line 166) `static int property_get_io_device_latency(
                sd_bus *bus,
                const cha...`
  - `LIST_FOREACH` (function, line 185) `LIST_FOREACH(device_latencies, l, c->io_device_latencies)`
  - `property_get_device_allow` (function, line 194) `static int property_get_device_allow(
                sd_bus *bus,
                const char *pa...`
  - `LIST_FOREACH` (function, line 213) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `property_get_ip_address_access` (function, line 222) `static int property_get_ip_address_access(
                sd_bus *bus,
                const cha...`
  - `SET_FOREACH` (function, line 239) `SET_FOREACH(i, *prefixes)`
  - `property_get_bpf_foreign_program` (function, line 265) `static int property_get_bpf_foreign_program(
                sd_bus *bus,
                const c...`
  - `LIST_FOREACH` (function, line 280) `LIST_FOREACH(programs, p, c->bpf_foreign_programs)`
  - `property_get_socket_bind` (function, line 291) `static int property_get_socket_bind(
                sd_bus *bus,
                const char *pat...`
  - `LIST_FOREACH` (function, line 307) `LIST_FOREACH(socket_bind_items, i, *items)`
  - `property_get_restrict_network_interfaces` (function, line 316) `static int property_get_restrict_network_interfaces(
                sd_bus *bus,
               ...`
  - `property_get_cgroup_nft_set` (function, line 346) `static int property_get_cgroup_nft_set(
                sd_bus *bus,
                const char *...`
  - `FOREACH_ARRAY` (function, line 365) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `bus_cgroup_set_transient_property` (function, line 454) `static int bus_cgroup_set_transient_property(
                Unit *u,
                CGroupCont...`
  - `bus_cgroup_set_boolean` (function, line 776) `static int bus_cgroup_set_boolean(
                Unit *u,
                const char *name,
   ...`
  - `bus_cgroup_set_cpu_weight` (function, line 922) `static int bus_cgroup_set_cpu_weight(
                Unit *u,
                const char *name,
...`
  - `bus_cgroup_set_tasks_max` (function, line 951) `static int bus_cgroup_set_tasks_max(
                Unit *u,
                const char *name,
 ...`
  - `bus_cgroup_set_tasks_max_scale` (function, line 987) `static int bus_cgroup_set_tasks_max_scale(
                Unit *u,
                const char *n...`
  - `bus_cgroup_set_property` (function, line 1020) `int bus_cgroup_set_property(
                Unit *u,
                CGroupContext *c,
         ...`
  - `LIST_FOREACH` (function, line 1247) `LIST_FOREACH(device_limits, b, c->io_device_limits)
                                        if (p...`
  - `LIST_FOREACH` (function, line 1333) `LIST_FOREACH(device_weights, b, c->io_device_weights)
                                        if ...`
  - `LIST_FOREACH` (function, line 1407) `LIST_FOREACH(device_latencies, b, c->io_device_latencies)
                                       ...`
  - `LIST_FOREACH` (function, line 1830) `else
                                LIST_FOREACH(socket_bind_items, item, *list)`
  - `STRV_FOREACH` (function, line 1880) `STRV_FOREACH(s, l)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 24) `BUS_DEFINE_PROPERTY_GET(bus_property_get_tasks_max, "t", CGroupTasksMax, cgroup_tasks_max_resolve);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 27) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_cgroup_device_policy, cgroup_device_policy, CGroupDevicePolicy);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 31) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_blockio_ast, "a(st)", 0);`
  - `assert` (function, line 45) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 61) `return sd_bus_message_close_container(reply);`
  - `sd_bus_message_append_array` (function, line 102) `return sd_bus_message_append_array(reply, 'y', array, allocated);`
  - `unit_write_settingf` (function, line 485) `unit_write_settingf(u, flags, name, "Delegate=%s", yes_no(b));`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 617) `unit_invalidate_cgroup_bpf_firewall(u);`
  - `fputs` (function, line 623) `fputs(name, f);`
  - `unit_write_setting` (function, line 633) `unit_write_setting(u, flags, name, buf);`
  - `log_full` (function, line 638) `log_full(warned ? LOG_DEBUG : LOG_WARNING, "Transient unit %s configures an IP firewall with BPF, but the local system does not support BPF/cgroup firewalling with multiple filters.\n" "Starting this `
  - `unit_invalidate_cgroup` (function, line 796) `unit_invalidate_cgroup(u, mask);`
  - `assert_se` (function, line 904) `assert_se(endswith(name, "Scale"));`
  - `assert_not_reached` (function, line 1220) `else assert_not_reached();`
  - `cpu_set_done_and_replace` (function, line 1222) `cpu_set_done_and_replace(*set, new_set);`
  - `free` (function, line 1263) `free(a);`
  - `LIST_APPEND` (function, line 1269) `LIST_APPEND(device_limits, c->io_device_limits, a);`
  - `fprintf` (function, line 1299) `fprintf(f, "%s=\n", name);`
  - `LIST_PREPEND` (function, line 1797) `LIST_PREPEND(socket_bind_items, *list, TAKE_PTR(item));`
  - `cgroup_context_dump_socket_bind_item` (function, line 1833) `cgroup_context_dump_socket_bind_item(item, f);`
  - `fputc` (function, line 1834) `fputc('\n', f);`
  - `sd_bus_error_setf` (function, line 1952) `return sd_bus_error_setf(reterr_error, SD_BUS_ERROR_INVALID_ARGS, "Invalid NFT table name %s.", strna(esc));`
  - `nft_set_context_clear` (function, line 1987) `nft_set_context_clear(&c->nft_set_context);`
  - `BUS_DEFINE_SET_CGROUP_WEIGHT` (macro, line 802) `#define BUS_DEFINE_SET_CGROUP_WEIGHT(function, mask, check, val)`
  - `BUS_DEFINE_SET_CGROUP_LIMIT` (macro, line 839) `#define BUS_DEFINE_SET_CGROUP_LIMIT(function, mask, scale, minimum)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/escape.h`, `src/basic/limits-util.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/cgroup.h`, `src/core/dbus-cgroup.h`, `src/core/manager.h`, `src/core/varlink.h`, `src/shared/bpf-program.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/in-addr-prefix-util.h`

## src/core/dbus-cgroup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_tasks_max` (function, line 9) `int bus_property_get_tasks_max( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_cgroup_pressure_watch` (function, line 18) `int bus_property_get_cgroup_pressure_watch( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_cgroup_set_property` (function, line 26) `int bus_cgroup_set_property( Unit *u, CGroupContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_cgroup_vtable` (variable, line 7) `extern const sd_bus_vtable bus_cgroup_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-cgroup.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-swap.c`, `src/core/dbus.c`

## src/core/dbus-device.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/core/dbus-device.h`, `src/core/device.h`

## src/core/dbus-device.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_device_vtable` (variable, line 5) `extern const sd_bus_vtable bus_device_vtable[];`
- Depends on: `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-device.c`, `src/core/dbus.c`

## src/core/dbus-execute.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_environment_files` (function, line 82) `static int property_get_environment_files(
                sd_bus *bus,
                const cha...`
  - `STRV_FOREACH` (function, line 101) `STRV_FOREACH(j, c->environment_files)`
  - `property_get_cpu_affinity` (function, line 112) `static int property_get_cpu_affinity(
                sd_bus *bus,
                const char *pa...`
  - `property_get_numa_mask` (function, line 142) `static int property_get_numa_mask(
                sd_bus *bus,
                const char *path,...`
  - `property_get_numa_policy` (function, line 163) `static int property_get_numa_policy(
                sd_bus *bus,
                const char *pat...`
  - `property_get_syscall_filter` (function, line 182) `static int property_get_syscall_filter(
                sd_bus *bus,
                const char *...`
  - `property_get_syscall_log` (function, line 217) `static int property_get_syscall_log(
                sd_bus *bus,
                const char *pat...`
  - `property_get_syscall_archs` (function, line 252) `static int property_get_syscall_archs(
                sd_bus *bus,
                const char *p...`
  - `property_get_selinux_context` (function, line 279) `static int property_get_selinux_context(
                sd_bus *bus,
                const char ...`
  - `property_get_apparmor_profile` (function, line 296) `static int property_get_apparmor_profile(
                sd_bus *bus,
                const char...`
  - `property_get_smack_process_label` (function, line 313) `static int property_get_smack_process_label(
                sd_bus *bus,
                const c...`
  - `property_get_address_families` (function, line 330) `static int property_get_address_families(
                sd_bus *bus,
                const char...`
  - `property_get_working_directory` (function, line 365) `static int property_get_working_directory(
                sd_bus *bus,
                const cha...`
  - `property_get_stdio_fdname` (function, line 391) `static int property_get_stdio_fdname(
                sd_bus *bus,
                const char *pa...`
  - `property_get_input_data` (function, line 419) `static int property_get_input_data(
                sd_bus *bus,
                const char *path...`
  - `property_get_restrict_filesystems` (function, line 437) `static int property_get_restrict_filesystems(
                sd_bus *bus,
                const ...`
  - `property_get_bind_paths` (function, line 472) `static int property_get_bind_paths(
                sd_bus *bus,
                const char *path...`
  - `FOREACH_ARRAY` (function, line 495) `FOREACH_ARRAY(i, c->bind_mounts, c->n_bind_mounts)`
  - `property_get_temporary_filesystems` (function, line 512) `static int property_get_temporary_filesystems(
                sd_bus *bus,
                const...`
  - `FOREACH_ARRAY` (function, line 532) `FOREACH_ARRAY(t, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `property_get_log_extra_fields` (function, line 544) `static int property_get_log_extra_fields(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 564) `FOREACH_ARRAY(i, c->log_extra_fields, c->n_log_extra_fields)`
  - `sd_bus_message_append_log_filter_patterns` (function, line 573) `static int sd_bus_message_append_log_filter_patterns(sd_bus_message *reply, Set *patterns, bool i...`
  - `SET_FOREACH` (function, line 579) `SET_FOREACH(pattern, patterns)`
  - `property_get_log_filter_patterns` (function, line 588) `static int property_get_log_filter_patterns(
                sd_bus *bus,
                const c...`
  - `property_get_set_credential` (function, line 620) `static int property_get_set_credential(
                sd_bus *bus,
                const char *...`
  - `HASHMAP_FOREACH` (function, line 641) `HASHMAP_FOREACH(sc, c->set_credentials)`
  - `property_get_load_credential` (function, line 666) `static int property_get_load_credential(
                sd_bus *bus,
                const char ...`
  - `HASHMAP_FOREACH` (function, line 687) `HASHMAP_FOREACH(lc, c->load_credentials)`
  - `property_get_import_credential` (function, line 700) `static int property_get_import_credential(
                sd_bus *bus,
                const cha...`
  - `ORDERED_SET_FOREACH` (function, line 721) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `property_get_import_credential_ex` (function, line 730) `static int property_get_import_credential_ex(
                sd_bus *bus,
                const ...`
  - `ORDERED_SET_FOREACH` (function, line 751) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `property_get_root_hash` (function, line 760) `static int property_get_root_hash(
                sd_bus *bus,
                const char *path,...`
  - `property_get_root_hash_sig` (function, line 778) `static int property_get_root_hash_sig(
                sd_bus *bus,
                const char *p...`
  - `bus_append_mount_options` (function, line 796) `static int bus_append_mount_options(
                sd_bus_message *reply,
                const...`
  - `property_get_root_image_options` (function, line 823) `static int property_get_root_image_options(
                sd_bus *bus,
                const ch...`
  - `property_get_mount_images` (function, line 841) `static int property_get_mount_images(
                sd_bus *bus,
                const char *pa...`
  - `FOREACH_ARRAY` (function, line 861) `FOREACH_ARRAY(i, c->mount_images, c->n_mount_images)`
  - `property_get_extension_images` (function, line 886) `static int property_get_extension_images(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 906) `FOREACH_ARRAY(i, c->extension_images, c->n_extension_images)`
  - `property_get_exec_dir` (function, line 930) `static int property_get_exec_dir(
                sd_bus *bus,
                const char *path,
...`
  - `FOREACH_ARRAY` (function, line 950) `FOREACH_ARRAY(i, d->items, d->n_items)`
  - `property_get_exec_dir_symlink` (function, line 959) `static int property_get_exec_dir_symlink(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 979) `FOREACH_ARRAY(i, d->items, d->n_items)
                if (strv_isempty(i->symlinks))`
  - `STRV_FOREACH` (function, line 988) `STRV_FOREACH(dst, i->symlinks)`
  - `property_get_exec_quota` (function, line 996) `static int property_get_exec_quota(sd_bus *bus,
                const char *path,
               ...`
  - `property_get_image_policy` (function, line 1012) `static int property_get_image_policy(
                sd_bus *bus,
                const char *pa...`
  - `property_get_private_tmp` (function, line 1036) `static int property_get_private_tmp(
                sd_bus *bus,
                const char *pat...`
  - `property_get_private_users` (function, line 1051) `static int property_get_private_users(
                sd_bus *bus,
                const char *p...`
  - `property_get_protect_control_groups` (function, line 1066) `static int property_get_protect_control_groups(
                sd_bus *bus,
                cons...`
  - `property_get_protect_hostname` (function, line 1081) `static int property_get_protect_hostname(
                sd_bus *bus,
                const char...`
  - `property_get_protect_hostname_ex` (function, line 1096) `static int property_get_protect_hostname_ex(
                sd_bus *bus,
                const c...`
  - `property_get_unsigned_as_uint16` (function, line 1110) `static int property_get_unsigned_as_uint16(
                sd_bus *bus,
                const ch...`
  - `property_get_bpf_delegate_commands` (function, line 1127) `static int property_get_bpf_delegate_commands(
                sd_bus *bus,
                const...`
  - `property_get_bpf_delegate_maps` (function, line 1148) `static int property_get_bpf_delegate_maps(
                sd_bus *bus,
                const cha...`
  - `property_get_bpf_delegate_programs` (function, line 1169) `static int property_get_bpf_delegate_programs(
                sd_bus *bus,
                const...`
  - `property_get_bpf_delegate_attachments` (function, line 1190) `static int property_get_bpf_delegate_attachments(
                sd_bus *bus,
                co...`
  - `property_get_quota_usage` (function, line 1419) `static int property_get_quota_usage(
                sd_bus *bus,
                const char *pat...`
  - `append_exec_command` (function, line 1473) `static int append_exec_command(sd_bus_message *reply, ExecCommand *c)`
  - `append_exec_ex_command` (function, line 1509) `static int append_exec_ex_command(sd_bus_message *reply, ExecCommand *c)`
  - `bus_property_get_exec_command` (function, line 1553) `int bus_property_get_exec_command(
                sd_bus *bus,
                const char *path,...`
  - `bus_property_get_exec_command_list` (function, line 1579) `int bus_property_get_exec_command_list(
                sd_bus *bus,
                const char *...`
  - `LIST_FOREACH` (function, line 1598) `LIST_FOREACH(command, c, exec_command)`
  - `bus_property_get_exec_ex_command_list` (function, line 1607) `int bus_property_get_exec_ex_command_list(
                sd_bus *bus,
                const cha...`
  - `LIST_FOREACH` (function, line 1626) `LIST_FOREACH(command, c, exec_command)`
  - `exec_command_flags_to_exec_chars` (function, line 1635) `static char* exec_command_flags_to_exec_chars(ExecCommandFlags flags)`
  - `bus_set_transient_exec_command` (function, line 1643) `int bus_set_transient_exec_command(
                Unit *u,
                const char *name,
  ...`
  - `LIST_FOREACH` (function, line 1767) `LIST_FOREACH(command, c, *exec_command)`
  - `parse_personality` (function, line 1806) `static int parse_personality(const char *s, unsigned long *p)`
  - `mount_propagation_flag_to_string_with_check` (function, line 1819) `static const char* mount_propagation_flag_to_string_with_check(unsigned long n)`
  - `bus_exec_context_set_transient_property` (function, line 1852) `int bus_exec_context_set_transient_property(
                Unit *u,
                ExecContext...`
  - `STRV_FOREACH` (function, line 2470) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 2891) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 2963) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 3052) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 3567) `STRV_FOREACH(i, c->environment_files)`
  - `STRV_FOREACH` (function, line 3679) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 3761) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 3785) `STRV_FOREACH(source, l)`
  - `FOREACH_ARRAY` (function, line 4140) `FOREACH_ARRAY(i, mount_images, n_mount_images)`
  - `FOREACH_ARRAY` (function, line 4233) `FOREACH_ARRAY(i, extension_images, n_extension_images)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 49) `BUS_DEFINE_PROPERTY_GET_ENUM(bus_property_get_exec_output, exec_output, ExecOutput);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 62) `static BUS_DEFINE_PROPERTY_GET(property_get_ioprio, "i", ExecContext, exec_context_get_effective_ioprio);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 65) `static BUS_DEFINE_PROPERTY_GET2(property_get_ioprio_class, "i", ExecContext, exec_context_get_effective_ioprio, ioprio_prio_class);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 67) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_empty_string, "s", NULL);`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 68) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_private_tmp_ex, "s", PrivateTmp, private_tmp_to_string);`
  - `assert` (function, line 94) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 109) `return sd_bus_message_close_container(reply);`
  - `sd_bus_message_append_array` (function, line 139) `return sd_bus_message_append_array(reply, 'y', array, allocated);`
  - `sd_bus_message_append_basic` (function, line 179) `return sd_bus_message_append_basic(reply, 'i', &policy);`
  - `sd_bus_message_append` (function, line 293) `return sd_bus_message_append(reply, "(bs)", c->selinux_context_ignore, c->selinux_context);`
  - `partition_designator_to_string` (function, line 815) `partition_designator_to_string(i), options->options[i]);`
  - `assert_not_reached` (function, line 1444) `else assert_not_reached();`
  - `strjoin` (function, line 1637) `return strjoin(FLAGS_SET(flags, EXEC_COMMAND_IGNORE_FAILURE) ? "-" : "", FLAGS_SET(flags, EXEC_COMMAND_NO_ENV_EXPAND) ? ":" : "", FLAGS_SET(flags, EXEC_COMMAND_FULLY_PRIVILEGED) ? "+" : "", FLAGS_SET(`
  - `exec_command_append_list` (function, line 1741) `exec_command_append_list(exec_command, TAKE_PTR(c));`
  - `fprintf` (function, line 1765) `fprintf(f, "%s=\n", written_name);`
  - `unit_write_setting` (function, line 1800) `unit_write_setting(u, flags, written_name, buf);`
  - `mount_propagation_flag_to_string` (function, line 1823) `return mount_propagation_flag_to_string(n);`
  - `BUS_DEFINE_SET_TRANSIENT` (function, line 1826) `static BUS_DEFINE_SET_TRANSIENT(nsec, "t", uint64_t, nsec_t, NSEC_FMT);`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (function, line 1828) `static BUS_DEFINE_SET_TRANSIENT_IS_VALID(log_level, "i", int32_t, int, "%" PRIi32, log_level_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 1832) `static BUS_DEFINE_SET_TRANSIENT_PARSE(std_input, ExecInput, exec_input_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE_PTR` (function, line 1841) `static BUS_DEFINE_SET_TRANSIENT_PARSE_PTR(bpf_delegate_commands, uint64_t, bpf_delegate_commands_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (function, line 1848) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(secure_bits, "i", int32_t, int, "%" PRIi32, secure_bits_to_string_alloc_with_check);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 1851) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(mount_propagation_flag, "t", uint64_t, unsigned long, "%" PRIu64, mount_propagation_flag_to_string_with_check);`
  - `free_and_replace` (function, line 1908) `free_and_replace(c->root_image_options->options[j], options->options[j]);`
  - `unit_write_settingf` (function, line 1910) `unit_write_settingf( u, flags|UNIT_ESCAPE_SPECIFIERS, name, "%s=%s", name, format_str);`
  - `iovec_done` (function, line 1935) `iovec_done(&c->root_hash);`
  - `bus_set_transient_path` (function, line 1960) `return bus_set_transient_path(u, "RootHash", &c->root_hash_path, message, flags, reterr_error);`
  - `private_tmp_to_string` (function, line 2137) `private_tmp_to_string(c->private_tmp));`
  - `private_users_to_string` (function, line 2172) `private_users_to_string(c->private_users));`
  - `protect_control_groups_to_string` (function, line 2208) `protect_control_groups_to_string(c->protect_control_groups));`
  - `protect_hostname_to_string` (function, line 2272) `protect_hostname_to_string(c->protect_hostname), c->private_hostname ? ":" : "", strempty(c->private_hostname));`
  - `TAKE_PTR` (function, line 2817) `TAKE_PTR(copy);`
  - `exec_context_free_log_extra_fields` (function, line 2828) `exec_context_free_log_extra_fields(c);`
  - `set_remove` (function, line 3065) `set_remove(c->address_families, INT_TO_PTR(af));`
  - `cpu_set_done` (function, line 3095) `cpu_set_done(cpuset);`
  - `cpu_set_add_set` (function, line 3105) `* cpu_set_add_set(), because we don't want to care if the existing size we * got over dbus is appropriate. */ r = cpu_set_add_set(cpuset, &set);`
  - `memcpy` (function, line 3439) `memcpy((uint8_t*) q + c->stdin_data_size, p, sz);`
  - `strv_free_and_replace` (function, line 3477) `strv_free_and_replace(c->environment, e);`
  - `fputs` (function, line 3565) `fputs("EnvironmentFile=\n", f);`
  - `path_simplify` (function, line 3688) `path_simplify(i + offset);`
  - `assert_se` (function, line 3776) `assert_se((i = exec_directory_type_from_string(name)) >= 0);`
  - `exec_directory_done` (function, line 3781) `exec_directory_done(d);`
  - `exec_directory_sort` (function, line 3791) `exec_directory_sort(d);`
  - `bind_mount_free_many` (function, line 3929) `bind_mount_free_many(c->bind_mounts, c->n_bind_mounts);`
  - `temporary_filesystem_free_many` (function, line 3974) `temporary_filesystem_free_many(c->temporary_filesystems, c->n_temporary_filesystems);`
  - `CLEANUP_ARRAY` (function, line 4057) `CLEANUP_ARRAY(mount_images, n_mount_images, mount_image_free_many);`
  - `mount_image_free_many` (function, line 4130) `mount_image_free_many(c->mount_images, c->n_mount_images);`
  - `image_policy_free` (function, line 4342) `image_policy_free(*pp);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/iovec-util.h`, `src/basic/memstream-util.h`, `src/basic/mountpoint-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/core/bpf-restrict-fs.h`, `src/core/dbus-execute.h`, `src/core/dbus-util.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/namespace.h`, `src/core/unit.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/cpu-set-util.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/ioprio-util.h`, `src/shared/nsflags.h`, `src/shared/pcre2-util.h`, `src/shared/seccomp-util.h`, `src/shared/securebits-util.h`, `src/shared/specifier.h`

## src/core/dbus-execute.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_exec_output` (function, line 28) `int bus_property_get_exec_output( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_command` (function, line 37) `int bus_property_get_exec_command( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_command_list` (function, line 45) `int bus_property_get_exec_command_list( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_ex_command_list` (function, line 53) `int bus_property_get_exec_ex_command_list( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_preserve_mode` (function, line 61) `int bus_property_get_exec_preserve_mode( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_exec_context_set_transient_property` (function, line 69) `int bus_exec_context_set_transient_property( Unit *u, ExecContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_exec_command` (function, line 77) `int bus_set_transient_exec_command( Unit *u, const char *name, ExecCommand **exec_command, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_exec_preserve_mode` (function, line 84) `int bus_set_transient_exec_preserve_mode( Unit *u, const char *name, ExecPreserveMode *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_exec_vtable` (variable, line 25) `extern const sd_bus_vtable bus_exec_vtable[];`
  - `bus_unit_exec_vtable` (variable, line 27) `extern const sd_bus_vtable bus_unit_exec_vtable[];`
  - `BUS_EXEC_STATUS_VTABLE` (macro, line 8) `#define BUS_EXEC_STATUS_VTABLE(prefix, offset, flags)`
  - `BUS_EXEC_COMMAND_VTABLE` (macro, line 16) `#define BUS_EXEC_COMMAND_VTABLE(name, offset, flags)`
  - `BUS_EXEC_COMMAND_LIST_VTABLE` (macro, line 19) `#define BUS_EXEC_COMMAND_LIST_VTABLE(name, offset, flags)`
  - `BUS_EXEC_EX_COMMAND_LIST_VTABLE` (macro, line 22) `#define BUS_EXEC_EX_COMMAND_LIST_VTABLE(name, offset, flags)`
- Depends on: `src/core/core-forward.h`, `src/shared/bus-get-properties.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-swap.c`, `src/core/dbus.c`

## src/core/dbus-job.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_unit` (function, line 22) `static int property_get_unit(
                sd_bus *bus,
                const char *path,
    ...`
  - `bus_job_method_cancel` (function, line 44) `int bus_job_method_cancel(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_job_method_get_waiting_jobs` (function, line 70) `int bus_job_method_get_waiting_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `FOREACH_ARRAY` (function, line 91) `FOREACH_ARRAY(i, list, n)`
  - `bus_job_find` (function, line 144) `static int bus_job_find(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
  - `bus_job_enumerate` (function, line 162) `static int bus_job_enumerate(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus...`
  - `HASHMAP_FOREACH` (function, line 172) `HASHMAP_FOREACH(j, m->jobs)`
  - `send_new_signal` (function, line 194) `static int send_new_signal(sd_bus *bus, void *userdata)`
  - `send_changed_signal` (function, line 222) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_job_send_change_signal` (function, line 235) `void bus_job_send_change_signal(Job *j)`
  - `bus_job_send_pending_change_signal` (function, line 258) `void bus_job_send_pending_change_signal(Job *j, bool including_new)`
  - `send_removed_signal` (function, line 273) `static int send_removed_signal(sd_bus *bus, void *userdata)`
  - `bus_job_send_removed_signal` (function, line 301) `void bus_job_send_removed_signal(Job *j)`
  - `bus_job_track_handler` (function, line 317) `static int bus_job_track_handler(sd_bus_track *t, void *userdata)`
  - `bus_job_allocate_bus_track` (function, line 329) `static int bus_job_allocate_bus_track(Job *j)`
  - `bus_job_coldplug_bus_track` (function, line 339) `int bus_job_coldplug_bus_track(Job *j)`
  - `bus_job_track_sender` (function, line 360) `int bus_job_track_sender(Job *j, sd_bus_message *m)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 19) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, job_type, JobType);`
  - `assert` (function, line 34) `assert(bus);`
  - `sd_bus_message_append` (function, line 41) `return sd_bus_message_append(reply, "(so)", j->unit->id, p);`
  - `job_finish_and_invalidate` (function, line 65) `job_finish_and_invalidate(j, JOB_CANCELED, true, false);`
  - `sd_bus_reply_method_return` (function, line 67) `return sd_bus_reply_method_return(message, NULL);`
  - `job_type_to_string` (function, line 107) `job_type_to_string(job->type), job_state_to_string(job->state), job_path, unit_path);`
  - `sd_bus_message_send` (function, line 118) `return sd_bus_message_send(reply);`
  - `sd_bus_send` (function, line 219) `return sd_bus_send(bus, m, NULL);`
  - `sd_bus_emit_properties_changed` (function, line 232) `return sd_bus_emit_properties_changed(bus, p, "org.freedesktop.systemd1.Job", "State", NULL);`
  - `bus_unit_send_pending_change_signal` (function, line 242) `bus_unit_send_pending_change_signal(j->unit, true);`
  - `LIST_REMOVE` (function, line 245) `LIST_REMOVE(dbus_queue, j->manager->dbus_job_queue, j);`
  - `job_add_to_gc_queue` (function, line 249) `job_add_to_gc_queue(j);`
  - `sd_bus_track_new` (function, line 336) `return sd_bus_track_new(j->manager->api_bus, &j->bus_track, bus_job_track_handler, j);`
  - `bus_track_add_name_many` (function, line 357) `return bus_track_add_name_many(j->bus_track, deserialized_clients);`
  - `sd_bus_track_add_sender` (function, line 375) `return sd_bus_track_add_sender(j->bus_track, m);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/core/dbus-job.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/job.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/core/dbus-job.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_job_method_cancel` (function, line 10) `int bus_job_method_cancel(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_job_method_get_waiting_jobs` (function, line 12) `int bus_job_method_get_waiting_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_job_send_change_signal` (function, line 13) `void bus_job_send_change_signal(Job *j);`
  - `bus_job_send_pending_change_signal` (function, line 15) `void bus_job_send_pending_change_signal(Job *j, bool including_new);`
  - `bus_job_send_removed_signal` (function, line 16) `void bus_job_send_removed_signal(Job *j);`
  - `bus_job_coldplug_bus_track` (function, line 17) `int bus_job_coldplug_bus_track(Job *j);`
  - `bus_job_track_sender` (function, line 19) `int bus_job_track_sender(Job *j, sd_bus_message *m);`
  - `bus_job_vtable` (variable, line 7) `extern const sd_bus_vtable bus_job_vtable[];`
  - `job_object` (variable, line 9) `extern const BusObjectImplementation job_object;`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/job.c`, `src/core/manager.c`, `src/core/varlink-unit.c`

## src/core/dbus-kill.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_restart_kill_signal` (function, line 11) `static int property_get_restart_kill_signal(
                sd_bus *bus,
                const c...`
  - `bus_kill_context_set_transient_property` (function, line 44) `int bus_kill_context_set_transient_property(
                Unit *u,
                KillContext...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 9) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_kill_mode, kill_mode, KillMode);`
  - `sd_bus_message_append_basic` (function, line 24) `return sd_bus_message_append_basic(reply, 'i', &s);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 38) `static BUS_DEFINE_SET_TRANSIENT_PARSE(kill_mode, KillMode, kill_mode_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 40) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(kill_signal, "i", int32_t, int, "%" PRIi32, signal_to_string_with_check);`
  - `assert` (function, line 52) `assert(u);`
- Depends on: `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/core/dbus-kill.h`, `src/core/dbus-util.h`, `src/core/kill.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-kill.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_kill_context_set_transient_property` (function, line 9) `int bus_kill_context_set_transient_property( Unit *u, KillContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_kill_vtable` (variable, line 7) `extern const sd_bus_vtable bus_kill_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-kill.c`, `src/core/dbus-mount.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus.c`

## src/core/dbus-manager.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GenericUnitOperationFlags` (enum, line 794)
  - `unit_file_bools_to_flags` (function, line 56) `static UnitFileFlags unit_file_bools_to_flags(bool runtime, bool force)`
  - `property_get_virtualization` (function, line 77) `static int property_get_virtualization(
                sd_bus *bus,
                const char *...`
  - `property_get_confidential_virtualization` (function, line 103) `static int property_get_confidential_virtualization(
                sd_bus *bus,
               ...`
  - `property_get_tainted` (function, line 124) `static int property_get_tainted(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_set_log_target` (function, line 143) `static int property_set_log_target(
                sd_bus *bus,
                const char *path...`
  - `property_set_log_level` (function, line 178) `static int property_set_log_level(
                sd_bus *bus,
                const char *path,...`
  - `property_get_environment` (function, line 213) `static int property_get_environment(
                sd_bus *bus,
                const char *pat...`
  - `property_get_show_status` (function, line 236) `static int property_get_show_status(
                sd_bus *bus,
                const char *pat...`
  - `property_get_runtime_watchdog` (function, line 253) `static int property_get_runtime_watchdog(
                sd_bus *bus,
                const char...`
  - `property_get_pretimeout_watchdog` (function, line 270) `static int property_get_pretimeout_watchdog(
                sd_bus *bus,
                const c...`
  - `property_get_pretimeout_watchdog_governor` (function, line 287) `static int property_get_pretimeout_watchdog_governor(
                sd_bus *bus,
              ...`
  - `property_get_reboot_watchdog` (function, line 304) `static int property_get_reboot_watchdog(
                sd_bus *bus,
                const char ...`
  - `property_get_kexec_watchdog` (function, line 321) `static int property_get_kexec_watchdog(
                sd_bus *bus,
                const char *...`
  - `property_set_watchdog` (function, line 338) `static int property_set_watchdog(Manager *m, WatchdogType type, sd_bus_message *value)`
  - `property_set_runtime_watchdog` (function, line 355) `static int property_set_runtime_watchdog(
                sd_bus *bus,
                const char...`
  - `property_set_pretimeout_watchdog` (function, line 367) `static int property_set_pretimeout_watchdog(
                sd_bus *bus,
                const c...`
  - `property_set_pretimeout_watchdog_governor` (function, line 379) `static int property_set_pretimeout_watchdog_governor(
                sd_bus *bus,
              ...`
  - `property_set_reboot_watchdog` (function, line 401) `static int property_set_reboot_watchdog(
                sd_bus *bus,
                const char ...`
  - `property_set_kexec_watchdog` (function, line 413) `static int property_set_kexec_watchdog(
                sd_bus *bus,
                const char *...`
  - `property_get_oom_score_adjust` (function, line 430) `static int property_get_oom_score_adjust(
                sd_bus *bus,
                const char...`
  - `property_get_transactions_with_cycle` (function, line 457) `static int property_get_transactions_with_cycle(
                sd_bus *bus,
                con...`
  - `SET_FOREACH` (function, line 478) `SET_FOREACH(id, m->transactions_with_cycle)`
  - `bus_get_unit_by_name` (function, line 486) `static int bus_get_unit_by_name(Manager *m, sd_bus_message *message, const char *name, Unit **ret...`
  - `bus_load_unit_by_name` (function, line 517) `static int bus_load_unit_by_name(Manager *m, sd_bus_message *message, const char *name, Unit **re...`
  - `reply_unit_path` (function, line 530) `static int reply_unit_path(Unit *u, sd_bus_message *message, sd_bus_error *reterr_error)`
  - `method_get_unit` (function, line 548) `static int method_get_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_get_unit_by_pid` (function, line 569) `static int method_get_unit_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_get_unit_by_invocation_id` (function, line 599) `static int method_get_unit_by_invocation_id(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_by_control_group` (function, line 644) `static int method_get_unit_by_control_group(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_by_pidfd` (function, line 669) `static int method_get_unit_by_pidfd(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_load_unit` (function, line 725) `static int method_load_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_start_unit_generic` (function, line 746) `static int method_start_unit_generic(sd_bus_message *message, Manager *m, JobType job_type, bool ...`
  - `method_start_unit` (function, line 765) `static int method_start_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_stop_unit` (function, line 769) `static int method_stop_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reload_unit` (function, line 773) `static int method_reload_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_restart_unit` (function, line 777) `static int method_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_try_restart_unit` (function, line 781) `static int method_try_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_reload_or_restart_unit` (function, line 785) `static int method_reload_or_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *r...`
  - `method_reload_or_try_restart_unit` (function, line 789) `static int method_reload_or_try_restart_unit(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_generic_unit_operation` (function, line 798) `static int method_generic_unit_operation(
                sd_bus_message *message,
              ...`
  - `method_enqueue_unit_job` (function, line 842) `static int method_enqueue_unit_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_start_unit_replace` (function, line 847) `static int method_start_unit_replace(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_kill_unit` (function, line 868) `static int method_kill_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_kill_unit_subgroup` (function, line 874) `static int method_kill_unit_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_clean_unit` (function, line 880) `static int method_clean_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_freeze_unit` (function, line 886) `static int method_freeze_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_thaw_unit` (function, line 891) `static int method_thaw_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reset_failed_unit` (function, line 896) `static int method_reset_failed_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_set_unit_properties` (function, line 902) `static int method_set_unit_properties(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_bind_mount_unit` (function, line 907) `static int method_bind_mount_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_mount_image_unit` (function, line 912) `static int method_mount_image_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_ref_unit` (function, line 917) `static int method_ref_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_unref_unit` (function, line 922) `static int method_unref_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `reply_unit_info` (function, line 928) `static int reply_unit_info(sd_bus_message *reply, Unit *u)`
  - `method_list_units_by_names` (function, line 958) `static int method_list_units_by_names(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `STRV_FOREACH` (function, line 978) `STRV_FOREACH(unit, units)`
  - `method_get_unit_processes` (function, line 1000) `static int method_get_unit_processes(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_attach_processes_to_unit` (function, line 1007) `static int method_attach_processes_to_unit(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `method_remove_subgroup_from_unit` (function, line 1014) `static int method_remove_subgroup_from_unit(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `transient_unit_from_message` (function, line 1020) `static int transient_unit_from_message(
                Manager *m,
                sd_bus_messag...`
  - `transient_aux_units_from_message` (function, line 1081) `static int transient_aux_units_from_message(
                Manager *m,
                sd_bus_m...`
  - `method_start_transient_unit` (function, line 1120) `static int method_start_transient_unit(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `method_get_job` (function, line 1165) `static int method_get_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_cancel_job` (function, line 1195) `static int method_cancel_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_clear_jobs` (function, line 1214) `static int method_clear_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reset_failed` (function, line 1235) `static int method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `list_units_filtered` (function, line 1256) `static int list_units_filtered(sd_bus_message *message, void *userdata, sd_bus_error *reterr_erro...`
  - `HASHMAP_FOREACH_KEY` (function, line 1279) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `method_list_units` (function, line 1298) `static int method_list_units(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_list_units_filtered` (function, line 1302) `static int method_list_units_filtered(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_list_units_by_patterns` (function, line 1313) `static int method_list_units_by_patterns(sd_bus_message *message, void *userdata, sd_bus_error *r...`
  - `method_list_jobs` (function, line 1329) `static int method_list_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `HASHMAP_FOREACH` (function, line 1351) `HASHMAP_FOREACH(j, m->jobs)`
  - `method_subscribe` (function, line 1381) `static int method_subscribe(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_unsubscribe` (function, line 1414) `static int method_unsubscribe(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `dump_impl` (function, line 1437) `static int dump_impl(
                sd_bus_message *message,
                void *userdata,
  ...`
  - `reply_dump` (function, line 1493) `static int reply_dump(sd_bus_message *message, char *dump)`
  - `method_dump` (function, line 1497) `static int method_dump(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `reply_dump_by_fd` (function, line 1501) `static int reply_dump_by_fd(sd_bus_message *message, char *dump)`
  - `method_dump_by_fd` (function, line 1511) `static int method_dump_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `dump_units_matching_patterns` (function, line 1515) `static int dump_units_matching_patterns(
                sd_bus_message *message,
               ...`
  - `method_dump_units_matching_patterns` (function, line 1530) `static int method_dump_units_matching_patterns(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `method_dump_units_matching_patterns_by_fd` (function, line 1534) `static int method_dump_units_matching_patterns_by_fd(sd_bus_message *message, void *userdata, sd_...`
  - `method_refuse_snapshot` (function, line 1538) `static int method_refuse_snapshot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `log_caller` (function, line 1542) `static void log_caller(sd_bus_message *message, Manager *manager, const char *method)`
  - `method_reload` (function, line 1560) `static int method_reload(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reexecute` (function, line 1603) `static int method_reexecute(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_exit` (function, line 1637) `static int method_exit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reboot` (function, line 1659) `static int method_reboot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_soft_reboot` (function, line 1680) `static int method_soft_reboot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_poweroff` (function, line 1722) `static int method_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_halt` (function, line 1743) `static int method_halt(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_kexec` (function, line 1764) `static int method_kexec(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_switch_root` (function, line 1785) `static int method_switch_root(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_set_environment` (function, line 1879) `static int method_set_environment(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_unset_environment` (function, line 1909) `static int method_unset_environment(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_unset_and_set_environment` (function, line 1941) `static int method_unset_and_set_environment(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_set_exit_code` (function, line 1980) `static int method_set_exit_code(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_lookup_dynamic_user_by_name` (function, line 2000) `static int method_lookup_dynamic_user_by_name(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_lookup_dynamic_user_by_uid` (function, line 2029) `static int method_lookup_dynamic_user_by_uid(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_get_dynamic_users` (function, line 2059) `static int method_get_dynamic_users(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `HASHMAP_FOREACH` (function, line 2081) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `method_enqueue_marked_jobs` (function, line 2103) `static int method_enqueue_marked_jobs(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `HASHMAP_FOREACH_KEY` (function, line 2134) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `list_unit_files_by_patterns` (function, line 2180) `static int list_unit_files_by_patterns(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `HASHMAP_FOREACH` (function, line 2208) `HASHMAP_FOREACH(item, h)`
  - `method_list_unit_files` (function, line 2220) `static int method_list_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_list_unit_files_by_patterns` (function, line 2224) `static int method_list_unit_files_by_patterns(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_get_unit_file_state` (function, line 2240) `static int method_get_unit_file_state(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_get_default_target` (function, line 2265) `static int method_get_default_target(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `send_unit_files_changed` (function, line 2287) `static int send_unit_files_changed(sd_bus *bus, void *userdata)`
  - `manager_unit_files_changed` (function, line 2303) `static void manager_unit_files_changed(Manager *m, const InstallChange *changes, size_t n_changes)`
  - `install_error` (function, line 2320) `static int install_error(
                sd_bus_error *reterr_error,
                int c,
    ...`
  - `FOREACH_ARRAY` (function, line 2335) `FOREACH_ARRAY(i, changes, n_changes)`
  - `reply_install_changes_and_free` (function, line 2354) `static int reply_install_changes_and_free(
                Manager *m,
                sd_bus_mes...`
  - `FOREACH_ARRAY` (function, line 2382) `FOREACH_ARRAY(i, changes, n_changes)`
  - `method_enable_unit_files_generic` (function, line 2411) `static int method_enable_unit_files_generic(
                sd_bus_message *message,
           ...`
  - `method_enable_unit_files_with_flags` (function, line 2463) `static int method_enable_unit_files_with_flags(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `method_enable_unit_files` (function, line 2467) `static int method_enable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_reenable_unit_files` (function, line 2471) `static int method_reenable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_link_unit_files` (function, line 2475) `static int method_link_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `unit_file_preset_without_mode` (function, line 2479) `static int unit_file_preset_without_mode(RuntimeScope scope, UnitFileFlags flags, const char *roo...`
  - `method_preset_unit_files` (function, line 2483) `static int method_preset_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_mask_unit_files` (function, line 2487) `static int method_mask_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_preset_unit_files_with_mode` (function, line 2491) `static int method_preset_unit_files_with_mode(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_disable_unit_files_generic` (function, line 2536) `static int method_disable_unit_files_generic(
                sd_bus_message *message,
          ...`
  - `method_disable_unit_files_with_flags` (function, line 2590) `static int method_disable_unit_files_with_flags(sd_bus_message *message, void *userdata, sd_bus_e...`
  - `method_disable_unit_files_with_flags_and_install_info` (function, line 2594) `static int method_disable_unit_files_with_flags_and_install_info(sd_bus_message *message, void *u...`
  - `method_disable_unit_files` (function, line 2598) `static int method_disable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_unmask_unit_files` (function, line 2602) `static int method_unmask_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_revert_unit_files` (function, line 2606) `static int method_revert_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_set_default_target` (function, line 2633) `static int method_set_default_target(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_preset_all_unit_files` (function, line 2664) `static int method_preset_all_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *re...`
  - `method_add_dependency_unit_files` (function, line 2707) `static int method_add_dependency_unit_files(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_file_links` (function, line 2747) `static int method_get_unit_file_links(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_get_job_waiting` (function, line 2789) `static int method_get_job_waiting(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_abandon_scope` (function, line 2808) `static int method_abandon_scope(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_set_show_status` (function, line 2831) `static int method_set_show_status(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_dump_unit_descriptor_store` (function, line 2865) `static int method_dump_unit_descriptor_store(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_start_aux_scope` (function, line 2869) `static int method_start_aux_scope(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `send_finished` (function, line 3492) `static int send_finished(sd_bus *bus, void *userdata)`
  - `bus_manager_send_finished` (function, line 3514) `void bus_manager_send_finished(
                Manager *m,
                usec_t firmware_usec,...`
  - `send_reloading` (function, line 3543) `static int send_reloading(sd_bus *bus, void *userdata)`
  - `bus_manager_send_reloading` (function, line 3560) `void bus_manager_send_reloading(Manager *m, bool active)`
  - `send_changed_signal` (function, line 3570) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_manager_send_change_signal` (function, line 3579) `void bus_manager_send_change_signal(Manager *m)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 61) `BUS_DEFINE_PROPERTY_GET_ENUM(bus_property_get_oom_policy, oom_policy, OOMPolicy);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 64) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_version, "s", GIT_VERSION);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 68) `static BUS_DEFINE_PROPERTY_GET2(property_get_system_state, "s", Manager, manager_state, manager_state_to_string);`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 70) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_hashmap_size, "u", Hashmap *, hashmap_size);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 72) `static BUS_DEFINE_PROPERTY_GET(property_get_default_timeout_abort_usec, "t", Manager, manager_default_timeout_abort_usec);`
  - `assert` (function, line 88) `assert(bus);`
  - `sd_bus_message_append` (function, line 98) `return sd_bus_message_append( reply, "s", v == VIRTUALIZATION_NONE ? NULL : virtualization_to_string(v));`
  - `manager_override_log_target` (function, line 172) `manager_override_log_target(m, target);`
  - `manager_override_log_level` (function, line 207) `manager_override_log_level(m, level);`
  - `sd_bus_message_append_strv` (function, line 233) `return sd_bus_message_append_strv(reply, l);`
  - `assert_cc` (function, line 345) `assert_cc(sizeof(usec_t) == sizeof(uint64_t));`
  - `manager_override_watchdog` (function, line 351) `manager_override_watchdog(m, type, timeout);`
  - `manager_override_watchdog_pretimeout_governor` (function, line 398) `return manager_override_watchdog_pretimeout_governor(m, governor);`
  - `sd_bus_message_close_container` (function, line 483) `return sd_bus_message_close_container(reply);`
  - `manager_load_unit` (function, line 527) `return manager_load_unit(m, name, NULL, reterr_error, ret_unit);`
  - `sd_bus_reply_method_return` (function, line 545) `return sd_bus_reply_method_return(message, "o", path);`
  - `sd_bus_message_send` (function, line 722) `return sd_bus_message_send(reply);`
  - `bus_unit_method_start_generic` (function, line 762) `return bus_unit_method_start_generic(message, u, job_type, reload_if_possible, reterr_error);`
  - `handler` (function, line 839) `return handler(message, u, reterr_error);`
  - `properly` (function, line 899) `* unit to be loaded properly (since a failed unit might have its unit file disappeared) */ return method_generic_unit_operation(message, userdata, reterr_error, _UNIT_TYPE_INVALID, bus_unit_method_res`
  - `either` (function, line 1003) `* insist on the unit being loaded either (because even improperly loaded units might still have * processes around). */ return method_generic_unit_operation(message, userdata, reterr_error, _UNIT_TYPE`
  - `unit_add_to_load_queue` (function, line 1073) `unit_add_to_load_queue(u);`
  - `manager_dispatch_load_queue` (function, line 1074) `manager_dispatch_load_queue(m);`
  - `N_` (function, line 1146) `N_("Authentication is required to start transient unit '$(unit)'."), message, reterr_error);`
  - `bus_unit_queue_job` (function, line 1163) `return bus_unit_queue_job(message, u, JOB_START, mode, 0, reterr_error);`
  - `bus_job_method_cancel` (function, line 1211) `return bus_job_method_cancel(message, j, reterr_error);`
  - `manager_clear_jobs` (function, line 1230) `manager_clear_jobs(m);`
  - `manager_reset_failed` (function, line 1251) `manager_reset_failed(m);`
  - `job_type_to_string` (function, line 1367) `job_type_to_string(j->type), job_state_to_string(j->state), job_path, unit_path);`
  - `reply` (function, line 1482) `return reply(message, dump);`
  - `log_warning` (function, line 1484) `ratelimited: log_warning("Dump request rejected due to rate limit on unprivileged callers, blocked for %s.", FORMAT_TIMESPAN(ratelimit_left(&m->dump_ratelimit), USEC_PER_SEC));`
  - `sd_bus_error_setf` (function, line 1488) `return sd_bus_error_setf(reterr_error, SD_BUS_ERROR_LIMITS_EXCEEDED, "Dump request rejected due to rate limit on unprivileged callers, blocked for %s.", FORMAT_TIMESPAN(ratelimit_left(&m->dump_ratelim`
  - `sd_bus_error_set` (function, line 1540) `return sd_bus_error_set(reterr_error, SD_BUS_ERROR_NOT_SUPPORTED, "Support for snapshots has been removed.");`
  - `manager_log_caller` (function, line 1557) `manager_log_caller(manager, &pidref, method);`
  - `free_and_replace` (function, line 1716) `free_and_replace(m->switch_root, rt);`
  - `log_info` (function, line 2119) `log_info("Queuing reload/restart jobs for marked units%s", glyph(GLYPH_ELLIPSIS));`
  - `sd_bus_send` (function, line 2300) `return sd_bus_send(bus, message, NULL);`
  - `CLEANUP_ARRAY` (function, line 2333) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `install_change_type_to_string` (function, line 2391) `install_change_type_to_string(i->type), i->path, i->source);`
  - `unit_file_preset` (function, line 2481) `return unit_file_preset(scope, flags, root_dir, files, UNIT_FILE_PRESET_FULL, changes, n_changes);`
  - `bus_job_method_get_waiting_jobs` (function, line 2805) `return bus_job_method_get_waiting_jobs(message, j, reterr_error);`
  - `bus_scope_method_abandon` (function, line 2828) `return bus_scope_method_abandon(message, u, reterr_error);`
  - `manager_override_show_status` (function, line 2860) `manager_override_show_status(m, mode, "bus");`
  - `sd_bus_emit_properties_changed_strv` (function, line 3573) `return sd_bus_emit_properties_changed_strv(bus, "/org/freedesktop/systemd1", "org.freedesktop.systemd1.Manager", NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/confidential-virt.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-job.h`, `src/core/dbus-manager.h`, `src/core/dbus-scope.h`, `src/core/dbus-service.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/dynamic-user.h`, `src/core/manager-dump.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/taint.h`, `src/include/musl/sys/prctl.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/watchdog.h`

## src/core/dbus-manager.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_manager_send_finished` (function, line 10) `void bus_manager_send_finished( Manager *m, usec_t firmware_usec, usec_t loader_usec, usec_t kernel_usec, usec_t initrd_usec, usec_t userspace_usec, usec_t total_usec);`
  - `bus_manager_send_reloading` (function, line 19) `void bus_manager_send_reloading(Manager *m, bool active);`
  - `bus_manager_send_change_signal` (function, line 21) `void bus_manager_send_change_signal(Manager *m);`
  - `bus_property_get_oom_policy` (function, line 22) `int bus_property_get_oom_policy( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_emergency_action` (function, line 31) `int bus_property_get_emergency_action( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_manager_vtable` (variable, line 7) `extern const sd_bus_vtable bus_manager_vtable[];`
  - `bus_manager_log_control_vtable` (variable, line 9) `extern const sd_bus_vtable bus_manager_log_control_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/main.c`, `src/core/manager.c`

## src/core/dbus-mount.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_where` (function, line 13) `static int property_get_where(
                sd_bus *bus,
                const char *path,
   ...`
  - `property_get_what` (function, line 34) `static int property_get_what(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_options` (function, line 56) `static int property_get_options(
                sd_bus *bus,
                const char *path,
 ...`
  - `bus_mount_set_transient_property` (function, line 106) `static int bus_mount_set_transient_property(
                Mount *m,
                const char...`
  - `bus_mount_set_property` (function, line 178) `int bus_mount_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_mount_commit_properties` (function, line 215) `int bus_mount_commit_properties(Unit *u)`
  - `assert` (function, line 24) `assert(bus);`
  - `sd_bus_message_append_basic` (function, line 31) `return sd_bus_message_append_basic(reply, 's', escaped);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 78) `static BUS_DEFINE_PROPERTY_GET(property_get_type, "s", Mount, mount_get_fstype);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 80) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, mount_result, MountResult);`
  - `free_and_replace` (function, line 145) `free_and_replace(m->parameters_fragment.what, path);`
  - `unit_write_settingf` (function, line 146) `unit_write_settingf(u, flags|UNIT_ESCAPE_SPECIFIERS, name, "What=%s", strempty(m->parameters_fragment.what));`
- Depends on: `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-mount.h`, `src/core/dbus-util.h`, `src/core/mount.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/fstab-util.h`

## src/core/dbus-mount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_mount_set_property` (function, line 9) `int bus_mount_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_mount_commit_properties` (function, line 16) `int bus_mount_commit_properties(Unit *u);`
  - `bus_mount_vtable` (variable, line 7) `extern const sd_bus_vtable bus_mount_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-mount.c`, `src/core/dbus.c`, `src/core/mount.c`

## src/core/dbus-path.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_paths` (function, line 14) `static int property_get_paths(
                sd_bus *bus,
                const char *path,
   ...`
  - `LIST_FOREACH` (function, line 33) `LIST_FOREACH(spec, k, p->specs)`
  - `bus_path_set_transient_property` (function, line 54) `static int bus_path_set_transient_property(
                Path *p,
                const char *...`
  - `bus_path_set_property` (function, line 146) `int bus_path_set_property(
                Unit *u,
                const char *name,
           ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 12) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, path_result, PathResult);`
  - `assert` (function, line 26) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 39) `return sd_bus_message_close_container(reply);`
  - `LIST_PREPEND` (function, line 115) `LIST_PREPEND(spec, p->specs, s);`
  - `unit_write_settingf` (function, line 117) `unit_write_settingf(u, flags|UNIT_ESCAPE_SPECIFIERS, name, "%s=%s", type_name, path);`
  - `path_free_specs` (function, line 131) `path_free_specs(p);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/list.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/core/dbus-path.h`, `src/core/dbus-util.h`, `src/core/path.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-path.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_path_set_property` (function, line 9) `int bus_path_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_path_vtable` (variable, line 7) `extern const sd_bus_vtable bus_path_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-path.c`, `src/core/dbus.c`, `src/core/path.c`

## src/core/dbus-scope.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_scope_method_abandon` (function, line 18) `int bus_scope_method_abandon(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_scope_set_transient_property` (function, line 59) `static int bus_scope_set_transient_property(
                Scope *s,
                const char...`
  - `bus_scope_set_property` (function, line 210) `int bus_scope_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_scope_commit_properties` (function, line 249) `int bus_scope_commit_properties(Unit *u)`
  - `bus_scope_send_request_stop` (function, line 257) `int bus_scope_send_request_stop(Scope *s)`
  - `on_controller_gone` (function, line 283) `static int on_controller_gone(sd_bus_track *track, void *userdata)`
  - `bus_scope_track_controller` (function, line 299) `int bus_scope_track_controller(Scope *s)`
  - `assert` (function, line 22) `assert(message);`
  - `sd_bus_reply_method_return` (function, line 40) `return sd_bus_reply_method_return(message, NULL);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 43) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, scope_result, ScopeResult);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 45) `static BUS_DEFINE_SET_TRANSIENT_PARSE(oom_policy, OOMPolicy, oom_policy_from_string);`
  - `UNIT` (function, line 273) `UNIT(s)->manager->api_bus, &m, p, "org.freedesktop.systemd1.Scope", "RequestStop");`
  - `sd_bus_send_to` (function, line 280) `return sd_bus_send_to(UNIT(s)->manager->api_bus, m, s->controller, NULL);`
  - `log_unit_debug` (function, line 290) `log_unit_debug(UNIT(s), "Controller %s disappeared from bus.", s->controller);`
  - `unit_add_to_dbus_queue` (function, line 291) `unit_add_to_dbus_queue(UNIT(s));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-scope.h`, `src/core/dbus-util.h`, `src/core/manager.h`, `src/core/scope.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-util.h`

## src/core/dbus-scope.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_scope_set_property` (function, line 9) `int bus_scope_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_scope_commit_properties` (function, line 16) `int bus_scope_commit_properties(Unit *u);`
  - `bus_scope_send_request_stop` (function, line 17) `int bus_scope_send_request_stop(Scope *s);`
  - `bus_scope_method_abandon` (function, line 19) `int bus_scope_method_abandon(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_scope_track_controller` (function, line 21) `int bus_scope_track_controller(Scope *s);`
  - `bus_scope_vtable` (variable, line 7) `extern const sd_bus_vtable bus_scope_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus.c`, `src/core/scope.c`

## src/core/dbus-service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_open_files` (function, line 47) `static int property_get_open_files(
                sd_bus *bus,
                const char *path...`
  - `LIST_FOREACH` (function, line 66) `LIST_FOREACH(open_files, of, *open_files)`
  - `property_get_extra_file_descriptors` (function, line 75) `static int property_get_extra_file_descriptors(
                sd_bus *bus,
                cons...`
  - `FOREACH_ARRAY` (function, line 94) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `property_get_refresh_on_reload` (function, line 103) `static int property_get_refresh_on_reload(
                sd_bus *bus,
                const cha...`
  - `property_get_exit_status_set` (function, line 126) `static int property_get_exit_status_set(
                sd_bus *bus,
                const char ...`
  - `BITMAP_FOREACH` (function, line 150) `BITMAP_FOREACH(n, &status_set->status)`
  - `BITMAP_FOREACH` (function, line 166) `BITMAP_FOREACH(n, &status_set->signal)`
  - `bus_service_method_mount` (function, line 185) `static int bus_service_method_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `bus_service_method_bind_mount` (function, line 251) `int bus_service_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_service_method_mount_image` (function, line 255) `int bus_service_method_mount_image(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_service_method_dump_file_descriptor_store` (function, line 259) `int bus_service_method_dump_file_descriptor_store(sd_bus_message *message, void *userdata, sd_bus...`
  - `LIST_FOREACH` (function, line 281) `LIST_FOREACH(fd_store, i, s->fd_store)`
  - `property_get_size_as_uint32` (function, line 327) `static int property_get_size_as_uint32(
                sd_bus *bus,
                const char *...`
  - `bus_set_transient_exit_status` (function, line 446) `static int bus_set_transient_exit_status(
                Unit *u,
                const char *na...`
  - `bus_set_transient_exec_context_fd` (function, line 515) `static int bus_set_transient_exec_context_fd(
                Unit *u,
                const char...`
  - `bus_service_set_transient_property` (function, line 564) `static int bus_service_set_transient_property(
                Service *s,
                const ...`
  - `bus_service_set_property` (function, line 911) `int bus_service_set_property(
                Unit *u,
                const char *name,
        ...`
  - `bus_service_commit_properties` (function, line 948) `int bus_service_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 35) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, service_type, ServiceType);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 42) `static BUS_DEFINE_PROPERTY_GET2(property_get_notify_access, "s", Service, service_get_notify_access, notify_access_to_string);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 43) `static BUS_DEFINE_PROPERTY_GET(property_get_restart_usec_next, "t", Service, service_restart_usec_next);`
  - `assert` (function, line 59) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 72) `return sd_bus_message_close_container(reply);`
  - `sd_bus_message_append_strv` (function, line 123) `return sd_bus_message_append_strv(reply, l);`
  - `N_` (function, line 230) `N_("Authentication is required to mount on '$(unit)'."), message, reterr_error);`
  - `log_debug_errno` (function, line 288) `log_debug_errno(errno, "Failed to stat() file descriptor entry '%s', skipping.", strna(i->fdname));`
  - `sd_bus_message_send` (function, line 322) `return sd_bus_message_send(reply);`
  - `sd_bus_message_append_basic` (function, line 340) `return sd_bus_message_append_basic(reply, 'u', &sz);`
  - `exit_status_set_free` (function, line 479) `exit_status_set_free(status_set);`
  - `unit_write_settingf` (function, line 480) `unit_write_settingf(u, flags, name, "%s=", name);`
  - `asynchronous_close` (function, line 547) `asynchronous_close(*p);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 555) `static BUS_DEFINE_SET_TRANSIENT_PARSE(notify_access, NotifyAccess, notify_access_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (function, line 561) `static BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(bus_name, sd_bus_service_name_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 563) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(reload_signal, "i", int32_t, int, "%" PRIi32, signal_to_string_with_check);`
  - `path_simplify` (function, line 666) `path_simplify(n);`
  - `free_and_replace` (function, line 683) `free_and_replace(n, z);`
  - `LIST_APPEND` (function, line 771) `LIST_APPEND(open_files, s->open_files, TAKE_PTR(of));`
  - `move_mount` (function, line 854) `* move_mount() it themselves. If they already move_mount()'ed it themselves, this * will fail to clone the fd. */ fd_clone = mount_fd_clone(fd, /* recursive= */ true, /* replacement_fd= */ NULL);`
  - `close_and_replace` (function, line 861) `close_and_replace(s->root_directory_fd, fd_clone);`
  - `SET_FLAG` (function, line 886) `else SET_FLAG(s->refresh_on_reload_flags, f, !invert);`
  - `property_get_size_as_uint32` (macro, line 344) `#define property_get_size_as_uint32`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/locale-util.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-service.h`, `src/core/dbus-util.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/service.h`, `src/core/unit.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/async.h`, `src/shared/bus-get-properties.h`, `src/shared/dissect-image.h`, `src/shared/exit-status.h`, `src/shared/mount-util.h`, `src/shared/open-file.h`

## src/core/dbus-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_service_set_property` (function, line 9) `int bus_service_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_service_method_bind_mount` (function, line 16) `int bus_service_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_method_mount_image` (function, line 17) `int bus_service_method_mount_image(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_commit_properties` (function, line 18) `int bus_service_commit_properties(Unit *u);`
  - `bus_service_method_dump_file_descriptor_store` (function, line 19) `int bus_service_method_dump_file_descriptor_store(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_vtable` (variable, line 7) `extern const sd_bus_vtable bus_service_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/dbus.c`, `src/core/service.c`

## src/core/dbus-slice.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_currently_active` (function, line 10) `static int property_get_currently_active(
                sd_bus *bus,
                const char...`
  - `bus_slice_set_transient_property` (function, line 40) `static int bus_slice_set_transient_property(
                Slice *s,
                const char...`
  - `bus_slice_set_property` (function, line 64) `int bus_slice_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_slice_commit_properties` (function, line 92) `int bus_slice_commit_properties(Unit *u)`
  - `assert` (function, line 21) `assert(bus);`
  - `sd_bus_message_append` (function, line 24) `return sd_bus_message_append( reply, "u", (uint32_t) slice_get_currently_active(s, /* ignore= */ NULL, /* with_pending= */ false));`
- Depends on: `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-slice.h`, `src/core/dbus-util.h`, `src/core/slice.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-slice.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_slice_set_property` (function, line 9) `int bus_slice_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_slice_commit_properties` (function, line 11) `int bus_slice_commit_properties(Unit *u);`
  - `bus_slice_vtable` (variable, line 7) `extern const sd_bus_vtable bus_slice_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-slice.c`, `src/core/dbus.c`, `src/core/slice.c`

## src/core/dbus-socket.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_listen` (function, line 25) `static int property_get_listen(
                sd_bus *bus,
                const char *path,
  ...`
  - `LIST_FOREACH` (function, line 45) `LIST_FOREACH(port, p, s->ports)`
  - `check_size_t_truncation` (function, line 130) `static bool check_size_t_truncation(uint64_t t)`
  - `socket_protocol_to_string` (function, line 134) `static const char* socket_protocol_to_string(int32_t i)`
  - `bus_socket_set_transient_property` (function, line 155) `static int bus_socket_set_transient_property(
                Socket *s,
                const ch...`
  - `bus_socket_set_property` (function, line 445) `int bus_socket_set_property(
                Unit *u,
                const char *name,
         ...`
  - `bus_socket_commit_properties` (function, line 486) `int bus_socket_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 19) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, socket_result, SocketResult);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 22) `static BUS_DEFINE_PROPERTY_GET(property_get_fdname, "s", Socket, socket_fdname);`
  - `assert` (function, line 37) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 57) `return sd_bus_message_close_container(reply);`
  - `ip_protocol_to_name` (function, line 141) `return ip_protocol_to_name(i);`
  - `BUS_DEFINE_SET_TRANSIENT` (function, line 144) `static BUS_DEFINE_SET_TRANSIENT(int, "i", int32_t, int, "%" PRIi32);`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (function, line 147) `static BUS_DEFINE_SET_TRANSIENT_IS_VALID(size_t_check_truncation, "t", uint64_t, size_t, "%" PRIu64, check_size_t_truncation);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 148) `static BUS_DEFINE_SET_TRANSIENT_PARSE(bind_ipv6_only, SocketAddressBindIPv6Only, socket_address_bind_ipv6_only_or_bool_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (function, line 149) `static BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(fdname, fdname_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (function, line 151) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(ip_tos, "i", int32_t, int, "%" PRIi32, ip_tos_to_string_alloc);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 152) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(socket_protocol, "i", int32_t, int, "%" PRIi32, socket_protocol_to_string);`
  - `STRV_FOREACH` (function, line 344) `STRV_FOREACH(p, l) if (!path_is_absolute(*p)) return sd_bus_error_setf(reterr_error, SD_BUS_ERROR_INVALID_ARGS, "Symlink path is not absolute: %s", *p);`
  - `unit_write_settingf` (function, line 352) `unit_write_settingf(u, flags|UNIT_ESCAPE_SPECIFIERS, name, "%s=", name);`
  - `LIST_APPEND` (function, line 424) `LIST_APPEND(port, s->ports, TAKE_PTR(p));`
  - `socket_free_ports` (function, line 436) `socket_free_ports(s);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-socket.h`, `src/core/dbus-util.h`, `src/core/socket.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/ip-protocol-list.h`, `src/shared/socket-netlink.h`

## src/core/dbus-socket.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_socket_set_property` (function, line 9) `int bus_socket_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_socket_commit_properties` (function, line 11) `int bus_socket_commit_properties(Unit *u);`
  - `bus_socket_vtable` (variable, line 7) `extern const sd_bus_vtable bus_socket_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-socket.c`, `src/core/dbus.c`, `src/core/socket.c`

## src/core/dbus-swap.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_swap_set_property` (function, line 31) `int bus_swap_set_property(
                Unit *u,
                const char *name,
           ...`
  - `bus_swap_commit_properties` (function, line 47) `int bus_swap_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 12) `static BUS_DEFINE_PROPERTY_GET(property_get_priority, "i", Swap, swap_get_priority);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 15) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, swap_result, SwapResult);`
  - `assert` (function, line 40) `assert(s);`
  - `bus_cgroup_set_property` (function, line 44) `return bus_cgroup_set_property(u, &s->cgroup_context, name, message, flags, reterr_error);`
- Depends on: `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-swap.h`, `src/core/swap.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-swap.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_swap_set_property` (function, line 13) `int bus_swap_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_swap_commit_properties` (function, line 15) `int bus_swap_commit_properties(Unit *u);`
  - `bus_swap_vtable` (variable, line 11) `extern const sd_bus_vtable bus_swap_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-swap.c`, `src/core/dbus.c`, `src/core/swap.c`

## src/core/dbus-target.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/core/dbus-target.h`

## src/core/dbus-target.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_target_vtable` (variable, line 5) `extern const sd_bus_vtable bus_target_vtable[];`
- Depends on: `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-target.c`, `src/core/dbus.c`

## src/core/dbus-timer.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_monotonic_timers` (function, line 14) `static int property_get_monotonic_timers(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 33) `LIST_FOREACH(value, v, t->values)`
  - `property_get_calendar_timers` (function, line 51) `static int property_get_calendar_timers(
                sd_bus *bus,
                const char ...`
  - `LIST_FOREACH` (function, line 70) `LIST_FOREACH(value, v, t->values)`
  - `property_get_next_elapse_monotonic` (function, line 88) `static int property_get_next_elapse_monotonic(
                sd_bus *bus,
                const...`
  - `timer_add_one_monotonic_spec` (function, line 127) `static int timer_add_one_monotonic_spec(
                Timer *t,
                const char *na...`
  - `timer_add_one_calendar_spec` (function, line 158) `static int timer_add_one_calendar_spec(
                Timer *t,
                const char *nam...`
  - `bus_timer_set_transient_property` (function, line 194) `static int bus_timer_set_transient_property(
                Timer *t,
                const char...`
  - `bus_timer_set_property` (function, line 356) `int bus_timer_set_property(
                Unit *u,
                const char *name,
          ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 12) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, timer_result, TimerResult);`
  - `assert` (function, line 26) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 48) `return sd_bus_message_close_container(reply);`
  - `sd_bus_message_append` (function, line 102) `return sd_bus_message_append(reply, "t", timer_next_elapse_monotonic(t));`
  - `unit_write_settingf` (function, line 138) `unit_write_settingf(UNIT(t), flags|UNIT_ESCAPE_SPECIFIERS, name, "%s=%s", timer_base_to_string(base), FORMAT_TIMESPAN(usec, USEC_PER_MSEC));`
  - `LIST_PREPEND` (function, line 152) `LIST_PREPEND(value, t->values, v);`
  - `log_notice` (function, line 215) `log_notice("Client is using obsolete AccuracySec= transient property, please use AccuracyUSec= instead.");`
  - `bus_set_transient_usec` (function, line 216) `return bus_set_transient_usec(u, "AccuracyUSec", &t->accuracy_usec, message, flags, reterr_error);`
  - `timer_free_values` (function, line 277) `timer_free_values(t);`
  - `unit_write_setting` (function, line 278) `unit_write_setting(u, flags, name, "OnActiveSec=");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-timer.h`, `src/core/dbus-util.h`, `src/core/timer.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/calendarspec.h`

## src/core/dbus-timer.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_timer_set_property` (function, line 9) `int bus_timer_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_timer_vtable` (variable, line 7) `extern const sd_bus_vtable bus_timer_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-timer.c`, `src/core/dbus.c`, `src/core/timer.c`

## src/core/dbus-unit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_can_clean` (function, line 55) `static int property_get_can_clean(
                sd_bus *bus,
                const char *path,...`
  - `property_get_can_live_mount` (function, line 97) `static int property_get_can_live_mount(
                sd_bus *bus,
                const char *...`
  - `property_get_names` (function, line 114) `static int property_get_names(
                sd_bus *bus,
                const char *path,
   ...`
  - `SET_FOREACH` (function, line 138) `SET_FOREACH(t, u->aliases)`
  - `property_get_following` (function, line 147) `static int property_get_following(
                sd_bus *bus,
                const char *path,...`
  - `property_get_dependencies` (function, line 166) `static int property_get_dependencies(
                sd_bus *bus,
                const char *pa...`
  - `HASHMAP_FOREACH_KEY` (function, line 194) `HASHMAP_FOREACH_KEY(v, other, deps)`
  - `property_get_mounts_for` (function, line 203) `static int property_get_mounts_for(
                sd_bus *bus,
                const char *path...`
  - `HASHMAP_FOREACH_KEY` (function, line 224) `HASHMAP_FOREACH_KEY(v, p, *h)`
  - `property_get_unit_file_preset` (function, line 233) `static int property_get_unit_file_preset(
                sd_bus *bus,
                const char...`
  - `property_get_job` (function, line 253) `static int property_get_job(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_conditions` (function, line 278) `static int property_get_conditions(
                sd_bus *bus,
                const char *path...`
  - `LIST_FOREACH` (function, line 300) `LIST_FOREACH(conditions, c, *list)`
  - `property_get_load_error` (function, line 319) `static int property_get_load_error(
                sd_bus *bus,
                const char *path...`
  - `property_get_markers` (function, line 342) `static int property_get_markers(
                sd_bus *bus,
                const char *path,
 ...`
  - `BIT_FOREACH` (function, line 361) `BIT_FOREACH(m, *markers)`
  - `bus_unit_method_start_generic` (function, line 378) `int bus_unit_method_start_generic(
                sd_bus_message *message,
                Unit ...`
  - `bus_unit_method_start` (function, line 441) `static int bus_unit_method_start(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `bus_unit_method_stop` (function, line 445) `static int bus_unit_method_stop(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_reload` (function, line 449) `static int bus_unit_method_reload(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_unit_method_restart` (function, line 453) `static int bus_unit_method_restart(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_unit_method_try_restart` (function, line 457) `static int bus_unit_method_try_restart(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `bus_unit_method_reload_or_restart` (function, line 461) `static int bus_unit_method_reload_or_restart(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_unit_method_reload_or_try_restart` (function, line 465) `static int bus_unit_method_reload_or_try_restart(sd_bus_message *message, void *userdata, sd_bus_...`
  - `bus_unit_method_enqueue_job` (function, line 469) `int bus_unit_method_enqueue_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_kill` (function, line 522) `int bus_unit_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_kill_subgroup` (function, line 582) `int bus_unit_method_kill_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_unit_method_reset_failed` (function, line 635) `int bus_unit_method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `bus_unit_method_set_properties` (function, line 661) `int bus_unit_method_set_properties(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_unit_method_ref` (function, line 693) `int bus_unit_method_ref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_unref` (function, line 721) `int bus_unit_method_unref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_clean` (function, line 736) `int bus_unit_method_clean(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_freezer_generic` (function, line 796) `static int bus_unit_method_freezer_generic(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_unit_method_thaw` (function, line 852) `int bus_unit_method_thaw(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_freeze` (function, line 856) `int bus_unit_method_freeze(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `property_get_refs` (function, line 860) `static int property_get_refs(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_slice` (function, line 1100) `static int property_get_slice(
                sd_bus *bus,
                const char *path,
   ...`
  - `property_get_available_memory` (function, line 1117) `static int property_get_available_memory(
                sd_bus *bus,
                const char...`
  - `property_get_memory_accounting` (function, line 1140) `static int property_get_memory_accounting(
                sd_bus *bus,
                const cha...`
  - `property_get_current_tasks` (function, line 1161) `static int property_get_current_tasks(
                sd_bus *bus,
                const char *p...`
  - `property_get_cpu_usage` (function, line 1184) `static int property_get_cpu_usage(
                sd_bus *bus,
                const char *path,...`
  - `property_get_cpuset_cpus` (function, line 1207) `static int property_get_cpuset_cpus(
                sd_bus *bus,
                const char *pat...`
  - `property_get_cpuset_mems` (function, line 1229) `static int property_get_cpuset_mems(
                sd_bus *bus,
                const char *pat...`
  - `property_get_cgroup` (function, line 1251) `static int property_get_cgroup(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_cgroup_id` (function, line 1280) `static int property_get_cgroup_id(
                sd_bus *bus,
                const char *path,...`
  - `property_get_oom_kills` (function, line 1298) `static int property_get_oom_kills(
                sd_bus *bus,
                const char *path,...`
  - `property_get_managed_oom_kills` (function, line 1316) `static int property_get_managed_oom_kills(
                sd_bus *bus,
                const cha...`
  - `append_process` (function, line 1334) `static int append_process(sd_bus_message *reply, const char *p, PidRef *pid, Set *pids)`
  - `append_cgroup` (function, line 1370) `static int append_cgroup(sd_bus_message *reply, const char *p, Set *pids)`
  - `bus_unit_method_get_processes` (function, line 1441) `int bus_unit_method_get_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `property_get_ip_counter` (function, line 1494) `static int property_get_ip_counter(
                sd_bus *bus,
                const char *path...`
  - `property_get_io_counter` (function, line 1516) `static int property_get_io_counter(
                sd_bus *bus,
                const char *path...`
  - `property_get_effective_limit` (function, line 1538) `static int property_get_effective_limit(
                sd_bus *bus,
                const char ...`
  - `bus_unit_method_attach_processes` (function, line 1560) `int bus_unit_method_attach_processes(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `bus_unit_method_remove_subgroup` (function, line 1680) `int bus_unit_method_remove_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `send_new_signal` (function, line 1783) `static int send_new_signal(sd_bus *bus, void *userdata)`
  - `send_changed_signal` (function, line 1811) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_unit_send_change_signal` (function, line 1839) `void bus_unit_send_change_signal(Unit *u)`
  - `bus_unit_send_pending_change_signal` (function, line 1861) `void bus_unit_send_pending_change_signal(Unit *u, bool including_new)`
  - `bus_unit_send_pending_freezer_message` (function, line 1882) `int bus_unit_send_pending_freezer_message(Unit *u, bool canceled)`
  - `send_removed_signal` (function, line 1911) `static int send_removed_signal(sd_bus *bus, void *userdata)`
  - `bus_unit_send_removed_signal` (function, line 1939) `void bus_unit_send_removed_signal(Unit *u)`
  - `bus_unit_queue_job_one` (function, line 1954) `int bus_unit_queue_job_one(
                sd_bus_message *message,
                Unit *u,
   ...`
  - `SET_FOREACH` (function, line 2020) `SET_FOREACH(a, affected)`
  - `bus_unit_queue_job` (function, line 2047) `int bus_unit_queue_job(
                sd_bus_message *message,
                Unit *u,
       ...`
  - `bus_unit_set_live_property` (function, line 2081) `static int bus_unit_set_live_property(
                Unit *u,
                const char *name,...`
  - `bus_set_transient_emergency_action` (function, line 2165) `static int bus_set_transient_emergency_action(
                Unit *u,
                const cha...`
  - `bus_set_transient_exit_status` (function, line 2199) `static int bus_set_transient_exit_status(
                Unit *u,
                const char *na...`
  - `bus_set_transient_conditions` (function, line 2234) `static int bus_set_transient_conditions(
                Unit *u,
                const char *nam...`
  - `bus_unit_set_transient_property` (function, line 2297) `static int bus_unit_set_transient_property(
                Unit *u,
                const char *...`
  - `STRV_FOREACH` (function, line 2471) `STRV_FOREACH(p, l)`
  - `bus_unit_set_properties` (function, line 2582) `int bus_unit_set_properties(
                Unit *u,
                sd_bus_message *message,
  ...`
  - `bus_unit_validate_load_state` (function, line 2680) `int bus_unit_validate_load_state(Unit *u, sd_bus_error *reterr_error)`
  - `bus_unit_track_handler` (function, line 2710) `static int bus_unit_track_handler(sd_bus_track *t, void *userdata)`
  - `bus_unit_allocate_bus_track` (function, line 2723) `static int bus_unit_allocate_bus_track(Unit *u)`
  - `bus_unit_track_add_name` (function, line 2744) `int bus_unit_track_add_name(Unit *u, const char *name)`
  - `bus_unit_track_add_sender` (function, line 2756) `int bus_unit_track_add_sender(Unit *u, sd_bus_message *m)`
  - `bus_unit_track_remove_sender` (function, line 2768) `int bus_unit_track_remove_sender(Unit *u, sd_bus_message *m)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 39) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_collect_mode, collect_mode, CollectMode);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 44) `static BUS_DEFINE_PROPERTY_GET(property_get_description, "s", Unit, unit_description);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 45) `static BUS_DEFINE_PROPERTY_GET2(property_get_active_state, "s", Unit, unit_active_state, unit_active_state_to_string);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 54) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_empty_strv, "as", 0);`
  - `assert` (function, line 68) `assert(bus);`
  - `sd_bus_message_close_container` (function, line 94) `return sd_bus_message_close_container(reply);`
  - `sd_bus_message_append` (function, line 111) `return sd_bus_message_append(reply, "b", unit_can_live_mount(u, /* reterr_error= */ NULL) >= 0);`
  - `assert_se` (function, line 187) `assert_se(d >= 0);`
  - `to_string` (function, line 309) `to_string(c->type), c->trigger, c->negate, c->parameter, tristate);`
  - `job_type_to_access_method` (function, line 397) `job_type_to_access_method(job_type), reterr_error);`
  - `N_` (function, line 568) `N_("Authentication is required to send a UNIX signal to the processes of '$(unit)'."), message, reterr_error);`
  - `sd_bus_reply_method_return` (function, line 579) `return sd_bus_reply_method_return(message, NULL);`
  - `unit_reset_failed` (function, line 656) `unit_reset_failed(u);`
  - `sd_bus_message_append_array` (function, line 1227) `return sd_bus_message_append_array(reply, 'y', array, allocated);`
  - `sd_bus_message_send` (function, line 1491) `return sd_bus_message_send(reply);`
  - `sd_bus_send` (function, line 1808) `return sd_bus_send(bus, m, NULL);`
  - `unit_dbus_interface_from_type` (function, line 1829) `unit_dbus_interface_from_type(u->type), NULL);`
  - `sd_bus_emit_properties_changed_strv` (function, line 1833) `return sd_bus_emit_properties_changed_strv( bus, p, "org.freedesktop.systemd1.Unit", NULL);`
  - `LIST_REMOVE` (function, line 1845) `LIST_REMOVE(dbus_queue, u->manager->dbus_unit_queue, u);`
  - `unit_add_to_gc_queue` (function, line 1849) `unit_add_to_gc_queue(u);`
  - `bus_job_send_pending_change_signal` (function, line 1994) `bus_job_send_pending_change_signal(j, true);`
  - `job_type_to_string` (function, line 2013) `job_type_to_string(j->type));`
  - `unit_write_settingf` (function, line 2109) `unit_write_settingf(u, flags|UNIT_ESCAPE_SPECIFIERS, name, "Description=%s", d);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 2231) `static BUS_DEFINE_SET_TRANSIENT_PARSE(collect_mode, CollectMode, collect_mode_from_string);`
  - `LIST_PREPEND` (function, line 2273) `LIST_PREPEND(conditions, *list, c);`
  - `manager_load_unit` (function, line 2446) `* instead of manager_load_unit() on purpose, here. */ r = manager_load_unit_prepare(u->manager, s, NULL, reterr_error, &slice);`
  - `path_simplify` (function, line 2473) `path_simplify(*p);`
  - `interface` (function, line 2501) `* same interface (well, strictly speaking AddRef isn't exposed as full property, we just read it for * transient units, but still). And "References" and "ReferencedBy" is already used as unit referenc`
  - `sd_bus_error_set_errnof` (function, line 2676) `return sd_bus_error_set_errnof(reterr_error, r, r == -ENXIO ? "Failed to set unit properties: Unexpected message contents" : "Failed to set unit properties: %m");`
  - `sd_bus_error_setf` (function, line 2690) `case UNIT_NOT_FOUND: return sd_bus_error_setf(reterr_error, BUS_ERROR_NO_SUCH_UNIT, "Unit %s not found.", u->id);`
  - `sd_bus_track_add_name` (function, line 2753) `return sd_bus_track_add_name(u->bus_track, name);`
  - `sd_bus_track_add_sender` (function, line 2765) `return sd_bus_track_add_sender(u->bus_track, m);`
  - `sd_bus_track_remove_sender` (function, line 2776) `return sd_bus_track_remove_sender(u->bus_track, m);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/cgroup-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/core/dbus-job.h`, `src/core/dbus-manager.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/transaction.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-util.h`, `src/shared/condition.h`, `src/shared/install.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`

## src/core/dbus-unit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusUnitQueueFlags` (enum, line 33)
  - `bus_unit_send_change_signal` (function, line 10) `void bus_unit_send_change_signal(Unit *u);`
  - `bus_unit_send_pending_change_signal` (function, line 12) `void bus_unit_send_pending_change_signal(Unit *u, bool including_new);`
  - `bus_unit_send_pending_freezer_message` (function, line 13) `int bus_unit_send_pending_freezer_message(Unit *u, bool canceled);`
  - `bus_unit_send_removed_signal` (function, line 14) `void bus_unit_send_removed_signal(Unit *u);`
  - `bus_unit_method_start_generic` (function, line 15) `int bus_unit_method_start_generic(sd_bus_message *message, Unit *u, JobType job_type, bool reload_if_possible, sd_bus_error *reterr_error);`
  - `bus_unit_method_enqueue_job` (function, line 17) `int bus_unit_method_enqueue_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_kill` (function, line 18) `int bus_unit_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_kill_subgroup` (function, line 19) `int bus_unit_method_kill_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_reset_failed` (function, line 20) `int bus_unit_method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_set_properties` (function, line 21) `int bus_unit_set_properties(Unit *u, sd_bus_message *message, UnitWriteFlags flags, bool commit, sd_bus_error *reterr_error);`
  - `bus_unit_method_set_properties` (function, line 23) `int bus_unit_method_set_properties(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_get_processes` (function, line 24) `int bus_unit_method_get_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_attach_processes` (function, line 25) `int bus_unit_method_attach_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_remove_subgroup` (function, line 26) `int bus_unit_method_remove_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_ref` (function, line 27) `int bus_unit_method_ref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_unref` (function, line 28) `int bus_unit_method_unref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_clean` (function, line 29) `int bus_unit_method_clean(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_freeze` (function, line 30) `int bus_unit_method_freeze(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_thaw` (function, line 31) `int bus_unit_method_thaw(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_queue_job_one` (function, line 37) `int bus_unit_queue_job_one( sd_bus_message *message, Unit *u, JobType type, JobMode mode, BusUnitQueueFlags flags, sd_bus_message *reply, sd_bus_error *reterr_error);`
  - `bus_unit_queue_job` (function, line 46) `int bus_unit_queue_job( sd_bus_message *message, Unit *u, JobType type, JobMode mode, BusUnitQueueFlags flags, sd_bus_error *reterr_error);`
  - `bus_unit_validate_load_state` (function, line 53) `int bus_unit_validate_load_state(Unit *u, sd_bus_error *reterr_error);`
  - `bus_unit_track_add_name` (function, line 54) `int bus_unit_track_add_name(Unit *u, const char *name);`
  - `bus_unit_track_add_sender` (function, line 56) `int bus_unit_track_add_sender(Unit *u, sd_bus_message *m);`
  - `bus_unit_track_remove_sender` (function, line 57) `int bus_unit_track_remove_sender(Unit *u, sd_bus_message *m);`
  - `bus_unit_vtable` (variable, line 7) `extern const sd_bus_vtable bus_unit_vtable[];`
  - `bus_unit_cgroup_vtable` (variable, line 9) `extern const sd_bus_vtable bus_unit_cgroup_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/automount.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/target.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit.c`

## src/core/dbus-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_property_get_triggered_unit` (function, line 13) `int bus_property_get_triggered_unit(
                sd_bus *bus,
                const char *pat...`
  - `valid_user_group_name_or_id_relaxed` (function, line 36) `static bool valid_user_group_name_or_id_relaxed(const char *u)`
  - `bus_set_transient_string` (function, line 44) `int bus_set_transient_string(
                Unit *u,
                const char *name,
        ...`
  - `bus_set_transient_bool` (function, line 73) `int bus_set_transient_bool(
                Unit *u,
                const char *name,
          ...`
  - `bus_set_transient_tristate` (function, line 97) `int bus_set_transient_tristate(
                Unit *u,
                const char *name,
      ...`
  - `bus_set_transient_usec_internal` (function, line 121) `static int bus_set_transient_usec_internal(
                Unit *u,
                const char *...`
  - `bus_set_transient_usec` (function, line 152) `int bus_set_transient_usec(Unit *u, const char *name, usec_t *p, sd_bus_message *message, UnitWri...`
  - `bus_set_transient_usec_fix_0` (function, line 156) `int bus_set_transient_usec_fix_0(Unit *u, const char *name, usec_t *p, sd_bus_message *message, U...`
  - `bus_verify_manage_units_async_impl` (function, line 160) `int bus_verify_manage_units_async_impl(
                Manager *manager,
                const c...`
  - `bus_verify_manage_units_async_full` (function, line 202) `int bus_verify_manage_units_async_full(Unit *u, const char *verb, const char *polkit_message, sd_...`
  - `bus_verify_manage_units_async` (function, line 207) `int bus_verify_manage_units_async(Manager *manager, sd_bus_message *call, sd_bus_error *reterr_er...`
  - `bus_verify_manage_unit_files_async` (function, line 211) `int bus_verify_manage_unit_files_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_reload_daemon_async` (function, line 223) `int bus_verify_reload_daemon_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_set_environment_async` (function, line 234) `int bus_verify_set_environment_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_bypass_dump_ratelimit_async` (function, line 246) `int bus_verify_bypass_dump_ratelimit_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr...`
  - `bus_read_mount_options` (function, line 261) `int bus_read_mount_options(
                sd_bus_message *message,
                sd_bus_error...`
  - `bus_property_get_activation_details` (function, line 329) `int bus_property_get_activation_details(
                sd_bus *bus,
                const char ...`
  - `STRV_FOREACH_PAIR` (function, line 352) `STRV_FOREACH_PAIR(key, value, pairs)`
  - `assert` (function, line 24) `assert(bus);`
  - `sd_bus_message_append` (function, line 30) `return sd_bus_message_append(reply, "s", trigger ? trigger->id : NULL);`
  - `BUS_DEFINE_SET_TRANSIENT` (function, line 33) `BUS_DEFINE_SET_TRANSIENT(mode_t, "u", uint32_t, mode_t, "%04o");`
  - `valid_user_group_name` (function, line 38) `return valid_user_group_name(u, VALID_USER_ALLOW_NUMERIC|VALID_USER_RELAX);`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (function, line 40) `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(user_relaxed, valid_user_group_name_or_id_relaxed);`
  - `unit_write_settingf` (function, line 66) `unit_write_settingf(u, flags|UNIT_ESCAPE_SPECIFIERS, name, "%s=%s", name, strempty(v));`
  - `bus_verify_polkit_async` (function, line 194) `return bus_verify_polkit_async( call, "org.freedesktop.systemd1.manage-units", n_details > 0 ? details : NULL, &manager->polkit_registry, reterr_error);`
  - `sd_bus_message_close_container` (function, line 358) `return sd_bus_message_close_container(reply);`
- Depends on: `src/basic/escape.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/dbus-util.h`, `src/core/manager.h`, `src/core/unit.h`, `src/shared/bus-polkit.h`, `src/shared/dissect-image.h`, `src/shared/reboot-util.h`

## src/core/dbus-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_triggered_unit` (function, line 9) `int bus_property_get_triggered_unit( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `assert` (function, line 31) `assert(p);`
  - `unit_write_settingf` (function, line 39) `unit_write_settingf(u, flags, name, \ "%s=" fmt, name, v);`
  - `bus_set_transient_mode_t` (function, line 245) `int bus_set_transient_mode_t(Unit *u, const char *name, mode_t *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_unsigned` (function, line 247) `int bus_set_transient_unsigned(Unit *u, const char *name, unsigned *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_user_relaxed` (function, line 248) `int bus_set_transient_user_relaxed(Unit *u, const char *name, char **p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_path` (function, line 249) `int bus_set_transient_path(Unit *u, const char *name, char **p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_reboot_parameter` (function, line 250) `int bus_set_transient_reboot_parameter(Unit *u, const char *name, char **p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_string` (function, line 251) `int bus_set_transient_string(Unit *u, const char *name, char **p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_bool` (function, line 252) `int bus_set_transient_bool(Unit *u, const char *name, bool *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_tristate` (function, line 253) `int bus_set_transient_tristate(Unit *u, const char *name, int *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_usec` (function, line 254) `int bus_set_transient_usec(Unit *u, const char *name, usec_t *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_usec_fix_0` (function, line 255) `int bus_set_transient_usec_fix_0(Unit *u, const char *name, usec_t *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_verify_manage_units_async_impl` (function, line 256) `int bus_verify_manage_units_async_impl(Manager *manager, const char *id, const char *verb, const char *polkit_message, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_manage_units_async_full` (function, line 257) `int bus_verify_manage_units_async_full(Unit *u, const char *verb, const char *polkit_message, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_manage_units_async` (function, line 258) `int bus_verify_manage_units_async(Manager *manager, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_manage_unit_files_async` (function, line 259) `int bus_verify_manage_unit_files_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_reload_daemon_async` (function, line 260) `int bus_verify_reload_daemon_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_set_environment_async` (function, line 261) `int bus_verify_set_environment_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_verify_bypass_dump_ratelimit_async` (function, line 262) `int bus_verify_bypass_dump_ratelimit_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error);`
  - `bus_read_mount_options` (function, line 263) `int bus_read_mount_options(sd_bus_message *message, sd_bus_error *reterr_error, MountOptions **ret_options, char **in_out_format_str, const char *separator);`
  - `bus_property_get_activation_details` (function, line 265) `int bus_property_get_activation_details(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `BUS_DEFINE_SET_TRANSIENT` (macro, line 18) `#define BUS_DEFINE_SET_TRANSIENT(function, bus_type, type, cast_type, fmt)`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (macro, line 45) `#define BUS_DEFINE_SET_TRANSIENT_IS_VALID(function, bus_type, type, cast_type, fmt, check)`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (macro, line 76) `#define BUS_DEFINE_SET_TRANSIENT_TO_STRING(function, bus_type, type, cast_type, fmt, to_string)`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (macro, line 109) `#define BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(function, bus_type, type, cast_type, fmt, to_string)`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (macro, line 145) `#define BUS_DEFINE_SET_TRANSIENT_PARSE(function, type, parse)`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE_PTR` (macro, line 178) `#define BUS_DEFINE_SET_TRANSIENT_PARSE_PTR(function, type, parse)`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (macro, line 211) `#define BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(function, check)`
- Depends on: `src/basic/string-util.h`, `src/core/core-forward.h`, `src/core/unit.h`, `src/systemd/sd-bus.h`
- Imported by: `src/core/dbus-automount.c`, `src/core/dbus-execute.c`, `src/core/dbus-job.c`, `src/core/dbus-kill.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-timer.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`

## src/core/dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_send_pending_reload_message` (function, line 53) `void bus_send_pending_reload_message(Manager *m)`
  - `signal_disconnected` (function, line 73) `static int signal_disconnected(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `signal_activation_request` (function, line 99) `static int signal_activation_request(sd_bus_message *message, void *userdata, sd_bus_error *ret_e...`
  - `mac_selinux_filter` (function, line 164) `static int mac_selinux_filter(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `find_unit` (function, line 224) `static int find_unit(Manager *m, sd_bus *bus, const char *path, Unit **unit, sd_bus_error *reterr...`
  - `bus_unit_find` (function, line 258) `static int bus_unit_find(sd_bus *bus, const char *path, const char *interface, void *userdata, vo...`
  - `bus_unit_interface_find` (function, line 269) `static int bus_unit_interface_find(sd_bus *bus, const char *path, const char *interface, void *us...`
  - `bus_unit_cgroup_find` (function, line 290) `static int bus_unit_cgroup_find(sd_bus *bus, const char *path, const char *interface, void *userd...`
  - `bus_cgroup_context_find` (function, line 314) `static int bus_cgroup_context_find(sd_bus *bus, const char *path, const char *interface, void *us...`
  - `bus_unit_exec_context_find` (function, line 340) `static int bus_unit_exec_context_find(sd_bus *bus, const char *path, const char *interface, void ...`
  - `bus_exec_context_find` (function, line 364) `static int bus_exec_context_find(sd_bus *bus, const char *path, const char *interface, void *user...`
  - `bus_kill_context_find` (function, line 386) `static int bus_kill_context_find(sd_bus *bus, const char *path, const char *interface, void *user...`
  - `bus_unit_enumerate` (function, line 412) `static int bus_unit_enumerate(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bu...`
  - `HASHMAP_FOREACH` (function, line 422) `HASHMAP_FOREACH(u, m->units)`
  - `bus_manager_introspect_implementations` (function, line 571) `int bus_manager_introspect_implementations(FILE *out, const char *pattern)`
  - `bus_setup_api_vtables` (function, line 579) `static int bus_setup_api_vtables(Manager *m, sd_bus *bus)`
  - `bus_setup_disconnected_match` (function, line 598) `static int bus_setup_disconnected_match(Manager *m, sd_bus *bus)`
  - `bus_on_connection` (function, line 618) `static int bus_on_connection(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `bus_track_coldplug` (function, line 747) `static int bus_track_coldplug(sd_bus *bus, sd_bus_track **t, char * const *l)`
  - `bus_setup_api` (function, line 765) `static int bus_setup_api(Manager *m, sd_bus *bus)`
  - `HASHMAP_FOREACH_KEY` (function, line 785) `HASHMAP_FOREACH_KEY(u, name, m->watch_bus)`
  - `bus_init_api` (function, line 818) `int bus_init_api(Manager *m)`
  - `bus_init_system` (function, line 863) `int bus_init_system(Manager *m)`
  - `bus_init_private` (function, line 894) `int bus_init_private(Manager *m)`
  - `destroy_bus` (function, line 958) `static void destroy_bus(Manager *m, sd_bus **bus)`
  - `HASHMAP_FOREACH` (function, line 970) `HASHMAP_FOREACH(u, m->watch_bus)`
  - `HASHMAP_FOREACH` (function, line 996) `HASHMAP_FOREACH(u, m->units)`
  - `bus_done_api` (function, line 1018) `void bus_done_api(Manager *m)`
  - `bus_done_system` (function, line 1022) `void bus_done_system(Manager *m)`
  - `bus_done_private` (function, line 1026) `void bus_done_private(Manager *m)`
  - `bus_done` (function, line 1040) `void bus_done(Manager *m)`
  - `bus_fdset_add_all` (function, line 1052) `int bus_fdset_add_all(Manager *m, FDSet *fds)`
  - `SET_FOREACH` (function, line 1075) `SET_FOREACH(b, m->private_buses)`
  - `bus_foreach_bus` (function, line 1091) `int bus_foreach_bus(
                Manager *m,
                sd_bus_track *subscribed2,
     ...`
  - `SET_FOREACH` (function, line 1105) `SET_FOREACH(b, m->private_buses)`
  - `bus_track_serialize` (function, line 1122) `void bus_track_serialize(sd_bus_track *t, FILE *f, const char *prefix)`
  - `manager_bus_n_queued_write` (function, line 1137) `uint64_t manager_bus_n_queued_write(Manager *m)`
  - `SET_FOREACH` (function, line 1144) `SET_FOREACH(b, m->private_buses)`
  - `vtable_dump_bus_properties` (function, line 1167) `static void vtable_dump_bus_properties(FILE *f, const sd_bus_vtable *table)`
  - `dump_bus_properties` (function, line 1179) `void dump_bus_properties(FILE *f)`
  - `assert` (function, line 56) `assert(m);`
  - `assert_se` (function, line 79) `assert_se(bus = sd_bus_message_get_bus(message));`
  - `log_notice` (function, line 82) `log_notice("Got disconnect on API bus.");`
  - `log_debug` (function, line 93) `log_debug("Got disconnect on private connection.");`
  - `bus_log_parse_error` (function, line 112) `bus_log_parse_error(r);`
  - `bus_log_create_error` (function, line 146) `bus_log_create_error(r);`
  - `bus_introspect_implementations` (function, line 573) `return bus_introspect_implementations( out, pattern, BUS_IMPLEMENTATIONS(&bus_manager_object, &manager_log_control_object));`
  - `bus_add_implementation` (function, line 595) `return bus_add_implementation(bus, &manager_log_control_object, m);`
  - `log_warning_errno` (function, line 632) `log_warning_errno(errno, "Failed to accept private connection, ignoring: %m");`
  - `log_warning` (function, line 638) `log_warning("Too many concurrent connections, refusing");`
  - `TAKE_FD` (function, line 655) `TAKE_FD(nfd);`
  - `log_oom` (function, line 733) `log_oom();`
  - `TAKE_PTR` (function, line 740) `TAKE_PTR(bus);`
  - `bus_track_add_name_many` (function, line 762) `return bus_track_add_name_many(*t, l);`
  - `WITH_UMASK` (function, line 932) `WITH_UMASK(0077) r = bind(fd, &sa.sa, sa_len);`
  - `strv_free_and_replace` (function, line 985) `strv_free_and_replace(m->subscribed_as_strv, subscribed);`
  - `RET_GATHER` (function, line 1110) `RET_GATHER(r, send_message(b, userdata));`
  - `fprintf` (function, line 1175) `fprintf(f, "%s\n", i->x.property.member);`
  - `CONNECTIONS_MAX` (macro, line 49) `#define CONNECTIONS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/umask-util.h`, `src/core/dbus-automount.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-device.h`, `src/core/dbus-execute.h`, `src/core/dbus-job.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-mount.h`, `src/core/dbus-path.h`, `src/core/dbus-scope.h`, `src/core/dbus-service.h`, `src/core/dbus-slice.h`, `src/core/dbus-socket.h`, `src/core/dbus-swap.h`, `src/core/dbus-target.h`, `src/core/dbus-timer.h`, `src/core/dbus-unit.h`, `src/core/dbus.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/fdset.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`

## src/core/dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_send_pending_reload_message` (function, line 5) `void bus_send_pending_reload_message(Manager *m);`
  - `bus_init_private` (function, line 7) `int bus_init_private(Manager *m);`
  - `bus_init_api` (function, line 9) `int bus_init_api(Manager *m);`
  - `bus_init_system` (function, line 10) `int bus_init_system(Manager *m);`
  - `bus_done_private` (function, line 11) `void bus_done_private(Manager *m);`
  - `bus_done_api` (function, line 13) `void bus_done_api(Manager *m);`
  - `bus_done_system` (function, line 14) `void bus_done_system(Manager *m);`
  - `bus_done` (function, line 15) `void bus_done(Manager *m);`
  - `bus_fdset_add_all` (function, line 16) `int bus_fdset_add_all(Manager *m, FDSet *fds);`
  - `bus_track_serialize` (function, line 18) `void bus_track_serialize(sd_bus_track *t, FILE *f, const char *prefix);`
  - `bus_foreach_bus` (function, line 20) `int bus_foreach_bus(Manager *m, sd_bus_track *subscribed2, int (*send_message)(sd_bus *bus, void *userdata), void *userdata);`
  - `manager_bus_n_queued_write` (function, line 22) `uint64_t manager_bus_n_queued_write(Manager *m);`
  - `dump_bus_properties` (function, line 24) `void dump_bus_properties(FILE *f);`
  - `bus_manager_introspect_implementations` (function, line 26) `int bus_manager_introspect_implementations(FILE *out, const char *pattern);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/job.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit-serialize.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`

## src/core/device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_by_path` (function, line 33) `static int device_by_path(Manager *m, const char *path, Unit **ret)`
  - `device_unset_sysfs` (function, line 54) `static void device_unset_sysfs(Device *d)`
  - `device_set_sysfs` (function, line 82) `static int device_set_sysfs(Device *d, const char *sysfs)`
  - `device_init` (function, line 118) `static void device_init(Unit *u)`
  - `device_done` (function, line 135) `static void device_done(Unit *u)`
  - `device_load` (function, line 144) `static int device_load(Unit *u)`
  - `device_set_state` (function, line 162) `static void device_set_state(Device *d, DeviceState state)`
  - `device_found_changed` (function, line 182) `static void device_found_changed(Device *d, DeviceFound previous, DeviceFound now)`
  - `device_update_found_one` (function, line 202) `static void device_update_found_one(Device *d, DeviceFound found, DeviceFound mask)`
  - `device_update_found_by_sysfs` (function, line 225) `static void device_update_found_by_sysfs(Manager *m, const char *sysfs, DeviceFound found, Device...`
  - `device_update_found_by_name` (function, line 239) `static void device_update_found_by_name(Manager *m, const char *path, DeviceFound found, DeviceFo...`
  - `device_coldplug` (function, line 254) `static int device_coldplug(Unit *u)`
  - `device_coldplug` (function, line 291) `*   device_coldplug() and device_catchup() are called. Hence, let's conditionalize the operations...`
  - `device_update_found_one` (function, line 313) `* device_update_found_one() does nothing in most cases. See issue #25106. Note that the
         ...`
  - `device_catchup` (function, line 331) `static void device_catchup(Unit *u)`
  - `device_found_to_string_many` (function, line 361) `static int device_found_to_string_many(DeviceFound flags, char **ret)`
  - `FOREACH_ELEMENT` (function, line 367) `FOREACH_ELEMENT(i, device_found_map)`
  - `device_found_from_string_many` (function, line 380) `static int device_found_from_string_many(const char *name, DeviceFound *ret)`
  - `FOREACH_ELEMENT` (function, line 396) `FOREACH_ELEMENT(i, device_found_map)
                        if (streq(word, i->name))`
  - `device_serialize` (function, line 412) `static int device_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `device_deserialize_item` (function, line 433) `static int device_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `device_dump` (function, line 475) `static void device_dump(Unit *u, FILE *f, const char *prefix)`
  - `device_active_state` (function, line 499) `static UnitActiveState device_active_state(Unit *u)`
  - `device_sub_state_to_string` (function, line 505) `static const char *device_sub_state_to_string(Unit *u)`
  - `device_update_description` (function, line 511) `static int device_update_description(Unit *u, sd_device *dev, const char *path)`
  - `device_add_udev_wants` (function, line 542) `static int device_add_udev_wants(Unit *u, sd_device *dev)`
  - `device_is_bound_by_mounts` (function, line 628) `static bool device_is_bound_by_mounts(Device *d, sd_device *dev)`
  - `device_upgrade_mount_deps` (function, line 643) `static void device_upgrade_mount_deps(Unit *u)`
  - `HASHMAP_FOREACH_KEY` (function, line 652) `HASHMAP_FOREACH_KEY(v, other, unit_get_dependencies(u, UNIT_REQUIRED_BY))`
  - `device_setup_unit` (function, line 662) `static int device_setup_unit(Manager *m, sd_device *dev, const char *path, bool main, Set **units)`
  - `device_is_ready` (function, line 751) `static bool device_is_ready(sd_device *dev)`
  - `device_setup_devlink_unit_one` (function, line 785) `static int device_setup_devlink_unit_one(Manager *m, const char *devlink, Set **ready_units, Set ...`
  - `device_setup_extra_units` (function, line 812) `static int device_setup_extra_units(Manager *m, sd_device *dev, Set **ready_units, Set **not_read...`
  - `FOREACH_DEVICE_DEVLINK` (function, line 831) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `STRV_FOREACH` (function, line 854) `STRV_FOREACH(alias, aliases)`
  - `LIST_FOREACH` (function, line 873) `LIST_FOREACH(same_sysfs, d, l)`
  - `device_setup_units` (function, line 899) `static int device_setup_units(Manager *m, sd_device *dev, Set **ret_ready_units, Set **ret_not_re...`
  - `device_following` (function, line 968) `static Unit *device_following(Unit *u)`
  - `LIST_FOREACH_BACKWARDS` (function, line 979) `LIST_FOREACH_BACKWARDS(same_sysfs, other, d->same_sysfs_prev)`
  - `device_following_set` (function, line 989) `static int device_following_set(Unit *u, Set **ret)`
  - `LIST_FOREACH` (function, line 1005) `LIST_FOREACH(same_sysfs, other, d->same_sysfs_next)`
  - `LIST_FOREACH_BACKWARDS` (function, line 1011) `LIST_FOREACH_BACKWARDS(same_sysfs, other, d->same_sysfs_prev)`
  - `device_shutdown` (function, line 1021) `static void device_shutdown(Manager *m)`
  - `device_enumerate` (function, line 1028) `static void device_enumerate(Manager *m)`
  - `FOREACH_DEVICE` (function, line 1072) `FOREACH_DEVICE(e, dev)`
  - `SET_FOREACH` (function, line 1092) `SET_FOREACH(d, ready_units)`
  - `device_propagate_reload` (function, line 1110) `static void device_propagate_reload(Manager *m, Device *d)`
  - `device_remove_old_on_move` (function, line 1124) `static void device_remove_old_on_move(Manager *m, sd_device *dev)`
  - `device_dispatch_io` (function, line 1143) `static int device_dispatch_io(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `device_found_node` (function, line 1235) `void device_found_node(Manager *m, const char *node, DeviceFound found, DeviceFound mask)`
  - `device_shall_be_bound_by` (function, line 1281) `bool device_shall_be_bound_by(Unit *device, Unit *u)`
  - `assert` (function, line 38) `assert(m);`
  - `hashmap_remove` (function, line 73) `hashmap_remove(devices, d->sysfs);`
  - `LIST_PREPEND` (function, line 105) `LIST_PREPEND(same_sysfs, first, d);`
  - `LIST_REMOVE` (function, line 109) `LIST_REMOVE(same_sysfs, first, d);`
  - `unit_add_to_dbus_queue` (function, line 114) `unit_add_to_dbus_queue(u);`
  - `unit_notify` (function, line 179) `unit_notify(UNIT(d), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `log_unit_debug` (function, line 471) `log_unit_debug(u, "Unknown serialization key: %s", key);`
  - `fprintf` (function, line 484) `fprintf(f, "%sDevice State: %s\n" "%sDevice Path: %s\n" "%sSysfs Path: %s\n" "%sFound: %s\n", prefix, device_state_to_string(d->state), prefix, strna(d->path), prefix, strna(d->sysfs), prefix, strna(s`
  - `device_state_to_string` (function, line 508) `return device_state_to_string(d->state);`
  - `strv_free_and_replace` (function, line 625) `return strv_free_and_replace(d->wants_property, added);`
  - `devlink` (function, line 696) `* devices have the same devlink (e.g. /dev/disk/by-uuid/xxxx), adding/updating/removing one of the * device causes syspath change. Hence, let's always update sysfs path. */ /* Let's remove all depende`
  - `unit_add_to_load_queue` (function, line 709) `unit_add_to_load_queue(u);`
  - `TAKE_PTR` (function, line 747) `TAKE_PTR(new_unit);`
  - `log_device_debug` (function, line 764) `log_device_debug(dev, "Device busy: device is renaming");`
  - `set_ensure_put` (function, line 809) `return set_ensure_put(not_ready_units, NULL, DEVICE(u));`
  - `log_device_warning` (function, line 856) `log_device_warning(dev, "The alias \"%s\" specified in SYSTEMD_ALIAS is not an absolute path, ignoring.", *alias);`
  - `UNIT` (function, line 986) `return UNIT(first);`
  - `log_error_errno` (function, line 1038) `log_error_errno(r, "Failed to allocate device monitor: %m");`
  - `log_device_debug_errno` (function, line 1081) `log_device_debug_errno(dev, r, "Failed to get syspath of enumerated device, ignoring: %m");`
  - `log_device_uevent` (function, line 1153) `log_device_uevent(dev, "Processing udev action");`
  - `log_device_warning_errno` (function, line 1158) `log_device_warning_errno(dev, r, "Failed to get device syspath, ignoring: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/dbus-unit.h`, `src/core/device.h`, `src/core/manager.h`, `src/core/swap.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/serialize.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 19)
  - `DeviceFound` (enum, line 11)
  - `meta` (type_alias, line 18) `typedef struct Device { Unit meta;`
  - `LIST_FIELDS` (function, line 27) `LIST_FIELDS(struct Device, same_sysfs);`
  - `device_found_node` (function, line 41) `void device_found_node(Manager *m, const char *node, DeviceFound found, DeviceFound mask);`
  - `device_shall_be_bound_by` (function, line 43) `bool device_shall_be_bound_by(Unit *device, Unit *u);`
  - `DEFINE_CAST` (function, line 44) `DEFINE_CAST(DEVICE, Device);`
  - `device_vtable` (variable, line 39) `extern const UnitVTable device_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-device.c`, `src/core/device.c`, `src/core/mount.c`, `src/core/swap.c`

## src/core/dynamic-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dynamic_user_free` (function, line 34) `DynamicUser* dynamic_user_free(DynamicUser *d)`
  - `dynamic_user_add` (function, line 45) `static int dynamic_user_add(Manager *m, const char *name, int storage_socket[static 2], DynamicUs...`
  - `dynamic_user_acquire` (function, line 84) `static int dynamic_user_acquire(Manager *m, const char *name, DynamicUser** ret)`
  - `pick_uid` (function, line 148) `static int pick_uid(char **suggested_paths, const char *name, uid_t *ret_uid)`
  - `IOVEC_MAKE_STRING` (function, line 270) `IOVEC_MAKE_STRING(name),
                                    IOVEC_MAKE((char[1])`
  - `dynamic_user_pop` (function, line 288) `static int dynamic_user_pop(DynamicUser *d, uid_t *ret_uid, int *ret_lock_fd)`
  - `dynamic_user_push` (function, line 313) `static int dynamic_user_push(DynamicUser *d, uid_t uid, int lock_fd)`
  - `unlink_uid_lock` (function, line 322) `static void unlink_uid_lock(int lock_fd, uid_t uid)`
  - `dynamic_user_realize` (function, line 332) `static int dynamic_user_realize(
                DynamicUser *d,
                char **suggested...`
  - `dynamic_user_current` (function, line 465) `int dynamic_user_current(DynamicUser *d, uid_t *ret)`
  - `dynamic_user_unref` (function, line 495) `static DynamicUser* dynamic_user_unref(DynamicUser *d)`
  - `dynamic_user_close` (function, line 509) `static int dynamic_user_close(DynamicUser *d)`
  - `dynamic_user_destroy` (function, line 536) `static DynamicUser* dynamic_user_destroy(DynamicUser *d)`
  - `dynamic_user_serialize_one` (function, line 554) `int dynamic_user_serialize_one(DynamicUser *d, const char *key, FILE *f, FDSet *fds)`
  - `dynamic_user_serialize` (function, line 580) `int dynamic_user_serialize(Manager *m, FILE *f, FDSet *fds)`
  - `dynamic_user_deserialize_one` (function, line 593) `void dynamic_user_deserialize_one(Manager *m, const char *value, FDSet *fds, DynamicUser **ret)`
  - `dynamic_user_vacuum` (function, line 630) `void dynamic_user_vacuum(Manager *m, bool close_user)`
  - `HASHMAP_FOREACH` (function, line 639) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `dynamic_user_lookup_uid` (function, line 652) `int dynamic_user_lookup_uid(Manager *m, uid_t uid, char **ret)`
  - `dynamic_user_lookup_name` (function, line 684) `int dynamic_user_lookup_name(Manager *m, const char *name, uid_t *ret)`
  - `dynamic_creds_make` (function, line 713) `int dynamic_creds_make(Manager *m, const char *user, const char *group, DynamicCreds **ret)`
  - `dynamic_creds_realize` (function, line 751) `int dynamic_creds_realize(DynamicCreds *creds, char **suggested_paths, uid_t *uid, gid_t *gid)`
  - `dynamic_creds_unref` (function, line 779) `DynamicCreds* dynamic_creds_unref(DynamicCreds *creds)`
  - `dynamic_creds_destroy` (function, line 789) `DynamicCreds* dynamic_creds_destroy(DynamicCreds *creds)`
  - `dynamic_creds_done` (function, line 799) `void dynamic_creds_done(DynamicCreds *creds)`
  - `dynamic_creds_close` (function, line 808) `void dynamic_creds_close(DynamicCreds *creds)`
  - `DEFINE_TRIVIAL_REF_FUNC` (function, line 32) `DEFINE_TRIVIAL_REF_FUNC(DynamicUser, dynamic_user);`
  - `safe_close_pair` (function, line 41) `safe_close_pair(d->storage_socket);`
  - `mfree` (function, line 43) `return mfree(d);`
  - `assert` (function, line 49) `assert(m || ret);`
  - `strcpy` (function, line 63) `strcpy(d->name, name);`
  - `free` (function, line 72) `free(d);`
  - `lock` (function, line 113) `* the UID lock on disk is protected via a BSD file lock (i.e. an fd-bound lock), so that the lock is kept in * place as long as there's a reference to the fd open. The lock on the storage socket pair `
  - `random_bytes` (function, line 221) `random_bytes(&candidate, sizeof(candidate));`
  - `assert_not_reached` (function, line 224) `default: assert_not_reached();`
  - `xsprintf` (function, line 232) `xsprintf(lock_path, "/run/systemd/dynamic-uid/" UID_FMT, candidate);`
  - `TAKE_FD` (function, line 282) `return TAKE_FD(lock_fd);`
  - `send_one_fd_iov` (function, line 320) `return send_one_fd_iov(d->storage_socket[1], lock_fd, &iov, 1, MSG_DONTWAIT);`
  - `CLEANUP_POSIX_UNLOCK` (function, line 355) `CLEANUP_POSIX_UNLOCK(d->storage_socket[0]);`
  - `safe_close` (function, line 434) `safe_close(uid_lock_fd);`
  - `log_debug` (function, line 606) `log_debug("Unable to parse dynamic user line.");`
  - `log_debug_errno` (function, line 620) `log_debug_errno(r, "Failed to add dynamic user: %m");`
  - `UID_CLAMP_INTO_RANGE` (macro, line 31) `#define UID_CLAMP_INTO_RANGE(rnd)`
- Depends on: `src/basic/errno-list.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/lock-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/core/dynamic-user.h`, `src/core/manager.h`, `src/shared/clean-ipc.h`, `src/shared/fdset.h`, `src/shared/serialize.h`

## src/core/dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DynamicUser` (struct, line 9)
  - `DynamicCreds` (struct, line 20)
  - `dynamic_user_serialize` (function, line 25) `int dynamic_user_serialize(Manager *m, FILE *f, FDSet *fds);`
  - `dynamic_user_serialize_one` (function, line 27) `int dynamic_user_serialize_one(DynamicUser *d, const char *key, FILE *f, FDSet *fds);`
  - `dynamic_user_deserialize_one` (function, line 28) `void dynamic_user_deserialize_one(Manager *m, const char *value, FDSet *fds, DynamicUser **ret);`
  - `dynamic_user_free` (function, line 29) `DynamicUser* dynamic_user_free(DynamicUser *d);`
  - `dynamic_user_vacuum` (function, line 30) `void dynamic_user_vacuum(Manager *m, bool close_user);`
  - `dynamic_user_current` (function, line 31) `int dynamic_user_current(DynamicUser *d, uid_t *ret);`
  - `dynamic_user_lookup_uid` (function, line 33) `int dynamic_user_lookup_uid(Manager *m, uid_t uid, char **ret);`
  - `dynamic_user_lookup_name` (function, line 34) `int dynamic_user_lookup_name(Manager *m, const char *name, uid_t *ret);`
  - `dynamic_creds_make` (function, line 35) `int dynamic_creds_make(Manager *m, const char *user, const char *group, DynamicCreds **ret);`
  - `dynamic_creds_realize` (function, line 37) `int dynamic_creds_realize(DynamicCreds *creds, char **suggested_paths, uid_t *uid, gid_t *gid);`
  - `dynamic_creds_unref` (function, line 38) `DynamicCreds *dynamic_creds_unref(DynamicCreds *creds);`
  - `dynamic_creds_destroy` (function, line 40) `DynamicCreds *dynamic_creds_destroy(DynamicCreds *creds);`
  - `dynamic_creds_done` (function, line 41) `void dynamic_creds_done(DynamicCreds *creds);`
  - `dynamic_creds_close` (function, line 42) `void dynamic_creds_close(DynamicCreds *creds);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 43) `DEFINE_TRIVIAL_CLEANUP_FUNC(DynamicCreds*, dynamic_creds_unref);`
  - `DECLARE_TRIVIAL_REF_FUNC` (function, line 46) `DECLARE_TRIVIAL_REF_FUNC(DynamicUser, dynamic_user);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dynamic-user.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`

## src/core/efi-random.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lock_down_efi_variables` (function, line 11) `void lock_down_efi_variables(void)`
- Depends on: `src/basic/chattr-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/core/efi-random.h`, `src/include/override/fcntl.h`

## src/core/efi-random.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lock_down_efi_variables` (function, line 3) `void lock_down_efi_variables(void);`
- Imported by: `src/core/efi-random.c`, `src/core/main.c`

## src/core/emergency-action.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_and_status` (function, line 32) `static void log_and_status(
                Manager *m,
                EmergencyAction action,
 ...`
  - `emergency_action` (function, line 69) `void emergency_action(
                Manager *m,
                EmergencyAction action,
      ...`
  - `parse_emergency_action` (function, line 235) `int parse_emergency_action(
                const char *value,
                RuntimeScope runti...`
  - `assert` (function, line 39) `assert(m);`
  - `log_full` (function, line 43) `log_full(FLAGS_SET(flags, EMERGENCY_ACTION_WARN) ? LOG_WARNING : LOG_DEBUG, "%s: %s", message, reason);`
  - `IN_SET` (function, line 48) `IN_SET(action, EMERGENCY_ACTION_EXIT_FORCE, EMERGENCY_ACTION_REBOOT_FORCE, EMERGENCY_ACTION_REBOOT_IMMEDIATE, EMERGENCY_ACTION_POWEROFF_FORCE, EMERGENCY_ACTION_POWEROFF_IMMEDIATE, EMERGENCY_ACTION_SOF`
  - `log_notice` (function, line 99) `log_notice("Shutdown is already active. Skipping emergency action request %s.", emergency_action_table[action]);`
  - `log_warning` (function, line 106) `log_warning("Watchdog disabled! Not acting on: %s", reason);`
  - `sync` (function, line 128) `sync();`
  - `log_info` (function, line 132) `log_info("Rebooting with argument '%s'.", reboot_arg);`
  - `log_warning_errno` (function, line 134) `log_warning_errno(errno, "Failed to reboot with parameter, retrying without: %m");`
  - `assert_not_reached` (function, line 228) `default: assert_not_reached();`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 233) `DEFINE_STRING_TABLE_LOOKUP(emergency_action, EmergencyAction);`
- Depends on: `src/basic/ansi-color.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/virt.h`, `src/core/emergency-action.h`, `src/core/manager.h`, `src/shared/reboot-util.h`

## src/core/emergency-action.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EmergencyAction` (enum, line 6)
  - `EmergencyActionFlags` (enum, line 28)
  - `emergency_action` (function, line 34) `void emergency_action( Manager *m, EmergencyAction action, EmergencyActionFlags flags, const char *reboot_arg, int exit_status, const char *reason);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 42) `DECLARE_STRING_TABLE_LOOKUP(emergency_action, EmergencyAction);`
  - `parse_emergency_action` (function, line 44) `int parse_emergency_action(const char *value, RuntimeScope runtime_scope, EmergencyAction *ret);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/emergency-action.c`, `src/core/main.c`, `src/core/unit.h`, `src/test/test-emergency-action.c`

## src/core/exec-credential.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SetupCredentialsContext` (struct, line 319)
  - `LoadCredentialArguments` (struct, line 336)
  - `CredentialSearchPath` (enum, line 347)
  - `scope` (type_alias, line 318) `typedef struct SetupCredentialsContext { RuntimeScope scope;`
  - `exec_set_credential_free` (function, line 39) `ExecSetCredential* exec_set_credential_free(ExecSetCredential *sc)`
  - `exec_load_credential_free` (function, line 48) `ExecLoadCredential* exec_load_credential_free(ExecLoadCredential *lc)`
  - `exec_import_credential_free` (function, line 57) `ExecImportCredential* exec_import_credential_free(ExecImportCredential *ic)`
  - `exec_import_credential_hash_func` (function, line 66) `static void exec_import_credential_hash_func(const ExecImportCredential *ic, struct siphash *state)`
  - `exec_import_credential_compare_func` (function, line 75) `static int exec_import_credential_compare_func(const ExecImportCredential *a, const ExecImportCre...`
  - `exec_context_put_load_credential` (function, line 105) `int exec_context_put_load_credential(ExecContext *c, const char *id, const char *path, bool encry...`
  - `exec_context_put_set_credential` (function, line 146) `int exec_context_put_set_credential(
                ExecContext *c,
                const char *...`
  - `exec_context_put_import_credential` (function, line 195) `int exec_context_put_import_credential(ExecContext *c, const char *glob, const char *rename)`
  - `exec_params_need_credentials` (function, line 232) `bool exec_params_need_credentials(const ExecParameters *p)`
  - `exec_context_has_credentials` (function, line 238) `bool exec_context_has_credentials(const ExecContext *c)`
  - `mount_point_is_credentials` (function, line 246) `bool mount_point_is_credentials(const char *runtime_prefix, const char *path)`
  - `get_credential_directory` (function, line 259) `static int get_credential_directory(
                const char *runtime_prefix,
                ...`
  - `exec_context_get_credential_directory` (function, line 281) `int exec_context_get_credential_directory(
                const ExecContext *context,
          ...`
  - `exec_context_destroy_credentials` (function, line 300) `int exec_context_destroy_credentials(const ExecContext *c, const char *runtime_prefix, const char...`
  - `credential_search_path` (function, line 354) `static int credential_search_path(
                const SetupCredentialsContext *context,
      ...`
  - `write_credential` (function, line 409) `static int write_credential(
                int dfd,
                const char *id,
           ...`
  - `maybe_decrypt_and_write_credential` (function, line 453) `static int maybe_decrypt_and_write_credential(
                LoadCredentialArguments *args,
   ...`
  - `load_credential_glob` (function, line 538) `static int load_credential_glob(
                LoadCredentialArguments *args,
                c...`
  - `STRV_FOREACH` (function, line 551) `STRV_FOREACH(d, search_path)`
  - `STRV_FOREACH` (function, line 565) `STRV_FOREACH(p, paths)`
  - `load_credential` (function, line 617) `static int load_credential(
                LoadCredentialArguments *args,
                const ...`
  - `load_cred_recurse_dir_cb` (function, line 738) `static int load_cred_recurse_dir_cb(
                RecurseDirEvent event,
                const...`
  - `device_nodes_restricted` (function, line 783) `static bool device_nodes_restricted(
                const ExecContext *c,
                const ...`
  - `acquire_credentials` (function, line 803) `static int acquire_credentials(
                const SetupCredentialsContext *context,
         ...`
  - `HASHMAP_FOREACH` (function, line 825) `HASHMAP_FOREACH(lc, context->exec_context->load_credentials)`
  - `ORDERED_SET_FOREACH` (function, line 864) `ORDERED_SET_FOREACH(ic, context->exec_context->import_credentials)`
  - `HASHMAP_FOREACH` (function, line 901) `HASHMAP_FOREACH(sc, context->exec_context->set_credentials)`
  - `credentials_dir_finalize_permissions` (function, line 918) `static int credentials_dir_finalize_permissions(int dfd, uid_t uid, gid_t gid, bool ownership_ok)`
  - `setup_credentials_plain_dir` (function, line 947) `static int setup_credentials_plain_dir(
                const SetupCredentialsContext *context,
 ...`
  - `setup_credentials_internal` (function, line 1011) `static int setup_credentials_internal(
                const SetupCredentialsContext *context,
  ...`
  - `exec_setup_credentials` (function, line 1108) `int exec_setup_credentials(
                const ExecContext *context,
                const CGr...`
  - `refresh_credentials_in_namespace_child` (function, line 1167) `static int refresh_credentials_in_namespace_child(int cfd, const char *cred_dir)`
  - `unit_refresh_credentials` (function, line 1203) `int unit_refresh_credentials(Unit *u)`
  - `free` (function, line 43) `free(sc->id);`
  - `mfree` (function, line 46) `return mfree(sc);`
  - `assert` (function, line 68) `assert(ic);`
  - `siphash24_compress_string` (function, line 70) `siphash24_compress_string(ic->glob, state);`
  - `strcmp_ptr` (function, line 85) `return strcmp_ptr(a->rename, b->rename);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 88) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( exec_set_credential_hash_ops, char, string_hash_func, string_compare_func, ExecSetCredential, exec_set_credential_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 98) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( exec_import_credential_hash_ops, ExecImportCredential, exec_import_credential_hash_func, exec_import_credential_compare_func, exec_import_credential_free);`
  - `TAKE_PTR` (function, line 140) `TAKE_PTR(lc);`
  - `free_and_replace` (function, line 166) `free_and_replace(old->data, data);`
  - `path_startswith` (function, line 256) `return path_startswith(e, "credentials");`
  - `log_debug` (function, line 403) `log_debug("Credential search path is: %s", strempty(t));`
  - `that` (function, line 442) `* support that (e.g. ramfs), then we can use file ownership instead. But that's * only safe if we can then re-mount the whole thing read-only, so that the user * can no longer chmod() the file to gain`
  - `now` (function, line 484) `now(CLOCK_REALTIME), /* tpm2_device= */ NULL, /* tpm2_signature_path= */ NULL, getuid(), &IOVEC_MAKE(data, size), flags, &plaintext);`
  - `assert_not_reached` (function, line 509) `default: assert_not_reached();`
  - `log_warning_errno` (function, line 515) `log_warning_errno(r, "Unable to decrypt credential '%s', skipping: %m", id);`
  - `log_full_errno` (function, line 728) `log_full_errno(in_set_credentials ? LOG_DEBUG : LOG_INFO, r, "Couldn't read inherited credential '%s', skipping: %m", path);`
  - `log_debug_errno` (function, line 996) `log_debug_errno(r, "Credential dir '%s' already populated, exchanging with workspace.", cred_dir);`
  - `setup_namespace` (function, line 1175) `* * Note that setup_namespace() always installs a mount for cred dir, hence path_is_mount_point() * is the appropriate check here. */ r = path_is_mount_point(cred_dir);`
  - `log_full_errno_zerook` (function, line 1180) `log_full_errno_zerook(LOG_WARNING, r, "Credentials tree in the unit mount namespace is masked, skipping refresh.");`
  - `log_error_errno` (function, line 1225) `return log_error_errno(errno, "Failed to check if credentials dir '%s' exists: %m", cred_dir);`
  - `MANAGER_IS_USER` (function, line 1241) `MANAGER_IS_USER(u->manager) ? &userns_fd : NULL, &root_fd);`
  - `report_errno_and_exit` (function, line 1264) `report_errno_and_exit(tunnel_fds[1], r);`
  - `open_tree` (function, line 1320) `* the mount tree using open_tree() */ if (setns(userns_fd, CLONE_NEWUSER) < 0) return log_error_errno(errno, "Failed to enter user namespace: %m");`
- Depends on: `src/basic/errno-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/recurse-dir.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/cgroup.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/unit.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/acl-util.h`, `src/shared/creds-util.h`, `src/shared/label-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/rm-rf.h`

## src/core/exec-credential.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExecLoadCredential` (struct, line 7)
  - `ExecSetCredential` (struct, line 14)
  - `ExecImportCredential` (struct, line 21)
  - `exec_set_credential_free` (function, line 25) `ExecSetCredential* exec_set_credential_free(ExecSetCredential *sc);`
  - `exec_load_credential_free` (function, line 28) `ExecLoadCredential* exec_load_credential_free(ExecLoadCredential *lc);`
  - `exec_import_credential_free` (function, line 31) `ExecImportCredential* exec_import_credential_free(ExecImportCredential *ic);`
  - `exec_context_put_load_credential` (function, line 34) `int exec_context_put_load_credential(ExecContext *c, const char *id, const char *path, bool encrypted);`
  - `exec_context_put_set_credential` (function, line 36) `int exec_context_put_set_credential( ExecContext *c, const char *id, void *data_consume, size_t size, bool encrypted);`
  - `exec_context_put_import_credential` (function, line 42) `int exec_context_put_import_credential(ExecContext *c, const char *glob, const char *rename);`
  - `exec_params_need_credentials` (function, line 43) `bool exec_params_need_credentials(const ExecParameters *p);`
  - `exec_context_has_credentials` (function, line 45) `bool exec_context_has_credentials(const ExecContext *c);`
  - `exec_context_get_credential_directory` (function, line 47) `int exec_context_get_credential_directory( const ExecContext *context, const ExecParameters *params, const char *unit, char **ret);`
  - `exec_context_destroy_credentials` (function, line 53) `int exec_context_destroy_credentials(const ExecContext *c, const char *runtime_prefix, const char *unit);`
  - `exec_setup_credentials` (function, line 55) `int exec_setup_credentials( const ExecContext *context, const CGroupContext *cgroup_context, const ExecParameters *params, uid_t uid, gid_t gid);`
  - `unit_refresh_credentials` (function, line 62) `int unit_refresh_credentials(Unit *u);`
  - `mount_point_is_credentials` (function, line 64) `bool mount_point_is_credentials(const char *runtime_prefix, const char *path);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/load-fragment.c`, `src/core/mount.c`, `src/core/service.c`, `src/core/unit.c`, `src/core/varlink-execute.c`

## src/core/exec-invoke.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `AskPasswordConvData` (struct, line 1098)
  - `flag_fds` (function, line 101) `static int flag_fds(
                const int fds[],
                size_t n_socket_fds,
      ...`
  - `open_null_as` (function, line 134) `static int open_null_as(int flags, int nfd)`
  - `connect_journal_socket` (function, line 146) `static int connect_journal_socket(
                int fd,
                const char *log_namesp...`
  - `exec_output_forward_to_console` (function, line 194) `static bool exec_output_forward_to_console(ExecOutput o)`
  - `exec_output_forward_to_kmsg` (function, line 200) `static bool exec_output_forward_to_kmsg(ExecOutput o)`
  - `connect_logger_as` (function, line 206) `static int connect_logger_as(
                const ExecContext *context,
                const E...`
  - `open_terminal_as` (function, line 257) `static int open_terminal_as(const char *path, int flags, int nfd)`
  - `acquire_path` (function, line 270) `static int acquire_path(const char *path, int flags, mode_t mode)`
  - `fixup_input` (function, line 312) `static int fixup_input(
                const ExecContext *context,
                bool apply_tt...`
  - `setup_input` (function, line 331) `static int setup_input(
                const ExecContext *context,
                const ExecPar...`
  - `can_inherit_stderr_from_stdout` (function, line 439) `static bool can_inherit_stderr_from_stdout(const ExecContext *context)`
  - `maybe_inherit_stdout_from_stdin` (function, line 466) `static int maybe_inherit_stdout_from_stdin(const ExecContext *context, ExecInput i)`
  - `setup_output` (function, line 501) `static int setup_output(
                const ExecContext *context,
                const ExecPa...`
  - `chown_terminal` (function, line 658) `static int chown_terminal(int fd, uid_t uid)`
  - `setup_confirm_stdio` (function, line 675) `static int setup_confirm_stdio(
                const ExecContext *context,
                const...`
  - `write_confirm_error_fd` (function, line 726) `static void write_confirm_error_fd(int err, int fd, const char *unit_id)`
  - `write_confirm_error` (function, line 739) `static void write_confirm_error(int err, const char *vc, const char *unit_id)`
  - `restore_confirm_stdio` (function, line 751) `static int restore_confirm_stdio(int *saved_stdin, int *saved_stdout)`
  - `confirm_spawn_disabled` (function, line 779) `static bool confirm_spawn_disabled(void)`
  - `ask_for_confirmation` (function, line 783) `static int ask_for_confirmation(const ExecContext *context, const ExecParameters *params, const c...`
  - `get_fixed_user` (function, line 879) `static int get_fixed_user(
                const char *user_or_uid,
                bool prefer_n...`
  - `get_fixed_group` (function, line 904) `static int get_fixed_group(
                const char *group_or_gid,
                const char ...`
  - `get_supplementary_groups` (function, line 924) `static int get_supplementary_groups(
                const ExecContext *c,
                const ...`
  - `STRV_FOREACH` (function, line 987) `STRV_FOREACH(i, c->supplementary_groups)`
  - `enforce_groups` (function, line 1013) `static int enforce_groups(gid_t gid, const gid_t *supplementary_gids, int ngids)`
  - `set_securebits` (function, line 1032) `static int set_securebits(unsigned bits, unsigned mask)`
  - `enforce_user` (function, line 1051) `static int enforce_user(
                const ExecContext *context,
                uid_t uid,
 ...`
  - `pam_response_free_array` (function, line 1088) `static void pam_response_free_array(struct pam_response *responses, size_t n_responses)`
  - `ask_password_conv` (function, line 1102) `static int ask_password_conv(
                int num_msg,
                const struct pam_messa...`
  - `pam_close_session_and_delete_credentials` (function, line 1198) `static int pam_close_session_and_delete_credentials(pam_handle_t *pamh, int flags)`
  - `attach_to_subcgroup` (function, line 1215) `static int attach_to_subcgroup(
                const ExecContext *context,
                const...`
  - `exec_context_get_tty_for_pam` (function, line 1257) `static int exec_context_get_tty_for_pam(const ExecContext *context, char **ret)`
  - `setup_pam` (function, line 1320) `static int setup_pam(
                const ExecContext *context,
                const CGroupCon...`
  - `STRV_FOREACH` (function, line 1390) `STRV_FOREACH(nv, *env)`
  - `rename_process_from_path` (function, line 1540) `static void rename_process_from_path(const char *path)`
  - `context_has_address_families` (function, line 1567) `static bool context_has_address_families(const ExecContext *c)`
  - `context_has_syscall_filters` (function, line 1574) `static bool context_has_syscall_filters(const ExecContext *c)`
  - `context_has_syscall_logs` (function, line 1581) `static bool context_has_syscall_logs(const ExecContext *c)`
  - `context_has_seccomp` (function, line 1588) `static bool context_has_seccomp(const ExecContext *c)`
  - `context_has_no_new_privileges` (function, line 1609) `static bool context_has_no_new_privileges(const ExecContext *c)`
  - `seccomp_allows_drop_privileges` (function, line 1623) `static bool seccomp_allows_drop_privileges(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1637) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `skip_seccomp_unavailable` (function, line 1656) `static bool skip_seccomp_unavailable(const char *msg)`
  - `apply_syscall_filter` (function, line 1666) `static int apply_syscall_filter(const ExecContext *c, const ExecParameters *p)`
  - `apply_syscall_log` (function, line 1699) `static int apply_syscall_log(const ExecContext *c, const ExecParameters *p)`
  - `apply_syscall_archs` (function, line 1724) `static int apply_syscall_archs(const ExecContext *c, const ExecParameters *p)`
  - `apply_address_families` (function, line 1737) `static int apply_address_families(const ExecContext *c, const ExecParameters *p)`
  - `apply_memory_deny_write_execute` (function, line 1750) `static int apply_memory_deny_write_execute(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_realtime` (function, line 1776) `static int apply_restrict_realtime(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_suid_sgid` (function, line 1789) `static int apply_restrict_suid_sgid(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_sysctl` (function, line 1802) `static int apply_protect_sysctl(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_kernel_modules` (function, line 1818) `static int apply_protect_kernel_modules(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_kernel_logs` (function, line 1833) `static int apply_protect_kernel_logs(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_clock` (function, line 1846) `static int apply_protect_clock(const ExecContext *c, const ExecParameters *p)`
  - `apply_private_devices` (function, line 1859) `static int apply_private_devices(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_namespaces` (function, line 1874) `static int apply_restrict_namespaces(const ExecContext *c, const ExecParameters *p)`
  - `apply_lock_personality` (function, line 1887) `static int apply_lock_personality(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_filesystems` (function, line 1917) `static int apply_restrict_filesystems(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_hostname` (function, line 1940) `static int apply_protect_hostname(const ExecContext *c, const ExecParameters *p, int *ret_exit_st...`
  - `do_idle_pipe_dance` (function, line 1987) `static void do_idle_pipe_dance(int idle_pipe[static 4])`
  - `build_environment` (function, line 2027) `static int build_environment(
                const ExecContext *c,
                const ExecPar...`
  - `build_pass_environment` (function, line 2264) `static int build_pass_environment(const ExecContext *c, char ***ret)`
  - `STRV_FOREACH` (function, line 2271) `STRV_FOREACH(i, c->pass_environment)`
  - `bpffs_helper` (function, line 2293) `static int bpffs_helper(const ExecContext *c, int socket_fd)`
  - `bpffs_prepare` (function, line 2324) `static int bpffs_prepare(
                const ExecContext *c,
                PidRef *ret_pid,
...`
  - `setup_private_users_child` (function, line 2359) `static int setup_private_users_child(int unshare_ready_fd, const char *uid_map, const char *gid_m...`
  - `setup_private_users` (function, line 2398) `static int setup_private_users(
                sd_varlink *nsresource_link,
                Priv...`
  - `can_mount_proc` (function, line 2600) `static int can_mount_proc(void)`
  - `setup_private_pids` (function, line 2665) `static int setup_private_pids(const ExecContext *c, ExecParameters *p)`
  - `create_many_symlinks` (function, line 2725) `static int create_many_symlinks(const char *root, const char *source, char **symlinks)`
  - `STRV_FOREACH` (function, line 2735) `STRV_FOREACH(dst, symlinks)`
  - `set_exec_storage_quota` (function, line 2754) `static int set_exec_storage_quota(int fd, uint32_t proj_id, const QuotaLimit *ql)`
  - `unset_exec_storage_quota` (function, line 2809) `static int unset_exec_storage_quota(int fd, uint32_t proj_id, bool quota_accounting)`
  - `apply_exec_quotas` (function, line 2840) `static int apply_exec_quotas(
                const char *target_dir,
                const char ...`
  - `setup_exec_directory` (function, line 2965) `static int setup_exec_directory(
                const ExecContext *context,
                cons...`
  - `FOREACH_ARRAY` (function, line 3001) `FOREACH_ARRAY(i, context->directories[type].items, context->directories[type].n_items)`
  - `setup_smack` (function, line 3316) `static int setup_smack(
                const ExecContext *context,
                const ExecPar...`
  - `compile_bind_mounts` (function, line 3345) `static int compile_bind_mounts(
                const ExecContext *context,
                const...`
  - `FOREACH_ARRAY` (function, line 3387) `FOREACH_ARRAY(item, context->bind_mounts, context->n_bind_mounts)`
  - `FOREACH_ARRAY` (function, line 3417) `FOREACH_ARRAY(i, context->directories[t].items, context->directories[t].n_items)`
  - `compile_symlinks` (function, line 3471) `static int compile_symlinks(
                const ExecContext *context,
                const Ex...`
  - `FOREACH_ARRAY` (function, line 3485) `FOREACH_ARRAY(i, context->directories[dt].items, context->directories[dt].n_items)`
  - `STRV_FOREACH` (function, line 3487) `STRV_FOREACH(symlink, i->symlinks)`
  - `insist_on_sandboxing` (function, line 3536) `static bool insist_on_sandboxing(
                const ExecContext *context,
                con...`
  - `setup_ephemeral` (function, line 3576) `static int setup_ephemeral(
                const ExecContext *context,
                ExecRunti...`
  - `verity_settings_prepare` (function, line 3662) `static int verity_settings_prepare(
                VeritySettings *verity,
                const...`
  - `pin_rootfs` (function, line 3710) `static int pin_rootfs(
                const ExecContext *context,
                const ExecPara...`
  - `apply_mount_namespace` (function, line 3851) `static int apply_mount_namespace(
                ExecCommandFlags command_flags,
               ...`
  - `apply_working_directory` (function, line 4098) `static int apply_working_directory(
                const ExecContext *context,
                c...`
  - `apply_root_directory` (function, line 4141) `static int apply_root_directory(
                const ExecContext *context,
                cons...`
  - `setup_keyring` (function, line 4163) `static int setup_keyring(
                const ExecContext *context,
                const ExecP...`
  - `close_remaining_fds` (function, line 4281) `static int close_remaining_fds(
                const ExecParameters *params,
                con...`
  - `send_user_lookup` (function, line 4320) `static int send_user_lookup(
                const char *unit_id,
                int user_lookup...`
  - `acquire_home` (function, line 4348) `static int acquire_home(const ExecContext *c, const char **home, char **ret_buf)`
  - `compile_suggested_paths` (function, line 4374) `static int compile_suggested_paths(const ExecContext *c, const ExecParameters *p, char ***ret)`
  - `exec_context_cpu_affinity_from_numa` (function, line 4417) `static int exec_context_cpu_affinity_from_numa(const ExecContext *c, CPUSet *ret)`
  - `add_shifted_fd` (function, line 4438) `static int add_shifted_fd(int **fds, size_t *n_fds, int *fd)`
  - `connect_unix_harder` (function, line 4466) `static int connect_unix_harder(const OpenFile *of, int ofd)`
  - `FOREACH_ELEMENT` (function, line 4483) `FOREACH_ELEMENT(i, socket_types)`
  - `get_open_file_fd` (function, line 4500) `static int get_open_file_fd(const OpenFile *of)`
  - `collect_open_file_fds` (function, line 4539) `static int collect_open_file_fds(ExecParameters *p)`
  - `LIST_FOREACH` (function, line 4542) `LIST_FOREACH(open_files, of, p->open_files)`
  - `log_command_line` (function, line 4570) `static void log_command_line(
                const ExecContext *context,
                const E...`
  - `exec_needs_cap_sys_admin` (function, line 4593) `static bool exec_needs_cap_sys_admin(const ExecContext *context, const ExecParameters *params)`
  - `exec_context_get_effective_private_users` (function, line 4636) `static PrivateUsers exec_context_get_effective_private_users(
                const ExecContext *...`
  - `exec_namespace_is_delegated` (function, line 4653) `static bool exec_namespace_is_delegated(
                const ExecContext *context,
            ...`
  - `setup_delegated_namespaces` (function, line 4685) `static int setup_delegated_namespaces(
                const ExecContext *context,
              ...`
  - `set_memory_thp` (function, line 4852) `static int set_memory_thp(MemoryTHP thp)`
  - `exec_context_shall_confirm_spawn` (function, line 4879) `static bool exec_context_shall_confirm_spawn(const ExecContext *context)`
  - `exec_context_named_iofds` (function, line 4891) `static int exec_context_named_iofds(
                const ExecContext *c,
                const ...`
  - `exec_shared_runtime_close` (function, line 4944) `static void exec_shared_runtime_close(ExecSharedRuntime *shared)`
  - `exec_runtime_close` (function, line 4953) `static void exec_runtime_close(ExecRuntime *rt)`
  - `exec_params_close` (function, line 4963) `static void exec_params_close(ExecParameters *p)`
  - `exec_fd_mark_hot` (function, line 4972) `static int exec_fd_mark_hot(
                const ExecContext *c,
                ExecParameters...`
  - `send_handoff_timestamp` (function, line 4995) `static int send_handoff_timestamp(
                const ExecContext *c,
                ExecPara...`
  - `prepare_terminal` (function, line 5018) `static void prepare_terminal(
                const ExecContext *context,
                ExecPar...`
  - `setup_term_environment` (function, line 5061) `static int setup_term_environment(const ExecContext *context, char ***env)`
  - `FOREACH_STRING` (function, line 5091) `FOREACH_STRING(i, "COLORTERM=", "NO_COLOR=")`
  - `exec_invoke` (function, line 5148) `int exec_invoke(
                const ExecCommand *command,
                const ExecContext *c...`
  - `execve` (function, line 5347) `* that these env vars do not survive the execve(), which means they really only apply to the PAM ...`
  - `assert` (function, line 109) `assert(fds || n_fds == 0);`
  - `move_fd` (function, line 143) `return move_fd(fd, nfd, false);`
  - `IN_SET` (function, line 196) `return IN_SET(o, EXEC_OUTPUT_JOURNAL_AND_CONSOLE, EXEC_OUTPUT_KMSG_AND_CONSOLE);`
  - `TAKE_FD` (function, line 309) `return TAKE_FD(fd);`
  - `log_debug` (function, line 377) `log_debug("Resolved /dev/console to %s", resolved);`
  - `RET_NERRNO` (function, line 400) `return RET_NERRNO(dup2(socket_fd, STDIN_FILENO));`
  - `assert_not_reached` (function, line 434) `default: assert_not_reached();`
  - `log_warning` (function, line 486) `else log_warning("Inherited stdin is not writable for stdout, using fallback: %m");`
  - `log_warning_errno` (function, line 596) `log_warning_errno(r, "Failed to connect %s to the journal socket, ignoring: %m", fileno == STDOUT_FILENO ? "stdout" : "stderr");`
  - `dprintf` (function, line 736) `else dprintf(fd, "Couldn't ask confirmation for %s, assuming positive response: %m\n", unit_id);`
  - `release_terminal` (function, line 757) `release_terminal();`
  - `log_oom` (function, line 807) `log_oom();`
  - `printf` (function, line 822) `printf("Resuming normal execution.\n");`
  - `manager_disable_confirm_spawn` (function, line 823) `manager_disable_confirm_spawn();`
  - `exec_context_dump` (function, line 829) `exec_context_dump(context, stdout, " ");`
  - `exec_params_dump` (function, line 830) `exec_params_dump(params, stdout, " ");`
  - `free` (function, line 1094) `free(responses);`
  - `CLEANUP_ARRAY` (function, line 1122) `CLEANUP_ARRAY(responses, n, pam_response_free_array);`
  - `log_error_errno` (function, line 1168) `log_error_errno(r, "Failed to query for password: %m");`
  - `log_error` (function, line 1179) `case PAM_ERROR_MSG: log_error("PAM: %s", mi->msg);`
  - `log_info` (function, line 1183) `case PAM_TEXT_INFO: log_info("PAM: %s", mi->msg);`
  - `log_debug_errno` (function, line 1297) `log_debug_errno(r, "Failed to resolve /dev/console, ignoring: %m");`
  - `exec` (function, line 1362) `* parent process will exec() the actual daemon. We do things this way to ensure that the main PID of * the daemon is the one we initially fork()ed. */ r = dlopen_libpam();`
  - `assert_se` (function, line 1418) `assert_se(sigprocmask_many(SIG_BLOCK, &old_ss, SIGTERM) >= 0);`
  - `yet` (function, line 1431) `* into the subgroup yet (when cgroup namespacing is enabled) and a subgroup is * configured. */ r = attach_to_subcgroup(context, cgroup_context, params, params->cgroup_path);`
  - `barrier_set_role` (function, line 1439) `barrier_set_role(&barrier, BARRIER_CHILD);`
  - `close_many` (function, line 1443) `close_many(params->fds, params->n_socket_fds + params->n_stashed_fds);`
  - `_exit` (function, line 1497) `_exit(ret);`
  - `closelog` (function, line 1511) `closelog();`
  - `strv_free_and_replace` (function, line 1517) `return strv_free_and_replace(*env, e);`
  - `pam_syslog_pam_error` (function, line 1522) `pam_syslog_pam_error(pamh, LOG_ERR, pam_code, "PAM failed: @PAMERR@");`
  - `strnpcpy` (function, line 1556) `strnpcpy(&p, TASK_COMM_LEN - 2, buf, len);`
  - `seccomp_load_syscall_filter_set_raw` (function, line 1696) `return seccomp_load_syscall_filter_set_raw(default_action, c->syscall_filter, action, false);`
  - `seccomp_restrict_archs` (function, line 1734) `return seccomp_restrict_archs(c->syscall_archs);`
  - `seccomp_restrict_address_families` (function, line 1747) `return seccomp_restrict_address_families(c->address_families, c->address_families_allow_list);`
  - `seccomp_memory_deny_write_execute` (function, line 1773) `return seccomp_memory_deny_write_execute();`
  - `seccomp_restrict_realtime` (function, line 1786) `return seccomp_restrict_realtime();`
  - `seccomp_restrict_suid_sgid` (function, line 1799) `return seccomp_restrict_suid_sgid();`
  - `seccomp_protect_sysctl` (function, line 1815) `return seccomp_protect_sysctl();`
  - `seccomp_load_syscall_filter_set` (function, line 1830) `return seccomp_load_syscall_filter_set(SCMP_ACT_ALLOW, syscall_filter_sets + SYSCALL_FILTER_SET_MODULE, SCMP_ACT_ERRNO(EPERM), false);`
  - `seccomp_protect_syslog` (function, line 1843) `return seccomp_protect_syslog();`
  - `seccomp_restrict_namespaces` (function, line 1884) `return seccomp_restrict_namespaces(c->restrict_namespaces);`
  - `seccomp_lock_personality` (function, line 1910) `return seccomp_lock_personality(personality);`
  - `bpf_restrict_fs_update` (function, line 1936) `return bpf_restrict_fs_update(c->restrict_filesystems, p->cgroup_id, p->bpf_restrict_fs_map_fd, c->restrict_filesystems_allow_list);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 2025) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(exec_directory_env_name, ExecDirectoryType);`
  - `exec_get_private_notify_socket_path` (function, line 2245) `exec_get_private_notify_socket_path(c, p, needs_sandboxing) ?: p->notify_socket);`
  - `xsprintf` (function, line 2303) `xsprintf(number, "0x%"PRIx64, c->bpf_delegate_commands);`
  - `report_errno_and_exit` (function, line 2352) `report_errno_and_exit(errno_pipe[1], bpffs_helper(c, socket_fds[1]));`
  - `pidref_done` (function, line 2594) `pidref_done(&pidref);`
  - `IOVEC_MAKE` (function, line 2699) `&IOVEC_MAKE(&pidref.pid, sizeof(pidref.pid)), /* iovlen= */ 1, /* flags= */ 0);`
  - `quotactl_fd` (function, line 2770) `* used for quotactl_fd(SET) and is passed again for fstatvfs(), the total number of blocks is not * reported accurately (instead, the block limit is reported as total blocks). Thus, use the FD * assoc`
  - `siphash24_init` (function, line 2910) `siphash24_init(&state, k.bytes);`
  - `siphash24_compress_string` (function, line 2911) `siphash24_compress_string(proj_id_plain, &state);`
  - `assert_cc` (function, line 3031) `assert_cc(EXEC_DIRECTORY_STATE < EXEC_DIRECTORY_LOGS);`
  - `log_notice` (function, line 3060) `log_notice("Unit state directory %s missing but matching configuration directory %s exists, assuming update from systemd 253 or older, creating compatibility symlink.", p, q);`
  - `CLEANUP_POSIX_UNLOCK` (function, line 3607) `CLEANUP_POSIX_UNLOCK(runtime->ephemeral_storage_socket[0]);`
  - `free_and_replace` (function, line 3651) `free_and_replace(rootfs->image, new_root);`
  - `close_and_replace` (function, line 3652) `close_and_replace(rootfs->image_fd, fd);`
  - `iovec_done` (function, line 3677) `iovec_done(&verity->root_hash);`
  - `ELEMENTSOF` (function, line 3748) `ELEMENTSOF(pick_filter_image_raw), PICK_ARCHITECTURE|PICK_TRIES|PICK_RESOLVE, &result);`
  - `memcpy` (function, line 4314) `memcpy(mempcpy_typesafe(accum_fds, static_fds, ELEMENTSOF(static_fds)), fds, sizeof(int) * n_fds);`
  - `close_all_fds` (function, line 4317) `return close_all_fds(accum_fds ?: static_fds, ELEMENTSOF(static_fds) + n_fds);`
  - `process` (function, line 4451) `* the fds we pass to the process (or which are closed only during execve). */ r = fcntl(*fd, F_DUPFD_CLOEXEC, 3 + (int) *n_fds);`
  - `log_full_errno` (function, line 4549) `log_full_errno(fd == -ENOENT || ERRNO_IS_NEG_PRIVILEGE(fd) ? LOG_DEBUG : LOG_WARNING, fd, "Failed to get OpenFile= file descriptor for '%s', ignoring: %m", of->path);`
  - `log_struct` (function, line 4587) `log_struct(LOG_DEBUG, LOG_ITEM("EXECUTABLE=%s", executable), LOG_EXEC_MESSAGE(params, "%s: %s", msg, strnull(cmdline)), LOG_EXEC_INVOCATION_ID(params));`
  - `exec_needs_mount_namespace` (function, line 4678) `* * The list should stay in sync with exec_needs_mount_namespace(). */ if (namespace == CLONE_NEWNS) return context->delegate_namespaces & (CLONE_NEWPID|CLONE_NEWCGROUP|CLONE_NEWNET);`
  - `safe_close_pair` (function, line 4948) `safe_close_pair(shared->userns_storage_socket);`
  - `dynamic_creds_close` (function, line 4961) `dynamic_creds_close(rt->dynamic_creds);`
  - `dual_timestamp_now` (function, line 5008) `dual_timestamp_now(&dt);`
  - `exec_context_apply_tty_size` (function, line 5044) `* in particular matters as concurrent resets and the TTY size ANSI DSR logic done by the * exec_context_apply_tty_size() below might interfere */ lock_fd = lock_dev_console();`
  - `bet` (function, line 5131) `* generally a safe bet (as it supports PageUp/PageDown unlike vt100, and is quite * universally available in terminfo/termcap), except for the fact that real DEC * vt220 gear never actually supported `
  - `strv_env_replace_strdup` (function, line 5145) `return strv_env_replace_strdup(env, "TERM=" FALLBACK_TERM);`
  - `LOG_CONTEXT_PUSH_EXEC` (function, line 5200) `LOG_CONTEXT_PUSH_EXEC(context, params);`
  - `memmove` (function, line 5222) `memmove(params->fds, params->fds + 1, params->n_stashed_fds * sizeof(int));`
  - `log_forget_fds` (function, line 5256) `log_forget_fds();`
  - `log_set_open_when_needed` (function, line 5258) `log_set_open_when_needed(true);`
  - `log_settle_target` (function, line 5259) `log_settle_target();`
  - `exec_context_tty_reset` (function, line 5322) `exec_context_tty_reset(context, params, /* invocation_id= */ SD_ID128_NULL);`
  - `utmp_put_init_process` (function, line 5709) `utmp_put_init_process(context->utmp_id, getpid_cached(), getsid(0), line, context->utmp_mode == EXEC_UTMP_INIT ? INIT_PROCESS : context->utmp_mode == EXEC_UTMP_LOGIN ? LOGIN_PROCESS : USER_PROCESS, us`
  - `strv_env_clean` (function, line 5875) `strv_env_clean(accum_env);`
  - `setresuid` (function, line 5892) `* excepted from either whole sandboxing or just setresuid() itself. */ needs_setuid = needs_sandboxing && !FLAGS_SET(command->flags, EXEC_COMMAND_NO_SETUID);`
  - `fsconfig` (function, line 5962) `* fsconfig() as privileged user, and finally and fsmount() and move_mount() in * the user namespace. * To do this, we split the code into a bpffs_prepare() and mount_bpffs() functions, * the first run`
  - `block_dlopen` (function, line 6001) `block_dlopen();`
  - `namespaces` (function, line 6005) `* Users with CAP_SYS_ADMIN can set up user namespaces last because they will be able to * set up all of the other namespaces (i.e. network, mount, UTS) without a user namespace. */ if (context->user_n`
  - `log_notice_errno` (function, line 6034) `log_notice_errno(r, "Failed to set up user namespacing for unprivileged user, ignoring: %m");`
  - `pinned_resource_done` (function, line 6167) `pinned_resource_done(&rootfs);`
  - `pidref_done_sigkill_wait` (function, line 6170) `pidref_done_sigkill_wait(&bpffs_pidref);`
  - `log_struct_errno` (function, line 6204) `log_struct_errno(LOG_NOTICE, r, LOG_MESSAGE_ID(SD_MESSAGE_SPAWN_FAILED_STR), LOG_EXEC_MESSAGE(params, "Unable to locate executable '%s': %m", path), LOG_ITEM("EXECUTABLE=%s", path));`
  - `IDLE_TIMEOUT_USEC` (macro, line 91) `#define IDLE_TIMEOUT_USEC`
  - `IDLE_TIMEOUT2_USEC` (macro, line 93) `#define IDLE_TIMEOUT2_USEC`
  - `SNDBUF_SIZE` (macro, line 94) `#define SNDBUF_SIZE`
  - `PROJ_ID_MIN` (macro, line 98) `#define PROJ_ID_MIN`
  - `PROJ_ID_MAX` (macro, line 99) `#define PROJ_ID_MAX`
  - `PROJ_ID_CLAMP_INTO_QUOTA_RANGE` (macro, line 100) `#define PROJ_ID_CLAMP_INTO_QUOTA_RANGE(id)`
  - `MAX_PROJ_ID_RETRIES` (macro, line 2913) `#define MAX_PROJ_ID_RETRIES`
  - `FD_PAIR_CONDITION` (macro, line 4276) `#define FD_PAIR_CONDITION(cond, pair)`
  - `FD_PAIR` (macro, line 4279) `#define FD_PAIR(pair)`
- Depends on: `src/basic/argv-util.h`, `src/basic/bitfield.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/psi-util.h`, `src/basic/random-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/terminal-util.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/core/bpf-restrict-fs.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-credential.h`, `src/core/exec-invoke.h`, `src/core/execute.h`, `src/core/manager.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`, `src/include/override/sys/ioprio.h`, `src/include/override/sys/keyctl.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/shared/apparmor-util.h`, `src/shared/ask-password-api.h`, `src/shared/barrier.h`, `src/shared/bpf-dlopen.h`, `src/shared/btrfs-util.h`, `src/shared/cgroup-setup.h`, `src/shared/chown-recursive.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dissect-image.h`, `src/shared/exit-status.h`, `src/shared/hostname-setup.h`, `src/shared/image-policy.h`, `src/shared/libmount-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/mstack.h`, `src/shared/nsflags.h`, `src/shared/nsresource.h`, `src/shared/open-file.h`, `src/shared/osc-context.h`, `src/shared/pam-util.h`, `src/shared/quota-util.h`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/smack-util.h`, `src/shared/utmp-wtmp.h`, `src/shared/vpick.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/core/exec-invoke.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `exec_invoke` (function, line 5) `int exec_invoke( const ExecCommand *command, const ExecContext *context, ExecParameters *params, ExecRuntime *runtime, const CGroupContext *cgroup_context, int *exit_status);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/exec-invoke.c`, `src/core/executor.c`

## src/core/execute-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exec_cgroup_context_serialize` (function, line 34) `static int exec_cgroup_context_serialize(const CGroupContext *c, FILE *f)`
  - `LIST_FOREACH` (function, line 295) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `LIST_FOREACH` (function, line 303) `LIST_FOREACH(device_weights, iw, c->io_device_weights)`
  - `LIST_FOREACH` (function, line 311) `LIST_FOREACH(device_latencies, l, c->io_device_latencies)`
  - `SET_FOREACH` (function, line 335) `SET_FOREACH(iaai, c->ip_address_allow)`
  - `SET_FOREACH` (function, line 343) `SET_FOREACH(iaai, c->ip_address_deny)`
  - `LIST_FOREACH` (function, line 366) `LIST_FOREACH(programs, p, c->bpf_foreign_programs)`
  - `LIST_FOREACH` (function, line 374) `LIST_FOREACH(socket_bind_items, bi, c->socket_bind_allow)`
  - `LIST_FOREACH` (function, line 380) `LIST_FOREACH(socket_bind_items, bi, c->socket_bind_deny)`
  - `SET_FOREACH` (function, line 386) `SET_FOREACH(iface, c->restrict_network_interfaces)`
  - `exec_cgroup_context_deserialize` (function, line 408) `static int exec_cgroup_context_deserialize(CGroupContext *c, FILE *f)`
  - `LIST_FOREACH` (function, line 661) `LIST_FOREACH(device_weights, b, c->io_device_weights)
                                if (path_eq...`
  - `LIST_FOREACH` (function, line 690) `LIST_FOREACH(device_latencies, b, c->io_device_latencies)
                                if (pat...`
  - `LIST_FOREACH` (function, line 724) `LIST_FOREACH(device_limits, i, c->io_device_limits)
                                if (path_equa...`
  - `exec_runtime_serialize` (function, line 860) `static int exec_runtime_serialize(const ExecRuntime *rt, FILE *f, FDSet *fds)`
  - `exec_runtime_deserialize` (function, line 934) `static int exec_runtime_deserialize(ExecRuntime *rt, FILE *f, FDSet *fds)`
  - `exec_parameters_is_idle_pipe_set` (function, line 1014) `static bool exec_parameters_is_idle_pipe_set(const ExecParameters *p)`
  - `exec_parameters_serialize` (function, line 1024) `static int exec_parameters_serialize(const ExecParameters *p, const ExecContext *c, FILE *f, FDSe...`
  - `LIST_FOREACH` (function, line 1161) `LIST_FOREACH(open_files, file, p->open_files)`
  - `exec_parameters_deserialize` (function, line 1202) `static int exec_parameters_deserialize(ExecParameters *p, FILE *f, FDSet *fds)`
  - `serialize_mount_options` (function, line 1485) `static int serialize_mount_options(const MountOptions *mount_options, char **s)`
  - `deserialize_mount_options` (function, line 1512) `static int deserialize_mount_options(const char *s, MountOptions **ret_mount_options)`
  - `exec_context_serialize` (function, line 1556) `static int exec_context_serialize(const ExecContext *c, FILE *f)`
  - `FOREACH_ARRAY` (function, line 1812) `FOREACH_ARRAY(i, c->directories[dt].items, c->directories[dt].n_items)`
  - `STRV_FOREACH` (function, line 1828) `STRV_FOREACH(d, i->symlinks)`
  - `FOREACH_ARRAY` (function, line 2113) `FOREACH_ARRAY(field, c->log_extra_fields, c->n_log_extra_fields)`
  - `FOREACH_ARRAY` (function, line 2195) `FOREACH_ARRAY(mount, c->bind_mounts, c->n_bind_mounts)`
  - `FOREACH_ARRAY` (function, line 2217) `FOREACH_ARRAY(tmpfs, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `HASHMAP_FOREACH_KEY` (function, line 2287) `HASHMAP_FOREACH_KEY(errno_num, id, c->syscall_filter)`
  - `SET_FOREACH` (function, line 2296) `SET_FOREACH(id, c->syscall_archs)`
  - `HASHMAP_FOREACH_KEY` (function, line 2315) `HASHMAP_FOREACH_KEY(errno_num, id, c->syscall_log)`
  - `SET_FOREACH` (function, line 2342) `SET_FOREACH(fs, c->restrict_filesystems)`
  - `SET_FOREACH` (function, line 2356) `SET_FOREACH(afp, c->address_families)`
  - `FOREACH_ARRAY` (function, line 2384) `FOREACH_ARRAY(mount, c->mount_images, c->n_mount_images)`
  - `FOREACH_ARRAY` (function, line 2411) `FOREACH_ARRAY(mount, c->extension_images, c->n_extension_images)`
  - `HASHMAP_FOREACH` (function, line 2438) `HASHMAP_FOREACH(sc, c->set_credentials)`
  - `HASHMAP_FOREACH` (function, line 2450) `HASHMAP_FOREACH(lc, c->load_credentials)`
  - `ORDERED_SET_FOREACH` (function, line 2457) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `exec_context_deserialize` (function, line 2482) `static int exec_context_deserialize(ExecContext *c, FILE *f)`
  - `exec_command_serialize` (function, line 3640) `static int exec_command_serialize(const ExecCommand *c, FILE *f)`
  - `exec_command_deserialize` (function, line 3663) `static int exec_command_deserialize(ExecCommand *c, FILE *f)`
  - `exec_serialize_invocation` (function, line 3699) `int exec_serialize_invocation(
                FILE *f,
                FDSet *fds,
             ...`
  - `exec_deserialize_invocation` (function, line 3736) `int exec_deserialize_invocation(
                FILE *f,
                FDSet *fds,
           ...`
  - `assert` (function, line 42) `assert(f);`
  - `cgroup_device_permissions_to_string` (function, line 299) `cgroup_device_permissions_to_string(a->permissions));`
  - `IN_ADDR_PREFIX_TO_STRING` (function, line 339) `IN_ADDR_PREFIX_TO_STRING(iaai->family, &iaai->address, iaai->prefixlen));`
  - `fprintf` (function, line 376) `fprintf(f, "exec-cgroup-context-socket-bind-allow=");`
  - `cgroup_context_dump_socket_bind_item` (function, line 377) `cgroup_context_dump_socket_bind_item(bi, f);`
  - `fputc` (function, line 378) `fputc('\n', f);`
  - `LIST_PREPEND` (function, line 674) `LIST_PREPEND(device_weights, c->io_device_weights, a);`
  - `log_warning` (function, line 855) `log_warning("Failed to parse serialized line, ignoring: %s", l);`
  - `dynamic_user_deserialize_one` (function, line 985) `dynamic_user_deserialize_one(/* m= */ NULL, val, fds, &rt->dynamic_creds->user);`
  - `elements` (function, line 1090) `* to have all elements (unless fuzzing is happening, hence the NULL check). */ r = serialize_item(f, key, strempty(p->prefix ? p->prefix[dt] : NULL));`
  - `free_and_replace` (function, line 1321) `else free_and_replace(p->prefix[dt], prefix);`
  - `close_and_replace` (function, line 1365) `close_and_replace(p->stdin_fd, fd);`
  - `LIST_APPEND` (function, line 1437) `LIST_APPEND(open_files, p->open_files, of);`
  - `sd_id128_to_string` (function, line 1466) `sd_id128_to_string(p->invocation_id, p->invocation_id_string);`
  - `log_warning_errno` (function, line 1543) `log_warning_errno(partition_designator, "Unknown partition designator '%s' in exec-context-root-image-options= entry, ignoring.", partition);`
  - `isempty` (function, line 2229) `isempty(escaped) ? "" : ":", strempty(escaped));`
  - `strempty` (function, line 2461) `strempty(ic->rename));`
  - `free_and_replace_full` (function, line 2547) `free_and_replace_full(c->root_image_options, options, mount_options_free_all);`
  - `iovec_done` (function, line 2562) `iovec_done(&c->root_hash);`
- Depends on: `src/basic/af-list.h`, `src/basic/capability-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-credential.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/core/unit.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/nsflags.h`, `src/shared/open-file.h`, `src/shared/parse-helpers.h`, `src/shared/serialize.h`

## src/core/execute-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `exec_serialize_invocation` (function, line 8) `int exec_serialize_invocation(FILE *f, FDSet *fds, const ExecContext *ctx, const ExecCommand *cmd, const ExecParameters *p, const ExecRuntime *rt, const CGroupContext *cg);`
  - `exec_deserialize_invocation` (function, line 16) `int exec_deserialize_invocation(FILE *f, FDSet *fds, ExecContext *ctx, ExecCommand *cmd, ExecParameters *p, ExecRuntime *rt, CGroupContext *cg);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`

## src/core/execute.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InvalidEnvInfo` (struct, line 855)
  - `exec_context_tty_path` (function, line 66) `const char* exec_context_tty_path(const ExecContext *context)`
  - `exec_context_apply_tty_size` (function, line 78) `int exec_context_apply_tty_size(
                const ExecContext *context,
                int ...`
  - `exec_context_tty_reset` (function, line 123) `void exec_context_tty_reset(const ExecContext *context, const ExecParameters *parameters, sd_id12...`
  - `exec_needs_network_namespace` (function, line 194) `bool exec_needs_network_namespace(const ExecContext *context)`
  - `exec_needs_ephemeral` (function, line 200) `static bool exec_needs_ephemeral(const ExecContext *context)`
  - `exec_needs_ipc_namespace` (function, line 204) `bool exec_needs_ipc_namespace(const ExecContext *context)`
  - `needs_cgroup_namespace` (function, line 210) `static bool needs_cgroup_namespace(ProtectControlGroups i)`
  - `exec_get_protect_control_groups` (function, line 214) `ProtectControlGroups exec_get_protect_control_groups(const ExecContext *context)`
  - `exec_needs_cgroup_namespace` (function, line 230) `bool exec_needs_cgroup_namespace(const ExecContext *context)`
  - `exec_needs_cgroup_mount` (function, line 236) `bool exec_needs_cgroup_mount(const ExecContext *context)`
  - `exec_is_cgroup_mount_read_only` (function, line 242) `bool exec_is_cgroup_mount_read_only(const ExecContext *context)`
  - `exec_needs_pid_namespace` (function, line 248) `bool exec_needs_pid_namespace(const ExecContext *context, const ExecParameters *params)`
  - `exec_needs_mount_namespace` (function, line 258) `bool exec_needs_mount_namespace(const ExecContext *context, const ExecParameters *params)`
  - `exec_get_private_notify_socket_path` (function, line 340) `const char* exec_get_private_notify_socket_path(const ExecContext *context, const ExecParameters ...`
  - `exec_log_level_max_with_exec_params` (function, line 362) `int exec_log_level_max_with_exec_params(const ExecContext *context, const ExecParameters *params)`
  - `exec_log_level_max` (function, line 371) `int exec_log_level_max(const ExecContext *context)`
  - `exec_directory_is_private` (function, line 376) `bool exec_directory_is_private(const ExecContext *context, ExecDirectoryType type)`
  - `exec_params_needs_control_subcgroup` (function, line 391) `int exec_params_needs_control_subcgroup(const ExecParameters *params)`
  - `exec_params_get_cgroup_path` (function, line 396) `int exec_params_get_cgroup_path(
                const ExecParameters *params,
                co...`
  - `exec_context_get_cpu_affinity_from_numa` (function, line 437) `bool exec_context_get_cpu_affinity_from_numa(const ExecContext *c)`
  - `log_command_line` (function, line 443) `static void log_command_line(Unit *unit, const char *msg, const char *executable, char **argv)`
  - `exec_spawn` (function, line 461) `int exec_spawn(
                Unit *unit,
                ExecCommand *command,
               ...`
  - `exec_context_init` (function, line 613) `void exec_context_init(ExecContext *c)`
  - `exec_context_done` (function, line 654) `void exec_context_done(ExecContext *c)`
  - `exec_context_destroy_runtime_directory` (function, line 755) `int exec_context_destroy_runtime_directory(const ExecContext *c, const char *runtime_prefix)`
  - `FOREACH_ARRAY` (function, line 761) `FOREACH_ARRAY(i, c->directories[EXEC_DIRECTORY_RUNTIME].items, c->directories[EXEC_DIRECTORY_RUNT...`
  - `STRV_FOREACH` (function, line 775) `STRV_FOREACH(symlink, i->symlinks)`
  - `exec_context_destroy_mount_ns_dir` (function, line 792) `int exec_context_destroy_mount_ns_dir(Unit *u)`
  - `exec_command_done` (function, line 809) `void exec_command_done(ExecCommand *c)`
  - `exec_command_done_array` (function, line 816) `void exec_command_done_array(ExecCommand *c, size_t n)`
  - `exec_command_free` (function, line 821) `ExecCommand* exec_command_free(ExecCommand *c)`
  - `exec_command_free_list` (function, line 829) `ExecCommand* exec_command_free_list(ExecCommand *c)`
  - `exec_command_free_array` (function, line 838) `void exec_command_free_array(ExecCommand **c, size_t n)`
  - `exec_command_reset_status_array` (function, line 843) `void exec_command_reset_status_array(ExecCommand *c, size_t n)`
  - `exec_command_reset_status_list_array` (function, line 848) `void exec_command_reset_status_list_array(ExecCommand **c, size_t n)`
  - `invalid_env` (function, line 859) `static void invalid_env(const char *p, void *userdata)`
  - `exec_context_fdname` (function, line 865) `const char* exec_context_fdname(const ExecContext *c, int fd_index)`
  - `exec_context_load_environment` (function, line 893) `static int exec_context_load_environment(const Unit *unit, const ExecContext *c, char ***ret)`
  - `STRV_FOREACH` (function, line 900) `STRV_FOREACH(i, c->environment_files)`
  - `STRV_FOREACH` (function, line 927) `STRV_FOREACH(path, paths)`
  - `tty_may_match_dev_console` (function, line 964) `static bool tty_may_match_dev_console(const char *tty)`
  - `exec_context_may_touch_tty` (function, line 983) `static bool exec_context_may_touch_tty(const ExecContext *ec)`
  - `exec_context_may_touch_console` (function, line 994) `bool exec_context_may_touch_console(const ExecContext *ec)`
  - `exec_context_shall_ansi_seq_reset` (function, line 1000) `bool exec_context_shall_ansi_seq_reset(const ExecContext *c)`
  - `strv_fprintf` (function, line 1019) `static void strv_fprintf(FILE *f, char **l)`
  - `strv_dump` (function, line 1026) `static void strv_dump(FILE* f, const char *prefix, const char *name, char **strv)`
  - `exec_params_dump` (function, line 1038) `void exec_params_dump(const ExecParameters *p, FILE* f, const char *prefix)`
  - `exec_context_dump` (function, line 1080) `void exec_context_dump(const ExecContext *c, FILE* f, const char *prefix)`
  - `FOREACH_ARRAY` (function, line 1389) `FOREACH_ARRAY(field, c->log_extra_fields, c->n_log_extra_fields)`
  - `HASHMAP_FOREACH_KEY` (function, line 1497) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `FOREACH_ARRAY` (function, line 1576) `FOREACH_ARRAY(mount, c->mount_images, c->n_mount_images)`
  - `FOREACH_ARRAY` (function, line 1590) `FOREACH_ARRAY(mount, c->extension_images, c->n_extension_images)`
  - `exec_context_maintains_privileges` (function, line 1606) `bool exec_context_maintains_privileges(const ExecContext *c)`
  - `exec_context_get_effective_ioprio` (function, line 1621) `int exec_context_get_effective_ioprio(const ExecContext *c)`
  - `exec_context_get_effective_mount_apivfs` (function, line 1636) `bool exec_context_get_effective_mount_apivfs(const ExecContext *c)`
  - `exec_context_get_effective_bind_log_sockets` (function, line 1650) `bool exec_context_get_effective_bind_log_sockets(const ExecContext *c)`
  - `exec_context_free_log_extra_fields` (function, line 1671) `void exec_context_free_log_extra_fields(ExecContext *c)`
  - `exec_context_revert_tty` (function, line 1681) `void exec_context_revert_tty(ExecContext *c, sd_id128_t invocation_id)`
  - `exec_context_get_clean_directories` (function, line 1724) `int exec_context_get_clean_directories(
                ExecContext *c,
                char **pr...`
  - `FOREACH_ARRAY` (function, line 1744) `FOREACH_ARRAY(i, c->directories[t].items, c->directories[t].n_items)`
  - `STRV_FOREACH` (function, line 1766) `STRV_FOREACH(symlink, i->symlinks)`
  - `exec_context_get_clean_mask` (function, line 1782) `int exec_context_get_clean_mask(ExecContext *c, ExecCleanMask *ret)`
  - `exec_context_get_oom_score_adjust` (function, line 1796) `int exec_context_get_oom_score_adjust(const ExecContext *c)`
  - `exec_context_get_coredump_filter` (function, line 1811) `uint64_t exec_context_get_coredump_filter(const ExecContext *c)`
  - `exec_context_get_nice` (function, line 1833) `int exec_context_get_nice(const ExecContext *c)`
  - `exec_context_get_cpu_sched_policy` (function, line 1851) `int exec_context_get_cpu_sched_policy(const ExecContext *c)`
  - `exec_context_get_cpu_sched_priority` (function, line 1866) `int exec_context_get_cpu_sched_priority(const ExecContext *c)`
  - `exec_context_get_timer_slack_nsec` (function, line 1882) `uint64_t exec_context_get_timer_slack_nsec(const ExecContext *c)`
  - `exec_context_get_set_login_environment` (function, line 1897) `bool exec_context_get_set_login_environment(const ExecContext *c)`
  - `exec_context_get_syscall_filter` (function, line 1906) `char** exec_context_get_syscall_filter(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1917) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `exec_context_get_syscall_archs` (function, line 1951) `char** exec_context_get_syscall_archs(const ExecContext *c)`
  - `SET_FOREACH` (function, line 1959) `SET_FOREACH(id, c->syscall_archs)`
  - `exec_context_get_syscall_log` (function, line 1975) `char** exec_context_get_syscall_log(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1986) `HASHMAP_FOREACH_KEY(val, id, c->syscall_log)`
  - `exec_context_get_address_families` (function, line 2002) `char** exec_context_get_address_families(const ExecContext *c)`
  - `SET_FOREACH` (function, line 2008) `SET_FOREACH(af, c->address_families)`
  - `exec_context_get_restrict_filesystems` (function, line 2024) `char** exec_context_get_restrict_filesystems(const ExecContext *c)`
  - `exec_context_restrict_namespaces_set` (function, line 2038) `bool exec_context_restrict_namespaces_set(const ExecContext *c)`
  - `exec_context_restrict_filesystems_set` (function, line 2044) `bool exec_context_restrict_filesystems_set(const ExecContext *c)`
  - `exec_context_with_rootfs` (function, line 2051) `bool exec_context_with_rootfs(const ExecContext *c)`
  - `exec_context_with_rootfs_strict` (function, line 2059) `bool exec_context_with_rootfs_strict(const ExecContext *c)`
  - `exec_context_has_vpicked_extensions` (function, line 2069) `int exec_context_has_vpicked_extensions(const ExecContext *context)`
  - `FOREACH_ARRAY` (function, line 2074) `FOREACH_ARRAY(mi, context->extension_images, context->n_extension_images)`
  - `STRV_FOREACH` (function, line 2080) `STRV_FOREACH(ed, context->extension_directories)`
  - `exec_status_start` (function, line 2088) `void exec_status_start(ExecStatus *s, pid_t pid, const dual_timestamp *ts)`
  - `exec_status_exit` (function, line 2101) `void exec_status_exit(ExecStatus *s, const ExecContext *context, pid_t pid, int code, int status)`
  - `exec_status_handoff` (function, line 2118) `void exec_status_handoff(ExecStatus *s, const struct ucred *ucred, const dual_timestamp *ts)`
  - `exec_status_reset` (function, line 2131) `void exec_status_reset(ExecStatus *s)`
  - `exec_status_dump` (function, line 2137) `void exec_status_dump(const ExecStatus *s, FILE *f, const char *prefix)`
  - `exec_command_dump` (function, line 2191) `void exec_command_dump(ExecCommand *c, FILE *f, const char *prefix)`
  - `exec_command_dump_list` (function, line 2210) `void exec_command_dump_list(ExecCommand *c, FILE *f, const char *prefix)`
  - `exec_command_append_list` (function, line 2219) `void exec_command_append_list(ExecCommand **l, ExecCommand *e)`
  - `exec_command_set` (function, line 2233) `int exec_command_set(ExecCommand *c, const char *path, ...)`
  - `exec_command_append` (function, line 2258) `int exec_command_append(ExecCommand *c, const char *path, ...)`
  - `destroy_tree` (function, line 2280) `static char *destroy_tree(char *path)`
  - `exec_shared_runtime_done` (function, line 2293) `void exec_shared_runtime_done(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_free` (function, line 2307) `static ExecSharedRuntime* exec_shared_runtime_free(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_destroy` (function, line 2318) `ExecSharedRuntime* exec_shared_runtime_destroy(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_allocate` (function, line 2334) `static int exec_shared_runtime_allocate(ExecSharedRuntime **ret, const char *id)`
  - `exec_shared_runtime_add` (function, line 2359) `static int exec_shared_runtime_add(
                Manager *m,
                const char *id,
 ...`
  - `exec_shared_runtime_make` (function, line 2412) `static int exec_shared_runtime_make(
                Manager *m,
                const ExecContex...`
  - `exec_shared_runtime_acquire` (function, line 2469) `int exec_shared_runtime_acquire(Manager *m, const ExecContext *c, const char *id, bool create, Ex...`
  - `exec_shared_runtime_serialize` (function, line 2504) `int exec_shared_runtime_serialize(const Manager *m, FILE *f, FDSet *fds)`
  - `HASHMAP_FOREACH` (function, line 2511) `HASHMAP_FOREACH(rt, m->exec_shared_runtime_by_id)`
  - `exec_shared_runtime_deserialize_compat` (function, line 2586) `int exec_shared_runtime_deserialize_compat(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `exec_shared_runtime_deserialize_one` (function, line 2661) `int exec_shared_runtime_deserialize_one(Manager *m, const char *value, FDSet *fds)`
  - `exec_shared_runtime_vacuum` (function, line 2793) `void exec_shared_runtime_vacuum(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 2800) `HASHMAP_FOREACH(rt, m->exec_shared_runtime_by_id)`
  - `exec_runtime_make` (function, line 2808) `int exec_runtime_make(
                const Unit *unit,
                const ExecContext *conte...`
  - `exec_runtime_free` (function, line 2857) `ExecRuntime* exec_runtime_free(ExecRuntime *rt)`
  - `exec_runtime_destroy` (function, line 2870) `ExecRuntime* exec_runtime_destroy(ExecRuntime *rt)`
  - `exec_runtime_clear` (function, line 2879) `void exec_runtime_clear(ExecRuntime *rt)`
  - `exec_params_shallow_clear` (function, line 2887) `void exec_params_shallow_clear(ExecParameters *p)`
  - `exec_params_deep_clear` (function, line 2908) `void exec_params_deep_clear(ExecParameters *p)`
  - `exec_directory_done` (function, line 2946) `void exec_directory_done(ExecDirectory *d)`
  - `FOREACH_ARRAY` (function, line 2950) `FOREACH_ARRAY(i, d->items, d->n_items)`
  - `exec_directory_find` (function, line 2960) `static ExecDirectoryItem *exec_directory_find(ExecDirectory *d, const char *path)`
  - `exec_directory_add` (function, line 2971) `int exec_directory_add(ExecDirectory *d, const char *path, const char *symlink, ExecDirectoryFlag...`
  - `exec_directory_item_compare_func` (function, line 3013) `static int exec_directory_item_compare_func(const ExecDirectoryItem *a, const ExecDirectoryItem *b)`
  - `exec_directory_sort` (function, line 3020) `void exec_directory_sort(ExecDirectory *d)`
  - `exec_clean_mask_from_string` (function, line 3041) `ExecCleanMask exec_clean_mask_from_string(const char *s)`
  - `assert` (function, line 68) `assert(context);`
  - `terminal_set_size_fd` (function, line 120) `return terminal_set_size_fd(output_fd, tty_path, rows, cols);`
  - `IN_SET` (function, line 212) `return IN_SET(i, PROTECT_CONTROL_GROUPS_PRIVATE, PROTECT_CONTROL_GROUPS_STRICT);`
  - `FLAGS_SET` (function, line 394) `return FLAGS_SET(params->flags, EXEC_CGROUP_DELEGATE|EXEC_CONTROL_CGROUP|EXEC_IS_CONTROL);`
  - `log_unit_struct` (function, line 453) `log_unit_struct(unit, LOG_DEBUG, LOG_ITEM("EXECUTABLE=%s", executable), LOG_UNIT_MESSAGE(unit, "%s: %s", msg, strnull(cmdline)), LOG_UNIT_INVOCATION_ID(unit));`
  - `LOG_CONTEXT_PUSH_UNIT` (function, line 487) `LOG_CONTEXT_PUSH_UNIT(unit);`
  - `cgroup` (function, line 528) `* and to clone directly into the target cgroup (if we booted with cgroupv2). */ r = open_serialization_file("sd-executor-state", &f);`
  - `xsprintf` (function, line 562) `xsprintf(serialization_fd_number, "%i", fileno(f));`
  - `dual_timestamp_now` (function, line 575) `dual_timestamp_now(&start_timestamp);`
  - `FORMAT_PROC_FD_PATH` (function, line 579) `FORMAT_PROC_FD_PATH(unit->manager->executor_fd), STRV_MAKE(unit->manager->executor_path, "--deserialize", serialization_fd_number, "--log-level", max_log_levels, "--log-target", log_target_to_string(m`
  - `log_unit_debug` (function, line 604) `log_unit_debug(unit, "Forked %s as " PID_FMT " (%s CLONE_INTO_CGROUP)", command->path, pidref.pid, r > 0 ? "via" : "without");`
  - `numa_policy_reset` (function, line 649) `numa_policy_reset(&c->numa_policy);`
  - `assert_cc` (function, line 651) `assert_cc(NAMESPACE_FLAGS_INITIAL != NAMESPACE_FLAGS_ALL);`
  - `rlimit_free_all` (function, line 662) `rlimit_free_all(c->rlimit);`
  - `iovec_done` (function, line 674) `iovec_done(&c->root_hash);`
  - `bind_mount_free_many` (function, line 695) `bind_mount_free_many(c->bind_mounts, c->n_bind_mounts);`
  - `mount_image_free_many` (function, line 699) `mount_image_free_many(c->mount_images, c->n_mount_images);`
  - `temporary_filesystem_free_many` (function, line 706) `temporary_filesystem_free_many(c->temporary_filesystems, c->n_temporary_filesystems);`
  - `cpu_set_done` (function, line 709) `cpu_set_done(&c->cpu_set);`
  - `mfree` (function, line 827) `return mfree(c);`
  - `log_unit_error` (function, line 862) `log_unit_error(info->unit, "Ignoring invalid environment assignment '%s': %s", p, info->path);`
  - `strv_env_clean_with_callback` (function, line 944) `strv_env_clean_with_callback(p, invalid_env, &info);`
  - `strv_free_and_replace` (function, line 954) `strv_free_and_replace(v, m);`
  - `path_equal` (function, line 981) `return path_equal(skip_dev_prefix(resolved), tty) || (streq(skip_dev_prefix(resolved), "tty0") && tty_is_vc(tty));`
  - `fprintf` (function, line 1033) `fprintf(f, "%s%s:", prefix, name);`
  - `fputs` (function, line 1035) `fputs("\n", f);`
  - `LIST_FOREACH` (function, line 1074) `LIST_FOREACH(open_files, file, p->open_files) fprintf(f, "%sOpenFile: %s %s", prefix, file->path, open_file_flags_to_string(file->flags));`
  - `fputc` (function, line 1387) `fputc('\n', f);`
  - `fwrite` (function, line 1392) `fwrite(field->iov_base, 1, field->iov_len, f);`
  - `ioprio_normalize` (function, line 1633) `return ioprio_normalize(p);`
  - `isatty` (function, line 1714) `* use isatty(), but we'd rather not do that since opening TTYs comes with all kinds of side-effects * and is slow. Or we'd have to hardcode dev_t major information, which we'd rather avoid. Why bother`
  - `log_debug_errno` (function, line 1845) `log_debug_errno(errno, "Failed to get process nice value, ignoring: %m");`
  - `strv_sort` (function, line 1945) `strv_sort(l);`
  - `strv_new` (function, line 2035) `return strv_new(NULL);`
  - `LIST_INSERT_AFTER` (function, line 2229) `LIST_INSERT_AFTER(command, *l, end, e);`
  - `va_start` (function, line 2240) `va_start(ap, path);`
  - `va_end` (function, line 2243) `va_end(ap);`
  - `strv_free` (function, line 2250) `strv_free(l);`
  - `free_and_replace` (function, line 2253) `free_and_replace(c->path, p);`
  - `log_debug` (function, line 2286) `log_debug("Spawning process to nuke '%s'", path);`
  - `safe_close_pair` (function, line 2303) `safe_close_pair(rt->userns_storage_socket);`
  - `DEFINE_TRIVIAL_UNREF_FUNC` (function, line 2315) `DEFINE_TRIVIAL_UNREF_FUNC(ExecSharedRuntime, exec_shared_runtime, exec_shared_runtime_free);`
  - `TAKE_PTR` (function, line 2409) `TAKE_PTR(rt);`
  - `safe_close` (function, line 2630) `safe_close(rt->netns_storage_socket[0]);`
  - `log_unit_debug_errno` (function, line 2649) `log_unit_debug_errno(u, r, "Failed to put runtime parameter to manager's storage: %m");`
  - `exec_shared_runtime_unref` (function, line 2861) `exec_shared_runtime_unref(rt->shared);`
  - `dynamic_creds_unref` (function, line 2863) `dynamic_creds_unref(rt->dynamic_creds);`
  - `close_many_unset` (function, line 2916) `close_many_unset(p->fds, p->n_socket_fds + p->n_stashed_fds);`
  - `free_many_charp` (function, line 2922) `free_many_charp(p->prefix, _EXEC_DIRECTORY_TYPE_MAX);`
  - `close_many_and_free` (function, line 2930) `close_many_and_free(p->idle_pipe, 4);`
  - `open_file_free_many` (function, line 2939) `open_file_free_many(&p->open_files);`
  - `free` (function, line 2952) `free(i->path);`
  - `path_compare` (function, line 3017) `return path_compare(a->path, b->path);`
  - `typesafe_qsort` (function, line 3031) `typesafe_qsort(d->items, d->n_items, exec_directory_item_compare_func);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 3069) `DEFINE_STRING_TABLE_LOOKUP(exec_input, ExecInput);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 3102) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(exec_preserve_mode, ExecPreserveMode, EXEC_PRESERVE_YES);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/namespace-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/core/dynamic-user.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/namespace.h`, `src/include/musl/sys/prctl.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/socket.h`, `src/shared/async.h`, `src/shared/cgroup-setup.h`, `src/shared/coredump-util.h`, `src/shared/cpu-set-util.h`, `src/shared/dissect-image.h`, `src/shared/fdset.h`, `src/shared/image-policy.h`, `src/shared/ioprio-util.h`, `src/shared/nsflags.h`, `src/shared/open-file.h`, `src/shared/osc-context.h`, `src/shared/rm-rf.h`, `src/shared/seccomp-util.h`, `src/shared/securebits-util.h`, `src/shared/serialize.h`, `src/shared/utmp-wtmp.h`, `src/shared/vpick.h`

## src/core/execute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExecStatus` (struct, line 95)
  - `ExecCommand` (struct, line 105)
  - `ExecSharedRuntime` (struct, line 117)
  - `ExecRuntime` (struct, line 138)
  - `QuotaLimit` (struct, line 157)
  - `ExecDirectoryItem` (struct, line 164)
  - `ExecDirectory` (struct, line 171)
  - `ExecContext` (struct, line 195)
  - `ExecParameters` (struct, line 418)
  - `ExecUtmpMode` (enum, line 22)
  - `ExecInput` (enum, line 30)
  - `ExecOutput` (enum, line 43)
  - `ExecPreserveMode` (enum, line 60)
  - `ExecKeyringMode` (enum, line 68)
  - `MemoryTHP` (enum, line 76)
  - `ExecCleanMask` (enum, line 178)
  - `ExecFlags` (enum, line 396)
  - `start_timestamp` (type_alias, line 95) `typedef struct ExecStatus { dual_timestamp start_timestamp;`
  - `n_ref` (type_alias, line 117) `typedef struct ExecSharedRuntime { unsigned n_ref;`
  - `quota_absolute` (type_alias, line 156) `typedef struct QuotaLimit { uint64_t quota_absolute;`
  - `mode` (type_alias, line 170) `typedef struct ExecDirectory { mode_t mode;`
  - `runtime_scope` (type_alias, line 418) `typedef struct ExecParameters { RuntimeScope runtime_scope;`
  - `EXEC_DIRECTORY_TYPE_SHALL_CHOWN` (function, line 150) `static inline bool EXEC_DIRECTORY_TYPE_SHALL_CHOWN(ExecDirectoryType t)`
  - `exec_input_is_terminal` (function, line 487) `static inline bool exec_input_is_terminal(ExecInput i)`
  - `exec_context_has_tty` (function, line 494) `static inline bool exec_context_has_tty(const ExecContext *context)`
  - `exec_input_is_inheritable` (function, line 504) `static inline bool exec_input_is_inheritable(ExecInput i)`
  - `LIST_FIELDS` (function, line 110) `LIST_FIELDS(ExecCommand, command);`
  - `LIST_HEAD` (function, line 454) `LIST_HEAD(OpenFile, open_files);`
  - `IN_SET` (function, line 489) `return IN_SET(i, EXEC_INPUT_TTY, EXEC_INPUT_TTY_FORCE, EXEC_INPUT_TTY_FAIL);`
  - `assert` (function, line 496) `assert(context);`
  - `time` (function, line 509) `* duplicated for both input and output at the same time (since they then would cause a feedback * loop). */ return exec_input_is_terminal(i) || IN_SET(i, EXEC_INPUT_SOCKET, EXEC_INPUT_NAMED_FD);`
  - `exec_spawn` (function, line 514) `int exec_spawn( Unit *unit, ExecCommand *command, const ExecContext *context, ExecParameters *exec_params, ExecRuntime *runtime, const CGroupContext *cgroup_context, PidRef *ret);`
  - `exec_command_done` (function, line 523) `void exec_command_done(ExecCommand *c);`
  - `exec_command_done_array` (function, line 525) `void exec_command_done_array(ExecCommand *c, size_t n);`
  - `exec_command_free` (function, line 526) `ExecCommand* exec_command_free(ExecCommand *c);`
  - `exec_command_free_list` (function, line 528) `ExecCommand* exec_command_free_list(ExecCommand *c);`
  - `exec_command_free_array` (function, line 529) `void exec_command_free_array(ExecCommand **c, size_t n);`
  - `exec_command_reset_status_array` (function, line 530) `void exec_command_reset_status_array(ExecCommand *c, size_t n);`
  - `exec_command_reset_status_list_array` (function, line 531) `void exec_command_reset_status_list_array(ExecCommand **c, size_t n);`
  - `exec_command_dump` (function, line 532) `void exec_command_dump(ExecCommand *c, FILE *f, const char *prefix);`
  - `exec_command_dump_list` (function, line 534) `void exec_command_dump_list(ExecCommand *c, FILE *f, const char *prefix);`
  - `exec_command_append_list` (function, line 535) `void exec_command_append_list(ExecCommand **l, ExecCommand *e);`
  - `exec_context_init` (function, line 538) `void exec_context_init(ExecContext *c);`
  - `exec_context_done` (function, line 540) `void exec_context_done(ExecContext *c);`
  - `exec_context_dump` (function, line 541) `void exec_context_dump(const ExecContext *c, FILE* f, const char *prefix);`
  - `exec_context_destroy_runtime_directory` (function, line 542) `int exec_context_destroy_runtime_directory(const ExecContext *c, const char *runtime_prefix);`
  - `exec_context_destroy_mount_ns_dir` (function, line 544) `int exec_context_destroy_mount_ns_dir(Unit *u);`
  - `exec_context_may_touch_console` (function, line 547) `bool exec_context_may_touch_console(const ExecContext *c);`
  - `exec_context_maintains_privileges` (function, line 549) `bool exec_context_maintains_privileges(const ExecContext *c);`
  - `exec_context_shall_ansi_seq_reset` (function, line 550) `bool exec_context_shall_ansi_seq_reset(const ExecContext *c);`
  - `exec_context_get_effective_ioprio` (function, line 551) `int exec_context_get_effective_ioprio(const ExecContext *c);`
  - `exec_context_get_effective_mount_apivfs` (function, line 553) `bool exec_context_get_effective_mount_apivfs(const ExecContext *c);`
  - `exec_context_get_effective_bind_log_sockets` (function, line 554) `bool exec_context_get_effective_bind_log_sockets(const ExecContext *c);`
  - `exec_context_free_log_extra_fields` (function, line 555) `void exec_context_free_log_extra_fields(ExecContext *c);`
  - `exec_context_revert_tty` (function, line 557) `void exec_context_revert_tty(ExecContext *c, sd_id128_t invocation_id);`
  - `exec_context_get_clean_directories` (function, line 559) `int exec_context_get_clean_directories(ExecContext *c, char **prefix, ExecCleanMask mask, char ***ret);`
  - `exec_context_get_clean_mask` (function, line 561) `int exec_context_get_clean_mask(ExecContext *c, ExecCleanMask *ret);`
  - `exec_context_tty_path` (function, line 562) `const char* exec_context_tty_path(const ExecContext *context);`
  - `exec_context_apply_tty_size` (function, line 564) `int exec_context_apply_tty_size(const ExecContext *context, int input_fd, int output_fd, const char *tty_path);`
  - `exec_context_tty_reset` (function, line 565) `void exec_context_tty_reset(const ExecContext *context, const ExecParameters *parameters, sd_id128_t invocation_id);`
  - `exec_context_get_rlimit` (function, line 566) `uint64_t exec_context_get_rlimit(const ExecContext *c, const char *name);`
  - `exec_context_get_oom_score_adjust` (function, line 568) `int exec_context_get_oom_score_adjust(const ExecContext *c);`
  - `exec_context_get_coredump_filter` (function, line 569) `uint64_t exec_context_get_coredump_filter(const ExecContext *c);`
  - `exec_context_get_nice` (function, line 570) `int exec_context_get_nice(const ExecContext *c);`
  - `exec_context_get_cpu_sched_policy` (function, line 571) `int exec_context_get_cpu_sched_policy(const ExecContext *c);`
  - `exec_context_get_cpu_sched_priority` (function, line 572) `int exec_context_get_cpu_sched_priority(const ExecContext *c);`
  - `exec_context_get_timer_slack_nsec` (function, line 573) `uint64_t exec_context_get_timer_slack_nsec(const ExecContext *c);`
  - `exec_context_get_set_login_environment` (function, line 574) `bool exec_context_get_set_login_environment(const ExecContext *c);`
  - `exec_context_get_syscall_filter` (function, line 575) `char** exec_context_get_syscall_filter(const ExecContext *c);`
  - `exec_context_get_syscall_archs` (function, line 576) `char** exec_context_get_syscall_archs(const ExecContext *c);`
  - `exec_context_get_syscall_log` (function, line 577) `char** exec_context_get_syscall_log(const ExecContext *c);`
  - `exec_context_get_address_families` (function, line 578) `char** exec_context_get_address_families(const ExecContext *c);`
  - `exec_context_get_restrict_filesystems` (function, line 579) `char** exec_context_get_restrict_filesystems(const ExecContext *c);`
  - `exec_context_restrict_namespaces_set` (function, line 580) `bool exec_context_restrict_namespaces_set(const ExecContext *c);`
  - `exec_context_restrict_filesystems_set` (function, line 581) `bool exec_context_restrict_filesystems_set(const ExecContext *c);`
  - `exec_context_with_rootfs` (function, line 582) `bool exec_context_with_rootfs(const ExecContext *c);`
  - `exec_context_with_rootfs_strict` (function, line 583) `bool exec_context_with_rootfs_strict(const ExecContext *c);`
  - `exec_context_has_vpicked_extensions` (function, line 584) `int exec_context_has_vpicked_extensions(const ExecContext *context);`
  - `exec_status_start` (function, line 586) `void exec_status_start(ExecStatus *s, pid_t pid, const dual_timestamp *ts);`
  - `exec_status_exit` (function, line 588) `void exec_status_exit(ExecStatus *s, const ExecContext *context, pid_t pid, int code, int status);`
  - `exec_status_handoff` (function, line 589) `void exec_status_handoff(ExecStatus *s, const struct ucred *ucred, const dual_timestamp *ts);`
  - `exec_status_dump` (function, line 590) `void exec_status_dump(const ExecStatus *s, FILE *f, const char *prefix);`
  - `exec_status_reset` (function, line 591) `void exec_status_reset(ExecStatus *s);`
  - `exec_shared_runtime_acquire` (function, line 592) `int exec_shared_runtime_acquire(Manager *m, const ExecContext *c, const char *id, bool create, ExecSharedRuntime **ret);`
  - `exec_shared_runtime_destroy` (function, line 594) `ExecSharedRuntime *exec_shared_runtime_destroy(ExecSharedRuntime *r);`
  - `exec_shared_runtime_serialize` (function, line 597) `int exec_shared_runtime_serialize(const Manager *m, FILE *f, FDSet *fds);`
  - `exec_shared_runtime_deserialize_compat` (function, line 599) `int exec_shared_runtime_deserialize_compat(Unit *u, const char *key, const char *value, FDSet *fds);`
  - `exec_shared_runtime_deserialize_one` (function, line 600) `int exec_shared_runtime_deserialize_one(Manager *m, const char *value, FDSet *fds);`
  - `exec_shared_runtime_done` (function, line 601) `void exec_shared_runtime_done(ExecSharedRuntime *rt);`
  - `exec_shared_runtime_vacuum` (function, line 602) `void exec_shared_runtime_vacuum(Manager *m);`
  - `exec_runtime_make` (function, line 603) `int exec_runtime_make(const Unit *unit, const ExecContext *context, ExecSharedRuntime *shared, DynamicCreds *creds, ExecRuntime **ret);`
  - `exec_runtime_free` (function, line 605) `ExecRuntime* exec_runtime_free(ExecRuntime *rt);`
  - `exec_runtime_destroy` (function, line 607) `ExecRuntime* exec_runtime_destroy(ExecRuntime *rt);`
  - `exec_runtime_clear` (function, line 608) `void exec_runtime_clear(ExecRuntime *rt);`
  - `exec_params_needs_control_subcgroup` (function, line 609) `int exec_params_needs_control_subcgroup(const ExecParameters *params);`
  - `exec_params_get_cgroup_path` (function, line 611) `int exec_params_get_cgroup_path(const ExecParameters *params, const CGroupContext *c, const char *prefix, char **ret);`
  - `exec_params_shallow_clear` (function, line 612) `void exec_params_shallow_clear(ExecParameters *p);`
  - `exec_params_deep_clear` (function, line 613) `void exec_params_deep_clear(ExecParameters *p);`
  - `exec_params_dump` (function, line 614) `void exec_params_dump(const ExecParameters *p, FILE* f, const char *prefix);`
  - `exec_context_get_cpu_affinity_from_numa` (function, line 615) `bool exec_context_get_cpu_affinity_from_numa(const ExecContext *c);`
  - `exec_directory_done` (function, line 617) `void exec_directory_done(ExecDirectory *d);`
  - `exec_directory_add` (function, line 619) `int exec_directory_add(ExecDirectory *d, const char *path, const char *symlink, ExecDirectoryFlags flags);`
  - `exec_directory_sort` (function, line 620) `void exec_directory_sort(ExecDirectory *d);`
  - `exec_directory_is_private` (function, line 621) `bool exec_directory_is_private(const ExecContext *context, ExecDirectoryType type);`
  - `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 622) `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING(exec_clean_mask, ExecCleanMask);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 624) `DECLARE_STRING_TABLE_LOOKUP(exec_input, ExecInput);`
  - `exec_needs_mount_namespace` (function, line 640) `bool exec_needs_mount_namespace(const ExecContext *context, const ExecParameters *params);`
  - `exec_needs_network_namespace` (function, line 642) `bool exec_needs_network_namespace(const ExecContext *context);`
  - `exec_needs_ipc_namespace` (function, line 643) `bool exec_needs_ipc_namespace(const ExecContext *context);`
  - `exec_needs_pid_namespace` (function, line 644) `bool exec_needs_pid_namespace(const ExecContext *context, const ExecParameters *params);`
  - `exec_get_protect_control_groups` (function, line 645) `ProtectControlGroups exec_get_protect_control_groups(const ExecContext *context);`
  - `exec_needs_cgroup_namespace` (function, line 647) `bool exec_needs_cgroup_namespace(const ExecContext *context);`
  - `exec_needs_cgroup_mount` (function, line 648) `bool exec_needs_cgroup_mount(const ExecContext *context);`
  - `exec_is_cgroup_mount_read_only` (function, line 649) `bool exec_is_cgroup_mount_read_only(const ExecContext *context);`
  - `exec_get_private_notify_socket_path` (function, line 650) `const char* exec_get_private_notify_socket_path(const ExecContext *context, const ExecParameters *params, bool needs_sandboxing);`
  - `exec_log_level_max_with_exec_params` (function, line 652) `int exec_log_level_max_with_exec_params(const ExecContext *context, const ExecParameters *params);`
  - `exec_log_level_max` (function, line 654) `int exec_log_level_max(const ExecContext *context);`
  - `LOG_CONTEXT_PUSH_KEY_VALUE` (function, line 673) `LOG_CONTEXT_PUSH_KEY_VALUE(LOG_EXEC_ID_FIELD(p), p->unit_id);`
  - `LOG_CONTEXT_PUSH_IOV` (function, line 675) `LOG_CONTEXT_PUSH_IOV(c->log_extra_fields, c->n_log_extra_fields) \ LOG_CONTEXT_SET_LOG_LEVEL(exec_log_level_max_with_exec_params(c, p)) \ LOG_SET_PREFIX(p->unit_id);`
  - `EXEC_STDIN_DATA_MAX` (macro, line 19) `#define EXEC_STDIN_DATA_MAX`
  - `EXEC_PARAMETERS_INIT` (macro, line 473) `#define EXEC_PARAMETERS_INIT(_flags)`
  - `LOG_EXEC_ID_FIELD` (macro, line 659) `#define LOG_EXEC_ID_FIELD(ep)`
  - `LOG_EXEC_INVOCATION_ID_FIELD` (macro, line 662) `#define LOG_EXEC_INVOCATION_ID_FIELD(ep)`
  - `LOG_EXEC_MESSAGE` (macro, line 666) `#define LOG_EXEC_MESSAGE(ep, fmt, ...)`
  - `LOG_EXEC_ID` (macro, line 667) `#define LOG_EXEC_ID(ep)`
  - `LOG_EXEC_INVOCATION_ID` (macro, line 668) `#define LOG_EXEC_INVOCATION_ID(ep)`
  - `_LOG_CONTEXT_PUSH_EXEC` (macro, line 669) `#define _LOG_CONTEXT_PUSH_EXEC(ec, ep, p, c)`
  - `LOG_CONTEXT_PUSH_EXEC` (macro, line 678) `#define LOG_CONTEXT_PUSH_EXEC(ec, ep)`
- Depends on: `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/ratelimit.h`, `src/basic/rlimit-util.h`, `src/basic/time-util.h`, `src/core/core-forward.h`, `src/core/namespace.h`, `src/shared/bus-unit-util.h`, `src/shared/cpu-set-util.h`, `src/shared/exec-util.h`, `src/shared/numa-util.h`, `src/systemd/sd-id128.h`
- Imported by: `src/analyze/test-verify.c`, `src/core/dbus-execute.c`, `src/core/dbus-service.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/load-fragment.c`, `src/core/manager.c`, `src/core/manager.h`, `src/core/mount.h`, `src/core/service.c`, `src/core/socket.h`, `src/core/swap.h`, `src/core/unit.c`, `src/core/unit.h`, `src/core/varlink-execute.c`, `src/core/varlink-unit.c`, `src/test/test-tables.c`

## src/core/executor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 32) `static int help(void)`
  - `parse_argv` (function, line 63) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 178) `static int run(int argc, char *argv[])`
  - `main` (function, line 272) `int main(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 30) `STATIC_DESTRUCTOR_REGISTER(arg_serialization, fclosep);`
  - `printf` (function, line 40) `printf("%s [OPTIONS...]\n\n" "%sSandbox and execute processes.%s\n\n" " -h --help Show this help and exit\n" " --version Print version string and exit\n" " --log-target=TARGET Set log target (console,`
  - `assert` (function, line 84) `assert(argc >= 0);`
  - `version` (function, line 92) `case ARG_VERSION: return version();`
  - `safe_fclose` (function, line 159) `safe_fclose(arg_serialization);`
  - `assert_not_reached` (function, line 168) `default: assert_not_reached();`
  - `_cleanup_` (function, line 184) `_cleanup_(exec_params_deep_clear) ExecParameters params = EXEC_PARAMETERS_INIT(/* flags= */ 0);`
  - `exec_context_init` (function, line 197) `exec_context_init(&context);`
  - `cgroup_context_init` (function, line 199) `cgroup_context_init(&cgroup_context);`
  - `log_set_always_reopen_console` (function, line 202) `log_set_always_reopen_console(true);`
  - `log_set_prohibit_ipc` (function, line 203) `log_set_prohibit_ipc(true);`
  - `log_setup` (function, line 204) `log_setup();`
  - `log_open` (function, line 212) `log_open();`
  - `LOG_CONTEXT_PUSH_EXEC` (function, line 244) `LOG_CONTEXT_PUSH_EXEC(&context, &params);`
  - `exit_status_to_string` (function, line 258) `exit_status_to_string(exit_status, EXIT_STATUS_LIBC | EXIT_STATUS_SYSTEMD));`
  - `log_struct_errno` (function, line 259) `log_struct_errno(LOG_ERR, r, LOG_MESSAGE_ID(SD_MESSAGE_SPAWN_FAILED_STR), LOG_EXEC_MESSAGE(&params, "Failed at step %s spawning %s: %m", status, command.path), LOG_ITEM("EXECUTABLE=%s", command.path))`
  - `save_argc_argv` (function, line 279) `save_argc_argv(argc, argv);`
  - `mac_selinux_finish` (function, line 282) `mac_selinux_finish();`
  - `static_destruct` (function, line 284) `static_destruct();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/getopt-defs.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-invoke.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/label-util.h`, `src/shared/pretty-print.h`, `src/shared/selinux-util.h`, `src/systemd/sd-messages.h`

## src/core/fuzz-execute-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exec_fuzz_one` (function, line 30) `static void exec_fuzz_one(FILE *f, FDSet *fdset)`
  - `LLVMFuzzerTestOneInput` (function, line 79) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `_cleanup_` (function, line 32) `_cleanup_(exec_params_deep_clear) ExecParameters params = EXEC_PARAMETERS_INIT(/* flags= */ 0);`
  - `exec_context_init` (function, line 47) `exec_context_init(&exec_context);`
  - `cgroup_context_init` (function, line 49) `cgroup_context_init(&cgroup_context);`
  - `exec_command_done_array` (function, line 70) `exec_command_done_array(&command, /* n= */ 1);`
  - `exec_shared_runtime_done` (function, line 72) `exec_shared_runtime_done(&shared);`
  - `dynamic_user_free` (function, line 75) `dynamic_user_free(dynamic_creds.user);`
  - `free` (function, line 76) `free(runtime.ephemeral_copy);`
  - `safe_close_pair` (function, line 77) `safe_close_pair(runtime.ephemeral_storage_socket);`
  - `fuzz_setup_logging` (function, line 86) `fuzz_setup_logging();`
  - `assert_se` (function, line 88) `assert_se(fdset = fdset_new());`
- Depends on: `src/basic/fd-util.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/shared/fdset.h`

## src/core/fuzz-manager-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 18) `fuzz_setup_logging();`
  - `assert_se` (function, line 20) `assert_se(manager_new(RUNTIME_SCOPE_SYSTEM, MANAGER_TEST_RUN_MINIMAL|MANAGER_TEST_DONT_OPEN_EXECUTOR, &m) >= 0);`
  - `manager_override_log_level` (function, line 24) `manager_override_log_level(m, log_get_max_level());`
  - `manager_override_log_target` (function, line 25) `manager_override_log_target(m, log_get_target());`
- Depends on: `src/basic/fd-util.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/shared/fdset.h`

## src/core/fuzz-unit-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `assert_se` (function, line 27) `assert_se(f);`
  - `log_notice` (function, line 56) `log_notice("Skipping test because ListenNetlink= is present");`
  - `fuzz_setup_logging` (function, line 62) `fuzz_setup_logging();`
  - `UNIT_VTABLE` (function, line 72) `UNIT_VTABLE(u)->sections, config_item_perf_lookup, load_fragment_gperf_lookup, 0, u, NULL);`
  - `unit_dump` (function, line 82) `unit_dump(u, g, "");`
  - `manager_dump` (function, line 83) `manager_dump(m, g, /* patterns= */ NULL, ">>>");`
- Depends on: `src/basic/fd-util.h`, `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/core/load-fragment.h`, `src/core/manager-dump.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/fuzz/fuzz.h`, `src/shared/conf-parser.h`

## src/core/generate-bpf-delegate-configs.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Convert the bpf_{cmd,map_type,prog_type,attach_type} enums into a string arr
- Language: py
- Symbols:
  - `print_usage_and_exit` (function, line 12) `def print_usage_and_exit()`

## src/core/generator-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lookup_paths_mkdir_generator` (function, line 10) `int lookup_paths_mkdir_generator(LookupPaths *p)`
  - `lookup_paths_trim_generator` (function, line 25) `void lookup_paths_trim_generator(LookupPaths *p)`
  - `lookup_paths_flush_generator` (function, line 38) `void lookup_paths_flush_generator(LookupPaths *p)`
  - `assert` (function, line 13) `assert(p);`
  - `RET_GATHER` (function, line 20) `RET_GATHER(r, mkdir_p_label(p->generator_early, 0755));`
- Depends on: `src/basic/errno-util.h`, `src/core/generator-setup.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/mkdir-label.h`, `src/shared/rm-rf.h`

## src/core/generator-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lookup_paths_mkdir_generator` (function, line 5) `int lookup_paths_mkdir_generator(LookupPaths *p);`
  - `lookup_paths_trim_generator` (function, line 7) `void lookup_paths_trim_generator(LookupPaths *p);`
  - `lookup_paths_flush_generator` (function, line 8) `void lookup_paths_flush_generator(LookupPaths *p);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/generator-setup.c`, `src/core/manager.c`

## src/core/ima-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ima_setup` (function, line 19) `int ima_setup(void)`
  - `log_debug_errno` (function, line 28) `log_debug_errno(errno, "IMA support is disabled in the kernel, ignoring: %m");`
  - `log_warning_errno` (function, line 33) `log_warning_errno(errno, "Another IMA custom policy has already been loaded, ignoring: %m");`
  - `log_error_errno` (function, line 44) `log_error_errno(errno, "Failed to open the IMA kernel interface "IMA_SECFS_POLICY", ignoring: %m");`
  - `safe_close` (function, line 58) `safe_close(imafd);`
  - `log_info` (function, line 84) `done: log_info("Successfully loaded the IMA custom policy "IMA_POLICY_PATH".");`
  - `IMA_SECFS_DIR` (macro, line 15) `#define IMA_SECFS_DIR`
  - `IMA_SECFS_POLICY` (macro, line 17) `#define IMA_SECFS_POLICY`
  - `IMA_POLICY_PATH` (macro, line 18) `#define IMA_POLICY_PATH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/core/ima-setup.h`, `src/include/override/fcntl.h`

## src/core/ima-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ima_setup` (function, line 8) `int ima_setup(void);`
- Imported by: `src/core/ima-setup.c`, `src/core/main.c`

## src/core/import-creds.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ImportCredentialsContext` (struct, line 69)
  - `target_dir_fd` (type_alias, line 68) `typedef struct ImportCredentialsContext { int target_dir_fd;`
  - `import_credentials_context_done` (function, line 74) `static void import_credentials_context_done(ImportCredentialsContext *c)`
  - `acquire_credential_directory` (function, line 80) `static int acquire_credential_directory(ImportCredentialsContext *c, const char *path, bool with_...`
  - `open_credential_file_for_write` (function, line 114) `static int open_credential_file_for_write(int target_dir_fd, const char *dir_name, const char *n)`
  - `credential_size_ok` (function, line 132) `static bool credential_size_ok(const ImportCredentialsContext *c, const char *name, uint64_t size)`
  - `finalize_credentials_dir` (function, line 150) `static int finalize_credentials_dir(const char *dir, const char *envvar)`
  - `import_credentials_boot` (function, line 170) `static int import_credentials_boot(void)`
  - `FOREACH_STRING` (function, line 186) `FOREACH_STRING(p,
                       "/.extra/credentials/", /* specific to this boot menu */...`
  - `FOREACH_ARRAY` (function, line 210) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `proc_cmdline_callback` (function, line 286) `static int proc_cmdline_callback(const char *key, const char *value, void *data)`
  - `import_credentials_proc_cmdline` (function, line 362) `static int import_credentials_proc_cmdline(ImportCredentialsContext *c)`
  - `import_credentials_qemu` (function, line 376) `static int import_credentials_qemu(ImportCredentialsContext *c)`
  - `FOREACH_ARRAY` (function, line 406) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `parse_smbios_strings` (function, line 473) `static int parse_smbios_strings(ImportCredentialsContext *c, const char *data, size_t size)`
  - `import_credentials_smbios` (function, line 575) `static int import_credentials_smbios(ImportCredentialsContext *c)`
  - `import_credentials_initrd` (function, line 611) `static int import_credentials_initrd(ImportCredentialsContext *c)`
  - `FOREACH_ARRAY` (function, line 641) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `import_credentials_trusted` (function, line 703) `static int import_credentials_trusted(void)`
  - `merge_credentials_trusted` (function, line 729) `static int merge_credentials_trusted(const char *creds_dir)`
  - `symlink_credential_dir` (function, line 762) `static int symlink_credential_dir(const char *envvar, const char *path, const char *where)`
  - `setenv_notify_socket` (function, line 785) `static int setenv_notify_socket(void)`
  - `report_credentials_per_func` (function, line 802) `static int report_credentials_per_func(const char *title, int (*get_directory_func)(const char **...`
  - `FOREACH_ARRAY` (function, line 821) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `report_credentials` (function, line 839) `static void report_credentials(void)`
  - `import_credentials` (function, line 851) `int import_credentials(void)`
  - `assert` (function, line 76) `assert(c);`
  - `safe_close` (function, line 77) `safe_close(c->target_dir_fd);`
  - `log_error_errno` (function, line 126) `return log_error_errno(errno, "Failed to create %s/%s: %m", dir_name, n);`
  - `log_warning` (function, line 138) `log_warning("Credential '%s' is larger than allowed limit (%s > %s), skipping.", name, FORMAT_BYTES(size), FORMAT_BYTES(CREDENTIAL_SIZE_MAX));`
  - `log_debug` (function, line 197) `log_debug("No credentials passed via %s.", p);`
  - `log_warning_errno` (function, line 200) `log_warning_errno(errno, "Failed to open '%s', ignoring: %m", p);`
  - `RET_GATHER` (function, line 713) `RET_GATHER(ret, import_credentials_qemu(&c));`
  - `log_full` (function, line 845) `log_full(p > 0 || q > 0 ? LOG_INFO : LOG_DEBUG, "Acquired %i regular credentials, %i untrusted credentials.", p > 0 ? p : 0, q > 0 ? q : 0);`
  - `log_notice` (function, line 893) `log_notice("systemd.import_credentials=no is set, skipping importing of credentials.");`
  - `QEMU_FWCFG_PATH` (macro, line 374) `#define QEMU_FWCFG_PATH`
- Depends on: `src/basic/confidential-virt.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/recurse-dir.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/import-creds.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mount.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/smbios11.h`

## src/core/import-creds.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `import_credentials` (function, line 3) `int import_credentials(void);`
- Imported by: `src/core/import-creds.c`, `src/core/main.c`

## src/core/ipe-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ipe_setup` (function, line 20) `int ipe_setup(void)`
  - `STRV_FOREACH` (function, line 43) `STRV_FOREACH(policy, policies)`
  - `log_debug_errno` (function, line 31) `log_debug_errno(errno, "IPE support is disabled in the kernel, ignoring: %m");`
  - `CONF_PATHS_NULSTR` (function, line 40) `CONF_PATHS_NULSTR("ipe"));`
  - `log_info` (function, line 112) `log_info("Successfully loaded and activated the IPE policy %s.", policy_name);`
  - `IPE_SECFS_DIR` (macro, line 16) `#define IPE_SECFS_DIR`
  - `IPE_SECFS_NEW_POLICY` (macro, line 18) `#define IPE_SECFS_NEW_POLICY`
  - `IPE_SECFS_POLICIES` (macro, line 19) `#define IPE_SECFS_POLICIES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/ipe-setup.h`, `src/shared/copy.h`

## src/core/ipe-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ipe_setup` (function, line 3) `int ipe_setup(void);`
- Imported by: `src/core/ipe-setup.c`, `src/core/main.c`

## src/core/job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `job_new_raw` (function, line 28) `Job* job_new_raw(Unit *unit)`
  - `manager_get_new_job_id` (function, line 48) `static uint32_t manager_get_new_job_id(Manager *m)`
  - `job_new` (function, line 70) `Job* job_new(Unit *unit, JobType type)`
  - `job_unlink` (function, line 87) `void job_unlink(Job *j)`
  - `job_free` (function, line 113) `Job* job_free(Job *j)`
  - `job_set_state` (function, line 131) `static void job_set_state(Job *j, JobState state)`
  - `job_uninstall` (function, line 158) `void job_uninstall(Job *j)`
  - `jobs_may_late_merge` (function, line 185) `static bool jobs_may_late_merge(const Job *j, const Job *uj)`
  - `job_merge_into_installed` (function, line 212) `static void job_merge_into_installed(Job *j, Job *other)`
  - `job_install` (function, line 231) `Job* job_install(Job *j)`
  - `job_install_deserialized` (function, line 290) `int job_install_deserialized(Job *j)`
  - `job_dependency_new` (function, line 330) `JobDependency* job_dependency_new(Job *subject, Job *object, bool matters, bool conflicts)`
  - `job_dependency_free` (function, line 359) `void job_dependency_free(JobDependency *l)`
  - `job_dump` (function, line 370) `void job_dump(Job *j, FILE *f, const char *prefix)`
  - `job_type_lookup_merge` (function, line 417) `JobType job_type_lookup_merge(JobType a, JobType b)`
  - `job_type_is_redundant` (function, line 434) `bool job_type_is_redundant(JobType a, UnitActiveState b)`
  - `job_type_collapse` (function, line 473) `JobType job_type_collapse(JobType t, Unit *u)`
  - `job_type_merge_and_collapse` (function, line 509) `int job_type_merge_and_collapse(JobType *a, JobType b, Unit *u)`
  - `job_is_runnable` (function, line 520) `static bool job_is_runnable(Job *j)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 543) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)
                if (other->job && job_co...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 551) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)
                if (other->job && job_c...`
  - `job_change_type` (function, line 562) `static void job_change_type(Job *j, JobType newtype)`
  - `job_start_message_format` (function, line 573) `static const char* job_start_message_format(Unit *u, JobType t)`
  - `job_emit_start_message` (function, line 585) `static void job_emit_start_message(Unit *u, uint32_t job_id, JobType t)`
  - `job_done_message_format` (function, line 638) `static const char* job_done_message_format(Unit *u, JobType t, JobResult result)`
  - `job_done_mid` (function, line 727) `static const char* job_done_mid(JobType type, JobResult result)`
  - `job_emit_done_message` (function, line 747) `static void job_emit_done_message(Unit *u, uint32_t job_id, JobType t, JobResult result)`
  - `job_perform_on_unit` (function, line 848) `static int job_perform_on_unit(Job **j)`
  - `job_run_and_invalidate` (function, line 905) `int job_run_and_invalidate(Job *j)`
  - `job_fail_dependencies` (function, line 986) `static void job_fail_dependencies(Unit *u, UnitDependencyAtom match_atom)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 991) `UNIT_FOREACH_DEPENDENCY(other, u, match_atom)`
  - `job_finish_and_invalidate` (function, line 1003) `int job_finish_and_invalidate(Job *j, JobResult result, bool recursive, bool already)`
  - `itself` (function, line 1075) `* And JOB_FAILURE is already handled by the unit itself (unit_notify). */
        if (IN_SET(resu...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1092) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_AFTER)
                if (other->job)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1097) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_BEFORE)
                if (other->job)`
  - `job_dispatch_timer` (function, line 1117) `static int job_dispatch_timer(sd_event_source *s, uint64_t monotonic, void *userdata)`
  - `job_start_timer` (function, line 1139) `int job_start_timer(Job *j, bool job_running)`
  - `job_add_to_run_queue` (function, line 1188) `void job_add_to_run_queue(Job *j)`
  - `job_add_to_dbus_queue` (function, line 1206) `void job_add_to_dbus_queue(Job *j)`
  - `job_dbus_path` (function, line 1221) `char* job_dbus_path(Job *j)`
  - `job_serialize` (function, line 1232) `int job_serialize(Job *j, FILE *f)`
  - `job_deserialize` (function, line 1257) `int job_deserialize(Job *j, FILE *f)`
  - `job_coldplug` (function, line 1355) `int job_coldplug(Job *j)`
  - `job_shutdown_magic` (function, line 1401) `void job_shutdown_magic(Job *j)`
  - `job_get_timeout` (function, line 1436) `int job_get_timeout(Job *j, usec_t *ret)`
  - `job_may_gc` (function, line 1464) `bool job_may_gc(Job *j)`
  - `job_add_to_gc_queue` (function, line 1510) `void job_add_to_gc_queue(Job *j)`
  - `job_compare_id` (function, line 1524) `static int job_compare_id(Job * const *a, Job * const *b)`
  - `sort_job_list` (function, line 1528) `static size_t sort_job_list(Job **list, size_t n)`
  - `job_get_before` (function, line 1547) `int job_get_before(Job *j, Job*** ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1562) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1573) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)`
  - `job_get_after` (function, line 1591) `int job_get_after(Job *j, Job*** ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1601) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1616) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)`
  - `job_type_to_access_method` (function, line 1677) `const char* job_type_to_access_method(JobType t)`
  - `job_set_activation_details` (function, line 1731) `void job_set_activation_details(Job *j, ActivationDetails *info)`
  - `assert` (function, line 33) `assert(unit);`
  - `assert_se` (function, line 58) `assert_se(!overflow);`
  - `prioq_remove` (function, line 97) `prioq_remove(j->manager->run_queue, j, &j->run_queue_idx);`
  - `LIST_REMOVE` (function, line 102) `LIST_REMOVE(dbus_queue, j->manager->dbus_job_queue, j);`
  - `sd_bus_track_unref` (function, line 123) `sd_bus_track_unref(j->bus_track);`
  - `strv_free` (function, line 125) `strv_free(j->deserialized_clients);`
  - `activation_details_unref` (function, line 126) `activation_details_unref(j->activation_details);`
  - `mfree` (function, line 128) `return mfree(j);`
  - `unit_add_to_gc_queue` (function, line 177) `unit_add_to_gc_queue(j->unit);`
  - `unit_add_to_dbus_queue` (function, line 179) `unit_add_to_dbus_queue(j->unit);`
  - `hashmap_remove_value` (function, line 181) `hashmap_remove_value(j->manager->jobs, UINT32_TO_PTR(j->id), j);`
  - `job_type_is_superset` (function, line 209) `return job_type_is_superset(uj->type, j->type);`
  - `log_unit_debug` (function, line 252) `log_unit_debug(uj->unit, "Merged %s/%s into installed job %s/%s as %"PRIu32, j->unit->id, job_type_to_string(j->type), uj->unit->id, job_type_to_string(uj->type), uj->id);`
  - `LIST_PREPEND` (function, line 354) `LIST_PREPEND(object, object->object_list, l);`
  - `free` (function, line 367) `free(l);`
  - `fprintf` (function, line 376) `fprintf(f, "%s-> Job %u:\n" "%s\tAction: %s -> %s\n" "%s\tState: %s\n" "%s\tIrreversible: %s\n" "%s\tMay GC: %s\n", prefix, j->id, prefix, j->unit->id, job_type_to_string(j->type), prefix, job_state_t`
  - `assert_cc` (function, line 419) `assert_cc(ELEMENTSOF(job_merging_table) == _JOB_TYPE_MAX_MERGING * (_JOB_TYPE_MAX_MERGING - 1) / 2);`
  - `UNIT_IS_ACTIVE_OR_RELOADING` (function, line 437) `case JOB_START: case JOB_VERIFY_ACTIVE: return UNIT_IS_ACTIVE_OR_RELOADING(b);`
  - `UNIT_IS_INACTIVE_OR_FAILED` (function, line 441) `case JOB_STOP: return UNIT_IS_INACTIVE_OR_FAILED(b);`
  - `assert_not_reached` (function, line 468) `default: assert_not_reached();`
  - `log_unit_struct` (function, line 622) `log_unit_struct(u, LOG_INFO, msg_fmt, ident, LOG_ITEM("JOB_ID=%" PRIu32, job_id), LOG_ITEM("JOB_TYPE=%s", job_type_to_string(t)), LOG_UNIT_INVOCATION_ID(u), mid);`
  - `unit_status_printf` (function, line 634) `unit_status_printf(u, STATUS_TYPE_NORMAL, "", format, ident);`
  - `change` (function, line 895) `* only waiting for unit status change (common for device units). The latter ensures that job start * messages for device units are correctly shown. Note that if the job disappears too quickly, e.g. * `
  - `unit_start_on_termination_deps` (function, line 1084) `unit_start_on_termination_deps(u, UNIT_ATOM_ON_FAILURE);`
  - `unit_trigger_notify` (function, line 1087) `unit_trigger_notify(u);`
  - `unit_submit_to_start_when_upheld_queue` (function, line 1105) `unit_submit_to_start_when_upheld_queue(u);`
  - `unit_submit_to_stop_when_bound_queue` (function, line 1106) `unit_submit_to_stop_when_bound_queue(u);`
  - `unit_submit_to_stop_when_unneeded_queue` (function, line 1107) `unit_submit_to_stop_when_unneeded_queue(u);`
  - `manager_check_finished` (function, line 1112) `manager_check_finished(u->manager);`
  - `log_unit_warning` (function, line 1123) `log_unit_warning(j->unit, "Job %s/%s timed out.", j->unit->id, job_type_to_string(j->type));`
  - `emergency_action` (function, line 1128) `emergency_action( u->manager, u->job_timeout_action, EMERGENCY_ACTION_IS_WATCHDOG|EMERGENCY_ACTION_WARN|EMERGENCY_ACTION_SLEEP_5S, u->job_timeout_reboot_arg, /* exit_status= */ -1, "job timed out");`
  - `sd_event_source_set_time` (function, line 1160) `return sd_event_source_set_time(j->timer_event_source, timeout_time);`
  - `manager_trigger_run_queue` (function, line 1203) `manager_trigger_run_queue(j->manager);`
  - `bus_track_serialize` (function, line 1248) `bus_track_serialize(j->bus_track, f, "subscribed");`
  - `activation_details_serialize` (function, line 1250) `activation_details_serialize(j->activation_details, f);`
  - `fputc` (function, line 1254) `fputc('\n', f);`
  - `log_debug` (function, line 1350) `log_debug("Unknown job serialization key: %s", l);`
  - `dual_timestamp_now` (function, line 1421) `dual_timestamp_now(j->manager->timestamps + MANAGER_TIMESTAMP_SHUTDOWN_START);`
  - `manager_invalidate_startup_units` (function, line 1428) `manager_invalidate_startup_units(j->manager);`
  - `CMP` (function, line 1526) `return CMP((*a)->id, (*b)->id);`
  - `typesafe_qsort` (function, line 1534) `typesafe_qsort(list, n, job_compare_id);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1643) `DEFINE_STRING_TABLE_LOOKUP(job_state, JobState);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/prioq.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/cgroup.h`, `src/core/dbus-job.h`, `src/core/dbus.h`, `src/core/job.h`, `src/core/manager.h`, `src/core/unit.h`, `src/shared/async.h`, `src/shared/condition.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JobDependency` (struct, line 77)
  - `Job` (struct, line 90)
  - `JobType` (enum, line 8)
  - `JobState` (enum, line 52)
  - `JobResult` (enum, line 59)
  - `job_type_is_mergeable` (function, line 166) `static inline bool job_type_is_mergeable(JobType a, JobType b)`
  - `job_type_is_conflicting` (function, line 170) `static inline bool job_type_is_conflicting(JobType a, JobType b)`
  - `job_type_is_superset` (function, line 174) `static inline bool job_type_is_superset(JobType a, JobType b)`
  - `LIST_FIELDS` (function, line 82) `LIST_FIELDS(JobDependency, subject);`
  - `LIST_HEAD` (function, line 97) `LIST_HEAD(JobDependency, subject_list);`
  - `job_new` (function, line 146) `Job* job_new(Unit *unit, JobType type);`
  - `job_new_raw` (function, line 148) `Job* job_new_raw(Unit *unit);`
  - `job_unlink` (function, line 149) `void job_unlink(Job *job);`
  - `job_free` (function, line 150) `Job* job_free(Job *job);`
  - `job_install` (function, line 152) `Job* job_install(Job *j);`
  - `job_install_deserialized` (function, line 154) `int job_install_deserialized(Job *j);`
  - `job_uninstall` (function, line 155) `void job_uninstall(Job *j);`
  - `job_dump` (function, line 156) `void job_dump(Job *j, FILE *f, const char *prefix);`
  - `job_serialize` (function, line 158) `int job_serialize(Job *j, FILE *f);`
  - `job_deserialize` (function, line 159) `int job_deserialize(Job *j, FILE *f);`
  - `job_coldplug` (function, line 160) `int job_coldplug(Job *j);`
  - `job_dependency_new` (function, line 161) `JobDependency* job_dependency_new(Job *subject, Job *object, bool matters, bool conflicts);`
  - `job_dependency_free` (function, line 163) `void job_dependency_free(JobDependency *l);`
  - `job_type_collapse` (function, line 188) `JobType job_type_collapse(JobType t, Unit *u);`
  - `job_type_merge_and_collapse` (function, line 189) `int job_type_merge_and_collapse(JobType *a, JobType b, Unit *u);`
  - `job_add_to_run_queue` (function, line 191) `void job_add_to_run_queue(Job *j);`
  - `job_add_to_dbus_queue` (function, line 193) `void job_add_to_dbus_queue(Job *j);`
  - `job_start_timer` (function, line 194) `int job_start_timer(Job *j, bool job_running);`
  - `job_run_and_invalidate` (function, line 196) `int job_run_and_invalidate(Job *j);`
  - `job_finish_and_invalidate` (function, line 198) `int job_finish_and_invalidate(Job *j, JobResult result, bool recursive, bool already);`
  - `job_dbus_path` (function, line 199) `char* job_dbus_path(Job *j);`
  - `job_shutdown_magic` (function, line 201) `void job_shutdown_magic(Job *j);`
  - `job_get_timeout` (function, line 203) `int job_get_timeout(Job *j, usec_t *ret);`
  - `job_may_gc` (function, line 205) `bool job_may_gc(Job *j);`
  - `job_add_to_gc_queue` (function, line 207) `void job_add_to_gc_queue(Job *j);`
  - `job_get_before` (function, line 208) `int job_get_before(Job *j, Job*** ret);`
  - `job_get_after` (function, line 210) `int job_get_after(Job *j, Job*** ret);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 211) `DECLARE_STRING_TABLE_LOOKUP(job_type, JobType);`
  - `job_type_to_access_method` (function, line 217) `const char* job_type_to_access_method(JobType t);`
  - `job_compare` (function, line 219) `int job_compare(Job *a, Job *b, UnitDependencyAtom assume_dep);`
  - `job_set_activation_details` (function, line 221) `void job_set_activation_details(Job *j, ActivationDetails *info);`
- Depends on: `src/basic/list.h`, `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/job.c`, `src/core/unit.h`, `src/test/test-tables.c`

## src/core/kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `kill_context_init` (function, line 9) `void kill_context_init(KillContext *c)`
  - `kill_context_dump` (function, line 20) `void kill_context_dump(KillContext *c, FILE *f, const char *prefix)`
  - `assert` (function, line 11) `assert(c);`
  - `fprintf` (function, line 25) `fprintf(f, "%sKillMode: %s\n" "%sKillSignal: SIG%s\n" "%sRestartKillSignal: SIG%s\n" "%sFinalKillSignal: SIG%s\n" "%sSendSIGKILL: %s\n" "%sSendSIGHUP: %s\n", prefix, kill_mode_to_string(c->kill_mode),`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 47) `DEFINE_STRING_TABLE_LOOKUP(kill_mode, KillMode);`
- Depends on: `src/basic/signal-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/core/kill.h`, `src/include/musl/stdio.h`

## src/core/kill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `KillContext` (struct, line 16)
  - `KillMode` (enum, line 6)
  - `KillWhom` (enum, line 26)
  - `kill_mode` (type_alias, line 15) `typedef struct KillContext { KillMode kill_mode;`
  - `restart_kill_signal` (function, line 46) `static inline int restart_kill_signal(const KillContext *c)`
  - `kill_context_init` (function, line 39) `void kill_context_init(KillContext *c);`
  - `kill_context_dump` (function, line 41) `void kill_context_dump(KillContext *c, FILE *f, const char *prefix);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 42) `DECLARE_STRING_TABLE_LOOKUP(kill_mode, KillMode);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-kill.c`, `src/core/kill.c`, `src/core/mount.h`, `src/core/scope.h`, `src/core/service.h`, `src/core/unit.h`, `src/test/test-tables.c`

## src/core/kmod-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_modalias_recurse_dir_cb` (function, line 18) `static int match_modalias_recurse_dir_cb(
                RecurseDirEvent event,
                ...`
  - `has_virtio_feature` (function, line 51) `static bool has_virtio_feature(const char *name, char **modaliases)`
  - `has_virtio_rng` (function, line 72) `static bool has_virtio_rng(void)`
  - `has_virtio_pci` (function, line 76) `static bool has_virtio_pci(void)`
  - `may_have_virtio` (function, line 80) `static bool may_have_virtio(void)`
  - `in_qemu` (function, line 85) `static bool in_qemu(void)`
  - `in_vmware` (function, line 89) `static bool in_vmware(void)`
  - `in_hyperv` (function, line 93) `static bool in_hyperv(void)`
  - `may_have_vsock_loopback` (function, line 97) `static bool may_have_vsock_loopback(void)`
  - `kmod_setup` (function, line 102) `int kmod_setup(void)`
  - `FOREACH_ELEMENT` (function, line 161) `FOREACH_ELEMENT(kmod, kmod_table)`
  - `log_debug_errno` (function, line 42) `log_debug_errno(r, "Failed to read %s, ignoring: %m", path);`
  - `IN_SET` (function, line 87) `return IN_SET(detect_vm(), VIRTUALIZATION_KVM, VIRTUALIZATION_QEMU);`
  - `bool` (function, line 110) `bool (*condition_fn)(void);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/recurse-dir.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/kmod-setup.h`, `src/shared/efi-api.h`, `src/shared/module-util.h`

## src/core/kmod-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `kmod_setup` (function, line 3) `int kmod_setup(void);`
- Imported by: `src/core/kmod-setup.c`, `src/core/main.c`

## src/core/load-dropin.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_find_dropin_paths` (function, line 15) `int unit_find_dropin_paths(Unit *u, bool use_unit_path_cache, char ***paths)`
  - `process_deps` (function, line 26) `static int process_deps(Unit *u, UnitDependency dependency, const char *dir_suffix)`
  - `STRV_FOREACH` (function, line 39) `STRV_FOREACH(p, paths)`
  - `unit_load_dropin` (function, line 108) `int unit_load_dropin(Unit *u)`
  - `STRV_FOREACH` (function, line 138) `STRV_FOREACH(f, u->dropin_paths)`
  - `assert` (function, line 17) `assert(u);`
  - `unit_file_find_dropin_paths` (function, line 18) `return unit_file_find_dropin_paths(NULL, u->manager->lookup_paths.search_path, use_unit_path_cache ? u->manager->unit_path_cache : NULL, ".d", ".conf", u->id, u->aliases, paths);`
  - `log_unit_debug` (function, line 45) `log_unit_debug(u, "%s dependency on %s is masked by %s, ignoring.", unit_dependency_to_string(dependency), entry, *p);`
  - `log_unit_warning_errno` (function, line 52) `log_unit_warning_errno(u, r, "%s dropin %s unreadable, ignoring: %m", unit_dependency_to_string(dependency), *p);`
  - `log_unit_warning` (function, line 57) `log_unit_warning(u, "%s dependency dropin %s is not a symlink, ignoring.", unit_dependency_to_string(dependency), *p);`
  - `UNIT_VTABLE` (function, line 142) `UNIT_VTABLE(u)->sections, config_item_perf_lookup, load_fragment_gperf_lookup, 0, u, &st);`
- Depends on: `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/load-dropin.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/unit.h`, `src/shared/conf-parser.h`, `src/shared/dropin.h`

## src/core/load-dropin.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_find_dropin_paths` (function, line 7) `int unit_find_dropin_paths(Unit *u, bool use_unit_path_cache, char ***paths);`
  - `unit_load_dropin` (function, line 9) `int unit_load_dropin(Unit *u);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/load-dropin.c`, `src/core/unit.c`

## src/core/load-fragment.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_socket_protocol` (function, line 75) `static int parse_socket_protocol(const char *s)`
  - `parse_crash_chvt` (function, line 87) `int parse_crash_chvt(const char *value, int *data)`
  - `parse_confirm_spawn` (function, line 105) `int parse_confirm_spawn(const char *value, char **console)`
  - `contains_instance_specifier_superset` (function, line 167) `bool contains_instance_specifier_superset(const char *s)`
  - `unit_is_likely_recursive_template_dependency` (function, line 202) `int unit_is_likely_recursive_template_dependency(Unit *u, const char *name, const char *format)`
  - `config_parse_unit_deps` (function, line 244) `int config_parse_unit_deps(
                const char *unit,
                const char *filenam...`
  - `config_parse_obsolete_unit_deps` (function, line 301) `int config_parse_obsolete_unit_deps(
                const char *unit,
                const char...`
  - `config_parse_unit_string_printf` (function, line 319) `int config_parse_unit_string_printf(
                const char *unit,
                const char...`
  - `config_parse_reboot_parameter` (function, line 348) `int config_parse_reboot_parameter(
                const char *unit,
                const char *...`
  - `config_parse_unit_strv_printf` (function, line 382) `int config_parse_unit_strv_printf(
                const char *unit,
                const char *...`
  - `config_parse_unit_path_printf` (function, line 411) `int config_parse_unit_path_printf(
                const char *unit,
                const char *...`
  - `config_parse_colon_separated_paths` (function, line 443) `int config_parse_colon_separated_paths(
                const char *unit,
                const c...`
  - `config_parse_unit_path_strv_printf` (function, line 501) `int config_parse_unit_path_strv_printf(
                const char *unit,
                const c...`
  - `patch_var_run` (function, line 557) `static int patch_var_run(
                const char *unit,
                const char *filename,...`
  - `config_parse_socket_listen` (function, line 584) `int config_parse_socket_listen(
                const char *unit,
                const char *fil...`
  - `config_parse_exec_nice` (function, line 705) `int config_parse_exec_nice(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec_oom_score_adjust` (function, line 744) `int config_parse_exec_oom_score_adjust(
                const char *unit,
                const c...`
  - `config_parse_exec_coredump_filter` (function, line 783) `int config_parse_exec_coredump_filter(
                const char *unit,
                const ch...`
  - `config_parse_kill_mode` (function, line 821) `int config_parse_kill_mode(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec` (function, line 863) `int config_parse_exec(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_socket_bindtodevice` (function, line 1078) `int config_parse_socket_bindtodevice(
                const char *unit,
                const cha...`
  - `config_parse_exec_input` (function, line 1117) `int config_parse_exec_input(
                const char *unit,
                const char *filena...`
  - `config_parse_exec_input_text` (function, line 1189) `int config_parse_exec_input_text(
                const char *unit,
                const char *f...`
  - `config_parse_exec_input_data` (function, line 1252) `int config_parse_exec_input_data(
                const char *unit,
                const char *f...`
  - `config_parse_exec_output` (function, line 1310) `int config_parse_exec_output(
                const char *unit,
                const char *filen...`
  - `config_parse_exec_io_class` (function, line 1436) `int config_parse_exec_io_class(
                const char *unit,
                const char *fil...`
  - `config_parse_exec_io_priority` (function, line 1473) `int config_parse_exec_io_priority(
                const char *unit,
                const char *...`
  - `config_parse_exec_cpu_sched_policy` (function, line 1510) `int config_parse_exec_cpu_sched_policy(
                const char *unit,
                const c...`
  - `config_parse_numa_mask` (function, line 1553) `int config_parse_numa_mask(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec_cpu_sched_prio` (function, line 1591) `int config_parse_exec_cpu_sched_prio(
                const char *unit,
                const cha...`
  - `config_parse_root_image_options` (function, line 1629) `int config_parse_root_image_options(
                const char *unit,
                const char...`
  - `STRV_FOREACH_PAIR` (function, line 1664) `STRV_FOREACH_PAIR(first, second, l)`
  - `config_parse_exec_root_hash` (function, line 1696) `int config_parse_exec_root_hash(
                const char *unit,
                const char *fi...`
  - `config_parse_exec_root_hash_sig` (function, line 1754) `int config_parse_exec_root_hash_sig(
                const char *unit,
                const char...`
  - `config_parse_exec_cpu_affinity` (function, line 1815) `int config_parse_exec_cpu_affinity(
                const char *unit,
                const char ...`
  - `config_parse_capability_set` (function, line 1847) `int config_parse_capability_set(
                const char *unit,
                const char *fi...`
  - `config_parse_exec_selinux_context` (function, line 1880) `int config_parse_exec_selinux_context(
                const char *unit,
                const ch...`
  - `config_parse_exec_apparmor_profile` (function, line 1928) `int config_parse_exec_apparmor_profile(
                const char *unit,
                const c...`
  - `config_parse_exec_smack_process_label` (function, line 1976) `int config_parse_exec_smack_process_label(
                const char *unit,
                cons...`
  - `config_parse_timer` (function, line 2024) `int config_parse_timer(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_trigger_unit` (function, line 2089) `int config_parse_trigger_unit(
                const char *unit,
                const char *file...`
  - `config_parse_path_spec` (function, line 2140) `int config_parse_path_spec(
                const char *unit,
                const char *filenam...`
  - `config_parse_socket_service` (function, line 2198) `int config_parse_socket_service(
                const char *unit,
                const char *fi...`
  - `config_parse_fdname` (function, line 2242) `int config_parse_fdname(
                const char *unit,
                const char *filename,
...`
  - `config_parse_service_sockets` (function, line 2281) `int config_parse_service_sockets(
                const char *unit,
                const char *f...`
  - `config_parse_bus_name` (function, line 2334) `int config_parse_bus_name(
                const char *unit,
                const char *filename...`
  - `config_parse_service_timeout` (function, line 2368) `int config_parse_service_timeout(
                const char *unit,
                const char *f...`
  - `config_parse_timeout_abort` (function, line 2408) `int config_parse_timeout_abort(
                const char *unit,
                const char *fil...`
  - `config_parse_service_timeout_abort` (function, line 2441) `int config_parse_service_timeout_abort(
                const char *unit,
                const c...`
  - `config_parse_user_group_compat` (function, line 2463) `int config_parse_user_group_compat(
                const char *unit,
                const char ...`
  - `config_parse_user_group_strv_compat` (function, line 2512) `int config_parse_user_group_strv_compat(
                const char *unit,
                const ...`
  - `config_parse_working_directory` (function, line 2569) `int config_parse_working_directory(
                const char *unit,
                const char ...`
  - `config_parse_unit_env_file` (function, line 2630) `int config_parse_unit_env_file(
                const char *unit,
                const char *fil...`
  - `config_parse_environ` (function, line 2676) `int config_parse_environ(
                const char *unit,
                const char *filename,...`
  - `config_parse_pass_environ` (function, line 2749) `int config_parse_pass_environ(
                const char *unit,
                const char *file...`
  - `config_parse_unset_environ` (function, line 2818) `int config_parse_unset_environ(
                const char *unit,
                const char *fil...`
  - `config_parse_log_extra_fields` (function, line 2887) `int config_parse_log_extra_fields(
                const char *unit,
                const char *...`
  - `config_parse_log_namespace` (function, line 2956) `int config_parse_log_namespace(
                const char *unit,
                const char *fil...`
  - `config_parse_unit_condition_path` (function, line 2997) `int config_parse_unit_condition_path(
                const char *unit,
                const cha...`
  - `config_parse_unit_condition_string` (function, line 3052) `int config_parse_unit_condition_string(
                const char *unit,
                const c...`
  - `config_parse_unit_mounts_for` (function, line 3104) `int config_parse_unit_mounts_for(
                const char *unit,
                const char *f...`
  - `config_parse_documentation` (function, line 3157) `int config_parse_documentation(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_filter` (function, line 3205) `int config_parse_syscall_filter(
                const char *unit,
                const char *fi...`
  - `config_parse_syscall_log` (function, line 3298) `int config_parse_syscall_log(
                const char *unit,
                const char *filen...`
  - `config_parse_syscall_archs` (function, line 3370) `int config_parse_syscall_archs(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_errno` (function, line 3418) `int config_parse_syscall_errno(
                const char *unit,
                const char *fil...`
  - `config_parse_address_families` (function, line 3457) `int config_parse_address_families(
                const char *unit,
                const char *...`
  - `config_parse_namespace_flags` (function, line 3539) `int config_parse_namespace_flags(
                const char *unit,
                const char *f...`
  - `config_parse_restrict_filesystems` (function, line 3605) `int config_parse_restrict_filesystems(
                const char *unit,
                const ch...`
  - `config_parse_unit_slice` (function, line 3674) `int config_parse_unit_slice(
                const char *unit,
                const char *filena...`
  - `config_parse_cpu_quota` (function, line 3716) `int config_parse_cpu_quota(
                const char *unit,
                const char *filenam...`
  - `config_parse_unit_cpu_set` (function, line 3750) `int config_parse_unit_cpu_set(
                const char *unit,
                const char *file...`
  - `config_parse_memory_limit` (function, line 3781) `int config_parse_memory_limit(
                const char *unit,
                const char *file...`
  - `config_parse_tasks_max` (function, line 3860) `int config_parse_tasks_max(
                const char *unit,
                const char *filenam...`
  - `config_parse_delegate` (function, line 3908) `int config_parse_delegate(
                const char *unit,
                const char *filename...`
  - `config_parse_delegate_subgroup` (function, line 3984) `int config_parse_delegate_subgroup(
                const char *unit,
                const char ...`
  - `config_parse_managed_oom_mode` (function, line 4020) `int config_parse_managed_oom_mode(
                const char *unit,
                const char *...`
  - `config_parse_managed_oom_mem_pressure_limit` (function, line 4056) `int config_parse_managed_oom_mem_pressure_limit(
                const char *unit,
              ...`
  - `config_parse_managed_oom_mem_pressure_duration_sec` (function, line 4094) `int config_parse_managed_oom_mem_pressure_duration_sec(
                const char *unit,
       ...`
  - `config_parse_device_allow` (function, line 4132) `int config_parse_device_allow(
                const char *unit,
                const char *file...`
  - `config_parse_io_device_weight` (function, line 4194) `int config_parse_io_device_weight(
                const char *unit,
                const char *...`
  - `config_parse_io_device_latency` (function, line 4267) `int config_parse_io_device_latency(
                const char *unit,
                const char ...`
  - `config_parse_io_limit` (function, line 4338) `int config_parse_io_limit(
                const char *unit,
                const char *filename...`
  - `LIST_FOREACH` (function, line 4405) `LIST_FOREACH(device_limits, t, c->io_device_limits)
                if (path_equal(resolved, t->p...`
  - `config_parse_job_mode_isolate` (function, line 4428) `int config_parse_job_mode_isolate(
                const char *unit,
                const char *...`
  - `config_parse_exec_directories` (function, line 4459) `int config_parse_exec_directories(
                const char *unit,
                const char *...`
  - `config_parse_exec_quota` (function, line 4563) `int config_parse_exec_quota(
                const char *unit,
                const char *filena...`
  - `config_parse_set_credential` (function, line 4605) `int config_parse_set_credential(
                const char *unit,
                const char *fi...`
  - `config_parse_load_credential` (function, line 4690) `int config_parse_load_credential(
                const char *unit,
                const char *f...`
  - `config_parse_import_credential` (function, line 4763) `int config_parse_import_credential(
                const char *unit,
                const char ...`
  - `config_parse_service_refresh_on_reload` (function, line 4823) `int config_parse_service_refresh_on_reload(
                const char *unit,
                con...`
  - `config_parse_set_status` (function, line 4872) `int config_parse_set_status(
                const char *unit,
                const char *filena...`
  - `config_parse_namespace_path_strv` (function, line 4936) `int config_parse_namespace_path_strv(
                const char *unit,
                const cha...`
  - `config_parse_temporary_filesystems` (function, line 5011) `int config_parse_temporary_filesystems(
                const char *unit,
                const c...`
  - `config_parse_bind_paths` (function, line 5082) `int config_parse_bind_paths(
                const char *unit,
                const char *filena...`
  - `config_parse_mount_images` (function, line 5209) `int config_parse_mount_images(
                const char *unit,
                const char *file...`
  - `config_parse_extension_images` (function, line 5359) `int config_parse_extension_images(
                const char *unit,
                const char *...`
  - `config_parse_job_timeout_sec` (function, line 5496) `int config_parse_job_timeout_sec(
                const char *unit,
                const char *f...`
  - `config_parse_job_running_timeout_sec` (function, line 5534) `int config_parse_job_running_timeout_sec(
                const char *unit,
                const...`
  - `config_parse_emergency_action` (function, line 5566) `int config_parse_emergency_action(
                const char *unit,
                const char *...`
  - `config_parse_pid_file` (function, line 5604) `int config_parse_pid_file(
                const char *unit,
                const char *filename...`
  - `config_parse_exit_status` (function, line 5655) `int config_parse_exit_status(
                const char *unit,
                const char *filen...`
  - `config_parse_disable_controllers` (function, line 5690) `int config_parse_disable_controllers(
                const char *unit,
                const cha...`
  - `config_parse_ip_filter_bpf_progs` (function, line 5725) `int config_parse_ip_filter_bpf_progs(
                const char *unit,
                const cha...`
  - `config_parse_bpf_foreign_program` (function, line 5781) `int config_parse_bpf_foreign_program(
                const char *unit,
                const cha...`
  - `config_parse_cgroup_socket_bind` (function, line 5843) `int config_parse_cgroup_socket_bind(
                const char *unit,
                const char...`
  - `config_parse_restrict_network_interfaces` (function, line 5888) `int config_parse_restrict_network_interfaces(
                const char *unit,
                c...`
  - `config_parse_mount_node` (function, line 5953) `int config_parse_mount_node(
                const char *unit,
                const char *filena...`
  - `config_parse_concurrency_max` (function, line 5994) `int config_parse_concurrency_max(
                const char *unit,
                const char *f...`
  - `config_parse_bind_network_interface` (function, line 6016) `int config_parse_bind_network_interface(
                const char *unit,
                const ...`
  - `merge_by_names` (function, line 6057) `static int merge_by_names(Unit *u, Set *names, const char *id)`
  - `unit_load_fragment` (function, line 6093) `int unit_load_fragment(Unit *u)`
  - `unit_dump_config_items` (function, line 6212) `void unit_dump_config_items(FILE *f)`
  - `NULSTR_FOREACH` (function, line 6316) `NULSTR_FOREACH(i, load_fragment_gperf_nulstr)`
  - `FOREACH_ELEMENT` (function, line 6328) `FOREACH_ELEMENT(j, table)
                        if (p->parse == j->callback)`
  - `config_parse_show_status` (function, line 6353) `int config_parse_show_status(
                const char *unit,
                const char *filen...`
  - `config_parse_output_restricted` (function, line 6379) `int config_parse_output_restricted(
                const char *unit,
                const char ...`
  - `config_parse_crash_chvt` (function, line 6426) `int config_parse_crash_chvt(
                const char *unit,
                const char *filena...`
  - `config_parse_swap_priority` (function, line 6452) `int config_parse_swap_priority(
                const char *unit,
                const char *fil...`
  - `config_parse_watchdog_sec` (function, line 6499) `int config_parse_watchdog_sec(
                const char *unit,
                const char *file...`
  - `config_parse_tty_size` (function, line 6530) `int config_parse_tty_size(
                const char *unit,
                const char *filename...`
  - `config_parse_log_filter_patterns` (function, line 6556) `int config_parse_log_filter_patterns(
                const char *unit,
                const cha...`
  - `config_parse_open_file` (function, line 6606) `int config_parse_open_file(
                const char *unit,
                const char *filenam...`
  - `config_parse_cgroup_nft_set` (function, line 6642) `int config_parse_cgroup_nft_set(
                const char *unit,
                const char *fi...`
  - `config_parse_protect_hostname` (function, line 6660) `int config_parse_protect_hostname(
                const char *unit,
                const char *...`
  - `DEFINE_CONFIG_PARSE` (function, line 126) `DEFINE_CONFIG_PARSE(config_parse_socket_protocol, parse_socket_protocol);`
  - `assert` (function, line 171) `assert(s);`
  - `log_syntax` (function, line 274) `log_syntax(unit, LOG_WARNING, filename, line, r, "Invalid syntax, ignoring: %s", rvalue);`
  - `config_parse_string` (function, line 345) `return config_parse_string(unit, filename, line, section, section_line, lvalue, ltype, k, data, userdata);`
  - `config_parse_strv` (function, line 408) `return config_parse_strv(unit, filename, line, section, section_line, lvalue, ltype, k, data, userdata);`
  - `config_parse_path` (function, line 440) `return config_parse_path(unit, filename, line, section, section_line, lvalue, ltype, k, data, userdata);`
  - `free_and_replace` (function, line 579) `free_and_replace(*path, z);`
  - `socket_free_ports` (function, line 607) `socket_free_ports(s);`
  - `LIST_APPEND` (function, line 701) `LIST_APPEND(port, s->ports, TAKE_PTR(p));`
  - `log_oom` (function, line 1031) `return log_oom();`
  - `exec_command_append_list` (function, line 1070) `exec_command_append_list(e, nec);`
  - `memcpy` (function, line 1302) `memcpy((uint8_t*) q + c->stdin_data_size, p, sz);`
  - `cpu_set_done` (function, line 1580) `cpu_set_done(cpu_set);`
  - `free_and_replace_full` (function, line 1693) `return free_and_replace_full(c->root_image_options, options, mount_options_free_all);`
  - `iovec_done` (function, line 1719) `iovec_done(&c->root_hash);`
  - `timer_free_values` (function, line 2051) `timer_free_values(t);`
  - `LIST_PREPEND` (function, line 2084) `LIST_PREPEND(value, t->values, v);`
  - `path_free_specs` (function, line 2165) `path_free_specs(p);`
  - `unit_ref_set` (function, line 2237) `unit_ref_set(&s->service, UNIT(s), x);`
  - `exec_context_free_log_extra_fields` (function, line 2909) `exec_context_free_log_extra_fields(c);`
  - `TAKE_PTR` (function, line 2953) `TAKE_PTR(k);`
  - `free` (function, line 3195) `free(*a);`
  - `set_remove` (function, line 3535) `set_remove(c->address_families, INT_TO_PTR(af));`
  - `config_parse_cpu_set` (function, line 3778) `return config_parse_cpu_set(unit, filename, line, section, section_line, lvalue, ltype, k, data, userdata);`
  - `free_and_strdup_warn` (function, line 4017) `return free_and_strdup_warn(&c->delegate_subgroup, rvalue);`
  - `cgroup_context_add_device_allow` (function, line 4191) `return cgroup_context_add_device_allow(c, resolved, permissions);`
  - `log_notice` (function, line 4453) `log_notice("%s is deprecated. Please use OnFailureJobMode= instead", lvalue);`
  - `exec_directory_done` (function, line 4482) `exec_directory_done(ed);`
  - `SET_FLAG` (function, line 4866) `else SET_FLAG(s->refresh_on_reload_flags, f, !invert);`
  - `exit_status_set_free` (function, line 4894) `exit_status_set_free(status_set);`
  - `temporary_filesystem_free_many` (function, line 5034) `temporary_filesystem_free_many(c->temporary_filesystems, c->n_temporary_filesystems);`
  - `bind_mount_free_many` (function, line 5105) `bind_mount_free_many(c->bind_mounts, c->n_bind_mounts);`
  - `mount_image_free_many` (function, line 5232) `mount_image_free_many(c->mount_images, c->n_mount_images);`
  - `cgroup_context_remove_socket_bind` (function, line 5861) `cgroup_context_remove_socket_bind(head);`
  - `config_parse_unsigned` (function, line 6013) `return config_parse_unsigned(unit, filename, line, section, section_line, lvalue, ltype, rvalue, data, userdata);`
  - `UNIT_VTABLE` (function, line 6173) `UNIT_VTABLE(u)->sections, config_item_perf_lookup, load_fragment_gperf_lookup, 0, u, NULL);`
  - `assert_se` (function, line 6321) `assert_se(p = load_fragment_gperf_lookup(i, strlen(i)));`
  - `fprintf` (function, line 6344) `fprintf(f, "[%.*s]\n", (int) prefix_len, i);`
  - `config_parse_sec` (function, line 6525) `else return config_parse_sec(unit, filename, line, section, section_line, lvalue, ltype, rvalue, data, userdata);`
  - `open_file_free_many` (function, line 6628) `open_file_free_many(head);`
  - `config_parse_nft_set` (function, line 6657) `return config_parse_nft_set(unit, filename, line, section, section_line, lvalue, ltype, rvalue, &c->nft_set_context, u);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/iovec-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/nulstr-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/core/all-units.h`, `src/core/bpf-restrict-fs.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/show-status.h`, `src/core/unit-printf.h`, `src/include/override/fcntl.h`, `src/include/override/sched.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/bpf-program.h`, `src/shared/calendarspec.h`, `src/shared/cgroup-setup.h`, `src/shared/condition.h`, `src/shared/conf-parser.h`, `src/shared/coredump-util.h`, `src/shared/cpu-set-util.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/fstab-util.h`, `src/shared/ioprio-util.h`, `src/shared/ip-protocol-list.h`, `src/shared/nsflags.h`, `src/shared/open-file.h`, `src/shared/parse-helpers.h`, `src/shared/pcre2-util.h`, `src/shared/reboot-util.h`, `src/shared/seccomp-util.h`, `src/shared/securebits-util.h`, `src/shared/selinux-util.h`, `src/shared/socket-netlink.h`, `src/shared/specifier.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/load-fragment.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `contains_instance_specifier_superset` (function, line 7) `bool contains_instance_specifier_superset(const char *s);`
  - `unit_is_likely_recursive_template_dependency` (function, line 8) `int unit_is_likely_recursive_template_dependency(Unit *u, const char *name, const char *format);`
  - `parse_crash_chvt` (function, line 11) `int parse_crash_chvt(const char *value, int *data);`
  - `parse_confirm_spawn` (function, line 12) `int parse_confirm_spawn(const char *value, char **console);`
  - `unit_load_fragment` (function, line 15) `int unit_load_fragment(Unit *u);`
  - `unit_dump_config_items` (function, line 17) `void unit_dump_config_items(FILE *f);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 19) `CONFIG_PARSER_PROTOTYPE(config_parse_unit_deps);`
  - `load_fragment_gperf_lookup` (function, line 175) `const struct ConfigPerfItem* load_fragment_gperf_lookup(const char *key, GPERF_LEN_TYPE length);`
  - `load_fragment_gperf_nulstr` (variable, line 176) `extern const char load_fragment_gperf_nulstr[];`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/core/fuzz-unit-file.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/unit.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-load-fragment.c`, `src/test/test-socket-bind.c`

## src/core/main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_find_user_config_paths` (function, line 174) `static int manager_find_user_config_paths(char ***ret_files, char ***ret_dirs)`
  - `save_console_winsize_in_environment` (function, line 204) `static int save_console_winsize_in_environment(int tty_fd)`
  - `console_setup` (function, line 241) `static int console_setup(void)`
  - `parse_timeout` (function, line 260) `static int parse_timeout(const char *value, usec_t *ret)`
  - `parse_proc_cmdline_item` (function, line 276) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `name` (function, line 583) `static int name(const char *unit,                             \
                        const cha...`
  - `config_parse_default_timeout_abort` (function, line 614) `static int config_parse_default_timeout_abort(
                const char *unit,
                ...`
  - `config_parse_oom_score_adjust` (function, line 643) `static int config_parse_oom_score_adjust(
                const char *unit,
                const...`
  - `config_parse_protect_system_pid1` (function, line 672) `static int config_parse_protect_system_pid1(
                const char *unit,
                co...`
  - `config_parse_crash_reboot` (function, line 707) `static int config_parse_crash_reboot(
                const char *unit,
                const cha...`
  - `parse_config_file` (function, line 735) `static int parse_config_file(void)`
  - `set_manager_defaults` (function, line 860) `static void set_manager_defaults(Manager *m)`
  - `set_manager_settings` (function, line 883) `static void set_manager_settings(Manager *m)`
  - `parse_argv` (function, line 912) `static int parse_argv(int argc, char *argv[])`
  - `help` (function, line 1166) `static int help(void)`
  - `prepare_reexecute` (function, line 1214) `static int prepare_reexecute(
                Manager *m,
                FILE **ret_f,
         ...`
  - `bump_file_max_and_nr_open` (function, line 1262) `static void bump_file_max_and_nr_open(void)`
  - `bump_rlimit_nofile` (function, line 1312) `static int bump_rlimit_nofile(const struct rlimit *saved_rlimit)`
  - `bump_rlimit_memlock` (function, line 1341) `static int bump_rlimit_memlock(const struct rlimit *saved_rlimit)`
  - `enforce_syscall_archs` (function, line 1376) `static int enforce_syscall_archs(Set *archs)`
  - `os_release_status` (function, line 1390) `static int os_release_status(void)`
  - `setup_os_release` (function, line 1484) `static int setup_os_release(RuntimeScope scope)`
  - `write_container_id` (function, line 1514) `static int write_container_id(void)`
  - `write_boot_or_shutdown_osc` (function, line 1530) `static int write_boot_or_shutdown_osc(const char *type)`
  - `bump_unix_max_dgram_qlen` (function, line 1562) `static int bump_unix_max_dgram_qlen(void)`
  - `fixup_environment` (function, line 1591) `static int fixup_environment(void)`
  - `FOREACH_STRING` (function, line 1614) `FOREACH_STRING(v, "COLORTERM", "NO_COLOR")`
  - `become_shutdown` (function, line 1641) `static int become_shutdown(int objective, int retval)`
  - `initialize_clock_timewarp` (function, line 1748) `static void initialize_clock_timewarp(void)`
  - `apply_clock_update` (function, line 1784) `static void apply_clock_update(void)`
  - `cmdline_take_random_seed` (function, line 1801) `static void cmdline_take_random_seed(void)`
  - `initialize_coredump` (function, line 1829) `static void initialize_coredump(bool skip_setup)`
  - `initialize_core_pattern` (function, line 1845) `static void initialize_core_pattern(bool skip_setup)`
  - `apply_protect_system` (function, line 1860) `static void apply_protect_system(bool skip_setup)`
  - `update_cpu_affinity` (function, line 1889) `static void update_cpu_affinity(bool skip_setup)`
  - `update_numa_policy` (function, line 1904) `static void update_numa_policy(bool skip_setup)`
  - `filter_args` (function, line 1925) `static void filter_args(
                const char* dst[],
                size_t *dst_index,
  ...`
  - `finish_remaining_processes` (function, line 1963) `static void finish_remaining_processes(ManagerObjective objective)`
  - `reduce_vt` (function, line 1977) `static void reduce_vt(ManagerObjective objective)`
  - `do_reexecute` (function, line 2003) `static int do_reexecute(
                ManagerObjective objective,
                int argc,
  ...`
  - `invoke_main_loop` (function, line 2192) `static int invoke_main_loop(
                Manager *m,
                const struct rlimit *sav...`
  - `log_execution_mode` (function, line 2365) `static void log_execution_mode(bool *ret_first_boot)`
  - `initialize_runtime` (function, line 2457) `static int initialize_runtime(
                bool skip_setup,
                bool first_boot,
...`
  - `do_queue_default_job` (function, line 2624) `static int do_queue_default_job(
                Manager *m,
                const char **ret_err...`
  - `save_rlimits` (function, line 2692) `static void save_rlimits(struct rlimit *saved_rlimit_nofile,
                         struct rlim...`
  - `fallback_rlimit_nofile` (function, line 2705) `static void fallback_rlimit_nofile(const struct rlimit *saved_rlimit_nofile)`
  - `fallback_rlimit_memlock` (function, line 2743) `static void fallback_rlimit_memlock(const struct rlimit *saved_rlimit_memlock)`
  - `setenv_manager_environment` (function, line 2767) `static void setenv_manager_environment(void)`
  - `STRV_FOREACH` (function, line 2770) `STRV_FOREACH(p, arg_manager_environment)`
  - `reset_arguments` (function, line 2779) `static void reset_arguments(void)`
  - `determine_default_oom_score_adjust` (function, line 2834) `static void determine_default_oom_score_adjust(void)`
  - `parse_configuration` (function, line 2861) `static int parse_configuration(const struct rlimit *saved_rlimit_nofile,
                        ...`
  - `safety_checks` (function, line 2902) `static int safety_checks(void)`
  - `initialize_security` (function, line 2955) `static int initialize_security(
                bool *loaded_policy,
                dual_timesta...`
  - `collect_fds` (function, line 3004) `static int collect_fds(FDSet **ret_fds, const char **ret_error_message)`
  - `setup_console_terminal` (function, line 3032) `static void setup_console_terminal(bool skip_setup)`
  - `early_skip_setup_check` (function, line 3046) `static bool early_skip_setup_check(int argc, char *argv[])`
  - `save_env` (function, line 3062) `static int save_env(void)`
  - `main` (function, line 3073) `int main(int argc, char *argv[])`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 172) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT(config_parse_crash_action, crash_action, CrashAction, CRASH_FREEZE);`
  - `assert` (function, line 207) `assert(tty_fd >= 0);`
  - `log_debug_errno` (function, line 212) `log_debug_errno(errno, "Failed to acquire console window size, ignoring.");`
  - `log_debug` (function, line 217) `log_debug("No console window size set, ignoring.");`
  - `reset_dev_console_fd` (function, line 254) `reset_dev_console_fd(tty_fd, /* switch_to_text= */ false);`
  - `log_warning` (function, line 307) `else log_warning("Specified core pattern '%s' is not an absolute path, ignoring.", value);`
  - `free_and_replace` (function, line 353) `else free_and_replace(arg_confirm_spawn, s);`
  - `log_warning_errno` (function, line 480) `log_warning_errno(r, "Failed to parse systemd.watchdog_sec= argument '%s', ignoring: %m", value);`
  - `free_and_strdup_warn` (function, line 508) `return free_and_strdup_warn(&arg_watchdog_pretimeout_governor, value);`
  - `free` (function, line 530) `free(arg_random_seed);`
  - `DEFINE_SETTER` (function, line 608) `DEFINE_SETTER(config_parse_level2, log_set_max_level_from_string, "log level");`
  - `manager_set_watchdog` (function, line 900) `manager_set_watchdog(m, WATCHDOG_RUNTIME, arg_runtime_watchdog);`
  - `manager_set_show_status` (function, line 908) `manager_set_show_status(m, arg_show_status, "command line");`
  - `log_show_color` (function, line 960) `log_show_color(true);`
  - `log_show_location` (function, line 971) `log_show_location(true);`
  - `log_show_time` (function, line 983) `log_show_time(true);`
  - `safe_fclose` (function, line 1115) `safe_fclose(arg_serialization);`
  - `log_set_max_level` (function, line 1137) `log_set_max_level(LOG_DEBUG);`
  - `assert_not_reached` (function, line 1151) `default: assert_not_reached();`
  - `printf` (function, line 1174) `printf("%s [OPTIONS...]\n\n" "%sStarts and monitors system and user services.%s\n\n" "This program takes no positional arguments.\n\n" "%sOptions%s:\n" " -h --help Show this help\n" " --version Show v`
  - `bus_manager_send_reloading` (function, line 1231) `bus_manager_send_reloading(m, true);`
  - `log_full_errno` (function, line 1302) `log_full_errno(ERRNO_IS_NEG_FS_WRITE_REFUSED(r) ? LOG_DEBUG : LOG_WARNING, r, "Failed to bump fs.nr_open, ignoring: %m");`
  - `assert_cc` (function, line 1353) `assert_cc(RLIM_INFINITY > 0);`
  - `status_printf` (function, line 1457) `else status_printf(NULL, 0, "Booting initrd of %s...", label);`
  - `WITH_UMASK` (function, line 1522) `WITH_UMASK(0022) r = write_string_file("/run/systemd/container", c, WRITE_STRING_FILE_CREATE);`
  - `xsprintf` (function, line 1661) `xsprintf(timeout, "--timeout=%" PRI_USEC "us", arg_defaults.timeout_stop_usec);`
  - `watchdog_close` (function, line 1726) `watchdog_close(/* disarm= */ r < 0);`
  - `execve` (function, line 1744) `execve(SYSTEMD_SHUTDOWN_BINARY_PATH, (char **) command_line, env_block);`
  - `log_info` (function, line 1767) `else log_info("RTC configured in localtime, applying delta of %i minutes to system time.", min);`
  - `log_notice` (function, line 1824) `log_notice("Successfully credited entropy passed on kernel command line.\n" "Note that the seed provided this way is accessible to unprivileged programs. " "This functionality should not be used outsi`
  - `log_error_errno` (function, line 2058) `return log_error_errno(r, "Failed to chase %s/sbin/init", switch_root_dir);`
  - `exec` (function, line 2117) `* this is on its own on exec(), but it will do it on exit(). Hence, to ensure we get a * summary here, fork() off a child, let it exit() cleanly, so that it prints the summary, * and wait() for it in `
  - `manager_status_printf` (function, line 2177) `manager_status_printf(NULL, STATUS_TYPE_EMERGENCY, ANSI_HIGHLIGHT_RED " !! " ANSI_NORMAL, "%s", *ret_error_message);`
  - `log_struct_errno` (function, line 2218) `return log_struct_errno(LOG_EMERG, objective, LOG_MESSAGE("Failed to run main loop: %m"), LOG_MESSAGE_ID(SD_MESSAGE_CORE_MAINLOOP_FAILED_STR));`
  - `manager_send_reloading` (function, line 2238) `manager_send_reloading(m);`
  - `manager_set_switching_root` (function, line 2295) `manager_set_switching_root(m, true);`
  - `assert_se` (function, line 2427) `assert_se(uname(&uts) >= 0);`
  - `install_crash_handler` (function, line 2488) `install_crash_handler();`
  - `sd_bus_error_free` (function, line 2669) `sd_bus_error_free(&error);`
  - `log_oom` (function, line 2716) `log_oom();`
  - `low` (function, line 2721) `* hard limit current kernels set is pretty low (4K), mostly for historical * reasons. According to kernel developers, the fd handling in recent kernels has been * optimized substantially enough, so th`
  - `unit_defaults_done` (function, line 2797) `unit_defaults_done(&arg_defaults);`
  - `unit_defaults_init` (function, line 2799) `unit_defaults_init(&arg_defaults, arg_runtime_scope);`
  - `cpu_set_done` (function, line 2823) `cpu_set_done(&arg_cpu_affinity);`
  - `numa_policy_reset` (function, line 2825) `numa_policy_reset(&arg_numa_policy);`
  - `log_parse_environment` (function, line 2891) `log_parse_environment();`
  - `dual_timestamp_now` (function, line 2968) `dual_timestamp_now(security_start_timestamp);`
  - `terminal_detach_session` (function, line 3040) `terminal_detach_session();`
  - `strv_free_and_replace` (function, line 3069) `strv_free_and_replace(saved_env, l);`
  - `dual_timestamp_from_monotonic` (function, line 3099) `dual_timestamp_from_monotonic(&kernel_timestamp, 0);`
  - `save_argc_argv` (function, line 3113) `save_argc_argv(argc, argv);`
  - `log_set_upgrade_syslog_to_journal` (function, line 3124) `log_set_upgrade_syslog_to_journal(true);`
  - `umask` (function, line 3131) `umask(0);`
  - `yet` (function, line 3134) `* not be activated yet (even though the log socket for it exists). */ log_set_prohibit_ipc(true);`
  - `log_set_target_and_open` (function, line 3146) `log_set_target_and_open(LOG_TARGET_KMSG);`
  - `log_open` (function, line 3166) `log_open();`
  - `disable_printk_ratelimit` (function, line 3169) `disable_printk_ratelimit();`
  - `clock_apply_epoch` (function, line 3188) `clock_apply_epoch(/* allow_backwards= */ !skip_setup);`
  - `log_set_target` (function, line 3195) `log_set_target(LOG_TARGET_JOURNAL_OR_KMSG);`
  - `lock_down_efi_variables` (function, line 3239) `lock_down_efi_variables();`
  - `log_set_always_reopen_console` (function, line 3243) `log_set_always_reopen_console(true);`
  - `unit_dump_config_items` (function, line 3289) `unit_dump_config_items(stdout);`
  - `dump_bus_properties` (function, line 3293) `dump_bus_properties(stdout);`
  - `log_close` (function, line 3323) `log_close();`
  - `manager_set_first_boot` (function, line 3393) `manager_set_first_boot(m, first_boot);`
  - `log_full` (function, line 3418) `log_full(arg_action == ACTION_TEST ? LOG_INFO : LOG_DEBUG, "Loaded units and determined initial transaction in %s.", FORMAT_TIMESPAN(after_startup - before_startup, 100 * USEC_PER_MSEC));`
  - `manager_test_summary` (function, line 3424) `manager_test_summary(m);`
  - `pager_close` (function, line 3446) `finish: pager_close();`
  - `mac_selinux_finish` (function, line 3455) `mac_selinux_finish();`
  - `__lsan_do_leak_check` (function, line 3499) `__lsan_do_leak_check();`
  - `watchdog_free_device` (function, line 3521) `watchdog_free_device();`
  - `freeze_or_exit_or_reboot` (function, line 3530) `freeze_or_exit_or_reboot();`
  - `DEFINE_SETTER` (macro, line 581) `#define DEFINE_SETTER(name, func, descr)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/confidential-virt.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/getopt-defs.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/io-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/core/apparmor-setup.h`, `src/core/clock-warp.h`, `src/core/crash-handler.h`, `src/core/dbus-manager.h`, `src/core/dbus.h`, `src/core/efi-random.h`, `src/core/emergency-action.h`, `src/core/ima-setup.h`, `src/core/import-creds.h`, `src/core/ipe-setup.h`, `src/core/kmod-setup.h`, `src/core/load-fragment.h`, `src/core/main.h`, `src/core/manager-dump.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/selinux-setup.h`, `src/core/smack-setup.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/sys/prctl.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/cgroup-setup.h`, `src/shared/clock-util.h`, `src/shared/conf-parser.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/cpu-set-util.h`, `src/shared/dev-setup.h`, `src/shared/fdset.h`, `src/shared/hostname-setup.h`, `src/shared/killall.h`, `src/shared/label-util.h`, `src/shared/libmount-util.h`, `src/shared/loopback-setup.h`, `src/shared/machine-id-setup.h`, `src/shared/mkdir-label.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/serialize.h`, `src/shared/switch-root.h`, `src/shared/watchdog.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`

## src/core/main.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_dump_core` (variable, line 6) `extern bool arg_dump_core;`
  - `arg_crash_chvt` (variable, line 8) `extern int arg_crash_chvt;`
  - `arg_crash_shell` (variable, line 9) `extern bool arg_crash_shell;`
  - `arg_crash_action` (variable, line 10) `extern CrashAction arg_crash_action;`
- Depends on: `src/core/core-forward.h`, `src/core/crash-handler.h`
- Imported by: `src/core/crash-handler.c`, `src/core/main.c`

## src/core/manager-dump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_dump_jobs` (function, line 17) `void manager_dump_jobs(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `HASHMAP_FOREACH` (function, line 23) `HASHMAP_FOREACH(j, m->jobs)`
  - `manager_get_dump_jobs_string` (function, line 32) `int manager_get_dump_jobs_string(Manager *m, char **patterns, const char *prefix, char **ret)`
  - `manager_dump_units` (function, line 48) `void manager_dump_units(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `HASHMAP_FOREACH_KEY` (function, line 55) `HASHMAP_FOREACH_KEY(u, t, m->units)`
  - `manager_dump_header` (function, line 66) `static void manager_dump_header(Manager *m, FILE *f, const char *prefix)`
  - `manager_dump` (function, line 90) `void manager_dump(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `manager_get_dump_string` (function, line 103) `int manager_get_dump_string(Manager *m, char **patterns, char **ret)`
  - `manager_test_summary` (function, line 119) `void manager_test_summary(Manager *m)`
  - `assert` (function, line 20) `assert(m);`
  - `job_dump` (function, line 28) `job_dump(j, f, prefix);`
  - `memstream_finalize` (function, line 45) `return memstream_finalize(&ms, ret, NULL);`
  - `unit_dump` (function, line 62) `unit_dump(u, f, prefix);`
  - `fprintf` (function, line 72) `fprintf(f, "%sManager: systemd " PROJECT_VERSION_FULL " (" GIT_VERSION ")\n", strempty(prefix));`
  - `printf` (function, line 122) `printf("-> By units:\n");`
- Depends on: `src/basic/hashmap.h`, `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/manager-dump.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/include/musl/stdio.h`, `src/systemd/sd-bus.h`

## src/core/manager-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_dump_jobs` (function, line 5) `void manager_dump_jobs(Manager *m, FILE *f, char **patterns, const char *prefix);`
  - `manager_get_dump_jobs_string` (function, line 7) `int manager_get_dump_jobs_string(Manager *m, char **patterns, const char *prefix, char **ret);`
  - `manager_dump_units` (function, line 8) `void manager_dump_units(Manager *m, FILE *f, char **patterns, const char *prefix);`
  - `manager_dump` (function, line 9) `void manager_dump(Manager *m, FILE *f, char **patterns, const char *prefix);`
  - `manager_get_dump_string` (function, line 10) `int manager_get_dump_string(Manager *m, char **patterns, char **ret);`
  - `manager_test_summary` (function, line 11) `void manager_test_summary(Manager *m);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/fuzz-unit-file.c`, `src/core/main.c`, `src/core/manager-dump.c`, `src/core/manager.c`, `src/test/test-engine.c`

## src/core/manager-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_open_serialization` (function, line 24) `int manager_open_serialization(Manager *m, FILE **ret_f)`
  - `manager_timestamp_shall_serialize` (function, line 30) `static bool manager_timestamp_shall_serialize(ManagerObjective o, ManagerTimestamp t)`
  - `manager_serialize_uid_refs_internal` (function, line 43) `static void manager_serialize_uid_refs_internal(
                FILE *f,
                Hashmap...`
  - `HASHMAP_FOREACH_KEY` (function, line 56) `HASHMAP_FOREACH_KEY(p, k, uid_refs)`
  - `manager_serialize_uid_refs` (function, line 70) `static void manager_serialize_uid_refs(Manager *m, FILE *f)`
  - `manager_serialize_gid_refs` (function, line 74) `static void manager_serialize_gid_refs(Manager *m, FILE *f)`
  - `manager_serialize` (function, line 78) `int manager_serialize(
                Manager *m,
                FILE *f,
                FDSet...`
  - `HASHMAP_FOREACH_KEY` (function, line 183) `HASHMAP_FOREACH_KEY(u, t, m->units)`
  - `manager_deserialize_one_unit` (function, line 199) `static int manager_deserialize_one_unit(Manager *m, const char *name, FILE *f, FDSet *fds)`
  - `manager_deserialize_units` (function, line 218) `static int manager_deserialize_units(Manager *m, FILE *f, FDSet *fds)`
  - `manager_deserialize_uid_refs_one_internal` (function, line 244) `static void manager_deserialize_uid_refs_one_internal(
                Hashmap** uid_refs,
      ...`
  - `manager_deserialize_uid_refs_one` (function, line 279) `static void manager_deserialize_uid_refs_one(Manager *m, const char *value)`
  - `manager_deserialize_gid_refs_one` (function, line 283) `static void manager_deserialize_gid_refs_one(Manager *m, const char *value)`
  - `manager_deserialize` (function, line 287) `int manager_deserialize(Manager *m, FILE *f, FDSet *fds)`
  - `FDSET_FOREACH` (function, line 299) `FDSET_FOREACH(fd, fds)`
  - `assert` (function, line 26) `assert(ret_f);`
  - `open_serialization_file` (function, line 27) `return open_serialization_file("systemd-state", ret_f);`
  - `_cleanup_` (function, line 92) `_cleanup_(manager_reloading_stopp) _unused_ Manager *reloading = manager_reloading_start(m);`
  - `bus_track_serialize` (function, line 161) `bus_track_serialize(m->subscribed, f, "subscribed");`
  - `log_debug` (function, line 258) `log_debug("Unable to parse UID/GID reference serialization: %s", value);`
  - `log_oom` (function, line 263) `log_oom();`
  - `log_debug_errno` (function, line 275) `log_debug_errno(r, "Failed to add UID/GID reference entry: %m");`
  - `manager_override_show_status` (function, line 383) `else manager_override_show_status(m, s, "deserialize");`
  - `manager_override_log_level` (function, line 392) `else manager_override_log_level(m, level);`
  - `manager_override_log_target` (function, line 401) `else manager_override_log_target(m, target);`
  - `manager_override_watchdog` (function, line 409) `else manager_override_watchdog(m, WATCHDOG_RUNTIME, t);`
  - `close_and_replace` (function, line 452) `close_and_replace(m->notify_fd, fd);`
  - `safe_close_pair` (function, line 463) `safe_close_pair(m->user_lookup_fds);`
  - `dynamic_user_deserialize_one` (function, line 479) `dynamic_user_deserialize_one(m, val, fds, NULL);`
  - `deserialize_ratelimit` (function, line 519) `deserialize_ratelimit(&m->dump_ratelimit, "dump-ratelimit", val);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/user-util.h`, `src/core/dbus.h`, `src/core/dynamic-user.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/core/varlink.h`, `src/shared/fdset.h`, `src/shared/serialize.h`, `src/shared/varlink-serialize.h`

## src/core/manager-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_serialization` (function, line 7) `int manager_open_serialization(Manager *m, FILE **ret_f);`
  - `manager_serialize` (function, line 9) `int manager_serialize(Manager *m, FILE *f, FDSet *fds, bool switching_root);`
  - `manager_deserialize` (function, line 10) `int manager_deserialize(Manager *m, FILE *f, FDSet *fds);`
  - `DESTROY_IPC_FLAG` (macro, line 5) `#define DESTROY_IPC_FLAG`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/fuzz-manager-serialize.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`

## src/core/manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_entry` (struct, line 710)
  - `buffer` (struct, line 4800)
  - `manager_watch_jobs_next_time` (function, line 132) `static usec_t manager_watch_jobs_next_time(Manager *m)`
  - `manager_is_confirm_spawn_disabled` (function, line 148) `static bool manager_is_confirm_spawn_disabled(Manager *m)`
  - `manager_watch_jobs_in_progress` (function, line 157) `static void manager_watch_jobs_in_progress(Manager *m)`
  - `manager_flip_auto_status` (function, line 185) `static void manager_flip_auto_status(Manager *m, bool enable, const char *reason)`
  - `manager_print_jobs_in_progress` (function, line 197) `static void manager_print_jobs_in_progress(Manager *m)`
  - `have_ask_password` (function, line 273) `static int have_ask_password(void)`
  - `FOREACH_DIRENT_ALL` (function, line 284) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `manager_dispatch_ask_password_fd` (function, line 295) `static int manager_dispatch_ask_password_fd(sd_event_source *source,
                            ...`
  - `manager_close_ask_password` (function, line 309) `static void manager_close_ask_password(Manager *m)`
  - `manager_check_ask_password` (function, line 316) `static int manager_check_ask_password(Manager *m)`
  - `manager_watch_idle_pipe` (function, line 363) `static int manager_watch_idle_pipe(Manager *m)`
  - `manager_close_idle_pipe` (function, line 383) `static void manager_close_idle_pipe(Manager *m)`
  - `manager_setup_time_change` (function, line 392) `static int manager_setup_time_change(Manager *m)`
  - `manager_read_timezone_stat` (function, line 416) `static int manager_read_timezone_stat(Manager *m)`
  - `manager_setup_timezone_change` (function, line 440) `static int manager_setup_timezone_change(Manager *m)`
  - `manager_enable_special_signals` (function, line 490) `static int manager_enable_special_signals(Manager *m)`
  - `manager_setup_signals` (function, line 516) `static int manager_setup_signals(Manager *m)`
  - `sanitize_environment` (function, line 611) `static char** sanitize_environment(char **l)`
  - `manager_default_environment` (function, line 657) `int manager_default_environment(Manager *m)`
  - `manager_setup_prefix` (function, line 708) `static int manager_setup_prefix(Manager *m)`
  - `manager_free_unit_name_maps` (function, line 745) `static void manager_free_unit_name_maps(Manager *m)`
  - `manager_setup_run_queue` (function, line 752) `static int manager_setup_run_queue(Manager *m)`
  - `manager_setup_sigchld_event_source` (function, line 775) `static int manager_setup_sigchld_event_source(Manager *m)`
  - `manager_setup_memory_pressure_event_source` (function, line 798) `int manager_setup_memory_pressure_event_source(Manager *m)`
  - `manager_find_credentials_dirs` (function, line 823) `static int manager_find_credentials_dirs(Manager *m)`
  - `manager_set_switching_root` (function, line 852) `void manager_set_switching_root(Manager *m, bool switching_root)`
  - `manager_get_progress` (function, line 858) `double manager_get_progress(Manager *m)`
  - `compare_job_priority` (function, line 867) `static int compare_job_priority(const void *a, const void *b)`
  - `manager_default_timeout` (function, line 873) `usec_t manager_default_timeout(RuntimeScope scope)`
  - `manager_new` (function, line 877) `int manager_new(RuntimeScope runtime_scope, ManagerTestRunFlags test_run_flags, Manager **ret)`
  - `manager_setup_notify` (function, line 1047) `static int manager_setup_notify(Manager *m)`
  - `manager_setup_user_lookup_fd` (function, line 1115) `static int manager_setup_user_lookup_fd(Manager *m)`
  - `unit` (function, line 1125) `* created by a unit (see RemoveIPC=) we need to know in PID 1 the used UID/GID of the executed pr...`
  - `manager_setup_handoff_timestamp_fd` (function, line 1172) `static int manager_setup_handoff_timestamp_fd(Manager *m)`
  - `manager_setup_pidref_transport_fd` (function, line 1219) `static int manager_setup_pidref_transport_fd(Manager *m)`
  - `manager_dispatch_cleanup_queue` (function, line 1268) `static unsigned manager_dispatch_cleanup_queue(Manager *m)`
  - `manager_dispatch_release_resources_queue` (function, line 1284) `static unsigned manager_dispatch_release_resources_queue(Manager *m)`
  - `unit_gc_mark_good` (function, line 1310) `static void unit_gc_mark_good(Unit *u, unsigned gc_marker)`
  - `unit_gc_sweep` (function, line 1321) `static void unit_gc_sweep(Unit *u, unsigned gc_marker)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1341) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_REFERENCED_BY)`
  - `LIST_FOREACH` (function, line 1351) `LIST_FOREACH(refs_by_target, ref, u->refs_by_target)`
  - `manager_dispatch_gc_unit_queue` (function, line 1381) `static unsigned manager_dispatch_gc_unit_queue(Manager *m)`
  - `manager_dispatch_gc_job_queue` (function, line 1417) `static unsigned manager_dispatch_gc_job_queue(Manager *m)`
  - `manager_ratelimit_requeue` (function, line 1439) `static int manager_ratelimit_requeue(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_ratelimit_check_and_queue` (function, line 1455) `static int manager_ratelimit_check_and_queue(Unit *u)`
  - `manager_dispatch_stop_when_unneeded_queue` (function, line 1481) `static unsigned manager_dispatch_stop_when_unneeded_queue(Manager *m)`
  - `manager_dispatch_start_when_upheld_queue` (function, line 1521) `static unsigned manager_dispatch_start_when_upheld_queue(Manager *m)`
  - `manager_dispatch_stop_when_bound_queue` (function, line 1562) `static unsigned manager_dispatch_stop_when_bound_queue(Manager *m)`
  - `manager_dispatch_stop_notify_queue` (function, line 1603) `static unsigned manager_dispatch_stop_notify_queue(Manager *m)`
  - `LIST_FOREACH` (function, line 1616) `LIST_FOREACH(stop_notify_queue, u, m->stop_notify_queue)`
  - `manager_clear_jobs_and_units` (function, line 1629) `static void manager_clear_jobs_and_units(Manager *m)`
  - `manager_free` (function, line 1667) `Manager* manager_free(Manager *m)`
  - `FOREACH_ARRAY` (function, line 1744) `FOREACH_ARRAY(map, m->units_needing_mounts_for, _UNIT_MOUNT_DEPENDENCY_TYPE_MAX)`
  - `manager_enumerate_perpetual` (function, line 1773) `static void manager_enumerate_perpetual(Manager *m)`
  - `manager_enumerate` (function, line 1791) `static void manager_enumerate(Manager *m)`
  - `manager_coldplug` (function, line 1811) `static void manager_coldplug(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1822) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `manager_catchup` (function, line 1833) `static void manager_catchup(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1843) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `manager_distribute_fds` (function, line 1852) `static void manager_distribute_fds(Manager *m, FDSet *fds)`
  - `HASHMAP_FOREACH` (function, line 1857) `HASHMAP_FOREACH(u, m->units)`
  - `manager_dbus_is_running` (function, line 1869) `static bool manager_dbus_is_running(Manager *m, bool deserialized)`
  - `manager_setup_bus` (function, line 1904) `static void manager_setup_bus(Manager *m)`
  - `manager_preset_all` (function, line 1926) `static void manager_preset_all(Manager *m)`
  - `manager_ready` (function, line 1956) `static void manager_ready(Manager *m)`
  - `manager_reloading_start` (function, line 1977) `Manager* manager_reloading_start(Manager *m)`
  - `manager_reloading_stopp` (function, line 1983) `void manager_reloading_stopp(Manager **m)`
  - `manager_make_runtime_dir` (function, line 1990) `static int manager_make_runtime_dir(Manager *m)`
  - `manager_startup` (function, line 2006) `int manager_startup(Manager *m, FILE *serialization, FDSet *fds, const char *root)`
  - `manager_add_job_full` (function, line 2127) `int manager_add_job_full(
                Manager *m,
                JobType type,
             ...`
  - `manager_add_job` (function, line 2209) `int manager_add_job(
        Manager *m,
        JobType type,
        Unit *unit,
        JobMod...`
  - `manager_add_job_by_name` (function, line 2220) `int manager_add_job_by_name(Manager *m, JobType type, const char *name, JobMode mode, Set *affect...`
  - `manager_add_job_by_name_and_warn` (function, line 2237) `int manager_add_job_by_name_and_warn(Manager *m, JobType type, const char *name, JobMode mode, Se...`
  - `manager_propagate_reload` (function, line 2253) `int manager_propagate_reload(Manager *m, Unit *unit, JobMode mode, sd_bus_error *e)`
  - `manager_get_job` (function, line 2293) `Job *manager_get_job(Manager *m, uint32_t id)`
  - `manager_get_unit` (function, line 2299) `Unit *manager_get_unit(Manager *m, const char *name)`
  - `manager_dispatch_target_deps_queue` (function, line 2306) `static int manager_dispatch_target_deps_queue(Manager *m)`
  - `FOREACH_ARRAY` (function, line 2327) `FOREACH_ARRAY(i, targets, n_targets)`
  - `manager_dispatch_load_queue` (function, line 2337) `unsigned manager_dispatch_load_queue(Manager *m)`
  - `manager_unit_cache_should_retry_load` (function, line 2368) `bool manager_unit_cache_should_retry_load(Unit *u)`
  - `manager_load_unit_prepare` (function, line 2386) `int manager_load_unit_prepare(
                Manager *m,
                const char *name,
    ...`
  - `manager_load_unit` (function, line 2468) `int manager_load_unit(
                Manager *m,
                const char *name,
            ...`
  - `manager_load_startable_unit_or_warn` (function, line 2491) `int manager_load_startable_unit_or_warn(
                Manager *m,
                const char *...`
  - `manager_clear_jobs` (function, line 2517) `void manager_clear_jobs(Manager *m)`
  - `manager_unwatch_pidref` (function, line 2527) `void manager_unwatch_pidref(Manager *m, const PidRef *pid)`
  - `manager_dispatch_run_queue` (function, line 2541) `static int manager_dispatch_run_queue(sd_event_source *source, void *userdata)`
  - `manager_trigger_run_queue` (function, line 2563) `void manager_trigger_run_queue(Manager *m)`
  - `manager_dispatch_dbus_queue` (function, line 2575) `static unsigned manager_dispatch_dbus_queue(Manager *m)`
  - `manager_process_barrier_fd` (function, line 2650) `static bool manager_process_barrier_fd(char * const *tags, FDSet *fds)`
  - `manager_invoke_notify_message` (function, line 2666) `static void manager_invoke_notify_message(
                Manager *m,
                Unit *u,
 ...`
  - `manager_get_units_for_pidref` (function, line 2697) `static int manager_get_units_for_pidref(Manager *m, const PidRef *pidref, Unit ***ret_units)`
  - `manager_dispatch_notify_fd` (function, line 2750) `static int manager_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `manager_invoke_sigchld_event` (function, line 2806) `static void manager_invoke_sigchld_event(
                Manager *m,
                Unit *u,
  ...`
  - `manager_dispatch_sigchld` (function, line 2827) `static int manager_dispatch_sigchld(sd_event_source *source, void *userdata)`
  - `manager_start_special` (function, line 2908) `static void manager_start_special(Manager *m, const char *name, JobMode mode)`
  - `manager_handle_ctrl_alt_del` (function, line 2923) `static void manager_handle_ctrl_alt_del(Manager *m)`
  - `manager_dispatch_signal_fd` (function, line 2941) `static int manager_dispatch_signal_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `manager_dispatch_time_change_fd` (function, line 3188) `static int manager_dispatch_time_change_fd(sd_event_source *source, int fd, uint32_t revents, voi...`
  - `manager_dispatch_timezone_change` (function, line 3206) `static int manager_dispatch_timezone_change(
                sd_event_source *source,
           ...`
  - `manager_dispatch_idle_pipe_fd` (function, line 3236) `static int manager_dispatch_idle_pipe_fd(sd_event_source *source, int fd, uint32_t revents, void ...`
  - `manager_dispatch_jobs_in_progress` (function, line 3255) `static int manager_dispatch_jobs_in_progress(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_loop` (function, line 3270) `int manager_loop(Manager *m)`
  - `manager_load_unit_from_dbus_path` (function, line 3336) `int manager_load_unit_from_dbus_path(Manager *m, const char *s, sd_bus_error *e, Unit **_u)`
  - `manager_get_job_from_dbus_path` (function, line 3382) `int manager_get_job_from_dbus_path(Manager *m, const char *s, Job **_j)`
  - `manager_send_unit_audit` (function, line 3409) `void manager_send_unit_audit(Manager *m, Unit *u, int type, bool success)`
  - `manager_send_unit_plymouth` (function, line 3448) `void manager_send_unit_plymouth(Manager *m, Unit *u)`
  - `manager_send_unit_supervisor` (function, line 3479) `void manager_send_unit_supervisor(Manager *m, Unit *u, bool active)`
  - `manager_get_watchdog` (function, line 3500) `usec_t manager_get_watchdog(Manager *m, WatchdogType t)`
  - `manager_set_watchdog` (function, line 3512) `void manager_set_watchdog(Manager *m, WatchdogType t, usec_t timeout)`
  - `manager_override_watchdog` (function, line 3529) `void manager_override_watchdog(Manager *m, WatchdogType t, usec_t timeout)`
  - `manager_set_watchdog_pretimeout_governor` (function, line 3546) `int manager_set_watchdog_pretimeout_governor(Manager *m, const char *governor)`
  - `manager_override_watchdog_pretimeout_governor` (function, line 3569) `int manager_override_watchdog_pretimeout_governor(Manager *m, const char *governor)`
  - `manager_reload` (function, line 3592) `int manager_reload(Manager *m)`
  - `manager_reset_failed` (function, line 3681) `void manager_reset_failed(Manager *m)`
  - `manager_unit_inactive_or_pending` (function, line 3692) `bool manager_unit_inactive_or_pending(Manager *m, const char *name)`
  - `log_taint_string` (function, line 3706) `static void log_taint_string(Manager *m)`
  - `manager_notify_finished` (function, line 3724) `static void manager_notify_finished(Manager *m)`
  - `manager_send_ready_on_basic_target` (function, line 3815) `static void manager_send_ready_on_basic_target(Manager *m)`
  - `manager_send_ready_on_idle` (function, line 3834) `static void manager_send_ready_on_idle(Manager *m)`
  - `manager_check_basic_target` (function, line 3856) `static void manager_check_basic_target(Manager *m)`
  - `manager_check_finished` (function, line 3876) `void manager_check_finished(Manager *m)`
  - `manager_send_reloading` (function, line 3927) `void manager_send_reloading(Manager *m)`
  - `generator_path_any` (function, line 3937) `static bool generator_path_any(char * const *paths)`
  - `STRV_FOREACH` (function, line 3941) `STRV_FOREACH(i, paths)`
  - `manager_run_environment_generators` (function, line 3951) `static int manager_run_environment_generators(Manager *m)`
  - `build_generator_environment` (function, line 3987) `static int build_generator_environment(Manager *m, char ***ret)`
  - `manager_execute_generators` (function, line 4062) `static int manager_execute_generators(Manager *m, char * const *paths, bool remount_ro)`
  - `manager_run_generators` (function, line 4103) `static int manager_run_generators(Manager *m)`
  - `manager_transient_environment_add` (function, line 4171) `int manager_transient_environment_add(Manager *m, char **plus)`
  - `manager_client_environment_modify` (function, line 4188) `int manager_client_environment_modify(
                Manager *m,
                char **minus,
...`
  - `manager_get_effective_environment` (function, line 4232) `int manager_get_effective_environment(Manager *m, char ***ret)`
  - `manager_set_unit_defaults` (function, line 4246) `int manager_set_unit_defaults(Manager *m, const UnitDefaults *defaults)`
  - `manager_recheck_dbus` (function, line 4310) `void manager_recheck_dbus(Manager *m)`
  - `manager_journal_is_running` (function, line 4334) `static bool manager_journal_is_running(Manager *m)`
  - `disable_printk_ratelimit` (function, line 4363) `void disable_printk_ratelimit(void)`
  - `manager_recheck_journal` (function, line 4376) `void manager_recheck_journal(Manager *m)`
  - `manager_get_show_status` (function, line 4395) `static ShowStatus manager_get_show_status(Manager *m)`
  - `manager_get_show_status_on` (function, line 4407) `bool manager_get_show_status_on(Manager *m)`
  - `set_show_status_marker` (function, line 4413) `static void set_show_status_marker(bool b)`
  - `manager_set_show_status` (function, line 4420) `void manager_set_show_status(Manager *m, ShowStatus mode, const char *reason)`
  - `manager_override_show_status` (function, line 4446) `void manager_override_show_status(Manager *m, ShowStatus mode, const char *reason)`
  - `manager_get_confirm_spawn` (function, line 4469) `const char* manager_get_confirm_spawn(Manager *m)`
  - `manager_set_first_boot` (function, line 4514) `void manager_set_first_boot(Manager *m, bool b)`
  - `manager_disable_confirm_spawn` (function, line 4530) `void manager_disable_confirm_spawn(void)`
  - `manager_should_show_status` (function, line 4534) `static bool manager_should_show_status(Manager *m, StatusType type)`
  - `manager_status_printf` (function, line 4556) `void manager_status_printf(Manager *m, StatusType type, const char *status, const char *format, ...)`
  - `manager_get_units_needing_mounts_for` (function, line 4574) `Set* manager_get_units_needing_mounts_for(Manager *m, const char *path, UnitMountDependencyType t)`
  - `manager_update_failed_units` (function, line 4585) `int manager_update_failed_units(Manager *m, Unit *u, bool failed)`
  - `manager_state` (function, line 4607) `ManagerState manager_state(Manager *m)`
  - `manager_unref_uid_internal` (function, line 4645) `static void manager_unref_uid_internal(
                Hashmap *uid_refs,
                uid_t ...`
  - `manager_unref_uid` (function, line 4692) `void manager_unref_uid(Manager *m, uid_t uid, bool destroy_now)`
  - `manager_unref_gid` (function, line 4696) `void manager_unref_gid(Manager *m, gid_t gid, bool destroy_now)`
  - `manager_ref_uid_internal` (function, line 4700) `static int manager_ref_uid_internal(
                Hashmap **uid_refs,
                uid_t ui...`
  - `manager_ref_uid` (function, line 4738) `int manager_ref_uid(Manager *m, uid_t uid, bool clean_ipc)`
  - `manager_ref_gid` (function, line 4742) `int manager_ref_gid(Manager *m, gid_t gid, bool clean_ipc)`
  - `manager_vacuum_uid_refs_internal` (function, line 4746) `static void manager_vacuum_uid_refs_internal(
                Hashmap *uid_refs,
                ...`
  - `HASHMAP_FOREACH_KEY` (function, line 4754) `HASHMAP_FOREACH_KEY(p, k, uid_refs)`
  - `manager_vacuum_uid_refs` (function, line 4776) `static void manager_vacuum_uid_refs(Manager *m)`
  - `manager_vacuum_gid_refs` (function, line 4780) `static void manager_vacuum_gid_refs(Manager *m)`
  - `manager_vacuum` (function, line 4784) `static void manager_vacuum(Manager *m)`
  - `manager_dispatch_user_lookup_fd` (function, line 4798) `static int manager_dispatch_user_lookup_fd(sd_event_source *source, int fd, uint32_t revents, voi...`
  - `manager_dispatch_handoff_timestamp_fd` (function, line 4859) `static int manager_dispatch_handoff_timestamp_fd(sd_event_source *source, int fd, uint32_t revent...`
  - `FOREACH_ARRAY` (function, line 4918) `FOREACH_ARRAY(u, units, n_units)`
  - `manager_dispatch_pidref_transport_fd` (function, line 4928) `static int manager_dispatch_pidref_transport_fd(sd_event_source *source, int fd, uint32_t revents...`
  - `CMSG_FOREACH` (function, line 4974) `CMSG_FOREACH(cmsg, &msghdr)`
  - `manager_ref_console` (function, line 5064) `void manager_ref_console(Manager *m)`
  - `manager_unref_console` (function, line 5070) `void manager_unref_console(Manager *m)`
  - `manager_override_log_level` (function, line 5079) `void manager_override_log_level(Manager *m, int level)`
  - `manager_restore_original_log_level` (function, line 5094) `void manager_restore_original_log_level(Manager *m)`
  - `manager_override_log_target` (function, line 5108) `void manager_override_log_target(Manager *m, LogTarget target)`
  - `manager_restore_original_log_target` (function, line 5120) `void manager_restore_original_log_target(Manager *m)`
  - `manager_timestamp_initrd_mangle` (function, line 5132) `ManagerTimestamp manager_timestamp_initrd_mangle(ManagerTimestamp s)`
  - `manager_allocate_idle_pipe` (function, line 5140) `int manager_allocate_idle_pipe(Manager *m)`
  - `unit_defaults_init` (function, line 5169) `void unit_defaults_init(UnitDefaults *defaults, RuntimeScope scope)`
  - `unit_defaults_done` (function, line 5201) `void unit_defaults_done(UnitDefaults *defaults)`
  - `manager_get_executor_log_target` (function, line 5208) `LogTarget manager_get_executor_log_target(Manager *m)`
  - `manager_log_caller` (function, line 5218) `void manager_log_caller(Manager *manager, PidRef *caller, const char *method)`
  - `usec_add` (function, line 145) `return usec_add(now(CLOCK_MONOTONIC), timeout);`
  - `assert` (function, line 150) `assert(m);`
  - `draw_cylon` (function, line 224) `draw_cylon(cylon, sizeof(cylon), 6, cylon_pos);`
  - `unit_status_string` (function, line 238) `* second argument to unit_status_string(). */ const char *ident = unit_status_string(j->unit, NULL);`
  - `TAKE_FD` (function, line 351) `TAKE_FD(inotify_fd);`
  - `safe_close_pair` (function, line 388) `safe_close_pair(m->idle_pipe);`
  - `log_debug` (function, line 411) `log_debug("Set up TFD_TIMER_CANCEL_ON_SET timerfd.");`
  - `log_debug_errno` (function, line 425) `log_debug_errno(errno, "Failed to stat /etc/localtime, ignoring: %m");`
  - `sd_event_source_unref` (function, line 484) `sd_event_source_unref(m->timezone_change_event_source);`
  - `EINVAL` (function, line 500) `* EINVAL (newer), so ignore that. */ if (reboot(RB_DISABLE_CAD) < 0 && !IN_SET(errno, EPERM, EINVAL)) log_warning_errno(errno, "Failed to enable ctrl-alt-del handling, ignoring: %m");`
  - `assert_se` (function, line 526) `assert_se(sigaction(SIGCHLD, &sa, NULL) == 0);`
  - `not` (function, line 531) `* but musl does not (SIGRTMAX is SIGRTMIN+29). */ assert_se(sigemptyset(&mask) == 0);`
  - `sigset_add_many` (function, line 534) `sigset_add_many(&mask, SIGCHLD, /* Child died */ SIGTERM, /* Reexecute daemon */ SIGHUP, /* Reload configuration */ SIGUSR1, /* systemd: reconnect to D-Bus */ SIGUSR2, /* systemd: dump status */ SIGIN`
  - `strv_env_unset_many` (function, line 615) `strv_env_unset_many( l, "CACHE_DIRECTORY", "CONFIGURATION_DIRECTORY", "CREDENTIALS_DIRECTORY", "EXIT_CODE", "EXIT_STATUS", "INVOCATION_ID", "JOURNAL_STREAM", "LISTEN_FDNAMES", "LISTEN_FDS", "LISTEN_PI`
  - `strv_sort` (function, line 655) `return strv_sort(l);`
  - `unit_compare_priority` (function, line 870) `return unit_compare_priority(x->unit, y->unit);`
  - `unit_free` (function, line 1277) `unit_free(u);`
  - `unit_release_resources` (function, line 1296) `unit_release_resources(u);`
  - `unit_add_to_gc_queue` (function, line 1368) `unit_add_to_gc_queue(u);`
  - `unit_add_to_cleanup_queue` (function, line 1375) `unit_add_to_cleanup_queue(u);`
  - `LIST_REMOVE` (function, line 1400) `LIST_REMOVE(gc_queue, m->gc_unit_queue, u);`
  - `log_unit_debug` (function, line 1432) `log_unit_debug(j->unit, "Collecting job.");`
  - `unit_submit_to_stop_when_unneeded_queue` (function, line 1449) `unit_submit_to_stop_when_unneeded_queue(u);`
  - `unit_submit_to_start_when_upheld_queue` (function, line 1450) `unit_submit_to_start_when_upheld_queue(u);`
  - `unit_submit_to_stop_when_bound_queue` (function, line 1451) `unit_submit_to_stop_when_bound_queue(u);`
  - `ratelimit_end` (function, line 1472) `ratelimit_end(&u->auto_start_stop_ratelimit), 0, manager_ratelimit_requeue, u);`
  - `log_unit_warning` (function, line 1507) `log_unit_warning(u, "Unit not needed anymore, but not stopping since we tried this too often recently.%s", r == 0 ? " Will retry later." : "");`
  - `manager_shutdown_cgroup` (function, line 1679) `manager_shutdown_cgroup(m, /* delete= */ IN_SET(m->objective, MANAGER_EXIT, MANAGER_REBOOT, MANAGER_POWEROFF, MANAGER_HALT, MANAGER_KEXEC));`
  - `lookup_paths_flush_generator` (function, line 1680) `lookup_paths_flush_generator(&m->lookup_paths);`
  - `bus_done` (function, line 1682) `bus_done(m);`
  - `manager_varlink_done` (function, line 1684) `manager_varlink_done(m);`
  - `exec_shared_runtime_vacuum` (function, line 1685) `exec_shared_runtime_vacuum(m);`
  - `hashmap_free` (function, line 1687) `hashmap_free(m->exec_shared_runtime_by_id);`
  - `dynamic_user_vacuum` (function, line 1688) `dynamic_user_vacuum(m, false);`
  - `prioq_free` (function, line 1698) `prioq_free(m->run_queue);`
  - `set_free` (function, line 1700) `set_free(m->startup_units);`
  - `safe_close` (function, line 1715) `safe_close(m->signal_fd);`
  - `sd_event_unref` (function, line 1725) `sd_event_unref(m->event);`
  - `free` (function, line 1727) `free(m->notify_socket);`
  - `lookup_paths_done` (function, line 1729) `lookup_paths_done(&m->lookup_paths);`
  - `strv_free` (function, line 1731) `strv_free(m->transient_environment);`
  - `sd_bus_track_unref` (function, line 1739) `sd_bus_track_unref(m->subscribed);`
  - `sd_netlink_unref` (function, line 1761) `sd_netlink_unref(m->nfnl);`
  - `bpf_restrict_fs_destroy` (function, line 1765) `bpf_restrict_fs_destroy(m->restrict_fs);`
  - `mfree` (function, line 1770) `return mfree(m);`
  - `unit_catchup` (function, line 1848) `unit_catchup(u);`
  - `UNIT_VTABLE` (function, line 1865) `UNIT_VTABLE(u)->distribute_fds(u, fds);`
  - `CLEANUP_ARRAY` (function, line 1946) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `log_info` (function, line 1948) `log_info("Applying preset policy.");`
  - `dual_timestamp_now` (function, line 1980) `dual_timestamp_now(m->timestamps + MANAGER_TIMESTAMP_UNITS_LOAD);`
  - `MANAGER_IS_TEST_RUN` (function, line 2019) `MANAGER_IS_TEST_RUN(m) ? LOOKUP_PATHS_TEMPORARY_GENERATED : 0, root);`
  - `lookup_paths_log` (function, line 2033) `lookup_paths_log(&m->lookup_paths);`
  - `log_warning` (function, line 2066) `else log_warning("Got unexpected previous objective '%s', ignoring.", manager_objective_to_string(m->previous_objective));`
  - `LOG_CONTEXT_PUSHF` (function, line 2162) `LOG_CONTEXT_PUSHF("TRANSACTION_ID=%" PRIu64, tr->id);`
  - `transaction_add_propagate_reload_jobs` (function, line 2275) `transaction_add_propagate_reload_jobs( tr, unit, tr->anchor_job, mode == JOB_IGNORE_DEPENDENCIES ? TRANSACTION_IGNORE_ORDER : 0);`
  - `hashmap_get` (function, line 2296) `return hashmap_get(m->jobs, UINT32_TO_PTR(id));`
  - `unit_load` (function, line 2355) `unit_load(u);`
  - `sd_bus_error_setf` (function, line 2422) `return sd_bus_error_setf(e, SD_BUS_ERROR_INVALID_ARGS, "Unit name %s is not valid.", name);`
  - `unit_add_to_load_queue` (function, line 2458) `unit_add_to_load_queue(unit);`
  - `unit_add_to_dbus_queue` (function, line 2460) `unit_add_to_dbus_queue(unit);`
  - `TAKE_PTR` (function, line 2464) `TAKE_PTR(cleanup_unit);`
  - `unit_unwatch_pidref` (function, line 2537) `unit_unwatch_pidref(u, pid);`
  - `prioq_isempty` (function, line 2571) `prioq_isempty(m->run_queue) ? SD_EVENT_OFF : SD_EVENT_ONESHOT);`
  - `bus_unit_send_change_signal` (function, line 2614) `bus_unit_send_change_signal(u);`
  - `bus_job_send_change_signal` (function, line 2624) `bus_job_send_change_signal(j);`
  - `bus_manager_send_reloading` (function, line 2634) `bus_manager_send_reloading(m, false);`
  - `bus_send_pending_reload_message` (function, line 2639) `bus_send_pending_reload_message(m);`
  - `manager_varlink_send_pending_reload_message` (function, line 2644) `manager_varlink_send_pending_reload_message(m);`
  - `log_warning_errno` (function, line 2790) `log_warning_errno(n_array, "Failed to determine units for PID " PID_FMT ", ignoring: %m", pidref.pid);`
  - `wanted` (function, line 2865) `* pidfd here any more even if we wanted (since the process just exited). */ PidRef pidref = PIDREF_MAKE_FROM_PID(si.si_pid);`
  - `log_error_errno` (function, line 2893) `log_error_errno(errno, "Failed to dequeue child, ignoring: %m");`
  - `emergency_action` (function, line 2932) `else emergency_action( m, m->cad_burst_action, EMERGENCY_ACTION_WARN, /* reboot_arg= */ NULL, /* exit_status= */ -1, "Ctrl-Alt-Del was pressed more than 7 times within 2s");`
  - `log_received_signal` (function, line 2968) `log_received_signal(sfsi.ssi_signo == SIGCHLD || (sfsi.ssi_signo == SIGTERM && MANAGER_IS_USER(m)) ? LOG_DEBUG : LOG_INFO, &sfsi);`
  - `log_dump` (function, line 3033) `log_dump(LOG_INFO, dump);`
  - `log_struct` (function, line 3192) `log_struct(LOG_DEBUG, LOG_MESSAGE_ID(SD_MESSAGE_TIME_CHANGE_STR), LOG_MESSAGE("Time has been changed"));`
  - `tzset` (function, line 3226) `tzset();`
  - `sd_event_source_set_enabled` (function, line 3267) `return sd_event_source_set_enabled(source, SD_EVENT_ONESHOT);`
  - `sleep` (function, line 3290) `sleep(1);`
  - `close_core_audit_fd` (function, line 3442) `close_core_audit_fd();`
  - `free_and_replace` (function, line 3566) `return free_and_replace(m->watchdog_pretimeout_governor, p);`
  - `unit_inactive_or_pending` (function, line 3703) `return unit_inactive_or_pending(u);`
  - `bus_manager_send_finished` (function, line 3807) `bus_manager_send_finished(m, firmware_usec, loader_usec, kernel_usec, initrd_usec, userspace_usec, total_usec);`
  - `manager_invalidate_startup_units` (function, line 3924) `manager_invalidate_startup_units(m);`
  - `WITH_UMASK` (function, line 3974) `WITH_UMASK(0022) r = execute_directories( "environment-generators", (const char* const*) paths, DEFAULT_TIMEOUT_USEC, gather_environment, args, /* argv[]= */ NULL, m->transient_environment, EXEC_DIR_P`
  - `determine` (function, line 3999) `* determine (but a bit harder for generator scripts to determine), as environment variables. */ nl = strv_copy(m->transient_environment);`
  - `results` (function, line 4013) `* same results (hopefully). */ r = strv_env_assign(&nl, "SYSTEMD_IN_INITRD", one_zero(in_initrd()));`
  - `VIRTUALIZATION_IS_CONTAINER` (function, line 4038) `VIRTUALIZATION_IS_CONTAINER(v) ? "container:" : ":", virtualization_to_string(v));`
  - `STRV_MAKE` (function, line 4080) `STRV_MAKE("/sys", "/run", "/proc", "/dev/shm", "/tmp"));`
  - `BLOCK_WITH_UMASK` (function, line 4092) `BLOCK_WITH_UMASK(0022);`
  - `execute_directories` (function, line 4094) `return execute_directories( "generators", (const char* const*) paths, DEFAULT_TIMEOUT_USEC, /* callbacks= */ NULL, /* callback_args= */ NULL, (char**) argv, ge, EXEC_DIR_PARALLEL | EXEC_DIR_IGNORE_ERR`
  - `_exit` (function, line 4144) `_exit(r >= 0 ? EXIT_SUCCESS : EXIT_FAILURE);`
  - `lookup_paths_trim_generator` (function, line 4166) `finish: lookup_paths_trim_generator(&m->lookup_paths);`
  - `strv_free_and_replace` (function, line 4185) `return strv_free_and_replace(m->transient_environment, a);`
  - `rlimit_free_all` (function, line 4305) `rlimit_free_all(m->defaults.rlimit);`
  - `memcpy` (function, line 4306) `memcpy(m->defaults.rlimit, rlimit, sizeof(struct rlimit*) * _RLIMIT_MAX);`
  - `bus_done_api` (function, line 4328) `bus_done_api(m);`
  - `log_set_prohibit_ipc` (function, line 4392) `log_set_prohibit_ipc(!manager_journal_is_running(m));`
  - `log_open` (function, line 4393) `log_open();`
  - `show_status_on` (function, line 4410) `return show_status_on(manager_get_show_status(m));`
  - `va_start` (function, line 4569) `va_start(ap, format);`
  - `status_vprintf` (function, line 4571) `status_vprintf(status, SHOW_STATUS_ELLIPSIZE|(type == STATUS_TYPE_EPHEMERAL ? SHOW_STATUS_EPHEMERAL : 0), format, ap);`
  - `va_end` (function, line 4572) `va_end(ap);`
  - `assert_cc` (function, line 4665) `assert_cc(sizeof(uid_t) == sizeof(gid_t));`
  - `hashmap_remove` (function, line 4679) `hashmap_remove(uid_refs, UID_TO_PTR(uid));`
  - `hashmap_replace` (function, line 4735) `return hashmap_replace(*uid_refs, UID_TO_PTR(uid), UINT32_TO_PTR(c));`
  - `unit_notify_user_lookup` (function, line 4855) `unit_notify_user_lookup(u, buffer.uid, buffer.gid);`
  - `cmsg_close_all` (function, line 4887) `cmsg_close_all(&msghdr);`
  - `kernel` (function, line 4953) `* * SO_PASSPIDFD may not be supported by the kernel (it is supported since v6.5) so we fall back to * using parent PID from ucreds and accept some raciness. */ n = recvmsg_safe(m->pidref_transport_fds`
  - `log_set_max_level` (function, line 5091) `log_set_max_level(level);`
  - `log_set_target` (function, line 5118) `log_set_target(target);`
  - `log_get_target` (function, line 5215) `return log_get_target();`
  - `log_notice` (function, line 5226) `log_notice("%s requested from unknown client PID...", method);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 5247) `DEFINE_STRING_TABLE_LOOKUP(manager_state, ManagerState);`
  - `MANAGER_SOCKET_RCVBUF_SIZE` (macro, line 101) `#define MANAGER_SOCKET_RCVBUF_SIZE`
  - `JOBS_IN_PROGRESS_WAIT_USEC` (macro, line 104) `#define JOBS_IN_PROGRESS_WAIT_USEC`
  - `JOBS_IN_PROGRESS_QUIET_WAIT_USEC` (macro, line 105) `#define JOBS_IN_PROGRESS_QUIET_WAIT_USEC`
  - `JOBS_IN_PROGRESS_PERIOD_USEC` (macro, line 106) `#define JOBS_IN_PROGRESS_PERIOD_USEC`
  - `JOBS_IN_PROGRESS_PERIOD_DIVISOR` (macro, line 107) `#define JOBS_IN_PROGRESS_PERIOD_DIVISOR`
  - `MANAGER_BUS_BUSY_THRESHOLD` (macro, line 111) `#define MANAGER_BUS_BUSY_THRESHOLD`
  - `MANAGER_BUS_MESSAGE_BUDGET` (macro, line 114) `#define MANAGER_BUS_MESSAGE_BUDGET`
  - `DEFAULT_TASKS_MAX` (macro, line 115) `#define DEFAULT_TASKS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/confidential-virt.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/psi-util.h`, `src/basic/ratelimit.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/sysctl-util.h`, `src/basic/syslog-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/core/all-units.h`, `src/core/audit-fd.h`, `src/core/bpf-restrict-fs.h`, `src/core/dbus-job.h`, `src/core/dbus-manager.h`, `src/core/dbus-unit.h`, `src/core/dbus.h`, `src/core/dynamic-user.h`, `src/core/execute.h`, `src/core/generator-setup.h`, `src/core/manager-dump.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/taint.h`, `src/core/transaction.h`, `src/core/varlink.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/wait.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/boot-timestamps.h`, `src/shared/clean-ipc.h`, `src/shared/common-signal.h`, `src/shared/creds-util.h`, `src/shared/daemon-util.h`, `src/shared/exec-util.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/install.h`, `src/shared/libaudit-util.h`, `src/shared/locale-setup.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/notify-recv.h`, `src/shared/plymouth-util.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/serialize.h`, `src/shared/watchdog.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-path.h`

## src/core/manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `libmnt_monitor` (struct, line 15)
  - `UnitDefaults` (struct, line 128)
  - `Manager` (struct, line 158)
  - `ManagerState` (enum, line 30)
  - `ManagerObjective` (enum, line 41)
  - `ManagerTimestamp` (enum, line 77)
  - `WatchdogType` (enum, line 106)
  - `ManagerTestRunFlags` (enum, line 114)
  - `std_error` (type_alias, line 128) `typedef struct UnitDefaults { ExecOutput std_output, std_error;`
  - `manager_default_timeout_abort_usec` (function, line 497) `static inline usec_t manager_default_timeout_abort_usec(Manager *m)`
  - `assert_cc` (function, line 25) `assert_cc((int) _MANAGER_SIGNAL_COMMAND_MAX <= (int) _COMMON_SIGNAL_COMMAND_PRIVATE_END);`
  - `LIST_HEAD` (function, line 170) `LIST_HEAD(Unit, units_by_type[_UNIT_TYPE_MAX]);`
  - `assert` (function, line 499) `assert(m);`
  - `manager_default_timeout` (function, line 516) `usec_t manager_default_timeout(RuntimeScope scope);`
  - `manager_new` (function, line 518) `int manager_new(RuntimeScope scope, ManagerTestRunFlags test_run_flags, Manager **ret);`
  - `manager_free` (function, line 520) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 522) `int manager_startup(Manager *m, FILE *serialization, FDSet *fds, const char *root);`
  - `manager_get_job` (function, line 524) `Job *manager_get_job(Manager *m, uint32_t id);`
  - `manager_get_unit` (function, line 526) `Unit *manager_get_unit(Manager *m, const char *name);`
  - `manager_get_job_from_dbus_path` (function, line 527) `int manager_get_job_from_dbus_path(Manager *m, const char *s, Job **_j);`
  - `manager_unit_cache_should_retry_load` (function, line 529) `bool manager_unit_cache_should_retry_load(Unit *u);`
  - `manager_load_unit_prepare` (function, line 531) `int manager_load_unit_prepare(Manager *m, const char *name, const char *path, sd_bus_error *e, Unit **ret);`
  - `manager_load_unit` (function, line 532) `int manager_load_unit(Manager *m, const char *name, const char *path, sd_bus_error *e, Unit **ret);`
  - `manager_load_startable_unit_or_warn` (function, line 533) `int manager_load_startable_unit_or_warn(Manager *m, const char *name, const char *path, Unit **ret);`
  - `manager_load_unit_from_dbus_path` (function, line 534) `int manager_load_unit_from_dbus_path(Manager *m, const char *s, sd_bus_error *e, Unit **_u);`
  - `manager_add_job_full` (function, line 535) `int manager_add_job_full( Manager *m, JobType type, Unit *unit, JobMode mode, TransactionAddFlags extra_flags, Set *affected_jobs, sd_bus_error *reterr_error, Job **ret);`
  - `manager_add_job` (function, line 545) `int manager_add_job( Manager *m, JobType type, Unit *unit, JobMode mode, sd_bus_error *reterr_error, Job **ret);`
  - `manager_add_job_by_name` (function, line 552) `int manager_add_job_by_name(Manager *m, JobType type, const char *name, JobMode mode, Set *affected_jobs, sd_bus_error *e, Job **ret);`
  - `manager_add_job_by_name_and_warn` (function, line 554) `int manager_add_job_by_name_and_warn(Manager *m, JobType type, const char *name, JobMode mode, Set *affected_jobs, Job **ret);`
  - `manager_propagate_reload` (function, line 555) `int manager_propagate_reload(Manager *m, Unit *unit, JobMode mode, sd_bus_error *e);`
  - `manager_clear_jobs` (function, line 556) `void manager_clear_jobs(Manager *m);`
  - `manager_unwatch_pidref` (function, line 558) `void manager_unwatch_pidref(Manager *m, const PidRef *pid);`
  - `manager_dispatch_load_queue` (function, line 560) `unsigned manager_dispatch_load_queue(Manager *m);`
  - `manager_setup_memory_pressure_event_source` (function, line 562) `int manager_setup_memory_pressure_event_source(Manager *m);`
  - `manager_default_environment` (function, line 564) `int manager_default_environment(Manager *m);`
  - `manager_transient_environment_add` (function, line 566) `int manager_transient_environment_add(Manager *m, char **plus);`
  - `manager_client_environment_modify` (function, line 567) `int manager_client_environment_modify(Manager *m, char **minus, char **plus);`
  - `manager_get_effective_environment` (function, line 568) `int manager_get_effective_environment(Manager *m, char ***ret);`
  - `manager_set_unit_defaults` (function, line 569) `int manager_set_unit_defaults(Manager *m, const UnitDefaults *defaults);`
  - `manager_trigger_run_queue` (function, line 571) `void manager_trigger_run_queue(Manager *m);`
  - `manager_loop` (function, line 573) `int manager_loop(Manager *m);`
  - `manager_reload` (function, line 575) `int manager_reload(Manager *m);`
  - `manager_reloading_start` (function, line 577) `Manager* manager_reloading_start(Manager *m);`
  - `manager_reloading_stopp` (function, line 578) `void manager_reloading_stopp(Manager **m);`
  - `manager_reset_failed` (function, line 579) `void manager_reset_failed(Manager *m);`
  - `manager_send_unit_audit` (function, line 581) `void manager_send_unit_audit(Manager *m, Unit *u, int type, bool success);`
  - `manager_send_unit_plymouth` (function, line 583) `void manager_send_unit_plymouth(Manager *m, Unit *u);`
  - `manager_send_unit_supervisor` (function, line 584) `void manager_send_unit_supervisor(Manager *m, Unit *u, bool active);`
  - `manager_unit_inactive_or_pending` (function, line 585) `bool manager_unit_inactive_or_pending(Manager *m, const char *name);`
  - `manager_check_finished` (function, line 587) `void manager_check_finished(Manager *m);`
  - `manager_send_reloading` (function, line 589) `void manager_send_reloading(Manager *m);`
  - `disable_printk_ratelimit` (function, line 590) `void disable_printk_ratelimit(void);`
  - `manager_recheck_dbus` (function, line 592) `void manager_recheck_dbus(Manager *m);`
  - `manager_recheck_journal` (function, line 593) `void manager_recheck_journal(Manager *m);`
  - `manager_get_show_status_on` (function, line 594) `bool manager_get_show_status_on(Manager *m);`
  - `manager_set_show_status` (function, line 596) `void manager_set_show_status(Manager *m, ShowStatus mode, const char *reason);`
  - `manager_override_show_status` (function, line 597) `void manager_override_show_status(Manager *m, ShowStatus mode, const char *reason);`
  - `manager_set_first_boot` (function, line 598) `void manager_set_first_boot(Manager *m, bool b);`
  - `manager_set_switching_root` (function, line 600) `void manager_set_switching_root(Manager *m, bool switching_root);`
  - `manager_get_progress` (function, line 601) `double manager_get_progress(Manager *m);`
  - `manager_status_printf` (function, line 603) `void manager_status_printf(Manager *m, StatusType type, const char *status, const char *format, ...) _printf_(4,5);`
  - `manager_get_units_needing_mounts_for` (function, line 605) `Set* manager_get_units_needing_mounts_for(Manager *m, const char *path, UnitMountDependencyType t);`
  - `manager_state` (function, line 607) `ManagerState manager_state(Manager *m);`
  - `manager_update_failed_units` (function, line 609) `int manager_update_failed_units(Manager *m, Unit *u, bool failed);`
  - `manager_unref_uid` (function, line 611) `void manager_unref_uid(Manager *m, uid_t uid, bool destroy_now);`
  - `manager_ref_uid` (function, line 613) `int manager_ref_uid(Manager *m, uid_t uid, bool clean_ipc);`
  - `manager_unref_gid` (function, line 614) `void manager_unref_gid(Manager *m, gid_t gid, bool destroy_now);`
  - `manager_ref_gid` (function, line 616) `int manager_ref_gid(Manager *m, gid_t gid, bool clean_ipc);`
  - `manager_ref_console` (function, line 617) `void manager_ref_console(Manager *m);`
  - `manager_unref_console` (function, line 619) `void manager_unref_console(Manager *m);`
  - `manager_override_log_level` (function, line 620) `void manager_override_log_level(Manager *m, int level);`
  - `manager_restore_original_log_level` (function, line 622) `void manager_restore_original_log_level(Manager *m);`
  - `manager_override_log_target` (function, line 623) `void manager_override_log_target(Manager *m, LogTarget target);`
  - `manager_restore_original_log_target` (function, line 625) `void manager_restore_original_log_target(Manager *m);`
  - `manager_get_confirm_spawn` (function, line 626) `const char* manager_get_confirm_spawn(Manager *m);`
  - `manager_disable_confirm_spawn` (function, line 628) `void manager_disable_confirm_spawn(void);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 629) `DECLARE_STRING_TABLE_LOOKUP(manager_state, ManagerState);`
  - `manager_timestamp_initrd_mangle` (function, line 635) `ManagerTimestamp manager_timestamp_initrd_mangle(ManagerTimestamp s);`
  - `manager_get_watchdog` (function, line 636) `usec_t manager_get_watchdog(Manager *m, WatchdogType t);`
  - `manager_set_watchdog` (function, line 638) `void manager_set_watchdog(Manager *m, WatchdogType t, usec_t timeout);`
  - `manager_override_watchdog` (function, line 639) `void manager_override_watchdog(Manager *m, WatchdogType t, usec_t timeout);`
  - `manager_set_watchdog_pretimeout_governor` (function, line 640) `int manager_set_watchdog_pretimeout_governor(Manager *m, const char *governor);`
  - `manager_override_watchdog_pretimeout_governor` (function, line 641) `int manager_override_watchdog_pretimeout_governor(Manager *m, const char *governor);`
  - `manager_get_executor_log_target` (function, line 642) `LogTarget manager_get_executor_log_target(Manager *m);`
  - `manager_log_caller` (function, line 644) `void manager_log_caller(Manager *manager, PidRef *caller, const char *method);`
  - `manager_allocate_idle_pipe` (function, line 646) `int manager_allocate_idle_pipe(Manager *m);`
  - `unit_defaults_init` (function, line 648) `void unit_defaults_init(UnitDefaults *defaults, RuntimeScope scope);`
  - `unit_defaults_done` (function, line 650) `void unit_defaults_done(UnitDefaults *defaults);`
  - `MANAGER_MAX_NAMES` (macro, line 18) `#define MANAGER_MAX_NAMES`
  - `MANAGER_IS_SYSTEM` (macro, line 502) `#define MANAGER_IS_SYSTEM(m)`
  - `MANAGER_IS_USER` (macro, line 504) `#define MANAGER_IS_USER(m)`
  - `MANAGER_IS_RELOADING` (macro, line 505) `#define MANAGER_IS_RELOADING(m)`
  - `MANAGER_IS_FINISHED` (macro, line 507) `#define MANAGER_IS_FINISHED(m)`
  - `MANAGER_IS_RUNNING` (macro, line 511) `#define MANAGER_IS_RUNNING(m)`
  - `MANAGER_IS_SWITCHING_ROOT` (macro, line 512) `#define MANAGER_IS_SWITCHING_ROOT(m)`
  - `MANAGER_IS_TEST_RUN` (macro, line 514) `#define MANAGER_IS_TEST_RUN(m)`
- Depends on: `src/basic/log.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/show-status.h`, `src/core/unit.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/common-signal.h`, `src/systemd/sd-event.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/core/automount.c`, `src/core/bpf-firewall.c`, `src/core/bpf-restrict-fs.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/dynamic-user.c`, `src/core/emergency-action.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/fuzz-manager-serialize.c`, `src/core/fuzz-unit-file.c`, `src/core/job.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit-printf.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/core/varlink-metrics.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-cgroup-mask.c`, `src/test/test-engine.c`, `src/test/test-execute.c`, `src/test/test-load-fragment.c`, `src/test/test-path.c`, `src/test/test-sched-prio.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-name.c`, `src/test/test-unit-serialize.c`, `src/test/test-watch-pid.c`

## src/core/mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MOUNT_STATE_WITH_PROCESS` (function, line 70) `static bool MOUNT_STATE_WITH_PROCESS(MountState state)`
  - `get_mount_parameters_fragment` (function, line 83) `static MountParameters* get_mount_parameters_fragment(Mount *m)`
  - `get_mount_parameters` (function, line 92) `static MountParameters* get_mount_parameters(Mount *m)`
  - `mount_is_network` (function, line 101) `static bool mount_is_network(const MountParameters *p)`
  - `mount_is_nofail` (function, line 113) `static bool mount_is_nofail(const Mount *m)`
  - `mount_is_loop` (function, line 122) `static bool mount_is_loop(const MountParameters *p)`
  - `mount_is_bind` (function, line 131) `static bool mount_is_bind(const MountParameters *p)`
  - `mount_is_bound_to_device` (function, line 136) `static int mount_is_bound_to_device(Mount *m)`
  - `mount_propagate_stop` (function, line 164) `static bool mount_propagate_stop(Mount *m)`
  - `mount_init` (function, line 181) `static void mount_init(Unit *u)`
  - `mount_arm_timer` (function, line 205) `static int mount_arm_timer(Mount *m, bool relative, usec_t usec)`
  - `mount_unwatch_control_pid` (function, line 211) `static void mount_unwatch_control_pid(Mount *m)`
  - `mount_parameters_done` (function, line 216) `static void mount_parameters_done(MountParameters *p)`
  - `mount_done` (function, line 224) `static void mount_done(Unit *u)`
  - `mount_add_mount_dependencies` (function, line 242) `static int mount_add_mount_dependencies(Mount *m)`
  - `SET_FOREACH` (function, line 279) `SET_FOREACH(other, s)`
  - `mount_add_device_dependencies` (function, line 312) `static int mount_add_device_dependencies(Mount *m)`
  - `mount_is_extrinsic` (function, line 387) `static bool mount_is_extrinsic(Unit *u)`
  - `mount_add_default_ordering_dependencies` (function, line 407) `static int mount_add_default_ordering_dependencies(Mount *m, MountParameters *p, UnitDependencyMa...`
  - `mount_add_default_network_dependencies` (function, line 466) `static int mount_add_default_network_dependencies(Mount *m, MountParameters *p, UnitDependencyMas...`
  - `mount_add_default_dependencies` (function, line 491) `static int mount_add_default_dependencies(Mount *m)`
  - `mount_verify` (function, line 525) `static int mount_verify(Mount *m)`
  - `mount_add_non_exec_dependencies` (function, line 558) `static int mount_add_non_exec_dependencies(Mount *m)`
  - `mount_add_extras` (function, line 589) `static int mount_add_extras(Mount *m)`
  - `mount_load_root_mount` (function, line 640) `static void mount_load_root_mount(Unit *u)`
  - `mount_load` (function, line 657) `static int mount_load(Unit *u)`
  - `mount_set_state` (function, line 685) `static void mount_set_state(Mount *m, MountState state)`
  - `mount_coldplug` (function, line 709) `static int mount_coldplug(Unit *u)`
  - `mount_catchup` (function, line 738) `static void mount_catchup(Unit *u)`
  - `mount_dump` (function, line 773) `static void mount_dump(Unit *u, FILE *f, const char *prefix)`
  - `mount_exec_flags` (function, line 839) `static ExecFlags mount_exec_flags(MountState state)`
  - `mount_spawn` (function, line 850) `static int mount_spawn(Mount *m, ExecCommand *c, ExecFlags flags, PidRef *ret_pid)`
  - `mount_enter_dead` (function, line 892) `static void mount_enter_dead(Mount *m, MountResult f, bool flush_result)`
  - `mount_enter_mounted` (function, line 914) `static void mount_enter_mounted(Mount *m, MountResult f)`
  - `mount_enter_dead_or_mounted` (function, line 931) `static void mount_enter_dead_or_mounted(Mount *m, MountResult f, bool flush_result)`
  - `state_to_kill_operation` (function, line 947) `static int state_to_kill_operation(MountState state)`
  - `mount_enter_signal` (function, line 965) `static void mount_enter_signal(Mount *m, MountState state, MountResult f)`
  - `mount_set_umount_command` (function, line 1002) `static int mount_set_umount_command(Mount *m, ExecCommand *c)`
  - `mount_enter_unmounting` (function, line 1027) `static void mount_enter_unmounting(Mount *m)`
  - `mount_apply_graceful_options` (function, line 1063) `static int mount_apply_graceful_options(Mount *m, const MountParameters *p, char **opts)`
  - `STRV_FOREACH` (function, line 1081) `STRV_FOREACH(o, graceful)`
  - `mount_set_mount_command` (function, line 1111) `static int mount_set_mount_command(Mount *m, ExecCommand *c, const MountParameters *p, bool remount)`
  - `mount_enter_mounting` (function, line 1162) `static void mount_enter_mounting(Mount *m)`
  - `STRV_FOREACH` (function, line 1222) `else
                        STRV_FOREACH(d, dirs)`
  - `mount_set_reload_result` (function, line 1274) `static void mount_set_reload_result(Mount *m, MountResult result)`
  - `mount_enter_remounting` (function, line 1284) `static void mount_enter_remounting(Mount *m)`
  - `mount_cycle_clear` (function, line 1322) `static void mount_cycle_clear(Mount *m)`
  - `mount_start` (function, line 1335) `static int mount_start(Unit *u)`
  - `mount_stop` (function, line 1351) `static int mount_stop(Unit *u)`
  - `mount_reload` (function, line 1395) `static int mount_reload(Unit *u)`
  - `mount_can_reload` (function, line 1405) `static bool mount_can_reload(Unit *u)`
  - `mount_serialize` (function, line 1411) `static int mount_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `mount_deserialize_item` (function, line 1429) `static int mount_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `mount_active_state` (function, line 1491) `static UnitActiveState mount_active_state(Unit *u)`
  - `mount_sub_state_to_string` (function, line 1497) `static const char *mount_sub_state_to_string(Unit *u)`
  - `mount_may_gc` (function, line 1503) `static bool mount_may_gc(Unit *u)`
  - `mount_sigchld_event` (function, line 1512) `static void mount_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `mount_dispatch_timer` (function, line 1646) `static int mount_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `update_parameters_proc_self_mountinfo` (function, line 1722) `static int update_parameters_proc_self_mountinfo(
                Mount *m,
                const...`
  - `mount_setup_new_unit` (function, line 1749) `static int mount_setup_new_unit(
                Manager *m,
                const char *name,
  ...`
  - `mount_setup_existing_unit` (function, line 1800) `static int mount_setup_existing_unit(
                Unit *u,
                const char *what,
...`
  - `mount_setup_unit` (function, line 1868) `static int mount_setup_unit(
                Manager *m,
                const char *what,
      ...`
  - `mount_load_proc_self_mountinfo` (function, line 1930) `static int mount_load_proc_self_mountinfo(Manager *m, bool set_flags)`
  - `mount_shutdown` (function, line 1973) `static void mount_shutdown(Manager *m)`
  - `mount_handoff_timestamp` (function, line 1984) `static void mount_handoff_timestamp(
                Unit *u,
                const struct ucred ...`
  - `mount_get_timeout` (function, line 2000) `static int mount_get_timeout(Unit *u, usec_t *timeout)`
  - `mount_enumerate_perpetual` (function, line 2018) `static void mount_enumerate_perpetual(Manager *m)`
  - `mount_is_mounted` (function, line 2045) `static bool mount_is_mounted(Mount *m)`
  - `mount_on_ratelimit_expire` (function, line 2050) `static int mount_on_ratelimit_expire(sd_event_source *s, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 2056) `HASHMAP_FOREACH(j, m->jobs)`
  - `mount_enumerate` (function, line 2070) `static void mount_enumerate(Manager *m)`
  - `drain_libmount` (function, line 2162) `static int drain_libmount(Manager *m)`
  - `mount_process_proc_self_mountinfo` (function, line 2193) `static int mount_process_proc_self_mountinfo(Manager *m)`
  - `LIST_FOREACH` (function, line 2216) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_MOUNT])`
  - `SET_FOREACH` (function, line 2297) `SET_FOREACH(what, gone)`
  - `mount_dispatch_io` (function, line 2312) `static int mount_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `mount_reset_failed` (function, line 2320) `static void mount_reset_failed(Unit *u)`
  - `mount_control_pid` (function, line 2333) `static PidRef* mount_control_pid(Unit *u)`
  - `mount_clean` (function, line 2337) `static int mount_clean(Unit *u, ExecCleanMask mask)`
  - `mount_can_clean` (function, line 2381) `static int mount_can_clean(Unit *u, ExecCleanMask *ret)`
  - `mount_test_startable` (function, line 2387) `static int mount_test_startable(Unit *u)`
  - `mount_supported` (function, line 2407) `static bool mount_supported(void)`
  - `mount_subsystem_ratelimited` (function, line 2411) `static int mount_subsystem_ratelimited(Manager *m)`
  - `mount_get_where_escaped` (function, line 2420) `char* mount_get_where_escaped(const Mount *m)`
  - `mount_get_what_escaped` (function, line 2429) `char* mount_get_what_escaped(const Mount *m)`
  - `mount_get_options_escaped` (function, line 2444) `char* mount_get_options_escaped(const Mount *m)`
  - `mount_get_fstype` (function, line 2459) `const char* mount_get_fstype(const Mount *m)`
  - `IN_SET` (function, line 72) `return IN_SET(state, MOUNT_MOUNTING, MOUNT_MOUNTING_DONE, MOUNT_REMOUNTING, MOUNT_REMOUNTING_SIGTERM, MOUNT_REMOUNTING_SIGKILL, MOUNT_UNMOUNTING, MOUNT_UNMOUNTING_SIGTERM, MOUNT_UNMOUNTING_SIGKILL, MO`
  - `assert` (function, line 85) `assert(m);`
  - `fstab_test_yes_no_option` (function, line 119) `return fstab_test_yes_no_option(m->parameters_fragment.options, "nofail\0" "fail\0");`
  - `fstab_is_bind` (function, line 134) `return fstab_is_bind(p->options, p->fstype);`
  - `parse_boolean` (function, line 161) `return parse_boolean(value);`
  - `unit_arm_timer` (function, line 208) `return unit_arm_timer(UNIT(m), &m->timer_event_source, relative, usec, mount_dispatch_timer);`
  - `unit_unwatch_pidref_done` (function, line 214) `unit_unwatch_pidref_done(UNIT(m), &m->control_pid);`
  - `exec_command_done_array` (function, line 234) `exec_command_done_array(m->exec_command, _MOUNT_EXEC_COMMAND_MAX);`
  - `UNIT` (function, line 290) `UNIT(m), /* add_reference= */ true, UNIT_DEPENDENCY_PATH);`
  - `unit_mount_dependency_type_to_dependency_type` (function, line 300) `unit_mount_dependency_type_to_dependency_type(t), UNIT(m), /* add_reference= */ true, UNIT_DEPENDENCY_PATH);`
  - `log_unit_trace` (function, line 320) `log_unit_trace(UNIT(m), "Processing implicit device dependencies");`
  - `unit_add_two_dependencies_by_name` (function, line 487) `return unit_add_two_dependencies_by_name(UNIT(m), UNIT_WANTS, UNIT_AFTER, SPECIAL_NETWORK_ONLINE_TARGET, /* add_reference= */ true, mask);`
  - `unit_remove_dependencies` (function, line 567) `unit_remove_dependencies(UNIT(m), UNIT_DEPENDENCY_MOUNTINFO | UNIT_DEPENDENCY_MOUNT_FILE);`
  - `path_simplify` (function, line 609) `path_simplify(m->where);`
  - `unit_notify` (function, line 706) `unit_notify(UNIT(m), state_translation_table[old_state], state_translation_table[state], m->reload_result == MOUNT_SUCCESS);`
  - `fprintf` (function, line 785) `fprintf(f, "%sMount State: %s\n" "%sResult: %s\n" "%sClean Result: %s\n" "%sWhere: %s\n" "%sWhat: %s\n" "%sFile System Type: %s\n" "%sOptions: %s\n" "%sFrom /proc/self/mountinfo: %s\n" "%sFrom fragmen`
  - `exec_context_dump` (function, line 824) `exec_context_dump(&m->exec_context, f, prefix);`
  - `kill_context_dump` (function, line 826) `kill_context_dump(&m->kill_context, f, prefix);`
  - `cgroup_context_dump` (function, line 827) `cgroup_context_dump(UNIT(m), f, prefix);`
  - `exec_command_dump` (function, line 835) `exec_command_dump(m->exec_command + c, f, prefix2);`
  - `_cleanup_` (function, line 852) `_cleanup_(exec_params_shallow_clear) ExecParameters exec_params = EXEC_PARAMETERS_INIT(flags);`
  - `unit_log_result` (function, line 898) `unit_log_result(UNIT(m), m->result == MOUNT_SUCCESS, mount_result_to_string(m->result));`
  - `unit_warn_leftover_processes` (function, line 900) `unit_warn_leftover_processes(UNIT(m), /* start= */ false);`
  - `unit_destroy_runtime_data` (function, line 905) `unit_destroy_runtime_data(UNIT(m), &m->exec_context, /* destroy_runtime_dir= */ true);`
  - `unit_unref_uid_gid` (function, line 907) `unit_unref_uid_gid(UNIT(m), true);`
  - `log_unit_warning_errno` (function, line 976) `log_unit_warning_errno(UNIT(m), r, "Failed to kill processes: %m");`
  - `log_unit_warning` (function, line 1078) `log_unit_warning(UNIT(m), "x-systemd.graceful-option= used but file system type not known, suppressing all graceful options.");`
  - `log_unit_debug` (function, line 1102) `log_unit_debug(UNIT(m), "x-systemd.graceful-option=%s specified and supported, appending to mount option string.", *o);`
  - `free_and_replace` (function, line 1108) `return free_and_replace(*opts, filtered);`
  - `log_unit_error_errno` (function, line 1179) `log_unit_error_errno(UNIT(m), fd, "Failed to resolve parent of mount point '%s': %m", m->where);`
  - `exec_command_reset_status_array` (function, line 1330) `exec_command_reset_status_array(m->exec_command, _MOUNT_EXEC_COMMAND_MAX);`
  - `assert_not_reached` (function, line 1390) `default: assert_not_reached();`
  - `mount_state_to_string` (function, line 1500) `return mount_state_to_string(m->state);`
  - `mount` (function, line 1526) `* the mount() or umount() syscalls, and thus we should see the changes to the proc file before we * process the waitid() for the /usr/bin/(u)mount processes. However, this is unfortunately racy: we * `
  - `pidref_done` (function, line 1537) `pidref_done(&m->control_pid);`
  - `exec_status_exit` (function, line 1558) `exec_status_exit(&m->control_command->exec_status, &m->exec_context, pid, code, status);`
  - `unit_log_process_exit` (function, line 1563) `unit_log_process_exit( u, "Mount process", mount_exec_command_to_string(m->control_command_id), f == MOUNT_SUCCESS, code, status);`
  - `log_unit_notice` (function, line 1615) `log_unit_notice(u, "Mount disappeared even though umount process failed, continuing.");`
  - `unit_add_to_dbus_queue` (function, line 1644) `unit_add_to_dbus_queue(u);`
  - `unit_add_to_load_queue` (function, line 1794) `unit_add_to_load_queue(u);`
  - `sym_mnt_unref_monitor` (function, line 1980) `sym_mnt_unref_monitor(m->mount_monitor);`
  - `exec_status_handoff` (function, line 1996) `exec_status_handoff(&m->control_command->exec_status, ucred, ts);`
  - `job_add_to_run_queue` (function, line 2059) `job_add_to_run_queue(j);`
  - `manager_trigger_run_queue` (function, line 2065) `manager_trigger_run_queue(m);`
  - `sym_mnt_init_debug` (function, line 2077) `sym_mnt_init_debug(0);`
  - `log_oom` (function, line 2087) `log_oom();`
  - `log_error_errno` (function, line 2093) `log_error_errno(r, "Failed to enable watching of kernel mount events: %m");`
  - `manager_dispatch_load_queue` (function, line 2212) `manager_dispatch_load_queue(m);`
  - `assert_se` (function, line 2232) `assert_se(update_parameters_proc_self_mountinfo(mount, NULL, NULL, NULL) >= 0);`
  - `result` (function, line 2238) `* Also explicitly override the result (see the comment in mount_sigchld_event()), * but more aggressively here since the state change is extrinsic. */ mount_cycle_clear(mount);`
  - `device_found_node` (function, line 2302) `device_found_node(m, what, DEVICE_NOT_FOUND, DEVICE_FOUND_MOUNT);`
  - `exec_context_get_clean_mask` (function, line 2384) `return exec_context_get_clean_mask(&m->exec_context, ret);`
  - `sd_event_source_is_ratelimited` (function, line 2417) `return sd_event_source_is_ratelimited(m->mount_event_source);`
  - `utf8_escape_invalid` (function, line 2426) `return utf8_escape_invalid(m->where);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 2477) `DEFINE_STRING_TABLE_LOOKUP(mount_exec_command, MountExecCommand);`
  - `RETRY_UMOUNT_MAX` (macro, line 44) `#define RETRY_UMOUNT_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/utf8.h`, `src/core/dbus-mount.h`, `src/core/dbus-unit.h`, `src/core/device.h`, `src/core/exec-credential.h`, `src/core/manager.h`, `src/core/mount.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/signal.h`, `src/include/override/sys/socket.h`, `src/shared/exit-status.h`, `src/shared/fstab-util.h`, `src/shared/libmount-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shared/serialize.h`, `src/systemd/sd-messages.h`

## src/core/mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MountParameters` (struct, line 32)
  - `Mount` (struct, line 45)
  - `MountExecCommand` (enum, line 11)
  - `MountResult` (enum, line 19)
  - `MountProcFlags` (enum, line 39)
  - `meta` (type_alias, line 44) `typedef struct Mount { Unit meta;`
  - `mount_fd_event` (function, line 94) `void mount_fd_event(Manager *m, int events);`
  - `mount_get_where_escaped` (function, line 96) `char* mount_get_where_escaped(const Mount *m);`
  - `mount_get_what_escaped` (function, line 98) `char* mount_get_what_escaped(const Mount *m);`
  - `mount_get_options_escaped` (function, line 99) `char* mount_get_options_escaped(const Mount *m);`
  - `mount_get_fstype` (function, line 100) `const char* mount_get_fstype(const Mount *m);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 101) `DECLARE_STRING_TABLE_LOOKUP(mount_exec_command, MountExecCommand);`
  - `DEFINE_CAST` (function, line 105) `DEFINE_CAST(MOUNT, Mount);`
  - `mount_vtable` (variable, line 92) `extern const UnitVTable mount_vtable;`
- Depends on: `src/basic/pidref.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/kill.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/automount.c`, `src/core/dbus-mount.c`, `src/core/mount.c`

## src/core/namespace.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountEntry` (struct, line 99)
  - `MountList` (struct, line 129)
  - `MountMode` (enum, line 60)
  - `MountEntryState` (enum, line 91)
  - `mount_entry_path` (function, line 314) `static const char* mount_entry_path(const MountEntry *p)`
  - `mount_entry_unprefixed_path` (function, line 323) `static const char* mount_entry_unprefixed_path(const MountEntry *p)`
  - `mount_entry_consume_prefix` (function, line 331) `static void mount_entry_consume_prefix(MountEntry *p, char *new_path)`
  - `mount_entry_read_only` (function, line 346) `static bool mount_entry_read_only(const MountEntry *p)`
  - `mount_entry_noexec` (function, line 352) `static bool mount_entry_noexec(const MountEntry *p)`
  - `mount_entry_exec` (function, line 358) `static bool mount_entry_exec(const MountEntry *p)`
  - `mount_entry_source` (function, line 364) `static const char* mount_entry_source(const MountEntry *p)`
  - `mount_entry_options` (function, line 370) `static const char* mount_entry_options(const MountEntry *p)`
  - `mount_entry_done` (function, line 376) `static void mount_entry_done(MountEntry *p)`
  - `mount_list_done` (function, line 387) `static void mount_list_done(MountList *ml)`
  - `mount_list_extend` (function, line 397) `static MountEntry* mount_list_extend(MountList *ml)`
  - `append_access_mounts` (function, line 406) `static int append_access_mounts(MountList *ml, char **strv, MountMode mode, bool forcibly_require...`
  - `STRV_FOREACH` (function, line 411) `STRV_FOREACH(i, strv)`
  - `append_empty_dir_mounts` (function, line 443) `static int append_empty_dir_mounts(MountList *ml, char **strv)`
  - `STRV_FOREACH` (function, line 449) `STRV_FOREACH(i, strv)`
  - `append_bind_mounts` (function, line 467) `static int append_bind_mounts(MountList *ml, const BindMount *binds, size_t n)`
  - `FOREACH_ARRAY` (function, line 471) `FOREACH_ARRAY(b, binds, n)`
  - `append_mount_images` (function, line 494) `static int append_mount_images(MountList *ml, const MountImage *mount_images, size_t n)`
  - `FOREACH_ARRAY` (function, line 500) `FOREACH_ARRAY(m, mount_images, n)`
  - `append_extensions` (function, line 524) `static int append_extensions(
                MountList *ml,
                const char *root,
  ...`
  - `append_tmpfs_mounts` (function, line 713) `static int append_tmpfs_mounts(MountList *ml, const TemporaryFileSystem *tmpfs, size_t n)`
  - `FOREACH_ARRAY` (function, line 717) `FOREACH_ARRAY(t, tmpfs, n)`
  - `append_private_tmp_one` (function, line 753) `static int append_private_tmp_one(
                MountList *ml,
                PrivateTmp mode...`
  - `append_private_tmp` (function, line 793) `static int append_private_tmp(MountList *ml, const NamespaceParameters *p)`
  - `append_static_mounts` (function, line 861) `static int append_static_mounts(MountList *ml, const MountEntry *mounts, size_t n, bool ignore_pr...`
  - `FOREACH_ARRAY` (function, line 867) `FOREACH_ARRAY(m, mounts, n)`
  - `append_protect_control_groups` (function, line 887) `static int append_protect_control_groups(MountList *ml, ProtectControlGroups protect_control_grou...`
  - `append_protect_home` (function, line 909) `static int append_protect_home(MountList *ml, ProtectHome protect_home, bool ignore_protect)`
  - `append_protect_system` (function, line 931) `static int append_protect_system(MountList *ml, ProtectSystem protect_system, bool ignore_protect)`
  - `append_private_bpf` (function, line 953) `static int append_private_bpf(
                MountList *ml,
                PrivateBPF private_...`
  - `mount_path_compare` (function, line 984) `static int mount_path_compare(const MountEntry *a, const MountEntry *b)`
  - `prefix_where_needed` (function, line 1010) `static int prefix_where_needed(MountList *ml, const char *root_directory)`
  - `FOREACH_ARRAY` (function, line 1015) `FOREACH_ARRAY(me, ml->mounts, ml->n_mounts)`
  - `verity_has_later_duplicates` (function, line 1031) `static bool verity_has_later_duplicates(MountList *ml, const MountEntry *needle)`
  - `drop_duplicates` (function, line 1058) `static void drop_duplicates(MountList *ml)`
  - `drop_inaccessible` (function, line 1095) `static void drop_inaccessible(MountList *ml)`
  - `drop_nop` (function, line 1123) `static void drop_nop(MountList *ml)`
  - `drop_outside_root` (function, line 1161) `static void drop_outside_root(MountList *ml, const char *root_directory)`
  - `clone_device_node` (function, line 1192) `static int clone_device_node(const char *node, const char *temporary_mount, bool *make_devnode)`
  - `bind_mount_device_dir` (function, line 1266) `static int bind_mount_device_dir(const char *temporary_mount, const char *dir)`
  - `settle_runtime_dir` (function, line 1279) `static char* settle_runtime_dir(RuntimeScope scope)`
  - `create_temporary_mount_point` (function, line 1291) `static int create_temporary_mount_point(RuntimeScope scope, char **ret)`
  - `mount_private_dev` (function, line 1311) `static int mount_private_dev(const MountEntry *m, const NamespaceParameters *p)`
  - `NULSTR_FOREACH` (function, line 1383) `NULSTR_FOREACH(d, devnodes)`
  - `mount_bind_dev` (function, line 1411) `static int mount_bind_dev(const MountEntry *m)`
  - `mount_bind_sysfs` (function, line 1434) `static int mount_bind_sysfs(const MountEntry *m)`
  - `mount_private_apivfs` (function, line 1455) `static int mount_private_apivfs(
                const char *fstype,
                const char *...`
  - `mount_private_sysfs` (function, line 1550) `static int mount_private_sysfs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_private_cgroup2fs` (function, line 1556) `static int mount_private_cgroup2fs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_procfs` (function, line 1562) `static int mount_procfs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_tmpfs` (function, line 1591) `static int mount_tmpfs(const MountEntry *m)`
  - `mount_run` (function, line 1617) `static int mount_run(const MountEntry *m)`
  - `mount_mqueuefs` (function, line 1631) `static int mount_mqueuefs(const MountEntry *m)`
  - `mount_image` (function, line 1649) `static int mount_image(
                MountEntry *m,
                const char *root_directory...`
  - `mount_overlay` (function, line 1714) `static int mount_overlay(const MountEntry *m)`
  - `STRV_FOREACH_BACKWARDS` (function, line 1727) `STRV_FOREACH_BACKWARDS(o, m->overlay_layers)`
  - `mount_bpffs` (function, line 1767) `static int mount_bpffs(const MountEntry *m, PidRef *pidref, int socket_fd, int errno_pipe)`
  - `follow_symlink` (function, line 1810) `static int follow_symlink(
                const char *root_directory,
                MountEntry...`
  - `apply_one_mount` (function, line 1845) `static int apply_one_mount(
                const char *root_directory,
                MountEntr...`
  - `should_propagate_to_submounts` (function, line 2170) `static bool should_propagate_to_submounts(const MountEntry *m)`
  - `make_read_only` (function, line 2175) `static int make_read_only(const MountEntry *m, char **deny_list, FILE *proc_self_mountinfo)`
  - `make_noexec` (function, line 2221) `static int make_noexec(const MountEntry *m, char **deny_list, FILE *proc_self_mountinfo)`
  - `make_nosuid` (function, line 2257) `static int make_nosuid(const MountEntry *m, FILE *proc_self_mountinfo)`
  - `namespace_parameters_mount_apivfs` (function, line 2280) `static bool namespace_parameters_mount_apivfs(const NamespaceParameters *p)`
  - `sort_and_drop_unused_mounts` (function, line 2306) `static void sort_and_drop_unused_mounts(MountList *ml, const char *root_directory)`
  - `create_symlinks_from_tuples` (function, line 2319) `static int create_symlinks_from_tuples(const char *root, char **strv_symlinks)`
  - `STRV_FOREACH_PAIR` (function, line 2322) `STRV_FOREACH_PAIR(src, dst, strv_symlinks)`
  - `mount_entry_path_debug_string` (function, line 2349) `static void mount_entry_path_debug_string(const char *root, MountEntry *m, char **ret_path)`
  - `apply_mounts` (function, line 2382) `static int apply_mounts(
                MountList *ml,
                const char *root,
       ...`
  - `FOREACH_ARRAY` (function, line 2415) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `FOREACH_ARRAY` (function, line 2471) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `FOREACH_ARRAY` (function, line 2484) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `root_read_only` (function, line 2505) `static bool root_read_only(
                char **read_only_paths,
                ProtectSystem...`
  - `home_read_only` (function, line 2520) `static bool home_read_only(
                char * const *read_only_paths,
                char *...`
  - `namespace_read_only` (function, line 2554) `static bool namespace_read_only(const NamespaceParameters *p)`
  - `setup_namespace` (function, line 2565) `int setup_namespace(const NamespaceParameters *p, char **reterr_path)`
  - `bind_mount_free_many` (function, line 3209) `void bind_mount_free_many(BindMount *b, size_t n)`
  - `FOREACH_ARRAY` (function, line 3212) `FOREACH_ARRAY(i, b, n)`
  - `bind_mount_add` (function, line 3220) `int bind_mount_add(BindMount **b, size_t *n, const BindMount *item)`
  - `mount_image_free_many` (function, line 3252) `void mount_image_free_many(MountImage *m, size_t n)`
  - `FOREACH_ARRAY` (function, line 3255) `FOREACH_ARRAY(i, m, n)`
  - `mount_image_add` (function, line 3264) `int mount_image_add(MountImage **m, size_t *n, const MountImage *item)`
  - `temporary_filesystem_free_many` (function, line 3303) `void temporary_filesystem_free_many(TemporaryFileSystem *t, size_t n)`
  - `temporary_filesystem_add` (function, line 3314) `int temporary_filesystem_add(
                TemporaryFileSystem **t,
                size_t *n,...`
  - `namespace_cleanup_tmpdir` (function, line 3347) `char* namespace_cleanup_tmpdir(char *p)`
  - `make_tmp_prefix` (function, line 3364) `static int make_tmp_prefix(const char *prefix)`
  - `setup_tmp_dir_one` (function, line 3408) `int setup_tmp_dir_one(const char *id, const char *prefix, char **ret_path)`
  - `WITH_UMASK` (function, line 3433) `WITH_UMASK(0077)
                if (!mkdtemp(d))`
  - `setup_shareable_ns` (function, line 3479) `int setup_shareable_ns(int ns_storage_socket[static 2], unsigned long nsflag)`
  - `open_shareable_ns_path` (function, line 3535) `int open_shareable_ns_path(int ns_storage_socket[static 2], const char *path, unsigned long nsflag)`
  - `is_extension_overlay` (function, line 3583) `static int is_extension_overlay(const char *path, int fd)`
  - `unpeel_get_fd` (function, line 3619) `static int unpeel_get_fd(const char *mount_path, int *ret_fd)`
  - `refresh_extensions_in_namespace` (function, line 3704) `*
 * This is used by refresh_extensions_in_namespace() to peel back any existing overlays and rea...`
  - `refresh_grandchild_proc` (function, line 3751) `static int refresh_grandchild_proc(
                const PidRef *target,
                MountLi...`
  - `FOREACH_ARRAY` (function, line 3776) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `handle_mount_from_grandchild` (function, line 3811) `static int handle_mount_from_grandchild(
                MountEntry *m,
                const cha...`
  - `STRV_FOREACH` (function, line 3868) `STRV_FOREACH(ol, m->overlay_layers)`
  - `refresh_apply_and_prune` (function, line 3911) `static int refresh_apply_and_prune(const NamespaceParameters *p, MountList *ml)`
  - `FOREACH_ARRAY` (function, line 3933) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `STRV_FOREACH` (function, line 3938) `STRV_FOREACH(ol, m->overlay_layers)
                                                if (!path_sta...`
  - `refresh_extensions_in_namespace` (function, line 3961) `int refresh_extensions_in_namespace(
                const PidRef *target,
                const ...`
  - `FOREACH_ARRAY` (function, line 4076) `FOREACH_ARRAY(m, ml.mounts, ml.n_mounts)`
  - `bpf_delegate_to_string` (function, line 4166) `char* bpf_delegate_to_string(uint64_t u, const char * (*parser)(uint64_t) _const_ )`
  - `BIT_FOREACH` (function, line 4174) `BIT_FOREACH(i, u)`
  - `bpf_delegate_from_string` (function, line 4188) `int bpf_delegate_from_string(const char *s, uint64_t *ret, uint64_t (*parser)(const char *))`
  - `pinned_resource_done` (function, line 4247) `void pinned_resource_done(PinnedResource *p)`
  - `pinned_resource_is_set` (function, line 4258) `bool pinned_resource_is_set(const PinnedResource *p)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 312) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(mount_mode, MountMode);`
  - `assert` (function, line 316) `assert(p);`
  - `free_and_replace` (function, line 338) `free_and_replace(p->unprefixed_path_malloc, p->path_malloc);`
  - `verity_settings_done` (function, line 385) `verity_settings_done(&p->verity);`
  - `CLEANUP_ARRAY` (function, line 556) `CLEANUP_ARRAY(overlays, n_overlays, strv_free_many);`
  - `ELEMENTSOF` (function, line 571) `ELEMENTSOF(pick_filter_image_raw), PICK_ARCHITECTURE|PICK_TRIES, &result);`
  - `log_debug_errno` (function, line 581) `return log_debug_errno( SYNTHETIC_ERRNO(ENOENT), "No matching entry in .v/ directory %s found.", m->source);`
  - `assert_not_reached` (function, line 904) `default: assert_not_reached();`
  - `CMP` (function, line 1008) `return CMP((int) a->mode, (int) b->mode);`
  - `log_debug` (function, line 1073) `log_debug("%s (%s) is duplicate.", mount_entry_path(f), mount_mode_to_string(f->mode));`
  - `mac_selinux_create_file_prepare` (function, line 1221) `mac_selinux_create_file_prepare(node, st.st_mode);`
  - `mac_selinux_create_file_clear` (function, line 1223) `mac_selinux_create_file_clear();`
  - `tty` (function, line 1241) `* root:tty (e.g. /dev/tty, /dev/ptmx) and should not carry ACLs. */ r = mount_nofollow_verbose(LOG_DEBUG, node, dn, NULL, MS_BIND, NULL);`
  - `mount_nofollow_verbose` (function, line 1277) `return mount_nofollow_verbose(LOG_DEBUG, dir, t, NULL, MS_BIND, NULL);`
  - `FOREACH_STRING` (function, line 1370) `FOREACH_STRING(d, "/dev/mqueue", "/dev/hugepages") (void) bind_mount_device_dir(temporary_mount, d);`
  - `empty_to_root` (function, line 1664) `empty_to_root(root_directory), "ID", &rdata.os_release_id, "ID_LIKE", &rdata.os_release_id_like, "VERSION_ID", &rdata.os_release_version_id, image_class_info[IMAGE_SYSEXT].level_env, &rdata.os_release`
  - `pidref_done` (function, line 1797) `pidref_done(pidref);`
  - `creation` (function, line 2144) `* To allow for later symlink creation (by root) in create_symlinks_from_tuples(), map root as well. */ if (m->idmap_uid != 0) if (!strextend(&uid_map, "0 0 1\n")) return log_oom();`
  - `typesafe_qsort` (function, line 2311) `typesafe_qsort(ml->mounts, ml->n_mounts, mount_path_compare);`
  - `BLOCK_WITH_UMASK` (function, line 2594) `BLOCK_WITH_UMASK(0000);`
  - `SET_FLAG` (function, line 2654) `SET_FLAG(dissect_image_flags, DISSECT_IMAGE_NO_PARTITION_TABLE, p->verity && p->verity->data_path);`
  - `FLAGS_SET` (function, line 2677) `FLAGS_SET(dissect_image_flags, DISSECT_IMAGE_DEVICE_READ_ONLY) ? O_RDONLY : -1 /* < 0 means take access mode from fd */, /* offset= */ 0, /* size= */ UINT64_MAX, /* sector_size= */ UINT32_MAX, FLAGS_S`
  - `tests` (function, line 2763) `* when running tests (test-execute), it might not have been created yet so let's make sure * we create it if it doesn't already exist. */ (void) mkdir_p_label("/run/systemd", 0755);`
  - `free` (function, line 3214) `free(i->source);`
  - `mount_options_free_all` (function, line 3259) `mount_options_free_all(i->mount_options);`
  - `mfree` (function, line 3361) `return mfree(p);`
  - `CLEANUP_POSIX_UNLOCK` (function, line 3500) `CLEANUP_POSIX_UNLOCK(ns_storage_socket[0]);`
  - `_exit` (function, line 3645) `_exit(EXIT_FAILURE);`
  - `path_startswith` (function, line 3783) `path_startswith(mount_entry_unprefixed_path(m), overlay_prefix) ?: mount_entry_unprefixed_path(m));`
  - `strv_free` (function, line 3945) `strv_free(m->overlay_layers);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 4108) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(protect_home, ProtectHome, PROTECT_HOME_YES);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 4143) `DEFINE_STRING_TABLE_LOOKUP(protect_proc, ProtectProc);`
  - `TAKE_PTR` (function, line 4185) `return TAKE_PTR(buf) ?: strdup("");`
  - `DEV_MOUNT_OPTIONS` (macro, line 57) `#define DEV_MOUNT_OPTIONS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/lock-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/nulstr-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/core/namespace.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/loop.h`, `src/shared/base-filesystem.h`, `src/shared/cryptsetup-util.h`, `src/shared/dev-setup.h`, `src/shared/dissect-image.h`, `src/shared/extension-util.h`, `src/shared/label-util.h`, `src/shared/loop-util.h`, `src/shared/loopback-setup.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/mstack.h`, `src/shared/nsflags.h`, `src/shared/selinux-util.h`, `src/shared/vpick.h`

## src/core/namespace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PinnedResource` (struct, line 94)
  - `BindMount` (struct, line 112)
  - `TemporaryFileSystem` (struct, line 126)
  - `MountImage` (struct, line 138)
  - `NamespaceParameters` (struct, line 146)
  - `ProtectHome` (enum, line 11)
  - `ProtectHostname` (enum, line 20)
  - `ProtectSystem` (enum, line 28)
  - `ProtectProc` (enum, line 37)
  - `ProcSubset` (enum, line 46)
  - `PrivateBPF` (enum, line 53)
  - `PrivateTmp` (enum, line 60)
  - `PrivateUsers` (enum, line 68)
  - `ProtectControlGroups` (enum, line 78)
  - `PrivatePIDs` (enum, line 87)
  - `MountImageType` (enum, line 131)
  - `directory_fd` (type_alias, line 93) `typedef struct PinnedResource { /* Pins a disk image, directory or mstack by file descriptors. The paths are stored too, but they are * intended to be decoration only, to enhance log messages and should not be load-bearing * otherwise. */ int directory_fd;`
  - `runtime_scope` (type_alias, line 145) `typedef struct NamespaceParameters { RuntimeScope runtime_scope;`
  - `bpf_delegate_commands_from_string` (function, line 262) `static inline int bpf_delegate_commands_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_commands_to_string` (function, line 266) `static inline char * bpf_delegate_commands_to_string(uint64_t u)`
  - `bpf_delegate_maps_from_string` (function, line 270) `static inline int bpf_delegate_maps_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_maps_to_string` (function, line 274) `static inline char * bpf_delegate_maps_to_string(uint64_t u)`
  - `bpf_delegate_programs_from_string` (function, line 278) `static inline int bpf_delegate_programs_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_programs_to_string` (function, line 282) `static inline char * bpf_delegate_programs_to_string(uint64_t u)`
  - `bpf_delegate_attachments_from_string` (function, line 286) `static inline int bpf_delegate_attachments_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_attachments_to_string` (function, line 290) `static inline char * bpf_delegate_attachments_to_string(uint64_t u)`
  - `setup_namespace` (function, line 227) `int setup_namespace(const NamespaceParameters *p, char **reterr_path);`
  - `namespace_cleanup_tmpdir` (function, line 231) `char* namespace_cleanup_tmpdir(char *p);`
  - `setup_tmp_dir_one` (function, line 234) `int setup_tmp_dir_one(const char *id, const char *prefix, char **ret_path);`
  - `setup_shareable_ns` (function, line 236) `int setup_shareable_ns(int ns_storage_socket[static 2], unsigned long nsflag);`
  - `open_shareable_ns_path` (function, line 238) `int open_shareable_ns_path(int netns_storage_socket[static 2], const char *path, unsigned long nsflag);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 239) `DECLARE_STRING_TABLE_LOOKUP(protect_home, ProtectHome);`
  - `bpf_delegate_to_string` (function, line 259) `char* bpf_delegate_to_string(uint64_t u, const char * (*parser)(uint64_t) _const_);`
  - `bpf_delegate_from_string` (function, line 261) `int bpf_delegate_from_string(const char *s, uint64_t *ret, uint64_t (*parser)(const char *));`
  - `bind_mount_free_many` (function, line 302) `void bind_mount_free_many(BindMount *b, size_t n);`
  - `bind_mount_add` (function, line 304) `int bind_mount_add(BindMount **b, size_t *n, const BindMount *item);`
  - `mount_image_free_many` (function, line 305) `void mount_image_free_many(MountImage *m, size_t n);`
  - `mount_image_add` (function, line 307) `int mount_image_add(MountImage **m, size_t *n, const MountImage *item);`
  - `temporary_filesystem_free_many` (function, line 308) `void temporary_filesystem_free_many(TemporaryFileSystem *t, size_t n);`
  - `temporary_filesystem_add` (function, line 310) `int temporary_filesystem_add( TemporaryFileSystem **t, size_t *n, const char *path, const char *options);`
  - `refresh_extensions_in_namespace` (function, line 315) `int refresh_extensions_in_namespace( const PidRef *target, const char *hierarchy_env, const NamespaceParameters *p);`
  - `pinned_resource_done` (function, line 320) `void pinned_resource_done(PinnedResource *p);`
  - `pinned_resource_is_set` (function, line 322) `bool pinned_resource_is_set(const PinnedResource *p);`
  - `PINNED_RESOURCE_NULL` (macro, line 105) `#define PINNED_RESOURCE_NULL`
  - `RUN_SYSTEMD_EMPTY` (macro, line 229) `#define RUN_SYSTEMD_EMPTY`
- Depends on: `src/basic/runtime-scope.h`, `src/core/core-forward.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/execute.c`, `src/core/execute.h`, `src/core/namespace.c`, `src/core/service.c`, `src/core/varlink-execute.c`, `src/test/test-namespace.c`, `src/test/test-ns.c`

## src/core/path.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `path_spec_watch` (function, line 37) `int path_spec_watch(PathSpec *s, sd_event_io_handler_t handler)`
  - `path_spec_unwatch` (function, line 167) `void path_spec_unwatch(PathSpec *s)`
  - `path_spec_fd_event` (function, line 174) `int path_spec_fd_event(PathSpec *s, uint32_t revents)`
  - `path_spec_check_good` (function, line 200) `static bool path_spec_check_good(PathSpec *s, bool initial, bool from_trigger_notify, char **ret_...`
  - `path_spec_mkdir` (function, line 248) `static void path_spec_mkdir(PathSpec *s, mode_t mode)`
  - `path_spec_dump` (function, line 261) `static void path_spec_dump(PathSpec *s, FILE *f, const char *prefix)`
  - `path_spec_done` (function, line 272) `void path_spec_done(PathSpec *s)`
  - `path_init` (function, line 279) `static void path_init(Unit *u)`
  - `path_free_specs` (function, line 289) `void path_free_specs(Path *p)`
  - `path_done` (function, line 301) `static void path_done(Unit *u)`
  - `path_add_mount_dependencies` (function, line 308) `static int path_add_mount_dependencies(Path *p)`
  - `LIST_FOREACH` (function, line 313) `LIST_FOREACH(spec, s, p->specs)`
  - `path_verify` (function, line 322) `static int path_verify(Path *p)`
  - `path_add_default_dependencies` (function, line 332) `static int path_add_default_dependencies(Path *p)`
  - `path_add_trigger_dependencies` (function, line 353) `static int path_add_trigger_dependencies(Path *p)`
  - `path_add_extras` (function, line 369) `static int path_add_extras(Path *p)`
  - `path_load` (function, line 393) `static int path_load(Unit *u)`
  - `path_dump` (function, line 413) `static void path_dump(Unit *u, FILE *f, const char *prefix)`
  - `path_unwatch` (function, line 442) `static void path_unwatch(Path *p)`
  - `path_watch` (function, line 449) `static int path_watch(Path *p)`
  - `LIST_FOREACH` (function, line 454) `LIST_FOREACH(spec, s, p->specs)`
  - `path_set_state` (function, line 463) `static void path_set_state(Path *p, PathState state)`
  - `path_coldplug` (function, line 485) `static int path_coldplug(Unit *u)`
  - `path_enter_dead` (function, line 501) `static void path_enter_dead(Path *p, PathResult f)`
  - `path_enter_running` (function, line 511) `static void path_enter_running(Path *p, char *trigger_path)`
  - `path_check_good` (function, line 565) `static bool path_check_good(Path *p, bool initial, bool from_trigger_notify, char **ret_trigger_p...`
  - `path_enter_waiting` (function, line 576) `static void path_enter_waiting(Path *p, bool initial, bool from_trigger_notify)`
  - `path_mkdir` (function, line 618) `static void path_mkdir(Path *p)`
  - `path_start` (function, line 628) `static int path_start(Unit *u)`
  - `path_stop` (function, line 646) `static int path_stop(Unit *u)`
  - `path_serialize` (function, line 655) `static int path_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 664) `LIST_FOREACH(spec, s, p->specs)`
  - `path_deserialize_item` (function, line 684) `static int path_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `LIST_FOREACH` (function, line 732) `LIST_FOREACH(spec, s, p->specs)
                                if (s->type == type &&
          ...`
  - `path_active_state` (function, line 750) `static UnitActiveState path_active_state(Unit *u)`
  - `path_sub_state_to_string` (function, line 756) `static const char *path_sub_state_to_string(Unit *u)`
  - `path_dispatch_io` (function, line 762) `static int path_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `LIST_FOREACH` (function, line 772) `LIST_FOREACH(spec, i, p->specs)
                if (path_spec_owns_inotify_fd(i, fd))`
  - `path_trigger_notify_on_defer` (function, line 801) `static int path_trigger_notify_on_defer(sd_event_source *s, void *userdata)`
  - `path_trigger_notify_impl` (function, line 818) `static void path_trigger_notify_impl(Unit *u, Unit *other, bool on_defer)`
  - `path_trigger_notify` (function, line 883) `static void path_trigger_notify(Unit *u, Unit *other)`
  - `path_reset_failed` (function, line 887) `static void path_reset_failed(Unit *u)`
  - `path_test_startable` (function, line 896) `static int path_test_startable(Unit *u)`
  - `activation_details_path_done` (function, line 913) `static void activation_details_path_done(ActivationDetails *details)`
  - `activation_details_path_serialize` (function, line 919) `static void activation_details_path_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_path_deserialize` (function, line 928) `static int activation_details_path_deserialize(const char *key, const char *value, ActivationDeta...`
  - `activation_details_path_append_env` (function, line 951) `static int activation_details_path_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_path_append_pair` (function, line 972) `static int activation_details_path_append_pair(const ActivationDetails *details, char ***strv)`
  - `assert` (function, line 50) `assert(s);`
  - `log_error_errno` (function, line 65) `log_error_errno(r, "Failed to add inotify fd to event loop: %m");`
  - `SET_FLAG` (function, line 95) `SET_FLAG(f, IN_DONT_FOLLOW, !follow_symlink);`
  - `assert_se` (function, line 268) `assert_se(type = path_type_to_string(s->type));`
  - `fprintf` (function, line 270) `fprintf(f, "%s%s: %s\n", prefix, type, s->path);`
  - `free` (function, line 276) `free(s->path);`
  - `unit_add_two_dependencies_by_name` (function, line 350) `return unit_add_two_dependencies_by_name(UNIT(p), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `unit_add_two_dependencies` (function, line 366) `return unit_add_two_dependencies(UNIT(p), UNIT_BEFORE, UNIT_TRIGGERS, x, true, UNIT_DEPENDENCY_IMPLICIT);`
  - `unit_notify` (function, line 480) `unit_notify(UNIT(p), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `unit_log_result` (function, line 507) `unit_log_result(UNIT(p), p->result == PATH_SUCCESS, path_result_to_string(p->result));`
  - `log_unit_warning` (function, line 526) `log_unit_warning(UNIT(p), "Trigger limit hit, refusing further activation.");`
  - `log_unit_error` (function, line 533) `log_unit_error(UNIT(p), "Unit to trigger vanished.");`
  - `log_oom` (function, line 539) `log_oom();`
  - `job_set_activation_details` (function, line 554) `job_set_activation_details(job, details);`
  - `log_unit_debug` (function, line 594) `log_unit_debug(UNIT(p), "Got triggered by '%s'.", trigger_path);`
  - `log_unit_warning_errno` (function, line 601) `log_unit_warning_errno(UNIT(p), r, "Failed to enter waiting state: %m");`
  - `deserialize_ratelimit` (function, line 743) `deserialize_ratelimit(&p->trigger_limit, key, value);`
  - `path_state_to_string` (function, line 759) `return path_state_to_string(p->state);`
  - `log_error` (function, line 780) `log_error("Got event on unknown fd.");`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 996) `DEFINE_STRING_TABLE_LOOKUP(path_type, PathType);`
- Depends on: `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/glob-util.h`, `src/basic/inotify-util.h`, `src/basic/path-util.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-path.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/path.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/async.h`, `src/shared/mkdir-label.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/path.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PathSpec` (struct, line 17)
  - `Path` (struct, line 52)
  - `ActivationDetailsPath` (struct, line 69)
  - `PathType` (enum, line 7)
  - `PathResult` (enum, line 42)
  - `meta` (type_alias, line 51) `typedef struct Path { Unit meta;`
  - `meta` (type_alias, line 68) `typedef struct ActivationDetailsPath { ActivationDetails meta;`
  - `path_spec_owns_inotify_fd` (function, line 37) `static inline bool path_spec_owns_inotify_fd(PathSpec *s, int fd)`
  - `LIST_FIELDS` (function, line 23) `LIST_FIELDS(struct PathSpec, spec);`
  - `path_spec_watch` (function, line 32) `int path_spec_watch(PathSpec *s, sd_event_io_handler_t handler);`
  - `path_spec_unwatch` (function, line 34) `void path_spec_unwatch(PathSpec *s);`
  - `path_spec_fd_event` (function, line 35) `int path_spec_fd_event(PathSpec *s, uint32_t events);`
  - `path_spec_done` (function, line 36) `void path_spec_done(PathSpec *s);`
  - `LIST_HEAD` (function, line 54) `LIST_HEAD(PathSpec, specs);`
  - `path_free_specs` (function, line 73) `void path_free_specs(Path *p);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 78) `DECLARE_STRING_TABLE_LOOKUP(path_type, PathType);`
  - `DEFINE_CAST` (function, line 82) `DEFINE_CAST(PATH, Path);`
  - `path_vtable` (variable, line 75) `extern const UnitVTable path_vtable;`
  - `activation_details_path_vtable` (variable, line 77) `extern const ActivationDetailsVTable activation_details_path_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-path.c`, `src/core/path.c`, `src/core/service.c`, `src/test/test-tables.c`

## src/core/scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `scope_init` (function, line 37) `static void scope_init(Unit *u)`
  - `scope_done` (function, line 49) `static void scope_done(Unit *u)`
  - `scope_running_timeout` (function, line 61) `static usec_t scope_running_timeout(Scope *s)`
  - `scope_arm_timer` (function, line 76) `static int scope_arm_timer(Scope *s, bool relative, usec_t usec)`
  - `scope_set_state` (function, line 82) `static void scope_set_state(Scope *s, ScopeState state)`
  - `scope_add_default_dependencies` (function, line 106) `static int scope_add_default_dependencies(Scope *s)`
  - `scope_verify` (function, line 126) `static int scope_verify(Scope *s)`
  - `scope_load_init_scope` (function, line 138) `static int scope_load_init_scope(Unit *u)`
  - `scope_add_extras` (function, line 161) `static int scope_add_extras(Scope *s)`
  - `scope_load` (function, line 180) `static int scope_load(Unit *u)`
  - `scope_coldplug_timeout` (function, line 208) `static usec_t scope_coldplug_timeout(Scope *s)`
  - `scope_coldplug` (function, line 225) `static int scope_coldplug(Unit *u)`
  - `scope_dump` (function, line 244) `static void scope_dump(Unit *u, FILE *f, const char *prefix)`
  - `scope_enter_dead` (function, line 266) `static void scope_enter_dead(Scope *s, ScopeResult f)`
  - `scope_enter_signal` (function, line 276) `static void scope_enter_signal(Scope *s, ScopeState state, ScopeResult f)`
  - `scope_enter_start_chown` (function, line 323) `static int scope_enter_start_chown(Scope *s)`
  - `scope_enter_running` (function, line 390) `static int scope_enter_running(Scope *s)`
  - `scope_start` (function, line 430) `static int scope_start(Unit *u)`
  - `scope_stop` (function, line 459) `static int scope_stop(Unit *u)`
  - `scope_reset_failed` (function, line 471) `static void scope_reset_failed(Unit *u)`
  - `scope_get_timeout` (function, line 480) `static int scope_get_timeout(Unit *u, usec_t *timeout)`
  - `scope_serialize` (function, line 498) `static int scope_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `scope_deserialize_item` (function, line 516) `static int scope_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `scope_notify_cgroup_empty_event` (function, line 563) `static void scope_notify_cgroup_empty_event(Unit *u)`
  - `scope_notify_cgroup_oom_event` (function, line 572) `static void scope_notify_cgroup_oom_event(Unit *u, bool managed_oom)`
  - `scope_sigchld_event` (function, line 604) `static void scope_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `scope_dispatch_timer` (function, line 616) `static int scope_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `scope_abandon` (function, line 656) `int scope_abandon(Scope *s)`
  - `scope_active_state` (function, line 675) `static UnitActiveState scope_active_state(Unit *u)`
  - `scope_sub_state_to_string` (function, line 681) `static const char *scope_sub_state_to_string(Unit *u)`
  - `scope_enumerate_perpetual` (function, line 687) `static void scope_enumerate_perpetual(Manager *m)`
  - `assert` (function, line 40) `assert(u->load_state == UNIT_STUB);`
  - `log_unit_debug` (function, line 69) `log_unit_debug(UNIT(s), "Adding delta of %s sec to timeout", FORMAT_TIMESPAN(delta, USEC_PER_SEC));`
  - `usec_add` (function, line 71) `return usec_add(usec_add(UNIT(s)->active_enter_timestamp.monotonic, s->runtime_max_usec), delta);`
  - `unit_arm_timer` (function, line 79) `return unit_arm_timer(UNIT(s), &s->timer_event_source, relative, usec, scope_dispatch_timer);`
  - `unit_notify` (function, line 103) `unit_notify(UNIT(s), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `UNIT` (function, line 117) `UNIT(s), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `bus_scope_track_controller` (function, line 238) `bus_scope_track_controller(s);`
  - `fprintf` (function, line 250) `fprintf(f, "%sScope State: %s\n" "%sResult: %s\n" "%sRuntimeMaxSec: %s\n" "%sRuntimeRandomizedExtraSec: %s\n" "%sOOMPolicy: %s\n", prefix, scope_state_to_string(s->state), prefix, scope_result_to_stri`
  - `cgroup_context_dump` (function, line 262) `cgroup_context_dump(u, f, prefix);`
  - `kill_context_dump` (function, line 264) `kill_context_dump(&s->kill_context, f, prefix);`
  - `unit_log_result` (function, line 272) `unit_log_result(UNIT(s), s->result == SCOPE_SUCCESS, scope_result_to_string(s->result));`
  - `log_unit_warning_errno` (function, line 300) `log_unit_warning_errno(UNIT(s), r, "Failed to kill processes: %m");`
  - `log_unit_error_errno` (function, line 351) `log_unit_error_errno(UNIT(s), r, "Failed to resolve user '%s': %s", user, STRERROR_USER(r));`
  - `_exit` (function, line 354) `_exit(EXIT_USER);`
  - `unit_export_state_files` (function, line 400) `unit_export_state_files(u);`
  - `unit_unwatch_all_pids` (function, line 422) `unit_unwatch_all_pids(u);`
  - `SET_FOREACH` (function, line 510) `SET_FOREACH(pid, u->pids) serialize_pidref(f, fds, "pids", pid);`
  - `log_unit_warning` (function, line 623) `case SCOPE_RUNNING: log_unit_warning(UNIT(s), "Scope reached runtime time limit. Stopping.");`
  - `assert_not_reached` (function, line 649) `default: assert_not_reached();`
  - `scope_state_to_string` (function, line 684) `return scope_state_to_string(s->state);`
  - `unit_add_to_load_queue` (function, line 710) `unit_add_to_load_queue(u);`
  - `unit_add_to_dbus_queue` (function, line 712) `unit_add_to_dbus_queue(u);`
  - `populated` (function, line 714) `* populated (by us, after all!) already, even when we are not in a reload cycle. Hence we cannot * apply the settings at creation time anymore, but let's at least apply them asynchronously. */ unit_ad`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 725) `DEFINE_STRING_TABLE_LOOKUP(scope_result, ScopeResult);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/dbus-scope.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/scope.h`, `src/core/unit.h`, `src/shared/cgroup-setup.h`, `src/shared/exit-status.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Scope` (struct, line 18)
  - `ScopeResult` (enum, line 9)
  - `meta` (type_alias, line 17) `typedef struct Scope { Unit meta;`
  - `scope_abandon` (function, line 46) `int scope_abandon(Scope *s);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 48) `DECLARE_STRING_TABLE_LOOKUP(scope_result, ScopeResult);`
  - `DEFINE_CAST` (function, line 50) `DEFINE_CAST(SCOPE, Scope);`
  - `scope_vtable` (variable, line 44) `extern const UnitVTable scope_vtable;`
- Depends on: `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/kill.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-scope.c`, `src/core/scope.c`, `src/test/test-tables.c`

## src/core/selinux-access.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `audit_info` (struct, line 26)
  - `audit_callback` (function, line 38) `static int audit_callback(
                void *auditdata,
                security_class_t cls,...`
  - `callback_type_to_priority` (function, line 78) `static int callback_type_to_priority(int type)`
  - `access_init` (function, line 144) `static int access_init(sd_bus_error *reterr_error)`
  - `sym_selinux_set_callback` (function, line 168) `sym_selinux_set_callback(SELINUX_CB_AUDIT, (union selinux_callback)`
  - `sym_selinux_set_callback` (function, line 170) `sym_selinux_set_callback(SELINUX_CB_LOG, (union selinux_callback)`
  - `get_our_contexts` (function, line 175) `static int get_our_contexts(const Unit *unit, const char **ret_acon, const char **ret_tclass, cha...`
  - `check_access` (function, line 208) `static int check_access(
                const char *scon,
                const char *tcon,
    ...`
  - `mac_selinux_access_check_bus_internal` (function, line 254) `int mac_selinux_access_check_bus_internal(
                sd_bus_message *message,
             ...`
  - `mac_selinux_access_check_varlink_internal` (function, line 329) `int mac_selinux_access_check_varlink_internal(
                sd_varlink *link,
                ...`
  - `mac_selinux_access_check_bus_internal` (function, line 387) `int mac_selinux_access_check_bus_internal(
                sd_bus_message *message,
             ...`
  - `mac_selinux_access_check_varlink_internal` (function, line 397) `int mac_selinux_access_check_varlink_internal(
                sd_varlink *link,
                ...`
  - `va_start` (function, line 115) `va_start(ap, fmt);`
  - `va_end` (function, line 118) `va_end(ap);`
  - `log_internalv` (function, line 136) `log_internalv(LOG_AUTH | callback_type_to_priority(type), 0, PROJECT_FILE, __LINE__, __func__, fmt2, ap);`
  - `sd_bus_error_setf` (function, line 166) `return sd_bus_error_setf(reterr_error, SD_BUS_ERROR_ACCESS_DENIED, "Failed to open the SELinux AVC: %m");`
  - `assert` (function, line 178) `assert(ret_acon);`
  - `selinux_init` (function, line 195) `* selinux_init() which opens label DB. It was not part of the * original code. I don't want to change it for now. */ if (sym_getcon_raw(&fcon) < 0) return log_debug_errno(errno, "SELinux getcon_raw() `
  - `log_selinux_enforcing_errno` (function, line 234) `return log_selinux_enforcing_errno( r, "SELinux access check scon=%s tcon=%s tclass=%s perm=%s state=%s function=%s path=%s cmdline=%s: %m", scon, tcon, tclass, permission, enforce ? "enforcing" : "pe`
  - `assert_return` (function, line 294) `assert_return((sd_bus_creds_get_augmented_mask(creds) & SD_BUS_CREDS_SELINUX_CONTEXT) == 0, -EPERM);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/audit-fd.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/shared/libaudit-util.h`, `src/shared/selinux-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-varlink.h`

## src/core/selinux-access.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_selinux_access_check_bus_internal` (function, line 5) `int mac_selinux_access_check_bus_internal( sd_bus_message *message, const Unit *unit, const char *permission, const char *function, sd_bus_error *reterr_error);`
  - `mac_selinux_access_check_varlink_internal` (function, line 12) `int mac_selinux_access_check_varlink_internal( sd_varlink *link, const Unit *unit, const char *permission, const char *function);`
  - `mac_selinux_access_check` (macro, line 17) `#define mac_selinux_access_check(message, permission, error)`
  - `mac_selinux_unit_access_check` (macro, line 20) `#define mac_selinux_unit_access_check(unit, message, permission, error)`
  - `mac_selinux_access_check_varlink` (macro, line 23) `#define mac_selinux_access_check_varlink(link, permission)`
  - `mac_selinux_unit_access_check_varlink` (macro, line 26) `#define mac_selinux_unit_access_check_varlink(unit, link, permission)`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/selinux-access.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`

## src/core/selinux-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_selinux_setup` (function, line 14) `int mac_selinux_setup(bool *loaded_policy)`
  - `assert` (function, line 17) `assert(loaded_policy);`
  - `log_debug_errno` (function, line 22) `log_debug_errno(r, "No SELinux library available, skipping setup.");`
  - `mac_selinux_disable_logging` (function, line 25) `mac_selinux_disable_logging();`
  - `log_debug` (function, line 49) `log_debug("SELinux already initialized: %s", yes_no(initialized));`
  - `log_close` (function, line 53) `log_close();`
  - `mac_selinux_retest` (function, line 59) `mac_selinux_retest();`
  - `log_open` (function, line 65) `log_open();`
  - `log_warning_errno` (function, line 66) `log_warning_errno(r, "Failed to compute init label, ignoring: %m");`
  - `log_info` (function, line 77) `log_info("Successfully loaded SELinux policy in %s.", FORMAT_TIMESPAN(after_load - before_load, 0));`
  - `log_notice` (function, line 89) `log_notice("Failed to load new SELinux policy. Continuing with old policy.");`
- Depends on: `src/basic/errno-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/core/selinux-setup.h`, `src/shared/selinux-util.h`, `src/systemd/sd-messages.h`

## src/core/selinux-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_selinux_setup` (function, line 9) `static inline int mac_selinux_setup(bool *loaded_policy)`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/main.c`, `src/core/selinux-setup.c`

## src/core/service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SERVICE_STATE_WITH_MAIN_PROCESS` (function, line 140) `static bool SERVICE_STATE_WITH_MAIN_PROCESS(ServiceState state)`
  - `SERVICE_STATE_WITH_CONTROL_PROCESS` (function, line 151) `static bool SERVICE_STATE_WITH_CONTROL_PROCESS(ServiceState state)`
  - `SERVICE_STATE_WITH_WATCHDOG` (function, line 162) `static bool SERVICE_STATE_WITH_WATCHDOG(ServiceState state)`
  - `service_init` (function, line 171) `static void service_init(Unit *u)`
  - `service_unwatch_control_pid` (function, line 208) `static void service_unwatch_control_pid(Service *s)`
  - `service_unwatch_main_pid` (function, line 213) `static void service_unwatch_main_pid(Service *s)`
  - `service_unwatch_pid_file` (function, line 218) `static void service_unwatch_pid_file(Service *s)`
  - `service_set_main_pidref` (function, line 230) `static int service_set_main_pidref(Service *s, PidRef pidref_consume, const dual_timestamp *start...`
  - `service_release_socket_fd` (function, line 278) `void service_release_socket_fd(Service *s)`
  - `service_override_notify_access` (function, line 298) `static void service_override_notify_access(Service *s, NotifyAccess notify_access_override)`
  - `service_stop_watchdog` (function, line 307) `static void service_stop_watchdog(Service *s)`
  - `service_start_watchdog` (function, line 314) `static void service_start_watchdog(Service *s)`
  - `service_restart_usec_next` (function, line 356) `usec_t service_restart_usec_next(const Service *s)`
  - `service_extend_event_source_timeout` (function, line 390) `static void service_extend_event_source_timeout(Service *s, sd_event_source *source, usec_t exten...`
  - `service_extend_timeout` (function, line 421) `static void service_extend_timeout(Service *s, usec_t extend_timeout_usec)`
  - `service_reset_watchdog` (function, line 435) `static void service_reset_watchdog(Service *s)`
  - `service_override_watchdog_timeout` (function, line 448) `static void service_override_watchdog_timeout(Service *s, usec_t watchdog_override_usec)`
  - `service_fd_store_unlink` (function, line 459) `static ServiceFDStore* service_fd_store_unlink(ServiceFDStore *fs)`
  - `service_release_fd_store` (function, line 478) `static void service_release_fd_store(Service *s)`
  - `service_release_extra_fds` (function, line 492) `static void service_release_extra_fds(Service *s)`
  - `FOREACH_ARRAY` (function, line 500) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_release_stdio_fd` (function, line 509) `static void service_release_stdio_fd(Service *s)`
  - `service_done` (function, line 522) `static void service_done(Unit *u)`
  - `on_fd_store_io` (function, line 571) `static int on_fd_store_io(sd_event_source *e, int fd, uint32_t revents, void *userdata)`
  - `service_add_fd_store` (function, line 585) `static int service_add_fd_store(Service *s, int fd_in, const char *name, bool do_poll)`
  - `LIST_FOREACH` (function, line 606) `LIST_FOREACH(fd_store, i, s->fd_store)`
  - `service_add_fd_store_set` (function, line 646) `static int service_add_fd_store_set(Service *s, FDSet *fds, const char *name, bool do_poll)`
  - `service_remove_fd_store` (function, line 670) `static void service_remove_fd_store(Service *s, const char *name)`
  - `LIST_FOREACH` (function, line 674) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `service_running_timeout` (function, line 683) `static usec_t service_running_timeout(Service *s)`
  - `service_arm_timer` (function, line 698) `static int service_arm_timer(Service *s, bool relative, usec_t usec)`
  - `service_verify` (function, line 704) `static int service_verify(Service *s)`
  - `service_add_default_dependencies` (function, line 774) `static int service_add_default_dependencies(Service *s)`
  - `service_fix_stdio` (function, line 814) `static void service_fix_stdio(Service *s)`
  - `service_setup_bus_name` (function, line 839) `static int service_setup_bus_name(Service *s)`
  - `service_add_extras` (function, line 868) `static int service_add_extras(Service *s)`
  - `service_load` (function, line 933) `static int service_load(Unit *u)`
  - `service_dump_fd` (function, line 952) `static int service_dump_fd(int fd, const char *fdname, const char *header, FILE *f, const char *p...`
  - `service_dump` (function, line 987) `static void service_dump(Unit *u, FILE *f, const char *prefix)`
  - `service_is_suitable_main_pid` (function, line 1160) `static int service_is_suitable_main_pid(Service *s, PidRef *pid, int prio)`
  - `service_load_pid_file` (function, line 1192) `static int service_load_pid_file(Service *s, bool may_warn)`
  - `service_search_main_pid` (function, line 1272) `static void service_search_main_pid(Service *s)`
  - `service_set_state` (function, line 1300) `static void service_set_state(Service *s, ServiceState state)`
  - `service_coldplug_timeout` (function, line 1380) `static usec_t service_coldplug_timeout(Service *s)`
  - `service_coldplug` (function, line 1424) `static int service_coldplug(Unit *u)`
  - `service_collect_fds` (function, line 1483) `static int service_collect_fds(
                Service *s,
                int **fds,
          ...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1519) `UNIT_FOREACH_DEPENDENCY(u, UNIT(s), UNIT_ATOM_TRIGGERED_BY)`
  - `LIST_FOREACH` (function, line 1558) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `FOREACH_ARRAY` (function, line 1567) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_allocate_exec_fd_event_source` (function, line 1588) `static int service_allocate_exec_fd_event_source(
                Service *s,
                int...`
  - `service_allocate_exec_fd` (function, line 1621) `static int service_allocate_exec_fd(
                Service *s,
                sd_event_source ...`
  - `service_exec_needs_notify_socket` (function, line 1646) `static bool service_exec_needs_notify_socket(Service *s, ExecFlags flags)`
  - `service_get_triggering_service` (function, line 1665) `static Service *service_get_triggering_service(Service *s)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1677) `UNIT_FOREACH_DEPENDENCY(other, UNIT(s), UNIT_ATOM_ON_SUCCESS_OF|UNIT_ATOM_ON_FAILURE_OF)`
  - `service_exec_flags` (function, line 1691) `static ExecFlags service_exec_flags(
                const Service *s,
                ServiceExe...`
  - `service_spawn_internal` (function, line 1744) `static int service_spawn_internal(
                const char *caller,
                Service *s...`
  - `IN_SET` (function, line 1795) `IN_SET(s->exec_context.std_output, EXEC_OUTPUT_SOCKET, EXEC_OUTPUT_NAMED_FD) ||
                 ...`
  - `main_pid_good` (function, line 2007) `static int main_pid_good(Service *s)`
  - `control_pid_good` (function, line 2028) `static int control_pid_good(Service *s)`
  - `cgroup_good` (function, line 2038) `static int cgroup_good(Service *s)`
  - `service_shall_restart` (function, line 2056) `static bool service_shall_restart(Service *s, const char **reason)`
  - `service_will_restart` (function, line 2114) `static bool service_will_restart(Unit *u)`
  - `service_determine_dead_state` (function, line 2125) `static ServiceState service_determine_dead_state(Service *s)`
  - `service_enter_dead` (function, line 2131) `static void service_enter_dead(Service *s, ServiceResult f, bool allow_restart)`
  - `service_enter_stop_post` (function, line 2248) `static void service_enter_stop_post(Service *s, ServiceResult f)`
  - `state_to_kill_operation` (function, line 2277) `static int state_to_kill_operation(Service *s, ServiceState state)`
  - `service_enter_signal` (function, line 2301) `static void service_enter_signal(Service *s, ServiceState state, ServiceResult f)`
  - `service_enter_stop_by_notify` (function, line 2343) `static void service_enter_stop_by_notify(Service *s)`
  - `service_enter_stop` (function, line 2359) `static void service_enter_stop(Service *s, ServiceResult f)`
  - `service_good` (function, line 2389) `static bool service_good(Service *s)`
  - `service_enter_running` (function, line 2410) `static void service_enter_running(Service *s, ServiceResult f)`
  - `service_enter_start_post` (function, line 2446) `static void service_enter_start_post(Service *s)`
  - `service_kill_control_process` (function, line 2474) `static void service_kill_control_process(Service *s)`
  - `service_adverse_to_leftover_processes` (function, line 2493) `static int service_adverse_to_leftover_processes(Service *s)`
  - `service_enter_start` (function, line 2515) `static void service_enter_start(Service *s)`
  - `service_enter_start_pre` (function, line 2612) `static void service_enter_start_pre(Service *s)`
  - `service_enter_condition` (function, line 2648) `static void service_enter_condition(Service *s)`
  - `service_enter_restart` (function, line 2684) `static void service_enter_restart(Service *s, bool shortcut)`
  - `service_enter_reload_by_notify` (function, line 2737) `static void service_enter_reload_by_notify(Service *s)`
  - `service_enter_reload_post` (function, line 2757) `static void service_enter_reload_post(Service *s)`
  - `service_enter_reload_signal` (function, line 2783) `static void service_enter_reload_signal(Service *s)`
  - `service_enter_reload` (function, line 2823) `static void service_enter_reload(Service *s)`
  - `service_get_effective_reload_credentials` (function, line 2858) `static bool service_get_effective_reload_credentials(Service *s)`
  - `service_enter_refresh_credentials` (function, line 2865) `static void service_enter_refresh_credentials(Service *s)`
  - `service_can_reload_extensions` (function, line 2919) `static bool service_can_reload_extensions(Service *s, bool warn)`
  - `service_get_effective_reload_extensions` (function, line 2946) `static bool service_get_effective_reload_extensions(Service *s)`
  - `service_should_reload_extensions` (function, line 2958) `static bool service_should_reload_extensions(Service *s)`
  - `service_enter_refresh_extensions` (function, line 2972) `static void service_enter_refresh_extensions(Service *s)`
  - `service_run_next_control` (function, line 3051) `static void service_run_next_control(Service *s)`
  - `service_run_next_main` (function, line 3092) `static void service_run_next_main(Service *s)`
  - `service_start` (function, line 3118) `static int service_start(Unit *u)`
  - `service_live_mount_finish` (function, line 3174) `static void service_live_mount_finish(Service *s, ServiceResult f, const char *error)`
  - `service_reload_finish` (function, line 3202) `static void service_reload_finish(Service *s, ServiceResult f)`
  - `service_stop` (function, line 3216) `static int service_stop(Unit *u)`
  - `service_reload` (function, line 3281) `static int service_reload(Unit *u)`
  - `service_can_reload` (function, line 3294) `static bool service_can_reload(Unit *u)`
  - `service_exec_command_index` (function, line 3304) `static unsigned service_exec_command_index(Unit *u, ServiceExecCommand id, const ExecCommand *cur...`
  - `service_serialize_exec_command` (function, line 3321) `static int service_serialize_exec_command(Unit *u, FILE *f, const ExecCommand *command)`
  - `STRV_FOREACH` (function, line 3344) `STRV_FOREACH(arg, command->argv)`
  - `service_serialize` (function, line 3389) `static int service_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 3448) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `FOREACH_ARRAY` (function, line 3463) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_deserialize_exec_command` (function, line 3529) `int service_deserialize_exec_command(
                Unit *u,
                const char *key,
 ...`
  - `service_deserialize_item` (function, line 3643) `static int service_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `service_active_state` (function, line 3925) `static UnitActiveState service_active_state(Unit *u)`
  - `service_sub_state_to_string` (function, line 3934) `static const char *service_sub_state_to_string(Unit *u)`
  - `service_may_gc` (function, line 3940) `static bool service_may_gc(Unit *u)`
  - `service_retry_pid_file` (function, line 3959) `static int service_retry_pid_file(Service *s)`
  - `service_watch_pid_file` (function, line 3976) `static int service_watch_pid_file(Service *s)`
  - `service_demand_pid_file` (function, line 3997) `static int service_demand_pid_file(Service *s)`
  - `service_dispatch_inotify_io` (function, line 4027) `static int service_dispatch_inotify_io(sd_event_source *source, int fd, uint32_t events, void *us...`
  - `service_dispatch_exec_io` (function, line 4055) `static int service_dispatch_exec_io(sd_event_source *source, int fd, uint32_t events, void *userd...`
  - `service_notify_cgroup_empty_event` (function, line 4105) `static void service_notify_cgroup_empty_event(Unit *u)`
  - `service_notify_cgroup_oom_event` (function, line 4182) `static void service_notify_cgroup_oom_event(Unit *u, bool managed_oom)`
  - `service_sigchld_event` (function, line 4237) `static void service_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `service_dispatch_timer` (function, line 4627) `static int service_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `service_dispatch_watchdog` (function, line 4834) `static int service_dispatch_watchdog(sd_event_source *source, usec_t usec, void *userdata)`
  - `service_force_watchdog` (function, line 4854) `static void service_force_watchdog(Service *s)`
  - `service_notify_message_authorized` (function, line 4866) `static bool service_notify_message_authorized(Service *s, PidRef *pid)`
  - `service_notify_message_parse_new_pid` (function, line 4912) `static int service_notify_message_parse_new_pid(
                Unit *u,
                char * ...`
  - `service_notify_message_process_state` (function, line 4978) `static void service_notify_message_process_state(Service *s, char * const *tags)`
  - `service_notify_message` (function, line 5064) `static void service_notify_message(
                Unit *u,
                PidRef *pidref,
    ...`
  - `FOREACH_ELEMENT` (function, line 5189) `FOREACH_ELEMENT(i, status_errors)`
  - `service_handoff_timestamp` (function, line 5276) `static void service_handoff_timestamp(
                Unit *u,
                const struct ucre...`
  - `service_notify_pidref` (function, line 5299) `static void service_notify_pidref(Unit *u, PidRef *parent_pidref, PidRef *child_pidref)`
  - `service_get_timeout` (function, line 5328) `static int service_get_timeout(Unit *u, usec_t *timeout)`
  - `service_get_timeout_start_usec` (function, line 5348) `static usec_t service_get_timeout_start_usec(Unit *u)`
  - `pick_up_pid_from_bus_name` (function, line 5353) `static bool pick_up_pid_from_bus_name(Service *s)`
  - `bus_name_pid_lookup_callback` (function, line 5372) `static int bus_name_pid_lookup_callback(sd_bus_message *reply, void *userdata, sd_bus_error *ret_...`
  - `service_bus_name_owner_change` (function, line 5412) `static void service_bus_name_owner_change(Unit *u, const char *new_owner)`
  - `service_set_socket_fd` (function, line 5452) `int service_set_socket_fd(
                Service *s,
                int fd,
                So...`
  - `service_reset_failed` (function, line 5509) `static void service_reset_failed(Unit *u)`
  - `service_main_pid` (function, line 5522) `static PidRef* service_main_pid(Unit *u, bool *ret_is_alien)`
  - `service_control_pid` (function, line 5531) `static PidRef* service_control_pid(Unit *u)`
  - `service_needs_console` (function, line 5535) `static bool service_needs_console(Unit *u)`
  - `service_exit_status` (function, line 5567) `static int service_exit_status(Unit *u)`
  - `service_status_text` (function, line 5580) `static const char* service_status_text(Unit *u)`
  - `service_clean` (function, line 5586) `static int service_clean(Unit *u, ExecCleanMask mask)`
  - `service_can_clean` (function, line 5646) `static int service_can_clean(Unit *u, ExecCleanMask *ret)`
  - `service_live_mount` (function, line 5664) `static int service_live_mount(
                Unit *u,
                const char *src,
        ...`
  - `service_can_live_mount` (function, line 5798) `static int service_can_live_mount(Unit *u, sd_bus_error *reterr_error)`
  - `service_finished_job` (function, line 5812) `static const char* service_finished_job(Unit *u, JobType t, JobResult result)`
  - `service_test_startable` (function, line 5824) `static int service_test_startable(Unit *u)`
  - `service_release_resources` (function, line 5845) `static void service_release_resources(Unit *u)`
  - `service_determine_exec_selinux_label` (function, line 5871) `int service_determine_exec_selinux_label(Service *s, char **ret)`
  - `service_freezer_action` (function, line 5921) `static int service_freezer_action(Unit *u, FreezerAction action)`
  - `service_refresh_on_reload_flag_from_string` (function, line 6059) `ServiceRefreshOnReload service_refresh_on_reload_flag_from_string(const char *s)`
  - `service_refresh_on_reload_from_string_many` (function, line 6069) `int service_refresh_on_reload_from_string_many(const char *s, ServiceRefreshOnReload *ret)`
  - `service_refresh_on_reload_to_strv` (function, line 6098) `int service_refresh_on_reload_to_strv(ServiceRefreshOnReload flags, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6105) `FOREACH_ELEMENT(i, service_refresh_on_reload_table)`
  - `assert` (function, line 174) `assert(u);`
  - `unit_unwatch_pidref_done` (function, line 211) `unit_unwatch_pidref_done(UNIT(s), &s->control_pid);`
  - `log_unit_debug` (function, line 224) `log_unit_debug(UNIT(s), "Stopping watch for PID file %s", s->pid_file_pathspec->path);`
  - `path_spec_unwatch` (function, line 226) `path_spec_unwatch(s->pid_file_pathspec);`
  - `path_spec_done` (function, line 227) `path_spec_done(s->pid_file_pathspec);`
  - `exec_status_start` (function, line 262) `exec_status_start(&s->main_exec_status, pidref.pid, start_timestamp);`
  - `socket_connection_unref` (function, line 292) `socket_connection_unref(SOCKET(UNIT_DEREF(s->accept_socket)));`
  - `unit_ref_unset` (function, line 293) `unit_ref_unset(&s->accept_socket);`
  - `log_unit_warning_errno` (function, line 330) `log_unit_warning_errno(UNIT(s), r, "Failed to reset watchdog timer: %m");`
  - `UNIT` (function, line 337) `UNIT(s)->manager->event, &s->watchdog_event_source, CLOCK_MONOTONIC, usec_add(s->watchdog_timestamp.monotonic, watchdog_usec), 0, service_dispatch_watchdog, s);`
  - `usec` (function, line 382) `* r_0 : initial restart usec (s->restart_usec), * r_i : i-th restart usec (value), * r_n : maximum restart usec (s->restart_max_delay_usec), * i : index of the next step (n_restarts_next - 1) * n : nu`
  - `dual_timestamp_now` (function, line 444) `dual_timestamp_now(&s->watchdog_timestamp);`
  - `LIST_REMOVE` (function, line 466) `LIST_REMOVE(fd_store, fs->service->fd_store, fs);`
  - `sd_event_source_disable_unref` (function, line 469) `sd_event_source_disable_unref(fs->event_source);`
  - `free` (function, line 471) `free(fs->fdname);`
  - `asynchronous_close` (function, line 473) `asynchronous_close(fs->fd);`
  - `mfree` (function, line 474) `return mfree(fs);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 476) `DEFINE_TRIVIAL_CLEANUP_FUNC(ServiceFDStore*, service_fd_store_unlink);`
  - `open_file_free_many` (function, line 525) `open_file_free_many(&s->open_files);`
  - `exec_command_free_array` (function, line 534) `exec_command_free_array(s->exec_command, _SERVICE_EXEC_COMMAND_MAX);`
  - `exit_status_set_free` (function, line 538) `exit_status_set_free(&s->restart_prevent_status);`
  - `unit_unwatch_bus_name` (function, line 549) `unit_unwatch_bus_name(u, s->bus_name);`
  - `_cleanup_` (function, line 588) `_cleanup_(asynchronous_closep) int fd = ASSERT_FD(fd_in);`
  - `LIST_PREPEND` (function, line 641) `LIST_PREPEND(fd_store, s->fd_store, TAKE_PTR(fs));`
  - `usec_add` (function, line 693) `return usec_add(usec_add(UNIT(s)->active_enter_timestamp.monotonic, s->runtime_max_usec), delta);`
  - `unit_arm_timer` (function, line 701) `return unit_arm_timer(UNIT(s), &s->timer_event_source, relative, usec, service_dispatch_timer);`
  - `log_unit_warning` (function, line 759) `log_unit_warning(UNIT(s), "RestartMaxDelaySec= has a value smaller than RestartSec=, resetting RestartSec= to RestartMaxDelaySec=.");`
  - `unit_add_two_dependencies_by_name` (function, line 812) `return unit_add_two_dependencies_by_name(UNIT(s), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `assert_cc` (function, line 910) `assert_cc(SERVICE_REFRESH_ON_RELOAD_DEFAULT == SERVICE_RELOAD_EXTENSIONS);`
  - `strna` (function, line 978) `strna(inode_type_to_string(st.st_mode)), DEVNUM_FORMAT_VAL(st.st_dev), (uint64_t) st.st_ino, DEVNUM_FORMAT_VAL(st.st_rdev), strna(path), strna(accmode_to_string(flags)));`
  - `fprintf` (function, line 994) `fprintf(f, "%sService State: %s\n" "%sResult: %s\n" "%sReload Result: %s\n" "%sClean Result: %s\n" "%sLiveMount Result: %s\n" "%sPermissionsStartOnly: %s\n" "%sRootDirectoryStartOnly: %s\n" "%sRemainA`
  - `kill_context_dump` (function, line 1086) `kill_context_dump(&s->kill_context, f, prefix);`
  - `exec_context_dump` (function, line 1088) `exec_context_dump(&s->exec_context, f, prefix);`
  - `exec_command_dump_list` (function, line 1096) `exec_command_dump_list(s->exec_command[c], f, prefix2);`
  - `log_debug_errno` (function, line 1150) `log_debug_errno(r, "Failed to convert OpenFile= setting to string, ignoring: %m");`
  - `cgroup_context_dump` (function, line 1157) `cgroup_context_dump(UNIT(s), f, prefix);`
  - `log_unit_debug_errno` (function, line 1207) `log_unit_debug_errno(UNIT(s), r, "Potentially unsafe symlink chain, will now retry with relaxed checks: %s", s->pid_file);`
  - `unit_prune_cgroup` (function, line 1357) `unit_prune_cgroup(u);`
  - `unit_notify` (function, line 1377) `unit_notify(u, table[old_state], table[state], s->reload_result == SERVICE_SUCCESS);`
  - `socket_peer_unref` (function, line 1474) `socket_peer_unref(s->socket_peer);`
  - `TAKE_FD` (function, line 1640) `TAKE_FD(p[0]);`
  - `other` (function, line 1653) `* main no yes yes yes * control no no yes yes * other (forked) no no no yes */ if (flags & EXEC_IS_CONTROL) /* A control process */ return IN_SET(service_get_notify_access(s), NOTIFY_EXEC, NOTIFY_ALL)`
  - `SERVICE` (function, line 1683) `return SERVICE(candidate);`
  - `SET_FLAG` (function, line 1967) `SET_FLAG(exec_params.flags, EXEC_NSS_DYNAMIC_BYPASS, MANAGER_IS_SYSTEM(UNIT(s)->manager) && unit_has_name(UNIT(s), SPECIAL_DBUS_SERVICE));`
  - `strv_free_and_replace` (function, line 1969) `strv_free_and_replace(exec_params.environment, final_env);`
  - `pidref_is_set` (function, line 2022) `return pidref_is_set(&s->main_pid);`
  - `assert_not_reached` (function, line 2109) `default: assert_not_reached();`
  - `unit_will_restart_default` (function, line 2122) `return unit_will_restart_default(u);`
  - `unit_log_success` (function, line 2147) `unit_log_success(UNIT(s));`
  - `unit_log_skip` (function, line 2151) `unit_log_skip(UNIT(s), service_result_to_string(s->result));`
  - `unit_log_failure` (function, line 2155) `unit_log_failure(UNIT(s), service_result_to_string(s->result));`
  - `unit_warn_leftover_processes` (function, line 2159) `unit_warn_leftover_processes(UNIT(s), /* start= */ false);`
  - `state` (function, line 2178) `* state (i.e. a state indicating deactivation), and then one that maps to the * high-level UNIT_STARTING state (i.e. a state indicating activation). We do this so that * external software can watch th`
  - `unit_destroy_runtime_data` (function, line 2230) `unit_destroy_runtime_data(UNIT(s), &s->exec_context, /* destroy_runtime_dir= */ true);`
  - `unit_unref_uid_gid` (function, line 2237) `unit_unref_uid_gid(UNIT(s), true);`
  - `exec_context_revert_tty` (function, line 2246) `exec_context_revert_tty(&s->exec_context, UNIT(s)->invocation_id);`
  - `variable` (function, line 2500) `* time is quite variable (so Timeout settings aren't of use). * * Here we take these two factors and refuse to start a service if there are existing processes * within a control group. Databases, whil`
  - `log_unit_info` (function, line 2696) `log_unit_info(UNIT(s), "Stop job pending for unit, skipping automatic restart.");`
  - `running` (function, line 2706) `* be running (especially for Type=oneshot services). * We need to refuse late merge and re-enqueue the anchor job. */ r = manager_add_job_full(UNIT(s)->manager, JOB_START, UNIT(s), s->restart_mode == `
  - `log_unit_struct` (function, line 2723) `log_unit_struct(UNIT(s), LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_UNIT_RESTART_SCHEDULED_STR), LOG_UNIT_INVOCATION_ID(UNIT(s)), LOG_UNIT_MESSAGE(UNIT(s), "Scheduled restart job%s, restart counter is at %u.`
  - `unit_add_to_dbus_queue` (function, line 2735) `unit_add_to_dbus_queue(UNIT(s));`
  - `FLAGS_SET` (function, line 2861) `return FLAGS_SET(s->refresh_on_reload_flags, SERVICE_RELOAD_CREDENTIALS) && exec_context_has_credentials(&s->exec_context);`
  - `log_unit_error_errno` (function, line 2889) `log_unit_error_errno(UNIT(s), r, "Failed to fork process to refresh credentials: %m");`
  - `LOG_CONTEXT_PUSH_UNIT` (function, line 2893) `LOG_CONTEXT_PUSH_UNIT(UNIT(s));`
  - `_exit` (function, line 2902) `_exit(EXIT_SUCCESS);`
  - `exec_command_reset_status_list_array` (function, line 3163) `exec_command_reset_status_list_array(s->exec_command, _SERVICE_EXEC_COMMAND_MAX);`
  - `exec_status_reset` (function, line 3165) `exec_status_reset(&s->main_exec_status);`
  - `memcpy` (function, line 3361) `memcpy(args + length, e, n);`
  - `unit_ref_set` (function, line 3722) `unit_ref_set(&s->accept_socket, u, socket);`
  - `log_oom_debug` (function, line 3773) `log_oom_debug();`
  - `free_and_replace` (function, line 3887) `else free_and_replace(s->status_text, t);`
  - `service_state_to_string` (function, line 3937) `return service_state_to_string(SERVICE(u)->state);`
  - `path_simplify` (function, line 4020) `path_simplify(ps->path);`
  - `pidref_done` (function, line 4277) `pidref_done(&s->main_pid);`
  - `exec_status_exit` (function, line 4279) `exec_status_exit(&s->main_exec_status, &s->exec_context, pid, code, status);`
  - `unit_log_process_exit` (function, line 4301) `unit_log_process_exit( u, "Main process", service_exec_command_to_string(SERVICE_EXEC_START), f == SERVICE_SUCCESS, code, status);`
  - `log_unit_error` (function, line 4844) `log_unit_error(UNIT(s), "Watchdog timeout (limit %s)!", FORMAT_TIMESPAN(watchdog_usec, 1));`
  - `exec_status_handoff` (function, line 5290) `exec_status_handoff(&s->main_exec_status, ucred, ts);`
  - `bus_log_parse_error` (function, line 5396) `bus_log_parse_error(r);`
  - `sd_bus_error_setf` (function, line 5687) `return sd_bus_error_setf( reterr_error, BUS_ERROR_UNIT_INACTIVE, "Live mounting '%s' on '%s' for unit '%s' cannot be scheduled: service not running", src, dst, u->id);`
  - `sd_bus_error_set_errnof` (function, line 5726) `sd_bus_error_set_errnof(reterr_error, r, "Live mounting '%s' on '%s' for unit '%s': failed to install timer: %m", src, dst, u->id);`
  - `available` (function, line 5737) `* resource is available (or the operation failed) once they receive the response. */ r = unit_fork_helper_process_full(u, "(sd-mount-in-ns)", /* into_cgroup= */ false, FORK_ALLOW_DLOPEN, &worker);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 5962) `DEFINE_STRING_TABLE_LOOKUP(service_restart, ServiceRestart);`
  - `STATUS_TEXT_MAX` (macro, line 58) `#define STATUS_TEXT_MAX`
  - `service_spawn` (macro, line 60) `#define service_spawn(...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/utf8.h`, `src/core/dbus-service.h`, `src/core/dbus-unit.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/namespace.h`, `src/core/path.h`, `src/core/service.h`, `src/core/socket.h`, `src/core/transaction.h`, `src/core/unit.h`, `src/include/override/linux/audit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/async.h`, `src/shared/bus-util.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/image-policy.h`, `src/shared/mount-util.h`, `src/shared/open-file.h`, `src/shared/selinux-util.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ServiceFDStore` (struct, line 108)
  - `ServiceExtraFD` (struct, line 119)
  - `Service` (struct, line 124)
  - `ServiceRestart` (enum, line 11)
  - `ServiceType` (enum, line 23)
  - `ServiceExitType` (enum, line 36)
  - `ServiceExecCommand` (enum, line 43)
  - `NotifyState` (enum, line 56)
  - `ServiceResult` (enum, line 67)
  - `ServiceTimeoutFailureMode` (enum, line 83)
  - `ServiceRestartMode` (enum, line 91)
  - `ServiceRefreshOnReload` (enum, line 99)
  - `fd` (type_alias, line 118) `typedef struct ServiceExtraFD { int fd;`
  - `meta` (type_alias, line 123) `typedef struct Service { Unit meta;`
  - `service_timeout_abort_usec` (function, line 261) `static inline usec_t service_timeout_abort_usec(Service *s)`
  - `service_get_notify_access` (function, line 266) `static inline NotifyAccess service_get_notify_access(Service *s)`
  - `service_get_watchdog_usec` (function, line 271) `static inline usec_t service_get_watchdog_usec(Service *s)`
  - `LIST_FIELDS` (function, line 115) `LIST_FIELDS(struct ServiceFDStore, fd_store);`
  - `LIST_HEAD` (function, line 227) `LIST_HEAD(ServiceFDStore, fd_store);`
  - `assert` (function, line 263) `assert(s);`
  - `service_set_socket_fd` (function, line 278) `int service_set_socket_fd(Service *s, int fd, struct Socket *socket, struct SocketPeer *peer, bool selinux_context_net);`
  - `service_release_socket_fd` (function, line 280) `void service_release_socket_fd(Service *s);`
  - `service_determine_exec_selinux_label` (function, line 283) `int service_determine_exec_selinux_label(Service *s, char **ret);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 285) `DECLARE_STRING_TABLE_LOOKUP(service_restart, ServiceRestart);`
  - `service_refresh_on_reload_from_string_many` (function, line 305) `int service_refresh_on_reload_from_string_many(const char *s, ServiceRefreshOnReload *ret);`
  - `service_refresh_on_reload_to_strv` (function, line 306) `int service_refresh_on_reload_to_strv(ServiceRefreshOnReload flags, char ***ret);`
  - `DEFINE_CAST` (function, line 307) `DEFINE_CAST(SERVICE, Service);`
  - `service_deserialize_exec_command` (function, line 311) `int service_deserialize_exec_command(Unit *u, const char *key, const char *value);`
  - `service_vtable` (variable, line 276) `extern const UnitVTable service_vtable;`
  - `SERVICE_REFRESH_ON_RELOAD_DEFAULT` (macro, line 105) `#define SERVICE_REFRESH_ON_RELOAD_DEFAULT`
- Depends on: `src/basic/pidref.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/kill.h`, `src/core/unit.h`, `src/shared/exit-status.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/core/all-units.h`, `src/core/dbus-service.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/varlink-metrics.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-engine.c`, `src/test/test-execute.c`, `src/test/test-job-type.c`, `src/test/test-load-fragment.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-serialize.c`, `src/test/test-watch-pid.c`

## src/core/show-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_show_status` (function, line 24) `int parse_show_status(const char *s, ShowStatus *ret)`
  - `status_vprintf` (function, line 37) `int status_vprintf(const char *status, ShowStatusFlags flags, const char *format, va_list ap)`
  - `status_printf` (function, line 120) `int status_printf(const char *status, ShowStatusFlags flags, const char *format, ...)`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 22) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(show_status, ShowStatus, SHOW_STATUS_YES);`
  - `assert` (function, line 27) `assert(ret);`
  - `va_start` (function, line 126) `va_start(ap, format);`
  - `va_end` (function, line 129) `va_end(ap);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 139) `DEFINE_STRING_TABLE_LOOKUP(status_unit_format, StatusUnitFormat);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/core/show-status.h`, `src/include/override/fcntl.h`

## src/core/show-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ShowStatus` (enum, line 8)
  - `ShowStatusFlags` (enum, line 18)
  - `StatusUnitFormat` (enum, line 23)
  - `show_status_on` (function, line 30) `static inline bool show_status_on(ShowStatus s)`
  - `IN_SET` (function, line 32) `return IN_SET(s, SHOW_STATUS_TEMPORARY, SHOW_STATUS_YES);`
  - `parse_show_status` (function, line 35) `int parse_show_status(const char *s, ShowStatus *ret);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 36) `DECLARE_STRING_TABLE_LOOKUP(status_unit_format, StatusUnitFormat);`
  - `status_vprintf` (function, line 38) `int status_vprintf(const char *status, ShowStatusFlags flags, const char *format, va_list ap) _printf_(3,0);`
  - `status_printf` (function, line 40) `int status_printf(const char *status, ShowStatusFlags flags, const char *format, ...) _printf_(3,4);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/load-fragment.c`, `src/core/manager.h`, `src/core/show-status.c`, `src/test/test-tables.c`

## src/core/slice.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `slice_init` (function, line 22) `static void slice_init(Unit *u)`
  - `slice_set_state` (function, line 32) `static void slice_set_state(Slice *s, SliceState state)`
  - `slice_add_parent_slice` (function, line 50) `static int slice_add_parent_slice(Slice *s)`
  - `slice_add_default_dependencies` (function, line 65) `static int slice_add_default_dependencies(Slice *s)`
  - `slice_verify` (function, line 84) `static int slice_verify(Slice *s)`
  - `slice_load_root_slice` (function, line 108) `static int slice_load_root_slice(Unit *u)`
  - `slice_load_system_slice` (function, line 129) `static int slice_load_system_slice(Unit *u)`
  - `slice_load` (function, line 152) `static int slice_load(Unit *u)`
  - `slice_coldplug` (function, line 196) `static int slice_coldplug(Unit *u)`
  - `slice_dump` (function, line 207) `static void slice_dump(Unit *u, FILE *f, const char *prefix)`
  - `slice_start` (function, line 221) `static int slice_start(Unit *u)`
  - `slice_stop` (function, line 238) `static int slice_stop(Unit *u)`
  - `slice_serialize` (function, line 250) `static int slice_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `slice_deserialize_item` (function, line 261) `static int slice_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `slice_active_state` (function, line 283) `static UnitActiveState slice_active_state(Unit *u)`
  - `slice_sub_state_to_string` (function, line 289) `static const char *slice_sub_state_to_string(Unit *u)`
  - `slice_make_perpetual` (function, line 295) `static int slice_make_perpetual(Manager *m, const char *name, Unit **ret)`
  - `slice_enumerate_perpetual` (function, line 321) `static void slice_enumerate_perpetual(Manager *m)`
  - `slice_can_freeze` (function, line 343) `static bool slice_can_freeze(const Unit *u)`
  - `slice_freezer_action` (function, line 354) `static int slice_freezer_action(Unit *s, FreezerAction action)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 380) `UNIT_FOREACH_DEPENDENCY(member, s, UNIT_ATOM_SLICE_OF)
                if (UNIT_VTABLE(member)->f...`
  - `slice_get_currently_active` (function, line 389) `unsigned slice_get_currently_active(Slice *slice, Unit *ignore, bool with_pending)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 398) `UNIT_FOREACH_DEPENDENCY(member, u, UNIT_ATOM_SLICE_OF)`
  - `slice_concurrency_soft_max_reached` (function, line 412) `bool slice_concurrency_soft_max_reached(Slice *slice, Unit *ignore)`
  - `slice_concurrency_hard_max_reached` (function, line 426) `bool slice_concurrency_hard_max_reached(Slice *slice, Unit *ignore)`
  - `assert` (function, line 25) `assert(u->load_state == UNIT_STUB);`
  - `unit_notify` (function, line 47) `unit_notify(UNIT(s), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `unit_add_dependency_by_name` (function, line 62) `return unit_add_dependency_by_name(u, UNIT_IN_SLICE, a, true, UNIT_DEPENDENCY_IMPLICIT);`
  - `UNIT` (function, line 76) `UNIT(s), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `fprintf` (function, line 214) `fprintf(f, "%sSlice State: %s\n", prefix, slice_state_to_string(s->state));`
  - `cgroup_context_dump` (function, line 218) `cgroup_context_dump(u, f, prefix);`
  - `log_unit_debug` (function, line 279) `log_unit_debug(u, "Unknown serialization key: %s", key);`
  - `slice_state_to_string` (function, line 292) `return slice_state_to_string(s->state);`
  - `unit_add_to_load_queue` (function, line 312) `unit_add_to_load_queue(u);`
  - `unit_add_to_dbus_queue` (function, line 314) `unit_add_to_dbus_queue(u);`
  - `log_unit_warning` (function, line 368) `log_unit_warning(s, "Requested freezer operation is not supported by all children of the slice.");`
  - `unit_cgroup_freezer_action` (function, line 386) `return unit_cgroup_freezer_action(s, action);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/dbus-slice.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/slice.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/shared/serialize.h`

## src/core/slice.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Slice` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct Slice { Unit meta;`
  - `DEFINE_CAST` (function, line 22) `DEFINE_CAST(SLICE, Slice);`
  - `slice_get_currently_active` (function, line 24) `unsigned slice_get_currently_active(Slice *slice, Unit *ignore, bool with_pending);`
  - `slice_concurrency_hard_max_reached` (function, line 26) `bool slice_concurrency_hard_max_reached(Slice *slice, Unit *ignore);`
  - `slice_concurrency_soft_max_reached` (function, line 28) `bool slice_concurrency_soft_max_reached(Slice *slice, Unit *ignore);`
  - `slice_vtable` (variable, line 20) `extern const UnitVTable slice_vtable;`
- Depends on: `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-slice.c`, `src/core/slice.c`, `src/core/transaction.c`, `src/test/test-engine.c`

## src/core/smack-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fdopen_unlocked_at` (function, line 24) `static int fdopen_unlocked_at(int dfd, const char *dir, const char *name, int *status, FILE **ret...`
  - `write_access2_rules` (function, line 49) `static int write_access2_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 81) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_cipso2_rules` (function, line 124) `static int write_cipso2_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 149) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_netlabel_rules` (function, line 186) `static int write_netlabel_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 211) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_onlycap_list` (function, line 245) `static int write_onlycap_list(void)`
  - `mac_smack_setup` (function, line 303) `int mac_smack_setup(bool *loaded_policy)`
  - `log_warning_errno` (function, line 33) `return log_warning_errno(errno, "Failed to open \"%s/%s\": %m", dir, name);`
  - `safe_close` (function, line 41) `safe_close(fd);`
  - `log_error_errno` (function, line 43) `return log_error_errno(r, "Failed to open \"%s/%s\": %m", dir, name);`
  - `assert` (function, line 78) `assert(dfd >= 0);`
  - `RET_GATHER` (function, line 117) `RET_GATHER(r, q);`
  - `log_debug` (function, line 314) `log_debug("Smack is not enabled in the kernel.");`
  - `log_info` (function, line 319) `case 0: log_info("Successfully loaded Smack policies.");`
  - `log_struct_errno` (function, line 384) `default: return log_struct_errno(LOG_EMERG, r, LOG_MESSAGE("Failed to write Smack onlycap list: %m"), LOG_MESSAGE_ID(SD_MESSAGE_SMACK_FAILED_WRITE_STR));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/core/smack-setup.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/systemd/sd-messages.h`

## src/core/smack-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_smack_setup` (function, line 11) `int mac_smack_setup(bool *loaded_policy);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/main.c`, `src/core/smack-setup.c`

## src/core/socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketPeer` (struct, line 56)
  - `n_ref` (type_alias, line 55) `typedef struct SocketPeer { unsigned n_ref;`
  - `SOCKET_STATE_WITH_PROCESS` (function, line 86) `static bool SOCKET_STATE_WITH_PROCESS(SocketState state)`
  - `SOCKET_SERVICE_IS_ACTIVE` (function, line 100) `static bool SOCKET_SERVICE_IS_ACTIVE(Service *s, bool allow_finalize)`
  - `socket_init` (function, line 120) `static void socket_init(Unit *u)`
  - `socket_unwatch_control_pid` (function, line 151) `static void socket_unwatch_control_pid(Socket *s)`
  - `socket_port_close_auxiliary_fds` (function, line 156) `static void socket_port_close_auxiliary_fds(SocketPort *p)`
  - `socket_port_free` (function, line 164) `SocketPort* socket_port_free(SocketPort *p)`
  - `socket_free_ports` (function, line 177) `void socket_free_ports(Socket *s)`
  - `socket_done` (function, line 183) `static void socket_done(Unit *u)`
  - `socket_arm_timer` (function, line 220) `static int socket_arm_timer(Socket *s, bool relative, usec_t usec)`
  - `have_non_accept_socket` (function, line 226) `static bool have_non_accept_socket(Socket *s)`
  - `LIST_FOREACH` (function, line 232) `LIST_FOREACH(port, p, s->ports)`
  - `socket_add_mount_dependencies` (function, line 244) `static int socket_add_mount_dependencies(Socket *s)`
  - `LIST_FOREACH` (function, line 249) `LIST_FOREACH(port, p, s->ports)`
  - `socket_add_device_dependencies` (function, line 268) `static int socket_add_device_dependencies(Socket *s)`
  - `socket_add_default_dependencies` (function, line 280) `static int socket_add_default_dependencies(Socket *s)`
  - `socket_has_exec` (function, line 301) `static bool socket_has_exec(Socket *s)`
  - `socket_add_extras` (function, line 311) `static int socket_add_extras(Socket *s)`
  - `socket_find_symlink_target` (function, line 383) `static const char* socket_find_symlink_target(Socket *s)`
  - `LIST_FOREACH` (function, line 388) `LIST_FOREACH(port, p, s->ports)`
  - `socket_verify` (function, line 416) `static int socket_verify(Socket *s)`
  - `peer_address_hash_func` (function, line 441) `static void peer_address_hash_func(const SocketPeer *s, struct siphash *state)`
  - `peer_address_compare_func` (function, line 456) `static int peer_address_compare_func(const SocketPeer *x, const SocketPeer *y)`
  - `socket_load` (function, line 478) `static int socket_load(Unit *u)`
  - `socket_peer_dup` (function, line 499) `static SocketPeer* socket_peer_dup(const SocketPeer *q)`
  - `socket_peer_free` (function, line 518) `static SocketPeer* socket_peer_free(SocketPeer *p)`
  - `socket_acquire_peer` (function, line 529) `int socket_acquire_peer(Socket *s, int fd, SocketPeer **ret)`
  - `listen_lookup` (function, line 581) `static const char* listen_lookup(int family, int type)`
  - `socket_dump` (function, line 596) `static void socket_dump(Unit *u, FILE *f, const char *prefix)`
  - `LIST_FOREACH` (function, line 779) `LIST_FOREACH(port, p, s->ports)`
  - `instance_from_socket` (function, line 850) `static int instance_from_socket(
                int fd,
                unsigned nr,
           ...`
  - `socket_close_fds` (function, line 971) `static void socket_close_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 974) `LIST_FOREACH(port, p, s->ports)`
  - `socket_apply_socket_options` (function, line 1030) `static void socket_apply_socket_options(Socket *s, SocketPort *p, int fd)`
  - `socket_apply_fifo_options` (function, line 1176) `static void socket_apply_fifo_options(Socket *s, int fd)`
  - `fifo_address_create` (function, line 1193) `static int fifo_address_create(
                const char *path,
                mode_t director...`
  - `special_address_create` (function, line 1253) `static int special_address_create(const char *path, bool writable)`
  - `usbffs_address_create_at` (function, line 1273) `static int usbffs_address_create_at(int dfd, const char *name)`
  - `mq_address_create` (function, line 1294) `static int mq_address_create(
                const char *path,
                mode_t mq_mode,
 ...`
  - `socket_symlink` (function, line 1338) `static int socket_symlink(Socket *s)`
  - `STRV_FOREACH` (function, line 1347) `STRV_FOREACH(linkpath, s->symlinks)`
  - `usbffs_write_descs` (function, line 1367) `static int usbffs_write_descs(int fd, Service *s)`
  - `usbffs_dispatch_eps` (function, line 1383) `static int usbffs_dispatch_eps(SocketPort *p, int dfd)`
  - `FOREACH_ARRAY` (function, line 1398) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `socket_load_service_unit` (function, line 1420) `int socket_load_service_unit(Socket *s, int cfd, Unit **ret)`
  - `socket_determine_selinux_label` (function, line 1469) `static int socket_determine_selinux_label(Socket *s, char **ret)`
  - `socket_address_listen_do` (function, line 1492) `static int socket_address_listen_do(
                Socket *s,
                const SocketAddre...`
  - `fork_needed` (function, line 1523) `static bool fork_needed(const SocketAddress *address, Socket *s)`
  - `socket_address_listen_in_cgroup` (function, line 1544) `static int socket_address_listen_in_cgroup(
                Socket *s,
                const Sock...`
  - `socket_open_fds` (function, line 1657) `static int socket_open_fds(Socket *orig_s)`
  - `LIST_FOREACH` (function, line 1665) `LIST_FOREACH(port, p, s->ports)`
  - `socket_unwatch_fds` (function, line 1775) `static void socket_unwatch_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 1780) `LIST_FOREACH(port, p, s->ports)`
  - `socket_watch_fds` (function, line 1790) `static int socket_watch_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 1795) `LIST_FOREACH(port, p, s->ports)`
  - `socket_check_open` (function, line 1830) `static int socket_check_open(Socket *s)`
  - `LIST_FOREACH` (function, line 1835) `LIST_FOREACH(port, p, s->ports)`
  - `socket_set_state` (function, line 1851) `static void socket_set_state(Socket *s, SocketState state)`
  - `socket_coldplug` (function, line 1895) `static int socket_coldplug(Unit *u)`
  - `socket_spawn` (function, line 1964) `static int socket_spawn(Socket *s, ExecCommand *c, PidRef *ret_pid)`
  - `socket_chown` (function, line 2023) `static int socket_chown(Socket *s, PidRef *ret_pid)`
  - `LIST_FOREACH` (function, line 2069) `LIST_FOREACH(port, p, s->ports)`
  - `socket_enter_dead` (function, line 2105) `static void socket_enter_dead(Socket *s, SocketResult f)`
  - `socket_enter_stop_post` (function, line 2129) `static void socket_enter_stop_post(Socket *s, SocketResult f)`
  - `state_to_kill_operation` (function, line 2154) `static int state_to_kill_operation(Socket *s, SocketState state)`
  - `socket_enter_signal` (function, line 2166) `static void socket_enter_signal(Socket *s, SocketState state, SocketResult f)`
  - `socket_enter_stop_pre` (function, line 2205) `static void socket_enter_stop_pre(Socket *s, SocketResult f)`
  - `flush_ports` (function, line 2230) `static void flush_ports(Socket *s)`
  - `LIST_FOREACH` (function, line 2236) `LIST_FOREACH(port, p, s->ports)`
  - `socket_enter_listening` (function, line 2249) `static void socket_enter_listening(Socket *s)`
  - `socket_enter_start_post` (function, line 2269) `static void socket_enter_start_post(Socket *s)`
  - `socket_enter_start_chown` (function, line 2291) `static void socket_enter_start_chown(Socket *s)`
  - `socket_enter_start_open` (function, line 2315) `static void socket_enter_start_open(Socket *s)`
  - `socket_enter_start_pre` (function, line 2338) `static void socket_enter_start_pre(Socket *s)`
  - `socket_may_defer` (function, line 2363) `static bool socket_may_defer(Socket *s)`
  - `socket_stop_notify` (function, line 2383) `static bool socket_stop_notify(Unit *u)`
  - `socket_enter_deferred` (function, line 2408) `static void socket_enter_deferred(Socket *s)`
  - `socket_enter_running` (function, line 2433) `static void socket_enter_running(Socket *s, int cfd_in)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2471) `UNIT_FOREACH_DEPENDENCY(other, UNIT(s), UNIT_ATOM_TRIGGERS)
                        if (unit_acti...`
  - `socket_run_next` (function, line 2587) `static void socket_run_next(Socket *s)`
  - `socket_start` (function, line 2611) `static int socket_start(Unit *u)`
  - `socket_stop` (function, line 2631) `static int socket_stop(Unit *u)`
  - `socket_serialize` (function, line 2667) `static int socket_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2683) `LIST_FOREACH(port, p, s->ports)`
  - `socket_deserialize_item` (function, line 2721) `static int socket_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2791) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2819) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2847) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2886) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2914) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2941) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `socket_distribute_fds` (function, line 2960) `static void socket_distribute_fds(Unit *u, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2963) `LIST_FOREACH(port, p, s->ports)`
  - `FDSET_FOREACH` (function, line 2972) `FDSET_FOREACH(fd, fds)`
  - `socket_active_state` (function, line 2982) `static UnitActiveState socket_active_state(Unit *u)`
  - `socket_sub_state_to_string` (function, line 2988) `static const char *socket_sub_state_to_string(Unit *u)`
  - `socket_port_to_address` (function, line 2994) `int socket_port_to_address(const SocketPort *p, char **ret)`
  - `socket_port_type_to_string` (function, line 3028) `const char* socket_port_type_to_string(SocketPort *p)`
  - `socket_port_type_from_string` (function, line 3072) `SocketType socket_port_type_from_string(const char *s)`
  - `socket_may_gc` (function, line 3089) `static bool socket_may_gc(Unit *u)`
  - `socket_accept_do` (function, line 3095) `static int socket_accept_do(Socket *s, int fd)`
  - `socket_accept_in_cgroup` (function, line 3109) `static int socket_accept_in_cgroup(Socket *s, SocketPort *p, int fd)`
  - `socket_dispatch_io` (function, line 3184) `static int socket_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `socket_sigchld_event` (function, line 3224) `static void socket_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `socket_dispatch_timer` (function, line 3330) `static int socket_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `socket_collect_fds` (function, line 3409) `int socket_collect_fds(Socket *s, int **ret)`
  - `LIST_FOREACH` (function, line 3417) `LIST_FOREACH(port, p, s->ports)`
  - `LIST_FOREACH` (function, line 3432) `LIST_FOREACH(port, p, s->ports)`
  - `socket_reset_failed` (function, line 3445) `static void socket_reset_failed(Unit *u)`
  - `socket_connection_unref` (function, line 3457) `void socket_connection_unref(Socket *s)`
  - `socket_trigger_notify` (function, line 3471) `static void socket_trigger_notify(Unit *u, Unit *other)`
  - `socket_handoff_timestamp` (function, line 3506) `static void socket_handoff_timestamp(
                Unit *u,
                const struct ucred...`
  - `socket_get_timeout` (function, line 3522) `static int socket_get_timeout(Unit *u, usec_t *timeout)`
  - `socket_fdname` (function, line 3540) `const char* socket_fdname(Socket *s)`
  - `socket_control_pid` (function, line 3555) `static PidRef* socket_control_pid(Unit *u)`
  - `socket_clean` (function, line 3559) `static int socket_clean(Unit *u, ExecCleanMask mask)`
  - `socket_can_clean` (function, line 3602) `static int socket_can_clean(Unit *u, ExecCleanMask *ret)`
  - `socket_test_startable` (function, line 3608) `static int socket_test_startable(Unit *u)`
  - `socket_timestamping_from_string_harder` (function, line 3675) `SocketTimestamping socket_timestamping_from_string_harder(const char *s)`
  - `IN_SET` (function, line 88) `return IN_SET(state, SOCKET_START_PRE, SOCKET_START_CHOWN, SOCKET_START_POST, SOCKET_STOP_PRE, SOCKET_STOP_PRE_SIGTERM, SOCKET_STOP_PRE_SIGKILL, SOCKET_STOP_POST, SOCKET_FINAL_SIGTERM, SOCKET_FINAL_SI`
  - `assert` (function, line 102) `assert(s);`
  - `unit_unwatch_pidref_done` (function, line 154) `unit_unwatch_pidref_done(UNIT(s), &s->control_pid);`
  - `close_many` (function, line 159) `close_many(p->auxiliary_fds, p->n_auxiliary_fds);`
  - `sd_event_source_unref` (function, line 168) `sd_event_source_unref(p->event_source);`
  - `safe_close` (function, line 172) `safe_close(p->fd);`
  - `free` (function, line 173) `free(p->path);`
  - `mfree` (function, line 174) `return mfree(p);`
  - `LIST_CLEAR` (function, line 180) `LIST_CLEAR(port, s->ports, socket_port_free);`
  - `exec_command_free_array` (function, line 196) `exec_command_free_array(s->exec_command, _SOCKET_EXEC_COMMAND_MAX);`
  - `unit_ref_unset` (function, line 201) `unit_ref_unset(&s->service);`
  - `strv_free` (function, line 210) `strv_free(s->symlinks);`
  - `unit_arm_timer` (function, line 223) `return unit_arm_timer(UNIT(s), &s->timer_event_source, relative, usec, socket_dispatch_timer);`
  - `unit_add_node_dependency` (function, line 278) `return unit_add_node_dependency(UNIT(s), t, UNIT_BINDS_TO, UNIT_DEPENDENCY_FILE);`
  - `unit_add_two_dependencies_by_name` (function, line 298) `return unit_add_two_dependencies_by_name(UNIT(s), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `unit_ref_set` (function, line 346) `unit_ref_set(&s->service, u, x);`
  - `assert_not_reached` (function, line 453) `else assert_not_reached();`
  - `memcmp` (function, line 465) `case AF_INET: return memcmp(&x->peer.in.sin_addr, &y->peer.in.sin_addr, sizeof(x->peer.in.sin_addr));`
  - `CMP` (function, line 469) `case AF_VSOCK: return CMP(x->peer.vm.svm_cid, y->peer.vm.svm_cid);`
  - `DEFINE_PRIVATE_HASH_OPS` (function, line 476) `DEFINE_PRIVATE_HASH_OPS(peer_address_hash_ops, SocketPeer, peer_address_hash_func, peer_address_compare_func);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 527) `DEFINE_TRIVIAL_REF_UNREF_FUNC(SocketPeer, socket_peer, socket_peer_free);`
  - `fprintf` (function, line 605) `fprintf(f, "%sSocket State: %s\n" "%sResult: %s\n" "%sClean Result: %s\n" "%sBindIPv6Only: %s\n" "%sBacklog: %u\n" "%sSocketMode: %04o\n" "%sDirectoryMode: %04o\n" "%sKeepAlive: %s\n" "%sNoDelay: %s\n`
  - `exec_context_dump` (function, line 834) `exec_context_dump(&s->exec_context, f, prefix);`
  - `kill_context_dump` (function, line 836) `kill_context_dump(&s->kill_context, f, prefix);`
  - `exec_command_dump_list` (function, line 844) `exec_command_dump_list(s->exec_command[c], f, prefix2);`
  - `cgroup_context_dump` (function, line 847) `cgroup_context_dump(UNIT(s), f, prefix);`
  - `be16toh` (function, line 890) `be16toh(local.in.sin_port), b >> 24, (b >> 16) & 0xFF, (b >> 8) & 0xFF, b & 0xFF, be16toh(remote.in.sin_port));`
  - `IN6_ADDR_TO_STRING` (function, line 920) `IN6_ADDR_TO_STRING(&local.in6.sin6_addr), be16toh(local.in6.sin6_port), IN6_ADDR_TO_STRING(&remote.in6.sin6_addr), be16toh(remote.in6.sin6_port));`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 1016) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(Socket*, socket_close_fds, NULL);`
  - `log_unit_full_errno` (function, line 1022) `log_unit_full_errno( \ UNIT(s), \ ERRNO_IS_NOT_SUPPORTED(_e_) || \ ERRNO_IS_PRIVILEGE(_e_) ? LOG_DEBUG : LOG_WARNING, \ _e_, \ "Failed to set %s socket option, ignoring: %m", \ option);`
  - `mac_selinux_create_file_clear` (function, line 1231) `mac_selinux_create_file_clear();`
  - `TAKE_FD` (function, line 1246) `return TAKE_FD(fd);`
  - `copy_file_fd` (function, line 1380) `return copy_file_fd(s->usb_function_strings, fd, 0);`
  - `manager_load_unit` (function, line 1466) `return manager_load_unit(UNIT(s)->manager, name, NULL, NULL, ret);`
  - `socket_address_listen` (function, line 1500) `return socket_address_listen( address, SOCK_CLOEXEC|SOCK_NONBLOCK, s->backlog, s->bind_ipv6_only, s->bind_to_device, s->reuse_port, s->free_bind, s->transparent, s->directory_mode, s->socket_mode, sel`
  - `log_unit_error_errno` (function, line 1521) `log_unit_error_errno(u, error, fmt, strna(_t));`
  - `exec_needs_network_namespace` (function, line 1541) `return exec_needs_network_namespace(&s->exec_context);`
  - `_exit` (function, line 1620) `_exit(EXIT_NETWORK);`
  - `log_unit_error` (function, line 1623) `log_unit_error(UNIT(s), "Network namespace path configured but network namespaces not supported.");`
  - `log_unit_warning` (function, line 1626) `log_unit_warning(UNIT(s), "PrivateNetwork=yes is configured, but the kernel does not support network namespaces, ignoring.");`
  - `log_address_error_errno` (function, line 1631) `log_address_error_errno(UNIT(s), address, fd, "Failed to create listening socket (%s): %m");`
  - `TAKE_PTR` (function, line 1771) `TAKE_PTR(s);`
  - `log_unit_warning_errno` (function, line 1818) `fail: log_unit_warning_errno(UNIT(s), r, "Failed to watch listening fds: %m");`
  - `unit_notify` (function, line 1892) `unit_notify(UNIT(s), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `_cleanup_` (function, line 1966) `_cleanup_(exec_params_shallow_clear) ExecParameters exec_params = EXEC_PARAMETERS_INIT( EXEC_APPLY_SANDBOXING|EXEC_APPLY_CHROOT|EXEC_APPLY_TTY_STDIN);`
  - `unit_log_failure` (function, line 2114) `else unit_log_failure(UNIT(s), socket_result_to_string(s->result));`
  - `unit_warn_leftover_processes` (function, line 2116) `unit_warn_leftover_processes(UNIT(s), /* start= */ false);`
  - `unit_destroy_runtime_data` (function, line 2122) `unit_destroy_runtime_data(UNIT(s), &s->exec_context, /* destroy_runtime_dir= */ true);`
  - `unit_unref_uid_gid` (function, line 2124) `unit_unref_uid_gid(UNIT(s), true);`
  - `log_unit_debug` (function, line 2256) `log_unit_debug(UNIT(s), "Flushing socket before listening.");`
  - `unit_add_to_stop_notify_queue` (function, line 2427) `unit_add_to_stop_notify_queue(UNIT(s));`
  - `service_release_socket_fd` (function, line 2565) `service_release_socket_fd(SERVICE(service));`
  - `unit_add_to_dbus_queue` (function, line 2570) `unit_add_to_dbus_queue(UNIT(s));`
  - `exec_command_reset_status_list_array` (function, line 2623) `exec_command_reset_status_list_array(s->exec_command, _SOCKET_EXEC_COMMAND_MAX);`
  - `deserialize_ratelimit` (function, line 2954) `deserialize_ratelimit(&s->trigger_limit, key, value);`
  - `socket_state_to_string` (function, line 2991) `return socket_state_to_string(s->state);`
  - `pidref_done` (function, line 3233) `pidref_done(&s->control_pid);`
  - `exec_status_exit` (function, line 3248) `exec_status_exit(&s->control_command->exec_status, &s->exec_context, pid, code, status);`
  - `unit_log_process_exit` (function, line 3253) `unit_log_process_exit( u, "Control process", socket_exec_command_to_string(s->control_command_id), f == SOCKET_SUCCESS, code, status);`
  - `exec_status_handoff` (function, line 3518) `exec_status_handoff(&s->control_command->exec_status, ucred, ts);`
  - `exec_context_get_clean_mask` (function, line 3605) `return exec_context_get_clean_mask(&s->exec_context, ret);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 3651) `DEFINE_STRING_TABLE_LOOKUP(socket_exec_command, SocketExecCommand);`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 3706) `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(socket_defer_trigger, SocketDeferTrigger, SOCKET_DEFER_YES);`
  - `log_socket_option_errno` (macro, line 1018) `#define log_socket_option_errno(s, e, option)`
  - `log_address_error_errno` (macro, line 1515) `#define log_address_error_errno(u, address, error, fmt)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/in-addr-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/recurse-dir.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/core/dbus-socket.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/service.h`, `src/core/socket.h`, `src/core/unit.h`, `src/include/override/fcntl.h`, `src/include/override/linux/sctp.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bpf-program.h`, `src/shared/copy.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/ip-protocol-list.h`, `src/shared/mkdir-label.h`, `src/shared/selinux-util.h`, `src/shared/serialize.h`, `src/shared/smack-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-bus.h`

## src/core/socket.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketPort` (struct, line 47)
  - `Socket` (struct, line 78)
  - `SocketExecCommand` (enum, line 13)
  - `SocketType` (enum, line 23)
  - `SocketResult` (enum, line 33)
  - `SocketTimestamping` (enum, line 62)
  - `SocketDeferTrigger` (enum, line 70)
  - `meta` (type_alias, line 77) `typedef struct Socket { Unit meta;`
  - `LIST_FIELDS` (function, line 58) `LIST_FIELDS(struct SocketPort, port);`
  - `LIST_HEAD` (function, line 80) `LIST_HEAD(SocketPort, ports);`
  - `socket_peer_ref` (function, line 181) `SocketPeer *socket_peer_ref(SocketPeer *p);`
  - `socket_peer_unref` (function, line 183) `SocketPeer *socket_peer_unref(SocketPeer *p);`
  - `socket_acquire_peer` (function, line 184) `int socket_acquire_peer(Socket *s, int fd, SocketPeer **ret);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 185) `DEFINE_TRIVIAL_CLEANUP_FUNC(SocketPeer*, socket_peer_unref);`
  - `socket_collect_fds` (function, line 189) `int socket_collect_fds(Socket *s, int **ret);`
  - `socket_connection_unref` (function, line 192) `void socket_connection_unref(Socket *s);`
  - `socket_port_free` (function, line 193) `SocketPort* socket_port_free(SocketPort *p);`
  - `socket_free_ports` (function, line 196) `void socket_free_ports(Socket *s);`
  - `socket_port_to_address` (function, line 198) `int socket_port_to_address(const SocketPort *p, char **ret);`
  - `socket_load_service_unit` (function, line 200) `int socket_load_service_unit(Socket *s, int cfd, Unit **ret);`
  - `socket_fdname` (function, line 202) `const char* socket_fdname(Socket *s);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 206) `DECLARE_STRING_TABLE_LOOKUP(socket_exec_command, SocketExecCommand);`
  - `DEFINE_CAST` (function, line 218) `DEFINE_CAST(SOCKET, Socket);`
  - `socket_vtable` (variable, line 204) `extern const UnitVTable socket_vtable;`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/unit.h`, `src/shared/socket-label.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-socket.c`, `src/core/service.c`, `src/core/socket.c`

## src/core/swap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SWAP_STATE_WITH_PROCESS` (function, line 50) `static bool SWAP_STATE_WITH_PROCESS(SwapState state)`
  - `swap_active_state` (function, line 60) `static UnitActiveState swap_active_state(Unit *u)`
  - `swap_sub_state_to_string` (function, line 66) `static const char *swap_sub_state_to_string(Unit *u)`
  - `swap_may_gc` (function, line 72) `static bool swap_may_gc(Unit *u)`
  - `swap_is_extrinsic` (function, line 81) `static bool swap_is_extrinsic(Unit *u)`
  - `swap_unset_proc_swaps` (function, line 87) `static void swap_unset_proc_swaps(Swap *s)`
  - `swap_set_devnode` (function, line 97) `static int swap_set_devnode(Swap *s, const char *devnode)`
  - `swap_init` (function, line 136) `static void swap_init(Unit *u)`
  - `swap_unwatch_control_pid` (function, line 152) `static void swap_unwatch_control_pid(Swap *s)`
  - `swap_done` (function, line 157) `static void swap_done(Unit *u)`
  - `swap_arm_timer` (function, line 177) `static int swap_arm_timer(Swap *s, bool relative, usec_t usec)`
  - `swap_get_parameters` (function, line 183) `static SwapParameters* swap_get_parameters(Swap *s)`
  - `swap_add_device_dependencies` (function, line 195) `static int swap_add_device_dependencies(Swap *s)`
  - `swap_add_default_dependencies` (function, line 224) `static int swap_add_default_dependencies(Swap *s)`
  - `swap_verify` (function, line 247) `static int swap_verify(Swap *s)`
  - `swap_load_devnode` (function, line 264) `static int swap_load_devnode(Swap *s)`
  - `swap_add_extras` (function, line 284) `static int swap_add_extras(Swap *s)`
  - `swap_load` (function, line 346) `static int swap_load(Unit *u)`
  - `swap_setup_unit` (function, line 369) `static int swap_setup_unit(
                Manager *m,
                const char *what,
       ...`
  - `swap_process_new` (function, line 445) `static void swap_process_new(Manager *m, const char *device, int prio, bool set_flags)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 472) `FOREACH_DEVICE_DEVLINK(d, devlink)`
  - `swap_set_state` (function, line 489) `static void swap_set_state(Swap *s, SwapState state)`
  - `swap_coldplug` (function, line 522) `static int swap_coldplug(Unit *u)`
  - `swap_dump` (function, line 557) `static void swap_dump(Unit *u, FILE *f, const char *prefix)`
  - `swap_spawn` (function, line 624) `static int swap_spawn(Swap *s, ExecCommand *c, PidRef *ret_pid)`
  - `swap_enter_dead` (function, line 667) `static void swap_enter_dead(Swap *s, SwapResult f)`
  - `swap_enter_active` (function, line 685) `static void swap_enter_active(Swap *s, SwapResult f)`
  - `swap_enter_dead_or_active` (function, line 694) `static void swap_enter_dead_or_active(Swap *s, SwapResult f)`
  - `state_to_kill_operation` (function, line 707) `static int state_to_kill_operation(Swap *s, SwapState state)`
  - `swap_enter_signal` (function, line 718) `static void swap_enter_signal(Swap *s, SwapState state, SwapResult f)`
  - `swap_enter_activating` (function, line 751) `static void swap_enter_activating(Swap *s)`
  - `swap_enter_deactivating` (function, line 819) `static void swap_enter_deactivating(Swap *s)`
  - `swap_cycle_clear` (function, line 851) `static void swap_cycle_clear(Swap *s)`
  - `swap_start` (function, line 861) `static int swap_start(Unit *u)`
  - `swap_stop` (function, line 887) `static int swap_stop(Unit *u)`
  - `swap_serialize` (function, line 921) `static int swap_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `swap_deserialize_item` (function, line 937) `static int swap_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `swap_sigchld_event` (function, line 979) `static void swap_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `swap_dispatch_timer` (function, line 1055) `static int swap_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `swap_load_proc_swaps` (function, line 1104) `static int swap_load_proc_swaps(Manager *m, bool set_flags)`
  - `swap_process_proc_swaps` (function, line 1142) `static int swap_process_proc_swaps(Manager *m)`
  - `LIST_FOREACH` (function, line 1151) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_SWAP])`
  - `LIST_FOREACH` (function, line 1163) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_SWAP])`
  - `swap_dispatch_io` (function, line 1218) `static int swap_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `swap_following` (function, line 1226) `static Unit* swap_following(Unit *u)`
  - `LIST_FOREACH_BACKWARDS` (function, line 1250) `LIST_FOREACH_BACKWARDS(same_devnode, other, s->same_devnode_prev)`
  - `swap_following_set` (function, line 1261) `static int swap_following_set(Unit *u, Set **ret)`
  - `LIST_FOREACH_OTHERS` (function, line 1277) `LIST_FOREACH_OTHERS(same_devnode, other, s)`
  - `swap_shutdown` (function, line 1287) `static void swap_shutdown(Manager *m)`
  - `swap_enumerate` (function, line 1295) `static void swap_enumerate(Manager *m)`
  - `swap_process_device_new` (function, line 1339) `int swap_process_device_new(Manager *m, sd_device *dev)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 1361) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `swap_process_device_remove` (function, line 1382) `int swap_process_device_remove(Manager *m, sd_device *dev)`
  - `swap_reset_failed` (function, line 1398) `static void swap_reset_failed(Unit *u)`
  - `swap_handoff_timestamp` (function, line 1408) `static void swap_handoff_timestamp(
                Unit *u,
                const struct ucred *...`
  - `swap_get_timeout` (function, line 1424) `static int swap_get_timeout(Unit *u, usec_t *timeout)`
  - `swap_supported` (function, line 1442) `static bool swap_supported(void)`
  - `swap_control_pid` (function, line 1457) `static PidRef* swap_control_pid(Unit *u)`
  - `swap_clean` (function, line 1461) `static int swap_clean(Unit *u, ExecCleanMask mask)`
  - `swap_can_clean` (function, line 1504) `static int swap_can_clean(Unit *u, ExecCleanMask *ret)`
  - `swap_test_startable` (function, line 1510) `static int swap_test_startable(Unit *u)`
  - `swap_get_priority` (function, line 1527) `int swap_get_priority(const Swap *s)`
  - `swap_get_options` (function, line 1539) `const char* swap_get_options(const Swap *s)`
  - `IN_SET` (function, line 52) `return IN_SET(state, SWAP_ACTIVATING, SWAP_ACTIVATING_DONE, SWAP_DEACTIVATING, SWAP_DEACTIVATING_SIGTERM, SWAP_DEACTIVATING_SIGKILL, SWAP_CLEANING);`
  - `assert` (function, line 62) `assert(u);`
  - `swap_state_to_string` (function, line 69) `return swap_state_to_string(SWAP(u)->state);`
  - `MANAGER_IS_USER` (function, line 84) `return MANAGER_IS_USER(u->manager);`
  - `LIST_REMOVE` (function, line 113) `LIST_REMOVE(same_devnode, first, s);`
  - `hashmap_remove` (function, line 117) `else hashmap_remove(swaps, s->devnode);`
  - `LIST_PREPEND` (function, line 129) `LIST_PREPEND(same_devnode, first, s);`
  - `hashmap_replace` (function, line 130) `return hashmap_replace(swaps, first->devnode, first);`
  - `unit_unwatch_pidref_done` (function, line 155) `unit_unwatch_pidref_done(UNIT(s), &s->control_pid);`
  - `exec_command_done_array` (function, line 169) `exec_command_done_array(s->exec_command, _SWAP_EXEC_COMMAND_MAX);`
  - `unit_arm_timer` (function, line 180) `return unit_arm_timer(UNIT(s), &s->timer_event_source, relative, usec, swap_dispatch_timer);`
  - `unit_add_blockdev_dependency` (function, line 216) `return unit_add_blockdev_dependency(UNIT(s), p->what, mask);`
  - `unit_add_dependency_by_name` (function, line 222) `return unit_add_dependency_by_name(UNIT(s), UNIT_AFTER, SPECIAL_REMOUNT_FS_SERVICE, true, mask);`
  - `unit_add_two_dependencies_by_name` (function, line 244) `return unit_add_two_dependencies_by_name(UNIT(s), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_UMOUNT_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `log_unit_full_errno` (function, line 277) `log_unit_full_errno(UNIT(s), r == -ENOENT ? LOG_DEBUG : LOG_WARNING, r, "Failed to get device node for swap %s: %m", s->what);`
  - `path_simplify` (function, line 307) `path_simplify(s->what);`
  - `unit_add_to_load_queue` (function, line 427) `unit_add_to_load_queue(u);`
  - `unit_add_to_dbus_queue` (function, line 439) `unit_add_to_dbus_queue(u);`
  - `TAKE_PTR` (function, line 441) `TAKE_PTR(new_unit);`
  - `unit_notify` (function, line 510) `unit_notify(UNIT(s), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `fprintf` (function, line 574) `fprintf(f, "%sSwap State: %s\n" "%sResult: %s\n" "%sClean Result: %s\n" "%sWhat: %s\n" "%sFrom /proc/swaps: %s\n" "%sFrom fragment: %s\n" "%sExtrinsic: %s\n", prefix, swap_state_to_string(s->state), p`
  - `exec_context_dump` (function, line 609) `exec_context_dump(&s->exec_context, f, prefix);`
  - `kill_context_dump` (function, line 611) `kill_context_dump(&s->kill_context, f, prefix);`
  - `cgroup_context_dump` (function, line 612) `cgroup_context_dump(UNIT(s), f, prefix);`
  - `exec_command_dump` (function, line 620) `exec_command_dump(s->exec_command + c, f, prefix2);`
  - `_cleanup_` (function, line 626) `_cleanup_(exec_params_shallow_clear) ExecParameters exec_params = EXEC_PARAMETERS_INIT( EXEC_APPLY_SANDBOXING|EXEC_APPLY_CHROOT|EXEC_APPLY_TTY_STDIN);`
  - `unit_log_result` (function, line 673) `unit_log_result(UNIT(s), s->result == SWAP_SUCCESS, swap_result_to_string(s->result));`
  - `unit_warn_leftover_processes` (function, line 675) `unit_warn_leftover_processes(UNIT(s), /* start= */ false);`
  - `unit_destroy_runtime_data` (function, line 680) `unit_destroy_runtime_data(UNIT(s), &s->exec_context, /* destroy_runtime_dir= */ true);`
  - `unit_unref_uid_gid` (function, line 682) `unit_unref_uid_gid(UNIT(s), true);`
  - `log_unit_warning_errno` (function, line 729) `log_unit_warning_errno(UNIT(s), r, "Failed to kill processes: %m");`
  - `exec_command_reset_status_array` (function, line 856) `exec_command_reset_status_array(s->exec_command, _SWAP_EXEC_COMMAND_MAX);`
  - `assert_not_reached` (function, line 916) `default: assert_not_reached();`
  - `log_unit_debug` (function, line 975) `log_unit_debug(u, "Unknown serialization key: %s", key);`
  - `pidref_done` (function, line 992) `pidref_done(&s->control_pid);`
  - `exec_status_exit` (function, line 1010) `exec_status_exit(&s->control_command->exec_status, &s->exec_context, pid, code, status);`
  - `unit_log_process_exit` (function, line 1015) `unit_log_process_exit( u, "Swap process", swap_exec_command_to_string(s->control_command_id), f == SWAP_SUCCESS, code, status);`
  - `log_unit_warning` (function, line 1062) `case SWAP_ACTIVATING: case SWAP_ACTIVATING_DONE: log_unit_warning(UNIT(s), "Activation timed out. Stopping.");`
  - `rewind` (function, line 1107) `rewind(m->proc_swaps);`
  - `log_warning` (function, line 1126) `log_warning("Failed to parse /proc/swaps:%u, skipping.", i);`
  - `device_found_node` (function, line 1134) `device_found_node(m, d, DEVICE_FOUND_SWAP, DEVICE_FOUND_SWAP);`
  - `manager_dispatch_load_queue` (function, line 1161) `manager_dispatch_load_queue(m);`
  - `UNIT` (function, line 1259) `return UNIT(first);`
  - `log_warning_errno` (function, line 1306) `else log_warning_errno(errno, "Failed to open %s, ignoring: %m", "/proc/swaps");`
  - `log_error_errno` (function, line 1314) `log_error_errno(r, "Failed to watch /proc/swaps: %m");`
  - `log_debug_errno` (function, line 1354) `log_debug_errno(r, "Cannot convert device name '%s' to unit name, ignoring: %m", dn);`
  - `exec_status_handoff` (function, line 1420) `exec_status_handoff(&s->control_command->exec_status, ucred, ts);`
  - `exec_context_get_clean_mask` (function, line 1507) `return exec_context_get_clean_mask(&s->exec_context, ret);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1553) `DEFINE_STRING_TABLE_LOOKUP(swap_exec_command, SwapExecCommand);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/virt.h`, `src/core/dbus-swap.h`, `src/core/dbus-unit.h`, `src/core/device.h`, `src/core/manager.h`, `src/core/swap.h`, `src/core/unit.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/exit-status.h`, `src/shared/fstab-util.h`, `src/shared/serialize.h`, `src/systemd/sd-device.h`

## src/core/swap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SwapParameters` (struct, line 33)
  - `Swap` (struct, line 40)
  - `SwapExecCommand` (enum, line 14)
  - `SwapResult` (enum, line 21)
  - `meta` (type_alias, line 39) `typedef struct Swap { Unit meta;`
  - `LIST_FIELDS` (function, line 85) `LIST_FIELDS(struct Swap, same_devnode);`
  - `swap_process_device_new` (function, line 90) `int swap_process_device_new(Manager *m, sd_device *dev);`
  - `swap_process_device_remove` (function, line 92) `int swap_process_device_remove(Manager *m, sd_device *dev);`
  - `swap_get_priority` (function, line 93) `int swap_get_priority(const Swap *s);`
  - `swap_get_options` (function, line 95) `const char* swap_get_options(const Swap *s);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 96) `DECLARE_STRING_TABLE_LOOKUP(swap_exec_command, SwapExecCommand);`
  - `DEFINE_CAST` (function, line 100) `DEFINE_CAST(SWAP, Swap);`
  - `swap_vtable` (variable, line 88) `extern const UnitVTable swap_vtable;`
- Depends on: `src/basic/pidref.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-swap.c`, `src/core/device.c`, `src/core/swap.c`, `src/shutdown/detach-swap.c`, `src/test/test-tables.c`

## src/core/taint.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `short_uid_gid_range` (function, line 18) `static int short_uid_gid_range(UIDRangeUsernsMode mode)`
  - `taint_strv` (function, line 34) `char** taint_strv(void)`
  - `taint_string` (function, line 84) `char* taint_string(void)`
  - `assert_se` (function, line 63) `assert_se(uname(&uts) >= 0);`
  - `assert` (function, line 79) `assert(n < ELEMENTSOF(stage) - 1);`
  - `strv_copy` (function, line 81) `return strv_copy((char *const *) stage);`
  - `strv_join` (function, line 91) `return strv_join(taints, ":");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/uid-range.h`, `src/core/taint.h`, `src/shared/clock-util.h`

## src/core/taint.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `taint_strv` (function, line 3) `char** taint_strv(void);`
  - `taint_string` (function, line 5) `char* taint_string(void);`
- Imported by: `src/core/dbus-manager.c`, `src/core/manager.c`, `src/core/taint.c`, `src/core/varlink-manager.c`, `src/test/test-taint.c`

## src/core/target.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `target_set_state` (function, line 16) `static void target_set_state(Target *t, TargetState state)`
  - `target_add_default_dependencies` (function, line 34) `static int target_add_default_dependencies(Target *t)`
  - `FOREACH_ARRAY` (function, line 56) `FOREACH_ARRAY(i, others, n_others)`
  - `target_load` (function, line 69) `static int target_load(Unit *u)`
  - `target_coldplug` (function, line 84) `static int target_coldplug(Unit *u)`
  - `target_dump` (function, line 95) `static void target_dump(Unit *u, FILE *f, const char *prefix)`
  - `target_start` (function, line 106) `static int target_start(Unit *u)`
  - `target_stop` (function, line 120) `static int target_stop(Unit *u)`
  - `target_serialize` (function, line 129) `static int target_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `target_deserialize_item` (function, line 139) `static int target_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `target_active_state` (function, line 161) `static UnitActiveState target_active_state(Unit *u)`
  - `target_sub_state_to_string` (function, line 167) `static const char *target_sub_state_to_string(Unit *u)`
  - `assert` (function, line 19) `assert(t);`
  - `unit_notify` (function, line 31) `unit_notify(UNIT(t), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `unit_add_two_dependencies_by_name` (function, line 67) `return unit_add_two_dependencies_by_name(UNIT(t), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `fprintf` (function, line 101) `fprintf(f, "%sTarget State: %s\n", prefix, target_state_to_string(t->state));`
  - `log_unit_debug` (function, line 157) `log_unit_debug(u, "Unknown serialization key: %s", key);`
  - `target_state_to_string` (function, line 170) `return target_state_to_string(t->state);`
- Depends on: `src/basic/special.h`, `src/basic/string-util.h`, `src/core/dbus-unit.h`, `src/core/target.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/shared/serialize.h`

## src/core/target.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Target` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Target { Unit meta;`
  - `DEFINE_CAST` (function, line 14) `DEFINE_CAST(TARGET, Target);`
  - `target_vtable` (variable, line 12) `extern const UnitVTable target_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/target.c`

## src/core/timer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `timer_init` (function, line 37) `static void timer_init(Unit *u)`
  - `timer_free_values` (function, line 48) `void timer_free_values(Timer *t)`
  - `timer_done` (function, line 59) `static void timer_done(Unit *u)`
  - `timer_verify` (function, line 70) `static int timer_verify(Timer *t)`
  - `timer_add_default_dependencies` (function, line 80) `static int timer_add_default_dependencies(Timer *t)`
  - `LIST_FOREACH` (function, line 97) `LIST_FOREACH(value, v, t->values)`
  - `FOREACH_STRING` (function, line 101) `FOREACH_STRING(target, SPECIAL_TIME_SYNC_TARGET, SPECIAL_TIME_SET_TARGET)`
  - `timer_add_trigger_dependencies` (function, line 114) `static int timer_add_trigger_dependencies(Timer *t)`
  - `timer_setup_persistent` (function, line 130) `static int timer_setup_persistent(Timer *t)`
  - `timer_get_fixed_delay_hash` (function, line 170) `static uint64_t timer_get_fixed_delay_hash(Timer *t)`
  - `timer_load` (function, line 200) `static int timer_load(Unit *u)`
  - `timer_dump` (function, line 229) `static void timer_dump(Unit *u, FILE *f, const char *prefix)`
  - `LIST_FOREACH` (function, line 262) `LIST_FOREACH(value, v, t->values)
                if (v->base == TIMER_CALENDAR)`
  - `timer_set_state` (function, line 281) `static void timer_set_state(Timer *t, TimerState state)`
  - `timer_coldplug` (function, line 307) `static int timer_coldplug(Unit *u)`
  - `timer_enter_dead` (function, line 323) `static void timer_enter_dead(Timer *t, TimerResult f)`
  - `timer_enter_elapsed` (function, line 333) `static void timer_enter_elapsed(Timer *t, bool leave_around)`
  - `add_random_delay` (function, line 350) `static void add_random_delay(Timer *t, usec_t *v)`
  - `timer_enter_waiting` (function, line 371) `static void timer_enter_waiting(Timer *t, bool time_change)`
  - `LIST_FOREACH` (function, line 389) `LIST_FOREACH(value, v, t->values)`
  - `timer_enter_running` (function, line 618) `static void timer_enter_running(Timer *t)`
  - `timer_start` (function, line 664) `static int timer_start(Unit *u)`
  - `timer_stop` (function, line 705) `static int timer_stop(Unit *u)`
  - `timer_serialize` (function, line 714) `static int timer_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `timer_deserialize_item` (function, line 732) `static int timer_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `timer_active_state` (function, line 767) `static UnitActiveState timer_active_state(Unit *u)`
  - `timer_sub_state_to_string` (function, line 773) `static const char *timer_sub_state_to_string(Unit *u)`
  - `timer_dispatch` (function, line 779) `static int timer_dispatch(sd_event_source *s, uint64_t usec, void *userdata)`
  - `timer_trigger_notify` (function, line 790) `static void timer_trigger_notify(Unit *u, Unit *other)`
  - `timer_reset_failed` (function, line 829) `static void timer_reset_failed(Unit *u)`
  - `timer_time_change` (function, line 838) `static void timer_time_change(Unit *u)`
  - `timer_timezone_change` (function, line 862) `static void timer_timezone_change(Unit *u)`
  - `timer_clean` (function, line 877) `static int timer_clean(Unit *u, ExecCleanMask mask)`
  - `timer_can_clean` (function, line 902) `static int timer_can_clean(Unit *u, ExecCleanMask *ret)`
  - `timer_test_startable` (function, line 911) `static int timer_test_startable(Unit *u)`
  - `activation_details_timer_serialize` (function, line 928) `static void activation_details_timer_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_timer_deserialize` (function, line 937) `static int activation_details_timer_deserialize(const char *key, const char *value, ActivationDet...`
  - `activation_details_timer_append_env` (function, line 960) `static int activation_details_timer_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_timer_append_pair` (function, line 981) `static int activation_details_timer_append_pair(const ActivationDetails *details, char ***strv)`
  - `timer_next_elapse_monotonic` (function, line 1010) `uint64_t timer_next_elapse_monotonic(const Timer *t)`
  - `timer_base_to_usec_string` (function, line 1028) `char* timer_base_to_usec_string(TimerBase i)`
  - `assert` (function, line 40) `assert(u->load_state == UNIT_STUB);`
  - `calendar_spec_free` (function, line 55) `calendar_spec_free(v->calendar_spec);`
  - `free` (function, line 56) `free(v);`
  - `unit_add_two_dependencies_by_name` (function, line 111) `return unit_add_two_dependencies_by_name(UNIT(t), UNIT_BEFORE, UNIT_CONFLICTS, SPECIAL_SHUTDOWN_TARGET, true, UNIT_DEPENDENCY_DEFAULT);`
  - `unit_add_two_dependencies` (function, line 127) `return unit_add_two_dependencies(UNIT(t), UNIT_BEFORE, UNIT_TRIGGERS, x, true, UNIT_DEPENDENCY_IMPLICIT);`
  - `free_and_replace` (function, line 167) `return free_and_replace(t->stamp_path, stamp_path);`
  - `log_unit_debug_errno` (function, line 187) `log_unit_debug_errno(UNIT(t), r, "Failed to get machine ID for the fixed delay calculation, proceeding with 0: %m");`
  - `siphash24_init` (function, line 191) `siphash24_init(&state, hash_key);`
  - `siphash24_compress_typesafe` (function, line 193) `siphash24_compress_typesafe(machine_id, &state);`
  - `siphash24_compress_boolean` (function, line 194) `siphash24_compress_boolean(MANAGER_IS_SYSTEM(UNIT(t)->manager), &state);`
  - `siphash24_compress_string` (function, line 196) `siphash24_compress_string(UNIT(t)->id, &state);`
  - `siphash24_finalize` (function, line 197) `return siphash24_finalize(&state);`
  - `fprintf` (function, line 238) `fprintf(f, "%sTimer State: %s\n" "%sResult: %s\n" "%sUnit: %s\n" "%sPersistent: %s\n" "%sWakeSystem: %s\n" "%sAccuracy: %s\n" "%sRemainAfterElapse: %s\n" "%sFixedRandomDelay: %s\n" "%sOnClockChange: %`
  - `unit_notify` (function, line 302) `unit_notify(UNIT(t), state_translation_table[old_state], state_translation_table[state], /* reload_success= */ true);`
  - `unit_log_result` (function, line 329) `unit_log_result(UNIT(t), t->result == TIMER_SUCCESS, timer_result_to_string(t->result));`
  - `log_unit_debug` (function, line 368) `log_unit_debug(UNIT(t), "Adding %s random time.", FORMAT_TIMESPAN(add, 0));`
  - `log_unit_error` (function, line 383) `log_unit_error(UNIT(t), "Unit to trigger vanished.");`
  - `triple_timestamp_now` (function, line 386) `triple_timestamp_now(&ts);`
  - `assert_not_reached` (function, line 496) `default: assert_not_reached();`
  - `log_unit_warning_errno` (function, line 539) `log_unit_warning_errno(UNIT(t), r, "Failed to reschedule monotonic event source: %m");`
  - `UNIT` (function, line 550) `UNIT(t)->manager->event, &t->monotonic_event_source, t->wake_system ? CLOCK_BOOTTIME_ALARM : CLOCK_MONOTONIC, t->next_elapse_monotonic_or_boottime, t->accuracy_usec, timer_dispatch, t);`
  - `log_oom` (function, line 640) `log_oom();`
  - `log_unit_warning` (function, line 646) `log_unit_warning(UNIT(t), "Failed to queue unit startup job: %s", bus_error_message(&error, r));`
  - `dual_timestamp_now` (function, line 649) `dual_timestamp_now(&t->last_trigger);`
  - `job_set_activation_details` (function, line 652) `job_set_activation_details(job, details);`
  - `timer_state_to_string` (function, line 776) `return timer_state_to_string(t->state);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1026) `DEFINE_STRING_TABLE_LOOKUP(timer_base, TimerBase);`
  - `memcpy` (function, line 1042) `memcpy(buf, s, l-3);`
  - `TAKE_PTR` (function, line 1050) `return TAKE_PTR(buf);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fs-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/core/dbus-timer.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/timer.h`, `src/core/unit.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/calendarspec.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/timer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TimerValue` (struct, line 18)
  - `Timer` (struct, line 37)
  - `ActivationDetailsTimer` (struct, line 67)
  - `TimerBase` (enum, line 7)
  - `TimerResult` (enum, line 29)
  - `base` (type_alias, line 17) `typedef struct TimerValue { TimerBase base;`
  - `meta` (type_alias, line 36) `typedef struct Timer { Unit meta;`
  - `meta` (type_alias, line 66) `typedef struct ActivationDetailsTimer { ActivationDetails meta;`
  - `LIST_FIELDS` (function, line 25) `LIST_FIELDS(struct TimerValue, value);`
  - `LIST_HEAD` (function, line 43) `LIST_HEAD(TimerValue, values);`
  - `timer_next_elapse_monotonic` (function, line 73) `uint64_t timer_next_elapse_monotonic(const Timer *t);`
  - `timer_free_values` (function, line 75) `void timer_free_values(Timer *t);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 80) `DECLARE_STRING_TABLE_LOOKUP(timer_base, TimerBase);`
  - `timer_base_to_usec_string` (function, line 82) `char* timer_base_to_usec_string(TimerBase i);`
  - `DEFINE_CAST` (function, line 86) `DEFINE_CAST(TIMER, Timer);`
  - `timer_vtable` (variable, line 77) `extern const UnitVTable timer_vtable;`
  - `activation_details_timer_vtable` (variable, line 79) `extern const ActivationDetailsVTable activation_details_timer_vtable;`
  - `TIMER_MONOTONIC_CLOCK` (macro, line 71) `#define TIMER_MONOTONIC_CLOCK(t)`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-timer.c`, `src/core/timer.c`, `src/test/test-tables.c`

## src/core/transaction.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `transaction_delete_job` (function, line 23) `static void transaction_delete_job(Transaction *tr, Job *j, bool delete_dependencies)`
  - `transaction_delete_unit` (function, line 34) `static void transaction_delete_unit(Transaction *tr, Unit *u)`
  - `transaction_abort` (function, line 43) `static void transaction_abort(Transaction *tr)`
  - `transaction_find_jobs_that_matter_to_anchor` (function, line 54) `static void transaction_find_jobs_that_matter_to_anchor(Job *j, unsigned generation)`
  - `LIST_FOREACH` (function, line 64) `LIST_FOREACH(subject, l, j->subject_list)`
  - `transaction_merge_and_delete_job` (function, line 78) `static void transaction_merge_and_delete_job(Transaction *tr, Job *j, Job *other, JobType t)`
  - `LIST_FOREACH` (function, line 96) `LIST_FOREACH(subject, l, other->subject_list)`
  - `LIST_FOREACH` (function, line 112) `LIST_FOREACH(object, l, other->object_list)`
  - `job_is_conflicted_by` (function, line 131) `static bool job_is_conflicted_by(Job *j)`
  - `delete_one_unmergeable_job` (function, line 143) `static int delete_one_unmergeable_job(Transaction *tr, Job *job)`
  - `LIST_FOREACH` (function, line 153) `LIST_FOREACH(transaction, j, job)
                LIST_FOREACH(transaction, k, j->transaction_next)`
  - `transaction_ensure_mergeable` (function, line 212) `static int transaction_ensure_mergeable(Transaction *tr, bool matters_to_anchor, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 218) `HASHMAP_FOREACH(j, tr->jobs)`
  - `LIST_FOREACH` (function, line 226) `LIST_FOREACH(transaction, k, j->transaction_next)`
  - `transaction_merge_jobs` (function, line 251) `static int transaction_merge_jobs(Transaction *tr, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 269) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_drop_redundant` (function, line 291) `static void transaction_drop_redundant(Transaction *tr)`
  - `HASHMAP_FOREACH` (function, line 304) `HASHMAP_FOREACH(j, tr->jobs)`
  - `LIST_FOREACH` (function, line 307) `LIST_FOREACH(transaction, k, j)
                                if (tr->anchor_job == k ||
      ...`
  - `job_matters_to_anchor` (function, line 326) `static bool job_matters_to_anchor(Job *job)`
  - `transaction_verify_order_one` (function, line 339) `static int transaction_verify_order_one(Transaction *tr, Job *j, Job *from, unsigned generation, ...`
  - `job_compare` (function, line 459) `* ordering dependencies and we test with job_compare() whether it is the 'before' edge in the job...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 463) `UNIT_FOREACH_DEPENDENCY(u, j->unit, *d)`
  - `transaction_verify_order` (function, line 492) `static int transaction_verify_order(Transaction *tr, unsigned *generation, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 504) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_collect_garbage` (function, line 513) `static void transaction_collect_garbage(Transaction *tr)`
  - `HASHMAP_FOREACH` (function, line 525) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_is_destructive` (function, line 545) `static int transaction_is_destructive(Transaction *tr, JobMode mode, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 552) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_minimize_impact` (function, line 569) `static int transaction_minimize_impact(Transaction *tr, JobMode mode, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 579) `rescan:
        HASHMAP_FOREACH(head, tr->jobs)`
  - `LIST_FOREACH` (function, line 582) `LIST_FOREACH(transaction, j, head)`
  - `transaction_apply` (function, line 631) `static int transaction_apply(
                Transaction *tr,
                Manager *m,
      ...`
  - `HASHMAP_FOREACH` (function, line 649) `HASHMAP_FOREACH(j, m->jobs)`
  - `HASHMAP_FOREACH` (function, line 663) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_activate` (function, line 710) `int transaction_activate(
                Transaction *tr,
                Manager *m,
          ...`
  - `transaction_add_one_job` (function, line 804) `static Job* transaction_add_one_job(Transaction *tr, JobType type, Unit *unit, bool *is_new)`
  - `LIST_FOREACH` (function, line 815) `LIST_FOREACH(transaction, i, f)`
  - `transaction_unlink_job` (function, line 847) `static void transaction_unlink_job(Transaction *tr, Job *j, bool delete_dependencies)`
  - `transaction_add_propagate_reload_jobs` (function, line 881) `void transaction_add_propagate_reload_jobs(
                Transaction *tr,
                Unit...`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 894) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, unit, UNIT_ATOM_PROPAGATES_RELOAD_TO)`
  - `job_type_propagate_stop_graceful` (function, line 909) `static JobType job_type_propagate_stop_graceful(Job *j)`
  - `LIST_FOREACH` (function, line 917) `LIST_FOREACH(transaction, i, j)
                switch (i->type)`
  - `transaction_add_job_and_dependencies` (function, line 940) `int transaction_add_job_and_dependencies(
                Transaction *tr,
                JobTyp...`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1055) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_START)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1064) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_START_IGNORED)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1077) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_VERIFY)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1087) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_STOP)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1097) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_STOP_IGNORED)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1111) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PROPAGATE_STOP)`
  - `shall_stop_on_isolate` (function, line 1169) `static bool shall_stop_on_isolate(Transaction *tr, Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1183) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_TRIGGERED_BY)`
  - `LIST_FOREACH` (function, line 1191) `LIST_FOREACH(transaction, j, other_job)
                        if (j->type == JOB_STOP)`
  - `transaction_add_isolate_jobs` (function, line 1205) `int transaction_add_isolate_jobs(Transaction *tr, Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1213) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `transaction_add_triggering_jobs` (function, line 1235) `int transaction_add_triggering_jobs(Transaction *tr, Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1242) `UNIT_FOREACH_DEPENDENCY_SAFE(trigger, u, UNIT_ATOM_TRIGGERED_BY)`
  - `transaction_new` (function, line 1261) `Transaction* transaction_new(bool irreversible, uint64_t id)`
  - `transaction_free` (function, line 1281) `Transaction* transaction_free(Transaction *tr)`
  - `transaction_abort_and_free` (function, line 1291) `Transaction* transaction_abort_and_free(Transaction *tr)`
  - `assert` (function, line 25) `assert(tr);`
  - `job_free` (function, line 31) `job_free(j);`
  - `log_unit_debug` (function, line 173) `log_unit_debug(j->unit, "Looking at job %s/%s conflicted_by=%s", j->unit->id, job_type_to_string(j->type), yes_no(j->type == JOB_STOP && j_is_conflicted_by));`
  - `sd_bus_error_setf` (function, line 240) `return sd_bus_error_setf(e, BUS_ERROR_TRANSACTION_JOBS_CONFLICTING, "Transaction contains conflicting jobs '%s' and '%s' for %s. " "Probably contradicting requirement dependencies configured.", job_ty`
  - `log_trace` (function, line 317) `log_trace("Found redundant job %s/%s, dropping from transaction.", j->unit->id, job_type_to_string(j->type));`
  - `STRV_FOREACH_PAIR` (function, line 385) `STRV_FOREACH_PAIR(unit_id, job_type, array) (void) strextendf_with_separator(&unit_ids, "\n", "%s%s", unit_log_field(j->unit), *unit_id);`
  - `log_struct` (function, line 418) `log_struct(LOG_WARNING, LOG_UNIT_MESSAGE(j->unit, "Job %s/%s deleted to break ordering cycle starting with %s/%s", delete->unit->id, job_type_to_string(delete->type), j->unit->id, job_type_to_string(j`
  - `unit_status_printf` (function, line 432) `unit_status_printf(delete->unit, STATUS_TYPE_NOTICE, status, "Ordering cycle found, skipping %s", unit_status_string(delete->unit, NULL));`
  - `job_type_is_conflicting` (function, line 597) `job_type_is_conflicting(j->type, j->unit->job->type);`
  - `job_finish_and_invalidate` (function, line 660) `job_finish_and_invalidate(j, JOB_CANCELED, false, false);`
  - `hashmap_remove_value` (function, line 685) `hashmap_remove_value(m->jobs, UINT32_TO_PTR(j->id), j);`
  - `free_and_replace_full` (function, line 687) `free_and_replace_full(j, installed_job, job_free);`
  - `job_add_to_run_queue` (function, line 689) `job_add_to_run_queue(j);`
  - `job_add_to_dbus_queue` (function, line 691) `job_add_to_dbus_queue(j);`
  - `job_start_timer` (function, line 692) `job_start_timer(j, false);`
  - `job_shutdown_magic` (function, line 693) `job_shutdown_magic(j);`
  - `LIST_PREPEND` (function, line 831) `LIST_PREPEND(transaction, f, j);`
  - `LIST_REMOVE` (function, line 835) `LIST_REMOVE(transaction, f, j);`
  - `job_dependency_free` (function, line 869) `job_dependency_free(j->object_list);`
  - `itself` (function, line 960) `* jobs are spawned as part of coldplugging itself (see e. g. path_coldplug()). This way, we * "recursively" coldplug units, ensuring that we do not look at state of not-yet-coldplugged units. */ if (M`
  - `log_unit_full_errno` (function, line 1046) `log_unit_full_errno(dep, r == -ERFKILL ? LOG_INFO : LOG_WARNING, r, "Cannot add dependency job, ignoring: %s", bus_error_message(e, r));`
  - `sd_bus_error_free` (function, line 1049) `sd_bus_error_free(e);`
  - `log_unit_warning` (function, line 1101) `log_unit_warning(dep, "Cannot add dependency job, ignoring: %s", bus_error_message(e, r));`
  - `log_unit_debug_errno` (function, line 1163) `log_unit_debug_errno(unit, r, "Cannot add dependency job to transaction, deleting job %s/%s again: %s", unit->id, job_type_to_string(type), bus_error_message(e, r));`
  - `TAKE_PTR` (function, line 1278) `return TAKE_PTR(tr);`
  - `hashmap_free` (function, line 1287) `hashmap_free(tr->jobs);`
  - `mfree` (function, line 1288) `return mfree(tr);`
  - `CYCLIC_TRANSACTIONS_MAX` (macro, line 18) `#define CYCLIC_TRANSACTIONS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/hash-funcs.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/slice.h`, `src/core/transaction.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/transaction.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transaction` (struct, line 6)
  - `TransactionAddFlags` (enum, line 20)
  - `transaction_new` (function, line 14) `Transaction* transaction_new(bool irreversible, uint64_t id);`
  - `transaction_free` (function, line 16) `Transaction* transaction_free(Transaction *tr);`
  - `transaction_abort_and_free` (function, line 17) `Transaction* transaction_abort_and_free(Transaction *tr);`
  - `transaction_add_propagate_reload_jobs` (function, line 37) `void transaction_add_propagate_reload_jobs( Transaction *tr, Unit *unit, Job *by, TransactionAddFlags flags);`
  - `transaction_add_isolate_jobs` (function, line 43) `int transaction_add_isolate_jobs(Transaction *tr, Manager *m);`
  - `transaction_add_triggering_jobs` (function, line 45) `int transaction_add_triggering_jobs(Transaction *tr, Unit *u);`
  - `transaction_add_job_and_dependencies` (function, line 46) `int transaction_add_job_and_dependencies( Transaction *tr, JobType type, Unit *unit, Job *by, TransactionAddFlags flags, sd_bus_error *e);`
  - `transaction_activate` (function, line 54) `int transaction_activate(Transaction *tr, Manager *m, JobMode mode, Set *affected, sd_bus_error *e);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-unit.c`, `src/core/manager.c`, `src/core/service.c`, `src/core/transaction.c`

## src/core/unit-dependency-atom.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_dependency_to_atom` (function, line 102) `UnitDependencyAtom unit_dependency_to_atom(UnitDependency d)`
  - `unit_dependency_from_unique_atom` (function, line 111) `UnitDependency unit_dependency_from_unique_atom(UnitDependencyAtom atom)`
  - `assert` (function, line 106) `assert(d < _UNIT_DEPENDENCY_MAX);`
- Depends on: `src/basic/unit-def.h`, `src/core/unit-dependency-atom.h`

## src/core/unit-dependency-atom.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnitDependencyAtom` (enum, line 8)
  - `unit_dependency_to_atom` (function, line 86) `UnitDependencyAtom unit_dependency_to_atom(UnitDependency d);`
  - `unit_dependency_from_unique_atom` (function, line 88) `UnitDependency unit_dependency_from_unique_atom(UnitDependencyAtom atom);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/unit-dependency-atom.c`, `src/core/unit.h`

## src/core/unit-printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `specifier_prefix_and_instance` (function, line 16) `static int specifier_prefix_and_instance(char specifier, const void *data, const char *root, cons...`
  - `specifier_prefix` (function, line 22) `static int specifier_prefix(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_prefix_unescaped` (function, line 28) `static int specifier_prefix_unescaped(char specifier, const void *data, const char *root, const v...`
  - `specifier_instance_unescaped` (function, line 40) `static int specifier_instance_unescaped(char specifier, const void *data, const char *root, const...`
  - `specifier_last_component` (function, line 46) `static int specifier_last_component(char specifier, const void *data, const char *root, const voi...`
  - `specifier_last_component_unescaped` (function, line 64) `static int specifier_last_component_unescaped(char specifier, const void *data, const char *root,...`
  - `specifier_filename` (function, line 75) `static int specifier_filename(char specifier, const void *data, const char *root, const void *use...`
  - `bad_specifier` (function, line 84) `static void bad_specifier(const Unit *u, char specifier)`
  - `specifier_cgroup` (function, line 88) `static int specifier_cgroup(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_cgroup_root` (function, line 96) `static int specifier_cgroup_root(char specifier, const void *data, const char *root, const void *...`
  - `specifier_cgroup_slice` (function, line 104) `static int specifier_cgroup_slice(char specifier, const void *data, const char *root, const void ...`
  - `specifier_special_directory` (function, line 116) `static int specifier_special_directory(char specifier, const void *data, const char *root, const ...`
  - `specifier_credentials_dir` (function, line 122) `static int specifier_credentials_dir(char specifier, const void *data, const char *root, const vo...`
  - `specifier_shared_data_dir` (function, line 136) `static int specifier_shared_data_dir(char specifier, const void *data, const char *root, const vo...`
  - `unit_name_printf` (function, line 144) `int unit_name_printf(const Unit *u, const char *format, char **ret)`
  - `unit_full_printf_full` (function, line 176) `int unit_full_printf_full(const Unit *u, const char *format, size_t max_length, char **ret)`
  - `unit_full_printf` (function, line 246) `int unit_full_printf(const Unit *u, const char *text, char **ret)`
  - `unit_path_printf` (function, line 250) `int unit_path_printf(const Unit *u, const char *text, char **ret)`
  - `unit_fd_printf` (function, line 254) `int unit_fd_printf(const Unit *u, const char *text, char **ret)`
  - `unit_cred_printf` (function, line 258) `int unit_cred_printf(const Unit *u, const char *text, char **ret)`
  - `unit_env_printf` (function, line 262) `int unit_env_printf(const Unit *u, const char *text, char **ret)`
  - `unit_name_to_prefix_and_instance` (function, line 19) `return unit_name_to_prefix_and_instance(u->id, ret);`
  - `unit_name_to_prefix` (function, line 25) `return unit_name_to_prefix(u->id, ret);`
  - `unit_name_unescape` (function, line 37) `return unit_name_unescape(p, ret);`
  - `unit_name_to_path` (function, line 81) `else return unit_name_to_path(u->id, ret);`
  - `log_unit_warning` (function, line 86) `log_unit_warning(u, "Specifier '%%%c' used in unit configuration, which is deprecated. Please update your unit file, as it does not work as intended.", specifier);`
  - `unit_get_cgroup_path_with_fallback` (function, line 93) `return unit_get_cgroup_path_with_fallback(u, ret);`
  - `strdup_to` (function, line 101) `return strdup_to(ret, u->manager->cgroup_root);`
  - `assert` (function, line 126) `assert(ret);`
  - `sd_path_lookup` (function, line 141) `return sd_path_lookup(MANAGER_IS_SYSTEM(u->manager) ? SD_PATH_SYSTEM_SHARED : SD_PATH_USER_SHARED, NULL, ret);`
  - `specifier_printf` (function, line 173) `return specifier_printf(format, UNIT_NAME_MAX, table, NULL, u, ret);`
  - `codes` (function, line 179) `* additional codes (which are likely not suitable for unescaped inclusion in unit names): * * %f: the unescaped instance if set, otherwise the id unescaped as path * * %c: cgroup path of unit (depreca`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/core/manager.h`, `src/core/unit-printf.h`, `src/core/unit.h`, `src/shared/creds-util.h`, `src/shared/specifier.h`, `src/systemd/sd-path.h`

## src/core/unit-printf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_name_printf` (function, line 5) `int unit_name_printf(const Unit *u, const char *format, char **ret);`
  - `unit_full_printf_full` (function, line 7) `int unit_full_printf_full(const Unit *u, const char *format, size_t max_length, char **ret);`
  - `unit_full_printf` (function, line 8) `int unit_full_printf(const Unit *u, const char *text, char **ret);`
  - `unit_path_printf` (function, line 9) `int unit_path_printf(const Unit *u, const char *text, char **ret);`
  - `unit_fd_printf` (function, line 10) `int unit_fd_printf(const Unit *u, const char *text, char **ret);`
  - `unit_cred_printf` (function, line 11) `int unit_cred_printf(const Unit *u, const char *text, char **ret);`
  - `unit_env_printf` (function, line 12) `int unit_env_printf(const Unit *u, const char *text, char **ret);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/load-fragment.c`, `src/core/unit-printf.c`, `src/test/test-unit-name.c`

## src/core/unit-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `serialize_markers` (function, line 25) `static int serialize_markers(FILE *f, unsigned markers)`
  - `deserialize_markers` (function, line 40) `static int deserialize_markers(Unit *u, const char *value)`
  - `unit_serialize_state` (function, line 62) `int unit_serialize_state(Unit *u, FILE *f, FDSet *fds, bool switching_root)`
  - `unit_deserialize_job` (function, line 151) `static int unit_deserialize_job(Unit *u, FILE *f)`
  - `unit_deserialize_state` (function, line 200) `int unit_deserialize_state(Unit *u, FILE *f, FDSet *fds)`
  - `unit_deserialize_state_skip` (function, line 385) `int unit_deserialize_state_skip(FILE *f)`
  - `print_unit_dependency_mask` (function, line 407) `static void print_unit_dependency_mask(FILE *f, const char *kind, UnitDependencyMask mask, bool *...`
  - `FOREACH_ELEMENT` (function, line 427) `FOREACH_ELEMENT(i, table)`
  - `unit_dump` (function, line 448) `void unit_dump(Unit *u, FILE *f, const char *prefix)`
  - `HASHMAP_FOREACH_KEY` (function, line 620) `HASHMAP_FOREACH_KEY(di.data, other, unit_get_dependencies(u, d))`
  - `HASHMAP_FOREACH_KEY` (function, line 637) `HASHMAP_FOREACH_KEY(di.data, path, u->mounts_for[type])`
  - `assert` (function, line 27) `assert(f);`
  - `fputs` (function, line 33) `fputs("markers=", f);`
  - `BIT_FOREACH` (function, line 35) `BIT_FOREACH(m, markers) fputs_with_separator(f, unit_marker_to_string(m), /* separator= */ NULL, &space);`
  - `fputc` (function, line 37) `fputc('\n', f);`
  - `log_unit_debug_errno` (function, line 55) `log_unit_debug_errno(u, m, "Unknown unit marker \"%s\", ignoring.", word);`
  - `log_unit_debug` (function, line 74) `log_unit_debug(u, "not serializing before switch-root");`
  - `bus_track_serialize` (function, line 132) `bus_track_serialize(u->bus_track, f, "ref");`
  - `job_serialize` (function, line 138) `job_serialize(u->job, f);`
  - `TAKE_PTR` (function, line 170) `TAKE_PTR(j);`
  - `log_unit_warning` (function, line 234) `log_unit_warning(u, "Update from too old systemd versions are unsupported, cannot deserialize job: %s", v);`
  - `deserialize_ratelimit` (function, line 259) `deserialize_ratelimit(&u->start_ratelimit, l, v);`
  - `unit_ref_uid_gid` (function, line 301) `else unit_ref_uid_gid(u, uid, GID_INVALID);`
  - `unit_invalidate_cgroup` (function, line 378) `unit_invalidate_cgroup(u, _CGROUP_MASK_ALL);`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 379) `unit_invalidate_cgroup_bpf_firewall(u);`
  - `fprintf` (function, line 462) `fprintf(f, "%s%s Unit %s:\n", prefix, glyph(GLYPH_ARROW_RIGHT), u->id);`
  - `SET_FOREACH` (function, line 466) `SET_FOREACH(t, u->aliases) fprintf(f, "%s\tAlias: %s\n", prefix, t);`
  - `STRV_FOREACH` (function, line 554) `STRV_FOREACH(j, u->documentation) fprintf(f, "%s\tDocumentation: %s\n", prefix, *j);`
  - `condition_dump_list` (function, line 599) `condition_dump_list(u->conditions, f, prefix, condition_type_to_string);`
  - `MATCH_DESERIALIZE` (macro, line 174) `#define MATCH_DESERIALIZE(key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 188) `#define MATCH_DESERIALIZE_IMMEDIATE(key, l, v, parse_func, target)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/cgroup.h`, `src/core/dbus.h`, `src/core/unit-serialize.h`, `src/core/unit.h`, `src/shared/condition.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/unit-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_serialize_state` (function, line 8) `int unit_serialize_state(Unit *u, FILE *f, FDSet *fds, bool switching_root);`
  - `unit_deserialize_state` (function, line 10) `int unit_deserialize_state(Unit *u, FILE *f, FDSet *fds);`
  - `unit_deserialize_state_skip` (function, line 11) `int unit_deserialize_state_skip(FILE *f);`
  - `unit_dump` (function, line 12) `void unit_dump(Unit *u, FILE *f, const char *prefix);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/core/fuzz-unit-file.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/unit-serialize.c`, `src/test/test-bpf-firewall.c`, `src/test/test-engine.c`

## src/core/unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NotifyDependencyFlags` (enum, line 3074)
  - `unit_new` (function, line 94) `Unit* unit_new(Manager *m, size_t size)`
  - `unit_new_for_name` (function, line 130) `int unit_new_for_name(Manager *m, size_t size, const char *name, Unit **ret)`
  - `unit_has_name` (function, line 147) `bool unit_has_name(const Unit *u, const char *name)`
  - `unit_init` (function, line 155) `static void unit_init(Unit *u)`
  - `unit_add_alias` (function, line 215) `static int unit_add_alias(Unit *u, char *donated_name)`
  - `unit_add_name` (function, line 228) `int unit_add_name(Unit *u, const char *text)`
  - `unit_choose_id` (function, line 323) `int unit_choose_id(Unit *u, const char *name)`
  - `unit_set_description` (function, line 363) `int unit_set_description(Unit *u, const char *description)`
  - `unit_success_failure_handler_has_jobs` (function, line 377) `static bool unit_success_failure_handler_has_jobs(Unit *unit)`
  - `unit_release_resources` (function, line 391) `void unit_release_resources(Unit *u)`
  - `unit_may_gc` (function, line 418) `bool unit_may_gc(Unit *u)`
  - `unit_add_to_load_queue` (function, line 491) `void unit_add_to_load_queue(Unit *u)`
  - `unit_add_to_cleanup_queue` (function, line 502) `void unit_add_to_cleanup_queue(Unit *u)`
  - `unit_add_to_gc_queue` (function, line 512) `void unit_add_to_gc_queue(Unit *u)`
  - `unit_add_to_dbus_queue` (function, line 525) `void unit_add_to_dbus_queue(Unit *u)`
  - `unit_submit_to_stop_when_unneeded_queue` (function, line 544) `void unit_submit_to_stop_when_unneeded_queue(Unit *u)`
  - `unit_submit_to_start_when_upheld_queue` (function, line 560) `void unit_submit_to_start_when_upheld_queue(Unit *u)`
  - `unit_submit_to_stop_when_bound_queue` (function, line 576) `void unit_submit_to_stop_when_bound_queue(Unit *u)`
  - `unit_can_release_resources` (function, line 592) `static bool unit_can_release_resources(Unit *u)`
  - `unit_submit_to_release_resources_queue` (function, line 607) `void unit_submit_to_release_resources_queue(Unit *u)`
  - `unit_add_to_stop_notify_queue` (function, line 626) `void unit_add_to_stop_notify_queue(Unit *u)`
  - `unit_remove_from_stop_notify_queue` (function, line 638) `void unit_remove_from_stop_notify_queue(Unit *u)`
  - `unit_clear_dependencies` (function, line 648) `static void unit_clear_dependencies(Unit *u)`
  - `unit_remove_transient` (function, line 672) `static void unit_remove_transient(Unit *u)`
  - `STRV_FOREACH` (function, line 681) `STRV_FOREACH(i, u->dropin_paths)`
  - `unit_free_mounts_for` (function, line 714) `static void unit_free_mounts_for(Unit *u)`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 727) `PATH_FOREACH_PREFIX_MORE(s, path)`
  - `unit_done` (function, line 749) `static void unit_done(Unit *u)`
  - `unit_free` (function, line 770) `Unit* unit_free(Unit *u)`
  - `unit_active_state` (function, line 904) `UnitActiveState unit_active_state(Unit *u)`
  - `unit_sub_state_to_string` (function, line 917) `const char* unit_sub_state_to_string(Unit *u)`
  - `unit_merge_names` (function, line 923) `static int unit_merge_names(Unit *u, Unit *other)`
  - `unit_reserve_dependencies` (function, line 949) `static int unit_reserve_dependencies(Unit *u, Unit *other)`
  - `complete_move` (function, line 982) `* complete_move(). */

        HASHMAP_FOREACH_KEY(deps, d, u->dependencies)`
  - `unit_should_warn_about_dependency` (function, line 996) `static bool unit_should_warn_about_dependency(UnitDependency dependency)`
  - `unit_per_dependency_type_hashmap_update` (function, line 1009) `static int unit_per_dependency_type_hashmap_update(
                Hashmap *per_type,
          ...`
  - `unit_merge_dependencies` (function, line 1050) `static void unit_merge_dependencies(Unit *u, Unit *other)`
  - `HASHMAP_FOREACH_KEY` (function, line 1063) `HASHMAP_FOREACH_KEY(deps, dt, u->dependencies)`
  - `HASHMAP_FOREACH_KEY` (function, line 1087) `HASHMAP_FOREACH_KEY(di_back.data, back, other_deps)`
  - `HASHMAP_FOREACH_KEY` (function, line 1105) `HASHMAP_FOREACH_KEY(back_deps, back_dt, back->dependencies)`
  - `unit_merge` (function, line 1140) `int unit_merge(Unit *u, Unit *other)`
  - `unit_merge_by_name` (function, line 1210) `int unit_merge_by_name(Unit *u, const char *name)`
  - `unit_follow_merge` (function, line 1239) `Unit* unit_follow_merge(Unit *u)`
  - `unit_add_exec_dependencies` (function, line 1248) `int unit_add_exec_dependencies(Unit *u, ExecContext *c)`
  - `FOREACH_ARRAY` (function, line 1288) `FOREACH_ARRAY(i, c->directories[dt].items, c->directories[dt].n_items)`
  - `FOREACH_ELEMENT` (function, line 1362) `FOREACH_ELEMENT(i, deps)`
  - `IN_SET` (function, line 1376) `IN_SET(c->std_error,  EXEC_OUTPUT_JOURNAL, EXEC_OUTPUT_JOURNAL_AND_CONSOLE,
                     ...`
  - `unit_description` (function, line 1386) `const char* unit_description(Unit *u)`
  - `unit_status_string` (function, line 1395) `const char* unit_status_string(Unit *u, char **ret_combined_buffer)`
  - `unit_load_fragment_and_dropin` (function, line 1431) `int unit_load_fragment_and_dropin(Unit *u, bool fragment_required)`
  - `unit_add_to_target_deps_queue` (function, line 1472) `void unit_add_to_target_deps_queue(Unit *u)`
  - `unit_add_default_target_dependency` (function, line 1482) `int unit_add_default_target_dependency(Unit *u, Unit *target)`
  - `unit_add_slice_dependencies` (function, line 1508) `static int unit_add_slice_dependencies(Unit *u)`
  - `unit_add_mount_dependencies` (function, line 1535) `static int unit_add_mount_dependencies(Unit *u)`
  - `HASHMAP_FOREACH_KEY` (function, line 1545) `HASHMAP_FOREACH_KEY(di.data, path, u->mounts_for[t])`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 1549) `PATH_FOREACH_PREFIX_MORE(prefix, path)`
  - `unit_add_oomd_dependencies` (function, line 1609) `static int unit_add_oomd_dependencies(Unit *u)`
  - `unit_add_startup_units` (function, line 1637) `static int unit_add_startup_units(Unit *u)`
  - `unit_validate_on_termination_job_modes` (function, line 1654) `static int unit_validate_on_termination_job_modes(Unit *u)`
  - `FOREACH_ELEMENT` (function, line 1659) `FOREACH_ELEMENT(setting, on_termination_settings)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1667) `UNIT_FOREACH_DEPENDENCY(other, u, setting->atom)`
  - `unit_load` (function, line 1679) `int unit_load(Unit *u)`
  - `_printf_` (function, line 1771) `_printf_(7, 8)
static int log_unit_internal(void *userdata, int level, int error, const char *fil...`
  - `unit_test_condition` (function, line 1795) `static bool unit_test_condition(Unit *u)`
  - `unit_test_assert` (function, line 1819) `static bool unit_test_assert(Unit *u)`
  - `unit_status_printf` (function, line 1843) `void unit_status_printf(
                Unit *u,
                StatusType status_type,
       ...`
  - `unit_test_start_limit` (function, line 1864) `int unit_test_start_limit(Unit *u)`
  - `unit_verify_deps` (function, line 1890) `static bool unit_verify_deps(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1901) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_CANNOT_BE_ACTIVE_WITHOUT)`
  - `unit_start` (function, line 1933) `int unit_start(Unit *u, ActivationDetails *details)`
  - `unit_can_start` (function, line 2043) `bool unit_can_start(Unit *u)`
  - `unit_can_isolate` (function, line 2059) `bool unit_can_isolate(Unit *u)`
  - `unit_stop` (function, line 2073) `int unit_stop(Unit *u)`
  - `unit_can_stop` (function, line 2100) `bool unit_can_stop(Unit *u)`
  - `unit_reload` (function, line 2123) `int unit_reload(Unit *u)`
  - `unit_can_reload` (function, line 2166) `bool unit_can_reload(Unit *u)`
  - `unit_is_unneeded` (function, line 2178) `bool unit_is_unneeded(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2191) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_PINS_STOP_WHEN_UNNEEDED)`
  - `unit_is_upheld_by_active` (function, line 2208) `bool unit_is_upheld_by_active(Unit *u, Unit **ret_culprit)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2222) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_START_STEADILY)`
  - `unit_is_bound_by_inactive` (function, line 2238) `bool unit_is_bound_by_inactive(Unit *u, Unit **ret_culprit)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2253) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_CANNOT_BE_ACTIVE_WITHOUT)`
  - `check_unneeded_dependencies` (function, line 2270) `static void check_unneeded_dependencies(Unit *u)`
  - `check_uphold_dependencies` (function, line 2280) `static void check_uphold_dependencies(Unit *u)`
  - `check_bound_by_dependencies` (function, line 2290) `static void check_bound_by_dependencies(Unit *u)`
  - `retroactively_start_dependencies` (function, line 2300) `static void retroactively_start_dependencies(Unit *u)`
  - `retroactively_stop_dependencies` (function, line 2321) `static void retroactively_stop_dependencies(Unit *u)`
  - `unit_start_on_termination_deps` (function, line 2333) `void unit_start_on_termination_deps(Unit *u, UnitDependencyAtom atom)`
  - `FOREACH_ELEMENT` (function, line 2345) `FOREACH_ELEMENT(setting, on_termination_settings)
                if (atom == setting->atom)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 2356) `UNIT_FOREACH_DEPENDENCY_SAFE(other, u, atom)`
  - `unit_trigger_notify` (function, line 2373) `void unit_trigger_notify(Unit *u)`
  - `raise_level` (function, line 2383) `static int raise_level(int log_level, bool condition_info, bool condition_notice)`
  - `unit_log_resources` (function, line 2391) `static int unit_log_resources(Unit *u)`
  - `unit_update_on_console` (function, line 2577) `static void unit_update_on_console(Unit *u)`
  - `unit_emit_audit_start` (function, line 2593) `static void unit_emit_audit_start(Unit *u)`
  - `unit_emit_audit_stop` (function, line 2604) `static void unit_emit_audit_stop(Unit *u, UnitActiveState state)`
  - `unit_process_job` (function, line 2623) `static bool unit_process_job(Job *j, UnitActiveState ns, bool reload_success)`
  - `unit_recursive_add_to_run_queue` (function, line 2685) `static void unit_recursive_add_to_run_queue(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2693) `UNIT_FOREACH_DEPENDENCY(child, u, UNIT_ATOM_SLICE_OF)`
  - `unit_check_concurrency_limit` (function, line 2701) `static void unit_check_concurrency_limit(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2713) `UNIT_FOREACH_DEPENDENCY(sibling, slice, UNIT_ATOM_SLICE_OF)`
  - `unit_notify` (function, line 2724) `void unit_notify(Unit *u, UnitActiveState os, UnitActiveState ns, bool reload_success)`
  - `unit_watch_pidref` (function, line 2880) `int unit_watch_pidref(Unit *u, const PidRef *pid, bool exclusive)`
  - `unit_unwatch_pidref` (function, line 2947) `void unit_unwatch_pidref(Unit *u, const PidRef *pid)`
  - `unit_unwatch_all_pids` (function, line 2996) `void unit_unwatch_all_pids(Unit *u)`
  - `unit_unwatch_pidref_done` (function, line 3005) `void unit_unwatch_pidref_done(Unit *u, PidRef *pidref)`
  - `unit_job_is_applicable` (function, line 3015) `bool unit_job_is_applicable(Unit *u, JobType j)`
  - `unit_get_dependency_hashmap_per_type` (function, line 3050) `static Hashmap *unit_get_dependency_hashmap_per_type(Unit *u, UnitDependency d)`
  - `unit_add_dependency_impl` (function, line 3078) `static int unit_add_dependency_impl(
                Unit *u,
                UnitDependency d,
 ...`
  - `unit_add_dependency` (function, line 3178) `int unit_add_dependency(
                Unit *u,
                UnitDependency d,
             ...`
  - `unit_add_two_dependencies` (function, line 3266) `int unit_add_two_dependencies(Unit *u, UnitDependency d, UnitDependency e, Unit *other, bool add_...`
  - `resolve_template` (function, line 3287) `static int resolve_template(Unit *u, const char *name, char **buf, const char **ret)`
  - `unit_add_dependency_by_name` (function, line 3319) `int unit_add_dependency_by_name(Unit *u, UnitDependency d, const char *name, bool add_reference, ...`
  - `unit_add_two_dependencies_by_name` (function, line 3341) `int unit_add_two_dependencies_by_name(Unit *u, UnitDependency d, UnitDependency e, const char *na...`
  - `setenv_unit_path` (function, line 3363) `int setenv_unit_path(const char *p)`
  - `unit_dbus_path` (function, line 3370) `char* unit_dbus_path(Unit *u)`
  - `unit_dbus_path_invocation_id` (function, line 3379) `char* unit_dbus_path_invocation_id(Unit *u)`
  - `unit_set_invocation_id` (function, line 3388) `int unit_set_invocation_id(Unit *u, sd_id128_t id)`
  - `unit_set_slice` (function, line 3425) `int unit_set_slice(Unit *u, Unit *slice)`
  - `unit_set_default_slice` (function, line 3472) `int unit_set_default_slice(Unit *u)`
  - `unit_slice_name` (function, line 3524) `const char* unit_slice_name(Unit *u)`
  - `unit_load_related_unit` (function, line 3535) `int unit_load_related_unit(Unit *u, const char *type, Unit **_found)`
  - `signal_name_owner_changed_install_handler` (function, line 3554) `static int signal_name_owner_changed_install_handler(sd_bus_message *message, void *userdata, sd_...`
  - `signal_name_owner_changed` (function, line 3580) `static int signal_name_owner_changed(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `get_name_owner_handler` (function, line 3599) `static int get_name_owner_handler(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `unit_install_bus_match` (function, line 3633) `int unit_install_bus_match(Unit *u, sd_bus *bus, const char *name)`
  - `unit_watch_bus_name` (function, line 3701) `int unit_watch_bus_name(Unit *u, const char *name)`
  - `unit_unwatch_bus_name` (function, line 3728) `void unit_unwatch_bus_name(Unit *u, const char *name)`
  - `unit_add_node_dependency` (function, line 3737) `int unit_add_node_dependency(Unit *u, const char *what, UnitDependency dep, UnitDependencyMask mask)`
  - `unit_add_blockdev_dependency` (function, line 3771) `int unit_add_blockdev_dependency(Unit *u, const char *what, UnitDependencyMask mask)`
  - `unit_coldplug` (function, line 3798) `int unit_coldplug(Unit *u)`
  - `unit_catchup` (function, line 3825) `void unit_catchup(Unit *u)`
  - `fragment_mtime_newer` (function, line 3834) `static bool fragment_mtime_newer(const char *path, usec_t mtime, bool path_masked)`
  - `unit_need_daemon_reload` (function, line 3859) `bool unit_need_daemon_reload(Unit *u)`
  - `unit_reset_failed` (function, line 3892) `void unit_reset_failed(Unit *u)`
  - `unit_following` (function, line 3904) `Unit *unit_following(Unit *u)`
  - `unit_stop_pending` (function, line 3913) `bool unit_stop_pending(Unit *u)`
  - `unit_inactive_or_pending` (function, line 3925) `bool unit_inactive_or_pending(Unit *u)`
  - `unit_active_or_pending` (function, line 3939) `bool unit_active_or_pending(Unit *u)`
  - `unit_will_restart_default` (function, line 3953) `bool unit_will_restart_default(Unit *u)`
  - `unit_will_restart` (function, line 3959) `bool unit_will_restart(Unit *u)`
  - `unit_notify_cgroup_oom` (function, line 3968) `void unit_notify_cgroup_oom(Unit *u, bool managed_oom)`
  - `unit_pid_set` (function, line 3975) `static int unit_pid_set(Unit *u, Set **pid_set)`
  - `FOREACH_ARGUMENT` (function, line 3987) `FOREACH_ARGUMENT(pid, unit_main_pid(u), unit_control_pid(u))
                if (pidref_is_set(pid))`
  - `kill_common_log` (function, line 3996) `static int kill_common_log(const PidRef *pid, int signo, void *userdata)`
  - `kill_or_sigqueue` (function, line 4008) `static int kill_or_sigqueue(PidRef *pidref, int signo, int code, int value)`
  - `unit_kill_one` (function, line 4027) `static int unit_kill_one(
                Unit *u,
                PidRef *pidref,
              ...`
  - `unit_kill` (function, line 4069) `int unit_kill(
                Unit *u,
                KillWhom whom,
                const char...`
  - `unit_following_set` (function, line 4202) `int unit_following_set(Unit *u, Set **s)`
  - `unit_get_unit_file_state` (function, line 4213) `UnitFileState unit_get_unit_file_state(Unit *u)`
  - `unit_get_unit_file_preset` (function, line 4237) `PresetAction unit_get_unit_file_preset(Unit *u)`
  - `unit_ref_set` (function, line 4264) `Unit* unit_ref_set(UnitRef *ref, Unit *source, Unit *target)`
  - `unit_ref_unset` (function, line 4278) `void unit_ref_unset(UnitRef *ref)`
  - `user_from_unit_name` (function, line 4292) `static int user_from_unit_name(Unit *u, char **ret)`
  - `unit_verify_contexts` (function, line 4318) `static int unit_verify_contexts(const Unit *u)`
  - `unit_get_private_var_tmp` (function, line 4352) `static PrivateTmp unit_get_private_var_tmp(const Unit *u, const ExecContext *c)`
  - `unit_get_private_tmp` (function, line 4389) `static PrivateTmp unit_get_private_tmp(const Unit *u, const ExecContext *c)`
  - `unit_patch_contexts` (function, line 4425) `int unit_patch_contexts(Unit *u)`
  - `FOREACH_STRING` (function, line 4528) `FOREACH_STRING(p, "/dev/loop-control", "/dev/mapper/control")`
  - `FOREACH_STRING` (function, line 4533) `FOREACH_STRING(p, "block-loop", "block-blkext", "block-device-mapper")`
  - `FOREACH_STRING` (function, line 4541) `FOREACH_STRING(p, "modprobe@loop.service", "modprobe@dm_mod.service", "modprobe@dm_verity.service")`
  - `unit_get_exec_context` (function, line 4558) `ExecContext *unit_get_exec_context(const Unit *u)`
  - `unit_get_kill_context` (function, line 4572) `KillContext *unit_get_kill_context(const Unit *u)`
  - `unit_get_cgroup_context` (function, line 4586) `CGroupContext *unit_get_cgroup_context(const Unit *u)`
  - `unit_get_exec_runtime` (function, line 4599) `ExecRuntime *unit_get_exec_runtime(const Unit *u)`
  - `unit_get_cgroup_runtime` (function, line 4612) `CGroupRuntime *unit_get_cgroup_runtime(const Unit *u)`
  - `unit_drop_in_dir` (function, line 4625) `static const char* unit_drop_in_dir(Unit *u, UnitWriteFlags flags)`
  - `unit_escape_setting` (function, line 4643) `const char* unit_escape_setting(const char *s, UnitWriteFlags flags, char **buf)`
  - `unit_concat_strv` (function, line 4699) `char* unit_concat_strv(char **l, UnitWriteFlags flags)`
  - `STRV_FOREACH` (function, line 4706) `STRV_FOREACH(i, l)`
  - `unit_write_setting` (function, line 4739) `int unit_write_setting(Unit *u, UnitWriteFlags flags, const char *name, const char *data)`
  - `unit_write_settingf` (function, line 4821) `int unit_write_settingf(Unit *u, UnitWriteFlags flags, const char *name, const char *format, ...)`
  - `unit_make_transient` (function, line 4843) `int unit_make_transient(Unit *u)`
  - `WITH_UMASK` (function, line 4861) `WITH_UMASK(0022)`
  - `ignore_leftover_process` (function, line 4889) `static bool ignore_leftover_process(const char *comm)`
  - `log_kill` (function, line 4893) `static int log_kill(const PidRef *pid, int sig, void *userdata)`
  - `operation_to_signal` (function, line 4915) `static int operation_to_signal(
                const KillContext *c,
                KillOperati...`
  - `unit_kill_context_one` (function, line 4947) `static int unit_kill_context_one(
                Unit *u,
                const PidRef *pidref,
...`
  - `unit_kill_context` (function, line 4985) `int unit_kill_context(Unit *u, KillOperation k)`
  - `unit_add_mounts_for` (function, line 5061) `int unit_add_mounts_for(Unit *u, const char *path, UnitDependencyMask mask, UnitMountDependencyTy...`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 5112) `PATH_FOREACH_PREFIX_MORE(prefix, path)`
  - `unit_setup_exec_runtime` (function, line 5146) `int unit_setup_exec_runtime(Unit *u)`
  - `SET_FOREACH` (function, line 5172) `SET_FOREACH(other, units)`
  - `unit_setup_cgroup_runtime` (function, line 5201) `CGroupRuntime* unit_setup_cgroup_runtime(Unit *u)`
  - `unit_type_supported` (function, line 5215) `bool unit_type_supported(UnitType t)`
  - `unit_warn_if_dir_nonempty` (function, line 5241) `void unit_warn_if_dir_nonempty(Unit *u, const char* where)`
  - `unit_log_noncanonical_mount_path` (function, line 5265) `int unit_log_noncanonical_mount_path(Unit *u, const char *where)`
  - `unit_fail_if_noncanonical_mount_path` (function, line 5279) `int unit_fail_if_noncanonical_mount_path(Unit *u, const char* where)`
  - `unit_is_pristine` (function, line 5299) `bool unit_is_pristine(Unit *u)`
  - `unit_control_pid` (function, line 5318) `PidRef* unit_control_pid(Unit *u)`
  - `unit_main_pid_full` (function, line 5327) `PidRef* unit_main_pid_full(Unit *u, bool *ret_is_alien)`
  - `unit_modify_user_nft_set` (function, line 5338) `static void unit_modify_user_nft_set(Unit *u, bool add, NFTSetSource source, uint32_t element)`
  - `FOREACH_ARRAY` (function, line 5357) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `unit_unref_uid_internal` (function, line 5371) `static void unit_unref_uid_internal(
                Unit *u,
                uid_t *ref_uid,
   ...`
  - `unit_unref_uid` (function, line 5396) `static void unit_unref_uid(Unit *u, bool destroy_now)`
  - `unit_unref_gid` (function, line 5404) `static void unit_unref_gid(Unit *u, bool destroy_now)`
  - `unit_unref_uid_gid` (function, line 5412) `void unit_unref_uid_gid(Unit *u, bool destroy_now)`
  - `unit_ref_uid_internal` (function, line 5419) `static int unit_ref_uid_internal(
                Unit *u,
                uid_t *ref_uid,
      ...`
  - `unit_ref_uid` (function, line 5457) `static int unit_ref_uid(Unit *u, uid_t uid, bool clean_ipc)`
  - `unit_ref_gid` (function, line 5461) `static int unit_ref_gid(Unit *u, gid_t gid, bool clean_ipc)`
  - `unit_ref_uid_gid_internal` (function, line 5465) `static int unit_ref_uid_gid_internal(Unit *u, uid_t uid, gid_t gid, bool clean_ipc)`
  - `unit_ref_uid_gid` (function, line 5491) `int unit_ref_uid_gid(Unit *u, uid_t uid, gid_t gid)`
  - `unit_notify_user_lookup` (function, line 5509) `void unit_notify_user_lookup(Unit *u, uid_t uid, gid_t gid)`
  - `unit_acquire_invocation_id` (function, line 5523) `int unit_acquire_invocation_id(Unit *u)`
  - `unit_set_exec_params` (function, line 5541) `int unit_set_exec_params(Unit *u, ExecParameters *p)`
  - `unit_fork_helper_process_full` (function, line 5598) `int unit_fork_helper_process_full(Unit *u, const char *name, bool into_cgroup, ForkFlags flags, P...`
  - `unit_fork_helper_process` (function, line 5644) `int unit_fork_helper_process(Unit *u, const char *name, bool into_cgroup, PidRef *ret)`
  - `unit_fork_and_watch_rm_rf` (function, line 5648) `int unit_fork_and_watch_rm_rf(Unit *u, char **paths, PidRef *ret_pid)`
  - `STRV_FOREACH` (function, line 5661) `STRV_FOREACH(i, paths)`
  - `unit_update_dependency_mask` (function, line 5680) `static void unit_update_dependency_mask(Hashmap *deps, Unit *other, UnitDependencyInfo di)`
  - `unit_remove_dependencies` (function, line 5692) `void unit_remove_dependencies(Unit *u, UnitDependencyMask mask)`
  - `HASHMAP_FOREACH` (function, line 5701) `HASHMAP_FOREACH(deps, u->dependencies)`
  - `HASHMAP_FOREACH_KEY` (function, line 5710) `HASHMAP_FOREACH_KEY(di.data, other, deps)`
  - `HASHMAP_FOREACH` (function, line 5724) `HASHMAP_FOREACH(other_deps, other->dependencies)`
  - `unit_get_invocation_path` (function, line 5751) `static int unit_get_invocation_path(Unit *u, char **ret)`
  - `unit_export_invocation_id` (function, line 5776) `static int unit_export_invocation_id(Unit *u)`
  - `unit_export_log_level_max` (function, line 5800) `static int unit_export_log_level_max(Unit *u, int log_level_max, bool overwrite)`
  - `unit_export_log_extra_fields` (function, line 5830) `static int unit_export_log_extra_fields(Unit *u, const ExecContext *c)`
  - `unit_export_log_ratelimit_interval` (function, line 5878) `static int unit_export_log_ratelimit_interval(Unit *u, const ExecContext *c)`
  - `unit_export_log_ratelimit_burst` (function, line 5903) `static int unit_export_log_ratelimit_burst(Unit *u, const ExecContext *c)`
  - `unit_export_state_files` (function, line 5928) `void unit_export_state_files(Unit *u)`
  - `unit_unlink_state_files` (function, line 5966) `void unit_unlink_state_files(Unit *u)`
  - `unit_set_debug_invocation` (function, line 6017) `int unit_set_debug_invocation(Unit *u, bool enable)`
  - `unit_prepare_exec` (function, line 6040) `int unit_prepare_exec(Unit *u)`
  - `unit_log_leftover_process_start` (function, line 6066) `static int unit_log_leftover_process_start(const PidRef *pid, int sig, void *userdata)`
  - `unit_log_leftover_process_stop` (function, line 6087) `static int unit_log_leftover_process_stop(const PidRef *pid, int sig, void *userdata)`
  - `unit_warn_leftover_processes` (function, line 6107) `int unit_warn_leftover_processes(Unit *u, bool start)`
  - `unit_needs_console` (function, line 6126) `bool unit_needs_console(Unit *u)`
  - `unit_pid_attachable` (function, line 6148) `int unit_pid_attachable(Unit *u, PidRef *pid, sd_bus_error *reterr_error)`
  - `unit_get_log_level_max` (function, line 6176) `int unit_get_log_level_max(const Unit *u)`
  - `unit_log_level_test` (function, line 6189) `bool unit_log_level_test(const Unit *u, int level)`
  - `unit_log_success` (function, line 6194) `void unit_log_success(Unit *u)`
  - `unit_log_failure` (function, line 6207) `void unit_log_failure(Unit *u, const char *result)`
  - `unit_log_skip` (function, line 6218) `void unit_log_skip(Unit *u, const char *result)`
  - `unit_log_process_exit` (function, line 6229) `void unit_log_process_exit(
                Unit *u,
                const char *kind,
          ...`
  - `unit_exit_status` (function, line 6268) `int unit_exit_status(Unit *u)`
  - `unit_failure_action_exit_status` (function, line 6282) `int unit_failure_action_exit_status(Unit *u)`
  - `unit_success_action_exit_status` (function, line 6299) `int unit_success_action_exit_status(Unit *u)`
  - `unit_test_trigger_loaded` (function, line 6316) `int unit_test_trigger_loaded(Unit *u)`
  - `unit_destroy_runtime_data` (function, line 6332) `void unit_destroy_runtime_data(Unit *u, const ExecContext *context, bool destroy_runtime_dir)`
  - `unit_clean` (function, line 6345) `int unit_clean(Unit *u, ExecCleanMask mask)`
  - `unit_can_clean` (function, line 6377) `int unit_can_clean(Unit *u, ExecCleanMask *ret)`
  - `unit_can_start_refuse_manual` (function, line 6392) `bool unit_can_start_refuse_manual(Unit *u)`
  - `unit_can_stop_refuse_manual` (function, line 6396) `bool unit_can_stop_refuse_manual(Unit *u)`
  - `unit_can_isolate_refuse_manual` (function, line 6400) `bool unit_can_isolate_refuse_manual(Unit *u)`
  - `unit_next_freezer_state` (function, line 6404) `void unit_next_freezer_state(Unit *u, FreezerAction action, FreezerState *ret_next, FreezerState ...`
  - `unit_can_freeze` (function, line 6485) `bool unit_can_freeze(const Unit *u)`
  - `unit_set_freezer_state` (function, line 6497) `void unit_set_freezer_state(Unit *u, FreezerState state)`
  - `unit_freezer_complete` (function, line 6513) `void unit_freezer_complete(Unit *u, FreezerState kernel_state)`
  - `unit_freezer_action` (function, line 6529) `int unit_freezer_action(Unit *u, FreezerAction action)`
  - `unit_find_failed_condition` (function, line 6564) `Condition *unit_find_failed_condition(Unit *u)`
  - `LIST_FOREACH` (function, line 6571) `LIST_FOREACH(conditions, c, u->conditions)
                if (c->trigger)`
  - `unit_can_live_mount` (function, line 6583) `int unit_can_live_mount(Unit *u, sd_bus_error *reterr_error)`
  - `unit_live_mount` (function, line 6606) `int unit_live_mount(
                Unit *u,
                const char *src,
                co...`
  - `unit_has_dependency` (function, line 6661) `Unit* unit_has_dependency(const Unit *u, UnitDependencyAtom atom, Unit *other)`
  - `unit_get_dependency_array` (function, line 6677) `int unit_get_dependency_array(const Unit *u, UnitDependencyAtom atom, Unit ***ret_array)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 6689) `UNIT_FOREACH_DEPENDENCY(other, u, atom)`
  - `unit_get_transitive_dependency_set` (function, line 6702) `int unit_get_transitive_dependency_set(Unit *u, UnitDependencyAtom atom, Set **ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 6714) `UNIT_FOREACH_DEPENDENCY(other, u, atom)`
  - `unit_arm_timer` (function, line 6729) `int unit_arm_timer(
                Unit *u,
                sd_event_source **source,
          ...`
  - `unit_passes_filter` (function, line 6772) `bool unit_passes_filter(Unit *u, char * const *states, char * const *patterns)`
  - `unit_get_nice` (function, line 6788) `static int unit_get_nice(Unit *u)`
  - `unit_get_cpu_weight` (function, line 6795) `static uint64_t unit_get_cpu_weight(Unit *u)`
  - `unit_get_exec_quota_stats` (function, line 6802) `int unit_get_exec_quota_stats(Unit *u, ExecContext *c, ExecDirectoryType dt, uint64_t *ret_usage,...`
  - `unit_compare_priority` (function, line 6848) `int unit_compare_priority(Unit *a, Unit *b)`
  - `unit_log_field` (function, line 6866) `const char* unit_log_field(const Unit *u)`
  - `unit_invocation_log_field` (function, line 6870) `const char* unit_invocation_log_field(const Unit *u)`
  - `activation_details_new` (function, line 6879) `ActivationDetails *activation_details_new(Unit *trigger_unit)`
  - `activation_details_free` (function, line 6905) `static ActivationDetails *activation_details_free(ActivationDetails *details)`
  - `activation_details_serialize` (function, line 6917) `void activation_details_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_deserialize` (function, line 6928) `int activation_details_deserialize(const char *key, const char *value, ActivationDetails **details)`
  - `activation_details_append_env` (function, line 6975) `int activation_details_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_append_pair` (function, line 7002) `int activation_details_append_pair(const ActivationDetails *details, char ***strv)`
  - `unit_mount_dependency_type_to_dependency_type` (function, line 7042) `UnitDependency unit_mount_dependency_type_to_dependency_type(UnitMountDependencyType t)`
  - `unit_queue_job_check_and_mangle_type` (function, line 7056) `int unit_queue_job_check_and_mangle_type(
                Unit *u,
                JobType *type,...`
  - `signal_activation_request` (function, line 7095) `*
         * Note that unlike signal_activation_request(), we can't use unit_inactive_or_pending(...`
  - `parse_unit_marker` (function, line 7113) `int parse_unit_marker(const char *marker, unsigned *settings, unsigned *mask)`
  - `unit_normalize_markers` (function, line 7140) `unsigned unit_normalize_markers(unsigned existing_markers, unsigned new_markers)`
  - `assert` (function, line 97) `assert(m);`
  - `streq_ptr` (function, line 151) `return streq_ptr(name, u->id) || set_contains(u->aliases, name);`
  - `cgroup_context_init` (function, line 167) `cgroup_context_init(cc);`
  - `exec_context_init` (function, line 187) `exec_context_init(ec);`
  - `hashmap_remove` (function, line 302) `hashmap_remove(u->manager->units, name);`
  - `TAKE_PTR` (function, line 305) `TAKE_PTR(name);`
  - `LIST_PREPEND` (function, line 315) `LIST_PREPEND(units_by_type, u->manager->units_by_type[t], u);`
  - `assert_se` (function, line 356) `assert_se(set_remove(u->aliases, name));`
  - `assert_not_reached` (function, line 468) `default: assert_not_reached();`
  - `UNIT_VTABLE` (function, line 488) `return UNIT_VTABLE(u)->may_gc(u);`
  - `LIST_REMOVE` (function, line 644) `LIST_REMOVE(stop_notify_queue, u->manager->stop_notify_queue, u);`
  - `hashmap_free` (function, line 665) `hashmap_free(deps);`
  - `free` (function, line 740) `free(y);`
  - `set_free` (function, line 741) `set_free(x);`
  - `sd_event_source_disable_unref` (function, line 777) `sd_event_source_disable_unref(u->auto_start_stop_event_source);`
  - `bus_unit_send_removed_signal` (function, line 784) `bus_unit_send_removed_signal(u);`
  - `job_uninstall` (function, line 806) `job_uninstall(j);`
  - `job_free` (function, line 807) `job_free(j);`
  - `unit_release_cgroup` (function, line 825) `unit_release_cgroup(u, /* drop_cgroup_runtime= */ true);`
  - `set_remove` (function, line 834) `set_remove(u->manager->startup_units, u);`
  - `condition_free_list` (function, line 881) `condition_free_list(u->conditions);`
  - `strv_free` (function, line 886) `strv_free(u->documentation);`
  - `activation_details_unref` (function, line 899) `activation_details_unref(u->activation_details);`
  - `mfree` (function, line 901) `return mfree(u);`
  - `assert_cc` (function, line 1020) `assert_cc(sizeof(void*) == sizeof(info));`
  - `it` (function, line 1093) `* Suppress it (but warn) */ if (unit_should_warn_about_dependency(UNIT_DEPENDENCY_FROM_PTR(dt))) log_unit_warning(u, "Dependency %s=%s in %s is dropped, as %s is merged into %s.", unit_dependency_to_s`
  - `strna` (function, line 1392) `return strna(u->id);`
  - `log_oom` (function, line 1422) `log_oom();`
  - `set_ensure_put` (function, line 1641) `return set_ensure_put(&u->manager->startup_units, NULL, u);`
  - `unit_invalidate_cgroup_members_masks` (function, line 1741) `unit_invalidate_cgroup_members_masks(u);`
  - `log_unit_debug_errno` (function, line 1768) `return log_unit_debug_errno(u, r, "Failed to load configuration: %m");`
  - `va_start` (function, line 1780) `va_start(ap, format);`
  - `va_end` (function, line 1791) `va_end(ap);`
  - `dual_timestamp_now` (function, line 1801) `dual_timestamp_now(&u->condition_timestamp);`
  - `log_unit_error_errno` (function, line 1806) `log_unit_error_errno(u, r, "Failed to determine effective environment: %m");`
  - `manager_status_printf` (function, line 1861) `manager_status_printf(u->manager, status_type, status, format, ident);`
  - `log_unit_warning` (function, line 1874) `log_unit_warning(u, "Start request repeated too quickly.");`
  - `emergency_action` (function, line 1879) `emergency_action( u->manager, u->start_limit_action, EMERGENCY_ACTION_IS_WATCHDOG|EMERGENCY_ACTION_WARN|EMERGENCY_ACTION_SLEEP_5S, u->reboot_arg, /* exit_status= */ -1, reason);`
  - `log_unit_notice` (function, line 1908) `log_unit_notice(u, "Bound to unit %s, but unit isn't active.", other->id);`
  - `log_unit_debug` (function, line 1994) `log_unit_debug(u, "Redirecting start request from %s to %s.", u->id, following->id);`
  - `CLEANUP_ARRAY` (function, line 2419) `CLEANUP_ARRAY(iovec, n_iovec, iovec_array_free);`
  - `log_unit_struct_iovec` (function, line 2572) `log_unit_struct_iovec(u, log_level, iovec, n_iovec);`
  - `manager_unref_console` (function, line 2590) `else manager_unref_console(u->manager);`
  - `manager_send_unit_audit` (function, line 2601) `manager_send_unit_audit(u->manager, u, UNIT_VTABLE(u)->audit_start_message_type, /* success= */ true);`
  - `job_finish_and_invalidate` (function, line 2661) `job_finish_and_invalidate(j, reload_success ? JOB_CANCELED : JOB_FAILED, /* recursive= */ true, /* already= */ false);`
  - `SET_FLAG` (function, line 2771) `SET_FLAG(u->markers, (1u << UNIT_MARKER_NEEDS_RELOAD)|(1u << UNIT_MARKER_NEEDS_RESTART)|(1u << UNIT_MARKER_NEEDS_STOP), false);`
  - `unit_prune_cgroup` (function, line 2774) `unit_prune_cgroup(u);`
  - `manager_send_unit_plymouth` (function, line 2807) `manager_send_unit_plymouth(m, u);`
  - `manager_send_unit_supervisor` (function, line 2808) `manager_send_unit_supervisor(m, u, /* active= */ true);`
  - `manager_recheck_journal` (function, line 2823) `manager_recheck_journal(m);`
  - `manager_recheck_dbus` (function, line 2825) `manager_recheck_dbus(m);`
  - `easily` (function, line 2891) `* opportunity to remove any stalled references to this PID as they can be created * easily (when watching a process which is not our direct child). */ if (exclusive) manager_unwatch_pidref(u->manager,`
  - `memcpy_safe` (function, line 2934) `memcpy_safe(new_array, array, sizeof(Unit*) * n);`
  - `_cleanup_` (function, line 2953) `_cleanup_(pidref_freep) PidRef *pid1 = set_remove(u->pids, pid);`
  - `pidref_done` (function, line 3013) `pidref_done(pidref);`
  - `RET_NERRNO` (function, line 3368) `return RET_NERRNO(setenv("SYSTEMD_UNIT_PATH", p, /* overwrite= */ true));`
  - `unit_dbus_path_from_name` (function, line 3376) `return unit_dbus_path_from_name(u->id);`
  - `sd_id128_to_string` (function, line 3412) `sd_id128_to_string(id, u->invocation_id_string);`
  - `log_unit_trace` (function, line 3562) `log_unit_trace(u, "Successfully installed NameOwnerChanged signal match.");`
  - `bus_log_parse_error` (function, line 3590) `bus_log_parse_error(r);`
  - `log_warning_errno` (function, line 3723) `return log_warning_errno(r, "Failed to put bus name to hashmap: %m");`
  - `unit_cgroup_catchup` (function, line 3831) `unit_cgroup_catchup(u);`
  - `ratelimit_reset` (function, line 3898) `ratelimit_reset(&u->start_ratelimit);`
  - `unit_has_job_type` (function, line 3956) `return unit_has_job_type(u, JOB_START);`
  - `set_clear` (function, line 3981) `set_clear(*pid_set);`
  - `log_unit_info` (function, line 4002) `log_unit_info(u, "Sending signal SIG%s to process " PID_FMT " (%s) on client request.", signal_to_string(signo), pid->pid, strna(comm));`
  - `log_debug` (function, line 4014) `case SI_USER: log_debug("Killing " PID_FMT " with signal SIG%s.", pidref->pid, signal_to_string(signo));`
  - `pidref_kill` (function, line 4017) `return pidref_kill(pidref, signo);`
  - `pidref_sigqueue` (function, line 4021) `return pidref_sigqueue(pidref, signo, value);`
  - `log_unit_warning_errno` (function, line 4058) `return log_unit_warning_errno( u, r, "Failed to send signal SIG%s to %s process " PID_FMT " (%s) on client request: %m", signal_to_string(signo), type, pidref->pid, strna(comm));`
  - `RET_GATHER` (function, line 4125) `RET_GATHER(ret, r);`
  - `free_and_replace` (function, line 4675) `free_and_replace(t, t2);`
  - `fputs_with_newline` (function, line 4777) `fputs_with_newline(u->transient_file, data);`
  - `strv_free_and_replace` (function, line 4815) `strv_free_and_replace(u->dropin_paths, dropins);`
  - `safe_fclose` (function, line 4867) `safe_fclose(u->transient_file);`
  - `fputs` (function, line 4883) `fputs("# This is a transient unit file, created programmatically via the systemd API. Do not edit.\n", u->transient_file);`
  - `restart_kill_signal` (function, line 4933) `return restart_kill_signal(c);`
  - `log_once` (function, line 5085) `log_once(LOG_NOTICE, "Mount unit not supported, skipping *MountsFor= dependencies.");`
  - `log_unit_struct` (function, line 5258) `log_unit_struct(u, LOG_NOTICE, LOG_MESSAGE_ID(SD_MESSAGE_OVERMOUNTING_STR), LOG_UNIT_INVOCATION_ID(u), LOG_UNIT_MESSAGE(u, "Directory %s to mount over is not empty, mounting anyway.", where), LOG_ITEM`
  - `_manager_unref_uid` (function, line 5392) `_manager_unref_uid(u->manager, *ref_uid, destroy_now);`
  - `_exit` (function, line 5637) `_exit(EXIT_CGROUP);`
  - `log_error_errno` (function, line 5665) `log_error_errno(r, "Failed to remove '%s': %m", *i);`
  - `xsprintf` (function, line 5894) `xsprintf(buf, "%" PRIu64, c->log_ratelimit.interval);`
  - `cg_kill_recursive` (function, line 6117) `return cg_kill_recursive( cgroup, /* sig= */ 0, /* flags= */ 0, /* killed_pids= */ NULL, start ? unit_log_leftover_process_start : unit_log_leftover_process_stop, u);`
  - `exec_context_may_touch_console` (function, line 6145) `return exec_context_may_touch_console(ec);`
  - `log_get_max_level` (function, line 6186) `return log_get_max_level();`
  - `LOG_PRI` (function, line 6192) `return LOG_PRI(level) <= unit_get_log_level_max(u);`
  - `exec_context_destroy_credentials` (function, line 6341) `exec_context_destroy_credentials(context, u->manager->prefix[EXEC_DIRECTORY_RUNTIME], u->id);`
  - `exec_context_destroy_mount_ns_dir` (function, line 6343) `exec_context_destroy_mount_ns_dir(u);`
  - `bus_unit_send_pending_freezer_message` (function, line 6527) `bus_unit_send_pending_freezer_message(u, /* canceled= */ !expected);`
  - `sd_bus_error_setf` (function, line 6621) `return sd_bus_error_setf( reterr_error, BUS_ERROR_UNIT_INACTIVE, "Live mounting '%s' on '%s' for unit '%s' cannot be scheduled: unit not active", src, dst, u->id);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 6659) `DEFINE_STRING_TABLE_LOOKUP(collect_mode, CollectMode);`
  - `sd_event_source_set_enabled` (function, line 6750) `return sd_event_source_set_enabled(*source, SD_EVENT_ONESHOT);`
  - `unit_load_state_to_string` (function, line 6778) `unit_load_state_to_string(u->load_state), unit_active_state_to_string(unit_active_state(u)), unit_sub_state_to_string(u));`
  - `strv_fnmatch_or_empty` (function, line 6785) `return strv_fnmatch_or_empty(patterns, u->id, FNM_NOESCAPE);`
  - `strcmp` (function, line 6863) `return strcmp(a->id, b->id);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 7025) `DEFINE_TRIVIAL_REF_UNREF_FUNC(ActivationDetails, activation_details, activation_details_free);`
  - `MENTIONWORTHY_CPU_NSEC` (macro, line 70) `#define MENTIONWORTHY_CPU_NSEC`
  - `MENTIONWORTHY_MEMORY_BYTES` (macro, line 71) `#define MENTIONWORTHY_MEMORY_BYTES`
  - `MENTIONWORTHY_IO_BYTES` (macro, line 72) `#define MENTIONWORTHY_IO_BYTES`
  - `MENTIONWORTHY_IP_BYTES` (macro, line 73) `#define MENTIONWORTHY_IP_BYTES`
  - `NOTICEWORTHY_CPU_NSEC` (macro, line 76) `#define NOTICEWORTHY_CPU_NSEC`
  - `NOTICEWORTHY_MEMORY_BYTES` (macro, line 77) `#define NOTICEWORTHY_MEMORY_BYTES`
  - `NOTICEWORTHY_IO_BYTES` (macro, line 78) `#define NOTICEWORTHY_IO_BYTES`
  - `NOTICEWORTHY_IP_BYTES` (macro, line 79) `#define NOTICEWORTHY_IP_BYTES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/bitfield.h`, `src/basic/cgroup-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/sparse-endian.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/core/all-units.h`, `src/core/bpf-restrict-fs.h`, `src/core/dbus-unit.h`, `src/core/dynamic-user.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/load-dropin.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/unit.h`, `src/core/varlink.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/shared/bus-util.h`, `src/shared/cgroup-setup.h`, `src/shared/condition.h`, `src/shared/dropin.h`, `src/shared/install.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/quota-util.h`, `src/shared/rm-rf.h`, `src/shared/serialize.h`, `src/shared/specifier.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-messages.h`

## src/core/unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ActivationDetails` (struct, line 141)
  - `ActivationDetailsVTable` (struct, line 173)
  - `UnitRef` (struct, line 218)
  - `Unit` (struct, line 228)
  - `UnitStatusMessageFormats` (struct, line 484)
  - `UnitVTable` (struct, line 525)
  - `UnitForEachDependencyData` (struct, line 1182)
  - `UnitMountDependencyType` (enum, line 23)
  - `KillOperation` (enum, line 30)
  - `CollectMode` (enum, line 40)
  - `OOMPolicy` (enum, line 47)
  - `StatusType` (enum, line 55)
  - `UnitDependencyMask` (enum, line 91)
  - `UnitWriteFlags` (enum, line 494)
  - `UnitDependencyInfo` (union, line 131)
  - `n_ref` (type_alias, line 141) `typedef struct ActivationDetails { unsigned n_ref;`
  - `object_size` (type_alias, line 172) `typedef struct ActivationDetailsVTable { /* How much memory does an object of this activation type need */ size_t object_size;`
  - `object_size` (type_alias, line 525) `typedef struct UnitVTable { /* How much memory does an object of this unit type need */ size_t object_size;`
  - `UNIT_IS_ACTIVE_OR_RELOADING` (function, line 63) `static inline bool UNIT_IS_ACTIVE_OR_RELOADING(UnitActiveState t)`
  - `UNIT_IS_ACTIVE_OR_ACTIVATING` (function, line 67) `static inline bool UNIT_IS_ACTIVE_OR_ACTIVATING(UnitActiveState t)`
  - `UNIT_IS_INACTIVE_OR_DEACTIVATING` (function, line 71) `static inline bool UNIT_IS_INACTIVE_OR_DEACTIVATING(UnitActiveState t)`
  - `UNIT_IS_INACTIVE_OR_FAILED` (function, line 75) `static inline bool UNIT_IS_INACTIVE_OR_FAILED(UnitActiveState t)`
  - `UNIT_IS_LOAD_COMPLETE` (function, line 79) `static inline bool UNIT_IS_LOAD_COMPLETE(UnitLoadState t)`
  - `UNIT_IS_LOAD_ERROR` (function, line 83) `static inline bool UNIT_IS_LOAD_ERROR(UnitLoadState t)`
  - `UPPERCASE` (function, line 149) `static inline MixedCase* UPPERCASE(const ActivationDetails *a)`
  - `ACTIVATION_DETAILS_VTABLE` (function, line 200) `static inline const ActivationDetailsVTable* ACTIVATION_DETAILS_VTABLE(const ActivationDetails *a)`
  - `UNIT_DEPENDENCY_FROM_PTR` (function, line 210) `static inline UnitDependency UNIT_DEPENDENCY_FROM_PTR(const void *p)`
  - `UNIT_DEPENDENCY_TO_PTR` (function, line 213) `static inline void* UNIT_DEPENDENCY_TO_PTR(UnitDependency d)`
  - `UNIT_WRITE_FLAGS_NOOP` (function, line 518) `static inline bool UNIT_WRITE_FLAGS_NOOP(UnitWriteFlags flags)`
  - `UNIT_VTABLE` (function, line 776) `static inline const UnitVTable* UNIT_VTABLE(const Unit *u)`
  - `UPPERCASE` (function, line 783) `static inline MixedCase* UPPERCASE(Unit *u)`
  - `unit_get_dependencies` (function, line 805) `static inline Hashmap* unit_get_dependencies(Unit *u, UnitDependency d)`
  - `UNIT_TRIGGER` (function, line 809) `static inline Unit* UNIT_TRIGGER(Unit *u)`
  - `UNIT_GET_SLICE` (function, line 813) `static inline Unit* UNIT_GET_SLICE(const Unit *u)`
  - `unit_is_extrinsic` (function, line 839) `static inline bool unit_is_extrinsic(Unit *u)`
  - `unit_status_text` (function, line 844) `static inline const char* unit_status_text(Unit *u)`
  - `unit_main_pid` (function, line 989) `static inline PidRef* unit_main_pid(Unit *u)`
  - `unit_has_job_type` (function, line 1027) `static inline bool unit_has_job_type(Unit *u, JobType type)`
  - `unit_log_result` (function, line 1041) `static inline void unit_log_result(Unit *u, bool success, const char *result)`
  - `IN_SET` (function, line 65) `return IN_SET(t, UNIT_ACTIVE, UNIT_RELOADING, UNIT_REFRESHING);`
  - `typeof` (function, line 159) `typeof(u) _u_ = (u);`
  - `activation_details_new` (function, line 163) `ActivationDetails *activation_details_new(Unit *trigger_unit);`
  - `activation_details_ref` (function, line 165) `ActivationDetails *activation_details_ref(ActivationDetails *p);`
  - `activation_details_unref` (function, line 166) `ActivationDetails *activation_details_unref(ActivationDetails *p);`
  - `activation_details_serialize` (function, line 167) `void activation_details_serialize(const ActivationDetails *details, FILE *f);`
  - `activation_details_deserialize` (function, line 168) `int activation_details_deserialize(const char *key, const char *value, ActivationDetails **details);`
  - `activation_details_append_env` (function, line 169) `int activation_details_append_env(const ActivationDetails *details, char ***strv);`
  - `activation_details_append_pair` (function, line 170) `int activation_details_append_pair(const ActivationDetails *details, char ***strv);`
  - `void` (function, line 179) `void (*init)(ActivationDetails *details, Unit *trigger_unit);`
  - `int` (function, line 188) `int (*deserialize)(const char *key, const char *value, ActivationDetails **details);`
  - `assert` (function, line 202) `assert(a);`
  - `PTR_TO_INT` (function, line 211) `return PTR_TO_INT(p);`
  - `INT_TO_PTR` (function, line 215) `return INT_TO_PTR(d);`
  - `LIST_FIELDS` (function, line 224) `LIST_FIELDS(UnitRef, refs_by_target);`
  - `LIST_HEAD` (function, line 295) `LIST_HEAD(UnitRef, refs_by_target);`
  - `catchup` (function, line 576) `* what catchup() below is for. */ int (*coldplug)(Unit *u);`
  - `bool` (function, line 596) `bool (*can_freeze)(const Unit *u);`
  - `UnitActiveState` (function, line 619) `UnitActiveState (*active_state)(Unit *u);`
  - `usec_t` (function, line 693) `usec_t (*get_timeout_start_usec)(Unit *u);`
  - `coldplug` (function, line 713) `* philosophical: the state of perpetual units should be put in place by coldplug(), while the state of those * discovered through regular enumeration should be put in place by catchup(), see below. */`
  - `unit_has_dependency` (function, line 801) `Unit* unit_has_dependency(const Unit *u, UnitDependencyAtom atom, Unit *other);`
  - `unit_get_dependency_array` (function, line 803) `int unit_get_dependency_array(const Unit *u, UnitDependencyAtom atom, Unit ***ret_array);`
  - `unit_get_transitive_dependency_set` (function, line 804) `int unit_get_transitive_dependency_set(Unit *u, UnitDependencyAtom atom, Set **ret);`
  - `hashmap_get` (function, line 807) `return hashmap_get(u->dependencies, UNIT_DEPENDENCY_TO_PTR(d));`
  - `unit_new` (function, line 817) `Unit* unit_new(Manager *m, size_t size);`
  - `unit_free` (function, line 819) `Unit* unit_free(Unit *u);`
  - `unit_new_for_name` (function, line 821) `int unit_new_for_name(Manager *m, size_t size, const char *name, Unit **ret);`
  - `unit_add_name` (function, line 823) `int unit_add_name(Unit *u, const char *text);`
  - `unit_add_dependency` (function, line 824) `int unit_add_dependency(Unit *u, UnitDependency d, Unit *other, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_two_dependencies` (function, line 826) `int unit_add_two_dependencies(Unit *u, UnitDependency d, UnitDependency e, Unit *other, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_dependency_by_name` (function, line 827) `int unit_add_dependency_by_name(Unit *u, UnitDependency d, const char *name, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_two_dependencies_by_name` (function, line 829) `int unit_add_two_dependencies_by_name(Unit *u, UnitDependency d, UnitDependency e, const char *name, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_exec_dependencies` (function, line 830) `int unit_add_exec_dependencies(Unit *u, ExecContext *c);`
  - `unit_choose_id` (function, line 832) `int unit_choose_id(Unit *u, const char *name);`
  - `unit_set_description` (function, line 834) `int unit_set_description(Unit *u, const char *description);`
  - `unit_release_resources` (function, line 835) `void unit_release_resources(Unit *u);`
  - `unit_may_gc` (function, line 837) `bool unit_may_gc(Unit *u);`
  - `unit_add_to_load_queue` (function, line 850) `void unit_add_to_load_queue(Unit *u);`
  - `unit_add_to_dbus_queue` (function, line 852) `void unit_add_to_dbus_queue(Unit *u);`
  - `unit_add_to_cleanup_queue` (function, line 853) `void unit_add_to_cleanup_queue(Unit *u);`
  - `unit_add_to_gc_queue` (function, line 854) `void unit_add_to_gc_queue(Unit *u);`
  - `unit_add_to_target_deps_queue` (function, line 855) `void unit_add_to_target_deps_queue(Unit *u);`
  - `unit_submit_to_stop_when_unneeded_queue` (function, line 856) `void unit_submit_to_stop_when_unneeded_queue(Unit *u);`
  - `unit_submit_to_start_when_upheld_queue` (function, line 857) `void unit_submit_to_start_when_upheld_queue(Unit *u);`
  - `unit_submit_to_stop_when_bound_queue` (function, line 858) `void unit_submit_to_stop_when_bound_queue(Unit *u);`
  - `unit_submit_to_release_resources_queue` (function, line 859) `void unit_submit_to_release_resources_queue(Unit *u);`
  - `unit_add_to_stop_notify_queue` (function, line 860) `void unit_add_to_stop_notify_queue(Unit *u);`
  - `unit_remove_from_stop_notify_queue` (function, line 861) `void unit_remove_from_stop_notify_queue(Unit *u);`
  - `unit_merge` (function, line 862) `int unit_merge(Unit *u, Unit *other);`
  - `unit_merge_by_name` (function, line 864) `int unit_merge_by_name(Unit *u, const char *name);`
  - `unit_load_fragment_and_dropin` (function, line 867) `int unit_load_fragment_and_dropin(Unit *u, bool fragment_required);`
  - `unit_load` (function, line 869) `int unit_load(Unit *unit);`
  - `unit_set_slice` (function, line 870) `int unit_set_slice(Unit *u, Unit *slice);`
  - `unit_set_default_slice` (function, line 872) `int unit_set_default_slice(Unit *u);`
  - `unit_status_string` (function, line 875) `const char* unit_status_string(Unit *u, char **ret_combined_buffer);`
  - `unit_has_name` (function, line 876) `bool unit_has_name(const Unit *u, const char *name);`
  - `unit_active_state` (function, line 878) `UnitActiveState unit_active_state(Unit *u);`
  - `unit_sub_state_to_string` (function, line 880) `const char* unit_sub_state_to_string(Unit *u);`
  - `unit_start` (function, line 887) `int unit_start(Unit *u, ActivationDetails *details);`
  - `unit_stop` (function, line 889) `int unit_stop(Unit *u);`
  - `unit_reload` (function, line 890) `int unit_reload(Unit *u);`
  - `unit_kill` (function, line 891) `int unit_kill(Unit *u, KillWhom w, const char *subgroup, int signo, int code, int value, sd_bus_error *ret_error);`
  - `unit_notify_cgroup_oom` (function, line 893) `void unit_notify_cgroup_oom(Unit *u, bool managed_oom);`
  - `unit_notify` (function, line 895) `void unit_notify(Unit *u, UnitActiveState os, UnitActiveState ns, bool reload_success);`
  - `unit_watch_pidref` (function, line 897) `int unit_watch_pidref(Unit *u, const PidRef *pid, bool exclusive);`
  - `unit_unwatch_pidref` (function, line 899) `void unit_unwatch_pidref(Unit *u, const PidRef *pid);`
  - `unit_unwatch_all_pids` (function, line 900) `void unit_unwatch_all_pids(Unit *u);`
  - `unit_unwatch_pidref_done` (function, line 901) `void unit_unwatch_pidref_done(Unit *u, PidRef *pidref);`
  - `unit_install_bus_match` (function, line 902) `int unit_install_bus_match(Unit *u, sd_bus *bus, const char *name);`
  - `unit_watch_bus_name` (function, line 904) `int unit_watch_bus_name(Unit *u, const char *name);`
  - `unit_unwatch_bus_name` (function, line 905) `void unit_unwatch_bus_name(Unit *u, const char *name);`
  - `unit_job_is_applicable` (function, line 906) `bool unit_job_is_applicable(Unit *u, JobType j);`
  - `setenv_unit_path` (function, line 908) `int setenv_unit_path(const char *p);`
  - `unit_dbus_path` (function, line 910) `char* unit_dbus_path(Unit *u);`
  - `unit_dbus_path_invocation_id` (function, line 912) `char* unit_dbus_path_invocation_id(Unit *u);`
  - `unit_load_related_unit` (function, line 913) `int unit_load_related_unit(Unit *u, const char *type, Unit **_found);`
  - `unit_add_node_dependency` (function, line 915) `int unit_add_node_dependency(Unit *u, const char *what, UnitDependency d, UnitDependencyMask mask);`
  - `unit_add_blockdev_dependency` (function, line 917) `int unit_add_blockdev_dependency(Unit *u, const char *what, UnitDependencyMask mask);`
  - `unit_coldplug` (function, line 918) `int unit_coldplug(Unit *u);`
  - `unit_catchup` (function, line 920) `void unit_catchup(Unit *u);`
  - `unit_status_printf` (function, line 921) `void unit_status_printf(Unit *u, StatusType status_type, const char *status, const char *format, const char *ident) _printf_(4, 0);`
  - `unit_need_daemon_reload` (function, line 923) `bool unit_need_daemon_reload(Unit *u);`
  - `unit_reset_failed` (function, line 925) `void unit_reset_failed(Unit *u);`
  - `unit_following` (function, line 927) `Unit *unit_following(Unit *u);`
  - `unit_following_set` (function, line 929) `int unit_following_set(Unit *u, Set **s);`
  - `unit_slice_name` (function, line 930) `const char* unit_slice_name(Unit *u);`
  - `unit_active_or_pending` (function, line 935) `bool unit_active_or_pending(Unit *u);`
  - `unit_will_restart_default` (function, line 936) `bool unit_will_restart_default(Unit *u);`
  - `unit_will_restart` (function, line 937) `bool unit_will_restart(Unit *u);`
  - `unit_add_default_target_dependency` (function, line 938) `int unit_add_default_target_dependency(Unit *u, Unit *target);`
  - `unit_start_on_termination_deps` (function, line 940) `void unit_start_on_termination_deps(Unit *u, UnitDependencyAtom atom);`
  - `unit_trigger_notify` (function, line 942) `void unit_trigger_notify(Unit *u);`
  - `unit_get_exec_quota_stats` (function, line 943) `int unit_get_exec_quota_stats(Unit *u, ExecContext *c, ExecDirectoryType dt, uint64_t *ret_usage, uint64_t *ret_limit);`
  - `unit_get_unit_file_state` (function, line 945) `UnitFileState unit_get_unit_file_state(Unit *u);`
  - `unit_get_unit_file_preset` (function, line 947) `PresetAction unit_get_unit_file_preset(Unit *u);`
  - `unit_ref_set` (function, line 948) `Unit* unit_ref_set(UnitRef *ref, Unit *source, Unit *target);`
  - `unit_ref_unset` (function, line 950) `void unit_ref_unset(UnitRef *ref);`
  - `unit_patch_contexts` (function, line 954) `int unit_patch_contexts(Unit *u);`
  - `unit_setup_exec_runtime` (function, line 963) `int unit_setup_exec_runtime(Unit *u);`
  - `unit_setup_cgroup_runtime` (function, line 965) `CGroupRuntime* unit_setup_cgroup_runtime(Unit *u);`
  - `unit_escape_setting` (function, line 966) `const char* unit_escape_setting(const char *s, UnitWriteFlags flags, char **buf);`
  - `unit_concat_strv` (function, line 968) `char* unit_concat_strv(char **l, UnitWriteFlags flags);`
  - `unit_write_setting` (function, line 969) `int unit_write_setting(Unit *u, UnitWriteFlags flags, const char *name, const char *data);`
  - `unit_write_settingf` (function, line 971) `int unit_write_settingf(Unit *u, UnitWriteFlags flags, const char *name, const char *format, ...) _printf_(4,5);`
  - `unit_kill_context` (function, line 972) `int unit_kill_context(Unit *u, KillOperation k);`
  - `unit_make_transient` (function, line 974) `int unit_make_transient(Unit *u);`
  - `unit_add_mounts_for` (function, line 976) `int unit_add_mounts_for(Unit *u, const char *path, UnitDependencyMask mask, UnitMountDependencyType type);`
  - `unit_type_supported` (function, line 978) `bool unit_type_supported(UnitType t);`
  - `unit_is_pristine` (function, line 980) `bool unit_is_pristine(Unit *u);`
  - `unit_is_unneeded` (function, line 982) `bool unit_is_unneeded(Unit *u);`
  - `unit_is_upheld_by_active` (function, line 984) `bool unit_is_upheld_by_active(Unit *u, Unit **ret_culprit);`
  - `unit_is_bound_by_inactive` (function, line 985) `bool unit_is_bound_by_inactive(Unit *u, Unit **ret_culprit);`
  - `unit_control_pid` (function, line 986) `PidRef* unit_control_pid(Unit *u);`
  - `unit_main_pid_full` (function, line 988) `PidRef* unit_main_pid_full(Unit *u, bool *ret_is_alien);`
  - `unit_warn_if_dir_nonempty` (function, line 992) `void unit_warn_if_dir_nonempty(Unit *u, const char* where);`
  - `unit_log_noncanonical_mount_path` (function, line 994) `int unit_log_noncanonical_mount_path(Unit *u, const char *where);`
  - `unit_fail_if_noncanonical_mount_path` (function, line 995) `int unit_fail_if_noncanonical_mount_path(Unit *u, const char* where);`
  - `unit_test_start_limit` (function, line 996) `int unit_test_start_limit(Unit *u);`
  - `unit_ref_uid_gid` (function, line 998) `int unit_ref_uid_gid(Unit *u, uid_t uid, gid_t gid);`
  - `unit_unref_uid_gid` (function, line 1000) `void unit_unref_uid_gid(Unit *u, bool destroy_now);`
  - `unit_notify_user_lookup` (function, line 1001) `void unit_notify_user_lookup(Unit *u, uid_t uid, gid_t gid);`
  - `unit_set_invocation_id` (function, line 1003) `int unit_set_invocation_id(Unit *u, sd_id128_t id);`
  - `unit_acquire_invocation_id` (function, line 1005) `int unit_acquire_invocation_id(Unit *u);`
  - `unit_set_exec_params` (function, line 1006) `int unit_set_exec_params(Unit *u, ExecParameters *p);`
  - `unit_fork_helper_process_full` (function, line 1008) `int unit_fork_helper_process_full(Unit *u, const char *name, bool into_cgroup, ForkFlags flags, PidRef *ret);`
  - `unit_fork_helper_process` (function, line 1010) `int unit_fork_helper_process(Unit *u, const char *name, bool into_cgroup, PidRef *ret);`
  - `unit_fork_and_watch_rm_rf` (function, line 1011) `int unit_fork_and_watch_rm_rf(Unit *u, char **paths, PidRef *ret);`
  - `unit_remove_dependencies` (function, line 1012) `void unit_remove_dependencies(Unit *u, UnitDependencyMask mask);`
  - `unit_export_state_files` (function, line 1014) `void unit_export_state_files(Unit *u);`
  - `unit_unlink_state_files` (function, line 1016) `void unit_unlink_state_files(Unit *u);`
  - `unit_set_debug_invocation` (function, line 1017) `int unit_set_debug_invocation(Unit *u, bool enable);`
  - `unit_prepare_exec` (function, line 1019) `int unit_prepare_exec(Unit *u);`
  - `unit_warn_leftover_processes` (function, line 1021) `int unit_warn_leftover_processes(Unit *u, bool start);`
  - `unit_needs_console` (function, line 1023) `bool unit_needs_console(Unit *u);`
  - `unit_pid_attachable` (function, line 1025) `int unit_pid_attachable(Unit *unit, PidRef *pid, sd_bus_error *reterr_error);`
  - `unit_get_log_level_max` (function, line 1031) `int unit_get_log_level_max(const Unit *u);`
  - `unit_log_level_test` (function, line 1033) `bool unit_log_level_test(const Unit *u, int level);`
  - `unit_log_skip` (function, line 1038) `void unit_log_skip(Unit *u, const char *result);`
  - `unit_log_success` (function, line 1039) `void unit_log_success(Unit *u);`
  - `unit_log_failure` (function, line 1040) `void unit_log_failure(Unit *u, const char *result);`
  - `unit_log_process_exit` (function, line 1047) `void unit_log_process_exit(Unit *u, const char *kind, const char *command, bool success, int code, int status);`
  - `unit_exit_status` (function, line 1049) `int unit_exit_status(Unit *u);`
  - `unit_success_action_exit_status` (function, line 1051) `int unit_success_action_exit_status(Unit *u);`
  - `unit_failure_action_exit_status` (function, line 1052) `int unit_failure_action_exit_status(Unit *u);`
  - `unit_test_trigger_loaded` (function, line 1053) `int unit_test_trigger_loaded(Unit *u);`
  - `unit_destroy_runtime_data` (function, line 1055) `void unit_destroy_runtime_data(Unit *u, const ExecContext *context, bool destroy_runtime_dir);`
  - `unit_clean` (function, line 1057) `int unit_clean(Unit *u, ExecCleanMask mask);`
  - `unit_can_clean` (function, line 1058) `int unit_can_clean(Unit *u, ExecCleanMask *ret_mask);`
  - `unit_can_start_refuse_manual` (function, line 1059) `bool unit_can_start_refuse_manual(Unit *u);`
  - `unit_can_stop_refuse_manual` (function, line 1061) `bool unit_can_stop_refuse_manual(Unit *u);`
  - `unit_can_isolate_refuse_manual` (function, line 1062) `bool unit_can_isolate_refuse_manual(Unit *u);`
  - `unit_can_freeze` (function, line 1063) `bool unit_can_freeze(const Unit *u);`
  - `unit_freezer_action` (function, line 1065) `int unit_freezer_action(Unit *u, FreezerAction action);`
  - `unit_next_freezer_state` (function, line 1066) `void unit_next_freezer_state(Unit *u, FreezerAction action, FreezerState *ret_next, FreezerState *ret_objective);`
  - `unit_set_freezer_state` (function, line 1067) `void unit_set_freezer_state(Unit *u, FreezerState state);`
  - `unit_freezer_complete` (function, line 1068) `void unit_freezer_complete(Unit *u, FreezerState kernel_state);`
  - `unit_can_live_mount` (function, line 1069) `int unit_can_live_mount(Unit *u, sd_bus_error *reterr_error);`
  - `unit_live_mount` (function, line 1071) `int unit_live_mount( Unit *u, const char *src, const char *dst, sd_bus_message *message, MountInNamespaceFlags flags, const MountOptions *options, sd_bus_error *reterr_error);`
  - `unit_find_failed_condition` (function, line 1079) `Condition *unit_find_failed_condition(Unit *u);`
  - `unit_arm_timer` (function, line 1081) `int unit_arm_timer(Unit *u, sd_event_source **source, bool relative, usec_t usec, sd_event_time_handler_t handler);`
  - `unit_passes_filter` (function, line 1083) `bool unit_passes_filter(Unit *u, char * const *states, char * const *patterns);`
  - `unit_compare_priority` (function, line 1085) `int unit_compare_priority(Unit *a, Unit *b);`
  - `unit_log_field` (function, line 1087) `const char* unit_log_field(const Unit *u);`
  - `unit_invocation_log_field` (function, line 1089) `const char* unit_invocation_log_field(const Unit *u);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 1090) `DECLARE_STRING_TABLE_LOOKUP(unit_mount_dependency_type, UnitMountDependencyType);`
  - `unit_queue_job_check_and_mangle_type` (function, line 1095) `int unit_queue_job_check_and_mangle_type(Unit *u, JobType *type, bool reload_if_possible, sd_bus_error *reterr_error);`
  - `parse_unit_marker` (function, line 1097) `int parse_unit_marker(const char *marker, unsigned *settings, unsigned *mask);`
  - `unit_normalize_markers` (function, line 1099) `unsigned unit_normalize_markers(unsigned existing_markers, unsigned new_markers);`
  - `LOG_CONTEXT_SET_LOG_LEVEL` (function, line 1112) `LOG_CONTEXT_SET_LOG_LEVEL(unit_get_log_level_max(_u));`
  - `LOG_CONTEXT_PUSH_IOV` (function, line 1114) `LOG_CONTEXT_PUSH_IOV(_c ? _c->log_extra_fields : NULL, \ _c ? _c->n_log_extra_fields : 0);`
  - `log_internal` (function, line 1117) `log_internal(_l, error, PROJECT_FILE, __LINE__, __func__, ##__VA_ARGS__);`
  - `ASSERT_NON_ZERO` (function, line 1123) `ASSERT_NON_ZERO(_error);`
  - `log_unit_full_errno_zerook` (function, line 1124) `log_unit_full_errno_zerook(unit, level, _error, ##__VA_ARGS__);`
  - `log_struct_errno` (function, line 1157) `log_struct_errno(_l, error, __VA_ARGS__, LOG_UNIT_ID(_u));`
  - `log_struct_iovec_errno` (function, line 1170) `log_struct_iovec_errno(_l, error, iovec, n_iovec);`
  - `assert_se` (function, line 1219) `assert_se(data.n_restart++ < MAX_FOREACH_DEPENDENCY_RESTART);`
  - `hashmap_iterate` (function, line 1242) `hashmap_iterate(data.by_unit, \ &data.by_unit_iterator, \ NULL, \ (const void**) data.current_unit);`
  - `_UNIT_FOREACH_DEPENDENCY` (function, line 1249) `_UNIT_FOREACH_DEPENDENCY(other, u, match_atom, false, UNIQ_T(data, UNIQ)) #define UNIT_FOREACH_DEPENDENCY_SAFE(other, u, match_atom) \ _UNIT_FOREACH_DEPENDENCY(other, u, match_atom, true, UNIQ_T(data,`
  - `LOG_CONTEXT_PUSH_KEY_VALUE` (function, line 1256) `LOG_CONTEXT_PUSH_KEY_VALUE(unit_log_field(u), u->id);`
  - `activation_details_vtable` (variable, line 198) `extern const ActivationDetailsVTable * const activation_details_vtable[_UNIT_TYPE_MAX];`
  - `unit_vtable` (variable, line 774) `extern const UnitVTable * const unit_vtable[_UNIT_TYPE_MAX];`
  - `DEFINE_ACTIVATION_DETAILS_CAST` (macro, line 148) `#define DEFINE_ACTIVATION_DETAILS_CAST(UPPERCASE, MixedCase, UNIT_TYPE)`
  - `ACTIVATION_DETAILS` (macro, line 157) `#define ACTIVATION_DETAILS(u)`
  - `DEFINE_CAST` (macro, line 782) `#define DEFINE_CAST(UPPERCASE, MixedCase)`
  - `UNIT` (macro, line 791) `#define UNIT(u)`
  - `UNIT_HAS_EXEC_CONTEXT` (macro, line 797) `#define UNIT_HAS_EXEC_CONTEXT(u)`
  - `UNIT_HAS_CGROUP_CONTEXT` (macro, line 799) `#define UNIT_HAS_CGROUP_CONTEXT(u)`
  - `UNIT_HAS_KILL_CONTEXT` (macro, line 800) `#define UNIT_HAS_KILL_CONTEXT(u)`
  - `UNIT_DEREF` (macro, line 951) `#define UNIT_DEREF(ref)`
  - `UNIT_ISSET` (macro, line 953) `#define UNIT_ISSET(ref)`
  - `LOG_EXTRA_FIELDS_MAX` (macro, line 1104) `#define LOG_EXTRA_FIELDS_MAX`
  - `log_unit_full_errno_zerook` (macro, line 1107) `#define log_unit_full_errno_zerook(unit, level, error, ...)`
  - `log_unit_full_errno` (macro, line 1119) `#define log_unit_full_errno(unit, level, error, ...)`
  - `log_unit_full` (macro, line 1126) `#define log_unit_full(unit, level, ...)`
  - `log_unit_debug` (macro, line 1128) `#define log_unit_debug(unit, ...)`
  - `log_unit_info` (macro, line 1130) `#define log_unit_info(unit, ...)`
  - `log_unit_notice` (macro, line 1131) `#define log_unit_notice(unit, ...)`
  - `log_unit_warning` (macro, line 1132) `#define log_unit_warning(unit, ...)`
  - `log_unit_error` (macro, line 1133) `#define log_unit_error(unit, ...)`
  - `log_unit_debug_errno` (macro, line 1134) `#define log_unit_debug_errno(unit, error, ...)`
  - `log_unit_info_errno` (macro, line 1136) `#define log_unit_info_errno(unit, error, ...)`
  - `log_unit_notice_errno` (macro, line 1137) `#define log_unit_notice_errno(unit, error, ...)`
  - `log_unit_warning_errno` (macro, line 1138) `#define log_unit_warning_errno(unit, error, ...)`
  - `log_unit_error_errno` (macro, line 1139) `#define log_unit_error_errno(unit, error, ...)`
  - `log_unit_trace` (macro, line 1142) `#  define log_unit_trace(...)`
  - `log_unit_trace_errno` (macro, line 1143) `#  define log_unit_trace_errno(...)`
  - `log_unit_trace` (macro, line 1145) `#  define log_unit_trace(...)`
  - `log_unit_trace_errno` (macro, line 1146) `#  define log_unit_trace_errno(e, ...)`
  - `log_unit_struct_errno` (macro, line 1148) `#define log_unit_struct_errno(unit, level, error, ...)`
  - `log_unit_struct` (macro, line 1159) `#define log_unit_struct(unit, level, ...)`
  - `log_unit_struct_iovec_errno` (macro, line 1161) `#define log_unit_struct_iovec_errno(unit, level, error, iovec, n_iovec)`
  - `log_unit_struct_iovec` (macro, line 1172) `#define log_unit_struct_iovec(unit, level, iovec, n_iovec)`
  - `LOG_UNIT_MESSAGE` (macro, line 1176) `#define LOG_UNIT_MESSAGE(unit, fmt, ...)`
  - `LOG_UNIT_ID` (macro, line 1177) `#define LOG_UNIT_ID(unit)`
  - `LOG_UNIT_INVOCATION_ID` (macro, line 1178) `#define LOG_UNIT_INVOCATION_ID(unit)`
  - `MAX_FOREACH_DEPENDENCY_RESTART` (macro, line 1197) `#define MAX_FOREACH_DEPENDENCY_RESTART`
  - `_UNIT_FOREACH_DEPENDENCY` (macro, line 1202) `#define _UNIT_FOREACH_DEPENDENCY(other, u, ma, restart, data)`
  - `UNIT_FOREACH_DEPENDENCY` (macro, line 1248) `#define UNIT_FOREACH_DEPENDENCY(other, u, match_atom)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (macro, line 1250) `#define UNIT_FOREACH_DEPENDENCY_SAFE(other, u, match_atom)`
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 1252) `#define _LOG_CONTEXT_PUSH_UNIT(unit, u, c)`
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 1260) `#define LOG_CONTEXT_PUSH_UNIT(unit)`
- Depends on: `src/basic/hashmap.h`, `src/basic/iterator.h`, `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/core/core-forward.h`, `src/core/emergency-action.h`, `src/core/execute.h`, `src/core/job.h`, `src/core/kill.h`, `src/core/unit-dependency-atom.h`, `src/shared/install.h`, `src/shared/journal-importer.h`, `src/shared/unit-file.h`, `src/systemd/sd-id128.h`
- Imported by: `src/core/all-units.h`, `src/core/automount.c`, `src/core/automount.h`, `src/core/bpf-bind-iface.c`, `src/core/bpf-firewall.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-fs.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/dbus-execute.c`, `src/core/dbus-mount.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-swap.c`, `src/core/dbus-timer.c`, `src/core/dbus-util.c`, `src/core/dbus-util.h`, `src/core/device.c`, `src/core/device.h`, `src/core/exec-credential.c`, `src/core/execute-serialize.c`, `src/core/job.c`, `src/core/load-dropin.c`, `src/core/manager.h`, `src/core/mount.c`, `src/core/mount.h`, `src/core/path.c`, `src/core/path.h`, `src/core/scope.c`, `src/core/scope.h`, `src/core/selinux-access.c`, `src/core/service.c`, `src/core/service.h`, `src/core/slice.c`, `src/core/slice.h`, `src/core/socket.c`, `src/core/socket.h`, `src/core/swap.c`, `src/core/swap.h`, `src/core/target.c`, `src/core/target.h`, `src/core/timer.c`, `src/core/timer.h`, `src/core/unit-printf.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-execute.c`, `src/core/varlink-metrics.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-cgroup-mask.c`, `src/test/test-core-unit.c`, `src/test/test-execute.c`, `src/test/test-job-type.c`, `src/test/test-path.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-name.c`

## src/core/varlink-cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `tasks_max_build_json` (function, line 15) `static int tasks_max_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `io_device_weights_build_json` (function, line 32) `static int io_device_weights_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 40) `LIST_FOREACH(device_weights, w, weights)`
  - `io_device_limits_build_json` (function, line 53) `static int io_device_limits_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 64) `LIST_FOREACH(device_limits, l, limits)`
  - `io_device_latencies_build_json` (function, line 80) `static int io_device_latencies_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 88) `LIST_FOREACH(device_latencies, l, latencies)`
  - `ip_address_access_build_json` (function, line 101) `static int ip_address_access_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `SET_FOREACH` (function, line 111) `SET_FOREACH(i, prefixes)`
  - `socket_bind_build_json` (function, line 124) `static int socket_bind_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 132) `LIST_FOREACH(socket_bind_items, i, items)`
  - `nft_set_build_json` (function, line 147) `static int nft_set_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 155) `FOREACH_ARRAY(nft_set, c->sets, c->n_sets)`
  - `bpf_program_build_json` (function, line 170) `static int bpf_program_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 178) `LIST_FOREACH(programs, p, programs)`
  - `device_allow_build_json` (function, line 191) `static int device_allow_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 196) `LIST_FOREACH(device_allow, a, allow)`
  - `controllers_build_json` (function, line 209) `static int controllers_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `unit_cgroup_context_build_json` (function, line 230) `int unit_cgroup_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `memory_accounting_metric_build_json` (function, line 332) `static int memory_accounting_metric_build_json(sd_json_variant **ret, const char *name, void *use...`
  - `memory_available_build_json` (function, line 360) `static int memory_available_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_limit_build_json` (function, line 384) `static int effective_limit_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpu_usage_build_json` (function, line 408) `static int cpu_usage_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_cpuset_build_json` (function, line 432) `static int effective_cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata, c...`
  - `effective_cpus_build_json` (function, line 452) `static inline int effective_cpus_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_mems_build_json` (function, line 456) `static inline int effective_mems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `tasks_current_build_json` (function, line 460) `static int tasks_current_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `get_ip_counter_build_json` (function, line 484) `static int get_ip_counter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `get_io_counter_build_json` (function, line 512) `static int get_io_counter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `unit_cgroup_runtime_build_json` (function, line 540) `int unit_cgroup_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `assert` (function, line 18) `assert(ret);`
  - `sd_json_buildo` (function, line 26) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_UNSIGNED("value", tasks_max->value), SD_JSON_BUILD_PAIR_UNSIGNED("scale", tasks_max->scale));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 44) `SD_JSON_BUILD_PAIR_STRING("path", w->path), SD_JSON_BUILD_PAIR_UNSIGNED("weight", w->weight));`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 114) `SD_JSON_BUILD_PAIR_INTEGER("family", i->family), JSON_BUILD_PAIR_IN_ADDR("address", i->family, &i->address), SD_JSON_BUILD_PAIR_UNSIGNED("prefixLength", i->prefixlen));`
  - `sd_json_variant_new_unsigned` (function, line 353) `return sd_json_variant_new_unsigned(ret, value);`
  - `cpuset_build_json` (function, line 449) `return cpuset_build_json(ret, name, &cpus);`
- Depends on: `src/basic/path-util.h`, `src/basic/set.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/core/varlink-cgroup.h`, `src/core/varlink-common.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bpf-program.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/ip-protocol-list.h`, `src/systemd/sd-json.h`

## src/core/varlink-cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_cgroup_context_build_json` (function, line 5) `int unit_cgroup_context_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `unit_cgroup_runtime_build_json` (function, line 7) `int unit_cgroup_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-cgroup.c`, `src/core/varlink-unit.c`

## src/core/varlink-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_error_id_from_bus_error` (function, line 11) `const char* varlink_error_id_from_bus_error(const sd_bus_error *e)`
  - `rlimit_build_json` (function, line 31) `int rlimit_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `rlimit_table_build_json` (function, line 62) `int rlimit_table_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpuset_build_json` (function, line 82) `int cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `assert` (function, line 35) `assert(ret);`
  - `log_debug_errno` (function, line 45) `log_debug_errno(errno, "Failed to getrlimit(%s), ignoring: %m", name);`
  - `sd_json_buildo` (function, line 57) `return sd_json_buildo(ret, JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("soft", rl->rlim_cur, RLIM_INFINITY), JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("hard", rl->rlim_max, RLIM_INFINITY));`
  - `JSON_BUILD_PAIR_CALLBACK_NON_NULL` (function, line 73) `JSON_BUILD_PAIR_CALLBACK_NON_NULL(rlimit_to_string(i), rlimit_build_json, rl[i]));`
  - `sd_json_variant_new_array_bytes` (function, line 100) `return sd_json_variant_new_array_bytes(ret, array, allocated);`
- Depends on: `src/basic/rlimit-util.h`, `src/core/varlink-common.h`, `src/core/varlink-unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cpu-set-util.h`, `src/systemd/sd-bus.h`

## src/core/varlink-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rlimit_build_json` (function, line 5) `int rlimit_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `rlimit_table_build_json` (function, line 7) `int rlimit_table_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `cpuset_build_json` (function, line 8) `int cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `varlink_error_id_from_bus_error` (function, line 9) `const char* varlink_error_id_from_bus_error(const sd_bus_error *e);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-cgroup.c`, `src/core/varlink-common.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`

## src/core/varlink-dynamic-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 15)
  - `build_user_json` (function, line 24) `static int build_user_json(const char *user_name, uid_t uid, sd_json_variant **ret)`
  - `user_match_lookup_parameters` (function, line 41) `static bool user_match_lookup_parameters(LookupParameters *p, const char *name, uid_t uid)`
  - `vl_method_get_user_record` (function, line 53) `int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `HASHMAP_FOREACH` (function, line 91) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `build_group_json` (function, line 135) `static int build_group_json(const char *group_name, gid_t gid, sd_json_variant **ret)`
  - `group_match_lookup_parameters` (function, line 148) `static bool group_match_lookup_parameters(LookupParameters *p, const char *name, gid_t gid)`
  - `vl_method_get_group_record` (function, line 160) `int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `HASHMAP_FOREACH` (function, line 198) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `vl_method_get_memberships` (function, line 244) `int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `assert` (function, line 26) `assert(user_name);`
  - `sd_json_buildo` (function, line 29) `return sd_json_buildo(ret, SD_JSON_BUILD_PAIR("record", SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_STRING("userName", user_name), SD_JSON_BUILD_PAIR_UNSIGNED("uid", uid), SD_JSON_BUILD_PAIR_UNSIGNED("gi`
  - `sd_varlink_reply` (function, line 132) `return sd_varlink_reply(link, v);`
  - `sd_varlink_error` (function, line 267) `return sd_varlink_error(link, "io.systemd.UserDatabase.NoRecordFound", NULL);`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/core/dynamic-user.h`, `src/core/manager.h`, `src/core/varlink-dynamic-user.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_get_user_record` (function, line 5) `int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_group_record` (function, line 7) `int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_memberships` (function, line 8) `int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-dynamic-user.c`, `src/core/varlink.c`

## src/core/varlink-execute.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `working_directory_build_json` (function, line 29) `static int working_directory_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `json_append_mount_options` (function, line 47) `static int json_append_mount_options(sd_json_variant **v, MountOptions *options)`
  - `root_image_options_build_json` (function, line 70) `static int root_image_options_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `image_policy_build_json` (function, line 84) `static int image_policy_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `bind_paths_build_json` (function, line 99) `static int bind_paths_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 109) `FOREACH_ARRAY(i, c->bind_mounts, c->n_bind_mounts)`
  - `mount_images_build_json` (function, line 126) `static int mount_images_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 134) `FOREACH_ARRAY(i, c->mount_images, c->n_mount_images)`
  - `extension_images_build_json` (function, line 155) `static int extension_images_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 163) `FOREACH_ARRAY(i, c->extension_images, c->n_extension_images)`
  - `capability_set_build_json` (function, line 183) `static int capability_set_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `secure_bits_build_json` (function, line 203) `static int secure_bits_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `rlimit_table_with_defaults_build_json` (function, line 223) `static int rlimit_table_with_defaults_build_json(sd_json_variant **ret, const char *name, void *u...`
  - `cpu_sched_class_build_json` (function, line 251) `static int cpu_sched_class_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpu_affinity_build_json` (function, line 267) `static int cpu_affinity_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `numa_policy_build_json` (function, line 302) `static int numa_policy_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `numa_mask_build_json` (function, line 317) `static int numa_mask_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `ioprio_class_build_json` (function, line 332) `static int ioprio_class_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `exec_dir_build_json` (function, line 348) `static int exec_dir_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 362) `FOREACH_ARRAY(dir, exec_dir->items, exec_dir->n_items)`
  - `temporary_filesystems_build_json` (function, line 383) `static int temporary_filesystems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 391) `FOREACH_ARRAY(t, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `address_families_build_json` (function, line 404) `static int address_families_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `restrict_filesystems_build_json` (function, line 426) `static int restrict_filesystems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `namespace_flags_build_json` (function, line 448) `static int namespace_flags_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `private_bpf_delegate_commands_build_json` (function, line 468) `static int private_bpf_delegate_commands_build_json(sd_json_variant **ret, const char *name, void...`
  - `private_bpf_delegate_maps_build_json` (function, line 480) `static int private_bpf_delegate_maps_build_json(sd_json_variant **ret, const char *name, void *us...`
  - `private_bpf_delegate_programs_build_json` (function, line 492) `static int private_bpf_delegate_programs_build_json(sd_json_variant **ret, const char *name, void...`
  - `private_bpf_delegate_attachments_build_json` (function, line 504) `static int private_bpf_delegate_attachments_build_json(sd_json_variant **ret, const char *name, v...`
  - `syscall_filter_build_json` (function, line 516) `static int syscall_filter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_error_number_build_json` (function, line 538) `static int syscall_error_number_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_archs_build_json` (function, line 552) `static int syscall_archs_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_log_build_json` (function, line 571) `static int syscall_log_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `environment_files_build_json` (function, line 593) `static int environment_files_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `STRV_FOREACH` (function, line 601) `STRV_FOREACH(j, environment_files)`
  - `log_level_build_json` (function, line 618) `static int log_level_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `log_extra_fields_build_json` (function, line 638) `static int log_extra_fields_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 646) `FOREACH_ARRAY(i, c->log_extra_fields, c->n_log_extra_fields)`
  - `log_filter_patterns_build_json` (function, line 661) `static int log_filter_patterns_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `SET_FOREACH` (function, line 670) `SET_FOREACH(pattern, c->log_filter_allowed_patterns)`
  - `SET_FOREACH` (function, line 679) `SET_FOREACH(pattern, c->log_filter_denied_patterns)`
  - `syslog_facility_build_json` (function, line 692) `static int syslog_facility_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `load_credential_build_json` (function, line 707) `static int load_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 718) `HASHMAP_FOREACH(lc, load_credentials)`
  - `import_credential_build_json` (function, line 733) `static int import_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `ORDERED_SET_FOREACH` (function, line 741) `ORDERED_SET_FOREACH(ic, import_credentials)`
  - `set_credential_build_json` (function, line 754) `static int set_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 765) `HASHMAP_FOREACH(sc, set_credentials)`
  - `unit_exec_context_build_json` (function, line 780) `int unit_exec_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `assert` (function, line 32) `assert(ret);`
  - `sd_json_buildo` (function, line 41) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_STRING("path", wd), SD_JSON_BUILD_PAIR_BOOLEAN("missingOK", c->working_directory_missing_ok));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 62) `SD_JSON_BUILD_PAIR_STRING("partitionDesignator", partition_designator_to_string(j)), SD_JSON_BUILD_PAIR_STRING("options", options->options[j]));`
  - `sd_json_variant_new_string` (function, line 96) `return sd_json_variant_new_string(ret, s);`
  - `sd_json_variant_new_array_strv` (function, line 200) `return sd_json_variant_new_array_strv(ret, l);`
  - `getrlimit` (function, line 229) `* back directly to getrlimit() without considering Manager's defaults */ Unit *u = ASSERT_PTR(userdata);`
  - `JSON_BUILD_PAIR_CALLBACK_NON_NULL` (function, line 243) `JSON_BUILD_PAIR_CALLBACK_NON_NULL(rlimit_to_string(i), rlimit_build_json, c->rlimit[i] ?: m->defaults.rlimit[i]));`
  - `cpuset_build_json` (function, line 329) `return cpuset_build_json(ret, /* name= */ NULL, &c->numa_policy.nodes);`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 674) `SD_JSON_BUILD_PAIR_BOOLEAN("isAllowList", true), SD_JSON_BUILD_PAIR_STRING("pattern", pattern));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/errno-list.h`, `src/basic/mountpoint-util.h`, `src/basic/ordered-set.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/namespace.h`, `src/core/unit.h`, `src/core/varlink-common.h`, `src/core/varlink-execute.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/ioprio-util.h`, `src/shared/nsflags.h`, `src/shared/securebits-util.h`, `src/systemd/sd-json.h`

## src/core/varlink-execute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_exec_context_build_json` (function, line 5) `int unit_exec_context_build_json(sd_json_variant **ret, const char *name, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/core/varlink-execute.c`, `src/core/varlink-unit.c`

## src/core/varlink-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_environment_build_json` (function, line 33) `static int manager_environment_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `log_level_build_json` (function, line 52) `static int log_level_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `manager_context_build_json` (function, line 79) `static int manager_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `transactions_with_cycle_build_json` (function, line 125) `static int transactions_with_cycle_build_json(sd_json_variant **ret, const char *name, void *user...`
  - `SET_FOREACH` (function, line 134) `SET_FOREACH(id, ids)`
  - `manager_runtime_build_json` (function, line 143) `static int manager_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `vl_method_describe_manager` (function, line 193) `int vl_method_describe_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `varlink_log_caller` (function, line 214) `static void varlink_log_caller(sd_varlink *link, Manager *manager, const char *method)`
  - `vl_method_reload_manager` (function, line 229) `int vl_method_reload_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_reexecute_manager` (function, line 273) `int vl_method_reexecute_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_enqueue_marked_jobs_manager` (function, line 312) `int vl_method_enqueue_marked_jobs_manager(sd_varlink *link, sd_json_variant *parameters, sd_varli...`
  - `HASHMAP_FOREACH_KEY` (function, line 346) `HASHMAP_FOREACH_KEY(u, k, manager->units)`
  - `manager_do_set_objective` (function, line 405) `static int manager_do_set_objective(sd_varlink *link, sd_json_variant *parameters, ManagerObjecti...`
  - `vl_method_poweroff_manager` (function, line 460) `int vl_method_poweroff_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_reboot_manager` (function, line 464) `int vl_method_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_halt_manager` (function, line 468) `int vl_method_halt_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_kexec_manager` (function, line 472) `int vl_method_kexec_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_soft_reboot_manager` (function, line 476) `int vl_method_soft_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `assert` (function, line 38) `assert(ret);`
  - `sd_json_variant_new_array_strv` (function, line 49) `return sd_json_variant_new_array_strv(ret, l);`
  - `sd_json_buildo` (function, line 86) `return sd_json_buildo( ASSERT_PTR(ret), SD_JSON_BUILD_PAIR_BOOLEAN("ShowStatus", manager_get_show_status_on(m)), JSON_BUILD_PAIR_CALLBACK_NON_NULL("LogLevel", log_level_build_json, m), SD_JSON_BUILD_P`
  - `SD_JSON_BUILD_PAIR_CALLBACK` (function, line 207) `SD_JSON_BUILD_PAIR_CALLBACK("context", manager_context_build_json, manager), SD_JSON_BUILD_PAIR_CALLBACK("runtime", manager_runtime_build_json, manager));`
  - `sd_varlink_reply` (function, line 211) `return sd_varlink_reply(link, v);`
  - `manager_log_caller` (function, line 226) `manager_log_caller(manager, &pidref, method);`
  - `log_warning` (function, line 258) `log_warning("Reloading request rejected due to rate limit.");`
  - `sd_varlink_error` (function, line 259) `return sd_varlink_error(link, VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED, NULL);`
  - `log_info` (function, line 340) `log_info("Queuing reload/restart jobs for marked units%s", glyph(GLYPH_ELLIPSIS));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 392) `SD_JSON_BUILD_PAIR_STRING("unitID", u->id), JSON_BUILD_PAIR_STRING_NON_EMPTY("error", error_id), JSON_BUILD_PAIR_STRING_NON_EMPTY("errorMessage", error_msg));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/bitfield.h`, `src/basic/confidential-virt.h`, `src/basic/errno-util.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/virt.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/taint.h`, `src/core/varlink-common.h`, `src/core/varlink-manager.h`, `src/core/varlink-unit.h`, `src/include/musl/sys/prctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/watchdog.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_describe_manager` (function, line 7) `int vl_method_describe_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reexecute_manager` (function, line 9) `int vl_method_reexecute_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reload_manager` (function, line 10) `int vl_method_reload_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_enqueue_marked_jobs_manager` (function, line 11) `int vl_method_enqueue_marked_jobs_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_poweroff_manager` (function, line 12) `int vl_method_poweroff_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reboot_manager` (function, line 13) `int vl_method_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_halt_manager` (function, line 14) `int vl_method_halt_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_kexec_manager` (function, line 15) `int vl_method_kexec_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_soft_reboot_manager` (function, line 16) `int vl_method_soft_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED` (macro, line 5) `#define VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-manager.c`, `src/core/varlink.c`

## src/core/varlink-metrics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_active_state_build_json` (function, line 13) `static int unit_active_state_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 21) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `unit_load_state_build_json` (function, line 38) `static int unit_load_state_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 46) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `nrestarts_build_json` (function, line 63) `static int nrestarts_build_json(MetricFamilyContext *context, void *userdata)`
  - `LIST_FOREACH` (function, line 69) `LIST_FOREACH(units_by_type, unit, manager->units_by_type[UNIT_SERVICE])`
  - `units_by_type_total_build_json` (function, line 79) `static int units_by_type_total_build_json(MetricFamilyContext *context, void *userdata)`
  - `units_by_state_total_build_json` (function, line 108) `static int units_by_state_total_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 119) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `vl_method_describe_metrics` (function, line 180) `int vl_method_describe_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_list_metrics` (function, line 184) `int vl_method_list_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `assert` (function, line 19) `assert(context);`
  - `unit_active_state_to_string` (function, line 30) `unit_active_state_to_string(unit_active_state(unit)), /* fields= */ NULL);`
  - `unit_load_state_to_string` (function, line 55) `unit_load_state_to_string(unit->load_state), /* fields= */ NULL);`
  - `metrics_method_describe` (function, line 182) `return metrics_method_describe(metric_family_table, link, parameters, flags, userdata);`
  - `metrics_method_list` (function, line 186) `return metrics_method_list(metric_family_table, link, parameters, flags, userdata);`
- Depends on: `src/basic/hashmap.h`, `src/basic/unit-def.h`, `src/core/manager.h`, `src/core/service.h`, `src/core/unit.h`, `src/core/varlink-metrics.h`, `src/shared/metrics.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_list_metrics` (function, line 7) `int vl_method_list_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_describe_metrics` (function, line 9) `int vl_method_describe_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `METRIC_IO_SYSTEMD_MANAGER_PREFIX` (macro, line 5) `#define METRIC_IO_SYSTEMD_MANAGER_PREFIX`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-metrics.c`, `src/core/varlink.c`

## src/core/varlink-unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UnitLookupParameters` (struct, line 399)
  - `UnitSetPropertiesParameters` (struct, line 571)
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 27) `SD_JSON_BUILD_PAIR_CONDITION(value > EMERGENCY_ACTION_NONE, name, SD_JSON_BUILD_STRING(emergency_...`
  - `HASHMAP_FOREACH_KEY` (function, line 44) `HASHMAP_FOREACH_KEY(value, other, unit_get_dependencies(u, d))`
  - `unit_mounts_for_build_json` (function, line 53) `static int unit_mounts_for_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 73) `HASHMAP_FOREACH_KEY(value, p, mounts_for[d])`
  - `unit_conditions_build_json` (function, line 83) `static int unit_conditions_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 91) `LIST_FOREACH(conditions, c, list)`
  - `unit_context_build_json` (function, line 107) `static int unit_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `can_clean_build_json` (function, line 205) `static int can_clean_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `markers_build_json` (function, line 236) `static int markers_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `BIT_FOREACH` (function, line 243) `BIT_FOREACH(m, *markers)`
  - `activation_details_build_json` (function, line 253) `static int activation_details_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `STRV_FOREACH_PAIR` (function, line 266) `STRV_FOREACH_PAIR(key, value, pairs)`
  - `unit_runtime_build_json` (function, line 278) `static int unit_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `list_unit_one` (function, line 314) `static int list_unit_one(sd_varlink *link, Unit *unit)`
  - `list_unit_one_with_selinux_access_check` (function, line 323) `static int list_unit_one_with_selinux_access_check(sd_varlink *link, Unit *unit)`
  - `lookup_unit_by_pidref` (function, line 338) `static int lookup_unit_by_pidref(sd_varlink *link, Manager *manager, PidRef *pidref, Unit **ret_u...`
  - `load_unit_and_check` (function, line 364) `static int load_unit_and_check(sd_varlink *link, Manager *manager, const char *name, Unit **ret_u...`
  - `unit_lookup_parameters_done` (function, line 404) `static void unit_lookup_parameters_done(UnitLookupParameters *p)`
  - `varlink_error_conflict_lookup_parameters` (function, line 409) `static int varlink_error_conflict_lookup_parameters(sd_varlink *v, const UnitLookupParameters *p)`
  - `lookup_unit_by_parameters` (function, line 419) `static int lookup_unit_by_parameters(
                sd_varlink *link,
                Manager *...`
  - `vl_method_list_units` (function, line 483) `int vl_method_list_units(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `HASHMAP_FOREACH_KEY` (function, line 520) `HASHMAP_FOREACH_KEY(unit, k, manager->units)`
  - `varlink_unit_queue_job_one` (function, line 533) `int varlink_unit_queue_job_one(
                Unit *u,
                JobType type,
          ...`
  - `varlink_error_no_such_unit` (function, line 563) `int varlink_error_no_such_unit(sd_varlink *v, const char *name)`
  - `parse_unit_markers` (function, line 579) `static int parse_unit_markers(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 588) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `unit_dispatch_properties` (function, line 616) `static int unit_dispatch_properties(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `vl_method_set_unit_properties` (function, line 633) `int vl_method_set_unit_properties(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `assert` (function, line 34) `assert(ret);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 95) `SD_JSON_BUILD_PAIR_STRING("type", do_asserts ? assert_type_to_string(c->type) : condition_type_to_string(c->type)), SD_JSON_BUILD_PAIR_BOOLEAN("trigger", c->trigger), SD_JSON_BUILD_PAIR_BOOLEAN("negat`
  - `sd_json_buildo` (function, line 114) `return sd_json_buildo( ASSERT_PTR(ret), SD_JSON_BUILD_PAIR_STRING("Type", unit_type_to_string(u->type)), SD_JSON_BUILD_PAIR_STRING("ID", u->id), SD_JSON_BUILD_PAIR_CONDITION(!set_isempty(u->aliases), `
  - `sd_varlink_replybo` (function, line 318) `return sd_varlink_replybo(link, SD_JSON_BUILD_PAIR_CALLBACK("context", unit_context_build_json, unit), SD_JSON_BUILD_PAIR_CALLBACK("runtime", unit_runtime_build_json, unit));`
  - `pidref_done` (function, line 407) `pidref_done(&p->pidref);`
  - `log_debug` (function, line 411) `log_debug("Unit lookup by parameters name='%s' pid='"PID_FMT"' cgroup='%s' invocationID='%s' resulted in multiple different units.", strnull(p->name), pidref_is_automatic(&p->pidref) ? 0 : pidref_is_s`
  - `bus_job_send_pending_change_signal` (function, line 556) `bus_job_send_pending_change_signal(j, /* including_new= */ true);`
  - `sd_varlink_errorbo` (function, line 565) `return sd_varlink_errorbo( ASSERT_PTR(v), VARLINK_ERROR_UNIT_NO_SUCH_UNIT, JSON_BUILD_PAIR_STRING_NON_EMPTY("parameter", name));`
  - `sd_varlink_reply` (function, line 684) `return sd_varlink_reply(link, NULL);`
  - `JSON_BUILD_EMERGENCY_ACTION_NON_EMPTY` (macro, line 25) `#define JSON_BUILD_EMERGENCY_ACTION_NON_EMPTY(name, value)`
- Depends on: `src/basic/bitfield.h`, `src/basic/format-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/core/cgroup.h`, `src/core/dbus-job.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/core/varlink-cgroup.h`, `src/core/varlink-execute.h`, `src/core/varlink-unit.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/condition.h`, `src/shared/install.h`, `src/systemd/sd-json.h`

## src/core/varlink-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_list_units` (function, line 9) `int vl_method_list_units(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `varlink_unit_queue_job_one` (function, line 11) `int varlink_unit_queue_job_one( Unit *u, JobType type, JobMode mode, bool reload_if_possible, uint32_t *ret_job_id, sd_bus_error *reterr_bus_error);`
  - `vl_method_set_unit_properties` (function, line 19) `int vl_method_set_unit_properties(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `varlink_error_no_such_unit` (function, line 21) `int varlink_error_no_such_unit(sd_varlink *v, const char *name);`
  - `VARLINK_ERROR_UNIT_NO_SUCH_UNIT` (macro, line 5) `#define VARLINK_ERROR_UNIT_NO_SUCH_UNIT`
  - `VARLINK_ERROR_UNIT_ONLY_BY_DEPENDENCY` (macro, line 7) `#define VARLINK_ERROR_UNIT_ONLY_BY_DEPENDENCY`
  - `VARLINK_ERROR_UNIT_DBUS_SHUTTING_DOWN` (macro, line 8) `#define VARLINK_ERROR_UNIT_DBUS_SHUTTING_DOWN`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-common.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`

## src/core/varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `build_managed_oom_json_array_element` (function, line 30) `static int build_managed_oom_json_array_element(Unit *u, const char *property, sd_json_variant **...`
  - `build_managed_oom_cgroups_json` (function, line 71) `static int build_managed_oom_cgroups_json(Manager *m, bool allow_empty, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 89) `LIST_FOREACH(units_by_type, u, m->units_by_type[t])`
  - `FOREACH_ELEMENT` (function, line 103) `FOREACH_ELEMENT(i, managed_oom_mode_properties)`
  - `manager_varlink_send_managed_oom_initial` (function, line 136) `static int manager_varlink_send_managed_oom_initial(Manager *m)`
  - `managed_oom_vl_reply` (function, line 159) `static int managed_oom_vl_reply(sd_varlink *link, sd_json_variant *parameters, const char *error_...`
  - `manager_varlink_managed_oom_connect` (function, line 182) `static int manager_varlink_managed_oom_connect(Manager *m)`
  - `manager_varlink_send_managed_oom_update` (function, line 225) `int manager_varlink_send_managed_oom_update(Unit *u)`
  - `FOREACH_ELEMENT` (function, line 266) `FOREACH_ELEMENT(i, managed_oom_mode_properties)`
  - `vl_method_subscribe_managed_oom_cgroups` (function, line 300) `static int vl_method_subscribe_managed_oom_cgroups(
                sd_varlink *link,
           ...`
  - `vl_disconnect` (function, line 349) `static void vl_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `manager_setup_varlink_server` (function, line 359) `int manager_setup_varlink_server(Manager *m)`
  - `manager_setup_varlink_metrics_server` (function, line 434) `int manager_setup_varlink_metrics_server(Manager *m)`
  - `varlink_server_listen_many_idempotent_sentinel` (function, line 447) `static int varlink_server_listen_many_idempotent_sentinel(
                sd_varlink_server *s,
...`
  - `varlink_server_listen_many_idempotent_sentinel` (function, line 489) `varlink_server_listen_many_idempotent_sentinel((s), (known_fresh), (prefix), __VA_ARGS__, NULL)

...`
  - `manager_varlink_init_user_api` (function, line 514) `static int manager_varlink_init_user_api(Manager *m)`
  - `manager_varlink_init_metrics` (function, line 537) `static int manager_varlink_init_metrics(Manager *m)`
  - `manager_varlink_init` (function, line 556) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 569) `void manager_varlink_done(Manager *m)`
  - `manager_varlink_send_pending_reload_message` (function, line 584) `void manager_varlink_send_pending_reload_message(Manager *m)`
  - `assert` (function, line 35) `assert(u);`
  - `sd_json_buildo` (function, line 63) `return sd_json_buildo(ret_v, SD_JSON_BUILD_PAIR_STRING("mode", mode), SD_JSON_BUILD_PAIR_STRING("path", crt->cgroup_path), SD_JSON_BUILD_PAIR_STRING("property", property), SD_JSON_BUILD_PAIR_CONDITION`
  - `sd_varlink_send` (function, line 154) `return sd_varlink_send(m->managed_oom_varlink, "io.systemd.oom.ReportManagedOOMCGroups", v);`
  - `log_debug` (function, line 172) `log_debug("Reconnecting to %s", VARLINK_PATH_MANAGED_OOM_USER);`
  - `log_debug_errno` (function, line 202) `log_debug_errno(r, "systemd-oomd varlink socket isn't available, skipping user manager varlink setup: %m");`
  - `sd_varlink_set_userdata` (function, line 207) `sd_varlink_set_userdata(link, m);`
  - `sd_varlink_notify` (function, line 347) `return sd_varlink_notify(m->managed_oom_varlink, v);`
  - `metrics_setup_varlink_server` (function, line 441) `return metrics_setup_varlink_server(&m->metrics_varlink_server, flags, m->event, EVENT_PRIORITY_IPC, vl_method_list_metrics, vl_method_describe_metrics, m);`
  - `va_start` (function, line 458) `va_start(ap, prefix);`
  - `log_error_errno` (function, line 479) `log_error_errno(r, "Failed to bind to varlink socket '%s': %m", address);`
  - `va_end` (function, line 483) `va_end(ap);`
  - `varlink_server_listen_many_idempotent` (function, line 550) `return varlink_server_listen_many_idempotent( m->metrics_varlink_server, fresh, m->prefix[EXEC_DIRECTORY_RUNTIME], "systemd/report/io.systemd.Manager");`
  - `installed` (function, line 576) `* installed (vl_disconnect() above) to be called, where we will unref it too. */ sd_varlink_close_unref(TAKE_PTR(m->managed_oom_varlink));`
  - `varlink_server_listen_many_idempotent` (macro, line 487) `#define varlink_server_listen_many_idempotent(s, known_fresh, prefix, ...)`
- Depends on: `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/core/manager.h`, `src/core/unit.h`, `src/core/varlink-dynamic-user.h`, `src/core/varlink-manager.h`, `src/core/varlink-metrics.h`, `src/core/varlink-unit.h`, `src/core/varlink.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/metrics.h`, `src/shared/varlink-io.systemd.ManagedOOM.h`, `src/shared/varlink-io.systemd.Manager.h`, `src/shared/varlink-io.systemd.Unit.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/shared/varlink-io.systemd.service.h`, `src/shared/varlink-serialize.h`, `src/systemd/sd-varlink.h`

## src/core/varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_setup_varlink_server` (function, line 5) `int manager_setup_varlink_server(Manager *m);`
  - `manager_setup_varlink_metrics_server` (function, line 7) `int manager_setup_varlink_metrics_server(Manager *m);`
  - `manager_varlink_init` (function, line 8) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 10) `void manager_varlink_done(Manager *m);`
  - `manager_varlink_send_managed_oom_update` (function, line 15) `int manager_varlink_send_managed_oom_update(Unit *u);`
  - `manager_varlink_send_pending_reload_message` (function, line 16) `void manager_varlink_send_pending_reload_message(Manager *m);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-cgroup.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit.c`, `src/core/varlink.c`
