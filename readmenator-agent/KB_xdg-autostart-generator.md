# Subsystem: xdg-autostart-generator

## src/xdg-autostart-generator/fuzz-xdg-desktop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 19) `fuzz_setup_logging();`
  - `assert_se` (function, line 21) `assert_se(mkdtemp_malloc("/tmp/fuzz-xdg-desktop-XXXXXX", &tmpdir) >= 0);`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/shared/rm-rf.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/test-xdg-autostart.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(translate_name)`
  - `test_xdg_format_exec_start_one` (function, line 18) `static void test_xdg_format_exec_start_one(const char *exec, const char *expected)`
  - `TEST` (function, line 26) `TEST(xdg_format_exec_start)`
  - `test_xdg_desktop_parse_one` (function, line 67) `static void test_xdg_desktop_parse_one(unsigned i, const char *s)`
  - `TEST` (function, line 98) `TEST(xdg_desktop_parse)`
  - `assert_se` (function, line 14) `assert_se(t = xdg_autostart_service_translate_name("a-b.blub.desktop"));`
  - `xdg_autostart_format_exec_start` (function, line 21) `xdg_autostart_format_exec_start(exec, &out);`
  - `log_info` (function, line 23) `log_info("In: '%s', out: '%s', expected: '%s'", exec, out, expected);`
  - `rewind` (function, line 77) `rewind(f);`
  - `DEFINE_TEST_MAIN` (function, line 103) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/shared/tests.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 37) `STRV_FOREACH(d, desktops)`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 47) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/shared/main-func.h`

## src/xdg-autostart-generator/xdg-autostart-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xdg_base_dirs` (function, line 18) `static int xdg_base_dirs(char ***ret_config_dirs, char ***ret_data_dirs)`
  - `enumerate_xdg_autostart` (function, line 51) `static int enumerate_xdg_autostart(Hashmap *all_services)`
  - `STRV_FOREACH` (function, line 72) `STRV_FOREACH(path, autostart_dirs)`
  - `FOREACH_DIRENT` (function, line 83) `FOREACH_DIRENT(de, d, log_warning_errno(errno, "Failed to enumerate directory %s, ignoring: %m", ...`
  - `run` (function, line 125) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 16) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(xdgautostartservice_hash_ops, char, string_hash_func, string_compare_func, XdgAutostartService, xdg_autostart_service_free);`
  - `assert` (function, line 25) `assert(ret_config_dirs);`
  - `log_debug` (function, line 75) `log_debug("Scanning autostart directory \"%s\"%s", *path, glyph(GLYPH_ELLIPSIS));`
  - `log_full_errno` (function, line 79) `log_full_errno(errno == ENOENT ? LOG_DEBUG : LOG_WARNING, errno, "Opening %s failed, ignoring: %m", *path);`
  - `log_warning_errno` (function, line 87) `log_warning_errno(errno, "%s/%s: stat() failed, ignoring: %m", *path, de->d_name);`
  - `_cleanup_` (function, line 109) `_cleanup_(xdg_autostart_service_freep) XdgAutostartService *service = xdg_autostart_service_parse_desktop(fpath);`
  - `TAKE_PTR` (function, line 119) `TAKE_PTR(service);`
  - `assert_se` (function, line 130) `assert_se(dest_late);`
  - `HASHMAP_FOREACH` (function, line 140) `HASHMAP_FOREACH(service, all_services) (void) xdg_autostart_service_generate_unit(service, dest_late);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 146) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/generator.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xdg_autostart_service_free` (function, line 22) `XdgAutostartService* xdg_autostart_service_free(XdgAutostartService *s)`
  - `xdg_autostart_service_translate_name` (function, line 46) `char* xdg_autostart_service_translate_name(const char *name)`
  - `xdg_config_parse_bool` (function, line 65) `static int xdg_config_parse_bool(
                const char *unit,
                const char *f...`
  - `xdg_unescape_string` (function, line 93) `static int xdg_unescape_string(
                const char *unit,
                const char *fil...`
  - `xdg_config_parse_string` (function, line 146) `static int xdg_config_parse_string(
                const char *unit,
                const char ...`
  - `strv_strndup_unescape_and_push` (function, line 183) `static int strv_strndup_unescape_and_push(
                const char *unit,
                cons...`
  - `xdg_config_parse_strv` (function, line 216) `static int xdg_config_parse_strv(
                const char *unit,
                const char *f...`
  - `xdg_config_item_table_lookup` (function, line 283) `static int xdg_config_item_table_lookup(
                const void *table,
                const...`
  - `xdg_autostart_service_parse_desktop` (function, line 305) `XdgAutostartService *xdg_autostart_service_parse_desktop(const char *path)`
  - `xdg_autostart_format_exec_start` (function, line 364) `int xdg_autostart_format_exec_start(
                const char *exec,
                char **ret...`
  - `xdg_autostart_generate_desktop_condition` (function, line 476) `static int xdg_autostart_generate_desktop_condition(
                const XdgAutostartService *s...`
  - `xdg_autostart_service_generate_unit` (function, line 514) `int xdg_autostart_service_generate_unit(
                const XdgAutostartService *service,
    ...`
  - `free` (function, line 26) `free(s->name);`
  - `strv_free` (function, line 34) `strv_free(s->only_show_in);`
  - `mfree` (function, line 43) `return mfree(s);`
  - `strjoin` (function, line 62) `return strjoin("app-", escaped, "@autostart.service");`
  - `assert` (function, line 80) `assert(filename);`
  - `log_syntax` (function, line 131) `default: return log_syntax(unit, LOG_ERR, filename, line, SYNTHETIC_ERRNO(EINVAL), "Undefined escape sequence \\%c.", *in);`
  - `config_item_table_lookup` (function, line 302) `return config_item_table_lookup(table, section, lvalue, ret_func, ret_ltype, ret_data, userdata);`
  - `log_warning_errno` (function, line 358) `log_warning_errno(r, "Failed to parse %s, ignoring it", service->path);`
  - `TAKE_PTR` (function, line 361) `return TAKE_PTR(service);`
  - `free_and_replace` (function, line 412) `free_and_replace(exec_split[n++], executable);`
  - `log_full_errno` (function, line 491) `log_full_errno(r == -ENOENT ? LOG_DEBUG : LOG_WARNING, r, "%s: ExecCondition executable %s not found, unit will not be started automatically: %m", service->path, test_binary);`
  - `fprintf` (function, line 494) `fprintf(f, "# ExecCondition using %s skipped due to missing binary.\n", test_binary);`
  - `log_debug` (function, line 501) `log_debug("%s: ExecCondition converted to %s --condition \"%s\"%s", service->path, gnome_autostart_condition_path, e_autostart_condition, glyph(GLYPH_ELLIPSIS));`
  - `log_warning` (function, line 544) `log_warning("%s: not generating unit, no Exec= line.", service->path);`
  - `strv_remove` (function, line 590) `strv_remove(only_show_in, "GNOME");`
  - `generator_add_symlink` (function, line 693) `return generator_add_symlink(dest, "xdg-desktop-autostart.target", "wants", service->name);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/shared/conf-parser.h`, `src/shared/generator.h`, `src/shared/specifier.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XdgAutostartService` (struct, line 6)
  - `xdg_autostart_service_free` (function, line 27) `XdgAutostartService * xdg_autostart_service_free(XdgAutostartService *s);`
  - `xdg_autostart_service_translate_name` (function, line 30) `char* xdg_autostart_service_translate_name(const char *name);`
  - `xdg_autostart_format_exec_start` (function, line 32) `int xdg_autostart_format_exec_start(const char *exec, char **ret_exec_start);`
  - `xdg_autostart_service_parse_desktop` (function, line 33) `XdgAutostartService *xdg_autostart_service_parse_desktop(const char *path);`
  - `xdg_autostart_service_generate_unit` (function, line 35) `int xdg_autostart_service_generate_unit(const XdgAutostartService *service, const char *dest);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/xdg-autostart-generator/fuzz-xdg-desktop.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`
