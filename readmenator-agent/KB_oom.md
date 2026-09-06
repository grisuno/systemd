# Subsystem: oom

## src/oom/oomctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 19) `static int help(void)`
  - `verb_help` (function, line 48) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_dump_state` (function, line 52) `static int verb_dump_state(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 71) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 113) `static int run(int argc, char* argv[])`

## src/oom/oomd-conf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `config_parse_duration` (function, line 10) `static int config_parse_duration(
                const char *unit,
                const char *f...`
  - `manager_set_defaults` (function, line 55) `void manager_set_defaults(Manager *m)`
  - `manager_parse_config_file` (function, line 68) `void manager_parse_config_file(Manager *m)`

## src/oom/oomd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/oom/oomd-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_method_dump_by_fd` (function, line 11) `static int bus_method_dump_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *error)`

## src/oom/oomd-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/oom/oomd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ManagedOOMMessage` (struct, line 32)
  - `managed_oom_message_destroy` (function, line 39) `static void managed_oom_message_destroy(ManagedOOMMessage *message)`
  - `process_managed_oom_message` (function, line 47) `static int process_managed_oom_message(Manager *m, uid_t uid, sd_json_variant *parameters)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 69) `JSON_VARIANT_ARRAY_FOREACH(c, cgroups)`
  - `process_managed_oom_request` (function, line 150) `static int process_managed_oom_request(
                sd_varlink *link,
                sd_json...`
  - `process_managed_oom_reply` (function, line 166) `static int process_managed_oom_reply(
                sd_varlink *link,
                sd_json_v...`
  - `recursively_get_cgroup_context` (function, line 205) `static int recursively_get_cgroup_context(Hashmap *new_h, const char *path)`
  - `update_monitored_cgroup_contexts` (function, line 258) `static int update_monitored_cgroup_contexts(Hashmap **monitored_cgroups)`
  - `HASHMAP_FOREACH` (function, line 269) `HASHMAP_FOREACH(ctx, *monitored_cgroups)`
  - `get_monitored_cgroup_contexts_candidates` (function, line 284) `static int get_monitored_cgroup_contexts_candidates(Hashmap *monitored_cgroups, Hashmap **ret_can...`
  - `HASHMAP_FOREACH` (function, line 296) `HASHMAP_FOREACH(ctx, monitored_cgroups)`
  - `update_monitored_cgroup_contexts_candidates` (function, line 309) `static int update_monitored_cgroup_contexts_candidates(Hashmap *monitored_cgroups, Hashmap **cand...`
  - `acquire_managed_oom_connect` (function, line 329) `static int acquire_managed_oom_connect(Manager *m)`
  - `monitor_swap_contexts_handler` (function, line 360) `static int monitor_swap_contexts_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `kill` (function, line 388) `* is only used to decide which cgroups to kill (and even then only the resource usages of its des...`
  - `clear_candidate_hashmapp` (function, line 439) `static void clear_candidate_hashmapp(Manager **m)`
  - `monitor_memory_pressure_contexts_handler` (function, line 444) `static int monitor_memory_pressure_contexts_handler(sd_event_source *s, uint64_t usec, void *user...`
  - `SET_FOREACH` (function, line 500) `SET_FOREACH(t, targets)`
  - `HASHMAP_FOREACH` (function, line 565) `HASHMAP_FOREACH(c, m->monitored_mem_pressure_cgroup_contexts)`
  - `monitor_swap_contexts` (function, line 584) `static int monitor_swap_contexts(Manager *m)`
  - `monitor_memory_pressure_contexts` (function, line 609) `static int monitor_memory_pressure_contexts(Manager *m)`
  - `manager_free` (function, line 634) `Manager* manager_free(Manager *m)`
  - `manager_dispatch_reload_signal` (function, line 655) `static int manager_dispatch_reload_signal(sd_event_source *s, const struct signalfd_siginfo *si, ...`
  - `manager_new` (function, line 667) `int manager_new(Manager **ret)`
  - `manager_connect_bus` (function, line 710) `static int manager_connect_bus(Manager *m)`
  - `manager_varlink_init` (function, line 739) `static int manager_varlink_init(Manager *m, int fd)`
  - `manager_start` (function, line 784) `int manager_start(
                Manager *m,
                bool dry_run,
                int fd)`
  - `manager_get_dump_string` (function, line 818) `int manager_get_dump_string(Manager *m, char **ret)`

## src/oom/oomd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 28)
  - `SWAP_INTERVAL_USEC` (macro, line 10)
  - `MEM_PRESSURE_INTERVAL_USEC` (macro, line 12)
  - `DEFAULT_MEM_PRESSURE_DURATION_USEC` (macro, line 18)
  - `DEFAULT_MEM_PRESSURE_LIMIT_PERCENT` (macro, line 19)
  - `DEFAULT_SWAP_USED_LIMIT_PERCENT` (macro, line 20)
  - `THRESHOLD_SWAP_USED_PERCENT` (macro, line 23)
  - `RECLAIM_DURATION_USEC` (macro, line 24)
  - `POST_ACTION_DELAY_USEC` (macro, line 26)

## src/oom/oomd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `OomdKillState` (struct, line 27)
  - `log_kill` (function, line 42) `static int log_kill(const PidRef *pid, int sig, void *userdata)`
  - `increment_oomd_xattr` (function, line 47) `static int increment_oomd_xattr(const char *path, const char *xattr, uint64_t num_procs_killed)`
  - `oomd_cgroup_context_free` (function, line 77) `static OomdCGroupContext *oomd_cgroup_context_free(OomdCGroupContext *ctx)`
  - `oomd_pressure_above` (function, line 87) `int oomd_pressure_above(Hashmap *h, Set **ret)`
  - `HASHMAP_FOREACH_KEY` (function, line 100) `HASHMAP_FOREACH_KEY(ctx, key, h)`
  - `oomd_pgscan_rate` (function, line 126) `uint64_t oomd_pgscan_rate(const OomdCGroupContext *c)`
  - `oomd_mem_available_below` (function, line 143) `bool oomd_mem_available_below(const OomdSystemContext *ctx, int threshold_permyriad)`
  - `oomd_swap_free_below` (function, line 153) `bool oomd_swap_free_below(const OomdSystemContext *ctx, int threshold_permyriad)`
  - `oomd_fetch_cgroup_oom_preference` (function, line 163) `int oomd_fetch_cgroup_oom_preference(OomdCGroupContext *ctx, const char *prefix)`
  - `oomd_sort_cgroup_contexts` (function, line 211) `int oomd_sort_cgroup_contexts(Hashmap *h, oomd_compare_t compare_func, const char *prefix, OomdCG...`
  - `HASHMAP_FOREACH` (function, line 225) `HASHMAP_FOREACH(item, h)`
  - `oomd_cgroup_kill` (function, line 248) `int oomd_cgroup_kill(Manager *m, OomdCGroupContext *ctx, bool recurse, const char *reason)`
  - `oomd_kill_state_free` (function, line 297) `static void oomd_kill_state_free(OomdKillState *ks)`
  - `oomd_kill_state_compare` (function, line 310) `static int oomd_kill_state_compare(const OomdKillState *a, const OomdKillState *b)`
  - `oomd_kill_state_hash_func` (function, line 314) `static void oomd_kill_state_hash_func(const OomdKillState *ks, struct siphash *state)`
  - `oomd_kill_state_remove` (function, line 330) `static void oomd_kill_state_remove(OomdKillState *ks)`
  - `prekill_callback` (function, line 344) `static int prekill_callback(
                sd_varlink *link,
                sd_json_variant *p...`
  - `send_prekill_message` (function, line 370) `static int send_prekill_message(
                const char *basename,
                sd_json_va...`
  - `oomd_cgroup_kill_mark` (function, line 428) `* the callback set up by the cleanup handler in oomd_cgroup_kill_mark(). */
static int oomd_preki...`
  - `FOREACH_DIRENT` (function, line 456) `FOREACH_DIRENT(de, d, return -errno)`
  - `oomd_cgroup_kill_mark` (function, line 469) `int oomd_cgroup_kill_mark(Manager *m, OomdCGroupContext *ctx, const char *reason)`
  - `dump_kill_candidates` (function, line 518) `static int dump_kill_candidates(
                OomdCGroupContext *sorted[],
                siz...`
  - `FOREACH_ARRAY` (function, line 542) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_select_by_pgscan_rate` (function, line 553) `int oomd_select_by_pgscan_rate(Hashmap *h, const char *prefix, OomdCGroupContext **ret_selected)`
  - `FOREACH_ARRAY` (function, line 564) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_select_by_swap_usage` (function, line 587) `int oomd_select_by_swap_usage(Hashmap *h, uint64_t threshold_usage, OomdCGroupContext **ret_selec...`
  - `FOREACH_ARRAY` (function, line 601) `FOREACH_ARRAY(i, sorted, n)`
  - `oomd_cgroup_context_acquire` (function, line 624) `int oomd_cgroup_context_acquire(const char *path, OomdCGroupContext **ret)`
  - `oomd_system_context_acquire` (function, line 693) `int oomd_system_context_acquire(const char *proc_meminfo_path, OomdSystemContext *ret)`
  - `oomd_insert_cgroup_context` (function, line 769) `int oomd_insert_cgroup_context(Hashmap *old_h, Hashmap *new_h, const char *path)`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 805) `void oomd_update_cgroup_contexts_between_hashmaps(Hashmap *old_h, Hashmap *curr_h)`
  - `HASHMAP_FOREACH` (function, line 811) `HASHMAP_FOREACH(ctx, curr_h)`
  - `oomd_dump_swap_cgroup_context` (function, line 829) `void oomd_dump_swap_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix)`
  - `oomd_dump_memory_pressure_cgroup_context` (function, line 847) `void oomd_dump_memory_pressure_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *...`
  - `oomd_dump_system_context` (function, line 879) `void oomd_dump_system_context(const OomdSystemContext *ctx, FILE *f, const char *prefix)`

## src/oom/oomd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 13)
  - `OomdCGroupContext` (struct, line 21)
  - `OomdSystemContext` (struct, line 45)
  - `compare_pgscan_rate_and_memory_usage` (function, line 78) `static inline int compare_pgscan_rate_and_memory_usage(OomdCGroupContext * const *c1, OomdCGroupC...`
  - `compare_swap_usage` (function, line 97) `static inline int compare_swap_usage(OomdCGroupContext * const *c1, OomdCGroupContext * const *c2)`
  - `DUMP_ON_KILL_COUNT` (macro, line 7)
  - `GROWING_SIZE_PERCENTILE` (macro, line 9)

## src/oom/oomd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 100) `static int run(int argc, char *argv[])`

## src/oom/test-oomd-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enter_cgroup_root_cached` (function, line 30) `static int enter_cgroup_root_cached(void)`
  - `fork_and_sleep` (function, line 47) `static int fork_and_sleep(unsigned sleep_min, PidRef *ret)`
  - `setup_local_oomd_bus` (function, line 66) `static int setup_local_oomd_bus(sd_bus **ret_server, sd_bus **ret_client)`
  - `wait_for_killed_signal` (function, line 121) `static int wait_for_killed_signal(sd_bus *server, sd_bus *client, const char *cgroup_path, const ...`
  - `TEST` (function, line 163) `TEST(oomd_cgroup_kill)`
  - `ASSERT_OK_POSITIVE` (function, line 192) `ASSERT_OK_POSITIVE(oomd_cgroup_kill(
                                                   /* m= */ ...`
  - `TEST` (function, line 221) `TEST(oomd_cgroup_kill_signal_reason)`
  - `ASSERT_OK_POSITIVE` (function, line 251) `ASSERT_OK_POSITIVE(oomd_cgroup_kill(&m, &(OomdCGroupContext)`
  - `TEST` (function, line 269) `TEST(oomd_cgroup_context_acquire_and_insert)`
  - `TEST` (function, line 324) `TEST(oomd_update_cgroup_contexts_between_hashmaps)`
  - `TEST` (function, line 379) `TEST(oomd_system_context_acquire)`
  - `TEST` (function, line 417) `TEST(oomd_pressure_above)`
  - `TEST` (function, line 468) `TEST(oomd_mem_and_swap_free_below)`
  - `TEST` (function, line 497) `TEST(oomd_sort_cgroups)`
  - `TEST` (function, line 584) `TEST(oomd_fetch_cgroup_oom_preference)`
