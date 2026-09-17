# Subsystem: locale

## src/locale/localectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 41)
  - `status_info_clear` (function, line 51) `static void status_info_clear(StatusInfo *info)`
  - `print_status_info` (function, line 58) `static int print_status_info(StatusInfo *i)`
  - `verb_show_status` (function, line 154) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_locale` (function, line 186) `static int verb_set_locale(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_locales` (function, line 214) `static int verb_list_locales(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_vconsole_keymap` (function, line 228) `static int verb_set_vconsole_keymap(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_vconsole_keymaps` (function, line 252) `static int verb_list_vconsole_keymaps(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_x11_keymap` (function, line 267) `static int verb_set_x11_keymap(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `xkb_directory` (function, line 294) `static const char* xkb_directory(void)`
  - `verb_list_x11_keymaps` (function, line 302) `static int verb_list_x11_keymaps(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 408) `static int help(void)`
  - `verb_help` (function, line 449) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 453) `static int parse_argv(int argc, char *argv[])`
  - `localectl_main` (function, line 526) `static int localectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 546) `static int run(int argc, char *argv[])`
  - `LOCALE_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 32) `#define LOCALE_SLOW_BUS_CALL_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/kbd-util.h`, `src/shared/locale-setup.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

## src/locale/localed-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `x11_context_verify_and_warn` (function, line 32) `int x11_context_verify_and_warn(const X11Context *xc, int log_level, sd_bus_error *error)`
  - `verify_keymap` (function, line 61) `static int verify_keymap(const char *keymap, int log_level, sd_bus_error *error)`
  - `vc_context_verify_and_warn` (function, line 82) `int vc_context_verify_and_warn(const VCContext *vc, int log_level, sd_bus_error *error)`
  - `context_clear` (function, line 102) `void context_clear(Context *c)`
  - `context_get_x11_context` (function, line 117) `X11Context *context_get_x11_context(Context *c)`
  - `locale_read_data` (function, line 129) `int locale_read_data(Context *c, sd_bus_message *m)`
  - `vconsole_read_data` (function, line 144) `int vconsole_read_data(Context *c, sd_bus_message *m)`
  - `x11_read_data` (function, line 201) `int x11_read_data(Context *c, sd_bus_message *m)`
  - `vconsole_write_data` (function, line 297) `int vconsole_write_data(Context *c)`
  - `x11_write_data` (function, line 332) `int x11_write_data(Context *c)`
  - `locale_gen_check_available` (function, line 390) `bool locale_gen_check_available(void)`
  - `locale_encoding_is_utf8_or_unspecified` (function, line 409) `static bool locale_encoding_is_utf8_or_unspecified(const char *locale)`
  - `locale_gen_locale_supported` (function, line 414) `static int locale_gen_locale_supported(const char *locale_entry)`
  - `locale_gen_enable_locale` (function, line 453) `int locale_gen_enable_locale(const char *locale)`
  - `locale_gen_run` (function, line 577) `int locale_gen_run(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/locale/localed-util.h`, `src/locale/xkbcommon-util.h`, `src/shared/copy.h`, `src/shared/kbd-util.h`, `src/shared/mkdir-label.h`, `src/systemd/sd-bus.h`

## src/locale/localed-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Context` (struct, line 11)
  - `x11_context_verify` (function, line 28) `static inline int x11_context_verify(const X11Context *xc)`
  - `vc_context_verify` (function, line 34) `static inline int vc_context_verify(const VCContext *vc)`
  - `x11_context_verify_and_warn` (function, line 27) `int x11_context_verify_and_warn(const X11Context *xc, int log_level, sd_bus_error *error);`
  - `context_get_x11_context` (function, line 31) `X11Context *context_get_x11_context(Context *c);`
  - `vc_context_verify_and_warn` (function, line 33) `int vc_context_verify_and_warn(const VCContext *vc, int log_level, sd_bus_error *error);`
  - `locale_read_data` (function, line 38) `int locale_read_data(Context *c, sd_bus_message *m);`
  - `vconsole_read_data` (function, line 39) `int vconsole_read_data(Context *c, sd_bus_message *m);`
  - `x11_read_data` (function, line 40) `int x11_read_data(Context *c, sd_bus_message *m);`
  - `context_clear` (function, line 42) `void context_clear(Context *c);`
  - `vconsole_write_data` (function, line 43) `int vconsole_write_data(Context *c);`
  - `x11_write_data` (function, line 44) `int x11_write_data(Context *c);`
  - `locale_gen_check_available` (function, line 46) `bool locale_gen_check_available(void);`
  - `locale_gen_enable_locale` (function, line 47) `int locale_gen_enable_locale(const char *locale);`
  - `locale_gen_run` (function, line 48) `int locale_gen_run(void);`
- Depends on: `src/shared/locale-setup.h`, `src/shared/shared-forward.h`, `src/shared/vconsole-util.h`
- Imported by: `src/locale/localed-util.c`, `src/locale/localed.c`, `src/locale/test-localed-util.c`

## src/locale/localed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vconsole_reload` (function, line 27) `static int vconsole_reload(sd_bus *bus)`
  - `property_get_locale` (function, line 39) `static int property_get_locale(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_vconsole` (function, line 63) `static int property_get_vconsole(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_xkb` (function, line 89) `static int property_get_xkb(
                sd_bus *bus,
                const char *path,
     ...`
  - `process_locale_list_item` (function, line 126) `static int process_locale_list_item(
                const char *assignment,
                char...`
  - `locale_gen_process_locale` (function, line 162) `static int locale_gen_process_locale(char *new_locale[static _VARIABLE_LC_MAX], sd_bus_error *error)`
  - `method_set_locale` (function, line 205) `static int method_set_locale(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 239) `STRV_FOREACH(i, l)`
  - `method_set_vc_keyboard` (function, line 328) `static int method_set_vc_keyboard(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_x11_keyboard` (function, line 446) `static int method_set_x11_keyboard(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 587) `static int connect_bus(Context *c, sd_event *event, sd_bus **_bus)`
  - `context_check_idle` (function, line 620) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 626) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/locale/localed-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/locale/test-localed-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(find_language_fallback)`
  - `TEST` (function, line 27) `TEST(find_converted_keymap)`
  - `ASSERT_OK_ZERO` (function, line 31) `ASSERT_OK_ZERO(find_converted_keymap(
                        &(X11Context)`
  - `ASSERT_OK` (function, line 38) `ASSERT_OK(r = find_converted_keymap(
                        &(X11Context)`
  - `ASSERT_OK_POSITIVE` (function, line 48) `ASSERT_OK_POSITIVE(find_converted_keymap(
                        &(X11Context)`
  - `TEST` (function, line 56) `TEST(find_legacy_keymap)`
  - `TEST` (function, line 73) `TEST(vconsole_convert_to_x11)`
  - `TEST` (function, line 143) `TEST(x11_convert_to_vconsole)`
  - `intro` (function, line 224) `static int intro(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/musl/stdlib.h`, `src/locale/localed-util.h`, `src/shared/tests.h`

## src/locale/xkbcommon-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_xkbcommon` (function, line 19) `static int dlopen_xkbcommon(void)`
  - `_printf_` (function, line 34) `_printf_(3, 0)
static void log_xkb(struct xkb_context *ctx, enum xkb_log_level lvl, const char *f...`
  - `verify_xkb_rmlvo` (function, line 47) `int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, const char *opti...`
- Depends on: `src/basic/dlfcn-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/locale/xkbcommon-util.h`, `src/systemd/sd-dlopen.h`

## src/locale/xkbcommon-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verify_xkb_rmlvo` (function, line 20) `static inline int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, co...`
  - `DLSYM_PROTOTYPE` (function, line 10) `extern DLSYM_PROTOTYPE(xkb_context_new);`
- Depends on: `src/basic/dlfcn-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/locale/localed-util.c`, `src/locale/xkbcommon-util.c`
