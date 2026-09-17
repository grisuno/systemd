# Subsystem: nspawn

## src/nspawn/fuzz-nspawn-oci.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/nspawn/nspawn-oci.h`

## src/nspawn/fuzz-nspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/nspawn/nspawn-settings.h`

## src/nspawn/nspawn-bind-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_and_symlink` (function, line 24) `static int write_and_symlink(
                const char *root,
                sd_json_variant *...`
  - `write_membership` (function, line 74) `static int write_membership(const char *root, const char *user, const char *group)`
  - `bind_user_setup` (function, line 108) `int bind_user_setup(const MachineBindUserContext *c, const char *root)`
  - `FOREACH_ARRAY` (function, line 135) `FOREACH_ARRAY(d, c->data, c->n_data)`
  - `STRV_FOREACH` (function, line 171) `STRV_FOREACH(u, stripped_group->members)`
  - `STRV_FOREACH` (function, line 209) `STRV_FOREACH(g, stripped_user->member_of)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/nspawn/nspawn-bind-user.h`, `src/nspawn/nspawn.h`, `src/shared/group-record.h`, `src/shared/machine-bind-user.h`, `src/shared/user-record.h`, `src/systemd/sd-json.h`

## src/nspawn/nspawn-bind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bind_user_setup` (function, line 6) `int bind_user_setup(const MachineBindUserContext *c, const char *root);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-cgroup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chown_cgroup_path` (function, line 22) `static int chown_cgroup_path(const char *path, uid_t uid_shift)`
  - `create_subcgroup` (function, line 48) `int create_subcgroup(
                const PidRef *pid,
                bool keep_unit,
        ...`
  - `mount_cgroups` (function, line 144) `int mount_cgroups(const char *dest, bool accept_existing)`
  - `bind_mount_cgroup_hierarchy` (function, line 172) `int bind_mount_cgroup_hierarchy(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/sys/mount.h`, `src/nspawn/nspawn-cgroup.h`, `src/shared/cgroup-setup.h`, `src/shared/mount-setup.h`, `src/shared/mount-util.h`, `src/shared/nsresource.h`

## src/nspawn/nspawn-cgroup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `create_subcgroup` (function, line 7) `int create_subcgroup( const PidRef *pid, bool keep_unit, uid_t uid_shift, int userns_fd, UserNamespaceMode userns_mode);`
  - `mount_cgroups` (function, line 14) `int mount_cgroups(const char *dest, bool accept_existing);`
  - `bind_mount_cgroup_hierarchy` (function, line 15) `int bind_mount_cgroup_hierarchy(void);`
- Depends on: `src/nspawn/nspawn-settings.h`, `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-expose-ports.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `expose_port_parse` (function, line 17) `int expose_port_parse(ExposePort **l, const char *s)`
  - `expose_port_free_all` (function, line 75) `void expose_port_free_all(ExposePort *p)`
  - `expose_port_flush` (function, line 79) `int expose_port_flush(sd_netlink *nfnl, ExposePort* l, int af, union in_addr_union *exposed)`
  - `LIST_FOREACH` (function, line 93) `LIST_FOREACH(ports, p, l)`
  - `expose_port_execute` (function, line 111) `int expose_port_execute(sd_netlink *rtnl, sd_netlink *nfnl, ExposePort *l, int af, union in_addr_...`
  - `LIST_FOREACH` (function, line 145) `LIST_FOREACH(ports, p, l)`
  - `expose_port_send_rtnl` (function, line 163) `int expose_port_send_rtnl(int send_fd)`
  - `expose_port_watch_rtnl` (function, line 182) `int expose_port_watch_rtnl(
                sd_event *event,
                int recv_fd,
       ...`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/nspawn/nspawn-expose-ports.h`, `src/shared/firewall-util.h`, `src/shared/local-addresses.h`, `src/systemd/sd-netlink.h`

## src/nspawn/nspawn-expose-ports.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExposePort` (struct, line 7)
  - `protocol` (type_alias, line 6) `typedef struct ExposePort { int protocol;`
  - `expose_port_free_all` (function, line 14) `void expose_port_free_all(ExposePort *p);`
  - `expose_port_parse` (function, line 15) `int expose_port_parse(ExposePort **l, const char *s);`
  - `expose_port_watch_rtnl` (function, line 17) `int expose_port_watch_rtnl(sd_event *event, int recv_fd, sd_netlink_message_handler_t handler, void *userdata, sd_netlink **ret);`
  - `expose_port_send_rtnl` (function, line 18) `int expose_port_send_rtnl(int send_fd);`
  - `expose_port_execute` (function, line 20) `int expose_port_execute(sd_netlink *rtnl, sd_netlink *nfnl, ExposePort *l, int af, union in_addr_union *exposed);`
  - `expose_port_flush` (function, line 21) `int expose_port_flush(sd_netlink *nfnl, ExposePort* l, int af, union in_addr_union *exposed);`
- Depends on: `src/basic/list.h`, `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountPoint` (struct, line 548)
  - `custom_mount_add` (function, line 31) `CustomMount* custom_mount_add(CustomMount **l, size_t *n, CustomMountType t)`
  - `custom_mount_free_all` (function, line 53) `void custom_mount_free_all(CustomMount *l, size_t n)`
  - `FOREACH_ARRAY` (function, line 54) `FOREACH_ARRAY(m, l, n)`
  - `custom_mount_compare` (function, line 76) `static int custom_mount_compare(const CustomMount *a, const CustomMount *b)`
  - `source_path_parse` (function, line 86) `static int source_path_parse(const char *p, char **ret)`
  - `source_path_parse_nullable` (function, line 108) `static int source_path_parse_nullable(const char *p, char **ret)`
  - `resolve_source_path` (function, line 120) `static char *resolve_source_path(const char *dest, const char *source)`
  - `allocate_temporary_source` (function, line 130) `static int allocate_temporary_source(CustomMount *m)`
  - `custom_mount_prepare_all` (function, line 151) `int custom_mount_prepare_all(const char *dest, CustomMount *l, size_t n)`
  - `FOREACH_ARRAY` (function, line 163) `FOREACH_ARRAY(m, l, n)`
  - `STRV_FOREACH` (function, line 189) `STRV_FOREACH(j, m->lower)`
  - `bind_mount_parse` (function, line 234) `int bind_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only)`
  - `tmpfs_mount_parse` (function, line 277) `int tmpfs_mount_parse(CustomMount **l, size_t *n, const char *s)`
  - `overlay_mount_parse` (function, line 312) `int overlay_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only)`
  - `STRV_FOREACH` (function, line 355) `STRV_FOREACH(i, lower)`
  - `inaccessible_mount_parse` (function, line 387) `int inaccessible_mount_parse(CustomMount **l, size_t *n, const char *s)`
  - `tmpfs_patch_options` (function, line 410) `int tmpfs_patch_options(
                const char *options,
                uid_t uid_shift,
  ...`
  - `mount_sysfs` (function, line 440) `int mount_sysfs(const char *dest, MountSettingsMask mount_settings)`
  - `FOREACH_STRING` (function, line 485) `FOREACH_STRING(x, "block", "bus", "class", "dev", "devices", "kernel")`
  - `FOREACH_STRING` (function, line 516) `FOREACH_STRING(p, "/fs/cgroup", "/fs/bpf")`
  - `mount_all` (function, line 531) `int mount_all(const char *dest,
              MountSettingsMask mount_settings,
              uid...`
  - `FOREACH_ELEMENT` (function, line 638) `FOREACH_ELEMENT(m, mount_table)`
  - `parse_mount_bind_options` (function, line 759) `static int parse_mount_bind_options(const char *options, unsigned long *open_tree_flags, char **m...`
  - `mount_bind` (function, line 801) `static int mount_bind(const char *dest, CustomMount *m, uid_t uid_shift, uid_t uid_range)`
  - `mount_tmpfs` (function, line 919) `static int mount_tmpfs(const char *dest, CustomMount *m, uid_t uid_shift, const char *selinux_api...`
  - `joined_and_escaped_lower_dirs` (function, line 944) `static char *joined_and_escaped_lower_dirs(char **lower)`
  - `mount_overlay` (function, line 959) `static int mount_overlay(const char *dest, CustomMount *m)`
  - `mount_inaccessible` (function, line 1001) `static int mount_inaccessible(const char *dest, CustomMount *m)`
  - `mount_arbitrary` (function, line 1032) `static int mount_arbitrary(const char *dest, CustomMount *m)`
  - `mount_custom` (function, line 1051) `int mount_custom(
                const char *dest,
                CustomMount *mounts, size_t n...`
  - `FOREACH_ARRAY` (function, line 1062) `FOREACH_ARRAY(m, mounts, n)`
  - `has_custom_root_mount` (function, line 1105) `bool has_custom_root_mount(const CustomMount *mounts, size_t n)`
  - `setup_volatile_state` (function, line 1113) `static int setup_volatile_state(const char *directory)`
  - `setup_volatile_state_after_remount_idmap` (function, line 1128) `static int setup_volatile_state_after_remount_idmap(const char *directory, uid_t uid_shift, const...`
  - `setup_volatile_yes` (function, line 1154) `static int setup_volatile_yes(const char *directory, uid_t uid_shift, const char *selinux_apifs_c...`
  - `setup_volatile_overlay` (function, line 1249) `static int setup_volatile_overlay(const char *directory, uid_t uid_shift, const char *selinux_api...`
  - `setup_volatile_mode` (function, line 1310) `int setup_volatile_mode(
                const char *directory,
                VolatileMode mode...`
  - `setup_volatile_mode_after_remount_idmap` (function, line 1332) `int setup_volatile_mode_after_remount_idmap(
                const char *directory,
             ...`
  - `pivot_root_parse` (function, line 1349) `int pivot_root_parse(char **pivot_root_new, char **pivot_root_old, const char *s)`
  - `setup_pivot_root` (function, line 1384) `int setup_pivot_root(const char *directory, const char *pivot_root_new, const char *pivot_root_old)`
  - `pin_fully_visible_api_fs` (function, line 1460) `int pin_fully_visible_api_fs(void)`
  - `do_wipe_fully_visible_api_fs` (function, line 1479) `static int do_wipe_fully_visible_api_fs(void)`
  - `wipe_fully_visible_api_fs` (function, line 1495) `int wipe_fully_visible_api_fs(int mntns_fd)`
  - `PROC_DEFAULT_MOUNT_FLAGS` (macro, line 528) `#define PROC_DEFAULT_MOUNT_FLAGS`
  - `SYS_DEFAULT_MOUNT_FLAGS` (macro, line 529) `#define SYS_DEFAULT_MOUNT_FLAGS`
  - `PROC_INACCESSIBLE_REG` (macro, line 536) `#define PROC_INACCESSIBLE_REG(path)`
  - `PROC_READ_ONLY` (macro, line 542) `#define PROC_READ_ONLY(path)`
  - `NSPAWN_PRIVATE_FULLY_VISIBLE_PROCFS` (macro, line 1457) `#define NSPAWN_PRIVATE_FULLY_VISIBLE_PROCFS`
  - `NSPAWN_PRIVATE_FULLY_VISIBLE_SYSFS` (macro, line 1458) `#define NSPAWN_PRIVATE_FULLY_VISIBLE_SYSFS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/nspawn/nspawn-mount.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/rm-rf.h`

## src/nspawn/nspawn-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CustomMount` (struct, line 36)
  - `MountSettingsMask` (enum, line 7)
  - `CustomMountType` (enum, line 26)
  - `type` (type_alias, line 35) `typedef struct CustomMount { CustomMountType type;`
  - `custom_mount_add` (function, line 51) `CustomMount* custom_mount_add(CustomMount **l, size_t *n, CustomMountType t);`
  - `custom_mount_free_all` (function, line 52) `void custom_mount_free_all(CustomMount *l, size_t n);`
  - `custom_mount_prepare_all` (function, line 53) `int custom_mount_prepare_all(const char *dest, CustomMount *l, size_t n);`
  - `bind_mount_parse` (function, line 55) `int bind_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only);`
  - `tmpfs_mount_parse` (function, line 56) `int tmpfs_mount_parse(CustomMount **l, size_t *n, const char *s);`
  - `overlay_mount_parse` (function, line 57) `int overlay_mount_parse(CustomMount **l, size_t *n, const char *s, bool read_only);`
  - `inaccessible_mount_parse` (function, line 58) `int inaccessible_mount_parse(CustomMount **l, size_t *n, const char *s);`
  - `mount_all` (function, line 60) `int mount_all(const char *dest, MountSettingsMask mount_settings, uid_t uid_shift, const char *selinux_apifs_context);`
  - `mount_sysfs` (function, line 61) `int mount_sysfs(const char *dest, MountSettingsMask mount_settings);`
  - `mount_custom` (function, line 63) `int mount_custom(const char *dest, CustomMount *mounts, size_t n, uid_t uid_shift, uid_t uid_range, const char *selinux_apifs_context, MountSettingsMask mount_settings);`
  - `has_custom_root_mount` (function, line 64) `bool has_custom_root_mount(const CustomMount *mounts, size_t n);`
  - `setup_volatile_mode` (function, line 66) `int setup_volatile_mode(const char *directory, VolatileMode mode, uid_t uid_shift, const char *selinux_apifs_context);`
  - `setup_volatile_mode_after_remount_idmap` (function, line 67) `int setup_volatile_mode_after_remount_idmap( const char *directory, VolatileMode mode, uid_t uid_shift, const char *selinux_apifs_context);`
  - `pivot_root_parse` (function, line 73) `int pivot_root_parse(char **pivot_root_new, char **pivot_root_old, const char *s);`
  - `setup_pivot_root` (function, line 74) `int setup_pivot_root(const char *directory, const char *pivot_root_new, const char *pivot_root_old);`
  - `tmpfs_patch_options` (function, line 76) `int tmpfs_patch_options(const char *options,uid_t uid_shift, const char *selinux_apifs_context, char **ret);`
  - `pin_fully_visible_api_fs` (function, line 78) `int pin_fully_visible_api_fs(void);`
  - `wipe_fully_visible_api_fs` (function, line 79) `int wipe_fully_visible_api_fs(int mntns_fd);`
- Depends on: `src/shared/shared-forward.h`, `src/shared/volatile-util.h`
- Imported by: `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `remove_one_link` (function, line 42) `static int remove_one_link(sd_netlink *rtnl, const char *name)`
  - `set_alternative_ifname` (function, line 66) `static int set_alternative_ifname(sd_netlink *rtnl, const char *ifname, const char *altifname)`
  - `add_veth` (function, line 89) `static int add_veth(
                sd_netlink *rtnl,
                const PidRef *pid,
       ...`
  - `setup_veth` (function, line 165) `int setup_veth(const char *machine_name,
               const PidRef *pid,
               char if...`
  - `setup_veth_extra` (function, line 216) `int setup_veth_extra(
                const char *machine_name,
                const PidRef *pid...`
  - `STRV_FOREACH_PAIR` (function, line 235) `STRV_FOREACH_PAIR(a, b, pairs)`
  - `join_bridge` (function, line 256) `static int join_bridge(sd_netlink *rtnl, const char *veth_name, const char *bridge_name)`
  - `create_bridge` (function, line 291) `static int create_bridge(sd_netlink *rtnl, const char *bridge_name)`
  - `setup_bridge` (function, line 326) `int setup_bridge(const char *veth_name, const char *bridge_name, bool create)`
  - `remove_bridge` (function, line 367) `int remove_bridge(const char *bridge_name)`
  - `test_network_interface_initialized` (function, line 399) `static int test_network_interface_initialized(const char *name)`
  - `test_network_interfaces_initialized` (function, line 427) `int test_network_interfaces_initialized(char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 429) `STRV_FOREACH_PAIR(a, b, iface_pairs)`
  - `resolve_network_interface_names` (function, line 437) `int resolve_network_interface_names(char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 446) `STRV_FOREACH_PAIR(from, to, iface_pairs)`
  - `netns_child_begin` (function, line 469) `static int netns_child_begin(int netns_fd, int *ret_original_netns_fd)`
  - `netns_fork_and_wait` (function, line 511) `static int netns_fork_and_wait(int netns_fd, int *ret_original_netns_fd)`
  - `move_wlan_interface_impl` (function, line 535) `static int move_wlan_interface_impl(sd_netlink **genl, int netns_fd, sd_device *dev)`
  - `move_wlan_interface_one` (function, line 575) `static int move_wlan_interface_one(
                        sd_netlink **rtnl,
                  ...`
  - `move_network_interface_one` (function, line 641) `static int move_network_interface_one(sd_netlink **rtnl, int netns_fd, sd_device *dev, const char...`
  - `move_network_interfaces` (function, line 681) `int move_network_interfaces(int netns_fd, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 691) `STRV_FOREACH_PAIR(from, to, iface_pairs)`
  - `move_back_network_interfaces` (function, line 712) `int move_back_network_interfaces(int child_netns_fd, char **interface_pairs)`
  - `setup_macvlan` (function, line 736) `int setup_macvlan(const char *machine_name, const PidRef *pid, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 750) `STRV_FOREACH_PAIR(i, b, iface_pairs)`
  - `remove_macvlan_impl` (function, line 821) `static int remove_macvlan_impl(char **interface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 831) `STRV_FOREACH_PAIR(a, b, interface_pairs)`
  - `remove_macvlan` (function, line 848) `int remove_macvlan(int child_netns_fd, char **interface_pairs)`
  - `setup_ipvlan` (function, line 871) `int setup_ipvlan(const char *machine_name, const PidRef *pid, char **iface_pairs)`
  - `STRV_FOREACH_PAIR` (function, line 884) `STRV_FOREACH_PAIR(i, b, iface_pairs)`
  - `veth_extra_parse` (function, line 946) `int veth_extra_parse(char ***l, const char *p)`
  - `remove_veth_links` (function, line 976) `int remove_veth_links(const char *primary, char **pairs)`
  - `network_iface_pair_parse` (function, line 998) `static int network_iface_pair_parse(const char* iftype, char ***l, const char *p, const char* ifp...`
  - `interface_pair_parse` (function, line 1046) `int interface_pair_parse(char ***l, const char *p)`
  - `macvlan_pair_parse` (function, line 1050) `int macvlan_pair_parse(char ***l, const char *p)`
  - `ipvlan_pair_parse` (function, line 1054) `int ipvlan_pair_parse(char ***l, const char *p)`
  - `HOST_HASH_KEY` (macro, line 36) `#define HOST_HASH_KEY`
  - `CONTAINER_HASH_KEY` (macro, line 37) `#define CONTAINER_HASH_KEY`
  - `VETH_EXTRA_HOST_HASH_KEY` (macro, line 38) `#define VETH_EXTRA_HOST_HASH_KEY`
  - `VETH_EXTRA_CONTAINER_HASH_KEY` (macro, line 39) `#define VETH_EXTRA_CONTAINER_HASH_KEY`
  - `MACVLAN_HASH_KEY` (macro, line 40) `#define MACVLAN_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/lock-util.h`, `src/basic/mkdir.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/override/net/if.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/nl80211.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/nspawn/nspawn-network.h`, `src/shared/mount-util.h`, `src/shared/netif-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-device.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-netlink.h`

## src/nspawn/nspawn-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `test_network_interfaces_initialized` (function, line 8) `int test_network_interfaces_initialized(char **iface_pairs);`
  - `resolve_network_interface_names` (function, line 9) `int resolve_network_interface_names(char **iface_pairs);`
  - `setup_veth` (function, line 11) `int setup_veth(const char *machine_name, const PidRef *pid, char iface_name[IFNAMSIZ], bool bridge, const struct ether_addr *provided_mac);`
  - `setup_veth_extra` (function, line 12) `int setup_veth_extra(const char *machine_name, const PidRef *pid, char **pairs);`
  - `setup_bridge` (function, line 14) `int setup_bridge(const char *veth_name, const char *bridge_name, bool create);`
  - `remove_bridge` (function, line 15) `int remove_bridge(const char *bridge_name);`
  - `setup_macvlan` (function, line 17) `int setup_macvlan(const char *machine_name, const PidRef *pid, char **iface_pairs);`
  - `remove_macvlan` (function, line 18) `int remove_macvlan(int child_netns_fd, char **interface_pairs);`
  - `setup_ipvlan` (function, line 19) `int setup_ipvlan(const char *machine_name, const PidRef *pid, char **iface_pairs);`
  - `move_network_interfaces` (function, line 21) `int move_network_interfaces(int netns_fd, char **iface_pairs);`
  - `move_back_network_interfaces` (function, line 22) `int move_back_network_interfaces(int child_netns_fd, char **interface_pairs);`
  - `veth_extra_parse` (function, line 24) `int veth_extra_parse(char ***l, const char *p);`
  - `remove_veth_links` (function, line 26) `int remove_veth_links(const char *primary, char **pairs);`
  - `interface_pair_parse` (function, line 28) `int interface_pair_parse(char ***l, const char *p);`
  - `macvlan_pair_parse` (function, line 29) `int macvlan_pair_parse(char ***l, const char *p);`
  - `ipvlan_pair_parse` (function, line 30) `int ipvlan_pair_parse(char ***l, const char *p);`
- Depends on: `src/include/uapi/linux/if.h`, `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`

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
  - `oci_unexpected` (function, line 90) `static int oci_unexpected(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `oci_dispatch` (function, line 95) `static int oci_dispatch(sd_json_variant *v, const sd_json_dispatch_field table[], sd_json_dispatc...`
  - `oci_unsupported` (function, line 99) `static int oci_unsupported(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_terminal` (function, line 104) `static int oci_terminal(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, voi...`
  - `oci_console_dimension` (function, line 113) `static int oci_console_dimension(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `oci_console_size` (function, line 129) `static int oci_console_size(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_args` (function, line 141) `static int oci_args(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_rlimit_type` (function, line 161) `static int oci_rlimit_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_rlimit_value` (function, line 181) `static int oci_rlimit_value(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_rlimits` (function, line 203) `static int oci_rlimits(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 208) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_capability_array` (function, line 251) `static int oci_capability_array(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 256) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_capabilities` (function, line 282) `static int oci_capabilities(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_oom_score_adj` (function, line 308) `static int oci_oom_score_adj(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_supplementary_gids` (function, line 323) `static int oci_supplementary_gids(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 328) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_user` (function, line 348) `static int oci_user(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_process` (function, line 360) `static int oci_process(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `oci_root` (function, line 381) `static int oci_root(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *u...`
  - `oci_hostname` (function, line 408) `static int oci_hostname(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, voi...`
  - `oci_exclude_mount` (function, line 421) `static bool oci_exclude_mount(const char *path)`
  - `oci_mount_data_done` (function, line 466) `static void oci_mount_data_done(oci_mount_data *data)`
  - `oci_mounts` (function, line 475) `static int oci_mounts(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 480) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_namespace_type` (function, line 538) `static int oci_namespace_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `namespace_data_done` (function, line 572) `static void namespace_data_done(struct namespace_data *data)`
  - `oci_namespaces` (function, line 578) `static int oci_namespaces(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 584) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_uid_gid_range` (function, line 629) `static int oci_uid_gid_range(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_uid_gid_mappings` (function, line 653) `static int oci_uid_gid_mappings(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_device_type` (function, line 712) `static int oci_device_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_device_major` (function, line 731) `static int oci_device_major(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_device_minor` (function, line 744) `static int oci_device_minor(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_device_file_mode` (function, line 757) `static int oci_device_file_mode(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_devices` (function, line 773) `static int oci_devices(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 778) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroups_path` (function, line 853) `static int oci_cgroups_path(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_cgroup_device_type` (function, line 877) `static int oci_cgroup_device_type(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `oci_cgroup_device_access` (function, line 904) `static int oci_cgroup_device_access(const char *name, sd_json_variant *v, sd_json_dispatch_flags_...`
  - `oci_cgroup_devices` (function, line 926) `static int oci_cgroup_devices(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 934) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `FOREACH_ARRAY` (function, line 1020) `FOREACH_ARRAY(d, list, n_list)`
  - `oci_cgroup_memory_limit` (function, line 1082) `static int oci_cgroup_memory_limit(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t...`
  - `oci_cgroup_memory` (function, line 1104) `static int oci_cgroup_memory(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `oci_cgroup_cpu_shares` (function, line 1180) `static int oci_cgroup_cpu_shares(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t f...`
  - `oci_cgroup_cpu_quota` (function, line 1193) `static int oci_cgroup_cpu_quota(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_cgroup_cpu_cpus` (function, line 1204) `static int oci_cgroup_cpu_cpus(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `oci_cgroup_cpu` (function, line 1219) `static int oci_cgroup_cpu(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `cgroup_weight_blkio_to_io` (function, line 1279) `static uint64_t cgroup_weight_blkio_to_io(uint64_t blkio_weight)`
  - `oci_cgroup_block_io_weight` (function, line 1286) `static int oci_cgroup_block_io_weight(const char *name, sd_json_variant *v, sd_json_dispatch_flag...`
  - `oci_cgroup_block_io_weight_device` (function, line 1307) `static int oci_cgroup_block_io_weight_device(const char *name, sd_json_variant *v, sd_json_dispat...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1312) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroup_block_io_throttle` (function, line 1361) `static int oci_cgroup_block_io_throttle(const char *name, sd_json_variant *v, sd_json_dispatch_fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1372) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_cgroup_block_io` (function, line 1415) `static int oci_cgroup_block_io(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `oci_cgroup_pids` (function, line 1431) `static int oci_cgroup_pids(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `oci_resources` (function, line 1472) `static int oci_resources(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, vo...`
  - `sysctl_key_valid` (function, line 1489) `static bool sysctl_key_valid(const char *s)`
  - `oci_sysctl` (function, line 1520) `static int oci_sysctl(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void ...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1526) `JSON_VARIANT_OBJECT_FOREACH(k, w, v)`
  - `oci_seccomp_action_from_string` (function, line 1548) `static int oci_seccomp_action_from_string(const char *name, uint32_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1566) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(name, i->name))`
  - `oci_seccomp_arch_from_string` (function, line 1575) `static int oci_seccomp_arch_from_string(const char *name, uint32_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1608) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(i->name, name))`
  - `oci_seccomp_compare_from_string` (function, line 1617) `static int oci_seccomp_compare_from_string(const char *name, enum scmp_compare *ret)`
  - `FOREACH_ELEMENT` (function, line 1632) `FOREACH_ELEMENT(i, table)
                if (streq_ptr(i->name, name))`
  - `oci_seccomp_archs` (function, line 1641) `static int oci_seccomp_archs(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1646) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `syscall_rule_done` (function, line 1674) `static void syscall_rule_done(struct syscall_rule *rule)`
  - `oci_seccomp_action` (function, line 1681) `static int oci_seccomp_action(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `oci_seccomp_op` (function, line 1692) `static int oci_seccomp_op(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, v...`
  - `oci_seccomp_args` (function, line 1703) `static int oci_seccomp_args(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1708) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_seccomp_syscalls` (function, line 1750) `static int oci_seccomp_syscalls(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1755) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `STRV_FOREACH` (function, line 1773) `STRV_FOREACH(i, rule.names)`
  - `oci_seccomp` (function, line 1792) `static int oci_seccomp(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void...`
  - `oci_rootfs_propagation` (function, line 1839) `static int oci_rootfs_propagation(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t ...`
  - `oci_masked_paths` (function, line 1851) `static int oci_masked_paths(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1855) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_readonly_paths` (function, line 1891) `static int oci_readonly_paths(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1895) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_linux` (function, line 1933) `static int oci_linux(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *...`
  - `oci_hook_timeout` (function, line 1955) `static int oci_hook_timeout(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `oci_hooks_array` (function, line 1968) `static int oci_hooks_array(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1973) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `oci_hooks` (function, line 2021) `static int oci_hooks(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, void *...`
  - `oci_annotations` (function, line 2033) `static int oci_annotations(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags, ...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 2037) `JSON_VARIANT_OBJECT_FOREACH(k, w, v)`
  - `oci_load` (function, line 2053) `int oci_load(FILE *f, const char *bundle, Settings **ret)`
  - `CGROUP_CPU_SHARES_INVALID` (macro, line 79) `#define CGROUP_CPU_SHARES_INVALID`
  - `CGROUP_CPU_SHARES_MIN` (macro, line 80) `#define CGROUP_CPU_SHARES_MIN`
  - `CGROUP_CPU_SHARES_MAX` (macro, line 81) `#define CGROUP_CPU_SHARES_MAX`
  - `CGROUP_CPU_SHARES_DEFAULT` (macro, line 82) `#define CGROUP_CPU_SHARES_DEFAULT`
  - `CGROUP_BLKIO_WEIGHT_INVALID` (macro, line 85) `#define CGROUP_BLKIO_WEIGHT_INVALID`
  - `CGROUP_BLKIO_WEIGHT_MIN` (macro, line 86) `#define CGROUP_BLKIO_WEIGHT_MIN`
  - `CGROUP_BLKIO_WEIGHT_MAX` (macro, line 87) `#define CGROUP_BLKIO_WEIGHT_MAX`
  - `CGROUP_BLKIO_WEIGHT_DEFAULT` (macro, line 88) `#define CGROUP_BLKIO_WEIGHT_DEFAULT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/cgroup-util.h`, `src/basic/devnum-util.h`, `src/basic/hostname-util.h`, `src/basic/path-util.h`, `src/basic/rlimit-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/nspawn/nspawn-mount.h`, `src/nspawn/nspawn-oci.h`, `src/shared/bus-util.h`, `src/shared/cpu-set-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`

## src/nspawn/nspawn-oci.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `oci_load` (function, line 7) `int oci_load(FILE *f, const char *bundle, Settings **ret);`
- Depends on: `src/nspawn/nspawn-settings.h`, `src/shared/shared-forward.h`
- Imported by: `src/nspawn/fuzz-nspawn-oci.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-register.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `append_machine_properties` (function, line 21) `static int append_machine_properties(
                sd_bus_message *m,
                CustomMo...`
  - `FOREACH_ARRAY` (function, line 50) `FOREACH_ARRAY(cm, mounts, n_mounts)`
  - `append_controller_property` (function, line 90) `static int append_controller_property(sd_bus *bus, sd_bus_message *m)`
  - `can_set_coredump_receive` (function, line 108) `static int can_set_coredump_receive(sd_bus *bus)`
  - `register_machine_ex` (function, line 134) `static int register_machine_ex(
                sd_bus *bus,
                const char *machine_...`
  - `register_machine` (function, line 210) `int register_machine(
                sd_bus *bus,
                const char *machine_name,
    ...`
  - `unregister_machine` (function, line 262) `int unregister_machine(
                sd_bus *bus,
                const char *machine_name)`
  - `allocate_scope` (function, line 278) `int allocate_scope(
                sd_bus *bus,
                const char *machine_name,
      ...`
  - `terminate_scope` (function, line 410) `int terminate_scope(
                sd_bus *bus,
                const char *machine_name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/pidref.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/nspawn/nspawn-mount.h`, `src/nspawn/nspawn-register.h`, `src/nspawn/nspawn-settings.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/systemd/sd-bus.h`

## src/nspawn/nspawn-register.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AllocateScopeFlags` (enum, line 17)
  - `register_machine` (function, line 7) `int register_machine( sd_bus *bus, const char *machine_name, const PidRef *pid, const char *directory, sd_id128_t uuid, int local_ifindex, const char *service);`
  - `unregister_machine` (function, line 15) `int unregister_machine(sd_bus *bus, const char *machine_name);`
  - `allocate_scope` (function, line 21) `int allocate_scope( sd_bus *bus, const char *machine_name, const PidRef *pid, const char *slice, CustomMount *mounts, unsigned n_mounts, int kill_signal, char **properties, sd_bus_message *properties_`
  - `terminate_scope` (function, line 32) `int terminate_scope(sd_bus *bus, const char *machine_name);`
- Depends on: `src/nspawn/nspawn-settings.h`, `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-seccomp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_syscall_filters` (function, line 14) `static int add_syscall_filters(
                scmp_filter_ctx ctx,
                uint32_t arc...`
  - `FOREACH_ELEMENT` (function, line 137) `FOREACH_ELEMENT(i, allow_list)`
  - `STRV_FOREACH` (function, line 151) `STRV_FOREACH(p, syscall_allow_list)`
  - `setup_seccomp` (function, line 175) `int setup_seccomp(uint64_t cap_list_retain, char **syscall_allow_list, char **syscall_deny_list)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 184) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 207) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `setup_seccomp` (function, line 249) `int setup_seccomp(uint64_t cap_list_retain, char **syscall_allow_list, char **syscall_deny_list)`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/capability.h`, `src/include/uapi/linux/netlink.h`, `src/nspawn/nspawn-seccomp.h`, `src/shared/seccomp-util.h`

## src/nspawn/nspawn-seccomp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `setup_seccomp` (function, line 6) `int setup_seccomp(uint64_t cap_list_retain, char **syscall_allow_list, char **syscall_deny_list);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-seccomp.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `settings_new` (function, line 24) `Settings *settings_new(void)`
  - `settings_load` (function, line 72) `int settings_load(FILE *f, const char *path, Settings **ret)`
  - `free_oci_hooks` (function, line 104) `static void free_oci_hooks(OciHook *hooks, size_t n)`
  - `FOREACH_ARRAY` (function, line 107) `FOREACH_ARRAY(hook, hooks, n)`
  - `device_node_array_free` (function, line 116) `void device_node_array_free(DeviceNode *nodes, size_t n)`
  - `settings_free` (function, line 125) `Settings* settings_free(Settings *s)`
  - `settings_private_network` (function, line 177) `bool settings_private_network(Settings *s)`
  - `settings_network_veth` (function, line 193) `bool settings_network_veth(Settings *s)`
  - `settings_network_configured` (function, line 202) `bool settings_network_configured(Settings *s)`
  - `settings_allocate_properties` (function, line 221) `int settings_allocate_properties(Settings *s)`
  - `config_parse_expose_port` (function, line 243) `int config_parse_expose_port(
                const char *unit,
                const char *filen...`
  - `config_parse_capability` (function, line 271) `int config_parse_capability(
                const char *unit,
                const char *filena...`
  - `config_parse_pivot_root` (function, line 320) `int config_parse_pivot_root(
                const char *unit,
                const char *filena...`
  - `config_parse_bind` (function, line 346) `int config_parse_bind(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_tmpfs` (function, line 372) `int config_parse_tmpfs(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_inaccessible` (function, line 398) `int config_parse_inaccessible(
                const char *unit,
                const char *file...`
  - `config_parse_overlay` (function, line 424) `int config_parse_overlay(
                const char *unit,
                const char *filename,...`
  - `config_parse_veth_extra` (function, line 450) `int config_parse_veth_extra(
                const char *unit,
                const char *filena...`
  - `config_parse_network_iface_pair` (function, line 476) `int config_parse_network_iface_pair(
                const char *unit,
                const char...`
  - `config_parse_macvlan_iface_pair` (function, line 497) `int config_parse_macvlan_iface_pair(
                const char *unit,
                const char...`
  - `config_parse_ipvlan_iface_pair` (function, line 518) `int config_parse_ipvlan_iface_pair(
                const char *unit,
                const char ...`
  - `config_parse_network_zone` (function, line 539) `int config_parse_network_zone(
                const char *unit,
                const char *file...`
  - `config_parse_boot` (function, line 567) `int config_parse_boot(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_pid2` (function, line 612) `int config_parse_pid2(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_private_users` (function, line 657) `int config_parse_private_users(
                const char *unit,
                const char *fil...`
  - `config_parse_syscall_filter` (function, line 737) `int config_parse_syscall_filter(
                const char *unit,
                const char *fi...`
  - `config_parse_oom_score_adjust` (function, line 784) `int config_parse_oom_score_adjust(
                const char *unit,
                const char *...`
  - `parse_link_journal` (function, line 844) `int parse_link_journal(const char *s, LinkJournal *ret_mode, bool *ret_try)`
  - `config_parse_link_journal` (function, line 880) `int config_parse_link_journal(
                const char *unit,
                const char *file...`
  - `config_parse_userns_chown` (function, line 940) `int config_parse_userns_chown(
                const char *unit,
                const char *file...`
  - `config_parse_bind_user` (function, line 969) `int config_parse_bind_user(
                const char *unit,
                const char *filenam...`
  - `config_parse_bind_user_shell` (function, line 1016) `int config_parse_bind_user_shell(
                const char *unit,
                const char *f...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/extract-word.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/nspawn/nspawn-expose-ports.h`, `src/nspawn/nspawn-mount.h`, `src/nspawn/nspawn-network.h`, `src/nspawn/nspawn-settings.h`, `src/shared/conf-parser.h`, `src/shared/cpu-set-util.h`, `src/systemd/sd-bus.h`

## src/nspawn/nspawn-settings.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DeviceNode` (struct, line 144)
  - `OciHook` (struct, line 153)
  - `Settings` (struct, line 160)
  - `StartMode` (enum, line 17)
  - `UserNamespaceMode` (enum, line 25)
  - `UserNamespaceOwnership` (enum, line 34)
  - `ResolvConfMode` (enum, line 44)
  - `LinkJournal` (enum, line 64)
  - `TimezoneMode` (enum, line 73)
  - `ConsoleMode` (enum, line 84)
  - `SettingsMask` (enum, line 94)
  - `CustomMount` (type_alias, line 13) `typedef struct CustomMount CustomMount;`
  - `ExposePort` (type_alias, line 15) `typedef struct ExposePort ExposePort;`
  - `start_mode` (type_alias, line 159) `typedef struct Settings { /* [Exec] */ StartMode start_mode;`
  - `settings_new` (function, line 241) `Settings *settings_new(void);`
  - `settings_load` (function, line 242) `int settings_load(FILE *f, const char *path, Settings **ret);`
  - `settings_free` (function, line 243) `Settings* settings_free(Settings *s);`
  - `settings_network_veth` (function, line 245) `bool settings_network_veth(Settings *s);`
  - `settings_private_network` (function, line 246) `bool settings_private_network(Settings *s);`
  - `settings_network_configured` (function, line 247) `bool settings_network_configured(Settings *s);`
  - `settings_allocate_properties` (function, line 249) `int settings_allocate_properties(Settings *s);`
  - `nspawn_gperf_lookup` (function, line 253) `const struct ConfigPerfItem* nspawn_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `parse_link_journal` (function, line 289) `int parse_link_journal(const char *s, LinkJournal *ret_mode, bool *ret_try);`
  - `device_node_array_free` (function, line 291) `void device_node_array_free(DeviceNode *node, size_t n);`
  - `SETTING_RLIMIT_FIRST` (macro, line 137) `#define SETTING_RLIMIT_FIRST`
  - `SETTING_RLIMIT_LAST` (macro, line 138) `#define SETTING_RLIMIT_LAST`
- Depends on: `src/basic/capability-util.h`, `src/basic/rlimit-util.h`, `src/shared/conf-parser-forward.h`, `src/shared/cpu-set-util.h`, `src/shared/seccomp-util.h`, `src/shared/shared-forward.h`, `src/shared/volatile-util.h`, `src/systemd/sd-id128.h`
- Imported by: `src/nspawn/fuzz-nspawn-settings.c`, `src/nspawn/nspawn-cgroup.h`, `src/nspawn/nspawn-oci.h`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn-register.h`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/nspawn/test-nspawn-tables.c`

## src/nspawn/nspawn-setuid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `spawn_getent` (function, line 20) `static int spawn_getent(const char *database, const char *key, PidRef *ret)`
  - `change_uid_gid_raw` (function, line 52) `int change_uid_gid_raw(
                uid_t uid,
                gid_t gid,
                con...`
  - `change_uid_gid` (function, line 79) `int change_uid_gid(const char *user, bool chown_stdio, char **ret_home)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/nspawn/nspawn-setuid.h`

## src/nspawn/nspawn-setuid.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `change_uid_gid_raw` (function, line 6) `int change_uid_gid_raw(uid_t uid, gid_t gid, const gid_t *supplementary_gids, size_t n_supplementary_gids, bool chown_stdio);`
  - `change_uid_gid` (function, line 7) `int change_uid_gid(const char *user, bool chown_stdio, char **ret_home);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn-stub-pid1.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reset_environ` (function, line 19) `static int reset_environ(const char *new_environment, size_t length)`
  - `stub_pid1` (function, line 34) `int stub_pid1(sd_id128_t uuid)`
- Depends on: `src/basic/argv-util.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/time-util.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sys/wait.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/nspawn/nspawn-stub-pid1.h`, `src/shared/exit-status.h`

## src/nspawn/nspawn-stub-pid1.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `stub_pid1` (function, line 8) `int stub_pid1(sd_id128_t uuid);`
- Depends on: `src/shared/shared-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`

## src/nspawn/nspawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ExposeArgs` (struct, line 2574)
  - `ContainerStatus` (enum, line 135)
  - `parse_private_users` (function, line 300) `static int parse_private_users(
                const char *s,
                UserNamespaceMode ...`
  - `help` (function, line 365) `static int help(void)`
  - `custom_mount_check_all` (function, line 535) `static int custom_mount_check_all(void)`
  - `FOREACH_ARRAY` (function, line 536) `FOREACH_ARRAY(m, arg_custom_mounts, arg_n_custom_mounts)
                if (path_equal(m->destin...`
  - `parse_capability_spec` (function, line 550) `static int parse_capability_spec(const char *spec, uint64_t *ret_mask)`
  - `parse_share_ns_env` (function, line 590) `static int parse_share_ns_env(const char *name, unsigned long ns_flag)`
  - `parse_mount_settings_env` (function, line 604) `static int parse_mount_settings_env(void)`
  - `parse_environment` (function, line 629) `static int parse_environment(void)`
  - `parse_argv` (function, line 687) `static int parse_argv(int argc, char *argv[])`
  - `verify_arguments` (function, line 1645) `static int verify_arguments(void)`
  - `verify_network_interfaces_initialized` (function, line 1778) `static int verify_network_interfaces_initialized(void)`
  - `in_child_chown` (function, line 1795) `static int in_child_chown(void)`
  - `userns_chown_at` (function, line 1803) `int userns_chown_at(int fd, const char *fname, uid_t uid, gid_t gid, int flags)`
  - `userns_lchown` (function, line 1832) `int userns_lchown(const char *path, uid_t uid, gid_t gid)`
  - `userns_mkdir` (function, line 1836) `int userns_mkdir(const char *root, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `timezone_from_path` (function, line 1856) `static const char *timezone_from_path(const char *path)`
  - `etc_writable` (function, line 1863) `static bool etc_writable(void)`
  - `setup_timezone` (function, line 1867) `static int setup_timezone(const char *dest)`
  - `have_resolv_conf` (function, line 1997) `static int have_resolv_conf(const char *path)`
  - `resolved_listening` (function, line 2010) `static int resolved_listening(void)`
  - `setup_resolv_conf` (function, line 2035) `static int setup_resolv_conf(const char *dest)`
  - `setup_boot_id` (function, line 2126) `static int setup_boot_id(void)`
  - `bind_mount_devnode` (function, line 2157) `static int bind_mount_devnode(const char *from, const char *to)`
  - `copy_devnode_one` (function, line 2176) `static int copy_devnode_one(const char *dest, const char *node, bool check)`
  - `copy_devnodes` (function, line 2279) `static int copy_devnodes(const char *dest)`
  - `FOREACH_STRING` (function, line 2285) `FOREACH_STRING(node, "null", "zero", "full", "random", "urandom", "tty")`
  - `FOREACH_STRING` (function, line 2292) `FOREACH_STRING(node, "fuse", "net/tun")`
  - `make_extra_nodes` (function, line 2301) `static int make_extra_nodes(const char *dest)`
  - `FOREACH_ARRAY` (function, line 2306) `FOREACH_ARRAY(node, arg_extra_nodes, arg_n_extra_nodes)`
  - `setup_pts` (function, line 2325) `static int setup_pts(const char *dest, uid_t chown_uid)`
  - `setup_stdio_as_dev_console` (function, line 2385) `static int setup_stdio_as_dev_console(void)`
  - `setup_dev_console` (function, line 2410) `static int setup_dev_console(const char *console)`
  - `setup_keyring` (function, line 2425) `static int setup_keyring(void)`
  - `make_run_host` (function, line 2447) `int make_run_host(const char *root)`
  - `setup_credentials` (function, line 2459) `static int setup_credentials(const char *root)`
  - `FOREACH_ARRAY` (function, line 2495) `FOREACH_ARRAY(cred, arg_credentials.credentials, arg_credentials.n_credentials)`
  - `setup_kmsg` (function, line 2534) `static int setup_kmsg(int fd_inner_socket)`
  - `on_address_change` (function, line 2580) `static int on_address_change(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `setup_hostname` (function, line 2591) `static int setup_hostname(void)`
  - `setup_journal` (function, line 2604) `static int setup_journal(const char *directory, uid_t uid_shift, uid_t uid_range)`
  - `FOREACH_STRING` (function, line 2631) `FOREACH_STRING(dirname, "/var", "/var/log", "/var/log/journal")`
  - `mount_custom` (function, line 2731) `return mount_custom(
                        directory,
                        &(CustomMount)`
  - `drop_capabilities` (function, line 2747) `static int drop_capabilities(uid_t uid)`
  - `reset_audit_loginuid` (function, line 2795) `static int reset_audit_loginuid(void)`
  - `mount_tunnel_dig` (function, line 2824) `static int mount_tunnel_dig(const char *root)`
  - `mount_tunnel_open` (function, line 2863) `static int mount_tunnel_open(void)`
  - `setup_machine_id` (function, line 2878) `static int setup_machine_id(const char *directory)`
  - `setup_varlink_socket` (function, line 2902) `static int setup_varlink_socket(const char *directory, const char *name)`
  - `recursive_chown` (function, line 2939) `static int recursive_chown(const char *directory, uid_t shift, uid_t range)`
  - `on_orderly_shutdown` (function, line 3025) `static int on_orderly_shutdown(sd_event_source *s, const struct signalfd_siginfo *si, void *userd...`
  - `on_sigchld` (function, line 3045) `static int on_sigchld(sd_event_source *s, const struct signalfd_siginfo *ssi, void *userdata)`
  - `on_request_stop` (function, line 3072) `static int on_request_stop(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `pick_paths` (function, line 3088) `static int pick_paths(void)`
  - `determine_names` (function, line 3168) `static int determine_names(void)`
  - `chase_and_update` (function, line 3280) `static int chase_and_update(char **p, ChaseFlags flags)`
  - `determine_uid_shift` (function, line 3296) `static int determine_uid_shift(const char *directory)`
  - `effective_clone_ns_flags` (function, line 3345) `static unsigned long effective_clone_ns_flags(void)`
  - `patch_sysctl` (function, line 3358) `static int patch_sysctl(void)`
  - `STRV_FOREACH_PAIR` (function, line 3384) `STRV_FOREACH_PAIR(k, v, arg_sysctl)`
  - `FOREACH_ELEMENT` (function, line 3387) `FOREACH_ELEMENT(i, safe_sysctl)`
  - `inner_child` (function, line 3411) `static int inner_child(
                Barrier *barrier,
                int fd_inner_socket,
  ...`
  - `FOREACH_STRING` (function, line 3772) `FOREACH_STRING(init,
                               "/usr/lib/systemd/systemd",
                 ...`
  - `setup_notify_child` (function, line 3812) `static int setup_notify_child(const void *directory)`
  - `WITH_UMASK` (function, line 3837) `WITH_UMASK(0577)`
  - `setup_unix_export_dir_outside` (function, line 3862) `static int setup_unix_export_dir_outside(char **ret)`
  - `setup_unix_export_host_inside` (function, line 3919) `static int setup_unix_export_host_inside(const char *directory, const char *unix_export_path)`
  - `determine_dissect_image_flags` (function, line 3967) `static DissectImageFlags determine_dissect_image_flags(void)`
  - `outer_child` (function, line 3984) `static int outer_child(
                Barrier *barrier,
                const char *directory,
...`
  - `uid_shift_pick` (function, line 4580) `static int uid_shift_pick(uid_t *shift, LockFile *ret_lock_file)`
  - `setup_uid_map` (function, line 4649) `static int setup_uid_map(
                const PidRef *pid,
                const uid_t bind_use...`
  - `nspawn_dispatch_notify_fd` (function, line 4677) `static int nspawn_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *use...`
  - `setup_notify_parent` (function, line 4723) `static int setup_notify_parent(sd_event *event, int fd, PidRef *inner_child_pid, sd_event_source ...`
  - `ptyfwd_hotkey` (function, line 4738) `static int ptyfwd_hotkey(PTYForward *f, char c, void *userdata)`
  - `merge_settings` (function, line 4770) `static int merge_settings(Settings *settings, const char *path)`
  - `load_settings` (function, line 5121) `static int load_settings(void)`
  - `load_oci_bundle` (function, line 5222) `static int load_oci_bundle(void)`
  - `run_container` (function, line 5240) `static int run_container(
                const char *directory,
                int mount_fd,
  ...`
  - `initialize_rlimits` (function, line 5948) `static int initialize_rlimits(void)`
  - `cant_be_in_netns` (function, line 6021) `static int cant_be_in_netns(void)`
  - `initialize_defaults` (function, line 6061) `static void initialize_defaults(void)`
  - `cleanup_propagation_and_export_directories` (function, line 6071) `static void cleanup_propagation_and_export_directories(void)`
  - `do_cleanup` (function, line 6085) `static int do_cleanup(void)`
  - `run` (function, line 6099) `static int run(int argc, char *argv[])`
  - `copied` (function, line 6260) `* either copied (i.e. --ephemeral) or replaced (i.e. --volatile=yes|state). */
                if...`
  - `keyctl` (function, line 2430) `* keyctl() and request_key() anyway via seccomp so doing this operation isn't strictly necessary, * but in case people explicitly allow-list these system calls let's make sure we don't leak anything *`
  - `sync` (function, line 2885) `* in the container and our idea of the container UUID will always be in sync (at least if PID 1 in the * container behaves nicely). */ r = id128_get_machine(directory, &arg_uuid);`
  - `unshare` (function, line 3449) `* unshare(). See below. */ assert(barrier);`
  - `own` (function, line 4005) `* if USER_NAMESPACE_MANAGED mode: already has its own (created by nsresource_allocate_userns()->setns(userns_fd)) * - CLONE_NEWNS : already has its own (created by clone() if not USER_NAMESPACE_MANAGE`
  - `getpwuid` (function, line 5285) `* check with getpwuid() if the specific user already exists. Note that /etc might be * read-only, in which case this will fail with EROFS. But that's really OK, as in that case we * can be reasonably `
  - `process_pty` (function, line 5717) `* process_pty() will handle it with the other signals. */ assert_se(sigprocmask(SIG_BLOCK, &mask_chld, NULL) >= 0);`
  - `NSPAWN_NOTIFY_SOCKET_PATH` (macro, line 130) `#define NSPAWN_NOTIFY_SOCKET_PATH`
  - `NSPAWN_MOUNT_TUNNEL` (macro, line 131) `#define NSPAWN_MOUNT_TUNNEL`
  - `EXIT_FORCE_RESTART` (macro, line 133) `#define EXIT_FORCE_RESTART`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/constants.h`, `src/basic/devnum-util.h`, `src/basic/dlfcn-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/raw-clone.h`, `src/basic/rlimit-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/umask-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/sys/prctl.h`, `src/include/override/net/if.h`, `src/include/override/sys/keyctl.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/wait.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/nspawn/nspawn-bind-user.h`, `src/nspawn/nspawn-cgroup.h`, `src/nspawn/nspawn-expose-ports.h`, `src/nspawn/nspawn-mount.h`, `src/nspawn/nspawn-network.h`, `src/nspawn/nspawn-oci.h`, `src/nspawn/nspawn-register.h`, `src/nspawn/nspawn-seccomp.h`, `src/nspawn/nspawn-settings.h`, `src/nspawn/nspawn-setuid.h`, `src/nspawn/nspawn-stub-pid1.h`, `src/nspawn/nspawn.h`, `src/shared/barrier.h`, `src/shared/base-filesystem.h`, `src/shared/btrfs-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/cgroup-setup.h`, `src/shared/common-signal.h`, `src/shared/copy.h`, `src/shared/cpu-set-util.h`, `src/shared/daemon-util.h`, `src/shared/dev-setup.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/fdset.h`, `src/shared/gpt.h`, `src/shared/hostname-setup.h`, `src/shared/image-policy.h`, `src/shared/libmount-util.h`, `src/shared/loop-util.h`, `src/shared/loopback-setup.h`, `src/shared/machine-bind-user.h`, `src/shared/machine-credential.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/mstack.h`, `src/shared/notify-recv.h`, `src/shared/nsresource.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/shared/resolve-util.h`, `src/shared/rm-rf.h`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/shift-uid.h`, `src/shared/snapshot-util.h`, `src/shared/user-record.h`, `src/shared/vpick.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-path.h`, `src/systemd/sd-varlink.h`

## src/nspawn/nspawn.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `userns_chown_at` (function, line 6) `int userns_chown_at(int fd, const char *fname, uid_t uid, gid_t gid, int flags);`
  - `userns_lchown` (function, line 7) `int userns_lchown(const char *p, uid_t uid, gid_t gid);`
  - `userns_mkdir` (function, line 8) `int userns_mkdir(const char *root, const char *path, mode_t mode, uid_t uid, gid_t gid);`
  - `make_run_host` (function, line 9) `int make_run_host(const char *root);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn.c`

## src/nspawn/test-nspawn-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char **argv)`
- Depends on: `src/nspawn/nspawn-settings.h`, `src/shared/test-tables.h`, `src/shared/tests.h`
