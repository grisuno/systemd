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
  - `IN_SET` (function, line 73) `return IN_SET(*p, '-', '.', '@', 0);`
  - `free` (function, line 116) `free(m->image_path);`
  - `mfree` (function, line 117) `return mfree(m);`
  - `strcpy` (function, line 120) `strcpy(m->name, name);`
  - `TAKE_PTR` (function, line 123) `return TAKE_PTR(m);`
  - `safe_close` (function, line 130) `safe_close(i->fd);`
  - `strcmp` (function, line 140) `return strcmp((*x)->name, (*y)->name);`
  - `assert` (function, line 155) `assert(k == hashmap_size(unit_files));`
  - `typesafe_qsort` (function, line 157) `typesafe_qsort(sorted, k, compare_metadata);`
  - `send_one_fd_iov` (function, line 179) `return send_one_fd_iov(socket_fd, data_fd, iov, iovlen, 0);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 182) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(portable_metadata_hash_ops, char, string_hash_func, string_compare_func, PortableMetadata, portable_metadata_unref);`
  - `assert_not_reached` (function, line 258) `assert_not_reached();`
  - `log_debug_errno` (function, line 363) `log_debug_errno(r, "Failed to open unit path '%s', ignoring: %m", *i);`
  - `log_debug` (function, line 403) `log_debug("Unit file '%s' is empty, ignoring.", de->d_name);`
  - `report_errno_and_exit` (function, line 524) `report_errno_and_exit(errno_pipe_fd[1], r);`
  - `pidref_done` (function, line 755) `pidref_done(&child);`
  - `ELEMENTSOF` (function, line 823) `ELEMENTSOF(pick_filter_image_any), PICK_ARCHITECTURE|PICK_TRIES|PICK_RESOLVE, &result);`
  - `free_and_replace` (function, line 987) `free_and_replace(pinned_ext_image_policy, intersected_policy);`
  - `strv_sort` (function, line 1023) `strv_sort(valid_prefixes);`
  - `sd_bus_error_setf` (function, line 1092) `return sd_bus_error_setf(error, SD_BUS_ERROR_INVALID_ARGS, "Couldn't find any matching unit files in image '%s%s%s', refusing.", image->path, isempty(extensions) ? "" : "' or any of its extensions '",`
  - `strv_contains` (function, line 1148) `return strv_contains((char**) active_states, buf);`
  - `ordered_hashmap_get` (function, line 1549) `ordered_hashmap_get(extension_releases, ext->name), IMAGE_SYSEXT, "PORTABLE_EXTENSION_NAME_AND_VERSION");`
  - `mac_selinux_create_file_clear` (function, line 1751) `mac_selinux_create_file_clear();`
  - `LOG_CONTEXT_PUSH_STRV` (function, line 2009) `LOG_CONTEXT_PUSH_STRV(extension_base_names);`
  - `log_struct` (function, line 2011) `log_struct(LOG_INFO, LOG_MESSAGE("Successfully %s%s '%s%s%s%s%s'", verb, FLAGS_SET(flags, PORTABLE_RUNTIME) ? " ephemeral" : "", image_path, isempty(extensions_joined) ? "" : "' and its extension(s) '`
  - `isempty` (function, line 2478) `isempty(extensions) ? "" : "' or any of its extensions '", isempty(extensions) ? "" : extensions);`
  - `conf_files_list_strv` (function, line 2611) `return conf_files_list_strv(ret, NULL, NULL, CONF_FILES_DIRECTORY|CONF_FILES_BASENAME|CONF_FILES_FILTER_MASKED, (const char* const*) dirs);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 2622) `DEFINE_STRING_TABLE_LOOKUP(portable_change_type, int);`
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
  - `portable_metadata_unref` (function, line 62) `PortableMetadata *portable_metadata_unref(PortableMetadata *i);`
  - `portable_metadata_hashmap_to_sorted_array` (function, line 65) `int portable_metadata_hashmap_to_sorted_array(Hashmap *unit_files, PortableMetadata ***ret);`
  - `portable_extract` (function, line 67) `int portable_extract( RuntimeScope scope, const char *name_or_path, char **matches, char **extension_image_paths, const ImagePolicy *image_policy, PortableFlags flags, PortableMetadata **ret_os_releas`
  - `portable_attach` (function, line 80) `int portable_attach( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **matches, const char *profile, char **extension_image_paths, const ImagePolicy* image_policy, PortableFlags flags,`
  - `portable_detach` (function, line 93) `int portable_detach( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **extension_image_paths, PortableFlags flags, PortableChange **changes, size_t *n_changes, sd_bus_error *error);`
  - `portable_get_state` (function, line 103) `int portable_get_state( RuntimeScope scope, sd_bus *bus, const char *name_or_path, char **extension_image_paths, PortableFlags flags, PortableState *ret, sd_bus_error *error);`
  - `portable_get_profiles` (function, line 112) `int portable_get_profiles(RuntimeScope scope, char ***ret);`
  - `portable_changes_free` (function, line 114) `void portable_changes_free(PortableChange *changes, size_t n_changes);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 116) `DECLARE_STRING_TABLE_LOOKUP(portable_change_type, int);`
  - `PORTABLE_METADATA_IS_OS_RELEASE` (macro, line 15) `#define PORTABLE_METADATA_IS_OS_RELEASE(m)`
  - `PORTABLE_METADATA_IS_EXTENSION_RELEASE` (macro, line 17) `#define PORTABLE_METADATA_IS_EXTENSION_RELEASE(m)`
  - `PORTABLE_METADATA_IS_UNIT` (macro, line 18) `#define PORTABLE_METADATA_IS_UNIT(m)`
- Depends on: `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/portable/portable.c`, `src/portable/portablectl.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 50) `STATIC_DESTRUCTOR_REGISTER(arg_extension_images, strv_freep);`
  - `ENDSWITH_SET` (function, line 54) `return ENDSWITH_SET(unit, ".service", ".target", ".socket", ".path", ".timer");`
  - `assert` (function, line 93) `assert(m);`
  - `startswith_strv` (function, line 110) `startswith_strv(method, STRV_MAKE("Get", "Detach")), &resolved_extension_image);`
  - `log_info` (function, line 208) `log_info("(Matching unit files with prefixes '%s'.)", joined);`
  - `bus_service_manager_reload` (function, line 244) `return bus_service_manager_reload(*bus);`
  - `pager_open` (function, line 323) `pager_open(arg_pager_flags);`
  - `printf` (function, line 327) `printf("%s-- OS Release: --%s\n", ansi_highlight(), ansi_normal());`
  - `fwrite` (function, line 328) `fwrite(data, sz, 1, stdout);`
  - `fflush` (function, line 329) `fflush(stdout);`
  - `fputs` (function, line 485) `fputs("Unit files:\n", stdout);`
  - `fputc` (function, line 488) `fputc('\t', stdout);`
  - `log_error` (function, line 538) `else log_error("Unexpected change: %s/%s/%s", type, path, source);`
  - `table_set_header` (function, line 1071) `table_set_header(table, arg_legend);`
  - `streq` (function, line 1223) `return streq(state, "detached");`
  - `version` (function, line 1375) `case ARG_VERSION: return version();`
  - `puts` (function, line 1423) `puts("auto\n" "copy\n" "symlink\n" "mixed\n");`
  - `log_error_errno` (function, line 1429) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Failed to parse --copy= argument: %s", optarg);`
  - `assert_not_reached` (function, line 1482) `default: assert_not_reached();`
  - `log_setup` (function, line 1506) `log_setup();`
  - `dispatch_verb` (function, line 1512) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1515) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/env-file.h`, `src/basic/fs-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/portable/portable.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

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
  - `assert` (function, line 31) `assert(bus);`
  - `sd_bus_message_append` (function, line 36) `return sd_bus_message_append(reply, "s", strempty(dir));`
  - `sd_bus_message_append_strv` (function, line 99) `return sd_bus_message_append_strv(reply, l);`
  - `sd_bus_reply_method_return` (function, line 123) `return sd_bus_reply_method_return(message, "o", p);`
  - `sd_bus_message_get_bus` (function, line 159) `sd_bus_message_get_bus(message), image->path, NULL, 0, &state, &error_state);`
  - `image_type_to_string` (function, line 171) `image_type_to_string(image->type), image_is_read_only(image), image->crtime, image->mtime, image->usage, portable_state_to_string(state), p);`
  - `sd_bus_message_send` (function, line 185) `return sd_bus_message_send(reply);`
  - `method` (function, line 205) `return method(m, message, name_or_path, NULL, error);`
  - `CLEANUP_ARRAY` (function, line 276) `CLEANUP_ARRAY(changes, n_changes, portable_changes_free);`
  - `portable_change_type_to_string` (function, line 546) `portable_change_type_to_string(changes[i].type_or_errno), changes[i].path, changes[i].source);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/portable/portable.h`, `src/portable/portabled-bus.h`, `src/portable/portabled-image-bus.h`, `src/portable/portabled-image.h`, `src/portable/portabled.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/discover-image.h`, `src/systemd/sd-bus.h`

## src/portable/portabled-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reply_portable_changes` (function, line 9) `int reply_portable_changes(sd_bus_message *m, const PortableChange *changes, size_t n_changes);`
  - `reply_portable_changes_pair` (function, line 11) `int reply_portable_changes_pair(sd_bus_message *m, const PortableChange *changes_first, size_t n_changes_first, const PortableChange *changes_second, size_t n_changes_second);`
  - `manager_vtable` (variable, line 7) `extern const sd_bus_vtable manager_vtable[];`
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
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 30) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, image_type, ImageType);`
  - `assert` (function, line 41) `assert(name_or_path || image);`
  - `bus_reply_pair_array` (function, line 68) `return bus_reply_pair_array(message, image->os_release);`
  - `sd_bus_message_append_array` (function, line 95) `return sd_bus_message_append_array(m, 'y', buf, n);`
  - `sd_bus_message_is_method_call` (function, line 122) `sd_bus_message_is_method_call(message, NULL, "GetMetadataWithExtensions");`
  - `sd_bus_message_send` (function, line 252) `return sd_bus_message_send(reply);`
  - `sd_bus_message_get_bus` (function, line 293) `sd_bus_message_get_bus(message), image->path, extension_images, 0, &state, error);`
  - `sd_bus_reply_method_return` (function, line 301) `return sd_bus_reply_method_return(message, "s", portable_state_to_string(state));`
  - `CLEANUP_ARRAY` (function, line 321) `CLEANUP_ARRAY(changes, n_changes, portable_changes_free);`
  - `reply_portable_changes` (function, line 403) `return reply_portable_changes(message, changes, n_changes);`
  - `_exit` (function, line 547) `_exit(EXIT_FAILURE);`
  - `memcpy` (function, line 596) `memcpy(changes, changes_detached, sizeof(PortableChange) * n_changes_detached);`
  - `reply_portable_changes_pair` (function, line 763) `return reply_portable_changes_pair(message, changes_gone, n_changes_gone, changes_attached, n_changes_attached);`
  - `sd_bus_path_encode` (function, line 992) `return sd_bus_path_encode("/org/freedesktop/portable1/image", image->name, ret);`
  - `free` (function, line 1173) `free(p);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/strv.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/portable/portable.h`, `src/portable/portabled-bus.h`, `src/portable/portabled-image-bus.h`, `src/portable/portabled-image.h`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/shared/image-policy.h`, `src/systemd/sd-bus.h`

## src/portable/portabled-image-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImageAcquireMode` (enum, line 31)
  - `bus_image_common_get_os_release` (function, line 7) `int bus_image_common_get_os_release(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_get_metadata` (function, line 9) `int bus_image_common_get_metadata(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_attach` (function, line 10) `int bus_image_common_attach(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_remove` (function, line 11) `int bus_image_common_remove(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_reattach` (function, line 12) `int bus_image_common_reattach(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_mark_read_only` (function, line 13) `int bus_image_common_mark_read_only(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_common_set_limit` (function, line 14) `int bus_image_common_set_limit(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, sd_bus_error *error);`
  - `bus_image_path` (function, line 18) `int bus_image_path(Image *image, char **ret);`
  - `bus_image_acquire` (function, line 38) `int bus_image_acquire(Manager *m, sd_bus_message *message, const char *name_or_path, Image *image, ImageAcquireMode mode, const char *polkit_action, Image **ret, sd_bus_error *error);`
  - `bus_image_object_find` (function, line 40) `int bus_image_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata, void **found, sd_bus_error *error);`
  - `bus_image_node_enumerator` (function, line 42) `int bus_image_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_bus_error *error);`
  - `image_vtable` (variable, line 15) `extern const sd_bus_vtable image_vtable[];`
  - `image_object` (variable, line 17) `extern const BusObjectImplementation image_object;`
- Depends on: `src/portable/portabled-forward.h`, `src/systemd/sd-bus-vtable.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`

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
  - `assert` (function, line 11) `assert(m);`
  - `hashmap_get` (function, line 12) `return hashmap_get(m->image_cache, name_or_path);`
  - `hashmap_clear` (function, line 20) `hashmap_clear(m->image_cache);`
  - `image_ref` (function, line 74) `image_ref(image);`
  - `HASHMAP_FOREACH` (function, line 102) `HASHMAP_FOREACH(image, images) (void) manager_image_cache_add(m, image);`
- Depends on: `src/basic/hashmap.h`, `src/portable/portabled-image.h`, `src/portable/portabled.h`, `src/shared/discover-image.h`, `src/systemd/sd-event.h`

## src/portable/portabled-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_image_cache_get` (function, line 5) `Image *manager_image_cache_get(Manager *m, const char *name_or_path);`
  - `manager_image_cache_add` (function, line 7) `int manager_image_cache_add(Manager *m, Image *image);`
  - `manager_image_cache_discover` (function, line 9) `int manager_image_cache_discover(Manager *m, Hashmap **ret_images, sd_bus_error *error);`
- Depends on: `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-image.c`

## src/portable/portabled-operation.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `operation_done` (function, line 17) `static int operation_done(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `operation_new` (function, line 77) `int operation_new(Manager *manager, PidRef *child, sd_bus_message *message, int errno_fd, Operati...`
  - `operation_free` (function, line 116) `Operation *operation_free(Operation *o)`
  - `assert` (function, line 22) `assert(si);`
  - `log_debug` (function, line 24) `log_debug("Operation " PID_FMT " is now complete with code=%s status=%i", o->pidref.pid, sigchld_code_to_string(si->si_code), si->si_status);`
  - `pidref_done` (function, line 28) `pidref_done(&o->pidref);`
  - `sd_bus_error_set_errno` (function, line 57) `sd_bus_error_set_errno(&error, r);`
  - `free` (function, line 95) `free(o);`
  - `LIST_PREPEND` (function, line 102) `LIST_PREPEND(operations, manager->operations, o);`
  - `sd_event_source_unref` (function, line 120) `sd_event_source_unref(o->event_source);`
  - `safe_close` (function, line 122) `safe_close(o->errno_fd);`
  - `pidref_done_sigkill_wait` (function, line 125) `pidref_done_sigkill_wait(&o->pidref);`
  - `sd_bus_message_unref` (function, line 127) `sd_bus_message_unref(o->message);`
  - `LIST_REMOVE` (function, line 131) `LIST_REMOVE(operations, o->manager->operations, o);`
  - `mfree` (function, line 134) `return mfree(o);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/portable/portabled-operation.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Operation` (struct, line 10)
  - `int` (function, line 17) `int (*done)(Operation *o, int ret, sd_bus_error *error);`
  - `LIST_FIELDS` (function, line 18) `LIST_FIELDS(Operation, operations);`
  - `operation_new` (function, line 20) `int operation_new(Manager *manager, PidRef *child, sd_bus_message *message, int errno_fd, Operation **ret);`
  - `operation_free` (function, line 22) `Operation *operation_free(Operation *o);`
  - `OPERATIONS_MAX` (macro, line 7) `#define OPERATIONS_MAX`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-image-bus.c`, `src/portable/portabled-operation.c`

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
  - `assert` (function, line 29) `assert(ret);`
  - `hashmap_free` (function, line 68) `hashmap_free(m->image_cache);`
  - `sd_event_source_unref` (function, line 70) `sd_event_source_unref(m->image_cache_defer_event);`
  - `sd_bus_flush_close_unref` (function, line 74) `sd_bus_flush_close_unref(m->bus);`
  - `sd_event_unref` (function, line 76) `sd_event_unref(m->event);`
  - `free` (function, line 77) `free(m->state_dir);`
  - `mfree` (function, line 79) `return mfree(m);`
  - `hashmap_isempty` (function, line 138) `hashmap_isempty(m->polkit_registry);`
  - `log_setup` (function, line 145) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 150) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), &scope, argc, argv);`
  - `umask` (function, line 156) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 182) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/portable/portabled.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/portable/portabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 8)
  - `LIST_HEAD` (function, line 16) `LIST_HEAD(Operation, operations);`
  - `manager_object` (variable, line 23) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/basic/list.h`, `src/basic/runtime-scope.h`, `src/portable/portabled-forward.h`
- Imported by: `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-image.c`, `src/portable/portabled-operation.c`, `src/portable/portabled.c`
