# Subsystem: sd-resolve

## src/libsystemd/sd-resolve/resolve-private.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `resolve_getaddrinfo` (macro, line 16)
  - `resolve_getnameinfo` (macro, line 28)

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
  - `_cleanup_` (function, line 165) `_cleanup_(sd_resolve_unrefp) _unused_ sd_resolve *_dont_destroy_##resolve = sd_resolve_ref(resolv...`
  - `send_died` (function, line 174) `static int send_died(int out_fd)`
  - `serialize_addrinfo` (function, line 188) `static void *serialize_addrinfo(void *p, const struct addrinfo *ai, size_t *length, size_t maxlen...`
  - `send_addrinfo_reply` (function, line 221) `static int send_addrinfo_reply(
                int out_fd,
                unsigned id,
        ...`
  - `send_nameinfo_reply` (function, line 280) `static int send_nameinfo_reply(
                int out_fd,
                unsigned id,
        ...`
  - `handle_request` (function, line 327) `static int handle_request(int out_fd, const Packet *packet, size_t length)`
  - `thread_worker` (function, line 403) `static void* thread_worker(void *p)`
  - `start_threads` (function, line 435) `static int start_threads(sd_resolve *resolve, unsigned extra)`
  - `resolve_pid_changed` (function, line 471) `static bool resolve_pid_changed(sd_resolve *r)`
  - `sd_resolve_new` (function, line 480) `int sd_resolve_new(sd_resolve **ret)`
  - `sd_resolve_default` (function, line 516) `int sd_resolve_default(sd_resolve **ret)`
  - `sd_resolve_get_tid` (function, line 541) `int sd_resolve_get_tid(sd_resolve *resolve, pid_t *tid)`
  - `resolve_free` (function, line 557) `static sd_resolve *resolve_free(sd_resolve *resolve)`
  - `sd_resolve_get_fd` (function, line 602) `int sd_resolve_get_fd(sd_resolve *resolve)`
  - `sd_resolve_get_events` (function, line 609) `int sd_resolve_get_events(sd_resolve *resolve)`
  - `sd_resolve_get_timeout` (function, line 616) `int sd_resolve_get_timeout(sd_resolve *resolve, uint64_t *usec)`
  - `lookup_query` (function, line 625) `static sd_resolve_query *lookup_query(sd_resolve *resolve, unsigned id)`
  - `complete_query` (function, line 638) `static int complete_query(sd_resolve *resolve, sd_resolve_query *q)`
  - `unserialize_addrinfo` (function, line 676) `static int unserialize_addrinfo(const void **p, size_t *length, struct addrinfo **ret_ai)`
  - `handle_response` (function, line 731) `static int handle_response(sd_resolve *resolve, const Packet *packet, size_t length)`
  - `sd_resolve_process` (function, line 829) `int sd_resolve_process(sd_resolve *resolve)`
  - `sd_resolve_wait` (function, line 862) `int sd_resolve_wait(sd_resolve *resolve, uint64_t timeout_usec)`
  - `alloc_query` (function, line 883) `static int alloc_query(sd_resolve *resolve, bool floating, sd_resolve_query **_q)`
  - `resolve_getaddrinfo_with_destroy_callback` (function, line 919) `int resolve_getaddrinfo_with_destroy_callback(
                sd_resolve *resolve,
             ...`
  - `sd_resolve_getaddrinfo` (function, line 989) `int sd_resolve_getaddrinfo(
                sd_resolve *resolve,
                sd_resolve_query...`
  - `getaddrinfo_done` (function, line 1000) `static int getaddrinfo_done(sd_resolve_query* q)`
  - `resolve_getnameinfo_with_destroy_callback` (function, line 1011) `int resolve_getnameinfo_with_destroy_callback(
                sd_resolve *resolve,
             ...`
  - `sd_resolve_getnameinfo` (function, line 1078) `int sd_resolve_getnameinfo(
                sd_resolve *resolve,
                sd_resolve_query...`
  - `getnameinfo_done` (function, line 1090) `static int getnameinfo_done(sd_resolve_query *q)`
  - `resolve_freeaddrinfo` (function, line 1102) `static void resolve_freeaddrinfo(struct addrinfo *ai)`
  - `resolve_query_disconnect` (function, line 1112) `static void resolve_query_disconnect(sd_resolve_query *q)`
  - `resolve_query_free` (function, line 1140) `static sd_resolve_query *resolve_query_free(sd_resolve_query *q)`
  - `sd_resolve_query_is_done` (function, line 1157) `int sd_resolve_query_is_done(sd_resolve_query *q)`
  - `sd_resolve_query_set_userdata` (function, line 1164) `void* sd_resolve_query_set_userdata(sd_resolve_query *q, void *userdata)`
  - `sd_resolve_query_get_userdata` (function, line 1176) `void* sd_resolve_query_get_userdata(sd_resolve_query *q)`
  - `sd_resolve_query_get_resolve` (function, line 1183) `sd_resolve *sd_resolve_query_get_resolve(sd_resolve_query *q)`
  - `sd_resolve_query_get_destroy_callback` (function, line 1190) `int sd_resolve_query_get_destroy_callback(sd_resolve_query *q, sd_resolve_destroy_t *destroy_call...`
  - `sd_resolve_query_set_destroy_callback` (function, line 1199) `int sd_resolve_query_set_destroy_callback(sd_resolve_query *q, sd_resolve_destroy_t destroy_callb...`
  - `sd_resolve_query_get_floating` (function, line 1206) `int sd_resolve_query_get_floating(sd_resolve_query *q)`
  - `sd_resolve_query_set_floating` (function, line 1212) `int sd_resolve_query_set_floating(sd_resolve_query *q, int b)`
  - `io_callback` (function, line 1234) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `sd_resolve_attach_event` (function, line 1245) `int sd_resolve_attach_event(sd_resolve *resolve, sd_event *event, int64_t priority)`
  - `sd_resolve_detach_event` (function, line 1276) `int sd_resolve_detach_event(sd_resolve *resolve)`
  - `sd_resolve_get_event` (function, line 1287) `sd_event *sd_resolve_get_event(sd_resolve *resolve)`
  - `WORKERS_MIN` (macro, line 26)
  - `WORKERS_MAX` (macro, line 28)
  - `QUERIES_MAX` (macro, line 29)
  - `BUFSIZE` (macro, line 30)
  - `RESOLVE_DONT_DESTROY` (macro, line 163)

## src/libsystemd/sd-resolve/test-resolve.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `getaddrinfo_handler` (function, line 18) `static int getaddrinfo_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, void *use...`
  - `getnameinfo_handler` (function, line 40) `static int getnameinfo_handler(sd_resolve_query *q, int ret, const char *host, const char *serv, ...`
  - `main` (function, line 52) `int main(int argc, char *argv[])`
  - `TEST_TIMEOUT_USEC` (macro, line 16)
