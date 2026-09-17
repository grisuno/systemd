# Subsystem: portable

## src/portable/portable.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_match` (function, line 65) `static bool prefix_match(const char *unit, const char *prefix)`
  - `unit_match` (function, line 76) `static bool unit_match(const char *unit, char **matches)`
  - `portable_metadata_new` (function, line 98) `static PortableMetadata *portable_metadata_new(const char *name, const char *path, const char *se...`
  - `portable_metadata_unref` (function, line 127) `PortableMetadata *portable_metadata_unref(PortableMetadata *i)`
  - `compare_metadata` (function, line 139) `static int compare_metadata(PortableMetadata *const *x, PortableMetadata *const *y)`
  - `portable_metadata_hashmap_to_sorted_array` (function, line 143) `int portable_metadata_hashmap_to_sorted_array(Hashmap *unit_files, PortableMetadata ***ret)`
  - `send_one_fd_iov_with_data_fd` (function, line 164) `static int send_one_fd_iov_with_data_fd(
                int socket_fd,
                const str...`
  - `receive_portable_metadata` (function, line 186) `static int receive_portable_metadata(
                int socket_fd,
                const char *...`
  - `extract_now` (function, line 266) `static int extract_now(
                RuntimeScope scope,
                int rfd,
            ...`
  - `STRV_FOREACH` (function, line 357) `STRV_FOREACH(i, paths.search_path)`
  - `FOREACH_DIRENT` (function, line 371) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to read directory: %m"))`
  - `portable_extract_by_path` (function, line 453) `static int portable_extract_by_path(
                RuntimeScope scope,
                const ch...`
  - `extract_image_and_extensions` (function, line 785) `static int extract_image_and_extensions(
                RuntimeScope scope,
                cons...`
  - `STRV_FOREACH` (function, line 852) `STRV_FOREACH(p, extension_image_paths)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 953) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `portable_extract` (function, line 1046) `int portable_extract(
                RuntimeScope scope,
                const char *name_or_pat...`
  - `unit_file_is_active` (function, line 1113) `static int unit_file_is_active(
                sd_bus *bus,
                const char *name,
  ...`
  - `portable_changes_add` (function, line 1193) `static int portable_changes_add(
                PortableChange **changes,
                size_t...`
  - `portable_changes_add_with_prefix` (function, line 1234) `static int portable_changes_add_with_prefix(
                PortableChange **changes,
          ...`
  - `portable_changes_free` (function, line 1269) `void portable_changes_free(PortableChange *changes, size_t n_changes)`
  - `root_setting_from_image` (function, line 1282) `static const char *root_setting_from_image(ImageType type)`
  - `extension_setting_from_image` (function, line 1300) `static const char *extension_setting_from_image(ImageType type)`
  - `make_marker_text` (function, line 1315) `static int make_marker_text(const char *image_path, OrderedHashmap *extension_images, char **ret_...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1332) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `append_release_log_fields` (function, line 1350) `static int append_release_log_fields(
                char **text,
                const Portable...`
  - `install_chroot_dropin` (function, line 1416) `static int install_chroot_dropin(
                const char *image_path,
                ImageTy...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1504) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `install_profile_dropin` (function, line 1576) `static int install_profile_dropin(
                RuntimeScope scope,
                const char...`
  - `attached_path` (function, line 1640) `static const char *attached_path(const LookupPaths *paths, PortableFlags flags)`
  - `attach_unit_file` (function, line 1654) `static int attach_unit_file(
                RuntimeScope scope,
                const LookupPath...`
  - `image_target_path` (function, line 1779) `static int image_target_path(RuntimeScope scope, const char *image_path, PortableFlags flags, cha...`
  - `install_image` (function, line 1805) `static int install_image(
                RuntimeScope scope,
                const char *image_p...`
  - `install_image_and_extensions` (function, line 1914) `static int install_image_and_extensions(
                RuntimeScope scope,
                cons...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1927) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `prefix_matches_compatible` (function, line 1940) `static bool prefix_matches_compatible(char **matches, char **valid_prefixes)`
  - `log_portable_verb` (function, line 1950) `static void log_portable_verb(
                const char *verb,
                const char *mess...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1976) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `STRV_FOREACH` (function, line 1993) `STRV_FOREACH(e, extension_image_paths)`
  - `portable_attach` (function, line 2025) `int portable_attach(
                RuntimeScope scope,
                sd_bus *bus,
           ...`
  - `HASHMAP_FOREACH` (function, line 2129) `HASHMAP_FOREACH(item, unit_files)`
  - `marker_matches_images` (function, line 2165) `static bool marker_matches_images(const char *marker, const char *name_or_path, char **extension_...`
  - `test_chroot_dropin` (function, line 2233) `static int test_chroot_dropin(
                DIR *d,
                const char *where,
       ...`
  - `portable_detach` (function, line 2295) `int portable_detach(
                RuntimeScope scope,
                sd_bus *bus,
           ...`
  - `FOREACH_DIRENT` (function, line 2329) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to enumerate '%s' directory: %m", whe...`
  - `SET_FOREACH` (function, line 2394) `SET_FOREACH(item, unit_files)`
  - `FOREACH_STRING` (function, line 2405) `FOREACH_STRING(suffix, ".d/10-profile.conf", ".d/20-portable.conf")`
  - `SET_FOREACH` (function, line 2435) `SET_FOREACH(item, markers)`
  - `portable_get_state_internal` (function, line 2483) `static int portable_get_state_internal(
                RuntimeScope scope,
                sd_bu...`
  - `FOREACH_DIRENT` (function, line 2520) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to enumerate '%s' directory: %m", whe...`
  - `portable_get_state` (function, line 2563) `int portable_get_state(
                RuntimeScope scope,
                sd_bus *bus,
        ...`
  - `portable_get_profiles` (function, line 2602) `int portable_get_profiles(RuntimeScope scope, char ***ret)`
  - `PORTABLE_DROPIN_MARKER_BEGIN` (macro, line 62) `#define PORTABLE_DROPIN_MARKER_BEGIN`
  - `PORTABLE_DROPIN_MARKER_END` (macro, line 63) `#define PORTABLE_DROPIN_MARKER_END`
- Depends on: `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/iovec-util.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/unit-name.h`, `src/include/override/sched.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/portable/portable.h`, `src/shared/bus-locator.h`, `src/shared/copy.h`, `src/shared/cryptsetup-util.h`, `src/shared/data-fd-util.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/extension-util.h`, `src/shared/image-policy.h`, `src/shared/install.h`, `src/shared/libmount-util.h`, `src/shared/loop-util.h`, `src/shared/nsresource.h`, `src/shared/portable-util.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/vpick.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/portable/portable.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PortableMetadata` (struct, line 8)
  - `PortableChange` (struct, line 57)
  - `PortableFlags` (enum, line 20)
  - `PortableState` (enum, line 45)
  - `fd` (type_alias, line 7) `typedef struct PortableMetadata { int fd;`
  - `type_or_errno` (type_alias, line 56) `typedef struct PortableChange { int type_or_errno;`
  - `portable_metadata_unref` (function, line 63) `PortableMetadata *portable_metadata_unref(PortableMetadata *i);`
  - `portable_metadata_hashmap_to_sorted_array` (function, line 66) `int portable_metadata_hashmap_to_sorted_array(Hashmap *unit_files, PortableMetadata ***ret);`
  - `portable_extract` (function, line 68) `int portable_extract( RuntimeScope scope, const char *name_or_path, char **matches, char **extension_image_paths, const ImagePolicy *image_policy, PortableFlags flags, PortableMetadata **ret_os_releas`
  - `portable_attach` (function, line 81) `int portable_attach( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **matches, const char *profile, char **extension_image_paths, const ImagePolicy* image_policy, PortableFlags flags,`
  - `portable_detach` (function, line 94) `int portable_detach( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **extension_image_paths, PortableFlags flags, PortableChange **changes, size_t *n_changes, sd_bus_error *error);`
  - `portable_get_state` (function, line 104) `int portable_get_state( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **extension_image_paths, PortableFlags flags, PortableState *ret, sd_bus_error *error);`
  - `portable_get_profiles` (function, line 113) `int portable_get_profiles(RuntimeScope scope, char ***ret);`
  - `portable_changes_free` (function, line 115) `void portable_changes_free(PortableChange *changes, size_t n_changes);`
  - `PORTABLE_METADATA_IS_OS_RELEASE` (macro, line 16) `#define PORTABLE_METADATA_IS_OS_RELEASE(m)`
  - `PORTABLE_METADATA_IS_EXTENSION_RELEASE` (macro, line 17) `#define PORTABLE_METADATA_IS_EXTENSION_RELEASE(m)`
  - `PORTABLE_METADATA_IS_UNIT` (macro, line 18) `#define PORTABLE_METADATA_IS_UNIT(m)`
- Depends on: `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/portable/portable.c`, `src/portable/portablectl.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`

## src/portable/portablectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_portable_managed` (function, line 53) `static bool is_portable_managed(const char *unit)`
  - `determine_image` (function, line 57) `static int determine_image(const char *image, bool permit_non_existing, char **ret)`
  - `attach_extensions_to_message` (function, line 91) `static int attach_extensions_to_message(sd_bus_message *m, const char *method, char **extensions)`
  - `STRV_FOREACH` (function, line 105) `STRV_FOREACH(p, extensions)`
  - `extract_prefix` (function, line 127) `static int extract_prefix(const char *path, char **ret)`
  - `determine_matches` (function, line 166) `static int determine_matches(const char *image, char **l, bool allow_any, char ***ret)`
  - `acquire_bus` (function, line 218) `static int acquire_bus(sd_bus **bus)`
  - `maybe_reload` (function, line 235) `static int maybe_reload(sd_bus **bus)`
  - `get_image_metadata` (function, line 248) `static int get_image_metadata(sd_bus *bus, const char *image, char **matches, sd_bus_message **re...`
  - `verb_inspect_image` (function, line 289) `static int verb_inspect_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_changes` (function, line 506) `static int print_changes(sd_bus_message *m)`
  - `maybe_enable_disable` (function, line 549) `static int maybe_enable_disable(sd_bus *bus, const char *path, bool enable)`
  - `maybe_start_stop_restart` (function, line 595) `static int maybe_start_stop_restart(sd_bus *bus, const char *path, const char *method, BusWaitFor...`
  - `maybe_enable_start` (function, line 641) `static int maybe_enable_start(sd_bus *bus, sd_bus_message *reply)`
  - `maybe_stop_enable_restart` (function, line 689) `static int maybe_stop_enable_restart(sd_bus *bus, sd_bus_message *reply)`
  - `maybe_clean_units` (function, line 763) `static int maybe_clean_units(sd_bus *bus, char **units)`
  - `STRV_FOREACH` (function, line 771) `STRV_FOREACH(name, units)`
  - `maybe_stop_disable_clean` (function, line 799) `static int maybe_stop_disable_clean(sd_bus *bus, char *image, char *argv[])`
  - `attach_reattach_image` (function, line 880) `static int attach_reattach_image(int argc, char *argv[], const char *method)`
  - `verb_attach_image` (function, line 953) `static int verb_attach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reattach_image` (function, line 957) `static int verb_reattach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach_image` (function, line 961) `static int verb_detach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 1015) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_remove_image` (function, line 1089) `static int verb_remove_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_read_only_image` (function, line 1120) `static int verb_read_only_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_limit` (function, line 1144) `static int verb_set_limit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_is_image_attached` (function, line 1177) `static int verb_is_image_attached(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `dump_profiles` (function, line 1227) `static int dump_profiles(void)`
  - `STRV_FOREACH` (function, line 1244) `STRV_FOREACH(i, l)`
  - `help` (function, line 1252) `static int help(void)`
  - `verb_help` (function, line 1314) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1318) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1490) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/env-file.h`, `src/basic/fs-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/portable/portable.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

## src/portable/portabled-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_pool_path` (function, line 20) `static int property_get_pool_path(
                sd_bus *bus,
                const char *path,...`
  - `property_get_pool_usage` (function, line 40) `static int property_get_pool_usage(
                sd_bus *bus,
                const char *path...`
  - `property_get_pool_limit` (function, line 60) `static int property_get_pool_limit(
                sd_bus *bus,
                const char *path...`
  - `property_get_profiles` (function, line 80) `static int property_get_profiles(
                sd_bus *bus,
                const char *path,
...`
  - `method_get_image` (function, line 103) `static int method_get_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_images` (function, line 127) `static int method_list_images(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 148) `HASHMAP_FOREACH(image, images)`
  - `redirect_method_to_image` (function, line 189) `static int redirect_method_to_image(
                Manager *m,
                sd_bus_message *...`
  - `method_get_image_os_release` (function, line 209) `static int method_get_image_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_metadata` (function, line 213) `static int method_get_image_metadata(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_state` (function, line 217) `static int method_get_image_state(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_attach_image` (function, line 262) `static int method_attach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_detach_image` (function, line 266) `static int method_detach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_reattach_image` (function, line 342) `static int method_reattach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_remove_image` (function, line 346) `static int method_remove_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_mark_image_read_only` (function, line 350) `static int method_mark_image_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_image_limit` (function, line 354) `static int method_set_image_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_pool_limit` (function, line 358) `static int method_set_pool_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `reply_portable_compose_message` (function, line 530) `static int reply_portable_compose_message(sd_bus_message *reply, const PortableChange *changes, s...`
  - `reply_portable_changes` (function, line 560) `int reply_portable_changes(sd_bus_message *m, const PortableChange *changes, size_t n_changes)`
  - `reply_portable_changes_pair` (function, line 577) `int reply_portable_changes_pair(
                sd_bus_message *m,
                const Portabl...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/portable/portable.h`, `src/portable/portabled-bus.h`, `src/portable/portabled-image-bus.h`, `src/portable/portabled-image.h`, `src/portable/portabled.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`

## src/portable/portabled-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reply_portable_changes` (function, line 10) `int reply_portable_changes(sd_bus_message *m, const PortableChange *changes, size_t n_changes);`
  - `reply_portable_changes_pair` (function, line 11) `int reply_portable_changes_pair(sd_bus_message *m, const PortableChange *changes_first, size_t n_changes_first, const PortableChange *changes_second, size_t n_changes_second);`
  - `manager_vtable` (variable, line 8) `extern const sd_bus_vtable manager_vtable[];`
- Depends on: `src/portable/portabled-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`

## src/portable/portabled-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 7) `typedef struct Manager Manager;`
  - `Operation` (type_alias, line 9) `typedef struct Operation Operation;`
  - `PortableChange` (type_alias, line 10) `typedef struct PortableChange PortableChange;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/portable/portabled-bus.h`, `src/portable/portabled-image-bus.h`, `src/portable/portabled-image.h`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`

## src/portable/portabled-image-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_image_common_get_os_release` (function, line 33) `int bus_image_common_get_os_release(
                Manager *m,
                sd_bus_message *...`
  - `bus_image_method_get_os_release` (function, line 72) `static int bus_image_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `append_fd` (function, line 76) `static int append_fd(sd_bus_message *m, PortableMetadata *d)`
  - `bus_image_common_get_metadata` (function, line 99) `int bus_image_common_get_metadata(
                Manager *m,
                sd_bus_message *me...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 202) `ORDERED_HASHMAP_FOREACH(extension_release, extension_releases)`
  - `bus_image_method_get_metadata` (function, line 256) `static int bus_image_method_get_metadata(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `bus_image_method_get_state` (function, line 260) `static int bus_image_method_get_state(
                sd_bus_message *message,
                v...`
  - `bus_image_common_attach` (function, line 305) `int bus_image_common_attach(
                Manager *m,
                sd_bus_message *message,...`
  - `bus_image_method_attach` (function, line 407) `static int bus_image_method_attach(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_method_detach` (function, line 411) `static int bus_image_method_detach(
                sd_bus_message *message,
                void...`
  - `bus_image_common_remove` (function, line 485) `int bus_image_common_remove(
                Manager *m,
                sd_bus_message *message,...`
  - `bus_image_method_remove` (function, line 565) `static int bus_image_method_remove(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `normalize_portable_changes` (function, line 571) `static int normalize_portable_changes(
                const PortableChange *changes_attached,
  ...`
  - `bus_image_common_reattach` (function, line 638) `int bus_image_common_reattach(
                Manager *m,
                sd_bus_message *messag...`
  - `bus_image_method_reattach` (function, line 768) `static int bus_image_method_reattach(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_common_mark_read_only` (function, line 772) `int bus_image_common_mark_read_only(
                Manager *m,
                sd_bus_message *...`
  - `bus_image_method_mark_read_only` (function, line 813) `static int bus_image_method_mark_read_only(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_image_common_set_limit` (function, line 817) `int bus_image_common_set_limit(
                Manager *m,
                sd_bus_message *messa...`
  - `bus_image_method_set_limit` (function, line 861) `static int bus_image_method_set_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_path` (function, line 986) `int bus_image_path(Image *image, char **ret)`
  - `bus_image_acquire` (function, line 996) `int bus_image_acquire(
                Manager *m,
                sd_bus_message *message,
     ...`
  - `bus_image_object_find` (function, line 1108) `int bus_image_object_find(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_image_node_enumerator` (function, line 1149) `int bus_image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bu...`
  - `HASHMAP_FOREACH` (function, line 1165) `HASHMAP_FOREACH(image, images)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 31) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, image_type, ImageType);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/portable/portable.h`, `src/portable/portabled-bus.h`, `src/portable/portabled-image-bus.h`, `src/portable/portabled-image.h`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/systemd/sd-bus.h`

## src/portable/portabled-image-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImageAcquireMode` (enum, line 31)
  - `bus_image_common_get_os_release` (function, line 8) `int bus_image_common_get_os_release(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_get_metadata` (function, line 9) `int bus_image_common_get_metadata(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_attach` (function, line 10) `int bus_image_common_attach(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_remove` (function, line 11) `int bus_image_common_remove(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_reattach` (function, line 12) `int bus_image_common_reattach(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_mark_read_only` (function, line 13) `int bus_image_common_mark_read_only(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_set_limit` (function, line 14) `int bus_image_common_set_limit(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_path` (function, line 19) `int bus_image_path(Image *image, char **ret);`
  - `bus_image_acquire` (function, line 39) `int bus_image_acquire(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, ImageAcquireMode mode, const char *polkit_action, Image **ret, sd_bus_error *error);`
  - `bus_image_object_find` (function, line 41) `int bus_image_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `bus_image_node_enumerator` (function, line 42) `int bus_image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `image_vtable` (variable, line 16) `extern const sd_bus_vtable image_vtable[];`
  - `image_object` (variable, line 17) `extern const BusObjectImplementation image_object;`
- Depends on: `src/portable/portabled-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`

## src/portable/portabled-image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_image_cache_get` (function, line 10) `Image *manager_image_cache_get(Manager *m, const char *name_or_path)`
  - `image_cache_flush` (function, line 16) `static int image_cache_flush(sd_event_source *s, void *userdata)`
  - `manager_image_cache_initialize` (function, line 25) `static int manager_image_cache_initialize(Manager *m)`
  - `manager_image_cache_add` (function, line 52) `int manager_image_cache_add(Manager *m, Image *image)`
  - `manager_image_cache_discover` (function, line 88) `int manager_image_cache_discover(Manager *m, Hashmap **ret_images, sd_bus_error *error)`
- Depends on: `src/basic/hashmap.h`, `src/portable/portabled-image.h`, `src/portable/portabled.h`, `src/shared/discover-image.h`, `src/systemd/sd-event.h`

## src/portable/portabled-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_image_cache_get` (function, line 6) `Image *manager_image_cache_get(Manager *m, const char *name_or_path);`
  - `manager_image_cache_add` (function, line 8) `int manager_image_cache_add(Manager *m, Image *image);`
  - `manager_image_cache_discover` (function, line 10) `int manager_image_cache_discover(Manager *m, Hashmap **ret_images, sd_bus_error *error);`
- Depends on: `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-image.c`

## src/portable/portabled-operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `operation_done` (function, line 18) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 78) `int operation_new(Manager *manager, PidRef *child, sd_bus_message *message, int errno_fd, Operati...`
  - `operation_free` (function, line 117) `Operation *operation_free(Operation *o)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/portable/portabled-operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 10)
  - `operation_new` (function, line 21) `int operation_new(Manager *manager, PidRef *child, sd_bus_message *message, int errno_fd, Operation **ret);`
  - `operation_free` (function, line 22) `Operation *operation_free(Operation *o);`
  - `OPERATIONS_MAX` (macro, line 8) `#define OPERATIONS_MAX`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-image-bus.c`, `src/portable/portabled-operation.c`

## src/portable/portabled.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 26) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_unref` (function, line 66) `static Manager* manager_unref(Manager *m)`
  - `manager_connect_bus` (function, line 83) `static int manager_connect_bus(Manager *m)`
  - `manager_startup` (function, line 122) `static int manager_startup(Manager *m)`
  - `check_idle` (function, line 134) `static bool check_idle(void *userdata)`
  - `run` (function, line 141) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/portable/portabled.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/portable/portabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)
  - `manager_object` (variable, line 24) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/basic/list.h`, `src/basic/runtime-scope.h`, `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-image.c`, `src/portable/portabled-operation.c`, `src/portable/portabled.c`
