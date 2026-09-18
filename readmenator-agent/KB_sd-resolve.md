# Subsystem: sd-resolve

## src/libsystemd/sd-resolve/resolve-private.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolve_getaddrinfo_with_destroy_callback` (function, line 6) `int resolve_getaddrinfo_with_destroy_callback( sd_resolve *resolve, sd_resolve_query **ret, const char *node, const char *service, const struct addrinfo *hints, sd_resolve_getaddrinfo_handler_t callba`
  - `resolve_getnameinfo_with_destroy_callback` (function, line 11) `int resolve_getnameinfo_with_destroy_callback( sd_resolve *resolve, sd_resolve_query **ret, const struct sockaddr *sa, socklen_t salen, int flags, uint64_t get, sd_resolve_getnameinfo_handler_t callba`
  - `resolve_getaddrinfo` (macro, line 17) `#define resolve_getaddrinfo(resolve, ret_query, node, service, hints, callback, destroy_callback, userdata)`
  - `resolve_getnameinfo` (macro, line 29) `#define resolve_getnameinfo(resolve, ret_query, sa, salen, flags, get, callback, destroy_callback, userdata)`
- Depends on: `src/systemd/sd-resolve.h`
- Imported by: `src/libsystemd/sd-resolve/sd-resolve.c`, `src/socket-proxy/socket-proxyd.c`, `src/timesync/timesyncd-manager.c`

## src/libsystemd/sd-resolve/sd-resolve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_resolve` (struct, line 49)
  - `sd_resolve_query` (struct, line 75)
  - `RHeader` (struct, line 102)
  - `AddrInfoRequest` (struct, line 108)
  - `AddrInfoResponse` (struct, line 118)
  - `AddrInfoSerialization` (struct, line 126)
  - `NameInfoRequest` (struct, line 136)
  - `NameInfoResponse` (struct, line 143)
  - `Packet` (union, line 151)
  - `type` (type_alias, line 101) `typedef struct RHeader { QueryType type;`
  - `header` (type_alias, line 107) `typedef struct AddrInfoRequest { struct RHeader header;`
  - `header` (type_alias, line 117) `typedef struct AddrInfoResponse { struct RHeader header;`
  - `ai_flags` (type_alias, line 125) `typedef struct AddrInfoSerialization { int ai_flags;`
  - `header` (type_alias, line 135) `typedef struct NameInfoRequest { struct RHeader header;`
  - `header` (type_alias, line 142) `typedef struct NameInfoResponse { struct RHeader header;`
  - `_cleanup_` (function, line 165) `_cleanup_(sd_resolve_unrefp) _unused_ sd_resolve *_dont_destroy_##resolve = sd_resolve_ref(resolv...`
  - `send_died` (function, line 175) `static int send_died(int out_fd)`
  - `serialize_addrinfo` (function, line 189) `static void *serialize_addrinfo(void *p, const struct addrinfo *ai, size_t *length, size_t maxlen...`
  - `send_addrinfo_reply` (function, line 222) `static int send_addrinfo_reply(
                int out_fd,
                unsigned id,
        ...`
  - `send_nameinfo_reply` (function, line 281) `static int send_nameinfo_reply(
                int out_fd,
                unsigned id,
        ...`
  - `handle_request` (function, line 328) `static int handle_request(int out_fd, const Packet *packet, size_t length)`
  - `thread_worker` (function, line 404) `static void* thread_worker(void *p)`
  - `start_threads` (function, line 436) `static int start_threads(sd_resolve *resolve, unsigned extra)`
  - `resolve_pid_changed` (function, line 472) `static bool resolve_pid_changed(sd_resolve *r)`
  - `sd_resolve_new` (function, line 481) `int sd_resolve_new(sd_resolve **ret)`
  - `sd_resolve_default` (function, line 517) `int sd_resolve_default(sd_resolve **ret)`
  - `sd_resolve_get_tid` (function, line 542) `int sd_resolve_get_tid(sd_resolve *resolve, pid_t *tid)`
  - `resolve_free` (function, line 558) `static sd_resolve *resolve_free(sd_resolve *resolve)`
  - `sd_resolve_get_fd` (function, line 603) `int sd_resolve_get_fd(sd_resolve *resolve)`
  - `sd_resolve_get_events` (function, line 610) `int sd_resolve_get_events(sd_resolve *resolve)`
  - `sd_resolve_get_timeout` (function, line 617) `int sd_resolve_get_timeout(sd_resolve *resolve, uint64_t *usec)`
  - `lookup_query` (function, line 626) `static sd_resolve_query *lookup_query(sd_resolve *resolve, unsigned id)`
  - `complete_query` (function, line 639) `static int complete_query(sd_resolve *resolve, sd_resolve_query *q)`
  - `unserialize_addrinfo` (function, line 677) `static int unserialize_addrinfo(const void **p, size_t *length, struct addrinfo **ret_ai)`
  - `handle_response` (function, line 732) `static int handle_response(sd_resolve *resolve, const Packet *packet, size_t length)`
  - `sd_resolve_process` (function, line 830) `int sd_resolve_process(sd_resolve *resolve)`
  - `sd_resolve_wait` (function, line 863) `int sd_resolve_wait(sd_resolve *resolve, uint64_t timeout_usec)`
  - `alloc_query` (function, line 884) `static int alloc_query(sd_resolve *resolve, bool floating, sd_resolve_query **_q)`
  - `resolve_getaddrinfo_with_destroy_callback` (function, line 920) `int resolve_getaddrinfo_with_destroy_callback(
                sd_resolve *resolve,
             ...`
  - `sd_resolve_getaddrinfo` (function, line 990) `int sd_resolve_getaddrinfo(
                sd_resolve *resolve,
                sd_resolve_query...`
  - `getaddrinfo_done` (function, line 1001) `static int getaddrinfo_done(sd_resolve_query* q)`
  - `resolve_getnameinfo_with_destroy_callback` (function, line 1012) `int resolve_getnameinfo_with_destroy_callback(
                sd_resolve *resolve,
             ...`
  - `sd_resolve_getnameinfo` (function, line 1079) `int sd_resolve_getnameinfo(
                sd_resolve *resolve,
                sd_resolve_query...`
  - `getnameinfo_done` (function, line 1091) `static int getnameinfo_done(sd_resolve_query *q)`
  - `resolve_freeaddrinfo` (function, line 1103) `static void resolve_freeaddrinfo(struct addrinfo *ai)`
  - `resolve_query_disconnect` (function, line 1113) `static void resolve_query_disconnect(sd_resolve_query *q)`
  - `resolve_query_free` (function, line 1141) `static sd_resolve_query *resolve_query_free(sd_resolve_query *q)`
  - `sd_resolve_query_is_done` (function, line 1158) `int sd_resolve_query_is_done(sd_resolve_query *q)`
  - `sd_resolve_query_set_userdata` (function, line 1165) `void* sd_resolve_query_set_userdata(sd_resolve_query *q, void *userdata)`
  - `sd_resolve_query_get_userdata` (function, line 1177) `void* sd_resolve_query_get_userdata(sd_resolve_query *q)`
  - `sd_resolve_query_get_resolve` (function, line 1184) `sd_resolve *sd_resolve_query_get_resolve(sd_resolve_query *q)`
  - `sd_resolve_query_get_destroy_callback` (function, line 1191) `int sd_resolve_query_get_destroy_callback(sd_resolve_query *q, sd_resolve_destroy_t *destroy_call...`
  - `sd_resolve_query_set_destroy_callback` (function, line 1200) `int sd_resolve_query_set_destroy_callback(sd_resolve_query *q, sd_resolve_destroy_t destroy_callb...`
  - `sd_resolve_query_get_floating` (function, line 1207) `int sd_resolve_query_get_floating(sd_resolve_query *q)`
  - `sd_resolve_query_set_floating` (function, line 1213) `int sd_resolve_query_set_floating(sd_resolve_query *q, int b)`
  - `io_callback` (function, line 1235) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `sd_resolve_attach_event` (function, line 1246) `int sd_resolve_attach_event(sd_resolve *resolve, sd_event *event, int64_t priority)`
  - `sd_resolve_detach_event` (function, line 1277) `int sd_resolve_detach_event(sd_resolve *resolve)`
  - `sd_resolve_get_event` (function, line 1288) `sd_event *sd_resolve_get_event(sd_resolve *resolve)`
  - `fork` (function, line 476) `* around after fork(). Let's complain. */ return r->original_pid != getpid_cached();`
  - `WORKERS_MIN` (macro, line 27) `#define WORKERS_MIN`
  - `WORKERS_MAX` (macro, line 28) `#define WORKERS_MAX`
  - `QUERIES_MAX` (macro, line 29) `#define QUERIES_MAX`
  - `BUFSIZE` (macro, line 30) `#define BUFSIZE`
  - `RESOLVE_DONT_DESTROY` (macro, line 164) `#define RESOLVE_DONT_DESTROY(resolve)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dns-def.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/list.h`, `src/basic/memory-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/signal.h`, `src/libsystemd/sd-resolve/resolve-private.h`, `src/systemd/sd-event.h`, `src/systemd/sd-resolve.h`

## src/libsystemd/sd-resolve/test-resolve.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `getaddrinfo_handler` (function, line 19) `static int getaddrinfo_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, void *use...`
  - `getnameinfo_handler` (function, line 41) `static int getnameinfo_handler(sd_resolve_query *q, int ret, const char *host, const char *serv, ...`
  - `main` (function, line 53) `int main(int argc, char *argv[])`
  - `exit` (function, line 96) `* that we invoke exit() directly here, as the stuck NSS call will not allow us to exit * cleanly. */ log_notice_errno(r, "sd_resolve_wait() timed out, but that's OK");`
  - `TEST_TIMEOUT_USEC` (macro, line 17) `#define TEST_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/netinet/in.h`, `src/shared/tests.h`, `src/systemd/sd-resolve.h`
