# Subsystem: sd-event

## src/libsystemd/sd-event/event-source.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_event_source` (struct, line 48)
  - `clock_data` (struct, line 151)
  - `signal_data` (struct, line 169)
  - `inode_data` (struct, line 183)
  - `inotify_data` (struct, line 217)
  - `EventSourceType` (enum, line 14)
  - `WakeupType` (enum, line 35)
  - `InodeData` (type_alias, line 44) `typedef struct inode_data InodeData;`
  - `InotifyData` (type_alias, line 46) `typedef struct inotify_data InotifyData;`
- Depends on: `src/basic/inotify-util.h`, `src/basic/list.h`, `src/basic/ratelimit.h`, `src/include/override/signal.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-event.h`
- Imported by: `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`

## src/libsystemd/sd-event/event-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `event_reset_time` (function, line 23) `int event_reset_time(
                sd_event *e,
                sd_event_source **s,
         ...`
  - `event_reset_time_relative` (function, line 100) `int event_reset_time_relative(
                sd_event *e,
                sd_event_source **s,
...`
  - `event_add_time_change` (function, line 129) `int event_add_time_change(sd_event *e, sd_event_source **ret, sd_event_io_handler_t callback, voi...`
  - `event_add_child_pidref` (function, line 167) `int event_add_child_pidref(
                sd_event *e,
                sd_event_source **ret,
 ...`
  - `event_source_get_child_pidref` (function, line 214) `int event_source_get_child_pidref(sd_event_source *s, PidRef *ret)`
  - `event_dual_timestamp_now` (function, line 238) `dual_timestamp* event_dual_timestamp_now(sd_event *e, dual_timestamp *ts)`
  - `event_source_unref_many` (function, line 247) `void event_source_unref_many(sd_event_source **array, size_t n)`
  - `event_forward_signal_callback` (function, line 254) `static int event_forward_signal_callback(sd_event_source *s, const struct signalfd_siginfo *ssi, ...`
  - `event_forward_signal_destroy` (function, line 278) `static void event_forward_signal_destroy(void *userdata)`
  - `event_forward_signals` (function, line 283) `int event_forward_signals(
                sd_event *e,
                sd_event_source *child,
 ...`
  - `FOREACH_ARRAY` (function, line 314) `FOREACH_ARRAY(sig, signals, n_signals)`
  - `SI_FLAG_FORWARD` (macro, line 15) `#define SI_FLAG_FORWARD`
  - `SI_FLAG_POSITIVE` (macro, line 16) `#define SI_FLAG_POSITIVE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-event.h`

## src/libsystemd/sd-event/event-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `event_source_disable` (function, line 32) `static inline int event_source_disable(sd_event_source *s)`
  - `event_reset_time` (function, line 10) `int event_reset_time( sd_event *e, sd_event_source **s, clockid_t clock, uint64_t usec, uint64_t accuracy, sd_event_time_handler_t callback, void *userdata, int64_t priority, const char *description, `
  - `event_reset_time_relative` (function, line 21) `int event_reset_time_relative( sd_event *e, sd_event_source **s, clockid_t clock, uint64_t usec, uint64_t accuracy, sd_event_time_handler_t callback, void *userdata, int64_t priority, const char *desc`
  - `event_add_time_change` (function, line 36) `int event_add_time_change(sd_event *e, sd_event_source **ret, sd_event_io_handler_t callback, void *userdata);`
  - `event_add_child_pidref` (function, line 38) `int event_add_child_pidref(sd_event *e, sd_event_source **ret, const PidRef *pid, int options, sd_event_child_handler_t callback, void *userdata);`
  - `event_source_get_child_pidref` (function, line 40) `int event_source_get_child_pidref(sd_event_source *s, PidRef *ret);`
  - `event_dual_timestamp_now` (function, line 42) `dual_timestamp* event_dual_timestamp_now(sd_event *e, dual_timestamp *ts);`
  - `event_source_unref_many` (function, line 44) `void event_source_unref_many(sd_event_source **array, size_t n);`
  - `event_forward_signals` (function, line 46) `int event_forward_signals(sd_event *e, sd_event_source *child, const int *signals, size_t n_signals, sd_event_source ***ret_sources, size_t *ret_n_sources);`
  - `event_source_hash_ops` (variable, line 8) `extern const struct hash_ops event_source_hash_ops;`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-event.h`
- Imported by: `src/core/manager.c`, `src/core/path.c`, `src/home/homed-home.c`, `src/import/importd.c`, `src/journal/journald-manager.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/test-event.c`, `src/login/logind-brightness.c`, `src/login/logind-dbus.c`, `src/login/logind-wall.c`, `src/machine/operation.c`, `src/mountfsd/mountfsd-manager.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-route.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-wwan-bus.c`, `src/notify/notify.c`, `src/nsresourced/nsresourced-manager.c`, `src/portable/portabled-operation.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-manager.c`, `src/run/run.c`, `src/shared/fork-notify.c`, `src/socket-proxy/socket-proxyd.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/test/test-execute.c`, `src/test/test-mempress.c`, `src/test/test-notify-recv.c`, `src/timesync/timesyncd-manager.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-wait.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/libsystemd/sd-event/sd-event.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_event` (struct, line 109)
  - `EVENT_SOURCE_WATCH_PIDFD` (function, line 47) `static bool EVENT_SOURCE_WATCH_PIDFD(const sd_event_source *s)`
  - `event_source_is_online` (function, line 54) `static bool event_source_is_online(sd_event_source *s)`
  - `event_source_is_offline` (function, line 59) `static bool event_source_is_offline(sd_event_source *s)`
  - `event_resolve` (function, line 188) `static sd_event* event_resolve(sd_event *e)`
  - `pending_prioq_compare` (function, line 192) `static int pending_prioq_compare(const void *a, const void *b)`
  - `prepare_prioq_compare` (function, line 218) `static int prepare_prioq_compare(const void *a, const void *b)`
  - `time_event_source_next` (function, line 246) `static usec_t time_event_source_next(const sd_event_source *s)`
  - `time_event_source_latest` (function, line 267) `static usec_t time_event_source_latest(const sd_event_source *s)`
  - `event_source_timer_candidate` (function, line 285) `static bool event_source_timer_candidate(const sd_event_source *s)`
  - `time_prioq_compare` (function, line 293) `static int time_prioq_compare(const void *a, const void *b, usec_t (*time_func)(const sd_event_so...`
  - `earliest_time_prioq_compare` (function, line 311) `static int earliest_time_prioq_compare(const void *a, const void *b)`
  - `latest_time_prioq_compare` (function, line 315) `static int latest_time_prioq_compare(const void *a, const void *b)`
  - `exit_prioq_compare` (function, line 319) `static int exit_prioq_compare(const void *a, const void *b)`
  - `free_clock_data` (function, line 335) `static void free_clock_data(struct clock_data *d)`
  - `event_free` (function, line 344) `static sd_event* event_free(sd_event *e)`
  - `sd_event_new` (function, line 389) `_public_ int sd_event_new(sd_event** ret)`
  - `sd_event_ref` (function, line 449) `_public_ sd_event* sd_event_ref(sd_event *e)`
  - `sd_event_unref` (function, line 460) `_public_ sd_event* sd_event_unref(sd_event *e)`
  - `sd_event_source_disable_unref` (function, line 476) `_public_ sd_event_source* sd_event_source_disable_unref(sd_event_source *s)`
  - `source_io_unregister` (function, line 487) `static void source_io_unregister(sd_event_source *s)`
  - `source_io_register` (function, line 504) `static int source_io_register(
                sd_event_source *s,
                int enabled,
 ...`
  - `source_child_pidfd_unregister` (function, line 528) `static void source_child_pidfd_unregister(sd_event_source *s)`
  - `source_child_pidfd_register` (function, line 546) `static int source_child_pidfd_register(sd_event_source *s, int enabled)`
  - `source_memory_pressure_unregister` (function, line 567) `static void source_memory_pressure_unregister(sd_event_source *s)`
  - `source_memory_pressure_register` (function, line 584) `static int source_memory_pressure_register(sd_event_source *s, int enabled)`
  - `source_memory_pressure_add_to_write_list` (function, line 604) `static void source_memory_pressure_add_to_write_list(sd_event_source *s)`
  - `source_memory_pressure_remove_from_write_list` (function, line 615) `static void source_memory_pressure_remove_from_write_list(sd_event_source *s)`
  - `event_source_type_to_clock` (function, line 626) `static clockid_t event_source_type_to_clock(EventSourceType t)`
  - `clock_to_event_source_type` (function, line 650) `static EventSourceType clock_to_event_source_type(clockid_t clock)`
  - `event_get_clock_data` (function, line 674) `static struct clock_data* event_get_clock_data(sd_event *e, EventSourceType t)`
  - `event_free_signal_data` (function, line 699) `static void event_free_signal_data(sd_event *e, struct signal_data *d)`
  - `event_make_signal_data` (function, line 710) `static int event_make_signal_data(
                sd_event *e,
                int sig,
        ...`
  - `event_unmask_signal_data` (function, line 801) `static void event_unmask_signal_data(sd_event *e, struct signal_data *d, int sig)`
  - `event_gc_signal_data` (function, line 829) `static void event_gc_signal_data(sd_event *e, const int64_t *priority, int sig)`
  - `event_source_pp_prioq_reshuffle` (function, line 874) `static void event_source_pp_prioq_reshuffle(sd_event_source *s)`
  - `event_source_time_prioq_reshuffle` (function, line 887) `static void event_source_time_prioq_reshuffle(sd_event_source *s)`
  - `event_source_time_prioq_remove` (function, line 908) `static void event_source_time_prioq_remove(
                sd_event_source *s,
                s...`
  - `source_disconnect` (function, line 921) `static void source_disconnect(sd_event_source *s)`
  - `source_free` (function, line 1078) `static sd_event_source* source_free(sd_event_source *s)`
  - `source_set_pending` (function, line 1127) `static int source_set_pending(sd_event_source *s, bool b)`
  - `source_new` (function, line 1176) `static sd_event_source* source_new(sd_event *e, bool floating, EventSourceType type)`
  - `io_exit_callback` (function, line 1229) `static int io_exit_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `sd_event_add_io` (function, line 1235) `_public_ int sd_event_add_io(
                sd_event *e,
                sd_event_source **ret,...`
  - `initialize_perturb` (function, line 1278) `static void initialize_perturb(sd_event *e)`
  - `event_setup_timer_fd` (function, line 1296) `static int event_setup_timer_fd(
                sd_event *e,
                struct clock_data *...`
  - `time_exit_callback` (function, line 1327) `static int time_exit_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `setup_clock_data` (function, line 1333) `static int setup_clock_data(sd_event *e, struct clock_data *d, clockid_t clock)`
  - `event_source_time_prioq_put` (function, line 1355) `static int event_source_time_prioq_put(
                sd_event_source *s,
                struc...`
  - `sd_event_add_time` (function, line 1380) `_public_ int sd_event_add_time(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_add_time_relative` (function, line 1438) `_public_ int sd_event_add_time_relative(
                sd_event *e,
                sd_event_so...`
  - `signal_exit_callback` (function, line 1463) `static int signal_exit_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *user...`
  - `sd_event_add_signal` (function, line 1469) `_public_ int sd_event_add_signal(
                sd_event *e,
                sd_event_source **...`
  - `child_exit_callback` (function, line 1567) `static int child_exit_callback(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `verify_sigchld` (function, line 1573) `static int verify_sigchld(int options)`
  - `sd_event_add_child` (function, line 1600) `_public_ int sd_event_add_child(
                sd_event *e,
                sd_event_source **r...`
  - `sd_event_add_child_pidfd` (function, line 1681) `_public_ int sd_event_add_child_pidfd(
                sd_event *e,
                sd_event_sour...`
  - `generic_exit_callback` (function, line 1758) `static int generic_exit_callback(sd_event_source *s, void *userdata)`
  - `sd_event_add_defer` (function, line 1764) `_public_ int sd_event_add_defer(
                sd_event *e,
                sd_event_source **r...`
  - `sd_event_add_post` (function, line 1800) `_public_ int sd_event_add_post(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_add_exit` (function, line 1837) `_public_ int sd_event_add_exit(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_trim_memory` (function, line 1876) `_public_ int sd_event_trim_memory(void)`
  - `memory_pressure_callback` (function, line 1913) `static int memory_pressure_callback(sd_event_source *s, void *userdata)`
  - `sd_event_add_memory_pressure` (function, line 1920) `_public_ int sd_event_add_memory_pressure(
                sd_event *e,
                sd_event_...`
  - `event_free_inotify_data` (function, line 2112) `static void event_free_inotify_data(sd_event *e, InotifyData *d)`
  - `event_make_inotify_data` (function, line 2139) `static int event_make_inotify_data(sd_event *e, int64_t priority, InotifyData **ret)`
  - `inode_data_compare` (function, line 2196) `static int inode_data_compare(const InodeData *x, const InodeData *y)`
  - `inode_data_hash_func` (function, line 2209) `static void inode_data_hash_func(const InodeData *d, struct siphash *state)`
  - `event_free_inode_data` (function, line 2218) `static void event_free_inode_data(sd_event *e, InodeData *d)`
  - `event_gc_inotify_data` (function, line 2254) `static void event_gc_inotify_data(sd_event *e, InotifyData *d)`
  - `event_gc_inode_data` (function, line 2275) `static void event_gc_inode_data(sd_event *e, InodeData *d)`
  - `event_make_inode_data` (function, line 2292) `static int event_make_inode_data(
                sd_event *e,
                InotifyData *inoti...`
  - `inode_data_determine_mask` (function, line 2346) `static uint32_t inode_data_determine_mask(InodeData *d)`
  - `LIST_FOREACH` (function, line 2360) `LIST_FOREACH(inotify.by_inode_data, s, d->event_sources)`
  - `inode_data_realize_watch` (function, line 2371) `static int inode_data_realize_watch(sd_event *e, InodeData *d)`
  - `inotify_exit_callback` (function, line 2411) `static int inotify_exit_callback(sd_event_source *s, const struct inotify_event *event, void *use...`
  - `event_add_inotify_fd_internal` (function, line 2417) `static int event_add_inotify_fd_internal(
                sd_event *e,
                sd_event_s...`
  - `sd_event_add_inotify_fd` (function, line 2513) `_public_ int sd_event_add_inotify_fd(
                sd_event *e,
                sd_event_sourc...`
  - `sd_event_add_inotify` (function, line 2524) `_public_ int sd_event_add_inotify(
                sd_event *e,
                sd_event_source *...`
  - `event_source_free` (function, line 2555) `static sd_event_source* event_source_free(sd_event_source *s)`
  - `sd_event_source_set_description` (function, line 2577) `_public_ int sd_event_source_set_description(sd_event_source *s, const char *description)`
  - `sd_event_source_get_description` (function, line 2584) `_public_ int sd_event_source_get_description(sd_event_source *s, const char **ret)`
  - `sd_event_source_get_event` (function, line 2595) `_public_ sd_event* sd_event_source_get_event(sd_event_source *s)`
  - `sd_event_source_get_pending` (function, line 2602) `_public_ int sd_event_source_get_pending(sd_event_source *s)`
  - `sd_event_source_get_io_fd` (function, line 2611) `_public_ int sd_event_source_get_io_fd(sd_event_source *s)`
  - `sd_event_source_set_io_fd` (function, line 2619) `_public_ int sd_event_source_set_io_fd(sd_event_source *s, int fd)`
  - `sd_event_source_get_io_fd_own` (function, line 2654) `_public_ int sd_event_source_get_io_fd_own(sd_event_source *s)`
  - `sd_event_source_set_io_fd_own` (function, line 2662) `_public_ int sd_event_source_set_io_fd_own(sd_event_source *s, int own)`
  - `sd_event_source_get_io_events` (function, line 2671) `_public_ int sd_event_source_get_io_events(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_set_io_events` (function, line 2681) `_public_ int sd_event_source_set_io_events(sd_event_source *s, uint32_t events)`
  - `sd_event_source_get_io_revents` (function, line 2709) `_public_ int sd_event_source_get_io_revents(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_get_signal` (function, line 2722) `_public_ int sd_event_source_get_signal(sd_event_source *s)`
  - `sd_event_source_get_priority` (function, line 2730) `_public_ int sd_event_source_get_priority(sd_event_source *s, int64_t *ret)`
  - `sd_event_source_set_priority` (function, line 2739) `_public_ int sd_event_source_set_priority(sd_event_source *s, int64_t priority)`
  - `sd_event_source_get_enabled` (function, line 2848) `_public_ int sd_event_source_get_enabled(sd_event_source *s, int *ret)`
  - `event_source_offline` (function, line 2862) `static int event_source_offline(
                sd_event_source *s,
                int enabled,...`
  - `event_source_online` (function, line 2936) `static int event_source_online(
                sd_event_source *s,
                int enabled,
...`
  - `sd_event_source_set_enabled` (function, line 3042) `_public_ int sd_event_source_set_enabled(sd_event_source *s, int enabled)`
  - `sd_event_source_get_time` (function, line 3072) `_public_ int sd_event_source_get_time(sd_event_source *s, uint64_t *ret)`
  - `sd_event_source_set_time` (function, line 3082) `_public_ int sd_event_source_set_time(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_set_time_relative` (function, line 3100) `_public_ int sd_event_source_set_time_relative(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_get_time_accuracy` (function, line 3122) `_public_ int sd_event_source_get_time_accuracy(sd_event_source *s, uint64_t *ret)`
  - `sd_event_source_set_time_accuracy` (function, line 3132) `_public_ int sd_event_source_set_time_accuracy(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_get_time_clock` (function, line 3154) `_public_ int sd_event_source_get_time_clock(sd_event_source *s, clockid_t *ret)`
  - `sd_event_source_get_child_pid` (function, line 3164) `_public_ int sd_event_source_get_child_pid(sd_event_source *s, pid_t *ret)`
  - `sd_event_source_get_child_pidfd` (function, line 3174) `_public_ int sd_event_source_get_child_pidfd(sd_event_source *s)`
  - `sd_event_source_send_child_signal` (function, line 3182) `_public_ int sd_event_source_send_child_signal(sd_event_source *s, int sig, const siginfo_t *si, ...`
  - `sd_event_source_get_child_pidfd_own` (function, line 3202) `_public_ int sd_event_source_get_child_pidfd_own(sd_event_source *s)`
  - `sd_event_source_set_child_pidfd_own` (function, line 3211) `_public_ int sd_event_source_set_child_pidfd_own(sd_event_source *s, int own)`
  - `sd_event_source_get_child_process_own` (function, line 3221) `_public_ int sd_event_source_get_child_process_own(sd_event_source *s)`
  - `sd_event_source_set_child_process_own` (function, line 3229) `_public_ int sd_event_source_set_child_process_own(sd_event_source *s, int own)`
  - `sd_event_source_get_inotify_mask` (function, line 3238) `_public_ int sd_event_source_get_inotify_mask(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_get_inotify_path` (function, line 3248) `_public_ int sd_event_source_get_inotify_path(sd_event_source *s, const char **ret)`
  - `sd_event_source_set_prepare` (function, line 3264) `_public_ int sd_event_source_set_prepare(sd_event_source *s, sd_event_handler_t callback)`
  - `sd_event_source_get_userdata` (function, line 3296) `_public_ void* sd_event_source_get_userdata(sd_event_source *s)`
  - `sd_event_source_set_userdata` (function, line 3303) `_public_ void *sd_event_source_set_userdata(sd_event_source *s, void *userdata)`
  - `event_source_enter_ratelimited` (function, line 3315) `static int event_source_enter_ratelimited(sd_event_source *s)`
  - `event_source_leave_ratelimit` (function, line 3363) `static int event_source_leave_ratelimit(sd_event_source *s, bool run_callback)`
  - `sleep_between` (function, line 3429) `static usec_t sleep_between(sd_event *e, usec_t a, usec_t b)`
  - `event_arm_timer` (function, line 3509) `static int event_arm_timer(
                sd_event *e,
                struct clock_data *d)`
  - `process_io` (function, line 3567) `static int process_io(sd_event *e, sd_event_source *s, uint32_t revents)`
  - `flush_timer` (function, line 3586) `static int flush_timer(sd_event *e, int fd, uint32_t events, usec_t *next)`
  - `process_timer` (function, line 3612) `static int process_timer(
                sd_event *e,
                usec_t n,
                ...`
  - `process_child` (function, line 3658) `static int process_child(sd_event *e, int64_t threshold, int64_t *ret_min_priority)`
  - `here` (function, line 3682) `*
         * We do not reap the children here (by using WNOWAIT), this is only done after the eve...`
  - `process_pidfd` (function, line 3738) `static int process_pidfd(sd_event *e, sd_event_source *s, uint32_t revents)`
  - `process_signal` (function, line 3770) `static int process_signal(sd_event *e, struct signal_data *d, uint32_t events, int64_t *min_prior...`
  - `event_inotify_data_read` (function, line 3832) `static int event_inotify_data_read(sd_event *e, InotifyData *d, uint32_t revents, int64_t threshold)`
  - `event_inotify_data_drop` (function, line 3866) `static void event_inotify_data_drop(sd_event *e, InotifyData *d, size_t sz)`
  - `event_inotify_data_process` (function, line 3882) `static int event_inotify_data_process(sd_event *e, InotifyData *d)`
  - `HASHMAP_FOREACH` (function, line 3909) `HASHMAP_FOREACH(inode_data, d->inodes)
                                LIST_FOREACH(inotify.by_in...`
  - `LIST_FOREACH` (function, line 3944) `LIST_FOREACH(inotify.by_inode_data, s, inode_data->event_sources)`
  - `process_inotify` (function, line 3970) `static int process_inotify(sd_event *e)`
  - `LIST_FOREACH` (function, line 3975) `LIST_FOREACH(buffered, d, e->buffered_inotify_data_list)`
  - `process_memory_pressure` (function, line 3986) `static int process_memory_pressure(sd_event_source *s, uint32_t revents)`
  - `source_memory_pressure_write` (function, line 3998) `static int source_memory_pressure_write(sd_event_source *s)`
  - `source_memory_pressure_initiate_dispatch` (function, line 4058) `static int source_memory_pressure_initiate_dispatch(sd_event_source *s)`
  - `maybe_mark_post_sources_pending` (function, line 4095) `static int maybe_mark_post_sources_pending(EventSourceType t, sd_event *e)`
  - `SET_FOREACH` (function, line 4102) `SET_FOREACH(z, e->post_sources)`
  - `source_dispatch` (function, line 4114) `static int source_dispatch(sd_event_source *s)`
  - `event_prepare` (function, line 4290) `static int event_prepare(sd_event *e)`
  - `dispatch_exit` (function, line 4329) `static int dispatch_exit(sd_event *e)`
  - `event_next_pending` (function, line 4351) `static sd_event_source* event_next_pending(sd_event *e)`
  - `arm_watchdog` (function, line 4366) `static int arm_watchdog(sd_event *e)`
  - `process_watchdog` (function, line 4387) `static int process_watchdog(sd_event *e)`
  - `event_close_inode_data_fds` (function, line 4403) `static void event_close_inode_data_fds(sd_event *e)`
  - `event_memory_pressure_write_list` (function, line 4422) `static int event_memory_pressure_write_list(sd_event *e)`
  - `event_loop_idle` (function, line 4446) `static bool event_loop_idle(sd_event *e)`
  - `LIST_FOREACH` (function, line 4449) `LIST_FOREACH(sources, s, e->sources)`
  - `sd_event_prepare` (function, line 4468) `_public_ int sd_event_prepare(sd_event *e)`
  - `epoll_wait_usec` (function, line 4541) `static int epoll_wait_usec(
                int fd,
                struct epoll_event *events,
 ...`
  - `process_epoll` (function, line 4592) `static int process_epoll(sd_event *e, usec_t timeout, int64_t threshold, int64_t *ret_min_priority)`
  - `FOREACH_ARRAY` (function, line 4640) `FOREACH_ARRAY(i, e->event_queue, m)`
  - `sd_event_wait` (function, line 4707) `_public_ int sd_event_wait(sd_event *e, uint64_t timeout)`
  - `sd_event_dispatch` (function, line 4809) `_public_ int sd_event_dispatch(sd_event *e)`
  - `event_log_delays` (function, line 4837) `static void event_log_delays(sd_event *e)`
  - `FOREACH_ELEMENT` (function, line 4843) `FOREACH_ELEMENT(delay, e->delays)`
  - `sd_event_run` (function, line 4850) `_public_ int sd_event_run(sd_event *e, uint64_t timeout)`
  - `sd_event_loop` (function, line 4898) `_public_ int sd_event_loop(sd_event *e)`
  - `sd_event_get_fd` (function, line 4917) `_public_ int sd_event_get_fd(sd_event *e)`
  - `sd_event_get_state` (function, line 4925) `_public_ int sd_event_get_state(sd_event *e)`
  - `sd_event_get_exit_code` (function, line 4933) `_public_ int sd_event_get_exit_code(sd_event *e, int *ret)`
  - `sd_event_exit` (function, line 4946) `_public_ int sd_event_exit(sd_event *e, int code)`
  - `sd_event_now` (function, line 4958) `_public_ int sd_event_now(sd_event *e, clockid_t clock, uint64_t *ret)`
  - `sd_event_default` (function, line 4977) `_public_ int sd_event_default(sd_event **ret)`
  - `sd_event_get_tid` (function, line 5001) `_public_ int sd_event_get_tid(sd_event *e, pid_t *ret)`
  - `sd_event_set_watchdog` (function, line 5014) `_public_ int sd_event_set_watchdog(sd_event *e, int b)`
  - `sd_event_get_watchdog` (function, line 5066) `_public_ int sd_event_get_watchdog(sd_event *e)`
  - `sd_event_get_iteration` (function, line 5074) `_public_ int sd_event_get_iteration(sd_event *e, uint64_t *ret)`
  - `sd_event_source_set_destroy_callback` (function, line 5083) `_public_ int sd_event_source_set_destroy_callback(sd_event_source *s, sd_event_destroy_t callback)`
  - `sd_event_source_get_destroy_callback` (function, line 5092) `_public_ int sd_event_source_get_destroy_callback(sd_event_source *s, sd_event_destroy_t *ret)`
  - `sd_event_source_get_floating` (function, line 5102) `_public_ int sd_event_source_get_floating(sd_event_source *s)`
  - `sd_event_source_set_floating` (function, line 5109) `_public_ int sd_event_source_set_floating(sd_event_source *s, int b)`
  - `sd_event_source_get_exit_on_failure` (function, line 5132) `_public_ int sd_event_source_get_exit_on_failure(sd_event_source *s)`
  - `sd_event_source_set_exit_on_failure` (function, line 5140) `_public_ int sd_event_source_set_exit_on_failure(sd_event_source *s, int b)`
  - `sd_event_source_set_ratelimit` (function, line 5152) `_public_ int sd_event_source_set_ratelimit(sd_event_source *s, uint64_t interval, unsigned burst)`
  - `sd_event_source_set_ratelimit_expire_callback` (function, line 5172) `_public_ int sd_event_source_set_ratelimit_expire_callback(sd_event_source *s, sd_event_handler_t...`
  - `sd_event_source_get_ratelimit` (function, line 5180) `_public_ int sd_event_source_get_ratelimit(sd_event_source *s, uint64_t *ret_interval, unsigned *...`
  - `sd_event_source_is_ratelimited` (function, line 5200) `_public_ int sd_event_source_is_ratelimited(sd_event_source *s)`
  - `sd_event_source_leave_ratelimit` (function, line 5213) `_public_ int sd_event_source_leave_ratelimit(sd_event_source *s)`
  - `sd_event_set_signal_exit` (function, line 5234) `_public_ int sd_event_set_signal_exit(sd_event *e, int b)`
  - `sd_event_set_exit_on_idle` (function, line 5289) `_public_ int sd_event_set_exit_on_idle(sd_event *e, int b)`
  - `sd_event_get_exit_on_idle` (function, line 5297) `_public_ int sd_event_get_exit_on_idle(sd_event *e)`
  - `sd_event_source_set_memory_pressure_type` (function, line 5305) `_public_ int sd_event_source_set_memory_pressure_type(sd_event_source *s, const char *ty)`
  - `sd_event_source_set_memory_pressure_period` (function, line 5348) `_public_ int sd_event_source_set_memory_pressure_period(sd_event_source *s, uint64_t threshold_us...`
  - `epoll` (function, line 2090) `* fd to epoll (if we ignore this, then the watch won't work). Hence we'll not actually register the * fd with the epoll right-away. Instead, we just add the event source to a list of memory pressure *`
  - `open` (function, line 4014) `* open()!). This sucks hard, since we can only detect this kind of failure * so late. Let's make the best of it, and turn off the event source like we * do for failed event source handlers. */ log_deb`
  - `DEFAULT_ACCURACY_USEC` (macro, line 45) `#define DEFAULT_ACCURACY_USEC`
  - `EVENT_SOURCE_IS_TIME` (macro, line 83) `#define EVENT_SOURCE_IS_TIME(t)`
  - `EVENT_SOURCE_CAN_RATE_LIMIT` (macro, line 91) `#define EVENT_SOURCE_CAN_RATE_LIMIT(t)`
  - `EVENT_SOURCE_USES_TIME_PRIOQ` (macro, line 107) `#define EVENT_SOURCE_USES_TIME_PRIOQ(t)`
  - `PROTECT_EVENT` (macro, line 473) `#define PROTECT_EVENT(e)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/origin-id.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/psi-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/include/musl/malloc.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-source.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-messages.h`

## src/libsystemd/sd-event/test-event.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inotify_context` (struct, line 391)
  - `inotify_process_buffered_data_context` (struct, line 760)
  - `prepare_handler` (function, line 27) `static int prepare_handler(sd_event_source *s, void *userdata)`
  - `unref_handler` (function, line 35) `static int unref_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `io_handler` (function, line 41) `static int io_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `child_handler` (function, line 64) `static int child_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `signal_handler` (function, line 84) `static int signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `defer_handler` (function, line 136) `static int defer_handler(sd_event_source *s, void *userdata)`
  - `time_handler` (function, line 158) `static int time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `exit_handler` (function, line 180) `static int exit_handler(sd_event_source *s, void *userdata)`
  - `post_handler` (function, line 190) `static int post_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 198) `TEST(basic)`
  - `TEST` (function, line 307) `TEST(sd_event_now)`
  - `rtqueue_handler` (function, line 334) `static int rtqueue_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `TEST` (function, line 340) `TEST(rtqueue)`
  - `ASSERT_OK_ERRNO` (function, line 353) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+2, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 354) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+3, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 355) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGUSR2, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 356) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+3, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 357) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGUSR2, (union sigval)`
  - `maybe_exit` (function, line 399) `static void maybe_exit(sd_event_source *s, struct inotify_context *c)`
  - `inotify_handler` (function, line 422) `static int inotify_handler(sd_event_source *s, const struct inotify_event *ev, void *userdata)`
  - `delete_self_handler` (function, line 459) `static int delete_self_handler(sd_event_source *s, const struct inotify_event *ev, void *userdata)`
  - `test_inotify_one` (function, line 480) `static void test_inotify_one(unsigned n_create_events)`
  - `TEST` (function, line 541) `TEST(inotify)`
  - `pidfd_handler` (function, line 546) `static int pidfd_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `TEST` (function, line 565) `TEST(pidfd)`
  - `ratelimit_io_handler` (function, line 603) `static int ratelimit_io_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `ratelimit_time_handler` (function, line 609) `static int ratelimit_time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ratelimit_expired` (function, line 627) `static int ratelimit_expired(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 631) `TEST(ratelimit)`
  - `TEST` (function, line 708) `TEST(simple_timeout)`
  - `inotify_self_destroy_handler` (function, line 727) `static int inotify_self_destroy_handler(sd_event_source *s, const struct inotify_event *ev, void ...`
  - `TEST` (function, line 743) `TEST(inotify_self_destroy)`
  - `inotify_process_buffered_data_handler` (function, line 765) `static int inotify_process_buffered_data_handler(sd_event_source *s, const struct inotify_event *...`
  - `TEST` (function, line 778) `TEST(inotify_process_buffered_data)`
  - `inotify_handler_issue_38265` (function, line 812) `static int inotify_handler_issue_38265(sd_event_source *s, const struct inotify_event *event, voi...`
  - `TEST` (function, line 817) `TEST(inotify_issue_38265)`
  - `TEST` (function, line 846) `TEST(fork)`
  - `TEST` (function, line 865) `TEST(sd_event_source_set_io_fd)`
  - `hup_callback` (function, line 883) `static int hup_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 892) `TEST(leave_ratelimit)`
  - `defer_post_handler` (function, line 949) `static int defer_post_handler(sd_event_source *s, void *userdata)`
  - `defer_adds_post_handler` (function, line 957) `static int defer_adds_post_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 966) `TEST(defer_add_post)`
  - `child_handler_wnowait` (function, line 988) `static int child_handler_wnowait(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `TEST` (function, line 999) `TEST(child_wnowait)`
  - `TEST` (function, line 1030) `TEST(child_pidfd_wnowait)`
  - `exit_on_idle_defer_handler` (function, line 1064) `static int exit_on_idle_defer_handler(sd_event_source *s, void *userdata)`
  - `exit_on_idle_post_handler` (function, line 1079) `static int exit_on_idle_post_handler(sd_event_source *s, void *userdata)`
  - `exit_on_idle_exit_handler` (function, line 1089) `static int exit_on_idle_exit_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 1093) `TEST(exit_on_idle)`
  - `TEST` (function, line 1121) `TEST(exit_on_idle_no_sources)`
  - `defer_fair_handler` (function, line 1130) `static int defer_fair_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 1142) `TEST(defer_fair_scheduling)`
  - `TEST` (function, line 1166) `TEST(child_autoreap_ebusy)`
  - `overlapping` (function, line 120) `* fields lie in overlapping (carefully aligned) unions that LLVM is allergic to allow assignments * to */ zero(plain_si);`
  - `CREATE_EVENTS_MAX` (macro, line 389) `#define CREATE_EVENTS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`
