# Subsystem: portable

## src/portable/portable.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_match` (function, line 64) `static bool prefix_match(const char *unit, const char *prefix)`
  - `unit_match` (function, line 75) `static bool unit_match(const char *unit, char **matches)`
  - `portable_metadata_new` (function, line 97) `static PortableMetadata *portable_metadata_new(const char *name, const char *path, const char *se...`
  - `portable_metadata_unref` (function, line 126) `PortableMetadata *portable_metadata_unref(PortableMetadata *i)`
  - `compare_metadata` (function, line 138) `static int compare_metadata(PortableMetadata *const *x, PortableMetadata *const *y)`
  - `portable_metadata_hashmap_to_sorted_array` (function, line 142) `int portable_metadata_hashmap_to_sorted_array(Hashmap *unit_files, PortableMetadata ***ret)`
  - `send_one_fd_iov_with_data_fd` (function, line 163) `static int send_one_fd_iov_with_data_fd(
                int socket_fd,
                const str...`
  - `receive_portable_metadata` (function, line 185) `static int receive_portable_metadata(
                int socket_fd,
                const char *...`
  - `extract_now` (function, line 265) `static int extract_now(
                RuntimeScope scope,
                int rfd,
            ...`
  - `STRV_FOREACH` (function, line 356) `STRV_FOREACH(i, paths.search_path)`
  - `FOREACH_DIRENT` (function, line 370) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to read directory: %m"))`
  - `portable_extract_by_path` (function, line 452) `static int portable_extract_by_path(
                RuntimeScope scope,
                const ch...`
  - `extract_image_and_extensions` (function, line 784) `static int extract_image_and_extensions(
                RuntimeScope scope,
                cons...`
  - `STRV_FOREACH` (function, line 851) `STRV_FOREACH(p, extension_image_paths)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 952) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `portable_extract` (function, line 1045) `int portable_extract(
                RuntimeScope scope,
                const char *name_or_pat...`
  - `unit_file_is_active` (function, line 1112) `static int unit_file_is_active(
                sd_bus *bus,
                const char *name,
  ...`
  - `portable_changes_add` (function, line 1192) `static int portable_changes_add(
                PortableChange **changes,
                size_t...`
  - `portable_changes_add_with_prefix` (function, line 1233) `static int portable_changes_add_with_prefix(
                PortableChange **changes,
          ...`
  - `portable_changes_free` (function, line 1268) `void portable_changes_free(PortableChange *changes, size_t n_changes)`
  - `root_setting_from_image` (function, line 1281) `static const char *root_setting_from_image(ImageType type)`
  - `extension_setting_from_image` (function, line 1299) `static const char *extension_setting_from_image(ImageType type)`
  - `make_marker_text` (function, line 1314) `static int make_marker_text(const char *image_path, OrderedHashmap *extension_images, char **ret_...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1331) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `append_release_log_fields` (function, line 1349) `static int append_release_log_fields(
                char **text,
                const Portable...`
  - `install_chroot_dropin` (function, line 1415) `static int install_chroot_dropin(
                const char *image_path,
                ImageTy...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1503) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `install_profile_dropin` (function, line 1575) `static int install_profile_dropin(
                RuntimeScope scope,
                const char...`
  - `attached_path` (function, line 1639) `static const char *attached_path(const LookupPaths *paths, PortableFlags flags)`
  - `attach_unit_file` (function, line 1653) `static int attach_unit_file(
                RuntimeScope scope,
                const LookupPath...`
  - `image_target_path` (function, line 1778) `static int image_target_path(RuntimeScope scope, const char *image_path, PortableFlags flags, cha...`
  - `install_image` (function, line 1804) `static int install_image(
                RuntimeScope scope,
                const char *image_p...`
  - `install_image_and_extensions` (function, line 1913) `static int install_image_and_extensions(
                RuntimeScope scope,
                cons...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1926) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `prefix_matches_compatible` (function, line 1939) `static bool prefix_matches_compatible(char **matches, char **valid_prefixes)`
  - `log_portable_verb` (function, line 1949) `static void log_portable_verb(
                const char *verb,
                const char *mess...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1975) `ORDERED_HASHMAP_FOREACH(ext, extension_images)`
  - `STRV_FOREACH` (function, line 1992) `STRV_FOREACH(e, extension_image_paths)`
  - `portable_attach` (function, line 2024) `int portable_attach(
                RuntimeScope scope,
                sd_bus *bus,
           ...`
  - `HASHMAP_FOREACH` (function, line 2128) `HASHMAP_FOREACH(item, unit_files)`
  - `marker_matches_images` (function, line 2164) `static bool marker_matches_images(const char *marker, const char *name_or_path, char **extension_...`
  - `test_chroot_dropin` (function, line 2232) `static int test_chroot_dropin(
                DIR *d,
                const char *where,
       ...`
  - `portable_detach` (function, line 2294) `int portable_detach(
                RuntimeScope scope,
                sd_bus *bus,
           ...`
  - `FOREACH_DIRENT` (function, line 2328) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to enumerate '%s' directory: %m", whe...`
  - `SET_FOREACH` (function, line 2393) `SET_FOREACH(item, unit_files)`
  - `FOREACH_STRING` (function, line 2404) `FOREACH_STRING(suffix, ".d/10-profile.conf", ".d/20-portable.conf")`
  - `SET_FOREACH` (function, line 2435) `SET_FOREACH(item, markers)`
  - `portable_get_state_internal` (function, line 2482) `static int portable_get_state_internal(
                RuntimeScope scope,
                sd_bu...`
  - `FOREACH_DIRENT` (function, line 2519) `FOREACH_DIRENT(de, d, return log_debug_errno(errno, "Failed to enumerate '%s' directory: %m", whe...`
  - `portable_get_state` (function, line 2562) `int portable_get_state(
                RuntimeScope scope,
                sd_bus *bus,
        ...`
  - `portable_get_profiles` (function, line 2601) `int portable_get_profiles(RuntimeScope scope, char ***ret)`
  - `PORTABLE_DROPIN_MARKER_BEGIN` (macro, line 62)
  - `PORTABLE_DROPIN_MARKER_END` (macro, line 63)

## src/portable/portable.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PortableMetadata` (struct, line 8)
  - `PortableChange` (struct, line 57)
  - `PORTABLE_METADATA_IS_OS_RELEASE` (macro, line 15)
  - `PORTABLE_METADATA_IS_EXTENSION_RELEASE` (macro, line 17)
  - `PORTABLE_METADATA_IS_UNIT` (macro, line 18)

## src/portable/portablectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_portable_managed` (function, line 52) `static bool is_portable_managed(const char *unit)`
  - `determine_image` (function, line 56) `static int determine_image(const char *image, bool permit_non_existing, char **ret)`
  - `attach_extensions_to_message` (function, line 90) `static int attach_extensions_to_message(sd_bus_message *m, const char *method, char **extensions)`
  - `STRV_FOREACH` (function, line 104) `STRV_FOREACH(p, extensions)`
  - `extract_prefix` (function, line 126) `static int extract_prefix(const char *path, char **ret)`
  - `determine_matches` (function, line 165) `static int determine_matches(const char *image, char **l, bool allow_any, char ***ret)`
  - `acquire_bus` (function, line 217) `static int acquire_bus(sd_bus **bus)`
  - `maybe_reload` (function, line 234) `static int maybe_reload(sd_bus **bus)`
  - `get_image_metadata` (function, line 247) `static int get_image_metadata(sd_bus *bus, const char *image, char **matches, sd_bus_message **re...`
  - `verb_inspect_image` (function, line 288) `static int verb_inspect_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `print_changes` (function, line 505) `static int print_changes(sd_bus_message *m)`
  - `maybe_enable_disable` (function, line 548) `static int maybe_enable_disable(sd_bus *bus, const char *path, bool enable)`
  - `maybe_start_stop_restart` (function, line 594) `static int maybe_start_stop_restart(sd_bus *bus, const char *path, const char *method, BusWaitFor...`
  - `maybe_enable_start` (function, line 640) `static int maybe_enable_start(sd_bus *bus, sd_bus_message *reply)`
  - `maybe_stop_enable_restart` (function, line 688) `static int maybe_stop_enable_restart(sd_bus *bus, sd_bus_message *reply)`
  - `maybe_clean_units` (function, line 762) `static int maybe_clean_units(sd_bus *bus, char **units)`
  - `STRV_FOREACH` (function, line 770) `STRV_FOREACH(name, units)`
  - `maybe_stop_disable_clean` (function, line 798) `static int maybe_stop_disable_clean(sd_bus *bus, char *image, char *argv[])`
  - `attach_reattach_image` (function, line 879) `static int attach_reattach_image(int argc, char *argv[], const char *method)`
  - `verb_attach_image` (function, line 952) `static int verb_attach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_reattach_image` (function, line 956) `static int verb_reattach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_detach_image` (function, line 960) `static int verb_detach_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 1014) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_remove_image` (function, line 1088) `static int verb_remove_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_read_only_image` (function, line 1119) `static int verb_read_only_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_limit` (function, line 1143) `static int verb_set_limit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_is_image_attached` (function, line 1176) `static int verb_is_image_attached(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `dump_profiles` (function, line 1226) `static int dump_profiles(void)`
  - `STRV_FOREACH` (function, line 1243) `STRV_FOREACH(i, l)`
  - `help` (function, line 1251) `static int help(void)`
  - `verb_help` (function, line 1313) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1317) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1489) `static int run(int argc, char *argv[])`

## src/portable/portabled-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_pool_path` (function, line 19) `static int property_get_pool_path(
                sd_bus *bus,
                const char *path,...`
  - `property_get_pool_usage` (function, line 39) `static int property_get_pool_usage(
                sd_bus *bus,
                const char *path...`
  - `property_get_pool_limit` (function, line 59) `static int property_get_pool_limit(
                sd_bus *bus,
                const char *path...`
  - `property_get_profiles` (function, line 79) `static int property_get_profiles(
                sd_bus *bus,
                const char *path,
...`
  - `method_get_image` (function, line 102) `static int method_get_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_images` (function, line 126) `static int method_list_images(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 147) `HASHMAP_FOREACH(image, images)`
  - `redirect_method_to_image` (function, line 188) `static int redirect_method_to_image(
                Manager *m,
                sd_bus_message *...`
  - `method_get_image_os_release` (function, line 208) `static int method_get_image_os_release(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_metadata` (function, line 212) `static int method_get_image_metadata(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_image_state` (function, line 216) `static int method_get_image_state(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_attach_image` (function, line 261) `static int method_attach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_detach_image` (function, line 265) `static int method_detach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_reattach_image` (function, line 341) `static int method_reattach_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_remove_image` (function, line 345) `static int method_remove_image(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_mark_image_read_only` (function, line 349) `static int method_mark_image_read_only(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_image_limit` (function, line 353) `static int method_set_image_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_pool_limit` (function, line 357) `static int method_set_pool_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `reply_portable_compose_message` (function, line 529) `static int reply_portable_compose_message(sd_bus_message *reply, const PortableChange *changes, s...`
  - `reply_portable_changes` (function, line 559) `int reply_portable_changes(sd_bus_message *m, const PortableChange *changes, size_t n_changes)`
  - `reply_portable_changes_pair` (function, line 576) `int reply_portable_changes_pair(
                sd_bus_message *m,
                const Portabl...`

## src/portable/portabled-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/portable/portabled-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/portable/portabled-image-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_image_common_get_os_release` (function, line 32) `int bus_image_common_get_os_release(
                Manager *m,
                sd_bus_message *...`
  - `bus_image_method_get_os_release` (function, line 71) `static int bus_image_method_get_os_release(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `append_fd` (function, line 75) `static int append_fd(sd_bus_message *m, PortableMetadata *d)`
  - `bus_image_common_get_metadata` (function, line 98) `int bus_image_common_get_metadata(
                Manager *m,
                sd_bus_message *me...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 201) `ORDERED_HASHMAP_FOREACH(extension_release, extension_releases)`
  - `bus_image_method_get_metadata` (function, line 255) `static int bus_image_method_get_metadata(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `bus_image_method_get_state` (function, line 259) `static int bus_image_method_get_state(
                sd_bus_message *message,
                v...`
  - `bus_image_common_attach` (function, line 304) `int bus_image_common_attach(
                Manager *m,
                sd_bus_message *message,...`
  - `bus_image_method_attach` (function, line 406) `static int bus_image_method_attach(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_method_detach` (function, line 410) `static int bus_image_method_detach(
                sd_bus_message *message,
                void...`
  - `bus_image_common_remove` (function, line 484) `int bus_image_common_remove(
                Manager *m,
                sd_bus_message *message,...`
  - `bus_image_method_remove` (function, line 564) `static int bus_image_method_remove(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `normalize_portable_changes` (function, line 571) `static int normalize_portable_changes(
                const PortableChange *changes_attached,
  ...`
  - `bus_image_common_reattach` (function, line 637) `int bus_image_common_reattach(
                Manager *m,
                sd_bus_message *messag...`
  - `bus_image_method_reattach` (function, line 767) `static int bus_image_method_reattach(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_common_mark_read_only` (function, line 771) `int bus_image_common_mark_read_only(
                Manager *m,
                sd_bus_message *...`
  - `bus_image_method_mark_read_only` (function, line 812) `static int bus_image_method_mark_read_only(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `bus_image_common_set_limit` (function, line 816) `int bus_image_common_set_limit(
                Manager *m,
                sd_bus_message *messa...`
  - `bus_image_method_set_limit` (function, line 860) `static int bus_image_method_set_limit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_image_path` (function, line 985) `int bus_image_path(Image *image, char **ret)`
  - `bus_image_acquire` (function, line 995) `int bus_image_acquire(
                Manager *m,
                sd_bus_message *message,
     ...`
  - `bus_image_object_find` (function, line 1107) `int bus_image_object_find(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_image_node_enumerator` (function, line 1148) `int bus_image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bu...`
  - `HASHMAP_FOREACH` (function, line 1164) `HASHMAP_FOREACH(image, images)`

## src/portable/portabled-image-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/portable/portabled-image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_image_cache_get` (function, line 9) `Image *manager_image_cache_get(Manager *m, const char *name_or_path)`
  - `image_cache_flush` (function, line 15) `static int image_cache_flush(sd_event_source *s, void *userdata)`
  - `manager_image_cache_initialize` (function, line 24) `static int manager_image_cache_initialize(Manager *m)`
  - `manager_image_cache_add` (function, line 51) `int manager_image_cache_add(Manager *m, Image *image)`
  - `manager_image_cache_discover` (function, line 87) `int manager_image_cache_discover(Manager *m, Hashmap **ret_images, sd_bus_error *error)`

## src/portable/portabled-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/portable/portabled-operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `operation_done` (function, line 17) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 77) `int operation_new(Manager *manager, PidRef *child, sd_bus_message *message, int errno_fd, Operati...`
  - `operation_free` (function, line 116) `Operation *operation_free(Operation *o)`

## src/portable/portabled-operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 10)
  - `OPERATIONS_MAX` (macro, line 7)

## src/portable/portabled.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 25) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_unref` (function, line 65) `static Manager* manager_unref(Manager *m)`
  - `manager_connect_bus` (function, line 82) `static int manager_connect_bus(Manager *m)`
  - `manager_startup` (function, line 121) `static int manager_startup(Manager *m)`
  - `check_idle` (function, line 133) `static bool check_idle(void *userdata)`
  - `run` (function, line 140) `static int run(int argc, char *argv[])`

## src/portable/portabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)
