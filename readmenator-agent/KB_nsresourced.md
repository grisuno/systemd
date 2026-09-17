# Subsystem: nsresourced

## src/nsresourced/nsresourced-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_worker_exit` (function, line 44) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 68) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_deferred_start_worker` (function, line 77) `static int on_deferred_start_worker(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_new` (function, line 88) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 133) `Manager* manager_free(Manager *m)`
  - `manager_current_workers` (function, line 157) `static size_t manager_current_workers(Manager *m)`
  - `start_one_worker` (function, line 163) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 263) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_release_userns_bpf` (function, line 313) `static void manager_release_userns_bpf(Manager *m, uint64_t inode)`
  - `manager_release_userns_fds` (function, line 330) `static void manager_release_userns_fds(Manager *m, uint64_t inode)`
  - `manager_release_userns_by_inode` (function, line 343) `static void manager_release_userns_by_inode(Manager *m, uint64_t inode)`
  - `manager_scan_registry` (function, line 391) `static int manager_scan_registry(Manager *m, Set **registry_inodes)`
  - `manager_make_listen_socket` (function, line 441) `static int manager_make_listen_socket(Manager *m)`
  - `manager_scan_listen_fds` (function, line 477) `static int manager_scan_listen_fds(Manager *m, Set **fdstore_inodes)`
  - `ringbuf_event` (function, line 533) `static int ringbuf_event(void *userdata, void *data, size_t size)`
  - `on_ringbuf_io` (function, line 555) `static int on_ringbuf_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_setup_bpf` (function, line 566) `static int manager_setup_bpf(Manager *m)`
  - `manager_setup_bpf` (function, line 605) `static int manager_setup_bpf(Manager *m)`
  - `manager_startup` (function, line 611) `int manager_startup(Manager *m)`
  - `SET_FOREACH` (function, line 637) `SET_FOREACH(p, fdstore_inodes)`
  - `LISTEN_TIMEOUT_USEC` (macro, line 40) `#define LISTEN_TIMEOUT_USEC`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/recurse-dir.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/unaligned.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/nsresourced/bpf/userns-restrict/userns-restrict-skel.h`, `src/nsresourced/nsresourced-manager.h`, `src/nsresourced/userns-registry.h`, `src/nsresourced/userns-restrict.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/common-signal.h`, `src/systemd/sd-daemon.h`

## src/nsresourced/nsresourced-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `manager_new` (function, line 31) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 32) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 35) `int manager_startup(Manager *m);`
  - `NSRESOURCE_WORKERS_MIN` (macro, line 7) `#define NSRESOURCE_WORKERS_MIN`
  - `NSRESOURCE_WORKERS_MAX` (macro, line 8) `#define NSRESOURCE_WORKERS_MAX`
- Depends on: `src/basic/ratelimit.h`, `src/shared/shared-forward.h`
- Imported by: `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourced.c`

## src/nsresourced/nsresourced.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 13) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/log.h`, `src/include/musl/stdlib.h`, `src/nsresourced/nsresourced-manager.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`

## src/nsresourced/nsresourcework.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 65)
  - `LookupParameters` (struct, line 70)
  - `AllocateParameters` (struct, line 1171)
  - `RegisterParameters` (struct, line 1466)
  - `AddMountParameters` (struct, line 1610)
  - `AddCGroupParameters` (struct, line 1771)
  - `AddNetworkParameters` (struct, line 2139)
  - `AllocateUserRangeType` (enum, line 80)
  - `userns_fd_idx` (type_alias, line 1609) `typedef struct AddMountParameters { unsigned userns_fd_idx;`
  - `userns_fd_idx` (type_alias, line 1770) `typedef struct AddCGroupParameters { unsigned userns_fd_idx;`
  - `userns_fd_idx` (type_alias, line 2138) `typedef struct AddNetworkParameters { unsigned userns_fd_idx;`
  - `build_user_json` (function, line 95) `static int build_user_json(UserNamespaceInfo *userns_info, uid_t offset, sd_json_variant **ret)`
  - `vl_method_get_user_record` (function, line 129) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 226) `static int build_group_json(UserNamespaceInfo *userns_info, gid_t offset, sd_json_variant **ret)`
  - `vl_method_get_group_record` (function, line 256) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 353) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `uid_is_available` (function, line 377) `static int uid_is_available(int registry_dir_fd, uid_t candidate, int parent_userns_fd)`
  - `name_is_available` (function, line 467) `static int name_is_available(
                int registry_dir_fd,
                const char *name)`
  - `allocate_one` (function, line 504) `static int allocate_one(
                int registry_dir_fd,
                const char *name,
 ...`
  - `allocate_now` (function, line 603) `static int allocate_now(
                int registry_dir_fd,
                int userns_fd,
    ...`
  - `FOREACH_ARRAY` (function, line 673) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `write_userns_mappings` (function, line 696) `static int write_userns_mappings(PidRef *pidref, const char *uidmap, const char *gidmap)`
  - `write_userns` (function, line 717) `static int write_userns(
                int userns_fd,
                int parent_userns_fd,
   ...`
  - `FOREACH_ARRAY` (function, line 804) `FOREACH_ARRAY(delegate, userns_info->delegates, userns_info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 872) `FOREACH_ARRAY(delegate, userns_info->delegates, userns_info->n_delegates)`
  - `test_userns_api_support` (function, line 939) `static int test_userns_api_support(sd_varlink *link)`
  - `hash_name` (function, line 958) `static char* hash_name(sd_varlink *link, const char *name)`
  - `shorten_name` (function, line 992) `static char *shorten_name(const char *name)`
  - `validate_name` (function, line 1006) `static int validate_name(sd_varlink *link, const char *name, bool mangle, char **ret)`
  - `validate_target_and_size` (function, line 1083) `static int validate_target_and_size(sd_varlink *link, uid_t target, uint32_t size, AllocateUserRa...`
  - `validate_userns` (function, line 1104) `static int validate_userns(sd_varlink *link, int userns_fd)`
  - `validate_userns_is_empty` (function, line 1146) `static int validate_userns_is_empty(sd_varlink *link, int userns_fd)`
  - `vl_method_allocate_user_range` (function, line 1182) `static int vl_method_allocate_user_range(sd_varlink *link, sd_json_variant *parameters, sd_varlin...`
  - `FOREACH_ARRAY` (function, line 1335) `FOREACH_ARRAY(delegate, userns_info->delegates, p.delegate_container_ranges)`
  - `validate_userns_is_safe` (function, line 1406) `static int validate_userns_is_safe(sd_varlink *link, int userns_fd)`
  - `vl_method_register_user_namespace` (function, line 1472) `static int vl_method_register_user_namespace(sd_varlink *link, sd_json_variant *parameters, sd_va...`
  - `vl_method_add_mount_to_user_namespace` (function, line 1615) `static int vl_method_add_mount_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, s...`
  - `validate_cgroup` (function, line 1743) `static int validate_cgroup(sd_varlink *link, int fd, uint64_t *ret_cgroup_id)`
  - `vl_method_add_cgroup_to_user_namespace` (function, line 1776) `static int vl_method_add_cgroup_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, ...`
  - `FOREACH_STRING` (function, line 1892) `FOREACH_STRING(attr, "cgroup.procs", "cgroup.subtree_control", "cgroup.threads")`
  - `hash_ifname_id` (function, line 1903) `static uint64_t hash_ifname_id(UserNamespaceInfo *userns_info, const char *ifname)`
  - `siphash24_init` (function, line 1908) `siphash24_init(&state, (const uint8_t[])`
  - `hash_ether_addr` (function, line 1916) `static void hash_ether_addr(UserNamespaceInfo *userns_info, const char *ifname, uint64_t n, struc...`
  - `siphash24_init` (function, line 1923) `siphash24_init(&state, (const uint8_t[])`
  - `create_veth` (function, line 1939) `static int create_veth(
                int netns_fd,
                const char *ifname_host,
  ...`
  - `create_tap` (function, line 2024) `static int create_tap(
                int userns_fd,
                const char *ifname_host,
  ...`
  - `validate_netns` (function, line 2083) `static int validate_netns(sd_varlink *link, int userns_fd, int netns_fd)`
  - `vl_method_add_netif_to_user_namespace` (function, line 2146) `static int vl_method_add_netif_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, s...`
  - `process_connection` (function, line 2340) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `context_free` (function, line 2375) `static void context_free(Context *c)`
  - `run` (function, line 2382) `static int run(int argc, char *argv[])`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 93) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_allocate_user_range_type, AllocateUserRangeType, allocate_user_range_type_from_string);`
  - `use` (function, line 446) `* would tell us that any ranges delegated to the container are in use (which is true in the * nsresourced user namespace, but not in the nspawn user namespace). */ r = userdb_by_uid(candidate, /* matc`
  - `itself` (function, line 945) `* boolean only if it managed to set up BPF correctly for itself (i.e. watches for userns going away * via BPF APIs). This should make very sure we don't accidentally allow any of the userns stuff to *`
  - `ITERATIONS_MAX` (macro, line 59) `#define ITERATIONS_MAX`
  - `RUNTIME_MAX_USEC` (macro, line 60) `#define RUNTIME_MAX_USEC`
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 61) `#define PRESSURE_SLEEP_TIME_USEC`
  - `LISTEN_IDLE_USEC` (macro, line 62) `#define LISTEN_IDLE_USEC`
  - `USERNS_PER_UID` (macro, line 63) `#define USERNS_PER_UID`
- Depends on: `src/basic/argv-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/ether-addr-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/override/linux/nsfs.h`, `src/include/override/net/if.h`, `src/include/override/sched.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/if_tun.h`, `src/include/uapi/linux/veth.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/nsresourced/userns-registry.h`, `src/nsresourced/userns-restrict.h`, `src/shared/bus-polkit.h`, `src/shared/main-func.h`, `src/shared/nsresource.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/shared/varlink-io.systemd.NamespaceResource.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`, `src/systemd/sd-varlink.h`

## src/nsresourced/test-userns-restrict.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_tmpfs_fsmount` (function, line 22) `static int make_tmpfs_fsmount(void)`
  - `intro` (function, line 36) `static int intro(void)`
  - `TEST` (function, line 49) `TEST(userns_restrict)`
  - `write_child_mappings` (function, line 152) `static void write_child_mappings(PidRef *child, int parent_userns_fd)`
  - `TEST` (function, line 174) `TEST(setgroups_deny)`
  - `reset_uid_gid` (function, line 216) `* that calls reset_uid_gid() which calls setgroups() internally. Since the * BPF LSM denies setgroups(), reset_uid_gid() would fail before calling * setresuid()/setresgid(), leaving us as the overflow`
  - `entry` (function, line 265) `* mount ID hash entry (not the setgroups deny entry) */ ASSERT_OK_ERRNO(unshare(CLONE_NEWUSER));`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/nsresourced/userns-restrict.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/nsresourced/userns-registry.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `userns_registry_open_fd` (function, line 27) `int userns_registry_open_fd(void)`
  - `userns_registry_lock` (function, line 42) `int userns_registry_lock(int dir_fd)`
  - `delegated_userns_info_done` (function, line 60) `void delegated_userns_info_done(DelegatedUserNamespaceInfo *info)`
  - `delegated_userns_info_done_many` (function, line 68) `void delegated_userns_info_done_many(DelegatedUserNamespaceInfo infos[], size_t n)`
  - `userns_info_new` (function, line 77) `UserNamespaceInfo* userns_info_new(void)`
  - `userns_info_free` (function, line 93) `UserNamespaceInfo *userns_info_free(UserNamespaceInfo *userns)`
  - `dispatch_cgroups_array` (function, line 107) `static int dispatch_cgroups_array(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 126) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `FOREACH_ARRAY` (function, line 132) `FOREACH_ARRAY(cg, cgroups, n_cgroups)
                        if (*cg == sd_json_variant_unsigned...`
  - `dispatch_delegates_array` (function, line 151) `static int dispatch_delegates_array(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 178) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_ancestor_userns_array` (function, line 209) `static int dispatch_ancestor_userns_array(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 228) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `userns_registry_load` (function, line 245) `static int userns_registry_load(int dir_fd, const char *fn, UserNamespaceInfo **ret)`
  - `userns_registry_uid_exists` (function, line 321) `int userns_registry_uid_exists(int dir_fd, uid_t start)`
  - `userns_registry_gid_exists` (function, line 341) `int userns_registry_gid_exists(int dir_fd, gid_t start)`
  - `userns_registry_name_exists` (function, line 361) `int userns_registry_name_exists(int dir_fd, const char *name)`
  - `userns_registry_inode_exists` (function, line 379) `int userns_registry_inode_exists(int dir_fd, uint64_t inode)`
  - `userns_registry_load_by_start_uid` (function, line 396) `int userns_registry_load_by_start_uid(int dir_fd, uid_t start, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_start_gid` (function, line 429) `int userns_registry_load_by_start_gid(int dir_fd, gid_t start, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_userns_inode` (function, line 462) `int userns_registry_load_by_userns_inode(int dir_fd, uint64_t inode, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_name` (function, line 495) `int userns_registry_load_by_name(int dir_fd, const char *name, UserNamespaceInfo **ret)`
  - `userns_registry_store` (function, line 531) `int userns_registry_store(int dir_fd, UserNamespaceInfo *info)`
  - `FOREACH_ARRAY` (function, line 551) `FOREACH_ARRAY(cg, info->cgroups, info->n_cgroups)`
  - `FOREACH_ARRAY` (function, line 560) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 661) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 678) `FOREACH_ARRAY(ancestor_userns, existing.ancestor_userns, existing.n_ancestor_userns)`
  - `FOREACH_ARRAY` (function, line 753) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `userns_registry_remove` (function, line 766) `int userns_registry_remove(int dir_fd, UserNamespaceInfo *info)`
  - `FOREACH_ARRAY` (function, line 836) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `userns_info_has_cgroup` (function, line 915) `bool userns_info_has_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id)`
  - `userns_info_add_cgroup` (function, line 925) `int userns_info_add_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id)`
  - `userns_destroy_cgroup` (function, line 938) `static int userns_destroy_cgroup(uint64_t cgroup_id)`
  - `userns_info_remove_cgroups` (function, line 988) `int userns_info_remove_cgroups(UserNamespaceInfo *userns)`
  - `userns_info_add_netif` (function, line 1002) `int userns_info_add_netif(UserNamespaceInfo *userns, const char *netif)`
  - `userns_destroy_netif` (function, line 1018) `static int userns_destroy_netif(sd_netlink **rtnl, const char *name)`
  - `userns_info_remove_netifs` (function, line 1050) `int userns_info_remove_netifs(UserNamespaceInfo *userns)`
  - `userns_name_is_valid` (function, line 1063) `bool userns_name_is_valid(const char *name)`
  - `userns_registry_per_uid` (function, line 1084) `int userns_registry_per_uid(int dir_fd, uid_t owner)`
  - `FOREACH_ARRAY` (function, line 1108) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `userns_registry_delegation_uid_exists` (function, line 1126) `int userns_registry_delegation_uid_exists(int dir_fd, uid_t start)`
  - `userns_registry_delegation_gid_exists` (function, line 1146) `int userns_registry_delegation_gid_exists(int dir_fd, gid_t start)`
  - `userns_registry_load_delegation` (function, line 1166) `static int userns_registry_load_delegation(int dir_fd, const char *filename, DelegatedUserNamespa...`
  - `userns_registry_load_delegation_by_uid` (function, line 1210) `int userns_registry_load_delegation_by_uid(int dir_fd, uid_t start, DelegatedUserNamespaceInfo *ret)`
  - `userns_registry_load_delegation_by_gid` (function, line 1234) `int userns_registry_load_delegation_by_gid(int dir_fd, gid_t start, DelegatedUserNamespaceInfo *ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/path-util.h`, `src/basic/recurse-dir.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/nsresourced/userns-registry.h`, `src/shared/rm-rf.h`, `src/systemd/sd-json.h`, `src/systemd/sd-netlink.h`

## src/nsresourced/userns-registry.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DelegatedUserNamespaceInfo` (struct, line 10)
  - `UserNamespaceInfo` (struct, line 29)
  - `userns_inode` (type_alias, line 9) `typedef struct DelegatedUserNamespaceInfo { uint64_t userns_inode;`
  - `owner` (type_alias, line 28) `typedef struct UserNamespaceInfo { uid_t owner;`
  - `delegated_userns_info_done` (function, line 26) `void delegated_userns_info_done(DelegatedUserNamespaceInfo *info);`
  - `delegated_userns_info_done_many` (function, line 27) `void delegated_userns_info_done_many(DelegatedUserNamespaceInfo infos[], size_t n);`
  - `userns_info_new` (function, line 45) `UserNamespaceInfo* userns_info_new(void);`
  - `userns_info_free` (function, line 46) `UserNamespaceInfo* userns_info_free(UserNamespaceInfo *userns);`
  - `userns_info_has_cgroup` (function, line 50) `bool userns_info_has_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id);`
  - `userns_info_add_cgroup` (function, line 51) `int userns_info_add_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id);`
  - `userns_info_remove_cgroups` (function, line 52) `int userns_info_remove_cgroups(UserNamespaceInfo *userns);`
  - `userns_info_add_netif` (function, line 54) `int userns_info_add_netif(UserNamespaceInfo *userns, const char *netif);`
  - `userns_info_remove_netifs` (function, line 55) `int userns_info_remove_netifs(UserNamespaceInfo *userns);`
  - `userns_name_is_valid` (function, line 57) `bool userns_name_is_valid(const char *name);`
  - `userns_registry_open_fd` (function, line 59) `int userns_registry_open_fd(void);`
  - `userns_registry_lock` (function, line 60) `int userns_registry_lock(int dir_fd);`
  - `userns_registry_load_by_start_uid` (function, line 62) `int userns_registry_load_by_start_uid(int dir_fd, uid_t start, UserNamespaceInfo **ret);`
  - `userns_registry_load_by_start_gid` (function, line 63) `int userns_registry_load_by_start_gid(int dir_fd, gid_t start, UserNamespaceInfo **ret);`
  - `userns_registry_load_by_userns_inode` (function, line 64) `int userns_registry_load_by_userns_inode(int dir_fd, uint64_t inode, UserNamespaceInfo **ret);`
  - `userns_registry_load_by_name` (function, line 65) `int userns_registry_load_by_name(int dir_fd, const char *name, UserNamespaceInfo **ret);`
  - `userns_registry_store` (function, line 67) `int userns_registry_store(int dir_fd, UserNamespaceInfo *info);`
  - `userns_registry_remove` (function, line 68) `int userns_registry_remove(int dir_fd, UserNamespaceInfo *info);`
  - `userns_registry_inode_exists` (function, line 70) `int userns_registry_inode_exists(int dir_fd, uint64_t inode);`
  - `userns_registry_name_exists` (function, line 71) `int userns_registry_name_exists(int dir_fd, const char *name);`
  - `userns_registry_uid_exists` (function, line 72) `int userns_registry_uid_exists(int dir_fd, uid_t start);`
  - `userns_registry_gid_exists` (function, line 73) `int userns_registry_gid_exists(int dir_fd, gid_t start);`
  - `userns_registry_per_uid` (function, line 75) `int userns_registry_per_uid(int dir_fd, uid_t owner);`
  - `userns_registry_delegation_uid_exists` (function, line 77) `int userns_registry_delegation_uid_exists(int dir_fd, uid_t start);`
  - `userns_registry_delegation_gid_exists` (function, line 78) `int userns_registry_delegation_gid_exists(int dir_fd, gid_t start);`
  - `userns_registry_load_delegation_by_uid` (function, line 79) `int userns_registry_load_delegation_by_uid(int dir_fd, uid_t start, DelegatedUserNamespaceInfo *ret);`
  - `userns_registry_load_delegation_by_gid` (function, line 80) `int userns_registry_load_delegation_by_gid(int dir_fd, gid_t start, DelegatedUserNamespaceInfo *ret);`
  - `USER_NAMESPACE_CGROUPS_DELEGATE_MAX` (macro, line 6) `#define USER_NAMESPACE_CGROUPS_DELEGATE_MAX`
  - `USER_NAMESPACE_NETIFS_DELEGATE_MAX` (macro, line 7) `#define USER_NAMESPACE_NETIFS_DELEGATE_MAX`
  - `USER_NAMESPACE_DELEGATIONS_MAX` (macro, line 8) `#define USER_NAMESPACE_DELEGATIONS_MAX`
  - `DELEGATED_USER_NAMESPACE_INFO_NULL` (macro, line 21) `#define DELEGATED_USER_NAMESPACE_INFO_NULL`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`

## src/nsresourced/userns-restrict.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `userns_restrict_bpf_free` (function, line 27) `struct userns_restrict_bpf *userns_restrict_bpf_free(struct userns_restrict_bpf *obj)`
  - `make_inner_hash_map` (function, line 36) `static int make_inner_hash_map(void)`
  - `userns_restrict_install` (function, line 53) `int userns_restrict_install(
                bool pin,
                struct userns_restrict_bpf...`
  - `userns_restrict_put_by_inode` (function, line 193) `int userns_restrict_put_by_inode(
                struct userns_restrict_bpf *obj,
              ...`
  - `FOREACH_ARRAY` (function, line 273) `FOREACH_ARRAY(mntid, mnt_ids, n_mount_fds)`
  - `userns_restrict_put_by_fd` (function, line 289) `int userns_restrict_put_by_fd(
                struct userns_restrict_bpf *obj,
                i...`
  - `userns_restrict_reset_by_inode` (function, line 324) `int userns_restrict_reset_by_inode(struct userns_restrict_bpf *obj, uint64_t userns_inode)`
  - `userns_restrict_setgroups_deny_by_inode` (function, line 360) `int userns_restrict_setgroups_deny_by_inode(
                struct userns_restrict_bpf *obj,
   ...`
  - `userns_restrict_setgroups_deny_by_fd` (function, line 395) `int userns_restrict_setgroups_deny_by_fd(
                struct userns_restrict_bpf *obj,
      ...`
  - `USERNS_MAX` (macro, line 21) `#define USERNS_MAX`
  - `MOUNTS_MAX` (macro, line 22) `#define MOUNTS_MAX`
  - `PROGRAM_LINK_PREFIX` (macro, line 24) `#define PROGRAM_LINK_PREFIX`
  - `MAP_LINK_PREFIX` (macro, line 25) `#define MAP_LINK_PREFIX`
- Depends on: `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/nsresourced/bpf/userns-restrict/userns-restrict-skel.h`, `src/nsresourced/userns-restrict.h`, `src/shared/bpf-dlopen.h`, `src/shared/bpf-link.h`, `src/shared/lsm-util.h`

## src/nsresourced/userns-restrict.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `userns_restrict_bpf` (struct, line 6)
  - `userns_restrict_install` (function, line 8) `int userns_restrict_install(bool pin, struct userns_restrict_bpf **ret);`
  - `userns_restrict_bpf_free` (function, line 9) `struct userns_restrict_bpf *userns_restrict_bpf_free(struct userns_restrict_bpf *obj);`
  - `userns_restrict_put_by_fd` (function, line 11) `int userns_restrict_put_by_fd(struct userns_restrict_bpf *obj, int userns_fd, bool replace, const int mount_fds[], size_t n_mount_fds);`
  - `userns_restrict_put_by_inode` (function, line 12) `int userns_restrict_put_by_inode(struct userns_restrict_bpf *obj, uint64_t userns_inode, bool replace, const int mount_fds[], size_t n_mount_fds);`
  - `userns_restrict_reset_by_inode` (function, line 14) `int userns_restrict_reset_by_inode(struct userns_restrict_bpf *obj, uint64_t userns_inode);`
  - `userns_restrict_setgroups_deny_by_fd` (function, line 16) `int userns_restrict_setgroups_deny_by_fd(struct userns_restrict_bpf *obj, int userns_fd);`
  - `userns_restrict_setgroups_deny_by_inode` (function, line 17) `int userns_restrict_setgroups_deny_by_inode(struct userns_restrict_bpf *obj, uint64_t userns_inode);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-restrict.c`
