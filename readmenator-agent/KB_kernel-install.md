# Subsystem: kernel-install

## src/kernel-install/kernel-install.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 91)
  - `context_done` (function, line 125) `static void context_done(Context *c)`
  - `context_copy` (function, line 149) `static int context_copy(const Context *source, Context *ret)`
  - `_cleanup_` (function, line 156) `_cleanup_(context_done) Context copy = (Context)`
  - `context_open_root` (function, line 221) `static int context_open_root(Context *c)`
  - `context_get_layout` (function, line 243) `static const char* context_get_layout(const Context *c)`
  - `context_set_layout` (function, line 250) `static int context_set_layout(Context *c, const char *s, const char *source)`
  - `context_set_machine_id` (function, line 278) `static int context_set_machine_id(Context *c, const char *s, const char *source)`
  - `context_set_string` (function, line 298) `static int context_set_string(const char *s, const char *source, const char *name, char **dest)`
  - `context_set_initrd_generator` (function, line 318) `static int context_set_initrd_generator(Context *c, const char *s, const char *source)`
  - `context_set_uki_generator` (function, line 323) `static int context_set_uki_generator(Context *c, const char *s, const char *source)`
  - `context_set_version` (function, line 328) `static int context_set_version(Context *c, const char *s)`
  - `context_set_path` (function, line 337) `static int context_set_path(Context *c, const char *s, const char *source, const char *name, char...`
  - `context_set_boot_root` (function, line 367) `static int context_set_boot_root(Context *c, const char *s, const char *source)`
  - `context_set_conf_root` (function, line 372) `static int context_set_conf_root(Context *c, const char *s, const char *source)`
  - `context_set_kernel` (function, line 377) `static int context_set_kernel(Context *c, const char *s)`
  - `context_set_path_strv` (function, line 382) `static int context_set_path_strv(Context *c, char* const* strv, const char *source, const char *n...`
  - `STRV_FOREACH` (function, line 394) `STRV_FOREACH(s, strv)`
  - `context_set_plugins` (function, line 422) `static int context_set_plugins(Context *c, const char *s, const char *source)`
  - `context_set_initrds` (function, line 438) `static int context_set_initrds(Context *c, char* const* strv)`
  - `context_load_environment` (function, line 443) `static int context_load_environment(Context *c)`
  - `context_load_install_conf` (function, line 453) `static int context_load_install_conf(Context *c)`
  - `context_load_machine_info` (function, line 482) `static int context_load_machine_info(Context *c)`
  - `context_load_machine_id` (function, line 524) `static int context_load_machine_id(Context *c)`
  - `context_ensure_machine_id` (function, line 539) `static int context_ensure_machine_id(Context *c)`
  - `context_acquire_xbootldr` (function, line 562) `static int context_acquire_xbootldr(Context *c)`
  - `context_acquire_esp` (function, line 586) `static int context_acquire_esp(Context *c)`
  - `context_ensure_boot_root` (function, line 610) `static int context_ensure_boot_root(Context *c)`
  - `context_ensure_entry_token` (function, line 644) `static int context_ensure_entry_token(Context *c)`
  - `context_load_plugins` (function, line 668) `static int context_load_plugins(Context *c)`
  - `context_setup` (function, line 688) `static int context_setup(Context *c)`
  - `context_from_cmdline` (function, line 733) `static int context_from_cmdline(Context *c, Action action)`
  - `context_inspect_kernel` (function, line 751) `static int context_inspect_kernel(Context *c)`
  - `context_ensure_layout` (function, line 760) `static int context_ensure_layout(Context *c)`
  - `context_set_up_staging_area` (function, line 836) `static int context_set_up_staging_area(Context *c)`
  - `context_build_entry_dir` (function, line 865) `static int context_build_entry_dir(Context *c)`
  - `context_should_make_entry_dir` (function, line 882) `static bool context_should_make_entry_dir(Context *c)`
  - `context_make_entry_dir` (function, line 894) `static int context_make_entry_dir(Context *c)`
  - `context_remove_entry_dir` (function, line 915) `static int context_remove_entry_dir(Context *c)`
  - `context_build_arguments` (function, line 951) `static int context_build_arguments(Context *c)`
  - `context_build_environment` (function, line 1013) `static int context_build_environment(Context *c)`
  - `context_prepare_execution` (function, line 1041) `static int context_prepare_execution(Context *c)`
  - `context_execute` (function, line 1073) `static int context_execute(Context *c)`
  - `bypass` (function, line 1112) `static bool bypass(void)`
  - `kernel_from_version` (function, line 1116) `static int kernel_from_version(const char *version, char **ret_kernel)`
  - `do_add` (function, line 1136) `static int do_add(
                Context *c,
                const char *version,
             ...`
  - `verb_add` (function, line 1180) `static int verb_add(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_add_all` (function, line 1209) `static int verb_add_all(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1236) `FOREACH_ARRAY(d, de->entries, de->n_entries)`
  - `run_as_installkernel` (function, line 1289) `static int run_as_installkernel(int argc, char *argv[])`
  - `verb_remove` (function, line 1299) `static int verb_remove(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_inspect` (function, line 1335) `static int verb_inspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list` (function, line 1448) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1475) `FOREACH_ARRAY(d, de->entries, de->n_entries)`
  - `help` (function, line 1515) `static int help(void)`
  - `parse_argv` (function, line 1567) `static int parse_argv(int argc, char *argv[])`
  - `kernel_install_main` (function, line 1705) `static int kernel_install_main(int argc, char *argv[])`
  - `run` (function, line 1718) `static int run(int argc, char* argv[])`
  - `CONTEXT_NULL` (macro, line 115)

## src/kernel-install/test-kernel-install.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
