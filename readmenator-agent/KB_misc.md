# Subsystem: misc

## .semaphore/semaphore-runner.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `create_container` (function, line 22)

## .ycm_extra_conf.py
- Layer: utility
- Doc: SPDX-License-Identifier: Unlicense  Based on the template file provided by the 'YCM-Generator' project authored by Reube
- Language: py
- Symbols:
  - `DirectoryOfThisScript` (function, line 53) `def DirectoryOfThisScript()`
  - `GuessBuildDirectory` (function, line 61) `def GuessBuildDirectory()`
  - `TraverseByDepth` (function, line 89) `def TraverseByDepth(root, include_extensions)`
  - `MakeRelativePathsInFlagsAbsolute` (function, line 158) `def MakeRelativePathsInFlagsAbsolute(flags, working_directory)`
  - `IsHeaderFile` (function, line 192) `def IsHeaderFile(filename)`
  - `GetCompilationInfoForFile` (function, line 200) `def GetCompilationInfoForFile(filename)`
  - `FlagsForFile` (function, line 224) `def FlagsForFile(filename)`
- Depends on: `src/include/musl/glob.h`

## src/ac-power/ac-power.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 20) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 53) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 76) `static int run(int argc, char *argv[])`
  - `printf` (function, line 33) `printf("%s [OPTIONS...]\n" "\n%sReport whether we are connected to an external power source.%s\n" "\nOptions:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 40) `table_print(options, stdout);`
  - `assert` (function, line 47) `assert(argc >= 0);`
  - `version` (function, line 58) `OPTION_COMMON_VERSION: return version();`
  - `log_setup` (function, line 82) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 104) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/shared/battery-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/pretty-print.h`

## src/ask-password/ask-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodAskParameters` (struct, line 216)
  - `EchoMode` (enum, line 198)
  - `help` (function, line 40) `static int help(void)`
  - `parse_argv` (function, line 65) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 76) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `OPTION` (function, line 99) `OPTION('e', "echo", NULL, "Equivalent to --echo=yes"):
                        if (!arg)`
  - `vl_method_ask` (function, line 227) `static int vl_method_ask(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t...`
  - `vl_server` (function, line 322) `static int vl_server(void)`
  - `run` (function, line 346) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 380) `STRV_FOREACH(p, l)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 38) `STATIC_DESTRUCTOR_REGISTER(arg_message, freep);`
  - `printf` (function, line 53) `printf("%s [OPTIONS...] MESSAGE\n" "\n%sQuery the user for a passphrase, via the TTY or a UI agent.%s\n" "\nOptions:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 60) `table_print(options, stdout);`
  - `assert` (function, line 70) `assert(argc >= 0);`
  - `version` (function, line 81) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_LONG` (function, line 88) `OPTION_LONG("timeout", "SEC", "Timeout in seconds"): r = parse_sec(arg, &arg_timeout);`
  - `SET_FLAG` (function, line 111) `SET_FLAG(arg_flags, ASK_PASSWORD_ECHO, r);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 211) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(echo_mode, EchoMode, ECHO_ON);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 213) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_echo_mode, EchoMode, echo_mode_from_string);`
  - `sd_varlink_close` (function, line 307) `sd_varlink_close(link);`
  - `sd_json_variant_sensitive` (function, line 317) `sd_json_variant_sensitive(vl);`
  - `sd_varlink_replybo` (function, line 319) `return sd_varlink_replybo(link, SD_JSON_BUILD_PAIR_VARIANT("passwords", vl));`
  - `log_setup` (function, line 351) `log_setup();`
  - `fputs` (function, line 385) `else fputs(*p, stdout);`
  - `fflush` (function, line 388) `fflush(stdout);`
  - `DEFINE_MAIN_FUNCTION` (function, line 397) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/ask-password-api.h`, `src/shared/bus-polkit.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/varlink-io.systemd.AskPassword.h`, `src/systemd/sd-varlink.h`

## src/backlight/backlight.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `has_multiple_graphics_cards` (function, line 47) `static int has_multiple_graphics_cards(void)`
  - `FOREACH_DEVICE` (function, line 69) `FOREACH_DEVICE(e, dev)`
  - `find_pci_or_platform_parent` (function, line 91) `static int find_pci_or_platform_parent(sd_device *device, sd_device **ret)`
  - `same_device` (function, line 153) `static int same_device(sd_device *a, sd_device *b)`
  - `validate_device` (function, line 182) `static int validate_device(sd_device *device)`
  - `FOREACH_DEVICE` (function, line 268) `FOREACH_DEVICE(enumerate, other)`
  - `read_max_brightness` (function, line 311) `static int read_max_brightness(sd_device *device, unsigned *ret)`
  - `clamp_brightness` (function, line 336) `static int clamp_brightness(
                sd_device *device,
                unsigned percent,...`
  - `shall_clamp` (function, line 377) `static int shall_clamp(sd_device *device, unsigned *ret)`
  - `read_brightness` (function, line 421) `static int read_brightness(sd_device *device, unsigned max_brightness, unsigned *ret_brightness)`
  - `build_save_file_path` (function, line 447) `static int build_save_file_path(sd_device *device, char **ret)`
  - `read_saved_brightness` (function, line 486) `static int read_saved_brightness(sd_device *device, unsigned *ret)`
  - `device_new_from_arg` (function, line 517) `static int device_new_from_arg(const char *s, sd_device **ret)`
  - `verb_load` (function, line 557) `static int verb_load(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_save` (function, line 607) `static int verb_save(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 648) `static int run(int argc, char *argv[])`
  - `printf` (function, line 32) `printf("%s save [backlight|leds]:DEVICE\n" "%s load [backlight|leds]:DEVICE\n" "\n%sSave and restore backlight brightness at shutdown and boot.%s\n\n" " save Save current brightness\n" " load Set brig`
  - `assert` (function, line 94) `assert(device);`
  - `streq` (function, line 179) `return streq(a_val, b_val);`
  - `log_device_debug` (function, line 225) `log_device_debug(device, "Found %s parent device: %s", strna(subsystem), strna(s));`
  - `log_device_debug_errno` (function, line 276) `log_device_debug_errno(other, r, "Failed to get PCI or platform parent, ignoring: %m");`
  - `log_device_warning` (function, line 326) `log_device_warning(device, "Maximum brightness is 0, ignoring device.");`
  - `log_device_warning_errno` (function, line 507) `log_device_warning_errno(device, r, "Failed to parse saved brightness '%s', removing %s.", value, path);`
  - `log_debug_errno` (function, line 547) `log_debug_errno(r, "Failed to get backlight or LED device '%s:%s', ignoring: %m", subsystem, sysname);`
  - `log_setup` (function, line 655) `log_setup();`
  - `umask` (function, line 660) `umask(0022);`
  - `dispatch_verb` (function, line 662) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 665) `DEFINE_MAIN_FUNCTION(run);`
  - `PCI_CLASS_GRAPHICS_CARD` (macro, line 22) `#define PCI_CLASS_GRAPHICS_CARD`
  - `DEFAULT_CLAMP_PERCENT` (macro, line 376) `#define DEFAULT_CLAMP_PERCENT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/escape.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/reboot-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`

## src/battery-check/battery-check.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 27) `static int help(void)`
  - `plymouth_send_message` (function, line 48) `static int plymouth_send_message(const char *mode, const char *message)`
  - `parse_argv` (function, line 72) `static int parse_argv(int argc, char * argv[])`
  - `run` (function, line 113) `static int run(int argc, char *argv[])`
  - `printf` (function, line 35) `printf("%s\n\n" "%sCheck battery level to see whether there's enough charge.%s\n\n" " -h --help Show this help\n" " --version Show package version\n" "\nSee the %s for details.\n", program_invocation_`
  - `assert` (function, line 52) `assert(mode);`
  - `version` (function, line 96) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 102) `default: assert_not_reached();`
  - `log_setup` (function, line 118) `log_setup();`
  - `log_info` (function, line 130) `log_info("Checking battery status and AC power existence is disabled by the kernel command line, skipping execution.");`
  - `log_warning_errno` (function, line 136) `log_warning_errno(r, "Failed to check battery status, ignoring: %m");`
  - `log_struct` (function, line 141) `log_struct(LOG_EMERG, LOG_MESSAGE("%s " BATTERY_LOW_MESSAGE, glyph(GLYPH_LOW_BATTERY)), LOG_MESSAGE_ID(SD_MESSAGE_BATTERY_LOW_WARNING_STR));`
  - `dprintf` (function, line 148) `else dprintf(fd, ANSI_HIGHLIGHT_RED "%s " BATTERY_LOW_MESSAGE ANSI_NORMAL "\n", glyph_full(GLYPH_LOW_BATTERY, /* force_utf= */ false));`
  - `usleep_safe` (function, line 157) `usleep_safe(10 * USEC_PER_SEC);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 177) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `BATTERY_LOW_MESSAGE` (macro, line 20) `#define BATTERY_LOW_MESSAGE`
  - `BATTERY_RESTORED_MESSAGE` (macro, line 23) `#define BATTERY_RESTORED_MESSAGE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/override/sys/socket.h`, `src/shared/battery-util.h`, `src/shared/main-func.h`, `src/shared/plymouth-util.h`, `src/shared/pretty-print.h`, `src/systemd/sd-messages.h`

## src/binfmt/binfmt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `delete_rule` (function, line 27) `static int delete_rule(const char *rulename)`
  - `apply_rule` (function, line 32) `static int apply_rule(const char *filename, unsigned line, const char *rule)`
  - `apply_file` (function, line 66) `static int apply_file(const char *filename, bool ignore_enoent)`
  - `cat_config` (function, line 103) `static int cat_config(char **files)`
  - `help` (function, line 109) `static int help(void)`
  - `parse_argv` (function, line 134) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 142) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `binfmt_mounted_and_writable_warn` (function, line 177) `static int binfmt_mounted_and_writable_warn(void)`
  - `run` (function, line 189) `static int run(int argc, char *argv[])`
  - `write_string_file` (function, line 30) `return write_string_file(fn, "-1", WRITE_STRING_FILE_DISABLE_BUFFER);`
  - `assert` (function, line 34) `assert(filename);`
  - `log_debug` (function, line 62) `log_debug("%s:%u: Binary format '%s' registered.", filename, line, rulename);`
  - `log_error_errno` (function, line 78) `return log_error_errno(r, "Failed to open file '%s': %m", filename);`
  - `RET_GATHER` (function, line 97) `RET_GATHER(r, apply_rule(filename, line, text));`
  - `pager_open` (function, line 105) `pager_open(arg_pager_flags);`
  - `cat_files` (function, line 106) `return cat_files(NULL, files, arg_cat_flags);`
  - `printf` (function, line 122) `printf("%s [OPTIONS...] [CONFIGURATION FILE...]\n" "\n%sRegisters binary formats with the kernel.%s\n" "\nOptions:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 129) `table_print(options, stdout);`
  - `version` (function, line 147) `OPTION_COMMON_VERSION: return version();`
  - `log_setup` (function, line 197) `log_setup();`
  - `umask` (function, line 199) `umask(0022);`
  - `STRV_FOREACH` (function, line 211) `STRV_FOREACH(f, args) RET_GATHER(r, apply_file(*f, false));`
  - `DEFINE_MAIN_FUNCTION` (function, line 242) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/binfmt-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`

## src/cgls/cgls.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 39) `static int help(void)`
  - `parse_argv` (function, line 67) `static int parse_argv(int argc, char *argv[])`
  - `show_cg_info` (function, line 189) `static void show_cg_info(const char *path)`
  - `run` (function, line 194) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(name, arg_names)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 37) `STATIC_DESTRUCTOR_REGISTER(arg_names, freep);`
  - `printf` (function, line 47) `printf("%s [OPTIONS...] [CGROUP...]\n\n" "Recursively show control group contents.\n\n" " -h --help Show this help\n" " --version Show package version\n" " --no-pager Do not pipe output into a pager\n`
  - `assert` (function, line 91) `assert(argc >= 1);`
  - `version` (function, line 104) `case ARG_VERSION: return version();`
  - `SET_FLAG` (function, line 161) `SET_FLAG(arg_output_flags, OUTPUT_CGROUP_XATTRS, r);`
  - `assert_not_reached` (function, line 178) `default: assert_not_reached();`
  - `fflush` (function, line 192) `fflush(stdout);`
  - `log_setup` (function, line 197) `log_setup();`
  - `pager_open` (function, line 203) `pager_open(arg_pager_flags);`
  - `log_error_errno` (function, line 268) `log_error_errno(q, "Failed to split argument %s: %m", *name);`
  - `path_simplify` (function, line 279) `path_simplify(j);`
  - `DEFINE_MAIN_FUNCTION` (function, line 332) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/bus-util.h`, `src/shared/cgroup-show.h`, `src/shared/main-func.h`, `src/shared/output-mode.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemd/sd-bus.h`

## src/cgtop/cgtop.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Group` (struct, line 28)
  - `PidsCount` (enum, line 52)
  - `group_free` (function, line 104) `static Group *group_free(Group *g)`
  - `maybe_format_timespan` (function, line 114) `static const char *maybe_format_timespan(char *buf, size_t l, usec_t t, usec_t accuracy)`
  - `maybe_format_timespan` (function, line 125) `maybe_format_timespan((char[BUFSIZE1])`
  - `maybe_format_bytes` (function, line 126) `static const char *maybe_format_bytes(char *buf, size_t l, bool is_valid, uint64_t t)`
  - `maybe_format_bytes` (function, line 139) `maybe_format_bytes((char[BUFSIZE2])`
  - `is_root_cgroup` (function, line 140) `static bool is_root_cgroup(const char *path)`
  - `process_memory` (function, line 164) `static int process_memory(Group *g)`
  - `process_io` (function, line 195) `static int process_io(Group *g, unsigned iteration)`
  - `process_cpu` (function, line 276) `static int process_cpu(Group *g, unsigned iteration)`
  - `process` (function, line 324) `static int process(
                const char *path,
                Hashmap *a,
               ...`
  - `refresh` (function, line 435) `static int refresh(
                const char *path,
                Hashmap *a,
               ...`
  - `group_compare` (function, line 510) `static int group_compare(Group * const *a, Group * const *b)`
  - `display` (function, line 593) `static void display(Hashmap *a)`
  - `help` (function, line 692) `static int help(void)`
  - `parse_argv` (function, line 734) `static int parse_argv(int argc, char *argv[])`
  - `counting_what` (function, line 886) `static const char* counting_what(void)`
  - `loop` (function, line 895) `static int loop(const char *root)`
  - `run` (function, line 1054) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 95) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(order, Order);`
  - `free` (function, line 108) `free(g->path);`
  - `mfree` (function, line 110) `return mfree(g);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 112) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(group_hash_ops, char, path_hash_func, path_compare, Group, group_free);`
  - `format_timespan` (function, line 120) `return format_timespan(buf, l, t, accuracy);`
  - `format_bytes` (function, line 134) `return format_bytes(buf, l, t);`
  - `empty_or_root` (function, line 161) `return empty_or_root(path);`
  - `assert` (function, line 167) `assert(g);`
  - `assert_not_reached` (function, line 416) `assert_not_reached();`
  - `path_simplify` (function, line 483) `path_simplify(p);`
  - `path_compare` (function, line 590) `return path_compare(x->path, y->path);`
  - `typesafe_qsort` (function, line 610) `typesafe_qsort(array, n, group_compare);`
  - `strlen` (function, line 616) `strlen(MAYBE_FORMAT_TIMESPAN((usec_t) (array[j]->cpu_usage / NSEC_PER_USEC), 0)));`
  - `printf` (function, line 635) `printf("%s%s%-*s%s %s%7s%s %s%*s%s %s%8s%s %s%8s%s %s%8s%s%s\n", ansi_underline(), arg_order == ORDER_PATH ? on : "", path_columns, "CGroup", arg_order == ORDER_PATH ? off : "", arg_order == ORDER_TAS`
  - `fputs` (function, line 672) `else fputs(" -", stdout);`
  - `putchar` (function, line 688) `putchar('\n');`
  - `version` (function, line 770) `case ARG_VERSION: return version();`
  - `hashmap_clear` (function, line 919) `hashmap_clear(b);`
  - `SWAP_TWO` (function, line 921) `SWAP_TWO(a, b);`
  - `fflush` (function, line 934) `fflush(stdout);`
  - `fprintf` (function, line 989) `fprintf(stdout, "\nCounting: %s.", counting_what());`
  - `sleep` (function, line 991) `sleep(1);`
  - `ansi_highlight` (function, line 1039) `ansi_highlight(), ansi_normal());`
  - `log_setup` (function, line 1059) `log_setup();`
  - `log_debug` (function, line 1081) `log_debug("CGroup path: %s", root);`
  - `signal` (function, line 1082) `signal(SIGWINCH, columns_lines_cache_reset);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1090) `DEFINE_MAIN_FUNCTION(run);`
  - `BUFSIZE1` (macro, line 122) `#define BUFSIZE1`
  - `MAYBE_FORMAT_TIMESPAN` (macro, line 124) `#define MAYBE_FORMAT_TIMESPAN(t, accuracy)`
  - `BUFSIZE2` (macro, line 136) `#define BUFSIZE2`
  - `MAYBE_FORMAT_BYTES` (macro, line 138) `#define MAYBE_FORMAT_BYTES(is_valid, t)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/override/signal.h`, `src/shared/cgroup-show.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`

## src/coverage/coverage.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_coverage__exit` (function, line 22) `static inline _Noreturn void _coverage__exit(int status)`
  - `_coverage_execveat` (function, line 39) `static inline int _coverage_execveat(
                        int dirfd,
                        ...`
  - `_coverage_execvpe` (function, line 53) `static inline int _coverage_execvpe(
                        const char *file,
                  ...`
  - `__gcov_dump` (function, line 9) `void __gcov_dump(void);`
  - `__gcov_reset` (function, line 11) `void __gcov_reset(void);`
  - `_exit` (function, line 14) `* in places where we use _exit(), since _exit() skips at-exit hooks resulting * in lost coverage. * * To make sure we don't miss any _exit() calls, this header file is included * explicitly on the com`
  - `execveat` (function, line 36) `int execveat(int, const char *, char * const [], char * const [], int);`
  - `execvpe` (function, line 38) `int execvpe(const char *, char * const [], char * const []);`
  - `_exit` (macro, line 27) `#define _exit(x)`
  - `execveat` (macro, line 52) `#define execveat(d,p,a,e,f)`
  - `execvpe` (macro, line 64) `#define execvpe(f,a,e)`

## src/creds/creds.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodEncryptParameters` (struct, line 1175)
  - `MethodDecryptParameters` (struct, line 1400)
  - `TranscodeMode` (enum, line 45)
  - `CredKeyType` (enum, line 91)
  - `CredentialScope` (enum, line 1159)
  - `open_credential_directory` (function, line 136) `static int open_credential_directory(
                bool encrypted,
                DIR **ret_d...`
  - `is_tmpfs_with_noswap` (function, line 186) `static int is_tmpfs_with_noswap(dev_t devno)`
  - `add_credentials_to_table` (function, line 213) `static int add_credentials_to_table(Table *t, bool encrypted)`
  - `verb_list` (function, line 307) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `transcode` (function, line 340) `static int transcode(
                const void *input,
                size_t input_size,
     ...`
  - `print_newline` (function, line 399) `static int print_newline(FILE *f, const char *data, size_t l)`
  - `write_blob` (function, line 424) `static int write_blob(FILE *f, const void *data, size_t size)`
  - `verb_cat` (function, line 467) `static int verb_cat(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 473) `STRV_FOREACH(cn, strv_skip(argv, 1))`
  - `verb_encrypt` (function, line 553) `static int verb_encrypt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_decrypt` (function, line 661) `static int verb_decrypt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_setup` (function, line 743) `static int verb_setup(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_has_tpm2` (function, line 756) `static int verb_has_tpm2(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 763) `static int help(void)`
  - `verb_help` (function, line 827) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 831) `static int parse_argv(int argc, char *argv[])`
  - `creds_main` (function, line 1129) `static int creds_main(int argc, char *argv[])`
  - `timestamp_is_fresh` (function, line 1147) `static bool timestamp_is_fresh(usec_t x)`
  - `method_encrypt_parameters_done` (function, line 1185) `static void method_encrypt_parameters_done(MethodEncryptParameters *p)`
  - `settle_scope` (function, line 1191) `static int settle_scope(
                sd_varlink *link,
                CredentialScope *scope...`
  - `normalize_separator` (function, line 1235) `static char normalize_separator(char c)`
  - `enum_name_equal` (function, line 1242) `static bool enum_name_equal(const char *x, const char *y)`
  - `cred_key_type_from_string_harder` (function, line 1257) `static CredKeyType cred_key_type_from_string_harder(const char *s)`
  - `dispatch_credential_key_type` (function, line 1273) `static int dispatch_credential_key_type(
                const char *name,
                sd_jso...`
  - `vl_method_encrypt` (function, line 1300) `static int vl_method_encrypt(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `method_decrypt_parameters_done` (function, line 1408) `static void method_decrypt_parameters_done(MethodDecryptParameters *p)`
  - `vl_method_decrypt` (function, line 1414) `static int vl_method_decrypt(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `vl_server` (function, line 1523) `static int vl_server(void)`
  - `run` (function, line 1555) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 77) `STATIC_DESTRUCTOR_REGISTER(arg_tpm2_public_key, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 88) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(transcode_mode, TranscodeMode);`
  - `assert` (function, line 145) `assert(ret_dir);`
  - `log_error_errno` (function, line 167) `return log_error_errno(errno, "Failed to open credentials directory '%s': %m", p);`
  - `log_info` (function, line 334) `log_info("No credentials");`
  - `table_print_with_pager` (function, line 337) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `assert_not_reached` (function, line 394) `default: assert_not_reached();`
  - `sd_json_variant_dump` (function, line 441) `sd_json_variant_dump(v, arg_json_format_flags, f, NULL);`
  - `RET_GATHER` (function, line 480) `RET_GATHER(ret, log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Credential name '%s' is not valid.", *cn));`
  - `dirfd` (function, line 499) `dirfd(d), *cn, UINT64_MAX, SIZE_MAX, flags, NULL, (char**) &content, &size);`
  - `uid_is_valid` (function, line 534) `uid_is_valid(arg_uid) ? arg_uid : getuid(), &IOVEC_MAKE(content, size), arg_credential_flags | CREDENTIAL_ANY_SCOPE, &plaintext);`
  - `erase_and_free` (function, line 540) `erase_and_free(content);`
  - `log_warning` (function, line 590) `log_warning("No credential name specified, not embedding credential name in encrypted data. (Disable this warning with --name=)");`
  - `free_and_replace` (function, line 648) `free_and_replace(base64_buf, j);`
  - `verb_has_tpm2_generic` (function, line 760) `return verb_has_tpm2_generic(arg_quiet);`
  - `printf` (function, line 771) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sDisplay and Process Credentials.%6$s\n" "\n%3$sCommands:%4$s\n" " list Show list of passed credentials\n" " cat CREDENTIAL... Show contents of specified`
  - `version` (function, line 897) `case ARG_VERSION: return version();`
  - `DUMP_STRING_TABLE` (function, line 924) `return DUMP_STRING_TABLE(transcode_mode, TranscodeMode, _TRANSCODE_MAX);`
  - `SET_FLAG` (function, line 1099) `SET_FLAG(arg_credential_flags, CREDENTIAL_IPC_ALLOW_INTERACTIVE, arg_ask_password);`
  - `dispatch_verb` (function, line 1142) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 1171) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(credential_scope, CredentialScope);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 1173) `static JSON_DISPATCH_ENUM_DEFINE(dispatch_credential_scope, CredentialScope, credential_scope_from_string);`
  - `iovec_done_erase` (function, line 1188) `iovec_done_erase(&p->data);`
  - `sd_id128_is_null` (function, line 1371) `sd_id128_is_null(p.with_key) ? (p.scope == CREDENTIAL_USER ? _CRED_AUTO_SCOPED : _CRED_AUTO) : p.with_key, p.name, p.timestamp, p.not_after, arg_tpm2_device, arg_tpm2_pcr_mask, arg_tpm2_public_key, ar`
  - `sd_json_variant_sensitive` (function, line 1395) `sd_json_variant_sensitive(reply);`
  - `sd_varlink_reply` (function, line 1396) `return sd_varlink_reply(link, reply);`
  - `log_setup` (function, line 1558) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 1570) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `TIMESTAMP_FRESH_MAX` (macro, line 1145) `#define TIMESTAMP_FRESH_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-polkit.h`, `src/shared/bus-util.h`, `src/shared/creds-util.h`, `src/shared/format-table.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/varlink-io.systemd.Credentials.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/debug-generator/debug-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BreakpointInfo` (struct, line 55)
  - `BreakpointType` (enum, line 40)
  - `BreakpointValidity` (enum, line 49)
  - `type` (type_alias, line 54) `typedef struct BreakpointInfo { BreakpointType type;`
  - `breakpoint_applies` (function, line 68) `static bool breakpoint_applies(const BreakpointInfo *info, int log_level)`
  - `parse_breakpoint_from_string_one` (function, line 81) `static BreakpointType parse_breakpoint_from_string_one(const char *s)`
  - `parse_breakpoint_from_string` (function, line 91) `static int parse_breakpoint_from_string(const char *s, uint32_t *ret_breakpoints)`
  - `FOREACH_ELEMENT` (function, line 101) `FOREACH_ELEMENT(i, breakpoint_info_table)
                        if (FLAGS_SET(i->validity, BREA...`
  - `parse_proc_cmdline_item` (function, line 137) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `generate_mask_symlinks` (function, line 211) `static int generate_mask_symlinks(void)`
  - `STRV_FOREACH` (function, line 214) `STRV_FOREACH(u, arg_mask)`
  - `generate_wants_symlinks` (function, line 228) `static int generate_wants_symlinks(void)`
  - `STRV_FOREACH` (function, line 231) `STRV_FOREACH(u, arg_wants)`
  - `install_debug_shell_dropin` (function, line 253) `static int install_debug_shell_dropin(void)`
  - `process_unit_credentials` (function, line 274) `static int process_unit_credentials(const char *credentials_dir)`
  - `FOREACH_ARRAY` (function, line 284) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `run` (function, line 364) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 33) `STATIC_DESTRUCTOR_REGISTER(arg_default_unit, freep);`
  - `assert` (function, line 70) `assert(info);`
  - `log_warning` (function, line 125) `log_warning("Invalid breakpoint value '%s', ignoring.", t);`
  - `free_and_strdup_warn` (function, line 175) `return free_and_strdup_warn(&arg_debug_tty, skip_dev_prefix(value));`
  - `RET_GATHER` (function, line 247) `RET_GATHER(r, generator_add_symlink(arg_dest, target, "wants", f));`
  - `log_warning_errno` (function, line 302) `log_warning_errno(r, "Failed to read credential '%s', ignoring: %m", de->d_name);`
  - `log_debug` (function, line 325) `log_debug("Wrote unit file '%s' from credential '%s'", unit, de->d_name);`
  - `assert_not_reached` (function, line 359) `assert_not_reached();`
  - `assert_se` (function, line 368) `assert_se(arg_dest = dest_early);`
  - `BIT_FOREACH` (function, line 381) `BIT_FOREACH(i, arg_breakpoints) if (strv_extend(&arg_wants, breakpoint_info_table[i].unit) < 0) return log_oom();`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 397) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/recurse-dir.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/shared/creds-util.h`, `src/shared/dropin.h`, `src/shared/generator.h`, `src/shared/unit-file.h`

## src/delta/delta.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `equivalent` (function, line 68) `static int equivalent(const char *a, const char *b)`
  - `notify_override_masked` (function, line 83) `static int notify_override_masked(const char *top, const char *bottom)`
  - `notify_override_equivalent` (function, line 93) `static int notify_override_equivalent(const char *top, const char *bottom)`
  - `notify_override_redirected` (function, line 103) `static int notify_override_redirected(const char *top, const char *bottom)`
  - `notify_override_overridden` (function, line 113) `static int notify_override_overridden(const char *top, const char *bottom)`
  - `notify_override_extended` (function, line 123) `static int notify_override_extended(const char *top, const char *bottom)`
  - `notify_override_unchanged` (function, line 133) `static int notify_override_unchanged(const char *f)`
  - `found_override` (function, line 141) `static int found_override(const char *top, const char *bottom)`
  - `path_put` (function, line 192) `static int path_put(OrderedHashmap **h, const char *dir_path, const char *filename, bool override)`
  - `enumerate_dir_d` (function, line 223) `static int enumerate_dir_d(
                OrderedHashmap **top,
                OrderedHashmap ...`
  - `STRV_FOREACH` (function, line 259) `STRV_FOREACH(file, list)`
  - `enumerate_dir` (function, line 298) `static int enumerate_dir(
                OrderedHashmap **top,
                OrderedHashmap **...`
  - `FOREACH_DIRENT_ALL` (function, line 324) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `STRV_FOREACH` (function, line 350) `STRV_FOREACH(t, dirs)`
  - `STRV_FOREACH` (function, line 356) `STRV_FOREACH(t, files)`
  - `process_suffix` (function, line 371) `static int process_suffix(const char *suffix, const char *onlyprefix)`
  - `NULSTR_FOREACH` (function, line 382) `NULSTR_FOREACH(p, prefixes)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 394) `ORDERED_HASHMAP_FOREACH_KEY(f, key, top)`
  - `process_suffixes` (function, line 421) `static int process_suffixes(const char *onlyprefix)`
  - `NULSTR_FOREACH` (function, line 424) `NULSTR_FOREACH(n, suffixes)`
  - `process_suffix_chop` (function, line 435) `static int process_suffix_chop(const char *arg)`
  - `NULSTR_FOREACH` (function, line 443) `NULSTR_FOREACH(p, prefixes)`
  - `help` (function, line 459) `static int help(void)`
  - `parse_flags` (function, line 481) `static int parse_flags(const char *flag_str, int flags)`
  - `parse_argv` (function, line 511) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 574) `static int run(int argc, char *argv[])`
  - `path_equal` (function, line 80) `return path_equal(x, y);`
  - `printf` (function, line 87) `printf("%s%s%s %s %s %s\n", ansi_highlight_red(), "[MASKED]", ansi_normal(), top, glyph(GLYPH_ARROW_RIGHT), bottom);`
  - `assert` (function, line 145) `assert(top);`
  - `putchar` (function, line 163) `putchar('\n');`
  - `fflush` (function, line 165) `fflush(stdout);`
  - `execlp` (function, line 176) `execlp("diff", "diff", "-us", "--", bottom, top, NULL);`
  - `log_open` (function, line 177) `log_open();`
  - `log_error_errno` (function, line 178) `log_error_errno(errno, "Failed to execute diff: %m");`
  - `_exit` (function, line 179) `_exit(EXIT_FAILURE);`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (function, line 187) `DEFINE_PRIVATE_HASH_OPS_FULL( drop_hash_ops, char, string_hash_func, string_compare_func, free, OrderedHashmap, ordered_hashmap_free);`
  - `free` (function, line 202) `free(ordered_hashmap_remove2(*h, filename, (void**) &old));`
  - `TAKE_PTR` (function, line 218) `TAKE_PTR(f);`
  - `log_debug` (function, line 242) `log_debug("Looking at %s", path);`
  - `strv_sort` (function, line 257) `strv_sort(list);`
  - `ordered_hashmap_free` (function, line 282) `ordered_hashmap_free(h);`
  - `RET_GATHER` (function, line 388) `RET_GATHER(ret, enumerate_dir(&top, &bottom, &drops, t, dropins));`
  - `version` (function, line 540) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 567) `default: assert_not_reached();`
  - `log_setup` (function, line 577) `log_setup();`
  - `pager_open` (function, line 591) `pager_open(arg_pager_flags);`
  - `path_simplify` (function, line 596) `path_simplify(argv[i]);`
  - `DEFINE_MAIN_FUNCTION` (function, line 617) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`

## src/detect-virt/detect-virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 23) `static int help(void)`
  - `parse_argv` (function, line 51) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 135) `static int run(int argc, char *argv[])`
  - `printf` (function, line 31) `printf("%s [OPTIONS...]\n\n" "Detect execution in a virtualized environment.\n\n" " -h --help Show this help\n" " --version Show package version\n" " -c --container Only detect whether we are run in a`
  - `assert` (function, line 77) `assert(argc >= 0);`
  - `version` (function, line 87) `case ARG_VERSION: return version();`
  - `DUMP_STRING_TABLE` (function, line 110) `case ARG_LIST: return DUMP_STRING_TABLE(virtualization, Virtualization, _VIRTUALIZATION_MAX);`
  - `assert_not_reached` (function, line 123) `default: assert_not_reached();`
  - `log_setup` (function, line 144) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 196) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/confidential-virt.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`

## src/dissect/dissect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 123) `static int help(void)`
  - `parse_image_path_argument` (function, line 177) `static int parse_image_path_argument(const char *path, char **ret_root, char **ret_image)`
  - `parse_argv` (function, line 202) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION_FULL` (function, line 213) `FOREACH_OPTION_FULL(&state, c, argc, argv, &current, &arg, /* on_error= */ return c)
            ...`
  - `OPTION_LONG` (function, line 347) `OPTION_LONG("loop-ref", "NAME", "Set reference string for loopback device"):
                    ...`
  - `parse_argv_as_mount_helper` (function, line 723) `static int parse_argv_as_mount_helper(int argc, char *argv[])`
  - `strv_pair_print` (function, line 802) `static void strv_pair_print(char **l, const char *prefix)`
  - `get_extension_scopes` (function, line 812) `static int get_extension_scopes(DissectedImage *m, ImageClass class, char ***ret_scopes)`
  - `action_dissect` (function, line 857) `static int action_dissect(
                DissectedImage *m,
                LoopDevice *d,
    ...`
  - `action_mount` (function, line 1104) `static int action_mount(DissectedImage *m, LoopDevice *d)`
  - `list_print_item` (function, line 1133) `static int list_print_item(
                RecurseDirEvent event,
                const char *pa...`
  - `get_file_sha256` (function, line 1152) `static int get_file_sha256(int inode_fd, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `pick_color_for_uid_gid` (function, line 1166) `static const char *pick_color_for_uid_gid(uid_t uid)`
  - `mtree_print_item` (function, line 1179) `static int mtree_print_item(
                RecurseDirEvent event,
                const char *p...`
  - `action_list_or_mtree_or_copy_or_make_archive` (function, line 1309) `static int action_list_or_mtree_or_copy_or_make_archive(DissectedImage *m, LoopDevice *d, int use...`
  - `files` (function, line 1322) `*                       but not for regular files (since DDI password tables are typically
      ...`
  - `action_umount` (function, line 1590) `static int action_umount(const char *path)`
  - `action_with` (function, line 1655) `static int action_with(DissectedImage *m, LoopDevice *d)`
  - `action_discover` (function, line 1757) `static int action_discover(void)`
  - `HASHMAP_FOREACH` (function, line 1781) `HASHMAP_FOREACH(img, images)`
  - `action_attach` (function, line 1806) `static int action_attach(DissectedImage *m, LoopDevice *d)`
  - `action_detach` (function, line 1826) `static int action_detach(const char *path)`
  - `FOREACH_DEVICE` (function, line 1865) `FOREACH_DEVICE(e, d)`
  - `action_validate` (function, line 1908) `static int action_validate(void)`
  - `run` (function, line 1934) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 114) `STATIC_DESTRUCTOR_REGISTER(arg_image, freep);`
  - `pager_open` (function, line 128) `pager_open(arg_pager_flags);`
  - `printf` (function, line 145) `printf("%1$s [OPTIONS...] IMAGE\n" "%1$s [OPTIONS...] --mount IMAGE PATH\n" "%1$s [OPTIONS...] --umount PATH\n" "%1$s [OPTIONS...] --attach IMAGE\n" "%1$s [OPTIONS...] --detach PATH\n" "%1$s [OPTIONS.`
  - `table_print` (function, line 167) `table_print(options, stdout);`
  - `assert` (function, line 182) `assert(ret_image);`
  - `puts` (function, line 249) `puts("disabled\n" "all\n" "crypt\n" "loop");`
  - `log_error_errno` (function, line 255) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unknown --discard= parameter: %s", arg);`
  - `iovec_done` (function, line 282) `iovec_done(&arg_verity_settings.root_hash);`
  - `SET_FLAG` (function, line 330) `SET_FLAG(arg_flags, DISSECT_IMAGE_FSCK, r);`
  - `image_filter_free` (function, line 403) `image_filter_free(arg_image_filter);`
  - `version` (function, line 420) `OPTION_COMMON_VERSION: return version();`
  - `assert_not_reached` (function, line 685) `default: assert_not_reached();`
  - `log_debug` (function, line 750) `log_debug("Ignoring option -%c, not implemented.", c);`
  - `STRV_FOREACH_PAIR` (function, line 805) `STRV_FOREACH_PAIR(p, q, l) if (p == l) printf("%s %s=%s\n", prefix, *p, *q);`
  - `putc` (function, line 897) `putc('\n', stdout);`
  - `fflush` (function, line 899) `fflush(stdout);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 984) `SD_JSON_BUILD_PAIR_STRING("name", bn), SD_JSON_BUILD_PAIR_CONDITION(size != UINT64_MAX, "size", SD_JSON_BUILD_INTEGER(size)), SD_JSON_BUILD_PAIR_INTEGER("sectorSize", m->sector_size), SD_JSON_BUILD_PA`
  - `table_set_ersatz_string` (function, line 1013) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `table_set_header` (function, line 1083) `table_set_header(t, arg_legend);`
  - `sd_json_variant_dump` (function, line 1098) `sd_json_variant_dump(v, arg_json_format_flags, stdout, NULL);`
  - `sha256_fd` (function, line 1163) `return sha256_fd(fd, UINT64_MAX, ret);`
  - `ansi_highlight` (function, line 1176) `return ansi_highlight();`
  - `dissected_image_close` (function, line 1362) `dissected_image_close(m);`
  - `log_device_debug_errno` (function, line 1631) `log_device_debug_errno(dev, r, "Lacking privileges to open loopback block device, ignoring.");`
  - `_exit` (function, line 1703) `_exit(EXIT_FAILURE);`
  - `execvp` (function, line 1721) `execvp(sh, STRV_MAKE(sh));`
  - `log_warning_errno` (function, line 1722) `log_warning_errno(errno, "Failed to execute $SHELL, falling back to /bin/sh: %m");`
  - `execl` (function, line 1724) `execl("/bin/sh", "sh", NULL);`
  - `log_info` (function, line 1769) `log_info("No images found.");`
  - `_cleanup_` (function, line 1772) `_cleanup_(table_unrefp) Table *t = table_new("name", "type", "class", "ro", "path", "time", "usage");`
  - `table_set_align_percent` (function, line 1776) `table_set_align_percent(t, table_get_cell(t, 0, 6), 100);`
  - `table_print_with_pager` (function, line 1803) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `log_device_warning_errno` (function, line 1871) `log_device_warning_errno(d, r, "Failed to check if device is a whole disk, skipping: %m");`
  - `loop_device_unref` (function, line 1887) `loop_device_unref(loop);`
  - `loop_device_unrelinquish` (function, line 1904) `loop_device_unrelinquish(loop);`
  - `log_setup` (function, line 1940) `log_setup();`
  - `ELEMENTSOF` (function, line 1954) `ELEMENTSOF(pick_filter_image_raw), PICK_ARCHITECTURE|PICK_TRIES, /* ret_result= */ NULL);`
  - `log_debug_errno` (function, line 2028) `log_debug_errno(r, "Lacking permissions or missing /dev/loop-control to set up loopback block device for %s, using service: %m", arg_image);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2140) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/architecture.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/recurse-dir.h`, `src/basic/runtime-scope.h`, `src/basic/sha256.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/blockdev-util.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/libarchive-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/nsresource.h`, `src/shared/options.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/shift-uid.h`, `src/shared/tar-util.h`, `src/shared/vpick.h`, `src/systemd/sd-device.h`

## src/environment-d-generator/environment-d-generator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `environment_dirs` (function, line 17) `static int environment_dirs(char ***ret)`
  - `load_and_print` (function, line 46) `static int load_and_print(void)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(i, files)`
  - `STRV_FOREACH` (function, line 69) `STRV_FOREACH(i, env)`
  - `run` (function, line 86) `static int run(int argc, char *argv[])`
  - `log_debug` (function, line 40) `log_debug("Looking for environment.d files in (higher priority first):\n\t%s", strna(t));`
  - `assert` (function, line 75) `assert(t);`
  - `printf` (function, line 80) `printf("%.*s=%s\n", (int) (t - *i), *i, q);`
  - `log_setup` (function, line 89) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 100) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/env-file.h`, `src/basic/escape.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/systemd/sd-path.h`

## src/escape/escape-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 26) `static int help(void)`
  - `parse_argv` (function, line 53) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 159) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 168) `STRV_FOREACH(i, argv + optind)`
  - `printf` (function, line 34) `printf("%1$s [OPTIONS...] [NAME...]\n\n" "%3$sEscape strings for usage in systemd unit names.%4$s\n\n" " -h --help Show this help\n" " --version Show package version\n" " --suffix=SUFFIX Unit suffix t`
  - `assert` (function, line 75) `assert(argc >= 0);`
  - `version` (function, line 85) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 124) `default: assert_not_reached();`
  - `log_setup` (function, line 162) `log_setup();`
  - `free_and_replace` (function, line 217) `free_and_replace(e, x);`
  - `fputs` (function, line 272) `fputs(e, stdout);`
  - `fputc` (function, line 275) `fputc('\n', stdout);`
  - `DEFINE_MAIN_FUNCTION` (function, line 280) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`

## src/firstboot/firstboot.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `print_welcome` (function, line 104) `static void print_welcome(int rfd, sd_varlink **mute_console_link)`
  - `should_configure` (function, line 159) `static int should_configure(int dir_fd, const char *filename)`
  - `locale_is_ok` (function, line 228) `static int locale_is_ok(const char *name, void *userdata)`
  - `prompt_locale` (function, line 238) `static int prompt_locale(int rfd, sd_varlink **mute_console_link)`
  - `process_locale` (function, line 332) `static int process_locale(int rfd, sd_varlink **mute_console_link)`
  - `keymap_is_ok` (function, line 395) `static int keymap_is_ok(const char* name, void *userdata)`
  - `prompt_keymap` (function, line 405) `static int prompt_keymap(int rfd, sd_varlink **mute_console_link)`
  - `process_keymap` (function, line 468) `static int process_keymap(int rfd, sd_varlink **mute_console_link)`
  - `timezone_is_ok` (function, line 533) `static int timezone_is_ok(const char *name, void *userdata)`
  - `prompt_timezone` (function, line 537) `static int prompt_timezone(int rfd, sd_varlink **mute_console_link)`
  - `process_timezone` (function, line 584) `static int process_timezone(int rfd, sd_varlink **mute_console_link)`
  - `hostname_is_ok` (function, line 645) `static int hostname_is_ok(const char *name, void *userdata)`
  - `prompt_hostname` (function, line 649) `static int prompt_hostname(int rfd, sd_varlink **mute_console_link)`
  - `process_hostname` (function, line 698) `static int process_hostname(int rfd, sd_varlink **mute_console_link)`
  - `process_machine_id` (function, line 733) `static int process_machine_id(int rfd)`
  - `prompt_root_password` (function, line 766) `static int prompt_root_password(int rfd, sd_varlink **mute_console_link)`
  - `find_shell` (function, line 842) `static int find_shell(int rfd, const char *path)`
  - `shell_is_ok` (function, line 857) `static int shell_is_ok(const char *path, void *userdata)`
  - `prompt_root_shell` (function, line 863) `static int prompt_root_shell(int rfd, sd_varlink **mute_console_link)`
  - `write_root_passwd` (function, line 901) `static int write_root_passwd(int rfd, int etc_fd, const char *password, const char *shell)`
  - `write_root_shadow` (function, line 972) `static int write_root_shadow(int etc_fd, const char *hashed_password)`
  - `process_root_account` (function, line 1045) `static int process_root_account(int rfd, sd_varlink **mute_console_link)`
  - `FOREACH_STRING` (function, line 1062) `FOREACH_STRING(s, "passwd", "shadow")`
  - `process_kernel_cmdline` (function, line 1164) `static int process_kernel_cmdline(int rfd)`
  - `reset_one` (function, line 1197) `static int reset_one(int rfd, const char *path)`
  - `process_reset` (function, line 1217) `static int process_reset(int rfd)`
  - `FOREACH_STRING` (function, line 1225) `FOREACH_STRING(p,
                       etc_locale_conf(),
                       etc_vconsole_c...`
  - `help` (function, line 1240) `static int help(void)`
  - `parse_argv` (function, line 1300) `static int parse_argv(int argc, char *argv[])`
  - `reload_system_manager` (function, line 1633) `static int reload_system_manager(sd_bus **bus)`
  - `reload_vconsole` (function, line 1652) `static int reload_vconsole(sd_bus **bus)`
  - `run` (function, line 1686) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 92) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `assert` (function, line 110) `assert(rfd >= 0);`
  - `putchar` (function, line 125) `putchar('\n');`
  - `printf` (function, line 147) `else printf("Welcome to %s!\n", pn);`
  - `fputs` (function, line 152) `fputs(glyph(GLYPH_SPARKLES), stdout);`
  - `log_debug` (function, line 193) `log_debug("passwd: root account with non-shadow password found, treating root as configured");`
  - `FD_TO_PTR` (function, line 302) `FD_TO_PTR(rfd), PROMPT_MAY_SKIP|PROMPT_SHOW_MENU, &arg_locale);`
  - `log_info` (function, line 363) `log_info("Copied host's /etc/locale.conf.");`
  - `log_debug_errno` (function, line 433) `log_debug_errno(r, "Cannot determine TTY we are connected, ignoring: %m");`
  - `prompt_loop` (function, line 453) `return prompt_loop( "Please enter the new keymap name or number", GLYPH_KEYBOARD, kmaps, /* accepted= */ NULL, /* ellipsize_percentage= */ 60, /* n_columns= */ 3, /* column_width= */ 20, keymap_is_ok,`
  - `timezone_is_valid` (function, line 535) `return timezone_is_valid(name, LOG_DEBUG);`
  - `hostname_is_valid` (function, line 647) `return hostname_is_valid(name, VALID_HOSTNAME_TRAILING_DOT);`
  - `hostname_cleanup` (function, line 667) `hostname_cleanup(arg_hostname);`
  - `suggest_passwords` (function, line 788) `suggest_passwords();`
  - `log_error` (function, line 832) `log_error("Entered passwords did not match, please try again.");`
  - `version` (function, line 1394) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 1614) `default: assert_not_reached();`
  - `log_setup` (function, line 1697) `log_setup();`
  - `umask` (function, line 1699) `umask(0022);`
  - `LOG_SET_PREFIX` (function, line 1750) `LOG_SET_PREFIX(arg_image ?: arg_root);`
  - `DEFER_VOID_CALL` (function, line 1752) `DEFER_VOID_CALL(chrome_hide);`
  - `DEFINE_MAIN_FUNCTION` (function, line 1809) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/hostname-util.h`, `src/basic/locale-util.h`, `src/basic/lock-util.h`, `src/basic/memory-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/runtime-scope.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/ask-password-api.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/kbd-util.h`, `src/shared/label-util.h`, `src/shared/libcrypt-util.h`, `src/shared/locale-setup.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/parse-argument.h`, `src/shared/password-quality-util.h`, `src/shared/plymouth-util.h`, `src/shared/pretty-print.h`, `src/shared/prompt-util.h`, `src/shared/smack-util.h`, `src/shared/tmpfile-util-label.h`, `src/shared/vconsole-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-varlink.h`

## src/fsck/fsck.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FSCKMode` (enum, line 36)
  - `FSCKRepair` (enum, line 44)
  - `start_target` (function, line 78) `static void start_target(const char *target, const char *mode)`
  - `parse_proc_cmdline_item` (function, line 101) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 132) `static void parse_credentials(void)`
  - `percent` (function, line 157) `static double percent(int pass, unsigned long cur, unsigned long max)`
  - `process_progress` (function, line 175) `static int process_progress(int fd, FILE* console)`
  - `fsck_progress_socket` (function, line 245) `static int fsck_progress_socket(void)`
  - `run` (function, line 261) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 60) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(fsck_mode, FSCKMode);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 68) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(fsck_repair, FSCKRepair, FSCK_REPAIR_YES);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 76) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(fsck_repair_option, FSCKRepair);`
  - `assert` (function, line 83) `assert(target);`
  - `log_error_errno` (function, line 88) `log_error_errno(r, "Failed to get D-Bus connection: %m");`
  - `log_info` (function, line 91) `log_info("Requesting %s/start/%s", target, mode);`
  - `safe_close` (function, line 188) `safe_close(fd);`
  - `log_debug_errno` (function, line 189) `return log_debug_errno(errno, "Failed to use pipe: %m");`
  - `fflush` (function, line 230) `fflush(console);`
  - `fputc` (function, line 236) `fputc('\r', console);`
  - `TAKE_FD` (function, line 258) `return TAKE_FD(fd);`
  - `log_setup` (function, line 271) `log_setup();`
  - `umask` (function, line 277) `umask(0022);`
  - `log_debug` (function, line 321) `log_debug("Root directory is virtual or btrfs, skipping check.");`
  - `log_device_info` (function, line 350) `log_device_info(dev, "fsck.%s doesn't exist, not checking file system.", type);`
  - `xsprintf` (function, line 392) `xsprintf(dash_c, "-C%i", progress_socket);`
  - `execvp` (function, line 421) `execvp(cmdline[0], (char**) cmdline);`
  - `_exit` (function, line 423) `_exit(FSCK_OPERATIONAL_ERROR);`
  - `log_error` (function, line 435) `log_error("fsck failed with exit status %i.", exit_status);`
  - `log_warning` (function, line 442) `log_warning("Ignoring error.");`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 450) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/creds-util.h`, `src/shared/fsck-util.h`, `src/shared/main-func.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/fstab-generator/fstab-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Mount` (struct, line 56)
  - `MountPointFlags` (enum, line 44)
  - `for_initrd` (type_alias, line 55) `typedef struct Mount { bool for_initrd;`
  - `mount_done` (function, line 94) `static void mount_done(Mount *m)`
  - `mount_array_free` (function, line 103) `static void mount_array_free(Mount *mounts, size_t n)`
  - `mount_array_add_internal` (function, line 110) `static int mount_array_add_internal(
                bool for_initrd,
                char *in_wh...`
  - `mount_array_add` (function, line 146) `static int mount_array_add(bool for_initrd, const char *str)`
  - `mount_array_add_swap` (function, line 164) `static int mount_array_add_swap(bool for_initrd, const char *str)`
  - `write_options` (function, line 182) `static int write_options(FILE *f, const char *options)`
  - `write_what` (function, line 201) `static int write_what(FILE *f, const char *what)`
  - `add_swap` (function, line 215) `static int add_swap(
                const char *source,
                const char *what,
      ...`
  - `mount_is_network` (function, line 311) `static bool mount_is_network(const char *fstype, const char *options)`
  - `mount_in_initrd` (function, line 316) `static bool mount_in_initrd(const char *where, const char *options, bool accept_root)`
  - `write_idle_timeout` (function, line 321) `static int write_idle_timeout(FILE *f, const char *where, const char *opts)`
  - `write_dependency` (function, line 326) `static int write_dependency(
                FILE *f,
                const char *where,
        ...`
  - `STRV_FOREACH` (function, line 347) `STRV_FOREACH(s, unit_names)`
  - `write_after` (function, line 364) `static int write_after(FILE *f, const char *where, const char *opts)`
  - `write_requires_after` (function, line 369) `static int write_requires_after(FILE *f, const char *where, const char *opts)`
  - `write_wants_after` (function, line 374) `static int write_wants_after(FILE *f, const char *where, const char *opts)`
  - `write_before` (function, line 379) `static int write_before(FILE *f, const char *where, const char *opts)`
  - `write_mounts_for` (function, line 384) `static int write_mounts_for(
                FILE *f,
                const char *where,
        ...`
  - `write_extra_dependencies` (function, line 416) `static int write_extra_dependencies(FILE *f, const char *where, const char *opts)`
  - `mandatory_mount_drop_unapplicable_options` (function, line 453) `static int mandatory_mount_drop_unapplicable_options(
                MountPointFlags *flags,
   ...`
  - `add_mount` (function, line 480) `static int add_mount(
                const char *source,
                const char *dest,
     ...`
  - `STRV_FOREACH` (function, line 749) `STRV_FOREACH(s, wanted_by)`
  - `STRV_FOREACH` (function, line 755) `STRV_FOREACH(s, required_by)`
  - `do_daemon_reload` (function, line 768) `static int do_daemon_reload(void)`
  - `FOREACH_STRING` (function, line 788) `FOREACH_STRING(unit, SPECIAL_INITRD_FS_TARGET, SPECIAL_SWAP_TARGET)`
  - `sysroot_fstab_path` (function, line 800) `static const char* sysroot_fstab_path(void)`
  - `sysfs_check` (function, line 804) `static bool sysfs_check(void)`
  - `add_sysusr_sysroot_usr_bind_mount` (function, line 818) `static int add_sysusr_sysroot_usr_bind_mount(const char *source, bool validatefs)`
  - `fstab_options_to_flags` (function, line 834) `static MountPointFlags fstab_options_to_flags(const char *options, bool is_swap)`
  - `canonicalize_mount_path` (function, line 867) `static int canonicalize_mount_path(const char *path, const char *type, bool prefix_sysroot, char ...`
  - `parse_fstab_one` (function, line 901) `static int parse_fstab_one(
                const char *source,
                const char *what_...`
  - `parse_fstab` (function, line 1026) `static int parse_fstab(bool prefix_sysroot)`
  - `mount_source_is_nfsroot` (function, line 1072) `static int mount_source_is_nfsroot(const char *what)`
  - `validate_root_or_usr_mount_source` (function, line 1123) `static bool validate_root_or_usr_mount_source(const char *what, const char *switch_name)`
  - `add_sysroot_mount` (function, line 1177) `static int add_sysroot_mount(void)`
  - `add_sysroot_usr_mount` (function, line 1250) `static int add_sysroot_usr_mount(void)`
  - `add_sysroot_usr_mount_or_fallback` (function, line 1349) `static int add_sysroot_usr_mount_or_fallback(void)`
  - `add_volatile_root` (function, line 1367) `static int add_volatile_root(void)`
  - `add_volatile_var` (function, line 1379) `static int add_volatile_var(void)`
  - `add_mounts_from_cmdline` (function, line 1399) `static int add_mounts_from_cmdline(void)`
  - `FOREACH_ARRAY` (function, line 1404) `FOREACH_ARRAY(m, arg_mounts, arg_n_mounts)`
  - `add_mounts_from_creds` (function, line 1422) `static int add_mounts_from_creds(bool prefix_sysroot)`
  - `parse_proc_cmdline_item` (function, line 1470) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `determine_device` (function, line 1599) `static int determine_device(
                char **what,
                int *rw,
              ...`
  - `determine_root` (function, line 1633) `static int determine_root(void)`
  - `determine_usr` (function, line 1637) `static int determine_usr(void)`
  - `run_generator` (function, line 1647) `static int run_generator(void)`
  - `run` (function, line 1699) `static int run(int argc, char **argv)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 84) `STATIC_DESTRUCTOR_REGISTER(arg_root_what, freep);`
  - `assert` (function, line 96) `assert(m);`
  - `free` (function, line 97) `free(m->what);`
  - `fprintf` (function, line 197) `fprintf(f, "Options=%s\n", o);`
  - `log_info` (function, line 229) `log_info("Swap not supported, ignoring swap entry for %s.", what);`
  - `log_debug` (function, line 242) `log_debug("Found swap entry what=%s makefs=%s growfs=%s pcrfs=%s validatefs=%s noauto=%s nofail=%s", what, yes_no(flags & MOUNT_MAKEFS), yes_no(flags & MOUNT_GROWFS), yes_no(flags & MOUNT_PCRFS), yes_`
  - `fstab_test_option` (function, line 313) `return fstab_test_option(options, "_netdev\0") || (fstype && fstype_is_network(fstype));`
  - `generator_write_unit_timeout` (function, line 323) `return generator_write_unit_timeout(f, where, opts, "x-systemd.idle-timeout\0", "TimeoutIdleSec");`
  - `fputstrv` (function, line 411) `fputstrv(f, paths_escaped, NULL, NULL);`
  - `fputc` (function, line 412) `fputc('\n', f);`
  - `log_warning` (function, line 509) `log_warning("Mount point %s is not a valid path, ignoring.", where);`
  - `SET_FLAG` (function, line 570) `SET_FLAG(flags, MOUNT_NOFAIL, true);`
  - `fputs` (function, line 579) `fputs("DefaultDependencies=no\n" "Conflicts=umount.target\n" "Before=umount.target\n", f);`
  - `FLAGS_SET` (function, line 742) `FLAGS_SET(flags, MOUNT_NOFAIL) ? "wants" : "requires", automount_name ?: name);`
  - `log_error_errno` (function, line 793) `log_error_errno(k, "Failed to (re)start %s: %s", unit, bus_error_message(&error, r));`
  - `RET_GATHER` (function, line 794) `RET_GATHER(r, k);`
  - `log_debug_errno` (function, line 882) `log_debug_errno(r, "Failed to chase '%s', using as-is: %m", path);`
  - `path_simplify` (function, line 890) `path_simplify(p);`
  - `free_and_replace` (function, line 973) `free_and_replace(what, p);`
  - `sym_mnt_fs_get_source` (function, line 1059) `sym_mnt_fs_get_source(fs), sym_mnt_fs_get_target(fs), sym_mnt_fs_get_fstype(fs), sym_mnt_fs_get_options(fs), sym_mnt_fs_get_passno(fs), prefix_sysroot, /* accept_root= */ false, /* use_swap_enabled= *`
  - `path_is_absolute` (function, line 1121) `return path_is_absolute(what) && !path_startswith(what, "/dev");`
  - `all` (function, line 1235) `* at all (also see mandatory_mount_drop_unapplicable_options()) */ flags = fstab_options_to_flags(combined_options, /* is_swap= */ false) & (MOUNT_MAKEFS|MOUNT_VALIDATEFS);`
  - `generator_add_symlink` (function, line 1360) `return generator_add_symlink( arg_dest, SPECIAL_INITRD_USR_FS_TARGET, "requires", "sysroot.mount");`
  - `free_and_strdup_warn` (function, line 1492) `return free_and_strdup_warn(&arg_root_what, empty_to_null(value));`
  - `log_setup` (function, line 1705) `log_setup();`
  - `log_setup_generator` (function, line 1715) `log_setup_generator();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1727) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/in-addr-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unit-name.h`, `src/basic/virt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/creds-util.h`, `src/shared/efi-loader.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/mount-setup.h`, `src/shared/specifier.h`, `src/shared/volatile-util.h`, `src/systemd/sd-bus.h`

## src/getty-generator/getty-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_getty_impl` (function, line 35) `static int add_getty_impl(const char *tty, const char *path, const char *type, const char *unit_p...`
  - `add_serial_getty` (function, line 57) `static int add_serial_getty(const char *path)`
  - `add_container_getty` (function, line 62) `static int add_container_getty(const char *tty_or_path)`
  - `verify_tty` (function, line 76) `static int verify_tty(const char *path)`
  - `run_container` (function, line 95) `static int run_container(void)`
  - `add_credential_gettys` (function, line 129) `static int add_credential_gettys(void)`
  - `FOREACH_ELEMENT` (function, line 141) `FOREACH_ELEMENT(t, table)`
  - `parse_getty_sources` (function, line 179) `static int parse_getty_sources(const char *s, GettySourceFlag *ret)`
  - `FOREACH_ELEMENT` (function, line 217) `FOREACH_ELEMENT(i, table)
                        if (streq(word, i->str))`
  - `parse_proc_cmdline_item` (function, line 231) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_env` (function, line 245) `static void parse_env(void)`
  - `parse_credentials` (function, line 260) `static void parse_credentials(void)`
  - `run` (function, line 274) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 38) `assert(type);`
  - `log_debug` (function, line 44) `log_debug("Invalid %s tty device specified, ignoring: %s", type, path);`
  - `generator_add_symlink_full` (function, line 54) `return generator_add_symlink_full(arg_dest, "getty.target", "wants", unit_path, instance);`
  - `int` (function, line 133) `int (*func)(const char *tty);`
  - `log_error_errno` (function, line 164) `log_error_errno(r, "Failed to parse credential %s: %m", t->credential_name);`
  - `assert_se` (function, line 277) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 358) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/unit-name.h`, `src/basic/virt.h`, `src/include/override/fcntl.h`, `src/shared/creds-util.h`, `src/shared/generator.h`

## src/gpt-auto-generator/gpt-auto-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountPointFlags` (enum, line 38)
  - `add_cryptsetup` (function, line 68) `static int add_cryptsetup(
                const char *id,
                const char *what,
    ...`
  - `add_veritysetup` (function, line 189) `static int add_veritysetup(
                const char *id,
                const char *data_what...`
  - `add_mount` (function, line 301) `static int add_mount(
                const char *id,
                const char *what,
         ...`
  - `path_is_busy` (function, line 427) `static int path_is_busy(const char *where)`
  - `add_partition_mount` (function, line 458) `static int add_partition_mount(
                PartitionDesignator d,
                DissectedP...`
  - `add_partition_swap` (function, line 498) `static int add_partition_swap(DissectedPartition *p)`
  - `add_automount` (function, line 559) `static int add_automount(
                const char *id,
                const char *what,
     ...`
  - `add_partition_xbootldr` (function, line 614) `static int add_partition_xbootldr(DissectedPartition *p)`
  - `add_partition_esp` (function, line 650) `static int add_partition_esp(DissectedPartition *p, bool has_xbootldr)`
  - `add_partition_esp` (function, line 711) `static int add_partition_esp(DissectedPartition *p, bool has_xbootldr)`
  - `add_partition_root_rw` (function, line 715) `static int add_partition_root_rw(DissectedPartition *p)`
  - `add_partition_root_growfs` (function, line 751) `static int add_partition_root_growfs(DissectedPartition *p)`
  - `add_partition_root_flags` (function, line 766) `static int add_partition_root_flags(DissectedPartition *p)`
  - `add_root_cryptsetup` (function, line 780) `static int add_root_cryptsetup(void)`
  - `add_root_mount` (function, line 818) `static int add_root_mount(void)`
  - `add_usr_mount` (function, line 927) `static int add_usr_mount(void)`
  - `process_loader_partitions` (function, line 1019) `static int process_loader_partitions(DissectedPartition *esp, DissectedPartition *xbootldr)`
  - `enumerate_partitions` (function, line 1077) `static int enumerate_partitions(dev_t devnum)`
  - `add_mounts` (function, line 1154) `static int add_mounts(void)`
  - `parse_proc_cmdline_item` (function, line 1172) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `run` (function, line 1304) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 59) `STATIC_DESTRUCTOR_REGISTER(arg_root_fstype, freep);`
  - `assert` (function, line 81) `assert(id);`
  - `fprintf` (function, line 104) `fprintf(f, "Before=umount.target cryptsetup.target\n" "Conflicts=umount.target\n" "BindsTo=%s\n" "After=%s\n", d, d);`
  - `log_error_errno` (function, line 183) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Partition is encrypted, but systemd-gpt-auto-generator was compiled without libcryptsetup support.");`
  - `strdup` (function, line 238) `strdup("root-hash-signature=auto");`
  - `log_debug` (function, line 324) `log_debug("Adding %s: %s fstype=%s", where, what, fstype ?: "(any)");`
  - `log_warning_errno` (function, line 450) `return log_warning_errno(r, "Cannot check if \"%s\" is empty: %m", where);`
  - `dissected_partition_fstype` (function, line 477) `dissected_partition_fstype(p), p->rw, /* discard= */ true, &options, /* ret_ms_flags= */ NULL);`
  - `generator_add_symlink` (function, line 556) `return generator_add_symlink(arg_dest_late, SPECIAL_SWAP_TARGET, "wants", name);`
  - `generator_hook_up_growfs` (function, line 763) `return generator_hook_up_growfs(arg_dest_late, "/", SPECIAL_LOCAL_FS_TARGET);`
  - `RET_GATHER` (function, line 772) `RET_GATHER(r, add_partition_root_growfs(p));`
  - `log_notice` (function, line 837) `log_notice("EFI loader partition unknown, not processing %s.\n" "(The boot loader did not set EFI variable LoaderDevicePartUUID.)", in_initrd() ? "/sysroot" : "/");`
  - `in_initrd` (function, line 993) `in_initrd() ? "/sysusr/usr" : "/usr", arg_usr_fstype, /* flags= */ 0, options, "/usr/ Partition", in_initrd() ? SPECIAL_INITRD_USR_FS_TARGET : SPECIAL_LOCAL_FS_TARGET);`
  - `log_debug_errno` (function, line 1050) `log_debug_errno(r, "EFI loader partition unknown, skipping ESP and XBOOTLDR mounts.");`
  - `dissect_log_error` (function, line 1124) `dissect_log_error(ok ? LOG_DEBUG : LOG_ERR, r, devname, NULL);`
  - `iovec_done` (function, line 1209) `iovec_done(&arg_verity_settings.root_hash);`
  - `free_and_strdup_warn` (function, line 1231) `return free_and_strdup_warn(&arg_root_fstype, value);`
  - `log_warning` (function, line 1254) `log_warning("'gpt-auto', 'gpt-auto-force' and 'dissect-force' are not supported for mount.usr=. Automatically resorting to mount.usr=dissect mode instead.");`
  - `image_filter_free` (function, line 1285) `image_filter_free(arg_image_filter);`
  - `assert_se` (function, line 1307) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 1332) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
  - `LOADER_PARTITION_IDLE_USEC` (macro, line 66) `#define LOADER_PARTITION_IDLE_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-name.h`, `src/basic/virt.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blockdev-util.h`, `src/shared/dissect-image.h`, `src/shared/dropin.h`, `src/shared/efi-loader.h`, `src/shared/factory-reset.h`, `src/shared/fstab-util.h`, `src/shared/generator.h`, `src/shared/gpt.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/systemd/sd-id128.h`

## src/hwdb/hwdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_query` (function, line 17) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_update` (function, line 21) `static int verb_update(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 56) `static int parse_argv(int argc, char *argv[])`
  - `hwdb_main` (function, line 107) `static int hwdb_main(int argc, char *argv[])`
  - `run` (function, line 117) `static int run(int argc, char *argv[])`
  - `hwdb_query` (function, line 19) `return hwdb_query(argv[1], arg_root);`
  - `hwdb_update` (function, line 25) `return hwdb_update(arg_root, arg_hwdb_bin_dir, arg_strict, false);`
  - `printf` (function, line 36) `printf("%s [OPTIONS...] COMMAND ...\n\n" "%sUpdate or query the hardware database.%s\n" "\nCommands:\n" " update Update the hwdb database\n" " query MODALIAS Query database and print result\n" "\nOpti`
  - `assert` (function, line 73) `assert(argc >= 0);`
  - `version` (function, line 82) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 100) `default: assert_not_reached();`
  - `dispatch_verb` (function, line 114) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 120) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 133) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/shared/hwdb-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`

## src/id128/id128.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_new` (function, line 28) `static int verb_new(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_machine_id` (function, line 33) `static int verb_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_boot_id` (function, line 49) `static int verb_boot_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_invocation_id` (function, line 65) `static int verb_invocation_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_var_uuid` (function, line 81) `static int verb_var_uuid(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `show_one` (function, line 96) `static int show_one(Table **table, const char *name, sd_id128_t uuid, bool first)`
  - `verb_show` (function, line 139) `static int verb_show(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 192) `static int help(void)`
  - `parse_argv` (function, line 229) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 238) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 294) `static int run(int argc, char *argv[])`
  - `VERB_NOARG` (function, line 26) `VERB_NOARG(verb_new, "new", "Generate a new ID");`
  - `id128_print_new` (function, line 29) `return id128_print_new(arg_mode);`
  - `id128_pretty_print` (function, line 44) `return id128_pretty_print(id, arg_mode);`
  - `assert` (function, line 99) `assert(table);`
  - `ascii_strupper` (function, line 111) `ascii_strupper(id);`
  - `table_set_width` (function, line 129) `table_set_width(*table, 0);`
  - `table_add_many` (function, line 132) `return table_add_many(*table, TABLE_STRING, name, arg_mode == ID128_PRINT_ID128 ? TABLE_ID128 : TABLE_UUID, uuid);`
  - `VERB` (function, line 137) `VERB(verb_show, "show", "[NAME|UUID]", VERB_ANY, VERB_ANY, 0, "Print one or more UUIDs");`
  - `printf` (function, line 212) `printf("%s [OPTIONS...] COMMAND\n\n" "%sGenerate and print 128-bit identifiers.%s\n" "\nCommands:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 219) `table_print(verbs, stdout);`
  - `VERB_COMMON_HELP` (function, line 227) `VERB_COMMON_HELP(help);`
  - `version` (function, line 243) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_LONG` (function, line 254) `OPTION_LONG("json", "FORMAT", "Output inspection data in JSON (takes one of pretty, short, off)"): r = parse_json_argument(arg, &arg_json_format_flags);`
  - `OPTION` (function, line 277) `OPTION('a', "app-specific", "ID", "Generate app-specific IDs"): r = id128_from_string_nonzero(arg, &arg_app);`
  - `log_setup` (function, line 297) `log_setup();`
  - `dispatch_verb_with_args` (function, line 304) `return dispatch_verb_with_args(args, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 307) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/format-table.h`, `src/shared/gpt.h`, `src/shared/id128-print.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`

## src/include/musl/gnu/libc-version.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `gnu_get_libc_version` (function, line 5) `static inline const char* gnu_get_libc_version(void)`
- Depends on: `src/include/uapi/linux/stddef.h`
- Imported by: `src/shared/condition.c`, `src/test/test-condition.c`, `src/test/test-execute.c`

## src/include/musl/netinet/if_ether.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ether_arp` (struct, line 22)
  - `arp_hrd` (macro, line 29) `#define arp_hrd`
  - `arp_pro` (macro, line 30) `#define arp_pro`
  - `arp_hln` (macro, line 31) `#define arp_hln`
  - `arp_pln` (macro, line 32) `#define arp_pln`
  - `arp_op` (macro, line 33) `#define arp_op`
- Depends on: `src/include/override/net/if_arp.h`, `src/include/uapi/linux/if_ether.h`
- Imported by: `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/test-ipv4ll.c`

## src/include/override/netinet/in.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_addr_t` (type_alias, line 18) `typedef uint32_t in_addr_t;`
  - `in6addr_any` (variable, line 13) `extern const struct in6_addr in6addr_any;`
  - `in6addr_loopback` (variable, line 15) `extern const struct in6_addr in6addr_loopback;`
  - `INET_ADDRSTRLEN` (macro, line 10) `#define INET_ADDRSTRLEN`
  - `INET6_ADDRSTRLEN` (macro, line 12) `#define INET6_ADDRSTRLEN`
  - `IN6ADDR_ANY_INIT` (macro, line 16) `#define IN6ADDR_ANY_INIT`
  - `IN6ADDR_LOOPBACK_INIT` (macro, line 17) `#define IN6ADDR_LOOPBACK_INIT`
- Depends on: `src/include/override/sys/socket.h`, `src/include/uapi/linux/in.h`, `src/include/uapi/linux/in6.h`, `src/include/uapi/linux/ipv6.h`, `src/include/uapi/linux/stddef.h`
- Imported by: `src/basic/arphrd-util.c`, `src/basic/ether-addr-util.h`, `src/basic/in-addr-util.h`, `src/basic/missing-network.h`, `src/basic/socket-util.h`, `src/core/bpf/socket-bind/socket-bind.bpf.c`, `src/journal/test-journald-config.c`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-network.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-types-genl.c`, `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-resolve/test-resolve.c`, `src/network/netdev/bond.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-address-label.h`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-dhcp-server-static-lease.h`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ndisc.h`, `src/network/networkd-setlink.c`, `src/network/networkd-state-file.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/test-dnssec.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/shared/dns-domain.c`, `src/shared/dns-rr.h`, `src/shared/socket-label.c`, `src/systemd/sd-dhcp-server.h`, `src/test/test-capability-util.c`, `src/test/test-in-addr-util.c`, `src/test/test-ip-protocol-list.c`, `src/test/test-json.c`, `src/test/test-parse-helpers.c`, `src/timesync/timesyncd-manager.c`

## src/include/uapi/linux/hdlc/ioctl.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `sync_serial_settings` (struct, line 40)
  - `te1_settings` (struct, line 46)
  - `raw_hdlc_proto` (struct, line 53)
  - `fr_proto` (struct, line 58)
  - `fr_proto_pvc` (struct, line 68)
  - `fr_proto_pvc_info` (struct, line 72)
  - `cisco_proto` (struct, line 77)
  - `x25_hdlc_proto` (struct, line 82)
  - `__HDLC_IOCTL_H__` (macro, line 3) `#define __HDLC_IOCTL_H__`
  - `GENERIC_HDLC_VERSION` (macro, line 4) `#define GENERIC_HDLC_VERSION`
  - `CLOCK_DEFAULT` (macro, line 7) `#define CLOCK_DEFAULT`
  - `CLOCK_EXT` (macro, line 9) `#define CLOCK_EXT`
  - `CLOCK_INT` (macro, line 10) `#define CLOCK_INT`
  - `CLOCK_TXINT` (macro, line 11) `#define CLOCK_TXINT`
  - `CLOCK_TXFROMRX` (macro, line 12) `#define CLOCK_TXFROMRX`
  - `ENCODING_DEFAULT` (macro, line 13) `#define ENCODING_DEFAULT`
  - `ENCODING_NRZ` (macro, line 16) `#define ENCODING_NRZ`
  - `ENCODING_NRZI` (macro, line 17) `#define ENCODING_NRZI`
  - `ENCODING_FM_MARK` (macro, line 18) `#define ENCODING_FM_MARK`
  - `ENCODING_FM_SPACE` (macro, line 19) `#define ENCODING_FM_SPACE`
  - `ENCODING_MANCHESTER` (macro, line 20) `#define ENCODING_MANCHESTER`
  - `PARITY_DEFAULT` (macro, line 21) `#define PARITY_DEFAULT`
  - `PARITY_NONE` (macro, line 24) `#define PARITY_NONE`
  - `PARITY_CRC16_PR0` (macro, line 25) `#define PARITY_CRC16_PR0`
  - `PARITY_CRC16_PR1` (macro, line 26) `#define PARITY_CRC16_PR1`
  - `PARITY_CRC16_PR0_CCITT` (macro, line 27) `#define PARITY_CRC16_PR0_CCITT`
  - `PARITY_CRC16_PR1_CCITT` (macro, line 28) `#define PARITY_CRC16_PR1_CCITT`
  - `PARITY_CRC32_PR0_CCITT` (macro, line 29) `#define PARITY_CRC32_PR0_CCITT`
  - `PARITY_CRC32_PR1_CCITT` (macro, line 30) `#define PARITY_CRC32_PR1_CCITT`
  - `LMI_DEFAULT` (macro, line 31) `#define LMI_DEFAULT`
  - `LMI_NONE` (macro, line 33) `#define LMI_NONE`
  - `LMI_ANSI` (macro, line 34) `#define LMI_ANSI`
  - `LMI_CCITT` (macro, line 35) `#define LMI_CCITT`
  - `LMI_CISCO` (macro, line 36) `#define LMI_CISCO`
- Imported by: `src/basic/btrfs.c`, `src/basic/chattr-util.c`, `src/basic/fd-util.c`, `src/basic/namespace-util.c`, `src/basic/pidfd-util.c`, `src/basic/random-util.c`, `src/basic/socket-util.c`, `src/basic/terminal-util.c`, `src/core/exec-invoke.c`, `src/core/manager.c`, `src/home/homed-manager.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/include/override/linux/xfs.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/pidfd.h`, `src/include/uapi/linux/auto_fs.h`, `src/include/uapi/linux/btrfs.h`, `src/include/uapi/linux/fs.h`, `src/include/uapi/linux/fscrypt.h`, `src/include/uapi/linux/fsverity.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/input.h`, `src/journal/bsod.c`, `src/journal/fuzz-journald-stream.c`, `src/journal/journald-manager.c`, `src/journal/journald-sync.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/network/netdev/tuntap.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/repart/repart.c`, `src/resolve/test-resolved-stream.c`, `src/shared/blockdev-util.c`, `src/shared/btrfs-util.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/dm-util.c`, `src/shared/ethtool-util.c`, `src/shared/hibernate-util.c`, `src/shared/install-file.c`, `src/shared/loop-util.c`, `src/shared/ptyfwd.c`, `src/shared/reboot-util.c`, `src/shared/reread-partition-table.c`, `src/shared/resize-fs.c`, `src/shared/watchdog.c`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/test/test-copy.c`, `src/test/test-loop-block.c`, `src/test/test-terminal-util.c`, `src/timedate/hwclock-util.c`, `src/udev/ata_id/ata_id.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/mtd_probe/mtd_probe.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-worker.c`, `src/udev/v4l_id/v4l_id.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn-util.c`

## src/include/uapi/linux/netfilter_ipv4/ip_tables.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `ipt_ip` (struct, line 69)
  - `ipt_entry` (struct, line 104)
  - `ipt_icmp` (struct, line 145)
  - `ipt_getinfo` (struct, line 155)
  - `ipt_replace` (struct, line 177)
  - `ipt_get_entries` (struct, line 208)
  - `ipt_get_target` (function, line 220) `static __inline__ struct xt_entry_target *
ipt_get_target(struct ipt_entry *e)`
  - `_IPTABLES_H` (macro, line 17) `#define _IPTABLES_H`
  - `IPT_FUNCTION_MAXNAMELEN` (macro, line 25) `#define IPT_FUNCTION_MAXNAMELEN`
  - `IPT_TABLE_MAXNAMELEN` (macro, line 27) `#define IPT_TABLE_MAXNAMELEN`
  - `ipt_match` (macro, line 28) `#define ipt_match`
  - `ipt_target` (macro, line 29) `#define ipt_target`
  - `ipt_table` (macro, line 30) `#define ipt_table`
  - `ipt_get_revision` (macro, line 31) `#define ipt_get_revision`
  - `ipt_entry_match` (macro, line 32) `#define ipt_entry_match`
  - `ipt_entry_target` (macro, line 33) `#define ipt_entry_target`
  - `ipt_standard_target` (macro, line 34) `#define ipt_standard_target`
  - `ipt_error_target` (macro, line 35) `#define ipt_error_target`
  - `ipt_counters` (macro, line 36) `#define ipt_counters`
  - `IPT_CONTINUE` (macro, line 37) `#define IPT_CONTINUE`
  - `IPT_RETURN` (macro, line 38) `#define IPT_RETURN`
  - `ipt_udp` (macro, line 42) `#define ipt_udp`
  - `ipt_tcp` (macro, line 43) `#define ipt_tcp`
  - `IPT_TCP_INV_SRCPT` (macro, line 44) `#define IPT_TCP_INV_SRCPT`
  - `IPT_TCP_INV_DSTPT` (macro, line 45) `#define IPT_TCP_INV_DSTPT`
  - `IPT_TCP_INV_FLAGS` (macro, line 46) `#define IPT_TCP_INV_FLAGS`
  - `IPT_TCP_INV_OPTION` (macro, line 47) `#define IPT_TCP_INV_OPTION`
  - `IPT_TCP_INV_MASK` (macro, line 48) `#define IPT_TCP_INV_MASK`
  - `IPT_UDP_INV_SRCPT` (macro, line 49) `#define IPT_UDP_INV_SRCPT`
  - `IPT_UDP_INV_DSTPT` (macro, line 50) `#define IPT_UDP_INV_DSTPT`
  - `IPT_UDP_INV_MASK` (macro, line 51) `#define IPT_UDP_INV_MASK`
  - `ipt_counters_info` (macro, line 54) `#define ipt_counters_info`
  - `IPT_STANDARD_TARGET` (macro, line 56) `#define IPT_STANDARD_TARGET`
  - `IPT_ERROR_TARGET` (macro, line 58) `#define IPT_ERROR_TARGET`
  - `IPT_MATCH_ITERATE` (macro, line 61) `#define IPT_MATCH_ITERATE(e, fn, args...)`
  - `IPT_ENTRY_ITERATE` (macro, line 65) `#define IPT_ENTRY_ITERATE(entries, size, fn, args...)`
  - `IPT_F_FRAG` (macro, line 87) `#define IPT_F_FRAG`
  - `IPT_F_GOTO` (macro, line 88) `#define IPT_F_GOTO`
  - `IPT_F_MASK` (macro, line 89) `#define IPT_F_MASK`
  - `IPT_INV_VIA_IN` (macro, line 92) `#define IPT_INV_VIA_IN`
  - `IPT_INV_VIA_OUT` (macro, line 93) `#define IPT_INV_VIA_OUT`
  - `IPT_INV_TOS` (macro, line 94) `#define IPT_INV_TOS`
  - `IPT_INV_SRCIP` (macro, line 95) `#define IPT_INV_SRCIP`
  - `IPT_INV_DSTIP` (macro, line 96) `#define IPT_INV_DSTIP`
  - `IPT_INV_FRAG` (macro, line 97) `#define IPT_INV_FRAG`
  - `IPT_INV_PROTO` (macro, line 98) `#define IPT_INV_PROTO`
  - `IPT_INV_MASK` (macro, line 99) `#define IPT_INV_MASK`
  - `IPT_BASE_CTL` (macro, line 132) `#define IPT_BASE_CTL`
  - `IPT_SO_SET_REPLACE` (macro, line 133) `#define IPT_SO_SET_REPLACE`
  - `IPT_SO_SET_ADD_COUNTERS` (macro, line 135) `#define IPT_SO_SET_ADD_COUNTERS`
  - `IPT_SO_SET_MAX` (macro, line 136) `#define IPT_SO_SET_MAX`
  - `IPT_SO_GET_INFO` (macro, line 137) `#define IPT_SO_GET_INFO`
  - `IPT_SO_GET_ENTRIES` (macro, line 139) `#define IPT_SO_GET_ENTRIES`
  - `IPT_SO_GET_REVISION_MATCH` (macro, line 140) `#define IPT_SO_GET_REVISION_MATCH`
  - `IPT_SO_GET_REVISION_TARGET` (macro, line 141) `#define IPT_SO_GET_REVISION_TARGET`
  - `IPT_SO_GET_MAX` (macro, line 142) `#define IPT_SO_GET_MAX`
  - `IPT_ICMP_INV` (macro, line 152) `#define IPT_ICMP_INV`
- Depends on: `src/include/uapi/linux/if.h`, `src/include/uapi/linux/netfilter/x_tables.h`, `src/include/uapi/linux/netfilter/xt_tcpudp.h`, `src/include/uapi/linux/netfilter_ipv4.h`, `src/include/uapi/linux/sched/types.h`

## src/include/uapi/linux/sched/types.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note
- Language: h
- Symbols:
  - `sched_attr` (struct, line 98)
  - `_LINUX_SCHED_TYPES_H` (macro, line 3) `#define _LINUX_SCHED_TYPES_H`
  - `SCHED_ATTR_SIZE_VER0` (macro, line 6) `#define SCHED_ATTR_SIZE_VER0`
  - `SCHED_ATTR_SIZE_VER1` (macro, line 8) `#define SCHED_ATTR_SIZE_VER1`
- Imported by: `man/print-unit-path-call-method.c`, `man/print-unit-path.c`, `src/basic/basic-forward.h`, `src/core/bpf/restrict-fs/restrict-fs.bpf.c`, `src/core/bpf/socket-bind/socket-bind-api.bpf.h`, `src/core/bpf/socket-bind/socket-bind.bpf.c`, `src/include/override/sched.h`, `src/include/override/sys/kcmp.h`, `src/include/override/sys/pidfd.h`, `src/include/uapi/linux/auto_fs.h`, `src/include/uapi/linux/bpf.h`, `src/include/uapi/linux/btrfs.h`, `src/include/uapi/linux/btrfs_tree.h`, `src/include/uapi/linux/can/netlink.h`, `src/include/uapi/linux/capability.h`, `src/include/uapi/linux/cfm_bridge.h`, `src/include/uapi/linux/coredump.h`, `src/include/uapi/linux/dm-ioctl.h`, `src/include/uapi/linux/ethtool.h`, `src/include/uapi/linux/fib_rules.h`, `src/include/uapi/linux/filter.h`, `src/include/uapi/linux/fs.h`, `src/include/uapi/linux/fscrypt.h`, `src/include/uapi/linux/fsverity.h`, `src/include/uapi/linux/genetlink.h`, `src/include/uapi/linux/hidraw.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_addr.h`, `src/include/uapi/linux/if_addrlabel.h`, `src/include/uapi/linux/if_bonding.h`, `src/include/uapi/linux/if_bridge.h`, `src/include/uapi/linux/if_ether.h`, `src/include/uapi/linux/if_link.h`, `src/include/uapi/linux/if_macsec.h`, `src/include/uapi/linux/if_packet.h`, `src/include/uapi/linux/if_tun.h`, `src/include/uapi/linux/if_tunnel.h`, `src/include/uapi/linux/in.h`, `src/include/uapi/linux/in6.h`, `src/include/uapi/linux/input.h`, `src/include/uapi/linux/input.h`, `src/include/uapi/linux/ioprio.h`, `src/include/uapi/linux/ip.h`, `src/include/uapi/linux/ip6_tunnel.h`, `src/include/uapi/linux/ipv6.h`, `src/include/uapi/linux/ipv6_route.h`, `src/include/uapi/linux/keyctl.h`, `src/include/uapi/linux/l2tp.h`, `src/include/uapi/linux/loop.h`, `src/include/uapi/linux/mount.h`, `src/include/uapi/linux/mrp_bridge.h`, `src/include/uapi/linux/neighbour.h`, `src/include/uapi/linux/netfilter.h`, `src/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h`, `src/include/uapi/linux/netfilter/nfnetlink.h`, `src/include/uapi/linux/netfilter/nfnetlink_compat.h`, `src/include/uapi/linux/netfilter/x_tables.h`, `src/include/uapi/linux/netfilter/xt_addrtype.h`, `src/include/uapi/linux/netfilter/xt_tcpudp.h`, `src/include/uapi/linux/netfilter_ipv4/ip_tables.h`, `src/include/uapi/linux/netlink.h`, `src/include/uapi/linux/nexthop.h`, `src/include/uapi/linux/nl80211.h`, `src/include/uapi/linux/pkt_sched.h`, `src/include/uapi/linux/prctl.h`, `src/include/uapi/linux/rtnetlink.h`, `src/include/uapi/linux/stat.h`, `src/include/uapi/linux/vm_sockets.h`, `src/include/uapi/linux/xattr.h`, `src/libudev/libudev.h`, `src/systemd/_sd-common.h`, `src/ukify/ukify.py`, `test/integration-tests/integration-test-wrapper.py`

## src/keyutil/keyutil.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 38) `static int help(void)`
  - `verb_help` (function, line 83) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 87) `static int parse_argv(int argc, char *argv[])`
  - `verb_validate` (function, line 198) `static int verb_validate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_extract_public` (function, line 253) `static int verb_extract_public(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_extract_certificate` (function, line 320) `static int verb_extract_certificate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_pkcs7` (function, line 347) `static int verb_pkcs7(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 430) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 30) `STATIC_DESTRUCTOR_REGISTER(arg_private_key, freep);`
  - `printf` (function, line 46) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sPerform various operations on private keys and certificates.%6$s\n" "\n%3$sCommands:%4$s\n" " validate Load and validate the given certificate and priva`
  - `assert` (function, line 116) `assert(argc >= 0);`
  - `version` (function, line 125) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 188) `default: assert_not_reached();`
  - `puts` (function, line 249) `puts("OK");`
  - `log_error_errno` (function, line 313) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "One of --certificate=, or --private-key= must be specified");`
  - `ASN1_STRING_set0` (function, line 401) `ASN1_STRING_set0(pkcs7->d.sign->contents->d.data, TAKE_PTR(content), content_len);`
  - `log_setup` (function, line 442) `log_setup();`
  - `dispatch_verb` (function, line 448) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 451) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/getopt.h`, `src/shared/ask-password-api.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`

## src/libsystemd/sd-common/sd-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_event` (type_alias, line 11) `typedef struct sd_event sd_event;`
  - `sd_event_source` (type_alias, line 13) `typedef struct sd_event_source sd_event_source;`
  - `sd_event_destroy_t` (type_alias, line 20) `typedef _sd_destroy_t sd_event_destroy_t;`
  - `sd_json_variant` (type_alias, line 31) `typedef struct sd_json_variant sd_json_variant;`
  - `sd_bus` (type_alias, line 33) `typedef struct sd_bus sd_bus;`
  - `sd_bus_error` (type_alias, line 35) `typedef struct sd_bus_error sd_bus_error;`
  - `sd_bus_error_map` (type_alias, line 36) `typedef struct sd_bus_error_map sd_bus_error_map;`
  - `sd_bus_message` (type_alias, line 37) `typedef struct sd_bus_message sd_bus_message;`
  - `sd_bus_slot` (type_alias, line 38) `typedef struct sd_bus_slot sd_bus_slot;`
  - `sd_bus_creds` (type_alias, line 39) `typedef struct sd_bus_creds sd_bus_creds;`
  - `sd_bus_track` (type_alias, line 40) `typedef struct sd_bus_track sd_bus_track;`
  - `sd_bus_vtable` (type_alias, line 41) `typedef struct sd_bus_vtable sd_bus_vtable;`
  - `sd_bus_destroy_t` (type_alias, line 49) `typedef _sd_destroy_t sd_bus_destroy_t;`
  - `sd_device` (type_alias, line 54) `typedef struct sd_device sd_device;`
  - `sd_device_enumerator` (type_alias, line 56) `typedef struct sd_device_enumerator sd_device_enumerator;`
  - `sd_device_monitor` (type_alias, line 57) `typedef struct sd_device_monitor sd_device_monitor;`
  - `sd_netlink` (type_alias, line 58) `typedef struct sd_netlink sd_netlink;`
  - `sd_netlink_message` (type_alias, line 60) `typedef struct sd_netlink_message sd_netlink_message;`
  - `sd_netlink_slot` (type_alias, line 61) `typedef struct sd_netlink_slot sd_netlink_slot;`
  - `sd_netlink_destroy_t` (type_alias, line 64) `typedef _sd_destroy_t sd_netlink_destroy_t;`
  - `sd_network_monitor` (type_alias, line 65) `typedef struct sd_network_monitor sd_network_monitor;`
  - `sd_ipv4ll` (type_alias, line 77) `typedef struct sd_ipv4ll sd_ipv4ll;`
  - `sd_dhcp_client` (type_alias, line 79) `typedef struct sd_dhcp_client sd_dhcp_client;`
  - `sd_dhcp_lease` (type_alias, line 80) `typedef struct sd_dhcp_lease sd_dhcp_lease;`
  - `sd_dhcp_route` (type_alias, line 81) `typedef struct sd_dhcp_route sd_dhcp_route;`
  - `sd_dns_resolver` (type_alias, line 82) `typedef struct sd_dns_resolver sd_dns_resolver;`
  - `sd_dhcp_server` (type_alias, line 83) `typedef struct sd_dhcp_server sd_dhcp_server;`
  - `sd_ndisc` (type_alias, line 84) `typedef struct sd_ndisc sd_ndisc;`
  - `sd_radv` (type_alias, line 85) `typedef struct sd_radv sd_radv;`
  - `sd_dhcp6_client` (type_alias, line 86) `typedef struct sd_dhcp6_client sd_dhcp6_client;`
  - `sd_dhcp6_lease` (type_alias, line 87) `typedef struct sd_dhcp6_lease sd_dhcp6_lease;`
  - `sd_lldp_tx` (type_alias, line 88) `typedef struct sd_lldp_tx sd_lldp_tx;`
  - `sd_lldp_rx` (type_alias, line 89) `typedef struct sd_lldp_rx sd_lldp_rx;`
  - `sd_lldp_neighbor` (type_alias, line 90) `typedef struct sd_lldp_neighbor sd_lldp_neighbor;`
  - `ICMP6Packet` (type_alias, line 91) `typedef struct ICMP6Packet ICMP6Packet;`
  - `sd_varlink` (type_alias, line 115) `typedef struct sd_varlink sd_varlink;`
  - `sd_varlink_server` (type_alias, line 117) `typedef struct sd_varlink_server sd_varlink_server;`
  - `sd_varlink_field` (type_alias, line 118) `typedef struct sd_varlink_field sd_varlink_field;`
  - `sd_varlink_symbol` (type_alias, line 119) `typedef struct sd_varlink_symbol sd_varlink_symbol;`
  - `sd_varlink_interface` (type_alias, line 120) `typedef struct sd_varlink_interface sd_varlink_interface;`
  - `sd_journal` (type_alias, line 123) `typedef struct sd_journal sd_journal;`
  - `sd_resolve` (type_alias, line 125) `typedef struct sd_resolve sd_resolve;`
  - `sd_resolve_query` (type_alias, line 127) `typedef struct sd_resolve_query sd_resolve_query;`
  - `sd_hwdb` (type_alias, line 128) `typedef struct sd_hwdb sd_hwdb;`
  - `void` (function, line 7) `typedef void (*_sd_destroy_t)(void *userdata);`
  - `int` (function, line 14) `typedef int (*sd_event_handler_t)(sd_event_source *s, void *userdata);`
  - `ENUM_TYPE_S64` (function, line 21) `enum ENUM_TYPE_S64(sd_json_format_flags_t);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/libsystemd-network/arp-util.h`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-client-internal.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/dhcp-packet.h`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/dhcp-server-lease-internal.h`, `src/libsystemd-network/dhcp6-client-internal.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/dns-resolver-internal.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-util.h`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/lldp-rx-internal.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-neighbor-internal.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/ndisc-redirect-internal.h`, `src/libsystemd-network/ndisc-router-solicit-internal.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd-network/network-internal.h`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd/sd-bus/bus-container.h`, `src/libsystemd/sd-bus/bus-control.h`, `src/libsystemd/sd-bus/bus-creds.h`, `src/libsystemd/sd-bus/bus-dump.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-forward.h`, `src/libsystemd/sd-bus/bus-kernel.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/libsystemd/sd-bus/bus-socket.h`, `src/libsystemd/sd-bus/bus-track.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/libsystemd/sd-device/device-enumerator-private.h`, `src/libsystemd/sd-device/device-filter.h`, `src/libsystemd/sd-device/device-internal.h`, `src/libsystemd/sd-device/device-monitor-private.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-hwdb/hwdb-internal.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-journal/audit-type.h`, `src/libsystemd/sd-journal/catalog.h`, `src/libsystemd/sd-journal/fsprg.h`, `src/libsystemd/sd-journal/journal-authenticate.h`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.h`, `src/libsystemd/sd-journal/lookup3.h`, `src/libsystemd/sd-journal/mmap-cache.h`, `src/libsystemd/sd-json/json-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-netlink/netlink-genl.h`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-netlink/netlink-slot.h`, `src/libsystemd/sd-netlink/netlink-types.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/libsystemd/sd-varlink/varlink-internal.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/reread-partition-table.h`, `src/shared/shared-forward.h`

## src/libsystemd/sd-daemon/sd-daemon.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unsetenv_listen` (function, line 33) `static void unsetenv_listen(bool unset_environment)`
  - `sd_listen_fds` (function, line 43) `_public_ int sd_listen_fds(int unset_environment)`
  - `sd_listen_fds_with_names` (function, line 110) `_public_ int sd_listen_fds_with_names(int unset_environment, char ***ret_names)`
  - `sd_is_fifo` (function, line 149) `_public_ int sd_is_fifo(int fd, const char *path)`
  - `sd_is_special` (function, line 177) `_public_ int sd_is_special(int fd, const char *path)`
  - `is_socket_internal` (function, line 210) `static int is_socket_internal(int fd, int type, int listening)`
  - `sd_is_socket` (function, line 253) `_public_ int sd_is_socket(int fd, int family, int type, int listening)`
  - `sd_is_socket_inet` (function, line 279) `_public_ int sd_is_socket_inet(int fd, int family, int type, int listening, uint16_t port)`
  - `sd_is_socket_sockaddr` (function, line 317) `_public_ int sd_is_socket_sockaddr(int fd, int type, const struct sockaddr* addr, unsigned addr_l...`
  - `sd_is_socket_unix` (function, line 375) `_public_ int sd_is_socket_unix(int fd, int type, int listening, const char *path, size_t length)`
  - `sd_is_mq` (function, line 418) `_public_ int sd_is_mq(int fd, const char *path)`
  - `vsock_bind_privileged_port` (function, line 457) `static int vsock_bind_privileged_port(int fd)`
  - `pid_notify_with_fds_internal` (function, line 474) `static int pid_notify_with_fds_internal(
                pid_t pid,
                const char *s...`
  - `unsetenv_notify` (function, line 644) `static void unsetenv_notify(bool unset_environment)`
  - `sd_pid_notify_with_fds` (function, line 651) `_public_ int sd_pid_notify_with_fds(
                pid_t pid,
                int unset_environ...`
  - `sd_pid_notify_barrier` (function, line 665) `_public_ int sd_pid_notify_barrier(pid_t pid, int unset_environment, uint64_t timeout)`
  - `sd_notify_barrier` (function, line 693) `_public_ int sd_notify_barrier(int unset_environment, uint64_t timeout)`
  - `sd_pid_notify` (function, line 697) `_public_ int sd_pid_notify(pid_t pid, int unset_environment, const char *state)`
  - `sd_notify` (function, line 701) `_public_ int sd_notify(int unset_environment, const char *state)`
  - `sd_pid_notifyf` (function, line 705) `_public_ int sd_pid_notifyf(pid_t pid, int unset_environment, const char *format, ...)`
  - `sd_notifyf` (function, line 729) `_public_ int sd_notifyf(int unset_environment, const char *format, ...)`
  - `sd_pid_notifyf_with_fds` (function, line 753) `_public_ int sd_pid_notifyf_with_fds(
                pid_t pid,
                int unset_enviro...`
  - `sd_pidfd_get_inode_id` (function, line 782) `_public_ int sd_pidfd_get_inode_id(int pidfd, uint64_t *ret)`
  - `sd_booted` (function, line 803) `_public_ int sd_booted(void)`
  - `unsetenv_watchdog` (function, line 818) `static void unsetenv_watchdog(bool unset_environment)`
  - `sd_watchdog_enabled` (function, line 826) `_public_ int sd_watchdog_enabled(int unset_environment, uint64_t *usec)`
  - `assert_se` (function, line 37) `assert_se(unsetenv("LISTEN_PID") == 0);`
  - `assert_cc` (function, line 91) `assert_cc(SD_LISTEN_FDS_START < INT_MAX);`
  - `assert_return` (function, line 152) `assert_return(fd >= 0, -EBADF);`
  - `stat_inode_same` (function, line 171) `return stat_inode_same(&st_path, &st_fd);`
  - `assert` (function, line 465) `assert(fd >= 0);`
  - `getuid` (function, line 557) `getuid() != geteuid() || getgid() != getegid();`
  - `memcpy` (function, line 575) `memcpy(CMSG_DATA(cmsg), fds, sizeof(int) * n_fds);`
  - `log_debug` (function, line 639) `log_debug("Notify message sent to '%s': \"%s\"", e, escaped ?: state);`
  - `va_start` (function, line 712) `va_start(ap, format);`
  - `va_end` (function, line 715) `va_end(ap);`
  - `pidfd_check_pidfs` (function, line 790) `* instead pidfd_check_pidfs() will allocate one internally. */ r = pidfd_check_pidfs(/* pid_fd= */ -EBADF);`
  - `pidfd_get_inode_id_impl` (function, line 800) `return pidfd_get_inode_id_impl(pidfd, ret);`
  - `SNDBUF_SIZE` (macro, line 31) `#define SNDBUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/override/netinet/in.h`, `src/systemd/sd-daemon.h`

## src/machine-id-setup/machine-id-setup-main.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 57) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 137) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 24) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `printf` (function, line 36) `printf("%1$s [OPTIONS...]\n" "\n%2$sInitialize /etc/machine-id from a random source.%4$s\n" "\n%3$sCommands:%4$s\n" " --commit Commit transient ID\n" " -h --help Show this help\n" " --version Show pac`
  - `assert` (function, line 81) `assert(argc >= 0);`
  - `version` (function, line 91) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 123) `default: assert_not_reached();`
  - `log_setup` (function, line 142) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 202) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/loop-util.h`, `src/shared/machine-id-setup.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`

## src/measure/measure-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PcrState` (struct, line 397)
  - `free_sections` (function, line 58) `static void free_sections(char*(*sections)[_UNIFIED_SECTION_MAX])`
  - `help` (function, line 65) `static int help(void)`
  - `verb_help` (function, line 129) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `normalize_phase` (function, line 133) `static char *normalize_phase(const char *s)`
  - `parse_argv` (function, line 148) `static int parse_argv(int argc, char *argv[])`
  - `pcr_state_free_all` (function, line 404) `static void pcr_state_free_all(PcrState **pcr_state)`
  - `evp_md_ctx_free_all` (function, line 419) `static void evp_md_ctx_free_all(EVP_MD_CTX **md[])`
  - `pcr_state_extend` (function, line 431) `static int pcr_state_extend(PcrState *pcr_state, const void *data, size_t sz)`
  - `measure_kernel` (function, line 467) `static int measure_kernel(PcrState *pcr_states, size_t n)`
  - `measure_phase` (function, line 589) `static int measure_phase(PcrState *pcr_states, size_t n, const char *phase)`
  - `STRV_FOREACH` (function, line 604) `STRV_FOREACH(word, l)`
  - `pcr_states_allocate` (function, line 637) `static int pcr_states_allocate(PcrState **ret)`
  - `STRV_FOREACH` (function, line 647) `STRV_FOREACH(d, arg_banks)`
  - `pcr_states_save` (function, line 678) `static int pcr_states_save(PcrState *pcr_states, size_t n)`
  - `pcr_states_restore` (function, line 698) `static void pcr_states_restore(PcrState *pcr_states, size_t n)`
  - `verb_calculate` (function, line 711) `static int verb_calculate(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 742) `STRV_FOREACH(phase, arg_phase)`
  - `build_policy_digest` (function, line 801) `static int build_policy_digest(bool sign)`
  - `STRV_FOREACH` (function, line 910) `STRV_FOREACH(phase, arg_phase)`
  - `verb_sign` (function, line 992) `static int verb_sign(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_policy_digest` (function, line 996) `static int verb_policy_digest(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `compare_reported_pcr_nr` (function, line 1000) `static int compare_reported_pcr_nr(uint32_t pcr, const char *varname, const char *description)`
  - `validate_stub` (function, line 1022) `static int validate_stub(void)`
  - `STRV_FOREACH` (function, line 1042) `STRV_FOREACH(bank, arg_banks)`
  - `verb_status` (function, line 1065) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1073) `STRV_FOREACH(bank, arg_banks)`
  - `measure_main` (function, line 1149) `static int measure_main(int argc, char *argv[])`
  - `run` (function, line 1162) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 48) `STATIC_DESTRUCTOR_REGISTER(arg_banks, strv_freep);`
  - `free` (function, line 61) `free((*sections)[c]);`
  - `printf` (function, line 73) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sPre-calculate and sign PCR hash for a unified kernel image (UKI).%6$s\n" "\n%3$sCommands:%4$s\n" " status Show current PCR values\n" " calculate Calcula`
  - `strv_join` (function, line 146) `return strv_join(strv_remove(l, ""), ":");`
  - `assert` (function, line 214) `assert(argc >= 0);`
  - `assert_cc` (function, line 219) `assert_cc(_ARG_SECTION_FIRST + _UNIFIED_SECTION_MAX == _ARG_SECTION_LAST + 1);`
  - `version` (function, line 226) `case ARG_VERSION: return version();`
  - `free_and_replace` (function, line 310) `free_and_replace(arg_tpm2_device, device);`
  - `assert_not_reached` (function, line 349) `default: assert_not_reached();`
  - `strv_sort_uniq` (function, line 366) `strv_sort_uniq(arg_banks);`
  - `log_debug` (function, line 391) `log_debug("Measuring boot phases: %s", j);`
  - `EVP_MD_CTX_free` (function, line 427) `EVP_MD_CTX_free((*md)[i]);`
  - `memcpy` (function, line 499) `memcpy(pcr_states[i].value, v, sz);`
  - `assert_se` (function, line 652) `assert_se(implementation = EVP_get_digestbyname(*d));`
  - `fflush` (function, line 754) `fflush(stdout);`
  - `fprintf` (function, line 755) `fprintf(stderr, "%s# PCR[%i] Phase <%s>%s\n", ansi_grey(), TPM2_PCR_KERNEL_BOOT, isempty(*phase) ? ":" : *phase, ansi_normal());`
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 775) `SD_JSON_BUILD_PAIR_CONDITION(!isempty(*phase), "phase", SD_JSON_BUILD_STRING(*phase)), SD_JSON_BUILD_PAIR_INTEGER("pcr", TPM2_PCR_KERNEL_BOOT), SD_JSON_BUILD_PAIR_HEX("hash", pcr_states[i].value, pcr_`
  - `sd_json_variant_dump` (function, line 795) `sd_json_variant_dump(w, arg_json_format_flags, stdout, NULL);`
  - `TPM2B_DIGEST_MAKE` (function, line 926) `TPM2B_DIGEST_MAKE(p->value, p->value_size));`
  - `SD_JSON_BUILD_PAIR_VARIANT` (function, line 962) `SD_JSON_BUILD_PAIR_VARIANT("pcrs", a), /* PCR mask */ SD_JSON_BUILD_PAIR_CONDITION(pubkey_fp_size > 0, "pkfp", SD_JSON_BUILD_HEX(pubkey_fp, pubkey_fp_size)), /* SHA256 fingerprint of public key (DER) `
  - `SD_JSON_BUILD_PAIR_INTEGER` (function, line 1123) `SD_JSON_BUILD_PAIR_INTEGER("pcr", TPM2_PCR_KERNEL_BOOT), SD_JSON_BUILD_PAIR_HEX("hash", h, l));`
  - `dispatch_verb` (function, line 1159) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 1165) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1174) `DEFINE_MAIN_FUNCTION(run);`
  - `BUFFER_SIZE` (macro, line 465) `#define BUFFER_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/tpm2-pcr.h`, `src/fundamental/uki.h`, `src/include/musl/getopt.h`, `src/shared/ask-password-api.h`, `src/shared/efi-loader.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`

## src/modules-load/modules-load.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `modules_list_append_suffix` (function, line 35) `static int modules_list_append_suffix(OrderedSet **module_set, char *modp)`
  - `modules_list_append_dup` (function, line 62) `static int modules_list_append_dup(OrderedSet **module_set, const char *module)`
  - `parse_proc_cmdline_item` (function, line 73) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `apply_file` (function, line 89) `static int apply_file(FILE *f, const char *filename, OrderedSet **module_set)`
  - `apply_file_from_path` (function, line 115) `static int apply_file_from_path(const char *path, OrderedSet **module_set)`
  - `apply_conf_file` (function, line 129) `static int apply_conf_file(ConfFile *c, OrderedSet **module_set)`
  - `do_direct_probe` (function, line 143) `static int do_direct_probe(OrderedSet *module_set)`
  - `ORDERED_SET_FOREACH` (function, line 152) `ORDERED_SET_FOREACH(module, module_set)`
  - `enqueue_module_to_load` (function, line 161) `static int enqueue_module_to_load(int sock, const char *module)`
  - `dequeue_module_to_load` (function, line 174) `static int dequeue_module_to_load(int sock, char *buffer, size_t buffer_len)`
  - `run_prober` (function, line 195) `static int run_prober(int sock)`
  - `prober_thread` (function, line 227) `static void *prober_thread(void *arg)`
  - `create_worker_threads` (function, line 232) `static int create_worker_threads(size_t n_threads, void *arg, pthread_t **ret_threads, size_t *re...`
  - `destroy_worker_threads` (function, line 277) `static int destroy_worker_threads(pthread_t **threads, size_t n_threads)`
  - `determine_num_worker_threads` (function, line 299) `static unsigned determine_num_worker_threads(unsigned n_modules)`
  - `help` (function, line 331) `static int help(void)`
  - `parse_argv` (function, line 348) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 383) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 33) `STATIC_DESTRUCTOR_REGISTER(arg_proc_cmdline_modules, strv_freep);`
  - `assert` (function, line 40) `assert(module_set);`
  - `string_replace_char` (function, line 50) `string_replace_char(mod, '-', '_');`
  - `TAKE_PTR` (function, line 57) `TAKE_PTR(mod);`
  - `log_debug` (function, line 94) `log_debug("apply: %s", filename);`
  - `RET_GATHER` (function, line 109) `RET_GATHER(ret, modules_list_append_suffix(module_set, TAKE_PTR(line)));`
  - `log_error_errno` (function, line 137) `return log_error_errno(errno, "Failed to open %s: %m", c->original_path);`
  - `log_warning_errno` (function, line 210) `log_warning_errno(SYNTHETIC_ERRNO(E2BIG), "Dequeued module name too long, proceeding anyway");`
  - `INT_TO_PTR` (function, line 230) `return INT_TO_PTR(run_prober(sock));`
  - `assert_se` (function, line 254) `assert_se(sigfillset(&ss) >= 0);`
  - `printf` (function, line 337) `printf("%s [OPTIONS...] [CONFIGURATION FILE...]\n\n" "Loads statically configured kernel modules.\n\n" " -h --help Show this help\n" " --version Show package version\n" "\nSee the %s for details.\n", `
  - `version` (function, line 370) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 376) `default: assert_not_reached();`
  - `log_setup` (function, line 401) `log_setup();`
  - `umask` (function, line 403) `umask(0022);`
  - `CLEANUP_ARRAY` (function, line 419) `CLEANUP_ARRAY(files, n_files, conf_file_free_many);`
  - `STRV_FOREACH` (function, line 421) `STRV_FOREACH(i, arg_proc_cmdline_modules) RET_GATHER(ret, modules_list_append_dup(&module_set, *i));`
  - `FOREACH_ARRAY` (function, line 430) `else FOREACH_ARRAY(cf, files, n_files) RET_GATHER(ret, apply_conf_file(*cf, &module_set));`
  - `log_info` (function, line 450) `log_info("Using %zu probe threads", n_threads + 1);`
  - `DEFINE_MAIN_FUNCTION` (function, line 470) `DEFINE_MAIN_FUNCTION(run);`
  - `MODULE_NAME_MAX_LEN` (macro, line 28) `#define MODULE_NAME_MAX_LEN`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/macro.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/override/signal.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/limits.h`, `src/shared/main-func.h`, `src/shared/module-util.h`, `src/shared/pretty-print.h`

## src/mount/mount-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_where` (function, line 86) `static int parse_where(const char *input, char **ret_where)`
  - `help` (function, line 110) `static int help(void)`
  - `parse_argv` (function, line 167) `static int parse_argv(int argc, char *argv[])`
  - `transient_unit_set_properties` (function, line 529) `static int transient_unit_set_properties(sd_bus_message *m, UnitType t, char **properties)`
  - `transient_mount_set_properties` (function, line 568) `static int transient_mount_set_properties(sd_bus_message *m)`
  - `transient_automount_set_properties` (function, line 649) `static int transient_automount_set_properties(sd_bus_message *m)`
  - `start_transient_mount` (function, line 667) `static int start_transient_mount(sd_bus *bus)`
  - `start_transient_automount` (function, line 739) `static int start_transient_automount(sd_bus *bus)`
  - `find_mount_points_by_source` (function, line 843) `static int find_mount_points_by_source(const char *what, char ***ret)`
  - `find_loop_device` (function, line 887) `static int find_loop_device(const char *backing_file, sd_device **ret)`
  - `FOREACH_DEVICE` (function, line 914) `FOREACH_DEVICE(e, dev)`
  - `stop_mount` (function, line 933) `static int stop_mount(sd_bus *bus, const char *where, const char *suffix)`
  - `stop_mounts` (function, line 993) `static int stop_mounts(sd_bus *bus, const char *where)`
  - `umount_by_device` (function, line 1018) `static int umount_by_device(sd_bus *bus, sd_device *dev)`
  - `umount_by_device_node` (function, line 1043) `static int umount_by_device_node(sd_bus *bus, const char *node)`
  - `umount_loop` (function, line 1066) `static int umount_loop(sd_bus *bus, const char *backing_file)`
  - `action_umount` (function, line 1079) `static int action_umount(sd_bus *bus, int argc, char **argv)`
  - `acquire_mount_type` (function, line 1145) `static int acquire_mount_type(sd_device *d)`
  - `acquire_mount_options` (function, line 1164) `static int acquire_mount_options(sd_device *d)`
  - `get_label` (function, line 1183) `static const char* get_label(sd_device *d)`
  - `acquire_mount_where` (function, line 1197) `static int acquire_mount_where(sd_device *d)`
  - `acquire_mount_where_for_loop_dev` (function, line 1241) `static int acquire_mount_where_for_loop_dev(sd_device *dev)`
  - `acquire_description` (function, line 1275) `static int acquire_description(sd_device *d)`
  - `acquire_removable` (function, line 1303) `static int acquire_removable(sd_device *d)`
  - `discover_loop_backing_file` (function, line 1351) `static int discover_loop_backing_file(void)`
  - `discover_device` (function, line 1403) `static int discover_device(void)`
  - `list_devices` (function, line 1451) `static int list_devices(void)`
  - `FOREACH_DEVICE` (function, line 1493) `FOREACH_DEVICE(e, d)`
  - `run` (function, line 1552) `static int run(int argc, char* argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 78) `STATIC_DESTRUCTOR_REGISTER(arg_mount_what, freep);`
  - `assert` (function, line 89) `assert(input);`
  - `printf` (function, line 118) `printf("systemd-mount [OPTIONS...] WHAT [WHERE]\n" "systemd-mount [OPTIONS...] --tmpfs [NAME] WHERE\n" "systemd-mount [OPTIONS...] --list\n" "%1$s [OPTIONS...] %7$sWHAT|WHERE...\n" "\n%5$sEstablish a `
  - `version` (function, line 241) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 396) `default: assert_not_reached();`
  - `log_error_errno` (function, line 461) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "--tmpfs requested with incompatible --type=, refusing: %s", arg_mount_type);`
  - `log_full` (function, line 520) `log_full(arg_bind_device > 0 ? LOG_NOTICE : LOG_DEBUG, "x-systemd.device-bound=no set, automatically disabling --bind-device.");`
  - `log_debug` (function, line 625) `log_debug("Using mount options: %s", options);`
  - `log_device_debug_errno` (function, line 920) `log_device_debug_errno(dev, r, "Failed to read \"loop/backing_file\" sysattr, ignoring: %m");`
  - `STRV_FOREACH` (function, line 1037) `STRV_FOREACH(l, list) RET_GATHER(ret, stop_mounts(bus, *l));`
  - `RET_GATHER` (function, line 1094) `RET_GATHER(ret, stop_mounts(bus, p));`
  - `table_set_ersatz_string` (function, line 1491) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `log_debug_errno` (function, line 1509) `log_debug_errno(r, "Failed to get diskseq of block device, ignoring: %m");`
  - `table_print_with_pager` (function, line 1549) `return table_print_with_pager(table, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `log_setup` (function, line 1556) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1647) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/format-table.h`, `src/shared/fstab-util.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`

## src/mstack/mstack-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 42) `static int help(void)`
  - `parse_argv` (function, line 81) `static int parse_argv(int argc, char *argv[])`
  - `parse_argv_as_mount_helper` (function, line 240) `static int parse_argv_as_mount_helper(int argc, char *argv[])`
  - `inspect_mstack` (function, line 314) `static int inspect_mstack(void)`
  - `FOREACH_ARRAY` (function, line 332) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mount_mstack` (function, line 353) `static int mount_mstack(void)`
  - `umount_mstack` (function, line 376) `static int umount_mstack(void)`
  - `run` (function, line 409) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 37) `STATIC_DESTRUCTOR_REGISTER(arg_what, freep);`
  - `printf` (function, line 50) `printf("%1$s [OPTIONS...] WHAT\n" "%1$s [OPTIONS...] --mount WHAT WHERE\n" "%1$s [OPTIONS...] --umount WHERE\n" "\n%5$sInspect or apply mount stack.%6$s\n\n" "%3$sOptions:%4$s\n" " --no-pager Do not p`
  - `assert` (function, line 112) `assert(argc >= 0);`
  - `version` (function, line 122) `case ARG_VERSION: return version();`
  - `image_filter_free` (function, line 156) `image_filter_free(arg_image_filter);`
  - `assert_not_reached` (function, line 192) `default: assert_not_reached();`
  - `log_debug` (function, line 267) `log_debug("Ignoring option -%c, not implemented.", c);`
  - `log_error_errno` (function, line 271) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Option -%c is not implemented, refusing.", c);`
  - `table_set_ersatz_string` (function, line 330) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `table_print_with_pager` (function, line 350) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `log_setup` (function, line 412) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 437) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/argv-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/mountpoint-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/mstack.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`

## src/mute-console/mute-console.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 133)
  - `mute_pid1` (type_alias, line 132) `typedef struct Context { bool mute_pid1;`
  - `help` (function, line 30) `static int help(void)`
  - `parse_argv` (function, line 53) `static int parse_argv(int argc, char *argv[])`
  - `set_show_status` (function, line 115) `static int set_show_status(const char *value)`
  - `mute_pid1` (function, line 142) `static int mute_pid1(Context *c)`
  - `unmute_pid1` (function, line 163) `static int unmute_pid1(Context *c)`
  - `mute_kernel` (function, line 183) `static int mute_kernel(Context *c)`
  - `unmute_kernel` (function, line 221) `static int unmute_kernel(Context *c)`
  - `vl_on_disconnect` (function, line 250) `static void vl_on_disconnect(sd_varlink_server *server, sd_varlink *link, void *userdata)`
  - `vl_method_mute` (function, line 266) `static int vl_method_mute(
                sd_varlink *link,
                sd_json_variant *par...`
  - `vl_server` (function, line 321) `static int vl_server(void)`
  - `run` (function, line 353) `static int run(int argc, char* argv[])`
  - `printf` (function, line 38) `printf("%s [OPTIONS...]\n" "\n%sMute status output to the console.%s\n\n" " -h --help Show this help\n" " --version Show package version\n" " --kernel=BOOL Mute kernel log output\n" " --pid1=BOOL Mute`
  - `assert` (function, line 71) `assert(argc >= 0);`
  - `version` (function, line 81) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 101) `default: assert_not_reached();`
  - `log_debug` (function, line 149) `log_debug("Muting of PID 1 status console output disabled.");`
  - `log_info` (function, line 208) `log_info("Not muting kernel printk() console output, since it is already disabled.");`
  - `sd_varlink_flush_close_unref` (function, line 262) `sd_varlink_flush_close_unref(c->link);`
  - `free` (function, line 263) `free(c);`
  - `RET_GATHER` (function, line 307) `RET_GATHER(r, mute_pid1(c));`
  - `log_setup` (function, line 356) `log_setup();`
  - `_cleanup_` (function, line 388) `_unused_ _cleanup_(notify_on_cleanup) const char *notify_message = notify_start("READY=1\n" "STATUS=Console status output muted temporarily.", "STOPPING=1\n" "STATUS=Console status output unmuted.");`
  - `DEFINE_MAIN_FUNCTION` (function, line 404) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/printk-util.h`, `src/shared/varlink-io.systemd.MuteConsole.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/notify/notify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 58) `static int help(void)`
  - `get_manager_pid` (function, line 85) `static int get_manager_pid(PidRef *ret)`
  - `pidref_parent_if_applicable` (function, line 126) `static int pidref_parent_if_applicable(PidRef *ret)`
  - `parse_argv` (function, line 152) `static int parse_argv(int argc, char *argv[], char ***ret_args)`
  - `FOREACH_OPTION` (function, line 163) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `on_notify_socket` (function, line 362) `static int on_notify_socket(sd_event_source *s, int fd, unsigned event, void *userdata)`
  - `on_child` (function, line 397) `static int on_child(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `action_fork` (function, line 424) `static int action_fork(char *const *_command)`
  - `run` (function, line 524) `static int run(int argc, char* argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 52) `STATIC_DESTRUCTOR_REGISTER(arg_pid, pidref_done);`
  - `ansi_highlight` (function, line 77) `ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 79) `table_print(options, stdout);`
  - `printf` (function, line 81) `printf("\nSee the %s for details.\n", link);`
  - `assert` (function, line 88) `assert(ret);`
  - `log_debug` (function, line 117) `log_debug("$MANAGERPIDFDID doesn't match process currently referenced by $MANAGERPID, suppressing.");`
  - `pidref_set_self` (function, line 148) `from_self: return pidref_set_self(ret);`
  - `version` (function, line 169) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_FULL` (function, line 187) `OPTION_FULL(OPTION_OPTIONAL_ARG, /* sc= */ 0, "pid", "PID", "Set main PID of daemon"): pidref_done(&arg_pid);`
  - `OPTION_LONG` (function, line 203) `OPTION_LONG("uid", "USER", "Set user to send from"): r = get_user_creds(&arg, &arg_uid, &arg_gid, NULL, NULL, 0);`
  - `assert_not_reached` (function, line 349) `default: assert_not_reached();`
  - `log_warning` (function, line 379) `log_warning("Received notification message from unexpected process " PID_FMT " (expected " PID_FMT "), ignoring.", pidref.pid, child->pid);`
  - `sd_event_exit` (function, line 395) `return sd_event_exit(sd_event_source_get_event(s), EXIT_SUCCESS);`
  - `log_error_errno` (function, line 481) `log_error_errno(errno, "Failed to set $NOTIFY_SOCKET: %m");`
  - `_exit` (function, line 482) `_exit(EXIT_MEMORY);`
  - `execvp` (function, line 486) `execvp(command[0], command);`
  - `fflush` (function, line 493) `fflush(stdout);`
  - `CLEANUP_ARRAY` (function, line 508) `CLEANUP_ARRAY(forward_signal_sources, n_forward_signal_sources, event_source_unref_many);`
  - `log_setup` (function, line 533) `log_setup();`
  - `effect` (function, line 620) `the effective UID in effect (which is 0 for this to work). That's because we want the privileges to fake the ucred data, and sd_pid_notify() uses the real UID for filling in ucred. */ if (arg_gid != G`
  - `sd_notify` (function, line 676) `* sd_notify(). Which is normally fine, but very confusing in systemd-notify, whose purpose is to * send user-controllable notification messages, and not implicit ones. Let's turn if off, by * unsettin`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 682) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/exit-status.h`, `src/shared/fdset.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/notify-recv.h`, `src/shared/options.h`, `src/shared/pretty-print.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`

## src/nss-myhostname/nss-myhostname.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_nss_myhostname_gethostbyname4_r` (function, line 29) `enum nss_status _nss_myhostname_gethostbyname4_r(
                const char *name,
             ...`
  - `fill_in_hostent` (function, line 177) `static enum nss_status fill_in_hostent(
                const char *canonical, const char *additi...`
  - `_nss_myhostname_gethostbyname3_r` (function, line 313) `enum nss_status _nss_myhostname_gethostbyname3_r(
                const char *name,
             ...`
  - `_nss_myhostname_gethostbyaddr2_r` (function, line 410) `enum nss_status _nss_myhostname_gethostbyaddr2_r(
                const void* addr, socklen_t len...`
  - `NSS_GETHOSTBYNAME_PROTOTYPES` (function, line 26) `NSS_GETHOSTBYNAME_PROTOTYPES(myhostname);`
  - `assert` (function, line 48) `assert(name);`
  - `memcpy` (function, line 109) `memcpy(r_name, canonical, l+1);`
  - `NSS_GETHOSTBYNAME_FALLBACKS` (function, line 520) `NSS_GETHOSTBYNAME_FALLBACKS(myhostname);`
  - `LOCALADDRESS_IPV4` (macro, line 23) `#define LOCALADDRESS_IPV4`
  - `LOCALADDRESS_IPV6` (macro, line 25) `#define LOCALADDRESS_IPV6`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/include/override/net/if.h`, `src/shared/hostname-setup.h`, `src/shared/local-addresses.h`, `src/shared/nss-util.h`, `src/shared/resolve-util.h`

## src/nss-mymachines/nss-mymachines.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `count_addresses` (function, line 23) `static int count_addresses(sd_bus_message *m, int af, unsigned *ret)`
  - `avoid_deadlock` (function, line 61) `static bool avoid_deadlock(void)`
  - `_nss_mymachines_gethostbyname4_r` (function, line 75) `enum nss_status _nss_mymachines_gethostbyname4_r(
                const char *name,
             ...`
  - `_nss_mymachines_gethostbyname3_r` (function, line 225) `enum nss_status _nss_mymachines_gethostbyname3_r(
                const char *name,
             ...`
  - `_nss_mymachines_getpwnam_r` (function, line 391) `enum nss_status _nss_mymachines_getpwnam_r(
                const char *name,
                str...`
  - `_nss_mymachines_getpwuid_r` (function, line 400) `enum nss_status _nss_mymachines_getpwuid_r(
                uid_t uid,
                struct pas...`
  - `_nss_mymachines_getgrnam_r` (function, line 409) `enum nss_status _nss_mymachines_getgrnam_r(
                const char *name,
                str...`
  - `_nss_mymachines_getgrgid_r` (function, line 418) `enum nss_status _nss_mymachines_getgrgid_r(
                gid_t gid,
                struct gro...`
  - `NSS_GETHOSTBYNAME_PROTOTYPES` (function, line 19) `NSS_GETHOSTBYNAME_PROTOTYPES(mymachines);`
  - `assert` (function, line 27) `assert(m);`
  - `streq_ptr` (function, line 71) `return streq_ptr(getenv("SYSTEMD_ACTIVATION_UNIT"), "systemd-machined.service") && streq_ptr(getenv("SYSTEMD_ACTIVATION_SCOPE"), "system");`
  - `memcpy` (function, line 153) `memcpy(r_name, name, l+1);`
  - `NSS_GETHOSTBYNAME_FALLBACKS` (function, line 389) `NSS_GETHOSTBYNAME_FALLBACKS(mymachines);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/include/musl/stdlib.h`, `src/shared/bus-locator.h`, `src/shared/nss-util.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-login.h`

## src/nss-resolve/nss-resolve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ResolveHostnameReply` (struct, line 96)
  - `AddressParameters` (struct, line 116)
  - `ResolveAddressReply` (struct, line 552)
  - `NameParameters` (struct, line 569)
  - `ifindex` (type_alias, line 115) `typedef struct AddressParameters { int ifindex;`
  - `ifindex` (type_alias, line 568) `typedef struct NameParameters { int ifindex;`
  - `error_shall_fallback` (function, line 25) `static bool error_shall_fallback(const char *error_id)`
  - `error_shall_try_again` (function, line 38) `static bool error_shall_try_again(const char *error_id)`
  - `connect_to_resolved` (function, line 48) `static int connect_to_resolved(sd_varlink **ret)`
  - `ifindex_to_scopeid` (function, line 64) `static uint32_t ifindex_to_scopeid(int family, const void *a, int ifindex)`
  - `json_dispatch_family` (function, line 78) `static int json_dispatch_family(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `resolve_hostname_reply_destroy` (function, line 101) `static void resolve_hostname_reply_destroy(ResolveHostnameReply *p)`
  - `json_dispatch_address` (function, line 122) `static int json_dispatch_address(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 137) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `query_flag` (function, line 165) `static uint64_t query_flag(
                const char *name,
                const int value,
  ...`
  - `query_flags` (function, line 180) `static uint64_t query_flags(void)`
  - `query_ifindex` (function, line 191) `static int query_ifindex(void)`
  - `_nss_resolve_gethostbyname4_r` (function, line 208) `enum nss_status _nss_resolve_gethostbyname4_r(
                const char *name,
                ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 269) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 306) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `_nss_resolve_gethostbyname3_r` (function, line 367) `enum nss_status _nss_resolve_gethostbyname3_r(
                const char *name,
                ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 434) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 480) `JSON_VARIANT_ARRAY_FOREACH(entry, p.addresses)`
  - `resolve_address_reply_destroy` (function, line 556) `static void resolve_address_reply_destroy(ResolveAddressReply *p)`
  - `name_parameters_destroy` (function, line 573) `static void name_parameters_destroy(NameParameters *p)`
  - `_nss_resolve_gethostbyaddr2_r` (function, line 585) `enum nss_status _nss_resolve_gethostbyaddr2_r(
                const void* addr, socklen_t len,
 ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 653) `JSON_VARIANT_ARRAY_FOREACH(entry, p.names)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 695) `JSON_VARIANT_ARRAY_FOREACH(entry, p.names)`
  - `NSS_GETHOSTBYNAME_PROTOTYPES` (function, line 22) `NSS_GETHOSTBYNAME_PROTOTYPES(resolve);`
  - `STR_IN_SET` (function, line 30) `return STR_IN_SET(error_id, SD_VARLINK_ERROR_DISCONNECTED, SD_VARLINK_ERROR_TIMEOUT, SD_VARLINK_ERROR_PROTOCOL, SD_VARLINK_ERROR_INTERFACE_NOT_FOUND, SD_VARLINK_ERROR_METHOD_NOT_FOUND, SD_VARLINK_ERRO`
  - `assert` (function, line 72) `assert(sizeof(in6) == FAMILY_ADDRESS_SIZE(AF_INET6));`
  - `memcpy` (function, line 74) `memcpy(&in6, a, sizeof(struct in6_addr));`
  - `sd_json_variant_unref` (function, line 104) `sd_json_variant_unref(p->addresses);`
  - `free` (function, line 106) `free(p->name);`
  - `log_debug_errno` (function, line 202) `log_debug_errno(ifindex, "Failed to resolve $SYSTEMD_NSS_RESOLVE_INTERFACE, ignoring: %m");`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 237) `SD_JSON_BUILD_PAIR_STRING("name", name), SD_JSON_BUILD_PAIR_UNSIGNED("flags", query_flags()), SD_JSON_BUILD_PAIR_UNSIGNED("ifindex", query_ifindex()));`
  - `SD_JSON_BUILD_PAIR_BYTE_ARRAY` (function, line 627) `SD_JSON_BUILD_PAIR_BYTE_ARRAY("address", addr, len), SD_JSON_BUILD_PAIR_INTEGER("family", af), SD_JSON_BUILD_PAIR_UNSIGNED("flags", query_flags()), SD_JSON_BUILD_PAIR_UNSIGNED("ifindex", query_ifindex`
  - `NSS_GETHOSTBYNAME_FALLBACKS` (function, line 748) `NSS_GETHOSTBYNAME_FALLBACKS(resolve);`
- Depends on: `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/glyph-util.h`, `src/basic/in-addr-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/shared/nss-util.h`, `src/shared/resolved-def.h`, `src/systemd/sd-varlink.h`

## src/path/path-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `order_cmp` (function, line 116) `static int order_cmp(const size_t *a, const size_t *b)`
  - `list_paths` (function, line 122) `static int list_paths(void)`
  - `print_path` (function, line 153) `static int print_path(const char *n)`
  - `help` (function, line 172) `static int help(void)`
  - `parse_argv` (function, line 195) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 243) `static int run(int argc, char* argv[])`
  - `assert` (function, line 118) `assert(*a < ELEMENTSOF(path_table));`
  - `strcmp` (function, line 120) `return strcmp(path_table[*a], path_table[*b]);`
  - `pager_open` (function, line 125) `pager_open(arg_pager_flags);`
  - `typesafe_qsort` (function, line 132) `typesafe_qsort(order, ELEMENTSOF(order), order_cmp);`
  - `log_full_errno` (function, line 142) `log_full_errno(r == -ENXIO ? LOG_DEBUG : LOG_ERR, r, "Failed to query %s, proceeding: %m", t);`
  - `printf` (function, line 147) `printf("%s%s:%s %s\n", ansi_highlight(), t, ansi_normal(), p);`
  - `log_error_errno` (function, line 168) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Path %s not known.", n);`
  - `version` (function, line 222) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 236) `default: assert_not_reached();`
  - `log_setup` (function, line 246) `log_setup();`
  - `RET_GATHER` (function, line 257) `RET_GATHER(r, print_path(argv[i]));`
  - `DEFINE_MAIN_FUNCTION` (function, line 260) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`, `src/systemd/sd-path.h`

## src/pcrextend/pcrextend.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodExtendParameters` (struct, line 369)
  - `pcr` (type_alias, line 368) `typedef struct MethodExtendParameters { unsigned pcr;`
  - `help` (function, line 44) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 81) `static int parse_argv(int argc, char *argv[])`
  - `determine_banks` (function, line 237) `static int determine_banks(Tpm2Context *c, unsigned target_pcr_nr)`
  - `escape_and_truncate_data` (function, line 254) `static int escape_and_truncate_data(const void *data, size_t size, char **ret)`
  - `extend_pcr_now` (function, line 276) `static int extend_pcr_now(
                unsigned pcr,
                const void *data,
      ...`
  - `extend_nvpcr_now` (function, line 320) `static int extend_nvpcr_now(
                const char *name,
                const void *data,
...`
  - `method_extend_parameters_done` (function, line 376) `static void method_extend_parameters_done(MethodExtendParameters *p)`
  - `vl_method_extend` (function, line 384) `static int vl_method_extend(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flag...`
  - `vl_server` (function, line 444) `static int vl_server(void)`
  - `run` (function, line 467) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 37) `STATIC_DESTRUCTOR_REGISTER(arg_banks, strv_freep);`
  - `printf` (function, line 52) `printf("%1$s [OPTIONS...] WORD\n" "%1$s [OPTIONS...] --file-system=PATH\n" "%1$s [OPTIONS...] --machine-id\n" "%1$s [OPTIONS...] --product-id\n" "\n%5$sExtend a TPM2 PCR with boot phase, machine ID, o`
  - `assert` (function, line 114) `assert(argc >= 0);`
  - `version` (function, line 124) `case ARG_VERSION: return version();`
  - `free_and_replace` (function, line 169) `free_and_replace(arg_tpm2_device, device);`
  - `assert_not_reached` (function, line 208) `default: assert_not_reached();`
  - `strv_free_and_replace` (function, line 250) `strv_free_and_replace(arg_banks, l);`
  - `log_debug` (function, line 304) `log_debug("Measuring '%s' into PCR index %u, banks %s.", safe, pcr, joined_banks);`
  - `log_struct` (function, line 310) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_TPM_PCR_EXTEND_STR), LOG_MESSAGE("Extended PCR index %u with '%s' (banks %s).", pcr, safe, joined_banks), LOG_ITEM("MEASURING=%s", safe), LOG_ITEM("PCR=%`
  - `iovec_done` (function, line 379) `iovec_done(&p->data);`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 382) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_tpm2_userspace_event_type, Tpm2UserspaceEventType, tpm2_userspace_event_type_from_string);`
  - `sd_varlink_error_invalid_parameter_name` (function, line 416) `return sd_varlink_error_invalid_parameter_name(link, "pcr");`
  - `sd_varlink_reply` (function, line 441) `return sd_varlink_reply(link, NULL);`
  - `log_setup` (function, line 472) `log_setup();`
  - `log_notice` (function, line 535) `log_notice("No complete TPM2 support detected, exiting gracefully.");`
  - `log_info` (function, line 544) `log_info("Kernel stub did not measure kernel image into PCR %i, skipping userspace measurement, too.", TPM2_PCR_KERNEL_BOOT);`
  - `DEFINE_MAIN_FUNCTION` (function, line 557) `DEFINE_MAIN_FUNCTION(run);`
  - `EXTENSION_STRING_SAFE_LIMIT` (macro, line 42) `#define EXTENSION_STRING_SAFE_LIMIT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/efi-loader.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pcrextend-util.h`, `src/shared/pretty-print.h`, `src/shared/tpm2-util.h`, `src/shared/varlink-io.systemd.PCRExtend.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`, `src/systemd/sd-varlink.h`

## src/pstore/pstore.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PStoreEntry` (struct, line 70)
  - `PStoreList` (struct, line 78)
  - `PStoreStorage` (enum, line 29)
  - `dirent` (type_alias, line 70) `typedef struct PStoreEntry { struct dirent dirent;`
  - `parse_config` (function, line 51) `static int parse_config(void)`
  - `pstore_entries_reset` (function, line 82) `static void pstore_entries_reset(PStoreList *list)`
  - `compare_pstore_entries` (function, line 89) `static int compare_pstore_entries(const PStoreEntry *a, const PStoreEntry *b)`
  - `move_file` (function, line 93) `static int move_file(PStoreEntry *pe, const char *subdir1, const char *subdir2)`
  - `append_dmesg` (function, line 150) `static int append_dmesg(PStoreEntry *pe, const char *subdir1, const char *subdir2)`
  - `process_dmesg_files` (function, line 180) `static int process_dmesg_files(PStoreList *list)`
  - `list_files` (function, line 267) `static int list_files(PStoreList *list, const char *sourcepath)`
  - `FOREACH_DIRENT` (function, line 275) `FOREACH_DIRENT(de, dirp, return log_error_errno(errno, "Failed to iterate through %s: %m", source...`
  - `run` (function, line 307) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 42) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(pstore_storage, PStoreStorage);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 44) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_pstore_storage, pstore_storage, PStoreStorage);`
  - `config_parse_standard_file_with_dropins` (function, line 58) `return config_parse_standard_file_with_dropins( "systemd/pstore.conf", "PStore\0", config_item_table_lookup, items, CONFIG_PARSE_WARN, /* userdata= */ NULL);`
  - `free` (function, line 85) `free(list->entries[i].content);`
  - `strcmp` (function, line 91) `return strcmp(a->dirent.d_name, b->dirent.d_name);`
  - `memcpy` (function, line 124) `memcpy(stpcpy(field, "FILE="), pe->content, pe->content_size);`
  - `assert` (function, line 156) `assert(pe);`
  - `log_debug` (function, line 262) `log_debug("Unknown backend, ignoring \"%s\".", pe->dirent.d_name);`
  - `log_warning_errno` (function, line 289) `log_warning_errno(r, "Failed to read file %s, skipping: %m", ifd_path);`
  - `log_setup` (function, line 311) `log_setup();`
  - `log_error_errno` (function, line 318) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "This program takes zero or two arguments.");`
  - `typesafe_qsort` (function, line 338) `typesafe_qsort(list.entries, list.n_entries, compare_pstore_entries);`
  - `DEFINE_MAIN_FUNCTION` (function, line 349) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/shared/conf-parser.h`, `src/shared/copy.h`, `src/shared/main-func.h`, `src/systemd/sd-journal.h`

## src/ptyfwd/ptyfwd-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 28) `static int help(void)`
  - `parse_argv` (function, line 56) `static int parse_argv(int argc, char *argv[])`
  - `pty_forward_handler` (function, line 122) `static int pty_forward_handler(PTYForward *f, int rcode, void *userdata)`
  - `helper_on_exit` (function, line 138) `static int helper_on_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `run` (function, line 143) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 25) `STATIC_DESTRUCTOR_REGISTER(arg_background, freep);`
  - `printf` (function, line 36) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sRun command with a custom terminal background color or title.%6$s\n" "\n%3$sOptions:%4$s\n" " -h --help Show this help\n" " --version Print version\n" "`
  - `assert` (function, line 76) `assert(argc >= 0);`
  - `version` (function, line 86) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 112) `default: assert_not_reached();`
  - `log_debug_errno` (function, line 129) `log_debug_errno(rcode, "PTY forwarder disconnected.");`
  - `sd_event_exit` (function, line 130) `return sd_event_exit(e, EXIT_SUCCESS);`
  - `log_error_errno` (function, line 133) `return log_error_errno(rcode, "Error on PTY forwarding logic: %m");`
  - `CLEANUP_ARRAY` (function, line 153) `CLEANUP_ARRAY(forward_signal_sources, n_forward_signal_sources, event_source_unref_many);`
  - `log_setup` (function, line 155) `log_setup();`
  - `assert_se` (function, line 165) `assert_se(!strv_isempty(l));`
  - `pty_forward_set_hangup_handler` (function, line 198) `pty_forward_set_hangup_handler(forward, pty_forward_handler, event);`
  - `_exit` (function, line 217) `_exit(EXIT_FAILURE);`
  - `sd_event_loop` (function, line 243) `return sd_event_loop(event);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 246) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`

## src/quotacheck/quotacheck.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `QuotaCheckMode` (enum, line 14)
  - `parse_proc_cmdline_item` (function, line 31) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `parse_credentials` (function, line 48) `static void parse_credentials(void)`
  - `run` (function, line 62) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 29) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(quota_check_mode, QuotaCheckMode);`
  - `log_setup` (function, line 65) `log_setup();`
  - `umask` (function, line 71) `umask(0022);`
  - `execv` (function, line 117) `execv(cmdline[0], (char**) cmdline);`
  - `_exit` (function, line 119) `_exit(EXIT_FAILURE);`
  - `DEFINE_MAIN_FUNCTION` (function, line 124) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/shared/creds-util.h`, `src/shared/main-func.h`

## src/random-seed/random-seed-tool.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SeedAction` (enum, line 31)
  - `CreditEntropy` (enum, line 38)
  - `may_credit` (function, line 45) `static CreditEntropy may_credit(int seed_fd)`
  - `random_seed_size` (function, line 102) `static int random_seed_size(int seed_fd, size_t *ret_size)`
  - `load_machine_id` (function, line 120) `static void load_machine_id(int urandom_fd)`
  - `load_seed_file` (function, line 141) `static int load_seed_file(
                int seed_fd,
                int urandom_fd,
         ...`
  - `save_seed_file` (function, line 217) `static int save_seed_file(
                int seed_fd,
                int urandom_fd,
         ...`
  - `help` (function, line 298) `static int help(int argc, char *argv[], void *userdata)`
  - `parse_argv` (function, line 332) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 371) `static int run(int argc, char *argv[])`
  - `assert` (function, line 49) `assert(seed_fd >= 0);`
  - `log_debug` (function, line 54) `log_debug("$SYSTEMD_RANDOM_SEED_CREDIT is not set, not crediting entropy.");`
  - `log_warning_errno` (function, line 77) `else log_warning_errno(r, "Failed to read extended attribute, ignoring: %m");`
  - `sha256_init_ctx` (function, line 178) `sha256_init_ctx(hash_state);`
  - `sha256_process_bytes_and_size` (function, line 180) `sha256_process_bytes_and_size(buf, k, hash_state);`
  - `IN_SET` (function, line 211) `IN_SET(lets_credit, CREDIT_ENTROPY_YES_PLEASE, CREDIT_ENTROPY_YES_FORCED));`
  - `getrandom` (function, line 246) `* make this whole job synchronous by asking getrandom() to wait until the requested number * of random bytes is available. */ log_notice("Kernel entropy pool is not initialized yet, waiting until it i`
  - `sha256_finish_ctx` (function, line 274) `sha256_finish_ctx(hash_state, hash);`
  - `memcpy` (function, line 276) `memcpy((uint8_t *)buf + k - l, hash, l);`
  - `printf` (function, line 306) `printf("%1$s [OPTIONS...] COMMAND\n" "\n%5$sLoad and save the system random seed at boot and shutdown.%6$s\n" "\n%3$sCommands:%4$s\n" " load Load a random seed saved on disk into the kernel entropy po`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 330) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(seed_action, SeedAction);`
  - `version` (function, line 353) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 357) `default: assert_not_reached();`
  - `log_setup` (function, line 378) `log_setup();`
  - `umask` (function, line 384) `umask(0022);`
  - `log_full_errno` (function, line 414) `log_full_errno(level, open_rw_error, "Failed to open %s for writing: %m", RANDOM_SEED);`
  - `DEFINE_MAIN_FUNCTION` (function, line 453) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/sync-util.h`, `src/basic/xattr-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/xattr.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/systemd/sd-id128.h`

## src/remount-fs/remount-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `track_pid` (function, line 24) `static int track_pid(Hashmap **h, const char *path, pid_t pid)`
  - `do_remount` (function, line 44) `static int do_remount(const char *path, bool force_rw, Hashmap **pids)`
  - `remount_by_fstab` (function, line 73) `static int remount_by_fstab(Hashmap **ret_pids)`
  - `run` (function, line 120) `static int run(int argc, char *argv[])`
  - `assert` (function, line 28) `assert(h);`
  - `TAKE_PTR` (function, line 40) `TAKE_PTR(c);`
  - `log_debug` (function, line 49) `log_debug("Remounting %s...", path);`
  - `execv` (function, line 61) `execv(MOUNT_PATH, STRV_MAKE(MOUNT_PATH, path, "-o", force_rw ? "remount,rw" : "remount"));`
  - `log_error_errno` (function, line 66) `log_error_errno(errno, "Failed to execute " MOUNT_PATH ": %m");`
  - `_exit` (function, line 67) `_exit(EXIT_FAILURE);`
  - `log_setup` (function, line 124) `log_setup();`
  - `umask` (function, line 130) `umask(0022);`
  - `log_error` (function, line 169) `else log_error(MOUNT_PATH " for %s terminated by signal %s.", s, signal_to_string(si.si_status));`
  - `DEFINE_MAIN_FUNCTION` (function, line 178) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/include/override/sys/wait.h`, `src/shared/exit-status.h`, `src/shared/fstab-util.h`, `src/shared/libmount-util.h`, `src/shared/main-func.h`, `src/shared/mount-setup.h`

## src/repart/repart.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PartitionMountPoint` (struct, line 302)
  - `PartitionEncryptedVolume` (struct, line 318)
  - `CopyFiles` (struct, line 336)
  - `Subvolume` (struct, line 393)
  - `Partition` (struct, line 410)
  - `FreeArea` (struct, line 511)
  - `Context` (struct, line 517)
  - `DecryptedPartitionTarget` (struct, line 4827)
  - `RunParameters` (struct, line 10418)
  - `PartitionTarget` (struct, line 4857)
  - `EmptyMode` (enum, line 134)
  - `FilterPartitionType` (enum, line 145)
  - `AppendMode` (enum, line 153)
  - `ProgressPhase` (enum, line 241)
  - `EncryptMode` (enum, line 261)
  - `IntegrityMode` (enum, line 270)
  - `IntegrityAlg` (enum, line 277)
  - `VerityMode` (enum, line 285)
  - `MinimizeMode` (enum, line 294)
  - `GrowPartitionPhase` (enum, line 1449)
  - `FreeArea` (type_alias, line 258) `typedef struct FreeArea FreeArea;`
  - `Context` (type_alias, line 407) `typedef struct Context Context;`
  - `fd` (type_alias, line 4826) `typedef struct DecryptedPartitionTarget { int fd;`
  - `partition_mountpoint_free_many` (function, line 306) `static void partition_mountpoint_free_many(PartitionMountPoint *f, size_t n)`
  - `FOREACH_ARRAY` (function, line 309) `FOREACH_ARRAY(i, f, n)`
  - `partition_encrypted_volume_free` (function, line 324) `static PartitionEncryptedVolume* partition_encrypted_volume_free(PartitionEncryptedVolume *c)`
  - `copy_files_free_many` (function, line 341) `static void copy_files_free_many(CopyFiles *f, size_t n)`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(i, f, n)`
  - `subvolume_flags_from_string_one` (function, line 352) `static BtrfsSubvolFlags subvolume_flags_from_string_one(const char *s)`
  - `subvolume_flags_from_string` (function, line 366) `static BtrfsSubvolFlags subvolume_flags_from_string(const char *s)`
  - `subvolume_free` (function, line 397) `static Subvolume* subvolume_free(Subvolume *s)`
  - `determine_grain_size` (function, line 620) `static uint64_t determine_grain_size(uint64_t sector_size)`
  - `round_down_size` (function, line 633) `static uint64_t round_down_size(uint64_t v, uint64_t p)`
  - `round_up_size` (function, line 637) `static uint64_t round_up_size(uint64_t v, uint64_t p)`
  - `calculate_verity_hash_size` (function, line 649) `static int calculate_verity_hash_size(
                uint64_t data_bytes,
                uint6...`
  - `partition_new` (function, line 695) `static Partition *partition_new(Context *c)`
  - `partition_unlink_supplement` (function, line 733) `static void partition_unlink_supplement(Partition *p)`
  - `partition_free` (function, line 755) `static Partition* partition_free(Partition *p)`
  - `partition_foreignize` (function, line 807) `static void partition_foreignize(Partition *p)`
  - `partition_type_exclude` (function, line 861) `static bool partition_type_exclude(const GptPartitionType *type)`
  - `partition_type_defer` (function, line 872) `static bool partition_type_defer(const GptPartitionType *type)`
  - `partition_unlink_and_free` (function, line 880) `static Partition* partition_unlink_and_free(Context *context, Partition *p)`
  - `context_new` (function, line 894) `static Context* context_new(
                char **definitions,
                EmptyMode empty,...`
  - `context_free_free_areas` (function, line 925) `static void context_free_free_areas(Context *context)`
  - `context_free` (function, line 935) `static Context* context_free(Context *context)`
  - `context_disarm_auto_removal` (function, line 969) `static void context_disarm_auto_removal(Context *context)`
  - `context_add_free_area` (function, line 979) `static int context_add_free_area(
                Context *context,
                uint64_t size...`
  - `partition_drop_or_foreignize` (function, line 1009) `static void partition_drop_or_foreignize(Partition *p)`
  - `context_drop_or_foreignize_one_priority` (function, line 1032) `static bool context_drop_or_foreignize_one_priority(Context *context)`
  - `LIST_FOREACH` (function, line 1035) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 1047) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_fs_sector_size` (function, line 1063) `static uint64_t partition_fs_sector_size(const Context *c, const Partition *p)`
  - `partition_fstype_min_size` (function, line 1080) `static uint64_t partition_fstype_min_size(const Context *c, const Partition *p)`
  - `partition_min_size` (function, line 1095) `static uint64_t partition_min_size(const Context *context, const Partition *p)`
  - `partition_max_size` (function, line 1151) `static uint64_t partition_max_size(const Context *context, const Partition *p)`
  - `partition_min_padding` (function, line 1182) `static uint64_t partition_min_padding(const Partition *p)`
  - `partition_max_padding` (function, line 1191) `static uint64_t partition_max_padding(const Partition *p)`
  - `partition_min_size_with_padding` (function, line 1196) `static uint64_t partition_min_size_with_padding(Context *context, const Partition *p)`
  - `free_area_available` (function, line 1218) `static uint64_t free_area_available(const FreeArea *a)`
  - `free_area_current_end` (function, line 1227) `static uint64_t free_area_current_end(Context *context, const FreeArea *a)`
  - `free_area_min_end` (function, line 1241) `static uint64_t free_area_min_end(Context *context, const FreeArea *a)`
  - `free_area_available_for_new_partitions` (function, line 1255) `static uint64_t free_area_available_for_new_partitions(Context *context, const FreeArea *a)`
  - `free_area_compare` (function, line 1265) `static int free_area_compare(FreeArea *const *a, FreeArea *const*b, Context *context)`
  - `charge_size` (function, line 1272) `static uint64_t charge_size(Context *context, uint64_t total, uint64_t amount)`
  - `charge_weight` (function, line 1279) `static uint64_t charge_weight(uint64_t total, uint64_t amount)`
  - `context_allocate_partitions` (function, line 1284) `static bool context_allocate_partitions(Context *context, uint64_t *ret_largest_free_area)`
  - `LIST_FOREACH` (function, line 1309) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_unmerge_and_allocate_partitions` (function, line 1350) `static bool context_unmerge_and_allocate_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1359) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 1374) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_weight` (function, line 1391) `static uint32_t partition_weight(const Partition *p)`
  - `partition_padding_weight` (function, line 1396) `static uint32_t partition_padding_weight(const Partition *p)`
  - `context_sum_weights` (function, line 1401) `static int context_sum_weights(Context *context, FreeArea *a, uint64_t *ret)`
  - `LIST_FOREACH` (function, line 1410) `LIST_FOREACH(partitions, p, context->partitions)`
  - `scale_by_weight` (function, line 1428) `static uint64_t scale_by_weight(uint64_t value, uint64_t weight, uint64_t weight_sum)`
  - `context_grow_partitions_phase` (function, line 1464) `static bool context_grow_partitions_phase(
                Context *context,
                Free...`
  - `LIST_FOREACH` (function, line 1483) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_grow_partition_one` (function, line 1575) `static void context_grow_partition_one(Context *context, FreeArea *a, Partition *p, uint64_t *span)`
  - `context_grow_partitions_on_free_area` (function, line 1607) `static int context_grow_partitions_on_free_area(Context *context, FreeArea *a)`
  - `context_grow_partitions` (function, line 1653) `static int context_grow_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1666) `LIST_FOREACH(partitions, p, context->partitions)`
  - `find_first_unused_partno` (function, line 1685) `static uint64_t find_first_unused_partno(Context *context)`
  - `context_place_partitions` (function, line 1702) `static void context_place_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 1723) `LIST_FOREACH(partitions, p, context->partitions)`
  - `config_parse_type` (function, line 1758) `static int config_parse_type(
                const char *unit,
                const char *filen...`
  - `config_parse_label` (function, line 1785) `static int config_parse_label(
                const char *unit,
                const char *file...`
  - `config_parse_weight` (function, line 1837) `static int config_parse_weight(
                const char *unit,
                const char *fil...`
  - `config_parse_size4096` (function, line 1871) `static int config_parse_size4096(
                const char *unit,
                const char *f...`
  - `config_parse_block_size` (function, line 1908) `static int config_parse_block_size(
                const char *unit,
                const char ...`
  - `config_parse_fs_sector_size` (function, line 1942) `static int config_parse_fs_sector_size(
                const char *unit,
                const c...`
  - `config_parse_fstype` (function, line 1981) `static int config_parse_fstype(
                const char *unit,
                const char *fil...`
  - `config_parse_copy_files` (function, line 2013) `static int config_parse_copy_files(
                const char *unit,
                const char ...`
  - `config_parse_exclude_files` (function, line 2114) `static int config_parse_exclude_files(
                const char *unit,
                const ch...`
  - `config_parse_copy_blocks` (function, line 2166) `static int config_parse_copy_blocks(
                const char *unit,
                const char...`
  - `config_parse_make_dirs` (function, line 2214) `static int config_parse_make_dirs(
                const char *unit,
                const char *...`
  - `config_parse_make_symlinks` (function, line 2263) `static int config_parse_make_symlinks(
                const char *unit,
                const ch...`
  - `config_parse_subvolumes` (function, line 2321) `static int config_parse_subvolumes(
                const char *unit,
                const char ...`
  - `config_parse_default_subvolume` (function, line 2402) `static int config_parse_default_subvolume(
                const char *unit,
                cons...`
  - `config_parse_gpt_flags` (function, line 2439) `static int config_parse_gpt_flags(
                const char *unit,
                const char *...`
  - `config_parse_uuid` (function, line 2466) `static int config_parse_uuid(
                const char *unit,
                const char *filen...`
  - `config_parse_mountpoint` (function, line 2504) `static int config_parse_mountpoint(
                const char *unit,
                const char ...`
  - `config_parse_encrypted_volume` (function, line 2561) `static int config_parse_encrypted_volume(
                const char *unit,
                const...`
  - `config_parse_tpm2_pcrs` (function, line 2644) `static int config_parse_tpm2_pcrs(
                const char *unit,
                const char *...`
  - `parse_key_file` (function, line 2671) `static int parse_key_file(const char *filename, struct iovec *key)`
  - `config_parse_key_file` (function, line 2692) `static int config_parse_key_file(
                const char *unit,
                const char *f...`
  - `partition_finalize_fstype` (function, line 2722) `static int partition_finalize_fstype(Partition *p, const char *path)`
  - `partition_add_validatefs` (function, line 2750) `static bool partition_add_validatefs(const Partition *p)`
  - `partition_needs_populate` (function, line 2759) `static bool partition_needs_populate(const Partition *p)`
  - `partition_mkfs_flags` (function, line 2770) `static MakeFileSystemFlags partition_mkfs_flags(const Partition *p)`
  - `FOREACH_ARRAY` (function, line 2779) `FOREACH_ARRAY(cf, p->copy_files, p->n_copy_files)
                if (cf->flags & COPY_PRESERVE_F...`
  - `context_notify` (function, line 2788) `static int context_notify(
                Context *c,
                ProgressPhase phase,
     ...`
  - `partition_read_definition` (function, line 2830) `static int partition_read_definition(
                Context *c,
                Partition *p,
 ...`
  - `find_verity_sibling` (function, line 3057) `static int find_verity_sibling(Context *context, Partition *p, VerityMode mode, Partition **ret)`
  - `LIST_FOREACH` (function, line 3071) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_open_and_lock_backing_fd` (function, line 3097) `static int context_open_and_lock_backing_fd(const char *node, int operation, int *backing_fd)`
  - `determine_current_padding` (function, line 3119) `static int determine_current_padding(
                struct fdisk_context *c,
                st...`
  - `verify_regular_or_block` (function, line 3188) `static int verify_regular_or_block(int fd)`
  - `context_copy_from_one` (function, line 3208) `static int context_copy_from_one(Context *context, const char *src)`
  - `context_copy_from` (function, line 3342) `static int context_copy_from(Context *context)`
  - `STRV_FOREACH` (function, line 3347) `STRV_FOREACH(src, arg_copy_from)`
  - `check_cross_def_ranges_valid` (function, line 3356) `static bool check_cross_def_ranges_valid(uint64_t a_min, uint64_t a_max, uint64_t b_min, uint64_t...`
  - `supplement_find_target` (function, line 3366) `static int supplement_find_target(const Context *context, const Partition *supplement, Partition ...`
  - `LIST_FOREACH` (function, line 3373) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_read_definitions` (function, line 3408) `static int context_read_definitions(Context *context)`
  - `STRV_FOREACH` (function, line 3429) `STRV_FOREACH(f, files)`
  - `LIST_FOREACH` (function, line 3453) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 3492) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 3508) `LIST_FOREACH(partitions, p, context->partitions)`
  - `fdisk_ask_cb` (function, line 3538) `static int fdisk_ask_cb(struct fdisk_context *c, struct fdisk_ask *ask, void *data)`
  - `fdisk_set_disklabel_id_by_uuid` (function, line 3557) `static int fdisk_set_disklabel_id_by_uuid(struct fdisk_context *c, sd_id128_t id)`
  - `derive_uuid` (function, line 3571) `static int derive_uuid(sd_id128_t base, const char *token, sd_id128_t *ret)`
  - `derive_salt` (function, line 3593) `static void derive_salt(sd_id128_t base, const char *token, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `context_load_fallback_metrics` (function, line 3599) `static int context_load_fallback_metrics(Context *context)`
  - `context_load_partition_table` (function, line 3608) `static int context_load_partition_table(Context *context)`
  - `LIST_FOREACH` (function, line 3864) `LIST_FOREACH(partitions, pp, context->partitions)`
  - `context_unload_partition_table` (function, line 3985) `static void context_unload_partition_table(Context *context)`
  - `LIST_FOREACH` (function, line 3988) `LIST_FOREACH(partitions, p, context->partitions)`
  - `format_size_change` (function, line 4041) `static int format_size_change(uint64_t from, uint64_t to, char **ret)`
  - `partition_label` (function, line 4063) `static const char *partition_label(const Partition *p)`
  - `volume_label` (function, line 4075) `static int volume_label(const Partition *p, char **ret)`
  - `context_dump_partitions` (function, line 4096) `static int context_dump_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 4155) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_bar_char_process_partition` (function, line 4269) `static int context_bar_char_process_partition(
                Context *context,
                ...`
  - `partition_hint` (function, line 4317) `static int partition_hint(const Partition *p, const char *node, char **ret)`
  - `context_dump_partition_bar` (function, line 4355) `static int context_dump_partition_bar(Context *context)`
  - `LIST_FOREACH` (function, line 4371) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 4406) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_has_roothash` (function, line 4473) `static bool context_has_roothash(Context *context)`
  - `context_dump` (function, line 4481) `static int context_dump(Context *context, bool late)`
  - `context_changed` (function, line 4520) `static bool context_changed(const Context *context)`
  - `LIST_FOREACH` (function, line 4523) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_wipe_range` (function, line 4537) `static int context_wipe_range(Context *context, uint64_t offset, uint64_t size)`
  - `context_wipe_partition` (function, line 4586) `static int context_wipe_partition(Context *context, Partition *p)`
  - `context_discard_range` (function, line 4604) `static int context_discard_range(
                Context *context,
                uint64_t offs...`
  - `context_discard_partition` (function, line 4664) `static int context_discard_partition(Context *context, Partition *p)`
  - `context_discard_gap_after` (function, line 4699) `static int context_discard_gap_after(Context *context, Partition *p)`
  - `LIST_FOREACH` (function, line 4718) `LIST_FOREACH(partitions, q, context->partitions)`
  - `partition_defer` (function, line 4764) `static bool partition_defer(Context *c, const Partition *p)`
  - `context_wipe_and_discard` (function, line 4780) `static int context_wipe_and_discard(Context *context)`
  - `LIST_FOREACH` (function, line 4792) `LIST_FOREACH(partitions, p, context->partitions)`
  - `decrypted_partition_target_free` (function, line 4833) `static DecryptedPartitionTarget* decrypted_partition_target_free(DecryptedPartitionTarget *t)`
  - `partition_target_fd` (function, line 4864) `static int partition_target_fd(PartitionTarget *t)`
  - `partition_target_path` (function, line 4880) `static const char* partition_target_path(PartitionTarget *t)`
  - `partition_target_free` (function, line 4893) `static PartitionTarget* partition_target_free(PartitionTarget *t)`
  - `prepare_temporary_file` (function, line 4907) `static int prepare_temporary_file(Context *context, PartitionTarget *t, uint64_t size)`
  - `loop_device_error_is_fatal` (function, line 4951) `static bool loop_device_error_is_fatal(const Partition *p, int r)`
  - `partition_target_prepare` (function, line 4956) `static int partition_target_prepare(
                Context *context,
                Partition ...`
  - `partition_target_grow` (function, line 5020) `static int partition_target_grow(PartitionTarget *t, uint64_t size)`
  - `partition_target_sync` (function, line 5039) `static int partition_target_sync(Context *context, Partition *p, PartitionTarget *t)`
  - `dmcrypt_integrity_alg_name` (function, line 5085) `static const char* dmcrypt_integrity_alg_name(Partition *p)`
  - `dmcrypt_proper_key_size` (function, line 5101) `static size_t dmcrypt_proper_key_size(Partition *p)`
  - `partition_encrypt` (function, line 5115) `static int partition_encrypt(Context *context, Partition *p, PartitionTarget *target, bool offline)`
  - `partition_format_verity_hash` (function, line 5592) `static int partition_format_verity_hash(
                Context *context,
                Partit...`
  - `sign_verity_roothash` (function, line 5708) `static int sign_verity_roothash(
                Context *context,
                const struct i...`
  - `lookup_verity_settings_by_uuid_pair` (function, line 5753) `static const VeritySettings *lookup_verity_settings_by_uuid_pair(sd_id128_t data_uuid, sd_id128_t...`
  - `partition_format_verity_sig` (function, line 5773) `static int partition_format_verity_sig(Context *context, Partition *p)`
  - `progress_bytes` (function, line 5869) `static int progress_bytes(uint64_t n_bytes, uint64_t bps, void *userdata)`
  - `context_copy_blocks` (function, line 5914) `static int context_copy_blocks(Context *context)`
  - `LIST_FOREACH` (function, line 5921) `LIST_FOREACH(partitions, p, context->partitions)`
  - `add_exclude_path` (function, line 6018) `static int add_exclude_path(const char *path, Hashmap **denylist, DenyType type)`
  - `shallow_join_strv` (function, line 6046) `static int shallow_join_strv(char ***ret, char **a, char **b)`
  - `make_copy_files_denylist` (function, line 6071) `static int make_copy_files_denylist(
                Context *context,
                const Part...`
  - `NULSTR_FOREACH` (function, line 6091) `NULSTR_FOREACH(s, APIVFS_TMP_DIRS_NULSTR)`
  - `STRV_FOREACH` (function, line 6112) `STRV_FOREACH(e, override_exclude_src ?: p->exclude_files_source)`
  - `STRV_FOREACH` (function, line 6121) `STRV_FOREACH(e, override_exclude_tgt ?: p->exclude_files_target)`
  - `LIST_FOREACH` (function, line 6151) `LIST_FOREACH(partitions, q, context->partitions)`
  - `NULSTR_FOREACH` (function, line 6158) `NULSTR_FOREACH(s, sources)`
  - `NULSTR_FOREACH` (function, line 6174) `NULSTR_FOREACH(s, APIVFS_TMP_DIRS_NULSTR)`
  - `add_subvolume_path` (function, line 6191) `static int add_subvolume_path(const char *path, BtrfsSubvolFlags flags, Hashmap **subvolumes)`
  - `make_subvolumes_hashmap` (function, line 6217) `static int make_subvolumes_hashmap(const Partition *p, Hashmap **ret)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6225) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `make_subvolumes_by_source_inode_hashmap` (function, line 6255) `static int make_subvolumes_by_source_inode_hashmap(
                const Partition *p,
         ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6269) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `file_is_denylisted` (function, line 6301) `static int file_is_denylisted(const char *source, Hashmap *denylist)`
  - `do_copy_files` (function, line 6340) `static int do_copy_files(Context *context, Partition *p, const char *root)`
  - `FOREACH_ARRAY` (function, line 6367) `FOREACH_ARRAY(line, copy_files, n_copy_files)`
  - `FOREACH_ARRAY` (function, line 6389) `FOREACH_ARRAY(line, copy_files, n_copy_files)`
  - `do_make_directories` (function, line 6515) `static int do_make_directories(Partition *p, const char *root)`
  - `STRV_FOREACH` (function, line 6533) `STRV_FOREACH(d, override_dirs ?: p->make_directories)`
  - `do_make_symlinks` (function, line 6542) `static int do_make_symlinks(Partition *p, const char *root)`
  - `STRV_FOREACH_PAIR` (function, line 6548) `STRV_FOREACH_PAIR(path, target, p->make_symlinks)`
  - `make_subvolumes_read_only` (function, line 6563) `static int make_subvolumes_read_only(Partition *p, const char *root)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6568) `ORDERED_HASHMAP_FOREACH(subvolume, p->subvolumes)`
  - `set_default_subvolume` (function, line 6590) `static int set_default_subvolume(Partition *p, const char *root)`
  - `partition_acquire_sibling_labels` (function, line 6611) `static int partition_acquire_sibling_labels(const Partition *p, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6622) `FOREACH_ELEMENT(sibling, p->siblings)`
  - `partition_acquire_sibling_uuids` (function, line 6638) `static int partition_acquire_sibling_uuids(const Partition *p, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 6647) `FOREACH_ELEMENT(sibling, p->siblings)`
  - `do_make_validatefs_xattrs` (function, line 6667) `static int do_make_validatefs_xattrs(const Partition *p, const char *root)`
  - `partition_populate_directory` (function, line 6723) `static int partition_populate_directory(Context *context, Partition *p, char **ret)`
  - `partition_populate_filesystem` (function, line 6766) `static int partition_populate_filesystem(Context *context, Partition *p, const char *node)`
  - `append_btrfs_subvols` (function, line 6830) `static int append_btrfs_subvols(char ***l, OrderedHashmap *subvolumes, const char *default_subvol...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6836) `ORDERED_HASHMAP_FOREACH(subvolume, subvolumes)`
  - `append_btrfs_inode_flags` (function, line 6856) `static int append_btrfs_inode_flags(char ***l, OrderedHashmap *subvolumes)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 6862) `ORDERED_HASHMAP_FOREACH(subvolume, subvolumes)`
  - `finalize_extra_mkfs_options` (function, line 6878) `static int finalize_extra_mkfs_options(const Partition *p, const char *root, char ***ret)`
  - `context_mkfs` (function, line 6915) `static int context_mkfs(Context *context)`
  - `LIST_FOREACH` (function, line 6922) `LIST_FOREACH(partitions, p, context->partitions)`
  - `partition_acquire_uuid` (function, line 7065) `static int partition_acquire_uuid(Context *context, Partition *p, sd_id128_t *ret)`
  - `HMAC` (function, line 7087) `* seed value as key for the HMAC (since the machine ID is something we generally don't want to le...`
  - `LIST_FOREACH` (function, line 7125) `LIST_FOREACH(partitions, q, context->partitions)`
  - `partition_acquire_label` (function, line 7143) `static int partition_acquire_label(Context *context, Partition *p, char **ret)`
  - `LIST_FOREACH` (function, line 7160) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_acquire_partition_uuids_and_labels` (function, line 7189) `static int context_acquire_partition_uuids_and_labels(Context *context)`
  - `LIST_FOREACH` (function, line 7194) `LIST_FOREACH(partitions, p, context->partitions)`
  - `set_gpt_flags` (function, line 7271) `static int set_gpt_flags(struct fdisk_partition *q, uint64_t flags)`
  - `BIT_FOREACH` (function, line 7275) `BIT_FOREACH(i, flags)`
  - `partition_merge_flags` (function, line 7284) `static uint64_t partition_merge_flags(Partition *p)`
  - `context_mangle_partitions` (function, line 7327) `static int context_mangle_partitions(Context *context)`
  - `LIST_FOREACH` (function, line 7332) `LIST_FOREACH(partitions, p, context->partitions)`
  - `split_name_printf` (function, line 7459) `static int split_name_printf(Partition *p, char **ret)`
  - `split_node` (function, line 7475) `static int split_node(const char *node, char **ret_base, char **ret_ext)`
  - `split_name_resolve` (function, line 7505) `static int split_name_resolve(Context *context)`
  - `LIST_FOREACH` (function, line 7519) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 7540) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 7544) `LIST_FOREACH(partitions, q, context->partitions)`
  - `context_split` (function, line 7563) `static int context_split(Context *context)`
  - `LIST_FOREACH` (function, line 7579) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_write_partition_table` (function, line 7619) `static int context_write_partition_table(Context *context)`
  - `context_read_seed` (function, line 7709) `static int context_read_seed(Context *context, const char *root)`
  - `context_factory_reset` (function, line 7735) `static int context_factory_reset(Context *context)`
  - `LIST_FOREACH` (function, line 7754) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_can_factory_reset` (function, line 7783) `static int context_can_factory_reset(Context *context)`
  - `resolve_copy_blocks_auto_candidate` (function, line 7793) `static int resolve_copy_blocks_auto_candidate(
                dev_t partition_devno,
           ...`
  - `resolve_copy_blocks_auto_candidate_harder` (function, line 7918) `static int resolve_copy_blocks_auto_candidate_harder(
                dev_t start_devno,
        ...`
  - `find_backing_devno` (function, line 7994) `static int find_backing_devno(
                const char *path,
                const char *root...`
  - `resolve_copy_blocks_auto` (function, line 8023) `static int resolve_copy_blocks_auto(
                GptPartitionType type,
                const...`
  - `context_open_copy_block_paths` (function, line 8182) `static int context_open_copy_block_paths(
                Context *context,
                dev_t...`
  - `LIST_FOREACH` (function, line 8193) `LIST_FOREACH(partitions, p, context->partitions)`
  - `fd_apparent_size` (function, line 8301) `static int fd_apparent_size(int fd, uint64_t *ret)`
  - `need_fstab_one` (function, line 8346) `static bool need_fstab_one(const Partition *p)`
  - `need_fstab` (function, line 8361) `static bool need_fstab(const Context *context)`
  - `make_by_uuid_symlink_path` (function, line 8371) `static int make_by_uuid_symlink_path(const Partition *p, char **ret)`
  - `context_fstab` (function, line 8394) `static int context_fstab(Context *context)`
  - `LIST_FOREACH` (function, line 8421) `LIST_FOREACH(partitions, p, context->partitions)`
  - `FOREACH_ARRAY` (function, line 8431) `FOREACH_ARRAY(mountpoint, p->mountpoints, p->n_mountpoints)`
  - `need_crypttab_one` (function, line 8501) `static bool need_crypttab_one(const Partition *p)`
  - `need_crypttab` (function, line 8516) `static bool need_crypttab(Context *context)`
  - `context_crypttab` (function, line 8526) `static int context_crypttab(Context *context, bool late)`
  - `LIST_FOREACH` (function, line 8553) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_update_verity_size` (function, line 8582) `static int context_update_verity_size(Context *context)`
  - `LIST_FOREACH` (function, line 8586) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_minimize` (function, line 8634) `static int context_minimize(Context *context)`
  - `LIST_FOREACH` (function, line 8647) `LIST_FOREACH(partitions, p, context->partitions)`
  - `LIST_FOREACH` (function, line 8867) `LIST_FOREACH(partitions, p, context->partitions)`
  - `context_load_keys` (function, line 8933) `static int context_load_keys(Context *context)`
  - `parse_partition_types` (function, line 8984) `static int parse_partition_types(const char *p, GptPartitionType **partitions, size_t *n_partitions)`
  - `parse_join_signature` (function, line 9013) `static int parse_join_signature(const char *p, Set **verity_settings_map)`
  - `help` (function, line 9069) `static int help(void)`
  - `parse_argv` (function, line 9184) `static int parse_argv(int argc, char *argv[])`
  - `parse_proc_cmdline_factory_reset` (function, line 9853) `static int parse_proc_cmdline_factory_reset(void)`
  - `parse_efi_variable_factory_reset` (function, line 9873) `static int parse_efi_variable_factory_reset(void)`
  - `remove_efi_variable_factory_reset` (function, line 9906) `static int remove_efi_variable_factory_reset(void)`
  - `acquire_root_devno` (function, line 9921) `static int acquire_root_devno(
                const char *p,
                const char *root,
 ...`
  - `find_root` (function, line 10002) `static int find_root(Context *context)`
  - `FOREACH_STRING` (function, line 10052) `FOREACH_STRING(p, "/", "/usr")`
  - `resize_pt` (function, line 10079) `static int resize_pt(int fd, uint64_t sector_size)`
  - `resize_backing_fd` (function, line 10107) `static int resize_backing_fd(
                const char *node,           /* The primary way we a...`
  - `determine_auto_size` (function, line 10238) `static int determine_auto_size(
                Context *c,
                int level,
          ...`
  - `LIST_FOREACH` (function, line 10258) `LIST_FOREACH(partitions, p, c->partitions)`
  - `context_ponder` (function, line 10298) `static int context_ponder(Context *context)`
  - `LIST_FOREACH` (function, line 10324) `LIST_FOREACH(partitions, p, context->partitions)`
  - `vl_method_list_candidate_devices` (function, line 10353) `static int vl_method_list_candidate_devices(
                sd_varlink *link,
                sd...`
  - `FOREACH_ARRAY` (function, line 10399) `FOREACH_ARRAY(d, l, n)`
  - `run_parameters_done` (function, line 10427) `static void run_parameters_done(RunParameters *p)`
  - `vl_method_run` (function, line 10434) `static int vl_method_run(
                sd_varlink *link,
                sd_json_variant *para...`
  - `vl_server` (function, line 10584) `static int vl_server(void)`
  - `run` (function, line 10615) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 216) `STATIC_DESTRUCTOR_REGISTER(arg_node, freep);`
  - `assert` (function, line 308) `assert(f || n == 0);`
  - `free` (function, line 311) `free(i->where);`
  - `mfree` (function, line 332) `return mfree(c);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 405) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(subvolume_hash_ops, char, path_hash_func, path_compare, Subvolume, subvolume_free);`
  - `LIST_FIELDS` (function, line 503) `LIST_FIELDS(struct Partition, partitions);`
  - `LIST_HEAD` (function, line 519) `LIST_HEAD(Partition, partitions);`
  - `MAX` (function, line 622) `return MAX(arg_grain_size > 0 ? arg_grain_size : 4096U, sector_size);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (function, line 624) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP(empty_mode, EmptyMode);`
  - `strv_free` (function, line 764) `strv_free(p->drop_in_files);`
  - `safe_close` (function, line 775) `safe_close(p->copy_blocks_fd);`
  - `ordered_hashmap_free` (function, line 782) `ordered_hashmap_free(p->subvolumes);`
  - `iovec_done_erase` (function, line 788) `iovec_done_erase(&p->key);`
  - `iovec_done` (function, line 792) `iovec_done(&p->roothash);`
  - `unlink_and_free` (function, line 796) `unlink_and_free(p->split_path);`
  - `LIST_REMOVE` (function, line 884) `LIST_REMOVE(partitions, context->partitions, p);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 892) `DEFINE_TRIVIAL_CLEANUP_FUNC(Partition*, partition_free);`
  - `X509_free` (function, line 958) `X509_free(context->certificate);`
  - `openssl_ask_password_ui_free` (function, line 959) `openssl_ask_password_ui_free(context->ui);`
  - `EVP_PKEY_free` (function, line 960) `EVP_PKEY_free(context->private_key);`
  - `log_info` (function, line 1015) `log_info("Can't grow existing partition %s of priority %" PRIi32 ", ignoring.", strna(p->current_label ?: p->new_label), p->priority);`
  - `minimal_size_by_fs_name` (function, line 1092) `return minimal_size_by_fs_name(p->format);`
  - `LESS_BY` (function, line 1262) `return LESS_BY(free_area_current_end(context, a), free_area_min_end(context, a));`
  - `CMP` (function, line 1268) `return CMP(free_area_available_for_new_partitions(context, *a), free_area_available_for_new_partitions(context, *b));`
  - `typesafe_qsort_r` (function, line 1293) `typesafe_qsort_r(context->free_areas, context->n_free_areas, free_area_compare, context);`
  - `log_error_errno` (function, line 1424) `overflow_sum: return log_error_errno(SYNTHETIC_ERRNO(EOVERFLOW), "Combined weight of partition exceeds unsigned 64-bit range, refusing.");`
  - `log_warning` (function, line 1749) `log_warning("Not enough space left in free area to re-align partition start to grain size, " "next partition may start at an unaligned offset.");`
  - `log_syntax` (function, line 1809) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to expand specifiers in Label=, ignoring: %s", rvalue);`
  - `free_and_replace` (function, line 1833) `free_and_replace(*label, resolved);`
  - `free_and_strdup_warn` (function, line 2010) `return free_and_strdup_warn(fstype, rvalue);`
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (function, line 2437) `static DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT(config_parse_encrypt, encrypt_mode, EncryptMode, ENCRYPT_OFF);`
  - `tpm2_parse_pcr_argument_append` (function, line 2667) `return tpm2_parse_pcr_argument_append(rvalue, &partition->tpm2_hash_pcr_values, &partition->tpm2_n_hash_pcr_values);`
  - `SD_JSON_BUILD_PAIR` (function, line 2821) `SD_JSON_BUILD_PAIR("phase", JSON_BUILD_STRING_UNDERSCORIFY(progress_phase_to_string(phase))), JSON_BUILD_PAIR_STRING_NON_EMPTY("object", object), JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("progress", percent`
  - `STRV_MAKE_CONST` (function, line 2898) `STRV_MAKE_CONST(path), conf_file_dirs, dropin_dirname, c->definitions ? NULL : arg_root, /* root_fd= */ -EBADF, "Partition\0", config_item_table_lookup, table, CONFIG_PARSE_WARN, p, /* ret_stats_by_pa`
  - `log_debug` (function, line 3114) `log_debug("Device %s opened and locked.", node);`
  - `LIST_INSERT_AFTER` (function, line 3334) `LIST_INSERT_AFTER(partitions, context->partitions, last, np);`
  - `assert_se` (function, line 3501) `assert_se(dp = p->siblings[VERITY_DATA]);`
  - `TAKE_PTR` (function, line 3553) `TAKE_PTR(ids);`
  - `fdisk_set_ask` (function, line 3568) `return fdisk_set_ask(c, NULL, NULL);`
  - `hmac_sha256` (function, line 3585) `hmac_sha256(base.bytes, sizeof(base.bytes), token, strlen(token), result.md);`
  - `assert_cc` (function, line 3589) `assert_cc(sizeof(result.md) == sizeof(result.id) * 2);`
  - `assert_not_reached` (function, line 3770) `default: assert_not_reached();`
  - `fdisk_ref_partition` (function, line 3878) `fdisk_ref_partition(p);`
  - `fdisk_unref_partition` (function, line 4009) `fdisk_unref_partition(p->current_partition);`
  - `fdisk_unref_context` (function, line 4035) `fdisk_unref_context(context->fdisk_context);`
  - `gpt_partition_type_uuid_to_string` (function, line 4072) `return gpt_partition_type_uuid_to_string(p->type.uuid);`
  - `table_set_json_field_name` (function, line 4130) `table_set_json_field_name(t, 3, "partno");`
  - `table_print_with_pager` (function, line 4266) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `putc` (function, line 4377) `putc(' ', stdout);`
  - `fputs` (function, line 4384) `fputs(z ? ansi_green() : ansi_yellow(), stdout);`
  - `fflush` (function, line 4515) `fflush(stdout);`
  - `sym_crypt_free` (function, line 4848) `sym_crypt_free(t->device);`
  - `loop_device_unref` (function, line 4899) `loop_device_unref(t->loop);`
  - `log_debug_errno` (function, line 5003) `log_debug_errno(r, "No access to loop devices, falling back to a regular file");`
  - `cryptsetup_enable_logging` (function, line 5190) `cryptsetup_enable_logging(cd);`
  - `SD_ID128_TO_UUID_STRING` (function, line 5215) `SD_ID128_TO_UUID_STRING(p->luks_uuid), NULL, /* volume_key_size= */ volume_key_size, &luks_params);`
  - `strempty` (function, line 5269) `strempty(iovec_key->iov_base), iovec_key->iov_len);`
  - `iovec_is_set` (function, line 5371) `iovec_is_set(&pubkey) ? &public : NULL, /* use_pin= */ false, arg_tpm2_pcrlock && !iovec_is_set(&pubkey) ? &pcrlock_policy : NULL, policy_hash + 0);`
  - `CLEANUP_ARRAY` (function, line 5394) `CLEANUP_ARRAY(blobs, n_blobs, iovec_array_free);`
  - `sym_crypt_get_cipher` (function, line 5493) `sym_crypt_get_cipher(cd), sym_crypt_get_cipher_mode(cd), &reencrypt_params);`
  - `memcpy_safe` (function, line 5692) `memcpy_safe(dp->new_uuid.bytes, rh.iov_base, sizeof(sd_id128_t));`
  - `memcpy` (function, line 5763) `memcpy(root_hash_key, data_uuid.bytes, sizeof(sd_id128_t));`
  - `set_get` (function, line 5770) `return set_get(arg_verity_settings, &key);`
  - `clear_progress_bar` (function, line 5978) `clear_progress_bar(/* prefix= */ NULL);`
  - `close_and_replace` (function, line 6334) `close_and_replace(pfd, new_pfd);`
  - `log_notice_errno` (function, line 6408) `log_notice_errno(sfd, "Failed to open source file '%s%s', skipping: %m", strempty(arg_copy_source), line->source);`
  - `timespec_store` (function, line 6505) `timespec_store(&tspec, ts);`
  - `strv_sort` (function, line 6632) `strv_sort(l);`
  - `_exit` (function, line 6794) `_exit(EXIT_FAILURE);`
  - `fdisk_partition_set_attrs` (function, line 7281) `return fdisk_partition_set_attrs(q, strempty(a));`
  - `specifier_printf` (function, line 7472) `return specifier_printf(p->split_name_format, NAME_MAX, table, arg_root, p, ret);`
  - `log_notice` (function, line 7632) `log_notice("Refusing to repartition, please re-run with --dry-run=no.");`
  - `device` (function, line 8043) `* thus declares which device (and its partition subdevices) we shall limit access to. If * restrict_devno is zero no device probing access shall be allowed at all (used for --root=) and if * it is (de`
  - `xsprintf_sys_block_path` (function, line 8090) `xsprintf_sys_block_path(p, "/slaves", devno);`
  - `fprintf` (function, line 8447) `fprintf(f, "%s %s %s %s 0 %i\n", what, mountpoint->where, p->format, options, p->type.designator == PARTITION_ROOT ? 1 : 2);`
  - `fwrite` (function, line 8472) `fwrite(c, 1, acs - c, f);`
  - `ansi_underline` (function, line 9177) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `version` (function, line 9298) `case ARG_VERSION: return version();`
  - `log_full` (function, line 10285) `log_full(level, "Automatically determined minimal disk image size as %s.", FORMAT_BYTES(minimal_size));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 10402) `SD_JSON_BUILD_PAIR_STRING("node", d->node), JSON_BUILD_PAIR_STRV_NON_EMPTY("symlinks", d->symlinks), JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL("diskseq", d->diskseq, UINT64_MAX), JSON_BUILD_PAIR_UNSIGNED_NOT`
  - `JSON_DISPATCH_ENUM_DEFINE` (function, line 10415) `static JSON_DISPATCH_ENUM_DEFINE(json_dispatch_empty_mode, EmptyMode, empty_mode_from_string);`
  - `sd_varlink_replybo` (function, line 10526) `return sd_varlink_replybo( link, SD_JSON_BUILD_PAIR_UNSIGNED("minimalSizeBytes", minimal_size));`
  - `sd_varlink_errorbo` (function, line 10552) `return sd_varlink_errorbo( link, "io.systemd.Repart.InsufficientFreeSpace", SD_JSON_BUILD_PAIR_UNSIGNED("currentSizeBytes", current_size), JSON_BUILD_PAIR_UNSIGNED_NON_ZERO("needFreeBytes", need_free)`
  - `sd_varlink_reply` (function, line 10581) `return sd_varlink_reply(link, NULL);`
  - `log_setup` (function, line 10622) `log_setup();`
  - `strv_uniq` (function, line 10725) `strv_uniq(context->definitions);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 10875) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `DEFAULT_MIN_SIZE` (macro, line 91) `#define DEFAULT_MIN_SIZE`
  - `HARD_MIN_SIZE` (macro, line 94) `#define HARD_MIN_SIZE`
  - `VERITY_SIG_SIZE` (macro, line 97) `#define VERITY_SIG_SIZE`
  - `GPT_METADATA_SIZE` (macro, line 100) `#define GPT_METADATA_SIZE`
  - `LUKS2_METADATA_SIZE` (macro, line 103) `#define LUKS2_METADATA_SIZE`
  - `LUKS2_METADATA_KEEP_FREE` (macro, line 106) `#define LUKS2_METADATA_KEEP_FREE`
  - `VOLUME_KEY_SIZE` (macro, line 109) `#define VOLUME_KEY_SIZE`
  - `DEFAULT_FILESYSTEM_SECTOR_SIZE` (macro, line 113) `#define DEFAULT_FILESYSTEM_SECTOR_SIZE`
  - `ESP_MIN_SIZE` (macro, line 121) `#define ESP_MIN_SIZE`
  - `ESP_MIN_SIZE_4K` (macro, line 122) `#define ESP_MIN_SIZE_4K`
  - `APIVFS_TMP_DIRS_NULSTR` (macro, line 123) `#define APIVFS_TMP_DIRS_NULSTR`
  - `AUTOMATIC_FSTAB_HEADER_START` (macro, line 125) `#define AUTOMATIC_FSTAB_HEADER_START`
  - `AUTOMATIC_FSTAB_HEADER_END` (macro, line 127) `#define AUTOMATIC_FSTAB_HEADER_END`
  - `PARTITION_IS_FOREIGN` (macro, line 506) `#define PARTITION_IS_FOREIGN(p)`
  - `PARTITION_EXISTS` (macro, line 508) `#define PARTITION_EXISTS(p)`
  - `PARTITION_SUPPRESSED` (macro, line 509) `#define PARTITION_SUPPRESSED(p)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/efivars.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/hmac.h`, `src/basic/initrd-util.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/ratelimit.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/utf8.h`, `src/basic/xattr-util.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/ask-password-api.h`, `src/shared/blkid-util.h`, `src/shared/blockdev-list.h`, `src/shared/blockdev-util.h`, `src/shared/btrfs-util.h`, `src/shared/conf-parser.h`, `src/shared/copy.h`, `src/shared/cryptsetup-util.h`, `src/shared/dissect-image.h`, `src/shared/factory-reset.h`, `src/shared/fdisk-util.h`, `src/shared/format-table.h`, `src/shared/gpt.h`, `src/shared/image-policy.h`, `src/shared/install-file.h`, `src/shared/libmount-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mkfs-util.h`, `src/shared/mount-util.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/parse-helpers.h`, `src/shared/pretty-print.h`, `src/shared/reread-partition-table.h`, `src/shared/resize-fs.h`, `src/shared/rm-rf.h`, `src/shared/specifier.h`, `src/shared/tpm2-util.h`, `src/shared/varlink-io.systemd.Repart.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/reply-password/reply-password.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `send_on_socket` (function, line 9) `static int send_on_socket(int fd, const char *socket_name, const void *packet, size_t size)`
  - `run` (function, line 27) `static int run(int argc, char *argv[])`
  - `assert` (function, line 13) `assert(fd >= 0);`
  - `log_setup` (function, line 33) `log_setup();`
  - `log_error_errno` (function, line 63) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Invalid first argument %s", argv[1]);`
  - `DEFINE_MAIN_FUNCTION` (function, line 72) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/shared/main-func.h`

## src/report/report.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 48)
  - `LinkInfo` (struct, line 56)
  - `Action` (enum, line 41)
  - `action` (type_alias, line 47) `typedef struct Context { Action action;`
  - `link_info_free` (function, line 61) `static LinkInfo* link_info_free(LinkInfo *li)`
  - `context_done` (function, line 70) `static void context_done(Context *context)`
  - `metric_compare` (function, line 85) `static int metric_compare(sd_json_variant *const *a, sd_json_variant *const *b)`
  - `metrics_name_valid` (function, line 116) `static int metrics_name_valid(const char *metric_name)`
  - `metric_startswith_prefix` (function, line 139) `static bool metric_startswith_prefix(const char *metric_name, const char *prefix)`
  - `metrics_verdict` (function, line 156) `static Verdict metrics_verdict(LinkInfo *li, sd_json_variant *metric)`
  - `STRV_FOREACH` (function, line 200) `STRV_FOREACH(i, arg_matches)
                        if (streq(metric_name, *i) ||
              ...`
  - `metrics_on_query_reply` (function, line 215) `static int metrics_on_query_reply(
                sd_varlink *link,
                sd_json_vari...`
  - `metrics_call` (function, line 268) `static int metrics_call(Context *context, const char *name, const char *path)`
  - `metrics_output_list` (function, line 320) `static int metrics_output_list(Context *context, Table **ret)`
  - `FOREACH_ARRAY` (function, line 332) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `metrics_output_describe` (function, line 374) `static int metrics_output_describe(Context *context, Table **ret)`
  - `FOREACH_ARRAY` (function, line 386) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `metrics_output` (function, line 425) `static int metrics_output(Context *context)`
  - `FOREACH_ARRAY` (function, line 434) `FOREACH_ARRAY(m, context->metrics, context->n_metrics)`
  - `parse_metrics_matches` (function, line 482) `static int parse_metrics_matches(char **matches)`
  - `STRV_FOREACH` (function, line 485) `STRV_FOREACH(i, matches)`
  - `test_service_matches` (function, line 500) `static bool test_service_matches(const char *service)`
  - `STRV_FOREACH` (function, line 516) `STRV_FOREACH(i, arg_matches)`
  - `readdir_sources` (function, line 528) `static int readdir_sources(char **ret_directory, DirectoryEntries **ret)`
  - `FOREACH_ARRAY` (function, line 556) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `verb_metrics` (function, line 578) `static int verb_metrics(int argc, char *argv[], uintptr_t data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 612) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `verb_list_sources` (function, line 658) `static int verb_list_sources(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 713) `static int help(void)`
  - `verb_help` (function, line 750) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 754) `static int parse_argv(int argc, char *argv[])`
  - `report_main` (function, line 825) `static int report_main(int argc, char *argv[])`
  - `run` (function, line 837) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 38) `STATIC_DESTRUCTOR_REGISTER(arg_matches, strv_freep);`
  - `sd_varlink_close_unref` (function, line 65) `sd_varlink_close_unref(li->link);`
  - `free` (function, line 67) `free(li->name);`
  - `mfree` (function, line 68) `return mfree(li);`
  - `set_free` (function, line 74) `set_free(context->link_infos);`
  - `sd_json_variant_unref_many` (function, line 76) `sd_json_variant_unref_many(context->metrics, context->n_metrics);`
  - `sd_event_unref` (function, line 77) `sd_event_unref(context->event);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 79) `DEFINE_TRIVIAL_CLEANUP_FUNC(LinkInfo*, link_info_free);`
  - `assert` (function, line 91) `assert(a && *a);`
  - `strcmp_ptr` (function, line 113) `return strcmp_ptr(fields_str_a, fields_str_b);`
  - `log_debug_errno` (function, line 171) `log_debug_errno(r, "Failed to get metric name, assuming name is not valid: %m");`
  - `log_debug` (function, line 182) `log_debug("Metric name '%s' is not valid, skipping.", metric_name);`
  - `log_warning` (function, line 233) `else log_warning("Varlink error from '%s', ignoring: %s", li->name, error_id);`
  - `assert_se` (function, line 260) `assert_se(set_remove(context->link_infos, li) == li);`
  - `_cleanup_` (function, line 298) `_cleanup_(link_info_freep) LinkInfo *li = new(LinkInfo, 1);`
  - `TAKE_PTR` (function, line 316) `TAKE_PTR(li);`
  - `table_set_ersatz_string` (function, line 329) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `table_set_sort` (function, line 331) `table_set_sort(table, (size_t) 0, (size_t) 1, (size_t) 2, (size_t) 3);`
  - `log_warning_errno` (function, line 354) `log_warning_errno(r, "Cannot parse metric, skipping: %s", t);`
  - `typesafe_qsort` (function, line 430) `typesafe_qsort(context->metrics, context->n_metrics, metric_compare);`
  - `assert_not_reached` (function, line 460) `default: assert_not_reached();`
  - `printf` (function, line 476) `else printf("\n%zu metrics listed.\n", table_get_rows(table) - 1);`
  - `strv_sort_uniq` (function, line 496) `strv_sort_uniq(arg_matches);`
  - `version` (function, line 785) `case ARG_VERSION: return version();`
  - `dispatch_verb` (function, line 834) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 840) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 849) `DEFINE_MAIN_FUNCTION(run);`
  - `METRICS_MAX` (macro, line 28) `#define METRICS_MAX`
  - `METRICS_LINKS_MAX` (macro, line 30) `#define METRICS_LINKS_MAX`
  - `TIMEOUT_USEC` (macro, line 31) `#define TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/log.h`, `src/basic/recurse-dir.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-event.h`, `src/systemd/sd-varlink.h`

## src/rfkill/rfkill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_queue_item` (struct, line 32)
  - `Context` (struct, line 39)
  - `write_queue_item_free` (function, line 43) `static struct write_queue_item* write_queue_item_free(struct write_queue_item *item)`
  - `find_device` (function, line 65) `static int find_device(
                const struct rfkill_event *event,
                sd_devi...`
  - `determine_state_file` (function, line 94) `static int determine_state_file(
                const struct rfkill_event *event,
              ...`
  - `load_state` (function, line 134) `static int load_state(Context *c, const struct rfkill_event *event)`
  - `save_state_queue_remove` (function, line 188) `static void save_state_queue_remove(Context *c, int idx, const char *state_file)`
  - `LIST_FOREACH` (function, line 191) `LIST_FOREACH(queue, item, c->write_queue)
                if ((state_file && streq(item->file, st...`
  - `save_state_queue` (function, line 199) `static int save_state_queue(Context *c, const struct rfkill_event *event)`
  - `save_state_cancel` (function, line 227) `static int save_state_cancel(Context *c, const struct rfkill_event *event)`
  - `save_state_write_one` (function, line 243) `static int save_state_write_one(struct write_queue_item *item)`
  - `context_save_and_clear` (function, line 254) `static void context_save_and_clear(Context *c)`
  - `run` (function, line 267) `static int run(int argc, char *argv[])`
  - `LIST_FIELDS` (function, line 33) `LIST_FIELDS(struct write_queue_item, queue);`
  - `LIST_HEAD` (function, line 40) `LIST_HEAD(write_queue_item, write_queue);`
  - `free` (function, line 47) `free(item->file);`
  - `mfree` (function, line 49) `return mfree(item);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 63) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(rfkill_type, int);`
  - `assert` (function, line 73) `assert(event);`
  - `log_device_debug` (function, line 88) `log_device_debug(device, "Operating on rfkill device '%s'.", name);`
  - `assert_se` (function, line 114) `assert_se(type = rfkill_type_to_string(event->type));`
  - `log_debug` (function, line 157) `log_debug("Saved state '%s' to %s.", one_zero(event->soft), state_file);`
  - `assert_cc` (function, line 173) `assert_cc(offsetof(struct rfkill_event, op) < RFKILL_EVENT_SIZE_V1);`
  - `LIST_REMOVE` (function, line 195) `LIST_REMOVE(queue, c->write_queue, item);`
  - `LIST_APPEND` (function, line 222) `LIST_APPEND(queue, c->write_queue, item);`
  - `safe_close` (function, line 264) `safe_close(c->rfkill_fd);`
  - `log_setup` (function, line 275) `log_setup();`
  - `umask` (function, line 277) `umask(0022);`
  - `log_debug_errno` (function, line 290) `log_debug_errno(errno, "Missing rfkill subsystem, or no device present, exiting.");`
  - `log_error_errno` (function, line 293) `return log_error_errno(errno, "Failed to open %s: %m", "/dev/rfkill");`
  - `DEFINE_MAIN_FUNCTION` (function, line 376) `DEFINE_MAIN_FUNCTION(run);`
  - `EXIT_USEC` (macro, line 30) `#define EXIT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/list.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/main-func.h`, `src/shared/reboot-util.h`, `src/shared/udev-util.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-device.h`

## src/run-generator/run-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse` (function, line 24) `static int parse(const char *key, const char *value, void *data)`
  - `generate` (function, line 56) `static int generate(void)`
  - `STRV_FOREACH` (function, line 86) `STRV_FOREACH(c, arg_commands)`
  - `run` (function, line 123) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 20) `STATIC_DESTRUCTOR_REGISTER(arg_commands, strv_freep);`
  - `assert` (function, line 27) `assert(key);`
  - `free_and_strdup_warn` (function, line 43) `return free_and_strdup_warn(&arg_success_action, value);`
  - `fputs` (function, line 68) `fputs("[Unit]\n" "Description=Command from Kernel Command Line\n" "Documentation=man:systemd-run-generator(8)\n" "SourcePath=/proc/cmdline\n", f);`
  - `fprintf` (function, line 93) `fprintf(f, "ExecStart=%s\n", a);`
  - `generator_add_symlink` (function, line 117) `return generator_add_symlink( arg_dest, SPECIAL_DEFAULT_TARGET, /* dep_type= */ NULL, "kernel-command-line.target");`
  - `assert_se` (function, line 126) `assert_se(arg_dest = dest);`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 135) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/generator.h`, `src/shared/specifier.h`

## src/run/run.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `RunContext` (struct, line 1773)
  - `help` (function, line 139) `static int help(void)`
  - `help_sudo_mode` (function, line 215) `static int help_sudo_mode(void)`
  - `become_root` (function, line 264) `static bool become_root(void)`
  - `add_timer_property` (function, line 276) `static int add_timer_property(const char *name, const char *val)`
  - `make_login_shell_cmdline` (function, line 292) `static char** make_login_shell_cmdline(const char *shell)`
  - `parse_argv` (function, line 304) `static int parse_argv(int argc, char *argv[])`
  - `shell_prompt_hue` (function, line 885) `static double shell_prompt_hue(void)`
  - `shell_prompt_glyph` (function, line 895) `static Glyph shell_prompt_glyph(void)`
  - `pty_window_glyph` (function, line 905) `static Glyph pty_window_glyph(void)`
  - `parse_argv_sudo_mode` (function, line 915) `static int parse_argv_sudo_mode(int argc, char *argv[])`
  - `transient_unit_set_properties` (function, line 1323) `static int transient_unit_set_properties(sd_bus_message *m, UnitType t, char **properties)`
  - `transient_cgroup_set_properties` (function, line 1352) `static int transient_cgroup_set_properties(sd_bus_message *m)`
  - `transient_kill_set_properties` (function, line 1404) `static int transient_kill_set_properties(sd_bus_message *m)`
  - `transient_service_set_properties` (function, line 1418) `static int transient_service_set_properties(sd_bus_message *m, const char *pty_path, int pty_fd)`
  - `transient_scope_set_properties` (function, line 1667) `static int transient_scope_set_properties(sd_bus_message *m, bool allow_pidfd)`
  - `transient_timer_set_properties` (function, line 1697) `static int transient_timer_set_properties(sd_bus_message *m)`
  - `make_unit_name` (function, line 1714) `static int make_unit_name(UnitType t, char **ret)`
  - `connect_bus` (function, line 1749) `static int connect_bus(sd_bus **ret)`
  - `run_context_done` (function, line 1811) `static void run_context_done(RunContext *c)`
  - `on_retry_timer` (function, line 1830) `static int on_retry_timer(sd_event_source *s, uint64_t usec, void *userdata)`
  - `run_context_reconnect` (function, line 1838) `static int run_context_reconnect(RunContext *c)`
  - `run_context_check_started` (function, line 1903) `static int run_context_check_started(RunContext *c)`
  - `run_context_check_done` (function, line 1935) `static void run_context_check_done(RunContext *c)`
  - `map_job` (function, line 1964) `static int map_job(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *error, void ...`
  - `run_context_update` (function, line 1979) `static int run_context_update(RunContext *c)`
  - `on_properties_changed` (function, line 2035) `static int on_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `on_disconnected` (function, line 2039) `static int on_disconnected(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `run_context_attach_bus` (function, line 2046) `static int run_context_attach_bus(RunContext *c, sd_bus *bus)`
  - `run_context_detach_bus` (function, line 2087) `static void run_context_detach_bus(RunContext *c)`
  - `pty_forward_handler` (function, line 2099) `static int pty_forward_handler(PTYForward *f, int rcode, void *userdata)`
  - `make_transient_service_unit` (function, line 2122) `static int make_transient_service_unit(
                sd_bus *bus,
                sd_bus_messa...`
  - `bus_call_with_hint` (function, line 2167) `static int bus_call_with_hint(
                sd_bus *bus,
                sd_bus_message *messa...`
  - `acquire_invocation_id` (function, line 2190) `static int acquire_invocation_id(sd_bus *bus, const char *unit, sd_id128_t *ret)`
  - `fchown_to_capsule` (function, line 2233) `static int fchown_to_capsule(int fd, const char *capsule)`
  - `print_unit_invocation` (function, line 2252) `static int print_unit_invocation(const char *unit, sd_id128_t invocation_id)`
  - `run_context_setup_ptyfwd` (function, line 2279) `static int run_context_setup_ptyfwd(RunContext *c)`
  - `run_context_show_result` (function, line 2310) `static int run_context_show_result(RunContext *c)`
  - `start_transient_service` (function, line 2446) `static int start_transient_service(sd_bus *bus)`
  - `start_transient_scope` (function, line 2667) `static int start_transient_scope(sd_bus *bus)`
  - `make_transient_trigger_unit` (function, line 2867) `static int make_transient_trigger_unit(
                sd_bus *bus,
                sd_bus_messa...`
  - `start_transient_trigger` (function, line 2950) `static int start_transient_trigger(sd_bus *bus, const char *suffix)`
  - `shall_make_executable_absolute` (function, line 3041) `static bool shall_make_executable_absolute(void)`
  - `run` (function, line 3062) `static int run(int argc, char* argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 124) `STATIC_DESTRUCTOR_REGISTER(arg_description, freep);`
  - `pager_open` (function, line 143) `pager_open(arg_pager_flags);`
  - `printf` (function, line 149) `printf("%1$s [OPTIONS...] COMMAND [ARGUMENTS...]\n" "\n%5$sRun the specified command in a transient scope or service.%6$s\n\n" " -h --help Show this help\n" " --version Show package version\n" " --no-`
  - `assert` (function, line 270) `assert(!arg_empower);`
  - `STR_IN_SET` (function, line 273) `return STR_IN_SET(arg_exec_user, "root", "0");`
  - `strv_new` (function, line 301) `return strv_new(argv0);`
  - `version` (function, line 415) `case ARG_VERSION: return version();`
  - `STARTSWITH_SET` (function, line 633) `STARTSWITH_SET(optarg, "OnActiveSec=", "OnBootSec=", "OnStartupSec=", "OnUnitActiveSec=", "OnUnitInactiveSec=", "OnCalendar=");`
  - `free_and_replace` (function, line 681) `else free_and_replace(arg_working_directory, p);`
  - `assert_not_reached` (function, line 743) `default: assert_not_reached();`
  - `strv_free_and_replace` (function, line 803) `strv_free_and_replace(arg_cmdline, l);`
  - `log_error_errno` (function, line 821) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Command line to execute required.");`
  - `log_debug` (function, line 1167) `log_debug("Using %s stdio mode.", arg_stdio == ARG_STDIO_PTY ? "pty" : "direct");`
  - `bus_append_unit_property_assignment_many` (function, line 1349) `return bus_append_unit_property_assignment_many(m, t, properties);`
  - `log_debug_errno` (function, line 1733) `log_debug_errno(r, "Failed to acquire pidfd ID of myself, defaulting to randomized unit name: %m");`
  - `free` (function, line 1820) `free(c->active_state);`
  - `safe_close` (function, line 1827) `safe_close(c->pty_fd);`
  - `log_info` (function, line 1879) `log_info("Reconnected to bus.");`
  - `log_warning_errno` (function, line 1883) `retry_timer: log_warning_errno(r, "Failed to reconnect, retrying in 2s: %m");`
  - `free_and_strdup` (function, line 1976) `return free_and_strdup(p, id == 0 ? NULL : job);`
  - `log_info_errno` (function, line 2019) `log_info_errno(r, "Bus call failed due to connection problems. Trying to reconnect...");`
  - `fchmod_and_chown` (function, line 2249) `return fchmod_and_chown(fd, 0600, st.st_uid, st.st_gid);`
  - `sd_json_variant_dump` (function, line 2276) `return sd_json_variant_dump(v, arg_json_format_flags, stdout, NULL);`
  - `polkit_agent_close` (function, line 2289) `polkit_agent_close();`
  - `ask_password_agent_close` (function, line 2290) `ask_password_agent_close();`
  - `pty_forward_set_hangup_handler` (function, line 2298) `pty_forward_set_hangup_handler(c->forward, pty_forward_handler, c);`
  - `_cleanup_` (function, line 2315) `_cleanup_(table_unrefp) Table *t = table_new_vertical();`
  - `sigchld_code_to_string` (function, line 2343) `sigchld_code_to_string(c->exit_code), c->exit_status, strna(c->exit_code == CLD_EXITED ? exit_status_to_string(c->exit_status, EXIT_STATUS_FULL) : signal_to_string(c->exit_status)));`
  - `FORMAT_BYTES` (function, line 2391) `FORMAT_BYTES(c->memory_peak), swap);`
  - `fork_notify_terminate` (function, line 2649) `fork_notify_terminate(&journal_pid);`
  - `log_warning` (function, line 2854) `log_warning("Referenced but unset environment variable evaluates to an empty string: %s", strna(ju));`
  - `execvpe` (function, line 2862) `execvpe(arg_cmdline[0], arg_cmdline, env);`
  - `log_setup` (function, line 3066) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 3137) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/capsule-util.h`, `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/signal-util.h`, `src/basic/special.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/ask-password-agent.h`, `src/shared/bus-locator.h`, `src/shared/bus-map-properties.h`, `src/shared/bus-message-util.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/shared/calendarspec.h`, `src/shared/exec-util.h`, `src/shared/exit-status.h`, `src/shared/fork-notify.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-json.h`

## src/socket-activate/socket-activate.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `add_epoll` (function, line 36) `static int add_epoll(int epoll_fd, int fd)`
  - `open_sockets` (function, line 51) `static int open_sockets(int *ret_epoll_fd)`
  - `STRV_FOREACH` (function, line 93) `STRV_FOREACH(address, arg_listen)`
  - `exec_process` (function, line 145) `static int exec_process(char * const *argv, int start_fd, size_t n_fds)`
  - `FOREACH_STRING` (function, line 153) `FOREACH_STRING(var, "TERM", "COLORTERM", "NO_COLOR", "PATH", "USER", "HOME")`
  - `STRV_FOREACH` (function, line 223) `STRV_FOREACH(s, arg_setenv)`
  - `fork_and_exec_process` (function, line 239) `static int fork_and_exec_process(char * const *argv, int fd)`
  - `do_accept` (function, line 267) `static int do_accept(char * const *argv, int fd)`
  - `sigchld_hdl` (function, line 288) `static void sigchld_hdl(int sig)`
  - `install_chld_handler` (function, line 308) `static int install_chld_handler(void)`
  - `help` (function, line 320) `static int help(void)`
  - `parse_argv` (function, line 351) `static int parse_argv(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 431) `STRV_FOREACH(s, names)
                                if (!fdname_is_valid(*s))`
  - `run` (function, line 483) `static int run(int argc, char **argv)`
  - `assert` (function, line 42) `assert(epoll_fd >= 0);`
  - `log_info` (function, line 62) `log_info("Received %i descriptors via the environment.", n);`
  - `log_close` (function, line 81) `log_close();`
  - `log_set_open_when_needed` (function, line 83) `log_set_open_when_needed(true);`
  - `log_settle_target` (function, line 84) `log_settle_target();`
  - `log_open` (function, line 104) `log_open();`
  - `getsockname_pretty` (function, line 131) `getsockname_pretty(fd, &name);`
  - `safe_close` (function, line 179) `safe_close(start_fd);`
  - `execvpe` (function, line 235) `execvpe(argv[0], argv, envp);`
  - `log_error_errno` (function, line 236) `return log_error_errno(errno, "Failed to execute '%s': %m", joined);`
  - `_exit` (function, line 261) `_exit(EXIT_FAILURE);`
  - `printf` (function, line 328) `printf("%s [OPTIONS...] COMMAND ...\n" "\n%sListen on sockets and launch child on connection.%s\n" "\nOptions:\n" " -h --help Show this help and exit\n" " --version Print version string and exit\n" " `
  - `version` (function, line 388) `case ARG_VERSION: return version();`
  - `log_warning` (function, line 437) `log_warning("File descriptor name \"%s\" is not valid.", esc);`
  - `strv_isempty` (function, line 442) `strv_isempty(names) ? STRV_MAKE("") : names, false);`
  - `assert_not_reached` (function, line 459) `default: assert_not_reached();`
  - `log_setup` (function, line 488) `log_setup();`
  - `_cleanup_` (function, line 514) `_unused_ _cleanup_(notify_on_cleanup) const char *notify = notify_start(NOTIFY_READY_MESSAGE, NOTIFY_STOPPING_MESSAGE);`
  - `DEFINE_MAIN_FUNCTION` (function, line 538) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/override/sys/wait.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/socket-netlink.h`, `src/systemd/sd-daemon.h`

## src/socket-proxy/socket-proxyd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 33)
  - `Connection` (struct, line 42)
  - `connection_free` (function, line 53) `static Connection* connection_free(Connection *c)`
  - `context_done` (function, line 78) `static void context_done(Context *context)`
  - `idle_time_cb` (function, line 89) `static int idle_time_cb(sd_event_source *s, uint64_t usec, void *userdata)`
  - `context_reset_timer` (function, line 106) `static void context_reset_timer(Context *context)`
  - `connection_release` (function, line 121) `static void connection_release(Connection *c)`
  - `connection_forward_done` (function, line 128) `static int connection_forward_done(SocketForward *sf, int error, void *userdata)`
  - `connection_complete` (function, line 138) `static int connection_complete(Connection *c)`
  - `connect_cb` (function, line 155) `static int connect_cb(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `connection_start` (function, line 186) `static int connection_start(Connection *c, struct sockaddr *sa, socklen_t salen)`
  - `resolve_handler` (function, line 216) `static int resolve_handler(sd_resolve_query *q, int ret, const struct addrinfo *ai, Connection *c)`
  - `resolve_remote` (function, line 237) `static int resolve_remote(Connection *c)`
  - `context_add_connection` (function, line 277) `static int context_add_connection(Context *context, int fd)`
  - `accept_cb` (function, line 326) `static int accept_cb(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `add_listen_socket` (function, line 344) `static int add_listen_socket(Context *context, int fd)`
  - `help` (function, line 383) `static int help(void)`
  - `parse_argv` (function, line 413) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 482) `static int run(int argc, char *argv[])`
  - `sd_event_source_unref` (function, line 60) `sd_event_source_unref(c->connect_event_source);`
  - `socket_forward_free` (function, line 62) `socket_forward_free(c->forward);`
  - `safe_close` (function, line 63) `safe_close(c->server_fd);`
  - `sd_resolve_query_unref` (function, line 66) `sd_resolve_query_unref(c->resolve_query);`
  - `mfree` (function, line 68) `return mfree(c);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 71) `DEFINE_TRIVIAL_CLEANUP_FUNC(Connection*, connection_free);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 73) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( connection_hash_ops, void, trivial_hash_func, trivial_compare_func, Connection, connection_free);`
  - `assert` (function, line 80) `assert(context);`
  - `set_free` (function, line 81) `set_free(context->listen);`
  - `sd_event_unref` (function, line 84) `sd_event_unref(context->event);`
  - `sd_resolve_unref` (function, line 86) `sd_resolve_unref(context->resolve);`
  - `log_warning` (function, line 95) `log_warning("Idle timer fired even though there are connections, ignoring");`
  - `log_warning_errno` (function, line 101) `log_warning_errno(r, "Error while stopping event loop, ignoring: %m");`
  - `TAKE_FD` (function, line 146) `TAKE_FD(c->server_fd), TAKE_FD(c->client_fd), connection_forward_done, c, &c->forward);`
  - `log_error_errno` (function, line 166) `log_error_errno(errno, "Failed to issue SO_ERROR: %m");`
  - `log_error` (function, line 222) `log_error("Failed to resolve host: %s", gai_strerror(ret));`
  - `log_debug` (function, line 269) `log_debug("Looking up address info for %s:%s", node, service);`
  - `_cleanup_` (function, line 303) `_cleanup_(connection_freep) Connection *c = new(Connection, 1);`
  - `TAKE_PTR` (function, line 322) `TAKE_PTR(c);`
  - `accept` (function, line 372) `* watching to accept(). */ r = sd_event_source_set_enabled(source, SD_EVENT_ONESHOT);`
  - `printf` (function, line 395) `printf("%1$s [HOST:PORT]\n" "%1$s [SOCKET]\n\n" "%2$sBidirectionally proxy local sockets to another (possibly remote) socket.%3$s\n\n" " -c --connections-max= Set the maximum number of connections to `
  - `version` (function, line 441) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 466) `default: assert_not_reached();`
  - `log_setup` (function, line 487) `log_setup();`
  - `sd_event_set_watchdog` (function, line 505) `sd_event_set_watchdog(context.event, true);`
  - `DEFINE_MAIN_FUNCTION` (function, line 529) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-resolve/resolve-private.h`, `src/shared/daemon-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/socket-forward.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-resolve.h`

## src/stdio-bridge/stdio-bridge.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 24) `static int help(void)`
  - `parse_argv` (function, line 39) `static int parse_argv(int argc, char *argv[])`
  - `bus_set_address` (function, line 110) `static int bus_set_address(
                sd_bus *bus,
                BusTransport transport,
...`
  - `run` (function, line 145) `static int run(int argc, char *argv[])`
  - `printf` (function, line 26) `printf("%s [OPTIONS...]\n\n" "Forward messages between a pipe or socket and a D-Bus bus.\n\n" " -h --help Show this help\n" " --version Show package version\n" " -p --bus-path=PATH Path to the bus add`
  - `assert` (function, line 60) `assert(argc >= 0);`
  - `version` (function, line 70) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 98) `default: assert_not_reached();`
  - `bus_set_address_user` (function, line 127) `case RUNTIME_SCOPE_USER: return bus_set_address_user(bus);`
  - `bus_set_address_system` (function, line 130) `case RUNTIME_SCOPE_SYSTEM: return bus_set_address_system(bus);`
  - `bus_set_address_machine` (function, line 137) `case BUS_TRANSPORT_MACHINE: return bus_set_address_machine(bus, runtime_scope, bus_path);`
  - `log_setup` (function, line 151) `log_setup();`
  - `log_full_errno` (function, line 168) `return log_full_errno(priority, SYNTHETIC_ERRNO(EINVAL), "More than one file descriptor was passed.");`
  - `assert_cc` (function, line 223) `assert_cc(sizeof(usec_t) == sizeof(uint64_t));`
  - `DEFINE_MAIN_FUNCTION` (function, line 293) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/bus-util.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`

## src/storagetm/storagetm.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NvmeSubsystem` (struct, line 160)
  - `NvmePort` (struct, line 475)
  - `Context` (struct, line 778)
  - `portnr` (type_alias, line 474) `typedef struct NvmePort { uint16_t portnr;`
  - `help` (function, line 47) `static int help(void)`
  - `parse_argv` (function, line 71) `static int parse_argv(int argc, char *argv[])`
  - `nvme_subsystem_free` (function, line 168) `static NvmeSubsystem* nvme_subsystem_free(NvmeSubsystem *s)`
  - `nvme_subsystem_unlink` (function, line 181) `static int nvme_subsystem_unlink(NvmeSubsystem *s)`
  - `FOREACH_ARRAY` (function, line 200) `FOREACH_ARRAY(ee, de->entries, de->n_entries)`
  - `nvme_subsystem_destroy` (function, line 232) `static NvmeSubsystem *nvme_subsystem_destroy(NvmeSubsystem *s)`
  - `nvme_subsystem_write_metadata` (function, line 243) `static int nvme_subsystem_write_metadata(int subsystem_fd, sd_device *device)`
  - `nvme_namespace_write_metadata` (function, line 324) `static int nvme_namespace_write_metadata(int namespace_fd, sd_device *device, const char *node)`
  - `nvme_subsystem_add` (function, line 373) `static int nvme_subsystem_add(const char *node, int consumed_fd, sd_device *device, NvmeSubsystem...`
  - `nvme_port_free` (function, line 483) `static NvmePort *nvme_port_free(NvmePort *p)`
  - `nvme_port_unlink` (function, line 493) `static int nvme_port_unlink(NvmePort *p)`
  - `FOREACH_ARRAY` (function, line 511) `else
                                FOREACH_ARRAY(ee, de->entries, de->n_entries)`
  - `nvme_port_destroy` (function, line 541) `static NvmePort *nvme_port_destroy(NvmePort *p)`
  - `nvme_port_add_portnr` (function, line 552) `static int nvme_port_add_portnr(
                int ports_fd,
                uint16_t portnr,
 ...`
  - `calculate_start_port` (function, line 598) `static uint16_t calculate_start_port(const char *name, int ip_family)`
  - `calculate_next_port` (function, line 616) `static uint16_t calculate_next_port(int ip_family)`
  - `nvme_port_add` (function, line 627) `static int nvme_port_add(const char *name, int ip_family, NvmePort **ret)`
  - `nvme_port_link_subsystem` (function, line 671) `static int nvme_port_link_subsystem(NvmePort *port, NvmeSubsystem *subsys)`
  - `nvme_port_unlink_subsystem` (function, line 690) `static int nvme_port_unlink_subsystem(NvmePort *port, NvmeSubsystem *subsys)`
  - `nvme_subsystem_report` (function, line 705) `static int nvme_subsystem_report(NvmeSubsystem *subsystem, NvmePort *ipv4, NvmePort *ipv6)`
  - `FOREACH_ARRAY` (function, line 719) `FOREACH_ARRAY(a, addresses, n_addresses)`
  - `plymouth_notify_port` (function, line 735) `static int plymouth_notify_port(NvmePort *port, struct local_address *a)`
  - `nvme_port_report` (function, line 747) `static int nvme_port_report(NvmePort *port, bool *plymouth_done)`
  - `device_hash_func` (function, line 784) `static void device_hash_func(const struct stat *q, struct siphash *state)`
  - `device_compare_func` (function, line 798) `static int device_compare_func(const struct stat *a, const struct stat *b)`
  - `context_done` (function, line 831) `static void context_done(Context *c)`
  - `device_track_back` (function, line 840) `static void device_track_back(sd_device *d, sd_device **ret)`
  - `device_is_same` (function, line 862) `static int device_is_same(sd_device *a, sd_device *b)`
  - `device_is_allowed` (function, line 880) `static bool device_is_allowed(sd_device *d)`
  - `device_added` (function, line 924) `static int device_added(Context *c, sd_device *device)`
  - `device_removed` (function, line 1001) `static int device_removed(Context *c, sd_device *device)`
  - `device_monitor_handler` (function, line 1034) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `on_display_refresh` (function, line 1045) `static int on_display_refresh(sd_event_source *s, uint64_t usec, void *userdata)`
  - `on_address_change` (function, line 1072) `static int on_address_change(sd_netlink *rtnl, sd_netlink_message *mm, void *userdata)`
  - `run` (function, line 1103) `static int run(int argc, char* argv[])`
  - `STRV_FOREACH` (function, line 1131) `STRV_FOREACH(i, arg_devices)`
  - `HASHMAP_FOREACH` (function, line 1169) `HASHMAP_FOREACH(i, context.subsystems)`
  - `FOREACH_DEVICE` (function, line 1218) `FOREACH_DEVICE(enumerator, device)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 44) `STATIC_DESTRUCTOR_REGISTER(arg_devices, strv_freep);`
  - `printf` (function, line 55) `printf("%s [OPTIONS...] [DEVICE...]\n" "\n%sExpose a block device or regular file as NVMe-TCP volume.%s\n\n" " -h --help Show this help\n" " --version Show package version\n" " --nqn=STRING Select NQN`
  - `assert` (function, line 90) `assert(argc >= 0);`
  - `version` (function, line 100) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 126) `default: assert_not_reached();`
  - `free` (function, line 172) `free(s->name);`
  - `safe_close` (function, line 174) `safe_close(s->nvme_all_subsystems_fd);`
  - `mfree` (function, line 178) `return mfree(s);`
  - `log_info` (function, line 226) `log_info("NVME subsystem '%s' removed.", s->name);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 241) `DEFINE_TRIVIAL_CLEANUP_FUNC(NvmeSubsystem*, nvme_subsystem_destroy);`
  - `strcpy` (function, line 361) `strcpy(mempcpy(j, &mid, sizeof(mid)), strempty(serial));`
  - `siphash24_init` (function, line 607) `siphash24_init(&state, SD_ID128_MAKE(d1,0b,67,b5,e2,b7,4a,91,8d,6b,27,b6,35,c1,9f,d9).bytes);`
  - `siphash24_compress_string` (function, line 608) `siphash24_compress_string(name, &state);`
  - `siphash24_compress_typesafe` (function, line 609) `siphash24_compress_typesafe(ip_family, &state);`
  - `SET_FLAG` (function, line 612) `SET_FLAG(nr, 1, ip_family == AF_INET6);`
  - `log_debug_errno` (function, line 651) `log_debug_errno(port_fd, "NVME port %" PRIu16 " exists already, randomizing port.", portnr);`
  - `_cleanup_` (function, line 656) `_cleanup_(nvme_port_destroyp) NvmePort *p = new(NvmePort, 1);`
  - `log_notice` (function, line 714) `log_notice("NVMe-TCP: %s %s%s%s (%s)", glyph(GLYPH_ARROW_RIGHT), emoji_enabled() ? glyph(GLYPH_COMPUTER_DISK) : "", emoji_enabled() ? " " : "", subsystem->name, subsystem->device);`
  - `plymouth_send_msg` (function, line 744) `return plymouth_send_msg(m, /* pause_spinner= */ true);`
  - `inode_hash_func` (function, line 795) `return inode_hash_func(q, state);`
  - `inode_compare_func` (function, line 820) `return inode_compare_func(a, b);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 823) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( nvme_subsystem_hash_ops, struct stat, device_hash_func, device_compare_func, NvmeSubsystem, nvme_subsystem_destroy);`
  - `log_warning_errno` (function, line 897) `log_warning_errno(r, "Failed to get backing device of the root file system: %m");`
  - `log_device_debug` (function, line 935) `log_device_debug(device, "new block device '%s'", sysname);`
  - `log_debug` (function, line 960) `log_debug("Device '%s' already seen.", devname);`
  - `log_device_warning_errno` (function, line 971) `log_device_warning_errno(device, fd, "Failed to open newly acquired device '%s', ignoring device: %m", devname);`
  - `TAKE_PTR` (function, line 997) `TAKE_PTR(s);`
  - `sd_netlink_get_event` (function, line 1088) `sd_netlink_get_event(rtnl), /* ret= */ NULL, CLOCK_MONOTONIC, 750 * USEC_PER_MSEC, 0, on_display_refresh, c);`
  - `log_setup` (function, line 1109) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 1258) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/mountpoint-util.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/recurse-dir.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/blockdev-list.h`, `src/shared/blockdev-util.h`, `src/shared/daemon-util.h`, `src/shared/local-addresses.h`, `src/shared/main-func.h`, `src/shared/plymouth-util.h`, `src/shared/pretty-print.h`, `src/shared/udev-util.h`, `src/systemd/sd-event.h`, `src/systemd/sd-netlink.h`

## src/sulogin-shell/sulogin-shell.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `target_is_inactive` (function, line 25) `static int target_is_inactive(sd_bus *bus, const char *target)`
  - `start_target` (function, line 47) `static int start_target(sd_bus *bus, const char *target)`
  - `fork_wait` (function, line 68) `static int fork_wait(const char* const cmdline[])`
  - `print_mode` (function, line 85) `static void print_mode(const char* mode)`
  - `run` (function, line 91) `static int run(int argc, char *argv[])`
  - `streq_ptr` (function, line 44) `return streq_ptr(state, "inactive");`
  - `log_info` (function, line 51) `log_info("Starting %s", target);`
  - `execv` (function, line 78) `execv(cmdline[0], (char**) cmdline);`
  - `log_error_errno` (function, line 79) `log_error_errno(errno, "Failed to execute %s: %m", cmdline[0]);`
  - `_exit` (function, line 80) `_exit(EXIT_FAILURE);`
  - `pidref_wait_for_terminate_and_check` (function, line 82) `return pidref_wait_for_terminate_and_check(cmdline[0], &pidref, WAIT_LOG_ABNORMAL);`
  - `printf` (function, line 87) `printf("You are in %s mode. After logging in, type \"journalctl -xb\" to view\n" "system logs, \"systemctl reboot\" to reboot, or \"exit\"\n" "to continue bootup.\n", mode);`
  - `fflush` (function, line 89) `fflush(stdout);`
  - `log_setup` (function, line 100) `log_setup();`
  - `log_warning_errno` (function, line 128) `log_warning_errno(r, "Failed to get D-Bus connection: %m");`
  - `log_warning` (function, line 143) `log_warning("%s is not inactive. Please review the %s setting.", target, target);`
  - `DEFINE_MAIN_FUNCTION` (function, line 156) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/main-func.h`, `src/systemd/sd-bus.h`

## src/sysctl/sysctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Option` (struct, line 32)
  - `option_free` (function, line 37) `static Option* option_free(Option *o)`
  - `test_prefix` (function, line 53) `static bool test_prefix(const char *p)`
  - `option_new` (function, line 60) `static Option* option_new(
                const char *key,
                const char *value,
  ...`
  - `sysctl_write_or_warn` (function, line 87) `static int sysctl_write_or_warn(const char *key, const char *value, bool ignore_failure, bool ign...`
  - `apply_glob_option_with_prefix` (function, line 110) `static int apply_glob_option_with_prefix(OrderedHashmap *sysctl_options, Option *option, const ch...`
  - `STRV_FOREACH` (function, line 164) `STRV_FOREACH(s, paths)`
  - `apply_glob_option` (function, line 181) `static int apply_glob_option(OrderedHashmap *sysctl_options, Option *option)`
  - `apply_all` (function, line 192) `static int apply_all(OrderedHashmap *sysctl_options)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 196) `ORDERED_HASHMAP_FOREACH(option, sysctl_options)`
  - `parse_line` (function, line 215) `static int parse_line(const char *fname, unsigned line, const char *buffer, bool *invalid_config,...`
  - `parse_file` (function, line 279) `static int parse_file(OrderedHashmap **sysctl_options, const char *path, bool ignore_enoent)`
  - `read_credential_lines` (function, line 290) `static int read_credential_lines(OrderedHashmap **sysctl_options)`
  - `cat_config` (function, line 308) `static int cat_config(char **files)`
  - `help` (function, line 314) `static int help(void)`
  - `parse_argv` (function, line 344) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 438) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 453) `STRV_FOREACH(arg, strv_skip(argv, optind))`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 29) `STATIC_DESTRUCTOR_REGISTER(arg_prefixes, strv_freep);`
  - `free` (function, line 41) `free(o->key);`
  - `mfree` (function, line 44) `return mfree(o);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 47) `DEFINE_TRIVIAL_CLEANUP_FUNC(Option*, option_free);`
  - `path_startswith_strv` (function, line 57) `return path_startswith_strv(p, arg_prefixes);`
  - `assert` (function, line 67) `assert(key);`
  - `TAKE_PTR` (function, line 84) `return TAKE_PTR(o);`
  - `log_error_errno` (function, line 104) `else return log_error_errno(r, "Couldn't write '%s' to '%s': %m", value, key);`
  - `log_debug` (function, line 127) `log_debug("The glob '%s' does not match prefix '%s'.", option->key, prefix);`
  - `log_debug_errno` (function, line 158) `log_debug_errno(r, "Failed to resolve glob '%s', ignoring: %m", option->key);`
  - `RET_GATHER` (function, line 172) `RET_GATHER(r, sysctl_write_or_warn(key, option->value, /* ignore_failure= */ option->ignore_failure, /* ignore_enoent= */ !arg_strict));`
  - `log_syntax` (function, line 241) `else return log_syntax(NULL, LOG_WARNING, fname, line, SYNTHETIC_ERRNO(EINVAL), "Line is not an assignment, ignoring: %s", buffer);`
  - `_cleanup_` (function, line 267) `_cleanup_(option_freep) Option *option = option_new(key, value, ignore_failure);`
  - `conf_file_read` (function, line 281) `return conf_file_read( /* root= */ NULL, (const char**) CONF_PATHS_STRV("sysctl.d"), path, parse_line, sysctl_options, ignore_enoent, /* invalid_config= */ NULL);`
  - `pager_open` (function, line 310) `pager_open(arg_pager_flags);`
  - `cat_files` (function, line 311) `return cat_files(NULL, files, arg_cat_flags);`
  - `printf` (function, line 322) `printf("%1$s [OPTIONS...] [CONFIGURATION FILE...]\n" "\n%2$sApplies kernel sysctl settings.%4$s\n" "\n%3$sCommands:%4$s\n" " --cat-config Show configuration files\n" " --tldr Show non-comment parts of`
  - `version` (function, line 380) `case ARG_VERSION: return version();`
  - `sysctl_normalize` (function, line 400) `sysctl_normalize(optarg);`
  - `assert_not_reached` (function, line 427) `default: assert_not_reached();`
  - `log_setup` (function, line 446) `log_setup();`
  - `umask` (function, line 448) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 480) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/glob-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/creds-util.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/pretty-print.h`

## src/sysext/sysext.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MethodUnmergeParameters` (struct, line 641)
  - `OverlayFSPaths` (struct, line 936)
  - `MethodMergeParameters` (struct, line 2507)
  - `MutableMode` (enum, line 68)
  - `parse_mutable_mode` (function, line 181) `static int parse_mutable_mode(const char *p)`
  - `parse_config_file` (function, line 187) `static int parse_config_file(ImageClass image_class)`
  - `is_our_mount_point` (function, line 231) `static int is_our_mount_point(
                ImageClass image_class,
                const char...`
  - `need_reload` (function, line 289) `static int need_reload(
                ImageClass image_class,
                char **hierarchie...`
  - `STRV_FOREACH` (function, line 300) `STRV_FOREACH(p, hierarchies)`
  - `STRV_FOREACH` (function, line 332) `STRV_FOREACH(extension, mounted_extensions)`
  - `move_submounts` (function, line 362) `static int move_submounts(const char *src, const char *dst)`
  - `FOREACH_ARRAY` (function, line 376) `FOREACH_ARRAY(m, submounts, n_submounts)`
  - `daemon_reload` (function, line 414) `static int daemon_reload(void)`
  - `unmerge_hierarchy` (function, line 425) `static int unmerge_hierarchy(ImageClass image_class, const char *p, const char *submounts_path)`
  - `unmerge_subprocess` (function, line 501) `static int unmerge_subprocess(
                ImageClass image_class,
                char **hie...`
  - `STRV_FOREACH` (function, line 522) `STRV_FOREACH(h, hierarchies)`
  - `unmerge` (function, line 558) `static int unmerge(
                ImageClass image_class,
                char **hierarchies,
 ...`
  - `verb_unmerge` (function, line 599) `static int verb_unmerge(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_image_class_parameter` (function, line 613) `static int parse_image_class_parameter(sd_varlink *link, const char *value, ImageClass *image_cla...`
  - `vl_method_unmerge` (function, line 645) `static int vl_method_unmerge(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `verb_status` (function, line 692) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 702) `STRV_FOREACH(p, arg_hierarchies)`
  - `append_overlayfs_path_option` (function, line 772) `static int append_overlayfs_path_option(
                char **options,
                const ch...`
  - `mount_overlayfs` (function, line 797) `static int mount_overlayfs(
                ImageClass image_class,
                int noexec,
 ...`
  - `STRV_FOREACH` (function, line 818) `STRV_FOREACH(l, layers)`
  - `hierarchy_as_single_path_component` (function, line 857) `static char *hierarchy_as_single_path_component(const char *hierarchy)`
  - `paths_on_same_fs` (function, line 879) `static int paths_on_same_fs(const char *path1, const char *path2)`
  - `work_dir_for_hierarchy` (function, line 894) `static int work_dir_for_hierarchy(
                const char *hierarchy,
                const c...`
  - `overlayfs_paths_free` (function, line 949) `static OverlayFSPaths *overlayfs_paths_free(OverlayFSPaths *op)`
  - `resolve_hierarchy` (function, line 965) `static int resolve_hierarchy(const char *hierarchy, char **ret_resolved_hierarchy)`
  - `mutable_directory_mode_matches_hierarchy` (function, line 980) `static int mutable_directory_mode_matches_hierarchy(
                const char *root_or_null,
  ...`
  - `resolve_mutable_directory` (function, line 1008) `static int resolve_mutable_directory(
                const char *hierarchy,
                mode...`
  - `overlayfs_paths_new` (function, line 1081) `static int overlayfs_paths_new(const char *hierarchy, const char *workspace_path, OverlayFSPaths ...`
  - `determine_used_extensions` (function, line 1127) `static int determine_used_extensions(const char *hierarchy, char **paths, char ***ret_used_paths,...`
  - `STRV_FOREACH` (function, line 1137) `STRV_FOREACH(p, paths)`
  - `maybe_import_mutable_directory` (function, line 1166) `static int maybe_import_mutable_directory(OverlayFSPaths *op)`
  - `maybe_import_ignored_mutable_directory` (function, line 1190) `static int maybe_import_ignored_mutable_directory(OverlayFSPaths *op)`
  - `determine_top_lower_dirs` (function, line 1231) `static int determine_top_lower_dirs(OverlayFSPaths *op, const char *meta_path)`
  - `determine_middle_lower_dirs` (function, line 1253) `static int determine_middle_lower_dirs(OverlayFSPaths *op, char **paths)`
  - `hierarchy_as_lower_dir` (function, line 1263) `static int hierarchy_as_lower_dir(OverlayFSPaths *op)`
  - `determine_bottom_lower_dirs` (function, line 1309) `static int determine_bottom_lower_dirs(OverlayFSPaths *op, dev_t *ret_backing_devnum)`
  - `determine_lower_dirs` (function, line 1331) `static int determine_lower_dirs(
                OverlayFSPaths *op,
                char **paths...`
  - `determine_upper_dir` (function, line 1358) `static int determine_upper_dir(OverlayFSPaths *op)`
  - `determine_work_dir` (function, line 1389) `static int determine_work_dir(OverlayFSPaths *op)`
  - `mount_overlayfs_with_op` (function, line 1410) `static int mount_overlayfs_with_op(
                OverlayFSPaths *op,
                ImageClas...`
  - `write_extensions_file` (function, line 1473) `static int write_extensions_file(ImageClass image_class, char **extensions, const char *meta_path...`
  - `write_origin_file` (function, line 1506) `static int write_origin_file(ImageClass image_class, const char *origin_content, const char *meta...`
  - `write_dev_file` (function, line 1530) `static int write_dev_file(ImageClass image_class, const char *meta_path, const char *overlay_path...`
  - `write_backing_file` (function, line 1563) `static int write_backing_file(ImageClass image_class, const char *meta_path, const char *overlay_...`
  - `write_work_dir_file` (function, line 1592) `static int write_work_dir_file(ImageClass image_class, const char *meta_path, const char *work_di...`
  - `store_info_in_meta` (function, line 1631) `static int store_info_in_meta(
                ImageClass image_class,
                char **ext...`
  - `make_mounts_read_only` (function, line 1690) `static int make_mounts_read_only(ImageClass image_class, const char *overlay_path, bool mutable)`
  - `merge_hierarchy` (function, line 1723) `static int merge_hierarchy(
                ImageClass image_class,
                const char *h...`
  - `strverscmp_improvedp` (function, line 1786) `static int strverscmp_improvedp(char *const* a, char *const* b)`
  - `pick_image_policy` (function, line 1791) `static const ImagePolicy *pick_image_policy(const Image *img)`
  - `prepend` (function, line 1804) `* to prepend (or cut away) arg_root.) */

        if (in_initrd() && !arg_root)`
  - `merge_subprocess` (function, line 1823) `static int merge_subprocess(
                ImageClass image_class,
                char **hiera...`
  - `HASHMAP_FOREACH` (function, line 1887) `HASHMAP_FOREACH(img, images)`
  - `STRV_FOREACH` (function, line 2132) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2262) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2288) `STRV_FOREACH(h, hierarchies)`
  - `STRV_FOREACH` (function, line 2330) `STRV_FOREACH(h, hierarchies)`
  - `merge` (function, line 2361) `static int merge(ImageClass image_class,
                 char **hierarchies,
                 bo...`
  - `image_discover_and_read_metadata` (function, line 2419) `static int image_discover_and_read_metadata(ImageClass image_class, Hashmap **ret_images)`
  - `HASHMAP_FOREACH` (function, line 2430) `HASHMAP_FOREACH(img, images)`
  - `look_for_merged_hierarchies` (function, line 2442) `static int look_for_merged_hierarchies(
                ImageClass image_class,
                c...`
  - `STRV_FOREACH` (function, line 2453) `STRV_FOREACH(p, hierarchies)`
  - `verb_merge` (function, line 2476) `static int verb_merge(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_merge_parameters` (function, line 2514) `static int parse_merge_parameters(sd_varlink *link, sd_json_variant *parameters, MethodMergeParam...`
  - `vl_method_merge` (function, line 2533) `static int vl_method_merge(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags...`
  - `refresh` (function, line 2596) `static int refresh(
                ImageClass image_class,
                char **hierarchies,
 ...`
  - `verb_refresh` (function, line 2639) `static int verb_refresh(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `vl_method_refresh` (function, line 2656) `static int vl_method_refresh(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_fla...`
  - `verb_list` (function, line 2705) `static int verb_list(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `HASHMAP_FOREACH` (function, line 2724) `HASHMAP_FOREACH(img, images)`
  - `vl_method_list` (function, line 2740) `static int vl_method_list(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_...`
  - `HASHMAP_FOREACH` (function, line 2783) `HASHMAP_FOREACH(img, images)`
  - `help` (function, line 2796) `static int help(void)`
  - `verb_help` (function, line 2841) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 2845) `static int parse_argv(int argc, char *argv[])`
  - `parse_env` (function, line 2976) `static int parse_env(void)`
  - `sysext_main` (function, line 3006) `static int sysext_main(int argc, char *argv[])`
  - `run` (function, line 3021) `static int run(int argc, char *argv[])`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (function, line 87) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(mutable_mode, MutableMode, MUTABLE_YES);`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 125) `STATIC_DESTRUCTOR_REGISTER(arg_hierarchies, strv_freep);`
  - `mutable_mode_from_string` (function, line 183) `return mutable_mode_from_string(p);`
  - `DEFINE_CONFIG_PARSE_ENUM` (function, line 185) `static DEFINE_CONFIG_PARSE_ENUM(config_parse_mutable_mode, mutable_mode, MutableMode);`
  - `assert` (function, line 240) `assert(p);`
  - `log_debug_errno` (function, line 245) `log_debug_errno(r, "Hierarchy '%s' doesn't exist.", p);`
  - `log_debug` (function, line 251) `log_debug("Hierarchy '%s' is not a mount point, skipping.", p);`
  - `log_warning_errno` (function, line 311) `log_warning_errno(r, "Failed to resolve path to hierarchy '%s%s': %m, ignoring.", strempty(arg_root), *p);`
  - `CLEANUP_ARRAY` (function, line 370) `CLEANUP_ARRAY(submounts, n_submounts, sub_mount_array_free);`
  - `assert_se` (function, line 381) `assert_se(suffix = path_startswith(m->path, src));`
  - `bus_service_manager_reload` (function, line 422) `return bus_service_manager_reload(bus);`
  - `log_info` (function, line 494) `log_info("Unmerged '%s'.", p);`
  - `RET_GATHER` (function, line 536) `RET_GATHER(ret, log_error_errno(r, "Failed to resolve path to hierarchy '%s%s': %m", strempty(arg_root), *h));`
  - `_exit` (function, line 587) `_exit(r < 0 ? EXIT_FAILURE : EXIT_SUCCESS);`
  - `strv_free_and_replace` (function, line 633) `strv_free_and_replace(*hierarchies, h);`
  - `sd_varlink_reply` (function, line 689) `return sd_varlink_reply(link, NULL);`
  - `table_set_ersatz_string` (function, line 700) `table_set_ersatz_string(t, TABLE_ERSATZ_DASH);`
  - `log_error_errno` (function, line 714) `log_error_errno(r, "Failed to resolve path to hierarchy '%s%s': %m", strempty(arg_root), *p);`
  - `log_oom` (function, line 793) `return log_oom();`
  - `delete_trailing_chars` (function, line 875) `delete_trailing_chars(dir_name, "/");`
  - `string_replace_char` (function, line 876) `string_replace_char(dir_name, '/', '.');`
  - `TAKE_PTR` (function, line 877) `return TAKE_PTR(dir_name);`
  - `free` (function, line 926) `free(f);`
  - `strv_free` (function, line 960) `strv_free(op->lower_dirs);`
  - `mfree` (function, line 961) `return mfree(op);`
  - `mac_selinux_init` (function, line 1745) `mac_selinux_init();`
  - `strverscmp_improved` (function, line 1789) `return strverscmp_improved(*a, *b);`
  - `FLAGS_SET` (function, line 1953) `FLAGS_SET(flags, DISSECT_IMAGE_NO_PARTITION_TABLE) ? 0 : LO_FLAGS_PARTSCAN, LOCK_SH, &d);`
  - `assert_not_reached` (function, line 2017) `default: assert_not_reached();`
  - `image_extension_release` (function, line 2037) `image_extension_release(img, image_class), image_class);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 2100) `SD_JSON_BUILD_PAIR_STRING("path", path_without_root), SD_JSON_BUILD_PAIR_CONDITION(!!verity_hash, "verityHash", SD_JSON_BUILD_VARIANT(verity_hash)), SD_JSON_BUILD_PAIR_CONDITION(!verity_hash, "onMount`
  - `typesafe_qsort` (function, line 2130) `typesafe_qsort(extensions, n_extensions, strverscmp_improvedp);`
  - `SD_JSON_BUILD_PAIR_OBJECT` (function, line 2191) `SD_JSON_BUILD_PAIR_OBJECT("mutable", SD_JSON_BUILD_PAIR_STRING("mode", mutable_mode_to_string(arg_mutable)), SD_JSON_BUILD_PAIR_CONDITION(!!mutable_dir_entries, "mutableDirs", SD_JSON_BUILD_VARIANT(mu`
  - `sd_varlink_dispatch` (function, line 2530) `return sd_varlink_dispatch(link, parameters, dispatch_table, p);`
  - `table_print_with_pager` (function, line 2737) `return table_print_with_pager(t, arg_json_format_flags, arg_pager_flags, arg_legend);`
  - `printf` (function, line 2804) `printf("%1$s [OPTIONS...] COMMAND\n" "\n%5$s%7$s%6$s\n" "\n%3$sCommands:%4$s\n" " status Show current merge status (default)\n" " merge Merge extensions into relevant hierarchies\n" " unmerge Unmerge `
  - `version` (function, line 2888) `case ARG_VERSION: return version();`
  - `DUMP_STRING_TABLE` (function, line 2950) `return DUMP_STRING_TABLE(mutable_mode, MutableMode, _MUTABLE_MAX);`
  - `dispatch_verb` (function, line 3018) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 3024) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 3083) `DEFINE_MAIN_FUNCTION(run);`
  - `MUTABLE_EXTENSIONS_BASE_DIR` (macro, line 119) `#define MUTABLE_EXTENSIONS_BASE_DIR`
  - `MUTABLE_EXTENSIONS_MOUNT_OPTIONS` (macro, line 124) `#define MUTABLE_EXTENSIONS_MOUNT_OPTIONS`
- Depends on: `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/runtime-scope.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/loop.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/blkid-util.h`, `src/shared/blockdev-util.h`, `src/shared/bus-polkit.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/conf-parser.h`, `src/shared/cryptsetup-util.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/extension-util.h`, `src/shared/format-table.h`, `src/shared/image-policy.h`, `src/shared/label-util.h`, `src/shared/libmount-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/varlink-io.systemd.sysext.h`, `src/shared/verbs.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`

## src/system-update-generator/system-update-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `generate_symlink` (function, line 22) `static int generate_symlink(void)`
  - `FOREACH_STRING` (function, line 25) `FOREACH_STRING(p, "/system-update", "/etc/system-update")`
  - `parse_proc_cmdline_item` (function, line 48) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `run` (function, line 64) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `assert` (function, line 50) `assert(key);`
  - `assert_se` (function, line 67) `assert_se(arg_dest = dest_early);`
  - `log_debug` (function, line 71) `log_debug("Skipping generator, running in the initrd.");`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 86) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fs-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/shared/generator.h`, `src/shared/unit-file.h`

## src/sysusers/sysusers.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Item` (struct, line 70)
  - `Context` (struct, line 115)
  - `ItemType` (enum, line 48)
  - `type` (type_alias, line 69) `typedef struct Item { ItemType type;`
  - `audit_fd` (type_alias, line 114) `typedef struct Context { int audit_fd;`
  - `item_type_to_string` (function, line 54) `static const char* item_type_to_string(ItemType t)`
  - `context_done` (function, line 134) `static void context_done(Context *c)`
  - `maybe_emit_login_defs_warning` (function, line 154) `static void maybe_emit_login_defs_warning(Context *c)`
  - `log_audit_accounts` (function, line 176) `static void log_audit_accounts(Context *c, ItemType what)`
  - `load_user_database` (function, line 218) `static int load_user_database(Context *c)`
  - `load_group_database` (function, line 261) `static int load_group_database(Context *c)`
  - `make_backup` (function, line 303) `static int make_backup(const char *target, const char *x)`
  - `putgrent_with_members` (function, line 359) `static int putgrent_with_members(
                Context *c,
                const struct group ...`
  - `STRV_FOREACH` (function, line 380) `STRV_FOREACH(i, a)`
  - `putsgent_with_members` (function, line 409) `static int putsgent_with_members(
                Context *c,
                const struct sgrp *...`
  - `STRV_FOREACH` (function, line 428) `STRV_FOREACH(i, a)`
  - `pick_shell` (function, line 456) `static const char* pick_shell(const Item *i)`
  - `write_temporary_passwd` (function, line 468) `static int write_temporary_passwd(
                Context *c,
                const char *passwd...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 537) `ORDERED_HASHMAP_FOREACH(i, c->todo_uids)`
  - `write_temporary_shadow` (function, line 598) `static int write_temporary_shadow(
                Context *c,
                const char *shadow...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 667) `ORDERED_HASHMAP_FOREACH(i, c->todo_uids)`
  - `write_temporary_group` (function, line 733) `static int write_temporary_group(
                Context *c,
                const char *group_p...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 806) `ORDERED_HASHMAP_FOREACH(i, c->todo_gids)`
  - `write_temporary_gshadow` (function, line 850) `static int write_temporary_gshadow(
                Context *c,
                const char * gsha...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 911) `ORDERED_HASHMAP_FOREACH(i, c->todo_gids)`
  - `write_files` (function, line 942) `static int write_files(Context *c)`
  - `uid_is_ok` (function, line 1045) `static int uid_is_ok(
                Context *c,
                uid_t uid,
                cons...`
  - `root_stat` (function, line 1103) `static int root_stat(const char *p, struct stat *ret_st)`
  - `read_id_from_file` (function, line 1107) `static int read_id_from_file(Item *i, uid_t *ret_uid, gid_t *ret_gid)`
  - `add_user` (function, line 1165) `static int add_user(Context *c, Item *i)`
  - `gid_is_ok` (function, line 1281) `static int gid_is_ok(
                Context *c,
                gid_t gid,
                cons...`
  - `get_gid_by_name` (function, line 1332) `static int get_gid_by_name(
                Context *c,
                const char *name,
       ...`
  - `add_group` (function, line 1366) `static int add_group(Context *c, Item *i)`
  - `process_item` (function, line 1471) `static int process_item(Context *c, Item *i)`
  - `item_free` (function, line 1523) `static Item* item_free(Item *i)`
  - `item_new` (function, line 1541) `static Item* item_new(ItemType type, const char *name, const char *filename, unsigned line)`
  - `add_implicit` (function, line 1561) `static int add_implicit(Context *c)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 1569) `ORDERED_HASHMAP_FOREACH_KEY(l, g, c->members)`
  - `STRV_FOREACH` (function, line 1570) `STRV_FOREACH(m, l)
                        if (!ordered_hashmap_contains(c->users, *m))`
  - `item_equivalent` (function, line 1607) `static int item_equivalent(Item *a, Item *b)`
  - `parse_line` (function, line 1713) `static int parse_line(
                const char *fname,
                unsigned line,
        ...`
  - `read_config_file` (function, line 2024) `static int read_config_file(Context *c, const char *fn, bool ignore_enoent)`
  - `cat_config` (function, line 2035) `static int cat_config(void)`
  - `help` (function, line 2048) `static int help(void)`
  - `parse_argv` (function, line 2081) `static int parse_argv(int argc, char *argv[])`
  - `parse_arguments` (function, line 2201) `static int parse_arguments(Context *c, char **args)`
  - `STRV_FOREACH` (function, line 2207) `STRV_FOREACH(arg, args)`
  - `read_config_files` (function, line 2222) `static int read_config_files(Context *c, char **args)`
  - `STRV_FOREACH` (function, line 2233) `STRV_FOREACH(f, files)
                if (p && path_equal(*f, p))`
  - `read_credential_lines` (function, line 2250) `static int read_credential_lines(Context *c)`
  - `run` (function, line 2271) `static int run(int argc, char *argv[])`
  - `assert_not_reached` (function, line 65) `default: assert_not_reached();`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 110) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `assert` (function, line 136) `assert(c);`
  - `ordered_hashmap_free` (function, line 139) `ordered_hashmap_free(c->groups);`
  - `hashmap_free` (function, line 145) `hashmap_free(c->database_by_uid);`
  - `set_free` (function, line 150) `set_free(c->names);`
  - `uid_range_free` (function, line 152) `uid_range_free(c->uid_range);`
  - `log_warning_errno` (function, line 347) `log_warning_errno(errno, "Failed to fix access and modification time of %s: %m", backup);`
  - `strv_sort_uniq` (function, line 394) `strv_sort_uniq(l);`
  - `putgrent_sane` (function, line 404) `return putgrent_sane(gr, group);`
  - `putsgent_sane` (function, line 452) `return putsgent_sane(sg, gshadow);`
  - `log_info` (function, line 487) `log_info("Would write /etc/passwd%s", glyph(GLYPH_ELLIPSIS));`
  - `ordered_hashmap_remove` (function, line 645) `ordered_hashmap_remove(c->todo_uids, UID_TO_PTR(i->uid));`
  - `_cleanup_` (function, line 688) `_cleanup_(erase_and_freep) char* plaintext_password = TAKE_PTR(creds_password);`
  - `chase_and_stat` (function, line 1105) `return chase_and_stat(p, arg_root, CHASE_PREFIX_ROOT, /* ret_path= */ NULL, ret_st);`
  - `log_debug` (function, line 1176) `log_debug("User %s already exists.", i->name);`
  - `free` (function, line 1527) `free(i->name);`
  - `mfree` (function, line 1536) `return mfree(i);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 1538) `DEFINE_TRIVIAL_CLEANUP_FUNC(Item*, item_free);`
  - `TAKE_PTR` (function, line 1558) `return TAKE_PTR(new);`
  - `log_syntax` (function, line 1615) `log_syntax(NULL, LOG_DEBUG, a->filename, a->line, 0, "Item not equivalent because types differ");`
  - `equal` (function, line 1675) `* If the paths are equal (after normalization), it's obviously the same file. * If both paths specify a nologin shell, treat them as the same (e.g. /bin/true and /bin/false). * Otherwise, try to resol`
  - `log_full_errno` (function, line 1689) `log_full_errno(ERRNO_IS_RESOURCE(r) ? LOG_ERR : LOG_DEBUG, r, "Failed to look up path '%s%s%s': %m", strempty(arg_root), arg_root ? "/" : "", a_shell);`
  - `path_simplify` (function, line 1817) `path_simplify(resolved_home);`
  - `free_and_replace` (function, line 1931) `free_and_replace(resolved_id, uid);`
  - `conf_file_read` (function, line 2026) `return conf_file_read( arg_root, (const char**) CONF_PATHS_STRV("sysusers.d"), ASSERT_PTR(fn), parse_line, ASSERT_PTR(c), ignore_enoent, /* invalid_config= */ NULL);`
  - `pager_open` (function, line 2043) `pager_open(arg_pager_flags);`
  - `cat_files` (function, line 2045) `return cat_files(NULL, files, arg_cat_flags);`
  - `printf` (function, line 2056) `printf("%1$s [OPTIONS...] [CONFIGURATION FILE...]\n" "\n%2$sCreates system user and group accounts.%4$s\n" "\n%3$sCommands:%4$s\n" " --cat-config Show configuration files\n" " --tldr Show non-comment `
  - `version` (function, line 2123) `case ARG_VERSION: return version();`
  - `log_setup` (function, line 2287) `log_setup();`
  - `umask` (function, line 2295) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 2401) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/time-util.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/install-file.h`, `src/shared/label-util.h`, `src/shared/libaudit-util.h`, `src/shared/libcrypt-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/smack-util.h`, `src/shared/specifier.h`, `src/shared/tmpfile-util-label.h`, `src/shared/verbs.h`

## src/tty-ask-password-agent/tty-ask-password-agent.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `send_passwords` (function, line 58) `static int send_passwords(const char *socket_name, char **passwords)`
  - `wall_tty_match` (function, line 94) `static bool wall_tty_match(const char *path, bool is_local, void *userdata)`
  - `agent_ask_password_tty` (function, line 129) `static int agent_ask_password_tty(
                const char *message,
                usec_t un...`
  - `process_one_password_file` (function, line 171) `static int process_one_password_file(const char *filename, FILE *f)`
  - `wall_tty_block` (function, line 288) `static int wall_tty_block(void)`
  - `process_password_files` (function, line 312) `static int process_password_files(const char *path)`
  - `FOREACH_DIRENT` (function, line 326) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read directory '%s': %m", path))`
  - `process_and_watch_password_files` (function, line 352) `static int process_and_watch_password_files(bool watch)`
  - `help` (function, line 442) `static int help(void)`
  - `parse_argv` (function, line 470) `static int parse_argv(int argc, char *argv[])`
  - `ask_on_this_console` (function, line 574) `static int ask_on_this_console(const char *tty, char **arguments, PidRef *ret)`
  - `STRV_FOREACH` (function, line 590) `STRV_FOREACH(i, arguments)`
  - `terminate_agents` (function, line 612) `static void terminate_agents(Set *pids)`
  - `SET_FOREACH` (function, line 655) `SET_FOREACH(p, pids)`
  - `ask_on_consoles` (function, line 660) `static int ask_on_consoles(char *argv[])`
  - `STRV_FOREACH` (function, line 694) `STRV_FOREACH(tty, consoles)`
  - `run` (function, line 726) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 56) `STATIC_DESTRUCTOR_REGISTER(arg_device, freep);`
  - `assert` (function, line 61) `assert(socket_name);`
  - `_cleanup_` (function, line 73) `_cleanup_(erase_and_freep) char *packet = new(char, packet_length);`
  - `log_debug_errno` (function, line 100) `log_debug_errno(errno, "Failed to stat TTY '%s', not restricting wall: %m", path);`
  - `log_debug` (function, line 105) `log_debug("TTY '%s' is not a character device, not restricting wall.", path);`
  - `log_oom_debug` (function, line 116) `log_oom_debug();`
  - `log_info` (function, line 146) `log_info("Starting password query on %s.", con);`
  - `release_terminal` (function, line 163) `release_terminal();`
  - `printf` (function, line 217) `case ACTION_LIST: printf("'%s' (PID " PID_FMT ")\n", strna(message), pid);`
  - `SET_FLAG` (function, line 245) `SET_FLAG(flags, ASK_PASSWORD_ACCEPT_CACHED, accept_cached);`
  - `log_error_errno` (function, line 274) `return log_error_errno(r, "Failed to query password: %m");`
  - `log_warning_errno` (function, line 343) `log_warning_errno(r, "Failed to open '%s', ignoring: %m", p);`
  - `RET_GATHER` (function, line 346) `RET_GATHER(ret, process_one_password_file(p, f));`
  - `assert_se` (function, line 376) `assert_se(sigemptyset(&mask) >= 0);`
  - `version` (function, line 506) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 545) `default: assert_not_reached();`
  - `log_oom` (function, line 599) `log_oom();`
  - `_exit` (function, line 600) `_exit(EXIT_FAILURE);`
  - `free_and_replace` (function, line 602) `free_and_replace(*i, k);`
  - `execv` (function, line 605) `execv(SYSTEMD_TTY_ASK_PASSWORD_AGENT_BINARY_PATH, arguments);`
  - `set_remove` (function, line 639) `set_remove(pids, PID_TO_PTR(status.si_pid));`
  - `log_warning` (function, line 656) `log_warning("Failed to terminate child %d, killing it", PTR_TO_PID(p));`
  - `log_setup` (function, line 729) `log_setup();`
  - `umask` (function, line 731) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION` (function, line 754) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/static-destruct.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/musl/sys/prctl.h`, `src/include/override/fcntl.h`, `src/include/override/sys/wait.h`, `src/shared/ask-password-api.h`, `src/shared/conf-parser.h`, `src/shared/daemon-util.h`, `src/shared/exit-status.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/pretty-print.h`, `src/shared/wall.h`

## src/udev/ata_id/ata_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `disk_scsi_inquiry_command` (function, line 30) `static int disk_scsi_inquiry_command(
                int fd,
                void *buf,
        ...`
  - `disk_identify_command` (function, line 92) `static int disk_identify_command(
                int fd,
                void *buf,
            ...`
  - `disk_identify_packet_device_command` (function, line 159) `static int disk_identify_packet_device_command(
                int fd,
                void *buf...`
  - `disk_identify_get_string` (function, line 241) `static void disk_identify_get_string(
                uint8_t identify[512],
                unsi...`
  - `disk_identify_fixup_string` (function, line 261) `static void disk_identify_fixup_string(
                uint8_t identify[512],
                un...`
  - `disk_identify_fixup_uint16` (function, line 270) `static void disk_identify_fixup_uint16(uint8_t identify[512], unsigned offset_words)`
  - `disk_identify` (function, line 291) `static int disk_identify(int fd,
                         uint8_t out_identify[512],
            ...`
  - `parse_argv` (function, line 358) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 395) `static int run(int argc, char *argv[])`
  - `assert` (function, line 266) `assert(offset_words < 512/2);`
  - `unaligned_write_ne16` (function, line 273) `unaligned_write_ne16(identify + offset_words * 2, unaligned_read_le16(identify + offset_words * 2));`
  - `memzero` (function, line 298) `memzero(out_identify, 512);`
  - `printf` (function, line 374) `printf("%s [OPTIONS...] DEVICE\n\n" " -x --export Print values as environment keys\n" " -h --help Show this help text\n" " --version Show package version\n", program_invocation_short_name);`
  - `version` (function, line 381) `return version();`
  - `assert_not_reached` (function, line 384) `default: assert_not_reached();`
  - `log_setup` (function, line 408) `log_setup();`
  - `log_full_errno` (function, line 417) `log_full_errno(ignore ? LOG_DEBUG : LOG_WARNING, errno, "Failed to open device node '%s'%s: %m", arg_device, ignore ? ", ignoring" : "");`
  - `memcpy` (function, line 450) `memcpy(&id, identify.byte, sizeof id);`
  - `encode_devnode_name` (function, line 459) `encode_devnode_name(model, model_enc, sizeof(model_enc));`
  - `udev_replace_whitespace` (function, line 460) `udev_replace_whitespace((char *) id.model, model, 40);`
  - `udev_replace_chars` (function, line 461) `udev_replace_chars(model, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 631) `DEFINE_MAIN_FUNCTION(run);`
  - `COMMAND_TIMEOUT_MSEC` (macro, line 25) `#define COMMAND_TIMEOUT_MSEC`
- Depends on: `src/basic/device-nodes.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/unaligned.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`

## src/udev/cdrom_id/cdrom_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 89)
  - `scsi_cmd` (struct, line 163)
  - `FeatureToString` (struct, line 761)
  - `Feature` (enum, line 30)
  - `MediaState` (enum, line 80)
  - `fd` (type_alias, line 88) `typedef struct Context { int fd;`
  - `feature` (type_alias, line 760) `typedef struct FeatureToString { Feature feature;`
  - `context_clear` (function, line 112) `static void context_clear(Context *c)`
  - `drive_has_feature` (function, line 120) `static bool drive_has_feature(const Context *c, Feature f)`
  - `set_drive_feature` (function, line 130) `static int set_drive_feature(Context *c, Feature f)`
  - `log_scsi_debug_errno` (function, line 149) `static int log_scsi_debug_errno(int error, const char *msg)`
  - `scsi_cmd_init` (function, line 171) `static void scsi_cmd_init(struct scsi_cmd *cmd)`
  - `scsi_cmd_set` (function, line 182) `static void scsi_cmd_set(struct scsi_cmd *cmd, size_t i, unsigned char arg)`
  - `scsi_cmd_run` (function, line 187) `static int scsi_cmd_run(struct scsi_cmd *cmd, int fd, unsigned char *buf, size_t bufsize)`
  - `scsi_cmd_run_and_log` (function, line 218) `static int scsi_cmd_run_and_log(struct scsi_cmd *cmd, int fd, unsigned char *buf, size_t bufsize,...`
  - `media_lock` (function, line 230) `static int media_lock(int fd, bool lock)`
  - `media_eject` (function, line 241) `static int media_eject(int fd)`
  - `cd_capability_compat` (function, line 252) `static int cd_capability_compat(Context *c)`
  - `cd_media_compat` (function, line 300) `static int cd_media_compat(Context *c)`
  - `cd_inquiry` (function, line 322) `static int cd_inquiry(Context *c)`
  - `feature_profiles` (function, line 344) `static int feature_profiles(Context *c, const unsigned char *profiles, size_t size)`
  - `cd_profiles_old_mmc` (function, line 358) `static int cd_profiles_old_mmc(Context *c)`
  - `cd_profiles` (function, line 408) `static int cd_profiles(Context *c)`
  - `dvd_ram_media_update_state` (function, line 500) `static int dvd_ram_media_update_state(Context *c)`
  - `dvd_media_update_state` (function, line 565) `static int dvd_media_update_state(Context *c)`
  - `cd_media_info` (function, line 611) `static int cd_media_info(Context *c)`
  - `cd_media_toc` (function, line 663) `static int cd_media_toc(Context *c)`
  - `open_drive` (function, line 739) `static int open_drive(Context *c)`
  - `feature_to_string_compare_func` (function, line 812) `static int feature_to_string_compare_func(const FeatureToString *a, const FeatureToString *b)`
  - `print_feature` (function, line 819) `static void print_feature(Feature feature, const char *prefix)`
  - `print_properties` (function, line 833) `static void print_properties(const Context *c)`
  - `help` (function, line 899) `static int help(void)`
  - `parse_argv` (function, line 912) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 957) `static int run(int argc, char *argv[])`
  - `safe_close` (function, line 116) `safe_close(c->fd);`
  - `free` (function, line 118) `free(c->drive_features);`
  - `assert` (function, line 122) `assert(c);`
  - `log_debug_errno` (function, line 157) `return log_debug_errno(SYNTHETIC_ERRNO(EIO), "Failed to %s with SK=%X/ASC=%02X/ACQ=%02X", msg, SK(error), ASC(error), ASCQ(error));`
  - `memzero` (function, line 173) `memzero(cmd, sizeof(struct scsi_cmd));`
  - `log_debug` (function, line 340) `log_debug("INQUIRY: [%.8s][%.16s][%.4s]", inq + 8, inq + 16, inq + 32);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 498) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(media_state, MediaState);`
  - `ioctl` (function, line 577) `* for ISO and UDF PVDs or a fs superblock presence and do it * in one ioctl (we need just sectors 0 and 16) */ scsi_cmd_init(&sc);`
  - `CMP` (function, line 816) `return CMP(a->feature, b->feature);`
  - `printf` (function, line 830) `printf("%s_%s=1\n", prefix, found->str);`
  - `log_set_target` (function, line 937) `log_set_target(LOG_TARGET_CONSOLE);`
  - `log_set_max_level` (function, line 938) `log_set_max_level(LOG_DEBUG);`
  - `log_open` (function, line 939) `log_open();`
  - `version` (function, line 944) `return version();`
  - `assert_not_reached` (function, line 947) `default: assert_not_reached();`
  - `log_setup` (function, line 963) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1022) `DEFINE_MAIN_FUNCTION(run);`
  - `CONTEXT_EMPTY` (macro, line 106) `#define CONTEXT_EMPTY`
  - `ERRCODE` (macro, line 143) `#define ERRCODE(s)`
  - `SK` (macro, line 145) `#define SK(errcode)`
  - `ASC` (macro, line 146) `#define ASC(errcode)`
  - `ASCQ` (macro, line 147) `#define ASCQ(errcode)`
  - `CHECK_CONDITION` (macro, line 148) `#define CHECK_CONDITION`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/random-util.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`

## src/udev/dmi_memory_id/dmi_memory_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `dmi_header` (struct, line 73)
  - `verify_checksum` (function, line 81) `static bool verify_checksum(const uint8_t *buf, size_t len)`
  - `dmi_string` (function, line 93) `static const char* dmi_string(const struct dmi_header *dm, uint8_t s)`
  - `dmi_print_memory_size` (function, line 114) `static void dmi_print_memory_size(
                const char *attr_prefix, const char *attr_suff...`
  - `dmi_memory_array_location` (function, line 130) `static void dmi_memory_array_location(uint8_t code)`
  - `dmi_memory_array_ec_type` (function, line 161) `static void dmi_memory_array_ec_type(uint8_t code)`
  - `dmi_memory_device_string` (function, line 182) `static void dmi_memory_device_string(
                const char *attr_suffix, unsigned slot_num,...`
  - `dmi_memory_device_width` (function, line 193) `static void dmi_memory_device_width(
                const char *attr_suffix,
                uns...`
  - `dmi_memory_device_size` (function, line 202) `static void dmi_memory_device_size(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_extended_size` (function, line 214) `static void dmi_memory_device_extended_size(unsigned slot_num, uint32_t code)`
  - `dmi_memory_device_rank` (function, line 220) `static void dmi_memory_device_rank(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_voltage_value` (function, line 226) `static void dmi_memory_device_voltage_value(
                const char *attr_suffix,
           ...`
  - `dmi_memory_device_form_factor` (function, line 237) `static void dmi_memory_device_form_factor(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_set` (function, line 262) `static void dmi_memory_device_set(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_type` (function, line 269) `static void dmi_memory_device_type(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_type_detail` (function, line 314) `static void dmi_memory_device_type_detail(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_speed` (function, line 349) `static void dmi_memory_device_speed(
                const char *attr_suffix,
                uns...`
  - `dmi_memory_device_technology` (function, line 356) `static void dmi_memory_device_technology(unsigned slot_num, uint8_t code)`
  - `dmi_memory_device_operating_mode_capability` (function, line 372) `static void dmi_memory_device_operating_mode_capability(unsigned slot_num, uint16_t code)`
  - `dmi_memory_device_manufacturer_id` (function, line 395) `static void dmi_memory_device_manufacturer_id(
                const char *attr_suffix,
         ...`
  - `dmi_memory_device_product_id` (function, line 406) `static void dmi_memory_device_product_id(
                const char *attr_suffix,
              ...`
  - `dmi_memory_device_size_detail` (function, line 415) `static void dmi_memory_device_size_detail(
                const char *attr_suffix,
             ...`
  - `dmi_decode` (function, line 424) `static void dmi_decode(const struct dmi_header *h,
                       unsigned *next_slot_num)`
  - `dmi_table_decode` (function, line 529) `static void dmi_table_decode(const uint8_t *buf, size_t len, uint16_t num)`
  - `dmi_table` (function, line 574) `static int dmi_table(int64_t base, uint32_t len, uint16_t num, const char *devmem, bool no_file_o...`
  - `smbios3_decode` (function, line 599) `static int smbios3_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `smbios_decode` (function, line 620) `static int smbios_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `legacy_decode` (function, line 636) `static int legacy_decode(const uint8_t *buf, const char *devmem, bool no_file_offset)`
  - `help` (function, line 644) `static int help(void)`
  - `parse_argv` (function, line 653) `static int parse_argv(int argc, char * const *argv)`
  - `run` (function, line 683) `static int run(int argc, char* const* argv)`
  - `printf` (function, line 123) `else printf("%s_%s=%"PRIu64"\n", attr_prefix, attr_suffix, code);`
  - `log_debug` (function, line 435) `log_debug("Physical Memory Array");`
  - `implementations` (function, line 584) `* For older implementations (and for SMBIOS v3 too), this * would be the result of the kernel truncating the table on * parse error. */ r = read_full_file_full(AT_FDCWD, devmem, no_file_offset ? 0 : b`
  - `version` (function, line 670) `return version();`
  - `assert_not_reached` (function, line 677) `default: assert_not_reached();`
  - `log_setup` (function, line 691) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 720) `DEFINE_MAIN_FUNCTION(run);`
  - `SUPPORTED_SMBIOS_VER` (macro, line 56) `#define SUPPORTED_SMBIOS_VER`
  - `OUT_OF_SPEC_STR` (macro, line 58) `#define OUT_OF_SPEC_STR`
  - `SYS_FIRMWARE_DIR` (macro, line 60) `#define SYS_FIRMWARE_DIR`
  - `SYS_ENTRY_FILE` (macro, line 62) `#define SYS_ENTRY_FILE`
  - `SYS_TABLE_FILE` (macro, line 63) `#define SYS_TABLE_FILE`
  - `WORD` (macro, line 69) `#define WORD(x)`
  - `DWORD` (macro, line 70) `#define DWORD(x)`
  - `QWORD` (macro, line 71) `#define QWORD(x)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`

## src/udev/iocost/iocost.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_config` (function, line 22) `static int parse_config(void)`
  - `help` (function, line 51) `static int help(void)`
  - `parse_argv` (function, line 67) `static int parse_argv(int argc, char *argv[])`
  - `get_known_solutions` (function, line 102) `static int get_known_solutions(sd_device *device, int log_level, char ***ret_solutions, const cha...`
  - `query_named_solution` (function, line 136) `static int query_named_solution(
                sd_device *device,
                const char *n...`
  - `apply_solution_for_path` (function, line 183) `static int apply_solution_for_path(const char *path, const char *name)`
  - `query_solutions_for_path` (function, line 239) `static int query_solutions_for_path(const char *path)`
  - `STRV_FOREACH` (function, line 269) `STRV_FOREACH(s, solutions)`
  - `verb_query` (function, line 282) `static int verb_query(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_apply` (function, line 286) `static int verb_apply(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `iocost_main` (function, line 292) `static int iocost_main(int argc, char *argv[])`
  - `run` (function, line 302) `static int run(int argc, char *argv[])`
  - `log_debug` (function, line 47) `log_debug("Target solution: %s", arg_target_solution);`
  - `printf` (function, line 53) `printf("%s [OPTIONS...]\n\n" "Set up iocost model and qos solutions for block devices\n" "\nCommands:\n" " apply <path> [SOLUTION] Apply solution for the device if\n" " found, do nothing otherwise\n" `
  - `assert` (function, line 80) `assert(argc >= 1);`
  - `version` (function, line 89) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 95) `default: assert_not_reached();`
  - `log_device_debug` (function, line 127) `log_device_debug(device, "Selected solution based on target solution: %s", *ret_selected);`
  - `ascii_strupper` (function, line 154) `ascii_strupper(upper_name);`
  - `string_replace_char` (function, line 156) `string_replace_char(upper_name, '-', '_');`
  - `log_device_full_errno` (function, line 227) `log_device_full_errno(device, r == -ENOENT ? LOG_DEBUG : LOG_ERR, r, "Failed to set io.cost.qos: %m");`
  - `log_device_info` (function, line 252) `log_device_info(device, "Device model not found");`
  - `log_info` (function, line 263) `log_info("Known solutions for %s model name: \"%s\"\n" "Preferred solution: %s\n" "Solution that would be applied: %s", path, model_name, arg_target_solution, selected_solution);`
  - `dispatch_verb` (function, line 299) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 305) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 318) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/devnum-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/conf-parser.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`

## src/udev/v4l_id/v4l_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 21) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 54) `static int run(int argc, char *argv[])`
  - `printf` (function, line 33) `printf("%s [OPTIONS...] DEVICE\n\n" "Video4Linux device identification.\n\n" " -h --help Show this help text\n" " --version Show package version\n", program_invocation_short_name);`
  - `version` (function, line 40) `return version();`
  - `assert_not_reached` (function, line 43) `default: assert_not_reached();`
  - `log_full_errno` (function, line 67) `log_full_errno(ignore ? LOG_DEBUG : LOG_WARNING, errno, "Failed to open device node '%s'%s: %m", arg_device, ignore ? ", ignoring" : "");`
  - `DEFINE_MAIN_FUNCTION` (function, line 105) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/main-func.h`

## src/ukify/test/test_ukify.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  The tests can be called via pytest: PATH=build/:$PATH pytest -v src/ukify/te
- Language: py
- Symbols:
  - `systemd_measure` (function, line 67) `def systemd_measure()`
  - `test_guess_efi_arch` (function, line 71) `def test_guess_efi_arch()`
  - `test_shell_join` (function, line 75) `def test_shell_join()`
  - `test_round_up` (function, line 78) `def test_round_up()`
  - `test_namespace_creation` (function, line 84) `def test_namespace_creation()`
  - `test_config_example` (function, line 89) `def test_config_example()`
  - `test_apply_config` (function, line 94) `def test_apply_config(tmp_path)`
  - `test_parse_args_minimal` (function, line 171) `def test_parse_args_minimal()`
  - `test_parse_args_many_deprecated` (function, line 181) `def test_parse_args_many_deprecated()`
  - `test_parse_args_many` (function, line 224) `def test_parse_args_many()`
  - `test_parse_sections` (function, line 273) `def test_parse_sections()`
  - `test_config_priority` (function, line 296) `def test_config_priority(tmp_path)`
  - `test_help` (function, line 383) `def test_help(capsys)`
  - `test_help_display` (function, line 390) `def test_help_display(capsys)`
  - `test_help_error_deprecated` (function, line 397) `def test_help_error_deprecated(capsys)`
  - `test_help_error` (function, line 405) `def test_help_error(capsys)`
  - `kernel_initrd` (function, line 414) `def kernel_initrd()`
  - `test_check_splash` (function, line 429) `def test_check_splash()`
  - `test_basic_operation` (function, line 439) `def test_basic_operation(kernel_initrd, tmp_path)`
  - `test_sections` (function, line 461) `def test_sections(kernel_initrd, tmp_path)`
  - `test_addon` (function, line 491) `def test_addon(tmp_path)`
  - `unbase64` (function, line 538) `def unbase64(filename)`
  - `test_uname_scraping` (function, line 544) `def test_uname_scraping(kernel_initrd)`
  - `test_efi_signing_sbsign` (function, line 554) `def test_efi_signing_sbsign(days, kernel_initrd, tmp_path)`
  - `test_efi_signing_pesign` (function, line 599) `def test_efi_signing_pesign(kernel_initrd, tmp_path)`
  - `test_inspect` (function, line 644) `def test_inspect(kernel_initrd, tmp_path, capsys, osrel)`
  - `test_inspect_no_osrel` (function, line 701) `def test_inspect_no_osrel(kernel_initrd, tmp_path, capsys)`
  - `test_pcr_signing` (function, line 705) `def test_pcr_signing(kernel_initrd, tmp_path)`
  - `test_pcr_signing2` (function, line 774) `def test_pcr_signing2(kernel_initrd, tmp_path)`
  - `test_key_cert_generation` (function, line 848) `def test_key_cert_generation(tmp_path)`
  - `test_join_pcrsig` (function, line 904) `def test_join_pcrsig(capsys, kernel_initrd, tmp_path)`
- Depends on: `src/include/musl/glob.h`, `src/ukify/ukify.py`

## src/ukify/ukify.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  This file is part of systemd.  systemd is free software; you can redistribut
- Language: py
- Symbols:
  - `Style` (class, line 85) `class Style`
  - `guess_efi_arch` (method, line 93) `def guess_efi_arch()`
  - `page` (method, line 119) `def page(text, enabled)`
  - `shell_join` (method, line 128) `def shell_join(cmd)`
  - `round_up` (method, line 133) `def round_up(x, blocksize)`
  - `try_import` (method, line 137) `def try_import(modname, name)`
  - `read_env_file` (method, line 144) `def read_env_file(text)`
  - `get_zboot_kernel` (method, line 163) `def get_zboot_kernel(f)`
  - `maybe_decompress` (method, line 213) `def maybe_decompress(filename)`
  - `UkifyConfig` (class, line 270) `class UkifyConfig`
  - `Uname` (class, line 323) `class Uname`
  - `Section` (class, line 424) `class Section`
  - `UKI` (class, line 481) `class UKI`
  - `SignTool` (class, line 502) `class SignTool`
  - `PeSign` (class, line 523) `class PeSign(SignTool)`
  - `SbSign` (class, line 556) `class SbSign(SignTool)`
  - `SystemdSbSign` (class, line 588) `class SystemdSbSign(SignTool)`
  - `parse_banks` (method, line 632) `def parse_banks(s)`
  - `parse_phase_paths` (method, line 648) `def parse_phase_paths(s)`
  - `check_splash` (method, line 660) `def check_splash(filename)`
  - `check_inputs` (method, line 674) `def check_inputs(opts)`
  - `check_cert_and_keys_nonexistent` (method, line 696) `def check_cert_and_keys_nonexistent(opts)`
  - `find_tool` (method, line 707) `def find_tool(name, fallback, opts, msg)`
  - `combine_signatures` (method, line 728) `def combine_signatures(pcrsigs)`
  - `key_path_groups` (method, line 738) `def key_path_groups(opts)`
  - `pe_strip_section_name` (method, line 756) `def pe_strip_section_name(name)`
  - `pe_section_size` (method, line 760) `def pe_section_size(section)`
  - `call_systemd_measure` (method, line 764) `def call_systemd_measure(uki, opts, profile_start)`
  - `join_initrds` (method, line 910) `def join_initrds(initrds)`
  - `pairwise` (method, line 929) `def pairwise(iterable)`
  - `PEError` (class, line 935) `class PEError(Exception)`
  - `pe_add_sections` (method, line 939) `def pe_add_sections(opts, uki, output)`
  - `merge_sbat` (method, line 1133) `def merge_sbat(input_pe, input_text)`
  - `device_make_descriptor` (method, line 1183) `def device_make_descriptor(device_type, size)`
  - `pack_device` (method, line 1187) `def pack_device(offsets, devtype, name, compatible_or_fwid, chids)`
  - `pack_strings` (method, line 1201) `def pack_strings(strings, base)`
  - `parse_hwid_dir` (method, line 1212) `def parse_hwid_dir(path)`
  - `parse_efifw_dir` (method, line 1272) `def parse_efifw_dir(path)`
  - `make_uki` (method, line 1319) `def make_uki(opts)`
  - `temporary_umask` (method, line 1560) `def temporary_umask(mask)`
  - `generate_key_cert_pair` (method, line 1570) `def generate_key_cert_pair(common_name, valid_days, keylength)`
  - `generate_priv_pub_key_pair` (method, line 1631) `def generate_priv_pub_key_pair(keylength)`
  - `generate_keys` (method, line 1652) `def generate_keys(opts)`
  - `inspect_section` (method, line 1695) `def inspect_section(opts, section)`
  - `inspect_sections` (method, line 1738) `def inspect_sections(opts)`
  - `ConfigItem` (class, line 1750) `class ConfigItem`
  - `apply_config` (method, line 2244) `def apply_config(namespace, filename)`
  - `config_example` (method, line 2300) `def config_example()`
  - `PagerHelpAction` (class, line 2313) `class PagerHelpAction(_HelpAction)`
  - `create_parser` (method, line 2325) `def create_parser()`
  - `resolve_at_path` (method, line 2356) `def resolve_at_path(value)`
  - `finalize_options` (method, line 2363) `def finalize_options(opts)`
  - `parse_args` (method, line 2534) `def parse_args(args)`
  - `main` (method, line 2547) `def main()`
  - `from_namespace` (method, line 319) `def from_namespace(cls, ns)`
  - `scrape_x86` (method, line 336) `def scrape_x86(cls, filename, opts)`
  - `scrape_elf` (method, line 356) `def scrape_elf(cls, filename, opts)`
  - `scrape_generic` (method, line 378) `def scrape_generic(cls, filename, opts)`
  - `scrape` (method, line 392) `def scrape(cls, filename, opts)`
  - `create` (method, line 432) `def create(cls, name, contents)`
  - `parse_input` (method, line 445) `def parse_input(cls, s)`
  - `parse_output` (method, line 462) `def parse_output(cls, s)`
  - `check_name` (method, line 471) `def check_name(self)`
  - `add_section` (method, line 485) `def add_section(self, section)`
  - `sign` (method, line 504) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 508) `def verify(input_f, opts)`
  - `from_string` (method, line 512) `def from_string(name)`
  - `sign` (method, line 525) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 544) `def verify(input_f, opts)`
  - `sign` (method, line 558) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 576) `def verify(input_f, opts)`
  - `sign` (method, line 590) `def sign(input_f, output_f, opts)`
  - `verify` (method, line 628) `def verify(input_f, opts)`
  - `config_list_prepend` (method, line 1752) `def config_list_prepend(namespace, group, dest, value)`
  - `config_set_if_unset` (method, line 1768) `def config_set_if_unset(namespace, group, dest, value)`
  - `config_set` (method, line 1782) `def config_set(namespace, group, dest, value)`
  - `config_set_group` (method, line 1795) `def config_set_group(namespace, group, dest, value)`
  - `parse_boolean` (method, line 1818) `def parse_boolean(s)`
  - `_names` (method, line 1844) `def _names(self)`
  - `argparse_dest` (method, line 1847) `def argparse_dest(self)`
  - `add_to` (method, line 1853) `def add_to(self, parser)`
  - `apply_config` (method, line 1862) `def apply_config(self, namespace, section, group, key, value)`
  - `config_example` (method, line 1894) `def config_example(self)`
  - `__call__` (method, line 2314) `def __call__(self, parser, namespace, values, option_string)`
- Depends on: `src/include/uapi/linux/sched/types.h`
- Imported by: `src/boot/generate-hwids-section.py`, `src/ukify/test/test_ukify.py`

## src/update-done/update-done.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `save_timestamp` (function, line 24) `static int save_timestamp(const char *dir, struct timespec *ts)`
  - `help` (function, line 63) `static int help(void)`
  - `parse_argv` (function, line 90) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 99) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `run` (function, line 120) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 22) `STATIC_DESTRUCTOR_REGISTER(arg_root, freep);`
  - `log_debug` (function, line 58) `else log_debug("%s/.updated updated to TIMESTAMP_NSEC="NSEC_FMT, dirpath, timespec_load_nsec(ts));`
  - `printf` (function, line 76) `printf("%s [OPTIONS...]\n" "\n%sMark /etc/ and /var/ as fully updated.%s\n" "\n%sOptions:%s\n", program_invocation_short_name, ansi_highlight(), ansi_normal(), ansi_underline(), ansi_normal());`
  - `table_print` (function, line 85) `table_print(options, stdout);`
  - `assert` (function, line 93) `assert(argc >= 0);`
  - `version` (function, line 104) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_LONG` (function, line 107) `OPTION_LONG("root", "PATH", "Operate on root directory PATH"): r = parse_path_argument(arg, /* suppress_root= */ true, &arg_root);`
  - `log_setup` (function, line 129) `log_setup();`
  - `RET_GATHER` (function, line 144) `RET_GATHER(r, save_timestamp("/etc/", &st.st_mtim));`
  - `DEFINE_MAIN_FUNCTION` (function, line 148) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/shared/format-table.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`

## src/update-utmp/update-utmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 17)
  - `context_clear` (function, line 21) `static void context_clear(Context *c)`
  - `get_startup_monotonic_time` (function, line 28) `static int get_startup_monotonic_time(Context *c, usec_t *ret)`
  - `verb_on_reboot` (function, line 53) `static int verb_on_reboot(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_on_shutdown` (function, line 82) `static int verb_on_shutdown(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 103) `static int run(int argc, char *argv[])`
  - `assert` (function, line 23) `assert(c);`
  - `log_setup` (function, line 114) `log_setup();`
  - `umask` (function, line 116) `umask(0022);`
  - `dispatch_verb` (function, line 120) `return dispatch_verb(argc, argv, verbs, &c);`
  - `DEFINE_MAIN_FUNCTION` (function, line 123) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/log.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/libaudit-util.h`, `src/shared/main-func.h`, `src/shared/utmp-wtmp.h`, `src/shared/verbs.h`, `src/systemd/sd-bus.h`

## src/user-sessions/user-sessions.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `run` (function, line 11) `static int run(int argc, char *argv[])`
  - `log_setup` (function, line 18) `log_setup();`
  - `umask` (function, line 20) `umask(0022);`
  - `log_error_errno` (function, line 33) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unknown verb '%s'.", argv[1]);`
  - `DEFINE_MAIN_FUNCTION` (function, line 36) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/reboot-util.h`

## src/validatefs/validatefs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ValidateFields` (struct, line 109)
  - `help` (function, line 33) `static int help(void)`
  - `parse_argv` (function, line 58) `static int parse_argv(int argc, char *argv[])`
  - `FOREACH_OPTION` (function, line 67) `FOREACH_OPTION(&state, c, argc, argv, &arg, /* on_error= */ return c)
                switch (c)`
  - `validate_fields_done` (function, line 115) `static void validate_fields_done(ValidateFields *f)`
  - `validate_fields_gpt_type_uuid_as_string` (function, line 123) `static char* validate_fields_gpt_type_uuid_as_string(const ValidateFields *f)`
  - `FOREACH_ARRAY` (function, line 128) `FOREACH_ARRAY(u, f->gpt_type_uuid, f->n_gpt_type_uuid)`
  - `validate_fields_read` (function, line 140) `static int validate_fields_read(int fd, ValidateFields *ret)`
  - `STRV_FOREACH` (function, line 154) `STRV_FOREACH(i, l)`
  - `validate_mount_point` (function, line 204) `static int validate_mount_point(const char *path, const ValidateFields *f)`
  - `STRV_FOREACH` (function, line 211) `STRV_FOREACH(i, f->mount_point)`
  - `validate_gpt_label` (function, line 235) `static int validate_gpt_label(blkid_probe b, const ValidateFields *f)`
  - `validate_gpt_type` (function, line 255) `static int validate_gpt_type(blkid_probe b, const ValidateFields *f)`
  - `validate_gpt_metadata_one` (function, line 285) `static int validate_gpt_metadata_one(sd_device *d, const char *path, const ValidateFields *f)`
  - `validate_gpt_metadata` (function, line 340) `static int validate_gpt_metadata(int fd, const char *path, const ValidateFields *f)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 359) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(d, child, suffix)`
  - `validate_fields_check` (function, line 379) `static int validate_fields_check(int fd, const char *path, const ValidateFields *f)`
  - `run` (function, line 398) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 30) `STATIC_DESTRUCTOR_REGISTER(arg_target, freep);`
  - `printf` (function, line 46) `printf("%s [OPTIONS...] /path/to/mountpoint\n" "\n%sCheck file system validation constraints.%s\n" "\nOptions:\n", program_invocation_short_name, ansi_highlight(), ansi_normal());`
  - `table_print` (function, line 53) `table_print(options, stdout);`
  - `assert` (function, line 61) `assert(argc >= 0);`
  - `version` (function, line 72) `OPTION_COMMON_VERSION: return version();`
  - `OPTION_LONG` (function, line 75) `OPTION_LONG("root", "PATH|auto", "Operate relative to the specified path"): if (streq(arg, "auto")) r = free_and_strdup_warn(&arg_root, in_initrd() ? "/sysroot" : NULL);`
  - `free` (function, line 118) `free(f->gpt_type_uuid);`
  - `strv_free` (function, line 120) `strv_free(f->gpt_label);`
  - `TAKE_PTR` (function, line 137) `return TAKE_PTR(joined);`
  - `log_error_errno` (function, line 230) `return log_error_errno( SYNTHETIC_ERRNO(EPERM), "File system is supposed to be mounted on one of %s only, but is mounted on %s, refusing.", strna(joined), path);`
  - `_cleanup_` (function, line 299) `_cleanup_(blkid_free_probep) blkid_probe b = sym_blkid_new_probe();`
  - `log_info` (function, line 394) `log_info("File system '%s' passed validation constraints, proceeding.", path);`
  - `log_setup` (function, line 401) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 430) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/basic/xattr-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/blkid-util.h`, `src/shared/blockdev-util.h`, `src/shared/format-table.h`, `src/shared/gpt.h`, `src/shared/main-func.h`, `src/shared/options.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/systemd/sd-device.h`

## src/varlinkctl/varlinkctl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PushFds` (struct, line 42)
  - `GetInfoData` (struct, line 355)
  - `GetInterfaceDescriptionData` (struct, line 462)
  - `push_fds_done` (function, line 59) `static void push_fds_done(PushFds *p)`
  - `help` (function, line 69) `static int help(void)`
  - `verb_help` (function, line 125) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 129) `static int parse_argv(int argc, char *argv[])`
  - `varlink_connect_auto` (function, line 303) `static int varlink_connect_auto(sd_varlink **ret, const char *where)`
  - `get_info_data_done` (function, line 362) `static void get_info_data_done(GetInfoData *d)`
  - `verb_info` (function, line 368) `static int verb_info(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `break_columns` (function, line 446) `static size_t break_columns(void)`
  - `verb_introspect` (function, line 465) `static int verb_introspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 516) `STRV_FOREACH(i, interfaces)`
  - `reply_callback` (function, line 594) `static int reply_callback(
                sd_varlink *link,
                sd_json_variant *par...`
  - `verb_call` (function, line 636) `static int verb_call(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 710) `FOREACH_ARRAY(f, arg_push_fds.fds, arg_push_fds.n_fds)`
  - `verb_validate_idl` (function, line 948) `static int verb_validate_idl(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_list_registry` (function, line 997) `static int verb_list_registry(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 1023) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `varlinkctl_main` (function, line 1096) `static int varlinkctl_main(int argc, char *argv[])`
  - `run` (function, line 1112) `static int run(int argc, char *argv[])`
  - `assert` (function, line 61) `assert(p);`
  - `close_many_and_free` (function, line 62) `close_many_and_free(p->fds, p->n_fds);`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 66) `STATIC_DESTRUCTOR_REGISTER(arg_graceful, strv_freep);`
  - `pager_open` (function, line 77) `pager_open(arg_pager_flags);`
  - `printf` (function, line 79) `printf("%1$s [OPTIONS...] COMMAND ...\n\n" "%5$sIntrospect Varlink Services.%6$s\n" "\n%3$sCommands:%4$s\n" " info ADDRESS Show service information\n" " list-interfaces ADDRESS\n" " List interfaces im`
  - `version` (function, line 178) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 290) `default: assert_not_reached();`
  - `strv_sort_uniq` (function, line 298) `strv_sort_uniq(arg_graceful);`
  - `log_error_errno` (function, line 337) `return log_error_errno(SYNTHETIC_ERRNO(EINVAL), "Unrecognized path '%s' is neither an AF_UNIX socket, nor an executable binary.", where);`
  - `strv_sort` (function, line 402) `strv_sort(data.interfaces);`
  - `sd_json_variant_dump` (function, line 440) `sd_json_variant_dump(v, arg_json_format_flags, stdout, NULL);`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 523) `SD_JSON_BUILD_PAIR_STRING("interface", *i));`
  - `log_warning_errno` (function, line 548) `log_warning_errno(r, "Failed to parse returned interface description at %u:%u, showing raw interface description: %m", line, column);`
  - `fputs_with_newline` (function, line 552) `fputs_with_newline(stdout, description);`
  - `log_full` (function, line 611) `log_full(arg_quiet ? LOG_DEBUG : LOG_INFO, "Method call returned expected error: %s", error);`
  - `TAKE_FD` (function, line 715) `TAKE_FD(*f);`
  - `sd_varlink_set_userdata` (function, line 765) `sd_varlink_set_userdata(vl, &ret);`
  - `CLEANUP_ARRAY` (function, line 851) `CLEANUP_ARRAY(fd_array, m, close_many_and_free);`
  - `log_close` (function, line 874) `log_close();`
  - `log_set_open_when_needed` (function, line 876) `log_set_open_when_needed(true);`
  - `_exit` (function, line 881) `_exit(EXIT_FAILURE);`
  - `log_debug` (function, line 929) `log_debug("Executing: %s", j);`
  - `execvp` (function, line 931) `execvp(cmdline[0], cmdline);`
  - `_cleanup_` (function, line 1007) `_cleanup_(table_unrefp) Table *table = table_new("interface", "entrypoint");`
  - `dispatch_verb` (function, line 1109) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `log_setup` (function, line 1115) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 1124) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/chase.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/recurse-dir.h`, `src/basic/runtime-scope.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-idl-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-util.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-varlink.h`

## src/vconsole/vconsole-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 34)
  - `unipair` (struct, line 498)
  - `context_done` (function, line 41) `static void context_done(Context *c)`
  - `context_merge_config` (function, line 59) `static void context_merge_config(
                Context *dst,
                Context *src,
   ...`
  - `context_read_creds` (function, line 74) `static int context_read_creds(Context *c)`
  - `context_read_env` (function, line 93) `static int context_read_env(Context *c)`
  - `context_read_proc_cmdline` (function, line 116) `static int context_read_proc_cmdline(Context *c)`
  - `context_load_config` (function, line 143) `static void context_load_config(Context *c)`
  - `verify_vc_device` (function, line 156) `static int verify_vc_device(int fd)`
  - `verify_vc_allocation` (function, line 166) `static int verify_vc_allocation(unsigned idx)`
  - `verify_vc_allocation_byfd` (function, line 174) `static int verify_vc_allocation_byfd(int fd)`
  - `verify_vc_kbmode` (function, line 184) `static int verify_vc_kbmode(int fd)`
  - `verify_vc_display_mode` (function, line 203) `static int verify_vc_display_mode(int fd)`
  - `toggle_utf8_vc` (function, line 217) `static int toggle_utf8_vc(const char *name, int fd, bool utf8)`
  - `toggle_utf8_sysfs` (function, line 244) `static int toggle_utf8_sysfs(bool utf8)`
  - `keyboard_load_and_wait` (function, line 258) `static int keyboard_load_and_wait(const char *vc, Context *c, bool utf8)`
  - `font_load_and_wait` (function, line 317) `static int font_load_and_wait(const char *vc, Context *c)`
  - `setup_remaining_vcs` (function, line 397) `static void setup_remaining_vcs(int src_fd, unsigned src_idx, bool utf8)`
  - `find_source_vc` (function, line 514) `static int find_source_vc(char **ret_path, unsigned *ret_idx)`
  - `verify_source_vc` (function, line 576) `static int verify_source_vc(char **ret_path, const char *src_vc)`
  - `run` (function, line 614) `static int run(int argc, char **argv)`
  - `assert` (function, line 43) `assert(c);`
  - `free` (function, line 44) `free(c->keymap);`
  - `context_merge` (function, line 67) `context_merge(dst, src, src_compat, keymap);`
  - `RET_NERRNO` (function, line 163) `return RET_NERRNO(ioctl(fd, TIOCLINUX, data));`
  - `xsprintf` (function, line 169) `xsprintf(vcname, "/dev/vcs%u", idx);`
  - `SET_FLAG` (function, line 235) `SET_FLAG(tc.c_iflag, IUTF8, utf8);`
  - `log_debug` (function, line 240) `log_debug("UTF-8 kbdmode %sd on %s", enable_disable(utf8), name);`
  - `log_notice` (function, line 277) `log_notice("'" KBD_LOADKEYS "' is not available, skipping keyboard mapping setup.");`
  - `execv` (function, line 305) `execv(args[0], (char **) args);`
  - `_exit` (function, line 306) `_exit(EXIT_FAILURE);`
  - `log_full_errno` (function, line 423) `log_full_errno(log_level, errno, "KD_FONT_OP_GET failed while trying to get the font metadata: %m");`
  - `log_oom` (function, line 440) `log_oom();`
  - `log_warning_errno` (function, line 474) `log_warning_errno(fd_d, "Unable to open tty%u, fonts will not be copied: %m", i);`
  - `log_debug_errno` (function, line 488) `log_debug_errno(r, "KD_FONT_OP_SET skipped: tty%u is not in text mode", i);`
  - `RET_GATHER` (function, line 535) `RET_GATHER(err, log_debug_errno(r, "VC %u existence check failed, skipping: %m", i));`
  - `TAKE_FD` (function, line 571) `return TAKE_FD(fd);`
  - `log_setup` (function, line 621) `log_setup();`
  - `umask` (function, line 623) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 673) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `context_merge` (macro, line 51) `#define context_merge(dst, src, src_compat, name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/shared/creds-util.h`, `src/shared/main-func.h`

## src/volatile-root/volatile-root.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_volatile` (function, line 20) `static int make_volatile(const char *path)`
  - `make_overlay` (function, line 73) `static int make_overlay(const char *path)`
  - `run` (function, line 118) `static int run(int argc, char *argv[])`
  - `assert` (function, line 24) `assert(path);`
  - `log_error_errno` (function, line 50) `log_error_errno(r, "Failed to remount /usr read-only: %m");`
  - `log_setup` (function, line 124) `log_setup();`
  - `log_info` (function, line 170) `log_info("%s already is a temporary file system.", path);`
  - `DEFINE_MAIN_FUNCTION` (function, line 199) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/escape.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/include/override/sys/mount.h`, `src/shared/blockdev-util.h`, `src/shared/main-func.h`, `src/shared/mount-util.h`, `src/shared/volatile-util.h`

## src/vpick/vpick-tool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 55) `static int help(void)`
  - `parse_argv` (function, line 91) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 221) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 39) `STATIC_DESTRUCTOR_REGISTER(arg_filter_basename, freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 53) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(print, Print);`
  - `printf` (function, line 63) `printf("%1$s [OPTIONS...] PATH...\n" "\n%5$sPick entry from versioned directory.%6$s\n\n" " -h --help Show this help\n" " --version Show package version\n" "\n%3$sLookup Keys:%4$s\n" " -B --basename=B`
  - `assert` (function, line 111) `assert(argc >= 0);`
  - `version` (function, line 121) `case ARG_VERSION: return version();`
  - `log_error_errno` (function, line 152) `return log_error_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "Local architecture has no secondary architecture.");`
  - `SET_FLAG` (function, line 204) `SET_FLAG(arg_flags, PICK_RESOLVE, r);`
  - `assert_not_reached` (function, line 210) `default: assert_not_reached();`
  - `log_setup` (function, line 224) `log_setup();`
  - `fputs` (function, line 260) `case PRINT_PATH: fputs(result.path, stdout);`
  - `fputc` (function, line 265) `fputc('\n', stdout);`
  - `puts` (function, line 274) `puts(fname);`
  - `table_set_ersatz_string` (function, line 313) `table_set_ersatz_string(t, TABLE_ERSATZ_NA);`
  - `DEFINE_MAIN_FUNCTION` (function, line 354) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/musl/getopt.h`, `src/shared/format-table.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/vpick.h`

## test/fuzz/generate-directives.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## test/integration-tests/TEST-07-PID1/TEST-07-PID1.units/issue14566-repro.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-16-EXTEND-TIMEOUT/TEST-16-EXTEND-TIMEOUT.units/extend-timeout.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-52-HONORFIRSTSHUTDOWN/TEST-52-HONORFIRSTSHUTDOWN.units/test-honor-first-shutdown.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-54-CREDS/TEST-54-CREDS.units/refresh.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `dump_creds_tree` (function, line 9)
  - `on_sighup` (function, line 13)

## test/integration-tests/TEST-74-AUX-UTILS/TEST-74-AUX-UTILS.units/proxy-echo.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## test/integration-tests/integration-test-wrapper.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `Summary` (class, line 45) `class Summary`
  - `process_coredumps` (method, line 78) `def process_coredumps(args, journal_file)`
  - `process_sanitizer_report` (method, line 123) `def process_sanitizer_report(args, journal_file)`
  - `process_coverage` (method, line 244) `def process_coverage(args, summary, name, journal_file)`
  - `statfs` (method, line 356) `def statfs(path)`
  - `onsignal` (method, line 368) `def onsignal(signal, frame)`
  - `main` (method, line 377) `def main()`
  - `get` (method, line 54) `def get(cls, args)`
- Depends on: `src/include/uapi/linux/sched/types.h`

## test/test-network/systemd-networkd-tests.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later systemd-networkd tests  These tests can be executed in the systemd mkosi imag
- Language: py
- Symbols:
  - `rm_f` (function, line 110) `def rm_f(path)`
  - `rm_rf` (function, line 114) `def rm_rf(path)`
  - `cp` (function, line 117) `def cp(src, dst)`
  - `cp_r` (function, line 120) `def cp_r(src, dst)`
  - `mkdir_p` (function, line 123) `def mkdir_p(path)`
  - `touch` (function, line 126) `def touch(path)`
  - `check_output` (function, line 130) `def check_output()`
  - `call` (function, line 140) `def call()`
  - `call_check` (function, line 145) `def call_check()`
  - `call_quiet` (function, line 150) `def call_quiet()`
  - `run` (function, line 154) `def run()`
  - `check_json` (function, line 159) `def check_json(string)`
  - `is_module_available` (function, line 166) `def is_module_available()`
  - `expectedFailureIfModuleIsNotAvailable` (function, line 174) `def expectedFailureIfModuleIsNotAvailable()`
  - `expectedFailureIfERSPANv0IsNotSupported` (function, line 180) `def expectedFailureIfERSPANv0IsNotSupported()`
  - `expectedFailureIfERSPANv2IsNotSupported` (function, line 189) `def expectedFailureIfERSPANv2IsNotSupported()`
  - `expectedFailureIfRoutingPolicyPortRangeIsNotAvailable` (function, line 198) `def expectedFailureIfRoutingPolicyPortRangeIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyIPProtoIsNotAvailable` (function, line 206) `def expectedFailureIfRoutingPolicyIPProtoIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyUIDRangeIsNotAvailable` (function, line 216) `def expectedFailureIfRoutingPolicyUIDRangeIsNotAvailable()`
  - `expectedFailureIfRoutingPolicyL3MasterDeviceIsNotAvailable` (function, line 227) `def expectedFailureIfRoutingPolicyL3MasterDeviceIsNotAvailable()`
  - `expectedFailureIfNexthopIsNotAvailable` (function, line 235) `def expectedFailureIfNexthopIsNotAvailable()`
  - `expectedFailureIfAlternativeNameIsNotAvailable` (function, line 242) `def expectedFailureIfAlternativeNameIsNotAvailable()`
  - `expectedFailureIfNetdevsimWithSRIOVIsNotAvailable` (function, line 253) `def expectedFailureIfNetdevsimWithSRIOVIsNotAvailable()`
  - `expectedFailureIfKernelReturnsInvalidFlags` (function, line 273) `def expectedFailureIfKernelReturnsInvalidFlags()`
  - `compare_kernel_version` (function, line 289) `def compare_kernel_version(min_kernel_version)`
  - `copy_network_unit` (function, line 305) `def copy_network_unit()`
  - `copy_credential` (function, line 337) `def copy_credential(src, target)`
  - `remove_network_unit` (function, line 342) `def remove_network_unit()`
  - `touch_network_unit` (function, line 359) `def touch_network_unit()`
  - `clear_network_units` (function, line 363) `def clear_network_units()`
  - `copy_networkd_conf_dropin` (function, line 376) `def copy_networkd_conf_dropin()`
  - `remove_networkd_conf_dropin` (function, line 382) `def remove_networkd_conf_dropin()`
  - `clear_networkd_conf_dropins` (function, line 387) `def clear_networkd_conf_dropins()`
  - `setup_systemd_udev_rules` (function, line 390) `def setup_systemd_udev_rules()`
  - `clear_networkd_state_files` (function, line 408) `def clear_networkd_state_files()`
  - `copy_udev_rule` (function, line 411) `def copy_udev_rule()`
  - `remove_udev_rule` (function, line 417) `def remove_udev_rule()`
  - `clear_udev_rules` (function, line 422) `def clear_udev_rules()`
  - `save_active_units` (function, line 425) `def save_active_units()`
  - `restore_active_units` (function, line 443) `def restore_active_units()`
  - `create_unit_dropin` (function, line 480) `def create_unit_dropin(unit, contents)`
  - `create_service_dropin` (function, line 485) `def create_service_dropin(service, command, additional_settings)`
  - `setup_system_units` (function, line 522) `def setup_system_units()`
  - `clear_system_units` (function, line 617) `def clear_system_units()`
  - `link_exists` (function, line 634) `def link_exists()`
  - `link_resolve` (function, line 640) `def link_resolve(link)`
  - `remove_link` (function, line 643) `def remove_link()`
  - `save_existing_links` (function, line 650) `def save_existing_links()`
  - `unmanage_existing_links` (function, line 659) `def unmanage_existing_links()`
  - `flush_links` (function, line 668) `def flush_links()`
  - `flush_nexthops` (function, line 672) `def flush_nexthops()`
  - `save_routes` (function, line 678) `def save_routes()`
  - `flush_routes` (function, line 685) `def flush_routes()`
  - `save_routing_policy_rules` (function, line 701) `def save_routing_policy_rules()`
  - `flush_routing_policy_rules` (function, line 713) `def flush_routing_policy_rules()`
  - `flush_fou_ports` (function, line 731) `def flush_fou_ports()`
  - `flush_l2tp_tunnels` (function, line 739) `def flush_l2tp_tunnels()`
  - `save_timezone` (function, line 761) `def save_timezone()`
  - `restore_timezone` (function, line 769) `def restore_timezone()`
  - `read_link_attr` (function, line 773) `def read_link_attr()`
  - `read_manager_state_file` (function, line 777) `def read_manager_state_file()`
  - `read_link_state_file` (function, line 781) `def read_link_state_file(link)`
  - `read_ip_sysctl_attr` (function, line 787) `def read_ip_sysctl_attr(link, attribute, ipv)`
  - `read_ip_neigh_sysctl_attr` (function, line 791) `def read_ip_neigh_sysctl_attr(link, attribute, ipv)`
  - `read_ipv6_sysctl_attr` (function, line 795) `def read_ipv6_sysctl_attr(link, attribute)`
  - `read_ipv6_neigh_sysctl_attr` (function, line 798) `def read_ipv6_neigh_sysctl_attr(link, attribute)`
  - `read_ipv4_sysctl_attr` (function, line 801) `def read_ipv4_sysctl_attr(link, attribute)`
  - `read_mpls_sysctl_attr` (function, line 804) `def read_mpls_sysctl_attr(link, attribute)`
  - `stop_by_pid_file` (function, line 807) `def stop_by_pid_file(pid_file)`
  - `dnr_v4_instance_data` (function, line 824) `def dnr_v4_instance_data(adn, addrs, prio, alpns, dohpath)`
  - `dnr_v6_instance_data` (function, line 848) `def dnr_v6_instance_data(adn, addrs, prio, alpns, dohpath)`
  - `start_dnsmasq` (function, line 872) `def start_dnsmasq()`
  - `stop_dnsmasq` (function, line 903) `def stop_dnsmasq()`
  - `read_dnsmasq_log_file` (function, line 908) `def read_dnsmasq_log_file()`
  - `start_isc_dhcpd` (function, line 912) `def start_isc_dhcpd(conf_file, ipv, interface)`
  - `stop_isc_dhcpd` (function, line 918) `def stop_isc_dhcpd()`
  - `get_dbus_link_path` (function, line 922) `def get_dbus_link_path(link)`
  - `get_dhcp_client_state` (function, line 933) `def get_dhcp_client_state(link, family)`
  - `get_dhcp4_client_state` (function, line 943) `def get_dhcp4_client_state(link)`
  - `get_dhcp6_client_state` (function, line 946) `def get_dhcp6_client_state(link)`
  - `get_link_description` (function, line 949) `def get_link_description(link)`
  - `start_radvd` (function, line 963) `def start_radvd()`
  - `stop_radvd` (function, line 973) `def stop_radvd()`
  - `radvd_check_config` (function, line 976) `def radvd_check_config(config_file)`
  - `networkd_invocation_id` (function, line 986) `def networkd_invocation_id()`
  - `networkd_pid` (function, line 989) `def networkd_pid()`
  - `read_networkd_log` (function, line 992) `def read_networkd_log(invocation_id, since)`
  - `networkd_is_failed` (function, line 1006) `def networkd_is_failed()`
  - `stop_networkd` (function, line 1009) `def stop_networkd(show_logs, check_failed)`
  - `start_networkd` (function, line 1035) `def start_networkd()`
  - `restart_networkd` (function, line 1041) `def restart_networkd(show_logs)`
  - `networkctl` (function, line 1054) `def networkctl()`
  - `networkctl_status` (function, line 1060) `def networkctl_status()`
  - `networkctl_json` (function, line 1063) `def networkctl_json()`
  - `networkctl_reconfigure` (function, line 1066) `def networkctl_reconfigure()`
  - `networkctl_reload` (function, line 1069) `def networkctl_reload()`
  - `resolvectl` (function, line 1072) `def resolvectl()`
  - `timedatectl` (function, line 1075) `def timedatectl()`
  - `udevadm` (function, line 1078) `def udevadm()`
  - `udevadm_reload` (function, line 1081) `def udevadm_reload()`
  - `udevadm_trigger` (function, line 1084) `def udevadm_trigger()`
  - `setup_common` (function, line 1087) `def setup_common()`
  - `tear_down_common` (function, line 1097) `def tear_down_common()`
  - `setUpModule` (function, line 1137) `def setUpModule()`
  - `tearDownModule` (function, line 1158) `def tearDownModule()`
  - `Utilities` (class, line 1174) `class Utilities`
  - `NetworkctlTests` (class, line 1412) `class NetworkctlTests(TestCase, Utilities)`
  - `NetworkdMatchTests` (class, line 1624) `class NetworkdMatchTests(TestCase, Utilities)`
  - `WaitOnlineTests` (class, line 1682) `class WaitOnlineTests(TestCase, Utilities)`
  - `NetworkdNetDevTests` (class, line 1817) `class NetworkdNetDevTests(TestCase, Utilities)`
  - `NetworkdL2TPTests` (class, line 3452) `class NetworkdL2TPTests(TestCase, Utilities)`
  - `NetworkdNetworkTests` (class, line 3532) `class NetworkdNetworkTests(TestCase, Utilities)`
  - `NetworkdTCTests` (class, line 5588) `class NetworkdTCTests(TestCase, Utilities)`
  - `NetworkdStateFileTests` (class, line 5904) `class NetworkdStateFileTests(TestCase, Utilities)`
  - `NetworkdBondTests` (class, line 6018) `class NetworkdBondTests(TestCase, Utilities)`
  - `NetworkdBridgeTests` (class, line 6155) `class NetworkdBridgeTests(TestCase, Utilities)`
  - `NetworkdSRIOVTests` (class, line 6570) `class NetworkdSRIOVTests(TestCase, Utilities)`
  - `NetworkdLLDPTests` (class, line 6693) `class NetworkdLLDPTests(TestCase, Utilities)`
  - `NetworkdRATests` (class, line 6810) `class NetworkdRATests(TestCase, Utilities)`
  - `NetworkdDHCPServerTests` (class, line 7252) `class NetworkdDHCPServerTests(TestCase, Utilities)`
  - `NetworkdDHCPServerRelayAgentTests` (class, line 7468) `class NetworkdDHCPServerRelayAgentTests(TestCase, Utilities)`
  - `NetworkdDHCPClientTests` (class, line 7503) `class NetworkdDHCPClientTests(TestCase, Utilities)`
  - `NetworkdDHCPPDTests` (class, line 8808) `class NetworkdDHCPPDTests(TestCase, Utilities)`
  - `NetworkdIPv6PrefixTests` (class, line 9351) `class NetworkdIPv6PrefixTests(TestCase, Utilities)`
  - `NetworkdMTUTests` (class, line 9458) `class NetworkdMTUTests(TestCase, Utilities)`
  - `NetworkdSysctlTest` (class, line 9536) `class NetworkdSysctlTest(TestCase, Utilities)`
  - `f` (method, line 175) `def f(func)`
  - `f` (method, line 182) `def f(func)`
  - `f` (method, line 191) `def f(func)`
  - `f` (method, line 199) `def f(func)`
  - `f` (method, line 207) `def f(func)`
  - `f` (method, line 217) `def f(func)`
  - `f` (method, line 228) `def f(func)`
  - `f` (method, line 236) `def f(func)`
  - `f` (method, line 243) `def f(func)`
  - `f` (method, line 254) `def f(func)`
  - `f` (method, line 278) `def f(func)`
  - `rm_unit` (method, line 618) `def rm_unit(name)`
  - `save` (method, line 704) `def save(ipv)`
  - `flush` (method, line 714) `def flush(ipv, saved_rules)`
  - `SvcParam` (class, line 829) `class SvcParam(Enum)`
  - `SvcParam` (class, line 853) `class SvcParam(Enum)`
  - `check_link_exists` (method, line 1177) `def check_link_exists(self)`
  - `check_link_attr` (method, line 1183) `def check_link_attr(self)`
  - `check_bridge_port_attr` (method, line 1186) `def check_bridge_port_attr(self, master, port, attribute, expected, allow_enoent)`
  - `check_ipv4_sysctl_attr` (method, line 1193) `def check_ipv4_sysctl_attr(self, link, attribute, expected)`
  - `check_ipv6_sysctl_attr` (method, line 1196) `def check_ipv6_sysctl_attr(self, link, attribute, expected)`
  - `check_ipv6_neigh_sysctl_attr` (method, line 1199) `def check_ipv6_neigh_sysctl_attr(self, link, attribute, expected)`
  - `check_mpls_sysctl_attr` (method, line 1202) `def check_mpls_sysctl_attr(self, link, attribute, expected)`
  - `wait_links` (method, line 1205) `def wait_links(self)`
  - `wait_activated` (method, line 1213) `def wait_activated(self, link, state, trial)`
  - `wait_operstate` (method, line 1226) `def wait_operstate(self, link, operstate, setup_state, setup_timeout, fail_assert)`
  - `wait_online` (method, line 1258) `def wait_online(self)`
  - `wait_address` (method, line 1311) `def wait_address(self, link, address_regex, scope, ipv, timeout_sec)`
  - `wait_address_dropped` (method, line 1320) `def wait_address_dropped(self, link, address_regex, scope, ipv, timeout_sec)`
  - `wait_route` (method, line 1329) `def wait_route(self, link, route_regex, table, ipv, timeout_sec)`
  - `wait_route_dropped` (method, line 1338) `def wait_route_dropped(self, link, route_regex, table, ipv, timeout_sec)`
  - `check_netlabel` (method, line 1347) `def check_netlabel(self, interface, address, label)`
  - `setup_nftset` (method, line 1359) `def setup_nftset(self, filter_name, filter_type, flags)`
  - `teardown_nftset` (method, line 1370) `def teardown_nftset(self)`
  - `check_nftset` (method, line 1382) `def check_nftset(self, filter_name, contents)`
  - `check_networkd_log` (method, line 1390) `def check_networkd_log(self, contents, since, trial)`
  - `networkctl_check_unit` (method, line 1398) `def networkctl_check_unit(self, ifname, netdev_file, network_file, link_file)`
  - `setUp` (method, line 1414) `def setUp(self)`
  - `tearDown` (method, line 1417) `def tearDown(self)`
  - `test_altname` (method, line 1421) `def test_altname(self)`
  - `test_rename_to_altname` (method, line 1430) `def test_rename_to_altname(self)`
  - `test_reconfigure` (method, line 1440) `def test_reconfigure(self)`
  - `test_renew` (method, line 1485) `def test_renew(self)`
  - `test_up_down` (method, line 1506) `def test_up_down(self)`
  - `test_reload` (method, line 1520) `def test_reload(self)`
  - `test_glob` (method, line 1543) `def test_glob(self)`
  - `test_mtu` (method, line 1569) `def test_mtu(self)`
  - `test_type` (method, line 1578) `def test_type(self)`
  - `test_unit_file` (method, line 1591) `def test_unit_file(self)`
  - `test_delete_links` (method, line 1614) `def test_delete_links(self)`
  - `test_label` (method, line 1621) `def test_label(self)`
  - `setUp` (method, line 1626) `def setUp(self)`
  - `tearDown` (method, line 1629) `def tearDown(self)`
  - `test_match` (method, line 1633) `def test_match(self)`
  - `test_match_udev_property` (method, line 1673) `def test_match_udev_property(self)`
  - `setUp` (method, line 1684) `def setUp(self)`
  - `tearDown` (method, line 1687) `def tearDown(self)`
  - `test_wait_online_any` (method, line 1690) `def test_wait_online_any(self)`
  - `do_test_wait_online_dns` (method, line 1699) `def do_test_wait_online_dns(self, global_dns, fallback_dns, expect_timeout, network_dropin)`
  - `test_wait_online_dns` (method, line 1765) `def test_wait_online_dns(self)`
  - `test_wait_online_dns_global` (method, line 1769) `def test_wait_online_dns_global(self)`
  - `test_wait_online_dns_expect_timeout` (method, line 1783) `def test_wait_online_dns_expect_timeout(self)`
  - `test_wait_online_dns_expect_timeout_global` (method, line 1797) `def test_wait_online_dns_expect_timeout_global(self)`
  - `setUp` (method, line 1819) `def setUp(self)`
  - `tearDown` (method, line 1822) `def tearDown(self)`
  - `test_dropin_and_name_conflict` (method, line 1825) `def test_dropin_and_name_conflict(self)`
  - `test_bareudp` (method, line 1836) `def test_bareudp(self)`
  - `test_batadv` (method, line 1854) `def test_batadv(self)`
  - `test_bridge` (method, line 1869) `def test_bridge(self)`
  - `test_bond` (method, line 1904) `def test_bond(self)`
  - `check_vlan` (method, line 1945) `def check_vlan(self, id, flags)`
  - `test_vlan` (method, line 1980) `def test_vlan(self)`
  - `test_vlan_on_bond` (method, line 2006) `def test_vlan_on_bond(self)`
  - `test_macvtap` (method, line 2024) `def test_macvtap(self)`
  - `test_macvlan` (method, line 2055) `def test_macvlan(self)`
  - `test_ipvlan` (method, line 2110) `def test_ipvlan(self)`
  - `test_hsr` (method, line 2139) `def test_hsr(self)`
  - `test_ipvtap` (method, line 2172) `def test_ipvtap(self)`
  - `test_veth` (method, line 2200) `def test_veth(self)`
  - `check_tuntap` (method, line 2238) `def check_tuntap(self, attached)`
  - `test_tuntap` (method, line 2288) `def test_tuntap(self)`
  - `test_vrf` (method, line 2321) `def test_vrf(self)`
  - `test_vcan` (method, line 2333) `def test_vcan(self)`
  - `test_vxcan` (method, line 2362) `def test_vxcan(self)`
  - `test_wireguard` (method, line 2377) `def test_wireguard(self)`
  - `test_geneve` (method, line 2515) `def test_geneve(self)`
  - `_test_ipip_tunnel` (method, line 2533) `def _test_ipip_tunnel(self, mode)`
  - `test_ipip_tunnel` (method, line 2579) `def test_ipip_tunnel(self)`
  - `test_gre_tunnel` (method, line 2591) `def test_gre_tunnel(self)`
  - `test_ip6gre_tunnel` (method, line 2647) `def test_ip6gre_tunnel(self)`
  - `test_gretap_tunnel` (method, line 2685) `def test_gretap_tunnel(self)`
  - `test_ip6gretap_tunnel` (method, line 2721) `def test_ip6gretap_tunnel(self)`
  - `test_vti_tunnel` (method, line 2747) `def test_vti_tunnel(self)`
  - `test_vti6_tunnel` (method, line 2787) `def test_vti6_tunnel(self)`
  - `_test_ip6tnl_tunnel` (method, line 2820) `def _test_ip6tnl_tunnel(self, mode)`
  - `test_ip6tnl_tunnel` (method, line 2895) `def test_ip6tnl_tunnel(self)`
  - `_test_sit_tunnel` (method, line 2907) `def _test_sit_tunnel(self, mode)`
  - `test_sit_tunnel` (method, line 2958) `def test_sit_tunnel(self)`
  - `test_isatap_tunnel` (method, line 2970) `def test_isatap_tunnel(self)`
  - `test_6rd_tunnel` (method, line 2986) `def test_6rd_tunnel(self)`
  - `test_erspan_tunnel_v0` (method, line 3003) `def test_erspan_tunnel_v0(self)`
  - `test_erspan_tunnel_v1` (method, line 3043) `def test_erspan_tunnel_v1(self)`
  - `test_erspan_tunnel_v2` (method, line 3086) `def test_erspan_tunnel_v2(self)`
  - `test_tunnel_independent` (method, line 3128) `def test_tunnel_independent(self)`
  - `test_tunnel_independent_loopback` (method, line 3135) `def test_tunnel_independent_loopback(self)`
  - `test_xfrm` (method, line 3143) `def test_xfrm(self)`
  - `test_fou` (method, line 3169) `def test_fou(self)`
  - `test_vxlan` (method, line 3206) `def test_vxlan(self)`
  - `test_macsec` (method, line 3278) `def test_macsec(self)`
  - `test_nlmon` (method, line 3312) `def test_nlmon(self)`
  - `test_ifb` (method, line 3324) `def test_ifb(self)`
  - `test_rps_cpu_1` (method, line 3336) `def test_rps_cpu_1(self)`
  - `test_rps_cpu_0_1` (method, line 3348) `def test_rps_cpu_0_1(self)`
  - `test_rps_cpu_multi` (method, line 3360) `def test_rps_cpu_multi(self)`
  - `test_rps_cpu` (method, line 3371) `def test_rps_cpu(self)`
  - `setUp` (method, line 3454) `def setUp(self)`
  - `tearDown` (method, line 3457) `def tearDown(self)`
  - `test_l2tp_udp` (method, line 3461) `def test_l2tp_udp(self)`
  - `test_l2tp_ip` (method, line 3498) `def test_l2tp_ip(self)`
  - `setUp` (method, line 3534) `def setUp(self)`
  - `tearDown` (method, line 3537) `def tearDown(self)`
  - `test_ID_NET_MANAGED_BY` (method, line 3540) `def test_ID_NET_MANAGED_BY(self)`
  - `verify_address_static` (method, line 3551) `def verify_address_static(self, label1, label2, label3, broadcast1, broadcast2, broadcast3, peer1, peer2, peer3, peer4, peer5, peer6, scope1, scope2, deprecated1, deprecated2, deprecated3, deprecated4, route_metric, flag1, flag2, flag3, flag4, ip4_null_16, ip4_null_24, ip6_null_73, ip6_null_74)`
  - `test_address_static` (method, line 3663) `def test_address_static(self)`
  - `test_address_ipv4acd` (method, line 3861) `def test_address_ipv4acd(self)`
  - `test_address_peer_ipv4` (method, line 3887) `def test_address_peer_ipv4(self)`
  - `test_prefix_route` (method, line 3903) `def test_prefix_route(self)`
  - `test_configure_without_carrier` (method, line 3969) `def test_configure_without_carrier(self)`
  - `test_configure_without_carrier_yes_ignore_carrier_loss_no` (method, line 3993) `def test_configure_without_carrier_yes_ignore_carrier_loss_no(self)`
  - `check_routing_policy_rule_test1` (method, line 4021) `def check_routing_policy_rule_test1(self)`
  - `check_routing_policy_rule_dummy98` (method, line 4080) `def check_routing_policy_rule_dummy98(self)`
  - `_test_routing_policy_rule` (method, line 4087) `def _test_routing_policy_rule(self, manage_foreign_routes)`
  - `test_routing_policy_rule` (method, line 4119) `def test_routing_policy_rule(self)`
  - `test_routing_policy_rule_restart_and_reconfigure` (method, line 4131) `def test_routing_policy_rule_restart_and_reconfigure(self)`
  - `test_routing_policy_rule_reconfigure` (method, line 4156) `def test_routing_policy_rule_reconfigure(self)`
  - `test_routing_policy_rule_manual` (method, line 4216) `def test_routing_policy_rule_manual(self)`
  - `test_routing_policy_rule_port_range` (method, line 4256) `def test_routing_policy_rule_port_range(self)`
  - `test_routing_policy_rule_invert` (method, line 4271) `def test_routing_policy_rule_invert(self)`
  - `test_routing_policy_rule_l3mdev` (method, line 4285) `def test_routing_policy_rule_l3mdev(self)`
  - `test_routing_policy_rule_uidrange` (method, line 4296) `def test_routing_policy_rule_uidrange(self)`
  - `_check_route_static` (method, line 4308) `def _check_route_static(self, test1_is_managed)`
  - `_check_unreachable_routes_removed` (method, line 4424) `def _check_unreachable_routes_removed(self)`
  - `_test_route_static` (method, line 4457) `def _test_route_static(self, manage_foreign_routes)`
  - `test_route_static` (method, line 4502) `def test_route_static(self)`
  - `test_route_static_issue_35047` (method, line 4514) `def test_route_static_issue_35047(self)`
  - `test_route_static_issue_37714` (method, line 4554) `def test_route_static_issue_37714(self)`
  - `test_route_via_ipv6` (method, line 4590) `def test_route_via_ipv6(self)`
  - `test_route_static_issue_40106` (method, line 4610) `def test_route_static_issue_40106(self)`
  - `test_route_congctl` (method, line 4652) `def test_route_congctl(self)`
  - `test_route_vrf` (method, line 4671) `def test_route_vrf(self)`
  - `test_gateway_reconfigure` (method, line 4685) `def test_gateway_reconfigure(self)`
  - `test_gateway_clear_routes` (method, line 4705) `def test_gateway_clear_routes(self)`
  - `test_ip_route_ipv6_src_route` (method, line 4720) `def test_ip_route_ipv6_src_route(self)`
  - `test_route_preferred_source_with_existing_address` (method, line 4732) `def test_route_preferred_source_with_existing_address(self)`
  - `test_ip_link_mac_address` (method, line 4751) `def test_ip_link_mac_address(self)`
  - `test_ip_link_unmanaged` (method, line 4760) `def test_ip_link_unmanaged(self)`
  - `test_ipv6_address_label` (method, line 4766) `def test_ipv6_address_label(self)`
  - `test_ipv6_proxy_ndp` (method, line 4777) `def test_ipv6_proxy_ndp(self)`
  - `test_ipv6_neigh_retrans_time` (method, line 4788) `def test_ipv6_neigh_retrans_time(self)`
  - `test_neighbor` (method, line 4838) `def test_neighbor(self)`
  - `test_link_local_addressing` (method, line 4901) `def test_link_local_addressing(self)`
  - `test_link_local_addressing_ipv6ll` (method, line 4932) `def test_link_local_addressing_ipv6ll(self)`
  - `test_sysctl` (method, line 4960) `def test_sysctl(self)`
  - `test_sysctl_disable_ipv6` (method, line 4984) `def test_sysctl_disable_ipv6(self)`
  - `test_sysctl_mpls` (method, line 5033) `def test_sysctl_mpls(self)`
  - `test_bind_carrier` (method, line 5041) `def test_bind_carrier(self)`
  - `_test_activation_policy` (method, line 5115) `def _test_activation_policy(self, interface, test)`
  - `test_activation_policy` (method, line 5154) `def test_activation_policy(self)`
  - `_test_activation_policy_required_for_online` (method, line 5167) `def _test_activation_policy_required_for_online(self, policy, required)`
  - `test_activation_policy_required_for_online` (method, line 5205) `def test_activation_policy_required_for_online(self)`
  - `test_domain` (method, line 5218) `def test_domain(self)`
  - `test_keep_configuration_yes` (method, line 5229) `def test_keep_configuration_yes(self)`
  - `test_keep_configuration_static` (method, line 5247) `def test_keep_configuration_static(self)`
  - `check_keep_configuration_on_restart` (method, line 5267) `def check_keep_configuration_on_restart(self)`
  - `test_keep_configuration_on_restart` (method, line 5287) `def test_keep_configuration_on_restart(self)`
  - `test_keep_untracked_addresses` (method, line 5353) `def test_keep_untracked_addresses(self)`
  - `check_nexthop` (method, line 5378) `def check_nexthop(self, manage_foreign_nexthops, first)`
  - `_test_nexthop` (method, line 5487) `def _test_nexthop(self, manage_foreign_nexthops)`
  - `test_nexthop` (method, line 5576) `def test_nexthop(self)`
  - `setUp` (method, line 5590) `def setUp(self)`
  - `tearDown` (method, line 5593) `def tearDown(self)`
  - `test_qdisc_cake` (method, line 5597) `def test_qdisc_cake(self)`
  - `test_qdisc_codel` (method, line 5632) `def test_qdisc_codel(self)`
  - `test_qdisc_drr` (method, line 5643) `def test_qdisc_drr(self)`
  - `test_qdisc_ets` (method, line 5656) `def test_qdisc_ets(self)`
  - `test_qdisc_fq` (method, line 5670) `def test_qdisc_fq(self)`
  - `test_qdisc_fq_codel` (method, line 5684) `def test_qdisc_fq_codel(self)`
  - `test_qdisc_fq_pie` (method, line 5695) `def test_qdisc_fq_pie(self)`
  - `test_qdisc_gred` (method, line 5707) `def test_qdisc_gred(self)`
  - `test_qdisc_hhf` (method, line 5718) `def test_qdisc_hhf(self)`
  - `test_qdisc_htb_fifo` (method, line 5729) `def test_qdisc_htb_fifo(self)`
  - `test_qdisc_ingress` (method, line 5765) `def test_qdisc_ingress(self)`
  - `test_qdisc_mq` (method, line 5779) `def test_qdisc_mq(self)`
  - `test_qdisc_multiq` (method, line 5789) `def test_qdisc_multiq(self)`
  - `test_qdisc_netem` (method, line 5799) `def test_qdisc_netem(self)`
  - `test_qdisc_pie` (method, line 5816) `def test_qdisc_pie(self)`
  - `test_qdisc_qfq` (method, line 5827) `def test_qdisc_qfq(self)`
  - `test_qdisc_sfb` (method, line 5841) `def test_qdisc_sfb(self)`
  - `test_qdisc_sfq` (method, line 5852) `def test_qdisc_sfq(self)`
  - `test_qdisc_tbf` (method, line 5863) `def test_qdisc_tbf(self)`
  - `test_qdisc_teql` (method, line 5874) `def test_qdisc_teql(self)`
  - `test_qdisc_drop` (method, line 5888) `def test_qdisc_drop(self)`
  - `setUp` (method, line 5906) `def setUp(self)`
  - `tearDown` (method, line 5909) `def tearDown(self)`
  - `test_state_file` (method, line 5912) `def test_state_file(self)`
  - `test_address_state` (method, line 5988) `def test_address_state(self)`
  - `setUp` (method, line 6020) `def setUp(self)`
  - `tearDown` (method, line 6023) `def tearDown(self)`
  - `test_bond_keep_master` (method, line 6026) `def test_bond_keep_master(self)`
  - `test_bond_active_slave` (method, line 6058) `def test_bond_active_slave(self)`
  - `test_bond_primary_slave` (method, line 6082) `def test_bond_primary_slave(self)`
  - `test_bond_operstate` (method, line 6104) `def test_bond_operstate(self)`
  - `setUp` (method, line 6157) `def setUp(self)`
  - `tearDown` (method, line 6160) `def tearDown(self)`
  - `test_bridge_mac_none` (method, line 6163) `def test_bridge_mac_none(self)`
  - `test_bridge_vlan` (method, line 6177) `def test_bridge_vlan(self)`
  - `test_bridge_vlan_issue_20373` (method, line 6290) `def test_bridge_vlan_issue_20373(self)`
  - `test_bridge_mdb` (method, line 6309) `def test_bridge_mdb(self)`
  - `test_bridge_keep_master` (method, line 6329) `def test_bridge_keep_master(self)`
  - `check_bridge_property` (method, line 6359) `def check_bridge_property(self)`
  - `test_bridge_property` (method, line 6405) `def test_bridge_property(self)`
  - `test_bridge_configure_without_carrier` (method, line 6483) `def test_bridge_configure_without_carrier(self)`
  - `test_bridge_ignore_carrier_loss` (method, line 6531) `def test_bridge_ignore_carrier_loss(self)`
  - `test_bridge_ignore_carrier_loss_frequent_loss_and_gain` (method, line 6548) `def test_bridge_ignore_carrier_loss_frequent_loss_and_gain(self)`
  - `setUp` (method, line 6572) `def setUp(self)`
  - `tearDown` (method, line 6575) `def tearDown(self)`
  - `setup_netdevsim` (method, line 6578) `def setup_netdevsim(self, id, num_ports, num_vfs)`
  - `test_sriov` (method, line 6591) `def test_sriov(self)`
  - `test_sriov_udev` (method, line 6608) `def test_sriov_udev(self)`
  - `setUp` (method, line 6695) `def setUp(self)`
  - `tearDown` (method, line 6698) `def tearDown(self)`
  - `test_lldp` (method, line 6701) `def test_lldp(self)`
  - `setUp` (method, line 6812) `def setUp(self)`
  - `tearDown` (method, line 6815) `def tearDown(self)`
  - `test_ipv6_prefix_delegation` (method, line 6818) `def test_ipv6_prefix_delegation(self)`
  - `check_ipv6_token_static` (method, line 6856) `def check_ipv6_token_static(self)`
  - `test_ipv6_token_static` (method, line 6866) `def test_ipv6_token_static(self)`
  - `test_ndisc_redirect` (method, line 6886) `def test_ndisc_redirect(self)`
  - `check_ndisc_mtu` (method, line 6926) `def check_ndisc_mtu(self, mtu)`
  - `test_ndisc_mtu` (method, line 6935) `def test_ndisc_mtu(self)`
  - `test_ipv6_token_prefixstable` (method, line 6964) `def test_ipv6_token_prefixstable(self)`
  - `test_ipv6_token_prefixstable_without_address` (method, line 7002) `def test_ipv6_token_prefixstable_without_address(self)`
  - `test_router_hop_limit` (method, line 7012) `def test_router_hop_limit(self)`
  - `check_router_preference` (method, line 7040) `def check_router_preference(self, suffix, metric_1, preference_1, metric_2, preference_2)`
  - `test_router_preference` (method, line 7061) `def test_router_preference(self)`
  - `_test_ndisc_vs_static_route` (method, line 7137) `def _test_ndisc_vs_static_route(self, manage_foreign_nexthops)`
  - `test_ndisc_vs_static_route` (method, line 7180) `def test_ndisc_vs_static_route(self)`
  - `test_captive_portal` (method, line 7195) `def test_captive_portal(self)`
  - `test_invalid_captive_portal` (method, line 7217) `def test_invalid_captive_portal(self)`
  - `setUp` (method, line 7254) `def setUp(self)`
  - `tearDown` (method, line 7257) `def tearDown(self)`
  - `check_dhcp_server` (method, line 7260) `def check_dhcp_server(self, persist_leases)`
  - `test_dhcp_server` (method, line 7283) `def test_dhcp_server(self)`
  - `test_dhcp_server_persist_leases_no` (method, line 7301) `def test_dhcp_server_persist_leases_no(self)`
  - `test_dhcp_server_persist_leases_runtime` (method, line 7317) `def test_dhcp_server_persist_leases_runtime(self)`
  - `test_dhcp_server_null_server_address` (method, line 7333) `def test_dhcp_server_null_server_address(self)`
  - `test_dhcp_server_with_uplink` (method, line 7378) `def test_dhcp_server_with_uplink(self)`
  - `test_emit_router_timezone` (method, line 7391) `def test_emit_router_timezone(self)`
  - `test_dhcp_server_static_lease_mac_by_network` (method, line 7402) `def test_dhcp_server_static_lease_mac_by_network(self)`
  - `test_dhcp_server_static_lease_mac_by_global` (method, line 7413) `def test_dhcp_server_static_lease_mac_by_global(self)`
  - `test_dhcp_server_static_lease_duid` (method, line 7424) `def test_dhcp_server_static_lease_duid(self)`
  - `test_dhcp_server_static_lease_hostname_simple` (method, line 7434) `def test_dhcp_server_static_lease_hostname_simple(self)`
  - `test_dhcp_server_static_lease_hostname_fqdn` (method, line 7446) `def test_dhcp_server_static_lease_hostname_fqdn(self)`
  - `test_dhcp_server_resolve_hook` (method, line 7458) `def test_dhcp_server_resolve_hook(self)`
  - `setUp` (method, line 7470) `def setUp(self)`
  - `tearDown` (method, line 7473) `def tearDown(self)`
  - `test_relay_agent` (method, line 7476) `def test_relay_agent(self)`
  - `test_relay_agent_on_bridge` (method, line 7491) `def test_relay_agent_on_bridge(self)`
  - `setUp` (method, line 7505) `def setUp(self)`
  - `tearDown` (method, line 7508) `def tearDown(self)`
  - `test_dhcp_client_ipv6_only` (method, line 7511) `def test_dhcp_client_ipv6_only(self)`
  - `test_dhcp_client_ipv6_dbus_status` (method, line 7667) `def test_dhcp_client_ipv6_dbus_status(self)`
  - `test_dhcp_client_ipv6_only_with_custom_client_identifier` (method, line 7724) `def test_dhcp_client_ipv6_only_with_custom_client_identifier(self)`
  - `test_dhcp_client_ipv4_only` (method, line 7748) `def test_dhcp_client_ipv4_only(self)`
  - `_test_dhcp_client_send_release_one` (method, line 7995) `def _test_dhcp_client_send_release_one(self, stop)`
  - `test_dhcp_client_send_release` (method, line 8039) `def test_dhcp_client_send_release(self)`
  - `test_dhcp_client_ipv4_dbus_status` (method, line 8094) `def test_dhcp_client_ipv4_dbus_status(self)`
  - `test_dhcp_client_allow_list` (method, line 8114) `def test_dhcp_client_allow_list(self)`
  - `test_dhcp_client_rapid_commit` (method, line 8137) `def test_dhcp_client_rapid_commit(self)`
  - `check_bootp_client` (method, line 8156) `def check_bootp_client(self, check_log)`
  - `test_bootp_client` (method, line 8175) `def test_bootp_client(self)`
  - `test_dhcp_client_ipv6_only_mode_without_ipv6_connectivity` (method, line 8212) `def test_dhcp_client_ipv6_only_mode_without_ipv6_connectivity(self)`
  - `test_dhcp_client_ipv4_use_routes_gateway` (method, line 8224) `def test_dhcp_client_ipv4_use_routes_gateway(self)`
  - `_test_dhcp_client_ipv4_use_routes_gateway` (method, line 8236) `def _test_dhcp_client_ipv4_use_routes_gateway(self, use_routes, use_gateway, dns_and_ntp_routes, classless)`
  - `test_dhcp_client_settings_anonymize` (method, line 8318) `def test_dhcp_client_settings_anonymize(self)`
  - `test_dhcp_keep_configuration_dynamic` (method, line 8332) `def test_dhcp_keep_configuration_dynamic(self)`
  - `test_dhcp_keep_configuration_dynamic_on_stop` (method, line 8379) `def test_dhcp_keep_configuration_dynamic_on_stop(self)`
  - `test_dhcp_client_reuse_address_as_static` (method, line 8406) `def test_dhcp_client_reuse_address_as_static(self)`
  - `test_dhcp_client_vrf` (method, line 8442) `def test_dhcp_client_vrf(self)`
  - `test_dhcp_client_gateway_onlink_implicit` (method, line 8485) `def test_dhcp_client_gateway_onlink_implicit(self)`
  - `test_dhcp_client_with_ipv4ll` (method, line 8504) `def test_dhcp_client_with_ipv4ll(self)`
  - `test_dhcp_client_use_dns` (method, line 8539) `def test_dhcp_client_use_dns(self)`
  - `test_dhcp_client_default_use_domains` (method, line 8586) `def test_dhcp_client_default_use_domains(self)`
  - `test_dhcp_client_use_dnr` (method, line 8634) `def test_dhcp_client_use_dnr(self)`
  - `test_dhcp_client_use_sip` (method, line 8686) `def test_dhcp_client_use_sip(self)`
  - `test_dhcp_client_use_captive_portal` (method, line 8732) `def test_dhcp_client_use_captive_portal(self)`
  - `test_dhcp_client_reject_captive_portal` (method, line 8772) `def test_dhcp_client_reject_captive_portal(self)`
  - `setUp` (method, line 8810) `def setUp(self)`
  - `tearDown` (method, line 8813) `def tearDown(self)`
  - `check_dhcp6_prefix` (method, line 8816) `def check_dhcp6_prefix(self, link)`
  - `test_dhcp6pd_no_address` (method, line 8837) `def test_dhcp6pd_no_address(self)`
  - `test_dhcp6pd_no_assign` (method, line 8859) `def test_dhcp6pd_no_assign(self)`
  - `test_dhcp6pd` (method, line 8882) `def test_dhcp6pd(self)`
  - `verify_dhcp4_6rd` (method, line 9092) `def verify_dhcp4_6rd(self, tunnel_name, address_prefix, address_prefix_re, border_router)`
  - `test_dhcp4_6rd` (method, line 9271) `def test_dhcp4_6rd(self)`
  - `setUp` (method, line 9353) `def setUp(self)`
  - `tearDown` (method, line 9356) `def tearDown(self)`
  - `test_ipv6_route_prefix` (method, line 9359) `def test_ipv6_route_prefix(self)`
  - `test_ipv6_route_prefix_deny_list` (method, line 9418) `def test_ipv6_route_prefix_deny_list(self)`
  - `setUp` (method, line 9460) `def setUp(self)`
  - `tearDown` (method, line 9463) `def tearDown(self)`
  - `check_mtu` (method, line 9466) `def check_mtu(self, mtu, ipv6_mtu, reset)`
  - `reset_check_mtu` (method, line 9485) `def reset_check_mtu(self, mtu, ipv6_mtu)`
  - `test_mtu_network` (method, line 9497) `def test_mtu_network(self)`
  - `test_mtu_netdev` (method, line 9501) `def test_mtu_netdev(self)`
  - `test_mtu_link` (method, line 9506) `def test_mtu_link(self)`
  - `test_ipv6_mtu` (method, line 9511) `def test_ipv6_mtu(self)`
  - `test_ipv6_mtu_toolarge` (method, line 9516) `def test_ipv6_mtu_toolarge(self)`
  - `test_mtu_network_ipv6_mtu` (method, line 9521) `def test_mtu_network_ipv6_mtu(self)`
  - `test_mtu_netdev_ipv6_mtu` (method, line 9526) `def test_mtu_netdev_ipv6_mtu(self)`
  - `test_mtu_link_ipv6_mtu` (method, line 9531) `def test_mtu_link_ipv6_mtu(self)`
  - `setUp` (method, line 9538) `def setUp(self)`
  - `tearDown` (method, line 9541) `def tearDown(self)`
  - `test_sysctl_monitor` (method, line 9545) `def test_sysctl_monitor(self)`
  - `finalize` (method, line 255) `def finalize(func, supported)`
  - `check` (method, line 1486) `def check()`
  - `radvd_write_config` (method, line 7218) `def radvd_write_config(captive_portal_uri)`
  - `check` (method, line 8540) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8587) `def check(self, common, ipv4, ipv6)`
  - `check` (method, line 8635) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8687) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8733) `def check(self, ipv4, ipv6, needs_reconfigure)`
  - `check` (method, line 8773) `def check(self, ipv4, ipv6)`
  - `get_dhcp_6rd_prefix` (method, line 9272) `def get_dhcp_6rd_prefix(link)`

## test/test-path-util/script.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/chromiumos/gen_autosuspend_rules.py
- Layer: business_logic
- Doc: SPDX-License-Identifier: BSD-3-Clause -*- coding: utf-8 -*-  Copyright 2017 The Chromium OS Authors. All rights reserved
- Language: py
- Symbols:
  - `main` (function, line 389) `def main()`
- Imported by: `tools/make-autosuspend-rules.py`

## xorg/50-systemd-user.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  This file is part of systemd.  systemd is free software; you can redistribut
- Language: sh
