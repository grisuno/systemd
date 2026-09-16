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
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 9) `DECLARE_STRING_TABLE_LOOKUP(audit_type, int);`
  - `sprintf` (function, line 19) `sprintf((char*) _s_, "AUDIT%04i", type);`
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
  - `catalog_hash_func` (function, line 54) `static void catalog_hash_func(const CatalogItem *i, struct siphash *state)`
  - `catalog_compare_func` (function, line 62) `static int catalog_compare_func(const CatalogItem *a, const CatalogItem *b)`
  - `next_header` (function, line 82) `static bool next_header(const char **s)`
  - `skip_header` (function, line 102) `static const char* skip_header(const char *s)`
  - `combine_entries` (function, line 110) `static char* combine_entries(const char *one, const char *two)`
  - `finish_item` (function, line 155) `static int finish_item(
                OrderedHashmap **h,
                sd_id128_t id,
      ...`
  - `catalog_file_lang` (function, line 211) `int catalog_file_lang(const char *filename, char **ret)`
  - `catalog_entry_lang` (function, line 234) `static int catalog_entry_lang(
                const char *filename,
                unsigned lin...`
  - `catalog_import_file` (function, line 263) `int catalog_import_file(OrderedHashmap **h, int fd, const char *path)`
  - `write_catalog` (function, line 390) `static int64_t write_catalog(
                const char *database,
                const struct ...`
  - `catalog_update` (function, line 442) `int catalog_update(const char *database, const char *root, const char* const *dirs)`
  - `FOREACH_ARRAY` (function, line 463) `FOREACH_ARRAY(i, files, n_files)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 490) `ORDERED_HASHMAP_FOREACH_KEY(payload, i, h)`
  - `open_mmap` (function, line 516) `static int open_mmap(const char *database, int *ret_fd, struct stat *ret_st, void **ret_map)`
  - `find_id` (function, line 554) `static const char* find_id(const void *p, sd_id128_t id)`
  - `catalog_get` (function, line 610) `int catalog_get(const char *database, sd_id128_t id, char **ret_text)`
  - `find_header` (function, line 633) `static char* find_header(const char *s, const char *header)`
  - `dump_catalog_entry` (function, line 652) `static void dump_catalog_entry(FILE *f, sd_id128_t id, const char *s, bool oneline)`
  - `catalog_list` (function, line 672) `int catalog_list(FILE *f, const char *database, bool oneline)`
  - `catalog_list_items` (function, line 707) `int catalog_list_items(FILE *f, const char *database, bool oneline, char **items)`
  - `STRV_FOREACH` (function, line 712) `STRV_FOREACH(item, items)`
  - `assert` (function, line 56) `assert(i);`
  - `siphash24_compress_typesafe` (function, line 58) `siphash24_compress_typesafe(i->id, state);`
  - `siphash24_compress_string` (function, line 60) `siphash24_compress_string(i->language, state);`
  - `strcmp` (function, line 74) `return strcmp(a->language, b->language);`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 77) `DEFINE_PRIVATE_HASH_OPS_FULL( catalog_hash_ops, CatalogItem, catalog_hash_func, catalog_compare_func, free, void, free);`
  - `log_oom` (function, line 127) `log_oom();`
  - `strcpy` (function, line 179) `strcpy(i->language, language);`
  - `TAKE_PTR` (function, line 192) `TAKE_PTR(combined);`
  - `free` (function, line 194) `free(prev);`
  - `log_warning` (function, line 254) `log_warning("[%s:%u] language specified unnecessarily", filename, line);`
  - `strdup_to` (function, line 260) `return strdup_to(ret, t);`
  - `memcpy` (function, line 369) `memcpy(payload + payload_size, line, line_len);`
  - `ftello` (function, line 440) `return ftello(w);`
  - `CLEANUP_ARRAY` (function, line 453) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `log_debug` (function, line 465) `log_debug("Reading file: '%s' -> '%s'", c->original_path, c->resolved_path);`
  - `log_info` (function, line 473) `log_info("No items in catalog.");`
  - `_cleanup_` (function, line 482) `_cleanup_(strbuf_freep) struct strbuf *sb = strbuf_new();`
  - `log_trace` (function, line 491) `log_trace("Found " SD_ID128_FORMAT_STR ", language %s", SD_ID128_FORMAT_VAL(i->id), isempty(i->language) ? "C" : i->language);`
  - `typesafe_qsort` (function, line 504) `typesafe_qsort(items, n, catalog_compare_func);`
  - `strbuf_complete` (function, line 505) `strbuf_complete(sb);`
  - `munmap` (function, line 545) `munmap(p, st.st_size);`
  - `strncpy` (function, line 569) `strncpy(key.language, loc, len);`
  - `le64toh` (function, line 574) `le64toh(h->n_items), le64toh(h->catalog_item_size), (comparison_fn_t) catalog_compare_func);`
  - `zero` (function, line 594) `zero(key.language);`
  - `strndup` (function, line 645) `return strndup(v, strcspn(v, NEWLINE));`
  - `fprintf` (function, line 664) `fprintf(f, SD_ID128_FORMAT_STR " %s: %s\n", SD_ID128_FORMAT_VAL(id), strna(defined_by), strna(subject));`
  - `assert_se` (function, line 695) `assert_se(s = find_id(p, items[n].id));`
  - `RET_GATHER` (function, line 717) `RET_GATHER(ret, log_error_errno(r, "Failed to parse id128 '%s': %m", *item));`
  - `CATALOG_SIGNATURE` (macro, line 36) `#define CATALOG_SIGNATURE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mkdir.h`, `src/basic/siphash24.h`, `src/basic/sort-util.h`, `src/basic/sparse-endian.h`, `src/basic/strbuf.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/catalog.h`, `src/systemd/sd-id128.h`

## src/libsystemd/sd-journal/catalog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `catalog_import_file` (function, line 5) `int catalog_import_file(OrderedHashmap **h, int fd, const char *path);`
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
  - `mpi_export` (function, line 35) `static void mpi_export(void *buf, size_t buflen, gcry_mpi_t x)`
  - `mpi_import` (function, line 47) `static gcry_mpi_t mpi_import(const void *buf, size_t buflen)`
  - `uint64_export` (function, line 59) `static void uint64_export(void *buf, size_t buflen, uint64_t x)`
  - `uint64_import` (function, line 71) `static uint64_t uint64_import(const void *buf, size_t buflen)`
  - `det_randomize` (function, line 86) `static void det_randomize(void *buf, size_t buflen, const void *seed, size_t seedlen, uint32_t idx)`
  - `genprime3mod4` (function, line 119) `static gcry_mpi_t genprime3mod4(int bits, const void *seed, size_t seedlen, uint32_t idx)`
  - `gensquare` (function, line 139) `static gcry_mpi_t gensquare(gcry_mpi_t n, const void *seed, size_t seedlen, uint32_t idx, unsigne...`
  - `twopowmodphi` (function, line 153) `static gcry_mpi_t twopowmodphi(uint64_t m, gcry_mpi_t p)`
  - `CRT_decompose` (function, line 181) `static void CRT_decompose(gcry_mpi_t *xp, gcry_mpi_t *xq, gcry_mpi_t x, gcry_mpi_t p, gcry_mpi_t q)`
  - `CRT_compose` (function, line 189) `static void CRT_compose(gcry_mpi_t *x, gcry_mpi_t xp, gcry_mpi_t xq, gcry_mpi_t p, gcry_mpi_t q)`
  - `FSPRG_mskinbytes` (function, line 207) `size_t FSPRG_mskinbytes(unsigned _secpar)`
  - `FSPRG_mpkinbytes` (function, line 212) `size_t FSPRG_mpkinbytes(unsigned _secpar)`
  - `FSPRG_stateinbytes` (function, line 217) `size_t FSPRG_stateinbytes(unsigned _secpar)`
  - `store_secpar` (function, line 224) `static void store_secpar(void *buf, uint16_t secpar)`
  - `read_secpar` (function, line 229) `static uint16_t read_secpar(const void *buf)`
  - `FSPRG_GenMK` (function, line 238) `int FSPRG_GenMK(void *msk, void *mpk, const void *seed, size_t seedlen, unsigned _secpar)`
  - `FSPRG_GenState0` (function, line 287) `int FSPRG_GenState0(void *state, const void *mpk, const void *seed, size_t seedlen)`
  - `FSPRG_Evolve` (function, line 314) `int FSPRG_Evolve(void *state)`
  - `FSPRG_GetEpoch` (function, line 345) `uint64_t FSPRG_GetEpoch(const void *state)`
  - `FSPRG_Seek` (function, line 355) `int FSPRG_Seek(void *state, uint64_t epoch, const void *msk, const void *seed, size_t seedlen)`
  - `FSPRG_GetKey` (function, line 404) `int FSPRG_GetKey(const void *state, void *key, size_t keylen, uint32_t idx)`
  - `assert` (function, line 39) `assert(sym_gcry_mpi_cmp_ui(x, 0) >= 0);`
  - `memzero` (function, line 43) `memzero(buf, buflen);`
  - `sym_gcry_mpi_print` (function, line 44) `sym_gcry_mpi_print(GCRYMPI_FMT_USG, buf + (buflen - len), len, &nwritten, x);`
  - `assert_se` (function, line 51) `assert_se(sym_gcry_mpi_scan(&h, GCRYMPI_FMT_USG, buf, buflen, NULL) == 0);`
  - `sym_gcry_md_write` (function, line 95) `sym_gcry_md_write(hd, seed, seedlen);`
  - `sym_gcry_md_putc` (function, line 96) `sym_gcry_md_putc(hd, (idx >> 24) & 0xff);`
  - `sym_gcry_md_ctl` (function, line 108) `sym_gcry_md_ctl(hd2, GCRYCTL_FINALIZE, NULL, 0);`
  - `memcpy` (function, line 110) `memcpy(buf, sym_gcry_md_read(hd2, RND_HASH), cpylen);`
  - `sym_gcry_md_close` (function, line 111) `sym_gcry_md_close(hd2);`
  - `sym_gcry_mpi_mulm` (function, line 148) `sym_gcry_mpi_mulm(x, x, x, n);`
  - `sym_gcry_mpi_sub_ui` (function, line 158) `sym_gcry_mpi_sub_ui(phi, p, 1);`
  - `sym_gcry_mpi_set_ui` (function, line 165) `sym_gcry_mpi_set_ui(r, 1);`
  - `sym_gcry_mpi_add` (function, line 170) `sym_gcry_mpi_add(r, r, r);`
  - `sym_gcry_mpi_release` (function, line 175) `sym_gcry_mpi_release(phi);`
  - `sym_gcry_mpi_mod` (function, line 184) `sym_gcry_mpi_mod(*xp, x, p);`
  - `sym_gcry_mpi_subm` (function, line 195) `sym_gcry_mpi_subm(a, xq, xp, q);`
  - `sym_gcry_mpi_invm` (function, line 196) `sym_gcry_mpi_invm(u, p, q);`
  - `sym_gcry_mpi_mul` (function, line 198) `sym_gcry_mpi_mul(*x, p, a);`
  - `VALIDATE_SECPAR` (function, line 209) `VALIDATE_SECPAR(_secpar);`
  - `sym_gcry_randomize` (function, line 254) `sym_gcry_randomize(iseed, FSPRG_RECOMMENDED_SEEDLEN, GCRY_STRONG_RANDOM);`
  - `sym_gcry_mpi_powm` (function, line 378) `sym_gcry_mpi_powm(xp, xp, kp, p);`
  - `ISVALID_SECPAR` (macro, line 20) `#define ISVALID_SECPAR(secpar)`
  - `VALIDATE_SECPAR` (macro, line 22) `#define VALIDATE_SECPAR(secpar)`
  - `RND_HASH` (macro, line 23) `#define RND_HASH`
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
  - `FSPRG_Evolve` (function, line 31) `int FSPRG_Evolve(void *state);`
  - `FSPRG_Seek` (function, line 37) `int FSPRG_Seek(void *state, uint64_t epoch, const void *msk, const void *seed, size_t seedlen);`
  - `FSPRG_GetKey` (function, line 38) `int FSPRG_GetKey(const void *state, void *key, size_t keylen, uint32_t idx);`
  - `_const_` (variable, line 13) `extern "C" { #endif #define FSPRG_RECOMMENDED_SECPAR 1536 #define FSPRG_RECOMMENDED_SEEDLEN (96/8) size_t FSPRG_mskinbytes(unsigned secpar) _const_;`
  - `FSPRG_RECOMMENDED_SECPAR` (macro, line 15) `#define FSPRG_RECOMMENDED_SECPAR`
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
  - `fssheader_free` (function, line 19) `static void* fssheader_free(FSSHeader *p)`
  - `journal_file_tag_seqnum` (function, line 32) `static uint64_t journal_file_tag_seqnum(JournalFile *f)`
  - `journal_file_append_tag` (function, line 43) `int journal_file_append_tag(JournalFile *f)`
  - `journal_file_hmac_start` (function, line 89) `int journal_file_hmac_start(JournalFile *f)`
  - `journal_file_get_epoch` (function, line 124) `static int journal_file_get_epoch(JournalFile *f, uint64_t realtime, uint64_t *epoch)`
  - `journal_file_fsprg_need_evolve` (function, line 145) `static int journal_file_fsprg_need_evolve(JournalFile *f, uint64_t realtime)`
  - `journal_file_fsprg_evolve` (function, line 165) `int journal_file_fsprg_evolve(JournalFile *f, uint64_t realtime)`
  - `journal_file_fsprg_seek` (function, line 201) `int journal_file_fsprg_seek(JournalFile *f, uint64_t goal)`
  - `journal_file_maybe_append_tag` (function, line 240) `int journal_file_maybe_append_tag(JournalFile *f, uint64_t realtime)`
  - `journal_file_hmac_put_object` (function, line 266) `int journal_file_hmac_put_object(JournalFile *f, ObjectType type, Object *o, uint64_t p)`
  - `journal_file_hmac_put_header` (function, line 328) `int journal_file_hmac_put_header(JournalFile *f)`
  - `journal_file_fss_load` (function, line 359) `int journal_file_fss_load(JournalFile *f)`
  - `journal_file_hmac_setup` (function, line 437) `int journal_file_hmac_setup(JournalFile *f)`
  - `journal_file_append_first_tag` (function, line 459) `int journal_file_append_first_tag(JournalFile *f)`
  - `journal_file_parse_verification_key` (function, line 497) `int journal_file_parse_verification_key(JournalFile *f, const char *key)`
  - `journal_file_next_evolve_usec` (function, line 548) `bool journal_file_next_evolve_usec(JournalFile *f, usec_t *u)`
  - `assert_se` (function, line 24) `assert_se(munmap(p, PAGE_ALIGN(sizeof(FSSHeader))) >= 0);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 28) `DEFINE_TRIVIAL_CLEANUP_FUNC(FSSHeader*, fssheader_free);`
  - `assert` (function, line 34) `assert(f);`
  - `log_debug` (function, line 69) `log_debug("Writing tag %"PRIu64" for epoch %"PRIu64"", le64toh(o->tag.seqnum), FSPRG_GetEpoch(f->fsprg_state));`
  - `memcpy` (function, line 81) `memcpy(o->tag.tag, sym_gcry_md_read(f->hmac, 0), TAG_LENGTH);`
  - `sym_gcry_md_reset` (function, line 105) `sym_gcry_md_reset(f->hmac);`
  - `FSPRG_Seek` (function, line 237) `return FSPRG_Seek(f->fsprg_state, goal, msk, f->fsprg_seed, f->fsprg_seed_size);`
  - `sym_gcry_md_write` (function, line 286) `sym_gcry_md_write(f->hmac, o, offsetof(ObjectHeader, payload));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/gcrypt-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/fsprg.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`

## src/libsystemd/sd-journal/journal-authenticate.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_file_append_tag` (function, line 6) `int journal_file_append_tag(JournalFile *f);`
  - `journal_file_maybe_append_tag` (function, line 8) `int journal_file_maybe_append_tag(JournalFile *f, uint64_t realtime);`
  - `journal_file_append_first_tag` (function, line 9) `int journal_file_append_first_tag(JournalFile *f);`
  - `journal_file_hmac_setup` (function, line 10) `int journal_file_hmac_setup(JournalFile *f);`
  - `journal_file_hmac_start` (function, line 12) `int journal_file_hmac_start(JournalFile *f);`
  - `journal_file_hmac_put_header` (function, line 13) `int journal_file_hmac_put_header(JournalFile *f);`
  - `journal_file_hmac_put_object` (function, line 14) `int journal_file_hmac_put_object(JournalFile *f, ObjectType type, Object *o, uint64_t p);`
  - `journal_file_fss_load` (function, line 15) `int journal_file_fss_load(JournalFile *f);`
  - `journal_file_parse_verification_key` (function, line 17) `int journal_file_parse_verification_key(JournalFile *f, const char *key);`
  - `journal_file_fsprg_evolve` (function, line 18) `int journal_file_fsprg_evolve(JournalFile *f, uint64_t realtime);`
  - `journal_file_fsprg_seek` (function, line 20) `int journal_file_fsprg_seek(JournalFile *f, uint64_t goal);`
  - `journal_file_next_evolve_usec` (function, line 21) `bool journal_file_next_evolve_usec(JournalFile *f, usec_t *u);`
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
  - `DECLARE_FLEX_ARRAY` (function, line 135) `DECLARE_FLEX_ARRAY(le64_t, regular);`
  - `DataObject__contents` (macro, line 61) `#define DataObject__contents`
  - `FieldObject__contents` (macro, line 85) `#define FieldObject__contents`
  - `EntryObject__contents` (macro, line 97) `#define EntryObject__contents`
  - `TAG_LENGTH` (macro, line 139) `#define TAG_LENGTH`
  - `HEADER_SIGNATURE` (macro, line 198) `#define HEADER_SIGNATURE`
  - `struct_Header__contents` (macro, line 201) `#define struct_Header__contents`
  - `FSS_HEADER_SIGNATURE` (macro, line 247) `#define FSS_HEADER_SIGNATURE`
- Depends on: `src/basic/sparse-endian.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/journal/journalctl-authenticate.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/libsystemd/sd-journal/sd-journal.c`

## src/libsystemd/sd-journal/journal-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ChainCacheItem` (struct, line 2662)
  - `first` (type_alias, line 2661) `typedef struct ChainCacheItem { uint64_t first;`
  - `mmap_prot_from_open_flags` (function, line 102) `static int mmap_prot_from_open_flags(int flags)`
  - `journal_file_tail_end_by_pread` (function, line 115) `int journal_file_tail_end_by_pread(JournalFile *f, uint64_t *ret_offset)`
  - `journal_file_tail_end_by_mmap` (function, line 153) `int journal_file_tail_end_by_mmap(JournalFile *f, uint64_t *ret_offset)`
  - `journal_file_set_offline_thread_join` (function, line 190) `int journal_file_set_offline_thread_join(JournalFile *f)`
  - `journal_file_set_online` (function, line 214) `static int journal_file_set_online(JournalFile *f)`
  - `journal_file_close` (function, line 288) `JournalFile* journal_file_close(JournalFile *f)`
  - `keyed_hash_requested` (function, line 324) `static bool keyed_hash_requested(void)`
  - `compact_mode_requested` (function, line 341) `static bool compact_mode_requested(void)`
  - `getenv_compression` (function, line 360) `static Compression getenv_compression(void)`
  - `compression_requested` (function, line 387) `static Compression compression_requested(void)`
  - `journal_file_init_header` (function, line 400) `static int journal_file_init_header(
                JournalFile *f,
                JournalFileF...`
  - `journal_file_refresh_header` (function, line 454) `static int journal_file_refresh_header(JournalFile *f)`
  - `warn_wrong_flags` (function, line 472) `static bool warn_wrong_flags(const JournalFile *f, bool compatible)`
  - `offset_is_valid` (function, line 523) `static bool offset_is_valid(uint64_t offset, uint64_t header_size, uint64_t tail_object_offset)`
  - `hash_table_is_valid` (function, line 535) `static bool hash_table_is_valid(uint64_t offset, uint64_t size, uint64_t header_size, uint64_t ar...`
  - `journal_file_verify_header` (function, line 551) `static int journal_file_verify_header(JournalFile *f)`
  - `journal_file_fstat` (function, line 728) `int journal_file_fstat(JournalFile *f)`
  - `journal_file_allocate` (function, line 752) `static int journal_file_allocate(JournalFile *f, uint64_t offset, uint64_t size)`
  - `journal_file_move_to` (function, line 830) `static int journal_file_move_to(
                JournalFile *f,
                ObjectType type,...`
  - `minimum_header_size` (function, line 869) `static uint64_t minimum_header_size(JournalFile *f, Object *o)`
  - `check_object_header` (function, line 893) `static int check_object_header(JournalFile *f, Object *o, ObjectType type, uint64_t offset)`
  - `journal_file_move_to_object` (function, line 1087) `int journal_file_move_to_object(JournalFile *f, ObjectType type, uint64_t offset, Object **ret)`
  - `journal_file_pin_object` (function, line 1137) `int journal_file_pin_object(JournalFile *f, Object *o)`
  - `journal_file_read_object_header` (function, line 1147) `int journal_file_read_object_header(JournalFile *f, ObjectType type, uint64_t offset, Object *ret)`
  - `inc_seqnum` (function, line 1196) `static uint64_t inc_seqnum(uint64_t seqnum)`
  - `journal_file_entry_seqnum` (function, line 1203) `static uint64_t journal_file_entry_seqnum(
                JournalFile *f,
                uint64...`
  - `journal_file_append_object` (function, line 1229) `int journal_file_append_object(
                JournalFile *f,
                ObjectType type,
...`
  - `journal_file_setup_data_hash_table` (function, line 1278) `static int journal_file_setup_data_hash_table(JournalFile *f)`
  - `journal_file_setup_field_hash_table` (function, line 1311) `static int journal_file_setup_field_hash_table(JournalFile *f)`
  - `journal_file_map_data_hash_table` (function, line 1340) `int journal_file_map_data_hash_table(JournalFile *f)`
  - `journal_file_map_field_hash_table` (function, line 1366) `int journal_file_map_field_hash_table(JournalFile *f)`
  - `journal_file_link_field` (function, line 1392) `static int journal_file_link_field(
                JournalFile *f,
                Object *o,
  ...`
  - `journal_file_link_data` (function, line 1437) `static int journal_file_link_data(
                JournalFile *f,
                Object *o,
   ...`
  - `get_next_hash_offset` (function, line 1488) `static int get_next_hash_offset(
                JournalFile *f,
                uint64_t *p,
   ...`
  - `journal_file_find_field_object_with_hash` (function, line 1519) `int journal_file_find_field_object_with_hash(
                JournalFile *f,
                con...`
  - `journal_file_hash_data` (function, line 1584) `uint64_t journal_file_hash_data(
                JournalFile *f,
                const void *data...`
  - `journal_file_find_field_object` (function, line 1602) `int journal_file_find_field_object(
                JournalFile *f,
                const void *f...`
  - `journal_file_find_data_object_with_hash` (function, line 1620) `int journal_file_find_data_object_with_hash(
                JournalFile *f,
                cons...`
  - `journal_file_find_data_object` (function, line 1692) `int journal_file_find_data_object(
                JournalFile *f,
                const void *da...`
  - `journal_field_valid` (function, line 1709) `bool journal_field_valid(const char *p, size_t l, bool allow_protected)`
  - `journal_file_append_field` (function, line 1747) `static int journal_file_append_field(
                JournalFile *f,
                const void ...`
  - `maybe_compress_payload` (function, line 1807) `static int maybe_compress_payload(
                JournalFile *f,
                uint8_t *dst,
...`
  - `journal_file_append_data` (function, line 1843) `static int journal_file_append_data(
                JournalFile *f,
                const void *...`
  - `maybe_decompress_payload` (function, line 1928) `static int maybe_decompress_payload(
                JournalFile *f,
                uint8_t *pay...`
  - `journal_file_data_payload` (function, line 1998) `int journal_file_data_payload(
                JournalFile *f,
                Object *o,
       ...`
  - `journal_file_entry_n_items` (function, line 2035) `uint64_t journal_file_entry_n_items(JournalFile *f, Object *o)`
  - `journal_file_entry_array_n_items` (function, line 2051) `uint64_t journal_file_entry_array_n_items(JournalFile *f, Object *o)`
  - `journal_file_hash_table_n_items` (function, line 2067) `uint64_t journal_file_hash_table_n_items(Object *o)`
  - `write_entry_array_item` (function, line 2082) `static void write_entry_array_item(JournalFile *f, Object *o, uint64_t i, uint64_t p)`
  - `link_entry_into_array` (function, line 2093) `static int link_entry_into_array(
                JournalFile *f,
                le64_t *first,
...`
  - `link_entry_into_array_plus_one` (function, line 2179) `static int link_entry_into_array_plus_one(
                JournalFile *f,
                le64_t...`
  - `journal_file_link_entry_item` (function, line 2215) `static int journal_file_link_entry_item(JournalFile *f, uint64_t offset, uint64_t p)`
  - `journal_file_link_entry` (function, line 2235) `static int journal_file_link_entry(
                JournalFile *f,
                const Object ...`
  - `write_entry_item` (function, line 2292) `static void write_entry_item(JournalFile *f, Object *o, uint64_t i, const EntryItem *item)`
  - `journal_file_append_entry_internal` (function, line 2306) `static int journal_file_append_entry_internal(
                JournalFile *f,
                co...`
  - `journal_file_post_change` (function, line 2413) `void journal_file_post_change(JournalFile *f)`
  - `post_change_thunk` (function, line 2430) `static int post_change_thunk(sd_event_source *timer, uint64_t usec, void *userdata)`
  - `schedule_post_change` (function, line 2438) `static void schedule_post_change(JournalFile *f)`
  - `journal_file_enable_post_change_timer` (function, line 2480) `int journal_file_enable_post_change_timer(JournalFile *f, sd_event *e, usec_t t)`
  - `entry_item_cmp` (function, line 2507) `static int entry_item_cmp(const EntryItem *a, const EntryItem *b)`
  - `remove_duplicate_entry_items` (function, line 2511) `static size_t remove_duplicate_entry_items(EntryItem items[], size_t n)`
  - `journal_file_append_entry` (function, line 2526) `int journal_file_append_entry(
                JournalFile *f,
                const dual_timesta...`
  - `chain_cache_put` (function, line 2670) `static void chain_cache_put(
                JournalFile *f,
                ChainCacheItem *ci,
...`
  - `bump_array_index` (function, line 2711) `static int bump_array_index(uint64_t *i, direction_t direction, uint64_t n)`
  - `bump_entry_array` (function, line 2731) `static int bump_entry_array(
                JournalFile *f,
                Object *o,       /* ...`
  - `generic_array_get` (function, line 2779) `static int generic_array_get(
                JournalFile *f,
                uint64_t first,    ...`
  - `generic_array_bisect_step` (function, line 2912) `static int generic_array_bisect_step(
                JournalFile *f,
                Object *arr...`
  - `generic_array_bisect` (function, line 2999) `static int generic_array_bisect(
                JournalFile *f,
                uint64_t first, ...`
  - `generic_array_bisect_for_data` (function, line 3235) `static int generic_array_bisect_for_data(
                JournalFile *f,
                Object ...`
  - `test_object_offset` (function, line 3320) `static int test_object_offset(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_offset` (function, line 3334) `int journal_file_move_to_entry_by_offset(
                JournalFile *f,
                uint64_...`
  - `test_object_seqnum` (function, line 3354) `static int test_object_seqnum(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_seqnum` (function, line 3374) `int journal_file_move_to_entry_by_seqnum(
                JournalFile *f,
                uint64_...`
  - `test_object_realtime` (function, line 3394) `static int test_object_realtime(JournalFile *f, uint64_t p, uint64_t needle)`
  - `journal_file_move_to_entry_by_realtime` (function, line 3414) `int journal_file_move_to_entry_by_realtime(
                JournalFile *f,
                uint6...`
  - `test_object_monotonic` (function, line 3434) `static int test_object_monotonic(JournalFile *f, uint64_t p, uint64_t needle)`
  - `find_data_object_by_boot_id` (function, line 3454) `static int find_data_object_by_boot_id(
                JournalFile *f,
                sd_id128_...`
  - `journal_file_move_to_entry_by_monotonic` (function, line 3468) `int journal_file_move_to_entry_by_monotonic(
                JournalFile *f,
                sd_i...`
  - `journal_file_reset_location` (function, line 3494) `void journal_file_reset_location(JournalFile *f)`
  - `journal_file_save_location` (function, line 3510) `void journal_file_save_location(JournalFile *f, Object *o, uint64_t offset)`
  - `check_properly_ordered` (function, line 3523) `static bool check_properly_ordered(uint64_t new_offset, uint64_t old_offset, direction_t direction)`
  - `journal_file_next_entry` (function, line 3535) `int journal_file_next_entry(
                JournalFile *f,
                uint64_t p,
        ...`
  - `journal_file_move_to_entry_for_data` (function, line 3606) `int journal_file_move_to_entry_for_data(
                JournalFile *f,
                Object *...`
  - `journal_file_move_to_entry_by_offset_for_data` (function, line 3673) `int journal_file_move_to_entry_by_offset_for_data(
                JournalFile *f,
              ...`
  - `journal_file_move_to_entry_by_monotonic_for_data` (function, line 3695) `int journal_file_move_to_entry_by_monotonic_for_data(
                JournalFile *f,
           ...`
  - `journal_file_move_to_entry_by_seqnum_for_data` (function, line 3768) `int journal_file_move_to_entry_by_seqnum_for_data(
                JournalFile *f,
              ...`
  - `journal_file_move_to_entry_by_realtime_for_data` (function, line 3791) `int journal_file_move_to_entry_by_realtime_for_data(
                JournalFile *f,
            ...`
  - `journal_file_dump` (function, line 3813) `void journal_file_dump(JournalFile *f)`
  - `journal_file_print_header` (function, line 3881) `void journal_file_print_header(JournalFile *f)`
  - `journal_file_warn_btrfs` (function, line 3973) `static int journal_file_warn_btrfs(JournalFile *f)`
  - `journal_default_metrics` (function, line 4010) `static void journal_default_metrics(JournalMetrics *m, int fd, bool compact)`
  - `journal_file_open` (function, line 4091) `int journal_file_open(
                int fd,
                const char *fname,
               ...`
  - `journal_file_parse_uid_from_filename` (function, line 4323) `int journal_file_parse_uid_from_filename(const char *path, uid_t *ret_uid)`
  - `journal_file_archive` (function, line 4358) `int journal_file_archive(JournalFile *f, char **ret_previous_path)`
  - `journal_file_dispose` (function, line 4404) `int journal_file_dispose(int dir_fd, const char *fname)`
  - `journal_file_copy_entry` (function, line 4429) `int journal_file_copy_entry(
                JournalFile *from,
                JournalFile *to,
...`
  - `journal_reset_metrics` (function, line 4529) `void journal_reset_metrics(JournalMetrics *m)`
  - `journal_metrics_equal` (function, line 4544) `bool journal_metrics_equal(const JournalMetrics *x, const JournalMetrics *y)`
  - `journal_file_get_cutoff_realtime_usec` (function, line 4557) `int journal_file_get_cutoff_realtime_usec(JournalFile *f, usec_t *ret_from, usec_t *ret_to)`
  - `journal_file_get_cutoff_monotonic_usec` (function, line 4579) `int journal_file_get_cutoff_monotonic_usec(JournalFile *f, sd_id128_t boot_id, usec_t *ret_from, ...`
  - `journal_file_rotate_suggested` (function, line 4619) `bool journal_file_rotate_suggested(JournalFile *f, usec_t max_file_usec, int log_level)`
  - `journal_file_writable` (function, line 4713) `bool journal_file_writable(const JournalFile *f)`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 97) `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR( journal_file_hash_ops_by_path, char, path_hash_func, path_compare, JournalFile, journal_file_close);`
  - `assert_not_reached` (function, line 111) `default: assert_not_reached();`
  - `assert` (function, line 119) `assert(f);`
  - `log_debug` (function, line 198) `log_debug("Joining journal offlining thread for %s.", f->path);`
  - `sd_event_source_disable_unref` (function, line 294) `sd_event_source_disable_unref(f->post_change_timer);`
  - `free` (function, line 302) `free(f->path);`
  - `ordered_hashmap_free` (function, line 303) `ordered_hashmap_free(f->chain_cache);`
  - `munmap` (function, line 313) `munmap(f->fss_file, sz);`
  - `mfree` (function, line 321) `return mfree(f);`
  - `log_debug_errno` (function, line 375) `log_debug_errno(c, "Failed to parse SYSTEMD_JOURNAL_COMPRESS value, ignoring: %s", e);`
  - `assert_cc` (function, line 427) `assert_cc(sizeof(h.signature) == sizeof(HEADER_SIGNATURE));`
  - `memcpy` (function, line 429) `memcpy(h.signature, HEADER_SIGNATURE, sizeof(HEADER_SIGNATURE));`
  - `mmap_cache_fd_get` (function, line 866) `return mmap_cache_fd_get(f->cache_fd, type_to_category(type), keep_always, offset, size, &f->last_stat, ret);`
  - `mmap_cache_fd_pin` (function, line 1145) `return mmap_cache_fd_pin(f->cache_fd, type_to_category(o->object.type), o, le64toh(o->object.size));`
  - `offsetof` (function, line 1299) `offsetof(Object, hash_table.items) + s * sizeof(HashItem), &o, &p);`
  - `memzero` (function, line 1303) `memzero(o->hash_table.items, s);`
  - `JOURNAL_HEADER_CONTAINS` (function, line 1577) `JOURNAL_HEADER_CONTAINS(f->header, field_hash_chain_depth) ? &f->header->field_hash_chain_depth : NULL);`
  - `jenkins_hash64` (function, line 1599) `return jenkins_hash64(data, sz);`
  - `__atomic_thread_fence` (function, line 2252) `__atomic_thread_fence(__ATOMIC_SEQ_CST);`
  - `enforced` (function, line 2335) `* files can be written where the ordering is not strictly enforced (in which case bisection * will yield *a* result, but not the *only* result, when searching for points in * time). Strict ordering mo`
  - `mmap` (function, line 2421) `* accesses done via mmap(). After each access we hence * trigger IN_MODIFY by truncating the journal file to its * current size which triggers IN_MODIFY. */ __atomic_thread_fence(__ATOMIC_SEQ_CST);`
  - `assert_se` (function, line 2445) `assert_se(e = sd_event_source_get_event(f->post_change_timer));`
  - `assert_return` (function, line 2485) `assert_return(!f->post_change_timer, -EINVAL);`
  - `CMP` (function, line 2509) `return CMP(ASSERT_PTR(a)->object_offset, ASSERT_PTR(b)->object_offset);`
  - `dual_timestamp_now` (function, line 2560) `dual_timestamp_now(&_ts);`
  - `identical` (function, line 2614) `* are completely identical (they include the XOR hash after all). For classic Jenkins-hash * files things are easier, we can just take the value from the stored record directly. */ if (JOURNAL_HEADER_`
  - `typesafe_qsort` (function, line 2630) `typesafe_qsort(items, n_iovec, entry_item_cmp);`
  - `sd_id128_to_string` (function, line 3464) `sd_id128_to_string(boot_id, t + 9);`
  - `zero` (function, line 3503) `zero(f->current_boot_id);`
  - `le64toh` (function, line 3566) `le64toh(f->header->entry_array_offset), le64toh(f->header->n_entries), p, test_object_offset, direction, NULL, &q, &i);`
  - `log_info` (function, line 3839) `log_info("Type: %s seqnum=%"PRIu64" monotonic=%"PRIu64" realtime=%"PRIu64"\n", s, le64toh(o->entry.seqnum), le64toh(o->entry.monotonic), le64toh(o->entry.realtime));`
  - `log_error` (function, line 3875) `fail: log_error("File corrupt");`
  - `printf` (function, line 3887) `printf("File path: %s\n" "File ID: %s\n" "Machine ID: %s\n" "Boot ID: %s\n" "Sequential number ID: %s\n" "State: %s\n" "Compatible flags:%s%s%s%s\n" "Incompatible flags:%s%s%s%s%s%s\n" "Header size: %`
  - `features` (function, line 3984) `* expense of data integrity features (which shouldn't be too * bad, given that we do our own checksumming). */ r = fd_is_fs_type(f->fd, BTRFS_SUPER_MAGIC);`
  - `log_ratelimit_notice` (function, line 4001) `log_ratelimit_notice(JOURNAL_LOG_RATELIMIT, "Creating journal file %s on a btrfs file system, and copy-on-write is enabled. " "This is likely to slow down journal access substantially, please consider`
  - `sd_event_source_get_event` (function, line 4279) `sd_event_source_get_event(template->post_change_timer), template->post_change_timer_period);`
  - `parse_uid` (function, line 4355) `return parse_uid(buf, ret_uid);`
  - `free_and_replace` (function, line 4392) `free_and_replace(f->path, p);`
  - `log_ratelimit_full` (function, line 4627) `log_ratelimit_full(log_level, JOURNAL_LOG_RATELIMIT, "%s uses an outdated header, suggesting rotation.", f->path);`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 4730) `DEFINE_STRING_TABLE_LOOKUP_TO_STRING(journal_object_type, ObjectType);`
  - `DEFAULT_DATA_HASH_TABLE_SIZE` (macro, line 47) `#define DEFAULT_DATA_HASH_TABLE_SIZE`
  - `DEFAULT_FIELD_HASH_TABLE_SIZE` (macro, line 49) `#define DEFAULT_FIELD_HASH_TABLE_SIZE`
  - `DEFAULT_COMPRESS_THRESHOLD` (macro, line 50) `#define DEFAULT_COMPRESS_THRESHOLD`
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
  - `VALID_REALTIME` (function, line 163) `static inline bool VALID_REALTIME(uint64_t u)`
  - `VALID_MONOTONIC` (function, line 168) `static inline bool VALID_MONOTONIC(uint64_t u)`
  - `VALID_EPOCH` (function, line 173) `static inline bool VALID_EPOCH(uint64_t u)`
  - `journal_file_entry_item_object_offset` (function, line 212) `static inline uint64_t journal_file_entry_item_object_offset(JournalFile *f, Object *o, size_t i)`
  - `journal_file_entry_item_size` (function, line 219) `static inline size_t journal_file_entry_item_size(JournalFile *f)`
  - `journal_file_data_payload_offset` (function, line 237) `static inline size_t journal_file_data_payload_offset(JournalFile *f)`
  - `journal_file_data_payload_field` (function, line 243) `static inline uint8_t* journal_file_data_payload_field(JournalFile *f, Object *o)`
  - `journal_file_entry_array_item` (function, line 249) `static inline uint64_t journal_file_entry_array_item(JournalFile *f, Object *o, size_t i)`
  - `journal_file_entry_array_item_size` (function, line 256) `static inline size_t journal_file_entry_array_item_size(JournalFile *f)`
  - `JOURNAL_FILE_COMPRESSION` (function, line 321) `static inline Compression JOURNAL_FILE_COMPRESSION(JournalFile *f)`
  - `COMPRESSION_FROM_OBJECT` (function, line 339) `static inline Compression COMPRESSION_FROM_OBJECT(const Object *o)`
  - `COMPRESSION_TO_OBJECT_FLAG` (function, line 356) `static inline uint8_t COMPRESSION_TO_OBJECT_FLAG(Compression c)`
  - `COMPRESSION_TO_HEADER_INCOMPATIBLE_FLAG` (function, line 369) `static inline uint32_t COMPRESSION_TO_HEADER_INCOMPATIBLE_FLAG(Compression c)`
  - `journal_file_open` (function, line 139) `int journal_file_open( int fd, const char *fname, int open_flags, JournalFileFlags file_flags, mode_t mode, uint64_t compress_threshold_bytes, JournalMetrics *metrics, MMapCache *mmap_cache, JournalFi`
  - `journal_file_set_offline_thread_join` (function, line 151) `int journal_file_set_offline_thread_join(JournalFile *f);`
  - `journal_file_close` (function, line 153) `JournalFile* journal_file_close(JournalFile *f);`
  - `journal_file_fstat` (function, line 154) `int journal_file_fstat(JournalFile *f);`
  - `FLAGS_SET` (function, line 183) `FLAGS_SET(le32toh((h)->compatible_flags), HEADER_COMPATIBLE_SEALED) #define JOURNAL_HEADER_SEALED_CONTINUOUS(h) \ FLAGS_SET(le32toh((h)->compatible_flags), HEADER_COMPATIBLE_SEALED_CONTINUOUS) #define`
  - `journal_file_pin_object` (function, line 207) `int journal_file_pin_object(JournalFile *f, Object *o);`
  - `journal_file_read_object_header` (function, line 208) `int journal_file_read_object_header(JournalFile *f, ObjectType type, uint64_t offset, Object *ret);`
  - `journal_file_tail_end_by_pread` (function, line 209) `int journal_file_tail_end_by_pread(JournalFile *f, uint64_t *ret_offset);`
  - `journal_file_tail_end_by_mmap` (function, line 211) `int journal_file_tail_end_by_mmap(JournalFile *f, uint64_t *ret_offset);`
  - `assert` (function, line 214) `assert(f);`
  - `JOURNAL_HEADER_COMPACT` (function, line 216) `return JOURNAL_HEADER_COMPACT(f->header) ? le32toh(o->entry.items.compact[i].object_offset) : le64toh(o->entry.items.regular[i].object_offset);`
  - `journal_file_data_payload` (function, line 227) `int journal_file_data_payload( JournalFile *f, Object *o, uint64_t offset, const char *field, size_t field_length, size_t data_threshold, void **ret_data, size_t *ret_size);`
  - `journal_file_append_object` (function, line 263) `int journal_file_append_object(JournalFile *f, ObjectType type, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_append_entry` (function, line 265) `int journal_file_append_entry( JournalFile *f, const dual_timestamp *ts, const sd_id128_t *boot_id, const struct iovec iovec[], size_t n_iovec, uint64_t *seqnum, sd_id128_t *seqnum_id, Object **ret_ob`
  - `journal_file_find_data_object` (function, line 275) `int journal_file_find_data_object(JournalFile *f, const void *data, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_data_object_with_hash` (function, line 277) `int journal_file_find_data_object_with_hash(JournalFile *f, const void *data, uint64_t size, uint64_t hash, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_field_object` (function, line 278) `int journal_file_find_field_object(JournalFile *f, const void *field, uint64_t size, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_find_field_object_with_hash` (function, line 280) `int journal_file_find_field_object_with_hash(JournalFile *f, const void *field, uint64_t size, uint64_t hash, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_reset_location` (function, line 281) `void journal_file_reset_location(JournalFile *f);`
  - `journal_file_save_location` (function, line 283) `void journal_file_save_location(JournalFile *f, Object *o, uint64_t offset);`
  - `journal_file_next_entry` (function, line 284) `int journal_file_next_entry(JournalFile *f, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_offset` (function, line 285) `int journal_file_move_to_entry_by_offset(JournalFile *f, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_seqnum` (function, line 287) `int journal_file_move_to_entry_by_seqnum(JournalFile *f, uint64_t seqnum, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_realtime` (function, line 288) `int journal_file_move_to_entry_by_realtime(JournalFile *f, uint64_t realtime, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_monotonic` (function, line 289) `int journal_file_move_to_entry_by_monotonic(JournalFile *f, sd_id128_t boot_id, uint64_t monotonic, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_for_data` (function, line 290) `int journal_file_move_to_entry_for_data(JournalFile *f, Object *d, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_offset_for_data` (function, line 292) `int journal_file_move_to_entry_by_offset_for_data(JournalFile *f, Object *d, uint64_t p, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_seqnum_for_data` (function, line 294) `int journal_file_move_to_entry_by_seqnum_for_data(JournalFile *f, Object *d, uint64_t seqnum, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_realtime_for_data` (function, line 295) `int journal_file_move_to_entry_by_realtime_for_data(JournalFile *f, Object *d, uint64_t realtime, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_move_to_entry_by_monotonic_for_data` (function, line 296) `int journal_file_move_to_entry_by_monotonic_for_data(JournalFile *f, Object *d, sd_id128_t boot_id, uint64_t monotonic, direction_t direction, Object **ret_object, uint64_t *ret_offset);`
  - `journal_file_copy_entry` (function, line 297) `int journal_file_copy_entry(JournalFile *from, JournalFile *to, Object *o, uint64_t p, uint64_t *seqnum, sd_id128_t *seqnum_id);`
  - `journal_file_dump` (function, line 299) `void journal_file_dump(JournalFile *f);`
  - `journal_file_print_header` (function, line 301) `void journal_file_print_header(JournalFile *f);`
  - `journal_file_archive` (function, line 302) `int journal_file_archive(JournalFile *f, char **ret_previous_path);`
  - `journal_file_parse_uid_from_filename` (function, line 304) `int journal_file_parse_uid_from_filename(const char *path, uid_t *uid);`
  - `journal_file_dispose` (function, line 305) `int journal_file_dispose(int dir_fd, const char *fname);`
  - `journal_file_post_change` (function, line 307) `void journal_file_post_change(JournalFile *f);`
  - `journal_file_enable_post_change_timer` (function, line 309) `int journal_file_enable_post_change_timer(JournalFile *f, sd_event *e, usec_t t);`
  - `journal_reset_metrics` (function, line 310) `void journal_reset_metrics(JournalMetrics *m);`
  - `journal_metrics_equal` (function, line 312) `bool journal_metrics_equal(const JournalMetrics *x, const JournalMetrics *y);`
  - `journal_file_get_cutoff_realtime_usec` (function, line 313) `int journal_file_get_cutoff_realtime_usec(JournalFile *f, usec_t *ret_from, usec_t *ret_to);`
  - `journal_file_get_cutoff_monotonic_usec` (function, line 315) `int journal_file_get_cutoff_monotonic_usec(JournalFile *f, sd_id128_t boot, usec_t *ret_from, usec_t *ret_to);`
  - `journal_file_rotate_suggested` (function, line 316) `bool journal_file_rotate_suggested(JournalFile *f, usec_t max_file_usec, int log_level);`
  - `journal_file_map_data_hash_table` (function, line 318) `int journal_file_map_data_hash_table(JournalFile *f);`
  - `journal_file_map_field_hash_table` (function, line 320) `int journal_file_map_field_hash_table(JournalFile *f);`
  - `journal_file_hash_data` (function, line 333) `uint64_t journal_file_hash_data(JournalFile *f, const void *data, size_t sz);`
  - `journal_field_valid` (function, line 335) `bool journal_field_valid(const char *p, size_t l, bool allow_protected);`
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 337) `DECLARE_STRING_TABLE_LOOKUP_TO_STRING(journal_object_type, ObjectType);`
  - `journal_file_hash_ops_by_path` (variable, line 137) `extern const struct hash_ops journal_file_hash_ops_by_path;`
  - `ALIGN64` (macro, line 156) `#define ALIGN64(x)`
  - `VALID64` (macro, line 158) `#define VALID64(x)`
  - `OFSfmt` (macro, line 162) `#define OFSfmt`
  - `JOURNAL_HEADER_CONTAINS` (macro, line 178) `#define JOURNAL_HEADER_CONTAINS(h, field)`
  - `JOURNAL_HEADER_SEALED` (macro, line 181) `#define JOURNAL_HEADER_SEALED(h)`
  - `JOURNAL_HEADER_SEALED_CONTINUOUS` (macro, line 184) `#define JOURNAL_HEADER_SEALED_CONTINUOUS(h)`
  - `JOURNAL_HEADER_TAIL_ENTRY_BOOT_ID` (macro, line 187) `#define JOURNAL_HEADER_TAIL_ENTRY_BOOT_ID(h)`
  - `JOURNAL_HEADER_COMPRESSED_XZ` (macro, line 190) `#define JOURNAL_HEADER_COMPRESSED_XZ(h)`
  - `JOURNAL_HEADER_COMPRESSED_LZ4` (macro, line 193) `#define JOURNAL_HEADER_COMPRESSED_LZ4(h)`
  - `JOURNAL_HEADER_COMPRESSED_ZSTD` (macro, line 196) `#define JOURNAL_HEADER_COMPRESSED_ZSTD(h)`
  - `JOURNAL_HEADER_KEYED_HASH` (macro, line 199) `#define JOURNAL_HEADER_KEYED_HASH(h)`
  - `JOURNAL_HEADER_COMPACT` (macro, line 202) `#define JOURNAL_HEADER_COMPACT(h)`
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
  - `LIST_FIELDS` (function, line 26) `LIST_FIELDS(Match, matches);`
  - `LIST_HEAD` (function, line 34) `LIST_HEAD(Match, matches);`
  - `journal_make_match_string` (function, line 130) `char* journal_make_match_string(sd_journal *j);`
  - `journal_print_header` (function, line 132) `void journal_print_header(sd_journal *j);`
  - `journal_get_directories` (function, line 133) `int journal_get_directories(sd_journal *j, char ***ret);`
  - `journal_add_match_pair` (function, line 134) `int journal_add_match_pair(sd_journal *j, const char *field, const char *value);`
  - `journal_add_matchf` (function, line 136) `int journal_add_matchf(sd_journal *j, const char *format, ...) _printf_(2, 3);`
  - `IN_SET` (function, line 144) `return IN_SET(ABS(r), ENOBUFS, /* Field or decompressed field too large */ E2BIG, /* Field too large for pointer width */ EPROTONOSUPPORT);`
  - `JOURNAL_FILES_MAX` (macro, line 8) `#define JOURNAL_FILES_MAX`
  - `JOURNAL_LOG_RATELIMIT` (macro, line 10) `#define JOURNAL_LOG_RATELIMIT`
  - `JOURNAL_FOREACH_DATA_RETVAL` (macro, line 137) `#define JOURNAL_FOREACH_DATA_RETVAL(j, data, l, retval)`
- Depends on: `src/basic/list.h`, `src/basic/time-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/coredump/coredumpctl.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-audit.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-journal/test-journal-match.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/network/networkctl-journal.c`, `src/shared/journal-file-util.c`, `src/shared/journal-util.c`, `src/shared/logs-show.c`

## src/libsystemd/sd-journal/journal-send.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_fd` (function, line 43) `static int journal_fd(void)`
  - `journal_fd_nonblock` (function, line 65) `int journal_fd_nonblock(bool nonblock)`
  - `close_journal_fd` (function, line 75) `void close_journal_fd(void)`
  - `sd_journal_print` (function, line 93) `_public_ int sd_journal_print(int priority, const char *format, ...)`
  - `sd_journal_printv` (function, line 104) `_public_ int sd_journal_printv(int priority, const char *format, va_list ap)`
  - `_printf_` (function, line 145) `_printf_(1, 0) static int fill_iovec_sprintf(
                const char *format,
               ...`
  - `sd_journal_send` (function, line 194) `_public_ int sd_journal_send(const char *format, ...)`
  - `sd_journal_sendv` (function, line 211) `_public_ int sd_journal_sendv(const struct iovec *iov, int n)`
  - `fill_iovec_perror_and_send` (function, line 327) `static int fill_iovec_perror_and_send(const char *message, int skip, struct iovec iov[])`
  - `sd_journal_perror` (function, line 370) `_public_ int sd_journal_perror(const char *message)`
  - `sd_journal_stream_fd_with_namespace` (function, line 376) `_public_ int sd_journal_stream_fd_with_namespace(
                const char *name_space,
       ...`
  - `sd_journal_stream_fd` (function, line 448) `_public_ int sd_journal_stream_fd(const char *identifier, int priority, int level_prefix)`
  - `sd_journal_print_with_location` (function, line 452) `_public_ int sd_journal_print_with_location(int priority, const char *file, const char *line, con...`
  - `sd_journal_printv_with_location` (function, line 463) `_public_ int sd_journal_printv_with_location(int priority, const char *file, const char *line, co...`
  - `sd_journal_send_with_location` (function, line 513) `_public_ int sd_journal_send_with_location(const char *file, const char *line, const char *func, ...`
  - `sd_journal_sendv_with_location` (function, line 541) `_public_ int sd_journal_sendv_with_location(
                const char *file, const char *line,
...`
  - `sd_journal_perror_with_location` (function, line 564) `_public_ int sd_journal_perror_with_location(
                const char *file, const char *line,...`
  - `memcpy` (function, line 34) `memcpy(*_f, "CODE_FUNC=", 10);`
  - `fd_inc_sndbuf` (function, line 54) `fd_inc_sndbuf(fd, SNDBUF_SIZE);`
  - `safe_close` (function, line 59) `safe_close(fd);`
  - `fd_nonblock` (function, line 72) `return fd_nonblock(r, nonblock);`
  - `va_start` (function, line 97) `va_start(ap, format);`
  - `va_end` (function, line 100) `va_end(ap);`
  - `assert_return` (function, line 112) `assert_return(priority >= 0, -EINVAL);`
  - `xsprintf` (function, line 116) `xsprintf(p, "PRIORITY=%i", LOG_PRI(priority));`
  - `va_copy` (function, line 118) `va_copy(aq, ap);`
  - `assert_se` (function, line 130) `assert_se(vsnprintf(buffer + 8, len + 1, format, ap) == len);`
  - `assert` (function, line 156) `assert(ret_iov);`
  - `CLEANUP_ARRAY` (function, line 166) `CLEANUP_ARRAY(iov, n, iovec_array_free);`
  - `VA_FORMAT_ADVANCE` (function, line 179) `VA_FORMAT_ADVANCE(format, ap);`
  - `startswith` (function, line 248) `startswith(iov[i].iov_base, "SYSLOG_IDENTIFIER"));`
  - `assert_cc` (function, line 355) `assert_cc(3 == LOG_ERR);`
  - `TAKE_FD` (function, line 445) `return TAKE_FD(fd);`
  - `ALLOCA_CODE_FUNC` (function, line 503) `ALLOCA_CODE_FUNC(f, func);`
  - `SD_JOURNAL_SUPPRESS_LOCATION` (macro, line 7) `#define SD_JOURNAL_SUPPRESS_LOCATION`
  - `SNDBUF_SIZE` (macro, line 24) `#define SNDBUF_SIZE`
  - `ALLOCA_CODE_FUNC` (macro, line 26) `#define ALLOCA_CODE_FUNC(f, func)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/memfd-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/journal-send.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_fd_nonblock` (function, line 5) `int journal_fd_nonblock(bool nonblock);`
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
  - `vacuum_info_compare` (function, line 34) `static int vacuum_info_compare(const vacuum_info *a, const vacuum_info *b)`
  - `vacuum_info_array_free` (function, line 51) `static void vacuum_info_array_free(vacuum_info *list, size_t n)`
  - `patch_realtime` (function, line 61) `static void patch_realtime(
                int fd,
                const char *fn,
             ...`
  - `journal_file_empty` (function, line 97) `static int journal_file_empty(int dir_fd, const char *name)`
  - `journal_directory_vacuum` (function, line 128) `int journal_directory_vacuum(
                const char *directory,
                uint64_t max...`
  - `FOREACH_DIRENT_ALL` (function, line 157) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `strcmp` (function, line 48) `return strcmp(a->filename, b->filename);`
  - `FOREACH_ARRAY` (function, line 55) `FOREACH_ARRAY(i, list, n) free(i->filename);`
  - `free` (function, line 58) `free(list);`
  - `assert` (function, line 72) `assert(fd >= 0);`
  - `CLEANUP_ARRAY` (function, line 143) `CLEANUP_ARRAY(list, n_list, vacuum_info_array_free);`
  - `log_debug_errno` (function, line 168) `log_debug_errno(errno, "Failed to stat file %s while vacuuming, ignoring: %m", de->d_name);`
  - `log_debug` (function, line 251) `log_debug("Not vacuuming unknown file %s.", de->d_name);`
  - `log_full` (function, line 265) `log_full(verbose ? LOG_INFO : LOG_DEBUG, "Deleted empty archived journal %s/%s (%s).", directory, p, FORMAT_BYTES(size));`
  - `log_ratelimit_warning_errno` (function, line 271) `log_ratelimit_warning_errno(r, JOURNAL_LOG_RATELIMIT, "Failed to delete empty archived journal %s/%s: %m", directory, p);`
  - `typesafe_qsort` (function, line 294) `typesafe_qsort(list, n_list, vacuum_info_compare);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log-ratelimit.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/xattr-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/systemd/sd-id128.h`

## src/libsystemd/sd-journal/journal-vacuum.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_directory_vacuum` (function, line 5) `int journal_directory_vacuum(const char *directory, uint64_t max_use, uint64_t n_max_files, usec_t max_retention_usec, usec_t *oldest_usec, bool verbose);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/journal-remote/journal-remote-write.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal.c`

## src/libsystemd/sd-journal/journal-verify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `draw_progress` (function, line 21) `static void draw_progress(uint64_t p, usec_t *last_usec)`
  - `scale_progress` (function, line 63) `static uint64_t scale_progress(uint64_t scale, uint64_t p, uint64_t m)`
  - `flush_progress` (function, line 74) `static void flush_progress(void)`
  - `hash_payload` (function, line 111) `static int hash_payload(JournalFile *f, Object *o, uint64_t offset, const uint8_t *src, uint64_t ...`
  - `journal_file_object_verify` (function, line 140) `static int journal_file_object_verify(JournalFile *f, uint64_t offset, Object *o)`
  - `write_uint64` (function, line 384) `static int write_uint64(FILE *fp, uint64_t p)`
  - `contains_uint64` (function, line 391) `static int contains_uint64(MMapFileDescriptor *f, uint64_t n, uint64_t p)`
  - `verify_data` (function, line 424) `static int verify_data(
                JournalFile *f,
                Object *o, uint64_t p,
  ...`
  - `verify_data_hash_table` (function, line 526) `static int verify_data_hash_table(
                JournalFile *f,
                MMapFileDescri...`
  - `data_object_in_hash_table` (function, line 602) `static int data_object_in_hash_table(JournalFile *f, uint64_t hash, uint64_t p)`
  - `verify_entry` (function, line 634) `static int verify_entry(
                JournalFile *f,
                Object *o, uint64_t p,
 ...`
  - `verify_entry_array` (function, line 692) `static int verify_entry_array(
                JournalFile *f,
                MMapFileDescriptor...`
  - `verify_hash_table` (function, line 774) `static int verify_hash_table(
                Object *o, uint64_t p, uint64_t *n_hash_tables, uin...`
  - `journal_file_verify` (function, line 811) `int journal_file_verify(
                JournalFile *f,
                const char *key,
       ...`
  - `fputs` (function, line 40) `fputs("\r", stdout);`
  - `printf` (function, line 54) `printf(" %3"PRIu64"%%", 100U * p / 65535U);`
  - `fflush` (function, line 60) `fflush(stdout);`
  - `putchar` (function, line 82) `putchar('\r');`
  - `log_debug` (function, line 94) `log_debug(OFSfmt": " _fmt, _offset, ##__VA_ARGS__);`
  - `log_warning` (function, line 99) `log_warning(OFSfmt": " _fmt, _offset, ##__VA_ARGS__);`
  - `log_error` (function, line 104) `log_error(OFSfmt": " _fmt, (uint64_t)_offset, ##__VA_ARGS__);`
  - `log_error_errno` (function, line 109) `log_error_errno(error, OFSfmt": " _fmt, (uint64_t)_offset, ##__VA_ARGS__);`
  - `assert` (function, line 115) `assert(o);`
  - `error_errno` (function, line 129) `error_errno(offset, r, "%s decompression failed: %m", compression_to_string(c));`
  - `error` (function, line 152) `error(offset, "Found compressed object of type %s that isn't of type data, which is not allowed.", journal_object_type_to_string(o->object.type));`
  - `le64toh` (function, line 181) `le64toh(o->object.size) - journal_file_data_payload_offset(f), &h2);`
  - `debug` (function, line 1159) `debug(p, "Checking tag %"PRIu64"...", le64toh(o->tag.seqnum));`
  - `mmap_cache_fd_free` (function, line 1400) `mmap_cache_fd_free(cache_data_fd);`
  - `debug` (macro, line 91) `#define debug(_offset, _fmt, ...)`
  - `warning` (macro, line 96) `#define warning(_offset, _fmt, ...)`
  - `error` (macro, line 101) `#define error(_offset, _fmt, ...)`
  - `error_errno` (macro, line 106) `#define error_errno(_offset, error, _fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/compress.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/gcrypt-util.h`, `src/basic/log.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-verify.h`

## src/libsystemd/sd-journal/journal-verify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `journal_file_verify` (function, line 5) `int journal_file_verify(JournalFile *f, const char *key, usec_t *first_contained, usec_t *last_validated, usec_t *last_contained, bool show_progress);`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`
- Imported by: `src/journal/journalctl-misc.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/test-journal-verify.c`

## src/libsystemd/sd-journal/lookup3.c
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-lookup3-public-domain
- Language: c
- Symbols:
  - `jenkins_hashlittle` (function, line 290) `uint32_t jenkins_hashlittle( const void *key, size_t length, uint32_t initval)`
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
  - `driver5` (function, line 965) `void driver5()`
  - `main` (function, line 986) `int main()`
  - `mix` (function, line 32) `mix(a,b,c);`
  - `final` (function, line 36) `final(a,b,c);`
  - `key` (function, line 267) `k : the key (the unaligned variable-length array of bytes) length : the length of the key, counting by bytes initval : can be any 4-byte value Returns a 32-bit value. Every bit of the key affects ever`
  - `time` (function, line 774) `time(&a);`
  - `printf` (function, line 797) `printf("No more than %d trials should ever be needed \n",MAXPAIR/2);`
  - `hashlittle2` (function, line 915) `hashlittle2(q, sizeof(q), &i, &j);`
  - `hashword2` (function, line 922) `hashword2(&len, 1, &i, &j);`
  - `RUNNING_ON_VALGRIND` (macro, line 10) `#  define RUNNING_ON_VALGRIND`
  - `HASH_LITTLE_ENDIAN` (macro, line 65) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 66) `# define HASH_BIG_ENDIAN`
  - `HASH_LITTLE_ENDIAN` (macro, line 70) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 71) `# define HASH_BIG_ENDIAN`
  - `HASH_LITTLE_ENDIAN` (macro, line 73) `# define HASH_LITTLE_ENDIAN`
  - `HASH_BIG_ENDIAN` (macro, line 74) `# define HASH_BIG_ENDIAN`
  - `hashsize` (macro, line 76) `#define hashsize(n)`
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
  - `jenkins_hash64` (function, line 13) `static inline uint64_t jenkins_hash64(const void *data, size_t length)`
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
  - `mmap_cache_new` (function, line 81) `MMapCache* mmap_cache_new(void)`
  - `window_unlink` (function, line 95) `static Window* window_unlink(Window *w)`
  - `window_invalidate` (function, line 117) `static void window_invalidate(Window *w)`
  - `window_free` (function, line 131) `static Window* window_free(Window *w)`
  - `window_matches` (function, line 141) `static bool window_matches(Window *w, MMapFileDescriptor *f, uint64_t offset, size_t size)`
  - `window_matches_by_addr` (function, line 151) `static bool window_matches_by_addr(Window *w, MMapFileDescriptor *f, void *addr, size_t size)`
  - `window_add` (function, line 161) `static Window* window_add(MMapFileDescriptor *f, uint64_t offset, size_t size, void *ptr)`
  - `category_detach_window` (function, line 185) `static void category_detach_window(MMapCache *m, MMapCacheCategory c)`
  - `category_attach_window` (function, line 213) `static void category_attach_window(MMapCache *m, MMapCacheCategory c, Window *w)`
  - `mmap_cache_free` (function, line 236) `static MMapCache* mmap_cache_free(MMapCache *m)`
  - `mmap_try_harder` (function, line 254) `static int mmap_try_harder(MMapFileDescriptor *f, void *addr, int flags, uint64_t offset, size_t ...`
  - `add_mmap` (function, line 279) `static int add_mmap(
                MMapFileDescriptor *f,
                uint64_t offset,
    ...`
  - `mmap_cache_fd_get` (function, line 337) `int mmap_cache_fd_get(
                MMapFileDescriptor *f,
                MMapCacheCategory c...`
  - `LIST_FOREACH` (function, line 369) `LIST_FOREACH(windows, i, f->windows)
                if (window_matches(i, f, offset, size))`
  - `mmap_cache_fd_pin` (function, line 391) `int mmap_cache_fd_pin(
                MMapFileDescriptor *f,
                MMapCacheCategory c...`
  - `LIST_FOREACH` (function, line 416) `LIST_FOREACH(windows, i, f->windows)
                if (window_matches_by_addr(i, f, addr, size))`
  - `mmap_cache_stats_log_debug` (function, line 434) `void mmap_cache_stats_log_debug(MMapCache *m)`
  - `mmap_cache_process_sigbus` (function, line 441) `static void mmap_cache_process_sigbus(MMapCache *m)`
  - `HASHMAP_FOREACH` (function, line 463) `HASHMAP_FOREACH(f, m->fds)`
  - `LIST_FOREACH` (function, line 464) `LIST_FOREACH(windows, w, f->windows)
                                if (window_matches_by_addr(w...`
  - `HASHMAP_FOREACH` (function, line 486) `HASHMAP_FOREACH(f, m->fds)`
  - `mmap_cache_fd_got_sigbus` (function, line 495) `bool mmap_cache_fd_got_sigbus(MMapFileDescriptor *f)`
  - `mmap_cache_add_fd` (function, line 503) `int mmap_cache_add_fd(MMapCache *m, int fd, int prot, MMapFileDescriptor **ret)`
  - `mmap_cache_fd_free` (function, line 543) `MMapFileDescriptor* mmap_cache_fd_free(MMapFileDescriptor *f)`
  - `mmap_cache_fd_cache` (function, line 563) `MMapCache* mmap_cache_fd_cache(MMapFileDescriptor *f)`
  - `LIST_FIELDS` (function, line 40) `LIST_FIELDS(Window, windows);`
  - `LIST_HEAD` (function, line 51) `LIST_HEAD(Window, windows);`
  - `assert` (function, line 97) `assert(w);`
  - `LIST_REMOVE` (function, line 107) `LIST_REMOVE(unused, m->unused, w);`
  - `assert_se` (function, line 127) `assert_se(mmap(w->ptr, w->size, w->fd->prot, MAP_PRIVATE|MAP_ANONYMOUS|MAP_FIXED, -1, 0) == w->ptr);`
  - `mfree` (function, line 138) `return mfree(w);`
  - `LIST_PREPEND` (function, line 182) `return LIST_PREPEND(windows, f->windows, w);`
  - `hashmap_free` (function, line 245) `hashmap_free(m->fds);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 252) `DEFINE_TRIVIAL_REF_UNREF_FUNC(MMapCache, mmap_cache, mmap_cache_free);`
  - `log_debug` (function, line 437) `log_debug("mmap cache statistics: %u category cache hit, %u window list hit, %u miss, %u files, %u windows, %u unused", m->n_category_cache_hit, m->n_window_list_hit, m->n_missed, hashmap_size(m->fds)`
  - `log_error_errno` (function, line 458) `log_error_errno(r, "SIGBUS handling failed: %m");`
  - `abort` (function, line 459) `abort();`
  - `log_error` (function, line 476) `log_error("Unknown SIGBUS page, aborting.");`
  - `TAKE_PTR` (function, line 539) `TAKE_PTR(f);`
  - `ASSERT_PTR` (function, line 566) `return ASSERT_PTR(f->cache);`
  - `WINDOW_IS_UNUSED` (macro, line 29) `#define WINDOW_IS_UNUSED(w)`
  - `WINDOWS_MIN` (macro, line 71) `#define WINDOWS_MIN`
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
  - `type_to_category` (function, line 26) `static inline MMapCacheCategory type_to_category(ObjectType type)`
  - `assert_cc` (function, line 24) `assert_cc((int) _OBJECT_TYPE_MAX < (int) _MMAP_CACHE_CATEGORY_MAX);`
  - `mmap_cache_new` (function, line 30) `MMapCache* mmap_cache_new(void);`
  - `mmap_cache_fd_get` (function, line 34) `int mmap_cache_fd_get( MMapFileDescriptor *f, MMapCacheCategory c, bool keep_always, uint64_t offset, size_t size, struct stat *st, void **ret);`
  - `mmap_cache_fd_pin` (function, line 43) `int mmap_cache_fd_pin( MMapFileDescriptor *f, MMapCacheCategory c, void *addr, size_t size);`
  - `mmap_cache_add_fd` (function, line 49) `int mmap_cache_add_fd(MMapCache *m, int fd, int prot, MMapFileDescriptor **ret);`
  - `mmap_cache_fd_cache` (function, line 51) `MMapCache* mmap_cache_fd_cache(MMapFileDescriptor *f);`
  - `mmap_cache_fd_free` (function, line 52) `MMapFileDescriptor* mmap_cache_fd_free(MMapFileDescriptor *f);`
  - `mmap_cache_stats_log_debug` (function, line 53) `void mmap_cache_stats_log_debug(MMapCache *m);`
  - `mmap_cache_fd_got_sigbus` (function, line 55) `bool mmap_cache_fd_got_sigbus(MMapFileDescriptor *f);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`, `src/libsystemd/sd-journal/journal-def.h`
- Imported by: `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-mmap-cache.c`

## src/libsystemd/sd-journal/sd-journal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_put_error` (function, line 60) `static int journal_put_error(sd_journal *j, int r, const char *path)`
  - `detach_location` (function, line 93) `static void detach_location(sd_journal *j)`
  - `init_location` (function, line 105) `static void init_location(Location *l, LocationType type, JournalFile *f, Object *o)`
  - `set_location` (function, line 125) `static void set_location(sd_journal *j, JournalFile *f, Object *o)`
  - `match_is_valid` (function, line 140) `static int match_is_valid(const void *data, size_t size)`
  - `same_field` (function, line 169) `static bool same_field(const void *_a, size_t s, const void *_b, size_t t)`
  - `match_new` (function, line 184) `static Match *match_new(Match *p, MatchType t)`
  - `match_free` (function, line 202) `static Match *match_free(Match *m)`
  - `match_free_if_empty` (function, line 215) `static Match *match_free_if_empty(Match *m)`
  - `sd_journal_add_match` (function, line 222) `_public_ int sd_journal_add_match(sd_journal *j, const void *data, size_t size)`
  - `LIST_FOREACH` (function, line 272) `LIST_FOREACH(matches, l3, j->level2->matches)`
  - `LIST_FOREACH` (function, line 275) `LIST_FOREACH(matches, l4, l3->matches)`
  - `journal_add_match_pair` (function, line 326) `int journal_add_match_pair(sd_journal *j, const char *field, const char *value)`
  - `journal_add_matchf` (function, line 340) `int journal_add_matchf(sd_journal *j, const char *format, ...)`
  - `sd_journal_add_conjunction` (function, line 357) `_public_ int sd_journal_add_conjunction(sd_journal *j)`
  - `sd_journal_add_disjunction` (function, line 376) `_public_ int sd_journal_add_disjunction(sd_journal *j)`
  - `match_make_string` (function, line 396) `static char *match_make_string(Match *m)`
  - `LIST_FOREACH` (function, line 406) `LIST_FOREACH(matches, i, m->matches)`
  - `journal_make_match_string` (function, line 428) `char* journal_make_match_string(sd_journal *j)`
  - `sd_journal_flush_matches` (function, line 434) `_public_ void sd_journal_flush_matches(sd_journal *j)`
  - `newest_by_boot_id_compare` (function, line 446) `static int newest_by_boot_id_compare(const NewestByBootId *a, const NewestByBootId *b)`
  - `journal_file_unlink_newest_by_boot_id` (function, line 450) `static void journal_file_unlink_newest_by_boot_id(sd_journal *j, JournalFile *f)`
  - `journal_clear_newest_by_boot_id` (function, line 469) `static void journal_clear_newest_by_boot_id(sd_journal *j)`
  - `FOREACH_ARRAY` (function, line 471) `FOREACH_ARRAY(i, j->newest_by_boot_id, j->n_newest_by_boot_id)`
  - `journal_file_newest_monotonic_compare` (function, line 483) `static int journal_file_newest_monotonic_compare(const void *a, const void *b)`
  - `journal_file_reshuffle_newest_by_boot_id` (function, line 489) `static int journal_file_reshuffle_newest_by_boot_id(sd_journal *j, JournalFile *f)`
  - `journal_file_find_newest_for_boot_id` (function, line 539) `static int journal_file_find_newest_for_boot_id(
                sd_journal *j,
                s...`
  - `compare_boot_ids` (function, line 587) `static int compare_boot_ids(sd_journal *j, sd_id128_t a, sd_id128_t b)`
  - `compare_with_location` (function, line 606) `static int compare_with_location(
                sd_journal *j,
                const JournalFil...`
  - `next_for_match` (function, line 665) `static int next_for_match(
                sd_journal *j,
                Match *m,
             ...`
  - `LIST_FOREACH` (function, line 702) `LIST_FOREACH(matches, i, m->matches)`
  - `LIST_LOOP_BUT_ONE` (function, line 734) `LIST_LOOP_BUT_ONE(matches, i, m->matches, last_moved)`
  - `move_by_boot_for_data` (function, line 763) `static int move_by_boot_for_data(
                sd_journal *j,
                JournalFile *f,
...`
  - `find_location_for_match` (function, line 812) `static int find_location_for_match(
                sd_journal *j,
                Match *m,
    ...`
  - `LIST_FOREACH` (function, line 871) `LIST_FOREACH(matches, i, m->matches)`
  - `LIST_FOREACH` (function, line 908) `LIST_FOREACH(matches, i, m->matches)`
  - `find_location_with_matches` (function, line 923) `static int find_location_with_matches(
                sd_journal *j,
                JournalFile...`
  - `next_with_matches` (function, line 975) `static int next_with_matches(
                sd_journal *j,
                JournalFile *f,
    ...`
  - `next_beyond_location` (function, line 998) `static int next_beyond_location(sd_journal *j, JournalFile *f, direction_t direction)`
  - `compare_locations` (function, line 1075) `static int compare_locations(sd_journal *j, JournalFile *af, JournalFile *bf)`
  - `real_journal_next` (function, line 1123) `static int real_journal_next(sd_journal *j, direction_t direction)`
  - `FOREACH_ARRAY` (function, line 1137) `FOREACH_ARRAY(_f, files, n_files)`
  - `sd_journal_next` (function, line 1174) `_public_ int sd_journal_next(sd_journal *j)`
  - `sd_journal_previous` (function, line 1178) `_public_ int sd_journal_previous(sd_journal *j)`
  - `sd_journal_step_one` (function, line 1182) `_public_ int sd_journal_step_one(sd_journal *j, int advanced)`
  - `real_journal_next_skip` (function, line 1192) `static int real_journal_next_skip(sd_journal *j, direction_t direction, uint64_t skip)`
  - `sd_journal_next_skip` (function, line 1226) `_public_ int sd_journal_next_skip(sd_journal *j, uint64_t skip)`
  - `sd_journal_previous_skip` (function, line 1230) `_public_ int sd_journal_previous_skip(sd_journal *j, uint64_t skip)`
  - `sd_journal_get_cursor` (function, line 1234) `_public_ int sd_journal_get_cursor(sd_journal *j, char **ret)`
  - `sd_journal_seek_cursor` (function, line 1262) `_public_ int sd_journal_seek_cursor(sd_journal *j, const char *cursor)`
  - `sd_journal_test_cursor` (function, line 1365) `_public_ int sd_journal_test_cursor(sd_journal *j, const char *cursor)`
  - `sd_journal_seek_monotonic_usec` (function, line 1446) `_public_ int sd_journal_seek_monotonic_usec(sd_journal *j, sd_id128_t boot_id, uint64_t usec)`
  - `sd_journal_seek_realtime_usec` (function, line 1462) `_public_ int sd_journal_seek_realtime_usec(sd_journal *j, uint64_t usec)`
  - `sd_journal_seek_head` (function, line 1477) `_public_ int sd_journal_seek_head(sd_journal *j)`
  - `sd_journal_seek_tail` (function, line 1490) `_public_ int sd_journal_seek_tail(sd_journal *j)`
  - `check_network` (function, line 1503) `static void check_network(sd_journal *j, int fd)`
  - `file_has_type_prefix` (function, line 1512) `static bool file_has_type_prefix(const char *prefix, const char *filename)`
  - `file_type_wanted` (function, line 1523) `static bool file_type_wanted(int flags, const char *filename)`
  - `path_has_prefix` (function, line 1555) `static bool path_has_prefix(sd_journal *j, const char *path, const char *prefix)`
  - `track_file_disposition` (function, line 1566) `static void track_file_disposition(sd_journal *j, JournalFile *f)`
  - `add_any_file` (function, line 1576) `static int add_any_file(
                sd_journal *j,
                int fd,
                c...`
  - `journal_get_directories` (function, line 1695) `int journal_get_directories(sd_journal *j, char ***ret)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 1707) `ORDERED_HASHMAP_FOREACH_KEY(f, p, j->files)`
  - `add_file_by_name` (function, line 1730) `static int add_file_by_name(
                sd_journal *j,
                const char *prefix,
 ...`
  - `remove_file_by_name` (function, line 1754) `static int remove_file_by_name(
                sd_journal *j,
                const char *prefix...`
  - `remove_file_real` (function, line 1778) `static void remove_file_real(sd_journal *j, JournalFile *f)`
  - `dirname_is_machine_id` (function, line 1812) `static int dirname_is_machine_id(const char *fn)`
  - `dirname_has_namespace` (function, line 1841) `static int dirname_has_namespace(const char *fn, const char *namespace)`
  - `dirent_is_journal_file` (function, line 1866) `static bool dirent_is_journal_file(const struct dirent *de)`
  - `dirent_is_journal_subdir` (function, line 1878) `static bool dirent_is_journal_subdir(const struct dirent *de)`
  - `directory_open` (function, line 1900) `static int directory_open(sd_journal *j, const char *path, DIR **ret)`
  - `directory_free` (function, line 1920) `static Directory* directory_free(Directory *d)`
  - `add_directory_impl` (function, line 1964) `static int add_directory_impl(sd_journal *j, const char *path, bool is_root, Directory **ret)`
  - `directory_enumerate` (function, line 2016) `static void directory_enumerate(sd_journal *j, Directory *m, DIR *d)`
  - `FOREACH_DIRENT_ALL` (function, line 2021) `FOREACH_DIRENT_ALL(de, d, goto fail)`
  - `directory_watch` (function, line 2034) `static void directory_watch(sd_journal *j, Directory *m, int fd, uint32_t mask)`
  - `add_directory` (function, line 2066) `static int add_directory(
                sd_journal *j,
                const char *prefix,
    ...`
  - `add_root_directory` (function, line 2135) `static int add_root_directory(sd_journal *j, const char *p, bool missing_ok)`
  - `add_search_paths` (function, line 2214) `static int add_search_paths(sd_journal *j)`
  - `add_current_paths` (function, line 2234) `static int add_current_paths(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 2243) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `allocate_inotify` (function, line 2259) `static int allocate_inotify(sd_journal *j)`
  - `journal_new` (function, line 2271) `static sd_journal *journal_new(int flags, const char *path, const char *namespace)`
  - `sd_journal_open_namespace` (function, line 2326) `_public_ int sd_journal_open_namespace(sd_journal **ret, const char *name_space, int flags)`
  - `sd_journal_open` (function, line 2345) `_public_ int sd_journal_open(sd_journal **ret, int flags)`
  - `sd_journal_open_container` (function, line 2354) `_public_ int sd_journal_open_container(sd_journal **ret, const char *machine, int flags)`
  - `sd_journal_open_directory` (function, line 2400) `_public_ int sd_journal_open_directory(sd_journal **ret, const char *path, int flags)`
  - `sd_journal_open_files` (function, line 2426) `_public_ int sd_journal_open_files(sd_journal **ret, const char **paths, int flags)`
  - `STRV_FOREACH` (function, line 2437) `STRV_FOREACH(path, paths)`
  - `sd_journal_open_directory_fd` (function, line 2456) `_public_ int sd_journal_open_directory_fd(sd_journal **ret, int fd, int flags)`
  - `sd_journal_open_files_fd` (function, line 2495) `_public_ int sd_journal_open_files_fd(sd_journal **ret, int fds[], unsigned n_fds, int flags)`
  - `sd_journal_close` (function, line 2545) `_public_ void sd_journal_close(sd_journal *j)`
  - `journal_file_read_tail_timestamp` (function, line 2583) `static int journal_file_read_tail_timestamp(sd_journal *j, JournalFile *f)`
  - `sd_journal_get_realtime_usec` (function, line 2689) `_public_ int sd_journal_get_realtime_usec(sd_journal *j, uint64_t *ret)`
  - `sd_journal_get_monotonic_usec` (function, line 2717) `_public_ int sd_journal_get_monotonic_usec(sd_journal *j, uint64_t *ret_monotonic, sd_id128_t *re...`
  - `sd_journal_get_seqnum` (function, line 2758) `_public_ int sd_journal_get_seqnum(
                sd_journal *j,
                uint64_t *ret_...`
  - `field_is_valid` (function, line 2789) `static bool field_is_valid(const char *field)`
  - `sd_journal_get_data` (function, line 2815) `_public_ int sd_journal_get_data(sd_journal *j, const char *field, const void **ret_data, size_t ...`
  - `sd_journal_enumerate_data` (function, line 2867) `_public_ int sd_journal_enumerate_data(sd_journal *j, const void **ret_data, size_t *ret_size)`
  - `sd_journal_enumerate_available_data` (function, line 2914) `_public_ int sd_journal_enumerate_available_data(sd_journal *j, const void **ret_data, size_t *re...`
  - `sd_journal_restart_data` (function, line 2927) `_public_ void sd_journal_restart_data(sd_journal *j)`
  - `reiterate_all_paths` (function, line 2934) `static int reiterate_all_paths(sd_journal *j)`
  - `sd_journal_get_fd` (function, line 2952) `_public_ int sd_journal_get_fd(sd_journal *j)`
  - `sd_journal_get_events` (function, line 2979) `_public_ int sd_journal_get_events(sd_journal *j)`
  - `sd_journal_get_timeout` (function, line 2993) `_public_ int sd_journal_get_timeout(sd_journal *j, uint64_t *timeout_usec)`
  - `process_q_overflow` (function, line 3017) `static void process_q_overflow(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3033) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `HASHMAP_FOREACH` (function, line 3042) `HASHMAP_FOREACH(m, j->directories_by_path)`
  - `process_inotify_event` (function, line 3057) `static void process_inotify_event(sd_journal *j, const struct inotify_event *e)`
  - `determine_change` (function, line 3106) `static int determine_change(sd_journal *j)`
  - `sd_journal_process` (function, line 3117) `_public_ int sd_journal_process(sd_journal *j)`
  - `sd_journal_wait` (function, line 3150) `_public_ int sd_journal_wait(sd_journal *j, uint64_t timeout_usec)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3169) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_cutoff_realtime_usec` (function, line 3202) `_public_ int sd_journal_get_cutoff_realtime_usec(sd_journal *j, uint64_t *from, uint64_t *to)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3213) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_cutoff_monotonic_usec` (function, line 3242) `_public_ int sd_journal_get_cutoff_monotonic_usec(
                sd_journal *j,
               ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3257) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `journal_print_header` (function, line 3286) `void journal_print_header(sd_journal *j)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3292) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_get_usage` (function, line 3302) `_public_ int sd_journal_get_usage(sd_journal *j, uint64_t *ret_bytes)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3310) `ORDERED_HASHMAP_FOREACH(f, j->files)`
  - `sd_journal_query_unique` (function, line 3331) `_public_ int sd_journal_query_unique(sd_journal *j, const char *field)`
  - `sd_journal_enumerate_unique` (function, line 3351) `_public_ int sd_journal_enumerate_unique(
                sd_journal *j,
                const vo...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3439) `ORDERED_HASHMAP_FOREACH(of, j->files)`
  - `sd_journal_enumerate_available_unique` (function, line 3471) `_public_ int sd_journal_enumerate_available_unique(sd_journal *j, const void **ret_data, size_t *...`
  - `sd_journal_restart_unique` (function, line 3485) `_public_ void sd_journal_restart_unique(sd_journal *j)`
  - `sd_journal_enumerate_fields` (function, line 3494) `_public_ int sd_journal_enumerate_fields(sd_journal *j, const char **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 3592) `ORDERED_HASHMAP_FOREACH(of, j->files)`
  - `sd_journal_restart_fields` (function, line 3636) `_public_ void sd_journal_restart_fields(sd_journal *j)`
  - `sd_journal_reliable_fd` (function, line 3646) `_public_ int sd_journal_reliable_fd(sd_journal *j)`
  - `lookup_field` (function, line 3653) `static char *lookup_field(const char *field, void *userdata)`
  - `sd_journal_get_catalog` (function, line 3671) `_public_ int sd_journal_get_catalog(sd_journal *j, char **ret)`
  - `sd_journal_get_catalog_for_message_id` (function, line 3707) `_public_ int sd_journal_get_catalog_for_message_id(sd_id128_t id, char **ret)`
  - `sd_journal_set_data_threshold` (function, line 3713) `_public_ int sd_journal_set_data_threshold(sd_journal *j, size_t sz)`
  - `sd_journal_get_data_threshold` (function, line 3721) `_public_ int sd_journal_get_data_threshold(sd_journal *j, size_t *sz)`
  - `sd_journal_has_runtime_files` (function, line 3730) `_public_ int sd_journal_has_runtime_files(sd_journal *j)`
  - `sd_journal_has_persistent_files` (function, line 3736) `_public_ int sd_journal_has_persistent_files(sd_journal *j)`
  - `DEFINE_PRIVATE_ORIGIN_ID_HELPERS` (function, line 54) `DEFINE_PRIVATE_ORIGIN_ID_HELPERS(sd_journal, journal);`
  - `TAKE_PTR` (function, line 89) `TAKE_PTR(copy);`
  - `assert` (function, line 96) `assert(j);`
  - `assert_not_reached` (function, line 181) `assert_not_reached();`
  - `free` (function, line 211) `free(m->data);`
  - `mfree` (function, line 213) `return mfree(m);`
  - `assert_return` (function, line 226) `assert_return(j, -EINVAL);`
  - `va_start` (function, line 348) `va_start(ap, format);`
  - `va_end` (function, line 351) `va_end(ap);`
  - `id128_compare_func` (function, line 448) `return id128_compare_func(&a->boot_id, &b->boot_id);`
  - `assert_se` (function, line 463) `assert_se(prioq_remove(found->prioq, f, &f->newest_boot_id_prioq_idx) > 0);`
  - `prioq_free` (function, line 476) `prioq_free(i->prioq);`
  - `prioq_reshuffle` (function, line 507) `prioq_reshuffle(found->prioq, f, &f->newest_boot_id_prioq_idx);`
  - `typesafe_qsort` (function, line 533) `typesafe_qsort(j->newest_by_boot_id, j->n_newest_by_boot_id, newest_by_boot_id_compare);`
  - `CMP` (function, line 603) `return CMP(x->newest_realtime_usec, y->newest_realtime_usec);`
  - `journal_file_move_to_entry_by_offset_for_data` (function, line 696) `return journal_file_move_to_entry_by_offset_for_data(f, d, after_offset, direction, ret, ret_offset);`
  - `journal_file_move_to_entry_for_data` (function, line 864) `return journal_file_move_to_entry_for_data(f, d, direction, ret, ret_offset);`
  - `journal_file_next_entry` (function, line 970) `return journal_file_next_entry(f, p, direction, ret, ret_offset);`
  - `journal_file_save_location` (function, line 1028) `journal_file_save_location(f, c, cp);`
  - `log_debug_errno` (function, line 1144) `log_debug_errno(r, "Can't iterate through %s, ignoring: %m", f->path);`
  - `STR_IN_SET` (function, line 1519) `return STR_IN_SET(filename, full, tilded) || startswith(filename, atted);`
  - `xsprintf` (function, line 1536) `xsprintf(prefix, "user-" UID_FMT, getuid());`
  - `path_startswith` (function, line 1563) `return path_startswith(path, prefix);`
  - `TAKE_FD` (function, line 1676) `TAKE_FD(our_fd);`
  - `log_debug` (function, line 1686) `log_debug("File %s added.", f->path);`
  - `sd_id128_equal` (function, line 1838) `return sd_id128_equal(id, machine);`
  - `id128_is_valid` (function, line 1858) `return id128_is_valid(k);`
  - `endswith` (function, line 1874) `return endswith(de->d_name, ".journal") || endswith(de->d_name, ".journal~");`
  - `log_namespace_name_valid` (function, line 1897) `return log_namespace_name_valid(e + 1);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1946) `DEFINE_TRIVIAL_CLEANUP_FUNC(Directory*, directory_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 1948) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( directories_by_path_hash_ops, char, path_hash_func, path_compare, Directory, directory_free);`
  - `rewinddir` (function, line 2186) `rewinddir(d);`
  - `NULSTR_FOREACH` (function, line 2225) `NULSTR_FOREACH(p, search_paths) (void) add_root_directory(j, p, true);`
  - `SET_FLAG` (function, line 2486) `SET_FLAG(j->flags, SD_JOURNAL_TAKE_DIRECTORY_FD, take_fd);`
  - `ordered_hashmap_free` (function, line 2557) `ordered_hashmap_free(j->files);`
  - `iterated_cache_free` (function, line 2559) `iterated_cache_free(j->files_cache);`
  - `hashmap_free` (function, line 2560) `hashmap_free(j->directories_by_path);`
  - `safe_close` (function, line 2566) `safe_close(j->inotify_fd);`
  - `set_free` (function, line 2573) `set_free(j->exclude_syslog_identifiers);`
  - `FOREACH_INOTIFY_EVENT` (function, line 3145) `FOREACH_INOTIFY_EVENT(e, buffer, l) process_inotify_event(j, e);`
  - `journal_file_print_header` (function, line 3298) `journal_file_print_header(f);`
  - `memcpy` (function, line 3625) `memcpy(j->fields_buffer, o->field.payload, sz);`
  - `strndup` (function, line 3668) `return strndup((const char*) data + d, size - d);`
  - `catalog_get` (function, line 3710) `return catalog_get(CATALOG_DATABASE, id, ret);`
  - `JOURNAL_FILES_RECHECK_USEC` (macro, line 46) `#define JOURNAL_FILES_RECHECK_USEC`
  - `REPLACE_VAR_MAX` (macro, line 51) `#define REPLACE_VAR_MAX`
  - `DEFAULT_DATA_THRESHOLD` (macro, line 52) `#define DEFAULT_DATA_THRESHOLD`
  - `OPEN_ALLOWED_FLAGS` (macro, line 2317) `#define OPEN_ALLOWED_FLAGS`
  - `OPEN_CONTAINER_ALLOWED_FLAGS` (macro, line 2349) `#define OPEN_CONTAINER_ALLOWED_FLAGS`
  - `OPEN_DIRECTORY_ALLOWED_FLAGS` (macro, line 2394) `#define OPEN_DIRECTORY_ALLOWED_FLAGS`
  - `OPEN_FILES_ALLOWED_FLAGS` (macro, line 2423) `#define OPEN_FILES_ALLOWED_FLAGS`
  - `OPEN_DIRECTORY_FD_ALLOWED_FLAGS` (macro, line 2449) `#define OPEN_DIRECTORY_FD_ALLOWED_FLAGS`
  - `OPEN_FILES_FD_ALLOWED_FLAGS` (macro, line 2492) `#define OPEN_FILES_FD_ALLOWED_FLAGS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/hostname-util.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/origin-id.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/replace-var.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/time-util.h`, `src/basic/uid-classification.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-journal/catalog.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/lookup3.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-audit-type.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_audit_label` (function, line 8) `static void print_audit_label(int i)`
  - `TEST` (function, line 16) `TEST(audit_type)`
  - `printf` (function, line 14) `printf("%i → %s → %s\n", i, audit_type_to_string(i), name);`
  - `DEFINE_TEST_MAIN` (function, line 23) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/include/musl/stdio.h`, `src/include/override/linux/audit.h`, `src/libsystemd/sd-journal/audit-type.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-catalog.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_import` (function, line 21) `static OrderedHashmap* test_import(const char* contents, ssize_t size, int code)`
  - `test_catalog_import_invalid` (function, line 38) `static void test_catalog_import_invalid(void)`
  - `test_catalog_import_badid` (function, line 45) `static void test_catalog_import_badid(void)`
  - `test_catalog_import_one` (function, line 55) `static void test_catalog_import_one(void)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 72) `ORDERED_HASHMAP_FOREACH(payload, h)`
  - `test_catalog_import_merge` (function, line 79) `static void test_catalog_import_merge(void)`
  - `test_catalog_import_merge_no_body` (function, line 111) `static void test_catalog_import_merge_no_body(void)`
  - `test_catalog_update` (function, line 142) `static void test_catalog_update(const char *database)`
  - `test_catalog_file_lang` (function, line 159) `static void test_catalog_file_lang(void)`
  - `main` (function, line 187) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 31) `assert_se(fd >= 0);`
  - `printf` (function, line 74) `printf("expect: %s\n", expect);`
  - `setlocale` (function, line 193) `setlocale(LC_ALL, "de_DE.UTF-8");`
  - `test_setup_logging` (function, line 195) `test_setup_logging(LOG_DEBUG);`
  - `log_notice` (function, line 203) `log_notice("Using catalog directory '%s'", catalog_dirs[0]);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/tmpfile-util.h`, `src/libsystemd/sd-journal/catalog.h`, `src/shared/tests.h`, `src/systemd/sd-messages.h`

## src/libsystemd/sd-journal/test-journal-append.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_append_message` (function, line 19) `static int journal_append_message(JournalFile *mj, const char *message)`
  - `journal_corrupt_and_append` (function, line 40) `static int journal_corrupt_and_append(uint64_t start_offset, uint64_t step)`
  - `main` (function, line 145) `int main(int argc, char *argv[])`
  - `assert` (function, line 23) `assert(mj);`
  - `dual_timestamp_now` (function, line 26) `dual_timestamp_now(&ts);`
  - `journal_file_append_entry` (function, line 29) `return journal_file_append_entry( mj, &ts, /* boot_id= */ NULL, &iovec, /* n_iovec= */ 1, /* seqnum= */ NULL, /* seqnum_id= */ NULL, /* ret_object= */ NULL, /* ret_offset= */ NULL);`
  - `assert_se` (function, line 49) `assert_se(mmap_cache);`
  - `log_debug` (function, line 58) `log_debug("Opening journal %s/system.journal", tempdir);`
  - `log_info` (function, line 92) `log_info("Start offset: %" PRIu64 ", corrupt-step: %" PRIu64, start, step);`
  - `fflush` (function, line 93) `fflush(stdout);`
  - `log_info_errno` (function, line 128) `log_info_errno(r, "Failed to reopen the journal: %m");`
  - `test_setup_logging` (function, line 153) `test_setup_logging(LOG_DEBUG);`
  - `assert_not_reached` (function, line 240) `default: assert_not_reached();`
- Depends on: `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal-dump.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 9) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 18) `STRV_FOREACH(s, strv_skip(argv, 1))`
  - `_cleanup_` (function, line 13) `_cleanup_(mmap_cache_unrefp) MMapCache *m = mmap_cache_new();`
  - `assert_se` (function, line 15) `assert_se(m);`
  - `pager_open` (function, line 16) `pager_open(/* flags= */ 0);`
  - `journal_file_print_header` (function, line 38) `journal_file_print_header(f);`
  - `journal_file_close` (function, line 40) `journal_file_close(f);`
  - `DEFINE_MAIN_FUNCTION` (function, line 45) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/shared/main-func.h`, `src/shared/pager.h`

## src/libsystemd/sd-journal/test-journal-enum.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 8) `int main(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH_BACKWARDS` (function, line 19) `SD_JOURNAL_FOREACH_BACKWARDS(j)`
  - `test_setup_logging` (function, line 12) `test_setup_logging(LOG_DEBUG);`
  - `assert_se` (function, line 14) `assert_se(sd_journal_open(&j, SD_JOURNAL_LOCAL_ONLY | SD_JOURNAL_ASSUME_IMMUTABLE) >= 0);`
  - `printf` (function, line 25) `printf("%.*s\n", (int) l, (char*) d);`
- Depends on: `src/include/musl/stdio.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-file.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_journal_file_parse_uid_from_filename_simple` (function, line 7) `static void test_journal_file_parse_uid_from_filename_simple(
                const char *path,
 ...`
  - `TEST` (function, line 25) `TEST(journal_file_parse_uid_from_filename)`
  - `log_info` (function, line 15) `log_info("testing %s", path);`
  - `assert_se` (function, line 19) `assert_se(r == expected_error);`
  - `DEFINE_TEST_MAIN` (function, line 41) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/libsystemd/sd-journal/journal-file.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal-flush.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_archive_file` (function, line 24) `static int open_archive_file(sd_journal **ret)`
  - `FOREACH_DIRENT_ALL` (function, line 43) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `test_journal_flush_one` (function, line 101) `static void test_journal_flush_one(int argc, char *argv[])`
  - `SD_JOURNAL_FOREACH` (function, line 133) `SD_JOURNAL_FOREACH(j)`
  - `assert_se` (function, line 169) `assert_se(show_journal_entry(stdout, j, OUTPUT_EXPORT, 0, 0, NULL, NULL, NULL, &(dual_timestamp)`
  - `TEST` (function, line 192) `TEST(journal_flush)`
  - `TEST` (function, line 197) `TEST(journal_flush_compact)`
  - `log_info_errno` (function, line 75) `log_info_errno(errno, "Failed to open /var/log/journal/%s, ignoring: %m", de->d_name);`
  - `close_and_replace` (function, line 78) `close_and_replace(newest_fd, fd);`
  - `log_info` (function, line 95) `log_info("Opened %s.", strna(path));`
  - `TAKE_FD` (function, line 96) `TAKE_FD(newest_fd);`
  - `sd_journal_set_data_threshold` (function, line 128) `sd_journal_set_data_threshold(j, 0);`
  - `sd_journal_close` (function, line 162) `sd_journal_close(j);`
  - `printf` (function, line 168) `printf("current_journal: %s (%i)\n", j->current_file->path, j->current_file->fd);`
  - `DEFINE_TEST_MAIN` (function, line 202) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-file-util.h`, `src/shared/logs-show.h`, `src/shared/output-mode.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-init.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 15) `int main(int argc, char *argv[])`
  - `test_setup_logging` (function, line 20) `test_setup_logging(LOG_DEBUG);`
  - `log_info` (function, line 28) `log_info("Running %d loops", I);`
  - `assert_se` (function, line 30) `assert_se(mkdtemp(t));`
  - `sd_journal_close` (function, line 37) `sd_journal_close(j);`
  - `ASSERT_RETURN_EXPECTED_SE` (function, line 49) `ASSERT_RETURN_EXPECTED_SE(sd_journal_get_realtime_usec(j, NULL) == -ECHILD);`
  - `_exit` (function, line 53) `_exit(EXIT_SUCCESS);`
  - `ASSERT_RETURN_EXPECTED` (function, line 61) `ASSERT_RETURN_EXPECTED(assert_se(sd_journal_open_directory(&j, t, SD_JOURNAL_LOCAL_ONLY) == -EINVAL));`
- Depends on: `src/basic/chattr-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-interleaving.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TestEntry` (struct, line 882)
  - `seqnum` (type_alias, line 881) `typedef struct TestEntry { uint64_t seqnum;`
  - `test_open_internal` (function, line 29) `static JournalFile* test_open_internal(const char *name, JournalFileFlags flags)`
  - `test_open` (function, line 38) `static JournalFile* test_open(const char *name)`
  - `test_open_strict` (function, line 42) `static JournalFile* test_open_strict(const char *name)`
  - `test_done` (function, line 46) `static char* test_done(char *t)`
  - `append_number` (function, line 66) `static void append_number(JournalFile *f, unsigned n, const sd_id128_t *boot_id, uint64_t *seqnum...`
  - `append_unreferenced_data` (function, line 96) `static void append_unreferenced_data(JournalFile *f, const sd_id128_t *boot_id)`
  - `test_check_number` (function, line 112) `static void test_check_number(sd_journal *j, unsigned expected)`
  - `test_check_numbers_down` (function, line 129) `static void test_check_numbers_down(sd_journal *j, unsigned count)`
  - `test_check_numbers_up` (function, line 139) `static void test_check_numbers_up(sd_journal *j, unsigned count)`
  - `setup_sequential` (function, line 149) `static void setup_sequential(void)`
  - `setup_interleaved` (function, line 173) `static void setup_interleaved(void)`
  - `setup_unreferenced_data` (function, line 193) `static void setup_unreferenced_data(void)`
  - `mkdtemp_chdir_chattr` (function, line 221) `static void mkdtemp_chdir_chattr(const char *template, char **ret)`
  - `test_cursor` (function, line 234) `static void test_cursor(sd_journal *j)`
  - `STRV_FOREACH` (function, line 251) `STRV_FOREACH(c, cursors)`
  - `STRV_FOREACH` (function, line 259) `STRV_FOREACH(c, cursors)`
  - `test_skip_one` (function, line 264) `static void test_skip_one(void (*setup)(void))`
  - `TEST` (function, line 430) `TEST(skip)`
  - `test_boot_id_one` (function, line 435) `static void test_boot_id_one(void (*setup)(void), size_t n_ids_expected)`
  - `TEST` (function, line 501) `TEST(boot_id)`
  - `test_sequence_numbers_one` (function, line 506) `static void test_sequence_numbers_one(void)`
  - `TEST` (function, line 582) `TEST(sequence_numbers)`
  - `expected_result` (function, line 592) `static int expected_result(uint64_t needle, const uint64_t *candidates, const uint64_t *offset, s...`
  - `expected_result_next` (function, line 626) `static int expected_result_next(uint64_t needle, const uint64_t *candidates, const uint64_t *offs...`
  - `verify` (function, line 660) `static void verify(JournalFile *f, const uint64_t *seqnum, const uint64_t *offset_candidates, con...`
  - `test_generic_array_bisect_one` (function, line 828) `static void test_generic_array_bisect_one(size_t n, size_t num_corrupted)`
  - `TEST` (function, line 873) `TEST(generic_array_bisect)`
  - `find_entry_monotonic_one` (function, line 890) `static bool find_entry_monotonic_one(
                const TestEntry *e,
                bool ne...`
  - `find_entry_monotonic` (function, line 913) `static size_t find_entry_monotonic(
                const TestEntry *entries,
                siz...`
  - `find_entry_realtime` (function, line 936) `static size_t find_entry_realtime(
                const TestEntry *entries,
                size...`
  - `next_entry` (function, line 959) `static size_t next_entry(
                const TestEntry *entries,
                size_t n_entr...`
  - `verify_entry` (function, line 990) `static void verify_entry(sd_journal *j, const TestEntry *entry)`
  - `test_sd_journal_seek_monotonic_usec` (function, line 1021) `static void test_sd_journal_seek_monotonic_usec(
                sd_journal *j,
                c...`
  - `test_sd_journal_seek_realtime_usec` (function, line 1056) `static void test_sd_journal_seek_realtime_usec(
                sd_journal *j,
                co...`
  - `append_test_entry_full` (function, line 1090) `static void append_test_entry_full(
                JournalFile **f,
                MMapCache *m...`
  - `append_test_entry` (function, line 1170) `static void append_test_entry(
                JournalFile *f,
                TestEntry **entrie...`
  - `TEST` (function, line 1184) `TEST(seek_time)`
  - `FOREACH_ARGUMENT` (function, line 1294) `FOREACH_ARGUMENT(data, 0, 100, 200, 300)`
  - `FOREACH_ARRAY` (function, line 1306) `FOREACH_ARRAY(e, entries, n_entries)`
  - `intro` (function, line 1324) `static int intro(void)`
  - `ASSERT_NOT_NULL` (function, line 33) `ASSERT_NOT_NULL((m = mmap_cache_new()));`
  - `ASSERT_OK` (function, line 35) `ASSERT_OK(journal_file_open(-EBADF, name, O_RDWR|O_CREAT, flags, 0644, UINT64_MAX, NULL, m, NULL, &f));`
  - `log_info` (function, line 50) `log_info("Done...");`
  - `journal_directory_vacuum` (function, line 56) `journal_directory_vacuum(".", 3000000, 0, 0, NULL, true);`
  - `mfree` (function, line 62) `return mfree(t);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 64) `DEFINE_TRIVIAL_CLEANUP_FUNC(char*, test_done);`
  - `dual_timestamp_now` (function, line 72) `dual_timestamp_now(&ts);`
  - `assert` (function, line 101) `assert(boot_id);`
  - `ASSERT_ERROR` (function, line 109) `ASSERT_ERROR(journal_file_append_entry(f, &ts, boot_id, &iovec, 1, NULL, NULL, NULL, NULL), EREMCHG);`
  - `printf` (function, line 123) `printf("%s %s (expected=%u)\n", SD_ID128_TO_STRING(boot_id), k, expected);`
  - `ASSERT_EQ` (function, line 127) `ASSERT_EQ(x, expected);`
  - `ASSERT_OK_POSITIVE` (function, line 135) `else ASSERT_OK_POSITIVE(sd_journal_next(j));`
  - `ASSERT_OK_ERRNO` (function, line 226) `ASSERT_OK_ERRNO(chdir(path));`
  - `setup` (function, line 270) `setup();`
  - `sd_journal_close` (function, line 278) `sd_journal_close(j);`
  - `ASSERT_OK_ZERO` (function, line 284) `ASSERT_OK_ZERO(sd_journal_previous(j));`
  - `sd_journal_flush_matches` (function, line 408) `sd_journal_flush_matches(j);`
  - `ASSERT_EQ_ID128` (function, line 459) `ASSERT_EQ_ID128(id, ids[i].id);`
  - `ASSERT_TRUE` (function, line 482) `ASSERT_TRUE(ids_limited || i == 0);`
  - `ASSERT_NE_ID128` (function, line 529) `ASSERT_NE_ID128(one->header->file_id, one->header->machine_id);`
  - `memcpy` (function, line 532) `memcpy(&seqnum_id, &one->header->seqnum_id, sizeof(sd_id128_t));`
  - `assert_not_reached` (function, line 621) `default: assert_not_reached();`
  - `ASSERT_GT` (function, line 849) `ASSERT_GT(seqnum[i], i == 0 ? 0 : seqnum[i-1]);`
  - `ASSERT_STREQ` (function, line 1011) `ASSERT_STREQ(s, e);`
  - `log_debug` (function, line 1033) `log_debug("/* %s(next=%s, boot_id=%s, usec="USEC_FMT") */", __func__, yes_no(next), SD_ID128_TO_STRING(boot_id), usec);`
  - `journal_file_offline_close` (function, line 1278) `journal_file_offline_close(f);`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 1334) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`, `src/shared/logs-show.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 24) `assert_se(sd_journal_add_match(j, (uint8_t[4])`
  - `assert_se` (function, line 25) `assert_se(sd_journal_add_match(j, (uint8_t[5])`
  - `test_setup_logging` (function, line 14) `test_setup_logging(LOG_DEBUG);`
  - `printf` (function, line 53) `printf("resulting match expression is: %s\n", t);`
- Depends on: `src/basic/alloc-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-send.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(journal_print)`
  - `TEST` (function, line 19) `TEST(journal_send)`
  - `outro` (function, line 98) `static int outro(void)`
  - `assert_se` (function, line 13) `assert_se(sd_journal_print(LOG_INFO, "XXX") == 0);`
  - `memcpy` (function, line 50) `memcpy(huge, "HUGE=", STRLEN("HUGE="));`
  - `memset` (function, line 52) `memset(&huge[STRLEN("HUGE=")], 'x', HUGE_SIZE - STRLEN("HUGE=") - 1);`
  - `syslog` (function, line 68) `syslog(LOG_NOTICE, "Hello World!");`
  - `closelog` (function, line 95) `* leaked when we do not call closelog(). */ closelog();`
  - `sleep` (function, line 101) `sleep(1);`
  - `close_journal_fd` (function, line 102) `close_journal_fd();`
  - `DEFINE_TEST_MAIN_FULL` (function, line 107) `DEFINE_TEST_MAIN_FULL(LOG_INFO, NULL, outro);`
  - `HUGE_SIZE` (macro, line 22) `#define HUGE_SIZE`
- Depends on: `src/basic/fileio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-journal/journal-send.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-stream.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_contents` (function, line 19) `static void verify_contents(sd_journal *j, unsigned skip)`
  - `SD_JOURNAL_FOREACH` (function, line 26) `SD_JOURNAL_FOREACH(j)`
  - `run_test` (function, line 59) `static void run_test(void)`
  - `SD_JOURNAL_FOREACH_BACKWARDS` (function, line 124) `SD_JOURNAL_FOREACH_BACKWARDS(j)`
  - `SD_JOURNAL_FOREACH` (function, line 133) `SD_JOURNAL_FOREACH(j)`
  - `main` (function, line 176) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 22) `assert_se(j);`
  - `printf` (function, line 33) `printf("cursor: %s\n", k);`
  - `free` (function, line 34) `free(k);`
  - `dual_timestamp_now` (function, line 86) `dual_timestamp_now(&ts);`
  - `sd_journal_flush_matches` (function, line 143) `sd_journal_flush_matches(j);`
  - `SD_JOURNAL_FOREACH_UNIQUE` (function, line 171) `SD_JOURNAL_FOREACH_UNIQUE(j, data, l) printf("%.*s\n", (int) l, (const char*) data);`
  - `test_setup_logging` (function, line 182) `test_setup_logging(LOG_DEBUG);`
  - `N_ENTRIES` (macro, line 17) `#define N_ENTRIES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/parse-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-journal.h`

## src/libsystemd/sd-journal/test-journal-verify.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bit_toggle` (function, line 22) `static void bit_toggle(const char *fn, uint64_t p)`
  - `raw_verify` (function, line 41) `static int raw_verify(const char *fn, const char *verification_key)`
  - `run_test` (function, line 69) `static int run_test(const char *verification_key, ssize_t max_iterations)`
  - `main` (function, line 178) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 29) `assert_se(fd >= 0);`
  - `safe_close` (function, line 38) `safe_close(fd);`
  - `test_setup_logging` (function, line 86) `test_setup_logging(LOG_DEBUG);`
  - `log_info` (function, line 92) `log_info("Generating a test journal");`
  - `dual_timestamp_now` (function, line 111) `dual_timestamp_now(&ts);`
  - `journal_file_print_header` (function, line 142) `journal_file_print_header(f);`
  - `journal_file_dump` (function, line 143) `journal_file_dump(f);`
  - `N_ENTRIES` (macro, line 19) `#define N_ENTRIES`
  - `RANDOM_RANGE` (macro, line 21) `#define RANDOM_RANGE`
- Depends on: `src/basic/ansi-color.h`, `src/basic/chattr-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-verify.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-journal.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkdtemp_chdir_chattr` (function, line 18) `static void mkdtemp_chdir_chattr(char *path)`
  - `test_non_empty_one` (function, line 27) `static void test_non_empty_one(void)`
  - `TEST` (function, line 122) `TEST(non_empty)`
  - `test_empty_one` (function, line 130) `static void test_empty_one(void)`
  - `TEST` (function, line 170) `TEST(empty)`
  - `check_compressed` (function, line 180) `static bool check_compressed(uint64_t compress_threshold, uint64_t data_size)`
  - `test_min_compress_size_one` (function, line 242) `static void test_min_compress_size_one(void)`
  - `TEST` (function, line 262) `TEST(min_compress_size)`
  - `intro` (function, line 271) `static int intro(void)`
  - `assert_se` (function, line 20) `assert_se(mkdtemp(path));`
  - `journal_file_append_tag` (function, line 59) `journal_file_append_tag(f);`
  - `journal_file_dump` (function, line 61) `journal_file_dump(f);`
  - `journal_file_rotate` (function, line 104) `journal_file_rotate(&f, m, JOURNAL_SEAL|JOURNAL_COMPRESS, UINT64_MAX, NULL);`
  - `log_info` (function, line 109) `log_info("Done...");`
  - `journal_directory_vacuum` (function, line 115) `journal_directory_vacuum(".", 3000000, 0, 0, NULL, true);`
  - `puts` (function, line 119) `puts("------------------------------------------------------------");`
  - `journal_file_print_header` (function, line 145) `journal_file_print_header(f1);`
  - `dual_timestamp_now` (function, line 200) `dual_timestamp_now(&ts);`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 281) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/argv-util.h`, `src/basic/chattr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/shared/journal-file-util.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`

## src/libsystemd/sd-journal/test-mmap-cache.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
  - `test_setup_logging` (function, line 17) `test_setup_logging(LOG_DEBUG);`
  - `assert_se` (function, line 19) `assert_se(m = mmap_cache_new());`
  - `mmap_cache_fd_free` (function, line 56) `mmap_cache_fd_free(fx);`
  - `mmap_cache_unref` (function, line 58) `mmap_cache_unref(m);`
  - `safe_close` (function, line 59) `safe_close(x);`
- Depends on: `src/basic/fd-util.h`, `src/basic/tmpfile-util.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/shared/tests.h`
