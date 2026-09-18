# Subsystem: vmspawn

## src/vmspawn/test-vmspawn-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_ESCAPE_QEMU_VALUE_CHECK` (function, line 17) `_ESCAPE_QEMU_VALUE_CHECK(str, correct, conf##__COUNTER__)

TEST(escape_qemu_value)`
  - `_ESCAPE_QEMU_VALUE_CHECK` (macro, line 8) `#define _ESCAPE_QEMU_VALUE_CHECK(str, correct, varname)`
  - `ESCAPE_QEMU_VALUE_CHECK` (macro, line 16) `#define ESCAPE_QEMU_VALUE_CHECK(str, correct)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/shared/tests.h`, `src/vmspawn/vmspawn-util.h`

## src/vmspawn/vmspawn-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `runtime_mount_done` (function, line 10) `void runtime_mount_done(RuntimeMount *mount)`
  - `runtime_mount_context_done` (function, line 17) `void runtime_mount_context_done(RuntimeMountContext *ctx)`
  - `runtime_mount_parse` (function, line 26) `int runtime_mount_parse(RuntimeMountContext *ctx, const char *s, bool read_only)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/vmspawn/vmspawn-mount.h`

## src/vmspawn/vmspawn-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RuntimeMount` (struct, line 6)
  - `RuntimeMountContext` (struct, line 14)
  - `read_only` (type_alias, line 5) `typedef struct RuntimeMount { bool read_only;`
  - `runtime_mount_done` (function, line 19) `void runtime_mount_done(RuntimeMount *mount);`
  - `runtime_mount_context_done` (function, line 20) `void runtime_mount_context_done(RuntimeMountContext *ctx);`
  - `runtime_mount_parse` (function, line 21) `int runtime_mount_parse(RuntimeMountContext *ctx, const char *s, bool read_only);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-register.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `register_machine` (function, line 23) `int register_machine(
                sd_bus *bus,
                const char *machine_name,
    ...`
  - `unregister_machine` (function, line 93) `int unregister_machine(sd_bus *bus, const char *machine_name)`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-locator.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`, `src/vmspawn/vmspawn-register.h`

## src/vmspawn/vmspawn-register.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `register_machine` (function, line 6) `int register_machine( sd_bus *bus, const char *machine_name, sd_id128_t uuid, const char *service, const PidRef *pidref, const char *directory, unsigned cid, const char *address, const char *key_path,`
  - `unregister_machine` (function, line 19) `int unregister_machine(sd_bus *bus, const char *machine_name);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `append_controller_property` (function, line 18) `static int append_controller_property(sd_bus *bus, sd_bus_message *m)`
  - `allocate_scope` (function, line 36) `int allocate_scope(
                sd_bus *bus,
                const char *machine_name,
      ...`
  - `FOREACH_ARRAY` (function, line 84) `FOREACH_ARRAY(aux, auxiliary, n_auxiliary)`
  - `terminate_scope` (function, line 155) `int terminate_scope(sd_bus *bus, const char *scope)`
- Depends on: `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/systemd/sd-bus.h`, `src/vmspawn/vmspawn-scope.h`

## src/vmspawn/vmspawn-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketServicePair` (struct, line 6)
  - `socket_service_pair_done` (function, line 15) `void socket_service_pair_done(SocketServicePair *p);`
  - `allocate_scope` (function, line 17) `int allocate_scope( sd_bus *bus, const char *machine_name, const PidRef *pid, sd_event_source **auxiliary, size_t n_auxiliary, const char *scope, const char *slice, char **properties, bool allow_pidfd`
  - `terminate_scope` (function, line 28) `int terminate_scope(sd_bus *bus, const char *scope);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extra_drive_context_done` (function, line 21) `void extra_drive_context_done(ExtraDriveContext *ctx)`
- Depends on: `src/basic/string-table.h`, `src/vmspawn/vmspawn-settings.h`

## src/vmspawn/vmspawn-settings.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExtraDrive` (struct, line 21)
  - `ExtraDriveContext` (struct, line 27)
  - `ImageFormat` (enum, line 6)
  - `DiskType` (enum, line 13)
  - `ConsoleMode` (enum, line 34)
  - `SettingsMask` (enum, line 44)
  - `extra_drive_context_done` (function, line 32) `void extra_drive_context_done(ExtraDriveContext *ctx);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-settings.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FirmwareData` (struct, line 111)
  - `native_arch_as_qemu` (function, line 45) `static int native_arch_as_qemu(const char **ret)`
  - `ovmf_config_free` (function, line 56) `OvmfConfig* ovmf_config_free(OvmfConfig *config)`
  - `qemu_check_kvm_support` (function, line 69) `int qemu_check_kvm_support(void)`
  - `qemu_check_vsock_support` (function, line 84) `int qemu_check_vsock_support(void)`
  - `firmware_data_supports_sb` (function, line 120) `static bool firmware_data_supports_sb(const FirmwareData *fwd)`
  - `firmware_data_free` (function, line 126) `static FirmwareData* firmware_data_free(FirmwareData *fwd)`
  - `firmware_executable` (function, line 141) `static int firmware_executable(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `firmware_nvram_template` (function, line 151) `static int firmware_nvram_template(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t...`
  - `firmware_mapping` (function, line 161) `static int firmware_mapping(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `target_architecture` (function, line 172) `static int target_architecture(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 183) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `get_firmware_search_dirs` (function, line 198) `static int get_firmware_search_dirs(char ***ret)`
  - `list_ovmf_config` (function, line 224) `int list_ovmf_config(char ***ret)`
  - `load_firmware_data` (function, line 246) `static int load_firmware_data(const char *path, FirmwareData **ret)`
  - `ovmf_config_make` (function, line 286) `static int ovmf_config_make(FirmwareData *fwd, OvmfConfig **ret)`
  - `load_ovmf_config` (function, line 307) `int load_ovmf_config(const char *path, OvmfConfig **ret)`
  - `find_ovmf_config` (function, line 321) `int find_ovmf_config(int search_sb, OvmfConfig **ret)`
  - `STRV_FOREACH` (function, line 345) `STRV_FOREACH(file, conf_files)`
  - `find_qemu_binary` (function, line 387) `int find_qemu_binary(char **ret_qemu_binary)`
  - `FOREACH_STRING` (function, line 398) `FOREACH_STRING(s, "qemu", "qemu-kvm")`
  - `vsock_fix_child_cid` (function, line 419) `int vsock_fix_child_cid(int vhost_device_fd, unsigned *machine_cid, const char *machine)`
  - `escape_qemu_value` (function, line 486) `char* escape_qemu_value(const char *s)`
  - `it` (function, line 87) `* device driver is behind it (this is a common case since systemd-tmpfiles creates * the device node on boot, typically). * * Hence we open() the path to see if there's actually something behind. * * `
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/systemd/sd-json.h`, `src/vmspawn/vmspawn-util.h`

## src/vmspawn/vmspawn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OvmfConfig` (struct, line 52)
  - `NetworkStack` (enum, line 71)
  - `ovmf_config_format` (function, line 60) `static inline const char* ovmf_config_format(const OvmfConfig *c)`
  - `ovmf_config_vars_format` (function, line 64) `static inline const char* ovmf_config_vars_format(const OvmfConfig *c)`
  - `ovmf_config_free` (function, line 68) `OvmfConfig* ovmf_config_free(OvmfConfig *ovmf_config);`
  - `qemu_check_kvm_support` (function, line 87) `int qemu_check_kvm_support(void);`
  - `qemu_check_vsock_support` (function, line 88) `int qemu_check_vsock_support(void);`
  - `list_ovmf_config` (function, line 89) `int list_ovmf_config(char ***ret);`
  - `load_ovmf_config` (function, line 90) `int load_ovmf_config(const char *path, OvmfConfig **ret);`
  - `find_ovmf_config` (function, line 91) `int find_ovmf_config(int search_sb, OvmfConfig **ret);`
  - `find_qemu_binary` (function, line 92) `int find_qemu_binary(char **ret_qemu_binary);`
  - `vsock_fix_child_cid` (function, line 93) `int vsock_fix_child_cid(int vhost_device_fd, unsigned *machine_cid, const char *machine);`
  - `escape_qemu_value` (function, line 95) `char* escape_qemu_value(const char *s);`
  - `ARCHITECTURE_SUPPORTS_SMBIOS` (macro, line 7) `#  define ARCHITECTURE_SUPPORTS_SMBIOS`
  - `ARCHITECTURE_SUPPORTS_SMBIOS` (macro, line 9) `#  define ARCHITECTURE_SUPPORTS_SMBIOS`
  - `ARCHITECTURE_SUPPORTS_VMGENID` (macro, line 13) `# define ARCHITECTURE_SUPPORTS_VMGENID`
  - `ARCHITECTURE_SUPPORTS_VMGENID` (macro, line 15) `# define ARCHITECTURE_SUPPORTS_VMGENID`
  - `ARCHITECTURE_SUPPORTS_TPM` (macro, line 19) `#  define ARCHITECTURE_SUPPORTS_TPM`
  - `ARCHITECTURE_SUPPORTS_TPM` (macro, line 21) `#  define ARCHITECTURE_SUPPORTS_TPM`
  - `ARCHITECTURE_SUPPORTS_SMM` (macro, line 25) `#  define ARCHITECTURE_SUPPORTS_SMM`
  - `ARCHITECTURE_SUPPORTS_SMM` (macro, line 27) `#  define ARCHITECTURE_SUPPORTS_SMM`
  - `ARCHITECTURE_SUPPORTS_HPET` (macro, line 31) `#  define ARCHITECTURE_SUPPORTS_HPET`
  - `ARCHITECTURE_SUPPORTS_HPET` (macro, line 33) `#  define ARCHITECTURE_SUPPORTS_HPET`
  - `QEMU_MACHINE_TYPE` (macro, line 37) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 39) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 41) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 43) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 45) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 47) `#  define QEMU_MACHINE_TYPE`
  - `QEMU_MACHINE_TYPE` (macro, line 49) `#  define QEMU_MACHINE_TYPE`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/test-vmspawn-util.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SSHInfo` (struct, line 105)
  - `ShutdownInfo` (struct, line 111)
  - `NotifyConnectionData` (struct, line 930)
  - `StateMode` (enum, line 97)
  - `cid` (type_alias, line 104) `typedef struct SSHInfo { unsigned cid;`
  - `buffer` (type_alias, line 929) `typedef struct NotifyConnectionData { char buffer[NOTIFY_BUFFER_MAX+1];`
  - `help` (function, line 189) `static int help(void)`
  - `parse_environment` (function, line 290) `static int parse_environment(void)`
  - `parse_argv` (function, line 304) `static int parse_argv(int argc, char *argv[])`
  - `open_vsock` (function, line 910) `static int open_vsock(void)`
  - `read_vsock_notify` (function, line 936) `static int read_vsock_notify(NotifyConnectionData *d, int fd)`
  - `vmspawn_dispatch_notify_fd` (function, line 1000) `static int vmspawn_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `vmspawn_dispatch_vsock_connections` (function, line 1026) `static int vmspawn_dispatch_vsock_connections(sd_event_source *source, int fd, uint32_t revents, ...`
  - `setup_notify_parent` (function, line 1085) `static int setup_notify_parent(sd_event *event, int fd, int *exit_status, sd_event_source **ret_n...`
  - `bus_open_in_machine` (function, line 1102) `static int bus_open_in_machine(sd_bus **ret, unsigned cid, unsigned port, const char *private_key...`
  - `shutdown_vm_graceful` (function, line 1152) `static int shutdown_vm_graceful(sd_event_source *s, const struct signalfd_siginfo *si, void *user...`
  - `on_child_exit` (function, line 1216) `static int on_child_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `cmdline_add_vsock` (function, line 1250) `static int cmdline_add_vsock(char ***cmdline, int vsock_fd)`
  - `cmdline_add_kernel_cmdline` (function, line 1272) `static int cmdline_add_kernel_cmdline(char ***cmdline, const char *kernel, const char *smbios_dir)`
  - `FOREACH_STRING` (function, line 1293) `FOREACH_STRING(id, "io.systemd.stub.kernel-cmdline-extra", "io.systemd.boot.kernel-cmdline-extra")`
  - `cmdline_add_smbios11` (function, line 1316) `static int cmdline_add_smbios11(char ***cmdline, const char* smbios_dir)`
  - `STRV_FOREACH` (function, line 1329) `STRV_FOREACH(i, arg_smbios11)`
  - `start_tpm` (function, line 1354) `static int start_tpm(
                const char *scope,
                const char *swtpm,
     ...`
  - `start_systemd_journal_remote` (function, line 1424) `static int start_systemd_journal_remote(
                const char *scope,
                unsig...`
  - `discover_root` (function, line 1475) `static int discover_root(char **ret)`
  - `find_virtiofsd` (function, line 1507) `static int find_virtiofsd(char **ret)`
  - `FOREACH_STRING` (function, line 1518) `FOREACH_STRING(file, "/usr/libexec/virtiofsd", "/usr/lib/virtiofsd")`
  - `start_virtiofsd` (function, line 1538) `static int start_virtiofsd(
                const char *scope,
                const char *direct...`
  - `bind_user_setup` (function, line 1683) `static int bind_user_setup(
                const MachineBindUserContext *context,
              ...`
  - `FOREACH_ARRAY` (function, line 1696) `FOREACH_ARRAY(bind_user, context->data, context->n_data)`
  - `kernel_cmdline_maybe_append_root` (function, line 1742) `static int kernel_cmdline_maybe_append_root(void)`
  - `discover_boot_entry` (function, line 1764) `static int discover_boot_entry(const char *root, char **ret_linux, char ***ret_initrds)`
  - `STRV_FOREACH` (function, line 1827) `STRV_FOREACH(initrd, boot_entry->initrd)`
  - `merge_initrds` (function, line 1845) `static int merge_initrds(char **ret)`
  - `STRV_FOREACH` (function, line 1860) `STRV_FOREACH(i, arg_initrds)`
  - `generate_ssh_keypair` (function, line 1887) `static int generate_ssh_keypair(const char *key_path, const char *key_type)`
  - `grow_image` (function, line 1933) `static int grow_image(const char *path, uint64_t size)`
  - `on_request_stop` (function, line 1974) `static int on_request_stop(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `make_sidecar_path` (function, line 1983) `static int make_sidecar_path(const char *suffix, char **ret)`
  - `disk_serial` (function, line 2012) `static int disk_serial(const char *filename, size_t max_len, char **ret)`
  - `run_virtual_machine` (function, line 2032) `static int run_virtual_machine(int kvm_device_fd, int vhost_device_fd)`
  - `FOREACH_ARRAY` (function, line 2710) `FOREACH_ARRAY(drive, arg_extra_drives.drives, arg_extra_drives.n_drives)`
  - `determine_names` (function, line 3336) `static int determine_names(void)`
  - `verify_arguments` (function, line 3404) `static int verify_arguments(void)`
  - `run` (function, line 3411) `static int run(int argc, char *argv[])`
  - `VM_TAP_HASH_KEY` (macro, line 93) `#define VM_TAP_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bootspec.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/fork-notify.h`, `src/shared/gpt.h`, `src/shared/group-record.h`, `src/shared/hostname-setup.h`, `src/shared/machine-bind-user.h`, `src/shared/machine-credential.h`, `src/shared/main-func.h`, `src/shared/netif-util.h`, `src/shared/nsresource.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/shared/rm-rf.h`, `src/shared/snapshot-util.h`, `src/shared/swtpm-util.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-varlink.h`, `src/vmspawn/vmspawn-mount.h`, `src/vmspawn/vmspawn-register.h`, `src/vmspawn/vmspawn-scope.h`, `src/vmspawn/vmspawn-settings.h`, `src/vmspawn/vmspawn-util.h`
