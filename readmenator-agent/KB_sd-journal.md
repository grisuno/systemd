# Subsystem: sd-journal

## src/libsystemd/sd-journal/audit-type.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/libsystemd/sd-journal/audit-type.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `audit_type_name_alloca` (macro, line 13) `#define audit_type_name_alloca(type)`
- Depends on: `src/basic/alloc-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/journal/journald-audit.c`, `src/libsystemd/sd-journal/test-audit-type.c`

## src/libsystemd/sd-journal/catalog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CatalogHeader` (struct, line 39)
  - `CatalogItem` (struct, line 48)
  - `signature` (type_alias, line 38) `typedef struct CatalogHeader { uint8_t signature[8];`
  - `id` (type_alias, line 47) `typedef struct CatalogItem { sd_id128_t id;`
  - `catalog_hash_func` (function, line 55) `static void catalog_hash_func(const CatalogItem *i, struct siphash *state)`
  - `catalog_compare_func` (function, line 63) `static int catalog_compare_func(const CatalogItem *a, const CatalogItem *b)`
  - `next_header` (function, line 83) `static bool next_header(const char **s)`
  - `skip_header` (function, line 103) `static const char* skip_header(const char *s)`
  - `combine_entries` (function, line 111) `static char* combine_entries(const char *one, const char *two)`
  - `finish_item` (function, line 156) `static int finish_item(
                OrderedHashmap **h,
                sd_id128_t id,
      ...`
  - `catalog_file_lang` (function, line 212) `int catalog_file_lang(const char *filename, char **ret)`
  - `catalog_entry_lang` (function, line 235) `static int catalog_entry_lang(
                const char *filename,
                unsigned lin...`
  - `catalog_import_file` (function, line 264) `int catalog_import_file(OrderedHashmap **h, int fd, const char *path)`
  - `write_catalog` (function, line 391) `static int64_t write_catalog(
                const char *database,
                const struct ...`
  - `catalog_update` (function, line 443) `int catalog_update(const char *database, const char *root, const char* const *dirs)`
  - `FOREACH_ARRAY` (function, line 463) `FOREACH_ARRAY(i, files, n_files)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 490) `ORDERED_HASHMAP_FOREACH_KEY(payload, i, h)`
  - `open_mmap` (function, line 517) `static int open_mmap(const char *database, int *ret_fd, struct stat *ret_st, void **ret_map)`
  - `find_id` (function, line 555) `static const char* find_id(const void *p, sd_id128_t id)`
  - `catalog_get` (function, line 611) `int catalog_get(const char *database, sd_id128_t id, char **ret_text)`
  - `find_header` (function, line 634) `static char* find_header(const char *s, const char *header)`
  - `dump_catalog_entry` (function, line 653) `static void dump_catalog_entry(FILE *f, sd_id128_t id, const char *s, bool oneline)`
  - `catalog_list` (function, line 673) `int catalog_list(FILE *f, const char *database, bool oneline)`
  - `catalog_list_items` (function, line 708) `int catalog_list_items(FILE *f, const char *database, bool oneline, char **items)`
  - `STRV_FOREACH` (function, line 713) `STRV_FOREACH(item, items)`
  - `CATALOG_SIGNATURE` (macro, line 37) `#define CATALOG_SIGNATURE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mkdir.h`, `src/basic/siphash24.h`, `src/basic/sort-util.h`, `src/basic/sparse-endian.h`, `src/basic/strbuf.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/catalog.h`, `src/systemd/sd-id128.h`

## src/libsystemd/sd-journal/catalog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `catalog_import_file` (function, line 6) `int catalog_import_file(OrderedHashmap **h, int fd, const char *path);`
  - `catalog_update` (function, line 7) `int catalog_update(const char *database, const char *root, const char* const *dirs);`
  - `catalog_get` (function, line 8) `int catalog_get(const char *database, sd_id128_t id, char **ret_text);`
  - `catalog_list` (function, line 9) `int catalog_list(FILE *f, const char *database, bool oneline);`
  - `catalog_list_items` (function, line 10) `int catalog_list_items(FILE *f, const char *database, bool oneline, char **items);`
  - `catalog_file_lang` (function, line 11) `int catalog_file_lang(const char *filename, char **ret);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/fuzz/fuzz-catalog.c`, `src/journal/journalctl-catalog.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-catalog.c`

## src/libsystemd/sd-journal/fsprg.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mpi_export` (function, line 36) `static void mpi_export(void *buf, size_t buflen, gcry_mpi_t x)`
  - `mpi_import` (function, line 48) `static gcry_mpi_t mpi_import(const void *buf, size_t buflen)`
  - `uint64_export` (function, line 60) `static void uint64_export(void *buf, size_t buflen, uint64_t x)`
  - `uint64_import` (function, line 72) `static uint64_t uint64_import(const void *buf, size_t buflen)`
  - `det_randomize` (function, line 86) `static void det_randomize(void *buf, size_t buflen, const void *seed, size_t seedlen, uint32_t idx)`
  - `genprime3mod4` (function, line 119) `static gcry_mpi_t genprime3mod4(int bits, const void *seed, size_t seedlen, uint32_t idx)`
  - `gensquare` (function, line 139) `static gcry_mpi_t gensquare(gcry_mpi_t n, const void *seed, size_t seedlen, uint32_t idx, unsigne...`
  - `twopowmodphi` (function, line 153) `static gcry_mpi_t twopowmodphi(uint64_t m, gcry_mpi_t p)`
  - `CRT_decompose` (function, line 181) `static void CRT_decompose(gcry_mpi_t *xp, gcry_mpi_t *xq, gcry_mpi_t x, gcry_mpi_t p, gcry_mpi_t q)`
  - `CRT_compose` (function, line 189) `static void CRT_compose(gcry_mpi_t *x, gcry_mpi_t xp, gcry_mpi_t xq, gcry_mpi_t p, gcry_mpi_t q)`
  - `FSPRG_mskinbytes` (function, line 208) `size_t FSPRG_mskinbytes(unsigned _secpar)`
  - `FSPRG_mpkinbytes` (function, line 213) `size_t FSPRG_mpkinbytes(unsigned _secpar)`
  - `FSPRG_stateinbytes` (function, line 218) `size_t FSPRG_stateinbytes(unsigned _secpar)`
  - `store_secpar` (function, line 224) `static void store_secpar(void *buf, uint16_t secpar)`
  - `read_secpar` (function, line 230) `static uint16_t read_secpar(const void *buf)`
  - `FSPRG_GenMK` (function, line 239) `int FSPRG_GenMK(void *msk, void *mpk, const void *seed, size_t seedlen, unsigned _secpar)`
  - `FSPRG_GenState0` (function, line 288) `int FSPRG_GenState0(void *state, const void *mpk, const void *seed, size_t seedlen)`
  - `FSPRG_Evolve` (function, line 315) `int FSPRG_Evolve(void *state)`
  - `FSPRG_GetEpoch` (function, line 346) `uint64_t FSPRG_GetEpoch(const void *state)`
  - `FSPRG_Seek` (function, line 356) `int FSPRG_Seek(void *state, uint64_t epoch, const void *msk, const void *seed, size_t seedlen)`
  - `FSPRG_GetKey` (function, line 405) `int FSPRG_GetKey(const void *state, void *key, size_t keylen, uint32_t idx)`
  - `ISVALID_SECPAR` (macro, line 21) `#define ISVALID_SECPAR(secpar)`
  - `VALIDATE_SECPAR` (macro, line 22) `#define VALIDATE_SECPAR(secpar)`
  - `RND_HASH` (macro, line 24) `#define RND_HASH`
  - `RND_GEN_P` (macro, line 25) `#define RND_GEN_P`
  - `RND_GEN_Q` (macro, line 26) `#define RND_GEN_Q`
  - `RND_GEN_X` (macro, line 27) `#define RND_GEN_X`
- Depends on: `src/basic/gcrypt-util.h`, `src/basic/memory-util.h`, `src/include/musl/string.h`, `src/libsystemd/sd-journal/fsprg.h`

## src/libsystemd/sd-journal/fsprg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FSPRG_GenMK` (function, line 24) `int FSPRG_GenMK(void *msk, void *mpk, const void *seed, size_t seedlen, unsigned secpar);`
  - `FSPRG_GenState0` (function, line 30) `int FSPRG_GenState0(void *state, const void *mpk, const void *seed, size_t seedlen);`
  - `FSPRG_Evolve` (function, line 32) `int FSPRG_Evolve(void *state);`
  - `FSPRG_Seek` (function, line 37) `int FSPRG_Seek(void *state, uint64_t epoch, const void *msk, const void *seed, size_t seedlen);`
  - `FSPRG_GetKey` (function, line 39) `int FSPRG_GetKey(const void *state, void *key, size_t keylen, uint32_t idx);`
  - `_const_` (variable, line 13) `extern "C" { #endif #define FSPRG_RECOMMENDED_SECPAR 1536 #define FSPRG_RECOMMENDED_SEEDLEN (96/8) size_t FSPRG_mskinbytes(unsigned secpar) _const_;`
  - `FSPRG_RECOMMENDED_SECPAR` (macro, line 16) `#define FSPRG_RECOMMENDED_SECPAR`
  - `FSPRG_RECOMMENDED_SEEDLEN` (macro, line 17) `#define FSPRG_RECOMMENDED_SEEDLEN`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/libsystemd/sd-journal/fsprg.c`, `src/libsystemd/sd-journal/journal-authenticate.c`

## src/libsystemd/sd-journal/generate-audit_type-list.sh
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/libsystemd/sd-journal/journal-authenticate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fssheader_free` (function, line 20) `static void* fssheader_free(FSSHeader *p)`
  - `journal_file_tag_seqnum` (function, line 32) `static uint64_t journal_file_tag_seqnum(JournalFile *f)`
  - `journal_file_append_tag` (function, line 44) `int journal_file_append_tag(JournalFile *f)`
  - `journal_file_hmac_start` (function, line 90) `int journal_file_hmac_start(JournalFile *f)`
  - `journal_file_get_epoch` (function, line 125) `static int journal_file_get_epoch(JournalFile *f, uint64_t realtime, uint64_t *epoch)`
  - `journal_file_fsprg_need_evolve` (function, line 146) `static int journal_file_fsprg_need_evolve(JournalFile *f, uint64_t realtime)`
  - `journal_file_fsprg_evolve` (function, line 166) `int journal_file_fsprg_evolve(JournalFile *f, uint64_t realtime)`
  - `journal_file_fsprg_seek` (function, line 202) `int journal_file_fsprg_seek(JournalFile *f, uint64_t goal)`
  - `journal_file_maybe_append_tag` (function, line 241) `int journal_file_maybe_append_tag(JournalFile *f, uint64_t realtime)`
  - `journal_file_hmac_put_object` (function, line 267) `int journal_file_hmac_put_object(JournalFile *f, ObjectType type, Object *o, uint64_t p)`
  - `journal_file_hmac_put_header` (function, line 329) `int journal_file_hmac_put_header(JournalFile *f)`
  - `journal_file_fss_load` (function, line 360) `int journal_file_fss_load(JournalFile *f)`
  - `journal_file_hmac_setup` (function, line 438) `int journal_file_hmac_setup(JournalFile *f)`
  - `journal_file_append_first_tag` (function, line 460) `int journal_file_append_first_tag(JournalFile *f)`
  - `journal_file_parse_verification_key` (function, line 498) `int journal_file_parse_verification_key(JournalFile *f, const char *key)`
  - `journal_file_next_evolve_usec` (function, line 549) `bool journal_file_next_evolve_usec(JournalFile *f, usec_t *u)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/gcrypt-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/fsprg.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`

## src/libsystemd/sd-journal/journal-authenticate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_file_append_tag` (function, line 7) `int journal_file_append_tag(JournalFile *f);`
  - `journal_file_maybe_append_tag` (function, line 8) `int journal_file_maybe_append_tag(JournalFile *f, uint64_t realtime);`
  - `journal_file_append_first_tag` (function, line 9) `int journal_file_append_first_tag(JournalFile *f);`
  - `journal_file_hmac_setup` (function, line 11) `int journal_file_hmac_setup(JournalFile *f);`
  - `journal_file_hmac_start` (function, line 12) `int journal_file_hmac_start(JournalFile *f);`
  - `journal_file_hmac_put_header` (function, line 13) `int journal_file_hmac_put_header(JournalFile *f);`
  - `journal_file_hmac_put_object` (function, line 14) `int journal_file_hmac_put_object(JournalFile *f, ObjectType type, Object *o, uint64_t p);`
  - `journal_file_fss_load` (function, line 16) `int journal_file_fss_load(JournalFile *f);`
  - `journal_file_parse_verification_key` (function, line 17) `int journal_file_parse_verification_key(JournalFile *f, const char *key);`
  - `journal_file_fsprg_evolve` (function, line 19) `int journal_file_fsprg_evolve(JournalFile *f, uint64_t realtime);`
  - `journal_file_fsprg_seek` (function, line 20) `int journal_file_fsprg_seek(JournalFile *f, uint64_t goal);`
  - `journal_file_next_evolve_usec` (function, line 22) `bool journal_file_next_evolve_usec(JournalFile *f, usec_t *u);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal/journald-manager.c`, `src/journal/journald.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/shared/journal-file-util.c`

## src/libsystemd/sd-journal/journal-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ObjectHeader` (struct, line 53)
  - `HashItem` (struct, line 121)
  - `HashTableObject` (struct, line 126)
  - `EntryArrayObject` (struct, line 131)
  - `TagObject` (struct, line 142)
  - `FSSHeader` (struct, line 251)
  - `ObjectType` (enum, line 32)
  - `Object` (union, line 149)
  - `Header` (type_alias, line 14) `typedef struct Header Header;`
  - `ObjectHeader` (type_alias, line 16) `typedef struct ObjectHeader ObjectHeader;`
  - `DataObject` (type_alias, line 19) `typedef struct DataObject DataObject;`
  - `FieldObject` (type_alias, line 21) `typedef struct FieldObject FieldObject;`
  - `EntryObject` (type_alias, line 22) `typedef struct EntryObject EntryObject;`
  - `HashTableObject` (type_alias, line 23) `typedef struct HashTableObject HashTableObject;`
  - `EntryArrayObject` (type_alias, line 24) `typedef struct EntryArrayObject EntryArrayObject;`
  - `TagObject` (type_alias, line 25) `typedef struct TagObject TagObject;`
  - `HashItem` (type_alias, line 26) `typedef struct HashItem HashItem;`
  - `FSSHeader` (type_alias, line 28) `typedef struct FSSHeader FSSHeader;`
  - `DataObject__contents` (macro, line 62) `#define DataObject__contents`
  - `FieldObject__contents` (macro, line 86) `#define FieldObject__contents`
  - `EntryObject__contents` (macro, line 98) `#define EntryObject__contents`
  - `TAG_LENGTH` (macro, line 140) `#define TAG_LENGTH`
  - `HEADER_SIGNATURE` (macro, line 199) `#define HEADER_SIGNATURE`
  - `struct_Header__contents` (macro, line 202) `#define struct_Header__contents`
  - `FSS_HEADER_SIGNATURE` (macro, line 248) `#define FSS_HEADER_SIGNATURE`
- Depends on: `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/libsystemd/sd-journal/sd-journal.c`

## src/libsystemd/sd-journal/journal-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ChainCacheItem` (struct, line 2662)
  - `first` (type_alias, line 2661) `typedef struct ChainCacheItem { uint64_t first;`
  - `mmap_prot_from_open_flags` (function, line 103) `static int mmap_prot_from_open_flags(int flags)`
  - `journal_file_tail_end_by_pread` (function, line 116) `int journal_file_tail_end_by_pread(JournalFile *f, uint64_t *ret_offset)`
  - `journal_file_tail_end_by_mmap` (function, line 154) `int journal_file_tail_end_by_mmap(JournalFile *f, uint64_t *ret_offset)`
  - `journal_file_set_offline_thread_join` (function, line 191) `int journal_file_set_offline_thread_join(JournalFile *f)`
  - `journal_file_set_online` (function, line 215) `static int journal_file_set_online(JournalFile *f)`
  - `journal_file_close` (function, line 289) `JournalFile* journal_file_close(JournalFile *f)`
  - `keyed_hash_requested` (function, line 325) `static bool keyed_hash_requested(void)`
  - `compact_mode_requested` (function, line 342) `static bool compact_mode_requested(void)`
  - `getenv_compression` (function, line 360) `static Compression getenv_compression(void)`
  - `compression_requested` (function, line 388) `static Compression compression_requested(void)`
  - `journal_file_init_header` (function, line 401) `static int journal_file_init_header(
                JournalFile *f,
                JournalFileF...`
  - `journal_file_refresh_header` (function, line 455) `static int journal_file_refresh_header(JournalFile *f)`
  - `warn_wrong_flags` (function, line 473) `static bool warn_wrong_flags(const JournalFile *f, bool compatible)`
  - `offset_is_valid` (function, line 524) `static bool offset_is_valid(uint64_t offset, uint64_t header_size, uint64_t tail_object_offset)`
  - `hash_table_is_valid` (function, line 536) `static bool hash_table_is_valid(uint64_t offset, uint64_t size, uint64_t header_size, uint64_t ar...`
  - `journal_file_verify_header` (function, line 552) `static int journal_file_verify_header(JournalFile *f)`
  - `journal_file_fstat` (function, line 729) `int journal_file_fstat(JournalFile *f)`
  - `journal_file_allocate` (function, line 753) `static int journal_file_allocate(JournalFile *f, uint64_t offset, uint64_t size)`
  - `journal_file_move_to` (function, line 831) `static int journal_file_move_to(
                JournalFile *f,
                ObjectType type,...`
  - `minimum_header_size` (function, line 870) `static uint64_t minimum_header_size(JournalFile *f, Object *o)`
  - `check_object_header` (function, line 894) `static int check_object_header(JournalFile *f, Object *o, ObjectType type, uint64_t offset)`
  - `journal_file_move_to_object` (function, line 1088) `int journal_file_move_to_object(JournalFile *f, ObjectType type, uint64_t offset, Object **ret)`
  - `journal_file_pin_object` (function, line 1138) `int journal_file_pin_object(JournalFile *f, Object *o)`
  - `journal_file_read_object_header` (function, line 1148) `int journal_file_read_object_header(JournalFile *f, ObjectType type, uint64_t offset, Object *ret)`
  - `inc_seqnum` (function, line 1197) `static uint64_t inc_seqnum(uint64_t seqnum)`
  - `journal_file_entry_seqnum` (function, line 1204) `static uint64_t journal_file_entry_seqnum(
                JournalFile *f,
                uint64...`
  - `journal_file_append_object` (function, line 1230) `int journal_file_append_object(
                JournalFile *f,
                ObjectType type,
...`
  - `journal_file_setup_data_hash_table` (function, line 1279) `static int journal_file_setup_data_hash_table(JournalFile *f)`
  - `journal_file_setup_field_hash_table` (function, line 1312) `static int journal_file_setup_field_hash_table(JournalFile *f)`
  - `journal_file_map_data_hash_table` (function, line 1341) `int journal_file_map_data_hash_table(JournalFile *f)`
  - `journal_file_map_field_hash_table` (function, line 1367) `int journal_file_map_field_hash_table(JournalFile *f)`
  - `journal_file_link_field` (function, line 1393) `static int journal_file_link_field(
                JournalFile *f,
                Object *o,
  ...`
  - `journal_file_link_data` (function, line 1438) `static int journal_file_link_data(
                JournalFile *f,
                Object *o,
   ...`
  - `get_next_hash_offset` (function, line 1489) `static int get_next_hash_offset(
                JournalFile *f,
                uint64_t *p,
   ...`
  - `journal_file_find_field_object_with_hash` (function, line 1520) `int journal_file_find_field_object_with_hash(
                JournalFile *f,
                con...`
  - `journal_file_hash_data` (function, line 1585) `uint64_t journal_file_hash_data(
                JournalFile *f,
                const void *data...`
  - `journal_file_find_field_object` (function, line 1603) `int journal_file_find_field_object(
                JournalFile *f,
                const void *f...`
  - `journal_file_find_data_object_with_hash` (function, line 1621) `int journal_file_find_data_object_with_hash(
                JournalFile *f,
                cons...`
  - `journal_file_find_data_object` (function, line 1693) `int journal_file_find_data_object(
                JournalFile *f,
                const void *da...`
  - `journal_field_valid` (function, line 1710) `bool journal_field_valid(const char *p, size_t l, bool allow_protected)`
  - `journal_file_append_field` (function, line 1748) `static int journal_file_append_field(
                JournalFile *f,
                const void ...`
  - `maybe_compress_payload` (function, line 1808) `static int maybe_compress_payload(
                JournalFile *f,
                uint8_t *dst,
...`
  - `journal_file_append_data` (function, line 1844) `static int journal_file_append_data(
                JournalFile *f,
                const void *...`
  - `maybe_decompress_payload` (function, line 1929) `static int maybe_decompress_payload(
                JournalFile *f,
                uint8_t *pay...`
  - `journal_file_data_payload` (function, line 1999) `int journal_file_data_payload(
                JournalFile *f,
                Object *o,
       ...`
  - `journal_file_entry_n_items` (function, line 2036) `uint64_t journal_file_entry_n_items(JournalFile *f, Object *o)`
  - `journal_file_entry_array_n_items` (function, line 2052) `uint64_t journal_file_entry_array_n_items(JournalFile *f, Object *o)`
  - `journal_file_hash_table_n_items` (function, line 2068) `uint64_t journal_file_hash_table_n_items(Object *o)`
  - `write_entry_array_item` (function, line 2083) `static void write_entry_array_item(JournalFile *f, Object *o, uint64_t i, uint64_t p)`
  - `link_entry_into_array` (function, line 2094) `static int link_entry_into_array(
                JournalFile *f,
                le64_t *first,
...`
  - `link_entry_into_array_plus_one` (function, line 2180) `static int link_entry_into_array_plus_one(
                JournalFile *f,
                le64_t...`
  - `journal_file_link_entry_item` (function, line 2216) `static int journal_file_link_entry_item(JournalFile *f, uint64_t offset, uint64_t p)`
  - `journal_file_link_entry` (function, line 2236) `static int journal_file_link_entry(
                JournalFile *f,
                const Object ...`
  - `write_entry_item` (function, line 2293) `static void write_entry_item(JournalFile *f, Object *o, uint64_t i, const EntryItem *item)`
  - `journal_file_append_entry_internal` (function, line 2307) `static int journal_file_append_entry_internal(
                JournalFile *f,
                co...`
  - `journal_file_post_change` (function, line 2414) `void journal_file_post_change(JournalFile *f)`
  - `post_change_thunk` (function, line 2431) `static int post_change_thunk(sd_event_source *timer, uint64_t usec, void *userdata)`
  - `schedule_post_change` (function, line 2439) `static void schedule_post_change(JournalFile *f)`
  - `journal_file_enable_post_change_timer` (function, line 2480) `int journal_file_enable_post_change_timer(JournalFile *f, sd_event *e, usec_t t)`
  - `entry_item_cmp` (function, line 2508) `static int entry_item_cmp(const EntryItem *a, const EntryItem *b)`
  - `remove_duplicate_entry_items` (function, line 2512) `static size_t remove_duplicate_entry_items(EntryItem items[], size_t n)`
  - `journal_file_append_entry` (function, line 2527) `int journal_file_append_entry(
                JournalFile *f,
                const dual_timesta...`
  - `chain_cache_put` (function, line 2671) `static void chain_cache_put(
                JournalFile *f,
                ChainCacheItem *ci,
...`
  - `bump_array_index` (function, line 2712) `static int bump_array_index(uint64_t *i, direction_t direction, uint64_t n)`
  - `bump_entry_array` (function, line 2732) `static int bump_entry_array(
                JournalFile *f,
                Object *o,       /* ...`
  - `generic_array_get` (function, line 2780) `static int generic_array_get(
                JournalFile *f,
                uint64_t first,    ...`
  - `generic_array_bisect_step` (function, line 2913) `static int generic_array_bisect_step(
                JournalFile *f,
                Object *arr...`
  - `generic_array_bisect` (function, line 3000) `static int generic_array_bisect(
                JournalFile *f,
                uint64_t first, ...`
  - `generic_array_bisect_for_data` (function, line 3236) `static int generic_array_bisect_for_data(
                JournalFile *f,
                Object ...`
  - `test_object_offset` (function, line 3321) `static int test_object_offset(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_offset` (function, line 3335) `int journal_file_move_to_entry_by_offset(
                JournalFile *f,
                uint64_...`
  - `test_object_seqnum` (function, line 3355) `static int test_object_seqnum(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_seqnum` (function, line 3375) `int journal_file_move_to_entry_by_seqnum(
                JournalFile *f,
                uint64_...`
  - `test_object_realtime` (function, line 3395) `static int test_object_realtime(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_realtime` (function, line 3415) `int journal_file_move_to_entry_by_realtime(
                JournalFile *f,
                uint6...`
  - `test_object_monotonic` (function, line 3435) `static int test_object_monotonic(JournalFile *f, uint64_t p, uint64_t needle)`
  - `find_data_object_by_boot_id` (function, line 3455) `static int find_data_object_by_boot_id(
                JournalFile *f,
                sd_id128_...`
  - `journal_file_move_to_entry_by_monotonic` (function, line 3469) `int journal_file_move_to_entry_by_monotonic(
                JournalFile *f,
                sd_i...`
  - `journal_file_reset_location` (function, line 3495) `void journal_file_reset_location(JournalFile *f)`
  - `journal_file_save_location` (function, line 3511) `void journal_file_save_location(JournalFile *f, Object *o, uint64_t offset)`
  - `check_properly_ordered` (function, line 3524) `static bool check_properly_ordered(uint64_t new_offset, uint64_t old_offset, direction_t direction)`
  - `journal_file_next_entry` (function, line 3536) `int journal_file_next_entry(
                JournalFile *f,
                uint64_t p,
        ...`
  - `journal_file_move_to_entry_for_data` (function, line 3607) `int journal_file_move_to_entry_for_data(
                JournalFile *f,
                Object *...`
  - `journal_file_move_to_entry_by_offset_for_data` (function, line 3674) `int journal_file_move_to_entry_by_offset_for_data(
                JournalFile *f,
              ...`
  - `journal_file_move_to_entry_by_monotonic_for_data` (function, line 3696) `int journal_file_move_to_entry_by_monotonic_for_data(
                JournalFile *f,
           ...`
  - `journal_file_move_to_entry_by_seqnum_for_data` (function, line 3769) `int journal_file_move_to_entry_by_seqnum_for_data(
                JournalFile *f,
              ...`
  - `journal_file_move_to_entry_by_realtime_for_data` (function, line 3792) `int journal_file_move_to_entry_by_realtime_for_data(
                JournalFile *f,
            ...`
  - `journal_file_dump` (function, line 3814) `void journal_file_dump(JournalFile *f)`
  - `journal_file_print_header` (function, line 3882) `void journal_file_print_header(JournalFile *f)`
  - `journal_file_warn_btrfs` (function, line 3974) `static int journal_file_warn_btrfs(JournalFile *f)`
  - `journal_default_metrics` (function, line 4011) `static void journal_default_metrics(JournalMetrics *m, int fd, bool compact)`
  - `journal_file_open` (function, line 4092) `int journal_file_open(
                int fd,
                const char *fname,
               ...`
  - `journal_file_parse_uid_from_filename` (function, line 4324) `int journal_file_parse_uid_from_filename(const char *path, uid_t *ret_uid)`
  - `journal_file_archive` (function, line 4359) `int journal_file_archive(JournalFile *f, char **ret_previous_path)`
  - `journal_file_dispose` (function, line 4405) `int journal_file_dispose(int dir_fd, const char *fname)`
  - `journal_file_copy_entry` (function, line 4430) `int journal_file_copy_entry(
                JournalFile *from,
                JournalFile *to,
...`
  - `journal_reset_metrics` (function, line 4530) `void journal_reset_metrics(JournalMetrics *m)`
  - `journal_metrics_equal` (function, line 4545) `bool journal_metrics_equal(const JournalMetrics *x, const JournalMetrics *y)`
  - `journal_file_get_cutoff_realtime_usec` (function, line 4558) `int journal_file_get_cutoff_realtime_usec(JournalFile *f, usec_t *ret_from, usec_t *ret_to)`
  - `journal_file_get_cutoff_monotonic_usec` (function, line 4580) `int journal_file_get_cutoff_monotonic_usec(JournalFile *f, sd_id128_t boot_id, usec_t *ret_from, ...`
  - `journal_file_rotate_suggested` (function, line 4620) `bool journal_file_rotate_suggested(JournalFile *f, usec_t max_file_usec, int log_level)`
  - `journal_file_writable` (function, line 4714) `bool journal_file_writable(const JournalFile *f)`
  - `enforced` (function, line 2335) `* files can be written where the ordering is not strictly enforced (in which case bisection * will yield *a* result, but not the *only* result, when searching for points in * time). Strict ordering mo`
  - `mmap` (function, line 2421) `* accesses done via mmap(). After each access we hence * trigger IN_MODIFY by truncating the journal file to its * current size which triggers IN_MODIFY. */ __atomic_thread_fence(__ATOMIC_SEQ_CST);`
  - `identical` (function, line 2614) `* are completely identical (they include the XOR hash after all). For classic Jenkins-hash * files things are easier, we can just take the value from the stored record directly. */ if (JOURNAL_HEADER_`
  - `features` (function, line 3984) `* expense of data integrity features (which shouldn't be too * bad, given that we do our own checksumming). */ r = fd_is_fs_type(f->fd, BTRFS_SUPER_MAGIC);`
  - `DEFAULT_DATA_HASH_TABLE_SIZE` (macro, line 48) `#define DEFAULT_DATA_HASH_TABLE_SIZE`
  - `DEFAULT_FIELD_HASH_TABLE_SIZE` (macro, line 49) `#define DEFAULT_FIELD_HASH_TABLE_SIZE`
  - `DEFAULT_COMPRESS_THRESHOLD` (macro, line 51) `#define DEFAULT_COMPRESS_THRESHOLD`
  - `MIN_COMPRESS_THRESHOLD` (macro, line 52) `#define MIN_COMPRESS_THRESHOLD`
  - `JOURNAL_FILE_SIZE_MIN` (macro, line 55) `#define JOURNAL_FILE_SIZE_MIN`
  - `JOURNAL_COMPACT_SIZE_MAX` (macro, line 56) `#define JOURNAL_COMPACT_SIZE_MAX`
  - `MAX_USE_LOWER` (macro, line 59) `#define MAX_USE_LOWER`
  - `MAX_USE_UPPER` (macro, line 60) `#define MAX_USE_UPPER`
  - `MIN_USE_LOW` (macro, line 64) `#define MIN_USE_LOW`
  - `MIN_USE_HIGH` (macro, line 65) `#define MIN_USE_HIGH`
  - `MAX_SIZE_UPPER` (macro, line 68) `#define MAX_SIZE_UPPER`
  - `KEEP_FREE_UPPER` (macro, line 71) `#define KEEP_FREE_UPPER`
  - `DEFAULT_KEEP_FREE` (macro, line 74) `#define DEFAULT_KEEP_FREE`
  - `DEFAULT_N_MAX_FILES` (macro, line 77) `#define DEFAULT_N_MAX_FILES`
  - `HEADER_SIZE_MIN` (macro, line 80) `#define HEADER_SIZE_MIN`
  - `CHAIN_CACHE_MAX` (macro, line 83) `#define CHAIN_CACHE_MAX`
  - `FILE_SIZE_INCREASE` (macro, line 86) `#define FILE_SIZE_INCREASE`
  - `LAST_STAT_REFRESH_USEC` (macro, line 89) `#define LAST_STAT_REFRESH_USEC`
  - `HASH_CHAIN_DEPTH_MAX` (macro, line 92) `#define HASH_CHAIN_DEPTH_MAX`
  - `FORMAT_TIMESTAMP_SAFE` (macro, line 3880) `#define FORMAT_TIMESTAMP_SAFE(t)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chattr-util.h`, `src/basic/compress.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/gcrypt-util.h`, `src/basic/hashmap.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/basic/xattr-util.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/lookup3.h`, `src/systemd/sd-event.h`

## src/libsystemd/sd-journal/journal-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalMetrics` (struct, line 14)
  - `JournalFile` (struct, line 54)
  - `EntryItem` (struct, line 133)
  - `direction` (enum, line 24)
  - `LocationType` (enum, line 30)
  - `OfflineState` (enum, line 44)
  - `JournalFileFlags` (enum, line 126)
  - `max_size` (type_alias, line 13) `typedef struct JournalMetrics { /* For all these: UINT64_MAX means "pick automatically", and 0 means "no limit enforced" */ uint64_t max_size;`
  - `fd` (type_alias, line 53) `typedef struct JournalFile { int fd;`
  - `VALID_REALTIME` (function, line 164) `static inline bool VALID_REALTIME(uint64_t u)`
  - `VALID_MONOTONIC` (function, line 169) `static inline bool VALID_MONOTONIC(uint64_t u)`
  - `VALID_EPOCH` (function, line 174) `static inline bool VALID_EPOCH(uint64_t u)`
  - `journal_file_entry_item_object_offset` (function, line 213) `static inline uint64_t journal_file_entry_item_object_offset(JournalFile *f, Object *o, size_t i)`
  - `journal_file_entry_item_size` (function, line 220) `static inline size_t journal_file_entry_item_size(JournalFile *f)`
  - `journal_file_data_payload_offset` (function, line 238) `static inline size_t journal_file_data_payload_offset(JournalFile *f)`
  - `journal_file_data_payload_field` (function, line 244) `static inline uint8_t* journal_file_data_payload_field(JournalFile *f, Object *o)`
  - `journal_file_entry_array_item` (function, line 250) `static inline uint64_t journal_file_entry_array_item(JournalFile *f, Object *o, size_t i)`
  - `journal_file_entry_array_item_size` (function, line 257) `static inline size_t journal_file_entry_array_item_size(JournalFile *f)`
  - `JOURNAL_FILE_COMPRESSION` (function, line 322) `static inline Compression JOURNAL_FILE_COMPRESSION(JournalFile *f)`
  - `COMPRESSION_FROM_OBJECT` (function, line 340) `static inline Compression COMPRESSION_FROM_OBJECT(const Object *o)`
  - `COMPRESSION_TO_OBJECT_FLAG` (function, line 357) `static inline uint8_t COMPRESSION_TO_OBJECT_FLAG(Compression c)`
  - `COMPRESSION_TO_HEADER_INCOMPATIBLE_FLAG` (function, line 370) `static inline uint32_t COMPRESSION_TO_HEADER_INCOMPATIBLE_FLAG(Compression c)`
  - `journal_file_open` (function, line 140) `int journal_file_open( int fd, const char *fname, int open_flags, JournalFileFlags file_flags, mode_t mode, uint64_t compress_threshold_bytes, JournalMetrics *metrics, MMapCache *mmap_cache, JournalFi`
  - `journal_file_set_offline_thread_join` (function, line 152) `int journal_file_set_offline_thread_join(JournalFile *f);`
  - `journal_file_close` (function, line 153) `JournalFile* journal_file_close(JournalFile *f);`
  - `journal_file_fstat` (function, line 154) `int journal_file_fstat(JournalFile *f);`
  - `journal_file_pin_object` (function, line 207) `int journal_file_pin_object(JournalFile *f, Object *o);`
  - `journal_file_read_object_header` (function, line 208) `int journal_file_read_object_header(JournalFile *f, ObjectType type, uint64_t offset, Object *ret);`
  - `journal_file_tail_end_by_pread` (function, line 210) `int journal_file_tail_end_by_pread(JournalFile *f, uint64_t *ret_offset);`
  - `journal_file_tail_end_by_mmap` (function, line 211) `int journal_file_tail_end_by_mmap(JournalFile *f, uint64_t *ret_offset);`
  - `journal_file_data_payload` (function, line 228) `int journal_file_data_payload( JournalFile *f, Object *o, uint64_t offset, const char *field, size_t field_length, size_t data_threshold, void **ret_data, size_t *ret_size);`
  - `journal_file_append_object` (function, line 264) `int journal_file_append_object(JournalFile *f, ObjectType type, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_append_entry` (function, line 265) `int journal_file_append_entry( JournalFile *f, const dual_timestamp *ts, const sd_id128_t *boot_id, const struct iovec iovec[], size_t n_iovec, uint64_t *seqnum, sd_id128_t *seqnum_id, Object **ret_ob`
  - `journal_file_find_data_object` (function, line 276) `int journal_file_find_data_object(JournalFile *f, const void *data, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_data_object_with_hash` (function, line 277) `int journal_file_find_data_object_with_hash(JournalFile *f, const void *data, uint64_t size, uint64_t hash, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_field_object` (function, line 279) `int journal_file_find_field_object(JournalFile *f, const void *field, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_field_object_with_hash` (function, line 280) `int journal_file_find_field_object_with_hash(JournalFile *f, const void *field, uint64_t size, uint64_t hash, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_reset_location` (function, line 282) `void journal_file_reset_location(JournalFile *f);`
  - `journal_file_save_location` (function, line 283) `void journal_file_save_location(JournalFile *f, Object *o, uint64_t offset);`
  - `journal_file_next_entry` (function, line 284) `int journal_file_next_entry(JournalFile *f, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_offset` (function, line 286) `int journal_file_move_to_entry_by_offset(JournalFile *f, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_seqnum` (function, line 287) `int journal_file_move_to_entry_by_seqnum(JournalFile *f, uint64_t seqnum, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_realtime` (function, line 288) `int journal_file_move_to_entry_by_realtime(JournalFile *f, uint64_t realtime, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_monotonic` (function, line 289) `int journal_file_move_to_entry_by_monotonic(JournalFile *f, sd_id128_t boot_id, uint64_t monotonic, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_for_data` (function, line 291) `int journal_file_move_to_entry_for_data(JournalFile *f, Object *d, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_offset_for_data` (function, line 293) `int journal_file_move_to_entry_by_offset_for_data(JournalFile *f, Object *d, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_seqnum_for_data` (function, line 294) `int journal_file_move_to_entry_by_seqnum_for_data(JournalFile *f, Object *d, uint64_t seqnum, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_realtime_for_data` (function, line 295) `int journal_file_move_to_entry_by_realtime_for_data(JournalFile *f, Object *d, uint64_t realtime, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_monotonic_for_data` (function, line 296) `int journal_file_move_to_entry_by_monotonic_for_data(JournalFile *f, Object *d, sd_id128_t boot_id, uint64_t monotonic, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_copy_entry` (function, line 298) `int journal_file_copy_entry(JournalFile *from, JournalFile *to, Object *o, uint64_t p, uint64_t *seqnum, sd_id128_t *seqnum_id);`
  - `journal_file_dump` (function, line 300) `void journal_file_dump(JournalFile *f);`
  - `journal_file_print_header` (function, line 301) `void journal_file_print_header(JournalFile *f);`
  - `journal_file_archive` (function, line 303) `int journal_file_archive(JournalFile *f, char **ret_previous_path);`
  - `journal_file_parse_uid_from_filename` (function, line 304) `int journal_file_parse_uid_from_filename(const char *path, uid_t *uid);`
  - `journal_file_dispose` (function, line 306) `int journal_file_dispose(int dir_fd, const char *fname);`
  - `journal_file_post_change` (function, line 308) `void journal_file_post_change(JournalFile *f);`
  - `journal_file_enable_post_change_timer` (function, line 309) `int journal_file_enable_post_change_timer(JournalFile *f, sd_event *e, usec_t t);`
  - `journal_reset_metrics` (function, line 311) `void journal_reset_metrics(JournalMetrics *m);`
  - `journal_metrics_equal` (function, line 312) `bool journal_metrics_equal(const JournalMetrics *x, const JournalMetrics *y);`
  - `journal_file_get_cutoff_realtime_usec` (function, line 314) `int journal_file_get_cutoff_realtime_usec(JournalFile *f, usec_t *ret_from, usec_t *ret_to);`
  - `journal_file_get_cutoff_monotonic_usec` (function, line 315) `int journal_file_get_cutoff_monotonic_usec(JournalFile *f, sd_id128_t boot, usec_t *ret_from, usec_t *ret_to);`
  - `journal_file_rotate_suggested` (function, line 317) `bool journal_file_rotate_suggested(JournalFile *f, usec_t max_file_usec, int log_level);`
  - `journal_file_map_data_hash_table` (function, line 319) `int journal_file_map_data_hash_table(JournalFile *f);`
  - `journal_file_map_field_hash_table` (function, line 320) `int journal_file_map_field_hash_table(JournalFile *f);`
  - `journal_file_hash_data` (function, line 334) `uint64_t journal_file_hash_data(JournalFile *f, const void *data, size_t sz);`
  - `journal_field_valid` (function, line 336) `bool journal_field_valid(const char *p, size_t l, bool allow_protected);`
  - `journal_file_hash_ops_by_path` (variable, line 138) `extern const struct hash_ops journal_file_hash_ops_by_path;`
  - `ALIGN64` (macro, line 157) `#define ALIGN64(x)`
  - `VALID64` (macro, line 158) `#define VALID64(x)`
  - `OFSfmt` (macro, line 162) `#define OFSfmt`
  - `JOURNAL_HEADER_CONTAINS` (macro, line 179) `#define JOURNAL_HEADER_CONTAINS(h, field)`
  - `JOURNAL_HEADER_SEALED` (macro, line 182) `#define JOURNAL_HEADER_SEALED(h)`
  - `JOURNAL_HEADER_SEALED_CONTINUOUS` (macro, line 185) `#define JOURNAL_HEADER_SEALED_CONTINUOUS(h)`
  - `JOURNAL_HEADER_TAIL_ENTRY_BOOT_ID` (macro, line 188) `#define JOURNAL_HEADER_TAIL_ENTRY_BOOT_ID(h)`
  - `JOURNAL_HEADER_COMPRESSED_XZ` (macro, line 191) `#define JOURNAL_HEADER_COMPRESSED_XZ(h)`
  - `JOURNAL_HEADER_COMPRESSED_LZ4` (macro, line 194) `#define JOURNAL_HEADER_COMPRESSED_LZ4(h)`
  - `JOURNAL_HEADER_COMPRESSED_ZSTD` (macro, line 197) `#define JOURNAL_HEADER_COMPRESSED_ZSTD(h)`
  - `JOURNAL_HEADER_KEYED_HASH` (macro, line 200) `#define JOURNAL_HEADER_KEYED_HASH(h)`
  - `JOURNAL_HEADER_COMPACT` (macro, line 203) `#define JOURNAL_HEADER_COMPACT(h)`
- Depends on: `src/basic/compress.h`, `src/basic/gcrypt-util.h`, `src/basic/sparse-endian.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/mmap-cache.h`
- Imported by: `src/core/dbus-execute.c`, `src/core/load-fragment.c`, `src/journal-remote/journal-remote-write.h`, `src/journal/journald-config.h`, `src/journal/journald-manager.h`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/journal-verify.h`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-dump.c`, `src/libsystemd/sd-journal/test-journal-file.c`, `src/shared/journal-file-util.h`, `src/shared/journal-importer.c`, `src/systemctl/systemctl-show.c`

## src/libsystemd/sd-journal/journal-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Match` (struct, line 23)
  - `Location` (struct, line 37)
  - `Directory` (struct, line 56)
  - `NewestByBootId` (struct, line 64)
  - `sd_journal` (struct, line 69)
  - `MatchType` (enum, line 17)
  - `Match` (type_alias, line 12) `typedef struct Match Match;`
  - `Location` (type_alias, line 14) `typedef struct Location Location;`
  - `Directory` (type_alias, line 15) `typedef struct Directory Directory;`
  - `type` (type_alias, line 22) `typedef struct Match { MatchType type;`
  - `type` (type_alias, line 36) `typedef struct Location { LocationType type;`
  - `boot_id` (type_alias, line 63) `typedef struct NewestByBootId { sd_id128_t boot_id;`
  - `toplevel_fd` (type_alias, line 68) `typedef struct sd_journal { int toplevel_fd;`
  - `JOURNAL_ERRNO_IS_UNAVAILABLE_FIELD` (function, line 143) `static inline bool JOURNAL_ERRNO_IS_UNAVAILABLE_FIELD(int r)`
  - `journal_make_match_string` (function, line 131) `char* journal_make_match_string(sd_journal *j);`
  - `journal_print_header` (function, line 132) `void journal_print_header(sd_journal *j);`
  - `journal_get_directories` (function, line 133) `int journal_get_directories(sd_journal *j, char ***ret);`
  - `journal_add_match_pair` (function, line 135) `int journal_add_match_pair(sd_journal *j, const char *field, const char *value);`
  - `journal_add_matchf` (function, line 136) `int journal_add_matchf(sd_journal *j, const char *format, ...) _printf_(2, 3);`
  - `JOURNAL_FILES_MAX` (macro, line 9) `#define JOURNAL_FILES_MAX`
  - `JOURNAL_LOG_RATELIMIT` (macro, line 11) `#define JOURNAL_LOG_RATELIMIT`
  - `JOURNAL_FOREACH_DATA_RETVAL` (macro, line 138) `#define JOURNAL_FOREACH_DATA_RETVAL(j, data, l, retval)`
- Depends on: `src/basic/list.h`, `src/basic/time-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/coredump/coredumpctl.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-audit.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-journal/test-journal-match.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/network/networkctl-journal.c`, `src/shared/journal-file-util.c`, `src/shared/journal-util.c`, `src/shared/logs-show.c`

## src/libsystemd/sd-journal/journal-send.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_fd` (function, line 44) `static int journal_fd(void)`
  - `journal_fd_nonblock` (function, line 66) `int journal_fd_nonblock(bool nonblock)`
  - `close_journal_fd` (function, line 76) `void close_journal_fd(void)`
  - `sd_journal_print` (function, line 94) `_public_ int sd_journal_print(int priority, const char *format, ...)`
  - `sd_journal_printv` (function, line 105) `_public_ int sd_journal_printv(int priority, const char *format, va_list ap)`
  - `_printf_` (function, line 146) `_printf_(1, 0) static int fill_iovec_sprintf(
                const char *format,
               ...`
  - `sd_journal_send` (function, line 195) `_public_ int sd_journal_send(const char *format, ...)`
  - `sd_journal_sendv` (function, line 212) `_public_ int sd_journal_sendv(const struct iovec *iov, int n)`
  - `fill_iovec_perror_and_send` (function, line 328) `static int fill_iovec_perror_and_send(const char *message, int skip, struct iovec iov[])`
  - `sd_journal_perror` (function, line 371) `_public_ int sd_journal_perror(const char *message)`
  - `sd_journal_stream_fd_with_namespace` (function, line 377) `_public_ int sd_journal_stream_fd_with_namespace(
                const char *name_space,
       ...`
  - `sd_journal_stream_fd` (function, line 449) `_public_ int sd_journal_stream_fd(const char *identifier, int priority, int level_prefix)`
  - `sd_journal_print_with_location` (function, line 453) `_public_ int sd_journal_print_with_location(int priority, const char *file, const char *line, con...`
  - `sd_journal_printv_with_location` (function, line 464) `_public_ int sd_journal_printv_with_location(int priority, const char *file, const char *line, co...`
  - `sd_journal_send_with_location` (function, line 514) `_public_ int sd_journal_send_with_location(const char *file, const char *line, const char *func, ...`
  - `sd_journal_sendv_with_location` (function, line 542) `_public_ int sd_journal_sendv_with_location(
                const char *file, const char *line,
...`
  - `sd_journal_perror_with_location` (function, line 565) `_public_ int sd_journal_perror_with_location(
                const char *file, const char *line,...`
  - `SD_JOURNAL_SUPPRESS_LOCATION` (macro, line 8) `#define SD_JOURNAL_SUPPRESS_LOCATION`
  - `SNDBUF_SIZE` (macro, line 25) `#define SNDBUF_SIZE`
  - `ALLOCA_CODE_FUNC` (macro, line 27) `#define ALLOCA_CODE_FUNC(f, func)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/journal-send.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_fd_nonblock` (function, line 6) `int journal_fd_nonblock(bool nonblock);`
  - `close_journal_fd` (function, line 7) `void close_journal_fd(void);`
  - `journal_stream_path` (macro, line 11) `#define journal_stream_path(log_namespace)`
- Depends on: `src/basic/syslog-util.h`
- Imported by: `src/core/exec-invoke.c`, `src/coredump/coredump-submit.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/test-journal-send.c`

## src/libsystemd/sd-journal/journal-vacuum.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vacuum_info` (struct, line 24)
  - `usage` (type_alias, line 23) `typedef struct vacuum_info { uint64_t usage;`
  - `vacuum_info_compare` (function, line 35) `static int vacuum_info_compare(const vacuum_info *a, const vacuum_info *b)`
  - `vacuum_info_array_free` (function, line 52) `static void vacuum_info_array_free(vacuum_info *list, size_t n)`
  - `patch_realtime` (function, line 62) `static void patch_realtime(
                int fd,
                const char *fn,
             ...`
  - `journal_file_empty` (function, line 98) `static int journal_file_empty(int dir_fd, const char *name)`
  - `journal_directory_vacuum` (function, line 129) `int journal_directory_vacuum(
                const char *directory,
                uint64_t max...`
  - `FOREACH_DIRENT_ALL` (function, line 158) `FOREACH_DIRENT_ALL(de, d, return -errno)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/xattr-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/systemd/sd-id128.h`

## src/libsystemd/sd-journal/journal-vacuum.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_directory_vacuum` (function, line 6) `int journal_directory_vacuum(const char *directory, uint64_t max_use, uint64_t n_max_files, usec_t max_retention_usec, usec_t *oldest_usec, bool verbose);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/journal-remote/journal-remote-write.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal.c`

## src/libsystemd/sd-journal/journal-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `draw_progress` (function, line 22) `static void draw_progress(uint64_t p, usec_t *last_usec)`
  - `scale_progress` (function, line 64) `static uint64_t scale_progress(uint64_t scale, uint64_t p, uint64_t m)`
  - `flush_progress` (function, line 75) `static void flush_progress(void)`
  - `hash_payload` (function, line 112) `static int hash_payload(JournalFile *f, Object *o, uint64_t offset, const uint8_t *src, uint64_t ...`
  - `journal_file_object_verify` (function, line 141) `static int journal_file_object_verify(JournalFile *f, uint64_t offset, Object *o)`
  - `write_uint64` (function, line 385) `static int write_uint64(FILE *fp, uint64_t p)`
  - `contains_uint64` (function, line 392) `static int contains_uint64(MMapFileDescriptor *f, uint64_t n, uint64_t p)`
  - `verify_data` (function, line 425) `static int verify_data(
                JournalFile *f,
                Object *o, uint64_t p,
  ...`
  - `verify_data_hash_table` (function, line 527) `static int verify_data_hash_table(
                JournalFile *f,
                MMapFileDescri...`
  - `data_object_in_hash_table` (function, line 603) `static int data_object_in_hash_table(JournalFile *f, uint64_t hash, uint64_t p)`
  - `verify_entry` (function, line 635) `static int verify_entry(
                JournalFile *f,
                Object *o, uint64_t p,
 ...`
  - `verify_entry_array` (function, line 693) `static int verify_entry_array(
                JournalFile *f,
                MMapFileDescriptor...`
  - `verify_hash_table` (function, line 775) `static int verify_hash_table(
                Object *o, uint64_t p, uint64_t *n_hash_tables, uin...`
  - `journal_file_verify` (function, line 812) `int journal_file_verify(
                JournalFile *f,
                const char *key,
       ...`
  - `debug` (macro, line 92) `#define debug(_offset, _fmt, ...)`
  - `warning` (macro, line 97) `#define warning(_offset, _fmt, ...)`
  - `error` (macro, line 102) `#define error(_offset, _fmt, ...)`
  - `error_errno` (macro, line 107) `#define error_errno(_offset, error, _fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/compress.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/gcrypt-util.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-verify.h`

## src/libsystemd/sd-journal/journal-verify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_file_verify` (function, line 6) `int journal_file_verify(JournalFile *f, const char *key, usec_t *first_contained, usec_t *last_validated, usec_t *last_contained, bool show_progress);`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal/journalctl-misc.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/test-journal-verify.c`

## src/libsystemd/sd-journal/lookup3.c
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-lookup3-public-domain
- Language: c
- Symbols:
  - `jenkins_hashlittle` (function, line 291) `uint32_t jenkins_hashlittle( const void *key, size_t length, uint32_t initval)`
  - `strings` (function, line 322) `* noticeably faster for short strings (like English words).
     */
#define VALGRIND_LIKE (_unlik...`
  - `strings` (function, line 506) `* noticeably faster for short strings (like English words).
     */
    if (!VALGRIND_LIKE)`
  - `strings` (function, line 677) `* noticeably faster for short strings (like English words).
     */

    if (!VALGRIND_LIKE)`
  - `driver1` (function, line 768) `void driver1()`
  - `driver2` (function, line 790) `void driver2()`
  - `driver3` (function, line 860) `void driver3()`
  - `driver4` (function, line 951) `void driver4()`
  - `driver5` (function, line 966) `void driver5()`
  - `main` (function, line 987) `int main()`
  - `RUNNING_ON_VALGRIND` (macro, line 10) `#  define RUNNING_ON_VALGRIND`
  - `HASH_LITTLE_ENDIAN` (macro, line 65) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 66) `# define HASH_BIG_ENDIAN`
  - `HASH_LITTLE_ENDIAN` (macro, line 70) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 71) `# define HASH_BIG_ENDIAN`
  - `HASH_LITTLE_ENDIAN` (macro, line 73) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 74) `# define HASH_BIG_ENDIAN`
  - `hashsize` (macro, line 77) `#define hashsize(n)`
  - `hashmask` (macro, line 78) `#define hashmask(n)`
  - `rot` (macro, line 79) `#define rot(x,k)`
  - `mix` (macro, line 125) `#define mix(a,b,c)`
  - `final` (macro, line 160) `#define final(a,b,c)`
  - `VALGRIND_LIKE` (macro, line 324) `#define VALGRIND_LIKE`
  - `HASHSTATE` (macro, line 786) `#define HASHSTATE`
  - `HASHLEN` (macro, line 787) `#define HASHLEN`
  - `MAXPAIR` (macro, line 788) `#define MAXPAIR`
  - `MAXLEN` (macro, line 789) `#define MAXLEN`
- Depends on: `src/include/musl/stdio.h`, `src/libsystemd/sd-journal/lookup3.h`

## src/libsystemd/sd-journal/lookup3.h
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-lookup3-public-domain
- Language: h
- Symbols:
  - `jenkins_hash64` (function, line 14) `static inline uint64_t jenkins_hash64(const void *data, size_t length)`
  - `jenkins_hashword2` (function, line 7) `void jenkins_hashword2(const uint32_t *k, size_t length, uint32_t *pc, uint32_t *pb);`
  - `jenkins_hashlittle2` (function, line 10) `void jenkins_hashlittle2(const void *key, size_t length, uint32_t *pc, uint32_t *pb);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/lookup3.c`, `src/libsystemd/sd-journal/sd-journal.c`

## src/libsystemd/sd-journal/mmap-cache.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Window` (struct, line 32)
  - `MMapFileDescriptor` (struct, line 45)
  - `MMapCache` (struct, line 55)
  - `WindowFlags` (enum, line 20)
  - `Window` (type_alias, line 17) `typedef struct Window Window;`
  - `mmap_cache_new` (function, line 82) `MMapCache* mmap_cache_new(void)`
  - `window_unlink` (function, line 96) `static Window* window_unlink(Window *w)`
  - `window_invalidate` (function, line 118) `static void window_invalidate(Window *w)`
  - `window_free` (function, line 132) `static Window* window_free(Window *w)`
  - `window_matches` (function, line 142) `static bool window_matches(Window *w, MMapFileDescriptor *f, uint64_t offset, size_t size)`
  - `window_matches_by_addr` (function, line 152) `static bool window_matches_by_addr(Window *w, MMapFileDescriptor *f, void *addr, size_t size)`
  - `window_add` (function, line 162) `static Window* window_add(MMapFileDescriptor *f, uint64_t offset, size_t size, void *ptr)`
  - `category_detach_window` (function, line 186) `static void category_detach_window(MMapCache *m, MMapCacheCategory c)`
  - `category_attach_window` (function, line 214) `static void category_attach_window(MMapCache *m, MMapCacheCategory c, Window *w)`
  - `mmap_cache_free` (function, line 237) `static MMapCache* mmap_cache_free(MMapCache *m)`
  - `mmap_try_harder` (function, line 255) `static int mmap_try_harder(MMapFileDescriptor *f, void *addr, int flags, uint64_t offset, size_t ...`
  - `add_mmap` (function, line 280) `static int add_mmap(
                MMapFileDescriptor *f,
                uint64_t offset,
    ...`
  - `mmap_cache_fd_get` (function, line 338) `int mmap_cache_fd_get(
                MMapFileDescriptor *f,
                MMapCacheCategory c...`
  - `LIST_FOREACH` (function, line 369) `LIST_FOREACH(windows, i, f->windows)
                if (window_matches(i, f, offset, size))`
  - `mmap_cache_fd_pin` (function, line 392) `int mmap_cache_fd_pin(
                MMapFileDescriptor *f,
                MMapCacheCategory c...`
  - `LIST_FOREACH` (function, line 416) `LIST_FOREACH(windows, i, f->windows)
                if (window_matches_by_addr(i, f, addr, size))`
  - `mmap_cache_stats_log_debug` (function, line 435) `void mmap_cache_stats_log_debug(MMapCache *m)`
  - `mmap_cache_process_sigbus` (function, line 442) `static void mmap_cache_process_sigbus(MMapCache *m)`
  - `HASHMAP_FOREACH` (function, line 463) `HASHMAP_FOREACH(f, m->fds)`
  - `LIST_FOREACH` (function, line 464) `LIST_FOREACH(windows, w, f->windows)
                                if (window_matches_by_addr(w...`
  - `HASHMAP_FOREACH` (function, line 487) `HASHMAP_FOREACH(f, m->fds)`
  - `mmap_cache_fd_got_sigbus` (function, line 496) `bool mmap_cache_fd_got_sigbus(MMapFileDescriptor *f)`
  - `mmap_cache_add_fd` (function, line 504) `int mmap_cache_add_fd(MMapCache *m, int fd, int prot, MMapFileDescriptor **ret)`
  - `mmap_cache_fd_free` (function, line 544) `MMapFileDescriptor* mmap_cache_fd_free(MMapFileDescriptor *f)`
  - `mmap_cache_fd_cache` (function, line 564) `MMapCache* mmap_cache_fd_cache(MMapFileDescriptor *f)`
  - `WINDOW_IS_UNUSED` (macro, line 30) `#define WINDOW_IS_UNUSED(w)`
  - `WINDOWS_MIN` (macro, line 72) `#define WINDOWS_MIN`
  - `UNUSED_MIN` (macro, line 73) `#define UNUSED_MIN`
  - `WINDOW_SIZE` (macro, line 77) `# define WINDOW_SIZE`
  - `WINDOW_SIZE` (macro, line 79) `# define WINDOW_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/sigbus.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/mmap-cache.h`

## src/libsystemd/sd-journal/mmap-cache.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MMapCacheCategory` (enum, line 10)
  - `MMapCache` (type_alias, line 6) `typedef struct MMapCache MMapCache;`
  - `MMapFileDescriptor` (type_alias, line 8) `typedef struct MMapFileDescriptor MMapFileDescriptor;`
  - `type_to_category` (function, line 27) `static inline MMapCacheCategory type_to_category(ObjectType type)`
  - `mmap_cache_new` (function, line 31) `MMapCache* mmap_cache_new(void);`
  - `mmap_cache_fd_get` (function, line 35) `int mmap_cache_fd_get( MMapFileDescriptor *f, MMapCacheCategory c, bool keep_always, uint64_t offset, size_t size, struct stat *st, void **ret);`
  - `mmap_cache_fd_pin` (function, line 44) `int mmap_cache_fd_pin( MMapFileDescriptor *f, MMapCacheCategory c, void *addr, size_t size);`
  - `mmap_cache_add_fd` (function, line 50) `int mmap_cache_add_fd(MMapCache *m, int fd, int prot, MMapFileDescriptor **ret);`
  - `mmap_cache_fd_cache` (function, line 51) `MMapCache* mmap_cache_fd_cache(MMapFileDescriptor *f);`
  - `mmap_cache_fd_free` (function, line 52) `MMapFileDescriptor* mmap_cache_fd_free(MMapFileDescriptor *f);`
  - `mmap_cache_stats_log_debug` (function, line 54) `void mmap_cache_stats_log_debug(MMapCache *m);`
  - `mmap_cache_fd_got_sigbus` (function, line 56) `bool mmap_cache_fd_got_sigbus(MMapFileDescriptor *f);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-def.h`
- Imported by: `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-mmap-cache.c`

## src/libsystemd/sd-journal/sd-journal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_put_error` (function, line 61) `static int journal_put_error(sd_journal *j, int r, const char *path)`
  - `detach_location` (function, line 94) `static void detach_location(sd_journal *j)`
  - `init_location` (function, line 106) `static void init_location(Location *l, LocationType type, JournalFile *f, Object *o)`
  - `set_location` (function, line 126) `static void set_location(sd_journal *j, JournalFile *f, Object *o)`
  - `match_is_valid` (function, line 141) `static int match_is_valid(const void *data, size_t size)`
  - `same_field` (function, line 170) `static bool same_field(const void *_a, size_t s, const void *_b, size_t t)`
  - `match_new` (function, line 185) `static Match *match_new(Match *p, MatchType t)`
  - `match_free` (function, line 203) `static Match *match_free(Match *m)`
  - `match_free_if_empty` (function, line 216) `static Match *match_free_if_empty(Match *m)`
  - `sd_journal_add_match` (function, line 223) `_public_ int sd_journal_add_match(sd_journal *j, const void *data, size_t size)`
  - `LIST_FOREACH` (function, line 273) `LIST_FOREACH(matches, l3, j->level2->matches)`
  - `LIST_FOREACH` (function, line 276) `LIST_FOREACH(matches, l4, l3->matches)`
  - `journal_add_match_pair` (function, line 327) `int journal_add_match_pair(sd_journal *j, const char *field, const char *value)`
  - `journal_add_matchf` (function, line 341) `int journal_add_matchf(sd_journal *j, const char *format, ...)`
  - `sd_journal_add_conjunction` (function, line 358) `_public_ int sd_journal_add_conjunction(sd_journal *j)`
  - `sd_journal_add_disjunction` (function, line 377) `_public_ int sd_journal_add_disjunction(sd_journal *j)`
  - `match_make_string` (function, line 397) `static char *match_make_string(Match *m)`
  - `LIST_FOREACH` (function, line 407) `LIST_FOREACH(matches, i, m->matches)`
  - `journal_make_match_string` (function, line 429) `char* journal_make_match_string(sd_journal *j)`
  - `sd_journal_flush_matches` (function, line 435) `_public_ void sd_journal_flush_matches(sd_journal *j)`
  - `newest_by_boot_id_compare` (function, line 447) `static int newest_by_boot_id_compare(const NewestByBootId *a, const NewestByBootId *b)`
  - `journal_file_unlink_newest_by_boot_id` (function, line 451) `static void journal_file_unlink_newest_by_boot_id(sd_journal *j, JournalFile *f)`
  - `journal_clear_newest_by_boot_id` (function, line 470) `static void journal_clear_newest_by_boot_id(sd_journal *j)`
  - `FOREACH_ARRAY` (function, line 471) `FOREACH_ARRAY(i, j->newest_by_boot_id, j->n_newest_by_boot_id)`
  - `journal_file_newest_monotonic_compare` (function, line 484) `static int journal_file_newest_monotonic_compare(const void *a, const void *b)`
  - `journal_file_reshuffle_newest_by_boot_id` (function, line 490) `static int journal_file_reshuffle_newest_by_boot_id(sd_journal *j, JournalFile *f)`
  - `journal_file_find_newest_for_boot_id` (function, line 540) `static int journal_file_find_newest_for_boot_id(
                sd_journal *j,
                s...`
  - `compare_boot_ids` (function, line 588) `static int compare_boot_ids(sd_journal *j, sd_id128_t a, sd_id128_t b)`
  - `compare_with_location` (function, line 607) `static int compare_with_location(
                sd_journal *j,
                const JournalFil...`
  - `next_for_match` (function, line 666) `static int next_for_match(
                sd_journal *j,
                Match *m,
             ...`
  - `LIST_FOREACH` (function, line 703) `LIST_FOREACH(matches, i, m->matches)`
  - `LIST_LOOP_BUT_ONE` (function, line 735) `LIST_LOOP_BUT_ONE(matches, i, m->matches, last_moved)`
  - `move_by_boot_for_data` (function, line 764) `static int move_by_boot_for_data(
                sd_journal *j,
                JournalFile *f,
...`
  - `find_location_for_match` (function, line 813) `static int find_location_for_match(
                sd_journal *j,
                Match *m,
    ...`
  - `LIST_FOREACH` (function, line 872) `LIST_FOREACH(matches, i, m->matches)`
  - `LIST_FOREACH` (function, line 909) `LIST_FOREACH(matches, i, m->matches)`
  - `find_location_with_matches` (function, line 924) `static int find_location_with_matches(
                sd_journal *j,
                JournalFile...`
  - `next_with_matches` (function, line 976) `static int next_with_matches(
                sd_journal *j,
                JournalFile *f,
    ...`
  - `next_beyond_location` (function, line 999) `static int next_beyond_location(sd_journal *j, JournalFile *f, direction_t direction)`
  - `compare_locations` (function, line 1076) `static int compare_locations(sd_journal *j, JournalFile *af, JournalFile *bf)`
  - `real_journal_next` (function, line 1124) `static int real_journal_next(sd_journal *j, direction_t direction)`
  - `FOREACH_ARRAY` (function, line 1138) `FOREACH_ARRAY(_f, files, n_files)`
  - `sd_journal_next` (function, line 1175) `_public_ int sd_journal_next(sd_journal *j)`
  - `sd_journal_previous` (function, line 1179) `_public_ int sd_journal_previous(sd_journal *j)`
  - `sd_journal_step_one` (function, line 1183) `_public_ int sd_journal_step_one(sd_journal *j, int advanced)`
  - `real_journal_next_skip` (function, line 1193) `static int real_journal_next_skip(sd_journal *j, direction_t direction, uint64_t skip)`
  - `sd_journal_next_skip` (function, line 1227) `_public_ int sd_journal_next_skip(sd_journal *j, uint64_t skip)`
  - `sd_journal_previous_skip` (function, line 1231) `_public_ int sd_journal_previous_skip(sd_journal *j, uint64_t skip)`
  - `sd_journal_get_cursor` (function, line 1235) `_public_ int sd_journal_get_cursor(sd_journal *j, char **ret)`
  - `sd_journal_seek_cursor` (function, line 1263) `_public_ int sd_journal_seek_cursor(sd_journal *j, const char *cursor)`
  - `sd_journal_test_cursor` (function, line 1366) `_public_ int sd_journal_test_cursor(sd_journal *j, const char *cursor)`
  - `sd_journal_seek_monotonic_usec` (function, line 1447) `_public_ int sd_journal_seek_monotonic_usec(sd_journal *j, sd_id128_t boot_id, uint64_t usec)`
  - `sd_journal_seek_realtime_usec` (function, line 1463) `_public_ int sd_journal_seek_realtime_usec(sd_journal *j, uint64_t usec)`
  - `sd_journal_seek_head` (function, line 1478) `_public_ int sd_journal_seek_head(sd_journal *j)`
  - `sd_journal_seek_tail` (function, line 1491) `_public_ int sd_journal_seek_tail(sd_journal *j)`
  - `check_network` (function, line 1504) `static void check_network(sd_journal *j, int fd)`
  - `file_has_type_prefix` (function, line 1513) `static bool file_has_type_prefix(const char *prefix, const char *filename)`
  - `file_type_wanted` (function, line 1524) `static bool file_type_wanted(int flags, const char *filename)`
  - `path_has_prefix` (function, line 1556) `static bool path_has_prefix(sd_journal *j, const char *path, const char *prefix)`
  - `track_file_disposition` (function, line 1567) `static void track_file_disposition(sd_journal *j, JournalFile *f)`
  - `add_any_file` (function, line 1577) `static int add_any_file(
                sd_journal *j,
                int fd,
                c...`
  - `journal_get_directories` (function, line 1696) `int journal_get_directories(sd_journal *j, char ***ret)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 1708) `ORDERED_HASHMAP_FOREACH_KEY(f, p, j->files)`
  - `add_file_by_name` (function, line 1731) `static int add_file_by_name(
                sd_journal *j,
                const char *prefix,
 ...`
  - `remove_file_by_name` (function, line 1755) `static int remove_file_by_name(
                sd_journal *j,
                const char *prefix...`
  - `remove_file_real` (function, line 1779) `static void remove_file_real(sd_journal *j, JournalFile *f)`
  - `dirname_is_machine_id` (function, line 1813) `static int dirname_is_machine_id(const char *fn)`
  - `dirname_has_namespace` (function, line 1842) `static int dirname_has_namespace(const char *fn, const char *namespace)`
  - `dirent_is_journal_file` (function, line 1867) `static bool dirent_is_journal_file(const struct dirent *de)`
  - `dirent_is_journal_subdir` (function, line 1879) `static bool dirent_is_journal_subdir(const struct dirent *de)`
  - `directory_open` (function, line 1901) `static int directory_open(sd_journal *j, const char *path, DIR **ret)`
  - `directory_free` (function, line 1921) `static Directory* directory_free(Directory *d)`
  - `add_directory_impl` (function, line 1965) `static int add_directory_impl(sd_journal *j, const char *path, bool is_root, Directory **ret)`
  - `directory_enumerate` (function, line 2017) `static void directory_enumerate(sd_journal *j, Directory *m, DIR *d)`
  - `FOREACH_DIRENT_ALL` (function, line 2022) `FOREACH_DIRENT_ALL(de, d, goto fail)`
  - `directory_watch` (function, line 2035) `static void directory_watch(sd_journal *j, Directory *m, int fd, uint32_t mask)`
  - `add_directory` (function, line 2067) `static int add_directory(
                sd_journal *j,
                const char *prefix,
    ...`
  - `add_root_directory` (function, line 2136) `static int add_root_directory(sd_journal *j, const char *p, bool missing_ok)`
  - `add_search_paths` (function, line 2215) `static int add_search_paths(sd_journal *j)`
  - `add_current_paths` (function, line 2235) `static int add_current_paths(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 2244) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `allocate_inotify` (function, line 2260) `static int allocate_inotify(sd_journal *j)`
  - `journal_new` (function, line 2272) `static sd_journal *journal_new(int flags, const char *path, const char *namespace)`
  - `sd_journal_open_namespace` (function, line 2327) `_public_ int sd_journal_open_namespace(sd_journal **ret, const char *name_space, int flags)`
  - `sd_journal_open` (function, line 2346) `_public_ int sd_journal_open(sd_journal **ret, int flags)`
  - `sd_journal_open_container` (function, line 2355) `_public_ int sd_journal_open_container(sd_journal **ret, const char *machine, int flags)`
  - `sd_journal_open_directory` (function, line 2401) `_public_ int sd_journal_open_directory(sd_journal **ret, const char *path, int flags)`
  - `sd_journal_open_files` (function, line 2427) `_public_ int sd_journal_open_files(sd_journal **ret, const char **paths, int flags)`
  - `STRV_FOREACH` (function, line 2438) `STRV_FOREACH(path, paths)`
  - `sd_journal_open_directory_fd` (function, line 2457) `_public_ int sd_journal_open_directory_fd(sd_journal **ret, int fd, int flags)`
  - `sd_journal_open_files_fd` (function, line 2496) `_public_ int sd_journal_open_files_fd(sd_journal **ret, int fds[], unsigned n_fds, int flags)`
  - `sd_journal_close` (function, line 2546) `_public_ void sd_journal_close(sd_journal *j)`
  - `journal_file_read_tail_timestamp` (function, line 2584) `static int journal_file_read_tail_timestamp(sd_journal *j, JournalFile *f)`
  - `sd_journal_get_realtime_usec` (function, line 2690) `_public_ int sd_journal_get_realtime_usec(sd_journal *j, uint64_t *ret)`
  - `sd_journal_get_monotonic_usec` (function, line 2718) `_public_ int sd_journal_get_monotonic_usec(sd_journal *j, uint64_t *ret_monotonic, sd_id128_t *re...`
  - `sd_journal_get_seqnum` (function, line 2759) `_public_ int sd_journal_get_seqnum(
                sd_journal *j,
                uint64_t *ret_...`
  - `field_is_valid` (function, line 2790) `static bool field_is_valid(const char *field)`
  - `sd_journal_get_data` (function, line 2816) `_public_ int sd_journal_get_data(sd_journal *j, const char *field, const void **ret_data, size_t ...`
  - `sd_journal_enumerate_data` (function, line 2868) `_public_ int sd_journal_enumerate_data(sd_journal *j, const void **ret_data, size_t *ret_size)`
  - `sd_journal_enumerate_available_data` (function, line 2915) `_public_ int sd_journal_enumerate_available_data(sd_journal *j, const void **ret_data, size_t *re...`
  - `sd_journal_restart_data` (function, line 2928) `_public_ void sd_journal_restart_data(sd_journal *j)`
  - `reiterate_all_paths` (function, line 2935) `static int reiterate_all_paths(sd_journal *j)`
  - `sd_journal_get_fd` (function, line 2953) `_public_ int sd_journal_get_fd(sd_journal *j)`
  - `sd_journal_get_events` (function, line 2980) `_public_ int sd_journal_get_events(sd_journal *j)`
  - `sd_journal_get_timeout` (function, line 2994) `_public_ int sd_journal_get_timeout(sd_journal *j, uint64_t *timeout_usec)`
  - `process_q_overflow` (function, line 3018) `static void process_q_overflow(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3034) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `HASHMAP_FOREACH` (function, line 3043) `HASHMAP_FOREACH(m, j->directories_by_path)`
  - `process_inotify_event` (function, line 3058) `static void process_inotify_event(sd_journal *j, const struct inotify_event *e)`
  - `determine_change` (function, line 3107) `static int determine_change(sd_journal *j)`
  - `sd_journal_process` (function, line 3118) `_public_ int sd_journal_process(sd_journal *j)`
  - `sd_journal_wait` (function, line 3151) `_public_ int sd_journal_wait(sd_journal *j, uint64_t timeout_usec)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3169) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_cutoff_realtime_usec` (function, line 3203) `_public_ int sd_journal_get_cutoff_realtime_usec(sd_journal *j, uint64_t *from, uint64_t *to)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3214) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_cutoff_monotonic_usec` (function, line 3243) `_public_ int sd_journal_get_cutoff_monotonic_usec(
                sd_journal *j,
               ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3258) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `journal_print_header` (function, line 3287) `void journal_print_header(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3293) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_usage` (function, line 3303) `_public_ int sd_journal_get_usage(sd_journal *j, uint64_t *ret_bytes)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3311) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_query_unique` (function, line 3332) `_public_ int sd_journal_query_unique(sd_journal *j, const char *field)`
  - `sd_journal_enumerate_unique` (function, line 3352) `_public_ int sd_journal_enumerate_unique(
                sd_journal *j,
                const vo...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3439) `ORDERED_HASHMAP_FOREACH(of, j->files)`
  - `sd_journal_enumerate_available_unique` (function, line 3472) `_public_ int sd_journal_enumerate_available_unique(sd_journal *j, const void **ret_data, size_t *...`
  - `sd_journal_restart_unique` (function, line 3486) `_public_ void sd_journal_restart_unique(sd_journal *j)`
  - `sd_journal_enumerate_fields` (function, line 3495) `_public_ int sd_journal_enumerate_fields(sd_journal *j, const char **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3592) `ORDERED_HASHMAP_FOREACH(of, j->files)`
  - `sd_journal_restart_fields` (function, line 3637) `_public_ void sd_journal_restart_fields(sd_journal *j)`
  - `sd_journal_reliable_fd` (function, line 3647) `_public_ int sd_journal_reliable_fd(sd_journal *j)`
  - `lookup_field` (function, line 3654) `static char *lookup_field(const char *field, void *userdata)`
  - `sd_journal_get_catalog` (function, line 3672) `_public_ int sd_journal_get_catalog(sd_journal *j, char **ret)`
  - `sd_journal_get_catalog_for_message_id` (function, line 3708) `_public_ int sd_journal_get_catalog_for_message_id(sd_id128_t id, char **ret)`
  - `sd_journal_set_data_threshold` (function, line 3714) `_public_ int sd_journal_set_data_threshold(sd_journal *j, size_t sz)`
  - `sd_journal_get_data_threshold` (function, line 3722) `_public_ int sd_journal_get_data_threshold(sd_journal *j, size_t *sz)`
  - `sd_journal_has_runtime_files` (function, line 3731) `_public_ int sd_journal_has_runtime_files(sd_journal *j)`
  - `sd_journal_has_persistent_files` (function, line 3737) `_public_ int sd_journal_has_persistent_files(sd_journal *j)`
  - `JOURNAL_FILES_RECHECK_USEC` (macro, line 47) `#define JOURNAL_FILES_RECHECK_USEC`
  - `REPLACE_VAR_MAX` (macro, line 51) `#define REPLACE_VAR_MAX`
  - `DEFAULT_DATA_THRESHOLD` (macro, line 53) `#define DEFAULT_DATA_THRESHOLD`
  - `OPEN_ALLOWED_FLAGS` (macro, line 2318) `#define OPEN_ALLOWED_FLAGS`
  - `OPEN_CONTAINER_ALLOWED_FLAGS` (macro, line 2350) `#define OPEN_CONTAINER_ALLOWED_FLAGS`
  - `OPEN_DIRECTORY_ALLOWED_FLAGS` (macro, line 2395) `#define OPEN_DIRECTORY_ALLOWED_FLAGS`
  - `OPEN_FILES_ALLOWED_FLAGS` (macro, line 2424) `#define OPEN_FILES_ALLOWED_FLAGS`
  - `OPEN_DIRECTORY_FD_ALLOWED_FLAGS` (macro, line 2450) `#define OPEN_DIRECTORY_FD_ALLOWED_FLAGS`
  - `OPEN_FILES_FD_ALLOWED_FLAGS` (macro, line 2493) `#define OPEN_FILES_FD_ALLOWED_FLAGS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/origin-id.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/replace-var.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/uid-classification.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-journal/catalog.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/lookup3.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-audit-type.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_audit_label` (function, line 9) `static void print_audit_label(int i)`
  - `TEST` (function, line 17) `TEST(audit_type)`
- Depends on: `src/include/musl/stdio.h`, `src/include/override/linux/audit.h`, `src/libsystemd/sd-journal/audit-type.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-catalog.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_import` (function, line 22) `static OrderedHashmap* test_import(const char* contents, ssize_t size, int code)`
  - `test_catalog_import_invalid` (function, line 39) `static void test_catalog_import_invalid(void)`
  - `test_catalog_import_badid` (function, line 46) `static void test_catalog_import_badid(void)`
  - `test_catalog_import_one` (function, line 56) `static void test_catalog_import_one(void)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 73) `ORDERED_HASHMAP_FOREACH(payload, h)`
  - `test_catalog_import_merge` (function, line 80) `static void test_catalog_import_merge(void)`
  - `test_catalog_import_merge_no_body` (function, line 112) `static void test_catalog_import_merge_no_body(void)`
  - `test_catalog_update` (function, line 143) `static void test_catalog_update(const char *database)`
  - `test_catalog_file_lang` (function, line 160) `static void test_catalog_file_lang(void)`
  - `main` (function, line 188) `int main(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/tmpfile-util.h`, `src/libsystemd/sd-journal/catalog.h`, `src/shared/tests.h`, `src/systemd/sd-messages.h`

## src/libsystemd/sd-journal/test-journal-append.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_append_message` (function, line 20) `static int journal_append_message(JournalFile *mj, const char *message)`
  - `journal_corrupt_and_append` (function, line 41) `static int journal_corrupt_and_append(uint64_t start_offset, uint64_t step)`
  - `main` (function, line 146) `int main(int argc, char *argv[])`
- Depends on: `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal-dump.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 10) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 19) `STRV_FOREACH(s, strv_skip(argv, 1))`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/main-func.h`, `src/shared/pager.h`

## src/libsystemd/sd-journal/test-journal-enum.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 9) `int main(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH_BACKWARDS` (function, line 20) `SD_JOURNAL_FOREACH_BACKWARDS(j)`
- Depends on: `src/include/musl/stdio.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-file.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_journal_file_parse_uid_from_filename_simple` (function, line 8) `static void test_journal_file_parse_uid_from_filename_simple(
                const char *path,
 ...`
  - `TEST` (function, line 26) `TEST(journal_file_parse_uid_from_filename)`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal-flush.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_archive_file` (function, line 25) `static int open_archive_file(sd_journal **ret)`
  - `FOREACH_DIRENT_ALL` (function, line 44) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `test_journal_flush_one` (function, line 102) `static void test_journal_flush_one(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH` (function, line 133) `SD_JOURNAL_FOREACH(j)`
  - `assert_se` (function, line 169) `assert_se(show_journal_entry(stdout, j, OUTPUT_EXPORT, 0, 0, NULL, NULL, NULL, &(dual_timestamp)`
  - `TEST` (function, line 193) `TEST(journal_flush)`
  - `TEST` (function, line 198) `TEST(journal_flush_compact)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-file-util.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-init.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 16) `int main(int argc, char *argv[])`
- Depends on: `src/basic/chattr-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-interleaving.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TestEntry` (struct, line 882)
  - `seqnum` (type_alias, line 881) `typedef struct TestEntry { uint64_t seqnum;`
  - `test_open_internal` (function, line 30) `static JournalFile* test_open_internal(const char *name, JournalFileFlags flags)`
  - `test_open` (function, line 39) `static JournalFile* test_open(const char *name)`
  - `test_open_strict` (function, line 43) `static JournalFile* test_open_strict(const char *name)`
  - `test_done` (function, line 47) `static char* test_done(char *t)`
  - `append_number` (function, line 67) `static void append_number(JournalFile *f, unsigned n, const sd_id128_t *boot_id, uint64_t *seqnum...`
  - `append_unreferenced_data` (function, line 97) `static void append_unreferenced_data(JournalFile *f, const sd_id128_t *boot_id)`
  - `test_check_number` (function, line 113) `static void test_check_number(sd_journal *j, unsigned expected)`
  - `test_check_numbers_down` (function, line 130) `static void test_check_numbers_down(sd_journal *j, unsigned count)`
  - `test_check_numbers_up` (function, line 140) `static void test_check_numbers_up(sd_journal *j, unsigned count)`
  - `setup_sequential` (function, line 150) `static void setup_sequential(void)`
  - `setup_interleaved` (function, line 174) `static void setup_interleaved(void)`
  - `setup_unreferenced_data` (function, line 194) `static void setup_unreferenced_data(void)`
  - `mkdtemp_chdir_chattr` (function, line 222) `static void mkdtemp_chdir_chattr(const char *template, char **ret)`
  - `test_cursor` (function, line 235) `static void test_cursor(sd_journal *j)`
  - `STRV_FOREACH` (function, line 252) `STRV_FOREACH(c, cursors)`
  - `STRV_FOREACH` (function, line 259) `STRV_FOREACH(c, cursors)`
  - `test_skip_one` (function, line 265) `static void test_skip_one(void (*setup)(void))`
  - `TEST` (function, line 431) `TEST(skip)`
  - `test_boot_id_one` (function, line 436) `static void test_boot_id_one(void (*setup)(void), size_t n_ids_expected)`
  - `TEST` (function, line 502) `TEST(boot_id)`
  - `test_sequence_numbers_one` (function, line 507) `static void test_sequence_numbers_one(void)`
  - `TEST` (function, line 583) `TEST(sequence_numbers)`
  - `expected_result` (function, line 593) `static int expected_result(uint64_t needle, const uint64_t *candidates, const uint64_t *offset, s...`
  - `expected_result_next` (function, line 627) `static int expected_result_next(uint64_t needle, const uint64_t *candidates, const uint64_t *offs...`
  - `verify` (function, line 661) `static void verify(JournalFile *f, const uint64_t *seqnum, const uint64_t *offset_candidates, con...`
  - `test_generic_array_bisect_one` (function, line 829) `static void test_generic_array_bisect_one(size_t n, size_t num_corrupted)`
  - `TEST` (function, line 874) `TEST(generic_array_bisect)`
  - `find_entry_monotonic_one` (function, line 891) `static bool find_entry_monotonic_one(
                const TestEntry *e,
                bool ne...`
  - `find_entry_monotonic` (function, line 914) `static size_t find_entry_monotonic(
                const TestEntry *entries,
                siz...`
  - `find_entry_realtime` (function, line 937) `static size_t find_entry_realtime(
                const TestEntry *entries,
                size...`
  - `next_entry` (function, line 960) `static size_t next_entry(
                const TestEntry *entries,
                size_t n_entr...`
  - `verify_entry` (function, line 991) `static void verify_entry(sd_journal *j, const TestEntry *entry)`
  - `test_sd_journal_seek_monotonic_usec` (function, line 1022) `static void test_sd_journal_seek_monotonic_usec(
                sd_journal *j,
                c...`
  - `test_sd_journal_seek_realtime_usec` (function, line 1057) `static void test_sd_journal_seek_realtime_usec(
                sd_journal *j,
                co...`
  - `append_test_entry_full` (function, line 1091) `static void append_test_entry_full(
                JournalFile **f,
                MMapCache *m...`
  - `append_test_entry` (function, line 1171) `static void append_test_entry(
                JournalFile *f,
                TestEntry **entrie...`
  - `TEST` (function, line 1185) `TEST(seek_time)`
  - `FOREACH_ARGUMENT` (function, line 1294) `FOREACH_ARGUMENT(data, 0, 100, 200, 300)`
  - `FOREACH_ARRAY` (function, line 1307) `FOREACH_ARRAY(e, entries, n_entries)`
  - `intro` (function, line 1325) `static int intro(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`, `src/shared/logs-show.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 11) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 24) `assert_se(sd_journal_add_match(j, (uint8_t[4])`
  - `assert_se` (function, line 25) `assert_se(sd_journal_add_match(j, (uint8_t[5])`
- Depends on: `src/basic/alloc-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-send.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 12) `TEST(journal_print)`
  - `TEST` (function, line 20) `TEST(journal_send)`
  - `outro` (function, line 99) `static int outro(void)`
  - `closelog` (function, line 95) `* leaked when we do not call closelog(). */ closelog();`
  - `HUGE_SIZE` (macro, line 23) `#define HUGE_SIZE`
- Depends on: `src/basic/fileio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-stream.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_contents` (function, line 20) `static void verify_contents(sd_journal *j, unsigned skip)`
  - `SD_JOURNAL_FOREACH` (function, line 26) `SD_JOURNAL_FOREACH(j)`
  - `run_test` (function, line 60) `static void run_test(void)`
  - `SD_JOURNAL_FOREACH_BACKWARDS` (function, line 124) `SD_JOURNAL_FOREACH_BACKWARDS(j)`
  - `SD_JOURNAL_FOREACH` (function, line 134) `SD_JOURNAL_FOREACH(j)`
  - `main` (function, line 177) `int main(int argc, char *argv[])`
  - `N_ENTRIES` (macro, line 18) `#define N_ENTRIES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/parse-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-verify.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bit_toggle` (function, line 23) `static void bit_toggle(const char *fn, uint64_t p)`
  - `raw_verify` (function, line 42) `static int raw_verify(const char *fn, const char *verification_key)`
  - `run_test` (function, line 70) `static int run_test(const char *verification_key, ssize_t max_iterations)`
  - `main` (function, line 179) `int main(int argc, char *argv[])`
  - `N_ENTRIES` (macro, line 20) `#define N_ENTRIES`
  - `RANDOM_RANGE` (macro, line 21) `#define RANDOM_RANGE`
- Depends on: `src/basic/ansi-color.h`, `src/basic/chattr-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-verify.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkdtemp_chdir_chattr` (function, line 19) `static void mkdtemp_chdir_chattr(char *path)`
  - `test_non_empty_one` (function, line 28) `static void test_non_empty_one(void)`
  - `TEST` (function, line 123) `TEST(non_empty)`
  - `test_empty_one` (function, line 131) `static void test_empty_one(void)`
  - `TEST` (function, line 171) `TEST(empty)`
  - `check_compressed` (function, line 180) `static bool check_compressed(uint64_t compress_threshold, uint64_t data_size)`
  - `test_min_compress_size_one` (function, line 243) `static void test_min_compress_size_one(void)`
  - `TEST` (function, line 263) `TEST(min_compress_size)`
  - `intro` (function, line 272) `static int intro(void)`
- Depends on: `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-mmap-cache.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 11) `int main(int argc, char *argv[])`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/tests.h`
