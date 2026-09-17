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
  - `mac_apparmor_setup` (function, line 18) `int mac_apparmor_setup(void)`
  - `FOREACH_STRING` (function, line 31) `FOREACH_STRING(current_file, "/proc/self/attr/apparmor/current", "/proc/self/attr/current")`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/apparmor-setup.h`, `src/shared/apparmor-util.h`

## src/core/apparmor-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_apparmor_setup` (function, line 4) `int mac_apparmor_setup(void);`
- Imported by: `src/core/apparmor-setup.c`, `src/core/main.c`

## src/core/audit-fd.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_core_audit_fd` (function, line 10) `int get_core_audit_fd(void)`
  - `close_core_audit_fd` (function, line 23) `void close_core_audit_fd(void)`
- Depends on: `src/basic/capability-util.h`, `src/core/audit-fd.h`, `src/shared/libaudit-util.h`

## src/core/audit-fd.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `get_core_audit_fd` (function, line 6) `int get_core_audit_fd(void);`
  - `close_core_audit_fd` (function, line 7) `void close_core_audit_fd(void);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/audit-fd.c`, `src/core/manager.c`, `src/core/selinux-access.c`

## src/core/automount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `automount_init` (function, line 52) `static void automount_init(Unit *u)`
  - `unmount_autofs` (function, line 62) `static void unmount_autofs(Automount *a)`
  - `automount_done` (function, line 87) `static void automount_done(Unit *u)`
  - `automount_add_trigger_dependencies` (function, line 101) `static int automount_add_trigger_dependencies(Automount *a)`
  - `automount_add_mount_dependencies` (function, line 114) `static int automount_add_mount_dependencies(Automount *a)`
  - `automount_add_default_dependencies` (function, line 127) `static int automount_add_default_dependencies(Automount *a)`
  - `automount_verify` (function, line 153) `static int automount_verify(Automount *a)`
  - `automount_set_where` (function, line 190) `static int automount_set_where(Automount *a)`
  - `automount_add_extras` (function, line 206) `static int automount_add_extras(Automount *a)`
  - `automount_load` (function, line 224) `static int automount_load(Unit *u)`
  - `automount_set_state` (function, line 245) `static void automount_set_state(Automount *a, AutomountState state)`
  - `automount_coldplug` (function, line 268) `static int automount_coldplug(Unit *u)`
  - `automount_dump` (function, line 306) `static void automount_dump(Unit *u, FILE *f, const char *prefix)`
  - `automount_enter_dead` (function, line 324) `static void automount_enter_dead(Automount *a, AutomountResult f)`
  - `open_dev_autofs` (function, line 334) `static int open_dev_autofs(Manager *m)`
  - `open_ioctl_fd` (function, line 361) `static int open_ioctl_fd(int dev_autofs_fd, const char *where, dev_t devid)`
  - `autofs_protocol` (function, line 387) `static int autofs_protocol(int dev_autofs_fd, int ioctl_fd)`
  - `autofs_set_timeout` (function, line 414) `static int autofs_set_timeout(int dev_autofs_fd, int ioctl_fd, usec_t usec)`
  - `autofs_send_ready` (function, line 432) `static int autofs_send_ready(int dev_autofs_fd, int ioctl_fd, uint32_t token, int status)`
  - `automount_send_ready` (function, line 450) `static int automount_send_ready(Automount *a, Set *tokens, int status)`
  - `automount_trigger_notify` (function, line 485) `static void automount_trigger_notify(Unit *u, Unit *other)`
  - `automount_enter_waiting` (function, line 544) `static void automount_enter_waiting(Automount *a)`
  - `asynchronous_expire` (function, line 648) `static int asynchronous_expire(int dev_autofs_fd, int ioctl_fd)`
  - `automount_dispatch_expire` (function, line 684) `static int automount_dispatch_expire(sd_event_source *source, usec_t usec, void *userdata)`
  - `automount_start_expire` (function, line 702) `static int automount_start_expire(Automount *a)`
  - `automount_stop_expire` (function, line 734) `static void automount_stop_expire(Automount *a)`
  - `automount_enter_running` (function, line 740) `static void automount_enter_running(Automount *a)`
  - `automount_start` (function, line 798) `static int automount_start(Unit *u)`
  - `automount_stop` (function, line 816) `static int automount_stop(Unit *u)`
  - `automount_serialize` (function, line 825) `static int automount_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `automount_deserialize_item` (function, line 849) `static int automount_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `automount_active_state` (function, line 909) `static UnitActiveState automount_active_state(Unit *u)`
  - `automount_sub_state_to_string` (function, line 915) `static const char *automount_sub_state_to_string(Unit *u)`
  - `automount_may_gc` (function, line 921) `static bool automount_may_gc(Unit *u)`
  - `automount_dispatch_io` (function, line 933) `static int automount_dispatch_io(sd_event_source *s, int fd, uint32_t events, void *userdata)`
  - `automount_shutdown` (function, line 1015) `static void automount_shutdown(Manager *m)`
  - `automount_reset_failed` (function, line 1021) `static void automount_reset_failed(Unit *u)`
  - `automount_supported` (function, line 1030) `static bool automount_supported(void)`
  - `automount_test_startable` (function, line 1042) `static int automount_test_startable(Unit *u)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/io-util.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/core/automount.h`, `src/core/dbus-automount.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/mount.h`, `src/core/unit.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/auto_dev-ioctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/fstab-util.h`, `src/shared/label-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/automount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Automount` (struct, line 17)
  - `AutomountResult` (enum, line 7)
  - `meta` (type_alias, line 16) `typedef struct Automount { Unit meta;`
  - `automount_vtable` (variable, line 39) `extern const UnitVTable automount_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/automount.c`, `src/core/dbus-automount.c`, `src/test/test-tables.c`

## src/core/bpf-bind-iface.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bind_iface_bpf_free` (function, line 19) `static struct bind_iface_bpf *bind_iface_bpf_free(struct bind_iface_bpf *obj)`
  - `bpf_bind_network_interface_supported` (function, line 26) `int bpf_bind_network_interface_supported(void)`
  - `bind_network_interface_install_impl` (function, line 52) `static int bind_network_interface_install_impl(Unit *u, CGroupRuntime *crt)`
  - `bpf_bind_network_interface_install` (function, line 114) `int bpf_bind_network_interface_install(Unit *u)`
  - `bpf_bind_network_interface_serialize` (function, line 129) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_bind_network_interface_supported` (function, line 142) `int bpf_bind_network_interface_supported(void)`
  - `bpf_bind_network_interface_install` (function, line 146) `int bpf_bind_network_interface_install(Unit *u)`
  - `bpf_bind_network_interface_serialize` (function, line 151) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/core/bpf-bind-iface.h`, `src/core/bpf/bind-iface/bind-iface-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/systemd/sd-netlink.h`

## src/core/bpf-bind-iface.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_bind_network_interface_supported` (function, line 6) `int bpf_bind_network_interface_supported(void);`
  - `bpf_bind_network_interface_install` (function, line 7) `int bpf_bind_network_interface_install(Unit *u);`
  - `bpf_bind_network_interface_serialize` (function, line 9) `int bpf_bind_network_interface_serialize(Unit *u, FILE *f, FDSet *fds);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/cgroup.c`

## src/core/bpf-devices.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bpf_prog_allow_list_device` (function, line 28) `static int bpf_prog_allow_list_device(
                BPFProgram *prog,
                char typ...`
  - `bpf_prog_allow_list_major` (function, line 68) `static int bpf_prog_allow_list_major(
                BPFProgram *prog,
                char type...`
  - `bpf_prog_allow_list_class` (function, line 106) `static int bpf_prog_allow_list_class(
                BPFProgram *prog,
                char type...`
  - `bpf_devices_cgroup_init` (function, line 142) `int bpf_devices_cgroup_init(
                BPFProgram **ret,
                CGroupDevicePolicy...`
  - `bpf_devices_apply_policy` (function, line 191) `int bpf_devices_apply_policy(
                BPFProgram **prog,
                CGroupDevicePoli...`
  - `allow_list_device_pattern` (function, line 257) `static int allow_list_device_pattern(
                BPFProgram *prog,
                const cha...`
  - `bpf_devices_allow_list_device` (function, line 278) `int bpf_devices_allow_list_device(
                BPFProgram *prog,
                const char *...`
  - `bpf_devices_allow_list_major` (function, line 321) `int bpf_devices_allow_list_major(
                BPFProgram *prog,
                const char *p...`
  - `bpf_devices_allow_list_static` (function, line 409) `int bpf_devices_allow_list_static(
                BPFProgram *prog,
                const char *...`
  - `NULSTR_FOREACH_PAIR` (function, line 426) `NULSTR_FOREACH_PAIR(node, acc, auto_devices)`
  - `PASS_JUMP_OFF` (macro, line 21) `#define PASS_JUMP_OFF`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/core/bpf-devices.h`, `src/core/cgroup.h`, `src/include/uapi/linux/bpf.h`, `src/shared/bpf-program.h`

## src/core/bpf-devices.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_devices_cgroup_init` (function, line 6) `int bpf_devices_cgroup_init(BPFProgram **ret, CGroupDevicePolicy policy, bool allow_list);`
  - `bpf_devices_apply_policy` (function, line 7) `int bpf_devices_apply_policy( BPFProgram **prog, CGroupDevicePolicy policy, bool allow_list, const char *cgroup_path, BPFProgram **prog_installed);`
  - `bpf_devices_allow_list_device` (function, line 14) `int bpf_devices_allow_list_device(BPFProgram *prog, const char *path, const char *node, CGroupDevicePermissions p);`
  - `bpf_devices_allow_list_major` (function, line 15) `int bpf_devices_allow_list_major(BPFProgram *prog, const char *path, const char *name, char type, CGroupDevicePermissions p);`
  - `bpf_devices_allow_list_static` (function, line 16) `int bpf_devices_allow_list_static(BPFProgram *prog, const char *path);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/test/test-bpf-devices.c`

## src/core/bpf-firewall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_lookup_instructions` (function, line 38) `static int add_lookup_instructions(
                BPFProgram *p,
                int map_fd,
  ...`
  - `add_instructions_for_ip_any` (function, line 126) `static int add_instructions_for_ip_any(
                BPFProgram *p,
                int verdict)`
  - `bpf_firewall_compile_bpf` (function, line 144) `static int bpf_firewall_compile_bpf(
                Unit *u,
                const char *prog_na...`
  - `bpf_firewall_count_access_items` (function, line 344) `static int bpf_firewall_count_access_items(Set *prefixes, size_t *n_ipv4, size_t *n_ipv6)`
  - `SET_FOREACH` (function, line 350) `SET_FOREACH(a, prefixes)
                switch (a->family)`
  - `bpf_firewall_add_access_items` (function, line 368) `static int bpf_firewall_add_access_items(
                Set *prefixes,
                int ipv4...`
  - `SET_FOREACH` (function, line 382) `SET_FOREACH(a, prefixes)
                switch (a->family)`
  - `bpf_firewall_prepare_access_maps` (function, line 412) `static int bpf_firewall_prepare_access_maps(
                Unit *u,
                int verdict...`
  - `bpf_firewall_prepare_accounting_maps` (function, line 502) `static int bpf_firewall_prepare_accounting_maps(Unit *u, bool enabled, CGroupRuntime *crt)`
  - `bpf_firewall_compile` (function, line 537) `int bpf_firewall_compile(Unit *u)`
  - `load_bpf_progs_from_fs_to_set` (function, line 605) `static int load_bpf_progs_from_fs_to_set(Unit *u, char **filter_paths, Set **set)`
  - `STRV_FOREACH` (function, line 608) `STRV_FOREACH(bpf_fs_path, filter_paths)`
  - `bpf_firewall_load_custom` (function, line 628) `int bpf_firewall_load_custom(Unit *u)`
  - `attach_custom_bpf_progs` (function, line 659) `static int attach_custom_bpf_progs(Unit *u, const char *path, int attach_type, Set **set, Set **s...`
  - `SET_FOREACH_MOVE` (function, line 670) `SET_FOREACH_MOVE(prog, *set_installed, *set)`
  - `bpf_firewall_install` (function, line 678) `int bpf_firewall_install(Unit *u)`
  - `bpf_firewall_read_accounting` (function, line 744) `int bpf_firewall_read_accounting(int map_fd, uint64_t *ret_bytes, uint64_t *ret_packets)`
  - `bpf_firewall_reset_accounting` (function, line 771) `int bpf_firewall_reset_accounting(int map_fd)`
  - `emit_bpf_firewall_warning` (function, line 787) `void emit_bpf_firewall_warning(Unit *u)`
  - `bpf_firewall_close` (function, line 810) `void bpf_firewall_close(CGroupRuntime *crt)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/memory-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/bpf-firewall.h`, `src/core/manager.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/include/override/net/if.h`, `src/include/uapi/linux/bpf.h`, `src/include/uapi/linux/if_ether.h`, `src/include/uapi/linux/ip.h`, `src/shared/bpf-program.h`, `src/shared/in-addr-prefix-util.h`

## src/core/bpf-firewall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_firewall_compile` (function, line 6) `int bpf_firewall_compile(Unit *u);`
  - `bpf_firewall_install` (function, line 7) `int bpf_firewall_install(Unit *u);`
  - `bpf_firewall_load_custom` (function, line 8) `int bpf_firewall_load_custom(Unit *u);`
  - `bpf_firewall_read_accounting` (function, line 10) `int bpf_firewall_read_accounting(int map_fd, uint64_t *ret_bytes, uint64_t *ret_packets);`
  - `bpf_firewall_reset_accounting` (function, line 11) `int bpf_firewall_reset_accounting(int map_fd);`
  - `emit_bpf_firewall_warning` (function, line 13) `void emit_bpf_firewall_warning(Unit *u);`
  - `bpf_firewall_close` (function, line 15) `void bpf_firewall_close(CGroupRuntime *crt);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-firewall.c`, `src/core/cgroup.c`, `src/test/test-bpf-firewall.c`

## src/core/bpf-foreign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BPFForeignKey` (struct, line 17)
  - `prog_id` (type_alias, line 16) `typedef struct BPFForeignKey { uint32_t prog_id;`
  - `bpf_foreign_key_new` (function, line 22) `static int bpf_foreign_key_new(uint32_t prog_id,
                enum bpf_attach_type attach_type...`
  - `bpf_foreign_key_compare_func` (function, line 43) `static int bpf_foreign_key_compare_func(const BPFForeignKey *a, const BPFForeignKey *b)`
  - `bpf_foreign_key_hash_func` (function, line 51) `static void bpf_foreign_key_hash_func(const BPFForeignKey *p, struct siphash *h)`
  - `attach_programs` (function, line 60) `static int attach_programs(Unit *u, const char *path, Hashmap* foreign_by_key, uint32_t attach_fl...`
  - `HASHMAP_FOREACH_KEY` (function, line 67) `HASHMAP_FOREACH_KEY(prog, key, foreign_by_key)`
  - `bpf_foreign_prepare` (function, line 81) `static int bpf_foreign_prepare(
                Unit *u,
                enum bpf_attach_type att...`
  - `bpf_foreign_install` (function, line 138) `int bpf_foreign_install(Unit *u)`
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
  - `restrict_fs_bpf_free` (function, line 24) `static struct restrict_fs_bpf *restrict_fs_bpf_free(struct restrict_fs_bpf *obj)`
  - `bpf_can_link_lsm_program` (function, line 33) `static bool bpf_can_link_lsm_program(struct bpf_program *prog)`
  - `prepare_restrict_fs_bpf` (function, line 46) `static int prepare_restrict_fs_bpf(struct restrict_fs_bpf **ret_obj)`
  - `bpf_restrict_fs_supported` (function, line 84) `bool bpf_restrict_fs_supported(bool initialize)`
  - `bpf_restrict_fs_setup` (function, line 123) `int bpf_restrict_fs_setup(Manager *m)`
  - `bpf_restrict_fs_update` (function, line 148) `int bpf_restrict_fs_update(const Set *filesystems, uint64_t cgroup_id, int outer_map_fd, bool all...`
  - `SET_FOREACH` (function, line 176) `SET_FOREACH(fs, filesystems)`
  - `bpf_restrict_fs_cleanup` (function, line 203) `int bpf_restrict_fs_cleanup(Unit *u)`
  - `bpf_restrict_fs_map_fd` (function, line 233) `int bpf_restrict_fs_map_fd(Unit *unit)`
  - `bpf_restrict_fs_destroy` (function, line 243) `void bpf_restrict_fs_destroy(struct restrict_fs_bpf *prog)`
  - `bpf_restrict_fs_supported` (function, line 247) `bool bpf_restrict_fs_supported(bool initialize)`
  - `bpf_restrict_fs_setup` (function, line 251) `int bpf_restrict_fs_setup(Manager *m)`
  - `bpf_restrict_fs_update` (function, line 255) `int bpf_restrict_fs_update(const Set *filesystems, uint64_t cgroup_id, int outer_map_fd, const bo...`
  - `bpf_restrict_fs_cleanup` (function, line 259) `int bpf_restrict_fs_cleanup(Unit *u)`
  - `bpf_restrict_fs_map_fd` (function, line 263) `int bpf_restrict_fs_map_fd(Unit *unit)`
  - `bpf_restrict_fs_destroy` (function, line 267) `void bpf_restrict_fs_destroy(struct restrict_fs_bpf *prog)`
  - `bpf_restrict_fs_parse_filesystem` (function, line 272) `int bpf_restrict_fs_parse_filesystem(
                const char *name,
                Set **fil...`
  - `NULSTR_FOREACH` (function, line 294) `NULSTR_FOREACH(i, set->value)`
  - `CGROUP_HASH_SIZE_MAX` (macro, line 22) `#define CGROUP_HASH_SIZE_MAX`
- Depends on: `src/basic/fd-util.h`, `src/basic/filesystems.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/core/bpf-restrict-fs.h`, `src/core/bpf/restrict-fs/restrict-fs-skel.h`, `src/core/manager.h`, `src/core/unit.h`, `src/include/musl/stdlib.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/lsm-util.h`

## src/core/bpf-restrict-fs.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FilesystemParseFlags` (enum, line 6)
  - `bpf_restrict_fs_supported` (function, line 12) `bool bpf_restrict_fs_supported(bool initialize);`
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
  - `restrict_ifaces_bpf_free` (function, line 21) `static struct restrict_ifaces_bpf *restrict_ifaces_bpf_free(struct restrict_ifaces_bpf *obj)`
  - `prepare_restrict_ifaces_bpf` (function, line 28) `static int prepare_restrict_ifaces_bpf(
                Unit* u,
                bool is_allow_li...`
  - `SET_FOREACH` (function, line 59) `SET_FOREACH(iface, restrict_network_interfaces)`
  - `bpf_restrict_ifaces_supported` (function, line 81) `int bpf_restrict_ifaces_supported(void)`
  - `restrict_ifaces_install_impl` (function, line 101) `static int restrict_ifaces_install_impl(Unit *u, CGroupRuntime *crt)`
  - `bpf_restrict_ifaces_install` (function, line 147) `int bpf_restrict_ifaces_install(Unit *u)`
  - `bpf_restrict_ifaces_serialize` (function, line 162) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 179) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd)`
  - `bpf_restrict_ifaces_supported` (function, line 203) `int bpf_restrict_ifaces_supported(void)`
  - `bpf_restrict_ifaces_install` (function, line 207) `int bpf_restrict_ifaces_install(Unit *u)`
  - `bpf_restrict_ifaces_serialize` (function, line 212) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 216) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/set.h`, `src/core/bpf-restrict-ifaces.h`, `src/core/bpf/restrict-ifaces/restrict-ifaces-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/fdset.h`, `src/systemd/sd-netlink.h`

## src/core/bpf-restrict-ifaces.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_restrict_ifaces_supported` (function, line 6) `int bpf_restrict_ifaces_supported(void);`
  - `bpf_restrict_ifaces_install` (function, line 7) `int bpf_restrict_ifaces_install(Unit *u);`
  - `bpf_restrict_ifaces_serialize` (function, line 9) `int bpf_restrict_ifaces_serialize(Unit *u, FILE *f, FDSet *fds);`
  - `bpf_restrict_ifaces_add_initial_link_fd` (function, line 13) `int bpf_restrict_ifaces_add_initial_link_fd(Unit *u, int fd);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-restrict-ifaces.c`, `src/core/cgroup.c`

## src/core/bpf-socket-bind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_bind_bpf_free` (function, line 17) `static struct socket_bind_bpf *socket_bind_bpf_free(struct socket_bind_bpf *obj)`
  - `update_rules_map` (function, line 26) `static int update_rules_map(
                int map_fd,
                CGroupSocketBindItem *head)`
  - `LIST_FOREACH` (function, line 43) `LIST_FOREACH(socket_bind_items, item, head)`
  - `prepare_socket_bind_bpf` (function, line 60) `static int prepare_socket_bind_bpf(
                Unit *unit,
                CGroupSocketBindI...`
  - `bpf_socket_bind_supported` (function, line 124) `int bpf_socket_bind_supported(void)`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 140) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd)`
  - `socket_bind_install_impl` (function, line 163) `static int socket_bind_install_impl(Unit *u)`
  - `bpf_socket_bind_install` (function, line 215) `int bpf_socket_bind_install(Unit *u)`
  - `bpf_socket_bind_serialize` (function, line 230) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `bpf_socket_bind_supported` (function, line 248) `int bpf_socket_bind_supported(void)`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 252) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd)`
  - `bpf_socket_bind_install` (function, line 256) `int bpf_socket_bind_install(Unit *u)`
  - `bpf_socket_bind_serialize` (function, line 261) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/core/bpf-socket-bind.h`, `src/core/bpf/socket-bind/socket-bind-api.bpf.h`, `src/core/bpf/socket-bind/socket-bind-skel.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/fdset.h`

## src/core/bpf-socket-bind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_socket_bind_supported` (function, line 6) `int bpf_socket_bind_supported(void);`
  - `bpf_socket_bind_add_initial_link_fd` (function, line 10) `int bpf_socket_bind_add_initial_link_fd(Unit *u, int fd);`
  - `bpf_socket_bind_install` (function, line 12) `int bpf_socket_bind_install(Unit *u);`
  - `bpf_socket_bind_serialize` (function, line 14) `int bpf_socket_bind_serialize(Unit *u, FILE *f, FDSet *fds);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/test/test-socket-bind.c`

## src/core/cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cgroup_tasks_max_resolve` (function, line 69) `uint64_t cgroup_tasks_max_resolve(const CGroupTasksMax *tasks_max)`
  - `manager_owns_host_root_cgroup` (function, line 76) `bool manager_owns_host_root_cgroup(Manager *m)`
  - `unit_has_host_root_cgroup` (function, line 93) `bool unit_has_host_root_cgroup(const Unit *u)`
  - `unit_has_startup_cgroup_constraints` (function, line 106) `bool unit_has_startup_cgroup_constraints(Unit *u)`
  - `set_attribute_and_warn` (function, line 128) `static int set_attribute_and_warn(Unit *u, const char *attribute, const char *value)`
  - `cgroup_context_init` (function, line 147) `void cgroup_context_init(CGroupContext *c)`
  - `cgroup_context_free_device_allow` (function, line 193) `void cgroup_context_free_device_allow(CGroupContext *c, CGroupDeviceAllow *a)`
  - `cgroup_context_free_io_device_weight` (function, line 202) `void cgroup_context_free_io_device_weight(CGroupContext *c, CGroupIODeviceWeight *w)`
  - `cgroup_context_free_io_device_latency` (function, line 211) `void cgroup_context_free_io_device_latency(CGroupContext *c, CGroupIODeviceLatency *l)`
  - `cgroup_context_free_io_device_limit` (function, line 220) `void cgroup_context_free_io_device_limit(CGroupContext *c, CGroupIODeviceLimit *l)`
  - `cgroup_context_remove_bpf_foreign_program` (function, line 229) `void cgroup_context_remove_bpf_foreign_program(CGroupContext *c, CGroupBPFForeignProgram *p)`
  - `cgroup_context_remove_socket_bind` (function, line 238) `void cgroup_context_remove_socket_bind(CGroupSocketBindItem **head)`
  - `cgroup_context_done` (function, line 244) `void cgroup_context_done(CGroupContext *c)`
  - `unit_get_kernel_memory_limit` (function, line 285) `static int unit_get_kernel_memory_limit(Unit *u, const char *file, uint64_t *ret)`
  - `unit_compare_memory_limit` (function, line 295) `static int unit_compare_memory_limit(Unit *u, const char *property_name, uint64_t *ret_unit_value...`
  - `format_cgroup_memory_limit_comparison` (function, line 396) `static char *format_cgroup_memory_limit_comparison(Unit *u, const char *property_name, char *buf,...`
  - `cgroup_device_permissions_to_string` (function, line 427) `const char* cgroup_device_permissions_to_string(CGroupDevicePermissions p)`
  - `cgroup_device_permissions_from_string` (function, line 447) `CGroupDevicePermissions cgroup_device_permissions_from_string(const char *s)`
  - `cgroup_context_dump` (function, line 467) `void cgroup_context_dump(Unit *u, FILE* f, const char *prefix)`
  - `cgroup_context_dump_socket_bind_item` (function, line 654) `void cgroup_context_dump_socket_bind_item(const CGroupSocketBindItem *item, FILE *f)`
  - `cgroup_context_dump_socket_bind_items` (function, line 676) `void cgroup_context_dump_socket_bind_items(const CGroupSocketBindItem *items, FILE *f)`
  - `LIST_FOREACH` (function, line 679) `LIST_FOREACH(socket_bind_items, bi, items)`
  - `cgroup_context_add_device_allow` (function, line 689) `int cgroup_context_add_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p)`
  - `cgroup_context_add_or_update_device_allow` (function, line 719) `int cgroup_context_add_or_update_device_allow(CGroupContext *c, const char *dev, CGroupDevicePerm...`
  - `LIST_FOREACH` (function, line 727) `LIST_FOREACH(device_allow, b, c->device_allow)
                if (path_equal(b->path, dev))`
  - `cgroup_context_add_bpf_foreign_program` (function, line 736) `int cgroup_context_add_bpf_foreign_program(CGroupContext *c, uint32_t attach_type, const char *bp...`
  - `unit_set_xattr_graceful` (function, line 764) `static void unit_set_xattr_graceful(Unit *u, const char *name, const void *data, size_t size)`
  - `unit_remove_xattr_graceful` (function, line 779) `static void unit_remove_xattr_graceful(Unit *u, const char *name)`
  - `cgroup_oomd_xattr_apply` (function, line 794) `static void cgroup_oomd_xattr_apply(Unit *u)`
  - `cgroup_log_xattr_apply` (function, line 816) `static int cgroup_log_xattr_apply(Unit *u)`
  - `cgroup_invocation_id_xattr_apply` (function, line 862) `static void cgroup_invocation_id_xattr_apply(Unit *u)`
  - `FOREACH_STRING` (function, line 868) `FOREACH_STRING(xn, "trusted.invocation_id", "user.invocation_id")`
  - `cgroup_coredump_xattr_apply` (function, line 876) `static void cgroup_coredump_xattr_apply(Unit *u)`
  - `cgroup_delegate_xattr_apply` (function, line 891) `static void cgroup_delegate_xattr_apply(Unit *u)`
  - `FOREACH_STRING` (function, line 905) `FOREACH_STRING(xn, "trusted.delegate", "user.delegate")`
  - `cgroup_survive_xattr_apply` (function, line 913) `static void cgroup_survive_xattr_apply(Unit *u)`
  - `cgroup_xattr_apply` (function, line 922) `static void cgroup_xattr_apply(Unit *u)`
  - `lookup_block_device` (function, line 938) `static int lookup_block_device(const char *p, dev_t *ret)`
  - `cgroup_context_has_cpu_weight` (function, line 984) `static bool cgroup_context_has_cpu_weight(CGroupContext *c)`
  - `cgroup_context_has_allowed_cpus` (function, line 989) `static bool cgroup_context_has_allowed_cpus(CGroupContext *c)`
  - `cgroup_context_has_allowed_mems` (function, line 993) `static bool cgroup_context_has_allowed_mems(CGroupContext *c)`
  - `cgroup_context_cpu_weight` (function, line 997) `uint64_t cgroup_context_cpu_weight(CGroupContext *c, ManagerState state)`
  - `cgroup_context_allowed_cpus` (function, line 1009) `static CPUSet *cgroup_context_allowed_cpus(CGroupContext *c, ManagerState state)`
  - `cgroup_context_allowed_mems` (function, line 1017) `static CPUSet *cgroup_context_allowed_mems(CGroupContext *c, ManagerState state)`
  - `cgroup_cpu_adjust_period` (function, line 1025) `usec_t cgroup_cpu_adjust_period(usec_t period, usec_t quota, usec_t resolution, usec_t max_period)`
  - `cgroup_cpu_adjust_period_and_log` (function, line 1034) `static usec_t cgroup_cpu_adjust_period_and_log(Unit *u, usec_t period, usec_t quota)`
  - `cgroup_apply_cpu_weight` (function, line 1064) `static void cgroup_apply_cpu_weight(Unit *u, uint64_t weight)`
  - `cgroup_apply_cpu_idle` (function, line 1073) `static void cgroup_apply_cpu_idle(Unit *u, uint64_t weight)`
  - `cgroup_apply_cpu_quota` (function, line 1092) `static void cgroup_apply_cpu_quota(Unit *u, usec_t quota, usec_t period)`
  - `cgroup_apply_cpuset` (function, line 1106) `static void cgroup_apply_cpuset(Unit *u, const CPUSet *cpus, const char *name)`
  - `cgroup_context_has_io_config` (function, line 1118) `static bool cgroup_context_has_io_config(CGroupContext *c)`
  - `cgroup_context_io_weight` (function, line 1128) `static uint64_t cgroup_context_io_weight(CGroupContext *c, ManagerState state)`
  - `set_bfq_weight` (function, line 1137) `static int set_bfq_weight(Unit *u, dev_t dev, uint64_t io_weight)`
  - `cgroup_apply_io_device_weight` (function, line 1167) `static void cgroup_apply_io_device_weight(Unit *u, const char *dev_path, uint64_t io_weight)`
  - `cgroup_apply_io_device_latency` (function, line 1195) `static void cgroup_apply_io_device_latency(Unit *u, const char *dev_path, usec_t target)`
  - `cgroup_apply_io_device_limit` (function, line 1212) `static void cgroup_apply_io_device_limit(Unit *u, const char *dev_path, uint64_t *limits)`
  - `cgroup_context_has_memory_config` (function, line 1232) `static bool cgroup_context_has_memory_config(CGroupContext *c)`
  - `cgroup_apply_memory_limit` (function, line 1243) `static void cgroup_apply_memory_limit(Unit *u, const char *file, uint64_t v)`
  - `cgroup_apply_firewall` (function, line 1252) `static void cgroup_apply_firewall(Unit *u)`
  - `unit_modify_nft_set` (function, line 1264) `static void unit_modify_nft_set(Unit *u, bool add)`
  - `FOREACH_ARRAY` (function, line 1287) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `cgroup_apply_socket_bind` (function, line 1303) `static void cgroup_apply_socket_bind(Unit *u)`
  - `cgroup_apply_restrict_network_interfaces` (function, line 1309) `static void cgroup_apply_restrict_network_interfaces(Unit *u)`
  - `cgroup_apply_bind_network_interface` (function, line 1315) `static void cgroup_apply_bind_network_interface(Unit *u)`
  - `cgroup_apply_devices` (function, line 1321) `static int cgroup_apply_devices(Unit *u)`
  - `LIST_FOREACH` (function, line 1349) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `set_io_weight` (function, line 1393) `static void set_io_weight(Unit *u, uint64_t weight)`
  - `cgroup_context_apply` (function, line 1404) `static void cgroup_context_apply(
                Unit *u,
                CGroupMask apply_mask,...`
  - `unit_get_needs_bpf_firewall` (function, line 1568) `static bool unit_get_needs_bpf_firewall(Unit *u)`
  - `unit_get_needs_bpf_foreign_program` (function, line 1597) `static bool unit_get_needs_bpf_foreign_program(Unit *u)`
  - `unit_get_needs_socket_bind` (function, line 1608) `static bool unit_get_needs_socket_bind(Unit *u)`
  - `unit_get_needs_restrict_network_interfaces` (function, line 1619) `static bool unit_get_needs_restrict_network_interfaces(Unit *u)`
  - `unit_get_needs_bind_network_interface` (function, line 1630) `static bool unit_get_needs_bind_network_interface(Unit *u)`
  - `unit_get_cgroup_mask` (function, line 1641) `static CGroupMask unit_get_cgroup_mask(Unit *u)`
  - `unit_get_bpf_mask` (function, line 1676) `static CGroupMask unit_get_bpf_mask(Unit *u)`
  - `unit_get_own_mask` (function, line 1700) `CGroupMask unit_get_own_mask(Unit *u)`
  - `unit_get_delegate_mask` (function, line 1716) `CGroupMask unit_get_delegate_mask(Unit *u)`
  - `unit_get_subtree_mask` (function, line 1730) `static CGroupMask unit_get_subtree_mask(Unit *u)`
  - `unit_get_members_mask` (function, line 1738) `CGroupMask unit_get_members_mask(Unit *u)`
  - `unit_get_siblings_mask` (function, line 1763) `CGroupMask unit_get_siblings_mask(Unit *u)`
  - `unit_get_disable_mask` (function, line 1778) `static CGroupMask unit_get_disable_mask(Unit *u)`
  - `unit_get_ancestor_disable_mask` (function, line 1788) `static CGroupMask unit_get_ancestor_disable_mask(Unit *u)`
  - `unit_get_target_mask` (function, line 1805) `CGroupMask unit_get_target_mask(Unit *u)`
  - `unit_get_enable_mask` (function, line 1826) `CGroupMask unit_get_enable_mask(Unit *u)`
  - `unit_invalidate_cgroup_members_masks` (function, line 1841) `void unit_invalidate_cgroup_members_masks(Unit *u)`
  - `unit_default_cgroup_path` (function, line 1858) `static int unit_default_cgroup_path(const Unit *u, char **ret)`
  - `unit_set_cgroup_path` (function, line 1891) `static int unit_set_cgroup_path(Unit *u, const char *path)`
  - `unit_get_cgroup_path_with_fallback` (function, line 1924) `int unit_get_cgroup_path_with_fallback(const Unit *u, char **ret)`
  - `unit_watch_cgroup` (function, line 1935) `static int unit_watch_cgroup(Unit *u)`
  - `unit_watch_cgroup_memory` (function, line 1979) `static int unit_watch_cgroup_memory(Unit *u)`
  - `unit_update_cgroup` (function, line 2034) `static int unit_update_cgroup(
                Unit *u,
                CGroupMask target_mask,
 ...`
  - `unit_attach_pid_to_cgroup_via_bus` (function, line 2118) `static int unit_attach_pid_to_cgroup_via_bus(Unit *u, const char *cgroup_path, pid_t pid)`
  - `unit_attach_pids_to_cgroup` (function, line 2151) `int unit_attach_pids_to_cgroup(Unit *u, Set *pids, const char *suffix_path)`
  - `SET_FOREACH` (function, line 2183) `SET_FOREACH(pid, pids)`
  - `unit_remove_subcgroup` (function, line 2233) `int unit_remove_subcgroup(Unit *u, const char *suffix_path)`
  - `unit_has_mask_realized` (function, line 2272) `static bool unit_has_mask_realized(
                Unit *u,
                CGroupMask target_ma...`
  - `unit_has_mask_disables_realized` (function, line 2304) `static bool unit_has_mask_disables_realized(
                Unit *u,
                CGroupMask ...`
  - `unit_has_mask_enables_realized` (function, line 2325) `static bool unit_has_mask_enables_realized(
                Unit *u,
                CGroupMask t...`
  - `unit_add_to_cgroup_realize_queue` (function, line 2346) `void unit_add_to_cgroup_realize_queue(Unit *u)`
  - `unit_remove_from_cgroup_realize_queue` (function, line 2356) `static void unit_remove_from_cgroup_realize_queue(Unit *u)`
  - `unit_realize_cgroup_now_enable` (function, line 2368) `static int unit_realize_cgroup_now_enable(Unit *u, ManagerState state)`
  - `unit_realize_cgroup_now_disable` (function, line 2402) `static int unit_realize_cgroup_now_disable(Unit *u, ManagerState state)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2410) `UNIT_FOREACH_DEPENDENCY(m, u, UNIT_ATOM_SLICE_OF)`
  - `unit_realize_cgroup_now` (function, line 2488) `static int unit_realize_cgroup_now(Unit *u, ManagerState state)`
  - `manager_dispatch_cgroup_realize_queue` (function, line 2528) `unsigned manager_dispatch_cgroup_realize_queue(Manager *m)`
  - `unit_add_family_to_cgroup_realize_queue` (function, line 2557) `void unit_add_family_to_cgroup_realize_queue(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2582) `UNIT_FOREACH_DEPENDENCY(m, u, UNIT_ATOM_SLICE_OF)`
  - `unit_realize_cgroup` (function, line 2611) `int unit_realize_cgroup(Unit *u)`
  - `unit_release_cgroup` (function, line 2636) `void unit_release_cgroup(Unit *u, bool drop_cgroup_runtime)`
  - `unit_cgroup_is_empty` (function, line 2671) `int unit_cgroup_is_empty(Unit *u)`
  - `unit_maybe_release_cgroup` (function, line 2688) `static bool unit_maybe_release_cgroup(Unit *u)`
  - `unit_prune_cgroup_via_bus` (function, line 2712) `static int unit_prune_cgroup_via_bus(Unit *u)`
  - `unit_prune_cgroup` (function, line 2751) `void unit_prune_cgroup(Unit *u)`
  - `unit_search_main_pid` (function, line 2813) `int unit_search_main_pid(Unit *u, PidRef *ret)`
  - `on_cgroup_empty_event` (function, line 2861) `static int on_cgroup_empty_event(sd_event_source *s, void *userdata)`
  - `unit_add_to_cgroup_empty_queue` (function, line 2897) `static void unit_add_to_cgroup_empty_queue(Unit *u)`
  - `unit_remove_from_cgroup_empty_queue` (function, line 2919) `static void unit_remove_from_cgroup_empty_queue(Unit *u)`
  - `unit_check_oomd_kill` (function, line 2929) `int unit_check_oomd_kill(Unit *u)`
  - `unit_check_oom` (function, line 2980) `int unit_check_oom(Unit *u)`
  - `on_cgroup_oom_event` (function, line 3041) `static int on_cgroup_oom_event(sd_event_source *s, void *userdata)`
  - `unit_add_to_cgroup_oom_queue` (function, line 3069) `static void unit_add_to_cgroup_oom_queue(Unit *u)`
  - `unit_check_cgroup_events` (function, line 3109) `static int unit_check_cgroup_events(Unit *u)`
  - `on_cgroup_inotify_event` (function, line 3145) `static int on_cgroup_inotify_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `FOREACH_INOTIFY_EVENT_WARN` (function, line 3163) `FOREACH_INOTIFY_EVENT_WARN(e, buffer, l)`
  - `cg_bpf_mask_supported` (function, line 3188) `static int cg_bpf_mask_supported(CGroupMask *ret)`
  - `manager_setup_cgroup` (function, line 3223) `int manager_setup_cgroup(Manager *m)`
  - `manager_shutdown_cgroup` (function, line 3321) `void manager_shutdown_cgroup(Manager *m, bool delete)`
  - `manager_get_unit_by_cgroup` (function, line 3342) `Unit* manager_get_unit_by_cgroup(Manager *m, const char *cgroup)`
  - `manager_get_unit_by_pidref_cgroup` (function, line 3369) `Unit* manager_get_unit_by_pidref_cgroup(Manager *m, const PidRef *pid)`
  - `manager_get_unit_by_pidref_watching` (function, line 3380) `Unit* manager_get_unit_by_pidref_watching(Manager *m, const PidRef *pid)`
  - `manager_get_unit_by_pidref` (function, line 3399) `Unit* manager_get_unit_by_pidref(Manager *m, PidRef *pid)`
  - `unit_get_memory_available` (function, line 3428) `int unit_get_memory_available(Unit *u, uint64_t *ret)`
  - `unit_get_memory_accounting` (function, line 3468) `int unit_get_memory_accounting(Unit *u, CGroupMemoryAccountingMetric metric, uint64_t *ret)`
  - `unit_get_tasks_current` (function, line 3533) `int unit_get_tasks_current(Unit *u, uint64_t *ret)`
  - `unit_get_cpu_usage_raw` (function, line 3554) `static int unit_get_cpu_usage_raw(const Unit *u, const CGroupRuntime *crt, nsec_t *ret)`
  - `unit_get_cpu_usage` (function, line 3584) `int unit_get_cpu_usage(Unit *u, nsec_t *ret)`
  - `unit_get_ip_accounting` (function, line 3622) `int unit_get_ip_accounting(
                Unit *u,
                CGroupIPAccountingMetric met...`
  - `unit_get_effective_limit_one` (function, line 3664) `static uint64_t unit_get_effective_limit_one(Unit *u, CGroupLimitType type)`
  - `unit_get_effective_limit` (function, line 3694) `int unit_get_effective_limit(Unit *u, CGroupLimitType type, uint64_t *ret)`
  - `unit_get_io_accounting_raw` (function, line 3713) `static int unit_get_io_accounting_raw(
                const Unit *u,
                const CGrou...`
  - `unit_get_io_accounting` (function, line 3796) `int unit_get_io_accounting(
                Unit *u,
                CGroupIOAccountingMetric met...`
  - `unit_reset_cpu_accounting` (function, line 3841) `static int unit_reset_cpu_accounting(Unit *unit, CGroupRuntime *crt)`
  - `unit_reset_io_accounting` (function, line 3858) `static int unit_reset_io_accounting(Unit *unit, CGroupRuntime *crt)`
  - `cgroup_runtime_reset_memory_accounting_last` (function, line 3876) `static void cgroup_runtime_reset_memory_accounting_last(CGroupRuntime *crt)`
  - `cgroup_runtime_reset_ip_accounting` (function, line 3883) `static int cgroup_runtime_reset_ip_accounting(CGroupRuntime *crt)`
  - `unit_reset_accounting` (function, line 3899) `int unit_reset_accounting(Unit *u)`
  - `unit_invalidate_cgroup` (function, line 3916) `bool unit_invalidate_cgroup(Unit *u, CGroupMask m)`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 3939) `void unit_invalidate_cgroup_bpf_firewall(Unit *u)`
  - `unit_cgroup_catchup` (function, line 3955) `void unit_cgroup_catchup(Unit *u)`
  - `unit_cgroup_delegate` (function, line 3970) `bool unit_cgroup_delegate(Unit *u)`
  - `manager_invalidate_startup_units` (function, line 3985) `void manager_invalidate_startup_units(Manager *m)`
  - `unit_cgroup_freezer_kernel_state` (function, line 3994) `static int unit_cgroup_freezer_kernel_state(Unit *u, FreezerState *ret)`
  - `unit_cgroup_freezer_action` (function, line 4027) `int unit_cgroup_freezer_action(Unit *u, FreezerAction action)`
  - `unit_get_cpuset` (function, line 4097) `int unit_get_cpuset(Unit *u, CPUSet *cpus, const char *name)`
  - `cgroup_runtime_new` (function, line 4120) `CGroupRuntime* cgroup_runtime_new(void)`
  - `cgroup_runtime_free` (function, line 4154) `CGroupRuntime* cgroup_runtime_free(CGroupRuntime *crt)`
  - `serialize_cgroup_mask` (function, line 4218) `static int serialize_cgroup_mask(FILE *f, const char *key, CGroupMask mask)`
  - `cgroup_runtime_serialize` (function, line 4235) `int cgroup_runtime_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `cgroup_runtime_deserialize_one` (function, line 4358) `int cgroup_runtime_deserialize_one(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `security` (function, line 901) `* security (as users who got delegated cgroups could turn it off if they like), but this shouldn't * be a big problem given this communicates delegation state to clients, but the manager never reads *`
  - `siblings` (function, line 2621) `* that all our siblings (i.e. units that are in the same slice as we are) have cgroups, too. On the * other hand, when a controller is removed from realized set, it may become unnecessary in siblings `
  - `exit` (function, line 2697) `* the processes exit (e.g. the processes were in D-state and exited after the unit was marked as * failed) we need the cgroup paths to continue to be tracked by the manager so they can be looked up * `
  - `that` (function, line 3963) `* Note that (currently) the kernel doesn't actually update cgroup * file modification times, so we can't just serialize and then check * the mtime for file(s) we are interested in. */ (void) unit_chec`
  - `CGROUP_CPU_QUOTA_DEFAULT_PERIOD_USEC` (macro, line 60) `#define CGROUP_CPU_QUOTA_DEFAULT_PERIOD_USEC`
  - `LOG_LEVEL_CGROUP_WRITE` (macro, line 65) `#define LOG_LEVEL_CGROUP_WRITE(r)`
  - `FORMAT_CGROUP_DIFF_MAX` (macro, line 394) `#define FORMAT_CGROUP_DIFF_MAX`
  - `MATCH_DESERIALIZE` (macro, line 4303) `#define MATCH_DESERIALIZE(u, key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 4322) `#define MATCH_DESERIALIZE_IMMEDIATE(u, key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_METRIC` (macro, line 4339) `#define MATCH_DESERIALIZE_METRIC(u, key, l, v, parse_func, target)`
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
  - `cgroup_tasks_max_isset` (function, line 19) `static inline bool cgroup_tasks_max_isset(const CGroupTasksMax *tasks_max)`
  - `cgroup_context_want_memory_pressure` (function, line 356) `static inline bool cgroup_context_want_memory_pressure(const CGroupContext *c)`
  - `cgroup_context_has_device_policy` (function, line 363) `static inline bool cgroup_context_has_device_policy(const CGroupContext *c)`
  - `cgroup_tasks_max_resolve` (function, line 23) `uint64_t cgroup_tasks_max_resolve(const CGroupTasksMax *tasks_max);`
  - `cgroup_context_cpu_weight` (function, line 338) `uint64_t cgroup_context_cpu_weight(CGroupContext *c, ManagerState state);`
  - `cgroup_cpu_adjust_period` (function, line 340) `usec_t cgroup_cpu_adjust_period(usec_t period, usec_t quota, usec_t resolution, usec_t max_period);`
  - `cgroup_context_init` (function, line 342) `void cgroup_context_init(CGroupContext *c);`
  - `cgroup_context_done` (function, line 343) `void cgroup_context_done(CGroupContext *c);`
  - `cgroup_context_dump` (function, line 345) `void cgroup_context_dump(Unit *u, FILE* f, const char *prefix);`
  - `cgroup_context_dump_socket_bind_item` (function, line 346) `void cgroup_context_dump_socket_bind_item(const CGroupSocketBindItem *item, FILE *f);`
  - `cgroup_context_dump_socket_bind_items` (function, line 347) `void cgroup_context_dump_socket_bind_items(const CGroupSocketBindItem *items, FILE *f);`
  - `cgroup_context_free_device_allow` (function, line 349) `void cgroup_context_free_device_allow(CGroupContext *c, CGroupDeviceAllow *a);`
  - `cgroup_context_free_io_device_weight` (function, line 350) `void cgroup_context_free_io_device_weight(CGroupContext *c, CGroupIODeviceWeight *w);`
  - `cgroup_context_free_io_device_limit` (function, line 351) `void cgroup_context_free_io_device_limit(CGroupContext *c, CGroupIODeviceLimit *l);`
  - `cgroup_context_free_io_device_latency` (function, line 352) `void cgroup_context_free_io_device_latency(CGroupContext *c, CGroupIODeviceLatency *l);`
  - `cgroup_context_remove_bpf_foreign_program` (function, line 353) `void cgroup_context_remove_bpf_foreign_program(CGroupContext *c, CGroupBPFForeignProgram *p);`
  - `cgroup_context_remove_socket_bind` (function, line 354) `void cgroup_context_remove_socket_bind(CGroupSocketBindItem **head);`
  - `cgroup_context_add_device_allow` (function, line 370) `int cgroup_context_add_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p);`
  - `cgroup_context_add_or_update_device_allow` (function, line 371) `int cgroup_context_add_or_update_device_allow(CGroupContext *c, const char *dev, CGroupDevicePermissions p);`
  - `cgroup_context_add_bpf_foreign_program` (function, line 372) `int cgroup_context_add_bpf_foreign_program(CGroupContext *c, uint32_t attach_type, const char *path);`
  - `unit_invalidate_cgroup_members_masks` (function, line 382) `void unit_invalidate_cgroup_members_masks(Unit *u);`
  - `unit_add_family_to_cgroup_realize_queue` (function, line 384) `void unit_add_family_to_cgroup_realize_queue(Unit *u);`
  - `unit_get_cgroup_path_with_fallback` (function, line 386) `int unit_get_cgroup_path_with_fallback(const Unit *u, char **ret);`
  - `unit_realize_cgroup` (function, line 388) `int unit_realize_cgroup(Unit *u);`
  - `unit_prune_cgroup` (function, line 389) `void unit_prune_cgroup(Unit *u);`
  - `unit_add_to_cgroup_realize_queue` (function, line 390) `void unit_add_to_cgroup_realize_queue(Unit *u);`
  - `unit_cgroup_is_empty` (function, line 392) `int unit_cgroup_is_empty(Unit *u);`
  - `unit_release_cgroup` (function, line 393) `void unit_release_cgroup(Unit *u, bool drop_cgroup_runtime);`
  - `unit_check_oomd_kill` (function, line 395) `int unit_check_oomd_kill(Unit *u);`
  - `unit_check_oom` (function, line 396) `int unit_check_oom(Unit *u);`
  - `unit_attach_pids_to_cgroup` (function, line 398) `int unit_attach_pids_to_cgroup(Unit *u, Set *pids, const char *suffix_path);`
  - `unit_remove_subcgroup` (function, line 399) `int unit_remove_subcgroup(Unit *u, const char *suffix_path);`
  - `manager_setup_cgroup` (function, line 401) `int manager_setup_cgroup(Manager *m);`
  - `manager_shutdown_cgroup` (function, line 402) `void manager_shutdown_cgroup(Manager *m, bool delete);`
  - `manager_dispatch_cgroup_realize_queue` (function, line 404) `unsigned manager_dispatch_cgroup_realize_queue(Manager *m);`
  - `manager_get_unit_by_cgroup` (function, line 406) `Unit* manager_get_unit_by_cgroup(Manager *m, const char *cgroup);`
  - `manager_get_unit_by_pidref_cgroup` (function, line 407) `Unit* manager_get_unit_by_pidref_cgroup(Manager *m, const PidRef *pid);`
  - `manager_get_unit_by_pidref_watching` (function, line 408) `Unit* manager_get_unit_by_pidref_watching(Manager *m, const PidRef *pid);`
  - `manager_get_unit_by_pidref` (function, line 409) `Unit* manager_get_unit_by_pidref(Manager *m, PidRef *pid);`
  - `unit_search_main_pid` (function, line 411) `int unit_search_main_pid(Unit *u, PidRef *ret);`
  - `unit_get_memory_available` (function, line 413) `int unit_get_memory_available(Unit *u, uint64_t *ret);`
  - `unit_get_memory_accounting` (function, line 414) `int unit_get_memory_accounting(Unit *u, CGroupMemoryAccountingMetric metric, uint64_t *ret);`
  - `unit_get_tasks_current` (function, line 415) `int unit_get_tasks_current(Unit *u, uint64_t *ret);`
  - `unit_get_cpu_usage` (function, line 416) `int unit_get_cpu_usage(Unit *u, nsec_t *ret);`
  - `unit_get_io_accounting` (function, line 417) `int unit_get_io_accounting(Unit *u, CGroupIOAccountingMetric metric, uint64_t *ret);`
  - `unit_get_ip_accounting` (function, line 418) `int unit_get_ip_accounting(Unit *u, CGroupIPAccountingMetric metric, uint64_t *ret);`
  - `unit_get_effective_limit` (function, line 419) `int unit_get_effective_limit(Unit *u, CGroupLimitType type, uint64_t *ret);`
  - `unit_reset_accounting` (function, line 421) `int unit_reset_accounting(Unit *u);`
  - `manager_owns_host_root_cgroup` (function, line 429) `bool manager_owns_host_root_cgroup(Manager *m);`
  - `unit_has_host_root_cgroup` (function, line 430) `bool unit_has_host_root_cgroup(const Unit *u);`
  - `unit_has_startup_cgroup_constraints` (function, line 432) `bool unit_has_startup_cgroup_constraints(Unit *u);`
  - `unit_invalidate_cgroup` (function, line 434) `bool unit_invalidate_cgroup(Unit *u, CGroupMask m);`
  - `unit_invalidate_cgroup_bpf_firewall` (function, line 435) `void unit_invalidate_cgroup_bpf_firewall(Unit *u);`
  - `manager_invalidate_startup_units` (function, line 437) `void manager_invalidate_startup_units(Manager *m);`
  - `unit_cgroup_catchup` (function, line 441) `void unit_cgroup_catchup(Unit *u);`
  - `unit_cgroup_delegate` (function, line 443) `bool unit_cgroup_delegate(Unit *u);`
  - `unit_get_cpuset` (function, line 445) `int unit_get_cpuset(Unit *u, CPUSet *cpus, const char *name);`
  - `unit_cgroup_freezer_action` (function, line 447) `int unit_cgroup_freezer_action(Unit *u, FreezerAction action);`
  - `cgroup_runtime_new` (function, line 451) `CGroupRuntime* cgroup_runtime_new(void);`
  - `cgroup_runtime_free` (function, line 452) `CGroupRuntime* cgroup_runtime_free(CGroupRuntime *crt);`
  - `cgroup_runtime_serialize` (function, line 455) `int cgroup_runtime_serialize(Unit *u, FILE *f, FDSet *fds);`
  - `cgroup_runtime_deserialize_one` (function, line 456) `int cgroup_runtime_deserialize_one(Unit *u, const char *key, const char *value, FDSet *fds);`
  - `CGROUP_TASKS_MAX_UNSET` (macro, line 17) `#define CGROUP_TASKS_MAX_UNSET`
  - `UNIT_CGROUP_BOOL` (macro, line 423) `#define UNIT_CGROUP_BOOL(u, name)`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/list.h`, `src/core/core-forward.h`, `src/shared/cpu-set-util.h`, `src/shared/firewall-util.h`
- Imported by: `src/core/bpf-bind-iface.c`, `src/core/bpf-devices.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/job.c`, `src/core/manager.h`, `src/core/mount.h`, `src/core/scope.h`, `src/core/service.h`, `src/core/slice.h`, `src/core/socket.h`, `src/core/swap.h`, `src/core/unit-serialize.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-unit.c`, `src/test/test-bpf-devices.c`, `src/test/test-cgroup-cpu.c`, `src/test/test-cgroup-mask.c`, `src/test/test-tables.c`

## src/core/clock-warp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clock_reset_timewarp` (function, line 14) `int clock_reset_timewarp(void)`
  - `clock_apply_epoch` (function, line 25) `void clock_apply_epoch(bool allow_backwards)`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/core/clock-warp.h`, `src/shared/clock-util.h`, `src/systemd/sd-messages.h`

## src/core/clock-warp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `clock_reset_timewarp` (function, line 6) `int clock_reset_timewarp(void);`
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
  - `freeze_or_exit_or_reboot` (function, line 25) `_noreturn_ void freeze_or_exit_or_reboot(void)`
  - `crash` (function, line 60) `_noreturn_ static void crash(int sig, siginfo_t *siginfo, void *context)`
  - `install_crash_handler` (function, line 197) `void install_crash_handler(void)`
- Depends on: `src/basic/constants.h`, `src/basic/dlfcn-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/raw-clone.h`, `src/basic/rlimit-util.h`, `src/basic/signal-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/virt.h`, `src/core/crash-handler.h`, `src/core/main.h`, `src/shared/exit-status.h`, `src/systemd/sd-messages.h`

## src/core/crash-handler.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CrashAction` (enum, line 6)
  - `freeze_or_exit_or_reboot` (function, line 16) `_noreturn_ void freeze_or_exit_or_reboot(void);`
  - `install_crash_handler` (function, line 17) `void install_crash_handler(void);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/crash-handler.c`, `src/core/main.c`, `src/core/main.h`

## src/core/dbus-automount.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_automount_set_transient_property` (function, line 21) `static int bus_automount_set_transient_property(
                Automount *a,
                co...`
  - `bus_automount_set_property` (function, line 51) `int bus_automount_set_property(
                Unit *u,
                const char *name,
      ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 9) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, automount_result, AutomountResult);`
- Depends on: `src/basic/string-util.h`, `src/core/automount.h`, `src/core/dbus-automount.h`, `src/core/dbus-util.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-automount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_automount_set_property` (function, line 10) `int bus_automount_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_automount_vtable` (variable, line 8) `extern const sd_bus_vtable bus_automount_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/automount.c`, `src/core/dbus-automount.c`, `src/core/dbus.c`

## src/core/dbus-cgroup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_cgroup_mask` (function, line 34) `static int property_get_cgroup_mask(
                sd_bus *bus,
                const char *pat...`
  - `property_get_delegate_controllers` (function, line 65) `static int property_get_delegate_controllers(
                sd_bus *bus,
                const ...`
  - `property_get_cpuset` (function, line 85) `static int property_get_cpuset(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_io_device_weight` (function, line 105) `static int property_get_io_device_weight(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 124) `LIST_FOREACH(device_weights, w, c->io_device_weights)`
  - `property_get_io_device_limits` (function, line 133) `static int property_get_io_device_limits(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 152) `LIST_FOREACH(device_limits, l, c->io_device_limits)`
  - `property_get_io_device_latency` (function, line 167) `static int property_get_io_device_latency(
                sd_bus *bus,
                const cha...`
  - `LIST_FOREACH` (function, line 186) `LIST_FOREACH(device_latencies, l, c->io_device_latencies)`
  - `property_get_device_allow` (function, line 195) `static int property_get_device_allow(
                sd_bus *bus,
                const char *pa...`
  - `LIST_FOREACH` (function, line 214) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `property_get_ip_address_access` (function, line 223) `static int property_get_ip_address_access(
                sd_bus *bus,
                const cha...`
  - `SET_FOREACH` (function, line 240) `SET_FOREACH(i, *prefixes)`
  - `property_get_bpf_foreign_program` (function, line 266) `static int property_get_bpf_foreign_program(
                sd_bus *bus,
                const c...`
  - `LIST_FOREACH` (function, line 281) `LIST_FOREACH(programs, p, c->bpf_foreign_programs)`
  - `property_get_socket_bind` (function, line 292) `static int property_get_socket_bind(
                sd_bus *bus,
                const char *pat...`
  - `LIST_FOREACH` (function, line 308) `LIST_FOREACH(socket_bind_items, i, *items)`
  - `property_get_restrict_network_interfaces` (function, line 317) `static int property_get_restrict_network_interfaces(
                sd_bus *bus,
               ...`
  - `property_get_cgroup_nft_set` (function, line 347) `static int property_get_cgroup_nft_set(
                sd_bus *bus,
                const char *...`
  - `FOREACH_ARRAY` (function, line 366) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `bus_cgroup_set_transient_property` (function, line 455) `static int bus_cgroup_set_transient_property(
                Unit *u,
                CGroupCont...`
  - `bus_cgroup_set_boolean` (function, line 777) `static int bus_cgroup_set_boolean(
                Unit *u,
                const char *name,
   ...`
  - `bus_cgroup_set_cpu_weight` (function, line 923) `static int bus_cgroup_set_cpu_weight(
                Unit *u,
                const char *name,
...`
  - `bus_cgroup_set_tasks_max` (function, line 952) `static int bus_cgroup_set_tasks_max(
                Unit *u,
                const char *name,
 ...`
  - `bus_cgroup_set_tasks_max_scale` (function, line 988) `static int bus_cgroup_set_tasks_max_scale(
                Unit *u,
                const char *n...`
  - `bus_cgroup_set_property` (function, line 1021) `int bus_cgroup_set_property(
                Unit *u,
                CGroupContext *c,
         ...`
  - `LIST_FOREACH` (function, line 1248) `LIST_FOREACH(device_limits, b, c->io_device_limits)
                                        if (p...`
  - `LIST_FOREACH` (function, line 1334) `LIST_FOREACH(device_weights, b, c->io_device_weights)
                                        if ...`
  - `LIST_FOREACH` (function, line 1408) `LIST_FOREACH(device_latencies, b, c->io_device_latencies)
                                       ...`
  - `LIST_FOREACH` (function, line 1831) `else
                                LIST_FOREACH(socket_bind_items, item, *list)`
  - `STRV_FOREACH` (function, line 1881) `STRV_FOREACH(s, l)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 28) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_cgroup_device_policy, cgroup_device_policy, CGroupDevicePolicy);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 32) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_blockio_ast, "a(st)", 0);`
  - `BUS_DEFINE_SET_CGROUP_WEIGHT` (macro, line 803) `#define BUS_DEFINE_SET_CGROUP_WEIGHT(function, mask, check, val)`
  - `BUS_DEFINE_SET_CGROUP_LIMIT` (macro, line 840) `#define BUS_DEFINE_SET_CGROUP_LIMIT(function, mask, scale, minimum)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/escape.h`, `src/basic/limits-util.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/cgroup.h`, `src/core/dbus-cgroup.h`, `src/core/manager.h`, `src/core/varlink.h`, `src/shared/bpf-program.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-message-util.h`, `src/shared/in-addr-prefix-util.h`

## src/core/dbus-cgroup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_tasks_max` (function, line 10) `int bus_property_get_tasks_max( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_cgroup_pressure_watch` (function, line 18) `int bus_property_get_cgroup_pressure_watch( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_cgroup_set_property` (function, line 27) `int bus_cgroup_set_property( Unit *u, CGroupContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_cgroup_vtable` (variable, line 8) `extern const sd_bus_vtable bus_cgroup_vtable[];`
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
  - `bus_device_vtable` (variable, line 6) `extern const sd_bus_vtable bus_device_vtable[];`
- Depends on: `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-device.c`, `src/core/dbus.c`

## src/core/dbus-execute.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_environment_files` (function, line 83) `static int property_get_environment_files(
                sd_bus *bus,
                const cha...`
  - `STRV_FOREACH` (function, line 102) `STRV_FOREACH(j, c->environment_files)`
  - `property_get_cpu_affinity` (function, line 113) `static int property_get_cpu_affinity(
                sd_bus *bus,
                const char *pa...`
  - `property_get_numa_mask` (function, line 143) `static int property_get_numa_mask(
                sd_bus *bus,
                const char *path,...`
  - `property_get_numa_policy` (function, line 164) `static int property_get_numa_policy(
                sd_bus *bus,
                const char *pat...`
  - `property_get_syscall_filter` (function, line 183) `static int property_get_syscall_filter(
                sd_bus *bus,
                const char *...`
  - `property_get_syscall_log` (function, line 218) `static int property_get_syscall_log(
                sd_bus *bus,
                const char *pat...`
  - `property_get_syscall_archs` (function, line 253) `static int property_get_syscall_archs(
                sd_bus *bus,
                const char *p...`
  - `property_get_selinux_context` (function, line 280) `static int property_get_selinux_context(
                sd_bus *bus,
                const char ...`
  - `property_get_apparmor_profile` (function, line 297) `static int property_get_apparmor_profile(
                sd_bus *bus,
                const char...`
  - `property_get_smack_process_label` (function, line 314) `static int property_get_smack_process_label(
                sd_bus *bus,
                const c...`
  - `property_get_address_families` (function, line 331) `static int property_get_address_families(
                sd_bus *bus,
                const char...`
  - `property_get_working_directory` (function, line 366) `static int property_get_working_directory(
                sd_bus *bus,
                const cha...`
  - `property_get_stdio_fdname` (function, line 392) `static int property_get_stdio_fdname(
                sd_bus *bus,
                const char *pa...`
  - `property_get_input_data` (function, line 420) `static int property_get_input_data(
                sd_bus *bus,
                const char *path...`
  - `property_get_restrict_filesystems` (function, line 438) `static int property_get_restrict_filesystems(
                sd_bus *bus,
                const ...`
  - `property_get_bind_paths` (function, line 473) `static int property_get_bind_paths(
                sd_bus *bus,
                const char *path...`
  - `FOREACH_ARRAY` (function, line 496) `FOREACH_ARRAY(i, c->bind_mounts, c->n_bind_mounts)`
  - `property_get_temporary_filesystems` (function, line 513) `static int property_get_temporary_filesystems(
                sd_bus *bus,
                const...`
  - `FOREACH_ARRAY` (function, line 533) `FOREACH_ARRAY(t, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `property_get_log_extra_fields` (function, line 545) `static int property_get_log_extra_fields(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 565) `FOREACH_ARRAY(i, c->log_extra_fields, c->n_log_extra_fields)`
  - `sd_bus_message_append_log_filter_patterns` (function, line 574) `static int sd_bus_message_append_log_filter_patterns(sd_bus_message *reply, Set *patterns, bool i...`
  - `SET_FOREACH` (function, line 580) `SET_FOREACH(pattern, patterns)`
  - `property_get_log_filter_patterns` (function, line 589) `static int property_get_log_filter_patterns(
                sd_bus *bus,
                const c...`
  - `property_get_set_credential` (function, line 621) `static int property_get_set_credential(
                sd_bus *bus,
                const char *...`
  - `HASHMAP_FOREACH` (function, line 642) `HASHMAP_FOREACH(sc, c->set_credentials)`
  - `property_get_load_credential` (function, line 667) `static int property_get_load_credential(
                sd_bus *bus,
                const char ...`
  - `HASHMAP_FOREACH` (function, line 688) `HASHMAP_FOREACH(lc, c->load_credentials)`
  - `property_get_import_credential` (function, line 701) `static int property_get_import_credential(
                sd_bus *bus,
                const cha...`
  - `ORDERED_SET_FOREACH` (function, line 722) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `property_get_import_credential_ex` (function, line 731) `static int property_get_import_credential_ex(
                sd_bus *bus,
                const ...`
  - `ORDERED_SET_FOREACH` (function, line 752) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `property_get_root_hash` (function, line 761) `static int property_get_root_hash(
                sd_bus *bus,
                const char *path,...`
  - `property_get_root_hash_sig` (function, line 779) `static int property_get_root_hash_sig(
                sd_bus *bus,
                const char *p...`
  - `bus_append_mount_options` (function, line 797) `static int bus_append_mount_options(
                sd_bus_message *reply,
                const...`
  - `property_get_root_image_options` (function, line 824) `static int property_get_root_image_options(
                sd_bus *bus,
                const ch...`
  - `property_get_mount_images` (function, line 842) `static int property_get_mount_images(
                sd_bus *bus,
                const char *pa...`
  - `FOREACH_ARRAY` (function, line 862) `FOREACH_ARRAY(i, c->mount_images, c->n_mount_images)`
  - `property_get_extension_images` (function, line 887) `static int property_get_extension_images(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 907) `FOREACH_ARRAY(i, c->extension_images, c->n_extension_images)`
  - `property_get_exec_dir` (function, line 931) `static int property_get_exec_dir(
                sd_bus *bus,
                const char *path,
...`
  - `FOREACH_ARRAY` (function, line 951) `FOREACH_ARRAY(i, d->items, d->n_items)`
  - `property_get_exec_dir_symlink` (function, line 960) `static int property_get_exec_dir_symlink(
                sd_bus *bus,
                const char...`
  - `FOREACH_ARRAY` (function, line 980) `FOREACH_ARRAY(i, d->items, d->n_items)
                if (strv_isempty(i->symlinks))`
  - `STRV_FOREACH` (function, line 988) `STRV_FOREACH(dst, i->symlinks)`
  - `property_get_exec_quota` (function, line 997) `static int property_get_exec_quota(sd_bus *bus,
                const char *path,
               ...`
  - `property_get_image_policy` (function, line 1013) `static int property_get_image_policy(
                sd_bus *bus,
                const char *pa...`
  - `property_get_private_tmp` (function, line 1037) `static int property_get_private_tmp(
                sd_bus *bus,
                const char *pat...`
  - `property_get_private_users` (function, line 1052) `static int property_get_private_users(
                sd_bus *bus,
                const char *p...`
  - `property_get_protect_control_groups` (function, line 1067) `static int property_get_protect_control_groups(
                sd_bus *bus,
                cons...`
  - `property_get_protect_hostname` (function, line 1082) `static int property_get_protect_hostname(
                sd_bus *bus,
                const char...`
  - `property_get_protect_hostname_ex` (function, line 1097) `static int property_get_protect_hostname_ex(
                sd_bus *bus,
                const c...`
  - `property_get_unsigned_as_uint16` (function, line 1111) `static int property_get_unsigned_as_uint16(
                sd_bus *bus,
                const ch...`
  - `property_get_bpf_delegate_commands` (function, line 1128) `static int property_get_bpf_delegate_commands(
                sd_bus *bus,
                const...`
  - `property_get_bpf_delegate_maps` (function, line 1149) `static int property_get_bpf_delegate_maps(
                sd_bus *bus,
                const cha...`
  - `property_get_bpf_delegate_programs` (function, line 1170) `static int property_get_bpf_delegate_programs(
                sd_bus *bus,
                const...`
  - `property_get_bpf_delegate_attachments` (function, line 1191) `static int property_get_bpf_delegate_attachments(
                sd_bus *bus,
                co...`
  - `property_get_quota_usage` (function, line 1420) `static int property_get_quota_usage(
                sd_bus *bus,
                const char *pat...`
  - `append_exec_command` (function, line 1474) `static int append_exec_command(sd_bus_message *reply, ExecCommand *c)`
  - `append_exec_ex_command` (function, line 1510) `static int append_exec_ex_command(sd_bus_message *reply, ExecCommand *c)`
  - `bus_property_get_exec_command` (function, line 1554) `int bus_property_get_exec_command(
                sd_bus *bus,
                const char *path,...`
  - `bus_property_get_exec_command_list` (function, line 1580) `int bus_property_get_exec_command_list(
                sd_bus *bus,
                const char *...`
  - `LIST_FOREACH` (function, line 1599) `LIST_FOREACH(command, c, exec_command)`
  - `bus_property_get_exec_ex_command_list` (function, line 1608) `int bus_property_get_exec_ex_command_list(
                sd_bus *bus,
                const cha...`
  - `LIST_FOREACH` (function, line 1627) `LIST_FOREACH(command, c, exec_command)`
  - `exec_command_flags_to_exec_chars` (function, line 1636) `static char* exec_command_flags_to_exec_chars(ExecCommandFlags flags)`
  - `bus_set_transient_exec_command` (function, line 1644) `int bus_set_transient_exec_command(
                Unit *u,
                const char *name,
  ...`
  - `LIST_FOREACH` (function, line 1768) `LIST_FOREACH(command, c, *exec_command)`
  - `parse_personality` (function, line 1807) `static int parse_personality(const char *s, unsigned long *p)`
  - `mount_propagation_flag_to_string_with_check` (function, line 1820) `static const char* mount_propagation_flag_to_string_with_check(unsigned long n)`
  - `bus_exec_context_set_transient_property` (function, line 1853) `int bus_exec_context_set_transient_property(
                Unit *u,
                ExecContext...`
  - `STRV_FOREACH` (function, line 2471) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 2892) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 2964) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 3053) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 3568) `STRV_FOREACH(i, c->environment_files)`
  - `STRV_FOREACH` (function, line 3680) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 3762) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 3786) `STRV_FOREACH(source, l)`
  - `FOREACH_ARRAY` (function, line 4140) `FOREACH_ARRAY(i, mount_images, n_mount_images)`
  - `FOREACH_ARRAY` (function, line 4233) `FOREACH_ARRAY(i, extension_images, n_extension_images)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 51) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_exec_input, exec_input, ExecInput);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 62) `static BUS_DEFINE_PROPERTY_GET(property_get_ioprio, "i", ExecContext, exec_context_get_effective_ioprio);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 65) `static BUS_DEFINE_PROPERTY_GET2(property_get_ioprio_class, "i", ExecContext, exec_context_get_effective_ioprio, ioprio_prio_class);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 67) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_empty_string, "s", NULL);`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 68) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_private_tmp_ex, "s", PrivateTmp, private_tmp_to_string);`
  - `BUS_DEFINE_SET_TRANSIENT` (function, line 1827) `static BUS_DEFINE_SET_TRANSIENT(nsec, "t", uint64_t, nsec_t, NSEC_FMT);`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (function, line 1828) `static BUS_DEFINE_SET_TRANSIENT_IS_VALID(log_level, "i", int32_t, int, "%" PRIi32, log_level_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 1832) `static BUS_DEFINE_SET_TRANSIENT_PARSE(std_input, ExecInput, exec_input_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE_PTR` (function, line 1841) `static BUS_DEFINE_SET_TRANSIENT_PARSE_PTR(bpf_delegate_commands, uint64_t, bpf_delegate_commands_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (function, line 1848) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(secure_bits, "i", int32_t, int, "%" PRIi32, secure_bits_to_string_alloc_with_check);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 1851) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(mount_propagation_flag, "t", uint64_t, unsigned long, "%" PRIu64, mount_propagation_flag_to_string_with_check);`
  - `cpu_set_add_set` (function, line 3105) `* cpu_set_add_set(), because we don't want to care if the existing size we * got over dbus is appropriate. */ r = cpu_set_add_set(cpuset, &set);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/iovec-util.h`, `src/basic/memstream-util.h`, `src/basic/mountpoint-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/core/bpf-restrict-fs.h`, `src/core/dbus-execute.h`, `src/core/dbus-util.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/namespace.h`, `src/core/unit.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/cpu-set-util.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/ioprio-util.h`, `src/shared/nsflags.h`, `src/shared/pcre2-util.h`, `src/shared/seccomp-util.h`, `src/shared/securebits-util.h`, `src/shared/specifier.h`

## src/core/dbus-execute.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_exec_output` (function, line 29) `int bus_property_get_exec_output( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_command` (function, line 37) `int bus_property_get_exec_command( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_command_list` (function, line 45) `int bus_property_get_exec_command_list( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_ex_command_list` (function, line 53) `int bus_property_get_exec_ex_command_list( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_exec_preserve_mode` (function, line 61) `int bus_property_get_exec_preserve_mode( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_exec_context_set_transient_property` (function, line 70) `int bus_exec_context_set_transient_property( Unit *u, ExecContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_exec_command` (function, line 77) `int bus_set_transient_exec_command( Unit *u, const char *name, ExecCommand **exec_command, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_set_transient_exec_preserve_mode` (function, line 84) `int bus_set_transient_exec_preserve_mode( Unit *u, const char *name, ExecPreserveMode *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_exec_vtable` (variable, line 26) `extern const sd_bus_vtable bus_exec_vtable[];`
  - `bus_unit_exec_vtable` (variable, line 27) `extern const sd_bus_vtable bus_unit_exec_vtable[];`
  - `BUS_EXEC_STATUS_VTABLE` (macro, line 9) `#define BUS_EXEC_STATUS_VTABLE(prefix, offset, flags)`
  - `BUS_EXEC_COMMAND_VTABLE` (macro, line 17) `#define BUS_EXEC_COMMAND_VTABLE(name, offset, flags)`
  - `BUS_EXEC_COMMAND_LIST_VTABLE` (macro, line 20) `#define BUS_EXEC_COMMAND_LIST_VTABLE(name, offset, flags)`
  - `BUS_EXEC_EX_COMMAND_LIST_VTABLE` (macro, line 23) `#define BUS_EXEC_EX_COMMAND_LIST_VTABLE(name, offset, flags)`
- Depends on: `src/core/core-forward.h`, `src/shared/bus-get-properties.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-swap.c`, `src/core/dbus.c`

## src/core/dbus-job.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_unit` (function, line 23) `static int property_get_unit(
                sd_bus *bus,
                const char *path,
    ...`
  - `bus_job_method_cancel` (function, line 45) `int bus_job_method_cancel(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_job_method_get_waiting_jobs` (function, line 71) `int bus_job_method_get_waiting_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `FOREACH_ARRAY` (function, line 92) `FOREACH_ARRAY(i, list, n)`
  - `bus_job_find` (function, line 145) `static int bus_job_find(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
  - `bus_job_enumerate` (function, line 163) `static int bus_job_enumerate(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus...`
  - `HASHMAP_FOREACH` (function, line 173) `HASHMAP_FOREACH(j, m->jobs)`
  - `send_new_signal` (function, line 195) `static int send_new_signal(sd_bus *bus, void *userdata)`
  - `send_changed_signal` (function, line 223) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_job_send_change_signal` (function, line 236) `void bus_job_send_change_signal(Job *j)`
  - `bus_job_send_pending_change_signal` (function, line 259) `void bus_job_send_pending_change_signal(Job *j, bool including_new)`
  - `send_removed_signal` (function, line 274) `static int send_removed_signal(sd_bus *bus, void *userdata)`
  - `bus_job_send_removed_signal` (function, line 302) `void bus_job_send_removed_signal(Job *j)`
  - `bus_job_track_handler` (function, line 318) `static int bus_job_track_handler(sd_bus_track *t, void *userdata)`
  - `bus_job_allocate_bus_track` (function, line 330) `static int bus_job_allocate_bus_track(Job *j)`
  - `bus_job_coldplug_bus_track` (function, line 340) `int bus_job_coldplug_bus_track(Job *j)`
  - `bus_job_track_sender` (function, line 361) `int bus_job_track_sender(Job *j, sd_bus_message *m)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 20) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, job_type, JobType);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/core/dbus-job.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/job.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/core/dbus-job.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_job_method_cancel` (function, line 11) `int bus_job_method_cancel(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_job_method_get_waiting_jobs` (function, line 12) `int bus_job_method_get_waiting_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_job_send_change_signal` (function, line 14) `void bus_job_send_change_signal(Job *j);`
  - `bus_job_send_pending_change_signal` (function, line 15) `void bus_job_send_pending_change_signal(Job *j, bool including_new);`
  - `bus_job_send_removed_signal` (function, line 16) `void bus_job_send_removed_signal(Job *j);`
  - `bus_job_coldplug_bus_track` (function, line 18) `int bus_job_coldplug_bus_track(Job *j);`
  - `bus_job_track_sender` (function, line 19) `int bus_job_track_sender(Job *j, sd_bus_message *m);`
  - `bus_job_vtable` (variable, line 8) `extern const sd_bus_vtable bus_job_vtable[];`
  - `job_object` (variable, line 9) `extern const BusObjectImplementation job_object;`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/job.c`, `src/core/manager.c`, `src/core/varlink-unit.c`

## src/core/dbus-kill.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_restart_kill_signal` (function, line 12) `static int property_get_restart_kill_signal(
                sd_bus *bus,
                const c...`
  - `bus_kill_context_set_transient_property` (function, line 45) `int bus_kill_context_set_transient_property(
                Unit *u,
                KillContext...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 10) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_kill_mode, kill_mode, KillMode);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 39) `static BUS_DEFINE_SET_TRANSIENT_PARSE(kill_mode, KillMode, kill_mode_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 40) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(kill_signal, "i", int32_t, int, "%" PRIi32, signal_to_string_with_check);`
- Depends on: `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/core/dbus-kill.h`, `src/core/dbus-util.h`, `src/core/kill.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-kill.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_kill_context_set_transient_property` (function, line 10) `int bus_kill_context_set_transient_property( Unit *u, KillContext *c, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_kill_vtable` (variable, line 8) `extern const sd_bus_vtable bus_kill_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-kill.c`, `src/core/dbus-mount.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus.c`

## src/core/dbus-manager.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GenericUnitOperationFlags` (enum, line 794)
  - `unit_file_bools_to_flags` (function, line 57) `static UnitFileFlags unit_file_bools_to_flags(bool runtime, bool force)`
  - `property_get_virtualization` (function, line 78) `static int property_get_virtualization(
                sd_bus *bus,
                const char *...`
  - `property_get_confidential_virtualization` (function, line 104) `static int property_get_confidential_virtualization(
                sd_bus *bus,
               ...`
  - `property_get_tainted` (function, line 125) `static int property_get_tainted(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_set_log_target` (function, line 144) `static int property_set_log_target(
                sd_bus *bus,
                const char *path...`
  - `property_set_log_level` (function, line 179) `static int property_set_log_level(
                sd_bus *bus,
                const char *path,...`
  - `property_get_environment` (function, line 214) `static int property_get_environment(
                sd_bus *bus,
                const char *pat...`
  - `property_get_show_status` (function, line 237) `static int property_get_show_status(
                sd_bus *bus,
                const char *pat...`
  - `property_get_runtime_watchdog` (function, line 254) `static int property_get_runtime_watchdog(
                sd_bus *bus,
                const char...`
  - `property_get_pretimeout_watchdog` (function, line 271) `static int property_get_pretimeout_watchdog(
                sd_bus *bus,
                const c...`
  - `property_get_pretimeout_watchdog_governor` (function, line 288) `static int property_get_pretimeout_watchdog_governor(
                sd_bus *bus,
              ...`
  - `property_get_reboot_watchdog` (function, line 305) `static int property_get_reboot_watchdog(
                sd_bus *bus,
                const char ...`
  - `property_get_kexec_watchdog` (function, line 322) `static int property_get_kexec_watchdog(
                sd_bus *bus,
                const char *...`
  - `property_set_watchdog` (function, line 339) `static int property_set_watchdog(Manager *m, WatchdogType type, sd_bus_message *value)`
  - `property_set_runtime_watchdog` (function, line 356) `static int property_set_runtime_watchdog(
                sd_bus *bus,
                const char...`
  - `property_set_pretimeout_watchdog` (function, line 368) `static int property_set_pretimeout_watchdog(
                sd_bus *bus,
                const c...`
  - `property_set_pretimeout_watchdog_governor` (function, line 380) `static int property_set_pretimeout_watchdog_governor(
                sd_bus *bus,
              ...`
  - `property_set_reboot_watchdog` (function, line 402) `static int property_set_reboot_watchdog(
                sd_bus *bus,
                const char ...`
  - `property_set_kexec_watchdog` (function, line 414) `static int property_set_kexec_watchdog(
                sd_bus *bus,
                const char *...`
  - `property_get_oom_score_adjust` (function, line 431) `static int property_get_oom_score_adjust(
                sd_bus *bus,
                const char...`
  - `property_get_transactions_with_cycle` (function, line 458) `static int property_get_transactions_with_cycle(
                sd_bus *bus,
                con...`
  - `SET_FOREACH` (function, line 478) `SET_FOREACH(id, m->transactions_with_cycle)`
  - `bus_get_unit_by_name` (function, line 487) `static int bus_get_unit_by_name(Manager *m, sd_bus_message *message, const char *name, Unit **ret...`
  - `bus_load_unit_by_name` (function, line 518) `static int bus_load_unit_by_name(Manager *m, sd_bus_message *message, const char *name, Unit **re...`
  - `reply_unit_path` (function, line 531) `static int reply_unit_path(Unit *u, sd_bus_message *message, sd_bus_error *reterr_error)`
  - `method_get_unit` (function, line 549) `static int method_get_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_get_unit_by_pid` (function, line 570) `static int method_get_unit_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_get_unit_by_invocation_id` (function, line 600) `static int method_get_unit_by_invocation_id(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_by_control_group` (function, line 645) `static int method_get_unit_by_control_group(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_by_pidfd` (function, line 670) `static int method_get_unit_by_pidfd(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_load_unit` (function, line 726) `static int method_load_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_start_unit_generic` (function, line 747) `static int method_start_unit_generic(sd_bus_message *message, Manager *m, JobType job_type, bool ...`
  - `method_start_unit` (function, line 766) `static int method_start_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_stop_unit` (function, line 770) `static int method_stop_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reload_unit` (function, line 774) `static int method_reload_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_restart_unit` (function, line 778) `static int method_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_try_restart_unit` (function, line 782) `static int method_try_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_reload_or_restart_unit` (function, line 786) `static int method_reload_or_restart_unit(sd_bus_message *message, void *userdata, sd_bus_error *r...`
  - `method_reload_or_try_restart_unit` (function, line 790) `static int method_reload_or_try_restart_unit(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_generic_unit_operation` (function, line 799) `static int method_generic_unit_operation(
                sd_bus_message *message,
              ...`
  - `method_enqueue_unit_job` (function, line 843) `static int method_enqueue_unit_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_start_unit_replace` (function, line 848) `static int method_start_unit_replace(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_kill_unit` (function, line 869) `static int method_kill_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_kill_unit_subgroup` (function, line 875) `static int method_kill_unit_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_clean_unit` (function, line 881) `static int method_clean_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_freeze_unit` (function, line 887) `static int method_freeze_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_thaw_unit` (function, line 892) `static int method_thaw_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reset_failed_unit` (function, line 897) `static int method_reset_failed_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_set_unit_properties` (function, line 903) `static int method_set_unit_properties(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_bind_mount_unit` (function, line 908) `static int method_bind_mount_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_mount_image_unit` (function, line 913) `static int method_mount_image_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `method_ref_unit` (function, line 918) `static int method_ref_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_unref_unit` (function, line 923) `static int method_unref_unit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `reply_unit_info` (function, line 929) `static int reply_unit_info(sd_bus_message *reply, Unit *u)`
  - `method_list_units_by_names` (function, line 959) `static int method_list_units_by_names(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `STRV_FOREACH` (function, line 979) `STRV_FOREACH(unit, units)`
  - `method_get_unit_processes` (function, line 1001) `static int method_get_unit_processes(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_attach_processes_to_unit` (function, line 1008) `static int method_attach_processes_to_unit(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `method_remove_subgroup_from_unit` (function, line 1015) `static int method_remove_subgroup_from_unit(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `transient_unit_from_message` (function, line 1021) `static int transient_unit_from_message(
                Manager *m,
                sd_bus_messag...`
  - `transient_aux_units_from_message` (function, line 1082) `static int transient_aux_units_from_message(
                Manager *m,
                sd_bus_m...`
  - `method_start_transient_unit` (function, line 1121) `static int method_start_transient_unit(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `method_get_job` (function, line 1166) `static int method_get_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_cancel_job` (function, line 1196) `static int method_cancel_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_clear_jobs` (function, line 1215) `static int method_clear_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reset_failed` (function, line 1236) `static int method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `list_units_filtered` (function, line 1257) `static int list_units_filtered(sd_bus_message *message, void *userdata, sd_bus_error *reterr_erro...`
  - `HASHMAP_FOREACH_KEY` (function, line 1280) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `method_list_units` (function, line 1299) `static int method_list_units(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_list_units_filtered` (function, line 1303) `static int method_list_units_filtered(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_list_units_by_patterns` (function, line 1314) `static int method_list_units_by_patterns(sd_bus_message *message, void *userdata, sd_bus_error *r...`
  - `method_list_jobs` (function, line 1330) `static int method_list_jobs(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `HASHMAP_FOREACH` (function, line 1352) `HASHMAP_FOREACH(j, m->jobs)`
  - `method_subscribe` (function, line 1382) `static int method_subscribe(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_unsubscribe` (function, line 1415) `static int method_unsubscribe(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `dump_impl` (function, line 1438) `static int dump_impl(
                sd_bus_message *message,
                void *userdata,
  ...`
  - `reply_dump` (function, line 1494) `static int reply_dump(sd_bus_message *message, char *dump)`
  - `method_dump` (function, line 1498) `static int method_dump(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `reply_dump_by_fd` (function, line 1502) `static int reply_dump_by_fd(sd_bus_message *message, char *dump)`
  - `method_dump_by_fd` (function, line 1512) `static int method_dump_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `dump_units_matching_patterns` (function, line 1516) `static int dump_units_matching_patterns(
                sd_bus_message *message,
               ...`
  - `method_dump_units_matching_patterns` (function, line 1531) `static int method_dump_units_matching_patterns(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `method_dump_units_matching_patterns_by_fd` (function, line 1535) `static int method_dump_units_matching_patterns_by_fd(sd_bus_message *message, void *userdata, sd_...`
  - `method_refuse_snapshot` (function, line 1539) `static int method_refuse_snapshot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `log_caller` (function, line 1543) `static void log_caller(sd_bus_message *message, Manager *manager, const char *method)`
  - `method_reload` (function, line 1561) `static int method_reload(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reexecute` (function, line 1604) `static int method_reexecute(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_exit` (function, line 1638) `static int method_exit(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_reboot` (function, line 1660) `static int method_reboot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_soft_reboot` (function, line 1681) `static int method_soft_reboot(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_poweroff` (function, line 1723) `static int method_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_halt` (function, line 1744) `static int method_halt(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_kexec` (function, line 1765) `static int method_kexec(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_switch_root` (function, line 1786) `static int method_switch_root(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_set_environment` (function, line 1880) `static int method_set_environment(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_unset_environment` (function, line 1910) `static int method_unset_environment(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_unset_and_set_environment` (function, line 1942) `static int method_unset_and_set_environment(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_set_exit_code` (function, line 1981) `static int method_set_exit_code(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_lookup_dynamic_user_by_name` (function, line 2001) `static int method_lookup_dynamic_user_by_name(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_lookup_dynamic_user_by_uid` (function, line 2030) `static int method_lookup_dynamic_user_by_uid(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_get_dynamic_users` (function, line 2060) `static int method_get_dynamic_users(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `HASHMAP_FOREACH` (function, line 2082) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `method_enqueue_marked_jobs` (function, line 2104) `static int method_enqueue_marked_jobs(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `HASHMAP_FOREACH_KEY` (function, line 2134) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `list_unit_files_by_patterns` (function, line 2181) `static int list_unit_files_by_patterns(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `HASHMAP_FOREACH` (function, line 2208) `HASHMAP_FOREACH(item, h)`
  - `method_list_unit_files` (function, line 2221) `static int method_list_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_list_unit_files_by_patterns` (function, line 2225) `static int method_list_unit_files_by_patterns(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_get_unit_file_state` (function, line 2241) `static int method_get_unit_file_state(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_get_default_target` (function, line 2266) `static int method_get_default_target(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `send_unit_files_changed` (function, line 2288) `static int send_unit_files_changed(sd_bus *bus, void *userdata)`
  - `manager_unit_files_changed` (function, line 2304) `static void manager_unit_files_changed(Manager *m, const InstallChange *changes, size_t n_changes)`
  - `install_error` (function, line 2321) `static int install_error(
                sd_bus_error *reterr_error,
                int c,
    ...`
  - `FOREACH_ARRAY` (function, line 2336) `FOREACH_ARRAY(i, changes, n_changes)`
  - `reply_install_changes_and_free` (function, line 2355) `static int reply_install_changes_and_free(
                Manager *m,
                sd_bus_mes...`
  - `FOREACH_ARRAY` (function, line 2383) `FOREACH_ARRAY(i, changes, n_changes)`
  - `method_enable_unit_files_generic` (function, line 2412) `static int method_enable_unit_files_generic(
                sd_bus_message *message,
           ...`
  - `method_enable_unit_files_with_flags` (function, line 2464) `static int method_enable_unit_files_with_flags(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `method_enable_unit_files` (function, line 2468) `static int method_enable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_reenable_unit_files` (function, line 2472) `static int method_reenable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_link_unit_files` (function, line 2476) `static int method_link_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `unit_file_preset_without_mode` (function, line 2480) `static int unit_file_preset_without_mode(RuntimeScope scope, UnitFileFlags flags, const char *roo...`
  - `method_preset_unit_files` (function, line 2484) `static int method_preset_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_mask_unit_files` (function, line 2488) `static int method_mask_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_preset_unit_files_with_mode` (function, line 2492) `static int method_preset_unit_files_with_mode(sd_bus_message *message, void *userdata, sd_bus_err...`
  - `method_disable_unit_files_generic` (function, line 2537) `static int method_disable_unit_files_generic(
                sd_bus_message *message,
          ...`
  - `method_disable_unit_files_with_flags` (function, line 2591) `static int method_disable_unit_files_with_flags(sd_bus_message *message, void *userdata, sd_bus_e...`
  - `method_disable_unit_files_with_flags_and_install_info` (function, line 2595) `static int method_disable_unit_files_with_flags_and_install_info(sd_bus_message *message, void *u...`
  - `method_disable_unit_files` (function, line 2599) `static int method_disable_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_unmask_unit_files` (function, line 2603) `static int method_unmask_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_revert_unit_files` (function, line 2607) `static int method_revert_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `method_set_default_target` (function, line 2634) `static int method_set_default_target(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `method_preset_all_unit_files` (function, line 2665) `static int method_preset_all_unit_files(sd_bus_message *message, void *userdata, sd_bus_error *re...`
  - `method_add_dependency_unit_files` (function, line 2708) `static int method_add_dependency_unit_files(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_get_unit_file_links` (function, line 2748) `static int method_get_unit_file_links(sd_bus_message *message, void *userdata, sd_bus_error *rete...`
  - `method_get_job_waiting` (function, line 2790) `static int method_get_job_waiting(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_abandon_scope` (function, line 2809) `static int method_abandon_scope(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `method_set_show_status` (function, line 2832) `static int method_set_show_status(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `method_dump_unit_descriptor_store` (function, line 2866) `static int method_dump_unit_descriptor_store(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_start_aux_scope` (function, line 2870) `static int method_start_aux_scope(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `send_finished` (function, line 3493) `static int send_finished(sd_bus *bus, void *userdata)`
  - `bus_manager_send_finished` (function, line 3515) `void bus_manager_send_finished(
                Manager *m,
                usec_t firmware_usec,...`
  - `send_reloading` (function, line 3544) `static int send_reloading(sd_bus *bus, void *userdata)`
  - `bus_manager_send_reloading` (function, line 3561) `void bus_manager_send_reloading(Manager *m, bool active)`
  - `send_changed_signal` (function, line 3571) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_manager_send_change_signal` (function, line 3580) `void bus_manager_send_change_signal(Manager *m)`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 65) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_version, "s", GIT_VERSION);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 68) `static BUS_DEFINE_PROPERTY_GET2(property_get_system_state, "s", Manager, manager_state, manager_state_to_string);`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 70) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_hashmap_size, "u", Hashmap *, hashmap_size);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 72) `static BUS_DEFINE_PROPERTY_GET(property_get_default_timeout_abort_usec, "t", Manager, manager_default_timeout_abort_usec);`
  - `properly` (function, line 899) `* unit to be loaded properly (since a failed unit might have its unit file disappeared) */ return method_generic_unit_operation(message, userdata, reterr_error, _UNIT_TYPE_INVALID, bus_unit_method_res`
  - `either` (function, line 1003) `* insist on the unit being loaded either (because even improperly loaded units might still have * processes around). */ return method_generic_unit_operation(message, userdata, reterr_error, _UNIT_TYPE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/confidential-virt.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-job.h`, `src/core/dbus-manager.h`, `src/core/dbus-scope.h`, `src/core/dbus-service.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/dynamic-user.h`, `src/core/manager-dump.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/taint.h`, `src/include/musl/sys/prctl.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/watchdog.h`

## src/core/dbus-manager.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_manager_send_finished` (function, line 11) `void bus_manager_send_finished( Manager *m, usec_t firmware_usec, usec_t loader_usec, usec_t kernel_usec, usec_t initrd_usec, usec_t userspace_usec, usec_t total_usec);`
  - `bus_manager_send_reloading` (function, line 20) `void bus_manager_send_reloading(Manager *m, bool active);`
  - `bus_manager_send_change_signal` (function, line 21) `void bus_manager_send_change_signal(Manager *m);`
  - `bus_property_get_oom_policy` (function, line 23) `int bus_property_get_oom_policy( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_property_get_emergency_action` (function, line 32) `int bus_property_get_emergency_action( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_manager_vtable` (variable, line 8) `extern const sd_bus_vtable bus_manager_vtable[];`
  - `bus_manager_log_control_vtable` (variable, line 9) `extern const sd_bus_vtable bus_manager_log_control_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/main.c`, `src/core/manager.c`

## src/core/dbus-mount.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_where` (function, line 14) `static int property_get_where(
                sd_bus *bus,
                const char *path,
   ...`
  - `property_get_what` (function, line 35) `static int property_get_what(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_options` (function, line 57) `static int property_get_options(
                sd_bus *bus,
                const char *path,
 ...`
  - `bus_mount_set_transient_property` (function, line 107) `static int bus_mount_set_transient_property(
                Mount *m,
                const char...`
  - `bus_mount_set_property` (function, line 179) `int bus_mount_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_mount_commit_properties` (function, line 216) `int bus_mount_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 79) `static BUS_DEFINE_PROPERTY_GET(property_get_type, "s", Mount, mount_get_fstype);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 80) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, mount_result, MountResult);`
- Depends on: `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-mount.h`, `src/core/dbus-util.h`, `src/core/mount.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/fstab-util.h`

## src/core/dbus-mount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_mount_set_property` (function, line 10) `int bus_mount_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_mount_commit_properties` (function, line 16) `int bus_mount_commit_properties(Unit *u);`
  - `bus_mount_vtable` (variable, line 8) `extern const sd_bus_vtable bus_mount_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-mount.c`, `src/core/dbus.c`, `src/core/mount.c`

## src/core/dbus-path.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_paths` (function, line 15) `static int property_get_paths(
                sd_bus *bus,
                const char *path,
   ...`
  - `LIST_FOREACH` (function, line 34) `LIST_FOREACH(spec, k, p->specs)`
  - `bus_path_set_transient_property` (function, line 55) `static int bus_path_set_transient_property(
                Path *p,
                const char *...`
  - `bus_path_set_property` (function, line 147) `int bus_path_set_property(
                Unit *u,
                const char *name,
           ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 13) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, path_result, PathResult);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/list.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/core/dbus-path.h`, `src/core/dbus-util.h`, `src/core/path.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-path.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_path_set_property` (function, line 10) `int bus_path_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_path_vtable` (variable, line 8) `extern const sd_bus_vtable bus_path_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-path.c`, `src/core/dbus.c`, `src/core/path.c`

## src/core/dbus-scope.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_scope_method_abandon` (function, line 19) `int bus_scope_method_abandon(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_scope_set_transient_property` (function, line 60) `static int bus_scope_set_transient_property(
                Scope *s,
                const char...`
  - `bus_scope_set_property` (function, line 211) `int bus_scope_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_scope_commit_properties` (function, line 250) `int bus_scope_commit_properties(Unit *u)`
  - `bus_scope_send_request_stop` (function, line 258) `int bus_scope_send_request_stop(Scope *s)`
  - `on_controller_gone` (function, line 284) `static int on_controller_gone(sd_bus_track *track, void *userdata)`
  - `bus_scope_track_controller` (function, line 300) `int bus_scope_track_controller(Scope *s)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 44) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, scope_result, ScopeResult);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 45) `static BUS_DEFINE_SET_TRANSIENT_PARSE(oom_policy, OOMPolicy, oom_policy_from_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-scope.h`, `src/core/dbus-util.h`, `src/core/manager.h`, `src/core/scope.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-util.h`

## src/core/dbus-scope.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_scope_set_property` (function, line 10) `int bus_scope_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_scope_commit_properties` (function, line 16) `int bus_scope_commit_properties(Unit *u);`
  - `bus_scope_send_request_stop` (function, line 18) `int bus_scope_send_request_stop(Scope *s);`
  - `bus_scope_method_abandon` (function, line 20) `int bus_scope_method_abandon(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_scope_track_controller` (function, line 22) `int bus_scope_track_controller(Scope *s);`
  - `bus_scope_vtable` (variable, line 8) `extern const sd_bus_vtable bus_scope_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus.c`, `src/core/scope.c`

## src/core/dbus-service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_open_files` (function, line 48) `static int property_get_open_files(
                sd_bus *bus,
                const char *path...`
  - `LIST_FOREACH` (function, line 67) `LIST_FOREACH(open_files, of, *open_files)`
  - `property_get_extra_file_descriptors` (function, line 76) `static int property_get_extra_file_descriptors(
                sd_bus *bus,
                cons...`
  - `FOREACH_ARRAY` (function, line 95) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `property_get_refresh_on_reload` (function, line 104) `static int property_get_refresh_on_reload(
                sd_bus *bus,
                const cha...`
  - `property_get_exit_status_set` (function, line 127) `static int property_get_exit_status_set(
                sd_bus *bus,
                const char ...`
  - `BITMAP_FOREACH` (function, line 151) `BITMAP_FOREACH(n, &status_set->status)`
  - `BITMAP_FOREACH` (function, line 167) `BITMAP_FOREACH(n, &status_set->signal)`
  - `bus_service_method_mount` (function, line 186) `static int bus_service_method_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `bus_service_method_bind_mount` (function, line 252) `int bus_service_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_service_method_mount_image` (function, line 256) `int bus_service_method_mount_image(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_service_method_dump_file_descriptor_store` (function, line 260) `int bus_service_method_dump_file_descriptor_store(sd_bus_message *message, void *userdata, sd_bus...`
  - `LIST_FOREACH` (function, line 282) `LIST_FOREACH(fd_store, i, s->fd_store)`
  - `property_get_size_as_uint32` (function, line 327) `static int property_get_size_as_uint32(
                sd_bus *bus,
                const char *...`
  - `bus_set_transient_exit_status` (function, line 447) `static int bus_set_transient_exit_status(
                Unit *u,
                const char *na...`
  - `bus_set_transient_exec_context_fd` (function, line 516) `static int bus_set_transient_exec_context_fd(
                Unit *u,
                const char...`
  - `bus_service_set_transient_property` (function, line 565) `static int bus_service_set_transient_property(
                Service *s,
                const ...`
  - `bus_service_set_property` (function, line 912) `int bus_service_set_property(
                Unit *u,
                const char *name,
        ...`
  - `bus_service_commit_properties` (function, line 949) `int bus_service_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 36) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, service_type, ServiceType);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 42) `static BUS_DEFINE_PROPERTY_GET2(property_get_notify_access, "s", Service, service_get_notify_access, notify_access_to_string);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 43) `static BUS_DEFINE_PROPERTY_GET(property_get_restart_usec_next, "t", Service, service_restart_usec_next);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 555) `static BUS_DEFINE_SET_TRANSIENT_PARSE(notify_access, NotifyAccess, notify_access_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (function, line 561) `static BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(bus_name, sd_bus_service_name_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 563) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(reload_signal, "i", int32_t, int, "%" PRIi32, signal_to_string_with_check);`
  - `move_mount` (function, line 854) `* move_mount() it themselves. If they already move_mount()'ed it themselves, this * will fail to clone the fd. */ fd_clone = mount_fd_clone(fd, /* recursive= */ true, /* replacement_fd= */ NULL);`
  - `property_get_size_as_uint32` (macro, line 344) `#define property_get_size_as_uint32`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/locale-util.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-service.h`, `src/core/dbus-util.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/service.h`, `src/core/unit.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/async.h`, `src/shared/bus-get-properties.h`, `src/shared/dissect-image.h`, `src/shared/exit-status.h`, `src/shared/mount-util.h`, `src/shared/open-file.h`

## src/core/dbus-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_service_set_property` (function, line 10) `int bus_service_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_service_method_bind_mount` (function, line 16) `int bus_service_method_bind_mount(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_method_mount_image` (function, line 17) `int bus_service_method_mount_image(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_commit_properties` (function, line 18) `int bus_service_commit_properties(Unit *u);`
  - `bus_service_method_dump_file_descriptor_store` (function, line 19) `int bus_service_method_dump_file_descriptor_store(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_service_vtable` (variable, line 8) `extern const sd_bus_vtable bus_service_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/dbus.c`, `src/core/service.c`

## src/core/dbus-slice.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_currently_active` (function, line 11) `static int property_get_currently_active(
                sd_bus *bus,
                const char...`
  - `bus_slice_set_transient_property` (function, line 41) `static int bus_slice_set_transient_property(
                Slice *s,
                const char...`
  - `bus_slice_set_property` (function, line 65) `int bus_slice_set_property(
                Unit *u,
                const char *name,
          ...`
  - `bus_slice_commit_properties` (function, line 93) `int bus_slice_commit_properties(Unit *u)`
- Depends on: `src/basic/string-util.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-slice.h`, `src/core/dbus-util.h`, `src/core/slice.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-slice.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_slice_set_property` (function, line 10) `int bus_slice_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_slice_commit_properties` (function, line 11) `int bus_slice_commit_properties(Unit *u);`
  - `bus_slice_vtable` (variable, line 8) `extern const sd_bus_vtable bus_slice_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-slice.c`, `src/core/dbus.c`, `src/core/slice.c`

## src/core/dbus-socket.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_listen` (function, line 26) `static int property_get_listen(
                sd_bus *bus,
                const char *path,
  ...`
  - `LIST_FOREACH` (function, line 46) `LIST_FOREACH(port, p, s->ports)`
  - `check_size_t_truncation` (function, line 131) `static bool check_size_t_truncation(uint64_t t)`
  - `socket_protocol_to_string` (function, line 135) `static const char* socket_protocol_to_string(int32_t i)`
  - `bus_socket_set_transient_property` (function, line 156) `static int bus_socket_set_transient_property(
                Socket *s,
                const ch...`
  - `bus_socket_set_property` (function, line 446) `int bus_socket_set_property(
                Unit *u,
                const char *name,
         ...`
  - `bus_socket_commit_properties` (function, line 487) `int bus_socket_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 20) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, socket_result, SocketResult);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 22) `static BUS_DEFINE_PROPERTY_GET(property_get_fdname, "s", Socket, socket_fdname);`
  - `BUS_DEFINE_SET_TRANSIENT` (function, line 145) `static BUS_DEFINE_SET_TRANSIENT(int, "i", int32_t, int, "%" PRIi32);`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (function, line 147) `static BUS_DEFINE_SET_TRANSIENT_IS_VALID(size_t_check_truncation, "t", uint64_t, size_t, "%" PRIu64, check_size_t_truncation);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 148) `static BUS_DEFINE_SET_TRANSIENT_PARSE(bind_ipv6_only, SocketAddressBindIPv6Only, socket_address_bind_ipv6_only_or_bool_from_string);`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (function, line 149) `static BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(fdname, fdname_is_valid);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (function, line 151) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(ip_tos, "i", int32_t, int, "%" PRIi32, ip_tos_to_string_alloc);`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (function, line 152) `static BUS_DEFINE_SET_TRANSIENT_TO_STRING(socket_protocol, "i", int32_t, int, "%" PRIi32, socket_protocol_to_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-kill.h`, `src/core/dbus-socket.h`, `src/core/dbus-util.h`, `src/core/socket.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/ip-protocol-list.h`, `src/shared/socket-netlink.h`

## src/core/dbus-socket.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_socket_set_property` (function, line 10) `int bus_socket_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_socket_commit_properties` (function, line 11) `int bus_socket_commit_properties(Unit *u);`
  - `bus_socket_vtable` (variable, line 8) `extern const sd_bus_vtable bus_socket_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-socket.c`, `src/core/dbus.c`, `src/core/socket.c`

## src/core/dbus-swap.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_swap_set_property` (function, line 32) `int bus_swap_set_property(
                Unit *u,
                const char *name,
           ...`
  - `bus_swap_commit_properties` (function, line 48) `int bus_swap_commit_properties(Unit *u)`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 13) `static BUS_DEFINE_PROPERTY_GET(property_get_priority, "i", Swap, swap_get_priority);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 15) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, swap_result, SwapResult);`
- Depends on: `src/core/dbus-cgroup.h`, `src/core/dbus-execute.h`, `src/core/dbus-swap.h`, `src/core/swap.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`

## src/core/dbus-swap.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_swap_set_property` (function, line 14) `int bus_swap_set_property(Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_swap_commit_properties` (function, line 15) `int bus_swap_commit_properties(Unit *u);`
  - `bus_swap_vtable` (variable, line 12) `extern const sd_bus_vtable bus_swap_vtable[];`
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
  - `bus_target_vtable` (variable, line 6) `extern const sd_bus_vtable bus_target_vtable[];`
- Depends on: `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-target.c`, `src/core/dbus.c`

## src/core/dbus-timer.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_monotonic_timers` (function, line 15) `static int property_get_monotonic_timers(
                sd_bus *bus,
                const char...`
  - `LIST_FOREACH` (function, line 34) `LIST_FOREACH(value, v, t->values)`
  - `property_get_calendar_timers` (function, line 52) `static int property_get_calendar_timers(
                sd_bus *bus,
                const char ...`
  - `LIST_FOREACH` (function, line 71) `LIST_FOREACH(value, v, t->values)`
  - `property_get_next_elapse_monotonic` (function, line 89) `static int property_get_next_elapse_monotonic(
                sd_bus *bus,
                const...`
  - `timer_add_one_monotonic_spec` (function, line 128) `static int timer_add_one_monotonic_spec(
                Timer *t,
                const char *na...`
  - `timer_add_one_calendar_spec` (function, line 159) `static int timer_add_one_calendar_spec(
                Timer *t,
                const char *nam...`
  - `bus_timer_set_transient_property` (function, line 195) `static int bus_timer_set_transient_property(
                Timer *t,
                const char...`
  - `bus_timer_set_property` (function, line 357) `int bus_timer_set_property(
                Unit *u,
                const char *name,
          ...`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 13) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_result, timer_result, TimerResult);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-timer.h`, `src/core/dbus-util.h`, `src/core/timer.h`, `src/core/unit.h`, `src/shared/bus-get-properties.h`, `src/shared/calendarspec.h`

## src/core/dbus-timer.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_timer_set_property` (function, line 10) `int bus_timer_set_property( Unit *u, const char *name, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
  - `bus_timer_vtable` (variable, line 8) `extern const sd_bus_vtable bus_timer_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/dbus-timer.c`, `src/core/dbus.c`, `src/core/timer.c`

## src/core/dbus-unit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_can_clean` (function, line 56) `static int property_get_can_clean(
                sd_bus *bus,
                const char *path,...`
  - `property_get_can_live_mount` (function, line 98) `static int property_get_can_live_mount(
                sd_bus *bus,
                const char *...`
  - `property_get_names` (function, line 115) `static int property_get_names(
                sd_bus *bus,
                const char *path,
   ...`
  - `SET_FOREACH` (function, line 139) `SET_FOREACH(t, u->aliases)`
  - `property_get_following` (function, line 148) `static int property_get_following(
                sd_bus *bus,
                const char *path,...`
  - `property_get_dependencies` (function, line 167) `static int property_get_dependencies(
                sd_bus *bus,
                const char *pa...`
  - `HASHMAP_FOREACH_KEY` (function, line 195) `HASHMAP_FOREACH_KEY(v, other, deps)`
  - `property_get_mounts_for` (function, line 204) `static int property_get_mounts_for(
                sd_bus *bus,
                const char *path...`
  - `HASHMAP_FOREACH_KEY` (function, line 225) `HASHMAP_FOREACH_KEY(v, p, *h)`
  - `property_get_unit_file_preset` (function, line 234) `static int property_get_unit_file_preset(
                sd_bus *bus,
                const char...`
  - `property_get_job` (function, line 254) `static int property_get_job(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_conditions` (function, line 279) `static int property_get_conditions(
                sd_bus *bus,
                const char *path...`
  - `LIST_FOREACH` (function, line 301) `LIST_FOREACH(conditions, c, *list)`
  - `property_get_load_error` (function, line 320) `static int property_get_load_error(
                sd_bus *bus,
                const char *path...`
  - `property_get_markers` (function, line 343) `static int property_get_markers(
                sd_bus *bus,
                const char *path,
 ...`
  - `BIT_FOREACH` (function, line 362) `BIT_FOREACH(m, *markers)`
  - `bus_unit_method_start_generic` (function, line 379) `int bus_unit_method_start_generic(
                sd_bus_message *message,
                Unit ...`
  - `bus_unit_method_start` (function, line 442) `static int bus_unit_method_start(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `bus_unit_method_stop` (function, line 446) `static int bus_unit_method_stop(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_reload` (function, line 450) `static int bus_unit_method_reload(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_unit_method_restart` (function, line 454) `static int bus_unit_method_restart(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_unit_method_try_restart` (function, line 458) `static int bus_unit_method_try_restart(sd_bus_message *message, void *userdata, sd_bus_error *ret...`
  - `bus_unit_method_reload_or_restart` (function, line 462) `static int bus_unit_method_reload_or_restart(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `bus_unit_method_reload_or_try_restart` (function, line 466) `static int bus_unit_method_reload_or_try_restart(sd_bus_message *message, void *userdata, sd_bus_...`
  - `bus_unit_method_enqueue_job` (function, line 470) `int bus_unit_method_enqueue_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_kill` (function, line 523) `int bus_unit_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_kill_subgroup` (function, line 583) `int bus_unit_method_kill_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_unit_method_reset_failed` (function, line 636) `int bus_unit_method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `bus_unit_method_set_properties` (function, line 662) `int bus_unit_method_set_properties(sd_bus_message *message, void *userdata, sd_bus_error *reterr_...`
  - `bus_unit_method_ref` (function, line 694) `int bus_unit_method_ref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_unref` (function, line 722) `int bus_unit_method_unref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_clean` (function, line 737) `int bus_unit_method_clean(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_freezer_generic` (function, line 797) `static int bus_unit_method_freezer_generic(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_unit_method_thaw` (function, line 853) `int bus_unit_method_thaw(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `bus_unit_method_freeze` (function, line 857) `int bus_unit_method_freeze(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `property_get_refs` (function, line 861) `static int property_get_refs(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_slice` (function, line 1101) `static int property_get_slice(
                sd_bus *bus,
                const char *path,
   ...`
  - `property_get_available_memory` (function, line 1118) `static int property_get_available_memory(
                sd_bus *bus,
                const char...`
  - `property_get_memory_accounting` (function, line 1141) `static int property_get_memory_accounting(
                sd_bus *bus,
                const cha...`
  - `property_get_current_tasks` (function, line 1162) `static int property_get_current_tasks(
                sd_bus *bus,
                const char *p...`
  - `property_get_cpu_usage` (function, line 1185) `static int property_get_cpu_usage(
                sd_bus *bus,
                const char *path,...`
  - `property_get_cpuset_cpus` (function, line 1208) `static int property_get_cpuset_cpus(
                sd_bus *bus,
                const char *pat...`
  - `property_get_cpuset_mems` (function, line 1230) `static int property_get_cpuset_mems(
                sd_bus *bus,
                const char *pat...`
  - `property_get_cgroup` (function, line 1252) `static int property_get_cgroup(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_cgroup_id` (function, line 1281) `static int property_get_cgroup_id(
                sd_bus *bus,
                const char *path,...`
  - `property_get_oom_kills` (function, line 1299) `static int property_get_oom_kills(
                sd_bus *bus,
                const char *path,...`
  - `property_get_managed_oom_kills` (function, line 1317) `static int property_get_managed_oom_kills(
                sd_bus *bus,
                const cha...`
  - `append_process` (function, line 1335) `static int append_process(sd_bus_message *reply, const char *p, PidRef *pid, Set *pids)`
  - `append_cgroup` (function, line 1371) `static int append_cgroup(sd_bus_message *reply, const char *p, Set *pids)`
  - `bus_unit_method_get_processes` (function, line 1442) `int bus_unit_method_get_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `property_get_ip_counter` (function, line 1495) `static int property_get_ip_counter(
                sd_bus *bus,
                const char *path...`
  - `property_get_io_counter` (function, line 1517) `static int property_get_io_counter(
                sd_bus *bus,
                const char *path...`
  - `property_get_effective_limit` (function, line 1539) `static int property_get_effective_limit(
                sd_bus *bus,
                const char ...`
  - `bus_unit_method_attach_processes` (function, line 1561) `int bus_unit_method_attach_processes(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `bus_unit_method_remove_subgroup` (function, line 1681) `int bus_unit_method_remove_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr...`
  - `send_new_signal` (function, line 1784) `static int send_new_signal(sd_bus *bus, void *userdata)`
  - `send_changed_signal` (function, line 1812) `static int send_changed_signal(sd_bus *bus, void *userdata)`
  - `bus_unit_send_change_signal` (function, line 1840) `void bus_unit_send_change_signal(Unit *u)`
  - `bus_unit_send_pending_change_signal` (function, line 1862) `void bus_unit_send_pending_change_signal(Unit *u, bool including_new)`
  - `bus_unit_send_pending_freezer_message` (function, line 1883) `int bus_unit_send_pending_freezer_message(Unit *u, bool canceled)`
  - `send_removed_signal` (function, line 1912) `static int send_removed_signal(sd_bus *bus, void *userdata)`
  - `bus_unit_send_removed_signal` (function, line 1940) `void bus_unit_send_removed_signal(Unit *u)`
  - `bus_unit_queue_job_one` (function, line 1955) `int bus_unit_queue_job_one(
                sd_bus_message *message,
                Unit *u,
   ...`
  - `SET_FOREACH` (function, line 2021) `SET_FOREACH(a, affected)`
  - `bus_unit_queue_job` (function, line 2048) `int bus_unit_queue_job(
                sd_bus_message *message,
                Unit *u,
       ...`
  - `bus_unit_set_live_property` (function, line 2082) `static int bus_unit_set_live_property(
                Unit *u,
                const char *name,...`
  - `bus_set_transient_emergency_action` (function, line 2166) `static int bus_set_transient_emergency_action(
                Unit *u,
                const cha...`
  - `bus_set_transient_exit_status` (function, line 2200) `static int bus_set_transient_exit_status(
                Unit *u,
                const char *na...`
  - `bus_set_transient_conditions` (function, line 2235) `static int bus_set_transient_conditions(
                Unit *u,
                const char *nam...`
  - `bus_unit_set_transient_property` (function, line 2298) `static int bus_unit_set_transient_property(
                Unit *u,
                const char *...`
  - `STRV_FOREACH` (function, line 2472) `STRV_FOREACH(p, l)`
  - `bus_unit_set_properties` (function, line 2583) `int bus_unit_set_properties(
                Unit *u,
                sd_bus_message *message,
  ...`
  - `bus_unit_validate_load_state` (function, line 2681) `int bus_unit_validate_load_state(Unit *u, sd_bus_error *reterr_error)`
  - `bus_unit_track_handler` (function, line 2711) `static int bus_unit_track_handler(sd_bus_track *t, void *userdata)`
  - `bus_unit_allocate_bus_track` (function, line 2724) `static int bus_unit_allocate_bus_track(Unit *u)`
  - `bus_unit_track_add_name` (function, line 2745) `int bus_unit_track_add_name(Unit *u, const char *name)`
  - `bus_unit_track_add_sender` (function, line 2757) `int bus_unit_track_add_sender(Unit *u, sd_bus_message *m)`
  - `bus_unit_track_remove_sender` (function, line 2769) `int bus_unit_track_remove_sender(Unit *u, sd_bus_message *m)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 40) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_collect_mode, collect_mode, CollectMode);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 44) `static BUS_DEFINE_PROPERTY_GET(property_get_description, "s", Unit, unit_description);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 45) `static BUS_DEFINE_PROPERTY_GET2(property_get_active_state, "s", Unit, unit_active_state, unit_active_state_to_string);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 54) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_empty_strv, "as", 0);`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (function, line 2232) `static BUS_DEFINE_SET_TRANSIENT_PARSE(collect_mode, CollectMode, collect_mode_from_string);`
  - `manager_load_unit` (function, line 2446) `* instead of manager_load_unit() on purpose, here. */ r = manager_load_unit_prepare(u->manager, s, NULL, reterr_error, &slice);`
  - `interface` (function, line 2501) `* same interface (well, strictly speaking AddRef isn't exposed as full property, we just read it for * transient units, but still). And "References" and "ReferencedBy" is already used as unit referenc`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/cgroup-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/core/dbus-job.h`, `src/core/dbus-manager.h`, `src/core/dbus-unit.h`, `src/core/dbus-util.h`, `src/core/dbus.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/transaction.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-util.h`, `src/shared/condition.h`, `src/shared/install.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`

## src/core/dbus-unit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusUnitQueueFlags` (enum, line 33)
  - `bus_unit_send_change_signal` (function, line 11) `void bus_unit_send_change_signal(Unit *u);`
  - `bus_unit_send_pending_change_signal` (function, line 12) `void bus_unit_send_pending_change_signal(Unit *u, bool including_new);`
  - `bus_unit_send_pending_freezer_message` (function, line 13) `int bus_unit_send_pending_freezer_message(Unit *u, bool canceled);`
  - `bus_unit_send_removed_signal` (function, line 14) `void bus_unit_send_removed_signal(Unit *u);`
  - `bus_unit_method_start_generic` (function, line 16) `int bus_unit_method_start_generic(sd_bus_message *message, Unit *u, JobType job_type, bool reload_if_possible, sd_bus_error *reterr_error);`
  - `bus_unit_method_enqueue_job` (function, line 17) `int bus_unit_method_enqueue_job(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_kill` (function, line 18) `int bus_unit_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_kill_subgroup` (function, line 19) `int bus_unit_method_kill_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_reset_failed` (function, line 20) `int bus_unit_method_reset_failed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_set_properties` (function, line 22) `int bus_unit_set_properties(Unit *u, sd_bus_message *message, UnitWriteFlags flags, bool commit, sd_bus_error *reterr_error);`
  - `bus_unit_method_set_properties` (function, line 23) `int bus_unit_method_set_properties(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_get_processes` (function, line 24) `int bus_unit_method_get_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_attach_processes` (function, line 25) `int bus_unit_method_attach_processes(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_remove_subgroup` (function, line 26) `int bus_unit_method_remove_subgroup(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_ref` (function, line 27) `int bus_unit_method_ref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_unref` (function, line 28) `int bus_unit_method_unref(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_clean` (function, line 29) `int bus_unit_method_clean(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_freeze` (function, line 30) `int bus_unit_method_freeze(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_method_thaw` (function, line 31) `int bus_unit_method_thaw(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error);`
  - `bus_unit_queue_job_one` (function, line 38) `int bus_unit_queue_job_one( sd_bus_message *message, Unit *u, JobType type, JobMode mode, BusUnitQueueFlags flags, sd_bus_message *reply, sd_bus_error *reterr_error);`
  - `bus_unit_queue_job` (function, line 46) `int bus_unit_queue_job( sd_bus_message *message, Unit *u, JobType type, JobMode mode, BusUnitQueueFlags flags, sd_bus_error *reterr_error);`
  - `bus_unit_validate_load_state` (function, line 53) `int bus_unit_validate_load_state(Unit *u, sd_bus_error *reterr_error);`
  - `bus_unit_track_add_name` (function, line 55) `int bus_unit_track_add_name(Unit *u, const char *name);`
  - `bus_unit_track_add_sender` (function, line 56) `int bus_unit_track_add_sender(Unit *u, sd_bus_message *m);`
  - `bus_unit_track_remove_sender` (function, line 57) `int bus_unit_track_remove_sender(Unit *u, sd_bus_message *m);`
  - `bus_unit_vtable` (variable, line 8) `extern const sd_bus_vtable bus_unit_vtable[];`
  - `bus_unit_cgroup_vtable` (variable, line 9) `extern const sd_bus_vtable bus_unit_cgroup_vtable[];`
- Depends on: `src/core/core-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/core/automount.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/target.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit.c`

## src/core/dbus-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_property_get_triggered_unit` (function, line 14) `int bus_property_get_triggered_unit(
                sd_bus *bus,
                const char *pat...`
  - `valid_user_group_name_or_id_relaxed` (function, line 37) `static bool valid_user_group_name_or_id_relaxed(const char *u)`
  - `bus_set_transient_string` (function, line 45) `int bus_set_transient_string(
                Unit *u,
                const char *name,
        ...`
  - `bus_set_transient_bool` (function, line 74) `int bus_set_transient_bool(
                Unit *u,
                const char *name,
          ...`
  - `bus_set_transient_tristate` (function, line 98) `int bus_set_transient_tristate(
                Unit *u,
                const char *name,
      ...`
  - `bus_set_transient_usec_internal` (function, line 122) `static int bus_set_transient_usec_internal(
                Unit *u,
                const char *...`
  - `bus_set_transient_usec` (function, line 153) `int bus_set_transient_usec(Unit *u, const char *name, usec_t *p, sd_bus_message *message, UnitWri...`
  - `bus_set_transient_usec_fix_0` (function, line 157) `int bus_set_transient_usec_fix_0(Unit *u, const char *name, usec_t *p, sd_bus_message *message, U...`
  - `bus_verify_manage_units_async_impl` (function, line 161) `int bus_verify_manage_units_async_impl(
                Manager *manager,
                const c...`
  - `bus_verify_manage_units_async_full` (function, line 203) `int bus_verify_manage_units_async_full(Unit *u, const char *verb, const char *polkit_message, sd_...`
  - `bus_verify_manage_units_async` (function, line 208) `int bus_verify_manage_units_async(Manager *manager, sd_bus_message *call, sd_bus_error *reterr_er...`
  - `bus_verify_manage_unit_files_async` (function, line 212) `int bus_verify_manage_unit_files_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_reload_daemon_async` (function, line 224) `int bus_verify_reload_daemon_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_set_environment_async` (function, line 235) `int bus_verify_set_environment_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr_error)`
  - `bus_verify_bypass_dump_ratelimit_async` (function, line 247) `int bus_verify_bypass_dump_ratelimit_async(Manager *m, sd_bus_message *call, sd_bus_error *reterr...`
  - `bus_read_mount_options` (function, line 261) `int bus_read_mount_options(
                sd_bus_message *message,
                sd_bus_error...`
  - `bus_property_get_activation_details` (function, line 330) `int bus_property_get_activation_details(
                sd_bus *bus,
                const char ...`
  - `STRV_FOREACH_PAIR` (function, line 353) `STRV_FOREACH_PAIR(key, value, pairs)`
- Depends on: `src/basic/escape.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/dbus-util.h`, `src/core/manager.h`, `src/core/unit.h`, `src/shared/bus-polkit.h`, `src/shared/dissect-image.h`, `src/shared/reboot-util.h`

## src/core/dbus-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_property_get_triggered_unit` (function, line 10) `int bus_property_get_triggered_unit( sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `bus_set_transient_mode_t` (function, line 246) `int bus_set_transient_mode_t(Unit *u, const char *name, mode_t *p, sd_bus_message *message, UnitWriteFlags flags, sd_bus_error *reterr_error);`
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
  - `bus_read_mount_options` (function, line 264) `int bus_read_mount_options(sd_bus_message *message, sd_bus_error *reterr_error, MountOptions **ret_options, char **in_out_format_str, const char *separator);`
  - `bus_property_get_activation_details` (function, line 266) `int bus_property_get_activation_details(sd_bus *bus, const char *path, const char *interface, const char *property, sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error);`
  - `BUS_DEFINE_SET_TRANSIENT` (macro, line 19) `#define BUS_DEFINE_SET_TRANSIENT(function, bus_type, type, cast_type, fmt)`
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (macro, line 46) `#define BUS_DEFINE_SET_TRANSIENT_IS_VALID(function, bus_type, type, cast_type, fmt, check)`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (macro, line 77) `#define BUS_DEFINE_SET_TRANSIENT_TO_STRING(function, bus_type, type, cast_type, fmt, to_string)`
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (macro, line 110) `#define BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC(function, bus_type, type, cast_type, fmt, to_string)`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (macro, line 146) `#define BUS_DEFINE_SET_TRANSIENT_PARSE(function, type, parse)`
  - `BUS_DEFINE_SET_TRANSIENT_PARSE_PTR` (macro, line 179) `#define BUS_DEFINE_SET_TRANSIENT_PARSE_PTR(function, type, parse)`
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (macro, line 212) `#define BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK(function, check)`
- Depends on: `src/basic/string-util.h`, `src/core/core-forward.h`, `src/core/unit.h`, `src/systemd/sd-bus.h`
- Imported by: `src/core/dbus-automount.c`, `src/core/dbus-execute.c`, `src/core/dbus-job.c`, `src/core/dbus-kill.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-timer.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`

## src/core/dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_send_pending_reload_message` (function, line 54) `void bus_send_pending_reload_message(Manager *m)`
  - `signal_disconnected` (function, line 74) `static int signal_disconnected(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `signal_activation_request` (function, line 100) `static int signal_activation_request(sd_bus_message *message, void *userdata, sd_bus_error *ret_e...`
  - `mac_selinux_filter` (function, line 164) `static int mac_selinux_filter(sd_bus_message *message, void *userdata, sd_bus_error *reterr_error)`
  - `find_unit` (function, line 225) `static int find_unit(Manager *m, sd_bus *bus, const char *path, Unit **unit, sd_bus_error *reterr...`
  - `bus_unit_find` (function, line 259) `static int bus_unit_find(sd_bus *bus, const char *path, const char *interface, void *userdata, vo...`
  - `bus_unit_interface_find` (function, line 270) `static int bus_unit_interface_find(sd_bus *bus, const char *path, const char *interface, void *us...`
  - `bus_unit_cgroup_find` (function, line 291) `static int bus_unit_cgroup_find(sd_bus *bus, const char *path, const char *interface, void *userd...`
  - `bus_cgroup_context_find` (function, line 315) `static int bus_cgroup_context_find(sd_bus *bus, const char *path, const char *interface, void *us...`
  - `bus_unit_exec_context_find` (function, line 341) `static int bus_unit_exec_context_find(sd_bus *bus, const char *path, const char *interface, void ...`
  - `bus_exec_context_find` (function, line 365) `static int bus_exec_context_find(sd_bus *bus, const char *path, const char *interface, void *user...`
  - `bus_kill_context_find` (function, line 387) `static int bus_kill_context_find(sd_bus *bus, const char *path, const char *interface, void *user...`
  - `bus_unit_enumerate` (function, line 413) `static int bus_unit_enumerate(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bu...`
  - `HASHMAP_FOREACH` (function, line 423) `HASHMAP_FOREACH(u, m->units)`
  - `bus_manager_introspect_implementations` (function, line 572) `int bus_manager_introspect_implementations(FILE *out, const char *pattern)`
  - `bus_setup_api_vtables` (function, line 580) `static int bus_setup_api_vtables(Manager *m, sd_bus *bus)`
  - `bus_setup_disconnected_match` (function, line 599) `static int bus_setup_disconnected_match(Manager *m, sd_bus *bus)`
  - `bus_on_connection` (function, line 619) `static int bus_on_connection(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `bus_track_coldplug` (function, line 748) `static int bus_track_coldplug(sd_bus *bus, sd_bus_track **t, char * const *l)`
  - `bus_setup_api` (function, line 766) `static int bus_setup_api(Manager *m, sd_bus *bus)`
  - `HASHMAP_FOREACH_KEY` (function, line 786) `HASHMAP_FOREACH_KEY(u, name, m->watch_bus)`
  - `bus_init_api` (function, line 819) `int bus_init_api(Manager *m)`
  - `bus_init_system` (function, line 864) `int bus_init_system(Manager *m)`
  - `bus_init_private` (function, line 895) `int bus_init_private(Manager *m)`
  - `destroy_bus` (function, line 959) `static void destroy_bus(Manager *m, sd_bus **bus)`
  - `HASHMAP_FOREACH` (function, line 970) `HASHMAP_FOREACH(u, m->watch_bus)`
  - `HASHMAP_FOREACH` (function, line 997) `HASHMAP_FOREACH(u, m->units)`
  - `bus_done_api` (function, line 1019) `void bus_done_api(Manager *m)`
  - `bus_done_system` (function, line 1023) `void bus_done_system(Manager *m)`
  - `bus_done_private` (function, line 1027) `void bus_done_private(Manager *m)`
  - `bus_done` (function, line 1041) `void bus_done(Manager *m)`
  - `bus_fdset_add_all` (function, line 1053) `int bus_fdset_add_all(Manager *m, FDSet *fds)`
  - `SET_FOREACH` (function, line 1076) `SET_FOREACH(b, m->private_buses)`
  - `bus_foreach_bus` (function, line 1092) `int bus_foreach_bus(
                Manager *m,
                sd_bus_track *subscribed2,
     ...`
  - `SET_FOREACH` (function, line 1105) `SET_FOREACH(b, m->private_buses)`
  - `bus_track_serialize` (function, line 1123) `void bus_track_serialize(sd_bus_track *t, FILE *f, const char *prefix)`
  - `manager_bus_n_queued_write` (function, line 1138) `uint64_t manager_bus_n_queued_write(Manager *m)`
  - `SET_FOREACH` (function, line 1145) `SET_FOREACH(b, m->private_buses)`
  - `vtable_dump_bus_properties` (function, line 1168) `static void vtable_dump_bus_properties(FILE *f, const sd_bus_vtable *table)`
  - `dump_bus_properties` (function, line 1180) `void dump_bus_properties(FILE *f)`
  - `CONNECTIONS_MAX` (macro, line 50) `#define CONNECTIONS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/umask-util.h`, `src/core/dbus-automount.h`, `src/core/dbus-cgroup.h`, `src/core/dbus-device.h`, `src/core/dbus-execute.h`, `src/core/dbus-job.h`, `src/core/dbus-kill.h`, `src/core/dbus-manager.h`, `src/core/dbus-mount.h`, `src/core/dbus-path.h`, `src/core/dbus-scope.h`, `src/core/dbus-service.h`, `src/core/dbus-slice.h`, `src/core/dbus-socket.h`, `src/core/dbus-swap.h`, `src/core/dbus-target.h`, `src/core/dbus-timer.h`, `src/core/dbus-unit.h`, `src/core/dbus.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/fdset.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`

## src/core/dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_send_pending_reload_message` (function, line 6) `void bus_send_pending_reload_message(Manager *m);`
  - `bus_init_private` (function, line 8) `int bus_init_private(Manager *m);`
  - `bus_init_api` (function, line 9) `int bus_init_api(Manager *m);`
  - `bus_init_system` (function, line 10) `int bus_init_system(Manager *m);`
  - `bus_done_private` (function, line 12) `void bus_done_private(Manager *m);`
  - `bus_done_api` (function, line 13) `void bus_done_api(Manager *m);`
  - `bus_done_system` (function, line 14) `void bus_done_system(Manager *m);`
  - `bus_done` (function, line 15) `void bus_done(Manager *m);`
  - `bus_fdset_add_all` (function, line 17) `int bus_fdset_add_all(Manager *m, FDSet *fds);`
  - `bus_track_serialize` (function, line 19) `void bus_track_serialize(sd_bus_track *t, FILE *f, const char *prefix);`
  - `bus_foreach_bus` (function, line 21) `int bus_foreach_bus(Manager *m, sd_bus_track *subscribed2, int (*send_message)(sd_bus *bus, void *userdata), void *userdata);`
  - `manager_bus_n_queued_write` (function, line 23) `uint64_t manager_bus_n_queued_write(Manager *m);`
  - `dump_bus_properties` (function, line 25) `void dump_bus_properties(FILE *f);`
  - `bus_manager_introspect_implementations` (function, line 26) `int bus_manager_introspect_implementations(FILE *out, const char *pattern);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/job.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit-serialize.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`

## src/core/device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_by_path` (function, line 34) `static int device_by_path(Manager *m, const char *path, Unit **ret)`
  - `device_unset_sysfs` (function, line 55) `static void device_unset_sysfs(Device *d)`
  - `device_set_sysfs` (function, line 83) `static int device_set_sysfs(Device *d, const char *sysfs)`
  - `device_init` (function, line 119) `static void device_init(Unit *u)`
  - `device_done` (function, line 136) `static void device_done(Unit *u)`
  - `device_load` (function, line 145) `static int device_load(Unit *u)`
  - `device_set_state` (function, line 163) `static void device_set_state(Device *d, DeviceState state)`
  - `device_found_changed` (function, line 183) `static void device_found_changed(Device *d, DeviceFound previous, DeviceFound now)`
  - `device_update_found_one` (function, line 203) `static void device_update_found_one(Device *d, DeviceFound found, DeviceFound mask)`
  - `device_update_found_by_sysfs` (function, line 226) `static void device_update_found_by_sysfs(Manager *m, const char *sysfs, DeviceFound found, Device...`
  - `device_update_found_by_name` (function, line 240) `static void device_update_found_by_name(Manager *m, const char *path, DeviceFound found, DeviceFo...`
  - `device_coldplug` (function, line 255) `static int device_coldplug(Unit *u)`
  - `device_coldplug` (function, line 291) `*   device_coldplug() and device_catchup() are called. Hence, let's conditionalize the operations...`
  - `device_update_found_one` (function, line 313) `* device_update_found_one() does nothing in most cases. See issue #25106. Note that the
         ...`
  - `device_catchup` (function, line 332) `static void device_catchup(Unit *u)`
  - `device_found_to_string_many` (function, line 362) `static int device_found_to_string_many(DeviceFound flags, char **ret)`
  - `FOREACH_ELEMENT` (function, line 368) `FOREACH_ELEMENT(i, device_found_map)`
  - `device_found_from_string_many` (function, line 381) `static int device_found_from_string_many(const char *name, DeviceFound *ret)`
  - `FOREACH_ELEMENT` (function, line 397) `FOREACH_ELEMENT(i, device_found_map)
                        if (streq(word, i->name))`
  - `device_serialize` (function, line 413) `static int device_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `device_deserialize_item` (function, line 434) `static int device_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `device_dump` (function, line 476) `static void device_dump(Unit *u, FILE *f, const char *prefix)`
  - `device_active_state` (function, line 500) `static UnitActiveState device_active_state(Unit *u)`
  - `device_sub_state_to_string` (function, line 506) `static const char *device_sub_state_to_string(Unit *u)`
  - `device_update_description` (function, line 512) `static int device_update_description(Unit *u, sd_device *dev, const char *path)`
  - `device_add_udev_wants` (function, line 543) `static int device_add_udev_wants(Unit *u, sd_device *dev)`
  - `device_is_bound_by_mounts` (function, line 629) `static bool device_is_bound_by_mounts(Device *d, sd_device *dev)`
  - `device_upgrade_mount_deps` (function, line 644) `static void device_upgrade_mount_deps(Unit *u)`
  - `HASHMAP_FOREACH_KEY` (function, line 653) `HASHMAP_FOREACH_KEY(v, other, unit_get_dependencies(u, UNIT_REQUIRED_BY))`
  - `device_setup_unit` (function, line 663) `static int device_setup_unit(Manager *m, sd_device *dev, const char *path, bool main, Set **units)`
  - `device_is_ready` (function, line 752) `static bool device_is_ready(sd_device *dev)`
  - `device_setup_devlink_unit_one` (function, line 786) `static int device_setup_devlink_unit_one(Manager *m, const char *devlink, Set **ready_units, Set ...`
  - `device_setup_extra_units` (function, line 813) `static int device_setup_extra_units(Manager *m, sd_device *dev, Set **ready_units, Set **not_read...`
  - `FOREACH_DEVICE_DEVLINK` (function, line 831) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `STRV_FOREACH` (function, line 854) `STRV_FOREACH(alias, aliases)`
  - `LIST_FOREACH` (function, line 873) `LIST_FOREACH(same_sysfs, d, l)`
  - `device_setup_units` (function, line 900) `static int device_setup_units(Manager *m, sd_device *dev, Set **ret_ready_units, Set **ret_not_re...`
  - `device_following` (function, line 969) `static Unit *device_following(Unit *u)`
  - `LIST_FOREACH_BACKWARDS` (function, line 980) `LIST_FOREACH_BACKWARDS(same_sysfs, other, d->same_sysfs_prev)`
  - `device_following_set` (function, line 990) `static int device_following_set(Unit *u, Set **ret)`
  - `LIST_FOREACH` (function, line 1006) `LIST_FOREACH(same_sysfs, other, d->same_sysfs_next)`
  - `LIST_FOREACH_BACKWARDS` (function, line 1012) `LIST_FOREACH_BACKWARDS(same_sysfs, other, d->same_sysfs_prev)`
  - `device_shutdown` (function, line 1022) `static void device_shutdown(Manager *m)`
  - `device_enumerate` (function, line 1029) `static void device_enumerate(Manager *m)`
  - `FOREACH_DEVICE` (function, line 1073) `FOREACH_DEVICE(e, dev)`
  - `SET_FOREACH` (function, line 1093) `SET_FOREACH(d, ready_units)`
  - `device_propagate_reload` (function, line 1111) `static void device_propagate_reload(Manager *m, Device *d)`
  - `device_remove_old_on_move` (function, line 1125) `static void device_remove_old_on_move(Manager *m, sd_device *dev)`
  - `device_dispatch_io` (function, line 1144) `static int device_dispatch_io(sd_device_monitor *monitor, sd_device *dev, void *userdata)`
  - `device_found_node` (function, line 1236) `void device_found_node(Manager *m, const char *node, DeviceFound found, DeviceFound mask)`
  - `device_shall_be_bound_by` (function, line 1282) `bool device_shall_be_bound_by(Unit *device, Unit *u)`
  - `devlink` (function, line 696) `* devices have the same devlink (e.g. /dev/disk/by-uuid/xxxx), adding/updating/removing one of the * device causes syspath change. Hence, let's always update sysfs path. */ /* Let's remove all depende`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/dbus-unit.h`, `src/core/device.h`, `src/core/manager.h`, `src/core/swap.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/serialize.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 19)
  - `DeviceFound` (enum, line 11)
  - `meta` (type_alias, line 18) `typedef struct Device { Unit meta;`
  - `device_found_node` (function, line 42) `void device_found_node(Manager *m, const char *node, DeviceFound found, DeviceFound mask);`
  - `device_shall_be_bound_by` (function, line 43) `bool device_shall_be_bound_by(Unit *device, Unit *u);`
  - `device_vtable` (variable, line 40) `extern const UnitVTable device_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-device.c`, `src/core/device.c`, `src/core/mount.c`, `src/core/swap.c`

## src/core/dynamic-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dynamic_user_free` (function, line 35) `DynamicUser* dynamic_user_free(DynamicUser *d)`
  - `dynamic_user_add` (function, line 46) `static int dynamic_user_add(Manager *m, const char *name, int storage_socket[static 2], DynamicUs...`
  - `dynamic_user_acquire` (function, line 85) `static int dynamic_user_acquire(Manager *m, const char *name, DynamicUser** ret)`
  - `pick_uid` (function, line 149) `static int pick_uid(char **suggested_paths, const char *name, uid_t *ret_uid)`
  - `IOVEC_MAKE_STRING` (function, line 270) `IOVEC_MAKE_STRING(name),
                                    IOVEC_MAKE((char[1])`
  - `dynamic_user_pop` (function, line 289) `static int dynamic_user_pop(DynamicUser *d, uid_t *ret_uid, int *ret_lock_fd)`
  - `dynamic_user_push` (function, line 314) `static int dynamic_user_push(DynamicUser *d, uid_t uid, int lock_fd)`
  - `unlink_uid_lock` (function, line 323) `static void unlink_uid_lock(int lock_fd, uid_t uid)`
  - `dynamic_user_realize` (function, line 333) `static int dynamic_user_realize(
                DynamicUser *d,
                char **suggested...`
  - `dynamic_user_current` (function, line 466) `int dynamic_user_current(DynamicUser *d, uid_t *ret)`
  - `dynamic_user_unref` (function, line 496) `static DynamicUser* dynamic_user_unref(DynamicUser *d)`
  - `dynamic_user_close` (function, line 510) `static int dynamic_user_close(DynamicUser *d)`
  - `dynamic_user_destroy` (function, line 537) `static DynamicUser* dynamic_user_destroy(DynamicUser *d)`
  - `dynamic_user_serialize_one` (function, line 555) `int dynamic_user_serialize_one(DynamicUser *d, const char *key, FILE *f, FDSet *fds)`
  - `dynamic_user_serialize` (function, line 581) `int dynamic_user_serialize(Manager *m, FILE *f, FDSet *fds)`
  - `dynamic_user_deserialize_one` (function, line 594) `void dynamic_user_deserialize_one(Manager *m, const char *value, FDSet *fds, DynamicUser **ret)`
  - `dynamic_user_vacuum` (function, line 631) `void dynamic_user_vacuum(Manager *m, bool close_user)`
  - `HASHMAP_FOREACH` (function, line 640) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `dynamic_user_lookup_uid` (function, line 653) `int dynamic_user_lookup_uid(Manager *m, uid_t uid, char **ret)`
  - `dynamic_user_lookup_name` (function, line 685) `int dynamic_user_lookup_name(Manager *m, const char *name, uid_t *ret)`
  - `dynamic_creds_make` (function, line 714) `int dynamic_creds_make(Manager *m, const char *user, const char *group, DynamicCreds **ret)`
  - `dynamic_creds_realize` (function, line 752) `int dynamic_creds_realize(DynamicCreds *creds, char **suggested_paths, uid_t *uid, gid_t *gid)`
  - `dynamic_creds_unref` (function, line 780) `DynamicCreds* dynamic_creds_unref(DynamicCreds *creds)`
  - `dynamic_creds_destroy` (function, line 790) `DynamicCreds* dynamic_creds_destroy(DynamicCreds *creds)`
  - `dynamic_creds_done` (function, line 800) `void dynamic_creds_done(DynamicCreds *creds)`
  - `dynamic_creds_close` (function, line 809) `void dynamic_creds_close(DynamicCreds *creds)`
  - `lock` (function, line 113) `* the UID lock on disk is protected via a BSD file lock (i.e. an fd-bound lock), so that the lock is kept in * place as long as there's a reference to the fd open. The lock on the storage socket pair `
  - `UID_CLAMP_INTO_RANGE` (macro, line 31) `#define UID_CLAMP_INTO_RANGE(rnd)`
- Depends on: `src/basic/errno-list.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/iovec-util.h`, `src/basic/lock-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/core/dynamic-user.h`, `src/core/manager.h`, `src/shared/clean-ipc.h`, `src/shared/fdset.h`, `src/shared/serialize.h`

## src/core/dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DynamicUser` (struct, line 9)
  - `DynamicCreds` (struct, line 20)
  - `dynamic_user_serialize` (function, line 26) `int dynamic_user_serialize(Manager *m, FILE *f, FDSet *fds);`
  - `dynamic_user_serialize_one` (function, line 27) `int dynamic_user_serialize_one(DynamicUser *d, const char *key, FILE *f, FDSet *fds);`
  - `dynamic_user_deserialize_one` (function, line 28) `void dynamic_user_deserialize_one(Manager *m, const char *value, FDSet *fds, DynamicUser **ret);`
  - `dynamic_user_free` (function, line 29) `DynamicUser* dynamic_user_free(DynamicUser *d);`
  - `dynamic_user_vacuum` (function, line 30) `void dynamic_user_vacuum(Manager *m, bool close_user);`
  - `dynamic_user_current` (function, line 32) `int dynamic_user_current(DynamicUser *d, uid_t *ret);`
  - `dynamic_user_lookup_uid` (function, line 33) `int dynamic_user_lookup_uid(Manager *m, uid_t uid, char **ret);`
  - `dynamic_user_lookup_name` (function, line 34) `int dynamic_user_lookup_name(Manager *m, const char *name, uid_t *ret);`
  - `dynamic_creds_make` (function, line 36) `int dynamic_creds_make(Manager *m, const char *user, const char *group, DynamicCreds **ret);`
  - `dynamic_creds_realize` (function, line 37) `int dynamic_creds_realize(DynamicCreds *creds, char **suggested_paths, uid_t *uid, gid_t *gid);`
  - `dynamic_creds_unref` (function, line 39) `DynamicCreds *dynamic_creds_unref(DynamicCreds *creds);`
  - `dynamic_creds_destroy` (function, line 40) `DynamicCreds *dynamic_creds_destroy(DynamicCreds *creds);`
  - `dynamic_creds_done` (function, line 41) `void dynamic_creds_done(DynamicCreds *creds);`
  - `dynamic_creds_close` (function, line 42) `void dynamic_creds_close(DynamicCreds *creds);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dynamic-user.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`

## src/core/efi-random.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lock_down_efi_variables` (function, line 12) `void lock_down_efi_variables(void)`
- Depends on: `src/basic/chattr-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/core/efi-random.h`, `src/include/override/fcntl.h`

## src/core/efi-random.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lock_down_efi_variables` (function, line 4) `void lock_down_efi_variables(void);`
- Imported by: `src/core/efi-random.c`, `src/core/main.c`

## src/core/emergency-action.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_and_status` (function, line 33) `static void log_and_status(
                Manager *m,
                EmergencyAction action,
 ...`
  - `emergency_action` (function, line 70) `void emergency_action(
                Manager *m,
                EmergencyAction action,
      ...`
  - `parse_emergency_action` (function, line 236) `int parse_emergency_action(
                const char *value,
                RuntimeScope runti...`
- Depends on: `src/basic/ansi-color.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/virt.h`, `src/core/emergency-action.h`, `src/core/manager.h`, `src/shared/reboot-util.h`

## src/core/emergency-action.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EmergencyAction` (enum, line 6)
  - `EmergencyActionFlags` (enum, line 28)
  - `emergency_action` (function, line 35) `void emergency_action( Manager *m, EmergencyAction action, EmergencyActionFlags flags, const char *reboot_arg, int exit_status, const char *reason);`
  - `parse_emergency_action` (function, line 45) `int parse_emergency_action(const char *value, RuntimeScope runtime_scope, EmergencyAction *ret);`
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
  - `exec_set_credential_free` (function, line 40) `ExecSetCredential* exec_set_credential_free(ExecSetCredential *sc)`
  - `exec_load_credential_free` (function, line 49) `ExecLoadCredential* exec_load_credential_free(ExecLoadCredential *lc)`
  - `exec_import_credential_free` (function, line 58) `ExecImportCredential* exec_import_credential_free(ExecImportCredential *ic)`
  - `exec_import_credential_hash_func` (function, line 67) `static void exec_import_credential_hash_func(const ExecImportCredential *ic, struct siphash *state)`
  - `exec_import_credential_compare_func` (function, line 76) `static int exec_import_credential_compare_func(const ExecImportCredential *a, const ExecImportCre...`
  - `exec_context_put_load_credential` (function, line 106) `int exec_context_put_load_credential(ExecContext *c, const char *id, const char *path, bool encry...`
  - `exec_context_put_set_credential` (function, line 147) `int exec_context_put_set_credential(
                ExecContext *c,
                const char *...`
  - `exec_context_put_import_credential` (function, line 196) `int exec_context_put_import_credential(ExecContext *c, const char *glob, const char *rename)`
  - `exec_params_need_credentials` (function, line 233) `bool exec_params_need_credentials(const ExecParameters *p)`
  - `exec_context_has_credentials` (function, line 239) `bool exec_context_has_credentials(const ExecContext *c)`
  - `mount_point_is_credentials` (function, line 247) `bool mount_point_is_credentials(const char *runtime_prefix, const char *path)`
  - `get_credential_directory` (function, line 260) `static int get_credential_directory(
                const char *runtime_prefix,
                ...`
  - `exec_context_get_credential_directory` (function, line 282) `int exec_context_get_credential_directory(
                const ExecContext *context,
          ...`
  - `exec_context_destroy_credentials` (function, line 301) `int exec_context_destroy_credentials(const ExecContext *c, const char *runtime_prefix, const char...`
  - `credential_search_path` (function, line 355) `static int credential_search_path(
                const SetupCredentialsContext *context,
      ...`
  - `write_credential` (function, line 410) `static int write_credential(
                int dfd,
                const char *id,
           ...`
  - `maybe_decrypt_and_write_credential` (function, line 454) `static int maybe_decrypt_and_write_credential(
                LoadCredentialArguments *args,
   ...`
  - `load_credential_glob` (function, line 539) `static int load_credential_glob(
                LoadCredentialArguments *args,
                c...`
  - `STRV_FOREACH` (function, line 552) `STRV_FOREACH(d, search_path)`
  - `STRV_FOREACH` (function, line 566) `STRV_FOREACH(p, paths)`
  - `load_credential` (function, line 618) `static int load_credential(
                LoadCredentialArguments *args,
                const ...`
  - `load_cred_recurse_dir_cb` (function, line 739) `static int load_cred_recurse_dir_cb(
                RecurseDirEvent event,
                const...`
  - `device_nodes_restricted` (function, line 784) `static bool device_nodes_restricted(
                const ExecContext *c,
                const ...`
  - `acquire_credentials` (function, line 804) `static int acquire_credentials(
                const SetupCredentialsContext *context,
         ...`
  - `HASHMAP_FOREACH` (function, line 825) `HASHMAP_FOREACH(lc, context->exec_context->load_credentials)`
  - `ORDERED_SET_FOREACH` (function, line 864) `ORDERED_SET_FOREACH(ic, context->exec_context->import_credentials)`
  - `HASHMAP_FOREACH` (function, line 901) `HASHMAP_FOREACH(sc, context->exec_context->set_credentials)`
  - `credentials_dir_finalize_permissions` (function, line 919) `static int credentials_dir_finalize_permissions(int dfd, uid_t uid, gid_t gid, bool ownership_ok)`
  - `setup_credentials_plain_dir` (function, line 948) `static int setup_credentials_plain_dir(
                const SetupCredentialsContext *context,
 ...`
  - `setup_credentials_internal` (function, line 1012) `static int setup_credentials_internal(
                const SetupCredentialsContext *context,
  ...`
  - `exec_setup_credentials` (function, line 1109) `int exec_setup_credentials(
                const ExecContext *context,
                const CGr...`
  - `refresh_credentials_in_namespace_child` (function, line 1168) `static int refresh_credentials_in_namespace_child(int cfd, const char *cred_dir)`
  - `unit_refresh_credentials` (function, line 1204) `int unit_refresh_credentials(Unit *u)`
  - `that` (function, line 442) `* support that (e.g. ramfs), then we can use file ownership instead. But that's * only safe if we can then re-mount the whole thing read-only, so that the user * can no longer chmod() the file to gain`
  - `setup_namespace` (function, line 1176) `* * Note that setup_namespace() always installs a mount for cred dir, hence path_is_mount_point() * is the appropriate check here. */ r = path_is_mount_point(cred_dir);`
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
  - `exec_set_credential_free` (function, line 26) `ExecSetCredential* exec_set_credential_free(ExecSetCredential *sc);`
  - `exec_load_credential_free` (function, line 29) `ExecLoadCredential* exec_load_credential_free(ExecLoadCredential *lc);`
  - `exec_import_credential_free` (function, line 32) `ExecImportCredential* exec_import_credential_free(ExecImportCredential *ic);`
  - `exec_context_put_load_credential` (function, line 35) `int exec_context_put_load_credential(ExecContext *c, const char *id, const char *path, bool encrypted);`
  - `exec_context_put_set_credential` (function, line 36) `int exec_context_put_set_credential( ExecContext *c, const char *id, void *data_consume, size_t size, bool encrypted);`
  - `exec_context_put_import_credential` (function, line 42) `int exec_context_put_import_credential(ExecContext *c, const char *glob, const char *rename);`
  - `exec_params_need_credentials` (function, line 44) `bool exec_params_need_credentials(const ExecParameters *p);`
  - `exec_context_has_credentials` (function, line 46) `bool exec_context_has_credentials(const ExecContext *c);`
  - `exec_context_get_credential_directory` (function, line 48) `int exec_context_get_credential_directory( const ExecContext *context, const ExecParameters *params, const char *unit, char **ret);`
  - `exec_context_destroy_credentials` (function, line 54) `int exec_context_destroy_credentials(const ExecContext *c, const char *runtime_prefix, const char *unit);`
  - `exec_setup_credentials` (function, line 56) `int exec_setup_credentials( const ExecContext *context, const CGroupContext *cgroup_context, const ExecParameters *params, uid_t uid, gid_t gid);`
  - `unit_refresh_credentials` (function, line 63) `int unit_refresh_credentials(Unit *u);`
  - `mount_point_is_credentials` (function, line 65) `bool mount_point_is_credentials(const char *runtime_prefix, const char *path);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/load-fragment.c`, `src/core/mount.c`, `src/core/service.c`, `src/core/unit.c`, `src/core/varlink-execute.c`

## src/core/exec-invoke.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `AskPasswordConvData` (struct, line 1098)
  - `flag_fds` (function, line 102) `static int flag_fds(
                const int fds[],
                size_t n_socket_fds,
      ...`
  - `open_null_as` (function, line 135) `static int open_null_as(int flags, int nfd)`
  - `connect_journal_socket` (function, line 147) `static int connect_journal_socket(
                int fd,
                const char *log_namesp...`
  - `exec_output_forward_to_console` (function, line 195) `static bool exec_output_forward_to_console(ExecOutput o)`
  - `exec_output_forward_to_kmsg` (function, line 201) `static bool exec_output_forward_to_kmsg(ExecOutput o)`
  - `connect_logger_as` (function, line 207) `static int connect_logger_as(
                const ExecContext *context,
                const E...`
  - `open_terminal_as` (function, line 258) `static int open_terminal_as(const char *path, int flags, int nfd)`
  - `acquire_path` (function, line 271) `static int acquire_path(const char *path, int flags, mode_t mode)`
  - `fixup_input` (function, line 313) `static int fixup_input(
                const ExecContext *context,
                bool apply_tt...`
  - `setup_input` (function, line 332) `static int setup_input(
                const ExecContext *context,
                const ExecPar...`
  - `can_inherit_stderr_from_stdout` (function, line 440) `static bool can_inherit_stderr_from_stdout(const ExecContext *context)`
  - `maybe_inherit_stdout_from_stdin` (function, line 467) `static int maybe_inherit_stdout_from_stdin(const ExecContext *context, ExecInput i)`
  - `setup_output` (function, line 502) `static int setup_output(
                const ExecContext *context,
                const ExecPa...`
  - `chown_terminal` (function, line 659) `static int chown_terminal(int fd, uid_t uid)`
  - `setup_confirm_stdio` (function, line 676) `static int setup_confirm_stdio(
                const ExecContext *context,
                const...`
  - `write_confirm_error_fd` (function, line 727) `static void write_confirm_error_fd(int err, int fd, const char *unit_id)`
  - `write_confirm_error` (function, line 740) `static void write_confirm_error(int err, const char *vc, const char *unit_id)`
  - `restore_confirm_stdio` (function, line 752) `static int restore_confirm_stdio(int *saved_stdin, int *saved_stdout)`
  - `confirm_spawn_disabled` (function, line 780) `static bool confirm_spawn_disabled(void)`
  - `ask_for_confirmation` (function, line 784) `static int ask_for_confirmation(const ExecContext *context, const ExecParameters *params, const c...`
  - `get_fixed_user` (function, line 880) `static int get_fixed_user(
                const char *user_or_uid,
                bool prefer_n...`
  - `get_fixed_group` (function, line 905) `static int get_fixed_group(
                const char *group_or_gid,
                const char ...`
  - `get_supplementary_groups` (function, line 925) `static int get_supplementary_groups(
                const ExecContext *c,
                const ...`
  - `STRV_FOREACH` (function, line 988) `STRV_FOREACH(i, c->supplementary_groups)`
  - `enforce_groups` (function, line 1014) `static int enforce_groups(gid_t gid, const gid_t *supplementary_gids, int ngids)`
  - `set_securebits` (function, line 1033) `static int set_securebits(unsigned bits, unsigned mask)`
  - `enforce_user` (function, line 1052) `static int enforce_user(
                const ExecContext *context,
                uid_t uid,
 ...`
  - `pam_response_free_array` (function, line 1089) `static void pam_response_free_array(struct pam_response *responses, size_t n_responses)`
  - `ask_password_conv` (function, line 1103) `static int ask_password_conv(
                int num_msg,
                const struct pam_messa...`
  - `pam_close_session_and_delete_credentials` (function, line 1199) `static int pam_close_session_and_delete_credentials(pam_handle_t *pamh, int flags)`
  - `attach_to_subcgroup` (function, line 1216) `static int attach_to_subcgroup(
                const ExecContext *context,
                const...`
  - `exec_context_get_tty_for_pam` (function, line 1257) `static int exec_context_get_tty_for_pam(const ExecContext *context, char **ret)`
  - `setup_pam` (function, line 1321) `static int setup_pam(
                const ExecContext *context,
                const CGroupCon...`
  - `STRV_FOREACH` (function, line 1391) `STRV_FOREACH(nv, *env)`
  - `rename_process_from_path` (function, line 1541) `static void rename_process_from_path(const char *path)`
  - `context_has_address_families` (function, line 1568) `static bool context_has_address_families(const ExecContext *c)`
  - `context_has_syscall_filters` (function, line 1575) `static bool context_has_syscall_filters(const ExecContext *c)`
  - `context_has_syscall_logs` (function, line 1582) `static bool context_has_syscall_logs(const ExecContext *c)`
  - `context_has_seccomp` (function, line 1589) `static bool context_has_seccomp(const ExecContext *c)`
  - `context_has_no_new_privileges` (function, line 1610) `static bool context_has_no_new_privileges(const ExecContext *c)`
  - `seccomp_allows_drop_privileges` (function, line 1624) `static bool seccomp_allows_drop_privileges(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1638) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `skip_seccomp_unavailable` (function, line 1657) `static bool skip_seccomp_unavailable(const char *msg)`
  - `apply_syscall_filter` (function, line 1667) `static int apply_syscall_filter(const ExecContext *c, const ExecParameters *p)`
  - `apply_syscall_log` (function, line 1700) `static int apply_syscall_log(const ExecContext *c, const ExecParameters *p)`
  - `apply_syscall_archs` (function, line 1725) `static int apply_syscall_archs(const ExecContext *c, const ExecParameters *p)`
  - `apply_address_families` (function, line 1738) `static int apply_address_families(const ExecContext *c, const ExecParameters *p)`
  - `apply_memory_deny_write_execute` (function, line 1751) `static int apply_memory_deny_write_execute(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_realtime` (function, line 1777) `static int apply_restrict_realtime(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_suid_sgid` (function, line 1790) `static int apply_restrict_suid_sgid(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_sysctl` (function, line 1803) `static int apply_protect_sysctl(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_kernel_modules` (function, line 1819) `static int apply_protect_kernel_modules(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_kernel_logs` (function, line 1834) `static int apply_protect_kernel_logs(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_clock` (function, line 1847) `static int apply_protect_clock(const ExecContext *c, const ExecParameters *p)`
  - `apply_private_devices` (function, line 1860) `static int apply_private_devices(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_namespaces` (function, line 1875) `static int apply_restrict_namespaces(const ExecContext *c, const ExecParameters *p)`
  - `apply_lock_personality` (function, line 1888) `static int apply_lock_personality(const ExecContext *c, const ExecParameters *p)`
  - `apply_restrict_filesystems` (function, line 1917) `static int apply_restrict_filesystems(const ExecContext *c, const ExecParameters *p)`
  - `apply_protect_hostname` (function, line 1941) `static int apply_protect_hostname(const ExecContext *c, const ExecParameters *p, int *ret_exit_st...`
  - `do_idle_pipe_dance` (function, line 1988) `static void do_idle_pipe_dance(int idle_pipe[static 4])`
  - `build_environment` (function, line 2028) `static int build_environment(
                const ExecContext *c,
                const ExecPar...`
  - `build_pass_environment` (function, line 2265) `static int build_pass_environment(const ExecContext *c, char ***ret)`
  - `STRV_FOREACH` (function, line 2272) `STRV_FOREACH(i, c->pass_environment)`
  - `bpffs_helper` (function, line 2294) `static int bpffs_helper(const ExecContext *c, int socket_fd)`
  - `bpffs_prepare` (function, line 2325) `static int bpffs_prepare(
                const ExecContext *c,
                PidRef *ret_pid,
...`
  - `setup_private_users_child` (function, line 2360) `static int setup_private_users_child(int unshare_ready_fd, const char *uid_map, const char *gid_m...`
  - `setup_private_users` (function, line 2399) `static int setup_private_users(
                sd_varlink *nsresource_link,
                Priv...`
  - `can_mount_proc` (function, line 2601) `static int can_mount_proc(void)`
  - `setup_private_pids` (function, line 2666) `static int setup_private_pids(const ExecContext *c, ExecParameters *p)`
  - `create_many_symlinks` (function, line 2726) `static int create_many_symlinks(const char *root, const char *source, char **symlinks)`
  - `STRV_FOREACH` (function, line 2736) `STRV_FOREACH(dst, symlinks)`
  - `set_exec_storage_quota` (function, line 2755) `static int set_exec_storage_quota(int fd, uint32_t proj_id, const QuotaLimit *ql)`
  - `unset_exec_storage_quota` (function, line 2810) `static int unset_exec_storage_quota(int fd, uint32_t proj_id, bool quota_accounting)`
  - `apply_exec_quotas` (function, line 2841) `static int apply_exec_quotas(
                const char *target_dir,
                const char ...`
  - `setup_exec_directory` (function, line 2966) `static int setup_exec_directory(
                const ExecContext *context,
                cons...`
  - `FOREACH_ARRAY` (function, line 3002) `FOREACH_ARRAY(i, context->directories[type].items, context->directories[type].n_items)`
  - `setup_smack` (function, line 3316) `static int setup_smack(
                const ExecContext *context,
                const ExecPar...`
  - `compile_bind_mounts` (function, line 3346) `static int compile_bind_mounts(
                const ExecContext *context,
                const...`
  - `FOREACH_ARRAY` (function, line 3388) `FOREACH_ARRAY(item, context->bind_mounts, context->n_bind_mounts)`
  - `FOREACH_ARRAY` (function, line 3418) `FOREACH_ARRAY(i, context->directories[t].items, context->directories[t].n_items)`
  - `compile_symlinks` (function, line 3471) `static int compile_symlinks(
                const ExecContext *context,
                const Ex...`
  - `FOREACH_ARRAY` (function, line 3485) `FOREACH_ARRAY(i, context->directories[dt].items, context->directories[dt].n_items)`
  - `STRV_FOREACH` (function, line 3488) `STRV_FOREACH(symlink, i->symlinks)`
  - `insist_on_sandboxing` (function, line 3537) `static bool insist_on_sandboxing(
                const ExecContext *context,
                con...`
  - `setup_ephemeral` (function, line 3577) `static int setup_ephemeral(
                const ExecContext *context,
                ExecRunti...`
  - `verity_settings_prepare` (function, line 3663) `static int verity_settings_prepare(
                VeritySettings *verity,
                const...`
  - `pin_rootfs` (function, line 3711) `static int pin_rootfs(
                const ExecContext *context,
                const ExecPara...`
  - `apply_mount_namespace` (function, line 3852) `static int apply_mount_namespace(
                ExecCommandFlags command_flags,
               ...`
  - `apply_working_directory` (function, line 4099) `static int apply_working_directory(
                const ExecContext *context,
                c...`
  - `apply_root_directory` (function, line 4142) `static int apply_root_directory(
                const ExecContext *context,
                cons...`
  - `setup_keyring` (function, line 4164) `static int setup_keyring(
                const ExecContext *context,
                const ExecP...`
  - `close_remaining_fds` (function, line 4282) `static int close_remaining_fds(
                const ExecParameters *params,
                con...`
  - `send_user_lookup` (function, line 4321) `static int send_user_lookup(
                const char *unit_id,
                int user_lookup...`
  - `acquire_home` (function, line 4349) `static int acquire_home(const ExecContext *c, const char **home, char **ret_buf)`
  - `compile_suggested_paths` (function, line 4375) `static int compile_suggested_paths(const ExecContext *c, const ExecParameters *p, char ***ret)`
  - `exec_context_cpu_affinity_from_numa` (function, line 4418) `static int exec_context_cpu_affinity_from_numa(const ExecContext *c, CPUSet *ret)`
  - `add_shifted_fd` (function, line 4439) `static int add_shifted_fd(int **fds, size_t *n_fds, int *fd)`
  - `connect_unix_harder` (function, line 4467) `static int connect_unix_harder(const OpenFile *of, int ofd)`
  - `FOREACH_ELEMENT` (function, line 4484) `FOREACH_ELEMENT(i, socket_types)`
  - `get_open_file_fd` (function, line 4501) `static int get_open_file_fd(const OpenFile *of)`
  - `collect_open_file_fds` (function, line 4540) `static int collect_open_file_fds(ExecParameters *p)`
  - `LIST_FOREACH` (function, line 4543) `LIST_FOREACH(open_files, of, p->open_files)`
  - `log_command_line` (function, line 4571) `static void log_command_line(
                const ExecContext *context,
                const E...`
  - `exec_needs_cap_sys_admin` (function, line 4594) `static bool exec_needs_cap_sys_admin(const ExecContext *context, const ExecParameters *params)`
  - `exec_context_get_effective_private_users` (function, line 4637) `static PrivateUsers exec_context_get_effective_private_users(
                const ExecContext *...`
  - `exec_namespace_is_delegated` (function, line 4654) `static bool exec_namespace_is_delegated(
                const ExecContext *context,
            ...`
  - `setup_delegated_namespaces` (function, line 4686) `static int setup_delegated_namespaces(
                const ExecContext *context,
              ...`
  - `set_memory_thp` (function, line 4853) `static int set_memory_thp(MemoryTHP thp)`
  - `exec_context_shall_confirm_spawn` (function, line 4880) `static bool exec_context_shall_confirm_spawn(const ExecContext *context)`
  - `exec_context_named_iofds` (function, line 4892) `static int exec_context_named_iofds(
                const ExecContext *c,
                const ...`
  - `exec_shared_runtime_close` (function, line 4945) `static void exec_shared_runtime_close(ExecSharedRuntime *shared)`
  - `exec_runtime_close` (function, line 4954) `static void exec_runtime_close(ExecRuntime *rt)`
  - `exec_params_close` (function, line 4964) `static void exec_params_close(ExecParameters *p)`
  - `exec_fd_mark_hot` (function, line 4973) `static int exec_fd_mark_hot(
                const ExecContext *c,
                ExecParameters...`
  - `send_handoff_timestamp` (function, line 4996) `static int send_handoff_timestamp(
                const ExecContext *c,
                ExecPara...`
  - `prepare_terminal` (function, line 5019) `static void prepare_terminal(
                const ExecContext *context,
                ExecPar...`
  - `setup_term_environment` (function, line 5062) `static int setup_term_environment(const ExecContext *context, char ***env)`
  - `FOREACH_STRING` (function, line 5092) `FOREACH_STRING(i, "COLORTERM=", "NO_COLOR=")`
  - `exec_invoke` (function, line 5149) `int exec_invoke(
                const ExecCommand *command,
                const ExecContext *c...`
  - `execve` (function, line 5347) `* that these env vars do not survive the execve(), which means they really only apply to the PAM ...`
  - `exec` (function, line 1362) `* parent process will exec() the actual daemon. We do things this way to ensure that the main PID of * the daemon is the one we initially fork()ed. */ r = dlopen_libpam();`
  - `yet` (function, line 1431) `* into the subgroup yet (when cgroup namespacing is enabled) and a subgroup is * configured. */ r = attach_to_subcgroup(context, cgroup_context, params, params->cgroup_path);`
  - `IOVEC_MAKE` (function, line 2699) `&IOVEC_MAKE(&pidref.pid, sizeof(pidref.pid)), /* iovlen= */ 1, /* flags= */ 0);`
  - `quotactl_fd` (function, line 2770) `* used for quotactl_fd(SET) and is passed again for fstatvfs(), the total number of blocks is not * reported accurately (instead, the block limit is reported as total blocks). Thus, use the FD * assoc`
  - `process` (function, line 4451) `* the fds we pass to the process (or which are closed only during execve). */ r = fcntl(*fd, F_DUPFD_CLOEXEC, 3 + (int) *n_fds);`
  - `exec_needs_mount_namespace` (function, line 4679) `* * The list should stay in sync with exec_needs_mount_namespace(). */ if (namespace == CLONE_NEWNS) return context->delegate_namespaces & (CLONE_NEWPID|CLONE_NEWCGROUP|CLONE_NEWNET);`
  - `exec_context_apply_tty_size` (function, line 5045) `* in particular matters as concurrent resets and the TTY size ANSI DSR logic done by the * exec_context_apply_tty_size() below might interfere */ lock_fd = lock_dev_console();`
  - `bet` (function, line 5131) `* generally a safe bet (as it supports PageUp/PageDown unlike vt100, and is quite * universally available in terminfo/termcap), except for the fact that real DEC * vt220 gear never actually supported `
  - `setresuid` (function, line 5892) `* excepted from either whole sandboxing or just setresuid() itself. */ needs_setuid = needs_sandboxing && !FLAGS_SET(command->flags, EXEC_COMMAND_NO_SETUID);`
  - `fsconfig` (function, line 5962) `* fsconfig() as privileged user, and finally and fsmount() and move_mount() in * the user namespace. * To do this, we split the code into a bpffs_prepare() and mount_bpffs() functions, * the first run`
  - `namespaces` (function, line 6006) `* Users with CAP_SYS_ADMIN can set up user namespaces last because they will be able to * set up all of the other namespaces (i.e. network, mount, UTS) without a user namespace. */ if (context->user_n`
  - `IDLE_TIMEOUT_USEC` (macro, line 92) `#define IDLE_TIMEOUT_USEC`
  - `IDLE_TIMEOUT2_USEC` (macro, line 93) `#define IDLE_TIMEOUT2_USEC`
  - `SNDBUF_SIZE` (macro, line 95) `#define SNDBUF_SIZE`
  - `PROJ_ID_MIN` (macro, line 98) `#define PROJ_ID_MIN`
  - `PROJ_ID_MAX` (macro, line 99) `#define PROJ_ID_MAX`
  - `PROJ_ID_CLAMP_INTO_QUOTA_RANGE` (macro, line 100) `#define PROJ_ID_CLAMP_INTO_QUOTA_RANGE(id)`
  - `MAX_PROJ_ID_RETRIES` (macro, line 2914) `#define MAX_PROJ_ID_RETRIES`
  - `FD_PAIR_CONDITION` (macro, line 4277) `#define FD_PAIR_CONDITION(cond, pair)`
  - `FD_PAIR` (macro, line 4280) `#define FD_PAIR(pair)`
- Depends on: `src/basic/argv-util.h`, `src/basic/bitfield.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/psi-util.h`, `src/basic/random-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/terminal-util.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/core/bpf-restrict-fs.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-credential.h`, `src/core/exec-invoke.h`, `src/core/execute.h`, `src/core/manager.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`, `src/include/override/sys/ioprio.h`, `src/include/override/sys/keyctl.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/shared/apparmor-util.h`, `src/shared/ask-password-api.h`, `src/shared/barrier.h`, `src/shared/bpf-dlopen.h`, `src/shared/btrfs-util.h`, `src/shared/cgroup-setup.h`, `src/shared/chown-recursive.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/cryptsetup-util.h`, `src/shared/dissect-image.h`, `src/shared/exit-status.h`, `src/shared/hostname-setup.h`, `src/shared/image-policy.h`, `src/shared/libmount-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/mstack.h`, `src/shared/nsflags.h`, `src/shared/nsresource.h`, `src/shared/open-file.h`, `src/shared/osc-context.h`, `src/shared/pam-util.h`, `src/shared/quota-util.h`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/smack-util.h`, `src/shared/utmp-wtmp.h`, `src/shared/vpick.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/core/exec-invoke.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `exec_invoke` (function, line 6) `int exec_invoke( const ExecCommand *command, const ExecContext *context, ExecParameters *params, ExecRuntime *runtime, const CGroupContext *cgroup_context, int *exit_status);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/exec-invoke.c`, `src/core/executor.c`

## src/core/execute-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exec_cgroup_context_serialize` (function, line 35) `static int exec_cgroup_context_serialize(const CGroupContext *c, FILE *f)`
  - `LIST_FOREACH` (function, line 296) `LIST_FOREACH(device_allow, a, c->device_allow)`
  - `LIST_FOREACH` (function, line 304) `LIST_FOREACH(device_weights, iw, c->io_device_weights)`
  - `LIST_FOREACH` (function, line 312) `LIST_FOREACH(device_latencies, l, c->io_device_latencies)`
  - `SET_FOREACH` (function, line 336) `SET_FOREACH(iaai, c->ip_address_allow)`
  - `SET_FOREACH` (function, line 343) `SET_FOREACH(iaai, c->ip_address_deny)`
  - `LIST_FOREACH` (function, line 367) `LIST_FOREACH(programs, p, c->bpf_foreign_programs)`
  - `LIST_FOREACH` (function, line 375) `LIST_FOREACH(socket_bind_items, bi, c->socket_bind_allow)`
  - `LIST_FOREACH` (function, line 381) `LIST_FOREACH(socket_bind_items, bi, c->socket_bind_deny)`
  - `SET_FOREACH` (function, line 387) `SET_FOREACH(iface, c->restrict_network_interfaces)`
  - `exec_cgroup_context_deserialize` (function, line 409) `static int exec_cgroup_context_deserialize(CGroupContext *c, FILE *f)`
  - `LIST_FOREACH` (function, line 662) `LIST_FOREACH(device_weights, b, c->io_device_weights)
                                if (path_eq...`
  - `LIST_FOREACH` (function, line 691) `LIST_FOREACH(device_latencies, b, c->io_device_latencies)
                                if (pat...`
  - `LIST_FOREACH` (function, line 725) `LIST_FOREACH(device_limits, i, c->io_device_limits)
                                if (path_equa...`
  - `exec_runtime_serialize` (function, line 861) `static int exec_runtime_serialize(const ExecRuntime *rt, FILE *f, FDSet *fds)`
  - `exec_runtime_deserialize` (function, line 935) `static int exec_runtime_deserialize(ExecRuntime *rt, FILE *f, FDSet *fds)`
  - `exec_parameters_is_idle_pipe_set` (function, line 1015) `static bool exec_parameters_is_idle_pipe_set(const ExecParameters *p)`
  - `exec_parameters_serialize` (function, line 1025) `static int exec_parameters_serialize(const ExecParameters *p, const ExecContext *c, FILE *f, FDSe...`
  - `LIST_FOREACH` (function, line 1162) `LIST_FOREACH(open_files, file, p->open_files)`
  - `exec_parameters_deserialize` (function, line 1203) `static int exec_parameters_deserialize(ExecParameters *p, FILE *f, FDSet *fds)`
  - `serialize_mount_options` (function, line 1486) `static int serialize_mount_options(const MountOptions *mount_options, char **s)`
  - `deserialize_mount_options` (function, line 1513) `static int deserialize_mount_options(const char *s, MountOptions **ret_mount_options)`
  - `exec_context_serialize` (function, line 1557) `static int exec_context_serialize(const ExecContext *c, FILE *f)`
  - `FOREACH_ARRAY` (function, line 1813) `FOREACH_ARRAY(i, c->directories[dt].items, c->directories[dt].n_items)`
  - `STRV_FOREACH` (function, line 1829) `STRV_FOREACH(d, i->symlinks)`
  - `FOREACH_ARRAY` (function, line 2114) `FOREACH_ARRAY(field, c->log_extra_fields, c->n_log_extra_fields)`
  - `FOREACH_ARRAY` (function, line 2196) `FOREACH_ARRAY(mount, c->bind_mounts, c->n_bind_mounts)`
  - `FOREACH_ARRAY` (function, line 2218) `FOREACH_ARRAY(tmpfs, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `HASHMAP_FOREACH_KEY` (function, line 2287) `HASHMAP_FOREACH_KEY(errno_num, id, c->syscall_filter)`
  - `SET_FOREACH` (function, line 2296) `SET_FOREACH(id, c->syscall_archs)`
  - `HASHMAP_FOREACH_KEY` (function, line 2315) `HASHMAP_FOREACH_KEY(errno_num, id, c->syscall_log)`
  - `SET_FOREACH` (function, line 2342) `SET_FOREACH(fs, c->restrict_filesystems)`
  - `SET_FOREACH` (function, line 2357) `SET_FOREACH(afp, c->address_families)`
  - `FOREACH_ARRAY` (function, line 2385) `FOREACH_ARRAY(mount, c->mount_images, c->n_mount_images)`
  - `FOREACH_ARRAY` (function, line 2412) `FOREACH_ARRAY(mount, c->extension_images, c->n_extension_images)`
  - `HASHMAP_FOREACH` (function, line 2438) `HASHMAP_FOREACH(sc, c->set_credentials)`
  - `HASHMAP_FOREACH` (function, line 2450) `HASHMAP_FOREACH(lc, c->load_credentials)`
  - `ORDERED_SET_FOREACH` (function, line 2457) `ORDERED_SET_FOREACH(ic, c->import_credentials)`
  - `exec_context_deserialize` (function, line 2483) `static int exec_context_deserialize(ExecContext *c, FILE *f)`
  - `exec_command_serialize` (function, line 3641) `static int exec_command_serialize(const ExecCommand *c, FILE *f)`
  - `exec_command_deserialize` (function, line 3664) `static int exec_command_deserialize(ExecCommand *c, FILE *f)`
  - `exec_serialize_invocation` (function, line 3700) `int exec_serialize_invocation(
                FILE *f,
                FDSet *fds,
             ...`
  - `exec_deserialize_invocation` (function, line 3737) `int exec_deserialize_invocation(
                FILE *f,
                FDSet *fds,
           ...`
  - `elements` (function, line 1090) `* to have all elements (unless fuzzing is happening, hence the NULL check). */ r = serialize_item(f, key, strempty(p->prefix ? p->prefix[dt] : NULL));`
- Depends on: `src/basic/af-list.h`, `src/basic/capability-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-credential.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/core/unit.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/nsflags.h`, `src/shared/open-file.h`, `src/shared/parse-helpers.h`, `src/shared/serialize.h`

## src/core/execute-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `exec_serialize_invocation` (function, line 9) `int exec_serialize_invocation(FILE *f, FDSet *fds, const ExecContext *ctx, const ExecCommand *cmd, const ExecParameters *p, const ExecRuntime *rt, const CGroupContext *cg);`
  - `exec_deserialize_invocation` (function, line 17) `int exec_deserialize_invocation(FILE *f, FDSet *fds, ExecContext *ctx, ExecCommand *cmd, ExecParameters *p, ExecRuntime *rt, CGroupContext *cg);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`

## src/core/execute.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InvalidEnvInfo` (struct, line 855)
  - `exec_context_tty_path` (function, line 67) `const char* exec_context_tty_path(const ExecContext *context)`
  - `exec_context_apply_tty_size` (function, line 79) `int exec_context_apply_tty_size(
                const ExecContext *context,
                int ...`
  - `exec_context_tty_reset` (function, line 124) `void exec_context_tty_reset(const ExecContext *context, const ExecParameters *parameters, sd_id12...`
  - `exec_needs_network_namespace` (function, line 195) `bool exec_needs_network_namespace(const ExecContext *context)`
  - `exec_needs_ephemeral` (function, line 201) `static bool exec_needs_ephemeral(const ExecContext *context)`
  - `exec_needs_ipc_namespace` (function, line 205) `bool exec_needs_ipc_namespace(const ExecContext *context)`
  - `needs_cgroup_namespace` (function, line 211) `static bool needs_cgroup_namespace(ProtectControlGroups i)`
  - `exec_get_protect_control_groups` (function, line 215) `ProtectControlGroups exec_get_protect_control_groups(const ExecContext *context)`
  - `exec_needs_cgroup_namespace` (function, line 231) `bool exec_needs_cgroup_namespace(const ExecContext *context)`
  - `exec_needs_cgroup_mount` (function, line 237) `bool exec_needs_cgroup_mount(const ExecContext *context)`
  - `exec_is_cgroup_mount_read_only` (function, line 243) `bool exec_is_cgroup_mount_read_only(const ExecContext *context)`
  - `exec_needs_pid_namespace` (function, line 249) `bool exec_needs_pid_namespace(const ExecContext *context, const ExecParameters *params)`
  - `exec_needs_mount_namespace` (function, line 259) `bool exec_needs_mount_namespace(const ExecContext *context, const ExecParameters *params)`
  - `exec_get_private_notify_socket_path` (function, line 341) `const char* exec_get_private_notify_socket_path(const ExecContext *context, const ExecParameters ...`
  - `exec_log_level_max_with_exec_params` (function, line 363) `int exec_log_level_max_with_exec_params(const ExecContext *context, const ExecParameters *params)`
  - `exec_log_level_max` (function, line 372) `int exec_log_level_max(const ExecContext *context)`
  - `exec_directory_is_private` (function, line 377) `bool exec_directory_is_private(const ExecContext *context, ExecDirectoryType type)`
  - `exec_params_needs_control_subcgroup` (function, line 392) `int exec_params_needs_control_subcgroup(const ExecParameters *params)`
  - `exec_params_get_cgroup_path` (function, line 397) `int exec_params_get_cgroup_path(
                const ExecParameters *params,
                co...`
  - `exec_context_get_cpu_affinity_from_numa` (function, line 438) `bool exec_context_get_cpu_affinity_from_numa(const ExecContext *c)`
  - `log_command_line` (function, line 444) `static void log_command_line(Unit *unit, const char *msg, const char *executable, char **argv)`
  - `exec_spawn` (function, line 462) `int exec_spawn(
                Unit *unit,
                ExecCommand *command,
               ...`
  - `exec_context_init` (function, line 614) `void exec_context_init(ExecContext *c)`
  - `exec_context_done` (function, line 655) `void exec_context_done(ExecContext *c)`
  - `exec_context_destroy_runtime_directory` (function, line 756) `int exec_context_destroy_runtime_directory(const ExecContext *c, const char *runtime_prefix)`
  - `FOREACH_ARRAY` (function, line 762) `FOREACH_ARRAY(i, c->directories[EXEC_DIRECTORY_RUNTIME].items, c->directories[EXEC_DIRECTORY_RUNT...`
  - `STRV_FOREACH` (function, line 776) `STRV_FOREACH(symlink, i->symlinks)`
  - `exec_context_destroy_mount_ns_dir` (function, line 793) `int exec_context_destroy_mount_ns_dir(Unit *u)`
  - `exec_command_done` (function, line 810) `void exec_command_done(ExecCommand *c)`
  - `exec_command_done_array` (function, line 817) `void exec_command_done_array(ExecCommand *c, size_t n)`
  - `exec_command_free` (function, line 822) `ExecCommand* exec_command_free(ExecCommand *c)`
  - `exec_command_free_list` (function, line 830) `ExecCommand* exec_command_free_list(ExecCommand *c)`
  - `exec_command_free_array` (function, line 839) `void exec_command_free_array(ExecCommand **c, size_t n)`
  - `exec_command_reset_status_array` (function, line 844) `void exec_command_reset_status_array(ExecCommand *c, size_t n)`
  - `exec_command_reset_status_list_array` (function, line 849) `void exec_command_reset_status_list_array(ExecCommand **c, size_t n)`
  - `invalid_env` (function, line 860) `static void invalid_env(const char *p, void *userdata)`
  - `exec_context_fdname` (function, line 866) `const char* exec_context_fdname(const ExecContext *c, int fd_index)`
  - `exec_context_load_environment` (function, line 894) `static int exec_context_load_environment(const Unit *unit, const ExecContext *c, char ***ret)`
  - `STRV_FOREACH` (function, line 901) `STRV_FOREACH(i, c->environment_files)`
  - `STRV_FOREACH` (function, line 928) `STRV_FOREACH(path, paths)`
  - `tty_may_match_dev_console` (function, line 965) `static bool tty_may_match_dev_console(const char *tty)`
  - `exec_context_may_touch_tty` (function, line 984) `static bool exec_context_may_touch_tty(const ExecContext *ec)`
  - `exec_context_may_touch_console` (function, line 995) `bool exec_context_may_touch_console(const ExecContext *ec)`
  - `exec_context_shall_ansi_seq_reset` (function, line 1001) `bool exec_context_shall_ansi_seq_reset(const ExecContext *c)`
  - `strv_fprintf` (function, line 1020) `static void strv_fprintf(FILE *f, char **l)`
  - `strv_dump` (function, line 1027) `static void strv_dump(FILE* f, const char *prefix, const char *name, char **strv)`
  - `exec_params_dump` (function, line 1039) `void exec_params_dump(const ExecParameters *p, FILE* f, const char *prefix)`
  - `exec_context_dump` (function, line 1081) `void exec_context_dump(const ExecContext *c, FILE* f, const char *prefix)`
  - `FOREACH_ARRAY` (function, line 1390) `FOREACH_ARRAY(field, c->log_extra_fields, c->n_log_extra_fields)`
  - `HASHMAP_FOREACH_KEY` (function, line 1497) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `FOREACH_ARRAY` (function, line 1577) `FOREACH_ARRAY(mount, c->mount_images, c->n_mount_images)`
  - `FOREACH_ARRAY` (function, line 1591) `FOREACH_ARRAY(mount, c->extension_images, c->n_extension_images)`
  - `exec_context_maintains_privileges` (function, line 1607) `bool exec_context_maintains_privileges(const ExecContext *c)`
  - `exec_context_get_effective_ioprio` (function, line 1622) `int exec_context_get_effective_ioprio(const ExecContext *c)`
  - `exec_context_get_effective_mount_apivfs` (function, line 1637) `bool exec_context_get_effective_mount_apivfs(const ExecContext *c)`
  - `exec_context_get_effective_bind_log_sockets` (function, line 1651) `bool exec_context_get_effective_bind_log_sockets(const ExecContext *c)`
  - `exec_context_free_log_extra_fields` (function, line 1672) `void exec_context_free_log_extra_fields(ExecContext *c)`
  - `exec_context_revert_tty` (function, line 1682) `void exec_context_revert_tty(ExecContext *c, sd_id128_t invocation_id)`
  - `exec_context_get_clean_directories` (function, line 1725) `int exec_context_get_clean_directories(
                ExecContext *c,
                char **pr...`
  - `FOREACH_ARRAY` (function, line 1745) `FOREACH_ARRAY(i, c->directories[t].items, c->directories[t].n_items)`
  - `STRV_FOREACH` (function, line 1767) `STRV_FOREACH(symlink, i->symlinks)`
  - `exec_context_get_clean_mask` (function, line 1783) `int exec_context_get_clean_mask(ExecContext *c, ExecCleanMask *ret)`
  - `exec_context_get_oom_score_adjust` (function, line 1797) `int exec_context_get_oom_score_adjust(const ExecContext *c)`
  - `exec_context_get_coredump_filter` (function, line 1812) `uint64_t exec_context_get_coredump_filter(const ExecContext *c)`
  - `exec_context_get_nice` (function, line 1834) `int exec_context_get_nice(const ExecContext *c)`
  - `exec_context_get_cpu_sched_policy` (function, line 1852) `int exec_context_get_cpu_sched_policy(const ExecContext *c)`
  - `exec_context_get_cpu_sched_priority` (function, line 1867) `int exec_context_get_cpu_sched_priority(const ExecContext *c)`
  - `exec_context_get_timer_slack_nsec` (function, line 1883) `uint64_t exec_context_get_timer_slack_nsec(const ExecContext *c)`
  - `exec_context_get_set_login_environment` (function, line 1898) `bool exec_context_get_set_login_environment(const ExecContext *c)`
  - `exec_context_get_syscall_filter` (function, line 1907) `char** exec_context_get_syscall_filter(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1917) `HASHMAP_FOREACH_KEY(val, id, c->syscall_filter)`
  - `exec_context_get_syscall_archs` (function, line 1952) `char** exec_context_get_syscall_archs(const ExecContext *c)`
  - `SET_FOREACH` (function, line 1959) `SET_FOREACH(id, c->syscall_archs)`
  - `exec_context_get_syscall_log` (function, line 1976) `char** exec_context_get_syscall_log(const ExecContext *c)`
  - `HASHMAP_FOREACH_KEY` (function, line 1986) `HASHMAP_FOREACH_KEY(val, id, c->syscall_log)`
  - `exec_context_get_address_families` (function, line 2003) `char** exec_context_get_address_families(const ExecContext *c)`
  - `SET_FOREACH` (function, line 2009) `SET_FOREACH(af, c->address_families)`
  - `exec_context_get_restrict_filesystems` (function, line 2025) `char** exec_context_get_restrict_filesystems(const ExecContext *c)`
  - `exec_context_restrict_namespaces_set` (function, line 2039) `bool exec_context_restrict_namespaces_set(const ExecContext *c)`
  - `exec_context_restrict_filesystems_set` (function, line 2045) `bool exec_context_restrict_filesystems_set(const ExecContext *c)`
  - `exec_context_with_rootfs` (function, line 2052) `bool exec_context_with_rootfs(const ExecContext *c)`
  - `exec_context_with_rootfs_strict` (function, line 2060) `bool exec_context_with_rootfs_strict(const ExecContext *c)`
  - `exec_context_has_vpicked_extensions` (function, line 2070) `int exec_context_has_vpicked_extensions(const ExecContext *context)`
  - `FOREACH_ARRAY` (function, line 2075) `FOREACH_ARRAY(mi, context->extension_images, context->n_extension_images)`
  - `STRV_FOREACH` (function, line 2080) `STRV_FOREACH(ed, context->extension_directories)`
  - `exec_status_start` (function, line 2089) `void exec_status_start(ExecStatus *s, pid_t pid, const dual_timestamp *ts)`
  - `exec_status_exit` (function, line 2102) `void exec_status_exit(ExecStatus *s, const ExecContext *context, pid_t pid, int code, int status)`
  - `exec_status_handoff` (function, line 2119) `void exec_status_handoff(ExecStatus *s, const struct ucred *ucred, const dual_timestamp *ts)`
  - `exec_status_reset` (function, line 2132) `void exec_status_reset(ExecStatus *s)`
  - `exec_status_dump` (function, line 2138) `void exec_status_dump(const ExecStatus *s, FILE *f, const char *prefix)`
  - `exec_command_dump` (function, line 2192) `void exec_command_dump(ExecCommand *c, FILE *f, const char *prefix)`
  - `exec_command_dump_list` (function, line 2211) `void exec_command_dump_list(ExecCommand *c, FILE *f, const char *prefix)`
  - `exec_command_append_list` (function, line 2220) `void exec_command_append_list(ExecCommand **l, ExecCommand *e)`
  - `exec_command_set` (function, line 2234) `int exec_command_set(ExecCommand *c, const char *path, ...)`
  - `exec_command_append` (function, line 2259) `int exec_command_append(ExecCommand *c, const char *path, ...)`
  - `destroy_tree` (function, line 2281) `static char *destroy_tree(char *path)`
  - `exec_shared_runtime_done` (function, line 2294) `void exec_shared_runtime_done(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_free` (function, line 2308) `static ExecSharedRuntime* exec_shared_runtime_free(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_destroy` (function, line 2319) `ExecSharedRuntime* exec_shared_runtime_destroy(ExecSharedRuntime *rt)`
  - `exec_shared_runtime_allocate` (function, line 2335) `static int exec_shared_runtime_allocate(ExecSharedRuntime **ret, const char *id)`
  - `exec_shared_runtime_add` (function, line 2360) `static int exec_shared_runtime_add(
                Manager *m,
                const char *id,
 ...`
  - `exec_shared_runtime_make` (function, line 2413) `static int exec_shared_runtime_make(
                Manager *m,
                const ExecContex...`
  - `exec_shared_runtime_acquire` (function, line 2470) `int exec_shared_runtime_acquire(Manager *m, const ExecContext *c, const char *id, bool create, Ex...`
  - `exec_shared_runtime_serialize` (function, line 2505) `int exec_shared_runtime_serialize(const Manager *m, FILE *f, FDSet *fds)`
  - `HASHMAP_FOREACH` (function, line 2512) `HASHMAP_FOREACH(rt, m->exec_shared_runtime_by_id)`
  - `exec_shared_runtime_deserialize_compat` (function, line 2587) `int exec_shared_runtime_deserialize_compat(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `exec_shared_runtime_deserialize_one` (function, line 2662) `int exec_shared_runtime_deserialize_one(Manager *m, const char *value, FDSet *fds)`
  - `exec_shared_runtime_vacuum` (function, line 2794) `void exec_shared_runtime_vacuum(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 2801) `HASHMAP_FOREACH(rt, m->exec_shared_runtime_by_id)`
  - `exec_runtime_make` (function, line 2809) `int exec_runtime_make(
                const Unit *unit,
                const ExecContext *conte...`
  - `exec_runtime_free` (function, line 2858) `ExecRuntime* exec_runtime_free(ExecRuntime *rt)`
  - `exec_runtime_destroy` (function, line 2871) `ExecRuntime* exec_runtime_destroy(ExecRuntime *rt)`
  - `exec_runtime_clear` (function, line 2880) `void exec_runtime_clear(ExecRuntime *rt)`
  - `exec_params_shallow_clear` (function, line 2888) `void exec_params_shallow_clear(ExecParameters *p)`
  - `exec_params_deep_clear` (function, line 2909) `void exec_params_deep_clear(ExecParameters *p)`
  - `exec_directory_done` (function, line 2947) `void exec_directory_done(ExecDirectory *d)`
  - `FOREACH_ARRAY` (function, line 2951) `FOREACH_ARRAY(i, d->items, d->n_items)`
  - `exec_directory_find` (function, line 2961) `static ExecDirectoryItem *exec_directory_find(ExecDirectory *d, const char *path)`
  - `exec_directory_add` (function, line 2972) `int exec_directory_add(ExecDirectory *d, const char *path, const char *symlink, ExecDirectoryFlag...`
  - `exec_directory_item_compare_func` (function, line 3014) `static int exec_directory_item_compare_func(const ExecDirectoryItem *a, const ExecDirectoryItem *b)`
  - `exec_directory_sort` (function, line 3021) `void exec_directory_sort(ExecDirectory *d)`
  - `exec_clean_mask_from_string` (function, line 3042) `ExecCleanMask exec_clean_mask_from_string(const char *s)`
  - `cgroup` (function, line 528) `* and to clone directly into the target cgroup (if we booted with cgroupv2). */ r = open_serialization_file("sd-executor-state", &f);`
  - `isatty` (function, line 1714) `* use isatty(), but we'd rather not do that since opening TTYs comes with all kinds of side-effects * and is slow. Or we'd have to hardcode dev_t major information, which we'd rather avoid. Why bother`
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
  - `EXEC_DIRECTORY_TYPE_SHALL_CHOWN` (function, line 151) `static inline bool EXEC_DIRECTORY_TYPE_SHALL_CHOWN(ExecDirectoryType t)`
  - `exec_input_is_terminal` (function, line 488) `static inline bool exec_input_is_terminal(ExecInput i)`
  - `exec_context_has_tty` (function, line 495) `static inline bool exec_context_has_tty(const ExecContext *context)`
  - `exec_input_is_inheritable` (function, line 505) `static inline bool exec_input_is_inheritable(ExecInput i)`
  - `time` (function, line 509) `* duplicated for both input and output at the same time (since they then would cause a feedback * loop). */ return exec_input_is_terminal(i) || IN_SET(i, EXEC_INPUT_SOCKET, EXEC_INPUT_NAMED_FD);`
  - `exec_spawn` (function, line 515) `int exec_spawn( Unit *unit, ExecCommand *command, const ExecContext *context, ExecParameters *exec_params, ExecRuntime *runtime, const CGroupContext *cgroup_context, PidRef *ret);`
  - `exec_command_done` (function, line 524) `void exec_command_done(ExecCommand *c);`
  - `exec_command_done_array` (function, line 525) `void exec_command_done_array(ExecCommand *c, size_t n);`
  - `exec_command_free` (function, line 526) `ExecCommand* exec_command_free(ExecCommand *c);`
  - `exec_command_free_list` (function, line 528) `ExecCommand* exec_command_free_list(ExecCommand *c);`
  - `exec_command_free_array` (function, line 529) `void exec_command_free_array(ExecCommand **c, size_t n);`
  - `exec_command_reset_status_array` (function, line 530) `void exec_command_reset_status_array(ExecCommand *c, size_t n);`
  - `exec_command_reset_status_list_array` (function, line 531) `void exec_command_reset_status_list_array(ExecCommand **c, size_t n);`
  - `exec_command_dump` (function, line 533) `void exec_command_dump(ExecCommand *c, FILE *f, const char *prefix);`
  - `exec_command_dump_list` (function, line 534) `void exec_command_dump_list(ExecCommand *c, FILE *f, const char *prefix);`
  - `exec_command_append_list` (function, line 535) `void exec_command_append_list(ExecCommand **l, ExecCommand *e);`
  - `exec_context_init` (function, line 539) `void exec_context_init(ExecContext *c);`
  - `exec_context_done` (function, line 540) `void exec_context_done(ExecContext *c);`
  - `exec_context_dump` (function, line 541) `void exec_context_dump(const ExecContext *c, FILE* f, const char *prefix);`
  - `exec_context_destroy_runtime_directory` (function, line 543) `int exec_context_destroy_runtime_directory(const ExecContext *c, const char *runtime_prefix);`
  - `exec_context_destroy_mount_ns_dir` (function, line 544) `int exec_context_destroy_mount_ns_dir(Unit *u);`
  - `exec_context_may_touch_console` (function, line 548) `bool exec_context_may_touch_console(const ExecContext *c);`
  - `exec_context_maintains_privileges` (function, line 549) `bool exec_context_maintains_privileges(const ExecContext *c);`
  - `exec_context_shall_ansi_seq_reset` (function, line 550) `bool exec_context_shall_ansi_seq_reset(const ExecContext *c);`
  - `exec_context_get_effective_ioprio` (function, line 552) `int exec_context_get_effective_ioprio(const ExecContext *c);`
  - `exec_context_get_effective_mount_apivfs` (function, line 553) `bool exec_context_get_effective_mount_apivfs(const ExecContext *c);`
  - `exec_context_get_effective_bind_log_sockets` (function, line 554) `bool exec_context_get_effective_bind_log_sockets(const ExecContext *c);`
  - `exec_context_free_log_extra_fields` (function, line 556) `void exec_context_free_log_extra_fields(ExecContext *c);`
  - `exec_context_revert_tty` (function, line 558) `void exec_context_revert_tty(ExecContext *c, sd_id128_t invocation_id);`
  - `exec_context_get_clean_directories` (function, line 560) `int exec_context_get_clean_directories(ExecContext *c, char **prefix, ExecCleanMask mask, char ***ret);`
  - `exec_context_get_clean_mask` (function, line 561) `int exec_context_get_clean_mask(ExecContext *c, ExecCleanMask *ret);`
  - `exec_context_tty_path` (function, line 563) `const char* exec_context_tty_path(const ExecContext *context);`
  - `exec_context_apply_tty_size` (function, line 564) `int exec_context_apply_tty_size(const ExecContext *context, int input_fd, int output_fd, const char *tty_path);`
  - `exec_context_tty_reset` (function, line 565) `void exec_context_tty_reset(const ExecContext *context, const ExecParameters *parameters, sd_id128_t invocation_id);`
  - `exec_context_get_rlimit` (function, line 567) `uint64_t exec_context_get_rlimit(const ExecContext *c, const char *name);`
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
  - `exec_context_has_vpicked_extensions` (function, line 585) `int exec_context_has_vpicked_extensions(const ExecContext *context);`
  - `exec_status_start` (function, line 587) `void exec_status_start(ExecStatus *s, pid_t pid, const dual_timestamp *ts);`
  - `exec_status_exit` (function, line 588) `void exec_status_exit(ExecStatus *s, const ExecContext *context, pid_t pid, int code, int status);`
  - `exec_status_handoff` (function, line 589) `void exec_status_handoff(ExecStatus *s, const struct ucred *ucred, const dual_timestamp *ts);`
  - `exec_status_dump` (function, line 590) `void exec_status_dump(const ExecStatus *s, FILE *f, const char *prefix);`
  - `exec_status_reset` (function, line 591) `void exec_status_reset(ExecStatus *s);`
  - `exec_shared_runtime_acquire` (function, line 593) `int exec_shared_runtime_acquire(Manager *m, const ExecContext *c, const char *id, bool create, ExecSharedRuntime **ret);`
  - `exec_shared_runtime_destroy` (function, line 594) `ExecSharedRuntime *exec_shared_runtime_destroy(ExecSharedRuntime *r);`
  - `exec_shared_runtime_serialize` (function, line 598) `int exec_shared_runtime_serialize(const Manager *m, FILE *f, FDSet *fds);`
  - `exec_shared_runtime_deserialize_compat` (function, line 599) `int exec_shared_runtime_deserialize_compat(Unit *u, const char *key, const char *value, FDSet *fds);`
  - `exec_shared_runtime_deserialize_one` (function, line 600) `int exec_shared_runtime_deserialize_one(Manager *m, const char *value, FDSet *fds);`
  - `exec_shared_runtime_done` (function, line 601) `void exec_shared_runtime_done(ExecSharedRuntime *rt);`
  - `exec_shared_runtime_vacuum` (function, line 602) `void exec_shared_runtime_vacuum(Manager *m);`
  - `exec_runtime_make` (function, line 604) `int exec_runtime_make(const Unit *unit, const ExecContext *context, ExecSharedRuntime *shared, DynamicCreds *creds, ExecRuntime **ret);`
  - `exec_runtime_free` (function, line 605) `ExecRuntime* exec_runtime_free(ExecRuntime *rt);`
  - `exec_runtime_destroy` (function, line 607) `ExecRuntime* exec_runtime_destroy(ExecRuntime *rt);`
  - `exec_runtime_clear` (function, line 608) `void exec_runtime_clear(ExecRuntime *rt);`
  - `exec_params_needs_control_subcgroup` (function, line 610) `int exec_params_needs_control_subcgroup(const ExecParameters *params);`
  - `exec_params_get_cgroup_path` (function, line 611) `int exec_params_get_cgroup_path(const ExecParameters *params, const CGroupContext *c, const char *prefix, char **ret);`
  - `exec_params_shallow_clear` (function, line 612) `void exec_params_shallow_clear(ExecParameters *p);`
  - `exec_params_deep_clear` (function, line 613) `void exec_params_deep_clear(ExecParameters *p);`
  - `exec_params_dump` (function, line 614) `void exec_params_dump(const ExecParameters *p, FILE* f, const char *prefix);`
  - `exec_context_get_cpu_affinity_from_numa` (function, line 616) `bool exec_context_get_cpu_affinity_from_numa(const ExecContext *c);`
  - `exec_directory_done` (function, line 618) `void exec_directory_done(ExecDirectory *d);`
  - `exec_directory_add` (function, line 619) `int exec_directory_add(ExecDirectory *d, const char *path, const char *symlink, ExecDirectoryFlags flags);`
  - `exec_directory_sort` (function, line 620) `void exec_directory_sort(ExecDirectory *d);`
  - `exec_directory_is_private` (function, line 621) `bool exec_directory_is_private(const ExecContext *context, ExecDirectoryType type);`
  - `exec_needs_mount_namespace` (function, line 641) `bool exec_needs_mount_namespace(const ExecContext *context, const ExecParameters *params);`
  - `exec_needs_network_namespace` (function, line 642) `bool exec_needs_network_namespace(const ExecContext *context);`
  - `exec_needs_ipc_namespace` (function, line 643) `bool exec_needs_ipc_namespace(const ExecContext *context);`
  - `exec_needs_pid_namespace` (function, line 644) `bool exec_needs_pid_namespace(const ExecContext *context, const ExecParameters *params);`
  - `exec_needs_cgroup_namespace` (function, line 647) `bool exec_needs_cgroup_namespace(const ExecContext *context);`
  - `exec_needs_cgroup_mount` (function, line 648) `bool exec_needs_cgroup_mount(const ExecContext *context);`
  - `exec_is_cgroup_mount_read_only` (function, line 649) `bool exec_is_cgroup_mount_read_only(const ExecContext *context);`
  - `exec_get_private_notify_socket_path` (function, line 651) `const char* exec_get_private_notify_socket_path(const ExecContext *context, const ExecParameters *params, bool needs_sandboxing);`
  - `exec_log_level_max_with_exec_params` (function, line 653) `int exec_log_level_max_with_exec_params(const ExecContext *context, const ExecParameters *params);`
  - `exec_log_level_max` (function, line 654) `int exec_log_level_max(const ExecContext *context);`
  - `EXEC_STDIN_DATA_MAX` (macro, line 20) `#define EXEC_STDIN_DATA_MAX`
  - `EXEC_PARAMETERS_INIT` (macro, line 474) `#define EXEC_PARAMETERS_INIT(_flags)`
  - `LOG_EXEC_ID_FIELD` (macro, line 660) `#define LOG_EXEC_ID_FIELD(ep)`
  - `LOG_EXEC_INVOCATION_ID_FIELD` (macro, line 662) `#define LOG_EXEC_INVOCATION_ID_FIELD(ep)`
  - `LOG_EXEC_MESSAGE` (macro, line 666) `#define LOG_EXEC_MESSAGE(ep, fmt, ...)`
  - `LOG_EXEC_ID` (macro, line 667) `#define LOG_EXEC_ID(ep)`
  - `LOG_EXEC_INVOCATION_ID` (macro, line 668) `#define LOG_EXEC_INVOCATION_ID(ep)`
  - `_LOG_CONTEXT_PUSH_EXEC` (macro, line 670) `#define _LOG_CONTEXT_PUSH_EXEC(ec, ep, p, c)`
  - `LOG_CONTEXT_PUSH_EXEC` (macro, line 679) `#define LOG_CONTEXT_PUSH_EXEC(ec, ep)`
- Depends on: `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/ratelimit.h`, `src/basic/rlimit-util.h`, `src/basic/time-util.h`, `src/core/core-forward.h`, `src/core/namespace.h`, `src/shared/bus-unit-util.h`, `src/shared/cpu-set-util.h`, `src/shared/exec-util.h`, `src/shared/numa-util.h`, `src/systemd/sd-id128.h`
- Imported by: `src/analyze/test-verify.c`, `src/core/dbus-execute.c`, `src/core/dbus-service.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/load-fragment.c`, `src/core/manager.c`, `src/core/manager.h`, `src/core/mount.h`, `src/core/service.c`, `src/core/socket.h`, `src/core/swap.h`, `src/core/unit.c`, `src/core/unit.h`, `src/core/varlink-execute.c`, `src/core/varlink-unit.c`, `src/test/test-tables.c`

## src/core/executor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 33) `static int help(void)`
  - `parse_argv` (function, line 64) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 179) `static int run(int argc, char *argv[])`
  - `main` (function, line 273) `int main(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/getopt-defs.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/exec-invoke.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/label-util.h`, `src/shared/pretty-print.h`, `src/shared/selinux-util.h`, `src/systemd/sd-messages.h`

## src/core/fuzz-execute-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exec_fuzz_one` (function, line 31) `static void exec_fuzz_one(FILE *f, FDSet *fdset)`
  - `LLVMFuzzerTestOneInput` (function, line 80) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/core/cgroup.h`, `src/core/dynamic-user.h`, `src/core/execute-serialize.h`, `src/core/execute.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/shared/fdset.h`

## src/core/fuzz-manager-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/shared/fdset.h`

## src/core/fuzz-unit-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 14) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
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
  - `lookup_paths_mkdir_generator` (function, line 11) `int lookup_paths_mkdir_generator(LookupPaths *p)`
  - `lookup_paths_trim_generator` (function, line 26) `void lookup_paths_trim_generator(LookupPaths *p)`
  - `lookup_paths_flush_generator` (function, line 39) `void lookup_paths_flush_generator(LookupPaths *p)`
- Depends on: `src/basic/errno-util.h`, `src/core/generator-setup.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/mkdir-label.h`, `src/shared/rm-rf.h`

## src/core/generator-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `lookup_paths_mkdir_generator` (function, line 6) `int lookup_paths_mkdir_generator(LookupPaths *p);`
  - `lookup_paths_trim_generator` (function, line 7) `void lookup_paths_trim_generator(LookupPaths *p);`
  - `lookup_paths_flush_generator` (function, line 8) `void lookup_paths_flush_generator(LookupPaths *p);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/generator-setup.c`, `src/core/manager.c`

## src/core/ima-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ima_setup` (function, line 20) `int ima_setup(void)`
  - `IMA_SECFS_DIR` (macro, line 16) `#define IMA_SECFS_DIR`
  - `IMA_SECFS_POLICY` (macro, line 17) `#define IMA_SECFS_POLICY`
  - `IMA_POLICY_PATH` (macro, line 18) `#define IMA_POLICY_PATH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/core/ima-setup.h`, `src/include/override/fcntl.h`

## src/core/ima-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ima_setup` (function, line 9) `int ima_setup(void);`
- Imported by: `src/core/ima-setup.c`, `src/core/main.c`

## src/core/import-creds.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ImportCredentialsContext` (struct, line 69)
  - `target_dir_fd` (type_alias, line 68) `typedef struct ImportCredentialsContext { int target_dir_fd;`
  - `import_credentials_context_done` (function, line 75) `static void import_credentials_context_done(ImportCredentialsContext *c)`
  - `acquire_credential_directory` (function, line 81) `static int acquire_credential_directory(ImportCredentialsContext *c, const char *path, bool with_...`
  - `open_credential_file_for_write` (function, line 115) `static int open_credential_file_for_write(int target_dir_fd, const char *dir_name, const char *n)`
  - `credential_size_ok` (function, line 133) `static bool credential_size_ok(const ImportCredentialsContext *c, const char *name, uint64_t size)`
  - `finalize_credentials_dir` (function, line 151) `static int finalize_credentials_dir(const char *dir, const char *envvar)`
  - `import_credentials_boot` (function, line 171) `static int import_credentials_boot(void)`
  - `FOREACH_STRING` (function, line 187) `FOREACH_STRING(p,
                       "/.extra/credentials/", /* specific to this boot menu */...`
  - `FOREACH_ARRAY` (function, line 211) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `proc_cmdline_callback` (function, line 287) `static int proc_cmdline_callback(const char *key, const char *value, void *data)`
  - `import_credentials_proc_cmdline` (function, line 363) `static int import_credentials_proc_cmdline(ImportCredentialsContext *c)`
  - `import_credentials_qemu` (function, line 377) `static int import_credentials_qemu(ImportCredentialsContext *c)`
  - `FOREACH_ARRAY` (function, line 407) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `parse_smbios_strings` (function, line 474) `static int parse_smbios_strings(ImportCredentialsContext *c, const char *data, size_t size)`
  - `import_credentials_smbios` (function, line 576) `static int import_credentials_smbios(ImportCredentialsContext *c)`
  - `import_credentials_initrd` (function, line 612) `static int import_credentials_initrd(ImportCredentialsContext *c)`
  - `FOREACH_ARRAY` (function, line 642) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `import_credentials_trusted` (function, line 704) `static int import_credentials_trusted(void)`
  - `merge_credentials_trusted` (function, line 730) `static int merge_credentials_trusted(const char *creds_dir)`
  - `symlink_credential_dir` (function, line 763) `static int symlink_credential_dir(const char *envvar, const char *path, const char *where)`
  - `setenv_notify_socket` (function, line 786) `static int setenv_notify_socket(void)`
  - `report_credentials_per_func` (function, line 803) `static int report_credentials_per_func(const char *title, int (*get_directory_func)(const char **...`
  - `FOREACH_ARRAY` (function, line 822) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `report_credentials` (function, line 840) `static void report_credentials(void)`
  - `import_credentials` (function, line 852) `int import_credentials(void)`
  - `QEMU_FWCFG_PATH` (macro, line 375) `#define QEMU_FWCFG_PATH`
- Depends on: `src/basic/confidential-virt.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/recurse-dir.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/import-creds.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mount.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/smbios11.h`

## src/core/import-creds.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `import_credentials` (function, line 4) `int import_credentials(void);`
- Imported by: `src/core/import-creds.c`, `src/core/main.c`

## src/core/ipe-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ipe_setup` (function, line 21) `int ipe_setup(void)`
  - `STRV_FOREACH` (function, line 44) `STRV_FOREACH(policy, policies)`
  - `IPE_SECFS_DIR` (macro, line 17) `#define IPE_SECFS_DIR`
  - `IPE_SECFS_NEW_POLICY` (macro, line 18) `#define IPE_SECFS_NEW_POLICY`
  - `IPE_SECFS_POLICIES` (macro, line 19) `#define IPE_SECFS_POLICIES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/ipe-setup.h`, `src/shared/copy.h`

## src/core/ipe-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ipe_setup` (function, line 4) `int ipe_setup(void);`
- Imported by: `src/core/ipe-setup.c`, `src/core/main.c`

## src/core/job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `job_new_raw` (function, line 29) `Job* job_new_raw(Unit *unit)`
  - `manager_get_new_job_id` (function, line 49) `static uint32_t manager_get_new_job_id(Manager *m)`
  - `job_new` (function, line 71) `Job* job_new(Unit *unit, JobType type)`
  - `job_unlink` (function, line 88) `void job_unlink(Job *j)`
  - `job_free` (function, line 114) `Job* job_free(Job *j)`
  - `job_set_state` (function, line 132) `static void job_set_state(Job *j, JobState state)`
  - `job_uninstall` (function, line 159) `void job_uninstall(Job *j)`
  - `jobs_may_late_merge` (function, line 186) `static bool jobs_may_late_merge(const Job *j, const Job *uj)`
  - `job_merge_into_installed` (function, line 213) `static void job_merge_into_installed(Job *j, Job *other)`
  - `job_install` (function, line 232) `Job* job_install(Job *j)`
  - `job_install_deserialized` (function, line 291) `int job_install_deserialized(Job *j)`
  - `job_dependency_new` (function, line 331) `JobDependency* job_dependency_new(Job *subject, Job *object, bool matters, bool conflicts)`
  - `job_dependency_free` (function, line 360) `void job_dependency_free(JobDependency *l)`
  - `job_dump` (function, line 371) `void job_dump(Job *j, FILE *f, const char *prefix)`
  - `job_type_lookup_merge` (function, line 418) `JobType job_type_lookup_merge(JobType a, JobType b)`
  - `job_type_is_redundant` (function, line 435) `bool job_type_is_redundant(JobType a, UnitActiveState b)`
  - `job_type_collapse` (function, line 474) `JobType job_type_collapse(JobType t, Unit *u)`
  - `job_type_merge_and_collapse` (function, line 510) `int job_type_merge_and_collapse(JobType *a, JobType b, Unit *u)`
  - `job_is_runnable` (function, line 521) `static bool job_is_runnable(Job *j)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 544) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)
                if (other->job && job_co...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 552) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)
                if (other->job && job_c...`
  - `job_change_type` (function, line 563) `static void job_change_type(Job *j, JobType newtype)`
  - `job_start_message_format` (function, line 574) `static const char* job_start_message_format(Unit *u, JobType t)`
  - `job_emit_start_message` (function, line 586) `static void job_emit_start_message(Unit *u, uint32_t job_id, JobType t)`
  - `job_done_message_format` (function, line 639) `static const char* job_done_message_format(Unit *u, JobType t, JobResult result)`
  - `job_done_mid` (function, line 728) `static const char* job_done_mid(JobType type, JobResult result)`
  - `job_emit_done_message` (function, line 748) `static void job_emit_done_message(Unit *u, uint32_t job_id, JobType t, JobResult result)`
  - `job_perform_on_unit` (function, line 849) `static int job_perform_on_unit(Job **j)`
  - `job_run_and_invalidate` (function, line 906) `int job_run_and_invalidate(Job *j)`
  - `job_fail_dependencies` (function, line 987) `static void job_fail_dependencies(Unit *u, UnitDependencyAtom match_atom)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 992) `UNIT_FOREACH_DEPENDENCY(other, u, match_atom)`
  - `job_finish_and_invalidate` (function, line 1004) `int job_finish_and_invalidate(Job *j, JobResult result, bool recursive, bool already)`
  - `itself` (function, line 1075) `* And JOB_FAILURE is already handled by the unit itself (unit_notify). */
        if (IN_SET(resu...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1092) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_AFTER)
                if (other->job)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1097) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_BEFORE)
                if (other->job)`
  - `job_dispatch_timer` (function, line 1118) `static int job_dispatch_timer(sd_event_source *s, uint64_t monotonic, void *userdata)`
  - `job_start_timer` (function, line 1140) `int job_start_timer(Job *j, bool job_running)`
  - `job_add_to_run_queue` (function, line 1189) `void job_add_to_run_queue(Job *j)`
  - `job_add_to_dbus_queue` (function, line 1207) `void job_add_to_dbus_queue(Job *j)`
  - `job_dbus_path` (function, line 1222) `char* job_dbus_path(Job *j)`
  - `job_serialize` (function, line 1233) `int job_serialize(Job *j, FILE *f)`
  - `job_deserialize` (function, line 1258) `int job_deserialize(Job *j, FILE *f)`
  - `job_coldplug` (function, line 1356) `int job_coldplug(Job *j)`
  - `job_shutdown_magic` (function, line 1402) `void job_shutdown_magic(Job *j)`
  - `job_get_timeout` (function, line 1437) `int job_get_timeout(Job *j, usec_t *ret)`
  - `job_may_gc` (function, line 1465) `bool job_may_gc(Job *j)`
  - `job_add_to_gc_queue` (function, line 1511) `void job_add_to_gc_queue(Job *j)`
  - `job_compare_id` (function, line 1525) `static int job_compare_id(Job * const *a, Job * const *b)`
  - `sort_job_list` (function, line 1529) `static size_t sort_job_list(Job **list, size_t n)`
  - `job_get_before` (function, line 1548) `int job_get_before(Job *j, Job*** ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1563) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1574) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)`
  - `job_get_after` (function, line 1592) `int job_get_after(Job *j, Job*** ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1602) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_BEFORE)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1617) `UNIT_FOREACH_DEPENDENCY(other, j->unit, UNIT_ATOM_AFTER)`
  - `job_type_to_access_method` (function, line 1678) `const char* job_type_to_access_method(JobType t)`
  - `job_set_activation_details` (function, line 1732) `void job_set_activation_details(Job *j, ActivationDetails *info)`
  - `change` (function, line 895) `* only waiting for unit status change (common for device units). The latter ensures that job start * messages for device units are correctly shown. Note that if the job disappears too quickly, e.g. * `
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
  - `job_type_is_mergeable` (function, line 167) `static inline bool job_type_is_mergeable(JobType a, JobType b)`
  - `job_type_is_conflicting` (function, line 171) `static inline bool job_type_is_conflicting(JobType a, JobType b)`
  - `job_type_is_superset` (function, line 175) `static inline bool job_type_is_superset(JobType a, JobType b)`
  - `job_new` (function, line 147) `Job* job_new(Unit *unit, JobType type);`
  - `job_new_raw` (function, line 148) `Job* job_new_raw(Unit *unit);`
  - `job_unlink` (function, line 149) `void job_unlink(Job *job);`
  - `job_free` (function, line 150) `Job* job_free(Job *job);`
  - `job_install` (function, line 153) `Job* job_install(Job *j);`
  - `job_install_deserialized` (function, line 154) `int job_install_deserialized(Job *j);`
  - `job_uninstall` (function, line 155) `void job_uninstall(Job *j);`
  - `job_dump` (function, line 157) `void job_dump(Job *j, FILE *f, const char *prefix);`
  - `job_serialize` (function, line 158) `int job_serialize(Job *j, FILE *f);`
  - `job_deserialize` (function, line 159) `int job_deserialize(Job *j, FILE *f);`
  - `job_coldplug` (function, line 160) `int job_coldplug(Job *j);`
  - `job_dependency_new` (function, line 162) `JobDependency* job_dependency_new(Job *subject, Job *object, bool matters, bool conflicts);`
  - `job_dependency_free` (function, line 163) `void job_dependency_free(JobDependency *l);`
  - `job_type_merge_and_collapse` (function, line 190) `int job_type_merge_and_collapse(JobType *a, JobType b, Unit *u);`
  - `job_add_to_run_queue` (function, line 192) `void job_add_to_run_queue(Job *j);`
  - `job_add_to_dbus_queue` (function, line 193) `void job_add_to_dbus_queue(Job *j);`
  - `job_start_timer` (function, line 195) `int job_start_timer(Job *j, bool job_running);`
  - `job_run_and_invalidate` (function, line 197) `int job_run_and_invalidate(Job *j);`
  - `job_finish_and_invalidate` (function, line 198) `int job_finish_and_invalidate(Job *j, JobResult result, bool recursive, bool already);`
  - `job_dbus_path` (function, line 200) `char* job_dbus_path(Job *j);`
  - `job_shutdown_magic` (function, line 202) `void job_shutdown_magic(Job *j);`
  - `job_get_timeout` (function, line 204) `int job_get_timeout(Job *j, usec_t *ret);`
  - `job_may_gc` (function, line 206) `bool job_may_gc(Job *j);`
  - `job_add_to_gc_queue` (function, line 207) `void job_add_to_gc_queue(Job *j);`
  - `job_get_before` (function, line 209) `int job_get_before(Job *j, Job*** ret);`
  - `job_get_after` (function, line 210) `int job_get_after(Job *j, Job*** ret);`
  - `job_type_to_access_method` (function, line 218) `const char* job_type_to_access_method(JobType t);`
  - `job_compare` (function, line 220) `int job_compare(Job *a, Job *b, UnitDependencyAtom assume_dep);`
  - `job_set_activation_details` (function, line 222) `void job_set_activation_details(Job *j, ActivationDetails *info);`
- Depends on: `src/basic/list.h`, `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/job.c`, `src/core/unit.h`, `src/test/test-tables.c`

## src/core/kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `kill_context_init` (function, line 10) `void kill_context_init(KillContext *c)`
  - `kill_context_dump` (function, line 21) `void kill_context_dump(KillContext *c, FILE *f, const char *prefix)`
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
  - `restart_kill_signal` (function, line 47) `static inline int restart_kill_signal(const KillContext *c)`
  - `kill_context_init` (function, line 40) `void kill_context_init(KillContext *c);`
  - `kill_context_dump` (function, line 41) `void kill_context_dump(KillContext *c, FILE *f, const char *prefix);`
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
  - `has_virtio_feature` (function, line 52) `static bool has_virtio_feature(const char *name, char **modaliases)`
  - `has_virtio_rng` (function, line 73) `static bool has_virtio_rng(void)`
  - `has_virtio_pci` (function, line 77) `static bool has_virtio_pci(void)`
  - `may_have_virtio` (function, line 81) `static bool may_have_virtio(void)`
  - `in_qemu` (function, line 86) `static bool in_qemu(void)`
  - `in_vmware` (function, line 90) `static bool in_vmware(void)`
  - `in_hyperv` (function, line 94) `static bool in_hyperv(void)`
  - `may_have_vsock_loopback` (function, line 98) `static bool may_have_vsock_loopback(void)`
  - `kmod_setup` (function, line 103) `int kmod_setup(void)`
  - `FOREACH_ELEMENT` (function, line 161) `FOREACH_ELEMENT(kmod, kmod_table)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/recurse-dir.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/core/kmod-setup.h`, `src/shared/efi-api.h`, `src/shared/module-util.h`

## src/core/kmod-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `kmod_setup` (function, line 4) `int kmod_setup(void);`
- Imported by: `src/core/kmod-setup.c`, `src/core/main.c`

## src/core/load-dropin.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_find_dropin_paths` (function, line 16) `int unit_find_dropin_paths(Unit *u, bool use_unit_path_cache, char ***paths)`
  - `process_deps` (function, line 27) `static int process_deps(Unit *u, UnitDependency dependency, const char *dir_suffix)`
  - `STRV_FOREACH` (function, line 40) `STRV_FOREACH(p, paths)`
  - `unit_load_dropin` (function, line 109) `int unit_load_dropin(Unit *u)`
  - `STRV_FOREACH` (function, line 138) `STRV_FOREACH(f, u->dropin_paths)`
- Depends on: `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/load-dropin.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/unit.h`, `src/shared/conf-parser.h`, `src/shared/dropin.h`

## src/core/load-dropin.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_find_dropin_paths` (function, line 8) `int unit_find_dropin_paths(Unit *u, bool use_unit_path_cache, char ***paths);`
  - `unit_load_dropin` (function, line 10) `int unit_load_dropin(Unit *u);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/load-dropin.c`, `src/core/unit.c`

## src/core/load-fragment.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_socket_protocol` (function, line 76) `static int parse_socket_protocol(const char *s)`
  - `parse_crash_chvt` (function, line 88) `int parse_crash_chvt(const char *value, int *data)`
  - `parse_confirm_spawn` (function, line 106) `int parse_confirm_spawn(const char *value, char **console)`
  - `contains_instance_specifier_superset` (function, line 168) `bool contains_instance_specifier_superset(const char *s)`
  - `unit_is_likely_recursive_template_dependency` (function, line 202) `int unit_is_likely_recursive_template_dependency(Unit *u, const char *name, const char *format)`
  - `config_parse_unit_deps` (function, line 245) `int config_parse_unit_deps(
                const char *unit,
                const char *filenam...`
  - `config_parse_obsolete_unit_deps` (function, line 302) `int config_parse_obsolete_unit_deps(
                const char *unit,
                const char...`
  - `config_parse_unit_string_printf` (function, line 320) `int config_parse_unit_string_printf(
                const char *unit,
                const char...`
  - `config_parse_reboot_parameter` (function, line 349) `int config_parse_reboot_parameter(
                const char *unit,
                const char *...`
  - `config_parse_unit_strv_printf` (function, line 383) `int config_parse_unit_strv_printf(
                const char *unit,
                const char *...`
  - `config_parse_unit_path_printf` (function, line 412) `int config_parse_unit_path_printf(
                const char *unit,
                const char *...`
  - `config_parse_colon_separated_paths` (function, line 444) `int config_parse_colon_separated_paths(
                const char *unit,
                const c...`
  - `config_parse_unit_path_strv_printf` (function, line 502) `int config_parse_unit_path_strv_printf(
                const char *unit,
                const c...`
  - `patch_var_run` (function, line 558) `static int patch_var_run(
                const char *unit,
                const char *filename,...`
  - `config_parse_socket_listen` (function, line 585) `int config_parse_socket_listen(
                const char *unit,
                const char *fil...`
  - `config_parse_exec_nice` (function, line 706) `int config_parse_exec_nice(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec_oom_score_adjust` (function, line 745) `int config_parse_exec_oom_score_adjust(
                const char *unit,
                const c...`
  - `config_parse_exec_coredump_filter` (function, line 784) `int config_parse_exec_coredump_filter(
                const char *unit,
                const ch...`
  - `config_parse_kill_mode` (function, line 822) `int config_parse_kill_mode(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec` (function, line 864) `int config_parse_exec(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_socket_bindtodevice` (function, line 1079) `int config_parse_socket_bindtodevice(
                const char *unit,
                const cha...`
  - `config_parse_exec_input` (function, line 1118) `int config_parse_exec_input(
                const char *unit,
                const char *filena...`
  - `config_parse_exec_input_text` (function, line 1190) `int config_parse_exec_input_text(
                const char *unit,
                const char *f...`
  - `config_parse_exec_input_data` (function, line 1253) `int config_parse_exec_input_data(
                const char *unit,
                const char *f...`
  - `config_parse_exec_output` (function, line 1311) `int config_parse_exec_output(
                const char *unit,
                const char *filen...`
  - `config_parse_exec_io_class` (function, line 1437) `int config_parse_exec_io_class(
                const char *unit,
                const char *fil...`
  - `config_parse_exec_io_priority` (function, line 1474) `int config_parse_exec_io_priority(
                const char *unit,
                const char *...`
  - `config_parse_exec_cpu_sched_policy` (function, line 1511) `int config_parse_exec_cpu_sched_policy(
                const char *unit,
                const c...`
  - `config_parse_numa_mask` (function, line 1554) `int config_parse_numa_mask(
                const char *unit,
                const char *filenam...`
  - `config_parse_exec_cpu_sched_prio` (function, line 1592) `int config_parse_exec_cpu_sched_prio(
                const char *unit,
                const cha...`
  - `config_parse_root_image_options` (function, line 1630) `int config_parse_root_image_options(
                const char *unit,
                const char...`
  - `STRV_FOREACH_PAIR` (function, line 1665) `STRV_FOREACH_PAIR(first, second, l)`
  - `config_parse_exec_root_hash` (function, line 1697) `int config_parse_exec_root_hash(
                const char *unit,
                const char *fi...`
  - `config_parse_exec_root_hash_sig` (function, line 1755) `int config_parse_exec_root_hash_sig(
                const char *unit,
                const char...`
  - `config_parse_exec_cpu_affinity` (function, line 1816) `int config_parse_exec_cpu_affinity(
                const char *unit,
                const char ...`
  - `config_parse_capability_set` (function, line 1848) `int config_parse_capability_set(
                const char *unit,
                const char *fi...`
  - `config_parse_exec_selinux_context` (function, line 1881) `int config_parse_exec_selinux_context(
                const char *unit,
                const ch...`
  - `config_parse_exec_apparmor_profile` (function, line 1929) `int config_parse_exec_apparmor_profile(
                const char *unit,
                const c...`
  - `config_parse_exec_smack_process_label` (function, line 1977) `int config_parse_exec_smack_process_label(
                const char *unit,
                cons...`
  - `config_parse_timer` (function, line 2025) `int config_parse_timer(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_trigger_unit` (function, line 2090) `int config_parse_trigger_unit(
                const char *unit,
                const char *file...`
  - `config_parse_path_spec` (function, line 2141) `int config_parse_path_spec(
                const char *unit,
                const char *filenam...`
  - `config_parse_socket_service` (function, line 2199) `int config_parse_socket_service(
                const char *unit,
                const char *fi...`
  - `config_parse_fdname` (function, line 2243) `int config_parse_fdname(
                const char *unit,
                const char *filename,
...`
  - `config_parse_service_sockets` (function, line 2282) `int config_parse_service_sockets(
                const char *unit,
                const char *f...`
  - `config_parse_bus_name` (function, line 2335) `int config_parse_bus_name(
                const char *unit,
                const char *filename...`
  - `config_parse_service_timeout` (function, line 2369) `int config_parse_service_timeout(
                const char *unit,
                const char *f...`
  - `config_parse_timeout_abort` (function, line 2409) `int config_parse_timeout_abort(
                const char *unit,
                const char *fil...`
  - `config_parse_service_timeout_abort` (function, line 2442) `int config_parse_service_timeout_abort(
                const char *unit,
                const c...`
  - `config_parse_user_group_compat` (function, line 2464) `int config_parse_user_group_compat(
                const char *unit,
                const char ...`
  - `config_parse_user_group_strv_compat` (function, line 2513) `int config_parse_user_group_strv_compat(
                const char *unit,
                const ...`
  - `config_parse_working_directory` (function, line 2570) `int config_parse_working_directory(
                const char *unit,
                const char ...`
  - `config_parse_unit_env_file` (function, line 2631) `int config_parse_unit_env_file(
                const char *unit,
                const char *fil...`
  - `config_parse_environ` (function, line 2677) `int config_parse_environ(
                const char *unit,
                const char *filename,...`
  - `config_parse_pass_environ` (function, line 2750) `int config_parse_pass_environ(
                const char *unit,
                const char *file...`
  - `config_parse_unset_environ` (function, line 2819) `int config_parse_unset_environ(
                const char *unit,
                const char *fil...`
  - `config_parse_log_extra_fields` (function, line 2888) `int config_parse_log_extra_fields(
                const char *unit,
                const char *...`
  - `config_parse_log_namespace` (function, line 2957) `int config_parse_log_namespace(
                const char *unit,
                const char *fil...`
  - `config_parse_unit_condition_path` (function, line 2998) `int config_parse_unit_condition_path(
                const char *unit,
                const cha...`
  - `config_parse_unit_condition_string` (function, line 3053) `int config_parse_unit_condition_string(
                const char *unit,
                const c...`
  - `config_parse_unit_mounts_for` (function, line 3105) `int config_parse_unit_mounts_for(
                const char *unit,
                const char *f...`
  - `config_parse_documentation` (function, line 3158) `int config_parse_documentation(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_filter` (function, line 3205) `int config_parse_syscall_filter(
                const char *unit,
                const char *fi...`
  - `config_parse_syscall_log` (function, line 3299) `int config_parse_syscall_log(
                const char *unit,
                const char *filen...`
  - `config_parse_syscall_archs` (function, line 3371) `int config_parse_syscall_archs(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_errno` (function, line 3419) `int config_parse_syscall_errno(
                const char *unit,
                const char *fil...`
  - `config_parse_address_families` (function, line 3458) `int config_parse_address_families(
                const char *unit,
                const char *...`
  - `config_parse_namespace_flags` (function, line 3540) `int config_parse_namespace_flags(
                const char *unit,
                const char *f...`
  - `config_parse_restrict_filesystems` (function, line 3606) `int config_parse_restrict_filesystems(
                const char *unit,
                const ch...`
  - `config_parse_unit_slice` (function, line 3675) `int config_parse_unit_slice(
                const char *unit,
                const char *filena...`
  - `config_parse_cpu_quota` (function, line 3717) `int config_parse_cpu_quota(
                const char *unit,
                const char *filenam...`
  - `config_parse_unit_cpu_set` (function, line 3751) `int config_parse_unit_cpu_set(
                const char *unit,
                const char *file...`
  - `config_parse_memory_limit` (function, line 3782) `int config_parse_memory_limit(
                const char *unit,
                const char *file...`
  - `config_parse_tasks_max` (function, line 3861) `int config_parse_tasks_max(
                const char *unit,
                const char *filenam...`
  - `config_parse_delegate` (function, line 3909) `int config_parse_delegate(
                const char *unit,
                const char *filename...`
  - `config_parse_delegate_subgroup` (function, line 3985) `int config_parse_delegate_subgroup(
                const char *unit,
                const char ...`
  - `config_parse_managed_oom_mode` (function, line 4021) `int config_parse_managed_oom_mode(
                const char *unit,
                const char *...`
  - `config_parse_managed_oom_mem_pressure_limit` (function, line 4057) `int config_parse_managed_oom_mem_pressure_limit(
                const char *unit,
              ...`
  - `config_parse_managed_oom_mem_pressure_duration_sec` (function, line 4095) `int config_parse_managed_oom_mem_pressure_duration_sec(
                const char *unit,
       ...`
  - `config_parse_device_allow` (function, line 4133) `int config_parse_device_allow(
                const char *unit,
                const char *file...`
  - `config_parse_io_device_weight` (function, line 4195) `int config_parse_io_device_weight(
                const char *unit,
                const char *...`
  - `config_parse_io_device_latency` (function, line 4268) `int config_parse_io_device_latency(
                const char *unit,
                const char ...`
  - `config_parse_io_limit` (function, line 4339) `int config_parse_io_limit(
                const char *unit,
                const char *filename...`
  - `LIST_FOREACH` (function, line 4406) `LIST_FOREACH(device_limits, t, c->io_device_limits)
                if (path_equal(resolved, t->p...`
  - `config_parse_job_mode_isolate` (function, line 4429) `int config_parse_job_mode_isolate(
                const char *unit,
                const char *...`
  - `config_parse_exec_directories` (function, line 4460) `int config_parse_exec_directories(
                const char *unit,
                const char *...`
  - `config_parse_exec_quota` (function, line 4564) `int config_parse_exec_quota(
                const char *unit,
                const char *filena...`
  - `config_parse_set_credential` (function, line 4606) `int config_parse_set_credential(
                const char *unit,
                const char *fi...`
  - `config_parse_load_credential` (function, line 4691) `int config_parse_load_credential(
                const char *unit,
                const char *f...`
  - `config_parse_import_credential` (function, line 4764) `int config_parse_import_credential(
                const char *unit,
                const char ...`
  - `config_parse_service_refresh_on_reload` (function, line 4824) `int config_parse_service_refresh_on_reload(
                const char *unit,
                con...`
  - `config_parse_set_status` (function, line 4873) `int config_parse_set_status(
                const char *unit,
                const char *filena...`
  - `config_parse_namespace_path_strv` (function, line 4937) `int config_parse_namespace_path_strv(
                const char *unit,
                const cha...`
  - `config_parse_temporary_filesystems` (function, line 5012) `int config_parse_temporary_filesystems(
                const char *unit,
                const c...`
  - `config_parse_bind_paths` (function, line 5083) `int config_parse_bind_paths(
                const char *unit,
                const char *filena...`
  - `config_parse_mount_images` (function, line 5210) `int config_parse_mount_images(
                const char *unit,
                const char *file...`
  - `config_parse_extension_images` (function, line 5360) `int config_parse_extension_images(
                const char *unit,
                const char *...`
  - `config_parse_job_timeout_sec` (function, line 5497) `int config_parse_job_timeout_sec(
                const char *unit,
                const char *f...`
  - `config_parse_job_running_timeout_sec` (function, line 5535) `int config_parse_job_running_timeout_sec(
                const char *unit,
                const...`
  - `config_parse_emergency_action` (function, line 5567) `int config_parse_emergency_action(
                const char *unit,
                const char *...`
  - `config_parse_pid_file` (function, line 5605) `int config_parse_pid_file(
                const char *unit,
                const char *filename...`
  - `config_parse_exit_status` (function, line 5656) `int config_parse_exit_status(
                const char *unit,
                const char *filen...`
  - `config_parse_disable_controllers` (function, line 5691) `int config_parse_disable_controllers(
                const char *unit,
                const cha...`
  - `config_parse_ip_filter_bpf_progs` (function, line 5726) `int config_parse_ip_filter_bpf_progs(
                const char *unit,
                const cha...`
  - `config_parse_bpf_foreign_program` (function, line 5782) `int config_parse_bpf_foreign_program(
                const char *unit,
                const cha...`
  - `config_parse_cgroup_socket_bind` (function, line 5844) `int config_parse_cgroup_socket_bind(
                const char *unit,
                const char...`
  - `config_parse_restrict_network_interfaces` (function, line 5889) `int config_parse_restrict_network_interfaces(
                const char *unit,
                c...`
  - `config_parse_mount_node` (function, line 5954) `int config_parse_mount_node(
                const char *unit,
                const char *filena...`
  - `config_parse_concurrency_max` (function, line 5995) `int config_parse_concurrency_max(
                const char *unit,
                const char *f...`
  - `config_parse_bind_network_interface` (function, line 6017) `int config_parse_bind_network_interface(
                const char *unit,
                const ...`
  - `merge_by_names` (function, line 6058) `static int merge_by_names(Unit *u, Set *names, const char *id)`
  - `unit_load_fragment` (function, line 6094) `int unit_load_fragment(Unit *u)`
  - `unit_dump_config_items` (function, line 6213) `void unit_dump_config_items(FILE *f)`
  - `NULSTR_FOREACH` (function, line 6317) `NULSTR_FOREACH(i, load_fragment_gperf_nulstr)`
  - `FOREACH_ELEMENT` (function, line 6329) `FOREACH_ELEMENT(j, table)
                        if (p->parse == j->callback)`
  - `config_parse_show_status` (function, line 6354) `int config_parse_show_status(
                const char *unit,
                const char *filen...`
  - `config_parse_output_restricted` (function, line 6380) `int config_parse_output_restricted(
                const char *unit,
                const char ...`
  - `config_parse_crash_chvt` (function, line 6427) `int config_parse_crash_chvt(
                const char *unit,
                const char *filena...`
  - `config_parse_swap_priority` (function, line 6453) `int config_parse_swap_priority(
                const char *unit,
                const char *fil...`
  - `config_parse_watchdog_sec` (function, line 6500) `int config_parse_watchdog_sec(
                const char *unit,
                const char *file...`
  - `config_parse_tty_size` (function, line 6531) `int config_parse_tty_size(
                const char *unit,
                const char *filename...`
  - `config_parse_log_filter_patterns` (function, line 6557) `int config_parse_log_filter_patterns(
                const char *unit,
                const cha...`
  - `config_parse_open_file` (function, line 6607) `int config_parse_open_file(
                const char *unit,
                const char *filenam...`
  - `config_parse_cgroup_nft_set` (function, line 6643) `int config_parse_cgroup_nft_set(
                const char *unit,
                const char *fi...`
  - `config_parse_protect_hostname` (function, line 6661) `int config_parse_protect_hostname(
                const char *unit,
                const char *...`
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
  - `unit_load_fragment` (function, line 16) `int unit_load_fragment(Unit *u);`
  - `unit_dump_config_items` (function, line 18) `void unit_dump_config_items(FILE *f);`
  - `load_fragment_gperf_lookup` (function, line 175) `const struct ConfigPerfItem* load_fragment_gperf_lookup(const char *key, GPERF_LEN_TYPE length);`
  - `load_fragment_gperf_nulstr` (variable, line 176) `extern const char load_fragment_gperf_nulstr[];`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/core/fuzz-unit-file.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/unit.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-load-fragment.c`, `src/test/test-socket-bind.c`

## src/core/main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_find_user_config_paths` (function, line 175) `static int manager_find_user_config_paths(char ***ret_files, char ***ret_dirs)`
  - `save_console_winsize_in_environment` (function, line 205) `static int save_console_winsize_in_environment(int tty_fd)`
  - `console_setup` (function, line 242) `static int console_setup(void)`
  - `parse_timeout` (function, line 261) `static int parse_timeout(const char *value, usec_t *ret)`
  - `parse_proc_cmdline_item` (function, line 277) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `name` (function, line 583) `static int name(const char *unit,                             \
                        const cha...`
  - `config_parse_default_timeout_abort` (function, line 615) `static int config_parse_default_timeout_abort(
                const char *unit,
                ...`
  - `config_parse_oom_score_adjust` (function, line 644) `static int config_parse_oom_score_adjust(
                const char *unit,
                const...`
  - `config_parse_protect_system_pid1` (function, line 673) `static int config_parse_protect_system_pid1(
                const char *unit,
                co...`
  - `config_parse_crash_reboot` (function, line 708) `static int config_parse_crash_reboot(
                const char *unit,
                const cha...`
  - `parse_config_file` (function, line 736) `static int parse_config_file(void)`
  - `set_manager_defaults` (function, line 861) `static void set_manager_defaults(Manager *m)`
  - `set_manager_settings` (function, line 884) `static void set_manager_settings(Manager *m)`
  - `parse_argv` (function, line 913) `static int parse_argv(int argc, char *argv[])`
  - `help` (function, line 1167) `static int help(void)`
  - `prepare_reexecute` (function, line 1215) `static int prepare_reexecute(
                Manager *m,
                FILE **ret_f,
         ...`
  - `bump_file_max_and_nr_open` (function, line 1263) `static void bump_file_max_and_nr_open(void)`
  - `bump_rlimit_nofile` (function, line 1313) `static int bump_rlimit_nofile(const struct rlimit *saved_rlimit)`
  - `bump_rlimit_memlock` (function, line 1342) `static int bump_rlimit_memlock(const struct rlimit *saved_rlimit)`
  - `enforce_syscall_archs` (function, line 1377) `static int enforce_syscall_archs(Set *archs)`
  - `os_release_status` (function, line 1391) `static int os_release_status(void)`
  - `setup_os_release` (function, line 1485) `static int setup_os_release(RuntimeScope scope)`
  - `write_container_id` (function, line 1515) `static int write_container_id(void)`
  - `write_boot_or_shutdown_osc` (function, line 1531) `static int write_boot_or_shutdown_osc(const char *type)`
  - `bump_unix_max_dgram_qlen` (function, line 1563) `static int bump_unix_max_dgram_qlen(void)`
  - `fixup_environment` (function, line 1592) `static int fixup_environment(void)`
  - `FOREACH_STRING` (function, line 1614) `FOREACH_STRING(v, "COLORTERM", "NO_COLOR")`
  - `become_shutdown` (function, line 1642) `static int become_shutdown(int objective, int retval)`
  - `initialize_clock_timewarp` (function, line 1749) `static void initialize_clock_timewarp(void)`
  - `apply_clock_update` (function, line 1785) `static void apply_clock_update(void)`
  - `cmdline_take_random_seed` (function, line 1802) `static void cmdline_take_random_seed(void)`
  - `initialize_coredump` (function, line 1830) `static void initialize_coredump(bool skip_setup)`
  - `initialize_core_pattern` (function, line 1846) `static void initialize_core_pattern(bool skip_setup)`
  - `apply_protect_system` (function, line 1861) `static void apply_protect_system(bool skip_setup)`
  - `update_cpu_affinity` (function, line 1890) `static void update_cpu_affinity(bool skip_setup)`
  - `update_numa_policy` (function, line 1905) `static void update_numa_policy(bool skip_setup)`
  - `filter_args` (function, line 1926) `static void filter_args(
                const char* dst[],
                size_t *dst_index,
  ...`
  - `finish_remaining_processes` (function, line 1964) `static void finish_remaining_processes(ManagerObjective objective)`
  - `reduce_vt` (function, line 1978) `static void reduce_vt(ManagerObjective objective)`
  - `do_reexecute` (function, line 2004) `static int do_reexecute(
                ManagerObjective objective,
                int argc,
  ...`
  - `invoke_main_loop` (function, line 2193) `static int invoke_main_loop(
                Manager *m,
                const struct rlimit *sav...`
  - `log_execution_mode` (function, line 2366) `static void log_execution_mode(bool *ret_first_boot)`
  - `initialize_runtime` (function, line 2458) `static int initialize_runtime(
                bool skip_setup,
                bool first_boot,
...`
  - `do_queue_default_job` (function, line 2625) `static int do_queue_default_job(
                Manager *m,
                const char **ret_err...`
  - `save_rlimits` (function, line 2693) `static void save_rlimits(struct rlimit *saved_rlimit_nofile,
                         struct rlim...`
  - `fallback_rlimit_nofile` (function, line 2706) `static void fallback_rlimit_nofile(const struct rlimit *saved_rlimit_nofile)`
  - `fallback_rlimit_memlock` (function, line 2744) `static void fallback_rlimit_memlock(const struct rlimit *saved_rlimit_memlock)`
  - `setenv_manager_environment` (function, line 2768) `static void setenv_manager_environment(void)`
  - `STRV_FOREACH` (function, line 2771) `STRV_FOREACH(p, arg_manager_environment)`
  - `reset_arguments` (function, line 2780) `static void reset_arguments(void)`
  - `determine_default_oom_score_adjust` (function, line 2835) `static void determine_default_oom_score_adjust(void)`
  - `parse_configuration` (function, line 2862) `static int parse_configuration(const struct rlimit *saved_rlimit_nofile,
                        ...`
  - `safety_checks` (function, line 2903) `static int safety_checks(void)`
  - `initialize_security` (function, line 2956) `static int initialize_security(
                bool *loaded_policy,
                dual_timesta...`
  - `collect_fds` (function, line 3005) `static int collect_fds(FDSet **ret_fds, const char **ret_error_message)`
  - `setup_console_terminal` (function, line 3033) `static void setup_console_terminal(bool skip_setup)`
  - `early_skip_setup_check` (function, line 3047) `static bool early_skip_setup_check(int argc, char *argv[])`
  - `save_env` (function, line 3063) `static int save_env(void)`
  - `main` (function, line 3074) `int main(int argc, char *argv[])`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 173) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT(config_parse_crash_action, crash_action, CrashAction, CRASH_FREEZE);`
  - `exec` (function, line 2117) `* this is on its own on exec(), but it will do it on exit(). Hence, to ensure we get a * summary here, fork() off a child, let it exit() cleanly, so that it prints the summary, * and wait() for it in `
  - `low` (function, line 2721) `* hard limit current kernels set is pretty low (4K), mostly for historical * reasons. According to kernel developers, the fd handling in recent kernels has been * optimized substantially enough, so th`
  - `yet` (function, line 3134) `* not be activated yet (even though the log socket for it exists). */ log_set_prohibit_ipc(true);`
  - `execve` (function, line 3139) `* to log in a child process right before execve()'ing the actual binary, at a point in time * where socket activation stderr/stdout area already set up. */ log_set_always_reopen_console(true);`
  - `DEFINE_SETTER` (macro, line 582) `#define DEFINE_SETTER(name, func, descr)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/confidential-virt.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/getopt-defs.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/io-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/core/apparmor-setup.h`, `src/core/clock-warp.h`, `src/core/crash-handler.h`, `src/core/dbus-manager.h`, `src/core/dbus.h`, `src/core/efi-random.h`, `src/core/emergency-action.h`, `src/core/ima-setup.h`, `src/core/import-creds.h`, `src/core/ipe-setup.h`, `src/core/kmod-setup.h`, `src/core/load-fragment.h`, `src/core/main.h`, `src/core/manager-dump.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/selinux-setup.h`, `src/core/smack-setup.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/sys/prctl.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/cgroup-setup.h`, `src/shared/clock-util.h`, `src/shared/conf-parser.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/cpu-set-util.h`, `src/shared/dev-setup.h`, `src/shared/fdset.h`, `src/shared/hostname-setup.h`, `src/shared/killall.h`, `src/shared/label-util.h`, `src/shared/libmount-util.h`, `src/shared/loopback-setup.h`, `src/shared/machine-id-setup.h`, `src/shared/mkdir-label.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/serialize.h`, `src/shared/switch-root.h`, `src/shared/watchdog.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-messages.h`

## src/core/main.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_dump_core` (variable, line 7) `extern bool arg_dump_core;`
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
  - `manager_dump_jobs` (function, line 18) `void manager_dump_jobs(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `HASHMAP_FOREACH` (function, line 24) `HASHMAP_FOREACH(j, m->jobs)`
  - `manager_get_dump_jobs_string` (function, line 33) `int manager_get_dump_jobs_string(Manager *m, char **patterns, const char *prefix, char **ret)`
  - `manager_dump_units` (function, line 49) `void manager_dump_units(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `HASHMAP_FOREACH_KEY` (function, line 56) `HASHMAP_FOREACH_KEY(u, t, m->units)`
  - `manager_dump_header` (function, line 67) `static void manager_dump_header(Manager *m, FILE *f, const char *prefix)`
  - `manager_dump` (function, line 91) `void manager_dump(Manager *m, FILE *f, char **patterns, const char *prefix)`
  - `manager_get_dump_string` (function, line 104) `int manager_get_dump_string(Manager *m, char **patterns, char **ret)`
  - `manager_test_summary` (function, line 120) `void manager_test_summary(Manager *m)`
- Depends on: `src/basic/hashmap.h`, `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/manager-dump.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/include/musl/stdio.h`, `src/systemd/sd-bus.h`

## src/core/manager-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_dump_jobs` (function, line 6) `void manager_dump_jobs(Manager *m, FILE *f, char **patterns, const char *prefix);`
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
  - `manager_open_serialization` (function, line 25) `int manager_open_serialization(Manager *m, FILE **ret_f)`
  - `manager_timestamp_shall_serialize` (function, line 31) `static bool manager_timestamp_shall_serialize(ManagerObjective o, ManagerTimestamp t)`
  - `manager_serialize_uid_refs_internal` (function, line 44) `static void manager_serialize_uid_refs_internal(
                FILE *f,
                Hashmap...`
  - `HASHMAP_FOREACH_KEY` (function, line 57) `HASHMAP_FOREACH_KEY(p, k, uid_refs)`
  - `manager_serialize_uid_refs` (function, line 71) `static void manager_serialize_uid_refs(Manager *m, FILE *f)`
  - `manager_serialize_gid_refs` (function, line 75) `static void manager_serialize_gid_refs(Manager *m, FILE *f)`
  - `manager_serialize` (function, line 79) `int manager_serialize(
                Manager *m,
                FILE *f,
                FDSet...`
  - `HASHMAP_FOREACH_KEY` (function, line 184) `HASHMAP_FOREACH_KEY(u, t, m->units)`
  - `manager_deserialize_one_unit` (function, line 200) `static int manager_deserialize_one_unit(Manager *m, const char *name, FILE *f, FDSet *fds)`
  - `manager_deserialize_units` (function, line 219) `static int manager_deserialize_units(Manager *m, FILE *f, FDSet *fds)`
  - `manager_deserialize_uid_refs_one_internal` (function, line 245) `static void manager_deserialize_uid_refs_one_internal(
                Hashmap** uid_refs,
      ...`
  - `manager_deserialize_uid_refs_one` (function, line 280) `static void manager_deserialize_uid_refs_one(Manager *m, const char *value)`
  - `manager_deserialize_gid_refs_one` (function, line 284) `static void manager_deserialize_gid_refs_one(Manager *m, const char *value)`
  - `manager_deserialize` (function, line 288) `int manager_deserialize(Manager *m, FILE *f, FDSet *fds)`
  - `FDSET_FOREACH` (function, line 300) `FDSET_FOREACH(fd, fds)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/user-util.h`, `src/core/dbus.h`, `src/core/dynamic-user.h`, `src/core/manager-serialize.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/core/varlink.h`, `src/shared/fdset.h`, `src/shared/serialize.h`, `src/shared/varlink-serialize.h`

## src/core/manager-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_serialization` (function, line 8) `int manager_open_serialization(Manager *m, FILE **ret_f);`
  - `manager_serialize` (function, line 9) `int manager_serialize(Manager *m, FILE *f, FDSet *fds, bool switching_root);`
  - `manager_deserialize` (function, line 10) `int manager_deserialize(Manager *m, FILE *f, FDSet *fds);`
  - `DESTROY_IPC_FLAG` (macro, line 6) `#define DESTROY_IPC_FLAG`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/fuzz-manager-serialize.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`

## src/core/manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_entry` (struct, line 710)
  - `buffer` (struct, line 4800)
  - `manager_watch_jobs_next_time` (function, line 133) `static usec_t manager_watch_jobs_next_time(Manager *m)`
  - `manager_is_confirm_spawn_disabled` (function, line 149) `static bool manager_is_confirm_spawn_disabled(Manager *m)`
  - `manager_watch_jobs_in_progress` (function, line 158) `static void manager_watch_jobs_in_progress(Manager *m)`
  - `manager_flip_auto_status` (function, line 186) `static void manager_flip_auto_status(Manager *m, bool enable, const char *reason)`
  - `manager_print_jobs_in_progress` (function, line 198) `static void manager_print_jobs_in_progress(Manager *m)`
  - `have_ask_password` (function, line 274) `static int have_ask_password(void)`
  - `FOREACH_DIRENT_ALL` (function, line 285) `FOREACH_DIRENT_ALL(de, dir, return -errno)`
  - `manager_dispatch_ask_password_fd` (function, line 296) `static int manager_dispatch_ask_password_fd(sd_event_source *source,
                            ...`
  - `manager_close_ask_password` (function, line 310) `static void manager_close_ask_password(Manager *m)`
  - `manager_check_ask_password` (function, line 317) `static int manager_check_ask_password(Manager *m)`
  - `manager_watch_idle_pipe` (function, line 364) `static int manager_watch_idle_pipe(Manager *m)`
  - `manager_close_idle_pipe` (function, line 384) `static void manager_close_idle_pipe(Manager *m)`
  - `manager_setup_time_change` (function, line 393) `static int manager_setup_time_change(Manager *m)`
  - `manager_read_timezone_stat` (function, line 417) `static int manager_read_timezone_stat(Manager *m)`
  - `manager_setup_timezone_change` (function, line 441) `static int manager_setup_timezone_change(Manager *m)`
  - `manager_enable_special_signals` (function, line 491) `static int manager_enable_special_signals(Manager *m)`
  - `manager_setup_signals` (function, line 517) `static int manager_setup_signals(Manager *m)`
  - `sanitize_environment` (function, line 612) `static char** sanitize_environment(char **l)`
  - `manager_default_environment` (function, line 658) `int manager_default_environment(Manager *m)`
  - `manager_setup_prefix` (function, line 709) `static int manager_setup_prefix(Manager *m)`
  - `manager_free_unit_name_maps` (function, line 746) `static void manager_free_unit_name_maps(Manager *m)`
  - `manager_setup_run_queue` (function, line 753) `static int manager_setup_run_queue(Manager *m)`
  - `manager_setup_sigchld_event_source` (function, line 776) `static int manager_setup_sigchld_event_source(Manager *m)`
  - `manager_setup_memory_pressure_event_source` (function, line 799) `int manager_setup_memory_pressure_event_source(Manager *m)`
  - `manager_find_credentials_dirs` (function, line 824) `static int manager_find_credentials_dirs(Manager *m)`
  - `manager_set_switching_root` (function, line 853) `void manager_set_switching_root(Manager *m, bool switching_root)`
  - `manager_get_progress` (function, line 859) `double manager_get_progress(Manager *m)`
  - `compare_job_priority` (function, line 868) `static int compare_job_priority(const void *a, const void *b)`
  - `manager_default_timeout` (function, line 874) `usec_t manager_default_timeout(RuntimeScope scope)`
  - `manager_new` (function, line 878) `int manager_new(RuntimeScope runtime_scope, ManagerTestRunFlags test_run_flags, Manager **ret)`
  - `manager_setup_notify` (function, line 1048) `static int manager_setup_notify(Manager *m)`
  - `manager_setup_user_lookup_fd` (function, line 1116) `static int manager_setup_user_lookup_fd(Manager *m)`
  - `unit` (function, line 1125) `* created by a unit (see RemoveIPC=) we need to know in PID 1 the used UID/GID of the executed pr...`
  - `manager_setup_handoff_timestamp_fd` (function, line 1173) `static int manager_setup_handoff_timestamp_fd(Manager *m)`
  - `manager_setup_pidref_transport_fd` (function, line 1220) `static int manager_setup_pidref_transport_fd(Manager *m)`
  - `manager_dispatch_cleanup_queue` (function, line 1269) `static unsigned manager_dispatch_cleanup_queue(Manager *m)`
  - `manager_dispatch_release_resources_queue` (function, line 1285) `static unsigned manager_dispatch_release_resources_queue(Manager *m)`
  - `unit_gc_mark_good` (function, line 1311) `static void unit_gc_mark_good(Unit *u, unsigned gc_marker)`
  - `unit_gc_sweep` (function, line 1322) `static void unit_gc_sweep(Unit *u, unsigned gc_marker)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1342) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_REFERENCED_BY)`
  - `LIST_FOREACH` (function, line 1352) `LIST_FOREACH(refs_by_target, ref, u->refs_by_target)`
  - `manager_dispatch_gc_unit_queue` (function, line 1382) `static unsigned manager_dispatch_gc_unit_queue(Manager *m)`
  - `manager_dispatch_gc_job_queue` (function, line 1418) `static unsigned manager_dispatch_gc_job_queue(Manager *m)`
  - `manager_ratelimit_requeue` (function, line 1440) `static int manager_ratelimit_requeue(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_ratelimit_check_and_queue` (function, line 1456) `static int manager_ratelimit_check_and_queue(Unit *u)`
  - `manager_dispatch_stop_when_unneeded_queue` (function, line 1482) `static unsigned manager_dispatch_stop_when_unneeded_queue(Manager *m)`
  - `manager_dispatch_start_when_upheld_queue` (function, line 1522) `static unsigned manager_dispatch_start_when_upheld_queue(Manager *m)`
  - `manager_dispatch_stop_when_bound_queue` (function, line 1563) `static unsigned manager_dispatch_stop_when_bound_queue(Manager *m)`
  - `manager_dispatch_stop_notify_queue` (function, line 1604) `static unsigned manager_dispatch_stop_notify_queue(Manager *m)`
  - `LIST_FOREACH` (function, line 1617) `LIST_FOREACH(stop_notify_queue, u, m->stop_notify_queue)`
  - `manager_clear_jobs_and_units` (function, line 1630) `static void manager_clear_jobs_and_units(Manager *m)`
  - `manager_free` (function, line 1668) `Manager* manager_free(Manager *m)`
  - `FOREACH_ARRAY` (function, line 1745) `FOREACH_ARRAY(map, m->units_needing_mounts_for, _UNIT_MOUNT_DEPENDENCY_TYPE_MAX)`
  - `manager_enumerate_perpetual` (function, line 1774) `static void manager_enumerate_perpetual(Manager *m)`
  - `manager_enumerate` (function, line 1792) `static void manager_enumerate(Manager *m)`
  - `manager_coldplug` (function, line 1812) `static void manager_coldplug(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1822) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `manager_catchup` (function, line 1834) `static void manager_catchup(Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1843) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `manager_distribute_fds` (function, line 1853) `static void manager_distribute_fds(Manager *m, FDSet *fds)`
  - `HASHMAP_FOREACH` (function, line 1858) `HASHMAP_FOREACH(u, m->units)`
  - `manager_dbus_is_running` (function, line 1870) `static bool manager_dbus_is_running(Manager *m, bool deserialized)`
  - `manager_setup_bus` (function, line 1905) `static void manager_setup_bus(Manager *m)`
  - `manager_preset_all` (function, line 1927) `static void manager_preset_all(Manager *m)`
  - `manager_ready` (function, line 1957) `static void manager_ready(Manager *m)`
  - `manager_reloading_start` (function, line 1978) `Manager* manager_reloading_start(Manager *m)`
  - `manager_reloading_stopp` (function, line 1984) `void manager_reloading_stopp(Manager **m)`
  - `manager_make_runtime_dir` (function, line 1991) `static int manager_make_runtime_dir(Manager *m)`
  - `manager_startup` (function, line 2007) `int manager_startup(Manager *m, FILE *serialization, FDSet *fds, const char *root)`
  - `manager_add_job_full` (function, line 2128) `int manager_add_job_full(
                Manager *m,
                JobType type,
             ...`
  - `manager_add_job` (function, line 2210) `int manager_add_job(
        Manager *m,
        JobType type,
        Unit *unit,
        JobMod...`
  - `manager_add_job_by_name` (function, line 2221) `int manager_add_job_by_name(Manager *m, JobType type, const char *name, JobMode mode, Set *affect...`
  - `manager_add_job_by_name_and_warn` (function, line 2238) `int manager_add_job_by_name_and_warn(Manager *m, JobType type, const char *name, JobMode mode, Se...`
  - `manager_propagate_reload` (function, line 2254) `int manager_propagate_reload(Manager *m, Unit *unit, JobMode mode, sd_bus_error *e)`
  - `manager_get_job` (function, line 2294) `Job *manager_get_job(Manager *m, uint32_t id)`
  - `manager_get_unit` (function, line 2300) `Unit *manager_get_unit(Manager *m, const char *name)`
  - `manager_dispatch_target_deps_queue` (function, line 2307) `static int manager_dispatch_target_deps_queue(Manager *m)`
  - `FOREACH_ARRAY` (function, line 2328) `FOREACH_ARRAY(i, targets, n_targets)`
  - `manager_dispatch_load_queue` (function, line 2338) `unsigned manager_dispatch_load_queue(Manager *m)`
  - `manager_unit_cache_should_retry_load` (function, line 2369) `bool manager_unit_cache_should_retry_load(Unit *u)`
  - `manager_load_unit_prepare` (function, line 2387) `int manager_load_unit_prepare(
                Manager *m,
                const char *name,
    ...`
  - `manager_load_unit` (function, line 2469) `int manager_load_unit(
                Manager *m,
                const char *name,
            ...`
  - `manager_load_startable_unit_or_warn` (function, line 2492) `int manager_load_startable_unit_or_warn(
                Manager *m,
                const char *...`
  - `manager_clear_jobs` (function, line 2518) `void manager_clear_jobs(Manager *m)`
  - `manager_unwatch_pidref` (function, line 2528) `void manager_unwatch_pidref(Manager *m, const PidRef *pid)`
  - `manager_dispatch_run_queue` (function, line 2542) `static int manager_dispatch_run_queue(sd_event_source *source, void *userdata)`
  - `manager_trigger_run_queue` (function, line 2564) `void manager_trigger_run_queue(Manager *m)`
  - `manager_dispatch_dbus_queue` (function, line 2576) `static unsigned manager_dispatch_dbus_queue(Manager *m)`
  - `manager_process_barrier_fd` (function, line 2651) `static bool manager_process_barrier_fd(char * const *tags, FDSet *fds)`
  - `manager_invoke_notify_message` (function, line 2667) `static void manager_invoke_notify_message(
                Manager *m,
                Unit *u,
 ...`
  - `manager_get_units_for_pidref` (function, line 2698) `static int manager_get_units_for_pidref(Manager *m, const PidRef *pidref, Unit ***ret_units)`
  - `manager_dispatch_notify_fd` (function, line 2751) `static int manager_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `manager_invoke_sigchld_event` (function, line 2807) `static void manager_invoke_sigchld_event(
                Manager *m,
                Unit *u,
  ...`
  - `manager_dispatch_sigchld` (function, line 2828) `static int manager_dispatch_sigchld(sd_event_source *source, void *userdata)`
  - `manager_start_special` (function, line 2909) `static void manager_start_special(Manager *m, const char *name, JobMode mode)`
  - `manager_handle_ctrl_alt_del` (function, line 2924) `static void manager_handle_ctrl_alt_del(Manager *m)`
  - `manager_dispatch_signal_fd` (function, line 2942) `static int manager_dispatch_signal_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `manager_dispatch_time_change_fd` (function, line 3189) `static int manager_dispatch_time_change_fd(sd_event_source *source, int fd, uint32_t revents, voi...`
  - `manager_dispatch_timezone_change` (function, line 3207) `static int manager_dispatch_timezone_change(
                sd_event_source *source,
           ...`
  - `manager_dispatch_idle_pipe_fd` (function, line 3237) `static int manager_dispatch_idle_pipe_fd(sd_event_source *source, int fd, uint32_t revents, void ...`
  - `manager_dispatch_jobs_in_progress` (function, line 3256) `static int manager_dispatch_jobs_in_progress(sd_event_source *source, usec_t usec, void *userdata)`
  - `manager_loop` (function, line 3271) `int manager_loop(Manager *m)`
  - `manager_load_unit_from_dbus_path` (function, line 3337) `int manager_load_unit_from_dbus_path(Manager *m, const char *s, sd_bus_error *e, Unit **_u)`
  - `manager_get_job_from_dbus_path` (function, line 3383) `int manager_get_job_from_dbus_path(Manager *m, const char *s, Job **_j)`
  - `manager_send_unit_audit` (function, line 3410) `void manager_send_unit_audit(Manager *m, Unit *u, int type, bool success)`
  - `manager_send_unit_plymouth` (function, line 3449) `void manager_send_unit_plymouth(Manager *m, Unit *u)`
  - `manager_send_unit_supervisor` (function, line 3480) `void manager_send_unit_supervisor(Manager *m, Unit *u, bool active)`
  - `manager_get_watchdog` (function, line 3501) `usec_t manager_get_watchdog(Manager *m, WatchdogType t)`
  - `manager_set_watchdog` (function, line 3513) `void manager_set_watchdog(Manager *m, WatchdogType t, usec_t timeout)`
  - `manager_override_watchdog` (function, line 3530) `void manager_override_watchdog(Manager *m, WatchdogType t, usec_t timeout)`
  - `manager_set_watchdog_pretimeout_governor` (function, line 3547) `int manager_set_watchdog_pretimeout_governor(Manager *m, const char *governor)`
  - `manager_override_watchdog_pretimeout_governor` (function, line 3570) `int manager_override_watchdog_pretimeout_governor(Manager *m, const char *governor)`
  - `manager_reload` (function, line 3593) `int manager_reload(Manager *m)`
  - `manager_reset_failed` (function, line 3682) `void manager_reset_failed(Manager *m)`
  - `manager_unit_inactive_or_pending` (function, line 3693) `bool manager_unit_inactive_or_pending(Manager *m, const char *name)`
  - `log_taint_string` (function, line 3707) `static void log_taint_string(Manager *m)`
  - `manager_notify_finished` (function, line 3725) `static void manager_notify_finished(Manager *m)`
  - `manager_send_ready_on_basic_target` (function, line 3816) `static void manager_send_ready_on_basic_target(Manager *m)`
  - `manager_send_ready_on_idle` (function, line 3835) `static void manager_send_ready_on_idle(Manager *m)`
  - `manager_check_basic_target` (function, line 3857) `static void manager_check_basic_target(Manager *m)`
  - `manager_check_finished` (function, line 3877) `void manager_check_finished(Manager *m)`
  - `manager_send_reloading` (function, line 3928) `void manager_send_reloading(Manager *m)`
  - `generator_path_any` (function, line 3938) `static bool generator_path_any(char * const *paths)`
  - `STRV_FOREACH` (function, line 3942) `STRV_FOREACH(i, paths)`
  - `manager_run_environment_generators` (function, line 3952) `static int manager_run_environment_generators(Manager *m)`
  - `build_generator_environment` (function, line 3988) `static int build_generator_environment(Manager *m, char ***ret)`
  - `manager_execute_generators` (function, line 4063) `static int manager_execute_generators(Manager *m, char * const *paths, bool remount_ro)`
  - `manager_run_generators` (function, line 4104) `static int manager_run_generators(Manager *m)`
  - `manager_transient_environment_add` (function, line 4172) `int manager_transient_environment_add(Manager *m, char **plus)`
  - `manager_client_environment_modify` (function, line 4189) `int manager_client_environment_modify(
                Manager *m,
                char **minus,
...`
  - `manager_get_effective_environment` (function, line 4233) `int manager_get_effective_environment(Manager *m, char ***ret)`
  - `manager_set_unit_defaults` (function, line 4247) `int manager_set_unit_defaults(Manager *m, const UnitDefaults *defaults)`
  - `manager_recheck_dbus` (function, line 4311) `void manager_recheck_dbus(Manager *m)`
  - `manager_journal_is_running` (function, line 4335) `static bool manager_journal_is_running(Manager *m)`
  - `disable_printk_ratelimit` (function, line 4364) `void disable_printk_ratelimit(void)`
  - `manager_recheck_journal` (function, line 4377) `void manager_recheck_journal(Manager *m)`
  - `manager_get_show_status` (function, line 4396) `static ShowStatus manager_get_show_status(Manager *m)`
  - `manager_get_show_status_on` (function, line 4408) `bool manager_get_show_status_on(Manager *m)`
  - `set_show_status_marker` (function, line 4414) `static void set_show_status_marker(bool b)`
  - `manager_set_show_status` (function, line 4421) `void manager_set_show_status(Manager *m, ShowStatus mode, const char *reason)`
  - `manager_override_show_status` (function, line 4447) `void manager_override_show_status(Manager *m, ShowStatus mode, const char *reason)`
  - `manager_get_confirm_spawn` (function, line 4470) `const char* manager_get_confirm_spawn(Manager *m)`
  - `manager_set_first_boot` (function, line 4515) `void manager_set_first_boot(Manager *m, bool b)`
  - `manager_disable_confirm_spawn` (function, line 4531) `void manager_disable_confirm_spawn(void)`
  - `manager_should_show_status` (function, line 4535) `static bool manager_should_show_status(Manager *m, StatusType type)`
  - `manager_status_printf` (function, line 4557) `void manager_status_printf(Manager *m, StatusType type, const char *status, const char *format, ...)`
  - `manager_get_units_needing_mounts_for` (function, line 4575) `Set* manager_get_units_needing_mounts_for(Manager *m, const char *path, UnitMountDependencyType t)`
  - `manager_update_failed_units` (function, line 4586) `int manager_update_failed_units(Manager *m, Unit *u, bool failed)`
  - `manager_state` (function, line 4608) `ManagerState manager_state(Manager *m)`
  - `manager_unref_uid_internal` (function, line 4646) `static void manager_unref_uid_internal(
                Hashmap *uid_refs,
                uid_t ...`
  - `manager_unref_uid` (function, line 4693) `void manager_unref_uid(Manager *m, uid_t uid, bool destroy_now)`
  - `manager_unref_gid` (function, line 4697) `void manager_unref_gid(Manager *m, gid_t gid, bool destroy_now)`
  - `manager_ref_uid_internal` (function, line 4701) `static int manager_ref_uid_internal(
                Hashmap **uid_refs,
                uid_t ui...`
  - `manager_ref_uid` (function, line 4739) `int manager_ref_uid(Manager *m, uid_t uid, bool clean_ipc)`
  - `manager_ref_gid` (function, line 4743) `int manager_ref_gid(Manager *m, gid_t gid, bool clean_ipc)`
  - `manager_vacuum_uid_refs_internal` (function, line 4747) `static void manager_vacuum_uid_refs_internal(
                Hashmap *uid_refs,
                ...`
  - `HASHMAP_FOREACH_KEY` (function, line 4755) `HASHMAP_FOREACH_KEY(p, k, uid_refs)`
  - `manager_vacuum_uid_refs` (function, line 4777) `static void manager_vacuum_uid_refs(Manager *m)`
  - `manager_vacuum_gid_refs` (function, line 4781) `static void manager_vacuum_gid_refs(Manager *m)`
  - `manager_vacuum` (function, line 4785) `static void manager_vacuum(Manager *m)`
  - `manager_dispatch_user_lookup_fd` (function, line 4799) `static int manager_dispatch_user_lookup_fd(sd_event_source *source, int fd, uint32_t revents, voi...`
  - `manager_dispatch_handoff_timestamp_fd` (function, line 4860) `static int manager_dispatch_handoff_timestamp_fd(sd_event_source *source, int fd, uint32_t revent...`
  - `FOREACH_ARRAY` (function, line 4919) `FOREACH_ARRAY(u, units, n_units)`
  - `manager_dispatch_pidref_transport_fd` (function, line 4929) `static int manager_dispatch_pidref_transport_fd(sd_event_source *source, int fd, uint32_t revents...`
  - `CMSG_FOREACH` (function, line 4975) `CMSG_FOREACH(cmsg, &msghdr)`
  - `manager_ref_console` (function, line 5065) `void manager_ref_console(Manager *m)`
  - `manager_unref_console` (function, line 5071) `void manager_unref_console(Manager *m)`
  - `manager_override_log_level` (function, line 5080) `void manager_override_log_level(Manager *m, int level)`
  - `manager_restore_original_log_level` (function, line 5095) `void manager_restore_original_log_level(Manager *m)`
  - `manager_override_log_target` (function, line 5109) `void manager_override_log_target(Manager *m, LogTarget target)`
  - `manager_restore_original_log_target` (function, line 5121) `void manager_restore_original_log_target(Manager *m)`
  - `manager_timestamp_initrd_mangle` (function, line 5133) `ManagerTimestamp manager_timestamp_initrd_mangle(ManagerTimestamp s)`
  - `manager_allocate_idle_pipe` (function, line 5141) `int manager_allocate_idle_pipe(Manager *m)`
  - `unit_defaults_init` (function, line 5170) `void unit_defaults_init(UnitDefaults *defaults, RuntimeScope scope)`
  - `unit_defaults_done` (function, line 5202) `void unit_defaults_done(UnitDefaults *defaults)`
  - `manager_get_executor_log_target` (function, line 5209) `LogTarget manager_get_executor_log_target(Manager *m)`
  - `manager_log_caller` (function, line 5219) `void manager_log_caller(Manager *manager, PidRef *caller, const char *method)`
  - `unit_status_string` (function, line 238) `* second argument to unit_status_string(). */ const char *ident = unit_status_string(j->unit, NULL);`
  - `EINVAL` (function, line 500) `* EINVAL (newer), so ignore that. */ if (reboot(RB_DISABLE_CAD) < 0 && !IN_SET(errno, EPERM, EINVAL)) log_warning_errno(errno, "Failed to enable ctrl-alt-del handling, ignoring: %m");`
  - `not` (function, line 531) `* but musl does not (SIGRTMAX is SIGRTMIN+29). */ assert_se(sigemptyset(&mask) == 0);`
  - `wanted` (function, line 2865) `* pidfd here any more even if we wanted (since the process just exited). */ PidRef pidref = PIDREF_MAKE_FROM_PID(si.si_pid);`
  - `determine` (function, line 3999) `* determine (but a bit harder for generator scripts to determine), as environment variables. */ nl = strv_copy(m->transient_environment);`
  - `results` (function, line 4013) `* same results (hopefully). */ r = strv_env_assign(&nl, "SYSTEMD_IN_INITRD", one_zero(in_initrd()));`
  - `kernel` (function, line 4954) `* * SO_PASSPIDFD may not be supported by the kernel (it is supported since v6.5) so we fall back to * using parent PID from ucreds and accept some raciness. */ n = recvmsg_safe(m->pidref_transport_fds`
  - `MANAGER_SOCKET_RCVBUF_SIZE` (macro, line 101) `#define MANAGER_SOCKET_RCVBUF_SIZE`
  - `JOBS_IN_PROGRESS_WAIT_USEC` (macro, line 104) `#define JOBS_IN_PROGRESS_WAIT_USEC`
  - `JOBS_IN_PROGRESS_QUIET_WAIT_USEC` (macro, line 105) `#define JOBS_IN_PROGRESS_QUIET_WAIT_USEC`
  - `JOBS_IN_PROGRESS_PERIOD_USEC` (macro, line 106) `#define JOBS_IN_PROGRESS_PERIOD_USEC`
  - `JOBS_IN_PROGRESS_PERIOD_DIVISOR` (macro, line 107) `#define JOBS_IN_PROGRESS_PERIOD_DIVISOR`
  - `MANAGER_BUS_BUSY_THRESHOLD` (macro, line 111) `#define MANAGER_BUS_BUSY_THRESHOLD`
  - `MANAGER_BUS_MESSAGE_BUDGET` (macro, line 114) `#define MANAGER_BUS_MESSAGE_BUDGET`
  - `DEFAULT_TASKS_MAX` (macro, line 116) `#define DEFAULT_TASKS_MAX`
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
  - `manager_default_timeout_abort_usec` (function, line 498) `static inline usec_t manager_default_timeout_abort_usec(Manager *m)`
  - `manager_default_timeout` (function, line 517) `usec_t manager_default_timeout(RuntimeScope scope);`
  - `manager_new` (function, line 519) `int manager_new(RuntimeScope scope, ManagerTestRunFlags test_run_flags, Manager **ret);`
  - `manager_free` (function, line 520) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 523) `int manager_startup(Manager *m, FILE *serialization, FDSet *fds, const char *root);`
  - `manager_get_job` (function, line 525) `Job *manager_get_job(Manager *m, uint32_t id);`
  - `manager_get_unit` (function, line 526) `Unit *manager_get_unit(Manager *m, const char *name);`
  - `manager_get_job_from_dbus_path` (function, line 528) `int manager_get_job_from_dbus_path(Manager *m, const char *s, Job **_j);`
  - `manager_unit_cache_should_retry_load` (function, line 530) `bool manager_unit_cache_should_retry_load(Unit *u);`
  - `manager_load_unit_prepare` (function, line 531) `int manager_load_unit_prepare(Manager *m, const char *name, const char *path, sd_bus_error *e, Unit **ret);`
  - `manager_load_unit` (function, line 532) `int manager_load_unit(Manager *m, const char *name, const char *path, sd_bus_error *e, Unit **ret);`
  - `manager_load_startable_unit_or_warn` (function, line 533) `int manager_load_startable_unit_or_warn(Manager *m, const char *name, const char *path, Unit **ret);`
  - `manager_load_unit_from_dbus_path` (function, line 534) `int manager_load_unit_from_dbus_path(Manager *m, const char *s, sd_bus_error *e, Unit **_u);`
  - `manager_add_job_full` (function, line 536) `int manager_add_job_full( Manager *m, JobType type, Unit *unit, JobMode mode, TransactionAddFlags extra_flags, Set *affected_jobs, sd_bus_error *reterr_error, Job **ret);`
  - `manager_add_job` (function, line 545) `int manager_add_job( Manager *m, JobType type, Unit *unit, JobMode mode, sd_bus_error *reterr_error, Job **ret);`
  - `manager_add_job_by_name` (function, line 553) `int manager_add_job_by_name(Manager *m, JobType type, const char *name, JobMode mode, Set *affected_jobs, sd_bus_error *e, Job **ret);`
  - `manager_add_job_by_name_and_warn` (function, line 554) `int manager_add_job_by_name_and_warn(Manager *m, JobType type, const char *name, JobMode mode, Set *affected_jobs, Job **ret);`
  - `manager_propagate_reload` (function, line 555) `int manager_propagate_reload(Manager *m, Unit *unit, JobMode mode, sd_bus_error *e);`
  - `manager_clear_jobs` (function, line 557) `void manager_clear_jobs(Manager *m);`
  - `manager_unwatch_pidref` (function, line 559) `void manager_unwatch_pidref(Manager *m, const PidRef *pid);`
  - `manager_dispatch_load_queue` (function, line 561) `unsigned manager_dispatch_load_queue(Manager *m);`
  - `manager_setup_memory_pressure_event_source` (function, line 563) `int manager_setup_memory_pressure_event_source(Manager *m);`
  - `manager_default_environment` (function, line 565) `int manager_default_environment(Manager *m);`
  - `manager_transient_environment_add` (function, line 566) `int manager_transient_environment_add(Manager *m, char **plus);`
  - `manager_client_environment_modify` (function, line 567) `int manager_client_environment_modify(Manager *m, char **minus, char **plus);`
  - `manager_get_effective_environment` (function, line 568) `int manager_get_effective_environment(Manager *m, char ***ret);`
  - `manager_set_unit_defaults` (function, line 570) `int manager_set_unit_defaults(Manager *m, const UnitDefaults *defaults);`
  - `manager_trigger_run_queue` (function, line 572) `void manager_trigger_run_queue(Manager *m);`
  - `manager_loop` (function, line 574) `int manager_loop(Manager *m);`
  - `manager_reload` (function, line 576) `int manager_reload(Manager *m);`
  - `manager_reloading_start` (function, line 577) `Manager* manager_reloading_start(Manager *m);`
  - `manager_reloading_stopp` (function, line 578) `void manager_reloading_stopp(Manager **m);`
  - `manager_reset_failed` (function, line 580) `void manager_reset_failed(Manager *m);`
  - `manager_send_unit_audit` (function, line 582) `void manager_send_unit_audit(Manager *m, Unit *u, int type, bool success);`
  - `manager_send_unit_plymouth` (function, line 583) `void manager_send_unit_plymouth(Manager *m, Unit *u);`
  - `manager_send_unit_supervisor` (function, line 584) `void manager_send_unit_supervisor(Manager *m, Unit *u, bool active);`
  - `manager_unit_inactive_or_pending` (function, line 586) `bool manager_unit_inactive_or_pending(Manager *m, const char *name);`
  - `manager_check_finished` (function, line 588) `void manager_check_finished(Manager *m);`
  - `manager_send_reloading` (function, line 589) `void manager_send_reloading(Manager *m);`
  - `disable_printk_ratelimit` (function, line 591) `void disable_printk_ratelimit(void);`
  - `manager_recheck_dbus` (function, line 592) `void manager_recheck_dbus(Manager *m);`
  - `manager_recheck_journal` (function, line 593) `void manager_recheck_journal(Manager *m);`
  - `manager_get_show_status_on` (function, line 595) `bool manager_get_show_status_on(Manager *m);`
  - `manager_set_show_status` (function, line 596) `void manager_set_show_status(Manager *m, ShowStatus mode, const char *reason);`
  - `manager_override_show_status` (function, line 597) `void manager_override_show_status(Manager *m, ShowStatus mode, const char *reason);`
  - `manager_set_first_boot` (function, line 599) `void manager_set_first_boot(Manager *m, bool b);`
  - `manager_set_switching_root` (function, line 600) `void manager_set_switching_root(Manager *m, bool switching_root);`
  - `manager_get_progress` (function, line 602) `double manager_get_progress(Manager *m);`
  - `manager_status_printf` (function, line 604) `void manager_status_printf(Manager *m, StatusType type, const char *status, const char *format, ...) _printf_(4,5);`
  - `manager_get_units_needing_mounts_for` (function, line 606) `Set* manager_get_units_needing_mounts_for(Manager *m, const char *path, UnitMountDependencyType t);`
  - `manager_update_failed_units` (function, line 610) `int manager_update_failed_units(Manager *m, Unit *u, bool failed);`
  - `manager_unref_uid` (function, line 612) `void manager_unref_uid(Manager *m, uid_t uid, bool destroy_now);`
  - `manager_ref_uid` (function, line 613) `int manager_ref_uid(Manager *m, uid_t uid, bool clean_ipc);`
  - `manager_unref_gid` (function, line 615) `void manager_unref_gid(Manager *m, gid_t gid, bool destroy_now);`
  - `manager_ref_gid` (function, line 616) `int manager_ref_gid(Manager *m, gid_t gid, bool clean_ipc);`
  - `manager_ref_console` (function, line 618) `void manager_ref_console(Manager *m);`
  - `manager_unref_console` (function, line 619) `void manager_unref_console(Manager *m);`
  - `manager_override_log_level` (function, line 621) `void manager_override_log_level(Manager *m, int level);`
  - `manager_restore_original_log_level` (function, line 622) `void manager_restore_original_log_level(Manager *m);`
  - `manager_override_log_target` (function, line 624) `void manager_override_log_target(Manager *m, LogTarget target);`
  - `manager_restore_original_log_target` (function, line 625) `void manager_restore_original_log_target(Manager *m);`
  - `manager_get_confirm_spawn` (function, line 627) `const char* manager_get_confirm_spawn(Manager *m);`
  - `manager_disable_confirm_spawn` (function, line 628) `void manager_disable_confirm_spawn(void);`
  - `manager_get_watchdog` (function, line 637) `usec_t manager_get_watchdog(Manager *m, WatchdogType t);`
  - `manager_set_watchdog` (function, line 638) `void manager_set_watchdog(Manager *m, WatchdogType t, usec_t timeout);`
  - `manager_override_watchdog` (function, line 639) `void manager_override_watchdog(Manager *m, WatchdogType t, usec_t timeout);`
  - `manager_set_watchdog_pretimeout_governor` (function, line 640) `int manager_set_watchdog_pretimeout_governor(Manager *m, const char *governor);`
  - `manager_override_watchdog_pretimeout_governor` (function, line 641) `int manager_override_watchdog_pretimeout_governor(Manager *m, const char *governor);`
  - `manager_log_caller` (function, line 645) `void manager_log_caller(Manager *manager, PidRef *caller, const char *method);`
  - `manager_allocate_idle_pipe` (function, line 647) `int manager_allocate_idle_pipe(Manager *m);`
  - `unit_defaults_init` (function, line 649) `void unit_defaults_init(UnitDefaults *defaults, RuntimeScope scope);`
  - `unit_defaults_done` (function, line 650) `void unit_defaults_done(UnitDefaults *defaults);`
  - `MANAGER_MAX_NAMES` (macro, line 18) `#define MANAGER_MAX_NAMES`
  - `MANAGER_IS_SYSTEM` (macro, line 503) `#define MANAGER_IS_SYSTEM(m)`
  - `MANAGER_IS_USER` (macro, line 504) `#define MANAGER_IS_USER(m)`
  - `MANAGER_IS_RELOADING` (macro, line 506) `#define MANAGER_IS_RELOADING(m)`
  - `MANAGER_IS_FINISHED` (macro, line 508) `#define MANAGER_IS_FINISHED(m)`
  - `MANAGER_IS_RUNNING` (macro, line 511) `#define MANAGER_IS_RUNNING(m)`
  - `MANAGER_IS_SWITCHING_ROOT` (macro, line 513) `#define MANAGER_IS_SWITCHING_ROOT(m)`
  - `MANAGER_IS_TEST_RUN` (macro, line 515) `#define MANAGER_IS_TEST_RUN(m)`
- Depends on: `src/basic/log.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/show-status.h`, `src/core/unit.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/common-signal.h`, `src/systemd/sd-event.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/core/automount.c`, `src/core/bpf-firewall.c`, `src/core/bpf-restrict-fs.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/dynamic-user.c`, `src/core/emergency-action.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/fuzz-manager-serialize.c`, `src/core/fuzz-unit-file.c`, `src/core/job.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit-printf.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/core/varlink-metrics.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-cgroup-mask.c`, `src/test/test-engine.c`, `src/test/test-execute.c`, `src/test/test-load-fragment.c`, `src/test/test-path.c`, `src/test/test-sched-prio.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-name.c`, `src/test/test-unit-serialize.c`, `src/test/test-watch-pid.c`

## src/core/mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MOUNT_STATE_WITH_PROCESS` (function, line 71) `static bool MOUNT_STATE_WITH_PROCESS(MountState state)`
  - `get_mount_parameters_fragment` (function, line 84) `static MountParameters* get_mount_parameters_fragment(Mount *m)`
  - `get_mount_parameters` (function, line 93) `static MountParameters* get_mount_parameters(Mount *m)`
  - `mount_is_network` (function, line 102) `static bool mount_is_network(const MountParameters *p)`
  - `mount_is_nofail` (function, line 114) `static bool mount_is_nofail(const Mount *m)`
  - `mount_is_loop` (function, line 123) `static bool mount_is_loop(const MountParameters *p)`
  - `mount_is_bind` (function, line 132) `static bool mount_is_bind(const MountParameters *p)`
  - `mount_is_bound_to_device` (function, line 137) `static int mount_is_bound_to_device(Mount *m)`
  - `mount_propagate_stop` (function, line 165) `static bool mount_propagate_stop(Mount *m)`
  - `mount_init` (function, line 182) `static void mount_init(Unit *u)`
  - `mount_arm_timer` (function, line 206) `static int mount_arm_timer(Mount *m, bool relative, usec_t usec)`
  - `mount_unwatch_control_pid` (function, line 212) `static void mount_unwatch_control_pid(Mount *m)`
  - `mount_parameters_done` (function, line 217) `static void mount_parameters_done(MountParameters *p)`
  - `mount_done` (function, line 225) `static void mount_done(Unit *u)`
  - `mount_add_mount_dependencies` (function, line 243) `static int mount_add_mount_dependencies(Mount *m)`
  - `SET_FOREACH` (function, line 280) `SET_FOREACH(other, s)`
  - `mount_add_device_dependencies` (function, line 313) `static int mount_add_device_dependencies(Mount *m)`
  - `mount_is_extrinsic` (function, line 388) `static bool mount_is_extrinsic(Unit *u)`
  - `mount_add_default_ordering_dependencies` (function, line 408) `static int mount_add_default_ordering_dependencies(Mount *m, MountParameters *p, UnitDependencyMa...`
  - `mount_add_default_network_dependencies` (function, line 467) `static int mount_add_default_network_dependencies(Mount *m, MountParameters *p, UnitDependencyMas...`
  - `mount_add_default_dependencies` (function, line 492) `static int mount_add_default_dependencies(Mount *m)`
  - `mount_verify` (function, line 526) `static int mount_verify(Mount *m)`
  - `mount_add_non_exec_dependencies` (function, line 559) `static int mount_add_non_exec_dependencies(Mount *m)`
  - `mount_add_extras` (function, line 590) `static int mount_add_extras(Mount *m)`
  - `mount_load_root_mount` (function, line 641) `static void mount_load_root_mount(Unit *u)`
  - `mount_load` (function, line 658) `static int mount_load(Unit *u)`
  - `mount_set_state` (function, line 686) `static void mount_set_state(Mount *m, MountState state)`
  - `mount_coldplug` (function, line 710) `static int mount_coldplug(Unit *u)`
  - `mount_catchup` (function, line 739) `static void mount_catchup(Unit *u)`
  - `mount_dump` (function, line 774) `static void mount_dump(Unit *u, FILE *f, const char *prefix)`
  - `mount_exec_flags` (function, line 840) `static ExecFlags mount_exec_flags(MountState state)`
  - `mount_spawn` (function, line 851) `static int mount_spawn(Mount *m, ExecCommand *c, ExecFlags flags, PidRef *ret_pid)`
  - `mount_enter_dead` (function, line 893) `static void mount_enter_dead(Mount *m, MountResult f, bool flush_result)`
  - `mount_enter_mounted` (function, line 915) `static void mount_enter_mounted(Mount *m, MountResult f)`
  - `mount_enter_dead_or_mounted` (function, line 932) `static void mount_enter_dead_or_mounted(Mount *m, MountResult f, bool flush_result)`
  - `state_to_kill_operation` (function, line 948) `static int state_to_kill_operation(MountState state)`
  - `mount_enter_signal` (function, line 966) `static void mount_enter_signal(Mount *m, MountState state, MountResult f)`
  - `mount_set_umount_command` (function, line 1003) `static int mount_set_umount_command(Mount *m, ExecCommand *c)`
  - `mount_enter_unmounting` (function, line 1028) `static void mount_enter_unmounting(Mount *m)`
  - `mount_apply_graceful_options` (function, line 1064) `static int mount_apply_graceful_options(Mount *m, const MountParameters *p, char **opts)`
  - `STRV_FOREACH` (function, line 1082) `STRV_FOREACH(o, graceful)`
  - `mount_set_mount_command` (function, line 1112) `static int mount_set_mount_command(Mount *m, ExecCommand *c, const MountParameters *p, bool remount)`
  - `mount_enter_mounting` (function, line 1163) `static void mount_enter_mounting(Mount *m)`
  - `STRV_FOREACH` (function, line 1223) `else
                        STRV_FOREACH(d, dirs)`
  - `mount_set_reload_result` (function, line 1275) `static void mount_set_reload_result(Mount *m, MountResult result)`
  - `mount_enter_remounting` (function, line 1285) `static void mount_enter_remounting(Mount *m)`
  - `mount_cycle_clear` (function, line 1323) `static void mount_cycle_clear(Mount *m)`
  - `mount_start` (function, line 1336) `static int mount_start(Unit *u)`
  - `mount_stop` (function, line 1352) `static int mount_stop(Unit *u)`
  - `mount_reload` (function, line 1396) `static int mount_reload(Unit *u)`
  - `mount_can_reload` (function, line 1406) `static bool mount_can_reload(Unit *u)`
  - `mount_serialize` (function, line 1412) `static int mount_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `mount_deserialize_item` (function, line 1430) `static int mount_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `mount_active_state` (function, line 1492) `static UnitActiveState mount_active_state(Unit *u)`
  - `mount_sub_state_to_string` (function, line 1498) `static const char *mount_sub_state_to_string(Unit *u)`
  - `mount_may_gc` (function, line 1504) `static bool mount_may_gc(Unit *u)`
  - `mount_sigchld_event` (function, line 1513) `static void mount_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `mount_dispatch_timer` (function, line 1647) `static int mount_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `update_parameters_proc_self_mountinfo` (function, line 1722) `static int update_parameters_proc_self_mountinfo(
                Mount *m,
                const...`
  - `mount_setup_new_unit` (function, line 1750) `static int mount_setup_new_unit(
                Manager *m,
                const char *name,
  ...`
  - `mount_setup_existing_unit` (function, line 1801) `static int mount_setup_existing_unit(
                Unit *u,
                const char *what,
...`
  - `mount_setup_unit` (function, line 1869) `static int mount_setup_unit(
                Manager *m,
                const char *what,
      ...`
  - `mount_load_proc_self_mountinfo` (function, line 1931) `static int mount_load_proc_self_mountinfo(Manager *m, bool set_flags)`
  - `mount_shutdown` (function, line 1974) `static void mount_shutdown(Manager *m)`
  - `mount_handoff_timestamp` (function, line 1985) `static void mount_handoff_timestamp(
                Unit *u,
                const struct ucred ...`
  - `mount_get_timeout` (function, line 2001) `static int mount_get_timeout(Unit *u, usec_t *timeout)`
  - `mount_enumerate_perpetual` (function, line 2019) `static void mount_enumerate_perpetual(Manager *m)`
  - `mount_is_mounted` (function, line 2045) `static bool mount_is_mounted(Mount *m)`
  - `mount_on_ratelimit_expire` (function, line 2051) `static int mount_on_ratelimit_expire(sd_event_source *s, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 2056) `HASHMAP_FOREACH(j, m->jobs)`
  - `mount_enumerate` (function, line 2071) `static void mount_enumerate(Manager *m)`
  - `drain_libmount` (function, line 2163) `static int drain_libmount(Manager *m)`
  - `mount_process_proc_self_mountinfo` (function, line 2194) `static int mount_process_proc_self_mountinfo(Manager *m)`
  - `LIST_FOREACH` (function, line 2217) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_MOUNT])`
  - `SET_FOREACH` (function, line 2297) `SET_FOREACH(what, gone)`
  - `mount_dispatch_io` (function, line 2312) `static int mount_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `mount_reset_failed` (function, line 2321) `static void mount_reset_failed(Unit *u)`
  - `mount_control_pid` (function, line 2334) `static PidRef* mount_control_pid(Unit *u)`
  - `mount_clean` (function, line 2338) `static int mount_clean(Unit *u, ExecCleanMask mask)`
  - `mount_can_clean` (function, line 2382) `static int mount_can_clean(Unit *u, ExecCleanMask *ret)`
  - `mount_test_startable` (function, line 2388) `static int mount_test_startable(Unit *u)`
  - `mount_supported` (function, line 2408) `static bool mount_supported(void)`
  - `mount_subsystem_ratelimited` (function, line 2412) `static int mount_subsystem_ratelimited(Manager *m)`
  - `mount_get_where_escaped` (function, line 2421) `char* mount_get_where_escaped(const Mount *m)`
  - `mount_get_what_escaped` (function, line 2430) `char* mount_get_what_escaped(const Mount *m)`
  - `mount_get_options_escaped` (function, line 2445) `char* mount_get_options_escaped(const Mount *m)`
  - `mount_get_fstype` (function, line 2460) `const char* mount_get_fstype(const Mount *m)`
  - `mount` (function, line 1526) `* the mount() or umount() syscalls, and thus we should see the changes to the proc file before we * process the waitid() for the /usr/bin/(u)mount processes. However, this is unfortunately racy: we * `
  - `result` (function, line 2238) `* Also explicitly override the result (see the comment in mount_sigchld_event()), * but more aggressively here since the state change is extrinsic. */ mount_cycle_clear(mount);`
  - `RETRY_UMOUNT_MAX` (macro, line 45) `#define RETRY_UMOUNT_MAX`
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
  - `mount_fd_event` (function, line 95) `void mount_fd_event(Manager *m, int events);`
  - `mount_get_where_escaped` (function, line 97) `char* mount_get_where_escaped(const Mount *m);`
  - `mount_get_what_escaped` (function, line 98) `char* mount_get_what_escaped(const Mount *m);`
  - `mount_get_options_escaped` (function, line 99) `char* mount_get_options_escaped(const Mount *m);`
  - `mount_get_fstype` (function, line 100) `const char* mount_get_fstype(const Mount *m);`
  - `mount_vtable` (variable, line 93) `extern const UnitVTable mount_vtable;`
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
  - `mount_entry_path` (function, line 315) `static const char* mount_entry_path(const MountEntry *p)`
  - `mount_entry_unprefixed_path` (function, line 324) `static const char* mount_entry_unprefixed_path(const MountEntry *p)`
  - `mount_entry_consume_prefix` (function, line 332) `static void mount_entry_consume_prefix(MountEntry *p, char *new_path)`
  - `mount_entry_read_only` (function, line 347) `static bool mount_entry_read_only(const MountEntry *p)`
  - `mount_entry_noexec` (function, line 353) `static bool mount_entry_noexec(const MountEntry *p)`
  - `mount_entry_exec` (function, line 359) `static bool mount_entry_exec(const MountEntry *p)`
  - `mount_entry_source` (function, line 365) `static const char* mount_entry_source(const MountEntry *p)`
  - `mount_entry_options` (function, line 371) `static const char* mount_entry_options(const MountEntry *p)`
  - `mount_entry_done` (function, line 377) `static void mount_entry_done(MountEntry *p)`
  - `mount_list_done` (function, line 388) `static void mount_list_done(MountList *ml)`
  - `mount_list_extend` (function, line 398) `static MountEntry* mount_list_extend(MountList *ml)`
  - `append_access_mounts` (function, line 407) `static int append_access_mounts(MountList *ml, char **strv, MountMode mode, bool forcibly_require...`
  - `STRV_FOREACH` (function, line 412) `STRV_FOREACH(i, strv)`
  - `append_empty_dir_mounts` (function, line 444) `static int append_empty_dir_mounts(MountList *ml, char **strv)`
  - `STRV_FOREACH` (function, line 450) `STRV_FOREACH(i, strv)`
  - `append_bind_mounts` (function, line 468) `static int append_bind_mounts(MountList *ml, const BindMount *binds, size_t n)`
  - `FOREACH_ARRAY` (function, line 472) `FOREACH_ARRAY(b, binds, n)`
  - `append_mount_images` (function, line 495) `static int append_mount_images(MountList *ml, const MountImage *mount_images, size_t n)`
  - `FOREACH_ARRAY` (function, line 501) `FOREACH_ARRAY(m, mount_images, n)`
  - `append_extensions` (function, line 525) `static int append_extensions(
                MountList *ml,
                const char *root,
  ...`
  - `append_tmpfs_mounts` (function, line 714) `static int append_tmpfs_mounts(MountList *ml, const TemporaryFileSystem *tmpfs, size_t n)`
  - `FOREACH_ARRAY` (function, line 718) `FOREACH_ARRAY(t, tmpfs, n)`
  - `append_private_tmp_one` (function, line 754) `static int append_private_tmp_one(
                MountList *ml,
                PrivateTmp mode...`
  - `append_private_tmp` (function, line 794) `static int append_private_tmp(MountList *ml, const NamespaceParameters *p)`
  - `append_static_mounts` (function, line 862) `static int append_static_mounts(MountList *ml, const MountEntry *mounts, size_t n, bool ignore_pr...`
  - `FOREACH_ARRAY` (function, line 868) `FOREACH_ARRAY(m, mounts, n)`
  - `append_protect_control_groups` (function, line 888) `static int append_protect_control_groups(MountList *ml, ProtectControlGroups protect_control_grou...`
  - `append_protect_home` (function, line 910) `static int append_protect_home(MountList *ml, ProtectHome protect_home, bool ignore_protect)`
  - `append_protect_system` (function, line 932) `static int append_protect_system(MountList *ml, ProtectSystem protect_system, bool ignore_protect)`
  - `append_private_bpf` (function, line 954) `static int append_private_bpf(
                MountList *ml,
                PrivateBPF private_...`
  - `mount_path_compare` (function, line 985) `static int mount_path_compare(const MountEntry *a, const MountEntry *b)`
  - `prefix_where_needed` (function, line 1011) `static int prefix_where_needed(MountList *ml, const char *root_directory)`
  - `FOREACH_ARRAY` (function, line 1016) `FOREACH_ARRAY(me, ml->mounts, ml->n_mounts)`
  - `verity_has_later_duplicates` (function, line 1032) `static bool verity_has_later_duplicates(MountList *ml, const MountEntry *needle)`
  - `drop_duplicates` (function, line 1059) `static void drop_duplicates(MountList *ml)`
  - `drop_inaccessible` (function, line 1096) `static void drop_inaccessible(MountList *ml)`
  - `drop_nop` (function, line 1124) `static void drop_nop(MountList *ml)`
  - `drop_outside_root` (function, line 1162) `static void drop_outside_root(MountList *ml, const char *root_directory)`
  - `clone_device_node` (function, line 1193) `static int clone_device_node(const char *node, const char *temporary_mount, bool *make_devnode)`
  - `bind_mount_device_dir` (function, line 1267) `static int bind_mount_device_dir(const char *temporary_mount, const char *dir)`
  - `settle_runtime_dir` (function, line 1280) `static char* settle_runtime_dir(RuntimeScope scope)`
  - `create_temporary_mount_point` (function, line 1292) `static int create_temporary_mount_point(RuntimeScope scope, char **ret)`
  - `mount_private_dev` (function, line 1312) `static int mount_private_dev(const MountEntry *m, const NamespaceParameters *p)`
  - `NULSTR_FOREACH` (function, line 1384) `NULSTR_FOREACH(d, devnodes)`
  - `mount_bind_dev` (function, line 1412) `static int mount_bind_dev(const MountEntry *m)`
  - `mount_bind_sysfs` (function, line 1435) `static int mount_bind_sysfs(const MountEntry *m)`
  - `mount_private_apivfs` (function, line 1456) `static int mount_private_apivfs(
                const char *fstype,
                const char *...`
  - `mount_private_sysfs` (function, line 1551) `static int mount_private_sysfs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_private_cgroup2fs` (function, line 1557) `static int mount_private_cgroup2fs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_procfs` (function, line 1563) `static int mount_procfs(const MountEntry *m, const NamespaceParameters *p)`
  - `mount_tmpfs` (function, line 1592) `static int mount_tmpfs(const MountEntry *m)`
  - `mount_run` (function, line 1618) `static int mount_run(const MountEntry *m)`
  - `mount_mqueuefs` (function, line 1632) `static int mount_mqueuefs(const MountEntry *m)`
  - `mount_image` (function, line 1650) `static int mount_image(
                MountEntry *m,
                const char *root_directory...`
  - `mount_overlay` (function, line 1715) `static int mount_overlay(const MountEntry *m)`
  - `STRV_FOREACH_BACKWARDS` (function, line 1727) `STRV_FOREACH_BACKWARDS(o, m->overlay_layers)`
  - `mount_bpffs` (function, line 1768) `static int mount_bpffs(const MountEntry *m, PidRef *pidref, int socket_fd, int errno_pipe)`
  - `follow_symlink` (function, line 1811) `static int follow_symlink(
                const char *root_directory,
                MountEntry...`
  - `apply_one_mount` (function, line 1846) `static int apply_one_mount(
                const char *root_directory,
                MountEntr...`
  - `should_propagate_to_submounts` (function, line 2171) `static bool should_propagate_to_submounts(const MountEntry *m)`
  - `make_read_only` (function, line 2176) `static int make_read_only(const MountEntry *m, char **deny_list, FILE *proc_self_mountinfo)`
  - `make_noexec` (function, line 2222) `static int make_noexec(const MountEntry *m, char **deny_list, FILE *proc_self_mountinfo)`
  - `make_nosuid` (function, line 2258) `static int make_nosuid(const MountEntry *m, FILE *proc_self_mountinfo)`
  - `namespace_parameters_mount_apivfs` (function, line 2281) `static bool namespace_parameters_mount_apivfs(const NamespaceParameters *p)`
  - `sort_and_drop_unused_mounts` (function, line 2306) `static void sort_and_drop_unused_mounts(MountList *ml, const char *root_directory)`
  - `create_symlinks_from_tuples` (function, line 2320) `static int create_symlinks_from_tuples(const char *root, char **strv_symlinks)`
  - `STRV_FOREACH_PAIR` (function, line 2323) `STRV_FOREACH_PAIR(src, dst, strv_symlinks)`
  - `mount_entry_path_debug_string` (function, line 2350) `static void mount_entry_path_debug_string(const char *root, MountEntry *m, char **ret_path)`
  - `apply_mounts` (function, line 2383) `static int apply_mounts(
                MountList *ml,
                const char *root,
       ...`
  - `FOREACH_ARRAY` (function, line 2416) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `FOREACH_ARRAY` (function, line 2471) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `FOREACH_ARRAY` (function, line 2485) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `root_read_only` (function, line 2506) `static bool root_read_only(
                char **read_only_paths,
                ProtectSystem...`
  - `home_read_only` (function, line 2521) `static bool home_read_only(
                char * const *read_only_paths,
                char *...`
  - `namespace_read_only` (function, line 2555) `static bool namespace_read_only(const NamespaceParameters *p)`
  - `setup_namespace` (function, line 2566) `int setup_namespace(const NamespaceParameters *p, char **reterr_path)`
  - `bind_mount_free_many` (function, line 3210) `void bind_mount_free_many(BindMount *b, size_t n)`
  - `FOREACH_ARRAY` (function, line 3213) `FOREACH_ARRAY(i, b, n)`
  - `bind_mount_add` (function, line 3221) `int bind_mount_add(BindMount **b, size_t *n, const BindMount *item)`
  - `mount_image_free_many` (function, line 3253) `void mount_image_free_many(MountImage *m, size_t n)`
  - `FOREACH_ARRAY` (function, line 3256) `FOREACH_ARRAY(i, m, n)`
  - `mount_image_add` (function, line 3265) `int mount_image_add(MountImage **m, size_t *n, const MountImage *item)`
  - `temporary_filesystem_free_many` (function, line 3304) `void temporary_filesystem_free_many(TemporaryFileSystem *t, size_t n)`
  - `temporary_filesystem_add` (function, line 3315) `int temporary_filesystem_add(
                TemporaryFileSystem **t,
                size_t *n,...`
  - `namespace_cleanup_tmpdir` (function, line 3348) `char* namespace_cleanup_tmpdir(char *p)`
  - `make_tmp_prefix` (function, line 3365) `static int make_tmp_prefix(const char *prefix)`
  - `setup_tmp_dir_one` (function, line 3409) `int setup_tmp_dir_one(const char *id, const char *prefix, char **ret_path)`
  - `WITH_UMASK` (function, line 3434) `WITH_UMASK(0077)
                if (!mkdtemp(d))`
  - `setup_shareable_ns` (function, line 3480) `int setup_shareable_ns(int ns_storage_socket[static 2], unsigned long nsflag)`
  - `open_shareable_ns_path` (function, line 3536) `int open_shareable_ns_path(int ns_storage_socket[static 2], const char *path, unsigned long nsflag)`
  - `is_extension_overlay` (function, line 3584) `static int is_extension_overlay(const char *path, int fd)`
  - `unpeel_get_fd` (function, line 3620) `static int unpeel_get_fd(const char *mount_path, int *ret_fd)`
  - `refresh_extensions_in_namespace` (function, line 3705) `*
 * This is used by refresh_extensions_in_namespace() to peel back any existing overlays and rea...`
  - `refresh_grandchild_proc` (function, line 3752) `static int refresh_grandchild_proc(
                const PidRef *target,
                MountLi...`
  - `FOREACH_ARRAY` (function, line 3776) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `handle_mount_from_grandchild` (function, line 3812) `static int handle_mount_from_grandchild(
                MountEntry *m,
                const cha...`
  - `STRV_FOREACH` (function, line 3869) `STRV_FOREACH(ol, m->overlay_layers)`
  - `refresh_apply_and_prune` (function, line 3912) `static int refresh_apply_and_prune(const NamespaceParameters *p, MountList *ml)`
  - `FOREACH_ARRAY` (function, line 3933) `FOREACH_ARRAY(m, ml->mounts, ml->n_mounts)`
  - `STRV_FOREACH` (function, line 3939) `STRV_FOREACH(ol, m->overlay_layers)
                                                if (!path_sta...`
  - `refresh_extensions_in_namespace` (function, line 3962) `int refresh_extensions_in_namespace(
                const PidRef *target,
                const ...`
  - `FOREACH_ARRAY` (function, line 4077) `FOREACH_ARRAY(m, ml.mounts, ml.n_mounts)`
  - `bpf_delegate_to_string` (function, line 4167) `char* bpf_delegate_to_string(uint64_t u, const char * (*parser)(uint64_t) _const_ )`
  - `BIT_FOREACH` (function, line 4175) `BIT_FOREACH(i, u)`
  - `bpf_delegate_from_string` (function, line 4189) `int bpf_delegate_from_string(const char *s, uint64_t *ret, uint64_t (*parser)(const char *))`
  - `pinned_resource_done` (function, line 4248) `void pinned_resource_done(PinnedResource *p)`
  - `pinned_resource_is_set` (function, line 4259) `bool pinned_resource_is_set(const PinnedResource *p)`
  - `tty` (function, line 1241) `* root:tty (e.g. /dev/tty, /dev/ptmx) and should not carry ACLs. */ r = mount_nofollow_verbose(LOG_DEBUG, node, dn, NULL, MS_BIND, NULL);`
  - `creation` (function, line 2144) `* To allow for later symlink creation (by root) in create_symlinks_from_tuples(), map root as well. */ if (m->idmap_uid != 0) if (!strextend(&uid_map, "0 0 1\n")) return log_oom();`
  - `tests` (function, line 2763) `* when running tests (test-execute), it might not have been created yet so let's make sure * we create it if it doesn't already exist. */ (void) mkdir_p_label("/run/systemd", 0755);`
  - `DEV_MOUNT_OPTIONS` (macro, line 58) `#define DEV_MOUNT_OPTIONS`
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
  - `bpf_delegate_commands_from_string` (function, line 263) `static inline int bpf_delegate_commands_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_commands_to_string` (function, line 267) `static inline char * bpf_delegate_commands_to_string(uint64_t u)`
  - `bpf_delegate_maps_from_string` (function, line 271) `static inline int bpf_delegate_maps_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_maps_to_string` (function, line 275) `static inline char * bpf_delegate_maps_to_string(uint64_t u)`
  - `bpf_delegate_programs_from_string` (function, line 279) `static inline int bpf_delegate_programs_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_programs_to_string` (function, line 283) `static inline char * bpf_delegate_programs_to_string(uint64_t u)`
  - `bpf_delegate_attachments_from_string` (function, line 287) `static inline int bpf_delegate_attachments_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_attachments_to_string` (function, line 291) `static inline char * bpf_delegate_attachments_to_string(uint64_t u)`
  - `setup_namespace` (function, line 228) `int setup_namespace(const NamespaceParameters *p, char **reterr_path);`
  - `namespace_cleanup_tmpdir` (function, line 232) `char* namespace_cleanup_tmpdir(char *p);`
  - `setup_tmp_dir_one` (function, line 235) `int setup_tmp_dir_one(const char *id, const char *prefix, char **ret_path);`
  - `setup_shareable_ns` (function, line 237) `int setup_shareable_ns(int ns_storage_socket[static 2], unsigned long nsflag);`
  - `open_shareable_ns_path` (function, line 238) `int open_shareable_ns_path(int netns_storage_socket[static 2], const char *path, unsigned long nsflag);`
  - `bpf_delegate_to_string` (function, line 260) `char* bpf_delegate_to_string(uint64_t u, const char * (*parser)(uint64_t) _const_);`
  - `bpf_delegate_from_string` (function, line 261) `int bpf_delegate_from_string(const char *s, uint64_t *ret, uint64_t (*parser)(const char *));`
  - `bind_mount_free_many` (function, line 303) `void bind_mount_free_many(BindMount *b, size_t n);`
  - `bind_mount_add` (function, line 304) `int bind_mount_add(BindMount **b, size_t *n, const BindMount *item);`
  - `mount_image_free_many` (function, line 306) `void mount_image_free_many(MountImage *m, size_t n);`
  - `mount_image_add` (function, line 307) `int mount_image_add(MountImage **m, size_t *n, const MountImage *item);`
  - `temporary_filesystem_free_many` (function, line 309) `void temporary_filesystem_free_many(TemporaryFileSystem *t, size_t n);`
  - `temporary_filesystem_add` (function, line 310) `int temporary_filesystem_add( TemporaryFileSystem **t, size_t *n, const char *path, const char *options);`
  - `refresh_extensions_in_namespace` (function, line 316) `int refresh_extensions_in_namespace( const PidRef *target, const char *hierarchy_env, const NamespaceParameters *p);`
  - `pinned_resource_done` (function, line 321) `void pinned_resource_done(PinnedResource *p);`
  - `pinned_resource_is_set` (function, line 322) `bool pinned_resource_is_set(const PinnedResource *p);`
  - `PINNED_RESOURCE_NULL` (macro, line 106) `#define PINNED_RESOURCE_NULL`
  - `RUN_SYSTEMD_EMPTY` (macro, line 230) `#define RUN_SYSTEMD_EMPTY`
- Depends on: `src/basic/runtime-scope.h`, `src/core/core-forward.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/execute.c`, `src/core/execute.h`, `src/core/namespace.c`, `src/core/service.c`, `src/core/varlink-execute.c`, `src/test/test-namespace.c`, `src/test/test-ns.c`

## src/core/path.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `path_spec_watch` (function, line 38) `int path_spec_watch(PathSpec *s, sd_event_io_handler_t handler)`
  - `path_spec_unwatch` (function, line 168) `void path_spec_unwatch(PathSpec *s)`
  - `path_spec_fd_event` (function, line 175) `int path_spec_fd_event(PathSpec *s, uint32_t revents)`
  - `path_spec_check_good` (function, line 201) `static bool path_spec_check_good(PathSpec *s, bool initial, bool from_trigger_notify, char **ret_...`
  - `path_spec_mkdir` (function, line 249) `static void path_spec_mkdir(PathSpec *s, mode_t mode)`
  - `path_spec_dump` (function, line 262) `static void path_spec_dump(PathSpec *s, FILE *f, const char *prefix)`
  - `path_spec_done` (function, line 273) `void path_spec_done(PathSpec *s)`
  - `path_init` (function, line 280) `static void path_init(Unit *u)`
  - `path_free_specs` (function, line 290) `void path_free_specs(Path *p)`
  - `path_done` (function, line 302) `static void path_done(Unit *u)`
  - `path_add_mount_dependencies` (function, line 309) `static int path_add_mount_dependencies(Path *p)`
  - `LIST_FOREACH` (function, line 314) `LIST_FOREACH(spec, s, p->specs)`
  - `path_verify` (function, line 323) `static int path_verify(Path *p)`
  - `path_add_default_dependencies` (function, line 333) `static int path_add_default_dependencies(Path *p)`
  - `path_add_trigger_dependencies` (function, line 354) `static int path_add_trigger_dependencies(Path *p)`
  - `path_add_extras` (function, line 370) `static int path_add_extras(Path *p)`
  - `path_load` (function, line 394) `static int path_load(Unit *u)`
  - `path_dump` (function, line 414) `static void path_dump(Unit *u, FILE *f, const char *prefix)`
  - `path_unwatch` (function, line 443) `static void path_unwatch(Path *p)`
  - `path_watch` (function, line 450) `static int path_watch(Path *p)`
  - `LIST_FOREACH` (function, line 455) `LIST_FOREACH(spec, s, p->specs)`
  - `path_set_state` (function, line 464) `static void path_set_state(Path *p, PathState state)`
  - `path_coldplug` (function, line 486) `static int path_coldplug(Unit *u)`
  - `path_enter_dead` (function, line 502) `static void path_enter_dead(Path *p, PathResult f)`
  - `path_enter_running` (function, line 512) `static void path_enter_running(Path *p, char *trigger_path)`
  - `path_check_good` (function, line 566) `static bool path_check_good(Path *p, bool initial, bool from_trigger_notify, char **ret_trigger_p...`
  - `path_enter_waiting` (function, line 577) `static void path_enter_waiting(Path *p, bool initial, bool from_trigger_notify)`
  - `path_mkdir` (function, line 619) `static void path_mkdir(Path *p)`
  - `path_start` (function, line 629) `static int path_start(Unit *u)`
  - `path_stop` (function, line 647) `static int path_stop(Unit *u)`
  - `path_serialize` (function, line 656) `static int path_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 665) `LIST_FOREACH(spec, s, p->specs)`
  - `path_deserialize_item` (function, line 685) `static int path_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `LIST_FOREACH` (function, line 733) `LIST_FOREACH(spec, s, p->specs)
                                if (s->type == type &&
          ...`
  - `path_active_state` (function, line 751) `static UnitActiveState path_active_state(Unit *u)`
  - `path_sub_state_to_string` (function, line 757) `static const char *path_sub_state_to_string(Unit *u)`
  - `path_dispatch_io` (function, line 763) `static int path_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `LIST_FOREACH` (function, line 773) `LIST_FOREACH(spec, i, p->specs)
                if (path_spec_owns_inotify_fd(i, fd))`
  - `path_trigger_notify_on_defer` (function, line 802) `static int path_trigger_notify_on_defer(sd_event_source *s, void *userdata)`
  - `path_trigger_notify_impl` (function, line 819) `static void path_trigger_notify_impl(Unit *u, Unit *other, bool on_defer)`
  - `path_trigger_notify` (function, line 884) `static void path_trigger_notify(Unit *u, Unit *other)`
  - `path_reset_failed` (function, line 888) `static void path_reset_failed(Unit *u)`
  - `path_test_startable` (function, line 897) `static int path_test_startable(Unit *u)`
  - `activation_details_path_done` (function, line 914) `static void activation_details_path_done(ActivationDetails *details)`
  - `activation_details_path_serialize` (function, line 920) `static void activation_details_path_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_path_deserialize` (function, line 929) `static int activation_details_path_deserialize(const char *key, const char *value, ActivationDeta...`
  - `activation_details_path_append_env` (function, line 952) `static int activation_details_path_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_path_append_pair` (function, line 973) `static int activation_details_path_append_pair(const ActivationDetails *details, char ***strv)`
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
  - `path_spec_owns_inotify_fd` (function, line 38) `static inline bool path_spec_owns_inotify_fd(PathSpec *s, int fd)`
  - `path_spec_watch` (function, line 33) `int path_spec_watch(PathSpec *s, sd_event_io_handler_t handler);`
  - `path_spec_unwatch` (function, line 34) `void path_spec_unwatch(PathSpec *s);`
  - `path_spec_fd_event` (function, line 35) `int path_spec_fd_event(PathSpec *s, uint32_t events);`
  - `path_spec_done` (function, line 36) `void path_spec_done(PathSpec *s);`
  - `path_free_specs` (function, line 74) `void path_free_specs(Path *p);`
  - `path_vtable` (variable, line 76) `extern const UnitVTable path_vtable;`
  - `activation_details_path_vtable` (variable, line 77) `extern const ActivationDetailsVTable activation_details_path_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-path.c`, `src/core/path.c`, `src/core/service.c`, `src/test/test-tables.c`

## src/core/scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `scope_init` (function, line 38) `static void scope_init(Unit *u)`
  - `scope_done` (function, line 50) `static void scope_done(Unit *u)`
  - `scope_running_timeout` (function, line 62) `static usec_t scope_running_timeout(Scope *s)`
  - `scope_arm_timer` (function, line 77) `static int scope_arm_timer(Scope *s, bool relative, usec_t usec)`
  - `scope_set_state` (function, line 83) `static void scope_set_state(Scope *s, ScopeState state)`
  - `scope_add_default_dependencies` (function, line 107) `static int scope_add_default_dependencies(Scope *s)`
  - `scope_verify` (function, line 127) `static int scope_verify(Scope *s)`
  - `scope_load_init_scope` (function, line 139) `static int scope_load_init_scope(Unit *u)`
  - `scope_add_extras` (function, line 162) `static int scope_add_extras(Scope *s)`
  - `scope_load` (function, line 181) `static int scope_load(Unit *u)`
  - `scope_coldplug_timeout` (function, line 209) `static usec_t scope_coldplug_timeout(Scope *s)`
  - `scope_coldplug` (function, line 226) `static int scope_coldplug(Unit *u)`
  - `scope_dump` (function, line 245) `static void scope_dump(Unit *u, FILE *f, const char *prefix)`
  - `scope_enter_dead` (function, line 267) `static void scope_enter_dead(Scope *s, ScopeResult f)`
  - `scope_enter_signal` (function, line 277) `static void scope_enter_signal(Scope *s, ScopeState state, ScopeResult f)`
  - `scope_enter_start_chown` (function, line 324) `static int scope_enter_start_chown(Scope *s)`
  - `scope_enter_running` (function, line 391) `static int scope_enter_running(Scope *s)`
  - `scope_start` (function, line 431) `static int scope_start(Unit *u)`
  - `scope_stop` (function, line 460) `static int scope_stop(Unit *u)`
  - `scope_reset_failed` (function, line 472) `static void scope_reset_failed(Unit *u)`
  - `scope_get_timeout` (function, line 481) `static int scope_get_timeout(Unit *u, usec_t *timeout)`
  - `scope_serialize` (function, line 499) `static int scope_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `scope_deserialize_item` (function, line 517) `static int scope_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `scope_notify_cgroup_empty_event` (function, line 564) `static void scope_notify_cgroup_empty_event(Unit *u)`
  - `scope_notify_cgroup_oom_event` (function, line 573) `static void scope_notify_cgroup_oom_event(Unit *u, bool managed_oom)`
  - `scope_sigchld_event` (function, line 605) `static void scope_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `scope_dispatch_timer` (function, line 617) `static int scope_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `scope_abandon` (function, line 657) `int scope_abandon(Scope *s)`
  - `scope_active_state` (function, line 676) `static UnitActiveState scope_active_state(Unit *u)`
  - `scope_sub_state_to_string` (function, line 682) `static const char *scope_sub_state_to_string(Unit *u)`
  - `scope_enumerate_perpetual` (function, line 688) `static void scope_enumerate_perpetual(Manager *m)`
  - `populated` (function, line 714) `* populated (by us, after all!) already, even when we are not in a reload cycle. Hence we cannot * apply the settings at creation time anymore, but let's at least apply them asynchronously. */ unit_ad`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/dbus-scope.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/scope.h`, `src/core/unit.h`, `src/shared/cgroup-setup.h`, `src/shared/exit-status.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Scope` (struct, line 18)
  - `ScopeResult` (enum, line 9)
  - `meta` (type_alias, line 17) `typedef struct Scope { Unit meta;`
  - `scope_abandon` (function, line 47) `int scope_abandon(Scope *s);`
  - `scope_vtable` (variable, line 45) `extern const UnitVTable scope_vtable;`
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
  - `callback_type_to_priority` (function, line 79) `static int callback_type_to_priority(int type)`
  - `access_init` (function, line 145) `static int access_init(sd_bus_error *reterr_error)`
  - `sym_selinux_set_callback` (function, line 169) `sym_selinux_set_callback(SELINUX_CB_AUDIT, (union selinux_callback)`
  - `sym_selinux_set_callback` (function, line 170) `sym_selinux_set_callback(SELINUX_CB_LOG, (union selinux_callback)`
  - `get_our_contexts` (function, line 176) `static int get_our_contexts(const Unit *unit, const char **ret_acon, const char **ret_tclass, cha...`
  - `check_access` (function, line 209) `static int check_access(
                const char *scon,
                const char *tcon,
    ...`
  - `mac_selinux_access_check_bus_internal` (function, line 254) `int mac_selinux_access_check_bus_internal(
                sd_bus_message *message,
             ...`
  - `mac_selinux_access_check_varlink_internal` (function, line 330) `int mac_selinux_access_check_varlink_internal(
                sd_varlink *link,
                ...`
  - `mac_selinux_access_check_bus_internal` (function, line 388) `int mac_selinux_access_check_bus_internal(
                sd_bus_message *message,
             ...`
  - `mac_selinux_access_check_varlink_internal` (function, line 398) `int mac_selinux_access_check_varlink_internal(
                sd_varlink *link,
                ...`
  - `selinux_init` (function, line 195) `* selinux_init() which opens label DB. It was not part of the * original code. I don't want to change it for now. */ if (sym_getcon_raw(&fcon) < 0) return log_debug_errno(errno, "SELinux getcon_raw() `
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/audit-fd.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/shared/libaudit-util.h`, `src/shared/selinux-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-varlink.h`

## src/core/selinux-access.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_selinux_access_check_bus_internal` (function, line 6) `int mac_selinux_access_check_bus_internal( sd_bus_message *message, const Unit *unit, const char *permission, const char *function, sd_bus_error *reterr_error);`
  - `mac_selinux_access_check_varlink_internal` (function, line 12) `int mac_selinux_access_check_varlink_internal( sd_varlink *link, const Unit *unit, const char *permission, const char *function);`
  - `mac_selinux_access_check` (macro, line 18) `#define mac_selinux_access_check(message, permission, error)`
  - `mac_selinux_unit_access_check` (macro, line 21) `#define mac_selinux_unit_access_check(unit, message, permission, error)`
  - `mac_selinux_access_check_varlink` (macro, line 24) `#define mac_selinux_access_check_varlink(link, permission)`
  - `mac_selinux_unit_access_check_varlink` (macro, line 27) `#define mac_selinux_unit_access_check_varlink(unit, link, permission)`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/selinux-access.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`

## src/core/selinux-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_selinux_setup` (function, line 15) `int mac_selinux_setup(bool *loaded_policy)`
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
  - `SERVICE_STATE_WITH_MAIN_PROCESS` (function, line 141) `static bool SERVICE_STATE_WITH_MAIN_PROCESS(ServiceState state)`
  - `SERVICE_STATE_WITH_CONTROL_PROCESS` (function, line 152) `static bool SERVICE_STATE_WITH_CONTROL_PROCESS(ServiceState state)`
  - `SERVICE_STATE_WITH_WATCHDOG` (function, line 163) `static bool SERVICE_STATE_WITH_WATCHDOG(ServiceState state)`
  - `service_init` (function, line 172) `static void service_init(Unit *u)`
  - `service_unwatch_control_pid` (function, line 209) `static void service_unwatch_control_pid(Service *s)`
  - `service_unwatch_main_pid` (function, line 214) `static void service_unwatch_main_pid(Service *s)`
  - `service_unwatch_pid_file` (function, line 219) `static void service_unwatch_pid_file(Service *s)`
  - `service_set_main_pidref` (function, line 231) `static int service_set_main_pidref(Service *s, PidRef pidref_consume, const dual_timestamp *start...`
  - `service_release_socket_fd` (function, line 279) `void service_release_socket_fd(Service *s)`
  - `service_override_notify_access` (function, line 299) `static void service_override_notify_access(Service *s, NotifyAccess notify_access_override)`
  - `service_stop_watchdog` (function, line 308) `static void service_stop_watchdog(Service *s)`
  - `service_start_watchdog` (function, line 315) `static void service_start_watchdog(Service *s)`
  - `service_restart_usec_next` (function, line 357) `usec_t service_restart_usec_next(const Service *s)`
  - `service_extend_event_source_timeout` (function, line 391) `static void service_extend_event_source_timeout(Service *s, sd_event_source *source, usec_t exten...`
  - `service_extend_timeout` (function, line 422) `static void service_extend_timeout(Service *s, usec_t extend_timeout_usec)`
  - `service_reset_watchdog` (function, line 436) `static void service_reset_watchdog(Service *s)`
  - `service_override_watchdog_timeout` (function, line 449) `static void service_override_watchdog_timeout(Service *s, usec_t watchdog_override_usec)`
  - `service_fd_store_unlink` (function, line 460) `static ServiceFDStore* service_fd_store_unlink(ServiceFDStore *fs)`
  - `service_release_fd_store` (function, line 479) `static void service_release_fd_store(Service *s)`
  - `service_release_extra_fds` (function, line 493) `static void service_release_extra_fds(Service *s)`
  - `FOREACH_ARRAY` (function, line 501) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_release_stdio_fd` (function, line 510) `static void service_release_stdio_fd(Service *s)`
  - `service_done` (function, line 523) `static void service_done(Unit *u)`
  - `on_fd_store_io` (function, line 572) `static int on_fd_store_io(sd_event_source *e, int fd, uint32_t revents, void *userdata)`
  - `service_add_fd_store` (function, line 586) `static int service_add_fd_store(Service *s, int fd_in, const char *name, bool do_poll)`
  - `LIST_FOREACH` (function, line 607) `LIST_FOREACH(fd_store, i, s->fd_store)`
  - `service_add_fd_store_set` (function, line 647) `static int service_add_fd_store_set(Service *s, FDSet *fds, const char *name, bool do_poll)`
  - `service_remove_fd_store` (function, line 671) `static void service_remove_fd_store(Service *s, const char *name)`
  - `LIST_FOREACH` (function, line 675) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `service_running_timeout` (function, line 684) `static usec_t service_running_timeout(Service *s)`
  - `service_arm_timer` (function, line 699) `static int service_arm_timer(Service *s, bool relative, usec_t usec)`
  - `service_verify` (function, line 705) `static int service_verify(Service *s)`
  - `service_add_default_dependencies` (function, line 775) `static int service_add_default_dependencies(Service *s)`
  - `service_fix_stdio` (function, line 815) `static void service_fix_stdio(Service *s)`
  - `service_setup_bus_name` (function, line 840) `static int service_setup_bus_name(Service *s)`
  - `service_add_extras` (function, line 869) `static int service_add_extras(Service *s)`
  - `service_load` (function, line 934) `static int service_load(Unit *u)`
  - `service_dump_fd` (function, line 953) `static int service_dump_fd(int fd, const char *fdname, const char *header, FILE *f, const char *p...`
  - `service_dump` (function, line 988) `static void service_dump(Unit *u, FILE *f, const char *prefix)`
  - `service_is_suitable_main_pid` (function, line 1161) `static int service_is_suitable_main_pid(Service *s, PidRef *pid, int prio)`
  - `service_load_pid_file` (function, line 1193) `static int service_load_pid_file(Service *s, bool may_warn)`
  - `service_search_main_pid` (function, line 1273) `static void service_search_main_pid(Service *s)`
  - `service_set_state` (function, line 1301) `static void service_set_state(Service *s, ServiceState state)`
  - `service_coldplug_timeout` (function, line 1381) `static usec_t service_coldplug_timeout(Service *s)`
  - `service_coldplug` (function, line 1425) `static int service_coldplug(Unit *u)`
  - `service_collect_fds` (function, line 1484) `static int service_collect_fds(
                Service *s,
                int **fds,
          ...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1519) `UNIT_FOREACH_DEPENDENCY(u, UNIT(s), UNIT_ATOM_TRIGGERED_BY)`
  - `LIST_FOREACH` (function, line 1559) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `FOREACH_ARRAY` (function, line 1568) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_allocate_exec_fd_event_source` (function, line 1589) `static int service_allocate_exec_fd_event_source(
                Service *s,
                int...`
  - `service_allocate_exec_fd` (function, line 1622) `static int service_allocate_exec_fd(
                Service *s,
                sd_event_source ...`
  - `service_exec_needs_notify_socket` (function, line 1647) `static bool service_exec_needs_notify_socket(Service *s, ExecFlags flags)`
  - `service_get_triggering_service` (function, line 1666) `static Service *service_get_triggering_service(Service *s)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1678) `UNIT_FOREACH_DEPENDENCY(other, UNIT(s), UNIT_ATOM_ON_SUCCESS_OF|UNIT_ATOM_ON_FAILURE_OF)`
  - `service_exec_flags` (function, line 1692) `static ExecFlags service_exec_flags(
                const Service *s,
                ServiceExe...`
  - `service_spawn_internal` (function, line 1745) `static int service_spawn_internal(
                const char *caller,
                Service *s...`
  - `IN_SET` (function, line 1795) `IN_SET(s->exec_context.std_output, EXEC_OUTPUT_SOCKET, EXEC_OUTPUT_NAMED_FD) ||
                 ...`
  - `main_pid_good` (function, line 2008) `static int main_pid_good(Service *s)`
  - `control_pid_good` (function, line 2029) `static int control_pid_good(Service *s)`
  - `cgroup_good` (function, line 2039) `static int cgroup_good(Service *s)`
  - `service_shall_restart` (function, line 2057) `static bool service_shall_restart(Service *s, const char **reason)`
  - `service_will_restart` (function, line 2115) `static bool service_will_restart(Unit *u)`
  - `service_determine_dead_state` (function, line 2126) `static ServiceState service_determine_dead_state(Service *s)`
  - `service_enter_dead` (function, line 2132) `static void service_enter_dead(Service *s, ServiceResult f, bool allow_restart)`
  - `service_enter_stop_post` (function, line 2249) `static void service_enter_stop_post(Service *s, ServiceResult f)`
  - `state_to_kill_operation` (function, line 2278) `static int state_to_kill_operation(Service *s, ServiceState state)`
  - `service_enter_signal` (function, line 2302) `static void service_enter_signal(Service *s, ServiceState state, ServiceResult f)`
  - `service_enter_stop_by_notify` (function, line 2344) `static void service_enter_stop_by_notify(Service *s)`
  - `service_enter_stop` (function, line 2360) `static void service_enter_stop(Service *s, ServiceResult f)`
  - `service_good` (function, line 2390) `static bool service_good(Service *s)`
  - `service_enter_running` (function, line 2411) `static void service_enter_running(Service *s, ServiceResult f)`
  - `service_enter_start_post` (function, line 2447) `static void service_enter_start_post(Service *s)`
  - `service_kill_control_process` (function, line 2475) `static void service_kill_control_process(Service *s)`
  - `service_adverse_to_leftover_processes` (function, line 2494) `static int service_adverse_to_leftover_processes(Service *s)`
  - `service_enter_start` (function, line 2516) `static void service_enter_start(Service *s)`
  - `service_enter_start_pre` (function, line 2613) `static void service_enter_start_pre(Service *s)`
  - `service_enter_condition` (function, line 2649) `static void service_enter_condition(Service *s)`
  - `service_enter_restart` (function, line 2685) `static void service_enter_restart(Service *s, bool shortcut)`
  - `service_enter_reload_by_notify` (function, line 2738) `static void service_enter_reload_by_notify(Service *s)`
  - `service_enter_reload_post` (function, line 2758) `static void service_enter_reload_post(Service *s)`
  - `service_enter_reload_signal` (function, line 2784) `static void service_enter_reload_signal(Service *s)`
  - `service_enter_reload` (function, line 2824) `static void service_enter_reload(Service *s)`
  - `service_get_effective_reload_credentials` (function, line 2859) `static bool service_get_effective_reload_credentials(Service *s)`
  - `service_enter_refresh_credentials` (function, line 2866) `static void service_enter_refresh_credentials(Service *s)`
  - `service_can_reload_extensions` (function, line 2920) `static bool service_can_reload_extensions(Service *s, bool warn)`
  - `service_get_effective_reload_extensions` (function, line 2947) `static bool service_get_effective_reload_extensions(Service *s)`
  - `service_should_reload_extensions` (function, line 2959) `static bool service_should_reload_extensions(Service *s)`
  - `service_enter_refresh_extensions` (function, line 2973) `static void service_enter_refresh_extensions(Service *s)`
  - `service_run_next_control` (function, line 3052) `static void service_run_next_control(Service *s)`
  - `service_run_next_main` (function, line 3093) `static void service_run_next_main(Service *s)`
  - `service_start` (function, line 3119) `static int service_start(Unit *u)`
  - `service_live_mount_finish` (function, line 3175) `static void service_live_mount_finish(Service *s, ServiceResult f, const char *error)`
  - `service_reload_finish` (function, line 3203) `static void service_reload_finish(Service *s, ServiceResult f)`
  - `service_stop` (function, line 3217) `static int service_stop(Unit *u)`
  - `service_reload` (function, line 3282) `static int service_reload(Unit *u)`
  - `service_can_reload` (function, line 3295) `static bool service_can_reload(Unit *u)`
  - `service_exec_command_index` (function, line 3305) `static unsigned service_exec_command_index(Unit *u, ServiceExecCommand id, const ExecCommand *cur...`
  - `service_serialize_exec_command` (function, line 3322) `static int service_serialize_exec_command(Unit *u, FILE *f, const ExecCommand *command)`
  - `STRV_FOREACH` (function, line 3345) `STRV_FOREACH(arg, command->argv)`
  - `service_serialize` (function, line 3390) `static int service_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 3449) `LIST_FOREACH(fd_store, fs, s->fd_store)`
  - `FOREACH_ARRAY` (function, line 3464) `FOREACH_ARRAY(i, s->extra_fds, s->n_extra_fds)`
  - `service_deserialize_exec_command` (function, line 3530) `int service_deserialize_exec_command(
                Unit *u,
                const char *key,
 ...`
  - `service_deserialize_item` (function, line 3644) `static int service_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `service_active_state` (function, line 3926) `static UnitActiveState service_active_state(Unit *u)`
  - `service_sub_state_to_string` (function, line 3935) `static const char *service_sub_state_to_string(Unit *u)`
  - `service_may_gc` (function, line 3941) `static bool service_may_gc(Unit *u)`
  - `service_retry_pid_file` (function, line 3960) `static int service_retry_pid_file(Service *s)`
  - `service_watch_pid_file` (function, line 3977) `static int service_watch_pid_file(Service *s)`
  - `service_demand_pid_file` (function, line 3998) `static int service_demand_pid_file(Service *s)`
  - `service_dispatch_inotify_io` (function, line 4028) `static int service_dispatch_inotify_io(sd_event_source *source, int fd, uint32_t events, void *us...`
  - `service_dispatch_exec_io` (function, line 4056) `static int service_dispatch_exec_io(sd_event_source *source, int fd, uint32_t events, void *userd...`
  - `service_notify_cgroup_empty_event` (function, line 4106) `static void service_notify_cgroup_empty_event(Unit *u)`
  - `service_notify_cgroup_oom_event` (function, line 4183) `static void service_notify_cgroup_oom_event(Unit *u, bool managed_oom)`
  - `service_sigchld_event` (function, line 4238) `static void service_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `service_dispatch_timer` (function, line 4628) `static int service_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `service_dispatch_watchdog` (function, line 4835) `static int service_dispatch_watchdog(sd_event_source *source, usec_t usec, void *userdata)`
  - `service_force_watchdog` (function, line 4855) `static void service_force_watchdog(Service *s)`
  - `service_notify_message_authorized` (function, line 4867) `static bool service_notify_message_authorized(Service *s, PidRef *pid)`
  - `service_notify_message_parse_new_pid` (function, line 4913) `static int service_notify_message_parse_new_pid(
                Unit *u,
                char * ...`
  - `service_notify_message_process_state` (function, line 4979) `static void service_notify_message_process_state(Service *s, char * const *tags)`
  - `service_notify_message` (function, line 5065) `static void service_notify_message(
                Unit *u,
                PidRef *pidref,
    ...`
  - `FOREACH_ELEMENT` (function, line 5190) `FOREACH_ELEMENT(i, status_errors)`
  - `service_handoff_timestamp` (function, line 5277) `static void service_handoff_timestamp(
                Unit *u,
                const struct ucre...`
  - `service_notify_pidref` (function, line 5300) `static void service_notify_pidref(Unit *u, PidRef *parent_pidref, PidRef *child_pidref)`
  - `service_get_timeout` (function, line 5329) `static int service_get_timeout(Unit *u, usec_t *timeout)`
  - `service_get_timeout_start_usec` (function, line 5349) `static usec_t service_get_timeout_start_usec(Unit *u)`
  - `pick_up_pid_from_bus_name` (function, line 5354) `static bool pick_up_pid_from_bus_name(Service *s)`
  - `bus_name_pid_lookup_callback` (function, line 5373) `static int bus_name_pid_lookup_callback(sd_bus_message *reply, void *userdata, sd_bus_error *ret_...`
  - `service_bus_name_owner_change` (function, line 5413) `static void service_bus_name_owner_change(Unit *u, const char *new_owner)`
  - `service_set_socket_fd` (function, line 5453) `int service_set_socket_fd(
                Service *s,
                int fd,
                So...`
  - `service_reset_failed` (function, line 5510) `static void service_reset_failed(Unit *u)`
  - `service_main_pid` (function, line 5523) `static PidRef* service_main_pid(Unit *u, bool *ret_is_alien)`
  - `service_control_pid` (function, line 5532) `static PidRef* service_control_pid(Unit *u)`
  - `service_needs_console` (function, line 5536) `static bool service_needs_console(Unit *u)`
  - `service_exit_status` (function, line 5568) `static int service_exit_status(Unit *u)`
  - `service_status_text` (function, line 5581) `static const char* service_status_text(Unit *u)`
  - `service_clean` (function, line 5587) `static int service_clean(Unit *u, ExecCleanMask mask)`
  - `service_can_clean` (function, line 5647) `static int service_can_clean(Unit *u, ExecCleanMask *ret)`
  - `service_live_mount` (function, line 5665) `static int service_live_mount(
                Unit *u,
                const char *src,
        ...`
  - `service_can_live_mount` (function, line 5799) `static int service_can_live_mount(Unit *u, sd_bus_error *reterr_error)`
  - `service_finished_job` (function, line 5813) `static const char* service_finished_job(Unit *u, JobType t, JobResult result)`
  - `service_test_startable` (function, line 5825) `static int service_test_startable(Unit *u)`
  - `service_release_resources` (function, line 5846) `static void service_release_resources(Unit *u)`
  - `service_determine_exec_selinux_label` (function, line 5872) `int service_determine_exec_selinux_label(Service *s, char **ret)`
  - `service_freezer_action` (function, line 5922) `static int service_freezer_action(Unit *u, FreezerAction action)`
  - `service_refresh_on_reload_flag_from_string` (function, line 6060) `ServiceRefreshOnReload service_refresh_on_reload_flag_from_string(const char *s)`
  - `service_refresh_on_reload_from_string_many` (function, line 6070) `int service_refresh_on_reload_from_string_many(const char *s, ServiceRefreshOnReload *ret)`
  - `service_refresh_on_reload_to_strv` (function, line 6099) `int service_refresh_on_reload_to_strv(ServiceRefreshOnReload flags, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6106) `FOREACH_ELEMENT(i, service_refresh_on_reload_table)`
  - `usec` (function, line 382) `* r_0 : initial restart usec (s->restart_usec), * r_i : i-th restart usec (value), * r_n : maximum restart usec (s->restart_max_delay_usec), * i : index of the next step (n_restarts_next - 1) * n : nu`
  - `other` (function, line 1655) `* main no yes yes yes * control no no yes yes * other (forked) no no no yes */ if (flags & EXEC_IS_CONTROL) /* A control process */ return IN_SET(service_get_notify_access(s), NOTIFY_EXEC, NOTIFY_ALL)`
  - `state` (function, line 2178) `* state (i.e. a state indicating deactivation), and then one that maps to the * high-level UNIT_STARTING state (i.e. a state indicating activation). We do this so that * external software can watch th`
  - `variable` (function, line 2500) `* time is quite variable (so Timeout settings aren't of use). * * Here we take these two factors and refuse to start a service if there are existing processes * within a control group. Databases, whil`
  - `running` (function, line 2706) `* be running (especially for Type=oneshot services). * We need to refuse late merge and re-enqueue the anchor job. */ r = manager_add_job_full(UNIT(s)->manager, JOB_START, UNIT(s), s->restart_mode == `
  - `available` (function, line 5737) `* resource is available (or the operation failed) once they receive the response. */ r = unit_fork_helper_process_full(u, "(sd-mount-in-ns)", /* into_cgroup= */ false, FORK_ALLOW_DLOPEN, &worker);`
  - `STATUS_TEXT_MAX` (macro, line 59) `#define STATUS_TEXT_MAX`
  - `service_spawn` (macro, line 61) `#define service_spawn(...)`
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
  - `service_timeout_abort_usec` (function, line 262) `static inline usec_t service_timeout_abort_usec(Service *s)`
  - `service_get_notify_access` (function, line 267) `static inline NotifyAccess service_get_notify_access(Service *s)`
  - `service_get_watchdog_usec` (function, line 272) `static inline usec_t service_get_watchdog_usec(Service *s)`
  - `service_set_socket_fd` (function, line 279) `int service_set_socket_fd(Service *s, int fd, struct Socket *socket, struct SocketPeer *peer, bool selinux_context_net);`
  - `service_release_socket_fd` (function, line 280) `void service_release_socket_fd(Service *s);`
  - `service_determine_exec_selinux_label` (function, line 284) `int service_determine_exec_selinux_label(Service *s, char **ret);`
  - `service_refresh_on_reload_from_string_many` (function, line 305) `int service_refresh_on_reload_from_string_many(const char *s, ServiceRefreshOnReload *ret);`
  - `service_refresh_on_reload_to_strv` (function, line 306) `int service_refresh_on_reload_to_strv(ServiceRefreshOnReload flags, char ***ret);`
  - `service_deserialize_exec_command` (function, line 311) `int service_deserialize_exec_command(Unit *u, const char *key, const char *value);`
  - `service_vtable` (variable, line 277) `extern const UnitVTable service_vtable;`
  - `SERVICE_REFRESH_ON_RELOAD_DEFAULT` (macro, line 106) `#define SERVICE_REFRESH_ON_RELOAD_DEFAULT`
- Depends on: `src/basic/pidref.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/kill.h`, `src/core/unit.h`, `src/shared/exit-status.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/core/all-units.h`, `src/core/dbus-service.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/varlink-metrics.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-engine.c`, `src/test/test-execute.c`, `src/test/test-job-type.c`, `src/test/test-load-fragment.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-serialize.c`, `src/test/test-watch-pid.c`

## src/core/show-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_show_status` (function, line 25) `int parse_show_status(const char *s, ShowStatus *ret)`
  - `status_vprintf` (function, line 38) `int status_vprintf(const char *status, ShowStatusFlags flags, const char *format, va_list ap)`
  - `status_printf` (function, line 121) `int status_printf(const char *status, ShowStatusFlags flags, const char *format, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/core/show-status.h`, `src/include/override/fcntl.h`

## src/core/show-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ShowStatus` (enum, line 8)
  - `ShowStatusFlags` (enum, line 18)
  - `StatusUnitFormat` (enum, line 23)
  - `show_status_on` (function, line 31) `static inline bool show_status_on(ShowStatus s)`
  - `parse_show_status` (function, line 35) `int parse_show_status(const char *s, ShowStatus *ret);`
  - `status_vprintf` (function, line 39) `int status_vprintf(const char *status, ShowStatusFlags flags, const char *format, va_list ap) _printf_(3,0);`
  - `status_printf` (function, line 40) `int status_printf(const char *status, ShowStatusFlags flags, const char *format, ...) _printf_(3,4);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/load-fragment.c`, `src/core/manager.h`, `src/core/show-status.c`, `src/test/test-tables.c`

## src/core/slice.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `slice_init` (function, line 23) `static void slice_init(Unit *u)`
  - `slice_set_state` (function, line 33) `static void slice_set_state(Slice *s, SliceState state)`
  - `slice_add_parent_slice` (function, line 51) `static int slice_add_parent_slice(Slice *s)`
  - `slice_add_default_dependencies` (function, line 66) `static int slice_add_default_dependencies(Slice *s)`
  - `slice_verify` (function, line 85) `static int slice_verify(Slice *s)`
  - `slice_load_root_slice` (function, line 109) `static int slice_load_root_slice(Unit *u)`
  - `slice_load_system_slice` (function, line 130) `static int slice_load_system_slice(Unit *u)`
  - `slice_load` (function, line 153) `static int slice_load(Unit *u)`
  - `slice_coldplug` (function, line 197) `static int slice_coldplug(Unit *u)`
  - `slice_dump` (function, line 208) `static void slice_dump(Unit *u, FILE *f, const char *prefix)`
  - `slice_start` (function, line 222) `static int slice_start(Unit *u)`
  - `slice_stop` (function, line 239) `static int slice_stop(Unit *u)`
  - `slice_serialize` (function, line 251) `static int slice_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `slice_deserialize_item` (function, line 262) `static int slice_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `slice_active_state` (function, line 284) `static UnitActiveState slice_active_state(Unit *u)`
  - `slice_sub_state_to_string` (function, line 290) `static const char *slice_sub_state_to_string(Unit *u)`
  - `slice_make_perpetual` (function, line 296) `static int slice_make_perpetual(Manager *m, const char *name, Unit **ret)`
  - `slice_enumerate_perpetual` (function, line 322) `static void slice_enumerate_perpetual(Manager *m)`
  - `slice_can_freeze` (function, line 344) `static bool slice_can_freeze(const Unit *u)`
  - `slice_freezer_action` (function, line 355) `static int slice_freezer_action(Unit *s, FreezerAction action)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 380) `UNIT_FOREACH_DEPENDENCY(member, s, UNIT_ATOM_SLICE_OF)
                if (UNIT_VTABLE(member)->f...`
  - `slice_get_currently_active` (function, line 390) `unsigned slice_get_currently_active(Slice *slice, Unit *ignore, bool with_pending)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 398) `UNIT_FOREACH_DEPENDENCY(member, u, UNIT_ATOM_SLICE_OF)`
  - `slice_concurrency_soft_max_reached` (function, line 413) `bool slice_concurrency_soft_max_reached(Slice *slice, Unit *ignore)`
  - `slice_concurrency_hard_max_reached` (function, line 427) `bool slice_concurrency_hard_max_reached(Slice *slice, Unit *ignore)`
  - `unit_notify` (function, line 245) `* unit_notify() will do that for us anyway. */ slice_set_state(s, SLICE_DEAD);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/dbus-slice.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/slice.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/shared/serialize.h`

## src/core/slice.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Slice` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct Slice { Unit meta;`
  - `slice_get_currently_active` (function, line 25) `unsigned slice_get_currently_active(Slice *slice, Unit *ignore, bool with_pending);`
  - `slice_concurrency_hard_max_reached` (function, line 27) `bool slice_concurrency_hard_max_reached(Slice *slice, Unit *ignore);`
  - `slice_concurrency_soft_max_reached` (function, line 28) `bool slice_concurrency_soft_max_reached(Slice *slice, Unit *ignore);`
  - `slice_vtable` (variable, line 21) `extern const UnitVTable slice_vtable;`
- Depends on: `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-slice.c`, `src/core/slice.c`, `src/core/transaction.c`, `src/test/test-engine.c`

## src/core/smack-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fdopen_unlocked_at` (function, line 25) `static int fdopen_unlocked_at(int dfd, const char *dir, const char *name, int *status, FILE **ret...`
  - `write_access2_rules` (function, line 50) `static int write_access2_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 81) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_cipso2_rules` (function, line 125) `static int write_cipso2_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 149) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_netlabel_rules` (function, line 187) `static int write_netlabel_rules(const char *srcdir)`
  - `FOREACH_DIRENT` (function, line 211) `FOREACH_DIRENT(entry, dir, return 0)`
  - `write_onlycap_list` (function, line 246) `static int write_onlycap_list(void)`
  - `mac_smack_setup` (function, line 304) `int mac_smack_setup(bool *loaded_policy)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/core/smack-setup.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/systemd/sd-messages.h`

## src/core/smack-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_smack_setup` (function, line 12) `int mac_smack_setup(bool *loaded_policy);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/main.c`, `src/core/smack-setup.c`

## src/core/socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketPeer` (struct, line 56)
  - `n_ref` (type_alias, line 55) `typedef struct SocketPeer { unsigned n_ref;`
  - `SOCKET_STATE_WITH_PROCESS` (function, line 87) `static bool SOCKET_STATE_WITH_PROCESS(SocketState state)`
  - `SOCKET_SERVICE_IS_ACTIVE` (function, line 101) `static bool SOCKET_SERVICE_IS_ACTIVE(Service *s, bool allow_finalize)`
  - `socket_init` (function, line 121) `static void socket_init(Unit *u)`
  - `socket_unwatch_control_pid` (function, line 152) `static void socket_unwatch_control_pid(Socket *s)`
  - `socket_port_close_auxiliary_fds` (function, line 157) `static void socket_port_close_auxiliary_fds(SocketPort *p)`
  - `socket_port_free` (function, line 165) `SocketPort* socket_port_free(SocketPort *p)`
  - `socket_free_ports` (function, line 178) `void socket_free_ports(Socket *s)`
  - `socket_done` (function, line 184) `static void socket_done(Unit *u)`
  - `socket_arm_timer` (function, line 221) `static int socket_arm_timer(Socket *s, bool relative, usec_t usec)`
  - `have_non_accept_socket` (function, line 227) `static bool have_non_accept_socket(Socket *s)`
  - `LIST_FOREACH` (function, line 233) `LIST_FOREACH(port, p, s->ports)`
  - `socket_add_mount_dependencies` (function, line 245) `static int socket_add_mount_dependencies(Socket *s)`
  - `LIST_FOREACH` (function, line 250) `LIST_FOREACH(port, p, s->ports)`
  - `socket_add_device_dependencies` (function, line 269) `static int socket_add_device_dependencies(Socket *s)`
  - `socket_add_default_dependencies` (function, line 281) `static int socket_add_default_dependencies(Socket *s)`
  - `socket_has_exec` (function, line 302) `static bool socket_has_exec(Socket *s)`
  - `socket_add_extras` (function, line 312) `static int socket_add_extras(Socket *s)`
  - `socket_find_symlink_target` (function, line 384) `static const char* socket_find_symlink_target(Socket *s)`
  - `LIST_FOREACH` (function, line 389) `LIST_FOREACH(port, p, s->ports)`
  - `socket_verify` (function, line 417) `static int socket_verify(Socket *s)`
  - `peer_address_hash_func` (function, line 442) `static void peer_address_hash_func(const SocketPeer *s, struct siphash *state)`
  - `peer_address_compare_func` (function, line 457) `static int peer_address_compare_func(const SocketPeer *x, const SocketPeer *y)`
  - `socket_load` (function, line 479) `static int socket_load(Unit *u)`
  - `socket_peer_dup` (function, line 500) `static SocketPeer* socket_peer_dup(const SocketPeer *q)`
  - `socket_peer_free` (function, line 519) `static SocketPeer* socket_peer_free(SocketPeer *p)`
  - `socket_acquire_peer` (function, line 530) `int socket_acquire_peer(Socket *s, int fd, SocketPeer **ret)`
  - `listen_lookup` (function, line 582) `static const char* listen_lookup(int family, int type)`
  - `socket_dump` (function, line 597) `static void socket_dump(Unit *u, FILE *f, const char *prefix)`
  - `LIST_FOREACH` (function, line 780) `LIST_FOREACH(port, p, s->ports)`
  - `instance_from_socket` (function, line 851) `static int instance_from_socket(
                int fd,
                unsigned nr,
           ...`
  - `socket_close_fds` (function, line 972) `static void socket_close_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 975) `LIST_FOREACH(port, p, s->ports)`
  - `socket_apply_socket_options` (function, line 1031) `static void socket_apply_socket_options(Socket *s, SocketPort *p, int fd)`
  - `socket_apply_fifo_options` (function, line 1177) `static void socket_apply_fifo_options(Socket *s, int fd)`
  - `fifo_address_create` (function, line 1194) `static int fifo_address_create(
                const char *path,
                mode_t director...`
  - `special_address_create` (function, line 1254) `static int special_address_create(const char *path, bool writable)`
  - `usbffs_address_create_at` (function, line 1274) `static int usbffs_address_create_at(int dfd, const char *name)`
  - `mq_address_create` (function, line 1295) `static int mq_address_create(
                const char *path,
                mode_t mq_mode,
 ...`
  - `socket_symlink` (function, line 1339) `static int socket_symlink(Socket *s)`
  - `STRV_FOREACH` (function, line 1348) `STRV_FOREACH(linkpath, s->symlinks)`
  - `usbffs_write_descs` (function, line 1368) `static int usbffs_write_descs(int fd, Service *s)`
  - `usbffs_dispatch_eps` (function, line 1384) `static int usbffs_dispatch_eps(SocketPort *p, int dfd)`
  - `FOREACH_ARRAY` (function, line 1399) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `socket_load_service_unit` (function, line 1421) `int socket_load_service_unit(Socket *s, int cfd, Unit **ret)`
  - `socket_determine_selinux_label` (function, line 1470) `static int socket_determine_selinux_label(Socket *s, char **ret)`
  - `socket_address_listen_do` (function, line 1493) `static int socket_address_listen_do(
                Socket *s,
                const SocketAddre...`
  - `fork_needed` (function, line 1524) `static bool fork_needed(const SocketAddress *address, Socket *s)`
  - `socket_address_listen_in_cgroup` (function, line 1545) `static int socket_address_listen_in_cgroup(
                Socket *s,
                const Sock...`
  - `socket_open_fds` (function, line 1658) `static int socket_open_fds(Socket *orig_s)`
  - `LIST_FOREACH` (function, line 1666) `LIST_FOREACH(port, p, s->ports)`
  - `socket_unwatch_fds` (function, line 1776) `static void socket_unwatch_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 1781) `LIST_FOREACH(port, p, s->ports)`
  - `socket_watch_fds` (function, line 1791) `static int socket_watch_fds(Socket *s)`
  - `LIST_FOREACH` (function, line 1796) `LIST_FOREACH(port, p, s->ports)`
  - `socket_check_open` (function, line 1831) `static int socket_check_open(Socket *s)`
  - `LIST_FOREACH` (function, line 1836) `LIST_FOREACH(port, p, s->ports)`
  - `socket_set_state` (function, line 1852) `static void socket_set_state(Socket *s, SocketState state)`
  - `socket_coldplug` (function, line 1896) `static int socket_coldplug(Unit *u)`
  - `socket_spawn` (function, line 1965) `static int socket_spawn(Socket *s, ExecCommand *c, PidRef *ret_pid)`
  - `socket_chown` (function, line 2024) `static int socket_chown(Socket *s, PidRef *ret_pid)`
  - `LIST_FOREACH` (function, line 2070) `LIST_FOREACH(port, p, s->ports)`
  - `socket_enter_dead` (function, line 2106) `static void socket_enter_dead(Socket *s, SocketResult f)`
  - `socket_enter_stop_post` (function, line 2130) `static void socket_enter_stop_post(Socket *s, SocketResult f)`
  - `state_to_kill_operation` (function, line 2155) `static int state_to_kill_operation(Socket *s, SocketState state)`
  - `socket_enter_signal` (function, line 2167) `static void socket_enter_signal(Socket *s, SocketState state, SocketResult f)`
  - `socket_enter_stop_pre` (function, line 2206) `static void socket_enter_stop_pre(Socket *s, SocketResult f)`
  - `flush_ports` (function, line 2231) `static void flush_ports(Socket *s)`
  - `LIST_FOREACH` (function, line 2237) `LIST_FOREACH(port, p, s->ports)`
  - `socket_enter_listening` (function, line 2250) `static void socket_enter_listening(Socket *s)`
  - `socket_enter_start_post` (function, line 2270) `static void socket_enter_start_post(Socket *s)`
  - `socket_enter_start_chown` (function, line 2292) `static void socket_enter_start_chown(Socket *s)`
  - `socket_enter_start_open` (function, line 2316) `static void socket_enter_start_open(Socket *s)`
  - `socket_enter_start_pre` (function, line 2339) `static void socket_enter_start_pre(Socket *s)`
  - `socket_may_defer` (function, line 2364) `static bool socket_may_defer(Socket *s)`
  - `socket_stop_notify` (function, line 2384) `static bool socket_stop_notify(Unit *u)`
  - `socket_enter_deferred` (function, line 2409) `static void socket_enter_deferred(Socket *s)`
  - `socket_enter_running` (function, line 2434) `static void socket_enter_running(Socket *s, int cfd_in)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2471) `UNIT_FOREACH_DEPENDENCY(other, UNIT(s), UNIT_ATOM_TRIGGERS)
                        if (unit_acti...`
  - `socket_run_next` (function, line 2588) `static void socket_run_next(Socket *s)`
  - `socket_start` (function, line 2612) `static int socket_start(Unit *u)`
  - `socket_stop` (function, line 2632) `static int socket_stop(Unit *u)`
  - `socket_serialize` (function, line 2668) `static int socket_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2684) `LIST_FOREACH(port, p, s->ports)`
  - `socket_deserialize_item` (function, line 2722) `static int socket_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2792) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2820) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2848) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2887) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2915) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `LIST_FOREACH` (function, line 2942) `LIST_FOREACH(port, p, s->ports)
                        if (p->fd < 0 &&
                        ...`
  - `socket_distribute_fds` (function, line 2961) `static void socket_distribute_fds(Unit *u, FDSet *fds)`
  - `LIST_FOREACH` (function, line 2964) `LIST_FOREACH(port, p, s->ports)`
  - `FDSET_FOREACH` (function, line 2973) `FDSET_FOREACH(fd, fds)`
  - `socket_active_state` (function, line 2983) `static UnitActiveState socket_active_state(Unit *u)`
  - `socket_sub_state_to_string` (function, line 2989) `static const char *socket_sub_state_to_string(Unit *u)`
  - `socket_port_to_address` (function, line 2995) `int socket_port_to_address(const SocketPort *p, char **ret)`
  - `socket_port_type_to_string` (function, line 3029) `const char* socket_port_type_to_string(SocketPort *p)`
  - `socket_port_type_from_string` (function, line 3073) `SocketType socket_port_type_from_string(const char *s)`
  - `socket_may_gc` (function, line 3090) `static bool socket_may_gc(Unit *u)`
  - `socket_accept_do` (function, line 3096) `static int socket_accept_do(Socket *s, int fd)`
  - `socket_accept_in_cgroup` (function, line 3110) `static int socket_accept_in_cgroup(Socket *s, SocketPort *p, int fd)`
  - `socket_dispatch_io` (function, line 3185) `static int socket_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `socket_sigchld_event` (function, line 3225) `static void socket_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `socket_dispatch_timer` (function, line 3331) `static int socket_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `socket_collect_fds` (function, line 3410) `int socket_collect_fds(Socket *s, int **ret)`
  - `LIST_FOREACH` (function, line 3418) `LIST_FOREACH(port, p, s->ports)`
  - `LIST_FOREACH` (function, line 3433) `LIST_FOREACH(port, p, s->ports)`
  - `socket_reset_failed` (function, line 3446) `static void socket_reset_failed(Unit *u)`
  - `socket_connection_unref` (function, line 3458) `void socket_connection_unref(Socket *s)`
  - `socket_trigger_notify` (function, line 3472) `static void socket_trigger_notify(Unit *u, Unit *other)`
  - `socket_handoff_timestamp` (function, line 3507) `static void socket_handoff_timestamp(
                Unit *u,
                const struct ucred...`
  - `socket_get_timeout` (function, line 3523) `static int socket_get_timeout(Unit *u, usec_t *timeout)`
  - `socket_fdname` (function, line 3541) `const char* socket_fdname(Socket *s)`
  - `socket_control_pid` (function, line 3556) `static PidRef* socket_control_pid(Unit *u)`
  - `socket_clean` (function, line 3560) `static int socket_clean(Unit *u, ExecCleanMask mask)`
  - `socket_can_clean` (function, line 3603) `static int socket_can_clean(Unit *u, ExecCleanMask *ret)`
  - `socket_test_startable` (function, line 3609) `static int socket_test_startable(Unit *u)`
  - `socket_timestamping_from_string_harder` (function, line 3676) `SocketTimestamping socket_timestamping_from_string_harder(const char *s)`
  - `log_socket_option_errno` (macro, line 1019) `#define log_socket_option_errno(s, e, option)`
  - `log_address_error_errno` (macro, line 1516) `#define log_address_error_errno(u, address, error, fmt)`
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
  - `socket_peer_ref` (function, line 182) `SocketPeer *socket_peer_ref(SocketPeer *p);`
  - `socket_peer_unref` (function, line 183) `SocketPeer *socket_peer_unref(SocketPeer *p);`
  - `socket_acquire_peer` (function, line 184) `int socket_acquire_peer(Socket *s, int fd, SocketPeer **ret);`
  - `socket_collect_fds` (function, line 189) `int socket_collect_fds(Socket *s, int **ret);`
  - `socket_connection_unref` (function, line 192) `void socket_connection_unref(Socket *s);`
  - `socket_port_free` (function, line 194) `SocketPort* socket_port_free(SocketPort *p);`
  - `socket_free_ports` (function, line 197) `void socket_free_ports(Socket *s);`
  - `socket_port_to_address` (function, line 199) `int socket_port_to_address(const SocketPort *p, char **ret);`
  - `socket_load_service_unit` (function, line 201) `int socket_load_service_unit(Socket *s, int cfd, Unit **ret);`
  - `socket_fdname` (function, line 203) `const char* socket_fdname(Socket *s);`
  - `socket_vtable` (variable, line 205) `extern const UnitVTable socket_vtable;`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/unit.h`, `src/shared/socket-label.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-socket.c`, `src/core/service.c`, `src/core/socket.c`

## src/core/swap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SWAP_STATE_WITH_PROCESS` (function, line 51) `static bool SWAP_STATE_WITH_PROCESS(SwapState state)`
  - `swap_active_state` (function, line 61) `static UnitActiveState swap_active_state(Unit *u)`
  - `swap_sub_state_to_string` (function, line 67) `static const char *swap_sub_state_to_string(Unit *u)`
  - `swap_may_gc` (function, line 73) `static bool swap_may_gc(Unit *u)`
  - `swap_is_extrinsic` (function, line 82) `static bool swap_is_extrinsic(Unit *u)`
  - `swap_unset_proc_swaps` (function, line 88) `static void swap_unset_proc_swaps(Swap *s)`
  - `swap_set_devnode` (function, line 98) `static int swap_set_devnode(Swap *s, const char *devnode)`
  - `swap_init` (function, line 137) `static void swap_init(Unit *u)`
  - `swap_unwatch_control_pid` (function, line 153) `static void swap_unwatch_control_pid(Swap *s)`
  - `swap_done` (function, line 158) `static void swap_done(Unit *u)`
  - `swap_arm_timer` (function, line 178) `static int swap_arm_timer(Swap *s, bool relative, usec_t usec)`
  - `swap_get_parameters` (function, line 184) `static SwapParameters* swap_get_parameters(Swap *s)`
  - `swap_add_device_dependencies` (function, line 196) `static int swap_add_device_dependencies(Swap *s)`
  - `swap_add_default_dependencies` (function, line 225) `static int swap_add_default_dependencies(Swap *s)`
  - `swap_verify` (function, line 248) `static int swap_verify(Swap *s)`
  - `swap_load_devnode` (function, line 265) `static int swap_load_devnode(Swap *s)`
  - `swap_add_extras` (function, line 285) `static int swap_add_extras(Swap *s)`
  - `swap_load` (function, line 347) `static int swap_load(Unit *u)`
  - `swap_setup_unit` (function, line 370) `static int swap_setup_unit(
                Manager *m,
                const char *what,
       ...`
  - `swap_process_new` (function, line 446) `static void swap_process_new(Manager *m, const char *device, int prio, bool set_flags)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 472) `FOREACH_DEVICE_DEVLINK(d, devlink)`
  - `swap_set_state` (function, line 490) `static void swap_set_state(Swap *s, SwapState state)`
  - `swap_coldplug` (function, line 523) `static int swap_coldplug(Unit *u)`
  - `swap_dump` (function, line 558) `static void swap_dump(Unit *u, FILE *f, const char *prefix)`
  - `swap_spawn` (function, line 625) `static int swap_spawn(Swap *s, ExecCommand *c, PidRef *ret_pid)`
  - `swap_enter_dead` (function, line 668) `static void swap_enter_dead(Swap *s, SwapResult f)`
  - `swap_enter_active` (function, line 686) `static void swap_enter_active(Swap *s, SwapResult f)`
  - `swap_enter_dead_or_active` (function, line 695) `static void swap_enter_dead_or_active(Swap *s, SwapResult f)`
  - `state_to_kill_operation` (function, line 708) `static int state_to_kill_operation(Swap *s, SwapState state)`
  - `swap_enter_signal` (function, line 719) `static void swap_enter_signal(Swap *s, SwapState state, SwapResult f)`
  - `swap_enter_activating` (function, line 752) `static void swap_enter_activating(Swap *s)`
  - `swap_enter_deactivating` (function, line 820) `static void swap_enter_deactivating(Swap *s)`
  - `swap_cycle_clear` (function, line 852) `static void swap_cycle_clear(Swap *s)`
  - `swap_start` (function, line 862) `static int swap_start(Unit *u)`
  - `swap_stop` (function, line 888) `static int swap_stop(Unit *u)`
  - `swap_serialize` (function, line 922) `static int swap_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `swap_deserialize_item` (function, line 938) `static int swap_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `swap_sigchld_event` (function, line 980) `static void swap_sigchld_event(Unit *u, pid_t pid, int code, int status)`
  - `swap_dispatch_timer` (function, line 1056) `static int swap_dispatch_timer(sd_event_source *source, usec_t usec, void *userdata)`
  - `swap_load_proc_swaps` (function, line 1105) `static int swap_load_proc_swaps(Manager *m, bool set_flags)`
  - `swap_process_proc_swaps` (function, line 1143) `static int swap_process_proc_swaps(Manager *m)`
  - `LIST_FOREACH` (function, line 1151) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_SWAP])`
  - `LIST_FOREACH` (function, line 1164) `LIST_FOREACH(units_by_type, u, m->units_by_type[UNIT_SWAP])`
  - `swap_dispatch_io` (function, line 1219) `static int swap_dispatch_io(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `swap_following` (function, line 1227) `static Unit* swap_following(Unit *u)`
  - `LIST_FOREACH_BACKWARDS` (function, line 1251) `LIST_FOREACH_BACKWARDS(same_devnode, other, s->same_devnode_prev)`
  - `swap_following_set` (function, line 1262) `static int swap_following_set(Unit *u, Set **ret)`
  - `LIST_FOREACH_OTHERS` (function, line 1278) `LIST_FOREACH_OTHERS(same_devnode, other, s)`
  - `swap_shutdown` (function, line 1288) `static void swap_shutdown(Manager *m)`
  - `swap_enumerate` (function, line 1296) `static void swap_enumerate(Manager *m)`
  - `swap_process_device_new` (function, line 1340) `int swap_process_device_new(Manager *m, sd_device *dev)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 1362) `FOREACH_DEVICE_DEVLINK(dev, devlink)`
  - `swap_process_device_remove` (function, line 1383) `int swap_process_device_remove(Manager *m, sd_device *dev)`
  - `swap_reset_failed` (function, line 1399) `static void swap_reset_failed(Unit *u)`
  - `swap_handoff_timestamp` (function, line 1409) `static void swap_handoff_timestamp(
                Unit *u,
                const struct ucred *...`
  - `swap_get_timeout` (function, line 1425) `static int swap_get_timeout(Unit *u, usec_t *timeout)`
  - `swap_supported` (function, line 1443) `static bool swap_supported(void)`
  - `swap_control_pid` (function, line 1458) `static PidRef* swap_control_pid(Unit *u)`
  - `swap_clean` (function, line 1462) `static int swap_clean(Unit *u, ExecCleanMask mask)`
  - `swap_can_clean` (function, line 1505) `static int swap_can_clean(Unit *u, ExecCleanMask *ret)`
  - `swap_test_startable` (function, line 1511) `static int swap_test_startable(Unit *u)`
  - `swap_get_priority` (function, line 1528) `int swap_get_priority(const Swap *s)`
  - `swap_get_options` (function, line 1540) `const char* swap_get_options(const Swap *s)`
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
  - `swap_process_device_new` (function, line 91) `int swap_process_device_new(Manager *m, sd_device *dev);`
  - `swap_process_device_remove` (function, line 92) `int swap_process_device_remove(Manager *m, sd_device *dev);`
  - `swap_get_priority` (function, line 94) `int swap_get_priority(const Swap *s);`
  - `swap_get_options` (function, line 95) `const char* swap_get_options(const Swap *s);`
  - `swap_vtable` (variable, line 89) `extern const UnitVTable swap_vtable;`
- Depends on: `src/basic/pidref.h`, `src/core/cgroup.h`, `src/core/core-forward.h`, `src/core/execute.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-swap.c`, `src/core/device.c`, `src/core/swap.c`, `src/shutdown/detach-swap.c`, `src/test/test-tables.c`

## src/core/taint.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `short_uid_gid_range` (function, line 19) `static int short_uid_gid_range(UIDRangeUsernsMode mode)`
  - `taint_strv` (function, line 35) `char** taint_strv(void)`
  - `taint_string` (function, line 85) `char* taint_string(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/uid-range.h`, `src/core/taint.h`, `src/shared/clock-util.h`

## src/core/taint.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `taint_strv` (function, line 4) `char** taint_strv(void);`
  - `taint_string` (function, line 5) `char* taint_string(void);`
- Imported by: `src/core/dbus-manager.c`, `src/core/manager.c`, `src/core/taint.c`, `src/core/varlink-manager.c`, `src/test/test-taint.c`

## src/core/target.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `target_set_state` (function, line 17) `static void target_set_state(Target *t, TargetState state)`
  - `target_add_default_dependencies` (function, line 35) `static int target_add_default_dependencies(Target *t)`
  - `FOREACH_ARRAY` (function, line 57) `FOREACH_ARRAY(i, others, n_others)`
  - `target_load` (function, line 70) `static int target_load(Unit *u)`
  - `target_coldplug` (function, line 85) `static int target_coldplug(Unit *u)`
  - `target_dump` (function, line 96) `static void target_dump(Unit *u, FILE *f, const char *prefix)`
  - `target_start` (function, line 107) `static int target_start(Unit *u)`
  - `target_stop` (function, line 121) `static int target_stop(Unit *u)`
  - `target_serialize` (function, line 130) `static int target_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `target_deserialize_item` (function, line 140) `static int target_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `target_active_state` (function, line 162) `static UnitActiveState target_active_state(Unit *u)`
  - `target_sub_state_to_string` (function, line 168) `static const char *target_sub_state_to_string(Unit *u)`
- Depends on: `src/basic/special.h`, `src/basic/string-util.h`, `src/core/dbus-unit.h`, `src/core/target.h`, `src/core/unit.h`, `src/include/musl/stdio.h`, `src/shared/serialize.h`

## src/core/target.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Target` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct Target { Unit meta;`
  - `target_vtable` (variable, line 13) `extern const UnitVTable target_vtable;`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/target.c`

## src/core/timer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `timer_init` (function, line 38) `static void timer_init(Unit *u)`
  - `timer_free_values` (function, line 49) `void timer_free_values(Timer *t)`
  - `timer_done` (function, line 60) `static void timer_done(Unit *u)`
  - `timer_verify` (function, line 71) `static int timer_verify(Timer *t)`
  - `timer_add_default_dependencies` (function, line 81) `static int timer_add_default_dependencies(Timer *t)`
  - `LIST_FOREACH` (function, line 98) `LIST_FOREACH(value, v, t->values)`
  - `FOREACH_STRING` (function, line 102) `FOREACH_STRING(target, SPECIAL_TIME_SYNC_TARGET, SPECIAL_TIME_SET_TARGET)`
  - `timer_add_trigger_dependencies` (function, line 115) `static int timer_add_trigger_dependencies(Timer *t)`
  - `timer_setup_persistent` (function, line 131) `static int timer_setup_persistent(Timer *t)`
  - `timer_get_fixed_delay_hash` (function, line 171) `static uint64_t timer_get_fixed_delay_hash(Timer *t)`
  - `timer_load` (function, line 201) `static int timer_load(Unit *u)`
  - `timer_dump` (function, line 230) `static void timer_dump(Unit *u, FILE *f, const char *prefix)`
  - `LIST_FOREACH` (function, line 263) `LIST_FOREACH(value, v, t->values)
                if (v->base == TIMER_CALENDAR)`
  - `timer_set_state` (function, line 282) `static void timer_set_state(Timer *t, TimerState state)`
  - `timer_coldplug` (function, line 308) `static int timer_coldplug(Unit *u)`
  - `timer_enter_dead` (function, line 324) `static void timer_enter_dead(Timer *t, TimerResult f)`
  - `timer_enter_elapsed` (function, line 334) `static void timer_enter_elapsed(Timer *t, bool leave_around)`
  - `add_random_delay` (function, line 351) `static void add_random_delay(Timer *t, usec_t *v)`
  - `timer_enter_waiting` (function, line 372) `static void timer_enter_waiting(Timer *t, bool time_change)`
  - `LIST_FOREACH` (function, line 390) `LIST_FOREACH(value, v, t->values)`
  - `timer_enter_running` (function, line 619) `static void timer_enter_running(Timer *t)`
  - `timer_start` (function, line 665) `static int timer_start(Unit *u)`
  - `timer_stop` (function, line 706) `static int timer_stop(Unit *u)`
  - `timer_serialize` (function, line 715) `static int timer_serialize(Unit *u, FILE *f, FDSet *fds)`
  - `timer_deserialize_item` (function, line 733) `static int timer_deserialize_item(Unit *u, const char *key, const char *value, FDSet *fds)`
  - `timer_active_state` (function, line 768) `static UnitActiveState timer_active_state(Unit *u)`
  - `timer_sub_state_to_string` (function, line 774) `static const char *timer_sub_state_to_string(Unit *u)`
  - `timer_dispatch` (function, line 780) `static int timer_dispatch(sd_event_source *s, uint64_t usec, void *userdata)`
  - `timer_trigger_notify` (function, line 791) `static void timer_trigger_notify(Unit *u, Unit *other)`
  - `timer_reset_failed` (function, line 830) `static void timer_reset_failed(Unit *u)`
  - `timer_time_change` (function, line 839) `static void timer_time_change(Unit *u)`
  - `timer_timezone_change` (function, line 863) `static void timer_timezone_change(Unit *u)`
  - `timer_clean` (function, line 878) `static int timer_clean(Unit *u, ExecCleanMask mask)`
  - `timer_can_clean` (function, line 903) `static int timer_can_clean(Unit *u, ExecCleanMask *ret)`
  - `timer_test_startable` (function, line 912) `static int timer_test_startable(Unit *u)`
  - `activation_details_timer_serialize` (function, line 929) `static void activation_details_timer_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_timer_deserialize` (function, line 938) `static int activation_details_timer_deserialize(const char *key, const char *value, ActivationDet...`
  - `activation_details_timer_append_env` (function, line 961) `static int activation_details_timer_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_timer_append_pair` (function, line 982) `static int activation_details_timer_append_pair(const ActivationDetails *details, char ***strv)`
  - `timer_next_elapse_monotonic` (function, line 1011) `uint64_t timer_next_elapse_monotonic(const Timer *t)`
  - `timer_base_to_usec_string` (function, line 1029) `char* timer_base_to_usec_string(TimerBase i)`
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
  - `timer_next_elapse_monotonic` (function, line 74) `uint64_t timer_next_elapse_monotonic(const Timer *t);`
  - `timer_free_values` (function, line 76) `void timer_free_values(Timer *t);`
  - `timer_base_to_usec_string` (function, line 83) `char* timer_base_to_usec_string(TimerBase i);`
  - `timer_vtable` (variable, line 78) `extern const UnitVTable timer_vtable;`
  - `activation_details_timer_vtable` (variable, line 79) `extern const ActivationDetailsVTable activation_details_timer_vtable;`
  - `TIMER_MONOTONIC_CLOCK` (macro, line 72) `#define TIMER_MONOTONIC_CLOCK(t)`
- Depends on: `src/core/core-forward.h`, `src/core/unit.h`
- Imported by: `src/core/all-units.h`, `src/core/dbus-timer.c`, `src/core/timer.c`, `src/test/test-tables.c`

## src/core/transaction.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `transaction_delete_job` (function, line 24) `static void transaction_delete_job(Transaction *tr, Job *j, bool delete_dependencies)`
  - `transaction_delete_unit` (function, line 35) `static void transaction_delete_unit(Transaction *tr, Unit *u)`
  - `transaction_abort` (function, line 44) `static void transaction_abort(Transaction *tr)`
  - `transaction_find_jobs_that_matter_to_anchor` (function, line 55) `static void transaction_find_jobs_that_matter_to_anchor(Job *j, unsigned generation)`
  - `LIST_FOREACH` (function, line 65) `LIST_FOREACH(subject, l, j->subject_list)`
  - `transaction_merge_and_delete_job` (function, line 79) `static void transaction_merge_and_delete_job(Transaction *tr, Job *j, Job *other, JobType t)`
  - `LIST_FOREACH` (function, line 96) `LIST_FOREACH(subject, l, other->subject_list)`
  - `LIST_FOREACH` (function, line 112) `LIST_FOREACH(object, l, other->object_list)`
  - `job_is_conflicted_by` (function, line 132) `static bool job_is_conflicted_by(Job *j)`
  - `delete_one_unmergeable_job` (function, line 144) `static int delete_one_unmergeable_job(Transaction *tr, Job *job)`
  - `LIST_FOREACH` (function, line 153) `LIST_FOREACH(transaction, j, job)
                LIST_FOREACH(transaction, k, j->transaction_next)`
  - `transaction_ensure_mergeable` (function, line 213) `static int transaction_ensure_mergeable(Transaction *tr, bool matters_to_anchor, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 219) `HASHMAP_FOREACH(j, tr->jobs)`
  - `LIST_FOREACH` (function, line 226) `LIST_FOREACH(transaction, k, j->transaction_next)`
  - `transaction_merge_jobs` (function, line 252) `static int transaction_merge_jobs(Transaction *tr, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 269) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_drop_redundant` (function, line 292) `static void transaction_drop_redundant(Transaction *tr)`
  - `HASHMAP_FOREACH` (function, line 305) `HASHMAP_FOREACH(j, tr->jobs)`
  - `LIST_FOREACH` (function, line 308) `LIST_FOREACH(transaction, k, j)
                                if (tr->anchor_job == k ||
      ...`
  - `job_matters_to_anchor` (function, line 327) `static bool job_matters_to_anchor(Job *job)`
  - `transaction_verify_order_one` (function, line 340) `static int transaction_verify_order_one(Transaction *tr, Job *j, Job *from, unsigned generation, ...`
  - `job_compare` (function, line 459) `* ordering dependencies and we test with job_compare() whether it is the 'before' edge in the job...`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 464) `UNIT_FOREACH_DEPENDENCY(u, j->unit, *d)`
  - `transaction_verify_order` (function, line 493) `static int transaction_verify_order(Transaction *tr, unsigned *generation, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 505) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_collect_garbage` (function, line 514) `static void transaction_collect_garbage(Transaction *tr)`
  - `HASHMAP_FOREACH` (function, line 526) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_is_destructive` (function, line 546) `static int transaction_is_destructive(Transaction *tr, JobMode mode, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 553) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_minimize_impact` (function, line 570) `static int transaction_minimize_impact(Transaction *tr, JobMode mode, sd_bus_error *e)`
  - `HASHMAP_FOREACH` (function, line 581) `rescan:
        HASHMAP_FOREACH(head, tr->jobs)`
  - `LIST_FOREACH` (function, line 582) `LIST_FOREACH(transaction, j, head)`
  - `transaction_apply` (function, line 632) `static int transaction_apply(
                Transaction *tr,
                Manager *m,
      ...`
  - `HASHMAP_FOREACH` (function, line 649) `HASHMAP_FOREACH(j, m->jobs)`
  - `HASHMAP_FOREACH` (function, line 664) `HASHMAP_FOREACH(j, tr->jobs)`
  - `transaction_activate` (function, line 711) `int transaction_activate(
                Transaction *tr,
                Manager *m,
          ...`
  - `transaction_add_one_job` (function, line 805) `static Job* transaction_add_one_job(Transaction *tr, JobType type, Unit *unit, bool *is_new)`
  - `LIST_FOREACH` (function, line 816) `LIST_FOREACH(transaction, i, f)`
  - `transaction_unlink_job` (function, line 848) `static void transaction_unlink_job(Transaction *tr, Job *j, bool delete_dependencies)`
  - `transaction_add_propagate_reload_jobs` (function, line 882) `void transaction_add_propagate_reload_jobs(
                Transaction *tr,
                Unit...`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 895) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, unit, UNIT_ATOM_PROPAGATES_RELOAD_TO)`
  - `job_type_propagate_stop_graceful` (function, line 910) `static JobType job_type_propagate_stop_graceful(Job *j)`
  - `LIST_FOREACH` (function, line 918) `LIST_FOREACH(transaction, i, j)
                switch (i->type)`
  - `transaction_add_job_and_dependencies` (function, line 941) `int transaction_add_job_and_dependencies(
                Transaction *tr,
                JobTyp...`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1055) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_START)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1065) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_START_IGNORED)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1078) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_VERIFY)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1088) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_STOP)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1098) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PULL_IN_STOP_IGNORED)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1112) `UNIT_FOREACH_DEPENDENCY_SAFE(dep, job->unit, UNIT_ATOM_PROPAGATE_STOP)`
  - `shall_stop_on_isolate` (function, line 1170) `static bool shall_stop_on_isolate(Transaction *tr, Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1183) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_TRIGGERED_BY)`
  - `LIST_FOREACH` (function, line 1191) `LIST_FOREACH(transaction, j, other_job)
                        if (j->type == JOB_STOP)`
  - `transaction_add_isolate_jobs` (function, line 1206) `int transaction_add_isolate_jobs(Transaction *tr, Manager *m)`
  - `HASHMAP_FOREACH_KEY` (function, line 1214) `HASHMAP_FOREACH_KEY(u, k, m->units)`
  - `transaction_add_triggering_jobs` (function, line 1236) `int transaction_add_triggering_jobs(Transaction *tr, Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 1243) `UNIT_FOREACH_DEPENDENCY_SAFE(trigger, u, UNIT_ATOM_TRIGGERED_BY)`
  - `transaction_new` (function, line 1262) `Transaction* transaction_new(bool irreversible, uint64_t id)`
  - `transaction_free` (function, line 1282) `Transaction* transaction_free(Transaction *tr)`
  - `transaction_abort_and_free` (function, line 1292) `Transaction* transaction_abort_and_free(Transaction *tr)`
  - `itself` (function, line 960) `* jobs are spawned as part of coldplugging itself (see e. g. path_coldplug()). This way, we * "recursively" coldplug units, ensuring that we do not look at state of not-yet-coldplugged units. */ if (M`
  - `CYCLIC_TRANSACTIONS_MAX` (macro, line 19) `#define CYCLIC_TRANSACTIONS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/hash-funcs.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/dbus-unit.h`, `src/core/manager.h`, `src/core/slice.h`, `src/core/transaction.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/core/transaction.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transaction` (struct, line 6)
  - `TransactionAddFlags` (enum, line 20)
  - `transaction_new` (function, line 15) `Transaction* transaction_new(bool irreversible, uint64_t id);`
  - `transaction_free` (function, line 16) `Transaction* transaction_free(Transaction *tr);`
  - `transaction_abort_and_free` (function, line 17) `Transaction* transaction_abort_and_free(Transaction *tr);`
  - `transaction_add_propagate_reload_jobs` (function, line 38) `void transaction_add_propagate_reload_jobs( Transaction *tr, Unit *unit, Job *by, TransactionAddFlags flags);`
  - `transaction_add_isolate_jobs` (function, line 44) `int transaction_add_isolate_jobs(Transaction *tr, Manager *m);`
  - `transaction_add_triggering_jobs` (function, line 45) `int transaction_add_triggering_jobs(Transaction *tr, Unit *u);`
  - `transaction_add_job_and_dependencies` (function, line 47) `int transaction_add_job_and_dependencies( Transaction *tr, JobType type, Unit *unit, Job *by, TransactionAddFlags flags, sd_bus_error *e);`
  - `transaction_activate` (function, line 55) `int transaction_activate(Transaction *tr, Manager *m, JobMode mode, Set *affected, sd_bus_error *e);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-unit.c`, `src/core/manager.c`, `src/core/service.c`, `src/core/transaction.c`

## src/core/unit-dependency-atom.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_dependency_to_atom` (function, line 103) `UnitDependencyAtom unit_dependency_to_atom(UnitDependency d)`
  - `unit_dependency_from_unique_atom` (function, line 112) `UnitDependency unit_dependency_from_unique_atom(UnitDependencyAtom atom)`
- Depends on: `src/basic/unit-def.h`, `src/core/unit-dependency-atom.h`

## src/core/unit-dependency-atom.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnitDependencyAtom` (enum, line 8)
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/unit-dependency-atom.c`, `src/core/unit.h`

## src/core/unit-printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `specifier_prefix_and_instance` (function, line 17) `static int specifier_prefix_and_instance(char specifier, const void *data, const char *root, cons...`
  - `specifier_prefix` (function, line 23) `static int specifier_prefix(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_prefix_unescaped` (function, line 29) `static int specifier_prefix_unescaped(char specifier, const void *data, const char *root, const v...`
  - `specifier_instance_unescaped` (function, line 41) `static int specifier_instance_unescaped(char specifier, const void *data, const char *root, const...`
  - `specifier_last_component` (function, line 47) `static int specifier_last_component(char specifier, const void *data, const char *root, const voi...`
  - `specifier_last_component_unescaped` (function, line 65) `static int specifier_last_component_unescaped(char specifier, const void *data, const char *root,...`
  - `specifier_filename` (function, line 76) `static int specifier_filename(char specifier, const void *data, const char *root, const void *use...`
  - `bad_specifier` (function, line 85) `static void bad_specifier(const Unit *u, char specifier)`
  - `specifier_cgroup` (function, line 89) `static int specifier_cgroup(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_cgroup_root` (function, line 97) `static int specifier_cgroup_root(char specifier, const void *data, const char *root, const void *...`
  - `specifier_cgroup_slice` (function, line 105) `static int specifier_cgroup_slice(char specifier, const void *data, const char *root, const void ...`
  - `specifier_special_directory` (function, line 117) `static int specifier_special_directory(char specifier, const void *data, const char *root, const ...`
  - `specifier_credentials_dir` (function, line 123) `static int specifier_credentials_dir(char specifier, const void *data, const char *root, const vo...`
  - `specifier_shared_data_dir` (function, line 137) `static int specifier_shared_data_dir(char specifier, const void *data, const char *root, const vo...`
  - `unit_name_printf` (function, line 145) `int unit_name_printf(const Unit *u, const char *format, char **ret)`
  - `unit_full_printf_full` (function, line 177) `int unit_full_printf_full(const Unit *u, const char *format, size_t max_length, char **ret)`
  - `unit_full_printf` (function, line 247) `int unit_full_printf(const Unit *u, const char *text, char **ret)`
  - `unit_path_printf` (function, line 251) `int unit_path_printf(const Unit *u, const char *text, char **ret)`
  - `unit_fd_printf` (function, line 255) `int unit_fd_printf(const Unit *u, const char *text, char **ret)`
  - `unit_cred_printf` (function, line 259) `int unit_cred_printf(const Unit *u, const char *text, char **ret)`
  - `unit_env_printf` (function, line 263) `int unit_env_printf(const Unit *u, const char *text, char **ret)`
  - `codes` (function, line 179) `* additional codes (which are likely not suitable for unescaped inclusion in unit names): * * %f: the unescaped instance if set, otherwise the id unescaped as path * * %c: cgroup path of unit (depreca`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/core/manager.h`, `src/core/unit-printf.h`, `src/core/unit.h`, `src/shared/creds-util.h`, `src/shared/specifier.h`, `src/systemd/sd-path.h`

## src/core/unit-printf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_name_printf` (function, line 6) `int unit_name_printf(const Unit *u, const char *format, char **ret);`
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
  - `serialize_markers` (function, line 26) `static int serialize_markers(FILE *f, unsigned markers)`
  - `deserialize_markers` (function, line 41) `static int deserialize_markers(Unit *u, const char *value)`
  - `unit_serialize_state` (function, line 63) `int unit_serialize_state(Unit *u, FILE *f, FDSet *fds, bool switching_root)`
  - `unit_deserialize_job` (function, line 152) `static int unit_deserialize_job(Unit *u, FILE *f)`
  - `unit_deserialize_state` (function, line 201) `int unit_deserialize_state(Unit *u, FILE *f, FDSet *fds)`
  - `unit_deserialize_state_skip` (function, line 386) `int unit_deserialize_state_skip(FILE *f)`
  - `print_unit_dependency_mask` (function, line 408) `static void print_unit_dependency_mask(FILE *f, const char *kind, UnitDependencyMask mask, bool *...`
  - `FOREACH_ELEMENT` (function, line 428) `FOREACH_ELEMENT(i, table)`
  - `unit_dump` (function, line 449) `void unit_dump(Unit *u, FILE *f, const char *prefix)`
  - `HASHMAP_FOREACH_KEY` (function, line 621) `HASHMAP_FOREACH_KEY(di.data, other, unit_get_dependencies(u, d))`
  - `HASHMAP_FOREACH_KEY` (function, line 638) `HASHMAP_FOREACH_KEY(di.data, path, u->mounts_for[type])`
  - `MATCH_DESERIALIZE` (macro, line 175) `#define MATCH_DESERIALIZE(key, l, v, parse_func, target)`
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 189) `#define MATCH_DESERIALIZE_IMMEDIATE(key, l, v, parse_func, target)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/core/cgroup.h`, `src/core/dbus.h`, `src/core/unit-serialize.h`, `src/core/unit.h`, `src/shared/condition.h`, `src/shared/serialize.h`, `src/systemd/sd-bus.h`

## src/core/unit-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_serialize_state` (function, line 9) `int unit_serialize_state(Unit *u, FILE *f, FDSet *fds, bool switching_root);`
  - `unit_deserialize_state` (function, line 10) `int unit_deserialize_state(Unit *u, FILE *f, FDSet *fds);`
  - `unit_deserialize_state_skip` (function, line 11) `int unit_deserialize_state_skip(FILE *f);`
  - `unit_dump` (function, line 13) `void unit_dump(Unit *u, FILE *f, const char *prefix);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/core/fuzz-unit-file.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/unit-serialize.c`, `src/test/test-bpf-firewall.c`, `src/test/test-engine.c`

## src/core/unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NotifyDependencyFlags` (enum, line 3074)
  - `unit_new` (function, line 95) `Unit* unit_new(Manager *m, size_t size)`
  - `unit_new_for_name` (function, line 131) `int unit_new_for_name(Manager *m, size_t size, const char *name, Unit **ret)`
  - `unit_has_name` (function, line 148) `bool unit_has_name(const Unit *u, const char *name)`
  - `unit_init` (function, line 156) `static void unit_init(Unit *u)`
  - `unit_add_alias` (function, line 216) `static int unit_add_alias(Unit *u, char *donated_name)`
  - `unit_add_name` (function, line 229) `int unit_add_name(Unit *u, const char *text)`
  - `unit_choose_id` (function, line 324) `int unit_choose_id(Unit *u, const char *name)`
  - `unit_set_description` (function, line 364) `int unit_set_description(Unit *u, const char *description)`
  - `unit_success_failure_handler_has_jobs` (function, line 378) `static bool unit_success_failure_handler_has_jobs(Unit *unit)`
  - `unit_release_resources` (function, line 392) `void unit_release_resources(Unit *u)`
  - `unit_may_gc` (function, line 419) `bool unit_may_gc(Unit *u)`
  - `unit_add_to_load_queue` (function, line 492) `void unit_add_to_load_queue(Unit *u)`
  - `unit_add_to_cleanup_queue` (function, line 503) `void unit_add_to_cleanup_queue(Unit *u)`
  - `unit_add_to_gc_queue` (function, line 513) `void unit_add_to_gc_queue(Unit *u)`
  - `unit_add_to_dbus_queue` (function, line 526) `void unit_add_to_dbus_queue(Unit *u)`
  - `unit_submit_to_stop_when_unneeded_queue` (function, line 545) `void unit_submit_to_stop_when_unneeded_queue(Unit *u)`
  - `unit_submit_to_start_when_upheld_queue` (function, line 561) `void unit_submit_to_start_when_upheld_queue(Unit *u)`
  - `unit_submit_to_stop_when_bound_queue` (function, line 577) `void unit_submit_to_stop_when_bound_queue(Unit *u)`
  - `unit_can_release_resources` (function, line 593) `static bool unit_can_release_resources(Unit *u)`
  - `unit_submit_to_release_resources_queue` (function, line 608) `void unit_submit_to_release_resources_queue(Unit *u)`
  - `unit_add_to_stop_notify_queue` (function, line 627) `void unit_add_to_stop_notify_queue(Unit *u)`
  - `unit_remove_from_stop_notify_queue` (function, line 639) `void unit_remove_from_stop_notify_queue(Unit *u)`
  - `unit_clear_dependencies` (function, line 649) `static void unit_clear_dependencies(Unit *u)`
  - `unit_remove_transient` (function, line 673) `static void unit_remove_transient(Unit *u)`
  - `STRV_FOREACH` (function, line 682) `STRV_FOREACH(i, u->dropin_paths)`
  - `unit_free_mounts_for` (function, line 715) `static void unit_free_mounts_for(Unit *u)`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 728) `PATH_FOREACH_PREFIX_MORE(s, path)`
  - `unit_done` (function, line 750) `static void unit_done(Unit *u)`
  - `unit_free` (function, line 771) `Unit* unit_free(Unit *u)`
  - `unit_active_state` (function, line 905) `UnitActiveState unit_active_state(Unit *u)`
  - `unit_sub_state_to_string` (function, line 918) `const char* unit_sub_state_to_string(Unit *u)`
  - `unit_merge_names` (function, line 924) `static int unit_merge_names(Unit *u, Unit *other)`
  - `unit_reserve_dependencies` (function, line 950) `static int unit_reserve_dependencies(Unit *u, Unit *other)`
  - `complete_move` (function, line 982) `* complete_move(). */

        HASHMAP_FOREACH_KEY(deps, d, u->dependencies)`
  - `unit_should_warn_about_dependency` (function, line 997) `static bool unit_should_warn_about_dependency(UnitDependency dependency)`
  - `unit_per_dependency_type_hashmap_update` (function, line 1010) `static int unit_per_dependency_type_hashmap_update(
                Hashmap *per_type,
          ...`
  - `unit_merge_dependencies` (function, line 1051) `static void unit_merge_dependencies(Unit *u, Unit *other)`
  - `HASHMAP_FOREACH_KEY` (function, line 1063) `HASHMAP_FOREACH_KEY(deps, dt, u->dependencies)`
  - `HASHMAP_FOREACH_KEY` (function, line 1087) `HASHMAP_FOREACH_KEY(di_back.data, back, other_deps)`
  - `HASHMAP_FOREACH_KEY` (function, line 1105) `HASHMAP_FOREACH_KEY(back_deps, back_dt, back->dependencies)`
  - `unit_merge` (function, line 1141) `int unit_merge(Unit *u, Unit *other)`
  - `unit_merge_by_name` (function, line 1211) `int unit_merge_by_name(Unit *u, const char *name)`
  - `unit_follow_merge` (function, line 1240) `Unit* unit_follow_merge(Unit *u)`
  - `unit_add_exec_dependencies` (function, line 1249) `int unit_add_exec_dependencies(Unit *u, ExecContext *c)`
  - `FOREACH_ARRAY` (function, line 1289) `FOREACH_ARRAY(i, c->directories[dt].items, c->directories[dt].n_items)`
  - `FOREACH_ELEMENT` (function, line 1363) `FOREACH_ELEMENT(i, deps)`
  - `IN_SET` (function, line 1376) `IN_SET(c->std_error,  EXEC_OUTPUT_JOURNAL, EXEC_OUTPUT_JOURNAL_AND_CONSOLE,
                     ...`
  - `unit_description` (function, line 1387) `const char* unit_description(Unit *u)`
  - `unit_status_string` (function, line 1396) `const char* unit_status_string(Unit *u, char **ret_combined_buffer)`
  - `unit_load_fragment_and_dropin` (function, line 1431) `int unit_load_fragment_and_dropin(Unit *u, bool fragment_required)`
  - `unit_add_to_target_deps_queue` (function, line 1473) `void unit_add_to_target_deps_queue(Unit *u)`
  - `unit_add_default_target_dependency` (function, line 1483) `int unit_add_default_target_dependency(Unit *u, Unit *target)`
  - `unit_add_slice_dependencies` (function, line 1509) `static int unit_add_slice_dependencies(Unit *u)`
  - `unit_add_mount_dependencies` (function, line 1536) `static int unit_add_mount_dependencies(Unit *u)`
  - `HASHMAP_FOREACH_KEY` (function, line 1546) `HASHMAP_FOREACH_KEY(di.data, path, u->mounts_for[t])`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 1550) `PATH_FOREACH_PREFIX_MORE(prefix, path)`
  - `unit_add_oomd_dependencies` (function, line 1610) `static int unit_add_oomd_dependencies(Unit *u)`
  - `unit_add_startup_units` (function, line 1638) `static int unit_add_startup_units(Unit *u)`
  - `unit_validate_on_termination_job_modes` (function, line 1655) `static int unit_validate_on_termination_job_modes(Unit *u)`
  - `FOREACH_ELEMENT` (function, line 1660) `FOREACH_ELEMENT(setting, on_termination_settings)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1667) `UNIT_FOREACH_DEPENDENCY(other, u, setting->atom)`
  - `unit_load` (function, line 1680) `int unit_load(Unit *u)`
  - `_printf_` (function, line 1772) `_printf_(7, 8)
static int log_unit_internal(void *userdata, int level, int error, const char *fil...`
  - `unit_test_condition` (function, line 1796) `static bool unit_test_condition(Unit *u)`
  - `unit_test_assert` (function, line 1820) `static bool unit_test_assert(Unit *u)`
  - `unit_status_printf` (function, line 1844) `void unit_status_printf(
                Unit *u,
                StatusType status_type,
       ...`
  - `unit_test_start_limit` (function, line 1865) `int unit_test_start_limit(Unit *u)`
  - `unit_verify_deps` (function, line 1891) `static bool unit_verify_deps(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 1902) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_CANNOT_BE_ACTIVE_WITHOUT)`
  - `unit_start` (function, line 1933) `int unit_start(Unit *u, ActivationDetails *details)`
  - `unit_can_start` (function, line 2044) `bool unit_can_start(Unit *u)`
  - `unit_can_isolate` (function, line 2060) `bool unit_can_isolate(Unit *u)`
  - `unit_stop` (function, line 2073) `int unit_stop(Unit *u)`
  - `unit_can_stop` (function, line 2101) `bool unit_can_stop(Unit *u)`
  - `unit_reload` (function, line 2123) `int unit_reload(Unit *u)`
  - `unit_can_reload` (function, line 2167) `bool unit_can_reload(Unit *u)`
  - `unit_is_unneeded` (function, line 2179) `bool unit_is_unneeded(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2192) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_PINS_STOP_WHEN_UNNEEDED)`
  - `unit_is_upheld_by_active` (function, line 2209) `bool unit_is_upheld_by_active(Unit *u, Unit **ret_culprit)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2223) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_START_STEADILY)`
  - `unit_is_bound_by_inactive` (function, line 2239) `bool unit_is_bound_by_inactive(Unit *u, Unit **ret_culprit)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2254) `UNIT_FOREACH_DEPENDENCY(other, u, UNIT_ATOM_CANNOT_BE_ACTIVE_WITHOUT)`
  - `check_unneeded_dependencies` (function, line 2271) `static void check_unneeded_dependencies(Unit *u)`
  - `check_uphold_dependencies` (function, line 2281) `static void check_uphold_dependencies(Unit *u)`
  - `check_bound_by_dependencies` (function, line 2291) `static void check_bound_by_dependencies(Unit *u)`
  - `retroactively_start_dependencies` (function, line 2301) `static void retroactively_start_dependencies(Unit *u)`
  - `retroactively_stop_dependencies` (function, line 2322) `static void retroactively_stop_dependencies(Unit *u)`
  - `unit_start_on_termination_deps` (function, line 2334) `void unit_start_on_termination_deps(Unit *u, UnitDependencyAtom atom)`
  - `FOREACH_ELEMENT` (function, line 2346) `FOREACH_ELEMENT(setting, on_termination_settings)
                if (atom == setting->atom)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (function, line 2356) `UNIT_FOREACH_DEPENDENCY_SAFE(other, u, atom)`
  - `unit_trigger_notify` (function, line 2374) `void unit_trigger_notify(Unit *u)`
  - `raise_level` (function, line 2384) `static int raise_level(int log_level, bool condition_info, bool condition_notice)`
  - `unit_log_resources` (function, line 2392) `static int unit_log_resources(Unit *u)`
  - `unit_update_on_console` (function, line 2578) `static void unit_update_on_console(Unit *u)`
  - `unit_emit_audit_start` (function, line 2594) `static void unit_emit_audit_start(Unit *u)`
  - `unit_emit_audit_stop` (function, line 2605) `static void unit_emit_audit_stop(Unit *u, UnitActiveState state)`
  - `unit_process_job` (function, line 2624) `static bool unit_process_job(Job *j, UnitActiveState ns, bool reload_success)`
  - `unit_recursive_add_to_run_queue` (function, line 2686) `static void unit_recursive_add_to_run_queue(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2693) `UNIT_FOREACH_DEPENDENCY(child, u, UNIT_ATOM_SLICE_OF)`
  - `unit_check_concurrency_limit` (function, line 2702) `static void unit_check_concurrency_limit(Unit *u)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 2713) `UNIT_FOREACH_DEPENDENCY(sibling, slice, UNIT_ATOM_SLICE_OF)`
  - `unit_notify` (function, line 2725) `void unit_notify(Unit *u, UnitActiveState os, UnitActiveState ns, bool reload_success)`
  - `unit_watch_pidref` (function, line 2881) `int unit_watch_pidref(Unit *u, const PidRef *pid, bool exclusive)`
  - `unit_unwatch_pidref` (function, line 2948) `void unit_unwatch_pidref(Unit *u, const PidRef *pid)`
  - `unit_unwatch_all_pids` (function, line 2997) `void unit_unwatch_all_pids(Unit *u)`
  - `unit_unwatch_pidref_done` (function, line 3006) `void unit_unwatch_pidref_done(Unit *u, PidRef *pidref)`
  - `unit_job_is_applicable` (function, line 3016) `bool unit_job_is_applicable(Unit *u, JobType j)`
  - `unit_get_dependency_hashmap_per_type` (function, line 3051) `static Hashmap *unit_get_dependency_hashmap_per_type(Unit *u, UnitDependency d)`
  - `unit_add_dependency_impl` (function, line 3079) `static int unit_add_dependency_impl(
                Unit *u,
                UnitDependency d,
 ...`
  - `unit_add_dependency` (function, line 3179) `int unit_add_dependency(
                Unit *u,
                UnitDependency d,
             ...`
  - `unit_add_two_dependencies` (function, line 3267) `int unit_add_two_dependencies(Unit *u, UnitDependency d, UnitDependency e, Unit *other, bool add_...`
  - `resolve_template` (function, line 3288) `static int resolve_template(Unit *u, const char *name, char **buf, const char **ret)`
  - `unit_add_dependency_by_name` (function, line 3320) `int unit_add_dependency_by_name(Unit *u, UnitDependency d, const char *name, bool add_reference, ...`
  - `unit_add_two_dependencies_by_name` (function, line 3342) `int unit_add_two_dependencies_by_name(Unit *u, UnitDependency d, UnitDependency e, const char *na...`
  - `setenv_unit_path` (function, line 3364) `int setenv_unit_path(const char *p)`
  - `unit_dbus_path` (function, line 3371) `char* unit_dbus_path(Unit *u)`
  - `unit_dbus_path_invocation_id` (function, line 3380) `char* unit_dbus_path_invocation_id(Unit *u)`
  - `unit_set_invocation_id` (function, line 3389) `int unit_set_invocation_id(Unit *u, sd_id128_t id)`
  - `unit_set_slice` (function, line 3426) `int unit_set_slice(Unit *u, Unit *slice)`
  - `unit_set_default_slice` (function, line 3473) `int unit_set_default_slice(Unit *u)`
  - `unit_slice_name` (function, line 3525) `const char* unit_slice_name(Unit *u)`
  - `unit_load_related_unit` (function, line 3536) `int unit_load_related_unit(Unit *u, const char *type, Unit **_found)`
  - `signal_name_owner_changed_install_handler` (function, line 3555) `static int signal_name_owner_changed_install_handler(sd_bus_message *message, void *userdata, sd_...`
  - `signal_name_owner_changed` (function, line 3581) `static int signal_name_owner_changed(sd_bus_message *message, void *userdata, sd_bus_error *reter...`
  - `get_name_owner_handler` (function, line 3600) `static int get_name_owner_handler(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `unit_install_bus_match` (function, line 3634) `int unit_install_bus_match(Unit *u, sd_bus *bus, const char *name)`
  - `unit_watch_bus_name` (function, line 3702) `int unit_watch_bus_name(Unit *u, const char *name)`
  - `unit_unwatch_bus_name` (function, line 3729) `void unit_unwatch_bus_name(Unit *u, const char *name)`
  - `unit_add_node_dependency` (function, line 3738) `int unit_add_node_dependency(Unit *u, const char *what, UnitDependency dep, UnitDependencyMask mask)`
  - `unit_add_blockdev_dependency` (function, line 3772) `int unit_add_blockdev_dependency(Unit *u, const char *what, UnitDependencyMask mask)`
  - `unit_coldplug` (function, line 3799) `int unit_coldplug(Unit *u)`
  - `unit_catchup` (function, line 3826) `void unit_catchup(Unit *u)`
  - `fragment_mtime_newer` (function, line 3835) `static bool fragment_mtime_newer(const char *path, usec_t mtime, bool path_masked)`
  - `unit_need_daemon_reload` (function, line 3860) `bool unit_need_daemon_reload(Unit *u)`
  - `unit_reset_failed` (function, line 3893) `void unit_reset_failed(Unit *u)`
  - `unit_following` (function, line 3905) `Unit *unit_following(Unit *u)`
  - `unit_stop_pending` (function, line 3914) `bool unit_stop_pending(Unit *u)`
  - `unit_inactive_or_pending` (function, line 3926) `bool unit_inactive_or_pending(Unit *u)`
  - `unit_active_or_pending` (function, line 3940) `bool unit_active_or_pending(Unit *u)`
  - `unit_will_restart_default` (function, line 3954) `bool unit_will_restart_default(Unit *u)`
  - `unit_will_restart` (function, line 3960) `bool unit_will_restart(Unit *u)`
  - `unit_notify_cgroup_oom` (function, line 3969) `void unit_notify_cgroup_oom(Unit *u, bool managed_oom)`
  - `unit_pid_set` (function, line 3976) `static int unit_pid_set(Unit *u, Set **pid_set)`
  - `FOREACH_ARGUMENT` (function, line 3987) `FOREACH_ARGUMENT(pid, unit_main_pid(u), unit_control_pid(u))
                if (pidref_is_set(pid))`
  - `kill_common_log` (function, line 3997) `static int kill_common_log(const PidRef *pid, int signo, void *userdata)`
  - `kill_or_sigqueue` (function, line 4009) `static int kill_or_sigqueue(PidRef *pidref, int signo, int code, int value)`
  - `unit_kill_one` (function, line 4028) `static int unit_kill_one(
                Unit *u,
                PidRef *pidref,
              ...`
  - `unit_kill` (function, line 4070) `int unit_kill(
                Unit *u,
                KillWhom whom,
                const char...`
  - `unit_following_set` (function, line 4203) `int unit_following_set(Unit *u, Set **s)`
  - `unit_get_unit_file_state` (function, line 4214) `UnitFileState unit_get_unit_file_state(Unit *u)`
  - `unit_get_unit_file_preset` (function, line 4238) `PresetAction unit_get_unit_file_preset(Unit *u)`
  - `unit_ref_set` (function, line 4265) `Unit* unit_ref_set(UnitRef *ref, Unit *source, Unit *target)`
  - `unit_ref_unset` (function, line 4279) `void unit_ref_unset(UnitRef *ref)`
  - `user_from_unit_name` (function, line 4293) `static int user_from_unit_name(Unit *u, char **ret)`
  - `unit_verify_contexts` (function, line 4319) `static int unit_verify_contexts(const Unit *u)`
  - `unit_get_private_var_tmp` (function, line 4353) `static PrivateTmp unit_get_private_var_tmp(const Unit *u, const ExecContext *c)`
  - `unit_get_private_tmp` (function, line 4390) `static PrivateTmp unit_get_private_tmp(const Unit *u, const ExecContext *c)`
  - `unit_patch_contexts` (function, line 4426) `int unit_patch_contexts(Unit *u)`
  - `FOREACH_STRING` (function, line 4528) `FOREACH_STRING(p, "/dev/loop-control", "/dev/mapper/control")`
  - `FOREACH_STRING` (function, line 4533) `FOREACH_STRING(p, "block-loop", "block-blkext", "block-device-mapper")`
  - `FOREACH_STRING` (function, line 4541) `FOREACH_STRING(p, "modprobe@loop.service", "modprobe@dm_mod.service", "modprobe@dm_verity.service")`
  - `unit_get_exec_context` (function, line 4559) `ExecContext *unit_get_exec_context(const Unit *u)`
  - `unit_get_kill_context` (function, line 4573) `KillContext *unit_get_kill_context(const Unit *u)`
  - `unit_get_cgroup_context` (function, line 4587) `CGroupContext *unit_get_cgroup_context(const Unit *u)`
  - `unit_get_exec_runtime` (function, line 4600) `ExecRuntime *unit_get_exec_runtime(const Unit *u)`
  - `unit_get_cgroup_runtime` (function, line 4613) `CGroupRuntime *unit_get_cgroup_runtime(const Unit *u)`
  - `unit_drop_in_dir` (function, line 4626) `static const char* unit_drop_in_dir(Unit *u, UnitWriteFlags flags)`
  - `unit_escape_setting` (function, line 4644) `const char* unit_escape_setting(const char *s, UnitWriteFlags flags, char **buf)`
  - `unit_concat_strv` (function, line 4700) `char* unit_concat_strv(char **l, UnitWriteFlags flags)`
  - `STRV_FOREACH` (function, line 4707) `STRV_FOREACH(i, l)`
  - `unit_write_setting` (function, line 4740) `int unit_write_setting(Unit *u, UnitWriteFlags flags, const char *name, const char *data)`
  - `unit_write_settingf` (function, line 4822) `int unit_write_settingf(Unit *u, UnitWriteFlags flags, const char *name, const char *format, ...)`
  - `unit_make_transient` (function, line 4844) `int unit_make_transient(Unit *u)`
  - `WITH_UMASK` (function, line 4862) `WITH_UMASK(0022)`
  - `ignore_leftover_process` (function, line 4890) `static bool ignore_leftover_process(const char *comm)`
  - `log_kill` (function, line 4894) `static int log_kill(const PidRef *pid, int sig, void *userdata)`
  - `operation_to_signal` (function, line 4916) `static int operation_to_signal(
                const KillContext *c,
                KillOperati...`
  - `unit_kill_context_one` (function, line 4948) `static int unit_kill_context_one(
                Unit *u,
                const PidRef *pidref,
...`
  - `unit_kill_context` (function, line 4986) `int unit_kill_context(Unit *u, KillOperation k)`
  - `unit_add_mounts_for` (function, line 5062) `int unit_add_mounts_for(Unit *u, const char *path, UnitDependencyMask mask, UnitMountDependencyTy...`
  - `PATH_FOREACH_PREFIX_MORE` (function, line 5112) `PATH_FOREACH_PREFIX_MORE(prefix, path)`
  - `unit_setup_exec_runtime` (function, line 5147) `int unit_setup_exec_runtime(Unit *u)`
  - `SET_FOREACH` (function, line 5172) `SET_FOREACH(other, units)`
  - `unit_setup_cgroup_runtime` (function, line 5202) `CGroupRuntime* unit_setup_cgroup_runtime(Unit *u)`
  - `unit_type_supported` (function, line 5216) `bool unit_type_supported(UnitType t)`
  - `unit_warn_if_dir_nonempty` (function, line 5242) `void unit_warn_if_dir_nonempty(Unit *u, const char* where)`
  - `unit_log_noncanonical_mount_path` (function, line 5266) `int unit_log_noncanonical_mount_path(Unit *u, const char *where)`
  - `unit_fail_if_noncanonical_mount_path` (function, line 5280) `int unit_fail_if_noncanonical_mount_path(Unit *u, const char* where)`
  - `unit_is_pristine` (function, line 5300) `bool unit_is_pristine(Unit *u)`
  - `unit_control_pid` (function, line 5319) `PidRef* unit_control_pid(Unit *u)`
  - `unit_main_pid_full` (function, line 5328) `PidRef* unit_main_pid_full(Unit *u, bool *ret_is_alien)`
  - `unit_modify_user_nft_set` (function, line 5339) `static void unit_modify_user_nft_set(Unit *u, bool add, NFTSetSource source, uint32_t element)`
  - `FOREACH_ARRAY` (function, line 5358) `FOREACH_ARRAY(nft_set, c->nft_set_context.sets, c->nft_set_context.n_sets)`
  - `unit_unref_uid_internal` (function, line 5372) `static void unit_unref_uid_internal(
                Unit *u,
                uid_t *ref_uid,
   ...`
  - `unit_unref_uid` (function, line 5397) `static void unit_unref_uid(Unit *u, bool destroy_now)`
  - `unit_unref_gid` (function, line 5405) `static void unit_unref_gid(Unit *u, bool destroy_now)`
  - `unit_unref_uid_gid` (function, line 5413) `void unit_unref_uid_gid(Unit *u, bool destroy_now)`
  - `unit_ref_uid_internal` (function, line 5420) `static int unit_ref_uid_internal(
                Unit *u,
                uid_t *ref_uid,
      ...`
  - `unit_ref_uid` (function, line 5458) `static int unit_ref_uid(Unit *u, uid_t uid, bool clean_ipc)`
  - `unit_ref_gid` (function, line 5462) `static int unit_ref_gid(Unit *u, gid_t gid, bool clean_ipc)`
  - `unit_ref_uid_gid_internal` (function, line 5466) `static int unit_ref_uid_gid_internal(Unit *u, uid_t uid, gid_t gid, bool clean_ipc)`
  - `unit_ref_uid_gid` (function, line 5492) `int unit_ref_uid_gid(Unit *u, uid_t uid, gid_t gid)`
  - `unit_notify_user_lookup` (function, line 5510) `void unit_notify_user_lookup(Unit *u, uid_t uid, gid_t gid)`
  - `unit_acquire_invocation_id` (function, line 5524) `int unit_acquire_invocation_id(Unit *u)`
  - `unit_set_exec_params` (function, line 5542) `int unit_set_exec_params(Unit *u, ExecParameters *p)`
  - `unit_fork_helper_process_full` (function, line 5599) `int unit_fork_helper_process_full(Unit *u, const char *name, bool into_cgroup, ForkFlags flags, P...`
  - `unit_fork_helper_process` (function, line 5645) `int unit_fork_helper_process(Unit *u, const char *name, bool into_cgroup, PidRef *ret)`
  - `unit_fork_and_watch_rm_rf` (function, line 5649) `int unit_fork_and_watch_rm_rf(Unit *u, char **paths, PidRef *ret_pid)`
  - `STRV_FOREACH` (function, line 5662) `STRV_FOREACH(i, paths)`
  - `unit_update_dependency_mask` (function, line 5681) `static void unit_update_dependency_mask(Hashmap *deps, Unit *other, UnitDependencyInfo di)`
  - `unit_remove_dependencies` (function, line 5693) `void unit_remove_dependencies(Unit *u, UnitDependencyMask mask)`
  - `HASHMAP_FOREACH` (function, line 5702) `HASHMAP_FOREACH(deps, u->dependencies)`
  - `HASHMAP_FOREACH_KEY` (function, line 5711) `HASHMAP_FOREACH_KEY(di.data, other, deps)`
  - `HASHMAP_FOREACH` (function, line 5725) `HASHMAP_FOREACH(other_deps, other->dependencies)`
  - `unit_get_invocation_path` (function, line 5752) `static int unit_get_invocation_path(Unit *u, char **ret)`
  - `unit_export_invocation_id` (function, line 5777) `static int unit_export_invocation_id(Unit *u)`
  - `unit_export_log_level_max` (function, line 5801) `static int unit_export_log_level_max(Unit *u, int log_level_max, bool overwrite)`
  - `unit_export_log_extra_fields` (function, line 5831) `static int unit_export_log_extra_fields(Unit *u, const ExecContext *c)`
  - `unit_export_log_ratelimit_interval` (function, line 5879) `static int unit_export_log_ratelimit_interval(Unit *u, const ExecContext *c)`
  - `unit_export_log_ratelimit_burst` (function, line 5904) `static int unit_export_log_ratelimit_burst(Unit *u, const ExecContext *c)`
  - `unit_export_state_files` (function, line 5929) `void unit_export_state_files(Unit *u)`
  - `unit_unlink_state_files` (function, line 5967) `void unit_unlink_state_files(Unit *u)`
  - `unit_set_debug_invocation` (function, line 6018) `int unit_set_debug_invocation(Unit *u, bool enable)`
  - `unit_prepare_exec` (function, line 6041) `int unit_prepare_exec(Unit *u)`
  - `unit_log_leftover_process_start` (function, line 6067) `static int unit_log_leftover_process_start(const PidRef *pid, int sig, void *userdata)`
  - `unit_log_leftover_process_stop` (function, line 6088) `static int unit_log_leftover_process_stop(const PidRef *pid, int sig, void *userdata)`
  - `unit_warn_leftover_processes` (function, line 6108) `int unit_warn_leftover_processes(Unit *u, bool start)`
  - `unit_needs_console` (function, line 6127) `bool unit_needs_console(Unit *u)`
  - `unit_pid_attachable` (function, line 6149) `int unit_pid_attachable(Unit *u, PidRef *pid, sd_bus_error *reterr_error)`
  - `unit_get_log_level_max` (function, line 6177) `int unit_get_log_level_max(const Unit *u)`
  - `unit_log_level_test` (function, line 6190) `bool unit_log_level_test(const Unit *u, int level)`
  - `unit_log_success` (function, line 6195) `void unit_log_success(Unit *u)`
  - `unit_log_failure` (function, line 6208) `void unit_log_failure(Unit *u, const char *result)`
  - `unit_log_skip` (function, line 6219) `void unit_log_skip(Unit *u, const char *result)`
  - `unit_log_process_exit` (function, line 6230) `void unit_log_process_exit(
                Unit *u,
                const char *kind,
          ...`
  - `unit_exit_status` (function, line 6269) `int unit_exit_status(Unit *u)`
  - `unit_failure_action_exit_status` (function, line 6283) `int unit_failure_action_exit_status(Unit *u)`
  - `unit_success_action_exit_status` (function, line 6300) `int unit_success_action_exit_status(Unit *u)`
  - `unit_test_trigger_loaded` (function, line 6317) `int unit_test_trigger_loaded(Unit *u)`
  - `unit_destroy_runtime_data` (function, line 6333) `void unit_destroy_runtime_data(Unit *u, const ExecContext *context, bool destroy_runtime_dir)`
  - `unit_clean` (function, line 6346) `int unit_clean(Unit *u, ExecCleanMask mask)`
  - `unit_can_clean` (function, line 6378) `int unit_can_clean(Unit *u, ExecCleanMask *ret)`
  - `unit_can_start_refuse_manual` (function, line 6393) `bool unit_can_start_refuse_manual(Unit *u)`
  - `unit_can_stop_refuse_manual` (function, line 6397) `bool unit_can_stop_refuse_manual(Unit *u)`
  - `unit_can_isolate_refuse_manual` (function, line 6401) `bool unit_can_isolate_refuse_manual(Unit *u)`
  - `unit_next_freezer_state` (function, line 6405) `void unit_next_freezer_state(Unit *u, FreezerAction action, FreezerState *ret_next, FreezerState ...`
  - `unit_can_freeze` (function, line 6486) `bool unit_can_freeze(const Unit *u)`
  - `unit_set_freezer_state` (function, line 6498) `void unit_set_freezer_state(Unit *u, FreezerState state)`
  - `unit_freezer_complete` (function, line 6514) `void unit_freezer_complete(Unit *u, FreezerState kernel_state)`
  - `unit_freezer_action` (function, line 6530) `int unit_freezer_action(Unit *u, FreezerAction action)`
  - `unit_find_failed_condition` (function, line 6565) `Condition *unit_find_failed_condition(Unit *u)`
  - `LIST_FOREACH` (function, line 6572) `LIST_FOREACH(conditions, c, u->conditions)
                if (c->trigger)`
  - `unit_can_live_mount` (function, line 6584) `int unit_can_live_mount(Unit *u, sd_bus_error *reterr_error)`
  - `unit_live_mount` (function, line 6607) `int unit_live_mount(
                Unit *u,
                const char *src,
                co...`
  - `unit_has_dependency` (function, line 6662) `Unit* unit_has_dependency(const Unit *u, UnitDependencyAtom atom, Unit *other)`
  - `unit_get_dependency_array` (function, line 6678) `int unit_get_dependency_array(const Unit *u, UnitDependencyAtom atom, Unit ***ret_array)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 6690) `UNIT_FOREACH_DEPENDENCY(other, u, atom)`
  - `unit_get_transitive_dependency_set` (function, line 6703) `int unit_get_transitive_dependency_set(Unit *u, UnitDependencyAtom atom, Set **ret)`
  - `UNIT_FOREACH_DEPENDENCY` (function, line 6714) `UNIT_FOREACH_DEPENDENCY(other, u, atom)`
  - `unit_arm_timer` (function, line 6730) `int unit_arm_timer(
                Unit *u,
                sd_event_source **source,
          ...`
  - `unit_passes_filter` (function, line 6773) `bool unit_passes_filter(Unit *u, char * const *states, char * const *patterns)`
  - `unit_get_nice` (function, line 6789) `static int unit_get_nice(Unit *u)`
  - `unit_get_cpu_weight` (function, line 6796) `static uint64_t unit_get_cpu_weight(Unit *u)`
  - `unit_get_exec_quota_stats` (function, line 6803) `int unit_get_exec_quota_stats(Unit *u, ExecContext *c, ExecDirectoryType dt, uint64_t *ret_usage,...`
  - `unit_compare_priority` (function, line 6849) `int unit_compare_priority(Unit *a, Unit *b)`
  - `unit_log_field` (function, line 6867) `const char* unit_log_field(const Unit *u)`
  - `unit_invocation_log_field` (function, line 6871) `const char* unit_invocation_log_field(const Unit *u)`
  - `activation_details_new` (function, line 6880) `ActivationDetails *activation_details_new(Unit *trigger_unit)`
  - `activation_details_free` (function, line 6906) `static ActivationDetails *activation_details_free(ActivationDetails *details)`
  - `activation_details_serialize` (function, line 6918) `void activation_details_serialize(const ActivationDetails *details, FILE *f)`
  - `activation_details_deserialize` (function, line 6929) `int activation_details_deserialize(const char *key, const char *value, ActivationDetails **details)`
  - `activation_details_append_env` (function, line 6976) `int activation_details_append_env(const ActivationDetails *details, char ***strv)`
  - `activation_details_append_pair` (function, line 7003) `int activation_details_append_pair(const ActivationDetails *details, char ***strv)`
  - `unit_mount_dependency_type_to_dependency_type` (function, line 7043) `UnitDependency unit_mount_dependency_type_to_dependency_type(UnitMountDependencyType t)`
  - `unit_queue_job_check_and_mangle_type` (function, line 7057) `int unit_queue_job_check_and_mangle_type(
                Unit *u,
                JobType *type,...`
  - `signal_activation_request` (function, line 7096) `*
         * Note that unlike signal_activation_request(), we can't use unit_inactive_or_pending(...`
  - `parse_unit_marker` (function, line 7114) `int parse_unit_marker(const char *marker, unsigned *settings, unsigned *mask)`
  - `unit_normalize_markers` (function, line 7141) `unsigned unit_normalize_markers(unsigned existing_markers, unsigned new_markers)`
  - `it` (function, line 1093) `* Suppress it (but warn) */ if (unit_should_warn_about_dependency(UNIT_DEPENDENCY_FROM_PTR(dt))) log_unit_warning(u, "Dependency %s=%s in %s is dropped, as %s is merged into %s.", unit_dependency_to_s`
  - `easily` (function, line 2892) `* opportunity to remove any stalled references to this PID as they can be created * easily (when watching a process which is not our direct child). */ if (exclusive) manager_unwatch_pidref(u->manager,`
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
  - `UNIT_IS_ACTIVE_OR_RELOADING` (function, line 64) `static inline bool UNIT_IS_ACTIVE_OR_RELOADING(UnitActiveState t)`
  - `UNIT_IS_ACTIVE_OR_ACTIVATING` (function, line 68) `static inline bool UNIT_IS_ACTIVE_OR_ACTIVATING(UnitActiveState t)`
  - `UNIT_IS_INACTIVE_OR_DEACTIVATING` (function, line 72) `static inline bool UNIT_IS_INACTIVE_OR_DEACTIVATING(UnitActiveState t)`
  - `UNIT_IS_INACTIVE_OR_FAILED` (function, line 76) `static inline bool UNIT_IS_INACTIVE_OR_FAILED(UnitActiveState t)`
  - `UNIT_IS_LOAD_COMPLETE` (function, line 80) `static inline bool UNIT_IS_LOAD_COMPLETE(UnitLoadState t)`
  - `UNIT_IS_LOAD_ERROR` (function, line 84) `static inline bool UNIT_IS_LOAD_ERROR(UnitLoadState t)`
  - `UPPERCASE` (function, line 149) `static inline MixedCase* UPPERCASE(const ActivationDetails *a)`
  - `ACTIVATION_DETAILS_VTABLE` (function, line 201) `static inline const ActivationDetailsVTable* ACTIVATION_DETAILS_VTABLE(const ActivationDetails *a)`
  - `UNIT_DEPENDENCY_FROM_PTR` (function, line 210) `static inline UnitDependency UNIT_DEPENDENCY_FROM_PTR(const void *p)`
  - `UNIT_DEPENDENCY_TO_PTR` (function, line 214) `static inline void* UNIT_DEPENDENCY_TO_PTR(UnitDependency d)`
  - `UNIT_WRITE_FLAGS_NOOP` (function, line 518) `static inline bool UNIT_WRITE_FLAGS_NOOP(UnitWriteFlags flags)`
  - `UNIT_VTABLE` (function, line 777) `static inline const UnitVTable* UNIT_VTABLE(const Unit *u)`
  - `UPPERCASE` (function, line 783) `static inline MixedCase* UPPERCASE(Unit *u)`
  - `unit_get_dependencies` (function, line 806) `static inline Hashmap* unit_get_dependencies(Unit *u, UnitDependency d)`
  - `UNIT_TRIGGER` (function, line 810) `static inline Unit* UNIT_TRIGGER(Unit *u)`
  - `UNIT_GET_SLICE` (function, line 814) `static inline Unit* UNIT_GET_SLICE(const Unit *u)`
  - `unit_is_extrinsic` (function, line 840) `static inline bool unit_is_extrinsic(Unit *u)`
  - `unit_status_text` (function, line 845) `static inline const char* unit_status_text(Unit *u)`
  - `unit_main_pid` (function, line 989) `static inline PidRef* unit_main_pid(Unit *u)`
  - `unit_has_job_type` (function, line 1028) `static inline bool unit_has_job_type(Unit *u, JobType type)`
  - `unit_log_result` (function, line 1041) `static inline void unit_log_result(Unit *u, bool success, const char *result)`
  - `activation_details_new` (function, line 164) `ActivationDetails *activation_details_new(Unit *trigger_unit);`
  - `activation_details_ref` (function, line 165) `ActivationDetails *activation_details_ref(ActivationDetails *p);`
  - `activation_details_unref` (function, line 166) `ActivationDetails *activation_details_unref(ActivationDetails *p);`
  - `activation_details_serialize` (function, line 167) `void activation_details_serialize(const ActivationDetails *details, FILE *f);`
  - `activation_details_deserialize` (function, line 168) `int activation_details_deserialize(const char *key, const char *value, ActivationDetails **details);`
  - `activation_details_append_env` (function, line 169) `int activation_details_append_env(const ActivationDetails *details, char ***strv);`
  - `activation_details_append_pair` (function, line 170) `int activation_details_append_pair(const ActivationDetails *details, char ***strv);`
  - `catchup` (function, line 576) `* what catchup() below is for. */ int (*coldplug)(Unit *u);`
  - `coldplug` (function, line 713) `* philosophical: the state of perpetual units should be put in place by coldplug(), while the state of those * discovered through regular enumeration should be put in place by catchup(), see below. */`
  - `unit_has_dependency` (function, line 802) `Unit* unit_has_dependency(const Unit *u, UnitDependencyAtom atom, Unit *other);`
  - `unit_get_dependency_array` (function, line 803) `int unit_get_dependency_array(const Unit *u, UnitDependencyAtom atom, Unit ***ret_array);`
  - `unit_get_transitive_dependency_set` (function, line 804) `int unit_get_transitive_dependency_set(Unit *u, UnitDependencyAtom atom, Set **ret);`
  - `unit_new` (function, line 818) `Unit* unit_new(Manager *m, size_t size);`
  - `unit_free` (function, line 819) `Unit* unit_free(Unit *u);`
  - `unit_new_for_name` (function, line 822) `int unit_new_for_name(Manager *m, size_t size, const char *name, Unit **ret);`
  - `unit_add_name` (function, line 823) `int unit_add_name(Unit *u, const char *text);`
  - `unit_add_dependency` (function, line 825) `int unit_add_dependency(Unit *u, UnitDependency d, Unit *other, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_two_dependencies` (function, line 826) `int unit_add_two_dependencies(Unit *u, UnitDependency d, UnitDependency e, Unit *other, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_dependency_by_name` (function, line 828) `int unit_add_dependency_by_name(Unit *u, UnitDependency d, const char *name, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_two_dependencies_by_name` (function, line 829) `int unit_add_two_dependencies_by_name(Unit *u, UnitDependency d, UnitDependency e, const char *name, bool add_reference, UnitDependencyMask mask);`
  - `unit_add_exec_dependencies` (function, line 831) `int unit_add_exec_dependencies(Unit *u, ExecContext *c);`
  - `unit_choose_id` (function, line 833) `int unit_choose_id(Unit *u, const char *name);`
  - `unit_set_description` (function, line 834) `int unit_set_description(Unit *u, const char *description);`
  - `unit_release_resources` (function, line 836) `void unit_release_resources(Unit *u);`
  - `unit_may_gc` (function, line 838) `bool unit_may_gc(Unit *u);`
  - `unit_add_to_load_queue` (function, line 851) `void unit_add_to_load_queue(Unit *u);`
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
  - `unit_merge` (function, line 863) `int unit_merge(Unit *u, Unit *other);`
  - `unit_merge_by_name` (function, line 864) `int unit_merge_by_name(Unit *u, const char *name);`
  - `unit_load_fragment_and_dropin` (function, line 868) `int unit_load_fragment_and_dropin(Unit *u, bool fragment_required);`
  - `unit_load` (function, line 869) `int unit_load(Unit *unit);`
  - `unit_set_slice` (function, line 871) `int unit_set_slice(Unit *u, Unit *slice);`
  - `unit_set_default_slice` (function, line 872) `int unit_set_default_slice(Unit *u);`
  - `unit_status_string` (function, line 875) `const char* unit_status_string(Unit *u, char **ret_combined_buffer);`
  - `unit_has_name` (function, line 877) `bool unit_has_name(const Unit *u, const char *name);`
  - `unit_sub_state_to_string` (function, line 881) `const char* unit_sub_state_to_string(Unit *u);`
  - `unit_start` (function, line 888) `int unit_start(Unit *u, ActivationDetails *details);`
  - `unit_stop` (function, line 889) `int unit_stop(Unit *u);`
  - `unit_reload` (function, line 890) `int unit_reload(Unit *u);`
  - `unit_kill` (function, line 892) `int unit_kill(Unit *u, KillWhom w, const char *subgroup, int signo, int code, int value, sd_bus_error *ret_error);`
  - `unit_notify_cgroup_oom` (function, line 894) `void unit_notify_cgroup_oom(Unit *u, bool managed_oom);`
  - `unit_notify` (function, line 896) `void unit_notify(Unit *u, UnitActiveState os, UnitActiveState ns, bool reload_success);`
  - `unit_watch_pidref` (function, line 898) `int unit_watch_pidref(Unit *u, const PidRef *pid, bool exclusive);`
  - `unit_unwatch_pidref` (function, line 899) `void unit_unwatch_pidref(Unit *u, const PidRef *pid);`
  - `unit_unwatch_all_pids` (function, line 900) `void unit_unwatch_all_pids(Unit *u);`
  - `unit_unwatch_pidref_done` (function, line 901) `void unit_unwatch_pidref_done(Unit *u, PidRef *pidref);`
  - `unit_install_bus_match` (function, line 903) `int unit_install_bus_match(Unit *u, sd_bus *bus, const char *name);`
  - `unit_watch_bus_name` (function, line 904) `int unit_watch_bus_name(Unit *u, const char *name);`
  - `unit_unwatch_bus_name` (function, line 905) `void unit_unwatch_bus_name(Unit *u, const char *name);`
  - `unit_job_is_applicable` (function, line 907) `bool unit_job_is_applicable(Unit *u, JobType j);`
  - `setenv_unit_path` (function, line 909) `int setenv_unit_path(const char *p);`
  - `unit_dbus_path` (function, line 911) `char* unit_dbus_path(Unit *u);`
  - `unit_dbus_path_invocation_id` (function, line 912) `char* unit_dbus_path_invocation_id(Unit *u);`
  - `unit_load_related_unit` (function, line 914) `int unit_load_related_unit(Unit *u, const char *type, Unit **_found);`
  - `unit_add_node_dependency` (function, line 916) `int unit_add_node_dependency(Unit *u, const char *what, UnitDependency d, UnitDependencyMask mask);`
  - `unit_add_blockdev_dependency` (function, line 917) `int unit_add_blockdev_dependency(Unit *u, const char *what, UnitDependencyMask mask);`
  - `unit_coldplug` (function, line 919) `int unit_coldplug(Unit *u);`
  - `unit_catchup` (function, line 920) `void unit_catchup(Unit *u);`
  - `unit_status_printf` (function, line 922) `void unit_status_printf(Unit *u, StatusType status_type, const char *status, const char *format, const char *ident) _printf_(4, 0);`
  - `unit_need_daemon_reload` (function, line 924) `bool unit_need_daemon_reload(Unit *u);`
  - `unit_reset_failed` (function, line 926) `void unit_reset_failed(Unit *u);`
  - `unit_following` (function, line 928) `Unit *unit_following(Unit *u);`
  - `unit_following_set` (function, line 929) `int unit_following_set(Unit *u, Set **s);`
  - `unit_slice_name` (function, line 931) `const char* unit_slice_name(Unit *u);`
  - `unit_active_or_pending` (function, line 935) `bool unit_active_or_pending(Unit *u);`
  - `unit_will_restart_default` (function, line 936) `bool unit_will_restart_default(Unit *u);`
  - `unit_will_restart` (function, line 937) `bool unit_will_restart(Unit *u);`
  - `unit_add_default_target_dependency` (function, line 939) `int unit_add_default_target_dependency(Unit *u, Unit *target);`
  - `unit_start_on_termination_deps` (function, line 941) `void unit_start_on_termination_deps(Unit *u, UnitDependencyAtom atom);`
  - `unit_trigger_notify` (function, line 942) `void unit_trigger_notify(Unit *u);`
  - `unit_get_exec_quota_stats` (function, line 944) `int unit_get_exec_quota_stats(Unit *u, ExecContext *c, ExecDirectoryType dt, uint64_t *ret_usage, uint64_t *ret_limit);`
  - `unit_ref_set` (function, line 949) `Unit* unit_ref_set(UnitRef *ref, Unit *source, Unit *target);`
  - `unit_ref_unset` (function, line 950) `void unit_ref_unset(UnitRef *ref);`
  - `unit_patch_contexts` (function, line 955) `int unit_patch_contexts(Unit *u);`
  - `unit_setup_exec_runtime` (function, line 964) `int unit_setup_exec_runtime(Unit *u);`
  - `unit_setup_cgroup_runtime` (function, line 965) `CGroupRuntime* unit_setup_cgroup_runtime(Unit *u);`
  - `unit_escape_setting` (function, line 967) `const char* unit_escape_setting(const char *s, UnitWriteFlags flags, char **buf);`
  - `unit_concat_strv` (function, line 968) `char* unit_concat_strv(char **l, UnitWriteFlags flags);`
  - `unit_write_setting` (function, line 970) `int unit_write_setting(Unit *u, UnitWriteFlags flags, const char *name, const char *data);`
  - `unit_write_settingf` (function, line 971) `int unit_write_settingf(Unit *u, UnitWriteFlags flags, const char *name, const char *format, ...) _printf_(4,5);`
  - `unit_kill_context` (function, line 973) `int unit_kill_context(Unit *u, KillOperation k);`
  - `unit_make_transient` (function, line 975) `int unit_make_transient(Unit *u);`
  - `unit_add_mounts_for` (function, line 977) `int unit_add_mounts_for(Unit *u, const char *path, UnitDependencyMask mask, UnitMountDependencyType type);`
  - `unit_type_supported` (function, line 979) `bool unit_type_supported(UnitType t);`
  - `unit_is_pristine` (function, line 981) `bool unit_is_pristine(Unit *u);`
  - `unit_is_unneeded` (function, line 983) `bool unit_is_unneeded(Unit *u);`
  - `unit_is_upheld_by_active` (function, line 984) `bool unit_is_upheld_by_active(Unit *u, Unit **ret_culprit);`
  - `unit_is_bound_by_inactive` (function, line 985) `bool unit_is_bound_by_inactive(Unit *u, Unit **ret_culprit);`
  - `unit_control_pid` (function, line 987) `PidRef* unit_control_pid(Unit *u);`
  - `unit_main_pid_full` (function, line 988) `PidRef* unit_main_pid_full(Unit *u, bool *ret_is_alien);`
  - `unit_warn_if_dir_nonempty` (function, line 993) `void unit_warn_if_dir_nonempty(Unit *u, const char* where);`
  - `unit_log_noncanonical_mount_path` (function, line 994) `int unit_log_noncanonical_mount_path(Unit *u, const char *where);`
  - `unit_fail_if_noncanonical_mount_path` (function, line 995) `int unit_fail_if_noncanonical_mount_path(Unit *u, const char* where);`
  - `unit_test_start_limit` (function, line 997) `int unit_test_start_limit(Unit *u);`
  - `unit_ref_uid_gid` (function, line 999) `int unit_ref_uid_gid(Unit *u, uid_t uid, gid_t gid);`
  - `unit_unref_uid_gid` (function, line 1000) `void unit_unref_uid_gid(Unit *u, bool destroy_now);`
  - `unit_notify_user_lookup` (function, line 1002) `void unit_notify_user_lookup(Unit *u, uid_t uid, gid_t gid);`
  - `unit_set_invocation_id` (function, line 1004) `int unit_set_invocation_id(Unit *u, sd_id128_t id);`
  - `unit_acquire_invocation_id` (function, line 1005) `int unit_acquire_invocation_id(Unit *u);`
  - `unit_set_exec_params` (function, line 1007) `int unit_set_exec_params(Unit *u, ExecParameters *p);`
  - `unit_fork_helper_process_full` (function, line 1009) `int unit_fork_helper_process_full(Unit *u, const char *name, bool into_cgroup, ForkFlags flags, PidRef *ret);`
  - `unit_fork_helper_process` (function, line 1010) `int unit_fork_helper_process(Unit *u, const char *name, bool into_cgroup, PidRef *ret);`
  - `unit_fork_and_watch_rm_rf` (function, line 1011) `int unit_fork_and_watch_rm_rf(Unit *u, char **paths, PidRef *ret);`
  - `unit_remove_dependencies` (function, line 1013) `void unit_remove_dependencies(Unit *u, UnitDependencyMask mask);`
  - `unit_export_state_files` (function, line 1015) `void unit_export_state_files(Unit *u);`
  - `unit_unlink_state_files` (function, line 1016) `void unit_unlink_state_files(Unit *u);`
  - `unit_set_debug_invocation` (function, line 1018) `int unit_set_debug_invocation(Unit *u, bool enable);`
  - `unit_prepare_exec` (function, line 1020) `int unit_prepare_exec(Unit *u);`
  - `unit_warn_leftover_processes` (function, line 1022) `int unit_warn_leftover_processes(Unit *u, bool start);`
  - `unit_needs_console` (function, line 1024) `bool unit_needs_console(Unit *u);`
  - `unit_pid_attachable` (function, line 1026) `int unit_pid_attachable(Unit *unit, PidRef *pid, sd_bus_error *reterr_error);`
  - `unit_get_log_level_max` (function, line 1032) `int unit_get_log_level_max(const Unit *u);`
  - `unit_log_level_test` (function, line 1034) `bool unit_log_level_test(const Unit *u, int level);`
  - `unit_log_skip` (function, line 1038) `void unit_log_skip(Unit *u, const char *result);`
  - `unit_log_success` (function, line 1039) `void unit_log_success(Unit *u);`
  - `unit_log_failure` (function, line 1040) `void unit_log_failure(Unit *u, const char *result);`
  - `unit_log_process_exit` (function, line 1048) `void unit_log_process_exit(Unit *u, const char *kind, const char *command, bool success, int code, int status);`
  - `unit_exit_status` (function, line 1050) `int unit_exit_status(Unit *u);`
  - `unit_success_action_exit_status` (function, line 1051) `int unit_success_action_exit_status(Unit *u);`
  - `unit_failure_action_exit_status` (function, line 1052) `int unit_failure_action_exit_status(Unit *u);`
  - `unit_test_trigger_loaded` (function, line 1054) `int unit_test_trigger_loaded(Unit *u);`
  - `unit_destroy_runtime_data` (function, line 1056) `void unit_destroy_runtime_data(Unit *u, const ExecContext *context, bool destroy_runtime_dir);`
  - `unit_clean` (function, line 1057) `int unit_clean(Unit *u, ExecCleanMask mask);`
  - `unit_can_clean` (function, line 1058) `int unit_can_clean(Unit *u, ExecCleanMask *ret_mask);`
  - `unit_can_start_refuse_manual` (function, line 1060) `bool unit_can_start_refuse_manual(Unit *u);`
  - `unit_can_stop_refuse_manual` (function, line 1061) `bool unit_can_stop_refuse_manual(Unit *u);`
  - `unit_can_isolate_refuse_manual` (function, line 1062) `bool unit_can_isolate_refuse_manual(Unit *u);`
  - `unit_can_freeze` (function, line 1064) `bool unit_can_freeze(const Unit *u);`
  - `unit_freezer_action` (function, line 1065) `int unit_freezer_action(Unit *u, FreezerAction action);`
  - `unit_next_freezer_state` (function, line 1066) `void unit_next_freezer_state(Unit *u, FreezerAction action, FreezerState *ret_next, FreezerState *ret_objective);`
  - `unit_set_freezer_state` (function, line 1067) `void unit_set_freezer_state(Unit *u, FreezerState state);`
  - `unit_freezer_complete` (function, line 1068) `void unit_freezer_complete(Unit *u, FreezerState kernel_state);`
  - `unit_can_live_mount` (function, line 1070) `int unit_can_live_mount(Unit *u, sd_bus_error *reterr_error);`
  - `unit_live_mount` (function, line 1071) `int unit_live_mount( Unit *u, const char *src, const char *dst, sd_bus_message *message, MountInNamespaceFlags flags, const MountOptions *options, sd_bus_error *reterr_error);`
  - `unit_find_failed_condition` (function, line 1080) `Condition *unit_find_failed_condition(Unit *u);`
  - `unit_arm_timer` (function, line 1082) `int unit_arm_timer(Unit *u, sd_event_source **source, bool relative, usec_t usec, sd_event_time_handler_t handler);`
  - `unit_passes_filter` (function, line 1084) `bool unit_passes_filter(Unit *u, char * const *states, char * const *patterns);`
  - `unit_compare_priority` (function, line 1086) `int unit_compare_priority(Unit *a, Unit *b);`
  - `unit_log_field` (function, line 1088) `const char* unit_log_field(const Unit *u);`
  - `unit_invocation_log_field` (function, line 1089) `const char* unit_invocation_log_field(const Unit *u);`
  - `unit_queue_job_check_and_mangle_type` (function, line 1096) `int unit_queue_job_check_and_mangle_type(Unit *u, JobType *type, bool reload_if_possible, sd_bus_error *reterr_error);`
  - `parse_unit_marker` (function, line 1098) `int parse_unit_marker(const char *marker, unsigned *settings, unsigned *mask);`
  - `unit_normalize_markers` (function, line 1099) `unsigned unit_normalize_markers(unsigned existing_markers, unsigned new_markers);`
  - `activation_details_vtable` (variable, line 199) `extern const ActivationDetailsVTable * const activation_details_vtable[_UNIT_TYPE_MAX];`
  - `unit_vtable` (variable, line 775) `extern const UnitVTable * const unit_vtable[_UNIT_TYPE_MAX];`
  - `DEFINE_ACTIVATION_DETAILS_CAST` (macro, line 148) `#define DEFINE_ACTIVATION_DETAILS_CAST(UPPERCASE, MixedCase, UNIT_TYPE)`
  - `ACTIVATION_DETAILS` (macro, line 157) `#define ACTIVATION_DETAILS(u)`
  - `DEFINE_CAST` (macro, line 782) `#define DEFINE_CAST(UPPERCASE, MixedCase)`
  - `UNIT` (macro, line 791) `#define UNIT(u)`
  - `UNIT_HAS_EXEC_CONTEXT` (macro, line 798) `#define UNIT_HAS_EXEC_CONTEXT(u)`
  - `UNIT_HAS_CGROUP_CONTEXT` (macro, line 799) `#define UNIT_HAS_CGROUP_CONTEXT(u)`
  - `UNIT_HAS_KILL_CONTEXT` (macro, line 800) `#define UNIT_HAS_KILL_CONTEXT(u)`
  - `UNIT_DEREF` (macro, line 952) `#define UNIT_DEREF(ref)`
  - `UNIT_ISSET` (macro, line 953) `#define UNIT_ISSET(ref)`
  - `LOG_EXTRA_FIELDS_MAX` (macro, line 1104) `#define LOG_EXTRA_FIELDS_MAX`
  - `log_unit_full_errno_zerook` (macro, line 1108) `#define log_unit_full_errno_zerook(unit, level, error, ...)`
  - `log_unit_full_errno` (macro, line 1120) `#define log_unit_full_errno(unit, level, error, ...)`
  - `log_unit_full` (macro, line 1127) `#define log_unit_full(unit, level, ...)`
  - `log_unit_debug` (macro, line 1129) `#define log_unit_debug(unit, ...)`
  - `log_unit_info` (macro, line 1130) `#define log_unit_info(unit, ...)`
  - `log_unit_notice` (macro, line 1131) `#define log_unit_notice(unit, ...)`
  - `log_unit_warning` (macro, line 1132) `#define log_unit_warning(unit, ...)`
  - `log_unit_error` (macro, line 1133) `#define log_unit_error(unit, ...)`
  - `log_unit_debug_errno` (macro, line 1135) `#define log_unit_debug_errno(unit, error, ...)`
  - `log_unit_info_errno` (macro, line 1136) `#define log_unit_info_errno(unit, error, ...)`
  - `log_unit_notice_errno` (macro, line 1137) `#define log_unit_notice_errno(unit, error, ...)`
  - `log_unit_warning_errno` (macro, line 1138) `#define log_unit_warning_errno(unit, error, ...)`
  - `log_unit_error_errno` (macro, line 1139) `#define log_unit_error_errno(unit, error, ...)`
  - `log_unit_trace` (macro, line 1142) `#  define log_unit_trace(...)`
  - `log_unit_trace_errno` (macro, line 1143) `#  define log_unit_trace_errno(...)`
  - `log_unit_trace` (macro, line 1145) `#  define log_unit_trace(...)`
  - `log_unit_trace_errno` (macro, line 1146) `#  define log_unit_trace_errno(e, ...)`
  - `log_unit_struct_errno` (macro, line 1149) `#define log_unit_struct_errno(unit, level, error, ...)`
  - `log_unit_struct` (macro, line 1160) `#define log_unit_struct(unit, level, ...)`
  - `log_unit_struct_iovec_errno` (macro, line 1162) `#define log_unit_struct_iovec_errno(unit, level, error, iovec, n_iovec)`
  - `log_unit_struct_iovec` (macro, line 1173) `#define log_unit_struct_iovec(unit, level, iovec, n_iovec)`
  - `LOG_UNIT_MESSAGE` (macro, line 1176) `#define LOG_UNIT_MESSAGE(unit, fmt, ...)`
  - `LOG_UNIT_ID` (macro, line 1177) `#define LOG_UNIT_ID(unit)`
  - `LOG_UNIT_INVOCATION_ID` (macro, line 1178) `#define LOG_UNIT_INVOCATION_ID(unit)`
  - `MAX_FOREACH_DEPENDENCY_RESTART` (macro, line 1197) `#define MAX_FOREACH_DEPENDENCY_RESTART`
  - `_UNIT_FOREACH_DEPENDENCY` (macro, line 1202) `#define _UNIT_FOREACH_DEPENDENCY(other, u, ma, restart, data)`
  - `UNIT_FOREACH_DEPENDENCY` (macro, line 1248) `#define UNIT_FOREACH_DEPENDENCY(other, u, match_atom)`
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (macro, line 1250) `#define UNIT_FOREACH_DEPENDENCY_SAFE(other, u, match_atom)`
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 1253) `#define _LOG_CONTEXT_PUSH_UNIT(unit, u, c)`
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 1261) `#define LOG_CONTEXT_PUSH_UNIT(unit)`
- Depends on: `src/basic/hashmap.h`, `src/basic/iterator.h`, `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/core/core-forward.h`, `src/core/emergency-action.h`, `src/core/execute.h`, `src/core/job.h`, `src/core/kill.h`, `src/core/unit-dependency-atom.h`, `src/shared/install.h`, `src/shared/journal-importer.h`, `src/shared/unit-file.h`, `src/systemd/sd-id128.h`
- Imported by: `src/core/all-units.h`, `src/core/automount.c`, `src/core/automount.h`, `src/core/bpf-bind-iface.c`, `src/core/bpf-firewall.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-fs.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/dbus-execute.c`, `src/core/dbus-mount.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-swap.c`, `src/core/dbus-timer.c`, `src/core/dbus-util.c`, `src/core/dbus-util.h`, `src/core/device.c`, `src/core/device.h`, `src/core/exec-credential.c`, `src/core/execute-serialize.c`, `src/core/job.c`, `src/core/load-dropin.c`, `src/core/manager.h`, `src/core/mount.c`, `src/core/mount.h`, `src/core/path.c`, `src/core/path.h`, `src/core/scope.c`, `src/core/scope.h`, `src/core/selinux-access.c`, `src/core/service.c`, `src/core/service.h`, `src/core/slice.c`, `src/core/slice.h`, `src/core/socket.c`, `src/core/socket.h`, `src/core/swap.c`, `src/core/swap.h`, `src/core/target.c`, `src/core/target.h`, `src/core/timer.c`, `src/core/timer.h`, `src/core/unit-printf.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-execute.c`, `src/core/varlink-metrics.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-cgroup-mask.c`, `src/test/test-core-unit.c`, `src/test/test-execute.c`, `src/test/test-job-type.c`, `src/test/test-path.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-unit-name.c`

## src/core/varlink-cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `tasks_max_build_json` (function, line 16) `static int tasks_max_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `io_device_weights_build_json` (function, line 33) `static int io_device_weights_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 41) `LIST_FOREACH(device_weights, w, weights)`
  - `io_device_limits_build_json` (function, line 54) `static int io_device_limits_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 65) `LIST_FOREACH(device_limits, l, limits)`
  - `io_device_latencies_build_json` (function, line 81) `static int io_device_latencies_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 89) `LIST_FOREACH(device_latencies, l, latencies)`
  - `ip_address_access_build_json` (function, line 102) `static int ip_address_access_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `SET_FOREACH` (function, line 111) `SET_FOREACH(i, prefixes)`
  - `socket_bind_build_json` (function, line 125) `static int socket_bind_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 133) `LIST_FOREACH(socket_bind_items, i, items)`
  - `nft_set_build_json` (function, line 148) `static int nft_set_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 156) `FOREACH_ARRAY(nft_set, c->sets, c->n_sets)`
  - `bpf_program_build_json` (function, line 171) `static int bpf_program_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 179) `LIST_FOREACH(programs, p, programs)`
  - `device_allow_build_json` (function, line 192) `static int device_allow_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 197) `LIST_FOREACH(device_allow, a, allow)`
  - `controllers_build_json` (function, line 210) `static int controllers_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `unit_cgroup_context_build_json` (function, line 231) `int unit_cgroup_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `memory_accounting_metric_build_json` (function, line 333) `static int memory_accounting_metric_build_json(sd_json_variant **ret, const char *name, void *use...`
  - `memory_available_build_json` (function, line 361) `static int memory_available_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_limit_build_json` (function, line 385) `static int effective_limit_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpu_usage_build_json` (function, line 409) `static int cpu_usage_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_cpuset_build_json` (function, line 433) `static int effective_cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata, c...`
  - `effective_cpus_build_json` (function, line 453) `static inline int effective_cpus_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `effective_mems_build_json` (function, line 457) `static inline int effective_mems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `tasks_current_build_json` (function, line 461) `static int tasks_current_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `get_ip_counter_build_json` (function, line 485) `static int get_ip_counter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `get_io_counter_build_json` (function, line 513) `static int get_io_counter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `unit_cgroup_runtime_build_json` (function, line 541) `int unit_cgroup_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
- Depends on: `src/basic/path-util.h`, `src/basic/set.h`, `src/core/cgroup.h`, `src/core/unit.h`, `src/core/varlink-cgroup.h`, `src/core/varlink-common.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bpf-program.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/ip-protocol-list.h`, `src/systemd/sd-json.h`

## src/core/varlink-cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_cgroup_context_build_json` (function, line 6) `int unit_cgroup_context_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `unit_cgroup_runtime_build_json` (function, line 7) `int unit_cgroup_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-cgroup.c`, `src/core/varlink-unit.c`

## src/core/varlink-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_error_id_from_bus_error` (function, line 12) `const char* varlink_error_id_from_bus_error(const sd_bus_error *e)`
  - `rlimit_build_json` (function, line 32) `int rlimit_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `rlimit_table_build_json` (function, line 63) `int rlimit_table_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpuset_build_json` (function, line 83) `int cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata)`
- Depends on: `src/basic/rlimit-util.h`, `src/core/varlink-common.h`, `src/core/varlink-unit.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/cpu-set-util.h`, `src/systemd/sd-bus.h`

## src/core/varlink-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rlimit_build_json` (function, line 6) `int rlimit_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `rlimit_table_build_json` (function, line 7) `int rlimit_table_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `cpuset_build_json` (function, line 8) `int cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata);`
  - `varlink_error_id_from_bus_error` (function, line 10) `const char* varlink_error_id_from_bus_error(const sd_bus_error *e);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-cgroup.c`, `src/core/varlink-common.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`

## src/core/varlink-dynamic-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 15)
  - `build_user_json` (function, line 25) `static int build_user_json(const char *user_name, uid_t uid, sd_json_variant **ret)`
  - `user_match_lookup_parameters` (function, line 42) `static bool user_match_lookup_parameters(LookupParameters *p, const char *name, uid_t uid)`
  - `vl_method_get_user_record` (function, line 54) `int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
  - `HASHMAP_FOREACH` (function, line 92) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `build_group_json` (function, line 136) `static int build_group_json(const char *group_name, gid_t gid, sd_json_variant **ret)`
  - `group_match_lookup_parameters` (function, line 149) `static bool group_match_lookup_parameters(LookupParameters *p, const char *name, gid_t gid)`
  - `vl_method_get_group_record` (function, line 161) `int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `HASHMAP_FOREACH` (function, line 199) `HASHMAP_FOREACH(d, m->dynamic_users)`
  - `vl_method_get_memberships` (function, line 245) `int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fl...`
- Depends on: `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/core/dynamic-user.h`, `src/core/manager.h`, `src/core/varlink-dynamic-user.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_get_user_record` (function, line 6) `int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_group_record` (function, line 7) `int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_get_memberships` (function, line 8) `int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-dynamic-user.c`, `src/core/varlink.c`

## src/core/varlink-execute.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `working_directory_build_json` (function, line 30) `static int working_directory_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `json_append_mount_options` (function, line 48) `static int json_append_mount_options(sd_json_variant **v, MountOptions *options)`
  - `root_image_options_build_json` (function, line 71) `static int root_image_options_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `image_policy_build_json` (function, line 85) `static int image_policy_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `bind_paths_build_json` (function, line 100) `static int bind_paths_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 109) `FOREACH_ARRAY(i, c->bind_mounts, c->n_bind_mounts)`
  - `mount_images_build_json` (function, line 127) `static int mount_images_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 135) `FOREACH_ARRAY(i, c->mount_images, c->n_mount_images)`
  - `extension_images_build_json` (function, line 156) `static int extension_images_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 164) `FOREACH_ARRAY(i, c->extension_images, c->n_extension_images)`
  - `capability_set_build_json` (function, line 184) `static int capability_set_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `secure_bits_build_json` (function, line 204) `static int secure_bits_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `rlimit_table_with_defaults_build_json` (function, line 224) `static int rlimit_table_with_defaults_build_json(sd_json_variant **ret, const char *name, void *u...`
  - `cpu_sched_class_build_json` (function, line 252) `static int cpu_sched_class_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpu_affinity_build_json` (function, line 268) `static int cpu_affinity_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `numa_policy_build_json` (function, line 303) `static int numa_policy_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `numa_mask_build_json` (function, line 318) `static int numa_mask_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `ioprio_class_build_json` (function, line 333) `static int ioprio_class_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `exec_dir_build_json` (function, line 349) `static int exec_dir_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 363) `FOREACH_ARRAY(dir, exec_dir->items, exec_dir->n_items)`
  - `temporary_filesystems_build_json` (function, line 384) `static int temporary_filesystems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 392) `FOREACH_ARRAY(t, c->temporary_filesystems, c->n_temporary_filesystems)`
  - `address_families_build_json` (function, line 405) `static int address_families_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `restrict_filesystems_build_json` (function, line 427) `static int restrict_filesystems_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `namespace_flags_build_json` (function, line 449) `static int namespace_flags_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `private_bpf_delegate_commands_build_json` (function, line 469) `static int private_bpf_delegate_commands_build_json(sd_json_variant **ret, const char *name, void...`
  - `private_bpf_delegate_maps_build_json` (function, line 481) `static int private_bpf_delegate_maps_build_json(sd_json_variant **ret, const char *name, void *us...`
  - `private_bpf_delegate_programs_build_json` (function, line 493) `static int private_bpf_delegate_programs_build_json(sd_json_variant **ret, const char *name, void...`
  - `private_bpf_delegate_attachments_build_json` (function, line 505) `static int private_bpf_delegate_attachments_build_json(sd_json_variant **ret, const char *name, v...`
  - `syscall_filter_build_json` (function, line 517) `static int syscall_filter_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_error_number_build_json` (function, line 539) `static int syscall_error_number_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_archs_build_json` (function, line 553) `static int syscall_archs_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `syscall_log_build_json` (function, line 572) `static int syscall_log_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `environment_files_build_json` (function, line 594) `static int environment_files_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `STRV_FOREACH` (function, line 602) `STRV_FOREACH(j, environment_files)`
  - `log_level_build_json` (function, line 619) `static int log_level_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `log_extra_fields_build_json` (function, line 639) `static int log_extra_fields_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `FOREACH_ARRAY` (function, line 647) `FOREACH_ARRAY(i, c->log_extra_fields, c->n_log_extra_fields)`
  - `log_filter_patterns_build_json` (function, line 662) `static int log_filter_patterns_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `SET_FOREACH` (function, line 671) `SET_FOREACH(pattern, c->log_filter_allowed_patterns)`
  - `SET_FOREACH` (function, line 680) `SET_FOREACH(pattern, c->log_filter_denied_patterns)`
  - `syslog_facility_build_json` (function, line 693) `static int syslog_facility_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `load_credential_build_json` (function, line 708) `static int load_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 718) `HASHMAP_FOREACH(lc, load_credentials)`
  - `import_credential_build_json` (function, line 734) `static int import_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `ORDERED_SET_FOREACH` (function, line 742) `ORDERED_SET_FOREACH(ic, import_credentials)`
  - `set_credential_build_json` (function, line 755) `static int set_credential_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 765) `HASHMAP_FOREACH(sc, set_credentials)`
  - `unit_exec_context_build_json` (function, line 781) `int unit_exec_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `getrlimit` (function, line 229) `* back directly to getrlimit() without considering Manager's defaults */ Unit *u = ASSERT_PTR(userdata);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/errno-list.h`, `src/basic/mountpoint-util.h`, `src/basic/ordered-set.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/core/exec-credential.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/namespace.h`, `src/core/unit.h`, `src/core/varlink-common.h`, `src/core/varlink-execute.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/ioprio-util.h`, `src/shared/nsflags.h`, `src/shared/securebits-util.h`, `src/systemd/sd-json.h`

## src/core/varlink-execute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_exec_context_build_json` (function, line 6) `int unit_exec_context_build_json(sd_json_variant **ret, const char *name, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/core/varlink-execute.c`, `src/core/varlink-unit.c`

## src/core/varlink-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_environment_build_json` (function, line 34) `static int manager_environment_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `log_level_build_json` (function, line 53) `static int log_level_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `manager_context_build_json` (function, line 80) `static int manager_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `transactions_with_cycle_build_json` (function, line 126) `static int transactions_with_cycle_build_json(sd_json_variant **ret, const char *name, void *user...`
  - `SET_FOREACH` (function, line 134) `SET_FOREACH(id, ids)`
  - `manager_runtime_build_json` (function, line 144) `static int manager_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `vl_method_describe_manager` (function, line 194) `int vl_method_describe_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `varlink_log_caller` (function, line 215) `static void varlink_log_caller(sd_varlink *link, Manager *manager, const char *method)`
  - `vl_method_reload_manager` (function, line 230) `int vl_method_reload_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_reexecute_manager` (function, line 274) `int vl_method_reexecute_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_...`
  - `vl_method_enqueue_marked_jobs_manager` (function, line 313) `int vl_method_enqueue_marked_jobs_manager(sd_varlink *link, sd_json_variant *parameters, sd_varli...`
  - `HASHMAP_FOREACH_KEY` (function, line 346) `HASHMAP_FOREACH_KEY(u, k, manager->units)`
  - `manager_do_set_objective` (function, line 406) `static int manager_do_set_objective(sd_varlink *link, sd_json_variant *parameters, ManagerObjecti...`
  - `vl_method_poweroff_manager` (function, line 461) `int vl_method_poweroff_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_reboot_manager` (function, line 465) `int vl_method_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_method_halt_manager` (function, line 469) `int vl_method_halt_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `vl_method_kexec_manager` (function, line 473) `int vl_method_kexec_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_soft_reboot_manager` (function, line 477) `int vl_method_soft_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/bitfield.h`, `src/basic/confidential-virt.h`, `src/basic/errno-util.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/virt.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/taint.h`, `src/core/varlink-common.h`, `src/core/varlink-manager.h`, `src/core/varlink-unit.h`, `src/include/musl/sys/prctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/watchdog.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_describe_manager` (function, line 8) `int vl_method_describe_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reexecute_manager` (function, line 9) `int vl_method_reexecute_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reload_manager` (function, line 10) `int vl_method_reload_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_enqueue_marked_jobs_manager` (function, line 11) `int vl_method_enqueue_marked_jobs_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_poweroff_manager` (function, line 12) `int vl_method_poweroff_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_reboot_manager` (function, line 13) `int vl_method_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_halt_manager` (function, line 14) `int vl_method_halt_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_kexec_manager` (function, line 15) `int vl_method_kexec_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_soft_reboot_manager` (function, line 16) `int vl_method_soft_reboot_manager(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED` (macro, line 6) `#define VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-manager.c`, `src/core/varlink.c`

## src/core/varlink-metrics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_active_state_build_json` (function, line 14) `static int unit_active_state_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 22) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `unit_load_state_build_json` (function, line 39) `static int unit_load_state_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 47) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `nrestarts_build_json` (function, line 64) `static int nrestarts_build_json(MetricFamilyContext *context, void *userdata)`
  - `LIST_FOREACH` (function, line 70) `LIST_FOREACH(units_by_type, unit, manager->units_by_type[UNIT_SERVICE])`
  - `units_by_type_total_build_json` (function, line 80) `static int units_by_type_total_build_json(MetricFamilyContext *context, void *userdata)`
  - `units_by_state_total_build_json` (function, line 109) `static int units_by_state_total_build_json(MetricFamilyContext *context, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 119) `HASHMAP_FOREACH_KEY(unit, key, manager->units)`
  - `vl_method_describe_metrics` (function, line 181) `int vl_method_describe_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_f...`
  - `vl_method_list_metrics` (function, line 185) `int vl_method_list_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
- Depends on: `src/basic/hashmap.h`, `src/basic/unit-def.h`, `src/core/manager.h`, `src/core/service.h`, `src/core/unit.h`, `src/core/varlink-metrics.h`, `src/shared/metrics.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/core/varlink-metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_list_metrics` (function, line 8) `int vl_method_list_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `vl_method_describe_metrics` (function, line 9) `int vl_method_describe_metrics(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `METRIC_IO_SYSTEMD_MANAGER_PREFIX` (macro, line 6) `#define METRIC_IO_SYSTEMD_MANAGER_PREFIX`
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
  - `unit_mounts_for_build_json` (function, line 54) `static int unit_mounts_for_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 74) `HASHMAP_FOREACH_KEY(value, p, mounts_for[d])`
  - `unit_conditions_build_json` (function, line 84) `static int unit_conditions_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `LIST_FOREACH` (function, line 92) `LIST_FOREACH(conditions, c, list)`
  - `unit_context_build_json` (function, line 108) `static int unit_context_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `can_clean_build_json` (function, line 206) `static int can_clean_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `markers_build_json` (function, line 237) `static int markers_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `BIT_FOREACH` (function, line 244) `BIT_FOREACH(m, *markers)`
  - `activation_details_build_json` (function, line 254) `static int activation_details_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `STRV_FOREACH_PAIR` (function, line 267) `STRV_FOREACH_PAIR(key, value, pairs)`
  - `unit_runtime_build_json` (function, line 279) `static int unit_runtime_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `list_unit_one` (function, line 315) `static int list_unit_one(sd_varlink *link, Unit *unit)`
  - `list_unit_one_with_selinux_access_check` (function, line 324) `static int list_unit_one_with_selinux_access_check(sd_varlink *link, Unit *unit)`
  - `lookup_unit_by_pidref` (function, line 339) `static int lookup_unit_by_pidref(sd_varlink *link, Manager *manager, PidRef *pidref, Unit **ret_u...`
  - `load_unit_and_check` (function, line 365) `static int load_unit_and_check(sd_varlink *link, Manager *manager, const char *name, Unit **ret_u...`
  - `unit_lookup_parameters_done` (function, line 405) `static void unit_lookup_parameters_done(UnitLookupParameters *p)`
  - `varlink_error_conflict_lookup_parameters` (function, line 410) `static int varlink_error_conflict_lookup_parameters(sd_varlink *v, const UnitLookupParameters *p)`
  - `lookup_unit_by_parameters` (function, line 420) `static int lookup_unit_by_parameters(
                sd_varlink *link,
                Manager *...`
  - `vl_method_list_units` (function, line 484) `int vl_method_list_units(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `HASHMAP_FOREACH_KEY` (function, line 521) `HASHMAP_FOREACH_KEY(unit, k, manager->units)`
  - `varlink_unit_queue_job_one` (function, line 534) `int varlink_unit_queue_job_one(
                Unit *u,
                JobType type,
          ...`
  - `varlink_error_no_such_unit` (function, line 564) `int varlink_error_no_such_unit(sd_varlink *v, const char *name)`
  - `parse_unit_markers` (function, line 580) `static int parse_unit_markers(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 589) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `unit_dispatch_properties` (function, line 617) `static int unit_dispatch_properties(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `vl_method_set_unit_properties` (function, line 634) `int vl_method_set_unit_properties(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `JSON_BUILD_EMERGENCY_ACTION_NON_EMPTY` (macro, line 26) `#define JSON_BUILD_EMERGENCY_ACTION_NON_EMPTY(name, value)`
- Depends on: `src/basic/bitfield.h`, `src/basic/format-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/core/cgroup.h`, `src/core/dbus-job.h`, `src/core/execute.h`, `src/core/manager.h`, `src/core/selinux-access.h`, `src/core/unit.h`, `src/core/varlink-cgroup.h`, `src/core/varlink-execute.h`, `src/core/varlink-unit.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/condition.h`, `src/shared/install.h`, `src/systemd/sd-json.h`

## src/core/varlink-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_list_units` (function, line 10) `int vl_method_list_units(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `varlink_unit_queue_job_one` (function, line 12) `int varlink_unit_queue_job_one( Unit *u, JobType type, JobMode mode, bool reload_if_possible, uint32_t *ret_job_id, sd_bus_error *reterr_bus_error);`
  - `vl_method_set_unit_properties` (function, line 20) `int vl_method_set_unit_properties(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
  - `varlink_error_no_such_unit` (function, line 22) `int varlink_error_no_such_unit(sd_varlink *v, const char *name);`
  - `VARLINK_ERROR_UNIT_NO_SUCH_UNIT` (macro, line 6) `#define VARLINK_ERROR_UNIT_NO_SUCH_UNIT`
  - `VARLINK_ERROR_UNIT_ONLY_BY_DEPENDENCY` (macro, line 7) `#define VARLINK_ERROR_UNIT_ONLY_BY_DEPENDENCY`
  - `VARLINK_ERROR_UNIT_DBUS_SHUTTING_DOWN` (macro, line 8) `#define VARLINK_ERROR_UNIT_DBUS_SHUTTING_DOWN`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/varlink-common.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`

## src/core/varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `build_managed_oom_json_array_element` (function, line 31) `static int build_managed_oom_json_array_element(Unit *u, const char *property, sd_json_variant **...`
  - `build_managed_oom_cgroups_json` (function, line 72) `static int build_managed_oom_cgroups_json(Manager *m, bool allow_empty, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 90) `LIST_FOREACH(units_by_type, u, m->units_by_type[t])`
  - `FOREACH_ELEMENT` (function, line 104) `FOREACH_ELEMENT(i, managed_oom_mode_properties)`
  - `manager_varlink_send_managed_oom_initial` (function, line 137) `static int manager_varlink_send_managed_oom_initial(Manager *m)`
  - `managed_oom_vl_reply` (function, line 160) `static int managed_oom_vl_reply(sd_varlink *link, sd_json_variant *parameters, const char *error_...`
  - `manager_varlink_managed_oom_connect` (function, line 183) `static int manager_varlink_managed_oom_connect(Manager *m)`
  - `manager_varlink_send_managed_oom_update` (function, line 226) `int manager_varlink_send_managed_oom_update(Unit *u)`
  - `FOREACH_ELEMENT` (function, line 267) `FOREACH_ELEMENT(i, managed_oom_mode_properties)`
  - `vl_method_subscribe_managed_oom_cgroups` (function, line 301) `static int vl_method_subscribe_managed_oom_cgroups(
                sd_varlink *link,
           ...`
  - `vl_disconnect` (function, line 350) `static void vl_disconnect(sd_varlink_server *s, sd_varlink *link, void *userdata)`
  - `manager_setup_varlink_server` (function, line 360) `int manager_setup_varlink_server(Manager *m)`
  - `manager_setup_varlink_metrics_server` (function, line 435) `int manager_setup_varlink_metrics_server(Manager *m)`
  - `varlink_server_listen_many_idempotent_sentinel` (function, line 448) `static int varlink_server_listen_many_idempotent_sentinel(
                sd_varlink_server *s,
...`
  - `varlink_server_listen_many_idempotent_sentinel` (function, line 489) `varlink_server_listen_many_idempotent_sentinel((s), (known_fresh), (prefix), __VA_ARGS__, NULL)

...`
  - `manager_varlink_init_user_api` (function, line 515) `static int manager_varlink_init_user_api(Manager *m)`
  - `manager_varlink_init_metrics` (function, line 538) `static int manager_varlink_init_metrics(Manager *m)`
  - `manager_varlink_init` (function, line 557) `int manager_varlink_init(Manager *m)`
  - `manager_varlink_done` (function, line 570) `void manager_varlink_done(Manager *m)`
  - `manager_varlink_send_pending_reload_message` (function, line 585) `void manager_varlink_send_pending_reload_message(Manager *m)`
  - `installed` (function, line 576) `* installed (vl_disconnect() above) to be called, where we will unref it too. */ sd_varlink_close_unref(TAKE_PTR(m->managed_oom_varlink));`
  - `varlink_server_listen_many_idempotent` (macro, line 488) `#define varlink_server_listen_many_idempotent(s, known_fresh, prefix, ...)`
- Depends on: `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/core/manager.h`, `src/core/unit.h`, `src/core/varlink-dynamic-user.h`, `src/core/varlink-manager.h`, `src/core/varlink-metrics.h`, `src/core/varlink-unit.h`, `src/core/varlink.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/metrics.h`, `src/shared/varlink-io.systemd.ManagedOOM.h`, `src/shared/varlink-io.systemd.Manager.h`, `src/shared/varlink-io.systemd.Unit.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/shared/varlink-io.systemd.service.h`, `src/shared/varlink-serialize.h`, `src/systemd/sd-varlink.h`

## src/core/varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_setup_varlink_server` (function, line 6) `int manager_setup_varlink_server(Manager *m);`
  - `manager_setup_varlink_metrics_server` (function, line 7) `int manager_setup_varlink_metrics_server(Manager *m);`
  - `manager_varlink_init` (function, line 9) `int manager_varlink_init(Manager *m);`
  - `manager_varlink_done` (function, line 10) `void manager_varlink_done(Manager *m);`
  - `manager_varlink_send_managed_oom_update` (function, line 15) `int manager_varlink_send_managed_oom_update(Unit *u);`
  - `manager_varlink_send_pending_reload_message` (function, line 17) `void manager_varlink_send_pending_reload_message(Manager *m);`
- Depends on: `src/core/core-forward.h`
- Imported by: `src/core/dbus-cgroup.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit.c`, `src/core/varlink.c`
