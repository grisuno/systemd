# Subsystem: userdb

## src/userdb/userdbctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_disposition_to_color` (function, line 77) `static const char *user_disposition_to_color(UserDisposition d)`
  - `shell_to_color` (function, line 101) `static const char* shell_to_color(const char *shell)`
  - `show_user` (function, line 105) `static int show_user(UserRecord *ur, Table *table)`
  - `test_show_mapped` (function, line 171) `static bool test_show_mapped(void)`
  - `table_add_uid_boundaries` (function, line 229) `static int table_add_uid_boundaries(Table *table, const UIDRange *p)`
  - `FOREACH_ELEMENT` (function, line 234) `FOREACH_ELEMENT(i, uid_range_table)`
  - `add_unavailable_uid` (function, line 310) `static int add_unavailable_uid(Table *table, uid_t start, uid_t end)`
  - `table_add_uid_map` (function, line 367) `static int table_add_uid_map(
                Table *table,
                const UIDRange *p,
  ...`
  - `FOREACH_ARRAY` (function, line 381) `FOREACH_ARRAY(x, p->entries, p->n_entries)`
  - `verb_display_user` (function, line 409) `static int verb_display_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 456) `STRV_FOREACH(i, argv + 1)`
  - `show_group` (function, line 560) `static int show_group(GroupRecord *gr, Table *table)`
  - `table_add_gid_boundaries` (function, line 626) `static int table_add_gid_boundaries(Table *table, const UIDRange *p)`
  - `FOREACH_ELEMENT` (function, line 631) `FOREACH_ELEMENT(i, uid_range_table)`
  - `add_unavailable_gid` (function, line 701) `static int add_unavailable_gid(Table *table, uid_t start, uid_t end)`
  - `verb_display_group` (function, line 752) `static int verb_display_group(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 798) `STRV_FOREACH(i, argv + 1)`
  - `show_membership` (function, line 900) `static int show_membership(const char *user, const char *group, Table *table)`
  - `verb_display_memberships` (function, line 953) `static int verb_display_memberships(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_display_services` (function, line 1049) `static int verb_display_services(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_DIRENT` (function, line 1073) `FOREACH_DIRENT(de, d, return -errno)`
  - `verb_ssh_authorized_keys` (function, line 1116) `static int verb_ssh_authorized_keys(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `write_membership` (function, line 1199) `static int write_membership(int dir_fd, const char *dir, const char *user, const char *group)`
  - `load_credential_one` (function, line 1224) `static int load_credential_one(
                int credential_dir_fd,
                const char...`
  - `STRV_FOREACH` (function, line 1463) `else
                STRV_FOREACH(u, gr->members)`
  - `WITH_UMASK` (function, line 1477) `WITH_UMASK(0000)`
  - `verb_load_credentials` (function, line 1499) `static int verb_load_credentials(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1518) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `help` (function, line 1534) `static int help(void)`
  - `verb_help` (function, line 1592) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1596) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1876) `static int run(int argc, char *argv[])`

## src/userdb/userdbd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_worker_exit` (function, line 33) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 57) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_deferred_start_worker` (function, line 66) `static int on_deferred_start_worker(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_new` (function, line 77) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 121) `Manager* manager_free(Manager *m)`
  - `manager_current_workers` (function, line 137) `static size_t manager_current_workers(Manager *m)`
  - `start_one_worker` (function, line 143) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 231) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_make_listen_socket` (function, line 281) `static int manager_make_listen_socket(Manager *m)`
  - `FOREACH_STRING` (function, line 307) `FOREACH_STRING(alias,
                       "/run/systemd/userdb/io.systemd.NameServiceSwitch",
...`
  - `manager_scan_listen_fds` (function, line 322) `static int manager_scan_listen_fds(Manager *m)`
  - `manager_startup` (function, line 338) `int manager_startup(Manager *m)`
  - `LISTEN_TIMEOUT_USEC` (macro, line 29)

## src/userdb/userdbd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `USERDB_WORKERS_MIN` (macro, line 6)
  - `USERDB_WORKERS_MAX` (macro, line 8)

## src/userdb/userdbd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 25) `static int run(int argc, char *argv[])`

## src/userdb/userwork.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 32)
  - `MembershipLookupParameters` (struct, line 375)
  - `lookup_parameters_done` (function, line 41) `static void lookup_parameters_done(LookupParameters *p)`
  - `add_nss_service` (function, line 47) `static int add_nss_service(sd_json_variant **v)`
  - `build_user_json` (function, line 81) `static int build_user_json(sd_varlink *link, UserRecord *ur, sd_json_variant **ret)`
  - `userdb_flags_from_service` (function, line 125) `static int userdb_flags_from_service(sd_varlink *link, const char *service, UserDBFlags *ret)`
  - `vl_method_get_user_record` (function, line 141) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 239) `static int build_group_json(sd_varlink *link, GroupRecord *gr, sd_json_variant **ret)`
  - `vl_method_get_group_record` (function, line 283) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 380) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `process_connection` (function, line 442) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `run` (function, line 478) `static int run(int argc, char *argv[])`
  - `ITERATIONS_MAX` (macro, line 25)
  - `RUNTIME_MAX_USEC` (macro, line 27)
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 28)
  - `CONNECTION_IDLE_USEC` (macro, line 29)
  - `LISTEN_IDLE_USEC` (macro, line 30)
