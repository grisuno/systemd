# Subsystem: analyze

## src/analyze/analyze-architectures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_arch` (function, line 11) `static int add_arch(Table *t, Architecture a)`
  - `verb_architectures` (function, line 44) `int verb_architectures(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 57) `STRV_FOREACH(arg, args)`

## src/analyze/analyze-architectures.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-blame.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_blame` (function, line 11) `int verb_blame(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-blame.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-calendar.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_calendar_one` (function, line 14) `static int test_calendar_one(usec_t n, const char *p)`
  - `verb_calendar` (function, line 124) `int verb_calendar(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 133) `STRV_FOREACH(p, strv_skip(argv, 1))`

## src/analyze/analyze-calendar.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-capability.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_capability` (function, line 10) `static int table_add_capability(Table *table, int c)`
  - `verb_capabilities` (function, line 21) `int verb_capabilities(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-capability.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-cat-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_cat_config` (function, line 11) `int verb_cat_config(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 18) `STRV_FOREACH(arg, list)`
  - `FOREACH_STRING` (function, line 25) `FOREACH_STRING(dir, CONF_PATHS(""))`

## src/analyze/analyze-cat-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-chid.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-compare-versions.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_compare_versions` (function, line 9) `int verb_compare_versions(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-compare-versions.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-condition.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-critical-chain.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-dlopen-metadata.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_dlopen_metadata` (function, line 14) `int verb_dlopen_metadata(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 50) `JSON_VARIANT_ARRAY_FOREACH(z, dlopen_metadata)`

## src/analyze/analyze-dlopen-metadata.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-dot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-dump.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-exit-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_exit_status` (function, line 9) `int verb_exit_status(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-exit-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-fdstore.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_fdstore` (function, line 18) `static int dump_fdstore(sd_bus *bus, const char *arg)`
  - `verb_fdstore` (function, line 103) `int verb_fdstore(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 111) `STRV_FOREACH(arg, strv_skip(argv, 1))`

## src/analyze/analyze-fdstore.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-filesystems.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-has-tpm2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_has_tpm2` (function, line 10) `int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_identify_tpm2` (function, line 14) `int verb_identify_tpm2(int argc, char **argv, uintptr_t _data, void *userdata)`

## src/analyze/analyze-has-tpm2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-image-policy.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table_add_designator_line` (function, line 10) `static int table_add_designator_line(Table *table, PartitionDesignator d, PartitionPolicyFlags f)`
  - `verb_image_policy` (function, line 85) `int verb_image_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-image-policy.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-inspect-elf.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-log-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_log_control` (function, line 10) `int verb_log_control(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-log-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-malloc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dump_malloc_info` (function, line 14) `static int dump_malloc_info(sd_bus *bus, char *service)`
  - `verb_malloc` (function, line 36) `int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(service, services)`

## src/analyze/analyze-malloc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-nvpcrs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_nvpcr_to_table` (function, line 14) `static int add_nvpcr_to_table(Tpm2Context **c, Table *t, const char *name)`
  - `verb_nvpcrs` (function, line 52) `int verb_nvpcrs(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 85) `STRV_FOREACH(i, l)`

## src/analyze/analyze-nvpcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-pcrs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `SCALE_X` (macro, line 21)
  - `SCALE_Y` (macro, line 23)
  - `svg` (macro, line 24)
  - `svg_bar` (macro, line 26)
  - `svg_text` (macro, line 32)
  - `svg_timestamp` (macro, line 39)

## src/analyze/analyze-plot.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-security.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-service-watchdogs.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_service_watchdogs` (function, line 13) `int verb_service_watchdogs(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-service-watchdogs.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-smbios11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_smbios11` (function, line 12) `int verb_smbios11(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-smbios11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-srk.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_srk` (function, line 12) `int verb_srk(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-srk.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-syscall-filter.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-time-data.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BootTimes` (struct, line 7)
  - `UnitTimes` (struct, line 42)

## src/analyze/analyze-time.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_time` (function, line 11) `int verb_time(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-time.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-timespan.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_timespan` (function, line 11) `int verb_timespan(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 13) `STRV_FOREACH(input_timespan, strv_skip(argv, 1))`

## src/analyze/analyze-timespan.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-timestamp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_timestamp_one` (function, line 11) `static int test_timestamp_one(const char *p)`
  - `verb_timestamp` (function, line 78) `int verb_timestamp(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 83) `STRV_FOREACH(arg, args)`

## src/analyze/analyze-timestamp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-unit-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strv_fnmatch_strv_or_empty` (function, line 15) `static bool strv_fnmatch_strv_or_empty(char* const* patterns, char **strv, int flags)`
  - `verb_unit_files` (function, line 23) `int verb_unit_files(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH_KEY` (function, line 39) `HASHMAP_FOREACH_KEY(dst, k, unit_ids)`
  - `HASHMAP_FOREACH_KEY` (function, line 47) `HASHMAP_FOREACH_KEY(v, k, unit_names)`

## src/analyze/analyze-unit-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-unit-gdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_gdb` (function, line 21) `int verb_unit_gdb(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-unit-gdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-unit-paths.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_paths` (function, line 9) `int verb_unit_paths(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-unit-paths.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-unit-shell.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_unit_shell` (function, line 22) `int verb_unit_shell(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-unit-shell.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze-verify-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/analyze/analyze-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_aliases` (function, line 15) `static int process_aliases(char *argv[], char *tempdir, char ***ret)`
  - `STRV_FOREACH` (function, line 23) `STRV_FOREACH(filename, strv_skip(argv, 1))`
  - `verb_verify` (function, line 61) `int verb_verify(int argc, char *argv[], uintptr_t _data, void *userdata)`

## src/analyze/analyze-verify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/analyze/analyze.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
