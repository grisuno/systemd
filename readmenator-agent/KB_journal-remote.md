# Subsystem: journal-remote

## src/journal-remote/fuzz-journal-remote.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 21) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/memfd-util.h`, `src/basic/path-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdlib.h`, `src/journal-remote/journal-remote.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-compression-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `compression_config_put` (function, line 11) `static int compression_config_put(OrderedHashmap **configs, Compression c, int level)`
  - `compression_configs_mangle` (function, line 49) `int compression_configs_mangle(OrderedHashmap **configs)`
  - `config_parse_compression` (function, line 83) `int config_parse_compression(
                const char *unit,
                const char *filen...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/journal-remote/journal-compression-util.h`

## src/journal-remote/journal-compression-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CompressionConfig` (struct, line 8)
  - `algorithm` (type_alias, line 7) `typedef struct CompressionConfig { Compression algorithm;`
  - `compression_configs_mangle` (function, line 13) `int compression_configs_mangle(OrderedHashmap **configs);`
- Depends on: `src/basic/compress.h`, `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.h`

## src/journal-remote/journal-gatewayd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RequestMeta` (struct, line 56)
  - `request_meta` (function, line 87) `static RequestMeta *request_meta(void **connection_cls)`
  - `request_meta_free` (function, line 102) `static void request_meta_free(
                void *cls,
                struct MHD_Connection *...`
  - `open_journal` (function, line 121) `static int open_journal(RequestMeta *m)`
  - `request_meta_ensure_tmp` (function, line 135) `static int request_meta_ensure_tmp(RequestMeta *m)`
  - `request_reader_entries` (function, line 155) `static ssize_t request_reader_entries(
                void *cls,
                uint64_t pos,
 ...`
  - `request_parse_accept` (function, line 303) `static int request_parse_accept(
                RequestMeta *m,
                struct MHD_Conne...`
  - `request_parse_range_skip_and_n_entries` (function, line 330) `static int request_parse_range_skip_and_n_entries(
                RequestMeta *m,
              ...`
  - `request_parse_range_entries` (function, line 365) `static int request_parse_range_entries(
                RequestMeta *m,
                const cha...`
  - `request_parse_range_time` (function, line 395) `static int request_parse_range_time(
                RequestMeta *m,
                const char *...`
  - `request_parse_range` (function, line 451) `static int request_parse_range(
                RequestMeta *m,
                struct MHD_Connec...`
  - `request_parse_arguments_iterator` (function, line 482) `static mhd_result request_parse_arguments_iterator(
                void *cls,
                en...`
  - `request_parse_arguments` (function, line 559) `static int request_parse_arguments(
                RequestMeta *m,
                struct MHD_Co...`
  - `request_handler_entries` (function, line 572) `static int request_handler_entries(
                struct MHD_Connection *connection,
          ...`
  - `output_field` (function, line 627) `static int output_field(FILE *f, OutputMode m, const char *d, size_t l)`
  - `request_reader_fields` (function, line 649) `static ssize_t request_reader_fields(
                void *cls,
                uint64_t pos,
  ...`
  - `request_handler_fields` (function, line 723) `static int request_handler_fields(
                struct MHD_Connection *connection,
           ...`
  - `request_handler_redirect` (function, line 755) `static int request_handler_redirect(
                struct MHD_Connection *connection,
         ...`
  - `request_handler_file` (function, line 780) `static int request_handler_file(
                struct MHD_Connection *connection,
             ...`
  - `get_virtualization` (function, line 811) `static int get_virtualization(char **v)`
  - `request_handler_machine` (function, line 834) `static int request_handler_machine(
                struct MHD_Connection *connection,
          ...`
  - `output_boot` (function, line 909) `static int output_boot(FILE *f, LogId boot, int boot_display_index)`
  - `request_reader_boots` (function, line 926) `static ssize_t request_reader_boots(
                void *cls,
                uint64_t pos,
   ...`
  - `request_handler_boots` (function, line 1005) `static int request_handler_boots(
                struct MHD_Connection *connection,
            ...`
  - `request_handler` (function, line 1035) `static mhd_result request_handler(
                void *cls,
                struct MHD_Connecti...`
  - `help` (function, line 1087) `static int help(void)`
  - `parse_argv` (function, line 1114) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1248) `static int run(int argc, char *argv[])`
  - `JOURNAL_WAIT_TIMEOUT` (macro, line 40) `#define JOURNAL_WAIT_TIMEOUT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glob-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-remote.h`, `src/journal-remote/microhttpd-util.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/bus-locator.h`, `src/shared/hostname-setup.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/output-mode.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-header-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `header_name_is_valid` (function, line 32) `bool header_name_is_valid(const char *e)`
  - `header_value_is_valid` (function, line 42) `bool header_value_is_valid(const char *e)`
  - `header_put` (function, line 52) `int header_put(OrderedHashmap **headers, const char *name, const char *value)`
  - `config_parse_header` (function, line 64) `int config_parse_header(
                const char *unit,
                const char *filename,
...`
  - `VALID_HEADER_NAME_CHARS` (macro, line 16) `#define VALID_HEADER_NAME_CHARS`
  - `HEADER_NAME_LENGTH_MAX` (macro, line 19) `#define HEADER_NAME_LENGTH_MAX`
  - `HEADER_VALUE_LENGTH_MAX` (macro, line 22) `#define HEADER_VALUE_LENGTH_MAX`
  - `VALID_HEADER_VALUE_CHARS` (macro, line 29) `#define VALID_HEADER_VALUE_CHARS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/journal-remote/journal-header-util.h`

## src/journal-remote/journal-header-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `header_value_is_valid` (function, line 7) `bool header_value_is_valid(const char *value);`
  - `header_name_is_valid` (function, line 9) `bool header_name_is_valid(const char *value);`
  - `header_put` (function, line 11) `int header_put(OrderedHashmap **headers, const char *name, const char *value);`
- Depends on: `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/test-journal-header-util.c`

## src/journal-remote/journal-remote-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MHDDaemonWrapper` (struct, line 93)
  - `fd` (type_alias, line 92) `typedef struct MHDDaemonWrapper { uint64_t fd;`
  - `MHDDaemonWrapper_free` (function, line 101) `static MHDDaemonWrapper* MHDDaemonWrapper_free(MHDDaemonWrapper *d)`
  - `spawn_child` (function, line 127) `static int spawn_child(const char *child, char **argv)`
  - `spawn_curl` (function, line 160) `static int spawn_curl(const char *url)`
  - `spawn_getter` (function, line 174) `static int spawn_getter(const char *getter)`
  - `build_accept_encoding` (function, line 199) `static int build_accept_encoding(char **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 211) `ORDERED_HASHMAP_FOREACH(cc, arg_compression)`
  - `request_meta` (function, line 222) `static int request_meta(void **connection_cls, int fd, char *hostname)`
  - `request_meta_free` (function, line 251) `static void request_meta_free(void *cls,
                              struct MHD_Connection *con...`
  - `process_http_upload` (function, line 267) `static int process_http_upload(
                struct MHD_Connection *connection,
              ...`
  - `request_handler` (function, line 338) `static mhd_result request_handler(
                void *cls,
                struct MHD_Connecti...`
  - `setup_microhttpd_server` (function, line 458) `static int setup_microhttpd_server(RemoteServer *s,
                                   int fd,
  ...`
  - `setup_microhttpd_socket` (function, line 580) `static int setup_microhttpd_socket(RemoteServer *s,
                                   const char...`
  - `null_timer_event_handler` (function, line 596) `static int null_timer_event_handler(sd_event_source *timer_event,
                               ...`
  - `dispatch_http_event` (function, line 602) `static int dispatch_http_event(sd_event_source *event,
                               int fd,
   ...`
  - `setup_raw_socket` (function, line 637) `static int setup_raw_socket(RemoteServer *s, const char *address)`
  - `create_remoteserver` (function, line 647) `static int create_remoteserver(
                RemoteServer *s,
                const char *key,...`
  - `STRV_FOREACH` (function, line 763) `STRV_FOREACH(file, arg_files)`
  - `negative_fd` (function, line 801) `static int negative_fd(const char *spec)`
  - `parse_config` (function, line 816) `static int parse_config(void)`
  - `help` (function, line 839) `static int help(void)`
  - `parse_argv` (function, line 876) `static int parse_argv(int argc, char *argv[])`
  - `load_certificates` (function, line 1103) `static int load_certificates(char **key, char **cert, char **trust)`
  - `run` (function, line 1144) `static int run(int argc, char **argv)`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 89) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_write_split_mode, journal_write_split_mode, JournalWriteSplitMode);`
  - `PRIV_KEY_FILE` (macro, line 36) `#define PRIV_KEY_FILE`
  - `CERT_FILE` (macro, line 37) `#define CERT_FILE`
  - `TRUST_FILE` (macro, line 38) `#define TRUST_FILE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/journal-remote/journal-compression-util.h`, `src/journal-remote/journal-remote-write.h`, `src/journal-remote/journal-remote.h`, `src/journal-remote/microhttpd-util.h`, `src/shared/conf-parser.h`, `src/shared/daemon-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/parse-helpers.h`, `src/shared/pretty-print.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote-parse.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `source_free` (function, line 9) `RemoteSource* source_free(RemoteSource *source)`
  - `source_new` (function, line 29) `RemoteSource* source_new(int fd, bool passive_fd, char *name, Writer *writer)`
  - `process_source` (function, line 50) `int process_source(RemoteSource *source, JournalFileFlags file_flags)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/journal-remote/journal-remote-parse.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote-parse.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteSource` (struct, line 9)
  - `importer` (type_alias, line 8) `typedef struct RemoteSource { JournalImporter importer;`
  - `source_new` (function, line 20) `RemoteSource* source_new(int fd, bool passive_fd, char *name, Writer *writer);`
  - `source_free` (function, line 21) `RemoteSource* source_free(RemoteSource *source);`
  - `process_source` (function, line 23) `int process_source(RemoteSource *source, JournalFileFlags file_flags);`
- Depends on: `src/basic/compress.h`, `src/journal-remote/journal-remote-write.h`, `src/shared/journal-importer.h`, `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-remote-parse.c`, `src/journal-remote/journal-remote.h`

## src/journal-remote/journal-remote-write.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `do_rotate` (function, line 12) `static int do_rotate(JournalFile **f, MMapCache *m, JournalFileFlags file_flags)`
  - `writer_new` (function, line 28) `int writer_new(RemoteServer *server, Writer **ret)`
  - `writer_free` (function, line 63) `static Writer* writer_free(Writer *w)`
  - `writer_write` (function, line 87) `int writer_write(Writer *w,
                 const struct iovec_wrapper *iovw,
                 c...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/journal-remote/journal-remote.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`

## src/journal-remote/journal-remote-write.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Writer` (struct, line 8)
  - `JournalWriteSplitMode` (enum, line 33)
  - `RemoteServer` (type_alias, line 5) `typedef struct RemoteServer RemoteServer;`
  - `writer_new` (function, line 22) `int writer_new(RemoteServer *server, Writer **ret);`
  - `writer_write` (function, line 27) `int writer_write(Writer *w, const struct iovec_wrapper *iovw, const dual_timestamp *ts, const sd_id128_t *boot_id, JournalFileFlags file_flags);`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-parse.h`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-remote.h`

## src/journal-remote/journal-remote.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_output` (function, line 25) `static int open_output(RemoteServer *s, Writer *w, const char *host)`
  - `init_writer_hashmap` (function, line 79) `static int init_writer_hashmap(RemoteServer *s)`
  - `journal_remote_get_writer` (function, line 95) `int journal_remote_get_writer(RemoteServer *s, const char *host, Writer **writer)`
  - `get_source_for_fd` (function, line 164) `static int get_source_for_fd(RemoteServer *s,
                             int fd, char *name, Re...`
  - `remove_source` (function, line 197) `static int remove_source(RemoteServer *s, int fd)`
  - `journal_remote_add_source` (function, line 214) `int journal_remote_add_source(RemoteServer *s, int fd, char *name, bool own_name)`
  - `journal_remote_add_raw_socket` (function, line 274) `int journal_remote_add_raw_socket(RemoteServer *s, int fd)`
  - `journal_remote_server_init` (function, line 303) `int journal_remote_server_init(
                RemoteServer *s,
                const char *outp...`
  - `journal_remote_server_destroy` (function, line 339) `void journal_remote_server_destroy(RemoteServer *s)`
  - `journal_remote_handle_raw_source` (function, line 367) `int journal_remote_handle_raw_source(
                sd_event_source *event,
                int...`
  - `dispatch_raw_source_until_block` (function, line 414) `static int dispatch_raw_source_until_block(sd_event_source *event,
                              ...`
  - `dispatch_raw_source_event` (function, line 439) `static int dispatch_raw_source_event(sd_event_source *event,
                                    ...`
  - `dispatch_blocking_source_event` (function, line 463) `static int dispatch_blocking_source_event(sd_event_source *event,
                               ...`
  - `accept_connection` (function, line 470) `static int accept_connection(
                const char *type,
                int fd,
         ...`
  - `dispatch_raw_connection_event` (function, line 523) `static int dispatch_raw_connection_event(
                sd_event_source *event,
               ...`
  - `REMOTE_JOURNAL_PATH` (macro, line 21) `#define REMOTE_JOURNAL_PATH`
  - `filename_escape` (macro, line 23) `#define filename_escape(s)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-remote-write.h`, `src/journal-remote/journal-remote.h`, `src/shared/journal-file-util.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-remote.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RemoteServer` (struct, line 8)
  - `journal_remote_server_init` (function, line 32) `int journal_remote_server_init( RemoteServer *s, const char *output, JournalWriteSplitMode split_mode, JournalFileFlags file_flags);`
  - `journal_remote_get_writer` (function, line 38) `int journal_remote_get_writer(RemoteServer *s, const char *host, Writer **writer);`
  - `journal_remote_add_source` (function, line 40) `int journal_remote_add_source(RemoteServer *s, int fd, char *name, bool own_name);`
  - `journal_remote_add_raw_socket` (function, line 41) `int journal_remote_add_raw_socket(RemoteServer *s, int fd);`
  - `journal_remote_handle_raw_source` (function, line 42) `int journal_remote_handle_raw_source( sd_event_source *event, int fd, uint32_t revents, RemoteServer *s);`
  - `journal_remote_server_destroy` (function, line 48) `void journal_remote_server_destroy(RemoteServer *s);`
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
  - `check_update_watchdog` (function, line 266) `static void check_update_watchdog(Uploader *u)`
  - `journal_input_callback` (function, line 282) `static size_t journal_input_callback(void *buf, size_t size, size_t nmemb, void *userp)`
  - `close_journal_input` (function, line 368) `void close_journal_input(Uploader *u)`
  - `process_journal_input` (function, line 380) `static int process_journal_input(Uploader *u, int skip)`
  - `check_journal_input` (function, line 397) `int check_journal_input(Uploader *u)`
  - `dispatch_journal_input` (function, line 415) `static int dispatch_journal_input(sd_event_source *event,
                                  int f...`
  - `open_journal_for_upload` (function, line 428) `int open_journal_for_upload(Uploader *u,
                            sd_journal *j,
             ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/journal-remote/journal-upload.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-journal.h`

## src/journal-remote/journal-upload.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `output_callback` (function, line 98) `static size_t output_callback(char *buf,
                              size_t size,
             ...`
  - `check_cursor_updating` (function, line 116) `static int check_cursor_updating(Uploader *u)`
  - `update_cursor_state` (function, line 138) `static int update_cursor_state(Uploader *u)`
  - `load_cursor_state` (function, line 173) `static int load_cursor_state(Uploader *u)`
  - `start_upload` (function, line 191) `int start_upload(Uploader *u,
                 size_t (*input_callback)(void *ptr,
              ...`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 233) `ORDERED_HASHMAP_FOREACH_KEY(values, name, arg_headers)`
  - `fd_input_callback` (function, line 341) `static size_t fd_input_callback(void *buf, size_t size, size_t nmemb, void *userp)`
  - `close_fd_input` (function, line 388) `static void close_fd_input(Uploader *u)`
  - `dispatch_fd_input` (function, line 395) `static int dispatch_fd_input(sd_event_source *event,
                             int fd,
       ...`
  - `open_file_for_upload` (function, line 422) `static int open_file_for_upload(Uploader *u, const char *filename)`
  - `setup_uploader` (function, line 450) `static int setup_uploader(Uploader *u, const char *url, const char *state_file)`
  - `destroy_uploader` (function, line 501) `static void destroy_uploader(Uploader *u)`
  - `update_content_encoding_header` (function, line 522) `static int update_content_encoding_header(Uploader *u, const CompressionConfig *cc)`
  - `parse_accept_encoding_header` (function, line 582) `static int parse_accept_encoding_header(Uploader *u)`
  - `perform_upload` (function, line 634) `static int perform_upload(Uploader *u)`
  - `parse_config` (function, line 677) `static int parse_config(void)`
  - `help` (function, line 698) `static int help(void)`
  - `parse_argv` (function, line 737) `static int parse_argv(int argc, char *argv[])`
  - `open_journal` (function, line 904) `static int open_journal(sd_journal **j)`
  - `run` (function, line 924) `static int run(int argc, char **argv)`
  - `PRIV_KEY_FILE` (macro, line 40) `#define PRIV_KEY_FILE`
  - `CERT_FILE` (macro, line 41) `#define CERT_FILE`
  - `TRUST_FILE` (macro, line 42) `#define TRUST_FILE`
  - `DEFAULT_PORT` (macro, line 43) `#define DEFAULT_PORT`
  - `SERVER_ANSWER_KEEP` (macro, line 80) `#define SERVER_ANSWER_KEEP`
  - `STATE_FILE` (macro, line 82) `#define STATE_FILE`
  - `easy_setopt` (macro, line 84) `#define easy_setopt(curl, opt, value, level, cmd)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/journal-remote/journal-header-util.h`, `src/journal-remote/journal-upload.h`, `src/shared/conf-parser.h`, `src/shared/daemon-util.h`, `src/shared/journal-util.h`, `src/shared/logs-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/parse-helpers.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/journal-remote/journal-upload.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Uploader` (struct, line 24)
  - `start_upload` (function, line 59) `int start_upload(Uploader *u, size_t (*input_callback)(void *ptr, size_t size, size_t nmemb, void *userdata), void *data);`
  - `open_journal_for_upload` (function, line 66) `int open_journal_for_upload(Uploader *u, sd_journal *j, const char *cursor, bool after_cursor, bool follow);`
  - `close_journal_input` (function, line 71) `void close_journal_input(Uploader *u);`
  - `check_journal_input` (function, line 72) `int check_journal_input(Uploader *u);`
  - `JOURNAL_UPLOAD_POLL_TIMEOUT` (macro, line 57) `#define JOURNAL_UPLOAD_POLL_TIMEOUT`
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
  - `microhttpd_logger` (function, line 18) `void microhttpd_logger(void *arg, const char *fmt, va_list ap)`
  - `mhd_respond_internal` (function, line 28) `int mhd_respond_internal(
                struct MHD_Connection *connection,
                enum...`
  - `mhd_respond_oom` (function, line 53) `int mhd_respond_oom(struct MHD_Connection *connection)`
  - `mhd_respondf_internal` (function, line 57) `int mhd_respondf_internal(
                struct MHD_Connection *connection,
                int...`
  - `log_func_gnutls` (function, line 101) `static void log_func_gnutls(int level, const char *message)`
  - `log_reset_gnutls_level` (function, line 113) `static void log_reset_gnutls_level(void)`
  - `log_enable_gnutls_category` (function, line 124) `static int log_enable_gnutls_category(const char *cat)`
  - `FOREACH_ELEMENT` (function, line 131) `FOREACH_ELEMENT(entry, gnutls_log_map)
                        if (strv_contains((char**)entry->n...`
  - `setup_gnutls_logger` (function, line 140) `int setup_gnutls_logger(char **categories)`
  - `verify_cert_authorized` (function, line 157) `static int verify_cert_authorized(gnutls_session_t session)`
  - `get_client_cert` (function, line 178) `static int get_client_cert(gnutls_session_t session, gnutls_x509_crt_t *client_cert)`
  - `get_auth_dn` (function, line 211) `static int get_auth_dn(gnutls_x509_crt_t client_cert, char **buf)`
  - `gnutls_x509_crt_deinitp` (function, line 232) `static void gnutls_x509_crt_deinitp(gnutls_x509_crt_t *p)`
  - `check_permissions` (function, line 236) `int check_permissions(struct MHD_Connection *connection, int *code, char **hostname)`
  - `check_permissions` (function, line 288) `_noreturn_ int check_permissions(struct MHD_Connection *connection, int *code, char **hostname)`
  - `setup_gnutls_logger` (function, line 292) `int setup_gnutls_logger(char **categories)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/journal-remote/microhttpd-util.h`

## src/journal-remote/microhttpd-util.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `microhttpd_logger` (function, line 61) `void microhttpd_logger(void *arg, const char *fmt, va_list ap) _printf_(2, 0);`
  - `mhd_respond_internal` (function, line 66) `int mhd_respond_internal( struct MHD_Connection *connection, enum MHD_RequestTerminationCode code, const char *encoding, const char *buffer, size_t size, enum MHD_ResponseMemoryMode mode);`
  - `mhd_respondf_internal` (function, line 86) `int mhd_respondf_internal( struct MHD_Connection *connection, int error, enum MHD_RequestTerminationCode code, const char *encoding, const char *format, ...) _printf_(5,6);`
  - `setup_gnutls_logger` (function, line 108) `int setup_gnutls_logger(char **categories);`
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
  - `mhd_respond_with_encoding` (macro, line 74) `#define mhd_respond_with_encoding(connection, code, encoding, message)`
  - `mhd_respond` (macro, line 81) `#define mhd_respond(connection, code, message)`
  - `mhd_respondf` (macro, line 93) `#define mhd_respondf(connection, error, code, format, ...)`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/microhttpd-util.c`

## src/journal-remote/test-journal-header-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 7) `TEST(header_put)`
- Depends on: `src/basic/hashmap.h`, `src/journal-remote/journal-header-util.h`, `src/shared/tests.h`
