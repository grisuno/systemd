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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 27) `STATIC_DESTRUCTOR_REGISTER(arg_tty, freep);`
  - `printf` (function, line 37) `printf("%1$s [OPTIONS...]\n\n" "%5$sFilter the journal to fetch the first message from the current boot with an%6$s\n" "%5$semergency log level and display it as a string and a QR code.%6$s\n" "\n%3$s`
  - `assert` (function, line 64) `assert(ret);`
  - `assert_cc` (function, line 78) `assert_cc(0 == LOG_EMERG);`
  - `log_debug` (function, line 96) `log_debug("No emergency level entries in the journal");`
  - `xsprintf` (function, line 164) `xsprintf(ttybuf, "/dev/tty%d", free_vt);`
  - `log_error_errno` (function, line 191) `log_error_errno(r, "Failed to write to terminal: %m");`
  - `version` (function, line 268) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 285) `default: assert_not_reached();`
  - `log_setup` (function, line 306) `log_setup();`
  - `journal_browse_prepare` (function, line 312) `journal_browse_prepare();`
  - `assert_se` (function, line 323) `assert_se(sigaction_many(&nop_sigaction, SIGTERM, SIGINT) >= 0);`
  - `DEFINE_MAIN_FUNCTION` (function, line 328) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/terminal-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/qrcode-util.h`, `src/systemd/sd-journal.h`

## src/journal/cat.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 54) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 131) `static int run(int argc, char *argv[])`
  - `printf` (function, line 36) `printf("%s [OPTIONS...] COMMAND ...\n" "\n%sExecute process with stdout/stderr connected to the journal.%s\n\n" " -h --help Show this help\n" " --version Show package version\n" " -t --identifier=STRI`
  - `assert` (function, line 76) `assert(argc >= 0);`
  - `version` (function, line 90) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 124) `default: assert_not_reached();`
  - `log_setup` (function, line 135) `log_setup();`
  - `TAKE_FD` (function, line 155) `TAKE_FD(outfd);`
  - `log_error_errno` (function, line 181) `return log_error_errno(r, "Failed to execute process: %m");`
  - `DEFINE_MAIN_FUNCTION` (function, line 184) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemd/sd-journal.h`

## src/journal/fuzz-journald-audit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 9) `fuzz_setup_logging();`
  - `dummy_manager_new` (function, line 11) `dummy_manager_new(&m, data, size);`
  - `process_audit_string` (function, line 13) `process_audit_string(m, 0, m->buffer, size);`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-audit.h`

## src/journal/fuzz-journald-kmsg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 12) `fuzz_setup_logging();`
  - `dummy_manager_new` (function, line 14) `dummy_manager_new(&m, data, size);`
  - `dev_kmsg_record` (function, line 16) `dev_kmsg_record(m, m->buffer, size);`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-kmsg.h`

## src/journal/fuzz-journald-native-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 12) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 19) `fuzz_setup_logging();`
  - `dummy_manager_new` (function, line 21) `dummy_manager_new(&m, NULL, 0);`
  - `assert_se` (function, line 25) `assert_se(sealed_fd >= 0);`
- Depends on: `src/basic/fd-util.h`, `src/basic/memfd-util.h`, `src/basic/process-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-native.h`

## src/journal/fuzz-journald-native.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 8) `fuzz_setup_logging();`
  - `fuzz_journald_processing_function` (function, line 9) `fuzz_journald_processing_function(data, size, manager_process_native_message);`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-native.h`

## src/journal/fuzz-journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 22) `fuzz_setup_logging();`
  - `assert_se` (function, line 24) `assert_se(socketpair(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0, stream_fds) >= 0);`
  - `dummy_manager_new` (function, line 26) `dummy_manager_new(&m, NULL, 0);`
- Depends on: `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-stream.h`, `src/systemd/sd-event.h`

## src/journal/fuzz-journald-syslog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 8) `fuzz_setup_logging();`
  - `fuzz_journald_processing_function` (function, line 9) `fuzz_journald_processing_function(data, size, manager_process_syslog_message);`
- Depends on: `src/fuzz/fuzz.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-syslog.h`

## src/journal/fuzz-journald-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dummy_manager_new` (function, line 9) `void dummy_manager_new(Manager **ret, const uint8_t *buffer, size_t size)`
  - `fuzz_journald_processing_function` (function, line 25) `void fuzz_journald_processing_function(
                const uint8_t *data,
                size...`
  - `assert` (function, line 12) `assert(ret);`
  - `ASSERT_OK` (function, line 14) `ASSERT_OK(manager_new(&m));`
  - `manager_merge_configs` (function, line 16) `manager_merge_configs(m);`
  - `f` (function, line 36) `f(m, m->buffer, size, /* ucred= */ NULL, /* tv= */ NULL, /* label= */ NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/journal/fuzz-journald-util.h`, `src/journal/journald-manager.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`

## src/journal/fuzz-journald-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `void` (function, line 5) `typedef void (*journal_process_t)( Manager *m, const char *buf, size_t raw_len, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `dummy_manager_new` (function, line 13) `void dummy_manager_new(Manager **ret, const uint8_t *buffer, size_t size);`
  - `fuzz_journald_processing_function` (function, line 15) `void fuzz_journald_processing_function( const uint8_t *data, size_t size, journal_process_t f);`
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
  - `action_setup_keys` (function, line 61) `int action_setup_keys(void)`
  - `assert` (function, line 41) `assert(seed);`
  - `fprintf` (function, line 53) `fprintf(f, "%02x", ((uint8_t*) seed)[i]);`
  - `memstream_finalize` (function, line 57) `return memstream_finalize(&m, ret, NULL);`
  - `log_error_errno` (function, line 100) `return log_error_errno(SYNTHETIC_ERRNO(EEXIST), "Sealing key file %s exists already. Use --force to recreate.", path);`
  - `puts` (function, line 175) `puts(key);`
  - `log_debug` (function, line 188) `log_debug("Specified --output=%s with --setup-keys, migrating to --output=json.", FLAGS_SET(arg_json_format_flags, SD_JSON_FORMAT_SSE) ? "json-sse" : "json-seq");`
  - `SD_JSON_BUILD_PAIR_ID128` (function, line 196) `SD_JSON_BUILD_PAIR_ID128("machine", machine), SD_JSON_BUILD_PAIR_STRING("hostname", hn), SD_JSON_BUILD_PAIR_STRING("path", path), SD_JSON_BUILD_PAIR_STRING("key", key));`
  - `fflush` (function, line 231) `fflush(stderr);`
  - `fputs` (function, line 234) `fputs(ansi_normal(), stderr);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/chattr-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/journal/journalctl-authenticate.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/fsprg.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/shared/hostname-setup.h`, `src/shared/qrcode-util.h`, `src/systemd/sd-json.h`

## src/journal/journalctl-authenticate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_setup_keys` (function, line 3) `int action_setup_keys(void);`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/journal/journalctl.c`

## src/journal/journalctl-catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `action_update_catalog` (function, line 12) `int action_update_catalog(void)`
  - `action_list_catalog` (function, line 33) `int action_list_catalog(char **items)`
  - `assert` (function, line 17) `assert(arg_action == ACTION_UPDATE_CATALOG);`
  - `pager_open` (function, line 45) `pager_open(arg_pager_flags);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/musl/stdlib.h`, `src/journal/journalctl-catalog.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/catalog.h`, `src/shared/pager.h`

## src/journal/journalctl-catalog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_update_catalog` (function, line 3) `int action_update_catalog(void);`
  - `action_list_catalog` (function, line 5) `int action_list_catalog(char **items);`
- Imported by: `src/journal/journalctl-catalog.c`, `src/journal/journalctl.c`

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
  - `assert` (function, line 28) `assert(j);`
  - `sd_journal_add_conjunction` (function, line 39) `return sd_journal_add_conjunction(j);`
  - `set_free_and_replace` (function, line 229) `return set_free_and_replace(j->exclude_syslog_identifiers, excludes);`
  - `streq` (function, line 330) `streq(subsys, "block") ? 'b' : 'c', DEVNUM_FORMAT_VAL(devnum));`
  - `add_match_boot_id` (function, line 340) `return add_match_boot_id(j, SD_ID128_NULL);`
  - `log_error_errno` (function, line 365) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "File is neither a device node nor executable: %s", p);`
  - `sd_journal_flush_matches` (function, line 423) `sd_journal_flush_matches(j);`
  - `log_debug` (function, line 471) `log_debug("Journal filter: %s", filter);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/fileio.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/include/override/sched.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/logs-show.h`, `src/systemd/sd-device.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_add_unit_matches` (function, line 5) `int journal_add_unit_matches( sd_journal *j, MatchUnitFlag flags, UnitNameMangle mangle_flags, char * const *system_units, uid_t uid, char * const *user_units);`
  - `add_filters` (function, line 13) `int add_filters(sd_journal *j, char **matches);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-filter.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-varlink-server.c`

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
  - `assert` (function, line 25) `assert(arg_action == ACTION_PRINT_HEADER);`
  - `journal_print_header` (function, line 31) `journal_print_header(j);`
  - `log_show_color` (function, line 45) `log_show_color(true);`
  - `log_full` (function, line 66) `log_full(arg_quiet ? LOG_DEBUG : LOG_INFO, "PASS: %s", f->path);`
  - `printf` (function, line 103) `printf("Archived and active journals take up %s in the file system.\n", FORMAT_BYTES(bytes));`
  - `SD_JOURNAL_FOREACH_FIELD` (function, line 240) `SD_JOURNAL_FOREACH_FIELD(j, field) printf("%s\n", field);`
  - `log_debug_errno` (function, line 310) `log_debug_errno(errno, "Failed to open directory %s, ignoring: %m", path);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/journal/journalctl-misc.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-verify.h`, `src/shared/format-table.h`, `src/shared/logs-show.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-misc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_print_header` (function, line 5) `int action_print_header(void);`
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
  - `assert` (function, line 43) `assert(c);`
  - `sd_varlink_flush_close_unref` (function, line 44) `sd_varlink_flush_close_unref(c->synchronize_varlink);`
  - `sd_event_unref` (function, line 46) `sd_event_unref(c->event);`
  - `sd_journal_close` (function, line 47) `sd_journal_close(c->journal);`
  - `log_error_errno` (function, line 257) `return log_error_errno(r, "Failed to get MESSAGE field: %m");`
  - `assert_se` (function, line 260) `assert_se(message = startswith(message, "MESSAGE="));`
  - `fflush` (function, line 314) `fflush(stdout);`
  - `sd_event_exit` (function, line 328) `return sd_event_exit(c->event, r);`
  - `log_warning` (function, line 384) `log_warning("Failed to synchronize on Journal, ignoring: %s", error_id);`
  - `log_warning_errno` (function, line 419) `log_warning_errno(r, "Failed to attach Varlink connection to event loop: %m");`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 434) `SD_JSON_BUILD_PAIR_BOOLEAN("offline", false));`
  - `printf` (function, line 561) `else printf("-- Journal begins at %s, ends at %s. --\n", format_timestamp_maybe_utc(start_buf, sizeof(start_buf), start), format_timestamp_maybe_utc(end_buf, sizeof(end_buf), end));`
  - `PROCESS_INOTIFY_INTERVAL` (macro, line 24) `#define PROCESS_INOTIFY_INTERVAL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-show.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

## src/journal/journalctl-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `action_show` (function, line 3) `int action_show(char **matches);`
- Imported by: `src/journal/journalctl-show.c`, `src/journal/journalctl.c`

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
  - `assert` (function, line 23) `assert(buf);`
  - `format_timestamp` (function, line 27) `return format_timestamp(buf, l, t);`
  - `journal_browse_prepare` (function, line 36) `journal_browse_prepare();`
  - `log_info` (function, line 82) `log_info("Specifying boot ID or boot offset has no effect, no persistent journal was found.");`
  - `log_debug` (function, line 119) `log_debug("Found boot %s for %s%+i", SD_ID128_TO_STRING(boot_id), sd_id128_is_null(arg_boot_id) ? "" : SD_ID128_TO_STRING(arg_boot_id), arg_boot_offset);`
  - `STRV_MAKE` (function, line 219) `STRV_MAKE(u), &s);`
  - `free_and_replace` (function, line 229) `free_and_replace(units[0], found);`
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
  - `SYSTEM_UNITS_FULL` (macro, line 13) `#define SYSTEM_UNITS_FULL`
  - `USER_UNITS` (macro, line 18) `#define USER_UNITS`
  - `USER_UNITS_FULL` (macro, line 23) `#define USER_UNITS_FULL`
- Depends on: `src/shared/logs-show.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink.c`

## src/journal/journalctl-varlink-server.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GetEntriesParameters` (struct, line 19)
  - `get_entries_parameters_done` (function, line 27) `static void get_entries_parameters_done(GetEntriesParameters *p)`
  - `vl_method_get_entries` (function, line 34) `int vl_method_get_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `assert` (function, line 29) `assert(p);`
  - `sd_varlink_get_peer_uid` (function, line 65) `* do not need to do extra sd_varlink_get_peer_uid() or policykit checks here */ r = sd_journal_open_namespace(&j, p.namespace, SD_JOURNAL_LOCAL_ONLY | SD_JOURNAL_ASSUME_IMMUTABLE);`
- Depends on: `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/journal/journalctl-filter.h`, `src/journal/journalctl-varlink-server.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl-varlink-server.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_method_get_entries` (function, line 5) `int vl_method_get_entries(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t flags, void *userdata);`
- Depends on: `src/systemd/sd-varlink.h`
- Imported by: `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl.c`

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
  - `assert` (function, line 23) `assert(ret);`
  - `varlink_call_and_log` (function, line 60) `return varlink_call_and_log(link, "io.systemd.Journal.FlushToVar", /* parameters= */ NULL, /* ret_parameters= */ NULL);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/journal/journalctl-util.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_connect_journal` (function, line 5) `int varlink_connect_journal(sd_varlink **ret);`
  - `action_flush_to_var` (function, line 7) `int action_flush_to_var(void);`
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
  - `parse_id_descriptor` (function, line 139) `static int parse_id_descriptor(const char *x, sd_id128_t *ret_id, int *ret_offset)`
  - `parse_lines` (function, line 180) `static int parse_lines(const char *arg, bool graceful)`
  - `help_facilities` (function, line 215) `static int help_facilities(void)`
  - `help` (function, line 230) `static int help(void)`
  - `vl_server` (function, line 334) `static int vl_server(void)`
  - `parse_argv` (function, line 357) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1151) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 118) `STATIC_DESTRUCTOR_REGISTER(arg_cursor, freep);`
  - `assert` (function, line 143) `assert(x);`
  - `log_error_errno` (function, line 201) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Failed to parse --lines='%s'.", arg);`
  - `puts` (function, line 225) `puts(t);`
  - `pager_open` (function, line 234) `pager_open(arg_pager_flags);`
  - `printf` (function, line 240) `printf("%1$s [OPTIONS...] [MATCHES...]\n\n" "%5$sQuery the journal.%6$s\n\n" "%3$sSource Options:%4$s\n" " --system Show the system journal\n" " --user Show the user journal for the current user\n" " `
  - `assert_not_reached` (function, line 513) `default: assert_not_reached();`
  - `version` (function, line 530) `case ARG_VERSION: return version();`
  - `erase_and_free` (function, line 788) `case ARG_VERIFY_KEY: erase_and_free(arg_verify_key);`
  - `memset` (function, line 797) `memset(optarg, 'x', strlen(optarg));`
  - `log_debug` (function, line 1023) `log_debug("/var/log/journal/ is on root file system, not relinquishing access to /var.");`
  - `setlocale` (function, line 1157) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1159) `log_setup();`
  - `action_show` (function, line 1196) `case ACTION_SHOW: return action_show(args);`
  - `id128_print_new` (function, line 1199) `case ACTION_NEW_ID128: return id128_print_new(ID128_PRINT_PRETTY);`
  - `action_setup_keys` (function, line 1202) `case ACTION_SETUP_KEYS: return action_setup_keys();`
  - `action_list_catalog` (function, line 1205) `case ACTION_LIST_CATALOG: case ACTION_DUMP_CATALOG: return action_list_catalog(args);`
  - `action_update_catalog` (function, line 1209) `case ACTION_UPDATE_CATALOG: return action_update_catalog();`
  - `action_print_header` (function, line 1212) `case ACTION_PRINT_HEADER: return action_print_header();`
  - `action_verify` (function, line 1215) `case ACTION_VERIFY: return action_verify();`
  - `action_disk_usage` (function, line 1218) `case ACTION_DISK_USAGE: return action_disk_usage();`
  - `action_list_boots` (function, line 1221) `case ACTION_LIST_BOOTS: return action_list_boots();`
  - `action_list_fields` (function, line 1224) `case ACTION_LIST_FIELDS: return action_list_fields();`
  - `action_list_field_names` (function, line 1227) `case ACTION_LIST_FIELD_NAMES: return action_list_field_names();`
  - `action_list_invocations` (function, line 1230) `case ACTION_LIST_INVOCATIONS: return action_list_invocations();`
  - `action_list_namespaces` (function, line 1233) `case ACTION_LIST_NAMESPACES: return action_list_namespaces();`
  - `action_flush_to_var` (function, line 1236) `case ACTION_FLUSH: return action_flush_to_var();`
  - `action_relinquish_var` (function, line 1239) `case ACTION_RELINQUISH_VAR: return action_relinquish_var();`
  - `action_sync` (function, line 1242) `case ACTION_SYNC: return action_sync();`
  - `action_rotate` (function, line 1245) `case ACTION_ROTATE: return action_rotate();`
  - `action_vacuum` (function, line 1248) `case ACTION_VACUUM: return action_vacuum();`
  - `action_rotate_and_vacuum` (function, line 1251) `case ACTION_ROTATE_AND_VACUUM: return action_rotate_and_vacuum();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1259) `DEFINE_MAIN_FUNCTION(run);`
  - `DEFAULT_FSS_INTERVAL_USEC` (macro, line 43) `#define DEFAULT_FSS_INTERVAL_USEC`
- Depends on: `src/basic/extract-word.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/static-destruct.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/journal/journalctl-authenticate.h`, `src/journal/journalctl-catalog.h`, `src/journal/journalctl-misc.h`, `src/journal/journalctl-show.h`, `src/journal/journalctl-varlink-server.h`, `src/journal/journalctl-varlink.h`, `src/journal/journalctl.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/dissect-image.h`, `src/shared/id128-print.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pcre2-util.h`, `src/shared/pretty-print.h`, `src/shared/varlink-io.systemd.JournalAccess.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-varlink.h`

## src/journal/journalctl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalctlAction` (enum, line 7)
  - `arg_lines_needs_seek_end` (function, line 93) `static inline bool arg_lines_needs_seek_end(void)`
  - `arg_action` (variable, line 29) `extern JournalctlAction arg_action;`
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
  - `int` (function, line 25) `int (*map)(const char *field, const char **p, struct iovec *iovec, size_t *n);`
  - `assert` (function, line 37) `assert(field);`
  - `memcpy` (function, line 47) `memcpy(c, field, l);`
  - `strcpy` (function, line 195) `strcpy(t, "=");`
  - `log_debug` (function, line 274) `log_debug( "More fields in audit message than audit field limit (%i), skipping remaining fields", N_IOVEC_AUDIT_FIELDS);`
  - `xsprintf` (function, line 381) `xsprintf(type_field, "_AUDIT_TYPE=%i", type);`
  - `assert_cc` (function, line 387) `assert_cc(4 == LOG_FAC(LOG_AUTH));`
  - `manager_dispatch_message` (function, line 407) `manager_dispatch_message(m, iovec, n, ELEMENTSOF(iovec), NULL, TIMEVAL_STORE((usec_t) seconds * USEC_PER_SEC + (usec_t) msec * USEC_PER_MSEC), LOG_NOTICE, 0);`
  - `free` (function, line 415) `free(iovec[z].iov_base);`
  - `log_ratelimit_error` (function, line 450) `log_ratelimit_error(JOURNAL_LOG_RATELIMIT, "Audit netlink message truncated.");`
  - `log_warning_errno` (function, line 537) `else log_warning_errno(errno, "Failed to create audit socket, ignoring: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/linux/audit.h`, `src/journal/journald-audit.h`, `src/journal/journald-manager.h`, `src/libsystemd/sd-journal/audit-type.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/systemd/sd-event.h`

## src/journal/journald-audit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_process_audit_message` (function, line 7) `void manager_process_audit_message(Manager *m, const void *buffer, size_t buffer_size, const struct ucred *ucred, const union sockaddr_union *sa, socklen_t salen);`
  - `process_audit_string` (function, line 9) `void process_audit_string(Manager *m, int type, const char *data, size_t size);`
  - `manager_open_audit` (function, line 11) `int manager_open_audit(Manager *m);`
  - `manager_reset_kernel_audit` (function, line 13) `void manager_reset_kernel_audit(Manager *m, AuditSetMode old_set_audit);`
- Depends on: `src/include/override/sys/socket.h`, `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-audit.c`, `src/journal/journald-audit.c`, `src/journal/journald-config.c`, `src/journal/journald-manager.c`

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
  - `assert` (function, line 17) `assert(c);`
  - `set_free_and_replace` (function, line 18) `set_free_and_replace(c->log_filter_allowed_patterns, allow_list);`
  - `set_isempty` (function, line 119) `return set_isempty(c->log_filter_allowed_patterns);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/strv.h`, `src/journal/journald-client.h`, `src/journal/journald-context.h`, `src/shared/pcre2-util.h`

## src/journal/journald-client.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `client_context_read_log_filter_patterns` (function, line 5) `int client_context_read_log_filter_patterns(ClientContext *c, const char *cgroup);`
  - `client_context_check_keep_log` (function, line 7) `int client_context_check_keep_log(ClientContext *c, const char *message, size_t len);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-client.c`, `src/journal/journald-context.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`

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
  - `assert` (function, line 34) `assert(c);`
  - `free` (function, line 35) `free(c->tty_path);`
  - `journal_reset_metrics` (function, line 65) `journal_reset_metrics(&c->system_storage_metrics);`
  - `MERGE_NON_NEGATIVE` (function, line 119) `MERGE_NON_NEGATIVE(storage, JOURNAL_STORAGE_DEFAULT_VAL);`
  - `MERGE_NON_ZERO` (function, line 133) `MERGE_NON_ZERO(sync_interval_usec, DEFAULT_SYNC_INTERVAL_USEC);`
  - `log_debug` (function, line 169) `log_debug("Setting both rate limit interval and burst from %s/%u to 0/0", FORMAT_TIMESPAN(m->config.ratelimit_interval, USEC_PER_SEC), m->config.ratelimit_burst);`
  - `log_warning` (function, line 289) `log_warning("Unknown journald kernel command line option \"%s\". Ignoring.", key);`
  - `_cleanup_` (function, line 375) `_cleanup_(journal_config_done) JournalConfig old = TAKE_STRUCT(m->config);`
  - `manager_reset_kernel_audit` (function, line 381) `manager_reset_kernel_audit(m, old.set_audit);`
  - `manager_reload_forward_socket` (function, line 382) `manager_reload_forward_socket(m, &old.forward_to_socket);`
  - `manager_refresh_client_contexts_on_reload` (function, line 383) `manager_refresh_client_contexts_on_reload(m, old.ratelimit_interval, old.ratelimit_burst);`
  - `manager_reopen_journals` (function, line 384) `manager_reopen_journals(m, &old);`
  - `log_info` (function, line 385) `log_info("Config file reloaded.");`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 398) `DEFINE_STRING_TABLE_LOOKUP(storage, Storage);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 416) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(audit_set_mode, AuditSetMode, AUDIT_YES);`
  - `log_syntax` (function, line 451) `log_syntax(unit, LOG_WARNING, filename, line, 0, "LineMax= too small, clamping to 79: %s", rvalue);`
  - `DEFAULT_SYNC_INTERVAL_USEC` (macro, line 23) `#define DEFAULT_SYNC_INTERVAL_USEC`
  - `DEFAULT_RATE_LIMIT_INTERVAL` (macro, line 25) `#define DEFAULT_RATE_LIMIT_INTERVAL`
  - `DEFAULT_RATE_LIMIT_BURST` (macro, line 26) `#define DEFAULT_RATE_LIMIT_BURST`
  - `DEFAULT_MAX_FILE_USEC` (macro, line 27) `#define DEFAULT_MAX_FILE_USEC`
  - `DEFAULT_LINE_MAX` (macro, line 31) `#define DEFAULT_LINE_MAX`
  - `MERGE_NON_NEGATIVE` (macro, line 98) `#define MERGE_NON_NEGATIVE(name, default_value)`
  - `MERGE_NON_ZERO` (macro, line 105) `#define MERGE_NON_ZERO(name, default_value)`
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
  - `journal_config_done` (function, line 92) `void journal_config_done(JournalConfig *c);`
  - `journal_config_set_defaults` (function, line 94) `void journal_config_set_defaults(JournalConfig *c);`
  - `manager_merge_configs` (function, line 95) `void manager_merge_configs(Manager *m);`
  - `manager_load_config` (function, line 96) `void manager_load_config(Manager *m);`
  - `manager_dispatch_reload_signal` (function, line 97) `int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata);`
  - `journald_gperf_lookup` (function, line 100) `const struct ConfigPerfItem* journald_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 101) `DECLARE_STRING_TABLE_LOOKUP(storage, Storage);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 105) `CONFIG_PARSER_PROTOTYPE(config_parse_storage);`
- Depends on: `src/basic/socket-util.h`, `src/journal/journald-forward.h`, `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal/journald-config.c`, `src/journal/journald-manager.c`, `src/journal/journald-manager.h`, `src/journal/test-journald-config.c`, `src/journal/test-journald-tables.c`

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
  - `assert` (function, line 51) `assert(m);`
  - `assert_se` (function, line 60) `assert_se(clock_gettime(CLOCK_MONOTONIC, &ts) == 0);`
  - `xsprintf` (function, line 61) `xsprintf(tbuf, "[%5"PRI_TIME".%06"PRI_NSEC"] ", ts.tv_sec, (nsec_t)ts.tv_nsec / 1000);`
  - `get_log_colors` (function, line 85) `get_log_colors(LOG_PRI(priority), &color_on, &color_off, NULL);`
  - `log_debug_errno` (function, line 103) `log_debug_errno(fd, "Failed to open %s for logging: %m", tty);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/socket.h`, `src/journal/journald-console.h`, `src/journal/journald-manager.h`

## src/journal/journald-console.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_console` (function, line 5) `void manager_forward_console(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-console.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`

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
  - `log_warning_errno` (function, line 86) `log_warning_errno(r, "Cannot query /proc/meminfo for MemTotal: %m");`
  - `CMP` (function, line 108) `return CMP(x->pid, y->pid);`
  - `assert` (function, line 115) `assert(m);`
  - `assert_se` (function, line 203) `assert_se(hashmap_remove(m->client_contexts, PID_TO_PTR(c->pid)) == c);`
  - `mfree` (function, line 210) `return mfree(c);`
  - `free_and_replace` (function, line 306) `free_and_replace(c->cgroup, t);`
  - `sd_id128_from_string` (function, line 360) `return sd_id128_from_string(value, &c->invocation_id);`
  - `free` (function, line 466) `free(c->extra_fields_iovec);`
  - `prioq_reshuffle` (function, line 557) `prioq_reshuffle(m->client_contexts_lru, c, &c->lru_index);`
  - `HASHMAP_FOREACH` (function, line 629) `HASHMAP_FOREACH(c, m->client_contexts) client_context_refresh_on_reload(m, c);`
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
  - `client_context_extra_fields_n_iovec` (function, line 89) `static inline size_t client_context_extra_fields_n_iovec(const ClientContext *c)`
  - `client_context_test_priority` (function, line 93) `static inline bool client_context_test_priority(const ClientContext *c, int priority)`
  - `client_context_get` (function, line 58) `int client_context_get( Manager *m, pid_t pid, const struct ucred *ucred, const char *label, const char *unit_id, ClientContext **ret);`
  - `client_context_acquire` (function, line 66) `int client_context_acquire( Manager *m, pid_t pid, const struct ucred *ucred, const char *label, const char *unit_id, ClientContext **ret);`
  - `client_context_release` (function, line 74) `ClientContext* client_context_release(Manager *m, ClientContext *c);`
  - `client_context_maybe_refresh` (function, line 76) `void client_context_maybe_refresh( Manager *m, ClientContext *c, const struct ucred *ucred, const char *label, const char *unit_id, usec_t timestamp);`
  - `manager_refresh_client_contexts_on_reload` (function, line 84) `void manager_refresh_client_contexts_on_reload(Manager *m, usec_t old_interval, unsigned old_burst);`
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
  - `assert` (function, line 43) `assert(m);`
  - `xsprintf` (function, line 60) `xsprintf(header_priority, "<%i>", priority);`
  - `streq` (function, line 93) `streq(identifier, program_invocation_short_name);`
  - `log_set_max_level` (function, line 295) `log_set_max_level(LOG_NULL);`
  - `manager_dispatch_message` (function, line 312) `manager_dispatch_message(m, iovec, n, ELEMENTSOF(iovec), c, NULL, priority, 0);`
  - `sync_req_revalidate_by_timestamp` (function, line 319) `sync_req_revalidate_by_timestamp(m);`
  - `free` (function, line 323) `free(iovec[j].iov_base);`
  - `log_ratelimit_error_errno` (function, line 340) `return log_ratelimit_error_errno(errno, JOURNAL_LOG_RATELIMIT, "Failed to read from /dev/kmsg: %m");`
  - `log_debug` (function, line 358) `log_debug("Flushing /dev/kmsg...");`
  - `log_full_errno` (function, line 397) `log_full_errno(errno == ENOENT ? LOG_DEBUG : LOG_WARNING, errno, "Failed to open /dev/kmsg for %s access, ignoring: %m", accmode_to_string(mode));`
  - `manager_unmap_seqnum_file` (function, line 442) `manager_unmap_seqnum_file(m->kernel_seqnum, sizeof(*m->kernel_seqnum));`
  - `manager_unlink_seqnum_file` (function, line 450) `return manager_unlink_seqnum_file(m, "kernel-seqnum");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/socket.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/systemd/sd-device.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/journal/journald-kmsg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_dev_kmsg` (function, line 5) `int manager_open_dev_kmsg(Manager *m);`
  - `manager_flush_dev_kmsg` (function, line 7) `int manager_flush_dev_kmsg(Manager *m);`
  - `manager_reopen_dev_kmsg` (function, line 8) `int manager_reopen_dev_kmsg(Manager *m, bool old_read_kmsg);`
  - `manager_forward_kmsg` (function, line 9) `void manager_forward_kmsg(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
  - `manager_open_kernel_seqnum` (function, line 11) `int manager_open_kernel_seqnum(Manager *m);`
  - `manager_close_kernel_seqnum` (function, line 13) `void manager_close_kernel_seqnum(Manager *m);`
  - `dev_kmsg_record` (function, line 14) `void dev_kmsg_record(Manager *m, char *p, size_t l);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-kmsg.c`, `src/journal/journald-config.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald.c`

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
  - `assert` (function, line 99) `assert(m);`
  - `log_debug_errno` (function, line 124) `log_debug_errno(errno, "Failed to stat %s/%s, ignoring: %m", path, de->d_name);`
  - `zero` (function, line 138) `zero(*space);`
  - `manager_driver_message` (function, line 220) `manager_driver_message(m, 0, LOG_MESSAGE_ID(SD_MESSAGE_JOURNAL_USAGE_STR), LOG_MESSAGE("%s (%s) is %s, max %s, %s free.", storage->name, storage->path, FORMAT_BYTES(storage->space.vfs_used), FORMAT_BY`
  - `set_clear` (function, line 286) `set_clear(m->deferred_closes);`
  - `rotate` (function, line 394) `* system journal rotate (ENOSPC) for which the runtime journal was reopened. * * Perform an implicit flush to var, leaving the runtime journal closed, now that the system * journal is back. */ if (!fl`
  - `assert_se` (function, line 476) `assert_se(first = ordered_hashmap_steal_first(m->user_journals));`
  - `system_journal_open` (function, line 510) `* * system_journal_open() is a noop if the journals are already open, so we can just call it here to * recover from failed rotates (or anything else that's left the journals as NULL). * * Fixes https:`
  - `log_warning_errno` (function, line 537) `log_warning_errno(r, "Failed to open user journal file, falling back to system journal: %m");`
  - `log_debug` (function, line 558) `log_debug("Rotating journal file %s.", (*f)->path);`
  - `log_ratelimit_error_errno` (function, line 566) `else return log_ratelimit_error_errno(r, JOURNAL_LOG_RATELIMIT, "Failed to create new %s journal: %m", name);`
  - `journal_file_offline_close` (function, line 603) `journal_file_offline_close(f);`
  - `log_ratelimit_full_errno` (function, line 657) `log_ratelimit_full_errno(IN_SET(errno, ELOOP, ENOENT) ? LOG_DEBUG : LOG_WARNING, errno, JOURNAL_LOG_RATELIMIT, "Failed to open journal file '%s' for rotation: %m", full);`
  - `log_ratelimit_warning_errno` (function, line 679) `log_ratelimit_warning_errno(r, JOURNAL_LOG_RATELIMIT, "Failed to read journal file %s for rotation, trying to move it out of the way: %m", full);`
  - `TAKE_FD` (function, line 693) `TAKE_FD(fd);`
  - `journal_file_write_final_tag` (function, line 695) `journal_file_write_final_tag(f);`
  - `journal_file_initiate_close` (function, line 700) `journal_file_initiate_close(TAKE_PTR(f), m->deferred_closes);`
  - `sd_id128_to_string` (function, line 832) `sd_id128_to_string(id, stpcpy(m->machine_id_field, "_MACHINE_ID="));`
  - `free_and_replace` (function, line 862) `free_and_replace(m->hostname_field, x);`
  - `log_ratelimit_info_errno` (function, line 889) `log_ratelimit_info_errno(r, JOURNAL_LOG_RATELIMIT, "%s: Journal file from other machine, rotating.", f->path);`
  - `log_ratelimit_info` (function, line 959) `log_ratelimit_info(JOURNAL_LOG_RATELIMIT, "Time jumped backwards, rotating.");`
  - `log_ratelimit_warning` (function, line 972) `log_ratelimit_warning(JOURNAL_LOG_RATELIMIT, "Suppressing rotation, as we already rotated immediately before write attempt. Giving up.");`
  - `sprintf` (function, line 1043) `sprintf(k, field "=" format, value);`
  - `IOVEC_ADD_NUMERIC_FIELD` (function, line 1084) `IOVEC_ADD_NUMERIC_FIELD(iovec, n, c->pid, pid_t, pid_is_valid, PID_FMT, "_PID");`
  - `IOVEC_ADD_STRING_FIELD` (function, line 1087) `IOVEC_ADD_STRING_FIELD(iovec, n, c->comm, "_COMM");`
  - `IOVEC_ADD_ID128_FIELD` (function, line 1108) `IOVEC_ADD_ID128_FIELD(iovec, n, c->invocation_id, "_SYSTEMD_INVOCATION_ID");`
  - `memcpy` (function, line 1112) `memcpy(iovec + n, c->extra_fields_iovec, c->extra_fields_n_iovec * sizeof(struct iovec));`
  - `xsprintf` (function, line 1150) `xsprintf(source_time, "_SOURCE_REALTIME_TIMESTAMP=" USEC_FMT, timeval_load(tv));`
  - `event_dual_timestamp_now` (function, line 1189) `event_dual_timestamp_now(m->event, &ts);`
  - `assert_cc` (function, line 1207) `assert_cc(3 == LOG_FAC(LOG_DAEMON));`
  - `va_start` (function, line 1217) `va_start(ap, format);`
  - `va_end` (function, line 1223) `va_end(ap);`
  - `LOG_PRI` (function, line 1278) `LOG_PRI(priority), available);`
  - `sd_journal_set_data_threshold` (function, line 1337) `sd_journal_set_data_threshold(j, 0);`
  - `log_ratelimit_notice` (function, line 1376) `log_ratelimit_notice(JOURNAL_LOG_RATELIMIT, "Didn't flush runtime journal since rotation of system journal wasn't successful.");`
  - `sd_journal_close` (function, line 1407) `sd_journal_close(j);`
  - `ordered_hashmap_clear` (function, line 1465) `ordered_hashmap_clear(m->user_journals);`
  - `ALIGN` (function, line 1527) `ALIGN(sizeof(struct nlmsghdr)) + ALIGN((size_t) MAX_AUDIT_MESSAGE_LENGTH)) + 1);`
  - `close_many` (function, line 1607) `close_many(fds, n_fds);`
  - `log_warning` (function, line 1634) `log_warning("Received SIGUSR1 with unexpected .si_code %i, ignoring.", si->ssi_code);`
  - `log_info` (function, line 1642) `log_info("Received SIGUSR1 signal from PID %u, as request to flush runtime journal.", si->ssi_pid);`
  - `log_received_signal` (function, line 1690) `log_received_signal(LOG_INFO, si);`
  - `processed` (function, line 1699) `* sources: one low priority idle one that will issue the exit once everything else is processed (and * which is hopefully the regular, clean codepath);`
  - `log_error_errno` (function, line 1713) `log_error_errno(r, "Failed to allocate exit idle event handler: %m");`
  - `sd_event_exit` (function, line 1759) `fail: sd_event_exit(m->event, 0);`
  - `stdout_stream_send_notify` (function, line 1973) `stdout_stream_send_notify(m->stdout_streams_notify_queue);`
  - `sd_notify` (function, line 2020) `* sd_notify(), since that's synchronous, and we might end up blocking on it. Specifically: given * that PID 1 might block on dbus-daemon during IPC, and dbus-daemon is logging to us, and might * hence`
  - `client_context_flush_regular` (function, line 2229) `client_context_flush_regular(m);`
  - `sd_event_trim_memory` (function, line 2240) `sd_event_trim_memory();`
  - `volatile` (function, line 2272) `* But only when volatile (or no) storage is requested. If auto or persistent storage is requested, * we may need to flush the runtime journal to the persistent storage, it will done through * manager_`
  - `journal_config_set_defaults` (function, line 2325) `journal_config_set_defaults(&m->config_by_conf);`
  - `client_context_acquire_default` (function, line 2525) `client_context_acquire_default(m);`
  - `free` (function, line 2555) `free(m->namespace);`
  - `set_free` (function, line 2558) `set_free(m->deferred_closes);`
  - `client_context_flush_all` (function, line 2563) `client_context_flush_all(m);`
  - `ordered_hashmap_free` (function, line 2568) `ordered_hashmap_free(m->user_journals);`
  - `sd_varlink_server_unref` (function, line 2570) `sd_varlink_server_unref(m->varlink_server);`
  - `sd_event_source_unref` (function, line 2572) `sd_event_source_unref(m->syslog_event_source);`
  - `sd_event_unref` (function, line 2588) `sd_event_unref(m->event);`
  - `safe_close` (function, line 2589) `safe_close(m->syslog_fd);`
  - `manager_close_kernel_seqnum` (function, line 2602) `manager_close_kernel_seqnum(m);`
  - `mmap_cache_unref` (function, line 2610) `mmap_cache_unref(m->mmap);`
  - `prioq_free` (function, line 2616) `prioq_free(m->sync_req_realtime_prioq);`
  - `journal_config_done` (function, line 2621) `journal_config_done(&m->config);`
  - `mfree` (function, line 2626) `return mfree(m);`
  - `USER_JOURNALS_MAX` (macro, line 69) `#define USER_JOURNALS_MAX`
  - `DEFAULT_KMSG_OWN_INTERVAL` (macro, line 71) `#define DEFAULT_KMSG_OWN_INTERVAL`
  - `DEFAULT_KMSG_OWN_BURST` (macro, line 73) `#define DEFAULT_KMSG_OWN_BURST`
  - `RECHECK_SPACE_USEC` (macro, line 74) `#define RECHECK_SPACE_USEC`
  - `NOTIFY_SNDBUF_SIZE` (macro, line 76) `#define NOTIFY_SNDBUF_SIZE`
  - `POST_CHANGE_TIMER_INTERVAL_USEC` (macro, line 80) `#define POST_CHANGE_TIMER_INTERVAL_USEC`
  - `DEFERRED_CLOSES_MAX` (macro, line 81) `#define DEFERRED_CLOSES_MAX`
  - `IDLE_TIMEOUT_USEC` (macro, line 83) `#define IDLE_TIMEOUT_USEC`
  - `FAILED_TO_WRITE_ENTRY_RATELIMIT` (macro, line 85) `#define FAILED_TO_WRITE_ENTRY_RATELIMIT`
  - `IOVEC_ADD_NUMERIC_FIELD` (macro, line 1038) `#define IOVEC_ADD_NUMERIC_FIELD(iovec, n, value, type, isset, format, field)`
  - `IOVEC_ADD_STRING_FIELD` (macro, line 1046) `#define IOVEC_ADD_STRING_FIELD(iovec, n, value, field)`
  - `IOVEC_ADD_ID128_FIELD` (macro, line 1053) `#define IOVEC_ADD_ID128_FIELD(iovec, n, value, field)`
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
  - `LIST_HEAD` (function, line 88) `LIST_HEAD(StdoutStream, stdout_streams);`
  - `manager_dispatch_message` (function, line 169) `void manager_dispatch_message(Manager *m, struct iovec *iovec, size_t n, size_t mm, ClientContext *c, const struct timeval *tv, int priority, pid_t object_pid);`
  - `manager_new` (function, line 173) `int manager_new(Manager **ret);`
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
  - `manager_start_or_stop_idle_timer` (function, line 189) `int manager_start_or_stop_idle_timer(Manager *m);`
  - `manager_reopen_journals` (function, line 191) `void manager_reopen_journals(Manager *m, const JournalConfig *old);`
  - `manager_map_seqnum_file` (function, line 192) `int manager_map_seqnum_file(Manager *m, const char *fname, size_t size, void **ret);`
  - `manager_unmap_seqnum_file` (function, line 194) `void manager_unmap_seqnum_file(void *p, size_t size);`
  - `manager_unlink_seqnum_file` (function, line 195) `int manager_unlink_seqnum_file(Manager *m, const char *fname);`
  - `MANAGER_MACHINE_ID` (macro, line 149) `#define MANAGER_MACHINE_ID(s)`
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
  - `memcpy` (function, line 87) `memcpy(buf, p + STRLEN("OBJECT_PID="), l - STRLEN("OBJECT_PID="));`
  - `log_debug` (function, line 125) `log_debug("Received message with trailing noise, ignoring.");`
  - `log_oom` (function, line 219) `log_oom();`
  - `free` (function, line 238) `free(k);`
  - `manager_dispatch_message` (function, line 282) `manager_dispatch_message(m, iovec, n, MALLOC_ELEMENTSOF(iovec), context, tv, priority, object_pid);`
  - `assert` (function, line 312) `assert(m);`
  - `assert_se` (function, line 460) `assert_se(munmap(p, ps) >= 0);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-native.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-importer.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`

## src/journal/journald-native.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_process_native_message` (function, line 5) `void manager_process_native_message( Manager *m, const char *buffer, size_t buffer_size, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_process_native_file` (function, line 13) `int manager_process_native_file( Manager *m, int fd, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_open_native_socket` (function, line 20) `int manager_open_native_socket(Manager *m, const char *native_socket);`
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
  - `free` (function, line 50) `free(g->id);`
  - `mfree` (function, line 52) `return mfree(g);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 54) `DEFINE_TRIVIAL_CLEANUP_FUNC(JournalRateLimitGroup*, journal_ratelimit_group_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 56) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( journal_ratelimit_group_hash_ops, char, string_hash_func, string_compare_func, JournalRateLimitGroup, journal_ratelimit_group_free);`
  - `assert` (function, line 66) `assert(g);`
  - `POOLS_MAX` (macro, line 10) `#define POOLS_MAX`
  - `GROUPS_MAX` (macro, line 12) `#define GROUPS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/journal/journald-rate-limit.h`

## src/journal/journald-rate-limit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_ratelimit_test` (function, line 5) `int journal_ratelimit_test( OrderedHashmap **groups_by_id, const char *id, usec_t rl_interval, unsigned rl_burst, int priority, uint64_t available);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-manager.c`, `src/journal/journald-rate-limit.c`, `src/journal/test-journald-rate-limit.c`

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
  - `assert` (function, line 22) `assert(m);`
  - `log_debug` (function, line 48) `log_debug("Successfully connected to remote address for forwarding.");`
  - `xsprintf` (function, line 149) `xsprintf(realtime_buf, "__REALTIME_TIMESTAMP="USEC_FMT"\n", ts->realtime);`
  - `log_debug_errno` (function, line 157) `log_debug_errno(errno, "Failed to forward log message over socket: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/basic/stdio-util.h`, `src/basic/time-util.h`, `src/include/musl/string.h`, `src/include/override/sys/socket.h`, `src/journal/journald-manager.h`, `src/journal/journald-socket.h`

## src/journal/journald-socket.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_socket` (function, line 5) `int manager_forward_socket(Manager *m, const struct iovec *iovec, size_t n, const dual_timestamp *ts, int priority);`
  - `manager_reload_forward_socket` (function, line 7) `void manager_reload_forward_socket(Manager *m, const SocketAddress *old);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-config.c`, `src/journal/journald-manager.c`, `src/journal/journald-socket.c`

## src/journal/journald-stream.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LineBreak` (enum, line 52)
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
  - `assert` (function, line 72) `assert(s->manager->n_stdout_streams > 0);`
  - `LIST_REMOVE` (function, line 75) `LIST_REMOVE(stdout_stream, s->manager->stdout_streams, s);`
  - `sd_event_source_disable_unref` (function, line 80) `sd_event_source_disable_unref(s->event_source);`
  - `safe_close` (function, line 82) `safe_close(s->fd);`
  - `free` (function, line 83) `free(s->label);`
  - `mfree` (function, line 88) `return mfree(s);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 91) `DEFINE_TRIVIAL_CLEANUP_FUNC(StdoutStream*, stdout_stream_free);`
  - `stream_sync_req_free` (function, line 104) `stream_sync_req_free(TAKE_PTR(ssr));`
  - `sync_req_revalidate` (function, line 105) `sync_req_revalidate(TAKE_PTR(req));`
  - `fprintf` (function, line 142) `fprintf(f, "# This is private data. Do not parse\n" "PRIORITY=%i\n" "LEVEL_PREFIX=%i\n" "FORWARD_TO_SYSLOG=%i\n" "FORWARD_TO_KMSG=%i\n" "FORWARD_TO_CONSOLE=%i\n" "STREAM_ID=%s\n", s->priority, s->leve`
  - `LIST_PREPEND` (function, line 193) `LIST_PREPEND(stdout_stream_notify_queue, s->manager->stdout_streams_notify_queue, s);`
  - `log_ratelimit_error_errno` (function, line 207) `return log_ratelimit_error_errno(r, JOURNAL_LOG_RATELIMIT, "Failed to save stream data %s: %m", s->state_file);`
  - `xsprintf` (function, line 276) `xsprintf(syslog_facility, "SYSLOG_FACILITY=%i", LOG_FAC(priority));`
  - `manager_dispatch_message` (function, line 304) `manager_dispatch_message(s->manager, iovec, n, m, s->context, NULL, priority, 0);`
  - `assert_not_reached` (function, line 423) `assert_not_reached();`
  - `log_error` (function, line 543) `log_error("Got invalid event from epoll for stdout stream: %"PRIx32, revents);`
  - `log_oom` (function, line 551) `log_oom();`
  - `log_ratelimit_warning_errno` (function, line 568) `log_ratelimit_warning_errno(errno, JOURNAL_LOG_RATELIMIT, "Failed to read from stream: %m");`
  - `cmsg_close_all` (function, line 572) `cmsg_close_all(&msghdr);`
  - `memmove` (function, line 609) `memmove(s->buffer, p + consumed, s->length);`
  - `LIST_FOREACH` (function, line 610) `LIST_FOREACH(by_stdout_stream, ssr, s->stream_sync_reqs) /* NB: this might invalidate the stdout stream! */ stream_sync_req_advance_revalidate(ssr, consumed);`
  - `TAKE_PTR` (function, line 676) `TAKE_PTR(stream);`
  - `manager_driver_message` (function, line 709) `manager_driver_message(m, u.pid, LOG_MESSAGE("Too many stdout streams, refusing connection."));`
  - `manager_notify_stream` (function, line 711) `manager_notify_stream(m, /* stream= */ NULL);`
  - `TAKE_FD` (function, line 722) `TAKE_FD(fd);`
  - `log_warning_errno` (function, line 840) `return log_warning_errno(errno, "Failed to enumerate %s: %m", path);`
  - `log_debug` (function, line 866) `log_debug("Cannot restore stream file %s", de->d_name);`
  - `fdset_remove` (function, line 871) `fdset_remove(fds, fd);`
  - `log_error_errno` (function, line 880) `fail: return log_error_errno(errno, "Failed to read streams directory: %m");`
  - `memcpy` (function, line 964) `memcpy(CMSG_DATA(cmsg), &s->fd, sizeof(int));`
  - `STDOUT_STREAMS_MAX` (macro, line 40) `#define STDOUT_STREAMS_MAX`
  - `STDOUT_STREAM_SETUP_PROTOCOL_LINE_MAX` (macro, line 47) `#define STDOUT_STREAM_SETUP_PROTOCOL_LINE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/tmpfile-util.h`, `src/basic/unit-name.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/fdset.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`

## src/journal/journald-stream.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StdoutStream` (struct, line 22)
  - `StdoutStreamState` (enum, line 11)
  - `LIST_FIELDS` (function, line 49) `LIST_FIELDS(StdoutStream, stdout_stream);`
  - `LIST_HEAD` (function, line 54) `LIST_HEAD(StreamSyncReq, stream_sync_reqs);`
  - `manager_open_stdout_socket` (function, line 57) `int manager_open_stdout_socket(Manager *m, const char *stdout_socket);`
  - `manager_restore_streams` (function, line 59) `int manager_restore_streams(Manager *m, FDSet *fds);`
  - `stdout_stream_free` (function, line 60) `StdoutStream* stdout_stream_free(StdoutStream *s);`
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
  - `mfree` (function, line 28) `return mfree(ssr);`
  - `assert` (function, line 33) `assert(ssr);`
  - `sync_req_varlink_reply` (function, line 126) `sync_req_varlink_reply(TAKE_PTR(req));`
  - `sd_event_source_disable_unref` (function, line 144) `sd_event_source_disable_unref(req->idle_event_source);`
  - `sd_varlink_unref` (function, line 146) `sd_varlink_unref(req->link);`
  - `CMP` (function, line 156) `return CMP(ASSERT_PTR(x)->realtime, ASSERT_PTR(y)->realtime);`
  - `_cleanup_` (function, line 172) `_cleanup_(stream_sync_req_freep) StreamSyncReq *ssr = new(StreamSyncReq, 1);`
  - `LIST_PREPEND` (function, line 182) `LIST_PREPEND(by_sync_req, req->stream_sync_reqs, ssr);`
  - `TAKE_PTR` (function, line 185) `TAKE_PTR(ssr);`
  - `protocol` (function, line 220) `* but we can query the number of pending connections via the sockdiag netlink protocol (I so wish * there was an easier, quicker way!). Once we accept()ed that many connections we know all * further c`
  - `log_warning_errno` (function, line 340) `log_warning_errno(r, "Failed to determine current AF_UNIX stream socket pending connections, ignoring: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/prioq.h`, `src/basic/time-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/sockios.h`, `src/journal/journald-manager.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/journal/journald-varlink.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-varlink.h`

## src/journal/journald-sync.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `StreamSyncReq` (struct, line 9)
  - `SyncReq` (struct, line 20)
  - `LIST_FIELDS` (function, line 14) `LIST_FIELDS(StreamSyncReq, by_sync_req);`
  - `LIST_HEAD` (function, line 33) `LIST_HEAD(StreamSyncReq, stream_sync_reqs);`
  - `stream_sync_req_free` (function, line 39) `StreamSyncReq *stream_sync_req_free(StreamSyncReq *ssr);`
  - `stream_sync_req_advance_revalidate` (function, line 42) `void stream_sync_req_advance_revalidate(StreamSyncReq *ssr, size_t p);`
  - `sync_req_new` (function, line 43) `int sync_req_new(Manager *m, sd_varlink *link, SyncReq **ret);`
  - `sync_req_free` (function, line 45) `SyncReq* sync_req_free(SyncReq *req);`
  - `sync_req_revalidate` (function, line 47) `bool sync_req_revalidate(SyncReq *req);`
  - `sync_req_revalidate_by_timestamp` (function, line 49) `void sync_req_revalidate_by_timestamp(Manager *m);`
  - `manager_notify_stream` (function, line 50) `void manager_notify_stream(Manager *m, StdoutStream *stream);`
- Depends on: `src/basic/list.h`, `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`, `src/journal/journald-varlink.c`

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
  - `assert` (function, line 53) `assert(m);`
  - `log_debug_errno` (function, line 61) `log_debug_errno(r, "Forwarding socket path %s too long for AF_UNIX, not forwarding: %m", j);`
  - `zero` (function, line 69) `zero(control);`
  - `memcpy` (function, line 77) `memcpy(CMSG_DATA(cmsg), ucred, sizeof(struct ucred));`
  - `xsprintf` (function, line 162) `xsprintf(header_priority, "<%i>", priority);`
  - `log_oom` (function, line 388) `log_oom();`
  - `syslog_parse_priority` (function, line 399) `syslog_parse_priority(&msg, &priority, true);`
  - `manager_dispatch_message` (function, line 485) `manager_dispatch_message(m, iovec, n, mm, context, tv, priority, 0);`
  - `manager_driver_message` (function, line 559) `manager_driver_message(m, 0, LOG_MESSAGE_ID(SD_MESSAGE_FORWARD_SYSLOG_MISSED_STR), LOG_MESSAGE("Forwarding to syslog missed %u messages.", m->n_forward_syslog_missed));`
  - `WARN_FORWARD_SYSLOG_MISSED_USEC` (macro, line 34) `#define WARN_FORWARD_SYSLOG_MISSED_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/journal/journald-client.h`, `src/journal/journald-console.h`, `src/journal/journald-context.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-syslog.h`, `src/journal/journald-wall.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/selinux-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

## src/journal/journald-syslog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `syslog_parse_identifier` (function, line 7) `size_t syslog_parse_identifier(const char **buf, char **ret_identifier, pid_t *ret_pid);`
  - `manager_forward_syslog` (function, line 9) `void manager_forward_syslog(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred, const struct timeval *tv);`
  - `manager_process_syslog_message` (function, line 11) `void manager_process_syslog_message(Manager *m, const char *buf, size_t raw_len, const struct ucred *ucred, const struct timeval *tv, const char *label);`
  - `manager_open_syslog_socket` (function, line 13) `int manager_open_syslog_socket(Manager *m, const char *syslog_socket);`
  - `manager_maybe_warn_forward_syslog_missed` (function, line 14) `void manager_maybe_warn_forward_syslog_missed(Manager *m);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/fuzz-journald-syslog.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald.c`, `src/journal/test-journald-syslog.c`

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
  - `assert` (function, line 13) `assert(req);`
  - `log_debug` (function, line 22) `log_debug("Client request to sync journal (%s offlining) completed.", req->offline ? "with" : "without");`
  - `_cleanup_` (function, line 26) `_cleanup_(sd_varlink_unrefp) sd_varlink *vl = TAKE_PTR(req->link);`
  - `sd_varlink_set_userdata` (function, line 27) `sd_varlink_set_userdata(vl, req->manager);`
  - `log_full` (function, line 66) `log_full(offline ? LOG_INFO : LOG_DEBUG, "Received client request to sync journal (%s offlining).", offline ? "with" : "without");`
  - `sync_req_revalidate` (function, line 78) `sync_req_revalidate(TAKE_PTR(sr));`
  - `log_info` (function, line 96) `log_info("Received client request to rotate journal, rotating.");`
  - `manager_full_rotate` (function, line 98) `manager_full_rotate(m);`
  - `sd_varlink_reply` (function, line 100) `return sd_varlink_reply(link, NULL);`
  - `manager_full_flush` (function, line 122) `manager_full_flush(m);`
  - `manager_relinquish_var` (function, line 146) `manager_relinquish_var(m);`
  - `sync_req_free` (function, line 175) `sync_req_free(req);`
- Depends on: `src/basic/log.h`, `src/journal/journald-manager.h`, `src/journal/journald-sync.h`, `src/journal/journald-varlink.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/varlink-io.systemd.Journal.h`, `src/shared/varlink-io.systemd.service.h`

## src/journal/journald-varlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_open_varlink` (function, line 5) `int manager_open_varlink(Manager *m, const char *socket, int fd);`
  - `sync_req_varlink_reply` (function, line 7) `void sync_req_varlink_reply(SyncReq *req);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-manager.c`, `src/journal/journald-sync.c`, `src/journal/journald-varlink.c`

## src/journal/journald-wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manager_forward_wall` (function, line 11) `void manager_forward_wall(
                Manager *m,
                int priority,
            ...`
  - `assert` (function, line 22) `assert(m);`
  - `log_oom` (function, line 36) `log_oom();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/journal/journald-manager.h`, `src/journal/journald-wall.h`, `src/shared/wall.h`

## src/journal/journald-wall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_forward_wall` (function, line 5) `void manager_forward_wall(Manager *m, int priority, const char *identifier, const char *message, const struct ucred *ucred);`
- Depends on: `src/journal/journald-forward.h`
- Imported by: `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`

## src/journal/journald.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 21) `static int run(int argc, char *argv[])`
  - `log_set_facility` (function, line 32) `log_set_facility(LOG_SYSLOG);`
  - `log_set_prohibit_ipc` (function, line 44) `log_set_prohibit_ipc(true);`
  - `log_set_target` (function, line 46) `log_set_target(log_target);`
  - `log_parse_environment` (function, line 47) `log_parse_environment();`
  - `log_open` (function, line 48) `log_open();`
  - `umask` (function, line 50) `umask(0022);`
  - `sigbus_install` (function, line 52) `sigbus_install();`
  - `manager_load_config` (function, line 62) `manager_load_config(m);`
  - `manager_vacuum` (function, line 68) `manager_vacuum(m, /* verbose= */ false);`
  - `manager_flush_to_var` (function, line 70) `manager_flush_to_var(m, /* require_flag_file= */ true);`
  - `manager_flush_dev_kmsg` (function, line 71) `manager_flush_dev_kmsg(m);`
  - `log_debug` (function, line 75) `else log_debug("systemd-journald running as PID "PID_FMT" for the system.", getpid_cached());`
  - `manager_driver_message` (function, line 77) `manager_driver_message(m, 0, LOG_MESSAGE_ID(SD_MESSAGE_JOURNAL_START_STR), LOG_MESSAGE("Journal started"));`
  - `manager_space_usage_message` (function, line 85) `manager_space_usage_message(m, NULL);`
  - `log_info` (function, line 106) `log_info("Retention time reached, vacuuming.");`
  - `manager_maybe_append_tags` (function, line 125) `manager_maybe_append_tags(m);`
  - `manager_maybe_warn_forward_syslog_missed` (function, line 127) `manager_maybe_warn_forward_syslog_missed(m);`
  - `DEFINE_MAIN_FUNCTION` (function, line 141) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/sigbus.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/journal/journald-kmsg.h`, `src/journal/journald-manager.h`, `src/journal/journald-syslog.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/shared/main-func.h`, `src/systemd/sd-event.h`, `src/systemd/sd-messages.h`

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
  - `ASSERT_OK` (function, line 16) `ASSERT_OK(config_parse_compress("", "", 0, "", 0, "", 0, str, &conf, NULL));`
  - `ASSERT_EQ` (function, line 18) `ASSERT_EQ(expected_enabled, conf.enabled);`
  - `ASSERT_FAIL` (function, line 56) `ASSERT_FAIL(socket_address_verify(&conf, true));`
  - `log_info` (function, line 66) `log_info("\"%s\" parsed as \"%s\", should be \"%s\"", str, buf, buf2);`
  - `ASSERT_TRUE` (function, line 73) `ASSERT_TRUE(socket_address_equal(&conf, expected_addr));`
  - `memcpy` (function, line 90) `memcpy(addr.sockaddr.un.sun_path, "\0run/host/journal/socket", sizeof("\0run/host/journal/socket"));`
  - `DEFINE_TEST_MAIN` (function, line 162) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/include/musl/string.h`, `src/include/override/netinet/in.h`, `src/journal/journald-config.h`, `src/shared/tests.h`

## src/journal/test-journald-rate-limit.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 7) `TEST(journal_ratelimit_test)`
  - `assert_se` (function, line 14) `assert_se(r == (i < 10 ? 1 : 0));`
  - `usleep_safe` (function, line 27) `usleep_safe(USEC_PER_SEC);`
  - `DEFINE_TEST_MAIN` (function, line 41) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/hashmap.h`, `src/basic/time-util.h`, `src/journal/journald-rate-limit.h`, `src/shared/tests.h`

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
  - `ASSERT_EQ` (function, line 21) `ASSERT_EQ(ret, ret2);`
  - `ASSERT_STREQ` (function, line 23) `ASSERT_STREQ(ident, ident2);`
  - `assert_se` (function, line 32) `assert_se(ret == ret2);`
  - `DEFINE_TEST_MAIN` (function, line 73) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/syslog-util.h`, `src/journal/journald-syslog.h`, `src/shared/tests.h`

## src/journal/test-journald-tables.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char **argv)`
  - `test_setup_logging` (function, line 8) `test_setup_logging(LOG_DEBUG);`
  - `test_table` (function, line 9) `test_table(SplitMode, split_mode, SPLIT);`
- Depends on: `src/journal/journald-config.h`, `src/shared/test-tables.h`, `src/shared/tests.h`
