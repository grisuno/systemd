# Subsystem: basic

## src/basic/MurmurHash2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-murmurhash2-public-domain
- Language: c
- Symbols:
  - `_Pragma` (function, line 18) `_Pragma("GCC diagnostic ignored \"-Wimplicit-fallthrough\"")

//---------------------------------...`
  - `BIG_CONSTANT` (macro, line 27)
  - `BIG_CONSTANT` (macro, line 33)

## src/basic/MurmurHash2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-murmurhash2-public-domain
- Language: h

## src/basic/af-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `af_to_name` (function, line 13) `const char* af_to_name(int id)`
  - `af_to_name_short` (function, line 24) `const char* af_to_name_short(int id)`
  - `af_from_name` (function, line 38) `int af_from_name(const char *name)`
  - `af_max` (function, line 50) `int af_max(void)`
  - `af_to_ipv4_ipv6` (function, line 54) `const char* af_to_ipv4_ipv6(int id)`
  - `af_from_ipv4_ipv6` (function, line 61) `int af_from_ipv4_ipv6(const char *af)`

## src/basic/af-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/alloc-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memdup` (function, line 6) `void* memdup(const void *p, size_t l)`
  - `memdup_suffix0` (function, line 18) `void* memdup_suffix0(const void *p, size_t l)`
  - `malloc_sizeof_safe` (function, line 36) `size_t malloc_sizeof_safe(void **xp)`
  - `expand_to_usable` (function, line 50) `void* expand_to_usable(void *ptr, size_t newsize _unused_)`
  - `realloc0` (function, line 54) `void* realloc0(void *p, size_t new_size)`
  - `greedy_realloc` (function, line 74) `void* greedy_realloc(
                void **p,
                size_t need,
                size...`
  - `greedy_realloc0` (function, line 109) `void* greedy_realloc0(
                void **p,
                size_t need,
                siz...`
  - `greedy_realloc_append` (function, line 138) `void* greedy_realloc_append(
                void **p,
                size_t *n_p,
             ...`
  - `free_many` (function, line 165) `void free_many(void **p, size_t n)`

## src/basic/alloc-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unsetp` (function, line 70) `static inline void unsetp(void *p)`
  - `freep` (function, line 77) `static inline void freep(void *p)`
  - `size_multiply_overflow` (function, line 83) `static inline bool size_multiply_overflow(size_t size, size_t need)`
  - `_alloc_` (function, line 87) `_malloc_ _alloc_(1, 2) static inline void *malloc_multiply(size_t need, size_t size)`
  - `_alloc_` (function, line 94) `_alloc_(2, 3) static inline void *memdup_multiply(const void *p, size_t need, size_t size)`
  - `memdup_suffix0_multiply` (function, line 104) `static inline void *memdup_suffix0_multiply(const void *p, size_t need, size_t size)`
  - `malloc_sizeof_safe` (function, line 120) `malloc_sizeof_safe((void**) &__builtin_choose_expr(__builtin_constant_p(x), (void*)`
  - `GREEDY_ALLOC_ROUND_UP` (function, line 138) `static inline size_t GREEDY_ALLOC_ROUND_UP(size_t l)`
  - `free_many_charp` (function, line 214) `static inline void free_many_charp(char **c, size_t n)`
  - `ALLOCA_MAX` (macro, line 15)
  - `new` (macro, line 16)
  - `new0` (macro, line 18)
  - `alloca_safe` (macro, line 20)
  - `newa` (macro, line 27)
  - `newa0` (macro, line 34)
  - `newdup` (macro, line 41)
  - `newdup_suffix0` (macro, line 43)
  - `malloc0` (macro, line 45)
  - `free_and_replace` (macro, line 47)
  - `memdupa` (macro, line 53)
  - `memdupa_suffix0` (macro, line 61)
  - `_cleanup_free_` (macro, line 81)
  - `MALLOC_SIZEOF_SAFE` (macro, line 119)
  - `MALLOC_ELEMENTSOF` (macro, line 124)
  - `GREEDY_REALLOC` (macro, line 165)
  - `GREEDY_REALLOC0` (macro, line 168)
  - `GREEDY_REALLOC_APPEND` (macro, line 171)
  - `alloca0` (macro, line 177)
  - `alloca_align` (macro, line 187)
  - `alloca0_align` (macro, line 195)
  - `msan_unpoison` (macro, line 205)
  - `msan_unpoison` (macro, line 207)

## src/basic/ansi-color.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `underline_enabled` (function, line 14) `bool underline_enabled(void)`
  - `reset_ansi_feature_caches` (function, line 29) `void reset_ansi_feature_caches(void)`
  - `parse_systemd_colors` (function, line 34) `ColorMode parse_systemd_colors(void)`
  - `get_color_mode_impl` (function, line 47) `static ColorMode get_color_mode_impl(void)`
  - `get_color_mode` (function, line 97) `ColorMode get_color_mode(void)`
  - `output` (function, line 125) `* ANSI color codes while rejecting anything that would result in garbled output (such as injectin...`

## src/basic/ansi-color.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `colors_enabled` (function, line 30) `static inline bool colors_enabled(void)`
  - `_ansi_highlight_yellow` (function, line 161) `static inline const char* _ansi_highlight_yellow(void)`
  - `ansi_highlight_green_red` (function, line 165) `static inline const char* ansi_highlight_green_red(bool b)`
  - `ansi_underline` (function, line 169) `static inline const char* ansi_underline(void)`
  - `ansi_add_underline` (function, line 173) `static inline const char* ansi_add_underline(void)`
  - `ansi_add_underline_grey` (function, line 177) `static inline const char* ansi_add_underline_grey(void)`
  - `ANSI_BLACK` (macro, line 44)
  - `ANSI_RED` (macro, line 45)
  - `ANSI_GREEN` (macro, line 46)
  - `ANSI_YELLOW` (macro, line 47)
  - `ANSI_BLUE` (macro, line 48)
  - `ANSI_MAGENTA` (macro, line 49)
  - `ANSI_CYAN` (macro, line 50)
  - `ANSI_WHITE` (macro, line 51)
  - `ANSI_BRIGHT_BLACK` (macro, line 53)
  - `ANSI_BRIGHT_RED` (macro, line 55)
  - `ANSI_BRIGHT_GREEN` (macro, line 56)
  - `ANSI_BRIGHT_YELLOW` (macro, line 57)
  - `ANSI_BRIGHT_BLUE` (macro, line 58)
  - `ANSI_BRIGHT_MAGENTA` (macro, line 59)
  - `ANSI_BRIGHT_CYAN` (macro, line 60)
  - `ANSI_BRIGHT_WHITE` (macro, line 61)
  - `ANSI_GREY` (macro, line 62)
  - `ANSI_HIGHLIGHT_BLACK` (macro, line 66)
  - `ANSI_HIGHLIGHT_RED` (macro, line 67)
  - `ANSI_HIGHLIGHT_GREEN` (macro, line 68)
  - `_ANSI_HIGHLIGHT_YELLOW` (macro, line 69)
  - `ANSI_HIGHLIGHT_BLUE` (macro, line 70)
  - `ANSI_HIGHLIGHT_MAGENTA` (macro, line 71)
  - `ANSI_HIGHLIGHT_CYAN` (macro, line 72)
  - `ANSI_HIGHLIGHT_WHITE` (macro, line 73)
  - `ANSI_HIGHLIGHT_YELLOW4` (macro, line 74)
  - `ANSI_HIGHLIGHT_KHAKI3` (macro, line 75)
  - `ANSI_HIGHLIGHT_GREY` (macro, line 76)
  - `ANSI_HIGHLIGHT_YELLOW` (macro, line 77)
  - `ANSI_GREY_UNDERLINE` (macro, line 81)
  - `ANSI_BRIGHT_BLACK_UNDERLINE` (macro, line 82)
  - `ANSI_HIGHLIGHT_RED_UNDERLINE` (macro, line 83)
  - `ANSI_HIGHLIGHT_GREEN_UNDERLINE` (macro, line 84)
  - `ANSI_HIGHLIGHT_YELLOW_UNDERLINE` (macro, line 85)
  - `ANSI_HIGHLIGHT_BLUE_UNDERLINE` (macro, line 86)
  - `ANSI_HIGHLIGHT_MAGENTA_UNDERLINE` (macro, line 87)
  - `ANSI_HIGHLIGHT_GREY_UNDERLINE` (macro, line 88)
  - `ANSI_UNDERLINE` (macro, line 91)
  - `ANSI_ADD_UNDERLINE` (macro, line 92)
  - `ANSI_ADD_UNDERLINE_GREY` (macro, line 93)
  - `ANSI_HIGHLIGHT` (macro, line 94)
  - `ANSI_HIGHLIGHT_UNDERLINE` (macro, line 95)
  - `ANSI_HIGHLIGHT_GREY_FALLBACK` (macro, line 98)
  - `ANSI_HIGHLIGHT_GREY_FALLBACK_UNDERLINE` (macro, line 99)
  - `ANSI_HIGHLIGHT_YELLOW_FALLBACK` (macro, line 100)
  - `ANSI_HIGHLIGHT_YELLOW_FALLBACK_UNDERLINE` (macro, line 101)
  - `ANSI_BACKGROUND_BLUE` (macro, line 104)
  - `ANSI_NORMAL` (macro, line 107)
  - `DEFINE_ANSI_FUNC` (macro, line 108)
  - `DEFINE_ANSI_FUNC_256` (macro, line 119)
  - `DEFINE_ANSI_FUNC_UNDERLINE` (macro, line 182)
  - `DEFINE_ANSI_FUNC_UNDERLINE_256` (macro, line 188)

## src/basic/architecture.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uname_architecture` (function, line 8) `Architecture uname_architecture(void)`

## src/basic/architecture.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `native_architecture` (macro, line 64)
  - `LIB_ARCH_TUPLE` (macro, line 66)
  - `LIB_ARCH_TUPLE` (macro, line 68)
  - `ARCHITECTURE_SECONDARY` (macro, line 70)
  - `native_architecture` (macro, line 72)
  - `LIB_ARCH_TUPLE` (macro, line 73)
  - `native_architecture` (macro, line 76)
  - `LIB_ARCH_TUPLE` (macro, line 77)
  - `ARCHITECTURE_SECONDARY` (macro, line 78)
  - `native_architecture` (macro, line 80)
  - `LIB_ARCH_TUPLE` (macro, line 81)
  - `ARCHITECTURE_SECONDARY` (macro, line 82)
  - `native_architecture` (macro, line 86)
  - `LIB_ARCH_TUPLE` (macro, line 88)
  - `LIB_ARCH_TUPLE` (macro, line 90)
  - `native_architecture` (macro, line 93)
  - `native_architecture` (macro, line 97)
  - `LIB_ARCH_TUPLE` (macro, line 98)
  - `native_architecture` (macro, line 100)
  - `native_architecture` (macro, line 103)
  - `LIB_ARCH_TUPLE` (macro, line 104)
  - `native_architecture` (macro, line 106)
  - `LIB_ARCH_TUPLE` (macro, line 107)
  - `ARCHITECTURE_SECONDARY` (macro, line 108)
  - `native_architecture` (macro, line 110)
  - `LIB_ARCH_TUPLE` (macro, line 111)
  - `native_architecture` (macro, line 113)
  - `LIB_ARCH_TUPLE` (macro, line 114)
  - `native_architecture` (macro, line 116)
  - `LIB_ARCH_TUPLE` (macro, line 117)
  - `native_architecture` (macro, line 120)
  - `LIB_ARCH_TUPLE` (macro, line 121)
  - `native_architecture` (macro, line 123)
  - `LIB_ARCH_TUPLE` (macro, line 124)
  - `native_architecture` (macro, line 128)
  - `LIB_ARCH_TUPLE` (macro, line 129)
  - `native_architecture` (macro, line 131)
  - `LIB_ARCH_TUPLE` (macro, line 132)
  - `native_architecture` (macro, line 136)
  - `LIB_ARCH_TUPLE` (macro, line 137)
  - `native_architecture` (macro, line 139)
  - `LIB_ARCH_TUPLE` (macro, line 140)
  - `native_architecture` (macro, line 143)
  - `LIB_ARCH_TUPLE` (macro, line 144)
  - `native_architecture` (macro, line 147)
  - `LIB_ARCH_TUPLE` (macro, line 148)
  - `native_architecture` (macro, line 150)
  - `LIB_ARCH_TUPLE` (macro, line 151)
  - `ARCHITECTURE_SECONDARY` (macro, line 152)
  - `native_architecture` (macro, line 156)
  - `LIB_ARCH_TUPLE` (macro, line 159)
  - `LIB_ARCH_TUPLE` (macro, line 161)
  - `LIB_ARCH_TUPLE` (macro, line 164)
  - `native_architecture` (macro, line 167)
  - `LIB_ARCH_TUPLE` (macro, line 170)
  - `LIB_ARCH_TUPLE` (macro, line 172)
  - `LIB_ARCH_TUPLE` (macro, line 175)
  - `native_architecture` (macro, line 179)
  - `native_architecture` (macro, line 182)
  - `LIB_ARCH_TUPLE` (macro, line 184)
  - `LIB_ARCH_TUPLE` (macro, line 186)
  - `LIB_ARCH_TUPLE` (macro, line 188)
  - `LIB_ARCH_TUPLE` (macro, line 190)
  - `LIB_ARCH_TUPLE` (macro, line 192)
  - `LIB_ARCH_TUPLE` (macro, line 194)
  - `LIB_ARCH_TUPLE` (macro, line 196)
  - `LIB_ARCH_TUPLE` (macro, line 198)
  - `native_architecture` (macro, line 201)
  - `LIB_ARCH_TUPLE` (macro, line 203)
  - `LIB_ARCH_TUPLE` (macro, line 205)
  - `LIB_ARCH_TUPLE` (macro, line 207)
  - `native_architecture` (macro, line 212)
  - `LIB_ARCH_TUPLE` (macro, line 213)
  - `native_architecture` (macro, line 215)
  - `LIB_ARCH_TUPLE` (macro, line 216)
  - `native_architecture` (macro, line 218)
  - `native_architecture` (macro, line 221)
  - `LIB_ARCH_TUPLE` (macro, line 222)
  - `native_architecture` (macro, line 225)
  - `LIB_ARCH_TUPLE` (macro, line 226)
  - `native_architecture` (macro, line 228)
  - `LIB_ARCH_TUPLE` (macro, line 229)
  - `native_architecture` (macro, line 235)
  - `LIB_ARCH_TUPLE` (macro, line 236)
  - `native_architecture` (macro, line 238)
  - `LIB_ARCH_TUPLE` (macro, line 239)

## src/basic/argv-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `save_argc_argv` (function, line 20) `void save_argc_argv(int argc, char **argv)`
  - `invoked_as` (function, line 30) `bool invoked_as(char *argv[], const char *token)`
  - `invoked_by_systemd` (function, line 40) `bool invoked_by_systemd(void)`
  - `argv_looks_like_help` (function, line 64) `bool argv_looks_like_help(int argc, char **argv)`
  - `update_argv` (function, line 89) `static int update_argv(const char name[], size_t l)`
  - `rename_process_full` (function, line 174) `int rename_process_full(const char *comm, const char *invocation)`

## src/basic/argv-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rename_process` (function, line 16) `static inline int rename_process(const char *name)`

## src/basic/arphrd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `arphrd_from_name` (function, line 14) `int arphrd_from_name(const char *name)`
  - `arphrd_to_hw_addr_len` (function, line 26) `size_t arphrd_to_hw_addr_len(uint16_t arphrd)`

## src/basic/arphrd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/assert-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_assert` (function, line 13) `static void log_assert(
        int level,
        const char *text,
        const char *file,
  ...`
  - `log_assert_failed` (function, line 35) `_noreturn_ void log_assert_failed(const char *text, const char *file, int line, const char *func)`
  - `log_assert_failed_unreachable` (function, line 41) `_noreturn_ void log_assert_failed_unreachable(const char *file, int line, const char *func)`
  - `log_assert_failed_return` (function, line 47) `void log_assert_failed_return(const char *text, const char *file, int line, const char *func)`

## src/basic/assert-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `assert_log` (macro, line 11)
  - `assert_return` (macro, line 16)
  - `assert_return_errno` (macro, line 22)

## src/basic/audit-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `audit_read_field` (function, line 12) `static int audit_read_field(const PidRef *pid, const char *field, char **ret)`
  - `audit_session_from_pid` (function, line 52) `int audit_session_from_pid(const PidRef *pid, uint32_t *ret_id)`
  - `audit_loginuid_from_pid` (function, line 74) `int audit_loginuid_from_pid(const PidRef *pid, uid_t *ret_uid)`

## src/basic/audit-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `audit_session_is_valid` (function, line 10) `static inline bool audit_session_is_valid(uint32_t id)`
  - `AUDIT_SESSION_INVALID` (macro, line 5)

## src/basic/basic-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dirent` (struct, line 29)
  - `ether_addr` (struct, line 30)
  - `fiemap` (struct, line 31)
  - `file_handle` (struct, line 32)
  - `glob_t` (struct, line 33)
  - `group` (struct, line 34)
  - `icmp6_hdr` (struct, line 35)
  - `in_addr` (struct, line 36)
  - `in6_addr` (struct, line 37)
  - `inotify_event` (struct, line 38)
  - `iovec` (struct, line 39)
  - `mount_attr` (struct, line 40)
  - `msghdr` (struct, line 41)
  - `passwd` (struct, line 42)
  - `pollfd` (struct, line 43)
  - `rlimit` (struct, line 44)
  - `sgrp` (struct, line 45)
  - `shadow` (struct, line 46)
  - `signalfd_siginfo` (struct, line 47)
  - `siphash` (struct, line 48)
  - `sockaddr` (struct, line 49)
  - `spwd` (struct, line 50)
  - `stat` (struct, line 51)
  - `statfs` (struct, line 52)
  - `statx_timestamp` (struct, line 53)
  - `statx` (struct, line 54)
  - `termios` (struct, line 55)
  - `tm` (struct, line 56)
  - `ucred` (struct, line 57)
  - `fdisk_context` (struct, line 68)
  - `fdisk_table` (struct, line 69)
  - `crypt_device` (struct, line 70)
  - `hash_ops` (struct, line 79)
  - `hw_addr_data` (struct, line 80)
  - `in_addr_data` (struct, line 81)
  - `iovec_wrapper` (struct, line 82)
  - `AT_FDCWD` (macro, line 128)
  - `AT_FDCWD` (macro, line 130)
  - `AT_EMPTY_PATH` (macro, line 132)
  - `AT_SYMLINK_FOLLOW` (macro, line 133)
  - `AT_SYMLINK_NOFOLLOW` (macro, line 134)
  - `MODE_INVALID` (macro, line 135)
  - `UID_INVALID` (macro, line 137)
  - `GID_INVALID` (macro, line 139)
  - `USEC_INFINITY` (macro, line 140)
  - `NSEC_INFINITY` (macro, line 142)
  - `ERRNO_MAX` (macro, line 145)

## src/basic/bitfield.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_INDEX_TO_MASK` (macro, line 7)
  - `INDEX_TO_MASK` (macro, line 14)
  - `INDEXES_TO_MASK` (macro, line 25)
  - `UNIQ_INDEXES_TO_MASK` (macro, line 27)
  - `SET_BIT` (macro, line 38)
  - `CLEAR_BIT` (macro, line 39)
  - `BIT_SET` (macro, line 40)
  - `SET_BITS` (macro, line 44)
  - `CLEAR_BITS` (macro, line 45)
  - `BITS_SET` (macro, line 46)
  - `BIT_FOREACH` (macro, line 49)
  - `_BIT_FOREACH` (macro, line 50)
  - `BIT_FIRST_SET` (macro, line 57)
  - `BIT_NEXT_SET` (macro, line 58)
  - `UNIQ_BIT_NEXT_SET` (macro, line 60)
  - `_BIT_NEXT_SET` (macro, line 69)

## src/basic/btrfs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `btrfs_validate_subvolume_name` (function, line 13) `int btrfs_validate_subvolume_name(const char *name)`
  - `extract_subvolume_name` (function, line 24) `static int extract_subvolume_name(const char *path, char **ret)`
  - `btrfs_subvol_make` (function, line 43) `int btrfs_subvol_make(int dir_fd, const char *path)`
  - `btrfs_subvol_make_fallback` (function, line 77) `int btrfs_subvol_make_fallback(int dir_fd, const char *path, mode_t mode)`

## src/basic/btrfs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/bus-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_label_escape` (function, line 9) `char* bus_label_escape(const char *s)`
  - `bus_label_unescape_n` (function, line 44) `char* bus_label_unescape_n(const char *f, size_t l)`

## src/basic/bus-label.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_label_unescape` (function, line 8) `static inline char* bus_label_unescape(const char *f)`

## src/basic/capability-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capability_to_name` (function, line 19) `const char* capability_to_name(int id)`
  - `capability_to_string` (function, line 28) `const char* capability_to_string(int id, char buf[static CAPABILITY_TO_STRING_MAX])`
  - `capability_from_name` (function, line 44) `int capability_from_name(const char *name)`
  - `cap_last_cap` (function, line 72) `* will return one higher than cap_last_cap(). */
unsigned capability_list_length(void)`
  - `capability_set_to_string` (function, line 76) `int capability_set_to_string(uint64_t set, char **ret)`
  - `capability_set_to_string_negative` (function, line 104) `int capability_set_to_string_negative(uint64_t set, char **ret)`
  - `capability_set_to_strv` (function, line 135) `int capability_set_to_strv(uint64_t set, char ***ret)`
  - `capability_set_from_string` (function, line 159) `int capability_set_from_string(const char *s, uint64_t *ret)`

## src/basic/capability-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CAPABILITY_TO_STRING_MAX` (macro, line 9)
  - `CAPABILITY_TO_STRING` (macro, line 13)

## src/basic/capability-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capability_get` (function, line 22) `int capability_get(CapabilityQuintet *ret)`
  - `capability_apply` (function, line 45) `static int capability_apply(const CapabilityQuintet *q)`
  - `cap_last_cap` (function, line 68) `unsigned cap_last_cap(void)`
  - `have_effective_cap` (function, line 122) `int have_effective_cap(unsigned cap)`
  - `have_inheritable_cap` (function, line 135) `int have_inheritable_cap(unsigned cap)`
  - `capability_ambient_set_apply` (function, line 148) `int capability_ambient_set_apply(uint64_t set, bool also_inherit)`
  - `capability_gain_cap_setpcap` (function, line 197) `int capability_gain_cap_setpcap(void)`
  - `capability_bounding_set_drop` (function, line 222) `int capability_bounding_set_drop(uint64_t keep, bool right_now)`
  - `drop_from_file` (function, line 276) `static int drop_from_file(const char *fn, uint64_t keep)`
  - `capability_bounding_set_drop_usermode` (function, line 302) `int capability_bounding_set_drop_usermode(uint64_t keep)`
  - `drop_privileges` (function, line 316) `int drop_privileges(uid_t uid, gid_t gid, uint64_t keep_capabilities)`
  - `change_capability` (function, line 364) `static int change_capability(unsigned cap, bool b)`
  - `drop_capability` (function, line 387) `int drop_capability(unsigned cap)`
  - `keep_capability` (function, line 391) `int keep_capability(unsigned cap)`
  - `capability_quintet_mangle` (function, line 395) `bool capability_quintet_mangle(CapabilityQuintet *q)`
  - `capability_quintet_enforce` (function, line 423) `int capability_quintet_enforce(const CapabilityQuintet *q)`
  - `capability_get_ambient` (function, line 508) `int capability_get_ambient(uint64_t *ret)`
  - `pidref_get_capability` (function, line 526) `int pidref_get_capability(const PidRef *pidref, CapabilityQuintet *ret)`
  - `FOREACH_ELEMENT` (function, line 564) `FOREACH_ELEMENT(i, fields)`

## src/basic/capability-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CapabilityQuintet` (struct, line 24)
  - `capability_is_set` (function, line 41) `static inline bool capability_is_set(uint64_t v)`
  - `all_capabilities` (function, line 61) `static inline uint64_t all_capabilities(void)`
  - `cap_test_all` (function, line 65) `static inline bool cap_test_all(uint64_t caps)`
  - `capability_quintet_is_set` (function, line 69) `static inline bool capability_quintet_is_set(const CapabilityQuintet *q)`
  - `capability_quintet_is_fully_set` (function, line 77) `static inline bool capability_quintet_is_fully_set(const CapabilityQuintet *q)`
  - `capability_quintet_equal` (function, line 85) `static inline bool capability_quintet_equal(const CapabilityQuintet *a, const CapabilityQuintet *b)`
  - `CAP_MASK_UNSET` (macro, line 10)
  - `CAP_MASK_ALL` (macro, line 13)
  - `CAP_LIMIT` (macro, line 17)
  - `CAP_TO_MASK_CORRECTED` (macro, line 22)
  - `CAPABILITY_QUINTET_NULL` (macro, line 32)

## src/basic/capsule-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capsule_name_is_valid` (function, line 8) `int capsule_name_is_valid(const char *name)`

## src/basic/capsule-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/cgroup-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cg_is_available` (function, line 37) `int cg_is_available(void)`
  - `cg_path_open` (function, line 50) `int cg_path_open(const char *path)`
  - `cg_cgroupid_open` (function, line 61) `int cg_cgroupid_open(int cgroupfs_fd, uint64_t id)`
  - `cg_path_from_cgroupid` (function, line 85) `int cg_path_from_cgroupid(int cgroupfs_fd, uint64_t id, char **ret)`
  - `cg_enumerate_processes` (function, line 106) `int cg_enumerate_processes(const char *path, FILE **ret)`
  - `cg_read_pid` (function, line 125) `int cg_read_pid(FILE *f, pid_t *ret, CGroupFlags flags)`
  - `cg_read_pidref` (function, line 162) `int cg_read_pidref(FILE *f, PidRef *ret, CGroupFlags flags)`
  - `cg_kill_supported` (function, line 192) `bool cg_kill_supported(void)`
  - `cg_enumerate_subgroups` (function, line 208) `int cg_enumerate_subgroups(const char *path, DIR **ret)`
  - `cg_read_subgroup` (function, line 229) `int cg_read_subgroup(DIR *d, char **ret)`
  - `FOREACH_DIRENT_ALL` (function, line 233) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `cg_kill` (function, line 247) `int cg_kill(
                const char *path,
                int sig,
                CGroupFla...`
  - `cg_kill_recursive` (function, line 352) `int cg_kill_recursive(
                const char *path,
                int sig,
               ...`
  - `cg_kill_kernel_sigkill` (function, line 408) `int cg_kill_kernel_sigkill(const char *path)`
  - `cg_get_path` (function, line 431) `int cg_get_path(const char *path, const char *suffix, char **ret)`
  - `cg_set_xattr` (function, line 447) `int cg_set_xattr(const char *path, const char *name, const void *value, size_t size, int flags)`
  - `cg_get_xattr` (function, line 462) `int cg_get_xattr(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `cg_get_xattr_bool` (function, line 476) `int cg_get_xattr_bool(const char *path, const char *name)`
  - `cg_remove_xattr` (function, line 490) `int cg_remove_xattr(const char *path, const char *name)`
  - `cg_pid_get_path` (function, line 504) `int cg_pid_get_path(pid_t pid, char **ret_path)`
  - `cg_pidref_get_path` (function, line 555) `int cg_pidref_get_path(const PidRef *pidref, char **ret_path)`
  - `cg_is_empty` (function, line 583) `int cg_is_empty(const char *path)`
  - `cg_split_spec` (function, line 605) `int cg_split_spec(const char *spec, char **ret_controller, char **ret_path)`
  - `cg_get_root_path` (function, line 667) `int cg_get_root_path(char **ret_path)`
  - `cg_shift_path` (function, line 685) `int cg_shift_path(const char *cgroup, const char *root, const char **ret_shifted)`
  - `cg_pid_get_path_shifted` (function, line 707) `int cg_pid_get_path_shifted(pid_t pid, const char *root, char **ret_cgroup)`
  - `cg_path_decode_unit` (function, line 731) `int cg_path_decode_unit(const char *cgroup, char **ret_unit)`
  - `valid_slice_name` (function, line 750) `static bool valid_slice_name(const char *p, size_t n)`
  - `skip_slices` (function, line 763) `static const char* skip_slices(const char *p)`
  - `cg_path_get_unit_full` (function, line 781) `int cg_path_get_unit_full(const char *path, char **ret_unit, char **ret_subgroup)`
  - `cg_path_get_unit_path` (function, line 821) `int cg_path_get_unit_path(const char *path, char **ret)`
  - `cg_pid_get_unit_full` (function, line 843) `int cg_pid_get_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup)`
  - `cg_pidref_get_unit_full` (function, line 854) `int cg_pidref_get_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup)`
  - `skip_session` (function, line 878) `static const char* skip_session(const char *p)`
  - `skip_user_manager` (function, line 910) `static const char* skip_user_manager(const char *p)`
  - `skip_user_prefix` (function, line 946) `static const char* skip_user_prefix(const char *path)`
  - `cg_path_get_user_unit_full` (function, line 963) `int cg_path_get_user_unit_full(const char *path, char **ret_unit, char **ret_subgroup)`
  - `cg_pid_get_user_unit_full` (function, line 977) `int cg_pid_get_user_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup)`
  - `cg_pidref_get_user_unit_full` (function, line 988) `int cg_pidref_get_user_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup)`
  - `cg_path_get_machine_name` (function, line 1012) `int cg_path_get_machine_name(const char *path, char **ret_machine)`
  - `cg_pid_get_machine_name` (function, line 1025) `int cg_pid_get_machine_name(pid_t pid, char **ret_machine)`
  - `cg_path_get_session` (function, line 1036) `int cg_path_get_session(const char *path, char **ret_session)`
  - `cg_pid_get_session` (function, line 1064) `int cg_pid_get_session(pid_t pid, char **ret_session)`
  - `cg_pidref_get_session` (function, line 1075) `int cg_pidref_get_session(const PidRef *pidref, char **ret)`
  - `cg_path_get_owner_uid` (function, line 1097) `int cg_path_get_owner_uid(const char *path, uid_t *ret_uid)`
  - `cg_pid_get_owner_uid` (function, line 1123) `int cg_pid_get_owner_uid(pid_t pid, uid_t *ret_uid)`
  - `cg_pidref_get_owner_uid` (function, line 1134) `int cg_pidref_get_owner_uid(const PidRef *pidref, uid_t *ret)`
  - `cg_path_get_slice` (function, line 1157) `int cg_path_get_slice(const char *p, char **ret_slice)`
  - `cg_pid_get_slice` (function, line 1187) `int cg_pid_get_slice(pid_t pid, char **ret_slice)`
  - `cg_path_get_user_slice` (function, line 1198) `int cg_path_get_user_slice(const char *p, char **ret_slice)`
  - `cg_pid_get_user_slice` (function, line 1211) `int cg_pid_get_user_slice(pid_t pid, char **ret_slice)`
  - `cg_needs_escape` (function, line 1222) `bool cg_needs_escape(const char *p)`
  - `cg_escape` (function, line 1255) `int cg_escape(const char *p, char **ret)`
  - `cg_unescape` (function, line 1282) `char* cg_unescape(const char *p)`
  - `cg_slice_to_path` (function, line 1294) `int cg_slice_to_path(const char *unit, char **ret)`
  - `cg_is_threaded` (function, line 1362) `int cg_is_threaded(const char *path)`
  - `cg_set_attribute` (function, line 1386) `int cg_set_attribute(const char *path, const char *attribute, const char *value)`
  - `cg_get_attribute` (function, line 1404) `int cg_get_attribute(const char *path, const char *attribute, char **ret)`
  - `cg_get_attribute_as_uint64` (function, line 1417) `int cg_get_attribute_as_uint64(const char *path, const char *attribute, uint64_t *ret)`
  - `cg_get_attribute_as_bool` (function, line 1443) `int cg_get_attribute_as_bool(const char *path, const char *attribute)`
  - `cg_get_owner` (function, line 1456) `int cg_get_owner(const char *path, uid_t *ret_uid)`
  - `cg_get_keyed_attribute` (function, line 1478) `int cg_get_keyed_attribute(
                const char *path,
                const char *attribu...`
  - `cg_mask_to_string` (function, line 1562) `int cg_mask_to_string(CGroupMask mask, char **ret)`
  - `cg_mask_from_string` (function, line 1604) `int cg_mask_from_string(const char *s, CGroupMask *ret)`
  - `cg_mask_supported_subtree` (function, line 1632) `int cg_mask_supported_subtree(const char *root, CGroupMask *ret)`
  - `cg_mask_supported` (function, line 1661) `int cg_mask_supported(CGroupMask *ret)`
  - `cg_is_delegated` (function, line 1672) `int cg_is_delegated(const char *path)`
  - `cg_is_delegated_fd` (function, line 1688) `int cg_is_delegated_fd(int fd)`
  - `cg_has_coredump_receive` (function, line 1701) `int cg_has_coredump_receive(const char *path)`
  - `cgroup_io_limits_list` (function, line 1729) `void cgroup_io_limits_list(void)`

## src/basic/cgroup-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CGROUP_WEIGHT_IS_OK` (function, line 78) `static inline bool CGROUP_WEIGHT_IS_OK(uint64_t x)`
  - `BFQ_WEIGHT` (function, line 108) `static inline uint64_t BFQ_WEIGHT(uint64_t io_weight)`
  - `cg_path_get_unit` (function, line 184) `static inline int cg_path_get_unit(const char *path, char **ret_unit)`
  - `cg_path_get_user_unit` (function, line 189) `static inline int cg_path_get_user_unit(const char *path, char **ret_unit)`
  - `cg_pid_get_unit` (function, line 204) `static inline int cg_pid_get_unit(pid_t pid, char **ret_unit)`
  - `cg_pidref_get_unit` (function, line 208) `static inline int cg_pidref_get_unit(const PidRef *pidref, char **ret_unit)`
  - `cg_pid_get_user_unit` (function, line 212) `static inline int cg_pid_get_user_unit(pid_t pid, char **ret_unit)`
  - `cg_pidref_get_user_unit` (function, line 216) `static inline int cg_pidref_get_user_unit(const PidRef *pidref, char **ret_unit)`
  - `SYSTEMD_CGROUP_CONTROLLER` (macro, line 5)
  - `CGROUP_CONTROLLER_TO_MASK` (macro, line 34)
  - `CGROUP_WEIGHT_INVALID` (macro, line 70)
  - `CGROUP_WEIGHT_IDLE` (macro, line 71)
  - `CGROUP_WEIGHT_MIN` (macro, line 72)
  - `CGROUP_WEIGHT_MAX` (macro, line 73)
  - `CGROUP_WEIGHT_DEFAULT` (macro, line 74)
  - `CGROUP_LIMIT_MIN` (macro, line 75)
  - `CGROUP_LIMIT_MAX` (macro, line 77)
  - `CGROUP_BFQ_WEIGHT_INVALID` (macro, line 102)
  - `CGROUP_BFQ_WEIGHT_MIN` (macro, line 103)
  - `CGROUP_BFQ_WEIGHT_MAX` (macro, line 104)
  - `CGROUP_BFQ_WEIGHT_DEFAULT` (macro, line 105)

## src/basic/chase.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_unsafe_transition` (function, line 33) `static bool uid_unsafe_transition(uid_t a, uid_t b)`
  - `statx_unsafe_transition` (function, line 45) `int statx_unsafe_transition(const struct statx *a, const struct statx *b)`
  - `stat_unsafe_transition` (function, line 55) `bool stat_unsafe_transition(const struct stat *a, const struct stat *b)`
  - `log_unsafe_transition` (function, line 62) `static int log_unsafe_transition(int a, int b, const char *path, ChaseFlags flags)`
  - `log_autofs_mount_point` (function, line 82) `static int log_autofs_mount_point(int fd, const char *path, ChaseFlags flags)`
  - `log_prohibited_symlink` (function, line 95) `static int log_prohibited_symlink(int fd, ChaseFlags flags)`
  - `openat_opath_with_automount` (function, line 110) `static int openat_opath_with_automount(int dir_fd, const char *path, bool automount)`
  - `chaseat_needs_absolute` (function, line 138) `static int chaseat_needs_absolute(int dir_fd, const char *path)`
  - `chaseat` (function, line 145) `int chaseat(int dir_fd, const char *path, ChaseFlags flags, char **ret_path, int *ret_fd)`
  - `chase` (function, line 742) `int chase(const char *path, const char *root, ChaseFlags flags, char **ret_path, int *ret_fd)`
  - `chaseat_prefix_root` (function, line 844) `int chaseat_prefix_root(const char *path, const char *root, char **ret)`
  - `chase_extract_filename` (function, line 880) `int chase_extract_filename(const char *path, const char *root, char **ret)`
  - `chase_and_open` (function, line 920) `int chase_and_open(
                const char *path,
                const char *root,
         ...`
  - `chase_and_opendir` (function, line 968) `int chase_and_opendir(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path...`
  - `chase_and_stat` (function, line 1003) `int chase_and_stat(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path, s...`
  - `chase_and_access` (function, line 1031) `int chase_and_access(const char *path, const char *root, ChaseFlags chase_flags, int access_mode,...`
  - `chase_and_fopen_unlocked` (function, line 1059) `int chase_and_fopen_unlocked(
                const char *path,
                const char *root,...`
  - `chase_and_unlink` (function, line 1094) `int chase_and_unlink(const char *path, const char *root, ChaseFlags chase_flags, int unlink_flags...`
  - `chase_and_open_parent` (function, line 1119) `int chase_and_open_parent(const char *path, const char *root, ChaseFlags chase_flags, char **ret_...`
  - `chase_and_openat` (function, line 1131) `int chase_and_openat(
                int dir_fd,
                const char *path,
             ...`
  - `chase_and_opendirat` (function, line 1182) `int chase_and_opendirat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, DI...`
  - `chase_and_statat` (function, line 1217) `int chase_and_statat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, struc...`
  - `chase_and_accessat` (function, line 1245) `int chase_and_accessat(int dir_fd, const char *path, ChaseFlags chase_flags, int access_mode, cha...`
  - `chase_and_fopenat_unlocked` (function, line 1273) `int chase_and_fopenat_unlocked(
                int dir_fd,
                const char *path,
   ...`
  - `chase_and_unlinkat` (function, line 1308) `int chase_and_unlinkat(int dir_fd, const char *path, ChaseFlags chase_flags, int unlink_flags, ch...`
  - `chase_and_open_parent_at` (function, line 1333) `int chase_and_open_parent_at(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_fil...`
  - `CHASE_NO_SHORTCUT_MASK` (macro, line 20)

## src/basic/chase.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CHASE_MAX` (macro, line 39)

## src/basic/chattr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chattr_full` (function, line 15) `int chattr_full(
              int dir_fd,
              const char *path,
              unsigned...`
  - `BIT_FOREACH` (function, line 95) `BIT_FOREACH(i, mask)`
  - `read_attr_fd` (function, line 133) `int read_attr_fd(int fd, unsigned *ret)`
  - `read_attr_at` (function, line 153) `int read_attr_at(int dir_fd, const char *path, unsigned *ret)`
  - `read_fs_xattr_fd` (function, line 173) `int read_fs_xattr_fd(int fd, uint32_t *ret_xflags, uint32_t *ret_projid)`
  - `set_proj_id` (function, line 195) `int set_proj_id(int fd, uint32_t proj_id)`
  - `set_proj_id_cb` (function, line 222) `static int set_proj_id_cb(
                RecurseDirEvent event,
                const char *pat...`
  - `set_proj_id_recursive` (function, line 240) `int set_proj_id_recursive(int fd, uint32_t proj_id)`
  - `inode_type_can_chattr` (function, line 251) `bool inode_type_can_chattr(mode_t mode)`

## src/basic/chattr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `chattr_at` (function, line 41) `static inline int chattr_at(int dir_fd, const char *path, unsigned value, unsigned mask)`
  - `chattr_fd` (function, line 44) `static inline int chattr_fd(int fd, unsigned value, unsigned mask)`
  - `chattr_path` (function, line 47) `static inline int chattr_path(const char *path, unsigned value, unsigned mask)`
  - `chattr_secret` (function, line 62) `static inline int chattr_secret(int fd, ChattrApplyFlags flags)`
  - `CHATTR_EARLY_FL` (macro, line 11)
  - `CHATTR_ALL_FL` (macro, line 17)
  - `CHATTR_SECRET_FLAGS` (macro, line 61)

## src/basic/cleanup-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dispatch_void_func` (function, line 95) `static inline void dispatch_void_func(void_func_t *f)`
  - `free_and_replace_full` (macro, line 9)
  - `unref_and_replace_full` (macro, line 22)
  - `_DEFINE_TRIVIAL_REF_FUNC` (macro, line 30)
  - `_DEFINE_TRIVIAL_UNREF_FUNC` (macro, line 44)
  - `DEFINE_TRIVIAL_REF_FUNC` (macro, line 57)
  - `DEFINE_PRIVATE_TRIVIAL_REF_FUNC` (macro, line 60)
  - `DEFINE_PUBLIC_TRIVIAL_REF_FUNC` (macro, line 62)
  - `DEFINE_TRIVIAL_UNREF_FUNC` (macro, line 64)
  - `DEFINE_PRIVATE_TRIVIAL_UNREF_FUNC` (macro, line 67)
  - `DEFINE_PUBLIC_TRIVIAL_UNREF_FUNC` (macro, line 69)
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (macro, line 71)
  - `DECLARE_TRIVIAL_REF_FUNC` (macro, line 75)
  - `DECLARE_TRIVIAL_UNREF_FUNC` (macro, line 78)
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (macro, line 81)
  - `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC` (macro, line 85)
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (macro, line 89)
  - `DEFER_VOID_CALL` (macro, line 104)
  - `_DEFER_VOID_CALL` (macro, line 105)

## src/basic/compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `zstd_ret_to_errno` (function, line 84) `static int zstd_ret_to_errno(size_t ret)`
  - `lzma_end_wrapper` (function, line 114) `static inline void lzma_end_wrapper(lzma_stream *ls)`
  - `compression_supported` (function, line 137) `bool compression_supported(Compression c)`
  - `dlopen_lzma` (function, line 150) `int dlopen_lzma(void)`
  - `compress_blob_xz` (function, line 172) `int compress_blob_xz(const void *src, uint64_t src_size,
                     void *dst, size_t d...`
  - `dlopen_lz4` (function, line 222) `int dlopen_lz4(void)`
  - `compress_blob_lz4` (function, line 253) `int compress_blob_lz4(const void *src, uint64_t src_size,
                      void *dst, size_t...`
  - `dlopen_zstd` (function, line 290) `int dlopen_zstd(void)`
  - `compress_blob_zstd` (function, line 322) `int compress_blob_zstd(
                const void *src, uint64_t src_size,
                void ...`
  - `decompress_blob_xz` (function, line 351) `int decompress_blob_xz(
                const void *src,
                uint64_t src_size,
     ...`
  - `decompress_blob_lz4` (function, line 415) `int decompress_blob_lz4(
                const void *src,
                uint64_t src_size,
    ...`
  - `decompress_blob_zstd` (function, line 456) `int decompress_blob_zstd(
                const void *src,
                uint64_t src_size,
   ...`
  - `decompress_blob` (function, line 514) `int decompress_blob(
                Compression compression,
                const void *src,
  ...`
  - `decompress_startswith_xz` (function, line 540) `int decompress_startswith_xz(
                const void *src,
                uint64_t src_size,...`
  - `decompress_startswith_lz4` (function, line 606) `int decompress_startswith_lz4(
                const void *src,
                uint64_t src_size...`
  - `decompress_startswith_zstd` (function, line 679) `int decompress_startswith_zstd(
                const void *src,
                uint64_t src_siz...`
  - `decompress_startswith` (function, line 737) `int decompress_startswith(
                Compression compression,
                const void *s...`
  - `compress_stream_xz` (function, line 772) `int compress_stream_xz(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `compress_stream_lz4` (function, line 858) `int compress_stream_lz4(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `decompress_stream_xz` (function, line 951) `int decompress_stream_xz(int fdf, int fdt, uint64_t max_bytes)`
  - `decompress_stream_lz4` (function, line 1031) `int decompress_stream_lz4(int fdf, int fdt, uint64_t max_bytes)`
  - `compress_stream_zstd` (function, line 1103) `int compress_stream_zstd(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `decompress_stream_zstd` (function, line 1212) `int decompress_stream_zstd(int fdf, int fdt, uint64_t max_bytes)`
  - `decompress_stream` (function, line 1326) `int decompress_stream(const char *filename, int fdf, int fdt, uint64_t max_bytes)`
  - `ALIGN_8` (macro, line 118)
  - `LZ4_BUFSIZE` (macro, line 856)

## src/basic/compress.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `compress_blob` (function, line 66) `static inline int compress_blob(
                Compression compression,
                const v...`
  - `compress_stream` (function, line 83) `static inline int compress_stream(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompresse...`
  - `default_compression_extension` (function, line 96) `static inline const char* default_compression_extension(void)`

## src/basic/conf-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `conf_file_free` (function, line 22) `ConfFile* conf_file_free(ConfFile *c)`
  - `conf_file_free_many` (function, line 35) `void conf_file_free_many(ConfFile **array, size_t n)`
  - `conf_files_log_level` (function, line 42) `static int conf_files_log_level(ConfFilesFlags flags)`
  - `prepare_dirs` (function, line 46) `static int prepare_dirs(
                const char *root,
                ConfFilesFlags flags,
...`
  - `conf_file_prefix_root` (function, line 103) `static int conf_file_prefix_root(ConfFile *c, const char *root, ConfFilesFlags flags)`
  - `conf_files_need_stat` (function, line 130) `static bool conf_files_need_stat(ConfFilesFlags flags)`
  - `conf_files_chase_flags` (function, line 134) `static ChaseFlags conf_files_chase_flags(ConfFilesFlags flags)`
  - `conf_file_chase_and_verify` (function, line 145) `static int conf_file_chase_and_verify(
                const char *root,          /* for logging,...`
  - `conf_file_new_at` (function, line 272) `int conf_file_new_at(
                const char *path,
                const char *root,
       ...`
  - `conf_file_new` (function, line 342) `int conf_file_new(const char *path, const char *root, ConfFilesFlags flags, ConfFile **ret)`
  - `files_add` (function, line 381) `static int files_add(
                DIR *dir,
                const char *original_dirpath,
   ...`
  - `FOREACH_DIRENT` (function, line 405) `FOREACH_DIRENT(de, dir, return log_full_errno(log_level, errno, "Failed to read directory '%s%s':...`
  - `dump_files` (function, line 482) `static int dump_files(Hashmap *fh, const char *root, ConfFilesFlags flags, ConfFile ***ret_files,...`
  - `copy_and_sort_files_from_hashmap` (function, line 513) `static int copy_and_sort_files_from_hashmap(
                Hashmap *fh,
                const c...`
  - `FOREACH_ARRAY` (function, line 535) `FOREACH_ARRAY(i, files, n_files)`
  - `insert_replacement` (function, line 583) `static int insert_replacement(Hashmap **fh, ConfFile *replacement, ConfFilesFlags flags, const Co...`
  - `conf_files_list_impl` (function, line 613) `static int conf_files_list_impl(
                const char *suffix,
                const char *...`
  - `STRV_FOREACH` (function, line 640) `STRV_FOREACH(p, dirs)`
  - `conf_files_list_strv` (function, line 676) `int conf_files_list_strv(
                char ***ret,
                const char *suffix,
      ...`
  - `conf_files_list_strv_full` (function, line 703) `int conf_files_list_strv_full(
                const char *suffix,
                const char *ro...`
  - `conf_files_list_strv_at` (function, line 732) `int conf_files_list_strv_at(
                char ***ret,
                const char *suffix,
   ...`
  - `conf_files_list_strv_at_full` (function, line 756) `int conf_files_list_strv_at_full(
                const char *suffix,
                int rfd,
  ...`
  - `conf_files_list` (function, line 782) `int conf_files_list(char ***ret, const char *suffix, const char *root, ConfFilesFlags flags, cons...`
  - `conf_files_list_full` (function, line 786) `int conf_files_list_full(const char *suffix, const char *root, ConfFilesFlags flags, const char *...`
  - `conf_files_list_at` (function, line 790) `int conf_files_list_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, const char...`
  - `conf_files_list_at_full` (function, line 794) `int conf_files_list_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char *dir, C...`
  - `conf_files_list_nulstr` (function, line 798) `int conf_files_list_nulstr(char ***ret, const char *suffix, const char *root, ConfFilesFlags flag...`
  - `conf_files_list_nulstr_full` (function, line 810) `int conf_files_list_nulstr_full(const char *suffix, const char *root, ConfFilesFlags flags, const...`
  - `conf_files_list_nulstr_at` (function, line 823) `int conf_files_list_nulstr_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, con...`
  - `conf_files_list_nulstr_at_full` (function, line 835) `int conf_files_list_nulstr_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char ...`
  - `conf_files_list_with_replacement` (function, line 848) `int conf_files_list_with_replacement(
                const char *root,
                char **co...`
  - `conf_files_list_dropins` (function, line 892) `int conf_files_list_dropins(
                char ***ret,
                const char *dropin_dirn...`
  - `conf_file_read` (function, line 927) `int conf_file_read(
                const char *root,
                const char **config_dirs,
 ...`

## src/basic/conf-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ConfFile` (struct, line 21)

## src/basic/confidential-virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cpuid` (function, line 21) `static void cpuid(uint32_t *eax, uint32_t *ebx, uint32_t *ecx, uint32_t *edx)`
  - `cpuid_leaf` (function, line 27) `static uint32_t cpuid_leaf(uint32_t eax, char ret_sig[static 13], bool swapped)`
  - `msr` (function, line 46) `static uint64_t msr(uint64_t index)`
  - `detect_hyperv_cvm` (function, line 79) `static bool detect_hyperv_cvm(uint32_t isoltype)`
  - `detect_sev` (function, line 110) `static ConfidentialVirtualization detect_sev(void)`
  - `detect_tdx` (function, line 157) `static ConfidentialVirtualization detect_tdx(void)`
  - `detect_hypervisor` (function, line 182) `static bool detect_hypervisor(void)`
  - `detect_confidential_virtualization_impl` (function, line 197) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 214) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 231) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 243) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization` (function, line 248) `ConfidentialVirtualization detect_confidential_virtualization(void)`
  - `MSR_DEVICE` (macro, line 44)

## src/basic/confidential-virt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/constants.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DEFAULT_RESTART_USEC` (macro, line 5)
  - `DEFAULT_TIMEOUT_USEC` (macro, line 9)
  - `DEFAULT_USER_TIMEOUT_USEC` (macro, line 11)
  - `DEFAULT_CONFIRM_USEC` (macro, line 13)
  - `DAEMON_RELOAD_TIMEOUT_SEC` (macro, line 18)
  - `DEFAULT_START_LIMIT_INTERVAL` (macro, line 19)
  - `DEFAULT_START_LIMIT_BURST` (macro, line 21)
  - `DEFAULT_EXIT_USEC` (macro, line 26)
  - `DEFAULT_UNIX_MAX_DGRAM_QLEN` (macro, line 29)
  - `SIGNALS_CRASH_HANDLER` (macro, line 30)
  - `SIGNALS_IGNORE` (macro, line 32)
  - `NOTIFY_FD_MAX` (macro, line 33)
  - `NOTIFY_BUFFER_MAX` (macro, line 35)
  - `CONF_PATHS_NULSTR` (macro, line 39)
  - `CONF_PATHS` (macro, line 44)
  - `CONF_PATHS_STRV` (macro, line 50)
  - `HIGH_RLIMIT_MEMLOCK` (macro, line 55)
  - `DEFAULT_RLIMIT_MEMLOCK` (macro, line 59)
  - `VARLINK_PATH_MANAGED_OOM_SYSTEM` (macro, line 62)
  - `VARLINK_PATH_MANAGED_OOM_USER` (macro, line 64)
  - `VARLINK_PATH_MACHINED_USERDB` (macro, line 66)
  - `VARLINK_PATH_MACHINED_RESOLVE_HOOK` (macro, line 68)
  - `VARLINK_DIR_OOMD_PREKILL_HOOK` (macro, line 70)
  - `KERNEL_BASELINE_VERSION` (macro, line 73)

## src/basic/device-nodes.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `allow_listed_char_for_devnode` (function, line 12) `int allow_listed_char_for_devnode(char c, const char *additional)`
  - `encode_devnode_name` (function, line 20) `int encode_devnode_name(const char *str, char *str_enc, size_t len)`
  - `devnode_same` (function, line 63) `int devnode_same(const char *a, const char *b)`

## src/basic/device-nodes.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/devnum-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_devnum` (function, line 14) `int parse_devnum(const char *s, dev_t *ret)`
  - `device_path_make_major_minor` (function, line 44) `int device_path_make_major_minor(mode_t mode, dev_t devnum, char **ret)`
  - `device_path_make_inaccessible` (function, line 62) `int device_path_make_inaccessible(mode_t mode, char **ret)`
  - `device_path_make_canonical` (function, line 77) `int device_path_make_canonical(mode_t mode, dev_t devnum, char **ret)`
  - `device_path_parse_major_minor` (function, line 97) `int device_path_parse_major_minor(const char *path, mode_t *ret_mode, dev_t *ret_devnum)`
  - `format_devnum` (function, line 139) `char* format_devnum(dev_t d, char buf[static DEVNUM_STR_MAX])`

## src/basic/devnum-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `devnum_set_and_equal` (function, line 36) `static inline bool devnum_set_and_equal(dev_t a, dev_t b)`
  - `devnum_is_zero` (function, line 52) `static inline bool devnum_is_zero(dev_t d)`
  - `DEVNUM_MAJOR_MAX` (macro, line 9)
  - `DEVNUM_MINOR_MAX` (macro, line 11)
  - `DEVICE_MAJOR_VALID` (macro, line 18)
  - `DEVICE_MINOR_VALID` (macro, line 25)
  - `DEVNUM_STR_MAX` (macro, line 44)
  - `DEVNUM_FORMAT_STR` (macro, line 45)
  - `DEVNUM_FORMAT_VAL` (macro, line 47)
  - `FORMAT_DEVNUM` (macro, line 50)
  - `DEVNUM_TO_PTR` (macro, line 56)
  - `PTR_TO_DEVNUM` (macro, line 58)

## src/basic/dirent-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dirent_ensure_type` (function, line 10) `int dirent_ensure_type(int dir_fd, struct dirent *de)`
  - `dirent_is_file` (function, line 47) `bool dirent_is_file(const struct dirent *de)`
  - `dirent_is_file_with_suffix` (function, line 59) `bool dirent_is_file_with_suffix(const struct dirent *de, const char *suffix)`
  - `readdir_ensure_type` (function, line 74) `struct dirent* readdir_ensure_type(DIR *d)`
  - `readdir_no_dot` (function, line 101) `struct dirent* readdir_no_dot(DIR *d)`

## src/basic/dirent-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FOREACH_DIRENT_ALL` (macro, line 15)
  - `FOREACH_DIRENT` (macro, line 24)
  - `DIRENT_SIZE_MAX` (macro, line 32)
  - `FOREACH_DIRENT_IN_BUFFER` (macro, line 48)
  - `DEFINE_DIRENT_BUFFER` (macro, line 53)

## src/basic/dlfcn-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `safe_dlclose` (function, line 6) `void* safe_dlclose(void *dl)`
  - `dlsym_many_or_warnv` (function, line 14) `static int dlsym_many_or_warnv(void *dl, int log_level, va_list ap)`
  - `dlsym_many_or_warn_sentinel` (function, line 38) `int dlsym_many_or_warn_sentinel(void *dl, int log_level, ...)`
  - `dlopen_verbose` (function, line 49) `int dlopen_verbose(void **dlp, const char *filename)`
  - `dlopen_many_sym_or_warn_sentinel` (function, line 70) `int dlopen_many_sym_or_warn_sentinel(void **dlp, const char *filename, int log_level, ...)`
  - `block_dlopen` (function, line 99) `void block_dlopen(void)`
  - `dlopen_safe` (function, line 103) `int dlopen_safe(const char *filename, void **ret, const char **reterr_dlerror)`

## src/basic/dlfcn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlclosep` (function, line 9) `static inline void dlclosep(void **dlp)`
  - `dlsym_many_or_warn` (macro, line 17)
  - `dlopen_many_sym_or_warn` (macro, line 20)
  - `DLSYM_PROTOTYPE` (macro, line 22)
  - `DLSYM_ARG` (macro, line 29)
  - `DLSYM_ARG_FORCE` (macro, line 33)

## src/basic/dns-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DNS_LABEL_MAX` (macro, line 7)
  - `DNS_LABEL_ESCAPED_MAX` (macro, line 10)
  - `DNS_HOSTNAME_MAX` (macro, line 13)
  - `DNS_WIRE_FORMAT_HOSTNAME_MAX` (macro, line 16)
  - `DNS_N_LABELS_MAX` (macro, line 19)

## src/basic/efivars.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `var` (struct, line 226)
  - `efi_get_variable` (function, line 29) `int efi_get_variable(
                const char *variable,
                uint32_t *ret_attribu...`
  - `efi_get_variable_string` (function, line 170) `int efi_get_variable_string(const char *variable, char **ret)`
  - `efi_get_variable_path` (function, line 191) `int efi_get_variable_path(const char *variable, char **ret)`
  - `efi_verify_variable` (function, line 206) `static int efi_verify_variable(const char *variable, uint32_t attr, const void *value, size_t size)`
  - `efi_set_variable` (function, line 222) `int efi_set_variable(const char *variable, const void *value, size_t size)`
  - `efi_set_variable_string` (function, line 311) `int efi_set_variable_string(const char *variable, const char *value)`
  - `set_efi_boot` (function, line 323) `bool set_efi_boot(bool b)`
  - `is_efi_boot` (function, line 327) `bool is_efi_boot(void)`
  - `read_flag` (function, line 343) `static int read_flag(const char *variable)`
  - `is_efi_secure_boot` (function, line 363) `bool is_efi_secure_boot(void)`
  - `efi_get_secure_boot_mode` (function, line 380) `SecureBootMode efi_get_secure_boot_mode(void)`
  - `efi_tilt_backslashes` (function, line 407) `char *efi_tilt_backslashes(char *s)`
  - `EFI_N_RETRIES_NO_DELAY` (macro, line 26)
  - `EFI_N_RETRIES_TOTAL` (macro, line 27)
  - `EFI_RETRY_DELAY` (macro, line 28)

## src/basic/efivars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `efi_get_variable` (function, line 54) `static inline int efi_get_variable(const char *variable, uint32_t *attribute, void **value, size_...`
  - `efi_get_variable_string` (function, line 58) `static inline int efi_get_variable_string(const char *variable, char **ret)`
  - `efi_get_variable_path` (function, line 62) `static inline int efi_get_variable_path(const char *variable, char **ret)`
  - `efi_set_variable` (function, line 66) `static inline int efi_set_variable(const char *variable, const void *value, size_t size)`
  - `efi_set_variable_string` (function, line 70) `static inline int efi_set_variable_string(const char *variable, const char *p)`
  - `set_efi_boot` (function, line 74) `static inline bool set_efi_boot(bool b)`
  - `is_efi_boot` (function, line 78) `static inline bool is_efi_boot(void)`
  - `is_efi_secure_boot` (function, line 82) `static inline bool is_efi_secure_boot(void)`
  - `efi_get_secure_boot_mode` (function, line 86) `static inline SecureBootMode efi_get_secure_boot_mode(void)`
  - `EFI_VENDOR_LOADER` (macro, line 9)
  - `EFI_VENDOR_LOADER_STR` (macro, line 11)
  - `EFI_VENDOR_GLOBAL` (macro, line 12)
  - `EFI_VENDOR_GLOBAL_STR` (macro, line 13)
  - `EFI_VENDOR_DATABASE` (macro, line 14)
  - `EFI_VENDOR_DATABASE_STR` (macro, line 15)
  - `EFI_VENDOR_SYSTEMD` (macro, line 16)
  - `EFI_VENDOR_SYSTEMD_STR` (macro, line 17)
  - `EFI_VENDOR_SHIMLOCK` (macro, line 18)
  - `EFI_VENDOR_SHIMLOCK_STR` (macro, line 19)
  - `EFI_VARIABLE_NON_VOLATILE` (macro, line 20)
  - `EFI_VARIABLE_BOOTSERVICE_ACCESS` (macro, line 22)
  - `EFI_VARIABLE_RUNTIME_ACCESS` (macro, line 23)
  - `EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS` (macro, line 24)
  - `EFI_VENDOR_VARIABLE_STR` (macro, line 29)
  - `EFI_GLOBAL_VARIABLE_STR` (macro, line 31)
  - `EFI_LOADER_VARIABLE_STR` (macro, line 33)
  - `EFI_SYSTEMD_VARIABLE_STR` (macro, line 34)
  - `EFI_SHIMLOCK_VARIABLE_STR` (macro, line 35)
  - `EFIVAR_PATH` (macro, line 36)
  - `EFIVAR_CACHE_PATH` (macro, line 38)

## src/basic/env-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_env_file_internal` (function, line 26) `static int parse_env_file_internal(
                FILE *f,
                const char *fname,
 ...`
  - `check_utf8ness_and_warn` (function, line 292) `static int check_utf8ness_and_warn(
                const char *filename, unsigned line,
        ...`
  - `parse_env_file_push` (function, line 319) `static int parse_env_file_push(
                const char *filename, unsigned line,
            ...`
  - `parse_env_filev` (function, line 355) `int parse_env_filev(
                FILE *f,
                const char *fname,
                ...`
  - `parse_env_file_fdv` (function, line 371) `int parse_env_file_fdv(int fd, const char *fname, va_list ap)`
  - `parse_env_file_sentinel` (function, line 388) `int parse_env_file_sentinel(
                FILE *f,
                const char *fname,
        ...`
  - `parse_env_file_fd_sentinel` (function, line 405) `int parse_env_file_fd_sentinel(
                int fd,
                const char *fname, /* onl...`
  - `parse_env_datav` (function, line 422) `int parse_env_datav(
                const char *data,
                size_t size,
             ...`
  - `parse_env_data_sentinel` (function, line 440) `int parse_env_data_sentinel(
                const char *data,
                size_t size,
     ...`
  - `load_env_file_push` (function, line 456) `static int load_env_file_push(
                const char *filename, unsigned line,
             ...`
  - `load_env_file` (function, line 483) `int load_env_file(FILE *f, const char *fname, char ***ret)`
  - `load_env_file_push_pairs` (function, line 498) `static int load_env_file_push_pairs(
                const char *filename, unsigned line,
       ...`
  - `load_env_file_pairs` (function, line 531) `int load_env_file_pairs(FILE *f, const char *fname, char ***ret)`
  - `load_env_file_pairs_fd` (function, line 546) `int load_env_file_pairs_fd(int fd, const char *fname, char ***ret)`
  - `merge_env_file_push` (function, line 559) `static int merge_env_file_push(
                const char *filename, unsigned line,
            ...`
  - `merge_env_file` (function, line 595) `int merge_env_file(
                char ***env,
                FILE *f,
                const c...`
  - `env_file_fputs_escaped` (function, line 610) `static void env_file_fputs_escaped(FILE *f, const char *p)`
  - `env_file_fputs_assignment` (function, line 633) `void env_file_fputs_assignment(FILE *f, const char *k, const char *v)`
  - `write_env_var` (function, line 645) `static void write_env_var(FILE *f, const char *v)`
  - `write_env_file` (function, line 667) `int write_env_file(int dir_fd, const char *fname, char **headers, char **l, WriteEnvFileFlags flags)`
  - `STRV_FOREACH` (function, line 696) `STRV_FOREACH(i, headers)`
  - `write_vconsole_conf` (function, line 714) `int write_vconsole_conf(int dir_fd, const char *fname, char **l)`

## src/basic/env-file.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `parse_env_file` (macro, line 9)
  - `parse_env_file_fd` (macro, line 11)
  - `parse_env_data` (macro, line 15)

## src/basic/env-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sc_arg_max` (function, line 24) `size_t sc_arg_max(void)`
  - `env_name_is_valid_n` (function, line 30) `static bool env_name_is_valid_n(const char *e, size_t n)`
  - `env_name_is_valid` (function, line 56) `bool env_name_is_valid(const char *e)`
  - `env_value_is_valid` (function, line 60) `bool env_value_is_valid(const char *e)`
  - `env_assignment_is_valid` (function, line 80) `bool env_assignment_is_valid(const char *e)`
  - `strv_env_is_valid` (function, line 103) `bool strv_env_is_valid(char * const *e)`
  - `STRV_FOREACH` (function, line 105) `STRV_FOREACH(p, e)`
  - `strv_env_name_is_valid` (function, line 120) `bool strv_env_name_is_valid(char * const *l)`
  - `STRV_FOREACH` (function, line 122) `STRV_FOREACH(p, l)`
  - `strv_env_name_or_assignment_is_valid` (function, line 132) `bool strv_env_name_or_assignment_is_valid(char * const *l)`
  - `STRV_FOREACH` (function, line 134) `STRV_FOREACH(p, l)`
  - `env_append` (function, line 144) `static int env_append(char **e, char ***k, char **a)`
  - `_strv_env_merge` (function, line 186) `char** _strv_env_merge(char **first, ...)`
  - `env_match` (function, line 233) `static bool env_match(const char *t, const char *pattern)`
  - `env_entry_has_name` (function, line 259) `static bool env_entry_has_name(const char *entry, const char *name)`
  - `strv_env_delete` (function, line 272) `char** strv_env_delete(char **x, size_t n_lists, ...)`
  - `STRV_FOREACH` (function, line 286) `STRV_FOREACH(k, x)`
  - `strv_env_unset` (function, line 316) `char** strv_env_unset(char **l, const char *p)`
  - `strv_env_unset_many_internal` (function, line 339) `char** strv_env_unset_many_internal(char **l, ...)`
  - `strv_env_replace_consume` (function, line 373) `int strv_env_replace_consume(char ***l, char *p)`
  - `STRV_FOREACH` (function, line 393) `STRV_FOREACH(f, *l)
                if (env_entry_has_name(*f, name))`
  - `strv_env_replace_strdup` (function, line 408) `int strv_env_replace_strdup(char ***l, const char *assignment)`
  - `strv_env_replace_strdup_passthrough` (function, line 421) `int strv_env_replace_strdup_passthrough(char ***l, const char *assignment)`
  - `strv_env_assign` (function, line 450) `int strv_env_assign(char ***l, const char *key, const char *value)`
  - `strv_env_assignf` (function, line 470) `int strv_env_assignf(char ***l, const char *key, const char *valuef, ...)`
  - `_strv_env_assign_many` (function, line 499) `int _strv_env_assign_many(char ***l, ...)`
  - `strv_env_get_n` (function, line 541) `char* strv_env_get_n(char * const *l, const char *name, size_t k, ReplaceEnvFlags flags)`
  - `strv_env_pairs_get` (function, line 567) `char* strv_env_pairs_get(char **l, const char *name)`
  - `strv_env_get_merged` (function, line 579) `int strv_env_get_merged(char **l, char ***ret)`
  - `STRV_FOREACH_PAIR` (function, line 591) `STRV_FOREACH_PAIR(key, value, l)`
  - `strv_env_clean_with_callback` (function, line 607) `char** strv_env_clean_with_callback(char **l, void (*invalid_callback)(const char *p, void *userd...`
  - `STRV_FOREACH` (function, line 610) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 623) `STRV_FOREACH(q, p + 1)
                        if (strneq(*p, *q, n) && (*q)[n] == '=')`
  - `strv_extend_with_length` (function, line 642) `static int strv_extend_with_length(char ***l, const char *s, size_t n)`
  - `strv_env_get_n_validated` (function, line 652) `static int strv_env_get_n_validated(
                char **env,
                const char *name...`
  - `replace_env_full` (function, line 688) `int replace_env_full(
                const char *format,
                size_t length,
        ...`
  - `replace_env_argv` (function, line 891) `int replace_env_argv(
                char **argv,
                char **env,
                ch...`
  - `STRV_FOREACH` (function, line 911) `STRV_FOREACH(i, argv)`
  - `getenv_bool` (function, line 990) `int getenv_bool(const char *p)`
  - `secure_getenv_bool` (function, line 1000) `int secure_getenv_bool(const char *p)`
  - `secure_getenv_uint64` (function, line 1010) `int secure_getenv_uint64(const char *p, uint64_t *ret)`
  - `set_unset_env` (function, line 1022) `int set_unset_env(const char *name, const char *value, bool overwrite)`
  - `putenv_dup` (function, line 1031) `int putenv_dup(const char *assignment, bool override)`
  - `setenv_systemd_exec_pid` (function, line 1044) `int setenv_systemd_exec_pid(bool update_only)`
  - `setenv_systemd_log_level` (function, line 1064) `int setenv_systemd_log_level(void)`
  - `getenv_path_list` (function, line 1075) `int getenv_path_list(const char *name, char ***ret_paths)`
  - `STRV_FOREACH` (function, line 1091) `STRV_FOREACH(p, l)`
  - `getenv_steal_erase` (function, line 1113) `int getenv_steal_erase(const char *name, char **ret)`
  - `setenvf` (function, line 1147) `int setenvf(const char *name, bool overwrite, const char *valuef, ...)`
  - `VALID_BASH_ENV_NAME_CHARS` (macro, line 21)

## src/basic/env-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `replace_env` (function, line 19) `static inline int replace_env(const char *format, char **env, ReplaceEnvFlags flags, char **ret)`
  - `strv_env_get` (function, line 48) `static inline char* strv_env_get(char * const *x, const char *n)`
  - `strv_env_clean` (macro, line 30)
  - `strv_env_merge` (macro, line 33)
  - `strv_env_unset_many` (macro, line 38)
  - `strv_env_assign_many` (macro, line 45)

## src/basic/errno-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `errno_from_name` (function, line 13) `int errno_from_name(const char *name)`
  - `errno_name_no_fallback` (function, line 28) `const char* errno_name_no_fallback(int id)`
  - `errno_name_no_fallback` (function, line 36) `const char* errno_name_no_fallback(int id)`
  - `errno_name` (function, line 47) `const char* errno_name(int id, char buf[static ERRNO_NAME_BUF_LEN])`

## src/basic/errno-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `errno_is_valid` (function, line 8) `static inline bool errno_is_valid(int n)`
  - `ERRNO_NAME_BUF_LEN` (macro, line 12)
  - `ERRNO_NAME` (macro, line 18)

## src/basic/errno-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strerror_or_eof` (function, line 4) `const char* strerror_or_eof(int errnum, char *buf, size_t buflen)`

## src/basic/errno-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_reset_errno_` (function, line 21) `static inline void _reset_errno_(int *saved_errno)`
  - `negative_errno` (function, line 47) `static inline int negative_errno(void)`
  - `RET_NERRNO` (function, line 56) `static inline int RET_NERRNO(int ret)`
  - `errno_or_else` (function, line 89) `static inline int errno_or_else(int fallback)`
  - `ERRNO_IS_NEG_TRANSIENT` (function, line 110) `static inline bool ERRNO_IS_NEG_TRANSIENT(intmax_t r)`
  - `ERRNO_IS_NEG_DISCONNECT` (function, line 124) `static inline bool ERRNO_IS_NEG_DISCONNECT(intmax_t r)`
  - `ERRNO_IS_NEG_RESOURCE` (function, line 154) `static inline bool ERRNO_IS_NEG_RESOURCE(intmax_t r)`
  - `ERRNO_IS_NEG_NOT_SUPPORTED` (function, line 163) `static inline bool ERRNO_IS_NEG_NOT_SUPPORTED(intmax_t r)`
  - `ERRNO_IS_NEG_IOCTL_NOT_SUPPORTED` (function, line 177) `static inline bool ERRNO_IS_NEG_IOCTL_NOT_SUPPORTED(intmax_t r)`
  - `ERRNO_IS_NEG_PRIVILEGE` (function, line 183) `static inline bool ERRNO_IS_NEG_PRIVILEGE(intmax_t r)`
  - `ERRNO_IS_NEG_FS_WRITE_REFUSED` (function, line 191) `static inline bool ERRNO_IS_NEG_FS_WRITE_REFUSED(intmax_t r)`
  - `ERRNO_IS_NEG_DISK_SPACE` (function, line 197) `static inline bool ERRNO_IS_NEG_DISK_SPACE(intmax_t r)`
  - `ERRNO_IS_NEG_DEVICE_ABSENT` (function, line 206) `static inline bool ERRNO_IS_NEG_DEVICE_ABSENT(intmax_t r)`
  - `ERRNO_IS_NEG_DEVICE_ABSENT_OR_EMPTY` (function, line 215) `static inline bool ERRNO_IS_NEG_DEVICE_ABSENT_OR_EMPTY(intmax_t r)`
  - `ERRNO_IS_NEG_XATTR_ABSENT` (function, line 223) `static inline bool ERRNO_IS_NEG_XATTR_ABSENT(intmax_t r)`
  - `ERRNO_BUF_LEN` (macro, line 9)
  - `STRERROR` (macro, line 16)
  - `STRERROR_OR_EOF` (macro, line 20)
  - `PROTECT_ERRNO` (macro, line 28)
  - `UNPROTECT_ERRNO` (macro, line 31)
  - `LOCAL_ERRNO` (macro, line 37)
  - `return_with_errno` (macro, line 41)
  - `RET_GATHER` (macro, line 82)
  - `_DEFINE_ABS_WRAPPER` (macro, line 102)

## src/basic/escape.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cescape_char` (function, line 12) `int cescape_char(char c, char *buf)`
  - `cescape_length` (function, line 77) `char* cescape_length(const char *s, size_t n)`
  - `cunescape_one` (function, line 103) `int cunescape_one(const char *p, size_t length, char32_t *ret, bool *eight_bit, bool accept_nul)`
  - `cunescape_length_with_prefix` (function, line 289) `ssize_t cunescape_length_with_prefix(const char *s, size_t length, const char *prefix, UnescapeFl...`
  - `xescape_full` (function, line 364) `char* xescape_full(const char *s, const char *bad, size_t console_width, XEscapeFlags flags)`
  - `escape_non_printable_full` (function, line 440) `char* escape_non_printable_full(const char *str, size_t console_width, XEscapeFlags flags)`
  - `octescape` (function, line 449) `char* octescape(const char *s, size_t len)`
  - `decescape` (function, line 482) `char* decescape(const char *s, size_t len, const char *bad)`
  - `strcpy_backslash_escaped` (function, line 515) `static char* strcpy_backslash_escaped(char *t, const char *s, const char *bad)`
  - `shell_escape` (function, line 538) `char* shell_escape(const char *s, const char *bad)`
  - `shell_maybe_quote` (function, line 551) `char* shell_maybe_quote(const char *s, ShellEscapeFlags flags)`
  - `quote_command_line` (function, line 600) `char* quote_command_line(char * const *argv, ShellEscapeFlags flags)`
  - `STRV_FOREACH` (function, line 605) `STRV_FOREACH(a, argv)`

## src/basic/escape.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cescape` (function, line 39) `static inline char* cescape(const char *s)`
  - `cunescape_length` (function, line 46) `static inline ssize_t cunescape_length(const char *s, size_t length, UnescapeFlags flags, char **...`
  - `cunescape` (function, line 49) `static inline ssize_t cunescape(const char *s, UnescapeFlags flags, char **ret)`
  - `xescape` (function, line 59) `static inline char* xescape(const char *s, const char *bad)`
  - `SHELL_NEED_ESCAPE` (macro, line 8)
  - `SHELL_NEED_QUOTES` (macro, line 15)
  - `SHELL_NEED_ESCAPE_POSIX` (macro, line 22)

## src/basic/ether-addr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hw_addr_to_string_full` (function, line 13) `char* hw_addr_to_string_full(
                const struct hw_addr_data *addr,
                Ha...`
  - `hw_addr_set` (function, line 35) `struct hw_addr_data *hw_addr_set(struct hw_addr_data *addr, const uint8_t *bytes, size_t length)`
  - `hw_addr_compare` (function, line 44) `int hw_addr_compare(const struct hw_addr_data *a, const struct hw_addr_data *b)`
  - `hw_addr_hash_func` (function, line 57) `void hw_addr_hash_func(const struct hw_addr_data *p, struct siphash *state)`
  - `hw_addr_is_null` (function, line 65) `bool hw_addr_is_null(const struct hw_addr_data *addr)`
  - `ether_addr_to_string` (function, line 73) `char* ether_addr_to_string(const struct ether_addr *addr, char buffer[ETHER_ADDR_TO_STRING_MAX])`
  - `ether_addr_compare` (function, line 92) `int ether_addr_compare(const struct ether_addr *a, const struct ether_addr *b)`
  - `ether_addr_hash_func` (function, line 96) `static void ether_addr_hash_func(const struct ether_addr *p, struct siphash *state)`
  - `ether_addr_is_broadcast` (function, line 100) `bool ether_addr_is_broadcast(const struct ether_addr *addr)`
  - `parse_hw_addr_one_field` (function, line 108) `static int parse_hw_addr_one_field(const char **s, char sep, size_t len, uint8_t *buf)`
  - `parse_hw_addr_full` (function, line 166) `int parse_hw_addr_full(const char *s, size_t expected_len, struct hw_addr_data *ret)`
  - `parse_ether_addr` (function, line 252) `int parse_ether_addr(const char *s, struct ether_addr *ret)`
  - `ether_addr_mark_random` (function, line 267) `void ether_addr_mark_random(struct ether_addr *addr)`

## src/basic/ether-addr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hw_addr_data` (struct, line 14)
  - `parse_hw_addr` (function, line 26) `static inline int parse_hw_addr(const char *s, struct hw_addr_data *ret)`
  - `hw_addr_to_string` (function, line 40) `static inline char* hw_addr_to_string(const struct hw_addr_data *addr, char buffer[static HW_ADDR...`
  - `hw_addr_equal` (function, line 56) `static inline bool hw_addr_equal(const struct hw_addr_data *a, const struct hw_addr_data *b)`
  - `ether_addr_equal` (function, line 73) `static inline bool ether_addr_equal(const struct ether_addr *a, const struct ether_addr *b)`
  - `ether_addr_is_null` (function, line 78) `static inline bool ether_addr_is_null(const struct ether_addr *addr)`
  - `ether_addr_is_multicast` (function, line 84) `static inline bool ether_addr_is_multicast(const struct ether_addr *addr)`
  - `ether_addr_is_unicast` (function, line 89) `static inline bool ether_addr_is_unicast(const struct ether_addr *addr)`
  - `ether_addr_is_local` (function, line 93) `static inline bool ether_addr_is_local(const struct ether_addr *addr)`
  - `ether_addr_is_global` (function, line 99) `static inline bool ether_addr_is_global(const struct ether_addr *addr)`
  - `HW_ADDR_MAX_SIZE` (macro, line 12)
  - `HW_ADDR_TO_STRING_MAX` (macro, line 34)
  - `HW_ADDR_TO_STR_FULL` (macro, line 47)
  - `HW_ADDR_TO_STR` (macro, line 48)
  - `HW_ADDR_NULL` (macro, line 49)
  - `ETHER_ADDR_FORMAT_STR` (macro, line 63)
  - `ETHER_ADDR_FORMAT_VAL` (macro, line 65)
  - `ETHER_ADDR_TO_STRING_MAX` (macro, line 66)
  - `ETHER_ADDR_TO_STR` (macro, line 70)
  - `ETHER_ADDR_NULL` (macro, line 76)

## src/basic/extract-word.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extract_first_word` (function, line 9) `int extract_first_word(const char **p, char **ret, const char *separators, ExtractFlags flags)`
  - `extract_first_word_and_warn` (function, line 189) `int extract_first_word_and_warn(
                const char **p,
                char **ret,
    ...`
  - `extract_many_words_internal` (function, line 236) `int extract_many_words_internal(const char **p, const char *separators, unsigned flags, ...)`
  - `FOREACH_ARRAY` (function, line 271) `FOREACH_ARRAY(i, l, n)`

## src/basic/extract-word.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `extract_many_words` (macro, line 24)

## src/basic/fd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `close_nointr` (function, line 30) `int close_nointr(int fd)`
  - `safe_close` (function, line 51) `int safe_close(int fd)`
  - `safe_close_pair` (function, line 73) `void safe_close_pair(int p[static 2])`
  - `close_many` (function, line 87) `void close_many(const int fds[], size_t n_fds)`
  - `close_many_unset` (function, line 94) `void close_many_unset(int fds[], size_t n_fds)`
  - `close_many_and_free` (function, line 101) `void close_many_and_free(int *fds, size_t n_fds)`
  - `fclose_nointr` (function, line 108) `int fclose_nointr(FILE *f)`
  - `safe_fclose` (function, line 125) `FILE* safe_fclose(FILE *f)`
  - `safe_closedir` (function, line 138) `DIR* safe_closedir(DIR *d)`
  - `fd_nonblock` (function, line 149) `int fd_nonblock(int fd, bool nonblock)`
  - `stdio_disable_nonblock` (function, line 168) `int stdio_disable_nonblock(void)`
  - `fd_cloexec` (function, line 181) `int fd_cloexec(int fd, bool cloexec)`
  - `fd_cloexec_many` (function, line 197) `int fd_cloexec_many(const int fds[], size_t n_fds, bool cloexec)`
  - `FOREACH_ARRAY` (function, line 202) `FOREACH_ARRAY(fd, fds, n_fds)`
  - `fd_in_set` (function, line 212) `static bool fd_in_set(int fd, const int fds[], size_t n_fds)`
  - `FOREACH_ARRAY` (function, line 216) `FOREACH_ARRAY(i, fds, n_fds)`
  - `get_max_fd` (function, line 227) `int get_max_fd(void)`
  - `close_all_fds_frugal` (function, line 248) `int close_all_fds_frugal(const int except[], size_t n_except)`
  - `close_all_fds_special_case` (function, line 281) `static int close_all_fds_special_case(const int except[], size_t n_except)`
  - `close_all_fds_without_malloc` (function, line 318) `int close_all_fds_without_malloc(const int except[], size_t n_except)`
  - `close_all_fds` (function, line 332) `int close_all_fds(const int except[], size_t n_except)`
  - `pack_fds` (function, line 399) `int pack_fds(int fds[], size_t n_fds)`
  - `fd_validate` (function, line 446) `int fd_validate(int fd)`
  - `same_fd` (function, line 456) `int same_fd(int a, int b)`
  - `dup` (function, line 467) `* for dup()ed file descriptors, but not otherwise. If we don't have F_DUPFD_QUERY/kcmp() this wil...`
  - `fdname_is_valid` (function, line 544) `bool fdname_is_valid(const char *s)`
  - `fd_get_path` (function, line 571) `int fd_get_path(int fd, char **ret)`
  - `move_fd` (function, line 587) `int move_fd(int from, int to, int cloexec)`
  - `fd_move_above_stdio` (function, line 631) `int fd_move_above_stdio(int fd)`
  - `rearrange_stdio` (function, line 668) `int rearrange_stdio(int original_input_fd, int original_output_fd, int original_error_fd)`
  - `fd_reopen` (function, line 773) `int fd_reopen(int fd, int flags)`
  - `fd_reopen_propagate_append_and_position` (function, line 820) `int fd_reopen_propagate_append_and_position(int fd, int flags)`
  - `fd_reopen_condition` (function, line 860) `int fd_reopen_condition(
                int fd,
                int flags,
                int m...`
  - `fd_is_opath` (function, line 892) `int fd_is_opath(int fd)`
  - `fd_vet_accmode` (function, line 904) `int fd_vet_accmode(int fd, int mode)`
  - `fd_is_writable` (function, line 942) `int fd_is_writable(int fd)`
  - `fd_verify_safe_flags_full` (function, line 957) `int fd_verify_safe_flags_full(int fd, int extra_flags)`
  - `read_nr_open` (function, line 989) `unsigned read_nr_open(void)`
  - `fd_get_diskseq` (function, line 1013) `int fd_get_diskseq(int fd, uint64_t *ret)`
  - `is_literal_root` (function, line 1034) `static bool is_literal_root(const char *p)`
  - `path_is_root_at` (function, line 1043) `int path_is_root_at(int dir_fd, const char *path)`
  - `fds_inode_and_mount_same` (function, line 1074) `int fds_inode_and_mount_same(int fd1, int fd2)`
  - `resolve_xat_fdroot` (function, line 1103) `int resolve_xat_fdroot(int *fd, const char **path, char **ret_buffer)`
  - `format_proc_fd_path` (function, line 1129) `char* format_proc_fd_path(char buf[static PROC_FD_PATH_MAX], int fd)`
  - `accmode_to_string` (function, line 1136) `const char* accmode_to_string(int flags)`
  - `format_proc_pid_fd_path` (function, line 1149) `char* format_proc_pid_fd_path(char buf[static PROC_PID_FD_PATH_MAX], pid_t pid, int fd)`
  - `proc_fd_enoent_errno` (function, line 1157) `int proc_fd_enoent_errno(void)`
  - `MAX_FD_LOOP_LIMIT` (macro, line 29)

## src/basic/fd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `safe_close_above_stdio` (function, line 70) `static inline int safe_close_above_stdio(int fd)`
  - `close_fd_ptr` (function, line 77) `static inline void* close_fd_ptr(void *p)`
  - `closep` (function, line 90) `static inline void closep(int *fd)`
  - `close_pairp` (function, line 94) `static inline void close_pairp(int (*p)[2])`
  - `fclosep` (function, line 98) `static inline void fclosep(FILE **f)`
  - `make_null_stdio` (function, line 138) `static inline int make_null_stdio(void)`
  - `fd_verify_safe_flags` (function, line 164) `static inline int fd_verify_safe_flags(int fd)`
  - `path_is_root` (function, line 172) `static inline int path_is_root(const char *path)`
  - `dir_fd_is_root` (function, line 175) `static inline int dir_fd_is_root(int dir_fd)`
  - `dir_fd_is_root_or_cwd` (function, line 178) `static inline int dir_fd_is_root_or_cwd(int dir_fd)`
  - `format_proc_fd_path` (function, line 193) `format_proc_fd_path((char[PROC_FD_PATH_MAX])`
  - `format_proc_pid_fd_path` (function, line 203) `format_proc_pid_fd_path((char[PROC_PID_FD_PATH_MAX])`
  - `FDNAME_MAX` (macro, line 11)
  - `FD_TO_PTR` (macro, line 14)
  - `PTR_TO_FD` (macro, line 15)
  - `EBADF_PAIR` (macro, line 18)
  - `EBADF_TRIPLET` (macro, line 19)
  - `RAW_O_LARGEFILE` (macro, line 30)
  - `RAW_O_LARGEFILE` (macro, line 33)
  - `RAW_O_LARGEFILE` (macro, line 35)
  - `RAW_O_LARGEFILE` (macro, line 37)
  - `RAW_O_LARGEFILE` (macro, line 39)
  - `RAW_O_LARGEFILE` (macro, line 41)
  - `RAW_O_LARGEFILE` (macro, line 43)
  - `O_ACCMODE_STRICT` (macro, line 51)
  - `NR_OPEN_DEFAULT` (macro, line 56)
  - `NR_OPEN_MINIMUM` (macro, line 57)
  - `NR_OPEN_MAXIMUM` (macro, line 58)
  - `XAT_FDROOT` (macro, line 63)
  - `_cleanup_close_` (macro, line 105)
  - `_cleanup_fclose_` (macro, line 107)
  - `_cleanup_pclose_` (macro, line 108)
  - `_cleanup_closedir_` (macro, line 109)
  - `_cleanup_close_pair_` (macro, line 110)
  - `TAKE_FD` (macro, line 144)
  - `close_and_replace` (macro, line 147)
  - `PROC_FD_PATH_MAX` (macro, line 187)
  - `FORMAT_PROC_FD_PATH` (macro, line 191)
  - `PROC_PID_FD_PATH_MAX` (macro, line 196)
  - `FORMAT_PROC_PID_FD_PATH` (macro, line 202)
  - `ASSERT_FD` (macro, line 210)

## src/basic/fileio.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `take_fdopen_unlocked` (function, line 63) `int take_fdopen_unlocked(int *fd, const char *options, FILE **ret)`
  - `take_fdopen` (function, line 77) `FILE* take_fdopen(int *fd, const char *options)`
  - `take_fdopendir` (function, line 89) `DIR* take_fdopendir(int *dfd)`
  - `open_memstream_unlocked` (function, line 101) `FILE* open_memstream_unlocked(char **ptr, size_t *sizeloc)`
  - `fmemopen_unlocked` (function, line 111) `FILE* fmemopen_unlocked(void *buf, size_t size, const char *mode)`
  - `write_string_stream_full` (function, line 121) `int write_string_stream_full(
                FILE *f,
                const char *line,
        ...`
  - `write_string_file_flags_to_mode` (function, line 203) `static mode_t write_string_file_flags_to_mode(WriteStringFileFlags flags)`
  - `write_string_file_atomic_at` (function, line 216) `static int write_string_file_atomic_at(
                int dir_fd,
                const char *f...`
  - `write_string_file_full` (function, line 278) `int write_string_file_full(
                int dir_fd,
                const char *fn,
         ...`
  - `write_string_filef` (function, line 383) `int write_string_filef(
                const char *fn,
                WriteStringFileFlags flag...`
  - `write_base64_file_at` (function, line 402) `int write_base64_file_at(
                int dir_fd,
                const char *fn,
           ...`
  - `read_one_line_file_at` (function, line 418) `int read_one_line_file_at(int dir_fd, const char *filename, char **ret)`
  - `verify_file_at` (function, line 433) `int verify_file_at(int dir_fd, const char *fn, const char *blob, bool accept_extra_nl)`
  - `read_virtual_file_at` (function, line 470) `int read_virtual_file_at(
                int dir_fd,
                const char *filename,
     ...`
  - `read_full_stream_full` (function, line 633) `int read_full_stream_full(
                FILE *f,
                const char *filename,
       ...`
  - `read_full_file_full` (function, line 825) `int read_full_file_full(
                int dir_fd,
                const char *filename,
      ...`
  - `script_get_shebang_interpreter` (function, line 852) `int script_get_shebang_interpreter(const char *path, char **ret)`
  - `get_proc_field` (function, line 897) `int get_proc_field(const char *path, const char *key, char **ret)`
  - `xopendirat` (function, line 939) `DIR* xopendirat(int dir_fd, const char *path, int flags)`
  - `fopen_mode_to_flags` (function, line 961) `int fopen_mode_to_flags(const char *mode)`
  - `xfopenat_regular` (function, line 1007) `static int xfopenat_regular(int dir_fd, const char *path, const char *mode, int open_flags, FILE ...`
  - `xfopenat_unix_socket` (function, line 1048) `static int xfopenat_unix_socket(int dir_fd, const char *path, const char *bind_name, FILE **ret)`
  - `xfopenat_full` (function, line 1089) `int xfopenat_full(
                int dir_fd,
                const char *path,
                ...`
  - `fdopen_independent` (function, line 1122) `int fdopen_independent(int fd, const char *mode, FILE **ret)`
  - `search_and_open_internal` (function, line 1152) `static int search_and_open_internal(
                const char *path,
                int mode, ...`
  - `STRV_FOREACH` (function, line 1192) `STRV_FOREACH(i, search)`
  - `search_and_open` (function, line 1221) `int search_and_open(
                const char *path,
                int mode,
                ...`
  - `search_and_fopen_internal` (function, line 1240) `static int search_and_fopen_internal(
                const char *path,
                const cha...`
  - `search_and_fopen` (function, line 1279) `int search_and_fopen(
                const char *path,
                const char *mode,
       ...`
  - `search_and_fopen_nulstr` (function, line 1299) `int search_and_fopen_nulstr(
                const char *path,
                const char *mode,
...`
  - `fflush_and_check` (function, line 1319) `int fflush_and_check(FILE *f)`
  - `fflush_sync_and_check` (function, line 1331) `int fflush_sync_and_check(FILE *f)`
  - `write_timestamp_file_atomic` (function, line 1353) `int write_timestamp_file_atomic(const char *fn, usec_t n)`
  - `read_timestamp_file` (function, line 1367) `int read_timestamp_file(const char *fn, usec_t *ret)`
  - `fputs_with_separator` (function, line 1387) `int fputs_with_separator(FILE *f, const char *s, const char *separator, bool *space)`
  - `fputs_with_newline` (function, line 1414) `int fputs_with_newline(FILE *f, const char *s)`
  - `categorize_eol` (function, line 1445) `static EndOfLineMarker categorize_eol(char c, ReadLineFlags flags)`
  - `read_line_full` (function, line 1462) `int read_line_full(FILE *f, size_t limit, ReadLineFlags flags, char **ret)`
  - `files` (function, line 1485) `*
         * Returns the number of bytes read from the files (i.e. including delimiters — this he...`
  - `isatty` (function, line 1545) `* avoid isatty() check if not necessary. */

                                if ((flags & (READ_L...`
  - `read_stripped_line` (function, line 1585) `int read_stripped_line(FILE *f, size_t limit, char **ret)`
  - `safe_fgetc` (function, line 1609) `int safe_fgetc(FILE *f, char *ret)`
  - `warn_file_is_world_accessible` (function, line 1636) `int warn_file_is_world_accessible(const char *filename, struct stat *st, const char *unit, unsign...`
  - `write_data_file_atomic_at` (function, line 1661) `int write_data_file_atomic_at(
                int dir_fd,
                const char *path,
    ...`
  - `READ_FULL_BYTES_MAX` (macro, line 36)
  - `READ_FULL_FILE_ENCODED_STRING_AMPLIFICATION_BOUNDARY` (macro, line 38)
  - `READ_VIRTUAL_BYTES_MAX` (macro, line 49)

## src/basic/fileio.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `write_string_stream` (function, line 44) `static inline int write_string_stream(FILE *f, const char *line, WriteStringFileFlags flags)`
  - `write_string_file_at` (function, line 49) `static inline int write_string_file_at(int dir_fd, const char *fn, const char *line, WriteStringF...`
  - `write_string_file_fd` (function, line 52) `static inline int write_string_file_fd(int dir_fd, const char *line, WriteStringFileFlags flags)`
  - `write_string_file` (function, line 55) `static inline int write_string_file(const char *fn, const char *line, WriteStringFileFlags flags)`
  - `read_one_line_file` (function, line 63) `static inline int read_one_line_file(const char *filename, char **ret)`
  - `read_full_file_at` (function, line 67) `static inline int read_full_file_at(int dir_fd, const char *filename, char **ret_contents, size_t...`
  - `read_full_file` (function, line 70) `static inline int read_full_file(const char *filename, char **ret_contents, size_t *ret_size)`
  - `read_virtual_file_fd` (function, line 75) `static inline int read_virtual_file_fd(int fd, size_t max_size, char **ret_contents, size_t *ret_...`
  - `read_virtual_file` (function, line 78) `static inline int read_virtual_file(const char *filename, size_t max_size, char **ret_contents, s...`
  - `read_full_virtual_file` (function, line 81) `static inline int read_full_virtual_file(const char *filename, char **ret_contents, size_t *ret_s...`
  - `read_full_stream` (function, line 86) `static inline int read_full_stream(FILE *f, char **ret_contents, size_t *ret_size)`
  - `xfopenat` (function, line 111) `static inline int xfopenat(int dir_fd, const char *path, const char *mode, int open_flags, FILE *...`
  - `fopen_unlocked_at` (function, line 114) `static inline int fopen_unlocked_at(int dir_fd, const char *path, const char *mode, int open_flag...`
  - `fopen_unlocked` (function, line 117) `static inline int fopen_unlocked(const char *path, const char *mode, FILE **ret)`
  - `search_and_access` (function, line 124) `static inline int search_and_access(const char *path, int mode, const char *root, char**search, c...`
  - `read_line` (function, line 146) `static inline int read_line(FILE *f, size_t limit, char **ret)`
  - `read_nul_string` (function, line 149) `static inline int read_nul_string(FILE *f, size_t limit, char **ret)`
  - `file_offset_beyond_memory_size` (function, line 154) `static inline bool file_offset_beyond_memory_size(off_t x)`
  - `LONG_LINE_MAX` (macro, line 5)

## src/basic/filesystem-sets.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `generate_gperf` (function, line 252) `def generate_gperf()`
  - `generate_fs_type_to_string` (function, line 282) `def generate_fs_type_to_string()`
  - `generate_fs_in_group` (function, line 307) `def generate_fs_in_group()`
  - `generate_filesystem_sets` (function, line 323) `def generate_filesystem_sets()`
  - `magic_defines` (function, line 339) `def magic_defines()`
  - `check` (function, line 357) `def check()`

## src/basic/filesystems.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fs_type_from_string` (function, line 6) `int fs_type_from_string(const char *name, const statfs_f_type_t **ret)`
  - `filesystem_set_find` (function, line 20) `const FilesystemSet* filesystem_set_find(const char *name)`

## src/basic/filesystems.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FilesystemSet` (struct, line 26)
  - `FILESYSTEM_MAGIC_MAX` (macro, line 6)

## src/basic/format-ifname.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_ifname_full` (function, line 8) `int format_ifname_full(int ifindex, FormatIfnameFlag flag, char buf[static IF_NAMESIZE])`
  - `format_ifname_full_alloc` (function, line 26) `int format_ifname_full_alloc(int ifindex, FormatIfnameFlag flag, char **ret)`

## src/basic/format-ifname.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `format_ifname` (function, line 13) `static inline int format_ifname(int ifindex, char buf[static IF_NAMESIZE])`
  - `format_ifname_alloc` (function, line 17) `static inline int format_ifname_alloc(int ifindex, char **ret)`
  - `_format_ifname_full` (function, line 20) `static inline char* _format_ifname_full(int ifindex, FormatIfnameFlag flag, char buf[static IF_NA...`
  - `FORMAT_IFNAME_FULL` (macro, line 25)
  - `FORMAT_IFNAME` (macro, line 27)

## src/basic/format-util.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_bytes_full` (function, line 4) `char* format_bytes_full(char *buf, size_t l, uint64_t t, FormatBytesFlag flag)`

## src/basic/format-util.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `snprintf_ok` (function, line 22) `snprintf_ok((char[DECIMAL_STR_MAX(uid_t)])`
  - `snprintf_ok` (function, line 24) `snprintf_ok((char[DECIMAL_STR_MAX(gid_t)])`
  - `format_bytes` (function, line 82) `_warn_unused_result_
static inline char* format_bytes(char *buf, size_t l, uint64_t t)`
  - `PID_PRI` (macro, line 9)
  - `PID_FMT` (macro, line 10)
  - `UID_FMT` (macro, line 13)
  - `GID_FMT` (macro, line 16)
  - `FORMAT_UID` (macro, line 21)
  - `FORMAT_GID` (macro, line 23)
  - `PRI_TIME` (macro, line 27)
  - `PRI_TIME` (macro, line 29)
  - `PRI_TIMEX` (macro, line 35)
  - `PRI_TIMEX` (macro, line 37)
  - `RLIM_FMT` (macro, line 44)
  - `RLIM_FMT` (macro, line 46)
  - `RLIM_FMT` (macro, line 53)
  - `DEV_FMT` (macro, line 57)
  - `DEV_FMT` (macro, line 59)
  - `INO_FMT` (macro, line 65)
  - `INO_FMT` (macro, line 67)
  - `FORMAT_BYTES_MAX` (macro, line 78)
  - `FORMAT_BYTES` (macro, line 91)
  - `FORMAT_BYTES_FULL` (macro, line 92)
  - `FORMAT_BYTES_WITH_POINT` (macro, line 93)
  - `FORMAT_BYTES_CGROUP_PROTECTION` (macro, line 94)

## src/basic/fs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rmdir_parents` (function, line 30) `int rmdir_parents(const char *path, const char *stop)`
  - `rename_noreplace` (function, line 66) `int rename_noreplace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath)`
  - `readlinkat_malloc` (function, line 111) `int readlinkat_malloc(int fd, const char *p, char **ret)`
  - `readlink_value` (function, line 150) `int readlink_value(const char *p, char **ret)`
  - `readlink_and_make_absolute` (function, line 171) `int readlink_and_make_absolute(const char *p, char **ret)`
  - `chmod_and_chown_at` (function, line 185) `int chmod_and_chown_at(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_and_chown_with_fallback` (function, line 208) `int fchmod_and_chown_with_fallback(int fd, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_umask` (function, line 278) `int fchmod_umask(int fd, mode_t m)`
  - `fchmod_opath` (function, line 284) `int fchmod_opath(int fd, mode_t m)`
  - `futimens_opath` (function, line 318) `int futimens_opath(int fd, const struct timespec ts[2])`
  - `stat_warn_permissions` (function, line 326) `int stat_warn_permissions(const char *path, const struct stat *st)`
  - `fd_warn_permissions` (function, line 346) `int fd_warn_permissions(const char *path, int fd)`
  - `access_nofollow` (function, line 358) `int access_nofollow(const char *path, int mode)`
  - `access_fd` (function, line 362) `int access_fd(int fd, int mode)`
  - `touch_fd` (function, line 375) `int touch_fd(int fd, usec_t stamp)`
  - `touch_file` (function, line 387) `int touch_file(const char *path, bool parents, usec_t stamp, uid_t uid, gid_t gid, mode_t mode)`
  - `touch` (function, line 424) `int touch(const char *path)`
  - `symlinkat_idempotent` (function, line 428) `int symlinkat_idempotent(const char *target, int atfd, const char *linkpath, bool make_relative)`
  - `symlinkat_atomic_full` (function, line 462) `int symlinkat_atomic_full(const char *target, int atfd, const char *linkpath, SymlinkFlags flags)`
  - `mknodat_atomic` (function, line 506) `int mknodat_atomic(int atfd, const char *path, mode_t mode, dev_t dev)`
  - `mkfifoat_atomic` (function, line 528) `int mkfifoat_atomic(int dir_fd, const char *path, mode_t mode)`
  - `get_files_in_directory` (function, line 551) `int get_files_in_directory(const char *path, char ***ret_list)`
  - `FOREACH_DIRENT_ALL` (function, line 566) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `getenv_tmp_dir` (function, line 590) `static int getenv_tmp_dir(const char **ret_path)`
  - `FOREACH_STRING` (function, line 598) `FOREACH_STRING(n, "TMPDIR", "TEMP", "TMP")`
  - `tmp_dir_internal` (function, line 636) `static int tmp_dir_internal(const char *def, const char **ret)`
  - `var_tmp_dir` (function, line 659) `int var_tmp_dir(const char **ret)`
  - `tmp_dir` (function, line 670) `int tmp_dir(const char **ret)`
  - `unlink_or_warn` (function, line 679) `int unlink_or_warn(const char *filename)`
  - `rmdir_and_free` (function, line 692) `char *rmdir_and_free(char *p)`
  - `unlink_and_free` (function, line 702) `char* unlink_and_free(char *p)`
  - `unlinkat_deallocate` (function, line 712) `int unlinkat_deallocate(int fd, const char *name, UnlinkDeallocateFlags flags)`
  - `jobs` (function, line 725) `* jobs ("vacuuming"), where we want to make sure the data is really gone and the disk space relea...`
  - `open_parent_at` (function, line 823) `int open_parent_at(int dir_fd, const char *path, int flags, mode_t mode)`
  - `conservative_renameat` (function, line 851) `int conservative_renameat(
                int olddirfd, const char *oldpath,
                int...`
  - `posix_fallocate_loop` (function, line 941) `int posix_fallocate_loop(int fd, uint64_t offset, uint64_t size)`
  - `parse_cifs_service` (function, line 961) `int parse_cifs_service(
                const char *s,
                char **ret_host,
         ...`
  - `open_mkdir_at_full` (function, line 1036) `int open_mkdir_at_full(int dirfd, const char *path, int flags, XOpenFlags xopen_flags, mode_t mode)`
  - `openat_report_new` (function, line 1081) `int openat_report_new(int dirfd, const char *pathname, int flags, mode_t mode, bool *ret_newly_cr...`
  - `openat` (function, line 1087) `* shortcut to openat() otherwise.
         *
         * Note that this routine is a bit more stri...`
  - `xopenat_full` (function, line 1132) `int xopenat_full(int dir_fd, const char *path, int open_flags, XOpenFlags xopen_flags, mode_t mode)`
  - `xopenat_lock_full` (function, line 1302) `int xopenat_lock_full(
                int dir_fd,
                const char *path,
            ...`
  - `link_fd` (function, line 1348) `int link_fd(int fd, int newdirfd, const char *newpath)`
  - `linkat_replace` (function, line 1370) `int linkat_replace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath)`

## src/basic/fs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PTR_TO_MODE` (function, line 9) `static inline mode_t PTR_TO_MODE(void *p)`
  - `MODE_TO_PTR` (function, line 12) `static inline void* MODE_TO_PTR(mode_t m)`
  - `readlink_malloc` (function, line 21) `static inline int readlink_malloc(const char *p, char **ret)`
  - `chmod_and_chown` (function, line 28) `static inline int chmod_and_chown(const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_and_chown` (function, line 32) `static inline int fchmod_and_chown(int fd, mode_t mode, uid_t uid, gid_t gid)`
  - `symlink_idempotent` (function, line 52) `static inline int symlink_idempotent(const char *target, const char *linkpath, bool make_relative)`
  - `symlink_atomic` (function, line 62) `static inline int symlink_atomic(const char *target, const char *linkpath)`
  - `mknod_atomic` (function, line 67) `static inline int mknod_atomic(const char *path, mode_t mode, dev_t dev)`
  - `mkfifo_atomic` (function, line 72) `static inline int mkfifo_atomic(const char *path, mode_t mode)`
  - `open_parent` (function, line 98) `static inline int open_parent(const char *path, int flags, mode_t mode)`
  - `conservative_rename` (function, line 103) `static inline int conservative_rename(const char *oldpath, const char *newpath)`
  - `open_mkdir_at` (function, line 119) `static inline int open_mkdir_at(int dirfd, const char *path, int flags, mode_t mode)`
  - `open_mkdir` (function, line 122) `static inline int open_mkdir(const char *path, int flags, mode_t mode)`
  - `xopenat` (function, line 129) `static inline int xopenat(int dir_fd, const char *path, int open_flags)`
  - `xopenat_lock` (function, line 134) `static inline int xopenat_lock(int dir_fd, const char *path, int open_flags, LockType locktype, i...`
  - `at_flags_normalize_nofollow` (function, line 141) `static inline int at_flags_normalize_nofollow(int flags)`
  - `at_flags_normalize_follow` (function, line 150) `static inline int at_flags_normalize_follow(int flags)`

## src/basic/gcrypt-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_gcrypt` (function, line 46) `int dlopen_gcrypt(void)`
  - `initialize_libgcrypt` (function, line 94) `int initialize_libgcrypt(bool secmem)`

## src/basic/gcrypt-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sym_gcry_md_close` (function, line 57) `static inline void sym_gcry_md_close(gcry_md_hd_t h)`
  - `sym_gcry_md_putc` (macro, line 48)

## src/basic/generate-af-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-arphrd-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-capability-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-errno-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-statx-attribute-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-statx-mask-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/getopt-defs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SYSTEMD_GETOPT_SHORT_OPTIONS` (macro, line 5)
  - `COMMON_GETOPT_ARGS` (macro, line 7)
  - `SYSTEMD_GETOPT_ARGS` (macro, line 14)
  - `SHUTDOWN_GETOPT_ARGS` (macro, line 38)
  - `COMMON_GETOPT_OPTIONS` (macro, line 42)
  - `SYSTEMD_GETOPT_OPTIONS` (macro, line 49)
  - `SHUTDOWN_GETOPT_OPTIONS` (macro, line 74)

## src/basic/glob-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `safe_glob_verify` (function, line 13) `static bool safe_glob_verify(const char *p, const char *prefix)`
  - `filter_glob_result` (function, line 45) `static int filter_glob_result(char * const *result, const char *path, char ***ret)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(p, result)`
  - `safe_glob_full` (function, line 85) `int safe_glob_full(const char *path, int flags, opendir_t opendir_func, char ***ret)`
  - `glob_first` (function, line 121) `int glob_first(const char *path, char **ret)`
  - `glob_extend` (function, line 150) `int glob_extend(char ***strv, const char *path, int flags)`
  - `glob_non_glob_prefix` (function, line 163) `int glob_non_glob_prefix(const char *path, char **ret)`
  - `string_is_glob` (function, line 182) `bool string_is_glob(const char *p)`

## src/basic/glob-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `safe_glob` (function, line 11) `static inline int safe_glob(const char *path, int flags, char ***ret)`
  - `glob_exists` (macro, line 17)

## src/basic/glyph-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `emoji_enabled` (function, line 9) `bool emoji_enabled(void)`
  - `glyph_full` (function, line 27) `const char* glyph_full(Glyph code, bool force_utf)`

## src/basic/glyph-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `glyph` (function, line 74) `static inline const char* glyph(Glyph code)`
  - `optional_glyph` (function, line 78) `static inline const char* optional_glyph(Glyph code)`
  - `glyph_check_mark` (function, line 82) `static inline const char* glyph_check_mark(bool b)`
  - `glyph_check_mark_space` (function, line 86) `static inline const char* glyph_check_mark_space(bool b)`

## src/basic/gunicode.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Interval` (struct, line 38)
  - `interval_compare` (function, line 42) `static int
interval_compare (const void *key, const void *elt)`
  - `unichar` (macro, line 11)

## src/basic/gunicode.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `utf8_next_char` (macro, line 26)

## src/basic/hash-funcs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `string_hash_func` (function, line 11) `void string_hash_func(const char *p, struct siphash *state)`
  - `path_hash_func` (function, line 33) `void path_hash_func(const char *p, struct siphash *state)`
  - `trivial_hash_func` (function, line 82) `void trivial_hash_func(const void *p, struct siphash *state)`
  - `trivial_compare_func` (function, line 86) `int trivial_compare_func(const void *a, const void *b)`
  - `uint64_hash_func` (function, line 104) `void uint64_hash_func(const uint64_t *p, struct siphash *state)`
  - `uint64_compare_func` (function, line 108) `int uint64_compare_func(const uint64_t *a, const uint64_t *b)`
  - `devt_hash_func` (function, line 121) `void devt_hash_func(const dev_t *p, struct siphash *state)`
  - `devt_compare_func` (function, line 125) `int devt_compare_func(const dev_t *a, const dev_t *b)`

## src/basic/hash-funcs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hash_ops` (struct, line 9)
  - `UNIQ_T` (function, line 28) `static void UNIQ_T(wrapper_name, uq)(void *a)`
  - `_DEFINE_HASH_OPS` (macro, line 15)
  - `_DEFINE_FREE_FUNC` (macro, line 25)
  - `_DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 32)
  - `_DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 37)
  - `_DEFINE_HASH_OPS_FULL` (macro, line 42)
  - `DEFINE_HASH_OPS` (macro, line 49)
  - `DEFINE_PRIVATE_HASH_OPS` (macro, line 52)
  - `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 55)
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 58)
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 61)
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 64)
  - `DEFINE_HASH_OPS_FULL` (macro, line 67)
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (macro, line 70)
  - `string_compare_func` (macro, line 75)
  - `devt_hash_func` (macro, line 108)

## src/basic/hashmap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hashmap_base_entry` (struct, line 82)
  - `plain_hashmap_entry` (struct, line 89)
  - `ordered_hashmap_entry` (struct, line 94)
  - `set_entry` (struct, line 99)
  - `swap_entries` (struct, line 119)
  - `hashmap_debug_info` (struct, line 133)
  - `direct_storage` (struct, line 169)
  - `HashmapBase` (struct, line 192)
  - `Hashmap` (struct, line 216)
  - `OrderedHashmap` (struct, line 220)
  - `Set` (struct, line 225)
  - `CacheMem` (struct, line 229)
  - `IteratedCache` (struct, line 235)
  - `hashmap_type_info` (struct, line 245)
  - `hashmap_trim_pools` (function, line 272) `void hashmap_trim_pools(void)`
  - `cleanup_pools` (function, line 295) `_destructor_ static void cleanup_pools(void)`
  - `n_buckets` (function, line 301) `static unsigned n_buckets(HashmapBase *h)`
  - `n_entries` (function, line 306) `static unsigned n_entries(HashmapBase *h)`
  - `n_entries_inc` (function, line 311) `static void n_entries_inc(HashmapBase *h)`
  - `n_entries_dec` (function, line 318) `static void n_entries_dec(HashmapBase *h)`
  - `storage_ptr` (function, line 325) `static void* storage_ptr(HashmapBase *h)`
  - `hash_key` (function, line 330) `static uint8_t* hash_key(HashmapBase *h)`
  - `base_bucket_hash` (function, line 335) `static unsigned base_bucket_hash(HashmapBase *h, const void *p)`
  - `base_set_dirty` (function, line 349) `static void base_set_dirty(HashmapBase *h)`
  - `get_hash_key` (function, line 354) `static void get_hash_key(uint8_t hash_key[HASH_KEY_SIZE], bool reuse_is_ok)`
  - `bucket_at` (function, line 373) `static struct hashmap_base_entry* bucket_at(HashmapBase *h, unsigned idx)`
  - `plain_bucket_at` (function, line 379) `static struct plain_hashmap_entry* plain_bucket_at(Hashmap *h, unsigned idx)`
  - `ordered_bucket_at` (function, line 383) `static struct ordered_hashmap_entry* ordered_bucket_at(OrderedHashmap *h, unsigned idx)`
  - `set_bucket_at` (function, line 387) `static struct set_entry *set_bucket_at(Set *h, unsigned idx)`
  - `bucket_at_swap` (function, line 391) `static struct ordered_hashmap_entry* bucket_at_swap(struct swap_entries *swap, unsigned idx)`
  - `bucket_at_virtual` (function, line 398) `static struct hashmap_base_entry* bucket_at_virtual(HashmapBase *h, struct swap_entries *swap,
  ...`
  - `dib_raw_ptr` (function, line 408) `static dib_raw_t* dib_raw_ptr(HashmapBase *h)`
  - `bucket_distance` (function, line 413) `static unsigned bucket_distance(HashmapBase *h, unsigned idx, unsigned from)`
  - `bucket_calculate_dib` (function, line 418) `static unsigned bucket_calculate_dib(HashmapBase *h, unsigned idx, dib_raw_t raw_dib)`
  - `bucket_set_dib` (function, line 441) `static void bucket_set_dib(HashmapBase *h, unsigned idx, unsigned dib)`
  - `skip_free_buckets` (function, line 445) `static unsigned skip_free_buckets(HashmapBase *h, unsigned idx)`
  - `bucket_mark_free` (function, line 457) `static void bucket_mark_free(HashmapBase *h, unsigned idx)`
  - `bucket_move_entry` (function, line 462) `static void bucket_move_entry(HashmapBase *h, struct swap_entries *swap,
                        ...`
  - `next_idx` (function, line 498) `static unsigned next_idx(HashmapBase *h, unsigned idx)`
  - `prev_idx` (function, line 502) `static unsigned prev_idx(HashmapBase *h, unsigned idx)`
  - `entry_value` (function, line 506) `static void* entry_value(HashmapBase *h, struct hashmap_base_entry *e)`
  - `base_remove_entry` (function, line 521) `static void base_remove_entry(HashmapBase *h, unsigned idx)`
  - `hashmap_iterate_in_insertion_order` (function, line 576) `static unsigned hashmap_iterate_in_insertion_order(OrderedHashmap *h, Iterator *i)`
  - `hashmap_iterate_in_internal_order` (function, line 627) `static unsigned hashmap_iterate_in_internal_order(HashmapBase *h, Iterator *i)`
  - `hashmap_iterate_entry` (function, line 682) `static unsigned hashmap_iterate_entry(HashmapBase *h, Iterator *i)`
  - `_hashmap_iterate` (function, line 708) `bool _hashmap_iterate(HashmapBase *h, Iterator *i, void **value, const void **key)`
  - `_hashmap_iterated_cache_new` (function, line 738) `IteratedCache* _hashmap_iterated_cache_new(HashmapBase *h)`
  - `reset_direct_storage` (function, line 757) `static void reset_direct_storage(HashmapBase *h)`
  - `shared_hash_key_initialize` (function, line 767) `static void shared_hash_key_initialize(void)`
  - `hashmap_base_new` (function, line 771) `static struct HashmapBase* hashmap_base_new(const struct hash_ops *hash_ops, enum HashmapType type)`
  - `hashmap_new` (function, line 804) `Hashmap *hashmap_new(const struct hash_ops *hash_ops)`
  - `ordered_hashmap_new` (function, line 808) `OrderedHashmap *ordered_hashmap_new(const struct hash_ops *hash_ops)`
  - `set_new` (function, line 812) `Set *set_new(const struct hash_ops *hash_ops)`
  - `hashmap_base_ensure_allocated` (function, line 816) `static int hashmap_base_ensure_allocated(HashmapBase **h, const struct hash_ops *hash_ops,
      ...`
  - `hashmap_ensure_allocated` (function, line 835) `int hashmap_ensure_allocated(Hashmap **h, const struct hash_ops *hash_ops)`
  - `ordered_hashmap_ensure_allocated` (function, line 839) `int ordered_hashmap_ensure_allocated(OrderedHashmap **h, const struct hash_ops *hash_ops)`
  - `set_ensure_allocated` (function, line 843) `int set_ensure_allocated(Set **s, const struct hash_ops *hash_ops)`
  - `hashmap_ensure_put` (function, line 847) `int hashmap_ensure_put(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *value)`
  - `ordered_hashmap_ensure_put` (function, line 857) `int ordered_hashmap_ensure_put(OrderedHashmap **h, const struct hash_ops *hash_ops, const void *k...`
  - `ordered_hashmap_ensure_replace` (function, line 867) `int ordered_hashmap_ensure_replace(OrderedHashmap **h, const struct hash_ops *hash_ops, const voi...`
  - `hashmap_ensure_replace` (function, line 877) `int hashmap_ensure_replace(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *v...`
  - `hashmap_free_no_clear` (function, line 887) `static void hashmap_free_no_clear(HashmapBase *h)`
  - `_hashmap_free` (function, line 905) `HashmapBase* _hashmap_free(HashmapBase *h)`
  - `_hashmap_clear` (function, line 914) `void _hashmap_clear(HashmapBase *h)`
  - `hashmap_put_robin_hood` (function, line 966) `static bool hashmap_put_robin_hood(HashmapBase *h, unsigned idx,
                                ...`
  - `hashmap_base_put_boldly` (function, line 1073) `hashmap_base_put_boldly(HASHMAP_BASE(h), idx, swap, may_resize)

/*
 * Returns 0 if resize is not...`
  - `base_bucket_scan` (function, line 1218) `static unsigned base_bucket_scan(HashmapBase *h, unsigned idx, const void *key)`
  - `hashmap_put` (function, line 1243) `int hashmap_put(Hashmap *h, const void *key, void *value)`
  - `set_put` (function, line 1265) `int set_put(Set *s, const void *key)`
  - `set_ensure_put` (function, line 1282) `int set_ensure_put(Set **s, const struct hash_ops *hash_ops, const void *key)`
  - `set_ensure_consume` (function, line 1292) `int set_ensure_consume(Set **s, const struct hash_ops *hash_ops, void *key)`
  - `hashmap_replace` (function, line 1306) `int hashmap_replace(Hashmap *h, const void *key, void *value)`
  - `hashmap_update` (function, line 1340) `int hashmap_update(Hashmap *h, const void *key, void *value)`
  - `_hashmap_get` (function, line 1358) `void* _hashmap_get(HashmapBase *h, const void *key)`
  - `hashmap_get2` (function, line 1374) `void* hashmap_get2(Hashmap *h, const void *key, void **ret)`
  - `_hashmap_contains` (function, line 1393) `bool _hashmap_contains(HashmapBase *h, const void *key)`
  - `_hashmap_remove` (function, line 1403) `void* _hashmap_remove(HashmapBase *h, const void *key)`
  - `hashmap_remove2` (function, line 1423) `void* hashmap_remove2(Hashmap *h, const void *key, void **ret)`
  - `hashmap_remove_and_put` (function, line 1452) `int hashmap_remove_and_put(Hashmap *h, const void *old_key, const void *new_key, void *value)`
  - `set_remove_and_put` (function, line 1479) `int set_remove_and_put(Set *s, const void *old_key, const void *new_key)`
  - `hashmap_remove_and_replace` (function, line 1505) `int hashmap_remove_and_replace(Hashmap *h, const void *old_key, const void *new_key, void *value)`
  - `_hashmap_remove_value` (function, line 1541) `void* _hashmap_remove_value(HashmapBase *h, const void *key, void *value)`
  - `find_first_entry` (function, line 1562) `static unsigned find_first_entry(HashmapBase *h)`
  - `_hashmap_first_key_and_value` (function, line 1571) `void* _hashmap_first_key_and_value(HashmapBase *h, bool remove, void **ret_key)`
  - `_hashmap_size` (function, line 1596) `unsigned _hashmap_size(HashmapBase *h)`
  - `_hashmap_buckets` (function, line 1603) `unsigned _hashmap_buckets(HashmapBase *h)`
  - `_hashmap_merge` (function, line 1610) `int _hashmap_merge(Hashmap *h, Hashmap *other)`
  - `HASHMAP_FOREACH_IDX` (function, line 1616) `HASHMAP_FOREACH_IDX(idx, HASHMAP_BASE(other), i)`
  - `set_merge` (function, line 1628) `int set_merge(Set *s, Set *other)`
  - `HASHMAP_FOREACH_IDX` (function, line 1634) `HASHMAP_FOREACH_IDX(idx, HASHMAP_BASE(other), i)`
  - `_hashmap_reserve` (function, line 1646) `int _hashmap_reserve(HashmapBase *h, unsigned entries_add)`
  - `HASHMAP_FOREACH_IDX` (function, line 1688) `HASHMAP_FOREACH_IDX(idx, other, i)`
  - `_hashmap_move_one` (function, line 1709) `int _hashmap_move_one(HashmapBase *h, HashmapBase *other, const void *key)`
  - `_hashmap_copy` (function, line 1746) `HashmapBase* _hashmap_copy(HashmapBase *h)`
  - `_hashmap_get_strv` (function, line 1774) `char** _hashmap_get_strv(HashmapBase *h)`
  - `set_to_strv` (function, line 1794) `char** set_to_strv(Set **s)`
  - `ordered_hashmap_next` (function, line 1811) `void* ordered_hashmap_next(OrderedHashmap *h, const void *key)`
  - `set_consume` (function, line 1829) `int set_consume(Set *s, void *value)`
  - `hashmap_put_strdup_full` (function, line 1842) `int hashmap_put_strdup_full(Hashmap **h, const struct hash_ops *hash_ops, const char *k, const ch...`
  - `set_put_strndup_full` (function, line 1876) `int set_put_strndup_full(Set **s, const struct hash_ops *hash_ops, const char *p, size_t n)`
  - `set_put_strdupv_full` (function, line 1900) `int set_put_strdupv_full(Set **s, const struct hash_ops *hash_ops, char **l)`
  - `STRV_FOREACH` (function, line 1905) `STRV_FOREACH(i, l)`
  - `set_put_strsplit` (function, line 1916) `int set_put_strsplit(Set *s, const char *v, const char *separators, ExtractFlags flags)`
  - `cachemem_maintain` (function, line 1937) `static int cachemem_maintain(CacheMem *mem, size_t size)`
  - `iterated_cache_get` (function, line 1952) `int iterated_cache_get(IteratedCache *cache, const void ***res_keys, const void ***res_values, un...`
  - `HASHMAP_FOREACH_IDX` (function, line 1995) `HASHMAP_FOREACH_IDX(idx, cache->hashmap, iter)`
  - `iterated_cache_free` (function, line 2017) `IteratedCache* iterated_cache_free(IteratedCache *cache)`
  - `set_strjoin` (function, line 2026) `int set_strjoin(Set *s, const char *separator, bool wrap_with_separator, char **ret)`
  - `SET_FOREACH` (function, line 2046) `SET_FOREACH(value, s)`
  - `set_equal` (function, line 2076) `bool set_equal(Set *a, Set *b)`
  - `set_fnmatch_one` (function, line 2108) `static bool set_fnmatch_one(Set *patterns, const char *needle)`
  - `set_fnmatch` (function, line 2122) `bool set_fnmatch(Set *include_patterns, Set *exclude_patterns, const char *needle)`
  - `hashmap_entry_compare` (function, line 2134) `static int hashmap_entry_compare(
                struct hashmap_base_entry * const *a,
         ...`
  - `_hashmap_dump_entries_sorted` (function, line 2146) `static int _hashmap_dump_entries_sorted(
                HashmapBase *h,
                void ***...`
  - `_hashmap_dump_keys_sorted` (function, line 2184) `int _hashmap_dump_keys_sorted(HashmapBase *h, void ***ret, size_t *ret_n)`
  - `_hashmap_dump_sorted` (function, line 2203) `int _hashmap_dump_sorted(HashmapBase *h, void ***ret, size_t *ret_n)`
  - `INV_KEEP_FREE` (macro, line 79)
  - `_IDX_SWAP_BEGIN` (macro, line 106)
  - `IDX_PUT` (macro, line 107)
  - `IDX_TMP` (macro, line 108)
  - `_IDX_SWAP_END` (macro, line 109)
  - `IDX_FIRST` (macro, line 110)
  - `IDX_NIL` (macro, line 112)
  - `DIB_RAW_OVERFLOW` (macro, line 125)
  - `DIB_RAW_REHASH` (macro, line 126)
  - `DIB_RAW_FREE` (macro, line 127)
  - `DIB_RAW_INIT` (macro, line 128)
  - `DIB_FREE` (macro, line 129)
  - `DIRECT_BUCKETS` (macro, line 175)
  - `bucket_hash` (macro, line 348)
  - `hashmap_set_dirty` (macro, line 353)
  - `remove_entry` (macro, line 575)
  - `HASHMAP_FOREACH_IDX` (macro, line 733)
  - `hashmap_put_boldly` (macro, line 1072)
  - `bucket_scan` (macro, line 1242)

## src/basic/hashmap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hashmap_free` (function, line 64) `static inline Hashmap* hashmap_free(Hashmap *h)`
  - `ordered_hashmap_free` (function, line 67) `static inline OrderedHashmap* ordered_hashmap_free(OrderedHashmap *h)`
  - `hashmap_copy` (function, line 75) `static inline Hashmap* hashmap_copy(Hashmap *h)`
  - `ordered_hashmap_copy` (function, line 78) `static inline OrderedHashmap* ordered_hashmap_copy(OrderedHashmap *h)`
  - `hashmap_iterated_cache_new` (function, line 91) `static inline IteratedCache* hashmap_iterated_cache_new(Hashmap *h)`
  - `ordered_hashmap_iterated_cache_new` (function, line 94) `static inline IteratedCache* ordered_hashmap_iterated_cache_new(OrderedHashmap *h)`
  - `ordered_hashmap_put` (function, line 99) `static inline int ordered_hashmap_put(OrderedHashmap *h, const void *key, void *value)`
  - `hashmap_put_strdup` (function, line 104) `static inline int hashmap_put_strdup(Hashmap **h, const char *k, const char *v)`
  - `ordered_hashmap_update` (function, line 109) `static inline int ordered_hashmap_update(OrderedHashmap *h, const void *key, void *value)`
  - `ordered_hashmap_replace` (function, line 114) `static inline int ordered_hashmap_replace(OrderedHashmap *h, const void *key, void *value)`
  - `hashmap_get` (function, line 119) `static inline void *hashmap_get(Hashmap *h, const void *key)`
  - `ordered_hashmap_get` (function, line 122) `static inline void *ordered_hashmap_get(OrderedHashmap *h, const void *key)`
  - `ordered_hashmap_get2` (function, line 127) `static inline void *ordered_hashmap_get2(OrderedHashmap *h, const void *key, void **ret)`
  - `hashmap_contains` (function, line 132) `static inline bool hashmap_contains(Hashmap *h, const void *key)`
  - `ordered_hashmap_contains` (function, line 135) `static inline bool ordered_hashmap_contains(OrderedHashmap *h, const void *key)`
  - `hashmap_remove` (function, line 140) `static inline void *hashmap_remove(Hashmap *h, const void *key)`
  - `ordered_hashmap_remove` (function, line 143) `static inline void *ordered_hashmap_remove(OrderedHashmap *h, const void *key)`
  - `ordered_hashmap_remove2` (function, line 148) `static inline void *ordered_hashmap_remove2(OrderedHashmap *h, const void *key, void **ret)`
  - `hashmap_remove_value` (function, line 153) `static inline void *hashmap_remove_value(Hashmap *h, const void *key, void *value)`
  - `ordered_hashmap_remove_value` (function, line 156) `static inline void* ordered_hashmap_remove_value(OrderedHashmap *h, const void *key, void *value)`
  - `ordered_hashmap_remove_and_put` (function, line 162) `static inline int ordered_hashmap_remove_and_put(OrderedHashmap *h, const void *old_key, const vo...`
  - `ordered_hashmap_remove_and_replace` (function, line 167) `static inline int ordered_hashmap_remove_and_replace(OrderedHashmap *h, const void *old_key, cons...`
  - `hashmap_reserve` (function, line 178) `static inline int hashmap_reserve(Hashmap *h, unsigned entries_add)`
  - `ordered_hashmap_reserve` (function, line 181) `static inline int ordered_hashmap_reserve(OrderedHashmap *h, unsigned entries_add)`
  - `hashmap_move` (function, line 187) `static inline int hashmap_move(Hashmap *h, Hashmap *other)`
  - `ordered_hashmap_move` (function, line 190) `static inline int ordered_hashmap_move(OrderedHashmap *h, OrderedHashmap *other)`
  - `hashmap_move_one` (function, line 195) `static inline int hashmap_move_one(Hashmap *h, Hashmap *other, const void *key)`
  - `ordered_hashmap_move_one` (function, line 198) `static inline int ordered_hashmap_move_one(OrderedHashmap *h, OrderedHashmap *other, const void *...`
  - `hashmap_size` (function, line 203) `static inline unsigned hashmap_size(Hashmap *h)`
  - `ordered_hashmap_size` (function, line 206) `static inline unsigned ordered_hashmap_size(OrderedHashmap *h)`
  - `hashmap_isempty` (function, line 209) `static inline bool hashmap_isempty(Hashmap *h)`
  - `ordered_hashmap_isempty` (function, line 213) `static inline bool ordered_hashmap_isempty(OrderedHashmap *h)`
  - `hashmap_buckets` (function, line 218) `static inline unsigned hashmap_buckets(Hashmap *h)`
  - `ordered_hashmap_buckets` (function, line 221) `static inline unsigned ordered_hashmap_buckets(OrderedHashmap *h)`
  - `hashmap_iterate` (function, line 226) `static inline bool hashmap_iterate(Hashmap *h, Iterator *i, void **value, const void **key)`
  - `ordered_hashmap_iterate` (function, line 229) `static inline bool ordered_hashmap_iterate(OrderedHashmap *h, Iterator *i, void **value, const vo...`
  - `hashmap_clear` (function, line 234) `static inline void hashmap_clear(Hashmap *h)`
  - `ordered_hashmap_clear` (function, line 237) `static inline void ordered_hashmap_clear(OrderedHashmap *h)`
  - `hashmap_steal_first_key_and_value` (function, line 253) `static inline void *hashmap_steal_first_key_and_value(Hashmap *h, void **ret)`
  - `ordered_hashmap_steal_first_key_and_value` (function, line 256) `static inline void *ordered_hashmap_steal_first_key_and_value(OrderedHashmap *h, void **ret)`
  - `hashmap_first_key_and_value` (function, line 259) `static inline void *hashmap_first_key_and_value(Hashmap *h, void **ret)`
  - `ordered_hashmap_first_key_and_value` (function, line 262) `static inline void *ordered_hashmap_first_key_and_value(OrderedHashmap *h, void **ret)`
  - `hashmap_steal_first` (function, line 265) `static inline void *hashmap_steal_first(Hashmap *h)`
  - `ordered_hashmap_steal_first` (function, line 269) `static inline void *ordered_hashmap_steal_first(OrderedHashmap *h)`
  - `hashmap_first` (function, line 272) `static inline void *hashmap_first(Hashmap *h)`
  - `ordered_hashmap_first` (function, line 275) `static inline void *ordered_hashmap_first(OrderedHashmap *h)`
  - `_hashmap_first_key` (function, line 278) `static inline void *_hashmap_first_key(HashmapBase *h, bool remove)`
  - `hashmap_steal_first_key` (function, line 285) `static inline void *hashmap_steal_first_key(Hashmap *h)`
  - `ordered_hashmap_steal_first_key` (function, line 288) `static inline void *ordered_hashmap_steal_first_key(OrderedHashmap *h)`
  - `hashmap_first_key` (function, line 291) `static inline void *hashmap_first_key(Hashmap *h)`
  - `ordered_hashmap_first_key` (function, line 294) `static inline void *ordered_hashmap_first_key(OrderedHashmap *h)`
  - `hashmap_get_strv` (function, line 302) `static inline char** hashmap_get_strv(Hashmap *h)`
  - `ordered_hashmap_get_strv` (function, line 305) `static inline char** ordered_hashmap_get_strv(OrderedHashmap *h)`
  - `hashmap_dump_sorted` (function, line 310) `static inline int hashmap_dump_sorted(Hashmap *h, void ***ret, size_t *ret_n)`
  - `ordered_hashmap_dump_sorted` (function, line 313) `static inline int ordered_hashmap_dump_sorted(OrderedHashmap *h, void ***ret, size_t *ret_n)`
  - `set_dump_sorted` (function, line 316) `static inline int set_dump_sorted(Set *h, void ***ret, size_t *ret_n)`
  - `hashmap_dump_keys_sorted` (function, line 321) `static inline int hashmap_dump_keys_sorted(Hashmap *h, void ***ret, size_t *ret_n)`
  - `ordered_hashmap_dump_keys_sorted` (function, line 324) `static inline int ordered_hashmap_dump_keys_sorted(OrderedHashmap *h, void ***ret, size_t *ret_n)`
  - `HASH_KEY_SIZE` (macro, line 18)
  - `PTR_COMPATIBLE_WITH_HASHMAP_BASE` (macro, line 35)
  - `PTR_COMPATIBLE_WITH_PLAIN_HASHMAP` (macro, line 40)
  - `HASHMAP_BASE` (macro, line 44)
  - `PLAIN_HASHMAP` (macro, line 49)
  - `hashmap_free_and_replace` (macro, line 57)
  - `ordered_hashmap_free_and_replace` (macro, line 60)
  - `hashmap_merge` (macro, line 174)
  - `ordered_hashmap_merge` (macro, line 175)
  - `_HASHMAP_BASE_FOREACH` (macro, line 334)
  - `HASHMAP_BASE_FOREACH` (macro, line 336)
  - `_HASHMAP_FOREACH` (macro, line 338)
  - `HASHMAP_FOREACH` (macro, line 341)
  - `_ORDERED_HASHMAP_FOREACH` (macro, line 343)
  - `ORDERED_HASHMAP_FOREACH` (macro, line 346)
  - `_HASHMAP_BASE_FOREACH_KEY` (macro, line 348)
  - `HASHMAP_BASE_FOREACH_KEY` (macro, line 351)
  - `_HASHMAP_FOREACH_KEY` (macro, line 353)
  - `HASHMAP_FOREACH_KEY` (macro, line 356)
  - `_ORDERED_HASHMAP_FOREACH_KEY` (macro, line 358)
  - `ORDERED_HASHMAP_FOREACH_KEY` (macro, line 361)
  - `_cleanup_hashmap_free_` (macro, line 366)
  - `_cleanup_ordered_hashmap_free_` (macro, line 368)
  - `_cleanup_iterated_cache_free_` (macro, line 371)

## src/basic/hexdecoct.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `octchar` (function, line 10) `char octchar(int x)`
  - `unoctchar` (function, line 14) `int unoctchar(char c)`
  - `decchar` (function, line 22) `char decchar(int x)`
  - `undecchar` (function, line 26) `int undecchar(char c)`
  - `hexchar` (function, line 34) `char hexchar(int x)`
  - `unhexchar` (function, line 39) `int unhexchar(char c)`
  - `hexmem` (function, line 53) `char* hexmem(const void *p, size_t l)`
  - `unhex_next` (function, line 72) `static int unhex_next(const char **p, size_t *l)`
  - `unhexmem_full` (function, line 108) `int unhexmem_full(
                const char *p,
                size_t l,
                bool ...`
  - `base32hexchar` (function, line 166) `char base32hexchar(int x)`
  - `unbase32hexchar` (function, line 170) `int unbase32hexchar(char c)`
  - `base32hexmem` (function, line 184) `char* base32hexmem(const void *p, size_t l, bool padding)`
  - `unbase32hexmem` (function, line 292) `int unbase32hexmem(const char *p, size_t l, bool padding, void **mem, size_t *_len)`
  - `base64char` (function, line 515) `char base64char(int x)`
  - `urlsafe_base64char` (function, line 523) `char urlsafe_base64char(int x)`
  - `unbase64char` (function, line 527) `int unbase64char(char c)`
  - `maybe_line_break` (function, line 556) `static void maybe_line_break(char **x, char *start, size_t line_break)`
  - `base64mem_full` (function, line 573) `ssize_t base64mem_full(
                const void *p,
                size_t l,
                ...`
  - `base64_append_width` (function, line 639) `static ssize_t base64_append_width(
                char **prefix,
                size_t plen,
 ...`
  - `base64_append` (function, line 696) `ssize_t base64_append(
                char **prefix,
                size_t plen,
              ...`
  - `unbase64_next` (function, line 712) `static int unbase64_next(const char **p, size_t *l)`
  - `unbase64mem_full` (function, line 754) `int unbase64mem_full(
                const char *p,
                size_t l,
                bo...`
  - `hexdump` (function, line 852) `void hexdump(FILE *f, const void *p, size_t s)`

## src/basic/hexdecoct.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unhexmem` (function, line 17) `static inline int unhexmem(const char *p, void **ret_data, size_t *ret_size)`
  - `base64mem` (function, line 32) `static inline ssize_t base64mem(const void *p, size_t l, char **ret)`
  - `unbase64mem` (function, line 44) `static inline int unbase64mem(const char *p, void **ret_data, size_t *ret_size)`

## src/basic/hmac.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hmac_sha256` (function, line 11) `void hmac_sha256(const void *key,
                 size_t key_size,
                 const void *...`
  - `HMAC_BLOCK_SIZE` (macro, line 7)
  - `INNER_PADDING_BYTE` (macro, line 9)
  - `OUTER_PADDING_BYTE` (macro, line 10)

## src/basic/hmac.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/hostname-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_default_hostname_raw` (function, line 13) `char* get_default_hostname_raw(void)`
  - `valid_ldh_char` (function, line 40) `bool valid_ldh_char(char c)`
  - `hostname_is_valid` (function, line 48) `bool hostname_is_valid(const char *s, ValidHostnameFlags flags)`
  - `hostname_cleanup` (function, line 103) `char* hostname_cleanup(char *s)`
  - `is_localhost` (function, line 141) `bool is_localhost(const char *hostname)`
  - `etc_hostname` (function, line 159) `const char* etc_hostname(void)`
  - `etc_machine_info` (function, line 168) `const char* etc_machine_info(void)`
  - `get_pretty_hostname` (function, line 177) `int get_pretty_hostname(char **ret)`
  - `split_user_at_host` (function, line 194) `int split_user_at_host(const char *s, char **ret_user, char **ret_host)`
  - `machine_spec_valid` (function, line 235) `int machine_spec_valid(const char *s)`

## src/basic/hostname-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `is_gateway_hostname` (function, line 24) `static inline bool is_gateway_hostname(const char *hostname)`
  - `is_outbound_hostname` (function, line 29) `static inline bool is_outbound_hostname(const char *hostname)`
  - `is_dns_stub_hostname` (function, line 34) `static inline bool is_dns_stub_hostname(const char *hostname)`
  - `is_dns_proxy_stub_hostname` (function, line 38) `static inline bool is_dns_proxy_stub_hostname(const char *hostname)`
  - `LINUX_HOST_NAME_MAX` (macro, line 8)

## src/basic/in-addr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `in4_addr_is_null` (function, line 18) `bool in4_addr_is_null(const struct in_addr *a)`
  - `in6_addr_is_null` (function, line 24) `bool in6_addr_is_null(const struct in6_addr *a)`
  - `in_addr_is_null` (function, line 30) `int in_addr_is_null(int family, const union in_addr_union *u)`
  - `in4_addr_is_link_local` (function, line 42) `bool in4_addr_is_link_local(const struct in_addr *a)`
  - `in4_addr_is_link_local_dynamic` (function, line 48) `bool in4_addr_is_link_local_dynamic(const struct in_addr *a)`
  - `in6_addr_is_link_local` (function, line 62) `bool in6_addr_is_link_local(const struct in6_addr *a)`
  - `in_addr_is_link_local` (function, line 68) `int in_addr_is_link_local(int family, const union in_addr_union *u)`
  - `in6_addr_is_link_local_all_nodes` (function, line 80) `bool in6_addr_is_link_local_all_nodes(const struct in6_addr *a)`
  - `in4_addr_is_multicast` (function, line 90) `bool in4_addr_is_multicast(const struct in_addr *a)`
  - `in6_addr_is_multicast` (function, line 96) `bool in6_addr_is_multicast(const struct in6_addr *a)`
  - `in_addr_is_multicast` (function, line 102) `int in_addr_is_multicast(int family, const union in_addr_union *u)`
  - `in4_addr_is_local_multicast` (function, line 114) `bool in4_addr_is_local_multicast(const struct in_addr *a)`
  - `in4_addr_is_localhost` (function, line 120) `bool in4_addr_is_localhost(const struct in_addr *a)`
  - `in4_addr_is_non_local` (function, line 127) `bool in4_addr_is_non_local(const struct in_addr *a)`
  - `in6_addr_is_loopback` (function, line 135) `static bool in6_addr_is_loopback(const struct in6_addr *a)`
  - `in_addr_is_localhost` (function, line 139) `int in_addr_is_localhost(int family, const union in_addr_union *u)`
  - `in_addr_is_localhost_one` (function, line 151) `int in_addr_is_localhost_one(int family, const union in_addr_union *u)`
  - `in6_addr_is_ipv4_mapped_address` (function, line 164) `bool in6_addr_is_ipv4_mapped_address(const struct in6_addr *a)`
  - `in4_addr_equal` (function, line 170) `bool in4_addr_equal(const struct in_addr *a, const struct in_addr *b)`
  - `in6_addr_equal` (function, line 177) `bool in6_addr_equal(const struct in6_addr *a, const struct in6_addr *b)`
  - `in_addr_equal` (function, line 184) `int in_addr_equal(int family, const union in_addr_union *a, const union in_addr_union *b)`
  - `in4_addr_prefix_intersect` (function, line 197) `bool in4_addr_prefix_intersect(
                const struct in_addr *a,
                unsigned...`
  - `in6_addr_prefix_intersect` (function, line 215) `bool in6_addr_prefix_intersect(
                const struct in6_addr *a,
                unsigne...`
  - `in_addr_prefix_intersect` (function, line 243) `int in_addr_prefix_intersect(
                int family,
                const union in_addr_uni...`
  - `in_addr_prefix_next` (function, line 264) `int in_addr_prefix_next(int family, union in_addr_union *u, unsigned prefixlen)`
  - `in_addr_prefix_nth` (function, line 289) `int in_addr_prefix_nth(int family, union in_addr_union *u, unsigned prefixlen, uint64_t nth)`
  - `in_addr_random_prefix` (function, line 351) `int in_addr_random_prefix(
                int family,
                union in_addr_union *u,
  ...`
  - `in_addr_prefix_range` (function, line 428) `int in_addr_prefix_range(
                int family,
                const union in_addr_union *...`
  - `in_addr_to_string` (function, line 465) `int in_addr_to_string(int family, const union in_addr_union *u, char **ret)`
  - `typesafe_inet_ntop` (function, line 491) `const char* typesafe_inet_ntop(int family, const union in_addr_union *a, char *buf, size_t len)`
  - `typesafe_inet_ntop4` (function, line 495) `const char* typesafe_inet_ntop4(const struct in_addr *a, char *buf, size_t len)`
  - `typesafe_inet_ntop6` (function, line 499) `const char* typesafe_inet_ntop6(const struct in6_addr *a, char *buf, size_t len)`
  - `in_addr_prefix_to_string` (function, line 503) `int in_addr_prefix_to_string(
                int family,
                const union in_addr_uni...`
  - `in_addr_port_ifindex_name_to_string` (function, line 526) `int in_addr_port_ifindex_name_to_string(int family, const union in_addr_union *u, uint16_t port, ...`
  - `in_addr_from_string` (function, line 579) `int in_addr_from_string(int family, const char *s, union in_addr_union *ret)`
  - `in_addr_from_string_auto` (function, line 593) `int in_addr_from_string_auto(const char *s, int *ret_family, union in_addr_union *ret)`
  - `in4_addr_netmask_to_prefixlen` (function, line 615) `unsigned char in4_addr_netmask_to_prefixlen(const struct in_addr *addr)`
  - `in4_addr_prefixlen_to_netmask` (function, line 623) `struct in_addr* in4_addr_prefixlen_to_netmask(struct in_addr *addr, unsigned char prefixlen)`
  - `in6_addr_prefixlen_to_netmask` (function, line 637) `struct in6_addr* in6_addr_prefixlen_to_netmask(struct in6_addr *addr, unsigned char prefixlen)`
  - `in_addr_prefixlen_to_netmask` (function, line 662) `int in_addr_prefixlen_to_netmask(int family, union in_addr_union *addr, unsigned char prefixlen)`
  - `in4_addr_default_prefixlen` (function, line 676) `int in4_addr_default_prefixlen(const struct in_addr *addr, unsigned char *prefixlen)`
  - `in4_addr_default_subnet_mask` (function, line 700) `int in4_addr_default_subnet_mask(const struct in_addr *addr, struct in_addr *mask)`
  - `in4_addr_mask` (function, line 715) `int in4_addr_mask(struct in_addr *addr, unsigned char prefixlen)`
  - `in6_addr_mask` (function, line 727) `int in6_addr_mask(struct in6_addr *addr, unsigned char prefixlen)`
  - `in_addr_mask` (function, line 750) `int in_addr_mask(int family, union in_addr_union *addr, unsigned char prefixlen)`
  - `in4_addr_prefix_covers_full` (function, line 763) `int in4_addr_prefix_covers_full(
                const struct in_addr *prefix,
                un...`
  - `in6_addr_prefix_covers_full` (function, line 791) `int in6_addr_prefix_covers_full(
                const struct in6_addr *prefix,
                u...`
  - `in_addr_prefix_covers_full` (function, line 819) `int in_addr_prefix_covers_full(
                int family,
                const union in_addr_u...`
  - `in_addr_parse_prefixlen` (function, line 839) `int in_addr_parse_prefixlen(int family, const char *p, unsigned char *ret)`
  - `in_addr_prefix_from_string` (function, line 857) `int in_addr_prefix_from_string(
                const char *p,
                int family,
      ...`
  - `in_addr_prefix_from_string_auto_full` (function, line 903) `int in_addr_prefix_from_string_auto_full(
                const char *p,
                InAddrPr...`
  - `in_addr_hash_func` (function, line 957) `void in_addr_hash_func(const union in_addr_union *u, int family, struct siphash *state)`
  - `in_addr_data_hash_func` (function, line 964) `void in_addr_data_hash_func(const struct in_addr_data *a, struct siphash *state)`
  - `in_addr_data_compare_func` (function, line 972) `int in_addr_data_compare_func(const struct in_addr_data *x, const struct in_addr_data *y)`
  - `in6_addr_hash_func` (function, line 998) `void in6_addr_hash_func(const struct in6_addr *addr, struct siphash *state)`
  - `in6_addr_compare_func` (function, line 1005) `int in6_addr_compare_func(const struct in6_addr *a, const struct in6_addr *b)`

## src/basic/in-addr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_addr_data` (struct, line 14)
  - `in4_addr_is_set` (function, line 20) `static inline bool in4_addr_is_set(const struct in_addr *a)`
  - `in6_addr_is_set` (function, line 24) `static inline bool in6_addr_is_set(const struct in6_addr *a)`
  - `in_addr_is_set` (function, line 28) `static inline bool in_addr_is_set(int family, const union in_addr_union *u)`
  - `in_addr_data_is_null` (function, line 31) `static inline int in_addr_data_is_null(const struct in_addr_data *a)`
  - `in_addr_data_is_set` (function, line 35) `static inline bool in_addr_data_is_set(const struct in_addr_data *a)`
  - `in6_addr_to_string` (function, line 87) `static inline int in6_addr_to_string(const struct in6_addr *u, char **ret)`
  - `_in_addr_prefix_to_string` (function, line 109) `static inline const char* _in_addr_prefix_to_string(
                int family,
                ...`
  - `_in4_addr_prefix_to_string` (function, line 120) `static inline const char* _in4_addr_prefix_to_string(const struct in_addr *a, unsigned prefixlen,...`
  - `_in6_addr_prefix_to_string` (function, line 123) `static inline const char* _in6_addr_prefix_to_string(const struct in6_addr *a, unsigned prefixlen...`
  - `_in_addr_prefix_to_string` (function, line 129) `_in_addr_prefix_to_string(family, addr, prefixlen, (char[IN_ADDR_MAX + PREFIX_SUFFIX_MAX])`
  - `_in4_addr_prefix_to_string` (function, line 131) `_in4_addr_prefix_to_string(addr, prefixlen, (char[INET_ADDRSTRLEN + PREFIX_SUFFIX_MAX])`
  - `_in6_addr_prefix_to_string` (function, line 133) `_in6_addr_prefix_to_string(addr, prefixlen, (char[INET6_ADDRSTRLEN + PREFIX_SUFFIX_MAX])`
  - `in_addr_ifindex_to_string` (function, line 136) `static inline int in_addr_ifindex_to_string(int family, const union in_addr_union *u, int ifindex...`
  - `in_addr_port_to_string` (function, line 139) `static inline int in_addr_port_to_string(int family, const union in_addr_union *u, uint16_t port,...`
  - `in4_addr_prefix_covers` (function, line 157) `static inline int in4_addr_prefix_covers(const struct in_addr *prefix, unsigned char prefixlen, c...`
  - `in6_addr_prefix_covers` (function, line 160) `static inline int in6_addr_prefix_covers(const struct in6_addr *prefix, unsigned char prefixlen, ...`
  - `in_addr_prefix_covers` (function, line 163) `static inline int in_addr_prefix_covers(int family, const union in_addr_union *prefix, unsigned c...`
  - `in_addr_prefix_from_string_auto` (function, line 175) `static inline int in_addr_prefix_from_string_auto(const char *p, int *ret_family, union in_addr_u...`
  - `FAMILY_ADDRESS_SIZE` (function, line 178) `static inline size_t FAMILY_ADDRESS_SIZE(int family)`
  - `PTR_TO_IN4_ADDR` (function, line 211) `static inline void PTR_TO_IN4_ADDR(const void *p, struct in_addr *ret)`
  - `IN4_ADDR_TO_PTR` (function, line 216) `static inline void* IN4_ADDR_TO_PTR(const struct in_addr *a)`
  - `IN_ADDR_MAX` (macro, line 98)
  - `IN_ADDR_TO_STRING` (macro, line 99)
  - `IN4_ADDR_TO_STRING` (macro, line 100)
  - `IN6_ADDR_TO_STRING` (macro, line 101)
  - `PREFIX_SUFFIX_MAX` (macro, line 126)
  - `IN_ADDR_PREFIX_TO_STRING` (macro, line 128)
  - `IN4_ADDR_PREFIX_TO_STRING` (macro, line 130)
  - `IN6_ADDR_PREFIX_TO_STRING` (macro, line 132)
  - `FAMILY_ADDRESS_SIZE_SAFE` (macro, line 189)
  - `IN_ADDR_NULL` (macro, line 199)
  - `IPV4_ADDRESS_FMT_STR` (macro, line 221)
  - `IPV4_ADDRESS_FMT_VAL` (macro, line 223)

## src/basic/initrd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `in_initrd` (function, line 11) `bool in_initrd(void)`
  - `in_initrd_force` (function, line 37) `void in_initrd_force(bool value)`

## src/basic/initrd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/inotify-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inotify_event_next` (function, line 7) `bool inotify_event_next(
                union inotify_event_buffer *buffer,
                size...`
  - `inotify_add_watch_fd` (function, line 44) `int inotify_add_watch_fd(int fd, int what, uint32_t mask)`
  - `inotify_add_watch_and_warn` (function, line 62) `int inotify_add_watch_and_warn(int fd, const char *pathname, uint32_t mask)`

## src/basic/inotify-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `INOTIFY_EVENT_MAX` (macro, line 8)
  - `FOREACH_INOTIFY_EVENT_FULL` (macro, line 12)
  - `FOREACH_INOTIFY_EVENT` (macro, line 15)
  - `FOREACH_INOTIFY_EVENT_WARN` (macro, line 18)

## src/basic/io-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `flush_fd` (function, line 12) `int flush_fd(int fd)`
  - `loop_read` (function, line 51) `ssize_t loop_read(int fd, void *buf, size_t nbytes, bool do_poll)`
  - `loop_read_exact` (function, line 97) `int loop_read_exact(int fd, void *buf, size_t nbytes, bool do_poll)`
  - `loop_write_full` (function, line 109) `int loop_write_full(int fd, const void *buf, size_t nbytes, usec_t timeout)`
  - `pipe_eof` (function, line 180) `int pipe_eof(int fd)`
  - `ppoll_usec_full` (function, line 190) `int ppoll_usec_full(struct pollfd *fds, size_t n_fds, usec_t timeout, const sigset_t *ss)`
  - `fd_wait_for_event` (function, line 230) `int fd_wait_for_event(int fd, int event, usec_t timeout)`
  - `nul_length` (function, line 247) `static size_t nul_length(const uint8_t *p, size_t sz)`
  - `sparse_write` (function, line 262) `ssize_t sparse_write(int fd, const void *p, size_t sz, size_t run_length)`

## src/basic/io-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `loop_write` (function, line 12) `static inline int loop_write(int fd, const void *buf, size_t nbytes)`
  - `FILE_SIZE_VALID` (function, line 26) `static inline bool FILE_SIZE_VALID(uint64_t l)`
  - `FILE_SIZE_VALID_OR_INFINITY` (function, line 33) `static inline bool FILE_SIZE_VALID_OR_INFINITY(uint64_t l)`

## src/basic/iovec-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovec_total_size` (function, line 18) `size_t iovec_total_size(const struct iovec *iovec, size_t n)`
  - `iovec_increment` (function, line 29) `bool iovec_increment(struct iovec *iovec, size_t n, size_t k)`
  - `FOREACH_ARRAY` (function, line 35) `FOREACH_ARRAY(j, iovec, n)`
  - `iovec_make_string` (function, line 54) `struct iovec* iovec_make_string(struct iovec *iovec, const char *s)`
  - `iovec_done_erase` (function, line 61) `void iovec_done_erase(struct iovec *iovec)`
  - `set_iovec_string_field` (function, line 68) `char* set_iovec_string_field(struct iovec *iovec, size_t *n_iovec, const char *field, const char ...`
  - `set_iovec_string_field_free` (function, line 80) `char* set_iovec_string_field_free(struct iovec *iovec, size_t *n_iovec, const char *field, char *...`
  - `iovec_array_free` (function, line 91) `void iovec_array_free(struct iovec *iovec, size_t n_iovec)`
  - `iovec_memcmp` (function, line 100) `int iovec_memcmp(const struct iovec *a, const struct iovec *b)`
  - `iovec_memdup` (function, line 111) `struct iovec* iovec_memdup(const struct iovec *source, struct iovec *ret)`
  - `iovec_append` (function, line 127) `struct iovec* iovec_append(struct iovec *iovec, const struct iovec *append)`

## src/basic/iovec-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec_make_string` (function, line 19) `*iovec_make_string(&(struct iovec)`
  - `IOVEC_MAKE_STRING` (macro, line 17)
  - `CONST_IOVEC_MAKE_STRING` (macro, line 20)
  - `IOVEC_MAKE_BYTE` (macro, line 26)

## src/basic/iovec-wrapper.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovw_new` (function, line 9) `struct iovec_wrapper *iovw_new(void)`
  - `iovw_done` (function, line 13) `void iovw_done(struct iovec_wrapper *iovw)`
  - `iovw_done_free` (function, line 20) `void iovw_done_free(struct iovec_wrapper *iovw)`
  - `iovw_free_free` (function, line 29) `struct iovec_wrapper *iovw_free_free(struct iovec_wrapper *iovw)`
  - `iovw_free` (function, line 37) `struct iovec_wrapper *iovw_free(struct iovec_wrapper *iovw)`
  - `iovw_put` (function, line 45) `int iovw_put(struct iovec_wrapper *iovw, void *data, size_t len)`
  - `iovw_put_string_field_full` (function, line 63) `int iovw_put_string_field_full(struct iovec_wrapper *iovw, bool replace, const char *field, const...`
  - `iovw_put_string_fieldf_full` (function, line 88) `int iovw_put_string_fieldf_full(struct iovec_wrapper *iovw, bool replace, const char *field, cons...`
  - `iovw_put_string_field_free` (function, line 104) `int iovw_put_string_field_free(struct iovec_wrapper *iovw, const char *field, char *value)`
  - `iovw_rebase` (function, line 110) `void iovw_rebase(struct iovec_wrapper *iovw, void *old, void *new)`
  - `FOREACH_ARRAY` (function, line 113) `FOREACH_ARRAY(i, iovw->iovec, iovw->count)`
  - `iovw_size` (function, line 119) `size_t iovw_size(const struct iovec_wrapper *iovw)`
  - `iovw_append` (function, line 126) `int iovw_append(struct iovec_wrapper *target, const struct iovec_wrapper *source)`
  - `FOREACH_ARRAY` (function, line 139) `FOREACH_ARRAY(iovec, source->iovec, source->count)`

## src/basic/iovec-wrapper.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec_wrapper` (struct, line 6)
  - `iovw_consume` (function, line 21) `static inline int iovw_consume(struct iovec_wrapper *iovw, void *data, size_t len)`
  - `iovw_isempty` (function, line 31) `static inline bool iovw_isempty(const struct iovec_wrapper *iovw)`
  - `iovw_put_string_field` (function, line 37) `static inline int iovw_put_string_field(struct iovec_wrapper *iovw, const char *field, const char...`
  - `iovw_replace_string_field` (function, line 40) `static inline int iovw_replace_string_field(struct iovec_wrapper *iovw, const char *field, const ...`
  - `iovw_put_string_fieldf` (macro, line 44)
  - `iovw_replace_string_fieldf` (macro, line 45)

## src/basic/iterator.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Iterator` (struct, line 9)
  - `_IDX_ITERATOR_FIRST` (macro, line 18)
  - `ITERATOR_FIRST` (macro, line 20)
  - `ITERATOR_IS_FIRST` (macro, line 21)

## src/basic/keyring-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `keyring_read` (function, line 6) `int keyring_read(key_serial_t serial, void **ret, size_t *ret_size)`
  - `keyring_describe` (function, line 36) `int keyring_describe(key_serial_t serial, char **ret)`

## src/basic/keyring-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TAKE_KEY_SERIAL` (macro, line 9)

## src/basic/label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `label_ops_set` (function, line 6) `int label_ops_set(const LabelOps *ops)`
  - `label_ops_reset` (function, line 16) `void label_ops_reset(void)`
  - `label_ops_pre` (function, line 20) `int label_ops_pre(int dir_fd, const char *path, mode_t mode)`
  - `label_ops_post` (function, line 27) `int label_ops_post(int dir_fd, const char *path, bool created)`

## src/basic/label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LabelOps` (struct, line 6)

## src/basic/limits-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `physical_memory` (function, line 13) `uint64_t physical_memory(void)`
  - `physical_memory_scale` (function, line 67) `uint64_t physical_memory_scale(uint64_t v, uint64_t max)`
  - `system_tasks_max` (function, line 99) `uint64_t system_tasks_max(void)`
  - `system_tasks_max_scale` (function, line 156) `uint64_t system_tasks_max_scale(uint64_t v, uint64_t max)`

## src/basic/limits-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LIST_HEAD` (macro, line 8)
  - `LIST_FIELDS` (macro, line 12)
  - `LIST_HEAD_INIT` (macro, line 16)
  - `LIST_INIT` (macro, line 22)
  - `LIST_PREPEND` (macro, line 30)
  - `LIST_APPEND` (macro, line 42)
  - `LIST_REMOVE` (macro, line 50)
  - `LIST_FIND_HEAD` (macro, line 67)
  - `LIST_FIND_TAIL` (macro, line 76)
  - `LIST_INSERT_AFTER` (macro, line 85)
  - `LIST_INSERT_BEFORE` (macro, line 104)
  - `LIST_JUST_US` (macro, line 131)
  - `LIST_FOREACH_WITH_NEXT` (macro, line 141)
  - `LIST_FOREACH` (macro, line 143)
  - `_LIST_FOREACH_WITH_PREV` (macro, line 146)
  - `LIST_FOREACH_BACKWARDS` (macro, line 149)
  - `LIST_FOREACH_OTHERS` (macro, line 154)
  - `LIST_LOOP_BUT_ONE` (macro, line 167)
  - `LIST_JOIN` (macro, line 173)
  - `LIST_POP` (macro, line 187)
  - `LIST_CLEAR` (macro, line 196)
  - `_LIST_CLEAR` (macro, line 201)

## src/basic/locale-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `locarhead` (struct, line 71)
  - `namehashent` (struct, line 93)
  - `normalize_locale` (function, line 23) `static char* normalize_locale(const char *name)`
  - `get_locale_dir` (function, line 57) `static const char* get_locale_dir(void)`
  - `add_locales_from_archive` (function, line 68) `static int add_locales_from_archive(Set *locales)`
  - `add_locales_from_libdir` (function, line 171) `static int add_locales_from_libdir(Set *locales)`
  - `FOREACH_DIRENT` (function, line 181) `FOREACH_DIRENT(de, dir, return -errno)`
  - `add_locales_for_musl` (function, line 201) `static int add_locales_for_musl(Set *locales)`
  - `FOREACH_DIRENT` (function, line 210) `FOREACH_DIRENT(de, dir, return -errno)`
  - `get_locales` (function, line 227) `int get_locales(char ***ret)`
  - `SET_FOREACH` (function, line 251) `SET_FOREACH(locale, locales)`
  - `locale_is_valid` (function, line 285) `bool locale_is_valid(const char *name)`
  - `locale_is_installed` (function, line 308) `int locale_is_installed(const char *name)`
  - `is_locale_utf8_impl` (function, line 336) `static bool is_locale_utf8_impl(void)`
  - `is_locale_utf8` (function, line 371) `bool is_locale_utf8(void)`
  - `locale_variables_free` (function, line 380) `void locale_variables_free(char *l[_VARIABLE_LC_MAX])`
  - `locale_variables_simplify` (function, line 384) `void locale_variables_simplify(char *l[_VARIABLE_LC_MAX])`

## src/basic/locale-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `freelocalep` (function, line 40) `static inline void freelocalep(locale_t *p)`
  - `locale_variables_freep` (function, line 49) `static inline void locale_variables_freep(char*(*l)[_VARIABLE_LC_MAX])`
  - `_` (macro, line 33)
  - `N_` (macro, line 35)

## src/basic/lock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_lock_file_at` (function, line 22) `int make_lock_file_at(int dir_fd, const char *p, int operation, LockFile *ret)`
  - `make_lock_file_for` (function, line 64) `int make_lock_file_for(const char *p, int operation, LockFile *ret)`
  - `release_lock_file` (function, line 85) `void release_lock_file(LockFile *f)`
  - `fcntl_lock` (function, line 111) `static int fcntl_lock(int fd, int operation, bool ofd)`
  - `posix_lock` (function, line 155) `int posix_lock(int fd, int operation)`
  - `unposix_lock` (function, line 159) `int unposix_lock(int fd, int operation)`
  - `posix_unlockpp` (function, line 163) `void posix_unlockpp(int **fd)`
  - `unposix_unlockpp` (function, line 173) `void unposix_unlockpp(int **fd)`
  - `lock_generic` (function, line 183) `int lock_generic(int fd, LockType type, int operation)`
  - `lock_generic_with_timeout` (function, line 200) `int lock_generic_with_timeout(int fd, LockType type, int operation, usec_t timeout)`

## src/basic/lock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LockFile` (struct, line 9)
  - `make_lock_file` (function, line 17) `static inline int make_lock_file(const char *p, int operation, LockFile *ret)`
  - `LOCK_FILE_INIT` (macro, line 22)
  - `CLEANUP_POSIX_UNLOCK` (macro, line 28)
  - `CLEANUP_UNPOSIX_UNLOCK` (macro, line 35)

## src/basic/log-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_context_enabled` (function, line 16) `bool log_context_enabled(void)`
  - `log_context_attach` (function, line 34) `static LogContext* log_context_attach(LogContext *c)`
  - `log_context_detach` (function, line 44) `static LogContext* log_context_detach(LogContext *c)`
  - `log_context_new` (function, line 57) `LogContext* log_context_new(const char *key, const char *value)`
  - `log_context_new_strv` (function, line 81) `LogContext* log_context_new_strv(char **fields, bool owned)`
  - `LIST_FOREACH` (function, line 85) `LIST_FOREACH(ll, i, _log_context)
                if (i->fields == fields)`
  - `log_context_new_iov` (function, line 104) `LogContext* log_context_new_iov(struct iovec *input_iovec, size_t n_input_iovec, bool owned)`
  - `LIST_FOREACH` (function, line 108) `LIST_FOREACH(ll, i, _log_context)
                if (i->input_iovec == input_iovec && i->n_input...`
  - `log_context_free` (function, line 128) `static LogContext* log_context_free(LogContext *c)`
  - `log_context_new_strv_consume` (function, line 146) `LogContext* log_context_new_strv_consume(char **fields)`
  - `log_context_new_iov_consume` (function, line 154) `LogContext* log_context_new_iov_consume(struct iovec *input_iovec, size_t n_input_iovec)`
  - `log_context_head` (function, line 162) `LogContext* log_context_head(void)`
  - `log_context_num_contexts` (function, line 166) `size_t log_context_num_contexts(void)`
  - `log_context_num_fields` (function, line 175) `size_t log_context_num_fields(void)`
  - `_reset_log_level` (function, line 179) `void _reset_log_level(int *saved_log_level)`

## src/basic/log-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogContext` (struct, line 35)
  - `LOG_CONTEXT_PUSH` (function, line 10) `*
 * LOG_CONTEXT_PUSH() will add the provided field to the log context and will remove it again w...`
  - `_LOG_CONTEXT_SET_LOG_LEVEL` (function, line 75) `_LOG_CONTEXT_SET_LOG_LEVEL(level, UNIQ_T(l, UNIQ))

#define LOG_CONTEXT_PUSH(...) \
        LOG_C...`
  - `_LOG_CONTEXT_SET_LOG_LEVEL` (macro, line 70)
  - `LOG_CONTEXT_SET_LOG_LEVEL` (macro, line 73)
  - `LOG_CONTEXT_PUSH` (macro, line 76)
  - `LOG_CONTEXT_PUSHF` (macro, line 79)
  - `_LOG_CONTEXT_PUSH_KEY_VALUE` (macro, line 82)
  - `LOG_CONTEXT_PUSH_KEY_VALUE` (macro, line 85)
  - `_LOG_CONTEXT_PUSH_STRV` (macro, line 88)
  - `LOG_CONTEXT_PUSH_STRV` (macro, line 91)
  - `_LOG_CONTEXT_PUSH_IOV` (macro, line 94)
  - `LOG_CONTEXT_PUSH_IOV` (macro, line 97)
  - `_LOG_CONTEXT_CONSUME_STR` (macro, line 105)
  - `LOG_CONTEXT_CONSUME_STR` (macro, line 111)
  - `_LOG_CONTEXT_CONSUME_STRV` (macro, line 114)
  - `LOG_CONTEXT_CONSUME_STRV` (macro, line 117)
  - `_LOG_CONTEXT_CONSUME_IOV` (macro, line 120)
  - `LOG_CONTEXT_CONSUME_IOV` (macro, line 123)

## src/basic/log-ratelimit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogRateLimit` (struct, line 7)
  - `log_ratelimit_internal` (macro, line 12)
  - `log_ratelimit_full_errno` (macro, line 32)
  - `log_ratelimit_full` (macro, line 41)
  - `log_ratelimit_info` (macro, line 46)
  - `log_ratelimit_notice` (macro, line 47)
  - `log_ratelimit_warning` (macro, line 48)
  - `log_ratelimit_error` (macro, line 49)
  - `log_ratelimit_emergency` (macro, line 50)
  - `log_ratelimit_info_errno` (macro, line 53)
  - `log_ratelimit_notice_errno` (macro, line 54)
  - `log_ratelimit_warning_errno` (macro, line 55)
  - `log_ratelimit_error_errno` (macro, line 56)
  - `log_ratelimit_emergency_errno` (macro, line 57)

## src/basic/log.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_close_console` (function, line 89) `static void log_close_console(void)`
  - `log_open_console` (function, line 95) `static int log_open_console(void)`
  - `log_close_kmsg` (function, line 117) `static void log_close_kmsg(void)`
  - `log_open_kmsg` (function, line 122) `static int log_open_kmsg(void)`
  - `log_close_syslog` (function, line 135) `static void log_close_syslog(void)`
  - `create_log_socket` (function, line 140) `static int create_log_socket(int type)`
  - `log_open_syslog` (function, line 162) `static int log_open_syslog(void)`
  - `log_close_journal` (function, line 201) `static void log_close_journal(void)`
  - `log_open_journal` (function, line 209) `static int log_open_journal(void)`
  - `stderr_is_journal` (function, line 232) `bool stderr_is_journal(void)`
  - `log_open` (function, line 258) `int log_open(void)`
  - `log_set_target` (function, line 336) `void log_set_target(LogTarget target)`
  - `log_set_target_and_open` (function, line 350) `void log_set_target_and_open(LogTarget target)`
  - `log_close` (function, line 355) `void log_close(void)`
  - `log_forget_fds` (function, line 364) `void log_forget_fds(void)`
  - `log_set_max_level` (function, line 371) `int log_set_max_level(int level)`
  - `log_set_facility` (function, line 391) `void log_set_facility(int facility)`
  - `check_console_fd_is_tty` (function, line 395) `static bool check_console_fd_is_tty(void)`
  - `write_to_console` (function, line 405) `static int write_to_console(
                int level,
                int error,
              ...`
  - `write_to_syslog` (function, line 500) `static int write_to_syslog(
                int level,
                int error,
               ...`
  - `write_to_kmsg` (function, line 566) `static int write_to_kmsg(
                int level,
                int error,
                c...`
  - `log_do_header` (function, line 618) `static int log_do_header(
                char *header,
                size_t size,
            ...`
  - `log_do_context` (function, line 668) `static void log_do_context(struct iovec *iovec, size_t iovec_len, size_t *n)`
  - `LIST_FOREACH` (function, line 672) `LIST_FOREACH(ll, c, log_context_head())`
  - `STRV_FOREACH` (function, line 674) `STRV_FOREACH(s, c->fields)`
  - `write_to_journal` (function, line 700) `static int write_to_journal(
                int level,
                int error,
              ...`
  - `log_dispatch_internal` (function, line 749) `int log_dispatch_internal(
                int level,
                int error,
                ...`
  - `log_dump_internal` (function, line 830) `int log_dump_internal(
                int level,
                int error,
                cons...`
  - `log_internalv` (function, line 848) `int log_internalv(
                int level,
                int error,
                const ch...`
  - `log_internal` (function, line 869) `int log_internal(
                int level,
                int error,
                const cha...`
  - `log_object_internalv` (function, line 887) `int log_object_internalv(
                int level,
                int error,
                c...`
  - `log_object_internal` (function, line 917) `int log_object_internal(
                int level,
                int error,
                co...`
  - `log_oom_internal` (function, line 939) `int log_oom_internal(int level, const char *file, int line, const char *func)`
  - `log_format_iovec` (function, line 943) `int log_format_iovec(
                struct iovec *iovec,
                size_t iovec_len,
    ...`
  - `log_struct_internal` (function, line 982) `int log_struct_internal(
                int level,
                int error,
                co...`
  - `log_struct_iovec_internal` (function, line 1091) `int log_struct_iovec_internal(
                int level,
                int error,
            ...`
  - `log_set_target_from_string` (function, line 1154) `int log_set_target_from_string(const char *e)`
  - `log_set_max_level_from_string` (function, line 1165) `int log_set_max_level_from_string(const char *e)`
  - `log_max_levels_to_string` (function, line 1210) `int log_max_levels_to_string(int level, char **ret)`
  - `log_set_ratelimit_kmsg_from_string` (function, line 1239) `static int log_set_ratelimit_kmsg_from_string(const char *e)`
  - `parse_proc_cmdline_item` (function, line 1250) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `should_parse_proc_cmdline` (function, line 1309) `static bool should_parse_proc_cmdline(void)`
  - `log_parse_environment_variables` (function, line 1318) `void log_parse_environment_variables(void)`
  - `log_parse_environment` (function, line 1365) `void log_parse_environment(void)`
  - `log_get_target` (function, line 1374) `LogTarget log_get_target(void)`
  - `log_settle_target` (function, line 1378) `void log_settle_target(void)`
  - `log_get_max_level` (function, line 1396) `int log_get_max_level(void)`
  - `log_get_target_max_level` (function, line 1400) `int log_get_target_max_level(LogTarget target)`
  - `log_show_color` (function, line 1406) `void log_show_color(bool b)`
  - `log_get_show_color` (function, line 1410) `bool log_get_show_color(void)`
  - `log_show_location` (function, line 1414) `void log_show_location(bool b)`
  - `log_get_show_location` (function, line 1418) `bool log_get_show_location(void)`
  - `log_show_time` (function, line 1422) `void log_show_time(bool b)`
  - `log_get_show_time` (function, line 1426) `bool log_get_show_time(void)`
  - `log_show_tid` (function, line 1430) `void log_show_tid(bool b)`
  - `log_get_show_tid` (function, line 1434) `bool log_get_show_tid(void)`
  - `log_show_color_from_string` (function, line 1438) `int log_show_color_from_string(const char *e)`
  - `log_show_location_from_string` (function, line 1449) `int log_show_location_from_string(const char *e)`
  - `log_show_time_from_string` (function, line 1460) `int log_show_time_from_string(const char *e)`
  - `log_show_tid_from_string` (function, line 1471) `int log_show_tid_from_string(const char *e)`
  - `log_on_console` (function, line 1482) `bool log_on_console(void)`
  - `log_received_signal` (function, line 1504) `void log_received_signal(int level, const struct signalfd_siginfo *si)`
  - `set_log_syntax_callback` (function, line 1522) `void set_log_syntax_callback(log_syntax_callback_t cb, void *userdata)`
  - `log_syntax_internal` (function, line 1530) `int log_syntax_internal(
                const char *unit,
                int level,
           ...`
  - `log_syntax_invalid_utf8_internal` (function, line 1604) `int log_syntax_invalid_utf8_internal(
                const char *unit,
                int level...`
  - `log_syntax_parse_error_internal` (function, line 1625) `int log_syntax_parse_error_internal(
                const char *unit,
                const char...`
  - `log_set_upgrade_syslog_to_journal` (function, line 1663) `void log_set_upgrade_syslog_to_journal(bool b)`
  - `log_set_always_reopen_console` (function, line 1675) `void log_set_always_reopen_console(bool b)`
  - `log_set_open_when_needed` (function, line 1679) `void log_set_open_when_needed(bool b)`
  - `log_set_prohibit_ipc` (function, line 1683) `void log_set_prohibit_ipc(bool b)`
  - `log_emergency_level` (function, line 1687) `int log_emergency_level(void)`
  - `log_dup_console` (function, line 1694) `int log_dup_console(void)`
  - `log_setup` (function, line 1711) `void log_setup(void)`
  - `_log_set_prefix` (function, line 1719) `const char* _log_set_prefix(const char *prefix, bool force)`
  - `SNDBUF_SIZE` (macro, line 38)
  - `IOVEC_MAX` (macro, line 40)
  - `assert_raw` (macro, line 82)

## src/basic/log.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `clear_log_syntax_callback` (function, line 38) `static inline void clear_log_syntax_callback(dummy_t *dummy)`
  - `_log_unset_prefixp` (function, line 383) `static inline const char* _log_unset_prefixp(const char **p)`
  - `LOG_NULL` (macro, line 27)
  - `SYNTHETIC_ERRNO` (macro, line 29)
  - `IS_SYNTHETIC_ERRNO` (macro, line 31)
  - `ERRNO_VALUE` (macro, line 32)
  - `log_dispatch` (macro, line 178)
  - `log_full_errno_zerook` (macro, line 183)
  - `ASSERT_NON_ZERO` (macro, line 193)
  - `ASSERT_UNDERFLOW` (macro, line 194)
  - `ASSERT_NON_ZERO` (macro, line 196)
  - `ASSERT_UNDERFLOW` (macro, line 197)
  - `log_full_errno` (macro, line 203)
  - `log_full` (macro, line 210)
  - `log_debug` (macro, line 221)
  - `log_info` (macro, line 222)
  - `log_notice` (macro, line 223)
  - `log_warning` (macro, line 224)
  - `log_error` (macro, line 225)
  - `log_emergency` (macro, line 226)
  - `log_debug_errno` (macro, line 229)
  - `log_info_errno` (macro, line 230)
  - `log_notice_errno` (macro, line 231)
  - `log_warning_errno` (macro, line 232)
  - `log_error_errno` (macro, line 233)
  - `log_emergency_errno` (macro, line 234)
  - `log_once` (macro, line 239)
  - `log_once_errno` (macro, line 246)
  - `log_trace` (macro, line 260)
  - `log_trace_errno` (macro, line 261)
  - `log_trace` (macro, line 263)
  - `log_trace_errno` (macro, line 264)
  - `log_struct_errno` (macro, line 268)
  - `log_struct` (macro, line 270)
  - `log_struct_iovec_errno` (macro, line 271)
  - `log_struct_iovec` (macro, line 274)
  - `log_dump` (macro, line 277)
  - `log_oom_full` (macro, line 279)
  - `log_oom` (macro, line 281)
  - `log_oom_debug` (macro, line 282)
  - `log_oom_warning` (macro, line 283)
  - `LOG_ITEM` (macro, line 292)
  - `LOG_ITEM` (macro, line 297)
  - `LOG_ITEM` (macro, line 299)
  - `LOG_MESSAGE` (macro, line 301)
  - `LOG_MESSAGE_ID` (macro, line 303)
  - `log_syntax` (macro, line 355)
  - `log_syntax_invalid_utf8` (macro, line 363)
  - `log_syntax_parse_error_full` (macro, line 371)
  - `log_syntax_parse_error` (macro, line 374)
  - `DEBUG_LOGGING` (macro, line 377)
  - `LOG_SET_PREFIX` (macro, line 388)

## src/basic/login-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `session_id_valid` (function, line 7) `bool session_id_valid(const char *id)`
  - `logind_running` (function, line 15) `bool logind_running(void)`

## src/basic/login-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SD_LOGIND_ROOT_CHECK_INHIBITORS` (macro, line 5)
  - `SD_LOGIND_REBOOT_VIA_KEXEC` (macro, line 7)
  - `SD_LOGIND_SOFT_REBOOT` (macro, line 8)
  - `SD_LOGIND_SOFT_REBOOT_IF_NEXTROOT_SET_UP` (macro, line 9)
  - `SD_LOGIND_SKIP_INHIBITORS` (macro, line 10)
  - `SD_LOGIND_INTERACTIVE` (macro, line 13)
  - `SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_PUBLIC` (macro, line 14)
  - `SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_ALL` (macro, line 16)

## src/basic/macro.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `u64_multiply_safe` (function, line 50) `static inline uint64_t u64_multiply_safe(uint64_t a, uint64_t b)`
  - `ALIGN_POWER2` (function, line 59) `static inline unsigned long ALIGN_POWER2(unsigned long u)`
  - `size_add` (function, line 179) `static inline size_t size_add(size_t x, size_t y)`
  - `HAS_FEATURE_MEMORY_SANITIZER` (macro, line 9)
  - `HAS_FEATURE_MEMORY_SANITIZER` (macro, line 13)
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 19)
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 22)
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 26)
  - `_variable_no_sanitize_address_` (macro, line 35)
  - `_variable_no_sanitize_address_` (macro, line 37)
  - `_function_no_sanitize_float_cast_overflow_` (macro, line 43)
  - `_function_no_sanitize_float_cast_overflow_` (macro, line 45)
  - `EXIT_TEST_SKIP` (macro, line 49)
  - `container_of` (macro, line 82)
  - `__container_of` (macro, line 83)
  - `PTR_TO_INT` (macro, line 88)
  - `INT_TO_PTR` (macro, line 90)
  - `PTR_TO_UINT` (macro, line 91)
  - `UINT_TO_PTR` (macro, line 92)
  - `PTR_TO_LONG` (macro, line 93)
  - `LONG_TO_PTR` (macro, line 95)
  - `PTR_TO_ULONG` (macro, line 96)
  - `ULONG_TO_PTR` (macro, line 97)
  - `PTR_TO_UINT8` (macro, line 98)
  - `UINT8_TO_PTR` (macro, line 100)
  - `PTR_TO_INT32` (macro, line 101)
  - `INT32_TO_PTR` (macro, line 103)
  - `PTR_TO_UINT32` (macro, line 104)
  - `UINT32_TO_PTR` (macro, line 105)
  - `PTR_TO_INT64` (macro, line 106)
  - `INT64_TO_PTR` (macro, line 108)
  - `PTR_TO_UINT64` (macro, line 109)
  - `UINT64_TO_PTR` (macro, line 110)
  - `CHAR_TO_STR` (macro, line 111)
  - `char_array_0` (macro, line 113)
  - `HEXADECIMAL_STR_MAX` (macro, line 118)
  - `DECIMAL_STR_MAX` (macro, line 122)
  - `DECIMAL_STR_WIDTH` (macro, line 134)
  - `SWAP_TWO` (macro, line 147)
  - `STRV_MAKE` (macro, line 153)
  - `STRV_MAKE_CONST` (macro, line 155)
  - `POINTER_MAX` (macro, line 158)
  - `READ_NOW` (macro, line 165)
  - `saturate_add` (macro, line 172)
  - `PTR_SUB1` (macro, line 194)
  - `FOREACH_ARGUMENT` (macro, line 202)
  - `_FOREACH_ARGUMENT` (macro, line 204)

## src/basic/math-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iszero_safe` (macro, line 10)
  - `fp_equal` (macro, line 14)

## src/basic/memfd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memfd_create_wrapper` (function, line 15) `int memfd_create_wrapper(const char *name, unsigned mode)`
  - `memfd_new_full` (function, line 36) `int memfd_new_full(const char *name, unsigned extra_flags)`
  - `memfd_add_seals` (function, line 70) `static int memfd_add_seals(int fd, unsigned seals)`
  - `memfd_get_seals` (function, line 76) `static int memfd_get_seals(int fd, unsigned *ret_seals)`
  - `memfd_set_sealed` (function, line 90) `int memfd_set_sealed(int fd)`
  - `memfd_get_sealed` (function, line 94) `int memfd_get_sealed(int fd)`
  - `memfd_get_size` (function, line 106) `int memfd_get_size(int fd, uint64_t *ret)`
  - `memfd_set_size` (function, line 119) `int memfd_set_size(int fd, uint64_t sz)`
  - `memfd_new_and_seal` (function, line 125) `int memfd_new_and_seal(const char *name, const void *data, size_t sz)`

## src/basic/memfd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memfd_new` (function, line 11) `static inline int memfd_new(const char *name)`
  - `memfd_new_and_seal_string` (function, line 16) `static inline int memfd_new_and_seal_string(const char *name, const char *s)`

## src/basic/memory-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `page_size` (function, line 8) `size_t page_size(void)`
  - `memdup_reverse` (function, line 22) `void* memdup_reverse(const void *mem, size_t size)`
  - `erase_and_free` (function, line 38) `void* erase_and_free(void *p)`

## src/basic/memory-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memcpy_safe` (function, line 18) `static inline void* memcpy_safe(void *dst, const void *src, size_t n)`
  - `mempcpy_safe` (function, line 26) `static inline void* mempcpy_safe(void *dst, const void *src, size_t n)`
  - `_mempcpy_typesafe` (function, line 41) `_mempcpy_typesafe(dst, src, n, UNIQ_T(sz, UNIQ))

/* Normal memcmp() requires s1 and s2 to be non...`
  - `memcmp_nn` (function, line 53) `static inline int memcmp_nn(const void *s1, size_t n1, const void *s2, size_t n2)`
  - `mempset` (function, line 59) `static inline void* mempset(void *s, int c, size_t n)`
  - `memmem_safe` (function, line 66) `static inline void* memmem_safe(const void *haystack, size_t haystacklen, const void *needle, siz...`
  - `mempmem_safe` (function, line 79) `static inline void* mempmem_safe(const void *haystack, size_t haystacklen, const void *needle, si...`
  - `erase_and_freep` (function, line 91) `static inline void erase_and_freep(void *p)`
  - `erase_char` (function, line 97) `static inline void erase_char(char *p)`
  - `PAGE_ALIGN` (macro, line 10)
  - `PAGE_ALIGN_U64` (macro, line 11)
  - `PAGE_ALIGN_DOWN` (macro, line 12)
  - `PAGE_ALIGN_DOWN_U64` (macro, line 13)
  - `PAGE_OFFSET` (macro, line 14)
  - `PAGE_OFFSET_U64` (macro, line 15)
  - `_mempcpy_typesafe` (macro, line 32)
  - `mempcpy_typesafe` (macro, line 39)
  - `zero` (macro, line 57)

## src/basic/mempool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pool` (struct, line 11)
  - `pool_ptr` (function, line 16) `static void* pool_ptr(struct pool *p)`
  - `mempool_alloc_tile` (function, line 20) `void* mempool_alloc_tile(struct mempool *mp)`
  - `mempool_alloc0_tile` (function, line 64) `void* mempool_alloc0_tile(struct mempool *mp)`
  - `mempool_free_tile` (function, line 73) `void* mempool_free_tile(struct mempool *mp, void *p)`
  - `pool_contains` (function, line 85) `static bool pool_contains(struct mempool *mp, struct pool *p, void *ptr)`
  - `pool_is_unused` (function, line 107) `static bool pool_is_unused(struct mempool *mp, struct pool *p)`
  - `pool_unlink` (function, line 129) `static void pool_unlink(struct mempool *mp, struct pool *p)`
  - `mempool_trim` (function, line 153) `void mempool_trim(struct mempool *mp)`

## src/basic/mempool.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pool` (struct, line 6)
  - `mempool` (struct, line 8)
  - `DEFINE_MEMPOOL` (macro, line 18)

## src/basic/memstream-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memstream_done` (function, line 8) `void memstream_done(MemStream *m)`
  - `memstream_init` (function, line 18) `FILE* memstream_init(MemStream *m)`
  - `memstream_finalize` (function, line 26) `int memstream_finalize(MemStream *m, char **ret_buf, size_t *ret_size)`
  - `memstream_dump_internal` (function, line 56) `int memstream_dump_internal(
                int level,
                int error,
              ...`

## src/basic/memstream-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MemStream` (struct, line 6)
  - `memstream_dump` (macro, line 24)

## src/basic/missing-drm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DRM_IOCTL_SET_MASTER` (macro, line 5)
  - `DRM_IOCTL_DROP_MASTER` (macro, line 9)

## src/basic/missing-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPV4_MIN_MTU` (macro, line 8)
  - `LOOPBACK_IFINDEX` (macro, line 17)
  - `MAX_PHYS_ITEM_ID_LEN` (macro, line 22)
  - `BOND_MAX_ARP_TARGETS` (macro, line 27)
  - `IEEE80211_MAX_SSID_LEN` (macro, line 32)
  - `NETLBL_NLTYPE_UNLABELED_NAME` (macro, line 37)

## src/basic/mkdir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkdirat_safe_internal` (function, line 20) `int mkdirat_safe_internal(
                int dir_fd,
                const char *path,
        ...`
  - `mkdirat_errno_wrapper` (function, line 82) `int mkdirat_errno_wrapper(int dirfd, const char *pathname, mode_t mode)`
  - `mkdirat_safe` (function, line 86) `int mkdirat_safe(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags)`
  - `mkdirat_parents_internal` (function, line 90) `int mkdirat_parents_internal(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, Mkd...`
  - `mkdir_parents_internal` (function, line 144) `int mkdir_parents_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gi...`
  - `mkdirat_parents` (function, line 165) `int mkdirat_parents(int dir_fd, const char *path, mode_t mode)`
  - `mkdir_parents_safe` (function, line 169) `int mkdir_parents_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, M...`
  - `mkdir_p_internal` (function, line 173) `int mkdir_p_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, Mkd...`
  - `mkdir_p` (function, line 197) `int mkdir_p(const char *path, mode_t mode)`
  - `mkdir_p_safe` (function, line 201) `int mkdir_p_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFl...`
  - `mkdir_p_root_full` (function, line 205) `int mkdir_p_root_full(const char *root, const char *p, uid_t uid, gid_t gid, mode_t m, usec_t ts,...`

## src/basic/mkdir.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mkdir_safe` (function, line 15) `static inline int mkdir_safe(const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags)`
  - `mkdir_parents` (function, line 19) `static inline int mkdir_parents(const char *path, mode_t mode)`
  - `mkdir_p_root` (function, line 26) `static inline int mkdir_p_root(const char *root, const char *p, uid_t uid, gid_t gid, mode_t m)`
  - `mkdir_safe_internal` (function, line 33) `static inline int mkdir_safe_internal(const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirF...`

## src/basic/mountpoint-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_name_to_handle_at_fatal_error` (function, line 29) `bool is_name_to_handle_at_fatal_error(int err)`
  - `name_to_handle_at_loop` (function, line 47) `int name_to_handle_at_loop(
                int fd,
                const char *path,
           ...`
  - `name_to_handle_at` (function, line 64) `*
         * This improves on raw name_to_handle_at() also in one other regard: ret_handle and re...`
  - `name_to_handle_at_try_fid` (function, line 164) `int name_to_handle_at_try_fid(
                int fd,
                const char *path,
        ...`
  - `name_to_handle_at_u64` (function, line 187) `int name_to_handle_at_u64(int fd, const char *path, uint64_t *ret)`
  - `file_handle_equal` (function, line 208) `bool file_handle_equal(const struct file_handle *a, const struct file_handle *b)`
  - `file_handle_dup` (function, line 219) `struct file_handle* file_handle_dup(const struct file_handle *fh)`
  - `is_mount_point_at` (function, line 235) `int is_mount_point_at(int dir_fd, const char *path, int flags)`
  - `path_is_mount_point_full` (function, line 280) `int path_is_mount_point_full(const char *path, const char *root, int flags)`
  - `path_get_mnt_id_at_internal` (function, line 298) `static int path_get_mnt_id_at_internal(int dir_fd, const char *path, bool unique, uint64_t *ret)`
  - `path_get_mnt_id_at` (function, line 318) `int path_get_mnt_id_at(int dir_fd, const char *path, int *ret)`
  - `path_get_unique_mnt_id_at` (function, line 331) `int path_get_unique_mnt_id_at(int dir_fd, const char *path, uint64_t *ret)`
  - `fstype_is_network` (function, line 335) `bool fstype_is_network(const char *fstype)`
  - `fstype_needs_quota` (function, line 353) `bool fstype_needs_quota(const char *fstype)`
  - `fstype_is_api_vfs` (function, line 379) `bool fstype_is_api_vfs(const char *fstype)`
  - `fstype_is_blockdev_backed` (function, line 397) `bool fstype_is_blockdev_backed(const char *fstype)`
  - `fstype_is_ro` (function, line 407) `bool fstype_is_ro(const char *fstype)`
  - `fstype_can_discard` (function, line 417) `bool fstype_can_discard(const char *fstype)`
  - `fstype_norecovery_option` (function, line 429) `const char* fstype_norecovery_option(const char *fstype)`
  - `fstype_can_fmask_dmask` (function, line 459) `bool fstype_can_fmask_dmask(const char *fstype)`
  - `fstype_can_uid_gid` (function, line 468) `bool fstype_can_uid_gid(const char *fstype)`
  - `dev_is_devtmpfs` (function, line 487) `int dev_is_devtmpfs(void)`
  - `mount_fd` (function, line 530) `static int mount_fd(
                const char *source,
                int target_fd,
         ...`
  - `mount_nofollow` (function, line 554) `int mount_nofollow(
                const char *source,
                const char *target,
     ...`
  - `mount_propagation_flag_to_string` (function, line 581) `const char* mount_propagation_flag_to_string(unsigned long flags)`
  - `mount_propagation_flag_from_string` (function, line 597) `int mount_propagation_flag_from_string(const char *name, unsigned long *ret)`
  - `mount_propagation_flag_is_valid` (function, line 612) `bool mount_propagation_flag_is_valid(unsigned long flag)`
  - `mount_new_api_supported` (function, line 616) `bool mount_new_api_supported(void)`
  - `mount_option_supported` (function, line 631) `int mount_option_supported(const char *fstype, const char *key, const char *value)`
  - `path_below_api_vfs` (function, line 678) `bool path_below_api_vfs(const char *p)`
  - `ORIGINAL_MAX_HANDLE_SZ` (macro, line 28)

## src/basic/mountpoint-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `path_to_handle_u64` (function, line 40) `static inline int path_to_handle_u64(const char *path, uint64_t *ret)`
  - `fd_to_handle_u64` (function, line 43) `static inline int fd_to_handle_u64(int fd, uint64_t *ret)`
  - `path_get_mnt_id` (function, line 51) `static inline int path_get_mnt_id(const char *path, int *ret)`
  - `path_is_mount_point` (function, line 58) `static inline int path_is_mount_point(const char *path)`
  - `TMPFS_LIMITS_DEV` (macro, line 10)
  - `TMPFS_LIMITS_PRIVATE_DEV` (macro, line 14)
  - `TMPFS_LIMITS_EMPTY_OR_ALMOST` (macro, line 17)
  - `TMPFS_LIMITS_SYS` (macro, line 18)
  - `TMPFS_LIMITS_RUN` (macro, line 22)
  - `NESTED_TMPFS_LIMITS` (macro, line 28)
  - `TMPFS_LIMITS_VAR` (macro, line 31)
  - `TMPFS_LIMITS_ROOTFS` (macro, line 32)
  - `TMPFS_LIMITS_VOLATILE_STATE` (macro, line 33)

## src/basic/namespace-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clone_flag_to_namespace_type` (function, line 44) `NamespaceType clone_flag_to_namespace_type(unsigned long clone_flag)`
  - `namespace_type_supported` (function, line 52) `bool namespace_type_supported(NamespaceType type)`
  - `pidref_namespace_open_by_type_internal` (function, line 59) `static int pidref_namespace_open_by_type_internal(const PidRef *pidref, NamespaceType type, bool ...`
  - `pidref_namespace_open_by_type` (function, line 116) `int pidref_namespace_open_by_type(const PidRef *pidref, NamespaceType type)`
  - `namespace_open_by_type` (function, line 120) `int namespace_open_by_type(NamespaceType type)`
  - `pidref_namespace_open` (function, line 133) `int pidref_namespace_open(
                const PidRef *pidref,
                int *ret_pidns_f...`
  - `namespace_open` (function, line 212) `int namespace_open(
                pid_t pid,
                int *ret_pidns_fd,
               ...`
  - `namespace_enter` (function, line 230) `int namespace_enter(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd)`
  - `fd_is_namespace` (function, line 330) `int fd_is_namespace(int fd, NamespaceType type)`
  - `is_our_namespace` (function, line 356) `int is_our_namespace(int fd, NamespaceType type)`
  - `are_our_namespaces` (function, line 375) `int are_our_namespaces(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd)`
  - `namespace_is_init` (function, line 411) `int namespace_is_init(NamespaceType type)`
  - `pidref_in_same_namespace` (function, line 438) `int pidref_in_same_namespace(PidRef *pid1, PidRef *pid2, NamespaceType type)`
  - `in_same_namespace` (function, line 467) `int in_same_namespace(pid_t pid1, pid_t pid2, NamespaceType type)`
  - `namespace_get_leader` (function, line 475) `int namespace_get_leader(PidRef *pidref, NamespaceType type, PidRef *ret)`
  - `detach_mount_namespace` (function, line 518) `int detach_mount_namespace(void)`
  - `detach_mount_namespace_harder` (function, line 535) `int detach_mount_namespace_harder(uid_t target_uid, gid_t target_gid)`
  - `detach_mount_namespace_userns` (function, line 588) `int detach_mount_namespace_userns(int userns_fd)`
  - `parse_userns_uid_range` (function, line 603) `int parse_userns_uid_range(const char *s, uid_t *ret_uid_shift, uid_t *ret_uid_range)`
  - `userns_acquire_empty` (function, line 641) `int userns_acquire_empty(void)`
  - `userns_acquire` (function, line 653) `int userns_acquire(const char *uid_map, const char *gid_map, bool setgroups_deny)`
  - `userns_acquire_self_root` (function, line 690) `int userns_acquire_self_root(void)`
  - `userns_enter_and_pin` (function, line 705) `int userns_enter_and_pin(int userns_fd, PidRef *ret)`
  - `userns_supported` (function, line 760) `bool userns_supported(void)`
  - `userns_get_base_uid` (function, line 764) `int userns_get_base_uid(int userns_fd, uid_t *ret_uid, gid_t *ret_gid)`
  - `process_is_owned_by_uid` (function, line 795) `int process_is_owned_by_uid(const PidRef *pidref, uid_t uid)`
  - `is_idmapping_supported` (function, line 850) `int is_idmapping_supported(const char *path)`
  - `netns_acquire` (function, line 894) `int netns_acquire(void)`
  - `pid_namespace_path` (macro, line 42)

## src/basic/namespace-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `namespace_info` (struct, line 19)
  - `userns_shift_range_valid` (function, line 65) `static inline bool userns_shift_range_valid(uid_t shift, uid_t range)`

## src/basic/nulstr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nulstr_get` (function, line 8) `const char* nulstr_get(const char *nulstr, const char *needle)`
  - `strv_parse_nulstr_full` (function, line 19) `char** strv_parse_nulstr_full(const char *s, size_t l, bool drop_trailing_nuls)`
  - `strv_split_nulstr` (function, line 72) `char** strv_split_nulstr(const char *s)`
  - `strv_make_nulstr` (function, line 87) `int strv_make_nulstr(char * const *l, char **ret, size_t *ret_size)`
  - `STRV_FOREACH` (function, line 103) `STRV_FOREACH(i, l)`
  - `set_make_nulstr` (function, line 133) `int set_make_nulstr(Set *s, char **ret, size_t *ret_size)`

## src/basic/nulstr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `nulstr_contains` (function, line 15) `static inline bool nulstr_contains(const char *nulstr, const char *needle)`
  - `strv_parse_nulstr` (function, line 20) `static inline char** strv_parse_nulstr(const char *s, size_t l)`
  - `strv_from_nulstr` (function, line 24) `static inline int strv_from_nulstr(char ***ret, const char *nulstr)`
  - `NULSTR_FOREACH` (macro, line 7)
  - `NULSTR_FOREACH_PAIR` (macro, line 10)

## src/basic/ordered-set.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ordered_set_ensure_allocated` (function, line 10) `int ordered_set_ensure_allocated(OrderedSet **s, const struct hash_ops *ops)`
  - `ordered_set_ensure_put` (function, line 21) `int ordered_set_ensure_put(OrderedSet **s, const struct hash_ops *ops, void *p)`
  - `ordered_set_consume` (function, line 31) `int ordered_set_consume(OrderedSet *s, void *p)`
  - `ordered_set_put_strdup_full` (function, line 41) `int ordered_set_put_strdup_full(OrderedSet **s, const struct hash_ops *hash_ops, const char *p)`
  - `ordered_set_put_strdupv_full` (function, line 62) `int ordered_set_put_strdupv_full(OrderedSet **s, const struct hash_ops *hash_ops, char **l)`
  - `STRV_FOREACH` (function, line 67) `STRV_FOREACH(i, l)`
  - `ordered_set_put_string_set_full` (function, line 78) `int ordered_set_put_string_set_full(OrderedSet **s, const struct hash_ops *hash_ops, OrderedSet *l)`
  - `ORDERED_SET_FOREACH` (function, line 86) `ORDERED_SET_FOREACH(p, l)`
  - `ordered_set_print` (function, line 97) `void ordered_set_print(FILE *f, const char *field, OrderedSet *s)`

## src/basic/ordered-set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ordered_set_new` (function, line 8) `static inline OrderedSet* ordered_set_new(const struct hash_ops *ops)`
  - `ordered_set_clear` (function, line 16) `static inline void ordered_set_clear(OrderedSet *s)`
  - `ordered_set_free` (function, line 20) `static inline OrderedSet* ordered_set_free(OrderedSet *s)`
  - `ordered_set_contains` (function, line 24) `static inline int ordered_set_contains(OrderedSet *s, const void *p)`
  - `ordered_set_put` (function, line 28) `static inline int ordered_set_put(OrderedSet *s, void *p)`
  - `ordered_set_get` (function, line 32) `static inline void *ordered_set_get(OrderedSet *s, const void *p)`
  - `ordered_set_size` (function, line 36) `static inline unsigned ordered_set_size(OrderedSet *s)`
  - `ordered_set_isempty` (function, line 40) `static inline bool ordered_set_isempty(OrderedSet *s)`
  - `ordered_set_iterate` (function, line 44) `static inline bool ordered_set_iterate(OrderedSet *s, Iterator *i, void **value)`
  - `ordered_set_remove` (function, line 48) `static inline void* ordered_set_remove(OrderedSet *s, void *p)`
  - `ordered_set_first` (function, line 52) `static inline void* ordered_set_first(OrderedSet *s)`
  - `ordered_set_steal_first` (function, line 56) `static inline void* ordered_set_steal_first(OrderedSet *s)`
  - `ordered_set_get_strv` (function, line 60) `static inline char** ordered_set_get_strv(OrderedSet *s)`
  - `ordered_set_reserve` (function, line 64) `static inline int ordered_set_reserve(OrderedSet *s, unsigned entries_add)`
  - `ordered_set_put_strdup` (macro, line 72)
  - `ordered_set_put_strdupv` (macro, line 74)
  - `ordered_set_put_string_set` (macro, line 76)
  - `_ORDERED_SET_FOREACH` (macro, line 79)
  - `ORDERED_SET_FOREACH` (macro, line 82)
  - `_cleanup_ordered_set_free_` (macro, line 86)

## src/basic/origin-id.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `origin_id_initialize` (function, line 18) `static void origin_id_initialize(void)`
  - `origin_id_query` (function, line 22) `static uint64_t origin_id_query(void)`
  - `_DEFINE_ORIGIN_ID_HELPERS` (macro, line 15)
  - `DEFINE_ORIGIN_ID_HELPERS` (macro, line 32)
  - `DEFINE_PRIVATE_ORIGIN_ID_HELPERS` (macro, line 35)

## src/basic/os-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `image_name_is_valid` (function, line 47) `bool image_name_is_valid(const char *s)`
  - `path_extract_image_name` (function, line 64) `int path_extract_image_name(const char *path, char **ret)`
  - `path_is_extension_tree` (function, line 92) `int path_is_extension_tree(ImageClass image_class, const char *path, const char *extension, bool ...`
  - `fd_is_os_tree` (function, line 116) `int fd_is_os_tree(int fd)`
  - `extension_release_strict_xattr_value` (function, line 136) `static int extension_release_strict_xattr_value(int extension_release_fd, const char *extension_r...`
  - `open_os_release_at` (function, line 166) `int open_os_release_at(int rfd, char **ret_path, int *ret_fd)`
  - `FOREACH_STRING` (function, line 176) `FOREACH_STRING(path, "/etc/os-release", "/usr/lib/os-release")`
  - `open_os_release` (function, line 185) `int open_os_release(const char *root, char **ret_path, int *ret_fd)`
  - `open_extension_release_at` (function, line 212) `int open_extension_release_at(
                int rfd,
                ImageClass image_class,
 ...`
  - `FOREACH_DIRENT` (function, line 255) `FOREACH_DIRENT(de, dir, return -errno)`
  - `open_extension_release` (function, line 326) `int open_extension_release(
                const char *root,
                ImageClass image_cl...`
  - `parse_extension_release_atv` (function, line 361) `static int parse_extension_release_atv(
                int rfd,
                ImageClass image...`
  - `parse_extension_release_at_sentinel` (function, line 381) `int parse_extension_release_at_sentinel(
                int rfd,
                ImageClass imag...`
  - `parse_extension_release_sentinel` (function, line 399) `int parse_extension_release_sentinel(
                const char *root,
                ImageClas...`
  - `load_os_release_pairs_with_prefix` (function, line 423) `int load_os_release_pairs_with_prefix(const char *root, const char *prefix, char ***ret)`
  - `STRV_FOREACH_PAIR` (function, line 431) `STRV_FOREACH_PAIR(p, q, os_release_pairs)`
  - `load_extension_release_pairs` (function, line 452) `int load_extension_release_pairs(const char *root, ImageClass image_class, const char *extension,...`
  - `os_release_support_ended` (function, line 464) `int os_release_support_ended(const char *support_end, bool quiet, usec_t *ret_eol)`
  - `os_release_pretty_name` (function, line 506) `const char* os_release_pretty_name(const char *pretty_name, const char *name)`

## src/basic/os-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `path_is_os_tree` (function, line 27) `static inline int path_is_os_tree(const char *path)`
  - `load_os_release_pairs` (function, line 50) `static inline int load_os_release_pairs(const char *root, char ***ret)`
  - `parse_extension_release` (macro, line 38)
  - `parse_os_release` (macro, line 40)
  - `parse_extension_release_at` (macro, line 44)
  - `parse_os_release_at` (macro, line 46)

## src/basic/parse-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table` (struct, line 171)
  - `parse_boolean` (function, line 22) `int parse_boolean(const char *v)`
  - `parse_tristate_full` (function, line 47) `int parse_tristate_full(const char *v, const char *third, int *ret)`
  - `parse_pid` (function, line 65) `int parse_pid(const char *s, pid_t *ret)`
  - `parse_mode` (function, line 89) `int parse_mode(const char *s, mode_t *ret)`
  - `parse_ifindex` (function, line 111) `int parse_ifindex(const char *s)`
  - `parse_mtu` (function, line 125) `int parse_mtu(int family, const char *s, uint32_t *ret)`
  - `parse_size` (function, line 154) `int parse_size(const char *t, uint64_t base, uint64_t *size)`
  - `parse_sector_size` (function, line 282) `int parse_sector_size(const char *t, uint64_t *ret)`
  - `parse_range` (function, line 302) `int parse_range(const char *t, unsigned *lower, unsigned *upper)`
  - `parse_errno` (function, line 339) `int parse_errno(const char *t)`
  - `parse_fd` (function, line 359) `int parse_fd(const char *t)`
  - `parse_user_shell` (function, line 374) `int parse_user_shell(const char *s, char **ret_sh, bool *ret_copy)`
  - `mangle_base` (function, line 397) `static const char *mangle_base(const char *s, unsigned *base)`
  - `safe_atou_full` (function, line 423) `int safe_atou_full(const char *s, unsigned base, unsigned *ret_u)`
  - `safe_atou_bounded` (function, line 474) `int safe_atou_bounded(const char *s, unsigned min, unsigned max, unsigned *ret)`
  - `safe_atoi` (function, line 489) `int safe_atoi(const char *s, int *ret_i)`
  - `safe_atollu_full` (function, line 514) `int safe_atollu_full(const char *s, unsigned base, unsigned long long *ret_llu)`
  - `safe_atolli` (function, line 552) `int safe_atolli(const char *s, long long *ret_lli)`
  - `safe_atou8_full` (function, line 575) `int safe_atou8_full(const char *s, unsigned base, uint8_t *ret)`
  - `safe_atou16_full` (function, line 589) `int safe_atou16_full(const char *s, unsigned base, uint16_t *ret)`
  - `safe_atoi16` (function, line 603) `int safe_atoi16(const char *s, int16_t *ret)`
  - `safe_atod` (function, line 628) `int safe_atod(const char *s, double *ret_d)`
  - `parse_fractional_part_u` (function, line 652) `int parse_fractional_part_u(const char **p, size_t digits, unsigned *res)`
  - `parse_nice` (function, line 687) `int parse_nice(const char *s, int *ret)`
  - `parse_ip_port` (function, line 701) `int parse_ip_port(const char *s, uint16_t *ret)`
  - `parse_ip_port_range` (function, line 717) `int parse_ip_port_range(const char *s, uint16_t *low, uint16_t *high, bool allow_zero)`
  - `parse_oom_score_adjust` (function, line 740) `int parse_oom_score_adjust(const char *s, int *ret)`
  - `store_loadavg_fixed_point` (function, line 757) `int store_loadavg_fixed_point(unsigned long i, unsigned long f, loadavg_t *ret)`
  - `parse_loadavg_fixed_point` (function, line 773) `int parse_loadavg_fixed_point(const char *s, loadavg_t *ret)`
  - `nft_identifier_valid` (function, line 802) `bool nft_identifier_valid(const char *id)`
  - `parse_capability_set` (function, line 814) `int parse_capability_set(const char *s, uint64_t initial, uint64_t *current)`

## src/basic/parse-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `parse_tristate` (function, line 10) `static inline int parse_tristate(const char *v, int *ret)`
  - `safe_atou` (function, line 34) `static inline int safe_atou(const char *s, unsigned *ret_u)`
  - `safe_atou8` (function, line 44) `static inline int safe_atou8(const char *s, uint8_t *ret)`
  - `safe_atou16` (function, line 50) `static inline int safe_atou16(const char *s, uint16_t *ret)`
  - `safe_atoux16` (function, line 54) `static inline int safe_atoux16(const char *s, uint16_t *ret)`
  - `safe_atou32_full` (function, line 60) `static inline int safe_atou32_full(const char *s, unsigned base, uint32_t *ret_u)`
  - `safe_atou32` (function, line 65) `static inline int safe_atou32(const char *s, uint32_t *ret_u)`
  - `safe_atoi32` (function, line 69) `static inline int safe_atoi32(const char *s, int32_t *ret_i)`
  - `safe_atollu` (function, line 76) `static inline int safe_atollu(const char *s, unsigned long long *ret_llu)`
  - `safe_atou64` (function, line 80) `static inline int safe_atou64(const char *s, uint64_t *ret_u)`
  - `safe_atoi64` (function, line 85) `static inline int safe_atoi64(const char *s, int64_t *ret_i)`
  - `safe_atoux64` (function, line 90) `static inline int safe_atoux64(const char *s, uint64_t *ret)`
  - `safe_atolu_full` (function, line 97) `static inline int safe_atolu_full(const char *s, unsigned base, unsigned long *ret_u)`
  - `safe_atoli` (function, line 101) `static inline int safe_atoli(const char *s, long *ret_u)`
  - `safe_atolu_full` (function, line 106) `static inline int safe_atolu_full(const char *s, unsigned base, unsigned long *ret_u)`
  - `safe_atoli` (function, line 110) `static inline int safe_atoli(const char *s, long *ret_u)`
  - `safe_atolu` (function, line 115) `static inline int safe_atolu(const char *s, unsigned long *ret_u)`
  - `safe_atozu` (function, line 121) `static inline int safe_atozu(const char *s, size_t *ret_u)`
  - `safe_atozu` (function, line 126) `static inline int safe_atozu(const char *s, size_t *ret_u)`
  - `SAFE_ATO_REFUSE_PLUS_MINUS` (macro, line 26)
  - `SAFE_ATO_REFUSE_LEADING_ZERO` (macro, line 28)
  - `SAFE_ATO_REFUSE_LEADING_WHITESPACE` (macro, line 29)
  - `SAFE_ATO_ALL_FLAGS` (macro, line 30)
  - `SAFE_ATO_MASK_FLAGS` (macro, line 31)
  - `LOADAVG_PRECISION_BITS` (macro, line 146)
  - `LOADAVG_FIXED_POINT_1_0` (macro, line 147)
  - `LOADAVG_INT_SIDE` (macro, line 148)
  - `LOADAVG_DECIMAL_SIDE` (macro, line 149)

## src/basic/path-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_path` (function, line 20) `bool is_path(const char *p)`
  - `path_split_and_make_absolute` (function, line 27) `int path_split_and_make_absolute(const char *p, char ***ret)`
  - `path_make_absolute` (function, line 46) `char* path_make_absolute(const char *p, const char *prefix)`
  - `safe_getcwd` (function, line 58) `int safe_getcwd(char **ret)`
  - `path_make_absolute_cwd` (function, line 76) `int path_make_absolute_cwd(const char *p, char **ret)`
  - `path_make_relative` (function, line 104) `int path_make_relative(const char *from, const char *to, char **ret)`
  - `path_make_relative_parent` (function, line 195) `int path_make_relative_parent(const char *from_child, const char *to, char **ret)`
  - `path_startswith_strv` (function, line 223) `char* path_startswith_strv(const char *p, char * const *strv)`
  - `STRV_FOREACH` (function, line 226) `STRV_FOREACH(s, strv)`
  - `path_strv_make_absolute_cwd` (function, line 237) `int path_strv_make_absolute_cwd(char **l)`
  - `STRV_FOREACH` (function, line 244) `STRV_FOREACH(s, l)`
  - `path_strv_resolve` (function, line 258) `char** path_strv_resolve(char **l, const char *root)`
  - `STRV_FOREACH` (function, line 270) `STRV_FOREACH(s, l)`
  - `path_strv_resolve_uniq` (function, line 339) `char** path_strv_resolve_uniq(char **l, const char *root)`
  - `skip_leading_slash` (function, line 350) `char* skip_leading_slash(const char *p)`
  - `path_simplify_full` (function, line 354) `char* path_simplify_full(char *path, PathSimplifyFlags flags)`
  - `path_simplify_alloc` (function, line 415) `int path_simplify_alloc(const char *path, char **ret)`
  - `path_startswith_full` (function, line 431) `char* path_startswith_full(const char *original_path, const char *prefix, PathStartWithFlags flags)`
  - `path_compare` (function, line 488) `int path_compare(const char *a, const char *b)`
  - `path_compare_filename` (function, line 541) `int path_compare_filename(const char *a, const char *b)`
  - `path_equal_or_inode_same_full` (function, line 570) `int path_equal_or_inode_same_full(const char *a, const char *b, int flags)`
  - `path_extend_internal` (function, line 582) `char* path_extend_internal(char **x, ...)`
  - `open_and_check_executable` (function, line 656) `int open_and_check_executable(const char *name, const char *root, char **ret_path, int *ret_fd)`
  - `find_executable_full` (function, line 711) `int find_executable_full(
                const char *name,
                const char *root,
   ...`
  - `STRV_FOREACH` (function, line 728) `STRV_FOREACH(element, exec_search_path)`
  - `executable_is_good` (function, line 786) `static int executable_is_good(const char *executable)`
  - `fsck_exists` (function, line 810) `int fsck_exists(void)`
  - `fsck_exists_for_fstype` (function, line 814) `int fsck_exists_for_fstype(const char *fstype)`
  - `skip_slash_or_dot` (function, line 831) `static const char* skip_slash_or_dot(const char *p)`
  - `path_find_first_component` (function, line 844) `int path_find_first_component(const char **p, bool accept_dot_dot, const char **ret)`
  - `skip_slash_or_dot_backward` (function, line 915) `static const char* skip_slash_or_dot_backward(const char *path, const char *q)`
  - `path_find_last_component` (function, line 931) `int path_find_last_component(const char *path, bool accept_dot_dot, const char **next, const char...`
  - `last_path_component` (function, line 1023) `const char* last_path_component(const char *path)`
  - `path_split_prefix_filename` (function, line 1066) `int path_split_prefix_filename(const char *path, char **ret_dir, char **ret_filename)`
  - `filename_part_is_valid` (function, line 1133) `bool filename_part_is_valid(const char *p)`
  - `filename_is_valid` (function, line 1152) `bool filename_is_valid(const char *p)`
  - `path_is_valid_full` (function, line 1163) `bool path_is_valid_full(const char *p, bool accept_dot_dot)`
  - `path_is_normalized` (function, line 1182) `bool path_is_normalized(const char *p)`
  - `file_in_same_dir` (function, line 1195) `int file_in_same_dir(const char *path, const char *filename, char **ret)`
  - `hidden_or_backup_file` (function, line 1226) `bool hidden_or_backup_file(const char *filename)`
  - `is_device_path` (function, line 1276) `bool is_device_path(const char *path)`
  - `valid_device_node_path` (function, line 1291) `bool valid_device_node_path(const char *path)`
  - `valid_device_allow_pattern` (function, line 1305) `bool valid_device_allow_pattern(const char *path)`
  - `dot_or_dot_dot` (function, line 1317) `bool dot_or_dot_dot(const char *path)`
  - `path_implies_directory` (function, line 1330) `bool path_implies_directory(const char *path)`
  - `empty_or_root` (function, line 1344) `bool empty_or_root(const char *path)`
  - `empty_to_root` (function, line 1355) `const char* empty_to_root(const char *path)`
  - `empty_or_root_harder_to_null` (function, line 1359) `int empty_or_root_harder_to_null(const char **path)`
  - `path_strv_contains` (function, line 1380) `bool path_strv_contains(char * const *l, const char *path)`
  - `prefixed_path_strv_contains` (function, line 1390) `bool prefixed_path_strv_contains(char * const *l, const char *path)`
  - `STRV_FOREACH` (function, line 1393) `STRV_FOREACH(i, l)`
  - `path_glob_can_match` (function, line 1408) `int path_glob_can_match(const char *pattern, const char *prefix, char **ret)`
  - `dir_is_split` (function, line 1473) `static bool dir_is_split(const char *a, const char *b)`
  - `default_PATH` (function, line 1484) `const char* default_PATH(void)`

## src/basic/path-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `default_user_PATH` (function, line 19) `static inline const char* default_user_PATH(void)`
  - `path_is_absolute` (function, line 29) `static inline bool path_is_absolute(const char *p)`
  - `path_startswith` (function, line 50) `static inline char* path_startswith(const char *path, const char *prefix)`
  - `path_equal` (function, line 55) `static inline bool path_equal(const char *a, const char *b)`
  - `path_equal_filename` (function, line 60) `static inline bool path_equal_filename(const char *a, const char *b)`
  - `path_equal_or_inode_same` (function, line 65) `static inline bool path_equal_or_inode_same(const char *a, const char *b, int flags)`
  - `path_simplify` (function, line 80) `static inline char* path_simplify(char *path)`
  - `find_executable` (function, line 104) `static inline int find_executable(const char *name, char **ret_filename)`
  - `path_extract_filename` (function, line 138) `static inline int path_extract_filename(const char *path, char **ret)`
  - `path_extract_directory` (function, line 141) `static inline int path_extract_directory(const char *path, char **ret)`
  - `path_is_valid` (function, line 149) `static inline bool path_is_valid(const char *p)`
  - `path_is_safe` (function, line 152) `static inline bool path_is_safe(const char *p)`
  - `filename_or_absolute_path_is_valid` (function, line 156) `static inline bool filename_or_absolute_path_is_valid(const char *p)`
  - `skip_dev_prefix` (function, line 175) `static inline const char* skip_dev_prefix(const char *p)`
  - `PATH_SPLIT_BIN` (macro, line 5)
  - `PATH_SPLIT_BIN_NULSTR` (macro, line 7)
  - `PATH_MERGED_BIN` (macro, line 8)
  - `PATH_MERGED_BIN_NULSTR` (macro, line 10)
  - `DEFAULT_PATH_WITH_FULL_SBIN` (macro, line 11)
  - `DEFAULT_PATH_WITH_LOCAL_SBIN` (macro, line 13)
  - `DEFAULT_PATH_WITHOUT_SBIN` (macro, line 14)
  - `DEFAULT_PATH_COMPAT` (macro, line 15)
  - `path_extend` (macro, line 70)
  - `path_join` (macro, line 71)
  - `PATH_IN_SET` (macro, line 87)
  - `PATH_STARTSWITH_SET` (macro, line 90)
  - `PATH_FOREACH_PREFIX` (macro, line 114)
  - `PATH_FOREACH_PREFIX_MORE` (macro, line 123)

## src/basic/pcapng.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pcapng_option` (struct, line 23)
  - `pcapng_section` (struct, line 38)
  - `pcapng_interface_block` (struct, line 53)
  - `pcapng_enhance_packet_block` (struct, line 78)
  - `pcapng_statistics_block` (struct, line 101)
  - `PCAPNG_BYTE_ORDER_MAGIC` (macro, line 28)
  - `PCAPNG_MAJOR_VERS` (macro, line 30)
  - `PCAPNG_MINOR_VERS` (macro, line 31)
  - `PCAPNG_IFB_INBOUND` (macro, line 89)
  - `PCAPNG_IFB_OUTBOUND` (macro, line 90)

## src/basic/percent-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_parts_value_whole` (function, line 6) `static int parse_parts_value_whole(const char *p, const char *symbol)`
  - `parse_parts_value_with_tenths_place` (function, line 24) `static int parse_parts_value_with_tenths_place(const char *p, const char *symbol)`
  - `parse_parts_value_with_hundredths_place` (function, line 56) `static int parse_parts_value_with_hundredths_place(const char *p, const char *symbol)`
  - `parse_percent_unbounded` (function, line 100) `int parse_percent_unbounded(const char *p)`
  - `parse_percent` (function, line 104) `int parse_percent(const char *p)`
  - `parse_permille_unbounded` (function, line 114) `int parse_permille_unbounded(const char *p)`
  - `parse_permille` (function, line 124) `int parse_permille(const char *p)`
  - `parse_permyriad_unbounded` (function, line 134) `int parse_permyriad_unbounded(const char *p)`
  - `parse_permyriad` (function, line 148) `int parse_permyriad(const char *p)`

## src/basic/percent-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UINT32_SCALE_FROM_PERCENT` (function, line 17) `static inline uint32_t UINT32_SCALE_FROM_PERCENT(int percent)`
  - `UINT32_SCALE_FROM_PERMILLE` (function, line 22) `static inline uint32_t UINT32_SCALE_FROM_PERMILLE(int permille)`
  - `UINT32_SCALE_FROM_PERMYRIAD` (function, line 26) `static inline uint32_t UINT32_SCALE_FROM_PERMYRIAD(int permyriad)`
  - `UINT32_SCALE_TO_PERCENT` (function, line 30) `static inline int UINT32_SCALE_TO_PERCENT(uint32_t scale)`
  - `UINT32_SCALE_TO_PERMILLE` (function, line 40) `static inline int UINT32_SCALE_TO_PERMILLE(uint32_t scale)`
  - `UINT32_SCALE_TO_PERMYRIAD` (function, line 50) `static inline int UINT32_SCALE_TO_PERMYRIAD(uint32_t scale)`
  - `PERMYRIAD_AS_PERCENT_FORMAT_STR` (macro, line 60)
  - `PERMYRIAD_AS_PERCENT_FORMAT_VAL` (macro, line 62)

## src/basic/pidfd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pidfd_check_pidfs` (function, line 20) `int pidfd_check_pidfs(int pid_fd)`
  - `pidfd_get_namespace` (function, line 39) `int pidfd_get_namespace(int fd, unsigned long ns_type_cmd)`
  - `pidfd_get_info` (function, line 73) `int pidfd_get_info(int fd, struct pidfd_info *info)`
  - `pidfd_get_pid_fdinfo` (function, line 94) `static int pidfd_get_pid_fdinfo(int fd, pid_t *ret)`
  - `pidfd_get_pid_ioctl` (function, line 119) `static int pidfd_get_pid_ioctl(int fd, pid_t *ret)`
  - `pidfd_get_pid` (function, line 136) `int pidfd_get_pid(int fd, pid_t *ret)`
  - `pidfd_verify_pid` (function, line 162) `int pidfd_verify_pid(int pidfd, pid_t pid)`
  - `pidfd_get_ppid` (function, line 176) `int pidfd_get_ppid(int fd, pid_t *ret)`
  - `pidfd_get_uid` (function, line 196) `int pidfd_get_uid(int fd, uid_t *ret)`
  - `pidfd_get_cgroupid` (function, line 213) `int pidfd_get_cgroupid(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id_impl` (function, line 230) `int pidfd_get_inode_id_impl(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id` (function, line 265) `int pidfd_get_inode_id(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id_self_cached` (function, line 279) `int pidfd_get_inode_id_self_cached(uint64_t *ret)`

## src/basic/pidfd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/pidref.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pidref_acquire_pidfd_id` (function, line 20) `int pidref_acquire_pidfd_id(PidRef *pidref)`
  - `pidref_equal` (function, line 48) `bool pidref_equal(PidRef *a, PidRef *b)`
  - `pidref_set_pid` (function, line 92) `int pidref_set_pid(PidRef *pidref, pid_t pid)`
  - `pidref_set_pid_and_pidfd_id` (function, line 123) `int pidref_set_pid_and_pidfd_id(
                PidRef *pidref,
                pid_t pid,
     ...`
  - `pidref_set_pidstr` (function, line 150) `int pidref_set_pidstr(PidRef *pidref, const char *pid)`
  - `pidref_set_pidfd` (function, line 163) `int pidref_set_pidfd(PidRef *pidref, int fd)`
  - `pidref_set_pidfd_take` (function, line 190) `int pidref_set_pidfd_take(PidRef *pidref, int fd)`
  - `pidref_set_pidfd_consume` (function, line 211) `int pidref_set_pidfd_consume(PidRef *pidref, int fd)`
  - `pidref_set_parent` (function, line 221) `int pidref_set_parent(PidRef *ret)`
  - `pidref_done` (function, line 253) `void pidref_done(PidRef *pidref)`
  - `pidref_free` (function, line 261) `PidRef* pidref_free(PidRef *pidref)`
  - `pidref_copy` (function, line 270) `int pidref_copy(const PidRef *pidref, PidRef *ret)`
  - `pidref_dup` (function, line 299) `int pidref_dup(const PidRef *pidref, PidRef **ret)`
  - `pidref_new_from_pid` (function, line 320) `int pidref_new_from_pid(pid_t pid, PidRef **ret)`
  - `pidref_kill` (function, line 343) `int pidref_kill(const PidRef *pidref, int sig)`
  - `pidref_kill_and_sigcont` (function, line 360) `int pidref_kill_and_sigcont(const PidRef *pidref, int sig)`
  - `pidref_sigqueue` (function, line 373) `int pidref_sigqueue(const PidRef *pidref, int sig, int value)`
  - `pidref_verify` (function, line 403) `int pidref_verify(const PidRef *pidref)`
  - `pidref_is_self` (function, line 429) `bool pidref_is_self(PidRef *pidref)`
  - `pidref_wait_for_terminate_full` (function, line 454) `int pidref_wait_for_terminate_full(PidRef *pidref, usec_t timeout, siginfo_t *ret_si)`
  - `pidref_is_automatic` (function, line 504) `bool pidref_is_automatic(const PidRef *pidref)`
  - `pidref_hash_func` (function, line 508) `void pidref_hash_func(const PidRef *pidref, struct siphash *state)`
  - `pidref_compare_func` (function, line 512) `int pidref_compare_func(const PidRef *a, const PidRef *b)`

## src/basic/pidref.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PidRef` (struct, line 31)
  - `siphash` (struct, line 134)
  - `pidref_is_set` (function, line 45) `* pidref_is_set(). */
#define PIDREF_AUTOMATIC (const PidRef)`
  - `pidref_is_set` (function, line 51) `static inline bool pidref_is_set(const PidRef *pidref)`
  - `pidref_is_set_or_automatic` (function, line 57) `static inline bool pidref_is_set_or_automatic(const PidRef *pidref)`
  - `pidref_is_remote` (function, line 61) `static inline bool pidref_is_remote(const PidRef *pidref)`
  - `pidref_set_self` (function, line 80) `static inline int pidref_set_self(PidRef *pidref)`
  - `pidref_wait_for_terminate` (function, line 100) `static inline int pidref_wait_for_terminate(PidRef *pidref, siginfo_t *ret_si)`
  - `pidref_done_sigterm_wait` (function, line 103) `static inline void pidref_done_sigterm_wait(PidRef *pidref)`
  - `pidref_done_sigkill_wait` (function, line 112) `static inline void pidref_done_sigkill_wait(PidRef *pidref)`
  - `pidref_done_sigkill_nowait` (function, line 121) `static inline void pidref_done_sigkill_nowait(PidRef *pidref)`
  - `PIDREF_NULL` (macro, line 40)
  - `PIDREF_AUTOMATIC` (macro, line 46)
  - `PIDREF_MAKE_FROM_PID` (macro, line 50)
  - `TAKE_PIDREF` (macro, line 131)

## src/basic/prioq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prioq_item` (struct, line 16)
  - `Prioq` (struct, line 21)
  - `prioq_new` (function, line 26) `Prioq* prioq_new(compare_func_t compare_func)`
  - `prioq_free` (function, line 40) `Prioq* prioq_free(Prioq *q)`
  - `prioq_ensure_allocated` (function, line 53) `int prioq_ensure_allocated(Prioq **q, compare_func_t compare_func)`
  - `swap` (function, line 68) `static void swap(Prioq *q, unsigned j, unsigned k)`
  - `shuffle_up` (function, line 86) `static unsigned shuffle_up(Prioq *q, unsigned idx)`
  - `shuffle_down` (function, line 105) `static unsigned shuffle_down(Prioq *q, unsigned idx)`
  - `prioq_put` (function, line 145) `int prioq_put(Prioq *q, void *data, unsigned *idx)`
  - `_prioq_ensure_put` (function, line 167) `int _prioq_ensure_put(Prioq **q, compare_func_t compare_func, void *data, unsigned *idx)`
  - `remove_item` (function, line 177) `static void remove_item(Prioq *q, struct prioq_item *i)`
  - `find_item` (function, line 213) `static struct prioq_item* find_item(Prioq *q, void *data, unsigned *idx)`
  - `prioq_remove` (function, line 239) `int prioq_remove(Prioq *q, void *data, unsigned *idx)`
  - `prioq_reshuffle` (function, line 253) `void prioq_reshuffle(Prioq *q, void *data, unsigned *idx)`
  - `prioq_peek_by_index` (function, line 269) `void* prioq_peek_by_index(Prioq *q, unsigned idx)`
  - `prioq_pop` (function, line 279) `void* prioq_pop(Prioq *q)`
  - `prioq_size` (function, line 293) `unsigned prioq_size(Prioq *q)`
  - `prioq_isempty` (function, line 301) `bool prioq_isempty(Prioq *q)`

## src/basic/prioq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `prioq_peek` (function, line 27) `static inline void *prioq_peek(Prioq *q)`
  - `PRIOQ_IDX_NULL` (macro, line 7)
  - `prioq_ensure_put` (macro, line 17)
  - `PRIOQ_FOREACH_ITEM` (macro, line 31)

## src/basic/proc-cmdline.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `proc_cmdline_filter_pid1_args` (function, line 17) `int proc_cmdline_filter_pid1_args(char **argv, char ***ret)`
  - `STRV_FOREACH` (function, line 42) `STRV_FOREACH(p, strv_skip(argv, 1))`
  - `FOREACH_ELEMENT` (function, line 72) `FOREACH_ELEMENT(option, options)`
  - `proc_cmdline` (function, line 109) `int proc_cmdline(char **ret)`
  - `proc_cmdline_strv_internal` (function, line 125) `static int proc_cmdline_strv_internal(char ***ret, bool filter_pid1_args)`
  - `proc_cmdline_strv` (function, line 160) `int proc_cmdline_strv(char ***ret)`
  - `mangle_word` (function, line 164) `static char *mangle_word(const char *word, ProcCmdlineFlags flags)`
  - `proc_cmdline_parse_strv` (function, line 184) `static int proc_cmdline_parse_strv(char **args, proc_cmdline_parse_t parse_item, void *data, Proc...`
  - `STRV_FOREACH` (function, line 189) `STRV_FOREACH(word, args)`
  - `proc_cmdline_parse` (function, line 208) `int proc_cmdline_parse(proc_cmdline_parse_t parse_item, void *data, ProcCmdlineFlags flags)`
  - `relaxed_equal_char` (function, line 225) `static bool relaxed_equal_char(char a, char b)`
  - `proc_cmdline_key_startswith` (function, line 231) `char* proc_cmdline_key_startswith(const char *s, const char *prefix)`
  - `proc_cmdline_key_streq` (function, line 244) `bool proc_cmdline_key_streq(const char *x, const char *y)`
  - `cmdline_get_key` (function, line 257) `static int cmdline_get_key(char **args, const char *key, ProcCmdlineFlags flags, char **ret_value)`
  - `STRV_FOREACH` (function, line 264) `STRV_FOREACH(p, args)`
  - `proc_cmdline_get_key` (function, line 302) `int proc_cmdline_get_key(const char *key, ProcCmdlineFlags flags, char **ret_value)`
  - `proc_cmdline_get_bool` (function, line 335) `int proc_cmdline_get_bool(const char *key, ProcCmdlineFlags flags, bool *ret)`
  - `cmdline_get_key_ap` (function, line 360) `static int cmdline_get_key_ap(ProcCmdlineFlags flags, char* const* args, va_list ap)`
  - `STRV_FOREACH` (function, line 373) `STRV_FOREACH(p, args)`
  - `proc_cmdline_get_key_many_internal` (function, line 394) `int proc_cmdline_get_key_many_internal(ProcCmdlineFlags flags, ...)`
  - `proc_cmdline_value_missing` (function, line 416) `bool proc_cmdline_value_missing(const char *key, const char *value)`
  - `mangle_word` (macro, line 182)

## src/basic/proc-cmdline.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `proc_cmdline_get_key_many` (macro, line 26)

## src/basic/process-util.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_process_state` (function, line 62) `static int get_process_state(pid_t pid)`
  - `pid_get_comm` (function, line 94) `int pid_get_comm(pid_t pid, char **ret)`
  - `pidref_get_comm` (function, line 132) `int pidref_get_comm(const PidRef *pid, char **ret)`
  - `pid_get_cmdline_nulstr` (function, line 155) `static int pid_get_cmdline_nulstr(
                pid_t pid,
                size_t max_size,
  ...`
  - `pid_get_cmdline` (function, line 216) `int pid_get_cmdline(pid_t pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret)`
  - `pidref_get_cmdline` (function, line 281) `int pidref_get_cmdline(const PidRef *pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret)`
  - `pid_get_cmdline_strv` (function, line 304) `int pid_get_cmdline_strv(pid_t pid, ProcessCmdlineFlags flags, char ***ret)`
  - `pidref_get_cmdline_strv` (function, line 326) `int pidref_get_cmdline_strv(const PidRef *pid, ProcessCmdlineFlags flags, char ***ret)`
  - `pid_is_kernel_thread` (function, line 350) `int pid_is_kernel_thread(pid_t pid)`
  - `pidref_is_kernel_thread` (function, line 405) `int pidref_is_kernel_thread(const PidRef *pid)`
  - `get_process_link_contents` (function, line 425) `static int get_process_link_contents(pid_t pid, const char *proc_file, char **ret)`
  - `get_process_exe` (function, line 437) `int get_process_exe(pid_t pid, char **ret)`
  - `pid_get_uid` (function, line 456) `int pid_get_uid(pid_t pid, uid_t *ret)`
  - `pidref_get_uid` (function, line 477) `int pidref_get_uid(const PidRef *pid, uid_t *ret)`
  - `get_process_gid` (function, line 506) `int get_process_gid(pid_t pid, gid_t *ret)`
  - `get_process_cwd` (function, line 527) `int get_process_cwd(pid_t pid, char **ret)`
  - `get_process_root` (function, line 536) `int get_process_root(pid_t pid, char **ret)`
  - `get_process_environ` (function, line 543) `int get_process_environ(pid_t pid, char **ret)`
  - `pid_get_ppid` (function, line 588) `int pid_get_ppid(pid_t pid, pid_t *ret)`
  - `pidref_get_ppid` (function, line 643) `int pidref_get_ppid(const PidRef *pidref, pid_t *ret)`
  - `pidref_get_ppid_as_pidref` (function, line 672) `int pidref_get_ppid_as_pidref(const PidRef *pidref, PidRef *ret)`
  - `pid_get_start_time` (function, line 710) `int pid_get_start_time(pid_t pid, usec_t *ret)`
  - `pidref_get_start_time` (function, line 764) `int pidref_get_start_time(const PidRef *pid, usec_t *ret)`
  - `get_process_umask` (function, line 788) `int get_process_umask(pid_t pid, mode_t *ret)`
  - `kill_and_sigcont` (function, line 861) `int kill_and_sigcont(pid_t pid, int sig)`
  - `getenv_for_pid` (function, line 874) `int getenv_for_pid(pid_t pid, const char *field, char **ret)`
  - `pidref_is_my_child` (function, line 922) `int pidref_is_my_child(PidRef *pid)`
  - `pid_is_my_child` (function, line 944) `int pid_is_my_child(pid_t pid)`
  - `pidref_is_unwaited` (function, line 952) `int pidref_is_unwaited(PidRef *pid)`
  - `pid_is_unwaited` (function, line 975) `int pid_is_unwaited(pid_t pid)`
  - `pid_is_alive` (function, line 983) `int pid_is_alive(pid_t pid)`
  - `pidref_is_alive` (function, line 1006) `int pidref_is_alive(const PidRef *pidref)`
  - `pidref_from_same_root_fs` (function, line 1030) `int pidref_from_same_root_fs(PidRef *a, PidRef *b)`
  - `is_main_thread` (function, line 1079) `bool is_main_thread(void)`
  - `personality_from_string` (function, line 1088) `unsigned long personality_from_string(const char *s)`
  - `personality_to_string` (function, line 1112) `const char* personality_to_string(unsigned long p)`
  - `safe_personality` (function, line 1128) `int safe_personality(unsigned long p)`
  - `opinionated_personality` (function, line 1150) `int opinionated_personality(unsigned long *ret)`
  - `valgrind_summary_hack` (function, line 1169) `void valgrind_summary_hack(void)`
  - `pid_compare_func` (function, line 1191) `int pid_compare_func(const pid_t *a, const pid_t *b)`
  - `nice_is_valid` (function, line 1196) `bool nice_is_valid(int n)`
  - `sched_policy_is_valid` (function, line 1200) `bool sched_policy_is_valid(int policy)`
  - `sched_policy_supported` (function, line 1204) `bool sched_policy_supported(int policy)`
  - `sched_get_priority_min_safe` (function, line 1210) `int sched_get_priority_min_safe(int policy)`
  - `sched_get_priority_max_safe` (function, line 1220) `int sched_get_priority_max_safe(int policy)`
  - `reset_cached_pid` (function, line 1242) `void reset_cached_pid(void)`
  - `getpid_cached` (function, line 1247) `pid_t getpid_cached(void)`
  - `must_be_root` (function, line 1301) `int must_be_root(void)`
  - `clone_with_nested_stack` (function, line 1309) `pid_t clone_with_nested_stack(int (*fn)(void *), int flags, void *userdata)`
  - `fork_flags_to_signal` (function, line 1348) `static int fork_flags_to_signal(ForkFlags flags)`
  - `pidref_safe_fork_full` (function, line 1354) `int pidref_safe_fork_full(
                const char *name,
                const int stdio_fds[...`
  - `namespace_fork_full` (function, line 1723) `int namespace_fork_full(
                const char *outer_name,
                const char *inne...`
  - `oom_score_adjust_is_valid` (function, line 1839) `bool oom_score_adjust_is_valid(int oa)`
  - `set_oom_score_adjust` (function, line 1843) `int set_oom_score_adjust(int value)`
  - `get_oom_score_adjust` (function, line 1855) `int get_oom_score_adjust(int *ret)`
  - `rlimit_to_nice` (function, line 1878) `static int rlimit_to_nice(rlim_t limit)`
  - `setpriority_closest` (function, line 1888) `int setpriority_closest(int priority)`
  - `freeze` (function, line 1929) `_noreturn_ void freeze(void)`
  - `get_process_threads` (function, line 1951) `int get_process_threads(pid_t pid)`
  - `is_reaper_process` (function, line 1973) `int is_reaper_process(void)`
  - `make_reaper_process` (function, line 1988) `int make_reaper_process(bool b)`
  - `posix_spawn_wrapper` (function, line 2008) `int posix_spawn_wrapper(
                const char *path,
                char * const *argv,
  ...`
  - `proc_dir_open` (function, line 2121) `int proc_dir_open(DIR **ret)`
  - `proc_dir_read` (function, line 2134) `int proc_dir_read(DIR *d, pid_t *ret)`
  - `proc_dir_read_pidref` (function, line 2161) `int proc_dir_read_pidref(DIR *d, PidRef *ret)`
  - `safe_mlockall` (function, line 2189) `int safe_mlockall(int flags)`
  - `report_errno_and_exit` (function, line 2231) `_noreturn_ void report_errno_and_exit(int errno_fd, int error)`
  - `read_errno` (function, line 2246) `int read_errno(int errno_fd)`
  - `COMM_MAX_LEN` (macro, line 61)
  - `ENVIRONMENT_BLOCK_MAX` (macro, line 541)
  - `CACHED_PID_UNSET` (macro, line 1237)
  - `CACHED_PID_BUSY` (macro, line 1239)

## src/basic/process-util.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `procfs_file_get_field` (function, line 25) `static inline int procfs_file_get_field(pid_t pid, const char *name, const char *key, char **ret)`
  - `SIGINFO_CODE_IS_DEAD` (function, line 56) `static inline bool SIGINFO_CODE_IS_DEAD(int code)`
  - `PTR_TO_PID` (function, line 108) `static inline pid_t PTR_TO_PID(const void *p)`
  - `PID_TO_PTR` (function, line 112) `static inline void* PID_TO_PTR(pid_t pid)`
  - `pid_is_valid` (function, line 129) `static inline bool pid_is_valid(pid_t p)`
  - `pid_is_automatic` (function, line 133) `static inline bool pid_is_automatic(pid_t p)`
  - `pidref_safe_fork` (function, line 184) `static inline int pidref_safe_fork(const char *name, ForkFlags flags, PidRef *ret)`
  - `namespace_fork` (function, line 201) `static inline int namespace_fork(
                const char *outer_name,
                const c...`
  - `procfs_file_alloca` (macro, line 10)
  - `PERSONALITY_INVALID` (macro, line 92)
  - `OPINIONATED_PERSONALITY_MASK` (macro, line 98)
  - `PID_AUTOMATIC` (macro, line 127)
  - `PID_T_MAX` (macro, line 223)
  - `TASKS_MAX` (macro, line 230)

## src/basic/procfs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `procfs_get_pid_max` (function, line 15) `int procfs_get_pid_max(uint64_t *ret)`
  - `procfs_get_threads_max` (function, line 28) `int procfs_get_threads_max(uint64_t *ret)`
  - `procfs_tasks_set_limit` (function, line 41) `int procfs_tasks_set_limit(uint64_t limit)`
  - `procfs_tasks_get_current` (function, line 90) `int procfs_tasks_get_current(uint64_t *ret)`
  - `calc_gcd64` (function, line 115) `static uint64_t calc_gcd64(uint64_t a, uint64_t b)`
  - `procfs_cpu_get_usage` (function, line 129) `int procfs_cpu_get_usage(nsec_t *ret)`
  - `convert_meminfo_value_to_uint64_bytes` (function, line 177) `int convert_meminfo_value_to_uint64_bytes(const char *s, uint64_t *ret)`
  - `procfs_memory_get` (function, line 208) `int procfs_memory_get(uint64_t *ret_total, uint64_t *ret_used)`

## src/basic/procfs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `procfs_memory_get_used` (function, line 15) `static inline int procfs_memory_get_used(uint64_t *ret)`

## src/basic/psi-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `read_resource_pressure` (function, line 15) `int read_resource_pressure(const char *path, PressureType type, ResourcePressure *ret)`
  - `is_pressure_supported` (function, line 106) `int is_pressure_supported(void)`
  - `FOREACH_STRING` (function, line 116) `FOREACH_STRING(p, "/proc/pressure/cpu", "/proc/pressure/io", "/proc/pressure/memory")`

## src/basic/psi-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResourcePressure` (struct, line 13)
  - `MEMORY_PRESSURE_DEFAULT_TYPE` (macro, line 31)
  - `MEMORY_PRESSURE_DEFAULT_THRESHOLD_USEC` (macro, line 32)
  - `MEMORY_PRESSURE_DEFAULT_WINDOW_USEC` (macro, line 33)

## src/basic/pthread-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pthread_mutex_lock_assert` (function, line 7) `static inline pthread_mutex_t* pthread_mutex_lock_assert(pthread_mutex_t *mutex)`
  - `pthread_mutex_unlock_assertp` (function, line 12) `static inline void pthread_mutex_unlock_assertp(pthread_mutex_t **mutexp)`

## src/basic/random-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `random_bytes` (function, line 69) `void random_bytes(void *p, size_t n)`
  - `crypto_random_bytes` (function, line 98) `int crypto_random_bytes(void *p, size_t n)`
  - `crypto_random_bytes_allocate_iovec` (function, line 122) `int crypto_random_bytes_allocate_iovec(size_t n, struct iovec *ret)`
  - `random_pool_size` (function, line 140) `size_t random_pool_size(void)`
  - `random_write_entropy` (function, line 163) `int random_write_entropy(int fd, const void *seed, size_t size, bool credit)`
  - `random_u64_range` (function, line 207) `uint64_t random_u64_range(uint64_t m)`

## src/basic/random-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `random_u64` (function, line 9) `static inline uint64_t random_u64(void)`
  - `random_u32` (function, line 15) `static inline uint32_t random_u32(void)`
  - `RANDOM_POOL_SIZE_MIN` (macro, line 23)
  - `RANDOM_POOL_SIZE_MAX` (macro, line 24)
  - `RANDOM_EFI_SEED_SIZE` (macro, line 25)

## src/basic/ratelimit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ratelimit_below` (function, line 8) `bool ratelimit_below(RateLimit *rl)`
  - `ratelimit_num_dropped` (function, line 32) `unsigned ratelimit_num_dropped(const RateLimit *rl)`
  - `ratelimit_end` (function, line 41) `usec_t ratelimit_end(const RateLimit *rl)`
  - `ratelimit_left` (function, line 50) `usec_t ratelimit_left(const RateLimit *rl)`

## src/basic/ratelimit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RateLimit` (struct, line 6)
  - `ratelimit_reset` (function, line 14) `static inline void ratelimit_reset(RateLimit *rl)`
  - `ratelimit_configured` (function, line 18) `static inline bool ratelimit_configured(const RateLimit *rl)`
  - `RATELIMIT_OFF` (macro, line 12)

## src/basic/raw-clone.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/basic/raw-clone.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/recurse-dir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sort_func` (function, line 17) `static int sort_func(struct dirent * const *a, struct dirent * const *b)`
  - `ignore_dirent` (function, line 21) `static bool ignore_dirent(const struct dirent *de, RecurseDirFlags flags)`
  - `readdir_all` (function, line 31) `int readdir_all(int dir_fd, RecurseDirFlags flags, DirectoryEntries **ret)`
  - `FOREACH_DIRENT_IN_BUFFER` (function, line 82) `FOREACH_DIRENT_IN_BUFFER(entry, de->buffer, de->buffer_size)`
  - `FOREACH_DIRENT_IN_BUFFER` (function, line 112) `FOREACH_DIRENT_IN_BUFFER(entry, de->buffer, de->buffer_size)`
  - `readdir_all_at` (function, line 133) `int readdir_all_at(int fd, const char *path, RecurseDirFlags flags, DirectoryEntries **ret)`
  - `recurse_dir` (function, line 145) `int recurse_dir(
                int dir_fd,
                const char *path,
                un...`
  - `FOREACH_ARRAY` (function, line 193) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `recurse_dir_at` (function, line 500) `int recurse_dir_at(
                int atfd,
                const char *path,
                u...`
  - `DEFAULT_RECURSION_MAX` (macro, line 15)

## src/basic/recurse-dir.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DirectoryEntries` (struct, line 20)
  - `RECURSE_DIR_CONTINUE` (macro, line 52)
  - `RECURSE_DIR_LEAVE_DIRECTORY` (macro, line 54)
  - `RECURSE_DIR_SKIP_ENTRY` (macro, line 55)
  - `RECURSE_DIR_UNLINK` (macro, line 56)
  - `RECURSE_DIR_UNLINK_GRACEFUL` (macro, line 57)

## src/basic/replace-var.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_variable` (function, line 11) `static int get_variable(const char *b, char **r)`
  - `replace_var` (function, line 33) `char* replace_var(const char *text, char *(*lookup)(const char *variable, void *userdata), void *...`

## src/basic/replace-var.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/rlimit-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `setrlimit_closest` (function, line 16) `int setrlimit_closest(int resource, const struct rlimit *rlim)`
  - `setrlimit_closest_all` (function, line 52) `int setrlimit_closest_all(const struct rlimit *const *rlim, int *which_failed)`
  - `rlimit_parse_u64` (function, line 78) `static int rlimit_parse_u64(const char *val, rlim_t *ret)`
  - `rlimit_parse_size` (function, line 103) `static int rlimit_parse_size(const char *val, rlim_t *ret)`
  - `rlimit_parse_sec` (function, line 125) `static int rlimit_parse_sec(const char *val, rlim_t *ret)`
  - `rlimit_parse_usec` (function, line 149) `static int rlimit_parse_usec(const char *val, rlim_t *ret)`
  - `rlimit_parse_nice` (function, line 168) `static int rlimit_parse_nice(const char *val, rlim_t *ret)`
  - `rlimit_parse_one` (function, line 237) `int rlimit_parse_one(int resource, const char *val, rlim_t *ret)`
  - `rlimit_parse` (function, line 249) `int rlimit_parse(int resource, const char *val, struct rlimit *ret)`
  - `rlimit_format` (function, line 290) `int rlimit_format(const struct rlimit *rl, char **ret)`
  - `rlimits_list` (function, line 334) `void rlimits_list(const char *prefix)`
  - `rlimit_from_string_harder` (function, line 339) `int rlimit_from_string_harder(const char *s)`
  - `rlimit_free_all` (function, line 355) `void rlimit_free_all(struct rlimit **rl)`
  - `rlimit_copy_all` (function, line 359) `int rlimit_copy_all(struct rlimit* target[static _RLIMIT_MAX], struct rlimit* const source[static...`
  - `rlimit_nofile_bump` (function, line 380) `int rlimit_nofile_bump(int limit)`
  - `rlimit_nofile_safe` (function, line 401) `int rlimit_nofile_safe(void)`
  - `pid_getrlimit` (function, line 424) `int pid_getrlimit(pid_t pid, int resource, struct rlimit *ret)`
  - `STRV_FOREACH` (function, line 474) `STRV_FOREACH(i, strv_skip(l, 1))`

## src/basic/rlimit-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_RLIMIT_MAX` (macro, line 7)
  - `RLIMIT_MAKE_CONST` (macro, line 24)

## src/basic/runtime-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/basic/runtime-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `runtime_scope_to_socket_mode` (function, line 16) `static inline mode_t runtime_scope_to_socket_mode(RuntimeScope scope)`

## src/basic/set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `set_free` (function, line 11) `static inline Set* set_free(Set *s)`
  - `set_get` (function, line 23) `static inline void *set_get(const Set *s, const void *key)`
  - `set_contains` (function, line 27) `static inline bool set_contains(const Set *s, const void *key)`
  - `set_remove` (function, line 31) `static inline void *set_remove(Set *s, const void *key)`
  - `set_reserve` (function, line 41) `static inline int set_reserve(Set *h, unsigned entries_add)`
  - `set_move` (function, line 45) `static inline int set_move(Set *s, Set *other)`
  - `set_move_one` (function, line 49) `static inline int set_move_one(Set *s, Set *other, const void *key)`
  - `set_size` (function, line 53) `static inline unsigned set_size(const Set *s)`
  - `set_isempty` (function, line 57) `static inline bool set_isempty(const Set *s)`
  - `set_buckets` (function, line 61) `static inline unsigned set_buckets(const Set *s)`
  - `set_iterate` (function, line 65) `static inline bool set_iterate(const Set *s, Iterator *i, void **value)`
  - `set_clear` (function, line 69) `static inline void set_clear(Set *s)`
  - `set_steal_first` (function, line 73) `static inline void *set_steal_first(Set *s)`
  - `set_first` (function, line 80) `static inline void *set_first(const Set *s)`
  - `set_get_strv` (function, line 86) `static inline char **set_get_strv(Set *s)`
  - `set_free_and_replace` (macro, line 6)
  - `set_copy` (macro, line 15)
  - `set_put_strdup_full` (macro, line 100)
  - `set_put_strndup` (macro, line 101)
  - `set_put_strdup` (macro, line 102)
  - `set_put_strdupv` (macro, line 105)
  - `_SET_FOREACH` (macro, line 108)
  - `SET_FOREACH` (macro, line 111)
  - `SET_FOREACH_MOVE` (macro, line 113)
  - `_cleanup_set_free_` (macro, line 118)

## src/basic/sha256.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sha256_fd` (function, line 9) `int sha256_fd(int fd, uint64_t max_size, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `parse_sha256` (function, line 35) `int parse_sha256(const char *s, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `sha256_is_valid` (function, line 52) `bool sha256_is_valid(const char *s)`

## src/basic/sha256.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/sigbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sigbus_push` (function, line 22) `static void sigbus_push(void *addr)`
  - `FOREACH_ELEMENT` (function, line 27) `FOREACH_ELEMENT(u, sigbus_queue)`
  - `sigbus_pop` (function, line 55) `int sigbus_pop(void **ret)`
  - `sigbus_handler` (function, line 91) `static void sigbus_handler(int sn, siginfo_t *si, void *data)`
  - `sigbus_install` (function, line 117) `void sigbus_install(void)`
  - `sigbus_reset` (function, line 135) `void sigbus_reset(void)`
  - `SIGBUS_QUEUE_MAX` (macro, line 9)

## src/basic/sigbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/signal-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reset_all_signal_handlers` (function, line 13) `int reset_all_signal_handlers(void)`
  - `reset_signal_mask` (function, line 32) `int reset_signal_mask(void)`
  - `sigaction_many_internal` (function, line 41) `int sigaction_many_internal(const struct sigaction *sa, ...)`
  - `sigset_add_many_ap` (function, line 61) `static int sigset_add_many_ap(sigset_t *ss, va_list ap)`
  - `sigset_add_many_internal` (function, line 80) `int sigset_add_many_internal(sigset_t *ss, ...)`
  - `sigprocmask_many_internal` (function, line 91) `int sigprocmask_many_internal(int how, sigset_t *ret_old_mask, ...)`
  - `signal_to_string` (function, line 147) `const char* signal_to_string(int signo)`
  - `signal_from_string` (function, line 163) `int signal_from_string(const char *s)`
  - `nop_signal_handler` (function, line 225) `void nop_signal_handler(int sig)`
  - `signal_is_blocked` (function, line 229) `int signal_is_blocked(int sig)`
  - `autoreaping_enabled` (function, line 240) `int autoreaping_enabled(void)`
  - `pop_pending_signal_internal` (function, line 249) `int pop_pending_signal_internal(int sig, ...)`
  - `propagate_signal` (function, line 284) `void propagate_signal(int sig, siginfo_t *siginfo)`
  - `parse_signo` (function, line 316) `int parse_signo(const char *s, int *ret)`
  - `sigterm_process_group_handler` (function, line 332) `void sigterm_process_group_handler(int signal, siginfo_t *info, void *ucontext)`

## src/basic/signal-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `block_signals_reset` (function, line 37) `static inline void block_signals_reset(sigset_t **ss)`
  - `SIGNAL_VALID` (function, line 54) `static inline bool SIGNAL_VALID(int signo)`
  - `signal_to_string_with_check` (function, line 58) `static inline const char* signal_to_string_with_check(int n)`
  - `si_code_from_process` (function, line 80) `static inline bool si_code_from_process(int si_code)`
  - `ignore_signals` (macro, line 12)
  - `default_signals` (macro, line 18)
  - `sigaction_many` (macro, line 24)
  - `sigset_add_many` (macro, line 29)
  - `sigprocmask_many` (macro, line 32)
  - `BLOCK_SIGNALS` (macro, line 46)
  - `SIGNO_INVALID` (macro, line 52)
  - `pop_pending_signal` (macro, line 71)

## src/basic/siphash24.c
- Layer: utility
- Doc: SPDX-License-Identifier: CC0-1.0
- Language: c
- Symbols:
  - `rotate_left` (function, line 27) `static uint64_t rotate_left(uint64_t x, uint8_t b)`
  - `sipround` (function, line 33) `static void sipround(struct siphash *state)`
  - `siphash24_init` (function, line 52) `void siphash24_init(struct siphash *state, const uint8_t k[static 16])`
  - `siphash24_compress` (function, line 72) `void siphash24_compress(const void *_in, size_t inlen, struct siphash *state)`
  - `siphash24_compress_string` (function, line 154) `void siphash24_compress_string(const char *in, struct siphash *state)`
  - `siphash24_finalize` (function, line 158) `uint64_t siphash24_finalize(struct siphash *state)`
  - `siphash24` (function, line 194) `uint64_t siphash24(const void *in, size_t inlen, const uint8_t k[static 16])`
  - `siphash24_string` (function, line 206) `uint64_t siphash24_string(const char *s, const uint8_t k[static 16])`

## src/basic/siphash24.h
- Layer: utility
- Doc: SPDX-License-Identifier: CC0-1.0
- Language: h
- Symbols:
  - `siphash` (struct, line 7)
  - `siphash24_compress` (function, line 20) `siphash24_compress(&(in), sizeof(typeof(in)), (state))

static inline void siphash24_compress_boo...`
  - `siphash24_compress_usec_t` (function, line 25) `static inline void siphash24_compress_usec_t(usec_t in, struct siphash *state)`
  - `siphash24_compress_safe` (function, line 30) `static inline void siphash24_compress_safe(const void *in, size_t inlen, struct siphash *state)`
  - `siphash24_compress_byte` (macro, line 18)
  - `siphash24_compress_typesafe` (macro, line 19)

## src/basic/socket-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_address_verify` (function, line 53) `int socket_address_verify(const SocketAddress *a, bool strict)`
  - `socket_address_print` (function, line 143) `int socket_address_print(const SocketAddress *a, char **ret)`
  - `socket_address_can_accept` (function, line 173) `bool socket_address_can_accept(const SocketAddress *a)`
  - `socket_address_equal` (function, line 180) `bool socket_address_equal(const SocketAddress *a, const SocketAddress *b)`
  - `socket_address_get_path` (function, line 262) `const char* socket_address_get_path(const SocketAddress *a)`
  - `socket_ipv6_is_supported` (function, line 278) `bool socket_ipv6_is_supported(void)`
  - `socket_ipv6_is_enabled` (function, line 298) `bool socket_ipv6_is_enabled(void)`
  - `socket_address_matches_fd` (function, line 323) `bool socket_address_matches_fd(const SocketAddress *a, int fd)`
  - `sockaddr_port` (function, line 356) `int sockaddr_port(const struct sockaddr *_sa, unsigned *ret_port)`
  - `sockaddr_in_addr` (function, line 382) `const union in_addr_union *sockaddr_in_addr(const struct sockaddr *_sa)`
  - `sockaddr_set_in_addr` (function, line 401) `int sockaddr_set_in_addr(
                union sockaddr_union *u,
                int family,
  ...`
  - `sockaddr_pretty` (function, line 436) `int sockaddr_pretty(
                const struct sockaddr *_sa,
                socklen_t salen,...`
  - `getpeername_pretty` (function, line 574) `int getpeername_pretty(int fd, bool include_port, char **ret)`
  - `getsockname_pretty` (function, line 607) `int getsockname_pretty(int fd, char **ret)`
  - `socknameinfo_pretty` (function, line 625) `int socknameinfo_pretty(const struct sockaddr *sa, socklen_t salen, char **ret)`
  - `sockaddr_equal` (function, line 671) `bool sockaddr_equal(const union sockaddr_union *a, const union sockaddr_union *b)`
  - `fd_set_sndbuf` (function, line 690) `int fd_set_sndbuf(int fd, size_t n, bool increase)`
  - `fd_set_rcvbuf` (function, line 721) `int fd_set_rcvbuf(int fd, size_t n, bool increase)`
  - `ifname_valid_char` (function, line 761) `bool ifname_valid_char(char a)`
  - `ifname_valid_full` (function, line 777) `bool ifname_valid_full(const char *p, IfnameValidFlags flags)`
  - `address_label_valid` (function, line 824) `bool address_label_valid(const char *p)`
  - `getpeercred` (function, line 844) `int getpeercred(int fd, struct ucred *ucred)`
  - `getpeersec` (function, line 868) `int getpeersec(int fd, char **ret)`
  - `getpeergroups` (function, line 899) `int getpeergroups(int fd, gid_t **ret)`
  - `getpeerpidfd` (function, line 935) `int getpeerpidfd(int fd)`
  - `getpeerpidref` (function, line 950) `int getpeerpidref(int fd, PidRef *ret)`
  - `send_one_fd_iov_sa` (function, line 972) `ssize_t send_one_fd_iov_sa(
                int transport_fd,
                int fd,
           ...`
  - `send_one_fd_sa` (function, line 1016) `int send_one_fd_sa(
                int transport_fd,
                int fd,
                con...`
  - `receive_one_fd_iov` (function, line 1027) `ssize_t receive_one_fd_iov(
                int transport_fd,
                struct iovec *iov, ...`
  - `receive_one_fd` (function, line 1075) `int receive_one_fd(int transport_fd, int flags)`
  - `next_datagram_size_fd` (function, line 1089) `ssize_t next_datagram_size_fd(int fd)`
  - `flush_accept` (function, line 1127) `int flush_accept(int fd)`
  - `flush_mqueue` (function, line 1174) `ssize_t flush_mqueue(int fd)`
  - `cmsg_find` (function, line 1220) `struct cmsghdr* cmsg_find(struct msghdr *mh, int level, int type, socklen_t length)`
  - `cmsg_find_and_copy_data` (function, line 1234) `void* cmsg_find_and_copy_data(struct msghdr *mh, int level, int type, void *buf, size_t buf_len)`
  - `sockaddr_ll_len` (function, line 1252) `size_t sockaddr_ll_len(const struct sockaddr_ll *sa)`
  - `sockaddr_un_len` (function, line 1269) `size_t sockaddr_un_len(const struct sockaddr_un *sa)`
  - `sockaddr_len` (function, line 1280) `size_t sockaddr_len(const union sockaddr_union *sa)`
  - `socket_ioctl_fd` (function, line 1299) `int socket_ioctl_fd(void)`
  - `sockaddr_un_unlink` (function, line 1316) `int sockaddr_un_unlink(const struct sockaddr_un *sa)`
  - `sockaddr_un_set_path` (function, line 1340) `int sockaddr_un_set_path(struct sockaddr_un *ret, const char *path)`
  - `getsockopt_int` (function, line 1385) `int getsockopt_int(int fd, int level, int optname, int *ret)`
  - `socket_bind_to_ifname` (function, line 1401) `int socket_bind_to_ifname(int fd, const char *ifname)`
  - `socket_bind_to_ifindex` (function, line 1409) `int socket_bind_to_ifindex(int fd, int ifindex)`
  - `socket_autobind` (function, line 1419) `int socket_autobind(int fd, char **ret_name)`
  - `recvmsg_safe` (function, line 1449) `ssize_t recvmsg_safe(int sockfd, struct msghdr *msg, int flags)`
  - `socket_get_family` (function, line 1473) `int socket_get_family(int fd)`
  - `socket_set_recvpktinfo` (function, line 1486) `int socket_set_recvpktinfo(int fd, int af, bool b)`
  - `socket_set_unicast_if` (function, line 1513) `int socket_set_unicast_if(int fd, int af, int ifi)`
  - `socket_set_option` (function, line 1535) `int socket_set_option(int fd, int af, int opt_ipv4, int opt_ipv6, int val)`
  - `socket_get_mtu` (function, line 1555) `int socket_get_mtu(int fd, int af, size_t *ret)`
  - `connect_unix_path_simple` (function, line 1587) `static int connect_unix_path_simple(int fd, const char *path)`
  - `connect_unix_inode` (function, line 1604) `static int connect_unix_inode(int fd, int inode_fd)`
  - `connect_unix_path` (function, line 1611) `int connect_unix_path(int fd, int dir_fd, const char *path)`
  - `socket_address_parse_unix` (function, line 1643) `int socket_address_parse_unix(SocketAddress *ret_address, const char *s)`
  - `socket_address_equal_unix` (function, line 1665) `int socket_address_equal_unix(const char *a, const char *b)`
  - `vsock_parse_port` (function, line 1683) `int vsock_parse_port(const char *s, unsigned *ret)`
  - `vsock_parse_cid` (function, line 1706) `int vsock_parse_cid(const char *s, unsigned *ret)`
  - `socket_address_parse_vsock` (function, line 1727) `int socket_address_parse_vsock(SocketAddress *ret_address, const char *s)`
  - `vsock_get_local_cid` (function, line 1781) `int vsock_get_local_cid(unsigned *ret)`
  - `netlink_socket_get_multicast_groups` (function, line 1805) `int netlink_socket_get_multicast_groups(int fd, size_t *ret_len, uint32_t **ret_groups)`
  - `socket_get_cookie` (function, line 1838) `int socket_get_cookie(int fd, uint64_t *ret)`
  - `cmsg_close_all` (function, line 1853) `void cmsg_close_all(struct msghdr *mh)`
  - `CMSG_FOREACH` (function, line 1858) `CMSG_FOREACH(cmsg, mh)`
  - `IDN_FLAGS` (macro, line 38)
  - `IDN_FLAGS` (macro, line 40)
  - `MAX_FLUSH_ITERATIONS` (macro, line 1126)

## src/basic/socket-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketAddress` (struct, line 42)
  - `socket_address_unlink` (function, line 61) `static inline int socket_address_unlink(const SocketAddress *a)`
  - `fd_inc_sndbuf` (function, line 94) `static inline int fd_inc_sndbuf(int fd, size_t n)`
  - `fd_increase_rxbuf` (function, line 98) `static inline int fd_increase_rxbuf(int fd, size_t n)`
  - `ifname_valid` (function, line 112) `static inline bool ifname_valid(const char *p)`
  - `CMSG_TYPED_DATA` (function, line 164) `CMSG_TYPED_DATA(cmsg_find(mh, level, type, CMSG_LEN(sizeof(ctype))), ctype)

/* Type-safe version...`
  - `setsockopt_int` (function, line 188) `static inline int setsockopt_int(int fd, int level, int optname, int value)`
  - `socket_set_recverr` (function, line 218) `static inline int socket_set_recverr(int fd, int af, bool b)`
  - `socket_set_recvttl` (function, line 221) `static inline int socket_set_recvttl(int fd, int af, bool b)`
  - `socket_set_ttl` (function, line 224) `static inline int socket_set_ttl(int fd, int af, int ttl)`
  - `socket_set_freebind` (function, line 227) `static inline int socket_set_freebind(int fd, int af, bool b)`
  - `socket_set_transparent` (function, line 230) `static inline int socket_set_transparent(int fd, int af, bool b)`
  - `socket_set_recvfragsize` (function, line 233) `static inline int socket_set_recvfragsize(int fd, int af, bool b)`
  - `VSOCK_CID_IS_REGULAR` (function, line 243) `static inline bool VSOCK_CID_IS_REGULAR(unsigned cid)`
  - `SUN_PATH_LEN` (macro, line 39)
  - `socket_address_family` (macro, line 55)
  - `send_one_fd_iov` (macro, line 133)
  - `send_one_fd` (macro, line 134)
  - `CMSG_FOREACH` (macro, line 142)
  - `CMSG_TYPED_DATA` (macro, line 152)
  - `CMSG_FIND_DATA` (macro, line 163)
  - `CMSG_FIND_AND_COPY_DATA` (macro, line 167)
  - `CMSG_BUFFER_TYPE` (macro, line 173)
  - `CMSG_SPACE_TIMEVAL` (macro, line 206)
  - `CMSG_SPACE_TIMESPEC` (macro, line 208)
  - `UCRED_INVALID` (macro, line 240)
  - `SOMAXCONN_DELUXE` (macro, line 264)

## src/basic/sort-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xbsearch_r` (function, line 9) `void *xbsearch_r(const void *key, const void *base, size_t nmemb, size_t size,
                 c...`
  - `bsearch_safe_internal` (function, line 32) `void* bsearch_safe_internal(const void *key, const void *base, size_t nmemb, size_t size, compari...`
  - `qsort_safe` (function, line 45) `void qsort_safe(void *base, size_t nmemb, size_t size, comparison_fn_t compar)`
  - `qsort_r_safe` (function, line 58) `void qsort_r_safe(void *base, size_t nmemb, size_t size, comparison_userdata_fn_t compar, void *u...`
  - `cmp_int` (function, line 66) `int cmp_int(const int *a, const int *b)`
  - `cmp_uint16` (function, line 70) `int cmp_uint16(const uint16_t *a, const uint16_t *b)`

## src/basic/sort-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `typesafe_bsearch_r` (macro, line 8)
  - `bsearch_safe` (macro, line 17)
  - `typesafe_bsearch` (macro, line 19)
  - `typesafe_qsort` (macro, line 31)
  - `typesafe_qsort_r` (macro, line 38)

## src/basic/sparse-endian.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT
- Language: h
- Symbols:
  - `htole16` (function, line 73) `static inline le16_t htole16(uint16_t value)`
  - `htole32` (function, line 75) `static inline le32_t htole32(uint32_t value)`
  - `htole64` (function, line 76) `static inline le64_t htole64(uint64_t value)`
  - `htobe16` (function, line 77) `static inline be16_t htobe16(uint16_t value)`
  - `htobe32` (function, line 79) `static inline be32_t htobe32(uint32_t value)`
  - `htobe64` (function, line 80) `static inline be64_t htobe64(uint64_t value)`
  - `le16toh` (function, line 81) `static inline uint16_t le16toh(le16_t value)`
  - `le32toh` (function, line 83) `static inline uint32_t le32toh(le32_t value)`
  - `le64toh` (function, line 84) `static inline uint64_t le64toh(le64_t value)`
  - `be16toh` (function, line 85) `static inline uint16_t be16toh(be16_t value)`
  - `be32toh` (function, line 87) `static inline uint32_t be32toh(be32_t value)`
  - `be64toh` (function, line 88) `static inline uint64_t be64toh(be64_t value)`
  - `__sd_bitwise` (macro, line 31)
  - `__sd_force` (macro, line 32)
  - `__sd_bitwise` (macro, line 34)
  - `__sd_force` (macro, line 35)
  - `bswap_16_on_le` (macro, line 59)
  - `bswap_32_on_le` (macro, line 60)
  - `bswap_64_on_le` (macro, line 61)
  - `bswap_16_on_be` (macro, line 62)
  - `bswap_32_on_be` (macro, line 63)
  - `bswap_64_on_be` (macro, line 64)
  - `bswap_16_on_le` (macro, line 66)
  - `bswap_32_on_le` (macro, line 67)
  - `bswap_64_on_le` (macro, line 68)
  - `bswap_16_on_be` (macro, line 69)
  - `bswap_32_on_be` (macro, line 70)
  - `bswap_64_on_be` (macro, line 71)

## src/basic/special.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SPECIAL_DEFAULT_TARGET` (macro, line 3)
  - `SPECIAL_INITRD_TARGET` (macro, line 5)
  - `SPECIAL_UMOUNT_TARGET` (macro, line 8)
  - `SPECIAL_SHUTDOWN_TARGET` (macro, line 13)
  - `SPECIAL_HALT_TARGET` (macro, line 14)
  - `SPECIAL_POWEROFF_TARGET` (macro, line 15)
  - `SPECIAL_REBOOT_TARGET` (macro, line 16)
  - `SPECIAL_SOFT_REBOOT_TARGET` (macro, line 17)
  - `SPECIAL_KEXEC_TARGET` (macro, line 18)
  - `SPECIAL_EXIT_TARGET` (macro, line 19)
  - `SPECIAL_SUSPEND_TARGET` (macro, line 20)
  - `SPECIAL_HIBERNATE_TARGET` (macro, line 21)
  - `SPECIAL_HYBRID_SLEEP_TARGET` (macro, line 22)
  - `SPECIAL_SUSPEND_THEN_HIBERNATE_TARGET` (macro, line 23)
  - `SPECIAL_FACTORY_RESET_TARGET` (macro, line 24)
  - `SPECIAL_RESCUE_TARGET` (macro, line 27)
  - `SPECIAL_EMERGENCY_TARGET` (macro, line 28)
  - `SPECIAL_MULTI_USER_TARGET` (macro, line 29)
  - `SPECIAL_GRAPHICAL_TARGET` (macro, line 30)
  - `SPECIAL_SYSINIT_TARGET` (macro, line 33)
  - `SPECIAL_SOCKETS_TARGET` (macro, line 34)
  - `SPECIAL_TIMERS_TARGET` (macro, line 35)
  - `SPECIAL_PATHS_TARGET` (macro, line 36)
  - `SPECIAL_LOCAL_FS_TARGET` (macro, line 37)
  - `SPECIAL_LOCAL_FS_PRE_TARGET` (macro, line 38)
  - `SPECIAL_INITRD_FS_TARGET` (macro, line 39)
  - `SPECIAL_INITRD_ROOT_DEVICE_TARGET` (macro, line 40)
  - `SPECIAL_INITRD_ROOT_FS_TARGET` (macro, line 41)
  - `SPECIAL_INITRD_USR_FS_TARGET` (macro, line 42)
  - `SPECIAL_REMOTE_FS_TARGET` (macro, line 43)
  - `SPECIAL_REMOTE_FS_PRE_TARGET` (macro, line 44)
  - `SPECIAL_SWAP_TARGET` (macro, line 45)
  - `SPECIAL_NETWORK_ONLINE_TARGET` (macro, line 46)
  - `SPECIAL_TIME_SYNC_TARGET` (macro, line 47)
  - `SPECIAL_TIME_SET_TARGET` (macro, line 48)
  - `SPECIAL_BASIC_TARGET` (macro, line 49)
  - `SPECIAL_TPM2_TARGET` (macro, line 50)
  - `SPECIAL_NETWORK_TARGET` (macro, line 53)
  - `SPECIAL_NSS_LOOKUP_TARGET` (macro, line 54)
  - `SPECIAL_RPCBIND_TARGET` (macro, line 55)
  - `SPECIAL_FSCK_SERVICE` (macro, line 84)
  - `SPECIAL_FSCK_ROOT_SERVICE` (macro, line 85)
  - `SPECIAL_FSCK_USR_SERVICE` (macro, line 86)
  - `SPECIAL_QUOTACHECK_SERVICE` (macro, line 87)
  - `SPECIAL_QUOTACHECK_ROOT_SERVICE` (macro, line 88)
  - `SPECIAL_QUOTAON_SERVICE` (macro, line 89)
  - `SPECIAL_QUOTAON_ROOT_SERVICE` (macro, line 90)
  - `SPECIAL_REMOUNT_FS_SERVICE` (macro, line 91)
  - `SPECIAL_VOLATILE_ROOT_SERVICE` (macro, line 92)
  - `SPECIAL_UDEVD_SERVICE` (macro, line 93)
  - `SPECIAL_GROWFS_SERVICE` (macro, line 94)
  - `SPECIAL_GROWFS_ROOT_SERVICE` (macro, line 95)
  - `SPECIAL_PCRFS_SERVICE` (macro, line 96)
  - `SPECIAL_PCRFS_ROOT_SERVICE` (macro, line 97)
  - `SPECIAL_VALIDATEFS_SERVICE` (macro, line 98)
  - `SPECIAL_HIBERNATE_RESUME_SERVICE` (macro, line 99)
  - `SPECIAL_DBUS_SERVICE` (macro, line 102)
  - `SPECIAL_DBUS_SOCKET` (macro, line 103)
  - `SPECIAL_JOURNALD_SOCKET` (macro, line 104)
  - `SPECIAL_JOURNALD_SERVICE` (macro, line 105)
  - `SPECIAL_TMPFILES_SETUP_SERVICE` (macro, line 106)
  - `SPECIAL_KBREQUEST_TARGET` (macro, line 109)
  - `SPECIAL_SIGPWR_TARGET` (macro, line 110)
  - `SPECIAL_CTRL_ALT_DEL_TARGET` (macro, line 111)
  - `SPECIAL_SYSTEM_SLICE` (macro, line 114)
  - `SPECIAL_USER_SLICE` (macro, line 115)
  - `SPECIAL_MACHINE_SLICE` (macro, line 116)
  - `SPECIAL_ROOT_SLICE` (macro, line 117)
  - `SPECIAL_INIT_SCOPE` (macro, line 120)
  - `SPECIAL_ROOT_MOUNT` (macro, line 123)
  - `SPECIAL_SESSION_SLICE` (macro, line 126)
  - `SPECIAL_APP_SLICE` (macro, line 127)
  - `SPECIAL_BACKGROUND_SLICE` (macro, line 128)

## src/basic/stat-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_stat_at` (function, line 24) `static int verify_stat_at(
                int fd,
                const char *path,
            ...`
  - `mode_verify_regular` (function, line 51) `static int mode_verify_regular(mode_t mode)`
  - `stat_verify_regular` (function, line 64) `int stat_verify_regular(const struct stat *st)`
  - `statx_verify_regular` (function, line 73) `int statx_verify_regular(const struct statx *stx)`
  - `verify_regular_at` (function, line 82) `int verify_regular_at(int fd, const char *path, bool follow)`
  - `fd_verify_regular` (function, line 86) `int fd_verify_regular(int fd)`
  - `mode_verify_directory` (function, line 93) `static int mode_verify_directory(mode_t mode)`
  - `stat_verify_directory` (function, line 103) `int stat_verify_directory(const struct stat *st)`
  - `statx_verify_directory` (function, line 109) `int statx_verify_directory(const struct statx *stx)`
  - `fd_verify_directory` (function, line 118) `int fd_verify_directory(int fd)`
  - `is_dir_at` (function, line 125) `int is_dir_at(int fd, const char *path, bool follow)`
  - `is_dir` (function, line 129) `int is_dir(const char *path, bool follow)`
  - `stat_verify_symlink` (function, line 134) `int stat_verify_symlink(const struct stat *st)`
  - `fd_verify_symlink` (function, line 146) `int fd_verify_symlink(int fd)`
  - `is_symlink` (function, line 150) `int is_symlink(const char *path)`
  - `mode_verify_socket` (function, line 155) `static mode_t mode_verify_socket(mode_t mode)`
  - `stat_verify_socket` (function, line 168) `int stat_verify_socket(const struct stat *st)`
  - `statx_verify_socket` (function, line 174) `int statx_verify_socket(const struct statx *stx)`
  - `is_socket` (function, line 180) `int is_socket(const char *path)`
  - `stat_verify_linked` (function, line 185) `int stat_verify_linked(const struct stat *st)`
  - `fd_verify_linked` (function, line 194) `int fd_verify_linked(int fd)`
  - `stat_verify_device_node` (function, line 202) `int stat_verify_device_node(const struct stat *st)`
  - `is_device_node` (function, line 217) `int is_device_node(const char *path)`
  - `dir_is_empty_at` (function, line 222) `int dir_is_empty_at(int dir_fd, const char *path, bool ignore_hidden_or_backup)`
  - `stat_may_be_dev_null` (function, line 259) `bool stat_may_be_dev_null(struct stat *st)`
  - `stat_is_empty` (function, line 268) `bool stat_is_empty(struct stat *st)`
  - `null_or_empty_path_with_root` (function, line 274) `int null_or_empty_path_with_root(const char *fn, const char *root)`
  - `BIT_FOREACH` (function, line 308) `BIT_FOREACH(i, v)`
  - `xstatx_full` (function, line 328) `int xstatx_full(int fd,
                const char *path,
                int statx_flags,
      ...`
  - `xfstatfs` (function, line 398) `static int xfstatfs(int fd, struct statfs *ret)`
  - `xstatfsat` (function, line 410) `int xstatfsat(int dir_fd, const char *path, struct statfs *ret)`
  - `fd_is_read_only_fs` (function, line 426) `int fd_is_read_only_fs(int fd)`
  - `path_is_read_only_fs` (function, line 445) `int path_is_read_only_fs(const char *path)`
  - `inode_same_at` (function, line 457) `int inode_same_at(int fda, const char *filea, int fdb, const char *fileb, int flags)`
  - `is_fs_type` (function, line 564) `bool is_fs_type(const struct statfs *s, statfs_f_type_t magic_value)`
  - `is_fs_type_at` (function, line 571) `int is_fs_type_at(int dir_fd, const char *path, statfs_f_type_t magic_value)`
  - `is_temporary_fs` (function, line 582) `bool is_temporary_fs(const struct statfs *s)`
  - `is_network_fs` (function, line 586) `bool is_network_fs(const struct statfs *s)`
  - `fd_is_temporary_fs` (function, line 590) `int fd_is_temporary_fs(int fd)`
  - `fd_is_network_fs` (function, line 601) `int fd_is_network_fs(int fd)`
  - `path_is_temporary_fs` (function, line 612) `int path_is_temporary_fs(const char *path)`
  - `path_is_network_fs` (function, line 621) `int path_is_network_fs(const char *path)`
  - `proc_mounted` (function, line 630) `int proc_mounted(void)`
  - `stat_inode_same` (function, line 644) `bool stat_inode_same(const struct stat *a, const struct stat *b)`
  - `stat_inode_unmodified` (function, line 655) `bool stat_inode_unmodified(const struct stat *a, const struct stat *b)`
  - `statx_inode_same` (function, line 673) `bool statx_inode_same(const struct statx *a, const struct statx *b)`
  - `statx_mount_same` (function, line 690) `int statx_mount_same(const struct statx *a, const struct statx *b)`
  - `statx_timestamp_load` (function, line 701) `usec_t statx_timestamp_load(const struct statx_timestamp *ts)`
  - `timespec_load` (function, line 703) `return timespec_load(&(const struct timespec)`
  - `statx_timestamp_load_nsec` (function, line 705) `nsec_t statx_timestamp_load_nsec(const struct statx_timestamp *ts)`
  - `timespec_load_nsec` (function, line 706) `return timespec_load_nsec(&(const struct timespec)`
  - `inode_hash_func` (function, line 708) `void inode_hash_func(const struct stat *q, struct siphash *state)`
  - `inode_compare_func` (function, line 717) `int inode_compare_func(const struct stat *a, const struct stat *b)`
  - `inode_unmodified_hash_func` (function, line 733) `void inode_unmodified_hash_func(const struct stat *q, struct siphash *state)`
  - `inode_unmodified_compare_func` (function, line 754) `int inode_unmodified_compare_func(const struct stat *a, const struct stat *b)`
  - `inode_type_to_string` (function, line 786) `const char* inode_type_to_string(mode_t m)`
  - `inode_type_from_string` (function, line 813) `mode_t inode_type_from_string(const char *s)`
  - `DEFINE_STATX_BITS_TO_STRING` (macro, line 300)

## src/basic/stat-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dir_is_empty` (function, line 35) `static inline int dir_is_empty(const char *path, bool ignore_hidden_or_backup)`
  - `null_or_empty` (function, line 41) `static inline bool null_or_empty(struct stat *st)`
  - `null_or_empty_path` (function, line 45) `static inline int null_or_empty_path(const char *fn)`
  - `xstatx` (function, line 62) `static inline int xstatx(
                int fd,
                const char *path,
             ...`
  - `inode_same` (function, line 77) `static inline int inode_same(const char *filea, const char *fileb, int flags)`
  - `fd_inode_same` (function, line 80) `static inline int fd_inode_same(int fda, int fdb)`
  - `fd_is_fs_type` (function, line 90) `static inline int fd_is_fs_type(int fd, statfs_f_type_t magic_value)`
  - `path_is_fs_type` (function, line 93) `static inline int path_is_fs_type(const char *path, statfs_f_type_t magic_value)`
  - `stat_is_set` (function, line 143) `static inline bool stat_is_set(const struct stat *st)`
  - `statx_is_set` (function, line 146) `static inline bool statx_is_set(const struct statx *sx)`
  - `inode_type_can_hardlink` (function, line 149) `static inline bool inode_type_can_hardlink(mode_t m)`
  - `F_TYPE_EQUAL` (macro, line 110)

## src/basic/static-destruct.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `static_destruct_impl` (function, line 5) `void static_destruct_impl(const StaticDestructor *start, const StaticDestructor *end)`

## src/basic/static-destruct.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SimpleCleanup` (struct, line 34)
  - `StaticDestructor` (struct, line 39)
  - `_STATIC_DESTRUCTOR_REGISTER` (function, line 48) `_STATIC_DESTRUCTOR_REGISTER(UNIQ, variable, func)

#define _STATIC_DESTRUCTOR_REGISTER(uq, variab...`
  - `static_destruct` (function, line 86) `static inline void static_destruct(void)`
  - `_common_static_destruct_attrs_` (macro, line 13)
  - `STATIC_DESTRUCTOR_REGISTER` (macro, line 46)
  - `_STATIC_DESTRUCTOR_REGISTER` (macro, line 49)
  - `STATIC_ARRAY_DESTRUCTOR_REGISTER` (macro, line 62)
  - `_STATIC_ARRAY_DESTRUCTOR_REGISTER` (macro, line 65)

## src/basic/stdio-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `asprintf_safe` (function, line 5) `char* asprintf_safe(const char *restrict fmt, ...)`

## src/basic/stdio-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_printf_` (function, line 8) `_printf_(3, 4)
static inline char* snprintf_ok(char *buf, size_t len, const char *format, ...)`
  - `xsprintf` (macro, line 20)
  - `VA_FORMAT_ADVANCE` (macro, line 25)

## src/basic/strbuf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trie` (function, line 14) `*
 * A trie (http://en.wikipedia.org/wiki/Trie) is used to maintain the
 * information about the ...`
  - `strbuf_node_cleanup` (function, line 45) `static struct strbuf_node* strbuf_node_cleanup(struct strbuf_node *node)`
  - `strbuf_complete` (function, line 57) `void strbuf_complete(struct strbuf *str)`
  - `strbuf_free` (function, line 65) `struct strbuf* strbuf_free(struct strbuf *str)`
  - `strbuf_children_cmp` (function, line 73) `static int strbuf_children_cmp(const struct strbuf_child_entry *n1, const struct strbuf_child_ent...`
  - `bubbleinsert` (function, line 80) `static void bubbleinsert(struct strbuf_node *node,
                         uint8_t c,
          ...`
  - `strbuf_add_string_full` (function, line 107) `ssize_t strbuf_add_string_full(struct strbuf *str, const char *s, size_t len)`

## src/basic/strbuf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strbuf` (struct, line 6)
  - `strbuf_node` (struct, line 18)
  - `strbuf_child_entry` (struct, line 26)
  - `strbuf_add_string` (function, line 33) `static inline ssize_t strbuf_add_string(struct strbuf *str, const char *s)`

## src/basic/string-table.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `string_table_lookup_to_string` (function, line 9) `const char* string_table_lookup_to_string(const char * const *table, size_t len, ssize_t i)`
  - `string_table_lookup_from_string` (function, line 16) `ssize_t string_table_lookup_from_string(const char * const *table, size_t len, const char *key)`
  - `string_table_lookup_from_string_with_boolean` (function, line 27) `ssize_t string_table_lookup_from_string_with_boolean(const char * const *table, size_t len, const...`
  - `string_table_lookup_to_string_fallback` (function, line 40) `int string_table_lookup_to_string_fallback(const char * const *table, size_t len, ssize_t i, size...`
  - `string_table_lookup_from_string_fallback` (function, line 57) `ssize_t string_table_lookup_from_string_fallback(const char * const *table, size_t len, const cha...`

## src/basic/string-table.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 17)
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 21)
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (macro, line 26)
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (macro, line 31)
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK` (macro, line 36)
  - `_DEFINE_STRING_TABLE_LOOKUP` (macro, line 41)
  - `_DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 45)
  - `DEFINE_STRING_TABLE_LOOKUP` (macro, line 49)
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 51)
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 52)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (macro, line 53)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 54)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 55)
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 56)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 58)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (macro, line 59)
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_FALLBACK` (macro, line 63)
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_FALLBACK` (macro, line 66)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (macro, line 67)
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK` (macro, line 70)
  - `DUMP_STRING_TABLE` (macro, line 72)

## src/basic/string-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `first_word` (function, line 19) `char* first_word(const char *s, const char *word)`
  - `strextendn` (function, line 42) `char* strextendn(char **x, const char *s, size_t l)`
  - `strstrip` (function, line 66) `char* strstrip(char *s)`
  - `delete_chars` (function, line 75) `char* delete_chars(char *s, const char *bad)`
  - `delete_trailing_chars` (function, line 98) `char* delete_trailing_chars(char *s, const char *bad)`
  - `truncate_nl_full` (function, line 118) `char* truncate_nl_full(char *s, size_t *ret_len)`
  - `ascii_tolower` (function, line 130) `char ascii_tolower(char x)`
  - `ascii_toupper` (function, line 138) `char ascii_toupper(char x)`
  - `ascii_strlower` (function, line 146) `char* ascii_strlower(char *s)`
  - `ascii_strupper` (function, line 155) `char* ascii_strupper(char *s)`
  - `ascii_strlower_n` (function, line 164) `char* ascii_strlower_n(char *s, size_t n)`
  - `ascii_strcasecmp_n` (function, line 174) `int ascii_strcasecmp_n(const char *a, const char *b, size_t n)`
  - `ascii_strcasecmp_nn` (function, line 189) `int ascii_strcasecmp_nn(const char *a, size_t n, const char *b, size_t m)`
  - `chars_intersect` (function, line 199) `bool chars_intersect(const char *a, const char *b)`
  - `string_has_cc` (function, line 208) `bool string_has_cc(const char *p, const char *ok)`
  - `write_ellipsis` (function, line 228) `static int write_ellipsis(char *buf, bool unicode)`
  - `ansi_sequence_length` (function, line 235) `static size_t ansi_sequence_length(const char *s, size_t len)`
  - `string_has_ansi_sequence` (function, line 266) `static bool string_has_ansi_sequence(const char *s, size_t len)`
  - `previous_ansi_sequence` (function, line 277) `static size_t previous_ansi_sequence(const char *s, size_t length, const char **ret_where)`
  - `ascii_ellipsize_mem` (function, line 293) `static char *ascii_ellipsize_mem(const char *s, size_t old_length, size_t new_length, unsigned pe...`
  - `ellipsize_mem` (function, line 344) `char* ellipsize_mem(const char *s, size_t old_length, size_t new_length, unsigned percent)`
  - `cellescape` (function, line 479) `char* cellescape(char *buf, size_t len, const char *s)`
  - `strshorten` (function, line 551) `char* strshorten(char *s, size_t l)`
  - `strgrowpad0` (function, line 563) `int strgrowpad0(char **s, size_t l)`
  - `strreplace` (function, line 585) `char* strreplace(const char *text, const char *old_string, const char *new_string)`
  - `advance_offsets` (function, line 630) `static void advance_offsets(
                ssize_t diff,
                size_t offsets[2], /* ...`
  - `strip_tab_ansi` (function, line 647) `char* strip_tab_ansi(char **ibuf, size_t *_isz, size_t highlight[2])`
  - `strextendv_with_separator` (function, line 797) `char* strextendv_with_separator(char **x, const char *separator, va_list ap)`
  - `strextend_with_separator_internal` (function, line 874) `char* strextend_with_separator_internal(char **x, const char *separator, ...)`
  - `strextendf_with_separator` (function, line 885) `int strextendf_with_separator(char **x, const char *separator, const char *format, ...)`
  - `strrep` (function, line 971) `char* strrep(const char *s, unsigned n)`
  - `split_pair` (function, line 989) `int split_pair(const char *s, const char *sep, char **ret_first, char **ret_second)`
  - `free_and_strdup` (function, line 1012) `int free_and_strdup(char **p, const char *s)`
  - `free_and_strdup_warn` (function, line 1035) `int free_and_strdup_warn(char **p, const char *s)`
  - `free_and_strndup` (function, line 1044) `int free_and_strndup(char **p, const char *s, size_t l)`
  - `strdup_to_full` (function, line 1070) `int strdup_to_full(char **ret, const char *src)`
  - `string_is_safe` (function, line 1088) `bool string_is_safe(const char *p)`
  - `string_is_safe_ascii` (function, line 1105) `bool string_is_safe_ascii(const char *p)`
  - `str_realloc` (function, line 1109) `char* str_realloc(char *p)`
  - `string_erase` (function, line 1118) `char* string_erase(char *x)`
  - `string_truncate_lines` (function, line 1128) `int string_truncate_lines(const char *s, size_t n_lines, char **ret)`
  - `string_extract_line` (function, line 1185) `int string_extract_line(const char *s, size_t i, char **ret)`
  - `string_contains_word_strv` (function, line 1225) `int string_contains_word_strv(const char *string, const char *separators, char * const *words, co...`
  - `streq_skip_trailing_chars` (function, line 1250) `bool streq_skip_trailing_chars(const char *s1, const char *s2, const char *ok)`
  - `string_replace_char` (function, line 1266) `char* string_replace_char(char *str, char old_char, char new_char)`
  - `make_cstring` (function, line 1278) `int make_cstring(const char *s, size_t n, MakeCStringMode mode, char **ret)`
  - `strspn_from_end` (function, line 1321) `size_t strspn_from_end(const char *str, const char *accept)`
  - `strdupspn` (function, line 1336) `char* strdupspn(const char *a, const char *accept)`
  - `strdupcspn` (function, line 1343) `char* strdupcspn(const char *a, const char *reject)`
  - `find_line_startswith_internal` (function, line 1352) `char* find_line_startswith_internal(const char *haystack, const char *needle)`
  - `find_line_internal` (function, line 1373) `char* find_line_internal(const char *haystack, const char *needle)`
  - `find_line_after_internal` (function, line 1390) `char* find_line_after_internal(const char *haystack, const char *needle)`
  - `version_is_valid` (function, line 1409) `bool version_is_valid(const char *s)`
  - `version_is_valid_versionspec` (function, line 1423) `bool version_is_valid_versionspec(const char *s)`
  - `strlevenshtein` (function, line 1433) `ssize_t strlevenshtein(const char *x, const char *y)`
  - `strrstr_internal` (function, line 1497) `char* strrstr_internal(const char *haystack, const char *needle)`
  - `str_common_prefix` (function, line 1516) `size_t str_common_prefix(const char *a, const char *b)`

## src/basic/string-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strstr_ptr_internal` (function, line 9) `static inline char* strstr_ptr_internal(const char *haystack, const char *needle)`
  - `const_generic` (function, line 17) `const_generic(haystack, strstr_ptr_internal(haystack, needle))

static inline char* strstrafter_i...`
  - `const_generic` (function, line 30) `const_generic(haystack, strstrafter_internal(haystack, needle))

static inline const char* strnul...`
  - `strna` (function, line 35) `static inline const char* strna(const char *s)`
  - `true_false` (function, line 39) `static inline const char* true_false(bool b)`
  - `plus_minus` (function, line 43) `static inline const char* plus_minus(bool b)`
  - `one_zero` (function, line 47) `static inline const char* one_zero(bool b)`
  - `enable_disable` (function, line 51) `static inline const char* enable_disable(bool b)`
  - `enabled_disabled` (function, line 55) `static inline const char* enabled_disabled(bool b)`
  - `empty_to_na` (function, line 67) `static inline const char* empty_to_na(const char *p)`
  - `empty_to_dash` (function, line 71) `static inline const char* empty_to_dash(const char *str)`
  - `empty_or_dash` (function, line 75) `static inline bool empty_or_dash(const char *str)`
  - `empty_or_dash_to_null` (function, line 81) `static inline const char* empty_or_dash_to_null(const char *p)`
  - `truncate_nl` (function, line 116) `static inline char* truncate_nl(char *s)`
  - `skip_leading_chars` (function, line 119) `static inline char* skip_leading_chars(const char *s, const char *bad)`
  - `in_charset` (function, line 141) `static inline bool _pure_ in_charset(const char *s, const char *charset)`
  - `char_is_cc` (function, line 147) `static inline bool char_is_cc(char p)`
  - `ellipsize` (function, line 159) `static inline char* ellipsize(const char *s, size_t length, unsigned percent)`
  - `strdup_to` (function, line 218) `static inline int strdup_to(char **ret, const char *src)`
  - `strncpy_exact` (function, line 227) `static inline void strncpy_exact(char *buf, const char *src, size_t buf_len)`
  - `memory_startswith_no_case` (function, line 235) `static inline void* memory_startswith_no_case(const void *p, size_t sz, const char *token)`
  - `string_contains_word` (function, line 258) `static inline int string_contains_word(const char *string, const char *separators, const char *word)`
  - `strstr_ptr` (macro, line 15)
  - `strstrafter` (macro, line 28)
  - `empty_to_null` (macro, line 62)
  - `empty_or_dash_to_null` (macro, line 85)
  - `strjoin` (macro, line 94)
  - `strjoina` (macro, line 96)
  - `CELLESCAPE_DEFAULT_LENGTH` (macro, line 166)
  - `strextend_with_separator` (macro, line 178)
  - `strextend` (macro, line 179)
  - `strextendf` (macro, line 182)
  - `strprepend_with_separator` (macro, line 183)
  - `strprepend` (macro, line 194)
  - `strrepa` (macro, line 197)
  - `strdupa_safe` (macro, line 282)
  - `strndupa_safe` (macro, line 287)
  - `find_line_startswith` (macro, line 295)
  - `find_line` (macro, line 299)
  - `find_line_after` (macro, line 303)
  - `strrstr` (macro, line 312)

## src/basic/strv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strv_find` (function, line 19) `char* strv_find(char * const *l, const char *name)`
  - `strv_find_case` (function, line 29) `char* strv_find_case(char * const *l, const char *name)`
  - `strv_find_prefix` (function, line 39) `char* strv_find_prefix(char * const *l, const char *name)`
  - `strv_find_startswith` (function, line 49) `char* strv_find_startswith(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 55) `STRV_FOREACH(i, l)`
  - `strv_find_closest_prefix` (function, line 66) `static char* strv_find_closest_prefix(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 72) `STRV_FOREACH(s, l)`
  - `strv_find_closest_by_levenshtein` (function, line 87) `static char* strv_find_closest_by_levenshtein(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 93) `STRV_FOREACH(i, l)`
  - `strv_find_closest` (function, line 114) `char* strv_find_closest(char * const *l, const char *name)`
  - `strv_find_first_field` (function, line 128) `char* strv_find_first_field(char * const *needles, char * const *haystack)`
  - `STRV_FOREACH` (function, line 130) `STRV_FOREACH(k, needles)`
  - `strv_free` (function, line 138) `char** strv_free(char **l)`
  - `strv_free_erase` (function, line 145) `char** strv_free_erase(char **l)`
  - `strv_free_many` (function, line 152) `void strv_free_many(char ***strvs, size_t n)`
  - `strv_copy_n` (function, line 161) `char** strv_copy_n(char * const *l, size_t n)`
  - `STRV_FOREACH` (function, line 171) `STRV_FOREACH(i, l)`
  - `strv_copy_unless_empty` (function, line 187) `int strv_copy_unless_empty(char * const *l, char ***ret)`
  - `strv_length` (function, line 203) `size_t strv_length(char * const *l)`
  - `strv_new_ap` (function, line 212) `char** strv_new_ap(const char *x, va_list ap)`
  - `strv_new_internal` (function, line 251) `char** strv_new_internal(const char *x, ...)`
  - `strv_extend_strv` (function, line 262) `int strv_extend_strv(char ***a, char * const *b, bool filter_duplicates)`
  - `STRV_FOREACH` (function, line 282) `STRV_FOREACH(s, b)`
  - `strv_extend_strv_consume` (function, line 304) `int strv_extend_strv_consume(char ***a, char **b, bool filter_duplicates)`
  - `STRV_FOREACH` (function, line 340) `STRV_FOREACH(s, b)`
  - `strv_extend_strv_biconcat` (function, line 360) `int strv_extend_strv_biconcat(char ***a, const char *prefix, const char* const *b, const char *su...`
  - `STRV_FOREACH` (function, line 365) `STRV_FOREACH(s, b)`
  - `strv_split_newlines_full` (function, line 380) `int strv_split_newlines_full(char ***ret, const char *s, ExtractFlags flags)`
  - `strv_split_newlines` (function, line 404) `char** strv_split_newlines(const char *s)`
  - `strv_split_full` (function, line 413) `int strv_split_full(char ***t, const char *s, const char *separators, ExtractFlags flags)`
  - `strv_split` (function, line 448) `char** strv_split(const char *s, const char *separators)`
  - `strv_split_and_extend_full` (function, line 457) `int strv_split_and_extend_full(char ***t, const char *s, const char *separators, bool filter_dupl...`
  - `strv_split_and_extend` (function, line 475) `int strv_split_and_extend(char ***t, const char *s, const char *separators, bool filter_duplicates)`
  - `strv_split_colon_pairs` (function, line 479) `int strv_split_colon_pairs(char ***t, const char *s)`
  - `strv_join_full` (function, line 531) `char* strv_join_full(char * const *l, const char *separator, const char *prefix, bool escape_sepa...`
  - `STRV_FOREACH` (function, line 546) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 560) `STRV_FOREACH(s, l)`
  - `strv_push_with_size` (function, line 583) `int strv_push_with_size(char ***l, size_t *n, char *value)`
  - `strv_push_pair` (function, line 613) `int strv_push_pair(char ***l, char *a, char *b)`
  - `strv_insert` (function, line 641) `int strv_insert(char ***l, size_t position, char *value)`
  - `strv_consume_with_size` (function, line 672) `int strv_consume_with_size(char ***l, size_t *n, char *value)`
  - `strv_consume_pair` (function, line 682) `int strv_consume_pair(char ***l, char *a, char *b)`
  - `strv_consume_prepend` (function, line 694) `int strv_consume_prepend(char ***l, char *value)`
  - `strv_prepend` (function, line 704) `int strv_prepend(char ***l, const char *value)`
  - `strv_extend_with_size` (function, line 717) `int strv_extend_with_size(char ***l, size_t *n, const char *value)`
  - `strv_extend_many_internal` (function, line 730) `int strv_extend_many_internal(char ***l, const char *value, ...)`
  - `strv_uniq` (function, line 790) `char** strv_uniq(char **l)`
  - `strv_is_uniq` (function, line 800) `bool strv_is_uniq(char * const *l)`
  - `strv_remove` (function, line 808) `char** strv_remove(char **l, const char *s)`
  - `strv_overlap` (function, line 829) `bool strv_overlap(char * const *a, char * const *b)`
  - `str_compare` (function, line 837) `static int str_compare(char * const *a, char * const *b)`
  - `strv_sort` (function, line 841) `char** strv_sort(char **l)`
  - `strv_sort_uniq` (function, line 846) `char** strv_sort_uniq(char **l)`
  - `strv_compare` (function, line 861) `int strv_compare(char * const *a, char * const *b)`
  - `strv_equal_ignore_order` (function, line 883) `bool strv_equal_ignore_order(char * const *a, char * const *b)`
  - `strv_print_full` (function, line 903) `void strv_print_full(char * const *l, const char *prefix)`
  - `strv_extendf_with_size` (function, line 908) `int strv_extendf_with_size(char ***l, size_t *n, const char *format, ...)`
  - `strv_extend_joined_with_size_sentinel` (function, line 923) `int strv_extend_joined_with_size_sentinel(char ***l, size_t *n, ...)`
  - `startswith_strv_internal` (function, line 935) `char* startswith_strv_internal(const char *s, char * const *l)`
  - `STRV_FOREACH` (function, line 937) `STRV_FOREACH(i, l)`
  - `endswith_strv_internal` (function, line 945) `char* endswith_strv_internal(const char *s, char * const *l)`
  - `STRV_FOREACH` (function, line 947) `STRV_FOREACH(i, l)`
  - `strv_reverse` (function, line 955) `char** strv_reverse(char **l)`
  - `strv_shell_escape` (function, line 968) `char** strv_shell_escape(char **l, const char *bad)`
  - `STRV_FOREACH` (function, line 972) `STRV_FOREACH(s, l)`
  - `strv_fnmatch_full` (function, line 985) `bool strv_fnmatch_full(
                char* const* patterns,
                const char *s,
   ...`
  - `strv_skip` (function, line 1009) `char** strv_skip(char **l, size_t n)`
  - `strv_extend_n` (function, line 1023) `int strv_extend_n(char ***l, const char *value, size_t n)`
  - `strv_extend_assignment` (function, line 1063) `int strv_extend_assignment(char ***l, const char *lhs, const char *rhs)`
  - `fputstrv` (function, line 1079) `int fputstrv(FILE *f, char * const *l, const char *separator, bool *space)`
  - `STRV_FOREACH` (function, line 1090) `STRV_FOREACH(s, l)`
  - `string_strv_hashmap_remove` (function, line 1099) `void string_strv_hashmap_remove(Hashmap *h, const char *key, const char *value)`
  - `string_strv_ordered_hashmap_remove` (function, line 1116) `void string_strv_ordered_hashmap_remove(OrderedHashmap *h, const char *key, const char *value)`
  - `string_strv_hashmap_put_internal` (function, line 1120) `static int string_strv_hashmap_put_internal(Hashmap *h, const char *key, const char *value)`
  - `string_strv_hashmap_put` (function, line 1163) `int string_strv_hashmap_put(Hashmap **h, const char *key, const char *value)`
  - `string_strv_ordered_hashmap_put` (function, line 1177) `int string_strv_ordered_hashmap_put(OrderedHashmap **h, const char *key, const char *value)`
  - `strv_rebreak_lines` (function, line 1191) `int strv_rebreak_lines(char **l, size_t width, char ***ret)`
  - `STRV_FOREACH` (function, line 1212) `STRV_FOREACH(i, l)`
  - `strv_filter_prefix` (function, line 1279) `char** strv_filter_prefix(char * const *l, const char *prefix)`
  - `STRV_FOREACH` (function, line 1289) `STRV_FOREACH(i, l)`

## src/basic/strv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strv_copy` (function, line 30) `static inline char** strv_copy(char * const *l)`
  - `strv_extend_strv_concat` (function, line 41) `static inline int strv_extend_strv_concat(char ***a, const char* const *b, const char *suffix)`
  - `strv_extend` (function, line 52) `static inline int strv_extend(char ***l, const char *value)`
  - `strv_push` (function, line 67) `static inline int strv_push(char ***l, char *value)`
  - `strv_push_prepend` (function, line 73) `static inline int strv_push_prepend(char ***l, char *value)`
  - `strv_consume` (function, line 79) `static inline int strv_consume(char ***l, char *value)`
  - `strv_equal` (function, line 91) `static inline bool strv_equal(char * const *a, char * const *b)`
  - `STRV_IFNOTNULL` (function, line 102) `static inline const char* STRV_IFNOTNULL(const char *x)`
  - `strv_isempty` (function, line 106) `static inline bool strv_isempty(char * const *l)`
  - `strv_join` (function, line 126) `static inline char *strv_join(char * const *l, const char *separator)`
  - `strv_print` (function, line 154) `static inline void strv_print(char * const *l)`
  - `strv_fnmatch` (function, line 196) `static inline bool strv_fnmatch(char* const* patterns, const char *s)`
  - `strv_fnmatch_or_empty` (function, line 199) `static inline bool strv_fnmatch_or_empty(char* const* patterns, const char *s, int flags)`
  - `strv_contains` (macro, line 15)
  - `strv_contains_case` (macro, line 17)
  - `_cleanup_strv_free_` (macro, line 21)
  - `_cleanup_strv_free_erase_` (macro, line 25)
  - `strv_extend_many` (macro, line 57)
  - `strv_extendf` (macro, line 60)
  - `strv_extend_joined_with_size` (macro, line 63)
  - `strv_extend_joined` (macro, line 64)
  - `strv_new` (macro, line 99)
  - `STRV_IGNORE` (macro, line 100)
  - `_STRV_FOREACH_BACKWARDS` (macro, line 131)
  - `STRV_FOREACH_BACKWARDS` (macro, line 139)
  - `_STRV_FOREACH_PAIR` (macro, line 142)
  - `STRV_FOREACH_PAIR` (macro, line 147)
  - `startswith_strv` (macro, line 159)
  - `STARTSWITH_SET` (macro, line 160)
  - `endswith_strv` (macro, line 165)
  - `ENDSWITH_SET` (macro, line 166)
  - `STR_IN_SET` (macro, line 169)
  - `STRPTR_IN_SET` (macro, line 171)
  - `STRCASE_IN_SET` (macro, line 176)
  - `STRCASEPTR_IN_SET` (macro, line 178)
  - `_FOREACH_STRING` (macro, line 183)
  - `FOREACH_STRING` (macro, line 188)
  - `strv_free_and_replace` (macro, line 212)
  - `STRV_EMPTY` (macro, line 228)

## src/basic/strxcpyx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strnpcpy_full` (function, line 18) `size_t strnpcpy_full(char **dest, size_t size, const char *src, size_t len, bool *ret_truncated)`
  - `strpcpy_full` (function, line 47) `size_t strpcpy_full(char **dest, size_t size, const char *src, bool *ret_truncated)`
  - `strpcpyf_full` (function, line 54) `size_t strpcpyf_full(char **dest, size_t size, bool *ret_truncated, const char *src, ...)`
  - `strpcpyl_full` (function, line 80) `size_t strpcpyl_full(char **dest, size_t size, bool *ret_truncated, const char *src, ...)`
  - `strnscpy_full` (function, line 102) `size_t strnscpy_full(char *dest, size_t size, const char *src, size_t len, bool *ret_truncated)`
  - `strscpy_full` (function, line 112) `size_t strscpy_full(char *dest, size_t size, const char *src, bool *ret_truncated)`
  - `strscpyl_full` (function, line 119) `size_t strscpyl_full(char *dest, size_t size, bool *ret_truncated, const char *src, ...)`

## src/basic/strxcpyx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strnpcpy` (function, line 7) `static inline size_t strnpcpy(char **dest, size_t size, const char *src, size_t len)`
  - `strpcpy` (function, line 11) `static inline size_t strpcpy(char **dest, size_t size, const char *src)`
  - `strnscpy` (function, line 21) `static inline size_t strnscpy(char *dest, size_t size, const char *src, size_t len)`
  - `strscpy` (function, line 25) `static inline size_t strscpy(char *dest, size_t size, const char *src)`
  - `strpcpyf` (macro, line 15)
  - `strpcpyl` (macro, line 18)
  - `strscpyl` (macro, line 29)

## src/basic/sync-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fsync_directory_of_file` (function, line 15) `int fsync_directory_of_file(int fd)`
  - `fsync_full` (function, line 72) `int fsync_full(int fd)`
  - `fsync_path_at` (function, line 88) `int fsync_path_at(int at_fd, const char *path)`
  - `fsync_parent_at` (function, line 112) `int fsync_parent_at(int at_fd, const char *path)`
  - `fsync_path_and_parent_at` (function, line 133) `int fsync_path_and_parent_at(int at_fd, const char *path)`
  - `syncfs_path` (function, line 149) `int syncfs_path(int at_fd, const char *path)`

## src/basic/sync-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/sysctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sysctl_normalize` (function, line 15) `char* sysctl_normalize(char *s)`
  - `shadow_update` (function, line 44) `static int shadow_update(Hashmap **shadow, const char *property, const char *value)`
  - `sysctl_write_full` (function, line 77) `int sysctl_write_full(const char *property, const char *value, Hashmap **shadow)`
  - `sysctl_writef` (function, line 99) `int sysctl_writef(const char *property, const char *format, ...)`
  - `af_to_sysctl_dir` (function, line 114) `static const char* af_to_sysctl_dir(int af)`
  - `sysctl_write_ip_property` (function, line 121) `int sysctl_write_ip_property(int af, const char *ifname, const char *property, const char *value,...`
  - `sysctl_write_ip_property_boolean` (function, line 141) `int sysctl_write_ip_property_boolean(int af, const char *ifname, const char *property, bool value...`
  - `sysctl_write_ip_neighbor_property` (function, line 145) `int sysctl_write_ip_neighbor_property(int af, const char *ifname, const char *property, const cha...`
  - `sysctl_write_ip_neighbor_property_uint32` (function, line 165) `int sysctl_write_ip_neighbor_property_uint32(int af, const char *ifname, const char *property, ui...`
  - `sysctl_read` (function, line 171) `int sysctl_read(const char *property, char **ret)`
  - `sysctl_read_ip_property` (function, line 192) `int sysctl_read_ip_property(int af, const char *ifname, const char *property, char **ret)`
  - `sysctl_read_ip_property_int` (function, line 211) `int sysctl_read_ip_property_int(int af, const char *ifname, const char *property, int *ret)`
  - `sysctl_read_ip_property_uint32` (function, line 224) `int sysctl_read_ip_property_uint32(int af, const char *ifname, const char *property, uint32_t *ret)`

## src/basic/sysctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sysctl_write` (function, line 12) `static inline int sysctl_write(const char *property, const char *value)`
  - `DEFINE_SYSCTL_WRITE_IP_PROPERTY` (macro, line 24)

## src/basic/syslog-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `syslog_parse_priority` (function, line 14) `int syslog_parse_priority(const char **p, int *priority, bool with_facility)`
  - `log_facility_unshifted_is_valid` (function, line 83) `bool log_facility_unshifted_is_valid(int facility)`
  - `log_level_is_valid` (function, line 100) `bool log_level_is_valid(int level)`
  - `log_namespace_name_valid` (function, line 108) `bool log_namespace_name_valid(const char *s)`
  - `LOG_NAMESPACE_MAX` (macro, line 107)

## src/basic/syslog-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/terminal-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CursorPositionContext` (struct, line 1904)
  - `BackgroundColorContext` (struct, line 2143)
  - `isatty_safe` (function, line 55) `bool isatty_safe(int fd)`
  - `chvt` (function, line 73) `int chvt(int vt)`
  - `read_one_char` (function, line 98) `int read_one_char(FILE *f, char *ret, usec_t t, bool echo, bool *need_nl)`
  - `ask_char` (function, line 175) `int ask_char(char *ret, const char *replies, const char *fmt, ...)`
  - `pick_completion` (function, line 236) `static CompletionResult pick_completion(const char *string, char *const*completions, char **ret)`
  - `STRV_FOREACH` (function, line 242) `STRV_FOREACH(c, completions)`
  - `clear_by_backspace` (function, line 277) `static void clear_by_backspace(size_t n)`
  - `ask_string_full` (function, line 283) `int ask_string_full(
                char **ret,
                GetCompletionsCallback get_compl...`
  - `any_key_to_proceed` (function, line 472) `bool any_key_to_proceed(void)`
  - `widest_list_element` (function, line 494) `static size_t widest_list_element(char *const*l)`
  - `show_menu` (function, line 505) `int show_menu(char **x,
              size_t n_columns,
              size_t column_width,
      ...`
  - `open_terminal` (function, line 593) `int open_terminal(const char *name, int mode)`
  - `acquire_terminal` (function, line 627) `int acquire_terminal(
                const char *name,
                AcquireTerminalFlags flag...`
  - `FOREACH_INOTIFY_EVENT` (function, line 751) `FOREACH_INOTIFY_EVENT(e, buffer, l)`
  - `release_terminal` (function, line 770) `int release_terminal(void)`
  - `terminal_new_session` (function, line 790) `int terminal_new_session(void)`
  - `terminal_detach_session` (function, line 806) `void terminal_detach_session(void)`
  - `terminal_vhangup_fd` (function, line 811) `int terminal_vhangup_fd(int fd)`
  - `terminal_vhangup` (function, line 816) `int terminal_vhangup(const char *tty)`
  - `vt_disallocate` (function, line 828) `int vt_disallocate(const char *tty_path)`
  - `vt_default_utf8` (function, line 863) `static int vt_default_utf8(void)`
  - `vt_reset_keyboard` (function, line 876) `static int vt_reset_keyboard(int fd)`
  - `terminal_reset_ioctl` (function, line 890) `static int terminal_reset_ioctl(int fd, bool switch_to_text)`
  - `terminal_reset_ansi_seq` (function, line 958) `int terminal_reset_ansi_seq(int fd)`
  - `reset_dev_console_fd` (function, line 991) `void reset_dev_console_fd(int fd, bool switch_to_text)`
  - `lock_dev_console` (function, line 1020) `int lock_dev_console(void)`
  - `make_console_stdio` (function, line 1037) `int make_console_stdio(void)`
  - `vtnr_from_tty_raw` (function, line 1064) `static int vtnr_from_tty_raw(const char *tty, unsigned *ret)`
  - `vtnr_from_tty` (function, line 1076) `int vtnr_from_tty(const char *tty)`
  - `tty_is_vc` (function, line 1091) `bool tty_is_vc(const char *tty)`
  - `tty_is_console` (function, line 1102) `bool tty_is_console(const char *tty)`
  - `resolve_dev_console` (function, line 1108) `int resolve_dev_console(char **ret)`
  - `get_kernel_consoles` (function, line 1169) `int get_kernel_consoles(char ***ret)`
  - `tty_is_vc_resolve` (function, line 1236) `bool tty_is_vc_resolve(const char *tty)`
  - `fd_columns` (function, line 1251) `int fd_columns(int fd)`
  - `getenv_columns` (function, line 1266) `int getenv_columns(void)`
  - `columns` (function, line 1281) `unsigned columns(void)`
  - `fd_lines` (function, line 1299) `int fd_lines(int fd)`
  - `lines` (function, line 1314) `unsigned lines(void)`
  - `terminal_set_size_fd` (function, line 1336) `int terminal_set_size_fd(int fd, const char *ident, unsigned rows, unsigned cols)`
  - `proc_cmdline_tty_size` (function, line 1374) `int proc_cmdline_tty_size(const char *tty, unsigned *ret_rows, unsigned *ret_cols)`
  - `columns_lines_cache_reset` (function, line 1427) `void columns_lines_cache_reset(int signum)`
  - `reset_terminal_feature_caches` (function, line 1431) `void reset_terminal_feature_caches(void)`
  - `on_tty` (function, line 1441) `bool on_tty(void)`
  - `getttyname_malloc` (function, line 1457) `int getttyname_malloc(int fd, char **ret)`
  - `getttyname_harder` (function, line 1474) `int getttyname_harder(int fd, char **ret)`
  - `get_ctty_devnr` (function, line 1489) `int get_ctty_devnr(pid_t pid, dev_t *ret)`
  - `get_ctty` (function, line 1526) `int get_ctty(pid_t pid, dev_t *ret_devnr, char **ret)`
  - `ptsname_malloc` (function, line 1587) `int ptsname_malloc(int fd, char **ret)`
  - `openpt_allocate` (function, line 1610) `int openpt_allocate(int flags, char **ret_peer_path)`
  - `ptsname_namespace` (function, line 1637) `static int ptsname_namespace(int pty, char **ret)`
  - `openpt_allocate_in_namespace` (function, line 1658) `int openpt_allocate_in_namespace(
                const PidRef *pidref,
                int flags...`
  - `on_dev_null` (function, line 1714) `static bool on_dev_null(void)`
  - `getenv_terminal_is_dumb` (function, line 1728) `bool getenv_terminal_is_dumb(void)`
  - `terminal_is_dumb` (function, line 1738) `bool terminal_is_dumb(void)`
  - `dev_console_colors_enabled` (function, line 1745) `bool dev_console_colors_enabled(void)`
  - `vt_restore` (function, line 1769) `int vt_restore(int fd)`
  - `vt_release` (function, line 1799) `int vt_release(int fd, bool restore)`
  - `get_log_colors` (function, line 1818) `void get_log_colors(int priority, const char **on, const char **off, const char **highlight)`
  - `terminal_set_cursor_position` (function, line 1856) `int terminal_set_cursor_position(int fd, unsigned row, unsigned column)`
  - `terminal_verify_same` (function, line 1865) `static int terminal_verify_same(int input_fd, int output_fd)`
  - `scan_cursor_position_response` (function, line 1908) `static int scan_cursor_position_response(
                CursorPositionContext *context,
       ...`
  - `terminal_get_cursor_position` (function, line 1976) `int terminal_get_cursor_position(
                int input_fd,
                int output_fd,
  ...`
  - `terminal_reset_defensive` (function, line 2087) `int terminal_reset_defensive(int fd, TerminalResetFlags flags)`
  - `terminal_reset_defensive_locked` (function, line 2108) `int terminal_reset_defensive_locked(int fd, TerminalResetFlags flags)`
  - `termios_disable_echo` (function, line 2118) `void termios_disable_echo(struct termios *termios)`
  - `scan_background_color_response` (function, line 2148) `static int scan_background_color_response(
                BackgroundColorContext *context,
     ...`
  - `get_default_background_color` (function, line 2271) `int get_default_background_color(double *ret_red, double *ret_green, double *ret_blue)`
  - `terminal_get_size_by_dsr` (function, line 2373) `int terminal_get_size_by_dsr(
                int input_fd,
                int output_fd,
      ...`
  - `scan_text_area_size_response` (function, line 2532) `static int scan_text_area_size_response(
                const char *buf,
                size_t ...`
  - `terminal_get_size_by_csi18` (function, line 2559) `int terminal_get_size_by_csi18(
                int input_fd,
                int output_fd,
    ...`
  - `terminal_fix_size` (function, line 2649) `int terminal_fix_size(int input_fd, int output_fd)`
  - `scan_terminfo_response` (function, line 2700) `static int scan_terminfo_response(
                const char *buf,
                size_t size,
...`
  - `terminal_get_terminfo_by_dcs` (function, line 2739) `int terminal_get_terminfo_by_dcs(int fd, char **ret_name)`
  - `have_terminfo_file` (function, line 2812) `int have_terminfo_file(const char *name)`
  - `query_term_for_tty` (function, line 2831) `int query_term_for_tty(const char *tty, char **ret_term)`
  - `terminal_is_pty_fd` (function, line 2863) `int terminal_is_pty_fd(int fd)`
  - `pty_open_peer` (function, line 2891) `int pty_open_peer(int fd, int mode)`
  - `CONSOLE_REPLY_WAIT_USEC` (macro, line 48)
  - `DEFAULT_ASK_REFRESH_USEC` (macro, line 173)
  - `CSI18_Q` (macro, line 2528)
  - `CSI18_Rp` (macro, line 2529)
  - `CSI18_R0` (macro, line 2530)
  - `CSI18_R1` (macro, line 2531)
  - `MAX_TERMINFO_LENGTH` (macro, line 2692)
  - `DCS_TERMINFO_Q` (macro, line 2695)
  - `DCS_TERMINFO_R0` (macro, line 2697)
  - `DCS_TERMINFO_R1` (macro, line 2698)

## src/basic/terminal-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `osc_char_is_valid` (function, line 163) `static inline bool osc_char_is_valid(char c)`
  - `vtnr_is_valid` (function, line 171) `static inline bool vtnr_is_valid(unsigned n)`
  - `ANSI_ERASE_TO_END_OF_LINE` (macro, line 7)
  - `ANSI_ERASE_TO_END_OF_SCREEN` (macro, line 10)
  - `ANSI_REVERSE_LINEFEED` (macro, line 13)
  - `ANSI_HOME_CLEAR` (macro, line 16)
  - `ANSI_WINDOW_TITLE_PUSH` (macro, line 19)
  - `ANSI_WINDOW_TITLE_POP` (macro, line 20)
  - `ANSI_DCS` (macro, line 23)
  - `ANSI_OSC` (macro, line 26)
  - `ANSI_ST` (macro, line 33)
  - `ask_string` (macro, line 93)
  - `FALLBACK_TERM` (macro, line 149)
  - `VTNR_MAX` (macro, line 169)

## src/basic/time-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `map_clock_id` (function, line 26) `static clockid_t map_clock_id(clockid_t c)`
  - `now` (function, line 46) `usec_t now(clockid_t clock_id)`
  - `now_nsec` (function, line 54) `nsec_t now_nsec(clockid_t clock_id)`
  - `dual_timestamp_now` (function, line 62) `dual_timestamp* dual_timestamp_now(dual_timestamp *ts)`
  - `triple_timestamp_now` (function, line 71) `triple_timestamp* triple_timestamp_now(triple_timestamp *ts)`
  - `map_clock_usec_raw` (function, line 81) `usec_t map_clock_usec_raw(usec_t from, usec_t from_base, usec_t to_base)`
  - `map_clock_usec` (function, line 108) `usec_t map_clock_usec(usec_t from, clockid_t from_clock, clockid_t to_clock)`
  - `dual_timestamp_from_realtime` (function, line 122) `dual_timestamp* dual_timestamp_from_realtime(dual_timestamp *ts, usec_t u)`
  - `triple_timestamp_from_realtime` (function, line 135) `triple_timestamp* triple_timestamp_from_realtime(triple_timestamp *ts, usec_t u)`
  - `triple_timestamp_from_boottime` (function, line 154) `triple_timestamp* triple_timestamp_from_boottime(triple_timestamp *ts, usec_t u)`
  - `dual_timestamp_from_monotonic` (function, line 173) `dual_timestamp* dual_timestamp_from_monotonic(dual_timestamp *ts, usec_t u)`
  - `dual_timestamp_from_boottime` (function, line 186) `dual_timestamp* dual_timestamp_from_boottime(dual_timestamp *ts, usec_t u)`
  - `triple_timestamp_by_clock` (function, line 202) `usec_t triple_timestamp_by_clock(triple_timestamp *ts, clockid_t clock)`
  - `timespec_load` (function, line 223) `usec_t timespec_load(const struct timespec *ts)`
  - `timespec_load_nsec` (function, line 237) `nsec_t timespec_load_nsec(const struct timespec *ts)`
  - `timespec_store` (function, line 249) `struct timespec *timespec_store(struct timespec *ts, usec_t u)`
  - `timespec_store_nsec` (function, line 265) `struct timespec *timespec_store_nsec(struct timespec *ts, nsec_t n)`
  - `timeval_load` (function, line 281) `usec_t timeval_load(const struct timeval *tv)`
  - `timeval_store` (function, line 295) `struct timeval *timeval_store(struct timeval *tv, usec_t u)`
  - `format_timestamp_style` (function, line 310) `char* format_timestamp_style(
                char *buf,
                size_t l,
              ...`
  - `format_timestamp_relative_full` (function, line 436) `char* format_timestamp_relative_full(char *buf, size_t l, usec_t t, clockid_t clock, bool implici...`
  - `format_timespan` (function, line 519) `char* format_timespan(char *buf, size_t l, usec_t t, usec_t accuracy)`
  - `FOREACH_ELEMENT` (function, line 554) `FOREACH_ELEMENT(i, table)`
  - `get_tzname` (function, line 625) `const char* get_tzname(bool dst)`
  - `parse_gmtoff` (function, line 633) `int parse_gmtoff(const char *t, long *ret)`
  - `parse_timestamp_impl` (function, line 720) `static int parse_timestamp_impl(
                const char *t,
                size_t max_len,
 ...`
  - `FOREACH_ELEMENT` (function, line 888) `FOREACH_ELEMENT(day, day_nr)`
  - `parse_timestamp` (function, line 1053) `int parse_timestamp(const char *t, usec_t *ret)`
  - `extract_multiplier` (function, line 1117) `static const char* extract_multiplier(const char *p, usec_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1157) `FOREACH_ELEMENT(i, table)`
  - `parse_time` (function, line 1168) `int parse_time(const char *t, usec_t *ret, usec_t default_unit)`
  - `parse_sec` (function, line 1259) `int parse_sec(const char *t, usec_t *ret)`
  - `parse_sec_fix_0` (function, line 1263) `int parse_sec_fix_0(const char *t, usec_t *ret)`
  - `parse_sec_def_infinity` (function, line 1278) `int parse_sec_def_infinity(const char *t, usec_t *ret)`
  - `extract_nsec_multiplier` (function, line 1290) `static const char* extract_nsec_multiplier(const char *p, nsec_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1333) `FOREACH_ELEMENT(i, table)`
  - `parse_nsec` (function, line 1344) `int parse_nsec(const char *t, nsec_t *ret)`
  - `get_timezones_from_zone1970_tab` (function, line 1438) `static int get_timezones_from_zone1970_tab(char ***ret)`
  - `get_timezones_from_tzdata_zi` (function, line 1483) `static int get_timezones_from_tzdata_zi(char ***ret)`
  - `get_timezones` (function, line 1539) `int get_timezones(char ***ret)`
  - `verify_timezone` (function, line 1566) `int verify_timezone(const char *name, int log_level)`
  - `reset_timezonep` (function, line 1627) `void reset_timezonep(char **p)`
  - `save_timezone` (function, line 1635) `char* save_timezone(void)`
  - `clock_supported` (function, line 1647) `bool clock_supported(clockid_t clock)`
  - `get_timezone` (function, line 1664) `int get_timezone(char **ret)`
  - `etc_localtime` (function, line 1686) `const char* etc_localtime(void)`
  - `mktime_or_timegm_usec` (function, line 1695) `int mktime_or_timegm_usec(
                struct tm *tm, /* input + normalized output */
       ...`
  - `localtime_or_gmtime_usec` (function, line 1725) `int localtime_or_gmtime_usec(
                usec_t t,
                bool utc,
               ...`
  - `sysconf_clock_ticks_cached` (function, line 1745) `static uint32_t sysconf_clock_ticks_cached(void)`
  - `usec_to_jiffies` (function, line 1759) `uint32_t usec_to_jiffies(usec_t u)`
  - `jiffies_to_usec` (function, line 1764) `usec_t jiffies_to_usec(uint32_t j)`
  - `usec_shift_clock` (function, line 1769) `usec_t usec_shift_clock(usec_t x, clockid_t from, clockid_t to)`
  - `in_utc_timezone` (function, line 1788) `bool in_utc_timezone(void)`
  - `usleep_safe` (function, line 1794) `int usleep_safe(usec_t usec)`
  - `time_change_fd` (function, line 1827) `int time_change_fd(void)`
  - `timestamp_style_from_string` (function, line 1883) `TimestampStyle timestamp_style_from_string(const char *s)`
  - `parse_calendar_date_full` (function, line 1895) `int parse_calendar_date_full(const char *s, bool allow_pre_epoch, usec_t *ret_usec, struct tm *re...`

## src/basic/time-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dual_timestamp` (struct, line 14)
  - `triple_timestamp` (struct, line 19)
  - `IN_SET` (function, line 89) `IN_SET(clock, CLOCK_REALTIME, CLOCK_REALTIME_ALARM, CLOCK_MONOTONIC)

#define TRIPLE_TIMESTAMP_HA...`
  - `dual_timestamp_is_set` (function, line 97) `static inline bool dual_timestamp_is_set(const dual_timestamp *ts)`
  - `triple_timestamp_is_set` (function, line 102) `static inline bool triple_timestamp_is_set(const triple_timestamp *ts)`
  - `format_timestamp_relative` (function, line 126) `_warn_unused_result_
static inline char* format_timestamp_relative(char *buf, size_t l, usec_t t)`
  - `format_timestamp_relative_monotonic` (function, line 131) `_warn_unused_result_
static inline char* format_timestamp_relative_monotonic(char *buf, size_t l,...`
  - `format_timestamp` (function, line 135) `_warn_unused_result_
static inline char* format_timestamp(char *buf, size_t l, usec_t t)`
  - `format_timestamp_relative` (function, line 146) `format_timestamp_relative((char[FORMAT_TIMESTAMP_RELATIVE_MAX])`
  - `format_timestamp_relative_monotonic` (function, line 148) `format_timestamp_relative_monotonic((char[FORMAT_TIMESTAMP_RELATIVE_MAX])`
  - `format_timestamp_style` (function, line 151) `format_timestamp_style((char[FORMAT_TIMESTAMP_MAX])`
  - `timezone_is_valid` (function, line 165) `static inline bool timezone_is_valid(const char *name, int log_level)`
  - `parse_calendar_date` (function, line 186) `static inline int parse_calendar_date(const char *s, usec_t *ret)`
  - `parse_birth_date` (function, line 197) `static inline int parse_birth_date(const char *s, struct tm *ret)`
  - `usec_add` (function, line 206) `static inline usec_t usec_add(usec_t a, usec_t b)`
  - `usec_sub_unsigned` (function, line 212) `static inline usec_t usec_sub_unsigned(usec_t timestamp, usec_t delta)`
  - `usec_sub_signed` (function, line 221) `static inline usec_t usec_sub_signed(usec_t timestamp, int64_t delta)`
  - `PRI_NSEC` (macro, line 8)
  - `PRI_USEC` (macro, line 10)
  - `NSEC_FMT` (macro, line 11)
  - `USEC_FMT` (macro, line 12)
  - `USEC_INFINITY` (macro, line 35)
  - `NSEC_INFINITY` (macro, line 37)
  - `MSEC_PER_SEC` (macro, line 38)
  - `USEC_PER_SEC` (macro, line 40)
  - `USEC_PER_MSEC` (macro, line 41)
  - `NSEC_PER_SEC` (macro, line 42)
  - `NSEC_PER_MSEC` (macro, line 43)
  - `NSEC_PER_USEC` (macro, line 44)
  - `USEC_PER_MINUTE` (macro, line 45)
  - `NSEC_PER_MINUTE` (macro, line 47)
  - `USEC_PER_HOUR` (macro, line 48)
  - `NSEC_PER_HOUR` (macro, line 49)
  - `USEC_PER_DAY` (macro, line 50)
  - `NSEC_PER_DAY` (macro, line 51)
  - `USEC_PER_WEEK` (macro, line 52)
  - `NSEC_PER_WEEK` (macro, line 53)
  - `USEC_PER_MONTH` (macro, line 54)
  - `NSEC_PER_MONTH` (macro, line 55)
  - `USEC_PER_YEAR` (macro, line 56)
  - `NSEC_PER_YEAR` (macro, line 57)
  - `FORMAT_TIMESTAMP_MAX` (macro, line 61)
  - `FORMAT_TIMESTAMP_RELATIVE_MAX` (macro, line 62)
  - `FORMAT_TIMESPAN_MAX` (macro, line 63)
  - `TIME_T_MAX` (macro, line 64)
  - `DUAL_TIMESTAMP_NULL` (macro, line 66)
  - `DUAL_TIMESTAMP_INFINITY` (macro, line 68)
  - `TRIPLE_TIMESTAMP_NULL` (macro, line 69)
  - `TIMESPEC_OMIT` (macro, line 70)
  - `DUAL_TIMESTAMP_HAS_CLOCK` (macro, line 87)
  - `TRIPLE_TIMESTAMP_HAS_CLOCK` (macro, line 90)
  - `TIMESPEC_STORE` (macro, line 115)
  - `TIMEVAL_STORE` (macro, line 120)
  - `FORMAT_TIMESTAMP` (macro, line 144)
  - `FORMAT_TIMESTAMP_RELATIVE` (macro, line 145)
  - `FORMAT_TIMESTAMP_RELATIVE_MONOTONIC` (macro, line 147)
  - `FORMAT_TIMESPAN` (macro, line 149)
  - `FORMAT_TIMESTAMP_STYLE` (macro, line 150)
  - `SAVE_TIMEZONE` (macro, line 171)
  - `BIRTH_DATE_UNSET` (macro, line 190)
  - `BIRTH_DATE_IS_SET` (macro, line 195)
  - `USEC_TIMESTAMP_FORMATTABLE_MAX_64BIT` (macro, line 238)
  - `USEC_TIMESTAMP_FORMATTABLE_MAX_32BIT` (macro, line 242)
  - `USEC_TIMESTAMP_FORMATTABLE_MAX` (macro, line 244)
  - `USEC_TIMESTAMP_FORMATTABLE_MAX` (macro, line 246)

## src/basic/tmpfile-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fopen_temporary_internal` (function, line 18) `static int fopen_temporary_internal(int dir_fd, const char *path, FILE **ret_file)`
  - `fopen_temporary_at` (function, line 45) `int fopen_temporary_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path)`
  - `fopen_temporary_child_at` (function, line 66) `int fopen_temporary_child_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path)`
  - `mkostemp_safe` (function, line 94) `int mkostemp_safe(char *pattern)`
  - `fmkostemp_safe` (function, line 99) `int fmkostemp_safe(char *pattern, const char *mode, FILE **ret_f)`
  - `unlink_tempfilep` (function, line 115) `void unlink_tempfilep(char (*p)[])`
  - `tempfn_build` (function, line 126) `static int tempfn_build(const char *p, const char *pre, const char *post, bool child, char **ret)`
  - `tempfn_xxxxxx` (function, line 190) `int tempfn_xxxxxx(const char *p, const char *extra, char **ret)`
  - `tempfn_random` (function, line 202) `int tempfn_random(const char *p, const char *extra, char **ret)`
  - `tempfn_random_child` (function, line 222) `int tempfn_random_child(const char *p, const char *extra, char **ret)`
  - `open_tmpfile_unlinkable` (function, line 246) `int open_tmpfile_unlinkable(const char *directory, int flags)`
  - `open_tmpfile_linkable_at` (function, line 277) `int open_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path)`
  - `fopen_tmpfile_linkable_at` (function, line 312) `int fopen_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path, FILE **...`
  - `link_tmpfile_at` (function, line 334) `int link_tmpfile_at(int fd, int dir_fd, const char *path, const char *target, LinkTmpfileFlags fl...`
  - `flink_tmpfile_at` (function, line 371) `int flink_tmpfile_at(FILE *f, int dir_fd, const char *path, const char *target, LinkTmpfileFlags ...`
  - `mkdtemp_malloc` (function, line 388) `int mkdtemp_malloc(const char *template, char **ret)`
  - `mkdtemp_open` (function, line 415) `int mkdtemp_open(const char *template, int flags, char **ret)`
  - `cleanup_tmpfile_data_done` (function, line 435) `void cleanup_tmpfile_data_done(struct cleanup_tmpfile_data *d)`

## src/basic/tmpfile-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cleanup_tmpfile_data` (struct, line 53)
  - `fopen_temporary` (function, line 7) `static inline int fopen_temporary(const char *path, FILE **ret_file, char **ret_path)`
  - `fopen_temporary_child` (function, line 12) `static inline int fopen_temporary_child(const char *path, FILE **ret_file, char **ret_path)`
  - `open_tmpfile_linkable` (function, line 27) `static inline int open_tmpfile_linkable(const char *target, int flags, char **ret_path)`
  - `fopen_tmpfile_linkable` (function, line 31) `static inline int fopen_tmpfile_linkable(const char *target, int flags, char **ret_path, FILE **r...`
  - `link_tmpfile` (function, line 41) `static inline int link_tmpfile(int fd, const char *path, const char *target, LinkTmpfileFlags flags)`
  - `flink_tmpfile` (function, line 45) `static inline int flink_tmpfile(FILE *f, const char *path, const char *target, LinkTmpfileFlags f...`
  - `_CLEANUP_TMPFILE_AT` (macro, line 58)
  - `CLEANUP_TMPFILE_AT` (macro, line 60)

## src/basic/uid-classification.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_alloc_uid` (function, line 24) `static int parse_alloc_uid(const char *path, const char *name, const char *t, uid_t *ret_uid)`
  - `read_login_defs` (function, line 38) `int read_login_defs(UGIDAllocationRange *ret_defs, const char *path, const char *root)`
  - `acquire_ugid_allocation_range` (function, line 94) `const UGIDAllocationRange *acquire_ugid_allocation_range(void)`
  - `uid_is_system` (function, line 116) `bool uid_is_system(uid_t uid)`
  - `gid_is_system` (function, line 123) `bool gid_is_system(gid_t gid)`
  - `uid_for_system_journal` (function, line 130) `bool uid_for_system_journal(uid_t uid)`

## src/basic/uid-classification.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UGIDAllocationRange` (struct, line 57)
  - `uid_is_greeter` (function, line 20) `static inline bool uid_is_greeter(uid_t uid)`
  - `uid_is_dynamic` (function, line 24) `static inline bool uid_is_dynamic(uid_t uid)`
  - `gid_is_dynamic` (function, line 28) `static inline bool gid_is_dynamic(gid_t gid)`
  - `uid_is_container` (function, line 32) `static inline bool uid_is_container(uid_t uid)`
  - `gid_is_container` (function, line 36) `static inline bool gid_is_container(gid_t gid)`
  - `uid_is_foreign` (function, line 40) `static inline bool uid_is_foreign(uid_t uid)`
  - `gid_is_foreign` (function, line 44) `static inline bool gid_is_foreign(gid_t gid)`
  - `uid_is_transient` (function, line 48) `static inline bool uid_is_transient(uid_t uid)`
  - `gid_is_transient` (function, line 52) `static inline bool gid_is_transient(gid_t gid)`
  - `CONTAINER_UID_MIN` (macro, line 11)
  - `CONTAINER_UID_MAX` (macro, line 12)
  - `FOREIGN_UID_MIN` (macro, line 15)
  - `FOREIGN_UID_MAX` (macro, line 16)

## src/basic/uid-range.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_range_free` (function, line 18) `UIDRange *uid_range_free(UIDRange *range)`
  - `uid_range_entry_intersect` (function, line 26) `static bool uid_range_entry_intersect(const UIDRangeEntry *a, const UIDRangeEntry *b)`
  - `uid_range_entry_compare` (function, line 33) `static int uid_range_entry_compare(const UIDRangeEntry *a, const UIDRangeEntry *b)`
  - `uid_range_coalesce` (function, line 46) `static void uid_range_coalesce(UIDRange *range)`
  - `uid_range_add_internal` (function, line 79) `int uid_range_add_internal(UIDRange **range, uid_t start, uid_t nr, bool coalesce)`
  - `uid_range_add_str_full` (function, line 118) `int uid_range_add_str_full(UIDRange **range, const char *s, bool coalesce)`
  - `uid_range_next_lower` (function, line 132) `int uid_range_next_lower(const UIDRange *range, uid_t *uid)`
  - `uid_range_covers` (function, line 165) `bool uid_range_covers(const UIDRange *range, uid_t start, uid_t nr)`
  - `uid_map_read_one` (function, line 183) `int uid_map_read_one(FILE *f, uid_t *ret_base, uid_t *ret_shift, uid_t *ret_range)`
  - `uid_range_size` (function, line 209) `unsigned uid_range_size(const UIDRange *range)`
  - `uid_range_is_empty` (function, line 221) `bool uid_range_is_empty(const UIDRange *range)`
  - `uid_range_load_userns_full` (function, line 233) `int uid_range_load_userns_full(const char *path, UIDRangeUsernsMode mode, bool coalesce, UIDRange...`
  - `uid_range_load_userns_by_fd_full` (function, line 290) `int uid_range_load_userns_by_fd_full(int userns_fd, UIDRangeUsernsMode mode, bool coalesce, UIDRa...`
  - `uid_range_overlaps` (function, line 316) `bool uid_range_overlaps(const UIDRange *range, uid_t start, uid_t nr)`
  - `uid_range_clip` (function, line 336) `int uid_range_clip(UIDRange *range, uid_t min, uid_t max)`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(e, range->entries, range->n_entries)`
  - `uid_range_partition` (function, line 367) `int uid_range_partition(UIDRange *range, uid_t size)`
  - `uid_range_copy` (function, line 406) `int uid_range_copy(const UIDRange *range, UIDRange **ret)`
  - `uid_range_remove` (function, line 430) `int uid_range_remove(UIDRange *range, uid_t start, uid_t size)`
  - `uid_range_translate` (function, line 503) `int uid_range_translate(const UIDRange *outside, const UIDRange *inside, uid_t uid, uid_t *ret)`
  - `uid_range_translate_userns_fd` (function, line 534) `int uid_range_translate_userns_fd(int userns_fd, UIDRangeUsernsMode mode, uid_t uid, uid_t *ret)`
  - `uid_range_equal` (function, line 555) `bool uid_range_equal(const UIDRange *a, const UIDRange *b)`
  - `uid_map_search_root` (function, line 575) `int uid_map_search_root(pid_t pid, UIDRangeUsernsMode mode, uid_t *ret)`
  - `uid_range_base` (function, line 609) `uid_t uid_range_base(const UIDRange *range)`

## src/basic/uid-range.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UIDRangeEntry` (struct, line 6)
  - `UIDRange` (struct, line 10)
  - `uid_range_add` (function, line 19) `static inline int uid_range_add(UIDRange **range, uid_t start, uid_t nr)`
  - `uid_range_add_str` (function, line 23) `static inline int uid_range_add_str(UIDRange **range, const char *s)`
  - `uid_range_contains` (function, line 30) `static inline bool uid_range_contains(const UIDRange *range, uid_t uid)`
  - `uid_range_entries` (function, line 35) `static inline size_t uid_range_entries(const UIDRange *range)`
  - `uid_range_load_userns` (function, line 55) `static inline int uid_range_load_userns(const char *path, UIDRangeUsernsMode mode, UIDRange **ret)`
  - `uid_range_load_userns_by_fd` (function, line 59) `static inline int uid_range_load_userns_by_fd(int userns_fd, UIDRangeUsernsMode mode, UIDRange **...`

## src/basic/umask-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `umaskp` (function, line 7) `static inline void umaskp(mode_t *u)`
  - `_cleanup_umask_` (macro, line 11)
  - `WITH_UMASK` (macro, line 20)
  - `BLOCK_WITH_UMASK` (macro, line 25)

## src/basic/unaligned.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unaligned_read_be16` (function, line 10) `static inline uint16_t unaligned_read_be16(const void *_u)`
  - `__attribute__` (function, line 12) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_be32` (function, line 16) `static inline uint32_t unaligned_read_be32(const void *_u)`
  - `__attribute__` (function, line 18) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_be64` (function, line 22) `static inline uint64_t unaligned_read_be64(const void *_u)`
  - `__attribute__` (function, line 24) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be16` (function, line 28) `static inline void unaligned_write_be16(void *_u, uint16_t a)`
  - `__attribute__` (function, line 30) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be32` (function, line 34) `static inline void unaligned_write_be32(void *_u, uint32_t a)`
  - `__attribute__` (function, line 36) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be64` (function, line 40) `static inline void unaligned_write_be64(void *_u, uint64_t a)`
  - `__attribute__` (function, line 42) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le16` (function, line 48) `static inline uint16_t unaligned_read_le16(const void *_u)`
  - `__attribute__` (function, line 50) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le32` (function, line 54) `static inline uint32_t unaligned_read_le32(const void *_u)`
  - `__attribute__` (function, line 56) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le64` (function, line 60) `static inline uint64_t unaligned_read_le64(const void *_u)`
  - `__attribute__` (function, line 62) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le16` (function, line 66) `static inline void unaligned_write_le16(void *_u, uint16_t a)`
  - `__attribute__` (function, line 68) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le32` (function, line 72) `static inline void unaligned_write_le32(void *_u, uint32_t a)`
  - `__attribute__` (function, line 74) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le64` (function, line 78) `static inline void unaligned_write_le64(void *_u, uint64_t a)`
  - `__attribute__` (function, line 80) `struct __attribute__((__packed__, __may_alias__))`

## src/basic/unit-def.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_dbus_path_from_name` (function, line 10) `char* unit_dbus_path_from_name(const char *name)`
  - `unit_name_from_dbus_path` (function, line 22) `int unit_name_from_dbus_path(const char *path, char **name)`
  - `unit_dbus_interface_from_type` (function, line 38) `const char* unit_dbus_interface_from_type(UnitType t)`
  - `unit_dbus_interface_from_name` (function, line 62) `const char* unit_dbus_interface_from_name(const char *name)`
  - `freezer_state_finish` (function, line 137) `FreezerState freezer_state_finish(FreezerState state)`
  - `freezer_state_objective` (function, line 144) `FreezerState freezer_state_objective(FreezerState state)`
  - `unit_types_list` (function, line 347) `void unit_types_list(void)`
  - `unit_active_state_to_glyph` (function, line 386) `Glyph unit_active_state_to_glyph(UnitActiveState state)`

## src/basic/unit-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/basic/unit-name.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_name_is_valid` (function, line 35) `bool unit_name_is_valid(const char *n, UnitNameFlags flags)`
  - `unit_prefix_is_valid` (function, line 83) `bool unit_prefix_is_valid(const char *p)`
  - `unit_instance_is_valid` (function, line 93) `bool unit_instance_is_valid(const char *i)`
  - `unit_suffix_is_valid` (function, line 107) `bool unit_suffix_is_valid(const char *s)`
  - `unit_name_to_prefix` (function, line 120) `int unit_name_to_prefix(const char *n, char **ret)`
  - `unit_name_to_instance` (function, line 144) `UnitNameFlags unit_name_to_instance(const char *n, char **ret)`
  - `unit_name_to_prefix_and_instance` (function, line 176) `int unit_name_to_prefix_and_instance(const char *n, char **ret)`
  - `unit_name_to_type` (function, line 198) `UnitType unit_name_to_type(const char *n)`
  - `unit_name_change_suffix` (function, line 211) `int unit_name_change_suffix(const char *n, const char *suffix, char **ret)`
  - `unit_name_build` (function, line 245) `int unit_name_build(const char *prefix, const char *instance, const char *suffix, char **ret)`
  - `unit_name_build_from_type` (function, line 262) `int unit_name_build_from_type(const char *prefix, const char *instance, UnitType type, char **ret)`
  - `do_escape_char` (function, line 294) `static char *do_escape_char(char c, char *t)`
  - `do_escape` (function, line 305) `static char *do_escape(const char *f, char *t)`
  - `unit_name_escape` (function, line 327) `char* unit_name_escape(const char *f)`
  - `unit_name_unescape` (function, line 342) `int unit_name_unescape(const char *f, char **ret)`
  - `unit_name_path_escape` (function, line 382) `int unit_name_path_escape(const char *f, char **ret)`
  - `unit_name_path_unescape` (function, line 411) `int unit_name_path_unescape(const char *f, char **ret)`
  - `unit_name_replace_instance_full` (function, line 450) `int unit_name_replace_instance_full(
                const char *original,
                const ...`
  - `unit_name_template` (function, line 495) `int unit_name_template(const char *f, char **ret)`
  - `unit_name_is_hashed` (function, line 521) `bool unit_name_is_hashed(const char *name)`
  - `unit_name_hash_long` (function, line 543) `int unit_name_hash_long(const char *name, char **ret)`
  - `unit_name_from_path` (function, line 583) `int unit_name_from_path(const char *path, const char *suffix, char **ret)`
  - `unit_name_from_path_instance` (function, line 622) `int unit_name_from_path_instance(const char *prefix, const char *path, const char *suffix, char *...`
  - `unit_name_to_path` (function, line 656) `int unit_name_to_path(const char *name, char **ret)`
  - `do_escape_mangle` (function, line 672) `static bool do_escape_mangle(const char *f, bool allow_globs, char *t)`
  - `unit_name_mangle_with_suffix` (function, line 708) `int unit_name_mangle_with_suffix(
                const char *name,
                const char *o...`
  - `slice_build_parent_slice` (function, line 792) `int slice_build_parent_slice(const char *slice, char **ret)`
  - `slice_build_subslice` (function, line 819) `int slice_build_subslice(const char *slice, const char *name, char **ret)`
  - `slice_name_is_valid` (function, line 850) `bool slice_name_is_valid(const char *name)`
  - `unit_name_prefix_equal` (function, line 888) `bool unit_name_prefix_equal(const char *a, const char *b)`
  - `VALID_CHARS` (macro, line 19)
  - `VALID_CHARS_WITH_AT` (macro, line 24)
  - `VALID_CHARS_GLOB` (macro, line 29)
  - `LONG_UNIT_NAME_HASH_KEY` (macro, line 32)
  - `UNIT_NAME_HASH_LENGTH_CHARS` (macro, line 34)

## src/basic/unit-name.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_name_classify` (function, line 23) `static inline UnitNameFlags unit_name_classify(const char *n)`
  - `unit_name_replace_instance` (function, line 45) `static inline int unit_name_replace_instance(const char *original, const char *instance, char **ret)`
  - `unit_name_mangle` (function, line 64) `static inline int unit_name_mangle(const char *name, UnitNameMangle flags, char **ret)`
  - `UNIT_NAME_MAX` (macro, line 5)

## src/basic/user-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_is_valid` (function, line 50) `bool uid_is_valid(uid_t uid)`
  - `parse_uid` (function, line 65) `int parse_uid(const char *s, uid_t *ret)`
  - `parse_uid_range` (function, line 96) `int parse_uid_range(const char *s, uid_t *ret_lower, uid_t *ret_upper)`
  - `getlogname_malloc` (function, line 136) `char* getlogname_malloc(void)`
  - `getusername_malloc` (function, line 148) `char* getusername_malloc(void)`
  - `is_nologin_shell` (function, line 158) `bool is_nologin_shell(const char *shell)`
  - `shell_is_placeholder` (function, line 176) `bool shell_is_placeholder(const char *shell)`
  - `default_root_shell_at` (function, line 180) `const char* default_root_shell_at(int rfd)`
  - `default_root_shell` (function, line 196) `const char* default_root_shell(const char *root)`
  - `synthesize_user_creds` (function, line 206) `static int synthesize_user_creds(
                const char **username,
                uid_t *r...`
  - `get_user_creds` (function, line 253) `int get_user_creds(
                const char **username,
                uid_t *ret_uid, gid_t ...`
  - `synthesize_group_creds` (function, line 354) `static int synthesize_group_creds(
                const char **groupname,
                gid_t ...`
  - `get_group_creds` (function, line 383) `int get_group_creds(const char **groupname, gid_t *ret_gid, UserCredsFlags flags)`
  - `uid_to_name` (function, line 442) `char* uid_to_name(uid_t uid)`
  - `gid_to_name` (function, line 466) `char* gid_to_name(gid_t gid)`
  - `gid_list_has` (function, line 489) `static bool gid_list_has(const gid_t *list, size_t size, gid_t val)`
  - `in_gid` (function, line 499) `int in_gid(gid_t gid)`
  - `in_group` (function, line 519) `int in_group(const char *name)`
  - `merge_gid_lists` (function, line 530) `int merge_gid_lists(const gid_t *list1, size_t size1, const gid_t *list2, size_t size2, gid_t **ret)`
  - `getgroups_alloc` (function, line 552) `int getgroups_alloc(gid_t **ret)`
  - `get_home_dir` (function, line 591) `int get_home_dir(char **ret)`
  - `get_shell` (function, line 628) `int get_shell(char **ret)`
  - `fully_set_uid_gid` (function, line 665) `int fully_set_uid_gid(uid_t uid, gid_t gid, const gid_t supplementary_gids[], size_t n_supplement...`
  - `take_etc_passwd_lock` (function, line 687) `int take_etc_passwd_lock(const char *root)`
  - `valid_user_group_name` (function, line 714) `bool valid_user_group_name(const char *u, ValidUserFlags flags)`
  - `valid_gecos` (function, line 830) `bool valid_gecos(const char *d)`
  - `mangle_gecos` (function, line 848) `char* mangle_gecos(const char *d)`
  - `valid_home` (function, line 879) `bool valid_home(const char *p)`
  - `valid_shell` (function, line 905) `bool valid_shell(const char *p)`
  - `maybe_setgroups` (function, line 916) `int maybe_setgroups(size_t size, const gid_t *list)`
  - `synthesize_nobody` (function, line 951) `bool synthesize_nobody(void)`
  - `putpwent_sane` (function, line 967) `int putpwent_sane(const struct passwd *pw, FILE *stream)`
  - `putspent_sane` (function, line 978) `int putspent_sane(const struct spwd *sp, FILE *stream)`
  - `putgrent_sane` (function, line 989) `int putgrent_sane(const struct group *gr, FILE *stream)`
  - `putsgent_sane` (function, line 1002) `int putsgent_sane(const struct sgrp *sg, FILE *stream)`
  - `fgetpwent_sane` (function, line 1013) `int fgetpwent_sane(FILE *stream, struct passwd **pw)`
  - `fgetspent_sane` (function, line 1026) `int fgetspent_sane(FILE *stream, struct spwd **sp)`
  - `fgetgrent_sane` (function, line 1039) `int fgetgrent_sane(FILE *stream, struct group **gr)`
  - `fgetsgent_sane` (function, line 1054) `int fgetsgent_sane(FILE *stream, struct sgrp **sg)`
  - `is_this_me` (function, line 1067) `int is_this_me(const char *username)`
  - `get_home_root` (function, line 1080) `const char* get_home_root(void)`
  - `getpw_buffer_size` (function, line 1091) `static size_t getpw_buffer_size(void)`
  - `errno_is_user_doesnt_exist` (function, line 1096) `static bool errno_is_user_doesnt_exist(int error)`
  - `getpwnam_malloc` (function, line 1102) `int getpwnam_malloc(const char *name, struct passwd **ret)`
  - `getpwuid_malloc` (function, line 1146) `int getpwuid_malloc(uid_t uid, struct passwd **ret)`
  - `getgr_buffer_size` (function, line 1185) `static size_t getgr_buffer_size(void)`
  - `getgrnam_malloc` (function, line 1190) `int getgrnam_malloc(const char *name, struct group **ret)`
  - `getgrgid_malloc` (function, line 1229) `int getgrgid_malloc(gid_t gid, struct group **ret)`
  - `DEFINE_STRERROR_ACCOUNT` (macro, line 30)

## src/basic/user-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ERRNO_IS_NEG_BAD_ACCOUNT` (function, line 28) `static inline bool ERRNO_IS_NEG_BAD_ACCOUNT(intmax_t r)`
  - `gid_is_valid` (function, line 37) `static inline bool gid_is_valid(gid_t gid)`
  - `parse_gid` (function, line 44) `static inline int parse_gid(const char *s, gid_t *ret_gid)`
  - `reset_uid_gid` (function, line 81) `static inline int reset_uid_gid(void)`
  - `hashed_password_is_locked_or_invalid` (function, line 147) `static inline bool hashed_password_is_locked_or_invalid(const char *password)`
  - `HOME_UID_MIN` (macro, line 16)
  - `HOME_UID_MAX` (macro, line 17)
  - `MAP_UID_MIN` (macro, line 20)
  - `MAP_UID_MAX` (macro, line 21)
  - `STRERROR_USER` (macro, line 25)
  - `STRERROR_GROUP` (macro, line 27)
  - `UID_INVALID` (macro, line 86)
  - `GID_INVALID` (macro, line 88)
  - `UID_NOBODY` (macro, line 89)
  - `GID_NOBODY` (macro, line 91)
  - `UID_MAPPED_ROOT` (macro, line 103)
  - `GID_MAPPED_ROOT` (macro, line 104)
  - `ETC_PASSWD_LOCK_FILENAME` (macro, line 105)
  - `ETC_PASSWD_LOCK_PATH` (macro, line 107)
  - `PTR_TO_UID` (macro, line 111)
  - `UID_TO_PTR` (macro, line 112)
  - `PTR_TO_GID` (macro, line 113)
  - `GID_TO_PTR` (macro, line 115)
  - `PASSWORD_LOCKED_AND_INVALID` (macro, line 153)
  - `PASSWORD_SEE_SHADOW` (macro, line 156)
  - `PASSWORD_NONE` (macro, line 159)
  - `PASSWORD_UNPROVISIONED` (macro, line 164)

## src/basic/utf8.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.0-or-later
- Language: c
- Symbols:
  - `unichar_is_control` (function, line 29) `static bool unichar_is_control(char32_t ch)`
  - `utf8_encoded_expected_len` (function, line 43) `static size_t utf8_encoded_expected_len(uint8_t c)`
  - `utf8_encoded_to_unichar` (function, line 61) `int utf8_encoded_to_unichar(const char *str, char32_t *ret_unichar)`
  - `utf8_is_printable_newline` (function, line 103) `bool utf8_is_printable_newline(const char* str, size_t length, bool allow_newline)`
  - `utf8_is_valid_n` (function, line 127) `char* utf8_is_valid_n(const char *str, size_t len_bytes)`
  - `utf8_escape_invalid` (function, line 150) `char* utf8_escape_invalid(const char *str)`
  - `utf8_char_console_width` (function, line 176) `int utf8_char_console_width(const char *str)`
  - `utf8_escape_non_printable_full` (function, line 192) `char* utf8_escape_non_printable_full(const char *str, size_t console_width, bool force_ellipsis)`
  - `ascii_is_valid_n` (function, line 268) `char* ascii_is_valid_n(const char *str, size_t len)`
  - `utf8_to_ascii` (function, line 281) `int utf8_to_ascii(const char *str, char replacement_char, char **ret)`
  - `utf16_to_utf8` (function, line 356) `char* utf16_to_utf8(const char16_t *s, size_t length /* bytes! */)`
  - `utf16_encode_unichar` (function, line 420) `size_t utf16_encode_unichar(char16_t *out, char32_t c)`
  - `utf8_to_utf16` (function, line 442) `char16_t *utf8_to_utf16(const char *s, size_t length)`
  - `char16_strlen` (function, line 490) `size_t char16_strlen(const char16_t *s)`
  - `char16_strsize` (function, line 501) `size_t char16_strsize(const char16_t *s)`
  - `utf8_unichar_to_encoded_len` (function, line 507) `static int utf8_unichar_to_encoded_len(char32_t unichar)`
  - `utf8_encoded_valid_unichar` (function, line 524) `int utf8_encoded_valid_unichar(const char *str, size_t length /* bytes */)`
  - `utf8_n_codepoints` (function, line 565) `size_t utf8_n_codepoints(const char *str)`
  - `utf8_console_width` (function, line 584) `size_t utf8_console_width(const char *str)`
  - `utf8_last_length` (function, line 607) `size_t utf8_last_length(const char *s, size_t n)`

## src/basic/utf8.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `utf8_is_valid` (function, line 12) `static inline char* utf8_is_valid(const char *str)`
  - `ascii_is_valid` (function, line 17) `static inline char* ascii_is_valid(const char *str)`
  - `utf8_escape_non_printable` (function, line 28) `static inline char* utf8_escape_non_printable(const char *str)`
  - `utf16_is_surrogate` (function, line 43) `static inline bool utf16_is_surrogate(char16_t c)`
  - `utf16_is_trailing_surrogate` (function, line 47) `static inline bool utf16_is_trailing_surrogate(char16_t c)`
  - `utf16_surrogate_pair_to_unichar` (function, line 51) `static inline char32_t utf16_surrogate_pair_to_unichar(char16_t lead, char16_t trail)`
  - `UTF8_REPLACEMENT_CHARACTER` (macro, line 5)
  - `UTF8_BYTE_ORDER_MARK` (macro, line 7)
  - `utf8_is_printable` (macro, line 24)

## src/basic/virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cpuid_table_entry` (struct, line 837)
  - `detect_vm_cpuid` (function, line 31) `static Virtualization detect_vm_cpuid(void)`
  - `detect_vm_device_tree` (function, line 98) `static Virtualization detect_vm_device_tree(void)`
  - `FOREACH_DIRENT` (function, line 119) `FOREACH_DIRENT(de, dir, return log_debug_errno(errno, "Failed to enumerate /proc/device-tree/ con...`
  - `detect_vm_dmi_vendor` (function, line 163) `static Virtualization detect_vm_dmi_vendor(void)`
  - `STRV_FOREACH` (function, line 197) `STRV_FOREACH(vendor, dmi_vendors)`
  - `FOREACH_ELEMENT` (function, line 206) `FOREACH_ELEMENT(dmi_vendor, dmi_vendor_table)
                        if (startswith(s, dmi_vendo...`
  - `detect_vm_smbios` (function, line 216) `static int detect_vm_smbios(void)`
  - `detect_vm_dmi` (function, line 253) `static Virtualization detect_vm_dmi(void)`
  - `detect_vm_xen_dom0` (function, line 308) `static int detect_vm_xen_dom0(void)`
  - `detect_vm_xen` (function, line 357) `static Virtualization detect_vm_xen(void)`
  - `detect_vm_hypervisor` (function, line 368) `static Virtualization detect_vm_hypervisor(void)`
  - `detect_vm_uml` (function, line 386) `static Virtualization detect_vm_uml(void)`
  - `detect_vm_zvm` (function, line 425) `static Virtualization detect_vm_zvm(void)`
  - `detect_vm` (function, line 450) `Virtualization detect_vm(void)`
  - `running_in_pidns` (function, line 595) `static int running_in_pidns(void)`
  - `detect_container_files` (function, line 605) `static Virtualization detect_container_files(void)`
  - `FOREACH_ELEMENT` (function, line 618) `FOREACH_ELEMENT(file, container_file_table)`
  - `detect_container` (function, line 631) `Virtualization detect_container(void)`
  - `detect_virtualization` (function, line 779) `Virtualization detect_virtualization(void)`
  - `running_in_userns` (function, line 789) `int running_in_userns(void)`
  - `running_in_chroot` (function, line 799) `int running_in_chroot(void)`
  - `given_flag_in_set` (function, line 910) `static bool given_flag_in_set(const char *flag, const struct cpuid_table_entry *set, size_t set_s...`
  - `real_has_cpu_with_flag` (function, line 919) `static bool real_has_cpu_with_flag(const char *flag)`
  - `has_cpu_with_flag` (function, line 951) `bool has_cpu_with_flag(const char *flag)`
  - `XENFEAT_dom0` (macro, line 304)
  - `PATH_FEATURES` (macro, line 306)

## src/basic/virt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VIRTUALIZATION_IS_VM` (function, line 49) `static inline bool VIRTUALIZATION_IS_VM(Virtualization x)`
  - `VIRTUALIZATION_IS_CONTAINER` (function, line 53) `static inline bool VIRTUALIZATION_IS_CONTAINER(Virtualization x)`

## src/basic/xattr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_and_maybe_pin_inode` (function, line 22) `static int normalize_and_maybe_pin_inode(
                int *fd,
                const char **p...`
  - `getxattr_pinned_internal` (function, line 74) `static ssize_t getxattr_pinned_internal(
                int fd,
                const char *path...`
  - `getxattr_at_malloc` (function, line 104) `int getxattr_at_malloc(
                int fd,
                const char *path,
               ...`
  - `getxattr_at_bool` (function, line 176) `int getxattr_at_bool(int fd, const char *path, const char *name, int at_flags)`
  - `getxattr_at_strv` (function, line 187) `int getxattr_at_strv(int fd, const char *path, const char *name, int at_flags, char ***ret_strv)`
  - `listxattr_pinned_internal` (function, line 206) `static int listxattr_pinned_internal(
                int fd,
                const char *path,
 ...`
  - `listxattr_at_malloc` (function, line 238) `int listxattr_at_malloc(int fd, const char *path, int at_flags, char **ret)`
  - `xsetxattr_full` (function, line 284) `int xsetxattr_full(
                int fd,
                const char *path,
                int...`
  - `xsetxattr_strv` (function, line 340) `int xsetxattr_strv(int fd, const char *path, int at_flags, const char *name, char * const *l)`
  - `xremovexattr` (function, line 354) `int xremovexattr(int fd, const char *path, int at_flags, const char *name)`
  - `parse_crtime` (function, line 391) `static int parse_crtime(le64_t le, usec_t *ret)`
  - `getcrtime_at` (function, line 407) `int getcrtime_at(
                int fd,
                const char *path,
                int a...`
  - `fd_setcrtime` (function, line 467) `int fd_setcrtime(int fd, usec_t usec)`
  - `xattr_is_acl` (function, line 481) `bool xattr_is_acl(const char *name)`
  - `xattr_is_selinux` (function, line 488) `bool xattr_is_selinux(const char *name)`

## src/basic/xattr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `getxattr_malloc` (function, line 7) `static inline int getxattr_malloc(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `lgetxattr_malloc` (function, line 10) `static inline int lgetxattr_malloc(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `fgetxattr_malloc` (function, line 13) `static inline int fgetxattr_malloc(int fd, const char *name, char **ret, size_t *ret_size)`
  - `listxattr_malloc` (function, line 21) `static inline int listxattr_malloc(const char *path, char **ret)`
  - `llistxattr_malloc` (function, line 24) `static inline int llistxattr_malloc(const char *path, char **ret)`
  - `flistxattr_malloc` (function, line 27) `static inline int flistxattr_malloc(int fd, char **ret)`
  - `xsetxattr` (function, line 39) `static inline int xsetxattr(
                int fd,
                const char *path,
          ...`
  - `fd_getcrtime` (function, line 54) `static inline int fd_getcrtime(int fd, usec_t *ret)`
