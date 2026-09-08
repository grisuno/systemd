# Subsystem: login

## src/login/inhibit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibit` (function, line 47) `static int inhibit(sd_bus *bus, sd_bus_error *error)`
  - `print_inhibitors` (function, line 65) `static int print_inhibitors(sd_bus *bus)`
  - `STRV_FOREACH` (function, line 111) `STRV_FOREACH(op, what_filter)
                                if (!string_contains_word(what, ":"...`
  - `help` (function, line 170) `static int help(void)`
  - `parse_argv` (function, line 204) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 308) `static int run(int argc, char *argv[])`
  - `RET_NERRNO` (function, line 62) `return RET_NERRNO(fcntl(fd, F_DUPFD_CLOEXEC, 3));`
  - `pager_open` (function, line 73) `pager_open(arg_pager_flags);`
  - `printf` (function, line 164) `else printf("\n%zu inhibitors listed.\n", table_get_rows(table) - 1);`
  - `assert` (function, line 236) `assert(argc >= 0);`
  - `version` (function, line 249) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 294) `default: assert_not_reached();`
  - `log_setup` (function, line 312) `log_setup();`
  - `execvp` (function, line 367) `execvp(arguments[0], arguments);`
  - `log_open` (function, line 368) `log_open();`
  - `log_error_errno` (function, line 369) `log_error_errno(errno, "Failed to execute '%s': %m", arguments[0]);`
  - `_exit` (function, line 370) `_exit(EXIT_FAILURE);`
  - `pidref_wait_for_terminate_and_check` (function, line 372) `return pidref_wait_for_terminate_and_check(argv[optind], &pidref, WAIT_LOG_ABNORMAL);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 376) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`

## src/login/loginctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionStatusInfo` (struct, line 57)
  - `UserStatusInfo` (struct, line 80)
  - `SeatStatusInfo` (struct, line 91)
  - `uid` (type_alias, line 79) `typedef struct UserStatusInfo { uid_t uid;`
  - `user_status_info_done` (function, line 96) `static void user_status_info_done(UserStatusInfo *info)`
  - `seat_status_info_done` (function, line 102) `static void seat_status_info_done(SeatStatusInfo *info)`
  - `get_output_flags` (function, line 108) `static OutputFlags get_output_flags(void)`
  - `list_table_print` (function, line 115) `static int list_table_print(Table *table, const char *type)`
  - `list_sessions_table_add` (function, line 139) `static int list_sessions_table_add(Table *table, sd_bus_message *reply)`
  - `list_sessions_table_add_fallback` (function, line 198) `static int list_sessions_table_add_fallback(Table *table, sd_bus_message *reply, sd_bus *bus)`
  - `verb_list_sessions` (function, line 268) `static int verb_list_sessions(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_users` (function, line 310) `static int verb_list_users(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_seats` (function, line 386) `static int verb_list_seats(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_unit_cgroup` (function, line 430) `static int show_unit_cgroup(
                sd_bus *bus,
                const char *unit,
     ...`
  - `prop_map_first_of_struct` (function, line 469) `static int prop_map_first_of_struct(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_er...`
  - `prop_map_sessions_strv` (function, line 499) `static int prop_map_sessions_strv(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_erro...`
  - `mark_session` (function, line 521) `static int mark_session(char **sessions, const char *target_session)`
  - `STRV_FOREACH` (function, line 525) `STRV_FOREACH(i, sessions)
                if (streq(*i, target_session))`
  - `print_session_status_info` (function, line 539) `static int print_session_status_info(sd_bus *bus, const char *path)`
  - `print_user_status_info` (function, line 743) `static int print_user_status_info(sd_bus *bus, const char *path)`
  - `print_seat_status_info` (function, line 848) `static int print_seat_status_info(sd_bus *bus, const char *path)`
  - `print_property` (function, line 910) `static int print_property(const char *name, const char *expected_value, sd_bus_message *m, BusPri...`
  - `show_properties` (function, line 990) `static int show_properties(sd_bus *bus, const char *path)`
  - `get_bus_path_by_id` (function, line 1010) `static int get_bus_path_by_id(
                sd_bus *bus,
                const char *type,
   ...`
  - `verb_show_session` (function, line 1040) `static int verb_show_session(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_user` (function, line 1086) `static int verb_show_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_seat` (function, line 1137) `static int verb_show_seat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_activate` (function, line 1183) `static int verb_activate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_session` (function, line 1226) `static int verb_kill_session(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable_linger` (function, line 1252) `static int verb_enable_linger(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_terminate_user` (function, line 1300) `static int verb_terminate_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_user` (function, line 1330) `static int verb_kill_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_attach` (function, line 1368) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_flush_devices` (function, line 1392) `static int verb_flush_devices(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_sessions` (function, line 1408) `static int verb_lock_sessions(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_terminate_seat` (function, line 1429) `static int verb_terminate_seat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 1448) `static int help(void)`
  - `verb_help` (function, line 1521) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1525) `static int parse_argv(int argc, char *argv[])`
  - `loginctl_main` (function, line 1673) `static int loginctl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 1705) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 54) `STATIC_DESTRUCTOR_REGISTER(arg_property, strv_freep);`
  - `assert` (function, line 98) `assert(info);`
  - `strv_free` (function, line 99) `strv_free(info->sessions);`
  - `printf` (function, line 133) `else printf("\n%zu %s listed.\n", table_get_rows(table) - 1, type);`
  - `log_full_errno` (function, line 235) `log_full_errno(sd_bus_error_has_name(&e, SD_BUS_ERROR_UNKNOWN_OBJECT) ? LOG_DEBUG : LOG_WARNING, r, "Failed to get properties of session %s, ignoring: %s", id, bus_error_message(&e, r));`
  - `sd_bus_error_free` (function, line 282) `sd_bus_error_free(&error);`
  - `table_set_ersatz_string` (function, line 298) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `show_cgroup_and_extra` (function, line 462) `show_cgroup_and_extra(cgroup, prefix, c, &leader, leader > 0, get_output_flags());`
  - `log_error_errno` (function, line 465) `return log_error_errno(r, "Failed to dump process list: %s", bus_error_message(&error, r));`
  - `sd_bus_message_exit_container` (function, line 518) `return sd_bus_message_exit_container(m);`
  - `free_and_replace` (function, line 533) `return free_and_replace(*i, marked);`
  - `FORMAT_TIMESTAMP` (function, line 590) `FORMAT_TIMESTAMP(i.timestamp.realtime), FORMAT_TIMESTAMP_RELATIVE_MONOTONIC(i.timestamp.monotonic));`
  - `strempty` (function, line 614) `strempty(name), !isempty(name) ? ")" : "");`
  - `show_sysfs` (function, line 905) `show_sysfs(i.id, strrepa(" ", STRLEN("Sessions:")), c, get_output_flags());`
  - `bus_print_property_value` (function, line 933) `bus_print_property_value(name, expected_value, flags, s);`
  - `bus_print_property_valuef` (function, line 949) `bus_print_property_valuef(name, expected_value, flags, UID_FMT, uid);`
  - `strdup_to` (function, line 1037) `return strdup_to(ret, path);`
  - `pager_open` (function, line 1049) `pager_open(arg_pager_flags);`
  - `streq` (function, line 1199) `streq(argv[0], "lock-session") ? "Lock" : streq(argv[0], "unlock-session") ? "Unlock" : streq(argv[0], "terminate-session") ? "Terminate" : "Activate", &error, NULL, NULL);`
  - `version` (function, line 1568) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 1573) `SET_FLAG(arg_print_flags, BUS_PRINT_PROPERTY_ONLY_VALUE, true);`
  - `assert_not_reached` (function, line 1666) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 1702) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 1709) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1711) `log_setup();`
  - `journal_browse_prepare` (function, line 1716) `journal_browse_prepare();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1727) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/login/sysfs-show.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-util.h`, `src/shared/cgroup-show.h`, `src/shared/format-table.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## src/login/logind-action.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `handle_action_lookup` (function, line 133) `const HandleActionData* handle_action_lookup(HandleAction action)`
  - `handle_action_sleep_supported` (function, line 141) `static bool handle_action_sleep_supported(HandleAction action)`
  - `handle_action_get_enabled_sleep_actions` (function, line 157) `int handle_action_get_enabled_sleep_actions(HandleActionSleepMask mask, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 163) `FOREACH_ELEMENT(i, sleep_actions)
                if (BIT_SET(mask, *i))`
  - `handle_action_sleep_select` (function, line 174) `HandleAction handle_action_sleep_select(Manager *m)`
  - `FOREACH_ELEMENT` (function, line 177) `FOREACH_ELEMENT(i, sleep_actions)`
  - `handle_action_execute` (function, line 197) `static int handle_action_execute(
                Manager *m,
                HandleAction handle...`
  - `handle_action_sleep_execute` (function, line 267) `static int handle_action_sleep_execute(
                Manager *m,
                HandleAction ...`
  - `manager_handle_action_secure_attention_key` (function, line 305) `static int manager_handle_action_secure_attention_key(
                Manager *m,
              ...`
  - `manager_handle_action` (function, line 347) `int manager_handle_action(
                Manager *m,
                InhibitWhat inhibit_key,
 ...`
  - `config_parse_handle_action_sleep` (function, line 445) `int config_parse_handle_action_sleep(
                const char *unit,
                const cha...`
  - `STRV_FOREACH` (function, line 472) `STRV_FOREACH(action, actions)`
  - `assert` (function, line 143) `assert(HANDLE_ACTION_IS_SLEEP(action) && action != HANDLE_SLEEP);`
  - `log_full` (function, line 247) `log_full(is_edge ? LOG_ERR : LOG_DEBUG, "Refusing %s operation, %s is inhibited by UID "UID_FMT"/%s, PID "PID_FMT"/%s.", handle_action_to_string(handle), inhibit_what_to_string(inhibit_operation), off`
  - `log_info` (function, line 256) `log_info("%s", message_table[handle]);`
  - `log_notice` (function, line 293) `log_notice("Requested %s operation is not supported, using regular suspend instead.", handle_action_to_string(handle));`
  - `log_struct` (function, line 330) `log_struct(LOG_INFO, LOG_MESSAGE("Secure Attention Key sequence pressed on seat %s", seat), LOG_MESSAGE_ID(SD_MESSAGE_SECURE_ATTENTION_KEY_PRESS_STR), LOG_ITEM("SEAT_ID=%s", seat));`
  - `log_debug` (function, line 361) `log_debug("Handling of %s (%s) is disabled, taking no action.", inhibit_key == 0 ? "idle timeout" : inhibit_what_to_string(inhibit_key), is_edge ? "edge" : "level");`
  - `session_send_lock_all` (function, line 392) `session_send_lock_all(m, true);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 421) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(handle_action_verb, HandleAction);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 442) `DEFINE_STRING_TABLE_LOOKUP(handle_action, HandleAction);`
  - `log_syntax` (function, line 478) `log_syntax(unit, LOG_WARNING, filename, line, a, "Failed to parse SleepOperation '%s', ignoring: %m", *action);`
  - `SET_BIT` (function, line 488) `SET_BIT(*mask, a);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/extract-word.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/process-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/login/logind-action.h`, `src/login/logind-dbus.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-session-dbus.h`, `src/login/logind.h`, `src/shared/bus-unit-util.h`, `src/shared/conf-parser.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-messages.h`

## src/login/logind-action.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HandleActionData` (struct, line 56)
  - `HandleAction` (enum, line 8)
  - `HandleActionSleepMask` (enum, line 35)
  - `handle` (type_alias, line 55) `typedef struct HandleActionData { HandleAction handle;`
  - `handle_action_valid` (function, line 43) `static inline bool handle_action_valid(HandleAction a)`
  - `HANDLE_ACTION_IS_SHUTDOWN` (function, line 47) `static inline bool HANDLE_ACTION_IS_SHUTDOWN(HandleAction a)`
  - `HANDLE_ACTION_IS_SLEEP` (function, line 51) `static inline bool HANDLE_ACTION_IS_SLEEP(HandleAction a)`
  - `handle_action_get_enabled_sleep_actions` (function, line 68) `int handle_action_get_enabled_sleep_actions(HandleActionSleepMask mask, char ***ret);`
  - `handle_action_sleep_select` (function, line 70) `HandleAction handle_action_sleep_select(Manager *m);`
  - `manager_handle_action` (function, line 71) `int manager_handle_action( Manager *m, InhibitWhat inhibit_key, HandleAction action, bool ignore_inhibited, bool is_edge, const char *action_seat);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 79) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(handle_action_verb, HandleAction);`
  - `handle_action_lookup` (function, line 82) `const HandleActionData* handle_action_lookup(HandleAction action);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 84) `CONFIG_PARSER_PROTOTYPE(config_parse_handle_action);`
  - `HANDLE_ACTION_SLEEP_MASK_DEFAULT` (macro, line 41) `#define HANDLE_ACTION_SLEEP_MASK_DEFAULT`
- Depends on: `src/login/logind-forward.h`, `src/login/logind-inhibit.h`, `src/shared/sleep-config.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind.h`, `src/login/test-login-tables.c`

## src/login/logind-brightness.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BrightnessWriter` (struct, line 40)
  - `brightness_writer_free` (function, line 54) `static BrightnessWriter* brightness_writer_free(BrightnessWriter *w)`
  - `brightness_writer_reply` (function, line 82) `static void brightness_writer_reply(BrightnessWriter *w, int error)`
  - `on_brightness_writer_exit` (function, line 105) `static int on_brightness_writer_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `brightness_writer_fork` (function, line 136) `static int brightness_writer_fork(BrightnessWriter *w)`
  - `set_add_message` (function, line 178) `static int set_add_message(Set **set, sd_bus_message *message)`
  - `manager_write_brightness` (function, line 197) `int manager_write_brightness(
                Manager *m,
                sd_device *device,
    ...`
  - `sd_device_unref` (function, line 61) `sd_device_unref(w->device);`
  - `free` (function, line 63) `free(w->path);`
  - `set_free` (function, line 64) `set_free(w->current_messages);`
  - `mfree` (function, line 69) `return mfree(w);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 72) `DEFINE_TRIVIAL_CLEANUP_FUNC(BrightnessWriter*, brightness_writer_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 74) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( brightness_writer_hash_ops, char, string_hash_func, string_compare_func, BrightnessWriter, brightness_writer_free);`
  - `assert` (function, line 85) `assert(w);`
  - `xsprintf` (function, line 155) `xsprintf(brs, "%" PRIu32, w->brightness);`
  - `log_device_error_errno` (function, line 159) `log_device_error_errno(w->device, r, "Failed to write brightness to device: %m");`
  - `_exit` (function, line 160) `_exit(EXIT_FAILURE);`
  - `pidref_done` (function, line 173) `pidref_done(&pidref);`
  - `TAKE_PTR` (function, line 261) `TAKE_PTR(w);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hash-funcs.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind-brightness.h`, `src/login/logind.h`, `src/shared/bus-message-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`

## src/login/logind-brightness.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_write_brightness` (function, line 5) `int manager_write_brightness(Manager *m, sd_device *device, uint32_t brightness, sd_bus_message *message);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-brightness.c`, `src/login/logind-session-dbus.c`

## src/login/logind-button.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bitset_get` (function, line 55) `static bool bitset_get(const unsigned long *bits, unsigned i)`
  - `bitset_put` (function, line 59) `static void bitset_put(unsigned long *bits, unsigned i)`
  - `button_new` (function, line 63) `Button* button_new(Manager *m, const char *name)`
  - `button_free` (function, line 90) `Button *button_free(Button *b)`
  - `button_set_seat` (function, line 107) `int button_set_seat(Button *b, const char *sn)`
  - `button_get_keycode_modifier_mask` (function, line 113) `static ButtonModifierMask button_get_keycode_modifier_mask(int keycode)`
  - `button_lid_switch_handle_action` (function, line 124) `static void button_lid_switch_handle_action(Manager *manager, bool is_edge, const char* seat)`
  - `button_recheck` (function, line 141) `static int button_recheck(sd_event_source *e, void *userdata)`
  - `button_install_check_event_source` (function, line 150) `static int button_install_check_event_source(Button *b)`
  - `long_press_of_power_key_handler` (function, line 166) `static int long_press_of_power_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_reboot_key_handler` (function, line 182) `static int long_press_of_reboot_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_suspend_key_handler` (function, line 198) `static int long_press_of_suspend_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_hibernate_key_handler` (function, line 214) `static int long_press_of_hibernate_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `start_long_press` (function, line 230) `static void start_long_press(Button *b, sd_event_source **e, sd_event_time_handler_t callback)`
  - `button_dispatch` (function, line 251) `static int button_dispatch(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `button_suitable` (function, line 451) `static int button_suitable(int fd)`
  - `button_initialize_modifier_mask` (function, line 495) `static int button_initialize_modifier_mask(Button *b)`
  - `button_set_mask` (function, line 512) `static int button_set_mask(const char *name, int fd)`
  - `FOREACH_ELEMENT` (function, line 536) `FOREACH_ELEMENT(key, keys_interested)`
  - `button_open` (function, line 566) `int button_open(Button *b)`
  - `button_check_switches` (function, line 609) `int button_check_switches(Button *b)`
  - `assert` (function, line 66) `assert(m);`
  - `free` (function, line 79) `free(b->name);`
  - `mfree` (function, line 80) `return mfree(b);`
  - `hashmap_remove` (function, line 94) `hashmap_remove(b->manager->buttons, b->name);`
  - `sd_event_source_unref` (function, line 96) `sd_event_source_unref(b->io_event_source);`
  - `asynchronous_close` (function, line 99) `asynchronous_close(b->fd);`
  - `free_and_strdup` (function, line 110) `return free_and_strdup(&b->seat, sn);`
  - `manager_handle_action` (function, line 138) `manager_handle_action(manager, INHIBIT_HANDLE_LID_SWITCH, handle_action, manager->lid_switch_ignore_inhibited, is_edge, seat);`
  - `sd_event_source_set_priority` (function, line 163) `return sd_event_source_set_priority(b->check_event_source, SD_EVENT_PRIORITY_IDLE+1);`
  - `log_struct` (function, line 174) `log_struct(LOG_INFO, LOG_MESSAGE("Power key pressed long."), LOG_MESSAGE_ID(SD_MESSAGE_POWER_KEY_LONG_PRESS_STR));`
  - `log_debug` (function, line 273) `log_debug("Power key pressed. Further action depends on the key press duration.");`
  - `manager_send_changed` (function, line 419) `manager_send_changed(b->manager, "LidClosed");`
  - `log_info` (function, line 601) `log_info("Watching system buttons on %s (%s)", p, name);`
  - `_KEY_MAX_INTERESTED` (macro, line 22) `#define _KEY_MAX_INTERESTED`
  - `ULONG_BITS` (macro, line 51) `#define ULONG_BITS`
  - `LONG_PRESS_DURATION` (macro, line 53) `#define LONG_PRESS_DURATION`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/input.h`, `src/login/logind-button.h`, `src/login/logind-dbus.h`, `src/login/logind.h`, `src/shared/async.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/login/logind-button.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Button` (struct, line 20)
  - `ButtonModifierMask` (enum, line 6)
  - `button_new` (function, line 35) `Button* button_new(Manager *m, const char *name);`
  - `button_free` (function, line 37) `Button *button_free(Button *b);`
  - `button_open` (function, line 38) `int button_open(Button *b);`
  - `button_set_seat` (function, line 39) `int button_set_seat(Button *b, const char *sn);`
  - `button_check_switches` (function, line 40) `int button_check_switches(Button *b);`
  - `BUTTON_MODIFIER_HAS_SHIFT` (macro, line 15) `#define BUTTON_MODIFIER_HAS_SHIFT(modifier)`
  - `BUTTON_MODIFIER_HAS_CTRL` (macro, line 17) `#define BUTTON_MODIFIER_HAS_CTRL(modifier)`
  - `BUTTON_MODIFIER_HAS_ALT` (macro, line 18) `#define BUTTON_MODIFIER_HAS_ALT(modifier)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind.c`

## src/login/logind-core.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_reset_config` (function, line 36) `void manager_reset_config(Manager *m)`
  - `manager_parse_config_file` (function, line 88) `int manager_parse_config_file(Manager *m)`
  - `manager_add_device` (function, line 99) `int manager_add_device(Manager *m, const char *sysfs, bool master, Device **ret_device)`
  - `manager_add_seat` (function, line 121) `int manager_add_seat(Manager *m, const char *id, Seat **ret_seat)`
  - `manager_add_session` (function, line 141) `int manager_add_session(Manager *m, const char *id, Session **ret_session)`
  - `manager_add_user` (function, line 161) `int manager_add_user(
                Manager *m,
                UserRecord *ur,
               ...`
  - `manager_add_user_by_name` (function, line 185) `int manager_add_user_by_name(
                Manager *m,
                const char *name,
     ...`
  - `manager_add_user_by_uid` (function, line 206) `int manager_add_user_by_uid(
                Manager *m,
                uid_t uid,
             ...`
  - `manager_add_inhibitor` (function, line 224) `int manager_add_inhibitor(Manager *m, const char* id, Inhibitor **ret)`
  - `manager_add_button` (function, line 244) `int manager_add_button(Manager *m, const char *name, Button **ret_button)`
  - `manager_process_seat_device` (function, line 266) `int manager_process_seat_device(Manager *m, sd_device *d)`
  - `manager_process_button_device` (function, line 333) `int manager_process_button_device(Manager *m, sd_device *d, Button **ret_button)`
  - `manager_get_session_by_pidref` (function, line 382) `int manager_get_session_by_pidref(Manager *m, const PidRef *pid, Session **ret)`
  - `manager_get_session_by_leader` (function, line 406) `int manager_get_session_by_leader(Manager *m, const PidRef *pid, Session **ret)`
  - `manager_get_user_by_pid` (function, line 428) `int manager_get_user_by_pid(Manager *m, pid_t pid, User **ret)`
  - `manager_get_idle_hint` (function, line 448) `int manager_get_idle_hint(Manager *m, dual_timestamp *t)`
  - `HASHMAP_FOREACH` (function, line 461) `HASHMAP_FOREACH(s, m->sessions)`
  - `manager_shall_kill` (function, line 493) `bool manager_shall_kill(Manager *m, const char *user)`
  - `config_parse_n_autovts` (function, line 509) `int config_parse_n_autovts(
                const char *unit,
                const char *filenam...`
  - `vt_is_busy` (function, line 546) `static int vt_is_busy(unsigned vtnr)`
  - `manager_spawn_autovt` (function, line 574) `int manager_spawn_autovt(Manager *m, unsigned vtnr)`
  - `manager_is_lid_closed` (function, line 606) `bool manager_is_lid_closed(Manager *m)`
  - `manager_is_docked` (function, line 616) `static bool manager_is_docked(Manager *m)`
  - `manager_count_external_displays` (function, line 626) `static int manager_count_external_displays(Manager *m)`
  - `FOREACH_DEVICE` (function, line 642) `FOREACH_DEVICE(e, d)`
  - `manager_is_docked_or_external_displays` (function, line 699) `bool manager_is_docked_or_external_displays(Manager *m)`
  - `manager_is_on_external_power` (function, line 721) `bool manager_is_on_external_power(void)`
  - `manager_all_buttons_ignored` (function, line 733) `bool manager_all_buttons_ignored(Manager *m)`
  - `manager_read_efi_boot_loader_entries` (function, line 764) `int manager_read_efi_boot_loader_entries(Manager *m)`
  - `assert` (function, line 38) `assert(m);`
  - `config_parse_standard_file_with_dropins` (function, line 91) `return config_parse_standard_file_with_dropins( "systemd/logind.conf", "Login\0", config_item_perf_lookup, logind_gperf_lookup, CONFIG_PARSE_WARN, /* userdata= */ m);`
  - `seat_add_to_gc_queue` (function, line 284) `seat_add_to_gc_queue(device->seat);`
  - `device_free` (function, line 286) `device_free(device);`
  - `log_device_warning` (function, line 298) `log_device_warning(d, "Device with invalid seat name %s found, ignoring.", sn);`
  - `device_attach` (function, line 326) `device_attach(device, seat);`
  - `seat_start` (function, line 328) `seat_start(seat);`
  - `button_set_seat` (function, line 361) `button_set_seat(b, sn);`
  - `button_free` (function, line 373) `unwatch: button_free(b);`
  - `log_syntax` (function, line 532) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse number of autovts, ignoring: %s", rvalue);`
  - `xsprintf` (function, line 598) `xsprintf(name, "autovt@tty%u.service", vtnr);`
  - `item` (function, line 664) `* separated item (the first is the card name, the last the connector number). We implement a * deny list of external displays here, rather than an allow list of internal ones, to ensure * we don't blo`
  - `log_debug` (function, line 705) `log_debug("System is docked.");`
  - `log_debug_errno` (function, line 776) `log_debug_errno(r, "Boot loader reported no entries.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-button.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/battery-util.h`, `src/shared/bus-locator.h`, `src/shared/conf-parser.h`, `src/shared/efi-loader.h`, `src/shared/udev-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_sender_session` (function, line 82) `static int get_sender_session(
                Manager *m,
                sd_bus_message *messag...`
  - `manager_get_session_from_creds` (function, line 139) `int manager_get_session_from_creds(
                Manager *m,
                sd_bus_message *m...`
  - `get_sender_user` (function, line 164) `static int get_sender_user(Manager *m, sd_bus_message *message, sd_bus_error *error, User **ret)`
  - `manager_get_user_from_creds` (function, line 192) `int manager_get_user_from_creds(Manager *m, sd_bus_message *message, uid_t uid, sd_bus_error *err...`
  - `manager_get_seat_from_creds` (function, line 210) `int manager_get_seat_from_creds(
                Manager *m,
                sd_bus_message *mess...`
  - `return_test_polkit` (function, line 244) `static int return_test_polkit(
                sd_bus_message *message,
                const cha...`
  - `property_get_idle_hint` (function, line 269) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 286) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_inhibited` (function, line 306) `static int property_get_inhibited(
                sd_bus *bus,
                const char *path,...`
  - `property_get_preparing` (function, line 333) `static int property_get_preparing(
                sd_bus *bus,
                const char *path,...`
  - `property_get_preparing_shutdown_with_metadata` (function, line 358) `static int property_get_preparing_shutdown_with_metadata(
                sd_bus *bus,
          ...`
  - `property_get_sleep_operations` (function, line 387) `static int property_get_sleep_operations(
                sd_bus *bus,
                const char...`
  - `property_get_scheduled_shutdown` (function, line 410) `static int property_get_scheduled_shutdown(
                sd_bus *bus,
                const ch...`
  - `property_get_maintenance_time` (function, line 452) `static int property_get_maintenance_time(
                sd_bus *bus,
                const char...`
  - `method_get_session` (function, line 484) `static int method_get_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_session_by_pid` (function, line 512) `static int method_get_session_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_user` (function, line 549) `static int method_get_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_user_by_pid` (function, line 573) `static int method_get_user_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_seat` (function, line 611) `static int method_get_seat(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_sessions` (function, line 635) `static int method_list_sessions(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 651) `HASHMAP_FOREACH(session, m->sessions)`
  - `method_list_sessions_ex` (function, line 675) `static int method_list_sessions_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 692) `HASHMAP_FOREACH(s, m->sessions)`
  - `method_list_users` (function, line 729) `static int method_list_users(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 745) `HASHMAP_FOREACH(user, m->users)`
  - `method_list_seats` (function, line 767) `static int method_list_seats(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 783) `HASHMAP_FOREACH(seat, m->seats)`
  - `method_list_inhibitors` (function, line 802) `static int method_list_inhibitors(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 818) `HASHMAP_FOREACH(inhibitor, m->inhibitors)`
  - `manager_choose_session_id` (function, line 838) `static int manager_choose_session_id(
                Manager *m,
                const PidRef *l...`
  - `manager_create_session` (function, line 885) `int manager_create_session(
                Manager *m,
                uid_t uid,
              ...`
  - `manager_create_session_by_bus` (function, line 1079) `static int manager_create_session_by_bus(
                Manager *m,
                sd_bus_mess...`
  - `method_create_session` (function, line 1275) `static int method_create_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_create_session_pidfd` (function, line 1327) `static int method_create_session_pidfd(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_session` (function, line 1375) `static int method_release_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session` (function, line 1406) `static int method_activate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session_on_seat` (function, line 1427) `static int method_activate_session_on_seat(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `method_lock_session` (function, line 1467) `static int method_lock_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_lock_sessions` (function, line 1486) `static int method_lock_sessions(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_session` (function, line 1510) `static int method_kill_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_user` (function, line 1529) `static int method_kill_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_session` (function, line 1548) `static int method_terminate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_user` (function, line 1567) `static int method_terminate_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_seat` (function, line 1586) `static int method_terminate_seat(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_user_linger` (function, line 1605) `static int method_set_user_linger(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `trigger_device` (function, line 1701) `static int trigger_device(Manager *m, sd_device *parent)`
  - `FOREACH_DEVICE` (function, line 1721) `FOREACH_DEVICE(e, d)`
  - `attach_device` (function, line 1730) `static int attach_device(Manager *m, const char *seat, const char *sysfs, sd_bus_error *error)`
  - `flush_devices` (function, line 1763) `static int flush_devices(Manager *m)`
  - `FOREACH_DIRENT_ALL` (function, line 1774) `FOREACH_DIRENT_ALL(de, d, break)`
  - `method_attach_device` (function, line 1790) `static int method_attach_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_flush_devices` (function, line 1838) `static int method_flush_devices(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `have_multiple_sessions` (function, line 1868) `static int have_multiple_sessions(
                Manager *m,
                uid_t uid)`
  - `bus_manager_log_shutdown` (function, line 1886) `static int bus_manager_log_shutdown(
                Manager *m,
                const HandleActi...`
  - `lid_switch_ignore_handler` (function, line 1905) `static int lid_switch_ignore_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `manager_set_lid_switch_ignore` (function, line 1914) `int manager_set_lid_switch_ignore(Manager *m, usec_t until)`
  - `send_prepare_for` (function, line 1949) `static int send_prepare_for(Manager *m, const HandleActionData *a, bool _active)`
  - `strdup_job` (function, line 1993) `static int strdup_job(sd_bus_message *reply, char **ret)`
  - `execute_shutdown_or_sleep` (function, line 2013) `static int execute_shutdown_or_sleep(
                Manager *m,
                const HandleAct...`
  - `manager_dispatch_delayed` (function, line 2059) `int manager_dispatch_delayed(Manager *manager, bool timeout)`
  - `manager_inhibit_timeout_handler` (function, line 2100) `static int manager_inhibit_timeout_handler(
                        sd_event_source *s,
         ...`
  - `delay_shutdown_or_sleep` (function, line 2112) `static int delay_shutdown_or_sleep(
                Manager *m,
                const HandleActio...`
  - `cancel_delayed_action` (function, line 2134) `static void cancel_delayed_action(Manager *m)`
  - `bus_manager_shutdown_or_sleep_now_or_later` (function, line 2149) `int bus_manager_shutdown_or_sleep_now_or_later(
                Manager *m,
                const...`
  - `verify_shutdown_creds` (function, line 2191) `static int verify_shutdown_creds(
                Manager *m,
                sd_bus_message *mes...`
  - `setup_wall_message_timer` (function, line 2306) `static int setup_wall_message_timer(Manager *m, sd_bus_message* message)`
  - `method_do_shutdown_or_sleep` (function, line 2329) `static int method_do_shutdown_or_sleep(
                Manager *m,
                sd_bus_messag...`
  - `method_poweroff` (function, line 2470) `static int method_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_reboot` (function, line 2480) `static int method_reboot(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_halt` (function, line 2490) `static int method_halt(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_suspend` (function, line 2500) `static int method_suspend(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_hibernate` (function, line 2510) `static int method_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_hybrid_sleep` (function, line 2520) `static int method_hybrid_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_suspend_then_hibernate` (function, line 2530) `static int method_suspend_then_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_sleep` (function, line 2540) `static int method_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `nologin_timeout_handler` (function, line 2550) `static int nologin_timeout_handler(
                        sd_event_source *s,
                 ...`
  - `nologin_timeout_usec` (function, line 2565) `static usec_t nologin_timeout_usec(usec_t elapse)`
  - `reset_scheduled_shutdown` (function, line 2570) `static void reset_scheduled_shutdown(Manager *m)`
  - `update_schedule_file` (function, line 2593) `static int update_schedule_file(Manager *m)`
  - `manager_scheduled_shutdown_handler` (function, line 2643) `static int manager_scheduled_shutdown_handler(
                        sd_event_source *s,
      ...`
  - `manager_setup_shutdown_timers` (function, line 2689) `static int manager_setup_shutdown_timers(Manager* m)`
  - `manager_load_scheduled_shutdown` (function, line 2719) `void manager_load_scheduled_shutdown(Manager *m)`
  - `method_schedule_shutdown` (function, line 2794) `static int method_schedule_shutdown(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_cancel_scheduled_shutdown` (function, line 2864) `static int method_cancel_scheduled_shutdown(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_can_shutdown_or_sleep` (function, line 2920) `static int method_can_shutdown_or_sleep(
                Manager *m,
                sd_bus_messa...`
  - `method_can_poweroff` (function, line 3055) `static int method_can_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_reboot` (function, line 3061) `static int method_can_reboot(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_halt` (function, line 3067) `static int method_can_halt(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_suspend` (function, line 3073) `static int method_can_suspend(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_hibernate` (function, line 3079) `static int method_can_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_hybrid_sleep` (function, line 3085) `static int method_can_hybrid_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_suspend_then_hibernate` (function, line 3091) `static int method_can_suspend_then_hibernate(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_can_sleep` (function, line 3097) `static int method_can_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `property_get_reboot_parameter` (function, line 3103) `static int property_get_reboot_parameter(
                sd_bus *bus,
                const char...`
  - `method_set_reboot_parameter` (function, line 3125) `static int method_set_reboot_parameter(
                sd_bus_message *message,
                ...`
  - `method_can_reboot_parameter` (function, line 3168) `static int method_can_reboot_parameter(
                sd_bus_message *message,
                ...`
  - `property_get_reboot_to_firmware_setup` (function, line 3192) `static int property_get_reboot_to_firmware_setup(
                sd_bus *bus,
                co...`
  - `method_set_reboot_to_firmware_setup` (function, line 3228) `static int method_set_reboot_to_firmware_setup(
                sd_bus_message *message,
        ...`
  - `method_can_reboot_to_firmware_setup` (function, line 3295) `static int method_can_reboot_to_firmware_setup(
                sd_bus_message *message,
        ...`
  - `property_get_reboot_to_boot_loader_menu` (function, line 3334) `static int property_get_reboot_to_boot_loader_menu(
                sd_bus *bus,
                ...`
  - `method_set_reboot_to_boot_loader_menu` (function, line 3386) `static int method_set_reboot_to_boot_loader_menu(
                sd_bus_message *message,
      ...`
  - `method_can_reboot_to_boot_loader_menu` (function, line 3465) `static int method_can_reboot_to_boot_loader_menu(
                sd_bus_message *message,
      ...`
  - `property_get_reboot_to_boot_loader_entry` (function, line 3504) `static int property_get_reboot_to_boot_loader_entry(
                sd_bus *bus,
               ...`
  - `boot_loader_entry_exists` (function, line 3551) `static int boot_loader_entry_exists(Manager *m, const char *id)`
  - `method_set_reboot_to_boot_loader_entry` (function, line 3569) `static int method_set_reboot_to_boot_loader_entry(
                sd_bus_message *message,
     ...`
  - `method_can_reboot_to_boot_loader_entry` (function, line 3654) `static int method_can_reboot_to_boot_loader_entry(
                sd_bus_message *message,
     ...`
  - `property_get_boot_loader_entries` (function, line 3693) `static int property_get_boot_loader_entries(
                sd_bus *bus,
                const c...`
  - `method_set_wall_message` (function, line 3733) `static int method_set_wall_message(
                sd_bus_message *message,
                void...`
  - `method_inhibit` (function, line 3781) `static int method_inhibit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `BIT_FOREACH` (function, line 3823) `BIT_FOREACH(i, w)`
  - `session_jobs_reply` (function, line 4363) `static void session_jobs_reply(Session *s, uint32_t jid, const char *unit, const char *result)`
  - `match_job_removed` (function, line 4385) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `FOREACH_ARGUMENT` (function, line 4433) `FOREACH_ARGUMENT(user_job, &user->runtime_dir_job, &user->service_manager_job)
                  ...`
  - `match_unit_removed` (function, line 4451) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_properties_changed` (function, line 4477) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_reloading` (function, line 4510) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_send_changed_strv` (function, line 4535) `int manager_send_changed_strv(Manager *manager, char **properties)`
  - `manager_start_scope` (function, line 4545) `int manager_start_scope(
                Manager *manager,
                const char *scope,
   ...`
  - `STRV_FOREACH` (function, line 4593) `STRV_FOREACH(i, requires)`
  - `STRV_FOREACH` (function, line 4603) `STRV_FOREACH(i, wants)`
  - `STRV_FOREACH` (function, line 4613) `STRV_FOREACH(i, extra_after)`
  - `manager_start_unit` (function, line 4688) `int manager_start_unit(Manager *manager, const char *unit, sd_bus_error *error, char **ret_job)`
  - `manager_stop_unit` (function, line 4709) `int manager_stop_unit(
                Manager *manager,
                const char *unit,
      ...`
  - `manager_abandon_scope` (function, line 4748) `int manager_abandon_scope(Manager *manager, const char *scope, sd_bus_error *ret_error)`
  - `manager_kill_unit` (function, line 4782) `int manager_kill_unit(Manager *manager, const char *unit, KillWhom whom, int signo, sd_bus_error ...`
  - `manager_unit_is_active` (function, line 4799) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *ret_error)`
  - `manager_job_is_active` (function, line 4845) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *ret_error)`
  - `assert` (function, line 94) `assert(m);`
  - `sd_bus_reply_method_return` (function, line 266) `return sd_bus_reply_method_return(message, "s", result);`
  - `sd_bus_message_append` (function, line 283) `return sd_bus_message_append(reply, "b", manager_get_idle_hint(m, NULL) > 0);`
  - `manager_get_idle_hint` (function, line 301) `manager_get_idle_hint(m, &t);`
  - `assert_not_reached` (function, line 328) `else assert_not_reached();`
  - `handle_action_to_string` (function, line 385) `handle_action_to_string(m->delayed_action->handle));`
  - `sd_bus_message_append_strv` (function, line 407) `return sd_bus_message_append_strv(reply, actions);`
  - `sd_bus_message_close_container` (function, line 449) `return sd_bus_message_close_container(reply);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 477) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_handle_action, handle_action, HandleAction);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 479) `static BUS_DEFINE_PROPERTY_GET(property_get_docked, "b", Manager, manager_is_docked_or_external_displays);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 481) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_on_external_power, "b", manager_is_on_external_power());`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 483) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_hashmap_size, "t", Hashmap *, (uint64_t) hashmap_size);`
  - `assert_cc` (function, line 520) `assert_cc(sizeof(pid_t) == sizeof(uint32_t));`
  - `sd_bus_message_send` (function, line 672) `return sd_bus_message_send(reply);`
  - `session_class_to_string` (function, line 714) `session_class_to_string(s->class), s->tty, idle, idle_ts.monotonic, path);`
  - `strempty` (function, line 822) `strempty(inhibit_what_to_string(inhibitor->what)), strempty(inhibitor->who), strempty(inhibitor->why), strempty(inhibit_mode_to_string(inhibitor->mode)), (uint32_t) inhibitor->uid, (uint32_t) inhibito`
  - `log_warning` (function, line 864) `log_warning("Existing logind session ID %s used by new audit session, ignoring.", id);`
  - `manager_reconnect_utmp` (function, line 969) `manager_reconnect_utmp(m);`
  - `session_set_user` (function, line 1000) `session_set_user(session, user);`
  - `bus_session_method_activate` (function, line 1424) `return bus_session_method_activate(message, session, error);`
  - `bus_session_method_lock` (function, line 1483) `return bus_session_method_lock(message, session, error);`
  - `bus_session_method_kill` (function, line 1526) `return bus_session_method_kill(message, session, error);`
  - `bus_user_method_kill` (function, line 1545) `return bus_user_method_kill(message, user, error);`
  - `bus_session_method_terminate` (function, line 1564) `return bus_session_method_terminate(message, session, error);`
  - `bus_user_method_terminate` (function, line 1583) `return bus_user_method_terminate(message, user, error);`
  - `bus_seat_method_terminate` (function, line 1602) `return bus_seat_method_terminate(message, seat, error);`
  - `user_add_to_gc_queue` (function, line 1680) `user_add_to_gc_queue(u);`
  - `sd_bus_error_setf` (function, line 1817) `return sd_bus_error_setf(error, SD_BUS_ERROR_INVALID_ARGS, "Seat name %s is not valid", seat);`
  - `log_struct` (function, line 1895) `return log_struct(LOG_NOTICE, LOG_ITEM("MESSAGE_ID=%s", a->message_id ?: SD_MESSAGE_SHUTDOWN_STR), LOG_MESSAGE("%s%s%s%s.", message, m->wall_message ? " (" : "", strempty(m->wall_message), m->wall_mes`
  - `RET_GATHER` (function, line 1990) `return RET_GATHER(k, r);`
  - `log_notice` (function, line 2083) `log_notice("Delay lock is active (UID "UID_FMT"/%s, PID "PID_FMT"/%s) but inhibitor timeout is reached.", offending->uid, strna(u), offending->pid.pid, strna(comm));`
  - `manager_is_inhibited` (function, line 2178) `manager_is_inhibited(m, a->inhibit_what, NULL, MANAGER_IS_INHIBITED_CHECK_DELAY, UID_INVALID, NULL);`
  - `bus_verify_polkit_async_full` (function, line 2298) `* error was deferred for a future call to bus_verify_polkit_async_full() * to catch. In any case, it also means that the payload guarded by * these polkit calls should never be executed, and hence we `
  - `assert_se` (function, line 2393) `assert_se(a = handle_action_lookup(selected));`
  - `sd_bus_error_set` (function, line 2421) `case SLEEP_RESUME_NOT_SUPPORTED: return sd_bus_error_set(error, BUS_ERROR_SLEEP_VERB_NOT_SUPPORTED, "Not running on EFI and resume= is not set, or noresume is set. No available method to resume from h`
  - `log_info` (function, line 2557) `log_info("Creating /run/nologin, blocking further logins...");`
  - `LESS_BY` (function, line 2568) `return LESS_BY(elapse, 5 * USEC_PER_MINUTE);`
  - `manager_send_changed` (function, line 2590) `manager_send_changed(m, "ScheduledShutdown");`
  - `serialize_usec` (function, line 2611) `serialize_usec(f, "USEC", m->scheduled_shutdown_timeout);`
  - `serialize_item_format` (function, line 2613) `serialize_item_format(f, "WARN_WALL", "%s", one_zero(m->wall_messages));`
  - `log_error_errno` (function, line 2640) `return log_error_errno(r, "Failed to write information about scheduled shutdowns: %m");`
  - `free_and_replace` (function, line 2773) `else free_and_replace(m->wall_message, unescaped);`
  - `log_warning_errno` (function, line 3214) `log_warning_errno(r, "Failed to parse $SYSTEMD_REBOOT_TO_FIRMWARE_SETUP: %m");`
  - `xsprintf` (function, line 3444) `xsprintf(buf, "%" PRIu64, DIV_ROUND_UP(x, USEC_PER_SEC));`
  - `bus_verify_polkit_async` (function, line 3854) `* error was deferred for a future call to bus_verify_polkit_async() * to catch. In any case, it also means that the payload guarded by * these polkit calls should never be executed, and hence we shoul`
  - `TAKE_PTR` (function, line 3907) `TAKE_PTR(i);`
  - `bus_log_parse_error` (function, line 4396) `bus_log_parse_error(r);`
  - `session_save` (function, line 4420) `session_save(session);`
  - `user_save` (function, line 4422) `user_save(session->user);`
  - `session_add_to_gc_queue` (function, line 4424) `session_add_to_gc_queue(session);`
  - `LIST_FOREACH` (function, line 4436) `LIST_FOREACH(sessions_by_user, s, user->sessions) /* Don't propagate user service failures to the client */ session_jobs_reply(s, id, unit, /* result= */ NULL);`
  - `log_oom` (function, line 4496) `log_oom();`
  - `log_debug` (function, line 4528) `log_debug("System manager has been reloaded, rechecking sessions...");`
  - `sd_bus_emit_properties_changed_strv` (function, line 4538) `return sd_bus_emit_properties_changed_strv( manager->bus, "/org/freedesktop/login1", "org.freedesktop.login1.Manager", properties);`
  - `sd_bus_error_move` (function, line 4682) `return sd_bus_error_move(error, &e);`
  - `bus_call_method` (function, line 4787) `return bus_call_method( manager->bus, bus_systemd_mgr, "KillUnit", error, NULL, "ssi", unit, whom == KILL_LEADER ? "main" : "all", signo);`
  - `WALL_MESSAGE_MAX` (macro, line 77) `#define WALL_MESSAGE_MAX`
  - `SHUTDOWN_SCHEDULE_FILE` (macro, line 78) `#define SHUTDOWN_SCHEDULE_FILE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/bitfield.h`, `src/basic/cgroup-util.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/login-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/unit-def.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind-action.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind-utmp.h`, `src/login/logind.h`, `src/shared/bootspec.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/mkdir-label.h`, `src/shared/reboot-util.h`, `src/shared/serialize.h`, `src/shared/sleep-config.h`, `src/shared/user-record.h`, `src/shared/wall.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-messages.h`

## src/login/logind-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_get_session_from_creds` (function, line 5) `int manager_get_session_from_creds(Manager *m, sd_bus_message *message, const char *name, sd_bus_error *error, Session **ret);`
  - `manager_get_user_from_creds` (function, line 7) `int manager_get_user_from_creds(Manager *m, sd_bus_message *message, uid_t uid, sd_bus_error *error, User **ret);`
  - `manager_get_seat_from_creds` (function, line 8) `int manager_get_seat_from_creds(Manager *m, sd_bus_message *message, const char *name, sd_bus_error *error, Seat **ret);`
  - `manager_dispatch_delayed` (function, line 9) `int manager_dispatch_delayed(Manager *manager, bool timeout);`
  - `bus_manager_shutdown_or_sleep_now_or_later` (function, line 11) `int bus_manager_shutdown_or_sleep_now_or_later(Manager *m, const HandleActionData *a, sd_bus_error *error);`
  - `match_job_removed` (function, line 13) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_unit_removed` (function, line 15) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_properties_changed` (function, line 16) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_reloading` (function, line 17) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `manager_send_changed_strv` (function, line 18) `int manager_send_changed_strv(Manager *manager, char **properties);`
  - `manager_start_scope` (function, line 21) `int manager_start_scope( Manager *manager, const char *scope, const PidRef *pidref, bool allow_pidfd, const char *slice, const char *description, const char * const *requires, const char * const *want`
  - `manager_start_unit` (function, line 36) `int manager_start_unit(Manager *manager, const char *unit, sd_bus_error *error, char **ret_job);`
  - `manager_stop_unit` (function, line 37) `int manager_stop_unit(Manager *manager, const char *unit, const char *job_mode, sd_bus_error *error, char **ret_job);`
  - `manager_abandon_scope` (function, line 38) `int manager_abandon_scope(Manager *manager, const char *scope, sd_bus_error *error);`
  - `manager_kill_unit` (function, line 39) `int manager_kill_unit(Manager *manager, const char *unit, KillWhom whom, int signo, sd_bus_error *error);`
  - `manager_unit_is_active` (function, line 40) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *error);`
  - `manager_job_is_active` (function, line 41) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *error);`
  - `manager_load_scheduled_shutdown` (function, line 42) `void manager_load_scheduled_shutdown(Manager *m);`
  - `manager_create_session` (function, line 44) `int manager_create_session( Manager *m, uid_t uid, PidRef *leader, const char *service, SessionType type, SessionClass class, const char *desktop, Seat *seat, unsigned vtnr, const char *tty, const cha`
  - `manager_object` (variable, line 62) `extern const BusObjectImplementation manager_object;`
  - `manager_send_changed` (macro, line 20) `#define manager_send_changed(manager, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-button.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_new` (function, line 12) `Device* device_new(Manager *m, const char *sysfs, bool master)`
  - `device_detach` (function, line 38) `static void device_detach(Device *d)`
  - `device_free` (function, line 60) `void device_free(Device *d)`
  - `device_attach` (function, line 71) `void device_attach(Device *d, Seat *s)`
  - `LIST_FOREACH` (function, line 96) `else
                LIST_FOREACH(devices, i, s->devices)`
  - `assert` (function, line 15) `assert(m);`
  - `free` (function, line 28) `free(d->sysfs);`
  - `mfree` (function, line 29) `return mfree(d);`
  - `dual_timestamp_now` (function, line 34) `dual_timestamp_now(&d->timestamp);`
  - `LIST_REMOVE` (function, line 52) `LIST_REMOVE(devices, d->seat->devices, d);`
  - `seat_add_to_gc_queue` (function, line 56) `seat_add_to_gc_queue(s);`
  - `seat_send_changed` (function, line 57) `seat_send_changed(s, "CanGraphical");`
  - `hashmap_remove` (function, line 65) `hashmap_remove(d->manager->devices, d->sysfs);`
  - `LIST_INSERT_AFTER` (function, line 99) `LIST_INSERT_AFTER(devices, s->devices, i, d);`
  - `seat_save` (function, line 105) `seat_save(s);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/include/musl/string.h`, `src/login/logind-device.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-device.h`, `src/login/logind.h`

## src/login/logind-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 8)
  - `LIST_FIELDS` (function, line 16) `LIST_FIELDS(Device, devices);`
  - `LIST_HEAD` (function, line 18) `LIST_HEAD(SessionDevice, session_devices);`
  - `device_new` (function, line 20) `Device* device_new(Manager *m, const char *sysfs, bool master);`
  - `device_free` (function, line 22) `void device_free(Device *d);`
  - `device_attach` (function, line 23) `void device_attach(Device *d, Seat *s);`
- Depends on: `src/basic/list.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-device.c`, `src/login/logind-seat.c`, `src/login/logind-session-device.c`, `src/login/logind.c`

## src/login/logind-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HandleActionData` (type_alias, line 13) `typedef struct HandleActionData HandleActionData;`
  - `Device` (type_alias, line 15) `typedef struct Device Device;`
  - `Manager` (type_alias, line 16) `typedef struct Manager Manager;`
  - `Seat` (type_alias, line 17) `typedef struct Seat Seat;`
  - `SessionDevice` (type_alias, line 18) `typedef struct SessionDevice SessionDevice;`
  - `Session` (type_alias, line 19) `typedef struct Session Session;`
  - `User` (type_alias, line 20) `typedef struct User User;`
  - `Inhibitor` (type_alias, line 21) `typedef struct Inhibitor Inhibitor;`
  - `Button` (type_alias, line 22) `typedef struct Button Button;`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/login/logind-action.h`, `src/login/logind-brightness.h`, `src/login/logind-button.h`, `src/login/logind-dbus.h`, `src/login/logind-device.h`, `src/login/logind-inhibit.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind-utmp.h`, `src/login/logind-varlink.h`, `src/login/logind.h`

## src/login/logind-inhibit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibitor_new` (function, line 34) `int inhibitor_new(Manager *m, const char* id, Inhibitor **ret)`
  - `inhibitor_free` (function, line 68) `Inhibitor* inhibitor_free(Inhibitor *i)`
  - `inhibitor_save` (function, line 92) `static int inhibitor_save(Inhibitor *i)`
  - `bus_manager_send_inhibited_change` (function, line 149) `static int bus_manager_send_inhibited_change(Inhibitor *i)`
  - `inhibitor_start` (function, line 157) `int inhibitor_start(Inhibitor *i)`
  - `inhibitor_stop` (function, line 179) `void inhibitor_stop(Inhibitor *i)`
  - `inhibitor_load` (function, line 198) `int inhibitor_load(Inhibitor *i)`
  - `inhibitor_dispatch_fifo` (function, line 281) `static int inhibitor_dispatch_fifo(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `inhibitor_create_fifo` (function, line 293) `int inhibitor_create_fifo(Inhibitor *i)`
  - `inhibitor_remove_fifo` (function, line 335) `static void inhibitor_remove_fifo(Inhibitor *i)`
  - `inhibitor_is_orphan` (function, line 347) `bool inhibitor_is_orphan(Inhibitor *i)`
  - `manager_inhibit_what` (function, line 365) `InhibitWhat manager_inhibit_what(Manager *m, InhibitMode mode)`
  - `pidref_is_active_session` (function, line 378) `static int pidref_is_active_session(Manager *m, const PidRef *pid)`
  - `manager_is_inhibited` (function, line 398) `bool manager_is_inhibited(
                Manager *m,
                InhibitWhat w,
           ...`
  - `HASHMAP_FOREACH` (function, line 414) `HASHMAP_FOREACH(i, m->inhibitors)`
  - `inhibit_what_to_string` (function, line 452) `const char* inhibit_what_to_string(InhibitWhat w)`
  - `inhibit_what_from_string` (function, line 493) `int inhibit_what_from_string(const char *s)`
  - `assert` (function, line 38) `assert(m);`
  - `free` (function, line 73) `free(i->who);`
  - `sd_event_source_unref` (function, line 76) `sd_event_source_unref(i->event_source);`
  - `safe_close` (function, line 78) `safe_close(i->fifo_fd);`
  - `hashmap_remove` (function, line 79) `hashmap_remove(i->manager->inhibitors, i->id);`
  - `pidref_done` (function, line 87) `pidref_done(&i->pid);`
  - `mfree` (function, line 89) `return mfree(i);`
  - `fprintf` (function, line 110) `fprintf(f, "# This is private data. Do not parse.\n" "WHAT=%s\n" "MODE=%s\n" "UID="UID_FMT"\n", inhibit_what_to_string(i->what), inhibit_mode_to_string(i->mode), i->uid);`
  - `env_file_fputs_assignment` (function, line 129) `* env_file_fputs_assignment() */ _cleanup_free_ char *who_escaped = cescape(i->who);`
  - `manager_send_changed` (function, line 152) `return manager_send_changed(i->manager, i->mode == INHIBIT_DELAY ? "DelayInhibited" : "BlockInhibited", "NCurrentInhibitors");`
  - `dual_timestamp_now` (function, line 163) `dual_timestamp_now(&i->since);`
  - `log_debug` (function, line 165) `log_debug("Inhibitor %s (%s) pid="PID_FMT" uid="UID_FMT" mode=%s started.", strna(i->who), strna(i->why), i->pid.pid, i->uid, inhibit_mode_to_string(i->mode));`
  - `free_and_replace` (function, line 258) `free_and_replace(i->who, cc);`
  - `RET_NERRNO` (function, line 333) `return RET_NERRNO(open(i->fifo_path, O_WRONLY|O_CLOEXEC|O_NONBLOCK));`
  - `session_is_active` (function, line 395) `return session_is_active(s);`
  - `assert_cc` (function, line 502) `assert_cc((int) _INHIBIT_WHAT_MAX == _INHIBIT_WHAT_MAX);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 536) `DEFINE_STRING_TABLE_LOOKUP(inhibit_mode, InhibitMode);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/login/logind-dbus.h`, `src/login/logind-inhibit.h`, `src/login/logind-session.h`, `src/login/logind.h`, `src/shared/mkdir-label.h`, `src/systemd/sd-event.h`

## src/login/logind-inhibit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Inhibitor` (struct, line 29)
  - `InhibitWhat` (enum, line 8)
  - `InhibitMode` (enum, line 21)
  - `ManagerIsInhibitedFlags` (enum, line 69)
  - `inhibit_what_is_valid` (function, line 82) `static inline bool inhibit_what_is_valid(InhibitWhat w)`
  - `inhibitor_new` (function, line 52) `int inhibitor_new(Manager *m, const char* id, Inhibitor **ret);`
  - `inhibitor_free` (function, line 54) `Inhibitor* inhibitor_free(Inhibitor *i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 55) `DEFINE_TRIVIAL_CLEANUP_FUNC(Inhibitor*, inhibitor_free);`
  - `inhibitor_load` (function, line 57) `int inhibitor_load(Inhibitor *i);`
  - `inhibitor_start` (function, line 59) `int inhibitor_start(Inhibitor *i);`
  - `inhibitor_stop` (function, line 61) `void inhibitor_stop(Inhibitor *i);`
  - `inhibitor_create_fifo` (function, line 62) `int inhibitor_create_fifo(Inhibitor *i);`
  - `inhibitor_is_orphan` (function, line 64) `bool inhibitor_is_orphan(Inhibitor *i);`
  - `manager_inhibit_what` (function, line 66) `InhibitWhat manager_inhibit_what(Manager *m, InhibitMode mode);`
  - `manager_is_inhibited` (function, line 74) `bool manager_is_inhibited( Manager *m, InhibitWhat w, dual_timestamp *since, ManagerIsInhibitedFlags flags, uid_t uid_to_ignore, Inhibitor **ret_offending);`
  - `inhibit_what_to_string` (function, line 86) `const char* inhibit_what_to_string(InhibitWhat w);`
  - `inhibit_what_from_string` (function, line 88) `int inhibit_what_from_string(const char *s);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 89) `DECLARE_STRING_TABLE_LOOKUP(inhibit_mode, InhibitMode);`
- Depends on: `src/basic/pidref.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.h`, `src/login/logind-inhibit.c`

## src/login/logind-polkit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_polkit_chvt` (function, line 6) `int check_polkit_chvt(sd_bus_message *message, Manager *manager, sd_bus_error *error)`
  - `bus_verify_polkit_async` (function, line 9) `return bus_verify_polkit_async( message, "org.freedesktop.login1.chvt", /* details= */ NULL, &manager->polkit_registry, error);`
- Depends on: `src/login/logind-polkit.h`, `src/login/logind.h`, `src/shared/bus-polkit.h`

## src/login/logind-polkit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `check_polkit_chvt` (function, line 5) `int check_polkit_chvt(sd_bus_message *message, Manager *manager, sd_bus_error *error);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-dbus.c`, `src/login/logind-polkit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`

## src/login/logind-seat-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_active_session` (function, line 27) `static int property_get_active_session(
                sd_bus *bus,
                const char *...`
  - `property_get_sessions` (function, line 49) `static int property_get_sessions(
                sd_bus *bus,
                const char *path,
...`
  - `LIST_FOREACH` (function, line 68) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `property_get_idle_hint` (function, line 88) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 105) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `bus_seat_method_terminate` (function, line 131) `int bus_seat_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session` (function, line 155) `static int method_activate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to` (function, line 187) `static int method_switch_to(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to_next` (function, line 214) `static int method_switch_to_next(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to_previous` (function, line 233) `static int method_switch_to_previous(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `seat_object_find` (function, line 252) `static int seat_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `seat_bus_path` (function, line 287) `char* seat_bus_path(Seat *s)`
  - `seat_node_enumerator` (function, line 299) `static int seat_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 310) `HASHMAP_FOREACH(seat, m->seats)`
  - `seat_send_signal` (function, line 369) `int seat_send_signal(Seat *s, bool new_seat)`
  - `seat_send_changed_strv` (function, line 386) `int seat_send_changed_strv(Seat *s, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 23) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_const_true, "b", true);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 25) `static BUS_DEFINE_PROPERTY_GET(property_get_can_tty, "b", Seat, seat_can_tty);`
  - `assert` (function, line 39) `assert(bus);`
  - `sd_bus_message_append` (function, line 46) `return sd_bus_message_append(reply, "(so)", s->active ? s->active->id : "", p);`
  - `sd_bus_reply_method_return` (function, line 152) `return sd_bus_reply_method_return(message, NULL);`
  - `sd_bus_error_free` (function, line 278) `sd_bus_error_free(error);`
  - `strjoin` (function, line 296) `return strjoin("/org/freedesktop/login1/seat/", t);`
  - `sd_bus_emit_signal` (function, line 378) `return sd_bus_emit_signal( s->manager->bus, "/org/freedesktop/login1", "org.freedesktop.login1.Manager", new_seat ? "SeatNew" : "SeatRemoved", "so", s->id, p);`
  - `sd_bus_emit_properties_changed_strv` (function, line 398) `return sd_bus_emit_properties_changed_strv(s->manager->bus, p, "org.freedesktop.login1.Seat", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/login/logind-seat-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `seat_bus_path` (function, line 7) `char* seat_bus_path(Seat *s);`
  - `seat_send_signal` (function, line 9) `int seat_send_signal(Seat *s, bool new_seat);`
  - `seat_send_changed_strv` (function, line 11) `int seat_send_changed_strv(Seat *s, char **properties);`
  - `bus_seat_method_terminate` (function, line 13) `int bus_seat_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `seat_object` (variable, line 5) `extern const BusObjectImplementation seat_object;`
  - `seat_send_changed` (macro, line 12) `#define seat_send_changed(s, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`

## src/login/logind-seat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `seat_new` (function, line 39) `int seat_new(Manager *m, const char *id, Seat **ret)`
  - `seat_free` (function, line 70) `Seat* seat_free(Seat *s)`
  - `seat_save` (function, line 95) `int seat_save(Seat *s)`
  - `LIST_FOREACH` (function, line 139) `LIST_FOREACH(sessions_by_seat, i, s->sessions)`
  - `seat_load` (function, line 161) `int seat_load(Seat *s)`
  - `vt_allocate` (function, line 169) `static int vt_allocate(unsigned vtnr)`
  - `seat_preallocate_vts` (function, line 183) `int seat_preallocate_vts(Seat *s)`
  - `seat_triggered_uevents_done` (function, line 209) `static void seat_triggered_uevents_done(Seat *s)`
  - `manager_process_device_triggered_by_seat` (function, line 233) `int manager_process_device_triggered_by_seat(Manager *m, sd_device *dev)`
  - `seat_trigger_devices` (function, line 270) `static int seat_trigger_devices(Seat *s)`
  - `FOREACH_DEVICE` (function, line 286) `FOREACH_DEVICE(e, d)`
  - `static_node_acl` (function, line 330) `static int static_node_acl(Seat *s)`
  - `FOREACH_DIRENT` (function, line 351) `FOREACH_DIRENT(de, dir, return -errno)`
  - `seat_set_active` (function, line 407) `int seat_set_active(Seat *s, Session *session)`
  - `seat_get_position` (function, line 453) `static Session* seat_get_position(Seat *s, unsigned pos)`
  - `seat_switch_to` (function, line 462) `int seat_switch_to(Seat *s, unsigned num)`
  - `seat_switch_to_next` (function, line 482) `int seat_switch_to_next(Seat *s)`
  - `seat_switch_to_previous` (function, line 508) `int seat_switch_to_previous(Seat *s)`
  - `seat_active_vt_changed` (function, line 529) `int seat_active_vt_changed(Seat *s, unsigned vtnr)`
  - `LIST_FOREACH` (function, line 544) `LIST_FOREACH(sessions_by_seat, i, s->sessions)
                if (i->vtnr == vtnr && !i->stopping)`
  - `seat_read_active_vt` (function, line 564) `int seat_read_active_vt(Seat *s)`
  - `seat_start` (function, line 595) `int seat_start(Seat *s)`
  - `seat_stop` (function, line 622) `int seat_stop(Seat *s, bool force)`
  - `seat_stop_sessions` (function, line 646) `int seat_stop_sessions(Seat *s, bool force)`
  - `LIST_FOREACH` (function, line 651) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `seat_evict_position` (function, line 660) `void seat_evict_position(Seat *s, Session *session)`
  - `seat_claim_position` (function, line 682) `void seat_claim_position(Seat *s, Session *session, unsigned pos)`
  - `seat_assign_position` (function, line 697) `static void seat_assign_position(Seat *s, Session *session)`
  - `seat_attach_session` (function, line 710) `int seat_attach_session(Seat *s, Session *session)`
  - `seat_complete_switch` (function, line 730) `void seat_complete_switch(Seat *s)`
  - `seat_has_vts` (function, line 744) `bool seat_has_vts(Seat *s)`
  - `seat_is_seat0` (function, line 750) `bool seat_is_seat0(Seat *s)`
  - `seat_can_tty` (function, line 756) `bool seat_can_tty(Seat *s)`
  - `seat_has_master_device` (function, line 762) `bool seat_has_master_device(Seat *s)`
  - `seat_can_graphical` (function, line 769) `bool seat_can_graphical(Seat *s)`
  - `seat_get_idle_hint` (function, line 775) `int seat_get_idle_hint(Seat *s, dual_timestamp *t)`
  - `LIST_FOREACH` (function, line 781) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `seat_may_gc` (function, line 810) `bool seat_may_gc(Seat *s, bool drop_not_started)`
  - `seat_add_to_gc_queue` (function, line 822) `void seat_add_to_gc_queue(Seat *s)`
  - `seat_name_valid_char` (function, line 832) `static bool seat_name_valid_char(char c)`
  - `seat_name_is_valid` (function, line 839) `bool seat_name_is_valid(const char *name)`
  - `seat_is_self` (function, line 860) `bool seat_is_self(const char *name)`
  - `seat_is_auto` (function, line 864) `bool seat_is_auto(const char *name)`
  - `assert` (function, line 43) `assert(m);`
  - `hashmap_remove` (function, line 85) `hashmap_remove(s->manager->seats, s->id);`
  - `set_free` (function, line 87) `set_free(s->uevents);`
  - `free` (function, line 89) `free(s->positions);`
  - `mfree` (function, line 92) `return mfree(s);`
  - `fprintf` (function, line 116) `fprintf(f, "# This is private data. Do not parse.\n" "IS_SEAT0=%i\n" "CAN_MULTI_SESSION=1\n" "CAN_TTY=%i\n" "CAN_GRAPHICAL=%i\n", seat_is_seat0(s), seat_can_tty(s), seat_can_graphical(s));`
  - `fputs` (function, line 138) `fputs("SESSIONS=", f);`
  - `xsprintf` (function, line 175) `xsprintf(p, "/dev/tty%u", vtnr);`
  - `log_debug` (function, line 196) `log_debug("Preallocating VTs...");`
  - `session_save` (function, line 221) `session_save(session);`
  - `user_save` (function, line 222) `user_save(session->user);`
  - `session_send_changed` (function, line 226) `session_send_changed(session, "Active");`
  - `session_device_resume_all` (function, line 227) `session_device_resume_all(session);`
  - `log_device_uevent` (function, line 253) `log_device_uevent(dev, "Received event processed by udevd");`
  - `log_device_debug` (function, line 264) `log_device_debug(dev, "ID_SEAT is changed in the triggered uevent: \"%s\" -> \"%s\"", s->id, id);`
  - `set_clear` (function, line 275) `set_clear(s->uevents);`
  - `log_device_debug_errno` (function, line 313) `log_device_debug_errno(d, r, "Failed to trigger 'change' event, ignoring: %m");`
  - `log_debug_errno` (function, line 348) `return log_debug_errno(errno, "Failed to open /run/udev/static_node-tags/uaccess/: %m");`
  - `RET_GATHER` (function, line 357) `RET_GATHER(ret, log_debug_errno(fd, "Failed to open '/run/udev/static_node-tags/uaccess/%s': %m", de->d_name));`
  - `session_device_pause_all` (function, line 438) `session_device_pause_all(old_active);`
  - `session_activate` (function, line 479) `return session_activate(session);`
  - `manager_spawn_autovt` (function, line 560) `manager_spawn_autovt(s->manager, vtnr);`
  - `truncate_nl` (function, line 585) `truncate_nl(t);`
  - `log_error_errno` (function, line 589) `log_error_errno(vtnr, "Hm, /sys/class/tty/tty0/active is badly formatted: %m");`
  - `log_struct` (function, line 601) `log_struct(LOG_INFO, "MESSAGE_ID=" SD_MESSAGE_SEAT_START_STR, "SEAT_ID=%s", s->id, LOG_MESSAGE("New seat %s.", s->id));`
  - `seat_send_signal` (function, line 617) `seat_send_signal(s, true);`
  - `LIST_PREPEND` (function, line 720) `LIST_PREPEND(sessions_by_seat, s->sessions, session);`
  - `ascii_isalpha` (function, line 834) `return ascii_isalpha(c) || ascii_isdigit(c) || IN_SET(c, '-', '_');`
  - `isempty` (function, line 862) `return isempty(name) || streq(name, "self");`
  - `streq_ptr` (function, line 866) `return streq_ptr(name, "auto");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/login/logind-device.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/acl-util.h`, `src/shared/mkdir-label.h`, `src/shared/udev-util.h`, `src/shared/user-record.h`, `src/systemd/sd-messages.h`

## src/login/logind-seat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Seat` (struct, line 7)
  - `LIST_HEAD` (function, line 12) `LIST_HEAD(Device, devices);`
  - `LIST_FIELDS` (function, line 25) `LIST_FIELDS(Seat, gc_queue);`
  - `seat_new` (function, line 28) `int seat_new(Manager *m, const char *id, Seat **ret);`
  - `seat_free` (function, line 30) `Seat* seat_free(Seat *s);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 31) `DEFINE_TRIVIAL_CLEANUP_FUNC(Seat*, seat_free);`
  - `seat_save` (function, line 33) `int seat_save(Seat *s);`
  - `seat_load` (function, line 35) `int seat_load(Seat *s);`
  - `manager_process_device_triggered_by_seat` (function, line 36) `int manager_process_device_triggered_by_seat(Manager *m, sd_device *dev);`
  - `seat_set_active` (function, line 38) `int seat_set_active(Seat *s, Session *session);`
  - `seat_switch_to` (function, line 40) `int seat_switch_to(Seat *s, unsigned num);`
  - `seat_switch_to_next` (function, line 41) `int seat_switch_to_next(Seat *s);`
  - `seat_switch_to_previous` (function, line 42) `int seat_switch_to_previous(Seat *s);`
  - `seat_active_vt_changed` (function, line 43) `int seat_active_vt_changed(Seat *s, unsigned vtnr);`
  - `seat_read_active_vt` (function, line 44) `int seat_read_active_vt(Seat *s);`
  - `seat_preallocate_vts` (function, line 45) `int seat_preallocate_vts(Seat *s);`
  - `seat_attach_session` (function, line 46) `int seat_attach_session(Seat *s, Session *session);`
  - `seat_complete_switch` (function, line 48) `void seat_complete_switch(Seat *s);`
  - `seat_evict_position` (function, line 49) `void seat_evict_position(Seat *s, Session *session);`
  - `seat_claim_position` (function, line 50) `void seat_claim_position(Seat *s, Session *session, unsigned pos);`
  - `seat_has_vts` (function, line 51) `bool seat_has_vts(Seat *s);`
  - `seat_is_seat0` (function, line 53) `bool seat_is_seat0(Seat *s);`
  - `seat_can_tty` (function, line 54) `bool seat_can_tty(Seat *s);`
  - `seat_has_master_device` (function, line 55) `bool seat_has_master_device(Seat *s);`
  - `seat_can_graphical` (function, line 56) `bool seat_can_graphical(Seat *s);`
  - `seat_get_idle_hint` (function, line 57) `int seat_get_idle_hint(Seat *s, dual_timestamp *t);`
  - `seat_start` (function, line 59) `int seat_start(Seat *s);`
  - `seat_stop` (function, line 61) `int seat_stop(Seat *s, bool force);`
  - `seat_stop_sessions` (function, line 62) `int seat_stop_sessions(Seat *s, bool force);`
  - `seat_may_gc` (function, line 63) `bool seat_may_gc(Seat *s, bool drop_not_started);`
  - `seat_add_to_gc_queue` (function, line 65) `void seat_add_to_gc_queue(Seat *s);`
  - `seat_name_is_valid` (function, line 66) `bool seat_name_is_valid(const char *name);`
  - `seat_is_self` (function, line 68) `bool seat_is_self(const char *name);`
  - `seat_is_auto` (function, line 69) `bool seat_is_auto(const char *name);`
- Depends on: `src/basic/list.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-session-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_user` (function, line 39) `static int property_get_user(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_name` (function, line 61) `static int property_get_name(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_seat` (function, line 78) `static int property_get_seat(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_idle_hint` (function, line 105) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_can_idle` (function, line 122) `static int property_get_can_idle(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_can_lock` (function, line 139) `static int property_get_can_lock(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_idle_since_hint` (function, line 156) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_locked_hint` (function, line 182) `static int property_get_locked_hint(
                sd_bus *bus,
                const char *pat...`
  - `bus_session_method_terminate` (function, line 199) `int bus_session_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_activate` (function, line 225) `int bus_session_method_activate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_lock` (function, line 244) `int bus_session_method_lock(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_idle_hint` (function, line 272) `static int method_set_idle_hint(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_locked_hint` (function, line 304) `static int method_set_locked_hint(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_kill` (function, line 336) `int bus_session_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_take_control` (function, line 380) `static int method_take_control(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_control` (function, line 410) `static int method_release_control(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_type` (function, line 423) `static int method_set_type(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_class` (function, line 451) `static int method_set_class(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_display` (function, line 507) `static int method_set_display(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_tty` (function, line 531) `static int method_set_tty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_take_device` (function, line 562) `static int method_take_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_device` (function, line 612) `static int method_release_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_pause_device_complete` (function, line 642) `static int method_pause_device_complete(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_set_brightness` (function, line 671) `static int method_set_brightness(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `session_object_find` (function, line 724) `static int session_object_find(sd_bus *bus, const char *path, const char *interface, void *userda...`
  - `session_bus_path` (function, line 759) `char* session_bus_path(Session *s)`
  - `session_node_enumerator` (function, line 771) `static int session_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, ...`
  - `HASHMAP_FOREACH` (function, line 782) `HASHMAP_FOREACH(session, m->sessions)`
  - `session_send_signal` (function, line 839) `int session_send_signal(Session *s, bool new_session)`
  - `session_send_changed_strv` (function, line 856) `int session_send_changed_strv(Session *s, char **properties)`
  - `session_send_lock` (function, line 871) `int session_send_lock(Session *s, bool lock)`
  - `session_send_lock_all` (function, line 891) `int session_send_lock_all(Manager *m, bool lock)`
  - `HASHMAP_FOREACH` (function, line 897) `HASHMAP_FOREACH(session, m->sessions)`
  - `session_send_create_reply_bus` (function, line 908) `int session_send_create_reply_bus(Session *s, const sd_bus_error *error)`
  - `session_send_upgrade_reply` (function, line 953) `int session_send_upgrade_reply(Session *s, const sd_bus_error *error)`
  - `assert` (function, line 51) `assert(bus);`
  - `sd_bus_message_append` (function, line 58) `return sd_bus_message_append(reply, "(uo)", (uint32_t) s->user->user_record->uid, p);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 100) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, session_type, SessionType);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 103) `static BUS_DEFINE_PROPERTY_GET(property_get_active, "b", Session, session_is_active);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 104) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", Session, session_get_state, session_state_to_string);`
  - `sd_bus_reply_method_return` (function, line 222) `return sd_bus_reply_method_return(message, NULL);`
  - `session_drop_controller` (function, line 418) `session_drop_controller(s);`
  - `session_set_type` (function, line 446) `session_set_type(s, type);`
  - `session_set_class` (function, line 496) `session_set_class(s, class);`
  - `session_save` (function, line 606) `session_save(s);`
  - `TAKE_PTR` (function, line 608) `TAKE_PTR(sd);`
  - `session_device_free` (function, line 636) `session_device_free(sd);`
  - `session_device_complete_pause` (function, line 666) `session_device_complete_pause(sd);`
  - `sd_bus_error_free` (function, line 750) `sd_bus_error_free(error);`
  - `strjoin` (function, line 768) `return strjoin("/org/freedesktop/login1/session/", t);`
  - `sd_bus_emit_signal` (function, line 848) `return sd_bus_emit_signal( s->manager->bus, "/org/freedesktop/login1", "org.freedesktop.login1.Manager", new_session ? "SessionNew" : "SessionRemoved", "so", s->id, p);`
  - `sd_bus_emit_properties_changed_strv` (function, line 868) `return sd_bus_emit_properties_changed_strv(s->manager->bus, p, "org.freedesktop.login1.Session", properties);`
  - `RET_GATHER` (function, line 902) `RET_GATHER(r, session_send_lock(session, lock));`
  - `manager_create_session` (function, line 913) `* finishes where manager_create_session() left off. */ _cleanup_(sd_bus_message_unrefp) sd_bus_message *c = TAKE_PTR(s->create_message);`
  - `log_debug` (function, line 932) `log_debug("Sending D-Bus reply about created session: " "id=%s object_path=%s uid=" UID_FMT " runtime_path=%s seat=%s vtnr=%u", s->id, p, s->user->user_record->uid, s->user->runtime_path, s->seat ? s-`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-brightness.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-session-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `session_bus_path` (function, line 7) `char* session_bus_path(Session *s);`
  - `session_send_signal` (function, line 9) `int session_send_signal(Session *s, bool new_session);`
  - `session_send_changed_strv` (function, line 11) `int session_send_changed_strv(Session *s, char **properties);`
  - `session_send_lock` (function, line 13) `int session_send_lock(Session *s, bool lock);`
  - `session_send_lock_all` (function, line 14) `int session_send_lock_all(Manager *m, bool lock);`
  - `session_send_create_reply_bus` (function, line 15) `int session_send_create_reply_bus(Session *s, const sd_bus_error *error);`
  - `session_send_upgrade_reply` (function, line 17) `int session_send_upgrade_reply(Session *s, const sd_bus_error *error);`
  - `bus_session_method_activate` (function, line 18) `int bus_session_method_activate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_lock` (function, line 20) `int bus_session_method_lock(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_terminate` (function, line 21) `int bus_session_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_kill` (function, line 22) `int bus_session_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `session_object` (variable, line 5) `extern const BusObjectImplementation session_object;`
  - `session_send_changed` (macro, line 12) `#define session_send_changed(s, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`

## src/login/logind-session-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionDeviceNotifications` (enum, line 28)
  - `session_device_notify` (function, line 34) `static int session_device_notify(SessionDevice *sd, enum SessionDeviceNotifications type)`
  - `sd_eviocrevoke` (function, line 98) `static void sd_eviocrevoke(int fd)`
  - `sd_hidiocrevoke` (function, line 112) `static void sd_hidiocrevoke(int fd)`
  - `sd_drmsetmaster` (function, line 126) `static int sd_drmsetmaster(int fd)`
  - `sd_drmdropmaster` (function, line 131) `static int sd_drmdropmaster(int fd)`
  - `session_device_open` (function, line 136) `static int session_device_open(SessionDevice *sd, bool active)`
  - `session_device_start` (function, line 183) `static int session_device_start(SessionDevice *sd)`
  - `session_device_stop` (function, line 228) `static void session_device_stop(SessionDevice *sd)`
  - `detect_device_type` (function, line 274) `static DeviceType detect_device_type(sd_device *dev)`
  - `session_device_verify` (function, line 296) `static int session_device_verify(SessionDevice *sd)`
  - `session_device_new` (function, line 358) `int session_device_new(Session *s, dev_t dev, bool open_device, SessionDevice **ret)`
  - `session_device_free` (function, line 419) `SessionDevice *session_device_free(SessionDevice *sd)`
  - `session_device_complete_pause` (function, line 440) `void session_device_complete_pause(SessionDevice *sd)`
  - `session_device_resume_all` (function, line 457) `void session_device_resume_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 462) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_pause_all` (function, line 475) `void session_device_pause_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 480) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_try_pause_all` (function, line 489) `unsigned session_device_try_pause_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 495) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_save` (function, line 506) `int session_device_save(SessionDevice *sd)`
  - `session_device_attach_fd` (function, line 534) `void session_device_attach_fd(SessionDevice *sd, int fd, bool active)`
  - `assert` (function, line 41) `assert(sd);`
  - `sd_bus_send` (function, line 95) `return sd_bus_send(sd->session->manager->bus, m, NULL);`
  - `log_warning_errno` (function, line 106) `log_warning_errno(errno, "Kernel does not support evdev-revocation, continuing without revoking device access: %m");`
  - `RET_NERRNO` (function, line 129) `return RET_NERRNO(ioctl(fd, DRM_IOCTL_SET_MASTER, 0));`
  - `TAKE_FD` (function, line 180) `return TAKE_FD(fd);`
  - `close_and_replace` (function, line 216) `close_and_replace(sd->fd, r);`
  - `log_error` (function, line 239) `log_error("Failed to de-activate DRM fd, as the fd was lost (maybe logind restart went wrong?)");`
  - `strdup_to` (function, line 355) `return strdup_to(&sd->node, node);`
  - `LIST_PREPEND` (function, line 405) `LIST_PREPEND(sd_by_device, sd->device->session_devices, sd);`
  - `hashmap_remove` (function, line 412) `error: hashmap_remove(s->devices, &sd->dev);`
  - `free` (function, line 415) `free(sd->node);`
  - `safe_close` (function, line 430) `safe_close(sd->fd);`
  - `LIST_REMOVE` (function, line 431) `LIST_REMOVE(sd_by_device, sd->device->session_devices, sd);`
  - `mfree` (function, line 437) `return mfree(sd);`
  - `seat_complete_switch` (function, line 455) `seat_complete_switch(sd->session->seat);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/missing-drm.h`, `src/basic/string-util.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/hidraw.h`, `src/include/uapi/linux/input.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind.h`, `src/shared/daemon-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-session-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SessionDevice` (struct, line 14)
  - `DeviceType` (enum, line 7)
  - `LIST_FIELDS` (function, line 24) `LIST_FIELDS(struct SessionDevice, sd_by_device);`
  - `session_device_new` (function, line 27) `int session_device_new(Session *s, dev_t dev, bool open_device, SessionDevice **ret);`
  - `session_device_free` (function, line 29) `SessionDevice *session_device_free(SessionDevice *sd);`
  - `session_device_complete_pause` (function, line 31) `void session_device_complete_pause(SessionDevice *sd);`
  - `session_device_resume_all` (function, line 33) `void session_device_resume_all(Session *s);`
  - `session_device_pause_all` (function, line 35) `void session_device_pause_all(Session *s);`
  - `session_device_try_pause_all` (function, line 36) `unsigned session_device_try_pause_all(Session *s);`
  - `session_device_save` (function, line 37) `int session_device_save(SessionDevice *sd);`
  - `session_device_attach_fd` (function, line 39) `void session_device_attach_fd(SessionDevice *sd, int fd, bool active);`
- Depends on: `src/basic/list.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-device.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind.c`

## src/login/logind-session.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `session_new` (function, line 57) `int session_new(Manager *m, const char *id, Session **ret)`
  - `session_dispatch_leader_pidfd` (function, line 96) `static int session_dispatch_leader_pidfd(sd_event_source *es, int fd, uint32_t revents, void *use...`
  - `session_watch_pidfd` (function, line 110) `static int session_watch_pidfd(Session *s)`
  - `session_reset_leader` (function, line 132) `static void session_reset_leader(Session *s, bool keep_fdstore)`
  - `session_free` (function, line 152) `Session* session_free(Session *s)`
  - `session_set_user` (function, line 224) `void session_set_user(Session *s, User *u)`
  - `session_set_leader_consume` (function, line 234) `int session_set_leader_consume(Session *s, PidRef _leader)`
  - `session_save_devices` (function, line 271) `static void session_save_devices(Session *s, FILE *f)`
  - `trigger_xaccess` (function, line 282) `static int trigger_xaccess(char * const *extra_devices)`
  - `STRV_FOREACH` (function, line 298) `STRV_FOREACH(tag, tags)`
  - `FOREACH_DEVICE` (function, line 304) `FOREACH_DEVICE(e, d)`
  - `STRV_FOREACH` (function, line 308) `STRV_FOREACH(tag, tags)
                        if (sd_device_has_current_tag(d, *tag))`
  - `session_save` (function, line 335) `int session_save(Session *s)`
  - `session_load_devices` (function, line 444) `static int session_load_devices(Session *s, const char *devices)`
  - `session_load_leader` (function, line 475) `static int session_load_leader(Session *s, uint64_t pidfdid)`
  - `session_load` (function, line 517) `int session_load(Session *s)`
  - `session_activate` (function, line 739) `int session_activate(Session *s)`
  - `session_start_scope` (function, line 776) `static int session_start_scope(Session *s, sd_bus_message *properties, sd_bus_error *error)`
  - `session_dispatch_stop_on_idle` (function, line 830) `static int session_dispatch_stop_on_idle(sd_event_source *source, uint64_t t, void *userdata)`
  - `session_setup_stop_on_idle_timer` (function, line 861) `static int session_setup_stop_on_idle_timer(Session *s)`
  - `session_start` (function, line 882) `int session_start(Session *s, sd_bus_message *properties, sd_bus_error *error)`
  - `session_stop_scope` (function, line 949) `static int session_stop_scope(Session *s, bool force)`
  - `session_stop` (function, line 997) `int session_stop(Session *s, bool force)`
  - `session_finalize` (function, line 1034) `int session_finalize(Session *s)`
  - `release_timeout_callback` (function, line 1083) `static int release_timeout_callback(sd_event_source *es, uint64_t usec, void *userdata)`
  - `session_release` (function, line 1092) `int session_release(Session *s)`
  - `session_is_active` (function, line 1109) `bool session_is_active(Session *s)`
  - `get_tty_atime` (function, line 1118) `static int get_tty_atime(const char *tty, usec_t *atime)`
  - `get_process_ctty_atime` (function, line 1141) `static int get_process_ctty_atime(pid_t pid, usec_t *atime)`
  - `session_get_idle_hint` (function, line 1155) `int session_get_idle_hint(Session *s, dual_timestamp *t)`
  - `session_set_idle_hint` (function, line 1210) `int session_set_idle_hint(Session *s, bool b)`
  - `session_get_locked_hint` (function, line 1235) `int session_get_locked_hint(Session *s)`
  - `session_set_locked_hint` (function, line 1241) `int session_set_locked_hint(Session *s, bool b)`
  - `session_set_type` (function, line 1257) `void session_set_type(Session *s, SessionType t)`
  - `session_set_class` (function, line 1268) `void session_set_class(Session *s, SessionClass c)`
  - `session_set_display` (function, line 1282) `int session_set_display(Session *s, const char *display)`
  - `session_set_tty` (function, line 1298) `int session_set_tty(Session *s, const char *tty)`
  - `session_may_gc` (function, line 1314) `bool session_may_gc(Session *s, bool drop_not_started)`
  - `session_add_to_gc_queue` (function, line 1358) `void session_add_to_gc_queue(Session *s)`
  - `session_get_state` (function, line 1368) `SessionState session_get_state(Session *s)`
  - `session_kill` (function, line 1384) `int session_kill(Session *s, KillWhom whom, int signo, sd_bus_error *error)`
  - `session_open_vt` (function, line 1407) `static int session_open_vt(Session *s, bool reopen)`
  - `session_prepare_vt` (function, line 1429) `static int session_prepare_vt(Session *s)`
  - `session_restore_vt` (function, line 1487) `static void session_restore_vt(Session *s)`
  - `session_leave_vt` (function, line 1514) `void session_leave_vt(Session *s)`
  - `session_is_controller` (function, line 1546) `bool session_is_controller(Session *s, const char *sender)`
  - `session_release_controller` (function, line 1550) `static void session_release_controller(Session *s, bool notify)`
  - `on_bus_track` (function, line 1573) `static int on_bus_track(sd_bus_track *track, void *userdata)`
  - `session_set_controller` (function, line 1583) `int session_set_controller(Session *s, const char *sender, bool force, bool prepare)`
  - `session_drop_controller` (function, line 1632) `void session_drop_controller(Session *s)`
  - `session_job_pending` (function, line 1645) `bool session_job_pending(Session *s)`
  - `session_send_create_reply` (function, line 1658) `int session_send_create_reply(Session *s, const sd_bus_error *error)`
  - `session_is_self` (function, line 1674) `bool session_is_self(const char *name)`
  - `session_is_auto` (function, line 1678) `bool session_is_auto(const char *name)`
  - `assert` (function, line 61) `assert(m);`
  - `pidref_done` (function, line 149) `return pidref_done(&s->leader);`
  - `sd_event_source_unref` (function, line 158) `sd_event_source_unref(s->stop_on_idle_event_source);`
  - `LIST_REMOVE` (function, line 163) `LIST_REMOVE(gc_queue, s->manager->session_gc_queue, s);`
  - `hashmap_free` (function, line 172) `hashmap_free(s->devices);`
  - `user_update_last_session_timer` (function, line 180) `user_update_last_session_timer(s->user);`
  - `seat_evict_position` (function, line 189) `seat_evict_position(s->seat, s);`
  - `hashmap_remove` (function, line 195) `hashmap_remove(s->manager->session_units, s->scope);`
  - `free` (function, line 196) `free(s->scope);`
  - `sd_bus_message_unref` (function, line 202) `sd_bus_message_unref(s->create_message);`
  - `sd_varlink_unref` (function, line 205) `sd_varlink_unref(s->create_link);`
  - `strv_free` (function, line 214) `strv_free(s->extra_device_access);`
  - `mfree` (function, line 221) `return mfree(s);`
  - `LIST_PREPEND` (function, line 230) `LIST_PREPEND(sessions_by_user, u->sessions, s);`
  - `fprintf` (function, line 276) `fprintf(f, "DEVICES=");`
  - `HASHMAP_FOREACH` (function, line 277) `HASHMAP_FOREACH(sd, s->devices) fprintf(f, DEVNUM_FORMAT_STR " ", DEVNUM_FORMAT_VAL(sd->dev));`
  - `log_device_debug_errno` (function, line 326) `log_device_debug_errno(d, r, "Failed to trigger 'change' event, ignoring: %m");`
  - `log_device_debug` (function, line 329) `log_device_debug(d, "Triggered synthetic event (ACTION=change, UUID=%s).", SD_ID128_TO_UUID_STRING(uuid));`
  - `env_file_fputs_assignment` (function, line 374) `env_file_fputs_assignment(f, "USER=", s->user->user_record->user_name);`
  - `RET_GATHER` (function, line 457) `RET_GATHER(r, k);`
  - `log_error` (function, line 589) `log_error("Failed to parse UID value %s for session %s.", uid, s->id);`
  - `seat_claim_position` (function, line 634) `seat_claim_position(s->seat, s, npos);`
  - `chvt` (function, line 756) `return chvt(s->vtnr);`
  - `SESSION_CLASS_IS_EARLY` (function, line 815) `SESSION_CLASS_IS_EARLY(s->class) ? NULL : "systemd-user-sessions.service"), user_record_home_directory(s->user->user_record), properties, error, &s->scope_job);`
  - `log_info` (function, line 843) `log_info("Session \"%s\" of user \"%s\" is idle, stopping.", s->id, s->user->user_record->user_name);`
  - `usec_add` (function, line 850) `usec_add(dual_timestamp_is_set(&ts) ? ts.monotonic : now(CLOCK_MONOTONIC), s->manager->stop_idle_session_usec));`
  - `log_struct` (function, line 908) `log_struct(s->class == SESSION_BACKGROUND ? LOG_DEBUG : LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_SESSION_START_STR), LOG_ITEM("SESSION_ID=%s", s->id), LOG_ITEM("USER_ID=%s", s->user->user_record->user_name`
  - `user_elect_display` (function, line 929) `user_elect_display(s->user);`
  - `log_warning_errno` (function, line 964) `log_warning_errno(r, "Failed to abandon session scope, ignoring: %s", bus_error_message(&error, r));`
  - `sd_bus_error_free` (function, line 965) `sd_bus_error_free(&error);`
  - `user_add_to_gc_queue` (function, line 1062) `user_add_to_gc_queue(s->user);`
  - `session_send_signal` (function, line 1065) `session_send_signal(s, false);`
  - `seat_save` (function, line 1072) `seat_save(s->seat);`
  - `sd_event_add_time_relative` (function, line 1101) `return sd_event_add_time_relative( s->manager->event, &s->timer_event_source, CLOCK_MONOTONIC, RELEASE_USEC, 0, release_timeout_callback, s);`
  - `dual_timestamp_now` (function, line 1223) `dual_timestamp_now(&s->idle_hint_timestamp);`
  - `manager_kill_unit` (function, line 1397) `return manager_kill_unit(s->manager, s->scope, KILL_ALL, signo, error);`
  - `pidref_kill` (function, line 1399) `case KILL_LEADER: return pidref_kill(&s->leader, signo);`
  - `assert_not_reached` (function, line 1402) `default: assert_not_reached();`
  - `sprintf` (function, line 1419) `sprintf(path, "/dev/tty%u", s->vtnr);`
  - `close_and_replace` (function, line 1425) `close_and_replace(s->vtfd, fd);`
  - `session_device_pause_all` (function, line 1533) `session_device_pause_all(s);`
  - `streq_ptr` (function, line 1548) `return streq_ptr(ASSERT_PTR(s)->controller, sender);`
  - `isempty` (function, line 1676) `return isempty(name) || streq(name, "self");`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 1689) `DEFINE_STRING_TABLE_LOOKUP(session_state, SessionState);`
  - `RELEASE_USEC` (macro, line 53) `#define RELEASE_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/devnum-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/login-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/override/signal.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-dbus.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind-varlink.h`, `src/login/logind.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/mkdir-label.h`, `src/shared/serialize.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/login/logind-session.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Session` (struct, line 99)
  - `SessionState` (enum, line 9)
  - `SessionClass` (enum, line 18)
  - `SessionType` (enum, line 71)
  - `KillWhom` (enum, line 84)
  - `TTYValidity` (enum, line 91)
  - `LIST_FIELDS` (function, line 164) `LIST_FIELDS(Session, sessions_by_user);`
  - `session_new` (function, line 170) `int session_new(Manager *m, const char *id, Session **ret);`
  - `session_free` (function, line 172) `Session* session_free(Session *s);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 173) `DEFINE_TRIVIAL_CLEANUP_FUNC(Session*, session_free);`
  - `session_set_user` (function, line 175) `void session_set_user(Session *s, User *u);`
  - `session_set_leader_consume` (function, line 177) `int session_set_leader_consume(Session *s, PidRef _leader);`
  - `session_may_gc` (function, line 178) `bool session_may_gc(Session *s, bool drop_not_started);`
  - `session_add_to_gc_queue` (function, line 179) `void session_add_to_gc_queue(Session *s);`
  - `session_activate` (function, line 180) `int session_activate(Session *s);`
  - `session_is_active` (function, line 181) `bool session_is_active(Session *s);`
  - `session_get_idle_hint` (function, line 182) `int session_get_idle_hint(Session *s, dual_timestamp *t);`
  - `session_set_idle_hint` (function, line 183) `int session_set_idle_hint(Session *s, bool b);`
  - `session_get_locked_hint` (function, line 184) `int session_get_locked_hint(Session *s);`
  - `session_set_locked_hint` (function, line 185) `int session_set_locked_hint(Session *s, bool b);`
  - `session_set_type` (function, line 186) `void session_set_type(Session *s, SessionType t);`
  - `session_set_class` (function, line 187) `void session_set_class(Session *s, SessionClass c);`
  - `session_set_display` (function, line 188) `int session_set_display(Session *s, const char *display);`
  - `session_set_tty` (function, line 189) `int session_set_tty(Session *s, const char *tty);`
  - `session_start` (function, line 190) `int session_start(Session *s, sd_bus_message *properties, sd_bus_error *error);`
  - `session_stop` (function, line 191) `int session_stop(Session *s, bool force);`
  - `session_finalize` (function, line 192) `int session_finalize(Session *s);`
  - `session_release` (function, line 193) `int session_release(Session *s);`
  - `session_save` (function, line 194) `int session_save(Session *s);`
  - `session_load` (function, line 195) `int session_load(Session *s);`
  - `session_kill` (function, line 196) `int session_kill(Session *s, KillWhom whom, int signo, sd_bus_error *error);`
  - `session_get_state` (function, line 197) `SessionState session_get_state(Session *s);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 199) `DECLARE_STRING_TABLE_LOOKUP(session_state, SessionState);`
  - `session_leave_vt` (function, line 209) `void session_leave_vt(Session *s);`
  - `session_is_controller` (function, line 211) `bool session_is_controller(Session *s, const char *sender);`
  - `session_set_controller` (function, line 213) `int session_set_controller(Session *s, const char *sender, bool force, bool prepare);`
  - `session_drop_controller` (function, line 214) `void session_drop_controller(Session *s);`
  - `session_job_pending` (function, line 215) `bool session_job_pending(Session *s);`
  - `session_send_create_reply` (function, line 217) `int session_send_create_reply(Session *s, const sd_bus_error *error);`
  - `session_is_self` (function, line 219) `bool session_is_self(const char *name);`
  - `session_is_auto` (function, line 221) `bool session_is_auto(const char *name);`
  - `SESSION_CLASS_IS_EARLY` (macro, line 37) `#define SESSION_CLASS_IS_EARLY(class)`
  - `SESSION_CLASS_WANTS_SCOPE` (macro, line 40) `#define SESSION_CLASS_WANTS_SCOPE(class)`
  - `SESSION_CLASS_WANTS_SERVICE_MANAGER` (macro, line 45) `#define SESSION_CLASS_WANTS_SERVICE_MANAGER(class)`
  - `SESSION_CLASS_PIN_USER` (macro, line 48) `#define SESSION_CLASS_PIN_USER(class)`
  - `SESSION_CLASS_CAN_IDLE` (macro, line 51) `#define SESSION_CLASS_CAN_IDLE(class)`
  - `SESSION_CLASS_CAN_LOCK` (macro, line 54) `#define SESSION_CLASS_CAN_LOCK(class)`
  - `SESSION_CLASS_CAN_DISPLAY` (macro, line 57) `#define SESSION_CLASS_CAN_DISPLAY(class)`
  - `SESSION_CLASS_CAN_STOP_ON_IDLE` (macro, line 60) `#define SESSION_CLASS_CAN_STOP_ON_IDLE(class)`
  - `SESSION_CLASS_CAN_TAKE_DEVICE` (macro, line 63) `#define SESSION_CLASS_CAN_TAKE_DEVICE(class)`
  - `SESSION_CLASS_CAN_CHANGE_TYPE` (macro, line 66) `#define SESSION_CLASS_CAN_CHANGE_TYPE(class)`
  - `SESSION_CLASS_IS_INHIBITOR_LIKE` (macro, line 69) `#define SESSION_CLASS_IS_INHIBITOR_LIKE(class)`
  - `SESSION_TYPE_IS_GRAPHICAL` (macro, line 81) `#define SESSION_TYPE_IS_GRAPHICAL(type)`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-utmp.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/test-login-tables.c`

## src/login/logind-user-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_uid` (function, line 22) `static int property_get_uid(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_gid` (function, line 39) `static int property_get_gid(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_name` (function, line 56) `static int property_get_name(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_display` (function, line 75) `static int property_get_display(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_sessions` (function, line 97) `static int property_get_sessions(
                sd_bus *bus,
                const char *path,
...`
  - `LIST_FOREACH` (function, line 116) `LIST_FOREACH(sessions_by_user, session, u->sessions)`
  - `property_get_idle_hint` (function, line 132) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 149) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_linger` (function, line 171) `static int property_get_linger(
                sd_bus *bus,
                const char *path,
  ...`
  - `bus_user_method_terminate` (function, line 191) `int bus_user_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_user_method_kill` (function, line 217) `int bus_user_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `user_object_find` (function, line 251) `static int user_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `user_bus_path` (function, line 294) `char* user_bus_path(User *u)`
  - `user_node_enumerator` (function, line 305) `static int user_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 316) `HASHMAP_FOREACH(user, m->users)`
  - `user_send_signal` (function, line 388) `int user_send_signal(User *u, bool new_user)`
  - `user_send_changed_strv` (function, line 405) `int user_send_changed_strv(User *u, char **properties)`
  - `assert` (function, line 33) `assert(bus);`
  - `sd_bus_message_append` (function, line 36) `return sd_bus_message_append(reply, "u", (uint32_t) u->user_record->uid);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 73) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", User, user_get_state, user_state_to_string);`
  - `sd_bus_message_close_container` (function, line 129) `return sd_bus_message_close_container(reply);`
  - `sd_bus_reply_method_return` (function, line 214) `return sd_bus_reply_method_return(message, NULL);`
  - `sd_bus_error_free` (function, line 270) `sd_bus_error_free(error);`
  - `sd_bus_emit_signal` (function, line 397) `return sd_bus_emit_signal( u->manager->bus, "/org/freedesktop/login1", "org.freedesktop.login1.Manager", new_user ? "UserNew" : "UserRemoved", "uo", (uint32_t) u->user_record->uid, p);`
  - `sd_bus_emit_properties_changed_strv` (function, line 417) `return sd_bus_emit_properties_changed_strv(u->manager->bus, p, "org.freedesktop.login1.User", properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/login/logind-dbus.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`

## src/login/logind-user-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `user_bus_path` (function, line 7) `char* user_bus_path(User *u);`
  - `user_send_signal` (function, line 9) `int user_send_signal(User *u, bool new_user);`
  - `user_send_changed_strv` (function, line 11) `int user_send_changed_strv(User *u, char **properties);`
  - `bus_user_method_terminate` (function, line 13) `int bus_user_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_user_method_kill` (function, line 15) `int bus_user_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `user_object` (variable, line 5) `extern const BusObjectImplementation user_object;`
  - `user_send_changed` (macro, line 12) `#define user_send_changed(u, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`

## src/login/logind-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_new` (function, line 41) `int user_new(Manager *m, UserRecord *ur, User **ret)`
  - `user_free` (function, line 106) `User *user_free(User *u)`
  - `user_save_internal` (function, line 145) `static int user_save_internal(User *u)`
  - `LIST_FOREACH` (function, line 199) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 210) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 224) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 238) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 252) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 266) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `user_save` (function, line 287) `int user_save(User *u)`
  - `user_load` (function, line 296) `int user_load(User *u)`
  - `user_start_runtime_dir` (function, line 340) `static int user_start_runtime_dir(User *u)`
  - `user_wants_service_manager` (function, line 360) `static bool user_wants_service_manager(const User *u)`
  - `user_start_service_manager` (function, line 373) `int user_start_service_manager(User *u)`
  - `update_slice_callback` (function, line 403) `static int update_slice_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `user_update_slice` (function, line 425) `static int user_update_slice(User *u)`
  - `FOREACH_ELEMENT` (function, line 461) `FOREACH_ELEMENT(st, settings)`
  - `user_start` (function, line 484) `int user_start(User *u)`
  - `user_stop_service` (function, line 536) `static void user_stop_service(User *u, bool force)`
  - `user_stop` (function, line 559) `int user_stop(User *u, bool force)`
  - `user_finalize` (function, line 589) `int user_finalize(User *u)`
  - `user_get_idle_hint` (function, line 623) `int user_get_idle_hint(User *u, dual_timestamp *t)`
  - `LIST_FOREACH` (function, line 629) `LIST_FOREACH(sessions_by_user, s, u->sessions)`
  - `user_check_linger_file` (function, line 661) `int user_check_linger_file(const User *u)`
  - `user_unit_active` (function, line 683) `static bool user_unit_active(User *u)`
  - `FOREACH_STRING` (function, line 690) `FOREACH_STRING(i, u->slice, u->runtime_dir_unit, u->service_manager_unit)`
  - `user_get_stop_delay` (function, line 703) `static usec_t user_get_stop_delay(User *u)`
  - `user_pinned_by_sessions` (function, line 715) `static bool user_pinned_by_sessions(User *u)`
  - `user_may_gc` (function, line 738) `bool user_may_gc(User *u, bool drop_not_started)`
  - `FOREACH_ARGUMENT` (function, line 772) `FOREACH_ARGUMENT(j, u->runtime_dir_job, u->service_manager_job)`
  - `user_add_to_gc_queue` (function, line 791) `void user_add_to_gc_queue(User *u)`
  - `user_get_state` (function, line 801) `UserState user_get_state(User *u)`
  - `LIST_FOREACH` (function, line 816) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `user_kill` (function, line 836) `int user_kill(User *u, int signo)`
  - `elect_display_filter` (function, line 842) `static bool elect_display_filter(Session *s)`
  - `elect_display_compare` (function, line 849) `static int elect_display_compare(Session *s1, Session *s2)`
  - `user_elect_display` (function, line 890) `void user_elect_display(User *u)`
  - `LIST_FOREACH` (function, line 897) `LIST_FOREACH(sessions_by_user, s, u->sessions)`
  - `user_stop_timeout_callback` (function, line 910) `static int user_stop_timeout_callback(sd_event_source *es, uint64_t usec, void *userdata)`
  - `user_update_last_session_timer` (function, line 918) `void user_update_last_session_timer(User *u)`
  - `config_parse_tmpfs_size` (function, line 979) `int config_parse_tmpfs_size(
                const char *unit,
                const char *filena...`
  - `config_parse_compat_user_tasks_max` (function, line 1021) `int config_parse_compat_user_tasks_max(
                const char *unit,
                const c...`
  - `assert` (function, line 46) `assert(m);`
  - `xsprintf` (function, line 73) `xsprintf(lu, UID_FMT, ur->uid);`
  - `sd_event_source_unref` (function, line 116) `sd_event_source_unref(u->timer_event_source);`
  - `free` (function, line 121) `free(u->service_manager_job);`
  - `user_record_unref` (function, line 140) `user_record_unref(u->user_record);`
  - `mfree` (function, line 142) `return mfree(u);`
  - `fprintf` (function, line 164) `fprintf(f, "# This is private data. Do not parse.\n" "NAME=%s\n" "STATE=%s\n" /* friendly user-facing state */ "STOPPING=%s\n" /* low-level state */ "GC_MODE=%s\n", u->user_record->user_name, user_sta`
  - `env_file_fputs_assignment` (function, line 177) `env_file_fputs_assignment(f, "RUNTIME=", u->runtime_path);`
  - `fputs` (function, line 196) `fputs("SESSIONS=", f);`
  - `fputc` (function, line 202) `else fputc(' ', f);`
  - `log_error_errno` (function, line 396) `return log_error_errno(r, "Failed to start user service '%s': %s", u->service_manager_unit, bus_error_message(&error, r));`
  - `_cleanup_` (function, line 405) `_cleanup_(user_record_unrefp) UserRecord *ur = ASSERT_PTR(userdata);`
  - `log_warning_errno` (function, line 414) `log_warning_errno(r, "Failed to update slice of %s, ignoring: %s", ur->user_name, bus_error_message(e, r));`
  - `log_debug` (function, line 421) `log_debug("Successfully set slice parameters of %s.", ur->user_name);`
  - `user_record_ref` (function, line 480) `user_record_ref(u->user_record);`
  - `user_send_signal` (function, line 526) `user_send_signal(u, true);`
  - `assert_not_reached` (function, line 733) `default: assert_not_reached();`
  - `LIST_PREPEND` (function, line 797) `LIST_PREPEND(gc_queue, u->manager->user_gc_queue, u);`
  - `manager_kill_unit` (function, line 839) `return manager_kill_unit(u->manager, u->slice, KILL_ALL, signo, NULL);`
  - `usec_add` (function, line 951) `usec_add(u->last_session_timestamp, user_stop_delay), 0, user_stop_timeout_callback, u);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 970) `DEFINE_STRING_TABLE_LOOKUP(user_state, UserState);`
  - `log_syntax` (function, line 1012) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse size value '%s', ignoring: %m", rvalue);`
  - `log_info` (function, line 1041) `log_info("Hint: try creating /etc/systemd/system/user-.slice.d/50-limits.conf with:\n" " [Slice]\n" " TasksMax=%s", rvalue);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/login/logind-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/clean-ipc.h`, `src/shared/mkdir-label.h`, `src/shared/serialize.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/login/logind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `User` (struct, line 26)
  - `UserState` (enum, line 8)
  - `UserGCMode` (enum, line 19)
  - `LIST_HEAD` (function, line 60) `LIST_HEAD(Session, sessions);`
  - `LIST_FIELDS` (function, line 62) `LIST_FIELDS(User, gc_queue);`
  - `user_new` (function, line 64) `int user_new(Manager *m, UserRecord *ur, User **ret);`
  - `user_free` (function, line 66) `User *user_free(User *u);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 67) `DEFINE_TRIVIAL_CLEANUP_FUNC(User*, user_free);`
  - `user_start_service_manager` (function, line 69) `int user_start_service_manager(User *u);`
  - `user_start` (function, line 71) `int user_start(User *u);`
  - `user_may_gc` (function, line 72) `bool user_may_gc(User *u, bool drop_not_started);`
  - `user_add_to_gc_queue` (function, line 74) `void user_add_to_gc_queue(User *u);`
  - `user_stop` (function, line 75) `int user_stop(User *u, bool force);`
  - `user_finalize` (function, line 76) `int user_finalize(User *u);`
  - `user_get_state` (function, line 77) `UserState user_get_state(User *u);`
  - `user_get_idle_hint` (function, line 78) `int user_get_idle_hint(User *u, dual_timestamp *t);`
  - `user_save` (function, line 79) `int user_save(User *u);`
  - `user_load` (function, line 80) `int user_load(User *u);`
  - `user_kill` (function, line 81) `int user_kill(User *u, int signo);`
  - `user_check_linger_file` (function, line 82) `int user_check_linger_file(const User *u);`
  - `user_elect_display` (function, line 83) `void user_elect_display(User *u);`
  - `user_update_last_session_timer` (function, line 84) `void user_update_last_session_timer(User *u);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 85) `DECLARE_STRING_TABLE_LOOKUP(user_state, UserState);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 89) `CONFIG_PARSER_PROTOTYPE(config_parse_compat_user_tasks_max);`
- Depends on: `src/basic/list.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/test-login-tables.c`

## src/login/logind-utmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_read_utmp` (function, line 14) `int manager_read_utmp(Manager *m)`
  - `manager_dispatch_utmp` (function, line 93) `static int manager_dispatch_utmp(sd_event_source *s, const struct inotify_event *event, void *use...`
  - `manager_connect_utmp` (function, line 105) `void manager_connect_utmp(Manager *m)`
  - `manager_reconnect_utmp` (function, line 136) `void manager_reconnect_utmp(Manager *m)`
  - `assert` (function, line 17) `assert(m);`
  - `_cleanup_` (function, line 21) `_unused_ _cleanup_(utxent_cleanup) bool utmpx = utxent_start();`
  - `log_debug` (function, line 72) `log_debug("Session '%s' has inconsistent TTY information, dropping TTY information.", s->id);`
  - `session_save` (function, line 73) `session_save(s);`
  - `detection` (function, line 119) `* detection (which, for tty sessions, relies on the TTY used) */ r = sd_event_add_inotify(m->event, &s, UTMPX_FILE, IN_MODIFY|IN_MOVE_SELF|IN_DELETE_SELF|IN_ATTRIB, manager_dispatch_utmp, m);`
  - `sd_event_source_unref` (function, line 131) `sd_event_source_unref(m->utmp_event_source);`
- Depends on: `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/login/logind-session.h`, `src/login/logind-utmp.h`, `src/login/logind.h`, `src/shared/utmp-wtmp.h`, `src/systemd/sd-event.h`

## src/login/logind-utmp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_read_utmp` (function, line 5) `int manager_read_utmp(Manager *m);`
  - `manager_connect_utmp` (function, line 7) `void manager_connect_utmp(Manager *m);`
  - `manager_reconnect_utmp` (function, line 8) `void manager_reconnect_utmp(Manager *m);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-dbus.c`, `src/login/logind-utmp.c`, `src/login/logind.c`

## src/login/logind-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CreateSessionParameters` (struct, line 135)
  - `uid` (type_alias, line 134) `typedef struct CreateSessionParameters { uid_t uid;`
  - `manager_varlink_get_session_by_peer` (function, line 25) `static int manager_varlink_get_session_by_peer(
                Manager *m,
                sd_va...`
  - `manager_varlink_get_session_by_name` (function, line 74) `static int manager_varlink_get_session_by_name(
                Manager *m,
                sd_va...`
  - `session_send_create_reply_varlink` (function, line 99) `int session_send_create_reply_varlink(Session *s, const sd_bus_error *error)`
  - `create_session_parameters_done` (function, line 151) `static void create_session_parameters_done(CreateSessionParameters *p)`
  - `vl_method_create_session` (function, line 156) `static int vl_method_create_session(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `vl_method_release_session` (function, line 301) `static int vl_method_release_session(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `manager_varlink_init` (function, line 338) `int manager_varlink_init(Manager *m, int fd)`
  - `manager_varlink_done` (function, line 391) `void manager_varlink_done(Manager *m)`
  - `assert` (function, line 33) `assert(m);`
  - `log_debug_errno` (function, line 53) `log_debug_errno(r, "Failed to acquire session of peer, trying to find owner UID: %m");`
  - `manager_create_session` (function, line 104) `* finishes where manager_create_session() left off. */ _cleanup_(sd_varlink_unrefp) sd_varlink *vl = TAKE_PTR(s->create_link);`
  - `log_debug` (function, line 112) `log_debug("Sending Varlink reply about created session: " "id=%s uid=" UID_FMT " runtime_path=%s seat=%s vtnr=%u", s->id, s->user->user_record->uid, s->user->runtime_path, s->seat ? s->seat->id : "", `
  - `sd_varlink_replybo` (function, line 120) `return sd_varlink_replybo( vl, SD_JSON_BUILD_PAIR_STRING("Id", s->id), SD_JSON_BUILD_PAIR_STRING("RuntimePath", s->user->runtime_path), SD_JSON_BUILD_PAIR_UNSIGNED("UID", s->user->user_record->uid), S`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 131) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_session_class, SessionClass, session_class_from_string);`
  - `pidref_done` (function, line 153) `pidref_done(&p->pid);`
  - `strv_free` (function, line 154) `strv_free(p->extra_device_access);`
  - `sd_varlink_reply` (function, line 335) `return sd_varlink_reply(link, NULL);`
  - `TAKE_FD` (function, line 381) `TAKE_FD(fd_close);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/login/logind-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind-varlink.h`, `src/login/logind.h`, `src/shared/user-record.h`, `src/shared/varlink-io.systemd.Login.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/login/logind-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 5) `int manager_varlink_init(Manager *m, int fd);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
  - `session_send_create_reply_varlink` (function, line 8) `int session_send_create_reply_varlink(Session *s, const sd_bus_error *error);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-session.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `when_wall` (function, line 15) `static usec_t when_wall(usec_t n, usec_t elapse)`
  - `logind_wall_tty_filter` (function, line 34) `bool logind_wall_tty_filter(const char *tty, bool is_local, void *userdata)`
  - `warn_wall` (function, line 53) `static int warn_wall(Manager *m, usec_t n)`
  - `wall_message_timeout_handler` (function, line 89) `static int wall_message_timeout_handler(
                        sd_event_source *s,
            ...`
  - `manager_setup_wall_message_timer` (function, line 119) `int manager_setup_wall_message_timer(Manager *m)`
  - `assert` (function, line 37) `assert(handle_action_valid(m->scheduled_shutdown_action));`
  - `log_oom` (function, line 69) `log_oom();`
  - `log_struct` (function, line 77) `log_struct(level, LOG_MESSAGE("%s", l), LOG_ITEM("ACTION=%s", handle_action_to_string(m->scheduled_shutdown_action)), LOG_MESSAGE_ID(SD_MESSAGE_SHUTDOWN_SCHEDULED_STR), username ? "OPERATOR=%s" : NULL`
  - `log_error_errno` (function, line 155) `return log_error_errno(r, "Failed to set up wall message timer: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind.h`, `src/shared/wall.h`, `src/systemd/sd-messages.h`

## src/login/logind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 58) `static int manager_new(Manager **ret)`
  - `manager_free` (function, line 114) `static Manager* manager_free(Manager *m)`
  - `manager_enumerate_devices` (function, line 182) `static int manager_enumerate_devices(Manager *m)`
  - `FOREACH_DEVICE` (function, line 201) `FOREACH_DEVICE(e, d)`
  - `manager_enumerate_buttons` (function, line 210) `static int manager_enumerate_buttons(Manager *m)`
  - `FOREACH_DEVICE` (function, line 235) `FOREACH_DEVICE(e, d)`
  - `manager_enumerate_seats` (function, line 244) `static int manager_enumerate_seats(Manager *m)`
  - `FOREACH_DIRENT` (function, line 262) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_linger_users` (function, line 282) `static int manager_enumerate_linger_users(Manager *m)`
  - `FOREACH_DIRENT` (function, line 296) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_users` (function, line 317) `static int manager_enumerate_users(Manager *m)`
  - `FOREACH_DIRENT` (function, line 335) `FOREACH_DIRENT(de, d, return -errno)`
  - `parse_fdname` (function, line 363) `static int parse_fdname(const char *fdname, char **ret_session_id, dev_t *ret_devno)`
  - `deliver_session_device_fd` (function, line 408) `static int deliver_session_device_fd(Session *s, const char *fdname, int fd, dev_t devno)`
  - `deliver_session_leader_fd_consume` (function, line 443) `static int deliver_session_leader_fd_consume(Session *s, const char *fdname, int fd_consume)`
  - `manager_attach_session_fd_one_consume` (function, line 498) `static int manager_attach_session_fd_one_consume(Manager *m, const char *fdname, int fd)`
  - `manager_enumerate_sessions` (function, line 537) `static int manager_enumerate_sessions(Manager *m)`
  - `FOREACH_DIRENT` (function, line 552) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_fds` (function, line 575) `static int manager_enumerate_fds(Manager *m, int *ret_varlink_fd)`
  - `manager_enumerate_inhibitors` (function, line 604) `static int manager_enumerate_inhibitors(Manager *m)`
  - `FOREACH_DIRENT` (function, line 618) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_dispatch_seat_udev` (function, line 637) `static int manager_dispatch_seat_udev(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_dispatch_device_udev` (function, line 658) `static int manager_dispatch_device_udev(sd_device_monitor *monitor, sd_device *device, void *user...`
  - `manager_dispatch_uaccess_udev` (function, line 687) `static int manager_dispatch_uaccess_udev(sd_device_monitor *monitor, sd_device *device, void *use...`
  - `manager_dispatch_vcsa_udev` (function, line 716) `static int manager_dispatch_vcsa_udev(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_dispatch_button_udev` (function, line 739) `static int manager_dispatch_button_udev(sd_device_monitor *monitor, sd_device *device, void *user...`
  - `manager_dispatch_console` (function, line 751) `static int manager_dispatch_console(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_reserve_vt` (function, line 761) `static int manager_reserve_vt(Manager *m)`
  - `manager_connect_bus` (function, line 784) `static int manager_connect_bus(Manager *m)`
  - `manager_vt_switch` (function, line 840) `static int manager_vt_switch(sd_event_source *src, const struct signalfd_siginfo *si, void *data)`
  - `LIST_FOREACH` (function, line 892) `else
                LIST_FOREACH(sessions_by_seat, iter, m->seat0->sessions)
                   ...`
  - `manager_connect_console` (function, line 901) `static int manager_connect_console(Manager *m)`
  - `manager_connect_udev` (function, line 951) `static int manager_connect_udev(Manager *m)`
  - `FOREACH_STRING` (function, line 983) `FOREACH_STRING(s, "input", "graphics", "drm")`
  - `manager_gc` (function, line 1067) `static void manager_gc(Manager *m, bool drop_not_started)`
  - `manager_dispatch_idle_action` (function, line 1114) `static int manager_dispatch_idle_action(sd_event_source *s, uint64_t t, void *userdata)`
  - `manager_dispatch_reload_signal` (function, line 1187) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_startup` (function, line 1204) `static int manager_startup(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1300) `HASHMAP_FOREACH(inhibitor, m->inhibitors)`
  - `manager_run` (function, line 1318) `static int manager_run(Manager *m)`
  - `run` (function, line 1344) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 51) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(device_hash_ops, char, string_hash_func, string_compare_func, Device, device_free);`
  - `assert` (function, line 62) `assert(ret);`
  - `dual_timestamp_now` (function, line 106) `dual_timestamp_now(&m->init_ts);`
  - `manager_reset_config` (function, line 108) `manager_reset_config(m);`
  - `hashmap_free` (function, line 118) `hashmap_free(m->devices);`
  - `sd_event_source_unref` (function, line 134) `sd_event_source_unref(m->idle_action_event_source);`
  - `safe_close` (function, line 149) `safe_close(m->console_active_fd);`
  - `sd_device_monitor_unref` (function, line 151) `sd_device_monitor_unref(m->device_seat_monitor);`
  - `manager_varlink_done` (function, line 162) `manager_varlink_done(m);`
  - `sd_bus_flush_close_unref` (function, line 164) `sd_bus_flush_close_unref(m->bus);`
  - `sd_event_unref` (function, line 166) `sd_event_unref(m->event);`
  - `strv_free` (function, line 169) `strv_free(m->kill_only_users);`
  - `free` (function, line 172) `free(m->scheduled_shutdown_tty);`
  - `mfree` (function, line 179) `return mfree(m);`
  - `RET_GATHER` (function, line 205) `RET_GATHER(r, manager_process_seat_device(m, d));`
  - `log_error_errno` (function, line 259) `return log_error_errno(errno, "Failed to open %s: %m", "/run/systemd/seats/");`
  - `user_add_to_gc_queue` (function, line 355) `user_add_to_gc_queue(u);`
  - `log_debug` (function, line 436) `log_debug("Attaching session device fd '%s' [" DEVNUM_FORMAT_STR "] to session '%s'.", fdname, DEVNUM_FORMAT_VAL(devno), s->id);`
  - `session_device_attach_fd` (function, line 439) `session_device_attach_fd(sd, fd, s->was_active);`
  - `log_warning` (function, line 463) `log_warning("Got leader pidfd for session '%s' which mismatches with the deserialized process, resetting with pidfd.", s->id);`
  - `log_warning_errno` (function, line 476) `log_warning_errno(r, r == -ESRCH ? "Leader of session '%s' is gone while deserializing." : "Failed to create reference to leader of session '%s': %m", s->id);`
  - `TAKE_FD` (function, line 482) `TAKE_FD(fd);`
  - `close_and_notify_warn` (function, line 493) `fail_close: close_and_notify_warn(TAKE_FD(fd), fdname);`
  - `session_add_to_gc_queue` (function, line 565) `session_add_to_gc_queue(s);`
  - `log_device_debug_errno` (function, line 728) `log_device_debug_errno(device, r, "Failed to check device sysname, ignoring: %m");`
  - `seat_read_active_vt` (function, line 757) `seat_read_active_vt(m->seat0);`
  - `wrong` (function, line 852) `* notion of the active VT might be wrong (for instance if the switch * happens while we setup VT_PROCESS). Therefore, read the current VT * first and then use s->active->vtnr as reference. Note that t`
  - `session_leave_vt` (function, line 895) `session_leave_vt(iter);`
  - `assert_se` (function, line 942) `assert_se(ignore_signals(SIGRTMIN + 1) >= 0);`
  - `seat_stop` (function, line 1079) `seat_stop(seat, /* force= */ false);`
  - `seat_free` (function, line 1080) `seat_free(seat);`
  - `session_free` (function, line 1096) `session_free(session);`
  - `user_free` (function, line 1110) `user_free(user);`
  - `log_info` (function, line 1151) `else log_info("System idle. Will %s now.", handle_action_verb_to_string(m->idle_action));`
  - `manager_handle_action` (function, line 1153) `manager_handle_action(m, /* inhibit_key= */ 0, m->idle_action, /* ignore_inhibited= */ false, is_edge, /* action_seat= */ NULL);`
  - `manager_connect_utmp` (function, line 1221) `manager_connect_utmp(m);`
  - `manager_load_scheduled_shutdown` (function, line 1279) `manager_load_scheduled_shutdown(m);`
  - `manager_read_utmp` (function, line 1289) `manager_read_utmp(m);`
  - `inhibitor_stop` (function, line 1306) `inhibitor_stop(inhibitor);`
  - `inhibitor_free` (function, line 1307) `inhibitor_free(inhibitor);`
  - `log_set_facility` (function, line 1349) `log_set_facility(LOG_AUTH);`
  - `log_setup` (function, line 1351) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 1355) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 1361) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1388) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-button.h`, `src/login/logind-dbus.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind-utmp.h`, `src/login/logind-varlink.h`, `src/login/logind.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`

## src/login/logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 11)
  - `LIST_HEAD` (function, line 23) `LIST_HEAD(Seat, seat_gc_queue);`
  - `manager_reset_config` (function, line 142) `void manager_reset_config(Manager *m);`
  - `manager_parse_config_file` (function, line 144) `int manager_parse_config_file(Manager *m);`
  - `manager_add_device` (function, line 145) `int manager_add_device(Manager *m, const char *sysfs, bool master, Device **ret_device);`
  - `manager_add_button` (function, line 147) `int manager_add_button(Manager *m, const char *name, Button **ret_button);`
  - `manager_add_seat` (function, line 148) `int manager_add_seat(Manager *m, const char *id, Seat **ret_seat);`
  - `manager_add_session` (function, line 149) `int manager_add_session(Manager *m, const char *id, Session **ret_session);`
  - `manager_add_user` (function, line 150) `int manager_add_user(Manager *m, UserRecord *ur, User **ret_user);`
  - `manager_add_user_by_name` (function, line 151) `int manager_add_user_by_name(Manager *m, const char *name, User **ret_user);`
  - `manager_add_user_by_uid` (function, line 152) `int manager_add_user_by_uid(Manager *m, uid_t uid, User **ret_user);`
  - `manager_add_inhibitor` (function, line 153) `int manager_add_inhibitor(Manager *m, const char* id, Inhibitor **ret_inhibitor);`
  - `manager_process_seat_device` (function, line 154) `int manager_process_seat_device(Manager *m, sd_device *d);`
  - `manager_process_button_device` (function, line 156) `int manager_process_button_device(Manager *m, sd_device *d, Button **ret_button);`
  - `manager_spawn_autovt` (function, line 157) `int manager_spawn_autovt(Manager *m, unsigned vtnr);`
  - `manager_shall_kill` (function, line 159) `bool manager_shall_kill(Manager *m, const char *user);`
  - `manager_get_idle_hint` (function, line 161) `int manager_get_idle_hint(Manager *m, dual_timestamp *t);`
  - `manager_get_user_by_pid` (function, line 163) `int manager_get_user_by_pid(Manager *m, pid_t pid, User **ret);`
  - `manager_get_session_by_pidref` (function, line 165) `int manager_get_session_by_pidref(Manager *m, const PidRef *pid, Session **ret);`
  - `manager_get_session_by_leader` (function, line 166) `int manager_get_session_by_leader(Manager *m, const PidRef *pid, Session **ret);`
  - `manager_is_lid_closed` (function, line 167) `bool manager_is_lid_closed(Manager *m);`
  - `manager_is_docked_or_external_displays` (function, line 169) `bool manager_is_docked_or_external_displays(Manager *m);`
  - `manager_is_on_external_power` (function, line 170) `bool manager_is_on_external_power(void);`
  - `manager_all_buttons_ignored` (function, line 171) `bool manager_all_buttons_ignored(Manager *m);`
  - `logind_gperf_lookup` (function, line 174) `const struct ConfigPerfItem* logind_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `manager_set_lid_switch_ignore` (function, line 175) `int manager_set_lid_switch_ignore(Manager *m, usec_t until);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 177) `CONFIG_PARSER_PROTOTYPE(config_parse_n_autovts);`
  - `manager_setup_wall_message_timer` (function, line 180) `int manager_setup_wall_message_timer(Manager *m);`
  - `logind_wall_tty_filter` (function, line 182) `bool logind_wall_tty_filter(const char *tty, bool is_local, void *userdata);`
  - `manager_read_efi_boot_loader_entries` (function, line 183) `int manager_read_efi_boot_loader_entries(Manager *m);`
- Depends on: `src/basic/list.h`, `src/login/logind-action.h`, `src/login/logind-forward.h`, `src/shared/calendarspec.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-brightness.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-inhibit.c`, `src/login/logind-polkit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-utmp.c`, `src/login/logind-varlink.c`, `src/login/logind-wall.c`, `src/login/logind.c`

## src/login/pam_systemd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionContext` (struct, line 808)
  - `parse_caps` (function, line 57) `static int parse_caps(
                pam_handle_t *pamh,
                const char *value,
   ...`
  - `parse_argv` (function, line 113) `static int parse_argv(
                pam_handle_t *pamh,
                int argc, const char *...`
  - `acquire_user_record` (function, line 180) `static int acquire_user_record(pam_handle_t *pamh, UserRecord **ret_record)`
  - `display_is_local` (function, line 259) `static bool display_is_local(const char *display)`
  - `socket_from_display` (function, line 267) `static int socket_from_display(const char *display)`
  - `get_seat_from_display` (function, line 319) `static int get_seat_from_display(const char *display, const char **seat, uint32_t *vtnr)`
  - `append_session_memory_max` (function, line 365) `static int append_session_memory_max(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_runtime_max_sec` (function, line 391) `static int append_session_runtime_max_sec(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_tasks_max` (function, line 411) `static int append_session_tasks_max(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_cpu_weight` (function, line 431) `static int append_session_cpu_weight(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_io_weight` (function, line 450) `static int append_session_io_weight(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `getenv_harder` (function, line 469) `static const char* getenv_harder(pam_handle_t *pamh, const char *key, const char *fallback)`
  - `getenv_harder_bool` (function, line 496) `static bool getenv_harder_bool(pam_handle_t *pamh, const char *key, bool fallback)`
  - `getenv_harder_uint32` (function, line 518) `static uint32_t getenv_harder_uint32(pam_handle_t *pamh, const char *key, uint32_t fallback)`
  - `update_environment` (function, line 540) `static int update_environment(pam_handle_t *pamh, const char *key, const char *value)`
  - `propagate_credential_to_environment` (function, line 573) `static int propagate_credential_to_environment(pam_handle_t *pamh, bool debug, const char *creden...`
  - `validate_runtime_directory` (function, line 598) `static bool validate_runtime_directory(pam_handle_t *pamh, const char *path, uid_t uid)`
  - `pam_putenv_and_log` (function, line 638) `static int pam_putenv_and_log(pam_handle_t *pamh, const char *e, bool debug)`
  - `apply_user_record_settings` (function, line 653) `static int apply_user_record_settings(
                pam_handle_t *pamh,
                UserRe...`
  - `STRV_FOREACH` (function, line 670) `STRV_FOREACH(i, ur->environment)`
  - `pick_default_capability_ambient_set` (function, line 792) `static uint64_t pick_default_capability_ambient_set(
                UserRecord *ur,
            ...`
  - `session_context_done` (function, line 829) `static void session_context_done(SessionContext *c)`
  - `create_session_message` (function, line 833) `static int create_session_message(
                sd_bus *bus,
                pam_handle_t *pam...`
  - `session_context_mangle` (function, line 918) `static void session_context_mangle(
                pam_handle_t *pamh,
                SessionCo...`
  - `can_use_varlink` (function, line 1056) `static bool can_use_varlink(const SessionContext *c)`
  - `register_session` (function, line 1066) `static int register_session(
                pam_handle_t *pamh,
                SessionContext *...`
  - `import_shell_credentials` (function, line 1366) `static int import_shell_credentials(pam_handle_t *pamh, bool debug)`
  - `STRV_FOREACH_PAIR` (function, line 1378) `STRV_FOREACH_PAIR(k, v, propagate)`
  - `mkdir_chown_open_directory` (function, line 1387) `static int mkdir_chown_open_directory(
                int parent_fd,
                const char ...`
  - `make_area_runtime_directory` (function, line 1444) `static int make_area_runtime_directory(
                pam_handle_t *pamh,
                UserR...`
  - `export_legacy_dbus_address` (function, line 1480) `static int export_legacy_dbus_address(pam_handle_t *pamh, const char *runtime)`
  - `setup_runtime_directory` (function, line 1512) `static int setup_runtime_directory(
                pam_handle_t *pamh,
                UserRecor...`
  - `setup_environment` (function, line 1552) `static int setup_environment(
                pam_handle_t *pamh,
                UserRecord *ur,...`
  - `open_osc_context` (function, line 1622) `static int open_osc_context(pam_handle_t *pamh, const char *session_type, UserRecord *ur, bool de...`
  - `close_osc_context` (function, line 1693) `static int close_osc_context(pam_handle_t *pamh, bool debug)`
  - `pam_sm_open_session` (function, line 1743) `_public_ PAM_EXTERN int pam_sm_open_session(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_close_session` (function, line 1840) `_public_ PAM_EXTERN int pam_sm_close_session(
                pam_handle_t *pamh,
               ...`
  - `assert` (function, line 65) `assert(pamh);`
  - `pam_syslog` (function, line 91) `pam_syslog(pamh, LOG_WARNING, "Unknown capability, ignoring: %s", s);`
  - `pam_syslog_errno` (function, line 230) `pam_syslog_errno(pamh, LOG_ERR, r, "Failed to get user record: %m");`
  - `TAKE_PTR` (function, line 247) `TAKE_PTR(formatted);`
  - `ascii_isdigit` (function, line 265) `ascii_isdigit(display[1]);`
  - `memcpy` (function, line 290) `memcpy(c, display+1, k);`
  - `sd_bus_message_append` (function, line 388) `return sd_bus_message_append(m, "(sv)", "MemoryMax", "t", val);`
  - `pam_debug_syslog_errno` (function, line 587) `pam_debug_syslog_errno(pamh, debug, r, "Failed to read credential '%s', ignoring: %m", credential);`
  - `pam_debug_syslog` (function, line 649) `pam_debug_syslog(pamh, debug, "PAM environment variable %s set based on user record.", e);`
  - `umask` (function, line 667) `umask(ur->umask);`
  - `strv_free` (function, line 831) `strv_free(c->extra_device_access);`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 1144) `SD_JSON_BUILD_PAIR_UNSIGNED("UID", ur->uid), JSON_BUILD_PAIR_PIDREF("PID", &pidref), JSON_BUILD_PAIR_STRING_NON_EMPTY("Service", c->service), SD_JSON_BUILD_PAIR("Type", JSON_BUILD_STRING_UNDERSCORIFY(`
  - `sd_bus_error_free` (function, line 1231) `sd_bus_error_free(&error);`
  - `TAKE_FD` (function, line 1288) `TAKE_FD(fd);`
  - `xsprintf` (function, line 1338) `xsprintf(buf, "%u", real_vtnr);`
  - `pam_info` (function, line 1583) `pam_info(pamh, "Path '%s' of requested user area '%s' is not accessible, reverting to regular home directory.", j, area);`
  - `it` (function, line 1599) `* going to invalidate it (if it points into the environment block), via the * update_environment() call below */ area_copy = strdup(area);`
  - `pam_getenv` (function, line 1660) `pam_getenv(pamh, "XDG_SESSION_ID"), &osc, &osc_id);`
  - `pam_log_setup` (function, line 1756) `pam_log_setup();`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 1885) `SD_JSON_BUILD_PAIR_STRING("Id", id));`
  - `LOGIN_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 55) `#define LOGIN_SLOW_BUS_CALL_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/locale-util.h`, `src/basic/login-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/cgroup-setup.h`, `src/shared/creds-util.h`, `src/shared/osc-context.h`, `src/shared/pam-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`

## src/login/pam_systemd_loadkey.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pam_sm_authenticate` (function, line 12) `_public_ PAM_EXTERN int pam_sm_authenticate(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_setcred` (function, line 90) `_public_ PAM_EXTERN int pam_sm_setcred(
                pam_handle_t *pamh,
                int f...`
  - `assert` (function, line 19) `assert(pamh);`
  - `pam_log_setup` (function, line 25) `pam_log_setup();`
  - `pam_syslog` (function, line 43) `else pam_syslog(pamh, LOG_WARNING, "Unknown parameter '%s', ignoring.", argv[i]);`
  - `pam_debug_syslog` (function, line 46) `pam_debug_syslog(pamh, debug, "pam-systemd-loadkey: initializing...");`
  - `pam_syslog_errno` (function, line 61) `return pam_syslog_errno(pamh, LOG_ERR, errno, "Failed to look up the key: %m");`
- Depends on: `src/basic/keyring-util.h`, `src/basic/nulstr-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/pam-util.h`

## src/login/sysfs-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_sysfs_one` (function, line 13) `static int show_sysfs_one(
                const char *seat,
                sd_device **dev_list...`
  - `show_sysfs` (function, line 125) `int show_sysfs(const char *seat, const char *prefix, unsigned n_columns, OutputFlags flags)`
  - `assert` (function, line 26) `assert(seat);`
  - `printf` (function, line 90) `printf("%s%s%s\n", prefix, glyph(lookahead < n_dev ? GLYPH_TREE_BRANCH : GLYPH_TREE_RIGHT), k);`
  - `free` (function, line 99) `free(k);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/sysfs-show.h`, `src/systemd/sd-device.h`

## src/login/sysfs-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `show_sysfs` (function, line 6) `int show_sysfs(const char *seat, const char *prefix, unsigned columns, OutputFlags flags);`
- Depends on: `src/shared/output-mode.h`, `src/shared/shared-forward.h`
- Imported by: `src/login/loginctl.c`, `src/login/sysfs-show.c`

## src/login/test-inhibit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibit` (function, line 11) `static int inhibit(sd_bus *bus, const char *what)`
  - `print_inhibitors` (function, line 28) `static void print_inhibitors(sd_bus *bus)`
  - `main` (function, line 53) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 20) `assert_se(r >= 0);`
  - `fcntl` (function, line 25) `return fcntl(fd, F_DUPFD_CLOEXEC, 3);`
  - `printf` (function, line 44) `printf("what=<%s> who=<%s> why=<%s> mode=<%s> uid=<%"PRIu32"> pid=<%"PRIu32">\n", what, who, why, mode, uid, pid);`
  - `test_setup_logging` (function, line 58) `test_setup_logging(LOG_DEBUG);`
  - `safe_close` (function, line 73) `safe_close(fd1);`
  - `sleep` (function, line 75) `sleep(1);`
- Depends on: `src/basic/fd-util.h`, `src/include/override/fcntl.h`, `src/shared/bus-locator.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/login/test-login-shared.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(session_id_valid)`
  - `assert_se` (function, line 7) `assert_se(session_id_valid("c1"));`
  - `DEFINE_TEST_MAIN` (function, line 14) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/login-util.h`, `src/shared/tests.h`

## src/login/test-login-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_sleep_handle_action` (function, line 9) `static void test_sleep_handle_action(void)`
  - `main` (function, line 23) `int main(int argc, char **argv)`
  - `assert_se` (function, line 14) `assert_se(data = handle_action_lookup(action));`
  - `test_setup_logging` (function, line 25) `test_setup_logging(LOG_DEBUG);`
  - `test_table` (function, line 26) `test_table(HandleAction, handle_action, HANDLE_ACTION);`
- Depends on: `src/login/logind-action.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/shared/sleep-config.h`, `src/shared/test-tables.h`, `src/shared/tests.h`

## src/login/test-session-properties.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ELEMENT` (function, line 44) `FOREACH_ELEMENT(i, types)`
  - `intro` (function, line 175) `static int intro(void)`
  - `assert_se` (function, line 30) `assert_se(sd_bus_open_system(&bus) >= 0);`
  - `sd_bus_error_free` (function, line 52) `sd_bus_error_free(&error);`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 191) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-locator.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/login/user-runtime-dir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_runtime_dir_properties` (function, line 33) `static int acquire_runtime_dir_properties(uint64_t *ret_size, uint64_t *ret_inodes)`
  - `user_mkdir_runtime_path` (function, line 68) `static int user_mkdir_runtime_path(
                const char *runtime_path,
                uid...`
  - `do_mount` (function, line 134) `static int do_mount(UserRecord *ur)`
  - `user_remove_runtime_path` (function, line 154) `static int user_remove_runtime_path(const char *runtime_path)`
  - `do_umount` (function, line 177) `static int do_umount(const char *user)`
  - `apply_tmpfs_quota` (function, line 200) `static int apply_tmpfs_quota(
                char **paths,
                uid_t uid,
          ...`
  - `STRV_FOREACH` (function, line 211) `STRV_FOREACH(p, paths)`
  - `do_tmpfs_quota` (function, line 302) `static int do_tmpfs_quota(UserRecord *ur)`
  - `run` (function, line 326) `static int run(int argc, char *argv[])`
  - `assert` (function, line 39) `assert(ret_size);`
  - `log_warning_errno` (function, line 49) `log_warning_errno(r, "Failed to acquire runtime directory size, ignoring: %s", bus_error_message(&error, r));`
  - `sd_bus_error_free` (function, line 50) `sd_bus_error_free(&error);`
  - `xsprintf` (function, line 95) `xsprintf(options, "mode=0700,uid=" UID_FMT ",gid=" GID_FMT ",size=%" PRIu64 ",nr_inodes=%" PRIu64 "%s", uid, gid, runtime_dir_size, runtime_dir_inodes, mac_smack_use() ? ",smackfsroot=*" : "");`
  - `_cleanup_` (function, line 108) `_cleanup_(rmdir_and_freep) char *destroy = TAKE_PTR(d);`
  - `log_debug_errno` (function, line 115) `log_debug_errno(r, "Failed to mount per-user tmpfs directory %s.\n" "Assuming containerized execution, ignoring: %m", runtime_path);`
  - `log_debug` (function, line 150) `log_debug("Will mount %s owned by "UID_FMT":"GID_FMT, runtime_path, ur->uid, user_record_gid(ur));`
  - `log_info` (function, line 296) `log_info("Successfully configured disk quota for UID " UID_FMT " on %s to %s", uid, *p, FORMAT_BYTES(v * QIF_DQBLKSIZE));`
  - `log_setup` (function, line 329) `log_setup();`
  - `umask` (function, line 341) `umask(0022);`
  - `RET_GATHER` (function, line 358) `RET_GATHER(r, do_mount(ur));`
  - `assert_not_reached` (function, line 365) `assert_not_reached();`
  - `DEFINE_MAIN_FUNCTION` (function, line 368) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/quota-util.h`, `src/shared/rm-rf.h`, `src/shared/smack-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`
