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
  - `json_dispatch_config` (function, line 15) `static int json_dispatch_config(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_entries` (function, line 29) `static int json_dispatch_entries(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 33) `JSON_VARIANT_ARRAY_FOREACH(entry, variant)`
  - `json_dispatch_loader` (function, line 65) `static int json_dispatch_loader(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `LLVMFuzzerTestOneInput` (function, line 85) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-bus-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-calendarspec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `header` (struct, line 8)
  - `LLVMFuzzerTestOneInput` (function, line 18) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-env-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 9) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-hostname-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-main.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 23) `int main(int argc, char **argv)`
  - `NUMBER_OF_RUNS` (macro, line 22)

## src/fuzz/fuzz-time-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 6) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-udev-database.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-user-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-varlink-idl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 9) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz-varlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_something` (function, line 14) `static int method_something(sd_varlink *v, sd_json_variant *p, sd_varlink_method_flags_t flags, v...`
  - `reply_callback` (function, line 19) `static int reply_callback(sd_varlink *v, sd_json_variant *p, const char *error_id, sd_varlink_rep...`
  - `io_callback` (function, line 24) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `idle_callback` (function, line 75) `static int idle_callback(sd_event_source *s, void *userdata)`
  - `LLVMFuzzerTestOneInput` (function, line 83) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/fuzz/fuzz.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `data_to_file` (function, line 14) `static inline FILE* data_to_file(const uint8_t *data, size_t size)`
  - `outside_size_range` (function, line 25) `static inline bool outside_size_range(size_t size, size_t lower, size_t upper)`
  - `fuzz_setup_logging` (function, line 32) `static inline void fuzz_setup_logging(void)`
  - `DO_NOT_OPTIMIZE` (macro, line 42)
