# Subsystem: systemctl

## src/systemctl/fuzz-systemctl-parse-argv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 18) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/nulstr-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/fuzz/fuzz.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/shared/selinux-util.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-add-dependency.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_add_dependency` (function, line 20) `int verb_add_dependency(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/systemctl/systemctl-add-dependency.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-add-dependency.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_add_dependency` (function, line 6) `int verb_add_dependency(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-cancel-job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cancel` (function, line 15) `int verb_cancel(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 30) `STRV_FOREACH(name, strv_skip(argv, 1))`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-cancel-job.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-cancel-job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cancel` (function, line 6) `int verb_cancel(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-clean-or-freeze.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_clean_or_freeze` (function, line 16) `int verb_clean_or_freeze(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 54) `STRV_FOREACH(name, names)`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-units.h`, `src/systemctl/systemctl-clean-or-freeze.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-clean-or-freeze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_clean_or_freeze` (function, line 6) `int verb_clean_or_freeze(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-compat-halt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `halt_help` (function, line 19) `static int halt_help(void)`
  - `halt_parse_argv` (function, line 58) `int halt_parse_argv(int argc, char *argv[])`
  - `halt_main` (function, line 146) `int halt_main(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/musl/getopt.h`, `src/shared/pretty-print.h`, `src/shared/reboot-util.h`, `src/shared/utmp-wtmp.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-daemon.h`

## src/systemctl/systemctl-compat-halt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `halt_parse_argv` (function, line 4) `int halt_parse_argv(int argc, char *argv[]);`
  - `halt_main` (function, line 6) `int halt_main(void);`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-compat-shutdown.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `shutdown_help` (function, line 16) `static int shutdown_help(void)`
  - `parse_shutdown_time_spec` (function, line 52) `static int parse_shutdown_time_spec(const char *t, usec_t *ret)`
  - `shutdown_parse_argv` (function, line 126) `int shutdown_parse_argv(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/shared/pretty-print.h`, `src/shared/reboot-util.h`, `src/systemctl/systemctl-compat-shutdown.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-compat-shutdown.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `shutdown_parse_argv` (function, line 4) `int shutdown_parse_argv(int argc, char *argv[]);`
- Imported by: `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-daemon-reload.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `daemon_reload` (function, line 14) `int daemon_reload(enum action action, bool graceful)`
  - `verb_daemon_reload` (function, line 65) `int verb_daemon_reload(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/constants.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-daemon-reload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `daemon_reload` (function, line 6) `int daemon_reload(enum action action, bool graceful);`
  - `verb_daemon_reload` (function, line 8) `int verb_daemon_reload(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-set-default.c`

## src/systemctl/systemctl-edit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cat` (function, line 23) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 63) `STRV_FOREACH(name, names)`
  - `get_file_to_edit` (function, line 119) `static int get_file_to_edit(
                const LookupPaths *lp,
                const char *n...`
  - `unit_file_create_new` (function, line 153) `static int unit_file_create_new(
                EditFileContext *context,
                const ...`
  - `unit_file_create_copy` (function, line 178) `static int unit_file_create_copy(
                EditFileContext *context,
                const...`
  - `find_paths_to_edit` (function, line 210) `static int find_paths_to_edit(
                sd_bus *bus,
                EditFileContext *cont...`
  - `STRV_FOREACH` (function, line 246) `STRV_FOREACH(name, names)`
  - `verb_edit` (function, line 327) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bus-util.h`, `src/shared/edit-util.h`, `src/shared/label-util.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-edit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-edit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cat` (function, line 6) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_edit` (function, line 7) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-enable.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_link_paths` (function, line 26) `static int normalize_link_paths(char **paths)`
  - `STRV_FOREACH` (function, line 29) `STRV_FOREACH(u, paths)`
  - `normalize_names` (function, line 58) `static int normalize_names(char **names)`
  - `STRV_FOREACH` (function, line 62) `STRV_FOREACH(u, names)`
  - `verb_enable` (function, line 83) `int verb_enable(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 123) `STRV_FOREACH(name, names)`
  - `STRV_FOREACH` (function, line 289) `STRV_FOREACH(name, names)`
  - `STRV_FOREACH` (function, line 364) `STRV_FOREACH(name, names)`
  - `altered` (function, line 384) `* since the semantics would be altered (we're operating on * DefaultInstance= when enabling), and starting template unit * is not supported anyway. */ log_warning("Template unit is not supported by %s`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/fundamental/strv-fundamental.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-enable.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-enable.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_enable` (function, line 6) `int verb_enable(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-active.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_unit_generic` (function, line 17) `static int check_unit_generic(int code, const UnitActiveState good_states[], size_t nb_states, ch...`
  - `STRV_FOREACH` (function, line 32) `STRV_FOREACH(name, names)`
  - `FOREACH_ARRAY` (function, line 46) `FOREACH_ARRAY(good_state, good_states, nb_states)
                        if (active_state == *go...`
  - `verb_is_active` (function, line 60) `int verb_is_active(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_is_failed` (function, line 72) `int verb_is_failed(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/systemctl/systemctl-is-active.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-is-active.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_active` (function, line 6) `int verb_is_active(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_is_failed` (function, line 7) `int verb_is_failed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-enabled.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_installation_targets_client_side` (function, line 17) `static int show_installation_targets_client_side(const char *name)`
  - `show_installation_targets` (function, line 41) `static int show_installation_targets(sd_bus *bus, const char *name)`
  - `verb_is_enabled` (function, line 68) `int verb_is_enabled(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 117) `STRV_FOREACH(name, names)`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/systemctl/systemctl-is-enabled.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-is-enabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_enabled` (function, line 6) `int verb_is_enabled(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-system-running.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_startup_finished` (function, line 18) `static int match_startup_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `verb_is_system_running` (function, line 28) `int verb_is_system_running(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-is-system-running.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/systemctl/systemctl-is-system-running.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_system_running` (function, line 6) `int verb_is_system_running(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kill` (function, line 16) `int verb_kill(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 48) `STRV_FOREACH(name, names)`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-wait-for-units.h`, `src/systemctl/systemctl-kill.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-kill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_kill` (function, line 6) `int verb_kill(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-dependencies.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_dependencies_print` (function, line 22) `static int list_dependencies_print(const char *name, UnitActiveState state, int level, unsigned b...`
  - `list_dependencies_compare` (function, line 84) `static int list_dependencies_compare(char * const *a, char * const *b)`
  - `list_dependencies_one` (function, line 93) `static int list_dependencies_one(
                sd_bus *bus,
                const char *name,
...`
  - `STRV_FOREACH` (function, line 118) `STRV_FOREACH(c, deps)`
  - `verb_list_dependencies` (function, line 170) `int verb_list_dependencies(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 196) `STRV_FOREACH(u, units)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdio.h`, `src/shared/bus-unit-util.h`, `src/shared/pager.h`, `src/systemctl/systemctl-list-dependencies.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-list-dependencies.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_dependencies` (function, line 6) `int verb_list_dependencies(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-jobs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `job_info` (struct, line 62)
  - `output_waiting_jobs` (function, line 20) `static int output_waiting_jobs(sd_bus *bus, Table *table, uint32_t id, const char *method, const ...`
  - `output_jobs_list` (function, line 67) `static int output_jobs_list(sd_bus *bus, const struct job_info* jobs, unsigned n, bool skipped)`
  - `output_show_job` (function, line 132) `static bool output_show_job(struct job_info *job, char **patterns)`
  - `verb_list_jobs` (function, line 136) `int verb_list_jobs(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemctl/systemctl-list-jobs.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-list-jobs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_jobs` (function, line 6) `int verb_list_jobs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-machines.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `machine_info_clear` (function, line 37) `void machine_info_clear(struct machine_info *info)`
  - `free_machines_list` (function, line 48) `static void free_machines_list(struct machine_info *machine_infos, int n)`
  - `compare_machine_info` (function, line 58) `static int compare_machine_info(const struct machine_info *a, const struct machine_info *b)`
  - `get_machine_properties` (function, line 68) `static int get_machine_properties(sd_bus *bus, struct machine_info *mi)`
  - `output_show_machine` (function, line 97) `static bool output_show_machine(const char *name, char **patterns)`
  - `get_machine_list` (function, line 101) `static int get_machine_list(
                sd_bus *bus,
                struct machine_info **_...`
  - `STRV_FOREACH` (function, line 130) `STRV_FOREACH(i, m)`
  - `output_machines_list` (function, line 160) `static int output_machines_list(struct machine_info *machine_infos, unsigned n)`
  - `verb_list_machines` (function, line 234) `int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/bus-map-properties.h`, `src/shared/format-table.h`, `src/shared/hostname-setup.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-list-machines.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `machine_info` (struct, line 9)
  - `verb_list_machines` (function, line 7) `int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `machine_info_clear` (function, line 22) `void machine_info_clear(struct machine_info *info);`
  - `machine_info_property_map` (variable, line 24) `extern const struct bus_properties_map machine_info_property_map[];`
- Depends on: `src/shared/bus-map-properties.h`, `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-list-unit-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compare_unit_file_list` (function, line 23) `static int compare_unit_file_list(const UnitFileList *a, const UnitFileList *b)`
  - `output_show_unit_file` (function, line 50) `static int output_show_unit_file(const UnitFileList *u, char **states, char **patterns)`
  - `preset_action_to_color` (function, line 82) `static const char* preset_action_to_color(PresetAction action, bool underline)`
  - `output_unit_file_list` (function, line 97) `static int output_unit_file_list(const UnitFileList *units, unsigned c)`
  - `FOREACH_ARRAY` (function, line 112) `FOREACH_ARRAY(u, units, c)`
  - `verb_list_unit_files` (function, line 176) `int verb_list_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 197) `HASHMAP_FOREACH(u, h)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/systemctl/systemctl-list-unit-files.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-list-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_unit_files` (function, line 6) `int verb_list_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-units.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketInfo` (struct, line 319)
  - `TimerInfo` (struct, line 616)
  - `AutomountInfo` (struct, line 818)
  - `PathInfo` (struct, line 1015)
  - `machine` (type_alias, line 615) `typedef struct TimerInfo { const char* machine;`
  - `get_unit_list_recursive` (function, line 26) `static int get_unit_list_recursive(
                sd_bus *bus,
                char **patterns,...`
  - `STRV_FOREACH` (function, line 56) `STRV_FOREACH(i, machines)`
  - `output_legend` (function, line 84) `static void output_legend(const char *type, size_t n_items)`
  - `table_add_triggered` (function, line 97) `static int table_add_triggered(Table *table, char **triggered)`
  - `format_unit_id` (function, line 111) `static char *format_unit_id(const char *unit, const char *machine)`
  - `output_units_list` (function, line 117) `static int output_units_list(const UnitInfo *unit_infos, size_t c)`
  - `FOREACH_ARRAY` (function, line 138) `FOREACH_ARRAY(u, unit_infos, c)`
  - `verb_list_units` (function, line 261) `int verb_list_units(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `get_triggered_units` (function, line 293) `static int get_triggered_units(
                sd_bus *bus,
                const char* path,
  ...`
  - `socket_info_array_free` (function, line 331) `static void socket_info_array_free(SocketInfo *sockets, size_t n_sockets)`
  - `FOREACH_ARRAY` (function, line 334) `FOREACH_ARRAY(s, sockets, n_sockets)`
  - `socket_info_compare` (function, line 343) `static int socket_info_compare(const SocketInfo *a, const SocketInfo *b)`
  - `socket_info_add` (function, line 364) `static int socket_info_add(
                sd_bus *bus,
                const UnitInfo *u,
     ...`
  - `output_sockets_list` (function, line 441) `static int output_sockets_list(const SocketInfo *sockets, size_t n_sockets)`
  - `FOREACH_ARRAY` (function, line 464) `FOREACH_ARRAY(s, sockets, n_sockets)`
  - `verb_list_sockets` (function, line 493) `int verb_list_sockets(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 521) `FOREACH_ARRAY(u, unit_infos, n)`
  - `get_next_elapse` (function, line 534) `static int get_next_elapse(
                sd_bus *bus,
                const char *path,
      ...`
  - `get_last_trigger` (function, line 575) `static int get_last_trigger(
                sd_bus *bus,
                const char *path,
     ...`
  - `timer_info_array_free` (function, line 624) `static void timer_info_array_free(TimerInfo *timers, size_t n_timers)`
  - `timer_info_compare` (function, line 633) `static int timer_info_compare(const TimerInfo *a, const TimerInfo *b)`
  - `output_timers_list` (function, line 650) `static int output_timers_list(const TimerInfo *timers, size_t n_timers)`
  - `FOREACH_ARRAY` (function, line 669) `FOREACH_ARRAY(t, timers, n_timers)`
  - `calc_next_elapse` (function, line 700) `usec_t calc_next_elapse(const dual_timestamp *nw, const dual_timestamp *next)`
  - `add_timer_info` (function, line 725) `static int add_timer_info(
                sd_bus *bus,
                const UnitInfo *u,
      ...`
  - `verb_list_timers` (function, line 774) `int verb_list_timers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 805) `FOREACH_ARRAY(u, unit_infos, n)`
  - `automount_info_array_free` (function, line 827) `static void automount_info_array_free(AutomountInfo *automounts, size_t n_automounts)`
  - `FOREACH_ARRAY` (function, line 830) `FOREACH_ARRAY(i, automounts, n_automounts)`
  - `automount_info_compare` (function, line 838) `static int automount_info_compare(const AutomountInfo *a, const AutomountInfo *b)`
  - `automount_info_add` (function, line 851) `static int automount_info_add(
                sd_bus* bus,
                const UnitInfo *info,...`
  - `output_automounts_list` (function, line 921) `static int output_automounts_list(const AutomountInfo *infos, size_t n_infos)`
  - `FOREACH_ARRAY` (function, line 937) `FOREACH_ARRAY(info, infos, n_infos)`
  - `verb_list_automounts` (function, line 973) `int verb_list_automounts(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1001) `FOREACH_ARRAY(u, unit_infos, n)`
  - `path_info_compare` (function, line 1027) `static int path_info_compare(const PathInfo *a, const PathInfo *b)`
  - `path_info_array_free` (function, line 1048) `static void path_info_array_free(PathInfo *paths, size_t n_paths)`
  - `FOREACH_ARRAY` (function, line 1051) `FOREACH_ARRAY(p, paths, n_paths)`
  - `path_info_add` (function, line 1060) `static int path_info_add(
                sd_bus *bus,
                const struct UnitInfo *u,
...`
  - `output_paths_list` (function, line 1136) `static int output_paths_list(const PathInfo *paths, size_t n_paths)`
  - `FOREACH_ARRAY` (function, line 1152) `FOREACH_ARRAY(p, paths, n_paths)`
  - `verb_list_paths` (function, line 1181) `int verb_list_paths(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1209) `FOREACH_ARRAY(u, unit_infos, n)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-list-units.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_units` (function, line 6) `int verb_list_units(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_sockets` (function, line 7) `int verb_list_sockets(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_timers` (function, line 8) `int verb_list_timers(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_automounts` (function, line 9) `int verb_list_automounts(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_paths` (function, line 10) `int verb_list_paths(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `calc_next_elapse` (function, line 12) `usec_t calc_next_elapse(const dual_timestamp *nw, const dual_timestamp *next);`
- Depends on: `src/basic/time-util.h`
- Imported by: `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-log-setting.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `give_log_control1_hint` (function, line 17) `static void give_log_control1_hint(const char *name)`
  - `verb_log_setting` (function, line 29) `int verb_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `service_name_to_dbus` (function, line 42) `static int service_name_to_dbus(sd_bus *bus, const char *name, char **ret_dbus_name)`
  - `verb_service_log_setting` (function, line 74) `int verb_service_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/pretty-print.h`, `src/shared/verb-log-control.h`, `src/systemctl/systemctl-log-setting.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-log-setting.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_log_setting` (function, line 6) `int verb_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_service_log_setting` (function, line 7) `int verb_service_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-logind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `logind_set_wall_message` (function, line 29) `static int logind_set_wall_message(sd_bus *bus)`
  - `logind_reboot` (function, line 53) `int logind_reboot(enum action a)`
  - `logind_check_inhibitors` (function, line 145) `int logind_check_inhibitors(enum action a)`
  - `STRV_FOREACH` (function, line 232) `STRV_FOREACH(s, sessions)`
  - `prepare_firmware_setup` (function, line 266) `int prepare_firmware_setup(void)`
  - `prepare_boot_loader_menu` (function, line 291) `int prepare_boot_loader_menu(void)`
  - `prepare_boot_loader_entry` (function, line 316) `int prepare_boot_loader_entry(void)`
  - `logind_schedule_shutdown` (function, line 341) `int logind_schedule_shutdown(enum action a)`
  - `logind_cancel_shutdown` (function, line 378) `int logind_cancel_shutdown(void)`
  - `logind_show_shutdown` (function, line 401) `int logind_show_shutdown(void)`
  - `help_boot_loader_entry` (function, line 451) `int help_boot_loader_entry(void)`
- Depends on: `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/login-util.h`, `src/basic/mountpoint-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `logind_reboot` (function, line 6) `int logind_reboot(enum action a);`
  - `logind_check_inhibitors` (function, line 7) `int logind_check_inhibitors(enum action a);`
  - `prepare_firmware_setup` (function, line 9) `int prepare_firmware_setup(void);`
  - `prepare_boot_loader_menu` (function, line 10) `int prepare_boot_loader_menu(void);`
  - `prepare_boot_loader_entry` (function, line 11) `int prepare_boot_loader_entry(void);`
  - `logind_schedule_shutdown` (function, line 13) `int logind_schedule_shutdown(enum action a);`
  - `logind_cancel_shutdown` (function, line 14) `int logind_cancel_shutdown(void);`
  - `logind_show_shutdown` (function, line 15) `int logind_show_shutdown(void);`
  - `help_boot_loader_entry` (function, line 17) `int help_boot_loader_entry(void);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `systemctl_main` (function, line 50) `static int systemctl_main(int argc, char *argv[])`
  - `run` (function, line 147) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/dissect-image.h`, `src/shared/logs-show.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-add-dependency.h`, `src/systemctl/systemctl-cancel-job.h`, `src/systemctl/systemctl-clean-or-freeze.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-edit.h`, `src/systemctl/systemctl-enable.h`, `src/systemctl/systemctl-is-active.h`, `src/systemctl/systemctl-is-enabled.h`, `src/systemctl/systemctl-is-system-running.h`, `src/systemctl/systemctl-kill.h`, `src/systemctl/systemctl-list-dependencies.h`, `src/systemctl/systemctl-list-jobs.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-list-unit-files.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-log-setting.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-mount.h`, `src/systemctl/systemctl-preset-all.h`, `src/systemctl/systemctl-reset-failed.h`, `src/systemctl/systemctl-service-watchdogs.h`, `src/systemctl/systemctl-set-default.h`, `src/systemctl/systemctl-set-environment.h`, `src/systemctl/systemctl-set-property.h`, `src/systemctl/systemctl-show.h`, `src/systemctl/systemctl-start-special.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-switch-root.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl-whoami.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_bind` (function, line 17) `int verb_bind(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_mount_image` (function, line 51) `int verb_mount_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/gpt.h`, `src/systemctl/systemctl-mount.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_bind` (function, line 6) `int verb_bind(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_mount_image` (function, line 7) `int verb_mount_image(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`

## src/systemctl/systemctl-preset-all.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_preset_all` (function, line 16) `int verb_preset_all(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/install.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-preset-all.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-preset-all.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_preset_all` (function, line 6) `int verb_preset_all(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-preset-all.c`

## src/systemctl/systemctl-reset-failed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reset_failed` (function, line 13) `int verb_reset_failed(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 31) `STRV_FOREACH(name, names)`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-reset-failed.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-reset-failed.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_reset_failed` (function, line 6) `int verb_reset_failed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-reset-failed.c`

## src/systemctl/systemctl-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 13) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-service-watchdogs.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_service_watchdogs` (function, line 6) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-service-watchdogs.c`

## src/systemctl/systemctl-set-default.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 21) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `emit_cmdline_warning` (function, line 42) `static void emit_cmdline_warning(void)`
  - `determine_default` (function, line 58) `static int determine_default(char **ret_name)`
  - `verb_get_default` (function, line 91) `int verb_get_default(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_default` (function, line 106) `int verb_set_default(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/unit-file.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-set-default.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-default.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_get_default` (function, line 6) `int verb_get_default(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_set_default` (function, line 7) `int verb_set_default(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-set-default.c`

## src/systemctl/systemctl-set-environment.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_transform_message` (function, line 22) `static int json_transform_message(sd_bus_message *m, sd_json_variant **ret)`
  - `print_variable` (function, line 56) `static int print_variable(const char *s)`
  - `verb_show_environment` (function, line 73) `int verb_show_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `invalid_callback` (function, line 119) `static void invalid_callback(const char *p, void *userdata)`
  - `verb_set_environment` (function, line 125) `int verb_set_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_environment` (function, line 160) `int verb_import_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 197) `STRV_FOREACH(a, strv_skip(argv, 1))`
  - `STRV_FOREACH` (function, line 204) `STRV_FOREACH(b, environ)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/systemctl/systemctl-set-environment.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-environment.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_show_environment` (function, line 6) `int verb_show_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_set_environment` (function, line 7) `int verb_set_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_import_environment` (function, line 8) `int verb_import_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-set-environment.c`

## src/systemctl/systemctl-set-property.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `set_property_one` (function, line 17) `static int set_property_one(sd_bus *bus, const char *name, char **properties)`
  - `verb_set_property` (function, line 54) `int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/errno-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-set-property.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-property.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_set_property` (function, line 6) `int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-set-property.c`

## src/systemctl/systemctl-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ExecStatusInfo` (struct, line 62)
  - `UnitCondition` (struct, line 154)
  - `QuotaInfo` (struct, line 164)
  - `UnitStatusInfo` (struct, line 181)
  - `SystemctlShowMode` (enum, line 2147)
  - `quota_enforce` (type_alias, line 163) `typedef struct QuotaInfo { bool quota_enforce;`
  - `get_output_flags` (function, line 54) `static OutputFlags get_output_flags(void)`
  - `exec_status_info_free` (function, line 81) `static void exec_status_info_free(ExecStatusInfo *i)`
  - `exec_status_info_deserialize` (function, line 90) `static int exec_status_info_deserialize(sd_bus_message *m, ExecStatusInfo *i, bool is_ex_prop)`
  - `unit_condition_free` (function, line 171) `static UnitCondition* unit_condition_free(UnitCondition *c)`
  - `unit_status_info_done` (function, line 311) `static void unit_status_info_done(UnitStatusInfo *info)`
  - `format_active_state` (function, line 322) `static void format_active_state(const char *active_state, const char **active_on, const char **ac...`
  - `format_enable_state` (function, line 333) `static void format_enable_state(const char *enable_state, const char **enable_on, const char **en...`
  - `print_exec_directory_quota` (function, line 347) `static void print_exec_directory_quota(UnitStatusInfo *i, ExecDirectoryType dt)`
  - `print_status_info` (function, line 363) `static void print_status_info(
                sd_bus *bus,
                UnitStatusInfo *i,
  ...`
  - `STRV_FOREACH` (function, line 434) `STRV_FOREACH(dropin, i->dropin_paths)`
  - `STRV_FOREACH` (function, line 525) `STRV_FOREACH(t, i->triggered_by)`
  - `STRV_FOREACH` (function, line 552) `STRV_FOREACH(t, i->triggers)`
  - `STRV_FOREACH` (function, line 607) `STRV_FOREACH(t, i->documentation)`
  - `LIST_FOREACH` (function, line 629) `LIST_FOREACH(exec_status_info_list, p, i->exec_status_info_list)`
  - `show_unit_help` (function, line 951) `static void show_unit_help(UnitStatusInfo *i)`
  - `STRV_FOREACH` (function, line 961) `STRV_FOREACH(doc, i->documentation)`
  - `map_main_pid` (function, line 986) `static int map_main_pid(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, ...`
  - `map_load_error` (function, line 1001) `static int map_load_error(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error...`
  - `map_listen` (function, line 1015) `static int map_listen(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, vo...`
  - `map_conditions` (function, line 1040) `static int map_conditions(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error...`
  - `map_asserts` (function, line 1081) `static int map_asserts(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, v...`
  - `map_exec` (function, line 1110) `static int map_exec(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, void...`
  - `map_quota` (function, line 1150) `static int map_quota(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, voi...`
  - `print_property` (function, line 1169) `static int print_property(const char *name, const char *expected_value, sd_bus_message *m, BusPri...`
  - `STRV_FOREACH` (function, line 1298) `STRV_FOREACH(i, l)`
  - `cgroup_io_limit_type_from_string` (function, line 1607) `cgroup_io_limit_type_from_string(name) >= 0)`
  - `streq` (function, line 1627) `streq(name, "IODeviceLatencyTargetUSec"))`
  - `STR_IN_SET` (function, line 1838) `STR_IN_SET(name,
                                      "CPUAffinity", "NUMAMask", "AllowedCPUs", ...`
  - `show_one` (function, line 2163) `static int show_one(
                sd_bus *bus,
                const char *path,
             ...`
  - `show_all` (function, line 2379) `static int show_all(
                sd_bus *bus,
                SystemctlShowMode show_mode,
  ...`
  - `show_system_status` (function, line 2417) `static int show_system_status(sd_bus *bus)`
  - `verb_show` (function, line 2485) `int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 2534) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `STRV_FOREACH` (function, line 2575) `STRV_FOREACH(name, names)`
- Depends on: `src/basic/af-list.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/utf8.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/cgroup-show.h`, `src/shared/cpu-set-util.h`, `src/shared/exec-util.h`, `src/shared/exit-status.h`, `src/shared/hostname-setup.h`, `src/shared/install.h`, `src/shared/ip-protocol-list.h`, `src/shared/logs-show.h`, `src/shared/numa-util.h`, `src/shared/open-file.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-show.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## src/systemctl/systemctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_show` (function, line 6) `int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-start-special.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kexec_kernel` (function, line 25) `static int load_kexec_kernel(void)`
  - `set_exit_code` (function, line 114) `static int set_exit_code(uint8_t code)`
  - `verb_start_special` (function, line 130) `int verb_start_special(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_start_system_special` (function, line 268) `int verb_start_system_special(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `sd_notify` (function, line 168) `* our supervisor via sd_notify() too. */ r = update_reboot_parameter_and_warn(arg_reboot_argument, /* keep= */ false);`
- Depends on: `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bootspec.h`, `src/shared/bus-locator.h`, `src/shared/reboot-util.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-special.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-start-special.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_start_special` (function, line 6) `int verb_start_special(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_start_system_special` (function, line 7) `int verb_start_system_special(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`

## src/systemctl/systemctl-start-unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_to_method` (function, line 42) `static const char* verb_to_method(const char *verb)`
  - `verb_to_job_type` (function, line 52) `static const char* verb_to_job_type(const char *verb)`
  - `start_unit_one` (function, line 62) `static int start_unit_one(
                sd_bus *bus,
                const char *method,    /*...`
  - `enqueue_marked_jobs` (function, line 195) `static int enqueue_marked_jobs(
                sd_bus *bus,
                BusWaitForJobs *w)`
  - `verb_to_action` (function, line 246) `enum action verb_to_action(const char *verb)`
  - `make_extra_args` (function, line 256) `static const char** make_extra_args(const char *extra_args[static 4])`
  - `verb_start` (function, line 292) `int verb_start(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 407) `STRV_FOREACH(name, names)`
  - `unit` (function, line 433) `* another active unit (socket, path, timer) */ if (!arg_quiet && !arg_no_warn) STRV_FOREACH(unit, stopped_units) warn_triggering_units(bus, *unit, "Stopping", /* ignore_masked= */ true);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/pidref.h`, `src/basic/runtime-scope.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/bus-wait-for-units.h`, `src/shared/fork-notify.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-start-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_metadata` (struct, line 8)
  - `verb_start` (function, line 6) `int verb_start(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_to_action` (function, line 16) `enum action verb_to_action(const char *verb);`
  - `action_table` (variable, line 14) `extern const struct action_metadata action_table[_ACTION_MAX];`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`

## src/systemctl/systemctl-switch-root.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `same_file_in_root` (function, line 22) `static int same_file_in_root(
                const char *root,
                const char *a,
  ...`
  - `verb_switch_root` (function, line 41) `int verb_switch_root(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-switch-root.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-switch-root.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_switch_root` (function, line 6) `int verb_switch_root(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-switch-root.c`

## src/systemctl/systemctl-trivial-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_trivial_method` (function, line 15) `int verb_trivial_method(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-trivial-method.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_trivial_method` (function, line 6) `int verb_trivial_method(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-trivial-method.c`

## src/systemctl/systemctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UnitStateInfo` (struct, line 713)
  - `acquire_bus_full` (function, line 43) `int acquire_bus_full(BusFocus focus, bool graceful, sd_bus **ret)`
  - `release_busses` (function, line 75) `void release_busses(void)`
  - `ask_password_agent_open_maybe` (function, line 80) `void ask_password_agent_open_maybe(void)`
  - `polkit_agent_open_maybe` (function, line 92) `void polkit_agent_open_maybe(void)`
  - `translate_bus_error_to_exit_status` (function, line 101) `int translate_bus_error_to_exit_status(int r, const sd_bus_error *error)`
  - `get_state_one_unit` (function, line 129) `int get_state_one_unit(sd_bus *bus, const char *unit, UnitActiveState *ret_active_state)`
  - `get_sub_state_one_unit` (function, line 162) `int get_sub_state_one_unit(sd_bus *bus, const char *unit, char **ret_sub_state)`
  - `get_unit_list` (function, line 190) `int get_unit_list(
                sd_bus *bus,
                const char *machine,
            ...`
  - `expand_unit_names` (function, line 274) `int expand_unit_names(
                sd_bus *bus,
                char * const *names,
        ...`
  - `STRV_FOREACH` (function, line 287) `STRV_FOREACH(name, names)`
  - `get_active_triggering_units` (function, line 325) `int get_active_triggering_units(sd_bus *bus, const char *unit, bool ignore_masked, char ***ret)`
  - `STRV_FOREACH` (function, line 366) `STRV_FOREACH(i, triggered_by)`
  - `warn_triggering_units` (function, line 389) `void warn_triggering_units(sd_bus *bus, const char *unit, const char *operation, bool ignore_masked)`
  - `need_daemon_reload` (function, line 417) `int need_daemon_reload(sd_bus *bus, const char *unit)`
  - `warn_unit_file_changed` (function, line 450) `void warn_unit_file_changed(const char *unit)`
  - `unit_file_find_path` (function, line 461) `int unit_file_find_path(LookupPaths *lp, const char *unit_name, char **ret_unit_path)`
  - `STRV_FOREACH` (function, line 465) `STRV_FOREACH(p, lp->search_path)`
  - `unit_find_paths` (function, line 493) `int unit_find_paths(
                sd_bus *bus,
                const char *unit_name,
        ...`
  - `unit_find_template_path` (function, line 637) `static int unit_find_template_path(
                const char *unit_name,
                Lookup...`
  - `unit_is_masked` (function, line 681) `int unit_is_masked(sd_bus *bus, const char *unit)`
  - `unit_exists` (function, line 712) `int unit_exists(LookupPaths *lp, const char *unit)`
  - `append_unit_dependencies` (function, line 749) `int append_unit_dependencies(sd_bus *bus, char **names, char ***ret)`
  - `STRV_FOREACH` (function, line 755) `STRV_FOREACH(name, names)`
  - `maybe_extend_with_unit_dependencies` (function, line 772) `int maybe_extend_with_unit_dependencies(sd_bus *bus, char ***list)`
  - `unit_get_dependencies` (function, line 789) `int unit_get_dependencies(sd_bus *bus, const char *name, char ***ret)`
  - `unit_type_suffix` (function, line 851) `const char* unit_type_suffix(const char *unit)`
  - `output_show_unit` (function, line 861) `bool output_show_unit(const UnitInfo *u, char **patterns)`
  - `install_client_side` (function, line 891) `InstallClientSide install_client_side(void)`
  - `output_table` (function, line 914) `int output_table(Table *table)`
  - `show_preset_for_state` (function, line 929) `bool show_preset_for_state(UnitFileState state)`
  - `unit_file_flags_from_args` (function, line 938) `UnitFileFlags unit_file_flags_from_args(void)`
  - `mangle_names` (function, line 943) `int mangle_names(const char *operation, char * const *original_names, char ***ret)`
  - `STRV_FOREACH` (function, line 950) `STRV_FOREACH(name, original_names)`
  - `halt_now` (function, line 972) `int halt_now(enum action a)`
  - `get_unit_by_pid` (function, line 1011) `int get_unit_by_pid(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path)`
  - `get_unit_by_pidfd` (function, line 1059) `static int get_unit_by_pidfd(sd_bus *bus, const PidRef *pid, char **ret_unit, char **ret_path)`
  - `lookup_unit_by_pidref` (function, line 1110) `int lookup_unit_by_pidref(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path)`
  - `reason` (function, line 517) `* some reason (the latter only applies if we are going through the service manager). As special * exception it won't log for these two error cases. */ assert(unit_name);`
- Depends on: `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/format-util.h`, `src/basic/glob-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/ask-password-agent.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/dropin.h`, `src/shared/exit-status.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/shared/output-mode.h`, `src/shared/polkit-agent.h`, `src/shared/reboot-util.h`, `src/shared/unit-file.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`

## src/systemctl/systemctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusFocus` (enum, line 29)
  - `InstallClientSide` (enum, line 72)
  - `acquire_bus` (function, line 36) `static inline int acquire_bus(BusFocus focus, sd_bus **ret)`
  - `acquire_bus_full` (function, line 35) `int acquire_bus_full(BusFocus focus, bool graceful, sd_bus **ret);`
  - `release_busses` (function, line 39) `void release_busses(void);`
  - `ask_password_agent_open_maybe` (function, line 41) `void ask_password_agent_open_maybe(void);`
  - `polkit_agent_open_maybe` (function, line 42) `void polkit_agent_open_maybe(void);`
  - `translate_bus_error_to_exit_status` (function, line 44) `int translate_bus_error_to_exit_status(int r, const sd_bus_error *error);`
  - `get_state_one_unit` (function, line 46) `int get_state_one_unit(sd_bus *bus, const char *unit, UnitActiveState *ret_active_state);`
  - `get_sub_state_one_unit` (function, line 47) `int get_sub_state_one_unit(sd_bus *bus, const char *unit, char **ret_sub_state);`
  - `get_unit_list` (function, line 48) `int get_unit_list(sd_bus *bus, const char *machine, char **patterns, UnitInfo **unit_infos, int c, sd_bus_message **ret_reply);`
  - `expand_unit_names` (function, line 49) `int expand_unit_names(sd_bus *bus, char * const *names, const char* suffix, char ***ret, bool *ret_expanded);`
  - `get_active_triggering_units` (function, line 51) `int get_active_triggering_units(sd_bus *bus, const char *unit, bool ignore_masked, char ***ret);`
  - `warn_triggering_units` (function, line 52) `void warn_triggering_units(sd_bus *bus, const char *unit, const char *operation, bool ignore_masked);`
  - `need_daemon_reload` (function, line 54) `int need_daemon_reload(sd_bus *bus, const char *unit);`
  - `warn_unit_file_changed` (function, line 56) `void warn_unit_file_changed(const char *unit);`
  - `append_unit_dependencies` (function, line 58) `int append_unit_dependencies(sd_bus *bus, char **names, char ***ret);`
  - `maybe_extend_with_unit_dependencies` (function, line 59) `int maybe_extend_with_unit_dependencies(sd_bus *bus, char ***list);`
  - `unit_file_find_path` (function, line 61) `int unit_file_find_path(LookupPaths *lp, const char *unit_name, char **ret_unit_path);`
  - `unit_find_paths` (function, line 62) `int unit_find_paths(sd_bus *bus, const char *unit_name, LookupPaths *lp, bool force_client_side, Hashmap **cached_id_map, Hashmap **cached_name_map, char **ret_fragment_path, char ***ret_dropin_paths)`
  - `unit_is_masked` (function, line 64) `int unit_is_masked(sd_bus *bus, const char *unit);`
  - `unit_exists` (function, line 65) `int unit_exists(LookupPaths *lp, const char *unit);`
  - `unit_get_dependencies` (function, line 67) `int unit_get_dependencies(sd_bus *bus, const char *name, char ***ret);`
  - `unit_type_suffix` (function, line 69) `const char* unit_type_suffix(const char *unit);`
  - `output_show_unit` (function, line 70) `bool output_show_unit(const UnitInfo *u, char **patterns);`
  - `output_table` (function, line 83) `int output_table(Table *table);`
  - `show_preset_for_state` (function, line 85) `bool show_preset_for_state(UnitFileState state);`
  - `mangle_names` (function, line 87) `int mangle_names(const char *operation, char * const *original_names, char ***ret);`
  - `halt_now` (function, line 91) `int halt_now(enum action a);`
  - `get_unit_by_pid` (function, line 93) `int get_unit_by_pid(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path);`
  - `lookup_unit_by_pidref` (function, line 94) `int lookup_unit_by_pidref(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-trivial-method.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl-whoami.c`

## src/systemctl/systemctl-whoami.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_whoami` (function, line 14) `int verb_whoami(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 39) `STRV_FOREACH(pidstr, strv_skip(argv, 1))`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl-whoami.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-whoami.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_whoami` (function, line 6) `int verb_whoami(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-whoami.c`

## src/systemctl/systemctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `systemctl_help` (function, line 108) `static int systemctl_help(void)`
  - `help_types` (function, line 329) `static void help_types(void)`
  - `help_states` (function, line 336) `static void help_states(void)`
  - `systemctl_parse_argv` (function, line 394) `static int systemctl_parse_argv(int argc, char *argv[])`
  - `systemctl_dispatch_parse_argv` (function, line 1095) `int systemctl_dispatch_parse_argv(int argc, char *argv[])`
- Depends on: `src/basic/argv-util.h`, `src/basic/capsule-util.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/override/signal.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-util.h`, `src/shared/image-policy.h`, `src/shared/install.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-compat-shutdown.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action` (enum, line 6)
  - `dependency` (enum, line 31)
  - `arg_job_mode` (function, line 100) `static inline const char* arg_job_mode(void)`
  - `systemctl_dispatch_parse_argv` (function, line 104) `int systemctl_dispatch_parse_argv(int argc, char *argv[]);`
  - `arg_types` (variable, line 39) `extern char **arg_types;`
  - `arg_states` (variable, line 40) `extern char **arg_states;`
  - `arg_properties` (variable, line 41) `extern char **arg_properties;`
  - `arg_all` (variable, line 42) `extern bool arg_all;`
  - `arg_dependency` (variable, line 43) `extern enum dependency arg_dependency;`
  - `_arg_job_mode` (variable, line 44) `extern const char *_arg_job_mode;`
  - `arg_runtime_scope` (variable, line 45) `extern RuntimeScope arg_runtime_scope;`
  - `arg_wait` (variable, line 46) `extern bool arg_wait;`
  - `arg_no_block` (variable, line 47) `extern bool arg_no_block;`
  - `arg_legend` (variable, line 48) `extern int arg_legend;`
  - `arg_pager_flags` (variable, line 49) `extern PagerFlags arg_pager_flags;`
  - `arg_no_wtmp` (variable, line 50) `extern bool arg_no_wtmp;`
  - `arg_no_sync` (variable, line 51) `extern bool arg_no_sync;`
  - `arg_no_wall` (variable, line 52) `extern bool arg_no_wall;`
  - `arg_no_reload` (variable, line 53) `extern bool arg_no_reload;`
  - `arg_print_flags` (variable, line 54) `extern BusPrintPropertyFlags arg_print_flags;`
  - `arg_show_types` (variable, line 55) `extern bool arg_show_types;`
  - `arg_check_inhibitors` (variable, line 56) `extern int arg_check_inhibitors;`
  - `arg_dry_run` (variable, line 57) `extern bool arg_dry_run;`
  - `arg_quiet` (variable, line 58) `extern bool arg_quiet;`
  - `arg_verbose` (variable, line 59) `extern bool arg_verbose;`
  - `arg_no_warn` (variable, line 60) `extern bool arg_no_warn;`
  - `arg_full` (variable, line 61) `extern bool arg_full;`
  - `arg_recursive` (variable, line 62) `extern bool arg_recursive;`
  - `arg_with_dependencies` (variable, line 63) `extern bool arg_with_dependencies;`
  - `arg_show_transaction` (variable, line 64) `extern bool arg_show_transaction;`
  - `arg_force` (variable, line 65) `extern int arg_force;`
  - `arg_ask_password` (variable, line 66) `extern bool arg_ask_password;`
  - `arg_runtime` (variable, line 67) `extern bool arg_runtime;`
  - `arg_preset_mode` (variable, line 68) `extern UnitFilePresetMode arg_preset_mode;`
  - `arg_wall` (variable, line 69) `extern char **arg_wall;`
  - `arg_kill_whom` (variable, line 70) `extern const char *arg_kill_whom;`
  - `arg_signal` (variable, line 71) `extern int arg_signal;`
  - `arg_kill_value` (variable, line 72) `extern int arg_kill_value;`
  - `arg_kill_value_set` (variable, line 73) `extern bool arg_kill_value_set;`
  - `arg_root` (variable, line 74) `extern char *arg_root;`
  - `arg_image` (variable, line 75) `extern char *arg_image;`
  - `arg_when` (variable, line 76) `extern usec_t arg_when;`
  - `arg_stdin` (variable, line 77) `extern bool arg_stdin;`
  - `arg_reboot_argument` (variable, line 78) `extern const char *arg_reboot_argument;`
  - `arg_action` (variable, line 79) `extern enum action arg_action;`
  - `arg_transport` (variable, line 80) `extern BusTransport arg_transport;`
  - `arg_host` (variable, line 81) `extern const char *arg_host;`
  - `arg_lines` (variable, line 82) `extern unsigned arg_lines;`
  - `arg_output` (variable, line 83) `extern OutputMode arg_output;`
  - `arg_plain` (variable, line 84) `extern bool arg_plain;`
  - `arg_firmware_setup` (variable, line 85) `extern bool arg_firmware_setup;`
  - `arg_boot_loader_menu` (variable, line 86) `extern usec_t arg_boot_loader_menu;`
  - `arg_boot_loader_entry` (variable, line 87) `extern const char *arg_boot_loader_entry;`
  - `arg_now` (variable, line 88) `extern bool arg_now;`
  - `arg_jobs_before` (variable, line 89) `extern bool arg_jobs_before;`
  - `arg_jobs_after` (variable, line 90) `extern bool arg_jobs_after;`
  - `arg_clean_what` (variable, line 91) `extern char **arg_clean_what;`
  - `arg_timestamp_style` (variable, line 92) `extern TimestampStyle arg_timestamp_style;`
  - `arg_read_only` (variable, line 93) `extern bool arg_read_only;`
  - `arg_mkdir` (variable, line 94) `extern bool arg_mkdir;`
  - `arg_marked` (variable, line 95) `extern bool arg_marked;`
  - `arg_drop_in` (variable, line 96) `extern const char *arg_drop_in;`
  - `arg_image_policy` (variable, line 97) `extern ImagePolicy *arg_image_policy;`
  - `arg_kill_subgroup` (variable, line 98) `extern char *arg_kill_subgroup;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-trivial-method.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl-whoami.c`, `src/systemctl/systemctl.c`
