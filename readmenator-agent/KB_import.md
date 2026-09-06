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

## src/import/curl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CurlGlue` (struct, line 10)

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

## src/import/export-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/import/export-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/import/import-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IMPORT_BUFFER_SIZE` (macro, line 52)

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

## src/import/import-compress.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImportCompress` (struct, line 26)

## src/import/import-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ProgressInfo` (struct, line 44)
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

## src/import/import-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Transfer` (struct, line 26)
  - `transfer_destroy_many` (function, line 41) `static void transfer_destroy_many(Transfer *transfers, size_t n)`
  - `FOREACH_ARRAY` (function, line 43) `FOREACH_ARRAY(t, transfers, n)`
  - `parse_pull_expression` (function, line 55) `static int parse_pull_expression(const char *v)`
  - `parse_proc_cmdline_item` (function, line 234) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 264) `static int parse_credentials(void)`
  - `transfer_get_local_path` (function, line 300) `static char *transfer_get_local_path(const Transfer *t)`
  - `transfer_generate` (function, line 317) `static int transfer_generate(const Transfer *t)`
  - `generate` (function, line 416) `static int generate(void)`
  - `run` (function, line 425) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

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

## src/import/import-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/import/import-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `PROGRESS_PREFIX` (macro, line 50)

## src/import/importd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Transfer` (struct, line 67)
  - `Manager` (struct, line 103)
  - `p` (struct, line 1818)
  - `p` (struct, line 1867)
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
  - `TRANSFERS_MAX` (macro, line 121)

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

## src/import/oci-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `oci_ref_valid` (function, line 11) `static inline int oci_ref_valid(const char *ref)`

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
  - `FILENAME_ESCAPE` (macro, line 25)
  - `HASH_URL_THRESHOLD_LENGTH` (macro, line 27)

## src/import/pull-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/import/pull-job.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PullJob` (struct, line 32)
  - `PULL_JOB_IS_COMPLETE` (macro, line 29)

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
  - `LAYER_MAX` (macro, line 37)
  - `ACTIVE_LAYERS_MAX` (macro, line 39)

## src/import/pull-oci.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/import/pull-raw.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RawPull` (struct, line 32)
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

## src/import/pull-raw.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/import/pull-tar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TarPull` (struct, line 41)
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

## src/import/pull-tar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/import/qcow2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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
  - `QCOW2_MAGIC` (macro, line 9)
  - `QCOW2_COPIED` (macro, line 11)
  - `QCOW2_COMPRESSED` (macro, line 13)
  - `QCOW2_ZERO` (macro, line 14)
  - `HEADER_MAGIC` (macro, line 44)
  - `HEADER_VERSION` (macro, line 46)
  - `HEADER_CLUSTER_BITS` (macro, line 47)
  - `HEADER_CLUSTER_SIZE` (macro, line 48)
  - `HEADER_L2_BITS` (macro, line 49)
  - `HEADER_SIZE` (macro, line 50)
  - `HEADER_CRYPT_METHOD` (macro, line 51)
  - `HEADER_L1_SIZE` (macro, line 52)
  - `HEADER_L2_SIZE` (macro, line 53)
  - `HEADER_L1_TABLE_OFFSET` (macro, line 54)

## src/import/qcow2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/import/test-oci-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_urlescape_one` (function, line 5) `static void test_urlescape_one(const char *s, const char *expected)`
  - `TEST` (function, line 11) `TEST(urlescape)`

## src/import/test-qcow2.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 9) `int main(int argc, char *argv[])`

## src/import/test-tar.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char **argv)`
