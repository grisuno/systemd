# Subsystem: vmspawn

## src/vmspawn/test-vmspawn-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_ESCAPE_QEMU_VALUE_CHECK` (function, line 17) `_ESCAPE_QEMU_VALUE_CHECK(str, correct, conf##__COUNTER__)

TEST(escape_qemu_value)`
  - `assert` (function, line 12) `assert(varname);`
  - `assert_se` (function, line 13) `assert_se(streq(varname, correct));`
  - `ESCAPE_QEMU_VALUE_CHECK` (function, line 20) `ESCAPE_QEMU_VALUE_CHECK("abcde", "abcde");`
  - `DEFINE_TEST_MAIN` (function, line 25) `DEFINE_TEST_MAIN(LOG_INFO);`
  - `_ESCAPE_QEMU_VALUE_CHECK` (macro, line 7) `#define _ESCAPE_QEMU_VALUE_CHECK(str, correct, varname)`
  - `ESCAPE_QEMU_VALUE_CHECK` (macro, line 15) `#define ESCAPE_QEMU_VALUE_CHECK(str, correct)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/shared/tests.h`, `src/vmspawn/vmspawn-util.h`

## src/vmspawn/vmspawn-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `runtime_mount_done` (function, line 9) `void runtime_mount_done(RuntimeMount *mount)`
  - `runtime_mount_context_done` (function, line 16) `void runtime_mount_context_done(RuntimeMountContext *ctx)`
  - `runtime_mount_parse` (function, line 25) `int runtime_mount_parse(RuntimeMountContext *ctx, const char *s, bool read_only)`
  - `assert` (function, line 11) `assert(mount);`
  - `FOREACH_ARRAY` (function, line 19) `FOREACH_ARRAY(mount, ctx->mounts, ctx->n_mounts) runtime_mount_done(mount);`
  - `free` (function, line 22) `free(ctx->mounts);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/vmspawn/vmspawn-mount.h`

## src/vmspawn/vmspawn-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RuntimeMount` (struct, line 6)
  - `RuntimeMountContext` (struct, line 14)
  - `read_only` (type_alias, line 5) `typedef struct RuntimeMount { bool read_only;`
  - `runtime_mount_done` (function, line 18) `void runtime_mount_done(RuntimeMount *mount);`
  - `runtime_mount_context_done` (function, line 20) `void runtime_mount_context_done(RuntimeMountContext *ctx);`
  - `runtime_mount_parse` (function, line 21) `int runtime_mount_parse(RuntimeMountContext *ctx, const char *s, bool read_only);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-register.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `register_machine` (function, line 22) `int register_machine(
                sd_bus *bus,
                const char *machine_name,
    ...`
  - `unregister_machine` (function, line 92) `int unregister_machine(sd_bus *bus, const char *machine_name)`
  - `assert` (function, line 38) `assert(machine_name);`
  - `SD_BUS_MESSAGE_APPEND_ID128` (function, line 63) `SD_BUS_MESSAGE_APPEND_ID128(uuid), service, "vm", (uint32_t) (pidref_is_set(pidref) ? pidref->pid : 0), strempty(directory));`
  - `varlink_callbo_and_log` (function, line 75) `return varlink_callbo_and_log( vl, "io.systemd.Machine.Register", /* ret_reply= */ NULL, SD_JSON_BUILD_PAIR_STRING("name", machine_name), SD_JSON_BUILD_PAIR_CONDITION(!sd_id128_is_null(uuid), "id", SD`
- Depends on: `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/terminal-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/shared/bus-locator.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`, `src/vmspawn/vmspawn-register.h`

## src/vmspawn/vmspawn-register.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `register_machine` (function, line 5) `int register_machine( sd_bus *bus, const char *machine_name, sd_id128_t uuid, const char *service, const PidRef *pidref, const char *directory, unsigned cid, const char *address, const char *key_path,`
  - `unregister_machine` (function, line 18) `int unregister_machine(sd_bus *bus, const char *machine_name);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `append_controller_property` (function, line 17) `static int append_controller_property(sd_bus *bus, sd_bus_message *m)`
  - `allocate_scope` (function, line 35) `int allocate_scope(
                sd_bus *bus,
                const char *machine_name,
      ...`
  - `FOREACH_ARRAY` (function, line 83) `FOREACH_ARRAY(aux, auxiliary, n_auxiliary)`
  - `terminate_scope` (function, line 154) `int terminate_scope(sd_bus *bus, const char *scope)`
  - `assert` (function, line 21) `assert(bus);`
  - `log_error_errno` (function, line 140) `return log_error_errno(r, "Failed to start transient scope unit: %s", bus_error_message(&error, r));`
  - `bus_wait_for_jobs_one` (function, line 147) `return bus_wait_for_jobs_one( w, object, BUS_WAIT_JOBS_LOG_ERROR, /* extra_args= */ NULL);`
  - `log_debug_errno` (function, line 161) `log_debug_errno(r, "Failed to abandon scope '%s', ignoring: %s", scope, bus_error_message(&error, r));`
  - `sd_bus_error_free` (function, line 162) `sd_bus_error_free(&error);`
- Depends on: `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-event/event-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.h`, `src/systemd/sd-bus.h`, `src/vmspawn/vmspawn-scope.h`

## src/vmspawn/vmspawn-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketServicePair` (struct, line 6)
  - `socket_service_pair_done` (function, line 14) `void socket_service_pair_done(SocketServicePair *p);`
  - `allocate_scope` (function, line 16) `int allocate_scope( sd_bus *bus, const char *machine_name, const PidRef *pid, sd_event_source **auxiliary, size_t n_auxiliary, const char *scope, const char *slice, char **properties, bool allow_pidfd`
  - `terminate_scope` (function, line 27) `int terminate_scope(sd_bus *bus, const char *scope);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extra_drive_context_done` (function, line 20) `void extra_drive_context_done(ExtraDriveContext *ctx)`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 10) `DEFINE_STRING_TABLE_LOOKUP(image_format, ImageFormat);`
  - `assert` (function, line 22) `assert(ctx);`
  - `FOREACH_ARRAY` (function, line 23) `FOREACH_ARRAY(drive, ctx->drives, ctx->n_drives) free(drive->path);`
  - `free` (function, line 26) `free(ctx->drives);`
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
  - `extra_drive_context_done` (function, line 31) `void extra_drive_context_done(ExtraDriveContext *ctx);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 53) `DECLARE_STRING_TABLE_LOOKUP(console_mode, ConsoleMode);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/vmspawn/vmspawn-settings.c`, `src/vmspawn/vmspawn.c`

## src/vmspawn/vmspawn-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FirmwareData` (struct, line 111)
  - `native_arch_as_qemu` (function, line 44) `static int native_arch_as_qemu(const char **ret)`
  - `ovmf_config_free` (function, line 55) `OvmfConfig* ovmf_config_free(OvmfConfig *config)`
  - `qemu_check_kvm_support` (function, line 68) `int qemu_check_kvm_support(void)`
  - `qemu_check_vsock_support` (function, line 83) `int qemu_check_vsock_support(void)`
  - `firmware_data_supports_sb` (function, line 119) `static bool firmware_data_supports_sb(const FirmwareData *fwd)`
  - `firmware_data_free` (function, line 125) `static FirmwareData* firmware_data_free(FirmwareData *fwd)`
  - `firmware_executable` (function, line 140) `static int firmware_executable(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `firmware_nvram_template` (function, line 150) `static int firmware_nvram_template(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t...`
  - `firmware_mapping` (function, line 160) `static int firmware_mapping(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t flags,...`
  - `target_architecture` (function, line 171) `static int target_architecture(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 182) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `get_firmware_search_dirs` (function, line 197) `static int get_firmware_search_dirs(char ***ret)`
  - `list_ovmf_config` (function, line 223) `int list_ovmf_config(char ***ret)`
  - `load_firmware_data` (function, line 245) `static int load_firmware_data(const char *path, FirmwareData **ret)`
  - `ovmf_config_make` (function, line 285) `static int ovmf_config_make(FirmwareData *fwd, OvmfConfig **ret)`
  - `load_ovmf_config` (function, line 306) `int load_ovmf_config(const char *path, OvmfConfig **ret)`
  - `find_ovmf_config` (function, line 320) `int find_ovmf_config(int search_sb, OvmfConfig **ret)`
  - `STRV_FOREACH` (function, line 344) `STRV_FOREACH(file, conf_files)`
  - `find_qemu_binary` (function, line 386) `int find_qemu_binary(char **ret_qemu_binary)`
  - `FOREACH_STRING` (function, line 397) `FOREACH_STRING(s, "qemu", "qemu-kvm")`
  - `vsock_fix_child_cid` (function, line 418) `int vsock_fix_child_cid(int vhost_device_fd, unsigned *machine_cid, const char *machine)`
  - `escape_qemu_value` (function, line 485) `char* escape_qemu_value(const char *s)`
  - `free` (function, line 59) `free(config->path);`
  - `mfree` (function, line 64) `return mfree(config);`
  - `DEFINE_STRING_TABLE_LOOKUP` (function, line 66) `DEFINE_STRING_TABLE_LOOKUP(network_stack, NetworkStack);`
  - `log_debug_errno` (function, line 73) `log_debug_errno(errno, "/dev/kvm not found. Not using KVM acceleration.");`
  - `it` (function, line 87) `* device driver is behind it (this is a common case since systemd-tmpfiles creates * the device node on boot, typically). * * Hence we open() the path to see if there's actually something behind. * * `
  - `assert` (function, line 121) `assert(fwd);`
  - `strv_contains` (function, line 122) `return strv_contains(fwd->features, "secure-boot");`
  - `strv_free` (function, line 129) `strv_free(fwd->features);`
  - `sd_json_dispatch` (function, line 147) `return sd_json_dispatch(v, table, flags, userdata);`
  - `log_debug` (function, line 355) `log_debug("Skipping %s, firmware has enrolled keys which has been known to cause issues.", *file);`
  - `find_executable` (function, line 415) `return find_executable(qemu_arch_specific, ret_qemu_binary);`
  - `siphash24_init` (function, line 453) `siphash24_init(&machine_hash_state, sip_key);`
  - `siphash24_compress_string` (function, line 455) `siphash24_compress_string(machine, &machine_hash_state);`
  - `siphash24_compress_safe` (function, line 458) `siphash24_compress_safe(&i, sizeof i, &state);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/conf-files.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/vm_sockets.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/systemd/sd-json.h`, `src/vmspawn/vmspawn-util.h`

## src/vmspawn/vmspawn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OvmfConfig` (struct, line 52)
  - `NetworkStack` (enum, line 71)
  - `ovmf_config_format` (function, line 59) `static inline const char* ovmf_config_format(const OvmfConfig *c)`
  - `ovmf_config_vars_format` (function, line 63) `static inline const char* ovmf_config_vars_format(const OvmfConfig *c)`
  - `ovmf_config_free` (function, line 67) `OvmfConfig* ovmf_config_free(OvmfConfig *ovmf_config);`
  - `DECLARE_STRING_TABLE_LOOKUP` (function, line 84) `DECLARE_STRING_TABLE_LOOKUP(network_stack, NetworkStack);`
  - `qemu_check_kvm_support` (function, line 86) `int qemu_check_kvm_support(void);`
  - `qemu_check_vsock_support` (function, line 88) `int qemu_check_vsock_support(void);`
  - `list_ovmf_config` (function, line 89) `int list_ovmf_config(char ***ret);`
  - `load_ovmf_config` (function, line 90) `int load_ovmf_config(const char *path, OvmfConfig **ret);`
  - `find_ovmf_config` (function, line 91) `int find_ovmf_config(int search_sb, OvmfConfig **ret);`
  - `find_qemu_binary` (function, line 92) `int find_qemu_binary(char **ret_qemu_binary);`
  - `vsock_fix_child_cid` (function, line 93) `int vsock_fix_child_cid(int vhost_device_fd, unsigned *machine_cid, const char *machine);`
  - `escape_qemu_value` (function, line 94) `char* escape_qemu_value(const char *s);`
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
  - `help` (function, line 188) `static int help(void)`
  - `parse_environment` (function, line 289) `static int parse_environment(void)`
  - `parse_argv` (function, line 303) `static int parse_argv(int argc, char *argv[])`
  - `open_vsock` (function, line 909) `static int open_vsock(void)`
  - `read_vsock_notify` (function, line 935) `static int read_vsock_notify(NotifyConnectionData *d, int fd)`
  - `vmspawn_dispatch_notify_fd` (function, line 999) `static int vmspawn_dispatch_notify_fd(sd_event_source *source, int fd, uint32_t revents, void *us...`
  - `vmspawn_dispatch_vsock_connections` (function, line 1025) `static int vmspawn_dispatch_vsock_connections(sd_event_source *source, int fd, uint32_t revents, ...`
  - `setup_notify_parent` (function, line 1084) `static int setup_notify_parent(sd_event *event, int fd, int *exit_status, sd_event_source **ret_n...`
  - `bus_open_in_machine` (function, line 1101) `static int bus_open_in_machine(sd_bus **ret, unsigned cid, unsigned port, const char *private_key...`
  - `shutdown_vm_graceful` (function, line 1151) `static int shutdown_vm_graceful(sd_event_source *s, const struct signalfd_siginfo *si, void *user...`
  - `on_child_exit` (function, line 1215) `static int on_child_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `cmdline_add_vsock` (function, line 1249) `static int cmdline_add_vsock(char ***cmdline, int vsock_fd)`
  - `cmdline_add_kernel_cmdline` (function, line 1271) `static int cmdline_add_kernel_cmdline(char ***cmdline, const char *kernel, const char *smbios_dir)`
  - `FOREACH_STRING` (function, line 1292) `FOREACH_STRING(id, "io.systemd.stub.kernel-cmdline-extra", "io.systemd.boot.kernel-cmdline-extra")`
  - `cmdline_add_smbios11` (function, line 1315) `static int cmdline_add_smbios11(char ***cmdline, const char* smbios_dir)`
  - `STRV_FOREACH` (function, line 1328) `STRV_FOREACH(i, arg_smbios11)`
  - `start_tpm` (function, line 1353) `static int start_tpm(
                const char *scope,
                const char *swtpm,
     ...`
  - `start_systemd_journal_remote` (function, line 1423) `static int start_systemd_journal_remote(
                const char *scope,
                unsig...`
  - `discover_root` (function, line 1474) `static int discover_root(char **ret)`
  - `find_virtiofsd` (function, line 1506) `static int find_virtiofsd(char **ret)`
  - `FOREACH_STRING` (function, line 1518) `FOREACH_STRING(file, "/usr/libexec/virtiofsd", "/usr/lib/virtiofsd")`
  - `start_virtiofsd` (function, line 1537) `static int start_virtiofsd(
                const char *scope,
                const char *direct...`
  - `bind_user_setup` (function, line 1682) `static int bind_user_setup(
                const MachineBindUserContext *context,
              ...`
  - `FOREACH_ARRAY` (function, line 1695) `FOREACH_ARRAY(bind_user, context->data, context->n_data)`
  - `kernel_cmdline_maybe_append_root` (function, line 1741) `static int kernel_cmdline_maybe_append_root(void)`
  - `discover_boot_entry` (function, line 1763) `static int discover_boot_entry(const char *root, char **ret_linux, char ***ret_initrds)`
  - `STRV_FOREACH` (function, line 1826) `STRV_FOREACH(initrd, boot_entry->initrd)`
  - `merge_initrds` (function, line 1844) `static int merge_initrds(char **ret)`
  - `STRV_FOREACH` (function, line 1859) `STRV_FOREACH(i, arg_initrds)`
  - `generate_ssh_keypair` (function, line 1886) `static int generate_ssh_keypair(const char *key_path, const char *key_type)`
  - `grow_image` (function, line 1932) `static int grow_image(const char *path, uint64_t size)`
  - `on_request_stop` (function, line 1973) `static int on_request_stop(sd_bus_message *m, void *userdata, sd_bus_error *error)`
  - `make_sidecar_path` (function, line 1982) `static int make_sidecar_path(const char *suffix, char **ret)`
  - `disk_serial` (function, line 2012) `static int disk_serial(const char *filename, size_t max_len, char **ret)`
  - `run_virtual_machine` (function, line 2031) `static int run_virtual_machine(int kvm_device_fd, int vhost_device_fd)`
  - `FOREACH_ARRAY` (function, line 2710) `FOREACH_ARRAY(drive, arg_extra_drives.drives, arg_extra_drives.n_drives)`
  - `determine_names` (function, line 3335) `static int determine_names(void)`
  - `verify_arguments` (function, line 3403) `static int verify_arguments(void)`
  - `run` (function, line 3410) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 165) `STATIC_DESTRUCTOR_REGISTER(arg_directory, freep);`
  - `pager_open` (function, line 192) `pager_open(arg_pager_flags);`
  - `ansi_underline` (function, line 282) `ansi_underline(), ansi_normal(), ansi_highlight(), ansi_normal());`
  - `assert` (function, line 409) `assert(argc >= 0);`
  - `version` (function, line 418) `case ARG_VERSION: return version();`
  - `fputstrv` (function, line 696) `fputstrv(stdout, l, "\n", &nl);`
  - `streq` (function, line 752) `streq(optarg, "auto") ? true : parse_boolean(optarg);`
  - `free_and_replace` (function, line 806) `free_and_replace(arg_slice, mangled);`
  - `assert_not_reached` (function, line 867) `default: assert_not_reached();`
  - `strv_uniq` (function, line 873) `strv_uniq(arg_bind_user);`
  - `TAKE_FD` (function, line 926) `return TAKE_FD(vsock_fd);`
  - `log_error_errno` (function, line 949) `return log_error_errno(errno, "Failed to read notification message: %m");`
  - `log_debug` (function, line 971) `log_debug("Received notification message with tags: %s", strnull(j));`
  - `log_warning` (function, line 1034) `log_warning("Got unexpected poll event for VSOCK fd.");`
  - `log_warning_errno` (function, line 1042) `log_warning_errno(errno, "Failed to accept connection from VSOCK connection, ignoring: %m");`
  - `TAKE_PTR` (function, line 1073) `TAKE_PTR(d);`
  - `xsprintf` (function, line 1119) `xsprintf(port_str, "%u", port);`
  - `log_info` (function, line 1182) `log_info("Requested powering off VM through D-Bus.");`
  - `sd_bus_error_free` (function, line 1187) `sd_bus_error_free(&error);`
  - `TAKE_STRUCT` (function, line 1199) `TAKE_STRUCT(*ssh_info);`
  - `sd_event_exit` (function, line 1212) `return sd_event_exit(sd_event_source_get_event(s), 0);`
  - `log_error` (function, line 1225) `else log_error("Child process " PID_FMT " died with a failure exit status %i.", si->si_pid, si->si_status);`
  - `STRV_MAKE` (function, line 1448) `STRV_MAKE(LIBEXECDIR), /* use_path_envvar= */ true, /* systemd-journal-remote should be installed in * LIBEXECDIR, but for supporting fancy setups. */ &sd_journal_remote, /* ret_fd= */ NULL);`
  - `_exit` (function, line 1653) `_exit(EXIT_FAILURE);`
  - `invoke_callout_binary` (function, line 1671) `invoke_callout_binary(argv[0], argv);`
  - `free` (function, line 1714) `free(cred);`
  - `execv` (function, line 1925) `execv(ssh_keygen, cmdline);`
  - `sha256_direct` (function, line 2022) `sha256_direct(filename, strlen(filename), hash);`
  - `CLEANUP_ARRAY` (function, line 2045) `CLEANUP_ARRAY(children, n_children, fork_notify_terminate_many);`
  - `polkit_agent_open` (function, line 2047) `polkit_agent_open();`
  - `log_debug_errno` (function, line 2175) `log_debug_errno(r, "Failed to get invocation ID, making up randomized vmgenid: %m");`
  - `pidref_done` (function, line 2685) `pidref_done(&child);`
  - `log_oom` (function, line 3114) `log_oom();`
  - `log_notice_errno` (function, line 3192) `log_notice_errno(r, "Failed to register machine in system context, will try in user context.");`
  - `polkit_agent_close` (function, line 3233) `polkit_agent_close();`
  - `hostname_cleanup` (function, line 3395) `hostname_cleanup(arg_machine);`
  - `log_setup` (function, line 3414) `log_setup();`
  - `log_notice` (function, line 3462) `log_notice("Couldn't recognize passed fd %d (%s), closing fd and ignoring...", fd, names[i]);`
  - `safe_close` (function, line 3463) `safe_close(fd);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 3469) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `VM_TAP_HASH_KEY` (macro, line 92) `#define VM_TAP_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/terminal-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-event/event-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/bootspec.h`, `src/shared/bus-locator.h`, `src/shared/bus-util.h`, `src/shared/common-signal.h`, `src/shared/copy.h`, `src/shared/discover-image.h`, `src/shared/dissect-image.h`, `src/shared/fork-notify.h`, `src/shared/gpt.h`, `src/shared/group-record.h`, `src/shared/hostname-setup.h`, `src/shared/machine-bind-user.h`, `src/shared/machine-credential.h`, `src/shared/main-func.h`, `src/shared/netif-util.h`, `src/shared/nsresource.h`, `src/shared/osc-context.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/polkit-agent.h`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.h`, `src/shared/rm-rf.h`, `src/shared/snapshot-util.h`, `src/shared/swtpm-util.h`, `src/shared/user-record.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-varlink.h`, `src/vmspawn/vmspawn-mount.h`, `src/vmspawn/vmspawn-register.h`, `src/vmspawn/vmspawn-scope.h`, `src/vmspawn/vmspawn-settings.h`, `src/vmspawn/vmspawn-util.h`
