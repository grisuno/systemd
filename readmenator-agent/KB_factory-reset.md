# Subsystem: factory-reset

## src/factory-reset/factory-reset-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 10) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 12) `assert(dest_early);`
  - `log_debug` (function, line 18) `log_debug("Not in factory reset mode, skipping.");`
  - `generator_add_symlink` (function, line 26) `return generator_add_symlink(dest_early, SPECIAL_BASIC_TARGET, "wants", "factory-reset-now.target");`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 28) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/basic/special.h`, `src/shared/factory-reset.h`, `src/shared/generator.h`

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
  - `printf` (function, line 36) `printf("%1$s [OPTIONS...] COMMAND\n" "\n%5$sQuery, request, cancel factory reset operation.%6$s\n" "\n%3$sCommands:%4$s\n" " status Report current factory reset status\n" " request Request a factory r`
  - `assert` (function, line 75) `assert(argc >= 0);`
  - `version` (function, line 84) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 98) `default: assert_not_reached();`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 175) `SD_JSON_BUILD_PAIR_STRING("osReleaseId", id), JSON_BUILD_PAIR_STRING_NON_EMPTY("osReleaseVersionId", version_id), JSON_BUILD_PAIR_STRING_NON_EMPTY("osReleaseImageId", image_id), JSON_BUILD_PAIR_STRING`
  - `log_debug` (function, line 191) `log_debug("Set EFI variable FactoryResetRequest to '%s'.", formatted);`
  - `sd_varlink_replybo` (function, line 317) `return sd_varlink_replybo(link, SD_JSON_BUILD_PAIR_STRING("mode", factory_reset_mode_to_string(f)));`
  - `log_setup` (function, line 371) `log_setup();`
  - `dispatch_verb` (function, line 380) `return dispatch_verb(argc, argv, verbs, /* userdata= */ NULL);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 383) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fs-util.h`, `src/basic/os-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/factory-reset.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/shared/varlink-io.systemd.FactoryReset.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`
