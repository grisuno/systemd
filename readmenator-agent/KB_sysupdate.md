# Subsystem: sysupdate

## src/sysupdate/sysupdate-cache.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `web_cache_item_free` (function, line 10) `static WebCacheItem* web_cache_item_free(WebCacheItem *i)`
  - `web_cache_add_item` (function, line 22) `int web_cache_add_item(
                Hashmap **web_cache,
                const char *url,
   ...`
  - `web_cache_get_item` (function, line 78) `WebCacheItem* web_cache_get_item(Hashmap *web_cache, const char *url, bool verified)`
  - `WEB_CACHE_ENTRIES_MAX` (macro, line 7)
  - `WEB_CACHE_ITEM_SIZE_MAX` (macro, line 9)

## src/sysupdate/sysupdate-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WebCacheItem` (struct, line 6)

## src/sysupdate/sysupdate-feature.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `feature_free` (function, line 11) `static Feature *feature_free(Feature *f)`
  - `feature_new` (function, line 24) `Feature *feature_new(void)`
  - `config_parse_url_specifiers` (function, line 44) `static int config_parse_url_specifiers(
                const char *unit,
                const c...`
  - `feature_read_definition` (function, line 82) `int feature_read_definition(Feature *f, const char *path, const char *const *dirs)`

## src/sysupdate/sysupdate-feature.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Feature` (struct, line 6)

## src/sysupdate/sysupdate-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/sysupdate/sysupdate-instance.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `instance_metadata_destroy` (function, line 6) `void instance_metadata_destroy(InstanceMetadata *m)`
  - `instance_new` (function, line 11) `int instance_new(
                Resource *rr,
                const char *path,
               ...`
  - `instance_free` (function, line 51) `Instance *instance_free(Instance *i)`

## src/sysupdate/sysupdate-instance.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstanceMetadata` (struct, line 9)
  - `Instance` (struct, line 40)
  - `INSTANCE_METADATA_NULL` (macro, line 27)

## src/sysupdate/sysupdate-partition.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `gpt_partition_type_uuid_for_sysupdate_partial` (function, line 17) `int gpt_partition_type_uuid_for_sysupdate_partial(sd_id128_t type, sd_id128_t *ret)`
  - `gpt_partition_type_uuid_for_sysupdate_pending` (function, line 21) `int gpt_partition_type_uuid_for_sysupdate_pending(sd_id128_t type, sd_id128_t *ret)`
  - `partition_info_destroy` (function, line 25) `void partition_info_destroy(PartitionInfo *p)`
  - `partition_info_copy` (function, line 32) `int partition_info_copy(PartitionInfo *dest, const PartitionInfo *src)`
  - `read_partition_info` (function, line 59) `int read_partition_info(
                struct fdisk_context *c,
                struct fdisk_ta...`
  - `find_suitable_partition` (function, line 147) `int find_suitable_partition(
                const char *device,
                uint64_t space,
...`
  - `patch_partition` (function, line 209) `int patch_partition(
                const char *device,
                const PartitionInfo *inf...`
  - `GPT_SYSUPDATE_PARTIAL_APP_ID` (macro, line 15)
  - `GPT_SYSUPDATE_PENDING_APP_ID` (macro, line 16)

## src/sysupdate/sysupdate-partition.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PartitionInfo` (struct, line 20)
  - `PARTITION_INFO_NULL` (macro, line 31)

## src/sysupdate/sysupdate-pattern.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PatternElement` (struct, line 35)
  - `pattern_element_free_all` (function, line 40) `static PatternElement *pattern_element_free_all(PatternElement *e)`
  - `pattern_element_type_from_char` (function, line 48) `static PatternElementType pattern_element_type_from_char(char c)`
  - `valid_char` (function, line 79) `static bool valid_char(char x)`
  - `pattern_split` (function, line 90) `static int pattern_split(
                const char *pattern,
                PatternElement **ret)`
  - `pattern_match` (function, line 209) `int pattern_match(const char *pattern, const char *s, InstanceMetadata *ret)`
  - `LIST_FOREACH` (function, line 224) `LIST_FOREACH(elements, e, elements)`
  - `pattern_match_many` (function, line 448) `int pattern_match_many(char **patterns, const char *s, InstanceMetadata *ret)`
  - `STRV_FOREACH` (function, line 452) `STRV_FOREACH(p, patterns)`
  - `pattern_valid` (function, line 472) `int pattern_valid(const char *pattern)`
  - `pattern_format` (function, line 484) `int pattern_format(
                const char *pattern,
                const InstanceMetadata *...`
  - `LIST_FOREACH` (function, line 501) `LIST_FOREACH(elements, e, elements)`

## src/sysupdate/sysupdate-pattern.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/sysupdate/sysupdate-resource.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resource_destroy` (function, line 39) `void resource_destroy(Resource *rr)`
  - `resource_add_instance` (function, line 50) `static int resource_add_instance(
                Resource *rr,
                const char *path,...`
  - `resource_load_from_directory_recursive` (function, line 79) `static int resource_load_from_directory_recursive(
                Resource *rr,
                ...`
  - `resource_load_from_directory` (function, line 201) `static int resource_load_from_directory(
                Resource *rr,
                mode_t m)`
  - `resource_load_from_blockdev` (function, line 223) `static int resource_load_from_blockdev(Resource *rr)`
  - `download_manifest` (function, line 318) `static int download_manifest(
                const char *url,
                bool verify_signat...`
  - `process_magic_file` (function, line 404) `static int process_magic_file(
                const char *fn,
                const struct iovec...`
  - `resource_load_from_web` (function, line 466) `static int resource_load_from_web(
                Resource *rr,
                bool verify,
   ...`
  - `instance_cmp` (function, line 601) `static int instance_cmp(Instance *const*a, Instance *const*b)`
  - `resource_load_instances` (function, line 622) `int resource_load_instances(Resource *rr, bool verify, Hashmap **web_cache)`
  - `instance_version_match` (function, line 658) `static int instance_version_match(Instance *const*a, Instance *const*b)`
  - `resource_find_instance` (function, line 670) `Instance* resource_find_instance(Resource *rr, const char *version)`
  - `get_sysext_overlay_block` (function, line 683) `static int get_sysext_overlay_block(const char *p, dev_t *ret)`
  - `resource_resolve_path` (function, line 724) `int resource_resolve_path(
                Resource *rr,
                const char *root,
      ...`

## src/sysupdate/sysupdate-resource.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Resource` (struct, line 71)
  - `RESOURCE_IS_SOURCE` (function, line 18) `static inline bool RESOURCE_IS_SOURCE(ResourceType t)`
  - `RESOURCE_IS_TARGET` (function, line 28) `static inline bool RESOURCE_IS_TARGET(ResourceType t)`
  - `RESOURCE_IS_FILESYSTEM` (function, line 39) `static inline bool RESOURCE_IS_FILESYSTEM(ResourceType t)`
  - `RESOURCE_IS_TAR` (function, line 46) `static inline bool RESOURCE_IS_TAR(ResourceType t)`
  - `RESOURCE_IS_URL` (function, line 52) `static inline bool RESOURCE_IS_URL(ResourceType t)`

## src/sysupdate/sysupdate-transfer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CalloutContext` (struct, line 983)
  - `transfer_free` (function, line 48) `Transfer* transfer_free(Transfer *t)`
  - `transfer_new` (function, line 77) `Transfer* transfer_new(Context *ctx)`
  - `config_parse_protect_version` (function, line 109) `static int config_parse_protect_version(
                const char *unit,
                const ...`
  - `config_parse_min_version` (function, line 147) `static int config_parse_min_version(
                const char *unit,
                const char...`
  - `config_parse_url_specifiers` (function, line 181) `static int config_parse_url_specifiers(
                const char *unit,
                const c...`
  - `config_parse_current_symlink` (function, line 223) `static int config_parse_current_symlink(
                const char *unit,
                const ...`
  - `config_parse_instances_max` (function, line 255) `static int config_parse_instances_max(
                const char *unit,
                const ch...`
  - `config_parse_resource_pattern` (function, line 295) `static int config_parse_resource_pattern(
                const char *unit,
                const...`
  - `config_parse_resource_path` (function, line 349) `static int config_parse_resource_path(
                const char *unit,
                const ch...`
  - `config_parse_resource_ptype` (function, line 392) `static int config_parse_resource_ptype(
                const char *unit,
                const c...`
  - `config_parse_partition_uuid` (function, line 420) `static int config_parse_partition_uuid(
                const char *unit,
                const c...`
  - `config_parse_partition_flags` (function, line 448) `static int config_parse_partition_flags(
                const char *unit,
                const ...`
  - `transfer_decide_if_enabled` (function, line 476) `static bool transfer_decide_if_enabled(Transfer *t, Hashmap *known_features)`
  - `STRV_FOREACH` (function, line 481) `STRV_FOREACH(id, t->requisite_features)`
  - `STRV_FOREACH` (function, line 492) `STRV_FOREACH(id, t->features)`
  - `transfer_read_definition` (function, line 501) `int transfer_read_definition(Transfer *t, const char *path, const char **dirs, Hashmap *known_fea...`
  - `transfer_resolve_paths` (function, line 669) `int transfer_resolve_paths(
                Transfer *t,
                const char *root,
      ...`
  - `transfer_remove_temporary` (function, line 694) `static void transfer_remove_temporary(Transfer *t)`
  - `transfer_instance_vacuum` (function, line 743) `static int transfer_instance_vacuum(
                Transfer *t,
                Instance *insta...`
  - `transfer_vacuum` (function, line 795) `int transfer_vacuum(
                Transfer *t,
                uint64_t space,
               ...`
  - `compile_pattern_fields` (function, line 947) `static void compile_pattern_fields(
                const Transfer *t,
                const Inst...`
  - `callout_context_free` (function, line 992) `static CalloutContext *callout_context_free(CalloutContext *ctx)`
  - `callout_context_new` (function, line 1004) `static int callout_context_new(const Transfer *t, const Instance *i, TransferProgress cb,
       ...`
  - `helper_on_exit` (function, line 1029) `static int helper_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `helper_on_notify` (function, line 1059) `static int helper_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `run_callout` (function, line 1107) `static int run_callout(
                const char *name,
                char *cmdline[],
      ...`
  - `transfer_acquire_instance` (function, line 1260) `int transfer_acquire_instance(Transfer *t, Instance *i, InstanceMetadata *f, TransferProgress cb,...`
  - `transfer_process_partial_and_pending_instance` (function, line 1599) `int transfer_process_partial_and_pending_instance(Transfer *t, Instance *i)`
  - `transfer_install_instance` (function, line 1635) `int transfer_install_instance(
                Transfer *t,
                Instance *i,
        ...`
  - `DEFAULT_FILE_INSTANCES_MAX` (macro, line 47)

## src/sysupdate/sysupdate-transfer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transfer` (struct, line 10)

## src/sysupdate/sysupdate-update-set-flags.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_flags_to_color` (function, line 6) `const char* update_set_flags_to_color(UpdateSetFlags flags)`
  - `update_set_flags_to_glyph` (function, line 29) `const char* update_set_flags_to_glyph(UpdateSetFlags flags)`
  - `update_set_flags_to_string` (function, line 49) `const char* update_set_flags_to_string(UpdateSetFlags flags)`

## src/sysupdate/sysupdate-update-set-flags.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/sysupdate/sysupdate-update-set.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_free` (function, line 7) `UpdateSet* update_set_free(UpdateSet *us)`
  - `update_set_cmp` (function, line 17) `int update_set_cmp(UpdateSet *const*a, UpdateSet *const*b)`

## src/sysupdate/sysupdate-update-set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UpdateSet` (struct, line 7)

## src/sysupdate/sysupdate-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reboot_now` (function, line 10) `int reboot_now(void)`

## src/sysupdate/sysupdate-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SD_SYSUPDATE_OFFLINE` (macro, line 6)
  - `SD_SYSUPDATE_FLAGS_ALL` (macro, line 8)

## src/sysupdate/sysupdate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 67)
  - `context_free` (function, line 83) `static Context* context_free(Context *c)`
  - `context_new` (function, line 108) `static Context* context_new(void)`
  - `free_transfers` (function, line 113) `static void free_transfers(Transfer **array, size_t n)`
  - `read_definitions` (function, line 119) `static int read_definitions(
                Context *c,
                const char **dirs,
     ...`
  - `context_read_definitions` (function, line 177) `static int context_read_definitions(Context *c, const char* node, bool requires_enabled_transfers)`
  - `STRV_FOREACH` (function, line 193) `STRV_FOREACH(dir, l)`
  - `context_load_installed_instances` (function, line 263) `static int context_load_installed_instances(Context *c)`
  - `FOREACH_ARRAY` (function, line 270) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 281) `FOREACH_ARRAY(tr, c->disabled_transfers, c->n_disabled_transfers)`
  - `context_load_available_instances` (function, line 295) `static int context_load_available_instances(Context *c)`
  - `FOREACH_ARRAY` (function, line 302) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `context_discover_update_sets_by_flag` (function, line 316) `static int context_discover_update_sets_by_flag(Context *c, UpdateSetFlags flags)`
  - `FOREACH_ARRAY` (function, line 333) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(inst, rr->instances, rr->n_instances)`
  - `FOREACH_ARRAY` (function, line 433) `FOREACH_ARRAY(update_set, c->update_sets, c->n_update_sets)`
  - `context_discover_update_sets` (function, line 516) `static int context_discover_update_sets(Context *c)`
  - `context_show_table` (function, line 539) `static int context_show_table(Context *c)`
  - `FOREACH_ARRAY` (function, line 553) `FOREACH_ARRAY(update_set, c->update_sets, c->n_update_sets)`
  - `context_update_set_by_version` (function, line 577) `static UpdateSet* context_update_set_by_version(Context *c, const char *version)`
  - `context_show_version` (function, line 588) `static int context_show_version(Context *c, const char *version)`
  - `FOREACH_ARRAY` (function, line 643) `FOREACH_ARRAY(transfer, c->transfers, c->n_transfers)`
  - `STRV_FOREACH` (function, line 650) `STRV_FOREACH(changelog, tr->changelog)`
  - `FOREACH_ARRAY` (function, line 668) `FOREACH_ARRAY(inst, us->instances, us->n_instances)`
  - `STRV_FOREACH` (function, line 825) `STRV_FOREACH(url, changelog_urls)`
  - `context_vacuum` (function, line 864) `static int context_vacuum(
                Context *c,
                uint64_t space,
          ...`
  - `FOREACH_ARRAY` (function, line 879) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 893) `FOREACH_ARRAY(tr, c->disabled_transfers, c->n_disabled_transfers)`
  - `context_make_offline` (function, line 927) `static int context_make_offline(Context **ret, const char *node, bool requires_enabled_transfers)`
  - `context_make_online` (function, line 952) `static int context_make_online(Context **ret, const char *node)`
  - `context_on_acquire_progress` (function, line 979) `static int context_on_acquire_progress(const Transfer *t, const Instance *inst, unsigned percentage)`
  - `context_acquire` (function, line 1005) `static int context_acquire(
                Context *c,
                const char *version)`
  - `context_process_partial_and_pending` (function, line 1121) `static int context_process_partial_and_pending(
                Context *c,
                const...`
  - `context_install` (function, line 1183) `static int context_install(
                Context *c,
                const char *version,
    ...`
  - `process_image` (function, line 1234) `static int process_image(
                bool ro,
                char **ret_mounted_dir,
      ...`
  - `verb_list` (function, line 1279) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1308) `FOREACH_ARRAY(update_set, context->update_sets, context->n_update_sets)`
  - `FOREACH_ARRAY` (function, line 1322) `FOREACH_ARRAY(tr, context->transfers, context->n_transfers)
                        STRV_FOREACH(...`
  - `verb_features` (function, line 1347) `static int verb_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1380) `FOREACH_ARRAY(tr, context->transfers, context->n_transfers)`
  - `FOREACH_ARRAY` (function, line 1391) `FOREACH_ARRAY(tr, context->disabled_transfers, context->n_disabled_transfers)`
  - `HASHMAP_FOREACH` (function, line 1446) `HASHMAP_FOREACH(f, context->features)`
  - `HASHMAP_FOREACH` (function, line 1463) `HASHMAP_FOREACH(f, context->features)`
  - `verb_check_new` (function, line 1481) `static int verb_check_new(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_vacuum` (function, line 1522) `static int verb_vacuum(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_update_impl` (function, line 1550) `static int verb_update_impl(int argc, char **argv, UpdateActionFlags action_flags)`
  - `verb_update` (function, line 1617) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_acquire` (function, line 1626) `static int verb_acquire(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pending_or_reboot` (function, line 1630) `static int verb_pending_or_reboot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `component_name_valid` (function, line 1683) `static int component_name_valid(const char *c)`
  - `verb_components` (function, line 1704) `static int verb_components(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1727) `FOREACH_ARRAY(i, directories, n_directories)`
  - `help` (function, line 1794) `static int help(void)`
  - `verb_help` (function, line 1846) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1850) `static int parse_argv(int argc, char *argv[])`
  - `sysupdate_main` (function, line 2018) `static int sysupdate_main(int argc, char *argv[])`
  - `run` (function, line 2037) `static int run(int argc, char *argv[])`

## src/sysupdate/sysupdate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/sysupdate/sysupdated.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Manager` (struct, line 49)
  - `Target` (struct, line 87)
  - `Job` (struct, line 116)
  - `job_free` (function, line 164) `static Job *job_free(Job *j)`
  - `job_new` (function, line 190) `static int job_new(JobType type, Target *t, sd_bus_message *msg, JobComplete complete_cb, Job **ret)`
  - `job_requires_busy` (function, line 227) `static bool job_requires_busy(Job *j)`
  - `job_parse_child_output` (function, line 230) `static int job_parse_child_output(int _fd, sd_json_variant **ret)`
  - `job_on_ready` (function, line 257) `static void job_on_ready(Job *j)`
  - `job_on_errno` (function, line 283) `static void job_on_errno(Job *j, const char *buf)`
  - `job_on_progress` (function, line 300) `static void job_on_progress(Job *j, const char *buf)`
  - `job_on_version` (function, line 321) `static void job_on_version(Job *j, const char *version)`
  - `job_on_exit` (function, line 331) `static int job_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `sysupdate_binary_path` (function, line 406) `static inline const char* sysupdate_binary_path(void)`
  - `target_get_argument` (function, line 410) `static int target_get_argument(Target *t, char **ret)`
  - `job_start` (function, line 433) `static int job_start(Job *j)`
  - `job_cancel` (function, line 568) `static int job_cancel(Job *j)`
  - `job_method_cancel` (function, line 582) `static int job_method_cancel(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `job_object_find` (function, line 638) `static int job_object_find(
                sd_bus *bus,
                const char *path,
      ...`
  - `job_node_enumerator` (function, line 672) `static int job_node_enumerator(
                sd_bus *bus,
                const char *path,
  ...`
  - `HASHMAP_FOREACH` (function, line 688) `HASHMAP_FOREACH(j, m->jobs)`
  - `target_free` (function, line 719) `static Target *target_free(Target *t)`
  - `target_new` (function, line 735) `static int target_new(Manager *m, TargetClass class, const char *name, const char *path, Target *...`
  - `sysupdate_run_simple` (function, line 770) `static int sysupdate_run_simple(sd_json_variant **ret, Target *t, ...)`
  - `log_full_errno` (function, line 863) `log_full_errno((lvl), (r), "Invalid JSON response from 'systemd-sysupdate %s': %s", (verb), (msg)...`
  - `target_method_list` (function, line 900) `static int target_method_list(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_describe_finish` (function, line 947) `static int target_method_describe_finish(
                sd_bus_message *msg,
                co...`
  - `target_method_describe` (function, line 966) `static int target_method_describe(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_check_new_finish` (function, line 1022) `static int target_method_check_new_finish(
                sd_bus_message *msg,
                c...`
  - `target_method_check_new` (function, line 1045) `static int target_method_check_new(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_acquire_finished_early` (function, line 1082) `static int target_method_acquire_finished_early(
                sd_bus_message *msg,
           ...`
  - `target_method_acquire_detach` (function, line 1095) `static int target_method_acquire_detach(sd_bus_message *msg, const Job *j)`
  - `target_method_acquire` (function, line 1108) `static int target_method_acquire(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_install_finished_early` (function, line 1166) `static int target_method_install_finished_early(
                sd_bus_message *msg,
           ...`
  - `target_method_install_detach` (function, line 1179) `static int target_method_install_detach(sd_bus_message *msg, const Job *j)`
  - `target_method_install` (function, line 1192) `static int target_method_install(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_vacuum_finish` (function, line 1250) `static int target_method_vacuum_finish(
                sd_bus_message *msg,
                cons...`
  - `target_method_vacuum` (function, line 1280) `static int target_method_vacuum(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_get_version` (function, line 1316) `static int target_method_get_version(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_get_appstream` (function, line 1339) `static int target_get_appstream(Target *t, char ***ret)`
  - `target_method_get_appstream` (function, line 1359) `static int target_method_get_appstream(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_list_features` (function, line 1380) `static int target_method_list_features(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_describe_feature` (function, line 1419) `static int target_method_describe_feature(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `feature_name_is_valid` (function, line 1454) `static bool feature_name_is_valid(const char *name)`
  - `target_method_set_feature_enabled` (function, line 1467) `static int target_method_set_feature_enabled(sd_bus_message *msg, void *userdata, sd_bus_error *e...`
  - `target_list_components` (function, line 1541) `static int target_list_components(Target *t, char ***ret_components, bool *ret_have_default)`
  - `target_object_find` (function, line 1573) `static int target_object_find(
                sd_bus *bus,
                const char *path,
   ...`
  - `target_bus_path` (function, line 1611) `static char *target_bus_path(Target *t)`
  - `target_node_enumerator` (function, line 1623) `static int target_node_enumerator(
                sd_bus *bus,
                const char *path,...`
  - `HASHMAP_FOREACH` (function, line 1644) `HASHMAP_FOREACH(t, m->targets)`
  - `manager_free` (function, line 1741) `static Manager *manager_free(Manager *m)`
  - `manager_on_notify` (function, line 1757) `static int manager_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 1773) `HASHMAP_FOREACH(j, m->jobs)`
  - `manager_new` (function, line 1808) `static int manager_new(Manager **ret)`
  - `manager_enumerate_image_class` (function, line 1858) `static int manager_enumerate_image_class(Manager *m, TargetClass class)`
  - `HASHMAP_FOREACH` (function, line 1867) `HASHMAP_FOREACH(image, images)`
  - `manager_enumerate_components` (function, line 1896) `static int manager_enumerate_components(Manager *m)`
  - `STRV_FOREACH` (function, line 1918) `STRV_FOREACH(component, components)`
  - `manager_enumerate_targets` (function, line 1939) `static int manager_enumerate_targets(Manager *m)`
  - `FOREACH_ARRAY` (function, line 1950) `FOREACH_ARRAY(class, discoverable_classes, ELEMENTSOF(discoverable_classes))`
  - `manager_ensure_targets` (function, line 1964) `static int manager_ensure_targets(Manager *m)`
  - `method_list_targets` (function, line 1973) `static int method_list_targets(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1993) `HASHMAP_FOREACH(t, m->targets)`
  - `method_list_jobs` (function, line 2015) `static int method_list_jobs(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2031) `HASHMAP_FOREACH(j, m->jobs)`
  - `method_list_appstream` (function, line 2048) `static int method_list_appstream(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2061) `HASHMAP_FOREACH(t, m->targets)`
  - `manager_add_bus_objects` (function, line 2119) `static int manager_add_bus_objects(Manager *m)`
  - `manager_is_idle` (function, line 2143) `static bool manager_is_idle(void *userdata)`
  - `manager_check_idle` (function, line 2149) `static void manager_check_idle(Manager *m)`
  - `manager_run` (function, line 2159) `static int manager_run(Manager *m)`
  - `run` (function, line 2170) `static int run(int argc, char *argv[])`
  - `FEATURES_DROPIN_NAME` (macro, line 46)
  - `log_sysupdate_bad_json_full` (macro, line 861)
  - `log_sysupdate_bad_json` (macro, line 864)
  - `log_sysupdate_bad_json_debug` (macro, line 866)

## src/sysupdate/updatectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Version` (struct, line 44)
  - `Operation` (struct, line 60)
  - `DescribeParams` (struct, line 335)
  - `Feature` (struct, line 1361)
  - `version_done` (function, line 50) `static void version_done(Version *v)`
  - `operation_free` (function, line 79) `static Operation* operation_free(Operation *p)`
  - `operation_new` (function, line 102) `static Operation* operation_new(
                void *userdata,
                sd_bus *bus,
   ...`
  - `ensure_targets` (function, line 126) `static int ensure_targets(sd_bus *bus, char **argv, char ***ret_targets)`
  - `parse_target` (function, line 176) `static int parse_target(
                const char *in,
                char **ret_bus_path,
   ...`
  - `parse_targets` (function, line 216) `static int parse_targets(
                char **targets,
                size_t *ret_n,
        ...`
  - `STRV_FOREACH` (function, line 232) `STRV_FOREACH(id, targets)`
  - `log_bus_error` (function, line 262) `static int log_bus_error(int r, const sd_bus_error *error, const char *target, const char *action)`
  - `list_targets` (function, line 282) `static int list_targets(sd_bus *bus)`
  - `describe_params_done` (function, line 347) `static void describe_params_done(DescribeParams *p)`
  - `parse_describe` (function, line 354) `static int parse_describe(sd_bus_message *reply, Version *ret)`
  - `list_versions_finished` (function, line 410) `static int list_versions_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `list_versions` (function, line 451) `static int list_versions(sd_bus *bus, const char *target_path)`
  - `STRV_FOREACH` (function, line 496) `STRV_FOREACH(version, versions)`
  - `describe` (function, line 527) `static int describe(sd_bus *bus, const char *target_path, const char *version)`
  - `STRV_FOREACH` (function, line 567) `STRV_FOREACH(url, v.changelog)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 584) `JSON_VARIANT_ARRAY_FOREACH(entry, json)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 594) `JSON_VARIANT_OBJECT_FOREACH(key, value, entry)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 602) `JSON_VARIANT_OBJECT_FOREACH(key, value, entry)`
  - `verb_list` (function, line 643) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `check_describe_finished` (function, line 661) `static int check_describe_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `check_finished` (function, line 717) `static int check_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `verb_check` (function, line 754) `static int verb_check(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `update_render_progress` (function, line 821) `static int update_render_progress(sd_event_source *source, void *userdata)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 851) `ORDERED_HASHMAP_FOREACH_KEY(p, target, map)`
  - `update_properties_changed` (function, line 902) `static int update_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_install_started` (function, line 937) `static int update_install_started(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `update_install_finished` (function, line 990) `static int update_install_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_acquire_finished` (function, line 1021) `static int update_acquire_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_interrupted` (function, line 1079) `static int update_interrupted(sd_event_source *source, void *userdata)`
  - `update_acquire_started` (function, line 1107) `static int update_acquire_started(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `do_update` (function, line 1188) `static int do_update(sd_bus *bus, char **targets)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1270) `ORDERED_HASHMAP_FOREACH(p, map)`
  - `verb_update` (function, line 1285) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `do_vacuum` (function, line 1311) `static int do_vacuum(sd_bus *bus, const char *target, const char *path)`
  - `verb_vacuum` (function, line 1338) `static int verb_vacuum(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `feature_done` (function, line 1368) `static void feature_done(Feature *f)`
  - `describe_feature` (function, line 1376) `static int describe_feature(sd_bus *bus, const char *feature, Feature *ret)`
  - `list_features` (function, line 1426) `static int list_features(sd_bus *bus)`
  - `STRV_FOREACH` (function, line 1455) `STRV_FOREACH(feature, features)`
  - `verb_features` (function, line 1482) `static int verb_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable` (function, line 1531) `static int verb_enable(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1540) `STRV_FOREACH(feature, features)`
  - `help` (function, line 1610) `static int help(void)`
  - `parse_argv` (function, line 1647) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1720) `static int run(int argc, char *argv[])`
  - `SYSUPDATE_HOST_PATH` (macro, line 40)
  - `SYSUPDATE_TARGET_INTERFACE` (macro, line 42)
  - `UPDATE_PROGRESS_FAILED` (macro, line 815)
  - `UPDATE_PROGRESS_ACQUIRED` (macro, line 817)
  - `UPDATE_PROGRESS_DONE` (macro, line 818)
