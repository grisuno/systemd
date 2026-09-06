# Subsystem: factory-reset

## src/factory-reset/factory-reset-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 10) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/factory-reset/factory-reset-tool.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 59) `static int parse_argv(int argc, char *argv[])`
  - `verb_status` (function, line 111) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_request` (function, line 132) `static int verb_request(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_cancel` (function, line 199) `static int verb_cancel(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `retrigger_block_devices` (function, line 227) `static int retrigger_block_devices(void)`
  - `FOREACH_DEVICE` (function, line 257) `FOREACH_DEVICE(e, d)`
  - `verb_complete` (function, line 271) `static int verb_complete(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_get_factory_reset_mode` (function, line 304) `static int vl_method_get_factory_reset_mode(sd_varlink *link, sd_json_variant *parameters, sd_var...`
  - `vl_method_can_request_factory_reset` (function, line 320) `static int vl_method_can_request_factory_reset(sd_varlink *link, sd_json_variant *parameters, sd_...`
  - `varlink_service` (function, line 332) `static int varlink_service(void)`
  - `run` (function, line 360) `static int run(int argc, char *argv[])`
