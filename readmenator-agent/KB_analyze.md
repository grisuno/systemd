# Subsystem: analyze

## src/analyze/analyze-architectures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_arch` (function, line 11) `static int add_arch(Table *t, Architecture a)`
  - `verb_architectures` (function, line 44) `int verb_architectures(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 57) `STRV_FOREACH(arg, args)`
  - `assert` (function, line 15) `assert(t);`
  - `log_error_errno` (function, line 68) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "No secondary architecture.");`
- Depends on: `src/analyze/analyze-architectures.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/architecture.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/format-table.h`

## src/analyze/analyze-architectures.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_architectures` (function, line 5) `int verb_architectures(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-architectures.c`, `src/analyze/analyze.c`

## src/analyze/analyze-blame.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_blame` (function, line 11) `int verb_blame(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `table_set_header` (function, line 30) `table_set_header(table, false);`
  - `assert_se` (function, line 32) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `pager_open` (function, line 65) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-blame.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-blame.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_blame` (function, line 5) `int verb_blame(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-blame.c`, `src/analyze/analyze.c`

## src/analyze/analyze-calendar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_calendar_one` (function, line 14) `static int test_calendar_one(usec_t n, const char *p)`
  - `verb_calendar` (function, line 124) `int verb_calendar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 133) `STRV_FOREACH(p, strv_skip(argv, 1))`
  - `log_error_errno` (function, line 24) `log_error_errno(r, "Failed to parse calendar specification '%s': %m", p);`
  - `time_parsing_hint` (function, line 25) `time_parsing_hint(p, /* calendar= */ false, /* timestamp= */ true, /* timespan= */ true);`
  - `assert_se` (function, line 36) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `table_print` (function, line 121) `return table_print(table, NULL);`
  - `RET_GATHER` (function, line 135) `RET_GATHER(r, test_calendar_one(n, *p));`
- Depends on: `src/analyze/analyze-calendar.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/calendarspec.h`, `src/shared/format-table.h`

## src/analyze/analyze-calendar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_calendar` (function, line 5) `int verb_calendar(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-calendar.c`, `src/analyze/analyze.c`

## src/analyze/analyze-capability.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_capability` (function, line 10) `static int table_add_capability(Table *table, int c)`
  - `verb_capabilities` (function, line 21) `int verb_capabilities(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-capability.h`, `src/analyze/analyze.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-capability.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_capabilities` (function, line 5) `int verb_capabilities(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-capability.c`, `src/analyze/analyze.c`

## src/analyze/analyze-cat-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cat_config` (function, line 11) `int verb_cat_config(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 18) `STRV_FOREACH(arg, list)`
  - `FOREACH_STRING` (function, line 25) `FOREACH_STRING(dir, CONF_PATHS(""))`
  - `pager_open` (function, line 14) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-cat-config.h`, `src/analyze/analyze.h`, `src/basic/constants.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`

## src/analyze/analyze-cat-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cat_config` (function, line 5) `int verb_cat_config(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-cat-config.c`, `src/analyze/analyze.c`

## src/analyze/analyze-chid.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_chid_type` (function, line 24) `static int parse_chid_type(const char *s, size_t *ret)`
  - `chid_smbios_fields_string` (function, line 83) `static char *chid_smbios_fields_string(uint32_t combination)`
  - `add_chid` (function, line 98) `static int add_chid(Table *table, const EFI_GUID guids[static CHID_TYPES_MAX], size_t t)`
  - `smbios_fields_free` (function, line 130) `static void smbios_fields_free(char16_t *(*fields)[_CHID_SMBIOS_FIELDS_MAX])`
  - `smbios_fields_acquire` (function, line 137) `static int smbios_fields_acquire(char16_t *fields[static _CHID_SMBIOS_FIELDS_MAX])`
  - `edid_parse` (function, line 253) `static int edid_parse(sd_device *drm_dev, char16_t **ret_panel)`
  - `edid_search` (function, line 282) `static int edid_search(char16_t **ret_panel)`
  - `FOREACH_DEVICE` (function, line 303) `FOREACH_DEVICE(e, d)`
  - `verb_chid` (function, line 340) `int verb_chid(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 392) `STRV_FOREACH(as, strv_skip(argv, 1))`
  - `assert` (function, line 29) `assert(s);`
  - `TAKE_PTR` (function, line 95) `return TAKE_PTR(s);`
  - `FOREACH_ARRAY` (function, line 133) `FOREACH_ARRAY(i, *fields, _CHID_SMBIOS_FIELDS_MAX) free(*i);`
  - `log_debug_errno` (function, line 172) `log_debug_errno(r, "SMBIOS field '%s' not set, skipping.", smbios_files[f]);`
  - `log_debug` (function, line 179) `log_debug("SMBIOS field '%s' is empty, skipping.", smbios_files[f]);`
  - `log_device_debug_errno` (function, line 316) `log_device_debug_errno(d, r, "Failed to parse EDID from DRM device, skipping: %m");`
  - `log_notice` (function, line 333) `log_notice("Multiple monitors detected, skipping EDID CHID extensions.");`
  - `chid_calculate` (function, line 383) `chid_calculate((const char16_t* const*) smbios_fields, chids);`
  - `putchar` (function, line 473) `putchar('\n');`
  - `puts` (function, line 475) `puts(legend);`
- Depends on: `src/analyze/analyze-chid.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/fundamental/chid-fundamental.h`, `src/fundamental/edid-fundamental.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/efi-api.h`, `src/shared/format-table.h`, `src/systemd/sd-device.h`

## src/analyze/analyze-chid.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_chid` (function, line 5) `int verb_chid(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze.c`

## src/analyze/analyze-compare-versions.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_compare_versions` (function, line 9) `int verb_compare_versions(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 13) `assert(IN_SET(argc, 3, 4));`
  - `printf` (function, line 27) `printf("%s %s %s\n", isempty(v1) ? "''" : v1, comparison_operator(r), isempty(v2) ? "''" : v2);`
- Depends on: `src/analyze/analyze-compare-versions.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/shared/compare-operator.h`

## src/analyze/analyze-compare-versions.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_compare_versions` (function, line 5) `int verb_compare_versions(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-compare-versions.c`, `src/analyze/analyze.c`

## src/analyze/analyze-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_condition` (function, line 15) `static int parse_condition(Unit *u, const char *line)`
  - `_printf_` (function, line 63) `_printf_(7, 8)
static int log_helper(void *userdata, int level, int error, const char *file, int ...`
  - `verify_conditions` (function, line 84) `static int verify_conditions(char **lines, RuntimeScope scope, const char *unit, const char *root)`
  - `STRV_FOREACH` (function, line 119) `STRV_FOREACH(line, lines)`
  - `verb_condition` (function, line 138) `int verb_condition(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 17) `assert(u);`
  - `delete_trailing_chars` (function, line 29) `delete_trailing_chars(type_string, /* bad= */ NULL);`
  - `callback` (function, line 51) `return callback(/* unit= */ NULL, /* filename= */ "(cmdline)", /* line= */ 0, /* section= */ NULL, /* section_line= */ 0, /* lvalue= */ type_string, /* ltype= */ type, /* rvalue= */ val, /* data= */ t`
  - `va_start` (function, line 72) `va_start(ap, format);`
  - `va_end` (function, line 80) `va_end(ap);`
  - `log_debug` (function, line 99) `log_debug("Starting manager...");`
- Depends on: `src/analyze/analyze-condition.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/service.h`, `src/include/musl/stdlib.h`, `src/shared/condition.h`

## src/analyze/analyze-condition.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_condition` (function, line 5) `int verb_condition(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze.c`

## src/analyze/analyze-critical-chain.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_dependencies_print` (function, line 25) `static int list_dependencies_print(
                const char *name,
                unsigned le...`
  - `list_dependencies_get_dependencies` (function, line 51) `static int list_dependencies_get_dependencies(sd_bus *bus, const char *name, char ***deps)`
  - `list_dependencies_compare` (function, line 65) `static int list_dependencies_compare(char *const *a, char *const *b)`
  - `times_in_range` (function, line 79) `static bool times_in_range(const UnitTimes *times, const BootTimes *boot)`
  - `list_dependencies_one` (function, line 83) `static int list_dependencies_one(sd_bus *bus, const char *name, unsigned level, char ***units, un...`
  - `STRV_FOREACH` (function, line 104) `STRV_FOREACH(c, deps)`
  - `STRV_FOREACH` (function, line 113) `STRV_FOREACH(c, deps)`
  - `STRV_FOREACH` (function, line 122) `STRV_FOREACH(c, deps)`
  - `list_dependencies` (function, line 151) `static int list_dependencies(sd_bus *bus, const char *name)`
  - `verb_critical_chain` (function, line 203) `int verb_critical_chain(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `printf` (function, line 35) `printf("%s", glyph(branches & (1 << (i-1)) ? GLYPH_TREE_VERTICAL : GLYPH_TREE_SPACE));`
  - `assert` (function, line 54) `assert(bus);`
  - `bus_get_unit_property_strv` (function, line 62) `return bus_get_unit_property_strv(bus, path, "After", deps);`
  - `CMP` (function, line 76) `return CMP(usb, usa);`
  - `typesafe_qsort` (function, line 98) `typesafe_qsort(deps, strv_length(deps), list_dependencies_compare);`
  - `pager_open` (function, line 222) `pager_open(arg_pager_flags);`
  - `puts` (function, line 224) `puts("The time when unit became active or started is printed after the \"@\" character.\n" "The time the unit took to start is printed after the \"+\" character.\n");`
- Depends on: `src/analyze/analyze-critical-chain.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-critical-chain.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_critical_chain` (function, line 5) `int verb_critical_chain(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dlopen-metadata.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_dlopen_metadata` (function, line 14) `int verb_dlopen_metadata(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 50) `JSON_VARIANT_ARRAY_FOREACH(z, dlopen_metadata)`
  - `table_set_ersatz_string` (function, line 46) `table_set_ersatz_string(t, TABLE_ERSATZ_NA);`
- Depends on: `src/analyze/analyze-dlopen-metadata.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/elf-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-dlopen-metadata.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dlopen_metadata` (function, line 5) `int verb_dlopen_metadata(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `graph_one_property` (function, line 19) `static int graph_one_property(
                sd_bus *bus,
                const UnitInfo *u,
  ...`
  - `STRV_FOREACH` (function, line 46) `STRV_FOREACH(unit, units)`
  - `graph_one` (function, line 63) `static int graph_one(
                sd_bus *bus,
                const UnitInfo *u,
           ...`
  - `expand_patterns` (function, line 106) `static int expand_patterns(sd_bus *bus, char **patterns, char ***ret)`
  - `STRV_FOREACH` (function, line 113) `STRV_FOREACH(pattern, patterns)`
  - `verb_dot` (function, line 148) `int verb_dot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 32) `assert(bus);`
  - `log_info` (function, line 195) `log_info(" Color legend: black = Requires\n" " dark blue = Requisite\n" " gold = BindsTo\n" " dark grey = Wants\n" " red = Conflicts\n" " green = After\n");`
- Depends on: `src/analyze/analyze-dot.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-dot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dot` (function, line 5) `int verb_dot(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dot.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_string` (function, line 15) `static int dump_string(sd_bus *bus)`
  - `dump_fd` (function, line 29) `static int dump_fd(sd_bus *bus)`
  - `dump_patterns_string` (function, line 46) `static int dump_patterns_string(sd_bus *bus, char **patterns)`
  - `dump_patterns_fd` (function, line 70) `static int dump_patterns_fd(sd_bus *bus, char **patterns)`
  - `mangle_patterns` (function, line 94) `static int mangle_patterns(char **args, char ***ret)`
  - `STRV_FOREACH` (function, line 98) `STRV_FOREACH(arg, args)`
  - `verb_dump` (function, line 114) `int verb_dump(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 20) `assert(bus);`
  - `bus_message_dump_string` (function, line 26) `return bus_message_dump_string(reply);`
  - `bus_message_dump_fd` (function, line 43) `return bus_message_dump_fd(reply);`
  - `pager_open` (function, line 131) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-dump.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dump` (function, line 5) `int verb_dump(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dump.c`, `src/analyze/analyze.c`

## src/analyze/analyze-exit-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_exit_status` (function, line 9) `int verb_exit_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 30) `assert(status >= 0 && (size_t) status < ELEMENTSOF(exit_status_mappings));`
- Depends on: `src/analyze/analyze-exit-status.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/shared/exit-status.h`, `src/shared/format-table.h`

## src/analyze/analyze-exit-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_exit_status` (function, line 5) `int verb_exit_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-exit-status.c`, `src/analyze/analyze.c`

## src/analyze/analyze-fdstore.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_fdstore` (function, line 18) `static int dump_fdstore(sd_bus *bus, const char *arg)`
  - `verb_fdstore` (function, line 103) `int verb_fdstore(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 111) `STRV_FOREACH(arg, strv_skip(argv, 1))`
  - `assert` (function, line 25) `assert(bus);`
  - `table_set_ersatz_string` (function, line 51) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
- Depends on: `src/analyze/analyze-fdstore.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-fdstore.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_fdstore` (function, line 5) `int verb_fdstore(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-fdstore.c`, `src/analyze/analyze.c`

## src/analyze/analyze-filesystems.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_available_kernel_filesystems` (function, line 17) `static int load_available_kernel_filesystems(Set **ret)`
  - `filesystem_set_remove` (function, line 58) `static void filesystem_set_remove(Set *s, const FilesystemSet *set)`
  - `NULSTR_FOREACH` (function, line 60) `NULSTR_FOREACH(filesystem, set->value)`
  - `dump_filesystem_set` (function, line 67) `static void dump_filesystem_set(const FilesystemSet *set)`
  - `NULSTR_FOREACH` (function, line 80) `NULSTR_FOREACH(filesystem, set->value)`
  - `verb_filesystems` (function, line 114) `int verb_filesystems(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 173) `STRV_FOREACH(filesystem, l)`
  - `assert` (function, line 22) `assert(ret);`
  - `free` (function, line 63) `free(set_remove(s, filesystem));`
  - `printf` (function, line 73) `printf("%s%s%s\n" " # %s\n", ansi_highlight(), set->name, ansi_normal(), set->help);`
  - `assert_se` (function, line 90) `assert_se(r >= 0);`
  - `log_error_errno` (function, line 117) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Not compiled with libbpf support, sorry.");`
  - `pager_open` (function, line 119) `pager_open(arg_pager_flags);`
  - `fflush` (function, line 131) `fflush(stdout);`
  - `strv_sort` (function, line 171) `strv_sort(l);`
  - `log_debug` (function, line 191) `log_debug("Skipping ungrouped file system '%s', because it's an alias for another one.", *filesystem);`
  - `fputc` (function, line 200) `fputc('\n', stdout);`
  - `log_notice_errno` (function, line 202) `log_notice_errno(k, "# Not showing unlisted filesystems, couldn't retrieve kernel filesystem list: %m");`
- Depends on: `src/analyze/analyze-filesystems.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/filesystems.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/pager.h`

## src/analyze/analyze-filesystems.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_filesystems` (function, line 5) `int verb_filesystems(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-filesystems.c`, `src/analyze/analyze.c`

## src/analyze/analyze-has-tpm2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_has_tpm2` (function, line 10) `int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_identify_tpm2` (function, line 14) `int verb_identify_tpm2(int argc, char **argv, uintptr_t _data, void *userdata)`
  - `verb_has_tpm2_generic` (function, line 12) `return verb_has_tpm2_generic(arg_quiet);`
  - `_cleanup_` (function, line 28) `_cleanup_(table_unrefp) Table *table = table_new_vertical();`
  - `log_error_errno` (function, line 140) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "TPM2 support not enabled at build time.");`
- Depends on: `src/analyze/analyze-has-tpm2.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-has-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_has_tpm2` (function, line 5) `int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_identify_tpm2` (function, line 7) `int verb_identify_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze.c`

## src/analyze/analyze-image-policy.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_designator_line` (function, line 10) `static int table_add_designator_line(Table *table, PartitionDesignator d, PartitionPolicyFlags f)`
  - `verb_image_policy` (function, line 85) `int verb_image_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 15) `assert(table);`
  - `pager_open` (function, line 128) `pager_open(arg_pager_flags);`
  - `printf` (function, line 133) `else printf("Analyzing policy: %s%s%s\n" " Long form: %s%s%s\n", ansi_highlight(), as_string_simplified, ansi_normal(), ansi_grey(), as_string, ansi_normal());`
  - `table_set_ersatz_string` (function, line 142) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `putc` (function, line 157) `putc('\n', stdout);`
- Depends on: `src/analyze/analyze-image-policy.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/string-util.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`

## src/analyze/analyze-image-policy.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_image_policy` (function, line 5) `int verb_image_policy(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-image-policy.c`, `src/analyze/analyze.c`

## src/analyze/analyze-inspect-elf.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `analyze_elf` (function, line 15) `static int analyze_elf(char **filenames, sd_json_format_flags_t json_flags)`
  - `STRV_FOREACH` (function, line 18) `STRV_FOREACH(filename, filenames)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 55) `JSON_VARIANT_OBJECT_FOREACH(module_name, module_json, package_metadata)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 96) `JSON_VARIANT_OBJECT_FOREACH(field_name, field, module_json)
                                     ...`
  - `verb_elf_inspection` (function, line 129) `int verb_elf_inspection(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `pager_open` (function, line 131) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-inspect-elf.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/elf-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-inspect-elf.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_elf_inspection` (function, line 5) `int verb_elf_inspection(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze.c`

## src/analyze/analyze-log-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_log_control` (function, line 10) `int verb_log_control(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 14) `assert(IN_SET(argc, 1, 2));`
- Depends on: `src/analyze/analyze-log-control.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/shared/verb-log-control.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-log-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_log_control` (function, line 5) `int verb_log_control(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-log-control.c`, `src/analyze/analyze.c`

## src/analyze/analyze-malloc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_malloc_info` (function, line 14) `static int dump_malloc_info(sd_bus *bus, char *service)`
  - `verb_malloc` (function, line 36) `int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(service, services)`
  - `assert` (function, line 19) `assert(bus);`
  - `bus_message_dump_fd` (function, line 33) `return bus_message_dump_fd(reply);`
  - `pager_open` (function, line 59) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-malloc.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-malloc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_malloc` (function, line 5) `int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-malloc.c`, `src/analyze/analyze.c`

## src/analyze/analyze-nvpcrs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_nvpcr_to_table` (function, line 14) `static int add_nvpcr_to_table(Tpm2Context **c, Table *t, const char *name)`
  - `verb_nvpcrs` (function, line 52) `int verb_nvpcrs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 85) `STRV_FOREACH(i, l)`
  - `table_set_ersatz_string` (function, line 69) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `CONF_PATHS_NULSTR` (function, line 82) `CONF_PATHS_NULSTR("nvpcr"));`
  - `log_error_errno` (function, line 108) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "TPM2 support not enabled at build time.");`
- Depends on: `src/analyze/analyze-nvpcrs.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/hexdecoct.h`, `src/basic/strv.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-nvpcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_nvpcrs` (function, line 5) `int verb_nvpcrs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-pcrs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_pcr_alg` (function, line 15) `static int get_pcr_alg(const char **ret)`
  - `FOREACH_STRING` (function, line 18) `FOREACH_STRING(alg, "sha256", "sha384", "sha1")`
  - `get_current_pcr` (function, line 38) `static int get_current_pcr(const char *alg, uint32_t pcr, void **ret, size_t *ret_size)`
  - `add_pcr_to_table` (function, line 64) `static int add_pcr_to_table(Table *table, const char *alg, uint32_t pcr)`
  - `verb_pcrs` (function, line 98) `int verb_pcrs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 124) `STRV_FOREACH(arg, args)`
  - `assert` (function, line 17) `assert(ret);`
  - `log_notice` (function, line 33) `log_notice("Kernel does not support reading PCR values.");`
  - `table_set_ersatz_string` (function, line 117) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
- Depends on: `src/analyze/analyze-pcrs.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-pcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_pcrs` (function, line 5) `int verb_pcrs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-pcrs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-plot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HostInfo` (struct, line 43)
  - `free_host_info` (function, line 52) `static HostInfo *free_host_info(HostInfo *hi)`
  - `acquire_host_info` (function, line 68) `static int acquire_host_info(sd_bus *bus, HostInfo **hi)`
  - `compare_unit_start` (function, line 134) `static int compare_unit_start(const UnitTimes *a, const UnitTimes *b)`
  - `svg_graph_box` (function, line 138) `static void svg_graph_box(double height, double begin, double end)`
  - `plot_tooltip` (function, line 172) `static void plot_tooltip(const UnitTimes *ut)`
  - `FOREACH_ARGUMENT` (function, line 182) `FOREACH_ARGUMENT(i, UNIT_AFTER, UNIT_BEFORE, UNIT_REQUIRES, UNIT_REQUISITE, UNIT_WANTS, UNIT_CONF...`
  - `plot_unit_times` (function, line 189) `static int plot_unit_times(UnitTimes *u, double width, int y)`
  - `limit_times_to_boot` (function, line 215) `static void limit_times_to_boot(const BootTimes *boot, UnitTimes *u)`
  - `produce_plot_as_svg` (function, line 227) `static int produce_plot_as_svg(
                UnitTimes *times,
                const HostInfo ...`
  - `show_table` (function, line 419) `static int show_table(Table *table, const char *word)`
  - `produce_plot_as_text` (function, line 446) `static int produce_plot_as_text(UnitTimes *times, const BootTimes *boot)`
  - `verb_plot` (function, line 472) `int verb_plot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `svg` (function, line 35) `svg(" <text class=\"%s\" x=\"%.03f\" y=\"%.03f\">", (b) ? "left" : "right", SCALE_X * (x) + (b ? 5.0 : -5.0), SCALE_Y * (y) + 14.0);`
  - `free` (function, line 56) `free(hi->hostname);`
  - `mfree` (function, line 64) `return mfree(hi);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 66) `DEFINE_TRIVIAL_CLEANUP_FUNC(HostInfo *, free_host_info);`
  - `log_debug_errno` (function, line 97) `log_debug_errno(r, "Failed to connect to system bus, ignoring: %m");`
  - `sd_bus_error_free` (function, line 114) `sd_bus_error_free(&error);`
  - `CMP` (function, line 136) `return CMP(a->activating, b->activating);`
  - `assert` (function, line 174) `assert(ut);`
  - `STRV_FOREACH` (function, line 185) `STRV_FOREACH(s, ut->deps[i]) svg(" %s\n", *s);`
  - `svg_bar` (function, line 200) `svg_bar("activating", u->activating, u->activated, y);`
  - `svg_text` (function, line 209) `else svg_text(b, u->activating, y, "%s", u->name);`
  - `unit_times_clear` (function, line 257) `unit_times_clear(u);`
  - `table_set_header` (function, line 427) `table_set_header(table, arg_legend);`
  - `printf` (function, line 440) `else printf("\n%zu %s listed.\n", table_get_rows(table) - 1, word);`
  - `typesafe_qsort` (function, line 503) `typesafe_qsort(times, n, compare_unit_start);`
  - `SCALE_X` (macro, line 21) `#define SCALE_X`
  - `SCALE_Y` (macro, line 23) `#define SCALE_Y`
  - `svg` (macro, line 24) `#define svg(...)`
  - `svg_bar` (macro, line 26) `#define svg_bar(class, x1, x2, y)`
  - `svg_text` (macro, line 32) `#define svg_text(b, x, y, format, ...)`
  - `svg_timestamp` (macro, line 39) `#define svg_timestamp(b, t, y)`
- Depends on: `src/analyze/analyze-plot.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/os-util.h`, `src/basic/runtime-scope.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-plot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_plot` (function, line 5) `int verb_plot(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-plot.c`, `src/analyze/analyze.c`

## src/analyze/analyze-security.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SecurityInfo` (struct, line 41)
  - `security_assessor` (struct, line 113)
  - `security_info_new` (function, line 132) `static SecurityInfo *security_info_new(void)`
  - `security_info_free` (function, line 147) `static SecurityInfo *security_info_free(SecurityInfo *i)`
  - `security_info_runs_privileged` (function, line 181) `static bool security_info_runs_privileged(const SecurityInfo *i)`
  - `assess_bool` (function, line 193) `static int assess_bool(
                const struct security_assessor *a,
                const ...`
  - `assess_user` (function, line 211) `static int assess_user(
                const struct security_assessor *a,
                const ...`
  - `assess_protect_home` (function, line 248) `static int assess_protect_home(
                const struct security_assessor *a,
              ...`
  - `assess_protect_system` (function, line 287) `static int assess_protect_system(
                const struct security_assessor *a,
            ...`
  - `assess_root_directory` (function, line 326) `static int assess_root_directory(
                const struct security_assessor *a,
            ...`
  - `assess_capability_bounding_set` (function, line 344) `static int assess_capability_bounding_set(
                const struct security_assessor *a,
   ...`
  - `assess_umask` (function, line 360) `static int assess_umask(
                const struct security_assessor *a,
                const...`
  - `assess_keyring_mode` (function, line 399) `static int assess_keyring_mode(
                const struct security_assessor *a,
              ...`
  - `assess_protect_proc` (function, line 415) `static int assess_protect_proc(
                const struct security_assessor *a,
              ...`
  - `assess_proc_subset` (function, line 437) `static int assess_proc_subset(
                const struct security_assessor *a,
               ...`
  - `assess_notify_access` (function, line 453) `static int assess_notify_access(
                const struct security_assessor *a,
             ...`
  - `assess_remove_ipc` (function, line 469) `static int assess_remove_ipc(
                const struct security_assessor *a,
                ...`
  - `assess_supplementary_groups` (function, line 488) `static int assess_supplementary_groups(
                const struct security_assessor *a,
      ...`
  - `assess_restrict_namespaces` (function, line 507) `static int assess_restrict_namespaces(
                const struct security_assessor *a,
       ...`
  - `assess_system_call_architectures` (function, line 525) `static int assess_system_call_architectures(
                const struct security_assessor *a,
 ...`
  - `set_size` (function, line 544) `set_size(info->system_call_architectures) == 1)`
  - `syscall_names_in_filter` (function, line 559) `static bool syscall_names_in_filter(Set *s, bool allow_list, const SyscallFilterSet *f, const cha...`
  - `NULSTR_FOREACH` (function, line 561) `NULSTR_FOREACH(syscall, f->value)`
  - `assess_system_call_filter` (function, line 587) `static int assess_system_call_filter(
                const struct security_assessor *a,
        ...`
  - `assess_ip_address_allow` (function, line 659) `static int assess_ip_address_allow(
                const struct security_assessor *a,
          ...`
  - `assess_device_allow` (function, line 699) `static int assess_device_allow(
                const struct security_assessor *a,
              ...`
  - `assess_ambient_capabilities` (function, line 742) `static int assess_ambient_capabilities(
                const struct security_assessor *a,
      ...`
  - `security_assessor_find_in_policy` (function, line 1625) `static sd_json_variant* security_assessor_find_in_policy(const struct security_assessor *a, sd_js...`
  - `access_weight` (function, line 1647) `static uint64_t access_weight(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_range` (function, line 1662) `static uint64_t access_range(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_description_na` (function, line 1677) `static const char *access_description_na(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_description_good` (function, line 1692) `static const char *access_description_good(const struct security_assessor *a, sd_json_variant *po...`
  - `access_description_bad` (function, line 1707) `static const char *access_description_bad(const struct security_assessor *a, sd_json_variant *pol...`
  - `assess` (function, line 1722) `static int assess(const SecurityInfo *info,
                  Table *overview_table,
            ...`
  - `FOREACH_ELEMENT` (function, line 1766) `FOREACH_ELEMENT(a, security_assessor_table)`
  - `property_read_restrict_namespaces` (function, line 1960) `static int property_read_restrict_namespaces(
                sd_bus *bus,
                const ...`
  - `property_read_umask` (function, line 1984) `static int property_read_umask(
                sd_bus *bus,
                const char *member,
...`
  - `property_read_restrict_address_families` (function, line 2008) `static int property_read_restrict_address_families(
                sd_bus *bus,
                ...`
  - `property_read_syscall_archs` (function, line 2068) `static int property_read_syscall_archs(
                sd_bus *bus,
                const char *...`
  - `property_read_system_call_filter` (function, line 2103) `static int property_read_system_call_filter(
                sd_bus *bus,
                const c...`
  - `property_read_ip_address_allow` (function, line 2153) `static int property_read_ip_address_allow(
                sd_bus *bus,
                const cha...`
  - `property_read_ip_filters` (function, line 2231) `static int property_read_ip_filters(
                sd_bus *bus,
                const char *mem...`
  - `property_read_device_allow` (function, line 2258) `static int property_read_device_allow(
                sd_bus *bus,
                const char *m...`
  - `acquire_security_info` (function, line 2293) `static int acquire_security_info(sd_bus *bus, const char *name, SecurityInfo *info, AnalyzeSecuri...`
  - `analyze_security_one` (function, line 2417) `static int analyze_security_one(sd_bus *bus,
                                const char *name,
  ...`
  - `get_security_info` (function, line 2450) `static int get_security_info(Unit *u, ExecContext *c, CGroupContext *g, SecurityInfo **ret_info)`
  - `SET_FOREACH` (function, line 2548) `SET_FOREACH(key, c->address_families)`
  - `SET_FOREACH` (function, line 2581) `SET_FOREACH(key, c->syscall_archs)`
  - `HASHMAP_FOREACH_KEY` (function, line 2595) `HASHMAP_FOREACH_KEY(num, id, c->syscall_filter)`
  - `SET_FOREACH` (function, line 2622) `SET_FOREACH(i, g->ip_address_deny)`
  - `SET_FOREACH` (function, line 2632) `SET_FOREACH(i, g->ip_address_allow)`
  - `offline_security_check` (function, line 2654) `static int offline_security_check(Unit *u,
                                  unsigned threshold,
...`
  - `offline_security_checks` (function, line 2677) `static int offline_security_checks(
                char **filenames,
                sd_json_var...`
  - `STRV_FOREACH` (function, line 2727) `STRV_FOREACH(filename, filenames)`
  - `analyze_security` (function, line 2781) `static int analyze_security(sd_bus *bus,
                     char **units,
                     ...`
  - `STRV_FOREACH` (function, line 2855) `STRV_FOREACH(i, list)`
  - `STRV_FOREACH` (function, line 2863) `STRV_FOREACH(i, units)`
  - `verb_security` (function, line 2907) `int verb_security(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `int` (function, line 122) `int (*assess)( const struct security_assessor *a, const SecurityInfo *info, const void *data, uint64_t *ret_badness, char **ret_description);`
  - `free` (function, line 151) `free(i->id);`
  - `strv_free` (function, line 171) `strv_free(i->device_allow);`
  - `set_free` (function, line 174) `set_free(i->system_call_architectures);`
  - `mfree` (function, line 176) `return mfree(i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 179) `DEFINE_TRIVIAL_CLEANUP_FUNC(SecurityInfo*, security_info_free);`
  - `assert` (function, line 183) `assert(i);`
  - `isempty` (function, line 190) `return isempty(i->user);`
  - `empty_or_root` (function, line 338) `empty_or_root(info->root_directory) && empty_or_root(info->root_image);`
  - `assert_se` (function, line 564) `assert_se(g = syscall_filter_set_find(syscall));`
  - `log_debug` (function, line 577) `log_debug("Offending syscall filter item: %s", syscall);`
  - `xsprintf` (function, line 1875) `xsprintf(buf, "%" PRIu64 ".%" PRIu64, x / 10, x % 10);`
  - `printf` (function, line 1915) `printf("\n%s %sOverall exposure level for %s%s: %s%" PRIu64 ".%" PRIu64 " %s%s %s\n", glyph(GLYPH_ARROW_RIGHT), ansi_highlight(), name, ansi_normal(), badness_table[i].color ? badness_table[i].color()`
  - `fflush` (function, line 1927) `fflush(stdout);`
  - `sd_bus_message_exit_container` (function, line 2065) `return sd_bus_message_exit_container(m);`
  - `log_error` (function, line 2382) `else log_error("Unit %s not loaded properly, cannot analyze.", name);`
  - `_cleanup_` (function, line 2426) `_cleanup_(security_info_freep) SecurityInfo *info = security_info_new();`
  - `LIST_FOREACH` (function, line 2641) `LIST_FOREACH(device_allow, a, g->device_allow) if (strv_extendf(&info->device_allow, "%s:%s", a->path, cgroup_device_permissions_to_string(a->permissions)) < 0) return log_oom();`
  - `log_warning_errno` (function, line 2735) `log_warning_errno(k, "Failed to prepare filename %s: %m", *filename);`
  - `RET_GATHER` (function, line 2736) `RET_GATHER(r, k);`
  - `strv_sort` (function, line 2851) `strv_sort(list);`
  - `putc` (function, line 2868) `putc('\n', stdout);`
  - `pager_open` (function, line 2918) `pager_open(arg_pager_flags);`
- Depends on: `src/analyze/analyze-security.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/mkdir.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/core/manager.h`, `src/core/service.h`, `src/core/unit-serialize.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/copy.h`, `src/shared/format-table.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/portable-util.h`, `src/shared/pretty-print.h`, `src/shared/seccomp-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-security.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AnalyzeSecurityFlags` (enum, line 6)
  - `verb_security` (function, line 11) `int verb_security(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/analyze/analyze.c`

## src/analyze/analyze-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 13) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 18) `assert(IN_SET(argc, 1, 2));`
  - `printf` (function, line 31) `printf("%s\n", yes_no(!!b));`
- Depends on: `src/analyze/analyze-service-watchdogs.h`, `src/analyze/analyze.h`, `src/basic/parse-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_service_watchdogs` (function, line 5) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-smbios11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_smbios11` (function, line 12) `int verb_smbios11(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `fputs` (function, line 52) `fputs(escaped, stdout);`
  - `fputc` (function, line 61) `fputc('\n', stdout);`
  - `log_info` (function, line 72) `else log_info("\n%u SMBIOS Type #11 strings passed.", n);`
- Depends on: `src/analyze/analyze-smbios11.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/shared/smbios11.h`

## src/analyze/analyze-smbios11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_smbios11` (function, line 5) `int verb_smbios11(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-smbios11.c`, `src/analyze/analyze.c`

## src/analyze/analyze-srk.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_srk` (function, line 12) `int verb_srk(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `log_error_errno` (function, line 54) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "TPM2 support not available.");`
- Depends on: `src/analyze/analyze-srk.h`, `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/include/musl/stdio.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-srk.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_srk` (function, line 5) `int verb_srk(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-srk.c`, `src/analyze/analyze.c`

## src/analyze/analyze-syscall-filter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kernel_syscalls` (function, line 18) `static int load_kernel_syscalls(Set **ret)`
  - `syscall_set_add` (function, line 64) `static int syscall_set_add(Set **s, const SyscallFilterSet *set)`
  - `NULSTR_FOREACH` (function, line 72) `NULSTR_FOREACH(sc, set->value)`
  - `syscall_set_remove` (function, line 84) `static void syscall_set_remove(Set *s, const SyscallFilterSet *set)`
  - `NULSTR_FOREACH` (function, line 88) `NULSTR_FOREACH(sc, set->value)`
  - `dump_syscall_filter` (function, line 96) `static void dump_syscall_filter(const SyscallFilterSet *set)`
  - `verb_syscall_filters` (function, line 108) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_syscall_filters` (function, line 198) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 67) `assert(s);`
  - `free` (function, line 92) `free(set_remove(s, sc));`
  - `printf` (function, line 98) `printf("%s%s%s\n" " # %s\n", ansi_highlight(), set->name, ansi_normal(), set->help);`
  - `pager_open` (function, line 111) `pager_open(arg_pager_flags);`
  - `fflush` (function, line 125) `fflush(stdout);`
  - `log_error_errno` (function, line 126) `return log_error_errno(SYNTHETIC_ERRNO(ENOENT), "Filter set \"%s\" not found.", *name);`
  - `strv_sort` (function, line 166) `strv_sort(l);`
  - `STRV_FOREACH` (function, line 168) `STRV_FOREACH(syscall, l) printf("# %s\n", *syscall);`
  - `fputc` (function, line 174) `fputc('\n', stdout);`
- Depends on: `src/analyze/analyze-syscall-filter.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/pager.h`, `src/shared/seccomp-util.h`

## src/analyze/analyze-syscall-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_syscall_filters` (function, line 5) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze.c`

## src/analyze/analyze-time-data.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `subtract_timestamp` (function, line 19) `static void subtract_timestamp(usec_t *a, usec_t b)`
  - `log_not_finished` (function, line 28) `static int log_not_finished(usec_t finish_time)`
  - `acquire_boot_times` (function, line 37) `int acquire_boot_times(sd_bus *bus, bool require_finished, BootTimes **ret)`
  - `bus_get_uint64_property` (function, line 143) `static int bus_get_uint64_property(sd_bus *bus, const char *path, const char *interface, const ch...`
  - `pretty_boot_time` (function, line 167) `int pretty_boot_time(sd_bus *bus, char **ret)`
  - `unit_times_clear` (function, line 254) `void unit_times_clear(UnitTimes *t)`
  - `unit_times_free_array` (function, line 264) `UnitTimes* unit_times_free_array(UnitTimes *t)`
  - `acquire_time_data` (function, line 276) `int acquire_time_data(sd_bus *bus, bool require_finished, UnitTimes **out)`
  - `assert` (function, line 21) `assert(a);`
  - `log_error_errno` (function, line 30) `return log_error_errno(SYNTHETIC_ERRNO(EINPROGRESS), "Bootup is not yet finished (org.freedesktop.systemd1.Manager.FinishTimestampMonotonic=%"PRIu64").\n" "Please try again later.\n" "Hint: Use 'syste`
  - `assert_cc` (function, line 75) `assert_cc(sizeof(usec_t) == sizeof(uint64_t));`
  - `FOREACH_ELEMENT` (function, line 258) `FOREACH_ELEMENT(d, t->deps) *d = strv_free(*d);`
  - `mfree` (function, line 271) `return mfree(t);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 274) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(UnitTimes*, unit_times_clear, NULL);`
  - `TAKE_PTR` (function, line 376) `TAKE_PTR(t);`
- Depends on: `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-time-data.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BootTimes` (struct, line 7)
  - `UnitTimes` (struct, line 42)
  - `firmware_time` (type_alias, line 6) `typedef struct BootTimes { usec_t firmware_time;`
  - `has_data` (type_alias, line 41) `typedef struct UnitTimes { bool has_data;`
  - `acquire_boot_times` (function, line 52) `int acquire_boot_times(sd_bus *bus, bool require_finished, BootTimes **ret);`
  - `pretty_boot_time` (function, line 54) `int pretty_boot_time(sd_bus *bus, char **ret);`
  - `unit_times_clear` (function, line 55) `void unit_times_clear(UnitTimes *t);`
  - `unit_times_free_array` (function, line 57) `UnitTimes* unit_times_free_array(UnitTimes *t);`
  - `acquire_time_data` (function, line 59) `int acquire_time_data(sd_bus *bus, bool require_finished, UnitTimes **out);`
- Depends on: `src/basic/unit-def.h`, `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-blame.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-time.c`

## src/analyze/analyze-time.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_time` (function, line 11) `int verb_time(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `puts` (function, line 24) `puts(buf);`
- Depends on: `src/analyze/analyze-time-data.h`, `src/analyze/analyze-time.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-time.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_time` (function, line 5) `int verb_time(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-time.c`, `src/analyze/analyze.c`

## src/analyze/analyze-timespan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_timespan` (function, line 11) `int verb_timespan(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 13) `STRV_FOREACH(input_timespan, strv_skip(argv, 1))`
  - `log_error_errno` (function, line 21) `log_error_errno(r, "Failed to parse time span '%s': %m", *input_timespan);`
  - `time_parsing_hint` (function, line 22) `time_parsing_hint(*input_timespan, /* calendar= */ true, /* timestamp= */ true, /* timespan= */ false);`
  - `assert_se` (function, line 29) `assert_se(cell = table_get_cell(table, 0, 0));`
- Depends on: `src/analyze/analyze-timespan.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-timespan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_timespan` (function, line 5) `int verb_timespan(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-timespan.c`, `src/analyze/analyze.c`

## src/analyze/analyze-timestamp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_timestamp_one` (function, line 11) `static int test_timestamp_one(const char *p)`
  - `verb_timestamp` (function, line 78) `int verb_timestamp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 83) `STRV_FOREACH(arg, args)`
  - `log_error_errno` (function, line 20) `log_error_errno(r, "Failed to parse \"%s\": %m", p);`
  - `time_parsing_hint` (function, line 21) `time_parsing_hint(p, /* calendar= */ true, /* timestamp= */ false, /* timespan= */ true);`
  - `assert_se` (function, line 28) `assert_se(cell = table_get_cell(table, 0, 0));`
  - `table_print` (function, line 75) `return table_print(table, NULL);`
  - `RET_GATHER` (function, line 86) `RET_GATHER(r, test_timestamp_one(*arg));`
- Depends on: `src/analyze/analyze-timestamp.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-timestamp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_timestamp` (function, line 5) `int verb_timestamp(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-timestamp.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strv_fnmatch_strv_or_empty` (function, line 15) `static bool strv_fnmatch_strv_or_empty(char* const* patterns, char **strv, int flags)`
  - `verb_unit_files` (function, line 23) `int verb_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 39) `HASHMAP_FOREACH_KEY(dst, k, unit_ids)`
  - `HASHMAP_FOREACH_KEY` (function, line 47) `HASHMAP_FOREACH_KEY(v, k, unit_names)`
  - `printf` (function, line 44) `printf("ids: %s → %s\n", k, dst);`
- Depends on: `src/analyze/analyze-unit-files.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/unit-file.h`

## src/analyze/analyze-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_files` (function, line 5) `int verb_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-files.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-gdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_gdb` (function, line 21) `int verb_unit_gdb(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert_not_reached` (function, line 106) `assert_not_reached();`
  - `log_error_errno` (function, line 124) `log_error_errno(errno, "Failed to invoke '%s': %m", debugger_call[0]);`
  - `_exit` (function, line 125) `_exit(EXIT_FAILURE);`
  - `pidref_wait_for_terminate_and_check` (function, line 127) `return pidref_wait_for_terminate_and_check( debugger_call[0], &pidref, WAIT_LOG_ABNORMAL|WAIT_LOG_NON_ZERO_EXIT_STATUS);`
- Depends on: `src/analyze/analyze-unit-gdb.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-unit-gdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_gdb` (function, line 5) `int verb_unit_gdb(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-paths.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_paths` (function, line 9) `int verb_unit_paths(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 17) `STRV_FOREACH(p, paths.search_path) puts(*p);`
- Depends on: `src/analyze/analyze-unit-paths.h`, `src/analyze/analyze.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-path/path-lookup.h`

## src/analyze/analyze-unit-paths.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_paths` (function, line 5) `int verb_unit_paths(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-paths.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-shell.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_shell` (function, line 22) `int verb_unit_shell(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `log_error_errno` (function, line 99) `log_error_errno(errno, "Failed to execute '%s': %m", *args);`
  - `log_debug_errno` (function, line 102) `log_debug_errno(errno, "Failed to execute '" DEFAULT_USER_SHELL "', ignoring: %m");`
  - `_exit` (function, line 116) `_exit(EXIT_FAILURE);`
  - `pidref_wait_for_terminate_and_check` (function, line 118) `return pidref_wait_for_terminate_and_check( "(unit-shell)", &child, WAIT_LOG_ABNORMAL|WAIT_LOG_NON_ZERO_EXIT_STATUS);`
- Depends on: `src/analyze/analyze-unit-shell.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-unit-shell.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_shell` (function, line 5) `int verb_unit_shell(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze.c`

## src/analyze/analyze-verify-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_syntax_callback` (function, line 24) `static void log_syntax_callback(const char *unit, int level, void *userdata)`
  - `verify_prepare_filename` (function, line 43) `int verify_prepare_filename(const char *filename, char **ret)`
  - `find_unit_directory` (function, line 80) `static int find_unit_directory(const char *p, char **ret)`
  - `verify_set_unit_path` (function, line 128) `int verify_set_unit_path(char **filenames)`
  - `STRV_FOREACH` (function, line 134) `STRV_FOREACH(filename, filenames)`
  - `verify_socket` (function, line 167) `static int verify_socket(Unit *u)`
  - `verify_executable` (function, line 188) `int verify_executable(Unit *u, const ExecCommand *exec, const char *root)`
  - `verify_executables` (function, line 204) `static int verify_executables(Unit *u, const char *root)`
  - `verify_documentation` (function, line 222) `static int verify_documentation(Unit *u, bool check_man)`
  - `STRV_FOREACH` (function, line 225) `STRV_FOREACH(p, u->documentation)`
  - `verify_unit` (function, line 248) `static int verify_unit(Unit *u, bool check_man, const char *root)`
  - `set_destroy_ignore_pointer_max` (function, line 269) `static void set_destroy_ignore_pointer_max(Set **s)`
  - `verify_units` (function, line 275) `int verify_units(
                char **filenames,
                RuntimeScope scope,
         ...`
  - `STRV_FOREACH` (function, line 323) `STRV_FOREACH(filename, filenames)`
  - `assert` (function, line 28) `assert(unit);`
  - `set_free` (function, line 39) `set_free(*s);`
  - `free` (function, line 116) `free(a);`
  - `assert_se` (function, line 163) `assert_se(setenv_unit_path(joined) >= 0);`
  - `log_unit_debug` (function, line 184) `log_unit_debug(u, "using service unit %s.", service->id);`
  - `log_unit_error` (function, line 235) `log_unit_error(u, "Command 'man %s' failed with code %d", *p + 4, k);`
  - `RET_GATHER` (function, line 262) `RET_GATHER(r, verify_socket(u));`
  - `set_log_syntax_callback` (function, line 303) `set_log_syntax_callback(log_syntax_callback, &s);`
  - `log_debug` (function, line 313) `log_debug("Starting manager...");`
  - `manager_clear_jobs` (function, line 319) `manager_clear_jobs(m);`
  - `log_error_errno` (function, line 331) `log_error_errno(k, "Failed to prepare filename %s: %m", *filename);`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(i, units, count) RET_GATHER(r, verify_unit(*i, check_man, root));`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 384) `DEFINE_STRING_TABLE_LOOKUP(recursive_errors, RecursiveErrors);`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/all-units.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-verify-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RecursiveErrors` (enum, line 9)
  - `ExecCommand` (type_alias, line 5) `typedef struct ExecCommand ExecCommand;`
  - `Unit` (type_alias, line 7) `typedef struct Unit Unit;`
  - `verify_set_unit_path` (function, line 16) `int verify_set_unit_path(char **filenames);`
  - `verify_prepare_filename` (function, line 18) `int verify_prepare_filename(const char *filename, char **ret);`
  - `verify_executable` (function, line 19) `int verify_executable(Unit *u, const ExecCommand *exec, const char *root);`
  - `verify_units` (function, line 20) `int verify_units(char **filenames, RuntimeScope scope, bool check_man, bool run_generators, RecursiveErrors recursive_errors, const char *root);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 21) `DECLARE_STRING_TABLE_LOOKUP(recursive_errors, RecursiveErrors);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/analyze/test-verify.c`

## src/analyze/analyze-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_aliases` (function, line 15) `static int process_aliases(char *argv[], char *tempdir, char ***ret)`
  - `STRV_FOREACH` (function, line 23) `STRV_FOREACH(filename, strv_skip(argv, 1))`
  - `verb_verify` (function, line 61) `int verb_verify(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `assert` (function, line 19) `assert(argv);`
  - `verify_units` (function, line 74) `return verify_units(filenames, arg_runtime_scope, arg_man, arg_generators, arg_recursive_errors, arg_root);`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze-verify.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/shared/copy.h`, `src/shared/rm-rf.h`

## src/analyze/analyze-verify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_verify` (function, line 5) `int verb_verify(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`

## src/analyze/analyze.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_bus` (function, line 123) `int acquire_bus(sd_bus **bus, bool *use_full_bus)`
  - `bus_get_unit_property_strv` (function, line 137) `int bus_get_unit_property_strv(sd_bus *bus, const char *path, const char *property, char ***strv)`
  - `time_parsing_hint` (function, line 160) `void time_parsing_hint(const char *p, bool calendar, bool timestamp, bool timespan)`
  - `verb_transient_settings` (function, line 172) `static int verb_transient_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 179) `STRV_FOREACH(arg, strv_skip(argv, 1))`
  - `help` (function, line 195) `static int help(void)`
  - `verb_help` (function, line 328) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 332) `static int parse_argv(int argc, char *argv[])`
  - `disabled` (function, line 438) `* reordering disabled (i.e. with the "-" prefix in the option string), looking for the first
    ...`
  - `run` (function, line 774) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 111) `STATIC_DESTRUCTOR_REGISTER(arg_dot_from_patterns, strv_freep);`
  - `bus_connect_transport_systemd` (function, line 134) `return bus_connect_transport_systemd(arg_transport, arg_host, arg_runtime_scope, bus);`
  - `assert` (function, line 141) `assert(bus);`
  - `pager_open` (function, line 175) `pager_open(arg_pager_flags);`
  - `bus_dump_transient_settings` (function, line 188) `bus_dump_transient_settings(t);`
  - `printf` (function, line 210) `printf("%1$s [OPTIONS...] COMMAND ...\n\n" "%5$sProfile systemd, show unit dependencies, check unit files.%6$s\n" "\n%3$sBoot Analysis:%4$s\n" " [time] Print time required to boot the machine\n" " bla`
  - `version` (function, line 474) `case ARG_VERSION: return version();`
  - `free_and_replace` (function, line 641) `free_and_replace(arg_unit, mangled);`
  - `strv_free_and_replace` (function, line 687) `strv_free_and_replace(arg_debugger_args, l);`
  - `assert_not_reached` (function, line 693) `default: assert_not_reached();`
  - `setlocale` (function, line 830) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 833) `log_setup();`
  - `dispatch_verb` (function, line 861) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 864) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/analyze/analyze-architectures.h`, `src/analyze/analyze-blame.h`, `src/analyze/analyze-calendar.h`, `src/analyze/analyze-capability.h`, `src/analyze/analyze-cat-config.h`, `src/analyze/analyze-chid.h`, `src/analyze/analyze-compare-versions.h`, `src/analyze/analyze-condition.h`, `src/analyze/analyze-critical-chain.h`, `src/analyze/analyze-dlopen-metadata.h`, `src/analyze/analyze-dot.h`, `src/analyze/analyze-dump.h`, `src/analyze/analyze-exit-status.h`, `src/analyze/analyze-fdstore.h`, `src/analyze/analyze-filesystems.h`, `src/analyze/analyze-has-tpm2.h`, `src/analyze/analyze-image-policy.h`, `src/analyze/analyze-inspect-elf.h`, `src/analyze/analyze-log-control.h`, `src/analyze/analyze-malloc.h`, `src/analyze/analyze-nvpcrs.h`, `src/analyze/analyze-pcrs.h`, `src/analyze/analyze-plot.h`, `src/analyze/analyze-security.h`, `src/analyze/analyze-service-watchdogs.h`, `src/analyze/analyze-smbios11.h`, `src/analyze/analyze-srk.h`, `src/analyze/analyze-syscall-filter.h`, `src/analyze/analyze-time.h`, `src/analyze/analyze-timespan.h`, `src/analyze/analyze-timestamp.h`, `src/analyze/analyze-unit-files.h`, `src/analyze/analyze-unit-gdb.h`, `src/analyze/analyze-unit-paths.h`, `src/analyze/analyze-unit-shell.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze-verify.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/calendarspec.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`

## src/analyze/analyze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DotMode` (enum, line 8)
  - `CapabilityMode` (enum, line 14)
  - `acquire_bus` (function, line 50) `int acquire_bus(sd_bus **bus, bool *use_full_bus);`
  - `bus_get_unit_property_strv` (function, line 52) `int bus_get_unit_property_strv(sd_bus *bus, const char *path, const char *property, char ***strv);`
  - `time_parsing_hint` (function, line 54) `void time_parsing_hint(const char *p, bool calendar, bool timestamp, bool timespan);`
  - `arg_dot` (variable, line 18) `extern DotMode arg_dot;`
  - `arg_capability` (variable, line 20) `extern CapabilityMode arg_capability;`
  - `arg_dot_to_patterns` (variable, line 21) `extern char **arg_dot_from_patterns, **arg_dot_to_patterns;`
  - `arg_fuzz` (variable, line 22) `extern usec_t arg_fuzz;`
  - `arg_pager_flags` (variable, line 23) `extern PagerFlags arg_pager_flags;`
  - `arg_cat_flags` (variable, line 24) `extern CatFlags arg_cat_flags;`
  - `arg_transport` (variable, line 25) `extern BusTransport arg_transport;`
  - `arg_host` (variable, line 26) `extern const char *arg_host;`
  - `arg_debugger` (variable, line 27) `extern char *arg_debugger;`
  - `arg_debugger_args` (variable, line 28) `extern char **arg_debugger_args;`
  - `arg_runtime_scope` (variable, line 29) `extern RuntimeScope arg_runtime_scope;`
  - `arg_recursive_errors` (variable, line 30) `extern RecursiveErrors arg_recursive_errors;`
  - `arg_man` (variable, line 31) `extern bool arg_man;`
  - `arg_generators` (variable, line 32) `extern bool arg_generators;`
  - `arg_instance` (variable, line 33) `extern const char *arg_instance;`
  - `arg_svg_timescale` (variable, line 34) `extern double arg_svg_timescale;`
  - `arg_detailed_svg` (variable, line 35) `extern bool arg_detailed_svg;`
  - `arg_root` (variable, line 36) `extern char *arg_root;`
  - `arg_security_policy` (variable, line 37) `extern char *arg_security_policy;`
  - `arg_offline` (variable, line 38) `extern bool arg_offline;`
  - `arg_threshold` (variable, line 39) `extern unsigned arg_threshold;`
  - `arg_iterations` (variable, line 40) `extern unsigned arg_iterations;`
  - `arg_base_time` (variable, line 41) `extern usec_t arg_base_time;`
  - `arg_unit` (variable, line 42) `extern char *arg_unit;`
  - `arg_json_format_flags` (variable, line 43) `extern sd_json_format_flags_t arg_json_format_flags;`
  - `arg_quiet` (variable, line 44) `extern bool arg_quiet;`
  - `arg_profile` (variable, line 45) `extern char *arg_profile;`
  - `arg_legend` (variable, line 46) `extern bool arg_legend;`
  - `arg_table` (variable, line 47) `extern bool arg_table;`
  - `arg_image_policy` (variable, line 48) `extern ImagePolicy *arg_image_policy;`
  - `arg_drm_device_path` (variable, line 49) `extern char *arg_drm_device_path;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-architectures.c`, `src/analyze/analyze-blame.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-capability.c`, `src/analyze/analyze-cat-config.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-condition.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-dump.c`, `src/analyze/analyze-exit-status.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze-image-policy.c`, `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze-log-control.c`, `src/analyze/analyze-malloc.c`, `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze-smbios11.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-time.c`, `src/analyze/analyze-timespan.c`, `src/analyze/analyze-timestamp.c`, `src/analyze/analyze-unit-files.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-paths.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/analyze/test-verify.c`

## src/analyze/test-verify.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 9) `TEST(verify_nonexistent)`
  - `assert_se` (function, line 12) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 13) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 16) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 17) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `DEFINE_TEST_MAIN` (function, line 19) `DEFINE_TEST_MAIN(LOG_DEBUG);`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/core/execute.h`, `src/shared/tests.h`
