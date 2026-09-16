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
  - `LIST_FIELDS` (function, line 75) `LIST_FIELDS(sd_event_source, sources);`
  - `LIST_HEAD` (function, line 207) `LIST_HEAD(sd_event_source, event_sources);`
- Depends on: `src/basic/inotify-util.h`, `src/basic/list.h`, `src/basic/ratelimit.h`, `src/include/override/signal.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-event.h`
- Imported by: `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`

## src/libsystemd/sd-event/event-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `event_reset_time` (function, line 22) `int event_reset_time(
                sd_event *e,
                sd_event_source **s,
         ...`
  - `event_reset_time_relative` (function, line 99) `int event_reset_time_relative(
                sd_event *e,
                sd_event_source **s,
...`
  - `event_add_time_change` (function, line 128) `int event_add_time_change(sd_event *e, sd_event_source **ret, sd_event_io_handler_t callback, voi...`
  - `event_add_child_pidref` (function, line 166) `int event_add_child_pidref(
                sd_event *e,
                sd_event_source **ret,
 ...`
  - `event_source_get_child_pidref` (function, line 213) `int event_source_get_child_pidref(sd_event_source *s, PidRef *ret)`
  - `event_dual_timestamp_now` (function, line 237) `dual_timestamp* event_dual_timestamp_now(sd_event *e, dual_timestamp *ts)`
  - `event_source_unref_many` (function, line 246) `void event_source_unref_many(sd_event_source **array, size_t n)`
  - `event_forward_signal_callback` (function, line 253) `static int event_forward_signal_callback(sd_event_source *s, const struct signalfd_siginfo *ssi, ...`
  - `event_forward_signal_destroy` (function, line 277) `static void event_forward_signal_destroy(void *userdata)`
  - `event_forward_signals` (function, line 282) `int event_forward_signals(
                sd_event *e,
                sd_event_source *child,
 ...`
  - `FOREACH_ARRAY` (function, line 313) `FOREACH_ARRAY(sig, signals, n_signals)`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 17) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( event_source_hash_ops, void, trivial_hash_func, trivial_compare_func, sd_event_source, sd_event_source_disable_unref);`
  - `assert` (function, line 38) `assert(e);`
  - `TAKE_FD` (function, line 149) `TAKE_FD(fd);`
  - `assert_se` (function, line 241) `assert_se(sd_event_now(e, CLOCK_REALTIME, &ts->realtime) >= 0);`
  - `free` (function, line 250) `free(array);`
  - `sd_event_source_send_child_signal` (function, line 274) `return sd_event_source_send_child_signal(child, ssi->ssi_signo, &si, /* flags= */ 0);`
  - `sd_event_source_unref` (function, line 280) `sd_event_source_unref(child);`
  - `CLEANUP_ARRAY` (function, line 294) `CLEANUP_ARRAY(sources, n_sources, event_source_unref_many);`
  - `sd_event_source_ref` (function, line 323) `sd_event_source_ref(child);`
  - `SI_FLAG_FORWARD` (macro, line 14) `#define SI_FLAG_FORWARD`
  - `SI_FLAG_POSITIVE` (macro, line 16) `#define SI_FLAG_POSITIVE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-event/event-util.h`, `src/systemd/sd-event.h`

## src/libsystemd/sd-event/event-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `event_source_disable` (function, line 32) `static inline int event_source_disable(sd_event_source *s)`
  - `event_reset_time` (function, line 9) `int event_reset_time( sd_event *e, sd_event_source **s, clockid_t clock, uint64_t usec, uint64_t accuracy, sd_event_time_handler_t callback, void *userdata, int64_t priority, const char *description, `
  - `event_reset_time_relative` (function, line 21) `int event_reset_time_relative( sd_event *e, sd_event_source **s, clockid_t clock, uint64_t usec, uint64_t accuracy, sd_event_time_handler_t callback, void *userdata, int64_t priority, const char *desc`
  - `sd_event_source_set_enabled` (function, line 33) `return sd_event_source_set_enabled(s, SD_EVENT_OFF);`
  - `event_add_time_change` (function, line 35) `int event_add_time_change(sd_event *e, sd_event_source **ret, sd_event_io_handler_t callback, void *userdata);`
  - `event_add_child_pidref` (function, line 37) `int event_add_child_pidref(sd_event *e, sd_event_source **ret, const PidRef *pid, int options, sd_event_child_handler_t callback, void *userdata);`
  - `event_source_get_child_pidref` (function, line 39) `int event_source_get_child_pidref(sd_event_source *s, PidRef *ret);`
  - `event_dual_timestamp_now` (function, line 41) `dual_timestamp* event_dual_timestamp_now(sd_event *e, dual_timestamp *ts);`
  - `event_source_unref_many` (function, line 43) `void event_source_unref_many(sd_event_source **array, size_t n);`
  - `event_forward_signals` (function, line 45) `int event_forward_signals(sd_event *e, sd_event_source *child, const int *signals, size_t n_signals, sd_event_source ***ret_sources, size_t *ret_n_sources);`
  - `event_source_hash_ops` (variable, line 7) `extern const struct hash_ops event_source_hash_ops;`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-event.h`
- Imported by: `src/core/manager.c`, `src/core/path.c`, `src/home/homed-home.c`, `src/import/importd.c`, `src/journal/journald-manager.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/test-event.c`, `src/login/logind-brightness.c`, `src/login/logind-dbus.c`, `src/login/logind-wall.c`, `src/machine/operation.c`, `src/mountfsd/mountfsd-manager.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-route.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-wwan-bus.c`, `src/notify/notify.c`, `src/nsresourced/nsresourced-manager.c`, `src/portable/portabled-operation.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-manager.c`, `src/run/run.c`, `src/shared/fork-notify.c`, `src/socket-proxy/socket-proxyd.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/test/test-execute.c`, `src/test/test-mempress.c`, `src/test/test-notify-recv.c`, `src/timesync/timesyncd-manager.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-wait.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/libsystemd/sd-event/sd-event.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_event` (struct, line 109)
  - `EVENT_SOURCE_WATCH_PIDFD` (function, line 46) `static bool EVENT_SOURCE_WATCH_PIDFD(const sd_event_source *s)`
  - `event_source_is_online` (function, line 53) `static bool event_source_is_online(sd_event_source *s)`
  - `event_source_is_offline` (function, line 58) `static bool event_source_is_offline(sd_event_source *s)`
  - `event_resolve` (function, line 187) `static sd_event* event_resolve(sd_event *e)`
  - `pending_prioq_compare` (function, line 191) `static int pending_prioq_compare(const void *a, const void *b)`
  - `prepare_prioq_compare` (function, line 217) `static int prepare_prioq_compare(const void *a, const void *b)`
  - `time_event_source_next` (function, line 245) `static usec_t time_event_source_next(const sd_event_source *s)`
  - `time_event_source_latest` (function, line 266) `static usec_t time_event_source_latest(const sd_event_source *s)`
  - `event_source_timer_candidate` (function, line 284) `static bool event_source_timer_candidate(const sd_event_source *s)`
  - `time_prioq_compare` (function, line 292) `static int time_prioq_compare(const void *a, const void *b, usec_t (*time_func)(const sd_event_so...`
  - `earliest_time_prioq_compare` (function, line 310) `static int earliest_time_prioq_compare(const void *a, const void *b)`
  - `latest_time_prioq_compare` (function, line 314) `static int latest_time_prioq_compare(const void *a, const void *b)`
  - `exit_prioq_compare` (function, line 318) `static int exit_prioq_compare(const void *a, const void *b)`
  - `free_clock_data` (function, line 334) `static void free_clock_data(struct clock_data *d)`
  - `event_free` (function, line 343) `static sd_event* event_free(sd_event *e)`
  - `sd_event_new` (function, line 388) `_public_ int sd_event_new(sd_event** ret)`
  - `sd_event_ref` (function, line 449) `_public_ sd_event* sd_event_ref(sd_event *e)`
  - `sd_event_unref` (function, line 459) `_public_ sd_event* sd_event_unref(sd_event *e)`
  - `sd_event_source_disable_unref` (function, line 475) `_public_ sd_event_source* sd_event_source_disable_unref(sd_event_source *s)`
  - `source_io_unregister` (function, line 486) `static void source_io_unregister(sd_event_source *s)`
  - `source_io_register` (function, line 503) `static int source_io_register(
                sd_event_source *s,
                int enabled,
 ...`
  - `source_child_pidfd_unregister` (function, line 527) `static void source_child_pidfd_unregister(sd_event_source *s)`
  - `source_child_pidfd_register` (function, line 545) `static int source_child_pidfd_register(sd_event_source *s, int enabled)`
  - `source_memory_pressure_unregister` (function, line 566) `static void source_memory_pressure_unregister(sd_event_source *s)`
  - `source_memory_pressure_register` (function, line 583) `static int source_memory_pressure_register(sd_event_source *s, int enabled)`
  - `source_memory_pressure_add_to_write_list` (function, line 603) `static void source_memory_pressure_add_to_write_list(sd_event_source *s)`
  - `source_memory_pressure_remove_from_write_list` (function, line 614) `static void source_memory_pressure_remove_from_write_list(sd_event_source *s)`
  - `event_source_type_to_clock` (function, line 625) `static clockid_t event_source_type_to_clock(EventSourceType t)`
  - `clock_to_event_source_type` (function, line 649) `static EventSourceType clock_to_event_source_type(clockid_t clock)`
  - `event_get_clock_data` (function, line 673) `static struct clock_data* event_get_clock_data(sd_event *e, EventSourceType t)`
  - `event_free_signal_data` (function, line 698) `static void event_free_signal_data(sd_event *e, struct signal_data *d)`
  - `event_make_signal_data` (function, line 709) `static int event_make_signal_data(
                sd_event *e,
                int sig,
        ...`
  - `event_unmask_signal_data` (function, line 800) `static void event_unmask_signal_data(sd_event *e, struct signal_data *d, int sig)`
  - `event_gc_signal_data` (function, line 828) `static void event_gc_signal_data(sd_event *e, const int64_t *priority, int sig)`
  - `event_source_pp_prioq_reshuffle` (function, line 873) `static void event_source_pp_prioq_reshuffle(sd_event_source *s)`
  - `event_source_time_prioq_reshuffle` (function, line 886) `static void event_source_time_prioq_reshuffle(sd_event_source *s)`
  - `event_source_time_prioq_remove` (function, line 907) `static void event_source_time_prioq_remove(
                sd_event_source *s,
                s...`
  - `source_disconnect` (function, line 920) `static void source_disconnect(sd_event_source *s)`
  - `source_free` (function, line 1077) `static sd_event_source* source_free(sd_event_source *s)`
  - `source_set_pending` (function, line 1126) `static int source_set_pending(sd_event_source *s, bool b)`
  - `source_new` (function, line 1175) `static sd_event_source* source_new(sd_event *e, bool floating, EventSourceType type)`
  - `io_exit_callback` (function, line 1228) `static int io_exit_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `sd_event_add_io` (function, line 1234) `_public_ int sd_event_add_io(
                sd_event *e,
                sd_event_source **ret,...`
  - `initialize_perturb` (function, line 1277) `static void initialize_perturb(sd_event *e)`
  - `event_setup_timer_fd` (function, line 1295) `static int event_setup_timer_fd(
                sd_event *e,
                struct clock_data *...`
  - `time_exit_callback` (function, line 1326) `static int time_exit_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `setup_clock_data` (function, line 1332) `static int setup_clock_data(sd_event *e, struct clock_data *d, clockid_t clock)`
  - `event_source_time_prioq_put` (function, line 1354) `static int event_source_time_prioq_put(
                sd_event_source *s,
                struc...`
  - `sd_event_add_time` (function, line 1379) `_public_ int sd_event_add_time(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_add_time_relative` (function, line 1437) `_public_ int sd_event_add_time_relative(
                sd_event *e,
                sd_event_so...`
  - `signal_exit_callback` (function, line 1462) `static int signal_exit_callback(sd_event_source *s, const struct signalfd_siginfo *si, void *user...`
  - `sd_event_add_signal` (function, line 1468) `_public_ int sd_event_add_signal(
                sd_event *e,
                sd_event_source **...`
  - `child_exit_callback` (function, line 1566) `static int child_exit_callback(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `verify_sigchld` (function, line 1572) `static int verify_sigchld(int options)`
  - `sd_event_add_child` (function, line 1599) `_public_ int sd_event_add_child(
                sd_event *e,
                sd_event_source **r...`
  - `sd_event_add_child_pidfd` (function, line 1680) `_public_ int sd_event_add_child_pidfd(
                sd_event *e,
                sd_event_sour...`
  - `generic_exit_callback` (function, line 1757) `static int generic_exit_callback(sd_event_source *s, void *userdata)`
  - `sd_event_add_defer` (function, line 1763) `_public_ int sd_event_add_defer(
                sd_event *e,
                sd_event_source **r...`
  - `sd_event_add_post` (function, line 1799) `_public_ int sd_event_add_post(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_add_exit` (function, line 1836) `_public_ int sd_event_add_exit(
                sd_event *e,
                sd_event_source **re...`
  - `sd_event_trim_memory` (function, line 1875) `_public_ int sd_event_trim_memory(void)`
  - `memory_pressure_callback` (function, line 1912) `static int memory_pressure_callback(sd_event_source *s, void *userdata)`
  - `sd_event_add_memory_pressure` (function, line 1919) `_public_ int sd_event_add_memory_pressure(
                sd_event *e,
                sd_event_...`
  - `event_free_inotify_data` (function, line 2111) `static void event_free_inotify_data(sd_event *e, InotifyData *d)`
  - `event_make_inotify_data` (function, line 2138) `static int event_make_inotify_data(sd_event *e, int64_t priority, InotifyData **ret)`
  - `inode_data_compare` (function, line 2195) `static int inode_data_compare(const InodeData *x, const InodeData *y)`
  - `inode_data_hash_func` (function, line 2208) `static void inode_data_hash_func(const InodeData *d, struct siphash *state)`
  - `event_free_inode_data` (function, line 2217) `static void event_free_inode_data(sd_event *e, InodeData *d)`
  - `event_gc_inotify_data` (function, line 2253) `static void event_gc_inotify_data(sd_event *e, InotifyData *d)`
  - `event_gc_inode_data` (function, line 2274) `static void event_gc_inode_data(sd_event *e, InodeData *d)`
  - `event_make_inode_data` (function, line 2291) `static int event_make_inode_data(
                sd_event *e,
                InotifyData *inoti...`
  - `inode_data_determine_mask` (function, line 2345) `static uint32_t inode_data_determine_mask(InodeData *d)`
  - `LIST_FOREACH` (function, line 2359) `LIST_FOREACH(inotify.by_inode_data, s, d->event_sources)`
  - `inode_data_realize_watch` (function, line 2370) `static int inode_data_realize_watch(sd_event *e, InodeData *d)`
  - `inotify_exit_callback` (function, line 2410) `static int inotify_exit_callback(sd_event_source *s, const struct inotify_event *event, void *use...`
  - `event_add_inotify_fd_internal` (function, line 2416) `static int event_add_inotify_fd_internal(
                sd_event *e,
                sd_event_s...`
  - `sd_event_add_inotify_fd` (function, line 2512) `_public_ int sd_event_add_inotify_fd(
                sd_event *e,
                sd_event_sourc...`
  - `sd_event_add_inotify` (function, line 2523) `_public_ int sd_event_add_inotify(
                sd_event *e,
                sd_event_source *...`
  - `event_source_free` (function, line 2554) `static sd_event_source* event_source_free(sd_event_source *s)`
  - `sd_event_source_set_description` (function, line 2576) `_public_ int sd_event_source_set_description(sd_event_source *s, const char *description)`
  - `sd_event_source_get_description` (function, line 2583) `_public_ int sd_event_source_get_description(sd_event_source *s, const char **ret)`
  - `sd_event_source_get_event` (function, line 2594) `_public_ sd_event* sd_event_source_get_event(sd_event_source *s)`
  - `sd_event_source_get_pending` (function, line 2601) `_public_ int sd_event_source_get_pending(sd_event_source *s)`
  - `sd_event_source_get_io_fd` (function, line 2610) `_public_ int sd_event_source_get_io_fd(sd_event_source *s)`
  - `sd_event_source_set_io_fd` (function, line 2618) `_public_ int sd_event_source_set_io_fd(sd_event_source *s, int fd)`
  - `sd_event_source_get_io_fd_own` (function, line 2653) `_public_ int sd_event_source_get_io_fd_own(sd_event_source *s)`
  - `sd_event_source_set_io_fd_own` (function, line 2661) `_public_ int sd_event_source_set_io_fd_own(sd_event_source *s, int own)`
  - `sd_event_source_get_io_events` (function, line 2670) `_public_ int sd_event_source_get_io_events(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_set_io_events` (function, line 2680) `_public_ int sd_event_source_set_io_events(sd_event_source *s, uint32_t events)`
  - `sd_event_source_get_io_revents` (function, line 2708) `_public_ int sd_event_source_get_io_revents(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_get_signal` (function, line 2721) `_public_ int sd_event_source_get_signal(sd_event_source *s)`
  - `sd_event_source_get_priority` (function, line 2729) `_public_ int sd_event_source_get_priority(sd_event_source *s, int64_t *ret)`
  - `sd_event_source_set_priority` (function, line 2738) `_public_ int sd_event_source_set_priority(sd_event_source *s, int64_t priority)`
  - `sd_event_source_get_enabled` (function, line 2847) `_public_ int sd_event_source_get_enabled(sd_event_source *s, int *ret)`
  - `event_source_offline` (function, line 2861) `static int event_source_offline(
                sd_event_source *s,
                int enabled,...`
  - `event_source_online` (function, line 2935) `static int event_source_online(
                sd_event_source *s,
                int enabled,
...`
  - `sd_event_source_set_enabled` (function, line 3041) `_public_ int sd_event_source_set_enabled(sd_event_source *s, int enabled)`
  - `sd_event_source_get_time` (function, line 3071) `_public_ int sd_event_source_get_time(sd_event_source *s, uint64_t *ret)`
  - `sd_event_source_set_time` (function, line 3081) `_public_ int sd_event_source_set_time(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_set_time_relative` (function, line 3099) `_public_ int sd_event_source_set_time_relative(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_get_time_accuracy` (function, line 3121) `_public_ int sd_event_source_get_time_accuracy(sd_event_source *s, uint64_t *ret)`
  - `sd_event_source_set_time_accuracy` (function, line 3131) `_public_ int sd_event_source_set_time_accuracy(sd_event_source *s, uint64_t usec)`
  - `sd_event_source_get_time_clock` (function, line 3153) `_public_ int sd_event_source_get_time_clock(sd_event_source *s, clockid_t *ret)`
  - `sd_event_source_get_child_pid` (function, line 3163) `_public_ int sd_event_source_get_child_pid(sd_event_source *s, pid_t *ret)`
  - `sd_event_source_get_child_pidfd` (function, line 3173) `_public_ int sd_event_source_get_child_pidfd(sd_event_source *s)`
  - `sd_event_source_send_child_signal` (function, line 3181) `_public_ int sd_event_source_send_child_signal(sd_event_source *s, int sig, const siginfo_t *si, ...`
  - `sd_event_source_get_child_pidfd_own` (function, line 3201) `_public_ int sd_event_source_get_child_pidfd_own(sd_event_source *s)`
  - `sd_event_source_set_child_pidfd_own` (function, line 3210) `_public_ int sd_event_source_set_child_pidfd_own(sd_event_source *s, int own)`
  - `sd_event_source_get_child_process_own` (function, line 3220) `_public_ int sd_event_source_get_child_process_own(sd_event_source *s)`
  - `sd_event_source_set_child_process_own` (function, line 3228) `_public_ int sd_event_source_set_child_process_own(sd_event_source *s, int own)`
  - `sd_event_source_get_inotify_mask` (function, line 3237) `_public_ int sd_event_source_get_inotify_mask(sd_event_source *s, uint32_t *ret)`
  - `sd_event_source_get_inotify_path` (function, line 3247) `_public_ int sd_event_source_get_inotify_path(sd_event_source *s, const char **ret)`
  - `sd_event_source_set_prepare` (function, line 3263) `_public_ int sd_event_source_set_prepare(sd_event_source *s, sd_event_handler_t callback)`
  - `sd_event_source_get_userdata` (function, line 3295) `_public_ void* sd_event_source_get_userdata(sd_event_source *s)`
  - `sd_event_source_set_userdata` (function, line 3302) `_public_ void *sd_event_source_set_userdata(sd_event_source *s, void *userdata)`
  - `event_source_enter_ratelimited` (function, line 3314) `static int event_source_enter_ratelimited(sd_event_source *s)`
  - `event_source_leave_ratelimit` (function, line 3362) `static int event_source_leave_ratelimit(sd_event_source *s, bool run_callback)`
  - `sleep_between` (function, line 3428) `static usec_t sleep_between(sd_event *e, usec_t a, usec_t b)`
  - `event_arm_timer` (function, line 3508) `static int event_arm_timer(
                sd_event *e,
                struct clock_data *d)`
  - `process_io` (function, line 3566) `static int process_io(sd_event *e, sd_event_source *s, uint32_t revents)`
  - `flush_timer` (function, line 3585) `static int flush_timer(sd_event *e, int fd, uint32_t events, usec_t *next)`
  - `process_timer` (function, line 3611) `static int process_timer(
                sd_event *e,
                usec_t n,
                ...`
  - `process_child` (function, line 3657) `static int process_child(sd_event *e, int64_t threshold, int64_t *ret_min_priority)`
  - `here` (function, line 3681) `*
         * We do not reap the children here (by using WNOWAIT), this is only done after the eve...`
  - `process_pidfd` (function, line 3737) `static int process_pidfd(sd_event *e, sd_event_source *s, uint32_t revents)`
  - `process_signal` (function, line 3769) `static int process_signal(sd_event *e, struct signal_data *d, uint32_t events, int64_t *min_prior...`
  - `event_inotify_data_read` (function, line 3831) `static int event_inotify_data_read(sd_event *e, InotifyData *d, uint32_t revents, int64_t threshold)`
  - `event_inotify_data_drop` (function, line 3865) `static void event_inotify_data_drop(sd_event *e, InotifyData *d, size_t sz)`
  - `event_inotify_data_process` (function, line 3881) `static int event_inotify_data_process(sd_event *e, InotifyData *d)`
  - `HASHMAP_FOREACH` (function, line 3908) `HASHMAP_FOREACH(inode_data, d->inodes)
                                LIST_FOREACH(inotify.by_in...`
  - `LIST_FOREACH` (function, line 3944) `LIST_FOREACH(inotify.by_inode_data, s, inode_data->event_sources)`
  - `process_inotify` (function, line 3969) `static int process_inotify(sd_event *e)`
  - `LIST_FOREACH` (function, line 3974) `LIST_FOREACH(buffered, d, e->buffered_inotify_data_list)`
  - `process_memory_pressure` (function, line 3985) `static int process_memory_pressure(sd_event_source *s, uint32_t revents)`
  - `source_memory_pressure_write` (function, line 3997) `static int source_memory_pressure_write(sd_event_source *s)`
  - `source_memory_pressure_initiate_dispatch` (function, line 4057) `static int source_memory_pressure_initiate_dispatch(sd_event_source *s)`
  - `maybe_mark_post_sources_pending` (function, line 4094) `static int maybe_mark_post_sources_pending(EventSourceType t, sd_event *e)`
  - `SET_FOREACH` (function, line 4101) `SET_FOREACH(z, e->post_sources)`
  - `source_dispatch` (function, line 4113) `static int source_dispatch(sd_event_source *s)`
  - `event_prepare` (function, line 4289) `static int event_prepare(sd_event *e)`
  - `dispatch_exit` (function, line 4328) `static int dispatch_exit(sd_event *e)`
  - `event_next_pending` (function, line 4350) `static sd_event_source* event_next_pending(sd_event *e)`
  - `arm_watchdog` (function, line 4365) `static int arm_watchdog(sd_event *e)`
  - `process_watchdog` (function, line 4386) `static int process_watchdog(sd_event *e)`
  - `event_close_inode_data_fds` (function, line 4402) `static void event_close_inode_data_fds(sd_event *e)`
  - `event_memory_pressure_write_list` (function, line 4421) `static int event_memory_pressure_write_list(sd_event *e)`
  - `event_loop_idle` (function, line 4445) `static bool event_loop_idle(sd_event *e)`
  - `LIST_FOREACH` (function, line 4448) `LIST_FOREACH(sources, s, e->sources)`
  - `sd_event_prepare` (function, line 4467) `_public_ int sd_event_prepare(sd_event *e)`
  - `epoll_wait_usec` (function, line 4540) `static int epoll_wait_usec(
                int fd,
                struct epoll_event *events,
 ...`
  - `process_epoll` (function, line 4591) `static int process_epoll(sd_event *e, usec_t timeout, int64_t threshold, int64_t *ret_min_priority)`
  - `FOREACH_ARRAY` (function, line 4639) `FOREACH_ARRAY(i, e->event_queue, m)`
  - `sd_event_wait` (function, line 4706) `_public_ int sd_event_wait(sd_event *e, uint64_t timeout)`
  - `sd_event_dispatch` (function, line 4808) `_public_ int sd_event_dispatch(sd_event *e)`
  - `event_log_delays` (function, line 4836) `static void event_log_delays(sd_event *e)`
  - `FOREACH_ELEMENT` (function, line 4843) `FOREACH_ELEMENT(delay, e->delays)`
  - `sd_event_run` (function, line 4849) `_public_ int sd_event_run(sd_event *e, uint64_t timeout)`
  - `sd_event_loop` (function, line 4897) `_public_ int sd_event_loop(sd_event *e)`
  - `sd_event_get_fd` (function, line 4916) `_public_ int sd_event_get_fd(sd_event *e)`
  - `sd_event_get_state` (function, line 4924) `_public_ int sd_event_get_state(sd_event *e)`
  - `sd_event_get_exit_code` (function, line 4932) `_public_ int sd_event_get_exit_code(sd_event *e, int *ret)`
  - `sd_event_exit` (function, line 4945) `_public_ int sd_event_exit(sd_event *e, int code)`
  - `sd_event_now` (function, line 4957) `_public_ int sd_event_now(sd_event *e, clockid_t clock, uint64_t *ret)`
  - `sd_event_default` (function, line 4976) `_public_ int sd_event_default(sd_event **ret)`
  - `sd_event_get_tid` (function, line 5000) `_public_ int sd_event_get_tid(sd_event *e, pid_t *ret)`
  - `sd_event_set_watchdog` (function, line 5013) `_public_ int sd_event_set_watchdog(sd_event *e, int b)`
  - `sd_event_get_watchdog` (function, line 5065) `_public_ int sd_event_get_watchdog(sd_event *e)`
  - `sd_event_get_iteration` (function, line 5073) `_public_ int sd_event_get_iteration(sd_event *e, uint64_t *ret)`
  - `sd_event_source_set_destroy_callback` (function, line 5082) `_public_ int sd_event_source_set_destroy_callback(sd_event_source *s, sd_event_destroy_t callback)`
  - `sd_event_source_get_destroy_callback` (function, line 5091) `_public_ int sd_event_source_get_destroy_callback(sd_event_source *s, sd_event_destroy_t *ret)`
  - `sd_event_source_get_floating` (function, line 5101) `_public_ int sd_event_source_get_floating(sd_event_source *s)`
  - `sd_event_source_set_floating` (function, line 5108) `_public_ int sd_event_source_set_floating(sd_event_source *s, int b)`
  - `sd_event_source_get_exit_on_failure` (function, line 5131) `_public_ int sd_event_source_get_exit_on_failure(sd_event_source *s)`
  - `sd_event_source_set_exit_on_failure` (function, line 5139) `_public_ int sd_event_source_set_exit_on_failure(sd_event_source *s, int b)`
  - `sd_event_source_set_ratelimit` (function, line 5151) `_public_ int sd_event_source_set_ratelimit(sd_event_source *s, uint64_t interval, unsigned burst)`
  - `sd_event_source_set_ratelimit_expire_callback` (function, line 5171) `_public_ int sd_event_source_set_ratelimit_expire_callback(sd_event_source *s, sd_event_handler_t...`
  - `sd_event_source_get_ratelimit` (function, line 5179) `_public_ int sd_event_source_get_ratelimit(sd_event_source *s, uint64_t *ret_interval, unsigned *...`
  - `sd_event_source_is_ratelimited` (function, line 5199) `_public_ int sd_event_source_is_ratelimited(sd_event_source *s)`
  - `sd_event_source_leave_ratelimit` (function, line 5212) `_public_ int sd_event_source_leave_ratelimit(sd_event_source *s)`
  - `sd_event_set_signal_exit` (function, line 5233) `_public_ int sd_event_set_signal_exit(sd_event *e, int b)`
  - `sd_event_set_exit_on_idle` (function, line 5288) `_public_ int sd_event_set_exit_on_idle(sd_event *e, int b)`
  - `sd_event_get_exit_on_idle` (function, line 5296) `_public_ int sd_event_get_exit_on_idle(sd_event *e)`
  - `sd_event_source_set_memory_pressure_type` (function, line 5304) `_public_ int sd_event_source_set_memory_pressure_type(sd_event_source *s, const char *ty)`
  - `sd_event_source_set_memory_pressure_period` (function, line 5347) `_public_ int sd_event_source_set_memory_pressure_period(sd_event_source *s, uint64_t threshold_us...`
  - `assert` (function, line 55) `assert(s);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 80) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(event_source_type, int);`
  - `LIST_HEAD` (function, line 142) `LIST_HEAD(InodeData, inode_data_to_close_list);`
  - `DEFINE_PRIVATE_ORIGIN_ID_HELPERS` (function, line 180) `DEFINE_PRIVATE_ORIGIN_ID_HELPERS(sd_event, event);`
  - `CMP` (function, line 215) `return CMP(x->pending_iteration, y->pending_iteration);`
  - `usec_add` (function, line 257) `return usec_add(s->rate_limit.begin, s->rate_limit.interval);`
  - `safe_close` (function, line 338) `safe_close(d->fd);`
  - `prioq_free` (function, line 340) `prioq_free(d->earliest);`
  - `sd_event_source_unref` (function, line 355) `sd_event_source_unref(s);`
  - `free` (function, line 375) `free(e->signal_sources);`
  - `hashmap_free` (function, line 377) `hashmap_free(e->signal_data);`
  - `set_free` (function, line 382) `set_free(e->post_sources);`
  - `mfree` (function, line 385) `return mfree(e);`
  - `assert_return` (function, line 392) `assert_return(ret, -EINVAL);`
  - `log_debug` (function, line 435) `log_debug("Event loop profiling enabled. Logarithmic histogram of event loop iterations in the range 2^0 %s 2^63 us will be logged every 5s.", glyph(GLYPH_ELLIPSIS));`
  - `_cleanup_` (function, line 474) `_unused_ _cleanup_(sd_event_unrefp) sd_event *_ref = sd_event_ref(e);`
  - `LIST_PREPEND` (function, line 610) `LIST_PREPEND(memory_pressure.write_list, s->event->memory_pressure_write_list, s);`
  - `LIST_REMOVE` (function, line 621) `LIST_REMOVE(memory_pressure.write_list, s->event->memory_pressure_write_list, s);`
  - `hashmap_remove` (function, line 704) `hashmap_remove(e->signal_data, &d->priority);`
  - `assert_se` (function, line 759) `assert_se(sigaddset(&ss_copy, sig) >= 0);`
  - `prioq_reshuffle` (function, line 902) `prioq_reshuffle(d->earliest, s, &s->earliest_index);`
  - `prioq_remove` (function, line 914) `prioq_remove(d->earliest, s, &s->earliest_index);`
  - `set_remove` (function, line 1005) `case SOURCE_POST: set_remove(s->event->post_sources, s);`
  - `assert_not_reached` (function, line 1053) `default: assert_not_reached();`
  - `TAKE_PTR` (function, line 1273) `TAKE_PTR(s);`
  - `assert_cc` (function, line 1488) `assert_cc(_NSIG < SD_EVENT_SIGNAL_PROCMASK);`
  - `hashmap_trim_pools` (function, line 1888) `hashmap_trim_pools();`
  - `LESS_BY` (function, line 1901) `LESS_BY(before_mallinfo.arena, after_mallinfo.arena);`
  - `log_struct` (function, line 1902) `log_struct(LOG_DEBUG, LOG_MESSAGE("Memory trimming took %s, returned %s to OS.", FORMAT_TIMESPAN(period, 0), FORMAT_BYTES(l)), LOG_MESSAGE_ID(SD_MESSAGE_MEMORY_TRIM_STR), LOG_ITEM("TRIMMED_BYTES=%zu",`
  - `epoll` (function, line 2090) `* fd to epoll (if we ignore this, then the watch won't work). Hence we'll not actually register the * fd with the epoll right-away. Instead, we just add the event source to a list of memory pressure *`
  - `siphash24_compress_typesafe` (function, line 2211) `siphash24_compress_typesafe(d->dev, state);`
  - `DEFINE_PRIVATE_HASH_OPS` (function, line 2215) `DEFINE_PRIVATE_HASH_OPS(inode_data_hash_ops, InodeData, inode_data_hash_func, inode_data_compare);`
  - `free_and_replace` (function, line 2493) `free_and_replace(inode_data->path, path);`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 2574) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_event_source, sd_event_source, event_source_free);`
  - `free_and_strdup` (function, line 2580) `return free_and_strdup(&s->description, description);`
  - `RET_NERRNO` (function, line 3198) `return RET_NERRNO(pidfd_send_signal(s->child.pidfd, sig, si ? &copy : NULL, flags));`
  - `ratelimit_reset` (function, line 3392) `ratelimit_reset(&s->rate_limit);`
  - `log_debug_errno` (function, line 3402) `log_debug_errno(r, "Ratelimit expiry callback of event source %s (type %s) returned error, %s: %m", strna(s->description), event_source_type_to_string(s->type), s->exit_on_failure ? "exiting" : "disab`
  - `timespec_store` (function, line 3558) `timespec_store(&its.it_value, t);`
  - `zero` (function, line 3705) `zero(s->child.siginfo);`
  - `memmove` (function, line 3875) `memmove(d->buffer.raw, d->buffer.raw + sz, d->buffer_filled - sz);`
  - `open` (function, line 4014) `* open()!). This sucks hard, since we can only detect this kind of failure * so late. Let's make the best of it, and turn off the event source like we * do for failed event source handlers. */ log_deb`
  - `PROTECT_EVENT` (function, line 4129) `PROTECT_EVENT(saved_event);`
  - `sd_notify` (function, line 4396) `sd_notify(false, "WATCHDOG=1");`
  - `TIMESPEC_STORE` (function, line 4565) `TIMESPEC_STORE(timeout), NULL);`
  - `msan_unpoison` (function, line 4621) `msan_unpoison(e->event_queue, m * sizeof(struct epoll_event));`
  - `sd_event_source_ref` (function, line 5122) `sd_event_source_ref(s);`
  - `memcpy` (function, line 5338) `memcpy(stpcpy(w, ty), space, (s->memory_pressure.write_buffer_size - l));`
  - `DEFAULT_ACCURACY_USEC` (macro, line 44) `#define DEFAULT_ACCURACY_USEC`
  - `EVENT_SOURCE_IS_TIME` (macro, line 82) `#define EVENT_SOURCE_IS_TIME(t)`
  - `EVENT_SOURCE_CAN_RATE_LIMIT` (macro, line 90) `#define EVENT_SOURCE_CAN_RATE_LIMIT(t)`
  - `EVENT_SOURCE_USES_TIME_PRIOQ` (macro, line 107) `#define EVENT_SOURCE_USES_TIME_PRIOQ(t)`
  - `PROTECT_EVENT` (macro, line 472) `#define PROTECT_EVENT(e)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/origin-id.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/prioq.h`, `src/basic/process-util.h`, `src/basic/psi-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/time-util.h`, `src/fundamental/logarithm.h`, `src/include/musl/malloc.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-source.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-messages.h`

## src/libsystemd/sd-event/test-event.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inotify_context` (struct, line 391)
  - `inotify_process_buffered_data_context` (struct, line 760)
  - `prepare_handler` (function, line 26) `static int prepare_handler(sd_event_source *s, void *userdata)`
  - `unref_handler` (function, line 34) `static int unref_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `io_handler` (function, line 40) `static int io_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `child_handler` (function, line 63) `static int child_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `signal_handler` (function, line 83) `static int signal_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `defer_handler` (function, line 135) `static int defer_handler(sd_event_source *s, void *userdata)`
  - `time_handler` (function, line 157) `static int time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `exit_handler` (function, line 179) `static int exit_handler(sd_event_source *s, void *userdata)`
  - `post_handler` (function, line 189) `static int post_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 197) `TEST(basic)`
  - `TEST` (function, line 306) `TEST(sd_event_now)`
  - `rtqueue_handler` (function, line 333) `static int rtqueue_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`
  - `TEST` (function, line 339) `TEST(rtqueue)`
  - `ASSERT_OK_ERRNO` (function, line 352) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+2, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 354) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+3, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 355) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGUSR2, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 356) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGRTMIN+3, (union sigval)`
  - `ASSERT_OK_ERRNO` (function, line 357) `ASSERT_OK_ERRNO(sigqueue(getpid_cached(), SIGUSR2, (union sigval)`
  - `maybe_exit` (function, line 398) `static void maybe_exit(sd_event_source *s, struct inotify_context *c)`
  - `inotify_handler` (function, line 421) `static int inotify_handler(sd_event_source *s, const struct inotify_event *ev, void *userdata)`
  - `delete_self_handler` (function, line 458) `static int delete_self_handler(sd_event_source *s, const struct inotify_event *ev, void *userdata)`
  - `test_inotify_one` (function, line 479) `static void test_inotify_one(unsigned n_create_events)`
  - `TEST` (function, line 540) `TEST(inotify)`
  - `pidfd_handler` (function, line 545) `static int pidfd_handler(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `TEST` (function, line 564) `TEST(pidfd)`
  - `ratelimit_io_handler` (function, line 602) `static int ratelimit_io_handler(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `ratelimit_time_handler` (function, line 608) `static int ratelimit_time_handler(sd_event_source *s, uint64_t usec, void *userdata)`
  - `ratelimit_expired` (function, line 627) `static int ratelimit_expired(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 630) `TEST(ratelimit)`
  - `TEST` (function, line 707) `TEST(simple_timeout)`
  - `inotify_self_destroy_handler` (function, line 726) `static int inotify_self_destroy_handler(sd_event_source *s, const struct inotify_event *ev, void ...`
  - `TEST` (function, line 742) `TEST(inotify_self_destroy)`
  - `inotify_process_buffered_data_handler` (function, line 764) `static int inotify_process_buffered_data_handler(sd_event_source *s, const struct inotify_event *...`
  - `TEST` (function, line 777) `TEST(inotify_process_buffered_data)`
  - `inotify_handler_issue_38265` (function, line 811) `static int inotify_handler_issue_38265(sd_event_source *s, const struct inotify_event *event, voi...`
  - `TEST` (function, line 816) `TEST(inotify_issue_38265)`
  - `TEST` (function, line 845) `TEST(fork)`
  - `TEST` (function, line 864) `TEST(sd_event_source_set_io_fd)`
  - `hup_callback` (function, line 882) `static int hup_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `TEST` (function, line 891) `TEST(leave_ratelimit)`
  - `defer_post_handler` (function, line 948) `static int defer_post_handler(sd_event_source *s, void *userdata)`
  - `defer_adds_post_handler` (function, line 956) `static int defer_adds_post_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 965) `TEST(defer_add_post)`
  - `child_handler_wnowait` (function, line 987) `static int child_handler_wnowait(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `TEST` (function, line 998) `TEST(child_wnowait)`
  - `TEST` (function, line 1029) `TEST(child_pidfd_wnowait)`
  - `exit_on_idle_defer_handler` (function, line 1063) `static int exit_on_idle_defer_handler(sd_event_source *s, void *userdata)`
  - `exit_on_idle_post_handler` (function, line 1078) `static int exit_on_idle_post_handler(sd_event_source *s, void *userdata)`
  - `exit_on_idle_exit_handler` (function, line 1088) `static int exit_on_idle_exit_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 1092) `TEST(exit_on_idle)`
  - `TEST` (function, line 1120) `TEST(exit_on_idle_no_sources)`
  - `defer_fair_handler` (function, line 1129) `static int defer_fair_handler(sd_event_source *s, void *userdata)`
  - `TEST` (function, line 1141) `TEST(defer_fair_scheduling)`
  - `TEST` (function, line 1165) `TEST(child_autoreap_ebusy)`
  - `log_info` (function, line 28) `log_info("preparing %c", PTR_TO_INT(userdata));`
  - `sd_event_source_unref` (function, line 36) `sd_event_source_unref(s);`
  - `ASSERT_OK` (function, line 46) `ASSERT_OK(sd_event_source_set_enabled(s, SD_EVENT_OFF));`
  - `ASSERT_FALSE` (function, line 47) `ASSERT_FALSE(got_a);`
  - `assert_not_reached` (function, line 59) `assert_not_reached();`
  - `ASSERT_NOT_NULL` (function, line 65) `ASSERT_NOT_NULL(s);`
  - `ASSERT_EQ` (function, line 68) `ASSERT_EQ(si->si_uid, getuid());`
  - `ASSERT_PTR_EQ` (function, line 75) `ASSERT_PTR_EQ(userdata, INT_TO_PTR('f'));`
  - `zero` (function, line 105) `zero(plain_si);`
  - `_exit` (function, line 111) `_exit(78);`
  - `overlapping` (function, line 120) `* fields lie in overlapping (carefully aligned) unions that LLVM is allergic to allow assignments * to */ zero(plain_si);`
  - `raise` (function, line 149) `raise(SIGUSR1);`
  - `ASSERT_OK_POSITIVE` (function, line 213) `ASSERT_OK_POSITIVE(sd_event_now(e, CLOCK_MONOTONIC, &event_now));`
  - `ASSERT_OK_EQ_ERRNO` (function, line 220) `ASSERT_OK_EQ_ERRNO(write(k[1], &ch, 1), 1);`
  - `ASSERT_TRUE` (function, line 222) `ASSERT_TRUE(got_unref);`
  - `ASSERT_OK_ZERO` (function, line 286) `ASSERT_OK_ZERO(sd_event_now(e, CLOCK_MONOTONIC, &event_now));`
  - `sd_event_unref` (function, line 298) `sd_event_unref(e);`
  - `safe_close_pair` (function, line 300) `safe_close_pair(a);`
  - `ASSERT_ERROR` (function, line 317) `ASSERT_ERROR(sd_event_now(e, -1, &event_now), EOPNOTSUPP);`
  - `ASSERT_OK_EQ` (function, line 361) `ASSERT_OK_EQ(sd_event_run(e, UINT64_MAX), 1);`
  - `sd_event_exit` (function, line 418) `sd_event_exit(sd_event_source_get_event(s), 0);`
  - `ASSERT_LE` (function, line 431) `ASSERT_LE(n, 3U);`
  - `ASSERT_LT` (function, line 446) `ASSERT_LT(i, c->n_create_events);`
  - `ASSERT_STREQ` (function, line 451) `ASSERT_STREQ(ev->name, "sub");`
  - `xsprintf` (function, line 522) `xsprintf(buf, "%u", i);`
  - `ASSERT_ERROR_ERRNO` (function, line 598) `ASSERT_ERROR_ERRNO(kill(pid2, 0), ESRCH);`
  - `log_debug` (function, line 652) `log_debug("slow loop iteration %u", i);`
  - `ASSERT_GE` (function, line 724) `ASSERT_GE(t, usec_add(f, some_time));`
  - `ASSERT_NULL` (function, line 834) `ASSERT_NULL(a = sd_event_source_unref(a));`
  - `TAKE_FD` (function, line 877) `TAKE_FD(pfd_a[0]);`
  - `DEFINE_TEST_MAIN` (function, line 1192) `DEFINE_TEST_MAIN(LOG_DEBUG);`
  - `CREATE_EVENTS_MAX` (macro, line 388) `#define CREATE_EVENTS_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-event.h`
