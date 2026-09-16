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
  - `free` (function, line 14) `free(i->url);`
  - `mfree` (function, line 16) `return mfree(i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 18) `DEFINE_TRIVIAL_CLEANUP_FUNC(WebCacheItem*, web_cache_item_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 20) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(web_cache_hash_ops, char, string_hash_func, string_compare_func, WebCacheItem, web_cache_item_free);`
  - `assert` (function, line 33) `assert(web_cache);`
  - `TAKE_PTR` (function, line 74) `TAKE_PTR(item);`
  - `WEB_CACHE_ENTRIES_MAX` (macro, line 7) `#define WEB_CACHE_ENTRIES_MAX`
  - `WEB_CACHE_ITEM_SIZE_MAX` (macro, line 9) `#define WEB_CACHE_ITEM_SIZE_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/memory-util.h`, `src/sysupdate/sysupdate-cache.h`

## src/sysupdate/sysupdate-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WebCacheItem` (struct, line 6)
  - `web_cache_add_item` (function, line 15) `int web_cache_add_item(Hashmap **cache, const char *url, bool verified, const void *data, size_t size);`
  - `web_cache_get_item` (function, line 17) `WebCacheItem* web_cache_get_item(Hashmap *cache, const char *url, bool verified);`
- Depends on: `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-cache.c`, `src/sysupdate/sysupdate-resource.c`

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
  - `free` (function, line 15) `free(f->id);`
  - `mfree` (function, line 21) `return mfree(f);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 38) `DEFINE_TRIVIAL_REF_UNREF_FUNC(Feature, feature, feature_free);`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 40) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR(feature_hash_ops, char, string_hash_func, string_compare_func, Feature, feature_unref);`
  - `assert` (function, line 59) `assert(rvalue);`
  - `log_syntax` (function, line 69) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to expand specifiers in %s=, ignoring: %s", lvalue, rvalue);`
  - `free_and_replace` (function, line 79) `return free_and_replace(*s, resolved);`
  - `STRV_MAKE_CONST` (function, line 105) `STRV_MAKE_CONST(path), dirs, strjoina(filename, ".d"), arg_root, /* root_fd= */ -EBADF, "Feature\0", config_item_table_lookup, table, CONFIG_PARSE_WARN, /* userdata= */ NULL, /* stats_by_path= */ NULL`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hash-funcs.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/shared/conf-parser.h`, `src/shared/web-util.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate-feature.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Feature` (struct, line 6)
  - `n_ref` (type_alias, line 5) `typedef struct Feature { unsigned n_ref;`
  - `feature_new` (function, line 17) `Feature *feature_new(void);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 19) `DECLARE_TRIVIAL_REF_UNREF_FUNC(Feature, feature);`
  - `feature_read_definition` (function, line 24) `int feature_read_definition(Feature *f, const char *path, const char *const *conf_file_dirs);`
  - `feature_hash_ops` (variable, line 22) `extern const struct hash_ops feature_hash_ops;`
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
  - `instance_metadata_destroy` (function, line 6) `void instance_metadata_destroy(InstanceMetadata *m)`
  - `instance_new` (function, line 11) `int instance_new(
                Resource *rr,
                const char *path,
               ...`
  - `instance_free` (function, line 51) `Instance *instance_free(Instance *i)`
  - `assert` (function, line 8) `assert(m);`
  - `free` (function, line 9) `free(m->version);`
  - `partition_info_destroy` (function, line 59) `partition_info_destroy(&i->partition_info);`
  - `mfree` (function, line 60) `return mfree(i);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/sysupdate/sysupdate-instance.h`

## src/sysupdate/sysupdate-instance.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstanceMetadata` (struct, line 9)
  - `Instance` (struct, line 40)
  - `instance_metadata_destroy` (function, line 54) `void instance_metadata_destroy(InstanceMetadata *m);`
  - `instance_new` (function, line 56) `int instance_new(Resource *rr, const char *path, const InstanceMetadata *f, Instance **ret);`
  - `instance_free` (function, line 58) `Instance *instance_free(Instance *i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 59) `DEFINE_TRIVIAL_CLEANUP_FUNC(Instance*, instance_free);`
  - `INSTANCE_METADATA_NULL` (macro, line 27) `#define INSTANCE_METADATA_NULL`
- Depends on: `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-partition.h`
- Imported by: `src/sysupdate/sysupdate-instance.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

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
  - `sd_id128_get_app_specific` (function, line 19) `return sd_id128_get_app_specific(type, GPT_SYSUPDATE_PARTIAL_APP_ID, ret);`
  - `assert` (function, line 27) `assert(p);`
  - `assert_se` (function, line 231) `assert_se((fd = fdisk_get_devfd(c)) >= 0);`
  - `FLAGS_SET` (function, line 279) `FLAGS_SET(change, PARTITION_NO_AUTO) && gpt_partition_type_knows_no_auto(type);`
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
  - `partition_info_destroy` (function, line 38) `void partition_info_destroy(PartitionInfo *p);`
  - `partition_info_copy` (function, line 40) `int partition_info_copy(PartitionInfo *dest, const PartitionInfo *src);`
  - `read_partition_info` (function, line 41) `int read_partition_info(struct fdisk_context *c, struct fdisk_table *t, size_t i, PartitionInfo *ret);`
  - `gpt_partition_type_uuid_for_sysupdate_partial` (function, line 43) `int gpt_partition_type_uuid_for_sysupdate_partial(sd_id128_t type, sd_id128_t *ret);`
  - `gpt_partition_type_uuid_for_sysupdate_pending` (function, line 45) `int gpt_partition_type_uuid_for_sysupdate_pending(sd_id128_t type, sd_id128_t *ret);`
  - `find_suitable_partition` (function, line 46) `int find_suitable_partition(const char *device, uint64_t space, sd_id128_t *partition_type, PartitionInfo *ret);`
  - `patch_partition` (function, line 48) `int patch_partition(const char *device, const PartitionInfo *info, PartitionChange change);`
  - `PARTITION_INFO_NULL` (macro, line 31) `#define PARTITION_INFO_NULL`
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
  - `LIST_FIELDS` (function, line 37) `LIST_FIELDS(PatternElement, elements);`
  - `LIST_CLEAR` (function, line 42) `LIST_CLEAR(elements, e, free);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 46) `DEFINE_TRIVIAL_CLEANUP_FUNC(PatternElement*, pattern_element_free_all);`
  - `assert` (function, line 100) `assert(pattern);`
  - `LIST_INSERT_AFTER` (function, line 140) `LIST_INSERT_AFTER(elements, first, last, z);`
  - `assert_se` (function, line 260) `assert_se(n = strchr(p, 0));`
  - `log_debug` (function, line 269) `log_debug("Version string is not valid, refusing: %s", t);`
  - `memcpy` (function, line 417) `memcpy(found.sha256sum, d, l);`
  - `assert_not_reached` (function, line 637) `default: assert_not_reached();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-pattern.h`

## src/sysupdate/sysupdate-pattern.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pattern_match` (function, line 11) `int pattern_match(const char *pattern, const char *s, InstanceMetadata *ret);`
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
  - `assert` (function, line 41) `assert(rr);`
  - `free` (function, line 42) `free(rr->path);`
  - `strv_free` (function, line 44) `strv_free(rr->patterns);`
  - `instance_free` (function, line 47) `instance_free(rr->instances[i]);`
  - `log_error_errno` (function, line 132) `return log_error_errno(errno, "Failed to stat %s/%s: %m", rr->path, de->d_name);`
  - `log_debug_errno` (function, line 214) `log_debug_errno(errno, "Directory %s does not exist, not loading any resources: %m", rr->path);`
  - `log_info` (function, line 343) `log_info("%s Acquiring manifest file %s%s", glyph(GLYPH_DOWNLOAD), suffixed_url, glyph(GLYPH_ELLIPSIS));`
  - `_exit` (function, line 371) `_exit(EXIT_FAILURE);`
  - `TAKE_FD` (function, line 384) `TAKE_FD(pfd[0]);`
  - `files` (function, line 415) `* contents of such files (which might change one day), and only look at the file name. * * Note that if multiple BEST-BEFORE-* files exist in the same listing we'll honour them all, and * fail wheneve`
  - `log_warning_errno` (function, line 439) `log_warning_errno(r, "Found best before marker with an invalid date, ignoring: %s", fn);`
  - `log_warning` (function, line 452) `log_warning("Best before marker indicates out-of-date file list, but told to ignore this, hence ignoring (%s < %s).", FORMAT_TIMESTAMP(best_before), FORMAT_TIMESTAMP(nw));`
  - `log_debug` (function, line 483) `log_debug("Manifest web cache hit for %s.", rr->path);`
  - `memcpy` (function, line 574) `memcpy(instance->metadata.sha256sum, h.iov_base, h.iov_len);`
  - `path_compare` (function, line 620) `return path_compare((*a)->path, (*b)->path);`
  - `assert_not_reached` (function, line 648) `default: assert_not_reached();`
  - `typesafe_qsort` (function, line 654) `typesafe_qsort(rr->instances, rr->n_instances, instance_cmp);`
  - `free_and_replace` (function, line 801) `free_and_replace(rr->path, resolved);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 890) `DEFINE_STRING_TABLE_LOOKUP(resource_type, ResourceType);`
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
  - `RESOURCE_IS_SOURCE` (function, line 18) `static inline bool RESOURCE_IS_SOURCE(ResourceType t)`
  - `RESOURCE_IS_TARGET` (function, line 28) `static inline bool RESOURCE_IS_TARGET(ResourceType t)`
  - `RESOURCE_IS_FILESYSTEM` (function, line 39) `static inline bool RESOURCE_IS_FILESYSTEM(ResourceType t)`
  - `RESOURCE_IS_TAR` (function, line 46) `static inline bool RESOURCE_IS_TAR(ResourceType t)`
  - `RESOURCE_IS_URL` (function, line 52) `static inline bool RESOURCE_IS_URL(ResourceType t)`
  - `IN_SET` (function, line 20) `return IN_SET(t, RESOURCE_URL_FILE, RESOURCE_URL_TAR, RESOURCE_TAR, RESOURCE_REGULAR_FILE, RESOURCE_DIRECTORY, RESOURCE_SUBVOLUME);`
  - `resource_destroy` (function, line 89) `void resource_destroy(Resource *rr);`
  - `resource_load_instances` (function, line 91) `int resource_load_instances(Resource *rr, bool verify, Hashmap **web_cache);`
  - `resource_find_instance` (function, line 93) `Instance* resource_find_instance(Resource *rr, const char *version);`
  - `resource_resolve_path` (function, line 95) `int resource_resolve_path(Resource *rr, const char *root, const char *relative_to_directory, const char *node);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 97) `DECLARE_STRING_TABLE_LOOKUP(resource_type, ResourceType);`
- Depends on: `src/shared/gpt.h`, `src/sysupdate/sysupdate-forward.h`
- Imported by: `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate-transfer.h`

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
  - `free` (function, line 52) `free(t->temporary_partial_path);`
  - `strv_free` (function, line 59) `strv_free(t->protected_versions);`
  - `partition_info_destroy` (function, line 68) `partition_info_destroy(&t->partition_info);`
  - `resource_destroy` (function, line 71) `resource_destroy(&t->source);`
  - `mfree` (function, line 74) `return mfree(t);`
  - `assert` (function, line 125) `assert(rvalue);`
  - `log_syntax` (function, line 130) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to expand specifiers in ProtectVersion=, ignoring: %s", rvalue);`
  - `free_and_replace` (function, line 178) `return free_and_replace(*version, resolved);`
  - `strv_uniq` (function, line 345) `strv_uniq(*patterns);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 387) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_resource_type, resource_type, ResourceType);`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 389) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT(config_parse_resource_path_relto, path_relative_to, PathRelativeTo, PATH_RELATIVE_TO_ROOT);`
  - `STRV_MAKE_CONST` (function, line 548) `STRV_MAKE_CONST(path), dirs, strjoina(filename, ".d"), arg_root, /* root_fd= */ -EBADF, "Transfer\0" "Source\0" "Target\0", config_item_table_lookup, table, CONFIG_PARSE_WARN, /* userdata= */ NULL, /*`
  - `assert_not_reached` (function, line 593) `default: assert_not_reached();`
  - `log_debug_errno` (function, line 713) `log_debug_errno(errno, "Failed to open target directory '%s', ignoring: %m", t->target.path);`
  - `log_warning_errno` (function, line 736) `log_warning_errno(r, "Failed to remove temporary resource instance '%s/%s', ignoring: %m", t->target.path, de->d_name);`
  - `log_debug` (function, line 739) `log_debug("Removed temporary resource instance '%s/%s'.", t->target.path, de->d_name);`
  - `log_info` (function, line 828) `log_info("%s Removing old %s '%s' (%s).", glyph(GLYPH_RECYCLING), instance->is_partial ? "partial" : "pending", instance->path, resource_type_to_string(instance->resource->type));`
  - `instance_free` (function, line 838) `instance_free(instance);`
  - `memmove` (function, line 840) `memmove(t->target.instances + i, t->target.instances + i + 1, (t->target.n_instances - i - 1) * sizeof(Instance*));`
  - `memcpy` (function, line 979) `memcpy(ret->sha256sum, i->metadata.sha256sum, sizeof(ret->sha256sum));`
  - `pidref_done` (function, line 998) `pidref_done(&ctx->pid);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1002) `DEFINE_TRIVIAL_CLEANUP_FUNC(CalloutContext*, callout_context_free);`
  - `log_error_errno` (function, line 1044) `log_error_errno(r, "%s failed with exit status %i: %m", ctx->name, si->si_status);`
  - `log_error` (function, line 1047) `log_error("%s failed with exit status %i.", ctx->name, si->si_status);`
  - `sd_event_exit` (function, line 1056) `return sd_event_exit(sd_event_source_get_event(s), r);`
  - `log_warning` (function, line 1075) `log_warning("Got notification datagram from unexpected peer, ignoring.");`
  - `truncate_nl` (function, line 1081) `truncate_nl(errno_str);`
  - `_exit` (function, line 1157) `_exit(EXIT_FAILURE);`
  - `sd_event_loop` (function, line 1175) `return sd_event_loop(event);`
  - `xsprintf` (function, line 1307) `xsprintf(offset, "%" PRIu64, t->partition_info.start);`
  - `STRV_MAKE` (function, line 1363) `STRV_MAKE( SYSTEMD_IMPORT_PATH, "raw", "--direct", /* just copy/unpack the specified file, don't do anything else */ arg_sync ? "--sync=yes" : "--sync=no", i->path, t->temporary_partial_path), t, i, c`
  - `timespec_store` (function, line 1505) `timespec_store(&ts, f->mtime);`
  - `rename` (function, line 1593) `* will do via rename(). For partition cases the only step left is to update the partition table, * which is done at the same place. */ log_info("Successfully acquired '%s'.", i->path);`
  - `DEFAULT_FILE_INSTANCES_MAX` (macro, line 47) `#define DEFAULT_FILE_INSTANCES_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/conf-parser.h`, `src/shared/gpt.h`, `src/shared/install-file.h`, `src/shared/notify-recv.h`, `src/shared/parse-helpers.h`, `src/shared/rm-rf.h`, `src/shared/specifier.h`, `src/shared/web-util.h`, `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-pattern.h`, `src/sysupdate/sysupdate-resource.h`, `src/sysupdate/sysupdate-transfer.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate-transfer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Transfer` (struct, line 10)
  - `int` (function, line 59) `typedef int (*TransferProgress)(const Transfer *t, const Instance *inst, unsigned percentage);`
  - `transfer_new` (function, line 61) `Transfer* transfer_new(Context *ctx);`
  - `transfer_free` (function, line 63) `Transfer* transfer_free(Transfer *t);`
  - `transfer_read_definition` (function, line 65) `int transfer_read_definition(Transfer *t, const char *path, const char **dirs, Hashmap *features);`
  - `transfer_resolve_paths` (function, line 67) `int transfer_resolve_paths(Transfer *t, const char *root, const char *node);`
  - `transfer_vacuum` (function, line 69) `int transfer_vacuum(Transfer *t, uint64_t space, const char *extra_protected_version);`
  - `transfer_compute_temporary_paths` (function, line 71) `int transfer_compute_temporary_paths(Transfer *t, Instance *i, InstanceMetadata *f);`
  - `transfer_acquire_instance` (function, line 73) `int transfer_acquire_instance(Transfer *t, Instance *i, InstanceMetadata *f, TransferProgress cb, void *userdata);`
  - `transfer_process_partial_and_pending_instance` (function, line 74) `int transfer_process_partial_and_pending_instance(Transfer *t, Instance *i);`
  - `transfer_install_instance` (function, line 75) `int transfer_install_instance(Transfer *t, Instance *i, const char *root);`
- Depends on: `src/systemd/sd-id128.h`, `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-partition.h`, `src/sysupdate/sysupdate-resource.h`
- Imported by: `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-update-set-flags.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_flags_to_color` (function, line 6) `const char* update_set_flags_to_color(UpdateSetFlags flags)`
  - `update_set_flags_to_glyph` (function, line 29) `const char* update_set_flags_to_glyph(UpdateSetFlags flags)`
  - `update_set_flags_to_string` (function, line 49) `const char* update_set_flags_to_string(UpdateSetFlags flags)`
  - `assert_not_reached` (function, line 110) `assert_not_reached();`
- Depends on: `src/basic/ansi-color.h`, `src/basic/glyph-util.h`, `src/sysupdate/sysupdate-update-set-flags.h`

## src/sysupdate/sysupdate-update-set-flags.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UpdateSetFlags` (enum, line 6)
  - `update_set_flags_to_color` (function, line 16) `const char* update_set_flags_to_color(UpdateSetFlags flags);`
  - `update_set_flags_to_glyph` (function, line 18) `const char* update_set_flags_to_glyph(UpdateSetFlags flags);`
  - `update_set_flags_to_string` (function, line 19) `const char* update_set_flags_to_string(UpdateSetFlags flags);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/sysupdate/sysupdate-update-set-flags.c`, `src/sysupdate/sysupdate-update-set.h`, `src/sysupdate/updatectl.c`

## src/sysupdate/sysupdate-update-set.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `update_set_free` (function, line 7) `UpdateSet* update_set_free(UpdateSet *us)`
  - `update_set_cmp` (function, line 17) `int update_set_cmp(UpdateSet *const*a, UpdateSet *const*b)`
  - `free` (function, line 11) `free(us->version);`
  - `mfree` (function, line 14) `return mfree(us);`
  - `assert` (function, line 19) `assert(a);`
- Depends on: `src/basic/string-util.h`, `src/include/musl/stdlib.h`, `src/sysupdate/sysupdate-update-set.h`

## src/sysupdate/sysupdate-update-set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UpdateSet` (struct, line 7)
  - `flags` (type_alias, line 6) `typedef struct UpdateSet { UpdateSetFlags flags;`
  - `update_set_free` (function, line 13) `UpdateSet* update_set_free(UpdateSet *us);`
  - `update_set_cmp` (function, line 15) `int update_set_cmp(UpdateSet *const*a, UpdateSet *const*b);`
- Depends on: `src/sysupdate/sysupdate-forward.h`, `src/sysupdate/sysupdate-update-set-flags.h`
- Imported by: `src/sysupdate/sysupdate-update-set.c`, `src/sysupdate/sysupdate.c`

## src/sysupdate/sysupdate-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reboot_now` (function, line 10) `int reboot_now(void)`
- Depends on: `src/basic/log.h`, `src/basic/login-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/systemd/sd-bus.h`, `src/sysupdate/sysupdate-util.h`

## src/sysupdate/sysupdate-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `reboot_now` (function, line 4) `int reboot_now(void);`
  - `SD_SYSUPDATE_OFFLINE` (macro, line 6) `#define SD_SYSUPDATE_OFFLINE`
  - `SD_SYSUPDATE_FLAGS_ALL` (macro, line 8) `#define SD_SYSUPDATE_FLAGS_ALL`
- Imported by: `src/sysupdate/sysupdate-util.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`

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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 53) `STATIC_DESTRUCTOR_REGISTER(arg_definitions, freep);`
  - `free` (function, line 90) `free(c->transfers);`
  - `hashmap_free` (function, line 95) `hashmap_free(c->features);`
  - `mfree` (function, line 103) `return mfree(c);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 106) `DEFINE_TRIVIAL_CLEANUP_FUNC(Context*, context_free);`
  - `new0` (function, line 111) `return new0(Context, 1);`
  - `CLEANUP_ARRAY` (function, line 130) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `assert` (function, line 134) `assert(c);`
  - `TAKE_PTR` (function, line 168) `TAKE_PTR(t);`
  - `log_error_errno` (function, line 256) `return log_error_errno(SYNTHETIC_ERRNO(ENOENT), "No transfer definitions found.");`
  - `log_info` (function, line 268) `log_info("Discovering installed instances%s", glyph(GLYPH_ELLIPSIS));`
  - `instances` (function, line 355) `* subsequent instances (due to sorting) so let's skip to the * next transfer. */ if (free_and_strdup(&cursor, i->metadata.version) < 0) return log_oom();`
  - `typesafe_qsort` (function, line 535) `typesafe_qsort(c->update_sets, c->n_update_sets, update_set_cmp);`
  - `table_print_with_pager` (function, line 574) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `table_set_ersatz_string` (function, line 635) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `printf` (function, line 811) `printf("%s%s%s Version: %s\n" " State: %s%s%s\n" "Installed: %s%s%s%s%s%s%s\n" "Available: %s%s\n" "Protected: %s%s%s\n" " Obsolete: %s%s%s\n", strempty(update_set_flags_to_color(us->flags)), update_s`
  - `SD_JSON_BUILD_PAIR_BOOLEAN` (function, line 844) `SD_JSON_BUILD_PAIR_BOOLEAN("newest", FLAGS_SET(us->flags, UPDATE_NEWEST)), SD_JSON_BUILD_PAIR_BOOLEAN("available", FLAGS_SET(us->flags, UPDATE_AVAILABLE)), SD_JSON_BUILD_PAIR_BOOLEAN("installed", FLAG`
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 915) `SD_JSON_BUILD_PAIR_INTEGER("removed", count), SD_JSON_BUILD_PAIR_UNSIGNED("disabledTransfers", disabled_count));`
  - `source` (function, line 935) `* checking on the update source (i.e. the Internet) what versions are available */ context = context_new();`
  - `versions` (function, line 960) `* versions (as long as --offline is not specified on the command line). */ r = context_make_offline(&context, node, /* requires_enabled_transfers= */ true);`
  - `log_debug` (function, line 995) `log_debug("Transfer %zu/%zu is %u%% complete (%u%% overall).", i+1, n, percentage, overall);`
  - `sd_notifyf` (function, line 997) `return sd_notifyf(/* unset_environment= */ false, "X_SYSUPDATE_PROGRESS=%u\n" "X_SYSUPDATE_TRANSFERS_LEFT=%zu\n" "X_SYSUPDATE_TRANSFERS_DONE=%zu\n" "STATUS=Updating to '%s' (%u%% complete).", overall,`
  - `SD_JSON_BUILD_PAIR_STRV` (function, line 1335) `SD_JSON_BUILD_PAIR_STRV("all", versions), SD_JSON_BUILD_PAIR_STRV("appstreamUrls", appstream_urls));`
  - `puts` (function, line 1503) `puts(context->candidate->version);`
  - `log_notice` (function, line 1602) `log_notice("Newly installed version is newer than booted version, rebooting.");`
  - `reboot_now` (function, line 1603) `return reboot_now();`
  - `log_warning` (function, line 1674) `else log_warning("Newest installed version '%s' is older than booted version '%s'.", context->newest_installed->version, booted_version);`
  - `filename_is_valid` (function, line 1701) `return filename_is_valid(j);`
  - `strv_sort` (function, line 1764) `strv_sort(z);`
  - `version` (function, line 1899) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 2001) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 2034) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 2040) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 2049) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/shared/dissect-image.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/specifier.h`, `src/shared/verbs.h`, `src/systemd/sd-daemon.h`, `src/sysupdate/sysupdate-feature.h`, `src/sysupdate/sysupdate-instance.h`, `src/sysupdate/sysupdate-transfer.h`, `src/sysupdate/sysupdate-update-set.h`, `src/sysupdate/sysupdate-util.h`, `src/sysupdate/sysupdate.h`

## src/sysupdate/sysupdate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `arg_sync` (variable, line 6) `extern bool arg_sync;`
  - `arg_instances_max` (variable, line 8) `extern uint64_t arg_instances_max;`
  - `arg_root` (variable, line 9) `extern char *arg_root;`
  - `arg_transfer_source` (variable, line 10) `extern char *arg_transfer_source;`
  - `specifier_table` (variable, line 11) `extern const Specifier specifier_table[];`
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
  - `int` (function, line 112) `typedef int (*JobReady)(sd_bus_message *msg, const Job *job);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 150) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(target_class, TargetClass);`
  - `free` (function, line 171) `free(j->object_path);`
  - `sd_json_variant_unref` (function, line 175) `sd_json_variant_unref(j->json);`
  - `sd_bus_message_unref` (function, line 177) `sd_bus_message_unref(j->dbus_msg);`
  - `sd_event_source_disable_unref` (function, line 179) `sd_event_source_disable_unref(j->child);`
  - `safe_close` (function, line 181) `safe_close(j->stdout_fd);`
  - `mfree` (function, line 182) `return mfree(j);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 185) `DEFINE_TRIVIAL_CLEANUP_FUNC(Job*, job_free);`
  - `assert` (function, line 194) `assert(t);`
  - `IN_SET` (function, line 228) `return IN_SET(j->type, JOB_ACQUIRE, JOB_INSTALL, JOB_VACUUM);`
  - `log_warning` (function, line 245) `log_warning("No output from child job, ignoring");`
  - `log_debug` (function, line 271) `log_debug("Got READY=1 from job %" PRIu64", detaching.", j->id);`
  - `log_warning_errno` (function, line 292) `log_warning_errno(r, "Got invalid errno value from job %" PRIu64 ", ignoring: %m", j->id);`
  - `log_debug_errno` (function, line 297) `log_debug_errno(r, "Got errno from job %" PRIu64 ": %i (%m)", j->id, r);`
  - `sd_bus_error_setf` (function, line 350) `sd_bus_error_setf(&error, SD_BUS_ERROR_FAILED, "Job terminated abnormally with signal %s.", signal_to_string(si->si_status));`
  - `sd_bus_reply_method_error` (function, line 386) `sd_bus_reply_method_error(j->dbus_msg, &error);`
  - `sd_bus_reply_method_errno` (function, line 394) `sd_bus_reply_method_errno(j->dbus_msg, r, &error);`
  - `assert_not_reached` (function, line 424) `else assert_not_reached();`
  - `log_error_errno` (function, line 471) `log_error_errno(errno, "setenv() failed: %m");`
  - `_exit` (function, line 472) `_exit(EXIT_FAILURE);`
  - `log_oom` (function, line 484) `log_oom();`
  - `log_info` (function, line 548) `log_info("Started job %" PRIu64 " with worker PID " PID_FMT, j->id, pid.pid);`
  - `pidref_done` (function, line 559) `pidref_done(&pid);`
  - `sd_bus_reply_method_return` (function, line 633) `return sd_bus_reply_method_return(msg, NULL);`
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (function, line 636) `static BUS_DEFINE_PROPERTY_GET_ENUM(job_property_get_type, job_type, JobType);`
  - `va_start` (function, line 817) `va_start(ap, t);`
  - `va_end` (function, line 824) `va_end(ap);`
  - `sd_bus_message_send` (function, line 897) `return sd_bus_message_send(reply);`
  - `TAKE_PTR` (function, line 943) `TAKE_PTR(j);`
  - `candidate` (function, line 1090) `* This happens when there is no candidate (i.e. we're already up-to-date), or * specified update is already acquired. */ return sd_bus_error_setf(error, BUS_ERROR_NO_UPDATE_CANDIDATE, "Job exited succ`
  - `yes_no` (function, line 1534) `yes_no(enabled));`
  - `strjoin` (function, line 1620) `return strjoin("/org/freedesktop/sysupdate1/target/", e);`
  - `hashmap_free` (function, line 1745) `hashmap_free(m->targets);`
  - `sd_event_unref` (function, line 1751) `sd_event_unref(m->event);`
  - `target_class_to_string` (function, line 2002) `target_class_to_string(t->class), t->name, bus_path);`
  - `job_type_to_string` (function, line 2035) `job_type_to_string(j->type), j->progress_percent, j->object_path);`
  - `hashmap_isempty` (function, line 2146) `return hashmap_isempty(m->jobs);`
  - `hashmap_clear` (function, line 2155) `hashmap_clear(m->targets);`
  - `bus_event_loop_with_idle` (function, line 2162) `return bus_event_loop_with_idle(m->event, m->bus, "org.freedesktop.sysupdate1", DEFAULT_EXIT_USEC, manager_is_idle, m);`
  - `log_setup` (function, line 2174) `log_setup();`
  - `BUS_IMPLEMENTATIONS` (function, line 2179) `BUS_IMPLEMENTATIONS(&manager_object, &log_control_object), /* runtime_scope= */ NULL, argc, argv);`
  - `umask` (function, line 2185) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2202) `DEFINE_MAIN_FUNCTION(run);`
  - `FEATURES_DROPIN_NAME` (macro, line 46) `#define FEATURES_DROPIN_NAME`
  - `log_sysupdate_bad_json_full` (macro, line 861) `#define log_sysupdate_bad_json_full(lvl, r, verb, msg)`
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
  - `assert` (function, line 52) `assert(v);`
  - `free` (function, line 90) `free(p->job_path);`
  - `sd_event_source_disable_unref` (function, line 93) `sd_event_source_disable_unref(p->job_interrupt_source);`
  - `sd_bus_slot_unref` (function, line 95) `sd_bus_slot_unref(p->job_properties_slot);`
  - `mfree` (function, line 97) `return mfree(p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 100) `DEFINE_TRIVIAL_CLEANUP_FUNC(Operation*, operation_free);`
  - `TAKE_PTR` (function, line 124) `return TAKE_PTR(o);`
  - `log_error_errno` (function, line 274) `return log_error_errno(r, "Invalid target");`
  - `table_print_with_pager` (function, line 331) `return table_print_with_pager(table, SD_JSON_FORMAT_OFF, arg_pager_flags, arg_legend);`
  - `sd_json_variant_unref` (function, line 352) `sd_json_variant_unref(p->contents_json);`
  - `SET_FLAG` (function, line 393) `SET_FLAG(p.v.flags, UPDATE_NEWEST, p.newest);`
  - `_cleanup_` (function, line 412) `_cleanup_(operation_freep) Operation *op = ASSERT_PTR(userdata);`
  - `printf` (function, line 557) `printf("%s%s%s Version: %s\n" " State: %s%s%s\n", color, update_set_flags_to_glyph(v.flags), ansi_normal(), v.version, color, update_set_flags_to_string(v.flags), ansi_normal());`
  - `assert_se` (function, line 611) `assert_se(data = sd_json_variant_string(value));`
  - `assert_not_reached` (function, line 624) `assert_not_reached();`
  - `glyph` (function, line 703) `glyph(GLYPH_ARROW_RIGHT), " ", v.version, strempty(lnk));`
  - `log_info` (function, line 809) `log_info("No updates available.");`
  - `fputs` (function, line 844) `fputs("\n", stderr);`
  - `fprintf` (function, line 845) `fprintf(stderr, "\e[%zuF", n+1);`
  - `clear_progress_bar_unbuffered` (function, line 856) `clear_progress_bar_unbuffered(target);`
  - `draw_progress_bar_unbuffered` (function, line 876) `draw_progress_bar_unbuffered(target, progress);`
  - `bus_log_parse_error_debug` (function, line 918) `bus_log_parse_error_debug(r);`
  - `UINT64_C` (function, line 1407) `UINT64_C(0));`
  - `version` (function, line 1681) `case ARG_VERSION: return version();`
  - `setlocale` (function, line 1735) `setlocale(LC_ALL, "");`
  - `log_setup` (function, line 1737) `log_setup();`
  - `dispatch_verb` (function, line 1753) `return dispatch_verb(argc, argv, verbs, bus);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 1756) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `SYSUPDATE_HOST_PATH` (macro, line 40) `#define SYSUPDATE_HOST_PATH`
  - `SYSUPDATE_TARGET_INTERFACE` (macro, line 42) `#define SYSUPDATE_TARGET_INTERFACE`
  - `UPDATE_PROGRESS_FAILED` (macro, line 815) `#define UPDATE_PROGRESS_FAILED`
  - `UPDATE_PROGRESS_ACQUIRED` (macro, line 817) `#define UPDATE_PROGRESS_ACQUIRED`
  - `UPDATE_PROGRESS_DONE` (macro, line 818) `#define UPDATE_PROGRESS_DONE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`, `src/sysupdate/sysupdate-update-set-flags.h`, `src/sysupdate/sysupdate-util.h`
