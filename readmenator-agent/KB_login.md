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

## src/login/loginctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SessionStatusInfo` (struct, line 57)
  - `UserStatusInfo` (struct, line 80)
  - `SeatStatusInfo` (struct, line 91)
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

## src/login/logind-action.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HandleActionData` (struct, line 56)
  - `handle_action_valid` (function, line 43) `static inline bool handle_action_valid(HandleAction a)`
  - `HANDLE_ACTION_IS_SHUTDOWN` (function, line 47) `static inline bool HANDLE_ACTION_IS_SHUTDOWN(HandleAction a)`
  - `HANDLE_ACTION_IS_SLEEP` (function, line 51) `static inline bool HANDLE_ACTION_IS_SLEEP(HandleAction a)`
  - `HANDLE_ACTION_SLEEP_MASK_DEFAULT` (macro, line 41)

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

## src/login/logind-brightness.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `_KEY_MAX_INTERESTED` (macro, line 22)
  - `ULONG_BITS` (macro, line 51)
  - `LONG_PRESS_DURATION` (macro, line 53)

## src/login/logind-button.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Button` (struct, line 20)
  - `BUTTON_MODIFIER_HAS_SHIFT` (macro, line 15)
  - `BUTTON_MODIFIER_HAS_CTRL` (macro, line 17)
  - `BUTTON_MODIFIER_HAS_ALT` (macro, line 18)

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
  - `WALL_MESSAGE_MAX` (macro, line 77)
  - `SHUTDOWN_SCHEDULE_FILE` (macro, line 78)

## src/login/logind-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_send_changed` (macro, line 20)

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

## src/login/logind-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Device` (struct, line 8)

## src/login/logind-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/login/logind-inhibit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Inhibitor` (struct, line 29)
  - `inhibit_what_is_valid` (function, line 82) `static inline bool inhibit_what_is_valid(InhibitWhat w)`

## src/login/logind-polkit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_polkit_chvt` (function, line 6) `int check_polkit_chvt(sd_bus_message *message, Manager *manager, sd_bus_error *error)`

## src/login/logind-polkit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/login/logind-seat-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `seat_send_changed` (macro, line 12)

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

## src/login/logind-seat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Seat` (struct, line 7)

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

## src/login/logind-session-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `session_send_changed` (macro, line 12)

## src/login/logind-session-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/login/logind-session-device.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SessionDevice` (struct, line 14)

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
  - `RELEASE_USEC` (macro, line 53)

## src/login/logind-session.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Session` (struct, line 99)
  - `SESSION_CLASS_IS_EARLY` (macro, line 37)
  - `SESSION_CLASS_WANTS_SCOPE` (macro, line 40)
  - `SESSION_CLASS_WANTS_SERVICE_MANAGER` (macro, line 45)
  - `SESSION_CLASS_PIN_USER` (macro, line 48)
  - `SESSION_CLASS_CAN_IDLE` (macro, line 51)
  - `SESSION_CLASS_CAN_LOCK` (macro, line 54)
  - `SESSION_CLASS_CAN_DISPLAY` (macro, line 57)
  - `SESSION_CLASS_CAN_STOP_ON_IDLE` (macro, line 60)
  - `SESSION_CLASS_CAN_TAKE_DEVICE` (macro, line 63)
  - `SESSION_CLASS_CAN_CHANGE_TYPE` (macro, line 66)
  - `SESSION_CLASS_IS_INHIBITOR_LIKE` (macro, line 69)
  - `SESSION_TYPE_IS_GRAPHICAL` (macro, line 81)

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

## src/login/logind-user-dbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `user_send_changed` (macro, line 12)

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

## src/login/logind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `User` (struct, line 26)

## src/login/logind-utmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_read_utmp` (function, line 14) `int manager_read_utmp(Manager *m)`
  - `manager_dispatch_utmp` (function, line 93) `static int manager_dispatch_utmp(sd_event_source *s, const struct inotify_event *event, void *use...`
  - `manager_connect_utmp` (function, line 105) `void manager_connect_utmp(Manager *m)`
  - `manager_reconnect_utmp` (function, line 136) `void manager_reconnect_utmp(Manager *m)`

## src/login/logind-utmp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/login/logind-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CreateSessionParameters` (struct, line 135)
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

## src/login/logind-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/login/logind.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 11)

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
  - `LOGIN_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 55)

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

## src/login/sysfs-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_sysfs_one` (function, line 13) `static int show_sysfs_one(
                const char *seat,
                sd_device **dev_list...`
  - `show_sysfs` (function, line 125) `int show_sysfs(const char *seat, const char *prefix, unsigned n_columns, OutputFlags flags)`

## src/login/sysfs-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/login/test-inhibit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inhibit` (function, line 11) `static int inhibit(sd_bus *bus, const char *what)`
  - `print_inhibitors` (function, line 28) `static void print_inhibitors(sd_bus *bus)`
  - `main` (function, line 53) `int main(int argc, char *argv[])`

## src/login/test-login-shared.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(session_id_valid)`

## src/login/test-login-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_sleep_handle_action` (function, line 9) `static void test_sleep_handle_action(void)`
  - `main` (function, line 23) `int main(int argc, char **argv)`

## src/login/test-session-properties.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ELEMENT` (function, line 44) `FOREACH_ELEMENT(i, types)`
  - `intro` (function, line 175) `static int intro(void)`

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
