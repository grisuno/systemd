# Subsystem: journal

## src/journal/bsod.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 30) `static int help(void)`
  - `acquire_first_emergency_log_message` (function, line 58) `static int acquire_first_emergency_log_message(char **ret)`
  - `find_next_free_vt` (function, line 119) `static int find_next_free_vt(int fd, int *ret_free_vt, int *ret_original_vt)`
  - `display_emergency_message_fullscreen` (function, line 139) `static int display_emergency_message_fullscreen(const char *message)`
  - `parse_argv` (function, line 242) `static int parse_argv(int argc, char * argv[])`
  - `run` (function, line 297) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/terminal-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/qrcode-util.h`, `src/systemd/sd-journal.h`

## src/journal/cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 29) `static int help(void)`
  - `parse_argv` (function, line 55) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 132) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemd/sd-journal.h`

## src/journal/fuzz-journald-audit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-audit.h`

## src/journal/fuzz-journald-kmsg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-kmsg.h`

## src/journal/fuzz-journald-native-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/memfd-util.h`, `src/basic/process-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-native.h`

## src/journal/fuzz-journald-native.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-native.h`

## src/journal/fuzz-journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 14) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-stream.h`, `src/systemd/sd-event.h`

## src/journal/fuzz-journald-syslog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-syslog.h`

## src/journal/fuzz-journald-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_manager_new` (function, line 10) `void dummy_manager_new(Manager **ret, const uint8_t *buffer, size_t size)`
  - `fuzz_journald_processing_function` (function, line 26) `void fuzz_journald_processing_function(
                const uint8_t *data,
                size...`
- Depends on: `src/basic/alloc-util.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-manager.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`

## src/journal/fuzz-journald-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dummy_manager_new` (function, line 14) `void dummy_manager_new(Manager **ret, const uint8_t *buffer, size_t size);`
  - `fuzz_journald_processing_function` (function, line 16) `void fuzz_journald_processing_function( const uint8_t *data, size_t size, journal_process_t f);`
- Depends on: `src/journal/journald-manager.h`
- Imported by: `src/journal/fuzz-journald-audit.c`, `src/journal/fuzz-journald-kmsg.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/fuzz-journald-native.c`, `src/journal/fuzz-journald-stream.c`, `src/journal/fuzz-journald-syslog.c`, `src/journal/fuzz-journald-util.c`

## src/journal/journalctl-authenticate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_key` (function, line 32) `static int format_key(
                const void *seed,
                size_t seed_size,
      ...`
  - `action_setup_keys` (function, line 62) `int action_setup_keys(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/chattr-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/journal/journalctl-authenticate.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/fsprg.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/shared/hostname-setup.h`, `src/shared/qrcode-util.h`, `src/systemd/sd-json.h`

## src/journal/journalctl-authenticate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_setup_keys` (function, line 4) `int action_setup_keys(void);`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/journal/journalctl.c`

## src/journal/journalctl-catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `action_update_catalog` (function, line 13) `int action_update_catalog(void)`
  - `action_list_catalog` (function, line 34) `int action_list_catalog(char **items)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/musl/stdlib.h`, `src/journal/journalctl-catalog.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/catalog.h`, `src/shared/pager.h`

## src/journal/journalctl-catalog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_update_catalog` (function, line 4) `int action_update_catalog(void);`
  - `action_list_catalog` (function, line 5) `int action_list_catalog(char **items);`
- Imported by: `src/journal/journalctl-catalog.c`, `src/journal/journalctl.c`

## src/journal/journalctl-filter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_invocation` (function, line 26) `static int add_invocation(sd_journal *j)`
  - `add_boot` (function, line 43) `static int add_boot(sd_journal *j)`
  - `add_dmesg` (function, line 60) `static int add_dmesg(sd_journal *j)`
  - `journal_add_unit_matches` (function, line 75) `int journal_add_unit_matches(
                sd_journal *j,
                MatchUnitFlag flags,...`
  - `STRV_FOREACH` (function, line 92) `STRV_FOREACH(i, system_units)`
  - `SET_FOREACH` (function, line 122) `SET_FOREACH(u, units)`
  - `STRV_FOREACH` (function, line 135) `STRV_FOREACH(i, user_units)`
  - `SET_FOREACH` (function, line 165) `SET_FOREACH(u, units)`
  - `add_units` (function, line 184) `static int add_units(sd_journal *j)`
  - `add_syslog_identifier` (function, line 200) `static int add_syslog_identifier(sd_journal *j)`
  - `STRV_FOREACH` (function, line 208) `STRV_FOREACH(i, arg_syslog_identifier)`
  - `add_exclude_identifier` (function, line 220) `static int add_exclude_identifier(sd_journal *j)`
  - `add_priorities` (function, line 233) `static int add_priorities(sd_journal *j)`
  - `add_facilities` (function, line 251) `static int add_facilities(sd_journal *j)`
  - `SET_FOREACH` (function, line 260) `SET_FOREACH(p, arg_facilities)`
  - `add_matches_for_executable` (function, line 269) `static int add_matches_for_executable(sd_journal *j, const char *path)`
  - `add_matches_for_device` (function, line 301) `static int add_matches_for_device(sd_journal *j, const char *devpath)`
  - `add_matches_for_path` (function, line 344) `static int add_matches_for_path(sd_journal *j, const char *path)`
  - `add_matches` (function, line 369) `static int add_matches(sd_journal *j, char **args)`
  - `STRV_FOREACH` (function, line 378) `STRV_FOREACH(i, args)
                if (streq(*i, "+"))`
  - `add_filters` (function, line 408) `int add_filters(sd_journal *j, char **matches)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/fileio.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/include/override/sched.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/logs-show.h`, `src/systemd/sd-device.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_add_unit_matches` (function, line 6) `int journal_add_unit_matches( sd_journal *j, MatchUnitFlag flags, UnitNameMangle mangle_flags, char * const *system_units, uid_t uid, char * const *user_units);`
  - `add_filters` (function, line 14) `int add_filters(sd_journal *j, char **matches);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-filter.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-varlink-server.c`

## src/journal/journalctl-misc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `action_print_header` (function, line 22) `int action_print_header(void)`
  - `action_verify` (function, line 36) `int action_verify(void)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 49) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `action_disk_usage` (function, line 89) `int action_disk_usage(void)`
  - `show_log_ids` (function, line 108) `static int show_log_ids(const LogId *ids, size_t n_ids, const char *name)`
  - `action_list_boots` (function, line 161) `int action_list_boots(void)`
  - `action_list_fields` (function, line 187) `int action_list_fields(void)`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 211) `SD_JOURNAL_FOREACH_UNIQUE(j, data, size)`
  - `action_list_field_names` (function, line 229) `int action_list_field_names(void)`
  - `action_list_invocations` (function, line 246) `int action_list_invocations(void)`
  - `action_list_namespaces` (function, line 283) `int action_list_namespaces(void)`
  - `FOREACH_STRING` (function, line 300) `FOREACH_STRING(dir, "/var/log/journal", "/run/log/journal")`
  - `FOREACH_DIRENT` (function, line 314) `FOREACH_DIRENT(de, dirp, return log_error_errno(errno, "Failed to iterate through %s: %m", path))`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/journal/journalctl-misc.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-verify.h`, `src/shared/format-table.h`, `src/shared/logs-show.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-misc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_print_header` (function, line 6) `int action_print_header(void);`
  - `action_verify` (function, line 7) `int action_verify(void);`
  - `action_disk_usage` (function, line 8) `int action_disk_usage(void);`
  - `action_list_boots` (function, line 9) `int action_list_boots(void);`
  - `action_list_fields` (function, line 10) `int action_list_fields(void);`
  - `action_list_field_names` (function, line 11) `int action_list_field_names(void);`
  - `action_list_invocations` (function, line 12) `int action_list_invocations(void);`
  - `action_list_namespaces` (function, line 13) `int action_list_namespaces(void);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-misc.c`, `src/journal/journalctl.c`

## src/journal/journalctl-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 27)
  - `context_done` (function, line 42) `static void context_done(Context *c)`
  - `seek_journal` (function, line 50) `static int seek_journal(Context *c)`
  - `show` (function, line 159) `static int show(Context *c)`
  - `show_and_fflush` (function, line 306) `static int show_and_fflush(Context *c)`
  - `on_journal_event` (function, line 319) `static int on_journal_event(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `on_first_event` (function, line 334) `static int on_first_event(sd_event_source *s, void *userdata)`
  - `on_synchronize_reply` (function, line 371) `static int on_synchronize_reply(
                sd_varlink *vl,
                sd_json_variant ...`
  - `on_signal` (function, line 395) `static int on_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `setup_event` (function, line 447) `static int setup_event(Context *c, int fd)`
  - `update_cursor` (function, line 485) `static int update_cursor(sd_journal *j)`
  - `action_show` (function, line 512) `int action_show(char **matches)`
  - `PROCESS_INOTIFY_INTERVAL` (macro, line 25) `#define PROCESS_INOTIFY_INTERVAL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-show.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_show` (function, line 4) `int action_show(char **matches);`
- Imported by: `src/journal/journalctl-show.c`, `src/journal/journalctl.c`

## src/journal/journalctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_timestamp_maybe_utc` (function, line 22) `char* format_timestamp_maybe_utc(char *buf, size_t l, usec_t t)`
  - `acquire_journal` (function, line 31) `int acquire_journal(sd_journal **ret)`
  - `journal_boot_has_effect` (function, line 76) `bool journal_boot_has_effect(sd_journal *j)`
  - `journal_acquire_boot` (function, line 89) `int journal_acquire_boot(sd_journal *j)`
  - `get_possible_units` (function, line 131) `int get_possible_units(
                sd_journal *j,
                const char *fields,
      ...`
  - `NULSTR_FOREACH` (function, line 144) `NULSTR_FOREACH(field, fields)`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 152) `SD_JOURNAL_FOREACH_UNIQUE(j, data, size)`
  - `acquire_unit` (function, line 180) `int acquire_unit(sd_journal *j, const char *option_name, const char **ret_unit, LogIdType *ret_type)`
  - `journal_acquire_invocation` (function, line 240) `int journal_acquire_invocation(sd_journal *j)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/journal-util.h`, `src/shared/logs-show.h`

## src/journal/journalctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `add_matches_for_unit` (function, line 8) `* add_matches_for_unit() and add_matches_for_user_unit(). */ #define SYSTEM_UNITS \ "_SYSTEMD_UNIT\0" \ "UNIT\0" \ "OBJECT_SYSTEMD_UNIT\0" #define SYSTEM_UNITS_FULL \ SYSTEM_UNITS \ "COREDUMP_UNIT\0" `
  - `acquire_journal` (function, line 30) `int acquire_journal(sd_journal **ret);`
  - `journal_boot_has_effect` (function, line 31) `bool journal_boot_has_effect(sd_journal *j);`
  - `journal_acquire_boot` (function, line 32) `int journal_acquire_boot(sd_journal *j);`
  - `get_possible_units` (function, line 33) `int get_possible_units(sd_journal *j, const char *fields, char * const *patterns, Set **ret);`
  - `acquire_unit` (function, line 34) `int acquire_unit(sd_journal *j, const char *option_name, const char **ret_unit, LogIdType *ret_type);`
  - `journal_acquire_invocation` (function, line 35) `int journal_acquire_invocation(sd_journal *j);`
  - `SYSTEM_UNITS` (macro, line 9) `#define SYSTEM_UNITS`
  - `SYSTEM_UNITS_FULL` (macro, line 14) `#define SYSTEM_UNITS_FULL`
  - `USER_UNITS` (macro, line 19) `#define USER_UNITS`
  - `USER_UNITS_FULL` (macro, line 24) `#define USER_UNITS_FULL`
- Depends on: `src/shared/logs-show.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink.c`

## src/journal/journalctl-varlink-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GetEntriesParameters` (struct, line 19)
  - `get_entries_parameters_done` (function, line 28) `static void get_entries_parameters_done(GetEntriesParameters *p)`
  - `vl_method_get_entries` (function, line 35) `int vl_method_get_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `sd_varlink_get_peer_uid` (function, line 65) `* do not need to do extra sd_varlink_get_peer_uid() or policykit checks here */ r = sd_journal_open_namespace(&j, p.namespace, SD_JOURNAL_LOCAL_ONLY | SD_JOURNAL_ASSUME_IMMUTABLE);`
- Depends on: `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-varlink-server.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl-varlink-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_get_entries` (function, line 6) `int vl_method_get_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/systemd/sd-varlink.h`
- Imported by: `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl.c`

## src/journal/journalctl-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_connect_journal` (function, line 19) `int varlink_connect_journal(sd_varlink **ret)`
  - `action_flush_to_var` (function, line 41) `int action_flush_to_var(void)`
  - `action_relinquish_var` (function, line 64) `int action_relinquish_var(void)`
  - `action_rotate` (function, line 82) `int action_rotate(void)`
  - `action_vacuum` (function, line 99) `int action_vacuum(void)`
  - `HASHMAP_FOREACH` (function, line 110) `HASHMAP_FOREACH(d, j->directories_by_path)`
  - `action_rotate_and_vacuum` (function, line 119) `int action_rotate_and_vacuum(void)`
  - `action_sync` (function, line 131) `int action_sync(void)`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_connect_journal` (function, line 6) `int varlink_connect_journal(sd_varlink **ret);`
  - `action_flush_to_var` (function, line 8) `int action_flush_to_var(void);`
  - `action_relinquish_var` (function, line 9) `int action_relinquish_var(void);`
  - `action_rotate` (function, line 10) `int action_rotate(void);`
  - `action_vacuum` (function, line 11) `int action_vacuum(void);`
  - `action_rotate_and_vacuum` (function, line 12) `int action_rotate_and_vacuum(void);`
  - `action_sync` (function, line 13) `int action_sync(void);`
- Depends on: `src/systemd/sd-varlink.h`
- Imported by: `src/journal/journalctl-show.c`, `src/journal/journalctl-varlink.c`, `src/journal/journalctl.c`

## src/journal/journalctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_id_descriptor` (function, line 140) `static int parse_id_descriptor(const char *x, sd_id128_t *ret_id, int *ret_offset)`
  - `parse_lines` (function, line 181) `static int parse_lines(const char *arg, bool graceful)`
  - `help_facilities` (function, line 216) `static int help_facilities(void)`
  - `help` (function, line 231) `static int help(void)`
  - `vl_server` (function, line 335) `static int vl_server(void)`
  - `parse_argv` (function, line 358) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1152) `static int run(int argc, char *argv[])`
  - `DEFAULT_FSS_INTERVAL_USEC` (macro, line 44) `#define DEFAULT_FSS_INTERVAL_USEC`
- Depends on: `src/basic/extract-word.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/journal/journalctl-authenticate.h`, `src/journal/journalctl-catalog.h`, `src/journal/journalctl-misc.h`, `src/journal/journalctl-show.h`, `src/journal/journalctl-varlink-server.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/dissect-image.h`, `src/shared/id128-print.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pcre2-util.h`, `src/shared/pretty-print.h`, `src/shared/varlink-io.systemd.JournalAccess.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalctlAction` (enum, line 7)
  - `arg_lines_needs_seek_end` (function, line 94) `static inline bool arg_lines_needs_seek_end(void)`
  - `arg_action` (variable, line 30) `extern JournalctlAction arg_action;`
  - `arg_output` (variable, line 31) `extern OutputMode arg_output;`
  - `arg_json_format_flags` (variable, line 32) `extern sd_json_format_flags_t arg_json_format_flags;`
  - `arg_pager_flags` (variable, line 33) `extern PagerFlags arg_pager_flags;`
  - `arg_utc` (variable, line 34) `extern bool arg_utc;`
  - `arg_follow` (variable, line 35) `extern bool arg_follow;`
  - `arg_full` (variable, line 36) `extern bool arg_full;`
  - `arg_all` (variable, line 37) `extern bool arg_all;`
  - `arg_lines` (variable, line 38) `extern int arg_lines;`
  - `arg_lines_oldest` (variable, line 39) `extern bool arg_lines_oldest;`
  - `arg_no_tail` (variable, line 40) `extern bool arg_no_tail;`
  - `arg_truncate_newline` (variable, line 41) `extern bool arg_truncate_newline;`
  - `arg_quiet` (variable, line 42) `extern bool arg_quiet;`
  - `arg_merge` (variable, line 43) `extern bool arg_merge;`
  - `arg_boot` (variable, line 44) `extern int arg_boot;`
  - `arg_boot_id` (variable, line 45) `extern sd_id128_t arg_boot_id;`
  - `arg_boot_offset` (variable, line 46) `extern int arg_boot_offset;`
  - `arg_dmesg` (variable, line 47) `extern bool arg_dmesg;`
  - `arg_no_hostname` (variable, line 48) `extern bool arg_no_hostname;`
  - `arg_cursor` (variable, line 49) `extern char *arg_cursor;`
  - `arg_cursor_file` (variable, line 50) `extern char *arg_cursor_file;`
  - `arg_after_cursor` (variable, line 51) `extern char *arg_after_cursor;`
  - `arg_show_cursor` (variable, line 52) `extern bool arg_show_cursor;`
  - `arg_directory` (variable, line 53) `extern char *arg_directory;`
  - `arg_file` (variable, line 54) `extern char **arg_file;`
  - `arg_file_stdin` (variable, line 55) `extern bool arg_file_stdin;`
  - `arg_priorities` (variable, line 56) `extern int arg_priorities;`
  - `arg_facilities` (variable, line 57) `extern Set *arg_facilities;`
  - `arg_verify_key` (variable, line 58) `extern char *arg_verify_key;`
  - `arg_interval` (variable, line 60) `extern usec_t arg_interval;`
  - `arg_force` (variable, line 61) `extern bool arg_force;`
  - `arg_since` (variable, line 63) `extern usec_t arg_since;`
  - `arg_until` (variable, line 64) `extern usec_t arg_until;`
  - `arg_since_set` (variable, line 65) `extern bool arg_since_set;`
  - `arg_until_set` (variable, line 66) `extern bool arg_until_set;`
  - `arg_syslog_identifier` (variable, line 67) `extern char **arg_syslog_identifier;`
  - `arg_exclude_identifier` (variable, line 68) `extern char **arg_exclude_identifier;`
  - `arg_system_units` (variable, line 69) `extern char **arg_system_units;`
  - `arg_user_units` (variable, line 70) `extern char **arg_user_units;`
  - `arg_invocation` (variable, line 71) `extern bool arg_invocation;`
  - `arg_invocation_id` (variable, line 72) `extern sd_id128_t arg_invocation_id;`
  - `arg_invocation_offset` (variable, line 73) `extern int arg_invocation_offset;`
  - `arg_field` (variable, line 74) `extern char *arg_field;`
  - `arg_catalog` (variable, line 75) `extern bool arg_catalog;`
  - `arg_reverse` (variable, line 76) `extern bool arg_reverse;`
  - `arg_journal_type` (variable, line 77) `extern int arg_journal_type;`
  - `arg_journal_additional_open_flags` (variable, line 78) `extern int arg_journal_additional_open_flags;`
  - `arg_namespace_flags` (variable, line 79) `extern int arg_namespace_flags;`
  - `arg_root` (variable, line 80) `extern char *arg_root;`
  - `arg_image` (variable, line 81) `extern char *arg_image;`
  - `arg_machine` (variable, line 82) `extern char *arg_machine;`
  - `arg_namespace` (variable, line 83) `extern char *arg_namespace;`
  - `arg_vacuum_size` (variable, line 84) `extern uint64_t arg_vacuum_size;`
  - `arg_vacuum_n_files` (variable, line 85) `extern uint64_t arg_vacuum_n_files;`
  - `arg_vacuum_time` (variable, line 86) `extern usec_t arg_vacuum_time;`
  - `arg_output_fields` (variable, line 87) `extern Set *arg_output_fields;`
  - `arg_pattern` (variable, line 88) `extern char *arg_pattern;`
  - `arg_compiled_pattern` (variable, line 89) `extern pcre2_code *arg_compiled_pattern;`
  - `arg_case` (variable, line 90) `extern PatternCompileCase arg_case;`
  - `arg_image_policy` (variable, line 91) `extern ImagePolicy *arg_image_policy;`
  - `arg_synchronize_on_exit` (variable, line 92) `extern bool arg_synchronize_on_exit;`
  - `arg_varlink_runtime_scope` (variable, line 99) `extern RuntimeScope arg_varlink_runtime_scope;`
- Depends on: `src/shared/pcre2-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-catalog.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl-varlink.c`, `src/journal/journalctl.c`

## src/journal/journald-audit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MapField` (struct, line 22)
  - `map_simple_field` (function, line 28) `static int map_simple_field(
                const char *field,
                const char **p,
 ...`
  - `map_string_field_internal` (function, line 66) `static int map_string_field_internal(
                const char *field,
                const ch...`
  - `map_string_field` (function, line 143) `static int map_string_field(const char *field, const char **p, struct iovec *iovec, size_t *n)`
  - `map_string_field_printable` (function, line 147) `static int map_string_field_printable(const char *field, const char **p, struct iovec *iovec, siz...`
  - `map_generic_field` (function, line 151) `static int map_generic_field(
                const char *prefix,
                const char **p,...`
  - `map_all_fields` (function, line 253) `static int map_all_fields(
                const char *p,
                const MapField map_fiel...`
  - `process_audit_string` (function, line 340) `void process_audit_string(Manager *m, int type, const char *data, size_t size)`
  - `manager_process_audit_message` (function, line 418) `void manager_process_audit_message(
                Manager *m,
                const void *buffe...`
  - `manager_set_kernel_audit` (function, line 465) `static int manager_set_kernel_audit(Manager *m)`
  - `manager_open_audit` (function, line 523) `int manager_open_audit(Manager *m)`
  - `manager_reset_kernel_audit` (function, line 566) `void manager_reset_kernel_audit(Manager *m, AuditSetMode old_set_audit)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/linux/audit.h`, `src/journal/journald-audit.h`, `src/journal/journald-manager.h`, `src/libsystemd/sd-journal/audit-type.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/systemd/sd-event.h`

## src/journal/journald-audit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_process_audit_message` (function, line 8) `void manager_process_audit_message(Manager *m, const void *buffer, size_t buffer_size, const struct ucred *ucred, const union sockaddr_union *sa, socklen_t salen);`
  - `process_audit_string` (function, line 10) `void process_audit_string(Manager *m, int type, const char *data, size_t size);`
  - `manager_open_audit` (function, line 12) `int manager_open_audit(Manager *m);`
  - `manager_reset_kernel_audit` (function, line 13) `void manager_reset_kernel_audit(Manager *m, AuditSetMode old_set_audit);`
- Depends on: `src/include/override/sys/socket.h`, `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-audit.c`, `src/journal/journald-audit.c`, `src/journal/journald-config.c`, `src/journal/journald-manager.c`

## src/journal/journald-client.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `client_set_filtering_patterns` (function, line 16) `static void client_set_filtering_patterns(ClientContext *c, Set *allow_list, Set *deny_list)`
  - `client_parse_log_filter_nulstr` (function, line 23) `static int client_parse_log_filter_nulstr(const char *nulstr, size_t len, Set **ret)`
  - `STRV_FOREACH` (function, line 35) `STRV_FOREACH(pattern, patterns_strv)`
  - `client_context_read_log_filter_patterns` (function, line 52) `int client_context_read_log_filter_patterns(ClientContext *c, const char *cgroup)`
  - `client_context_check_keep_log` (function, line 106) `int client_context_check_keep_log(ClientContext *c, const char *message, size_t len)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/journal/journald-client.h`, `src/journal/journald-context.h`, `src/shared/pcre2-util.h`

## src/journal/journald-client.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `client_context_read_log_filter_patterns` (function, line 6) `int client_context_read_log_filter_patterns(ClientContext *c, const char *cgroup);`
  - `client_context_check_keep_log` (function, line 7) `int client_context_check_keep_log(ClientContext *c, const char *message, size_t len);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-client.c`, `src/journal/journald-context.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`

## src/journal/journald-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_config_done` (function, line 33) `void journal_config_done(JournalConfig *c)`
  - `journal_config_set_defaults` (function, line 39) `void journal_config_set_defaults(JournalConfig *c)`
  - `manager_merge_journal_compress_options` (function, line 70) `static void manager_merge_journal_compress_options(Manager *m)`
  - `manager_merge_forward_to_socket` (function, line 86) `static void manager_merge_forward_to_socket(Manager *m)`
  - `manager_merge_configs` (function, line 113) `default_value

void manager_merge_configs(Manager *m)`
  - `manager_adjust_configs` (function, line 165) `static void manager_adjust_configs(Manager *m)`
  - `parse_proc_cmdline_item` (function, line 186) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `manager_parse_config_file` (function, line 295) `static void manager_parse_config_file(Manager *m)`
  - `manager_load_credentials` (function, line 314) `static void manager_load_credentials(JournalConfig *c)`
  - `manager_load_config` (function, line 343) `void manager_load_config(Manager *m)`
  - `manager_reload_config` (function, line 362) `static void manager_reload_config(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 371) `int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `config_parse_line_max` (function, line 421) `int config_parse_line_max(
                const char *unit,
                const char *filename...`
  - `config_parse_compress` (function, line 466) `int config_parse_compress(
                const char *unit,
                const char *filename...`
  - `config_parse_forward_to_socket` (function, line 518) `int config_parse_forward_to_socket(
                const char *unit,
                const char ...`
  - `DEFAULT_SYNC_INTERVAL_USEC` (macro, line 24) `#define DEFAULT_SYNC_INTERVAL_USEC`
  - `DEFAULT_RATE_LIMIT_INTERVAL` (macro, line 25) `#define DEFAULT_RATE_LIMIT_INTERVAL`
  - `DEFAULT_RATE_LIMIT_BURST` (macro, line 26) `#define DEFAULT_RATE_LIMIT_BURST`
  - `DEFAULT_MAX_FILE_USEC` (macro, line 27) `#define DEFAULT_MAX_FILE_USEC`
  - `DEFAULT_LINE_MAX` (macro, line 31) `#define DEFAULT_LINE_MAX`
  - `MERGE_NON_NEGATIVE` (macro, line 99) `#define MERGE_NON_NEGATIVE(name, default_value)`
  - `MERGE_NON_ZERO` (macro, line 106) `#define MERGE_NON_ZERO(name, default_value)`
- Depends on: `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/journal/journald-audit.h`, `src/journal/journald-config.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-socket.h`, `src/shared/conf-parser.h`, `src/shared/creds-util.h`, `src/shared/daemon-util.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-event.h`

## src/journal/journald-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalCompressOptions` (struct, line 25)
  - `JournalConfig` (struct, line 38)
  - `Storage` (enum, line 8)
  - `SplitMode` (enum, line 17)
  - `AuditSetMode` (enum, line 30)
  - `enabled` (type_alias, line 24) `typedef struct JournalCompressOptions { int enabled;`
  - `storage` (type_alias, line 37) `typedef struct JournalConfig { /* Storage=, cred: journal.storage */ Storage storage;`
  - `journal_config_done` (function, line 93) `void journal_config_done(JournalConfig *c);`
  - `journal_config_set_defaults` (function, line 94) `void journal_config_set_defaults(JournalConfig *c);`
  - `manager_merge_configs` (function, line 95) `void manager_merge_configs(Manager *m);`
  - `manager_load_config` (function, line 96) `void manager_load_config(Manager *m);`
  - `manager_dispatch_reload_signal` (function, line 97) `int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata);`
  - `journald_gperf_lookup` (function, line 100) `const struct ConfigPerfItem* journald_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
- Depends on: `src/basic/socket-util.h`, `src/journal/journald-forward.h`, `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal/journald-config.c`, `src/journal/journald-manager.c`, `src/journal/journald-manager.h`, `src/journal/test-journald-config.c`, `src/journal/test-journald-tables.c`

## src/journal/journald-console.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prefix_timestamp` (function, line 21) `static bool prefix_timestamp(void)`
  - `manager_forward_console` (function, line 36) `void manager_forward_console(
                Manager *m,
                int priority,
         ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/socket.h`, `src/journal/journald-console.h`, `src/journal/journald-manager.h`

## src/journal/journald-console.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_console` (function, line 6) `void manager_forward_console(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-console.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`

## src/journal/journald-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `used` (function, line 41) `* are never used (a sad attempt to deal with the UNIX weakness of PIDs reuse), cache entries olde...`
  - `client_context_compare` (function, line 101) `static int client_context_compare(const void *a, const void *b)`
  - `client_context_new` (function, line 112) `static int client_context_new(Manager *m, pid_t pid, ClientContext **ret)`
  - `client_context_reset` (function, line 152) `static void client_context_reset(Manager *m, ClientContext *c)`
  - `client_context_free` (function, line 198) `static ClientContext* client_context_free(Manager *m, ClientContext *c)`
  - `client_context_read_uid_gid` (function, line 214) `static void client_context_read_uid_gid(ClientContext *c, const struct ucred *ucred)`
  - `client_context_read_basic` (function, line 230) `static void client_context_read_basic(ClientContext *c)`
  - `client_context_read_label` (function, line 248) `static int client_context_read_label(
                ClientContext *c,
                const cha...`
  - `client_context_read_cgroup` (function, line 280) `static int client_context_read_cgroup(Manager *m, ClientContext *c, const char *unit_id)`
  - `client_context_read_invocation_id` (function, line 330) `static int client_context_read_invocation_id(
                Manager *m,
                ClientC...`
  - `client_context_read_log_level_max` (function, line 364) `static int client_context_read_log_level_max(
                Manager *m,
                ClientC...`
  - `client_context_read_extra_fields` (function, line 388) `static int client_context_read_extra_fields(
                Manager *m,
                ClientCo...`
  - `client_context_read_log_ratelimit_interval` (function, line 478) `static int client_context_read_log_ratelimit_interval(ClientContext *c)`
  - `client_context_read_log_ratelimit_burst` (function, line 501) `static int client_context_read_log_ratelimit_burst(ClientContext *c)`
  - `client_context_really_refresh` (function, line 524) `static void client_context_really_refresh(
                Manager *m,
                ClientCont...`
  - `client_context_maybe_refresh` (function, line 561) `void client_context_maybe_refresh(
                Manager *m,
                ClientContext *c,
...`
  - `client_context_refresh_on_reload` (function, line 606) `static void client_context_refresh_on_reload(Manager *m, ClientContext *c)`
  - `manager_refresh_client_contexts_on_reload` (function, line 619) `void manager_refresh_client_contexts_on_reload(Manager *m, usec_t old_interval, unsigned old_burst)`
  - `client_context_try_shrink_to` (function, line 633) `static void client_context_try_shrink_to(Manager *m, size_t limit)`
  - `client_context_flush_regular` (function, line 680) `void client_context_flush_regular(Manager *m)`
  - `client_context_flush_all` (function, line 684) `void client_context_flush_all(Manager *m)`
  - `client_context_get_internal` (function, line 701) `static int client_context_get_internal(
                Manager *m,
                pid_t pid,
  ...`
  - `client_context_get` (function, line 763) `int client_context_get(
                Manager *m,
                pid_t pid,
                co...`
  - `client_context_acquire` (function, line 774) `int client_context_acquire(
                Manager *m,
                pid_t pid,
              ...`
  - `client_context_release` (function, line 785) `ClientContext *client_context_release(Manager *m, ClientContext *c)`
  - `client_context_acquire_default` (function, line 809) `void client_context_acquire_default(Manager *m)`
  - `REFRESH_USEC` (macro, line 65) `#define REFRESH_USEC`
  - `MAX_USEC` (macro, line 68) `#define MAX_USEC`
  - `CACHE_MAX_FALLBACK` (macro, line 73) `#define CACHE_MAX_FALLBACK`
  - `CACHE_MAX_MAX` (macro, line 74) `#define CACHE_MAX_MAX`
  - `CACHE_MAX_MIN` (macro, line 75) `#define CACHE_MAX_MIN`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/cgroup-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/basic/user-util.h`, `src/journal/journald-client.h`, `src/journal/journald-context.h`, `src/journal/journald-manager.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/selinux-util.h`

## src/journal/journald-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ClientContext` (struct, line 11)
  - `n_ref` (type_alias, line 10) `typedef struct ClientContext { unsigned n_ref;`
  - `client_context_extra_fields_n_iovec` (function, line 90) `static inline size_t client_context_extra_fields_n_iovec(const ClientContext *c)`
  - `client_context_test_priority` (function, line 94) `static inline bool client_context_test_priority(const ClientContext *c, int priority)`
  - `client_context_get` (function, line 59) `int client_context_get( Manager *m, pid_t pid, const struct ucred *ucred, const char *label, const char *unit_id, ClientContext **ret);`
  - `client_context_acquire` (function, line 67) `int client_context_acquire( Manager *m, pid_t pid, const struct ucred *ucred, const char *label, const char *unit_id, ClientContext **ret);`
  - `client_context_release` (function, line 75) `ClientContext* client_context_release(Manager *m, ClientContext *c);`
  - `client_context_maybe_refresh` (function, line 77) `void client_context_maybe_refresh( Manager *m, ClientContext *c, const struct ucred *ucred, const char *label, const char *unit_id, usec_t timestamp);`
  - `manager_refresh_client_contexts_on_reload` (function, line 85) `void manager_refresh_client_contexts_on_reload(Manager *m, usec_t old_interval, unsigned old_burst);`
  - `client_context_acquire_default` (function, line 86) `void client_context_acquire_default(Manager *m);`
  - `client_context_flush_all` (function, line 87) `void client_context_flush_all(Manager *m);`
  - `client_context_flush_regular` (function, line 88) `void client_context_flush_regular(Manager *m);`
- Depends on: `src/basic/capability-util.h`, `src/journal/journald-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/journal/journald-client.c`, `src/journal/journald-config.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`

## src/journal/journald-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalCompressOptions` (type_alias, line 12) `typedef struct JournalCompressOptions JournalCompressOptions;`
  - `JournalConfig` (type_alias, line 13) `typedef struct JournalConfig JournalConfig;`
  - `Manager` (type_alias, line 14) `typedef struct Manager Manager;`
  - `StreamSyncReq` (type_alias, line 16) `typedef struct StreamSyncReq StreamSyncReq;`
  - `SyncReq` (type_alias, line 17) `typedef struct SyncReq SyncReq;`
  - `ClientContext` (type_alias, line 18) `typedef struct ClientContext ClientContext;`
  - `StdoutStream` (type_alias, line 19) `typedef struct StdoutStream StdoutStream;`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal/journald-audit.h`, `src/journal/journald-client.h`, `src/journal/journald-config.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-native.h`, `src/journal/journald-rate-limit.h`, `src/journal/journald-socket.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/journal/journald-varlink.h`, `src/journal/journald-wall.h`

## src/journal/journald-kmsg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_forward_kmsg` (function, line 31) `void manager_forward_kmsg(
                Manager *m,
                int priority,
            ...`
  - `is_us` (function, line 88) `static bool is_us(const char *identifier, pid_t pid)`
  - `dev_kmsg_record` (function, line 96) `void dev_kmsg_record(Manager *m, char *p, size_t l)`
  - `FOREACH_DEVICE_DEVLINK` (function, line 243) `FOREACH_DEVICE_DEVLINK(d, link)`
  - `manager_read_dev_kmsg` (function, line 326) `static int manager_read_dev_kmsg(Manager *m)`
  - `manager_flush_dev_kmsg` (function, line 348) `int manager_flush_dev_kmsg(Manager *m)`
  - `dispatch_dev_kmsg` (function, line 370) `static int dispatch_dev_kmsg(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_open_dev_kmsg` (function, line 386) `int manager_open_dev_kmsg(Manager *m)`
  - `manager_open_kernel_seqnum` (function, line 421) `int manager_open_kernel_seqnum(Manager *m)`
  - `manager_close_kernel_seqnum` (function, line 440) `void manager_close_kernel_seqnum(Manager *m)`
  - `manager_unlink_kernel_seqnum` (function, line 447) `static int manager_unlink_kernel_seqnum(Manager *m)`
  - `manager_reopen_dev_kmsg` (function, line 454) `int manager_reopen_dev_kmsg(Manager *m, bool old_read_kmsg)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/socket.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/journal/journald-kmsg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_dev_kmsg` (function, line 6) `int manager_open_dev_kmsg(Manager *m);`
  - `manager_flush_dev_kmsg` (function, line 7) `int manager_flush_dev_kmsg(Manager *m);`
  - `manager_reopen_dev_kmsg` (function, line 8) `int manager_reopen_dev_kmsg(Manager *m, bool old_read_kmsg);`
  - `manager_forward_kmsg` (function, line 10) `void manager_forward_kmsg(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
  - `manager_open_kernel_seqnum` (function, line 12) `int manager_open_kernel_seqnum(Manager *m);`
  - `manager_close_kernel_seqnum` (function, line 13) `void manager_close_kernel_seqnum(Manager *m);`
  - `dev_kmsg_record` (function, line 15) `void dev_kmsg_record(Manager *m, char *p, size_t l);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-kmsg.c`, `src/journal/journald-config.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald.c`

## src/journal/journald-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_determine_path_usage` (function, line 91) `static int manager_determine_path_usage(
                Manager *m,
                const char *...`
  - `FOREACH_DIRENT_ALL` (function, line 116) `FOREACH_DIRENT_ALL(de, d, break)`
  - `cache_space_invalidate` (function, line 137) `static void cache_space_invalidate(JournalStorageSpace *space)`
  - `cache_space_refresh` (function, line 141) `static int cache_space_refresh(Manager *m, JournalStorage *storage)`
  - `patch_min_use` (function, line 174) `static void patch_min_use(JournalStorage *storage)`
  - `manager_current_storage` (function, line 186) `static JournalStorage* manager_current_storage(Manager *m)`
  - `manager_determine_space` (function, line 192) `static int manager_determine_space(Manager *m, uint64_t *available, uint64_t *limit)`
  - `manager_space_usage_message` (function, line 210) `void manager_space_usage_message(Manager *m, JournalStorage *storage)`
  - `manager_add_acls` (function, line 244) `static void manager_add_acls(JournalFile *f, uid_t uid)`
  - `manager_get_file_flags` (function, line 260) `static JournalFileFlags manager_get_file_flags(Manager *m, bool seal)`
  - `manager_open_journal` (function, line 268) `static int manager_open_journal(
                Manager *m,
                bool reliably,
     ...`
  - `manager_flushed_flag_is_set` (function, line 322) `static bool manager_flushed_flag_is_set(Manager *m)`
  - `manager_drop_flushed_flag` (function, line 336) `static void manager_drop_flushed_flag(Manager *m)`
  - `manager_system_journal_open` (function, line 350) `static int manager_system_journal_open(
                Manager *m,
                bool flush_re...`
  - `manager_find_user_journal` (function, line 459) `static int manager_find_user_journal(Manager *m, uid_t uid, JournalFile **ret)`
  - `manager_find_journal` (function, line 503) `static JournalFile* manager_find_journal(Manager *m, uid_t uid)`
  - `manager_do_rotate` (function, line 544) `static int manager_do_rotate(
                Manager *m,
                JournalFile **f,
      ...`
  - `manager_process_deferred_closes` (function, line 575) `static void manager_process_deferred_closes(Manager *m)`
  - `SET_FOREACH` (function, line 579) `SET_FOREACH(f, m->deferred_closes)`
  - `manager_vacuum_deferred_closes` (function, line 588) `static void manager_vacuum_deferred_closes(Manager *m)`
  - `manager_archive_offline_user_journals` (function, line 607) `static int manager_archive_offline_user_journals(Manager *m)`
  - `manager_rotate` (function, line 707) `void manager_rotate(Manager *m)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 719) `ORDERED_HASHMAP_FOREACH_KEY(f, k, m->user_journals)`
  - `manager_rotate_journal` (function, line 736) `static void manager_rotate_journal(Manager *m, JournalFile *f, uid_t uid)`
  - `manager_sync` (function, line 763) `static void manager_sync(Manager *m, bool wait)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 774) `ORDERED_HASHMAP_FOREACH(f, m->user_journals)`
  - `manager_do_vacuum` (function, line 789) `static void manager_do_vacuum(Manager *m, JournalStorage *storage, bool verbose)`
  - `manager_vacuum` (function, line 810) `void manager_vacuum(Manager *m, bool verbose)`
  - `manager_cache_machine_id` (function, line 823) `static void manager_cache_machine_id(Manager *m)`
  - `manager_cache_boot_id` (function, line 836) `static void manager_cache_boot_id(Manager *m)`
  - `manager_cache_hostname` (function, line 849) `static void manager_cache_hostname(Manager *m)`
  - `shall_try_append_again` (function, line 866) `static bool shall_try_append_again(JournalFile *f, int r)`
  - `manager_write_to_journal` (function, line 937) `static void manager_write_to_journal(
                Manager *m,
                uid_t uid,
    ...`
  - `manager_dispatch_message_real` (function, line 1062) `static void manager_dispatch_message_real(
                Manager *m,
                struct iov...`
  - `manager_driver_message_internal` (function, line 1196) `void manager_driver_message_internal(Manager *m, pid_t object_pid, const char *format, ...)`
  - `manager_dispatch_message` (function, line 1245) `void manager_dispatch_message(
                Manager *m,
                struct iovec *iovec, s...`
  - `manager_flush_to_var` (function, line 1294) `int manager_flush_to_var(Manager *m, bool require_flag_file)`
  - `SD_JOURNAL_FOREACH` (function, line 1340) `SD_JOURNAL_FOREACH(j)`
  - `STRV_FOREACH` (function, line 1423) `STRV_FOREACH(p, dirs)`
  - `manager_relinquish_var` (function, line 1448) `int manager_relinquish_var(Manager *m)`
  - `manager_process_datagram` (function, line 1472) `int manager_process_datagram(
                sd_event_source *es,
                int fd,
      ...`
  - `CMSG_FOREACH` (function, line 1549) `CMSG_FOREACH(cmsg, &msghdr)`
  - `manager_full_flush` (function, line 1617) `void manager_full_flush(Manager *m)`
  - `dispatch_sigusr1` (function, line 1629) `static int dispatch_sigusr1(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_full_rotate` (function, line 1649) `void manager_full_rotate(Manager *m)`
  - `dispatch_sigusr2` (function, line 1671) `static int dispatch_sigusr2(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `dispatch_sigterm` (function, line 1686) `static int dispatch_sigterm(sd_event_source *es, const struct signalfd_siginfo *si, void *userdata)`
  - `manager_full_sync` (function, line 1765) `void manager_full_sync(Manager *m, bool wait)`
  - `dispatch_sigrtmin1` (function, line 1781) `static int dispatch_sigrtmin1(sd_event_source *es, const struct signalfd_siginfo *si, void *userd...`
  - `manager_setup_signals` (function, line 1796) `static int manager_setup_signals(Manager *m)`
  - `manager_dispatch_sync` (function, line 1850) `static int manager_dispatch_sync(sd_event_source *es, usec_t t, void *userdata)`
  - `manager_schedule_sync` (function, line 1857) `static int manager_schedule_sync(Manager *m, int priority)`
  - `dispatch_hostname_change` (function, line 1906) `static int dispatch_hostname_change(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `manager_open_hostname` (function, line 1913) `static int manager_open_hostname(Manager *m)`
  - `dispatch_notify_event` (function, line 1934) `static int dispatch_notify_event(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `dispatch_watchdog` (function, line 1987) `static int dispatch_watchdog(sd_event_source *es, uint64_t usec, void *userdata)`
  - `manager_connect_notify` (function, line 2008) `static int manager_connect_notify(Manager *m)`
  - `manager_map_seqnum_file` (function, line 2067) `int manager_map_seqnum_file(
                Manager *m,
                const char *fname,
     ...`
  - `manager_unmap_seqnum_file` (function, line 2103) `void manager_unmap_seqnum_file(void *p, size_t size)`
  - `manager_unlink_seqnum_file` (function, line 2112) `int manager_unlink_seqnum_file(Manager *m, const char *fname)`
  - `manager_is_idle` (function, line 2126) `static bool manager_is_idle(Manager *m)`
  - `manager_idle_handler` (function, line 2149) `static int manager_idle_handler(sd_event_source *source, uint64_t usec, void *userdata)`
  - `manager_start_or_stop_idle_timer` (function, line 2159) `int manager_start_or_stop_idle_timer(Manager *m)`
  - `manager_refresh_idle_timer` (function, line 2188) `static int manager_refresh_idle_timer(Manager *m)`
  - `manager_set_namespace` (function, line 2203) `int manager_set_namespace(Manager *m, const char *namespace)`
  - `manager_memory_pressure` (function, line 2223) `static int manager_memory_pressure(sd_event_source *es, void *userdata)`
  - `manager_setup_memory_pressure` (function, line 2246) `static int manager_setup_memory_pressure(Manager *m)`
  - `manager_reopen_journals` (function, line 2259) `void manager_reopen_journals(Manager *m, const JournalConfig *old)`
  - `manager_new` (function, line 2291) `int manager_new(Manager **ret)`
  - `manager_init` (function, line 2334) `int manager_init(Manager *m)`
  - `manager_maybe_append_tags` (function, line 2537) `void manager_maybe_append_tags(Manager *m)`
  - `manager_free` (function, line 2552) `Manager* manager_free(Manager *m)`
  - `rotate` (function, line 394) `* system journal rotate (ENOSPC) for which the runtime journal was reopened. * * Perform an implicit flush to var, leaving the runtime journal closed, now that the system * journal is back. */ if (!fl`
  - `system_journal_open` (function, line 511) `* * system_journal_open() is a noop if the journals are already open, so we can just call it here to * recover from failed rotates (or anything else that's left the journals as NULL). * * Fixes https:`
  - `processed` (function, line 1699) `* sources: one low priority idle one that will issue the exit once everything else is processed (and * which is hopefully the regular, clean codepath);`
  - `sd_notify` (function, line 2020) `* sd_notify(), since that's synchronous, and we might end up blocking on it. Specifically: given * that PID 1 might block on dbus-daemon during IPC, and dbus-daemon is logging to us, and might * hence`
  - `volatile` (function, line 2272) `* But only when volatile (or no) storage is requested. If auto or persistent storage is requested, * we may need to flush the runtime journal to the persistent storage, it will done through * manager_`
  - `USER_JOURNALS_MAX` (macro, line 70) `#define USER_JOURNALS_MAX`
  - `DEFAULT_KMSG_OWN_INTERVAL` (macro, line 72) `#define DEFAULT_KMSG_OWN_INTERVAL`
  - `DEFAULT_KMSG_OWN_BURST` (macro, line 73) `#define DEFAULT_KMSG_OWN_BURST`
  - `RECHECK_SPACE_USEC` (macro, line 75) `#define RECHECK_SPACE_USEC`
  - `NOTIFY_SNDBUF_SIZE` (macro, line 77) `#define NOTIFY_SNDBUF_SIZE`
  - `POST_CHANGE_TIMER_INTERVAL_USEC` (macro, line 80) `#define POST_CHANGE_TIMER_INTERVAL_USEC`
  - `DEFERRED_CLOSES_MAX` (macro, line 82) `#define DEFERRED_CLOSES_MAX`
  - `IDLE_TIMEOUT_USEC` (macro, line 84) `#define IDLE_TIMEOUT_USEC`
  - `FAILED_TO_WRITE_ENTRY_RATELIMIT` (macro, line 86) `#define FAILED_TO_WRITE_ENTRY_RATELIMIT`
  - `IOVEC_ADD_NUMERIC_FIELD` (macro, line 1039) `#define IOVEC_ADD_NUMERIC_FIELD(iovec, n, value, type, isset, format, field)`
  - `IOVEC_ADD_STRING_FIELD` (macro, line 1047) `#define IOVEC_ADD_STRING_FIELD(iovec, n, value, field)`
  - `IOVEC_ADD_ID128_FIELD` (macro, line 1054) `#define IOVEC_ADD_ID128_FIELD(iovec, n, value, field)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/cgroup-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/include/override/linux/audit.h`, `src/include/override/sys/mman.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/journal/journald-audit.h`, `src/journal/journald-config.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-native.h`, `src/journal/journald-rate-limit.h`, `src/journal/journald-socket.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/journal/journald-varlink.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/acl-util.h`, `src/shared/daemon-util.h`, `src/shared/fdset.h`, `src/shared/hostname-setup.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/journal/journald-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalStorageSpace` (struct, line 11)
  - `JournalStorage` (struct, line 21)
  - `SeqnumData` (struct, line 31)
  - `Manager` (struct, line 36)
  - `timestamp` (type_alias, line 10) `typedef struct JournalStorageSpace { usec_t timestamp;`
  - `id` (type_alias, line 31) `typedef struct SeqnumData { sd_id128_t id;`
  - `manager_dispatch_message` (function, line 170) `void manager_dispatch_message(Manager *m, struct iovec *iovec, size_t n, size_t mm, ClientContext *c, const struct timeval *tv, int priority, pid_t object_pid);`
  - `manager_new` (function, line 174) `int manager_new(Manager **ret);`
  - `manager_set_namespace` (function, line 175) `int manager_set_namespace(Manager *m, const char *namespace);`
  - `manager_init` (function, line 176) `int manager_init(Manager *m);`
  - `manager_free` (function, line 177) `Manager* manager_free(Manager *m);`
  - `manager_full_sync` (function, line 179) `void manager_full_sync(Manager *m, bool wait);`
  - `manager_vacuum` (function, line 180) `void manager_vacuum(Manager *m, bool verbose);`
  - `manager_rotate` (function, line 181) `void manager_rotate(Manager *m);`
  - `manager_full_rotate` (function, line 182) `void manager_full_rotate(Manager *m);`
  - `manager_flush_to_var` (function, line 183) `int manager_flush_to_var(Manager *m, bool require_flag_file);`
  - `manager_full_flush` (function, line 184) `void manager_full_flush(Manager *m);`
  - `manager_relinquish_var` (function, line 185) `int manager_relinquish_var(Manager *m);`
  - `manager_maybe_append_tags` (function, line 186) `void manager_maybe_append_tags(Manager *m);`
  - `manager_process_datagram` (function, line 187) `int manager_process_datagram(sd_event_source *es, int fd, uint32_t revents, void *userdata);`
  - `manager_space_usage_message` (function, line 188) `void manager_space_usage_message(Manager *m, JournalStorage *storage);`
  - `manager_start_or_stop_idle_timer` (function, line 190) `int manager_start_or_stop_idle_timer(Manager *m);`
  - `manager_reopen_journals` (function, line 191) `void manager_reopen_journals(Manager *m, const JournalConfig *old);`
  - `manager_map_seqnum_file` (function, line 193) `int manager_map_seqnum_file(Manager *m, const char *fname, size_t size, void **ret);`
  - `manager_unmap_seqnum_file` (function, line 194) `void manager_unmap_seqnum_file(void *p, size_t size);`
  - `manager_unlink_seqnum_file` (function, line 195) `int manager_unlink_seqnum_file(Manager *m, const char *fname);`
  - `MANAGER_MACHINE_ID` (macro, line 150) `#define MANAGER_MACHINE_ID(s)`
  - `N_IOVEC_META_FIELDS` (macro, line 153) `#define N_IOVEC_META_FIELDS`
  - `N_IOVEC_OBJECT_FIELDS` (macro, line 156) `#define N_IOVEC_OBJECT_FIELDS`
  - `N_IOVEC_PAYLOAD_FIELDS` (macro, line 159) `#define N_IOVEC_PAYLOAD_FIELDS`
  - `N_IOVEC_KERNEL_FIELDS` (macro, line 162) `#define N_IOVEC_KERNEL_FIELDS`
  - `N_IOVEC_UDEV_FIELDS` (macro, line 165) `#define N_IOVEC_UDEV_FIELDS`
  - `N_IOVEC_AUDIT_FIELDS` (macro, line 168) `#define N_IOVEC_AUDIT_FIELDS`
  - `manager_driver_message` (macro, line 172) `#define manager_driver_message(...)`
- Depends on: `src/basic/list.h`, `src/basic/ratelimit.h`, `src/journal/journald-config.h`, `src/journal/journald-forward.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/common-signal.h`
- Imported by: `src/journal/fuzz-journald-util.c`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-audit.c`, `src/journal/journald-config.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`, `src/journal/journald-syslog.c`, `src/journal/journald-varlink.c`, `src/journal/journald-wall.c`, `src/journal/journald.c`

## src/journal/journald-native.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `allow_object_pid` (function, line 36) `static bool allow_object_pid(const struct ucred *ucred)`
  - `manager_process_entry_meta` (function, line 40) `static void manager_process_entry_meta(
                const char *p, size_t l,
                ...`
  - `startswith` (function, line 75) `startswith(p, "MESSAGE="))`
  - `STRLEN` (function, line 83) `l < STRLEN("OBJECT_PID=")  + DECIMAL_STR_MAX(pid_t) &&
                   startswith(p, "OBJECT_P...`
  - `manager_process_entry` (function, line 95) `static int manager_process_entry(
                Manager *m,
                const void *buffer,...`
  - `manager_process_native_message` (function, line 302) `void manager_process_native_message(
                Manager *m,
                const char *buff...`
  - `entry_size_max_by_ucred` (function, line 331) `static size_t entry_size_max_by_ucred(Manager *m, const struct ucred *ucred, const char *label)`
  - `manager_process_native_file` (function, line 377) `int manager_process_native_file(
                Manager *m,
                int fd,
            ...`
  - `manager_open_native_socket` (function, line 505) `int manager_open_native_socket(Manager *m, const char *native_socket)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-native.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-importer.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`

## src/journal/journald-native.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_process_native_message` (function, line 6) `void manager_process_native_message( Manager *m, const char *buffer, size_t buffer_size, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_process_native_file` (function, line 14) `int manager_process_native_file( Manager *m, int fd, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_open_native_socket` (function, line 21) `int manager_open_native_socket(Manager *m, const char *native_socket);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-native-fd.c`, `src/journal/fuzz-journald-native.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`

## src/journal/journald-rate-limit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `JournalRateLimitPool` (struct, line 25)
  - `JournalRateLimitGroup` (struct, line 31)
  - `begin` (type_alias, line 24) `typedef struct JournalRateLimitPool { usec_t begin;`
  - `journal_ratelimit_group_free` (function, line 42) `static JournalRateLimitGroup* journal_ratelimit_group_free(JournalRateLimitGroup *g)`
  - `journal_ratelimit_group_expired` (function, line 65) `static bool journal_ratelimit_group_expired(JournalRateLimitGroup *g, usec_t ts)`
  - `journal_ratelimit_vacuum` (function, line 75) `static void journal_ratelimit_vacuum(OrderedHashmap *groups_by_id, usec_t ts)`
  - `journal_ratelimit_group_new` (function, line 87) `static int journal_ratelimit_group_new(
                OrderedHashmap **groups_by_id,
          ...`
  - `journal_ratelimit_group_acquire` (function, line 125) `static int journal_ratelimit_group_acquire(
                OrderedHashmap **groups_by_id,
      ...`
  - `burst_modulate` (function, line 148) `static unsigned burst_modulate(unsigned burst, uint64_t available)`
  - `journal_ratelimit_test` (function, line 176) `int journal_ratelimit_test(
                OrderedHashmap **groups_by_id,
                const ...`
  - `POOLS_MAX` (macro, line 11) `#define POOLS_MAX`
  - `GROUPS_MAX` (macro, line 12) `#define GROUPS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/journal/journald-rate-limit.h`

## src/journal/journald-rate-limit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_ratelimit_test` (function, line 6) `int journal_ratelimit_test( OrderedHashmap **groups_by_id, const char *id, usec_t rl_interval, unsigned rl_burst, int priority, uint64_t available);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-manager.c`, `src/journal/journald-rate-limit.c`, `src/journal/test-journald-rate-limit.c`

## src/journal/journald-socket.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_open_forward_socket` (function, line 18) `static int manager_open_forward_socket(Manager *m)`
  - `must_serialize` (function, line 52) `static inline bool must_serialize(struct iovec iov)`
  - `manager_forward_socket` (function, line 71) `int manager_forward_socket(
                Manager *m,
                const struct iovec *iovec...`
  - `FOREACH_ARRAY` (function, line 119) `FOREACH_ARRAY(i, iovec, n_iovec)`
  - `manager_reload_forward_socket` (function, line 167) `void manager_reload_forward_socket(Manager *m, const SocketAddress *old)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/basic/stdio-util.h`, `src/basic/time-util.h`, `src/include/musl/string.h`, `src/include/override/sys/socket.h`, `src/journal/journald-manager.h`, `src/journal/journald-socket.h`

## src/journal/journald-socket.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_socket` (function, line 6) `int manager_forward_socket(Manager *m, const struct iovec *iovec, size_t n, const dual_timestamp *ts, int priority);`
  - `manager_reload_forward_socket` (function, line 7) `void manager_reload_forward_socket(Manager *m, const SocketAddress *old);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-config.c`, `src/journal/journald-manager.c`, `src/journal/journald-socket.c`

## src/journal/journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LineBreak` (enum, line 52)
  - `stdout_stream_free` (function, line 62) `StdoutStream* stdout_stream_free(StdoutStream *s)`
  - `stdout_stream_terminate` (function, line 94) `void stdout_stream_terminate(StdoutStream *s)`
  - `stdout_stream_save` (function, line 113) `static int stdout_stream_save(StdoutStream *s)`
  - `stdout_stream_log` (function, line 211) `static int stdout_stream_log(
                StdoutStream *s,
                const char *p,
   ...`
  - `syslog_parse_priority_and_facility` (function, line 309) `static int syslog_parse_priority_and_facility(const char *s)`
  - `stdout_stream_line` (function, line 325) `static int stdout_stream_line(StdoutStream *s, char *p, LineBreak line_break)`
  - `stdout_stream_found` (function, line 427) `static int stdout_stream_found(
                StdoutStream *s,
                char *p,
       ...`
  - `stdout_stream_line_max` (function, line 448) `static size_t stdout_stream_line_max(StdoutStream *s)`
  - `stdout_stream_scan` (function, line 460) `static int stdout_stream_scan(
                StdoutStream *s,
                char *p,
        ...`
  - `stdout_stream_process` (function, line 525) `static int stdout_stream_process(sd_event_source *es, int fd, uint32_t revents, void *userdata)`
  - `stdout_stream_install` (function, line 622) `int stdout_stream_install(Manager *m, int fd, StdoutStream **ret)`
  - `stdout_stream_new` (function, line 681) `static int stdout_stream_new(sd_event_source *es, int listen_fd, uint32_t revents, void *userdata)`
  - `stdout_stream_load` (function, line 731) `static int stdout_stream_load(StdoutStream *stream, const char *fname)`
  - `stdout_stream_restore` (function, line 805) `static int stdout_stream_restore(Manager *m, const char *fname, int fd)`
  - `manager_restore_streams` (function, line 830) `int manager_restore_streams(Manager *m, FDSet *fds)`
  - `FOREACH_DIRENT` (function, line 844) `FOREACH_DIRENT(de, d, goto fail)`
  - `FDSET_FOREACH` (function, line 852) `FDSET_FOREACH(fd, fds)`
  - `manager_open_stdout_socket` (function, line 885) `int manager_open_stdout_socket(Manager *m, const char *stdout_socket)`
  - `stdout_stream_send_notify` (function, line 936) `void stdout_stream_send_notify(StdoutStream *s)`
  - `STDOUT_STREAMS_MAX` (macro, line 41) `#define STDOUT_STREAMS_MAX`
  - `STDOUT_STREAM_SETUP_PROTOCOL_LINE_MAX` (macro, line 47) `#define STDOUT_STREAM_SETUP_PROTOCOL_LINE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/tmpfile-util.h`, `src/basic/unit-name.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/fdset.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`

## src/journal/journald-stream.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StdoutStream` (struct, line 22)
  - `StdoutStreamState` (enum, line 11)
  - `manager_open_stdout_socket` (function, line 58) `int manager_open_stdout_socket(Manager *m, const char *stdout_socket);`
  - `manager_restore_streams` (function, line 59) `int manager_restore_streams(Manager *m, FDSet *fds);`
  - `stdout_stream_free` (function, line 61) `StdoutStream* stdout_stream_free(StdoutStream *s);`
  - `stdout_stream_install` (function, line 62) `int stdout_stream_install(Manager *m, int fd, StdoutStream **ret);`
  - `stdout_stream_terminate` (function, line 63) `void stdout_stream_terminate(StdoutStream *s);`
  - `stdout_stream_send_notify` (function, line 64) `void stdout_stream_send_notify(StdoutStream *s);`
- Depends on: `src/basic/list.h`, `src/include/override/sys/socket.h`, `src/journal/journald-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/journal/fuzz-journald-stream.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`

## src/journal/journald-sync.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `stream_sync_req_free` (function, line 20) `StreamSyncReq *stream_sync_req_free(StreamSyncReq *ssr)`
  - `stream_sync_req_advance_revalidate` (function, line 32) `void stream_sync_req_advance_revalidate(StreamSyncReq *ssr, size_t p)`
  - `sync_req_is_complete` (function, line 52) `static bool sync_req_is_complete(SyncReq *req)`
  - `on_idle` (function, line 118) `static int on_idle(sd_event_source *s, void *userdata)`
  - `sync_req_free` (function, line 130) `SyncReq* sync_req_free(SyncReq *req)`
  - `sync_req_realtime_compare` (function, line 155) `static int sync_req_realtime_compare(const SyncReq *x, const SyncReq *y)`
  - `sync_req_boottime_compare` (function, line 159) `static int sync_req_boottime_compare(const SyncReq *x, const SyncReq *y)`
  - `sync_req_add_stream` (function, line 163) `static int sync_req_add_stream(SyncReq *req, StdoutStream *ss)`
  - `sync_req_new` (function, line 190) `int sync_req_new(Manager *m, sd_varlink *link, SyncReq **ret)`
  - `LIST_FOREACH` (function, line 270) `LIST_FOREACH(stdout_stream, ss, m->stdout_streams)`
  - `sync_req_advance_rqlen_revalidate` (function, line 288) `static void sync_req_advance_rqlen_revalidate(SyncReq *req, uint32_t current_rqlen, StdoutStream ...`
  - `manager_notify_stream` (function, line 325) `void manager_notify_stream(Manager *m, StdoutStream *stream)`
  - `sync_req_revalidate` (function, line 349) `bool sync_req_revalidate(SyncReq *req)`
  - `sync_req_revalidate_by_timestamp` (function, line 362) `void sync_req_revalidate_by_timestamp(Manager *m)`
  - `protocol` (function, line 220) `* but we can query the number of pending connections via the sockdiag netlink protocol (I so wish * there was an easier, quicker way!). Once we accept()ed that many connections we know all * further c`
- Depends on: `src/basic/alloc-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/prioq.h`, `src/basic/time-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/journal/journald-manager.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-varlink.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-varlink.h`

## src/journal/journald-sync.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StreamSyncReq` (struct, line 9)
  - `SyncReq` (struct, line 20)
  - `stream_sync_req_free` (function, line 40) `StreamSyncReq *stream_sync_req_free(StreamSyncReq *ssr);`
  - `stream_sync_req_advance_revalidate` (function, line 42) `void stream_sync_req_advance_revalidate(StreamSyncReq *ssr, size_t p);`
  - `sync_req_new` (function, line 44) `int sync_req_new(Manager *m, sd_varlink *link, SyncReq **ret);`
  - `sync_req_free` (function, line 45) `SyncReq* sync_req_free(SyncReq *req);`
  - `sync_req_revalidate` (function, line 48) `bool sync_req_revalidate(SyncReq *req);`
  - `sync_req_revalidate_by_timestamp` (function, line 49) `void sync_req_revalidate_by_timestamp(Manager *m);`
  - `manager_notify_stream` (function, line 51) `void manager_notify_stream(Manager *m, StdoutStream *stream);`
- Depends on: `src/basic/list.h`, `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`, `src/journal/journald-varlink.c`

## src/journal/journald-syslog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `forward_syslog_iovec` (function, line 36) `static void forward_syslog_iovec(
                Manager *m,
                const struct iovec ...`
  - `forward_syslog_raw` (function, line 118) `static void forward_syslog_raw(
                Manager *m,
                int priority,
       ...`
  - `manager_forward_syslog` (function, line 138) `void manager_forward_syslog(
                Manager *m,
                int priority,
          ...`
  - `syslog_fixup_facility` (function, line 196) `int syslog_fixup_facility(int priority)`
  - `syslog_parse_identifier` (function, line 204) `size_t syslog_parse_identifier(const char **buf, char **ret_identifier, pid_t *ret_pid)`
  - `syslog_skip_timestamp` (function, line 268) `static size_t syslog_skip_timestamp(const char **buf)`
  - `manager_process_syslog_message` (function, line 337) `void manager_process_syslog_message(
                Manager *m,
                const char *buf,...`
  - `manager_open_syslog_socket` (function, line 489) `int manager_open_syslog_socket(Manager *m, const char *syslog_socket)`
  - `manager_maybe_warn_forward_syslog_missed` (function, line 548) `void manager_maybe_warn_forward_syslog_missed(Manager *m)`
  - `WARN_FORWARD_SYSLOG_MISSED_USEC` (macro, line 34) `#define WARN_FORWARD_SYSLOG_MISSED_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/journal/journald-syslog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `syslog_parse_identifier` (function, line 8) `size_t syslog_parse_identifier(const char **buf, char **ret_identifier, pid_t *ret_pid);`
  - `manager_forward_syslog` (function, line 10) `void manager_forward_syslog(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred, const struct timeval *tv);`
  - `manager_process_syslog_message` (function, line 12) `void manager_process_syslog_message(Manager *m, const char *buf, size_t raw_len, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_open_syslog_socket` (function, line 13) `int manager_open_syslog_socket(Manager *m, const char *syslog_socket);`
  - `manager_maybe_warn_forward_syslog_missed` (function, line 15) `void manager_maybe_warn_forward_syslog_missed(Manager *m);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-syslog.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald.c`, `src/journal/test-journald-syslog.c`

## src/journal/journald-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sync_req_varlink_reply` (function, line 11) `void sync_req_varlink_reply(SyncReq *req)`
  - `vl_method_synchronize` (function, line 35) `static int vl_method_synchronize(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `vl_method_rotate` (function, line 83) `static int vl_method_rotate(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_method_flush_to_var` (function, line 104) `static int vl_method_flush_to_var(sd_varlink *link, sd_json_variant *parameters, sd_varlink_metho...`
  - `vl_method_relinquish_var` (function, line 128) `static int vl_method_relinquish_var(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `vl_connect` (function, line 152) `static int vl_connect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `vl_disconnect` (function, line 163) `static void vl_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `manager_open_varlink` (function, line 181) `int manager_open_varlink(Manager *m, const char *socket, int fd)`
- Depends on: `src/basic/log.h`, `src/journal/journald-manager.h`, `src/journal/journald-sync.h`, `src/journal/journald-varlink.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/varlink-io.systemd.Journal.h`, `src/shared/varlink-io.systemd.service.h`

## src/journal/journald-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_varlink` (function, line 6) `int manager_open_varlink(Manager *m, const char *socket, int fd);`
  - `sync_req_varlink_reply` (function, line 8) `void sync_req_varlink_reply(SyncReq *req);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-manager.c`, `src/journal/journald-sync.c`, `src/journal/journald-varlink.c`

## src/journal/journald-wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_forward_wall` (function, line 12) `void manager_forward_wall(
                Manager *m,
                int priority,
            ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/journal/journald-manager.h`, `src/journal/journald-wall.h`, `src/shared/wall.h`

## src/journal/journald-wall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_wall` (function, line 6) `void manager_forward_wall(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`

## src/journal/journald.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 22) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/sigbus.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-syslog.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/journal/test-journald-config.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compress_parse_check` (function, line 14) `static void compress_parse_check(const char *str, int expected_enabled, uint64_t expected_threshold)`
  - `TEST` (function, line 23) `TEST(config_compress)`
  - `forward_to_socket_parse_check_fails` (function, line 52) `static void forward_to_socket_parse_check_fails(const char *str)`
  - `forward_to_socket_parse_check` (function, line 59) `static void forward_to_socket_parse_check(const char *str, const SocketAddress *expected_addr)`
  - `TEST` (function, line 76) `TEST(config_forward_to_socket)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/include/musl/string.h`, `src/include/override/netinet/in.h`, `src/journal/journald-config.h`, `src/shared/tests.h`

## src/journal/test-journald-rate-limit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 8) `TEST(journal_ratelimit_test)`
- Depends on: `src/basic/hashmap.h`, `src/basic/time-util.h`, `src/journal/journald-rate-limit.h`, `src/shared/tests.h`

## src/journal/test-journald-syslog.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_syslog_parse_identifier_one` (function, line 8) `static void test_syslog_parse_identifier_one(
                const char *str,
                co...`
  - `test_syslog_parse_priority_one` (function, line 28) `static void test_syslog_parse_priority_one(const char *str, bool with_facility, int priority, int...`
  - `TEST` (function, line 38) `TEST(syslog_parse_identifier)`
  - `TEST` (function, line 55) `TEST(syslog_parse_priority)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/syslog-util.h`, `src/journal/journald-syslog.h`, `src/shared/tests.h`

## src/journal/test-journald-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char **argv)`
- Depends on: `src/journal/journald-config.h`, `src/shared/test-tables.h`, `src/shared/tests.h`
