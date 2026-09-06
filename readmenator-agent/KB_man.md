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
  - `_GNU_SOURCE` (macro, line 2)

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
  - `event_prepare` (function, line 12) `static gboolean event_prepare(GSource *source, gint *timeout_)`
  - `event_check` (function, line 16) `static gboolean event_check(GSource *source)`
  - `event_dispatch` (function, line 20) `static gboolean event_dispatch(GSource *source, GSourceFunc callback, gpointer user_data)`
  - `event_finalize` (function, line 24) `static void event_finalize(GSource *source)`
  - `g_sd_event_create_source` (function, line 35) `GSource *g_sd_event_create_source(sd_event *event)`

## man/hwdb-usb-device.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `print_usb_properties` (function, line 7) `int print_usb_properties(uint16_t vid, uint16_t pid)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 2)

## man/id128-app-specific.c
- Layer: testing
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
  - `OUR_APPLICATION_ID` (macro, line 5)

## man/inotify-watch-tmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `inotify_handler` (function, line 10) `static int inotify_handler(sd_event_source *source,
                           const struct inoti...`
  - `main` (function, line 35) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 8)

## man/journal-enumerate-fields.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`

## man/journal-iterate-foreach.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH` (function, line 16) `SD_JOURNAL_FOREACH(j)`

## man/journal-iterate-poll.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `wait_for_changes` (function, line 7) `int wait_for_changes(sd_journal *j)`
  - `_GNU_SOURCE` (macro, line 2)

## man/journal-iterate-unique.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`

## man/journal-iterate-wait.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(int argc, char *argv[])`

## man/journal-stream-fd.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
  - `_GNU_SOURCE` (macro, line 2)

## man/logcontrol-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `object` (struct, line 77)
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
  - `_cleanup_` (macro, line 43)

## man/notify-selfcontained-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `closep` (function, line 25) `static void closep(int *fd)`
  - `notify` (function, line 33) `static int notify(const char *message)`
  - `notify_ready` (function, line 86) `static int notify_ready(void)`
  - `notify_reloading` (function, line 90) `static int notify_reloading(void)`
  - `notify_stopping` (function, line 114) `static int notify_stopping(void)`
  - `signal_handler` (function, line 121) `static void signal_handler(int sig)`
  - `main` (function, line 128) `int main(int argc, char **argv)`
  - `_GNU_SOURCE` (macro, line 9)
  - `_cleanup_` (macro, line 23)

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

## man/print-unit-path-call-method.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `log_error` (function, line 22) `static int log_error(int error, const char *message)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 16)
  - `DESTINATION` (macro, line 18)
  - `PATH` (macro, line 19)
  - `INTERFACE` (macro, line 20)
  - `MEMBER` (macro, line 21)

## man/print-unit-path.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `log_error` (function, line 22) `static int log_error(int error, const char *message)`
  - `main` (function, line 27) `int main(int argc, char **argv)`
  - `_cleanup_` (macro, line 16)
  - `DESTINATION` (macro, line 18)
  - `PATH` (macro, line 19)
  - `INTERFACE` (macro, line 20)
  - `MEMBER` (macro, line 21)

## man/sd-bus-container-append.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `append_strings_to_message` (function, line 4) `int append_strings_to_message(sd_bus_message *m, const char *const *arr)`

## man/sd-bus-container-read.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `read_strings_from_message` (function, line 6) `int read_strings_from_message(sd_bus_message *m)`

## man/sd_bus_error-example.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `writer_with_negative_errno_return` (function, line 7) `int writer_with_negative_errno_return(int fd, sd_bus_error *error)`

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
  - `_cleanup_` (macro, line 42)

## man/sd_device_enumerator_add_match_parent-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 6) `int main(void)`

## man/sd_device_enumerator_new-example.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `main` (function, line 5) `int main(void)`

## man/send-unit-files-changed.c
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0
- Language: c
- Symbols:
  - `send_unit_files_changed` (function, line 5) `int send_unit_files_changed(sd_bus *bus)`
  - `_cleanup_` (macro, line 4)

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
  - `_GNU_SOURCE` (macro, line 2)
  - `_cleanup_` (macro, line 10)

## man/yubikey-crypttab.sh
- Layer: utility
- Doc: SPDX-License-Identifier: MIT-0  Destroy any old key on the Yubikey (careful!)
- Language: sh
