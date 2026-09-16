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
  - `pager_open` (function, line 23) `pager_open(arg_pager_flags);`
  - `printf` (function, line 29) `printf("%1$s [OPTIONS...] COMMAND ...\n\n" "%2$sManage or inspect the userspace OOM killer.%3$s\n" "\n%4$sCommands:%5$s\n" " dump Output the current state of systemd-oomd\n" "\n%4$sOptions:%5$s\n" " -`
  - `bus_message_dump_fd` (function, line 68) `return bus_message_dump_fd(reply);`
  - `assert` (function, line 86) `assert(argc >= 0);`
  - `version` (function, line 96) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 106) `default: assert_not_reached();`
  - `log_setup` (function, line 122) `log_setup();`
  - `dispatch_verb` (function, line 128) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 131) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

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
  - `assert` (function, line 58) `assert(m);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager.h`, `src/shared/conf-parser.h`

## src/oom/oomd-conf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (type_alias, line 3) `typedef struct Manager Manager;`
  - `manager_set_defaults` (function, line 5) `void manager_set_defaults(Manager *m);`
  - `manager_parse_config_file` (function, line 7) `void manager_parse_config_file(Manager *m);`
- Imported by: `src/oom/oomd-conf.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-manager.h`, `src/oom/oomd.c`

## src/oom/oomd-manager-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_method_dump_by_fd` (function, line 11) `static int bus_method_dump_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *error)`
  - `assert` (function, line 17) `assert(message);`
  - `sd_bus_reply_method_return` (function, line 27) `return sd_bus_reply_method_return(message, "h", fd);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/memfd-util.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-object.h`, `src/systemd/sd-bus.h`

## src/oom/oomd-manager-bus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `manager_object` (variable, line 5) `extern const BusObjectImplementation manager_object;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd.c`

## src/oom/oomd-manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ManagedOOMMessage` (struct, line 32)
  - `mode` (type_alias, line 31) `typedef struct ManagedOOMMessage { ManagedOOMMode mode;`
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
  - `assert` (function, line 41) `assert(message);`
  - `free` (function, line 42) `free(message->path);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 45) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_managed_oom_mode, ManagedOOMMode, managed_oom_mode_from_string);`
  - `log_debug_errno` (function, line 92) `log_debug_errno(r, "Failed to get cgroup %s owner uid: %m", message.path);`
  - `hashmap_isempty` (function, line 144) `hashmap_isempty(m->monitored_swap_cgroup_contexts) ? SD_EVENT_OFF : SD_EVENT_ON);`
  - `log_debug` (function, line 179) `log_debug("Error getting ManagedOOM cgroups: %s", error_id);`
  - `log_error_errno` (function, line 185) `log_error_errno(r, "Failed to get varlink peer uid: %m");`
  - `hashmap_free` (function, line 278) `hashmap_free(*monitored_cgroups);`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 321) `oomd_update_cgroup_contexts_between_hashmaps(*candidates, new_candidates);`
  - `sd_varlink_server_unref` (function, line 637) `sd_varlink_server_unref(m->varlink_server);`
  - `sd_varlink_close_unref` (function, line 639) `sd_varlink_close_unref(m->varlink_client);`
  - `sd_event_source_unref` (function, line 640) `sd_event_source_unref(m->swap_context_event_source);`
  - `sd_event_unref` (function, line 642) `sd_event_unref(m->event);`
  - `sd_bus_flush_close_unref` (function, line 645) `sd_bus_flush_close_unref(m->bus);`
  - `set_free` (function, line 650) `set_free(m->kill_states);`
  - `mfree` (function, line 652) `return mfree(m);`
  - `manager_set_defaults` (function, line 660) `manager_set_defaults(m);`
  - `manager_parse_config_file` (function, line 662) `manager_parse_config_file(m);`
  - `fprintf` (function, line 838) `fprintf(f, "Dry Run: %s\n" "Swap Used Limit: " PERMYRIAD_AS_PERCENT_FORMAT_STR "\n" "Default Memory Pressure Limit: %lu.%02lu%%\n" "Default Memory Pressure Duration: %s\n" "System Context:\n", yes_no(`
  - `oomd_dump_system_context` (function, line 849) `oomd_dump_system_context(&m->system_context, f, "\t");`
  - `FOREACH_ARRAY` (function, line 856) `FOREACH_ARRAY(c, sorted, n) oomd_dump_swap_cgroup_context(*c, f, "\t");`
  - `memstream_finalize` (function, line 867) `return memstream_finalize(&ms, ret, NULL);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/constants.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/memstream-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/percent-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/varlink-io.systemd.oom.h`, `src/shared/varlink-io.systemd.service.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`

## src/oom/oomd-manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Manager` (struct, line 28)
  - `manager_free` (function, line 62) `Manager* manager_free(Manager *m);`
  - `manager_new` (function, line 65) `int manager_new(Manager **ret);`
  - `manager_start` (function, line 67) `int manager_start(Manager *m, bool dry_run, int fd);`
  - `manager_get_dump_string` (function, line 69) `int manager_get_dump_string(Manager *m, char **ret);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 71) `CONFIG_PARSER_PROTOTYPE(config_parse_oomd_default);`
  - `SWAP_INTERVAL_USEC` (macro, line 10) `#define SWAP_INTERVAL_USEC`
  - `MEM_PRESSURE_INTERVAL_USEC` (macro, line 12) `#define MEM_PRESSURE_INTERVAL_USEC`
  - `DEFAULT_MEM_PRESSURE_DURATION_USEC` (macro, line 18) `#define DEFAULT_MEM_PRESSURE_DURATION_USEC`
  - `DEFAULT_MEM_PRESSURE_LIMIT_PERCENT` (macro, line 19) `#define DEFAULT_MEM_PRESSURE_LIMIT_PERCENT`
  - `DEFAULT_SWAP_USED_LIMIT_PERCENT` (macro, line 20) `#define DEFAULT_SWAP_USED_LIMIT_PERCENT`
  - `THRESHOLD_SWAP_USED_PERCENT` (macro, line 23) `#define THRESHOLD_SWAP_USED_PERCENT`
  - `RECLAIM_DURATION_USEC` (macro, line 24) `#define RECLAIM_DURATION_USEC`
  - `POST_ACTION_DELAY_USEC` (macro, line 26) `#define POST_ACTION_DELAY_USEC`
- Depends on: `src/oom/oomd-conf.h`, `src/oom/oomd-util.h`, `src/shared/conf-parser-forward.h`, `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-conf.c`, `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`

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
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 34) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( oomd_cgroup_ctx_hash_ops, char, path_hash_func, path_compare, OomdCGroupContext, oomd_cgroup_context_unref);`
  - `log_debug` (function, line 44) `log_debug("oomd attempting to kill " PID_FMT " with %s", pid->pid, signal_to_string(sig));`
  - `assert` (function, line 53) `assert(path);`
  - `xsprintf` (function, line 69) `xsprintf(buf, "%"PRIu64, curr_count + num_procs_killed);`
  - `free` (function, line 81) `free(ctx->path);`
  - `mfree` (function, line 83) `return mfree(ctx);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 85) `DEFINE_TRIVIAL_REF_UNREF_FUNC(OomdCGroupContext, oomd_cgroup_context, oomd_cgroup_context_free);`
  - `typesafe_qsort` (function, line 240) `typesafe_qsort(sorted, k, compare_func);`
  - `set_free` (function, line 303) `set_free(ks->links);`
  - `set_remove` (function, line 305) `set_remove(ks->manager->kill_states, ks);`
  - `oomd_cgroup_context_unref` (function, line 307) `oomd_cgroup_context_unref(ks->ctx);`
  - `path_compare` (function, line 312) `return path_compare(a->ctx->path, b->ctx->path);`
  - `path_hash_func` (function, line 316) `path_hash_func(ks->ctx->path, state);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 318) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( oomd_kill_state_hash_ops, OomdKillState, oomd_kill_state_hash_func, oomd_kill_state_compare, oomd_kill_state_free);`
  - `log_info` (function, line 359) `else log_info("oomd prekill hook finished for cgroup %s", ks->ctx->path);`
  - `assert_se` (function, line 361) `assert_se(set_remove(ks->links, link) == link);`
  - `sd_varlink_unref` (function, line 364) `sd_varlink_unref(link);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 368) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(OomdKillState *, oomd_kill_state_remove, NULL);`
  - `log_debug_errno` (function, line 396) `log_debug_errno(r, "Socket '%s' is not connectible, probably stale, ignoring: %m", hook_path);`
  - `_cleanup_` (function, line 487) `_cleanup_(oomd_kill_state_removep) OomdKillState *ks = new(OomdKillState, 1);`
  - `void` (function, line 516) `typedef void (*dump_candidate_func)(const OomdCGroupContext *ctx, FILE *f, const char *prefix);`
  - `fprintf` (function, line 540) `fprintf(f, "Considered %zu cgroups for killing, top candidates were:\n", n);`
  - `dump_func` (function, line 544) `dump_func(c, f, "\t");`
  - `memstream_dump` (function, line 550) `return memstream_dump(LOG_INFO, &m);`
  - `TAKE_PTR` (function, line 801) `TAKE_PTR(curr_ctx);`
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
  - `compare_swap_usage` (function, line 97) `static inline int compare_swap_usage(OomdCGroupContext * const *c1, OomdCGroupContext * const *c2)`
  - `int` (function, line 18) `typedef int (oomd_compare_t)(OomdCGroupContext * const *, OomdCGroupContext * const *);`
  - `oomd_cgroup_context_ref` (function, line 51) `OomdCGroupContext *oomd_cgroup_context_ref(OomdCGroupContext *p);`
  - `oomd_cgroup_context_unref` (function, line 53) `OomdCGroupContext *oomd_cgroup_context_unref(OomdCGroupContext *p);`
  - `oomd_pressure_above` (function, line 65) `int oomd_pressure_above(Hashmap *h, Set **ret);`
  - `oomd_mem_available_below` (function, line 68) `bool oomd_mem_available_below(const OomdSystemContext *ctx, int threshold_permyriad);`
  - `oomd_swap_free_below` (function, line 71) `bool oomd_swap_free_below(const OomdSystemContext *ctx, int threshold_permyriad);`
  - `oomd_pgscan_rate` (function, line 74) `uint64_t oomd_pgscan_rate(const OomdCGroupContext *c);`
  - `assert` (function, line 81) `assert(c1);`
  - `CMP` (function, line 94) `return CMP((*c2)->current_memory_usage, (*c1)->current_memory_usage);`
  - `oomd_sort_cgroup_contexts` (function, line 114) `int oomd_sort_cgroup_contexts(Hashmap *h, oomd_compare_t compare_func, const char *prefix, OomdCGroupContext ***ret);`
  - `oomd_fetch_cgroup_oom_preference` (function, line 124) `int oomd_fetch_cgroup_oom_preference(OomdCGroupContext *ctx, const char *prefix);`
  - `oomd_cgroup_kill` (function, line 127) `int oomd_cgroup_kill(Manager *m, OomdCGroupContext *ctx, bool recurse, const char *reason);`
  - `oomd_cgroup_kill_mark` (function, line 128) `int oomd_cgroup_kill_mark(Manager *m, OomdCGroupContext *ctx, const char *reason);`
  - `oomd_select_by_pgscan_rate` (function, line 134) `int oomd_select_by_pgscan_rate(Hashmap *h, const char *prefix, OomdCGroupContext **ret_selected);`
  - `oomd_select_by_swap_usage` (function, line 135) `int oomd_select_by_swap_usage(Hashmap *h, uint64_t threshold_usage, OomdCGroupContext **ret_selected);`
  - `oomd_cgroup_context_acquire` (function, line 136) `int oomd_cgroup_context_acquire(const char *path, OomdCGroupContext **ret);`
  - `oomd_system_context_acquire` (function, line 138) `int oomd_system_context_acquire(const char *proc_meminfo_path, OomdSystemContext *ret);`
  - `oomd_insert_cgroup_context` (function, line 144) `int oomd_insert_cgroup_context(Hashmap *old_h, Hashmap *new_h, const char *path);`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 147) `void oomd_update_cgroup_contexts_between_hashmaps(Hashmap *old_h, Hashmap *curr_h);`
  - `oomd_dump_swap_cgroup_context` (function, line 148) `void oomd_dump_swap_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix);`
  - `oomd_dump_memory_pressure_cgroup_context` (function, line 150) `void oomd_dump_memory_pressure_cgroup_context(const OomdCGroupContext *ctx, FILE *f, const char *prefix);`
  - `oomd_dump_system_context` (function, line 151) `void oomd_dump_system_context(const OomdSystemContext *ctx, FILE *f, const char *prefix);`
  - `oomd_cgroup_ctx_hash_ops` (variable, line 10) `extern const struct hash_ops oomd_cgroup_ctx_hash_ops;`
  - `DUMP_ON_KILL_COUNT` (macro, line 7) `#define DUMP_ON_KILL_COUNT`
  - `GROWING_SIZE_PERCENTILE` (macro, line 9) `#define GROWING_SIZE_PERCENTILE`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/psi-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/oom/oomd-manager.h`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`

## src/oom/oomd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 100) `static int run(int argc, char *argv[])`
  - `printf` (function, line 32) `printf("%s [OPTIONS...]\n\n" "Run the userspace out-of-memory (OOM) killer.\n\n" " -h --help Show this help\n" " --version Show package version\n" " --dry-run Only print destructive actions instead of`
  - `assert` (function, line 62) `assert(argc >= 0);`
  - `version` (function, line 72) `case ARG_VERSION: return version();`
  - `bus_introspect_implementations` (function, line 79) `case ARG_BUS_INTROSPECT: return bus_introspect_implementations( stdout, optarg, BUS_IMPLEMENTATIONS(&manager_object, &log_control_object));`
  - `assert_not_reached` (function, line 89) `default: assert_not_reached();`
  - `log_setup` (function, line 108) `log_setup();`
  - `log_debug` (function, line 157) `log_debug("systemd-oomd started%s.", arg_dry_run ? " in dry run mode" : "");`
  - `DEFINE_MAIN_FUNCTION` (function, line 166) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/psi-util.h`, `src/include/musl/getopt.h`, `src/oom/oomd-conf.h`, `src/oom/oomd-manager-bus.h`, `src/oom/oomd-manager.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/systemd/sd-event.h`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 28) `STATIC_DESTRUCTOR_REGISTER(cgroup, freep);`
  - `log_tests_skipped_errno` (function, line 40) `log_tests_skipped_errno(r, "Failed to enter a test cgroup scope");`
  - `log_error` (function, line 57) `log_error("Child timed out waiting to be killed");`
  - `abort` (function, line 58) `abort();`
  - `sleep` (function, line 60) `sleep(1);`
  - `assert` (function, line 71) `assert(ret_server);`
  - `ASSERT_NOT_NULL` (function, line 173) `ASSERT_NOT_NULL(subcgroup = path_join(cgroup, "oomdkilltest"));`
  - `ASSERT_OK` (function, line 175) `ASSERT_OK(cg_trim(subcgroup, /* delete_root */ true));`
  - `ASSERT_STREQ` (function, line 200) `ASSERT_STREQ(v, i == 0 ? "1" : "2");`
  - `usleep_safe` (function, line 206) `usleep_safe(100 * USEC_PER_MSEC);`
  - `ASSERT_TRUE` (function, line 213) `ASSERT_TRUE(empty);`
  - `ASSERT_GT` (function, line 289) `ASSERT_GT(ctx->current_memory_usage, 0u);`
  - `ASSERT_EQ` (function, line 290) `ASSERT_EQ(ctx->memory_min, 0u);`
  - `ASSERT_NULL` (function, line 295) `ASSERT_NULL(ctx = oomd_cgroup_context_unref(ctx));`
  - `ASSERT_ERROR` (function, line 305) `ASSERT_ERROR(oomd_insert_cgroup_context(NULL, h1, cgroup), EEXIST);`
  - `oomd_update_cgroup_contexts_between_hashmaps` (function, line 360) `oomd_update_cgroup_contexts_between_hashmaps(h_old, h_new);`
  - `ASSERT_LT` (function, line 377) `ASSERT_LT(c_old->last_had_mem_reclaim, c_new->last_had_mem_reclaim);`
  - `ASSERT_OK_ZERO` (function, line 453) `ASSERT_OK_ZERO(oomd_pressure_above(h2, &t2));`
  - `ASSERT_FALSE` (function, line 476) `ASSERT_FALSE(oomd_mem_available_below(&ctx, 2000));`
  - `ASSERT_OK_EQ` (function, line 556) `ASSERT_OK_EQ(oomd_sort_cgroup_contexts(h, compare_swap_usage, NULL, &sorted_cgroups), 6);`
  - `ASSERT_PTR_EQ` (function, line 558) `ASSERT_PTR_EQ(sorted_cgroups[0], &ctx[1]);`
  - `ASSERT_FAIL` (function, line 618) `ASSERT_FAIL(oomd_fetch_cgroup_oom_preference(ctx, NULL));`
  - `DEFINE_TEST_MAIN` (function, line 661) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/socket.h`, `src/oom/oomd-manager.h`, `src/oom/oomd-util.h`, `src/shared/cgroup-setup.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`
