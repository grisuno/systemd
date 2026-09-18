# Subsystem: xdg-autostart-generator

## src/xdg-autostart-generator/fuzz-xdg-desktop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/fuzz/fuzz.h`, `src/shared/rm-rf.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/test-xdg-autostart.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 12) `TEST(translate_name)`
  - `test_xdg_format_exec_start_one` (function, line 19) `static void test_xdg_format_exec_start_one(const char *exec, const char *expected)`
  - `TEST` (function, line 27) `TEST(xdg_format_exec_start)`
  - `test_xdg_desktop_parse_one` (function, line 68) `static void test_xdg_desktop_parse_one(unsigned i, const char *s)`
  - `TEST` (function, line 99) `TEST(xdg_desktop_parse)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/user-util.h`, `src/shared/tests.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 16) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 37) `STRV_FOREACH(d, desktops)`
- Depends on: `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/shared/main-func.h`

## src/xdg-autostart-generator/xdg-autostart-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xdg_base_dirs` (function, line 19) `static int xdg_base_dirs(char ***ret_config_dirs, char ***ret_data_dirs)`
  - `enumerate_xdg_autostart` (function, line 52) `static int enumerate_xdg_autostart(Hashmap *all_services)`
  - `STRV_FOREACH` (function, line 73) `STRV_FOREACH(path, autostart_dirs)`
  - `FOREACH_DIRENT` (function, line 84) `FOREACH_DIRENT(de, d, log_warning_errno(errno, "Failed to enumerate directory %s, ignoring: %m", ...`
  - `run` (function, line 126) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/generator.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xdg_autostart_service_free` (function, line 23) `XdgAutostartService* xdg_autostart_service_free(XdgAutostartService *s)`
  - `xdg_autostart_service_translate_name` (function, line 47) `char* xdg_autostart_service_translate_name(const char *name)`
  - `xdg_config_parse_bool` (function, line 66) `static int xdg_config_parse_bool(
                const char *unit,
                const char *f...`
  - `xdg_unescape_string` (function, line 93) `static int xdg_unescape_string(
                const char *unit,
                const char *fil...`
  - `xdg_config_parse_string` (function, line 146) `static int xdg_config_parse_string(
                const char *unit,
                const char ...`
  - `strv_strndup_unescape_and_push` (function, line 184) `static int strv_strndup_unescape_and_push(
                const char *unit,
                cons...`
  - `xdg_config_parse_strv` (function, line 217) `static int xdg_config_parse_strv(
                const char *unit,
                const char *f...`
  - `xdg_config_item_table_lookup` (function, line 284) `static int xdg_config_item_table_lookup(
                const void *table,
                const...`
  - `xdg_autostart_service_parse_desktop` (function, line 306) `XdgAutostartService *xdg_autostart_service_parse_desktop(const char *path)`
  - `xdg_autostart_format_exec_start` (function, line 365) `int xdg_autostart_format_exec_start(
                const char *exec,
                char **ret...`
  - `xdg_autostart_generate_desktop_condition` (function, line 477) `static int xdg_autostart_generate_desktop_condition(
                const XdgAutostartService *s...`
  - `xdg_autostart_service_generate_unit` (function, line 515) `int xdg_autostart_service_generate_unit(
                const XdgAutostartService *service,
    ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/shared/conf-parser.h`, `src/shared/generator.h`, `src/shared/specifier.h`, `src/xdg-autostart-generator/xdg-autostart-service.h`

## src/xdg-autostart-generator/xdg-autostart-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XdgAutostartService` (struct, line 6)
  - `xdg_autostart_service_free` (function, line 28) `XdgAutostartService * xdg_autostart_service_free(XdgAutostartService *s);`
  - `xdg_autostart_service_translate_name` (function, line 31) `char* xdg_autostart_service_translate_name(const char *name);`
  - `xdg_autostart_format_exec_start` (function, line 32) `int xdg_autostart_format_exec_start(const char *exec, char **ret_exec_start);`
  - `xdg_autostart_service_parse_desktop` (function, line 34) `XdgAutostartService *xdg_autostart_service_parse_desktop(const char *path);`
  - `xdg_autostart_service_generate_unit` (function, line 35) `int xdg_autostart_service_generate_unit(const XdgAutostartService *service, const char *dest);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/xdg-autostart-generator/fuzz-xdg-desktop.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`
