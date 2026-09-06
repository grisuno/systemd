# Subsystem: bless-boot

## src/bless-boot/bless-boot-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(const char *dest, const char *dest_early, const char *dest_late)`

## src/bless-boot/bless-boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 35) `static int help(void)`
  - `parse_argv` (function, line 71) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 80) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `acquire_path` (function, line 99) `static int acquire_path(void)`
  - `parse_counter` (function, line 157) `static int parse_counter(
                const char *path,
                const char **p,
     ...`
  - `acquire_boot_count_path` (function, line 222) `static int acquire_boot_count_path(
                char **ret_path,
                char **ret_p...`
  - `make_good` (function, line 296) `static int make_good(const char *prefix, const char *suffix, char **ret)`
  - `make_bad` (function, line 315) `static int make_bad(const char *prefix, uint64_t done, const char *suffix, char **ret)`
  - `verb_status` (function, line 338) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 374) `STRV_FOREACH(p, arg_path)`
  - `rename_in_dir_idempotent` (function, line 420) `static int rename_in_dir_idempotent(int fd, const char *from, const char *to)`
  - `verb_set` (function, line 451) `static int verb_set(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 499) `STRV_FOREACH(p, arg_path)`
  - `run` (function, line 559) `static int run(int argc, char *argv[])`

## src/bless-boot/boot-check-no-failures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 14) `static int help(void)`
  - `parse_argv` (function, line 35) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 72) `static int run(int argc, char *argv[])`
