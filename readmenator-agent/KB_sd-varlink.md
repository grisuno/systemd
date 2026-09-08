# Subsystem: sd-varlink

## src/libsystemd/sd-varlink/sd-varlink-idl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_idl_format_comment` (function, line 34) `static int varlink_idl_format_comment(
                FILE *f,
                const char *text,...`
  - `STRV_FOREACH` (function, line 71) `STRV_FOREACH(i, broken)`
  - `varlink_idl_format_comment_fields` (function, line 83) `static int varlink_idl_format_comment_fields(
                FILE *f,
                const sd_v...`
  - `varlink_idl_symbol_find_start_comment` (function, line 107) `static const sd_varlink_field* varlink_idl_symbol_find_start_comment(
                const sd_va...`
  - `varlink_idl_format_enum_values` (function, line 129) `static int varlink_idl_format_enum_values(
                FILE *f,
                const sd_varl...`
  - `varlink_idl_format_field` (function, line 187) `static int varlink_idl_format_field(
                FILE *f,
                const sd_varlink_fi...`
  - `varlink_idl_format_all_fields` (function, line 292) `static int varlink_idl_format_all_fields(
                FILE *f,
                const sd_varli...`
  - `varlink_idl_format_symbol` (function, line 353) `static int varlink_idl_format_symbol(
                FILE *f,
                const sd_varlink_s...`
  - `varlink_idl_format_all_symbols` (function, line 440) `static int varlink_idl_format_all_symbols(
                FILE *f,
                const sd_varl...`
  - `sd_varlink_idl_dump` (function, line 496) `_public_ int sd_varlink_idl_dump(FILE *f, const sd_varlink_interface *interface, sd_varlink_idl_f...`
  - `sd_varlink_idl_format_full` (function, line 559) `_public_ int sd_varlink_idl_format_full(const sd_varlink_interface *interface, sd_varlink_idl_for...`
  - `sd_varlink_idl_format` (function, line 573) `_public_ int sd_varlink_idl_format(const sd_varlink_interface *interface, char **ret)`
  - `varlink_symbol_free` (function, line 577) `static sd_varlink_symbol* varlink_symbol_free(sd_varlink_symbol *symbol)`
  - `sd_varlink_interface_free` (function, line 601) `_public_ sd_varlink_interface* sd_varlink_interface_free(sd_varlink_interface *interface)`
  - `varlink_interface_realloc` (function, line 623) `static int varlink_interface_realloc(sd_varlink_interface **interface, size_t n_symbols)`
  - `varlink_symbol_realloc` (function, line 642) `static int varlink_symbol_realloc(sd_varlink_symbol **symbol, size_t n_fields)`
  - `advance_line_column` (function, line 665) `static void advance_line_column(const char *p, size_t n, unsigned *line, unsigned *column)`
  - `token_match` (function, line 681) `static size_t token_match(
                const char *p,
                const char *allowed_del...`
  - `varlink_idl_subparse_token` (function, line 700) `static int varlink_idl_subparse_token(
                const char **p,
                unsigned *...`
  - `varlink_idl_subparse_comment` (function, line 756) `static int varlink_idl_subparse_comment(
                const char **p,
                unsigned...`
  - `varlink_idl_subparse_whitespace` (function, line 798) `static int varlink_idl_subparse_whitespace(
                const char **p,
                unsig...`
  - `varlink_idl_subparse_field_type` (function, line 819) `static int varlink_idl_subparse_field_type(
                const char **p,
                unsig...`
  - `varlink_idl_subparse_struct_or_enum` (function, line 931) `static int varlink_idl_subparse_struct_or_enum(
                const char **p,
                u...`
  - `varlink_idl_resolve_symbol_types` (function, line 1112) `static int varlink_idl_resolve_symbol_types(sd_varlink_interface *interface, sd_varlink_symbol *s...`
  - `varlink_idl_resolve_types` (function, line 1141) `static int varlink_idl_resolve_types(sd_varlink_interface *interface)`
  - `sd_varlink_idl_parse` (function, line 1155) `_public_ int sd_varlink_idl_parse(
                const char *text,
                unsigned *re...`
  - `varlink_idl_field_name_is_valid` (function, line 1402) `bool varlink_idl_field_name_is_valid(const char *name)`
  - `varlink_idl_symbol_name_is_valid` (function, line 1434) `bool varlink_idl_symbol_name_is_valid(const char *name)`
  - `varlink_idl_interface_name_is_valid` (function, line 1454) `bool varlink_idl_interface_name_is_valid(const char *name)`
  - `varlink_idl_comment_is_valid` (function, line 1496) `static bool varlink_idl_comment_is_valid(const char *comment)`
  - `varlink_idl_qualified_symbol_name_is_valid` (function, line 1500) `int varlink_idl_qualified_symbol_name_is_valid(const char *name)`
  - `varlink_idl_field_consistent` (function, line 1524) `static int varlink_idl_field_consistent(
                const sd_varlink_interface *interface,
 ...`
  - `varlink_symbol_is_empty` (function, line 1611) `static bool varlink_symbol_is_empty(const sd_varlink_symbol *symbol)`
  - `varlink_idl_symbol_consistent` (function, line 1620) `static int varlink_idl_symbol_consistent(
                const sd_varlink_interface *interface,
...`
  - `varlink_idl_consistent` (function, line 1671) `int varlink_idl_consistent(const sd_varlink_interface *interface, int level)`
  - `varlink_idl_validate_field_element_type` (function, line 1707) `static int varlink_idl_validate_field_element_type(const sd_varlink_field *field, sd_json_variant...`
  - `varlink_idl_validate_field` (function, line 1790) `static int varlink_idl_validate_field(const sd_varlink_field *field, sd_json_variant *v)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1810) `JSON_VARIANT_ARRAY_FOREACH(i, v)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1827) `JSON_VARIANT_OBJECT_FOREACH(k, e, v)`
  - `varlink_idl_validate_symbol` (function, line 1841) `static int varlink_idl_validate_symbol(const sd_varlink_symbol *symbol, sd_json_variant *v, sd_va...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1915) `JSON_VARIANT_OBJECT_FOREACH(name, e, v)`
  - `varlink_idl_validate_method_call` (function, line 1936) `int varlink_idl_validate_method_call(const sd_varlink_symbol *method, sd_json_variant *v, sd_varl...`
  - `varlink_idl_validate_method_reply` (function, line 1950) `int varlink_idl_validate_method_reply(const sd_varlink_symbol *method, sd_json_variant *v, sd_var...`
  - `varlink_idl_validate_error` (function, line 1963) `int varlink_idl_validate_error(const sd_varlink_symbol *error, sd_json_variant *v, const char **r...`
  - `varlink_idl_find_symbol` (function, line 1972) `const sd_varlink_symbol* varlink_idl_find_symbol(
                const sd_varlink_interface *int...`
  - `varlink_idl_find_field` (function, line 1995) `const sd_varlink_field* varlink_idl_find_field(
                const sd_varlink_symbol *symbol,
...`
  - `assert` (function, line 43) `assert(f);`
  - `fputs` (function, line 49) `fputs(strempty(indent), f);`
  - `assert_not_reached` (function, line 231) `default: assert_not_reached();`
  - `assert_return` (function, line 521) `assert_return(interface, -EINVAL);`
  - `memstream_finalize` (function, line 570) `return memstream_finalize(&memstream, ret, NULL);`
  - `free` (function, line 583) `free((char*) symbol->name);`
  - `mfree` (function, line 598) `return mfree(symbol);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 621) `DEFINE_TRIVIAL_CLEANUP_FUNC(sd_varlink_symbol*, varlink_symbol_free);`
  - `strspn` (function, line 697) `return strspn(p, allowed_chars);`
  - `varlink_idl_log` (function, line 1081) `return varlink_idl_log(SYNTHETIC_ERRNO(EBADMSG), "%u:%u: Unexpected token '%s'.", *line, *column, token);`
  - `utf8_is_valid` (function, line 1498) `return utf8_is_valid(comment);`
  - `assert_se` (function, line 1863) `assert_se(s = sd_json_variant_string(v));`
  - `DEPTH_MAX` (macro, line 17) `#define DEPTH_MAX`
  - `varlink_idl_log` (macro, line 29) `#define varlink_idl_log(error, format, ...)`
  - `varlink_idl_log_full` (macro, line 31) `#define varlink_idl_log_full(level, error, format, ...)`
  - `VALID_CHARS_IDENTIFIER` (macro, line 661) `#define VALID_CHARS_IDENTIFIER`
  - `VALID_CHARS_RESERVED` (macro, line 663) `#define VALID_CHARS_RESERVED`
  - `VALID_CHARS_INTERFACE_NAME` (macro, line 664) `#define VALID_CHARS_INTERFACE_NAME`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/libsystemd/sd-json/json-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/systemd/sd-varlink-idl.h`

## src/libsystemd/sd-varlink/sd-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_json_queue_item_free` (function, line 80) `static VarlinkJsonQueueItem* varlink_json_queue_item_free(VarlinkJsonQueueItem *q)`
  - `varlink_json_queue_item_new` (function, line 90) `static VarlinkJsonQueueItem* varlink_json_queue_item_new(sd_json_variant *m, const int fds[], siz...`
  - `varlink_set_state` (function, line 110) `static void varlink_set_state(sd_varlink *v, VarlinkState state)`
  - `varlink_new` (function, line 126) `static int varlink_new(sd_varlink **ret)`
  - `sd_varlink_connect_address` (function, line 160) `_public_ int sd_varlink_connect_address(sd_varlink **ret, const char *address)`
  - `sd_varlink_connect_exec` (function, line 212) `_public_ int sd_varlink_connect_exec(sd_varlink **ret, const char *_command, char **_argv)`
  - `STRV_FOREACH_PAIR` (function, line 274) `STRV_FOREACH_PAIR(a, b, setenv_list)`
  - `ssh_path` (function, line 302) `static int ssh_path(const char **ret)`
  - `varlink_connect_ssh_unix` (function, line 313) `static int varlink_connect_ssh_unix(sd_varlink **ret, const char *where)`
  - `varlink_connect_ssh_exec` (function, line 386) `static int varlink_connect_ssh_exec(sd_varlink **ret, const char *where)`
  - `is_valid_url_scheme` (function, line 481) `static bool is_valid_url_scheme(const char *s)`
  - `sd_varlink_connect_url` (function, line 487) `_public_ int sd_varlink_connect_url(sd_varlink **ret, const char *url)`
  - `sd_varlink_connect_fd_pair` (function, line 576) `_public_ int sd_varlink_connect_fd_pair(sd_varlink **ret, int input_fd, int output_fd, const stru...`
  - `sd_varlink_connect_fd` (function, line 620) `_public_ int sd_varlink_connect_fd(sd_varlink **ret, int fd)`
  - `varlink_detach_event_sources` (function, line 624) `static void varlink_detach_event_sources(sd_varlink *v)`
  - `varlink_clear_current` (function, line 634) `static void varlink_clear_current(sd_varlink *v)`
  - `varlink_clear` (function, line 654) `static void varlink_clear(sd_varlink *v)`
  - `varlink_destroy` (function, line 692) `static sd_varlink* varlink_destroy(sd_varlink *v)`
  - `varlink_test_disconnect` (function, line 708) `static int varlink_test_disconnect(sd_varlink *v)`
  - `varlink_write` (function, line 754) `static int varlink_write(sd_varlink *v)`
  - `varlink_read` (function, line 846) `static int varlink_read(sd_varlink *v)`
  - `varlink_parse_message` (function, line 985) `static int varlink_parse_message(sd_varlink *v)`
  - `varlink_test_timeout` (function, line 1050) `static int varlink_test_timeout(sd_varlink *v)`
  - `varlink_dispatch_local_error` (function, line 1066) `static int varlink_dispatch_local_error(sd_varlink *v, const char *error)`
  - `varlink_dispatch_timeout` (function, line 1087) `static int varlink_dispatch_timeout(sd_varlink *v)`
  - `varlink_dispatch_disconnect` (function, line 1100) `static int varlink_dispatch_disconnect(sd_varlink *v)`
  - `varlink_sanitize_incoming_parameters` (function, line 1113) `static int varlink_sanitize_incoming_parameters(sd_json_variant **v)`
  - `varlink_dispatch_reply` (function, line 1136) `static int varlink_dispatch_reply(sd_varlink *v)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1155) `JSON_VARIANT_OBJECT_FOREACH(k, e, v->current)`
  - `generic_method_get_info` (function, line 1239) `static int generic_method_get_info(
                sd_varlink *link,
                sd_json_var...`
  - `HASHMAP_FOREACH` (function, line 1257) `HASHMAP_FOREACH(interface, link->server->interfaces)`
  - `generic_method_get_interface_description` (function, line 1273) `static int generic_method_get_interface_description(
                sd_varlink *link,
          ...`
  - `varlink_format_json` (function, line 1310) `static int varlink_format_json(sd_varlink *v, sd_json_variant *m)`
  - `varlink_format_queue` (function, line 1373) `static int varlink_format_queue(sd_varlink *v)`
  - `varlink_enqueue_item` (function, line 1416) `static int varlink_enqueue_item(sd_varlink *v, VarlinkJsonQueueItem *q)`
  - `varlink_enqueue_json` (function, line 1429) `static int varlink_enqueue_json(sd_varlink *v, sd_json_variant *m)`
  - `varlink_dispatch_method` (function, line 1456) `static int varlink_dispatch_method(sd_varlink *v)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1475) `JSON_VARIANT_OBJECT_FOREACH(k, e, v->current)`
  - `sd_varlink_process` (function, line 1676) `_public_ int sd_varlink_process(sd_varlink *v)`
  - `sd_varlink_dispatch_again` (function, line 1759) `_public_ int sd_varlink_dispatch_again(sd_varlink *v)`
  - `sd_varlink_get_current_method` (function, line 1783) `_public_ int sd_varlink_get_current_method(sd_varlink *v, const char **ret)`
  - `sd_varlink_get_current_parameters` (function, line 1802) `_public_ int sd_varlink_get_current_parameters(sd_varlink *v, sd_json_variant **ret)`
  - `handle_revents` (function, line 1821) `static void handle_revents(sd_varlink *v, int revents)`
  - `sd_varlink_wait` (function, line 1846) `_public_ int sd_varlink_wait(sd_varlink *v, uint64_t timeout)`
  - `sd_varlink_is_idle` (function, line 1902) `_public_ int sd_varlink_is_idle(sd_varlink *v)`
  - `sd_varlink_is_connected` (function, line 1911) `_public_ int sd_varlink_is_connected(sd_varlink *v)`
  - `sd_varlink_get_fd` (function, line 1919) `_public_ int sd_varlink_get_fd(sd_varlink *v)`
  - `sd_varlink_get_input_fd` (function, line 1933) `_public_ int sd_varlink_get_input_fd(sd_varlink *v)`
  - `sd_varlink_get_output_fd` (function, line 1945) `_public_ int sd_varlink_get_output_fd(sd_varlink *v)`
  - `sd_varlink_get_events` (function, line 1957) `_public_ int sd_varlink_get_events(sd_varlink *v)`
  - `sd_varlink_get_timeout` (function, line 1984) `_public_ int sd_varlink_get_timeout(sd_varlink *v, uint64_t *ret)`
  - `sd_varlink_flush` (function, line 2002) `_public_ int sd_varlink_flush(sd_varlink *v)`
  - `varlink_detach_server` (function, line 2037) `static void varlink_detach_server(sd_varlink *v)`
  - `sd_varlink_close` (function, line 2076) `_public_ int sd_varlink_close(sd_varlink *v)`
  - `sd_varlink_close_unref` (function, line 2094) `_public_ sd_varlink* sd_varlink_close_unref(sd_varlink *v)`
  - `sd_varlink_flush_close_unref` (function, line 2102) `_public_ sd_varlink* sd_varlink_flush_close_unref(sd_varlink *v)`
  - `sd_varlink_send` (function, line 2110) `_public_ int sd_varlink_send(sd_varlink *v, const char *method, sd_json_variant *parameters)`
  - `sd_varlink_sendb` (function, line 2141) `_public_ int sd_varlink_sendb(sd_varlink *v, const char *method, ...)`
  - `sd_varlink_invoke` (function, line 2158) `_public_ int sd_varlink_invoke(sd_varlink *v, const char *method, sd_json_variant *parameters)`
  - `sd_varlink_invokeb` (function, line 2190) `_public_ int sd_varlink_invokeb(sd_varlink *v, const char *method, ...)`
  - `sd_varlink_observe` (function, line 2207) `_public_ int sd_varlink_observe(sd_varlink *v, const char *method, sd_json_variant *parameters)`
  - `sd_varlink_observeb` (function, line 2241) `_public_ int sd_varlink_observeb(sd_varlink *v, const char *method, ...)`
  - `sd_varlink_call_full` (function, line 2258) `_public_ int sd_varlink_call_full(
                sd_varlink *v,
                const char *met...`
  - `sd_varlink_call` (function, line 2348) `_public_ int sd_varlink_call(
                sd_varlink *v,
                const char *method,
...`
  - `sd_varlink_callb_ap` (function, line 2358) `_public_ int sd_varlink_callb_ap(
                sd_varlink *v,
                const char *meth...`
  - `sd_varlink_callb` (function, line 2379) `_public_ int sd_varlink_callb(
                sd_varlink *v,
                const char *method,...`
  - `sd_varlink_callb_full` (function, line 2395) `_public_ int sd_varlink_callb_full(
                sd_varlink *v,
                const char *me...`
  - `sd_varlink_collect_full` (function, line 2412) `_public_ int sd_varlink_collect_full(
                sd_varlink *v,
                const char *...`
  - `sd_varlink_collect` (function, line 2544) `_public_ int sd_varlink_collect(
                sd_varlink *v,
                const char *metho...`
  - `sd_varlink_collectb` (function, line 2554) `_public_ int sd_varlink_collectb(
                sd_varlink *v,
                const char *meth...`
  - `sd_varlink_reply` (function, line 2577) `_public_ int sd_varlink_reply(sd_varlink *v, sd_json_variant *parameters)`
  - `sd_varlink_replyb` (function, line 2648) `_public_ int sd_varlink_replyb(sd_varlink *v, ...)`
  - `sd_varlink_reset_fds` (function, line 2665) `_public_ int sd_varlink_reset_fds(sd_varlink *v)`
  - `sd_varlink_error` (function, line 2678) `_public_ int sd_varlink_error(sd_varlink *v, const char *error_id, sd_json_variant *parameters)`
  - `sd_varlink_errorb` (function, line 2751) `_public_ int sd_varlink_errorb(sd_varlink *v, const char *error_id, ...)`
  - `sd_varlink_error_invalid_parameter` (function, line 2769) `_public_ int sd_varlink_error_invalid_parameter(sd_varlink *v, sd_json_variant *parameters)`
  - `sd_varlink_error_invalid_parameter_name` (function, line 2807) `_public_ int sd_varlink_error_invalid_parameter_name(sd_varlink *v, const char *name)`
  - `sd_varlink_error_errno` (function, line 2814) `_public_ int sd_varlink_error_errno(sd_varlink *v, int error)`
  - `sd_varlink_notify` (function, line 2832) `_public_ int sd_varlink_notify(sd_varlink *v, sd_json_variant *parameters)`
  - `sd_varlink_notifyb` (function, line 2883) `_public_ int sd_varlink_notifyb(sd_varlink *v, ...)`
  - `sd_varlink_dispatch` (function, line 2900) `_public_ int sd_varlink_dispatch(sd_varlink *v, sd_json_variant *parameters, const sd_json_dispat...`
  - `sd_varlink_bind_reply` (function, line 2919) `_public_ int sd_varlink_bind_reply(sd_varlink *v, sd_varlink_reply_t reply)`
  - `sd_varlink_set_userdata` (function, line 2930) `_public_ void* sd_varlink_set_userdata(sd_varlink *v, void *userdata)`
  - `sd_varlink_get_userdata` (function, line 2941) `_public_ void* sd_varlink_get_userdata(sd_varlink *v)`
  - `varlink_acquire_ucred` (function, line 2947) `static int varlink_acquire_ucred(sd_varlink *v)`
  - `sd_varlink_get_peer_uid` (function, line 2968) `_public_ int sd_varlink_get_peer_uid(sd_varlink *v, uid_t *ret)`
  - `sd_varlink_get_peer_gid` (function, line 2985) `_public_ int sd_varlink_get_peer_gid(sd_varlink *v, gid_t *ret)`
  - `sd_varlink_get_peer_pid` (function, line 3002) `_public_ int sd_varlink_get_peer_pid(sd_varlink *v, pid_t *ret)`
  - `sd_varlink_get_peer_pidfd` (function, line 3019) `_public_ int sd_varlink_get_peer_pidfd(sd_varlink *v)`
  - `sd_varlink_set_relative_timeout` (function, line 3035) `_public_ int sd_varlink_set_relative_timeout(sd_varlink *v, uint64_t timeout)`
  - `sd_varlink_get_server` (function, line 3043) `_public_ sd_varlink_server *sd_varlink_get_server(sd_varlink *v)`
  - `sd_varlink_set_description` (function, line 3049) `_public_ int sd_varlink_set_description(sd_varlink *v, const char *description)`
  - `sd_varlink_get_description` (function, line 3055) `_public_ const char* sd_varlink_get_description(sd_varlink *v)`
  - `io_callback` (function, line 3061) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `time_callback` (function, line 3072) `static int time_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `defer_callback` (function, line 3081) `static int defer_callback(sd_event_source *s, void *userdata)`
  - `prepare_callback` (function, line 3090) `static int prepare_callback(sd_event_source *s, void *userdata)`
  - `quit_callback` (function, line 3131) `static int quit_callback(sd_event_source *event, void *userdata)`
  - `sd_varlink_attach_event` (function, line 3142) `_public_ int sd_varlink_attach_event(sd_varlink *v, sd_event *e, int64_t priority)`
  - `sd_varlink_detach_event` (function, line 3222) `_public_ void sd_varlink_detach_event(sd_varlink *v)`
  - `sd_varlink_get_event` (function, line 3231) `_public_ sd_event* sd_varlink_get_event(sd_varlink *v)`
  - `sd_varlink_push_fd` (function, line 3237) `_public_ int sd_varlink_push_fd(sd_varlink *v, int fd)`
  - `sd_varlink_push_dup_fd` (function, line 3260) `_public_ int sd_varlink_push_dup_fd(sd_varlink *v, int fd)`
  - `sd_varlink_peek_fd` (function, line 3281) `_public_ int sd_varlink_peek_fd(sd_varlink *v, size_t i)`
  - `sd_varlink_peek_dup_fd` (function, line 3296) `_public_ int sd_varlink_peek_dup_fd(sd_varlink *v, size_t i)`
  - `sd_varlink_take_fd` (function, line 3306) `_public_ int sd_varlink_take_fd(sd_varlink *v, size_t i)`
  - `sd_varlink_get_n_fds` (function, line 3322) `_public_ int sd_varlink_get_n_fds(sd_varlink *v)`
  - `verify_unix_socket` (function, line 3331) `static int verify_unix_socket(sd_varlink *v)`
  - `sd_varlink_set_allow_fd_passing_input` (function, line 3370) `_public_ int sd_varlink_set_allow_fd_passing_input(sd_varlink *v, int b)`
  - `sd_varlink_set_allow_fd_passing_output` (function, line 3400) `_public_ int sd_varlink_set_allow_fd_passing_output(sd_varlink *v, int b)`
  - `sd_varlink_set_input_sensitive` (function, line 3416) `_public_ int sd_varlink_set_input_sensitive(sd_varlink *v)`
  - `sd_varlink_server_new` (function, line 3423) `_public_ int sd_varlink_server_new(sd_varlink_server **ret, sd_varlink_server_flags_t flags)`
  - `varlink_server_destroy` (function, line 3461) `static sd_varlink_server* varlink_server_destroy(sd_varlink_server *s)`
  - `sd_varlink_server_set_info` (function, line 3490) `_public_ int sd_varlink_server_set_info(
                sd_varlink_server *s,
                co...`
  - `validate_connection` (function, line 3515) `static int validate_connection(sd_varlink_server *server, const struct ucred *ucred)`
  - `count_connection` (function, line 3557) `static int count_connection(sd_varlink_server *server, const struct ucred *ucred)`
  - `sd_varlink_server_add_connection_pair` (function, line 3586) `_public_ int sd_varlink_server_add_connection_pair(
                sd_varlink_server *server,
  ...`
  - `sd_varlink_server_add_connection` (function, line 3675) `_public_ int sd_varlink_server_add_connection(sd_varlink_server *server, int fd, sd_varlink **ret)`
  - `varlink_server_socket_free` (function, line 3679) `VarlinkServerSocket* varlink_server_socket_free(VarlinkServerSocket *ss)`
  - `connect_callback` (function, line 3687) `static int connect_callback(sd_event_source *source, int fd, uint32_t revents, void *userdata)`
  - `varlink_server_create_listen_fd_socket` (function, line 3726) `static int varlink_server_create_listen_fd_socket(sd_varlink_server *s, int fd, VarlinkServerSock...`
  - `sd_varlink_server_listen_fd` (function, line 3753) `_public_ int sd_varlink_server_listen_fd(sd_varlink_server *s, int fd)`
  - `sd_varlink_server_listen_address` (function, line 3783) `_public_ int sd_varlink_server_listen_address(sd_varlink_server *s, const char *address, mode_t m)`
  - `sd_varlink_server_add_connection_stdio` (function, line 3843) `_public_ int sd_varlink_server_add_connection_stdio(sd_varlink_server *s, sd_varlink **ret)`
  - `sd_varlink_server_listen_name` (function, line 3903) `_public_ int sd_varlink_server_listen_name(sd_varlink_server *s, const char *name)`
  - `sd_varlink_server_listen_auto` (function, line 3947) `_public_ int sd_varlink_server_listen_auto(sd_varlink_server *s)`
  - `sd_varlink_server_set_userdata` (function, line 3972) `_public_ void* sd_varlink_server_set_userdata(sd_varlink_server *s, void *userdata)`
  - `sd_varlink_server_get_userdata` (function, line 3983) `_public_ void* sd_varlink_server_get_userdata(sd_varlink_server *s)`
  - `sd_varlink_server_loop_auto` (function, line 3989) `_public_ int sd_varlink_server_loop_auto(sd_varlink_server *server)`
  - `varlink_server_socket_destroy` (function, line 4029) `static VarlinkServerSocket* varlink_server_socket_destroy(VarlinkServerSocket *ss)`
  - `sd_varlink_server_shutdown` (function, line 4044) `_public_ int sd_varlink_server_shutdown(sd_varlink_server *s)`
  - `varlink_server_test_exit_on_idle` (function, line 4053) `static void varlink_server_test_exit_on_idle(sd_varlink_server *s)`
  - `sd_varlink_server_set_exit_on_idle` (function, line 4062) `_public_ int sd_varlink_server_set_exit_on_idle(sd_varlink_server *s, int b)`
  - `varlink_server_add_socket_event_source` (function, line 4070) `int varlink_server_add_socket_event_source(sd_varlink_server *s, VarlinkServerSocket *ss)`
  - `sd_varlink_server_attach_event` (function, line 4093) `_public_ int sd_varlink_server_attach_event(sd_varlink_server *s, sd_event *e, int64_t priority)`
  - `LIST_FOREACH` (function, line 4109) `LIST_FOREACH(sockets, ss, s->sockets)`
  - `sd_varlink_server_detach_event` (function, line 4122) `_public_ int sd_varlink_server_detach_event(sd_varlink_server *s)`
  - `sd_varlink_server_get_event` (function, line 4132) `_public_ sd_event* sd_varlink_server_get_event(sd_varlink_server *s)`
  - `varlink_symbol_in_interface` (function, line 4138) `static bool varlink_symbol_in_interface(const char *method, const char *interface)`
  - `sd_varlink_server_bind_method` (function, line 4154) `_public_ int sd_varlink_server_bind_method(sd_varlink_server *s, const char *method, sd_varlink_m...`
  - `sd_varlink_server_bind_method_many_internal` (function, line 4181) `_public_ int sd_varlink_server_bind_method_many_internal(sd_varlink_server *s, ...)`
  - `sd_varlink_server_bind_connect` (function, line 4207) `_public_ int sd_varlink_server_bind_connect(sd_varlink_server *s, sd_varlink_connect_t connect)`
  - `sd_varlink_server_bind_disconnect` (function, line 4217) `_public_ int sd_varlink_server_bind_disconnect(sd_varlink_server *s, sd_varlink_disconnect_t disc...`
  - `sd_varlink_server_add_interface` (function, line 4227) `_public_ int sd_varlink_server_add_interface(sd_varlink_server *s, const sd_varlink_interface *in...`
  - `sd_varlink_server_add_interface_many_internal` (function, line 4263) `_public_ int sd_varlink_server_add_interface_many_internal(sd_varlink_server *s, ...)`
  - `sd_varlink_server_connections_max` (function, line 4284) `_public_ unsigned sd_varlink_server_connections_max(sd_varlink_server *s)`
  - `sd_varlink_server_connections_per_uid_max` (function, line 4297) `_public_ unsigned sd_varlink_server_connections_per_uid_max(sd_varlink_server *s)`
  - `sd_varlink_server_set_connections_per_uid_max` (function, line 4311) `_public_ int sd_varlink_server_set_connections_per_uid_max(sd_varlink_server *s, unsigned m)`
  - `sd_varlink_server_set_connections_max` (function, line 4319) `_public_ int sd_varlink_server_set_connections_max(sd_varlink_server *s, unsigned m)`
  - `sd_varlink_server_current_connections` (function, line 4327) `_public_ unsigned sd_varlink_server_current_connections(sd_varlink_server *s)`
  - `sd_varlink_server_set_description` (function, line 4335) `_public_ int sd_varlink_server_set_description(sd_varlink_server *s, const char *description)`
  - `sd_varlink_invocation` (function, line 4341) `_public_ int sd_varlink_invocation(sd_varlink_invocation_flags_t flags)`
  - `sd_varlink_error_to_errno` (function, line 4380) `_public_ int sd_varlink_error_to_errno(const char *error, sd_json_variant *parameters)`
  - `sd_varlink_error_is_invalid_parameter` (function, line 4447) `_public_ int sd_varlink_error_is_invalid_parameter(const char *error, sd_json_variant *parameter,...`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 75) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(varlink_state, VarlinkState);`
  - `sd_json_variant_unref` (function, line 84) `sd_json_variant_unref(q->data);`
  - `close_many` (function, line 86) `close_many(q->fds, q->n_fds);`
  - `mfree` (function, line 87) `return mfree(q);`
  - `assert` (function, line 93) `assert(m);`
  - `memcpy_safe` (function, line 105) `memcpy_safe(q->fds, fds, n_fds * sizeof(int));`
  - `TAKE_PTR` (function, line 107) `return TAKE_PTR(q);`
  - `varlink_log` (function, line 118) `else varlink_log(v, "Changing state %s %s %s", varlink_state_to_string(v->state), glyph(GLYPH_ARROW_RIGHT), varlink_state_to_string(state));`
  - `assert_return` (function, line 165) `assert_return(ret, -EINVAL);`
  - `log_debug` (function, line 235) `log_debug("Forking off Varlink child process '%s'.", command);`
  - `xsprintf` (function, line 263) `xsprintf(spid, PID_FMT, pidref.pid);`
  - `log_debug_errno` (function, line 270) `log_debug_errno(r, "Failed to set environment variable 'LISTEN_PIDFDID': %m");`
  - `_exit` (function, line 271) `_exit(EXIT_FAILURE);`
  - `execvp` (function, line 281) `execvp(command, argv);`
  - `execlp` (function, line 365) `execlp(ssh, "ssh", "-W", p, h, NULL);`
  - `strchr` (function, line 483) `strchr(LOWERCASE_LETTERS, s[0]) && in_charset(s, LOWERCASE_LETTERS DIGITS "+.-") && filename_is_valid(s);`
  - `LIST_CLEAR` (function, line 681) `LIST_CLEAR(queue, v->output_queue, varlink_json_queue_item_free);`
  - `pidref_done_sigterm_wait` (function, line 687) `pidref_done_sigterm_wait(&v->exec_pidref);`
  - `free` (function, line 702) `free(v->description);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 706) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_varlink, sd_varlink, varlink_destroy);`
  - `memcpy` (function, line 796) `memcpy(CMSG_DATA(control), v->output_fds, sizeof(int) * v->n_output_fds);`
  - `free_and_replace` (function, line 890) `free_and_replace(v->input_buffer, b);`
  - `cmsg_close_all` (function, line 960) `cmsg_close_all(&mh);`
  - `varlink_log_errno` (function, line 1019) `return varlink_log_errno(v, r, "Failed to parse JSON object: %m");`
  - `strv_sort` (function, line 1262) `strv_sort(interfaces);`
  - `sd_varlink_replybo` (function, line 1264) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_STRING("vendor", strempty(link->server->vendor)), SD_JSON_BUILD_PAIR_STRING("product", strempty(link->server->product)), SD_JSON_BUILD_PAIR_STRING("`
  - `LIST_REMOVE` (function, line 1405) `LIST_REMOVE(queue, v->output_queue, q);`
  - `LIST_INSERT_AFTER` (function, line 1423) `LIST_INSERT_AFTER(queue, v->output_queue, v->output_queue_tail, q);`
  - `assert_se` (function, line 1452) `assert_se(varlink_enqueue_item(v, q) >= 0);`
  - `assert_not_reached` (function, line 1659) `default: assert_not_reached();`
  - `sd_varlink_ref` (function, line 1684) `sd_varlink_ref(v);`
  - `sd_varlink_unref` (function, line 1755) `sd_varlink_unref(v);`
  - `IN_SET` (function, line 1908) `return IN_SET(v->state, VARLINK_DISCONNECTED, VARLINK_IDLE_CLIENT, VARLINK_IDLE_SERVER);`
  - `sd_varlink_server_unref` (function, line 2073) `sd_varlink_server_unref(saved_server);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 2127) `SD_JSON_BUILD_PAIR_STRING("method", method), JSON_BUILD_PAIR_VARIANT_NON_EMPTY("parameters", parameters), SD_JSON_BUILD_PAIR_BOOLEAN("oneway", true));`
  - `va_start` (function, line 2148) `va_start(ap, method);`
  - `va_end` (function, line 2151) `va_end(ap);`
  - `sd_varlink_errorbo` (function, line 2809) `return sd_varlink_errorbo( v, SD_VARLINK_ERROR_INVALID_PARAMETER, SD_JSON_BUILD_PAIR_STRING("parameter", name));`
  - `specific` (function, line 2818) `* error number is kinda Linux specific (and to some degree the error name too), hence let's indicate * the origin of the system error. This way interpretation of the error should not leave questions *`
  - `JSON_BUILD_PAIR_VARIANT_NON_EMPTY` (function, line 2871) `JSON_BUILD_PAIR_VARIANT_NON_EMPTY("parameters", parameters), SD_JSON_BUILD_PAIR_BOOLEAN("continues", true));`
  - `free_and_strdup` (function, line 3052) `return free_and_strdup(&v->description, description);`
  - `TAKE_FD` (function, line 3277) `TAKE_FD(dp);`
  - `RET_NERRNO` (function, line 3303) `return RET_NERRNO(fcntl(fd, F_DUPFD_CLOEXEC, 3));`
  - `hashmap_free` (function, line 3472) `hashmap_free(s->methods);`
  - `sd_event_unref` (function, line 3477) `sd_event_unref(s->event);`
  - `varlink_server_log` (function, line 3530) `varlink_server_log(server, "Unprivileged client attempted connection, refusing.");`
  - `varlink_close` (function, line 3636) `* which happens in varlink_close(), including in the event loop quit callback. */ v->server = sd_varlink_server_ref(server);`
  - `varlink_server_log_errno` (function, line 3702) `return varlink_server_log_errno(ss->server, errno, "Failed to accept incoming socket: %m");`
  - `accept` (function, line 3772) `* to enable fd passing after accept(), which might race with clients wrt SO_PASSRIGHTS state. */ if (FLAGS_SET(s->flags, SD_VARLINK_SERVER_FD_PASSING_INPUT_STRICT)) (void) setsockopt_int(fd, SOL_SOCKE`
  - `LIST_PREPEND` (function, line 3779) `LIST_PREPEND(sockets, s->sockets, TAKE_PTR(ss));`
  - `established` (function, line 3796) `* the bit values of mode_t flags are fairly well established (POSIX and all), hence we should be * safe here. */ assert_cc(((S_IFMT|07777) & SD_VARLINK_SERVER_MODE_MKDIR_0755) == 0);`
  - `WITH_UMASK` (function, line 3822) `WITH_UMASK(~m & 0777) r = RET_NERRNO(bind(fd, &sockaddr.sa, sockaddr_len));`
  - `sd_event_loop` (function, line 4026) `return sd_event_loop(event);`
  - `sd_event_source_disable_unref` (function, line 4036) `sd_event_source_disable_unref(ss->event_source);`
  - `safe_close` (function, line 4040) `safe_close(ss->fd);`
  - `MIN` (function, line 4295) `return MIN(VARLINK_DEFAULT_CONNECTIONS_MAX, (unsigned) dts / 4 * 3);`
  - `streq` (function, line 4464) `return streq(sd_json_variant_string(e), name);`
  - `VARLINK_DEFAULT_CONNECTIONS_MAX` (macro, line 42) `#define VARLINK_DEFAULT_CONNECTIONS_MAX`
  - `VARLINK_DEFAULT_CONNECTIONS_PER_UID_MAX` (macro, line 44) `#define VARLINK_DEFAULT_CONNECTIONS_PER_UID_MAX`
  - `VARLINK_DEFAULT_TIMEOUT_USEC` (macro, line 45) `#define VARLINK_DEFAULT_TIMEOUT_USEC`
  - `VARLINK_BUFFER_MAX` (macro, line 47) `#define VARLINK_BUFFER_MAX`
  - `VARLINK_READ_SIZE` (macro, line 48) `#define VARLINK_READ_SIZE`
  - `VARLINK_COLLECT_MAX` (macro, line 49) `#define VARLINK_COLLECT_MAX`
  - `VARLINK_QUEUE_MAX` (macro, line 50) `#define VARLINK_QUEUE_MAX`
  - `VARLINK_FDS_MAX` (macro, line 844) `#define VARLINK_FDS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/libsystemd/sd-varlink/varlink-internal.h`, `src/libsystemd/sd-varlink/varlink-io.systemd.h`, `src/libsystemd/sd-varlink/varlink-org.varlink.service.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/libsystemd/sd-varlink/varlink-idl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_idl_field_name_is_valid` (function, line 8) `bool varlink_idl_field_name_is_valid(const char *name);`
  - `varlink_idl_symbol_name_is_valid` (function, line 10) `bool varlink_idl_symbol_name_is_valid(const char *name);`
  - `varlink_idl_interface_name_is_valid` (function, line 11) `bool varlink_idl_interface_name_is_valid(const char *name);`
  - `varlink_idl_qualified_symbol_name_is_valid` (function, line 12) `int varlink_idl_qualified_symbol_name_is_valid(const char *name);`
  - `varlink_idl_consistent` (function, line 14) `int varlink_idl_consistent(const sd_varlink_interface *interface, int level);`
  - `varlink_idl_find_symbol` (function, line 16) `const sd_varlink_symbol* varlink_idl_find_symbol(const sd_varlink_interface *interface, sd_varlink_symbol_type_t type, const char *name);`
  - `varlink_idl_find_field` (function, line 18) `const sd_varlink_field* varlink_idl_find_field(const sd_varlink_symbol *symbol, const char *name);`
  - `varlink_idl_validate_method_call` (function, line 19) `int varlink_idl_validate_method_call(const sd_varlink_symbol *method, sd_json_variant *v, sd_varlink_method_flags_t flags, const char **reterr_bad_field);`
  - `varlink_idl_validate_method_reply` (function, line 21) `int varlink_idl_validate_method_reply(const sd_varlink_symbol *method, sd_json_variant *v, sd_varlink_reply_flags_t flags, const char **reterr_bad_field);`
  - `varlink_idl_validate_error` (function, line 22) `int varlink_idl_validate_error(const sd_varlink_symbol *error, sd_json_variant *v, const char **bad_field);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-varlink-idl.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/fuzz/fuzz-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/report/report.c`, `src/test/test-varlink-idl.c`, `src/varlinkctl/varlinkctl.c`

## src/libsystemd/sd-varlink/varlink-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VarlinkJsonQueueItem` (struct, line 78)
  - `sd_varlink` (struct, line 85)
  - `VarlinkServerSocket` (struct, line 199)
  - `sd_varlink_server` (struct, line 210)
  - `VarlinkState` (enum, line 12)
  - `VarlinkJsonQueueItem` (type_alias, line 72) `typedef struct VarlinkJsonQueueItem VarlinkJsonQueueItem;`
  - `n_ref` (type_alias, line 84) `typedef struct sd_varlink { unsigned n_ref;`
  - `VarlinkServerSocket` (type_alias, line 196) `typedef struct VarlinkServerSocket VarlinkServerSocket;`
  - `n_ref` (type_alias, line 209) `typedef struct sd_varlink_server { unsigned n_ref;`
  - `log_debug_errno` (function, line 243) `log_debug_errno(error, "%s: " fmt, varlink_description(v), ##__VA_ARGS__)

#define varlink_log(v,...`
  - `varlink_server_description` (function, line 257) `static inline const char* varlink_server_description(sd_varlink_server *s)`
  - `LIST_FIELDS` (function, line 79) `LIST_FIELDS(VarlinkJsonQueueItem, queue);`
  - `LIST_HEAD` (function, line 143) `LIST_HEAD(VarlinkJsonQueueItem, output_queue);`
  - `varlink_server_socket_free` (function, line 261) `VarlinkServerSocket* varlink_server_socket_free(VarlinkServerSocket *ss);`
  - `varlink_server_add_socket_event_source` (function, line 264) `int varlink_server_add_socket_event_source(sd_varlink_server *s, VarlinkServerSocket *ss);`
  - `VARLINK_STATE_IS_ALIVE` (macro, line 48) `#define VARLINK_STATE_IS_ALIVE(state)`
  - `VARLINK_STATE_WANTS_REPLY` (macro, line 68) `#define VARLINK_STATE_WANTS_REPLY(state)`
  - `varlink_log_errno` (macro, line 241) `#define varlink_log_errno(v, error, fmt, ...)`
  - `varlink_log` (macro, line 244) `#define varlink_log(v, fmt, ...)`
  - `varlink_server_log_errno` (macro, line 247) `#define varlink_server_log_errno(s, error, fmt, ...)`
  - `varlink_server_log` (macro, line 250) `#define varlink_server_log(s, fmt, ...)`
- Depends on: `src/basic/list.h`, `src/basic/pidref.h`, `src/include/override/sys/socket.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/shared/varlink-serialize.c`

## src/libsystemd/sd-varlink/varlink-io.systemd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SD_VARLINK_DEFINE_ERROR` (function, line 6) `static SD_VARLINK_DEFINE_ERROR(Disconnected);`
  - `SD_VARLINK_DEFINE_INTERFACE` (function, line 19) `SD_VARLINK_DEFINE_INTERFACE( io_systemd, "io.systemd", SD_VARLINK_SYMBOL_COMMENT("Local error if a Varlink connection is disconnected (this never crosses the wire and is synthesized locally only)."), `
- Depends on: `src/libsystemd/sd-varlink/varlink-io.systemd.h`

## src/libsystemd/sd-varlink/varlink-io.systemd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_interface_io_systemd` (variable, line 5) `extern const sd_varlink_interface vl_interface_io_systemd;`
- Depends on: `src/systemd/sd-varlink-idl.h`
- Imported by: `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-io.systemd.c`, `src/test/test-varlink-idl.c`

## src/libsystemd/sd-varlink/varlink-org.varlink.service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SD_VARLINK_DEFINE_METHOD` (function, line 4) `static SD_VARLINK_DEFINE_METHOD( GetInfo, SD_VARLINK_FIELD_COMMENT("String identifying the vendor of this service"), SD_VARLINK_DEFINE_OUTPUT(vendor, SD_VARLINK_STRING, 0), SD_VARLINK_FIELD_COMMENT("S`
  - `SD_VARLINK_DEFINE_ERROR` (function, line 24) `static SD_VARLINK_DEFINE_ERROR( InterfaceNotFound, SD_VARLINK_FIELD_COMMENT("Name of interface that was called but does not exist"), SD_VARLINK_DEFINE_FIELD(interface, SD_VARLINK_STRING, 0));`
  - `SD_VARLINK_INTERFACE_COMMENT` (function, line 53) `SD_VARLINK_INTERFACE_COMMENT("General Varlink service interface"), SD_VARLINK_SYMBOL_COMMENT("Get service meta information"), &vl_method_GetInfo, SD_VARLINK_SYMBOL_COMMENT("Get description of an imple`
- Depends on: `src/libsystemd/sd-varlink/varlink-org.varlink.service.h`

## src/libsystemd/sd-varlink/varlink-org.varlink.service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vl_interface_org_varlink_service` (variable, line 5) `extern const sd_varlink_interface vl_interface_org_varlink_service;`
- Depends on: `src/systemd/sd-varlink-idl.h`
- Imported by: `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-org.varlink.service.c`, `src/test/test-varlink-idl.c`

## src/libsystemd/sd-varlink/varlink-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_get_peer_pidref` (function, line 12) `int varlink_get_peer_pidref(sd_varlink *v, PidRef *ret)`
  - `varlink_call_and_log` (function, line 46) `int varlink_call_and_log(
                sd_varlink *v,
                const char *method,
    ...`
  - `varlink_callb_and_log` (function, line 76) `int varlink_callb_and_log(
                sd_varlink *v,
                const char *method,
   ...`
  - `varlink_many_notify` (function, line 98) `int varlink_many_notify(Set *s, sd_json_variant *parameters)`
  - `varlink_many_notifyb` (function, line 111) `int varlink_many_notifyb(Set *s, ...)`
  - `varlink_many_reply` (function, line 130) `int varlink_many_reply(Set *s, sd_json_variant *parameters)`
  - `varlink_many_error` (function, line 142) `int varlink_many_error(Set *s, const char *error_id, sd_json_variant *parameters)`
  - `varlink_set_info_systemd` (function, line 154) `int varlink_set_info_systemd(sd_varlink_server *server)`
  - `varlink_server_new` (function, line 169) `int varlink_server_new(
                sd_varlink_server **ret,
                sd_varlink_serve...`
  - `varlink_check_privileged_peer` (function, line 191) `int varlink_check_privileged_peer(sd_varlink *vl)`
  - `varlink_set_sentinel` (function, line 207) `int varlink_set_sentinel(sd_varlink *v, const char *error_id)`
  - `assert_return` (function, line 15) `assert_return(v, -EINVAL);`
  - `log_error_errno` (function, line 67) `return log_error_errno(r, "Failed to issue %s() varlink call: %s", method, error_id);`
  - `va_start` (function, line 89) `va_start(ap, ret_parameters);`
  - `va_end` (function, line 92) `va_end(ap);`
  - `SET_FOREACH` (function, line 105) `SET_FOREACH(link, s) RET_GATHER(r, sd_varlink_notify(link, parameters));`
  - `sd_varlink_server_set_info` (function, line 161) `return sd_varlink_server_set_info( server, "The systemd Project", product, PROJECT_VERSION_FULL " (" GIT_VERSION ")", "https://systemd.io/");`
  - `sd_varlink_server_set_userdata` (function, line 185) `sd_varlink_server_set_userdata(s, userdata);`
  - `assert` (function, line 194) `assert(vl);`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 232) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( varlink_hash_ops, void, trivial_hash_func, trivial_compare_func, sd_varlink, sd_varlink_unref);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-varlink/varlink-internal.h`, `src/libsystemd/sd-varlink/varlink-util.h`

## src/libsystemd/sd-varlink/varlink-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_get_peer_pidref` (function, line 7) `int varlink_get_peer_pidref(sd_varlink *v, PidRef *ret);`
  - `varlink_call_and_log` (function, line 9) `int varlink_call_and_log(sd_varlink *v, const char *method, sd_json_variant *parameters, sd_json_variant **ret_parameters);`
  - `varlink_callb_and_log` (function, line 11) `int varlink_callb_and_log(sd_varlink *v, const char *method, sd_json_variant **ret_parameters, ...);`
  - `varlink_many_notifyb` (function, line 16) `int varlink_many_notifyb(Set *s, ...);`
  - `varlink_many_error` (function, line 20) `int varlink_many_error(Set *s, const char *error_id, sd_json_variant *parameters);`
  - `varlink_set_info_systemd` (function, line 21) `int varlink_set_info_systemd(sd_varlink_server *server);`
  - `varlink_server_new` (function, line 23) `int varlink_server_new( sd_varlink_server **ret, sd_varlink_server_flags_t flags, void *userdata);`
  - `varlink_check_privileged_peer` (function, line 28) `int varlink_check_privileged_peer(sd_varlink *vl);`
  - `varlink_set_sentinel` (function, line 30) `int varlink_set_sentinel(sd_varlink *v, const char *error_id);`
  - `varlink_hash_ops` (variable, line 32) `extern const struct hash_ops varlink_hash_ops;`
  - `varlink_callbo_and_log` (macro, line 12) `#define varlink_callbo_and_log(v, method, ret_parameters, ...)`
  - `varlink_many_notifybo` (macro, line 17) `#define varlink_many_notifybo(s, ...)`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-varlink.h`
- Imported by: `src/ask-password/ask-password.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl.c`, `src/core/varlink-dynamic-user.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/creds/creds.c`, `src/factory-reset/factory-reset-tool.c`, `src/home/homed-manager.c`, `src/home/homed-varlink.c`, `src/hostname/hostnamed.c`, `src/import/importd.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl-varlink.c`, `src/journal/journalctl.c`, `src/journal/journald-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/login/logind-varlink.c`, `src/machine/machine-varlink.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`, `src/mountfsd/mountwork.c`, `src/mute-console/mute-console.c`, `src/network/networkctl-description.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-util.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-resolve-hook.c`, `src/nsresourced/nsresourcework.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`, `src/shared/bus-polkit.c`, `src/shared/dissect-image.c`, `src/shared/metrics.c`, `src/sysext/sysext.c`, `src/test/test-varlink-idl.c`, `src/test/test-varlink.c`, `src/udev/udev-varlink.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-util.c`, `src/userdb/userwork.c`, `src/varlinkctl/varlinkctl.c`, `src/vmspawn/vmspawn-register.c`
