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
  - `HWDB_SIG` (macro, line 10) `#define HWDB_SIG`
  - `HWDB_BIN_PATHS` (macro, line 84) `#define HWDB_BIN_PATHS`
- Depends on: `src/basic/iterator.h`, `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/shared/hwdb-util.c`, `src/test/test-sd-hwdb.c`

## src/libsystemd/sd-hwdb/sd-hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `linebuf` (struct, line 23)
  - `linebuf_init` (function, line 29) `static void linebuf_init(struct linebuf *buf)`
  - `linebuf_get` (function, line 34) `static const char *linebuf_get(struct linebuf *buf)`
  - `linebuf_add` (function, line 41) `static bool linebuf_add(struct linebuf *buf, const char *s, size_t len)`
  - `linebuf_add_char` (function, line 49) `static bool linebuf_add_char(struct linebuf *buf, char c)`
  - `linebuf_rem` (function, line 56) `static void linebuf_rem(struct linebuf *buf, size_t count)`
  - `linebuf_rem_char` (function, line 61) `static void linebuf_rem_char(struct linebuf *buf)`
  - `trie_node_child` (function, line 65) `static const struct trie_child_entry_f *trie_node_child(sd_hwdb *hwdb, const struct trie_node_f *...`
  - `trie_node_value` (function, line 73) `static const struct trie_value_entry_f *trie_node_value(sd_hwdb *hwdb, const struct trie_node_f *...`
  - `trie_node_from_off` (function, line 82) `static const struct trie_node_f *trie_node_from_off(sd_hwdb *hwdb, le64_t off)`
  - `trie_string` (function, line 86) `static const char *trie_string(sd_hwdb *hwdb, le64_t off)`
  - `trie_children_cmp_f` (function, line 90) `static int trie_children_cmp_f(const void *v1, const void *v2)`
  - `node_lookup_f` (function, line 97) `static const struct trie_node_f *node_lookup_f(sd_hwdb *hwdb, const struct trie_node_f *node, uin...`
  - `hwdb_add_property` (function, line 109) `static int hwdb_add_property(sd_hwdb *hwdb, const struct trie_value_entry_f *entry)`
  - `trie_fnmatch_f` (function, line 176) `static int trie_fnmatch_f(sd_hwdb *hwdb, const struct trie_node_f *node, size_t p,
              ...`
  - `trie_search_f` (function, line 208) `static int trie_search_f(sd_hwdb *hwdb, const char *search)`
  - `hwdb_new` (function, line 278) `static int hwdb_new(const char *path, sd_hwdb **ret)`
  - `NULSTR_FOREACH` (function, line 297) `NULSTR_FOREACH(p, HWDB_BIN_PATHS)`
  - `sd_hwdb_new_from_path` (function, line 341) `_public_ int sd_hwdb_new_from_path(const char *path, sd_hwdb **ret)`
  - `sd_hwdb_new` (function, line 347) `_public_ int sd_hwdb_new(sd_hwdb **ret)`
  - `hwdb_free` (function, line 351) `static sd_hwdb *hwdb_free(sd_hwdb *hwdb)`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (function, line 361) `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(sd_hwdb, sd_hwdb, hwdb_free)

static int properties_prepare(...`
  - `sd_hwdb_get` (function, line 373) `_public_ int sd_hwdb_get(sd_hwdb *hwdb, const char *modalias, const char *key, const char **_value)`
  - `sd_hwdb_seek` (function, line 395) `_public_ int sd_hwdb_seek(sd_hwdb *hwdb, const char *modalias)`
  - `sd_hwdb_enumerate` (function, line 412) `_public_ int sd_hwdb_enumerate(sd_hwdb *hwdb, const char **key, const char **value)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-hwdb/hwdb-internal.h`, `src/systemd/sd-hwdb.h`
