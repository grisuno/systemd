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
  - `LISTEN_TIMEOUT_USEC` (macro, line 26)

## src/mountfsd/mountfsd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `MOUNTFS_WORKERS_MIN` (macro, line 6)
  - `MOUNTFS_WORKERS_MAX` (macro, line 8)

## src/mountfsd/mountfsd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char *argv[])`

## src/mountfsd/mountwork.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountImageParameters` (struct, line 130)
  - `MountDirectoryParameters` (struct, line 804)
  - `MakeDirectoryParameters` (struct, line 1321)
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
  - `ITERATIONS_MAX` (macro, line 52)
  - `RUNTIME_MAX_USEC` (macro, line 54)
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 55)
  - `LISTEN_IDLE_USEC` (macro, line 56)
