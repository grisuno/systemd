# Subsystem: coccinelle

## coccinelle/parsing_hacks.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TEST` (function, line 28) `* from TEST(id) is the actual function identifier. This then causes name conflicts, since the unit tests * are usually named after the functions they test. * * For example, a unit test for xsetxattr()`
  - `TEST` (macro, line 58) `#define TEST(x, ...)`
  - `TEST_RET` (macro, line 59) `#define TEST_RET(x, ...)`
  - `thread_local` (macro, line 62) `#define thread_local`
  - `PAM_EXTERN` (macro, line 65) `#define PAM_EXTERN`
  - `STACK_OF` (macro, line 66) `#define STACK_OF(x)`
  - `FOREACH_ARRAY` (macro, line 70) `#define FOREACH_ARRAY(i, array, num)`
  - `FOREACH_ELEMENT` (macro, line 71) `#define FOREACH_ELEMENT(i, array)`
  - `FOREACH_DIRENT_ALL` (macro, line 72) `#define FOREACH_DIRENT_ALL(de, d, on_error)`
  - `FOREACH_STRING` (macro, line 73) `#define FOREACH_STRING(x, y, ...)`
  - `HASHMAP_FOREACH` (macro, line 74) `#define HASHMAP_FOREACH(e, h)`
  - `LIST_FOREACH` (macro, line 75) `#define LIST_FOREACH(name, i, head)`
  - `ORDERED_HASHMAP_FOREACH` (macro, line 76) `#define ORDERED_HASHMAP_FOREACH(e, h)`
  - `SET_FOREACH` (macro, line 77) `#define SET_FOREACH(e, s)`
  - `STRV_FOREACH_BACKWARDS` (macro, line 78) `#define STRV_FOREACH_BACKWARDS`
  - `CMSG_BUFFER_TYPE` (macro, line 82) `#define CMSG_BUFFER_TYPE(x)`
  - `SD_ID128_MAKE` (macro, line 83) `#define SD_ID128_MAKE(...)`
  - `Z_EXPORT` (macro, line 87) `#define Z_EXPORT`
  - `Z_EXTERN` (macro, line 88) `#define Z_EXTERN`

## coccinelle/run-coccinelle.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
