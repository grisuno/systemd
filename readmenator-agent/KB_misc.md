# Subsystem: misc

## .semaphore/semaphore-runner.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `create_container` (function, line 22)

## .ycm_extra_conf.py
- Layer: utility
- Doc: SPDX-License-Identifier: Unlicense  Based on the template file provided by the 'YCM-Generator' project authored by Reube
- Language: py
- Symbols:
  - `DirectoryOfThisScript` (function, line 53) `def DirectoryOfThisScript()`
  - `GuessBuildDirectory` (function, line 61) `def GuessBuildDirectory()`
  - `TraverseByDepth` (function, line 89) `def TraverseByDepth(root, include_extensions)`
  - `MakeRelativePathsInFlagsAbsolute` (function, line 158) `def MakeRelativePathsInFlagsAbsolute(flags, working_directory)`
  - `IsHeaderFile` (function, line 192) `def IsHeaderFile(filename)`
  - `GetCompilationInfoForFile` (function, line 200) `def GetCompilationInfoForFile(filename)`
  - `FlagsForFile` (function, line 224) `def FlagsForFile(filename)`
- Depends on: `src/include/musl/glob.h`

## src/ac-power/ac-power.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 20) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 53) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 76) `static int run(int argc, char *argv[])`

## src/ask-password/ask-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodAskParameters` (struct, line 216)
  - `help` (function, line 40) `static int help(void)`
  - `parse_argv` (function, line 65) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 76) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `OPTION` (function, line 99) `OPTION('e', "echo", NULL, "Equivalent to --echo=yes"):
                        if (!arg)`
  - `vl_method_ask` (function, line 227) `static int vl_method_ask(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `vl_server` (function, line 322) `static int vl_server(void)`
  - `run` (function, line 346) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 380) `STRV_FOREACH(p, l)`

## src/backlight/backlight.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `has_multiple_graphics_cards` (function, line 47) `static int has_multiple_graphics_cards(void)`
  - `FOREACH_DEVICE` (function, line 69) `FOREACH_DEVICE(e, dev)`
  - `find_pci_or_platform_parent` (function, line 91) `static int find_pci_or_platform_parent(sd_device *device, sd_device **ret)`
  - `same_device` (function, line 153) `static int same_device(sd_device *a, sd_device *b)`
  - `validate_device` (function, line 182) `static int validate_device(sd_device *device)`
  - `FOREACH_DEVICE` (function, line 268) `FOREACH_DEVICE(enumerate, other)`
  - `read_max_brightness` (function, line 311) `static int read_max_brightness(sd_device *device, unsigned *ret)`
  - `clamp_brightness` (function, line 336) `static int clamp_brightness(
                sd_device *device,
                unsigned percent,...`
  - `shall_clamp` (function, line 377) `static int shall_clamp(sd_device *device, unsigned *ret)`
  - `read_brightness` (function, line 421) `static int read_brightness(sd_device *device, unsigned max_brightness, unsigned *ret_brightness)`
  - `build_save_file_path` (function, line 447) `static int build_save_file_path(sd_device *device, char **ret)`
  - `read_saved_brightness` (function, line 486) `static int read_saved_brightness(sd_device *device, unsigned *ret)`
  - `device_new_from_arg` (function, line 517) `static int device_new_from_arg(const char *s, sd_device **ret)`
  - `verb_load` (function, line 557) `static int verb_load(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_save` (function, line 607) `static int verb_save(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 648) `static int run(int argc, char *argv[])`
  - `PCI_CLASS_GRAPHICS_CARD` (macro, line 22)
  - `DEFAULT_CLAMP_PERCENT` (macro, line 376)

## src/battery-check/battery-check.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 27) `static int help(void)`
  - `plymouth_send_message` (function, line 48) `static int plymouth_send_message(const char *mode, const char *message)`
  - `parse_argv` (function, line 72) `static int parse_argv(int argc, char * argv[])`
  - `run` (function, line 113) `static int run(int argc, char *argv[])`
  - `BATTERY_LOW_MESSAGE` (macro, line 20)
  - `BATTERY_RESTORED_MESSAGE` (macro, line 23)

## src/binfmt/binfmt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `delete_rule` (function, line 27) `static int delete_rule(const char *rulename)`
  - `apply_rule` (function, line 32) `static int apply_rule(const char *filename, unsigned line, const char *rule)`
  - `apply_file` (function, line 66) `static int apply_file(const char *filename, bool ignore_enoent)`
  - `cat_config` (function, line 103) `static int cat_config(char **files)`
  - `help` (function, line 109) `static int help(void)`
  - `parse_argv` (function, line 134) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 142) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `binfmt_mounted_and_writable_warn` (function, line 177) `static int binfmt_mounted_and_writable_warn(void)`
  - `run` (function, line 189) `static int run(int argc, char *argv[])`

## src/cgls/cgls.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 39) `static int help(void)`
  - `parse_argv` (function, line 67) `static int parse_argv(int argc, char *argv[])`
  - `show_cg_info` (function, line 189) `static void show_cg_info(const char *path)`
  - `run` (function, line 194) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(name, arg_names)`

## src/cgtop/cgtop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Group` (struct, line 28)
  - `group_free` (function, line 104) `static Group *group_free(Group *g)`
  - `maybe_format_timespan` (function, line 114) `static const char *maybe_format_timespan(char *buf, size_t l, usec_t t, usec_t accuracy)`
  - `maybe_format_timespan` (function, line 125) `maybe_format_timespan((char[BUFSIZE1])`
  - `maybe_format_bytes` (function, line 126) `static const char *maybe_format_bytes(char *buf, size_t l, bool is_valid, uint64_t t)`
  - `maybe_format_bytes` (function, line 139) `maybe_format_bytes((char[BUFSIZE2])`
  - `is_root_cgroup` (function, line 140) `static bool is_root_cgroup(const char *path)`
  - `process_memory` (function, line 164) `static int process_memory(Group *g)`
  - `process_io` (function, line 195) `static int process_io(Group *g, unsigned iteration)`
  - `process_cpu` (function, line 276) `static int process_cpu(Group *g, unsigned iteration)`
  - `process` (function, line 324) `static int process(
                const char *path,
                Hashmap *a,
               ...`
  - `refresh` (function, line 435) `static int refresh(
                const char *path,
                Hashmap *a,
               ...`
  - `group_compare` (function, line 510) `static int group_compare(Group * const *a, Group * const *b)`
  - `display` (function, line 593) `static void display(Hashmap *a)`
  - `help` (function, line 692) `static int help(void)`
  - `parse_argv` (function, line 734) `static int parse_argv(int argc, char *argv[])`
  - `counting_what` (function, line 886) `static const char* counting_what(void)`
  - `loop` (function, line 895) `static int loop(const char *root)`
  - `run` (function, line 1054) `static int run(int argc, char *argv[])`
  - `BUFSIZE1` (macro, line 122)
  - `MAYBE_FORMAT_TIMESPAN` (macro, line 124)
  - `BUFSIZE2` (macro, line 136)
  - `MAYBE_FORMAT_BYTES` (macro, line 138)

## src/coverage/coverage.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_coverage__exit` (function, line 22) `static inline _Noreturn void _coverage__exit(int status)`
  - `_coverage_execveat` (function, line 39) `static inline int _coverage_execveat(
                        int dirfd,
                        ...`
  - `_coverage_execvpe` (function, line 53) `static inline int _coverage_execvpe(
                        const char *file,
                  ...`
  - `_exit` (macro, line 27)
  - `execveat` (macro, line 52)
  - `execvpe` (macro, line 64)

## src/creds/creds.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodEncryptParameters` (struct, line 1175)
  - `MethodDecryptParameters` (struct, line 1400)
  - `open_credential_directory` (function, line 136) `static int open_credential_directory(
                bool encrypted,
                DIR **ret_d...`
  - `is_tmpfs_with_noswap` (function, line 186) `static int is_tmpfs_with_noswap(dev_t devno)`
  - `add_credentials_to_table` (function, line 213) `static int add_credentials_to_table(Table *t, bool encrypted)`
  - `verb_list` (function, line 307) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `transcode` (function, line 340) `static int transcode(
                const void *input,
                size_t input_size,
     ...`
  - `print_newline` (function, line 399) `static int print_newline(FILE *f, const char *data, size_t l)`
  - `write_blob` (function, line 424) `static int write_blob(FILE *f, const void *data, size_t size)`
  - `verb_cat` (function, line 467) `static int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 473) `STRV_FOREACH(cn, strv_skip(argv, 1))`
  - `verb_encrypt` (function, line 553) `static int verb_encrypt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_decrypt` (function, line 661) `static int verb_decrypt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_setup` (function, line 743) `static int verb_setup(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_has_tpm2` (function, line 756) `static int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 763) `static int help(void)`
  - `verb_help` (function, line 827) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 831) `static int parse_argv(int argc, char *argv[])`
  - `creds_main` (function, line 1129) `static int creds_main(int argc, char *argv[])`
  - `timestamp_is_fresh` (function, line 1147) `static bool timestamp_is_fresh(usec_t x)`
  - `method_encrypt_parameters_done` (function, line 1185) `static void method_encrypt_parameters_done(MethodEncryptParameters *p)`
  - `settle_scope` (function, line 1191) `static int settle_scope(
                sd_varlink *link,
                CredentialScope *scope...`
  - `normalize_separator` (function, line 1235) `static char normalize_separator(char c)`
  - `enum_name_equal` (function, line 1242) `static bool enum_name_equal(const char *x, const char *y)`
  - `cred_key_type_from_string_harder` (function, line 1257) `static CredKeyType cred_key_type_from_string_harder(const char *s)`
  - `dispatch_credential_key_type` (function, line 1273) `static int dispatch_credential_key_type(
                const char *name,
                sd_jso...`
  - `vl_method_encrypt` (function, line 1300) `static int vl_method_encrypt(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `method_decrypt_parameters_done` (function, line 1408) `static void method_decrypt_parameters_done(MethodDecryptParameters *p)`
  - `vl_method_decrypt` (function, line 1414) `static int vl_method_decrypt(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_server` (function, line 1523) `static int vl_server(void)`
  - `run` (function, line 1555) `static int run(int argc, char *argv[])`
  - `TIMESTAMP_FRESH_MAX` (macro, line 1145)

## src/debug-generator/debug-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BreakpointInfo` (struct, line 55)
  - `breakpoint_applies` (function, line 68) `static bool breakpoint_applies(const BreakpointInfo *info, int log_level)`
  - `parse_breakpoint_from_string_one` (function, line 81) `static BreakpointType parse_breakpoint_from_string_one(const char *s)`
  - `parse_breakpoint_from_string` (function, line 91) `static int parse_breakpoint_from_string(const char *s, uint32_t *ret_breakpoints)`
  - `FOREACH_ELEMENT` (function, line 101) `FOREACH_ELEMENT(i, breakpoint_info_table)
                        if (FLAGS_SET(i->validity, BREA...`
  - `parse_proc_cmdline_item` (function, line 137) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `generate_mask_symlinks` (function, line 211) `static int generate_mask_symlinks(void)`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(u, arg_mask)`
  - `generate_wants_symlinks` (function, line 228) `static int generate_wants_symlinks(void)`
  - `STRV_FOREACH` (function, line 231) `STRV_FOREACH(u, arg_wants)`
  - `install_debug_shell_dropin` (function, line 253) `static int install_debug_shell_dropin(void)`
  - `process_unit_credentials` (function, line 274) `static int process_unit_credentials(const char *credentials_dir)`
  - `FOREACH_ARRAY` (function, line 284) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `run` (function, line 364) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/delta/delta.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `equivalent` (function, line 68) `static int equivalent(const char *a, const char *b)`
  - `notify_override_masked` (function, line 83) `static int notify_override_masked(const char *top, const char *bottom)`
  - `notify_override_equivalent` (function, line 93) `static int notify_override_equivalent(const char *top, const char *bottom)`
  - `notify_override_redirected` (function, line 103) `static int notify_override_redirected(const char *top, const char *bottom)`
  - `notify_override_overridden` (function, line 113) `static int notify_override_overridden(const char *top, const char *bottom)`
  - `notify_override_extended` (function, line 123) `static int notify_override_extended(const char *top, const char *bottom)`
  - `notify_override_unchanged` (function, line 133) `static int notify_override_unchanged(const char *f)`
  - `found_override` (function, line 141) `static int found_override(const char *top, const char *bottom)`
  - `path_put` (function, line 192) `static int path_put(OrderedHashmap **h, const char *dir_path, const char *filename, bool override)`
  - `enumerate_dir_d` (function, line 223) `static int enumerate_dir_d(
                OrderedHashmap **top,
                OrderedHashmap ...`
  - `STRV_FOREACH` (function, line 259) `STRV_FOREACH(file, list)`
  - `enumerate_dir` (function, line 298) `static int enumerate_dir(
                OrderedHashmap **top,
                OrderedHashmap **...`
  - `FOREACH_DIRENT_ALL` (function, line 324) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `STRV_FOREACH` (function, line 350) `STRV_FOREACH(t, dirs)`
  - `STRV_FOREACH` (function, line 356) `STRV_FOREACH(t, files)`
  - `process_suffix` (function, line 371) `static int process_suffix(const char *suffix, const char *onlyprefix)`
  - `NULSTR_FOREACH` (function, line 382) `NULSTR_FOREACH(p, prefixes)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 394) `ORDERED_HASHMAP_FOREACH_KEY(f, key, top)`
  - `process_suffixes` (function, line 421) `static int process_suffixes(const char *onlyprefix)`
  - `NULSTR_FOREACH` (function, line 424) `NULSTR_FOREACH(n, suffixes)`
  - `process_suffix_chop` (function, line 435) `static int process_suffix_chop(const char *arg)`
  - `NULSTR_FOREACH` (function, line 443) `NULSTR_FOREACH(p, prefixes)`
  - `help` (function, line 459) `static int help(void)`
  - `parse_flags` (function, line 481) `static int parse_flags(const char *flag_str, int flags)`
  - `parse_argv` (function, line 511) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 574) `static int run(int argc, char *argv[])`

## src/detect-virt/detect-virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 23) `static int help(void)`
  - `parse_argv` (function, line 51) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 135) `static int run(int argc, char *argv[])`

## src/dissect/dissect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 123) `static int help(void)`
  - `parse_image_path_argument` (function, line 177) `static int parse_image_path_argument(const char *path, char **ret_root, char **ret_image)`
  - `parse_argv` (function, line 202) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION_FULL` (function, line 213) `FOREACH_OPTION_FULL(&state, c, argc, argv, &current, &arg, /* on_error= */ return c)
            ...`
  - `OPTION_LONG` (function, line 347) `OPTION_LONG("loop-ref", "NAME", "Set reference string for loopback device"):
                    ...`
  - `parse_argv_as_mount_helper` (function, line 723) `static int parse_argv_as_mount_helper(int argc, char *argv[])`
  - `strv_pair_print` (function, line 802) `static void strv_pair_print(char **l, const char *prefix)`
  - `get_extension_scopes` (function, line 812) `static int get_extension_scopes(DissectedImage *m, ImageClass class, char ***ret_scopes)`
  - `action_dissect` (function, line 857) `static int action_dissect(
                DissectedImage *m,
                LoopDevice *d,
    ...`
  - `action_mount` (function, line 1104) `static int action_mount(DissectedImage *m, LoopDevice *d)`
  - `list_print_item` (function, line 1133) `static int list_print_item(
                RecurseDirEvent event,
                const char *pa...`
  - `get_file_sha256` (function, line 1152) `static int get_file_sha256(int inode_fd, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `pick_color_for_uid_gid` (function, line 1166) `static const char *pick_color_for_uid_gid(uid_t uid)`
  - `mtree_print_item` (function, line 1179) `static int mtree_print_item(
                RecurseDirEvent event,
                const char *p...`
  - `action_list_or_mtree_or_copy_or_make_archive` (function, line 1309) `static int action_list_or_mtree_or_copy_or_make_archive(DissectedImage *m, LoopDevice *d, int use...`
  - `files` (function, line 1322) `*                       but not for regular files (since DDI password tables are typically
      ...`
  - `action_umount` (function, line 1590) `static int action_umount(const char *path)`
  - `action_with` (function, line 1655) `static int action_with(DissectedImage *m, LoopDevice *d)`
  - `action_discover` (function, line 1757) `static int action_discover(void)`
  - `HASHMAP_FOREACH` (function, line 1781) `HASHMAP_FOREACH(img, images)`
  - `action_attach` (function, line 1806) `static int action_attach(DissectedImage *m, LoopDevice *d)`
  - `action_detach` (function, line 1826) `static int action_detach(const char *path)`
  - `FOREACH_DEVICE` (function, line 1865) `FOREACH_DEVICE(e, d)`
  - `action_validate` (function, line 1908) `static int action_validate(void)`
  - `run` (function, line 1934) `static int run(int argc, char *argv[])`

## src/environment-d-generator/environment-d-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `environment_dirs` (function, line 17) `static int environment_dirs(char ***ret)`
  - `load_and_print` (function, line 46) `static int load_and_print(void)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(i, files)`
  - `STRV_FOREACH` (function, line 69) `STRV_FOREACH(i, env)`
  - `run` (function, line 86) `static int run(int argc, char *argv[])`

## src/escape/escape-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 26) `static int help(void)`
  - `parse_argv` (function, line 53) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 159) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 168) `STRV_FOREACH(i, argv + optind)`

## src/firstboot/firstboot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_welcome` (function, line 104) `static void print_welcome(int rfd, sd_varlink **mute_console_link)`
  - `should_configure` (function, line 159) `static int should_configure(int dir_fd, const char *filename)`
  - `locale_is_ok` (function, line 228) `static int locale_is_ok(const char *name, void *userdata)`
  - `prompt_locale` (function, line 238) `static int prompt_locale(int rfd, sd_varlink **mute_console_link)`
  - `process_locale` (function, line 332) `static int process_locale(int rfd, sd_varlink **mute_console_link)`
  - `keymap_is_ok` (function, line 395) `static int keymap_is_ok(const char* name, void *userdata)`
  - `prompt_keymap` (function, line 405) `static int prompt_keymap(int rfd, sd_varlink **mute_console_link)`
  - `process_keymap` (function, line 468) `static int process_keymap(int rfd, sd_varlink **mute_console_link)`
  - `timezone_is_ok` (function, line 533) `static int timezone_is_ok(const char *name, void *userdata)`
  - `prompt_timezone` (function, line 537) `static int prompt_timezone(int rfd, sd_varlink **mute_console_link)`
  - `process_timezone` (function, line 584) `static int process_timezone(int rfd, sd_varlink **mute_console_link)`
  - `hostname_is_ok` (function, line 645) `static int hostname_is_ok(const char *name, void *userdata)`
  - `prompt_hostname` (function, line 649) `static int prompt_hostname(int rfd, sd_varlink **mute_console_link)`
  - `process_hostname` (function, line 698) `static int process_hostname(int rfd, sd_varlink **mute_console_link)`
  - `process_machine_id` (function, line 733) `static int process_machine_id(int rfd)`
  - `prompt_root_password` (function, line 766) `static int prompt_root_password(int rfd, sd_varlink **mute_console_link)`
  - `find_shell` (function, line 842) `static int find_shell(int rfd, const char *path)`
  - `shell_is_ok` (function, line 857) `static int shell_is_ok(const char *path, void *userdata)`
  - `prompt_root_shell` (function, line 863) `static int prompt_root_shell(int rfd, sd_varlink **mute_console_link)`
  - `write_root_passwd` (function, line 901) `static int write_root_passwd(int rfd, int etc_fd, const char *password, const char *shell)`
  - `write_root_shadow` (function, line 972) `static int write_root_shadow(int etc_fd, const char *hashed_password)`
  - `process_root_account` (function, line 1045) `static int process_root_account(int rfd, sd_varlink **mute_console_link)`
  - `FOREACH_STRING` (function, line 1062) `FOREACH_STRING(s, "passwd", "shadow")`
  - `process_kernel_cmdline` (function, line 1164) `static int process_kernel_cmdline(int rfd)`
  - `reset_one` (function, line 1197) `static int reset_one(int rfd, const char *path)`
  - `process_reset` (function, line 1217) `static int process_reset(int rfd)`
  - `FOREACH_STRING` (function, line 1225) `FOREACH_STRING(p,
                       etc_locale_conf(),
                       etc_vconsole_c...`
  - `help` (function, line 1240) `static int help(void)`
  - `parse_argv` (function, line 1300) `static int parse_argv(int argc, char *argv[])`
  - `reload_system_manager` (function, line 1633) `static int reload_system_manager(sd_bus **bus)`
  - `reload_vconsole` (function, line 1652) `static int reload_vconsole(sd_bus **bus)`
  - `run` (function, line 1686) `static int run(int argc, char *argv[])`

## src/fsck/fsck.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `start_target` (function, line 78) `static void start_target(const char *target, const char *mode)`
  - `parse_proc_cmdline_item` (function, line 101) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 132) `static void parse_credentials(void)`
  - `percent` (function, line 157) `static double percent(int pass, unsigned long cur, unsigned long max)`
  - `process_progress` (function, line 175) `static int process_progress(int fd, FILE* console)`
  - `fsck_progress_socket` (function, line 245) `static int fsck_progress_socket(void)`
  - `run` (function, line 261) `static int run(int argc, char *argv[])`

## src/fstab-generator/fstab-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Mount` (struct, line 56)
  - `mount_done` (function, line 94) `static void mount_done(Mount *m)`
  - `mount_array_free` (function, line 103) `static void mount_array_free(Mount *mounts, size_t n)`
  - `mount_array_add_internal` (function, line 110) `static int mount_array_add_internal(
                bool for_initrd,
                char *in_wh...`
  - `mount_array_add` (function, line 146) `static int mount_array_add(bool for_initrd, const char *str)`
  - `mount_array_add_swap` (function, line 164) `static int mount_array_add_swap(bool for_initrd, const char *str)`
  - `write_options` (function, line 182) `static int write_options(FILE *f, const char *options)`
  - `write_what` (function, line 201) `static int write_what(FILE *f, const char *what)`
  - `add_swap` (function, line 215) `static int add_swap(
                const char *source,
                const char *what,
      ...`
  - `mount_is_network` (function, line 311) `static bool mount_is_network(const char *fstype, const char *options)`
  - `mount_in_initrd` (function, line 316) `static bool mount_in_initrd(const char *where, const char *options, bool accept_root)`
  - `write_idle_timeout` (function, line 321) `static int write_idle_timeout(FILE *f, const char *where, const char *opts)`
  - `write_dependency` (function, line 326) `static int write_dependency(
                FILE *f,
                const char *where,
        ...`
  - `STRV_FOREACH` (function, line 347) `STRV_FOREACH(s, unit_names)`
  - `write_after` (function, line 364) `static int write_after(FILE *f, const char *where, const char *opts)`
  - `write_requires_after` (function, line 369) `static int write_requires_after(FILE *f, const char *where, const char *opts)`
  - `write_wants_after` (function, line 374) `static int write_wants_after(FILE *f, const char *where, const char *opts)`
  - `write_before` (function, line 379) `static int write_before(FILE *f, const char *where, const char *opts)`
  - `write_mounts_for` (function, line 384) `static int write_mounts_for(
                FILE *f,
                const char *where,
        ...`
  - `write_extra_dependencies` (function, line 416) `static int write_extra_dependencies(FILE *f, const char *where, const char *opts)`
  - `mandatory_mount_drop_unapplicable_options` (function, line 453) `static int mandatory_mount_drop_unapplicable_options(
                MountPointFlags *flags,
   ...`
  - `add_mount` (function, line 480) `static int add_mount(
                const char *source,
                const char *dest,
     ...`
  - `STRV_FOREACH` (function, line 749) `STRV_FOREACH(s, wanted_by)`
  - `STRV_FOREACH` (function, line 755) `STRV_FOREACH(s, required_by)`
  - `do_daemon_reload` (function, line 768) `static int do_daemon_reload(void)`
  - `FOREACH_STRING` (function, line 788) `FOREACH_STRING(unit, SPECIAL_INITRD_FS_TARGET, SPECIAL_SWAP_TARGET)`
  - `sysroot_fstab_path` (function, line 800) `static const char* sysroot_fstab_path(void)`
  - `sysfs_check` (function, line 804) `static bool sysfs_check(void)`
  - `add_sysusr_sysroot_usr_bind_mount` (function, line 818) `static int add_sysusr_sysroot_usr_bind_mount(const char *source, bool validatefs)`
  - `fstab_options_to_flags` (function, line 834) `static MountPointFlags fstab_options_to_flags(const char *options, bool is_swap)`
  - `canonicalize_mount_path` (function, line 867) `static int canonicalize_mount_path(const char *path, const char *type, bool prefix_sysroot, char ...`
  - `parse_fstab_one` (function, line 901) `static int parse_fstab_one(
                const char *source,
                const char *what_...`
  - `parse_fstab` (function, line 1026) `static int parse_fstab(bool prefix_sysroot)`
  - `mount_source_is_nfsroot` (function, line 1072) `static int mount_source_is_nfsroot(const char *what)`
  - `validate_root_or_usr_mount_source` (function, line 1123) `static bool validate_root_or_usr_mount_source(const char *what, const char *switch_name)`
  - `add_sysroot_mount` (function, line 1177) `static int add_sysroot_mount(void)`
  - `add_sysroot_usr_mount` (function, line 1250) `static int add_sysroot_usr_mount(void)`
  - `add_sysroot_usr_mount_or_fallback` (function, line 1349) `static int add_sysroot_usr_mount_or_fallback(void)`
  - `add_volatile_root` (function, line 1367) `static int add_volatile_root(void)`
  - `add_volatile_var` (function, line 1379) `static int add_volatile_var(void)`
  - `add_mounts_from_cmdline` (function, line 1399) `static int add_mounts_from_cmdline(void)`
  - `FOREACH_ARRAY` (function, line 1404) `FOREACH_ARRAY(m, arg_mounts, arg_n_mounts)`
  - `add_mounts_from_creds` (function, line 1422) `static int add_mounts_from_creds(bool prefix_sysroot)`
  - `parse_proc_cmdline_item` (function, line 1470) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `determine_device` (function, line 1599) `static int determine_device(
                char **what,
                int *rw,
              ...`
  - `determine_root` (function, line 1633) `static int determine_root(void)`
  - `determine_usr` (function, line 1637) `static int determine_usr(void)`
  - `run_generator` (function, line 1647) `static int run_generator(void)`
  - `run` (function, line 1699) `static int run(int argc, char **argv)`

## src/getty-generator/getty-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_getty_impl` (function, line 35) `static int add_getty_impl(const char *tty, const char *path, const char *type, const char *unit_p...`
  - `add_serial_getty` (function, line 57) `static int add_serial_getty(const char *path)`
  - `add_container_getty` (function, line 62) `static int add_container_getty(const char *tty_or_path)`
  - `verify_tty` (function, line 76) `static int verify_tty(const char *path)`
  - `run_container` (function, line 95) `static int run_container(void)`
  - `add_credential_gettys` (function, line 129) `static int add_credential_gettys(void)`
  - `FOREACH_ELEMENT` (function, line 141) `FOREACH_ELEMENT(t, table)`
  - `parse_getty_sources` (function, line 179) `static int parse_getty_sources(const char *s, GettySourceFlag *ret)`
  - `FOREACH_ELEMENT` (function, line 217) `FOREACH_ELEMENT(i, table)
                        if (streq(word, i->str))`
  - `parse_proc_cmdline_item` (function, line 231) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_env` (function, line 245) `static void parse_env(void)`
  - `parse_credentials` (function, line 260) `static void parse_credentials(void)`
  - `run` (function, line 274) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/gpt-auto-generator/gpt-auto-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_cryptsetup` (function, line 68) `static int add_cryptsetup(
                const char *id,
                const char *what,
    ...`
  - `add_veritysetup` (function, line 189) `static int add_veritysetup(
                const char *id,
                const char *data_what...`
  - `add_mount` (function, line 301) `static int add_mount(
                const char *id,
                const char *what,
         ...`
  - `path_is_busy` (function, line 427) `static int path_is_busy(const char *where)`
  - `add_partition_mount` (function, line 458) `static int add_partition_mount(
                PartitionDesignator d,
                DissectedP...`
  - `add_partition_swap` (function, line 498) `static int add_partition_swap(DissectedPartition *p)`
  - `add_automount` (function, line 559) `static int add_automount(
                const char *id,
                const char *what,
     ...`
  - `add_partition_xbootldr` (function, line 614) `static int add_partition_xbootldr(DissectedPartition *p)`
  - `add_partition_esp` (function, line 650) `static int add_partition_esp(DissectedPartition *p, bool has_xbootldr)`
  - `add_partition_esp` (function, line 711) `static int add_partition_esp(DissectedPartition *p, bool has_xbootldr)`
  - `add_partition_root_rw` (function, line 715) `static int add_partition_root_rw(DissectedPartition *p)`
  - `add_partition_root_growfs` (function, line 751) `static int add_partition_root_growfs(DissectedPartition *p)`
  - `add_partition_root_flags` (function, line 766) `static int add_partition_root_flags(DissectedPartition *p)`
  - `add_root_cryptsetup` (function, line 780) `static int add_root_cryptsetup(void)`
  - `add_root_mount` (function, line 818) `static int add_root_mount(void)`
  - `add_usr_mount` (function, line 927) `static int add_usr_mount(void)`
  - `process_loader_partitions` (function, line 1019) `static int process_loader_partitions(DissectedPartition *esp, DissectedPartition *xbootldr)`
  - `enumerate_partitions` (function, line 1077) `static int enumerate_partitions(dev_t devnum)`
  - `add_mounts` (function, line 1154) `static int add_mounts(void)`
  - `parse_proc_cmdline_item` (function, line 1172) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `run` (function, line 1304) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `LOADER_PARTITION_IDLE_USEC` (macro, line 66)

## src/hwdb/hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_query` (function, line 17) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_update` (function, line 21) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 56) `static int parse_argv(int argc, char *argv[])`
  - `hwdb_main` (function, line 107) `static int hwdb_main(int argc, char *argv[])`
  - `run` (function, line 117) `static int run(int argc, char *argv[])`

## src/id128/id128.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_new` (function, line 28) `static int verb_new(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_machine_id` (function, line 33) `static int verb_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_boot_id` (function, line 49) `static int verb_boot_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_invocation_id` (function, line 65) `static int verb_invocation_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_var_uuid` (function, line 81) `static int verb_var_uuid(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_one` (function, line 96) `static int show_one(Table **table, const char *name, sd_id128_t uuid, bool first)`
  - `verb_show` (function, line 139) `static int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 192) `static int help(void)`
  - `parse_argv` (function, line 229) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 238) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 294) `static int run(int argc, char *argv[])`

## src/include/musl/gnu/libc-version.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `gnu_get_libc_version` (function, line 5) `static inline const char* gnu_get_libc_version(void)`

## src/include/musl/netinet/if_ether.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ether_arp` (struct, line 22)
  - `arp_hrd` (macro, line 29)
  - `arp_pro` (macro, line 30)
  - `arp_hln` (macro, line 31)
  - `arp_pln` (macro, line 32)
  - `arp_op` (macro, line 33)

## src/include/override/netinet/in.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `INET_ADDRSTRLEN` (macro, line 10)
  - `INET6_ADDRSTRLEN` (macro, line 12)
  - `IN6ADDR_ANY_INIT` (macro, line 16)
  - `IN6ADDR_LOOPBACK_INIT` (macro, line 17)

## src/include/uapi/linux/hdlc/ioctl.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `__HDLC_IOCTL_H__` (macro, line 3)
  - `GENERIC_HDLC_VERSION` (macro, line 4)
  - `CLOCK_DEFAULT` (macro, line 7)
  - `CLOCK_EXT` (macro, line 9)
  - `CLOCK_INT` (macro, line 10)
  - `CLOCK_TXINT` (macro, line 11)
  - `CLOCK_TXFROMRX` (macro, line 12)
  - `ENCODING_DEFAULT` (macro, line 13)
  - `ENCODING_NRZ` (macro, line 16)
  - `ENCODING_NRZI` (macro, line 17)
  - `ENCODING_FM_MARK` (macro, line 18)
  - `ENCODING_FM_SPACE` (macro, line 19)
  - `ENCODING_MANCHESTER` (macro, line 20)
  - `PARITY_DEFAULT` (macro, line 21)
  - `PARITY_NONE` (macro, line 24)
  - `PARITY_CRC16_PR0` (macro, line 25)
  - `PARITY_CRC16_PR1` (macro, line 26)
  - `PARITY_CRC16_PR0_CCITT` (macro, line 27)
  - `PARITY_CRC16_PR1_CCITT` (macro, line 28)
  - `PARITY_CRC32_PR0_CCITT` (macro, line 29)
  - `PARITY_CRC32_PR1_CCITT` (macro, line 30)
  - `LMI_DEFAULT` (macro, line 31)
  - `LMI_NONE` (macro, line 33)
  - `LMI_ANSI` (macro, line 34)
  - `LMI_CCITT` (macro, line 35)
  - `LMI_CISCO` (macro, line 36)

## src/include/uapi/linux/netfilter_ipv4/ip_tables.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `ipt_ip` (struct, line 69)
  - `ipt_entry` (struct, line 104)
  - `ipt_icmp` (struct, line 145)
  - `ipt_getinfo` (struct, line 155)
  - `ipt_replace` (struct, line 177)
  - `ipt_get_entries` (struct, line 208)
  - `ipt_get_target` (function, line 220) `static __inline__ struct xt_entry_target *
ipt_get_target(struct ipt_entry *e)`
  - `_IPTABLES_H` (macro, line 17)
  - `IPT_FUNCTION_MAXNAMELEN` (macro, line 25)
  - `IPT_TABLE_MAXNAMELEN` (macro, line 27)
  - `ipt_match` (macro, line 28)
  - `ipt_target` (macro, line 29)
  - `ipt_table` (macro, line 30)
  - `ipt_get_revision` (macro, line 31)
  - `ipt_entry_match` (macro, line 32)
  - `ipt_entry_target` (macro, line 33)
  - `ipt_standard_target` (macro, line 34)
  - `ipt_error_target` (macro, line 35)
  - `ipt_counters` (macro, line 36)
  - `IPT_CONTINUE` (macro, line 37)
  - `IPT_RETURN` (macro, line 38)
  - `ipt_udp` (macro, line 42)
  - `ipt_tcp` (macro, line 43)
  - `IPT_TCP_INV_SRCPT` (macro, line 44)
  - `IPT_TCP_INV_DSTPT` (macro, line 45)
  - `IPT_TCP_INV_FLAGS` (macro, line 46)
  - `IPT_TCP_INV_OPTION` (macro, line 47)
  - `IPT_TCP_INV_MASK` (macro, line 48)
  - `IPT_UDP_INV_SRCPT` (macro, line 49)
  - `IPT_UDP_INV_DSTPT` (macro, line 50)
  - `IPT_UDP_INV_MASK` (macro, line 51)
  - `ipt_counters_info` (macro, line 54)
  - `IPT_STANDARD_TARGET` (macro, line 56)
  - `IPT_ERROR_TARGET` (macro, line 58)
  - `IPT_MATCH_ITERATE` (macro, line 61)
  - `IPT_ENTRY_ITERATE` (macro, line 65)
  - `IPT_F_FRAG` (macro, line 87)
  - `IPT_F_GOTO` (macro, line 88)
  - `IPT_F_MASK` (macro, line 89)
  - `IPT_INV_VIA_IN` (macro, line 92)
  - `IPT_INV_VIA_OUT` (macro, line 93)
  - `IPT_INV_TOS` (macro, line 94)
  - `IPT_INV_SRCIP` (macro, line 95)
  - `IPT_INV_DSTIP` (macro, line 96)
  - `IPT_INV_FRAG` (macro, line 97)
  - `IPT_INV_PROTO` (macro, line 98)
  - `IPT_INV_MASK` (macro, line 99)
  - `IPT_BASE_CTL` (macro, line 132)
  - `IPT_SO_SET_REPLACE` (macro, line 133)
  - `IPT_SO_SET_ADD_COUNTERS` (macro, line 135)
  - `IPT_SO_SET_MAX` (macro, line 136)
  - `IPT_SO_GET_INFO` (macro, line 137)
  - `IPT_SO_GET_ENTRIES` (macro, line 139)
  - `IPT_SO_GET_REVISION_MATCH` (macro, line 140)
  - `IPT_SO_GET_REVISION_TARGET` (macro, line 141)
  - `IPT_SO_GET_MAX` (macro, line 142)
  - `IPT_ICMP_INV` (macro, line 152)

## src/include/uapi/linux/sched/types.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `sched_attr` (struct, line 98)
  - `_LINUX_SCHED_TYPES_H` (macro, line 3)
  - `SCHED_ATTR_SIZE_VER0` (macro, line 6)
  - `SCHED_ATTR_SIZE_VER1` (macro, line 8)
- Imported by: `src/ukify/ukify.py`, `test/integration-tests/integration-test-wrapper.py`

## src/keyutil/keyutil.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 38) `static int help(void)`
  - `verb_help` (function, line 83) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 87) `static int parse_argv(int argc, char *argv[])`
  - `verb_validate` (function, line 198) `static int verb_validate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_extract_public` (function, line 253) `static int verb_extract_public(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_extract_certificate` (function, line 320) `static int verb_extract_certificate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pkcs7` (function, line 347) `static int verb_pkcs7(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 430) `static int run(int argc, char *argv[])`

## src/libsystemd/sd-common/sd-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-daemon/sd-daemon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unsetenv_listen` (function, line 33) `static void unsetenv_listen(bool unset_environment)`
  - `sd_listen_fds` (function, line 43) `_public_ int sd_listen_fds(int unset_environment)`
  - `sd_listen_fds_with_names` (function, line 110) `_public_ int sd_listen_fds_with_names(int unset_environment, char ***ret_names)`
  - `sd_is_fifo` (function, line 149) `_public_ int sd_is_fifo(int fd, const char *path)`
  - `sd_is_special` (function, line 177) `_public_ int sd_is_special(int fd, const char *path)`
  - `is_socket_internal` (function, line 210) `static int is_socket_internal(int fd, int type, int listening)`
  - `sd_is_socket` (function, line 253) `_public_ int sd_is_socket(int fd, int family, int type, int listening)`
  - `sd_is_socket_inet` (function, line 279) `_public_ int sd_is_socket_inet(int fd, int family, int type, int listening, uint16_t port)`
  - `sd_is_socket_sockaddr` (function, line 317) `_public_ int sd_is_socket_sockaddr(int fd, int type, const struct sockaddr* addr, unsigned addr_l...`
  - `sd_is_socket_unix` (function, line 375) `_public_ int sd_is_socket_unix(int fd, int type, int listening, const char *path, size_t length)`
  - `sd_is_mq` (function, line 418) `_public_ int sd_is_mq(int fd, const char *path)`
  - `vsock_bind_privileged_port` (function, line 457) `static int vsock_bind_privileged_port(int fd)`
  - `pid_notify_with_fds_internal` (function, line 474) `static int pid_notify_with_fds_internal(
                pid_t pid,
                const char *s...`
  - `unsetenv_notify` (function, line 644) `static void unsetenv_notify(bool unset_environment)`
  - `sd_pid_notify_with_fds` (function, line 651) `_public_ int sd_pid_notify_with_fds(
                pid_t pid,
                int unset_environ...`
  - `sd_pid_notify_barrier` (function, line 665) `_public_ int sd_pid_notify_barrier(pid_t pid, int unset_environment, uint64_t timeout)`
  - `sd_notify_barrier` (function, line 693) `_public_ int sd_notify_barrier(int unset_environment, uint64_t timeout)`
  - `sd_pid_notify` (function, line 697) `_public_ int sd_pid_notify(pid_t pid, int unset_environment, const char *state)`
  - `sd_notify` (function, line 701) `_public_ int sd_notify(int unset_environment, const char *state)`
  - `sd_pid_notifyf` (function, line 705) `_public_ int sd_pid_notifyf(pid_t pid, int unset_environment, const char *format, ...)`
  - `sd_notifyf` (function, line 729) `_public_ int sd_notifyf(int unset_environment, const char *format, ...)`
  - `sd_pid_notifyf_with_fds` (function, line 753) `_public_ int sd_pid_notifyf_with_fds(
                pid_t pid,
                int unset_enviro...`
  - `sd_pidfd_get_inode_id` (function, line 782) `_public_ int sd_pidfd_get_inode_id(int pidfd, uint64_t *ret)`
  - `sd_booted` (function, line 803) `_public_ int sd_booted(void)`
  - `unsetenv_watchdog` (function, line 818) `static void unsetenv_watchdog(bool unset_environment)`
  - `sd_watchdog_enabled` (function, line 826) `_public_ int sd_watchdog_enabled(int unset_environment, uint64_t *usec)`
  - `SNDBUF_SIZE` (macro, line 31)

## src/machine-id-setup/machine-id-setup-main.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 57) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 137) `static int run(int argc, char *argv[])`

## src/measure/measure-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PcrState` (struct, line 397)
  - `free_sections` (function, line 58) `static void free_sections(char*(*sections)[_UNIFIED_SECTION_MAX])`
  - `help` (function, line 65) `static int help(void)`
  - `verb_help` (function, line 129) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `normalize_phase` (function, line 133) `static char *normalize_phase(const char *s)`
  - `parse_argv` (function, line 148) `static int parse_argv(int argc, char *argv[])`
  - `pcr_state_free_all` (function, line 404) `static void pcr_state_free_all(PcrState **pcr_state)`
  - `evp_md_ctx_free_all` (function, line 419) `static void evp_md_ctx_free_all(EVP_MD_CTX **md[])`
  - `pcr_state_extend` (function, line 431) `static int pcr_state_extend(PcrState *pcr_state, const void *data, size_t sz)`
  - `measure_kernel` (function, line 467) `static int measure_kernel(PcrState *pcr_states, size_t n)`
  - `measure_phase` (function, line 589) `static int measure_phase(PcrState *pcr_states, size_t n, const char *phase)`
  - `STRV_FOREACH` (function, line 604) `STRV_FOREACH(word, l)`
  - `pcr_states_allocate` (function, line 637) `static int pcr_states_allocate(PcrState **ret)`
  - `STRV_FOREACH` (function, line 647) `STRV_FOREACH(d, arg_banks)`
  - `pcr_states_save` (function, line 678) `static int pcr_states_save(PcrState *pcr_states, size_t n)`
  - `pcr_states_restore` (function, line 698) `static void pcr_states_restore(PcrState *pcr_states, size_t n)`
  - `verb_calculate` (function, line 711) `static int verb_calculate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 742) `STRV_FOREACH(phase, arg_phase)`
  - `build_policy_digest` (function, line 801) `static int build_policy_digest(bool sign)`
  - `STRV_FOREACH` (function, line 910) `STRV_FOREACH(phase, arg_phase)`
  - `verb_sign` (function, line 992) `static int verb_sign(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_policy_digest` (function, line 996) `static int verb_policy_digest(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `compare_reported_pcr_nr` (function, line 1000) `static int compare_reported_pcr_nr(uint32_t pcr, const char *varname, const char *description)`
  - `validate_stub` (function, line 1022) `static int validate_stub(void)`
  - `STRV_FOREACH` (function, line 1042) `STRV_FOREACH(bank, arg_banks)`
  - `verb_status` (function, line 1065) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1073) `STRV_FOREACH(bank, arg_banks)`
  - `measure_main` (function, line 1149) `static int measure_main(int argc, char *argv[])`
  - `run` (function, line 1162) `static int run(int argc, char *argv[])`
  - `BUFFER_SIZE` (macro, line 465)

## src/modules-load/modules-load.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `modules_list_append_suffix` (function, line 35) `static int modules_list_append_suffix(OrderedSet **module_set, char *modp)`
  - `modules_list_append_dup` (function, line 62) `static int modules_list_append_dup(OrderedSet **module_set, const char *module)`
  - `parse_proc_cmdline_item` (function, line 73) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `apply_file` (function, line 89) `static int apply_file(FILE *f, const char *filename, OrderedSet **module_set)`
  - `apply_file_from_path` (function, line 115) `static int apply_file_from_path(const char *path, OrderedSet **module_set)`
  - `apply_conf_file` (function, line 129) `static int apply_conf_file(ConfFile *c, OrderedSet **module_set)`
  - `do_direct_probe` (function, line 143) `static int do_direct_probe(OrderedSet *module_set)`
  - `ORDERED_SET_FOREACH` (function, line 152) `ORDERED_SET_FOREACH(module, module_set)`
  - `enqueue_module_to_load` (function, line 161) `static int enqueue_module_to_load(int sock, const char *module)`
  - `dequeue_module_to_load` (function, line 174) `static int dequeue_module_to_load(int sock, char *buffer, size_t buffer_len)`
  - `run_prober` (function, line 195) `static int run_prober(int sock)`
  - `prober_thread` (function, line 227) `static void *prober_thread(void *arg)`
  - `create_worker_threads` (function, line 232) `static int create_worker_threads(size_t n_threads, void *arg, pthread_t **ret_threads, size_t *re...`
  - `destroy_worker_threads` (function, line 277) `static int destroy_worker_threads(pthread_t **threads, size_t n_threads)`
  - `determine_num_worker_threads` (function, line 299) `static unsigned determine_num_worker_threads(unsigned n_modules)`
  - `help` (function, line 331) `static int help(void)`
  - `parse_argv` (function, line 348) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 383) `static int run(int argc, char *argv[])`
  - `MODULE_NAME_MAX_LEN` (macro, line 28)

## src/mount/mount-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_where` (function, line 86) `static int parse_where(const char *input, char **ret_where)`
  - `help` (function, line 110) `static int help(void)`
  - `parse_argv` (function, line 167) `static int parse_argv(int argc, char *argv[])`
  - `transient_unit_set_properties` (function, line 529) `static int transient_unit_set_properties(sd_bus_message *m, UnitType t, char **properties)`
  - `transient_mount_set_properties` (function, line 568) `static int transient_mount_set_properties(sd_bus_message *m)`
  - `transient_automount_set_properties` (function, line 649) `static int transient_automount_set_properties(sd_bus_message *m)`
  - `start_transient_mount` (function, line 667) `static int start_transient_mount(sd_bus *bus)`
  - `start_transient_automount` (function, line 739) `static int start_transient_automount(sd_bus *bus)`
  - `find_mount_points_by_source` (function, line 843) `static int find_mount_points_by_source(const char *what, char ***ret)`
  - `find_loop_device` (function, line 887) `static int find_loop_device(const char *backing_file, sd_device **ret)`
  - `FOREACH_DEVICE` (function, line 914) `FOREACH_DEVICE(e, dev)`
  - `stop_mount` (function, line 933) `static int stop_mount(sd_bus *bus, const char *where, const char *suffix)`
  - `stop_mounts` (function, line 993) `static int stop_mounts(sd_bus *bus, const char *where)`
  - `umount_by_device` (function, line 1018) `static int umount_by_device(sd_bus *bus, sd_device *dev)`
  - `umount_by_device_node` (function, line 1043) `static int umount_by_device_node(sd_bus *bus, const char *node)`
  - `umount_loop` (function, line 1066) `static int umount_loop(sd_bus *bus, const char *backing_file)`
  - `action_umount` (function, line 1079) `static int action_umount(sd_bus *bus, int argc, char **argv)`
  - `acquire_mount_type` (function, line 1145) `static int acquire_mount_type(sd_device *d)`
  - `acquire_mount_options` (function, line 1164) `static int acquire_mount_options(sd_device *d)`
  - `get_label` (function, line 1183) `static const char* get_label(sd_device *d)`
  - `acquire_mount_where` (function, line 1197) `static int acquire_mount_where(sd_device *d)`
  - `acquire_mount_where_for_loop_dev` (function, line 1241) `static int acquire_mount_where_for_loop_dev(sd_device *dev)`
  - `acquire_description` (function, line 1275) `static int acquire_description(sd_device *d)`
  - `acquire_removable` (function, line 1303) `static int acquire_removable(sd_device *d)`
  - `discover_loop_backing_file` (function, line 1351) `static int discover_loop_backing_file(void)`
  - `discover_device` (function, line 1403) `static int discover_device(void)`
  - `list_devices` (function, line 1451) `static int list_devices(void)`
  - `FOREACH_DEVICE` (function, line 1493) `FOREACH_DEVICE(e, d)`
  - `run` (function, line 1552) `static int run(int argc, char* argv[])`

## src/mstack/mstack-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 42) `static int help(void)`
  - `parse_argv` (function, line 81) `static int parse_argv(int argc, char *argv[])`
  - `parse_argv_as_mount_helper` (function, line 240) `static int parse_argv_as_mount_helper(int argc, char *argv[])`
  - `inspect_mstack` (function, line 314) `static int inspect_mstack(void)`
  - `FOREACH_ARRAY` (function, line 332) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mount_mstack` (function, line 353) `static int mount_mstack(void)`
  - `umount_mstack` (function, line 376) `static int umount_mstack(void)`
  - `run` (function, line 409) `static int run(int argc, char *argv[])`

## src/mute-console/mute-console.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 133)
  - `help` (function, line 30) `static int help(void)`
  - `parse_argv` (function, line 53) `static int parse_argv(int argc, char *argv[])`
  - `set_show_status` (function, line 115) `static int set_show_status(const char *value)`
  - `mute_pid1` (function, line 142) `static int mute_pid1(Context *c)`
  - `unmute_pid1` (function, line 163) `static int unmute_pid1(Context *c)`
  - `mute_kernel` (function, line 183) `static int mute_kernel(Context *c)`
  - `unmute_kernel` (function, line 221) `static int unmute_kernel(Context *c)`
  - `vl_on_disconnect` (function, line 250) `static void vl_on_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `vl_method_mute` (function, line 266) `static int vl_method_mute(
                sd_varlink *link,
                sd_json_variant *par...`
  - `vl_server` (function, line 321) `static int vl_server(void)`
  - `run` (function, line 353) `static int run(int argc, char* argv[])`

## src/notify/notify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 58) `static int help(void)`
  - `get_manager_pid` (function, line 85) `static int get_manager_pid(PidRef *ret)`
  - `pidref_parent_if_applicable` (function, line 126) `static int pidref_parent_if_applicable(PidRef *ret)`
  - `parse_argv` (function, line 152) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 163) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `on_notify_socket` (function, line 362) `static int on_notify_socket(sd_event_source *s, int fd, unsigned event, void *userdata)`
  - `on_child` (function, line 397) `static int on_child(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `action_fork` (function, line 424) `static int action_fork(char *const *_command)`
  - `run` (function, line 524) `static int run(int argc, char* argv[])`

## src/nss-myhostname/nss-myhostname.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_nss_myhostname_gethostbyname4_r` (function, line 29) `enum nss_status _nss_myhostname_gethostbyname4_r(
                const char *name,
             ...`
  - `fill_in_hostent` (function, line 177) `static enum nss_status fill_in_hostent(
                const char *canonical, const char *additi...`
  - `_nss_myhostname_gethostbyname3_r` (function, line 313) `enum nss_status _nss_myhostname_gethostbyname3_r(
                const char *name,
             ...`
  - `_nss_myhostname_gethostbyaddr2_r` (function, line 410) `enum nss_status _nss_myhostname_gethostbyaddr2_r(
                const void* addr, socklen_t len...`
  - `LOCALADDRESS_IPV4` (macro, line 23)
  - `LOCALADDRESS_IPV6` (macro, line 25)

## src/nss-mymachines/nss-mymachines.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `count_addresses` (function, line 23) `static int count_addresses(sd_bus_message *m, int af, unsigned *ret)`
  - `avoid_deadlock` (function, line 61) `static bool avoid_deadlock(void)`
  - `_nss_mymachines_gethostbyname4_r` (function, line 75) `enum nss_status _nss_mymachines_gethostbyname4_r(
                const char *name,
             ...`
  - `_nss_mymachines_gethostbyname3_r` (function, line 225) `enum nss_status _nss_mymachines_gethostbyname3_r(
                const char *name,
             ...`
  - `_nss_mymachines_getpwnam_r` (function, line 391) `enum nss_status _nss_mymachines_getpwnam_r(
                const char *name,
                str...`
  - `_nss_mymachines_getpwuid_r` (function, line 400) `enum nss_status _nss_mymachines_getpwuid_r(
                uid_t uid,
                struct pas...`
  - `_nss_mymachines_getgrnam_r` (function, line 409) `enum nss_status _nss_mymachines_getgrnam_r(
                const char *name,
                str...`
  - `_nss_mymachines_getgrgid_r` (function, line 418) `enum nss_status _nss_mymachines_getgrgid_r(
                gid_t gid,
                struct gro...`

## src/nss-resolve/nss-resolve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ResolveHostnameReply` (struct, line 96)
  - `AddressParameters` (struct, line 116)
  - `ResolveAddressReply` (struct, line 552)
  - `NameParameters` (struct, line 569)
  - `error_shall_fallback` (function, line 25) `static bool error_shall_fallback(const char *error_id)`
  - `error_shall_try_again` (function, line 38) `static bool error_shall_try_again(const char *error_id)`
  - `connect_to_resolved` (function, line 48) `static int connect_to_resolved(sd_varlink **ret)`
  - `ifindex_to_scopeid` (function, line 64) `static uint32_t ifindex_to_scopeid(int family, const void *a, int ifindex)`
  - `json_dispatch_family` (function, line 78) `static int json_dispatch_family(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `resolve_hostname_reply_destroy` (function, line 101) `static void resolve_hostname_reply_destroy(ResolveHostnameReply *p)`
  - `json_dispatch_address` (function, line 122) `static int json_dispatch_address(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 137) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `query_flag` (function, line 165) `static uint64_t query_flag(
                const char *name,
                const int value,
  ...`
  - `query_flags` (function, line 180) `static uint64_t query_flags(void)`
  - `query_ifindex` (function, line 191) `static int query_ifindex(void)`
  - `_nss_resolve_gethostbyname4_r` (function, line 208) `enum nss_status _nss_resolve_gethostbyname4_r(
                const char *name,
                ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 269) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 306) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `_nss_resolve_gethostbyname3_r` (function, line 367) `enum nss_status _nss_resolve_gethostbyname3_r(
                const char *name,
                ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 434) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 480) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `resolve_address_reply_destroy` (function, line 556) `static void resolve_address_reply_destroy(ResolveAddressReply *p)`
  - `name_parameters_destroy` (function, line 573) `static void name_parameters_destroy(NameParameters *p)`
  - `_nss_resolve_gethostbyaddr2_r` (function, line 585) `enum nss_status _nss_resolve_gethostbyaddr2_r(
                const void* addr, socklen_t len,
 ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 653) `JSON_VARIANT_ARRAY_FOREACH(entry, p.names)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 695) `JSON_VARIANT_ARRAY_FOREACH(entry, p.names)`

## src/path/path-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `order_cmp` (function, line 116) `static int order_cmp(const size_t *a, const size_t *b)`
  - `list_paths` (function, line 122) `static int list_paths(void)`
  - `print_path` (function, line 153) `static int print_path(const char *n)`
  - `help` (function, line 172) `static int help(void)`
  - `parse_argv` (function, line 195) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 243) `static int run(int argc, char* argv[])`

## src/pcrextend/pcrextend.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodExtendParameters` (struct, line 369)
  - `help` (function, line 44) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 81) `static int parse_argv(int argc, char *argv[])`
  - `determine_banks` (function, line 237) `static int determine_banks(Tpm2Context *c, unsigned target_pcr_nr)`
  - `escape_and_truncate_data` (function, line 254) `static int escape_and_truncate_data(const void *data, size_t size, char **ret)`
  - `extend_pcr_now` (function, line 276) `static int extend_pcr_now(
                unsigned pcr,
                const void *data,
      ...`
  - `extend_nvpcr_now` (function, line 320) `static int extend_nvpcr_now(
                const char *name,
                const void *data,
...`
  - `method_extend_parameters_done` (function, line 376) `static void method_extend_parameters_done(MethodExtendParameters *p)`
  - `vl_method_extend` (function, line 384) `static int vl_method_extend(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_server` (function, line 444) `static int vl_server(void)`
  - `run` (function, line 467) `static int run(int argc, char *argv[])`
  - `EXTENSION_STRING_SAFE_LIMIT` (macro, line 42)

## src/pstore/pstore.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PStoreEntry` (struct, line 70)
  - `PStoreList` (struct, line 78)
  - `parse_config` (function, line 51) `static int parse_config(void)`
  - `pstore_entries_reset` (function, line 82) `static void pstore_entries_reset(PStoreList *list)`
  - `compare_pstore_entries` (function, line 89) `static int compare_pstore_entries(const PStoreEntry *a, const PStoreEntry *b)`
  - `move_file` (function, line 93) `static int move_file(PStoreEntry *pe, const char *subdir1, const char *subdir2)`
  - `append_dmesg` (function, line 150) `static int append_dmesg(PStoreEntry *pe, const char *subdir1, const char *subdir2)`
  - `process_dmesg_files` (function, line 180) `static int process_dmesg_files(PStoreList *list)`
  - `list_files` (function, line 267) `static int list_files(PStoreList *list, const char *sourcepath)`
  - `FOREACH_DIRENT` (function, line 275) `FOREACH_DIRENT(de, dirp, return log_error_errno(errno, "Failed to iterate through %s: %m", source...`
  - `run` (function, line 307) `static int run(int argc, char *argv[])`

## src/ptyfwd/ptyfwd-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 56) `static int parse_argv(int argc, char *argv[])`
  - `pty_forward_handler` (function, line 122) `static int pty_forward_handler(PTYForward *f, int rcode, void *userdata)`
  - `helper_on_exit` (function, line 138) `static int helper_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `run` (function, line 143) `static int run(int argc, char *argv[])`

## src/quotacheck/quotacheck.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 31) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 48) `static void parse_credentials(void)`
  - `run` (function, line 62) `static int run(int argc, char *argv[])`

## src/random-seed/random-seed-tool.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `may_credit` (function, line 45) `static CreditEntropy may_credit(int seed_fd)`
  - `random_seed_size` (function, line 102) `static int random_seed_size(int seed_fd, size_t *ret_size)`
  - `load_machine_id` (function, line 120) `static void load_machine_id(int urandom_fd)`
  - `load_seed_file` (function, line 141) `static int load_seed_file(
                int seed_fd,
                int urandom_fd,
         ...`
  - `save_seed_file` (function, line 217) `static int save_seed_file(
                int seed_fd,
                int urandom_fd,
         ...`
  - `help` (function, line 298) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 332) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 371) `static int run(int argc, char *argv[])`

## src/remount-fs/remount-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `track_pid` (function, line 24) `static int track_pid(Hashmap **h, const char *path, pid_t pid)`
  - `do_remount` (function, line 44) `static int do_remount(const char *path, bool force_rw, Hashmap **pids)`
  - `remount_by_fstab` (function, line 73) `static int remount_by_fstab(Hashmap **ret_pids)`
  - `run` (function, line 120) `static int run(int argc, char *argv[])`

## src/repart/repart.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PartitionMountPoint` (struct, line 302)
  - `PartitionEncryptedVolume` (struct, line 318)
  - `CopyFiles` (struct, line 336)
  - `Subvolume` (struct, line 393)
  - `Partition` (struct, line 410)
  - `FreeArea` (struct, line 511)
  - `Context` (struct, line 517)
  - `DecryptedPartitionTarget` (struct, line 4827)
  - `RunParameters` (struct, line 10418)
  - `partition_mountpoint_free_many` (function, line 306) `static void partition_mountpoint_free_many(PartitionMountPoint *f, size_t n)`
  - `FOREACH_ARRAY` (function, line 309) `FOREACH_ARRAY(i, f, n)`
  - `partition_encrypted_volume_free` (function, line 324) `static PartitionEncryptedVolume* partition_encrypted_volume_free(PartitionEncryptedVolume *c)`
  - `copy_files_free_many` (function, line 341) `static void copy_files_free_many(CopyFiles *f, size_t n)`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(i, f, n)`
  - `subvolume_flags_from_string_one` (function, line 352) `static BtrfsSubvolFlags subvolume_flags_from_string_one(const char *s)`
  - `subvolume_flags_from_string` (function, line 366) `static BtrfsSubvolFlags subvolume_flags_from_string(const char *s)`
  - `subvolume_free` (function, line 397) `static Subvolume* subvolume_free(Subvolume *s)`
  - `determine_grain_size` (function, line 620) `static uint64_t determine_grain_size(uint64_t sector_size)`
  - `round_down_size` (function, line 633) `static uint64_t round_down_size(uint64_t v, uint64_t p)`
  - `round_up_size` (function, line 637) `static uint64_t round_up_size(uint64_t v, uint64_t p)`
  - `calculate_verity_hash_size` (function, line 649) `static int calculate_verity_hash_size(
                uint64_t data_bytes,
                uint6...`
  - `partition_new` (function, line 695) `static Partition *partition_new(Context *c)`
  - `partition_unlink_supplement` (function, line 733) `static void partition_unlink_supplement(Partition *p)`
  - `partition_free` (function, line 755) `static Partition* partition_free(Partition *p)`
  - `partition_foreignize` (function, line 807) `static void partition_foreignize(Partition *p)`
  - `partition_type_exclude` (function, line 861) `static bool partition_type_exclude(const GptPartitionType *type)`
  - `partition_type_defer` (function, line 872) `static bool partition_type_defer(const GptPartitionType *type)`
  - `partition_unlink_and_free` (function, line 880) `static Partition* partition_unlink_and_free(Context *context, Partition *p)`
  - `context_new` (function, line 894) `static Context* context_new(
                char **definitions,
                EmptyMode empty,...`
  - `context_free_free_areas` (function, line 925) `static void context_free_free_areas(Context *context)`
  - `context_free` (function, line 935) `static Context* context_free(Context *context)`
  - `context_disarm_auto_removal` (function, line 969) `static void context_disarm_auto_removal(Context *context)`
  - `context_add_free_area` (function, line 979) `static int context_add_free_area(
                Context *context,
                uint64_t size...`
  - `partition_drop_or_foreignize` (function, line 1009) `static void partition_drop_or_foreignize(Partition *p)`
  - `context_drop_or_foreignize_one_priority` (function, line 1032) `static bool context_drop_or_foreignize_one_priority(Context *context)`
  - `LIST_FOREACH` (function, line 1035) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 1047) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_fs_sector_size` (function, line 1063) `static uint64_t partition_fs_sector_size(const Context *c, const Partition *p)`
  - `partition_fstype_min_size` (function, line 1080) `static uint64_t partition_fstype_min_size(const Context *c, const Partition *p)`
  - `partition_min_size` (function, line 1095) `static uint64_t partition_min_size(const Context *context, const Partition *p)`
  - `partition_max_size` (function, line 1151) `static uint64_t partition_max_size(const Context *context, const Partition *p)`
  - `partition_min_padding` (function, line 1182) `static uint64_t partition_min_padding(const Partition *p)`
  - `partition_max_padding` (function, line 1191) `static uint64_t partition_max_padding(const Partition *p)`
  - `partition_min_size_with_padding` (function, line 1196) `static uint64_t partition_min_size_with_padding(Context *context, const Partition *p)`
  - `free_area_available` (function, line 1218) `static uint64_t free_area_available(const FreeArea *a)`
  - `free_area_current_end` (function, line 1227) `static uint64_t free_area_current_end(Context *context, const FreeArea *a)`
  - `free_area_min_end` (function, line 1241) `static uint64_t free_area_min_end(Context *context, const FreeArea *a)`
  - `free_area_available_for_new_partitions` (function, line 1255) `static uint64_t free_area_available_for_new_partitions(Context *context, const FreeArea *a)`
  - `free_area_compare` (function, line 1265) `static int free_area_compare(FreeArea *const *a, FreeArea *const*b, Context *context)`
  - `charge_size` (function, line 1272) `static uint64_t charge_size(Context *context, uint64_t total, uint64_t amount)`
  - `charge_weight` (function, line 1279) `static uint64_t charge_weight(uint64_t total, uint64_t amount)`
  - `context_allocate_partitions` (function, line 1284) `static bool context_allocate_partitions(Context *context, uint64_t *ret_largest_free_area)`
  - `LIST_FOREACH` (function, line 1309) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_unmerge_and_allocate_partitions` (function, line 1350) `static bool context_unmerge_and_allocate_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1359) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 1374) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_weight` (function, line 1391) `static uint32_t partition_weight(const Partition *p)`
  - `partition_padding_weight` (function, line 1396) `static uint32_t partition_padding_weight(const Partition *p)`
  - `context_sum_weights` (function, line 1401) `static int context_sum_weights(Context *context, FreeArea *a, uint64_t *ret)`
  - `LIST_FOREACH` (function, line 1410) `LIST_FOREACH(partitions, p, context->partitions)`
  - `scale_by_weight` (function, line 1428) `static uint64_t scale_by_weight(uint64_t value, uint64_t weight, uint64_t weight_sum)`
  - `context_grow_partitions_phase` (function, line 1464) `static bool context_grow_partitions_phase(
                Context *context,
                Free...`
  - `LIST_FOREACH` (function, line 1483) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_grow_partition_one` (function, line 1575) `static void context_grow_partition_one(Context *context, FreeArea *a, Partition *p, uint64_t *span)`
  - `context_grow_partitions_on_free_area` (function, line 1607) `static int context_grow_partitions_on_free_area(Context *context, FreeArea *a)`
  - `context_grow_partitions` (function, line 1653) `static int context_grow_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1666) `LIST_FOREACH(partitions, p, context->partitions)`
  - `find_first_unused_partno` (function, line 1685) `static uint64_t find_first_unused_partno(Context *context)`
  - `context_place_partitions` (function, line 1702) `static void context_place_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1723) `LIST_FOREACH(partitions, p, context->partitions)`
  - `config_parse_type` (function, line 1758) `static int config_parse_type(
                const char *unit,
                const char *filen...`
  - `config_parse_label` (function, line 1785) `static int config_parse_label(
                const char *unit,
                const char *file...`
  - `config_parse_weight` (function, line 1837) `static int config_parse_weight(
                const char *unit,
                const char *fil...`
  - `config_parse_size4096` (function, line 1871) `static int config_parse_size4096(
                const char *unit,
                const char *f...`
  - `config_parse_block_size` (function, line 1908) `static int config_parse_block_size(
                const char *unit,
                const char ...`
  - `config_parse_fs_sector_size` (function, line 1942) `static int config_parse_fs_sector_size(
                const char *unit,
                const c...`
  - `config_parse_fstype` (function, line 1981) `static int config_parse_fstype(
                const char *unit,
                const char *fil...`
  - `config_parse_copy_files` (function, line 2013) `static int config_parse_copy_files(
                const char *unit,
                const char ...`
  - `config_parse_exclude_files` (function, line 2114) `static int config_parse_exclude_files(
                const char *unit,
                const ch...`
  - `config_parse_copy_blocks` (function, line 2166) `static int config_parse_copy_blocks(
                const char *unit,
                const char...`
  - `config_parse_make_dirs` (function, line 2214) `static int config_parse_make_dirs(
                const char *unit,
                const char *...`
  - `config_parse_make_symlinks` (function, line 2263) `static int config_parse_make_symlinks(
                const char *unit,
                const ch...`
  - `config_parse_subvolumes` (function, line 2321) `static int config_parse_subvolumes(
                const char *unit,
                const char ...`
  - `config_parse_default_subvolume` (function, line 2402) `static int config_parse_default_subvolume(
                const char *unit,
                cons...`
  - `config_parse_gpt_flags` (function, line 2439) `static int config_parse_gpt_flags(
                const char *unit,
                const char *...`
  - `config_parse_uuid` (function, line 2466) `static int config_parse_uuid(
                const char *unit,
                const char *filen...`
  - `config_parse_mountpoint` (function, line 2504) `static int config_parse_mountpoint(
                const char *unit,
                const char ...`
  - `config_parse_encrypted_volume` (function, line 2561) `static int config_parse_encrypted_volume(
                const char *unit,
                const...`
  - `config_parse_tpm2_pcrs` (function, line 2644) `static int config_parse_tpm2_pcrs(
                const char *unit,
                const char *...`
  - `parse_key_file` (function, line 2671) `static int parse_key_file(const char *filename, struct iovec *key)`
  - `config_parse_key_file` (function, line 2692) `static int config_parse_key_file(
                const char *unit,
                const char *f...`
  - `partition_finalize_fstype` (function, line 2722) `static int partition_finalize_fstype(Partition *p, const char *path)`
  - `partition_add_validatefs` (function, line 2750) `static bool partition_add_validatefs(const Partition *p)`
  - `partition_needs_populate` (function, line 2759) `static bool partition_needs_populate(const Partition *p)`
  - `partition_mkfs_flags` (function, line 2770) `static MakeFileSystemFlags partition_mkfs_flags(const Partition *p)`
  - `FOREACH_ARRAY` (function, line 2779) `FOREACH_ARRAY(cf, p->copy_files, p->n_copy_files)
                if (cf->flags & COPY_PRESERVE_F...`
  - `context_notify` (function, line 2788) `static int context_notify(
                Context *c,
                ProgressPhase phase,
     ...`
  - `partition_read_definition` (function, line 2830) `static int partition_read_definition(
                Context *c,
                Partition *p,
 ...`
  - `find_verity_sibling` (function, line 3057) `static int find_verity_sibling(Context *context, Partition *p, VerityMode mode, Partition **ret)`
  - `LIST_FOREACH` (function, line 3071) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_open_and_lock_backing_fd` (function, line 3097) `static int context_open_and_lock_backing_fd(const char *node, int operation, int *backing_fd)`
  - `determine_current_padding` (function, line 3119) `static int determine_current_padding(
                struct fdisk_context *c,
                st...`
  - `verify_regular_or_block` (function, line 3188) `static int verify_regular_or_block(int fd)`
  - `context_copy_from_one` (function, line 3208) `static int context_copy_from_one(Context *context, const char *src)`
  - `context_copy_from` (function, line 3342) `static int context_copy_from(Context *context)`
  - `STRV_FOREACH` (function, line 3347) `STRV_FOREACH(src, arg_copy_from)`
  - `check_cross_def_ranges_valid` (function, line 3356) `static bool check_cross_def_ranges_valid(uint64_t a_min, uint64_t a_max, uint64_t b_min, uint64_t...`
  - `supplement_find_target` (function, line 3366) `static int supplement_find_target(const Context *context, const Partition *supplement, Partition ...`
  - `LIST_FOREACH` (function, line 3373) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_read_definitions` (function, line 3408) `static int context_read_definitions(Context *context)`
  - `STRV_FOREACH` (function, line 3429) `STRV_FOREACH(f, files)`
  - `LIST_FOREACH` (function, line 3453) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 3492) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 3508) `LIST_FOREACH(partitions, p, context->partitions)`
  - `fdisk_ask_cb` (function, line 3538) `static int fdisk_ask_cb(struct fdisk_context *c, struct fdisk_ask *ask, void *data)`
  - `fdisk_set_disklabel_id_by_uuid` (function, line 3557) `static int fdisk_set_disklabel_id_by_uuid(struct fdisk_context *c, sd_id128_t id)`
  - `derive_uuid` (function, line 3571) `static int derive_uuid(sd_id128_t base, const char *token, sd_id128_t *ret)`
  - `derive_salt` (function, line 3593) `static void derive_salt(sd_id128_t base, const char *token, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `context_load_fallback_metrics` (function, line 3599) `static int context_load_fallback_metrics(Context *context)`
  - `context_load_partition_table` (function, line 3608) `static int context_load_partition_table(Context *context)`
  - `LIST_FOREACH` (function, line 3864) `LIST_FOREACH(partitions, pp, context->partitions)`
  - `context_unload_partition_table` (function, line 3985) `static void context_unload_partition_table(Context *context)`
  - `LIST_FOREACH` (function, line 3988) `LIST_FOREACH(partitions, p, context->partitions)`
  - `format_size_change` (function, line 4041) `static int format_size_change(uint64_t from, uint64_t to, char **ret)`
  - `partition_label` (function, line 4063) `static const char *partition_label(const Partition *p)`
  - `volume_label` (function, line 4075) `static int volume_label(const Partition *p, char **ret)`
  - `context_dump_partitions` (function, line 4096) `static int context_dump_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 4155) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_bar_char_process_partition` (function, line 4269) `static int context_bar_char_process_partition(
                Context *context,
                ...`
  - `partition_hint` (function, line 4317) `static int partition_hint(const Partition *p, const char *node, char **ret)`
  - `context_dump_partition_bar` (function, line 4355) `static int context_dump_partition_bar(Context *context)`
  - `LIST_FOREACH` (function, line 4371) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 4406) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_has_roothash` (function, line 4473) `static bool context_has_roothash(Context *context)`
  - `context_dump` (function, line 4481) `static int context_dump(Context *context, bool late)`
  - `context_changed` (function, line 4520) `static bool context_changed(const Context *context)`
  - `LIST_FOREACH` (function, line 4523) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_wipe_range` (function, line 4537) `static int context_wipe_range(Context *context, uint64_t offset, uint64_t size)`
  - `context_wipe_partition` (function, line 4586) `static int context_wipe_partition(Context *context, Partition *p)`
  - `context_discard_range` (function, line 4604) `static int context_discard_range(
                Context *context,
                uint64_t offs...`
  - `context_discard_partition` (function, line 4664) `static int context_discard_partition(Context *context, Partition *p)`
  - `context_discard_gap_after` (function, line 4699) `static int context_discard_gap_after(Context *context, Partition *p)`
  - `LIST_FOREACH` (function, line 4718) `LIST_FOREACH(partitions, q, context->partitions)`
  - `partition_defer` (function, line 4764) `static bool partition_defer(Context *c, const Partition *p)`
  - `context_wipe_and_discard` (function, line 4780) `static int context_wipe_and_discard(Context *context)`
  - `LIST_FOREACH` (function, line 4792) `LIST_FOREACH(partitions, p, context->partitions)`
  - `decrypted_partition_target_free` (function, line 4833) `static DecryptedPartitionTarget* decrypted_partition_target_free(DecryptedPartitionTarget *t)`
  - `partition_target_fd` (function, line 4864) `static int partition_target_fd(PartitionTarget *t)`
  - `partition_target_path` (function, line 4880) `static const char* partition_target_path(PartitionTarget *t)`
  - `partition_target_free` (function, line 4893) `static PartitionTarget* partition_target_free(PartitionTarget *t)`
  - `prepare_temporary_file` (function, line 4907) `static int prepare_temporary_file(Context *context, PartitionTarget *t, uint64_t size)`
  - `loop_device_error_is_fatal` (function, line 4951) `static bool loop_device_error_is_fatal(const Partition *p, int r)`
  - `partition_target_prepare` (function, line 4956) `static int partition_target_prepare(
                Context *context,
                Partition ...`
  - `partition_target_grow` (function, line 5020) `static int partition_target_grow(PartitionTarget *t, uint64_t size)`
  - `partition_target_sync` (function, line 5039) `static int partition_target_sync(Context *context, Partition *p, PartitionTarget *t)`
  - `dmcrypt_integrity_alg_name` (function, line 5085) `static const char* dmcrypt_integrity_alg_name(Partition *p)`
  - `dmcrypt_proper_key_size` (function, line 5101) `static size_t dmcrypt_proper_key_size(Partition *p)`
  - `partition_encrypt` (function, line 5115) `static int partition_encrypt(Context *context, Partition *p, PartitionTarget *target, bool offline)`
  - `partition_format_verity_hash` (function, line 5592) `static int partition_format_verity_hash(
                Context *context,
                Partit...`
  - `sign_verity_roothash` (function, line 5708) `static int sign_verity_roothash(
                Context *context,
                const struct i...`
  - `lookup_verity_settings_by_uuid_pair` (function, line 5753) `static const VeritySettings *lookup_verity_settings_by_uuid_pair(sd_id128_t data_uuid, sd_id128_t...`
  - `partition_format_verity_sig` (function, line 5773) `static int partition_format_verity_sig(Context *context, Partition *p)`
  - `progress_bytes` (function, line 5869) `static int progress_bytes(uint64_t n_bytes, uint64_t bps, void *userdata)`
  - `context_copy_blocks` (function, line 5914) `static int context_copy_blocks(Context *context)`
  - `LIST_FOREACH` (function, line 5921) `LIST_FOREACH(partitions, p, context->partitions)`
  - `add_exclude_path` (function, line 6018) `static int add_exclude_path(const char *path, Hashmap **denylist, DenyType type)`
  - `shallow_join_strv` (function, line 6046) `static int shallow_join_strv(char ***ret, char **a, char **b)`
  - `make_copy_files_denylist` (function, line 6071) `static int make_copy_files_denylist(
                Context *context,
                const Part...`
  - `NULSTR_FOREACH` (function, line 6091) `NULSTR_FOREACH(s, APIVFS_TMP_DIRS_NULSTR)`
  - `STRV_FOREACH` (function, line 6112) `STRV_FOREACH(e, override_exclude_src ?: p->exclude_files_source)`
  - `STRV_FOREACH` (function, line 6121) `STRV_FOREACH(e, override_exclude_tgt ?: p->exclude_files_target)`
  - `LIST_FOREACH` (function, line 6151) `LIST_FOREACH(partitions, q, context->partitions)`
  - `NULSTR_FOREACH` (function, line 6158) `NULSTR_FOREACH(s, sources)`
  - `NULSTR_FOREACH` (function, line 6174) `NULSTR_FOREACH(s, APIVFS_TMP_DIRS_NULSTR)`
  - `add_subvolume_path` (function, line 6191) `static int add_subvolume_path(const char *path, BtrfsSubvolFlags flags, Hashmap **subvolumes)`
  - `make_subvolumes_hashmap` (function, line 6217) `static int make_subvolumes_hashmap(const Partition *p, Hashmap **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6225) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `make_subvolumes_by_source_inode_hashmap` (function, line 6255) `static int make_subvolumes_by_source_inode_hashmap(
                const Partition *p,
         ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6269) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `file_is_denylisted` (function, line 6301) `static int file_is_denylisted(const char *source, Hashmap *denylist)`
  - `do_copy_files` (function, line 6340) `static int do_copy_files(Context *context, Partition *p, const char *root)`
  - `FOREACH_ARRAY` (function, line 6367) `FOREACH_ARRAY(line, copy_files, n_copy_files)`
  - `FOREACH_ARRAY` (function, line 6389) `FOREACH_ARRAY(line, copy_files, n_copy_files)`
  - `do_make_directories` (function, line 6515) `static int do_make_directories(Partition *p, const char *root)`
  - `STRV_FOREACH` (function, line 6533) `STRV_FOREACH(d, override_dirs ?: p->make_directories)`
  - `do_make_symlinks` (function, line 6542) `static int do_make_symlinks(Partition *p, const char *root)`
  - `STRV_FOREACH_PAIR` (function, line 6548) `STRV_FOREACH_PAIR(path, target, p->make_symlinks)`
  - `make_subvolumes_read_only` (function, line 6563) `static int make_subvolumes_read_only(Partition *p, const char *root)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6568) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `set_default_subvolume` (function, line 6590) `static int set_default_subvolume(Partition *p, const char *root)`
  - `partition_acquire_sibling_labels` (function, line 6611) `static int partition_acquire_sibling_labels(const Partition *p, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6622) `FOREACH_ELEMENT(sibling, p->siblings)`
  - `partition_acquire_sibling_uuids` (function, line 6638) `static int partition_acquire_sibling_uuids(const Partition *p, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6647) `FOREACH_ELEMENT(sibling, p->siblings)`
  - `do_make_validatefs_xattrs` (function, line 6667) `static int do_make_validatefs_xattrs(const Partition *p, const char *root)`
  - `partition_populate_directory` (function, line 6723) `static int partition_populate_directory(Context *context, Partition *p, char **ret)`
  - `partition_populate_filesystem` (function, line 6766) `static int partition_populate_filesystem(Context *context, Partition *p, const char *node)`
  - `append_btrfs_subvols` (function, line 6830) `static int append_btrfs_subvols(char ***l, OrderedHashmap *subvolumes, const char *default_subvol...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6836) `ORDERED_HASHMAP_FOREACH(subvolume, subvolumes)`
  - `append_btrfs_inode_flags` (function, line 6856) `static int append_btrfs_inode_flags(char ***l, OrderedHashmap *subvolumes)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6862) `ORDERED_HASHMAP_FOREACH(subvolume, subvolumes)`
  - `finalize_extra_mkfs_options` (function, line 6878) `static int finalize_extra_mkfs_options(const Partition *p, const char *root, char ***ret)`
  - `context_mkfs` (function, line 6915) `static int context_mkfs(Context *context)`
  - `LIST_FOREACH` (function, line 6922) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_acquire_uuid` (function, line 7065) `static int partition_acquire_uuid(Context *context, Partition *p, sd_id128_t *ret)`
  - `HMAC` (function, line 7087) `* seed value as key for the HMAC (since the machine ID is something we generally don't want to le...`
  - `LIST_FOREACH` (function, line 7125) `LIST_FOREACH(partitions, q, context->partitions)`
  - `partition_acquire_label` (function, line 7143) `static int partition_acquire_label(Context *context, Partition *p, char **ret)`
  - `LIST_FOREACH` (function, line 7160) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_acquire_partition_uuids_and_labels` (function, line 7189) `static int context_acquire_partition_uuids_and_labels(Context *context)`
  - `LIST_FOREACH` (function, line 7194) `LIST_FOREACH(partitions, p, context->partitions)`
  - `set_gpt_flags` (function, line 7271) `static int set_gpt_flags(struct fdisk_partition *q, uint64_t flags)`
  - `BIT_FOREACH` (function, line 7275) `BIT_FOREACH(i, flags)`
  - `partition_merge_flags` (function, line 7284) `static uint64_t partition_merge_flags(Partition *p)`
  - `context_mangle_partitions` (function, line 7327) `static int context_mangle_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 7332) `LIST_FOREACH(partitions, p, context->partitions)`
  - `split_name_printf` (function, line 7459) `static int split_name_printf(Partition *p, char **ret)`
  - `split_node` (function, line 7475) `static int split_node(const char *node, char **ret_base, char **ret_ext)`
  - `split_name_resolve` (function, line 7505) `static int split_name_resolve(Context *context)`
  - `LIST_FOREACH` (function, line 7519) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 7540) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 7544) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_split` (function, line 7563) `static int context_split(Context *context)`
  - `LIST_FOREACH` (function, line 7579) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_write_partition_table` (function, line 7619) `static int context_write_partition_table(Context *context)`
  - `context_read_seed` (function, line 7709) `static int context_read_seed(Context *context, const char *root)`
  - `context_factory_reset` (function, line 7735) `static int context_factory_reset(Context *context)`
  - `LIST_FOREACH` (function, line 7754) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_can_factory_reset` (function, line 7783) `static int context_can_factory_reset(Context *context)`
  - `resolve_copy_blocks_auto_candidate` (function, line 7793) `static int resolve_copy_blocks_auto_candidate(
                dev_t partition_devno,
           ...`
  - `resolve_copy_blocks_auto_candidate_harder` (function, line 7918) `static int resolve_copy_blocks_auto_candidate_harder(
                dev_t start_devno,
        ...`
  - `find_backing_devno` (function, line 7994) `static int find_backing_devno(
                const char *path,
                const char *root...`
  - `resolve_copy_blocks_auto` (function, line 8023) `static int resolve_copy_blocks_auto(
                GptPartitionType type,
                const...`
  - `context_open_copy_block_paths` (function, line 8182) `static int context_open_copy_block_paths(
                Context *context,
                dev_t...`
  - `LIST_FOREACH` (function, line 8193) `LIST_FOREACH(partitions, p, context->partitions)`
  - `fd_apparent_size` (function, line 8301) `static int fd_apparent_size(int fd, uint64_t *ret)`
  - `need_fstab_one` (function, line 8346) `static bool need_fstab_one(const Partition *p)`
  - `need_fstab` (function, line 8361) `static bool need_fstab(const Context *context)`
  - `make_by_uuid_symlink_path` (function, line 8371) `static int make_by_uuid_symlink_path(const Partition *p, char **ret)`
  - `context_fstab` (function, line 8394) `static int context_fstab(Context *context)`
  - `LIST_FOREACH` (function, line 8421) `LIST_FOREACH(partitions, p, context->partitions)`
  - `FOREACH_ARRAY` (function, line 8431) `FOREACH_ARRAY(mountpoint, p->mountpoints, p->n_mountpoints)`
  - `need_crypttab_one` (function, line 8501) `static bool need_crypttab_one(const Partition *p)`
  - `need_crypttab` (function, line 8516) `static bool need_crypttab(Context *context)`
  - `context_crypttab` (function, line 8526) `static int context_crypttab(Context *context, bool late)`
  - `LIST_FOREACH` (function, line 8553) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_update_verity_size` (function, line 8582) `static int context_update_verity_size(Context *context)`
  - `LIST_FOREACH` (function, line 8586) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_minimize` (function, line 8634) `static int context_minimize(Context *context)`
  - `LIST_FOREACH` (function, line 8647) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 8867) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_load_keys` (function, line 8933) `static int context_load_keys(Context *context)`
  - `parse_partition_types` (function, line 8984) `static int parse_partition_types(const char *p, GptPartitionType **partitions, size_t *n_partitions)`
  - `parse_join_signature` (function, line 9013) `static int parse_join_signature(const char *p, Set **verity_settings_map)`
  - `help` (function, line 9069) `static int help(void)`
  - `parse_argv` (function, line 9184) `static int parse_argv(int argc, char *argv[])`
  - `parse_proc_cmdline_factory_reset` (function, line 9853) `static int parse_proc_cmdline_factory_reset(void)`
  - `parse_efi_variable_factory_reset` (function, line 9873) `static int parse_efi_variable_factory_reset(void)`
  - `remove_efi_variable_factory_reset` (function, line 9906) `static int remove_efi_variable_factory_reset(void)`
  - `acquire_root_devno` (function, line 9921) `static int acquire_root_devno(
                const char *p,
                const char *root,
 ...`
  - `find_root` (function, line 10002) `static int find_root(Context *context)`
  - `FOREACH_STRING` (function, line 10052) `FOREACH_STRING(p, "/", "/usr")`
  - `resize_pt` (function, line 10079) `static int resize_pt(int fd, uint64_t sector_size)`
  - `resize_backing_fd` (function, line 10107) `static int resize_backing_fd(
                const char *node,           /* The primary way we a...`
  - `determine_auto_size` (function, line 10238) `static int determine_auto_size(
                Context *c,
                int level,
          ...`
  - `LIST_FOREACH` (function, line 10258) `LIST_FOREACH(partitions, p, c->partitions)`
  - `context_ponder` (function, line 10298) `static int context_ponder(Context *context)`
  - `LIST_FOREACH` (function, line 10324) `LIST_FOREACH(partitions, p, context->partitions)`
  - `vl_method_list_candidate_devices` (function, line 10353) `static int vl_method_list_candidate_devices(
                sd_varlink *link,
                sd...`
  - `FOREACH_ARRAY` (function, line 10399) `FOREACH_ARRAY(d, l, n)`
  - `run_parameters_done` (function, line 10427) `static void run_parameters_done(RunParameters *p)`
  - `vl_method_run` (function, line 10434) `static int vl_method_run(
                sd_varlink *link,
                sd_json_variant *para...`
  - `vl_server` (function, line 10584) `static int vl_server(void)`
  - `run` (function, line 10615) `static int run(int argc, char *argv[])`
  - `DEFAULT_MIN_SIZE` (macro, line 91)
  - `HARD_MIN_SIZE` (macro, line 94)
  - `VERITY_SIG_SIZE` (macro, line 97)
  - `GPT_METADATA_SIZE` (macro, line 100)
  - `LUKS2_METADATA_SIZE` (macro, line 103)
  - `LUKS2_METADATA_KEEP_FREE` (macro, line 106)
  - `VOLUME_KEY_SIZE` (macro, line 109)
  - `DEFAULT_FILESYSTEM_SECTOR_SIZE` (macro, line 113)
  - `ESP_MIN_SIZE` (macro, line 121)
  - `ESP_MIN_SIZE_4K` (macro, line 122)
  - `APIVFS_TMP_DIRS_NULSTR` (macro, line 123)
  - `AUTOMATIC_FSTAB_HEADER_START` (macro, line 125)
  - `AUTOMATIC_FSTAB_HEADER_END` (macro, line 127)
  - `PARTITION_IS_FOREIGN` (macro, line 506)
  - `PARTITION_EXISTS` (macro, line 508)
  - `PARTITION_SUPPRESSED` (macro, line 509)

## src/reply-password/reply-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `send_on_socket` (function, line 9) `static int send_on_socket(int fd, const char *socket_name, const void *packet, size_t size)`
  - `run` (function, line 27) `static int run(int argc, char *argv[])`

## src/report/report.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 48)
  - `LinkInfo` (struct, line 56)
  - `link_info_free` (function, line 61) `static LinkInfo* link_info_free(LinkInfo *li)`
  - `context_done` (function, line 70) `static void context_done(Context *context)`
  - `metric_compare` (function, line 85) `static int metric_compare(sd_json_variant *const *a, sd_json_variant *const *b)`
  - `metrics_name_valid` (function, line 116) `static int metrics_name_valid(const char *metric_name)`
  - `metric_startswith_prefix` (function, line 139) `static bool metric_startswith_prefix(const char *metric_name, const char *prefix)`
  - `metrics_verdict` (function, line 156) `static Verdict metrics_verdict(LinkInfo *li, sd_json_variant *metric)`
  - `STRV_FOREACH` (function, line 200) `STRV_FOREACH(i, arg_matches)
                        if (streq(metric_name, *i) ||
              ...`
  - `metrics_on_query_reply` (function, line 215) `static int metrics_on_query_reply(
                sd_varlink *link,
                sd_json_vari...`
  - `metrics_call` (function, line 268) `static int metrics_call(Context *context, const char *name, const char *path)`
  - `metrics_output_list` (function, line 320) `static int metrics_output_list(Context *context, Table **ret)`
  - `FOREACH_ARRAY` (function, line 332) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `metrics_output_describe` (function, line 374) `static int metrics_output_describe(Context *context, Table **ret)`
  - `FOREACH_ARRAY` (function, line 386) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `metrics_output` (function, line 425) `static int metrics_output(Context *context)`
  - `FOREACH_ARRAY` (function, line 434) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `parse_metrics_matches` (function, line 482) `static int parse_metrics_matches(char **matches)`
  - `STRV_FOREACH` (function, line 485) `STRV_FOREACH(i, matches)`
  - `test_service_matches` (function, line 500) `static bool test_service_matches(const char *service)`
  - `STRV_FOREACH` (function, line 516) `STRV_FOREACH(i, arg_matches)`
  - `readdir_sources` (function, line 528) `static int readdir_sources(char **ret_directory, DirectoryEntries **ret)`
  - `FOREACH_ARRAY` (function, line 556) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `verb_metrics` (function, line 578) `static int verb_metrics(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 612) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `verb_list_sources` (function, line 658) `static int verb_list_sources(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 713) `static int help(void)`
  - `verb_help` (function, line 750) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 754) `static int parse_argv(int argc, char *argv[])`
  - `report_main` (function, line 825) `static int report_main(int argc, char *argv[])`
  - `run` (function, line 837) `static int run(int argc, char *argv[])`
  - `METRICS_MAX` (macro, line 28)
  - `METRICS_LINKS_MAX` (macro, line 30)
  - `TIMEOUT_USEC` (macro, line 31)

## src/rfkill/rfkill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_queue_item` (struct, line 32)
  - `Context` (struct, line 39)
  - `write_queue_item_free` (function, line 43) `static struct write_queue_item* write_queue_item_free(struct write_queue_item *item)`
  - `find_device` (function, line 65) `static int find_device(
                const struct rfkill_event *event,
                sd_devi...`
  - `determine_state_file` (function, line 94) `static int determine_state_file(
                const struct rfkill_event *event,
              ...`
  - `load_state` (function, line 134) `static int load_state(Context *c, const struct rfkill_event *event)`
  - `save_state_queue_remove` (function, line 188) `static void save_state_queue_remove(Context *c, int idx, const char *state_file)`
  - `LIST_FOREACH` (function, line 191) `LIST_FOREACH(queue, item, c->write_queue)
                if ((state_file && streq(item->file, st...`
  - `save_state_queue` (function, line 199) `static int save_state_queue(Context *c, const struct rfkill_event *event)`
  - `save_state_cancel` (function, line 227) `static int save_state_cancel(Context *c, const struct rfkill_event *event)`
  - `save_state_write_one` (function, line 243) `static int save_state_write_one(struct write_queue_item *item)`
  - `context_save_and_clear` (function, line 254) `static void context_save_and_clear(Context *c)`
  - `run` (function, line 267) `static int run(int argc, char *argv[])`
  - `EXIT_USEC` (macro, line 30)

## src/run-generator/run-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse` (function, line 24) `static int parse(const char *key, const char *value, void *data)`
  - `generate` (function, line 56) `static int generate(void)`
  - `STRV_FOREACH` (function, line 86) `STRV_FOREACH(c, arg_commands)`
  - `run` (function, line 123) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/run/run.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RunContext` (struct, line 1773)
  - `help` (function, line 139) `static int help(void)`
  - `help_sudo_mode` (function, line 215) `static int help_sudo_mode(void)`
  - `become_root` (function, line 264) `static bool become_root(void)`
  - `add_timer_property` (function, line 276) `static int add_timer_property(const char *name, const char *val)`
  - `make_login_shell_cmdline` (function, line 292) `static char** make_login_shell_cmdline(const char *shell)`
  - `parse_argv` (function, line 304) `static int parse_argv(int argc, char *argv[])`
  - `shell_prompt_hue` (function, line 885) `static double shell_prompt_hue(void)`
  - `shell_prompt_glyph` (function, line 895) `static Glyph shell_prompt_glyph(void)`
  - `pty_window_glyph` (function, line 905) `static Glyph pty_window_glyph(void)`
  - `parse_argv_sudo_mode` (function, line 915) `static int parse_argv_sudo_mode(int argc, char *argv[])`
  - `transient_unit_set_properties` (function, line 1323) `static int transient_unit_set_properties(sd_bus_message *m, UnitType t, char **properties)`
  - `transient_cgroup_set_properties` (function, line 1352) `static int transient_cgroup_set_properties(sd_bus_message *m)`
  - `transient_kill_set_properties` (function, line 1404) `static int transient_kill_set_properties(sd_bus_message *m)`
  - `transient_service_set_properties` (function, line 1418) `static int transient_service_set_properties(sd_bus_message *m, const char *pty_path, int pty_fd)`
  - `transient_scope_set_properties` (function, line 1667) `static int transient_scope_set_properties(sd_bus_message *m, bool allow_pidfd)`
  - `transient_timer_set_properties` (function, line 1697) `static int transient_timer_set_properties(sd_bus_message *m)`
  - `make_unit_name` (function, line 1714) `static int make_unit_name(UnitType t, char **ret)`
  - `connect_bus` (function, line 1749) `static int connect_bus(sd_bus **ret)`
  - `run_context_done` (function, line 1811) `static void run_context_done(RunContext *c)`
  - `on_retry_timer` (function, line 1830) `static int on_retry_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `run_context_reconnect` (function, line 1838) `static int run_context_reconnect(RunContext *c)`
  - `run_context_check_started` (function, line 1903) `static int run_context_check_started(RunContext *c)`
  - `run_context_check_done` (function, line 1935) `static void run_context_check_done(RunContext *c)`
  - `map_job` (function, line 1964) `static int map_job(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, void ...`
  - `run_context_update` (function, line 1979) `static int run_context_update(RunContext *c)`
  - `on_properties_changed` (function, line 2035) `static int on_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `on_disconnected` (function, line 2039) `static int on_disconnected(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `run_context_attach_bus` (function, line 2046) `static int run_context_attach_bus(RunContext *c, sd_bus *bus)`
  - `run_context_detach_bus` (function, line 2087) `static void run_context_detach_bus(RunContext *c)`
  - `pty_forward_handler` (function, line 2099) `static int pty_forward_handler(PTYForward *f, int rcode, void *userdata)`
  - `make_transient_service_unit` (function, line 2122) `static int make_transient_service_unit(
                sd_bus *bus,
                sd_bus_messa...`
  - `bus_call_with_hint` (function, line 2167) `static int bus_call_with_hint(
                sd_bus *bus,
                sd_bus_message *messa...`
  - `acquire_invocation_id` (function, line 2190) `static int acquire_invocation_id(sd_bus *bus, const char *unit, sd_id128_t *ret)`
  - `fchown_to_capsule` (function, line 2233) `static int fchown_to_capsule(int fd, const char *capsule)`
  - `print_unit_invocation` (function, line 2252) `static int print_unit_invocation(const char *unit, sd_id128_t invocation_id)`
  - `run_context_setup_ptyfwd` (function, line 2279) `static int run_context_setup_ptyfwd(RunContext *c)`
  - `run_context_show_result` (function, line 2310) `static int run_context_show_result(RunContext *c)`
  - `start_transient_service` (function, line 2446) `static int start_transient_service(sd_bus *bus)`
  - `start_transient_scope` (function, line 2667) `static int start_transient_scope(sd_bus *bus)`
  - `make_transient_trigger_unit` (function, line 2867) `static int make_transient_trigger_unit(
                sd_bus *bus,
                sd_bus_messa...`
  - `start_transient_trigger` (function, line 2950) `static int start_transient_trigger(sd_bus *bus, const char *suffix)`
  - `shall_make_executable_absolute` (function, line 3041) `static bool shall_make_executable_absolute(void)`
  - `run` (function, line 3062) `static int run(int argc, char* argv[])`

## src/socket-activate/socket-activate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_epoll` (function, line 36) `static int add_epoll(int epoll_fd, int fd)`
  - `open_sockets` (function, line 51) `static int open_sockets(int *ret_epoll_fd)`
  - `STRV_FOREACH` (function, line 93) `STRV_FOREACH(address, arg_listen)`
  - `exec_process` (function, line 145) `static int exec_process(char * const *argv, int start_fd, size_t n_fds)`
  - `FOREACH_STRING` (function, line 153) `FOREACH_STRING(var, "TERM", "COLORTERM", "NO_COLOR", "PATH", "USER", "HOME")`
  - `STRV_FOREACH` (function, line 223) `STRV_FOREACH(s, arg_setenv)`
  - `fork_and_exec_process` (function, line 239) `static int fork_and_exec_process(char * const *argv, int fd)`
  - `do_accept` (function, line 267) `static int do_accept(char * const *argv, int fd)`
  - `sigchld_hdl` (function, line 288) `static void sigchld_hdl(int sig)`
  - `install_chld_handler` (function, line 308) `static int install_chld_handler(void)`
  - `help` (function, line 320) `static int help(void)`
  - `parse_argv` (function, line 351) `static int parse_argv(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 431) `STRV_FOREACH(s, names)
                                if (!fdname_is_valid(*s))`
  - `run` (function, line 483) `static int run(int argc, char **argv)`

## src/socket-proxy/socket-proxyd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 33)
  - `Connection` (struct, line 42)
  - `connection_free` (function, line 53) `static Connection* connection_free(Connection *c)`
  - `context_done` (function, line 78) `static void context_done(Context *context)`
  - `idle_time_cb` (function, line 89) `static int idle_time_cb(sd_event_source *s, uint64_t usec, void *userdata)`
  - `context_reset_timer` (function, line 106) `static void context_reset_timer(Context *context)`
  - `connection_release` (function, line 121) `static void connection_release(Connection *c)`
  - `connection_forward_done` (function, line 128) `static int connection_forward_done(SocketForward *sf, int error, void *userdata)`
  - `connection_complete` (function, line 138) `static int connection_complete(Connection *c)`
  - `connect_cb` (function, line 155) `static int connect_cb(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `connection_start` (function, line 186) `static int connection_start(Connection *c, struct sockaddr *sa, socklen_t salen)`
  - `resolve_handler` (function, line 216) `static int resolve_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, Connection *c)`
  - `resolve_remote` (function, line 237) `static int resolve_remote(Connection *c)`
  - `context_add_connection` (function, line 277) `static int context_add_connection(Context *context, int fd)`
  - `accept_cb` (function, line 326) `static int accept_cb(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `add_listen_socket` (function, line 344) `static int add_listen_socket(Context *context, int fd)`
  - `help` (function, line 383) `static int help(void)`
  - `parse_argv` (function, line 413) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 482) `static int run(int argc, char *argv[])`

## src/stdio-bridge/stdio-bridge.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 39) `static int parse_argv(int argc, char *argv[])`
  - `bus_set_address` (function, line 110) `static int bus_set_address(
                sd_bus *bus,
                BusTransport transport,
...`
  - `run` (function, line 145) `static int run(int argc, char *argv[])`

## src/storagetm/storagetm.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NvmeSubsystem` (struct, line 160)
  - `NvmePort` (struct, line 475)
  - `Context` (struct, line 778)
  - `help` (function, line 47) `static int help(void)`
  - `parse_argv` (function, line 71) `static int parse_argv(int argc, char *argv[])`
  - `nvme_subsystem_free` (function, line 168) `static NvmeSubsystem* nvme_subsystem_free(NvmeSubsystem *s)`
  - `nvme_subsystem_unlink` (function, line 181) `static int nvme_subsystem_unlink(NvmeSubsystem *s)`
  - `FOREACH_ARRAY` (function, line 200) `FOREACH_ARRAY(ee, de->entries, de->n_entries)`
  - `nvme_subsystem_destroy` (function, line 232) `static NvmeSubsystem *nvme_subsystem_destroy(NvmeSubsystem *s)`
  - `nvme_subsystem_write_metadata` (function, line 243) `static int nvme_subsystem_write_metadata(int subsystem_fd, sd_device *device)`
  - `nvme_namespace_write_metadata` (function, line 324) `static int nvme_namespace_write_metadata(int namespace_fd, sd_device *device, const char *node)`
  - `nvme_subsystem_add` (function, line 373) `static int nvme_subsystem_add(const char *node, int consumed_fd, sd_device *device, NvmeSubsystem...`
  - `nvme_port_free` (function, line 483) `static NvmePort *nvme_port_free(NvmePort *p)`
  - `nvme_port_unlink` (function, line 493) `static int nvme_port_unlink(NvmePort *p)`
  - `FOREACH_ARRAY` (function, line 511) `else
                                FOREACH_ARRAY(ee, de->entries, de->n_entries)`
  - `nvme_port_destroy` (function, line 541) `static NvmePort *nvme_port_destroy(NvmePort *p)`
  - `nvme_port_add_portnr` (function, line 552) `static int nvme_port_add_portnr(
                int ports_fd,
                uint16_t portnr,
 ...`
  - `calculate_start_port` (function, line 598) `static uint16_t calculate_start_port(const char *name, int ip_family)`
  - `calculate_next_port` (function, line 616) `static uint16_t calculate_next_port(int ip_family)`
  - `nvme_port_add` (function, line 627) `static int nvme_port_add(const char *name, int ip_family, NvmePort **ret)`
  - `nvme_port_link_subsystem` (function, line 671) `static int nvme_port_link_subsystem(NvmePort *port, NvmeSubsystem *subsys)`
  - `nvme_port_unlink_subsystem` (function, line 690) `static int nvme_port_unlink_subsystem(NvmePort *port, NvmeSubsystem *subsys)`
  - `nvme_subsystem_report` (function, line 705) `static int nvme_subsystem_report(NvmeSubsystem *subsystem, NvmePort *ipv4, NvmePort *ipv6)`
  - `FOREACH_ARRAY` (function, line 719) `FOREACH_ARRAY(a, addresses, n_addresses)`
  - `plymouth_notify_port` (function, line 735) `static int plymouth_notify_port(NvmePort *port, struct local_address *a)`
  - `nvme_port_report` (function, line 747) `static int nvme_port_report(NvmePort *port, bool *plymouth_done)`
  - `device_hash_func` (function, line 784) `static void device_hash_func(const struct stat *q, struct siphash *state)`
  - `device_compare_func` (function, line 798) `static int device_compare_func(const struct stat *a, const struct stat *b)`
  - `context_done` (function, line 831) `static void context_done(Context *c)`
  - `device_track_back` (function, line 840) `static void device_track_back(sd_device *d, sd_device **ret)`
  - `device_is_same` (function, line 862) `static int device_is_same(sd_device *a, sd_device *b)`
  - `device_is_allowed` (function, line 880) `static bool device_is_allowed(sd_device *d)`
  - `device_added` (function, line 924) `static int device_added(Context *c, sd_device *device)`
  - `device_removed` (function, line 1001) `static int device_removed(Context *c, sd_device *device)`
  - `device_monitor_handler` (function, line 1034) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `on_display_refresh` (function, line 1045) `static int on_display_refresh(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_address_change` (function, line 1072) `static int on_address_change(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `run` (function, line 1103) `static int run(int argc, char* argv[])`
  - `STRV_FOREACH` (function, line 1131) `STRV_FOREACH(i, arg_devices)`
  - `HASHMAP_FOREACH` (function, line 1169) `HASHMAP_FOREACH(i, context.subsystems)`
  - `FOREACH_DEVICE` (function, line 1218) `FOREACH_DEVICE(enumerator, device)`

## src/sulogin-shell/sulogin-shell.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `target_is_inactive` (function, line 25) `static int target_is_inactive(sd_bus *bus, const char *target)`
  - `start_target` (function, line 47) `static int start_target(sd_bus *bus, const char *target)`
  - `fork_wait` (function, line 68) `static int fork_wait(const char* const cmdline[])`
  - `print_mode` (function, line 85) `static void print_mode(const char* mode)`
  - `run` (function, line 91) `static int run(int argc, char *argv[])`

## src/sysctl/sysctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Option` (struct, line 32)
  - `option_free` (function, line 37) `static Option* option_free(Option *o)`
  - `test_prefix` (function, line 53) `static bool test_prefix(const char *p)`
  - `option_new` (function, line 60) `static Option* option_new(
                const char *key,
                const char *value,
  ...`
  - `sysctl_write_or_warn` (function, line 87) `static int sysctl_write_or_warn(const char *key, const char *value, bool ignore_failure, bool ign...`
  - `apply_glob_option_with_prefix` (function, line 110) `static int apply_glob_option_with_prefix(OrderedHashmap *sysctl_options, Option *option, const ch...`
  - `STRV_FOREACH` (function, line 164) `STRV_FOREACH(s, paths)`
  - `apply_glob_option` (function, line 181) `static int apply_glob_option(OrderedHashmap *sysctl_options, Option *option)`
  - `apply_all` (function, line 192) `static int apply_all(OrderedHashmap *sysctl_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 196) `ORDERED_HASHMAP_FOREACH(option, sysctl_options)`
  - `parse_line` (function, line 215) `static int parse_line(const char *fname, unsigned line, const char *buffer, bool *invalid_config,...`
  - `parse_file` (function, line 279) `static int parse_file(OrderedHashmap **sysctl_options, const char *path, bool ignore_enoent)`
  - `read_credential_lines` (function, line 290) `static int read_credential_lines(OrderedHashmap **sysctl_options)`
  - `cat_config` (function, line 308) `static int cat_config(char **files)`
  - `help` (function, line 314) `static int help(void)`
  - `parse_argv` (function, line 344) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 438) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 453) `STRV_FOREACH(arg, strv_skip(argv, optind))`

## src/sysext/sysext.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodUnmergeParameters` (struct, line 641)
  - `OverlayFSPaths` (struct, line 936)
  - `MethodMergeParameters` (struct, line 2507)
  - `parse_mutable_mode` (function, line 181) `static int parse_mutable_mode(const char *p)`
  - `parse_config_file` (function, line 187) `static int parse_config_file(ImageClass image_class)`
  - `is_our_mount_point` (function, line 231) `static int is_our_mount_point(
                ImageClass image_class,
                const char...`
  - `need_reload` (function, line 289) `static int need_reload(
                ImageClass image_class,
                char **hierarchie...`
  - `STRV_FOREACH` (function, line 300) `STRV_FOREACH(p, hierarchies)`
  - `STRV_FOREACH` (function, line 332) `STRV_FOREACH(extension, mounted_extensions)`
  - `move_submounts` (function, line 362) `static int move_submounts(const char *src, const char *dst)`
  - `FOREACH_ARRAY` (function, line 376) `FOREACH_ARRAY(m, submounts, n_submounts)`
  - `daemon_reload` (function, line 414) `static int daemon_reload(void)`
  - `unmerge_hierarchy` (function, line 425) `static int unmerge_hierarchy(ImageClass image_class, const char *p, const char *submounts_path)`
  - `unmerge_subprocess` (function, line 501) `static int unmerge_subprocess(
                ImageClass image_class,
                char **hie...`
  - `STRV_FOREACH` (function, line 522) `STRV_FOREACH(h, hierarchies)`
  - `unmerge` (function, line 558) `static int unmerge(
                ImageClass image_class,
                char **hierarchies,
 ...`
  - `verb_unmerge` (function, line 599) `static int verb_unmerge(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_image_class_parameter` (function, line 613) `static int parse_image_class_parameter(sd_varlink *link, const char *value, ImageClass *image_cla...`
  - `vl_method_unmerge` (function, line 645) `static int vl_method_unmerge(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `verb_status` (function, line 692) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 702) `STRV_FOREACH(p, arg_hierarchies)`
  - `append_overlayfs_path_option` (function, line 772) `static int append_overlayfs_path_option(
                char **options,
                const ch...`
  - `mount_overlayfs` (function, line 797) `static int mount_overlayfs(
                ImageClass image_class,
                int noexec,
 ...`
  - `STRV_FOREACH` (function, line 818) `STRV_FOREACH(l, layers)`
  - `hierarchy_as_single_path_component` (function, line 857) `static char *hierarchy_as_single_path_component(const char *hierarchy)`
  - `paths_on_same_fs` (function, line 879) `static int paths_on_same_fs(const char *path1, const char *path2)`
  - `work_dir_for_hierarchy` (function, line 894) `static int work_dir_for_hierarchy(
                const char *hierarchy,
                const c...`
  - `overlayfs_paths_free` (function, line 949) `static OverlayFSPaths *overlayfs_paths_free(OverlayFSPaths *op)`
  - `resolve_hierarchy` (function, line 965) `static int resolve_hierarchy(const char *hierarchy, char **ret_resolved_hierarchy)`
  - `mutable_directory_mode_matches_hierarchy` (function, line 980) `static int mutable_directory_mode_matches_hierarchy(
                const char *root_or_null,
  ...`
  - `resolve_mutable_directory` (function, line 1008) `static int resolve_mutable_directory(
                const char *hierarchy,
                mode...`
  - `overlayfs_paths_new` (function, line 1081) `static int overlayfs_paths_new(const char *hierarchy, const char *workspace_path, OverlayFSPaths ...`
  - `determine_used_extensions` (function, line 1127) `static int determine_used_extensions(const char *hierarchy, char **paths, char ***ret_used_paths,...`
  - `STRV_FOREACH` (function, line 1137) `STRV_FOREACH(p, paths)`
  - `maybe_import_mutable_directory` (function, line 1166) `static int maybe_import_mutable_directory(OverlayFSPaths *op)`
  - `maybe_import_ignored_mutable_directory` (function, line 1190) `static int maybe_import_ignored_mutable_directory(OverlayFSPaths *op)`
  - `determine_top_lower_dirs` (function, line 1231) `static int determine_top_lower_dirs(OverlayFSPaths *op, const char *meta_path)`
  - `determine_middle_lower_dirs` (function, line 1253) `static int determine_middle_lower_dirs(OverlayFSPaths *op, char **paths)`
  - `hierarchy_as_lower_dir` (function, line 1263) `static int hierarchy_as_lower_dir(OverlayFSPaths *op)`
  - `determine_bottom_lower_dirs` (function, line 1309) `static int determine_bottom_lower_dirs(OverlayFSPaths *op, dev_t *ret_backing_devnum)`
  - `determine_lower_dirs` (function, line 1331) `static int determine_lower_dirs(
                OverlayFSPaths *op,
                char **paths...`
  - `determine_upper_dir` (function, line 1358) `static int determine_upper_dir(OverlayFSPaths *op)`
  - `determine_work_dir` (function, line 1389) `static int determine_work_dir(OverlayFSPaths *op)`
  - `mount_overlayfs_with_op` (function, line 1410) `static int mount_overlayfs_with_op(
                OverlayFSPaths *op,
                ImageClas...`
  - `write_extensions_file` (function, line 1473) `static int write_extensions_file(ImageClass image_class, char **extensions, const char *meta_path...`
  - `write_origin_file` (function, line 1506) `static int write_origin_file(ImageClass image_class, const char *origin_content, const char *meta...`
  - `write_dev_file` (function, line 1530) `static int write_dev_file(ImageClass image_class, const char *meta_path, const char *overlay_path...`
  - `write_backing_file` (function, line 1563) `static int write_backing_file(ImageClass image_class, const char *meta_path, const char *overlay_...`
  - `write_work_dir_file` (function, line 1592) `static int write_work_dir_file(ImageClass image_class, const char *meta_path, const char *work_di...`
  - `store_info_in_meta` (function, line 1631) `static int store_info_in_meta(
                ImageClass image_class,
                char **ext...`
  - `make_mounts_read_only` (function, line 1690) `static int make_mounts_read_only(ImageClass image_class, const char *overlay_path, bool mutable)`
  - `merge_hierarchy` (function, line 1723) `static int merge_hierarchy(
                ImageClass image_class,
                const char *h...`
  - `strverscmp_improvedp` (function, line 1786) `static int strverscmp_improvedp(char *const* a, char *const* b)`
  - `pick_image_policy` (function, line 1791) `static const ImagePolicy *pick_image_policy(const Image *img)`
  - `prepend` (function, line 1804) `* to prepend (or cut away) arg_root.) */

        if (in_initrd() && !arg_root)`
  - `merge_subprocess` (function, line 1823) `static int merge_subprocess(
                ImageClass image_class,
                char **hiera...`
  - `HASHMAP_FOREACH` (function, line 1887) `HASHMAP_FOREACH(img, images)`
  - `STRV_FOREACH` (function, line 2132) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2262) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2288) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2330) `STRV_FOREACH(h, hierarchies)`
  - `merge` (function, line 2361) `static int merge(ImageClass image_class,
                 char **hierarchies,
                 bo...`
  - `image_discover_and_read_metadata` (function, line 2419) `static int image_discover_and_read_metadata(ImageClass image_class, Hashmap **ret_images)`
  - `HASHMAP_FOREACH` (function, line 2430) `HASHMAP_FOREACH(img, images)`
  - `look_for_merged_hierarchies` (function, line 2442) `static int look_for_merged_hierarchies(
                ImageClass image_class,
                c...`
  - `STRV_FOREACH` (function, line 2453) `STRV_FOREACH(p, hierarchies)`
  - `verb_merge` (function, line 2476) `static int verb_merge(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_merge_parameters` (function, line 2514) `static int parse_merge_parameters(sd_varlink *link, sd_json_variant *parameters, MethodMergeParam...`
  - `vl_method_merge` (function, line 2533) `static int vl_method_merge(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `refresh` (function, line 2596) `static int refresh(
                ImageClass image_class,
                char **hierarchies,
 ...`
  - `verb_refresh` (function, line 2639) `static int verb_refresh(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_refresh` (function, line 2656) `static int vl_method_refresh(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `verb_list` (function, line 2705) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 2724) `HASHMAP_FOREACH(img, images)`
  - `vl_method_list` (function, line 2740) `static int vl_method_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `HASHMAP_FOREACH` (function, line 2783) `HASHMAP_FOREACH(img, images)`
  - `help` (function, line 2796) `static int help(void)`
  - `verb_help` (function, line 2841) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 2845) `static int parse_argv(int argc, char *argv[])`
  - `parse_env` (function, line 2976) `static int parse_env(void)`
  - `sysext_main` (function, line 3006) `static int sysext_main(int argc, char *argv[])`
  - `run` (function, line 3021) `static int run(int argc, char *argv[])`
  - `MUTABLE_EXTENSIONS_BASE_DIR` (macro, line 119)
  - `MUTABLE_EXTENSIONS_MOUNT_OPTIONS` (macro, line 124)

## src/system-update-generator/system-update-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `generate_symlink` (function, line 22) `static int generate_symlink(void)`
  - `FOREACH_STRING` (function, line 25) `FOREACH_STRING(p, "/system-update", "/etc/system-update")`
  - `parse_proc_cmdline_item` (function, line 48) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `run` (function, line 64) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/sysusers/sysusers.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Item` (struct, line 70)
  - `Context` (struct, line 115)
  - `item_type_to_string` (function, line 54) `static const char* item_type_to_string(ItemType t)`
  - `context_done` (function, line 134) `static void context_done(Context *c)`
  - `maybe_emit_login_defs_warning` (function, line 154) `static void maybe_emit_login_defs_warning(Context *c)`
  - `log_audit_accounts` (function, line 176) `static void log_audit_accounts(Context *c, ItemType what)`
  - `load_user_database` (function, line 218) `static int load_user_database(Context *c)`
  - `load_group_database` (function, line 261) `static int load_group_database(Context *c)`
  - `make_backup` (function, line 303) `static int make_backup(const char *target, const char *x)`
  - `putgrent_with_members` (function, line 359) `static int putgrent_with_members(
                Context *c,
                const struct group ...`
  - `STRV_FOREACH` (function, line 380) `STRV_FOREACH(i, a)`
  - `putsgent_with_members` (function, line 409) `static int putsgent_with_members(
                Context *c,
                const struct sgrp *...`
  - `STRV_FOREACH` (function, line 428) `STRV_FOREACH(i, a)`
  - `pick_shell` (function, line 456) `static const char* pick_shell(const Item *i)`
  - `write_temporary_passwd` (function, line 468) `static int write_temporary_passwd(
                Context *c,
                const char *passwd...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 537) `ORDERED_HASHMAP_FOREACH(i, c->todo_uids)`
  - `write_temporary_shadow` (function, line 598) `static int write_temporary_shadow(
                Context *c,
                const char *shadow...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 667) `ORDERED_HASHMAP_FOREACH(i, c->todo_uids)`
  - `write_temporary_group` (function, line 733) `static int write_temporary_group(
                Context *c,
                const char *group_p...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 806) `ORDERED_HASHMAP_FOREACH(i, c->todo_gids)`
  - `write_temporary_gshadow` (function, line 850) `static int write_temporary_gshadow(
                Context *c,
                const char * gsha...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 911) `ORDERED_HASHMAP_FOREACH(i, c->todo_gids)`
  - `write_files` (function, line 942) `static int write_files(Context *c)`
  - `uid_is_ok` (function, line 1045) `static int uid_is_ok(
                Context *c,
                uid_t uid,
                cons...`
  - `root_stat` (function, line 1103) `static int root_stat(const char *p, struct stat *ret_st)`
  - `read_id_from_file` (function, line 1107) `static int read_id_from_file(Item *i, uid_t *ret_uid, gid_t *ret_gid)`
  - `add_user` (function, line 1165) `static int add_user(Context *c, Item *i)`
  - `gid_is_ok` (function, line 1281) `static int gid_is_ok(
                Context *c,
                gid_t gid,
                cons...`
  - `get_gid_by_name` (function, line 1332) `static int get_gid_by_name(
                Context *c,
                const char *name,
       ...`
  - `add_group` (function, line 1366) `static int add_group(Context *c, Item *i)`
  - `process_item` (function, line 1471) `static int process_item(Context *c, Item *i)`
  - `item_free` (function, line 1523) `static Item* item_free(Item *i)`
  - `item_new` (function, line 1541) `static Item* item_new(ItemType type, const char *name, const char *filename, unsigned line)`
  - `add_implicit` (function, line 1561) `static int add_implicit(Context *c)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 1569) `ORDERED_HASHMAP_FOREACH_KEY(l, g, c->members)`
  - `STRV_FOREACH` (function, line 1570) `STRV_FOREACH(m, l)
                        if (!ordered_hashmap_contains(c->users, *m))`
  - `item_equivalent` (function, line 1607) `static int item_equivalent(Item *a, Item *b)`
  - `parse_line` (function, line 1713) `static int parse_line(
                const char *fname,
                unsigned line,
        ...`
  - `read_config_file` (function, line 2024) `static int read_config_file(Context *c, const char *fn, bool ignore_enoent)`
  - `cat_config` (function, line 2035) `static int cat_config(void)`
  - `help` (function, line 2048) `static int help(void)`
  - `parse_argv` (function, line 2081) `static int parse_argv(int argc, char *argv[])`
  - `parse_arguments` (function, line 2201) `static int parse_arguments(Context *c, char **args)`
  - `STRV_FOREACH` (function, line 2207) `STRV_FOREACH(arg, args)`
  - `read_config_files` (function, line 2222) `static int read_config_files(Context *c, char **args)`
  - `STRV_FOREACH` (function, line 2233) `STRV_FOREACH(f, files)
                if (p && path_equal(*f, p))`
  - `read_credential_lines` (function, line 2250) `static int read_credential_lines(Context *c)`
  - `run` (function, line 2271) `static int run(int argc, char *argv[])`

## src/tty-ask-password-agent/tty-ask-password-agent.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `send_passwords` (function, line 58) `static int send_passwords(const char *socket_name, char **passwords)`
  - `wall_tty_match` (function, line 94) `static bool wall_tty_match(const char *path, bool is_local, void *userdata)`
  - `agent_ask_password_tty` (function, line 129) `static int agent_ask_password_tty(
                const char *message,
                usec_t un...`
  - `process_one_password_file` (function, line 171) `static int process_one_password_file(const char *filename, FILE *f)`
  - `wall_tty_block` (function, line 288) `static int wall_tty_block(void)`
  - `process_password_files` (function, line 312) `static int process_password_files(const char *path)`
  - `FOREACH_DIRENT` (function, line 326) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read directory '%s': %m", path))`
  - `process_and_watch_password_files` (function, line 352) `static int process_and_watch_password_files(bool watch)`
  - `help` (function, line 442) `static int help(void)`
  - `parse_argv` (function, line 470) `static int parse_argv(int argc, char *argv[])`
  - `ask_on_this_console` (function, line 574) `static int ask_on_this_console(const char *tty, char **arguments, PidRef *ret)`
  - `STRV_FOREACH` (function, line 590) `STRV_FOREACH(i, arguments)`
  - `terminate_agents` (function, line 612) `static void terminate_agents(Set *pids)`
  - `SET_FOREACH` (function, line 655) `SET_FOREACH(p, pids)`
  - `ask_on_consoles` (function, line 660) `static int ask_on_consoles(char *argv[])`
  - `STRV_FOREACH` (function, line 694) `STRV_FOREACH(tty, consoles)`
  - `run` (function, line 726) `static int run(int argc, char *argv[])`

## src/udev/ata_id/ata_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `disk_scsi_inquiry_command` (function, line 30) `static int disk_scsi_inquiry_command(
                int fd,
                void *buf,
        ...`
  - `disk_identify_command` (function, line 92) `static int disk_identify_command(
                int fd,
                void *buf,
            ...`
  - `disk_identify_packet_device_command` (function, line 159) `static int disk_identify_packet_device_command(
                int fd,
                void *buf...`
  - `disk_identify_get_string` (function, line 241) `static void disk_identify_get_string(
                uint8_t identify[512],
                unsi...`
  - `disk_identify_fixup_string` (function, line 261) `static void disk_identify_fixup_string(
                uint8_t identify[512],
                un...`
  - `disk_identify_fixup_uint16` (function, line 270) `static void disk_identify_fixup_uint16(uint8_t identify[512], unsigned offset_words)`
  - `disk_identify` (function, line 291) `static int disk_identify(int fd,
                         uint8_t out_identify[512],
            ...`
  - `parse_argv` (function, line 358) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 395) `static int run(int argc, char *argv[])`
  - `COMMAND_TIMEOUT_MSEC` (macro, line 25)

## src/udev/cdrom_id/cdrom_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 89)
  - `scsi_cmd` (struct, line 163)
  - `FeatureToString` (struct, line 761)
  - `context_clear` (function, line 112) `static void context_clear(Context *c)`
  - `drive_has_feature` (function, line 120) `static bool drive_has_feature(const Context *c, Feature f)`
  - `set_drive_feature` (function, line 130) `static int set_drive_feature(Context *c, Feature f)`
  - `log_scsi_debug_errno` (function, line 149) `static int log_scsi_debug_errno(int error, const char *msg)`
  - `scsi_cmd_init` (function, line 171) `static void scsi_cmd_init(struct scsi_cmd *cmd)`
  - `scsi_cmd_set` (function, line 182) `static void scsi_cmd_set(struct scsi_cmd *cmd, size_t i, unsigned char arg)`
  - `scsi_cmd_run` (function, line 187) `static int scsi_cmd_run(struct scsi_cmd *cmd, int fd, unsigned char *buf, size_t bufsize)`
  - `scsi_cmd_run_and_log` (function, line 218) `static int scsi_cmd_run_and_log(struct scsi_cmd *cmd, int fd, unsigned char *buf, size_t bufsize,...`
  - `media_lock` (function, line 230) `static int media_lock(int fd, bool lock)`
  - `media_eject` (function, line 241) `static int media_eject(int fd)`
  - `cd_capability_compat` (function, line 252) `static int cd_capability_compat(Context *c)`
  - `cd_media_compat` (function, line 300) `static int cd_media_compat(Context *c)`
  - `cd_inquiry` (function, line 322) `static int cd_inquiry(Context *c)`
  - `feature_profiles` (function, line 344) `static int feature_profiles(Context *c, const unsigned char *profiles, size_t size)`
  - `cd_profiles_old_mmc` (function, line 358) `static int cd_profiles_old_mmc(Context *c)`
  - `cd_profiles` (function, line 408) `static int cd_profiles(Context *c)`
  - `dvd_ram_media_update_state` (function, line 500) `static int dvd_ram_media_update_state(Context *c)`
  - `dvd_media_update_state` (function, line 565) `static int dvd_media_update_state(Context *c)`
  - `cd_media_info` (function, line 611) `static int cd_media_info(Context *c)`
  - `cd_media_toc` (function, line 663) `static int cd_media_toc(Context *c)`
  - `open_drive` (function, line 739) `static int open_drive(Context *c)`
  - `feature_to_string_compare_func` (function, line 812) `static int feature_to_string_compare_func(const FeatureToString *a, const FeatureToString *b)`
  - `print_feature` (function, line 819) `static void print_feature(Feature feature, const char *prefix)`
  - `print_properties` (function, line 833) `static void print_properties(const Context *c)`
  - `help` (function, line 899) `static int help(void)`
  - `parse_argv` (function, line 912) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 957) `static int run(int argc, char *argv[])`
  - `CONTEXT_EMPTY` (macro, line 106)
  - `ERRCODE` (macro, line 143)
  - `SK` (macro, line 145)
  - `ASC` (macro, line 146)
  - `ASCQ` (macro, line 147)
  - `CHECK_CONDITION` (macro, line 148)

## src/udev/dmi_memory_id/dmi_memory_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `dmi_header` (struct, line 73)
  - `verify_checksum` (function, line 81) `static bool verify_checksum(const uint8_t *buf, size_t len)`
  - `dmi_string` (function, line 93) `static const char* dmi_string(const struct dmi_header *dm, uint8_t s)`
  - `dmi_print_memory_size` (function, line 114) `static void dmi_print_memory_size(
                const char *attr_prefix, const char *attr_suff...`
  - `dmi_memory_array_location` (function, line 130) `static void dmi_memory_array_location(uint8_t code)`
  - `dmi_memory_array_ec_type` (function, line 161) `static void dmi_memory_array_ec_type(uint8_t code)`
  - `dmi_memory_device_string` (function, line 182) `static void dmi_memory_device_string(
                const char *attr_suffix, unsigned slot_num,...`
  - `dmi_memory_device_width` (function, line 193) `static void dmi_memory_device_width(
                const char *attr_suffix,
                uns...`
  - `dmi_memory_device_size` (function, line 202) `static void dmi_memory_device_size(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_extended_size` (function, line 214) `static void dmi_memory_device_extended_size(unsigned slot_num, uint32_t code)`
  - `dmi_memory_device_rank` (function, line 220) `static void dmi_memory_device_rank(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_voltage_value` (function, line 226) `static void dmi_memory_device_voltage_value(
                const char *attr_suffix,
           ...`
  - `dmi_memory_device_form_factor` (function, line 237) `static void dmi_memory_device_form_factor(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_set` (function, line 262) `static void dmi_memory_device_set(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_type` (function, line 269) `static void dmi_memory_device_type(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_type_detail` (function, line 314) `static void dmi_memory_device_type_detail(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_speed` (function, line 349) `static void dmi_memory_device_speed(
                const char *attr_suffix,
                uns...`
  - `dmi_memory_device_technology` (function, line 356) `static void dmi_memory_device_technology(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_operating_mode_capability` (function, line 372) `static void dmi_memory_device_operating_mode_capability(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_manufacturer_id` (function, line 395) `static void dmi_memory_device_manufacturer_id(
                const char *attr_suffix,
         ...`
  - `dmi_memory_device_product_id` (function, line 406) `static void dmi_memory_device_product_id(
                const char *attr_suffix,
              ...`
  - `dmi_memory_device_size_detail` (function, line 415) `static void dmi_memory_device_size_detail(
                const char *attr_suffix,
             ...`
  - `dmi_decode` (function, line 424) `static void dmi_decode(const struct dmi_header *h,
                       unsigned *next_slot_num)`
  - `dmi_table_decode` (function, line 529) `static void dmi_table_decode(const uint8_t *buf, size_t len, uint16_t num)`
  - `dmi_table` (function, line 574) `static int dmi_table(int64_t base, uint32_t len, uint16_t num, const char *devmem, bool no_file_o...`
  - `smbios3_decode` (function, line 599) `static int smbios3_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `smbios_decode` (function, line 620) `static int smbios_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `legacy_decode` (function, line 636) `static int legacy_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `help` (function, line 644) `static int help(void)`
  - `parse_argv` (function, line 653) `static int parse_argv(int argc, char * const *argv)`
  - `run` (function, line 683) `static int run(int argc, char* const* argv)`
  - `SUPPORTED_SMBIOS_VER` (macro, line 56)
  - `OUT_OF_SPEC_STR` (macro, line 58)
  - `SYS_FIRMWARE_DIR` (macro, line 60)
  - `SYS_ENTRY_FILE` (macro, line 62)
  - `SYS_TABLE_FILE` (macro, line 63)
  - `WORD` (macro, line 69)
  - `DWORD` (macro, line 70)
  - `QWORD` (macro, line 71)

## src/udev/iocost/iocost.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_config` (function, line 22) `static int parse_config(void)`
  - `help` (function, line 51) `static int help(void)`
  - `parse_argv` (function, line 67) `static int parse_argv(int argc, char *argv[])`
  - `get_known_solutions` (function, line 102) `static int get_known_solutions(sd_device *device, int log_level, char ***ret_solutions, const cha...`
  - `query_named_solution` (function, line 136) `static int query_named_solution(
                sd_device *device,
                const char *n...`
  - `apply_solution_for_path` (function, line 183) `static int apply_solution_for_path(const char *path, const char *name)`
  - `query_solutions_for_path` (function, line 239) `static int query_solutions_for_path(const char *path)`
  - `STRV_FOREACH` (function, line 269) `STRV_FOREACH(s, solutions)`
  - `verb_query` (function, line 282) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_apply` (function, line 286) `static int verb_apply(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `iocost_main` (function, line 292) `static int iocost_main(int argc, char *argv[])`
  - `run` (function, line 302) `static int run(int argc, char *argv[])`

## src/udev/v4l_id/v4l_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 21) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 54) `static int run(int argc, char *argv[])`

## src/ukify/test/test_ukify.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  The tests can be called via pytest: PATH=build/:$PATH pytest -v src/ukify/te
- Language: py
- Symbols:
  - `systemd_measure` (function, line 67) `def systemd_measure()`
  - `test_guess_efi_arch` (function, line 71) `def test_guess_efi_arch()`
  - `test_shell_join` (function, line 75) `def test_shell_join()`
  - `test_round_up` (function, line 78) `def test_round_up()`
  - `test_namespace_creation` (function, line 84) `def test_namespace_creation()`
  - `test_config_example` (function, line 89) `def test_config_example()`
  - `test_apply_config` (function, line 94) `def test_apply_config(tmp_path)`
  - `test_parse_args_minimal` (function, line 171) `def test_parse_args_minimal()`
  - `test_parse_args_many_deprecated` (function, line 181) `def test_parse_args_many_deprecated()`
  - `test_parse_args_many` (function, line 224) `def test_parse_args_many()`
  - `test_parse_sections` (function, line 273) `def test_parse_sections()`
  - `test_config_priority` (function, line 296) `def test_config_priority(tmp_path)`
  - `test_help` (function, line 383) `def test_help(capsys)`
  - `test_help_display` (function, line 390) `def test_help_display(capsys)`
  - `test_help_error_deprecated` (function, line 397) `def test_help_error_deprecated(capsys)`
  - `test_help_error` (function, line 405) `def test_help_error(capsys)`
  - `kernel_initrd` (function, line 414) `def kernel_initrd()`
  - `test_check_splash` (function, line 429) `def test_check_splash()`
  - `test_basic_operation` (function, line 439) `def test_basic_operation(kernel_initrd, tmp_path)`
  - `test_sections` (function, line 461) `def test_sections(kernel_initrd, tmp_path)`
  - `test_addon` (function, line 491) `def test_addon(tmp_path)`
  - `unbase64` (function, line 538) `def unbase64(filename)`
  - `test_uname_scraping` (function, line 544) `def test_uname_scraping(kernel_initrd)`
  - `test_efi_signing_sbsign` (function, line 554) `def test_efi_signing_sbsign(days, kernel_initrd, tmp_path)`
  - `test_efi_signing_pesign` (function, line 599) `def test_efi_signing_pesign(kernel_initrd, tmp_path)`
  - `test_inspect` (function, line 644) `def test_inspect(kernel_initrd, tmp_path, capsys, osrel)`
  - `test_inspect_no_osrel` (function, line 701) `def test_inspect_no_osrel(kernel_initrd, tmp_path, capsys)`
  - `test_pcr_signing` (function, line 705) `def test_pcr_signing(kernel_initrd, tmp_path)`
  - `test_pcr_signing2` (function, line 774) `def test_pcr_signing2(kernel_initrd, tmp_path)`
  - `test_key_cert_generation` (function, line 848) `def test_key_cert_generation(tmp_path)`
  - `test_join_pcrsig` (function, line 904) `def test_join_pcrsig(capsys, kernel_initrd, tmp_path)`
- Depends on: `src/include/musl/glob.h`, `src/ukify/ukify.py`

## src/ukify/ukify.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  This file is part of systemd.  systemd is free software; you can redistribut
- Language: py
- Symbols:
  - `Style` (class, line 85) `class Style`
  - `guess_efi_arch` (method, line 93) `def guess_efi_arch()`
  - `page` (method, line 119) `def page(text, enabled)`
  - `shell_join` (method, line 128) `def shell_join(cmd)`
  - `round_up` (method, line 133) `def round_up(x, blocksize)`
  - `try_import` (method, line 137) `def try_import(modname, name)`
  - `read_env_file` (method, line 144) `def read_env_file(text)`
  - `get_zboot_kernel` (method, line 163) `def get_zboot_kernel(f)`
  - `maybe_decompress` (method, line 213) `def maybe_decompress(filename)`
  - `UkifyConfig` (class, line 270) `class UkifyConfig`
  - `Uname` (class, line 323) `class Uname`
  - `Section` (class, line 424) `class Section`
  - `UKI` (class, line 481) `class UKI`
  - `SignTool` (class, line 502) `class SignTool`
  - `PeSign` (class, line 523) `class PeSign(SignTool)`
  - `SbSign` (class, line 556) `class SbSign(SignTool)`
  - `SystemdSbSign` (class, line 588) `class SystemdSbSign(SignTool)`
  - `parse_banks` (method, line 632) `def parse_banks(s)`
  - `parse_phase_paths` (method, line 648) `def parse_phase_paths(s)`
  - `check_splash` (method, line 660) `def check_splash(filename)`
  - `check_inputs` (method, line 674) `def check_inputs(opts)`
  - `check_cert_and_keys_nonexistent` (method, line 696) `def check_cert_and_keys_nonexistent(opts)`
  - `find_tool` (method, line 707) `def find_tool(name, fallback, opts, msg)`
  - `combine_signatures` (method, line 728) `def combine_signatures(pcrsigs)`
  - `key_path_groups` (method, line 738) `def key_path_groups(opts)`
  - `pe_strip_section_name` (method, line 756) `def pe_strip_section_name(name)`
  - `pe_section_size` (method, line 760) `def pe_section_size(section)`
  - `call_systemd_measure` (method, line 764) `def call_systemd_measure(uki, opts, profile_start)`
  - `join_initrds` (method, line 910) `def join_initrds(initrds)`
  - `pairwise` (method, line 929) `def pairwise(iterable)`
  - `PEError` (class, line 935) `class PEError(Exception)`
  - `pe_add_sections` (method, line 939) `def pe_add_sections(opts, uki, output)`
  - `merge_sbat` (method, line 1133) `def merge_sbat(input_pe, input_text)`
  - `device_make_descriptor` (method, line 1183) `def device_make_descriptor(device_type, size)`
  - `pack_device` (method, line 1187) `def pack_device(offsets, devtype, name, compatible_or_fwid, chids)`
  - `pack_strings` (method, line 1201) `def pack_strings(strings, base)`
  - `parse_hwid_dir` (method, line 1212) `def parse_hwid_dir(path)`
  - `parse_efifw_dir` (method, line 1272) `def parse_efifw_dir(path)`
  - `make_uki` (method, line 1319) `def make_uki(opts)`
  - `temporary_umask` (method, line 1560) `def temporary_umask(mask)`
  - `generate_key_cert_pair` (method, line 1570) `def generate_key_cert_pair(common_name, valid_days, keylength)`
  - `generate_priv_pub_key_pair` (method, line 1631) `def generate_priv_pub_key_pair(keylength)`
  - `generate_keys` (method, line 1652) `def generate_keys(opts)`
  - `inspect_section` (method, line 1695) `def inspect_section(opts, section)`
  - `inspect_sections` (method, line 1738) `def inspect_sections(opts)`
  - `ConfigItem` (class, line 1750) `class ConfigItem`
  - `apply_config` (method, line 2244) `def apply_config(namespace, filename)`
  - `config_example` (method, line 2300) `def config_example()`
  - `PagerHelpAction` (class, line 2313) `class PagerHelpAction(_HelpAction)`
  - `create_parser` (method, line 2325) `def create_parser()`
  - `resolve_at_path` (method, line 2356) `def resolve_at_path(value)`
  - `finalize_options` (method, line 2363) `def finalize_options(opts)`
  - `parse_args` (method, line 2534) `def parse_args(args)`
  - `main` (method, line 2547) `def main()`
  - `from_namespace` (method, line 319) `def from_namespace(cls, ns)`
  - `scrape_x86` (method, line 336) `def scrape_x86(cls, filename, opts)`
  - `scrape_elf` (method, line 356) `def scrape_elf(cls, filename, opts)`
  - `scrape_generic` (method, line 378) `def scrape_generic(cls, filename, opts)`
  - `scrape` (method, line 392) `def scrape(cls, filename, opts)`
  - `create` (method, line 432) `def create(cls, name, contents)`
  - `parse_input` (method, line 445) `def parse_input(cls, s)`
  - `parse_output` (method, line 462) `def parse_output(cls, s)`
  - `check_name` (method, line 471) `def check_name(self)`
  - `add_section` (method, line 485) `def add_section(self, section)`
  - `sign` (method, line 504) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 508) `def verify(input_f, opts)`
  - `from_string` (method, line 512) `def from_string(name)`
  - `sign` (method, line 525) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 544) `def verify(input_f, opts)`
  - `sign` (method, line 558) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 576) `def verify(input_f, opts)`
  - `sign` (method, line 590) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 628) `def verify(input_f, opts)`
  - `config_list_prepend` (method, line 1752) `def config_list_prepend(namespace, group, dest, value)`
  - `config_set_if_unset` (method, line 1768) `def config_set_if_unset(namespace, group, dest, value)`
  - `config_set` (method, line 1782) `def config_set(namespace, group, dest, value)`
  - `config_set_group` (method, line 1795) `def config_set_group(namespace, group, dest, value)`
  - `parse_boolean` (method, line 1818) `def parse_boolean(s)`
  - `_names` (method, line 1844) `def _names(self)`
  - `argparse_dest` (method, line 1847) `def argparse_dest(self)`
  - `add_to` (method, line 1853) `def add_to(self, parser)`
  - `apply_config` (method, line 1862) `def apply_config(self, namespace, section, group, key, value)`
  - `config_example` (method, line 1894) `def config_example(self)`
  - `__call__` (method, line 2314) `def __call__(self, parser, namespace, values, option_string)`
- Depends on: `src/include/uapi/linux/sched/types.h`
- Imported by: `src/boot/generate-hwids-section.py`, `src/ukify/test/test_ukify.py`

## src/update-done/update-done.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `save_timestamp` (function, line 24) `static int save_timestamp(const char *dir, struct timespec *ts)`
  - `help` (function, line 63) `static int help(void)`
  - `parse_argv` (function, line 90) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 99) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 120) `static int run(int argc, char *argv[])`

## src/update-utmp/update-utmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 17)
  - `context_clear` (function, line 21) `static void context_clear(Context *c)`
  - `get_startup_monotonic_time` (function, line 28) `static int get_startup_monotonic_time(Context *c, usec_t *ret)`
  - `verb_on_reboot` (function, line 53) `static int verb_on_reboot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_on_shutdown` (function, line 82) `static int verb_on_shutdown(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 103) `static int run(int argc, char *argv[])`

## src/user-sessions/user-sessions.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char *argv[])`

## src/validatefs/validatefs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ValidateFields` (struct, line 109)
  - `help` (function, line 33) `static int help(void)`
  - `parse_argv` (function, line 58) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 67) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `validate_fields_done` (function, line 115) `static void validate_fields_done(ValidateFields *f)`
  - `validate_fields_gpt_type_uuid_as_string` (function, line 123) `static char* validate_fields_gpt_type_uuid_as_string(const ValidateFields *f)`
  - `FOREACH_ARRAY` (function, line 128) `FOREACH_ARRAY(u, f->gpt_type_uuid, f->n_gpt_type_uuid)`
  - `validate_fields_read` (function, line 140) `static int validate_fields_read(int fd, ValidateFields *ret)`
  - `STRV_FOREACH` (function, line 154) `STRV_FOREACH(i, l)`
  - `validate_mount_point` (function, line 204) `static int validate_mount_point(const char *path, const ValidateFields *f)`
  - `STRV_FOREACH` (function, line 211) `STRV_FOREACH(i, f->mount_point)`
  - `validate_gpt_label` (function, line 235) `static int validate_gpt_label(blkid_probe b, const ValidateFields *f)`
  - `validate_gpt_type` (function, line 255) `static int validate_gpt_type(blkid_probe b, const ValidateFields *f)`
  - `validate_gpt_metadata_one` (function, line 285) `static int validate_gpt_metadata_one(sd_device *d, const char *path, const ValidateFields *f)`
  - `validate_gpt_metadata` (function, line 340) `static int validate_gpt_metadata(int fd, const char *path, const ValidateFields *f)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 359) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(d, child, suffix)`
  - `validate_fields_check` (function, line 379) `static int validate_fields_check(int fd, const char *path, const ValidateFields *f)`
  - `run` (function, line 398) `static int run(int argc, char *argv[])`

## src/varlinkctl/varlinkctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PushFds` (struct, line 42)
  - `GetInfoData` (struct, line 355)
  - `GetInterfaceDescriptionData` (struct, line 462)
  - `push_fds_done` (function, line 59) `static void push_fds_done(PushFds *p)`
  - `help` (function, line 69) `static int help(void)`
  - `verb_help` (function, line 125) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 129) `static int parse_argv(int argc, char *argv[])`
  - `varlink_connect_auto` (function, line 303) `static int varlink_connect_auto(sd_varlink **ret, const char *where)`
  - `get_info_data_done` (function, line 362) `static void get_info_data_done(GetInfoData *d)`
  - `verb_info` (function, line 368) `static int verb_info(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `break_columns` (function, line 446) `static size_t break_columns(void)`
  - `verb_introspect` (function, line 465) `static int verb_introspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 516) `STRV_FOREACH(i, interfaces)`
  - `reply_callback` (function, line 594) `static int reply_callback(
                sd_varlink *link,
                sd_json_variant *par...`
  - `verb_call` (function, line 636) `static int verb_call(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 710) `FOREACH_ARRAY(f, arg_push_fds.fds, arg_push_fds.n_fds)`
  - `verb_validate_idl` (function, line 948) `static int verb_validate_idl(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_registry` (function, line 997) `static int verb_list_registry(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1023) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `varlinkctl_main` (function, line 1096) `static int varlinkctl_main(int argc, char *argv[])`
  - `run` (function, line 1112) `static int run(int argc, char *argv[])`

## src/vconsole/vconsole-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 34)
  - `unipair` (struct, line 498)
  - `context_done` (function, line 41) `static void context_done(Context *c)`
  - `context_merge_config` (function, line 59) `static void context_merge_config(
                Context *dst,
                Context *src,
   ...`
  - `context_read_creds` (function, line 74) `static int context_read_creds(Context *c)`
  - `context_read_env` (function, line 93) `static int context_read_env(Context *c)`
  - `context_read_proc_cmdline` (function, line 116) `static int context_read_proc_cmdline(Context *c)`
  - `context_load_config` (function, line 143) `static void context_load_config(Context *c)`
  - `verify_vc_device` (function, line 156) `static int verify_vc_device(int fd)`
  - `verify_vc_allocation` (function, line 166) `static int verify_vc_allocation(unsigned idx)`
  - `verify_vc_allocation_byfd` (function, line 174) `static int verify_vc_allocation_byfd(int fd)`
  - `verify_vc_kbmode` (function, line 184) `static int verify_vc_kbmode(int fd)`
  - `verify_vc_display_mode` (function, line 203) `static int verify_vc_display_mode(int fd)`
  - `toggle_utf8_vc` (function, line 217) `static int toggle_utf8_vc(const char *name, int fd, bool utf8)`
  - `toggle_utf8_sysfs` (function, line 244) `static int toggle_utf8_sysfs(bool utf8)`
  - `keyboard_load_and_wait` (function, line 258) `static int keyboard_load_and_wait(const char *vc, Context *c, bool utf8)`
  - `font_load_and_wait` (function, line 317) `static int font_load_and_wait(const char *vc, Context *c)`
  - `setup_remaining_vcs` (function, line 397) `static void setup_remaining_vcs(int src_fd, unsigned src_idx, bool utf8)`
  - `find_source_vc` (function, line 514) `static int find_source_vc(char **ret_path, unsigned *ret_idx)`
  - `verify_source_vc` (function, line 576) `static int verify_source_vc(char **ret_path, const char *src_vc)`
  - `run` (function, line 614) `static int run(int argc, char **argv)`
  - `context_merge` (macro, line 51)

## src/volatile-root/volatile-root.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_volatile` (function, line 20) `static int make_volatile(const char *path)`
  - `make_overlay` (function, line 73) `static int make_overlay(const char *path)`
  - `run` (function, line 118) `static int run(int argc, char *argv[])`

## src/vpick/vpick-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 55) `static int help(void)`
  - `parse_argv` (function, line 91) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 221) `static int run(int argc, char *argv[])`

## test/fuzz/generate-directives.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## test/integration-tests/TEST-07-PID1/TEST-07-PID1.units/issue14566-repro.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-16-EXTEND-TIMEOUT/TEST-16-EXTEND-TIMEOUT.units/extend-timeout.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-52-HONORFIRSTSHUTDOWN/TEST-52-HONORFIRSTSHUTDOWN.units/test-honor-first-shutdown.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-54-CREDS/TEST-54-CREDS.units/refresh.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `dump_creds_tree` (function, line 9)
  - `on_sighup` (function, line 13)

## test/integration-tests/TEST-74-AUX-UTILS/TEST-74-AUX-UTILS.units/proxy-echo.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## test/integration-tests/integration-test-wrapper.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `Summary` (class, line 45) `class Summary`
  - `process_coredumps` (method, line 78) `def process_coredumps(args, journal_file)`
  - `process_sanitizer_report` (method, line 123) `def process_sanitizer_report(args, journal_file)`
  - `process_coverage` (method, line 244) `def process_coverage(args, summary, name, journal_file)`
  - `statfs` (method, line 356) `def statfs(path)`
  - `onsignal` (method, line 368) `def onsignal(signal, frame)`
  - `main` (method, line 377) `def main()`
  - `get` (method, line 54) `def get(cls, args)`
- Depends on: `src/include/uapi/linux/sched/types.h`

## test/test-network/systemd-networkd-tests.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later systemd-networkd tests  These tests can be executed in the systemd mkosi imag
- Language: py
- Symbols:
  - `rm_f` (function, line 110) `def rm_f(path)`
  - `rm_rf` (function, line 114) `def rm_rf(path)`
  - `cp` (function, line 117) `def cp(src, dst)`
  - `cp_r` (function, line 120) `def cp_r(src, dst)`
  - `mkdir_p` (function, line 123) `def mkdir_p(path)`
  - `touch` (function, line 126) `def touch(path)`
  - `check_output` (function, line 130) `def check_output()`
  - `call` (function, line 140) `def call()`
  - `call_check` (function, line 145) `def call_check()`
  - `call_quiet` (function, line 150) `def call_quiet()`
  - `run` (function, line 154) `def run()`
  - `check_json` (function, line 159) `def check_json(string)`
  - `is_module_available` (function, line 166) `def is_module_available()`
  - `expectedFailureIfModuleIsNotAvailable` (function, line 174) `def expectedFailureIfModuleIsNotAvailable()`
  - `expectedFailureIfERSPANv0IsNotSupported` (function, line 180) `def expectedFailureIfERSPANv0IsNotSupported()`
  - `expectedFailureIfERSPANv2IsNotSupported` (function, line 189) `def expectedFailureIfERSPANv2IsNotSupported()`
  - `expectedFailureIfRoutingPolicyPortRangeIsNotAvailable` (function, line 198) `def expectedFailureIfRoutingPolicyPortRangeIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyIPProtoIsNotAvailable` (function, line 206) `def expectedFailureIfRoutingPolicyIPProtoIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyUIDRangeIsNotAvailable` (function, line 216) `def expectedFailureIfRoutingPolicyUIDRangeIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyL3MasterDeviceIsNotAvailable` (function, line 227) `def expectedFailureIfRoutingPolicyL3MasterDeviceIsNotAvailable()`
  - `expectedFailureIfNexthopIsNotAvailable` (function, line 235) `def expectedFailureIfNexthopIsNotAvailable()`
  - `expectedFailureIfAlternativeNameIsNotAvailable` (function, line 242) `def expectedFailureIfAlternativeNameIsNotAvailable()`
  - `expectedFailureIfNetdevsimWithSRIOVIsNotAvailable` (function, line 253) `def expectedFailureIfNetdevsimWithSRIOVIsNotAvailable()`
  - `expectedFailureIfKernelReturnsInvalidFlags` (function, line 273) `def expectedFailureIfKernelReturnsInvalidFlags()`
  - `compare_kernel_version` (function, line 289) `def compare_kernel_version(min_kernel_version)`
  - `copy_network_unit` (function, line 305) `def copy_network_unit()`
  - `copy_credential` (function, line 337) `def copy_credential(src, target)`
  - `remove_network_unit` (function, line 342) `def remove_network_unit()`
  - `touch_network_unit` (function, line 359) `def touch_network_unit()`
  - `clear_network_units` (function, line 363) `def clear_network_units()`
  - `copy_networkd_conf_dropin` (function, line 376) `def copy_networkd_conf_dropin()`
  - `remove_networkd_conf_dropin` (function, line 382) `def remove_networkd_conf_dropin()`
  - `clear_networkd_conf_dropins` (function, line 387) `def clear_networkd_conf_dropins()`
  - `setup_systemd_udev_rules` (function, line 390) `def setup_systemd_udev_rules()`
  - `clear_networkd_state_files` (function, line 408) `def clear_networkd_state_files()`
  - `copy_udev_rule` (function, line 411) `def copy_udev_rule()`
  - `remove_udev_rule` (function, line 417) `def remove_udev_rule()`
  - `clear_udev_rules` (function, line 422) `def clear_udev_rules()`
  - `save_active_units` (function, line 425) `def save_active_units()`
  - `restore_active_units` (function, line 443) `def restore_active_units()`
  - `create_unit_dropin` (function, line 480) `def create_unit_dropin(unit, contents)`
  - `create_service_dropin` (function, line 485) `def create_service_dropin(service, command, additional_settings)`
  - `setup_system_units` (function, line 522) `def setup_system_units()`
  - `clear_system_units` (function, line 617) `def clear_system_units()`
  - `link_exists` (function, line 634) `def link_exists()`
  - `link_resolve` (function, line 640) `def link_resolve(link)`
  - `remove_link` (function, line 643) `def remove_link()`
  - `save_existing_links` (function, line 650) `def save_existing_links()`
  - `unmanage_existing_links` (function, line 659) `def unmanage_existing_links()`
  - `flush_links` (function, line 668) `def flush_links()`
  - `flush_nexthops` (function, line 672) `def flush_nexthops()`
  - `save_routes` (function, line 678) `def save_routes()`
  - `flush_routes` (function, line 685) `def flush_routes()`
  - `save_routing_policy_rules` (function, line 701) `def save_routing_policy_rules()`
  - `flush_routing_policy_rules` (function, line 713) `def flush_routing_policy_rules()`
  - `flush_fou_ports` (function, line 731) `def flush_fou_ports()`
  - `flush_l2tp_tunnels` (function, line 739) `def flush_l2tp_tunnels()`
  - `save_timezone` (function, line 761) `def save_timezone()`
  - `restore_timezone` (function, line 769) `def restore_timezone()`
  - `read_link_attr` (function, line 773) `def read_link_attr()`
  - `read_manager_state_file` (function, line 777) `def read_manager_state_file()`
  - `read_link_state_file` (function, line 781) `def read_link_state_file(link)`
  - `read_ip_sysctl_attr` (function, line 787) `def read_ip_sysctl_attr(link, attribute, ipv)`
  - `read_ip_neigh_sysctl_attr` (function, line 791) `def read_ip_neigh_sysctl_attr(link, attribute, ipv)`
  - `read_ipv6_sysctl_attr` (function, line 795) `def read_ipv6_sysctl_attr(link, attribute)`
  - `read_ipv6_neigh_sysctl_attr` (function, line 798) `def read_ipv6_neigh_sysctl_attr(link, attribute)`
  - `read_ipv4_sysctl_attr` (function, line 801) `def read_ipv4_sysctl_attr(link, attribute)`
  - `read_mpls_sysctl_attr` (function, line 804) `def read_mpls_sysctl_attr(link, attribute)`
  - `stop_by_pid_file` (function, line 807) `def stop_by_pid_file(pid_file)`
  - `dnr_v4_instance_data` (function, line 824) `def dnr_v4_instance_data(adn, addrs, prio, alpns, dohpath)`
  - `dnr_v6_instance_data` (function, line 848) `def dnr_v6_instance_data(adn, addrs, prio, alpns, dohpath)`
  - `start_dnsmasq` (function, line 872) `def start_dnsmasq()`
  - `stop_dnsmasq` (function, line 903) `def stop_dnsmasq()`
  - `read_dnsmasq_log_file` (function, line 908) `def read_dnsmasq_log_file()`
  - `start_isc_dhcpd` (function, line 912) `def start_isc_dhcpd(conf_file, ipv, interface)`
  - `stop_isc_dhcpd` (function, line 918) `def stop_isc_dhcpd()`
  - `get_dbus_link_path` (function, line 922) `def get_dbus_link_path(link)`
  - `get_dhcp_client_state` (function, line 933) `def get_dhcp_client_state(link, family)`
  - `get_dhcp4_client_state` (function, line 943) `def get_dhcp4_client_state(link)`
  - `get_dhcp6_client_state` (function, line 946) `def get_dhcp6_client_state(link)`
  - `get_link_description` (function, line 949) `def get_link_description(link)`
  - `start_radvd` (function, line 963) `def start_radvd()`
  - `stop_radvd` (function, line 973) `def stop_radvd()`
  - `radvd_check_config` (function, line 976) `def radvd_check_config(config_file)`
  - `networkd_invocation_id` (function, line 986) `def networkd_invocation_id()`
  - `networkd_pid` (function, line 989) `def networkd_pid()`
  - `read_networkd_log` (function, line 992) `def read_networkd_log(invocation_id, since)`
  - `networkd_is_failed` (function, line 1006) `def networkd_is_failed()`
  - `stop_networkd` (function, line 1009) `def stop_networkd(show_logs, check_failed)`
  - `start_networkd` (function, line 1035) `def start_networkd()`
  - `restart_networkd` (function, line 1041) `def restart_networkd(show_logs)`
  - `networkctl` (function, line 1054) `def networkctl()`
  - `networkctl_status` (function, line 1060) `def networkctl_status()`
  - `networkctl_json` (function, line 1063) `def networkctl_json()`
  - `networkctl_reconfigure` (function, line 1066) `def networkctl_reconfigure()`
  - `networkctl_reload` (function, line 1069) `def networkctl_reload()`
  - `resolvectl` (function, line 1072) `def resolvectl()`
  - `timedatectl` (function, line 1075) `def timedatectl()`
  - `udevadm` (function, line 1078) `def udevadm()`
  - `udevadm_reload` (function, line 1081) `def udevadm_reload()`
  - `udevadm_trigger` (function, line 1084) `def udevadm_trigger()`
  - `setup_common` (function, line 1087) `def setup_common()`
  - `tear_down_common` (function, line 1097) `def tear_down_common()`
  - `setUpModule` (function, line 1137) `def setUpModule()`
  - `tearDownModule` (function, line 1158) `def tearDownModule()`
  - `Utilities` (class, line 1174) `class Utilities`
  - `NetworkctlTests` (class, line 1412) `class NetworkctlTests(TestCase, Utilities)`
  - `NetworkdMatchTests` (class, line 1624) `class NetworkdMatchTests(TestCase, Utilities)`
  - `WaitOnlineTests` (class, line 1682) `class WaitOnlineTests(TestCase, Utilities)`
  - `NetworkdNetDevTests` (class, line 1817) `class NetworkdNetDevTests(TestCase, Utilities)`
  - `NetworkdL2TPTests` (class, line 3452) `class NetworkdL2TPTests(TestCase, Utilities)`
  - `NetworkdNetworkTests` (class, line 3532) `class NetworkdNetworkTests(TestCase, Utilities)`
  - `NetworkdTCTests` (class, line 5588) `class NetworkdTCTests(TestCase, Utilities)`
  - `NetworkdStateFileTests` (class, line 5904) `class NetworkdStateFileTests(TestCase, Utilities)`
  - `NetworkdBondTests` (class, line 6018) `class NetworkdBondTests(TestCase, Utilities)`
  - `NetworkdBridgeTests` (class, line 6155) `class NetworkdBridgeTests(TestCase, Utilities)`
  - `NetworkdSRIOVTests` (class, line 6570) `class NetworkdSRIOVTests(TestCase, Utilities)`
  - `NetworkdLLDPTests` (class, line 6693) `class NetworkdLLDPTests(TestCase, Utilities)`
  - `NetworkdRATests` (class, line 6810) `class NetworkdRATests(TestCase, Utilities)`
  - `NetworkdDHCPServerTests` (class, line 7252) `class NetworkdDHCPServerTests(TestCase, Utilities)`
  - `NetworkdDHCPServerRelayAgentTests` (class, line 7468) `class NetworkdDHCPServerRelayAgentTests(TestCase, Utilities)`
  - `NetworkdDHCPClientTests` (class, line 7503) `class NetworkdDHCPClientTests(TestCase, Utilities)`
  - `NetworkdDHCPPDTests` (class, line 8808) `class NetworkdDHCPPDTests(TestCase, Utilities)`
  - `NetworkdIPv6PrefixTests` (class, line 9351) `class NetworkdIPv6PrefixTests(TestCase, Utilities)`
  - `NetworkdMTUTests` (class, line 9458) `class NetworkdMTUTests(TestCase, Utilities)`
  - `NetworkdSysctlTest` (class, line 9536) `class NetworkdSysctlTest(TestCase, Utilities)`
  - `f` (method, line 175) `def f(func)`
  - `f` (method, line 182) `def f(func)`
  - `f` (method, line 191) `def f(func)`
  - `f` (method, line 199) `def f(func)`
  - `f` (method, line 207) `def f(func)`
  - `f` (method, line 217) `def f(func)`
  - `f` (method, line 228) `def f(func)`
  - `f` (method, line 236) `def f(func)`
  - `f` (method, line 243) `def f(func)`
  - `f` (method, line 254) `def f(func)`
  - `f` (method, line 278) `def f(func)`
  - `rm_unit` (method, line 618) `def rm_unit(name)`
  - `save` (method, line 704) `def save(ipv)`
  - `flush` (method, line 714) `def flush(ipv, saved_rules)`
  - `SvcParam` (class, line 829) `class SvcParam(Enum)`
  - `SvcParam` (class, line 853) `class SvcParam(Enum)`
  - `check_link_exists` (method, line 1177) `def check_link_exists(self)`
  - `check_link_attr` (method, line 1183) `def check_link_attr(self)`
  - `check_bridge_port_attr` (method, line 1186) `def check_bridge_port_attr(self, master, port, attribute, expected, allow_enoent)`
  - `check_ipv4_sysctl_attr` (method, line 1193) `def check_ipv4_sysctl_attr(self, link, attribute, expected)`
  - `check_ipv6_sysctl_attr` (method, line 1196) `def check_ipv6_sysctl_attr(self, link, attribute, expected)`
  - `check_ipv6_neigh_sysctl_attr` (method, line 1199) `def check_ipv6_neigh_sysctl_attr(self, link, attribute, expected)`
  - `check_mpls_sysctl_attr` (method, line 1202) `def check_mpls_sysctl_attr(self, link, attribute, expected)`
  - `wait_links` (method, line 1205) `def wait_links(self)`
  - `wait_activated` (method, line 1213) `def wait_activated(self, link, state, trial)`
  - `wait_operstate` (method, line 1226) `def wait_operstate(self, link, operstate, setup_state, setup_timeout, fail_assert)`
  - `wait_online` (method, line 1258) `def wait_online(self)`
  - `wait_address` (method, line 1311) `def wait_address(self, link, address_regex, scope, ipv, timeout_sec)`
  - `wait_address_dropped` (method, line 1320) `def wait_address_dropped(self, link, address_regex, scope, ipv, timeout_sec)`
  - `wait_route` (method, line 1329) `def wait_route(self, link, route_regex, table, ipv, timeout_sec)`
  - `wait_route_dropped` (method, line 1338) `def wait_route_dropped(self, link, route_regex, table, ipv, timeout_sec)`
  - `check_netlabel` (method, line 1347) `def check_netlabel(self, interface, address, label)`
  - `setup_nftset` (method, line 1359) `def setup_nftset(self, filter_name, filter_type, flags)`
  - `teardown_nftset` (method, line 1370) `def teardown_nftset(self)`
  - `check_nftset` (method, line 1382) `def check_nftset(self, filter_name, contents)`
  - `check_networkd_log` (method, line 1390) `def check_networkd_log(self, contents, since, trial)`
  - `networkctl_check_unit` (method, line 1398) `def networkctl_check_unit(self, ifname, netdev_file, network_file, link_file)`
  - `setUp` (method, line 1414) `def setUp(self)`
  - `tearDown` (method, line 1417) `def tearDown(self)`
  - `test_altname` (method, line 1421) `def test_altname(self)`
  - `test_rename_to_altname` (method, line 1430) `def test_rename_to_altname(self)`
  - `test_reconfigure` (method, line 1440) `def test_reconfigure(self)`
  - `test_renew` (method, line 1485) `def test_renew(self)`
  - `test_up_down` (method, line 1506) `def test_up_down(self)`
  - `test_reload` (method, line 1520) `def test_reload(self)`
  - `test_glob` (method, line 1543) `def test_glob(self)`
  - `test_mtu` (method, line 1569) `def test_mtu(self)`
  - `test_type` (method, line 1578) `def test_type(self)`
  - `test_unit_file` (method, line 1591) `def test_unit_file(self)`
  - `test_delete_links` (method, line 1614) `def test_delete_links(self)`
  - `test_label` (method, line 1621) `def test_label(self)`
  - `setUp` (method, line 1626) `def setUp(self)`
  - `tearDown` (method, line 1629) `def tearDown(self)`
  - `test_match` (method, line 1633) `def test_match(self)`
  - `test_match_udev_property` (method, line 1673) `def test_match_udev_property(self)`
  - `setUp` (method, line 1684) `def setUp(self)`
  - `tearDown` (method, line 1687) `def tearDown(self)`
  - `test_wait_online_any` (method, line 1690) `def test_wait_online_any(self)`
  - `do_test_wait_online_dns` (method, line 1699) `def do_test_wait_online_dns(self, global_dns, fallback_dns, expect_timeout, network_dropin)`
  - `test_wait_online_dns` (method, line 1765) `def test_wait_online_dns(self)`
  - `test_wait_online_dns_global` (method, line 1769) `def test_wait_online_dns_global(self)`
  - `test_wait_online_dns_expect_timeout` (method, line 1783) `def test_wait_online_dns_expect_timeout(self)`
  - `test_wait_online_dns_expect_timeout_global` (method, line 1797) `def test_wait_online_dns_expect_timeout_global(self)`
  - `setUp` (method, line 1819) `def setUp(self)`
  - `tearDown` (method, line 1822) `def tearDown(self)`
  - `test_dropin_and_name_conflict` (method, line 1825) `def test_dropin_and_name_conflict(self)`
  - `test_bareudp` (method, line 1836) `def test_bareudp(self)`
  - `test_batadv` (method, line 1854) `def test_batadv(self)`
  - `test_bridge` (method, line 1869) `def test_bridge(self)`
  - `test_bond` (method, line 1904) `def test_bond(self)`
  - `check_vlan` (method, line 1945) `def check_vlan(self, id, flags)`
  - `test_vlan` (method, line 1980) `def test_vlan(self)`
  - `test_vlan_on_bond` (method, line 2006) `def test_vlan_on_bond(self)`
  - `test_macvtap` (method, line 2024) `def test_macvtap(self)`
  - `test_macvlan` (method, line 2055) `def test_macvlan(self)`
  - `test_ipvlan` (method, line 2110) `def test_ipvlan(self)`
  - `test_hsr` (method, line 2139) `def test_hsr(self)`
  - `test_ipvtap` (method, line 2172) `def test_ipvtap(self)`
  - `test_veth` (method, line 2200) `def test_veth(self)`
  - `check_tuntap` (method, line 2238) `def check_tuntap(self, attached)`
  - `test_tuntap` (method, line 2288) `def test_tuntap(self)`
  - `test_vrf` (method, line 2321) `def test_vrf(self)`
  - `test_vcan` (method, line 2333) `def test_vcan(self)`
  - `test_vxcan` (method, line 2362) `def test_vxcan(self)`
  - `test_wireguard` (method, line 2377) `def test_wireguard(self)`
  - `test_geneve` (method, line 2515) `def test_geneve(self)`
  - `_test_ipip_tunnel` (method, line 2533) `def _test_ipip_tunnel(self, mode)`
  - `test_ipip_tunnel` (method, line 2579) `def test_ipip_tunnel(self)`
  - `test_gre_tunnel` (method, line 2591) `def test_gre_tunnel(self)`
  - `test_ip6gre_tunnel` (method, line 2647) `def test_ip6gre_tunnel(self)`
  - `test_gretap_tunnel` (method, line 2685) `def test_gretap_tunnel(self)`
  - `test_ip6gretap_tunnel` (method, line 2721) `def test_ip6gretap_tunnel(self)`
  - `test_vti_tunnel` (method, line 2747) `def test_vti_tunnel(self)`
  - `test_vti6_tunnel` (method, line 2787) `def test_vti6_tunnel(self)`
  - `_test_ip6tnl_tunnel` (method, line 2820) `def _test_ip6tnl_tunnel(self, mode)`
  - `test_ip6tnl_tunnel` (method, line 2895) `def test_ip6tnl_tunnel(self)`
  - `_test_sit_tunnel` (method, line 2907) `def _test_sit_tunnel(self, mode)`
  - `test_sit_tunnel` (method, line 2958) `def test_sit_tunnel(self)`
  - `test_isatap_tunnel` (method, line 2970) `def test_isatap_tunnel(self)`
  - `test_6rd_tunnel` (method, line 2986) `def test_6rd_tunnel(self)`
  - `test_erspan_tunnel_v0` (method, line 3003) `def test_erspan_tunnel_v0(self)`
  - `test_erspan_tunnel_v1` (method, line 3043) `def test_erspan_tunnel_v1(self)`
  - `test_erspan_tunnel_v2` (method, line 3086) `def test_erspan_tunnel_v2(self)`
  - `test_tunnel_independent` (method, line 3128) `def test_tunnel_independent(self)`
  - `test_tunnel_independent_loopback` (method, line 3135) `def test_tunnel_independent_loopback(self)`
  - `test_xfrm` (method, line 3143) `def test_xfrm(self)`
  - `test_fou` (method, line 3169) `def test_fou(self)`
  - `test_vxlan` (method, line 3206) `def test_vxlan(self)`
  - `test_macsec` (method, line 3278) `def test_macsec(self)`
  - `test_nlmon` (method, line 3312) `def test_nlmon(self)`
  - `test_ifb` (method, line 3324) `def test_ifb(self)`
  - `test_rps_cpu_1` (method, line 3336) `def test_rps_cpu_1(self)`
  - `test_rps_cpu_0_1` (method, line 3348) `def test_rps_cpu_0_1(self)`
  - `test_rps_cpu_multi` (method, line 3360) `def test_rps_cpu_multi(self)`
  - `test_rps_cpu` (method, line 3371) `def test_rps_cpu(self)`
  - `setUp` (method, line 3454) `def setUp(self)`
  - `tearDown` (method, line 3457) `def tearDown(self)`
  - `test_l2tp_udp` (method, line 3461) `def test_l2tp_udp(self)`
  - `test_l2tp_ip` (method, line 3498) `def test_l2tp_ip(self)`
  - `setUp` (method, line 3534) `def setUp(self)`
  - `tearDown` (method, line 3537) `def tearDown(self)`
  - `test_ID_NET_MANAGED_BY` (method, line 3540) `def test_ID_NET_MANAGED_BY(self)`
  - `verify_address_static` (method, line 3551) `def verify_address_static(self, label1, label2, label3, broadcast1, broadcast2, broadcast3, peer1, peer2, peer3, peer4, peer5, peer6, scope1, scope2, deprecated1, deprecated2, deprecated3, deprecated4, route_metric, flag1, flag2, flag3, flag4, ip4_null_16, ip4_null_24, ip6_null_73, ip6_null_74)`
  - `test_address_static` (method, line 3663) `def test_address_static(self)`
  - `test_address_ipv4acd` (method, line 3861) `def test_address_ipv4acd(self)`
  - `test_address_peer_ipv4` (method, line 3887) `def test_address_peer_ipv4(self)`
  - `test_prefix_route` (method, line 3903) `def test_prefix_route(self)`
  - `test_configure_without_carrier` (method, line 3969) `def test_configure_without_carrier(self)`
  - `test_configure_without_carrier_yes_ignore_carrier_loss_no` (method, line 3993) `def test_configure_without_carrier_yes_ignore_carrier_loss_no(self)`
  - `check_routing_policy_rule_test1` (method, line 4021) `def check_routing_policy_rule_test1(self)`
  - `check_routing_policy_rule_dummy98` (method, line 4080) `def check_routing_policy_rule_dummy98(self)`
  - `_test_routing_policy_rule` (method, line 4087) `def _test_routing_policy_rule(self, manage_foreign_routes)`
  - `test_routing_policy_rule` (method, line 4119) `def test_routing_policy_rule(self)`
  - `test_routing_policy_rule_restart_and_reconfigure` (method, line 4131) `def test_routing_policy_rule_restart_and_reconfigure(self)`
  - `test_routing_policy_rule_reconfigure` (method, line 4156) `def test_routing_policy_rule_reconfigure(self)`
  - `test_routing_policy_rule_manual` (method, line 4216) `def test_routing_policy_rule_manual(self)`
  - `test_routing_policy_rule_port_range` (method, line 4256) `def test_routing_policy_rule_port_range(self)`
  - `test_routing_policy_rule_invert` (method, line 4271) `def test_routing_policy_rule_invert(self)`
  - `test_routing_policy_rule_l3mdev` (method, line 4285) `def test_routing_policy_rule_l3mdev(self)`
  - `test_routing_policy_rule_uidrange` (method, line 4296) `def test_routing_policy_rule_uidrange(self)`
  - `_check_route_static` (method, line 4308) `def _check_route_static(self, test1_is_managed)`
  - `_check_unreachable_routes_removed` (method, line 4424) `def _check_unreachable_routes_removed(self)`
  - `_test_route_static` (method, line 4457) `def _test_route_static(self, manage_foreign_routes)`
  - `test_route_static` (method, line 4502) `def test_route_static(self)`
  - `test_route_static_issue_35047` (method, line 4514) `def test_route_static_issue_35047(self)`
  - `test_route_static_issue_37714` (method, line 4554) `def test_route_static_issue_37714(self)`
  - `test_route_via_ipv6` (method, line 4590) `def test_route_via_ipv6(self)`
  - `test_route_static_issue_40106` (method, line 4610) `def test_route_static_issue_40106(self)`
  - `test_route_congctl` (method, line 4652) `def test_route_congctl(self)`
  - `test_route_vrf` (method, line 4671) `def test_route_vrf(self)`
  - `test_gateway_reconfigure` (method, line 4685) `def test_gateway_reconfigure(self)`
  - `test_gateway_clear_routes` (method, line 4705) `def test_gateway_clear_routes(self)`
  - `test_ip_route_ipv6_src_route` (method, line 4720) `def test_ip_route_ipv6_src_route(self)`
  - `test_route_preferred_source_with_existing_address` (method, line 4732) `def test_route_preferred_source_with_existing_address(self)`
  - `test_ip_link_mac_address` (method, line 4751) `def test_ip_link_mac_address(self)`
  - `test_ip_link_unmanaged` (method, line 4760) `def test_ip_link_unmanaged(self)`
  - `test_ipv6_address_label` (method, line 4766) `def test_ipv6_address_label(self)`
  - `test_ipv6_proxy_ndp` (method, line 4777) `def test_ipv6_proxy_ndp(self)`
  - `test_ipv6_neigh_retrans_time` (method, line 4788) `def test_ipv6_neigh_retrans_time(self)`
  - `test_neighbor` (method, line 4838) `def test_neighbor(self)`
  - `test_link_local_addressing` (method, line 4901) `def test_link_local_addressing(self)`
  - `test_link_local_addressing_ipv6ll` (method, line 4932) `def test_link_local_addressing_ipv6ll(self)`
  - `test_sysctl` (method, line 4960) `def test_sysctl(self)`
  - `test_sysctl_disable_ipv6` (method, line 4984) `def test_sysctl_disable_ipv6(self)`
  - `test_sysctl_mpls` (method, line 5033) `def test_sysctl_mpls(self)`
  - `test_bind_carrier` (method, line 5041) `def test_bind_carrier(self)`
  - `_test_activation_policy` (method, line 5115) `def _test_activation_policy(self, interface, test)`
  - `test_activation_policy` (method, line 5154) `def test_activation_policy(self)`
  - `_test_activation_policy_required_for_online` (method, line 5167) `def _test_activation_policy_required_for_online(self, policy, required)`
  - `test_activation_policy_required_for_online` (method, line 5205) `def test_activation_policy_required_for_online(self)`
  - `test_domain` (method, line 5218) `def test_domain(self)`
  - `test_keep_configuration_yes` (method, line 5229) `def test_keep_configuration_yes(self)`
  - `test_keep_configuration_static` (method, line 5247) `def test_keep_configuration_static(self)`
  - `check_keep_configuration_on_restart` (method, line 5267) `def check_keep_configuration_on_restart(self)`
  - `test_keep_configuration_on_restart` (method, line 5287) `def test_keep_configuration_on_restart(self)`
  - `test_keep_untracked_addresses` (method, line 5353) `def test_keep_untracked_addresses(self)`
  - `check_nexthop` (method, line 5378) `def check_nexthop(self, manage_foreign_nexthops, first)`
  - `_test_nexthop` (method, line 5487) `def _test_nexthop(self, manage_foreign_nexthops)`
  - `test_nexthop` (method, line 5576) `def test_nexthop(self)`
  - `setUp` (method, line 5590) `def setUp(self)`
  - `tearDown` (method, line 5593) `def tearDown(self)`
  - `test_qdisc_cake` (method, line 5597) `def test_qdisc_cake(self)`
  - `test_qdisc_codel` (method, line 5632) `def test_qdisc_codel(self)`
  - `test_qdisc_drr` (method, line 5643) `def test_qdisc_drr(self)`
  - `test_qdisc_ets` (method, line 5656) `def test_qdisc_ets(self)`
  - `test_qdisc_fq` (method, line 5670) `def test_qdisc_fq(self)`
  - `test_qdisc_fq_codel` (method, line 5684) `def test_qdisc_fq_codel(self)`
  - `test_qdisc_fq_pie` (method, line 5695) `def test_qdisc_fq_pie(self)`
  - `test_qdisc_gred` (method, line 5707) `def test_qdisc_gred(self)`
  - `test_qdisc_hhf` (method, line 5718) `def test_qdisc_hhf(self)`
  - `test_qdisc_htb_fifo` (method, line 5729) `def test_qdisc_htb_fifo(self)`
  - `test_qdisc_ingress` (method, line 5765) `def test_qdisc_ingress(self)`
  - `test_qdisc_mq` (method, line 5779) `def test_qdisc_mq(self)`
  - `test_qdisc_multiq` (method, line 5789) `def test_qdisc_multiq(self)`
  - `test_qdisc_netem` (method, line 5799) `def test_qdisc_netem(self)`
  - `test_qdisc_pie` (method, line 5816) `def test_qdisc_pie(self)`
  - `test_qdisc_qfq` (method, line 5827) `def test_qdisc_qfq(self)`
  - `test_qdisc_sfb` (method, line 5841) `def test_qdisc_sfb(self)`
  - `test_qdisc_sfq` (method, line 5852) `def test_qdisc_sfq(self)`
  - `test_qdisc_tbf` (method, line 5863) `def test_qdisc_tbf(self)`
  - `test_qdisc_teql` (method, line 5874) `def test_qdisc_teql(self)`
  - `test_qdisc_drop` (method, line 5888) `def test_qdisc_drop(self)`
  - `setUp` (method, line 5906) `def setUp(self)`
  - `tearDown` (method, line 5909) `def tearDown(self)`
  - `test_state_file` (method, line 5912) `def test_state_file(self)`
  - `test_address_state` (method, line 5988) `def test_address_state(self)`
  - `setUp` (method, line 6020) `def setUp(self)`
  - `tearDown` (method, line 6023) `def tearDown(self)`
  - `test_bond_keep_master` (method, line 6026) `def test_bond_keep_master(self)`
  - `test_bond_active_slave` (method, line 6058) `def test_bond_active_slave(self)`
  - `test_bond_primary_slave` (method, line 6082) `def test_bond_primary_slave(self)`
  - `test_bond_operstate` (method, line 6104) `def test_bond_operstate(self)`
  - `setUp` (method, line 6157) `def setUp(self)`
  - `tearDown` (method, line 6160) `def tearDown(self)`
  - `test_bridge_mac_none` (method, line 6163) `def test_bridge_mac_none(self)`
  - `test_bridge_vlan` (method, line 6177) `def test_bridge_vlan(self)`
  - `test_bridge_vlan_issue_20373` (method, line 6290) `def test_bridge_vlan_issue_20373(self)`
  - `test_bridge_mdb` (method, line 6309) `def test_bridge_mdb(self)`
  - `test_bridge_keep_master` (method, line 6329) `def test_bridge_keep_master(self)`
  - `check_bridge_property` (method, line 6359) `def check_bridge_property(self)`
  - `test_bridge_property` (method, line 6405) `def test_bridge_property(self)`
  - `test_bridge_configure_without_carrier` (method, line 6483) `def test_bridge_configure_without_carrier(self)`
  - `test_bridge_ignore_carrier_loss` (method, line 6531) `def test_bridge_ignore_carrier_loss(self)`
  - `test_bridge_ignore_carrier_loss_frequent_loss_and_gain` (method, line 6548) `def test_bridge_ignore_carrier_loss_frequent_loss_and_gain(self)`
  - `setUp` (method, line 6572) `def setUp(self)`
  - `tearDown` (method, line 6575) `def tearDown(self)`
  - `setup_netdevsim` (method, line 6578) `def setup_netdevsim(self, id, num_ports, num_vfs)`
  - `test_sriov` (method, line 6591) `def test_sriov(self)`
  - `test_sriov_udev` (method, line 6608) `def test_sriov_udev(self)`
  - `setUp` (method, line 6695) `def setUp(self)`
  - `tearDown` (method, line 6698) `def tearDown(self)`
  - `test_lldp` (method, line 6701) `def test_lldp(self)`
  - `setUp` (method, line 6812) `def setUp(self)`
  - `tearDown` (method, line 6815) `def tearDown(self)`
  - `test_ipv6_prefix_delegation` (method, line 6818) `def test_ipv6_prefix_delegation(self)`
  - `check_ipv6_token_static` (method, line 6856) `def check_ipv6_token_static(self)`
  - `test_ipv6_token_static` (method, line 6866) `def test_ipv6_token_static(self)`
  - `test_ndisc_redirect` (method, line 6886) `def test_ndisc_redirect(self)`
  - `check_ndisc_mtu` (method, line 6926) `def check_ndisc_mtu(self, mtu)`
  - `test_ndisc_mtu` (method, line 6935) `def test_ndisc_mtu(self)`
  - `test_ipv6_token_prefixstable` (method, line 6964) `def test_ipv6_token_prefixstable(self)`
  - `test_ipv6_token_prefixstable_without_address` (method, line 7002) `def test_ipv6_token_prefixstable_without_address(self)`
  - `test_router_hop_limit` (method, line 7012) `def test_router_hop_limit(self)`
  - `check_router_preference` (method, line 7040) `def check_router_preference(self, suffix, metric_1, preference_1, metric_2, preference_2)`
  - `test_router_preference` (method, line 7061) `def test_router_preference(self)`
  - `_test_ndisc_vs_static_route` (method, line 7137) `def _test_ndisc_vs_static_route(self, manage_foreign_nexthops)`
  - `test_ndisc_vs_static_route` (method, line 7180) `def test_ndisc_vs_static_route(self)`
  - `test_captive_portal` (method, line 7195) `def test_captive_portal(self)`
  - `test_invalid_captive_portal` (method, line 7217) `def test_invalid_captive_portal(self)`
  - `setUp` (method, line 7254) `def setUp(self)`
  - `tearDown` (method, line 7257) `def tearDown(self)`
  - `check_dhcp_server` (method, line 7260) `def check_dhcp_server(self, persist_leases)`
  - `test_dhcp_server` (method, line 7283) `def test_dhcp_server(self)`
  - `test_dhcp_server_persist_leases_no` (method, line 7301) `def test_dhcp_server_persist_leases_no(self)`
  - `test_dhcp_server_persist_leases_runtime` (method, line 7317) `def test_dhcp_server_persist_leases_runtime(self)`
  - `test_dhcp_server_null_server_address` (method, line 7333) `def test_dhcp_server_null_server_address(self)`
  - `test_dhcp_server_with_uplink` (method, line 7378) `def test_dhcp_server_with_uplink(self)`
  - `test_emit_router_timezone` (method, line 7391) `def test_emit_router_timezone(self)`
  - `test_dhcp_server_static_lease_mac_by_network` (method, line 7402) `def test_dhcp_server_static_lease_mac_by_network(self)`
  - `test_dhcp_server_static_lease_mac_by_global` (method, line 7413) `def test_dhcp_server_static_lease_mac_by_global(self)`
  - `test_dhcp_server_static_lease_duid` (method, line 7424) `def test_dhcp_server_static_lease_duid(self)`
  - `test_dhcp_server_static_lease_hostname_simple` (method, line 7434) `def test_dhcp_server_static_lease_hostname_simple(self)`
  - `test_dhcp_server_static_lease_hostname_fqdn` (method, line 7446) `def test_dhcp_server_static_lease_hostname_fqdn(self)`
  - `test_dhcp_server_resolve_hook` (method, line 7458) `def test_dhcp_server_resolve_hook(self)`
  - `setUp` (method, line 7470) `def setUp(self)`
  - `tearDown` (method, line 7473) `def tearDown(self)`
  - `test_relay_agent` (method, line 7476) `def test_relay_agent(self)`
  - `test_relay_agent_on_bridge` (method, line 7491) `def test_relay_agent_on_bridge(self)`
  - `setUp` (method, line 7505) `def setUp(self)`
  - `tearDown` (method, line 7508) `def tearDown(self)`
  - `test_dhcp_client_ipv6_only` (method, line 7511) `def test_dhcp_client_ipv6_only(self)`
  - `test_dhcp_client_ipv6_dbus_status` (method, line 7667) `def test_dhcp_client_ipv6_dbus_status(self)`
  - `test_dhcp_client_ipv6_only_with_custom_client_identifier` (method, line 7724) `def test_dhcp_client_ipv6_only_with_custom_client_identifier(self)`
  - `test_dhcp_client_ipv4_only` (method, line 7748) `def test_dhcp_client_ipv4_only(self)`
  - `_test_dhcp_client_send_release_one` (method, line 7995) `def _test_dhcp_client_send_release_one(self, stop)`
  - `test_dhcp_client_send_release` (method, line 8039) `def test_dhcp_client_send_release(self)`
  - `test_dhcp_client_ipv4_dbus_status` (method, line 8094) `def test_dhcp_client_ipv4_dbus_status(self)`
  - `test_dhcp_client_allow_list` (method, line 8114) `def test_dhcp_client_allow_list(self)`
  - `test_dhcp_client_rapid_commit` (method, line 8137) `def test_dhcp_client_rapid_commit(self)`
  - `check_bootp_client` (method, line 8156) `def check_bootp_client(self, check_log)`
  - `test_bootp_client` (method, line 8175) `def test_bootp_client(self)`
  - `test_dhcp_client_ipv6_only_mode_without_ipv6_connectivity` (method, line 8212) `def test_dhcp_client_ipv6_only_mode_without_ipv6_connectivity(self)`
  - `test_dhcp_client_ipv4_use_routes_gateway` (method, line 8224) `def test_dhcp_client_ipv4_use_routes_gateway(self)`
  - `_test_dhcp_client_ipv4_use_routes_gateway` (method, line 8236) `def _test_dhcp_client_ipv4_use_routes_gateway(self, use_routes, use_gateway, dns_and_ntp_routes, classless)`
  - `test_dhcp_client_settings_anonymize` (method, line 8318) `def test_dhcp_client_settings_anonymize(self)`
  - `test_dhcp_keep_configuration_dynamic` (method, line 8332) `def test_dhcp_keep_configuration_dynamic(self)`
  - `test_dhcp_keep_configuration_dynamic_on_stop` (method, line 8379) `def test_dhcp_keep_configuration_dynamic_on_stop(self)`
  - `test_dhcp_client_reuse_address_as_static` (method, line 8406) `def test_dhcp_client_reuse_address_as_static(self)`
  - `test_dhcp_client_vrf` (method, line 8442) `def test_dhcp_client_vrf(self)`
  - `test_dhcp_client_gateway_onlink_implicit` (method, line 8485) `def test_dhcp_client_gateway_onlink_implicit(self)`
  - `test_dhcp_client_with_ipv4ll` (method, line 8504) `def test_dhcp_client_with_ipv4ll(self)`
  - `test_dhcp_client_use_dns` (method, line 8539) `def test_dhcp_client_use_dns(self)`
  - `test_dhcp_client_default_use_domains` (method, line 8586) `def test_dhcp_client_default_use_domains(self)`
  - `test_dhcp_client_use_dnr` (method, line 8634) `def test_dhcp_client_use_dnr(self)`
  - `test_dhcp_client_use_sip` (method, line 8686) `def test_dhcp_client_use_sip(self)`
  - `test_dhcp_client_use_captive_portal` (method, line 8732) `def test_dhcp_client_use_captive_portal(self)`
  - `test_dhcp_client_reject_captive_portal` (method, line 8772) `def test_dhcp_client_reject_captive_portal(self)`
  - `setUp` (method, line 8810) `def setUp(self)`
  - `tearDown` (method, line 8813) `def tearDown(self)`
  - `check_dhcp6_prefix` (method, line 8816) `def check_dhcp6_prefix(self, link)`
  - `test_dhcp6pd_no_address` (method, line 8837) `def test_dhcp6pd_no_address(self)`
  - `test_dhcp6pd_no_assign` (method, line 8859) `def test_dhcp6pd_no_assign(self)`
  - `test_dhcp6pd` (method, line 8882) `def test_dhcp6pd(self)`
  - `verify_dhcp4_6rd` (method, line 9092) `def verify_dhcp4_6rd(self, tunnel_name, address_prefix, address_prefix_re, border_router)`
  - `test_dhcp4_6rd` (method, line 9271) `def test_dhcp4_6rd(self)`
  - `setUp` (method, line 9353) `def setUp(self)`
  - `tearDown` (method, line 9356) `def tearDown(self)`
  - `test_ipv6_route_prefix` (method, line 9359) `def test_ipv6_route_prefix(self)`
  - `test_ipv6_route_prefix_deny_list` (method, line 9418) `def test_ipv6_route_prefix_deny_list(self)`
  - `setUp` (method, line 9460) `def setUp(self)`
  - `tearDown` (method, line 9463) `def tearDown(self)`
  - `check_mtu` (method, line 9466) `def check_mtu(self, mtu, ipv6_mtu, reset)`
  - `reset_check_mtu` (method, line 9485) `def reset_check_mtu(self, mtu, ipv6_mtu)`
  - `test_mtu_network` (method, line 9497) `def test_mtu_network(self)`
  - `test_mtu_netdev` (method, line 9501) `def test_mtu_netdev(self)`
  - `test_mtu_link` (method, line 9506) `def test_mtu_link(self)`
  - `test_ipv6_mtu` (method, line 9511) `def test_ipv6_mtu(self)`
  - `test_ipv6_mtu_toolarge` (method, line 9516) `def test_ipv6_mtu_toolarge(self)`
  - `test_mtu_network_ipv6_mtu` (method, line 9521) `def test_mtu_network_ipv6_mtu(self)`
  - `test_mtu_netdev_ipv6_mtu` (method, line 9526) `def test_mtu_netdev_ipv6_mtu(self)`
  - `test_mtu_link_ipv6_mtu` (method, line 9531) `def test_mtu_link_ipv6_mtu(self)`
  - `setUp` (method, line 9538) `def setUp(self)`
  - `tearDown` (method, line 9541) `def tearDown(self)`
  - `test_sysctl_monitor` (method, line 9545) `def test_sysctl_monitor(self)`
  - `finalize` (method, line 255) `def finalize(func, supported)`
  - `check` (method, line 1486) `def check()`
  - `radvd_write_config` (method, line 7218) `def radvd_write_config(captive_portal_uri)`
  - `check` (method, line 8540) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8587) `def check(self, common, ipv4, ipv6)`
  - `check` (method, line 8635) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8687) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8733) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8773) `def check(self, ipv4, ipv6)`
  - `get_dhcp_6rd_prefix` (method, line 9272) `def get_dhcp_6rd_prefix(link)`

## test/test-path-util/script.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/chromiumos/gen_autosuspend_rules.py
- Layer: business_logic
- Doc: SPDX-License-Identifier: BSD-3-Clause -*- coding: utf-8 -*-  Copyright 2017 The Chromium OS Authors. All rights reserved
- Language: py
- Symbols:
  - `main` (function, line 389) `def main()`
- Imported by: `tools/make-autosuspend-rules.py`

## xorg/50-systemd-user.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  This file is part of systemd.  systemd is free software; you can redistribut
- Language: sh
