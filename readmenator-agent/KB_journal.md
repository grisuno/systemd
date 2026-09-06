# Subsystem: journal

## src/journal/bsod.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 29) `static int help(void)`
  - `acquire_first_emergency_log_message` (function, line 57) `static int acquire_first_emergency_log_message(char **ret)`
  - `find_next_free_vt` (function, line 118) `static int find_next_free_vt(int fd, int *ret_free_vt, int *ret_original_vt)`
  - `display_emergency_message_fullscreen` (function, line 138) `static int display_emergency_message_fullscreen(const char *message)`
  - `parse_argv` (function, line 241) `static int parse_argv(int argc, char * argv[])`
  - `run` (function, line 296) `static int run(int argc, char *argv[])`

## src/journal/cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 54) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 131) `static int run(int argc, char *argv[])`

## src/journal/fuzz-journald-audit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-kmsg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-native-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 12) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-native.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-syslog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/journal/fuzz-journald-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_manager_new` (function, line 9) `void dummy_manager_new(Manager **ret, const uint8_t *buffer, size_t size)`
  - `fuzz_journald_processing_function` (function, line 25) `void fuzz_journald_processing_function(
                const uint8_t *data,
                size...`

## src/journal/fuzz-journald-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-authenticate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_key` (function, line 32) `static int format_key(
                const void *seed,
                size_t seed_size,
      ...`
  - `action_setup_keys` (function, line 61) `int action_setup_keys(void)`

## src/journal/journalctl-authenticate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `action_update_catalog` (function, line 12) `int action_update_catalog(void)`
  - `action_list_catalog` (function, line 33) `int action_list_catalog(char **items)`

## src/journal/journalctl-catalog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-filter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_invocation` (function, line 25) `static int add_invocation(sd_journal *j)`
  - `add_boot` (function, line 42) `static int add_boot(sd_journal *j)`
  - `add_dmesg` (function, line 59) `static int add_dmesg(sd_journal *j)`
  - `journal_add_unit_matches` (function, line 74) `int journal_add_unit_matches(
                sd_journal *j,
                MatchUnitFlag flags,...`
  - `STRV_FOREACH` (function, line 91) `STRV_FOREACH(i, system_units)`
  - `SET_FOREACH` (function, line 122) `SET_FOREACH(u, units)`
  - `STRV_FOREACH` (function, line 134) `STRV_FOREACH(i, user_units)`
  - `SET_FOREACH` (function, line 165) `SET_FOREACH(u, units)`
  - `add_units` (function, line 183) `static int add_units(sd_journal *j)`
  - `add_syslog_identifier` (function, line 199) `static int add_syslog_identifier(sd_journal *j)`
  - `STRV_FOREACH` (function, line 207) `STRV_FOREACH(i, arg_syslog_identifier)`
  - `add_exclude_identifier` (function, line 219) `static int add_exclude_identifier(sd_journal *j)`
  - `add_priorities` (function, line 232) `static int add_priorities(sd_journal *j)`
  - `add_facilities` (function, line 250) `static int add_facilities(sd_journal *j)`
  - `SET_FOREACH` (function, line 260) `SET_FOREACH(p, arg_facilities)`
  - `add_matches_for_executable` (function, line 268) `static int add_matches_for_executable(sd_journal *j, const char *path)`
  - `add_matches_for_device` (function, line 300) `static int add_matches_for_device(sd_journal *j, const char *devpath)`
  - `add_matches_for_path` (function, line 343) `static int add_matches_for_path(sd_journal *j, const char *path)`
  - `add_matches` (function, line 368) `static int add_matches(sd_journal *j, char **args)`
  - `STRV_FOREACH` (function, line 377) `STRV_FOREACH(i, args)
                if (streq(*i, "+"))`
  - `add_filters` (function, line 407) `int add_filters(sd_journal *j, char **matches)`

## src/journal/journalctl-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-misc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `action_print_header` (function, line 21) `int action_print_header(void)`
  - `action_verify` (function, line 35) `int action_verify(void)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 49) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `action_disk_usage` (function, line 88) `int action_disk_usage(void)`
  - `show_log_ids` (function, line 107) `static int show_log_ids(const LogId *ids, size_t n_ids, const char *name)`
  - `action_list_boots` (function, line 160) `int action_list_boots(void)`
  - `action_list_fields` (function, line 186) `int action_list_fields(void)`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 211) `SD_JOURNAL_FOREACH_UNIQUE(j, data, size)`
  - `action_list_field_names` (function, line 228) `int action_list_field_names(void)`
  - `action_list_invocations` (function, line 245) `int action_list_invocations(void)`
  - `action_list_namespaces` (function, line 282) `int action_list_namespaces(void)`
  - `FOREACH_STRING` (function, line 299) `FOREACH_STRING(dir, "/var/log/journal", "/run/log/journal")`
  - `FOREACH_DIRENT` (function, line 313) `FOREACH_DIRENT(de, dirp, return log_error_errno(errno, "Failed to iterate through %s: %m", path))`

## src/journal/journalctl-misc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 27)
  - `context_done` (function, line 41) `static void context_done(Context *c)`
  - `seek_journal` (function, line 49) `static int seek_journal(Context *c)`
  - `show` (function, line 158) `static int show(Context *c)`
  - `show_and_fflush` (function, line 305) `static int show_and_fflush(Context *c)`
  - `on_journal_event` (function, line 318) `static int on_journal_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_first_event` (function, line 333) `static int on_first_event(sd_event_source *s, void *userdata)`
  - `on_synchronize_reply` (function, line 370) `static int on_synchronize_reply(
                sd_varlink *vl,
                sd_json_variant ...`
  - `on_signal` (function, line 394) `static int on_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `setup_event` (function, line 446) `static int setup_event(Context *c, int fd)`
  - `update_cursor` (function, line 484) `static int update_cursor(sd_journal *j)`
  - `action_show` (function, line 511) `int action_show(char **matches)`
  - `PROCESS_INOTIFY_INTERVAL` (macro, line 24)

## src/journal/journalctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_timestamp_maybe_utc` (function, line 21) `char* format_timestamp_maybe_utc(char *buf, size_t l, usec_t t)`
  - `acquire_journal` (function, line 30) `int acquire_journal(sd_journal **ret)`
  - `journal_boot_has_effect` (function, line 75) `bool journal_boot_has_effect(sd_journal *j)`
  - `journal_acquire_boot` (function, line 88) `int journal_acquire_boot(sd_journal *j)`
  - `get_possible_units` (function, line 130) `int get_possible_units(
                sd_journal *j,
                const char *fields,
      ...`
  - `NULSTR_FOREACH` (function, line 143) `NULSTR_FOREACH(field, fields)`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 151) `SD_JOURNAL_FOREACH_UNIQUE(j, data, size)`
  - `acquire_unit` (function, line 179) `int acquire_unit(sd_journal *j, const char *option_name, const char **ret_unit, LogIdType *ret_type)`
  - `journal_acquire_invocation` (function, line 239) `int journal_acquire_invocation(sd_journal *j)`

## src/journal/journalctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SYSTEM_UNITS` (macro, line 9)
  - `SYSTEM_UNITS_FULL` (macro, line 13)
  - `USER_UNITS` (macro, line 18)
  - `USER_UNITS_FULL` (macro, line 23)

## src/journal/journalctl-varlink-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GetEntriesParameters` (struct, line 19)
  - `get_entries_parameters_done` (function, line 27) `static void get_entries_parameters_done(GetEntriesParameters *p)`
  - `vl_method_get_entries` (function, line 34) `int vl_method_get_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`

## src/journal/journalctl-varlink-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_connect_journal` (function, line 18) `int varlink_connect_journal(sd_varlink **ret)`
  - `action_flush_to_var` (function, line 40) `int action_flush_to_var(void)`
  - `action_relinquish_var` (function, line 63) `int action_relinquish_var(void)`
  - `action_rotate` (function, line 81) `int action_rotate(void)`
  - `action_vacuum` (function, line 98) `int action_vacuum(void)`
  - `HASHMAP_FOREACH` (function, line 109) `HASHMAP_FOREACH(d, j->directories_by_path)`
  - `action_rotate_and_vacuum` (function, line 118) `int action_rotate_and_vacuum(void)`
  - `action_sync` (function, line 130) `int action_sync(void)`

## src/journal/journalctl-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journalctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_id_descriptor` (function, line 139) `static int parse_id_descriptor(const char *x, sd_id128_t *ret_id, int *ret_offset)`
  - `parse_lines` (function, line 180) `static int parse_lines(const char *arg, bool graceful)`
  - `help_facilities` (function, line 215) `static int help_facilities(void)`
  - `help` (function, line 230) `static int help(void)`
  - `vl_server` (function, line 334) `static int vl_server(void)`
  - `parse_argv` (function, line 357) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1151) `static int run(int argc, char *argv[])`
  - `DEFAULT_FSS_INTERVAL_USEC` (macro, line 43)

## src/journal/journalctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_lines_needs_seek_end` (function, line 93) `static inline bool arg_lines_needs_seek_end(void)`

## src/journal/journald-audit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MapField` (struct, line 22)
  - `map_simple_field` (function, line 27) `static int map_simple_field(
                const char *field,
                const char **p,
 ...`
  - `map_string_field_internal` (function, line 65) `static int map_string_field_internal(
                const char *field,
                const ch...`
  - `map_string_field` (function, line 142) `static int map_string_field(const char *field, const char **p, struct iovec *iovec, size_t *n)`
  - `map_string_field_printable` (function, line 146) `static int map_string_field_printable(const char *field, const char **p, struct iovec *iovec, siz...`
  - `map_generic_field` (function, line 150) `static int map_generic_field(
                const char *prefix,
                const char **p,...`
  - `map_all_fields` (function, line 252) `static int map_all_fields(
                const char *p,
                const MapField map_fiel...`
  - `process_audit_string` (function, line 339) `void process_audit_string(Manager *m, int type, const char *data, size_t size)`
  - `manager_process_audit_message` (function, line 417) `void manager_process_audit_message(
                Manager *m,
                const void *buffe...`
  - `manager_set_kernel_audit` (function, line 464) `static int manager_set_kernel_audit(Manager *m)`
  - `manager_open_audit` (function, line 522) `int manager_open_audit(Manager *m)`
  - `manager_reset_kernel_audit` (function, line 565) `void manager_reset_kernel_audit(Manager *m, AuditSetMode old_set_audit)`

## src/journal/journald-audit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `client_set_filtering_patterns` (function, line 16) `static void client_set_filtering_patterns(ClientContext *c, Set *allow_list, Set *deny_list)`
  - `client_parse_log_filter_nulstr` (function, line 22) `static int client_parse_log_filter_nulstr(const char *nulstr, size_t len, Set **ret)`
  - `STRV_FOREACH` (function, line 34) `STRV_FOREACH(pattern, patterns_strv)`
  - `client_context_read_log_filter_patterns` (function, line 51) `int client_context_read_log_filter_patterns(ClientContext *c, const char *cgroup)`
  - `client_context_check_keep_log` (function, line 105) `int client_context_check_keep_log(ClientContext *c, const char *message, size_t len)`

## src/journal/journald-client.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_config_done` (function, line 32) `void journal_config_done(JournalConfig *c)`
  - `journal_config_set_defaults` (function, line 38) `void journal_config_set_defaults(JournalConfig *c)`
  - `manager_merge_journal_compress_options` (function, line 69) `static void manager_merge_journal_compress_options(Manager *m)`
  - `manager_merge_forward_to_socket` (function, line 85) `static void manager_merge_forward_to_socket(Manager *m)`
  - `manager_merge_configs` (function, line 111) `default_value

void manager_merge_configs(Manager *m)`
  - `manager_adjust_configs` (function, line 164) `static void manager_adjust_configs(Manager *m)`
  - `parse_proc_cmdline_item` (function, line 185) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `manager_parse_config_file` (function, line 294) `static void manager_parse_config_file(Manager *m)`
  - `manager_load_credentials` (function, line 313) `static void manager_load_credentials(JournalConfig *c)`
  - `manager_load_config` (function, line 342) `void manager_load_config(Manager *m)`
  - `manager_reload_config` (function, line 361) `static void manager_reload_config(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 370) `int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `config_parse_line_max` (function, line 420) `int config_parse_line_max(
                const char *unit,
                const char *filename...`
  - `config_parse_compress` (function, line 465) `int config_parse_compress(
                const char *unit,
                const char *filename...`
  - `config_parse_forward_to_socket` (function, line 517) `int config_parse_forward_to_socket(
                const char *unit,
                const char ...`
  - `DEFAULT_SYNC_INTERVAL_USEC` (macro, line 23)
  - `DEFAULT_RATE_LIMIT_INTERVAL` (macro, line 25)
  - `DEFAULT_RATE_LIMIT_BURST` (macro, line 26)
  - `DEFAULT_MAX_FILE_USEC` (macro, line 27)
  - `DEFAULT_LINE_MAX` (macro, line 31)
  - `MERGE_NON_NEGATIVE` (macro, line 98)
  - `MERGE_NON_ZERO` (macro, line 105)

## src/journal/journald-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalCompressOptions` (struct, line 25)
  - `JournalConfig` (struct, line 38)

## src/journal/journald-console.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_timestamp` (function, line 20) `static bool prefix_timestamp(void)`
  - `manager_forward_console` (function, line 35) `void manager_forward_console(
                Manager *m,
                int priority,
         ...`

## src/journal/journald-console.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `used` (function, line 41) `* are never used (a sad attempt to deal with the UNIX weakness of PIDs reuse), cache entries olde...`
  - `client_context_compare` (function, line 100) `static int client_context_compare(const void *a, const void *b)`
  - `client_context_new` (function, line 111) `static int client_context_new(Manager *m, pid_t pid, ClientContext **ret)`
  - `client_context_reset` (function, line 151) `static void client_context_reset(Manager *m, ClientContext *c)`
  - `client_context_free` (function, line 197) `static ClientContext* client_context_free(Manager *m, ClientContext *c)`
  - `client_context_read_uid_gid` (function, line 213) `static void client_context_read_uid_gid(ClientContext *c, const struct ucred *ucred)`
  - `client_context_read_basic` (function, line 229) `static void client_context_read_basic(ClientContext *c)`
  - `client_context_read_label` (function, line 247) `static int client_context_read_label(
                ClientContext *c,
                const cha...`
  - `client_context_read_cgroup` (function, line 279) `static int client_context_read_cgroup(Manager *m, ClientContext *c, const char *unit_id)`
  - `client_context_read_invocation_id` (function, line 329) `static int client_context_read_invocation_id(
                Manager *m,
                ClientC...`
  - `client_context_read_log_level_max` (function, line 363) `static int client_context_read_log_level_max(
                Manager *m,
                ClientC...`
  - `client_context_read_extra_fields` (function, line 387) `static int client_context_read_extra_fields(
                Manager *m,
                ClientCo...`
  - `client_context_read_log_ratelimit_interval` (function, line 477) `static int client_context_read_log_ratelimit_interval(ClientContext *c)`
  - `client_context_read_log_ratelimit_burst` (function, line 500) `static int client_context_read_log_ratelimit_burst(ClientContext *c)`
  - `client_context_really_refresh` (function, line 523) `static void client_context_really_refresh(
                Manager *m,
                ClientCont...`
  - `client_context_maybe_refresh` (function, line 560) `void client_context_maybe_refresh(
                Manager *m,
                ClientContext *c,
...`
  - `client_context_refresh_on_reload` (function, line 605) `static void client_context_refresh_on_reload(Manager *m, ClientContext *c)`
  - `manager_refresh_client_contexts_on_reload` (function, line 618) `void manager_refresh_client_contexts_on_reload(Manager *m, usec_t old_interval, unsigned old_burst)`
  - `client_context_try_shrink_to` (function, line 632) `static void client_context_try_shrink_to(Manager *m, size_t limit)`
  - `client_context_flush_regular` (function, line 679) `void client_context_flush_regular(Manager *m)`
  - `client_context_flush_all` (function, line 683) `void client_context_flush_all(Manager *m)`
  - `client_context_get_internal` (function, line 700) `static int client_context_get_internal(
                Manager *m,
                pid_t pid,
  ...`
  - `client_context_get` (function, line 762) `int client_context_get(
                Manager *m,
                pid_t pid,
                co...`
  - `client_context_acquire` (function, line 773) `int client_context_acquire(
                Manager *m,
                pid_t pid,
              ...`
  - `client_context_release` (function, line 784) `ClientContext *client_context_release(Manager *m, ClientContext *c)`
  - `client_context_acquire_default` (function, line 808) `void client_context_acquire_default(Manager *m)`
  - `REFRESH_USEC` (macro, line 65)
  - `MAX_USEC` (macro, line 68)
  - `CACHE_MAX_FALLBACK` (macro, line 73)
  - `CACHE_MAX_MAX` (macro, line 74)
  - `CACHE_MAX_MIN` (macro, line 75)

## src/journal/journald-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ClientContext` (struct, line 11)
  - `client_context_extra_fields_n_iovec` (function, line 89) `static inline size_t client_context_extra_fields_n_iovec(const ClientContext *c)`
  - `client_context_test_priority` (function, line 93) `static inline bool client_context_test_priority(const ClientContext *c, int priority)`

## src/journal/journald-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-kmsg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_forward_kmsg` (function, line 30) `void manager_forward_kmsg(
                Manager *m,
                int priority,
            ...`
  - `is_us` (function, line 87) `static bool is_us(const char *identifier, pid_t pid)`
  - `dev_kmsg_record` (function, line 95) `void dev_kmsg_record(Manager *m, char *p, size_t l)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 243) `FOREACH_DEVICE_DEVLINK(d, link)`
  - `manager_read_dev_kmsg` (function, line 325) `static int manager_read_dev_kmsg(Manager *m)`
  - `manager_flush_dev_kmsg` (function, line 347) `int manager_flush_dev_kmsg(Manager *m)`
  - `dispatch_dev_kmsg` (function, line 369) `static int dispatch_dev_kmsg(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_open_dev_kmsg` (function, line 385) `int manager_open_dev_kmsg(Manager *m)`
  - `manager_open_kernel_seqnum` (function, line 420) `int manager_open_kernel_seqnum(Manager *m)`
  - `manager_close_kernel_seqnum` (function, line 439) `void manager_close_kernel_seqnum(Manager *m)`
  - `manager_unlink_kernel_seqnum` (function, line 446) `static int manager_unlink_kernel_seqnum(Manager *m)`
  - `manager_reopen_dev_kmsg` (function, line 453) `int manager_reopen_dev_kmsg(Manager *m, bool old_read_kmsg)`

## src/journal/journald-kmsg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_determine_path_usage` (function, line 90) `static int manager_determine_path_usage(
                Manager *m,
                const char *...`
  - `FOREACH_DIRENT_ALL` (function, line 116) `FOREACH_DIRENT_ALL(de, d, break)`
  - `cache_space_invalidate` (function, line 136) `static void cache_space_invalidate(JournalStorageSpace *space)`
  - `cache_space_refresh` (function, line 140) `static int cache_space_refresh(Manager *m, JournalStorage *storage)`
  - `patch_min_use` (function, line 173) `static void patch_min_use(JournalStorage *storage)`
  - `manager_current_storage` (function, line 185) `static JournalStorage* manager_current_storage(Manager *m)`
  - `manager_determine_space` (function, line 191) `static int manager_determine_space(Manager *m, uint64_t *available, uint64_t *limit)`
  - `manager_space_usage_message` (function, line 209) `void manager_space_usage_message(Manager *m, JournalStorage *storage)`
  - `manager_add_acls` (function, line 243) `static void manager_add_acls(JournalFile *f, uid_t uid)`
  - `manager_get_file_flags` (function, line 259) `static JournalFileFlags manager_get_file_flags(Manager *m, bool seal)`
  - `manager_open_journal` (function, line 267) `static int manager_open_journal(
                Manager *m,
                bool reliably,
     ...`
  - `manager_flushed_flag_is_set` (function, line 321) `static bool manager_flushed_flag_is_set(Manager *m)`
  - `manager_drop_flushed_flag` (function, line 335) `static void manager_drop_flushed_flag(Manager *m)`
  - `manager_system_journal_open` (function, line 349) `static int manager_system_journal_open(
                Manager *m,
                bool flush_re...`
  - `manager_find_user_journal` (function, line 458) `static int manager_find_user_journal(Manager *m, uid_t uid, JournalFile **ret)`
  - `manager_find_journal` (function, line 502) `static JournalFile* manager_find_journal(Manager *m, uid_t uid)`
  - `manager_do_rotate` (function, line 543) `static int manager_do_rotate(
                Manager *m,
                JournalFile **f,
      ...`
  - `manager_process_deferred_closes` (function, line 574) `static void manager_process_deferred_closes(Manager *m)`
  - `SET_FOREACH` (function, line 579) `SET_FOREACH(f, m->deferred_closes)`
  - `manager_vacuum_deferred_closes` (function, line 587) `static void manager_vacuum_deferred_closes(Manager *m)`
  - `manager_archive_offline_user_journals` (function, line 606) `static int manager_archive_offline_user_journals(Manager *m)`
  - `manager_rotate` (function, line 706) `void manager_rotate(Manager *m)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 719) `ORDERED_HASHMAP_FOREACH_KEY(f, k, m->user_journals)`
  - `manager_rotate_journal` (function, line 735) `static void manager_rotate_journal(Manager *m, JournalFile *f, uid_t uid)`
  - `manager_sync` (function, line 762) `static void manager_sync(Manager *m, bool wait)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 773) `ORDERED_HASHMAP_FOREACH(f, m->user_journals)`
  - `manager_do_vacuum` (function, line 788) `static void manager_do_vacuum(Manager *m, JournalStorage *storage, bool verbose)`
  - `manager_vacuum` (function, line 809) `void manager_vacuum(Manager *m, bool verbose)`
  - `manager_cache_machine_id` (function, line 822) `static void manager_cache_machine_id(Manager *m)`
  - `manager_cache_boot_id` (function, line 835) `static void manager_cache_boot_id(Manager *m)`
  - `manager_cache_hostname` (function, line 848) `static void manager_cache_hostname(Manager *m)`
  - `shall_try_append_again` (function, line 865) `static bool shall_try_append_again(JournalFile *f, int r)`
  - `manager_write_to_journal` (function, line 936) `static void manager_write_to_journal(
                Manager *m,
                uid_t uid,
    ...`
  - `manager_dispatch_message_real` (function, line 1061) `static void manager_dispatch_message_real(
                Manager *m,
                struct iov...`
  - `manager_driver_message_internal` (function, line 1195) `void manager_driver_message_internal(Manager *m, pid_t object_pid, const char *format, ...)`
  - `manager_dispatch_message` (function, line 1244) `void manager_dispatch_message(
                Manager *m,
                struct iovec *iovec, s...`
  - `manager_flush_to_var` (function, line 1293) `int manager_flush_to_var(Manager *m, bool require_flag_file)`
  - `SD_JOURNAL_FOREACH` (function, line 1339) `SD_JOURNAL_FOREACH(j)`
  - `STRV_FOREACH` (function, line 1423) `STRV_FOREACH(p, dirs)`
  - `manager_relinquish_var` (function, line 1447) `int manager_relinquish_var(Manager *m)`
  - `manager_process_datagram` (function, line 1471) `int manager_process_datagram(
                sd_event_source *es,
                int fd,
      ...`
  - `CMSG_FOREACH` (function, line 1548) `CMSG_FOREACH(cmsg, &msghdr)`
  - `manager_full_flush` (function, line 1616) `void manager_full_flush(Manager *m)`
  - `dispatch_sigusr1` (function, line 1628) `static int dispatch_sigusr1(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_full_rotate` (function, line 1648) `void manager_full_rotate(Manager *m)`
  - `dispatch_sigusr2` (function, line 1670) `static int dispatch_sigusr2(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `dispatch_sigterm` (function, line 1685) `static int dispatch_sigterm(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_full_sync` (function, line 1764) `void manager_full_sync(Manager *m, bool wait)`
  - `dispatch_sigrtmin1` (function, line 1780) `static int dispatch_sigrtmin1(sd_event_source *es, const struct signalfd_siginfo *si, void *userd...`
  - `manager_setup_signals` (function, line 1795) `static int manager_setup_signals(Manager *m)`
  - `manager_dispatch_sync` (function, line 1849) `static int manager_dispatch_sync(sd_event_source *es, usec_t t, void *userdata)`
  - `manager_schedule_sync` (function, line 1856) `static int manager_schedule_sync(Manager *m, int priority)`
  - `dispatch_hostname_change` (function, line 1905) `static int dispatch_hostname_change(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_open_hostname` (function, line 1912) `static int manager_open_hostname(Manager *m)`
  - `dispatch_notify_event` (function, line 1933) `static int dispatch_notify_event(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `dispatch_watchdog` (function, line 1986) `static int dispatch_watchdog(sd_event_source *es, uint64_t usec, void *userdata)`
  - `manager_connect_notify` (function, line 2007) `static int manager_connect_notify(Manager *m)`
  - `manager_map_seqnum_file` (function, line 2066) `int manager_map_seqnum_file(
                Manager *m,
                const char *fname,
     ...`
  - `manager_unmap_seqnum_file` (function, line 2102) `void manager_unmap_seqnum_file(void *p, size_t size)`
  - `manager_unlink_seqnum_file` (function, line 2111) `int manager_unlink_seqnum_file(Manager *m, const char *fname)`
  - `manager_is_idle` (function, line 2125) `static bool manager_is_idle(Manager *m)`
  - `manager_idle_handler` (function, line 2148) `static int manager_idle_handler(sd_event_source *source, uint64_t usec, void *userdata)`
  - `manager_start_or_stop_idle_timer` (function, line 2158) `int manager_start_or_stop_idle_timer(Manager *m)`
  - `manager_refresh_idle_timer` (function, line 2187) `static int manager_refresh_idle_timer(Manager *m)`
  - `manager_set_namespace` (function, line 2202) `int manager_set_namespace(Manager *m, const char *namespace)`
  - `manager_memory_pressure` (function, line 2222) `static int manager_memory_pressure(sd_event_source *es, void *userdata)`
  - `manager_setup_memory_pressure` (function, line 2245) `static int manager_setup_memory_pressure(Manager *m)`
  - `manager_reopen_journals` (function, line 2258) `void manager_reopen_journals(Manager *m, const JournalConfig *old)`
  - `manager_new` (function, line 2290) `int manager_new(Manager **ret)`
  - `manager_init` (function, line 2333) `int manager_init(Manager *m)`
  - `manager_maybe_append_tags` (function, line 2536) `void manager_maybe_append_tags(Manager *m)`
  - `manager_free` (function, line 2551) `Manager* manager_free(Manager *m)`
  - `USER_JOURNALS_MAX` (macro, line 69)
  - `DEFAULT_KMSG_OWN_INTERVAL` (macro, line 71)
  - `DEFAULT_KMSG_OWN_BURST` (macro, line 73)
  - `RECHECK_SPACE_USEC` (macro, line 74)
  - `NOTIFY_SNDBUF_SIZE` (macro, line 76)
  - `POST_CHANGE_TIMER_INTERVAL_USEC` (macro, line 80)
  - `DEFERRED_CLOSES_MAX` (macro, line 81)
  - `IDLE_TIMEOUT_USEC` (macro, line 83)
  - `FAILED_TO_WRITE_ENTRY_RATELIMIT` (macro, line 85)
  - `IOVEC_ADD_NUMERIC_FIELD` (macro, line 1038)
  - `IOVEC_ADD_STRING_FIELD` (macro, line 1046)
  - `IOVEC_ADD_ID128_FIELD` (macro, line 1053)

## src/journal/journald-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalStorageSpace` (struct, line 11)
  - `JournalStorage` (struct, line 21)
  - `SeqnumData` (struct, line 31)
  - `Manager` (struct, line 36)
  - `MANAGER_MACHINE_ID` (macro, line 149)
  - `N_IOVEC_META_FIELDS` (macro, line 153)
  - `N_IOVEC_OBJECT_FIELDS` (macro, line 156)
  - `N_IOVEC_PAYLOAD_FIELDS` (macro, line 159)
  - `N_IOVEC_KERNEL_FIELDS` (macro, line 162)
  - `N_IOVEC_UDEV_FIELDS` (macro, line 165)
  - `N_IOVEC_AUDIT_FIELDS` (macro, line 168)
  - `manager_driver_message` (macro, line 172)

## src/journal/journald-native.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `allow_object_pid` (function, line 35) `static bool allow_object_pid(const struct ucred *ucred)`
  - `manager_process_entry_meta` (function, line 39) `static void manager_process_entry_meta(
                const char *p, size_t l,
                ...`
  - `startswith` (function, line 75) `startswith(p, "MESSAGE="))`
  - `STRLEN` (function, line 83) `l < STRLEN("OBJECT_PID=")  + DECIMAL_STR_MAX(pid_t) &&
                   startswith(p, "OBJECT_P...`
  - `manager_process_entry` (function, line 94) `static int manager_process_entry(
                Manager *m,
                const void *buffer,...`
  - `manager_process_native_message` (function, line 301) `void manager_process_native_message(
                Manager *m,
                const char *buff...`
  - `entry_size_max_by_ucred` (function, line 330) `static size_t entry_size_max_by_ucred(Manager *m, const struct ucred *ucred, const char *label)`
  - `manager_process_native_file` (function, line 376) `int manager_process_native_file(
                Manager *m,
                int fd,
            ...`
  - `manager_open_native_socket` (function, line 504) `int manager_open_native_socket(Manager *m, const char *native_socket)`

## src/journal/journald-native.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-rate-limit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `JournalRateLimitPool` (struct, line 25)
  - `JournalRateLimitGroup` (struct, line 31)
  - `journal_ratelimit_group_free` (function, line 41) `static JournalRateLimitGroup* journal_ratelimit_group_free(JournalRateLimitGroup *g)`
  - `journal_ratelimit_group_expired` (function, line 64) `static bool journal_ratelimit_group_expired(JournalRateLimitGroup *g, usec_t ts)`
  - `journal_ratelimit_vacuum` (function, line 74) `static void journal_ratelimit_vacuum(OrderedHashmap *groups_by_id, usec_t ts)`
  - `journal_ratelimit_group_new` (function, line 86) `static int journal_ratelimit_group_new(
                OrderedHashmap **groups_by_id,
          ...`
  - `journal_ratelimit_group_acquire` (function, line 124) `static int journal_ratelimit_group_acquire(
                OrderedHashmap **groups_by_id,
      ...`
  - `burst_modulate` (function, line 147) `static unsigned burst_modulate(unsigned burst, uint64_t available)`
  - `journal_ratelimit_test` (function, line 175) `int journal_ratelimit_test(
                OrderedHashmap **groups_by_id,
                const ...`
  - `POOLS_MAX` (macro, line 10)
  - `GROUPS_MAX` (macro, line 12)

## src/journal/journald-rate-limit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_open_forward_socket` (function, line 17) `static int manager_open_forward_socket(Manager *m)`
  - `must_serialize` (function, line 51) `static inline bool must_serialize(struct iovec iov)`
  - `manager_forward_socket` (function, line 70) `int manager_forward_socket(
                Manager *m,
                const struct iovec *iovec...`
  - `FOREACH_ARRAY` (function, line 119) `FOREACH_ARRAY(i, iovec, n_iovec)`
  - `manager_reload_forward_socket` (function, line 166) `void manager_reload_forward_socket(Manager *m, const SocketAddress *old)`

## src/journal/journald-socket.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `stdout_stream_free` (function, line 61) `StdoutStream* stdout_stream_free(StdoutStream *s)`
  - `stdout_stream_terminate` (function, line 93) `void stdout_stream_terminate(StdoutStream *s)`
  - `stdout_stream_save` (function, line 112) `static int stdout_stream_save(StdoutStream *s)`
  - `stdout_stream_log` (function, line 210) `static int stdout_stream_log(
                StdoutStream *s,
                const char *p,
   ...`
  - `syslog_parse_priority_and_facility` (function, line 308) `static int syslog_parse_priority_and_facility(const char *s)`
  - `stdout_stream_line` (function, line 324) `static int stdout_stream_line(StdoutStream *s, char *p, LineBreak line_break)`
  - `stdout_stream_found` (function, line 426) `static int stdout_stream_found(
                StdoutStream *s,
                char *p,
       ...`
  - `stdout_stream_line_max` (function, line 447) `static size_t stdout_stream_line_max(StdoutStream *s)`
  - `stdout_stream_scan` (function, line 459) `static int stdout_stream_scan(
                StdoutStream *s,
                char *p,
        ...`
  - `stdout_stream_process` (function, line 524) `static int stdout_stream_process(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `stdout_stream_install` (function, line 621) `int stdout_stream_install(Manager *m, int fd, StdoutStream **ret)`
  - `stdout_stream_new` (function, line 680) `static int stdout_stream_new(sd_event_source *es, int listen_fd, uint32_t revents, void *userdata)`
  - `stdout_stream_load` (function, line 730) `static int stdout_stream_load(StdoutStream *stream, const char *fname)`
  - `stdout_stream_restore` (function, line 804) `static int stdout_stream_restore(Manager *m, const char *fname, int fd)`
  - `manager_restore_streams` (function, line 829) `int manager_restore_streams(Manager *m, FDSet *fds)`
  - `FOREACH_DIRENT` (function, line 843) `FOREACH_DIRENT(de, d, goto fail)`
  - `FDSET_FOREACH` (function, line 851) `FDSET_FOREACH(fd, fds)`
  - `manager_open_stdout_socket` (function, line 884) `int manager_open_stdout_socket(Manager *m, const char *stdout_socket)`
  - `stdout_stream_send_notify` (function, line 935) `void stdout_stream_send_notify(StdoutStream *s)`
  - `STDOUT_STREAMS_MAX` (macro, line 40)
  - `STDOUT_STREAM_SETUP_PROTOCOL_LINE_MAX` (macro, line 47)

## src/journal/journald-stream.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StdoutStream` (struct, line 22)

## src/journal/journald-sync.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `stream_sync_req_free` (function, line 19) `StreamSyncReq *stream_sync_req_free(StreamSyncReq *ssr)`
  - `stream_sync_req_advance_revalidate` (function, line 31) `void stream_sync_req_advance_revalidate(StreamSyncReq *ssr, size_t p)`
  - `sync_req_is_complete` (function, line 51) `static bool sync_req_is_complete(SyncReq *req)`
  - `on_idle` (function, line 117) `static int on_idle(sd_event_source *s, void *userdata)`
  - `sync_req_free` (function, line 129) `SyncReq* sync_req_free(SyncReq *req)`
  - `sync_req_realtime_compare` (function, line 154) `static int sync_req_realtime_compare(const SyncReq *x, const SyncReq *y)`
  - `sync_req_boottime_compare` (function, line 158) `static int sync_req_boottime_compare(const SyncReq *x, const SyncReq *y)`
  - `sync_req_add_stream` (function, line 162) `static int sync_req_add_stream(SyncReq *req, StdoutStream *ss)`
  - `sync_req_new` (function, line 189) `int sync_req_new(Manager *m, sd_varlink *link, SyncReq **ret)`
  - `LIST_FOREACH` (function, line 270) `LIST_FOREACH(stdout_stream, ss, m->stdout_streams)`
  - `sync_req_advance_rqlen_revalidate` (function, line 287) `static void sync_req_advance_rqlen_revalidate(SyncReq *req, uint32_t current_rqlen, StdoutStream ...`
  - `manager_notify_stream` (function, line 324) `void manager_notify_stream(Manager *m, StdoutStream *stream)`
  - `sync_req_revalidate` (function, line 348) `bool sync_req_revalidate(SyncReq *req)`
  - `sync_req_revalidate_by_timestamp` (function, line 361) `void sync_req_revalidate_by_timestamp(Manager *m)`

## src/journal/journald-sync.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StreamSyncReq` (struct, line 9)
  - `SyncReq` (struct, line 20)

## src/journal/journald-syslog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `forward_syslog_iovec` (function, line 35) `static void forward_syslog_iovec(
                Manager *m,
                const struct iovec ...`
  - `forward_syslog_raw` (function, line 117) `static void forward_syslog_raw(
                Manager *m,
                int priority,
       ...`
  - `manager_forward_syslog` (function, line 137) `void manager_forward_syslog(
                Manager *m,
                int priority,
          ...`
  - `syslog_fixup_facility` (function, line 195) `int syslog_fixup_facility(int priority)`
  - `syslog_parse_identifier` (function, line 203) `size_t syslog_parse_identifier(const char **buf, char **ret_identifier, pid_t *ret_pid)`
  - `syslog_skip_timestamp` (function, line 267) `static size_t syslog_skip_timestamp(const char **buf)`
  - `manager_process_syslog_message` (function, line 336) `void manager_process_syslog_message(
                Manager *m,
                const char *buf,...`
  - `manager_open_syslog_socket` (function, line 488) `int manager_open_syslog_socket(Manager *m, const char *syslog_socket)`
  - `manager_maybe_warn_forward_syslog_missed` (function, line 547) `void manager_maybe_warn_forward_syslog_missed(Manager *m)`
  - `WARN_FORWARD_SYSLOG_MISSED_USEC` (macro, line 34)

## src/journal/journald-syslog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sync_req_varlink_reply` (function, line 10) `void sync_req_varlink_reply(SyncReq *req)`
  - `vl_method_synchronize` (function, line 34) `static int vl_method_synchronize(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `vl_method_rotate` (function, line 82) `static int vl_method_rotate(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_flush_to_var` (function, line 103) `static int vl_method_flush_to_var(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `vl_method_relinquish_var` (function, line 127) `static int vl_method_relinquish_var(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `vl_connect` (function, line 151) `static int vl_connect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `vl_disconnect` (function, line 162) `static void vl_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_open_varlink` (function, line 180) `int manager_open_varlink(Manager *m, const char *socket, int fd)`

## src/journal/journald-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald-wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_forward_wall` (function, line 11) `void manager_forward_wall(
                Manager *m,
                int priority,
            ...`

## src/journal/journald-wall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal/journald.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 21) `static int run(int argc, char *argv[])`

## src/journal/test-journald-config.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compress_parse_check` (function, line 13) `static void compress_parse_check(const char *str, int expected_enabled, uint64_t expected_threshold)`
  - `TEST` (function, line 22) `TEST(config_compress)`
  - `forward_to_socket_parse_check_fails` (function, line 51) `static void forward_to_socket_parse_check_fails(const char *str)`
  - `forward_to_socket_parse_check` (function, line 58) `static void forward_to_socket_parse_check(const char *str, const SocketAddress *expected_addr)`
  - `TEST` (function, line 75) `TEST(config_forward_to_socket)`

## src/journal/test-journald-rate-limit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 7) `TEST(journal_ratelimit_test)`

## src/journal/test-journald-syslog.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_syslog_parse_identifier_one` (function, line 7) `static void test_syslog_parse_identifier_one(
                const char *str,
                co...`
  - `test_syslog_parse_priority_one` (function, line 27) `static void test_syslog_parse_priority_one(const char *str, bool with_facility, int priority, int...`
  - `TEST` (function, line 37) `TEST(syslog_parse_identifier)`
  - `TEST` (function, line 54) `TEST(syslog_parse_priority)`

## src/journal/test-journald-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char **argv)`
