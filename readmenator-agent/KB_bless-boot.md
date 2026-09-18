# Subsystem: bless-boot

## src/bless-boot/bless-boot-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 16) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/efivars.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/special.h`, `src/basic/virt.h`, `src/shared/generator.h`

## src/bless-boot/bless-boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Status` (enum, line 30)
  - `help` (function, line 36) `static int help(void)`
  - `parse_argv` (function, line 72) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 81) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `acquire_path` (function, line 100) `static int acquire_path(void)`
  - `parse_counter` (function, line 158) `static int parse_counter(
                const char *path,
                const char **p,
     ...`
  - `acquire_boot_count_path` (function, line 223) `static int acquire_boot_count_path(
                char **ret_path,
                char **ret_p...`
  - `make_good` (function, line 297) `static int make_good(const char *prefix, const char *suffix, char **ret)`
  - `make_bad` (function, line 316) `static int make_bad(const char *prefix, uint64_t done, const char *suffix, char **ret)`
  - `verb_status` (function, line 338) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 375) `STRV_FOREACH(p, arg_path)`
  - `rename_in_dir_idempotent` (function, line 421) `static int rename_in_dir_idempotent(int fd, const char *from, const char *to)`
  - `verb_set` (function, line 451) `static int verb_set(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `STRV_FOREACH` (function, line 500) `STRV_FOREACH(p, arg_path)`
  - `run` (function, line 560) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/virt.h`, `src/shared/find-esp.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`

## src/bless-boot/boot-check-no-failures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 15) `static int help(void)`
  - `parse_argv` (function, line 36) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 73) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`
