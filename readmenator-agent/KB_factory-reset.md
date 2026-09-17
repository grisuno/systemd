# Subsystem: factory-reset

## src/factory-reset/factory-reset-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/log.h`, `src/basic/special.h`, `src/shared/factory-reset.h`, `src/shared/generator.h`

## src/factory-reset/factory-reset-tool.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 29) `static int help(void)`
  - `parse_argv` (function, line 60) `static int parse_argv(int argc, char *argv[])`
  - `verb_status` (function, line 112) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_request` (function, line 133) `static int verb_request(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_cancel` (function, line 200) `static int verb_cancel(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `retrigger_block_devices` (function, line 228) `static int retrigger_block_devices(void)`
  - `FOREACH_DEVICE` (function, line 258) `FOREACH_DEVICE(e, d)`
  - `verb_complete` (function, line 272) `static int verb_complete(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_get_factory_reset_mode` (function, line 305) `static int vl_method_get_factory_reset_mode(sd_varlink *link, sd_json_variant *parameters, sd_var...`
  - `vl_method_can_request_factory_reset` (function, line 321) `static int vl_method_can_request_factory_reset(sd_varlink *link, sd_json_variant *parameters, sd_...`
  - `varlink_service` (function, line 333) `static int varlink_service(void)`
  - `run` (function, line 361) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fs-util.h`, `src/basic/os-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/factory-reset.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/shared/varlink-io.systemd.FactoryReset.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`
