# Subsystem: xdg-autostart-generator

## src/xdg-autostart-generator/fuzz-xdg-desktop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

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

## src/xdg-autostart-generator/xdg-autostart-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 37) `STRV_FOREACH(d, desktops)`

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

## src/xdg-autostart-generator/xdg-autostart-service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XdgAutostartService` (struct, line 6)
