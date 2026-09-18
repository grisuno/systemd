# Subsystem: mountfsd

## src/mountfsd/mountfsd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_current_workers` (function, line 31) `static size_t manager_current_workers(Manager *m)`
  - `on_worker_exit` (function, line 37) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 61) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_new` (function, line 68) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 112) `Manager* manager_free(Manager *m)`
  - `start_one_worker` (function, line 126) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 214) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_startup` (function, line 246) `int manager_startup(Manager *m)`
  - `LISTEN_TIMEOUT_USEC` (macro, line 27) `#define LISTEN_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/mountfsd/mountfsd-manager.h`, `src/shared/common-signal.h`, `src/systemd/sd-daemon.h`

## src/mountfsd/mountfsd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `manager_new` (function, line 21) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 22) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 25) `int manager_startup(Manager *m);`
  - `MOUNTFS_WORKERS_MIN` (macro, line 7) `#define MOUNTFS_WORKERS_MIN`
  - `MOUNTFS_WORKERS_MAX` (macro, line 8) `#define MOUNTFS_WORKERS_MAX`
- Depends on: `src/basic/ratelimit.h`, `src/shared/shared-forward.h`
- Imported by: `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountfsd.c`

## src/mountfsd/mountfsd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 12) `static int run(int argc, char *argv[])`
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
  - `json_dispatch_image_options` (function, line 67) `static int json_dispatch_image_options(const char *name, sd_json_variant *variant, sd_json_dispat...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 82) `JSON_VARIANT_OBJECT_FOREACH(k, e, variant)`
  - `json_dispatch_image_policy` (function, line 106) `static int json_dispatch_image_policy(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `mount_image_parameters_done` (function, line 145) `static void mount_image_parameters_done(MountImageParameters *p)`
  - `validate_image_fd` (function, line 155) `static int validate_image_fd(int fd, MountImageParameters *p)`
  - `verify_trusted_image_fd_by_path` (function, line 192) `static int verify_trusted_image_fd_by_path(int fd)`
  - `NULSTR_FOREACH` (function, line 227) `NULSTR_FOREACH(s, image_search_path[c])`
  - `determine_image_policy` (function, line 268) `static int determine_image_policy(
                int image_fd,
                bool trusted,
  ...`
  - `validate_userns` (function, line 302) `static int validate_userns(sd_varlink *link, int *userns_fd)`
  - `mount_options_to_polkit_details` (function, line 333) `static int mount_options_to_polkit_details(const MountOptions *options, char **ret_mount_options_...`
  - `vl_method_mount_image` (function, line 368) `static int vl_method_mount_image(
                sd_varlink *link,
                sd_json_varia...`
  - `default_mount_map_mode` (function, line 821) `static MountMapMode default_mount_map_mode(DirectoryOwnership ownership)`
  - `validate_directory_fd` (function, line 843) `static DirectoryOwnership validate_directory_fd(
                int fd,
                const ch...`
  - `open_tree_try_drop_idmap_harder` (function, line 980) `static int open_tree_try_drop_idmap_harder(sd_varlink *link, int directory_fd, const char *direct...`
  - `vl_method_mount_directory` (function, line 1073) `static int vl_method_mount_directory(
                sd_varlink *link,
                sd_json_v...`
  - `vl_method_make_directory` (function, line 1327) `static int vl_method_make_directory(
                sd_varlink *link,
                sd_json_va...`
  - `process_connection` (function, line 1453) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `run` (function, line 1485) `static int run(int argc, char *argv[])`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 841) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_mount_directory_mode, MountMapMode, mount_map_mode_from_string);`
  - `ITERATIONS_MAX` (macro, line 53) `#define ITERATIONS_MAX`
  - `RUNTIME_MAX_USEC` (macro, line 54) `#define RUNTIME_MAX_USEC`
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 55) `#define PRESSURE_SLEEP_TIME_USEC`
  - `LISTEN_IDLE_USEC` (macro, line 56) `#define LISTEN_IDLE_USEC`
- Depends on: `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memory-util.h`, `src/basic/namespace-util.h`, `src/basic/nulstr-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/nsresource.h`, `src/shared/varlink-io.systemd.MountFileSystem.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`
