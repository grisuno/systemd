# Subsystem: analyze

## src/analyze/analyze-architectures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_arch` (function, line 12) `static int add_arch(Table *t, Architecture a)`
  - `verb_architectures` (function, line 45) `int verb_architectures(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 57) `STRV_FOREACH(arg, args)`
- Depends on: `src/analyze/analyze-architectures.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/architecture.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/format-table.h`

## src/analyze/analyze-architectures.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_architectures` (function, line 6) `int verb_architectures(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-architectures.c`, `src/analyze/analyze.c`

## src/analyze/analyze-blame.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_blame` (function, line 12) `int verb_blame(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-blame.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-blame.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_blame` (function, line 6) `int verb_blame(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-blame.c`, `src/analyze/analyze.c`

## src/analyze/analyze-calendar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_calendar_one` (function, line 15) `static int test_calendar_one(usec_t n, const char *p)`
  - `verb_calendar` (function, line 125) `int verb_calendar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 134) `STRV_FOREACH(p, strv_skip(argv, 1))`
- Depends on: `src/analyze/analyze-calendar.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/calendarspec.h`, `src/shared/format-table.h`

## src/analyze/analyze-calendar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_calendar` (function, line 6) `int verb_calendar(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-calendar.c`, `src/analyze/analyze.c`

## src/analyze/analyze-capability.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_capability` (function, line 11) `static int table_add_capability(Table *table, int c)`
  - `verb_capabilities` (function, line 22) `int verb_capabilities(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-capability.h`, `src/analyze/analyze.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-capability.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_capabilities` (function, line 6) `int verb_capabilities(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-capability.c`, `src/analyze/analyze.c`

## src/analyze/analyze-cat-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cat_config` (function, line 12) `int verb_cat_config(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 18) `STRV_FOREACH(arg, list)`
  - `FOREACH_STRING` (function, line 25) `FOREACH_STRING(dir, CONF_PATHS(""))`
- Depends on: `src/analyze/analyze-cat-config.h`, `src/analyze/analyze.h`, `src/basic/constants.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/strv.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`

## src/analyze/analyze-cat-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_cat_config` (function, line 6) `int verb_cat_config(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-cat-config.c`, `src/analyze/analyze.c`

## src/analyze/analyze-chid.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_chid_type` (function, line 25) `static int parse_chid_type(const char *s, size_t *ret)`
  - `chid_smbios_fields_string` (function, line 84) `static char *chid_smbios_fields_string(uint32_t combination)`
  - `add_chid` (function, line 99) `static int add_chid(Table *table, const EFI_GUID guids[static CHID_TYPES_MAX], size_t t)`
  - `smbios_fields_free` (function, line 131) `static void smbios_fields_free(char16_t *(*fields)[_CHID_SMBIOS_FIELDS_MAX])`
  - `smbios_fields_acquire` (function, line 138) `static int smbios_fields_acquire(char16_t *fields[static _CHID_SMBIOS_FIELDS_MAX])`
  - `edid_parse` (function, line 254) `static int edid_parse(sd_device *drm_dev, char16_t **ret_panel)`
  - `edid_search` (function, line 283) `static int edid_search(char16_t **ret_panel)`
  - `FOREACH_DEVICE` (function, line 304) `FOREACH_DEVICE(e, d)`
  - `verb_chid` (function, line 341) `int verb_chid(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 392) `STRV_FOREACH(as, strv_skip(argv, 1))`
- Depends on: `src/analyze/analyze-chid.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/fundamental/chid-fundamental.h`, `src/fundamental/edid-fundamental.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/efi-api.h`, `src/shared/format-table.h`, `src/systemd/sd-device.h`

## src/analyze/analyze-chid.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_chid` (function, line 6) `int verb_chid(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze.c`

## src/analyze/analyze-compare-versions.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_compare_versions` (function, line 10) `int verb_compare_versions(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-compare-versions.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/shared/compare-operator.h`

## src/analyze/analyze-compare-versions.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_compare_versions` (function, line 6) `int verb_compare_versions(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-compare-versions.c`, `src/analyze/analyze.c`

## src/analyze/analyze-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_condition` (function, line 16) `static int parse_condition(Unit *u, const char *line)`
  - `_printf_` (function, line 64) `_printf_(7, 8)
static int log_helper(void *userdata, int level, int error, const char *file, int ...`
  - `verify_conditions` (function, line 85) `static int verify_conditions(char **lines, RuntimeScope scope, const char *unit, const char *root)`
  - `STRV_FOREACH` (function, line 120) `STRV_FOREACH(line, lines)`
  - `verb_condition` (function, line 139) `int verb_condition(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-condition.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/core/load-fragment.h`, `src/core/manager.h`, `src/core/service.h`, `src/include/musl/stdlib.h`, `src/shared/condition.h`

## src/analyze/analyze-condition.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_condition` (function, line 6) `int verb_condition(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze.c`

## src/analyze/analyze-critical-chain.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `list_dependencies_print` (function, line 26) `static int list_dependencies_print(
                const char *name,
                unsigned le...`
  - `list_dependencies_get_dependencies` (function, line 52) `static int list_dependencies_get_dependencies(sd_bus *bus, const char *name, char ***deps)`
  - `list_dependencies_compare` (function, line 66) `static int list_dependencies_compare(char *const *a, char *const *b)`
  - `times_in_range` (function, line 80) `static bool times_in_range(const UnitTimes *times, const BootTimes *boot)`
  - `list_dependencies_one` (function, line 84) `static int list_dependencies_one(sd_bus *bus, const char *name, unsigned level, char ***units, un...`
  - `STRV_FOREACH` (function, line 105) `STRV_FOREACH(c, deps)`
  - `STRV_FOREACH` (function, line 114) `STRV_FOREACH(c, deps)`
  - `STRV_FOREACH` (function, line 123) `STRV_FOREACH(c, deps)`
  - `list_dependencies` (function, line 152) `static int list_dependencies(sd_bus *bus, const char *name)`
  - `verb_critical_chain` (function, line 204) `int verb_critical_chain(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-critical-chain.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/sort-util.h`, `src/basic/special.h`, `src/basic/static-destruct.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-critical-chain.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_critical_chain` (function, line 6) `int verb_critical_chain(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dlopen-metadata.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_dlopen_metadata` (function, line 15) `int verb_dlopen_metadata(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 50) `JSON_VARIANT_ARRAY_FOREACH(z, dlopen_metadata)`
- Depends on: `src/analyze/analyze-dlopen-metadata.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/elf-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-dlopen-metadata.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dlopen_metadata` (function, line 6) `int verb_dlopen_metadata(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `graph_one_property` (function, line 20) `static int graph_one_property(
                sd_bus *bus,
                const UnitInfo *u,
  ...`
  - `STRV_FOREACH` (function, line 47) `STRV_FOREACH(unit, units)`
  - `graph_one` (function, line 64) `static int graph_one(
                sd_bus *bus,
                const UnitInfo *u,
           ...`
  - `expand_patterns` (function, line 107) `static int expand_patterns(sd_bus *bus, char **patterns, char ***ret)`
  - `STRV_FOREACH` (function, line 114) `STRV_FOREACH(pattern, patterns)`
  - `verb_dot` (function, line 149) `int verb_dot(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-dot.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-dot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dot` (function, line 6) `int verb_dot(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dot.c`, `src/analyze/analyze.c`

## src/analyze/analyze-dump.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_string` (function, line 16) `static int dump_string(sd_bus *bus)`
  - `dump_fd` (function, line 30) `static int dump_fd(sd_bus *bus)`
  - `dump_patterns_string` (function, line 47) `static int dump_patterns_string(sd_bus *bus, char **patterns)`
  - `dump_patterns_fd` (function, line 71) `static int dump_patterns_fd(sd_bus *bus, char **patterns)`
  - `mangle_patterns` (function, line 95) `static int mangle_patterns(char **args, char ***ret)`
  - `STRV_FOREACH` (function, line 99) `STRV_FOREACH(arg, args)`
  - `verb_dump` (function, line 115) `int verb_dump(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-dump.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_dump` (function, line 6) `int verb_dump(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-dump.c`, `src/analyze/analyze.c`

## src/analyze/analyze-exit-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_exit_status` (function, line 10) `int verb_exit_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-exit-status.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/shared/exit-status.h`, `src/shared/format-table.h`

## src/analyze/analyze-exit-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_exit_status` (function, line 6) `int verb_exit_status(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-exit-status.c`, `src/analyze/analyze.c`

## src/analyze/analyze-fdstore.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_fdstore` (function, line 19) `static int dump_fdstore(sd_bus *bus, const char *arg)`
  - `verb_fdstore` (function, line 104) `int verb_fdstore(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 112) `STRV_FOREACH(arg, strv_skip(argv, 1))`
- Depends on: `src/analyze/analyze-fdstore.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-fdstore.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_fdstore` (function, line 6) `int verb_fdstore(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-fdstore.c`, `src/analyze/analyze.c`

## src/analyze/analyze-filesystems.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_available_kernel_filesystems` (function, line 18) `static int load_available_kernel_filesystems(Set **ret)`
  - `filesystem_set_remove` (function, line 59) `static void filesystem_set_remove(Set *s, const FilesystemSet *set)`
  - `NULSTR_FOREACH` (function, line 60) `NULSTR_FOREACH(filesystem, set->value)`
  - `dump_filesystem_set` (function, line 68) `static void dump_filesystem_set(const FilesystemSet *set)`
  - `NULSTR_FOREACH` (function, line 81) `NULSTR_FOREACH(filesystem, set->value)`
  - `verb_filesystems` (function, line 115) `int verb_filesystems(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 174) `STRV_FOREACH(filesystem, l)`
- Depends on: `src/analyze/analyze-filesystems.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/filesystems.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/pager.h`

## src/analyze/analyze-filesystems.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_filesystems` (function, line 6) `int verb_filesystems(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-filesystems.c`, `src/analyze/analyze.c`

## src/analyze/analyze-has-tpm2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_has_tpm2` (function, line 11) `int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_identify_tpm2` (function, line 15) `int verb_identify_tpm2(int argc, char **argv, uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-has-tpm2.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-has-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_has_tpm2` (function, line 6) `int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata);`
  - `verb_identify_tpm2` (function, line 7) `int verb_identify_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze.c`

## src/analyze/analyze-image-policy.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_designator_line` (function, line 11) `static int table_add_designator_line(Table *table, PartitionDesignator d, PartitionPolicyFlags f)`
  - `verb_image_policy` (function, line 86) `int verb_image_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-image-policy.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/string-util.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`

## src/analyze/analyze-image-policy.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_image_policy` (function, line 6) `int verb_image_policy(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-image-policy.c`, `src/analyze/analyze.c`

## src/analyze/analyze-inspect-elf.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `analyze_elf` (function, line 16) `static int analyze_elf(char **filenames, sd_json_format_flags_t json_flags)`
  - `STRV_FOREACH` (function, line 19) `STRV_FOREACH(filename, filenames)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 56) `JSON_VARIANT_OBJECT_FOREACH(module_name, module_json, package_metadata)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 97) `JSON_VARIANT_OBJECT_FOREACH(field_name, field, module_json)
                                     ...`
  - `verb_elf_inspection` (function, line 130) `int verb_elf_inspection(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-inspect-elf.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/elf-util.h`, `src/shared/format-table.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-inspect-elf.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_elf_inspection` (function, line 6) `int verb_elf_inspection(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze.c`

## src/analyze/analyze-log-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_log_control` (function, line 11) `int verb_log_control(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-log-control.h`, `src/analyze/analyze.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/shared/verb-log-control.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-log-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_log_control` (function, line 6) `int verb_log_control(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-log-control.c`, `src/analyze/analyze.c`

## src/analyze/analyze-malloc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_malloc_info` (function, line 15) `static int dump_malloc_info(sd_bus *bus, char *service)`
  - `verb_malloc` (function, line 37) `int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 62) `STRV_FOREACH(service, services)`
- Depends on: `src/analyze/analyze-malloc.h`, `src/analyze/analyze.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/bus-message-util.h`, `src/shared/bus-util.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-malloc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_malloc` (function, line 6) `int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-malloc.c`, `src/analyze/analyze.c`

## src/analyze/analyze-nvpcrs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_nvpcr_to_table` (function, line 14) `static int add_nvpcr_to_table(Tpm2Context **c, Table *t, const char *name)`
  - `verb_nvpcrs` (function, line 53) `int verb_nvpcrs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 86) `STRV_FOREACH(i, l)`
- Depends on: `src/analyze/analyze-nvpcrs.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/hexdecoct.h`, `src/basic/strv.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-nvpcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_nvpcrs` (function, line 6) `int verb_nvpcrs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-pcrs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_pcr_alg` (function, line 16) `static int get_pcr_alg(const char **ret)`
  - `FOREACH_STRING` (function, line 19) `FOREACH_STRING(alg, "sha256", "sha384", "sha1")`
  - `get_current_pcr` (function, line 39) `static int get_current_pcr(const char *alg, uint32_t pcr, void **ret, size_t *ret_size)`
  - `add_pcr_to_table` (function, line 65) `static int add_pcr_to_table(Table *table, const char *alg, uint32_t pcr)`
  - `verb_pcrs` (function, line 99) `int verb_pcrs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 124) `STRV_FOREACH(arg, args)`
- Depends on: `src/analyze/analyze-pcrs.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/shared/format-table.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-pcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_pcrs` (function, line 6) `int verb_pcrs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-pcrs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-plot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HostInfo` (struct, line 43)
  - `free_host_info` (function, line 53) `static HostInfo *free_host_info(HostInfo *hi)`
  - `acquire_host_info` (function, line 69) `static int acquire_host_info(sd_bus *bus, HostInfo **hi)`
  - `compare_unit_start` (function, line 135) `static int compare_unit_start(const UnitTimes *a, const UnitTimes *b)`
  - `svg_graph_box` (function, line 139) `static void svg_graph_box(double height, double begin, double end)`
  - `plot_tooltip` (function, line 173) `static void plot_tooltip(const UnitTimes *ut)`
  - `FOREACH_ARGUMENT` (function, line 182) `FOREACH_ARGUMENT(i, UNIT_AFTER, UNIT_BEFORE, UNIT_REQUIRES, UNIT_REQUISITE, UNIT_WANTS, UNIT_CONF...`
  - `plot_unit_times` (function, line 190) `static int plot_unit_times(UnitTimes *u, double width, int y)`
  - `limit_times_to_boot` (function, line 216) `static void limit_times_to_boot(const BootTimes *boot, UnitTimes *u)`
  - `produce_plot_as_svg` (function, line 228) `static int produce_plot_as_svg(
                UnitTimes *times,
                const HostInfo ...`
  - `show_table` (function, line 420) `static int show_table(Table *table, const char *word)`
  - `produce_plot_as_text` (function, line 447) `static int produce_plot_as_text(UnitTimes *times, const BootTimes *boot)`
  - `verb_plot` (function, line 473) `int verb_plot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `SCALE_X` (macro, line 22) `#define SCALE_X`
  - `SCALE_Y` (macro, line 23) `#define SCALE_Y`
  - `svg` (macro, line 25) `#define svg(...)`
  - `svg_bar` (macro, line 27) `#define svg_bar(class, x1, x2, y)`
  - `svg_text` (macro, line 33) `#define svg_text(b, x, y, format, ...)`
  - `svg_timestamp` (macro, line 40) `#define svg_timestamp(b, t, y)`
- Depends on: `src/analyze/analyze-plot.h`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/os-util.h`, `src/basic/runtime-scope.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-plot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_plot` (function, line 6) `int verb_plot(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-plot.c`, `src/analyze/analyze.c`

## src/analyze/analyze-security.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SecurityInfo` (struct, line 41)
  - `security_assessor` (struct, line 113)
  - `security_info_new` (function, line 133) `static SecurityInfo *security_info_new(void)`
  - `security_info_free` (function, line 148) `static SecurityInfo *security_info_free(SecurityInfo *i)`
  - `security_info_runs_privileged` (function, line 182) `static bool security_info_runs_privileged(const SecurityInfo *i)`
  - `assess_bool` (function, line 194) `static int assess_bool(
                const struct security_assessor *a,
                const ...`
  - `assess_user` (function, line 212) `static int assess_user(
                const struct security_assessor *a,
                const ...`
  - `assess_protect_home` (function, line 249) `static int assess_protect_home(
                const struct security_assessor *a,
              ...`
  - `assess_protect_system` (function, line 288) `static int assess_protect_system(
                const struct security_assessor *a,
            ...`
  - `assess_root_directory` (function, line 327) `static int assess_root_directory(
                const struct security_assessor *a,
            ...`
  - `assess_capability_bounding_set` (function, line 345) `static int assess_capability_bounding_set(
                const struct security_assessor *a,
   ...`
  - `assess_umask` (function, line 361) `static int assess_umask(
                const struct security_assessor *a,
                const...`
  - `assess_keyring_mode` (function, line 400) `static int assess_keyring_mode(
                const struct security_assessor *a,
              ...`
  - `assess_protect_proc` (function, line 416) `static int assess_protect_proc(
                const struct security_assessor *a,
              ...`
  - `assess_proc_subset` (function, line 438) `static int assess_proc_subset(
                const struct security_assessor *a,
               ...`
  - `assess_notify_access` (function, line 454) `static int assess_notify_access(
                const struct security_assessor *a,
             ...`
  - `assess_remove_ipc` (function, line 470) `static int assess_remove_ipc(
                const struct security_assessor *a,
                ...`
  - `assess_supplementary_groups` (function, line 489) `static int assess_supplementary_groups(
                const struct security_assessor *a,
      ...`
  - `assess_restrict_namespaces` (function, line 508) `static int assess_restrict_namespaces(
                const struct security_assessor *a,
       ...`
  - `assess_system_call_architectures` (function, line 526) `static int assess_system_call_architectures(
                const struct security_assessor *a,
 ...`
  - `set_size` (function, line 544) `set_size(info->system_call_architectures) == 1)`
  - `syscall_names_in_filter` (function, line 560) `static bool syscall_names_in_filter(Set *s, bool allow_list, const SyscallFilterSet *f, const cha...`
  - `NULSTR_FOREACH` (function, line 561) `NULSTR_FOREACH(syscall, f->value)`
  - `assess_system_call_filter` (function, line 588) `static int assess_system_call_filter(
                const struct security_assessor *a,
        ...`
  - `assess_ip_address_allow` (function, line 660) `static int assess_ip_address_allow(
                const struct security_assessor *a,
          ...`
  - `assess_device_allow` (function, line 700) `static int assess_device_allow(
                const struct security_assessor *a,
              ...`
  - `assess_ambient_capabilities` (function, line 743) `static int assess_ambient_capabilities(
                const struct security_assessor *a,
      ...`
  - `security_assessor_find_in_policy` (function, line 1626) `static sd_json_variant* security_assessor_find_in_policy(const struct security_assessor *a, sd_js...`
  - `access_weight` (function, line 1648) `static uint64_t access_weight(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_range` (function, line 1663) `static uint64_t access_range(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_description_na` (function, line 1678) `static const char *access_description_na(const struct security_assessor *a, sd_json_variant *policy)`
  - `access_description_good` (function, line 1693) `static const char *access_description_good(const struct security_assessor *a, sd_json_variant *po...`
  - `access_description_bad` (function, line 1708) `static const char *access_description_bad(const struct security_assessor *a, sd_json_variant *pol...`
  - `assess` (function, line 1723) `static int assess(const SecurityInfo *info,
                  Table *overview_table,
            ...`
  - `FOREACH_ELEMENT` (function, line 1767) `FOREACH_ELEMENT(a, security_assessor_table)`
  - `property_read_restrict_namespaces` (function, line 1961) `static int property_read_restrict_namespaces(
                sd_bus *bus,
                const ...`
  - `property_read_umask` (function, line 1985) `static int property_read_umask(
                sd_bus *bus,
                const char *member,
...`
  - `property_read_restrict_address_families` (function, line 2009) `static int property_read_restrict_address_families(
                sd_bus *bus,
                ...`
  - `property_read_syscall_archs` (function, line 2069) `static int property_read_syscall_archs(
                sd_bus *bus,
                const char *...`
  - `property_read_system_call_filter` (function, line 2104) `static int property_read_system_call_filter(
                sd_bus *bus,
                const c...`
  - `property_read_ip_address_allow` (function, line 2154) `static int property_read_ip_address_allow(
                sd_bus *bus,
                const cha...`
  - `property_read_ip_filters` (function, line 2232) `static int property_read_ip_filters(
                sd_bus *bus,
                const char *mem...`
  - `property_read_device_allow` (function, line 2259) `static int property_read_device_allow(
                sd_bus *bus,
                const char *m...`
  - `acquire_security_info` (function, line 2294) `static int acquire_security_info(sd_bus *bus, const char *name, SecurityInfo *info, AnalyzeSecuri...`
  - `analyze_security_one` (function, line 2418) `static int analyze_security_one(sd_bus *bus,
                                const char *name,
  ...`
  - `get_security_info` (function, line 2450) `static int get_security_info(Unit *u, ExecContext *c, CGroupContext *g, SecurityInfo **ret_info)`
  - `SET_FOREACH` (function, line 2548) `SET_FOREACH(key, c->address_families)`
  - `SET_FOREACH` (function, line 2581) `SET_FOREACH(key, c->syscall_archs)`
  - `HASHMAP_FOREACH_KEY` (function, line 2595) `HASHMAP_FOREACH_KEY(num, id, c->syscall_filter)`
  - `SET_FOREACH` (function, line 2623) `SET_FOREACH(i, g->ip_address_deny)`
  - `SET_FOREACH` (function, line 2632) `SET_FOREACH(i, g->ip_address_allow)`
  - `offline_security_check` (function, line 2655) `static int offline_security_check(Unit *u,
                                  unsigned threshold,
...`
  - `offline_security_checks` (function, line 2678) `static int offline_security_checks(
                char **filenames,
                sd_json_var...`
  - `STRV_FOREACH` (function, line 2728) `STRV_FOREACH(filename, filenames)`
  - `analyze_security` (function, line 2782) `static int analyze_security(sd_bus *bus,
                     char **units,
                     ...`
  - `STRV_FOREACH` (function, line 2856) `STRV_FOREACH(i, list)`
  - `STRV_FOREACH` (function, line 2863) `STRV_FOREACH(i, units)`
  - `verb_security` (function, line 2908) `int verb_security(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-security.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/capability-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/mkdir.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/core/manager.h`, `src/core/service.h`, `src/core/unit-serialize.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/copy.h`, `src/shared/format-table.h`, `src/shared/in-addr-prefix-util.h`, `src/shared/portable-util.h`, `src/shared/pretty-print.h`, `src/shared/seccomp-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`

## src/analyze/analyze-security.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AnalyzeSecurityFlags` (enum, line 6)
  - `verb_security` (function, line 12) `int verb_security(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/analyze/analyze.c`

## src/analyze/analyze-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 14) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-service-watchdogs.h`, `src/analyze/analyze.h`, `src/basic/parse-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_service_watchdogs` (function, line 6) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze.c`

## src/analyze/analyze-smbios11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_smbios11` (function, line 13) `int verb_smbios11(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-smbios11.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/shared/smbios11.h`

## src/analyze/analyze-smbios11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_smbios11` (function, line 6) `int verb_smbios11(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-smbios11.c`, `src/analyze/analyze.c`

## src/analyze/analyze-srk.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_srk` (function, line 13) `int verb_srk(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-srk.h`, `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/include/musl/stdio.h`, `src/shared/tpm2-util.h`

## src/analyze/analyze-srk.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_srk` (function, line 6) `int verb_srk(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-srk.c`, `src/analyze/analyze.c`

## src/analyze/analyze-syscall-filter.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kernel_syscalls` (function, line 19) `static int load_kernel_syscalls(Set **ret)`
  - `syscall_set_add` (function, line 65) `static int syscall_set_add(Set **s, const SyscallFilterSet *set)`
  - `NULSTR_FOREACH` (function, line 73) `NULSTR_FOREACH(sc, set->value)`
  - `syscall_set_remove` (function, line 85) `static void syscall_set_remove(Set *s, const SyscallFilterSet *set)`
  - `NULSTR_FOREACH` (function, line 89) `NULSTR_FOREACH(sc, set->value)`
  - `dump_syscall_filter` (function, line 97) `static void dump_syscall_filter(const SyscallFilterSet *set)`
  - `verb_syscall_filters` (function, line 109) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_syscall_filters` (function, line 198) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-syscall-filter.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/pager.h`, `src/shared/seccomp-util.h`

## src/analyze/analyze-syscall-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_syscall_filters` (function, line 6) `int verb_syscall_filters(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze.c`

## src/analyze/analyze-time-data.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `subtract_timestamp` (function, line 20) `static void subtract_timestamp(usec_t *a, usec_t b)`
  - `log_not_finished` (function, line 29) `static int log_not_finished(usec_t finish_time)`
  - `acquire_boot_times` (function, line 38) `int acquire_boot_times(sd_bus *bus, bool require_finished, BootTimes **ret)`
  - `bus_get_uint64_property` (function, line 144) `static int bus_get_uint64_property(sd_bus *bus, const char *path, const char *interface, const ch...`
  - `pretty_boot_time` (function, line 168) `int pretty_boot_time(sd_bus *bus, char **ret)`
  - `unit_times_clear` (function, line 255) `void unit_times_clear(UnitTimes *t)`
  - `unit_times_free_array` (function, line 265) `UnitTimes* unit_times_free_array(UnitTimes *t)`
  - `acquire_time_data` (function, line 277) `int acquire_time_data(sd_bus *bus, bool require_finished, UnitTimes **out)`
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
  - `acquire_boot_times` (function, line 53) `int acquire_boot_times(sd_bus *bus, bool require_finished, BootTimes **ret);`
  - `pretty_boot_time` (function, line 54) `int pretty_boot_time(sd_bus *bus, char **ret);`
  - `unit_times_clear` (function, line 56) `void unit_times_clear(UnitTimes *t);`
  - `unit_times_free_array` (function, line 57) `UnitTimes* unit_times_free_array(UnitTimes *t);`
  - `acquire_time_data` (function, line 60) `int acquire_time_data(sd_bus *bus, bool require_finished, UnitTimes **out);`
- Depends on: `src/basic/unit-def.h`, `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-blame.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-time.c`

## src/analyze/analyze-time.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_time` (function, line 12) `int verb_time(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-time-data.h`, `src/analyze/analyze-time.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/runtime-scope.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-time.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_time` (function, line 6) `int verb_time(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-time.c`, `src/analyze/analyze.c`

## src/analyze/analyze-timespan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_timespan` (function, line 12) `int verb_timespan(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 13) `STRV_FOREACH(input_timespan, strv_skip(argv, 1))`
- Depends on: `src/analyze/analyze-timespan.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-timespan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_timespan` (function, line 6) `int verb_timespan(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-timespan.c`, `src/analyze/analyze.c`

## src/analyze/analyze-timestamp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_timestamp_one` (function, line 12) `static int test_timestamp_one(const char *p)`
  - `verb_timestamp` (function, line 79) `int verb_timestamp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 83) `STRV_FOREACH(arg, args)`
- Depends on: `src/analyze/analyze-timestamp.h`, `src/analyze/analyze.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/shared/format-table.h`

## src/analyze/analyze-timestamp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_timestamp` (function, line 6) `int verb_timestamp(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-timestamp.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strv_fnmatch_strv_or_empty` (function, line 16) `static bool strv_fnmatch_strv_or_empty(char* const* patterns, char **strv, int flags)`
  - `verb_unit_files` (function, line 24) `int verb_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 40) `HASHMAP_FOREACH_KEY(dst, k, unit_ids)`
  - `HASHMAP_FOREACH_KEY` (function, line 48) `HASHMAP_FOREACH_KEY(v, k, unit_names)`
- Depends on: `src/analyze/analyze-unit-files.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/unit-file.h`

## src/analyze/analyze-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_files` (function, line 6) `int verb_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-files.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-gdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_gdb` (function, line 22) `int verb_unit_gdb(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-unit-gdb.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-unit-gdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_gdb` (function, line 6) `int verb_unit_gdb(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-paths.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_paths` (function, line 10) `int verb_unit_paths(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-unit-paths.h`, `src/analyze/analyze.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-path/path-lookup.h`

## src/analyze/analyze-unit-paths.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_paths` (function, line 6) `int verb_unit_paths(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-paths.c`, `src/analyze/analyze.c`

## src/analyze/analyze-unit-shell.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_shell` (function, line 23) `int verb_unit_shell(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-unit-shell.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-util.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-unit-shell.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_unit_shell` (function, line 6) `int verb_unit_shell(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze.c`

## src/analyze/analyze-verify-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_syntax_callback` (function, line 25) `static void log_syntax_callback(const char *unit, int level, void *userdata)`
  - `verify_prepare_filename` (function, line 44) `int verify_prepare_filename(const char *filename, char **ret)`
  - `find_unit_directory` (function, line 81) `static int find_unit_directory(const char *p, char **ret)`
  - `verify_set_unit_path` (function, line 129) `int verify_set_unit_path(char **filenames)`
  - `STRV_FOREACH` (function, line 135) `STRV_FOREACH(filename, filenames)`
  - `verify_socket` (function, line 168) `static int verify_socket(Unit *u)`
  - `verify_executable` (function, line 189) `int verify_executable(Unit *u, const ExecCommand *exec, const char *root)`
  - `verify_executables` (function, line 205) `static int verify_executables(Unit *u, const char *root)`
  - `verify_documentation` (function, line 223) `static int verify_documentation(Unit *u, bool check_man)`
  - `STRV_FOREACH` (function, line 226) `STRV_FOREACH(p, u->documentation)`
  - `verify_unit` (function, line 249) `static int verify_unit(Unit *u, bool check_man, const char *root)`
  - `set_destroy_ignore_pointer_max` (function, line 270) `static void set_destroy_ignore_pointer_max(Set **s)`
  - `verify_units` (function, line 276) `int verify_units(
                char **filenames,
                RuntimeScope scope,
         ...`
  - `STRV_FOREACH` (function, line 324) `STRV_FOREACH(filename, filenames)`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/core/all-units.h`, `src/core/manager.h`, `src/core/unit-serialize.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/pager.h`, `src/systemd/sd-bus.h`

## src/analyze/analyze-verify-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RecursiveErrors` (enum, line 9)
  - `ExecCommand` (type_alias, line 5) `typedef struct ExecCommand ExecCommand;`
  - `Unit` (type_alias, line 7) `typedef struct Unit Unit;`
  - `verify_set_unit_path` (function, line 17) `int verify_set_unit_path(char **filenames);`
  - `verify_prepare_filename` (function, line 18) `int verify_prepare_filename(const char *filename, char **ret);`
  - `verify_executable` (function, line 19) `int verify_executable(Unit *u, const ExecCommand *exec, const char *root);`
  - `verify_units` (function, line 20) `int verify_units(char **filenames, RuntimeScope scope, bool check_man, bool run_generators, RecursiveErrors recursive_errors, const char *root);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-condition.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/analyze/test-verify.c`

## src/analyze/analyze-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_aliases` (function, line 16) `static int process_aliases(char *argv[], char *tempdir, char ***ret)`
  - `STRV_FOREACH` (function, line 24) `STRV_FOREACH(filename, strv_skip(argv, 1))`
  - `verb_verify` (function, line 62) `int verb_verify(int argc, char *argv[], uintptr_t _data, void *userdata)`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze-verify.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/shared/copy.h`, `src/shared/rm-rf.h`

## src/analyze/analyze-verify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `verb_verify` (function, line 6) `int verb_verify(int argc, char *argv[], uintptr_t _data, void *userdata);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`

## src/analyze/analyze.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_bus` (function, line 124) `int acquire_bus(sd_bus **bus, bool *use_full_bus)`
  - `bus_get_unit_property_strv` (function, line 138) `int bus_get_unit_property_strv(sd_bus *bus, const char *path, const char *property, char ***strv)`
  - `time_parsing_hint` (function, line 161) `void time_parsing_hint(const char *p, bool calendar, bool timestamp, bool timespan)`
  - `verb_transient_settings` (function, line 173) `static int verb_transient_settings(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 179) `STRV_FOREACH(arg, strv_skip(argv, 1))`
  - `help` (function, line 196) `static int help(void)`
  - `verb_help` (function, line 329) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 333) `static int parse_argv(int argc, char *argv[])`
  - `disabled` (function, line 438) `* reordering disabled (i.e. with the "-" prefix in the option string), looking for the first
    ...`
  - `run` (function, line 775) `static int run(int argc, char *argv[])`
- Depends on: `src/analyze/analyze-architectures.h`, `src/analyze/analyze-blame.h`, `src/analyze/analyze-calendar.h`, `src/analyze/analyze-capability.h`, `src/analyze/analyze-cat-config.h`, `src/analyze/analyze-chid.h`, `src/analyze/analyze-compare-versions.h`, `src/analyze/analyze-condition.h`, `src/analyze/analyze-critical-chain.h`, `src/analyze/analyze-dlopen-metadata.h`, `src/analyze/analyze-dot.h`, `src/analyze/analyze-dump.h`, `src/analyze/analyze-exit-status.h`, `src/analyze/analyze-fdstore.h`, `src/analyze/analyze-filesystems.h`, `src/analyze/analyze-has-tpm2.h`, `src/analyze/analyze-image-policy.h`, `src/analyze/analyze-inspect-elf.h`, `src/analyze/analyze-log-control.h`, `src/analyze/analyze-malloc.h`, `src/analyze/analyze-nvpcrs.h`, `src/analyze/analyze-pcrs.h`, `src/analyze/analyze-plot.h`, `src/analyze/analyze-security.h`, `src/analyze/analyze-service-watchdogs.h`, `src/analyze/analyze-smbios11.h`, `src/analyze/analyze-srk.h`, `src/analyze/analyze-syscall-filter.h`, `src/analyze/analyze-time.h`, `src/analyze/analyze-timespan.h`, `src/analyze/analyze-timestamp.h`, `src/analyze/analyze-unit-files.h`, `src/analyze/analyze-unit-gdb.h`, `src/analyze/analyze-unit-paths.h`, `src/analyze/analyze-unit-shell.h`, `src/analyze/analyze-verify-util.h`, `src/analyze/analyze-verify.h`, `src/analyze/analyze.h`, `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/calendarspec.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`

## src/analyze/analyze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DotMode` (enum, line 8)
  - `CapabilityMode` (enum, line 14)
  - `acquire_bus` (function, line 51) `int acquire_bus(sd_bus **bus, bool *use_full_bus);`
  - `bus_get_unit_property_strv` (function, line 53) `int bus_get_unit_property_strv(sd_bus *bus, const char *path, const char *property, char ***strv);`
  - `time_parsing_hint` (function, line 55) `void time_parsing_hint(const char *p, bool calendar, bool timestamp, bool timespan);`
  - `arg_dot` (variable, line 19) `extern DotMode arg_dot;`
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
  - `TEST` (function, line 10) `TEST(verify_nonexistent)`
  - `assert_se` (function, line 12) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 13) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 16) `assert_se(verify_executable(NULL, &(ExecCommand)`
  - `assert_se` (function, line 17) `assert_se(verify_executable(NULL, &(ExecCommand)`
- Depends on: `src/analyze/analyze-verify-util.h`, `src/analyze/analyze.h`, `src/core/execute.h`, `src/shared/tests.h`
