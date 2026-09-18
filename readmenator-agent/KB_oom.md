# Subsystem: oom

## src/oom/oomctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 20) `static int help(void)`
  - `verb_help` (function, line 49) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dump_state` (function, line 53) `static int verb_dump_state(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 72) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 114) `static int run(int argc, char* argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

## src/oom/oomd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `config_parse_duration` (function, line 11) `static int config_parse_duration(
                const char *unit,
                const char *f...`
  - `manager_set_defaults` (function, line 56) `void manager_set_defaults(Manager *m)`
  - `manager_parse_config_file` (function, line 69) `void manager_parse_config_file(Manager *m)`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager.h`, `src/shared/conf-parser.h`

## src/oom/oomd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 3) `typedef struct Manager Manager;`
  - `manager_set_defaults` (function, line 6) `void manager_set_defaults(Manager *m);`
  - `manager_parse_config_file` (function, line 8) `void manager_parse_config_file(Manager *m);`
- Imported by: `src/oom/oomd-conf.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-manager.h`, `src/oom/oomd.c`

## src/oom/oomd-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_method_dump_by_fd` (function, line 12) `static int bus_method_dump_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *error)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/memfd-util.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/oom/oomd-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_object` (variable, line 6) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd.c`

## src/oom/oomd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ManagedOOMMessage` (struct, line 32)
  - `mode` (type_alias, line 31) `typedef struct ManagedOOMMessage { ManagedOOMMode mode;`
  - `managed_oom_message_destroy` (function, line 40) `static void managed_oom_message_destroy(ManagedOOMMessage *message)`
  - `process_managed_oom_message` (function, line 48) `static int process_managed_oom_message(Manager *m, uid_t uid, sd_json_variant *parameters)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 69) `JSON_VARIANT_ARRAY_FOREACH(c, cgroups)`
  - `process_managed_oom_request` (function, line 151) `static int process_managed_oom_request(
                sd_varlink *link,
                sd_json...`
  - `process_managed_oom_reply` (function, line 167) `static int process_managed_oom_reply(
                sd_varlink *link,
                sd_json_v...`
  - `recursively_get_cgroup_context` (function, line 205) `static int recursively_get_cgroup_context(Hashmap *new_h, const char *path)`
  - `update_monitored_cgroup_contexts` (function, line 259) `static int update_monitored_cgroup_contexts(Hashmap **monitored_cgroups)`
  - `HASHMAP_FOREACH` (function, line 270) `HASHMAP_FOREACH(ctx, *monitored_cgroups)`
  - `get_monitored_cgroup_contexts_candidates` (function, line 285) `static int get_monitored_cgroup_contexts_candidates(Hashmap *monitored_cgroups, Hashmap **ret_can...`
  - `HASHMAP_FOREACH` (function, line 297) `HASHMAP_FOREACH(ctx, monitored_cgroups)`
  - `update_monitored_cgroup_contexts_candidates` (function, line 310) `static int update_monitored_cgroup_contexts_candidates(Hashmap *monitored_cgroups, Hashmap **cand...`
  - `acquire_managed_oom_connect` (function, line 330) `static int acquire_managed_oom_connect(Manager *m)`
  - `monitor_swap_contexts_handler` (function, line 361) `static int monitor_swap_contexts_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `kill` (function, line 388) `* is only used to decide which cgroups to kill (and even then only the resource usages of its des...`
  - `clear_candidate_hashmapp` (function, line 440) `static void clear_candidate_hashmapp(Manager **m)`
  - `monitor_memory_pressure_contexts_handler` (function, line 445) `static int monitor_memory_pressure_contexts_handler(sd_event_source *s, uint64_t usec, void *user...`
  - `SET_FOREACH` (function, line 500) `SET_FOREACH(t, targets)`
  - `HASHMAP_FOREACH` (function, line 565) `HASHMAP_FOREACH(c, m->monitored_mem_pressure_cgroup_contexts)`
  - `monitor_swap_contexts` (function, line 585) `static int monitor_swap_contexts(Manager *m)`
  - `monitor_memory_pressure_contexts` (function, line 610) `static int monitor_memory_pressure_contexts(Manager *m)`
  - `manager_free` (function, line 635) `Manager* manager_free(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 656) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_new` (function, line 668) `int manager_new(Manager **ret)`
  - `manager_connect_bus` (function, line 711) `static int manager_connect_bus(Manager *m)`
  - `manager_varlink_init` (function, line 740) `static int manager_varlink_init(Manager *m, int fd)`
  - `manager_start` (function, line 785) `int manager_start(
                Manager *m,
                bool dry_run,
                int fd)`
  - `manager_get_dump_string` (function, line 819) `int manager_get_dump_string(Manager *m, char **ret)`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 46) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_managed_oom_mode, ManagedOOMMode, managed_oom_mode_from_string);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/varlink-io.systemd.oom.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`

## src/oom/oomd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 28)
  - `manager_free` (function, line 63) `Manager* manager_free(Manager *m);`
  - `manager_new` (function, line 66) `int manager_new(Manager **ret);`
  - `manager_start` (function, line 68) `int manager_start(Manager *m, bool dry_run, int fd);`
  - `manager_get_dump_string` (function, line 70) `int manager_get_dump_string(Manager *m, char **ret);`
  - `SWAP_INTERVAL_USEC` (macro, line 10) `#define SWAP_INTERVAL_USEC`
  - `MEM_PRESSURE_INTERVAL_USEC` (macro, line 12) `#define MEM_PRESSURE_INTERVAL_USEC`
  - `DEFAULT_MEM_PRESSURE_DURATION_USEC` (macro, line 18) `#define DEFAULT_MEM_PRESSURE_DURATION_USEC`
  - `DEFAULT_MEM_PRESSURE_LIMIT_PERCENT` (macro, line 19) `#define DEFAULT_MEM_PRESSURE_LIMIT_PERCENT`
  - `DEFAULT_SWAP_USED_LIMIT_PERCENT` (macro, line 20) `#define DEFAULT_SWAP_USED_LIMIT_PERCENT`
  - `THRESHOLD_SWAP_USED_PERCENT` (macro, line 23) `#define THRESHOLD_SWAP_USED_PERCENT`
  - `RECLAIM_DURATION_USEC` (macro, line 25) `#define RECLAIM_DURATION_USEC`
  - `POST_ACTION_DELAY_USEC` (macro, line 26) `#define POST_ACTION_DELAY_USEC`
- Depends on: `src/oom/oomd-conf.h`, `src/oom/oomd-util.h`, `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-conf.c`, `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`

## src/oom/oomd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `OomdKillState` (struct, line 27)
  - `log_kill` (function, line 43) `static int log_kill(const PidRef *pid, int sig, void *userdata)`
  - `increment_oomd_xattr` (function, line 48) `static int increment_oomd_xattr(const char *path, const char *xattr, uint64_t num_procs_killed)`
  - `oomd_cgroup_context_free` (function, line 78) `static OomdCGroupContext *oomd_cgroup_context_free(OomdCGroupContext *ctx)`
  - `oomd_pressure_above` (function, line 88) `int oomd_pressure_above(Hashmap *h, Set **ret)`
  - `HASHMAP_FOREACH_KEY` (function, line 101) `HASHMAP_FOREACH_KEY(ctx, key, h)`
  - `oomd_pgscan_rate` (function, line 127) `uint64_t oomd_pgscan_rate(const OomdCGroupContext *c)`
  - `oomd_mem_available_below` (function, line 144) `bool oomd_mem_available_below(const OomdSystemContext *ctx, int threshold_permyriad)`
  - `oomd_swap_free_below` (function, line 154) `bool oomd_swap_free_below(const OomdSystemContext *ctx, int threshold_permyriad)`
  - `oomd_fetch_cgroup_oom_preference` (function, line 164) `int oomd_fetch_cgroup_oom_preference(OomdCGroupContext *ctx, const char *prefix)`
  - `oomd_sort_cgroup_contexts` (function, line 212) `int oomd_sort_cgroup_contexts(Hashmap *h, oomd_compare_t compare_func, const char *prefix, OomdCG...`
  - `HASHMAP_FOREACH` (function, line 226) `HASHMAP_FOREACH(item, h)`
  - `oomd_cgroup_kill` (function, line 249) `int oomd_cgroup_kill(Manager *m, OomdCGroupContext *ctx, bool recurse, const char *reason)`
  - `oomd_kill_state_free` (function, line 298) `static void oomd_kill_state_free(OomdKillState *ks)`
  - `oomd_kill_state_compare` (function, line 311) `static int oomd_kill_state_compare(const OomdKillState *a, const OomdKillState *b)`
  - `oomd_kill_state_hash_func` (function, line 315) `static void oomd_kill_state_hash_func(const OomdKillState *ks, struct siphash *state)`
  - `oomd_kill_state_remove` (function, line 330) `static void oomd_kill_state_remove(OomdKillState *ks)`
  - `prekill_callback` (function, line 345) `static int prekill_callback(
                sd_varlink *link,
                sd_json_variant *p...`
  - `send_prekill_message` (function, line 371) `static int send_prekill_message(
                const char *basename,
                sd_json_va...`
  - `oomd_cgroup_kill_mark` (function, line 428) `* the callback set up by the cleanup handler in oomd_cgroup_kill_mark(). */
static int oomd_preki...`
  - `FOREACH_DIRENT` (function, line 457) `FOREACH_DIRENT(de, d, return -errno)`
  - `oomd_cgroup_kill_mark` (function, line 470) `int oomd_cgroup_kill_mark(Manager *m, OomdCGroupContext *ctx, const char *reason)`
  - `dump_kill_candidates` (function, line 519) `static int dump_kill_candidates(
                OomdCGroupContext *sorted[],
                siz...`
  - `FOREACH_ARRAY` (function, line 542) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_select_by_pgscan_rate` (function, line 554) `int oomd_select_by_pgscan_rate(Hashmap *h, const char *prefix, OomdCGroupContext **ret_selected)`
  - `FOREACH_ARRAY` (function, line 565) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_select_by_swap_usage` (function, line 588) `int oomd_select_by_swap_usage(Hashmap *h, uint64_t threshold_usage, OomdCGroupContext **ret_selec...`
  - `FOREACH_ARRAY` (function, line 602) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_cgroup_context_acquire` (function, line 625) `int oomd_cgroup_context_acquire(const char *path, OomdCGroupContext **ret)`
  - `oomd_system_context_acquire` (function, line 694) `int oomd_system_context_acquire(const char *proc_meminfo_path, OomdSystemContext *ret)`
  - `oomd_insert_cgroup_context` (function, line 770) `int oomd_insert_cgroup_context(Hashmap *old_h, Hashmap *new_h, const char *path)`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 806) `void oomd_update_cgroup_contexts_between_hashmaps(Hashmap *old_h, Hashmap *curr_h)`
  - `HASHMAP_FOREACH` (function, line 812) `HASHMAP_FOREACH(ctx, curr_h)`
  - `oomd_dump_swap_cgroup_context` (function, line 830) `void oomd_dump_swap_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix)`
  - `oomd_dump_memory_pressure_cgroup_context` (function, line 848) `void oomd_dump_memory_pressure_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *...`
  - `oomd_dump_system_context` (function, line 880) `void oomd_dump_system_context(const OomdSystemContext *ctx, FILE *f, const char *prefix)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/procfs-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/sort-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/oom/oomd-manager.h`, `src/oom/oomd-util.h`, `src/systemd/sd-bus.h`

## src/oom/oomd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 13)
  - `OomdCGroupContext` (struct, line 21)
  - `OomdSystemContext` (struct, line 45)
  - `OomdCGroupContext` (type_alias, line 14) `typedef struct OomdCGroupContext OomdCGroupContext;`
  - `OomdSystemContext` (type_alias, line 16) `typedef struct OomdSystemContext OomdSystemContext;`
  - `Manager` (type_alias, line 17) `typedef struct Manager Manager;`
  - `compare_pgscan_rate_and_memory_usage` (function, line 78) `static inline int compare_pgscan_rate_and_memory_usage(OomdCGroupContext * const *c1, OomdCGroupC...`
  - `compare_swap_usage` (function, line 98) `static inline int compare_swap_usage(OomdCGroupContext * const *c1, OomdCGroupContext * const *c2)`
  - `oomd_cgroup_context_ref` (function, line 52) `OomdCGroupContext *oomd_cgroup_context_ref(OomdCGroupContext *p);`
  - `oomd_cgroup_context_unref` (function, line 53) `OomdCGroupContext *oomd_cgroup_context_unref(OomdCGroupContext *p);`
  - `oomd_pressure_above` (function, line 65) `int oomd_pressure_above(Hashmap *h, Set **ret);`
  - `oomd_mem_available_below` (function, line 68) `bool oomd_mem_available_below(const OomdSystemContext *ctx, int threshold_permyriad);`
  - `oomd_swap_free_below` (function, line 71) `bool oomd_swap_free_below(const OomdSystemContext *ctx, int threshold_permyriad);`
  - `oomd_pgscan_rate` (function, line 74) `uint64_t oomd_pgscan_rate(const OomdCGroupContext *c);`
  - `oomd_sort_cgroup_contexts` (function, line 114) `int oomd_sort_cgroup_contexts(Hashmap *h, oomd_compare_t compare_func, const char *prefix, OomdCGroupContext ***ret);`
  - `oomd_fetch_cgroup_oom_preference` (function, line 124) `int oomd_fetch_cgroup_oom_preference(OomdCGroupContext *ctx, const char *prefix);`
  - `oomd_cgroup_kill` (function, line 127) `int oomd_cgroup_kill(Manager *m, OomdCGroupContext *ctx, bool recurse, const char *reason);`
  - `oomd_cgroup_kill_mark` (function, line 128) `int oomd_cgroup_kill_mark(Manager *m, OomdCGroupContext *ctx, const char *reason);`
  - `oomd_select_by_pgscan_rate` (function, line 134) `int oomd_select_by_pgscan_rate(Hashmap *h, const char *prefix, OomdCGroupContext **ret_selected);`
  - `oomd_select_by_swap_usage` (function, line 135) `int oomd_select_by_swap_usage(Hashmap *h, uint64_t threshold_usage, OomdCGroupContext **ret_selected);`
  - `oomd_cgroup_context_acquire` (function, line 137) `int oomd_cgroup_context_acquire(const char *path, OomdCGroupContext **ret);`
  - `oomd_system_context_acquire` (function, line 138) `int oomd_system_context_acquire(const char *proc_meminfo_path, OomdSystemContext *ret);`
  - `oomd_insert_cgroup_context` (function, line 144) `int oomd_insert_cgroup_context(Hashmap *old_h, Hashmap *new_h, const char *path);`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 147) `void oomd_update_cgroup_contexts_between_hashmaps(Hashmap *old_h, Hashmap *curr_h);`
  - `oomd_dump_swap_cgroup_context` (function, line 149) `void oomd_dump_swap_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix);`
  - `oomd_dump_memory_pressure_cgroup_context` (function, line 150) `void oomd_dump_memory_pressure_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix);`
  - `oomd_dump_system_context` (function, line 151) `void oomd_dump_system_context(const OomdSystemContext *ctx, FILE *f, const char *prefix);`
  - `oomd_cgroup_ctx_hash_ops` (variable, line 11) `extern const struct hash_ops oomd_cgroup_ctx_hash_ops;`
  - `DUMP_ON_KILL_COUNT` (macro, line 8) `#define DUMP_ON_KILL_COUNT`
  - `GROWING_SIZE_PERCENTILE` (macro, line 9) `#define GROWING_SIZE_PERCENTILE`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/psi-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-manager.h`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`

## src/oom/oomd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 25) `static int help(void)`
  - `parse_argv` (function, line 46) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 101) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/psi-util.h`, `src/include/musl/getopt.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/systemd/sd-event.h`

## src/oom/test-oomd-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enter_cgroup_root_cached` (function, line 31) `static int enter_cgroup_root_cached(void)`
  - `fork_and_sleep` (function, line 48) `static int fork_and_sleep(unsigned sleep_min, PidRef *ret)`
  - `setup_local_oomd_bus` (function, line 67) `static int setup_local_oomd_bus(sd_bus **ret_server, sd_bus **ret_client)`
  - `wait_for_killed_signal` (function, line 122) `static int wait_for_killed_signal(sd_bus *server, sd_bus *client, const char *cgroup_path, const ...`
  - `TEST` (function, line 164) `TEST(oomd_cgroup_kill)`
  - `ASSERT_OK_POSITIVE` (function, line 193) `ASSERT_OK_POSITIVE(oomd_cgroup_kill(
                                                   /* m= */ ...`
  - `TEST` (function, line 222) `TEST(oomd_cgroup_kill_signal_reason)`
  - `ASSERT_OK_POSITIVE` (function, line 252) `ASSERT_OK_POSITIVE(oomd_cgroup_kill(&m, &(OomdCGroupContext)`
  - `TEST` (function, line 270) `TEST(oomd_cgroup_context_acquire_and_insert)`
  - `TEST` (function, line 325) `TEST(oomd_update_cgroup_contexts_between_hashmaps)`
  - `TEST` (function, line 380) `TEST(oomd_system_context_acquire)`
  - `TEST` (function, line 418) `TEST(oomd_pressure_above)`
  - `TEST` (function, line 469) `TEST(oomd_mem_and_swap_free_below)`
  - `TEST` (function, line 498) `TEST(oomd_sort_cgroups)`
  - `TEST` (function, line 585) `TEST(oomd_fetch_cgroup_oom_preference)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/socket.h`, `src/oom/oomd-manager.h`, `src/oom/oomd-util.h`, `src/shared/cgroup-setup.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`
