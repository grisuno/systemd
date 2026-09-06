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

## src/ssh-generator/ssh-issue.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 31) `static int help(void)`
  - `parse_argv` (function, line 55) `static int parse_argv(int argc, char *argv[])`
  - `acquire_cid` (function, line 121) `static int acquire_cid(unsigned *ret_cid)`
  - `run` (function, line 143) `static int run(int argc, char* argv[])`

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
  - `HEADER_READ_TIMEOUT_USEC` (macro, line 20)

## src/ssh-generator/ssh-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `vsock_open_or_warn` (function, line 10) `int vsock_open_or_warn(int *ret)`
  - `vsock_get_local_cid_or_warn` (function, line 25) `int vsock_get_local_cid_or_warn(unsigned *ret)`

## src/ssh-generator/ssh-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
