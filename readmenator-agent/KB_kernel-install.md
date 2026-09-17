# Subsystem: kernel-install

## src/kernel-install/kernel-install.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 91)
  - `Action` (enum, line 65)
  - `Layout` (enum, line 73)
  - `rfd` (type_alias, line 90) `typedef struct Context { int rfd;`
  - `context_done` (function, line 126) `static void context_done(Context *c)`
  - `context_copy` (function, line 150) `static int context_copy(const Context *source, Context *ret)`
  - `_cleanup_` (function, line 157) `_cleanup_(context_done) Context copy = (Context)`
  - `context_open_root` (function, line 222) `static int context_open_root(Context *c)`
  - `context_get_layout` (function, line 244) `static const char* context_get_layout(const Context *c)`
  - `context_set_layout` (function, line 251) `static int context_set_layout(Context *c, const char *s, const char *source)`
  - `context_set_machine_id` (function, line 279) `static int context_set_machine_id(Context *c, const char *s, const char *source)`
  - `context_set_string` (function, line 299) `static int context_set_string(const char *s, const char *source, const char *name, char **dest)`
  - `context_set_initrd_generator` (function, line 319) `static int context_set_initrd_generator(Context *c, const char *s, const char *source)`
  - `context_set_uki_generator` (function, line 324) `static int context_set_uki_generator(Context *c, const char *s, const char *source)`
  - `context_set_version` (function, line 329) `static int context_set_version(Context *c, const char *s)`
  - `context_set_path` (function, line 338) `static int context_set_path(Context *c, const char *s, const char *source, const char *name, char...`
  - `context_set_boot_root` (function, line 368) `static int context_set_boot_root(Context *c, const char *s, const char *source)`
  - `context_set_conf_root` (function, line 373) `static int context_set_conf_root(Context *c, const char *s, const char *source)`
  - `context_set_kernel` (function, line 378) `static int context_set_kernel(Context *c, const char *s)`
  - `context_set_path_strv` (function, line 383) `static int context_set_path_strv(Context *c, char* const* strv, const char *source, const char *n...`
  - `STRV_FOREACH` (function, line 395) `STRV_FOREACH(s, strv)`
  - `context_set_plugins` (function, line 423) `static int context_set_plugins(Context *c, const char *s, const char *source)`
  - `context_set_initrds` (function, line 439) `static int context_set_initrds(Context *c, char* const* strv)`
  - `context_load_environment` (function, line 444) `static int context_load_environment(Context *c)`
  - `context_load_install_conf` (function, line 454) `static int context_load_install_conf(Context *c)`
  - `context_load_machine_info` (function, line 483) `static int context_load_machine_info(Context *c)`
  - `context_load_machine_id` (function, line 525) `static int context_load_machine_id(Context *c)`
  - `context_ensure_machine_id` (function, line 540) `static int context_ensure_machine_id(Context *c)`
  - `context_acquire_xbootldr` (function, line 563) `static int context_acquire_xbootldr(Context *c)`
  - `context_acquire_esp` (function, line 587) `static int context_acquire_esp(Context *c)`
  - `context_ensure_boot_root` (function, line 611) `static int context_ensure_boot_root(Context *c)`
  - `context_ensure_entry_token` (function, line 645) `static int context_ensure_entry_token(Context *c)`
  - `context_load_plugins` (function, line 669) `static int context_load_plugins(Context *c)`
  - `context_setup` (function, line 689) `static int context_setup(Context *c)`
  - `context_from_cmdline` (function, line 734) `static int context_from_cmdline(Context *c, Action action)`
  - `context_inspect_kernel` (function, line 752) `static int context_inspect_kernel(Context *c)`
  - `context_ensure_layout` (function, line 761) `static int context_ensure_layout(Context *c)`
  - `context_set_up_staging_area` (function, line 837) `static int context_set_up_staging_area(Context *c)`
  - `context_build_entry_dir` (function, line 866) `static int context_build_entry_dir(Context *c)`
  - `context_should_make_entry_dir` (function, line 883) `static bool context_should_make_entry_dir(Context *c)`
  - `context_make_entry_dir` (function, line 895) `static int context_make_entry_dir(Context *c)`
  - `context_remove_entry_dir` (function, line 916) `static int context_remove_entry_dir(Context *c)`
  - `context_build_arguments` (function, line 952) `static int context_build_arguments(Context *c)`
  - `context_build_environment` (function, line 1014) `static int context_build_environment(Context *c)`
  - `context_prepare_execution` (function, line 1042) `static int context_prepare_execution(Context *c)`
  - `context_execute` (function, line 1074) `static int context_execute(Context *c)`
  - `bypass` (function, line 1113) `static bool bypass(void)`
  - `kernel_from_version` (function, line 1117) `static int kernel_from_version(const char *version, char **ret_kernel)`
  - `do_add` (function, line 1137) `static int do_add(
                Context *c,
                const char *version,
             ...`
  - `verb_add` (function, line 1181) `static int verb_add(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_add_all` (function, line 1210) `static int verb_add_all(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1237) `FOREACH_ARRAY(d, de->entries, de->n_entries)`
  - `run_as_installkernel` (function, line 1290) `static int run_as_installkernel(int argc, char *argv[])`
  - `verb_remove` (function, line 1300) `static int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_inspect` (function, line 1336) `static int verb_inspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list` (function, line 1449) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1476) `FOREACH_ARRAY(d, de->entries, de->n_entries)`
  - `help` (function, line 1516) `static int help(void)`
  - `parse_argv` (function, line 1568) `static int parse_argv(int argc, char *argv[])`
  - `kernel_install_main` (function, line 1706) `static int kernel_install_main(int argc, char *argv[])`
  - `run` (function, line 1719) `static int run(int argc, char* argv[])`
  - `CONTEXT_NULL` (macro, line 116) `#define CONTEXT_NULL`
- Depends on: `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/path-util.h`, `src/basic/recurse-dir.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/boot-entry.h`, `src/shared/bootspec.h`, `src/shared/dissect-image.h`, `src/shared/exec-util.h`, `src/shared/find-esp.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/kernel-config.h`, `src/shared/kernel-image.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/verbs.h`

## src/kernel-install/test-kernel-install.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
