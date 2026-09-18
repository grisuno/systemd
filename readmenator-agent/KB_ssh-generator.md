# Subsystem: ssh-generator

## src/ssh-generator/ssh-generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 41) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `make_sshd_template_unit` (function, line 76) `static int make_sshd_template_unit(
                const char *dest,
                const char ...`
  - `write_socket_unit` (function, line 135) `static int write_socket_unit(
                const char *dest,
                const char *unit,...`
  - `add_vsock_socket` (function, line 197) `static int add_vsock_socket(
                const char *dest,
                const char *sshd_b...`
  - `add_local_unix_socket` (function, line 252) `static int add_local_unix_socket(
                const char *dest,
                const char *s...`
  - `add_export_unix_socket` (function, line 288) `static int add_export_unix_socket(
                const char *dest,
                const char *...`
  - `add_extra_sockets` (function, line 346) `static int add_extra_sockets(
                const char *dest,
                const char *sshd_...`
  - `STRV_FOREACH` (function, line 359) `STRV_FOREACH(i, arg_listen_extra)`
  - `parse_credentials` (function, line 396) `static int parse_credentials(void)`
  - `run` (function, line 443) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/socket-util.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/creds-util.h`, `src/shared/generator.h`, `src/shared/install.h`, `src/shared/socket-netlink.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-issue.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 32) `static int help(void)`
  - `parse_argv` (function, line 56) `static int parse_argv(int argc, char *argv[])`
  - `acquire_cid` (function, line 122) `static int acquire_cid(unsigned *ret_cid)`
  - `run` (function, line 144) `static int run(int argc, char* argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/string-util.h`, `src/basic/tmpfile-util.h`, `src/basic/virt.h`, `src/include/musl/getopt.h`, `src/shared/main-func.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-proxy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `process_vsock_cid` (function, line 23) `static int process_vsock_cid(unsigned cid, const char *port)`
  - `process_vsock_string` (function, line 54) `static int process_vsock_string(const char *host, const char *port)`
  - `process_unix` (function, line 71) `static int process_unix(const char *path)`
  - `skip_ok_port_res` (function, line 102) `static int skip_ok_port_res(int fd, const char *path, const char *port)`
  - `process_vsock_mux` (function, line 221) `static int process_vsock_mux(const char *path, const char *port)`
  - `fetch_machine` (function, line 269) `static int fetch_machine(const char *machine, RuntimeScope scope, sd_json_variant **ret)`
  - `process_machine` (function, line 310) `static int process_machine(const char *machine, const char *port)`
  - `startswith_sep` (function, line 378) `static char *startswith_sep(const char *s, const char *prefix)`
  - `run` (function, line 387) `static int run(int argc, char* argv[])`
  - `HEADER_READ_TIMEOUT_USEC` (macro, line 21) `#define HEADER_READ_TIMEOUT_USEC`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/main-func.h`, `src/systemd/sd-varlink.h`

## src/ssh-generator/ssh-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vsock_open_or_warn` (function, line 11) `int vsock_open_or_warn(int *ret)`
  - `vsock_get_local_cid_or_warn` (function, line 26) `int vsock_get_local_cid_or_warn(unsigned *ret)`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/socket-util.h`, `src/include/override/sys/socket.h`, `src/ssh-generator/ssh-util.h`

## src/ssh-generator/ssh-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vsock_open_or_warn` (function, line 3) `int vsock_open_or_warn(int *ret);`
  - `vsock_get_local_cid_or_warn` (function, line 4) `int vsock_get_local_cid_or_warn(unsigned *ret);`
- Imported by: `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-util.c`
