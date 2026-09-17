# Subsystem: fuzz

## src/fuzz/fuzz-bootspec-gen.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## src/fuzz/fuzz-bootspec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_dispatch_config` (function, line 16) `static int json_dispatch_config(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_entries` (function, line 30) `static int json_dispatch_entries(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 34) `JSON_VARIANT_ARRAY_FOREACH(entry, variant)`
  - `json_dispatch_loader` (function, line 66) `static int json_dispatch_loader(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `LLVMFuzzerTestOneInput` (function, line 86) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/strv.h`, `src/fuzz/fuzz.h`, `src/include/musl/string.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bootspec.h`, `src/systemd/sd-json.h`

## src/fuzz/fuzz-bus-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/fuzz/fuzz.h`

## src/fuzz/fuzz-calendarspec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 9) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/fuzz/fuzz.h`, `src/shared/calendarspec.h`

## src/fuzz/fuzz-catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/libsystemd/sd-journal/catalog.h`

## src/fuzz/fuzz-compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `header` (struct, line 8)
  - `LLVMFuzzerTestOneInput` (function, line 19) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/compress.h`, `src/fuzz/fuzz.h`, `src/shared/tests.h`

## src/fuzz/fuzz-env-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/env-file.h`, `src/basic/fd-util.h`, `src/basic/strv.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`

## src/fuzz/fuzz-hostname-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/fuzz/fuzz.h`, `src/shared/hostname-setup.h`

## src/fuzz/fuzz-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/memstream-util.h`, `src/basic/string-util.h`, `src/fuzz/fuzz.h`, `src/systemd/sd-json.h`

## src/fuzz/fuzz-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 24) `int main(int argc, char **argv)`
  - `NUMBER_OF_RUNS` (macro, line 22) `#define NUMBER_OF_RUNS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdlib.h`, `src/shared/tests.h`

## src/fuzz/fuzz-time-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/time-util.h`, `src/fuzz/fuzz.h`

## src/fuzz/fuzz-udev-database.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 9) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/libsystemd/sd-device/device-internal.h`, `src/libsystemd/sd-device/device-private.h`

## src/fuzz/fuzz-user-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/fuzz/fuzz.h`, `src/include/musl/stdio.h`, `src/shared/user-record.h`, `src/systemd/sd-json.h`

## src/fuzz/fuzz-varlink-idl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/fuzz/fuzz.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/systemd/sd-varlink-idl.h`

## src/fuzz/fuzz-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_something` (function, line 15) `static int method_something(sd_varlink *v, sd_json_variant *p, sd_varlink_method_flags_t flags, v...`
  - `reply_callback` (function, line 20) `static int reply_callback(sd_varlink *v, sd_json_variant *p, const char *error_id, sd_varlink_rep...`
  - `io_callback` (function, line 25) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `idle_callback` (function, line 76) `static int idle_callback(sd_event_source *s, void *userdata)`
  - `LLVMFuzzerTestOneInput` (function, line 84) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/fuzz/fuzz.h`, `src/include/override/sys/socket.h`, `src/systemd/sd-varlink.h`

## src/fuzz/fuzz.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `data_to_file` (function, line 15) `static inline FILE* data_to_file(const uint8_t *data, size_t size)`
  - `outside_size_range` (function, line 25) `static inline bool outside_size_range(size_t size, size_t lower, size_t upper)`
  - `fuzz_setup_logging` (function, line 33) `static inline void fuzz_setup_logging(void)`
  - `LLVMFuzzerTestOneInput` (function, line 13) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size);`
  - `DO_NOT_OPTIMIZE` (macro, line 42) `#define DO_NOT_OPTIMIZE(value)`
- Depends on: `src/basic/fileio.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/shared/log-assert-critical.h`, `src/shared/shared-forward.h`
- Imported by: `src/boot/fuzz-bcd.c`, `src/boot/fuzz-efi-osrel.c`, `src/boot/fuzz-efi-printf.c`, `src/boot/fuzz-efi-string.c`, `src/core/fuzz-execute-serialize.c`, `src/core/fuzz-manager-serialize.c`, `src/core/fuzz-unit-file.c`, `src/fuzz/fuzz-bootspec.c`, `src/fuzz/fuzz-bus-label.c`, `src/fuzz/fuzz-calendarspec.c`, `src/fuzz/fuzz-catalog.c`, `src/fuzz/fuzz-compress.c`, `src/fuzz/fuzz-env-file.c`, `src/fuzz/fuzz-hostname-setup.c`, `src/fuzz/fuzz-json.c`, `src/fuzz/fuzz-main.c`, `src/fuzz/fuzz-time-util.c`, `src/fuzz/fuzz-udev-database.c`, `src/fuzz/fuzz-user-record.c`, `src/fuzz/fuzz-varlink-idl.c`, `src/fuzz/fuzz-varlink.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal/fuzz-journald-audit.c`, `src/journal/fuzz-journald-kmsg.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/fuzz-journald-native.c`, `src/journal/fuzz-journald-stream.c`, `src/journal/fuzz-journald-syslog.c`, `src/libsystemd-network/fuzz-dhcp-client.c`, `src/libsystemd-network/fuzz-dhcp-server-relay.c`, `src/libsystemd-network/fuzz-dhcp-server.c`, `src/libsystemd-network/fuzz-dhcp6-client.c`, `src/libsystemd-network/fuzz-lldp-rx.c`, `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-message.c`, `src/network/fuzz-netdev-parser.c`, `src/network/fuzz-network-parser.c`, `src/nspawn/fuzz-nspawn-oci.c`, `src/nspawn/fuzz-nspawn-settings.c`, `src/resolve/fuzz-dns-packet.c`, `src/resolve/fuzz-etc-hosts.c`, `src/resolve/fuzz-resource-record.c`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/udev/fido_id/fuzz-fido-id-desc.c`, `src/udev/fuzz-udev-rule-parse-value.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/net/fuzz-link-parser.c`, `src/xdg-autostart-generator/fuzz-xdg-desktop.c`
