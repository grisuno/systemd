# Subsystem: journal-remote

## src/journal-remote/fuzz-journal-remote.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 20) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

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

## src/journal-remote/journal-compression-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CompressionConfig` (struct, line 8)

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
  - `JOURNAL_WAIT_TIMEOUT` (macro, line 39)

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
  - `VALID_HEADER_NAME_CHARS` (macro, line 16)
  - `HEADER_NAME_LENGTH_MAX` (macro, line 18)
  - `HEADER_VALUE_LENGTH_MAX` (macro, line 22)
  - `VALID_HEADER_VALUE_CHARS` (macro, line 29)

## src/journal-remote/journal-header-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/journal-remote/journal-remote-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MHDDaemonWrapper` (struct, line 93)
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
  - `PRIV_KEY_FILE` (macro, line 35)
  - `CERT_FILE` (macro, line 37)
  - `TRUST_FILE` (macro, line 38)

## src/journal-remote/journal-remote-parse.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `source_free` (function, line 8) `RemoteSource* source_free(RemoteSource *source)`
  - `source_new` (function, line 29) `RemoteSource* source_new(int fd, bool passive_fd, char *name, Writer *writer)`
  - `process_source` (function, line 49) `int process_source(RemoteSource *source, JournalFileFlags file_flags)`

## src/journal-remote/journal-remote-parse.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteSource` (struct, line 9)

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

## src/journal-remote/journal-remote-write.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Writer` (struct, line 8)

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
  - `REMOTE_JOURNAL_PATH` (macro, line 20)
  - `filename_escape` (macro, line 22)

## src/journal-remote/journal-remote.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteServer` (struct, line 8)
  - `JOURNAL_SERVER_MEMORY_MAX` (macro, line 30)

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
  - `PRIV_KEY_FILE` (macro, line 39)
  - `CERT_FILE` (macro, line 41)
  - `TRUST_FILE` (macro, line 42)
  - `DEFAULT_PORT` (macro, line 43)
  - `SERVER_ANSWER_KEEP` (macro, line 79)
  - `STATE_FILE` (macro, line 81)
  - `easy_setopt` (macro, line 83)

## src/journal-remote/journal-upload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Uploader` (struct, line 24)
  - `JOURNAL_UPLOAD_POLL_TIMEOUT` (macro, line 56)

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

## src/journal-remote/microhttpd-util.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MHD_USE_ITC` (macro, line 17)
  - `MHD_USE_EPOLL` (macro, line 22)
  - `MHD_USE_TLS` (macro, line 27)
  - `MHD_USE_POLL_INTERNAL_THREAD` (macro, line 32)
  - `MHD_HTTP_NOT_ACCEPTABLE` (macro, line 39)
  - `MHD_HTTP_CONTENT_TOO_LARGE` (macro, line 45)
  - `MHD_HTTP_CONTENT_TOO_LARGE` (macro, line 47)
  - `MHD_create_response_from_fd_at_offset64` (macro, line 52)
  - `mhd_result` (macro, line 56)
  - `mhd_result` (macro, line 58)
  - `respond_oom` (macro, line 64)
  - `mhd_respond_with_encoding` (macro, line 73)
  - `mhd_respond` (macro, line 80)
  - `mhd_respondf` (macro, line 92)

## src/journal-remote/test-journal-header-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(header_put)`
