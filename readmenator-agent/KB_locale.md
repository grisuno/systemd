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
  - `strv_free` (function, line 53) `strv_free(info->locale);`
  - `zero` (function, line 54) `zero(*info);`
  - `assert` (function, line 63) `assert(i);`
  - `assert_se` (function, line 84) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `table_set_ersatz_string` (function, line 87) `table_set_ersatz_string(table, TABLE_ERSATZ_UNSET);`
  - `log_warning` (function, line 91) `log_warning("Warning: Settings on kernel command line override system locale settings in /etc/locale.conf.");`
  - `pager_open` (function, line 221) `pager_open(arg_pager_flags);`
  - `strv_print` (function, line 223) `strv_print(l);`
  - `assert_not_reached` (function, line 332) `else assert_not_reached();`
  - `strv_sort_uniq` (function, line 399) `strv_sort_uniq(list);`
  - `printf` (function, line 415) `printf("%s [OPTIONS...] COMMAND ...\n\n" "%sQuery or change system locale and keyboard settings.%s\n" "\nCommands:\n" " status Show current locale settings\n" " set-locale LOCALE... Set system locale\`
  - `version` (function, line 485) `case ARG_VERSION: return version();`
  - `dispatch_verb` (function, line 542) `return dispatch_verb(argc, argv, verbs, bus);`
  - `setlocale` (function, line 549) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 551) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 563) `DEFINE_MAIN_FUNCTION(run);`
  - `LOCALE_SLOW_BUS_CALL_TIMEOUT_USEC` (macro, line 32) `#define LOCALE_SLOW_BUS_CALL_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/kbd-util.h`, `src/shared/locale-setup.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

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
  - `assert` (function, line 34) `assert(xc);`
  - `log_full_errno` (function, line 40) `return log_full_errno(log_level, SYNTHETIC_ERRNO(EINVAL), "Invalid X11 keyboard layout.");`
  - `locale_context_clear` (function, line 104) `locale_context_clear(&c->locale_context);`
  - `x11_context_clear` (function, line 106) `x11_context_clear(&c->x11_from_xorg);`
  - `vc_context_clear` (function, line 108) `vc_context_clear(&c->vc);`
  - `sd_bus_message_unref` (function, line 136) `sd_bus_message_unref(c->locale_cache);`
  - `locale_context_load` (function, line 140) `return locale_context_load(&c->locale_context, LOCALE_LOAD_LOCALE_CONF | LOCALE_LOAD_ENVIRONMENT | LOCALE_LOAD_SIMPLIFY);`
  - `fputs` (function, line 355) `fputs("# Written by systemd-localed(8), read by systemd-localed and Xorg. It's\n" "# probably wise not to edit this file manually. Use localectl(1) to\n" "# update this file.\n" "Section \"InputClass\`
  - `fputc` (function, line 527) `fputc('\n', fw);`
  - `execl` (function, line 588) `execl(LOCALEGEN_PATH, LOCALEGEN_PATH, NULL);`
  - `_exit` (function, line 589) `_exit(EXIT_FAILURE);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/locale/localed-util.h`, `src/locale/xkbcommon-util.h`, `src/shared/copy.h`, `src/shared/kbd-util.h`, `src/shared/mkdir-label.h`, `src/systemd/sd-bus.h`

## src/locale/localed-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Context` (struct, line 11)
  - `x11_context_verify` (function, line 28) `static inline int x11_context_verify(const X11Context *xc)`
  - `vc_context_verify` (function, line 34) `static inline int vc_context_verify(const VCContext *vc)`
  - `x11_context_verify_and_warn` (function, line 26) `int x11_context_verify_and_warn(const X11Context *xc, int log_level, sd_bus_error *error);`
  - `context_get_x11_context` (function, line 31) `X11Context *context_get_x11_context(Context *c);`
  - `vc_context_verify_and_warn` (function, line 32) `int vc_context_verify_and_warn(const VCContext *vc, int log_level, sd_bus_error *error);`
  - `locale_read_data` (function, line 37) `int locale_read_data(Context *c, sd_bus_message *m);`
  - `vconsole_read_data` (function, line 39) `int vconsole_read_data(Context *c, sd_bus_message *m);`
  - `x11_read_data` (function, line 40) `int x11_read_data(Context *c, sd_bus_message *m);`
  - `context_clear` (function, line 41) `void context_clear(Context *c);`
  - `vconsole_write_data` (function, line 43) `int vconsole_write_data(Context *c);`
  - `x11_write_data` (function, line 44) `int x11_write_data(Context *c);`
  - `locale_gen_check_available` (function, line 45) `bool locale_gen_check_available(void);`
  - `locale_gen_enable_locale` (function, line 47) `int locale_gen_enable_locale(const char *locale);`
  - `locale_gen_run` (function, line 48) `int locale_gen_run(void);`
- Depends on: `src/shared/locale-setup.h`, `src/shared/shared-forward.h`, `src/shared/vconsole-util.h`
- Imported by: `src/locale/localed-util.c`, `src/locale/localed.c`, `src/locale/test-localed-util.c`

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
  - `assert` (function, line 30) `assert(bus);`
  - `sd_bus_message_append_strv` (function, line 59) `return sd_bus_message_append_strv(reply, l);`
  - `assert_se` (function, line 137) `assert_se(name = locale_variable_to_string(p));`
  - `strdup_to` (function, line 155) `return strdup_to(&new_locale[p], e);`
  - `sd_bus_error_setf` (function, line 158) `return sd_bus_error_setf(error, SD_BUS_ERROR_INVALID_ARGS, "Locale assignment %s not valid, refusing.", assignment);`
  - `log_error_errno` (function, line 177) `log_error_errno(r, "Refused to enable locale for generation: %m");`
  - `sd_bus_error_set_errnof` (function, line 192) `return sd_bus_error_set_errnof(error, r, "Failed to enable locale generation: %m");`
  - `log_debug` (function, line 253) `log_debug("Converted LANG=%s to LANGUAGE=%s", new_locale[VARIABLE_LANG], language);`
  - `free_and_replace` (function, line 254) `free_and_replace(new_locale[VARIABLE_LANGUAGE], language);`
  - `sd_bus_error_set` (function, line 261) `return sd_bus_error_set(error, SD_BUS_ERROR_FAILED, "Failed to read locale data");`
  - `locale_variables_simplify` (function, line 268) `locale_variables_simplify(new_locale);`
  - `sd_bus_reply_method_return` (function, line 273) `return sd_bus_reply_method_return(m, NULL);`
  - `locale_context_take` (function, line 295) `locale_context_take(&c->locale_context, new_locale);`
  - `log_info` (function, line 315) `log_info("Changed locale to %s.", strnull(line));`
  - `sd_bus_message_get_bus` (function, line 320) `sd_bus_message_get_bus(m), "/org/freedesktop/locale1", "org.freedesktop.locale1", "Locale", NULL);`
  - `vc_context_empty_to_null` (function, line 340) `vc_context_empty_to_null(&in);`
  - `x11_context_replace` (function, line 402) `x11_context_replace(&c->x11_from_xorg, &converted);`
  - `x11_context_empty_to_null` (function, line 457) `x11_context_empty_to_null(&in);`
  - `hashmap_isempty` (function, line 622) `return hashmap_isempty(c->polkit_registry);`
  - `log_setup` (function, line 631) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 636) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 642) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 679) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/locale/localed-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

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
  - `ASSERT_NULL` (function, line 15) `ASSERT_NULL(ans);`
  - `ASSERT_STREQ` (function, line 21) `ASSERT_STREQ(ans, "csb:pl");`
  - `log_info` (function, line 77) `log_info("/* test empty keymap */");`
  - `ASSERT_TRUE` (function, line 80) `ASSERT_TRUE(x11_context_isempty(&xc));`
  - `x11_context_clear` (function, line 87) `x11_context_clear(&xc);`
  - `vc_context_clear` (function, line 155) `vc_context_clear(&vc);`
  - `ASSERT_OK_ERRNO` (function, line 228) `ASSERT_OK_ERRNO(setenv("SYSTEMD_KBD_MODEL_MAP", map, /* overwrite= */ true));`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 232) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/musl/stdlib.h`, `src/locale/localed-util.h`, `src/shared/tests.h`

## src/locale/xkbcommon-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_xkbcommon` (function, line 18) `static int dlopen_xkbcommon(void)`
  - `_printf_` (function, line 33) `_printf_(3, 0)
static void log_xkb(struct xkb_context *ctx, enum xkb_log_level lvl, const char *f...`
  - `verify_xkb_rmlvo` (function, line 46) `int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, const char *opti...`
  - `SD_ELF_NOTE_DLOPEN` (function, line 20) `SD_ELF_NOTE_DLOPEN( "xkbcommon", "Support for keyboard locale descriptions", SD_ELF_NOTE_DLOPEN_PRIORITY_SUGGESTED, "libxkbcommon.so.0");`
  - `dlopen_many_sym_or_warn` (function, line 24) `return dlopen_many_sym_or_warn( &xkbcommon_dl, "libxkbcommon.so.0", LOG_DEBUG, DLSYM_ARG(xkb_context_new), DLSYM_ARG(xkb_context_unref), DLSYM_ARG(xkb_context_set_log_fn), DLSYM_ARG(xkb_keymap_new_fro`
  - `log_internalv` (function, line 40) `log_internalv(LOG_DEBUG, 0, PROJECT_FILE, __LINE__, __func__, fmt, args);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_RENAME` (function, line 43) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_RENAME(struct xkb_context *, sym_xkb_context_unref, xkb_context_unrefp, NULL);`
  - `sym_xkb_context_set_log_fn` (function, line 67) `sym_xkb_context_set_log_fn(ctx, log_xkb);`
- Depends on: `src/basic/dlfcn-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/locale/xkbcommon-util.h`, `src/systemd/sd-dlopen.h`

## src/locale/xkbcommon-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verify_xkb_rmlvo` (function, line 19) `static inline int verify_xkb_rmlvo(const char *model, const char *layout, const char *variant, co...`
  - `DLSYM_PROTOTYPE` (function, line 9) `extern DLSYM_PROTOTYPE(xkb_context_new);`
- Depends on: `src/basic/dlfcn-util.h`, `src/shared/shared-forward.h`
- Imported by: `src/locale/localed-util.c`, `src/locale/xkbcommon-util.c`
