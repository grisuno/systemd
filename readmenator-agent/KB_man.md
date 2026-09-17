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
  - `main` (function, line 9) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 3) `#define _GNU_SOURCE`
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
  - `event_prepare` (function, line 13) `static gboolean event_prepare(GSource *source, gint *timeout_)`
  - `event_check` (function, line 17) `static gboolean event_check(GSource *source)`
  - `event_dispatch` (function, line 21) `static gboolean event_dispatch(GSource *source, GSourceFunc callback, gpointer user_data)`
  - `event_finalize` (function, line 25) `static void event_finalize(GSource *source)`
  - `g_sd_event_create_source` (function, line 36) `GSource *g_sd_event_create_source(sd_event *event)`
- Depends on: `src/include/musl/stdlib.h`, `src/systemd/sd-event.h`

## man/hwdb-usb-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `print_usb_properties` (function, line 8) `int print_usb_properties(uint16_t vid, uint16_t pid)`
  - `main` (function, line 28) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 3) `#define _GNU_SOURCE`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-hwdb.h`

## man/id128-app-specific.c
- Layer: testing
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 8) `int main(int argc, char *argv[])`
  - `OUR_APPLICATION_ID` (macro, line 6) `#define OUR_APPLICATION_ID`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-id128.h`

## man/inotify-watch-tmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `inotify_handler` (function, line 11) `static int inotify_handler(sd_event_source *source,
                           const struct inoti...`
  - `main` (function, line 36) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 9) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/systemd/sd-event.h`

## man/journal-enumerate-fields.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-foreach.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH` (function, line 16) `SD_JOURNAL_FOREACH(j)`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-poll.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `wait_for_changes` (function, line 8) `int wait_for_changes(sd_journal *j)`
  - `_GNU_SOURCE` (macro, line 3) `#define _GNU_SOURCE`
- Depends on: `src/systemd/sd-journal.h`

## man/journal-iterate-unique.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-iterate-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-journal.h`

## man/journal-stream-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 11) `int main(int argc, char *argv[])`
  - `_GNU_SOURCE` (macro, line 3) `#define _GNU_SOURCE`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-journal.h`

## man/logcontrol-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 77)
  - `LogTarget` (enum, line 51)
  - `log_error` (function, line 46) `static int log_error(int log_level, int error, const char *str)`
  - `property_get` (function, line 83) `static int property_get(
                sd_bus *bus,
                const char *path,
         ...`
  - `property_set` (function, line 109) `static int property_set(
                sd_bus *bus,
                const char *path,
         ...`
  - `main` (function, line 183) `int main(int argc, char **argv)`
  - `syslog` (function, line 198) `* Programs using syslog() instead of sd_journal can use this API to cut logs * emission at the source. */ setlogmask(LOG_UPTO(o.log_level));`
  - `_cleanup_` (macro, line 44) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-journal.h`

## man/notify-selfcontained-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `sockaddr_union` (union, line 35)
  - `closep` (function, line 26) `static void closep(int *fd)`
  - `notify` (function, line 34) `static int notify(const char *message)`
  - `notify_ready` (function, line 87) `static int notify_ready(void)`
  - `notify_reloading` (function, line 91) `static int notify_reloading(void)`
  - `notify_stopping` (function, line 115) `static int notify_stopping(void)`
  - `signal_handler` (function, line 122) `static void signal_handler(int sig)`
  - `main` (function, line 129) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 10) `#define _GNU_SOURCE`
  - `_cleanup_` (macro, line 24) `#define _cleanup_(f)`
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
  - `main` (function, line 7) `int main(void)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-path.h`

## man/print-unit-path-call-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `log_error` (function, line 23) `static int log_error(int error, const char *message)`
  - `main` (function, line 28) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 17) `#define _cleanup_(f)`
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
  - `log_error` (function, line 23) `static int log_error(int error, const char *message)`
  - `main` (function, line 28) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 17) `#define _cleanup_(f)`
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
  - `append_strings_to_message` (function, line 5) `int append_strings_to_message(sd_bus_message *m, const char *const *arr)`
- Depends on: `src/systemd/sd-bus.h`

## man/sd-bus-container-read.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `read_strings_from_message` (function, line 7) `int read_strings_from_message(sd_bus_message *m)`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-bus.h`

## man/sd_bus_error-example.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `writer_with_negative_errno_return` (function, line 8) `int writer_with_negative_errno_return(int fd, sd_bus_error *error)`
  - `write` (function, line 16) `* value that write(2) set for us. */ return sd_bus_error_set_errnof(error, errno, "Failed to write to fd %i: %s", fd, strerror(errno));`
- Depends on: `src/include/musl/string.h`, `src/systemd/sd-bus.h`

## man/sd_bus_service_reconnect.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 50)
  - `log_error` (function, line 45) `static int log_error(int r, const char *str)`
  - `property_get` (function, line 56) `static int property_get(
                sd_bus *bus,
                const char *path,
         ...`
  - `on_disconnect` (function, line 89) `static int on_disconnect(sd_bus_message *message, void *userdata, sd_bus_error *ret_error)`
  - `request_name_callback` (function, line 105) `static int request_name_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `setup` (function, line 125) `static int setup(object *o)`
  - `main` (function, line 225) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 43) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/systemd/sd-bus.h`

## man/sd_device_enumerator_add_match_parent-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(void)`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-device.h`

## man/sd_device_enumerator_new-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(void)`
- Depends on: `src/include/musl/stdio.h`, `src/systemd/sd-device.h`

## man/send-unit-files-changed.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `send_unit_files_changed` (function, line 6) `int send_unit_files_changed(sd_bus *bus)`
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
  - `method` (function, line 18) `static int method(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `main` (function, line 89) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 3) `#define _GNU_SOURCE`
  - `_cleanup_` (macro, line 11) `#define _cleanup_(f)`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/uapi/linux/stddef.h`, `src/systemd/sd-bus.h`

## man/yubikey-crypttab.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Destroy any old key on the Yubikey (careful!)
- Language: sh
