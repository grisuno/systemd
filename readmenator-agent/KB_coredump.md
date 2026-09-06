# Subsystem: coredump

## src/coredump/coredump-backtrace.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_backtrace` (function, line 13) `int coredump_backtrace(int argc, char *argv[])`

## src/coredump/coredump-backtrace.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/coredump/coredump-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_parse_config` (function, line 23) `int coredump_parse_config(CoredumpConfig *config)`
  - `coredump_storage_size_max` (function, line 60) `uint64_t coredump_storage_size_max(const CoredumpConfig *config)`

## src/coredump/coredump-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpConfig` (struct, line 35)
  - `PROCESS_SIZE_MAX` (macro, line 9)
  - `PROCESS_SIZE_MAX` (macro, line 11)
  - `EXTERNAL_SIZE_MAX` (macro, line 17)
  - `JOURNAL_SIZE_MAX` (macro, line 21)
  - `JOURNAL_SIZE_MAX` (macro, line 24)
  - `COREDUMP_CONFIG_NULL` (macro, line 45)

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

## src/coredump/coredump-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CoredumpContext` (struct, line 49)
  - `COREDUMP_CONTEXT_NULL` (macro, line 72)

## src/coredump/coredump-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/coredump/coredump-kernel-helper.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_kernel_helper` (function, line 15) `int coredump_kernel_helper(int argc, char *argv[])`

## src/coredump/coredump-kernel-helper.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/coredump/coredump-receive.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `coredump_receive` (function, line 13) `int coredump_receive(int fd)`
  - `omitted` (function, line 61) `* omitted (which is supported for compatibility with older systemd version, in particular to
    ...`

## src/coredump/coredump-receive.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/coredump/coredump-send.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `PROCESS_SIZE_MIN` (macro, line 50)
  - `MOUNT_TREE_ROOT` (macro, line 51)

## src/coredump/coredump-submit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/coredump/coredump-vacuum.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VacuumCandidate` (struct, line 24)
  - `vacuum_candidate_free` (function, line 29) `static VacuumCandidate* vacuum_candidate_free(VacuumCandidate *c)`
  - `uid_from_file_name` (function, line 43) `static int uid_from_file_name(const char *filename, uid_t *uid)`
  - `vacuum_necessary` (function, line 65) `static bool vacuum_necessary(int fd, uint64_t sum, uint64_t keep_free, uint64_t max_use)`
  - `coredump_vacuum` (function, line 112) `int coredump_vacuum(int exclude_fd, uint64_t keep_free, uint64_t max_use)`
  - `FOREACH_DIRENT` (function, line 146) `FOREACH_DIRENT(de, d, goto fail)`
  - `DEFAULT_MAX_USE_LOWER` (macro, line 18)
  - `DEFAULT_MAX_USE_UPPER` (macro, line 20)
  - `DEFAULT_KEEP_FREE_UPPER` (macro, line 21)
  - `DEFAULT_KEEP_FREE` (macro, line 22)

## src/coredump/coredump-vacuum.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/coredump/coredump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 12) `static int run(int argc, char *argv[])`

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
  - `SHORT_BUS_CALL_TIMEOUT_USEC` (macro, line 56)
  - `RETRIEVE` (macro, line 464)

## src/coredump/test-coredump-vacuum.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 5) `int main(int argc, char *argv[])`
