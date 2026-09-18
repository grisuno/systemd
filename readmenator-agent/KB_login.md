# Subsystem: login

## src/login/inhibit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibit` (function, line 48) `static int inhibit(sd_bus *bus, sd_bus_error *error)`
  - `print_inhibitors` (function, line 66) `static int print_inhibitors(sd_bus *bus)`
  - `STRV_FOREACH` (function, line 112) `STRV_FOREACH(op, what_filter)
                                if (!string_contains_word(what, ":"...`
  - `help` (function, line 171) `static int help(void)`
  - `parse_argv` (function, line 205) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 309) `static int run(int argc, char *argv[])`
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
  - `user_status_info_done` (function, line 97) `static void user_status_info_done(UserStatusInfo *info)`
  - `seat_status_info_done` (function, line 103) `static void seat_status_info_done(SeatStatusInfo *info)`
  - `get_output_flags` (function, line 109) `static OutputFlags get_output_flags(void)`
  - `list_table_print` (function, line 116) `static int list_table_print(Table *table, const char *type)`
  - `list_sessions_table_add` (function, line 140) `static int list_sessions_table_add(Table *table, sd_bus_message *reply)`
  - `list_sessions_table_add_fallback` (function, line 199) `static int list_sessions_table_add_fallback(Table *table, sd_bus_message *reply, sd_bus *bus)`
  - `verb_list_sessions` (function, line 269) `static int verb_list_sessions(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_users` (function, line 311) `static int verb_list_users(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_seats` (function, line 387) `static int verb_list_seats(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_unit_cgroup` (function, line 431) `static int show_unit_cgroup(
                sd_bus *bus,
                const char *unit,
     ...`
  - `prop_map_first_of_struct` (function, line 470) `static int prop_map_first_of_struct(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_er...`
  - `prop_map_sessions_strv` (function, line 500) `static int prop_map_sessions_strv(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_erro...`
  - `mark_session` (function, line 522) `static int mark_session(char **sessions, const char *target_session)`
  - `STRV_FOREACH` (function, line 526) `STRV_FOREACH(i, sessions)
                if (streq(*i, target_session))`
  - `print_session_status_info` (function, line 540) `static int print_session_status_info(sd_bus *bus, const char *path)`
  - `print_user_status_info` (function, line 744) `static int print_user_status_info(sd_bus *bus, const char *path)`
  - `print_seat_status_info` (function, line 849) `static int print_seat_status_info(sd_bus *bus, const char *path)`
  - `print_property` (function, line 911) `static int print_property(const char *name, const char *expected_value, sd_bus_message *m, BusPri...`
  - `show_properties` (function, line 991) `static int show_properties(sd_bus *bus, const char *path)`
  - `get_bus_path_by_id` (function, line 1011) `static int get_bus_path_by_id(
                sd_bus *bus,
                const char *type,
   ...`
  - `verb_show_session` (function, line 1041) `static int verb_show_session(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_user` (function, line 1087) `static int verb_show_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_show_seat` (function, line 1138) `static int verb_show_seat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_activate` (function, line 1184) `static int verb_activate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_session` (function, line 1227) `static int verb_kill_session(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable_linger` (function, line 1253) `static int verb_enable_linger(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_terminate_user` (function, line 1301) `static int verb_terminate_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_kill_user` (function, line 1331) `static int verb_kill_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_attach` (function, line 1369) `static int verb_attach(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_flush_devices` (function, line 1393) `static int verb_flush_devices(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_sessions` (function, line 1409) `static int verb_lock_sessions(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_terminate_seat` (function, line 1430) `static int verb_terminate_seat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 1449) `static int help(void)`
  - `verb_help` (function, line 1522) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1526) `static int parse_argv(int argc, char *argv[])`
  - `loginctl_main` (function, line 1674) `static int loginctl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 1706) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/login/sysfs-show.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-print-properties.h`, `src/shared/bus-unit-procs.h`, `src/shared/bus-util.h`, `src/shared/cgroup-show.h`, `src/shared/format-table.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## src/login/logind-action.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `handle_action_lookup` (function, line 134) `const HandleActionData* handle_action_lookup(HandleAction action)`
  - `handle_action_sleep_supported` (function, line 142) `static bool handle_action_sleep_supported(HandleAction action)`
  - `handle_action_get_enabled_sleep_actions` (function, line 158) `int handle_action_get_enabled_sleep_actions(HandleActionSleepMask mask, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 164) `FOREACH_ELEMENT(i, sleep_actions)
                if (BIT_SET(mask, *i))`
  - `handle_action_sleep_select` (function, line 175) `HandleAction handle_action_sleep_select(Manager *m)`
  - `FOREACH_ELEMENT` (function, line 178) `FOREACH_ELEMENT(i, sleep_actions)`
  - `handle_action_execute` (function, line 198) `static int handle_action_execute(
                Manager *m,
                HandleAction handle...`
  - `handle_action_sleep_execute` (function, line 268) `static int handle_action_sleep_execute(
                Manager *m,
                HandleAction ...`
  - `manager_handle_action_secure_attention_key` (function, line 306) `static int manager_handle_action_secure_attention_key(
                Manager *m,
              ...`
  - `manager_handle_action` (function, line 348) `int manager_handle_action(
                Manager *m,
                InhibitWhat inhibit_key,
 ...`
  - `config_parse_handle_action_sleep` (function, line 446) `int config_parse_handle_action_sleep(
                const char *unit,
                const cha...`
  - `STRV_FOREACH` (function, line 473) `STRV_FOREACH(action, actions)`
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
  - `handle_action_valid` (function, line 44) `static inline bool handle_action_valid(HandleAction a)`
  - `HANDLE_ACTION_IS_SHUTDOWN` (function, line 48) `static inline bool HANDLE_ACTION_IS_SHUTDOWN(HandleAction a)`
  - `HANDLE_ACTION_IS_SLEEP` (function, line 52) `static inline bool HANDLE_ACTION_IS_SLEEP(HandleAction a)`
  - `handle_action_get_enabled_sleep_actions` (function, line 69) `int handle_action_get_enabled_sleep_actions(HandleActionSleepMask mask, char ***ret);`
  - `manager_handle_action` (function, line 72) `int manager_handle_action( Manager *m, InhibitWhat inhibit_key, HandleAction action, bool ignore_inhibited, bool is_edge, const char *action_seat);`
  - `handle_action_lookup` (function, line 83) `const HandleActionData* handle_action_lookup(HandleAction action);`
  - `HANDLE_ACTION_SLEEP_MASK_DEFAULT` (macro, line 42) `#define HANDLE_ACTION_SLEEP_MASK_DEFAULT`
- Depends on: `src/login/logind-forward.h`, `src/login/logind-inhibit.h`, `src/shared/sleep-config.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind.h`, `src/login/test-login-tables.c`

## src/login/logind-brightness.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BrightnessWriter` (struct, line 40)
  - `brightness_writer_free` (function, line 55) `static BrightnessWriter* brightness_writer_free(BrightnessWriter *w)`
  - `brightness_writer_reply` (function, line 83) `static void brightness_writer_reply(BrightnessWriter *w, int error)`
  - `on_brightness_writer_exit` (function, line 106) `static int on_brightness_writer_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `brightness_writer_fork` (function, line 137) `static int brightness_writer_fork(BrightnessWriter *w)`
  - `set_add_message` (function, line 179) `static int set_add_message(Set **set, sd_bus_message *message)`
  - `manager_write_brightness` (function, line 198) `int manager_write_brightness(
                Manager *m,
                sd_device *device,
    ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hash-funcs.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind-brightness.h`, `src/login/logind.h`, `src/shared/bus-message-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`

## src/login/logind-brightness.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_write_brightness` (function, line 6) `int manager_write_brightness(Manager *m, sd_device *device, uint32_t brightness, sd_bus_message *message);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-brightness.c`, `src/login/logind-session-dbus.c`

## src/login/logind-button.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bitset_get` (function, line 56) `static bool bitset_get(const unsigned long *bits, unsigned i)`
  - `bitset_put` (function, line 60) `static void bitset_put(unsigned long *bits, unsigned i)`
  - `button_new` (function, line 64) `Button* button_new(Manager *m, const char *name)`
  - `button_free` (function, line 91) `Button *button_free(Button *b)`
  - `button_set_seat` (function, line 108) `int button_set_seat(Button *b, const char *sn)`
  - `button_get_keycode_modifier_mask` (function, line 114) `static ButtonModifierMask button_get_keycode_modifier_mask(int keycode)`
  - `button_lid_switch_handle_action` (function, line 125) `static void button_lid_switch_handle_action(Manager *manager, bool is_edge, const char* seat)`
  - `button_recheck` (function, line 142) `static int button_recheck(sd_event_source *e, void *userdata)`
  - `button_install_check_event_source` (function, line 151) `static int button_install_check_event_source(Button *b)`
  - `long_press_of_power_key_handler` (function, line 167) `static int long_press_of_power_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_reboot_key_handler` (function, line 183) `static int long_press_of_reboot_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_suspend_key_handler` (function, line 199) `static int long_press_of_suspend_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `long_press_of_hibernate_key_handler` (function, line 215) `static int long_press_of_hibernate_key_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `start_long_press` (function, line 231) `static void start_long_press(Button *b, sd_event_source **e, sd_event_time_handler_t callback)`
  - `button_dispatch` (function, line 252) `static int button_dispatch(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `button_suitable` (function, line 452) `static int button_suitable(int fd)`
  - `button_initialize_modifier_mask` (function, line 496) `static int button_initialize_modifier_mask(Button *b)`
  - `button_set_mask` (function, line 513) `static int button_set_mask(const char *name, int fd)`
  - `FOREACH_ELEMENT` (function, line 537) `FOREACH_ELEMENT(key, keys_interested)`
  - `button_open` (function, line 567) `int button_open(Button *b)`
  - `button_check_switches` (function, line 610) `int button_check_switches(Button *b)`
  - `_KEY_MAX_INTERESTED` (macro, line 22) `#define _KEY_MAX_INTERESTED`
  - `ULONG_BITS` (macro, line 52) `#define ULONG_BITS`
  - `LONG_PRESS_DURATION` (macro, line 54) `#define LONG_PRESS_DURATION`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/input.h`, `src/login/logind-button.h`, `src/login/logind-dbus.h`, `src/login/logind.h`, `src/shared/async.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/login/logind-button.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Button` (struct, line 20)
  - `ButtonModifierMask` (enum, line 6)
  - `button_new` (function, line 36) `Button* button_new(Manager *m, const char *name);`
  - `button_free` (function, line 37) `Button *button_free(Button *b);`
  - `button_open` (function, line 38) `int button_open(Button *b);`
  - `button_set_seat` (function, line 39) `int button_set_seat(Button *b, const char *sn);`
  - `button_check_switches` (function, line 40) `int button_check_switches(Button *b);`
  - `BUTTON_MODIFIER_HAS_SHIFT` (macro, line 16) `#define BUTTON_MODIFIER_HAS_SHIFT(modifier)`
  - `BUTTON_MODIFIER_HAS_CTRL` (macro, line 17) `#define BUTTON_MODIFIER_HAS_CTRL(modifier)`
  - `BUTTON_MODIFIER_HAS_ALT` (macro, line 18) `#define BUTTON_MODIFIER_HAS_ALT(modifier)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind.c`

## src/login/logind-core.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_reset_config` (function, line 37) `void manager_reset_config(Manager *m)`
  - `manager_parse_config_file` (function, line 89) `int manager_parse_config_file(Manager *m)`
  - `manager_add_device` (function, line 100) `int manager_add_device(Manager *m, const char *sysfs, bool master, Device **ret_device)`
  - `manager_add_seat` (function, line 122) `int manager_add_seat(Manager *m, const char *id, Seat **ret_seat)`
  - `manager_add_session` (function, line 142) `int manager_add_session(Manager *m, const char *id, Session **ret_session)`
  - `manager_add_user` (function, line 162) `int manager_add_user(
                Manager *m,
                UserRecord *ur,
               ...`
  - `manager_add_user_by_name` (function, line 186) `int manager_add_user_by_name(
                Manager *m,
                const char *name,
     ...`
  - `manager_add_user_by_uid` (function, line 207) `int manager_add_user_by_uid(
                Manager *m,
                uid_t uid,
             ...`
  - `manager_add_inhibitor` (function, line 225) `int manager_add_inhibitor(Manager *m, const char* id, Inhibitor **ret)`
  - `manager_add_button` (function, line 245) `int manager_add_button(Manager *m, const char *name, Button **ret_button)`
  - `manager_process_seat_device` (function, line 267) `int manager_process_seat_device(Manager *m, sd_device *d)`
  - `manager_process_button_device` (function, line 334) `int manager_process_button_device(Manager *m, sd_device *d, Button **ret_button)`
  - `manager_get_session_by_pidref` (function, line 383) `int manager_get_session_by_pidref(Manager *m, const PidRef *pid, Session **ret)`
  - `manager_get_session_by_leader` (function, line 407) `int manager_get_session_by_leader(Manager *m, const PidRef *pid, Session **ret)`
  - `manager_get_user_by_pid` (function, line 429) `int manager_get_user_by_pid(Manager *m, pid_t pid, User **ret)`
  - `manager_get_idle_hint` (function, line 449) `int manager_get_idle_hint(Manager *m, dual_timestamp *t)`
  - `HASHMAP_FOREACH` (function, line 462) `HASHMAP_FOREACH(s, m->sessions)`
  - `manager_shall_kill` (function, line 494) `bool manager_shall_kill(Manager *m, const char *user)`
  - `config_parse_n_autovts` (function, line 510) `int config_parse_n_autovts(
                const char *unit,
                const char *filenam...`
  - `vt_is_busy` (function, line 547) `static int vt_is_busy(unsigned vtnr)`
  - `manager_spawn_autovt` (function, line 575) `int manager_spawn_autovt(Manager *m, unsigned vtnr)`
  - `manager_is_lid_closed` (function, line 607) `bool manager_is_lid_closed(Manager *m)`
  - `manager_is_docked` (function, line 617) `static bool manager_is_docked(Manager *m)`
  - `manager_count_external_displays` (function, line 627) `static int manager_count_external_displays(Manager *m)`
  - `FOREACH_DEVICE` (function, line 643) `FOREACH_DEVICE(e, d)`
  - `manager_is_docked_or_external_displays` (function, line 700) `bool manager_is_docked_or_external_displays(Manager *m)`
  - `manager_is_on_external_power` (function, line 722) `bool manager_is_on_external_power(void)`
  - `manager_all_buttons_ignored` (function, line 734) `bool manager_all_buttons_ignored(Manager *m)`
  - `manager_read_efi_boot_loader_entries` (function, line 766) `int manager_read_efi_boot_loader_entries(Manager *m)`
  - `item` (function, line 664) `* separated item (the first is the card name, the last the connector number). We implement a * deny list of external displays here, rather than an allow list of internal ones, to ensure * we don't blo`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-button.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/battery-util.h`, `src/shared/bus-locator.h`, `src/shared/conf-parser.h`, `src/shared/efi-loader.h`, `src/shared/udev-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_sender_session` (function, line 83) `static int get_sender_session(
                Manager *m,
                sd_bus_message *messag...`
  - `manager_get_session_from_creds` (function, line 140) `int manager_get_session_from_creds(
                Manager *m,
                sd_bus_message *m...`
  - `get_sender_user` (function, line 165) `static int get_sender_user(Manager *m, sd_bus_message *message, sd_bus_error *error, User **ret)`
  - `manager_get_user_from_creds` (function, line 193) `int manager_get_user_from_creds(Manager *m, sd_bus_message *message, uid_t uid, sd_bus_error *err...`
  - `manager_get_seat_from_creds` (function, line 211) `int manager_get_seat_from_creds(
                Manager *m,
                sd_bus_message *mess...`
  - `return_test_polkit` (function, line 245) `static int return_test_polkit(
                sd_bus_message *message,
                const cha...`
  - `property_get_idle_hint` (function, line 270) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 287) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_inhibited` (function, line 307) `static int property_get_inhibited(
                sd_bus *bus,
                const char *path,...`
  - `property_get_preparing` (function, line 334) `static int property_get_preparing(
                sd_bus *bus,
                const char *path,...`
  - `property_get_preparing_shutdown_with_metadata` (function, line 359) `static int property_get_preparing_shutdown_with_metadata(
                sd_bus *bus,
          ...`
  - `property_get_sleep_operations` (function, line 388) `static int property_get_sleep_operations(
                sd_bus *bus,
                const char...`
  - `property_get_scheduled_shutdown` (function, line 411) `static int property_get_scheduled_shutdown(
                sd_bus *bus,
                const ch...`
  - `property_get_maintenance_time` (function, line 453) `static int property_get_maintenance_time(
                sd_bus *bus,
                const char...`
  - `method_get_session` (function, line 485) `static int method_get_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_session_by_pid` (function, line 512) `static int method_get_session_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_user` (function, line 550) `static int method_get_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_user_by_pid` (function, line 574) `static int method_get_user_by_pid(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_get_seat` (function, line 612) `static int method_get_seat(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_list_sessions` (function, line 636) `static int method_list_sessions(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 652) `HASHMAP_FOREACH(session, m->sessions)`
  - `method_list_sessions_ex` (function, line 676) `static int method_list_sessions_ex(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 692) `HASHMAP_FOREACH(s, m->sessions)`
  - `method_list_users` (function, line 730) `static int method_list_users(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 746) `HASHMAP_FOREACH(user, m->users)`
  - `method_list_seats` (function, line 768) `static int method_list_seats(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 784) `HASHMAP_FOREACH(seat, m->seats)`
  - `method_list_inhibitors` (function, line 803) `static int method_list_inhibitors(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 819) `HASHMAP_FOREACH(inhibitor, m->inhibitors)`
  - `manager_choose_session_id` (function, line 839) `static int manager_choose_session_id(
                Manager *m,
                const PidRef *l...`
  - `manager_create_session` (function, line 886) `int manager_create_session(
                Manager *m,
                uid_t uid,
              ...`
  - `manager_create_session_by_bus` (function, line 1080) `static int manager_create_session_by_bus(
                Manager *m,
                sd_bus_mess...`
  - `method_create_session` (function, line 1276) `static int method_create_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_create_session_pidfd` (function, line 1328) `static int method_create_session_pidfd(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_session` (function, line 1376) `static int method_release_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session` (function, line 1407) `static int method_activate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session_on_seat` (function, line 1428) `static int method_activate_session_on_seat(sd_bus_message *message, void *userdata, sd_bus_error ...`
  - `method_lock_session` (function, line 1468) `static int method_lock_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_lock_sessions` (function, line 1487) `static int method_lock_sessions(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_session` (function, line 1511) `static int method_kill_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_kill_user` (function, line 1530) `static int method_kill_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_session` (function, line 1549) `static int method_terminate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_user` (function, line 1568) `static int method_terminate_user(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_terminate_seat` (function, line 1587) `static int method_terminate_seat(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_user_linger` (function, line 1606) `static int method_set_user_linger(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `trigger_device` (function, line 1702) `static int trigger_device(Manager *m, sd_device *parent)`
  - `FOREACH_DEVICE` (function, line 1722) `FOREACH_DEVICE(e, d)`
  - `attach_device` (function, line 1731) `static int attach_device(Manager *m, const char *seat, const char *sysfs, sd_bus_error *error)`
  - `flush_devices` (function, line 1764) `static int flush_devices(Manager *m)`
  - `FOREACH_DIRENT_ALL` (function, line 1774) `FOREACH_DIRENT_ALL(de, d, break)`
  - `method_attach_device` (function, line 1791) `static int method_attach_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_flush_devices` (function, line 1839) `static int method_flush_devices(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `have_multiple_sessions` (function, line 1869) `static int have_multiple_sessions(
                Manager *m,
                uid_t uid)`
  - `bus_manager_log_shutdown` (function, line 1887) `static int bus_manager_log_shutdown(
                Manager *m,
                const HandleActi...`
  - `lid_switch_ignore_handler` (function, line 1906) `static int lid_switch_ignore_handler(sd_event_source *e, uint64_t usec, void *userdata)`
  - `manager_set_lid_switch_ignore` (function, line 1915) `int manager_set_lid_switch_ignore(Manager *m, usec_t until)`
  - `send_prepare_for` (function, line 1950) `static int send_prepare_for(Manager *m, const HandleActionData *a, bool _active)`
  - `strdup_job` (function, line 1994) `static int strdup_job(sd_bus_message *reply, char **ret)`
  - `execute_shutdown_or_sleep` (function, line 2014) `static int execute_shutdown_or_sleep(
                Manager *m,
                const HandleAct...`
  - `manager_dispatch_delayed` (function, line 2060) `int manager_dispatch_delayed(Manager *manager, bool timeout)`
  - `manager_inhibit_timeout_handler` (function, line 2101) `static int manager_inhibit_timeout_handler(
                        sd_event_source *s,
         ...`
  - `delay_shutdown_or_sleep` (function, line 2113) `static int delay_shutdown_or_sleep(
                Manager *m,
                const HandleActio...`
  - `cancel_delayed_action` (function, line 2135) `static void cancel_delayed_action(Manager *m)`
  - `bus_manager_shutdown_or_sleep_now_or_later` (function, line 2150) `int bus_manager_shutdown_or_sleep_now_or_later(
                Manager *m,
                const...`
  - `verify_shutdown_creds` (function, line 2192) `static int verify_shutdown_creds(
                Manager *m,
                sd_bus_message *mes...`
  - `setup_wall_message_timer` (function, line 2307) `static int setup_wall_message_timer(Manager *m, sd_bus_message* message)`
  - `method_do_shutdown_or_sleep` (function, line 2330) `static int method_do_shutdown_or_sleep(
                Manager *m,
                sd_bus_messag...`
  - `method_poweroff` (function, line 2471) `static int method_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_reboot` (function, line 2481) `static int method_reboot(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_halt` (function, line 2491) `static int method_halt(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_suspend` (function, line 2501) `static int method_suspend(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_hibernate` (function, line 2511) `static int method_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_hybrid_sleep` (function, line 2521) `static int method_hybrid_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_suspend_then_hibernate` (function, line 2531) `static int method_suspend_then_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *e...`
  - `method_sleep` (function, line 2541) `static int method_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `nologin_timeout_handler` (function, line 2551) `static int nologin_timeout_handler(
                        sd_event_source *s,
                 ...`
  - `nologin_timeout_usec` (function, line 2566) `static usec_t nologin_timeout_usec(usec_t elapse)`
  - `reset_scheduled_shutdown` (function, line 2571) `static void reset_scheduled_shutdown(Manager *m)`
  - `update_schedule_file` (function, line 2594) `static int update_schedule_file(Manager *m)`
  - `manager_scheduled_shutdown_handler` (function, line 2644) `static int manager_scheduled_shutdown_handler(
                        sd_event_source *s,
      ...`
  - `manager_setup_shutdown_timers` (function, line 2690) `static int manager_setup_shutdown_timers(Manager* m)`
  - `manager_load_scheduled_shutdown` (function, line 2720) `void manager_load_scheduled_shutdown(Manager *m)`
  - `method_schedule_shutdown` (function, line 2795) `static int method_schedule_shutdown(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_cancel_scheduled_shutdown` (function, line 2865) `static int method_cancel_scheduled_shutdown(sd_bus_message *message, void *userdata, sd_bus_error...`
  - `method_can_shutdown_or_sleep` (function, line 2921) `static int method_can_shutdown_or_sleep(
                Manager *m,
                sd_bus_messa...`
  - `method_can_poweroff` (function, line 3056) `static int method_can_poweroff(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_reboot` (function, line 3062) `static int method_can_reboot(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_halt` (function, line 3068) `static int method_can_halt(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_suspend` (function, line 3074) `static int method_can_suspend(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_hibernate` (function, line 3080) `static int method_can_hibernate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_hybrid_sleep` (function, line 3086) `static int method_can_hybrid_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_can_suspend_then_hibernate` (function, line 3092) `static int method_can_suspend_then_hibernate(sd_bus_message *message, void *userdata, sd_bus_erro...`
  - `method_can_sleep` (function, line 3098) `static int method_can_sleep(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `property_get_reboot_parameter` (function, line 3104) `static int property_get_reboot_parameter(
                sd_bus *bus,
                const char...`
  - `method_set_reboot_parameter` (function, line 3126) `static int method_set_reboot_parameter(
                sd_bus_message *message,
                ...`
  - `method_can_reboot_parameter` (function, line 3169) `static int method_can_reboot_parameter(
                sd_bus_message *message,
                ...`
  - `property_get_reboot_to_firmware_setup` (function, line 3193) `static int property_get_reboot_to_firmware_setup(
                sd_bus *bus,
                co...`
  - `method_set_reboot_to_firmware_setup` (function, line 3229) `static int method_set_reboot_to_firmware_setup(
                sd_bus_message *message,
        ...`
  - `method_can_reboot_to_firmware_setup` (function, line 3296) `static int method_can_reboot_to_firmware_setup(
                sd_bus_message *message,
        ...`
  - `property_get_reboot_to_boot_loader_menu` (function, line 3335) `static int property_get_reboot_to_boot_loader_menu(
                sd_bus *bus,
                ...`
  - `method_set_reboot_to_boot_loader_menu` (function, line 3387) `static int method_set_reboot_to_boot_loader_menu(
                sd_bus_message *message,
      ...`
  - `method_can_reboot_to_boot_loader_menu` (function, line 3466) `static int method_can_reboot_to_boot_loader_menu(
                sd_bus_message *message,
      ...`
  - `property_get_reboot_to_boot_loader_entry` (function, line 3505) `static int property_get_reboot_to_boot_loader_entry(
                sd_bus *bus,
               ...`
  - `boot_loader_entry_exists` (function, line 3552) `static int boot_loader_entry_exists(Manager *m, const char *id)`
  - `method_set_reboot_to_boot_loader_entry` (function, line 3570) `static int method_set_reboot_to_boot_loader_entry(
                sd_bus_message *message,
     ...`
  - `method_can_reboot_to_boot_loader_entry` (function, line 3655) `static int method_can_reboot_to_boot_loader_entry(
                sd_bus_message *message,
     ...`
  - `property_get_boot_loader_entries` (function, line 3694) `static int property_get_boot_loader_entries(
                sd_bus *bus,
                const c...`
  - `method_set_wall_message` (function, line 3734) `static int method_set_wall_message(
                sd_bus_message *message,
                void...`
  - `method_inhibit` (function, line 3782) `static int method_inhibit(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `BIT_FOREACH` (function, line 3824) `BIT_FOREACH(i, w)`
  - `session_jobs_reply` (function, line 4364) `static void session_jobs_reply(Session *s, uint32_t jid, const char *unit, const char *result)`
  - `match_job_removed` (function, line 4386) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `FOREACH_ARGUMENT` (function, line 4433) `FOREACH_ARGUMENT(user_job, &user->runtime_dir_job, &user->service_manager_job)
                  ...`
  - `match_unit_removed` (function, line 4452) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_properties_changed` (function, line 4478) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `match_reloading` (function, line 4511) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `manager_send_changed_strv` (function, line 4536) `int manager_send_changed_strv(Manager *manager, char **properties)`
  - `manager_start_scope` (function, line 4546) `int manager_start_scope(
                Manager *manager,
                const char *scope,
   ...`
  - `STRV_FOREACH` (function, line 4594) `STRV_FOREACH(i, requires)`
  - `STRV_FOREACH` (function, line 4604) `STRV_FOREACH(i, wants)`
  - `STRV_FOREACH` (function, line 4614) `STRV_FOREACH(i, extra_after)`
  - `manager_start_unit` (function, line 4689) `int manager_start_unit(Manager *manager, const char *unit, sd_bus_error *error, char **ret_job)`
  - `manager_stop_unit` (function, line 4710) `int manager_stop_unit(
                Manager *manager,
                const char *unit,
      ...`
  - `manager_abandon_scope` (function, line 4749) `int manager_abandon_scope(Manager *manager, const char *scope, sd_bus_error *ret_error)`
  - `manager_kill_unit` (function, line 4783) `int manager_kill_unit(Manager *manager, const char *unit, KillWhom whom, int signo, sd_bus_error ...`
  - `manager_unit_is_active` (function, line 4800) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *ret_error)`
  - `manager_job_is_active` (function, line 4846) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *ret_error)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 478) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_handle_action, handle_action, HandleAction);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 479) `static BUS_DEFINE_PROPERTY_GET(property_get_docked, "b", Manager, manager_is_docked_or_external_displays);`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 481) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_on_external_power, "b", manager_is_on_external_power());`
  - `BUS_DEFINE_PROPERTY_GET_REF` (function, line 483) `static BUS_DEFINE_PROPERTY_GET_REF(property_get_hashmap_size, "t", Hashmap *, (uint64_t) hashmap_size);`
  - `bus_verify_polkit_async_full` (function, line 2298) `* error was deferred for a future call to bus_verify_polkit_async_full() * to catch. In any case, it also means that the payload guarded by * these polkit calls should never be executed, and hence we `
  - `bus_verify_polkit_async` (function, line 3854) `* error was deferred for a future call to bus_verify_polkit_async() * to catch. In any case, it also means that the payload guarded by * these polkit calls should never be executed, and hence we shoul`
  - `WALL_MESSAGE_MAX` (macro, line 77) `#define WALL_MESSAGE_MAX`
  - `SHUTDOWN_SCHEDULE_FILE` (macro, line 79) `#define SHUTDOWN_SCHEDULE_FILE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/bitfield.h`, `src/basic/cgroup-util.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/login-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/unit-def.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind-action.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind-utmp.h`, `src/login/logind.h`, `src/shared/bootspec.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-locator.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/efi-api.h`, `src/shared/efi-loader.h`, `src/shared/mkdir-label.h`, `src/shared/reboot-util.h`, `src/shared/serialize.h`, `src/shared/sleep-config.h`, `src/shared/user-record.h`, `src/shared/wall.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-messages.h`

## src/login/logind-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_get_session_from_creds` (function, line 6) `int manager_get_session_from_creds(Manager *m, sd_bus_message *message, const char *name, sd_bus_error *error, Session **ret);`
  - `manager_get_user_from_creds` (function, line 7) `int manager_get_user_from_creds(Manager *m, sd_bus_message *message, uid_t uid, sd_bus_error *error, User **ret);`
  - `manager_get_seat_from_creds` (function, line 8) `int manager_get_seat_from_creds(Manager *m, sd_bus_message *message, const char *name, sd_bus_error *error, Seat **ret);`
  - `manager_dispatch_delayed` (function, line 10) `int manager_dispatch_delayed(Manager *manager, bool timeout);`
  - `bus_manager_shutdown_or_sleep_now_or_later` (function, line 12) `int bus_manager_shutdown_or_sleep_now_or_later(Manager *m, const HandleActionData *a, sd_bus_error *error);`
  - `match_job_removed` (function, line 14) `int match_job_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_unit_removed` (function, line 15) `int match_unit_removed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_properties_changed` (function, line 16) `int match_properties_changed(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `match_reloading` (function, line 17) `int match_reloading(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `manager_send_changed_strv` (function, line 19) `int manager_send_changed_strv(Manager *manager, char **properties);`
  - `manager_start_scope` (function, line 22) `int manager_start_scope( Manager *manager, const char *scope, const PidRef *pidref, bool allow_pidfd, const char *slice, const char *description, const char * const *requires, const char * const *want`
  - `manager_start_unit` (function, line 36) `int manager_start_unit(Manager *manager, const char *unit, sd_bus_error *error, char **ret_job);`
  - `manager_stop_unit` (function, line 37) `int manager_stop_unit(Manager *manager, const char *unit, const char *job_mode, sd_bus_error *error, char **ret_job);`
  - `manager_abandon_scope` (function, line 38) `int manager_abandon_scope(Manager *manager, const char *scope, sd_bus_error *error);`
  - `manager_kill_unit` (function, line 39) `int manager_kill_unit(Manager *manager, const char *unit, KillWhom whom, int signo, sd_bus_error *error);`
  - `manager_unit_is_active` (function, line 40) `int manager_unit_is_active(Manager *manager, const char *unit, sd_bus_error *error);`
  - `manager_job_is_active` (function, line 41) `int manager_job_is_active(Manager *manager, const char *path, sd_bus_error *error);`
  - `manager_load_scheduled_shutdown` (function, line 43) `void manager_load_scheduled_shutdown(Manager *m);`
  - `manager_create_session` (function, line 45) `int manager_create_session( Manager *m, uid_t uid, PidRef *leader, const char *service, SessionType type, SessionClass class, const char *desktop, Seat *seat, unsigned vtnr, const char *tty, const cha`
  - `manager_object` (variable, line 63) `extern const BusObjectImplementation manager_object;`
  - `manager_send_changed` (macro, line 20) `#define manager_send_changed(manager, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-button.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_new` (function, line 13) `Device* device_new(Manager *m, const char *sysfs, bool master)`
  - `device_detach` (function, line 39) `static void device_detach(Device *d)`
  - `device_free` (function, line 61) `void device_free(Device *d)`
  - `device_attach` (function, line 72) `void device_attach(Device *d, Seat *s)`
  - `LIST_FOREACH` (function, line 97) `else
                LIST_FOREACH(devices, i, s->devices)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/include/musl/string.h`, `src/login/logind-device.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-device.h`, `src/login/logind.h`

## src/login/logind-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 8)
  - `device_new` (function, line 21) `Device* device_new(Manager *m, const char *sysfs, bool master);`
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
  - `inhibitor_new` (function, line 35) `int inhibitor_new(Manager *m, const char* id, Inhibitor **ret)`
  - `inhibitor_free` (function, line 69) `Inhibitor* inhibitor_free(Inhibitor *i)`
  - `inhibitor_save` (function, line 93) `static int inhibitor_save(Inhibitor *i)`
  - `bus_manager_send_inhibited_change` (function, line 150) `static int bus_manager_send_inhibited_change(Inhibitor *i)`
  - `inhibitor_start` (function, line 158) `int inhibitor_start(Inhibitor *i)`
  - `inhibitor_stop` (function, line 180) `void inhibitor_stop(Inhibitor *i)`
  - `inhibitor_load` (function, line 199) `int inhibitor_load(Inhibitor *i)`
  - `inhibitor_dispatch_fifo` (function, line 282) `static int inhibitor_dispatch_fifo(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `inhibitor_create_fifo` (function, line 294) `int inhibitor_create_fifo(Inhibitor *i)`
  - `inhibitor_remove_fifo` (function, line 336) `static void inhibitor_remove_fifo(Inhibitor *i)`
  - `inhibitor_is_orphan` (function, line 348) `bool inhibitor_is_orphan(Inhibitor *i)`
  - `manager_inhibit_what` (function, line 366) `InhibitWhat manager_inhibit_what(Manager *m, InhibitMode mode)`
  - `pidref_is_active_session` (function, line 379) `static int pidref_is_active_session(Manager *m, const PidRef *pid)`
  - `manager_is_inhibited` (function, line 399) `bool manager_is_inhibited(
                Manager *m,
                InhibitWhat w,
           ...`
  - `HASHMAP_FOREACH` (function, line 415) `HASHMAP_FOREACH(i, m->inhibitors)`
  - `inhibit_what_to_string` (function, line 453) `const char* inhibit_what_to_string(InhibitWhat w)`
  - `inhibit_what_from_string` (function, line 494) `int inhibit_what_from_string(const char *s)`
  - `env_file_fputs_assignment` (function, line 129) `* env_file_fputs_assignment() */ _cleanup_free_ char *who_escaped = cescape(i->who);`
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
  - `inhibit_what_is_valid` (function, line 83) `static inline bool inhibit_what_is_valid(InhibitWhat w)`
  - `inhibitor_new` (function, line 53) `int inhibitor_new(Manager *m, const char* id, Inhibitor **ret);`
  - `inhibitor_free` (function, line 54) `Inhibitor* inhibitor_free(Inhibitor *i);`
  - `inhibitor_load` (function, line 58) `int inhibitor_load(Inhibitor *i);`
  - `inhibitor_start` (function, line 60) `int inhibitor_start(Inhibitor *i);`
  - `inhibitor_stop` (function, line 61) `void inhibitor_stop(Inhibitor *i);`
  - `inhibitor_create_fifo` (function, line 63) `int inhibitor_create_fifo(Inhibitor *i);`
  - `inhibitor_is_orphan` (function, line 65) `bool inhibitor_is_orphan(Inhibitor *i);`
  - `manager_is_inhibited` (function, line 75) `bool manager_is_inhibited( Manager *m, InhibitWhat w, dual_timestamp *since, ManagerIsInhibitedFlags flags, uid_t uid_to_ignore, Inhibitor **ret_offending);`
  - `inhibit_what_to_string` (function, line 87) `const char* inhibit_what_to_string(InhibitWhat w);`
  - `inhibit_what_from_string` (function, line 88) `int inhibit_what_from_string(const char *s);`
- Depends on: `src/basic/pidref.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.h`, `src/login/logind-inhibit.c`

## src/login/logind-polkit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_polkit_chvt` (function, line 7) `int check_polkit_chvt(sd_bus_message *message, Manager *manager, sd_bus_error *error)`
- Depends on: `src/login/logind-polkit.h`, `src/login/logind.h`, `src/shared/bus-polkit.h`

## src/login/logind-polkit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `check_polkit_chvt` (function, line 6) `int check_polkit_chvt(sd_bus_message *message, Manager *manager, sd_bus_error *error);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-dbus.c`, `src/login/logind-polkit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`

## src/login/logind-seat-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_active_session` (function, line 28) `static int property_get_active_session(
                sd_bus *bus,
                const char *...`
  - `property_get_sessions` (function, line 50) `static int property_get_sessions(
                sd_bus *bus,
                const char *path,
...`
  - `LIST_FOREACH` (function, line 69) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `property_get_idle_hint` (function, line 89) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 106) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `bus_seat_method_terminate` (function, line 132) `int bus_seat_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_activate_session` (function, line 156) `static int method_activate_session(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to` (function, line 188) `static int method_switch_to(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to_next` (function, line 215) `static int method_switch_to_next(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_switch_to_previous` (function, line 234) `static int method_switch_to_previous(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `seat_object_find` (function, line 253) `static int seat_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `seat_bus_path` (function, line 288) `char* seat_bus_path(Seat *s)`
  - `seat_node_enumerator` (function, line 300) `static int seat_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 311) `HASHMAP_FOREACH(seat, m->seats)`
  - `seat_send_signal` (function, line 370) `int seat_send_signal(Seat *s, bool new_seat)`
  - `seat_send_changed_strv` (function, line 387) `int seat_send_changed_strv(Seat *s, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (function, line 24) `static BUS_DEFINE_PROPERTY_GET_GLOBAL(property_get_const_true, "b", true);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 25) `static BUS_DEFINE_PROPERTY_GET(property_get_can_tty, "b", Seat, seat_can_tty);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/hashmap.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/systemd/sd-bus.h`

## src/login/logind-seat-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `seat_bus_path` (function, line 8) `char* seat_bus_path(Seat *s);`
  - `seat_send_signal` (function, line 10) `int seat_send_signal(Seat *s, bool new_seat);`
  - `seat_send_changed_strv` (function, line 11) `int seat_send_changed_strv(Seat *s, char **properties);`
  - `bus_seat_method_terminate` (function, line 14) `int bus_seat_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `seat_object` (variable, line 6) `extern const BusObjectImplementation seat_object;`
  - `seat_send_changed` (macro, line 12) `#define seat_send_changed(s, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`

## src/login/logind-seat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `seat_new` (function, line 40) `int seat_new(Manager *m, const char *id, Seat **ret)`
  - `seat_free` (function, line 71) `Seat* seat_free(Seat *s)`
  - `seat_save` (function, line 96) `int seat_save(Seat *s)`
  - `LIST_FOREACH` (function, line 139) `LIST_FOREACH(sessions_by_seat, i, s->sessions)`
  - `seat_load` (function, line 162) `int seat_load(Seat *s)`
  - `vt_allocate` (function, line 170) `static int vt_allocate(unsigned vtnr)`
  - `seat_preallocate_vts` (function, line 184) `int seat_preallocate_vts(Seat *s)`
  - `seat_triggered_uevents_done` (function, line 210) `static void seat_triggered_uevents_done(Seat *s)`
  - `manager_process_device_triggered_by_seat` (function, line 234) `int manager_process_device_triggered_by_seat(Manager *m, sd_device *dev)`
  - `seat_trigger_devices` (function, line 271) `static int seat_trigger_devices(Seat *s)`
  - `FOREACH_DEVICE` (function, line 287) `FOREACH_DEVICE(e, d)`
  - `static_node_acl` (function, line 331) `static int static_node_acl(Seat *s)`
  - `FOREACH_DIRENT` (function, line 352) `FOREACH_DIRENT(de, dir, return -errno)`
  - `seat_set_active` (function, line 408) `int seat_set_active(Seat *s, Session *session)`
  - `seat_get_position` (function, line 454) `static Session* seat_get_position(Seat *s, unsigned pos)`
  - `seat_switch_to` (function, line 463) `int seat_switch_to(Seat *s, unsigned num)`
  - `seat_switch_to_next` (function, line 483) `int seat_switch_to_next(Seat *s)`
  - `seat_switch_to_previous` (function, line 509) `int seat_switch_to_previous(Seat *s)`
  - `seat_active_vt_changed` (function, line 530) `int seat_active_vt_changed(Seat *s, unsigned vtnr)`
  - `LIST_FOREACH` (function, line 544) `LIST_FOREACH(sessions_by_seat, i, s->sessions)
                if (i->vtnr == vtnr && !i->stopping)`
  - `seat_read_active_vt` (function, line 565) `int seat_read_active_vt(Seat *s)`
  - `seat_start` (function, line 596) `int seat_start(Seat *s)`
  - `seat_stop` (function, line 623) `int seat_stop(Seat *s, bool force)`
  - `seat_stop_sessions` (function, line 647) `int seat_stop_sessions(Seat *s, bool force)`
  - `LIST_FOREACH` (function, line 652) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `seat_evict_position` (function, line 661) `void seat_evict_position(Seat *s, Session *session)`
  - `seat_claim_position` (function, line 683) `void seat_claim_position(Seat *s, Session *session, unsigned pos)`
  - `seat_assign_position` (function, line 698) `static void seat_assign_position(Seat *s, Session *session)`
  - `seat_attach_session` (function, line 711) `int seat_attach_session(Seat *s, Session *session)`
  - `seat_complete_switch` (function, line 731) `void seat_complete_switch(Seat *s)`
  - `seat_has_vts` (function, line 745) `bool seat_has_vts(Seat *s)`
  - `seat_is_seat0` (function, line 751) `bool seat_is_seat0(Seat *s)`
  - `seat_can_tty` (function, line 757) `bool seat_can_tty(Seat *s)`
  - `seat_has_master_device` (function, line 763) `bool seat_has_master_device(Seat *s)`
  - `seat_can_graphical` (function, line 770) `bool seat_can_graphical(Seat *s)`
  - `seat_get_idle_hint` (function, line 776) `int seat_get_idle_hint(Seat *s, dual_timestamp *t)`
  - `LIST_FOREACH` (function, line 782) `LIST_FOREACH(sessions_by_seat, session, s->sessions)`
  - `seat_may_gc` (function, line 811) `bool seat_may_gc(Seat *s, bool drop_not_started)`
  - `seat_add_to_gc_queue` (function, line 823) `void seat_add_to_gc_queue(Seat *s)`
  - `seat_name_valid_char` (function, line 833) `static bool seat_name_valid_char(char c)`
  - `seat_name_is_valid` (function, line 840) `bool seat_name_is_valid(const char *name)`
  - `seat_is_self` (function, line 861) `bool seat_is_self(const char *name)`
  - `seat_is_auto` (function, line 865) `bool seat_is_auto(const char *name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/login/logind-device.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/acl-util.h`, `src/shared/mkdir-label.h`, `src/shared/udev-util.h`, `src/shared/user-record.h`, `src/systemd/sd-messages.h`

## src/login/logind-seat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Seat` (struct, line 7)
  - `seat_new` (function, line 29) `int seat_new(Manager *m, const char *id, Seat **ret);`
  - `seat_free` (function, line 30) `Seat* seat_free(Seat *s);`
  - `seat_save` (function, line 34) `int seat_save(Seat *s);`
  - `seat_load` (function, line 35) `int seat_load(Seat *s);`
  - `manager_process_device_triggered_by_seat` (function, line 37) `int manager_process_device_triggered_by_seat(Manager *m, sd_device *dev);`
  - `seat_set_active` (function, line 39) `int seat_set_active(Seat *s, Session *session);`
  - `seat_switch_to` (function, line 40) `int seat_switch_to(Seat *s, unsigned num);`
  - `seat_switch_to_next` (function, line 41) `int seat_switch_to_next(Seat *s);`
  - `seat_switch_to_previous` (function, line 42) `int seat_switch_to_previous(Seat *s);`
  - `seat_active_vt_changed` (function, line 43) `int seat_active_vt_changed(Seat *s, unsigned vtnr);`
  - `seat_read_active_vt` (function, line 44) `int seat_read_active_vt(Seat *s);`
  - `seat_preallocate_vts` (function, line 45) `int seat_preallocate_vts(Seat *s);`
  - `seat_attach_session` (function, line 47) `int seat_attach_session(Seat *s, Session *session);`
  - `seat_complete_switch` (function, line 48) `void seat_complete_switch(Seat *s);`
  - `seat_evict_position` (function, line 49) `void seat_evict_position(Seat *s, Session *session);`
  - `seat_claim_position` (function, line 50) `void seat_claim_position(Seat *s, Session *session, unsigned pos);`
  - `seat_has_vts` (function, line 52) `bool seat_has_vts(Seat *s);`
  - `seat_is_seat0` (function, line 53) `bool seat_is_seat0(Seat *s);`
  - `seat_can_tty` (function, line 54) `bool seat_can_tty(Seat *s);`
  - `seat_has_master_device` (function, line 55) `bool seat_has_master_device(Seat *s);`
  - `seat_can_graphical` (function, line 56) `bool seat_can_graphical(Seat *s);`
  - `seat_get_idle_hint` (function, line 58) `int seat_get_idle_hint(Seat *s, dual_timestamp *t);`
  - `seat_start` (function, line 60) `int seat_start(Seat *s);`
  - `seat_stop` (function, line 61) `int seat_stop(Seat *s, bool force);`
  - `seat_stop_sessions` (function, line 62) `int seat_stop_sessions(Seat *s, bool force);`
  - `seat_may_gc` (function, line 64) `bool seat_may_gc(Seat *s, bool drop_not_started);`
  - `seat_add_to_gc_queue` (function, line 65) `void seat_add_to_gc_queue(Seat *s);`
  - `seat_name_is_valid` (function, line 67) `bool seat_name_is_valid(const char *name);`
  - `seat_is_self` (function, line 68) `bool seat_is_self(const char *name);`
  - `seat_is_auto` (function, line 69) `bool seat_is_auto(const char *name);`
- Depends on: `src/basic/list.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-session-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_user` (function, line 40) `static int property_get_user(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_name` (function, line 62) `static int property_get_name(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_seat` (function, line 79) `static int property_get_seat(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_idle_hint` (function, line 106) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_can_idle` (function, line 123) `static int property_get_can_idle(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_can_lock` (function, line 140) `static int property_get_can_lock(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_idle_since_hint` (function, line 157) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_locked_hint` (function, line 183) `static int property_get_locked_hint(
                sd_bus *bus,
                const char *pat...`
  - `bus_session_method_terminate` (function, line 200) `int bus_session_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_activate` (function, line 226) `int bus_session_method_activate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_lock` (function, line 245) `int bus_session_method_lock(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_idle_hint` (function, line 273) `static int method_set_idle_hint(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_locked_hint` (function, line 305) `static int method_set_locked_hint(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_session_method_kill` (function, line 337) `int bus_session_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_take_control` (function, line 381) `static int method_take_control(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_control` (function, line 411) `static int method_release_control(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_type` (function, line 424) `static int method_set_type(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_class` (function, line 452) `static int method_set_class(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_display` (function, line 508) `static int method_set_display(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_set_tty` (function, line 532) `static int method_set_tty(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_take_device` (function, line 563) `static int method_take_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_release_device` (function, line 613) `static int method_release_device(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `method_pause_device_complete` (function, line 643) `static int method_pause_device_complete(sd_bus_message *message, void *userdata, sd_bus_error *er...`
  - `method_set_brightness` (function, line 672) `static int method_set_brightness(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `session_object_find` (function, line 725) `static int session_object_find(sd_bus *bus, const char *path, const char *interface, void *userda...`
  - `session_bus_path` (function, line 760) `char* session_bus_path(Session *s)`
  - `session_node_enumerator` (function, line 772) `static int session_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, ...`
  - `HASHMAP_FOREACH` (function, line 783) `HASHMAP_FOREACH(session, m->sessions)`
  - `session_send_signal` (function, line 840) `int session_send_signal(Session *s, bool new_session)`
  - `session_send_changed_strv` (function, line 857) `int session_send_changed_strv(Session *s, char **properties)`
  - `session_send_lock` (function, line 872) `int session_send_lock(Session *s, bool lock)`
  - `session_send_lock_all` (function, line 892) `int session_send_lock_all(Manager *m, bool lock)`
  - `HASHMAP_FOREACH` (function, line 898) `HASHMAP_FOREACH(session, m->sessions)`
  - `session_send_create_reply_bus` (function, line 909) `int session_send_create_reply_bus(Session *s, const sd_bus_error *error)`
  - `session_send_upgrade_reply` (function, line 954) `int session_send_upgrade_reply(Session *s, const sd_bus_error *error)`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 101) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, session_type, SessionType);`
  - `BUS_DEFINE_PROPERTY_GET` (function, line 103) `static BUS_DEFINE_PROPERTY_GET(property_get_active, "b", Session, session_is_active);`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 104) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", Session, session_get_state, session_state_to_string);`
  - `manager_create_session` (function, line 913) `* finishes where manager_create_session() left off. */ _cleanup_(sd_bus_message_unrefp) sd_bus_message *c = TAKE_PTR(s->create_message);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-brightness.h`, `src/login/logind-dbus.h`, `src/login/logind-polkit.h`, `src/login/logind-seat-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-session-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `session_bus_path` (function, line 8) `char* session_bus_path(Session *s);`
  - `session_send_signal` (function, line 10) `int session_send_signal(Session *s, bool new_session);`
  - `session_send_changed_strv` (function, line 11) `int session_send_changed_strv(Session *s, char **properties);`
  - `session_send_lock` (function, line 13) `int session_send_lock(Session *s, bool lock);`
  - `session_send_lock_all` (function, line 14) `int session_send_lock_all(Manager *m, bool lock);`
  - `session_send_create_reply_bus` (function, line 16) `int session_send_create_reply_bus(Session *s, const sd_bus_error *error);`
  - `session_send_upgrade_reply` (function, line 17) `int session_send_upgrade_reply(Session *s, const sd_bus_error *error);`
  - `bus_session_method_activate` (function, line 19) `int bus_session_method_activate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_lock` (function, line 20) `int bus_session_method_lock(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_terminate` (function, line 21) `int bus_session_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_session_method_kill` (function, line 22) `int bus_session_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `session_object` (variable, line 6) `extern const BusObjectImplementation session_object;`
  - `session_send_changed` (macro, line 12) `#define session_send_changed(s, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`

## src/login/logind-session-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionDeviceNotifications` (enum, line 28)
  - `session_device_notify` (function, line 35) `static int session_device_notify(SessionDevice *sd, enum SessionDeviceNotifications type)`
  - `sd_eviocrevoke` (function, line 99) `static void sd_eviocrevoke(int fd)`
  - `sd_hidiocrevoke` (function, line 113) `static void sd_hidiocrevoke(int fd)`
  - `sd_drmsetmaster` (function, line 127) `static int sd_drmsetmaster(int fd)`
  - `sd_drmdropmaster` (function, line 132) `static int sd_drmdropmaster(int fd)`
  - `session_device_open` (function, line 137) `static int session_device_open(SessionDevice *sd, bool active)`
  - `session_device_start` (function, line 184) `static int session_device_start(SessionDevice *sd)`
  - `session_device_stop` (function, line 229) `static void session_device_stop(SessionDevice *sd)`
  - `detect_device_type` (function, line 275) `static DeviceType detect_device_type(sd_device *dev)`
  - `session_device_verify` (function, line 297) `static int session_device_verify(SessionDevice *sd)`
  - `session_device_new` (function, line 359) `int session_device_new(Session *s, dev_t dev, bool open_device, SessionDevice **ret)`
  - `session_device_free` (function, line 420) `SessionDevice *session_device_free(SessionDevice *sd)`
  - `session_device_complete_pause` (function, line 441) `void session_device_complete_pause(SessionDevice *sd)`
  - `session_device_resume_all` (function, line 458) `void session_device_resume_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 463) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_pause_all` (function, line 476) `void session_device_pause_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 481) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_try_pause_all` (function, line 490) `unsigned session_device_try_pause_all(Session *s)`
  - `HASHMAP_FOREACH` (function, line 496) `HASHMAP_FOREACH(sd, s->devices)`
  - `session_device_save` (function, line 507) `int session_device_save(SessionDevice *sd)`
  - `session_device_attach_fd` (function, line 535) `void session_device_attach_fd(SessionDevice *sd, int fd, bool active)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/missing-drm.h`, `src/basic/string-util.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/hidraw.h`, `src/include/uapi/linux/input.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind.h`, `src/shared/daemon-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/login/logind-session-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SessionDevice` (struct, line 14)
  - `DeviceType` (enum, line 7)
  - `session_device_new` (function, line 28) `int session_device_new(Session *s, dev_t dev, bool open_device, SessionDevice **ret);`
  - `session_device_free` (function, line 29) `SessionDevice *session_device_free(SessionDevice *sd);`
  - `session_device_complete_pause` (function, line 32) `void session_device_complete_pause(SessionDevice *sd);`
  - `session_device_resume_all` (function, line 34) `void session_device_resume_all(Session *s);`
  - `session_device_pause_all` (function, line 35) `void session_device_pause_all(Session *s);`
  - `session_device_try_pause_all` (function, line 36) `unsigned session_device_try_pause_all(Session *s);`
  - `session_device_save` (function, line 38) `int session_device_save(SessionDevice *sd);`
  - `session_device_attach_fd` (function, line 39) `void session_device_attach_fd(SessionDevice *sd, int fd, bool active);`
- Depends on: `src/basic/list.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-device.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind.c`

## src/login/logind-session.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `session_new` (function, line 58) `int session_new(Manager *m, const char *id, Session **ret)`
  - `session_dispatch_leader_pidfd` (function, line 97) `static int session_dispatch_leader_pidfd(sd_event_source *es, int fd, uint32_t revents, void *use...`
  - `session_watch_pidfd` (function, line 111) `static int session_watch_pidfd(Session *s)`
  - `session_reset_leader` (function, line 133) `static void session_reset_leader(Session *s, bool keep_fdstore)`
  - `session_free` (function, line 153) `Session* session_free(Session *s)`
  - `session_set_user` (function, line 225) `void session_set_user(Session *s, User *u)`
  - `session_set_leader_consume` (function, line 235) `int session_set_leader_consume(Session *s, PidRef _leader)`
  - `session_save_devices` (function, line 272) `static void session_save_devices(Session *s, FILE *f)`
  - `trigger_xaccess` (function, line 283) `static int trigger_xaccess(char * const *extra_devices)`
  - `STRV_FOREACH` (function, line 299) `STRV_FOREACH(tag, tags)`
  - `FOREACH_DEVICE` (function, line 305) `FOREACH_DEVICE(e, d)`
  - `STRV_FOREACH` (function, line 308) `STRV_FOREACH(tag, tags)
                        if (sd_device_has_current_tag(d, *tag))`
  - `session_save` (function, line 336) `int session_save(Session *s)`
  - `session_load_devices` (function, line 445) `static int session_load_devices(Session *s, const char *devices)`
  - `session_load_leader` (function, line 476) `static int session_load_leader(Session *s, uint64_t pidfdid)`
  - `session_load` (function, line 518) `int session_load(Session *s)`
  - `session_activate` (function, line 740) `int session_activate(Session *s)`
  - `session_start_scope` (function, line 777) `static int session_start_scope(Session *s, sd_bus_message *properties, sd_bus_error *error)`
  - `session_dispatch_stop_on_idle` (function, line 831) `static int session_dispatch_stop_on_idle(sd_event_source *source, uint64_t t, void *userdata)`
  - `session_setup_stop_on_idle_timer` (function, line 862) `static int session_setup_stop_on_idle_timer(Session *s)`
  - `session_start` (function, line 883) `int session_start(Session *s, sd_bus_message *properties, sd_bus_error *error)`
  - `session_stop_scope` (function, line 950) `static int session_stop_scope(Session *s, bool force)`
  - `session_stop` (function, line 998) `int session_stop(Session *s, bool force)`
  - `session_finalize` (function, line 1035) `int session_finalize(Session *s)`
  - `release_timeout_callback` (function, line 1084) `static int release_timeout_callback(sd_event_source *es, uint64_t usec, void *userdata)`
  - `session_release` (function, line 1093) `int session_release(Session *s)`
  - `session_is_active` (function, line 1110) `bool session_is_active(Session *s)`
  - `get_tty_atime` (function, line 1119) `static int get_tty_atime(const char *tty, usec_t *atime)`
  - `get_process_ctty_atime` (function, line 1142) `static int get_process_ctty_atime(pid_t pid, usec_t *atime)`
  - `session_get_idle_hint` (function, line 1156) `int session_get_idle_hint(Session *s, dual_timestamp *t)`
  - `session_set_idle_hint` (function, line 1211) `int session_set_idle_hint(Session *s, bool b)`
  - `session_get_locked_hint` (function, line 1236) `int session_get_locked_hint(Session *s)`
  - `session_set_locked_hint` (function, line 1242) `int session_set_locked_hint(Session *s, bool b)`
  - `session_set_type` (function, line 1258) `void session_set_type(Session *s, SessionType t)`
  - `session_set_class` (function, line 1269) `void session_set_class(Session *s, SessionClass c)`
  - `session_set_display` (function, line 1283) `int session_set_display(Session *s, const char *display)`
  - `session_set_tty` (function, line 1299) `int session_set_tty(Session *s, const char *tty)`
  - `session_may_gc` (function, line 1315) `bool session_may_gc(Session *s, bool drop_not_started)`
  - `session_add_to_gc_queue` (function, line 1359) `void session_add_to_gc_queue(Session *s)`
  - `session_get_state` (function, line 1369) `SessionState session_get_state(Session *s)`
  - `session_kill` (function, line 1385) `int session_kill(Session *s, KillWhom whom, int signo, sd_bus_error *error)`
  - `session_open_vt` (function, line 1408) `static int session_open_vt(Session *s, bool reopen)`
  - `session_prepare_vt` (function, line 1430) `static int session_prepare_vt(Session *s)`
  - `session_restore_vt` (function, line 1488) `static void session_restore_vt(Session *s)`
  - `session_leave_vt` (function, line 1515) `void session_leave_vt(Session *s)`
  - `session_is_controller` (function, line 1547) `bool session_is_controller(Session *s, const char *sender)`
  - `session_release_controller` (function, line 1551) `static void session_release_controller(Session *s, bool notify)`
  - `on_bus_track` (function, line 1574) `static int on_bus_track(sd_bus_track *track, void *userdata)`
  - `session_set_controller` (function, line 1584) `int session_set_controller(Session *s, const char *sender, bool force, bool prepare)`
  - `session_drop_controller` (function, line 1633) `void session_drop_controller(Session *s)`
  - `session_job_pending` (function, line 1646) `bool session_job_pending(Session *s)`
  - `session_send_create_reply` (function, line 1659) `int session_send_create_reply(Session *s, const sd_bus_error *error)`
  - `session_is_self` (function, line 1675) `bool session_is_self(const char *name)`
  - `session_is_auto` (function, line 1679) `bool session_is_auto(const char *name)`
  - `RELEASE_USEC` (macro, line 54) `#define RELEASE_USEC`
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
  - `session_new` (function, line 171) `int session_new(Manager *m, const char *id, Session **ret);`
  - `session_free` (function, line 172) `Session* session_free(Session *s);`
  - `session_set_user` (function, line 176) `void session_set_user(Session *s, User *u);`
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
  - `session_leave_vt` (function, line 210) `void session_leave_vt(Session *s);`
  - `session_is_controller` (function, line 212) `bool session_is_controller(Session *s, const char *sender);`
  - `session_set_controller` (function, line 213) `int session_set_controller(Session *s, const char *sender, bool force, bool prepare);`
  - `session_drop_controller` (function, line 214) `void session_drop_controller(Session *s);`
  - `session_job_pending` (function, line 216) `bool session_job_pending(Session *s);`
  - `session_send_create_reply` (function, line 218) `int session_send_create_reply(Session *s, const sd_bus_error *error);`
  - `session_is_self` (function, line 220) `bool session_is_self(const char *name);`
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
  - `SESSION_TYPE_IS_GRAPHICAL` (macro, line 82) `#define SESSION_TYPE_IS_GRAPHICAL(type)`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-utmp.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/test-login-tables.c`

## src/login/logind-user-dbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `property_get_uid` (function, line 23) `static int property_get_uid(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_gid` (function, line 40) `static int property_get_gid(
                sd_bus *bus,
                const char *path,
     ...`
  - `property_get_name` (function, line 57) `static int property_get_name(
                sd_bus *bus,
                const char *path,
    ...`
  - `property_get_display` (function, line 76) `static int property_get_display(
                sd_bus *bus,
                const char *path,
 ...`
  - `property_get_sessions` (function, line 98) `static int property_get_sessions(
                sd_bus *bus,
                const char *path,
...`
  - `LIST_FOREACH` (function, line 117) `LIST_FOREACH(sessions_by_user, session, u->sessions)`
  - `property_get_idle_hint` (function, line 133) `static int property_get_idle_hint(
                sd_bus *bus,
                const char *path,...`
  - `property_get_idle_since_hint` (function, line 150) `static int property_get_idle_since_hint(
                sd_bus *bus,
                const char ...`
  - `property_get_linger` (function, line 172) `static int property_get_linger(
                sd_bus *bus,
                const char *path,
  ...`
  - `bus_user_method_terminate` (function, line 192) `int bus_user_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `bus_user_method_kill` (function, line 218) `int bus_user_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `user_object_find` (function, line 252) `static int user_object_find(sd_bus *bus, const char *path, const char *interface, void *userdata,...`
  - `user_bus_path` (function, line 295) `char* user_bus_path(User *u)`
  - `user_node_enumerator` (function, line 306) `static int user_node_enumerator(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `HASHMAP_FOREACH` (function, line 317) `HASHMAP_FOREACH(user, m->users)`
  - `user_send_signal` (function, line 389) `int user_send_signal(User *u, bool new_user)`
  - `user_send_changed_strv` (function, line 406) `int user_send_changed_strv(User *u, char **properties)`
  - `BUS_DEFINE_PROPERTY_GET2` (function, line 74) `static BUS_DEFINE_PROPERTY_GET2(property_get_state, "s", User, user_get_state, user_state_to_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/login/logind-dbus.h`, `src/login/logind-session-dbus.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`

## src/login/logind-user-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `user_bus_path` (function, line 8) `char* user_bus_path(User *u);`
  - `user_send_signal` (function, line 10) `int user_send_signal(User *u, bool new_user);`
  - `user_send_changed_strv` (function, line 11) `int user_send_changed_strv(User *u, char **properties);`
  - `bus_user_method_terminate` (function, line 14) `int bus_user_method_terminate(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `bus_user_method_kill` (function, line 15) `int bus_user_method_kill(sd_bus_message *message, void *userdata, sd_bus_error *error);`
  - `user_object` (variable, line 6) `extern const BusObjectImplementation user_object;`
  - `user_send_changed` (macro, line 12) `#define user_send_changed(u, ...)`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`

## src/login/logind-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_new` (function, line 42) `int user_new(Manager *m, UserRecord *ur, User **ret)`
  - `user_free` (function, line 107) `User *user_free(User *u)`
  - `user_save_internal` (function, line 146) `static int user_save_internal(User *u)`
  - `LIST_FOREACH` (function, line 199) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 210) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 224) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 238) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 252) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `LIST_FOREACH` (function, line 266) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `user_save` (function, line 288) `int user_save(User *u)`
  - `user_load` (function, line 297) `int user_load(User *u)`
  - `user_start_runtime_dir` (function, line 341) `static int user_start_runtime_dir(User *u)`
  - `user_wants_service_manager` (function, line 361) `static bool user_wants_service_manager(const User *u)`
  - `user_start_service_manager` (function, line 374) `int user_start_service_manager(User *u)`
  - `update_slice_callback` (function, line 404) `static int update_slice_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `user_update_slice` (function, line 426) `static int user_update_slice(User *u)`
  - `FOREACH_ELEMENT` (function, line 462) `FOREACH_ELEMENT(st, settings)`
  - `user_start` (function, line 485) `int user_start(User *u)`
  - `user_stop_service` (function, line 537) `static void user_stop_service(User *u, bool force)`
  - `user_stop` (function, line 560) `int user_stop(User *u, bool force)`
  - `user_finalize` (function, line 590) `int user_finalize(User *u)`
  - `user_get_idle_hint` (function, line 624) `int user_get_idle_hint(User *u, dual_timestamp *t)`
  - `LIST_FOREACH` (function, line 630) `LIST_FOREACH(sessions_by_user, s, u->sessions)`
  - `user_check_linger_file` (function, line 662) `int user_check_linger_file(const User *u)`
  - `user_unit_active` (function, line 684) `static bool user_unit_active(User *u)`
  - `FOREACH_STRING` (function, line 691) `FOREACH_STRING(i, u->slice, u->runtime_dir_unit, u->service_manager_unit)`
  - `user_get_stop_delay` (function, line 704) `static usec_t user_get_stop_delay(User *u)`
  - `user_pinned_by_sessions` (function, line 716) `static bool user_pinned_by_sessions(User *u)`
  - `user_may_gc` (function, line 739) `bool user_may_gc(User *u, bool drop_not_started)`
  - `FOREACH_ARGUMENT` (function, line 772) `FOREACH_ARGUMENT(j, u->runtime_dir_job, u->service_manager_job)`
  - `user_add_to_gc_queue` (function, line 792) `void user_add_to_gc_queue(User *u)`
  - `user_get_state` (function, line 802) `UserState user_get_state(User *u)`
  - `LIST_FOREACH` (function, line 816) `LIST_FOREACH(sessions_by_user, i, u->sessions)`
  - `user_kill` (function, line 837) `int user_kill(User *u, int signo)`
  - `elect_display_filter` (function, line 843) `static bool elect_display_filter(Session *s)`
  - `elect_display_compare` (function, line 850) `static int elect_display_compare(Session *s1, Session *s2)`
  - `user_elect_display` (function, line 891) `void user_elect_display(User *u)`
  - `LIST_FOREACH` (function, line 898) `LIST_FOREACH(sessions_by_user, s, u->sessions)`
  - `user_stop_timeout_callback` (function, line 911) `static int user_stop_timeout_callback(sd_event_source *es, uint64_t usec, void *userdata)`
  - `user_update_last_session_timer` (function, line 919) `void user_update_last_session_timer(User *u)`
  - `config_parse_tmpfs_size` (function, line 980) `int config_parse_tmpfs_size(
                const char *unit,
                const char *filena...`
  - `config_parse_compat_user_tasks_max` (function, line 1022) `int config_parse_compat_user_tasks_max(
                const char *unit,
                const c...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/limits-util.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/login/logind-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user-dbus.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/clean-ipc.h`, `src/shared/mkdir-label.h`, `src/shared/serialize.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/login/logind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `User` (struct, line 26)
  - `UserState` (enum, line 8)
  - `UserGCMode` (enum, line 19)
  - `user_new` (function, line 65) `int user_new(Manager *m, UserRecord *ur, User **ret);`
  - `user_free` (function, line 66) `User *user_free(User *u);`
  - `user_start_service_manager` (function, line 70) `int user_start_service_manager(User *u);`
  - `user_start` (function, line 71) `int user_start(User *u);`
  - `user_may_gc` (function, line 73) `bool user_may_gc(User *u, bool drop_not_started);`
  - `user_add_to_gc_queue` (function, line 74) `void user_add_to_gc_queue(User *u);`
  - `user_stop` (function, line 75) `int user_stop(User *u, bool force);`
  - `user_finalize` (function, line 76) `int user_finalize(User *u);`
  - `user_get_idle_hint` (function, line 78) `int user_get_idle_hint(User *u, dual_timestamp *t);`
  - `user_save` (function, line 79) `int user_save(User *u);`
  - `user_load` (function, line 80) `int user_load(User *u);`
  - `user_kill` (function, line 81) `int user_kill(User *u, int signo);`
  - `user_check_linger_file` (function, line 82) `int user_check_linger_file(const User *u);`
  - `user_elect_display` (function, line 83) `void user_elect_display(User *u);`
  - `user_update_last_session_timer` (function, line 84) `void user_update_last_session_timer(User *u);`
- Depends on: `src/basic/list.h`, `src/basic/time-util.h`, `src/login/logind-forward.h`
- Imported by: `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/test-login-tables.c`

## src/login/logind-utmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_read_utmp` (function, line 15) `int manager_read_utmp(Manager *m)`
  - `manager_dispatch_utmp` (function, line 93) `static int manager_dispatch_utmp(sd_event_source *s, const struct inotify_event *event, void *use...`
  - `manager_connect_utmp` (function, line 106) `void manager_connect_utmp(Manager *m)`
  - `manager_reconnect_utmp` (function, line 137) `void manager_reconnect_utmp(Manager *m)`
  - `detection` (function, line 119) `* detection (which, for tty sessions, relies on the TTY used) */ r = sd_event_add_inotify(m->event, &s, UTMPX_FILE, IN_MODIFY|IN_MOVE_SELF|IN_DELETE_SELF|IN_ATTRIB, manager_dispatch_utmp, m);`
- Depends on: `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/login/logind-session.h`, `src/login/logind-utmp.h`, `src/login/logind.h`, `src/shared/utmp-wtmp.h`, `src/systemd/sd-event.h`

## src/login/logind-utmp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_read_utmp` (function, line 6) `int manager_read_utmp(Manager *m);`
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
  - `manager_varlink_get_session_by_peer` (function, line 26) `static int manager_varlink_get_session_by_peer(
                Manager *m,
                sd_va...`
  - `manager_varlink_get_session_by_name` (function, line 75) `static int manager_varlink_get_session_by_name(
                Manager *m,
                sd_va...`
  - `session_send_create_reply_varlink` (function, line 100) `int session_send_create_reply_varlink(Session *s, const sd_bus_error *error)`
  - `create_session_parameters_done` (function, line 152) `static void create_session_parameters_done(CreateSessionParameters *p)`
  - `vl_method_create_session` (function, line 157) `static int vl_method_create_session(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `vl_method_release_session` (function, line 302) `static int vl_method_release_session(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `manager_varlink_init` (function, line 339) `int manager_varlink_init(Manager *m, int fd)`
  - `manager_varlink_done` (function, line 392) `void manager_varlink_done(Manager *m)`
  - `manager_create_session` (function, line 104) `* finishes where manager_create_session() left off. */ _cleanup_(sd_varlink_unrefp) sd_varlink *vl = TAKE_PTR(s->create_link);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 132) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_session_class, SessionClass, session_class_from_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/login/logind-dbus.h`, `src/login/logind-seat.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind-varlink.h`, `src/login/logind.h`, `src/shared/user-record.h`, `src/shared/varlink-io.systemd.Login.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/login/logind-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_varlink_init` (function, line 6) `int manager_varlink_init(Manager *m, int fd);`
  - `manager_varlink_done` (function, line 7) `void manager_varlink_done(Manager *m);`
  - `session_send_create_reply_varlink` (function, line 9) `int session_send_create_reply_varlink(Session *s, const sd_bus_error *error);`
- Depends on: `src/login/logind-forward.h`
- Imported by: `src/login/logind-session.c`, `src/login/logind-varlink.c`, `src/login/logind.c`

## src/login/logind-wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `when_wall` (function, line 16) `static usec_t when_wall(usec_t n, usec_t elapse)`
  - `logind_wall_tty_filter` (function, line 35) `bool logind_wall_tty_filter(const char *tty, bool is_local, void *userdata)`
  - `warn_wall` (function, line 54) `static int warn_wall(Manager *m, usec_t n)`
  - `wall_message_timeout_handler` (function, line 90) `static int wall_message_timeout_handler(
                        sd_event_source *s,
            ...`
  - `manager_setup_wall_message_timer` (function, line 120) `int manager_setup_wall_message_timer(Manager *m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-event/event-util.h`, `src/login/logind.h`, `src/shared/wall.h`, `src/systemd/sd-messages.h`

## src/login/logind.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_new` (function, line 59) `static int manager_new(Manager **ret)`
  - `manager_free` (function, line 115) `static Manager* manager_free(Manager *m)`
  - `manager_enumerate_devices` (function, line 183) `static int manager_enumerate_devices(Manager *m)`
  - `FOREACH_DEVICE` (function, line 202) `FOREACH_DEVICE(e, d)`
  - `manager_enumerate_buttons` (function, line 211) `static int manager_enumerate_buttons(Manager *m)`
  - `FOREACH_DEVICE` (function, line 236) `FOREACH_DEVICE(e, d)`
  - `manager_enumerate_seats` (function, line 245) `static int manager_enumerate_seats(Manager *m)`
  - `FOREACH_DIRENT` (function, line 263) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_linger_users` (function, line 283) `static int manager_enumerate_linger_users(Manager *m)`
  - `FOREACH_DIRENT` (function, line 297) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_users` (function, line 318) `static int manager_enumerate_users(Manager *m)`
  - `FOREACH_DIRENT` (function, line 336) `FOREACH_DIRENT(de, d, return -errno)`
  - `parse_fdname` (function, line 364) `static int parse_fdname(const char *fdname, char **ret_session_id, dev_t *ret_devno)`
  - `deliver_session_device_fd` (function, line 409) `static int deliver_session_device_fd(Session *s, const char *fdname, int fd, dev_t devno)`
  - `deliver_session_leader_fd_consume` (function, line 444) `static int deliver_session_leader_fd_consume(Session *s, const char *fdname, int fd_consume)`
  - `manager_attach_session_fd_one_consume` (function, line 499) `static int manager_attach_session_fd_one_consume(Manager *m, const char *fdname, int fd)`
  - `manager_enumerate_sessions` (function, line 538) `static int manager_enumerate_sessions(Manager *m)`
  - `FOREACH_DIRENT` (function, line 553) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_enumerate_fds` (function, line 576) `static int manager_enumerate_fds(Manager *m, int *ret_varlink_fd)`
  - `manager_enumerate_inhibitors` (function, line 605) `static int manager_enumerate_inhibitors(Manager *m)`
  - `FOREACH_DIRENT` (function, line 619) `FOREACH_DIRENT(de, d, return -errno)`
  - `manager_dispatch_seat_udev` (function, line 638) `static int manager_dispatch_seat_udev(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_dispatch_device_udev` (function, line 659) `static int manager_dispatch_device_udev(sd_device_monitor *monitor, sd_device *device, void *user...`
  - `manager_dispatch_uaccess_udev` (function, line 688) `static int manager_dispatch_uaccess_udev(sd_device_monitor *monitor, sd_device *device, void *use...`
  - `manager_dispatch_vcsa_udev` (function, line 717) `static int manager_dispatch_vcsa_udev(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `manager_dispatch_button_udev` (function, line 740) `static int manager_dispatch_button_udev(sd_device_monitor *monitor, sd_device *device, void *user...`
  - `manager_dispatch_console` (function, line 752) `static int manager_dispatch_console(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_reserve_vt` (function, line 762) `static int manager_reserve_vt(Manager *m)`
  - `manager_connect_bus` (function, line 785) `static int manager_connect_bus(Manager *m)`
  - `manager_vt_switch` (function, line 841) `static int manager_vt_switch(sd_event_source *src, const struct signalfd_siginfo *si, void *data)`
  - `LIST_FOREACH` (function, line 893) `else
                LIST_FOREACH(sessions_by_seat, iter, m->seat0->sessions)
                   ...`
  - `manager_connect_console` (function, line 902) `static int manager_connect_console(Manager *m)`
  - `manager_connect_udev` (function, line 952) `static int manager_connect_udev(Manager *m)`
  - `FOREACH_STRING` (function, line 984) `FOREACH_STRING(s, "input", "graphics", "drm")`
  - `manager_gc` (function, line 1068) `static void manager_gc(Manager *m, bool drop_not_started)`
  - `manager_dispatch_idle_action` (function, line 1115) `static int manager_dispatch_idle_action(sd_event_source *s, uint64_t t, void *userdata)`
  - `manager_dispatch_reload_signal` (function, line 1188) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_startup` (function, line 1205) `static int manager_startup(Manager *m)`
  - `HASHMAP_FOREACH` (function, line 1301) `HASHMAP_FOREACH(inhibitor, m->inhibitors)`
  - `manager_run` (function, line 1319) `static int manager_run(Manager *m)`
  - `run` (function, line 1345) `static int run(int argc, char *argv[])`
  - `wrong` (function, line 852) `* notion of the active VT might be wrong (for instance if the switch * happens while we setup VT_PROCESS). Therefore, read the current VT * first and then use s->active->vtnr as reference. Note that t`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/logind-button.h`, `src/login/logind-dbus.h`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind-utmp.h`, `src/login/logind-varlink.h`, `src/login/logind.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/service-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`

## src/login/logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 11)
  - `manager_reset_config` (function, line 143) `void manager_reset_config(Manager *m);`
  - `manager_parse_config_file` (function, line 144) `int manager_parse_config_file(Manager *m);`
  - `manager_add_device` (function, line 146) `int manager_add_device(Manager *m, const char *sysfs, bool master, Device **ret_device);`
  - `manager_add_button` (function, line 147) `int manager_add_button(Manager *m, const char *name, Button **ret_button);`
  - `manager_add_seat` (function, line 148) `int manager_add_seat(Manager *m, const char *id, Seat **ret_seat);`
  - `manager_add_session` (function, line 149) `int manager_add_session(Manager *m, const char *id, Session **ret_session);`
  - `manager_add_user` (function, line 150) `int manager_add_user(Manager *m, UserRecord *ur, User **ret_user);`
  - `manager_add_user_by_name` (function, line 151) `int manager_add_user_by_name(Manager *m, const char *name, User **ret_user);`
  - `manager_add_user_by_uid` (function, line 152) `int manager_add_user_by_uid(Manager *m, uid_t uid, User **ret_user);`
  - `manager_add_inhibitor` (function, line 153) `int manager_add_inhibitor(Manager *m, const char* id, Inhibitor **ret_inhibitor);`
  - `manager_process_seat_device` (function, line 155) `int manager_process_seat_device(Manager *m, sd_device *d);`
  - `manager_process_button_device` (function, line 156) `int manager_process_button_device(Manager *m, sd_device *d, Button **ret_button);`
  - `manager_spawn_autovt` (function, line 158) `int manager_spawn_autovt(Manager *m, unsigned vtnr);`
  - `manager_shall_kill` (function, line 160) `bool manager_shall_kill(Manager *m, const char *user);`
  - `manager_get_idle_hint` (function, line 162) `int manager_get_idle_hint(Manager *m, dual_timestamp *t);`
  - `manager_get_user_by_pid` (function, line 164) `int manager_get_user_by_pid(Manager *m, pid_t pid, User **ret);`
  - `manager_get_session_by_pidref` (function, line 165) `int manager_get_session_by_pidref(Manager *m, const PidRef *pid, Session **ret);`
  - `manager_get_session_by_leader` (function, line 166) `int manager_get_session_by_leader(Manager *m, const PidRef *pid, Session **ret);`
  - `manager_is_lid_closed` (function, line 168) `bool manager_is_lid_closed(Manager *m);`
  - `manager_is_docked_or_external_displays` (function, line 169) `bool manager_is_docked_or_external_displays(Manager *m);`
  - `manager_is_on_external_power` (function, line 170) `bool manager_is_on_external_power(void);`
  - `manager_all_buttons_ignored` (function, line 171) `bool manager_all_buttons_ignored(Manager *m);`
  - `logind_gperf_lookup` (function, line 174) `const struct ConfigPerfItem* logind_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `manager_set_lid_switch_ignore` (function, line 176) `int manager_set_lid_switch_ignore(Manager *m, usec_t until);`
  - `manager_setup_wall_message_timer` (function, line 181) `int manager_setup_wall_message_timer(Manager *m);`
  - `logind_wall_tty_filter` (function, line 182) `bool logind_wall_tty_filter(const char *tty, bool is_local, void *userdata);`
  - `manager_read_efi_boot_loader_entries` (function, line 184) `int manager_read_efi_boot_loader_entries(Manager *m);`
- Depends on: `src/basic/list.h`, `src/login/logind-action.h`, `src/login/logind-forward.h`, `src/shared/calendarspec.h`
- Imported by: `src/login/logind-action.c`, `src/login/logind-brightness.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-inhibit.c`, `src/login/logind-polkit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-utmp.c`, `src/login/logind-varlink.c`, `src/login/logind-wall.c`, `src/login/logind.c`

## src/login/pam_systemd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionContext` (struct, line 808)
  - `parse_caps` (function, line 58) `static int parse_caps(
                pam_handle_t *pamh,
                const char *value,
   ...`
  - `parse_argv` (function, line 114) `static int parse_argv(
                pam_handle_t *pamh,
                int argc, const char *...`
  - `acquire_user_record` (function, line 181) `static int acquire_user_record(pam_handle_t *pamh, UserRecord **ret_record)`
  - `display_is_local` (function, line 260) `static bool display_is_local(const char *display)`
  - `socket_from_display` (function, line 268) `static int socket_from_display(const char *display)`
  - `get_seat_from_display` (function, line 320) `static int get_seat_from_display(const char *display, const char **seat, uint32_t *vtnr)`
  - `append_session_memory_max` (function, line 366) `static int append_session_memory_max(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_runtime_max_sec` (function, line 392) `static int append_session_runtime_max_sec(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_tasks_max` (function, line 412) `static int append_session_tasks_max(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_cpu_weight` (function, line 432) `static int append_session_cpu_weight(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `append_session_io_weight` (function, line 451) `static int append_session_io_weight(pam_handle_t *pamh, sd_bus_message *m, const char *limit)`
  - `getenv_harder` (function, line 470) `static const char* getenv_harder(pam_handle_t *pamh, const char *key, const char *fallback)`
  - `getenv_harder_bool` (function, line 497) `static bool getenv_harder_bool(pam_handle_t *pamh, const char *key, bool fallback)`
  - `getenv_harder_uint32` (function, line 519) `static uint32_t getenv_harder_uint32(pam_handle_t *pamh, const char *key, uint32_t fallback)`
  - `update_environment` (function, line 541) `static int update_environment(pam_handle_t *pamh, const char *key, const char *value)`
  - `propagate_credential_to_environment` (function, line 574) `static int propagate_credential_to_environment(pam_handle_t *pamh, bool debug, const char *creden...`
  - `validate_runtime_directory` (function, line 599) `static bool validate_runtime_directory(pam_handle_t *pamh, const char *path, uid_t uid)`
  - `pam_putenv_and_log` (function, line 639) `static int pam_putenv_and_log(pam_handle_t *pamh, const char *e, bool debug)`
  - `apply_user_record_settings` (function, line 654) `static int apply_user_record_settings(
                pam_handle_t *pamh,
                UserRe...`
  - `STRV_FOREACH` (function, line 671) `STRV_FOREACH(i, ur->environment)`
  - `pick_default_capability_ambient_set` (function, line 793) `static uint64_t pick_default_capability_ambient_set(
                UserRecord *ur,
            ...`
  - `session_context_done` (function, line 830) `static void session_context_done(SessionContext *c)`
  - `create_session_message` (function, line 834) `static int create_session_message(
                sd_bus *bus,
                pam_handle_t *pam...`
  - `session_context_mangle` (function, line 919) `static void session_context_mangle(
                pam_handle_t *pamh,
                SessionCo...`
  - `can_use_varlink` (function, line 1057) `static bool can_use_varlink(const SessionContext *c)`
  - `register_session` (function, line 1067) `static int register_session(
                pam_handle_t *pamh,
                SessionContext *...`
  - `import_shell_credentials` (function, line 1367) `static int import_shell_credentials(pam_handle_t *pamh, bool debug)`
  - `STRV_FOREACH_PAIR` (function, line 1379) `STRV_FOREACH_PAIR(k, v, propagate)`
  - `mkdir_chown_open_directory` (function, line 1388) `static int mkdir_chown_open_directory(
                int parent_fd,
                const char ...`
  - `make_area_runtime_directory` (function, line 1445) `static int make_area_runtime_directory(
                pam_handle_t *pamh,
                UserR...`
  - `export_legacy_dbus_address` (function, line 1481) `static int export_legacy_dbus_address(pam_handle_t *pamh, const char *runtime)`
  - `setup_runtime_directory` (function, line 1513) `static int setup_runtime_directory(
                pam_handle_t *pamh,
                UserRecor...`
  - `setup_environment` (function, line 1553) `static int setup_environment(
                pam_handle_t *pamh,
                UserRecord *ur,...`
  - `open_osc_context` (function, line 1623) `static int open_osc_context(pam_handle_t *pamh, const char *session_type, UserRecord *ur, bool de...`
  - `close_osc_context` (function, line 1694) `static int close_osc_context(pam_handle_t *pamh, bool debug)`
  - `pam_sm_open_session` (function, line 1744) `_public_ PAM_EXTERN int pam_sm_open_session(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_close_session` (function, line 1841) `_public_ PAM_EXTERN int pam_sm_close_session(
                pam_handle_t *pamh,
               ...`
  - `it` (function, line 1599) `* going to invalidate it (if it points into the environment block), via the * update_environment() call below */ area_copy = strdup(area);`
  - `LOGIN_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 56) `#define LOGIN_SLOW_BUS_CALL_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/locale-util.h`, `src/basic/login-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/cgroup-setup.h`, `src/shared/creds-util.h`, `src/shared/osc-context.h`, `src/shared/pam-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`

## src/login/pam_systemd_loadkey.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pam_sm_authenticate` (function, line 13) `_public_ PAM_EXTERN int pam_sm_authenticate(
                pam_handle_t *pamh,
                ...`
  - `pam_sm_setcred` (function, line 91) `_public_ PAM_EXTERN int pam_sm_setcred(
                pam_handle_t *pamh,
                int f...`
- Depends on: `src/basic/keyring-util.h`, `src/basic/nulstr-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/pam-util.h`

## src/login/sysfs-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_sysfs_one` (function, line 14) `static int show_sysfs_one(
                const char *seat,
                sd_device **dev_list...`
  - `show_sysfs` (function, line 126) `int show_sysfs(const char *seat, const char *prefix, unsigned n_columns, OutputFlags flags)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glyph-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/login/sysfs-show.h`, `src/systemd/sd-device.h`

## src/login/sysfs-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `show_sysfs` (function, line 7) `int show_sysfs(const char *seat, const char *prefix, unsigned columns, OutputFlags flags);`
- Depends on: `src/shared/output-mode.h`, `src/shared/shared-forward.h`
- Imported by: `src/login/loginctl.c`, `src/login/sysfs-show.c`

## src/login/test-inhibit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibit` (function, line 12) `static int inhibit(sd_bus *bus, const char *what)`
  - `print_inhibitors` (function, line 29) `static void print_inhibitors(sd_bus *bus)`
  - `main` (function, line 54) `int main(int argc, char *argv[])`
- Depends on: `src/basic/fd-util.h`, `src/include/override/fcntl.h`, `src/shared/bus-locator.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/login/test-login-shared.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(session_id_valid)`
- Depends on: `src/basic/login-util.h`, `src/shared/tests.h`

## src/login/test-login-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_sleep_handle_action` (function, line 10) `static void test_sleep_handle_action(void)`
  - `main` (function, line 24) `int main(int argc, char **argv)`
- Depends on: `src/login/logind-action.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/shared/sleep-config.h`, `src/shared/test-tables.h`, `src/shared/tests.h`

## src/login/test-session-properties.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ELEMENT` (function, line 44) `FOREACH_ELEMENT(i, types)`
  - `intro` (function, line 176) `static int intro(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/shared/bus-locator.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/login/user-runtime-dir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_runtime_dir_properties` (function, line 34) `static int acquire_runtime_dir_properties(uint64_t *ret_size, uint64_t *ret_inodes)`
  - `user_mkdir_runtime_path` (function, line 69) `static int user_mkdir_runtime_path(
                const char *runtime_path,
                uid...`
  - `do_mount` (function, line 135) `static int do_mount(UserRecord *ur)`
  - `user_remove_runtime_path` (function, line 155) `static int user_remove_runtime_path(const char *runtime_path)`
  - `do_umount` (function, line 178) `static int do_umount(const char *user)`
  - `apply_tmpfs_quota` (function, line 201) `static int apply_tmpfs_quota(
                char **paths,
                uid_t uid,
          ...`
  - `STRV_FOREACH` (function, line 212) `STRV_FOREACH(p, paths)`
  - `do_tmpfs_quota` (function, line 303) `static int do_tmpfs_quota(UserRecord *ur)`
  - `run` (function, line 327) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/quota-util.h`, `src/shared/rm-rf.h`, `src/shared/smack-util.h`, `src/shared/userdb.h`, `src/systemd/sd-bus.h`
