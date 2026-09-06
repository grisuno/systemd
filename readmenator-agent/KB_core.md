# Subsystem: core

## src/core/all-units.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/apparmor-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_apparmor_setup` (function, line 17) `int mac_apparmor_setup(void)`
  - `FOREACH_STRING` (function, line 31) `FOREACH_STRING(current_file, "/proc/self/attr/apparmor/current", "/proc/self/attr/current")`

## src/core/apparmor-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/audit-fd.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_core_audit_fd` (function, line 9) `int get_core_audit_fd(void)`
  - `close_core_audit_fd` (function, line 22) `void close_core_audit_fd(void)`

## src/core/audit-fd.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/automount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Automount` (struct, line 17)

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

## src/core/bpf-bind-iface.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `PASS_JUMP_OFF` (macro, line 20)

## src/core/bpf-devices.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/bpf-firewall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/bpf-foreign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BPFForeignKey` (struct, line 17)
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

## src/core/bpf-foreign.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `CGROUP_HASH_SIZE_MAX` (macro, line 21)

## src/core/bpf-restrict-fs.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/bpf-restrict-ifaces.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/bpf-socket-bind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `CGROUP_CPU_QUOTA_DEFAULT_PERIOD_USEC` (macro, line 59)
  - `LOG_LEVEL_CGROUP_WRITE` (macro, line 65)
  - `FORMAT_CGROUP_DIFF_MAX` (macro, line 393)
  - `MATCH_DESERIALIZE` (macro, line 4302)
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 4321)
  - `MATCH_DESERIALIZE_METRIC` (macro, line 4338)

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
  - `cgroup_tasks_max_isset` (function, line 18) `static inline bool cgroup_tasks_max_isset(const CGroupTasksMax *tasks_max)`
  - `cgroup_context_want_memory_pressure` (function, line 355) `static inline bool cgroup_context_want_memory_pressure(const CGroupContext *c)`
  - `cgroup_context_has_device_policy` (function, line 362) `static inline bool cgroup_context_has_device_policy(const CGroupContext *c)`
  - `CGROUP_TASKS_MAX_UNSET` (macro, line 16)
  - `UNIT_CGROUP_BOOL` (macro, line 422)

## src/core/clock-warp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clock_reset_timewarp` (function, line 13) `int clock_reset_timewarp(void)`
  - `clock_apply_epoch` (function, line 24) `void clock_apply_epoch(bool allow_backwards)`

## src/core/clock-warp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/core-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `restrict_fs_bpf` (struct, line 54)

## src/core/crash-handler.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `freeze_or_exit_or_reboot` (function, line 24) `_noreturn_ void freeze_or_exit_or_reboot(void)`
  - `crash` (function, line 59) `_noreturn_ static void crash(int sig, siginfo_t *siginfo, void *context)`
  - `install_crash_handler` (function, line 196) `void install_crash_handler(void)`

## src/core/crash-handler.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-automount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `BUS_DEFINE_SET_CGROUP_WEIGHT` (macro, line 802)
  - `BUS_DEFINE_SET_CGROUP_LIMIT` (macro, line 839)

## src/core/dbus-cgroup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/dbus-device.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/core/dbus-device.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-execute.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BUS_EXEC_STATUS_VTABLE` (macro, line 8)
  - `BUS_EXEC_COMMAND_VTABLE` (macro, line 16)
  - `BUS_EXEC_COMMAND_LIST_VTABLE` (macro, line 19)
  - `BUS_EXEC_EX_COMMAND_LIST_VTABLE` (macro, line 22)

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

## src/core/dbus-job.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-kill.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/dbus-manager.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/core/dbus-manager.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-mount.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-path.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-scope.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `property_get_size_as_uint32` (macro, line 344)

## src/core/dbus-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-slice.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-socket.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-swap.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/dbus-target.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/core/dbus-target.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-timer.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-unit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/dbus-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BUS_DEFINE_SET_TRANSIENT` (macro, line 18)
  - `BUS_DEFINE_SET_TRANSIENT_IS_VALID` (macro, line 45)
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING` (macro, line 76)
  - `BUS_DEFINE_SET_TRANSIENT_TO_STRING_ALLOC` (macro, line 109)
  - `BUS_DEFINE_SET_TRANSIENT_PARSE` (macro, line 145)
  - `BUS_DEFINE_SET_TRANSIENT_PARSE_PTR` (macro, line 178)
  - `BUS_DEFINE_SET_TRANSIENT_STRING_WITH_CHECK` (macro, line 211)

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
  - `CONNECTIONS_MAX` (macro, line 49)

## src/core/dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 19)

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
  - `UID_CLAMP_INTO_RANGE` (macro, line 31)

## src/core/dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DynamicUser` (struct, line 9)
  - `DynamicCreds` (struct, line 20)

## src/core/efi-random.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lock_down_efi_variables` (function, line 11) `void lock_down_efi_variables(void)`

## src/core/efi-random.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/emergency-action.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/exec-credential.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SetupCredentialsContext` (struct, line 319)
  - `LoadCredentialArguments` (struct, line 336)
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

## src/core/exec-credential.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExecLoadCredential` (struct, line 7)
  - `ExecSetCredential` (struct, line 14)
  - `ExecImportCredential` (struct, line 21)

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
  - `IDLE_TIMEOUT_USEC` (macro, line 91)
  - `IDLE_TIMEOUT2_USEC` (macro, line 93)
  - `SNDBUF_SIZE` (macro, line 94)
  - `PROJ_ID_MIN` (macro, line 98)
  - `PROJ_ID_MAX` (macro, line 99)
  - `PROJ_ID_CLAMP_INTO_QUOTA_RANGE` (macro, line 100)
  - `MAX_PROJ_ID_RETRIES` (macro, line 2913)
  - `FD_PAIR_CONDITION` (macro, line 4276)
  - `FD_PAIR` (macro, line 4279)

## src/core/exec-invoke.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/execute-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `EXEC_DIRECTORY_TYPE_SHALL_CHOWN` (function, line 150) `static inline bool EXEC_DIRECTORY_TYPE_SHALL_CHOWN(ExecDirectoryType t)`
  - `exec_input_is_terminal` (function, line 487) `static inline bool exec_input_is_terminal(ExecInput i)`
  - `exec_context_has_tty` (function, line 494) `static inline bool exec_context_has_tty(const ExecContext *context)`
  - `exec_input_is_inheritable` (function, line 504) `static inline bool exec_input_is_inheritable(ExecInput i)`
  - `EXEC_STDIN_DATA_MAX` (macro, line 19)
  - `EXEC_PARAMETERS_INIT` (macro, line 473)
  - `LOG_EXEC_ID_FIELD` (macro, line 659)
  - `LOG_EXEC_INVOCATION_ID_FIELD` (macro, line 662)
  - `LOG_EXEC_MESSAGE` (macro, line 666)
  - `LOG_EXEC_ID` (macro, line 667)
  - `LOG_EXEC_INVOCATION_ID` (macro, line 668)
  - `_LOG_CONTEXT_PUSH_EXEC` (macro, line 669)
  - `LOG_CONTEXT_PUSH_EXEC` (macro, line 678)

## src/core/executor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 32) `static int help(void)`
  - `parse_argv` (function, line 63) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 178) `static int run(int argc, char *argv[])`
  - `main` (function, line 272) `int main(int argc, char *argv[])`

## src/core/fuzz-execute-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exec_fuzz_one` (function, line 30) `static void exec_fuzz_one(FILE *f, FDSet *fdset)`
  - `LLVMFuzzerTestOneInput` (function, line 79) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/core/fuzz-manager-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/core/fuzz-unit-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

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

## src/core/generator-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/ima-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ima_setup` (function, line 19) `int ima_setup(void)`
  - `IMA_SECFS_DIR` (macro, line 15)
  - `IMA_SECFS_POLICY` (macro, line 17)
  - `IMA_POLICY_PATH` (macro, line 18)

## src/core/ima-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/import-creds.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ImportCredentialsContext` (struct, line 69)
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
  - `QEMU_FWCFG_PATH` (macro, line 374)

## src/core/import-creds.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/ipe-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ipe_setup` (function, line 20) `int ipe_setup(void)`
  - `STRV_FOREACH` (function, line 43) `STRV_FOREACH(policy, policies)`
  - `IPE_SECFS_DIR` (macro, line 16)
  - `IPE_SECFS_NEW_POLICY` (macro, line 18)
  - `IPE_SECFS_POLICIES` (macro, line 19)

## src/core/ipe-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JobDependency` (struct, line 77)
  - `Job` (struct, line 90)
  - `job_type_is_mergeable` (function, line 166) `static inline bool job_type_is_mergeable(JobType a, JobType b)`
  - `job_type_is_conflicting` (function, line 170) `static inline bool job_type_is_conflicting(JobType a, JobType b)`
  - `job_type_is_superset` (function, line 174) `static inline bool job_type_is_superset(JobType a, JobType b)`

## src/core/kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `kill_context_init` (function, line 9) `void kill_context_init(KillContext *c)`
  - `kill_context_dump` (function, line 20) `void kill_context_dump(KillContext *c, FILE *f, const char *prefix)`

## src/core/kill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `KillContext` (struct, line 16)
  - `restart_kill_signal` (function, line 46) `static inline int restart_kill_signal(const KillContext *c)`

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

## src/core/kmod-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/load-dropin.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/load-fragment.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `DEFINE_SETTER` (macro, line 581)

## src/core/main.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/manager-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/manager-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DESTROY_IPC_FLAG` (macro, line 5)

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
  - `MANAGER_SOCKET_RCVBUF_SIZE` (macro, line 101)
  - `JOBS_IN_PROGRESS_WAIT_USEC` (macro, line 104)
  - `JOBS_IN_PROGRESS_QUIET_WAIT_USEC` (macro, line 105)
  - `JOBS_IN_PROGRESS_PERIOD_USEC` (macro, line 106)
  - `JOBS_IN_PROGRESS_PERIOD_DIVISOR` (macro, line 107)
  - `MANAGER_BUS_BUSY_THRESHOLD` (macro, line 111)
  - `MANAGER_BUS_MESSAGE_BUDGET` (macro, line 114)
  - `DEFAULT_TASKS_MAX` (macro, line 115)

## src/core/manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `libmnt_monitor` (struct, line 15)
  - `UnitDefaults` (struct, line 128)
  - `Manager` (struct, line 158)
  - `manager_default_timeout_abort_usec` (function, line 497) `static inline usec_t manager_default_timeout_abort_usec(Manager *m)`
  - `MANAGER_MAX_NAMES` (macro, line 18)
  - `MANAGER_IS_SYSTEM` (macro, line 502)
  - `MANAGER_IS_USER` (macro, line 504)
  - `MANAGER_IS_RELOADING` (macro, line 505)
  - `MANAGER_IS_FINISHED` (macro, line 507)
  - `MANAGER_IS_RUNNING` (macro, line 511)
  - `MANAGER_IS_SWITCHING_ROOT` (macro, line 512)
  - `MANAGER_IS_TEST_RUN` (macro, line 514)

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
  - `RETRY_UMOUNT_MAX` (macro, line 44)

## src/core/mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MountParameters` (struct, line 32)
  - `Mount` (struct, line 45)

## src/core/namespace.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountEntry` (struct, line 99)
  - `MountList` (struct, line 129)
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
  - `DEV_MOUNT_OPTIONS` (macro, line 57)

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
  - `bpf_delegate_commands_from_string` (function, line 262) `static inline int bpf_delegate_commands_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_commands_to_string` (function, line 266) `static inline char * bpf_delegate_commands_to_string(uint64_t u)`
  - `bpf_delegate_maps_from_string` (function, line 270) `static inline int bpf_delegate_maps_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_maps_to_string` (function, line 274) `static inline char * bpf_delegate_maps_to_string(uint64_t u)`
  - `bpf_delegate_programs_from_string` (function, line 278) `static inline int bpf_delegate_programs_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_programs_to_string` (function, line 282) `static inline char * bpf_delegate_programs_to_string(uint64_t u)`
  - `bpf_delegate_attachments_from_string` (function, line 286) `static inline int bpf_delegate_attachments_from_string(const char *s, uint64_t *ret)`
  - `bpf_delegate_attachments_to_string` (function, line 290) `static inline char * bpf_delegate_attachments_to_string(uint64_t u)`
  - `PINNED_RESOURCE_NULL` (macro, line 105)
  - `RUN_SYSTEMD_EMPTY` (macro, line 229)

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

## src/core/path.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PathSpec` (struct, line 17)
  - `Path` (struct, line 52)
  - `ActivationDetailsPath` (struct, line 69)
  - `path_spec_owns_inotify_fd` (function, line 37) `static inline bool path_spec_owns_inotify_fd(PathSpec *s, int fd)`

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

## src/core/scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Scope` (struct, line 18)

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

## src/core/selinux-access.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_selinux_access_check` (macro, line 17)
  - `mac_selinux_unit_access_check` (macro, line 20)
  - `mac_selinux_access_check_varlink` (macro, line 23)
  - `mac_selinux_unit_access_check_varlink` (macro, line 26)

## src/core/selinux-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_selinux_setup` (function, line 14) `int mac_selinux_setup(bool *loaded_policy)`

## src/core/selinux-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_selinux_setup` (function, line 9) `static inline int mac_selinux_setup(bool *loaded_policy)`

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
  - `STATUS_TEXT_MAX` (macro, line 58)
  - `service_spawn` (macro, line 60)

## src/core/service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ServiceFDStore` (struct, line 108)
  - `ServiceExtraFD` (struct, line 119)
  - `Service` (struct, line 124)
  - `service_timeout_abort_usec` (function, line 261) `static inline usec_t service_timeout_abort_usec(Service *s)`
  - `service_get_notify_access` (function, line 266) `static inline NotifyAccess service_get_notify_access(Service *s)`
  - `service_get_watchdog_usec` (function, line 271) `static inline usec_t service_get_watchdog_usec(Service *s)`
  - `SERVICE_REFRESH_ON_RELOAD_DEFAULT` (macro, line 105)

## src/core/show-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_show_status` (function, line 24) `int parse_show_status(const char *s, ShowStatus *ret)`
  - `status_vprintf` (function, line 37) `int status_vprintf(const char *status, ShowStatusFlags flags, const char *format, va_list ap)`
  - `status_printf` (function, line 120) `int status_printf(const char *status, ShowStatusFlags flags, const char *format, ...)`

## src/core/show-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `show_status_on` (function, line 30) `static inline bool show_status_on(ShowStatus s)`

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

## src/core/slice.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Slice` (struct, line 8)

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

## src/core/smack-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketPeer` (struct, line 56)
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
  - `log_socket_option_errno` (macro, line 1018)
  - `log_address_error_errno` (macro, line 1515)

## src/core/socket.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketPort` (struct, line 47)
  - `Socket` (struct, line 78)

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

## src/core/swap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SwapParameters` (struct, line 33)
  - `Swap` (struct, line 40)

## src/core/taint.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `short_uid_gid_range` (function, line 18) `static int short_uid_gid_range(UIDRangeUsernsMode mode)`
  - `taint_strv` (function, line 34) `char** taint_strv(void)`
  - `taint_string` (function, line 84) `char* taint_string(void)`

## src/core/taint.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/target.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Target` (struct, line 7)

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

## src/core/timer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TimerValue` (struct, line 18)
  - `Timer` (struct, line 37)
  - `ActivationDetailsTimer` (struct, line 67)
  - `TIMER_MONOTONIC_CLOCK` (macro, line 71)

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
  - `CYCLIC_TRANSACTIONS_MAX` (macro, line 18)

## src/core/transaction.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transaction` (struct, line 6)

## src/core/unit-dependency-atom.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_dependency_to_atom` (function, line 102) `UnitDependencyAtom unit_dependency_to_atom(UnitDependency d)`
  - `unit_dependency_from_unique_atom` (function, line 111) `UnitDependency unit_dependency_from_unique_atom(UnitDependencyAtom atom)`

## src/core/unit-dependency-atom.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/unit-printf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `MATCH_DESERIALIZE` (macro, line 174)
  - `MATCH_DESERIALIZE_IMMEDIATE` (macro, line 188)

## src/core/unit-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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
  - `MENTIONWORTHY_CPU_NSEC` (macro, line 70)
  - `MENTIONWORTHY_MEMORY_BYTES` (macro, line 71)
  - `MENTIONWORTHY_IO_BYTES` (macro, line 72)
  - `MENTIONWORTHY_IP_BYTES` (macro, line 73)
  - `NOTICEWORTHY_CPU_NSEC` (macro, line 76)
  - `NOTICEWORTHY_MEMORY_BYTES` (macro, line 77)
  - `NOTICEWORTHY_IO_BYTES` (macro, line 78)
  - `NOTICEWORTHY_IP_BYTES` (macro, line 79)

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
  - `DEFINE_ACTIVATION_DETAILS_CAST` (macro, line 148)
  - `ACTIVATION_DETAILS` (macro, line 157)
  - `DEFINE_CAST` (macro, line 782)
  - `UNIT` (macro, line 791)
  - `UNIT_HAS_EXEC_CONTEXT` (macro, line 797)
  - `UNIT_HAS_CGROUP_CONTEXT` (macro, line 799)
  - `UNIT_HAS_KILL_CONTEXT` (macro, line 800)
  - `UNIT_DEREF` (macro, line 951)
  - `UNIT_ISSET` (macro, line 953)
  - `LOG_EXTRA_FIELDS_MAX` (macro, line 1104)
  - `log_unit_full_errno_zerook` (macro, line 1107)
  - `log_unit_full_errno` (macro, line 1119)
  - `log_unit_full` (macro, line 1126)
  - `log_unit_debug` (macro, line 1128)
  - `log_unit_info` (macro, line 1130)
  - `log_unit_notice` (macro, line 1131)
  - `log_unit_warning` (macro, line 1132)
  - `log_unit_error` (macro, line 1133)
  - `log_unit_debug_errno` (macro, line 1134)
  - `log_unit_info_errno` (macro, line 1136)
  - `log_unit_notice_errno` (macro, line 1137)
  - `log_unit_warning_errno` (macro, line 1138)
  - `log_unit_error_errno` (macro, line 1139)
  - `log_unit_trace` (macro, line 1142)
  - `log_unit_trace_errno` (macro, line 1143)
  - `log_unit_trace` (macro, line 1145)
  - `log_unit_trace_errno` (macro, line 1146)
  - `log_unit_struct_errno` (macro, line 1148)
  - `log_unit_struct` (macro, line 1159)
  - `log_unit_struct_iovec_errno` (macro, line 1161)
  - `log_unit_struct_iovec` (macro, line 1172)
  - `LOG_UNIT_MESSAGE` (macro, line 1176)
  - `LOG_UNIT_ID` (macro, line 1177)
  - `LOG_UNIT_INVOCATION_ID` (macro, line 1178)
  - `MAX_FOREACH_DEPENDENCY_RESTART` (macro, line 1197)
  - `_UNIT_FOREACH_DEPENDENCY` (macro, line 1202)
  - `UNIT_FOREACH_DEPENDENCY` (macro, line 1248)
  - `UNIT_FOREACH_DEPENDENCY_SAFE` (macro, line 1250)
  - `_LOG_CONTEXT_PUSH_UNIT` (macro, line 1252)
  - `LOG_CONTEXT_PUSH_UNIT` (macro, line 1260)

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

## src/core/varlink-cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/core/varlink-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_error_id_from_bus_error` (function, line 11) `const char* varlink_error_id_from_bus_error(const sd_bus_error *e)`
  - `rlimit_build_json` (function, line 31) `int rlimit_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `rlimit_table_build_json` (function, line 62) `int rlimit_table_build_json(sd_json_variant **ret, const char *name, void *userdata)`
  - `cpuset_build_json` (function, line 82) `int cpuset_build_json(sd_json_variant **ret, const char *name, void *userdata)`

## src/core/varlink-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/varlink-dynamic-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/varlink-execute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/core/varlink-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VARLINK_ERROR_MANAGER_RATE_LIMIT_REACHED` (macro, line 5)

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

## src/core/varlink-metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `METRIC_IO_SYSTEMD_MANAGER_PREFIX` (macro, line 5)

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
  - `JSON_BUILD_EMERGENCY_ACTION_NON_EMPTY` (macro, line 25)

## src/core/varlink-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VARLINK_ERROR_UNIT_NO_SUCH_UNIT` (macro, line 5)
  - `VARLINK_ERROR_UNIT_ONLY_BY_DEPENDENCY` (macro, line 7)
  - `VARLINK_ERROR_UNIT_DBUS_SHUTTING_DOWN` (macro, line 8)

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
  - `varlink_server_listen_many_idempotent` (macro, line 487)

## src/core/varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
