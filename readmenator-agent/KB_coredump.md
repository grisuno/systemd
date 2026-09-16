# Subsystem: coredump

## src/coredump/coredump-backtrace.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_backtrace` (function, line 13) `int coredump_backtrace(int argc, char *argv[])`
  - `_cleanup_` (function, line 15) `_cleanup_(journal_importer_cleanup) JournalImporter importer = JOURNAL_IMPORTER_INIT(STDIN_FILENO);`
  - `assert` (function, line 18) `assert(argc >= 2);`
  - `log_setup` (function, line 20) `log_setup();`
  - `log_debug` (function, line 22) `log_debug("Processing backtrace on stdin...");`
  - `log_warning` (function, line 45) `log_warning("Did not receive a full journal entry on stdin, ignoring message sent by reporter.");`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/coredump/coredump-backtrace.h`, `src/coredump/coredump-context.h`, `src/shared/journal-importer.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-backtrace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_backtrace` (function, line 3) `int coredump_backtrace(int argc, char *argv[]);`
- Imported by: `src/coredump/coredump-backtrace.c`, `src/coredump/coredump.c`

## src/coredump/coredump-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_parse_config` (function, line 23) `int coredump_parse_config(CoredumpConfig *config)`
  - `coredump_storage_size_max` (function, line 60) `uint64_t coredump_storage_size_max(const CoredumpConfig *config)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 20) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(coredump_storage, CoredumpStorage);`
  - `assert` (function, line 26) `assert(config);`
  - `log_full` (function, line 42) `log_full(config->storage == COREDUMP_STORAGE_JOURNAL ? LOG_WARNING : LOG_DEBUG, "JournalSizeMax= set to larger value (%s) than journald would accept (%s), lowering automatically.", FORMAT_BYTES(config`
  - `log_warning` (function, line 50) `log_warning("EnterNamespace= is enabled but libdw does not support dwfl_set_sysroot(), disabling.");`
  - `log_debug` (function, line 54) `log_debug("Selected storage '%s'.", coredump_storage_to_string(config->storage));`
  - `assert_not_reached` (function, line 69) `default: assert_not_reached();`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/coredump/coredump-config.h`, `src/shared/conf-parser.h`, `src/shared/journal-importer.h`

## src/coredump/coredump-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpConfig` (struct, line 35)
  - `CoredumpStorage` (enum, line 27)
  - `coredump_parse_config` (function, line 56) `int coredump_parse_config(CoredumpConfig *config);`
  - `coredump_storage_size_max` (function, line 58) `uint64_t coredump_storage_size_max(const CoredumpConfig *config);`
  - `coredump_gperf_lookup` (function, line 61) `const struct ConfigPerfItem* coredump_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 62) `CONFIG_PARSER_PROTOTYPE(config_parse_coredump_storage);`
  - `PROCESS_SIZE_MAX` (macro, line 9) `#define PROCESS_SIZE_MAX`
  - `PROCESS_SIZE_MAX` (macro, line 11) `#define PROCESS_SIZE_MAX`
  - `EXTERNAL_SIZE_MAX` (macro, line 17) `#define EXTERNAL_SIZE_MAX`
  - `JOURNAL_SIZE_MAX` (macro, line 21) `#define JOURNAL_SIZE_MAX`
  - `JOURNAL_SIZE_MAX` (macro, line 24) `#define JOURNAL_SIZE_MAX`
  - `COREDUMP_CONFIG_NULL` (macro, line 45) `#define COREDUMP_CONFIG_NULL`
- Depends on: `src/coredump/coredump-forward.h`, `src/shared/conf-parser-forward.h`
- Imported by: `src/coredump/coredump-config.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-submit.c`

## src/coredump/coredump-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_context_done` (function, line 44) `void coredump_context_done(CoredumpContext *context)`
  - `coredump_context_is_pid1` (function, line 59) `bool coredump_context_is_pid1(CoredumpContext *context)`
  - `coredump_context_is_journald` (function, line 64) `bool coredump_context_is_journald(CoredumpContext *context)`
  - `compose_open_fds` (function, line 84) `static int compose_open_fds(pid_t pid, char **ret)`
  - `FOREACH_DIRENT` (function, line 107) `FOREACH_DIRENT(de, proc_fd_dir, return -errno)`
  - `coredump_context_build_iovw` (function, line 177) `int coredump_context_build_iovw(CoredumpContext *context)`
  - `coredump_context_check_pidns` (function, line 325) `static void coredump_context_check_pidns(CoredumpContext *context)`
  - `coredump_context_parse_from_procfs` (function, line 338) `static int coredump_context_parse_from_procfs(CoredumpContext *context)`
  - `context_parse_one` (function, line 375) `static int context_parse_one(CoredumpContext *context, MetadataField meta, bool from_argv, const ...`
  - `coredump_context_parse_iovw` (function, line 514) `int coredump_context_parse_iovw(CoredumpContext *context)`
  - `FOREACH_ARRAY` (function, line 523) `FOREACH_ARRAY(iovec, context->iovw.iovec, context->iovw.count)`
  - `coredump_context_parse_from_argv` (function, line 573) `int coredump_context_parse_from_argv(CoredumpContext *context, int argc, char **argv)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 42) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(metadata_field, MetadataField);`
  - `assert` (function, line 46) `assert(context);`
  - `pidref_done` (function, line 47) `pidref_done(&context->pidref);`
  - `free` (function, line 49) `free(context->hostname);`
  - `safe_close` (function, line 55) `safe_close(context->mount_tree_fd);`
  - `iovw_done_free` (function, line 56) `iovw_done_free(&context->iovw);`
  - `streq_ptr` (function, line 67) `return streq_ptr(context->unit, SPECIAL_JOURNALD_SERVICE);`
  - `fprintf` (function, line 116) `fprintf(stream, "%s%s:%s\n", fddelim, de->d_name, fdname);`
  - `fputs` (function, line 137) `fputs(line, stream);`
  - `fputc` (function, line 139) `fputc('\n', stream);`
  - `memstream_finalize` (function, line 142) `return memstream_finalize(&m, ret, NULL);`
  - `log_warning` (function, line 432) `log_warning("Received coredump with an invalid hostname, ignoring: %s", s);`
  - `free_and_strdup_warn` (function, line 435) `return free_and_strdup_warn(&context->hostname, s);`
  - `free_and_replace` (function, line 507) `return free_and_replace(context->auxv, t);`
  - `assert_not_reached` (function, line 509) `default: assert_not_reached();`
  - `FOREACH_ARGUMENT` (function, line 556) `FOREACH_ARGUMENT(i, META_ARGV_PID, META_ARGV_UID, META_ARGV_GID, META_ARGV_SIGNAL, META_ARGV_TIMESTAMP, META_ARGV_RLIMIT, META_ARGV_HOSTNAME, META_COMM) if (!have[i]) return log_error_errno(SYNTHETIC_`
- Depends on: `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/coredump/coredump-context.h`, `src/shared/coredump-util.h`, `src/systemd/sd-login.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpContext` (struct, line 49)
  - `MetadataField` (enum, line 8)
  - `coredump_context_done` (function, line 81) `void coredump_context_done(CoredumpContext *context);`
  - `coredump_context_is_pid1` (function, line 83) `bool coredump_context_is_pid1(CoredumpContext *context);`
  - `coredump_context_is_journald` (function, line 84) `bool coredump_context_is_journald(CoredumpContext *context);`
  - `coredump_context_build_iovw` (function, line 85) `int coredump_context_build_iovw(CoredumpContext *context);`
  - `coredump_context_parse_iovw` (function, line 86) `int coredump_context_parse_iovw(CoredumpContext *context);`
  - `coredump_context_parse_from_argv` (function, line 87) `int coredump_context_parse_from_argv(CoredumpContext *context, int argc, char **argv);`
  - `COREDUMP_CONTEXT_NULL` (macro, line 72) `#define COREDUMP_CONTEXT_NULL`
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
  - `coredump_kernel_helper` (function, line 15) `int coredump_kernel_helper(int argc, char *argv[])`
  - `log_debug` (function, line 36) `log_debug("Processing coredump received from the kernel...");`
  - `log_info` (function, line 49) `log_info("Process "PID_FMT" (%s) of user "UID_FMT" terminated abnormally with signal %i/%s, processing...", context.pidref.pid, context.comm, context.uid, context.signo, signal_to_string(context.signo`
  - `log_notice` (function, line 63) `log_notice("Due to PID 1 having crashed coredump collection will now be turned off.");`
  - `disable_coredumps` (function, line 64) `disable_coredumps();`
  - `coredump_send` (function, line 73) `return coredump_send(&context);`
- Depends on: `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-kernel-helper.h`, `src/coredump/coredump-send.h`, `src/coredump/coredump-submit.h`, `src/shared/coredump-util.h`

## src/coredump/coredump-kernel-helper.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_kernel_helper` (function, line 3) `int coredump_kernel_helper(int argc, char *argv[]);`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump.c`

## src/coredump/coredump-receive.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_receive` (function, line 13) `int coredump_receive(int fd)`
  - `omitted` (function, line 61) `* omitted (which is supported for compatibility with older systemd version, in particular to
    ...`
  - `assert` (function, line 22) `assert(fd >= 0);`
  - `log_setup` (function, line 24) `log_setup();`
  - `log_debug` (function, line 26) `log_debug("Processing coredump received via socket...");`
  - `cmsg_close_all` (function, line 81) `cmsg_close_all(&mh);`
  - `log_error_errno` (function, line 83) `return log_error_errno(SYNTHETIC_ERRNO(EBADMSG), "Received zero length message with zero or more than one file descriptor(s), expected one.");`
  - `TAKE_STRUCT` (function, line 133) `TAKE_STRUCT(iovec);`
  - `coredump_submit` (function, line 143) `return coredump_submit(&config, &context);`
- Depends on: `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-receive.h`, `src/coredump/coredump-submit.h`, `src/include/musl/stdlib.h`

## src/coredump/coredump-receive.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_receive` (function, line 3) `int coredump_receive(int fd);`
- Imported by: `src/coredump/coredump-receive.c`, `src/coredump/coredump.c`

## src/coredump/coredump-send.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_send` (function, line 20) `int coredump_send(CoredumpContext *context)`
  - `FOREACH_ARRAY` (function, line 35) `FOREACH_ARRAY(iovec, context->iovw.iovec, context->iovw.count)`
  - `can_forward_coredump` (function, line 97) `static int can_forward_coredump(PidRef *pidref, PidRef *leader)`
  - `send_ucred` (function, line 170) `static int send_ucred(int transport_fd, const struct ucred *ucred)`
  - `receive_ucred` (function, line 192) `static int receive_ucred(int transport_fd, struct ucred *ret_ucred)`
  - `CMSG_FOREACH` (function, line 209) `CMSG_FOREACH(cmsg, &mh)
                if (cmsg->cmsg_level == SOL_SOCKET &&
                   ...`
  - `coredump_send_to_container` (function, line 225) `int coredump_send_to_container(CoredumpContext *context)`
  - `assert` (function, line 24) `assert(context);`
  - `log_error_errno` (function, line 69) `return log_error_errno(errno, "Failed to send coredump datagram: %m");`
  - `log_debug` (function, line 105) `log_debug("The system service manager crashed.");`
  - `log_debug_errno` (function, line 131) `return log_debug_errno(r, "ioctl(PIDFD_GET_INFO) for the service manager failed, maybe crashed, ignoring: %m");`
  - `memcpy` (function, line 188) `memcpy(CMSG_DATA(cmsg), ucred, sizeof(struct ucred));`
  - `RET_NERRNO` (function, line 189) `return RET_NERRNO(sendmsg(transport_fd, &mh, MSG_NOSIGNAL));`
  - `_exit` (function, line 282) `_exit(EXIT_FAILURE);`
  - `pidref_done` (function, line 297) `pidref_done(&context->pidref);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-send.h`, `src/shared/coredump-util.h`

## src/coredump/coredump-send.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_send` (function, line 5) `int coredump_send(CoredumpContext *context);`
  - `coredump_send_to_container` (function, line 7) `int coredump_send_to_container(CoredumpContext *context);`
- Depends on: `src/coredump/coredump-forward.h`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-send.c`

## src/coredump/coredump-submit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_tmpfile_name` (function, line 53) `static const char* coredump_tmpfile_name(const char *s)`
  - `make_filename` (function, line 57) `static int make_filename(const CoredumpContext *context, char **ret)`
  - `grant_user_access` (function, line 80) `static int grant_user_access(int core_fd, const CoredumpContext *context)`
  - `fix_acl` (function, line 136) `static int fix_acl(int fd, uid_t uid, bool allow_user)`
  - `fix_xattr_one` (function, line 159) `static int fix_xattr_one(int fd, const char *xattr, const char *val)`
  - `_printf_` (function, line 169) `_printf_(3, 4)
static int fix_xattr_format(int fd, const char *xattr, const char *format, ...)`
  - `fix_xattr` (function, line 186) `static int fix_xattr(int fd, const CoredumpContext *context)`
  - `fix_permissions_and_link` (function, line 211) `static int fix_permissions_and_link(
                int fd,
                const char *filename...`
  - `save_external_coredump` (function, line 236) `static int save_external_coredump(
                const CoredumpConfig *config,
                ...`
  - `maybe_remove_external_coredump` (function, line 440) `static int maybe_remove_external_coredump(
                const CoredumpConfig *config,
        ...`
  - `acquire_pid_mount_tree_fd` (function, line 469) `static int acquire_pid_mount_tree_fd(const CoredumpConfig *config, CoredumpContext *context)`
  - `attach_mount_tree` (function, line 541) `static int attach_mount_tree(const CoredumpConfig *config, CoredumpContext *context)`
  - `change_uid_gid` (function, line 579) `static int change_uid_gid(const CoredumpContext *context)`
  - `allocate_journal_field` (function, line 600) `static int allocate_journal_field(int fd, size_t size, char **ret, size_t *ret_size)`
  - `coredump_submit` (function, line 632) `int coredump_submit(const CoredumpConfig *config, CoredumpContext *context)`
  - `assert` (function, line 62) `assert(context);`
  - `log_debug` (function, line 130) `log_debug("Will %s access (dumpable=%u uid="UID_FMT " euid="UID_FMT " gid="GID_FMT " egid="GID_FMT " at_secure=%s)", ret ? "permit" : "restrict", context->dumpable, uid, euid, gid, egid, yes_no(at_sec`
  - `RET_NERRNO` (function, line 166) `return RET_NERRNO(fsetxattr(fd, xattr, val, strlen(val), XATTR_CREATE));`
  - `va_start` (function, line 177) `va_start(ap, format);`
  - `va_end` (function, line 180) `va_end(ap);`
  - `RET_GATHER` (function, line 196) `RET_GATHER(r, fix_xattr_format(fd, "user.coredump.uid", UID_FMT, context->uid));`
  - `log_error_errno` (function, line 515) `log_error_errno(errno, "Failed to clone mount tree: %m");`
  - `_exit` (function, line 516) `_exit(EXIT_FAILURE);`
  - `log_debug_errno` (function, line 538) `return log_debug_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "dwfl_set_sysroot() is not supported.");`
  - `log_warning_errno` (function, line 593) `log_warning_errno(r, "Cannot resolve %s user. Proceeding to dump core as root: %m", user);`
  - `drop_privileges` (function, line 597) `return drop_privileges(uid, gid, 0);`
  - `memcpy` (function, line 616) `memcpy(field, "COREDUMP=", 9);`
  - `log_info` (function, line 783) `log_info("The core will not be stored: size %"PRIu64" is greater than %"PRIu64" (the configured maximum)", coredump_size, config->journal_size_max);`
  - `PROCESS_SIZE_MIN` (macro, line 50) `#define PROCESS_SIZE_MIN`
  - `MOUNT_TREE_ROOT` (macro, line 51) `#define MOUNT_TREE_ROOT`
- Depends on: `src/basic/capability-util.h`, `src/basic/compress.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/coredump/coredump-config.h`, `src/coredump/coredump-context.h`, `src/coredump/coredump-submit.h`, `src/coredump/coredump-vacuum.h`, `src/include/musl/stdio.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/xattr.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/acl-util.h`, `src/shared/copy.h`, `src/shared/coredump-util.h`, `src/shared/elf-util.h`, `src/shared/mkdir-label.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-messages.h`

## src/coredump/coredump-submit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_submit` (function, line 5) `int coredump_submit(const CoredumpConfig *config, CoredumpContext *context);`
- Depends on: `src/coredump/coredump-forward.h`
- Imported by: `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-submit.c`

## src/coredump/coredump-vacuum.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VacuumCandidate` (struct, line 24)
  - `n_files` (type_alias, line 23) `typedef struct VacuumCandidate { unsigned n_files;`
  - `vacuum_candidate_free` (function, line 29) `static VacuumCandidate* vacuum_candidate_free(VacuumCandidate *c)`
  - `uid_from_file_name` (function, line 43) `static int uid_from_file_name(const char *filename, uid_t *uid)`
  - `vacuum_necessary` (function, line 65) `static bool vacuum_necessary(int fd, uint64_t sum, uint64_t keep_free, uint64_t max_use)`
  - `coredump_vacuum` (function, line 112) `int coredump_vacuum(int exclude_fd, uint64_t keep_free, uint64_t max_use)`
  - `FOREACH_DIRENT` (function, line 146) `FOREACH_DIRENT(de, d, goto fail)`
  - `free` (function, line 33) `free(c->oldest_file);`
  - `mfree` (function, line 35) `return mfree(c);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 38) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( vacuum_candidate_hash_ops, void, trivial_hash_func, trivial_compare_func, VacuumCandidate, vacuum_candidate_free);`
  - `parse_uid` (function, line 63) `return parse_uid(u, uid);`
  - `assert` (function, line 69) `assert(fd >= 0);`
  - `log_error_errno` (function, line 136) `return log_error_errno(errno, "Can't open coredump directory: %m");`
  - `rewinddir` (function, line 144) `rewinddir(d);`
  - `log_warning_errno` (function, line 160) `log_warning_errno(errno, "Failed to stat /var/lib/systemd/coredump/%s: %m", de->d_name);`
  - `log_info` (function, line 222) `log_info("Removed old coredump %s.", worst->oldest_file);`
  - `DEFAULT_MAX_USE_LOWER` (macro, line 18) `#define DEFAULT_MAX_USE_LOWER`
  - `DEFAULT_MAX_USE_UPPER` (macro, line 20) `#define DEFAULT_MAX_USE_UPPER`
  - `DEFAULT_KEEP_FREE_UPPER` (macro, line 21) `#define DEFAULT_KEEP_FREE_UPPER`
  - `DEFAULT_KEEP_FREE` (macro, line 22) `#define DEFAULT_KEEP_FREE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/coredump/coredump-vacuum.h`

## src/coredump/coredump-vacuum.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `coredump_vacuum` (function, line 5) `int coredump_vacuum(int exclude_fd, uint64_t keep_free, uint64_t max_use);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/test-coredump-vacuum.c`

## src/coredump/coredump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 12) `static int run(int argc, char *argv[])`
  - `log_parse_environment` (function, line 23) `log_parse_environment();`
  - `log_set_target_and_open` (function, line 24) `log_set_target_and_open(LOG_TARGET_KMSG);`
  - `log_error_errno` (function, line 39) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Received unexpected number of file descriptors.");`
  - `DEFINE_MAIN_FUNCTION` (function, line 43) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/coredump/coredump-backtrace.h`, `src/coredump/coredump-kernel-helper.h`, `src/coredump/coredump-receive.h`, `src/shared/coredump-util.h`, `src/shared/main-func.h`, `src/systemd/sd-daemon.h`

## src/coredump/coredumpctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_match` (function, line 82) `static int add_match(sd_journal *j, const char *match)`
  - `add_matches` (function, line 113) `static int add_matches(sd_journal *j, char **matches)`
  - `STRV_FOREACH` (function, line 124) `STRV_FOREACH(match, matches)`
  - `acquire_journal` (function, line 133) `static int acquire_journal(sd_journal **ret, char **matches)`
  - `help` (function, line 177) `static int help(void)`
  - `verb_help` (function, line 225) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 229) `static int parse_argv(int argc, char *argv[])`
  - `retrieve` (function, line 409) `static int retrieve(const void *data,
                    size_t len,
                    const c...`
  - `print_field` (function, line 436) `static int print_field(FILE* file, sd_journal *j)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 451) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `analyze_coredump_file` (function, line 473) `static void analyze_coredump_file(
                const char *path,
                const char *...`
  - `resolve_filename` (function, line 527) `static int resolve_filename(const char *root, char **p)`
  - `print_list` (function, line 546) `static int print_list(FILE* file, sd_journal *j, Table *t)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 566) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `print_info` (function, line 630) `static int print_info(FILE *file, sd_journal *j, bool need_space)`
  - `SD_JOURNAL_FOREACH_DATA` (function, line 651) `SD_JOURNAL_FOREACH_DATA(j, d, l)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 839) `JSON_VARIANT_OBJECT_FOREACH(module_name, module_json, v)`
  - `focus` (function, line 866) `static int focus(sd_journal *j)`
  - `print_entry` (function, line 880) `static int print_entry(
                sd_journal *j,
                size_t n_found,
          ...`
  - `verb_dump_list` (function, line 895) `static int verb_dump_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `save_core` (function, line 1001) `static int save_core(sd_journal *j, FILE *file, char **path, bool *unlink_temp)`
  - `verb_dump_core` (function, line 1146) `static int verb_dump_core(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_run_debug` (function, line 1182) `static int verb_run_debug(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `check_units_active` (function, line 1314) `static int check_units_active(void)`
  - `coredumpctl_main` (function, line 1372) `static int coredumpctl_main(int argc, char *argv[])`
  - `run` (function, line 1387) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 76) `STATIC_DESTRUCTOR_REGISTER(arg_debugger_args, strv_freep);`
  - `log_debug` (function, line 101) `log_debug("Adding match: %s%s%s", strempty(field), field ? "=" : "", match);`
  - `assert` (function, line 137) `assert(ret);`
  - `printf` (function, line 185) `printf("%1$s [OPTIONS...] COMMAND ...\n\n" "%5$sList or retrieve coredumps from the journal.%6$s\n" "\n%3$sCommands:%4$s\n" " list [MATCHES...] List available coredumps (default)\n" " info [MATCHES...`
  - `version` (function, line 276) `case ARG_VERSION: return version();`
  - `strv_free_and_replace` (function, line 297) `strv_free_and_replace(arg_debugger_args, l);`
  - `assert_not_reached` (function, line 394) `default: assert_not_reached();`
  - `free_and_replace` (function, line 432) `free_and_replace(*var, v);`
  - `RETRIEVE` (function, line 568) `RETRIEVE(d, l, "MESSAGE_ID", mid);`
  - `log_warning` (function, line 581) `log_warning("Found a coredump entry without mandatory fields (PID=%s, UID=%s, GID=%s, SIGNAL=%s, COMM=%s), ignoring.", strna(pid), strna(uid), strna(gid), strna(sgnl), strna(comm));`
  - `fprintf` (function, line 691) `else fprintf(file, " PID: %s%s%s\n", ansi_highlight(), strna(pid), ansi_normal());`
  - `log_warning_errno` (function, line 835) `log_warning_errno(r, "json_parse on \"%s\" failed, ignoring: %m", strnull(esc));`
  - `table_set_ersatz_string` (function, line 922) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `pager_open` (function, line 925) `pager_open(arg_pager_flags);`
  - `log_error_errno` (function, line 1099) `log_error_errno(r, "Failed to decompress %s: %m", filename);`
  - `sd_journal_set_data_threshold` (function, line 1111) `sd_journal_set_data_threshold(j, 0);`
  - `log_error` (function, line 1127) `log_error("Short write to output.");`
  - `fputs` (function, line 1229) `fputs("\n", stdout);`
  - `execvp` (function, line 1296) `execvp(debugger_call[0], debugger_call);`
  - `log_open` (function, line 1297) `log_open();`
  - `_exit` (function, line 1299) `_exit(EXIT_FAILURE);`
  - `dispatch_verb` (function, line 1384) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 1392) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1394) `log_setup();`
  - `journal_browse_prepare` (function, line 1399) `journal_browse_prepare();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 1436) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `SHORT_BUS_CALL_TIMEOUT_USEC` (macro, line 56) `#define SHORT_BUS_CALL_TIMEOUT_USEC`
  - `RETRIEVE` (macro, line 464) `#define RETRIEVE(d, l, name, arg)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/compress.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/dissect-image.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/journal-util.h`, `src/shared/logs-show.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`

## src/coredump/test-coredump-vacuum.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 5) `int main(int argc, char *argv[])`
  - `test_setup_logging` (function, line 7) `test_setup_logging(LOG_DEBUG);`
- Depends on: `src/coredump/coredump-vacuum.h`, `src/shared/tests.h`
