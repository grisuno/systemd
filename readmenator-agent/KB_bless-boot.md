# Subsystem: bless-boot

## src/bless-boot/bless-boot-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 15) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 17) `assert(dest_early);`
  - `log_debug` (function, line 20) `log_debug("Skipping generator, running in the initrd.");`
  - `log_debug_errno` (function, line 41) `log_debug_errno(errno, "Skipping generator, not booted with boot counting in effect.");`
  - `log_error_errno` (function, line 44) `return log_error_errno(errno, "Failed to check if LoaderBootCountPath EFI variable exists: %m");`
  - `generator_add_symlink` (function, line 50) `return generator_add_symlink(dest_early, SPECIAL_BASIC_TARGET, "wants", "systemd-bless-boot.service");`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 52) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/efivars.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/special.h`, `src/basic/virt.h`, `src/shared/generator.h`

## src/bless-boot/bless-boot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Status` (enum, line 30)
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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 27) `STATIC_DESTRUCTOR_REGISTER(arg_path, strv_freep);`
  - `printf` (function, line 54) `printf("%s [OPTIONS...] COMMAND\n" "\n%sMark the boot process as good or bad.%s\n" "\nCommands:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 61) `table_print(verbs, stdout);`
  - `VERB_COMMON_HELP_HIDDEN` (function, line 69) `VERB_COMMON_HELP_HIDDEN(help);`
  - `assert` (function, line 74) `assert(argc >= 0);`
  - `version` (function, line 85) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_LONG` (function, line 88) `OPTION_LONG("path", "PATH", "Path to the $BOOT partition (may be used multiple times)"): r = strv_extend(&arg_path, arg);`
  - `strv_free_and_replace` (function, line 145) `strv_free_and_replace(arg_path, a);`
  - `log_debug` (function, line 152) `log_debug("Using %s as boot loader drop-in search path.", strna(j));`
  - `VERB` (function, line 336) `VERB(verb_status, "status", NULL, VERB_ANY, 1, VERB_DEFAULT, "Show status of current boot loader entry");`
  - `puts` (function, line 346) `puts("clean");`
  - `log_error_errno` (function, line 382) `return log_error_errno(errno, "Failed to open $BOOT partition '%s': %m", *p);`
  - `VERB_FULL` (function, line 444) `VERB_FULL(verb_set, "good", NULL, VERB_ANY, 1, 0, STATUS_GOOD, "Mark this boot as good");`
  - `log_info` (function, line 548) `log_info("Marked boot as '%s'. (Boot attempt counter is at %" PRIu64".)", argv[0], done);`
  - `log_setup` (function, line 563) `log_setup();`
  - `dispatch_verb_with_args` (function, line 577) `return dispatch_verb_with_args(args, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 580) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/virt.h`, `src/shared/find-esp.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`

## src/bless-boot/boot-check-no-failures.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 14) `static int help(void)`
  - `parse_argv` (function, line 35) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 72) `static int run(int argc, char *argv[])`
  - `printf` (function, line 22) `printf("%s [OPTIONS...]\n" "\n%sVerify system operational state.%s\n\n" " -h --help Show this help\n" " --version Print version\n" "\nSee the %s for details.\n", program_invocation_short_name, ansi_hi`
  - `assert` (function, line 49) `assert(argc >= 0);`
  - `version` (function, line 59) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 65) `default: assert_not_reached();`
  - `log_setup` (function, line 78) `log_setup();`
  - `log_info` (function, line 103) `else log_info("Health check: no failed units.");`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 108) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`
