# Subsystem: vmspawn

## src/vmspawn/test-vmspawn-util.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_ESCAPE_QEMU_VALUE_CHECK` (function, line 17) `_ESCAPE_QEMU_VALUE_CHECK(str, correct, conf##__COUNTER__)

TEST(escape_qemu_value)`
  - `_ESCAPE_QEMU_VALUE_CHECK` (macro, line 7)
  - `ESCAPE_QEMU_VALUE_CHECK` (macro, line 15)

## src/vmspawn/vmspawn-mount.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `runtime_mount_done` (function, line 9) `void runtime_mount_done(RuntimeMount *mount)`
  - `runtime_mount_context_done` (function, line 16) `void runtime_mount_context_done(RuntimeMountContext *ctx)`
  - `runtime_mount_parse` (function, line 25) `int runtime_mount_parse(RuntimeMountContext *ctx, const char *s, bool read_only)`

## src/vmspawn/vmspawn-mount.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RuntimeMount` (struct, line 6)
  - `RuntimeMountContext` (struct, line 14)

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

## src/vmspawn/vmspawn-register.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/vmspawn/vmspawn-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketServicePair` (struct, line 6)

## src/vmspawn/vmspawn-settings.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extra_drive_context_done` (function, line 20) `void extra_drive_context_done(ExtraDriveContext *ctx)`

## src/vmspawn/vmspawn-settings.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExtraDrive` (struct, line 21)
  - `ExtraDriveContext` (struct, line 27)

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

## src/vmspawn/vmspawn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OvmfConfig` (struct, line 52)
  - `ovmf_config_format` (function, line 59) `static inline const char* ovmf_config_format(const OvmfConfig *c)`
  - `ovmf_config_vars_format` (function, line 63) `static inline const char* ovmf_config_vars_format(const OvmfConfig *c)`
  - `ARCHITECTURE_SUPPORTS_SMBIOS` (macro, line 7)
  - `ARCHITECTURE_SUPPORTS_SMBIOS` (macro, line 9)
  - `ARCHITECTURE_SUPPORTS_VMGENID` (macro, line 13)
  - `ARCHITECTURE_SUPPORTS_VMGENID` (macro, line 15)
  - `ARCHITECTURE_SUPPORTS_TPM` (macro, line 19)
  - `ARCHITECTURE_SUPPORTS_TPM` (macro, line 21)
  - `ARCHITECTURE_SUPPORTS_SMM` (macro, line 25)
  - `ARCHITECTURE_SUPPORTS_SMM` (macro, line 27)
  - `ARCHITECTURE_SUPPORTS_HPET` (macro, line 31)
  - `ARCHITECTURE_SUPPORTS_HPET` (macro, line 33)
  - `QEMU_MACHINE_TYPE` (macro, line 37)
  - `QEMU_MACHINE_TYPE` (macro, line 39)
  - `QEMU_MACHINE_TYPE` (macro, line 41)
  - `QEMU_MACHINE_TYPE` (macro, line 43)
  - `QEMU_MACHINE_TYPE` (macro, line 45)
  - `QEMU_MACHINE_TYPE` (macro, line 47)
  - `QEMU_MACHINE_TYPE` (macro, line 49)

## src/vmspawn/vmspawn.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SSHInfo` (struct, line 105)
  - `ShutdownInfo` (struct, line 111)
  - `NotifyConnectionData` (struct, line 930)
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
  - `VM_TAP_HASH_KEY` (macro, line 92)
