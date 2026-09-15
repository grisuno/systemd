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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 65) `STATIC_DESTRUCTOR_REGISTER(arg_services, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 75) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(output, Output);`
  - `assert` (function, line 79) `assert(d >= 0);`
  - `ansi_red` (function, line 83) `case USER_INTRINSIC: return ansi_red();`
  - `ansi_green` (function, line 85) `case USER_SYSTEM: case USER_DYNAMIC: return ansi_green();`
  - `ansi_cyan` (function, line 89) `case USER_CONTAINER: case USER_FOREIGN: return ansi_cyan();`
  - `printf` (function, line 116) `printf("%s:x:" UID_FMT ":" GID_FMT ":%s:%s:%s\n", ur->user_name, ur->uid, user_record_gid(ur), strempty(user_record_real_name(ur)), user_record_home_directory(ur), user_record_shell(ur));`
  - `sd_json_variant_dump` (function, line 126) `case OUTPUT_JSON: sd_json_variant_dump(ur->json, arg_json_format_flags, NULL, NULL);`
  - `user_record_show` (function, line 130) `case OUTPUT_FRIENDLY: user_record_show(ur, true);`
  - `fflush` (function, line 135) `fflush(stdout);`
  - `log_warning` (function, line 136) `log_warning("Warning: lacking rights to acquire privileged fields of user record of '%s', output incomplete.", ur->user_name);`
  - `assert_not_reached` (function, line 164) `default: assert_not_reached();`
  - `bool` (function, line 181) `bool (*test)(void);`
  - `glyph` (function, line 249) `glyph(GLYPH_ARROW_DOWN));`
  - `free` (function, line 274) `free(name);`
  - `table_set_ersatz_string` (function, line 425) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `_cleanup_` (function, line 442) `_cleanup_(user_record_unrefp) UserRecord *ur = user_record_new();`
  - `log_error_errno` (function, line 467) `else log_error_errno(r, "Failed to find user %s: %m", *i);`
  - `RET_GATHER` (function, line 469) `RET_GATHER(ret, r);`
  - `group_record_show` (function, line 588) `case OUTPUT_FRIENDLY: group_record_show(gr, true);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 921) `SD_JSON_BUILD_PAIR_STRING("user", user), SD_JSON_BUILD_PAIR_STRING("group", group));`
  - `log_info` (function, line 1061) `log_info("No services.");`
  - `log_debug` (function, line 1182) `log_debug("Chain invoking: %s", s);`
  - `execv` (function, line 1187) `execv(chain_invocation[0], chain_invocation);`
  - `log_debug_errno` (function, line 1259) `return log_debug_errno(*userdb_dir_fd, "Previous attempt to open '%s/' failed, skipping.", userdb_dir);`
  - `pager_open` (function, line 1538) `pager_open(arg_pager_flags);`
  - `strv_free` (function, line 1656) `strv_free(arg_services);`
  - `version` (function, line 1678) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 1733) `SET_FLAG(arg_userdb_flags, USERDB_EXCLUDE_NSS, !r);`
  - `sd_json_variant_unref` (function, line 1850) `sd_json_variant_unref(arg_from_file);`
  - `log_setup` (function, line 1891) `log_setup();`
  - `assert_se` (function, line 1910) `assert_se(unsetenv("SYSTEMD_ONLY_USERDB") == 0);`
  - `dispatch_verb` (function, line 1911) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1914) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/dirent-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/recurse-dir.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/user-record-show.h`, `src/shared/userdb.h`, `src/shared/verbs.h`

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
  - `assert` (function, line 36) `assert(s);`
  - `assert_se` (function, line 38) `assert_se(!set_remove(m->workers_dynamic, s) != !set_remove(m->workers_fixed, s));`
  - `sd_event_source_disable_unref` (function, line 40) `sd_event_source_disable_unref(s);`
  - `log_warning` (function, line 45) `else log_warning("Worker " PID_FMT " died with a failure exit status %i, ignoring.", si->si_pid, si->si_status);`
  - `set_free` (function, line 125) `set_free(m->workers_fixed);`
  - `safe_close` (function, line 130) `safe_close(m->listen_fd);`
  - `sd_event_unref` (function, line 132) `sd_event_unref(m->event);`
  - `mfree` (function, line 134) `return mfree(m);`
  - `set_size` (function, line 140) `return set_size(m->workers_fixed) + set_size(m->workers_dynamic);`
  - `log_error_errno` (function, line 168) `log_error_errno(r, "Failed to turn off O_CLOEXEC for fd 3: %m");`
  - `_exit` (function, line 169) `_exit(EXIT_FAILURE);`
  - `TAKE_PTR` (function, line 226) `TAKE_PTR(source);`
  - `sd_event_exit` (function, line 249) `sd_event_exit(m->event, EXIT_FAILURE);`
  - `ratelimit_end` (function, line 261) `ratelimit_end(&m->worker_ratelimit), /* accuracy= */ 0, on_deferred_start_worker, m);`
  - `WITH_UMASK` (function, line 303) `WITH_UMASK(0000) if (bind(m->listen_fd, &sockaddr.sa, sockaddr_un_len(&sockaddr.un)) < 0) return log_error_errno(errno, "Failed to bind socket: %m");`
  - `LISTEN_TIMEOUT_USEC` (macro, line 29) `#define LISTEN_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/common-signal.h`, `src/systemd/sd-daemon.h`, `src/userdb/userdbd-manager.h`

## src/userdb/userdbd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 10)
  - `manager_new` (function, line 22) `int manager_new(Manager **ret);`
  - `manager_free` (function, line 24) `Manager* manager_free(Manager *m);`
  - `manager_startup` (function, line 26) `int manager_startup(Manager *m);`
  - `USERDB_WORKERS_MIN` (macro, line 6) `#define USERDB_WORKERS_MIN`
  - `USERDB_WORKERS_MAX` (macro, line 8) `#define USERDB_WORKERS_MAX`
- Depends on: `src/basic/ratelimit.h`, `src/shared/shared-forward.h`
- Imported by: `src/userdb/userdbd-manager.c`, `src/userdb/userdbd.c`

## src/userdb/userdbd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 25) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 30) `log_setup();`
  - `umask` (function, line 32) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 57) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/include/musl/stdlib.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`, `src/userdb/userdbd-manager.h`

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
  - `assert` (function, line 43) `assert(p);`
  - `userdb_match_done` (function, line 44) `userdb_match_done(&p->match);`
  - `sd_json_variant_set_field` (function, line 78) `return sd_json_variant_set_field(v, "status", status);`
  - `log_debug_errno` (function, line 95) `log_debug_errno(r, "Unable to query peer UID, ignoring: %m");`
  - `sd_json_buildo` (function, line 119) `return sd_json_buildo( ret, SD_JSON_BUILD_PAIR_VARIANT("record", v), SD_JSON_BUILD_PAIR_BOOLEAN("incomplete", stripped->incomplete));`
  - `sd_varlink_error` (function, line 136) `else return sd_varlink_error(link, "io.systemd.UserDatabase.BadService", NULL);`
  - `sd_varlink_reply` (function, line 236) `return sd_varlink_reply(link, v);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 434) `SD_JSON_BUILD_PAIR_STRING("userName", user_name), SD_JSON_BUILD_PAIR_STRING("groupName", group_name));`
  - `TAKE_FD` (function, line 454) `TAKE_FD(fd);`
  - `log_debug` (function, line 461) `log_debug("Connection terminated.");`
  - `log_setup` (function, line 485) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 596) `DEFINE_MAIN_FUNCTION(run);`
  - `ITERATIONS_MAX` (macro, line 25) `#define ITERATIONS_MAX`
  - `RUNTIME_MAX_USEC` (macro, line 27) `#define RUNTIME_MAX_USEC`
  - `PRESSURE_SLEEP_TIME_USEC` (macro, line 28) `#define PRESSURE_SLEEP_TIME_USEC`
  - `CONNECTION_IDLE_USEC` (macro, line 29) `#define CONNECTION_IDLE_USEC`
  - `LISTEN_IDLE_USEC` (macro, line 30) `#define LISTEN_IDLE_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/group-record.h`, `src/shared/main-func.h`, `src/shared/user-record.h`, `src/shared/userdb.h`, `src/shared/varlink-io.systemd.UserDatabase.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`
