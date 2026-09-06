# Subsystem: nspawn

## src/nspawn/fuzz-nspawn-oci.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/nspawn/fuzz-nspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/nspawn/nspawn-bind-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_and_symlink` (function, line 23) `static int write_and_symlink(
                const char *root,
                sd_json_variant *...`
  - `write_membership` (function, line 73) `static int write_membership(const char *root, const char *user, const char *group)`
  - `bind_user_setup` (function, line 107) `int bind_user_setup(const MachineBindUserContext *c, const char *root)`
  - `FOREACH_ARRAY` (function, line 134) `FOREACH_ARRAY(d, c->data, c->n_data)`
  - `STRV_FOREACH` (function, line 170) `STRV_FOREACH(u, stripped_group->members)`
  - `STRV_FOREACH` (function, line 208) `STRV_FOREACH(g, stripped_user->member_of)`

## src/nspawn/nspawn-bind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chown_cgroup_path` (function, line 21) `static int chown_cgroup_path(const char *path, uid_t uid_shift)`
  - `create_subcgroup` (function, line 47) `int create_subcgroup(
                const PidRef *pid,
                bool keep_unit,
        ...`
  - `mount_cgroups` (function, line 143) `int mount_cgroups(const char *dest, bool accept_existing)`
  - `bind_mount_cgroup_hierarchy` (function, line 171) `int bind_mount_cgroup_hierarchy(void)`

## src/nspawn/nspawn-cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-expose-ports.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `expose_port_parse` (function, line 16) `int expose_port_parse(ExposePort **l, const char *s)`
  - `expose_port_free_all` (function, line 74) `void expose_port_free_all(ExposePort *p)`
  - `expose_port_flush` (function, line 78) `int expose_port_flush(sd_netlink *nfnl, ExposePort* l, int af, union in_addr_union *exposed)`
  - `LIST_FOREACH` (function, line 92) `LIST_FOREACH(ports, p, l)`
  - `expose_port_execute` (function, line 110) `int expose_port_execute(sd_netlink *rtnl, sd_netlink *nfnl, ExposePort *l, int af, union in_addr_...`
  - `LIST_FOREACH` (function, line 144) `LIST_FOREACH(ports, p, l)`
  - `expose_port_send_rtnl` (function, line 162) `int expose_port_send_rtnl(int send_fd)`
  - `expose_port_watch_rtnl` (function, line 181) `int expose_port_watch_rtnl(
                sd_event *event,
                int recv_fd,
       ...`

## src/nspawn/nspawn-expose-ports.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExposePort` (struct, line 7)

## src/nspawn/nspawn-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountPoint` (struct, line 548)
  - `custom_mount_add` (function, line 30) `CustomMount* custom_mount_add(CustomMount **l, size_t *n, CustomMountType t)`
  - `custom_mount_free_all` (function, line 52) `void custom_mount_free_all(CustomMount *l, size_t n)`
  - `FOREACH_ARRAY` (function, line 54) `FOREACH_ARRAY(m, l, n)`
  - `custom_mount_compare` (function, line 75) `static int custom_mount_compare(const CustomMount *a, const CustomMount *b)`
  - `source_path_parse` (function, line 85) `static int source_path_parse(const char *p, char **ret)`
  - `source_path_parse_nullable` (function, line 107) `static int source_path_parse_nullable(const char *p, char **ret)`
  - `resolve_source_path` (function, line 119) `static char *resolve_source_path(const char *dest, const char *source)`
  - `allocate_temporary_source` (function, line 129) `static int allocate_temporary_source(CustomMount *m)`
  - `custom_mount_prepare_all` (function, line 150) `int custom_mount_prepare_all(const char *dest, CustomMount *l, size_t n)`
  - `FOREACH_ARRAY` (function, line 162) `FOREACH_ARRAY(m, l, n)`
  - `STRV_FOREACH` (function, line 189) `STRV_FOREACH(j, m->lower)`
  - `bind_mount_parse` (function, line 233) `int bind_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only)`
  - `tmpfs_mount_parse` (function, line 276) `int tmpfs_mount_parse(CustomMount **l, size_t *n, const char *s)`
  - `overlay_mount_parse` (function, line 311) `int overlay_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only)`
  - `STRV_FOREACH` (function, line 354) `STRV_FOREACH(i, lower)`
  - `inaccessible_mount_parse` (function, line 386) `int inaccessible_mount_parse(CustomMount **l, size_t *n, const char *s)`
  - `tmpfs_patch_options` (function, line 409) `int tmpfs_patch_options(
                const char *options,
                uid_t uid_shift,
  ...`
  - `mount_sysfs` (function, line 439) `int mount_sysfs(const char *dest, MountSettingsMask mount_settings)`
  - `FOREACH_STRING` (function, line 484) `FOREACH_STRING(x, "block", "bus", "class", "dev", "devices", "kernel")`
  - `FOREACH_STRING` (function, line 516) `FOREACH_STRING(p, "/fs/cgroup", "/fs/bpf")`
  - `mount_all` (function, line 530) `int mount_all(const char *dest,
              MountSettingsMask mount_settings,
              uid...`
  - `FOREACH_ELEMENT` (function, line 637) `FOREACH_ELEMENT(m, mount_table)`
  - `parse_mount_bind_options` (function, line 758) `static int parse_mount_bind_options(const char *options, unsigned long *open_tree_flags, char **m...`
  - `mount_bind` (function, line 800) `static int mount_bind(const char *dest, CustomMount *m, uid_t uid_shift, uid_t uid_range)`
  - `mount_tmpfs` (function, line 918) `static int mount_tmpfs(const char *dest, CustomMount *m, uid_t uid_shift, const char *selinux_api...`
  - `joined_and_escaped_lower_dirs` (function, line 943) `static char *joined_and_escaped_lower_dirs(char **lower)`
  - `mount_overlay` (function, line 958) `static int mount_overlay(const char *dest, CustomMount *m)`
  - `mount_inaccessible` (function, line 1000) `static int mount_inaccessible(const char *dest, CustomMount *m)`
  - `mount_arbitrary` (function, line 1031) `static int mount_arbitrary(const char *dest, CustomMount *m)`
  - `mount_custom` (function, line 1050) `int mount_custom(
                const char *dest,
                CustomMount *mounts, size_t n...`
  - `FOREACH_ARRAY` (function, line 1061) `FOREACH_ARRAY(m, mounts, n)`
  - `has_custom_root_mount` (function, line 1104) `bool has_custom_root_mount(const CustomMount *mounts, size_t n)`
  - `setup_volatile_state` (function, line 1112) `static int setup_volatile_state(const char *directory)`
  - `setup_volatile_state_after_remount_idmap` (function, line 1127) `static int setup_volatile_state_after_remount_idmap(const char *directory, uid_t uid_shift, const...`
  - `setup_volatile_yes` (function, line 1153) `static int setup_volatile_yes(const char *directory, uid_t uid_shift, const char *selinux_apifs_c...`
  - `setup_volatile_overlay` (function, line 1248) `static int setup_volatile_overlay(const char *directory, uid_t uid_shift, const char *selinux_api...`
  - `setup_volatile_mode` (function, line 1309) `int setup_volatile_mode(
                const char *directory,
                VolatileMode mode...`
  - `setup_volatile_mode_after_remount_idmap` (function, line 1331) `int setup_volatile_mode_after_remount_idmap(
                const char *directory,
             ...`
  - `pivot_root_parse` (function, line 1349) `int pivot_root_parse(char **pivot_root_new, char **pivot_root_old, const char *s)`
  - `setup_pivot_root` (function, line 1383) `int setup_pivot_root(const char *directory, const char *pivot_root_new, const char *pivot_root_old)`
  - `pin_fully_visible_api_fs` (function, line 1459) `int pin_fully_visible_api_fs(void)`
  - `do_wipe_fully_visible_api_fs` (function, line 1478) `static int do_wipe_fully_visible_api_fs(void)`
  - `wipe_fully_visible_api_fs` (function, line 1494) `int wipe_fully_visible_api_fs(int mntns_fd)`
  - `PROC_DEFAULT_MOUNT_FLAGS` (macro, line 527)
  - `SYS_DEFAULT_MOUNT_FLAGS` (macro, line 529)
  - `PROC_INACCESSIBLE_REG` (macro, line 535)
  - `PROC_READ_ONLY` (macro, line 541)
  - `NSPAWN_PRIVATE_FULLY_VISIBLE_PROCFS` (macro, line 1456)
  - `NSPAWN_PRIVATE_FULLY_VISIBLE_SYSFS` (macro, line 1458)

## src/nspawn/nspawn-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CustomMount` (struct, line 36)

## src/nspawn/nspawn-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `remove_one_link` (function, line 41) `static int remove_one_link(sd_netlink *rtnl, const char *name)`
  - `set_alternative_ifname` (function, line 65) `static int set_alternative_ifname(sd_netlink *rtnl, const char *ifname, const char *altifname)`
  - `add_veth` (function, line 88) `static int add_veth(
                sd_netlink *rtnl,
                const PidRef *pid,
       ...`
  - `setup_veth` (function, line 164) `int setup_veth(const char *machine_name,
               const PidRef *pid,
               char if...`
  - `setup_veth_extra` (function, line 215) `int setup_veth_extra(
                const char *machine_name,
                const PidRef *pid...`
  - `STRV_FOREACH_PAIR` (function, line 234) `STRV_FOREACH_PAIR(a, b, pairs)`
  - `join_bridge` (function, line 255) `static int join_bridge(sd_netlink *rtnl, const char *veth_name, const char *bridge_name)`
  - `create_bridge` (function, line 290) `static int create_bridge(sd_netlink *rtnl, const char *bridge_name)`
  - `setup_bridge` (function, line 325) `int setup_bridge(const char *veth_name, const char *bridge_name, bool create)`
  - `remove_bridge` (function, line 366) `int remove_bridge(const char *bridge_name)`
  - `test_network_interface_initialized` (function, line 398) `static int test_network_interface_initialized(const char *name)`
  - `test_network_interfaces_initialized` (function, line 426) `int test_network_interfaces_initialized(char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 429) `STRV_FOREACH_PAIR(a, b, iface_pairs)`
  - `resolve_network_interface_names` (function, line 436) `int resolve_network_interface_names(char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 445) `STRV_FOREACH_PAIR(from, to, iface_pairs)`
  - `netns_child_begin` (function, line 468) `static int netns_child_begin(int netns_fd, int *ret_original_netns_fd)`
  - `netns_fork_and_wait` (function, line 510) `static int netns_fork_and_wait(int netns_fd, int *ret_original_netns_fd)`
  - `move_wlan_interface_impl` (function, line 534) `static int move_wlan_interface_impl(sd_netlink **genl, int netns_fd, sd_device *dev)`
  - `move_wlan_interface_one` (function, line 574) `static int move_wlan_interface_one(
                        sd_netlink **rtnl,
                  ...`
  - `move_network_interface_one` (function, line 640) `static int move_network_interface_one(sd_netlink **rtnl, int netns_fd, sd_device *dev, const char...`
  - `move_network_interfaces` (function, line 680) `int move_network_interfaces(int netns_fd, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 690) `STRV_FOREACH_PAIR(from, to, iface_pairs)`
  - `move_back_network_interfaces` (function, line 711) `int move_back_network_interfaces(int child_netns_fd, char **interface_pairs)`
  - `setup_macvlan` (function, line 735) `int setup_macvlan(const char *machine_name, const PidRef *pid, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 749) `STRV_FOREACH_PAIR(i, b, iface_pairs)`
  - `remove_macvlan_impl` (function, line 820) `static int remove_macvlan_impl(char **interface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 830) `STRV_FOREACH_PAIR(a, b, interface_pairs)`
  - `remove_macvlan` (function, line 847) `int remove_macvlan(int child_netns_fd, char **interface_pairs)`
  - `setup_ipvlan` (function, line 870) `int setup_ipvlan(const char *machine_name, const PidRef *pid, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 883) `STRV_FOREACH_PAIR(i, b, iface_pairs)`
  - `veth_extra_parse` (function, line 945) `int veth_extra_parse(char ***l, const char *p)`
  - `remove_veth_links` (function, line 975) `int remove_veth_links(const char *primary, char **pairs)`
  - `network_iface_pair_parse` (function, line 997) `static int network_iface_pair_parse(const char* iftype, char ***l, const char *p, const char* ifp...`
  - `interface_pair_parse` (function, line 1045) `int interface_pair_parse(char ***l, const char *p)`
  - `macvlan_pair_parse` (function, line 1049) `int macvlan_pair_parse(char ***l, const char *p)`
  - `ipvlan_pair_parse` (function, line 1053) `int ipvlan_pair_parse(char ***l, const char *p)`
  - `HOST_HASH_KEY` (macro, line 35)
  - `CONTAINER_HASH_KEY` (macro, line 37)
  - `VETH_EXTRA_HOST_HASH_KEY` (macro, line 38)
  - `VETH_EXTRA_CONTAINER_HASH_KEY` (macro, line 39)
  - `MACVLAN_HASH_KEY` (macro, line 40)

## src/nspawn/nspawn-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-oci.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rlimit_data` (struct, line 210)
  - `oci_mount_data` (struct, line 459)
  - `namespace_data` (struct, line 567)
  - `mapping_data` (struct, line 654)
  - `device_data` (struct, line 894)
  - `memory_data` (struct, line 1106)
  - `cpu_data` (struct, line 1173)
  - `device_data` (struct, line 1313)
  - `device_data` (struct, line 1373)
  - `syscall_rule` (struct, line 1667)
  - `oci_unexpected` (function, line 89) `static int oci_unexpected(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `oci_dispatch` (function, line 94) `static int oci_dispatch(sd_json_variant *v, const sd_json_dispatch_field table[], sd_json_dispatc...`
  - `oci_unsupported` (function, line 98) `static int oci_unsupported(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_terminal` (function, line 103) `static int oci_terminal(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, voi...`
  - `oci_console_dimension` (function, line 112) `static int oci_console_dimension(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `oci_console_size` (function, line 128) `static int oci_console_size(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_args` (function, line 140) `static int oci_args(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_rlimit_type` (function, line 160) `static int oci_rlimit_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_rlimit_value` (function, line 180) `static int oci_rlimit_value(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_rlimits` (function, line 202) `static int oci_rlimits(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 207) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_capability_array` (function, line 250) `static int oci_capability_array(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 255) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_capabilities` (function, line 281) `static int oci_capabilities(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_oom_score_adj` (function, line 307) `static int oci_oom_score_adj(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_supplementary_gids` (function, line 322) `static int oci_supplementary_gids(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 327) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_user` (function, line 347) `static int oci_user(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_process` (function, line 359) `static int oci_process(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `oci_root` (function, line 380) `static int oci_root(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_hostname` (function, line 407) `static int oci_hostname(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, voi...`
  - `oci_exclude_mount` (function, line 420) `static bool oci_exclude_mount(const char *path)`
  - `oci_mount_data_done` (function, line 465) `static void oci_mount_data_done(oci_mount_data *data)`
  - `oci_mounts` (function, line 474) `static int oci_mounts(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 479) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_namespace_type` (function, line 537) `static int oci_namespace_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `namespace_data_done` (function, line 571) `static void namespace_data_done(struct namespace_data *data)`
  - `oci_namespaces` (function, line 577) `static int oci_namespaces(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 583) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_uid_gid_range` (function, line 628) `static int oci_uid_gid_range(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_uid_gid_mappings` (function, line 652) `static int oci_uid_gid_mappings(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_device_type` (function, line 711) `static int oci_device_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_device_major` (function, line 730) `static int oci_device_major(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_device_minor` (function, line 743) `static int oci_device_minor(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_device_file_mode` (function, line 756) `static int oci_device_file_mode(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_devices` (function, line 772) `static int oci_devices(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 777) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroups_path` (function, line 852) `static int oci_cgroups_path(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_cgroup_device_type` (function, line 876) `static int oci_cgroup_device_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `oci_cgroup_device_access` (function, line 903) `static int oci_cgroup_device_access(const char *name, sd_json_variant *v, sd_json_dispatch_flags_...`
  - `oci_cgroup_devices` (function, line 925) `static int oci_cgroup_devices(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 933) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `FOREACH_ARRAY` (function, line 1019) `FOREACH_ARRAY(d, list, n_list)`
  - `oci_cgroup_memory_limit` (function, line 1081) `static int oci_cgroup_memory_limit(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t...`
  - `oci_cgroup_memory` (function, line 1103) `static int oci_cgroup_memory(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_cgroup_cpu_shares` (function, line 1179) `static int oci_cgroup_cpu_shares(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t f...`
  - `oci_cgroup_cpu_quota` (function, line 1192) `static int oci_cgroup_cpu_quota(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_cgroup_cpu_cpus` (function, line 1203) `static int oci_cgroup_cpu_cpus(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `oci_cgroup_cpu` (function, line 1218) `static int oci_cgroup_cpu(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `cgroup_weight_blkio_to_io` (function, line 1278) `static uint64_t cgroup_weight_blkio_to_io(uint64_t blkio_weight)`
  - `oci_cgroup_block_io_weight` (function, line 1285) `static int oci_cgroup_block_io_weight(const char *name, sd_json_variant *v, sd_json_dispatch_flag...`
  - `oci_cgroup_block_io_weight_device` (function, line 1306) `static int oci_cgroup_block_io_weight_device(const char *name, sd_json_variant *v, sd_json_dispat...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1311) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroup_block_io_throttle` (function, line 1360) `static int oci_cgroup_block_io_throttle(const char *name, sd_json_variant *v, sd_json_dispatch_fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1371) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroup_block_io` (function, line 1414) `static int oci_cgroup_block_io(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `oci_cgroup_pids` (function, line 1430) `static int oci_cgroup_pids(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_resources` (function, line 1471) `static int oci_resources(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, vo...`
  - `sysctl_key_valid` (function, line 1488) `static bool sysctl_key_valid(const char *s)`
  - `oci_sysctl` (function, line 1519) `static int oci_sysctl(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void ...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1525) `JSON_VARIANT_OBJECT_FOREACH(k, w, v)`
  - `oci_seccomp_action_from_string` (function, line 1548) `static int oci_seccomp_action_from_string(const char *name, uint32_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1565) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(name, i->name))`
  - `oci_seccomp_arch_from_string` (function, line 1574) `static int oci_seccomp_arch_from_string(const char *name, uint32_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1607) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(i->name, name))`
  - `oci_seccomp_compare_from_string` (function, line 1616) `static int oci_seccomp_compare_from_string(const char *name, enum scmp_compare *ret)`
  - `FOREACH_ELEMENT` (function, line 1631) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(i->name, name))`
  - `oci_seccomp_archs` (function, line 1640) `static int oci_seccomp_archs(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1645) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `syscall_rule_done` (function, line 1673) `static void syscall_rule_done(struct syscall_rule *rule)`
  - `oci_seccomp_action` (function, line 1680) `static int oci_seccomp_action(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `oci_seccomp_op` (function, line 1691) `static int oci_seccomp_op(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `oci_seccomp_args` (function, line 1702) `static int oci_seccomp_args(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1707) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_seccomp_syscalls` (function, line 1749) `static int oci_seccomp_syscalls(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1754) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `STRV_FOREACH` (function, line 1772) `STRV_FOREACH(i, rule.names)`
  - `oci_seccomp` (function, line 1791) `static int oci_seccomp(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `oci_rootfs_propagation` (function, line 1838) `static int oci_rootfs_propagation(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `oci_masked_paths` (function, line 1850) `static int oci_masked_paths(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1854) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_readonly_paths` (function, line 1890) `static int oci_readonly_paths(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1894) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_linux` (function, line 1932) `static int oci_linux(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *...`
  - `oci_hook_timeout` (function, line 1954) `static int oci_hook_timeout(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_hooks_array` (function, line 1967) `static int oci_hooks_array(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1972) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_hooks` (function, line 2020) `static int oci_hooks(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *...`
  - `oci_annotations` (function, line 2032) `static int oci_annotations(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 2036) `JSON_VARIANT_OBJECT_FOREACH(k, w, v)`
  - `oci_load` (function, line 2052) `int oci_load(FILE *f, const char *bundle, Settings **ret)`
  - `CGROUP_CPU_SHARES_INVALID` (macro, line 79)
  - `CGROUP_CPU_SHARES_MIN` (macro, line 80)
  - `CGROUP_CPU_SHARES_MAX` (macro, line 81)
  - `CGROUP_CPU_SHARES_DEFAULT` (macro, line 82)
  - `CGROUP_BLKIO_WEIGHT_INVALID` (macro, line 85)
  - `CGROUP_BLKIO_WEIGHT_MIN` (macro, line 86)
  - `CGROUP_BLKIO_WEIGHT_MAX` (macro, line 87)
  - `CGROUP_BLKIO_WEIGHT_DEFAULT` (macro, line 88)

## src/nspawn/nspawn-oci.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-register.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `append_machine_properties` (function, line 20) `static int append_machine_properties(
                sd_bus_message *m,
                CustomMo...`
  - `FOREACH_ARRAY` (function, line 49) `FOREACH_ARRAY(cm, mounts, n_mounts)`
  - `append_controller_property` (function, line 89) `static int append_controller_property(sd_bus *bus, sd_bus_message *m)`
  - `can_set_coredump_receive` (function, line 107) `static int can_set_coredump_receive(sd_bus *bus)`
  - `register_machine_ex` (function, line 133) `static int register_machine_ex(
                sd_bus *bus,
                const char *machine_...`
  - `register_machine` (function, line 209) `int register_machine(
                sd_bus *bus,
                const char *machine_name,
    ...`
  - `unregister_machine` (function, line 261) `int unregister_machine(
                sd_bus *bus,
                const char *machine_name)`
  - `allocate_scope` (function, line 277) `int allocate_scope(
                sd_bus *bus,
                const char *machine_name,
      ...`
  - `terminate_scope` (function, line 409) `int terminate_scope(
                sd_bus *bus,
                const char *machine_name)`

## src/nspawn/nspawn-register.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-seccomp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_syscall_filters` (function, line 13) `static int add_syscall_filters(
                scmp_filter_ctx ctx,
                uint32_t arc...`
  - `FOREACH_ELEMENT` (function, line 136) `FOREACH_ELEMENT(i, allow_list)`
  - `STRV_FOREACH` (function, line 150) `STRV_FOREACH(p, syscall_allow_list)`
  - `setup_seccomp` (function, line 174) `int setup_seccomp(uint64_t cap_list_retain, char **syscall_allow_list, char **syscall_deny_list)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 183) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 206) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `setup_seccomp` (function, line 248) `int setup_seccomp(uint64_t cap_list_retain, char **syscall_allow_list, char **syscall_deny_list)`

## src/nspawn/nspawn-seccomp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `settings_new` (function, line 23) `Settings *settings_new(void)`
  - `settings_load` (function, line 71) `int settings_load(FILE *f, const char *path, Settings **ret)`
  - `free_oci_hooks` (function, line 103) `static void free_oci_hooks(OciHook *hooks, size_t n)`
  - `FOREACH_ARRAY` (function, line 106) `FOREACH_ARRAY(hook, hooks, n)`
  - `device_node_array_free` (function, line 115) `void device_node_array_free(DeviceNode *nodes, size_t n)`
  - `settings_free` (function, line 124) `Settings* settings_free(Settings *s)`
  - `settings_private_network` (function, line 176) `bool settings_private_network(Settings *s)`
  - `settings_network_veth` (function, line 192) `bool settings_network_veth(Settings *s)`
  - `settings_network_configured` (function, line 201) `bool settings_network_configured(Settings *s)`
  - `settings_allocate_properties` (function, line 220) `int settings_allocate_properties(Settings *s)`
  - `config_parse_expose_port` (function, line 242) `int config_parse_expose_port(
                const char *unit,
                const char *filen...`
  - `config_parse_capability` (function, line 270) `int config_parse_capability(
                const char *unit,
                const char *filena...`
  - `config_parse_pivot_root` (function, line 319) `int config_parse_pivot_root(
                const char *unit,
                const char *filena...`
  - `config_parse_bind` (function, line 345) `int config_parse_bind(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_tmpfs` (function, line 371) `int config_parse_tmpfs(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_inaccessible` (function, line 397) `int config_parse_inaccessible(
                const char *unit,
                const char *file...`
  - `config_parse_overlay` (function, line 423) `int config_parse_overlay(
                const char *unit,
                const char *filename,...`
  - `config_parse_veth_extra` (function, line 449) `int config_parse_veth_extra(
                const char *unit,
                const char *filena...`
  - `config_parse_network_iface_pair` (function, line 475) `int config_parse_network_iface_pair(
                const char *unit,
                const char...`
  - `config_parse_macvlan_iface_pair` (function, line 496) `int config_parse_macvlan_iface_pair(
                const char *unit,
                const char...`
  - `config_parse_ipvlan_iface_pair` (function, line 517) `int config_parse_ipvlan_iface_pair(
                const char *unit,
                const char ...`
  - `config_parse_network_zone` (function, line 538) `int config_parse_network_zone(
                const char *unit,
                const char *file...`
  - `config_parse_boot` (function, line 566) `int config_parse_boot(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_pid2` (function, line 611) `int config_parse_pid2(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_private_users` (function, line 656) `int config_parse_private_users(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_filter` (function, line 736) `int config_parse_syscall_filter(
                const char *unit,
                const char *fi...`
  - `config_parse_oom_score_adjust` (function, line 783) `int config_parse_oom_score_adjust(
                const char *unit,
                const char *...`
  - `parse_link_journal` (function, line 843) `int parse_link_journal(const char *s, LinkJournal *ret_mode, bool *ret_try)`
  - `config_parse_link_journal` (function, line 879) `int config_parse_link_journal(
                const char *unit,
                const char *file...`
  - `config_parse_userns_chown` (function, line 939) `int config_parse_userns_chown(
                const char *unit,
                const char *file...`
  - `config_parse_bind_user` (function, line 968) `int config_parse_bind_user(
                const char *unit,
                const char *filenam...`
  - `config_parse_bind_user_shell` (function, line 1015) `int config_parse_bind_user_shell(
                const char *unit,
                const char *f...`

## src/nspawn/nspawn-settings.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DeviceNode` (struct, line 144)
  - `OciHook` (struct, line 153)
  - `Settings` (struct, line 160)
  - `SETTING_RLIMIT_FIRST` (macro, line 137)
  - `SETTING_RLIMIT_LAST` (macro, line 138)

## src/nspawn/nspawn-setuid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `spawn_getent` (function, line 19) `static int spawn_getent(const char *database, const char *key, PidRef *ret)`
  - `change_uid_gid_raw` (function, line 51) `int change_uid_gid_raw(
                uid_t uid,
                gid_t gid,
                con...`
  - `change_uid_gid` (function, line 78) `int change_uid_gid(const char *user, bool chown_stdio, char **ret_home)`

## src/nspawn/nspawn-setuid.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn-stub-pid1.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reset_environ` (function, line 18) `static int reset_environ(const char *new_environment, size_t length)`
  - `stub_pid1` (function, line 33) `int stub_pid1(sd_id128_t uuid)`

## src/nspawn/nspawn-stub-pid1.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/nspawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ExposeArgs` (struct, line 2574)
  - `parse_private_users` (function, line 299) `static int parse_private_users(
                const char *s,
                UserNamespaceMode ...`
  - `help` (function, line 364) `static int help(void)`
  - `custom_mount_check_all` (function, line 534) `static int custom_mount_check_all(void)`
  - `FOREACH_ARRAY` (function, line 536) `FOREACH_ARRAY(m, arg_custom_mounts, arg_n_custom_mounts)
                if (path_equal(m->destin...`
  - `parse_capability_spec` (function, line 549) `static int parse_capability_spec(const char *spec, uint64_t *ret_mask)`
  - `parse_share_ns_env` (function, line 589) `static int parse_share_ns_env(const char *name, unsigned long ns_flag)`
  - `parse_mount_settings_env` (function, line 603) `static int parse_mount_settings_env(void)`
  - `parse_environment` (function, line 628) `static int parse_environment(void)`
  - `parse_argv` (function, line 686) `static int parse_argv(int argc, char *argv[])`
  - `verify_arguments` (function, line 1644) `static int verify_arguments(void)`
  - `verify_network_interfaces_initialized` (function, line 1777) `static int verify_network_interfaces_initialized(void)`
  - `in_child_chown` (function, line 1794) `static int in_child_chown(void)`
  - `userns_chown_at` (function, line 1802) `int userns_chown_at(int fd, const char *fname, uid_t uid, gid_t gid, int flags)`
  - `userns_lchown` (function, line 1831) `int userns_lchown(const char *path, uid_t uid, gid_t gid)`
  - `userns_mkdir` (function, line 1835) `int userns_mkdir(const char *root, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `timezone_from_path` (function, line 1855) `static const char *timezone_from_path(const char *path)`
  - `etc_writable` (function, line 1862) `static bool etc_writable(void)`
  - `setup_timezone` (function, line 1866) `static int setup_timezone(const char *dest)`
  - `have_resolv_conf` (function, line 1996) `static int have_resolv_conf(const char *path)`
  - `resolved_listening` (function, line 2009) `static int resolved_listening(void)`
  - `setup_resolv_conf` (function, line 2034) `static int setup_resolv_conf(const char *dest)`
  - `setup_boot_id` (function, line 2125) `static int setup_boot_id(void)`
  - `bind_mount_devnode` (function, line 2156) `static int bind_mount_devnode(const char *from, const char *to)`
  - `copy_devnode_one` (function, line 2175) `static int copy_devnode_one(const char *dest, const char *node, bool check)`
  - `copy_devnodes` (function, line 2278) `static int copy_devnodes(const char *dest)`
  - `FOREACH_STRING` (function, line 2285) `FOREACH_STRING(node, "null", "zero", "full", "random", "urandom", "tty")`
  - `FOREACH_STRING` (function, line 2292) `FOREACH_STRING(node, "fuse", "net/tun")`
  - `make_extra_nodes` (function, line 2300) `static int make_extra_nodes(const char *dest)`
  - `FOREACH_ARRAY` (function, line 2305) `FOREACH_ARRAY(node, arg_extra_nodes, arg_n_extra_nodes)`
  - `setup_pts` (function, line 2324) `static int setup_pts(const char *dest, uid_t chown_uid)`
  - `setup_stdio_as_dev_console` (function, line 2384) `static int setup_stdio_as_dev_console(void)`
  - `setup_dev_console` (function, line 2409) `static int setup_dev_console(const char *console)`
  - `setup_keyring` (function, line 2424) `static int setup_keyring(void)`
  - `make_run_host` (function, line 2446) `int make_run_host(const char *root)`
  - `setup_credentials` (function, line 2458) `static int setup_credentials(const char *root)`
  - `FOREACH_ARRAY` (function, line 2494) `FOREACH_ARRAY(cred, arg_credentials.credentials, arg_credentials.n_credentials)`
  - `setup_kmsg` (function, line 2533) `static int setup_kmsg(int fd_inner_socket)`
  - `on_address_change` (function, line 2579) `static int on_address_change(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `setup_hostname` (function, line 2590) `static int setup_hostname(void)`
  - `setup_journal` (function, line 2603) `static int setup_journal(const char *directory, uid_t uid_shift, uid_t uid_range)`
  - `FOREACH_STRING` (function, line 2630) `FOREACH_STRING(dirname, "/var", "/var/log", "/var/log/journal")`
  - `mount_custom` (function, line 2730) `return mount_custom(
                        directory,
                        &(CustomMount)`
  - `drop_capabilities` (function, line 2746) `static int drop_capabilities(uid_t uid)`
  - `reset_audit_loginuid` (function, line 2794) `static int reset_audit_loginuid(void)`
  - `mount_tunnel_dig` (function, line 2823) `static int mount_tunnel_dig(const char *root)`
  - `mount_tunnel_open` (function, line 2862) `static int mount_tunnel_open(void)`
  - `setup_machine_id` (function, line 2877) `static int setup_machine_id(const char *directory)`
  - `setup_varlink_socket` (function, line 2901) `static int setup_varlink_socket(const char *directory, const char *name)`
  - `recursive_chown` (function, line 2938) `static int recursive_chown(const char *directory, uid_t shift, uid_t range)`
  - `on_orderly_shutdown` (function, line 3024) `static int on_orderly_shutdown(sd_event_source *s, const struct signalfd_siginfo *si, void *userd...`
  - `on_sigchld` (function, line 3044) `static int on_sigchld(sd_event_source *s, const struct signalfd_siginfo *ssi, void *userdata)`
  - `on_request_stop` (function, line 3071) `static int on_request_stop(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `pick_paths` (function, line 3087) `static int pick_paths(void)`
  - `determine_names` (function, line 3167) `static int determine_names(void)`
  - `chase_and_update` (function, line 3279) `static int chase_and_update(char **p, ChaseFlags flags)`
  - `determine_uid_shift` (function, line 3295) `static int determine_uid_shift(const char *directory)`
  - `effective_clone_ns_flags` (function, line 3344) `static unsigned long effective_clone_ns_flags(void)`
  - `patch_sysctl` (function, line 3357) `static int patch_sysctl(void)`
  - `STRV_FOREACH_PAIR` (function, line 3383) `STRV_FOREACH_PAIR(k, v, arg_sysctl)`
  - `FOREACH_ELEMENT` (function, line 3386) `FOREACH_ELEMENT(i, safe_sysctl)`
  - `inner_child` (function, line 3410) `static int inner_child(
                Barrier *barrier,
                int fd_inner_socket,
  ...`
  - `FOREACH_STRING` (function, line 3771) `FOREACH_STRING(init,
                               "/usr/lib/systemd/systemd",
                 ...`
  - `setup_notify_child` (function, line 3811) `static int setup_notify_child(const void *directory)`
  - `WITH_UMASK` (function, line 3836) `WITH_UMASK(0577)`
  - `setup_unix_export_dir_outside` (function, line 3861) `static int setup_unix_export_dir_outside(char **ret)`
  - `setup_unix_export_host_inside` (function, line 3918) `static int setup_unix_export_host_inside(const char *directory, const char *unix_export_path)`
  - `determine_dissect_image_flags` (function, line 3966) `static DissectImageFlags determine_dissect_image_flags(void)`
  - `outer_child` (function, line 3983) `static int outer_child(
                Barrier *barrier,
                const char *directory,
...`
  - `uid_shift_pick` (function, line 4579) `static int uid_shift_pick(uid_t *shift, LockFile *ret_lock_file)`
  - `setup_uid_map` (function, line 4648) `static int setup_uid_map(
                const PidRef *pid,
                const uid_t bind_use...`
  - `nspawn_dispatch_notify_fd` (function, line 4676) `static int nspawn_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *use...`
  - `setup_notify_parent` (function, line 4722) `static int setup_notify_parent(sd_event *event, int fd, PidRef *inner_child_pid, sd_event_source ...`
  - `ptyfwd_hotkey` (function, line 4737) `static int ptyfwd_hotkey(PTYForward *f, char c, void *userdata)`
  - `merge_settings` (function, line 4769) `static int merge_settings(Settings *settings, const char *path)`
  - `load_settings` (function, line 5120) `static int load_settings(void)`
  - `load_oci_bundle` (function, line 5221) `static int load_oci_bundle(void)`
  - `run_container` (function, line 5239) `static int run_container(
                const char *directory,
                int mount_fd,
  ...`
  - `initialize_rlimits` (function, line 5947) `static int initialize_rlimits(void)`
  - `cant_be_in_netns` (function, line 6020) `static int cant_be_in_netns(void)`
  - `initialize_defaults` (function, line 6060) `static void initialize_defaults(void)`
  - `cleanup_propagation_and_export_directories` (function, line 6070) `static void cleanup_propagation_and_export_directories(void)`
  - `do_cleanup` (function, line 6084) `static int do_cleanup(void)`
  - `run` (function, line 6098) `static int run(int argc, char *argv[])`
  - `copied` (function, line 6260) `* either copied (i.e. --ephemeral) or replaced (i.e. --volatile=yes|state). */
                if...`
  - `NSPAWN_NOTIFY_SOCKET_PATH` (macro, line 130)
  - `NSPAWN_MOUNT_TUNNEL` (macro, line 131)
  - `EXIT_FORCE_RESTART` (macro, line 132)

## src/nspawn/nspawn.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/nspawn/test-nspawn-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char **argv)`
