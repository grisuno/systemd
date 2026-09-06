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
  - `DEPTH_MAX` (macro, line 17)
  - `varlink_idl_log` (macro, line 29)
  - `varlink_idl_log_full` (macro, line 31)
  - `VALID_CHARS_IDENTIFIER` (macro, line 661)
  - `VALID_CHARS_RESERVED` (macro, line 663)
  - `VALID_CHARS_INTERFACE_NAME` (macro, line 664)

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
  - `VARLINK_DEFAULT_CONNECTIONS_MAX` (macro, line 42)
  - `VARLINK_DEFAULT_CONNECTIONS_PER_UID_MAX` (macro, line 44)
  - `VARLINK_DEFAULT_TIMEOUT_USEC` (macro, line 45)
  - `VARLINK_BUFFER_MAX` (macro, line 47)
  - `VARLINK_READ_SIZE` (macro, line 48)
  - `VARLINK_COLLECT_MAX` (macro, line 49)
  - `VARLINK_QUEUE_MAX` (macro, line 50)
  - `VARLINK_FDS_MAX` (macro, line 844)

## src/libsystemd/sd-varlink/varlink-idl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-varlink/varlink-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VarlinkJsonQueueItem` (struct, line 78)
  - `sd_varlink` (struct, line 85)
  - `VarlinkServerSocket` (struct, line 199)
  - `sd_varlink_server` (struct, line 210)
  - `log_debug_errno` (function, line 243) `log_debug_errno(error, "%s: " fmt, varlink_description(v), ##__VA_ARGS__)

#define varlink_log(v,...`
  - `varlink_server_description` (function, line 257) `static inline const char* varlink_server_description(sd_varlink_server *s)`
  - `VARLINK_STATE_IS_ALIVE` (macro, line 48)
  - `VARLINK_STATE_WANTS_REPLY` (macro, line 68)
  - `varlink_log_errno` (macro, line 241)
  - `varlink_log` (macro, line 244)
  - `varlink_server_log_errno` (macro, line 247)
  - `varlink_server_log` (macro, line 250)

## src/libsystemd/sd-varlink/varlink-io.systemd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/libsystemd/sd-varlink/varlink-io.systemd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-varlink/varlink-org.varlink.service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/libsystemd/sd-varlink/varlink-org.varlink.service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/libsystemd/sd-varlink/varlink-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `varlink_callbo_and_log` (macro, line 12)
  - `varlink_many_notifybo` (macro, line 17)
