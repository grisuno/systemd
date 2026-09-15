# Subsystem: journal-remote

## src/journal-remote/fuzz-journal-remote.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 20) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 31) `fuzz_setup_logging();`
  - `assert_se` (function, line 33) `assert_se(mkdtemp_malloc("/tmp/fuzz-journal-remote-XXXXXX", &tmp) >= 0);`
  - `ASSERT_OK_POSITIVE` (function, line 52) `ASSERT_OK_POSITIVE(journal_remote_add_source(&s, fdin, (char*) "fuzz-data", false));`
  - `TAKE_FD` (function, line 54) `TAKE_FD(fdin_close);`
  - `log_error_errno` (function, line 65) `log_error_errno(r, "sd_journal_open_files([\"%s\"]) failed: %m", name);`
  - `ASSERT_OK` (function, line 80) `ASSERT_OK(show_journal(dev_null ?: stdout, j, mode, 0, 0, -1, 0, NULL));`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/memfd-util.h`, `src/basic/path-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdlib.h`, `src/journal-remote/journal-remote.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-compression-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compression_config_put` (function, line 10) `static int compression_config_put(OrderedHashmap **configs, Compression c, int level)`
  - `compression_configs_mangle` (function, line 48) `int compression_configs_mangle(OrderedHashmap **configs)`
  - `config_parse_compression` (function, line 82) `int config_parse_compression(
                const char *unit,
                const char *filen...`
  - `assert` (function, line 12) `assert(configs);`
  - `TAKE_PTR` (function, line 33) `TAKE_PTR(new_config);`
  - `ORDERED_HASHMAP_FOREACH` (function, line 39) `ORDERED_HASHMAP_FOREACH(cc, *configs) if (cc->algorithm != COMPRESSION_NONE) free(ordered_hashmap_remove(*configs, INT_TO_PTR(cc->algorithm)));`
  - `free` (function, line 44) `free(ordered_hashmap_get(*configs, INT_TO_PTR(COMPRESSION_NONE)));`
  - `free_and_replace_full` (function, line 79) `return free_and_replace_full(*configs, h, ordered_hashmap_free);`
  - `log_syntax` (function, line 126) `log_syntax(unit, LOG_WARNING, filename, line, r, "Compression level must be positive, ignoring: %s", q);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/journal-remote/journal-compression-util.h`

## src/journal-remote/journal-compression-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CompressionConfig` (struct, line 8)
  - `algorithm` (type_alias, line 7) `typedef struct CompressionConfig { Compression algorithm;`
  - `compression_configs_mangle` (function, line 12) `int compression_configs_mangle(OrderedHashmap **configs);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 14) `CONFIG_PARSER_PROTOTYPE(config_parse_compression);`
- Depends on: `src/basic/compress.h`, `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.h`

## src/journal-remote/journal-gatewayd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RequestMeta` (struct, line 56)
  - `request_meta` (function, line 86) `static RequestMeta *request_meta(void **connection_cls)`
  - `request_meta_free` (function, line 101) `static void request_meta_free(
                void *cls,
                struct MHD_Connection *...`
  - `open_journal` (function, line 120) `static int open_journal(RequestMeta *m)`
  - `request_meta_ensure_tmp` (function, line 134) `static int request_meta_ensure_tmp(RequestMeta *m)`
  - `request_reader_entries` (function, line 154) `static ssize_t request_reader_entries(
                void *cls,
                uint64_t pos,
 ...`
  - `request_parse_accept` (function, line 302) `static int request_parse_accept(
                RequestMeta *m,
                struct MHD_Conne...`
  - `request_parse_range_skip_and_n_entries` (function, line 329) `static int request_parse_range_skip_and_n_entries(
                RequestMeta *m,
              ...`
  - `request_parse_range_entries` (function, line 364) `static int request_parse_range_entries(
                RequestMeta *m,
                const cha...`
  - `request_parse_range_time` (function, line 394) `static int request_parse_range_time(
                RequestMeta *m,
                const char *...`
  - `request_parse_range` (function, line 450) `static int request_parse_range(
                RequestMeta *m,
                struct MHD_Connec...`
  - `request_parse_arguments_iterator` (function, line 481) `static mhd_result request_parse_arguments_iterator(
                void *cls,
                en...`
  - `request_parse_arguments` (function, line 558) `static int request_parse_arguments(
                RequestMeta *m,
                struct MHD_Co...`
  - `request_handler_entries` (function, line 571) `static int request_handler_entries(
                struct MHD_Connection *connection,
          ...`
  - `output_field` (function, line 626) `static int output_field(FILE *f, OutputMode m, const char *d, size_t l)`
  - `request_reader_fields` (function, line 648) `static ssize_t request_reader_fields(
                void *cls,
                uint64_t pos,
  ...`
  - `request_handler_fields` (function, line 722) `static int request_handler_fields(
                struct MHD_Connection *connection,
           ...`
  - `request_handler_redirect` (function, line 754) `static int request_handler_redirect(
                struct MHD_Connection *connection,
         ...`
  - `request_handler_file` (function, line 779) `static int request_handler_file(
                struct MHD_Connection *connection,
             ...`
  - `get_virtualization` (function, line 810) `static int get_virtualization(char **v)`
  - `request_handler_machine` (function, line 833) `static int request_handler_machine(
                struct MHD_Connection *connection,
          ...`
  - `output_boot` (function, line 908) `static int output_boot(FILE *f, LogId boot, int boot_display_index)`
  - `request_reader_boots` (function, line 925) `static ssize_t request_reader_boots(
                void *cls,
                uint64_t pos,
   ...`
  - `request_handler_boots` (function, line 1004) `static int request_handler_boots(
                struct MHD_Connection *connection,
            ...`
  - `request_handler` (function, line 1034) `static mhd_result request_handler(
                void *cls,
                struct MHD_Connecti...`
  - `help` (function, line 1086) `static int help(void)`
  - `parse_argv` (function, line 1113) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1247) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 49) `STATIC_DESTRUCTOR_REGISTER(arg_key_pem, erase_and_freep);`
  - `assert` (function, line 89) `assert(connection_cls);`
  - `sd_journal_close` (function, line 112) `sd_journal_close(m->journal);`
  - `safe_fclose` (function, line 114) `safe_fclose(m->tmp);`
  - `free` (function, line 116) `free(m->cursor);`
  - `sd_journal_open` (function, line 131) `else return sd_journal_open(&m->journal, (arg_merge ? 0 : SD_JOURNAL_LOCAL_ONLY) | arg_journal_type);`
  - `log_error_errno` (function, line 189) `log_error_errno(r, "Failed to skip journal entries: %m");`
  - `log_error` (function, line 296) `log_error("Failed to read from file: %s", STRERROR_OR_EOF(errno));`
  - `MHD_get_connection_values` (function, line 567) `MHD_get_connection_values(connection, MHD_GET_ARGUMENT_KIND, request_parse_arguments_iterator, m);`
  - `MHD_queue_response` (function, line 623) `return MHD_queue_response(connection, MHD_HTTP_OK, response);`
  - `json_escape` (function, line 639) `json_escape(f, eq+1, j, OUTPUT_FULL_WIDTH);`
  - `fwrite` (function, line 642) `fwrite(eq+1, 1, j, f);`
  - `fputc` (function, line 643) `fputc('\n', f);`
  - `TAKE_PTR` (function, line 771) `TAKE_PTR(page);`
  - `TAKE_FD` (function, line 803) `TAKE_FD(fd);`
  - `SD_ID128_FORMAT_VAL` (function, line 887) `SD_ID128_FORMAT_VAL(mid), SD_ID128_FORMAT_VAL(bid), hostname_cleanup(hostname), os_release_pretty_name(pretty_name, os_name), v ?: "bare", usage, cutoff_from, cutoff_to);`
  - `SD_JSON_BUILD_OBJECT` (function, line 915) `SD_JSON_BUILD_OBJECT( SD_JSON_BUILD_PAIR_INTEGER("index", boot_display_index), SD_JSON_BUILD_PAIR_ID128("boot_id", boot.id), SD_JSON_BUILD_PAIR_UNSIGNED("first_entry", boot.first_usec), SD_JSON_BUILD_`
  - `sd_json_variant_dump` (function, line 922) `return sd_json_variant_dump(json, SD_JSON_FORMAT_SEQ, f, /* prefix= */ NULL);`
  - `mhd_respond` (function, line 1083) `return mhd_respond(connection, MHD_HTTP_NOT_FOUND, "Not found.");`
  - `printf` (function, line 1094) `printf("%s [OPTIONS...] ...\n\n" "HTTP server for journal events.\n\n" " -h --help Show this help\n" " --version Show package version\n" " --cert=CERT.PEM Server certificate in PEM format\n" " --key=K`
  - `version` (function, line 1151) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 1228) `default: assert_not_reached();`
  - `log_setup` (function, line 1282) `log_setup();`
  - `journal_browse_prepare` (function, line 1288) `journal_browse_prepare();`
  - `assert_se` (function, line 1290) `assert_se(sigaction(SIGTERM, &sigterm, NULL) >= 0);`
  - `pause` (function, line 1329) `pause();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1334) `DEFINE_MAIN_FUNCTION(run);`
  - `JOURNAL_WAIT_TIMEOUT` (macro, line 39) `#define JOURNAL_WAIT_TIMEOUT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glob-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-remote.h`, `src/journal-remote/microhttpd-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/bus-locator.h`, `src/shared/hostname-setup.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/output-mode.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-header-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `header_name_is_valid` (function, line 31) `bool header_name_is_valid(const char *e)`
  - `header_value_is_valid` (function, line 41) `bool header_value_is_valid(const char *e)`
  - `header_put` (function, line 51) `int header_put(OrderedHashmap **headers, const char *name, const char *value)`
  - `config_parse_header` (function, line 63) `int config_parse_header(
                const char *unit,
                const char *filename,
...`
  - `in_charset` (function, line 38) `return in_charset(e, VALID_HEADER_NAME_CHARS);`
  - `assert` (function, line 53) `assert(headers);`
  - `string_strv_ordered_hashmap_put` (function, line 60) `return string_strv_ordered_hashmap_put(headers, name, value);`
  - `log_syntax` (function, line 93) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to unescape headers, ignoring: %s", rvalue);`
  - `VALID_HEADER_NAME_CHARS` (macro, line 16) `#define VALID_HEADER_NAME_CHARS`
  - `HEADER_NAME_LENGTH_MAX` (macro, line 18) `#define HEADER_NAME_LENGTH_MAX`
  - `HEADER_VALUE_LENGTH_MAX` (macro, line 22) `#define HEADER_VALUE_LENGTH_MAX`
  - `VALID_HEADER_VALUE_CHARS` (macro, line 29) `#define VALID_HEADER_VALUE_CHARS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/journal-remote/journal-header-util.h`

## src/journal-remote/journal-header-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `header_value_is_valid` (function, line 6) `bool header_value_is_valid(const char *value);`
  - `header_name_is_valid` (function, line 8) `bool header_name_is_valid(const char *value);`
  - `header_put` (function, line 10) `int header_put(OrderedHashmap **headers, const char *name, const char *value);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 12) `CONFIG_PARSER_PROTOTYPE(config_parse_header);`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/test-journal-header-util.c`

## src/journal-remote/journal-remote-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MHDDaemonWrapper` (struct, line 93)
  - `fd` (type_alias, line 92) `typedef struct MHDDaemonWrapper { uint64_t fd;`
  - `MHDDaemonWrapper_free` (function, line 100) `static MHDDaemonWrapper* MHDDaemonWrapper_free(MHDDaemonWrapper *d)`
  - `spawn_child` (function, line 126) `static int spawn_child(const char *child, char **argv)`
  - `spawn_curl` (function, line 159) `static int spawn_curl(const char *url)`
  - `spawn_getter` (function, line 173) `static int spawn_getter(const char *getter)`
  - `build_accept_encoding` (function, line 198) `static int build_accept_encoding(char **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 211) `ORDERED_HASHMAP_FOREACH(cc, arg_compression)`
  - `request_meta` (function, line 221) `static int request_meta(void **connection_cls, int fd, char *hostname)`
  - `request_meta_free` (function, line 250) `static void request_meta_free(void *cls,
                              struct MHD_Connection *con...`
  - `process_http_upload` (function, line 266) `static int process_http_upload(
                struct MHD_Connection *connection,
              ...`
  - `request_handler` (function, line 337) `static mhd_result request_handler(
                void *cls,
                struct MHD_Connecti...`
  - `setup_microhttpd_server` (function, line 457) `static int setup_microhttpd_server(RemoteServer *s,
                                   int fd,
  ...`
  - `setup_microhttpd_socket` (function, line 579) `static int setup_microhttpd_socket(RemoteServer *s,
                                   const char...`
  - `null_timer_event_handler` (function, line 595) `static int null_timer_event_handler(sd_event_source *timer_event,
                               ...`
  - `dispatch_http_event` (function, line 601) `static int dispatch_http_event(sd_event_source *event,
                               int fd,
   ...`
  - `setup_raw_socket` (function, line 636) `static int setup_raw_socket(RemoteServer *s, const char *address)`
  - `create_remoteserver` (function, line 646) `static int create_remoteserver(
                RemoteServer *s,
                const char *key,...`
  - `STRV_FOREACH` (function, line 762) `STRV_FOREACH(file, arg_files)`
  - `negative_fd` (function, line 800) `static int negative_fd(const char *spec)`
  - `parse_config` (function, line 815) `static int parse_config(void)`
  - `help` (function, line 838) `static int help(void)`
  - `parse_argv` (function, line 875) `static int parse_argv(int argc, char *argv[])`
  - `load_certificates` (function, line 1102) `static int load_certificates(char **key, char **cert, char **trust)`
  - `run` (function, line 1143) `static int run(int argc, char **argv)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 69) `STATIC_DESTRUCTOR_REGISTER(arg_url, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 87) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(journal_write_split_mode, JournalWriteSplitMode);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 89) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_write_split_mode, journal_write_split_mode, JournalWriteSplitMode);`
  - `mfree` (function, line 110) `return mfree(d);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 113) `DEFINE_TRIVIAL_CLEANUP_FUNC(MHDDaemonWrapper*, MHDDaemonWrapper_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 115) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( mhd_daemon_hash_ops, uint64_t, uint64_hash_func, uint64_compare_func, MHDDaemonWrapper, MHDDaemonWrapper_free);`
  - `safe_close_pair` (function, line 140) `safe_close_pair(fd);`
  - `execvp` (function, line 146) `execvp(child, argv);`
  - `log_error_errno` (function, line 147) `log_error_errno(errno, "Failed to exec child %s: %m", child);`
  - `_exit` (function, line 148) `_exit(EXIT_FAILURE);`
  - `safe_close` (function, line 150) `safe_close(fd[1]);`
  - `assert` (function, line 177) `assert(getter);`
  - `_cleanup_` (function, line 235) `_cleanup_(source_freep) RemoteSource *source = source_new(fd, true, hostname, writer);`
  - `log_debug` (function, line 239) `log_debug("Added RemoteSource as connection metadata %p", source);`
  - `source_free` (function, line 262) `source_free(s);`
  - `log_trace` (function, line 278) `log_trace("%s: connection %p, %zu bytes", __func__, connection, *upload_data_size);`
  - `log_warning_errno` (function, line 314) `else log_warning_errno(r, "Failed to process data, aborting connection %p: %m", connection);`
  - `log_warning` (function, line 328) `log_warning("Premature EOF byte. %zu bytes lost.", remaining);`
  - `mhd_respondf` (function, line 329) `return mhd_respondf(connection, 0, MHD_HTTP_EXPECTATION_FAILED, "Premature EOF. %zu bytes of trailing data not processed.", remaining);`
  - `mhd_respond_with_encoding` (function, line 334) `return mhd_respond_with_encoding(connection, MHD_HTTP_ACCEPTED, source->encoding, "OK.");`
  - `log_error` (function, line 424) `log_error("MHD_get_connection_info failed: cannot get remote fd");`
  - `mhd_respond` (function, line 425) `return mhd_respond(connection, MHD_HTTP_INTERNAL_SERVER_ERROR, "Cannot check remote address.");`
  - `TAKE_PTR` (function, line 571) `TAKE_PTR(d);`
  - `journal_remote_add_raw_socket` (function, line 643) `return journal_remote_add_raw_socket(s, fd);`
  - `log_info` (function, line 707) `log_info("Spawning getter %s...", arg_getter);`
  - `config_parse_standard_file_with_dropins` (function, line 830) `return config_parse_standard_file_with_dropins( "systemd/journal-remote.conf", "Remote\0", config_item_table_lookup, items, CONFIG_PARSE_WARN, /* userdata= */ NULL);`
  - `version` (function, line 923) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 1042) `default: assert_not_reached();`
  - `log_setup` (function, line 1150) `log_setup();`
  - `journal_browse_prepare` (function, line 1164) `journal_browse_prepare();`
  - `journal_reset_metrics` (function, line 1182) `journal_reset_metrics(&s.metrics);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1225) `DEFINE_MAIN_FUNCTION(run);`
  - `PRIV_KEY_FILE` (macro, line 35) `#define PRIV_KEY_FILE`
  - `CERT_FILE` (macro, line 37) `#define CERT_FILE`
  - `TRUST_FILE` (macro, line 38) `#define TRUST_FILE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/journal-remote/journal-compression-util.h`, `src/journal-remote/journal-remote-write.h`, `src/journal-remote/journal-remote.h`, `src/journal-remote/microhttpd-util.h`, `src/shared/conf-parser.h`, `src/shared/daemon-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/parse-helpers.h`, `src/shared/pretty-print.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote-parse.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `source_free` (function, line 8) `RemoteSource* source_free(RemoteSource *source)`
  - `source_new` (function, line 29) `RemoteSource* source_new(int fd, bool passive_fd, char *name, Writer *writer)`
  - `process_source` (function, line 49) `int process_source(RemoteSource *source, JournalFileFlags file_flags)`
  - `journal_importer_cleanup` (function, line 12) `journal_importer_cleanup(&source->importer);`
  - `log_trace` (function, line 14) `log_trace("Writer ref count %u", source->writer->n_ref);`
  - `writer_unref` (function, line 16) `writer_unref(source->writer);`
  - `sd_event_source_unref` (function, line 17) `sd_event_source_unref(source->event);`
  - `free` (function, line 20) `free(source->encoding);`
  - `mfree` (function, line 22) `return mfree(source);`
  - `log_debug` (function, line 31) `log_debug("Creating source for %sfd:%d (%s)", passive_fd ? "passive " : "", fd, name);`
  - `assert` (function, line 34) `assert(fd >= 0);`
  - `log_warning` (function, line 65) `log_warning("Entry with no payload, skipping");`
  - `log_warning_errno` (function, line 77) `log_warning_errno(r, "Entry is invalid, ignoring.");`
  - `log_error_errno` (function, line 80) `log_error_errno(r, "Failed to write entry of %zu bytes: %m", iovw_size(&source->importer.iovw));`
  - `journal_importer_drop_iovw` (function, line 84) `freeing: journal_importer_drop_iovw(&source->importer);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/journal-remote/journal-remote-parse.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote-parse.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteSource` (struct, line 9)
  - `importer` (type_alias, line 8) `typedef struct RemoteSource { JournalImporter importer;`
  - `source_new` (function, line 19) `RemoteSource* source_new(int fd, bool passive_fd, char *name, Writer *writer);`
  - `source_free` (function, line 21) `RemoteSource* source_free(RemoteSource *source);`
  - `process_source` (function, line 23) `int process_source(RemoteSource *source, JournalFileFlags file_flags);`
- Depends on: `src/basic/compress.h`, `src/journal-remote/journal-remote-write.h`, `src/shared/journal-importer.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-remote-parse.c`, `src/journal-remote/journal-remote.h`

## src/journal-remote/journal-remote-write.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `do_rotate` (function, line 11) `static int do_rotate(JournalFile **f, MMapCache *m, JournalFileFlags file_flags)`
  - `writer_new` (function, line 27) `int writer_new(RemoteServer *server, Writer **ret)`
  - `writer_free` (function, line 62) `static Writer* writer_free(Writer *w)`
  - `writer_write` (function, line 86) `int writer_write(Writer *w,
                 const struct iovec_wrapper *iovw,
                 c...`
  - `assert` (function, line 14) `assert(f);`
  - `log_error_errno` (function, line 21) `else log_error_errno(r, "Failed to create rotated journal: %m");`
  - `log_debug` (function, line 68) `log_debug("Closing journal file %s.", w->journal->path);`
  - `journal_file_offline_close` (function, line 69) `journal_file_offline_close(w->journal);`
  - `free` (function, line 74) `free(w->hashmap_key);`
  - `mfree` (function, line 81) `return mfree(w);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 84) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Writer, writer, writer_free);`
  - `log_info` (function, line 98) `log_info("%s: Journal header limits reached or header out-of-date, rotating", w->journal->path);`
  - `log_debug_errno` (function, line 127) `log_debug_errno(r, "%s: Write failed, rotating: %m", w->journal->path);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/journal-remote/journal-remote.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`

## src/journal-remote/journal-remote-write.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Writer` (struct, line 8)
  - `JournalWriteSplitMode` (enum, line 33)
  - `RemoteServer` (type_alias, line 5) `typedef struct RemoteServer RemoteServer;`
  - `writer_new` (function, line 21) `int writer_new(RemoteServer *server, Writer **ret);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 24) `DEFINE_TRIVIAL_CLEANUP_FUNC(Writer*, writer_unref);`
  - `writer_write` (function, line 26) `int writer_write(Writer *w, const struct iovec_wrapper *iovw, const dual_timestamp *ts, const sd_id128_t *boot_id, JournalFileFlags file_flags);`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-parse.h`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-remote.h`

## src/journal-remote/journal-remote.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_output` (function, line 24) `static int open_output(RemoteServer *s, Writer *w, const char *host)`
  - `init_writer_hashmap` (function, line 78) `static int init_writer_hashmap(RemoteServer *s)`
  - `journal_remote_get_writer` (function, line 94) `int journal_remote_get_writer(RemoteServer *s, const char *host, Writer **writer)`
  - `get_source_for_fd` (function, line 163) `static int get_source_for_fd(RemoteServer *s,
                             int fd, char *name, Re...`
  - `remove_source` (function, line 196) `static int remove_source(RemoteServer *s, int fd)`
  - `journal_remote_add_source` (function, line 213) `int journal_remote_add_source(RemoteServer *s, int fd, char *name, bool own_name)`
  - `journal_remote_add_raw_socket` (function, line 273) `int journal_remote_add_raw_socket(RemoteServer *s, int fd)`
  - `journal_remote_server_init` (function, line 302) `int journal_remote_server_init(
                RemoteServer *s,
                const char *outp...`
  - `journal_remote_server_destroy` (function, line 338) `void journal_remote_server_destroy(RemoteServer *s)`
  - `journal_remote_handle_raw_source` (function, line 366) `int journal_remote_handle_raw_source(
                sd_event_source *event,
                int...`
  - `dispatch_raw_source_until_block` (function, line 413) `static int dispatch_raw_source_until_block(sd_event_source *event,
                              ...`
  - `dispatch_raw_source_event` (function, line 438) `static int dispatch_raw_source_event(sd_event_source *event,
                                    ...`
  - `dispatch_blocking_source_event` (function, line 462) `static int dispatch_blocking_source_event(sd_event_source *event,
                               ...`
  - `accept_connection` (function, line 469) `static int accept_connection(
                const char *type,
                int fd,
         ...`
  - `dispatch_raw_connection_event` (function, line 522) `static int dispatch_raw_connection_event(
                sd_event_source *event,
               ...`
  - `assert` (function, line 29) `assert(s);`
  - `assert_not_reached` (function, line 54) `default: assert_not_reached();`
  - `log_debug` (function, line 70) `log_debug("Opened output file %s", w->journal->path);`
  - `writer_unref` (function, line 186) `writer_unref(writer);`
  - `log_oom` (function, line 187) `return log_oom();`
  - `source_free` (function, line 206) `source_free(source);`
  - `log_error_errno` (function, line 232) `log_error_errno(r, "Failed to create source for fd:%d (%s): %m", fd, name);`
  - `free` (function, line 234) `free(name);`
  - `xsprintf` (function, line 287) `xsprintf(name, "raw-socket-%d", fd);`
  - `TAKE_FD` (function, line 293) `TAKE_FD(fd_);`
  - `hashmap_free` (function, line 344) `hashmap_free(s->daemons);`
  - `sd_event_source_unref` (function, line 353) `sd_event_source_unref(s->listen_event);`
  - `sd_event_unref` (function, line 355) `sd_event_unref(s->event);`
  - `log_notice` (function, line 399) `log_notice("Entry with too many fields, skipped");`
  - `log_debug_errno` (function, line 407) `log_debug_errno(r, "Closing connection: %m");`
  - `sd_event_source_ref` (function, line 422) `sd_event_source_ref(event);`
  - `REMOTE_JOURNAL_PATH` (macro, line 20) `#define REMOTE_JOURNAL_PATH`
  - `filename_escape` (macro, line 22) `#define filename_escape(s)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-remote-write.h`, `src/journal-remote/journal-remote.h`, `src/shared/journal-file-util.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteServer` (struct, line 8)
  - `journal_remote_server_init` (function, line 31) `int journal_remote_server_init( RemoteServer *s, const char *output, JournalWriteSplitMode split_mode, JournalFileFlags file_flags);`
  - `journal_remote_get_writer` (function, line 37) `int journal_remote_get_writer(RemoteServer *s, const char *host, Writer **writer);`
  - `journal_remote_add_source` (function, line 39) `int journal_remote_add_source(RemoteServer *s, int fd, char *name, bool own_name);`
  - `journal_remote_add_raw_socket` (function, line 41) `int journal_remote_add_raw_socket(RemoteServer *s, int fd);`
  - `journal_remote_handle_raw_source` (function, line 42) `int journal_remote_handle_raw_source( sd_event_source *event, int fd, uint32_t revents, RemoteServer *s);`
  - `journal_remote_server_destroy` (function, line 47) `void journal_remote_server_destroy(RemoteServer *s);`
  - `journal_remote_server_global` (variable, line 27) `extern RemoteServer *journal_remote_server_global;`
  - `JOURNAL_SERVER_MEMORY_MAX` (macro, line 30) `#define JOURNAL_SERVER_MEMORY_MAX`
- Depends on: `src/journal-remote/journal-remote-parse.h`, `src/journal-remote/journal-remote-write.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/fuzz-journal-remote.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-write.c`, `src/journal-remote/journal-remote.c`

## src/journal-remote/journal-upload-journal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_entry` (function, line 20) `static ssize_t write_entry(char *buf, size_t size, Uploader *u)`
  - `check_update_watchdog` (function, line 265) `static void check_update_watchdog(Uploader *u)`
  - `journal_input_callback` (function, line 281) `static size_t journal_input_callback(void *buf, size_t size, size_t nmemb, void *userp)`
  - `close_journal_input` (function, line 367) `void close_journal_input(Uploader *u)`
  - `process_journal_input` (function, line 379) `static int process_journal_input(Uploader *u, int skip)`
  - `check_journal_input` (function, line 396) `int check_journal_input(Uploader *u)`
  - `dispatch_journal_input` (function, line 414) `static int dispatch_journal_input(sd_event_source *event,
                                  int f...`
  - `open_journal_for_upload` (function, line 427) `int open_journal_for_upload(Uploader *u,
                            sd_journal *j,
             ...`
  - `assert` (function, line 23) `assert(size <= SSIZE_MAX);`
  - `log_debug` (function, line 34) `log_debug("Encountered bad or partially written entry while acquiring cursor, leaving.");`
  - `memcpy` (function, line 191) `memcpy(buf + pos, (char*) u->field_data + u->field_pos, tocopy);`
  - `assert_not_reached` (function, line 258) `default: assert_not_reached();`
  - `sd_notify` (function, line 277) `sd_notify(false, "WATCHDOG=1");`
  - `log_oom` (function, line 299) `log_oom();`
  - `log_info` (function, line 311) `log_info("No more entries, closing journal.");`
  - `log_error_errno` (function, line 330) `log_error_errno(r, "Failed to move to next entry in journal: %m");`
  - `log_error` (function, line 342) `log_error("Buffer space is too small to write entry.");`
  - `sd_journal_close` (function, line 373) `sd_journal_close(u->journal);`
  - `start_upload` (function, line 394) `return start_upload(u, journal_input_callback, u);`
  - `sd_journal_set_data_threshold` (function, line 436) `sd_journal_set_data_threshold(j, 0);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/journal-remote/journal-upload.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-upload.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `output_callback` (function, line 97) `static size_t output_callback(char *buf,
                              size_t size,
             ...`
  - `check_cursor_updating` (function, line 115) `static int check_cursor_updating(Uploader *u)`
  - `update_cursor_state` (function, line 137) `static int update_cursor_state(Uploader *u)`
  - `load_cursor_state` (function, line 172) `static int load_cursor_state(Uploader *u)`
  - `start_upload` (function, line 190) `int start_upload(Uploader *u,
                 size_t (*input_callback)(void *ptr,
              ...`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 233) `ORDERED_HASHMAP_FOREACH_KEY(values, name, arg_headers)`
  - `fd_input_callback` (function, line 340) `static size_t fd_input_callback(void *buf, size_t size, size_t nmemb, void *userp)`
  - `close_fd_input` (function, line 387) `static void close_fd_input(Uploader *u)`
  - `dispatch_fd_input` (function, line 394) `static int dispatch_fd_input(sd_event_source *event,
                             int fd,
       ...`
  - `open_file_for_upload` (function, line 421) `static int open_file_for_upload(Uploader *u, const char *filename)`
  - `setup_uploader` (function, line 449) `static int setup_uploader(Uploader *u, const char *url, const char *state_file)`
  - `destroy_uploader` (function, line 500) `static void destroy_uploader(Uploader *u)`
  - `update_content_encoding_header` (function, line 522) `static int update_content_encoding_header(Uploader *u, const CompressionConfig *cc)`
  - `parse_accept_encoding_header` (function, line 581) `static int parse_accept_encoding_header(Uploader *u)`
  - `perform_upload` (function, line 633) `static int perform_upload(Uploader *u)`
  - `parse_config` (function, line 676) `static int parse_config(void)`
  - `help` (function, line 697) `static int help(void)`
  - `parse_argv` (function, line 736) `static int parse_argv(int argc, char *argv[])`
  - `open_journal` (function, line 903) `static int open_journal(sd_journal **j)`
  - `run` (function, line 923) `static int run(int argc, char **argv)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 64) `STATIC_DESTRUCTOR_REGISTER(arg_url, freep);`
  - `log_full` (function, line 88) `log_full(level, \ "curl_easy_setopt " #opt " failed: %s", \ curl_easy_strerror(code));`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 94) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(CURL*, curl_easy_cleanup, NULL);`
  - `log_debug` (function, line 103) `log_debug("The server answers (%zu bytes): %.*s", size*nmemb, (int)(size*nmemb), buf);`
  - `fprintf` (function, line 149) `fprintf(f, "# This is private data. Do not parse.\n" "LAST_CURSOR=%s\n", u->last_cursor);`
  - `log_error_errno` (function, line 169) `return log_error_errno(r, "Failed to save state %s: %m", u->state_file);`
  - `assert` (function, line 198) `assert(u);`
  - `log_warning` (function, line 239) `log_warning("Concatenated header value for %s is invalid, ignoring", name);`
  - `easy_setopt` (function, line 271) `easy_setopt(curl, CURLOPT_POST, 1L, LOG_ERR, return -EXFULL);`
  - `log_oom` (function, line 357) `log_oom();`
  - `curl_easy_cleanup` (function, line 503) `curl_easy_cleanup(u->easy);`
  - `curl_slist_free_all` (function, line 505) `curl_slist_free_all(u->header);`
  - `free` (function, line 506) `free(u->answer);`
  - `close_journal_input` (function, line 516) `close_journal_input(u);`
  - `sd_event_unref` (function, line 517) `sd_event_unref(u->event);`
  - `free_and_replace` (function, line 539) `free_and_replace(l->data, header);`
  - `log_error` (function, line 646) `else log_error("Upload to %s failed: %s", u->url, curl_easy_strerror(code));`
  - `config_parse_standard_file_with_dropins` (function, line 689) `return config_parse_standard_file_with_dropins( "systemd/journal-upload.conf", "Upload\0", config_item_table_lookup, items, CONFIG_PARSE_WARN, /* userdata= */ NULL);`
  - `STRINGIFY` (function, line 711) `STRINGIFY(DEFAULT_PORT) ")\n" " --key=FILENAME Specify key in PEM format (default:\n" " \"" PRIV_KEY_FILE "\")\n" " --cert=FILENAME Specify certificate in PEM format (default:\n" " \"" CERT_FILE "\")\`
  - `version` (function, line 783) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 884) `default: assert_not_reached();`
  - `log_setup` (function, line 929) `log_setup();`
  - `journal_browse_prepare` (function, line 943) `journal_browse_prepare();`
  - `sd_event_set_watchdog` (function, line 949) `sd_event_set_watchdog(u.event, true);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1010) `DEFINE_MAIN_FUNCTION(run);`
  - `PRIV_KEY_FILE` (macro, line 39) `#define PRIV_KEY_FILE`
  - `CERT_FILE` (macro, line 41) `#define CERT_FILE`
  - `TRUST_FILE` (macro, line 42) `#define TRUST_FILE`
  - `DEFAULT_PORT` (macro, line 43) `#define DEFAULT_PORT`
  - `SERVER_ANSWER_KEEP` (macro, line 79) `#define SERVER_ANSWER_KEEP`
  - `STATE_FILE` (macro, line 81) `#define STATE_FILE`
  - `easy_setopt` (macro, line 83) `#define easy_setopt(curl, opt, value, level, cmd)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-header-util.h`, `src/journal-remote/journal-upload.h`, `src/shared/conf-parser.h`, `src/shared/daemon-util.h`, `src/shared/journal-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/parse-helpers.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-upload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Uploader` (struct, line 24)
  - `start_upload` (function, line 58) `int start_upload(Uploader *u, size_t (*input_callback)(void *ptr, size_t size, size_t nmemb, void *userdata), void *data);`
  - `open_journal_for_upload` (function, line 65) `int open_journal_for_upload(Uploader *u, sd_journal *j, const char *cursor, bool after_cursor, bool follow);`
  - `close_journal_input` (function, line 71) `void close_journal_input(Uploader *u);`
  - `check_journal_input` (function, line 72) `int check_journal_input(Uploader *u);`
  - `JOURNAL_UPLOAD_POLL_TIMEOUT` (macro, line 56) `#define JOURNAL_UPLOAD_POLL_TIMEOUT`
- Depends on: `src/journal-remote/journal-compression-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-upload-journal.c`, `src/journal-remote/journal-upload.c`

## src/journal-remote/log-generator.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## src/journal-remote/microhttpd-util.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `microhttpd_logger` (function, line 17) `void microhttpd_logger(void *arg, const char *fmt, va_list ap)`
  - `mhd_respond_internal` (function, line 27) `int mhd_respond_internal(
                struct MHD_Connection *connection,
                enum...`
  - `mhd_respond_oom` (function, line 52) `int mhd_respond_oom(struct MHD_Connection *connection)`
  - `mhd_respondf_internal` (function, line 56) `int mhd_respondf_internal(
                struct MHD_Connection *connection,
                int...`
  - `log_func_gnutls` (function, line 100) `static void log_func_gnutls(int level, const char *message)`
  - `log_reset_gnutls_level` (function, line 112) `static void log_reset_gnutls_level(void)`
  - `log_enable_gnutls_category` (function, line 123) `static int log_enable_gnutls_category(const char *cat)`
  - `FOREACH_ELEMENT` (function, line 131) `FOREACH_ELEMENT(entry, gnutls_log_map)
                        if (strv_contains((char**)entry->n...`
  - `setup_gnutls_logger` (function, line 139) `int setup_gnutls_logger(char **categories)`
  - `verify_cert_authorized` (function, line 156) `static int verify_cert_authorized(gnutls_session_t session)`
  - `get_client_cert` (function, line 177) `static int get_client_cert(gnutls_session_t session, gnutls_x509_crt_t *client_cert)`
  - `get_auth_dn` (function, line 210) `static int get_auth_dn(gnutls_x509_crt_t client_cert, char **buf)`
  - `gnutls_x509_crt_deinitp` (function, line 231) `static void gnutls_x509_crt_deinitp(gnutls_x509_crt_t *p)`
  - `check_permissions` (function, line 235) `int check_permissions(struct MHD_Connection *connection, int *code, char **hostname)`
  - `check_permissions` (function, line 288) `_noreturn_ int check_permissions(struct MHD_Connection *connection, int *code, char **hostname)`
  - `setup_gnutls_logger` (function, line 291) `int setup_gnutls_logger(char **categories)`
  - `log_internalv` (function, line 24) `log_internalv(LOG_INFO, 0, NULL, 0, NULL, f, ap);`
  - `assert` (function, line 35) `assert(connection);`
  - `_cleanup_` (function, line 37) `_cleanup_(MHD_destroy_responsep) struct MHD_Response *response = MHD_create_response_from_buffer(size, (char*) buffer, mode);`
  - `log_debug` (function, line 42) `log_debug("Queueing response %u: %s", code, buffer);`
  - `MHD_queue_response` (function, line 50) `return MHD_queue_response(connection, code, response);`
  - `mhd_respond` (function, line 54) `return mhd_respond(connection, MHD_HTTP_SERVICE_UNAVAILABLE, "Out of memory.");`
  - `va_start` (function, line 72) `va_start(ap, format);`
  - `va_end` (function, line 74) `va_end(ap);`
  - `assert_se` (function, line 102) `assert_se(message);`
  - `log_internal` (function, line 109) `log_internal(LOG_DEBUG, 0, NULL, 0, NULL, "gnutls: %s", message);`
  - `gnutls_global_set_log_level` (function, line 119) `gnutls_global_set_log_level(i);`
  - `log_error_errno` (function, line 137) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "No such log category: %s", cat);`
  - `gnutls_global_set_log_function` (function, line 142) `gnutls_global_set_log_function(log_func_gnutls);`
  - `gnutls_free` (function, line 173) `gnutls_free(out.data);`
  - `log_error` (function, line 194) `log_error("Failed to initialize client certificate");`
  - `gnutls_x509_crt_deinit` (function, line 203) `gnutls_x509_crt_deinit(cert);`
  - `gnutls_x509_crt_get_dn` (function, line 227) `gnutls_x509_crt_get_dn(client_cert, *buf, &len);`
  - `log_warning` (function, line 280) `log_warning("Client is not authorized");`
  - `assert_not_reached` (function, line 289) `assert_not_reached();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/journal-remote/microhttpd-util.h`

## src/journal-remote/microhttpd-util.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `microhttpd_logger` (function, line 60) `void microhttpd_logger(void *arg, const char *fmt, va_list ap) _printf_(2, 0);`
  - `mhd_respond_internal` (function, line 65) `int mhd_respond_internal( struct MHD_Connection *connection, enum MHD_RequestTerminationCode code, const char *encoding, const char *buffer, size_t size, enum MHD_ResponseMemoryMode mode);`
  - `mhd_respondf_internal` (function, line 85) `int mhd_respondf_internal( struct MHD_Connection *connection, int error, enum MHD_RequestTerminationCode code, const char *encoding, const char *format, ...) _printf_(5,6);`
  - `setup_gnutls_logger` (function, line 108) `int setup_gnutls_logger(char **categories);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 109) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(struct MHD_Daemon*, MHD_stop_daemon, NULL);`
  - `MHD_USE_ITC` (macro, line 17) `#  define MHD_USE_ITC`
  - `MHD_USE_EPOLL` (macro, line 22) `#  define MHD_USE_EPOLL`
  - `MHD_USE_TLS` (macro, line 27) `#  define MHD_USE_TLS`
  - `MHD_USE_POLL_INTERNAL_THREAD` (macro, line 32) `#  define MHD_USE_POLL_INTERNAL_THREAD`
  - `MHD_HTTP_NOT_ACCEPTABLE` (macro, line 39) `#  define MHD_HTTP_NOT_ACCEPTABLE`
  - `MHD_HTTP_CONTENT_TOO_LARGE` (macro, line 45) `#    define MHD_HTTP_CONTENT_TOO_LARGE`
  - `MHD_HTTP_CONTENT_TOO_LARGE` (macro, line 47) `#    define MHD_HTTP_CONTENT_TOO_LARGE`
  - `MHD_create_response_from_fd_at_offset64` (macro, line 52) `#  define MHD_create_response_from_fd_at_offset64`
  - `mhd_result` (macro, line 56) `#  define mhd_result`
  - `mhd_result` (macro, line 58) `#  define mhd_result`
  - `respond_oom` (macro, line 64) `#define respond_oom(connection)`
  - `mhd_respond_with_encoding` (macro, line 73) `#define mhd_respond_with_encoding(connection, code, encoding, message)`
  - `mhd_respond` (macro, line 80) `#define mhd_respond(connection, code, message)`
  - `mhd_respondf` (macro, line 92) `#define mhd_respondf(connection, error, code, format, ...)`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/microhttpd-util.c`

## src/journal-remote/test-journal-header-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(header_put)`
  - `ASSERT_OK_POSITIVE` (function, line 9) `ASSERT_OK_POSITIVE(header_put(&headers, "NewName", "Val"));`
  - `ASSERT_OK_ZERO` (function, line 13) `ASSERT_OK_ZERO(header_put(&headers, "Name", "FirstName"));`
  - `ASSERT_ERROR` (function, line 14) `ASSERT_ERROR(header_put(&headers, "InvalidN@me", "test"), EINVAL);`
  - `DEFINE_TEST_MAIN` (function, line 20) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/hashmap.h`, `src/journal-remote/journal-header-util.h`, `src/shared/tests.h`
