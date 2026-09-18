# Subsystem: sysupdate

## src/sysupdate/sysupdate-cache.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `web_cache_item_free` (function, line 11) `static WebCacheItem* web_cache_item_free(WebCacheItem *i)`
  - `web_cache_add_item` (function, line 23) `int web_cache_add_item(
                Hashmap **web_cache,
                const char *url,
   ...`
  - `web_cache_get_item` (function, line 79) `WebCacheItem* web_cache_get_item(Hashmap *web_cache, const char *url, bool verified)`
  - `WEB_CACHE_ENTRIES_MAX` (macro, line 8) `#define WEB_CACHE_ENTRIES_MAX`
  - `WEB_CACHE_ITEM_SIZE_MAX` (macro, line 9) `#define WEB_CACHE_ITEM_SIZE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/memory-util.h`, `src/sysupdate/sysupdate-cache.h`

## src/sysupdate/sysupdate-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WebCacheItem` (struct, line 6)
  - `web_cache_add_item` (function, line 16) `int web_cache_add_item(Hashmap **cache, const char *url, bool verified, const void *data, size_t size);`
  - `web_cache_get_item` (function, line 18) `WebCacheItem* web_cache_get_item(Hashmap *cache, const char *url, bool verified);`
- Depends on: `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-cache.c`, `src/sysupdate/sysupdate-resource.c`

## src/sysupdate/sysupdate-feature.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `feature_free` (function, line 12) `static Feature *feature_free(Feature *f)`
  - `feature_new` (function, line 25) `Feature *feature_new(void)`
  - `config_parse_url_specifiers` (function, line 45) `static int config_parse_url_specifiers(
                const char *unit,
                const c...`
  - `feature_read_definition` (function, line 83) `int feature_read_definition(Feature *f, const char *path, const char *const *dirs)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hash-funcs.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/shared/conf-parser.h`, `src/shared/web-util.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate-feature.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Feature` (struct, line 6)
  - `n_ref` (type_alias, line 5) `typedef struct Feature { unsigned n_ref;`
  - `feature_new` (function, line 18) `Feature *feature_new(void);`
  - `feature_read_definition` (function, line 25) `int feature_read_definition(Feature *f, const char *path, const char *const *conf_file_dirs);`
  - `feature_hash_ops` (variable, line 23) `extern const struct hash_ops feature_hash_ops;`
- Depends on: `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-feature.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Context` (type_alias, line 7) `typedef struct Context Context;`
  - `PartitionInfo` (type_alias, line 9) `typedef struct PartitionInfo PartitionInfo;`
  - `Resource` (type_alias, line 10) `typedef struct Resource Resource;`
  - `Instance` (type_alias, line 11) `typedef struct Instance Instance;`
  - `InstanceMetadata` (type_alias, line 12) `typedef struct InstanceMetadata InstanceMetadata;`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/sysupdate/sysupdate-cache.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-partition.h`, `src/sysupdate/sysupdate-pattern.h`, `src/sysupdate/sysupdate-resource.h`, `src/sysupdate/sysupdate-transfer.h`, `src/sysupdate/sysupdate-update-set.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate-instance.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `instance_metadata_destroy` (function, line 7) `void instance_metadata_destroy(InstanceMetadata *m)`
  - `instance_new` (function, line 12) `int instance_new(
                Resource *rr,
                const char *path,
               ...`
  - `instance_free` (function, line 52) `Instance *instance_free(Instance *i)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/sysupdate/sysupdate-instance.h`

## src/sysupdate/sysupdate-instance.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstanceMetadata` (struct, line 9)
  - `Instance` (struct, line 40)
  - `instance_metadata_destroy` (function, line 55) `void instance_metadata_destroy(InstanceMetadata *m);`
  - `instance_new` (function, line 57) `int instance_new(Resource *rr, const char *path, const InstanceMetadata *f, Instance **ret);`
  - `instance_free` (function, line 58) `Instance *instance_free(Instance *i);`
  - `INSTANCE_METADATA_NULL` (macro, line 28) `#define INSTANCE_METADATA_NULL`
- Depends on: `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-partition.h`
- Imported by: `src/sysupdate/sysupdate-instance.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-partition.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `gpt_partition_type_uuid_for_sysupdate_partial` (function, line 18) `int gpt_partition_type_uuid_for_sysupdate_partial(sd_id128_t type, sd_id128_t *ret)`
  - `gpt_partition_type_uuid_for_sysupdate_pending` (function, line 22) `int gpt_partition_type_uuid_for_sysupdate_pending(sd_id128_t type, sd_id128_t *ret)`
  - `partition_info_destroy` (function, line 26) `void partition_info_destroy(PartitionInfo *p)`
  - `partition_info_copy` (function, line 33) `int partition_info_copy(PartitionInfo *dest, const PartitionInfo *src)`
  - `read_partition_info` (function, line 60) `int read_partition_info(
                struct fdisk_context *c,
                struct fdisk_ta...`
  - `find_suitable_partition` (function, line 148) `int find_suitable_partition(
                const char *device,
                uint64_t space,
...`
  - `patch_partition` (function, line 210) `int patch_partition(
                const char *device,
                const PartitionInfo *inf...`
  - `GPT_SYSUPDATE_PARTIAL_APP_ID` (macro, line 15) `#define GPT_SYSUPDATE_PARTIAL_APP_ID`
  - `GPT_SYSUPDATE_PENDING_APP_ID` (macro, line 16) `#define GPT_SYSUPDATE_PENDING_APP_ID`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/shared/fdisk-util.h`, `src/shared/gpt.h`, `src/sysupdate/sysupdate-partition.h`

## src/sysupdate/sysupdate-partition.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PartitionInfo` (struct, line 20)
  - `PartitionChange` (enum, line 8)
  - `partno` (type_alias, line 19) `typedef struct PartitionInfo { size_t partno;`
  - `partition_info_destroy` (function, line 39) `void partition_info_destroy(PartitionInfo *p);`
  - `partition_info_copy` (function, line 40) `int partition_info_copy(PartitionInfo *dest, const PartitionInfo *src);`
  - `read_partition_info` (function, line 42) `int read_partition_info(struct fdisk_context *c, struct fdisk_table *t, size_t i, PartitionInfo *ret);`
  - `gpt_partition_type_uuid_for_sysupdate_partial` (function, line 44) `int gpt_partition_type_uuid_for_sysupdate_partial(sd_id128_t type, sd_id128_t *ret);`
  - `gpt_partition_type_uuid_for_sysupdate_pending` (function, line 45) `int gpt_partition_type_uuid_for_sysupdate_pending(sd_id128_t type, sd_id128_t *ret);`
  - `find_suitable_partition` (function, line 47) `int find_suitable_partition(const char *device, uint64_t space, sd_id128_t *partition_type, PartitionInfo *ret);`
  - `patch_partition` (function, line 48) `int patch_partition(const char *device, const PartitionInfo *info, PartitionChange change);`
  - `PARTITION_INFO_NULL` (macro, line 32) `#define PARTITION_INFO_NULL`
- Depends on: `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-partition.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.h`

## src/sysupdate/sysupdate-pattern.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PatternElement` (struct, line 35)
  - `PatternElementType` (enum, line 14)
  - `PatternElement` (type_alias, line 32) `typedef struct PatternElement PatternElement;`
  - `pattern_element_free_all` (function, line 41) `static PatternElement *pattern_element_free_all(PatternElement *e)`
  - `pattern_element_type_from_char` (function, line 49) `static PatternElementType pattern_element_type_from_char(char c)`
  - `valid_char` (function, line 80) `static bool valid_char(char x)`
  - `pattern_split` (function, line 91) `static int pattern_split(
                const char *pattern,
                PatternElement **ret)`
  - `pattern_match` (function, line 210) `int pattern_match(const char *pattern, const char *s, InstanceMetadata *ret)`
  - `LIST_FOREACH` (function, line 224) `LIST_FOREACH(elements, e, elements)`
  - `pattern_match_many` (function, line 449) `int pattern_match_many(char **patterns, const char *s, InstanceMetadata *ret)`
  - `STRV_FOREACH` (function, line 453) `STRV_FOREACH(p, patterns)`
  - `pattern_valid` (function, line 473) `int pattern_valid(const char *pattern)`
  - `pattern_format` (function, line 485) `int pattern_format(
                const char *pattern,
                const InstanceMetadata *...`
  - `LIST_FOREACH` (function, line 502) `LIST_FOREACH(elements, e, elements)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-pattern.h`

## src/sysupdate/sysupdate-pattern.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pattern_match` (function, line 12) `int pattern_match(const char *pattern, const char *s, InstanceMetadata *ret);`
  - `pattern_match_many` (function, line 13) `int pattern_match_many(char **patterns, const char *s, InstanceMetadata *ret);`
  - `pattern_valid` (function, line 14) `int pattern_valid(const char *pattern);`
  - `pattern_format` (function, line 15) `int pattern_format(const char *pattern, const InstanceMetadata *fields, char **ret);`
- Depends on: `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`

## src/sysupdate/sysupdate-resource.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resource_destroy` (function, line 40) `void resource_destroy(Resource *rr)`
  - `resource_add_instance` (function, line 51) `static int resource_add_instance(
                Resource *rr,
                const char *path,...`
  - `resource_load_from_directory_recursive` (function, line 80) `static int resource_load_from_directory_recursive(
                Resource *rr,
                ...`
  - `resource_load_from_directory` (function, line 202) `static int resource_load_from_directory(
                Resource *rr,
                mode_t m)`
  - `resource_load_from_blockdev` (function, line 224) `static int resource_load_from_blockdev(Resource *rr)`
  - `download_manifest` (function, line 319) `static int download_manifest(
                const char *url,
                bool verify_signat...`
  - `process_magic_file` (function, line 405) `static int process_magic_file(
                const char *fn,
                const struct iovec...`
  - `resource_load_from_web` (function, line 467) `static int resource_load_from_web(
                Resource *rr,
                bool verify,
   ...`
  - `instance_cmp` (function, line 602) `static int instance_cmp(Instance *const*a, Instance *const*b)`
  - `resource_load_instances` (function, line 623) `int resource_load_instances(Resource *rr, bool verify, Hashmap **web_cache)`
  - `instance_version_match` (function, line 659) `static int instance_version_match(Instance *const*a, Instance *const*b)`
  - `resource_find_instance` (function, line 671) `Instance* resource_find_instance(Resource *rr, const char *version)`
  - `get_sysext_overlay_block` (function, line 684) `static int get_sysext_overlay_block(const char *p, dev_t *ret)`
  - `resource_resolve_path` (function, line 725) `int resource_resolve_path(
                Resource *rr,
                const char *root,
      ...`
  - `files` (function, line 415) `* contents of such files (which might change one day), and only look at the file name. * * Note that if multiple BEST-BEFORE-* files exist in the same listing we'll honour them all, and * fail wheneve`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/iovec-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/fdisk-util.h`, `src/shared/find-esp.h`, `src/shared/gpt.h`, `src/shared/import-util.h`, `src/sysupdate/sysupdate-cache.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-partition.h`, `src/sysupdate/sysupdate-pattern.h`, `src/sysupdate/sysupdate-resource.h`

## src/sysupdate/sysupdate-resource.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Resource` (struct, line 71)
  - `ResourceType` (enum, line 7)
  - `PathRelativeTo` (enum, line 59)
  - `type` (type_alias, line 70) `typedef struct Resource { ResourceType type;`
  - `RESOURCE_IS_SOURCE` (function, line 19) `static inline bool RESOURCE_IS_SOURCE(ResourceType t)`
  - `RESOURCE_IS_TARGET` (function, line 29) `static inline bool RESOURCE_IS_TARGET(ResourceType t)`
  - `RESOURCE_IS_FILESYSTEM` (function, line 39) `static inline bool RESOURCE_IS_FILESYSTEM(ResourceType t)`
  - `RESOURCE_IS_TAR` (function, line 47) `static inline bool RESOURCE_IS_TAR(ResourceType t)`
  - `RESOURCE_IS_URL` (function, line 53) `static inline bool RESOURCE_IS_URL(ResourceType t)`
  - `resource_destroy` (function, line 90) `void resource_destroy(Resource *rr);`
  - `resource_load_instances` (function, line 92) `int resource_load_instances(Resource *rr, bool verify, Hashmap **web_cache);`
  - `resource_find_instance` (function, line 94) `Instance* resource_find_instance(Resource *rr, const char *version);`
  - `resource_resolve_path` (function, line 96) `int resource_resolve_path(Resource *rr, const char *root, const char *relative_to_directory, const char *node);`
- Depends on: `src/shared/gpt.h`, `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate-transfer.h`

## src/sysupdate/sysupdate-transfer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CalloutContext` (struct, line 983)
  - `transfer_free` (function, line 49) `Transfer* transfer_free(Transfer *t)`
  - `transfer_new` (function, line 78) `Transfer* transfer_new(Context *ctx)`
  - `config_parse_protect_version` (function, line 110) `static int config_parse_protect_version(
                const char *unit,
                const ...`
  - `config_parse_min_version` (function, line 148) `static int config_parse_min_version(
                const char *unit,
                const char...`
  - `config_parse_url_specifiers` (function, line 182) `static int config_parse_url_specifiers(
                const char *unit,
                const c...`
  - `config_parse_current_symlink` (function, line 224) `static int config_parse_current_symlink(
                const char *unit,
                const ...`
  - `config_parse_instances_max` (function, line 256) `static int config_parse_instances_max(
                const char *unit,
                const ch...`
  - `config_parse_resource_pattern` (function, line 296) `static int config_parse_resource_pattern(
                const char *unit,
                const...`
  - `config_parse_resource_path` (function, line 350) `static int config_parse_resource_path(
                const char *unit,
                const ch...`
  - `config_parse_resource_ptype` (function, line 393) `static int config_parse_resource_ptype(
                const char *unit,
                const c...`
  - `config_parse_partition_uuid` (function, line 421) `static int config_parse_partition_uuid(
                const char *unit,
                const c...`
  - `config_parse_partition_flags` (function, line 449) `static int config_parse_partition_flags(
                const char *unit,
                const ...`
  - `transfer_decide_if_enabled` (function, line 477) `static bool transfer_decide_if_enabled(Transfer *t, Hashmap *known_features)`
  - `STRV_FOREACH` (function, line 481) `STRV_FOREACH(id, t->requisite_features)`
  - `STRV_FOREACH` (function, line 492) `STRV_FOREACH(id, t->features)`
  - `transfer_read_definition` (function, line 502) `int transfer_read_definition(Transfer *t, const char *path, const char **dirs, Hashmap *known_fea...`
  - `transfer_resolve_paths` (function, line 670) `int transfer_resolve_paths(
                Transfer *t,
                const char *root,
      ...`
  - `transfer_remove_temporary` (function, line 695) `static void transfer_remove_temporary(Transfer *t)`
  - `transfer_instance_vacuum` (function, line 744) `static int transfer_instance_vacuum(
                Transfer *t,
                Instance *insta...`
  - `transfer_vacuum` (function, line 796) `int transfer_vacuum(
                Transfer *t,
                uint64_t space,
               ...`
  - `compile_pattern_fields` (function, line 948) `static void compile_pattern_fields(
                const Transfer *t,
                const Inst...`
  - `callout_context_free` (function, line 993) `static CalloutContext *callout_context_free(CalloutContext *ctx)`
  - `callout_context_new` (function, line 1005) `static int callout_context_new(const Transfer *t, const Instance *i, TransferProgress cb,
       ...`
  - `helper_on_exit` (function, line 1030) `static int helper_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `helper_on_notify` (function, line 1060) `static int helper_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `run_callout` (function, line 1108) `static int run_callout(
                const char *name,
                char *cmdline[],
      ...`
  - `transfer_acquire_instance` (function, line 1261) `int transfer_acquire_instance(Transfer *t, Instance *i, InstanceMetadata *f, TransferProgress cb,...`
  - `transfer_process_partial_and_pending_instance` (function, line 1600) `int transfer_process_partial_and_pending_instance(Transfer *t, Instance *i)`
  - `transfer_install_instance` (function, line 1636) `int transfer_install_instance(
                Transfer *t,
                Instance *i,
        ...`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 388) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_resource_type, resource_type, ResourceType);`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 390) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT(config_parse_resource_path_relto, path_relative_to, PathRelativeTo, PATH_RELATIVE_TO_ROOT);`
  - `rename` (function, line 1593) `* will do via rename(). For partition cases the only step left is to update the partition table, * which is done at the same place. */ log_info("Successfully acquired '%s'.", i->path);`
  - `DEFAULT_FILE_INSTANCES_MAX` (macro, line 47) `#define DEFAULT_FILE_INSTANCES_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/conf-parser.h`, `src/shared/gpt.h`, `src/shared/install-file.h`, `src/shared/notify-recv.h`, `src/shared/parse-helpers.h`, `src/shared/rm-rf.h`, `src/shared/specifier.h`, `src/shared/web-util.h`, `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-pattern.h`, `src/sysupdate/sysupdate-resource.h`, `src/sysupdate/sysupdate-transfer.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate-transfer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transfer` (struct, line 10)
  - `transfer_new` (function, line 62) `Transfer* transfer_new(Context *ctx);`
  - `transfer_free` (function, line 63) `Transfer* transfer_free(Transfer *t);`
  - `transfer_read_definition` (function, line 66) `int transfer_read_definition(Transfer *t, const char *path, const char **dirs, Hashmap *features);`
  - `transfer_resolve_paths` (function, line 68) `int transfer_resolve_paths(Transfer *t, const char *root, const char *node);`
  - `transfer_vacuum` (function, line 70) `int transfer_vacuum(Transfer *t, uint64_t space, const char *extra_protected_version);`
  - `transfer_compute_temporary_paths` (function, line 72) `int transfer_compute_temporary_paths(Transfer *t, Instance *i, InstanceMetadata *f);`
  - `transfer_acquire_instance` (function, line 73) `int transfer_acquire_instance(Transfer *t, Instance *i, InstanceMetadata *f, TransferProgress cb, void *userdata);`
  - `transfer_process_partial_and_pending_instance` (function, line 74) `int transfer_process_partial_and_pending_instance(Transfer *t, Instance *i);`
  - `transfer_install_instance` (function, line 76) `int transfer_install_instance(Transfer *t, Instance *i, const char *root);`
- Depends on: `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-partition.h`, `src/sysupdate/sysupdate-resource.h`
- Imported by: `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-update-set-flags.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_flags_to_color` (function, line 7) `const char* update_set_flags_to_color(UpdateSetFlags flags)`
  - `update_set_flags_to_glyph` (function, line 30) `const char* update_set_flags_to_glyph(UpdateSetFlags flags)`
  - `update_set_flags_to_string` (function, line 50) `const char* update_set_flags_to_string(UpdateSetFlags flags)`
- Depends on: `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/sysupdate/sysupdate-update-set-flags.h`

## src/sysupdate/sysupdate-update-set-flags.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UpdateSetFlags` (enum, line 6)
  - `update_set_flags_to_color` (function, line 17) `const char* update_set_flags_to_color(UpdateSetFlags flags);`
  - `update_set_flags_to_glyph` (function, line 18) `const char* update_set_flags_to_glyph(UpdateSetFlags flags);`
  - `update_set_flags_to_string` (function, line 19) `const char* update_set_flags_to_string(UpdateSetFlags flags);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/sysupdate/sysupdate-update-set-flags.c`, `src/sysupdate/sysupdate-update-set.h`, `src/sysupdate/updatectl.c`

## src/sysupdate/sysupdate-update-set.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_free` (function, line 8) `UpdateSet* update_set_free(UpdateSet *us)`
  - `update_set_cmp` (function, line 18) `int update_set_cmp(UpdateSet *const*a, UpdateSet *const*b)`
- Depends on: `src/basic/string-util.h`, `src/include/musl/stdlib.h`, `src/sysupdate/sysupdate-update-set.h`

## src/sysupdate/sysupdate-update-set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UpdateSet` (struct, line 7)
  - `flags` (type_alias, line 6) `typedef struct UpdateSet { UpdateSetFlags flags;`
  - `update_set_free` (function, line 14) `UpdateSet* update_set_free(UpdateSet *us);`
  - `update_set_cmp` (function, line 15) `int update_set_cmp(UpdateSet *const*a, UpdateSet *const*b);`
- Depends on: `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-update-set-flags.h`
- Imported by: `src/sysupdate/sysupdate-update-set.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reboot_now` (function, line 11) `int reboot_now(void)`
- Depends on: `src/basic/log.h`, `src/basic/login-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemd/sd-bus.h`, `src/sysupdate/sysupdate-util.h`

## src/sysupdate/sysupdate-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reboot_now` (function, line 5) `int reboot_now(void);`
  - `SD_SYSUPDATE_OFFLINE` (macro, line 7) `#define SD_SYSUPDATE_OFFLINE`
  - `SD_SYSUPDATE_FLAGS_ALL` (macro, line 8) `#define SD_SYSUPDATE_FLAGS_ALL`
- Imported by: `src/sysupdate/sysupdate-util.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`

## src/sysupdate/sysupdate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 67)
  - `context_free` (function, line 84) `static Context* context_free(Context *c)`
  - `context_new` (function, line 109) `static Context* context_new(void)`
  - `free_transfers` (function, line 114) `static void free_transfers(Transfer **array, size_t n)`
  - `read_definitions` (function, line 120) `static int read_definitions(
                Context *c,
                const char **dirs,
     ...`
  - `context_read_definitions` (function, line 178) `static int context_read_definitions(Context *c, const char* node, bool requires_enabled_transfers)`
  - `STRV_FOREACH` (function, line 194) `STRV_FOREACH(dir, l)`
  - `context_load_installed_instances` (function, line 264) `static int context_load_installed_instances(Context *c)`
  - `FOREACH_ARRAY` (function, line 271) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 282) `FOREACH_ARRAY(tr, c->disabled_transfers, c->n_disabled_transfers)`
  - `context_load_available_instances` (function, line 296) `static int context_load_available_instances(Context *c)`
  - `FOREACH_ARRAY` (function, line 303) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `context_discover_update_sets_by_flag` (function, line 317) `static int context_discover_update_sets_by_flag(Context *c, UpdateSetFlags flags)`
  - `FOREACH_ARRAY` (function, line 333) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 345) `FOREACH_ARRAY(inst, rr->instances, rr->n_instances)`
  - `FOREACH_ARRAY` (function, line 433) `FOREACH_ARRAY(update_set, c->update_sets, c->n_update_sets)`
  - `context_discover_update_sets` (function, line 517) `static int context_discover_update_sets(Context *c)`
  - `context_show_table` (function, line 540) `static int context_show_table(Context *c)`
  - `FOREACH_ARRAY` (function, line 554) `FOREACH_ARRAY(update_set, c->update_sets, c->n_update_sets)`
  - `context_update_set_by_version` (function, line 578) `static UpdateSet* context_update_set_by_version(Context *c, const char *version)`
  - `context_show_version` (function, line 589) `static int context_show_version(Context *c, const char *version)`
  - `FOREACH_ARRAY` (function, line 643) `FOREACH_ARRAY(transfer, c->transfers, c->n_transfers)`
  - `STRV_FOREACH` (function, line 651) `STRV_FOREACH(changelog, tr->changelog)`
  - `FOREACH_ARRAY` (function, line 669) `FOREACH_ARRAY(inst, us->instances, us->n_instances)`
  - `STRV_FOREACH` (function, line 826) `STRV_FOREACH(url, changelog_urls)`
  - `context_vacuum` (function, line 865) `static int context_vacuum(
                Context *c,
                uint64_t space,
          ...`
  - `FOREACH_ARRAY` (function, line 880) `FOREACH_ARRAY(tr, c->transfers, c->n_transfers)`
  - `FOREACH_ARRAY` (function, line 894) `FOREACH_ARRAY(tr, c->disabled_transfers, c->n_disabled_transfers)`
  - `context_make_offline` (function, line 928) `static int context_make_offline(Context **ret, const char *node, bool requires_enabled_transfers)`
  - `context_make_online` (function, line 953) `static int context_make_online(Context **ret, const char *node)`
  - `context_on_acquire_progress` (function, line 980) `static int context_on_acquire_progress(const Transfer *t, const Instance *inst, unsigned percentage)`
  - `context_acquire` (function, line 1006) `static int context_acquire(
                Context *c,
                const char *version)`
  - `context_process_partial_and_pending` (function, line 1121) `static int context_process_partial_and_pending(
                Context *c,
                const...`
  - `context_install` (function, line 1184) `static int context_install(
                Context *c,
                const char *version,
    ...`
  - `process_image` (function, line 1235) `static int process_image(
                bool ro,
                char **ret_mounted_dir,
      ...`
  - `verb_list` (function, line 1280) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1309) `FOREACH_ARRAY(update_set, context->update_sets, context->n_update_sets)`
  - `FOREACH_ARRAY` (function, line 1323) `FOREACH_ARRAY(tr, context->transfers, context->n_transfers)
                        STRV_FOREACH(...`
  - `verb_features` (function, line 1348) `static int verb_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1381) `FOREACH_ARRAY(tr, context->transfers, context->n_transfers)`
  - `FOREACH_ARRAY` (function, line 1392) `FOREACH_ARRAY(tr, context->disabled_transfers, context->n_disabled_transfers)`
  - `HASHMAP_FOREACH` (function, line 1447) `HASHMAP_FOREACH(f, context->features)`
  - `HASHMAP_FOREACH` (function, line 1464) `HASHMAP_FOREACH(f, context->features)`
  - `verb_check_new` (function, line 1482) `static int verb_check_new(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_vacuum` (function, line 1523) `static int verb_vacuum(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_update_impl` (function, line 1551) `static int verb_update_impl(int argc, char **argv, UpdateActionFlags action_flags)`
  - `verb_update` (function, line 1618) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_acquire` (function, line 1627) `static int verb_acquire(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pending_or_reboot` (function, line 1631) `static int verb_pending_or_reboot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `component_name_valid` (function, line 1684) `static int component_name_valid(const char *c)`
  - `verb_components` (function, line 1705) `static int verb_components(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1728) `FOREACH_ARRAY(i, directories, n_directories)`
  - `help` (function, line 1795) `static int help(void)`
  - `verb_help` (function, line 1847) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 1851) `static int parse_argv(int argc, char *argv[])`
  - `sysupdate_main` (function, line 2019) `static int sysupdate_main(int argc, char *argv[])`
  - `run` (function, line 2038) `static int run(int argc, char *argv[])`
  - `instances` (function, line 355) `* subsequent instances (due to sorting) so let's skip to the * next transfer. */ if (free_and_strdup(&cursor, i->metadata.version) < 0) return log_oom();`
  - `source` (function, line 935) `* checking on the update source (i.e. the Internet) what versions are available */ context = context_new();`
  - `versions` (function, line 960) `* versions (as long as --offline is not specified on the command line). */ r = context_make_offline(&context, node, /* requires_enabled_transfers= */ true);`
- Depends on: `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/shared/dissect-image.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/specifier.h`, `src/shared/verbs.h`, `src/systemd/sd-daemon.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-transfer.h`, `src/sysupdate/sysupdate-update-set.h`, `src/sysupdate/sysupdate-util.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_sync` (variable, line 7) `extern bool arg_sync;`
  - `arg_instances_max` (variable, line 8) `extern uint64_t arg_instances_max;`
  - `arg_root` (variable, line 9) `extern char *arg_root;`
  - `arg_transfer_source` (variable, line 10) `extern char *arg_transfer_source;`
  - `specifier_table` (variable, line 12) `extern const Specifier specifier_table[];`
- Depends on: `src/shared/specifier.h`, `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-feature.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdated.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Manager` (struct, line 49)
  - `Target` (struct, line 87)
  - `Job` (struct, line 116)
  - `TargetClass` (enum, line 68)
  - `JobType` (enum, line 99)
  - `Job` (type_alias, line 110) `typedef struct Job Job;`
  - `job_free` (function, line 165) `static Job *job_free(Job *j)`
  - `job_new` (function, line 191) `static int job_new(JobType type, Target *t, sd_bus_message *msg, JobComplete complete_cb, Job **ret)`
  - `job_requires_busy` (function, line 227) `static bool job_requires_busy(Job *j)`
  - `job_parse_child_output` (function, line 231) `static int job_parse_child_output(int _fd, sd_json_variant **ret)`
  - `job_on_ready` (function, line 258) `static void job_on_ready(Job *j)`
  - `job_on_errno` (function, line 284) `static void job_on_errno(Job *j, const char *buf)`
  - `job_on_progress` (function, line 301) `static void job_on_progress(Job *j, const char *buf)`
  - `job_on_version` (function, line 322) `static void job_on_version(Job *j, const char *version)`
  - `job_on_exit` (function, line 332) `static int job_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `sysupdate_binary_path` (function, line 407) `static inline const char* sysupdate_binary_path(void)`
  - `target_get_argument` (function, line 411) `static int target_get_argument(Target *t, char **ret)`
  - `job_start` (function, line 434) `static int job_start(Job *j)`
  - `job_cancel` (function, line 569) `static int job_cancel(Job *j)`
  - `job_method_cancel` (function, line 583) `static int job_method_cancel(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `job_object_find` (function, line 639) `static int job_object_find(
                sd_bus *bus,
                const char *path,
      ...`
  - `job_node_enumerator` (function, line 673) `static int job_node_enumerator(
                sd_bus *bus,
                const char *path,
  ...`
  - `HASHMAP_FOREACH` (function, line 689) `HASHMAP_FOREACH(j, m->jobs)`
  - `target_free` (function, line 720) `static Target *target_free(Target *t)`
  - `target_new` (function, line 736) `static int target_new(Manager *m, TargetClass class, const char *name, const char *path, Target *...`
  - `sysupdate_run_simple` (function, line 771) `static int sysupdate_run_simple(sd_json_variant **ret, Target *t, ...)`
  - `log_full_errno` (function, line 863) `log_full_errno((lvl), (r), "Invalid JSON response from 'systemd-sysupdate %s': %s", (verb), (msg)...`
  - `target_method_list` (function, line 901) `static int target_method_list(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_describe_finish` (function, line 948) `static int target_method_describe_finish(
                sd_bus_message *msg,
                co...`
  - `target_method_describe` (function, line 967) `static int target_method_describe(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_check_new_finish` (function, line 1023) `static int target_method_check_new_finish(
                sd_bus_message *msg,
                c...`
  - `target_method_check_new` (function, line 1046) `static int target_method_check_new(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_acquire_finished_early` (function, line 1083) `static int target_method_acquire_finished_early(
                sd_bus_message *msg,
           ...`
  - `target_method_acquire_detach` (function, line 1096) `static int target_method_acquire_detach(sd_bus_message *msg, const Job *j)`
  - `target_method_acquire` (function, line 1109) `static int target_method_acquire(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_install_finished_early` (function, line 1167) `static int target_method_install_finished_early(
                sd_bus_message *msg,
           ...`
  - `target_method_install_detach` (function, line 1180) `static int target_method_install_detach(sd_bus_message *msg, const Job *j)`
  - `target_method_install` (function, line 1193) `static int target_method_install(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_vacuum_finish` (function, line 1251) `static int target_method_vacuum_finish(
                sd_bus_message *msg,
                cons...`
  - `target_method_vacuum` (function, line 1281) `static int target_method_vacuum(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_get_version` (function, line 1317) `static int target_method_get_version(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_get_appstream` (function, line 1340) `static int target_get_appstream(Target *t, char ***ret)`
  - `target_method_get_appstream` (function, line 1360) `static int target_method_get_appstream(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_list_features` (function, line 1381) `static int target_method_list_features(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `target_method_describe_feature` (function, line 1420) `static int target_method_describe_feature(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `feature_name_is_valid` (function, line 1455) `static bool feature_name_is_valid(const char *name)`
  - `target_method_set_feature_enabled` (function, line 1468) `static int target_method_set_feature_enabled(sd_bus_message *msg, void *userdata, sd_bus_error *e...`
  - `target_list_components` (function, line 1542) `static int target_list_components(Target *t, char ***ret_components, bool *ret_have_default)`
  - `target_object_find` (function, line 1574) `static int target_object_find(
                sd_bus *bus,
                const char *path,
   ...`
  - `target_bus_path` (function, line 1612) `static char *target_bus_path(Target *t)`
  - `target_node_enumerator` (function, line 1624) `static int target_node_enumerator(
                sd_bus *bus,
                const char *path,...`
  - `HASHMAP_FOREACH` (function, line 1645) `HASHMAP_FOREACH(t, m->targets)`
  - `manager_free` (function, line 1742) `static Manager *manager_free(Manager *m)`
  - `manager_on_notify` (function, line 1758) `static int manager_on_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 1773) `HASHMAP_FOREACH(j, m->jobs)`
  - `manager_new` (function, line 1809) `static int manager_new(Manager **ret)`
  - `manager_enumerate_image_class` (function, line 1859) `static int manager_enumerate_image_class(Manager *m, TargetClass class)`
  - `HASHMAP_FOREACH` (function, line 1868) `HASHMAP_FOREACH(image, images)`
  - `manager_enumerate_components` (function, line 1897) `static int manager_enumerate_components(Manager *m)`
  - `STRV_FOREACH` (function, line 1919) `STRV_FOREACH(component, components)`
  - `manager_enumerate_targets` (function, line 1940) `static int manager_enumerate_targets(Manager *m)`
  - `FOREACH_ARRAY` (function, line 1951) `FOREACH_ARRAY(class, discoverable_classes, ELEMENTSOF(discoverable_classes))`
  - `manager_ensure_targets` (function, line 1965) `static int manager_ensure_targets(Manager *m)`
  - `method_list_targets` (function, line 1974) `static int method_list_targets(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 1994) `HASHMAP_FOREACH(t, m->targets)`
  - `method_list_jobs` (function, line 2016) `static int method_list_jobs(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2032) `HASHMAP_FOREACH(j, m->jobs)`
  - `method_list_appstream` (function, line 2049) `static int method_list_appstream(sd_bus_message *msg, void *userdata, sd_bus_error *error)`
  - `HASHMAP_FOREACH` (function, line 2062) `HASHMAP_FOREACH(t, m->targets)`
  - `manager_add_bus_objects` (function, line 2120) `static int manager_add_bus_objects(Manager *m)`
  - `manager_is_idle` (function, line 2144) `static bool manager_is_idle(void *userdata)`
  - `manager_check_idle` (function, line 2150) `static void manager_check_idle(Manager *m)`
  - `manager_run` (function, line 2160) `static int manager_run(Manager *m)`
  - `run` (function, line 2171) `static int run(int argc, char *argv[])`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 637) `static BUS_DEFINE_PROPERTY_GET_ENUM(job_property_get_type, job_type, JobType);`
  - `candidate` (function, line 1090) `* This happens when there is no candidate (i.e. we're already up-to-date), or * specified update is already acquired. */ return sd_bus_error_setf(error, BUS_ERROR_NO_UPDATE_CANDIDATE, "Job exited succ`
  - `FEATURES_DROPIN_NAME` (macro, line 47) `#define FEATURES_DROPIN_NAME`
  - `log_sysupdate_bad_json_full` (macro, line 862) `#define log_sysupdate_bad_json_full(lvl, r, verb, msg)`
  - `log_sysupdate_bad_json` (macro, line 864) `#define log_sysupdate_bad_json(r, verb, msg)`
  - `log_sysupdate_bad_json_debug` (macro, line 866) `#define log_sysupdate_bad_json_debug(r, verb, msg)`
- Depends on: `src/basic/bus-label.h`, `src/basic/constants.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/bus-get-properties.h`, `src/shared/bus-log-control-api.h`, `src/shared/bus-object.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/discover-image.h`, `src/shared/dropin.h`, `src/shared/main-func.h`, `src/shared/notify-recv.h`, `src/shared/service-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-json.h`, `src/sysupdate/sysupdate-util.h`

## src/sysupdate/updatectl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Version` (struct, line 44)
  - `Operation` (struct, line 60)
  - `DescribeParams` (struct, line 335)
  - `Feature` (struct, line 1361)
  - `v` (type_alias, line 334) `typedef struct DescribeParams { Version v;`
  - `version_done` (function, line 51) `static void version_done(Version *v)`
  - `operation_free` (function, line 80) `static Operation* operation_free(Operation *p)`
  - `operation_new` (function, line 103) `static Operation* operation_new(
                void *userdata,
                sd_bus *bus,
   ...`
  - `ensure_targets` (function, line 127) `static int ensure_targets(sd_bus *bus, char **argv, char ***ret_targets)`
  - `parse_target` (function, line 177) `static int parse_target(
                const char *in,
                char **ret_bus_path,
   ...`
  - `parse_targets` (function, line 217) `static int parse_targets(
                char **targets,
                size_t *ret_n,
        ...`
  - `STRV_FOREACH` (function, line 233) `STRV_FOREACH(id, targets)`
  - `log_bus_error` (function, line 263) `static int log_bus_error(int r, const sd_bus_error *error, const char *target, const char *action)`
  - `list_targets` (function, line 283) `static int list_targets(sd_bus *bus)`
  - `describe_params_done` (function, line 348) `static void describe_params_done(DescribeParams *p)`
  - `parse_describe` (function, line 355) `static int parse_describe(sd_bus_message *reply, Version *ret)`
  - `list_versions_finished` (function, line 411) `static int list_versions_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `list_versions` (function, line 452) `static int list_versions(sd_bus *bus, const char *target_path)`
  - `STRV_FOREACH` (function, line 497) `STRV_FOREACH(version, versions)`
  - `describe` (function, line 528) `static int describe(sd_bus *bus, const char *target_path, const char *version)`
  - `STRV_FOREACH` (function, line 568) `STRV_FOREACH(url, v.changelog)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 585) `JSON_VARIANT_ARRAY_FOREACH(entry, json)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 595) `JSON_VARIANT_OBJECT_FOREACH(key, value, entry)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 603) `JSON_VARIANT_OBJECT_FOREACH(key, value, entry)`
  - `verb_list` (function, line 644) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `check_describe_finished` (function, line 662) `static int check_describe_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `check_finished` (function, line 718) `static int check_finished(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `verb_check` (function, line 755) `static int verb_check(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `update_render_progress` (function, line 822) `static int update_render_progress(sd_event_source *source, void *userdata)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 852) `ORDERED_HASHMAP_FOREACH_KEY(p, target, map)`
  - `update_properties_changed` (function, line 903) `static int update_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_install_started` (function, line 938) `static int update_install_started(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `update_install_finished` (function, line 991) `static int update_install_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_acquire_finished` (function, line 1022) `static int update_acquire_finished(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `update_interrupted` (function, line 1080) `static int update_interrupted(sd_event_source *source, void *userdata)`
  - `update_acquire_started` (function, line 1108) `static int update_acquire_started(sd_bus_message *reply, void *userdata, sd_bus_error *ret_error)`
  - `do_update` (function, line 1189) `static int do_update(sd_bus *bus, char **targets)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 1271) `ORDERED_HASHMAP_FOREACH(p, map)`
  - `verb_update` (function, line 1286) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `do_vacuum` (function, line 1312) `static int do_vacuum(sd_bus *bus, const char *target, const char *path)`
  - `verb_vacuum` (function, line 1339) `static int verb_vacuum(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `feature_done` (function, line 1369) `static void feature_done(Feature *f)`
  - `describe_feature` (function, line 1377) `static int describe_feature(sd_bus *bus, const char *feature, Feature *ret)`
  - `list_features` (function, line 1427) `static int list_features(sd_bus *bus)`
  - `STRV_FOREACH` (function, line 1456) `STRV_FOREACH(feature, features)`
  - `verb_features` (function, line 1483) `static int verb_features(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_enable` (function, line 1532) `static int verb_enable(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1541) `STRV_FOREACH(feature, features)`
  - `help` (function, line 1611) `static int help(void)`
  - `parse_argv` (function, line 1648) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 1721) `static int run(int argc, char *argv[])`
  - `SYSUPDATE_HOST_PATH` (macro, line 41) `#define SYSUPDATE_HOST_PATH`
  - `SYSUPDATE_TARGET_INTERFACE` (macro, line 42) `#define SYSUPDATE_TARGET_INTERFACE`
  - `UPDATE_PROGRESS_FAILED` (macro, line 816) `#define UPDATE_PROGRESS_FAILED`
  - `UPDATE_PROGRESS_ACQUIRED` (macro, line 817) `#define UPDATE_PROGRESS_ACQUIRED`
  - `UPDATE_PROGRESS_DONE` (macro, line 818) `#define UPDATE_PROGRESS_DONE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/sysupdate/sysupdate-update-set-flags.h`, `src/sysupdate/sysupdate-util.h`
