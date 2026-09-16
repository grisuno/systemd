# Subsystem: man

## man/50-xdg-data-dirs.sh
- Layer: data_access
- Doc: SPDX-License-Identifier: MIT-0  set the default value
- Language: sh

## man/90-rearrange-path.py
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: py
- Symbols:
  - `rearrange_bin_sbin` (function, line 20) `def rearrange_bin_sbin(path)`

## man/check-os-release-simple.py
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: py

## man/check-os-release.py
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: py
- Symbols:
  - `read_os_release` (function, line 8) `def read_os_release()`

## man/check-os-release.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: sh

## man/event-quick-child.c
- Layer: presentation
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 8) `int main(int argc, char **argv)`
  - `assert` (function, line 11) `assert(pid >= 0);`
  - `sd_event_default` (function, line 21) `sd_event_default(&e);`
  - `sd_event_unref` (function, line 32) `sd_event_unref(e);`
  - `_GNU_SOURCE` (macro, line 2) `#define _GNU_SOURCE`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-event.h`

## man/fido2-crypttab.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Enroll the security token in the LUKS2 volume. Replace /dev/sdXn by the partition to use
- Language: sh

## man/glib-event-glue.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `SDEventSource` (struct, line 7)
  - `source` (type_alias, line 6) `typedef struct SDEventSource { GSource source;`
  - `event_prepare` (function, line 12) `static gboolean event_prepare(GSource *source, gint *timeout_)`
  - `event_check` (function, line 16) `static gboolean event_check(GSource *source)`
  - `event_dispatch` (function, line 20) `static gboolean event_dispatch(GSource *source, GSourceFunc callback, gpointer user_data)`
  - `event_finalize` (function, line 24) `static void event_finalize(GSource *source)`
  - `g_sd_event_create_source` (function, line 35) `GSource *g_sd_event_create_source(sd_event *event)`
  - `sd_event_unref` (function, line 26) `sd_event_unref(((SDEventSource *)source)->event);`
  - `g_source_add_poll` (function, line 44) `g_source_add_poll((GSource *)source, &source->pollfd);`
- Depends on: `src/include/musl/stdlib.h`, `src/systemd/sd-event.h`

## man/hwdb-usb-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `print_usb_properties` (function, line 7) `int print_usb_properties(uint16_t vid, uint16_t pid)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `snprintf` (function, line 15) `snprintf(match, sizeof match, "usb:v%04Xp%04X", vid, pid);`
  - `SD_HWDB_FOREACH_PROPERTY` (function, line 20) `SD_HWDB_FOREACH_PROPERTY(hwdb, match, key, value) printf("%s: \"%s\" → \"%s\"\n", match, key, value);`
  - `sd_hwdb_unref` (function, line 23) `sd_hwdb_unref(hwdb);`
  - `_GNU_SOURCE` (macro, line 2) `#define _GNU_SOURCE`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-hwdb.h`

## man/id128-app-specific.c
- Layer: testing
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
  - `sd_id128_get_machine_app_specific` (function, line 10) `sd_id128_get_machine_app_specific(OUR_APPLICATION_ID, &id);`
  - `printf` (function, line 11) `printf("Our application ID: " SD_ID128_FORMAT_STR "\n", SD_ID128_FORMAT_VAL(id));`
  - `OUR_APPLICATION_ID` (macro, line 5) `#define OUR_APPLICATION_ID`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-id128.h`

## man/inotify-watch-tmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `inotify_handler` (function, line 10) `static int inotify_handler(sd_event_source *source,
                           const struct inoti...`
  - `main` (function, line 35) `int main(int argc, char **argv)`
  - `sd_event_source_get_description` (function, line 16) `sd_event_source_get_description(source, &desc);`
  - `sd_event_default` (function, line 44) `sd_event_default(&event);`
  - `sd_event_add_inotify` (function, line 46) `sd_event_add_inotify(event, &source1, path1, IN_CREATE | IN_DELETE | IN_MODIFY | IN_MOVED_TO, inotify_handler, NULL);`
  - `sd_event_loop` (function, line 54) `sd_event_loop(event);`
  - `_cleanup_` (macro, line 8) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/systemd/sd-event.h`

## man/journal-enumerate-fields.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
  - `fprintf` (function, line 14) `fprintf(stderr, "Failed to open journal: %s\n", strerror(-r));`
  - `SD_JOURNAL_FOREACH_FIELD` (function, line 17) `SD_JOURNAL_FOREACH_FIELD(j, field) printf("%s\n", field);`
  - `sd_journal_close` (function, line 19) `sd_journal_close(j);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-foreach.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH` (function, line 16) `SD_JOURNAL_FOREACH(j)`
  - `fprintf` (function, line 13) `fprintf(stderr, "Failed to open journal: %s\n", strerror(-r));`
  - `printf` (function, line 25) `printf("%.*s\n", (int) l, d);`
  - `sd_journal_close` (function, line 28) `sd_journal_close(j);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-poll.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `wait_for_changes` (function, line 7) `int wait_for_changes(sd_journal *j)`
  - `sd_journal_get_timeout` (function, line 12) `sd_journal_get_timeout(j, &t);`
  - `clock_gettime` (function, line 19) `clock_gettime(CLOCK_MONOTONIC, &ts);`
  - `poll` (function, line 26) `poll(&pollfd, 1, msec);`
  - `sd_journal_process` (function, line 27) `return sd_journal_process(j);`
  - `_GNU_SOURCE` (macro, line 2) `#define _GNU_SOURCE`
- Depends on: `src/systemd/sd-journal.h`

## man/journal-iterate-unique.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
  - `fprintf` (function, line 15) `fprintf(stderr, "Failed to open journal: %s\n", strerror(-r));`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 23) `SD_JOURNAL_FOREACH_UNIQUE(j, d, l) printf("%.*s\n", (int) l, (const char*) d);`
  - `sd_journal_close` (function, line 25) `sd_journal_close(j);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
  - `fprintf` (function, line 13) `fprintf(stderr, "Failed to open journal: %s\n", strerror(-r));`
  - `printf` (function, line 39) `printf("%.*s\n", (int) l, (const char*) d);`
  - `sd_journal_close` (function, line 41) `sd_journal_close(j);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-stream-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
  - `fprintf` (function, line 17) `fprintf(stderr, "Failed to create stream fd: %s\n", strerror(-fd));`
  - `close` (function, line 24) `close(fd);`
  - `fclose` (function, line 29) `fclose(log);`
  - `_GNU_SOURCE` (macro, line 2) `#define _GNU_SOURCE`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-journal.h`

## man/logcontrol-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 77)
  - `LogTarget` (enum, line 51)
  - `log_error` (function, line 45) `static int log_error(int log_level, int error, const char *str)`
  - `property_get` (function, line 82) `static int property_get(
                sd_bus *bus,
                const char *path,
         ...`
  - `property_set` (function, line 108) `static int property_set(
                sd_bus *bus,
                const char *path,
         ...`
  - `main` (function, line 182) `int main(int argc, char **argv)`
  - `sd_journal_print` (function, line 47) `sd_journal_print(log_level, "%s failed: %s", str, strerror(-error));`
  - `sd_bus_error_setf` (function, line 102) `return sd_bus_error_setf(error, SD_BUS_ERROR_UNKNOWN_PROPERTY, "Unknown property '%s'", property);`
  - `setlogmask` (function, line 131) `setlogmask(LOG_UPTO(i));`
  - `syslog` (function, line 198) `* Programs using syslog() instead of sd_journal can use this API to cut logs * emission at the source. */ setlogmask(LOG_UPTO(o.log_level));`
  - `_cleanup_` (macro, line 43) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## man/notify-selfcontained-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `sockaddr_union` (union, line 35)
  - `closep` (function, line 25) `static void closep(int *fd)`
  - `notify` (function, line 33) `static int notify(const char *message)`
  - `notify_ready` (function, line 86) `static int notify_ready(void)`
  - `notify_reloading` (function, line 90) `static int notify_reloading(void)`
  - `notify_stopping` (function, line 114) `static int notify_stopping(void)`
  - `signal_handler` (function, line 121) `static void signal_handler(int sig)`
  - `main` (function, line 128) `int main(int argc, char **argv)`
  - `close` (function, line 29) `close(*fd);`
  - `memcpy` (function, line 66) `memcpy(socket_addr.sun.sun_path, socket_path, path_length);`
  - `sigemptyset` (function, line 137) `sigemptyset(&sa.sa_mask);`
  - `sigaction` (function, line 138) `sigaction(SIGHUP, &sa, NULL);`
  - `fprintf` (function, line 148) `fprintf(stderr, "Failed to notify readiness to $NOTIFY_SOCKET: %s\n", strerror(-r));`
  - `sleep` (function, line 177) `sleep(5);`
  - `_GNU_SOURCE` (macro, line 9) `#define _GNU_SOURCE`
  - `_cleanup_` (macro, line 23) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/signal.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/stddef.h`

## man/notify-selfcontained-example.py
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Implement the systemd notify protocol without external dependencies. Supports both readi
- Language: py
- Symbols:
  - `notify` (function, line 21) `def notify(message)`
  - `notify_ready` (function, line 40) `def notify_ready()`
  - `notify_reloading` (function, line 43) `def notify_reloading()`
  - `notify_stopping` (function, line 47) `def notify_stopping()`
  - `reload` (function, line 50) `def reload(signum, frame)`
  - `terminate` (function, line 54) `def terminate(signum, frame)`
  - `main` (function, line 58) `def main()`

## man/path-documents.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(void)`
  - `printf` (function, line 14) `printf("~/Documents: %s\n", t);`
  - `free` (function, line 16) `free(t);`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-path.h`

## man/print-unit-path-call-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `log_error` (function, line 22) `static int log_error(int error, const char *message)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `fprintf` (function, line 24) `fprintf(stderr, "%s: %s\n", message, strerror(-error));`
  - `printf` (function, line 46) `printf("Unit path is \"%s\".\n", ans);`
  - `_cleanup_` (macro, line 16) `#define _cleanup_(f)`
  - `DESTINATION` (macro, line 18) `#define DESTINATION`
  - `PATH` (macro, line 19) `#define PATH`
  - `INTERFACE` (macro, line 20) `#define INTERFACE`
  - `MEMBER` (macro, line 21) `#define MEMBER`
- Depends on: `src/include/musl/stdio.h`, `src/include/uapi/linux/sched/types.h`, `src/systemd/sd-bus.h`

## man/print-unit-path.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `log_error` (function, line 22) `static int log_error(int error, const char *message)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `fprintf` (function, line 24) `fprintf(stderr, "%s: %s\n", message, strerror(-error));`
  - `printf` (function, line 55) `printf("Unit path is \"%s\".\n", ans);`
  - `_cleanup_` (macro, line 16) `#define _cleanup_(f)`
  - `DESTINATION` (macro, line 18) `#define DESTINATION`
  - `PATH` (macro, line 19) `#define PATH`
  - `INTERFACE` (macro, line 20) `#define INTERFACE`
  - `MEMBER` (macro, line 21) `#define MEMBER`
- Depends on: `src/include/musl/stdio.h`, `src/include/uapi/linux/sched/types.h`, `src/systemd/sd-bus.h`

## man/sd-bus-container-append.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `append_strings_to_message` (function, line 4) `int append_strings_to_message(sd_bus_message *m, const char *const *arr)`
  - `sd_bus_message_close_container` (function, line 18) `return sd_bus_message_close_container(m);`
- Depends on: `src/systemd/sd-bus.h`

## man/sd-bus-container-read.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `read_strings_from_message` (function, line 6) `int read_strings_from_message(sd_bus_message *m)`
  - `printf` (function, line 22) `printf("%s\n", s);`
  - `sd_bus_message_exit_container` (function, line 25) `return sd_bus_message_exit_container(m);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-bus.h`

## man/sd_bus_error-example.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `writer_with_negative_errno_return` (function, line 7) `int writer_with_negative_errno_return(int fd, sd_bus_error *error)`
  - `write` (function, line 16) `* value that write(2) set for us. */ return sd_bus_error_set_errnof(error, errno, "Failed to write to fd %i: %s", fd, strerror(errno));`
- Depends on: `src/include/musl/string.h`, `src/systemd/sd-bus.h`

## man/sd_bus_service_reconnect.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 50)
  - `log_error` (function, line 44) `static int log_error(int r, const char *str)`
  - `property_get` (function, line 55) `static int property_get(
                sd_bus *bus,
                const char *path,
         ...`
  - `on_disconnect` (function, line 88) `static int on_disconnect(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `request_name_callback` (function, line 105) `static int request_name_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `setup` (function, line 124) `static int setup(object *o)`
  - `main` (function, line 224) `int main(int argc, char **argv)`
  - `fprintf` (function, line 46) `fprintf(stderr, "%s failed: %s\n", str, strerror(-r));`
  - `sd_bus_error_setf` (function, line 69) `return sd_bus_error_setf(error, SD_BUS_ERROR_UNKNOWN_PROPERTY, "Unknown property '%s'", property);`
  - `_cleanup_` (macro, line 42) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-bus.h`

## man/sd_device_enumerator_add_match_parent-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(void)`
  - `fprintf` (function, line 15) `fprintf(stderr, "Failed to create device enumerator: %s\n", strerror(-r));`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-device.h`

## man/sd_device_enumerator_new-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 5) `int main(void)`
  - `fprintf` (function, line 12) `fprintf(stderr, "Failed to create enumerator: %s\n", strerror(-r));`
  - `sd_device_enumerator_ref` (function, line 15) `sd_device_enumerator_ref(enumerator);`
  - `sd_device_enumerator_unref` (function, line 17) `sd_device_enumerator_unref(enumerator);`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-device.h`

## man/send-unit-files-changed.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `send_unit_files_changed` (function, line 5) `int send_unit_files_changed(sd_bus *bus)`
  - `sd_bus_send` (function, line 16) `return sd_bus_send(bus, message, NULL);`
  - `_cleanup_` (macro, line 4) `#define _cleanup_(f)`
- Depends on: `src/systemd/sd-bus.h`

## man/tpm2-crypttab.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Enroll the TPM2 security chip in the LUKS2 volume, and bind it to PCR 7 only. Replace /d
- Language: sh

## man/vtable-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 13)
  - `method` (function, line 17) `static int method(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `main` (function, line 88) `int main(int argc, char **argv)`
  - `printf` (function, line 20) `printf("Got called with userdata=%p\n", userdata);`
  - `fprintf` (function, line 31) `fprintf(stderr, "sd_bus_message_read() failed: %s\n", strerror(-r));`
  - `sd_bus_default` (function, line 92) `sd_bus_default(&bus);`
  - `free` (function, line 139) `free(object.name);`
  - `_GNU_SOURCE` (macro, line 2) `#define _GNU_SOURCE`
  - `_cleanup_` (macro, line 10) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/uapi/linux/stddef.h`, `src/systemd/sd-bus.h`

## man/yubikey-crypttab.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Destroy any old key on the Yubikey (careful!)
- Language: sh
