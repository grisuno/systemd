# Subsystem: locale

## src/locale/localectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StatusInfo` (struct, line 41)
  - `status_info_clear` (function, line 50) `static void status_info_clear(StatusInfo *info)`
  - `print_status_info` (function, line 57) `static int print_status_info(StatusInfo *i)`
  - `verb_show_status` (function, line 153) `static int verb_show_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_locale` (function, line 185) `static int verb_set_locale(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_locales` (function, line 213) `static int verb_list_locales(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_vconsole_keymap` (function, line 227) `static int verb_set_vconsole_keymap(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_vconsole_keymaps` (function, line 251) `static int verb_list_vconsole_keymaps(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_x11_keymap` (function, line 266) `static int verb_set_x11_keymap(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `xkb_directory` (function, line 293) `static const char* xkb_directory(void)`
  - `verb_list_x11_keymaps` (function, line 301) `static int verb_list_x11_keymaps(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 407) `static int help(void)`
  - `verb_help` (function, line 448) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 452) `static int parse_argv(int argc, char *argv[])`
  - `localectl_main` (function, line 525) `static int localectl_main(sd_bus *bus, int argc, char *argv[])`
  - `run` (function, line 545) `static int run(int argc, char *argv[])`
  - `LOCALE_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 32)

## src/locale/localed-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `x11_context_verify_and_warn` (function, line 31) `int x11_context_verify_and_warn(const X11Context *xc, int log_level, sd_bus_error *error)`
  - `verify_keymap` (function, line 60) `static int verify_keymap(const char *keymap, int log_level, sd_bus_error *error)`
  - `vc_context_verify_and_warn` (function, line 81) `int vc_context_verify_and_warn(const VCContext *vc, int log_level, sd_bus_error *error)`
  - `context_clear` (function, line 101) `void context_clear(Context *c)`
  - `context_get_x11_context` (function, line 116) `X11Context *context_get_x11_context(Context *c)`
  - `locale_read_data` (function, line 128) `int locale_read_data(Context *c, sd_bus_message *m)`
  - `vconsole_read_data` (function, line 143) `int vconsole_read_data(Context *c, sd_bus_message *m)`
  - `x11_read_data` (function, line 200) `int x11_read_data(Context *c, sd_bus_message *m)`
  - `vconsole_write_data` (function, line 296) `int vconsole_write_data(Context *c)`
  - `x11_write_data` (function, line 331) `int x11_write_data(Context *c)`
  - `locale_gen_check_available` (function, line 389) `bool locale_gen_check_available(void)`
  - `locale_encoding_is_utf8_or_unspecified` (function, line 409) `static bool locale_encoding_is_utf8_or_unspecified(const char *locale)`
  - `locale_gen_locale_supported` (function, line 413) `static int locale_gen_locale_supported(const char *locale_entry)`
  - `locale_gen_enable_locale` (function, line 452) `int locale_gen_enable_locale(const char *locale)`
  - `locale_gen_run` (function, line 576) `int locale_gen_run(void)`

## src/locale/localed-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Context` (struct, line 11)
  - `x11_context_verify` (function, line 28) `static inline int x11_context_verify(const X11Context *xc)`
  - `vc_context_verify` (function, line 34) `static inline int vc_context_verify(const VCContext *vc)`

## src/locale/localed.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vconsole_reload` (function, line 26) `static int vconsole_reload(sd_bus *bus)`
  - `property_get_locale` (function, line 38) `static int property_get_locale(
                sd_bus *bus,
                const char *path,
  ...`
  - `property_get_vconsole` (function, line 62) `static int property_get_vconsole(
                sd_bus *bus,
                const char *path,
...`
  - `property_get_xkb` (function, line 88) `static int property_get_xkb(
                sd_bus *bus,
                const char *path,
     ...`
  - `process_locale_list_item` (function, line 125) `static int process_locale_list_item(
                const char *assignment,
                char...`
  - `locale_gen_process_locale` (function, line 161) `static int locale_gen_process_locale(char *new_locale[static _VARIABLE_LC_MAX], sd_bus_error *error)`
  - `method_set_locale` (function, line 204) `static int method_set_locale(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `STRV_FOREACH` (function, line 239) `STRV_FOREACH(i, l)`
  - `method_set_vc_keyboard` (function, line 327) `static int method_set_vc_keyboard(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `method_set_x11_keyboard` (function, line 445) `static int method_set_x11_keyboard(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `connect_bus` (function, line 586) `static int connect_bus(Context *c, sd_event *event, sd_bus **_bus)`
  - `context_check_idle` (function, line 619) `static bool context_check_idle(void *userdata)`
  - `run` (function, line 625) `static int run(int argc, char *argv[])`

## src/locale/test-localed-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 10) `TEST(find_language_fallback)`
  - `TEST` (function, line 26) `TEST(find_converted_keymap)`
  - `ASSERT_OK_ZERO` (function, line 30) `ASSERT_OK_ZERO(find_converted_keymap(
                        &(X11Context)`
  - `ASSERT_OK` (function, line 37) `ASSERT_OK(r = find_converted_keymap(
                        &(X11Context)`
  - `ASSERT_OK_POSITIVE` (function, line 47) `ASSERT_OK_POSITIVE(find_converted_keymap(
                        &(X11Context)`
  - `TEST` (function, line 55) `TEST(find_legacy_keymap)`
  - `TEST` (function, line 72) `TEST(vconsole_convert_to_x11)`
  - `TEST` (function, line 142) `TEST(x11_convert_to_vconsole)`
  - `intro` (function, line 223) `static int intro(void)`

## src/locale/xkbcommon-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_xkbcommon` (function, line 18) `static int dlopen_xkbcommon(void)`
  - `_printf_` (function, line 33) `_printf_(3, 0)
static void log_xkb(struct xkb_context *ctx, enum xkb_log_level lvl, const char *f...`
  - `verify_xkb_rmlvo` (function, line 46) `int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, const char *opti...`

## src/locale/xkbcommon-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verify_xkb_rmlvo` (function, line 19) `static inline int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, co...`
