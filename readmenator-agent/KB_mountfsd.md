# Subsystem: mountfsd

## src/mountfsd/mountfsd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_current_workers` (function, line 30) `static size_t manager_current_workers(Manager *m)`
  - `on_worker_exit` (function, line 36) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 60) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_new` (function, line 67) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 111) `Manager* manager_free(Manager *m)`
  - `start_one_worker` (function, line 125) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 213) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_startup` (function, line 245) `int manager_startup(Manager *m)`
  - `assert` (function, line 32) `assert(m);`
  - `set_size` (function, line 33) `return set_size(m->workers_fixed) + set_size(m->workers_dynamic);`
  - `assert_se` (function, line 41) `assert_se(!set_remove(m->workers_dynamic, s) != !set_remove(m->workers_fixed, s));`
  - `sd_event_source_disable_unref` (function, line 43) `sd_event_source_disable_unref(s);`
  - `log_warning` (function, line 48) `else log_warning("Worker " PID_FMT " died with a failure exit status %i, ignoring.", si->si_pid, si->si_status);`
  - `set_free` (function, line 115) `set_free(m->workers_fixed);`
  - `sd_event_unref` (function, line 120) `sd_event_unref(m->event);`
  - `mfree` (function, line 122) `return mfree(m);`
  - `log_error_errno` (function, line 150) `log_error_errno(r, "Failed to turn off O_CLOEXEC for fd 3: %m");`
  - `_exit` (function, line 151) `_exit(EXIT_FAILURE);`
  - `safe_close` (function, line 158) `safe_close(m->listen_fd);`
  - `TAKE_PTR` (function, line 208) `TAKE_PTR(source);`
  - `log_debug` (function, line 223) `log_debug("%zu workers running.", n);`
  - `sd_event_exit` (function, line 231) `sd_event_exit(m->event, EXIT_FAILURE);`
  - `WITH_UMASK` (function, line 270) `WITH_UMASK(0000) if (bind(m->listen_fd, &sockaddr.sa, sockaddr_un_len(&sockaddr.un)) < 0) return log_error_errno(errno, "Failed to bind socket: %m");`
  - `LISTEN_TIMEOUT_USEC` (macro, line 26) `#define LISTEN_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/mountfsd/mountfsd-manager.h`, `src/shared/common-signal.h`, `src/systemd/sd-daemon.h`

## src/mountfsd/mountfsd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `manager_new` (function, line 20) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 22) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 24) `int manager_startup(Manager *m);`
  - `MOUNTFS_WORKERS_MIN` (macro, line 6) `#define MOUNTFS_WORKERS_MIN`
  - `MOUNTFS_WORKERS_MAX` (macro, line 8) `#define MOUNTFS_WORKERS_MAX`
- Depends on: `src/basic/ratelimit.h`, `src/shared/shared-forward.h`
- Imported by: `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountfsd.c`

## src/mountfsd/mountfsd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 16) `log_setup();`
  - `umask` (function, line 18) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 40) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/mountfsd/mountfsd-manager.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`

## src/mountfsd/mountwork.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountImageParameters` (struct, line 130)
  - `MountDirectoryParameters` (struct, line 804)
  - `MakeDirectoryParameters` (struct, line 1321)
  - `MountMapMode` (enum, line 786)
  - `DirectoryOwnership` (enum, line 811)
  - `image_fd_idx` (type_alias, line 129) `typedef struct MountImageParameters { unsigned image_fd_idx;`
  - `mode` (type_alias, line 803) `typedef struct MountDirectoryParameters { MountMapMode mode;`
  - `parent_fd_idx` (type_alias, line 1320) `typedef struct MakeDirectoryParameters { unsigned parent_fd_idx;`
  - `json_dispatch_image_options` (function, line 66) `static int json_dispatch_image_options(const char *name, sd_json_variant *variant, sd_json_dispat...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 82) `JSON_VARIANT_OBJECT_FOREACH(k, e, variant)`
  - `json_dispatch_image_policy` (function, line 105) `static int json_dispatch_image_policy(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `mount_image_parameters_done` (function, line 144) `static void mount_image_parameters_done(MountImageParameters *p)`
  - `validate_image_fd` (function, line 154) `static int validate_image_fd(int fd, MountImageParameters *p)`
  - `verify_trusted_image_fd_by_path` (function, line 191) `static int verify_trusted_image_fd_by_path(int fd)`
  - `NULSTR_FOREACH` (function, line 227) `NULSTR_FOREACH(s, image_search_path[c])`
  - `determine_image_policy` (function, line 267) `static int determine_image_policy(
                int image_fd,
                bool trusted,
  ...`
  - `validate_userns` (function, line 301) `static int validate_userns(sd_varlink *link, int *userns_fd)`
  - `mount_options_to_polkit_details` (function, line 332) `static int mount_options_to_polkit_details(const MountOptions *options, char **ret_mount_options_...`
  - `vl_method_mount_image` (function, line 367) `static int vl_method_mount_image(
                sd_varlink *link,
                sd_json_varia...`
  - `default_mount_map_mode` (function, line 820) `static MountMapMode default_mount_map_mode(DirectoryOwnership ownership)`
  - `validate_directory_fd` (function, line 842) `static DirectoryOwnership validate_directory_fd(
                int fd,
                const ch...`
  - `open_tree_try_drop_idmap_harder` (function, line 979) `static int open_tree_try_drop_idmap_harder(sd_varlink *link, int directory_fd, const char *direct...`
  - `vl_method_mount_directory` (function, line 1072) `static int vl_method_mount_directory(
                sd_varlink *link,
                sd_json_v...`
  - `vl_method_make_directory` (function, line 1326) `static int vl_method_make_directory(
                sd_varlink *link,
                sd_json_va...`
  - `process_connection` (function, line 1452) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `run` (function, line 1484) `static int run(int argc, char *argv[])`
  - `mount_options_free_all` (function, line 100) `mount_options_free_all(*p);`
  - `assert` (function, line 110) `assert(p);`
  - `image_policy_free` (function, line 124) `image_policy_free(*p);`
  - `iovec_done` (function, line 150) `iovec_done(&p->verity_root_hash);`
  - `log_debug` (function, line 200) `log_debug("Trusted directory mechanism disabled at compile time.");`
  - `log_debug_errno` (function, line 204) `log_debug_errno(r, "Failed to parse $SYSTEMD_MOUNTFSD_TRUSTED_DIRECTORIES environment variable, not trusting any image.");`
  - `log_warning_errno` (function, line 237) `log_warning_errno(r, "Failed to resolve search path '%s', ignoring: %m", s);`
  - `image_policy_intersect` (function, line 298) `return image_policy_intersect(default_policy, client_policy, ret);`
  - `partition_designator_to_string` (function, line 358) `partition_designator_to_string(i), escaped);`
  - `sd_json_variant_sensitive` (function, line 411) `sd_json_variant_sensitive(parameters);`
  - `varlink_has_polkit_action` (function, line 550) `varlink_has_polkit_action(link, polkit_untrusted_action, polkit_details, polkit_registry);`
  - `sd_varlink_error` (function, line 613) `return sd_varlink_error(link, "io.systemd.MountFileSystem.DeniedByImagePolicy", NULL);`
  - `TAKE_FD` (function, line 744) `TAKE_FD(pp->fsmount_fd);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 757) `SD_JSON_BUILD_PAIR_STRING("designator", partition_designator_to_string(d)), SD_JSON_BUILD_PAIR_BOOLEAN("writable", pp->rw), SD_JSON_BUILD_PAIR_BOOLEAN("growFileSystem", pp->growfs), SD_JSON_BUILD_PAIR`
  - `loop_device_relinquish` (function, line 772) `loop_device_relinquish(loop);`
  - `sd_varlink_replybo` (function, line 774) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_VARIANT("partitions", aj), SD_JSON_BUILD_PAIR_BOOLEAN("singleFileSystem", di->single_file_system), SD_JSON_BUILD_PAIR_STRING("imagePolicy", ps), SD_`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 801) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(mount_map_mode, MountMapMode);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 840) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_mount_directory_mode, MountMapMode, mount_map_mode_from_string);`
  - `close_and_replace` (function, line 970) `close_and_replace(parent_fd, new_parent_fd);`
  - `report_errno_and_exit` (function, line 1043) `report_errno_and_exit(errno_pipe_fd[1], mount_fd);`
  - `_exit` (function, line 1051) `_exit(EXIT_SUCCESS);`
  - `assert_not_reached` (function, line 1285) `default: assert_not_reached();`
  - `log_setup` (function, line 1492) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1604) `DEFINE_MAIN_FUNCTION(run);`
  - `ITERATIONS_MAX` (macro, line 52) `#define ITERATIONS_MAX`
  - `RUNTIME_MAX_USEC` (macro, line 54) `#define RUNTIME_MAX_USEC`
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 55) `#define PRESSURE_SLEEP_TIME_USEC`
  - `LISTEN_IDLE_USEC` (macro, line 56) `#define LISTEN_IDLE_USEC`
- Depends on: `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memory-util.h`, `src/basic/namespace-util.h`, `src/basic/nulstr-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/nsresource.h`, `src/shared/varlink-io.systemd.MountFileSystem.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`
