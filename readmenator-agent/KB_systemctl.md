# Subsystem: systemctl

## src/systemctl/fuzz-systemctl-parse-argv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 17) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/systemctl/systemctl-add-dependency.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_add_dependency` (function, line 19) `int verb_add_dependency(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-add-dependency.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-cancel-job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cancel` (function, line 14) `int verb_cancel(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 29) `STRV_FOREACH(name, strv_skip(argv, 1))`

## src/systemctl/systemctl-cancel-job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-clean-or-freeze.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_clean_or_freeze` (function, line 15) `int verb_clean_or_freeze(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 53) `STRV_FOREACH(name, names)`

## src/systemctl/systemctl-clean-or-freeze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-compat-halt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `halt_help` (function, line 18) `static int halt_help(void)`
  - `halt_parse_argv` (function, line 57) `int halt_parse_argv(int argc, char *argv[])`
  - `halt_main` (function, line 145) `int halt_main(void)`

## src/systemctl/systemctl-compat-halt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-compat-shutdown.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `shutdown_help` (function, line 15) `static int shutdown_help(void)`
  - `parse_shutdown_time_spec` (function, line 51) `static int parse_shutdown_time_spec(const char *t, usec_t *ret)`
  - `shutdown_parse_argv` (function, line 125) `int shutdown_parse_argv(int argc, char *argv[])`

## src/systemctl/systemctl-compat-shutdown.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-daemon-reload.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `daemon_reload` (function, line 13) `int daemon_reload(enum action action, bool graceful)`
  - `verb_daemon_reload` (function, line 64) `int verb_daemon_reload(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-daemon-reload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-edit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-enable.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-is-active.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-is-enabled.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_installation_targets_client_side` (function, line 16) `static int show_installation_targets_client_side(const char *name)`
  - `show_installation_targets` (function, line 40) `static int show_installation_targets(sd_bus *bus, const char *name)`
  - `verb_is_enabled` (function, line 67) `int verb_is_enabled(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 116) `STRV_FOREACH(name, names)`

## src/systemctl/systemctl-is-enabled.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-is-system-running.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_startup_finished` (function, line 17) `static int match_startup_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `verb_is_system_running` (function, line 27) `int verb_is_system_running(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-is-system-running.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-kill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_kill` (function, line 15) `int verb_kill(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 47) `STRV_FOREACH(name, names)`

## src/systemctl/systemctl-kill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-list-dependencies.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-list-jobs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-list-machines.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `machine_info` (struct, line 9)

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

## src/systemctl/systemctl-list-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-list-units.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketInfo` (struct, line 319)
  - `TimerInfo` (struct, line 616)
  - `AutomountInfo` (struct, line 818)
  - `PathInfo` (struct, line 1015)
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

## src/systemctl/systemctl-list-units.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-log-setting.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `give_log_control1_hint` (function, line 16) `static void give_log_control1_hint(const char *name)`
  - `verb_log_setting` (function, line 28) `int verb_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `service_name_to_dbus` (function, line 41) `static int service_name_to_dbus(sd_bus *bus, const char *name, char **ret_dbus_name)`
  - `verb_service_log_setting` (function, line 73) `int verb_service_log_setting(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-log-setting.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `systemctl_main` (function, line 49) `static int systemctl_main(int argc, char *argv[])`
  - `run` (function, line 146) `static int run(int argc, char *argv[])`

## src/systemctl/systemctl-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_bind` (function, line 16) `int verb_bind(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_mount_image` (function, line 50) `int verb_mount_image(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-preset-all.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_preset_all` (function, line 15) `int verb_preset_all(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-preset-all.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-reset-failed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_reset_failed` (function, line 12) `int verb_reset_failed(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 30) `STRV_FOREACH(name, names)`

## src/systemctl/systemctl-reset-failed.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 12) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-set-default.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-set-environment.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-set-property.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `set_property_one` (function, line 16) `static int set_property_one(sd_bus *bus, const char *name, char **properties)`
  - `verb_set_property` (function, line 53) `int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-set-property.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ExecStatusInfo` (struct, line 62)
  - `UnitCondition` (struct, line 154)
  - `QuotaInfo` (struct, line 164)
  - `UnitStatusInfo` (struct, line 181)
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

## src/systemctl/systemctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-start-special.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kexec_kernel` (function, line 24) `static int load_kexec_kernel(void)`
  - `set_exit_code` (function, line 113) `static int set_exit_code(uint8_t code)`
  - `verb_start_special` (function, line 129) `int verb_start_special(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `verb_start_system_special` (function, line 267) `int verb_start_system_special(int argc, char *argv[], uintptr_t data, void *userdata)`

## src/systemctl/systemctl-start-special.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-start-unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_metadata` (struct, line 8)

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

## src/systemctl/systemctl-switch-root.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/systemctl/systemctl-trivial-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_trivial_method` (function, line 14) `int verb_trivial_method(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/systemctl/systemctl-trivial-method.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `acquire_bus` (function, line 36) `static inline int acquire_bus(BusFocus focus, sd_bus **ret)`

## src/systemctl/systemctl-whoami.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_whoami` (function, line 13) `int verb_whoami(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 38) `STRV_FOREACH(pidstr, strv_skip(argv, 1))`

## src/systemctl/systemctl-whoami.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/systemctl/systemctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_job_mode` (function, line 99) `static inline const char* arg_job_mode(void)`
