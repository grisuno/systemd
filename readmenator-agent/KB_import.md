# Subsystem: import

## src/import/curl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `curl_glue_check_finished` (function, line 14) `static void curl_glue_check_finished(CurlGlue *g)`
  - `curl_glue_on_io` (function, line 39) `static int curl_glue_on_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `curl_glue_socket_callback` (function, line 62) `static int curl_glue_socket_callback(CURL *curl, curl_socket_t s, int action, void *userdata, voi...`
  - `curl_glue_on_timer` (function, line 123) `static int curl_glue_on_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `curl_glue_timer_callback` (function, line 137) `static int curl_glue_timer_callback(CURLM *curl, long timeout_ms, void *userdata)`
  - `curl_glue_on_defer` (function, line 175) `static int curl_glue_on_defer(sd_event_source *s, void *userdata)`
  - `curl_glue_unref` (function, line 184) `CurlGlue *curl_glue_unref(CurlGlue *g)`
  - `curl_glue_new` (function, line 204) `int curl_glue_new(CurlGlue **glue, sd_event *event)`
  - `curl_glue_make` (function, line 254) `int curl_glue_make(CURL **ret, const char *url, void *userdata)`
  - `curl_glue_add` (function, line 301) `int curl_glue_add(CurlGlue *g, CURL *c)`
  - `curl_glue_remove_and_free` (function, line 311) `void curl_glue_remove_and_free(CurlGlue *g, CURL *c)`
  - `curl_slist_new` (function, line 323) `struct curl_slist *curl_slist_new(const char *first, ...)`
  - `curl_header_strdup` (function, line 358) `int curl_header_strdup(const void *contents, size_t sz, const char *field, char **value)`
  - `curl_parse_http_time` (function, line 389) `int curl_parse_http_time(const char *t, usec_t *ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/import/curl-util.h`, `src/systemd/sd-event.h`

## src/import/curl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CurlGlue` (struct, line 10)
  - `CurlGlue` (type_alias, line 7) `typedef struct CurlGlue CurlGlue;`
  - `curl_glue_new` (function, line 21) `int curl_glue_new(CurlGlue **glue, sd_event *event);`
  - `curl_glue_unref` (function, line 22) `CurlGlue* curl_glue_unref(CurlGlue *glue);`
  - `curl_glue_make` (function, line 26) `int curl_glue_make(CURL **ret, const char *url, void *userdata);`
  - `curl_glue_add` (function, line 27) `int curl_glue_add(CurlGlue *g, CURL *c);`
  - `curl_glue_remove_and_free` (function, line 28) `void curl_glue_remove_and_free(CurlGlue *g, CURL *c);`
  - `curl_header_strdup` (function, line 31) `int curl_header_strdup(const void *contents, size_t sz, const char *field, char **value);`
  - `curl_parse_http_time` (function, line 32) `int curl_parse_http_time(const char *t, usec_t *ret);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/curl-util.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`

## src/import/export-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawExport` (struct, line 24)
  - `raw_export_unref` (function, line 56) `RawExport *raw_export_unref(RawExport *e)`
  - `raw_export_new` (function, line 73) `int raw_export_new(
                RawExport **ret,
                sd_event *event,
           ...`
  - `raw_export_report_progress` (function, line 110) `static void raw_export_report_progress(RawExport *e)`
  - `raw_export_process` (function, line 140) `static int raw_export_process(RawExport *e)`
  - `raw_export_on_output` (function, line 244) `static int raw_export_on_output(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `raw_export_on_defer` (function, line 250) `static int raw_export_on_defer(sd_event_source *s, void *userdata)`
  - `reflink_snapshot` (function, line 256) `static int reflink_snapshot(int fd, const char *path)`
  - `raw_export_start` (function, line 283) `int raw_export_start(RawExport *e, const char *path, int fd, ImportCompressType compress)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/export-raw.h`, `src/import/import-common.h`, `src/shared/copy.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/export-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawExport` (type_alias, line 6) `typedef struct RawExport RawExport;`
  - `raw_export_new` (function, line 11) `int raw_export_new(RawExport **ret, sd_event *event, RawExportFinished on_finished, void *userdata);`
  - `raw_export_unref` (function, line 12) `RawExport* raw_export_unref(RawExport *e);`
  - `raw_export_start` (function, line 16) `int raw_export_start(RawExport *e, const char *path, int fd, ImportCompressType compress);`
- Depends on: `src/import/import-compress.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.c`, `src/import/export.c`

## src/import/export-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarExport` (struct, line 25)
  - `tar_export_unref` (function, line 64) `TarExport *tar_export_unref(TarExport *e)`
  - `tar_export_new` (function, line 88) `int tar_export_new(
                TarExport **ret,
                sd_event *event,
           ...`
  - `tar_export_report_progress` (function, line 129) `static void tar_export_report_progress(TarExport *e)`
  - `tar_export_finish` (function, line 163) `static int tar_export_finish(TarExport *e)`
  - `tar_export_process` (function, line 185) `static int tar_export_process(TarExport *e)`
  - `tar_export_on_output` (function, line 269) `static int tar_export_on_output(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `tar_export_on_defer` (function, line 275) `static int tar_export_on_defer(sd_event_source *s, void *userdata)`
  - `tar_export_start` (function, line 281) `int tar_export_start(
                TarExport *e,
                const char *path,
           ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/export-tar.h`, `src/import/import-common.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/export-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarExport` (type_alias, line 7) `typedef struct TarExport TarExport;`
  - `tar_export_new` (function, line 12) `int tar_export_new(TarExport **ret, sd_event *event, TarExportFinished on_finished, void *userdata);`
  - `tar_export_unref` (function, line 13) `TarExport* tar_export_unref(TarExport *e);`
  - `tar_export_start` (function, line 17) `int tar_export_start(TarExport *e, const char *path, int fd, ImportCompressType compress, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/import/import-compress.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/export-tar.c`, `src/import/export.c`

## src/import/export.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `determine_compression_from_filename` (function, line 29) `static void determine_compression_from_filename(const char *p)`
  - `on_tar_finished` (function, line 51) `static void on_tar_finished(TarExport *export, int error, void *userdata)`
  - `verb_export_tar` (function, line 61) `static int verb_export_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 132) `static void on_raw_finished(RawExport *export, int error, void *userdata)`
  - `verb_export_raw` (function, line 142) `static int verb_export_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 205) `static int help(void)`
  - `verb_help` (function, line 228) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 232) `static int parse_argv(int argc, char *argv[])`
  - `export_main` (function, line 302) `static int export_main(int argc, char *argv[])`
  - `run` (function, line 313) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/import/export-raw.h`, `src/import/export-tar.h`, `src/import/import-common.h`, `src/include/musl/getopt.h`, `src/shared/discover-image.h`, `src/shared/main-func.h`, `src/shared/verbs.h`, `src/systemd/sd-event.h`

## src/import/import-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `import_fork_tar_x` (function, line 28) `int import_fork_tar_x(int tree_fd, int userns_fd, PidRef *ret_pid)`
  - `import_fork_tar_c` (function, line 95) `int import_fork_tar_c(int tree_fd, int userns_fd, PidRef *ret_pid)`
  - `import_mangle_os_tree_fd` (function, line 155) `int import_mangle_os_tree_fd(int tree_fd, int userns_fd, ImportFlags flags)`
  - `FOREACH_DIRENT_ALL` (function, line 260) `FOREACH_DIRENT_ALL(de, cd, return log_error_errno(errno, "Failed to iterate through directory '%s...`
  - `import_mangle_os_tree` (function, line 284) `int import_mangle_os_tree(const char *path, int userns_fd, ImportFlags flags)`
  - `import_mangle_os_tree_fd_foreign` (function, line 294) `int import_mangle_os_tree_fd_foreign(
                int tree_fd,
                int userns_fd)`
  - `import_validate_local` (function, line 338) `bool import_validate_local(const char *name, ImportFlags flags)`
  - `interrupt_signal_handler` (function, line 349) `static int interrupt_signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *...`
  - `import_allocate_event_with_signals` (function, line 355) `int import_allocate_event_with_signals(sd_event **ret)`
  - `import_make_foreign_userns` (function, line 372) `int import_make_foreign_userns(int *userns_fd)`
  - `import_remove_tree` (function, line 388) `int import_remove_tree(const char *path, int *userns_fd, ImportFlags flags)`
- Depends on: `src/basic/capability-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`, `src/shared/dissect-image.h`, `src/shared/libarchive-util.h`, `src/shared/nsresource.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/tar-util.h`, `src/systemd/sd-event.h`

## src/import/import-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImportFlags` (enum, line 6)
  - `import_fork_tar_c` (function, line 38) `int import_fork_tar_c(int tree_fd, int userns_fd, PidRef *ret_pid);`
  - `import_fork_tar_x` (function, line 39) `int import_fork_tar_x(int tree_fd, int userns_fd, PidRef *ret_pid);`
  - `import_mangle_os_tree_fd` (function, line 41) `int import_mangle_os_tree_fd(int tree_fd, int userns_fd, ImportFlags flags);`
  - `import_mangle_os_tree` (function, line 42) `int import_mangle_os_tree(const char *path, int userns_fd, ImportFlags flags);`
  - `import_mangle_os_tree_fd_foreign` (function, line 43) `int import_mangle_os_tree_fd_foreign(int tree_fd, int userns_fd);`
  - `import_validate_local` (function, line 45) `bool import_validate_local(const char *name, ImportFlags flags);`
  - `import_allocate_event_with_signals` (function, line 47) `int import_allocate_event_with_signals(sd_event **ret);`
  - `import_make_foreign_userns` (function, line 49) `int import_make_foreign_userns(int *userns_fd);`
  - `import_remove_tree` (function, line 51) `int import_remove_tree(const char *path, int *userns_fd, ImportFlags flags);`
  - `IMPORT_BUFFER_SIZE` (macro, line 53) `#define IMPORT_BUFFER_SIZE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export-tar.h`, `src/import/export.c`, `src/import/import-common.c`, `src/import/import-compress.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-raw.h`, `src/import/import-tar.c`, `src/import/import-tar.h`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/pull-common.h`, `src/import/pull-oci.h`, `src/import/pull-raw.c`, `src/import/pull-raw.h`, `src/import/pull-tar.h`, `src/import/pull.c`

## src/import/import-compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `import_compress_free` (function, line 11) `void import_compress_free(ImportCompress *c)`
  - `import_uncompress_detect` (function, line 43) `int import_uncompress_detect(ImportCompress *c, const void *data, size_t size)`
  - `import_uncompress_force_off` (function, line 113) `void import_uncompress_force_off(ImportCompress *c)`
  - `import_uncompress` (function, line 120) `int import_uncompress(ImportCompress *c, const void *data, size_t size, ImportCompressCallback ca...`
  - `import_compress_init` (function, line 255) `int import_compress_init(ImportCompress *c, ImportCompressType t)`
  - `enlarge_buffer` (function, line 317) `static int enlarge_buffer(void **buffer, size_t *buffer_size, size_t *buffer_allocated)`
  - `import_compress` (function, line 335) `int import_compress(ImportCompress *c, const void *data, size_t size, void **buffer, size_t *buff...`
  - `import_compress_finish` (function, line 478) `int import_compress_finish(ImportCompress *c, void **buffer, size_t *buffer_size, size_t *buffer_...`
- Depends on: `src/basic/log.h`, `src/basic/string-table.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/import/import-compress.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImportCompress` (struct, line 26)
  - `ImportCompressType` (enum, line 15)
  - `type` (type_alias, line 25) `typedef struct ImportCompress { ImportCompressType type;`
  - `import_compress_free` (function, line 44) `void import_compress_free(ImportCompress *c);`
  - `import_uncompress_detect` (function, line 46) `int import_uncompress_detect(ImportCompress *c, const void *data, size_t size);`
  - `import_uncompress_force_off` (function, line 47) `void import_uncompress_force_off(ImportCompress *c);`
  - `import_uncompress` (function, line 48) `int import_uncompress(ImportCompress *c, const void *data, size_t size, ImportCompressCallback callback, void *userdata);`
  - `import_compress_init` (function, line 50) `int import_compress_init(ImportCompress *c, ImportCompressType t);`
  - `import_compress` (function, line 51) `int import_compress(ImportCompress *c, const void *data, size_t size, void **buffer, size_t *buffer_size, size_t *buffer_allocated);`
  - `import_compress_finish` (function, line 52) `int import_compress_finish(ImportCompress *c, void **buffer, size_t *buffer_size, size_t *buffer_allocated);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.h`, `src/import/export-tar.h`, `src/import/import-compress.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-job.h`

## src/import/import-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ProgressInfo` (struct, line 44)
  - `limit` (type_alias, line 43) `typedef struct ProgressInfo { RateLimit limit;`
  - `progress_info_free` (function, line 53) `static void progress_info_free(ProgressInfo *p)`
  - `progress_show` (function, line 57) `static void progress_show(ProgressInfo *p)`
  - `progress_path` (function, line 84) `static int progress_path(const char *path, const struct stat *st, void *userdata)`
  - `progress_bytes` (function, line 98) `static int progress_bytes(uint64_t nbytes, uint64_t bps, void *userdata)`
  - `verb_import_fs` (function, line 110) `static int verb_import_fs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 268) `static int help(void)`
  - `verb_help` (function, line 298) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 302) `static int parse_argv(int argc, char *argv[])`
  - `import_fs_main` (function, line 419) `static int import_fs_main(int argc, char *argv[])`
  - `run` (function, line 430) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/ratelimit.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/include/musl/getopt.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/parse-argument.h`, `src/shared/rm-rf.h`, `src/shared/verbs.h`

## src/import/import-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Transfer` (struct, line 26)
  - `class` (type_alias, line 25) `typedef struct Transfer { ImageClass class;`
  - `transfer_destroy_many` (function, line 42) `static void transfer_destroy_many(Transfer *transfers, size_t n)`
  - `FOREACH_ARRAY` (function, line 43) `FOREACH_ARRAY(t, transfers, n)`
  - `parse_pull_expression` (function, line 56) `static int parse_pull_expression(const char *v)`
  - `parse_proc_cmdline_item` (function, line 235) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 265) `static int parse_credentials(void)`
  - `transfer_get_local_path` (function, line 301) `static char *transfer_get_local_path(const Transfer *t)`
  - `transfer_generate` (function, line 318) `static int transfer_generate(const Transfer *t)`
  - `generate` (function, line 417) `static int generate(void)`
  - `run` (function, line 426) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/creds-util.h`, `src/shared/discover-image.h`, `src/shared/generator.h`, `src/shared/import-util.h`, `src/shared/specifier.h`, `src/shared/web-util.h`, `src/systemd/sd-json.h`

## src/import/import-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawImport` (struct, line 29)
  - `raw_import_unref` (function, line 66) `RawImport* raw_import_unref(RawImport *i)`
  - `raw_import_new` (function, line 86) `int raw_import_new(
                RawImport **ret,
                sd_event *event,
           ...`
  - `raw_import_report_progress` (function, line 132) `static void raw_import_report_progress(RawImport *i)`
  - `raw_import_maybe_convert_qcow2` (function, line 166) `static int raw_import_maybe_convert_qcow2(RawImport *i)`
  - `raw_import_finish` (function, line 212) `static int raw_import_finish(RawImport *i)`
  - `raw_import_open_disk` (function, line 266) `static int raw_import_open_disk(RawImport *i)`
  - `raw_import_try_reflink` (function, line 323) `static int raw_import_try_reflink(RawImport *i)`
  - `raw_import_write` (function, line 356) `static int raw_import_write(const void *p, size_t sz, void *userdata)`
  - `raw_import_process` (function, line 405) `static int raw_import_process(RawImport *i)`
  - `raw_import_on_input` (function, line 485) `static int raw_import_on_input(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `raw_import_on_defer` (function, line 491) `static int raw_import_on_defer(sd_event_source *s, void *userdata)`
  - `raw_import_start` (function, line 497) `int raw_import_start(
                RawImport *i,
                int fd,
                const...`
  - `thing` (function, line 281) `* existing thing (i.e. are not the sole thing stored in the file), in which case we will * neither truncate nor create. */ i->output_fd = open(i->local, O_RDWR|O_NOCTTY|O_CLOEXEC|(i->offset == UINT64_`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/import/import-raw.h`, `src/import/qcow2-util.h`, `src/shared/copy.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/import-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawImport` (type_alias, line 6) `typedef struct RawImport RawImport;`
  - `raw_import_new` (function, line 11) `int raw_import_new(RawImport **ret, sd_event *event, const char *image_root, RawImportFinished on_finished, void *userdata);`
  - `raw_import_unref` (function, line 12) `RawImport* raw_import_unref(RawImport *i);`
  - `raw_import_start` (function, line 16) `int raw_import_start(RawImport *i, int fd, const char *local, uint64_t offset, uint64_t size_max, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/import-raw.c`, `src/import/import.c`

## src/import/import-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarImport` (struct, line 34)
  - `tar_import_unref` (function, line 71) `TarImport* tar_import_unref(TarImport *i)`
  - `tar_import_new` (function, line 98) `int tar_import_new(
                TarImport **ret,
                sd_event *event,
           ...`
  - `tar_import_report_progress` (function, line 146) `static void tar_import_report_progress(TarImport *i)`
  - `tar_import_finish` (function, line 180) `static int tar_import_finish(TarImport *i)`
  - `tar_import_fork_tar` (function, line 221) `static int tar_import_fork_tar(TarImport *i)`
  - `tar_import_write` (function, line 311) `static int tar_import_write(const void *p, size_t sz, void *userdata)`
  - `tar_import_process` (function, line 324) `static int tar_import_process(TarImport *i)`
  - `tar_import_on_input` (function, line 397) `static int tar_import_on_input(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `tar_import_on_defer` (function, line 403) `static int tar_import_on_defer(sd_event_source *s, void *userdata)`
  - `tar_import_start` (function, line 409) `int tar_import_start(TarImport *i, int fd, const char *local, ImportFlags flags)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/import/import-tar.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/import/import-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarImport` (type_alias, line 6) `typedef struct TarImport TarImport;`
  - `tar_import_new` (function, line 11) `int tar_import_new(TarImport **ret, sd_event *event, const char *image_root, TarImportFinished on_finished, void *userdata);`
  - `tar_import_unref` (function, line 12) `TarImport* tar_import_unref(TarImport *i);`
  - `tar_import_start` (function, line 16) `int tar_import_start(TarImport *i, int fd, const char *local, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/import-tar.c`, `src/import/import.c`

## src/import/import.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_local` (function, line 37) `static int normalize_local(const char *local, char **ret)`
  - `open_source` (function, line 90) `static int open_source(const char *path, const char *local, int *ret_open_fd)`
  - `on_tar_finished` (function, line 131) `static void on_tar_finished(TarImport *import, int error, void *userdata)`
  - `verb_import_tar` (function, line 141) `static int verb_import_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 200) `static void on_raw_finished(RawImport *import, int error, void *userdata)`
  - `verb_import_raw` (function, line 210) `static int verb_import_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 271) `static int help(void)`
  - `verb_help` (function, line 306) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 310) `static int parse_argv(int argc, char *argv[])`
  - `import_main` (function, line 482) `static int import_main(int argc, char *argv[])`
  - `parse_env` (function, line 493) `static void parse_env(void)`
  - `run` (function, line 518) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/import/import-raw.h`, `src/import/import-tar.h`, `src/include/musl/getopt.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/verbs.h`, `src/systemd/sd-event.h`

## src/import/importctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 84)
  - `settle_image_class` (function, line 53) `static int settle_image_class(void)`
  - `match_log_message` (function, line 89) `static int match_log_message(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `match_progress_update` (function, line 120) `static int match_progress_update(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `match_transfer_removed` (function, line 141) `static int match_transfer_removed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `transfer_signal_handler` (function, line 165) `static int transfer_signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `transfer_image_common` (function, line 181) `static int transfer_image_common(sd_bus *bus, sd_bus_message *m)`
  - `verb_import_tar` (function, line 264) `static int verb_import_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_raw` (function, line 343) `static int verb_import_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_fs` (function, line 422) `static int verb_import_fs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `determine_compression_from_filename` (function, line 492) `static void determine_compression_from_filename(const char *p)`
  - `verb_export_tar` (function, line 509) `static int verb_export_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_export_raw` (function, line 568) `static int verb_export_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_tar` (function, line 627) `static int verb_pull_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_raw` (function, line 700) `static int verb_pull_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_oci` (function, line 773) `static int verb_pull_oci(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_transfers` (function, line 828) `static int verb_list_transfers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_cancel_transfer` (function, line 932) `static int verb_cancel_transfer(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 954) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 1051) `static int help(void)`
  - `verb_help` (function, line 1115) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1119) `static int parse_argv(int argc, char *argv[])`
  - `importctl_main` (function, line 1299) `static int importctl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 1320) `static int run(int argc, char *argv[])`
  - `PROGRESS_PREFIX` (macro, line 51) `#define PROGRESS_PREFIX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/import/import-common.h`, `src/import/oci-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/discover-image.h`, `src/shared/format-table.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/import/importd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Transfer` (struct, line 67)
  - `Manager` (struct, line 103)
  - `p` (struct, line 1818)
  - `p` (struct, line 1867)
  - `TransferType` (enum, line 54)
  - `Manager` (type_alias, line 51) `typedef struct Manager Manager;`
  - `transfer_unref` (function, line 137) `static Transfer *transfer_unref(Transfer *t)`
  - `transfer_new` (function, line 166) `static int transfer_new(Manager *m, Transfer **ret)`
  - `transfer_percent_as_double` (function, line 210) `static double transfer_percent_as_double(Transfer *t)`
  - `transfer_send_log_line` (function, line 219) `static void transfer_send_log_line(Transfer *t, const char *line)`
  - `transfer_send_progress_update` (function, line 250) `static void transfer_send_progress_update(Transfer *t)`
  - `transfer_send_logs` (function, line 279) `static void transfer_send_logs(Transfer *t, bool flush)`
  - `transfer_finalize` (function, line 334) `static int transfer_finalize(Transfer *t, bool success)`
  - `transfer_cancel` (function, line 367) `static int transfer_cancel(Transfer *t)`
  - `transfer_on_pid` (function, line 380) `static int transfer_on_pid(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `transfer_on_log` (function, line 404) `static int transfer_on_log(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `transfer_start` (function, line 428) `static int transfer_start(Transfer *t)`
  - `manager_unref` (function, line 630) `static Manager *manager_unref(Manager *m)`
  - `manager_on_notify` (function, line 656) `static int manager_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_new` (function, line 697) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_find` (function, line 747) `static Transfer *manager_find(Manager *m, TransferType type, const char *remote)`
  - `method_import_tar_or_raw` (function, line 761) `static int method_import_tar_or_raw(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_import_fs` (function, line 866) `static int method_import_fs(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_export_tar_or_raw` (function, line 964) `static int method_export_tar_or_raw(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_pull_tar_or_raw_or_oci` (function, line 1064) `static int method_pull_tar_or_raw_or_oci(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_list_transfers` (function, line 1208) `static int method_list_transfers(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1249) `HASHMAP_FOREACH(t, m->transfers)`
  - `method_cancel` (function, line 1286) `static int method_cancel(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_cancel_transfer` (function, line 1310) `static int method_cancel_transfer(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_list_images` (function, line 1346) `static int method_list_images(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1396) `HASHMAP_FOREACH(i, images)`
  - `property_get_progress` (function, line 1423) `static int property_get_progress(
                sd_bus *bus,
                const char *path,
...`
  - `transfer_object_find` (function, line 1443) `static int transfer_object_find(
                sd_bus *bus,
                const char *path,
 ...`
  - `transfer_node_enumerator` (function, line 1478) `static int transfer_node_enumerator(
                sd_bus *bus,
                const char *pat...`
  - `HASHMAP_FOREACH` (function, line 1494) `HASHMAP_FOREACH(t, m->transfers)`
  - `manager_connect_bus` (function, line 1751) `static int manager_connect_bus(Manager *m)`
  - `make_transfer_json` (function, line 1798) `static int make_transfer_json(Transfer *t, sd_json_variant **ret)`
  - `vl_method_list_transfers` (function, line 1816) `static int vl_method_list_transfers(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `HASHMAP_FOREACH` (function, line 1845) `HASHMAP_FOREACH(t, m->transfers)`
  - `vl_method_pull` (function, line 1865) `static int vl_method_pull(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `manager_connect_varlink` (function, line 1994) `static int manager_connect_varlink(Manager *m)`
  - `manager_check_idle` (function, line 2047) `static bool manager_check_idle(void *userdata)`
  - `manager_parse_env` (function, line 2055) `static void manager_parse_env(Manager *m)`
  - `run` (function, line 2077) `static int run(int argc, char *argv[])`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 1440) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, transfer_type, TransferType);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 1796) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_image_class, ImageClass, image_class_from_string);`
  - `TRANSFERS_MAX` (macro, line 122) `#define TRANSFERS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/import/import-common.h`, `src/import/oci-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/notify-recv.h`, `src/shared/service-util.h`, `src/shared/varlink-io.systemd.Import.h`, `src/shared/varlink-io.systemd.service.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`

## src/import/oci-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `oci_image_is_valid` (function, line 20) `bool oci_image_is_valid(const char *n)`
  - `oci_registry_is_valid` (function, line 51) `int oci_registry_is_valid(const char *n)`
  - `oci_tag_is_valid` (function, line 73) `bool oci_tag_is_valid(const char *n)`
  - `oci_ref_parse` (function, line 94) `int oci_ref_parse(
                const char *ref,
                char **ret_registry,
        ...`
  - `oci_ref_normalize` (function, line 151) `int oci_ref_normalize(char **protocol, char **registry, char **image, char **tag)`
  - `oci_digest_string` (function, line 308) `char* oci_digest_string(const struct iovec *iovec)`
  - `oci_make_manifest_url` (function, line 318) `int oci_make_manifest_url(
                const char *protocol,
                const char *repo...`
  - `oci_make_blob_url` (function, line 339) `int oci_make_blob_url(
                const char *protocol,
                const char *reposito...`
  - `urlescape` (function, line 381) `char* urlescape(const char *s)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/import/oci-util.h`, `src/include/musl/string.h`, `src/shared/dns-domain.h`, `src/systemd/sd-json.h`

## src/import/oci-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `oci_ref_valid` (function, line 12) `static inline int oci_ref_valid(const char *ref)`
  - `oci_image_is_valid` (function, line 6) `bool oci_image_is_valid(const char *n);`
  - `oci_registry_is_valid` (function, line 7) `int oci_registry_is_valid(const char *n);`
  - `oci_tag_is_valid` (function, line 8) `bool oci_tag_is_valid(const char *n);`
  - `oci_ref_parse` (function, line 10) `int oci_ref_parse(const char *ref, char **ret_registry, char **ret_image, char **ret_tag);`
  - `oci_ref_normalize` (function, line 22) `int oci_ref_normalize(char **protocol, char **registry, char **image, char **tag);`
  - `oci_digest_string` (function, line 24) `char* oci_digest_string(const struct iovec *iovec);`
  - `oci_make_manifest_url` (function, line 26) `int oci_make_manifest_url(const char *protocol, const char *repository, const char *image, const char *tag, char **ret);`
  - `oci_make_blob_url` (function, line 27) `int oci_make_blob_url(const char *protocol, const char *repository, const char *image, const struct iovec *digest, char **ret);`
  - `urlescape` (function, line 31) `char* urlescape(const char *s);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/import/pull-oci.c`, `src/import/pull.c`, `src/import/test-oci-util.c`

## src/import/pull-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pull_find_old_etags` (function, line 29) `int pull_find_old_etags(
                const char *url,
                const char *image_root,...`
  - `FOREACH_DIRENT_ALL` (function, line 59) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `hash_url` (function, line 111) `static int hash_url(const char *url, char **ret)`
  - `pull_make_path` (function, line 124) `int pull_make_path(const char *url, const char *etag, const char *image_root, const char *prefix,...`
  - `pull_make_auxiliary_job` (function, line 170) `int pull_make_auxiliary_job(
                PullJob **ret,
                const char *url,
    ...`
  - `is_checksum_file` (function, line 218) `static bool is_checksum_file(const char *fn)`
  - `signature_style_from_filename` (function, line 227) `static SignatureStyle signature_style_from_filename(const char *fn)`
  - `pull_make_verification_jobs` (function, line 248) `int pull_make_verification_jobs(
                PullJob **ret_checksum_job,
                Pull...`
  - `verify_one` (function, line 335) `static int verify_one(PullJob *checksum_job, PullJob *job)`
  - `FOREACH_STRING` (function, line 374) `FOREACH_STRING(separator,
                       " *", /* separator for binary mode */
          ...`
  - `verify_gpg` (function, line 401) `static int verify_gpg(
                const struct iovec *payload,
                const struct ...`
  - `pull_verify` (function, line 521) `int pull_verify(ImportVerify verify,
                PullJob *main_job,
                PullJob *...`
  - `FOREACH_ARGUMENT` (function, line 566) `FOREACH_ARGUMENT(j, main_job, settings_job, roothash_job, roothash_signature_job, verity_job)`
  - `verification_style_from_url` (function, line 594) `int verification_style_from_url(const char *url, VerificationStyle *ret)`
  - `pull_job_restart_with_sha256sum` (function, line 620) `int pull_job_restart_with_sha256sum(PullJob *j, char **ret)`
  - `signature_style_from_url` (function, line 648) `int signature_style_from_url(const char *url, SignatureStyle *ret, char **ret_filename)`
  - `pull_job_restart_with_signature` (function, line 672) `int pull_job_restart_with_signature(PullJob *j, char **ret)`
  - `pull_validate_local` (function, line 729) `bool pull_validate_local(const char *name, ImportFlags flags)`
  - `pull_url_needs_checksum` (function, line 737) `int pull_url_needs_checksum(const char *url)`
  - `FILENAME_ESCAPE` (macro, line 26) `#define FILENAME_ESCAPE`
  - `HASH_URL_THRESHOLD_LENGTH` (macro, line 27) `#define HASH_URL_THRESHOLD_LENGTH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/shared/rm-rf.h`, `src/shared/web-util.h`, `src/systemd/sd-id128.h`

## src/import/pull-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VerificationStyle` (enum, line 57)
  - `SignatureStyle` (enum, line 66)
  - `CurlGlue` (type_alias, line 8) `typedef struct CurlGlue CurlGlue;`
  - `PullJob` (type_alias, line 10) `typedef struct PullJob PullJob;`
  - `pull_find_old_etags` (function, line 12) `int pull_find_old_etags( const char *url, const char *root, int dt, const char *prefix, const char *suffix, char ***etags);`
  - `pull_make_path` (function, line 20) `int pull_make_path( const char *url, const char *etag, const char *image_root, const char *prefix, const char *suffix, char **ret);`
  - `pull_make_auxiliary_job` (function, line 28) `int pull_make_auxiliary_job( PullJob **ret, const char *url, int (*strip_suffixes)(const char *name, char **ret), const char *suffix, ImportVerify verify, CurlGlue *glue, PullJobOpenDisk on_open_disk,`
  - `pull_make_verification_jobs` (function, line 38) `int pull_make_verification_jobs( PullJob **ret_checksum_job, PullJob **ret_signature_job, ImportVerify verify, const char *url, CurlGlue *glue, PullJobFinished on_finished, void *userdata);`
  - `pull_verify` (function, line 47) `int pull_verify( ImportVerify verify, PullJob *main_job, PullJob *checksum_job, PullJob *signature_job, PullJob *settings_job, PullJob *roothash_job, PullJob *roothash_signature_job, PullJob *verity_j`
  - `verification_style_from_url` (function, line 64) `int verification_style_from_url(const char *url, VerificationStyle *ret);`
  - `signature_style_from_url` (function, line 75) `int signature_style_from_url(const char *url, SignatureStyle *ret, char **ret_filename);`
  - `pull_job_restart_with_sha256sum` (function, line 77) `int pull_job_restart_with_sha256sum(PullJob *job, char **ret);`
  - `pull_job_restart_with_signature` (function, line 78) `int pull_job_restart_with_signature(PullJob *job, char **ret);`
  - `pull_validate_local` (function, line 80) `bool pull_validate_local(const char *name, ImportFlags flags);`
  - `pull_url_needs_checksum` (function, line 82) `int pull_url_needs_checksum(const char *url);`
- Depends on: `src/import/import-common.h`, `src/import/pull-job.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`

## src/import/pull-job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `http_status_ok` (function, line 23) `static int http_status_ok(CURLcode status)`
  - `http_status_etag_exists` (function, line 28) `static int http_status_etag_exists(CURLcode status)`
  - `http_status_need_authentication` (function, line 33) `static int http_status_need_authentication(CURLcode status)`
  - `pull_job_close_disk_fd` (function, line 37) `void pull_job_close_disk_fd(PullJob *j)`
  - `pull_job_unref` (function, line 47) `PullJob* pull_job_unref(PullJob *j)`
  - `pull_job_description` (function, line 77) `static const char* pull_job_description(PullJob *j)`
  - `pull_job_finish` (function, line 83) `static void pull_job_finish(PullJob *j, int ret)`
  - `pull_job_restart` (function, line 102) `int pull_job_restart(PullJob *j, const char *new_url)`
  - `pull_job_content_length_effective` (function, line 151) `static uint64_t pull_job_content_length_effective(PullJob *j)`
  - `pull_job_curl_on_finished` (function, line 160) `void pull_job_curl_on_finished(CurlGlue *g, CURL *curl, CURLcode result)`
  - `pull_job_write_uncompressed` (function, line 368) `static int pull_job_write_uncompressed(const void *p, size_t sz, void *userdata)`
  - `pull_job_write_compressed` (function, line 428) `static int pull_job_write_compressed(PullJob *j, const struct iovec *data)`
  - `pull_job_open_disk` (function, line 465) `static int pull_job_open_disk(PullJob *j)`
  - `pull_job_detect_compression` (function, line 500) `static int pull_job_detect_compression(PullJob *j)`
  - `pull_job_write_callback` (function, line 529) `static size_t pull_job_write_callback(void *contents, size_t size, size_t nmemb, void *userdata)`
  - `pull_job_header_callback` (function, line 574) `static size_t pull_job_header_callback(void *contents, size_t size, size_t nmemb, void *userdata)`
  - `pull_job_progress_callback` (function, line 695) `static int pull_job_progress_callback(void *userdata, curl_off_t dltotal, curl_off_t dlnow, curl_...`
  - `pull_job_new` (function, line 734) `int pull_job_new(
                PullJob **ret,
                const char *url,
               ...`
  - `pull_job_add_request_header` (function, line 776) `int pull_job_add_request_header(PullJob *j, const char *hdr)`
  - `pull_job_begin` (function, line 797) `int pull_job_begin(PullJob *j)`
  - `pull_job_set_accept` (function, line 860) `int pull_job_set_accept(PullJob *j, char * const *l)`
  - `pull_job_set_bearer_token` (function, line 877) `int pull_job_set_bearer_token(PullJob *j, const char *token)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/time-util.h`, `src/basic/xattr-util.h`, `src/import/curl-util.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/include/override/fcntl.h`, `src/include/override/sys/xattr.h`

## src/import/pull-job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PullJob` (struct, line 32)
  - `PullJobState` (enum, line 20)
  - `CurlGlue` (type_alias, line 10) `typedef struct CurlGlue CurlGlue;`
  - `PullJob` (type_alias, line 12) `typedef struct PullJob PullJob;`
  - `state` (type_alias, line 31) `typedef struct PullJob { PullJobState state;`
  - `pull_job_new` (function, line 94) `int pull_job_new(PullJob **ret, const char *url, CurlGlue *glue, void *userdata);`
  - `pull_job_unref` (function, line 95) `PullJob* pull_job_unref(PullJob *job);`
  - `pull_job_begin` (function, line 97) `int pull_job_begin(PullJob *j);`
  - `pull_job_curl_on_finished` (function, line 99) `void pull_job_curl_on_finished(CurlGlue *g, CURL *curl, CURLcode result);`
  - `pull_job_close_disk_fd` (function, line 101) `void pull_job_close_disk_fd(PullJob *j);`
  - `pull_job_add_request_header` (function, line 103) `int pull_job_add_request_header(PullJob *j, const char *hdr);`
  - `pull_job_set_accept` (function, line 104) `int pull_job_set_accept(PullJob *j, char * const *l);`
  - `pull_job_set_bearer_token` (function, line 105) `int pull_job_set_bearer_token(PullJob *j, const char *token);`
  - `pull_job_restart` (function, line 107) `int pull_job_restart(PullJob *j, const char *new_url);`
  - `PULL_JOB_IS_COMPLETE` (macro, line 30) `#define PULL_JOB_IS_COMPLETE(j)`
- Depends on: `src/import/import-compress.h`, `src/shared/openssl-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-common.c`, `src/import/pull-common.h`, `src/import/pull-job.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`

## src/import/pull-oci.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `OciPull` (struct, line 48)
  - `OciLayerState` (struct, line 82)
  - `OciIndexEntry` (struct, line 228)
  - `OciManifestLayer` (struct, line 522)
  - `OciManifestConfig` (struct, line 653)
  - `OciConfiguration` (struct, line 900)
  - `OciProgress` (enum, line 41)
  - `oci_layer_state_free` (function, line 97) `static OciLayerState* oci_layer_state_free(OciLayerState *st)`
  - `oci_pull_unref` (function, line 119) `OciPull* oci_pull_unref(OciPull *i)`
  - `oci_pull_new` (function, line 151) `int oci_pull_new(
                OciPull **ret,
                sd_event *event,
               ...`
  - `pull_job_payload_as_json_object` (function, line 203) `static int pull_job_payload_as_json_object(PullJob *j, sd_json_variant **ret)`
  - `oci_index_entry_done` (function, line 238) `static void oci_index_entry_done(OciIndexEntry *entry)`
  - `oci_index_entry_match` (function, line 249) `static bool oci_index_entry_match(OciIndexEntry *entry)`
  - `json_dispatch_oci_digest` (function, line 261) `static int json_dispatch_oci_digest(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `json_dispatch_oci_platform` (function, line 289) `static int json_dispatch_oci_platform(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `json_dispatch_oci_index_entry` (function, line 304) `static int json_dispatch_oci_index_entry(sd_json_variant *v, OciIndexEntry *entry)`
  - `oci_pull_redirect_manifest` (function, line 331) `static int oci_pull_redirect_manifest(OciPull *i, const OciIndexEntry *entry)`
  - `oci_pull_process_index` (function, line 383) `static int oci_pull_process_index(OciPull *i, PullJob *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 423) `JSON_VARIANT_ARRAY_FOREACH(m, index_data.manifests)`
  - `oci_pull_job_on_open_disk` (function, line 449) `static int oci_pull_job_on_open_disk(PullJob *j)`
  - `oci_layer_state_free_wrapper` (function, line 518) `static void oci_layer_state_free_wrapper(void *p)`
  - `oci_manifest_layer_done` (function, line 528) `static void oci_manifest_layer_done(OciManifestLayer *layer)`
  - `oci_layer_dirname_for_digest` (function, line 535) `static int oci_layer_dirname_for_digest(struct iovec *iovec, char **ret)`
  - `oci_pull_queue_layer` (function, line 551) `static int oci_pull_queue_layer(OciPull *i, OciManifestLayer *layer)`
  - `json_dispatch_oci_manifest_layer` (function, line 625) `static int json_dispatch_oci_manifest_layer(sd_json_variant *v, OciManifestLayer *layer)`
  - `oci_manifest_config_done` (function, line 660) `static void oci_manifest_config_done(OciManifestConfig *config)`
  - `oci_pull_fetch_config` (function, line 668) `static int oci_pull_fetch_config(OciPull *i, OciManifestConfig *config)`
  - `json_dispatch_oci_manifest_config` (function, line 715) `static int json_dispatch_oci_manifest_config(sd_json_variant *v, OciManifestConfig *config)`
  - `oci_pull_fetch_layers` (function, line 751) `static int oci_pull_fetch_layers(OciPull *i)`
  - `oci_pull_process_manifest` (function, line 775) `static int oci_pull_process_manifest(OciPull *i, PullJob *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 836) `JSON_VARIANT_ARRAY_FOREACH(m, manifest_data.layers)`
  - `ORDERED_SET_FOREACH` (function, line 874) `ORDERED_SET_FOREACH(q, i->queued_layer_jobs)`
  - `oci_pull_is_done` (function, line 887) `static bool oci_pull_is_done(OciPull *i)`
  - `oci_configuration_done` (function, line 909) `static void oci_configuration_done(OciConfiguration *c)`
  - `print_pair_escaped` (function, line 919) `static int print_pair_escaped(FILE *f, const char *field, const char *value)`
  - `dispatch_unsupported` (function, line 936) `static int dispatch_unsupported(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_pull_save_nspawn_settings` (function, line 942) `static int oci_pull_save_nspawn_settings(OciPull *i)`
  - `STRV_FOREACH` (function, line 1028) `STRV_FOREACH(e, config_data.env)`
  - `STRV_FOREACH` (function, line 1043) `STRV_FOREACH(z, cmdline)`
  - `oci_pull_save_oci_config` (function, line 1077) `static int oci_pull_save_oci_config(OciPull *i)`
  - `oci_pull_save_mstack` (function, line 1109) `static int oci_pull_save_mstack(OciPull *i)`
  - `oci_pull_make_local` (function, line 1185) `static int oci_pull_make_local(OciPull *i)`
  - `oci_pull_work` (function, line 1211) `static int oci_pull_work(OciPull *i)`
  - `oci_pull_finish` (function, line 1231) `static void oci_pull_finish(OciPull *i, int r)`
  - `oci_pull_job_on_finished_layer` (function, line 1240) `static void oci_pull_job_on_finished_layer(PullJob *j)`
  - `oci_pull_job_on_finished_config` (function, line 1298) `static void oci_pull_job_on_finished_config(PullJob *j)`
  - `oci_pull_job_on_finished_bearer_token` (function, line 1326) `static void oci_pull_job_on_finished_bearer_token(PullJob *j)`
  - `make_bearer_token_url` (function, line 1379) `static int make_bearer_token_url(const char *realm, const char *service, const char *scope, char ...`
  - `oci_pull_process_authentication_challenge` (function, line 1401) `static int oci_pull_process_authentication_challenge(OciPull *i, const char *challenge)`
  - `STRV_FOREACH` (function, line 1432) `STRV_FOREACH(k, l)`
  - `FOREACH_ELEMENT` (function, line 1435) `FOREACH_ELEMENT(f, fields)`
  - `oci_pull_job_on_finished_manifest` (function, line 1484) `static void oci_pull_job_on_finished_manifest(PullJob *j)`
  - `oci_pull_start` (function, line 1544) `int oci_pull_start(
                OciPull *i,
                const char *ref,
                ...`
  - `LAYER_MAX` (macro, line 38) `#define LAYER_MAX`
  - `ACTIVE_LAYERS_MAX` (macro, line 39) `#define ACTIVE_LAYERS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/cleanup-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/import/curl-util.h`, `src/import/oci-util.h`, `src/import/pull-common.h`, `src/import/pull-oci.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/rm-rf.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/import/pull-oci.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OciPull` (type_alias, line 6) `typedef struct OciPull OciPull;`
  - `oci_pull_new` (function, line 11) `int oci_pull_new(OciPull **ret, sd_event *event, const char *image_root, OciPullFinished on_finished, void *userdata);`
  - `oci_pull_unref` (function, line 12) `OciPull* oci_pull_unref(OciPull *i);`
  - `oci_pull_start` (function, line 16) `int oci_pull_start(OciPull *i, const char *ref, const char *local, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-oci.c`, `src/import/pull.c`

## src/import/pull-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawPull` (struct, line 32)
  - `RawProgress` (enum, line 24)
  - `raw_pull_unref` (function, line 72) `RawPull* raw_pull_unref(RawPull *p)`
  - `raw_pull_new` (function, line 104) `int raw_pull_new(
                RawPull **ret,
                sd_event *event,
               ...`
  - `raw_pull_report_progress` (function, line 157) `static void raw_pull_report_progress(RawPull *p, RawProgress progress)`
  - `raw_pull_maybe_convert_qcow2` (function, line 228) `static int raw_pull_maybe_convert_qcow2(RawPull *p)`
  - `raw_pull_determine_path` (function, line 276) `static int raw_pull_determine_path(
                RawPull *p,
                const char *suffi...`
  - `raw_pull_copy_auxiliary_file` (function, line 297) `static int raw_pull_copy_auxiliary_file(
                RawPull *p,
                const char *...`
  - `raw_pull_make_local_copy` (function, line 342) `static int raw_pull_make_local_copy(RawPull *p)`
  - `raw_pull_is_done` (function, line 447) `static bool raw_pull_is_done(RawPull *p)`
  - `raw_pull_rename_auxiliary_file` (function, line 469) `static int raw_pull_rename_auxiliary_file(
                RawPull *p,
                const char...`
  - `raw_pull_job_on_finished` (function, line 502) `static void raw_pull_job_on_finished(PullJob *j)`
  - `raw_pull_job_on_open_disk_generic` (function, line 686) `static int raw_pull_job_on_open_disk_generic(
                RawPull *p,
                PullJob...`
  - `raw_pull_job_on_open_disk_raw` (function, line 716) `static int raw_pull_job_on_open_disk_raw(PullJob *j)`
  - `raw_pull_job_on_open_disk_settings` (function, line 756) `static int raw_pull_job_on_open_disk_settings(PullJob *j)`
  - `raw_pull_job_on_open_disk_roothash` (function, line 768) `static int raw_pull_job_on_open_disk_roothash(PullJob *j)`
  - `raw_pull_job_on_open_disk_roothash_signature` (function, line 780) `static int raw_pull_job_on_open_disk_roothash_signature(PullJob *j)`
  - `raw_pull_job_on_open_disk_verity` (function, line 792) `static int raw_pull_job_on_open_disk_verity(PullJob *j)`
  - `raw_pull_job_on_progress` (function, line 804) `static void raw_pull_job_on_progress(PullJob *j)`
  - `raw_pull_start` (function, line 815) `int raw_pull_start(
                RawPull *p,
                const char *url,
                ...`
  - `FOREACH_ARGUMENT` (function, line 962) `FOREACH_ARGUMENT(j,
                         p->raw_job,
                         p->checksum_job...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/import/curl-util.h`, `src/import/import-common.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/import/pull-raw.h`, `src/import/qcow2-util.h`, `src/shared/copy.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/web-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/pull-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawPull` (type_alias, line 7) `typedef struct RawPull RawPull;`
  - `raw_pull_new` (function, line 12) `int raw_pull_new(RawPull **ret, sd_event *event, const char *image_root, RawPullFinished on_finished, void *userdata);`
  - `raw_pull_unref` (function, line 13) `RawPull* raw_pull_unref(RawPull *p);`
  - `raw_pull_start` (function, line 17) `int raw_pull_start(RawPull *p, const char *url, const char *local, uint64_t offset, uint64_t size_max, ImportFlags flags, ImportVerify verify, const struct iovec *checksum);`
- Depends on: `src/import/import-common.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-raw.c`, `src/import/pull.c`

## src/import/pull-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarPull` (struct, line 41)
  - `TarProgress` (enum, line 34)
  - `tar_pull_unref` (function, line 74) `TarPull* tar_pull_unref(TarPull *p)`
  - `tar_pull_new` (function, line 105) `int tar_pull_new(
                TarPull **ret,
                sd_event *event,
               ...`
  - `tar_pull_report_progress` (function, line 162) `static void tar_pull_report_progress(TarPull *p, TarProgress progress)`
  - `tar_pull_determine_path` (function, line 226) `static int tar_pull_determine_path(
                TarPull *p,
                const char *suffi...`
  - `tar_pull_make_local_copy` (function, line 247) `static int tar_pull_make_local_copy(TarPull *p)`
  - `tar_pull_is_done` (function, line 407) `static bool tar_pull_is_done(TarPull *p)`
  - `tar_pull_job_on_finished` (function, line 423) `static void tar_pull_job_on_finished(PullJob *j)`
  - `tar_pull_job_on_open_disk_tar` (function, line 602) `static int tar_pull_job_on_open_disk_tar(PullJob *j)`
  - `tar_pull_job_on_open_disk_settings` (function, line 687) `static int tar_pull_job_on_open_disk_settings(PullJob *j)`
  - `tar_pull_job_on_progress` (function, line 712) `static void tar_pull_job_on_progress(PullJob *j)`
  - `tar_pull_start` (function, line 723) `int tar_pull_start(
                TarPull *p,
                const char *url,
                ...`
  - `FOREACH_ARGUMENT` (function, line 808) `FOREACH_ARGUMENT(j,
                         p->tar_job,
                         p->checksum_job...`
  - `name` (function, line 260) `* under a local image name (which may then be modified) */ assert(p->final_path);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/import/curl-util.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/import/pull-tar.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/dissect-image.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/web-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/import/pull-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarPull` (type_alias, line 7) `typedef struct TarPull TarPull;`
  - `tar_pull_new` (function, line 12) `int tar_pull_new(TarPull **ret, sd_event *event, const char *image_root, TarPullFinished on_finished, void *userdata);`
  - `tar_pull_unref` (function, line 13) `TarPull* tar_pull_unref(TarPull *p);`
  - `tar_pull_start` (function, line 17) `int tar_pull_start(TarPull *p, const char *url, const char *local, ImportFlags flags, ImportVerify verify, const struct iovec *checksum);`
- Depends on: `src/import/import-common.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-tar.c`, `src/import/pull.c`

## src/import/pull.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_local` (function, line 45) `static int normalize_local(const char *local, const char *url, char **ret)`
  - `on_tar_finished` (function, line 110) `static void on_tar_finished(TarPull *pull, int error, void *userdata)`
  - `verb_pull_tar` (function, line 120) `static int verb_pull_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 180) `static void on_raw_finished(RawPull *pull, int error, void *userdata)`
  - `verb_pull_raw` (function, line 190) `static int verb_pull_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_oci_finished` (function, line 249) `static void on_oci_finished(OciPull *pull, int error, void *userdata)`
  - `verb_pull_oci` (function, line 259) `static int verb_pull_oci(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 314) `static int help(void)`
  - `verb_help` (function, line 359) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 363) `static int parse_argv(int argc, char *argv[])`
  - `parse_env` (function, line 637) `static void parse_env(void)`
  - `pull_main` (function, line 662) `static int pull_main(int argc, char *argv[])`
  - `run` (function, line 674) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/env-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/import/import-common.h`, `src/import/oci-util.h`, `src/import/pull-oci.h`, `src/import/pull-raw.h`, `src/import/pull-tar.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/verbs.h`, `src/shared/web-util.h`, `src/systemd/sd-event.h`

## src/import/qcow2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `magic` (type_alias, line 15) `typedef struct _packed_ Header { be32_t magic;`
  - `HEADER_HEADER_LENGTH` (function, line 56) `static uint32_t HEADER_HEADER_LENGTH(const Header *h)`
  - `copy_cluster` (function, line 63) `static int copy_cluster(
                int sfd, uint64_t soffset,
                int dfd, uint...`
  - `decompress_cluster` (function, line 91) `static int decompress_cluster(
                int sfd, uint64_t soffset,
                int dfd...`
  - `normalize_offset` (function, line 146) `static int normalize_offset(
                const Header *header,
                uint64_t p,
  ...`
  - `verify_header` (function, line 192) `static int verify_header(const Header *header)`
  - `qcow2_convert` (function, line 228) `int qcow2_convert(int qcow2_fd, int raw_fd)`
  - `qcow2_detect` (function, line 322) `int qcow2_detect(int fd)`
  - `QCOW2_MAGIC` (macro, line 10) `#define QCOW2_MAGIC`
  - `QCOW2_COPIED` (macro, line 12) `#define QCOW2_COPIED`
  - `QCOW2_COMPRESSED` (macro, line 13) `#define QCOW2_COMPRESSED`
  - `QCOW2_ZERO` (macro, line 14) `#define QCOW2_ZERO`
  - `HEADER_MAGIC` (macro, line 45) `#define HEADER_MAGIC(header)`
  - `HEADER_VERSION` (macro, line 46) `#define HEADER_VERSION(header)`
  - `HEADER_CLUSTER_BITS` (macro, line 47) `#define HEADER_CLUSTER_BITS(header)`
  - `HEADER_CLUSTER_SIZE` (macro, line 48) `#define HEADER_CLUSTER_SIZE(header)`
  - `HEADER_L2_BITS` (macro, line 49) `#define HEADER_L2_BITS(header)`
  - `HEADER_SIZE` (macro, line 50) `#define HEADER_SIZE(header)`
  - `HEADER_CRYPT_METHOD` (macro, line 51) `#define HEADER_CRYPT_METHOD(header)`
  - `HEADER_L1_SIZE` (macro, line 52) `#define HEADER_L1_SIZE(header)`
  - `HEADER_L2_SIZE` (macro, line 53) `#define HEADER_L2_SIZE(header)`
  - `HEADER_L1_TABLE_OFFSET` (macro, line 54) `#define HEADER_L1_TABLE_OFFSET(header)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/sparse-endian.h`, `src/import/qcow2-util.h`, `src/shared/copy.h`

## src/import/qcow2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `qcow2_detect` (function, line 4) `int qcow2_detect(int fd);`
  - `qcow2_convert` (function, line 5) `int qcow2_convert(int qcow2_fd, int raw_fd);`
- Imported by: `src/import/import-raw.c`, `src/import/pull-raw.c`, `src/import/qcow2-util.c`, `src/import/test-qcow2.c`

## src/import/test-oci-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_urlescape_one` (function, line 6) `static void test_urlescape_one(const char *s, const char *expected)`
  - `TEST` (function, line 12) `TEST(urlescape)`
- Depends on: `src/import/oci-util.h`, `src/shared/tests.h`

## src/import/test-qcow2.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
- Depends on: `src/basic/fd-util.h`, `src/basic/log.h`, `src/import/qcow2-util.h`, `src/include/override/fcntl.h`, `src/shared/tests.h`

## src/import/test-tar.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 12) `static int run(int argc, char **argv)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/shared/libarchive-util.h`, `src/shared/main-func.h`, `src/shared/tar-util.h`, `src/shared/tests.h`
