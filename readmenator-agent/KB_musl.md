# Subsystem: musl

## src/libc/musl/crypt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_crypt_preferred_method` (function, line 12) `const char* missing_crypt_preferred_method(void)`
  - `missing_crypt_gensalt_ra` (function, line 16) `char* missing_crypt_gensalt_ra(const char *prefix, unsigned long count, const char *rbytes, int n...`
  - `missing_crypt_ra` (function, line 65) `char* missing_crypt_ra(const char *phrase, const char *setting, void **data, int *size)`
- Depends on: `src/include/musl/crypt.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/libc/musl/getopt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `shift` (function, line 10) `static void shift(char * const *argv, int start, int end)`
  - `exchange` (function, line 20) `static void exchange(int argc, char * const *argv)`
  - `getopt_long_fix` (function, line 55) `int getopt_long_fix(
                int argc,
                char * const *argv,
              ...`
  - `getopt_fix` (function, line 98) `int getopt_fix(int argc, char * const *argv, const char *optstring)`
- Depends on: `src/include/musl/getopt.h`, `src/include/musl/string.h`

## src/libc/musl/printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `state` (enum, line 56)
  - `type` (enum, line 68)
  - `consume_nonarg` (function, line 9) `static const char* consume_nonarg(const char *fmt)`
  - `consume_num` (function, line 17) `static const char* consume_num(const char *fmt)`
  - `consume_argn` (function, line 23) `static const char* consume_argn(const char *fmt, size_t *arg)`
  - `consume_flags` (function, line 39) `static const char* consume_flags(const char *fmt)`
  - `parse_printf_format` (function, line 178) `size_t parse_printf_format(const char *fmt, size_t n, int *types)`
  - `S` (macro, line 121) `#define S(x)`
  - `E` (macro, line 122) `#define E(x)`
- Depends on: `src/include/musl/printf.h`, `src/include/musl/string.h`, `src/include/uapi/linux/limits.h`

## src/libc/musl/stdio.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_renameat2` (function, line 10) `int missing_renameat2(int __oldfd, const char *__old, int __newfd, const char *__new, unsigned __...`
  - `DEFINE_PUT` (macro, line 15) `#define DEFINE_PUT(func)`
  - `DEFINE_FPUTS` (macro, line 25) `#define DEFINE_FPUTS(func)`
- Depends on: `src/include/musl/stdio.h`, `src/include/override/sys/syscall.h`

## src/libc/musl/stdlib.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strtoll_fallback` (function, line 8) `long long strtoll_fallback(const char *nptr, char **endptr, int base)`
- Depends on: `src/include/musl/stdlib.h`

## src/libc/musl/string.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strerror_r_gnu` (function, line 16) `char* strerror_r_gnu(int errnum, char *buf, size_t buflen)`
  - `ERRNO_MAX` (macro, line 8) `#define ERRNO_MAX`
  - `ERRNO_BUF_LEN` (macro, line 11) `#define ERRNO_BUF_LEN`
- Depends on: `src/include/musl/stdio.h`, `src/include/musl/string.h`

## src/libc/musl/unistd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `missing_close_range` (function, line 6) `int missing_close_range(unsigned first_fd, unsigned end_fd, unsigned flags)`
  - `missing_execveat` (function, line 13) `int missing_execveat(int dirfd, const char *pathname, char * const argv[], char * const envp[], i...`
- Depends on: `src/include/override/sys/syscall.h`
