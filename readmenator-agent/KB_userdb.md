# Subsystem: userdb

## src/userdb/userdbctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_disposition_to_color` (function, line 78) `static const char *user_disposition_to_color(UserDisposition d)`
  - `shell_to_color` (function, line 102) `static const char* shell_to_color(const char *shell)`
  - `show_user` (function, line 106) `static int show_user(UserRecord *ur, Table *table)`
  - `test_show_mapped` (function, line 172) `static bool test_show_mapped(void)`
  - `table_add_uid_boundaries` (function, line 230) `static int table_add_uid_boundaries(Table *table, const UIDRange *p)`
  - `FOREACH_ELEMENT` (function, line 235) `FOREACH_ELEMENT(i, uid_range_table)`
  - `add_unavailable_uid` (function, line 311) `static int add_unavailable_uid(Table *table, uid_t start, uid_t end)`
  - `table_add_uid_map` (function, line 368) `static int table_add_uid_map(
                Table *table,
                const UIDRange *p,
  ...`
  - `FOREACH_ARRAY` (function, line 382) `FOREACH_ARRAY(x, p->entries, p->n_entries)`
  - `verb_display_user` (function, line 410) `static int verb_display_user(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 456) `STRV_FOREACH(i, argv + 1)`
  - `show_group` (function, line 561) `static int show_group(GroupRecord *gr, Table *table)`
  - `table_add_gid_boundaries` (function, line 627) `static int table_add_gid_boundaries(Table *table, const UIDRange *p)`
  - `FOREACH_ELEMENT` (function, line 632) `FOREACH_ELEMENT(i, uid_range_table)`
  - `add_unavailable_gid` (function, line 702) `static int add_unavailable_gid(Table *table, uid_t start, uid_t end)`
  - `verb_display_group` (function, line 753) `static int verb_display_group(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 798) `STRV_FOREACH(i, argv + 1)`
  - `show_membership` (function, line 901) `static int show_membership(const char *user, const char *group, Table *table)`
  - `verb_display_memberships` (function, line 954) `static int verb_display_memberships(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_display_services` (function, line 1050) `static int verb_display_services(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_DIRENT` (function, line 1074) `FOREACH_DIRENT(de, d, return -errno)`
  - `verb_ssh_authorized_keys` (function, line 1117) `static int verb_ssh_authorized_keys(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `write_membership` (function, line 1200) `static int write_membership(int dir_fd, const char *dir, const char *user, const char *group)`
  - `load_credential_one` (function, line 1225) `static int load_credential_one(
                int credential_dir_fd,
                const char...`
  - `STRV_FOREACH` (function, line 1464) `else
                STRV_FOREACH(u, gr->members)`
  - `WITH_UMASK` (function, line 1478) `WITH_UMASK(0000)`
  - `verb_load_credentials` (function, line 1500) `static int verb_load_credentials(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1519) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `help` (function, line 1535) `static int help(void)`
  - `verb_help` (function, line 1593) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1597) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1877) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/dirent-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/recurse-dir.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/user-record-show.h`, `src/shared/userdb.h`, `src/shared/verbs.h`

## src/userdb/userdbd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_worker_exit` (function, line 34) `static int on_worker_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_sigusr2` (function, line 58) `static int on_sigusr2(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `on_deferred_start_worker` (function, line 67) `static int on_deferred_start_worker(sd_event_source *s, uint64_t usec, void *userdata)`
  - `manager_new` (function, line 78) `int manager_new(Manager **ret)`
  - `manager_free` (function, line 122) `Manager* manager_free(Manager *m)`
  - `manager_current_workers` (function, line 138) `static size_t manager_current_workers(Manager *m)`
  - `start_one_worker` (function, line 144) `static int start_one_worker(Manager *m)`
  - `start_workers` (function, line 232) `static int start_workers(Manager *m, bool explicit_request)`
  - `manager_make_listen_socket` (function, line 282) `static int manager_make_listen_socket(Manager *m)`
  - `FOREACH_STRING` (function, line 308) `FOREACH_STRING(alias,
                       "/run/systemd/userdb/io.systemd.NameServiceSwitch",
...`
  - `manager_scan_listen_fds` (function, line 323) `static int manager_scan_listen_fds(Manager *m)`
  - `manager_startup` (function, line 339) `int manager_startup(Manager *m)`
  - `LISTEN_TIMEOUT_USEC` (macro, line 30) `#define LISTEN_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/common-signal.h`, `src/systemd/sd-daemon.h`, `src/userdb/userdbd-manager.h`

## src/userdb/userdbd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `manager_new` (function, line 23) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 24) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 27) `int manager_startup(Manager *m);`
  - `USERDB_WORKERS_MIN` (macro, line 7) `#define USERDB_WORKERS_MIN`
  - `USERDB_WORKERS_MAX` (macro, line 8) `#define USERDB_WORKERS_MAX`
- Depends on: `src/basic/ratelimit.h`, `src/shared/shared-forward.h`
- Imported by: `src/userdb/userdbd-manager.c`, `src/userdb/userdbd.c`

## src/userdb/userdbd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 26) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/log.h`, `src/include/musl/stdlib.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`, `src/userdb/userdbd-manager.h`

## src/userdb/userwork.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupParameters` (struct, line 32)
  - `MembershipLookupParameters` (struct, line 375)
  - `lookup_parameters_done` (function, line 42) `static void lookup_parameters_done(LookupParameters *p)`
  - `add_nss_service` (function, line 48) `static int add_nss_service(sd_json_variant **v)`
  - `build_user_json` (function, line 82) `static int build_user_json(sd_varlink *link, UserRecord *ur, sd_json_variant **ret)`
  - `userdb_flags_from_service` (function, line 126) `static int userdb_flags_from_service(sd_varlink *link, const char *service, UserDBFlags *ret)`
  - `vl_method_get_user_record` (function, line 142) `static int vl_method_get_user_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `build_group_json` (function, line 240) `static int build_group_json(sd_varlink *link, GroupRecord *gr, sd_json_variant **ret)`
  - `vl_method_get_group_record` (function, line 284) `static int vl_method_get_group_record(sd_varlink *link, sd_json_variant *parameters, sd_varlink_m...`
  - `vl_method_get_memberships` (function, line 381) `static int vl_method_get_memberships(sd_varlink *link, sd_json_variant *parameters, sd_varlink_me...`
  - `process_connection` (function, line 443) `static int process_connection(sd_varlink_server *server, int _fd)`
  - `run` (function, line 479) `static int run(int argc, char *argv[])`
  - `ITERATIONS_MAX` (macro, line 26) `#define ITERATIONS_MAX`
  - `RUNTIME_MAX_USEC` (macro, line 27) `#define RUNTIME_MAX_USEC`
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 28) `#define PRESSURE_SLEEP_TIME_USEC`
  - `CONNECTION_IDLE_USEC` (macro, line 29) `#define CONNECTION_IDLE_USEC`
  - `LISTEN_IDLE_USEC` (macro, line 30) `#define LISTEN_IDLE_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/group-record.h`, `src/shared/main-func.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`
