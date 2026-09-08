# Subsystem: ssh-generator

## src/ssh-generator/ssh-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 40) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `make_sshd_template_unit` (function, line 75) `static int make_sshd_template_unit(
                const char *dest,
                const char ...`
  - `write_socket_unit` (function, line 134) `static int write_socket_unit(
                const char *dest,
                const char *unit,...`
  - `add_vsock_socket` (function, line 196) `static int add_vsock_socket(
                const char *dest,
                const char *sshd_b...`
  - `add_local_unix_socket` (function, line 251) `static int add_local_unix_socket(
                const char *dest,
                const char *s...`
  - `add_export_unix_socket` (function, line 287) `static int add_export_unix_socket(
                const char *dest,
                const char *...`
  - `add_extra_sockets` (function, line 345) `static int add_extra_sockets(
                const char *dest,
                const char *sshd_...`
  - `STRV_FOREACH` (function, line 358) `STRV_FOREACH(i, arg_listen_extra)`
  - `parse_credentials` (function, line 395) `static int parse_credentials(void)`
  - `run` (function, line 442) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 38) `STATIC_DESTRUCTOR_REGISTER(arg_listen_extra, strv_freep);`
  - `assert` (function, line 43) `assert(key);`
  - `generator_add_symlink` (function, line 127) `return generator_add_symlink( dest, template, /* dep_type= */ NULL, *generated_sshd_template_unit);`
  - `fprintf` (function, line 158) `fprintf(f, "[Unit]\n" "Description=OpenSSH Server Socket (systemd-ssh-generator, %s)\n" "Documentation=man:systemd-ssh-generator(8)\n", comment);`
  - `log_debug` (function, line 213) `log_debug("Not running in a VM, not listening on AF_VSOCK.");`
  - `log_error_errno` (function, line 317) `return log_error_errno(errno, "Unable to check if /run/host/unix-export exists: %m");`
  - `log_warning_errno` (function, line 427) `log_warning_errno(r, "Failed to parse systemd.ssh_listen= expression, ignoring: %s", item);`
  - `strv_sort_uniq` (function, line 453) `strv_sort_uniq(arg_listen_extra);`
  - `RET_GATHER` (function, line 484) `RET_GATHER(r, add_extra_sockets(dest, sshd_binary, found_sshd_template_unit, &generated_sshd_template_unit));`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 494) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/creds-util.h`, `src/shared/generator.h`, `src/shared/install.h`, `src/shared/socket-netlink.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-issue.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 31) `static int help(void)`
  - `parse_argv` (function, line 55) `static int parse_argv(int argc, char *argv[])`
  - `acquire_cid` (function, line 121) `static int acquire_cid(unsigned *ret_cid)`
  - `run` (function, line 143) `static int run(int argc, char* argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 29) `STATIC_DESTRUCTOR_REGISTER(arg_issue_path, freep);`
  - `printf` (function, line 39) `printf("%s [OPTIONS...] --make-vsock\n" "%s [OPTIONS...] --rm-vsock\n" "\n%sCreate ssh /run/issue.d/ file reporting VSOCK address.%s\n\n" " -h --help Show this help\n" " --version Show package version`
  - `assert` (function, line 75) `assert(argc >= 0);`
  - `version` (function, line 85) `case ARG_VERSION: return version();`
  - `log_debug` (function, line 132) `log_debug("Not running in a VM, not creating issue file.");`
  - `vsock_get_local_cid_or_warn` (function, line 140) `return vsock_get_local_cid_or_warn(ret_cid);`
  - `log_setup` (function, line 146) `log_setup();`
  - `fprintf` (function, line 181) `fprintf(out, "Try contacting this VM's SSH server via 'ssh vsock%%%u' from host.\n" "\n", cid);`
  - `log_debug_errno` (function, line 203) `log_debug_errno(errno, "File '%s' does not exist, no operation executed.", arg_issue_path);`
  - `log_notice` (function, line 208) `log_notice("STDOUT selected for issue file, not removing.");`
  - `assert_not_reached` (function, line 211) `default: assert_not_reached();`
  - `DEFINE_MAIN_FUNCTION` (function, line 218) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-proxy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_vsock_cid` (function, line 22) `static int process_vsock_cid(unsigned cid, const char *port)`
  - `process_vsock_string` (function, line 53) `static int process_vsock_string(const char *host, const char *port)`
  - `process_unix` (function, line 70) `static int process_unix(const char *path)`
  - `skip_ok_port_res` (function, line 101) `static int skip_ok_port_res(int fd, const char *path, const char *port)`
  - `process_vsock_mux` (function, line 220) `static int process_vsock_mux(const char *path, const char *port)`
  - `fetch_machine` (function, line 268) `static int fetch_machine(const char *machine, RuntimeScope scope, sd_json_variant **ret)`
  - `process_machine` (function, line 309) `static int process_machine(const char *machine, const char *port)`
  - `startswith_sep` (function, line 377) `static char *startswith_sep(const char *s, const char *prefix)`
  - `run` (function, line 386) `static int run(int argc, char* argv[])`
  - `assert` (function, line 25) `assert(cid != VMADDR_CID_ANY);`
  - `log_debug` (function, line 49) `log_debug("Successfully sent AF_VSOCK socket via STDOUT.");`
  - `log_error_errno` (function, line 136) `return log_error_errno(SYNTHETIC_ERRNO(EIO), "Received too many bytes while waiting for OK PORT response from %s", path);`
  - `recv` (function, line 144) `does not work on unix sockets with recv(..., MSG_PEEK). Also poll() does not help here, because poll() returns readable as long as there is any data in the socket buffer for unix sockets, not respecti`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 292) `SD_JSON_BUILD_PAIR_STRING("name", machine));`
  - `log_setup` (function, line 388) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 414) `DEFINE_MAIN_FUNCTION(run);`
  - `HEADER_READ_TIMEOUT_USEC` (macro, line 20) `#define HEADER_READ_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/main-func.h`, `src/systemd/sd-varlink.h`

## src/ssh-generator/ssh-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vsock_open_or_warn` (function, line 10) `int vsock_open_or_warn(int *ret)`
  - `vsock_get_local_cid_or_warn` (function, line 25) `int vsock_get_local_cid_or_warn(unsigned *ret)`
  - `close` (function, line 20) `else close(fd);`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/include/override/sys/socket.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vsock_open_or_warn` (function, line 2) `int vsock_open_or_warn(int *ret);`
  - `vsock_get_local_cid_or_warn` (function, line 4) `int vsock_get_local_cid_or_warn(unsigned *ret);`
- Imported by: `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-util.c`
