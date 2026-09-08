# Subsystem: musl

## src/libc/musl/crypt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_crypt_preferred_method` (function, line 11) `const char* missing_crypt_preferred_method(void)`
  - `missing_crypt_gensalt_ra` (function, line 15) `char* missing_crypt_gensalt_ra(const char *prefix, unsigned long count, const char *rbytes, int n...`
  - `missing_crypt_ra` (function, line 64) `char* missing_crypt_ra(const char *phrase, const char *setting, void **data, int *size)`
  - `static_assert` (function, line 22) `static_assert(sizeof(table) == 64U + 1U);`
- Depends on: `src/include/musl/crypt.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/libc/musl/getopt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `shift` (function, line 9) `static void shift(char * const *argv, int start, int end)`
  - `exchange` (function, line 19) `static void exchange(int argc, char * const *argv)`
  - `getopt_long_fix` (function, line 54) `int getopt_long_fix(
                int argc,
                char * const *argv,
              ...`
  - `getopt_fix` (function, line 97) `int getopt_fix(int argc, char * const *argv, const char *optstring)`
- Depends on: `src/include/musl/getopt.h`, `src/include/musl/string.h`

## src/libc/musl/printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `state` (enum, line 56)
  - `type` (enum, line 68)
  - `consume_nonarg` (function, line 8) `static const char* consume_nonarg(const char *fmt)`
  - `consume_num` (function, line 16) `static const char* consume_num(const char *fmt)`
  - `consume_argn` (function, line 22) `static const char* consume_argn(const char *fmt, size_t *arg)`
  - `consume_flags` (function, line 38) `static const char* consume_flags(const char *fmt)`
  - `parse_printf_format` (function, line 177) `size_t parse_printf_format(const char *fmt, size_t n, int *types)`
  - `memset` (function, line 181) `memset(types, 0, n);`
  - `S` (macro, line 120) `#define S(x)`
  - `E` (macro, line 122) `#define E(x)`
- Depends on: `src/include/musl/printf.h`, `src/include/musl/string.h`, `src/include/uapi/linux/limits.h`

## src/libc/musl/stdio.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_renameat2` (function, line 10) `int missing_renameat2(int __oldfd, const char *__old, int __newfd, const char *__new, unsigned __...`
  - `syscall` (function, line 11) `return syscall(__NR_renameat2, __oldfd, __old, __newfd, __new, __flags);`
  - `func` (function, line 22) `return func(c, stream);`
  - `DEFINE_PUT` (function, line 41) `DEFINE_PUT(putc);`
  - `DEFINE_PUT` (macro, line 14) `#define DEFINE_PUT(func)`
  - `DEFINE_FPUTS` (macro, line 24) `#define DEFINE_FPUTS(func)`
- Depends on: `src/include/musl/stdio.h`, `src/include/override/sys/syscall.h`

## src/libc/musl/stdlib.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strtoll_fallback` (function, line 7) `long long strtoll_fallback(const char *nptr, char **endptr, int base)`
  - `strtoll` (function, line 18) `return strtoll(nptr, endptr, base);`
- Depends on: `src/include/musl/stdlib.h`

## src/libc/musl/string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strerror_r_gnu` (function, line 15) `char* strerror_r_gnu(int errnum, char *buf, size_t buflen)`
  - `snprintf` (function, line 40) `fallback: snprintf(buf, buflen, "Unknown error %i", errnum);`
  - `ERRNO_MAX` (macro, line 8) `#define ERRNO_MAX`
  - `ERRNO_BUF_LEN` (macro, line 11) `#define ERRNO_BUF_LEN`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/string.h`

## src/libc/musl/unistd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_close_range` (function, line 5) `int missing_close_range(unsigned first_fd, unsigned end_fd, unsigned flags)`
  - `missing_execveat` (function, line 12) `int missing_execveat(int dirfd, const char *pathname, char * const argv[], char * const envp[], i...`
  - `syscall` (function, line 10) `return syscall(__NR_close_range, first_fd, end_fd, flags);`
- Depends on: `src/include/override/sys/syscall.h`
