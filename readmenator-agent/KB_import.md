# Subsystem: import

## src/import/curl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `curl_glue_check_finished` (function, line 13) `static void curl_glue_check_finished(CurlGlue *g)`
  - `curl_glue_on_io` (function, line 38) `static int curl_glue_on_io(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `curl_glue_socket_callback` (function, line 61) `static int curl_glue_socket_callback(CURL *curl, curl_socket_t s, int action, void *userdata, voi...`
  - `curl_glue_on_timer` (function, line 122) `static int curl_glue_on_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `curl_glue_timer_callback` (function, line 136) `static int curl_glue_timer_callback(CURLM *curl, long timeout_ms, void *userdata)`
  - `curl_glue_on_defer` (function, line 174) `static int curl_glue_on_defer(sd_event_source *s, void *userdata)`
  - `curl_glue_unref` (function, line 183) `CurlGlue *curl_glue_unref(CurlGlue *g)`
  - `curl_glue_new` (function, line 203) `int curl_glue_new(CurlGlue **glue, sd_event *event)`
  - `curl_glue_make` (function, line 253) `int curl_glue_make(CURL **ret, const char *url, void *userdata)`
  - `curl_glue_add` (function, line 300) `int curl_glue_add(CurlGlue *g, CURL *c)`
  - `curl_glue_remove_and_free` (function, line 310) `void curl_glue_remove_and_free(CurlGlue *g, CURL *c)`
  - `curl_slist_new` (function, line 322) `struct curl_slist *curl_slist_new(const char *first, ...)`
  - `curl_header_strdup` (function, line 357) `int curl_header_strdup(const void *contents, size_t sz, const char *field, char **value)`
  - `curl_parse_http_time` (function, line 388) `int curl_parse_http_time(const char *t, usec_t *ret)`
  - `assert` (function, line 16) `assert(g);`
  - `sd_event_source_disable_unref` (function, line 72) `sd_event_source_disable_unref(io);`
  - `hashmap_remove` (function, line 73) `hashmap_remove(g->ios, FD_TO_PTR(s));`
  - `log_oom` (function, line 86) `log_oom();`
  - `sd_event_source_unref` (function, line 115) `sd_event_source_unref(io);`
  - `hashmap_free` (function, line 195) `hashmap_free(g->ios);`
  - `sd_event_unref` (function, line 200) `sd_event_unref(g->event);`
  - `mfree` (function, line 201) `return mfree(g);`
  - `curl_easy_cleanup` (function, line 319) `curl_easy_cleanup(c);`
  - `va_start` (function, line 333) `va_start(ap, first);`
  - `va_end` (function, line 346) `va_end(ap);`
  - `curl_slist_free_all` (function, line 347) `curl_slist_free_all(l);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/import/curl-util.h`, `src/systemd/sd-event.h`

## src/import/curl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CurlGlue` (struct, line 10)
  - `CurlGlue` (type_alias, line 7) `typedef struct CurlGlue CurlGlue;`
  - `void` (function, line 16) `void (*on_finished)(CurlGlue *g, CURL *curl, CURLcode code);`
  - `curl_glue_new` (function, line 20) `int curl_glue_new(CurlGlue **glue, sd_event *event);`
  - `curl_glue_unref` (function, line 22) `CurlGlue* curl_glue_unref(CurlGlue *glue);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 23) `DEFINE_TRIVIAL_CLEANUP_FUNC(CurlGlue*, curl_glue_unref);`
  - `curl_glue_make` (function, line 25) `int curl_glue_make(CURL **ret, const char *url, void *userdata);`
  - `curl_glue_add` (function, line 27) `int curl_glue_add(CurlGlue *g, CURL *c);`
  - `curl_glue_remove_and_free` (function, line 28) `void curl_glue_remove_and_free(CurlGlue *g, CURL *c);`
  - `curl_header_strdup` (function, line 31) `int curl_header_strdup(const void *contents, size_t sz, const char *field, char **value);`
  - `curl_parse_http_time` (function, line 32) `int curl_parse_http_time(const char *t, usec_t *ret);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 33) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(CURL*, curl_easy_cleanup, NULL);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/curl-util.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`

## src/import/export-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawExport` (struct, line 24)
  - `raw_export_unref` (function, line 55) `RawExport *raw_export_unref(RawExport *e)`
  - `raw_export_new` (function, line 72) `int raw_export_new(
                RawExport **ret,
                sd_event *event,
           ...`
  - `raw_export_report_progress` (function, line 109) `static void raw_export_report_progress(RawExport *e)`
  - `raw_export_process` (function, line 139) `static int raw_export_process(RawExport *e)`
  - `raw_export_on_output` (function, line 243) `static int raw_export_on_output(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `raw_export_on_defer` (function, line 249) `static int raw_export_on_defer(sd_event_source *s, void *userdata)`
  - `reflink_snapshot` (function, line 255) `static int reflink_snapshot(int fd, const char *path)`
  - `raw_export_start` (function, line 282) `int raw_export_start(RawExport *e, const char *path, int fd, ImportCompressType compress)`
  - `sd_event_source_unref` (function, line 59) `sd_event_source_unref(e->output_event_source);`
  - `import_compress_free` (function, line 61) `import_compress_free(&e->compress);`
  - `sd_event_unref` (function, line 63) `sd_event_unref(e->event);`
  - `safe_close` (function, line 65) `safe_close(e->input_fd);`
  - `free` (function, line 67) `free(e->buffer);`
  - `mfree` (function, line 70) `return mfree(e);`
  - `assert` (function, line 81) `assert(ret);`
  - `sd_notifyf` (function, line 124) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_info` (function, line 134) `else log_info("Exported %u%%.", percent);`
  - `memmove` (function, line 219) `memmove(e->buffer, (uint8_t*) e->buffer + l, e->buffer_size - l);`
  - `sd_event_exit` (function, line 238) `else sd_event_exit(e->event, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/export-raw.h`, `src/import/import-common.h`, `src/shared/copy.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/export-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawExport` (type_alias, line 6) `typedef struct RawExport RawExport;`
  - `void` (function, line 8) `typedef void (*RawExportFinished)(RawExport *e, int error, void *userdata);`
  - `raw_export_new` (function, line 10) `int raw_export_new(RawExport **ret, sd_event *event, RawExportFinished on_finished, void *userdata);`
  - `raw_export_unref` (function, line 12) `RawExport* raw_export_unref(RawExport *e);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 13) `DEFINE_TRIVIAL_CLEANUP_FUNC(RawExport*, raw_export_unref);`
  - `raw_export_start` (function, line 15) `int raw_export_start(RawExport *e, const char *path, int fd, ImportCompressType compress);`
- Depends on: `src/import/import-compress.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.c`, `src/import/export.c`

## src/import/export-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarExport` (struct, line 25)
  - `tar_export_unref` (function, line 63) `TarExport *tar_export_unref(TarExport *e)`
  - `tar_export_new` (function, line 87) `int tar_export_new(
                TarExport **ret,
                sd_event *event,
           ...`
  - `tar_export_report_progress` (function, line 128) `static void tar_export_report_progress(TarExport *e)`
  - `tar_export_finish` (function, line 162) `static int tar_export_finish(TarExport *e)`
  - `tar_export_process` (function, line 184) `static int tar_export_process(TarExport *e)`
  - `tar_export_on_output` (function, line 268) `static int tar_export_on_output(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `tar_export_on_defer` (function, line 274) `static int tar_export_on_defer(sd_event_source *s, void *userdata)`
  - `tar_export_start` (function, line 280) `int tar_export_start(
                TarExport *e,
                const char *path,
           ...`
  - `sd_event_source_unref` (function, line 67) `sd_event_source_unref(e->output_event_source);`
  - `pidref_done_sigkill_wait` (function, line 69) `pidref_done_sigkill_wait(&e->tar_pid);`
  - `free` (function, line 74) `free(e->temp_path);`
  - `import_compress_free` (function, line 76) `import_compress_free(&e->compress);`
  - `sd_event_unref` (function, line 78) `sd_event_unref(e->event);`
  - `safe_close` (function, line 80) `safe_close(e->tar_fd);`
  - `mfree` (function, line 85) `return mfree(e);`
  - `assert` (function, line 96) `assert(ret);`
  - `sd_notifyf` (function, line 147) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_info` (function, line 157) `else log_info("Exported %u%%.", percent);`
  - `pidref_done` (function, line 173) `pidref_done(&e->tar_pid);`
  - `memmove` (function, line 249) `memmove(e->buffer, (uint8_t*) e->buffer + l, e->buffer_size - l);`
  - `sd_event_exit` (function, line 263) `else sd_event_exit(e->event, r);`
  - `log_debug_errno` (function, line 334) `log_debug_errno(r, "Couldn't create snapshot %s of %s, not exporting atomically: %m", e->temp_path, path);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/export-tar.h`, `src/import/import-common.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/export-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarExport` (type_alias, line 7) `typedef struct TarExport TarExport;`
  - `void` (function, line 9) `typedef void (*TarExportFinished)(TarExport *e, int error, void *userdata);`
  - `tar_export_new` (function, line 11) `int tar_export_new(TarExport **ret, sd_event *event, TarExportFinished on_finished, void *userdata);`
  - `tar_export_unref` (function, line 13) `TarExport* tar_export_unref(TarExport *e);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 14) `DEFINE_TRIVIAL_CLEANUP_FUNC(TarExport*, tar_export_unref);`
  - `tar_export_start` (function, line 16) `int tar_export_start(TarExport *e, const char *path, int fd, ImportCompressType compress, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/import/import-compress.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/export-tar.c`, `src/import/export.c`

## src/import/export.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `determine_compression_from_filename` (function, line 28) `static void determine_compression_from_filename(const char *p)`
  - `on_tar_finished` (function, line 50) `static void on_tar_finished(TarExport *export, int error, void *userdata)`
  - `verb_export_tar` (function, line 60) `static int verb_export_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 131) `static void on_raw_finished(RawExport *export, int error, void *userdata)`
  - `verb_export_raw` (function, line 141) `static int verb_export_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 204) `static int help(void)`
  - `verb_help` (function, line 227) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 231) `static int parse_argv(int argc, char *argv[])`
  - `export_main` (function, line 301) `static int export_main(int argc, char *argv[])`
  - `run` (function, line 312) `static int run(int argc, char *argv[])`
  - `assert` (function, line 53) `assert(export);`
  - `sd_event_exit` (function, line 57) `sd_event_exit(event, ABS(error));`
  - `log_info` (function, line 93) `log_info("Exporting '%s', saving to '%s' with compression '%s'.", local, path, import_compress_type_to_string(arg_compress));`
  - `ansi_underline` (function, line 220) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `version` (function, line 263) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 291) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 309) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 315) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 317) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 327) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/import/export-raw.h`, `src/import/export-tar.h`, `src/import/import-common.h`, `src/include/musl/getopt.h`, `src/shared/discover-image.h`, `src/shared/main-func.h`, `src/shared/verbs.h`, `src/systemd/sd-event.h`

## src/import/import-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `import_fork_tar_x` (function, line 27) `int import_fork_tar_x(int tree_fd, int userns_fd, PidRef *ret_pid)`
  - `import_fork_tar_c` (function, line 94) `int import_fork_tar_c(int tree_fd, int userns_fd, PidRef *ret_pid)`
  - `import_mangle_os_tree_fd` (function, line 154) `int import_mangle_os_tree_fd(int tree_fd, int userns_fd, ImportFlags flags)`
  - `FOREACH_DIRENT_ALL` (function, line 259) `FOREACH_DIRENT_ALL(de, cd, return log_error_errno(errno, "Failed to iterate through directory '%s...`
  - `import_mangle_os_tree` (function, line 283) `int import_mangle_os_tree(const char *path, int userns_fd, ImportFlags flags)`
  - `import_mangle_os_tree_fd_foreign` (function, line 293) `int import_mangle_os_tree_fd_foreign(
                int tree_fd,
                int userns_fd)`
  - `import_validate_local` (function, line 337) `bool import_validate_local(const char *name, ImportFlags flags)`
  - `interrupt_signal_handler` (function, line 348) `static int interrupt_signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *...`
  - `import_allocate_event_with_signals` (function, line 354) `int import_allocate_event_with_signals(sd_event **ret)`
  - `import_make_foreign_userns` (function, line 371) `int import_make_foreign_userns(int *userns_fd)`
  - `import_remove_tree` (function, line 387) `int import_remove_tree(const char *path, int *userns_fd, ImportFlags flags)`
  - `assert` (function, line 30) `assert(tree_fd >= 0);`
  - `log_error_errno` (function, line 71) `log_error_errno(r, "Failed to join user namespace: %m");`
  - `_exit` (function, line 72) `_exit(EXIT_FAILURE);`
  - `TAKE_FD` (function, line 91) `return TAKE_FD(pipefd[1]);`
  - `log_debug` (function, line 179) `log_debug("Directory tree '%s' is a valid OS tree.", path);`
  - `log_debug_errno` (function, line 214) `log_debug_errno(errno, "Child '%s' of directory '%s' is not a directory, leaving things as they are.", child, path);`
  - `log_info` (function, line 248) `log_info("Rearranging '%s', moving OS tree one directory up.", joined);`
  - `image_name_is_valid` (function, line 345) `return image_name_is_valid(name);`
  - `log_notice` (function, line 350) `log_notice("Transfer aborted.");`
  - `sd_event_exit` (function, line 351) `sd_event_exit(sd_event_source_get_event(s), EINTR);`
- Depends on: `src/basic/capability-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/os-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`, `src/shared/dissect-image.h`, `src/shared/libarchive-util.h`, `src/shared/nsresource.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/tar-util.h`, `src/systemd/sd-event.h`

## src/import/import-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImportFlags` (enum, line 6)
  - `import_fork_tar_c` (function, line 37) `int import_fork_tar_c(int tree_fd, int userns_fd, PidRef *ret_pid);`
  - `import_fork_tar_x` (function, line 39) `int import_fork_tar_x(int tree_fd, int userns_fd, PidRef *ret_pid);`
  - `import_mangle_os_tree_fd` (function, line 40) `int import_mangle_os_tree_fd(int tree_fd, int userns_fd, ImportFlags flags);`
  - `import_mangle_os_tree` (function, line 42) `int import_mangle_os_tree(const char *path, int userns_fd, ImportFlags flags);`
  - `import_mangle_os_tree_fd_foreign` (function, line 43) `int import_mangle_os_tree_fd_foreign(int tree_fd, int userns_fd);`
  - `import_validate_local` (function, line 44) `bool import_validate_local(const char *name, ImportFlags flags);`
  - `import_allocate_event_with_signals` (function, line 46) `int import_allocate_event_with_signals(sd_event **ret);`
  - `import_make_foreign_userns` (function, line 48) `int import_make_foreign_userns(int *userns_fd);`
  - `import_remove_tree` (function, line 50) `int import_remove_tree(const char *path, int *userns_fd, ImportFlags flags);`
  - `IMPORT_BUFFER_SIZE` (macro, line 52) `#define IMPORT_BUFFER_SIZE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export-tar.h`, `src/import/export.c`, `src/import/import-common.c`, `src/import/import-compress.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-raw.h`, `src/import/import-tar.c`, `src/import/import-tar.h`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/pull-common.h`, `src/import/pull-oci.h`, `src/import/pull-raw.c`, `src/import/pull-raw.h`, `src/import/pull-tar.h`, `src/import/pull.c`

## src/import/import-compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `import_compress_free` (function, line 10) `void import_compress_free(ImportCompress *c)`
  - `import_uncompress_detect` (function, line 42) `int import_uncompress_detect(ImportCompress *c, const void *data, size_t size)`
  - `import_uncompress_force_off` (function, line 112) `void import_uncompress_force_off(ImportCompress *c)`
  - `import_uncompress` (function, line 119) `int import_uncompress(ImportCompress *c, const void *data, size_t size, ImportCompressCallback ca...`
  - `import_compress_init` (function, line 254) `int import_compress_init(ImportCompress *c, ImportCompressType t)`
  - `enlarge_buffer` (function, line 316) `static int enlarge_buffer(void **buffer, size_t *buffer_size, size_t *buffer_allocated)`
  - `import_compress` (function, line 334) `int import_compress(ImportCompress *c, const void *data, size_t size, void **buffer, size_t *buff...`
  - `import_compress_finish` (function, line 477) `int import_compress_finish(ImportCompress *c, void **buffer, size_t *buffer_size, size_t *buffer_...`
  - `assert` (function, line 12) `assert(c);`
  - `inflateEnd` (function, line 19) `else inflateEnd(&c->gzip);`
  - `BZ2_bzDecompressEnd` (function, line 25) `else BZ2_bzDecompressEnd(&c->bzip2);`
  - `ZSTD_freeCCtx` (function, line 31) `ZSTD_freeCCtx(c->c_zstd);`
  - `ZSTD_freeDCtx` (function, line 34) `ZSTD_freeDCtx(c->d_zstd);`
  - `log_debug` (function, line 108) `log_debug("Detected compression type: %s", import_compress_type_to_string(c->type));`
  - `assert_not_reached` (function, line 247) `default: assert_not_reached();`
  - `memcpy` (function, line 466) `memcpy(*buffer, data, size);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 606) `DEFINE_STRING_TABLE_LOOKUP(import_compress_type, ImportCompressType);`
- Depends on: `src/basic/log.h`, `src/basic/string-table.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/import/import-compress.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImportCompress` (struct, line 26)
  - `ImportCompressType` (enum, line 15)
  - `type` (type_alias, line 25) `typedef struct ImportCompress { ImportCompressType type;`
  - `int` (function, line 41) `typedef int (*ImportCompressCallback)(const void *data, size_t size, void *userdata);`
  - `import_compress_free` (function, line 43) `void import_compress_free(ImportCompress *c);`
  - `import_uncompress_detect` (function, line 45) `int import_uncompress_detect(ImportCompress *c, const void *data, size_t size);`
  - `import_uncompress_force_off` (function, line 47) `void import_uncompress_force_off(ImportCompress *c);`
  - `import_uncompress` (function, line 48) `int import_uncompress(ImportCompress *c, const void *data, size_t size, ImportCompressCallback callback, void *userdata);`
  - `import_compress_init` (function, line 49) `int import_compress_init(ImportCompress *c, ImportCompressType t);`
  - `import_compress` (function, line 51) `int import_compress(ImportCompress *c, const void *data, size_t size, void **buffer, size_t *buffer_size, size_t *buffer_allocated);`
  - `import_compress_finish` (function, line 52) `int import_compress_finish(ImportCompress *c, void **buffer, size_t *buffer_size, size_t *buffer_allocated);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 53) `DECLARE_STRING_TABLE_LOOKUP(import_compress_type, ImportCompressType);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/import/export-raw.h`, `src/import/export-tar.h`, `src/import/import-compress.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-job.h`

## src/import/import-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ProgressInfo` (struct, line 44)
  - `limit` (type_alias, line 43) `typedef struct ProgressInfo { RateLimit limit;`
  - `progress_info_free` (function, line 52) `static void progress_info_free(ProgressInfo *p)`
  - `progress_show` (function, line 56) `static void progress_show(ProgressInfo *p)`
  - `progress_path` (function, line 83) `static int progress_path(const char *path, const struct stat *st, void *userdata)`
  - `progress_bytes` (function, line 97) `static int progress_bytes(uint64_t nbytes, uint64_t bps, void *userdata)`
  - `verb_import_fs` (function, line 109) `static int verb_import_fs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 267) `static int help(void)`
  - `verb_help` (function, line 297) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 301) `static int parse_argv(int argc, char *argv[])`
  - `import_fs_main` (function, line 418) `static int import_fs_main(int argc, char *argv[])`
  - `run` (function, line 429) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 41) `STATIC_DESTRUCTOR_REGISTER(arg_image_root, freep);`
  - `free` (function, line 54) `free(p->path);`
  - `assert` (function, line 58) `assert(p);`
  - `log_notice` (function, line 72) `log_notice("(Note: file list shown below is incomplete, and is intended as sporadic progress report only.)");`
  - `log_info` (function, line 80) `else log_info("Copying tree, currently at '%s' (@%s, %s/s)...", p->path, FORMAT_BYTES(p->size), FORMAT_BYTES(p->bps));`
  - `log_error_errno` (function, line 163) `return log_error_errno(SYNTHETIC_ERRNO(EEXIST), "Image '%s' already exists.", local);`
  - `BLOCK_SIGNALS` (function, line 208) `BLOCK_SIGNALS(SIGINT, SIGTERM);`
  - `ansi_underline` (function, line 290) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `version` (function, line 344) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 405) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 426) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 432) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 434) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 442) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/ratelimit.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/include/musl/getopt.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/parse-argument.h`, `src/shared/rm-rf.h`, `src/shared/verbs.h`

## src/import/import-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Transfer` (struct, line 26)
  - `class` (type_alias, line 25) `typedef struct Transfer { ImageClass class;`
  - `transfer_destroy_many` (function, line 41) `static void transfer_destroy_many(Transfer *transfers, size_t n)`
  - `FOREACH_ARRAY` (function, line 43) `FOREACH_ARRAY(t, transfers, n)`
  - `parse_pull_expression` (function, line 55) `static int parse_pull_expression(const char *v)`
  - `parse_proc_cmdline_item` (function, line 234) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 264) `static int parse_credentials(void)`
  - `transfer_get_local_path` (function, line 300) `static char *transfer_get_local_path(const Transfer *t)`
  - `transfer_generate` (function, line 317) `static int transfer_generate(const Transfer *t)`
  - `generate` (function, line 416) `static int generate(void)`
  - `run` (function, line 425) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `free` (function, line 44) `free(t->local);`
  - `sd_json_variant_unref` (function, line 46) `sd_json_variant_unref(t->json);`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 51) `STATIC_DESTRUCTOR_REGISTER(arg_success_action, freep);`
  - `assert` (function, line 59) `assert(v);`
  - `log_debug` (function, line 147) `log_debug("Option 'bootorigin' specified, but StubDeviceURL EFI variable not set, not scheduling import job for '%s'.", remote);`
  - `log_info` (function, line 160) `log_info("URL reported by StubDeviceURL is '%s', derived download URL '%s' from it.", stub_url, result);`
  - `free_and_replace` (function, line 162) `free_and_replace(remote, result);`
  - `assert_not_reached` (function, line 188) `default: assert_not_reached();`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 212) `SD_JSON_BUILD_PAIR_STRING("remote", remote), SD_JSON_BUILD_PAIR_STRING("local", local), SD_JSON_BUILD_PAIR("class", JSON_BUILD_STRING_UNDERSCORIFY(image_class_to_string(class))), SD_JSON_BUILD_PAIR("t`
  - `free_and_strdup_warn` (function, line 251) `return free_and_strdup_warn(&arg_success_action, value);`
  - `log_error_errno` (function, line 286) `log_error_errno(r, "Failed to parse credential 'import.pull': %m");`
  - `strjoin` (function, line 307) `case IMPORT_RAW: return strjoin(t->image_root, "/", t->local, ".raw");`
  - `path_join` (function, line 309) `case IMPORT_TAR: return path_join(t->image_root, t->local);`
  - `fprintf` (function, line 338) `fprintf(f, "[Unit]\n" "Description=Download of %s\n" "Documentation=man:systemd-import-generator(8)\n" "SourcePath=/proc/cmdline\n" "Requires=systemd-importd.socket\n" "After=imports-pre.target system`
  - `fputs` (function, line 382) `fputs("\n" "[Service]\n" "Type=oneshot\n" "NotifyAccess=main\n", f);`
  - `assert_se` (function, line 428) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 439) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/creds-util.h`, `src/shared/discover-image.h`, `src/shared/generator.h`, `src/shared/import-util.h`, `src/shared/specifier.h`, `src/shared/web-util.h`, `src/systemd/sd-json.h`

## src/import/import-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawImport` (struct, line 29)
  - `raw_import_unref` (function, line 65) `RawImport* raw_import_unref(RawImport *i)`
  - `raw_import_new` (function, line 85) `int raw_import_new(
                RawImport **ret,
                sd_event *event,
           ...`
  - `raw_import_report_progress` (function, line 131) `static void raw_import_report_progress(RawImport *i)`
  - `raw_import_maybe_convert_qcow2` (function, line 165) `static int raw_import_maybe_convert_qcow2(RawImport *i)`
  - `raw_import_finish` (function, line 211) `static int raw_import_finish(RawImport *i)`
  - `raw_import_open_disk` (function, line 265) `static int raw_import_open_disk(RawImport *i)`
  - `raw_import_try_reflink` (function, line 322) `static int raw_import_try_reflink(RawImport *i)`
  - `raw_import_write` (function, line 355) `static int raw_import_write(const void *p, size_t sz, void *userdata)`
  - `raw_import_process` (function, line 404) `static int raw_import_process(RawImport *i)`
  - `raw_import_on_input` (function, line 484) `static int raw_import_on_input(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `raw_import_on_defer` (function, line 490) `static int raw_import_on_defer(sd_event_source *s, void *userdata)`
  - `raw_import_start` (function, line 496) `int raw_import_start(
                RawImport *i,
                int fd,
                const...`
  - `sd_event_source_unref` (function, line 69) `sd_event_source_unref(i->input_event_source);`
  - `unlink_and_free` (function, line 71) `unlink_and_free(i->temp_path);`
  - `import_compress_free` (function, line 73) `import_compress_free(&i->compress);`
  - `sd_event_unref` (function, line 75) `sd_event_unref(i->event);`
  - `safe_close` (function, line 77) `safe_close(i->output_fd);`
  - `free` (function, line 79) `free(i->final_path);`
  - `mfree` (function, line 83) `return mfree(i);`
  - `assert` (function, line 96) `assert(ret);`
  - `sd_notifyf` (function, line 150) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_info` (function, line 160) `else log_info("Imported %u%%.", percent);`
  - `close_and_replace` (function, line 207) `close_and_replace(i->output_fd, converted_fd);`
  - `thing` (function, line 281) `* existing thing (i.e. are not the sole thing stored in the file), in which case we will * neither truncate nor create. */ i->output_fd = open(i->local, O_RDWR|O_NOCTTY|O_CLOEXEC|(i->offset == UINT64_`
  - `log_debug_errno` (function, line 351) `log_debug_errno(r, "Couldn't establish reflink, using copy: %m");`
  - `log_debug` (function, line 431) `log_debug("File too short to be compressed, as no compression signature fits in, thus assuming uncompressed.");`
  - `import_uncompress_force_off` (function, line 432) `import_uncompress_force_off(&i->compress);`
  - `log_error_errno` (function, line 436) `log_error_errno(r, "Failed to detect file compression: %m");`
  - `sd_event_exit` (function, line 479) `else sd_event_exit(i->event, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/import/import-raw.h`, `src/import/qcow2-util.h`, `src/shared/copy.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/import-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawImport` (type_alias, line 6) `typedef struct RawImport RawImport;`
  - `void` (function, line 8) `typedef void (*RawImportFinished)(RawImport *i, int error, void *userdata);`
  - `raw_import_new` (function, line 10) `int raw_import_new(RawImport **ret, sd_event *event, const char *image_root, RawImportFinished on_finished, void *userdata);`
  - `raw_import_unref` (function, line 12) `RawImport* raw_import_unref(RawImport *i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 13) `DEFINE_TRIVIAL_CLEANUP_FUNC(RawImport*, raw_import_unref);`
  - `raw_import_start` (function, line 15) `int raw_import_start(RawImport *i, int fd, const char *local, uint64_t offset, uint64_t size_max, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/import-raw.c`, `src/import/import.c`

## src/import/import-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarImport` (struct, line 34)
  - `tar_import_unref` (function, line 70) `TarImport* tar_import_unref(TarImport *i)`
  - `tar_import_new` (function, line 97) `int tar_import_new(
                TarImport **ret,
                sd_event *event,
           ...`
  - `tar_import_report_progress` (function, line 145) `static void tar_import_report_progress(TarImport *i)`
  - `tar_import_finish` (function, line 179) `static int tar_import_finish(TarImport *i)`
  - `tar_import_fork_tar` (function, line 220) `static int tar_import_fork_tar(TarImport *i)`
  - `tar_import_write` (function, line 310) `static int tar_import_write(const void *p, size_t sz, void *userdata)`
  - `tar_import_process` (function, line 323) `static int tar_import_process(TarImport *i)`
  - `tar_import_on_input` (function, line 396) `static int tar_import_on_input(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `tar_import_on_defer` (function, line 402) `static int tar_import_on_defer(sd_event_source *s, void *userdata)`
  - `tar_import_start` (function, line 408) `int tar_import_start(TarImport *i, int fd, const char *local, ImportFlags flags)`
  - `sd_event_source_unref` (function, line 74) `sd_event_source_unref(i->input_event_source);`
  - `pidref_done_sigkill_wait` (function, line 76) `pidref_done_sigkill_wait(&i->tar_pid);`
  - `import_remove_tree` (function, line 80) `import_remove_tree(i->temp_path, &i->userns_fd, i->flags);`
  - `free` (function, line 81) `free(i->temp_path);`
  - `import_compress_free` (function, line 83) `import_compress_free(&i->compress);`
  - `sd_event_unref` (function, line 85) `sd_event_unref(i->event);`
  - `safe_close` (function, line 87) `safe_close(i->tar_fd);`
  - `mfree` (function, line 95) `return mfree(i);`
  - `assert` (function, line 108) `assert(ret);`
  - `sd_notifyf` (function, line 164) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_info` (function, line 174) `else log_info("Imported %u%%.", percent);`
  - `pidref_done` (function, line 194) `pidref_done(&i->tar_pid);`
  - `assert_se` (function, line 200) `assert_se(d = i->temp_path ?: i->local);`
  - `log_debug` (function, line 350) `log_debug("File too short to be compressed, as no compression signature fits in, thus assuming uncompressed.");`
  - `import_uncompress_force_off` (function, line 351) `import_uncompress_force_off(&i->compress);`
  - `log_error_errno` (function, line 355) `log_error_errno(r, "Failed to detect file compression: %m");`
  - `sd_event_exit` (function, line 391) `else sd_event_exit(i->event, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/import/import-common.h`, `src/import/import-compress.h`, `src/import/import-tar.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/import/import-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarImport` (type_alias, line 6) `typedef struct TarImport TarImport;`
  - `void` (function, line 8) `typedef void (*TarImportFinished)(TarImport *i, int error, void *userdata);`
  - `tar_import_new` (function, line 10) `int tar_import_new(TarImport **ret, sd_event *event, const char *image_root, TarImportFinished on_finished, void *userdata);`
  - `tar_import_unref` (function, line 12) `TarImport* tar_import_unref(TarImport *i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 13) `DEFINE_TRIVIAL_CLEANUP_FUNC(TarImport*, tar_import_unref);`
  - `tar_import_start` (function, line 15) `int tar_import_start(TarImport *i, int fd, const char *local, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/import-tar.c`, `src/import/import.c`

## src/import/import.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_local` (function, line 36) `static int normalize_local(const char *local, char **ret)`
  - `open_source` (function, line 89) `static int open_source(const char *path, const char *local, int *ret_open_fd)`
  - `on_tar_finished` (function, line 130) `static void on_tar_finished(TarImport *import, int error, void *userdata)`
  - `verb_import_tar` (function, line 140) `static int verb_import_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 199) `static void on_raw_finished(RawImport *import, int error, void *userdata)`
  - `verb_import_raw` (function, line 209) `static int verb_import_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 270) `static int help(void)`
  - `verb_help` (function, line 305) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 309) `static int parse_argv(int argc, char *argv[])`
  - `import_main` (function, line 481) `static int import_main(int argc, char *argv[])`
  - `parse_env` (function, line 492) `static void parse_env(void)`
  - `run` (function, line 517) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 34) `STATIC_DESTRUCTOR_REGISTER(arg_image_root, freep);`
  - `assert` (function, line 40) `assert(ret);`
  - `log_error_errno` (function, line 74) `return log_error_errno(SYNTHETIC_ERRNO(EEXIST), "Image '%s' already exists.", local);`
  - `log_info` (function, line 106) `else log_info("Importing '%s', saving as '%s'.", path, local);`
  - `sd_event_exit` (function, line 137) `sd_event_exit(event, ABS(error));`
  - `ansi_underline` (function, line 298) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `version` (function, line 358) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 385) `SET_FLAG(arg_import_flags, IMPORT_BTRFS_SUBVOL, r);`
  - `assert_not_reached` (function, line 456) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 489) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 520) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 522) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 534) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/import/import-raw.h`, `src/import/import-tar.h`, `src/include/musl/getopt.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/verbs.h`, `src/systemd/sd-event.h`

## src/import/importctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 84)
  - `settle_image_class` (function, line 52) `static int settle_image_class(void)`
  - `match_log_message` (function, line 88) `static int match_log_message(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `match_progress_update` (function, line 119) `static int match_progress_update(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `match_transfer_removed` (function, line 140) `static int match_transfer_removed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `transfer_signal_handler` (function, line 164) `static int transfer_signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *u...`
  - `transfer_image_common` (function, line 180) `static int transfer_image_common(sd_bus *bus, sd_bus_message *m)`
  - `verb_import_tar` (function, line 263) `static int verb_import_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_raw` (function, line 342) `static int verb_import_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_import_fs` (function, line 421) `static int verb_import_fs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `determine_compression_from_filename` (function, line 491) `static void determine_compression_from_filename(const char *p)`
  - `verb_export_tar` (function, line 508) `static int verb_export_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_export_raw` (function, line 567) `static int verb_export_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_tar` (function, line 626) `static int verb_pull_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_raw` (function, line 699) `static int verb_pull_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pull_oci` (function, line 772) `static int verb_pull_oci(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_transfers` (function, line 827) `static int verb_list_transfers(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_cancel_transfer` (function, line 931) `static int verb_cancel_transfer(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_images` (function, line 953) `static int verb_list_images(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 1050) `static int help(void)`
  - `verb_help` (function, line 1114) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1118) `static int parse_argv(int argc, char *argv[])`
  - `importctl_main` (function, line 1298) `static int importctl_main(int argc, char *argv[], sd_bus *bus)`
  - `run` (function, line 1319) `static int run(int argc, char *argv[])`
  - `log_error_errno` (function, line 71) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "No image class specified, retry with --class= set to one of: %s.", j);`
  - `assert` (function, line 94) `assert(m);`
  - `bus_log_parse_error` (function, line 102) `bus_log_parse_error(r);`
  - `log_full` (function, line 111) `log_full(priority, "%s", line);`
  - `sd_event_exit` (function, line 160) `sd_event_exit(sd_bus_get_event(sd_bus_message_get_bus(m)), !streq_ptr(result, "done"));`
  - `clear_progress_bar` (function, line 249) `clear_progress_bar(PROGRESS_PREFIX);`
  - `log_info` (function, line 250) `log_info("Enqueued transfer job %u. Press C-c to continue download in background.", id);`
  - `draw_progress_bar` (function, line 251) `draw_progress_bar(PROGRESS_PREFIX, c.progress);`
  - `FLAGS_SET` (function, line 322) `FLAGS_SET(arg_import_flags, IMPORT_FORCE), FLAGS_SET(arg_import_flags, IMPORT_READ_ONLY));`
  - `image_class_to_string` (function, line 334) `image_class_to_string(arg_image_class), (uint64_t) arg_import_flags & (IMPORT_FORCE|IMPORT_READ_ONLY));`
  - `import_verify_to_string` (function, line 678) `import_verify_to_string(arg_verify), FLAGS_SET(arg_import_flags, IMPORT_FORCE));`
  - `pager_open` (function, line 834) `pager_open(arg_pager_flags);`
  - `sd_bus_error_free` (function, line 841) `sd_bus_error_free(&error);`
  - `table_set_ersatz_string` (function, line 862) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `printf` (function, line 925) `else printf("No transfers.\n");`
  - `version` (function, line 1172) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 1270) `SET_FLAG(arg_import_flags, IMPORT_PULL_KEEP_DOWNLOAD, r);`
  - `assert_not_reached` (function, line 1290) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 1316) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 1323) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1325) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1339) `DEFINE_MAIN_FUNCTION(run);`
  - `PROGRESS_PREFIX` (macro, line 50) `#define PROGRESS_PREFIX`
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
  - `transfer_unref` (function, line 136) `static Transfer *transfer_unref(Transfer *t)`
  - `transfer_new` (function, line 165) `static int transfer_new(Manager *m, Transfer **ret)`
  - `transfer_percent_as_double` (function, line 209) `static double transfer_percent_as_double(Transfer *t)`
  - `transfer_send_log_line` (function, line 218) `static void transfer_send_log_line(Transfer *t, const char *line)`
  - `transfer_send_progress_update` (function, line 249) `static void transfer_send_progress_update(Transfer *t)`
  - `transfer_send_logs` (function, line 278) `static void transfer_send_logs(Transfer *t, bool flush)`
  - `transfer_finalize` (function, line 333) `static int transfer_finalize(Transfer *t, bool success)`
  - `transfer_cancel` (function, line 366) `static int transfer_cancel(Transfer *t)`
  - `transfer_on_pid` (function, line 379) `static int transfer_on_pid(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `transfer_on_log` (function, line 403) `static int transfer_on_log(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `transfer_start` (function, line 427) `static int transfer_start(Transfer *t)`
  - `manager_unref` (function, line 629) `static Manager *manager_unref(Manager *m)`
  - `manager_on_notify` (function, line 655) `static int manager_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `manager_new` (function, line 696) `static int manager_new(RuntimeScope scope, Manager **ret)`
  - `manager_find` (function, line 746) `static Transfer *manager_find(Manager *m, TransferType type, const char *remote)`
  - `method_import_tar_or_raw` (function, line 760) `static int method_import_tar_or_raw(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_import_fs` (function, line 865) `static int method_import_fs(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_export_tar_or_raw` (function, line 963) `static int method_export_tar_or_raw(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_pull_tar_or_raw_or_oci` (function, line 1063) `static int method_pull_tar_or_raw_or_oci(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_list_transfers` (function, line 1207) `static int method_list_transfers(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1248) `HASHMAP_FOREACH(t, m->transfers)`
  - `method_cancel` (function, line 1285) `static int method_cancel(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_cancel_transfer` (function, line 1309) `static int method_cancel_transfer(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `method_list_images` (function, line 1345) `static int method_list_images(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1396) `HASHMAP_FOREACH(i, images)`
  - `property_get_progress` (function, line 1422) `static int property_get_progress(
                sd_bus *bus,
                const char *path,
...`
  - `transfer_object_find` (function, line 1442) `static int transfer_object_find(
                sd_bus *bus,
                const char *path,
 ...`
  - `transfer_node_enumerator` (function, line 1477) `static int transfer_node_enumerator(
                sd_bus *bus,
                const char *pat...`
  - `HASHMAP_FOREACH` (function, line 1493) `HASHMAP_FOREACH(t, m->transfers)`
  - `manager_connect_bus` (function, line 1750) `static int manager_connect_bus(Manager *m)`
  - `make_transfer_json` (function, line 1797) `static int make_transfer_json(Transfer *t, sd_json_variant **ret)`
  - `vl_method_list_transfers` (function, line 1815) `static int vl_method_list_transfers(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `HASHMAP_FOREACH` (function, line 1845) `HASHMAP_FOREACH(t, m->transfers)`
  - `vl_method_pull` (function, line 1864) `static int vl_method_pull(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `manager_connect_varlink` (function, line 1993) `static int manager_connect_varlink(Manager *m)`
  - `manager_check_idle` (function, line 2046) `static bool manager_check_idle(void *userdata)`
  - `manager_parse_env` (function, line 2054) `static void manager_parse_env(Manager *m)`
  - `run` (function, line 2076) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 134) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(transfer_type, TransferType);`
  - `sd_event_source_unref` (function, line 143) `sd_event_source_unref(t->pid_event_source);`
  - `free` (function, line 146) `free(t->remote);`
  - `pidref_done_sigkill_wait` (function, line 152) `pidref_done_sigkill_wait(&t->pidref);`
  - `safe_close` (function, line 154) `safe_close(t->log_fd);`
  - `set_free` (function, line 158) `set_free(t->varlink_subscribed);`
  - `mfree` (function, line 160) `return mfree(t);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 163) `DEFINE_TRIVIAL_CLEANUP_FUNC(Transfer*, transfer_unref);`
  - `assert` (function, line 170) `assert(m);`
  - `syslog_parse_priority` (function, line 224) `syslog_parse_priority(&line, &priority, true);`
  - `log_full` (function, line 226) `log_full(priority, "(transfer%" PRIu32 ") %s", t->id, line);`
  - `SD_JSON_BUILD_PAIR` (function, line 242) `SD_JSON_BUILD_PAIR("log", SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_UNSIGNED("priority", priority), SD_JSON_BUILD_PAIR_STRING("message", line))));`
  - `SD_JSON_BUILD_PAIR_REAL` (function, line 272) `SD_JSON_BUILD_PAIR_REAL("progress", progress));`
  - `memmove` (function, line 318) `memmove(t->log_message, e, t->log_message + sizeof(t->log_message) - e);`
  - `log_oom` (function, line 323) `log_oom();`
  - `log_debug` (function, line 390) `log_debug("Transfer process succeeded.");`
  - `log_error` (function, line 395) `log_error("Transfer process terminated by signal %s.", signal_to_string(si->si_status));`
  - `pidref_done` (function, line 398) `pidref_done(&t->pidref);`
  - `log_error_errno` (function, line 473) `log_error_errno(errno, "setenv() failed: %m");`
  - `_exit` (function, line 474) `_exit(EXIT_FAILURE);`
  - `assert_not_reached` (function, line 506) `default: assert_not_reached();`
  - `hashmap_free` (function, line 640) `hashmap_free(m->transfers);`
  - `sd_event_unref` (function, line 648) `sd_event_unref(m->event);`
  - `log_warning` (function, line 673) `log_warning("Got notification datagram from unexpected peer, ignoring.");`
  - `truncate_nl` (function, line 680) `truncate_nl(p);`
  - `SET_FLAG` (function, line 811) `SET_FLAG(flags, IMPORT_FORCE, force);`
  - `TAKE_PTR` (function, line 861) `TAKE_PTR(t);`
  - `sd_bus_error_setf` (function, line 1147) `return sd_bus_error_setf(error, SD_BUS_ERROR_INVALID_ARGS, "URL '%s' is invalid", remote);`
  - `transfer_type_to_string` (function, line 1270) `transfer_type_to_string(t->type), t->remote, t->local, transfer_percent_as_double(t), t->object_path);`
  - `sd_bus_message_send` (function, line 1282) `return sd_bus_message_send(reply);`
  - `sd_bus_reply_method_return` (function, line 1306) `return sd_bus_reply_method_return(msg, NULL);`
  - `log_warning_errno` (function, line 1390) `log_warning_errno(r, "Failed to discover images of type %s: %m", image_class_to_string(c));`
  - `image_class_to_string` (function, line 1400) `image_class_to_string(i->class), i->name, image_type_to_string(i->type), i->path, image_is_read_only(i), i->crtime, i->mtime, i->usage, i->usage_exclusive, i->limit, i->limit_exclusive);`
  - `sd_bus_message_append` (function, line 1436) `return sd_bus_message_append(reply, "d", transfer_percent_as_double(t));`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 1439) `static BUS_DEFINE_PROPERTY_GET_ENUM(property_get_type, transfer_type, TransferType);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 1795) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_image_class, ImageClass, image_class_from_string);`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 1804) `SD_JSON_BUILD_PAIR_UNSIGNED("id", t->id), SD_JSON_BUILD_PAIR("type", JSON_BUILD_STRING_UNDERSCORIFY(transfer_type_to_string(t->type))), SD_JSON_BUILD_PAIR_STRING("remote", t->remote), SD_JSON_BUILD_PA`
  - `sd_varlink_error_invalid_parameter_name` (function, line 1912) `return sd_varlink_error_invalid_parameter_name(link, "remote");`
  - `sd_varlink_ref` (function, line 1983) `sd_varlink_ref(link);`
  - `log_setup` (function, line 2081) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 2086) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), &scope, argc, argv);`
  - `umask` (function, line 2092) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2125) `DEFINE_MAIN_FUNCTION(run);`
  - `TRANSFERS_MAX` (macro, line 121) `#define TRANSFERS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/import/import-common.h`, `src/import/oci-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/daemon-util.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/notify-recv.h`, `src/shared/service-util.h`, `src/shared/varlink-io.systemd.Import.h`, `src/shared/varlink-io.systemd.service.h`, `src/shared/web-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`

## src/import/oci-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `oci_image_is_valid` (function, line 19) `bool oci_image_is_valid(const char *n)`
  - `oci_registry_is_valid` (function, line 50) `int oci_registry_is_valid(const char *n)`
  - `oci_tag_is_valid` (function, line 72) `bool oci_tag_is_valid(const char *n)`
  - `oci_ref_parse` (function, line 93) `int oci_ref_parse(
                const char *ref,
                char **ret_registry,
        ...`
  - `oci_ref_normalize` (function, line 150) `int oci_ref_normalize(char **protocol, char **registry, char **image, char **tag)`
  - `oci_digest_string` (function, line 307) `char* oci_digest_string(const struct iovec *iovec)`
  - `oci_make_manifest_url` (function, line 317) `int oci_make_manifest_url(
                const char *protocol,
                const char *repo...`
  - `oci_make_blob_url` (function, line 338) `int oci_make_blob_url(
                const char *protocol,
                const char *reposito...`
  - `urlescape` (function, line 380) `char* urlescape(const char *s)`
  - `assert` (function, line 101) `assert(ref);`
  - `log_debug` (function, line 275) `log_debug("Overriding image to '%s' (was '%s') based on OCI registry database.", data.override_registry, *image);`
  - `strjoin` (function, line 314) `return strjoin("sha256:", h);`
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 378) `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(go_arch, Architecture);`
  - `TAKE_PTR` (function, line 400) `return TAKE_PTR(t);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/import/oci-util.h`, `src/include/musl/string.h`, `src/shared/dns-domain.h`, `src/systemd/sd-json.h`

## src/import/oci-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `oci_ref_valid` (function, line 11) `static inline int oci_ref_valid(const char *ref)`
  - `oci_image_is_valid` (function, line 5) `bool oci_image_is_valid(const char *n);`
  - `oci_registry_is_valid` (function, line 7) `int oci_registry_is_valid(const char *n);`
  - `oci_tag_is_valid` (function, line 8) `bool oci_tag_is_valid(const char *n);`
  - `oci_ref_parse` (function, line 9) `int oci_ref_parse(const char *ref, char **ret_registry, char **ret_image, char **ret_tag);`
  - `oci_ref_normalize` (function, line 21) `int oci_ref_normalize(char **protocol, char **registry, char **image, char **tag);`
  - `oci_digest_string` (function, line 23) `char* oci_digest_string(const struct iovec *iovec);`
  - `oci_make_manifest_url` (function, line 25) `int oci_make_manifest_url(const char *protocol, const char *repository, const char *image, const char *tag, char **ret);`
  - `oci_make_blob_url` (function, line 27) `int oci_make_blob_url(const char *protocol, const char *repository, const char *image, const struct iovec *digest, char **ret);`
  - `go_arch_from_string` (function, line 28) `Architecture go_arch_from_string(const char *s);`
  - `urlescape` (function, line 30) `char* urlescape(const char *s);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/import/pull-oci.c`, `src/import/pull.c`, `src/import/test-oci-util.c`

## src/import/pull-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pull_find_old_etags` (function, line 28) `int pull_find_old_etags(
                const char *url,
                const char *image_root,...`
  - `FOREACH_DIRENT_ALL` (function, line 58) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `hash_url` (function, line 110) `static int hash_url(const char *url, char **ret)`
  - `pull_make_path` (function, line 123) `int pull_make_path(const char *url, const char *etag, const char *image_root, const char *prefix,...`
  - `pull_make_auxiliary_job` (function, line 169) `int pull_make_auxiliary_job(
                PullJob **ret,
                const char *url,
    ...`
  - `is_checksum_file` (function, line 217) `static bool is_checksum_file(const char *fn)`
  - `signature_style_from_filename` (function, line 226) `static SignatureStyle signature_style_from_filename(const char *fn)`
  - `pull_make_verification_jobs` (function, line 247) `int pull_make_verification_jobs(
                PullJob **ret_checksum_job,
                Pull...`
  - `verify_one` (function, line 334) `static int verify_one(PullJob *checksum_job, PullJob *job)`
  - `FOREACH_STRING` (function, line 374) `FOREACH_STRING(separator,
                       " *", /* separator for binary mode */
          ...`
  - `verify_gpg` (function, line 400) `static int verify_gpg(
                const struct iovec *payload,
                const struct ...`
  - `pull_verify` (function, line 520) `int pull_verify(ImportVerify verify,
                PullJob *main_job,
                PullJob *...`
  - `FOREACH_ARGUMENT` (function, line 566) `FOREACH_ARGUMENT(j, main_job, settings_job, roothash_job, roothash_signature_job, verity_job)`
  - `verification_style_from_url` (function, line 593) `int verification_style_from_url(const char *url, VerificationStyle *ret)`
  - `pull_job_restart_with_sha256sum` (function, line 619) `int pull_job_restart_with_sha256sum(PullJob *j, char **ret)`
  - `signature_style_from_url` (function, line 647) `int signature_style_from_url(const char *url, SignatureStyle *ret, char **ret_filename)`
  - `pull_job_restart_with_signature` (function, line 671) `int pull_job_restart_with_signature(PullJob *j, char **ret)`
  - `pull_validate_local` (function, line 728) `bool pull_validate_local(const char *name, ImportFlags flags)`
  - `pull_url_needs_checksum` (function, line 736) `int pull_url_needs_checksum(const char *url)`
  - `assert` (function, line 38) `assert(url);`
  - `strempty` (function, line 143) `strempty(escaped_etag), strempty(suffix));`
  - `free` (function, line 153) `free(path);`
  - `streq` (function, line 223) `return streq(fn, "SHA256SUMS") || endswith(fn, ".sha256");`
  - `strlen` (function, line 387) `strlen(line));`
  - `log_info` (function, line 396) `log_info("SHA256 checksum of %s is valid.", job->url);`
  - `log_error_errno` (function, line 427) `log_error_errno(r, "Failed to write to temporary file: %m");`
  - `execvp` (function, line 483) `execvp("gpg2", (char * const *) cmd);`
  - `_exit` (function, line 487) `_exit(EXIT_FAILURE);`
  - `pidref_done` (function, line 505) `pidref_done(&pidref);`
  - `log_debug` (function, line 553) `log_debug("Main download is a checksum file, can't validate its checksum with itself, skipping.");`
  - `strcpy` (function, line 700) `strcpy(ext, ".gpg");`
  - `assert_not_reached` (function, line 721) `default: assert_not_reached();`
  - `image_name_is_valid` (function, line 733) `return image_name_is_valid(name);`
  - `FILENAME_ESCAPE` (macro, line 25) `#define FILENAME_ESCAPE`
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
  - `pull_find_old_etags` (function, line 11) `int pull_find_old_etags( const char *url, const char *root, int dt, const char *prefix, const char *suffix, char ***etags);`
  - `pull_make_path` (function, line 19) `int pull_make_path( const char *url, const char *etag, const char *image_root, const char *prefix, const char *suffix, char **ret);`
  - `pull_make_auxiliary_job` (function, line 27) `int pull_make_auxiliary_job( PullJob **ret, const char *url, int (*strip_suffixes)(const char *name, char **ret), const char *suffix, ImportVerify verify, CurlGlue *glue, PullJobOpenDisk on_open_disk,`
  - `pull_make_verification_jobs` (function, line 38) `int pull_make_verification_jobs( PullJob **ret_checksum_job, PullJob **ret_signature_job, ImportVerify verify, const char *url, CurlGlue *glue, PullJobFinished on_finished, void *userdata);`
  - `pull_verify` (function, line 46) `int pull_verify( ImportVerify verify, PullJob *main_job, PullJob *checksum_job, PullJob *signature_job, PullJob *settings_job, PullJob *roothash_job, PullJob *roothash_signature_job, PullJob *verity_j`
  - `verification_style_from_url` (function, line 63) `int verification_style_from_url(const char *url, VerificationStyle *ret);`
  - `signature_style_from_url` (function, line 74) `int signature_style_from_url(const char *url, SignatureStyle *ret, char **ret_filename);`
  - `pull_job_restart_with_sha256sum` (function, line 76) `int pull_job_restart_with_sha256sum(PullJob *job, char **ret);`
  - `pull_job_restart_with_signature` (function, line 78) `int pull_job_restart_with_signature(PullJob *job, char **ret);`
  - `pull_validate_local` (function, line 79) `bool pull_validate_local(const char *name, ImportFlags flags);`
  - `pull_url_needs_checksum` (function, line 81) `int pull_url_needs_checksum(const char *url);`
- Depends on: `src/import/import-common.h`, `src/import/pull-job.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`

## src/import/pull-job.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `http_status_ok` (function, line 22) `static int http_status_ok(CURLcode status)`
  - `http_status_etag_exists` (function, line 27) `static int http_status_etag_exists(CURLcode status)`
  - `http_status_need_authentication` (function, line 32) `static int http_status_need_authentication(CURLcode status)`
  - `pull_job_close_disk_fd` (function, line 36) `void pull_job_close_disk_fd(PullJob *j)`
  - `pull_job_unref` (function, line 46) `PullJob* pull_job_unref(PullJob *j)`
  - `pull_job_description` (function, line 76) `static const char* pull_job_description(PullJob *j)`
  - `pull_job_finish` (function, line 82) `static void pull_job_finish(PullJob *j, int ret)`
  - `pull_job_restart` (function, line 101) `int pull_job_restart(PullJob *j, const char *new_url)`
  - `pull_job_content_length_effective` (function, line 150) `static uint64_t pull_job_content_length_effective(PullJob *j)`
  - `pull_job_curl_on_finished` (function, line 159) `void pull_job_curl_on_finished(CurlGlue *g, CURL *curl, CURLcode result)`
  - `pull_job_write_uncompressed` (function, line 367) `static int pull_job_write_uncompressed(const void *p, size_t sz, void *userdata)`
  - `pull_job_write_compressed` (function, line 427) `static int pull_job_write_compressed(PullJob *j, const struct iovec *data)`
  - `pull_job_open_disk` (function, line 464) `static int pull_job_open_disk(PullJob *j)`
  - `pull_job_detect_compression` (function, line 499) `static int pull_job_detect_compression(PullJob *j)`
  - `pull_job_write_callback` (function, line 528) `static size_t pull_job_write_callback(void *contents, size_t size, size_t nmemb, void *userdata)`
  - `pull_job_header_callback` (function, line 573) `static size_t pull_job_header_callback(void *contents, size_t size, size_t nmemb, void *userdata)`
  - `pull_job_progress_callback` (function, line 694) `static int pull_job_progress_callback(void *userdata, curl_off_t dltotal, curl_off_t dlnow, curl_...`
  - `pull_job_new` (function, line 733) `int pull_job_new(
                PullJob **ret,
                const char *url,
               ...`
  - `pull_job_add_request_header` (function, line 775) `int pull_job_add_request_header(PullJob *j, const char *hdr)`
  - `pull_job_begin` (function, line 796) `int pull_job_begin(PullJob *j)`
  - `pull_job_set_accept` (function, line 859) `int pull_job_set_accept(PullJob *j, char * const *l)`
  - `pull_job_set_bearer_token` (function, line 876) `int pull_job_set_bearer_token(PullJob *j, const char *token)`
  - `curl_glue_remove_and_free` (function, line 52) `curl_glue_remove_and_free(j->glue, j->curl);`
  - `curl_slist_free_all` (function, line 54) `curl_slist_free_all(j->request_header);`
  - `import_compress_free` (function, line 55) `import_compress_free(&j->compress);`
  - `free` (function, line 60) `free(j->url);`
  - `strv_free` (function, line 63) `strv_free(j->old_etags);`
  - `iovec_done` (function, line 64) `iovec_done(&j->payload);`
  - `mfree` (function, line 73) `return mfree(j);`
  - `assert` (function, line 78) `assert(j);`
  - `log_info` (function, line 92) `log_info("Download of %s complete.", pull_job_description(j));`
  - `EVP_MD_CTX_free` (function, line 140) `EVP_MD_CTX_free(j->checksum_ctx);`
  - `log_debug` (function, line 295) `log_debug("%s of %s is %s.", EVP_MD_CTX_get0_name(j->checksum_ctx), pull_job_description(j), h);`
  - `timespec_store` (function, line 331) `timespec_store(&ut, j->mtime);`
  - `log_debug_errno` (function, line 335) `log_debug_errno(errno, "Failed to adjust atime/mtime of created image, ignoring: %m");`
  - `log_error_errno` (function, line 346) `log_error_errno(r, "Failed to synchronize file to disk: %m");`
  - `_cleanup_` (function, line 518) `_cleanup_(iovec_done) struct iovec stub = TAKE_STRUCT(j->payload);`
  - `assert_not_reached` (function, line 562) `default: assert_not_reached();`
  - `log_oom` (function, line 602) `log_oom();`
  - `free_and_replace` (function, line 619) `free_and_replace(j->etag, etag);`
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
  - `void` (function, line 13) `typedef void (*PullJobFinished)(PullJob *job);`
  - `int` (function, line 15) `typedef int (*PullJobOpenDisk)(PullJob *job);`
  - `pull_job_new` (function, line 93) `int pull_job_new(PullJob **ret, const char *url, CurlGlue *glue, void *userdata);`
  - `pull_job_unref` (function, line 95) `PullJob* pull_job_unref(PullJob *job);`
  - `pull_job_begin` (function, line 96) `int pull_job_begin(PullJob *j);`
  - `pull_job_curl_on_finished` (function, line 98) `void pull_job_curl_on_finished(CurlGlue *g, CURL *curl, CURLcode result);`
  - `pull_job_close_disk_fd` (function, line 100) `void pull_job_close_disk_fd(PullJob *j);`
  - `pull_job_add_request_header` (function, line 102) `int pull_job_add_request_header(PullJob *j, const char *hdr);`
  - `pull_job_set_accept` (function, line 104) `int pull_job_set_accept(PullJob *j, char * const *l);`
  - `pull_job_set_bearer_token` (function, line 105) `int pull_job_set_bearer_token(PullJob *j, const char *token);`
  - `pull_job_restart` (function, line 106) `int pull_job_restart(PullJob *j, const char *new_url);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 108) `DEFINE_TRIVIAL_CLEANUP_FUNC(PullJob*, pull_job_unref);`
  - `PULL_JOB_IS_COMPLETE` (macro, line 29) `#define PULL_JOB_IS_COMPLETE(j)`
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
  - `oci_layer_state_free` (function, line 96) `static OciLayerState* oci_layer_state_free(OciLayerState *st)`
  - `oci_pull_unref` (function, line 118) `OciPull* oci_pull_unref(OciPull *i)`
  - `oci_pull_new` (function, line 150) `int oci_pull_new(
                OciPull **ret,
                sd_event *event,
               ...`
  - `pull_job_payload_as_json_object` (function, line 202) `static int pull_job_payload_as_json_object(PullJob *j, sd_json_variant **ret)`
  - `oci_index_entry_done` (function, line 237) `static void oci_index_entry_done(OciIndexEntry *entry)`
  - `oci_index_entry_match` (function, line 248) `static bool oci_index_entry_match(OciIndexEntry *entry)`
  - `json_dispatch_oci_digest` (function, line 260) `static int json_dispatch_oci_digest(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `json_dispatch_oci_platform` (function, line 288) `static int json_dispatch_oci_platform(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `json_dispatch_oci_index_entry` (function, line 303) `static int json_dispatch_oci_index_entry(sd_json_variant *v, OciIndexEntry *entry)`
  - `oci_pull_redirect_manifest` (function, line 330) `static int oci_pull_redirect_manifest(OciPull *i, const OciIndexEntry *entry)`
  - `oci_pull_process_index` (function, line 382) `static int oci_pull_process_index(OciPull *i, PullJob *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 423) `JSON_VARIANT_ARRAY_FOREACH(m, index_data.manifests)`
  - `oci_pull_job_on_open_disk` (function, line 448) `static int oci_pull_job_on_open_disk(PullJob *j)`
  - `oci_layer_state_free_wrapper` (function, line 517) `static void oci_layer_state_free_wrapper(void *p)`
  - `oci_manifest_layer_done` (function, line 527) `static void oci_manifest_layer_done(OciManifestLayer *layer)`
  - `oci_layer_dirname_for_digest` (function, line 534) `static int oci_layer_dirname_for_digest(struct iovec *iovec, char **ret)`
  - `oci_pull_queue_layer` (function, line 550) `static int oci_pull_queue_layer(OciPull *i, OciManifestLayer *layer)`
  - `json_dispatch_oci_manifest_layer` (function, line 624) `static int json_dispatch_oci_manifest_layer(sd_json_variant *v, OciManifestLayer *layer)`
  - `oci_manifest_config_done` (function, line 659) `static void oci_manifest_config_done(OciManifestConfig *config)`
  - `oci_pull_fetch_config` (function, line 667) `static int oci_pull_fetch_config(OciPull *i, OciManifestConfig *config)`
  - `json_dispatch_oci_manifest_config` (function, line 714) `static int json_dispatch_oci_manifest_config(sd_json_variant *v, OciManifestConfig *config)`
  - `oci_pull_fetch_layers` (function, line 750) `static int oci_pull_fetch_layers(OciPull *i)`
  - `oci_pull_process_manifest` (function, line 774) `static int oci_pull_process_manifest(OciPull *i, PullJob *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 836) `JSON_VARIANT_ARRAY_FOREACH(m, manifest_data.layers)`
  - `ORDERED_SET_FOREACH` (function, line 874) `ORDERED_SET_FOREACH(q, i->queued_layer_jobs)`
  - `oci_pull_is_done` (function, line 886) `static bool oci_pull_is_done(OciPull *i)`
  - `oci_configuration_done` (function, line 908) `static void oci_configuration_done(OciConfiguration *c)`
  - `print_pair_escaped` (function, line 918) `static int print_pair_escaped(FILE *f, const char *field, const char *value)`
  - `dispatch_unsupported` (function, line 935) `static int dispatch_unsupported(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fl...`
  - `oci_pull_save_nspawn_settings` (function, line 941) `static int oci_pull_save_nspawn_settings(OciPull *i)`
  - `STRV_FOREACH` (function, line 1027) `STRV_FOREACH(e, config_data.env)`
  - `STRV_FOREACH` (function, line 1042) `STRV_FOREACH(z, cmdline)`
  - `oci_pull_save_oci_config` (function, line 1076) `static int oci_pull_save_oci_config(OciPull *i)`
  - `oci_pull_save_mstack` (function, line 1108) `static int oci_pull_save_mstack(OciPull *i)`
  - `oci_pull_make_local` (function, line 1184) `static int oci_pull_make_local(OciPull *i)`
  - `oci_pull_work` (function, line 1210) `static int oci_pull_work(OciPull *i)`
  - `oci_pull_finish` (function, line 1230) `static void oci_pull_finish(OciPull *i, int r)`
  - `oci_pull_job_on_finished_layer` (function, line 1239) `static void oci_pull_job_on_finished_layer(PullJob *j)`
  - `oci_pull_job_on_finished_config` (function, line 1297) `static void oci_pull_job_on_finished_config(PullJob *j)`
  - `oci_pull_job_on_finished_bearer_token` (function, line 1325) `static void oci_pull_job_on_finished_bearer_token(PullJob *j)`
  - `make_bearer_token_url` (function, line 1378) `static int make_bearer_token_url(const char *realm, const char *service, const char *scope, char ...`
  - `oci_pull_process_authentication_challenge` (function, line 1400) `static int oci_pull_process_authentication_challenge(OciPull *i, const char *challenge)`
  - `STRV_FOREACH` (function, line 1431) `STRV_FOREACH(k, l)`
  - `FOREACH_ELEMENT` (function, line 1434) `FOREACH_ELEMENT(f, fields)`
  - `oci_pull_job_on_finished_manifest` (function, line 1483) `static void oci_pull_job_on_finished_manifest(PullJob *j)`
  - `oci_pull_start` (function, line 1543) `int oci_pull_start(
                OciPull *i,
                const char *ref,
                ...`
  - `pidref_done_sigkill_wait` (function, line 100) `pidref_done_sigkill_wait(&st->tar_pid);`
  - `import_remove_tree` (function, line 104) `import_remove_tree( st->temp_path, st->pull ? &st->pull->userns_fd : NULL, st->pull ? st->pull->flags : 0);`
  - `free` (function, line 108) `free(st->temp_path);`
  - `safe_close` (function, line 111) `safe_close(st->tree_fd);`
  - `mfree` (function, line 113) `return mfree(st);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 116) `DEFINE_TRIVIAL_CLEANUP_FUNC(OciLayerState*, oci_layer_state_free);`
  - `pull_job_unref` (function, line 122) `pull_job_unref(i->manifest_job);`
  - `ordered_set_free` (function, line 126) `ordered_set_free(i->queued_layer_jobs);`
  - `set_free` (function, line 127) `set_free(i->active_layer_jobs);`
  - `curl_glue_unref` (function, line 129) `curl_glue_unref(i->glue);`
  - `sd_event_unref` (function, line 131) `sd_event_unref(i->event);`
  - `iovec_done` (function, line 141) `iovec_done(&i->config);`
  - `iovec_done_many_and_free` (function, line 143) `iovec_done_many_and_free(i->layer_digests, i->n_layers);`
  - `assert` (function, line 159) `assert(image_root);`
  - `sd_json_dispatch` (function, line 300) `return sd_json_dispatch(variant, table, flags|SD_JSON_ALLOW_EXTENSIONS, entry);`
  - `json_log` (function, line 324) `json_log(v, SD_JSON_LOG, /* error= */ 0, "Unexpected manifest index entry with media type '%s', skipping.", entry->media_type);`
  - `STRV_MAKE` (function, line 356) `STRV_MAKE("application/vnd.oci.image.manifest.v1+json"));`
  - `free_and_replace_full` (function, line 378) `free_and_replace_full(i->manifest_job, j, pull_job_unref);`
  - `log_error_errno` (function, line 443) `return log_error_errno(SYNTHETIC_ERRNO(ENOENT), "No suitable OCI image manifest found for local system.");`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 446) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(pull_job_hash_ops, void, trivial_hash_func, trivial_compare_func, PullJob, pull_job_unref);`
  - `log_debug` (function, line 576) `log_debug("Layer '%s' already exists, skipping download.", final_path);`
  - `_cleanup_` (function, line 579) `_cleanup_(oci_layer_state_freep) OciLayerState *st = new(OciLayerState, 1);`
  - `TAKE_PTR` (function, line 598) `TAKE_PTR(st);`
  - `log_info` (function, line 868) `log_info("Image %s/%s:%s has %zu layers, %zu already present.", i->repository, i->image, i->tag, i->n_layers, present_layers);`
  - `free_and_replace` (function, line 879) `free_and_replace(q->description, d);`
  - `ordered_set_isempty` (function, line 895) `return ordered_set_isempty(i->queued_layer_jobs) && set_isempty(i->active_layer_jobs);`
  - `fputs` (function, line 927) `fputs(field, f);`
  - `fputc` (function, line 929) `fputc('=', f);`
  - `fprintf` (function, line 1008) `fprintf(f, "# Generated from OCI configuration object\n" "[Exec]\n" "Boot=no\n" "KillSignal=%s\n", signal_to_string(config_data.stop_signal));`
  - `log_notice` (function, line 1121) `log_notice("Creating '%s'", j);`
  - `sd_event_exit` (function, line 1236) `else sd_event_exit(i->event, r);`
  - `pull_job_close_disk_fd` (function, line 1252) `pull_job_close_disk_fd(j);`
  - `pidref_done` (function, line 1259) `pidref_done(&st->tar_pid);`
  - `log_oom` (function, line 1282) `log_oom();`
  - `log_warning` (function, line 1442) `log_warning("Field isn't quoted properly: %s", *k);`
  - `pull_job_begin` (function, line 1602) `return pull_job_begin(i->manifest_job);`
  - `LAYER_MAX` (macro, line 37) `#define LAYER_MAX`
  - `ACTIVE_LAYERS_MAX` (macro, line 39) `#define ACTIVE_LAYERS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/cleanup-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/ordered-set.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/import/curl-util.h`, `src/import/oci-util.h`, `src/import/pull-common.h`, `src/import/pull-oci.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/btrfs-util.h`, `src/shared/dissect-image.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/rm-rf.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/import/pull-oci.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OciPull` (type_alias, line 6) `typedef struct OciPull OciPull;`
  - `void` (function, line 8) `typedef void (*OciPullFinished)(OciPull *pull, int error, void *userdata);`
  - `oci_pull_new` (function, line 10) `int oci_pull_new(OciPull **ret, sd_event *event, const char *image_root, OciPullFinished on_finished, void *userdata);`
  - `oci_pull_unref` (function, line 12) `OciPull* oci_pull_unref(OciPull *i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 13) `DEFINE_TRIVIAL_CLEANUP_FUNC(OciPull*, oci_pull_unref);`
  - `oci_pull_start` (function, line 15) `int oci_pull_start(OciPull *i, const char *ref, const char *local, ImportFlags flags);`
- Depends on: `src/import/import-common.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-oci.c`, `src/import/pull.c`

## src/import/pull-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawPull` (struct, line 32)
  - `RawProgress` (enum, line 24)
  - `raw_pull_unref` (function, line 71) `RawPull* raw_pull_unref(RawPull *p)`
  - `raw_pull_new` (function, line 103) `int raw_pull_new(
                RawPull **ret,
                sd_event *event,
               ...`
  - `raw_pull_report_progress` (function, line 156) `static void raw_pull_report_progress(RawPull *p, RawProgress progress)`
  - `raw_pull_maybe_convert_qcow2` (function, line 227) `static int raw_pull_maybe_convert_qcow2(RawPull *p)`
  - `raw_pull_determine_path` (function, line 275) `static int raw_pull_determine_path(
                RawPull *p,
                const char *suffi...`
  - `raw_pull_copy_auxiliary_file` (function, line 296) `static int raw_pull_copy_auxiliary_file(
                RawPull *p,
                const char *...`
  - `raw_pull_make_local_copy` (function, line 341) `static int raw_pull_make_local_copy(RawPull *p)`
  - `raw_pull_is_done` (function, line 446) `static bool raw_pull_is_done(RawPull *p)`
  - `raw_pull_rename_auxiliary_file` (function, line 468) `static int raw_pull_rename_auxiliary_file(
                RawPull *p,
                const char...`
  - `raw_pull_job_on_finished` (function, line 501) `static void raw_pull_job_on_finished(PullJob *j)`
  - `raw_pull_job_on_open_disk_generic` (function, line 685) `static int raw_pull_job_on_open_disk_generic(
                RawPull *p,
                PullJob...`
  - `raw_pull_job_on_open_disk_raw` (function, line 715) `static int raw_pull_job_on_open_disk_raw(PullJob *j)`
  - `raw_pull_job_on_open_disk_settings` (function, line 755) `static int raw_pull_job_on_open_disk_settings(PullJob *j)`
  - `raw_pull_job_on_open_disk_roothash` (function, line 767) `static int raw_pull_job_on_open_disk_roothash(PullJob *j)`
  - `raw_pull_job_on_open_disk_roothash_signature` (function, line 779) `static int raw_pull_job_on_open_disk_roothash_signature(PullJob *j)`
  - `raw_pull_job_on_open_disk_verity` (function, line 791) `static int raw_pull_job_on_open_disk_verity(PullJob *j)`
  - `raw_pull_job_on_progress` (function, line 803) `static void raw_pull_job_on_progress(PullJob *j)`
  - `raw_pull_start` (function, line 814) `int raw_pull_start(
                RawPull *p,
                const char *url,
                ...`
  - `FOREACH_ARGUMENT` (function, line 962) `FOREACH_ARGUMENT(j,
                         p->raw_job,
                         p->checksum_job...`
  - `pull_job_unref` (function, line 75) `pull_job_unref(p->raw_job);`
  - `curl_glue_unref` (function, line 83) `curl_glue_unref(p->glue);`
  - `sd_event_unref` (function, line 85) `sd_event_unref(p->event);`
  - `unlink_and_free` (function, line 86) `unlink_and_free(p->temp_path);`
  - `free` (function, line 92) `free(p->final_path);`
  - `mfree` (function, line 100) `return mfree(p);`
  - `assert` (function, line 116) `assert(ret);`
  - `assert_not_reached` (function, line 219) `default: assert_not_reached();`
  - `sd_notifyf` (function, line 223) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_debug` (function, line 225) `log_debug("Combined progress %u%%", percent);`
  - `log_info` (function, line 262) `log_info("Unpacking QCOW2 file.");`
  - `close_and_replace` (function, line 271) `close_and_replace(p->raw_job->disk_fd, converted_fd);`
  - `log_debug_errno` (function, line 524) `log_debug_errno(j->error, "Signature job for %s failed, proceeding for now.", j->url);`
  - `log_error_errno` (function, line 559) `log_error_errno(r, "Failed to determine verification style from checksum URL: %m");`
  - `sd_event_exit` (function, line 682) `else sd_event_exit(p->event, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/import/curl-util.h`, `src/import/import-common.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/import/pull-raw.h`, `src/import/qcow2-util.h`, `src/shared/copy.h`, `src/shared/import-util.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/web-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/import/pull-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RawPull` (type_alias, line 7) `typedef struct RawPull RawPull;`
  - `void` (function, line 9) `typedef void (*RawPullFinished)(RawPull *p, int error, void *userdata);`
  - `raw_pull_new` (function, line 11) `int raw_pull_new(RawPull **ret, sd_event *event, const char *image_root, RawPullFinished on_finished, void *userdata);`
  - `raw_pull_unref` (function, line 13) `RawPull* raw_pull_unref(RawPull *p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 14) `DEFINE_TRIVIAL_CLEANUP_FUNC(RawPull*, raw_pull_unref);`
  - `raw_pull_start` (function, line 16) `int raw_pull_start(RawPull *p, const char *url, const char *local, uint64_t offset, uint64_t size_max, ImportFlags flags, ImportVerify verify, const struct iovec *checksum);`
- Depends on: `src/import/import-common.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-raw.c`, `src/import/pull.c`

## src/import/pull-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarPull` (struct, line 41)
  - `TarProgress` (enum, line 34)
  - `tar_pull_unref` (function, line 73) `TarPull* tar_pull_unref(TarPull *p)`
  - `tar_pull_new` (function, line 104) `int tar_pull_new(
                TarPull **ret,
                sd_event *event,
               ...`
  - `tar_pull_report_progress` (function, line 161) `static void tar_pull_report_progress(TarPull *p, TarProgress progress)`
  - `tar_pull_determine_path` (function, line 225) `static int tar_pull_determine_path(
                TarPull *p,
                const char *suffi...`
  - `tar_pull_make_local_copy` (function, line 246) `static int tar_pull_make_local_copy(TarPull *p)`
  - `tar_pull_is_done` (function, line 406) `static bool tar_pull_is_done(TarPull *p)`
  - `tar_pull_job_on_finished` (function, line 422) `static void tar_pull_job_on_finished(PullJob *j)`
  - `tar_pull_job_on_open_disk_tar` (function, line 601) `static int tar_pull_job_on_open_disk_tar(PullJob *j)`
  - `tar_pull_job_on_open_disk_settings` (function, line 686) `static int tar_pull_job_on_open_disk_settings(PullJob *j)`
  - `tar_pull_job_on_progress` (function, line 711) `static void tar_pull_job_on_progress(PullJob *j)`
  - `tar_pull_start` (function, line 722) `int tar_pull_start(
                TarPull *p,
                const char *url,
                ...`
  - `FOREACH_ARGUMENT` (function, line 808) `FOREACH_ARGUMENT(j,
                         p->tar_job,
                         p->checksum_job...`
  - `pidref_done_sigkill_wait` (function, line 77) `pidref_done_sigkill_wait(&p->tar_pid);`
  - `pull_job_unref` (function, line 79) `pull_job_unref(p->tar_job);`
  - `curl_glue_unref` (function, line 84) `curl_glue_unref(p->glue);`
  - `sd_event_unref` (function, line 86) `sd_event_unref(p->event);`
  - `import_remove_tree` (function, line 89) `import_remove_tree(p->temp_path, &p->userns_fd, p->flags);`
  - `free` (function, line 90) `free(p->temp_path);`
  - `unlink_and_free` (function, line 92) `unlink_and_free(p->settings_temp_path);`
  - `safe_close` (function, line 98) `safe_close(p->tree_fd);`
  - `mfree` (function, line 101) `return mfree(p);`
  - `assert` (function, line 117) `assert(image_root);`
  - `assert_not_reached` (function, line 205) `default: assert_not_reached();`
  - `sd_notifyf` (function, line 215) `sd_notifyf(false, "X_IMPORT_PROGRESS=%u%%", percent);`
  - `log_debug` (function, line 220) `log_debug("Combined progress %u%%", percent);`
  - `name` (function, line 260) `* under a local image name (which may then be modified) */ assert(p->final_path);`
  - `clear_progress_bar` (function, line 365) `clear_progress_bar(/* prefix= */ NULL);`
  - `log_info` (function, line 367) `log_info("Created new local image '%s'.", p->local);`
  - `log_debug_errno` (function, line 442) `log_debug_errno(j->error, "Signature job for %s failed, proceeding for now.", j->url);`
  - `log_error_errno` (function, line 462) `log_error_errno(r, "Failed to determine verification style from checksum URL: %m");`
  - `pull_job_close_disk_fd` (function, line 475) `pull_job_close_disk_fd(p->tar_job);`
  - `pidref_done` (function, line 483) `pidref_done(&p->tar_pid);`
  - `sd_event_exit` (function, line 598) `else sd_event_exit(p->event, r);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/import/curl-util.h`, `src/import/pull-common.h`, `src/import/pull-job.h`, `src/import/pull-tar.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/dissect-image.h`, `src/shared/install-file.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/web-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/import/pull-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TarPull` (type_alias, line 7) `typedef struct TarPull TarPull;`
  - `void` (function, line 9) `typedef void (*TarPullFinished)(TarPull *p, int error, void *userdata);`
  - `tar_pull_new` (function, line 11) `int tar_pull_new(TarPull **ret, sd_event *event, const char *image_root, TarPullFinished on_finished, void *userdata);`
  - `tar_pull_unref` (function, line 13) `TarPull* tar_pull_unref(TarPull *p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 14) `DEFINE_TRIVIAL_CLEANUP_FUNC(TarPull*, tar_pull_unref);`
  - `tar_pull_start` (function, line 16) `int tar_pull_start(TarPull *p, const char *url, const char *local, ImportFlags flags, ImportVerify verify, const struct iovec *checksum);`
- Depends on: `src/import/import-common.h`, `src/shared/import-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/import/pull-tar.c`, `src/import/pull.c`

## src/import/pull.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_local` (function, line 44) `static int normalize_local(const char *local, const char *url, char **ret)`
  - `on_tar_finished` (function, line 109) `static void on_tar_finished(TarPull *pull, int error, void *userdata)`
  - `verb_pull_tar` (function, line 119) `static int verb_pull_tar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_raw_finished` (function, line 179) `static void on_raw_finished(RawPull *pull, int error, void *userdata)`
  - `verb_pull_raw` (function, line 189) `static int verb_pull_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `on_oci_finished` (function, line 248) `static void on_oci_finished(OciPull *pull, int error, void *userdata)`
  - `verb_pull_oci` (function, line 258) `static int verb_pull_oci(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 313) `static int help(void)`
  - `verb_help` (function, line 358) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 362) `static int parse_argv(int argc, char *argv[])`
  - `parse_env` (function, line 636) `static void parse_env(void)`
  - `pull_main` (function, line 661) `static int pull_main(int argc, char *argv[])`
  - `run` (function, line 673) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 41) `STATIC_DESTRUCTOR_REGISTER(arg_checksum, iovec_done);`
  - `log_error_errno` (function, line 80) `return log_error_errno(SYNTHETIC_ERRNO(EEXIST), "Image '%s' already exists.", local);`
  - `log_info` (function, line 95) `else log_info("Pulling '%s', saving as '%s'.", url, ll);`
  - `assert` (function, line 112) `assert(pull);`
  - `sd_event_exit` (function, line 116) `sd_event_exit(event, ABS(error));`
  - `ansi_underline` (function, line 351) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `version` (function, line 424) `case ARG_VERSION: return version();`
  - `iovec_done` (function, line 457) `iovec_done(&arg_checksum);`
  - `SET_FLAG` (function, line 473) `SET_FLAG(arg_import_flags, IMPORT_PULL_SETTINGS, r);`
  - `assert_not_reached` (function, line 599) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 670) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `setlocale` (function, line 676) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 678) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 690) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/env-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/import/import-common.h`, `src/import/oci-util.h`, `src/import/pull-oci.h`, `src/import/pull-raw.h`, `src/import/pull-tar.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/discover-image.h`, `src/shared/import-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/verbs.h`, `src/shared/web-util.h`, `src/systemd/sd-event.h`

## src/import/qcow2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `magic` (type_alias, line 15) `typedef struct _packed_ Header { be32_t magic;`
  - `HEADER_HEADER_LENGTH` (function, line 55) `static uint32_t HEADER_HEADER_LENGTH(const Header *h)`
  - `copy_cluster` (function, line 62) `static int copy_cluster(
                int sfd, uint64_t soffset,
                int dfd, uint...`
  - `decompress_cluster` (function, line 90) `static int decompress_cluster(
                int sfd, uint64_t soffset,
                int dfd...`
  - `normalize_offset` (function, line 145) `static int normalize_offset(
                const Header *header,
                uint64_t p,
  ...`
  - `verify_header` (function, line 191) `static int verify_header(const Header *header)`
  - `qcow2_convert` (function, line 227) `int qcow2_convert(int qcow2_fd, int raw_fd)`
  - `qcow2_detect` (function, line 321) `int qcow2_detect(int fd)`
  - `be32toh` (function, line 59) `return be32toh(h->header_length);`
  - `inflateEnd` (function, line 133) `inflateEnd(&s);`
  - `assert` (function, line 193) `assert(header);`
  - `HEADER_CLUSTER_SIZE` (function, line 313) `HEADER_CLUSTER_SIZE(&header), buffer1);`
  - `QCOW2_MAGIC` (macro, line 9) `#define QCOW2_MAGIC`
  - `QCOW2_COPIED` (macro, line 11) `#define QCOW2_COPIED`
  - `QCOW2_COMPRESSED` (macro, line 13) `#define QCOW2_COMPRESSED`
  - `QCOW2_ZERO` (macro, line 14) `#define QCOW2_ZERO`
  - `HEADER_MAGIC` (macro, line 44) `#define HEADER_MAGIC(header)`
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
  - `qcow2_detect` (function, line 3) `int qcow2_detect(int fd);`
  - `qcow2_convert` (function, line 5) `int qcow2_convert(int qcow2_fd, int raw_fd);`
- Imported by: `src/import/import-raw.c`, `src/import/pull-raw.c`, `src/import/qcow2-util.c`, `src/import/test-qcow2.c`

## src/import/test-oci-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_urlescape_one` (function, line 5) `static void test_urlescape_one(const char *s, const char *expected)`
  - `TEST` (function, line 11) `TEST(urlescape)`
  - `ASSERT_STREQ` (function, line 8) `ASSERT_STREQ(t, expected);`
  - `DEFINE_TEST_MAIN` (function, line 21) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/import/oci-util.h`, `src/shared/tests.h`

## src/import/test-qcow2.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 9) `int main(int argc, char *argv[])`
  - `test_setup_logging` (function, line 13) `test_setup_logging(LOG_DEBUG);`
  - `log_error` (function, line 17) `log_error("Needs two arguments.");`
  - `log_error_errno` (function, line 23) `log_error_errno(errno, "Can't open source file: %m");`
- Depends on: `src/basic/fd-util.h`, `src/basic/log.h`, `src/import/qcow2-util.h`, `src/include/override/fcntl.h`, `src/shared/tests.h`

## src/import/test-tar.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char **argv)`
  - `test_setup_logging` (function, line 14) `test_setup_logging(LOG_DEBUG);`
  - `log_error_errno` (function, line 26) `else return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unknown operation '%s'.", argv[1]);`
  - `DEFINE_MAIN_FUNCTION` (function, line 57) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/shared/libarchive-util.h`, `src/shared/main-func.h`, `src/shared/tar-util.h`, `src/shared/tests.h`
