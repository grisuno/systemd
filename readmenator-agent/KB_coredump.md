# Subsystem: coredump

## src/coredump/coredump-backtrace.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_backtrace` (function, line 14) `int coredump_backtrace(int argc, char *argv[])`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/coredump/coredump-backtrace.h`, `src/coredump/coredump-context.h`, `src/shared/journal-importer.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-backtrace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_backtrace` (function, line 4) `int coredump_backtrace(int argc, char *argv[]);`
- Imported by: `src/coredump/coredump-backtrace.c`, `src/coredump/coredump.c`

## src/coredump/coredump-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_parse_config` (function, line 24) `int coredump_parse_config(CoredumpConfig *config)`
  - `coredump_storage_size_max` (function, line 61) `uint64_t coredump_storage_size_max(const CoredumpConfig *config)`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/coredump/coredump-config.h`, `src/shared/conf-parser.h`, `src/shared/journal-importer.h`

## src/coredump/coredump-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpConfig` (struct, line 35)
  - `CoredumpStorage` (enum, line 27)
  - `coredump_parse_config` (function, line 57) `int coredump_parse_config(CoredumpConfig *config);`
  - `coredump_storage_size_max` (function, line 58) `uint64_t coredump_storage_size_max(const CoredumpConfig *config);`
  - `coredump_gperf_lookup` (function, line 61) `const struct ConfigPerfItem* coredump_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `PROCESS_SIZE_MAX` (macro, line 9) `#define PROCESS_SIZE_MAX`
  - `PROCESS_SIZE_MAX` (macro, line 11) `#define PROCESS_SIZE_MAX`
  - `EXTERNAL_SIZE_MAX` (macro, line 17) `#define EXTERNAL_SIZE_MAX`
  - `JOURNAL_SIZE_MAX` (macro, line 21) `#define JOURNAL_SIZE_MAX`
  - `JOURNAL_SIZE_MAX` (macro, line 24) `#define JOURNAL_SIZE_MAX`
  - `COREDUMP_CONFIG_NULL` (macro, line 46) `#define COREDUMP_CONFIG_NULL`
- Depends on: `src/coredump/coredump-forward.h`, `src/shared/conf-parser-forward.h`
- Imported by: `src/coredump/coredump-config.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-submit.c`

## src/coredump/coredump-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_context_done` (function, line 45) `void coredump_context_done(CoredumpContext *context)`
  - `coredump_context_is_pid1` (function, line 60) `bool coredump_context_is_pid1(CoredumpContext *context)`
  - `coredump_context_is_journald` (function, line 65) `bool coredump_context_is_journald(CoredumpContext *context)`
  - `compose_open_fds` (function, line 84) `static int compose_open_fds(pid_t pid, char **ret)`
  - `FOREACH_DIRENT` (function, line 108) `FOREACH_DIRENT(de, proc_fd_dir, return -errno)`
  - `coredump_context_build_iovw` (function, line 178) `int coredump_context_build_iovw(CoredumpContext *context)`
  - `coredump_context_check_pidns` (function, line 326) `static void coredump_context_check_pidns(CoredumpContext *context)`
  - `coredump_context_parse_from_procfs` (function, line 339) `static int coredump_context_parse_from_procfs(CoredumpContext *context)`
  - `context_parse_one` (function, line 376) `static int context_parse_one(CoredumpContext *context, MetadataField meta, bool from_argv, const ...`
  - `coredump_context_parse_iovw` (function, line 515) `int coredump_context_parse_iovw(CoredumpContext *context)`
  - `FOREACH_ARRAY` (function, line 523) `FOREACH_ARRAY(iovec, context->iovw.iovec, context->iovw.count)`
  - `coredump_context_parse_from_argv` (function, line 574) `int coredump_context_parse_from_argv(CoredumpContext *context, int argc, char **argv)`
- Depends on: `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/coredump/coredump-context.h`, `src/shared/coredump-util.h`, `src/systemd/sd-login.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpContext` (struct, line 49)
  - `MetadataField` (enum, line 8)
  - `coredump_context_done` (function, line 82) `void coredump_context_done(CoredumpContext *context);`
  - `coredump_context_is_pid1` (function, line 83) `bool coredump_context_is_pid1(CoredumpContext *context);`
  - `coredump_context_is_journald` (function, line 84) `bool coredump_context_is_journald(CoredumpContext *context);`
  - `coredump_context_build_iovw` (function, line 85) `int coredump_context_build_iovw(CoredumpContext *context);`
  - `coredump_context_parse_iovw` (function, line 86) `int coredump_context_parse_iovw(CoredumpContext *context);`
  - `coredump_context_parse_from_argv` (function, line 87) `int coredump_context_parse_from_argv(CoredumpContext *context, int argc, char **argv);`
  - `COREDUMP_CONTEXT_NULL` (macro, line 73) `#define COREDUMP_CONTEXT_NULL`
- Depends on: `src/basic/iovec-wrapper.h`, `src/basic/pidref.h`, `src/coredump/coredump-forward.h`
- Imported by: `src/coredump/coredump-backtrace.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`

## src/coredump/coredump-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpConfig` (type_alias, line 5) `typedef struct CoredumpConfig CoredumpConfig;`
  - `CoredumpContext` (type_alias, line 7) `typedef struct CoredumpContext CoredumpContext;`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-send.h`, `src/coredump/coredump-submit.h`

## src/coredump/coredump-kernel-helper.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_kernel_helper` (function, line 16) `int coredump_kernel_helper(int argc, char *argv[])`
- Depends on: `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-kernel-helper.h`, `src/coredump/coredump-send.h`, `src/coredump/coredump-submit.h`, `src/shared/coredump-util.h`

## src/coredump/coredump-kernel-helper.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_kernel_helper` (function, line 4) `int coredump_kernel_helper(int argc, char *argv[]);`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump.c`

## src/coredump/coredump-receive.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_receive` (function, line 14) `int coredump_receive(int fd)`
  - `omitted` (function, line 61) `* omitted (which is supported for compatibility with older systemd version, in particular to
    ...`
- Depends on: `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-receive.h`, `src/coredump/coredump-submit.h`, `src/include/musl/stdlib.h`

## src/coredump/coredump-receive.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_receive` (function, line 4) `int coredump_receive(int fd);`
- Imported by: `src/coredump/coredump-receive.c`, `src/coredump/coredump.c`

## src/coredump/coredump-send.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_send` (function, line 21) `int coredump_send(CoredumpContext *context)`
  - `FOREACH_ARRAY` (function, line 36) `FOREACH_ARRAY(iovec, context->iovw.iovec, context->iovw.count)`
  - `can_forward_coredump` (function, line 98) `static int can_forward_coredump(PidRef *pidref, PidRef *leader)`
  - `send_ucred` (function, line 171) `static int send_ucred(int transport_fd, const struct ucred *ucred)`
  - `receive_ucred` (function, line 193) `static int receive_ucred(int transport_fd, struct ucred *ret_ucred)`
  - `CMSG_FOREACH` (function, line 210) `CMSG_FOREACH(cmsg, &mh)
                if (cmsg->cmsg_level == SOL_SOCKET &&
                   ...`
  - `coredump_send_to_container` (function, line 226) `int coredump_send_to_container(CoredumpContext *context)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-send.h`, `src/shared/coredump-util.h`

## src/coredump/coredump-send.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_send` (function, line 6) `int coredump_send(CoredumpContext *context);`
  - `coredump_send_to_container` (function, line 7) `int coredump_send_to_container(CoredumpContext *context);`
- Depends on: `src/coredump/coredump-forward.h`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-send.c`

## src/coredump/coredump-submit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_tmpfile_name` (function, line 54) `static const char* coredump_tmpfile_name(const char *s)`
  - `make_filename` (function, line 58) `static int make_filename(const CoredumpContext *context, char **ret)`
  - `grant_user_access` (function, line 81) `static int grant_user_access(int core_fd, const CoredumpContext *context)`
  - `fix_acl` (function, line 137) `static int fix_acl(int fd, uid_t uid, bool allow_user)`
  - `fix_xattr_one` (function, line 160) `static int fix_xattr_one(int fd, const char *xattr, const char *val)`
  - `_printf_` (function, line 170) `_printf_(3, 4)
static int fix_xattr_format(int fd, const char *xattr, const char *format, ...)`
  - `fix_xattr` (function, line 187) `static int fix_xattr(int fd, const CoredumpContext *context)`
  - `fix_permissions_and_link` (function, line 212) `static int fix_permissions_and_link(
                int fd,
                const char *filename...`
  - `save_external_coredump` (function, line 237) `static int save_external_coredump(
                const CoredumpConfig *config,
                ...`
  - `maybe_remove_external_coredump` (function, line 441) `static int maybe_remove_external_coredump(
                const CoredumpConfig *config,
        ...`
  - `acquire_pid_mount_tree_fd` (function, line 470) `static int acquire_pid_mount_tree_fd(const CoredumpConfig *config, CoredumpContext *context)`
  - `attach_mount_tree` (function, line 542) `static int attach_mount_tree(const CoredumpConfig *config, CoredumpContext *context)`
  - `change_uid_gid` (function, line 580) `static int change_uid_gid(const CoredumpContext *context)`
  - `allocate_journal_field` (function, line 601) `static int allocate_journal_field(int fd, size_t size, char **ret, size_t *ret_size)`
  - `coredump_submit` (function, line 633) `int coredump_submit(const CoredumpConfig *config, CoredumpContext *context)`
  - `PROCESS_SIZE_MIN` (macro, line 50) `#define PROCESS_SIZE_MIN`
  - `MOUNT_TREE_ROOT` (macro, line 52) `#define MOUNT_TREE_ROOT`
- Depends on: `src/basic/capability-util.h`, `src/basic/compress.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-submit.h`, `src/coredump/coredump-vacuum.h`, `src/include/musl/stdio.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/xattr.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/acl-util.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/elf-util.h`, `src/shared/mkdir-label.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-submit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_submit` (function, line 6) `int coredump_submit(const CoredumpConfig *config, CoredumpContext *context);`
- Depends on: `src/coredump/coredump-forward.h`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-submit.c`

## src/coredump/coredump-vacuum.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VacuumCandidate` (struct, line 24)
  - `n_files` (type_alias, line 23) `typedef struct VacuumCandidate { unsigned n_files;`
  - `vacuum_candidate_free` (function, line 30) `static VacuumCandidate* vacuum_candidate_free(VacuumCandidate *c)`
  - `uid_from_file_name` (function, line 44) `static int uid_from_file_name(const char *filename, uid_t *uid)`
  - `vacuum_necessary` (function, line 66) `static bool vacuum_necessary(int fd, uint64_t sum, uint64_t keep_free, uint64_t max_use)`
  - `coredump_vacuum` (function, line 113) `int coredump_vacuum(int exclude_fd, uint64_t keep_free, uint64_t max_use)`
  - `FOREACH_DIRENT` (function, line 147) `FOREACH_DIRENT(de, d, goto fail)`
  - `DEFAULT_MAX_USE_LOWER` (macro, line 19) `#define DEFAULT_MAX_USE_LOWER`
  - `DEFAULT_MAX_USE_UPPER` (macro, line 20) `#define DEFAULT_MAX_USE_UPPER`
  - `DEFAULT_KEEP_FREE_UPPER` (macro, line 21) `#define DEFAULT_KEEP_FREE_UPPER`
  - `DEFAULT_KEEP_FREE` (macro, line 22) `#define DEFAULT_KEEP_FREE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/coredump/coredump-vacuum.h`

## src/coredump/coredump-vacuum.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_vacuum` (function, line 6) `int coredump_vacuum(int exclude_fd, uint64_t keep_free, uint64_t max_use);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/test-coredump-vacuum.c`

## src/coredump/coredump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 13) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/coredump/coredump-backtrace.h`, `src/coredump/coredump-kernel-helper.h`, `src/coredump/coredump-receive.h`, `src/shared/coredump-util.h`, `src/shared/main-func.h`, `src/systemd/sd-daemon.h`

## src/coredump/coredumpctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_match` (function, line 83) `static int add_match(sd_journal *j, const char *match)`
  - `add_matches` (function, line 114) `static int add_matches(sd_journal *j, char **matches)`
  - `STRV_FOREACH` (function, line 125) `STRV_FOREACH(match, matches)`
  - `acquire_journal` (function, line 134) `static int acquire_journal(sd_journal **ret, char **matches)`
  - `help` (function, line 178) `static int help(void)`
  - `verb_help` (function, line 226) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 230) `static int parse_argv(int argc, char *argv[])`
  - `retrieve` (function, line 410) `static int retrieve(const void *data,
                    size_t len,
                    const c...`
  - `print_field` (function, line 437) `static int print_field(FILE* file, sd_journal *j)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 451) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `analyze_coredump_file` (function, line 474) `static void analyze_coredump_file(
                const char *path,
                const char *...`
  - `resolve_filename` (function, line 528) `static int resolve_filename(const char *root, char **p)`
  - `print_list` (function, line 547) `static int print_list(FILE* file, sd_journal *j, Table *t)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 567) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `print_info` (function, line 631) `static int print_info(FILE *file, sd_journal *j, bool need_space)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 652) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 840) `JSON_VARIANT_OBJECT_FOREACH(module_name, module_json, v)`
  - `focus` (function, line 867) `static int focus(sd_journal *j)`
  - `print_entry` (function, line 881) `static int print_entry(
                sd_journal *j,
                size_t n_found,
          ...`
  - `verb_dump_list` (function, line 896) `static int verb_dump_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `save_core` (function, line 1002) `static int save_core(sd_journal *j, FILE *file, char **path, bool *unlink_temp)`
  - `verb_dump_core` (function, line 1147) `static int verb_dump_core(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_run_debug` (function, line 1183) `static int verb_run_debug(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `check_units_active` (function, line 1315) `static int check_units_active(void)`
  - `coredumpctl_main` (function, line 1373) `static int coredumpctl_main(int argc, char *argv[])`
  - `run` (function, line 1388) `static int run(int argc, char *argv[])`
  - `SHORT_BUS_CALL_TIMEOUT_USEC` (macro, line 57) `#define SHORT_BUS_CALL_TIMEOUT_USEC`
  - `RETRIEVE` (macro, line 465) `#define RETRIEVE(d, l, name, arg)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/compress.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/dissect-image.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/journal-util.h`, `src/shared/logs-show.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`

## src/coredump/test-coredump-vacuum.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
- Depends on: `src/coredump/coredump-vacuum.h`, `src/shared/tests.h`
