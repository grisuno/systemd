# Subsystem: nsresourced

## src/nsresourced/nsresourced-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_worker_exit` (function, line 43) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 67) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_deferred_start_worker` (function, line 76) `static int on_deferred_start_worker(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_new` (function, line 87) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 132) `Manager* manager_free(Manager *m)`
  - `manager_current_workers` (function, line 156) `static size_t manager_current_workers(Manager *m)`
  - `start_one_worker` (function, line 162) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 262) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_release_userns_bpf` (function, line 312) `static void manager_release_userns_bpf(Manager *m, uint64_t inode)`
  - `manager_release_userns_fds` (function, line 329) `static void manager_release_userns_fds(Manager *m, uint64_t inode)`
  - `manager_release_userns_by_inode` (function, line 342) `static void manager_release_userns_by_inode(Manager *m, uint64_t inode)`
  - `manager_scan_registry` (function, line 390) `static int manager_scan_registry(Manager *m, Set **registry_inodes)`
  - `manager_make_listen_socket` (function, line 440) `static int manager_make_listen_socket(Manager *m)`
  - `manager_scan_listen_fds` (function, line 476) `static int manager_scan_listen_fds(Manager *m, Set **fdstore_inodes)`
  - `ringbuf_event` (function, line 533) `static int ringbuf_event(void *userdata, void *data, size_t size)`
  - `on_ringbuf_io` (function, line 554) `static int on_ringbuf_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_setup_bpf` (function, line 565) `static int manager_setup_bpf(Manager *m)`
  - `manager_setup_bpf` (function, line 605) `static int manager_setup_bpf(Manager *m)`
  - `manager_startup` (function, line 610) `int manager_startup(Manager *m)`
  - `SET_FOREACH` (function, line 637) `SET_FOREACH(p, fdstore_inodes)`
  - `LISTEN_TIMEOUT_USEC` (macro, line 39)

## src/nsresourced/nsresourced-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `NSRESOURCE_WORKERS_MIN` (macro, line 6)
  - `NSRESOURCE_WORKERS_MAX` (macro, line 8)

## src/nsresourced/nsresourced.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 12) `static int run(int argc, char *argv[])`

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
  - `build_user_json` (function, line 94) `static int build_user_json(UserNamespaceInfo *userns_info, uid_t offset, sd_json_variant **ret)`
  - `vl_method_get_user_record` (function, line 128) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 225) `static int build_group_json(UserNamespaceInfo *userns_info, gid_t offset, sd_json_variant **ret)`
  - `vl_method_get_group_record` (function, line 255) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 352) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `uid_is_available` (function, line 376) `static int uid_is_available(int registry_dir_fd, uid_t candidate, int parent_userns_fd)`
  - `name_is_available` (function, line 466) `static int name_is_available(
                int registry_dir_fd,
                const char *name)`
  - `allocate_one` (function, line 503) `static int allocate_one(
                int registry_dir_fd,
                const char *name,
 ...`
  - `allocate_now` (function, line 602) `static int allocate_now(
                int registry_dir_fd,
                int userns_fd,
    ...`
  - `FOREACH_ARRAY` (function, line 672) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `write_userns_mappings` (function, line 695) `static int write_userns_mappings(PidRef *pidref, const char *uidmap, const char *gidmap)`
  - `write_userns` (function, line 716) `static int write_userns(
                int userns_fd,
                int parent_userns_fd,
   ...`
  - `FOREACH_ARRAY` (function, line 803) `FOREACH_ARRAY(delegate, userns_info->delegates, userns_info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 871) `FOREACH_ARRAY(delegate, userns_info->delegates, userns_info->n_delegates)`
  - `test_userns_api_support` (function, line 938) `static int test_userns_api_support(sd_varlink *link)`
  - `hash_name` (function, line 957) `static char* hash_name(sd_varlink *link, const char *name)`
  - `shorten_name` (function, line 991) `static char *shorten_name(const char *name)`
  - `validate_name` (function, line 1005) `static int validate_name(sd_varlink *link, const char *name, bool mangle, char **ret)`
  - `validate_target_and_size` (function, line 1082) `static int validate_target_and_size(sd_varlink *link, uid_t target, uint32_t size, AllocateUserRa...`
  - `validate_userns` (function, line 1103) `static int validate_userns(sd_varlink *link, int userns_fd)`
  - `validate_userns_is_empty` (function, line 1145) `static int validate_userns_is_empty(sd_varlink *link, int userns_fd)`
  - `vl_method_allocate_user_range` (function, line 1181) `static int vl_method_allocate_user_range(sd_varlink *link, sd_json_variant *parameters, sd_varlin...`
  - `FOREACH_ARRAY` (function, line 1334) `FOREACH_ARRAY(delegate, userns_info->delegates, p.delegate_container_ranges)`
  - `validate_userns_is_safe` (function, line 1405) `static int validate_userns_is_safe(sd_varlink *link, int userns_fd)`
  - `vl_method_register_user_namespace` (function, line 1471) `static int vl_method_register_user_namespace(sd_varlink *link, sd_json_variant *parameters, sd_va...`
  - `vl_method_add_mount_to_user_namespace` (function, line 1614) `static int vl_method_add_mount_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, s...`
  - `validate_cgroup` (function, line 1742) `static int validate_cgroup(sd_varlink *link, int fd, uint64_t *ret_cgroup_id)`
  - `vl_method_add_cgroup_to_user_namespace` (function, line 1775) `static int vl_method_add_cgroup_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, ...`
  - `FOREACH_STRING` (function, line 1891) `FOREACH_STRING(attr, "cgroup.procs", "cgroup.subtree_control", "cgroup.threads")`
  - `hash_ifname_id` (function, line 1902) `static uint64_t hash_ifname_id(UserNamespaceInfo *userns_info, const char *ifname)`
  - `siphash24_init` (function, line 1907) `siphash24_init(&state, (const uint8_t[])`
  - `hash_ether_addr` (function, line 1915) `static void hash_ether_addr(UserNamespaceInfo *userns_info, const char *ifname, uint64_t n, struc...`
  - `siphash24_init` (function, line 1922) `siphash24_init(&state, (const uint8_t[])`
  - `create_veth` (function, line 1938) `static int create_veth(
                int netns_fd,
                const char *ifname_host,
  ...`
  - `create_tap` (function, line 2023) `static int create_tap(
                int userns_fd,
                const char *ifname_host,
  ...`
  - `validate_netns` (function, line 2082) `static int validate_netns(sd_varlink *link, int userns_fd, int netns_fd)`
  - `vl_method_add_netif_to_user_namespace` (function, line 2145) `static int vl_method_add_netif_to_user_namespace(sd_varlink *link, sd_json_variant *parameters, s...`
  - `process_connection` (function, line 2339) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `context_free` (function, line 2374) `static void context_free(Context *c)`
  - `run` (function, line 2381) `static int run(int argc, char *argv[])`
  - `ITERATIONS_MAX` (macro, line 58)
  - `RUNTIME_MAX_USEC` (macro, line 60)
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 61)
  - `LISTEN_IDLE_USEC` (macro, line 62)
  - `USERNS_PER_UID` (macro, line 63)

## src/nsresourced/test-userns-restrict.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_tmpfs_fsmount` (function, line 21) `static int make_tmpfs_fsmount(void)`
  - `intro` (function, line 35) `static int intro(void)`
  - `TEST` (function, line 48) `TEST(userns_restrict)`
  - `write_child_mappings` (function, line 151) `static void write_child_mappings(PidRef *child, int parent_userns_fd)`
  - `TEST` (function, line 173) `TEST(setgroups_deny)`

## src/nsresourced/userns-registry.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `userns_registry_open_fd` (function, line 26) `int userns_registry_open_fd(void)`
  - `userns_registry_lock` (function, line 41) `int userns_registry_lock(int dir_fd)`
  - `delegated_userns_info_done` (function, line 59) `void delegated_userns_info_done(DelegatedUserNamespaceInfo *info)`
  - `delegated_userns_info_done_many` (function, line 67) `void delegated_userns_info_done_many(DelegatedUserNamespaceInfo infos[], size_t n)`
  - `userns_info_new` (function, line 76) `UserNamespaceInfo* userns_info_new(void)`
  - `userns_info_free` (function, line 92) `UserNamespaceInfo *userns_info_free(UserNamespaceInfo *userns)`
  - `dispatch_cgroups_array` (function, line 106) `static int dispatch_cgroups_array(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 126) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `FOREACH_ARRAY` (function, line 131) `FOREACH_ARRAY(cg, cgroups, n_cgroups)
                        if (*cg == sd_json_variant_unsigned...`
  - `dispatch_delegates_array` (function, line 150) `static int dispatch_delegates_array(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 178) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_ancestor_userns_array` (function, line 208) `static int dispatch_ancestor_userns_array(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 228) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `userns_registry_load` (function, line 244) `static int userns_registry_load(int dir_fd, const char *fn, UserNamespaceInfo **ret)`
  - `userns_registry_uid_exists` (function, line 320) `int userns_registry_uid_exists(int dir_fd, uid_t start)`
  - `userns_registry_gid_exists` (function, line 340) `int userns_registry_gid_exists(int dir_fd, gid_t start)`
  - `userns_registry_name_exists` (function, line 360) `int userns_registry_name_exists(int dir_fd, const char *name)`
  - `userns_registry_inode_exists` (function, line 378) `int userns_registry_inode_exists(int dir_fd, uint64_t inode)`
  - `userns_registry_load_by_start_uid` (function, line 395) `int userns_registry_load_by_start_uid(int dir_fd, uid_t start, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_start_gid` (function, line 428) `int userns_registry_load_by_start_gid(int dir_fd, gid_t start, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_userns_inode` (function, line 461) `int userns_registry_load_by_userns_inode(int dir_fd, uint64_t inode, UserNamespaceInfo **ret)`
  - `userns_registry_load_by_name` (function, line 494) `int userns_registry_load_by_name(int dir_fd, const char *name, UserNamespaceInfo **ret)`
  - `userns_registry_store` (function, line 530) `int userns_registry_store(int dir_fd, UserNamespaceInfo *info)`
  - `FOREACH_ARRAY` (function, line 551) `FOREACH_ARRAY(cg, info->cgroups, info->n_cgroups)`
  - `FOREACH_ARRAY` (function, line 560) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 661) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `FOREACH_ARRAY` (function, line 678) `FOREACH_ARRAY(ancestor_userns, existing.ancestor_userns, existing.n_ancestor_userns)`
  - `FOREACH_ARRAY` (function, line 753) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `userns_registry_remove` (function, line 765) `int userns_registry_remove(int dir_fd, UserNamespaceInfo *info)`
  - `FOREACH_ARRAY` (function, line 836) `FOREACH_ARRAY(delegate, info->delegates, info->n_delegates)`
  - `userns_info_has_cgroup` (function, line 914) `bool userns_info_has_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id)`
  - `userns_info_add_cgroup` (function, line 924) `int userns_info_add_cgroup(UserNamespaceInfo *userns, uint64_t cgroup_id)`
  - `userns_destroy_cgroup` (function, line 937) `static int userns_destroy_cgroup(uint64_t cgroup_id)`
  - `userns_info_remove_cgroups` (function, line 987) `int userns_info_remove_cgroups(UserNamespaceInfo *userns)`
  - `userns_info_add_netif` (function, line 1001) `int userns_info_add_netif(UserNamespaceInfo *userns, const char *netif)`
  - `userns_destroy_netif` (function, line 1017) `static int userns_destroy_netif(sd_netlink **rtnl, const char *name)`
  - `userns_info_remove_netifs` (function, line 1049) `int userns_info_remove_netifs(UserNamespaceInfo *userns)`
  - `userns_name_is_valid` (function, line 1062) `bool userns_name_is_valid(const char *name)`
  - `userns_registry_per_uid` (function, line 1083) `int userns_registry_per_uid(int dir_fd, uid_t owner)`
  - `FOREACH_ARRAY` (function, line 1107) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `userns_registry_delegation_uid_exists` (function, line 1125) `int userns_registry_delegation_uid_exists(int dir_fd, uid_t start)`
  - `userns_registry_delegation_gid_exists` (function, line 1145) `int userns_registry_delegation_gid_exists(int dir_fd, gid_t start)`
  - `userns_registry_load_delegation` (function, line 1165) `static int userns_registry_load_delegation(int dir_fd, const char *filename, DelegatedUserNamespa...`
  - `userns_registry_load_delegation_by_uid` (function, line 1209) `int userns_registry_load_delegation_by_uid(int dir_fd, uid_t start, DelegatedUserNamespaceInfo *ret)`
  - `userns_registry_load_delegation_by_gid` (function, line 1233) `int userns_registry_load_delegation_by_gid(int dir_fd, gid_t start, DelegatedUserNamespaceInfo *ret)`

## src/nsresourced/userns-registry.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DelegatedUserNamespaceInfo` (struct, line 10)
  - `UserNamespaceInfo` (struct, line 29)
  - `USER_NAMESPACE_CGROUPS_DELEGATE_MAX` (macro, line 5)
  - `USER_NAMESPACE_NETIFS_DELEGATE_MAX` (macro, line 7)
  - `USER_NAMESPACE_DELEGATIONS_MAX` (macro, line 8)
  - `DELEGATED_USER_NAMESPACE_INFO_NULL` (macro, line 20)

## src/nsresourced/userns-restrict.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `userns_restrict_bpf_free` (function, line 26) `struct userns_restrict_bpf *userns_restrict_bpf_free(struct userns_restrict_bpf *obj)`
  - `make_inner_hash_map` (function, line 36) `static int make_inner_hash_map(void)`
  - `userns_restrict_install` (function, line 52) `int userns_restrict_install(
                bool pin,
                struct userns_restrict_bpf...`
  - `userns_restrict_put_by_inode` (function, line 192) `int userns_restrict_put_by_inode(
                struct userns_restrict_bpf *obj,
              ...`
  - `FOREACH_ARRAY` (function, line 272) `FOREACH_ARRAY(mntid, mnt_ids, n_mount_fds)`
  - `userns_restrict_put_by_fd` (function, line 288) `int userns_restrict_put_by_fd(
                struct userns_restrict_bpf *obj,
                i...`
  - `userns_restrict_reset_by_inode` (function, line 323) `int userns_restrict_reset_by_inode(struct userns_restrict_bpf *obj, uint64_t userns_inode)`
  - `userns_restrict_setgroups_deny_by_inode` (function, line 359) `int userns_restrict_setgroups_deny_by_inode(
                struct userns_restrict_bpf *obj,
   ...`
  - `userns_restrict_setgroups_deny_by_fd` (function, line 394) `int userns_restrict_setgroups_deny_by_fd(
                struct userns_restrict_bpf *obj,
      ...`
  - `USERNS_MAX` (macro, line 20)
  - `MOUNTS_MAX` (macro, line 22)
  - `PROGRAM_LINK_PREFIX` (macro, line 23)
  - `MAP_LINK_PREFIX` (macro, line 25)

## src/nsresourced/userns-restrict.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `userns_restrict_bpf` (struct, line 6)
