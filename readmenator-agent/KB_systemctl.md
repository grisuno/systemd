# Subsystem: systemctl

## src/systemctl/fuzz-systemctl-parse-argv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 17) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 25) `fuzz_setup_logging();`
  - `assert_se` (function, line 47) `else assert_se(freopen("/dev/null", "w", stdout));`
  - `log_info` (function, line 62) `else log_info(r == 0 ? "Done!" : "Action!");`
  - `release_busses` (function, line 67) `release_busses();`
  - `mac_selinux_finish` (function, line 70) `mac_selinux_finish();`
  - `static_destruct` (function, line 75) `static_destruct();`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/nulstr-util.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/fuzz/fuzz.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/shared/selinux-util.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-add-dependency.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_add_dependency` (function, line 19) `int verb_add_dependency(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert_not_reached` (function, line 44) `else assert_not_reached();`
  - `CLEANUP_ARRAY` (function, line 50) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `polkit_agent_open_maybe` (function, line 65) `polkit_agent_open_maybe();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/systemctl/systemctl-add-dependency.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-add-dependency.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_add_dependency` (function, line 5) `int verb_add_dependency(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-cancel-job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cancel` (function, line 14) `int verb_cancel(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 29) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `polkit_agent_open_maybe` (function, line 25) `polkit_agent_open_maybe();`
  - `log_warning_errno` (function, line 41) `log_warning_errno(q, "Failed to cancel job %"PRIu32", ignoring: %s", id, bus_error_message(&error, q));`
  - `RET_GATHER` (function, line 43) `RET_GATHER(r, q);`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-cancel-job.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-cancel-job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cancel` (function, line 5) `int verb_cancel(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-clean-or-freeze.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_clean_or_freeze` (function, line 15) `int verb_clean_or_freeze(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 53) `STRV_FOREACH(name, names)`
  - `polkit_agent_open_maybe` (function, line 26) `polkit_agent_open_maybe();`
  - `assert_not_reached` (function, line 51) `else assert_not_reached();`
  - `log_error_errno` (function, line 62) `log_error_errno(r, "Failed to add reference to unit %s: %s", *name, bus_error_message(&error, r));`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-units.h`, `src/systemctl/systemctl-clean-or-freeze.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-clean-or-freeze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_clean_or_freeze` (function, line 5) `int verb_clean_or_freeze(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-compat-halt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `halt_help` (function, line 18) `static int halt_help(void)`
  - `halt_parse_argv` (function, line 57) `int halt_parse_argv(int argc, char *argv[])`
  - `halt_main` (function, line 145) `int halt_main(void)`
  - `printf` (function, line 31) `printf("%s [OPTIONS...]%s\n" "\n%s%s the system.%s\n" "\nOptions:\n" " --help Show this help\n" " --halt Halt the machine\n" " -p --poweroff Switch off the machine\n" " --reboot Reboot the machine\n" `
  - `assert` (function, line 80) `assert(argc >= 0);`
  - `assert_not_reached` (function, line 130) `default: assert_not_reached();`
  - `log_error_errno` (function, line 140) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Too many arguments.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/include/musl/getopt.h`, `src/shared/pretty-print.h`, `src/shared/reboot-util.h`, `src/shared/utmp-wtmp.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-daemon.h`

## src/systemctl/systemctl-compat-halt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `halt_parse_argv` (function, line 3) `int halt_parse_argv(int argc, char *argv[]);`
  - `halt_main` (function, line 5) `int halt_main(void);`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-compat-shutdown.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `shutdown_help` (function, line 15) `static int shutdown_help(void)`
  - `parse_shutdown_time_spec` (function, line 51) `static int parse_shutdown_time_spec(const char *t, usec_t *ret)`
  - `shutdown_parse_argv` (function, line 125) `int shutdown_parse_argv(int argc, char *argv[])`
  - `printf` (function, line 28) `printf("%s [OPTIONS...] [TIME] [WALL...]\n" "\n%sShut down the system.%s\n" "\nOptions:\n" " --help Show this help\n" " -H --halt Halt the machine\n" " -P --poweroff Power-off the machine\n" " -r --re`
  - `assert` (function, line 54) `assert(t);`
  - `assert_not_reached` (function, line 205) `default: assert_not_reached();`
  - `log_error` (function, line 213) `log_error("Failed to parse time specification: %s", argv[optind]);`
  - `strv_free_and_replace` (function, line 230) `strv_free_and_replace(arg_wall, copy);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/shared/pretty-print.h`, `src/shared/reboot-util.h`, `src/systemctl/systemctl-compat-shutdown.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-compat-shutdown.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `shutdown_parse_argv` (function, line 3) `int shutdown_parse_argv(int argc, char *argv[]);`
- Imported by: `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-daemon-reload.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `daemon_reload` (function, line 13) `int daemon_reload(enum action action, bool graceful)`
  - `verb_daemon_reload` (function, line 64) `int verb_daemon_reload(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `polkit_agent_open_maybe` (function, line 24) `polkit_agent_open_maybe();`
  - `log_debug_errno` (function, line 53) `log_debug_errno(r, "%s daemon failed via the bus, ignoring: %s", method, bus_error_message(&error, r));`
  - `log_error_errno` (function, line 57) `return log_error_errno(r, "%s daemon failed: %s", method, bus_error_message(&error, r));`
  - `assert` (function, line 68) `assert(argc >= 1);`
  - `assert_not_reached` (function, line 75) `else assert_not_reached();`
- Depends on: `src/basic/constants.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-daemon-reload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `daemon_reload` (function, line 5) `int daemon_reload(enum action action, bool graceful);`
  - `verb_daemon_reload` (function, line 7) `int verb_daemon_reload(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-set-default.c`

## src/systemctl/systemctl-edit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cat` (function, line 22) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 62) `STRV_FOREACH(name, names)`
  - `get_file_to_edit` (function, line 118) `static int get_file_to_edit(
                const LookupPaths *lp,
                const char *n...`
  - `unit_file_create_new` (function, line 152) `static int unit_file_create_new(
                EditFileContext *context,
                const ...`
  - `unit_file_create_copy` (function, line 177) `static int unit_file_create_copy(
                EditFileContext *context,
                const...`
  - `find_paths_to_edit` (function, line 209) `static int find_paths_to_edit(
                sd_bus *bus,
                EditFileContext *cont...`
  - `STRV_FOREACH` (function, line 245) `STRV_FOREACH(name, names)`
  - `verb_edit` (function, line 326) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `pager_open` (function, line 60) `pager_open(arg_pager_flags);`
  - `printf` (function, line 69) `printf("%s# Unit %s is masked%s.\n", ansi_highlight_magenta(), *name, ansi_normal());`
  - `puts` (function, line 94) `else puts("");`
  - `assert` (function, line 125) `assert(lp);`
  - `edit_files_add` (function, line 174) `return edit_files_add(context, new_path, NULL, original_unit_paths);`
  - `log_debug_errno` (function, line 254) `log_debug_errno(r, "Unit '%s' was not loaded correctly, retrying client-side.", *name);`
  - `free_and_replace` (function, line 297) `free_and_replace(unit_name, tmp_name);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bus-util.h`, `src/shared/edit-util.h`, `src/shared/label-util.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-edit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-edit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cat` (function, line 5) `int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_edit` (function, line 7) `int verb_edit(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-enable.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_link_paths` (function, line 25) `static int normalize_link_paths(char **paths)`
  - `STRV_FOREACH` (function, line 28) `STRV_FOREACH(u, paths)`
  - `normalize_names` (function, line 57) `static int normalize_names(char **names)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(u, names)`
  - `verb_enable` (function, line 82) `int verb_enable(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 122) `STRV_FOREACH(name, names)`
  - `STRV_FOREACH` (function, line 288) `STRV_FOREACH(name, names)`
  - `STRV_FOREACH` (function, line 363) `STRV_FOREACH(name, names)`
  - `path_simplify` (function, line 49) `path_simplify(normalized_path);`
  - `free_and_replace` (function, line 51) `free_and_replace(*u, normalized_path);`
  - `polkit_agent_open_maybe` (function, line 135) `polkit_agent_open_maybe();`
  - `assert_not_reached` (function, line 175) `assert_not_reached();`
  - `CLEANUP_ARRAY` (function, line 234) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `log_notice` (function, line 311) `log_notice("The following unit files have been enabled in global scope. This means\n" "they will still be started automatically after a successful disablement\n" "in user scope:\n" "%s", joined);`
  - `log_error_errno` (function, line 341) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "--now can only be used with verb enable, disable, reenable, or mask.");`
  - `assert` (function, line 358) `assert(bus);`
  - `altered` (function, line 384) `* since the semantics would be altered (we're operating on * DefaultInstance= when enabling), and starting template unit * is not supported anyway. */ log_warning("Template unit is not supported by %s`
  - `verb_start` (function, line 404) `return verb_start(strv_length(new_args), new_args, data, userdata);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/fundamental/strv-fundamental.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-enable.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-enable.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_enable` (function, line 5) `int verb_enable(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-active.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_unit_generic` (function, line 16) `static int check_unit_generic(int code, const UnitActiveState good_states[], size_t nb_states, ch...`
  - `STRV_FOREACH` (function, line 31) `STRV_FOREACH(name, names)`
  - `FOREACH_ARRAY` (function, line 45) `FOREACH_ARRAY(good_state, good_states, nb_states)
                        if (active_state == *go...`
  - `verb_is_active` (function, line 59) `int verb_is_active(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_is_failed` (function, line 71) `int verb_is_failed(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/systemctl/systemctl-is-active.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-is-active.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_active` (function, line 5) `int verb_is_active(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_is_failed` (function, line 7) `int verb_is_failed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-enabled.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_installation_targets_client_side` (function, line 16) `static int show_installation_targets_client_side(const char *name)`
  - `show_installation_targets` (function, line 40) `static int show_installation_targets(sd_bus *bus, const char *name)`
  - `verb_is_enabled` (function, line 67) `int verb_is_enabled(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 116) `STRV_FOREACH(name, names)`
  - `CLEANUP_ARRAY` (function, line 23) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `FOREACH_ARRAY` (function, line 33) `FOREACH_ARRAY(c, changes, n_changes) if (c->type == INSTALL_CHANGE_UNLINK) printf(" %s\n", c->path);`
  - `log_error_errno` (function, line 87) `return log_error_errno(r, "Failed to get unit file state for %s: %m", *name);`
  - `puts` (function, line 101) `puts(unit_file_state_to_string(state));`
  - `sd_bus_error_free` (function, line 123) `sd_bus_error_free(&error);`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/systemctl/systemctl-is-enabled.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-is-enabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_enabled` (function, line 5) `int verb_is_enabled(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-is-system-running.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_startup_finished` (function, line 17) `static int match_startup_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `verb_is_system_running` (function, line 27) `int verb_is_system_running(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `sd_event_exit` (function, line 23) `sd_event_exit(sd_bus_get_event(sd_bus_message_get_bus(m)), r);`
  - `log_warning_errno` (function, line 58) `log_warning_errno(r, "Failed to request match for StartupFinished: %m");`
  - `assert` (function, line 84) `assert(state);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-is-system-running.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/systemctl/systemctl-is-system-running.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_is_system_running` (function, line 5) `int verb_is_system_running(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kill` (function, line 15) `int verb_kill(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 47) `STRV_FOREACH(name, names)`
  - `polkit_agent_open_maybe` (function, line 35) `polkit_agent_open_maybe();`
  - `RET_GATHER` (function, line 76) `RET_GATHER(r, log_error_errno(q, "Failed to kill unit %s: %s", *name, bus_error_message(&error, q)));`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-wait-for-units.h`, `src/systemctl/systemctl-kill.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-kill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_kill` (function, line 5) `int verb_kill(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-dependencies.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_dependencies_print` (function, line 21) `static int list_dependencies_print(const char *name, UnitActiveState state, int level, unsigned b...`
  - `list_dependencies_compare` (function, line 83) `static int list_dependencies_compare(char * const *a, char * const *b)`
  - `list_dependencies_one` (function, line 92) `static int list_dependencies_one(
                sd_bus *bus,
                const char *name,
...`
  - `STRV_FOREACH` (function, line 117) `STRV_FOREACH(c, deps)`
  - `verb_list_dependencies` (function, line 169) `int verb_list_dependencies(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 195) `STRV_FOREACH(u, units)`
  - `printf` (function, line 48) `printf("%s%s%s ", on, glyph(unit_active_state_to_glyph(state)), ansi_normal());`
  - `strcasecmp` (function, line 89) `return strcasecmp(*a, *b);`
  - `assert` (function, line 103) `assert(bus);`
  - `typesafe_qsort` (function, line 115) `typesafe_qsort(deps, strv_length(deps), list_dependencies_compare);`
  - `pager_open` (function, line 193) `pager_open(arg_pager_flags);`
  - `puts` (function, line 199) `puts(*u);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdio.h`, `src/shared/bus-unit-util.h`, `src/shared/pager.h`, `src/systemctl/systemctl-list-dependencies.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-list-dependencies.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_dependencies` (function, line 5) `int verb_list_dependencies(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-jobs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `job_info` (struct, line 62)
  - `output_waiting_jobs` (function, line 19) `static int output_waiting_jobs(sd_bus *bus, Table *table, uint32_t id, const char *method, const ...`
  - `output_jobs_list` (function, line 66) `static int output_jobs_list(sd_bus *bus, const struct job_info* jobs, unsigned n, bool skipped)`
  - `output_show_job` (function, line 131) `static bool output_show_job(struct job_info *job, char **patterns)`
  - `verb_list_jobs` (function, line 135) `int verb_list_jobs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 26) `assert(bus);`
  - `printf` (function, line 78) `printf("%sNo jobs %s.%s\n", on, skipped ? "listed" : "running", off);`
  - `pager_open` (function, line 83) `pager_open(arg_pager_flags);`
  - `table_set_header` (function, line 89) `table_set_header(table, arg_legend != 0);`
  - `table_set_ersatz_string` (function, line 93) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `strv_fnmatch_or_empty` (function, line 133) `return strv_fnmatch_or_empty(patterns, job->name, FNM_NOESCAPE);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemctl/systemctl-list-jobs.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-list-jobs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_jobs` (function, line 5) `int verb_list_jobs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-list-machines.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `machine_info_clear` (function, line 36) `void machine_info_clear(struct machine_info *info)`
  - `free_machines_list` (function, line 47) `static void free_machines_list(struct machine_info *machine_infos, int n)`
  - `compare_machine_info` (function, line 57) `static int compare_machine_info(const struct machine_info *a, const struct machine_info *b)`
  - `get_machine_properties` (function, line 67) `static int get_machine_properties(sd_bus *bus, struct machine_info *mi)`
  - `output_show_machine` (function, line 96) `static bool output_show_machine(const char *name, char **patterns)`
  - `get_machine_list` (function, line 100) `static int get_machine_list(
                sd_bus *bus,
                struct machine_info **_...`
  - `STRV_FOREACH` (function, line 129) `STRV_FOREACH(i, m)`
  - `output_machines_list` (function, line 159) `static int output_machines_list(struct machine_info *machine_infos, unsigned n)`
  - `verb_list_machines` (function, line 233) `int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 38) `assert(info);`
  - `free` (function, line 39) `free(info->name);`
  - `zero` (function, line 45) `zero(*info);`
  - `strcasecmp` (function, line 64) `return strcasecmp(a->name, b->name);`
  - `strv_fnmatch_or_empty` (function, line 98) `return strv_fnmatch_or_empty(patterns, name, FNM_NOESCAPE);`
  - `sd_machine_get_class` (function, line 135) `sd_machine_get_class(*i, &class);`
  - `log_oom` (function, line 142) `return log_oom();`
  - `table_set_header` (function, line 170) `table_set_header(table, arg_legend != 0);`
  - `table_set_ersatz_string` (function, line 180) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `printf` (function, line 225) `printf("\n");`
  - `pager_open` (function, line 246) `pager_open(arg_pager_flags);`
  - `typesafe_qsort` (function, line 248) `typesafe_qsort(machine_infos, r, compare_machine_info);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/bus-map-properties.h`, `src/shared/format-table.h`, `src/shared/hostname-setup.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-list-machines.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `machine_info` (struct, line 9)
  - `verb_list_machines` (function, line 6) `int verb_list_machines(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `machine_info_clear` (function, line 21) `void machine_info_clear(struct machine_info *info);`
  - `machine_info_property_map` (variable, line 23) `extern const struct bus_properties_map machine_info_property_map[];`
- Depends on: `src/shared/bus-map-properties.h`, `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-list-unit-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compare_unit_file_list` (function, line 22) `static int compare_unit_file_list(const UnitFileList *a, const UnitFileList *b)`
  - `output_show_unit_file` (function, line 49) `static int output_show_unit_file(const UnitFileList *u, char **states, char **patterns)`
  - `preset_action_to_color` (function, line 81) `static const char* preset_action_to_color(PresetAction action, bool underline)`
  - `output_unit_file_list` (function, line 96) `static int output_unit_file_list(const UnitFileList *units, unsigned c)`
  - `FOREACH_ARRAY` (function, line 111) `FOREACH_ARRAY(u, units, c)`
  - `verb_list_unit_files` (function, line 175) `int verb_list_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 197) `HASHMAP_FOREACH(u, h)`
  - `assert` (function, line 26) `assert(a);`
  - `strcasecmp` (function, line 46) `return strcasecmp(f1, f2);`
  - `table_set_header` (function, line 105) `table_set_header(table, arg_legend != 0);`
  - `table_set_ersatz_string` (function, line 109) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `log_debug_errno` (function, line 240) `log_debug_errno(r, "Unable to list unit files through ListUnitFilesByPatterns, falling back to ListUnitsFiles method.");`
  - `sd_bus_error_free` (function, line 244) `sd_bus_error_free(&error);`
  - `pager_open` (function, line 281) `pager_open(arg_pager_flags);`
  - `typesafe_qsort` (function, line 283) `typesafe_qsort(units, c, compare_unit_file_list);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/hashmap.h`, `src/basic/path-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/systemctl/systemctl-list-unit-files.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-list-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_unit_files` (function, line 5) `int verb_list_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `get_unit_list_recursive` (function, line 25) `static int get_unit_list_recursive(
                sd_bus *bus,
                char **patterns,...`
  - `STRV_FOREACH` (function, line 55) `STRV_FOREACH(i, machines)`
  - `output_legend` (function, line 83) `static void output_legend(const char *type, size_t n_items)`
  - `table_add_triggered` (function, line 96) `static int table_add_triggered(Table *table, char **triggered)`
  - `format_unit_id` (function, line 110) `static char *format_unit_id(const char *unit, const char *machine)`
  - `output_units_list` (function, line 116) `static int output_units_list(const UnitInfo *unit_infos, size_t c)`
  - `FOREACH_ARRAY` (function, line 137) `FOREACH_ARRAY(u, unit_infos, c)`
  - `verb_list_units` (function, line 260) `int verb_list_units(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `get_triggered_units` (function, line 292) `static int get_triggered_units(
                sd_bus *bus,
                const char* path,
  ...`
  - `socket_info_array_free` (function, line 330) `static void socket_info_array_free(SocketInfo *sockets, size_t n_sockets)`
  - `FOREACH_ARRAY` (function, line 333) `FOREACH_ARRAY(s, sockets, n_sockets)`
  - `socket_info_compare` (function, line 342) `static int socket_info_compare(const SocketInfo *a, const SocketInfo *b)`
  - `socket_info_add` (function, line 363) `static int socket_info_add(
                sd_bus *bus,
                const UnitInfo *u,
     ...`
  - `output_sockets_list` (function, line 440) `static int output_sockets_list(const SocketInfo *sockets, size_t n_sockets)`
  - `FOREACH_ARRAY` (function, line 463) `FOREACH_ARRAY(s, sockets, n_sockets)`
  - `verb_list_sockets` (function, line 492) `int verb_list_sockets(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 520) `FOREACH_ARRAY(u, unit_infos, n)`
  - `get_next_elapse` (function, line 533) `static int get_next_elapse(
                sd_bus *bus,
                const char *path,
      ...`
  - `get_last_trigger` (function, line 574) `static int get_last_trigger(
                sd_bus *bus,
                const char *path,
     ...`
  - `timer_info_array_free` (function, line 623) `static void timer_info_array_free(TimerInfo *timers, size_t n_timers)`
  - `timer_info_compare` (function, line 632) `static int timer_info_compare(const TimerInfo *a, const TimerInfo *b)`
  - `output_timers_list` (function, line 649) `static int output_timers_list(const TimerInfo *timers, size_t n_timers)`
  - `FOREACH_ARRAY` (function, line 668) `FOREACH_ARRAY(t, timers, n_timers)`
  - `calc_next_elapse` (function, line 699) `usec_t calc_next_elapse(const dual_timestamp *nw, const dual_timestamp *next)`
  - `add_timer_info` (function, line 724) `static int add_timer_info(
                sd_bus *bus,
                const UnitInfo *u,
      ...`
  - `verb_list_timers` (function, line 773) `int verb_list_timers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 804) `FOREACH_ARRAY(u, unit_infos, n)`
  - `automount_info_array_free` (function, line 826) `static void automount_info_array_free(AutomountInfo *automounts, size_t n_automounts)`
  - `FOREACH_ARRAY` (function, line 829) `FOREACH_ARRAY(i, automounts, n_automounts)`
  - `automount_info_compare` (function, line 837) `static int automount_info_compare(const AutomountInfo *a, const AutomountInfo *b)`
  - `automount_info_add` (function, line 850) `static int automount_info_add(
                sd_bus* bus,
                const UnitInfo *info,...`
  - `output_automounts_list` (function, line 920) `static int output_automounts_list(const AutomountInfo *infos, size_t n_infos)`
  - `FOREACH_ARRAY` (function, line 936) `FOREACH_ARRAY(info, infos, n_infos)`
  - `verb_list_automounts` (function, line 972) `int verb_list_automounts(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1000) `FOREACH_ARRAY(u, unit_infos, n)`
  - `path_info_compare` (function, line 1026) `static int path_info_compare(const PathInfo *a, const PathInfo *b)`
  - `path_info_array_free` (function, line 1047) `static void path_info_array_free(PathInfo *paths, size_t n_paths)`
  - `FOREACH_ARRAY` (function, line 1050) `FOREACH_ARRAY(p, paths, n_paths)`
  - `path_info_add` (function, line 1059) `static int path_info_add(
                sd_bus *bus,
                const struct UnitInfo *u,
...`
  - `output_paths_list` (function, line 1135) `static int output_paths_list(const PathInfo *paths, size_t n_paths)`
  - `FOREACH_ARRAY` (function, line 1151) `FOREACH_ARRAY(p, paths, n_paths)`
  - `verb_list_paths` (function, line 1180) `int verb_list_paths(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1208) `FOREACH_ARRAY(u, unit_infos, n)`
  - `assert` (function, line 36) `assert(bus);`
  - `log_warning_errno` (function, line 62) `log_warning_errno(r, "Failed to connect to container %s, ignoring: %m", *i);`
  - `printf` (function, line 91) `printf("\n%s%zu %ss listed.%s\n", on, n_items, type, off);`
  - `table_add_cell` (function, line 108) `return table_add_cell(table, NULL, TABLE_STRV, triggered);`
  - `table_set_header` (function, line 125) `table_set_header(table, arg_legend != 0);`
  - `table_set_ersatz_string` (function, line 135) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `putchar` (function, line 238) `putchar('\n');`
  - `pager_open` (function, line 270) `pager_open(arg_pager_flags);`
  - `typesafe_qsort` (function, line 288) `typesafe_qsort(unit_infos, r, unit_info_compare);`
  - `free` (function, line 335) `free(s->type);`
  - `strv_free` (function, line 337) `strv_free(s->triggered);`
  - `strcmp` (function, line 360) `return strcmp(a->type, b->type);`
  - `CLEANUP_ARRAY` (function, line 501) `CLEANUP_ARRAY(sockets, n_sockets, socket_info_array_free);`
  - `dual_timestamp_now` (function, line 802) `dual_timestamp_now(&nw);`
  - `path_compare` (function, line 847) `return path_compare(a->where, b->where);`
  - `strcasecmp_ptr` (function, line 1044) `return strcasecmp_ptr(a->id, b->id);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-list-units.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_list_units` (function, line 5) `int verb_list_units(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_sockets` (function, line 7) `int verb_list_sockets(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_timers` (function, line 8) `int verb_list_timers(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_automounts` (function, line 9) `int verb_list_automounts(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_list_paths` (function, line 10) `int verb_list_paths(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `calc_next_elapse` (function, line 11) `usec_t calc_next_elapse(const dual_timestamp *nw, const dual_timestamp *next);`
- Depends on: `src/basic/time-util.h`
- Imported by: `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-log-setting.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `give_log_control1_hint` (function, line 16) `static void give_log_control1_hint(const char *name)`
  - `verb_log_setting` (function, line 28) `int verb_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `service_name_to_dbus` (function, line 41) `static int service_name_to_dbus(sd_bus *bus, const char *name, char **ret_dbus_name)`
  - `verb_service_log_setting` (function, line 73) `int verb_service_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `log_notice` (function, line 24) `log_notice("Hint: the service must declare BusName= and implement the appropriate D-Bus interface.\n" " See the %s for details.", link ?: "org.freedesktop.LogControl1(5) man page");`
  - `assert` (function, line 32) `assert(argc >= 1 && argc <= 2);`
  - `verb_log_control_common` (function, line 38) `return verb_log_control_common(bus, "org.freedesktop.systemd1", argv[0], argv[1]);`
  - `log_error` (function, line 65) `log_error("Unit %s doesn't declare BusName=.", name);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/pretty-print.h`, `src/shared/verb-log-control.h`, `src/systemctl/systemctl-log-setting.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-log-setting.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_log_setting` (function, line 5) `int verb_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_service_log_setting` (function, line 7) `int verb_service_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-main.c`

## src/systemctl/systemctl-logind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `logind_set_wall_message` (function, line 28) `static int logind_set_wall_message(sd_bus *bus)`
  - `logind_reboot` (function, line 53) `int logind_reboot(enum action a)`
  - `logind_check_inhibitors` (function, line 144) `int logind_check_inhibitors(enum action a)`
  - `STRV_FOREACH` (function, line 232) `STRV_FOREACH(s, sessions)`
  - `prepare_firmware_setup` (function, line 265) `int prepare_firmware_setup(void)`
  - `prepare_boot_loader_menu` (function, line 290) `int prepare_boot_loader_menu(void)`
  - `prepare_boot_loader_entry` (function, line 315) `int prepare_boot_loader_entry(void)`
  - `logind_schedule_shutdown` (function, line 340) `int logind_schedule_shutdown(enum action a)`
  - `logind_cancel_shutdown` (function, line 377) `int logind_cancel_shutdown(void)`
  - `logind_show_shutdown` (function, line 400) `int logind_show_shutdown(void)`
  - `help_boot_loader_entry` (function, line 450) `int help_boot_loader_entry(void)`
  - `assert` (function, line 34) `assert(bus);`
  - `log_debug` (function, line 40) `log_debug("%s wall message \"%s\".", arg_dry_run ? "Would set" : "Setting", m);`
  - `polkit_agent_open_maybe` (function, line 82) `polkit_agent_open_maybe();`
  - `SET_FLAG` (function, line 93) `SET_FLAG(flags, SD_LOGIND_ROOT_CHECK_INHIBITORS, arg_check_inhibitors > 0);`
  - `sd_bus_error_free` (function, line 110) `sd_bus_error_free(&error);`
  - `log_warning` (function, line 213) `log_warning("Operation inhibited by \"%s\" (PID "PID_FMT" \"%s\", user %s), reason is \"%s\".", who, (pid_t) pid, strna(comm), strna(user), why);`
  - `sd_get_sessions` (function, line 231) `sd_get_sessions(&sessions);`
  - `sd_session_get_tty` (function, line 243) `sd_session_get_tty(*s, &tty);`
  - `sd_session_get_seat` (function, line 245) `sd_session_get_seat(*s, &seat);`
  - `sd_session_get_service` (function, line 246) `sd_session_get_service(*s, &service);`
  - `log_error_errno` (function, line 255) `return log_error_errno(SYNTHETIC_ERRNO(EPERM), "Please retry operation after closing inhibitors and logging out other users.\n" "'systemd-inhibit' can be used to list active inhibitors.\n" "Alternativ`
  - `log_info` (function, line 439) `else log_info("%s scheduled for %s, use 'shutdown -c' to cancel.", pretty_action, FORMAT_TIMESTAMP_STYLE(elapse, arg_timestamp_style));`
- Depends on: `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/login-util.h`, `src/basic/mountpoint-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/systemctl/systemctl-logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `logind_reboot` (function, line 5) `int logind_reboot(enum action a);`
  - `logind_check_inhibitors` (function, line 7) `int logind_check_inhibitors(enum action a);`
  - `prepare_firmware_setup` (function, line 8) `int prepare_firmware_setup(void);`
  - `prepare_boot_loader_menu` (function, line 10) `int prepare_boot_loader_menu(void);`
  - `prepare_boot_loader_entry` (function, line 11) `int prepare_boot_loader_entry(void);`
  - `logind_schedule_shutdown` (function, line 12) `int logind_schedule_shutdown(enum action a);`
  - `logind_cancel_shutdown` (function, line 14) `int logind_cancel_shutdown(void);`
  - `logind_show_shutdown` (function, line 15) `int logind_show_shutdown(void);`
  - `help_boot_loader_entry` (function, line 16) `int help_boot_loader_entry(void);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl.c`

## src/systemctl/systemctl-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `systemctl_main` (function, line 49) `static int systemctl_main(int argc, char *argv[])`
  - `run` (function, line 146) `static int run(int argc, char *argv[])`
  - `dispatch_verb` (function, line 143) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 151) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 153) `log_setup();`
  - `journal_browse_prepare` (function, line 158) `journal_browse_prepare();`
  - `assert` (function, line 179) `assert(!arg_root);`
  - `assert_not_reached` (function, line 238) `case _ACTION_INVALID: default: assert_not_reached();`
  - `release_busses` (function, line 243) `finish: release_busses();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 250) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/dissect-image.h`, `src/shared/logs-show.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-add-dependency.h`, `src/systemctl/systemctl-cancel-job.h`, `src/systemctl/systemctl-clean-or-freeze.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-edit.h`, `src/systemctl/systemctl-enable.h`, `src/systemctl/systemctl-is-active.h`, `src/systemctl/systemctl-is-enabled.h`, `src/systemctl/systemctl-is-system-running.h`, `src/systemctl/systemctl-kill.h`, `src/systemctl/systemctl-list-dependencies.h`, `src/systemctl/systemctl-list-jobs.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-list-unit-files.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-log-setting.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-mount.h`, `src/systemctl/systemctl-preset-all.h`, `src/systemctl/systemctl-reset-failed.h`, `src/systemctl/systemctl-service-watchdogs.h`, `src/systemctl/systemctl-set-default.h`, `src/systemctl/systemctl-set-environment.h`, `src/systemctl/systemctl-set-property.h`, `src/systemctl/systemctl-show.h`, `src/systemctl/systemctl-start-special.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-switch-root.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl-whoami.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_bind` (function, line 16) `int verb_bind(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_mount_image` (function, line 50) `int verb_mount_image(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `polkit_agent_open_maybe` (function, line 26) `polkit_agent_open_maybe();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/gpt.h`, `src/systemctl/systemctl-mount.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_bind` (function, line 5) `int verb_bind(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_mount_image` (function, line 7) `int verb_mount_image(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`

## src/systemctl/systemctl-preset-all.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_preset_all` (function, line 15) `int verb_preset_all(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `CLEANUP_ARRAY` (function, line 25) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `polkit_agent_open_maybe` (function, line 41) `polkit_agent_open_maybe();`
  - `unit_file_preset_mode_to_string` (function, line 51) `unit_file_preset_mode_to_string(arg_preset_mode), arg_runtime, arg_force);`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/install.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-preset-all.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-preset-all.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_preset_all` (function, line 5) `int verb_preset_all(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-preset-all.c`

## src/systemctl/systemctl-reset-failed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reset_failed` (function, line 12) `int verb_reset_failed(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 30) `STRV_FOREACH(name, names)`
  - `polkit_agent_open_maybe` (function, line 24) `polkit_agent_open_maybe();`
  - `log_error_errno` (function, line 36) `log_error_errno(q, "Failed to reset failed state of unit %s: %s", *name, bus_error_message(&error, q));`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-reset-failed.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-reset-failed.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_reset_failed` (function, line 5) `int verb_reset_failed(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-reset-failed.c`

## src/systemctl/systemctl-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 12) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 17) `assert(argv);`
  - `printf` (function, line 29) `printf("%s\n", yes_no(!!b));`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-service-watchdogs.h`, `src/systemctl/systemctl-util.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_service_watchdogs` (function, line 5) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-service-watchdogs.c`

## src/systemctl/systemctl-set-default.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 20) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `emit_cmdline_warning` (function, line 41) `static void emit_cmdline_warning(void)`
  - `determine_default` (function, line 57) `static int determine_default(char **ret_name)`
  - `verb_get_default` (function, line 90) `int verb_get_default(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_default` (function, line 105) `int verb_set_default(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `log_warning` (function, line 28) `log_warning("Unit name specified on %s= is not valid, ignoring: %s", key, value);`
  - `free_and_strdup_warn` (function, line 31) `return free_and_strdup_warn(ret, key);`
  - `printf` (function, line 98) `printf("%s\n", name);`
  - `assert` (function, line 109) `assert(argc >= 2);`
  - `CLEANUP_ARRAY` (function, line 122) `CLEANUP_ARRAY(changes, n_changes, install_changes_free);`
  - `polkit_agent_open_maybe` (function, line 133) `polkit_agent_open_maybe();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/install.h`, `src/shared/unit-file.h`, `src/systemctl/systemctl-daemon-reload.h`, `src/systemctl/systemctl-set-default.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-default.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_get_default` (function, line 5) `int verb_get_default(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_set_default` (function, line 7) `int verb_set_default(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-set-default.c`

## src/systemctl/systemctl-set-environment.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_transform_message` (function, line 21) `static int json_transform_message(sd_bus_message *m, sd_json_variant **ret)`
  - `print_variable` (function, line 55) `static int print_variable(const char *s)`
  - `verb_show_environment` (function, line 72) `int verb_show_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `invalid_callback` (function, line 118) `static void invalid_callback(const char *p, void *userdata)`
  - `verb_set_environment` (function, line 124) `int verb_set_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_environment` (function, line 159) `int verb_import_environment(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 196) `STRV_FOREACH(a, strv_skip(argv, 1))`
  - `STRV_FOREACH` (function, line 204) `STRV_FOREACH(b, environ)`
  - `assert` (function, line 26) `assert(m);`
  - `printf` (function, line 68) `printf("%.*s=%s\n", (int)(sep-s), s, esc);`
  - `pager_open` (function, line 83) `pager_open(arg_pager_flags);`
  - `sd_json_variant_dump` (function, line 100) `sd_json_variant_dump(v, output_mode_to_json_format_flags(arg_output), stdout, NULL);`
  - `log_debug` (function, line 121) `log_debug("Ignoring invalid environment assignment \"%s\".", strnull(t));`
  - `polkit_agent_open_maybe` (function, line 138) `polkit_agent_open_maybe();`
  - `log_warning` (function, line 177) `log_warning("Calling import-environment without a list of variable names is deprecated.");`
  - `strv_env_clean_with_callback` (function, line 182) `strv_env_clean_with_callback(copy, invalid_callback, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/systemctl/systemctl-set-environment.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-environment.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_show_environment` (function, line 5) `int verb_show_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_set_environment` (function, line 7) `int verb_set_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_import_environment` (function, line 8) `int verb_import_environment(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-set-environment.c`

## src/systemctl/systemctl-set-property.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `set_property_one` (function, line 16) `static int set_property_one(sd_bus *bus, const char *name, char **properties)`
  - `verb_set_property` (function, line 53) `int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `polkit_agent_open_maybe` (function, line 62) `polkit_agent_open_maybe();`
  - `STRV_FOREACH` (function, line 70) `STRV_FOREACH(name, names) RET_GATHER(r, set_property_one(bus, *name, strv_skip(argv, 2)));`
- Depends on: `src/basic/errno-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-set-property.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-set-property.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_set_property` (function, line 5) `int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata);`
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
  - `get_output_flags` (function, line 53) `static OutputFlags get_output_flags(void)`
  - `exec_status_info_free` (function, line 80) `static void exec_status_info_free(ExecStatusInfo *i)`
  - `exec_status_info_deserialize` (function, line 89) `static int exec_status_info_deserialize(sd_bus_message *m, ExecStatusInfo *i, bool is_ex_prop)`
  - `unit_condition_free` (function, line 170) `static UnitCondition* unit_condition_free(UnitCondition *c)`
  - `unit_status_info_done` (function, line 310) `static void unit_status_info_done(UnitStatusInfo *info)`
  - `format_active_state` (function, line 321) `static void format_active_state(const char *active_state, const char **active_on, const char **ac...`
  - `format_enable_state` (function, line 332) `static void format_enable_state(const char *enable_state, const char **enable_on, const char **en...`
  - `print_exec_directory_quota` (function, line 346) `static void print_exec_directory_quota(UnitStatusInfo *i, ExecDirectoryType dt)`
  - `print_status_info` (function, line 362) `static void print_status_info(
                sd_bus *bus,
                UnitStatusInfo *i,
  ...`
  - `STRV_FOREACH` (function, line 433) `STRV_FOREACH(dropin, i->dropin_paths)`
  - `STRV_FOREACH` (function, line 524) `STRV_FOREACH(t, i->triggered_by)`
  - `STRV_FOREACH` (function, line 551) `STRV_FOREACH(t, i->triggers)`
  - `STRV_FOREACH` (function, line 606) `STRV_FOREACH(t, i->documentation)`
  - `LIST_FOREACH` (function, line 628) `LIST_FOREACH(exec_status_info_list, p, i->exec_status_info_list)`
  - `show_unit_help` (function, line 950) `static void show_unit_help(UnitStatusInfo *i)`
  - `STRV_FOREACH` (function, line 960) `STRV_FOREACH(doc, i->documentation)`
  - `map_main_pid` (function, line 985) `static int map_main_pid(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, ...`
  - `map_load_error` (function, line 1000) `static int map_load_error(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error...`
  - `map_listen` (function, line 1014) `static int map_listen(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, vo...`
  - `map_conditions` (function, line 1039) `static int map_conditions(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error...`
  - `map_asserts` (function, line 1080) `static int map_asserts(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, v...`
  - `map_exec` (function, line 1109) `static int map_exec(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, void...`
  - `map_quota` (function, line 1149) `static int map_quota(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, voi...`
  - `print_property` (function, line 1168) `static int print_property(const char *name, const char *expected_value, sd_bus_message *m, BusPri...`
  - `STRV_FOREACH` (function, line 1297) `STRV_FOREACH(i, l)`
  - `cgroup_io_limit_type_from_string` (function, line 1607) `cgroup_io_limit_type_from_string(name) >= 0)`
  - `streq` (function, line 1627) `streq(name, "IODeviceLatencyTargetUSec"))`
  - `STR_IN_SET` (function, line 1838) `STR_IN_SET(name,
                                      "CPUAffinity", "NUMAMask", "AllowedCPUs", ...`
  - `show_one` (function, line 2162) `static int show_one(
                sd_bus *bus,
                const char *path,
             ...`
  - `show_all` (function, line 2378) `static int show_all(
                sd_bus *bus,
                SystemctlShowMode show_mode,
  ...`
  - `show_system_status` (function, line 2416) `static int show_system_status(sd_bus *bus)`
  - `verb_show` (function, line 2484) `int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 2533) `STRV_FOREACH(name, strv_skip(argv, 1))`
  - `STRV_FOREACH` (function, line 2574) `STRV_FOREACH(name, names)`
  - `LIST_FIELDS` (function, line 77) `LIST_FIELDS(struct ExecStatusInfo, exec_status_info_list);`
  - `assert` (function, line 82) `assert(i);`
  - `free` (function, line 83) `free(i->name);`
  - `strv_free` (function, line 86) `strv_free(i->argv);`
  - `mfree` (function, line 177) `return mfree(c);`
  - `LIST_HEAD` (function, line 244) `LIST_HEAD(UnitCondition, conditions);`
  - `LIST_CLEAR` (function, line 317) `LIST_CLEAR(conditions, info->conditions, unit_condition_free);`
  - `printf` (function, line 354) `printf(" %s: %s", exec_directory_type_to_string(dt), FORMAT_BYTES(i->exec_directories_quota[dt].quota_usage));`
  - `show_preset_for_state` (function, line 411) `show_preset_for_state(unit_file_state_from_string(i->unit_file_state));`
  - `log_error_errno` (function, line 446) `log_error_errno(r, "Failed to extract directory of '%s': %m", *dropin);`
  - `FORMAT_TIMESTAMP_STYLE` (function, line 494) `FORMAT_TIMESTAMP_STYLE(timestamp, arg_timestamp_style), FORMAT_TIMESTAMP_RELATIVE(timestamp));`
  - `dual_timestamp_now` (function, line 540) `dual_timestamp_now(&nw);`
  - `ansi_highlight_yellow` (function, line 568) `ansi_highlight_yellow(), ansi_normal(), FORMAT_TIMESTAMP_STYLE(i->condition_timestamp, arg_timestamp_style), FORMAT_TIMESTAMP_RELATIVE(i->condition_timestamp));`
  - `ansi_highlight_red` (function, line 588) `ansi_highlight_red(), ansi_normal(), FORMAT_TIMESTAMP_STYLE(i->assert_timestamp, arg_timestamp_style), FORMAT_TIMESTAMP_RELATIVE(i->assert_timestamp));`
  - `STRV_FOREACH_PAIR` (function, line 618) `STRV_FOREACH_PAIR(t, t2, i->listen) printf(" %*s %s (%s)\n", 9, t == i->listen ? "Listen:" : "", *t2, *t);`
  - `fputs` (function, line 716) `else fputs(" Cntrl PID: ", stdout);`
  - `putchar` (function, line 751) `putchar('\n');`
  - `show_cgroup_and_extra` (function, line 926) `show_cgroup_and_extra(i->control_group, prefix, c, extra, k, get_output_flags());`
  - `log_warning_errno` (function, line 929) `log_warning_errno(r, "Failed to dump process list for '%s', ignoring: %s", i->id, bus_error_message(&error, r));`
  - `log_info` (function, line 957) `log_info("Documentation for %s not known.", i->id);`
  - `puts` (function, line 967) `puts("");`
  - `fflush` (function, line 968) `fflush(stdout);`
  - `LIST_PREPEND` (function, line 1068) `LIST_PREPEND(conditions, i->conditions, TAKE_PTR(c));`
  - `LIST_INSERT_AFTER` (function, line 1132) `LIST_INSERT_AFTER(exec_status_info_list, i->exec_status_info_list, last, info);`
  - `bus_print_property_valuef` (function, line 1205) `bus_print_property_valuef(name, expected_value, flags, "%s", strna(mpol_to_string(i)));`
  - `bus_print_property_value` (function, line 1219) `bus_print_property_value(name, expected_value, flags, FORMAT_TIMESTAMP_STYLE(timestamp, arg_timestamp_style));`
  - `fputc` (function, line 1292) `fputc('=', stdout);`
  - `strna` (function, line 1479) `strna(FORMAT_TIMESPAN(v, 0)), strna(FORMAT_TIMESPAN(next_elapse, 0)));`
  - `zero` (function, line 1560) `zero(info);`
  - `memcpy` (function, line 1817) `memcpy(str, p, sz);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 2160) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(systemctl_show_mode, SystemctlShowMode);`
  - `log_debug` (function, line 2321) `log_debug("Showing one %s", path);`
  - `log_full` (function, line 2337) `log_full(show_mode == SYSTEMCTL_SHOW_PROPERTIES ? LOG_DEBUG : LOG_ERR, "Unit %s could not be found.", unit);`
  - `pager_open` (function, line 2393) `pager_open(arg_pager_flags);`
  - `typesafe_qsort` (function, line 2397) `typesafe_qsort(unit_infos, c, unit_info_compare);`
  - `RET_GATHER` (function, line 2552) `RET_GATHER(ret, r);`
- Depends on: `src/basic/af-list.h`, `src/basic/errno-util.h`, `src/basic/format-util.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/list.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/utf8.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/cgroup-show.h`, `src/shared/cpu-set-util.h`, `src/shared/exec-util.h`, `src/shared/exit-status.h`, `src/shared/hostname-setup.h`, `src/shared/install.h`, `src/shared/ip-protocol-list.h`, `src/shared/logs-show.h`, `src/shared/numa-util.h`, `src/shared/open-file.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-list-machines.h`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-show.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## src/systemctl/systemctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_show` (function, line 5) `int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-show.c`

## src/systemctl/systemctl-start-special.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kexec_kernel` (function, line 24) `static int load_kexec_kernel(void)`
  - `set_exit_code` (function, line 113) `static int set_exit_code(uint8_t code)`
  - `verb_start_special` (function, line 129) `int verb_start_special(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_start_system_special` (function, line 267) `int verb_start_system_special(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `log_debug` (function, line 32) `log_debug("Kexec kernel already loaded.");`
  - `log_full` (function, line 81) `log_full(arg_quiet ? LOG_DEBUG : LOG_INFO, "%s "KEXEC" --load \"%s\" --append \"%s\"%s%s%s", arg_dry_run ? "Would run" : "Running", kernel, options, initrd ? " --initrd \"" : NULL, strempty(initrd), i`
  - `execv` (function, line 107) `execv(args[0], (char * const *) args);`
  - `_exit` (function, line 108) `_exit(EXIT_FAILURE);`
  - `assert` (function, line 134) `assert(argv);`
  - `sd_notify` (function, line 168) `* our supervisor via sd_notify() too. */ r = update_reboot_parameter_and_warn(arg_reboot_argument, /* keep= */ false);`
  - `logind_reboot` (function, line 243) `case ACTION_SLEEP: return logind_reboot(a);`
- Depends on: `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bootspec.h`, `src/shared/bus-locator.h`, `src/shared/reboot-util.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl-start-special.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-start-special.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_start_special` (function, line 5) `int verb_start_special(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_start_system_special` (function, line 7) `int verb_start_system_special(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`

## src/systemctl/systemctl-start-unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_to_method` (function, line 41) `static const char* verb_to_method(const char *verb)`
  - `verb_to_job_type` (function, line 51) `static const char* verb_to_job_type(const char *verb)`
  - `start_unit_one` (function, line 61) `static int start_unit_one(
                sd_bus *bus,
                const char *method,    /*...`
  - `enqueue_marked_jobs` (function, line 194) `static int enqueue_marked_jobs(
                sd_bus *bus,
                BusWaitForJobs *w)`
  - `verb_to_action` (function, line 245) `enum action verb_to_action(const char *verb)`
  - `make_extra_args` (function, line 255) `static const char** make_extra_args(const char *extra_args[static 4])`
  - `verb_start` (function, line 291) `int verb_start(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 406) `STRV_FOREACH(name, names)`
  - `assert` (function, line 43) `assert(verb);`
  - `log_debug` (function, line 81) `log_debug("%s dbus call org.freedesktop.systemd1.Manager %s(%s, %s)", arg_dry_run ? "Would execute" : "Executing", method, name, mode);`
  - `log_notice` (function, line 108) `log_notice("--show-transaction not supported by this service manager, proceeding without.");`
  - `log_info` (function, line 116) `log_info("Enqueued anchor job %" PRIu32 " %s/%s.", id, u, jt);`
  - `log_debug_errno` (function, line 176) `log_debug_errno(r, "Failed to %s %s, ignoring: %s", job_type, name, bus_error_message(error, r));`
  - `log_error_errno` (function, line 180) `log_error_errno(r, "Failed to %s %s: %s", job_type, name, bus_error_message(error, r));`
  - `assert_not_reached` (function, line 283) `default: assert_not_reached();`
  - `ask_password_agent_open_maybe` (function, line 311) `ask_password_agent_open_maybe();`
  - `polkit_agent_open_maybe` (function, line 313) `polkit_agent_open_maybe();`
  - `log_warning` (function, line 379) `log_warning("Warning: %ssystemctl start called with a glob pattern.%s", ansi_highlight_red(), ansi_normal());`
  - `SET_FLAG` (function, line 425) `SET_FLAG(flags, BUS_WAIT_JOBS_LOG_ERROR, !arg_quiet);`
  - `unit` (function, line 433) `* another active unit (socket, path, timer) */ if (!arg_quiet && !arg_no_warn) STRV_FOREACH(unit, stopped_units) warn_triggering_units(bus, *unit, "Stopping", /* ignore_masked= */ true);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/pidref.h`, `src/basic/runtime-scope.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/bus-wait-for-units.h`, `src/shared/fork-notify.h`, `src/systemctl/systemctl-start-unit.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-start-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_metadata` (struct, line 8)
  - `verb_start` (function, line 5) `int verb_start(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_to_action` (function, line 15) `enum action verb_to_action(const char *verb);`
  - `action_table` (variable, line 13) `extern const struct action_metadata action_table[_ACTION_MAX];`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`

## src/systemctl/systemctl-switch-root.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `same_file_in_root` (function, line 21) `static int same_file_in_root(
                const char *root,
                const char *a,
  ...`
  - `verb_switch_root` (function, line 40) `int verb_switch_root(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `stat_inode_same` (function, line 37) `return stat_inode_same(&sta, &stb);`
  - `assert` (function, line 98) `assert(saved_argv);`
  - `log_error_errno` (function, line 117) `return log_error_errno(r, "Failed to switch root: %s", bus_error_message(&error, r));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-switch-root.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-switch-root.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_switch_root` (function, line 5) `int verb_switch_root(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-switch-root.c`

## src/systemctl/systemctl-trivial-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_trivial_method` (function, line 14) `int verb_trivial_method(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `polkit_agent_open_maybe` (function, line 27) `polkit_agent_open_maybe();`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemctl/systemctl-trivial-method.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`

## src/systemctl/systemctl-trivial-method.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_trivial_method` (function, line 5) `int verb_trivial_method(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-trivial-method.c`

## src/systemctl/systemctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UnitStateInfo` (struct, line 713)
  - `acquire_bus_full` (function, line 42) `int acquire_bus_full(BusFocus focus, bool graceful, sd_bus **ret)`
  - `release_busses` (function, line 74) `void release_busses(void)`
  - `ask_password_agent_open_maybe` (function, line 79) `void ask_password_agent_open_maybe(void)`
  - `polkit_agent_open_maybe` (function, line 91) `void polkit_agent_open_maybe(void)`
  - `translate_bus_error_to_exit_status` (function, line 100) `int translate_bus_error_to_exit_status(int r, const sd_bus_error *error)`
  - `get_state_one_unit` (function, line 128) `int get_state_one_unit(sd_bus *bus, const char *unit, UnitActiveState *ret_active_state)`
  - `get_sub_state_one_unit` (function, line 161) `int get_sub_state_one_unit(sd_bus *bus, const char *unit, char **ret_sub_state)`
  - `get_unit_list` (function, line 189) `int get_unit_list(
                sd_bus *bus,
                const char *machine,
            ...`
  - `expand_unit_names` (function, line 273) `int expand_unit_names(
                sd_bus *bus,
                char * const *names,
        ...`
  - `STRV_FOREACH` (function, line 286) `STRV_FOREACH(name, names)`
  - `get_active_triggering_units` (function, line 324) `int get_active_triggering_units(sd_bus *bus, const char *unit, bool ignore_masked, char ***ret)`
  - `STRV_FOREACH` (function, line 365) `STRV_FOREACH(i, triggered_by)`
  - `warn_triggering_units` (function, line 388) `void warn_triggering_units(sd_bus *bus, const char *unit, const char *operation, bool ignore_masked)`
  - `need_daemon_reload` (function, line 416) `int need_daemon_reload(sd_bus *bus, const char *unit)`
  - `warn_unit_file_changed` (function, line 449) `void warn_unit_file_changed(const char *unit)`
  - `unit_file_find_path` (function, line 460) `int unit_file_find_path(LookupPaths *lp, const char *unit_name, char **ret_unit_path)`
  - `STRV_FOREACH` (function, line 464) `STRV_FOREACH(p, lp->search_path)`
  - `unit_find_paths` (function, line 492) `int unit_find_paths(
                sd_bus *bus,
                const char *unit_name,
        ...`
  - `unit_find_template_path` (function, line 636) `static int unit_find_template_path(
                const char *unit_name,
                Lookup...`
  - `unit_is_masked` (function, line 680) `int unit_is_masked(sd_bus *bus, const char *unit)`
  - `unit_exists` (function, line 711) `int unit_exists(LookupPaths *lp, const char *unit)`
  - `append_unit_dependencies` (function, line 748) `int append_unit_dependencies(sd_bus *bus, char **names, char ***ret)`
  - `STRV_FOREACH` (function, line 754) `STRV_FOREACH(name, names)`
  - `maybe_extend_with_unit_dependencies` (function, line 771) `int maybe_extend_with_unit_dependencies(sd_bus *bus, char ***list)`
  - `unit_get_dependencies` (function, line 788) `int unit_get_dependencies(sd_bus *bus, const char *name, char ***ret)`
  - `unit_type_suffix` (function, line 850) `const char* unit_type_suffix(const char *unit)`
  - `output_show_unit` (function, line 860) `bool output_show_unit(const UnitInfo *u, char **patterns)`
  - `install_client_side` (function, line 890) `InstallClientSide install_client_side(void)`
  - `output_table` (function, line 913) `int output_table(Table *table)`
  - `show_preset_for_state` (function, line 928) `bool show_preset_for_state(UnitFileState state)`
  - `unit_file_flags_from_args` (function, line 937) `UnitFileFlags unit_file_flags_from_args(void)`
  - `mangle_names` (function, line 942) `int mangle_names(const char *operation, char * const *original_names, char ***ret)`
  - `STRV_FOREACH` (function, line 949) `STRV_FOREACH(name, original_names)`
  - `halt_now` (function, line 971) `int halt_now(enum action a)`
  - `get_unit_by_pid` (function, line 1010) `int get_unit_by_pid(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path)`
  - `get_unit_by_pidfd` (function, line 1058) `static int get_unit_by_pidfd(sd_bus *bus, const PidRef *pid, char **ret_unit, char **ret_path)`
  - `lookup_unit_by_pidref` (function, line 1109) `int lookup_unit_by_pidref(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path)`
  - `assert` (function, line 45) `assert(focus < _BUS_FOCUS_MAX);`
  - `FOREACH_ARRAY` (function, line 76) `FOREACH_ARRAY(w, buses, _BUS_FOCUS_MAX) *w = sd_bus_flush_close_unref(*w);`
  - `ask_password_agent_open_if_enabled` (function, line 88) `ask_password_agent_open_if_enabled(arg_transport, arg_ask_password);`
  - `log_debug_errno` (function, line 225) `log_debug_errno(r, "Failed to list units: %s Falling back to ListUnitsFiltered method.", bus_error_message(&error, r));`
  - `sd_bus_error_free` (function, line 227) `sd_bus_error_free(&error);`
  - `log_warning` (function, line 411) `log_warning("%s '%s', but its triggering units are still active:\n" "%s", operation, unit, joined);`
  - `reason` (function, line 517) `* some reason (the latter only applies if we are going through the service manager). As special * exception it won't log for these two error cases. */ assert(unit_name);`
  - `STR_IN_SET` (function, line 701) `return STR_IN_SET(state, "masked", "masked-runtime");`
  - `streq` (function, line 708) `return streq(load_state, "masked");`
  - `strv_free_and_replace` (function, line 785) `return strv_free_and_replace(*list, list_with_deps);`
  - `strv_uniq` (function, line 843) `strv_uniq(deps);`
  - `reboot_with_parameter` (function, line 999) `case ACTION_KEXEC: case ACTION_REBOOT: return reboot_with_parameter(REBOOT_FALLBACK | (arg_quiet ? 0 : REBOOT_LOG) | (arg_dry_run ? REBOOT_DRY_RUN : 0));`
  - `assert_not_reached` (function, line 1005) `default: assert_not_reached();`
  - `log_error_errno` (function, line 1023) `return log_error_errno(r, "Failed to get unit that PID " PID_FMT " belongs to: %s", pid > 0 ? pid : getpid_cached(), bus_error_message(&error, r));`
- Depends on: `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/format-util.h`, `src/basic/glob-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/ask-password-agent.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/dropin.h`, `src/shared/exit-status.h`, `src/shared/format-table.h`, `src/shared/install.h`, `src/shared/output-mode.h`, `src/shared/polkit-agent.h`, `src/shared/reboot-util.h`, `src/shared/unit-file.h`, `src/shared/verbs.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`

## src/systemctl/systemctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusFocus` (enum, line 29)
  - `InstallClientSide` (enum, line 72)
  - `acquire_bus` (function, line 36) `static inline int acquire_bus(BusFocus focus, sd_bus **ret)`
  - `acquire_bus_full` (function, line 34) `int acquire_bus_full(BusFocus focus, bool graceful, sd_bus **ret);`
  - `release_busses` (function, line 39) `void release_busses(void);`
  - `ask_password_agent_open_maybe` (function, line 40) `void ask_password_agent_open_maybe(void);`
  - `polkit_agent_open_maybe` (function, line 42) `void polkit_agent_open_maybe(void);`
  - `translate_bus_error_to_exit_status` (function, line 43) `int translate_bus_error_to_exit_status(int r, const sd_bus_error *error);`
  - `get_state_one_unit` (function, line 45) `int get_state_one_unit(sd_bus *bus, const char *unit, UnitActiveState *ret_active_state);`
  - `get_sub_state_one_unit` (function, line 47) `int get_sub_state_one_unit(sd_bus *bus, const char *unit, char **ret_sub_state);`
  - `get_unit_list` (function, line 48) `int get_unit_list(sd_bus *bus, const char *machine, char **patterns, UnitInfo **unit_infos, int c, sd_bus_message **ret_reply);`
  - `expand_unit_names` (function, line 49) `int expand_unit_names(sd_bus *bus, char * const *names, const char* suffix, char ***ret, bool *ret_expanded);`
  - `get_active_triggering_units` (function, line 50) `int get_active_triggering_units(sd_bus *bus, const char *unit, bool ignore_masked, char ***ret);`
  - `warn_triggering_units` (function, line 52) `void warn_triggering_units(sd_bus *bus, const char *unit, const char *operation, bool ignore_masked);`
  - `need_daemon_reload` (function, line 53) `int need_daemon_reload(sd_bus *bus, const char *unit);`
  - `warn_unit_file_changed` (function, line 55) `void warn_unit_file_changed(const char *unit);`
  - `append_unit_dependencies` (function, line 57) `int append_unit_dependencies(sd_bus *bus, char **names, char ***ret);`
  - `maybe_extend_with_unit_dependencies` (function, line 59) `int maybe_extend_with_unit_dependencies(sd_bus *bus, char ***list);`
  - `unit_file_find_path` (function, line 60) `int unit_file_find_path(LookupPaths *lp, const char *unit_name, char **ret_unit_path);`
  - `unit_find_paths` (function, line 62) `int unit_find_paths(sd_bus *bus, const char *unit_name, LookupPaths *lp, bool force_client_side, Hashmap **cached_id_map, Hashmap **cached_name_map, char **ret_fragment_path, char ***ret_dropin_paths)`
  - `unit_is_masked` (function, line 63) `int unit_is_masked(sd_bus *bus, const char *unit);`
  - `unit_exists` (function, line 65) `int unit_exists(LookupPaths *lp, const char *unit);`
  - `unit_get_dependencies` (function, line 66) `int unit_get_dependencies(sd_bus *bus, const char *name, char ***ret);`
  - `unit_type_suffix` (function, line 68) `const char* unit_type_suffix(const char *unit);`
  - `output_show_unit` (function, line 70) `bool output_show_unit(const UnitInfo *u, char **patterns);`
  - `install_client_side` (function, line 80) `InstallClientSide install_client_side(void);`
  - `output_table` (function, line 82) `int output_table(Table *table);`
  - `show_preset_for_state` (function, line 84) `bool show_preset_for_state(UnitFileState state);`
  - `mangle_names` (function, line 86) `int mangle_names(const char *operation, char * const *original_names, char ***ret);`
  - `unit_file_flags_from_args` (function, line 88) `UnitFileFlags unit_file_flags_from_args(void);`
  - `halt_now` (function, line 90) `int halt_now(enum action a);`
  - `get_unit_by_pid` (function, line 92) `int get_unit_by_pid(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path);`
  - `lookup_unit_by_pidref` (function, line 94) `int lookup_unit_by_pidref(sd_bus *bus, pid_t pid, char **ret_unit, char **ret_path);`
- Depends on: `src/systemctl/systemctl.h`
- Imported by: `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-trivial-method.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl-whoami.c`

## src/systemctl/systemctl-whoami.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_whoami` (function, line 13) `int verb_whoami(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 38) `STRV_FOREACH(pidstr, strv_skip(argv, 1))`
  - `puts` (function, line 34) `puts(unit);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/bus-util.h`, `src/systemctl/systemctl-util.h`, `src/systemctl/systemctl-whoami.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl-whoami.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_whoami` (function, line 5) `int verb_whoami(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-whoami.c`

## src/systemctl/systemctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `systemctl_help` (function, line 107) `static int systemctl_help(void)`
  - `help_types` (function, line 328) `static void help_types(void)`
  - `help_states` (function, line 335) `static void help_states(void)`
  - `systemctl_parse_argv` (function, line 393) `static int systemctl_parse_argv(int argc, char *argv[])`
  - `systemctl_dispatch_parse_argv` (function, line 1094) `int systemctl_dispatch_parse_argv(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 91) `STATIC_DESTRUCTOR_REGISTER(arg_types, strv_freep);`
  - `pager_open` (function, line 111) `pager_open(arg_pager_flags);`
  - `printf` (function, line 117) `printf("%1$s [OPTIONS...] COMMAND ...\n\n" "%5$sQuery or send control commands to the system manager.%6$s\n" "\n%3$sUnit Commands:%4$s\n" " list-units [PATTERN...] List units currently in memory\n" " `
  - `DUMP_STRING_TABLE` (function, line 332) `DUMP_STRING_TABLE(unit_type, UnitType, _UNIT_TYPE_MAX);`
  - `assert` (function, line 520) `assert(argc >= 0);`
  - `version` (function, line 533) `case ARG_VERSION: return version();`
  - `log_error` (function, line 569) `log_error("Unknown unit type or load state '%s'.", type);`
  - `log_info_errno` (function, line 571) `return log_info_errno(SYNTHETIC_ERRNO(EINVAL), "Use -t help to see a list of allowed values.");`
  - `SET_FLAG` (function, line 578) `SET_FLAG(arg_print_flags, BUS_PRINT_PROPERTY_ONLY_VALUE, true);`
  - `puts` (function, line 942) `puts("runtime\n" "state\n" "cache\n" "logs\n" "configuration\n" "fdstore\n" "all");`
  - `free_and_replace` (function, line 1036) `free_and_replace(arg_kill_subgroup, p);`
  - `log_notice` (function, line 1044) `log_notice("Hint: to specify units starting with a dash, use \"--\":\n" " %s [OPTIONS...] COMMAND -- -.%s ...", program_invocation_name, optarg ?: "mount");`
  - `assert_not_reached` (function, line 1051) `default: assert_not_reached();`
  - `halt_parse_argv` (function, line 1101) `return halt_parse_argv(argc, argv);`
  - `shutdown_parse_argv` (function, line 1113) `return shutdown_parse_argv(argc, argv);`
- Depends on: `src/basic/argv-util.h`, `src/basic/capsule-util.h`, `src/basic/extract-word.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/override/signal.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-util.h`, `src/shared/image-policy.h`, `src/shared/install.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemctl/systemctl-compat-halt.h`, `src/systemctl/systemctl-compat-shutdown.h`, `src/systemctl/systemctl-logind.h`, `src/systemctl/systemctl.h`

## src/systemctl/systemctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action` (enum, line 6)
  - `dependency` (enum, line 31)
  - `arg_job_mode` (function, line 99) `static inline const char* arg_job_mode(void)`
  - `systemctl_dispatch_parse_argv` (function, line 103) `int systemctl_dispatch_parse_argv(int argc, char *argv[]);`
  - `arg_types` (variable, line 38) `extern char **arg_types;`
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
