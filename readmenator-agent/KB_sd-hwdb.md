# Subsystem: sd-hwdb

## src/libsystemd/sd-hwdb/hwdb-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_hwdb` (struct, line 12)
  - `trie_header_f` (struct, line 28)
  - `trie_node_f` (struct, line 49)
  - `trie_child_entry_f` (struct, line 60)
  - `trie_value_entry_f` (struct, line 69)
  - `trie_value_entry2_f` (struct, line 75)
  - `HWDB_SIG` (macro, line 9) `#define HWDB_SIG`
  - `HWDB_BIN_PATHS` (macro, line 83) `#define HWDB_BIN_PATHS`
- Depends on: `src/basic/iterator.h`, `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/shared/hwdb-util.c`, `src/test/test-sd-hwdb.c`

## src/libsystemd/sd-hwdb/sd-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `linebuf` (struct, line 23)
  - `linebuf_init` (function, line 28) `static void linebuf_init(struct linebuf *buf)`
  - `linebuf_get` (function, line 33) `static const char *linebuf_get(struct linebuf *buf)`
  - `linebuf_add` (function, line 40) `static bool linebuf_add(struct linebuf *buf, const char *s, size_t len)`
  - `linebuf_add_char` (function, line 48) `static bool linebuf_add_char(struct linebuf *buf, char c)`
  - `linebuf_rem` (function, line 55) `static void linebuf_rem(struct linebuf *buf, size_t count)`
  - `linebuf_rem_char` (function, line 60) `static void linebuf_rem_char(struct linebuf *buf)`
  - `trie_node_child` (function, line 64) `static const struct trie_child_entry_f *trie_node_child(sd_hwdb *hwdb, const struct trie_node_f *...`
  - `trie_node_value` (function, line 72) `static const struct trie_value_entry_f *trie_node_value(sd_hwdb *hwdb, const struct trie_node_f *...`
  - `trie_node_from_off` (function, line 81) `static const struct trie_node_f *trie_node_from_off(sd_hwdb *hwdb, le64_t off)`
  - `trie_string` (function, line 85) `static const char *trie_string(sd_hwdb *hwdb, le64_t off)`
  - `trie_children_cmp_f` (function, line 89) `static int trie_children_cmp_f(const void *v1, const void *v2)`
  - `node_lookup_f` (function, line 96) `static const struct trie_node_f *node_lookup_f(sd_hwdb *hwdb, const struct trie_node_f *node, uin...`
  - `hwdb_add_property` (function, line 108) `static int hwdb_add_property(sd_hwdb *hwdb, const struct trie_value_entry_f *entry)`
  - `trie_fnmatch_f` (function, line 175) `static int trie_fnmatch_f(sd_hwdb *hwdb, const struct trie_node_f *node, size_t p,
              ...`
  - `trie_search_f` (function, line 207) `static int trie_search_f(sd_hwdb *hwdb, const char *search)`
  - `hwdb_new` (function, line 277) `static int hwdb_new(const char *path, sd_hwdb **ret)`
  - `NULSTR_FOREACH` (function, line 297) `NULSTR_FOREACH(p, HWDB_BIN_PATHS)`
  - `sd_hwdb_new_from_path` (function, line 340) `_public_ int sd_hwdb_new_from_path(const char *path, sd_hwdb **ret)`
  - `sd_hwdb_new` (function, line 346) `_public_ int sd_hwdb_new(sd_hwdb **ret)`
  - `hwdb_free` (function, line 350) `static sd_hwdb *hwdb_free(sd_hwdb *hwdb)`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 360) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_hwdb, sd_hwdb, hwdb_free)

static int properties_prepare(...`
  - `sd_hwdb_get` (function, line 372) `_public_ int sd_hwdb_get(sd_hwdb *hwdb, const char *modalias, const char *key, const char **_value)`
  - `sd_hwdb_seek` (function, line 394) `_public_ int sd_hwdb_seek(sd_hwdb *hwdb, const char *modalias)`
  - `sd_hwdb_enumerate` (function, line 411) `_public_ int sd_hwdb_enumerate(sd_hwdb *hwdb, const char **key, const char **value)`
  - `memcpy` (function, line 44) `memcpy(buf->bytes + buf->len, s, len);`
  - `assert` (function, line 57) `assert(buf->len >= count);`
  - `le64toh` (function, line 103) `le64toh(hwdb->head->child_entry_size), trie_children_cmp_f);`
  - `assert_return` (function, line 281) `assert_return(ret, -EINVAL);`
  - `log_debug` (function, line 292) `log_debug("Trying to open \"%s\"...", path);`
  - `safe_fclose` (function, line 356) `safe_fclose(hwdb->f);`
  - `ordered_hashmap_free` (function, line 357) `ordered_hashmap_free(hwdb->properties);`
  - `mfree` (function, line 358) `return mfree(hwdb);`
  - `ordered_hashmap_clear` (function, line 366) `ordered_hashmap_clear(hwdb->properties);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-hwdb/hwdb-internal.h`, `src/systemd/sd-hwdb.h`
