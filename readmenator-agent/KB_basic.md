# Subsystem: basic

## src/basic/MurmurHash2.c
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-murmurhash2-public-domain
- Language: c
- Symbols:
  - `_Pragma` (function, line 19) `_Pragma("GCC diagnostic ignored \"-Wimplicit-fallthrough\"")

//---------------------------------...`
  - `BIG_CONSTANT` (macro, line 28) `#define BIG_CONSTANT(x)`
  - `BIG_CONSTANT` (macro, line 34) `#define BIG_CONSTANT(x)`
- Depends on: `src/basic/MurmurHash2.h`

## src/basic/MurmurHash2.h
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-murmurhash2-public-domain
- Language: h
- Symbols:
  - `uint8_t` (type_alias, line 14) `typedef unsigned char uint8_t;`
  - `uint32_t` (type_alias, line 16) `typedef unsigned long uint32_t;`
  - `uint64_t` (type_alias, line 17) `typedef unsigned __int64 uint64_t;`
  - `MurmurHash2` (function, line 29) `uint32_t MurmurHash2 ( const void * key, int len, uint32_t seed );`
- Imported by: `src/basic/MurmurHash2.c`, `src/libsystemd/sd-device/device-monitor.c`

## src/basic/af-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `af_to_name` (function, line 14) `const char* af_to_name(int id)`
  - `af_to_name_short` (function, line 25) `const char* af_to_name_short(int id)`
  - `af_from_name` (function, line 39) `int af_from_name(const char *name)`
  - `af_max` (function, line 51) `int af_max(void)`
  - `af_to_ipv4_ipv6` (function, line 55) `const char* af_to_ipv4_ipv6(int id)`
  - `af_from_ipv4_ipv6` (function, line 62) `int af_from_ipv4_ipv6(const char *af)`
  - `lookup_af` (function, line 9) `static const struct af_name* lookup_af(register const char *str, register GPERF_LEN_TYPE len);`
- Depends on: `src/basic/af-list.h`, `src/basic/string-util.h`, `src/include/musl/string.h`, `src/include/override/sys/socket.h`

## src/basic/af-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/af-list.c`, `src/basic/sysctl-util.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/load-fragment.c`, `src/journal-remote/journal-remote.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/network/networkd-address.c`, `src/network/networkd-serialize.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-wwan-bus.c`, `src/nspawn/nspawn-expose-ports.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/test-dnssec-complex.c`, `src/shared/dns-configuration.c`, `src/shared/parse-helpers.c`, `src/shared/seccomp-util.c`, `src/storagetm/storagetm.c`, `src/systemctl/systemctl-show.c`, `src/test/test-af-list.c`, `src/test/test-local-addresses.c`, `src/test/test-nss-hosts.c`

## src/basic/alloc-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memdup` (function, line 7) `void* memdup(const void *p, size_t l)`
  - `memdup_suffix0` (function, line 19) `void* memdup_suffix0(const void *p, size_t l)`
  - `malloc_sizeof_safe` (function, line 37) `size_t malloc_sizeof_safe(void **xp)`
  - `expand_to_usable` (function, line 51) `void* expand_to_usable(void *ptr, size_t newsize _unused_)`
  - `realloc0` (function, line 55) `void* realloc0(void *p, size_t new_size)`
  - `greedy_realloc` (function, line 75) `void* greedy_realloc(
                void **p,
                size_t need,
                size...`
  - `greedy_realloc0` (function, line 110) `void* greedy_realloc0(
                void **p,
                size_t need,
                siz...`
  - `greedy_realloc_append` (function, line 139) `void* greedy_realloc_append(
                void **p,
                size_t *n_p,
             ...`
  - `free_many` (function, line 166) `void free_many(void **p, size_t n)`
- Depends on: `src/basic/alloc-util.h`, `src/include/musl/malloc.h`

## src/basic/alloc-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unsetp` (function, line 71) `static inline void unsetp(void *p)`
  - `freep` (function, line 78) `static inline void freep(void *p)`
  - `size_multiply_overflow` (function, line 84) `static inline bool size_multiply_overflow(size_t size, size_t need)`
  - `_alloc_` (function, line 88) `_malloc_ _alloc_(1, 2) static inline void *malloc_multiply(size_t need, size_t size)`
  - `_alloc_` (function, line 95) `_alloc_(2, 3) static inline void *memdup_multiply(const void *p, size_t need, size_t size)`
  - `memdup_suffix0_multiply` (function, line 104) `static inline void *memdup_suffix0_multiply(const void *p, size_t need, size_t size)`
  - `malloc_sizeof_safe` (function, line 120) `malloc_sizeof_safe((void**) &__builtin_choose_expr(__builtin_constant_p(x), (void*)`
  - `GREEDY_ALLOC_ROUND_UP` (function, line 139) `static inline size_t GREEDY_ALLOC_ROUND_UP(size_t l)`
  - `free_many_charp` (function, line 214) `static inline void free_many_charp(char **c, size_t n)`
  - `memdup_suffix0` (function, line 52) `void* memdup_suffix0(const void *p, size_t l);`
  - `realloc0` (function, line 137) `void* realloc0(void *p, size_t new_size) _alloc_(2);`
  - `greedy_realloc` (function, line 162) `void* greedy_realloc(void **p, size_t need, size_t size);`
  - `greedy_realloc0` (function, line 163) `void* greedy_realloc0(void **p, size_t need, size_t size);`
  - `greedy_realloc_append` (function, line 164) `void* greedy_realloc_append(void **p, size_t *n_p, const void *from, size_t n_from, size_t size);`
  - `typeof` (function, line 174) `const typeof(*(array)) *_from_ = (from);`
  - `free_many` (function, line 211) `void free_many(void **p, size_t n);`
  - `ALLOCA_MAX` (macro, line 15) `#define ALLOCA_MAX`
  - `new` (macro, line 17) `#define new(t, n)`
  - `new0` (macro, line 19) `#define new0(t, n)`
  - `alloca_safe` (macro, line 21) `#define alloca_safe(n)`
  - `newa` (macro, line 28) `#define newa(t, n)`
  - `newa0` (macro, line 35) `#define newa0(t, n)`
  - `newdup` (macro, line 42) `#define newdup(t, p, n)`
  - `newdup_suffix0` (macro, line 44) `#define newdup_suffix0(t, p, n)`
  - `malloc0` (macro, line 46) `#define malloc0(n)`
  - `free_and_replace` (macro, line 48) `#define free_and_replace(a, b)`
  - `memdupa` (macro, line 54) `#define memdupa(p, l)`
  - `memdupa_suffix0` (macro, line 62) `#define memdupa_suffix0(p, l)`
  - `_cleanup_free_` (macro, line 82) `#define _cleanup_free_`
  - `MALLOC_SIZEOF_SAFE` (macro, line 119) `#define MALLOC_SIZEOF_SAFE(x)`
  - `MALLOC_ELEMENTSOF` (macro, line 124) `#define MALLOC_ELEMENTSOF(x)`
  - `GREEDY_REALLOC` (macro, line 166) `#define GREEDY_REALLOC(array, need)`
  - `GREEDY_REALLOC0` (macro, line 169) `#define GREEDY_REALLOC0(array, need)`
  - `GREEDY_REALLOC_APPEND` (macro, line 172) `#define GREEDY_REALLOC_APPEND(array, n_array, from, n_from)`
  - `alloca0` (macro, line 178) `#define alloca0(n)`
  - `alloca_align` (macro, line 187) `#define alloca_align(size, align)`
  - `alloca0_align` (macro, line 196) `#define alloca0_align(size, align)`
  - `msan_unpoison` (macro, line 205) `#  define msan_unpoison(r, s)`
  - `msan_unpoison` (macro, line 207) `#  define msan_unpoison(r, s)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/memory-util.h`, `src/include/musl/stdlib.h`
- Imported by: `src/ac-power/ac-power.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-image-policy.c`, `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-smbios11.c`, `src/analyze/analyze-srk.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-time.c`, `src/analyze/analyze-unit-files.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/backlight/backlight.c`, `src/basic/alloc-util.c`, `src/basic/audit-util.c`, `src/basic/btrfs.c`, `src/basic/bus-label.c`, `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/capsule-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/compress.c`, `src/basic/conf-files.c`, `src/basic/devnum-util.c`, `src/basic/efivars.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/escape.c`, `src/basic/extract-word.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/hashmap.c`, `src/basic/hexdecoct.c`, `src/basic/hostname-util.c`, `src/basic/in-addr-util.c`, `src/basic/iovec-util.c`, `src/basic/iovec-wrapper.c`, `src/basic/keyring-util.c`, `src/basic/limits-util.c`, `src/basic/lock-util.c`, `src/basic/log-context.c`, `src/basic/log.c`, `src/basic/memfd-util.c`, `src/basic/memory-util.c`, `src/basic/memstream-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/nulstr-util.c`, `src/basic/os-util.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/pidref.c`, `src/basic/prioq.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/random-util.c`, `src/basic/recurse-dir.c`, `src/basic/replace-var.c`, `src/basic/rlimit-util.c`, `src/basic/sha256.c`, `src/basic/socket-util.c`, `src/basic/sort-util.c`, `src/basic/stat-util.c`, `src/basic/stdio-util.c`, `src/basic/strbuf.c`, `src/basic/string-util.c`, `src/basic/string-util.h`, `src/basic/strv.c`, `src/basic/sync-util.c`, `src/basic/sysctl-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-range.c`, `src/basic/unit-def.c`, `src/basic/unit-name.c`, `src/basic/user-util.c`, `src/basic/utf8.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/battery-check/battery-check.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot.c`, `src/bless-boot/boot-check-no-failures.c`, `src/boot/efi-string.c`, `src/boot/fuzz-bcd.c`, `src/boot/fuzz-efi-osrel.c`, `src/boot/fuzz-efi-printf.c`, `src/boot/fuzz-efi-string.c`, `src/boot/test-bcd.c`, `src/boot/test-efi-string.c`, `src/boot/util.h`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-uki.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl-util.c`, `src/busctl/busctl-introspect.c`, `src/busctl/busctl.c`, `src/busctl/test-busctl-introspect.c`, `src/cgls/cgls.c`, `src/cgtop/cgtop.c`, `src/core/apparmor-setup.c`, `src/core/automount.c`, `src/core/bpf-bind-iface.c`, `src/core/bpf-devices.c`, `src/core/bpf-firewall.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-timer.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/ima-setup.c`, `src/core/ipe-setup.c`, `src/core/job.c`, `src/core/kmod-setup.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/selinux-access.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/slice.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/taint.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit-printf.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-pkcs11.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/detect-virt/detect-virt.c`, `src/environment-d-generator/environment-d-generator.c`, `src/escape/escape-tool.c`, `src/factory-reset/factory-reset-tool.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-bootspec.c`, `src/fuzz/fuzz-bus-label.c`, `src/fuzz/fuzz-calendarspec.c`, `src/fuzz/fuzz-compress.c`, `src/fuzz/fuzz-hostname-setup.c`, `src/fuzz/fuzz-main.c`, `src/fuzz/fuzz-time-util.c`, `src/fuzz/fuzz-user-record.c`, `src/fuzz/fuzz-varlink-idl.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/growfs.c`, `src/growfs/makefs.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`, `src/home/home-util.c`, `src/home/homectl-fido2.c`, `src/home/homed-bus.c`, `src/home/homed-home-bus.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homed-operation.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-fscrypt.c`, `src/home/homework-mount.c`, `src/home/homework-password-cache.c`, `src/home/homework-pkcs11.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-password-quality.c`, `src/home/user-record-sign.c`, `src/home/user-record-util.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/hwdb/hwdb.c`, `src/id128/id128.c`, `src/import/curl-util.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export.c`, `src/import/import-fs.c`, `src/import/import-generator.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/import/pull.c`, `src/import/qcow2-util.c`, `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-parse.c`, `src/journal-remote/journal-remote-write.c`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-upload-journal.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/microhttpd-util.c`, `src/journal/bsod.c`, `src/journal/cat.c`, `src/journal/fuzz-journald-util.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-catalog.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journald-audit.c`, `src/journal/journald-client.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-rate-limit.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`, `src/journal/test-journald-config.c`, `src/journal/test-journald-syslog.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-dhcp-option.c`, `src/libsystemd-network/test-ndisc-ra.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-message.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-benchmark.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-bus/test-bus-objects.c`, `src/libsystemd/sd-bus/test-bus-vtable.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-filter.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/audit-type.h`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-catalog.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-match.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-network/network-util.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-resolve/test-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/libudev/libudev-device.c`, `src/libudev/libudev-enumerate.c`, `src/libudev/libudev-hwdb.c`, `src/libudev/libudev-list.c`, `src/libudev/libudev-monitor.c`, `src/libudev/libudev-queue.c`, `src/libudev/libudev.c`, `src/locale/localectl.c`, `src/locale/localed-util.c`, `src/locale/localed.c`, `src/locale/test-localed-util.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-brightness.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind-wall.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/sysfs-show.c`, `src/login/test-session-properties.c`, `src/machine-id-setup/machine-id-setup-main.c`, `src/machine/image-dbus.c`, `src/machine/machine-dbus.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined.c`, `src/machine/operation.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mountfsd/mountfsd-manager.c`, `src/mute-console/mute-console.c`, `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/network/netdev/bond.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/vlan.c`, `src/network/netdev/wireguard.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-list.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp4-bus.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6-bus.c`, `src/network/networkd-dns.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-queue.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/tc/ets.c`, `src/network/tc/qdisc.c`, `src/network/tc/tc-util.c`, `src/network/tc/tclass.c`, `src/network/tc/teql.c`, `src/network/test-network.c`, `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/network/wait-online/wait-online.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/userns-registry.c`, `src/nss-myhostname/nss-myhostname.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-systemd/nss-systemd.c`, `src/oom/oomctl.c`, `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`, `src/path/path-tool.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/portable/portablectl.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-operation.c`, `src/portable/portabled.c`, `src/pstore/pstore.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/random-seed/random-seed-tool.c`, `src/remount-fs/remount-fs.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-search-domain.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-socket-graveyard.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-util.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-packet.c`, `src/resolve/test-dnssec-complex.c`, `src/resolve/test-dnssec.c`, `src/rfkill/rfkill.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/acl-util.c`, `src/shared/acpi-fpdt.c`, `src/shared/apparmor-util.c`, `src/shared/ask-password-api.c`, `src/shared/base-filesystem.c`, `src/shared/bitmap.c`, `src/shared/blockdev-list.c`, `src/shared/blockdev-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-log-control-api.c`, `src/shared/bus-message-util.c`, `src/shared/bus-object.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/bus-wait-for-units.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-show.c`, `src/shared/clean-ipc.c`, `src/shared/clock-util.c`, `src/shared/common-signal.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/conf-parser.h`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/cpu-set-util.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-fido2.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/cryptsetup-util.c`, `src/shared/daemon-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dns-answer.c`, `src/shared/dns-configuration.c`, `src/shared/dns-domain.c`, `src/shared/dns-packet.c`, `src/shared/dns-question.c`, `src/shared/dns-rr.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/elf-util.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/extension-util.c`, `src/shared/factory-reset.c`, `src/shared/fdisk-util.c`, `src/shared/fdset.c`, `src/shared/fido2-util.c`, `src/shared/find-esp.c`, `src/shared/firewall-util.c`, `src/shared/format-table.c`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/gpt.c`, `src/shared/group-record.c`, `src/shared/hibernate-util.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/id128-print.c`, `src/shared/image-policy.c`, `src/shared/import-util.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/install-printf.c`, `src/shared/install.c`, `src/shared/ip-protocol-list.c`, `src/shared/journal-file-util.c`, `src/shared/journal-importer.c`, `src/shared/journal-util.c`, `src/shared/kbd-util.c`, `src/shared/kernel-config.c`, `src/shared/kernel-image.c`, `src/shared/killall.c`, `src/shared/libcrypt-util.c`, `src/shared/libfido2-util.c`, `src/shared/local-addresses.c`, `src/shared/locale-setup.c`, `src/shared/logs-show.c`, `src/shared/loop-util.c`, `src/shared/lsm-util.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-credential.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/net-condition.c`, `src/shared/netif-naming-scheme.c`, `src/shared/netif-sriov.c`, `src/shared/netif-util.c`, `src/shared/notify-recv.c`, `src/shared/nsflags.c`, `src/shared/nsresource.c`, `src/shared/numa-util.c`, `src/shared/open-file.c`, `src/shared/openssl-util.c`, `src/shared/pam-util.c`, `src/shared/parse-argument.c`, `src/shared/parse-helpers.c`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcrextend-util.c`, `src/shared/pe-binary.c`, `src/shared/pkcs11-util.c`, `src/shared/pkcs7-util.c`, `src/shared/plymouth-util.c`, `src/shared/polkit-agent.c`, `src/shared/portable-util.c`, `src/shared/pretty-print.c`, `src/shared/printk-util.c`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/quota-util.c`, `src/shared/reboot-util.c`, `src/shared/recovery-key.c`, `src/shared/reread-partition-table.c`, `src/shared/rm-rf.c`, `src/shared/seccomp-util.c`, `src/shared/securebits-util.c`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/service-util.c`, `src/shared/shift-uid.c`, `src/shared/sleep-config.c`, `src/shared/smack-util.c`, `src/shared/smbios11.c`, `src/shared/snapshot-util.c`, `src/shared/socket-forward.c`, `src/shared/socket-netlink.c`, `src/shared/specifier.c`, `src/shared/switch-root.c`, `src/shared/swtpm-util.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/unit-file.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shared/varlink-serialize.c`, `src/shared/vconsole-util.c`, `src/shared/verb-log-control.c`, `src/shared/volatile-util.c`, `src/shared/vpick.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shared/wifi-util.c`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/detach-swap.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`, `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysctl/sysctl.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-whoami.c`, `src/sysupdate/sysupdate-cache.c`, `src/sysupdate/sysupdate-feature.c`, `src/sysupdate/sysupdate-instance.c`, `src/sysupdate/sysupdate-partition.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/updatectl.c`, `src/sysusers/sysusers.c`, `src/test/test-alloc-util.c`, `src/test/test-bpf-devices.c`, `src/test/test-build-path.c`, `src/test/test-calendarspec.c`, `src/test/test-capability-list.c`, `src/test/test-capability-util.c`, `src/test/test-cgroup-util.c`, `src/test/test-chase.c`, `src/test/test-compress-benchmark.c`, `src/test/test-compress.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-copy.c`, `src/test/test-core-unit.c`, `src/test/test-coredump-util.c`, `src/test/test-cpu-set-util.c`, `src/test/test-cryptolib.c`, `src/test/test-date.c`, `src/test/test-device-nodes.c`, `src/test/test-dns-domain.c`, `src/test/test-ellipsize.c`, `src/test/test-escape.c`, `src/test/test-exec-util.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-format-table.c`, `src/test/test-fs-util.c`, `src/test/test-fstab-util.c`, `src/test/test-glob-util.c`, `src/test/test-hashmap-plain.c`, `src/test/test-hexdecoct.c`, `src/test/test-hostname-setup.c`, `src/test/test-id128.c`, `src/test/test-import-util.c`, `src/test/test-install-root.c`, `src/test/test-journal-importer.c`, `src/test/test-json.c`, `src/test/test-libmount.c`, `src/test/test-list.c`, `src/test/test-load-fragment.c`, `src/test/test-local-addresses.c`, `src/test/test-loop-block.c`, `src/test/test-modhex.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-namespace.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-nulstr-util.c`, `src/test/test-path-util.c`, `src/test/test-path.c`, `src/test/test-pretty-print.c`, `src/test/test-prioq.c`, `src/test/test-proc-cmdline.c`, `src/test/test-process-util.c`, `src/test/test-rlimit-util.c`, `src/test/test-sd-path.c`, `src/test/test-seccomp.c`, `src/test/test-socket-netlink.c`, `src/test/test-socket-util.c`, `src/test/test-specifier.c`, `src/test/test-stat-util.c`, `src/test/test-static-destruct.c`, `src/test/test-string-util.c`, `src/test/test-strip-tab-ansi.c`, `src/test/test-strv.c`, `src/test/test-terminal-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-unit-name.c`, `src/test/test-user-util.c`, `src/test/test-utf8.c`, `src/test/test-xattr-util.c`, `src/test/test-xml.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-clear.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/dmi_memory_id/dmi_memory_id.c`, `src/udev/fido_id/fido_id.c`, `src/udev/fuzz-udev-rule-parse-value.c`, `src/udev/iocost/iocost.c`, `src/udev/mtd_probe/probe_smartmedia.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-hwdb.c`, `src/udev/udev-builtin-net_driver.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-cat.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`, `src/udev/udevadm.c`, `src/update-done/update-done.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/validatefs/validatefs.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/test-vmspawn-util.c`, `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/vpick/vpick-tool.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/ansi-color.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `underline_enabled` (function, line 15) `bool underline_enabled(void)`
  - `reset_ansi_feature_caches` (function, line 30) `void reset_ansi_feature_caches(void)`
  - `parse_systemd_colors` (function, line 35) `ColorMode parse_systemd_colors(void)`
  - `get_color_mode_impl` (function, line 48) `static ColorMode get_color_mode_impl(void)`
  - `get_color_mode` (function, line 98) `ColorMode get_color_mode(void)`
  - `output` (function, line 125) `* ANSI color codes while rejecting anything that would result in garbled output (such as injectin...`
- Depends on: `src/basic/ansi-color.h`, `src/basic/process-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/include/musl/stdlib.h`

## src/basic/ansi-color.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ColorMode` (enum, line 7)
  - `colors_enabled` (function, line 30) `static inline bool colors_enabled(void)`
  - `_ansi_highlight_yellow` (function, line 162) `static inline const char* _ansi_highlight_yellow(void)`
  - `ansi_highlight_green_red` (function, line 166) `static inline const char* ansi_highlight_green_red(bool b)`
  - `ansi_underline` (function, line 170) `static inline const char* ansi_underline(void)`
  - `ansi_add_underline` (function, line 174) `static inline const char* ansi_add_underline(void)`
  - `ansi_add_underline_grey` (function, line 178) `static inline const char* ansi_add_underline_grey(void)`
  - `underline_enabled` (function, line 37) `bool underline_enabled(void);`
  - `reset_ansi_feature_caches` (function, line 39) `void reset_ansi_feature_caches(void);`
  - `looks_like_ansi_color_code` (function, line 41) `bool looks_like_ansi_color_code(const char *str);`
  - `ANSI_BLACK` (macro, line 44) `#define ANSI_BLACK`
  - `ANSI_RED` (macro, line 45) `#define ANSI_RED`
  - `ANSI_GREEN` (macro, line 46) `#define ANSI_GREEN`
  - `ANSI_YELLOW` (macro, line 47) `#define ANSI_YELLOW`
  - `ANSI_BLUE` (macro, line 48) `#define ANSI_BLUE`
  - `ANSI_MAGENTA` (macro, line 49) `#define ANSI_MAGENTA`
  - `ANSI_CYAN` (macro, line 50) `#define ANSI_CYAN`
  - `ANSI_WHITE` (macro, line 51) `#define ANSI_WHITE`
  - `ANSI_BRIGHT_BLACK` (macro, line 54) `#define ANSI_BRIGHT_BLACK`
  - `ANSI_BRIGHT_RED` (macro, line 55) `#define ANSI_BRIGHT_RED`
  - `ANSI_BRIGHT_GREEN` (macro, line 56) `#define ANSI_BRIGHT_GREEN`
  - `ANSI_BRIGHT_YELLOW` (macro, line 57) `#define ANSI_BRIGHT_YELLOW`
  - `ANSI_BRIGHT_BLUE` (macro, line 58) `#define ANSI_BRIGHT_BLUE`
  - `ANSI_BRIGHT_MAGENTA` (macro, line 59) `#define ANSI_BRIGHT_MAGENTA`
  - `ANSI_BRIGHT_CYAN` (macro, line 60) `#define ANSI_BRIGHT_CYAN`
  - `ANSI_BRIGHT_WHITE` (macro, line 61) `#define ANSI_BRIGHT_WHITE`
  - `ANSI_GREY` (macro, line 63) `#define ANSI_GREY`
  - `ANSI_HIGHLIGHT_BLACK` (macro, line 66) `#define ANSI_HIGHLIGHT_BLACK`
  - `ANSI_HIGHLIGHT_RED` (macro, line 67) `#define ANSI_HIGHLIGHT_RED`
  - `ANSI_HIGHLIGHT_GREEN` (macro, line 68) `#define ANSI_HIGHLIGHT_GREEN`
  - `_ANSI_HIGHLIGHT_YELLOW` (macro, line 69) `#define _ANSI_HIGHLIGHT_YELLOW`
  - `ANSI_HIGHLIGHT_BLUE` (macro, line 70) `#define ANSI_HIGHLIGHT_BLUE`
  - `ANSI_HIGHLIGHT_MAGENTA` (macro, line 71) `#define ANSI_HIGHLIGHT_MAGENTA`
  - `ANSI_HIGHLIGHT_CYAN` (macro, line 72) `#define ANSI_HIGHLIGHT_CYAN`
  - `ANSI_HIGHLIGHT_WHITE` (macro, line 73) `#define ANSI_HIGHLIGHT_WHITE`
  - `ANSI_HIGHLIGHT_YELLOW4` (macro, line 74) `#define ANSI_HIGHLIGHT_YELLOW4`
  - `ANSI_HIGHLIGHT_KHAKI3` (macro, line 75) `#define ANSI_HIGHLIGHT_KHAKI3`
  - `ANSI_HIGHLIGHT_GREY` (macro, line 76) `#define ANSI_HIGHLIGHT_GREY`
  - `ANSI_HIGHLIGHT_YELLOW` (macro, line 78) `#define ANSI_HIGHLIGHT_YELLOW`
  - `ANSI_GREY_UNDERLINE` (macro, line 81) `#define ANSI_GREY_UNDERLINE`
  - `ANSI_BRIGHT_BLACK_UNDERLINE` (macro, line 82) `#define ANSI_BRIGHT_BLACK_UNDERLINE`
  - `ANSI_HIGHLIGHT_RED_UNDERLINE` (macro, line 83) `#define ANSI_HIGHLIGHT_RED_UNDERLINE`
  - `ANSI_HIGHLIGHT_GREEN_UNDERLINE` (macro, line 84) `#define ANSI_HIGHLIGHT_GREEN_UNDERLINE`
  - `ANSI_HIGHLIGHT_YELLOW_UNDERLINE` (macro, line 85) `#define ANSI_HIGHLIGHT_YELLOW_UNDERLINE`
  - `ANSI_HIGHLIGHT_BLUE_UNDERLINE` (macro, line 86) `#define ANSI_HIGHLIGHT_BLUE_UNDERLINE`
  - `ANSI_HIGHLIGHT_MAGENTA_UNDERLINE` (macro, line 87) `#define ANSI_HIGHLIGHT_MAGENTA_UNDERLINE`
  - `ANSI_HIGHLIGHT_GREY_UNDERLINE` (macro, line 88) `#define ANSI_HIGHLIGHT_GREY_UNDERLINE`
  - `ANSI_UNDERLINE` (macro, line 91) `#define ANSI_UNDERLINE`
  - `ANSI_ADD_UNDERLINE` (macro, line 92) `#define ANSI_ADD_UNDERLINE`
  - `ANSI_ADD_UNDERLINE_GREY` (macro, line 93) `#define ANSI_ADD_UNDERLINE_GREY`
  - `ANSI_HIGHLIGHT` (macro, line 94) `#define ANSI_HIGHLIGHT`
  - `ANSI_HIGHLIGHT_UNDERLINE` (macro, line 95) `#define ANSI_HIGHLIGHT_UNDERLINE`
  - `ANSI_HIGHLIGHT_GREY_FALLBACK` (macro, line 98) `#define ANSI_HIGHLIGHT_GREY_FALLBACK`
  - `ANSI_HIGHLIGHT_GREY_FALLBACK_UNDERLINE` (macro, line 99) `#define ANSI_HIGHLIGHT_GREY_FALLBACK_UNDERLINE`
  - `ANSI_HIGHLIGHT_YELLOW_FALLBACK` (macro, line 100) `#define ANSI_HIGHLIGHT_YELLOW_FALLBACK`
  - `ANSI_HIGHLIGHT_YELLOW_FALLBACK_UNDERLINE` (macro, line 101) `#define ANSI_HIGHLIGHT_YELLOW_FALLBACK_UNDERLINE`
  - `ANSI_BACKGROUND_BLUE` (macro, line 104) `#define ANSI_BACKGROUND_BLUE`
  - `ANSI_NORMAL` (macro, line 107) `#define ANSI_NORMAL`
  - `DEFINE_ANSI_FUNC` (macro, line 109) `#define DEFINE_ANSI_FUNC(name, NAME)`
  - `DEFINE_ANSI_FUNC_256` (macro, line 120) `#define DEFINE_ANSI_FUNC_256(name, NAME, FALLBACK)`
  - `DEFINE_ANSI_FUNC_UNDERLINE` (macro, line 183) `#define DEFINE_ANSI_FUNC_UNDERLINE(name, NAME)`
  - `DEFINE_ANSI_FUNC_UNDERLINE_256` (macro, line 189) `#define DEFINE_ANSI_FUNC_UNDERLINE_256(name, NAME, FALLBACK)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/ac-power/ac-power.c`, `src/analyze/analyze-architectures.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-image-policy.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-timespan.c`, `src/analyze/analyze-timestamp.c`, `src/basic/ansi-color.c`, `src/basic/log.c`, `src/basic/terminal-util.c`, `src/core/emergency-action.c`, `src/core/job.c`, `src/core/transaction.c`, `src/core/unit.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/factory-reset/factory-reset-tool.c`, `src/home/homectl-recovery-key.c`, `src/import/export.c`, `src/import/import-fs.c`, `src/import/import.c`, `src/import/pull.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-show.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/mute-console/mute-console.c`, `src/network/networkctl-journal.c`, `src/network/networkctl-util.c`, `src/report/report.c`, `src/sbsign/sbsign.c`, `src/shared/ask-password-api.c`, `src/shared/blockdev-list.c`, `src/shared/bus-unit-procs.c`, `src/shared/cgroup-show.c`, `src/shared/libfido2-util.c`, `src/shared/parse-argument.c`, `src/shared/pretty-print.h`, `src/shared/ptyfwd.c`, `src/shared/qrcode-util.c`, `src/shared/tpm2-util.c`, `src/ssh-generator/ssh-issue.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-start-unit.c`, `src/sysupdate/sysupdate-update-set-flags.c`, `src/test/test-ellipsize.c`, `src/test/test-format-table.c`, `src/test/test-image-policy.c`, `src/test/test-terminal-util.c`, `src/udev/udev-dump.c`, `src/udev/udevadm-info.c`

## src/basic/architecture.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uname_architecture` (function, line 9) `Architecture uname_architecture(void)`
- Depends on: `src/basic/architecture.h`, `src/basic/string-table.h`, `src/basic/string-util.h`

## src/basic/architecture.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Architecture` (enum, line 12)
  - `native_architecture` (macro, line 64) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 66) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 68) `#    define LIB_ARCH_TUPLE`
  - `ARCHITECTURE_SECONDARY` (macro, line 70) `#  define ARCHITECTURE_SECONDARY`
  - `native_architecture` (macro, line 72) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 73) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 76) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 77) `#    define LIB_ARCH_TUPLE`
  - `ARCHITECTURE_SECONDARY` (macro, line 78) `#    define ARCHITECTURE_SECONDARY`
  - `native_architecture` (macro, line 80) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 81) `#    define LIB_ARCH_TUPLE`
  - `ARCHITECTURE_SECONDARY` (macro, line 82) `#    define ARCHITECTURE_SECONDARY`
  - `native_architecture` (macro, line 86) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 88) `#      define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 90) `#      define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 93) `#    define native_architecture()`
  - `native_architecture` (macro, line 97) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 98) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 100) `#  define native_architecture()`
  - `native_architecture` (macro, line 103) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 104) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 106) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 107) `#  define LIB_ARCH_TUPLE`
  - `ARCHITECTURE_SECONDARY` (macro, line 108) `#  define ARCHITECTURE_SECONDARY`
  - `native_architecture` (macro, line 110) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 111) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 113) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 114) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 116) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 117) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 120) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 121) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 123) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 124) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 128) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 129) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 131) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 132) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 136) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 137) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 139) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 140) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 143) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 144) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 147) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 148) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 150) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 151) `#    define LIB_ARCH_TUPLE`
  - `ARCHITECTURE_SECONDARY` (macro, line 152) `#    define ARCHITECTURE_SECONDARY`
  - `native_architecture` (macro, line 156) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 159) `#        define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 161) `#        define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 164) `#      define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 167) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 170) `#        define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 172) `#        define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 175) `#      define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 179) `#  define native_architecture()`
  - `native_architecture` (macro, line 182) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 184) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 186) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 188) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 190) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 192) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 194) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 196) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 198) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 201) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 203) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 205) `#    define LIB_ARCH_TUPLE`
  - `LIB_ARCH_TUPLE` (macro, line 207) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 212) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 213) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 215) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 216) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 218) `#  define native_architecture()`
  - `native_architecture` (macro, line 221) `#  define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 222) `#  define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 225) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 226) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 228) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 229) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 235) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 236) `#    define LIB_ARCH_TUPLE`
  - `native_architecture` (macro, line 238) `#    define native_architecture()`
  - `LIB_ARCH_TUPLE` (macro, line 239) `#    define LIB_ARCH_TUPLE`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-architectures.c`, `src/basic/architecture.c`, `src/basic/process-util.c`, `src/core/dbus-manager.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/varlink-manager.c`, `src/dissect/dissect.c`, `src/import/oci-util.c`, `src/import/pull-oci.c`, `src/libsystemd/sd-path/sd-path.c`, `src/shared/condition.c`, `src/shared/dissect-image.c`, `src/shared/dissect-image.h`, `src/shared/extension-util.c`, `src/shared/gpt.h`, `src/shared/specifier.c`, `src/shared/vpick.c`, `src/shared/vpick.h`, `src/test/test-architecture.c`, `src/test/test-condition.c`, `src/test/test-gpt.c`, `src/test/test-process-util.c`, `src/test/test-tables.c`, `src/test/test-tpm2.c`, `src/udev/udev-rules.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/vpick/vpick-tool.c`

## src/basic/argv-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `save_argc_argv` (function, line 21) `void save_argc_argv(int argc, char **argv)`
  - `invoked_as` (function, line 31) `bool invoked_as(char *argv[], const char *token)`
  - `invoked_by_systemd` (function, line 41) `bool invoked_by_systemd(void)`
  - `argv_looks_like_help` (function, line 65) `bool argv_looks_like_help(int argc, char **argv)`
  - `update_argv` (function, line 90) `static int update_argv(const char name[], size_t l)`
  - `rename_process_full` (function, line 175) `int rename_process_full(const char *comm, const char *invocation)`
- Depends on: `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`, `src/include/override/sys/mman.h`

## src/basic/argv-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rename_process` (function, line 16) `static inline int rename_process(const char *name)`
  - `save_argc_argv` (function, line 9) `void save_argc_argv(int argc, char **argv);`
  - `invoked_as` (function, line 11) `bool invoked_as(char *argv[], const char *token);`
  - `invoked_by_systemd` (function, line 12) `bool invoked_by_systemd(void);`
  - `argv_looks_like_help` (function, line 13) `bool argv_looks_like_help(int argc, char **argv);`
  - `rename_process_full` (function, line 15) `int rename_process_full(const char *comm, const char *invocation);`
  - `saved_argc` (variable, line 6) `extern int saved_argc;`
  - `saved_argv` (variable, line 7) `extern char **saved_argv;`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/backlight/backlight.c`, `src/basic/argv-util.c`, `src/basic/log.c`, `src/basic/process-util.c`, `src/boot/test-bcd.c`, `src/boot/test-efi-string.c`, `src/core/exec-invoke.c`, `src/core/executor.c`, `src/core/main.c`, `src/cryptsetup/cryptsetup.c`, `src/dissect/dissect.c`, `src/fstab-generator/fstab-generator.c`, `src/integritysetup/integritysetup.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-bus/test-bus-address.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/libsystemd/sd-login/test-login.c`, `src/login/test-session-properties.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/mstack/mstack-tool.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-varlink-metrics.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nsresourced/nsresourcework.c`, `src/resolve/resolvectl.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/run/run.c`, `src/shared/generator.c`, `src/shared/main-func.c`, `src/shared/tests.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl.c`, `src/test/test-argv-util.c`, `src/test/test-chase.c`, `src/test/test-copy.c`, `src/test/test-execute.c`, `src/test/test-fiemap.c`, `src/test/test-fs-util.c`, `src/test/test-path-util.c`, `src/test/test-process-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-unit-file.c`, `src/udev/udevadm.c`, `src/userdb/userwork.c`, `src/veritysetup/veritysetup.c`

## src/basic/arphrd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `arphrd_from_name` (function, line 15) `int arphrd_from_name(const char *name)`
  - `arphrd_to_hw_addr_len` (function, line 27) `size_t arphrd_to_hw_addr_len(uint16_t arphrd)`
  - `lookup_arphrd` (function, line 10) `static const struct arphrd_name* lookup_arphrd(register const char *str, register GPERF_LEN_TYPE len);`
- Depends on: `src/basic/arphrd-util.h`, `src/include/musl/string.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/if_infiniband.h`

## src/basic/arphrd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/arphrd-util.c`, `src/network/netdev/netdev.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-link.c`, `src/shared/netif-util.c`, `src/test/test-arphrd-util.c`, `src/udev/net/link-config.c`

## src/basic/assert-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_assert` (function, line 14) `static void log_assert(
        int level,
        const char *text,
        const char *file,
  ...`
  - `log_assert_failed` (function, line 36) `_noreturn_ void log_assert_failed(const char *text, const char *file, int line, const char *func)`
  - `log_assert_failed_unreachable` (function, line 42) `_noreturn_ void log_assert_failed_unreachable(const char *file, int line, const char *func)`
  - `log_assert_failed_return` (function, line 48) `void log_assert_failed_return(const char *text, const char *file, int line, const char *func)`
- Depends on: `src/basic/assert-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`

## src/basic/assert-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `log_assert_failed_return` (function, line 10) `void log_assert_failed_return(const char *text, const char *file, int line, const char *func);`
  - `assert_log` (macro, line 12) `#define assert_log(expr)`
  - `assert_return` (macro, line 17) `#define assert_return(expr, r)`
  - `assert_return_errno` (macro, line 23) `#define assert_return_errno(expr, r, err)`
- Depends on: `src/fundamental/assert-fundamental.h`
- Imported by: `src/basic/assert-util.c`, `src/basic/basic-forward.h`, `src/basic/cleanup-util.h`, `src/shared/nss-util.c`

## src/basic/audit-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `audit_read_field` (function, line 13) `static int audit_read_field(const PidRef *pid, const char *field, char **ret)`
  - `audit_session_from_pid` (function, line 53) `int audit_session_from_pid(const PidRef *pid, uint32_t *ret_id)`
  - `audit_loginuid_from_pid` (function, line 75) `int audit_loginuid_from_pid(const PidRef *pid, uid_t *ret_uid)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/user-util.h`, `src/basic/virt.h`

## src/basic/audit-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `audit_session_is_valid` (function, line 11) `static inline bool audit_session_is_valid(uint32_t id)`
  - `audit_session_from_pid` (function, line 8) `int audit_session_from_pid(const PidRef *pid, uint32_t *ret_id);`
  - `audit_loginuid_from_pid` (function, line 9) `int audit_loginuid_from_pid(const PidRef *pid, uid_t *ret_uid);`
  - `AUDIT_SESSION_INVALID` (macro, line 6) `#define AUDIT_SESSION_INVALID`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/audit-util.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/login/logind-dbus.c`, `src/login/logind-session.c`, `src/test/test-audit-util.c`

## src/basic/basic-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dirent` (struct, line 29)
  - `ether_addr` (struct, line 30)
  - `fiemap` (struct, line 31)
  - `file_handle` (struct, line 32)
  - `glob_t` (struct, line 33)
  - `group` (struct, line 34)
  - `icmp6_hdr` (struct, line 35)
  - `in_addr` (struct, line 36)
  - `in6_addr` (struct, line 37)
  - `inotify_event` (struct, line 38)
  - `iovec` (struct, line 39)
  - `mount_attr` (struct, line 40)
  - `msghdr` (struct, line 41)
  - `passwd` (struct, line 42)
  - `pollfd` (struct, line 43)
  - `rlimit` (struct, line 44)
  - `sgrp` (struct, line 45)
  - `shadow` (struct, line 46)
  - `signalfd_siginfo` (struct, line 47)
  - `siphash` (struct, line 48)
  - `sockaddr` (struct, line 49)
  - `spwd` (struct, line 50)
  - `stat` (struct, line 51)
  - `statfs` (struct, line 52)
  - `statx_timestamp` (struct, line 53)
  - `statx` (struct, line 54)
  - `termios` (struct, line 55)
  - `tm` (struct, line 56)
  - `ucred` (struct, line 57)
  - `fdisk_context` (struct, line 68)
  - `fdisk_table` (struct, line 69)
  - `crypt_device` (struct, line 70)
  - `hash_ops` (struct, line 79)
  - `hw_addr_data` (struct, line 80)
  - `in_addr_data` (struct, line 81)
  - `iovec_wrapper` (struct, line 82)
  - `bpf_map_type` (enum, line 66)
  - `in_addr_union` (union, line 83)
  - `sockaddr_union` (union, line 84)
  - `usec_t` (type_alias, line 23) `typedef uint64_t usec_t;`
  - `nsec_t` (type_alias, line 25) `typedef uint64_t nsec_t;`
  - `FILE` (type_alias, line 61) `typedef struct _IO_FILE FILE;`
  - `DIR` (type_alias, line 62) `typedef struct __dirstream DIR;`
  - `comparison_fn_t` (type_alias, line 76) `typedef compare_func_t comparison_fn_t;`
  - `Hashmap` (type_alias, line 103) `typedef struct Hashmap Hashmap;`
  - `HashmapBase` (type_alias, line 105) `typedef struct HashmapBase HashmapBase;`
  - `IteratedCache` (type_alias, line 106) `typedef struct IteratedCache IteratedCache;`
  - `Iterator` (type_alias, line 107) `typedef struct Iterator Iterator;`
  - `OrderedHashmap` (type_alias, line 108) `typedef struct OrderedHashmap OrderedHashmap;`
  - `OrderedSet` (type_alias, line 109) `typedef struct OrderedSet OrderedSet;`
  - `Set` (type_alias, line 110) `typedef struct Set Set;`
  - `dual_timestamp` (type_alias, line 111) `typedef struct dual_timestamp dual_timestamp;`
  - `triple_timestamp` (type_alias, line 113) `typedef struct triple_timestamp triple_timestamp;`
  - `ConfFile` (type_alias, line 114) `typedef struct ConfFile ConfFile;`
  - `LockFile` (type_alias, line 115) `typedef struct LockFile LockFile;`
  - `PidRef` (type_alias, line 116) `typedef struct PidRef PidRef;`
  - `Prioq` (type_alias, line 117) `typedef struct Prioq Prioq;`
  - `RateLimit` (type_alias, line 118) `typedef struct RateLimit RateLimit;`
  - `SocketAddress` (type_alias, line 119) `typedef struct SocketAddress SocketAddress;`
  - `AT_FDCWD` (macro, line 128) `#define AT_FDCWD`
  - `AT_FDCWD` (macro, line 130) `#define AT_FDCWD`
  - `AT_EMPTY_PATH` (macro, line 132) `#define AT_EMPTY_PATH`
  - `AT_SYMLINK_FOLLOW` (macro, line 133) `#define AT_SYMLINK_FOLLOW`
  - `AT_SYMLINK_NOFOLLOW` (macro, line 134) `#define AT_SYMLINK_NOFOLLOW`
  - `MODE_INVALID` (macro, line 136) `#define MODE_INVALID`
  - `UID_INVALID` (macro, line 138) `#define UID_INVALID`
  - `GID_INVALID` (macro, line 139) `#define GID_INVALID`
  - `USEC_INFINITY` (macro, line 141) `#define USEC_INFINITY`
  - `NSEC_INFINITY` (macro, line 142) `#define NSEC_INFINITY`
  - `ERRNO_MAX` (macro, line 145) `#define ERRNO_MAX`
- Depends on: `src/basic/assert-util.h`, `src/basic/cleanup-util.h`, `src/basic/macro.h`, `src/fundamental/string-table-fundamental.h`, `src/include/uapi/linux/limits.h`, `src/include/uapi/linux/sched/types.h`, `src/include/uapi/linux/stddef.h`
- Imported by: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/architecture.h`, `src/basic/argv-util.h`, `src/basic/arphrd-util.h`, `src/basic/audit-util.h`, `src/basic/bitfield.h`, `src/basic/btrfs.h`, `src/basic/bus-label.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/capsule-util.h`, `src/basic/cgroup-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/compress.h`, `src/basic/conf-files.h`, `src/basic/confidential-virt.h`, `src/basic/device-nodes.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/dlfcn-util.h`, `src/basic/dns-def.h`, `src/basic/efivars.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/filesystems.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/gcrypt-util.h`, `src/basic/glob-util.h`, `src/basic/glyph-util.h`, `src/basic/gunicode.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/hmac.h`, `src/basic/hostname-util.h`, `src/basic/in-addr-util.h`, `src/basic/initrd-util.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/iterator.h`, `src/basic/keyring-util.h`, `src/basic/label.h`, `src/basic/limits-util.h`, `src/basic/list.h`, `src/basic/locale-util.h`, `src/basic/lock-util.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/login-util.h`, `src/basic/math-util.h`, `src/basic/memfd-util.h`, `src/basic/memory-util.h`, `src/basic/mempool.h`, `src/basic/memstream-util.h`, `src/basic/mkdir.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/nulstr-util.h`, `src/basic/ordered-set.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pcapng.h`, `src/basic/percent-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/prioq.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`, `src/basic/psi-util.h`, `src/basic/pthread-util.h`, `src/basic/random-util.h`, `src/basic/ratelimit.h`, `src/basic/raw-clone.h`, `src/basic/recurse-dir.h`, `src/basic/replace-var.h`, `src/basic/rlimit-util.h`, `src/basic/runtime-scope.h`, `src/basic/set.h`, `src/basic/sha256.h`, `src/basic/sigbus.h`, `src/basic/signal-util.h`, `src/basic/siphash24.h`, `src/basic/socket-util.h`, `src/basic/sort-util.h`, `src/basic/sparse-endian.h`, `src/basic/stat-util.h`, `src/basic/static-destruct.h`, `src/basic/stdio-util.h`, `src/basic/strbuf.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/sync-util.h`, `src/basic/sysctl-util.h`, `src/basic/syslog-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/uid-classification.h`, `src/basic/uid-range.h`, `src/basic/umask-util.h`, `src/basic/unaligned.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/basic/xattr-util.h`, `src/coredump/coredump-forward.h`, `src/import/oci-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/shared/log-assert-critical.h`

## src/basic/bitfield.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UNIQ_T` (function, line 9) `int UNIQ_T(_i, uniq) = (i);`
  - `_INDEX_TO_MASK` (macro, line 7) `#define _INDEX_TO_MASK(type, i, uniq)`
  - `INDEX_TO_MASK` (macro, line 14) `#define INDEX_TO_MASK(type, i)`
  - `INDEXES_TO_MASK` (macro, line 25) `#define INDEXES_TO_MASK(type, ...)`
  - `UNIQ_INDEXES_TO_MASK` (macro, line 27) `#define UNIQ_INDEXES_TO_MASK(type, uniq, ...)`
  - `SET_BIT` (macro, line 38) `#define SET_BIT(bits, i)`
  - `CLEAR_BIT` (macro, line 39) `#define CLEAR_BIT(bits, i)`
  - `BIT_SET` (macro, line 40) `#define BIT_SET(bits, i)`
  - `SET_BITS` (macro, line 44) `#define SET_BITS(bits, ...)`
  - `CLEAR_BITS` (macro, line 45) `#define CLEAR_BITS(bits, ...)`
  - `BITS_SET` (macro, line 46) `#define BITS_SET(bits, ...)`
  - `BIT_FOREACH` (macro, line 49) `#define BIT_FOREACH(index, bits)`
  - `_BIT_FOREACH` (macro, line 50) `#define _BIT_FOREACH(index, bits, uniq)`
  - `BIT_FIRST_SET` (macro, line 57) `#define BIT_FIRST_SET(bits)`
  - `BIT_NEXT_SET` (macro, line 58) `#define BIT_NEXT_SET(bits, prev)`
  - `UNIQ_BIT_NEXT_SET` (macro, line 60) `#define UNIQ_BIT_NEXT_SET(bits, prev, uniq)`
  - `_BIT_NEXT_SET` (macro, line 69) `#define _BIT_NEXT_SET(bits, prev, next)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/chattr-util.c`, `src/basic/compress.c`, `src/basic/stat-util.c`, `src/busctl/busctl.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/namespace.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/debug-generator/debug-generator.c`, `src/home/homectl.c`, `src/hostname/hostnamed.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/login/logind-action.c`, `src/login/logind-dbus.c`, `src/network/networkd-address.c`, `src/network/networkd-link.c`, `src/network/networkd-route-util.c`, `src/network/networkd-util.c`, `src/pcrlock/pcrlock.c`, `src/shared/condition.c`, `src/shared/cpu-set-util.c`, `src/shared/exec-util.c`, `src/shared/fdisk-util.c`, `src/shared/group-record.c`, `src/shared/tpm2-util.c`, `src/shared/tpm2-util.h`, `src/shared/user-record.c`, `src/shared/user-record.h`, `src/shared/userdb.c`, `src/shared/vpick.c`, `src/test/test-bitfield.c`, `src/test/test-display-quota.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-builtin.c`, `src/userdb/userdbctl.c`

## src/basic/btrfs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `btrfs_validate_subvolume_name` (function, line 14) `int btrfs_validate_subvolume_name(const char *name)`
  - `extract_subvolume_name` (function, line 25) `static int extract_subvolume_name(const char *path, char **ret)`
  - `btrfs_subvol_make` (function, line 44) `int btrfs_subvol_make(int dir_fd, const char *path)`
  - `btrfs_subvol_make_fallback` (function, line 78) `int btrfs_subvol_make_fallback(int dir_fd, const char *path, mode_t mode)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/btrfs.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/btrfs.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/btrfs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BtrfsSubvolFlags` (enum, line 6)
  - `btrfs_validate_subvolume_name` (function, line 14) `int btrfs_validate_subvolume_name(const char *name);`
  - `btrfs_subvol_make` (function, line 16) `int btrfs_subvol_make(int dir_fd, const char *path);`
  - `btrfs_subvol_make_fallback` (function, line 18) `int btrfs_subvol_make_fallback(int dir_fd, const char *path, mode_t mode);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/btrfs.c`, `src/basic/fs-util.c`, `src/basic/mkdir.c`

## src/basic/bus-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_label_escape` (function, line 10) `char* bus_label_escape(const char *s)`
  - `bus_label_unescape_n` (function, line 45) `char* bus_label_unescape_n(const char *f, size_t l)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/hexdecoct.h`, `src/basic/string-util.h`, `src/include/musl/stdlib.h`

## src/basic/bus-label.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_label_unescape` (function, line 9) `static inline char* bus_label_unescape(const char *f)`
  - `bus_label_escape` (function, line 6) `char* bus_label_escape(const char *s);`
  - `bus_label_unescape_n` (function, line 7) `char* bus_label_unescape_n(const char *f, size_t l);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/bus-label.c`, `src/basic/unit-def.c`, `src/fuzz/fuzz-bus-label.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`, `src/machine/image-dbus.c`, `src/machine/machine-dbus.c`, `src/shared/bus-util.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`

## src/basic/capability-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capability_to_name` (function, line 20) `const char* capability_to_name(int id)`
  - `capability_to_string` (function, line 29) `const char* capability_to_string(int id, char buf[static CAPABILITY_TO_STRING_MAX])`
  - `capability_from_name` (function, line 45) `int capability_from_name(const char *name)`
  - `cap_last_cap` (function, line 72) `* will return one higher than cap_last_cap(). */
unsigned capability_list_length(void)`
  - `capability_set_to_string` (function, line 77) `int capability_set_to_string(uint64_t set, char **ret)`
  - `capability_set_to_string_negative` (function, line 105) `int capability_set_to_string_negative(uint64_t set, char **ret)`
  - `capability_set_to_strv` (function, line 136) `int capability_set_to_strv(uint64_t set, char ***ret)`
  - `capability_set_from_string` (function, line 160) `int capability_set_from_string(const char *s, uint64_t *ret)`
  - `lookup_capability` (function, line 15) `static const struct capability_name* lookup_capability(register const char *str, register GPERF_LEN_TYPE len);`
  - `way` (function, line 112) `* way (i.e. listing only caps that are missing from the full set) and return the shorter version of * the two. */ r = capability_set_to_string(set, &a);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`

## src/basic/capability-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `capability_to_name` (function, line 11) `const char* capability_to_name(int id);`
  - `capability_to_string` (function, line 12) `const char* capability_to_string(int id, char buf[static CAPABILITY_TO_STRING_MAX]);`
  - `capability_from_name` (function, line 15) `int capability_from_name(const char *name);`
  - `capability_list_length` (function, line 16) `unsigned capability_list_length(void);`
  - `capability_set_to_string` (function, line 18) `int capability_set_to_string(uint64_t set, char **ret);`
  - `capability_set_to_string_negative` (function, line 19) `int capability_set_to_string_negative(uint64_t set, char **ret);`
  - `capability_set_to_strv` (function, line 20) `int capability_set_to_strv(uint64_t set, char ***ret);`
  - `capability_set_from_string` (function, line 21) `int capability_set_from_string(const char *s, uint64_t *ret);`
  - `CAPABILITY_TO_STRING_MAX` (macro, line 9) `#define CAPABILITY_TO_STRING_MAX`
  - `CAPABILITY_TO_STRING` (macro, line 13) `#define CAPABILITY_TO_STRING(id)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-capability.c`, `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/parse-util.c`, `src/core/dbus-execute.c`, `src/core/execute.c`, `src/core/varlink-execute.c`, `src/home/homectl.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/login/pam_systemd.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/condition.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/test/test-capability-list.c`, `src/test/test-capability-util.c`

## src/basic/capability-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capability_get` (function, line 23) `int capability_get(CapabilityQuintet *ret)`
  - `capability_apply` (function, line 46) `static int capability_apply(const CapabilityQuintet *q)`
  - `cap_last_cap` (function, line 69) `unsigned cap_last_cap(void)`
  - `have_effective_cap` (function, line 123) `int have_effective_cap(unsigned cap)`
  - `have_inheritable_cap` (function, line 136) `int have_inheritable_cap(unsigned cap)`
  - `capability_ambient_set_apply` (function, line 149) `int capability_ambient_set_apply(uint64_t set, bool also_inherit)`
  - `capability_gain_cap_setpcap` (function, line 198) `int capability_gain_cap_setpcap(void)`
  - `capability_bounding_set_drop` (function, line 223) `int capability_bounding_set_drop(uint64_t keep, bool right_now)`
  - `drop_from_file` (function, line 277) `static int drop_from_file(const char *fn, uint64_t keep)`
  - `capability_bounding_set_drop_usermode` (function, line 303) `int capability_bounding_set_drop_usermode(uint64_t keep)`
  - `drop_privileges` (function, line 317) `int drop_privileges(uid_t uid, gid_t gid, uint64_t keep_capabilities)`
  - `change_capability` (function, line 365) `static int change_capability(unsigned cap, bool b)`
  - `drop_capability` (function, line 388) `int drop_capability(unsigned cap)`
  - `keep_capability` (function, line 392) `int keep_capability(unsigned cap)`
  - `capability_quintet_mangle` (function, line 396) `bool capability_quintet_mangle(CapabilityQuintet *q)`
  - `capability_quintet_enforce` (function, line 424) `int capability_quintet_enforce(const CapabilityQuintet *q)`
  - `capability_get_ambient` (function, line 509) `int capability_get_ambient(uint64_t *ret)`
  - `pidref_get_capability` (function, line 527) `int pidref_get_capability(const PidRef *pidref, CapabilityQuintet *ret)`
  - `FOREACH_ELEMENT` (function, line 565) `FOREACH_ELEMENT(i, fields)`
  - `exec` (function, line 322) `* across exec() anymore, unless our binary has the capability configured in the file system, which * we want to avoid. */ if (setresgid(gid, gid, gid) < 0) return log_error_errno(errno, "Failed to cha`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sys/syscall.h`

## src/basic/capability-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CapabilityQuintet` (struct, line 24)
  - `effective` (type_alias, line 23) `typedef struct CapabilityQuintet { /* Stores all five types of capabilities in one go. */ uint64_t effective;`
  - `capability_is_set` (function, line 42) `static inline bool capability_is_set(uint64_t v)`
  - `all_capabilities` (function, line 62) `static inline uint64_t all_capabilities(void)`
  - `cap_test_all` (function, line 66) `static inline bool cap_test_all(uint64_t caps)`
  - `capability_quintet_is_set` (function, line 70) `static inline bool capability_quintet_is_set(const CapabilityQuintet *q)`
  - `capability_quintet_is_fully_set` (function, line 78) `static inline bool capability_quintet_is_fully_set(const CapabilityQuintet *q)`
  - `capability_quintet_equal` (function, line 86) `static inline bool capability_quintet_equal(const CapabilityQuintet *a, const CapabilityQuintet *b)`
  - `capability_get` (function, line 46) `int capability_get(CapabilityQuintet *ret);`
  - `cap_last_cap` (function, line 48) `unsigned cap_last_cap(void);`
  - `have_effective_cap` (function, line 49) `int have_effective_cap(unsigned cap);`
  - `have_inheritable_cap` (function, line 50) `int have_inheritable_cap(unsigned cap);`
  - `capability_gain_cap_setpcap` (function, line 51) `int capability_gain_cap_setpcap(void);`
  - `capability_bounding_set_drop` (function, line 52) `int capability_bounding_set_drop(uint64_t keep, bool right_now);`
  - `capability_bounding_set_drop_usermode` (function, line 53) `int capability_bounding_set_drop_usermode(uint64_t keep);`
  - `capability_ambient_set_apply` (function, line 55) `int capability_ambient_set_apply(uint64_t set, bool also_inherit);`
  - `drop_privileges` (function, line 57) `int drop_privileges(uid_t uid, gid_t gid, uint64_t keep_capabilities);`
  - `drop_capability` (function, line 59) `int drop_capability(unsigned cap);`
  - `keep_capability` (function, line 60) `int keep_capability(unsigned cap);`
  - `capability_quintet_mangle` (function, line 97) `bool capability_quintet_mangle(CapabilityQuintet *q);`
  - `capability_quintet_enforce` (function, line 99) `int capability_quintet_enforce(const CapabilityQuintet *q);`
  - `capability_get_ambient` (function, line 101) `int capability_get_ambient(uint64_t *ret);`
  - `pidref_get_capability` (function, line 103) `int pidref_get_capability(const PidRef *pidref, CapabilityQuintet *ret);`
  - `CAP_MASK_UNSET` (macro, line 10) `#define CAP_MASK_UNSET`
  - `CAP_MASK_ALL` (macro, line 13) `#define CAP_MASK_ALL`
  - `CAP_LIMIT` (macro, line 17) `#define CAP_LIMIT`
  - `CAP_TO_MASK_CORRECTED` (macro, line 22) `#define CAP_TO_MASK_CORRECTED(x)`
  - `CAPABILITY_QUINTET_NULL` (macro, line 33) `#define CAPABILITY_QUINTET_NULL`
- Depends on: `src/basic/basic-forward.h`, `src/include/uapi/linux/capability.h`
- Imported by: `src/analyze/analyze-capability.c`, `src/analyze/analyze-security.c`, `src/basic/argv-util.c`, `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/namespace-util.c`, `src/basic/parse-util.c`, `src/basic/process-util.c`, `src/core/audit-fd.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/kmod-setup.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/coredump/coredump-submit.c`, `src/dissect/dissect.c`, `src/home/homectl.c`, `src/import/import-common.c`, `src/journal/journald-context.h`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/login/pam_systemd.c`, `src/network/networkd-manager.c`, `src/network/networkd.c`, `src/nspawn/nspawn-settings.h`, `src/nspawn/nspawn.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved.c`, `src/run/run.c`, `src/shared/condition.c`, `src/shared/user-record-show.c`, `src/sysext/sysext.c`, `src/test/test-capability-list.c`, `src/test/test-capability-util.c`, `src/test/test-dev-setup.c`, `src/test/test-execute.c`, `src/test/test-id128.c`, `src/test/test-load-fragment.c`, `src/test/test-loop-block.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace-util.c`, `src/test/test-parse-util.c`, `src/test/test-reread-partition-table.c`, `src/test/test-rlimit-util.c`, `src/test/test-rm-rf.c`, `src/test/test-seccomp.c`, `src/tmpfiles/tmpfiles.c`, `src/vmspawn/vmspawn.c`

## src/basic/capsule-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `capsule_name_is_valid` (function, line 9) `int capsule_name_is_valid(const char *name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capsule-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/user-util.h`

## src/basic/capsule-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `capsule_name_is_valid` (function, line 6) `int capsule_name_is_valid(const char *name);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/capsule-util.c`, `src/basic/cgroup-util.c`, `src/busctl/busctl.c`, `src/run/run.c`, `src/shared/bus-util.c`, `src/systemctl/systemctl.c`

## src/basic/cgroup-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cg_is_available` (function, line 38) `int cg_is_available(void)`
  - `cg_path_open` (function, line 51) `int cg_path_open(const char *path)`
  - `cg_cgroupid_open` (function, line 62) `int cg_cgroupid_open(int cgroupfs_fd, uint64_t id)`
  - `cg_path_from_cgroupid` (function, line 86) `int cg_path_from_cgroupid(int cgroupfs_fd, uint64_t id, char **ret)`
  - `cg_enumerate_processes` (function, line 107) `int cg_enumerate_processes(const char *path, FILE **ret)`
  - `cg_read_pid` (function, line 126) `int cg_read_pid(FILE *f, pid_t *ret, CGroupFlags flags)`
  - `cg_read_pidref` (function, line 163) `int cg_read_pidref(FILE *f, PidRef *ret, CGroupFlags flags)`
  - `cg_kill_supported` (function, line 193) `bool cg_kill_supported(void)`
  - `cg_enumerate_subgroups` (function, line 209) `int cg_enumerate_subgroups(const char *path, DIR **ret)`
  - `cg_read_subgroup` (function, line 230) `int cg_read_subgroup(DIR *d, char **ret)`
  - `FOREACH_DIRENT_ALL` (function, line 234) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `cg_kill` (function, line 248) `int cg_kill(
                const char *path,
                int sig,
                CGroupFla...`
  - `cg_kill_recursive` (function, line 353) `int cg_kill_recursive(
                const char *path,
                int sig,
               ...`
  - `cg_kill_kernel_sigkill` (function, line 409) `int cg_kill_kernel_sigkill(const char *path)`
  - `cg_get_path` (function, line 432) `int cg_get_path(const char *path, const char *suffix, char **ret)`
  - `cg_set_xattr` (function, line 448) `int cg_set_xattr(const char *path, const char *name, const void *value, size_t size, int flags)`
  - `cg_get_xattr` (function, line 463) `int cg_get_xattr(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `cg_get_xattr_bool` (function, line 477) `int cg_get_xattr_bool(const char *path, const char *name)`
  - `cg_remove_xattr` (function, line 491) `int cg_remove_xattr(const char *path, const char *name)`
  - `cg_pid_get_path` (function, line 505) `int cg_pid_get_path(pid_t pid, char **ret_path)`
  - `cg_pidref_get_path` (function, line 556) `int cg_pidref_get_path(const PidRef *pidref, char **ret_path)`
  - `cg_is_empty` (function, line 584) `int cg_is_empty(const char *path)`
  - `cg_split_spec` (function, line 606) `int cg_split_spec(const char *spec, char **ret_controller, char **ret_path)`
  - `cg_get_root_path` (function, line 668) `int cg_get_root_path(char **ret_path)`
  - `cg_shift_path` (function, line 686) `int cg_shift_path(const char *cgroup, const char *root, const char **ret_shifted)`
  - `cg_pid_get_path_shifted` (function, line 708) `int cg_pid_get_path_shifted(pid_t pid, const char *root, char **ret_cgroup)`
  - `cg_path_decode_unit` (function, line 732) `int cg_path_decode_unit(const char *cgroup, char **ret_unit)`
  - `valid_slice_name` (function, line 751) `static bool valid_slice_name(const char *p, size_t n)`
  - `skip_slices` (function, line 764) `static const char* skip_slices(const char *p)`
  - `cg_path_get_unit_full` (function, line 782) `int cg_path_get_unit_full(const char *path, char **ret_unit, char **ret_subgroup)`
  - `cg_path_get_unit_path` (function, line 822) `int cg_path_get_unit_path(const char *path, char **ret)`
  - `cg_pid_get_unit_full` (function, line 844) `int cg_pid_get_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup)`
  - `cg_pidref_get_unit_full` (function, line 855) `int cg_pidref_get_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup)`
  - `skip_session` (function, line 879) `static const char* skip_session(const char *p)`
  - `skip_user_manager` (function, line 911) `static const char* skip_user_manager(const char *p)`
  - `skip_user_prefix` (function, line 947) `static const char* skip_user_prefix(const char *path)`
  - `cg_path_get_user_unit_full` (function, line 964) `int cg_path_get_user_unit_full(const char *path, char **ret_unit, char **ret_subgroup)`
  - `cg_pid_get_user_unit_full` (function, line 978) `int cg_pid_get_user_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup)`
  - `cg_pidref_get_user_unit_full` (function, line 989) `int cg_pidref_get_user_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup)`
  - `cg_path_get_machine_name` (function, line 1013) `int cg_path_get_machine_name(const char *path, char **ret_machine)`
  - `cg_pid_get_machine_name` (function, line 1026) `int cg_pid_get_machine_name(pid_t pid, char **ret_machine)`
  - `cg_path_get_session` (function, line 1037) `int cg_path_get_session(const char *path, char **ret_session)`
  - `cg_pid_get_session` (function, line 1065) `int cg_pid_get_session(pid_t pid, char **ret_session)`
  - `cg_pidref_get_session` (function, line 1076) `int cg_pidref_get_session(const PidRef *pidref, char **ret)`
  - `cg_path_get_owner_uid` (function, line 1098) `int cg_path_get_owner_uid(const char *path, uid_t *ret_uid)`
  - `cg_pid_get_owner_uid` (function, line 1124) `int cg_pid_get_owner_uid(pid_t pid, uid_t *ret_uid)`
  - `cg_pidref_get_owner_uid` (function, line 1135) `int cg_pidref_get_owner_uid(const PidRef *pidref, uid_t *ret)`
  - `cg_path_get_slice` (function, line 1158) `int cg_path_get_slice(const char *p, char **ret_slice)`
  - `cg_pid_get_slice` (function, line 1188) `int cg_pid_get_slice(pid_t pid, char **ret_slice)`
  - `cg_path_get_user_slice` (function, line 1199) `int cg_path_get_user_slice(const char *p, char **ret_slice)`
  - `cg_pid_get_user_slice` (function, line 1212) `int cg_pid_get_user_slice(pid_t pid, char **ret_slice)`
  - `cg_needs_escape` (function, line 1223) `bool cg_needs_escape(const char *p)`
  - `cg_escape` (function, line 1256) `int cg_escape(const char *p, char **ret)`
  - `cg_unescape` (function, line 1283) `char* cg_unescape(const char *p)`
  - `cg_slice_to_path` (function, line 1295) `int cg_slice_to_path(const char *unit, char **ret)`
  - `cg_is_threaded` (function, line 1363) `int cg_is_threaded(const char *path)`
  - `cg_set_attribute` (function, line 1387) `int cg_set_attribute(const char *path, const char *attribute, const char *value)`
  - `cg_get_attribute` (function, line 1405) `int cg_get_attribute(const char *path, const char *attribute, char **ret)`
  - `cg_get_attribute_as_uint64` (function, line 1418) `int cg_get_attribute_as_uint64(const char *path, const char *attribute, uint64_t *ret)`
  - `cg_get_attribute_as_bool` (function, line 1444) `int cg_get_attribute_as_bool(const char *path, const char *attribute)`
  - `cg_get_owner` (function, line 1457) `int cg_get_owner(const char *path, uid_t *ret_uid)`
  - `cg_get_keyed_attribute` (function, line 1479) `int cg_get_keyed_attribute(
                const char *path,
                const char *attribu...`
  - `cg_mask_to_string` (function, line 1563) `int cg_mask_to_string(CGroupMask mask, char **ret)`
  - `cg_mask_from_string` (function, line 1605) `int cg_mask_from_string(const char *s, CGroupMask *ret)`
  - `cg_mask_supported_subtree` (function, line 1633) `int cg_mask_supported_subtree(const char *root, CGroupMask *ret)`
  - `cg_mask_supported` (function, line 1662) `int cg_mask_supported(CGroupMask *ret)`
  - `cg_is_delegated` (function, line 1673) `int cg_is_delegated(const char *path)`
  - `cg_is_delegated_fd` (function, line 1689) `int cg_is_delegated_fd(int fd)`
  - `cg_has_coredump_receive` (function, line 1702) `int cg_has_coredump_receive(const char *path)`
  - `cgroup_io_limits_list` (function, line 1730) `void cgroup_io_limits_list(void)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capsule-util.h`, `src/basic/cgroup-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/login-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/special.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/basic/xattr-util.h`, `src/include/musl/stdlib.h`, `src/include/override/signal.h`, `src/include/override/sys/xattr.h`

## src/basic/cgroup-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CGroupController` (enum, line 9)
  - `CGroupMask` (enum, line 38)
  - `CGroupIOLimitType` (enum, line 86)
  - `CGroupFlags` (enum, line 129)
  - `ManagedOOMMode` (enum, line 240)
  - `ManagedOOMPreference` (enum, line 249)
  - `CGROUP_WEIGHT_IS_OK` (function, line 79) `static inline bool CGROUP_WEIGHT_IS_OK(uint64_t x)`
  - `BFQ_WEIGHT` (function, line 108) `static inline uint64_t BFQ_WEIGHT(uint64_t io_weight)`
  - `cg_path_get_unit` (function, line 184) `static inline int cg_path_get_unit(const char *path, char **ret_unit)`
  - `cg_path_get_user_unit` (function, line 189) `static inline int cg_path_get_user_unit(const char *path, char **ret_unit)`
  - `cg_pid_get_unit` (function, line 204) `static inline int cg_pid_get_unit(pid_t pid, char **ret_unit)`
  - `cg_pidref_get_unit` (function, line 208) `static inline int cg_pidref_get_unit(const PidRef *pidref, char **ret_unit)`
  - `cg_pid_get_user_unit` (function, line 212) `static inline int cg_pid_get_user_unit(pid_t pid, char **ret_unit)`
  - `cg_pidref_get_user_unit` (function, line 216) `static inline int cg_pidref_get_user_unit(const PidRef *pidref, char **ret_unit)`
  - `cgroup_io_limits_list` (function, line 99) `void cgroup_io_limits_list(void);`
  - `cg_is_available` (function, line 122) `int cg_is_available(void);`
  - `cg_path_open` (function, line 124) `int cg_path_open(const char *path);`
  - `cg_cgroupid_open` (function, line 125) `int cg_cgroupid_open(int cgroupfs_fd, uint64_t id);`
  - `cg_path_from_cgroupid` (function, line 127) `int cg_path_from_cgroupid(int cgroupfs_fd, uint64_t id, char **ret);`
  - `cg_enumerate_processes` (function, line 135) `int cg_enumerate_processes(const char *path, FILE **ret);`
  - `cg_read_pid` (function, line 136) `int cg_read_pid(FILE *f, pid_t *ret, CGroupFlags flags);`
  - `cg_read_pidref` (function, line 137) `int cg_read_pidref(FILE *f, PidRef *ret, CGroupFlags flags);`
  - `cg_enumerate_subgroups` (function, line 139) `int cg_enumerate_subgroups(const char *path, DIR **ret);`
  - `cg_read_subgroup` (function, line 140) `int cg_read_subgroup(DIR *d, char **ret);`
  - `cg_kill` (function, line 144) `int cg_kill(const char *path, int sig, CGroupFlags flags, Set *killed_pids, cg_kill_log_func_t log_kill, void *userdata);`
  - `cg_kill_kernel_sigkill` (function, line 145) `int cg_kill_kernel_sigkill(const char *path);`
  - `cg_kill_recursive` (function, line 146) `int cg_kill_recursive(const char *path, int sig, CGroupFlags flags, Set *killed_pids, cg_kill_log_func_t log_kill, void *userdata);`
  - `cg_split_spec` (function, line 148) `int cg_split_spec(const char *spec, char **ret_controller, char **ret_path);`
  - `cg_get_path` (function, line 150) `int cg_get_path(const char *path, const char *suffix, char **ret);`
  - `cg_pid_get_path` (function, line 152) `int cg_pid_get_path(pid_t pid, char **ret);`
  - `cg_pidref_get_path` (function, line 153) `int cg_pidref_get_path(const PidRef *pidref, char **ret);`
  - `cg_is_threaded` (function, line 155) `int cg_is_threaded(const char *path);`
  - `cg_is_delegated` (function, line 157) `int cg_is_delegated(const char *path);`
  - `cg_is_delegated_fd` (function, line 158) `int cg_is_delegated_fd(int fd);`
  - `cg_has_coredump_receive` (function, line 160) `int cg_has_coredump_receive(const char *path);`
  - `cg_set_attribute` (function, line 162) `int cg_set_attribute(const char *path, const char *attribute, const char *value);`
  - `cg_get_attribute` (function, line 163) `int cg_get_attribute(const char *path, const char *attribute, char **ret);`
  - `cg_get_attribute_as_uint64` (function, line 164) `int cg_get_attribute_as_uint64(const char *path, const char *attribute, uint64_t *ret);`
  - `cg_get_attribute_as_bool` (function, line 165) `int cg_get_attribute_as_bool(const char *path, const char *attribute);`
  - `cg_get_keyed_attribute` (function, line 167) `int cg_get_keyed_attribute(const char *path, const char *attribute, char * const *keys, char **values);`
  - `cg_get_owner` (function, line 169) `int cg_get_owner(const char *path, uid_t *ret_uid);`
  - `cg_set_xattr` (function, line 171) `int cg_set_xattr(const char *path, const char *name, const void *value, size_t size, int flags);`
  - `cg_get_xattr` (function, line 172) `int cg_get_xattr(const char *path, const char *name, char **ret, size_t *ret_size);`
  - `cg_get_xattr_bool` (function, line 174) `int cg_get_xattr_bool(const char *path, const char *name);`
  - `cg_remove_xattr` (function, line 175) `int cg_remove_xattr(const char *path, const char *name);`
  - `cg_is_empty` (function, line 177) `int cg_is_empty(const char *path);`
  - `cg_get_root_path` (function, line 179) `int cg_get_root_path(char **path);`
  - `cg_path_get_session` (function, line 181) `int cg_path_get_session(const char *path, char **ret_session);`
  - `cg_path_get_owner_uid` (function, line 182) `int cg_path_get_owner_uid(const char *path, uid_t *ret_uid);`
  - `cg_path_get_unit_full` (function, line 183) `int cg_path_get_unit_full(const char *path, char **ret_unit, char **ret_subgroup);`
  - `cg_path_get_unit_path` (function, line 187) `int cg_path_get_unit_path(const char *path, char **ret_unit);`
  - `cg_path_get_user_unit_full` (function, line 188) `int cg_path_get_user_unit_full(const char *path, char **ret_unit, char **ret_subgroup);`
  - `cg_path_get_machine_name` (function, line 192) `int cg_path_get_machine_name(const char *path, char **ret_machine);`
  - `cg_path_get_slice` (function, line 193) `int cg_path_get_slice(const char *path, char **ret_slice);`
  - `cg_path_get_user_slice` (function, line 194) `int cg_path_get_user_slice(const char *path, char **ret_slice);`
  - `cg_shift_path` (function, line 196) `int cg_shift_path(const char *cgroup, const char *cached_root, const char **ret_shifted);`
  - `cg_pid_get_path_shifted` (function, line 197) `int cg_pid_get_path_shifted(pid_t pid, const char *cached_root, char **ret_cgroup);`
  - `cg_pid_get_session` (function, line 199) `int cg_pid_get_session(pid_t pid, char **ret_session);`
  - `cg_pidref_get_session` (function, line 200) `int cg_pidref_get_session(const PidRef *pidref, char **ret);`
  - `cg_pid_get_owner_uid` (function, line 201) `int cg_pid_get_owner_uid(pid_t pid, uid_t *ret_uid);`
  - `cg_pidref_get_owner_uid` (function, line 202) `int cg_pidref_get_owner_uid(const PidRef *pidref, uid_t *ret);`
  - `cg_pid_get_unit_full` (function, line 203) `int cg_pid_get_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup);`
  - `cg_pidref_get_unit_full` (function, line 207) `int cg_pidref_get_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup);`
  - `cg_pid_get_user_unit_full` (function, line 211) `int cg_pid_get_user_unit_full(pid_t pid, char **ret_unit, char **ret_subgroup);`
  - `cg_pidref_get_user_unit_full` (function, line 215) `int cg_pidref_get_user_unit_full(const PidRef *pidref, char **ret_unit, char **ret_subgroup);`
  - `cg_pid_get_machine_name` (function, line 219) `int cg_pid_get_machine_name(pid_t pid, char **ret_machine);`
  - `cg_pid_get_slice` (function, line 220) `int cg_pid_get_slice(pid_t pid, char **ret_slice);`
  - `cg_pid_get_user_slice` (function, line 221) `int cg_pid_get_user_slice(pid_t pid, char **ret_slice);`
  - `cg_path_decode_unit` (function, line 223) `int cg_path_decode_unit(const char *cgroup, char **ret_unit);`
  - `cg_escape` (function, line 226) `int cg_escape(const char *p, char **ret);`
  - `cg_slice_to_path` (function, line 229) `int cg_slice_to_path(const char *unit, char **ret);`
  - `cg_mask_supported` (function, line 231) `int cg_mask_supported(CGroupMask *ret);`
  - `cg_mask_supported_subtree` (function, line 232) `int cg_mask_supported_subtree(const char *root, CGroupMask *ret);`
  - `cg_mask_from_string` (function, line 233) `int cg_mask_from_string(const char *s, CGroupMask *ret);`
  - `cg_mask_to_string` (function, line 234) `int cg_mask_to_string(CGroupMask mask, char **ret);`
  - `cg_kill_supported` (function, line 236) `bool cg_kill_supported(void);`
  - `cgroup_io_limit_defaults` (variable, line 96) `extern const uint64_t cgroup_io_limit_defaults[_CGROUP_IO_LIMIT_TYPE_MAX];`
  - `SYSTEMD_CGROUP_CONTROLLER` (macro, line 6) `#define SYSTEMD_CGROUP_CONTROLLER`
  - `CGROUP_CONTROLLER_TO_MASK` (macro, line 35) `#define CGROUP_CONTROLLER_TO_MASK(c)`
  - `CGROUP_WEIGHT_INVALID` (macro, line 70) `#define CGROUP_WEIGHT_INVALID`
  - `CGROUP_WEIGHT_IDLE` (macro, line 71) `#define CGROUP_WEIGHT_IDLE`
  - `CGROUP_WEIGHT_MIN` (macro, line 72) `#define CGROUP_WEIGHT_MIN`
  - `CGROUP_WEIGHT_MAX` (macro, line 73) `#define CGROUP_WEIGHT_MAX`
  - `CGROUP_WEIGHT_DEFAULT` (macro, line 74) `#define CGROUP_WEIGHT_DEFAULT`
  - `CGROUP_LIMIT_MIN` (macro, line 76) `#define CGROUP_LIMIT_MIN`
  - `CGROUP_LIMIT_MAX` (macro, line 77) `#define CGROUP_LIMIT_MAX`
  - `CGROUP_BFQ_WEIGHT_INVALID` (macro, line 102) `#define CGROUP_BFQ_WEIGHT_INVALID`
  - `CGROUP_BFQ_WEIGHT_MIN` (macro, line 103) `#define CGROUP_BFQ_WEIGHT_MIN`
  - `CGROUP_BFQ_WEIGHT_MAX` (macro, line 104) `#define CGROUP_BFQ_WEIGHT_MAX`
  - `CGROUP_BFQ_WEIGHT_DEFAULT` (macro, line 105) `#define CGROUP_BFQ_WEIGHT_DEFAULT`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/format-util.h`, `src/basic/limits-util.c`, `src/basic/process-util.c`, `src/cgls/cgls.c`, `src/cgtop/cgtop.c`, `src/core/cgroup.c`, `src/core/cgroup.h`, `src/core/dbus-cgroup.c`, `src/core/dbus-unit.c`, `src/core/unit.c`, `src/home/homectl.c`, `src/journal/journald-client.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-creds.c`, `src/libsystemd/sd-login/sd-login.c`, `src/login/loginctl.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-varlink.c`, `src/machine/machinectl.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/network/networkd-sysctl.c`, `src/nspawn/nspawn-oci.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.h`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/condition.c`, `src/shared/tests.c`, `src/shared/user-record.c`, `src/shutdown/shutdown.c`, `src/test/test-cgroup-mask.c`, `src/test/test-cgroup-setup.c`, `src/test/test-cgroup-util.c`, `src/test/test-condition.c`, `src/test/test-tables.c`, `src/udev/iocost/iocost.c`, `src/udev/udev-manager.c`

## src/basic/chase.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_unsafe_transition` (function, line 34) `static bool uid_unsafe_transition(uid_t a, uid_t b)`
  - `statx_unsafe_transition` (function, line 46) `int statx_unsafe_transition(const struct statx *a, const struct statx *b)`
  - `stat_unsafe_transition` (function, line 56) `bool stat_unsafe_transition(const struct stat *a, const struct stat *b)`
  - `log_unsafe_transition` (function, line 63) `static int log_unsafe_transition(int a, int b, const char *path, ChaseFlags flags)`
  - `log_autofs_mount_point` (function, line 83) `static int log_autofs_mount_point(int fd, const char *path, ChaseFlags flags)`
  - `log_prohibited_symlink` (function, line 96) `static int log_prohibited_symlink(int fd, ChaseFlags flags)`
  - `openat_opath_with_automount` (function, line 111) `static int openat_opath_with_automount(int dir_fd, const char *path, bool automount)`
  - `chaseat_needs_absolute` (function, line 139) `static int chaseat_needs_absolute(int dir_fd, const char *path)`
  - `chaseat` (function, line 146) `int chaseat(int dir_fd, const char *path, ChaseFlags flags, char **ret_path, int *ret_fd)`
  - `chase` (function, line 743) `int chase(const char *path, const char *root, ChaseFlags flags, char **ret_path, int *ret_fd)`
  - `chaseat_prefix_root` (function, line 845) `int chaseat_prefix_root(const char *path, const char *root, char **ret)`
  - `chase_extract_filename` (function, line 881) `int chase_extract_filename(const char *path, const char *root, char **ret)`
  - `chase_and_open` (function, line 921) `int chase_and_open(
                const char *path,
                const char *root,
         ...`
  - `chase_and_opendir` (function, line 969) `int chase_and_opendir(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path...`
  - `chase_and_stat` (function, line 1004) `int chase_and_stat(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path, s...`
  - `chase_and_access` (function, line 1032) `int chase_and_access(const char *path, const char *root, ChaseFlags chase_flags, int access_mode,...`
  - `chase_and_fopen_unlocked` (function, line 1060) `int chase_and_fopen_unlocked(
                const char *path,
                const char *root,...`
  - `chase_and_unlink` (function, line 1095) `int chase_and_unlink(const char *path, const char *root, ChaseFlags chase_flags, int unlink_flags...`
  - `chase_and_open_parent` (function, line 1120) `int chase_and_open_parent(const char *path, const char *root, ChaseFlags chase_flags, char **ret_...`
  - `chase_and_openat` (function, line 1132) `int chase_and_openat(
                int dir_fd,
                const char *path,
             ...`
  - `chase_and_opendirat` (function, line 1183) `int chase_and_opendirat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, DI...`
  - `chase_and_statat` (function, line 1218) `int chase_and_statat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, struc...`
  - `chase_and_accessat` (function, line 1246) `int chase_and_accessat(int dir_fd, const char *path, ChaseFlags chase_flags, int access_mode, cha...`
  - `chase_and_fopenat_unlocked` (function, line 1274) `int chase_and_fopenat_unlocked(
                int dir_fd,
                const char *path,
   ...`
  - `chase_and_unlinkat` (function, line 1309) `int chase_and_unlinkat(int dir_fd, const char *path, ChaseFlags chase_flags, int unlink_flags, ch...`
  - `chase_and_open_parent_at` (function, line 1334) `int chase_and_open_parent_at(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_fil...`
  - `open_tree` (function, line 118) `* a way out: the newer open_tree() call, when specified without OPEN_TREE_CLONE actually is fully * equivalent to open() with O_PATH – except for one thing: it triggers automounts. * * As it turns out`
  - `path_join` (function, line 817) `* we can simply call path_join() and not necessary to call path_simplify(). * As a special case, chaseat() may return "." or "./", which are normalized too, * but we need to drop "." before merging wi`
  - `CHASE_NO_SHORTCUT_MASK` (macro, line 21) `#define CHASE_NO_SHORTCUT_MASK`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/override/sys/mount.h`

## src/basic/chase.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ChaseFlags` (enum, line 6)
  - `statx_unsafe_transition` (function, line 35) `int statx_unsafe_transition(const struct statx *a, const struct statx *b);`
  - `stat_unsafe_transition` (function, line 36) `bool stat_unsafe_transition(const struct stat *a, const struct stat *b);`
  - `chase` (function, line 41) `int chase(const char *path_with_prefix, const char *root, ChaseFlags flags, char **ret_path, int *ret_fd);`
  - `chaseat_prefix_root` (function, line 43) `int chaseat_prefix_root(const char *path, const char *root, char **ret);`
  - `chase_extract_filename` (function, line 44) `int chase_extract_filename(const char *path, const char *root, char **ret);`
  - `chase_and_open` (function, line 46) `int chase_and_open(const char *path, const char *root, ChaseFlags chase_flags, int open_flags, char **ret_path);`
  - `chase_and_opendir` (function, line 47) `int chase_and_opendir(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path, DIR **ret_dir);`
  - `chase_and_stat` (function, line 48) `int chase_and_stat(const char *path, const char *root, ChaseFlags chase_flags, char **ret_path, struct stat *ret_stat);`
  - `chase_and_access` (function, line 49) `int chase_and_access(const char *path, const char *root, ChaseFlags chase_flags, int access_mode, char **ret_path);`
  - `chase_and_fopen_unlocked` (function, line 50) `int chase_and_fopen_unlocked(const char *path, const char *root, ChaseFlags chase_flags, const char *open_flags, char **ret_path, FILE **ret_file);`
  - `chase_and_unlink` (function, line 51) `int chase_and_unlink(const char *path, const char *root, ChaseFlags chase_flags, int unlink_flags, char **ret_path);`
  - `chase_and_open_parent` (function, line 52) `int chase_and_open_parent(const char *path, const char *root, ChaseFlags chase_flags, char **ret_filename);`
  - `chaseat` (function, line 54) `int chaseat(int dir_fd, const char *path, ChaseFlags flags, char **ret_path, int *ret_fd);`
  - `chase_and_openat` (function, line 56) `int chase_and_openat(int dir_fd, const char *path, ChaseFlags chase_flags, int open_flags, char **ret_path);`
  - `chase_and_opendirat` (function, line 57) `int chase_and_opendirat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, DIR **ret_dir);`
  - `chase_and_statat` (function, line 58) `int chase_and_statat(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_path, struct stat *ret_stat);`
  - `chase_and_accessat` (function, line 59) `int chase_and_accessat(int dir_fd, const char *path, ChaseFlags chase_flags, int access_mode, char **ret_path);`
  - `chase_and_fopenat_unlocked` (function, line 60) `int chase_and_fopenat_unlocked(int dir_fd, const char *path, ChaseFlags chase_flags, const char *open_flags, char **ret_path, FILE **ret_file);`
  - `chase_and_unlinkat` (function, line 61) `int chase_and_unlinkat(int dir_fd, const char *path, ChaseFlags chase_flags, int unlink_flags, char **ret_path);`
  - `chase_and_open_parent_at` (function, line 62) `int chase_and_open_parent_at(int dir_fd, const char *path, ChaseFlags chase_flags, char **ret_filename);`
  - `CHASE_MAX` (macro, line 39) `#define CHASE_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-inspect-elf.c`, `src/basic/chase.c`, `src/basic/conf-files.c`, `src/basic/devnum-util.c`, `src/basic/fileio.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/os-util.c`, `src/basic/path-util.c`, `src/basic/stat-util.c`, `src/basic/terminal-util.c`, `src/basic/uid-classification.c`, `src/basic/user-util.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/core/dbus-manager.c`, `src/core/exec-invoke.c`, `src/core/main.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/service.c`, `src/core/unit.c`, `src/coredump/coredumpctl.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/home/homectl.c`, `src/home/homework.c`, `src/journal/journalctl-filter.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/login/pam_systemd.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/mstack/mstack-tool.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/nsresourced/userns-registry.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/repart/repart.c`, `src/report/report.c`, `src/run/run.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/btrfs-util.c`, `src/shared/bus-util.c`, `src/shared/conf-parser.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dropin.c`, `src/shared/extension-util.c`, `src/shared/find-esp.c`, `src/shared/install.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/pcrextend-util.c`, `src/shared/specifier.c`, `src/shared/switch-root.c`, `src/shared/tar-util.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shared/vpick.c`, `src/shutdown/umount.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysusers/sysusers.c`, `src/test/test-chase-manual.c`, `src/test/test-chase.c`, `src/test/test-copy.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-rules.c`, `src/update-done/update-done.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`

## src/basic/chattr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chattr_full` (function, line 16) `int chattr_full(
              int dir_fd,
              const char *path,
              unsigned...`
  - `BIT_FOREACH` (function, line 96) `BIT_FOREACH(i, mask)`
  - `read_attr_fd` (function, line 134) `int read_attr_fd(int fd, unsigned *ret)`
  - `read_attr_at` (function, line 154) `int read_attr_at(int dir_fd, const char *path, unsigned *ret)`
  - `read_fs_xattr_fd` (function, line 174) `int read_fs_xattr_fd(int fd, uint32_t *ret_xflags, uint32_t *ret_projid)`
  - `set_proj_id` (function, line 196) `int set_proj_id(int fd, uint32_t proj_id)`
  - `set_proj_id_cb` (function, line 223) `static int set_proj_id_cb(
                RecurseDirEvent event,
                const char *pat...`
  - `set_proj_id_recursive` (function, line 241) `int set_proj_id_recursive(int fd, uint32_t proj_id)`
  - `inode_type_can_chattr` (function, line 252) `bool inode_type_can_chattr(mode_t mode)`
- Depends on: `src/basic/bitfield.h`, `src/basic/chattr-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/recurse-dir.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/chattr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ChattrApplyFlags` (enum, line 35)
  - `chattr_at` (function, line 41) `static inline int chattr_at(int dir_fd, const char *path, unsigned value, unsigned mask)`
  - `chattr_fd` (function, line 44) `static inline int chattr_fd(int fd, unsigned value, unsigned mask)`
  - `chattr_path` (function, line 47) `static inline int chattr_path(const char *path, unsigned value, unsigned mask)`
  - `chattr_secret` (function, line 63) `static inline int chattr_secret(int fd, ChattrApplyFlags flags)`
  - `chattr_full` (function, line 40) `int chattr_full(int dir_fd, const char *path, unsigned value, unsigned mask, unsigned *ret_previous, unsigned *ret_final, ChattrApplyFlags flags);`
  - `read_attr_fd` (function, line 51) `int read_attr_fd(int fd, unsigned *ret);`
  - `read_attr_at` (function, line 52) `int read_attr_at(int dir_fd, const char *path, unsigned *ret);`
  - `read_fs_xattr_fd` (function, line 53) `int read_fs_xattr_fd(int fd, uint32_t *ret_xflags, uint32_t *ret_projid);`
  - `set_proj_id` (function, line 55) `int set_proj_id(int fd, uint32_t proj_id);`
  - `set_proj_id_recursive` (function, line 56) `int set_proj_id_recursive(int fd, uint32_t proj_id);`
  - `inode_type_can_chattr` (function, line 67) `bool inode_type_can_chattr(mode_t mode);`
  - `CHATTR_EARLY_FL` (macro, line 11) `#define CHATTR_EARLY_FL`
  - `CHATTR_ALL_FL` (macro, line 18) `#define CHATTR_ALL_FL`
  - `CHATTR_SECRET_FLAGS` (macro, line 61) `#define CHATTR_SECRET_FLAGS`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/chattr-util.c`, `src/basic/efivars.c`, `src/basic/fs-util.c`, `src/core/efi-random.c`, `src/core/exec-invoke.c`, `src/core/unit.c`, `src/home/homework-luks.c`, `src/journal/journalctl-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/repart/repart.c`, `src/shared/btrfs-util.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/discover-image.c`, `src/shared/import-util.c`, `src/shared/install-file.c`, `src/shared/journal-file-util.c`, `src/shared/quota-util.c`, `src/shared/tar-util.c`, `src/tmpfiles/tmpfiles.c`, `src/vmspawn/vmspawn.c`

## src/basic/cleanup-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dispatch_void_func` (function, line 96) `static inline void dispatch_void_func(void_func_t *f)`
  - `free_and_replace_full` (macro, line 10) `#define free_and_replace_full(a, b, free_func)`
  - `unref_and_replace_full` (macro, line 22) `#define unref_and_replace_full(a, b, ref_func, unref_func)`
  - `_DEFINE_TRIVIAL_REF_FUNC` (macro, line 31) `#define _DEFINE_TRIVIAL_REF_FUNC(type, name, scope)`
  - `_DEFINE_TRIVIAL_UNREF_FUNC` (macro, line 45) `#define _DEFINE_TRIVIAL_UNREF_FUNC(type, name, free_func, scope)`
  - `DEFINE_TRIVIAL_REF_FUNC` (macro, line 58) `#define DEFINE_TRIVIAL_REF_FUNC(type, name)`
  - `DEFINE_PRIVATE_TRIVIAL_REF_FUNC` (macro, line 60) `#define DEFINE_PRIVATE_TRIVIAL_REF_FUNC(type, name)`
  - `DEFINE_PUBLIC_TRIVIAL_REF_FUNC` (macro, line 62) `#define DEFINE_PUBLIC_TRIVIAL_REF_FUNC(type, name)`
  - `DEFINE_TRIVIAL_UNREF_FUNC` (macro, line 65) `#define DEFINE_TRIVIAL_UNREF_FUNC(type, name, free_func)`
  - `DEFINE_PRIVATE_TRIVIAL_UNREF_FUNC` (macro, line 67) `#define DEFINE_PRIVATE_TRIVIAL_UNREF_FUNC(type, name, free_func)`
  - `DEFINE_PUBLIC_TRIVIAL_UNREF_FUNC` (macro, line 69) `#define DEFINE_PUBLIC_TRIVIAL_UNREF_FUNC(type, name, free_func)`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (macro, line 72) `#define DEFINE_TRIVIAL_REF_UNREF_FUNC(type, name, free_func)`
  - `DECLARE_TRIVIAL_REF_FUNC` (macro, line 76) `#define DECLARE_TRIVIAL_REF_FUNC(type, name)`
  - `DECLARE_TRIVIAL_UNREF_FUNC` (macro, line 79) `#define DECLARE_TRIVIAL_UNREF_FUNC(type, name)`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (macro, line 82) `#define DECLARE_TRIVIAL_REF_UNREF_FUNC(type, name)`
  - `DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC` (macro, line 86) `#define DEFINE_PRIVATE_TRIVIAL_REF_UNREF_FUNC(type, name, free_func)`
  - `DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC` (macro, line 90) `#define DEFINE_PUBLIC_TRIVIAL_REF_UNREF_FUNC(type, name, free_func)`
  - `DEFER_VOID_CALL` (macro, line 104) `#define DEFER_VOID_CALL(x)`
  - `_DEFER_VOID_CALL` (macro, line 105) `#define _DEFER_VOID_CALL(uniq, x)`
- Depends on: `src/basic/assert-util.h`, `src/fundamental/cleanup-fundamental.h`
- Imported by: `src/basic/basic-forward.h`, `src/import/pull-oci.c`, `src/shared/conf-parser-forward.h`

## src/basic/compress.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `zstd_ret_to_errno` (function, line 85) `static int zstd_ret_to_errno(size_t ret)`
  - `lzma_end_wrapper` (function, line 114) `static inline void lzma_end_wrapper(lzma_stream *ls)`
  - `compression_supported` (function, line 138) `bool compression_supported(Compression c)`
  - `dlopen_lzma` (function, line 151) `int dlopen_lzma(void)`
  - `compress_blob_xz` (function, line 173) `int compress_blob_xz(const void *src, uint64_t src_size,
                     void *dst, size_t d...`
  - `dlopen_lz4` (function, line 223) `int dlopen_lz4(void)`
  - `compress_blob_lz4` (function, line 254) `int compress_blob_lz4(const void *src, uint64_t src_size,
                      void *dst, size_t...`
  - `dlopen_zstd` (function, line 291) `int dlopen_zstd(void)`
  - `compress_blob_zstd` (function, line 323) `int compress_blob_zstd(
                const void *src, uint64_t src_size,
                void ...`
  - `decompress_blob_xz` (function, line 352) `int decompress_blob_xz(
                const void *src,
                uint64_t src_size,
     ...`
  - `decompress_blob_lz4` (function, line 416) `int decompress_blob_lz4(
                const void *src,
                uint64_t src_size,
    ...`
  - `decompress_blob_zstd` (function, line 457) `int decompress_blob_zstd(
                const void *src,
                uint64_t src_size,
   ...`
  - `decompress_blob` (function, line 515) `int decompress_blob(
                Compression compression,
                const void *src,
  ...`
  - `decompress_startswith_xz` (function, line 541) `int decompress_startswith_xz(
                const void *src,
                uint64_t src_size,...`
  - `decompress_startswith_lz4` (function, line 607) `int decompress_startswith_lz4(
                const void *src,
                uint64_t src_size...`
  - `decompress_startswith_zstd` (function, line 680) `int decompress_startswith_zstd(
                const void *src,
                uint64_t src_siz...`
  - `decompress_startswith` (function, line 738) `int decompress_startswith(
                Compression compression,
                const void *s...`
  - `compress_stream_xz` (function, line 773) `int compress_stream_xz(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `compress_stream_lz4` (function, line 859) `int compress_stream_lz4(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `decompress_stream_xz` (function, line 952) `int decompress_stream_xz(int fdf, int fdt, uint64_t max_bytes)`
  - `decompress_stream_lz4` (function, line 1032) `int decompress_stream_lz4(int fdf, int fdt, uint64_t max_bytes)`
  - `compress_stream_zstd` (function, line 1104) `int compress_stream_zstd(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size)`
  - `decompress_stream_zstd` (function, line 1213) `int decompress_stream_zstd(int fdf, int fdt, uint64_t max_bytes)`
  - `decompress_stream` (function, line 1327) `int decompress_stream(const char *filename, int fdf, int fdt, uint64_t max_bytes)`
  - `ALIGN_8` (macro, line 119) `#define ALIGN_8(l)`
  - `LZ4_BUFSIZE` (macro, line 857) `#define LZ4_BUFSIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/compress.h`, `src/basic/dlfcn-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/include/musl/stdio.h`, `src/include/override/sys/mman.h`, `src/systemd/sd-dlopen.h`

## src/basic/compress.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Compression` (enum, line 6)
  - `compress_blob` (function, line 67) `static inline int compress_blob(
                Compression compression,
                const v...`
  - `compress_stream` (function, line 84) `static inline int compress_stream(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompresse...`
  - `default_compression_extension` (function, line 97) `static inline const char* default_compression_extension(void)`
  - `compression_supported` (function, line 18) `bool compression_supported(Compression c);`
  - `compress_blob_xz` (function, line 20) `int compress_blob_xz(const void *src, uint64_t src_size, void *dst, size_t dst_alloc_size, size_t *dst_size, int level);`
  - `compress_blob_lz4` (function, line 22) `int compress_blob_lz4(const void *src, uint64_t src_size, void *dst, size_t dst_alloc_size, size_t *dst_size, int level);`
  - `compress_blob_zstd` (function, line 24) `int compress_blob_zstd(const void *src, uint64_t src_size, void *dst, size_t dst_alloc_size, size_t *dst_size, int level);`
  - `decompress_blob_xz` (function, line 27) `int decompress_blob_xz(const void *src, uint64_t src_size, void **dst, size_t* dst_size, size_t dst_max);`
  - `decompress_blob_lz4` (function, line 29) `int decompress_blob_lz4(const void *src, uint64_t src_size, void **dst, size_t* dst_size, size_t dst_max);`
  - `decompress_blob_zstd` (function, line 31) `int decompress_blob_zstd(const void *src, uint64_t src_size, void **dst, size_t* dst_size, size_t dst_max);`
  - `decompress_blob` (function, line 33) `int decompress_blob(Compression compression, const void *src, uint64_t src_size, void **dst, size_t* dst_size, size_t dst_max);`
  - `decompress_startswith_xz` (function, line 37) `int decompress_startswith_xz(const void *src, uint64_t src_size, void **buffer, const void *prefix, size_t prefix_len, uint8_t extra);`
  - `decompress_startswith_lz4` (function, line 41) `int decompress_startswith_lz4(const void *src, uint64_t src_size, void **buffer, const void *prefix, size_t prefix_len, uint8_t extra);`
  - `decompress_startswith_zstd` (function, line 45) `int decompress_startswith_zstd(const void *src, uint64_t src_size, void **buffer, const void *prefix, size_t prefix_len, uint8_t extra);`
  - `decompress_startswith` (function, line 49) `int decompress_startswith(Compression compression, const void *src, uint64_t src_size, void **buffer, const void *prefix, size_t prefix_len, uint8_t extra);`
  - `compress_stream_xz` (function, line 55) `int compress_stream_xz(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size);`
  - `compress_stream_lz4` (function, line 56) `int compress_stream_lz4(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size);`
  - `compress_stream_zstd` (function, line 57) `int compress_stream_zstd(int fdf, int fdt, uint64_t max_bytes, uint64_t *ret_uncompressed_size);`
  - `decompress_stream_xz` (function, line 59) `int decompress_stream_xz(int fdf, int fdt, uint64_t max_bytes);`
  - `decompress_stream_lz4` (function, line 60) `int decompress_stream_lz4(int fdf, int fdt, uint64_t max_bytes);`
  - `decompress_stream_zstd` (function, line 61) `int decompress_stream_zstd(int fdf, int fdt, uint64_t max_bytes);`
  - `dlopen_lz4` (function, line 63) `int dlopen_lz4(void);`
  - `dlopen_zstd` (function, line 64) `int dlopen_zstd(void);`
  - `dlopen_lzma` (function, line 65) `int dlopen_lzma(void);`
  - `decompress_stream` (function, line 110) `int decompress_stream(const char *filename, int fdf, int fdt, uint64_t max_bytes);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/compress.c`, `src/boot/test-bcd.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/fuzz/fuzz-compress.c`, `src/journal-remote/journal-compression-util.h`, `src/journal-remote/journal-remote-parse.h`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-verify.c`, `src/test/test-compress-benchmark.c`, `src/test/test-compress.c`, `src/test/test-dlopen-so.c`, `src/test/test-tables.c`

## src/basic/conf-files.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `conf_file_free` (function, line 23) `ConfFile* conf_file_free(ConfFile *c)`
  - `conf_file_free_many` (function, line 36) `void conf_file_free_many(ConfFile **array, size_t n)`
  - `conf_files_log_level` (function, line 43) `static int conf_files_log_level(ConfFilesFlags flags)`
  - `prepare_dirs` (function, line 47) `static int prepare_dirs(
                const char *root,
                ConfFilesFlags flags,
...`
  - `conf_file_prefix_root` (function, line 104) `static int conf_file_prefix_root(ConfFile *c, const char *root, ConfFilesFlags flags)`
  - `conf_files_need_stat` (function, line 131) `static bool conf_files_need_stat(ConfFilesFlags flags)`
  - `conf_files_chase_flags` (function, line 135) `static ChaseFlags conf_files_chase_flags(ConfFilesFlags flags)`
  - `conf_file_chase_and_verify` (function, line 146) `static int conf_file_chase_and_verify(
                const char *root,          /* for logging,...`
  - `conf_file_new_at` (function, line 273) `int conf_file_new_at(
                const char *path,
                const char *root,
       ...`
  - `conf_file_new` (function, line 343) `int conf_file_new(const char *path, const char *root, ConfFilesFlags flags, ConfFile **ret)`
  - `files_add` (function, line 382) `static int files_add(
                DIR *dir,
                const char *original_dirpath,
   ...`
  - `FOREACH_DIRENT` (function, line 406) `FOREACH_DIRENT(de, dir, return log_full_errno(log_level, errno, "Failed to read directory '%s%s':...`
  - `dump_files` (function, line 483) `static int dump_files(Hashmap *fh, const char *root, ConfFilesFlags flags, ConfFile ***ret_files,...`
  - `copy_and_sort_files_from_hashmap` (function, line 514) `static int copy_and_sort_files_from_hashmap(
                Hashmap *fh,
                const c...`
  - `FOREACH_ARRAY` (function, line 536) `FOREACH_ARRAY(i, files, n_files)`
  - `insert_replacement` (function, line 584) `static int insert_replacement(Hashmap **fh, ConfFile *replacement, ConfFilesFlags flags, const Co...`
  - `conf_files_list_impl` (function, line 614) `static int conf_files_list_impl(
                const char *suffix,
                const char *...`
  - `STRV_FOREACH` (function, line 641) `STRV_FOREACH(p, dirs)`
  - `conf_files_list_strv` (function, line 677) `int conf_files_list_strv(
                char ***ret,
                const char *suffix,
      ...`
  - `conf_files_list_strv_full` (function, line 704) `int conf_files_list_strv_full(
                const char *suffix,
                const char *ro...`
  - `conf_files_list_strv_at` (function, line 733) `int conf_files_list_strv_at(
                char ***ret,
                const char *suffix,
   ...`
  - `conf_files_list_strv_at_full` (function, line 757) `int conf_files_list_strv_at_full(
                const char *suffix,
                int rfd,
  ...`
  - `conf_files_list` (function, line 783) `int conf_files_list(char ***ret, const char *suffix, const char *root, ConfFilesFlags flags, cons...`
  - `conf_files_list_full` (function, line 787) `int conf_files_list_full(const char *suffix, const char *root, ConfFilesFlags flags, const char *...`
  - `conf_files_list_at` (function, line 791) `int conf_files_list_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, const char...`
  - `conf_files_list_at_full` (function, line 795) `int conf_files_list_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char *dir, C...`
  - `conf_files_list_nulstr` (function, line 799) `int conf_files_list_nulstr(char ***ret, const char *suffix, const char *root, ConfFilesFlags flag...`
  - `conf_files_list_nulstr_full` (function, line 811) `int conf_files_list_nulstr_full(const char *suffix, const char *root, ConfFilesFlags flags, const...`
  - `conf_files_list_nulstr_at` (function, line 824) `int conf_files_list_nulstr_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, con...`
  - `conf_files_list_nulstr_at_full` (function, line 836) `int conf_files_list_nulstr_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char ...`
  - `conf_files_list_with_replacement` (function, line 849) `int conf_files_list_with_replacement(
                const char *root,
                char **co...`
  - `conf_files_list_dropins` (function, line 893) `int conf_files_list_dropins(
                char ***ret,
                const char *dropin_dirn...`
  - `conf_file_read` (function, line 927) `int conf_file_read(
                const char *root,
                const char **config_dirs,
 ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/glyph-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/nulstr-util.h`, `src/basic/path-util.h`, `src/basic/set.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`

## src/basic/conf-files.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ConfFile` (struct, line 21)
  - `ConfFilesFlags` (enum, line 8)
  - `conf_file_free` (function, line 30) `ConfFile* conf_file_free(ConfFile *c);`
  - `conf_file_free_many` (function, line 32) `void conf_file_free_many(ConfFile **array, size_t n);`
  - `conf_file_new_at` (function, line 34) `int conf_file_new_at(const char *path, const char *root, int rfd, ConfFilesFlags flags, ConfFile **ret);`
  - `conf_file_new` (function, line 35) `int conf_file_new(const char *path, const char *root, ConfFilesFlags flags, ConfFile **ret);`
  - `conf_files_list` (function, line 37) `int conf_files_list(char ***ret, const char *suffix, const char *root, ConfFilesFlags flags, const char *dir);`
  - `conf_files_list_at` (function, line 38) `int conf_files_list_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, const char *dir);`
  - `conf_files_list_strv` (function, line 39) `int conf_files_list_strv(char ***ret, const char *suffix, const char *root, ConfFilesFlags flags, const char* const* dirs);`
  - `conf_files_list_strv_at` (function, line 40) `int conf_files_list_strv_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, const char * const *dirs);`
  - `conf_files_list_nulstr` (function, line 41) `int conf_files_list_nulstr(char ***ret, const char *suffix, const char *root, ConfFilesFlags flags, const char *dirs);`
  - `conf_files_list_nulstr_at` (function, line 42) `int conf_files_list_nulstr_at(char ***ret, const char *suffix, int rfd, ConfFilesFlags flags, const char *dirs);`
  - `conf_files_list_full` (function, line 44) `int conf_files_list_full(const char *suffix, const char *root, ConfFilesFlags flags, const char *dir, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_at_full` (function, line 45) `int conf_files_list_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char *dir, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_strv_full` (function, line 46) `int conf_files_list_strv_full(const char *suffix, const char *root, ConfFilesFlags flags, const char * const *dirs, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_strv_at_full` (function, line 47) `int conf_files_list_strv_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char * const *dirs, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_nulstr_full` (function, line 48) `int conf_files_list_nulstr_full(const char *suffix, const char *root, ConfFilesFlags flags, const char *dirs, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_nulstr_at_full` (function, line 49) `int conf_files_list_nulstr_at_full(const char *suffix, int rfd, ConfFilesFlags flags, const char *dirs, ConfFile ***ret_files, size_t *ret_n_files);`
  - `conf_files_list_with_replacement` (function, line 51) `int conf_files_list_with_replacement( const char *root, char **config_dirs, const char *replacement, char ***ret_files, char **ret_inserted);`
  - `conf_files_list_dropins` (function, line 57) `int conf_files_list_dropins( char ***ret, const char *dropin_dirname, const char *root, int root_fd, ConfFilesFlags flags, const char * const *dirs);`
  - `parse_line_t` (function, line 65) `typedef int parse_line_t( const char *fname, unsigned line, const char *buffer, bool *invalid_config, void *userdata);`
  - `conf_file_read` (function, line 72) `int conf_file_read( const char *root, const char **config_dirs, const char *fn, parse_line_t parse_line, void *userdata, bool ignore_enoent, bool *invalid_config);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-nvpcrs.c`, `src/basic/conf-files.c`, `src/binfmt/binfmt.c`, `src/core/ipe-setup.c`, `src/environment-d-generator/environment-d-generator.c`, `src/home/homed-manager.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-journal/catalog.c`, `src/modules-load/modules-load.c`, `src/network/netdev/netdev.c`, `src/network/networkctl-config-file.c`, `src/network/networkd-network.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-static-records.c`, `src/shared/conf-parser.c`, `src/shared/dissect-image.c`, `src/shared/dropin.c`, `src/shared/exec-util.c`, `src/shared/hwdb-util.c`, `src/shared/install.c`, `src/shared/mount-setup.c`, `src/shared/pretty-print.c`, `src/shared/userdb.c`, `src/sysctl/sysctl.c`, `src/sysupdate/sysupdate.c`, `src/sysusers/sysusers.c`, `src/test/test-conf-files.c`, `src/timedate/timedated.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/net/link-config.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-cat.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`, `src/vmspawn/vmspawn-util.c`

## src/basic/confidential-virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cpuid` (function, line 22) `static void cpuid(uint32_t *eax, uint32_t *ebx, uint32_t *ecx, uint32_t *edx)`
  - `cpuid_leaf` (function, line 28) `static uint32_t cpuid_leaf(uint32_t eax, char ret_sig[static 13], bool swapped)`
  - `msr` (function, line 47) `static uint64_t msr(uint64_t index)`
  - `detect_hyperv_cvm` (function, line 80) `static bool detect_hyperv_cvm(uint32_t isoltype)`
  - `detect_sev` (function, line 111) `static ConfidentialVirtualization detect_sev(void)`
  - `detect_tdx` (function, line 158) `static ConfidentialVirtualization detect_tdx(void)`
  - `detect_hypervisor` (function, line 183) `static bool detect_hypervisor(void)`
  - `detect_confidential_virtualization_impl` (function, line 198) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 214) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 231) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization_impl` (function, line 243) `static ConfidentialVirtualization detect_confidential_virtualization_impl(void)`
  - `detect_confidential_virtualization` (function, line 249) `ConfidentialVirtualization detect_confidential_virtualization(void)`
  - `MSR_DEVICE` (macro, line 45) `#define MSR_DEVICE`
- Depends on: `src/basic/confidential-virt.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/fundamental/confidential-virt-fundamental.h`, `src/include/override/fcntl.h`

## src/basic/confidential-virt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ConfidentialVirtualization` (enum, line 6)
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/confidential-virt.c`, `src/core/dbus-manager.c`, `src/core/import-creds.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/varlink-manager.c`, `src/detect-virt/detect-virt.c`, `src/shared/condition.c`, `src/test/test-condition.c`, `src/test/test-tables.c`, `src/udev/udev-rules.c`

## src/basic/constants.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DEFAULT_RESTART_USEC` (macro, line 6) `#define DEFAULT_RESTART_USEC`
  - `DEFAULT_TIMEOUT_USEC` (macro, line 9) `#define DEFAULT_TIMEOUT_USEC`
  - `DEFAULT_USER_TIMEOUT_USEC` (macro, line 11) `#define DEFAULT_USER_TIMEOUT_USEC`
  - `DEFAULT_CONFIRM_USEC` (macro, line 13) `#define DEFAULT_CONFIRM_USEC`
  - `DAEMON_RELOAD_TIMEOUT_SEC` (macro, line 18) `#define DAEMON_RELOAD_TIMEOUT_SEC`
  - `DEFAULT_START_LIMIT_INTERVAL` (macro, line 20) `#define DEFAULT_START_LIMIT_INTERVAL`
  - `DEFAULT_START_LIMIT_BURST` (macro, line 21) `#define DEFAULT_START_LIMIT_BURST`
  - `DEFAULT_EXIT_USEC` (macro, line 26) `#define DEFAULT_EXIT_USEC`
  - `DEFAULT_UNIX_MAX_DGRAM_QLEN` (macro, line 29) `#define DEFAULT_UNIX_MAX_DGRAM_QLEN`
  - `SIGNALS_CRASH_HANDLER` (macro, line 31) `#define SIGNALS_CRASH_HANDLER`
  - `SIGNALS_IGNORE` (macro, line 32) `#define SIGNALS_IGNORE`
  - `NOTIFY_FD_MAX` (macro, line 34) `#define NOTIFY_FD_MAX`
  - `NOTIFY_BUFFER_MAX` (macro, line 35) `#define NOTIFY_BUFFER_MAX`
  - `CONF_PATHS_NULSTR` (macro, line 39) `#define CONF_PATHS_NULSTR(n)`
  - `CONF_PATHS` (macro, line 45) `#define CONF_PATHS(n)`
  - `CONF_PATHS_STRV` (macro, line 51) `#define CONF_PATHS_STRV(n)`
  - `HIGH_RLIMIT_MEMLOCK` (macro, line 55) `#define HIGH_RLIMIT_MEMLOCK`
  - `DEFAULT_RLIMIT_MEMLOCK` (macro, line 59) `#define DEFAULT_RLIMIT_MEMLOCK`
  - `VARLINK_PATH_MANAGED_OOM_SYSTEM` (macro, line 62) `#define VARLINK_PATH_MANAGED_OOM_SYSTEM`
  - `VARLINK_PATH_MANAGED_OOM_USER` (macro, line 64) `#define VARLINK_PATH_MANAGED_OOM_USER`
  - `VARLINK_PATH_MACHINED_USERDB` (macro, line 66) `#define VARLINK_PATH_MACHINED_USERDB`
  - `VARLINK_PATH_MACHINED_RESOLVE_HOOK` (macro, line 68) `#define VARLINK_PATH_MACHINED_RESOLVE_HOOK`
  - `VARLINK_DIR_OOMD_PREKILL_HOOK` (macro, line 70) `#define VARLINK_DIR_OOMD_PREKILL_HOOK`
  - `KERNEL_BASELINE_VERSION` (macro, line 73) `#define KERNEL_BASELINE_VERSION`
- Depends on: `src/basic/time-util.h`
- Imported by: `src/analyze/analyze-cat-config.c`, `src/analyze/analyze-nvpcrs.c`, `src/ask-password/ask-password.c`, `src/binfmt/binfmt.c`, `src/core/crash-handler.c`, `src/core/dbus-service.c`, `src/core/exec-invoke.c`, `src/core/ipe-setup.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/taint.c`, `src/core/varlink.c`, `src/environment-d-generator/environment-d-generator.c`, `src/hostname/hostnamed.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-network/network-util.h`, `src/locale/localed.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/modules-load/modules-load.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/portable/portabled.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-static-records.c`, `src/shared/bus-unit-util.c`, `src/shared/conf-parser.c`, `src/shared/dissect-image.c`, `src/shared/install.c`, `src/shared/notify-recv.c`, `src/shared/portable-util.h`, `src/shared/pretty-print.c`, `src/shared/tpm2-util.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/sleep/sleep.c`, `src/sysctl/sysctl.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/test-exec-util.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-util.c`

## src/basic/device-nodes.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `allow_listed_char_for_devnode` (function, line 13) `int allow_listed_char_for_devnode(char c, const char *additional)`
  - `encode_devnode_name` (function, line 21) `int encode_devnode_name(const char *str, char *str_enc, size_t len)`
  - `devnode_same` (function, line 64) `int devnode_same(const char *a, const char *b)`
- Depends on: `src/basic/device-nodes.h`, `src/basic/path-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`

## src/basic/device-nodes.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `encode_devnode_name` (function, line 6) `int encode_devnode_name(const char *str, char *str_enc, size_t len);`
  - `allow_listed_char_for_devnode` (function, line 7) `int allow_listed_char_for_devnode(char c, const char *additional);`
  - `devnode_same` (function, line 9) `int devnode_same(const char *a, const char *b);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/device-nodes.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/libudev/libudev-util.c`, `src/shared/fstab-util.c`, `src/shared/udev-util.c`, `src/test/test-device-nodes.c`, `src/udev/ata_id/ata_id.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin-usb_id.c`

## src/basic/devnum-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_devnum` (function, line 15) `int parse_devnum(const char *s, dev_t *ret)`
  - `device_path_make_major_minor` (function, line 45) `int device_path_make_major_minor(mode_t mode, dev_t devnum, char **ret)`
  - `device_path_make_inaccessible` (function, line 63) `int device_path_make_inaccessible(mode_t mode, char **ret)`
  - `device_path_make_canonical` (function, line 78) `int device_path_make_canonical(mode_t mode, dev_t devnum, char **ret)`
  - `device_path_parse_major_minor` (function, line 98) `int device_path_parse_major_minor(const char *path, mode_t *ret_mode, dev_t *ret_devnum)`
  - `format_devnum` (function, line 140) `char* format_devnum(dev_t d, char buf[static DEVNUM_STR_MAX])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/musl/string.h`

## src/basic/devnum-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `devnum_set_and_equal` (function, line 37) `static inline bool devnum_set_and_equal(dev_t a, dev_t b)`
  - `devnum_is_zero` (function, line 53) `static inline bool devnum_is_zero(dev_t d)`
  - `parse_devnum` (function, line 8) `int parse_devnum(const char *s, dev_t *ret);`
  - `device_path_make_major_minor` (function, line 32) `int device_path_make_major_minor(mode_t mode, dev_t devnum, char **ret);`
  - `device_path_make_inaccessible` (function, line 33) `int device_path_make_inaccessible(mode_t mode, char **ret);`
  - `device_path_make_canonical` (function, line 34) `int device_path_make_canonical(mode_t mode, dev_t devnum, char **ret);`
  - `device_path_parse_major_minor` (function, line 35) `int device_path_parse_major_minor(const char *path, mode_t *ret_mode, dev_t *ret_devnum);`
  - `format_devnum` (function, line 49) `char *format_devnum(dev_t d, char buf[static DEVNUM_STR_MAX]);`
  - `DEVNUM_MAJOR_MAX` (macro, line 10) `#define DEVNUM_MAJOR_MAX`
  - `DEVNUM_MINOR_MAX` (macro, line 11) `#define DEVNUM_MINOR_MAX`
  - `DEVICE_MAJOR_VALID` (macro, line 19) `#define DEVICE_MAJOR_VALID(x)`
  - `DEVICE_MINOR_VALID` (macro, line 26) `#define DEVICE_MINOR_VALID(x)`
  - `DEVNUM_STR_MAX` (macro, line 44) `#define DEVNUM_STR_MAX`
  - `DEVNUM_FORMAT_STR` (macro, line 46) `#define DEVNUM_FORMAT_STR`
  - `DEVNUM_FORMAT_VAL` (macro, line 47) `#define DEVNUM_FORMAT_VAL(d)`
  - `FORMAT_DEVNUM` (macro, line 51) `#define FORMAT_DEVNUM(d)`
  - `DEVNUM_TO_PTR` (macro, line 57) `#define DEVNUM_TO_PTR(u)`
  - `PTR_TO_DEVNUM` (macro, line 58) `#define PTR_TO_DEVNUM(p)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/devnum-util.c`, `src/basic/terminal-util.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl.c`, `src/bootctl/bootspec-util.c`, `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/core/namespace.c`, `src/core/service.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/growfs.c`, `src/hibernate-resume/hibernate-resume.c`, `src/home/homework-luks.c`, `src/journal/journalctl-filter.c`, `src/libsystemd/sd-device/device-util.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-json/json-util.c`, `src/libudev/test-libudev.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn.c`, `src/repart/repart.c`, `src/shared/blockdev-util.c`, `src/shared/bootspec.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/find-esp.c`, `src/shared/format-table.c`, `src/shared/hibernate-util.c`, `src/shared/loop-util.c`, `src/shared/watchdog.c`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-md.c`, `src/sysext/sysext.c`, `src/sysupdate/sysupdate-resource.c`, `src/test/test-devnum-util.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/iocost/iocost.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-dump.c`, `src/udev/udev-node.c`, `src/volatile-root/volatile-root.c`

## src/basic/dirent-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dirent_ensure_type` (function, line 11) `int dirent_ensure_type(int dir_fd, struct dirent *de)`
  - `dirent_is_file` (function, line 48) `bool dirent_is_file(const struct dirent *de)`
  - `dirent_is_file_with_suffix` (function, line 60) `bool dirent_is_file_with_suffix(const struct dirent *de, const char *suffix)`
  - `readdir_ensure_type` (function, line 75) `struct dirent* readdir_ensure_type(DIR *d)`
  - `readdir_no_dot` (function, line 102) `struct dirent* readdir_no_dot(DIR *d)`
- Depends on: `src/basic/dirent-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`

## src/basic/dirent-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dirent_ensure_type` (function, line 11) `int dirent_ensure_type(int dir_fd, struct dirent *de);`
  - `readdir_ensure_type` (function, line 13) `struct dirent* readdir_ensure_type(DIR *d);`
  - `readdir_no_dot` (function, line 14) `struct dirent* readdir_no_dot(DIR *dirp);`
  - `getdents64` (function, line 35) `* we want them to be interchangeable to make getdents64() work, hence verify that. */ assert_cc(_FILE_OFFSET_BITS == 64);`
  - `FOREACH_DIRENT_ALL` (macro, line 16) `#define FOREACH_DIRENT_ALL(de, d, on_error)`
  - `FOREACH_DIRENT` (macro, line 25) `#define FOREACH_DIRENT(de, d, on_error)`
  - `DIRENT_SIZE_MAX` (macro, line 32) `#define DIRENT_SIZE_MAX`
  - `FOREACH_DIRENT_IN_BUFFER` (macro, line 49) `#define FOREACH_DIRENT_IN_BUFFER(de, buf, sz)`
  - `DEFINE_DIRENT_BUFFER` (macro, line 54) `#define DEFINE_DIRENT_BUFFER(name, sz)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/path-util.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/conf-files.c`, `src/basic/dirent-util.c`, `src/basic/fd-util.c`, `src/basic/fs-util.c`, `src/basic/glob-util.c`, `src/basic/locale-util.c`, `src/basic/os-util.c`, `src/basic/process-util.c`, `src/basic/recurse-dir.c`, `src/basic/stat-util.c`, `src/basic/virt.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-status.c`, `src/core/manager.c`, `src/core/smack-setup.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-vacuum.c`, `src/creds/creds.c`, `src/delta/delta.c`, `src/home/homectl.c`, `src/home/homed-manager.c`, `src/import/import-common.c`, `src/import/pull-common.c`, `src/journal/journalctl-misc.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-login/sd-login.c`, `src/login/logind-dbus.c`, `src/login/logind-seat.c`, `src/login/logind.c`, `src/machine/machined.c`, `src/oom/oomd-util.c`, `src/portable/portable.c`, `src/pstore/pstore.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-manager.c`, `src/shared/blockdev-util.c`, `src/shared/bootspec.c`, `src/shared/chown-recursive.c`, `src/shared/clean-ipc.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/efi-api.c`, `src/shared/fdset.c`, `src/shared/install.c`, `src/shared/numa-util.c`, `src/shared/rm-rf.c`, `src/shared/shift-uid.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shared/userdb.c`, `src/shutdown/umount.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/test/test-chase.c`, `src/test/test-dirent-util.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-info.c`, `src/userdb/userdbctl.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`

## src/basic/dlfcn-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `safe_dlclose` (function, line 7) `void* safe_dlclose(void *dl)`
  - `dlsym_many_or_warnv` (function, line 15) `static int dlsym_many_or_warnv(void *dl, int log_level, va_list ap)`
  - `dlsym_many_or_warn_sentinel` (function, line 39) `int dlsym_many_or_warn_sentinel(void *dl, int log_level, ...)`
  - `dlopen_verbose` (function, line 50) `int dlopen_verbose(void **dlp, const char *filename)`
  - `dlopen_many_sym_or_warn_sentinel` (function, line 71) `int dlopen_many_sym_or_warn_sentinel(void **dlp, const char *filename, int log_level, ...)`
  - `block_dlopen` (function, line 100) `void block_dlopen(void)`
  - `dlopen_safe` (function, line 104) `int dlopen_safe(const char *filename, void **ret, const char **reterr_dlerror)`
- Depends on: `src/basic/dlfcn-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`

## src/basic/dlfcn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlclosep` (function, line 10) `static inline void dlclosep(void **dlp)`
  - `safe_dlclose` (function, line 8) `void* safe_dlclose(void *dl);`
  - `dlopen_verbose` (function, line 14) `int dlopen_verbose(void **dlp, const char *filename);`
  - `dlopen` (function, line 38) `* dlopen(), just those through our dlopen_safe() wrapper (which we use comprehensively in our * codebase). This hence has *no* effect on NSS. (Would be great if we could change that...) */ void block_`
  - `dlopen_safe` (function, line 42) `int dlopen_safe(const char *filename, void **ret, const char **reterr_dlerror);`
  - `dlsym_many_or_warn` (macro, line 18) `#define dlsym_many_or_warn(dl, log_level, ...)`
  - `dlopen_many_sym_or_warn` (macro, line 20) `#define dlopen_many_sym_or_warn(dlp, filename, log_level, ...)`
  - `DLSYM_PROTOTYPE` (macro, line 23) `#define DLSYM_PROTOTYPE(symbol)`
  - `DLSYM_ARG` (macro, line 29) `#define DLSYM_ARG(arg)`
  - `DLSYM_ARG_FORCE` (macro, line 33) `#define DLSYM_ARG_FORCE(arg)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/compress.c`, `src/basic/dlfcn-util.c`, `src/basic/gcrypt-util.h`, `src/basic/namespace-util.c`, `src/basic/process-util.c`, `src/core/crash-handler.c`, `src/locale/xkbcommon-util.c`, `src/locale/xkbcommon-util.h`, `src/nspawn/nspawn.c`, `src/shared/acl-util.h`, `src/shared/apparmor-util.h`, `src/shared/blkid-util.h`, `src/shared/bpf-dlopen.c`, `src/shared/bpf-dlopen.h`, `src/shared/cryptsetup-util.c`, `src/shared/cryptsetup-util.h`, `src/shared/elf-util.c`, `src/shared/idn-util.h`, `src/shared/libarchive-util.h`, `src/shared/libaudit-util.h`, `src/shared/libcrypt-util.c`, `src/shared/libfido2-util.c`, `src/shared/libfido2-util.h`, `src/shared/libmount-util.h`, `src/shared/module-util.h`, `src/shared/pam-util.h`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcre2-util.c`, `src/shared/pcre2-util.h`, `src/shared/pkcs11-util.c`, `src/shared/pkcs11-util.h`, `src/shared/qrcode-util.c`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.h`, `src/shared/tpm2-util.c`, `src/shared/userdb.c`, `src/test/test-compress.c`, `src/test/test-dlopen.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`

## src/basic/dns-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DNS_LABEL_MAX` (macro, line 7) `#define DNS_LABEL_MAX`
  - `DNS_LABEL_ESCAPED_MAX` (macro, line 10) `#define DNS_LABEL_ESCAPED_MAX`
  - `DNS_HOSTNAME_MAX` (macro, line 13) `#define DNS_HOSTNAME_MAX`
  - `DNS_WIRE_FORMAT_HOSTNAME_MAX` (macro, line 16) `#define DNS_WIRE_FORMAT_HOSTNAME_MAX`
  - `DNS_N_LABELS_MAX` (macro, line 19) `#define DNS_N_LABELS_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-util.c`, `src/shared/dns-domain.c`, `src/shared/dns-rr.h`

## src/basic/efivars.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `var` (struct, line 226)
  - `efi_get_variable` (function, line 30) `int efi_get_variable(
                const char *variable,
                uint32_t *ret_attribu...`
  - `efi_get_variable_string` (function, line 171) `int efi_get_variable_string(const char *variable, char **ret)`
  - `efi_get_variable_path` (function, line 192) `int efi_get_variable_path(const char *variable, char **ret)`
  - `efi_verify_variable` (function, line 207) `static int efi_verify_variable(const char *variable, uint32_t attr, const void *value, size_t size)`
  - `efi_set_variable` (function, line 223) `int efi_set_variable(const char *variable, const void *value, size_t size)`
  - `efi_set_variable_string` (function, line 312) `int efi_set_variable_string(const char *variable, const char *value)`
  - `set_efi_boot` (function, line 324) `bool set_efi_boot(bool b)`
  - `is_efi_boot` (function, line 328) `bool is_efi_boot(void)`
  - `read_flag` (function, line 344) `static int read_flag(const char *variable)`
  - `is_efi_secure_boot` (function, line 364) `bool is_efi_secure_boot(void)`
  - `efi_get_secure_boot_mode` (function, line 381) `SecureBootMode efi_get_secure_boot_mode(void)`
  - `efi_tilt_backslashes` (function, line 408) `char *efi_tilt_backslashes(char *s)`
  - `behaviour` (function, line 130) `* * If the kernel changes behaviour (to flush dentries on resume), we can drop this at some * point in the future. But note that the commit is 11 years old at this point so we'll need * to deal with t`
  - `EFI_N_RETRIES_NO_DELAY` (macro, line 26) `#define EFI_N_RETRIES_NO_DELAY`
  - `EFI_N_RETRIES_TOTAL` (macro, line 27) `#define EFI_N_RETRIES_TOTAL`
  - `EFI_RETRY_DELAY` (macro, line 28) `#define EFI_RETRY_DELAY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chattr-util.h`, `src/basic/efivars.h`, `src/basic/fd-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/basic/virt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`

## src/basic/efivars.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `efi_get_variable` (function, line 55) `static inline int efi_get_variable(const char *variable, uint32_t *attribute, void **value, size_...`
  - `efi_get_variable_string` (function, line 59) `static inline int efi_get_variable_string(const char *variable, char **ret)`
  - `efi_get_variable_path` (function, line 63) `static inline int efi_get_variable_path(const char *variable, char **ret)`
  - `efi_set_variable` (function, line 67) `static inline int efi_set_variable(const char *variable, const void *value, size_t size)`
  - `efi_set_variable_string` (function, line 71) `static inline int efi_set_variable_string(const char *variable, const char *p)`
  - `set_efi_boot` (function, line 75) `static inline bool set_efi_boot(bool b)`
  - `is_efi_boot` (function, line 79) `static inline bool is_efi_boot(void)`
  - `is_efi_secure_boot` (function, line 83) `static inline bool is_efi_secure_boot(void)`
  - `efi_get_secure_boot_mode` (function, line 87) `static inline SecureBootMode efi_get_secure_boot_mode(void)`
  - `efi_tilt_backslashes` (function, line 92) `char *efi_tilt_backslashes(char *s);`
  - `EFI_VENDOR_LOADER` (macro, line 10) `#define EFI_VENDOR_LOADER`
  - `EFI_VENDOR_LOADER_STR` (macro, line 11) `#define EFI_VENDOR_LOADER_STR`
  - `EFI_VENDOR_GLOBAL` (macro, line 12) `#define EFI_VENDOR_GLOBAL`
  - `EFI_VENDOR_GLOBAL_STR` (macro, line 13) `#define EFI_VENDOR_GLOBAL_STR`
  - `EFI_VENDOR_DATABASE` (macro, line 14) `#define EFI_VENDOR_DATABASE`
  - `EFI_VENDOR_DATABASE_STR` (macro, line 15) `#define EFI_VENDOR_DATABASE_STR`
  - `EFI_VENDOR_SYSTEMD` (macro, line 16) `#define EFI_VENDOR_SYSTEMD`
  - `EFI_VENDOR_SYSTEMD_STR` (macro, line 17) `#define EFI_VENDOR_SYSTEMD_STR`
  - `EFI_VENDOR_SHIMLOCK` (macro, line 18) `#define EFI_VENDOR_SHIMLOCK`
  - `EFI_VENDOR_SHIMLOCK_STR` (macro, line 19) `#define EFI_VENDOR_SHIMLOCK_STR`
  - `EFI_VARIABLE_NON_VOLATILE` (macro, line 21) `#define EFI_VARIABLE_NON_VOLATILE`
  - `EFI_VARIABLE_BOOTSERVICE_ACCESS` (macro, line 22) `#define EFI_VARIABLE_BOOTSERVICE_ACCESS`
  - `EFI_VARIABLE_RUNTIME_ACCESS` (macro, line 23) `#define EFI_VARIABLE_RUNTIME_ACCESS`
  - `EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS` (macro, line 24) `#define EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS`
  - `EFI_VENDOR_VARIABLE_STR` (macro, line 30) `#define EFI_VENDOR_VARIABLE_STR(vendor, name)`
  - `EFI_GLOBAL_VARIABLE_STR` (macro, line 32) `#define EFI_GLOBAL_VARIABLE_STR(name)`
  - `EFI_LOADER_VARIABLE_STR` (macro, line 33) `#define EFI_LOADER_VARIABLE_STR(name)`
  - `EFI_SYSTEMD_VARIABLE_STR` (macro, line 34) `#define EFI_SYSTEMD_VARIABLE_STR(name)`
  - `EFI_SHIMLOCK_VARIABLE_STR` (macro, line 35) `#define EFI_SHIMLOCK_VARIABLE_STR(name)`
  - `EFIVAR_PATH` (macro, line 37) `#define EFIVAR_PATH(variable)`
  - `EFIVAR_CACHE_PATH` (macro, line 38) `#define EFIVAR_CACHE_PATH(variable)`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/efivars-fundamental.h`, `src/systemd/sd-id128.h`
- Imported by: `src/basic/efivars.c`, `src/bless-boot/bless-boot-generator.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootctl.c`, `src/core/efi-random.c`, `src/cryptsetup/cryptsetup.c`, `src/factory-reset/factory-reset-tool.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/import/import-generator.c`, `src/login/logind-dbus.c`, `src/measure/measure-tool.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/shared/bootspec.c`, `src/shared/condition.c`, `src/shared/creds-util.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/factory-reset.c`, `src/shared/hibernate-util.c`, `src/shared/mount-setup.c`, `src/sleep/sleep.c`, `src/systemctl/systemctl-start-special.c`, `src/test/test-condition.c`, `src/test/test-sleep-config.c`

## src/basic/env-file.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_env_file_internal` (function, line 27) `static int parse_env_file_internal(
                FILE *f,
                const char *fname,
 ...`
  - `check_utf8ness_and_warn` (function, line 293) `static int check_utf8ness_and_warn(
                const char *filename, unsigned line,
        ...`
  - `parse_env_file_push` (function, line 320) `static int parse_env_file_push(
                const char *filename, unsigned line,
            ...`
  - `parse_env_filev` (function, line 356) `int parse_env_filev(
                FILE *f,
                const char *fname,
                ...`
  - `parse_env_file_fdv` (function, line 372) `int parse_env_file_fdv(int fd, const char *fname, va_list ap)`
  - `parse_env_file_sentinel` (function, line 389) `int parse_env_file_sentinel(
                FILE *f,
                const char *fname,
        ...`
  - `parse_env_file_fd_sentinel` (function, line 406) `int parse_env_file_fd_sentinel(
                int fd,
                const char *fname, /* onl...`
  - `parse_env_datav` (function, line 423) `int parse_env_datav(
                const char *data,
                size_t size,
             ...`
  - `parse_env_data_sentinel` (function, line 441) `int parse_env_data_sentinel(
                const char *data,
                size_t size,
     ...`
  - `load_env_file_push` (function, line 457) `static int load_env_file_push(
                const char *filename, unsigned line,
             ...`
  - `load_env_file` (function, line 484) `int load_env_file(FILE *f, const char *fname, char ***ret)`
  - `load_env_file_push_pairs` (function, line 499) `static int load_env_file_push_pairs(
                const char *filename, unsigned line,
       ...`
  - `load_env_file_pairs` (function, line 532) `int load_env_file_pairs(FILE *f, const char *fname, char ***ret)`
  - `load_env_file_pairs_fd` (function, line 547) `int load_env_file_pairs_fd(int fd, const char *fname, char ***ret)`
  - `merge_env_file_push` (function, line 560) `static int merge_env_file_push(
                const char *filename, unsigned line,
            ...`
  - `merge_env_file` (function, line 596) `int merge_env_file(
                char ***env,
                FILE *f,
                const c...`
  - `env_file_fputs_escaped` (function, line 611) `static void env_file_fputs_escaped(FILE *f, const char *p)`
  - `env_file_fputs_assignment` (function, line 634) `void env_file_fputs_assignment(FILE *f, const char *k, const char *v)`
  - `write_env_var` (function, line 646) `static void write_env_var(FILE *f, const char *v)`
  - `write_env_file` (function, line 668) `int write_env_file(int dir_fd, const char *fname, char **headers, char **l, WriteEnvFileFlags flags)`
  - `STRV_FOREACH` (function, line 697) `STRV_FOREACH(i, headers)`
  - `write_vconsole_conf` (function, line 715) `int write_vconsole_conf(int dir_fd, const char *fname, char **l)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/label.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/basic/utf8.h`

## src/basic/env-file.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `WriteEnvFileFlags` (enum, line 23)
  - `parse_env_filev` (function, line 6) `int parse_env_filev(FILE *f, const char *fname, va_list ap);`
  - `parse_env_file_fdv` (function, line 7) `int parse_env_file_fdv(int fd, const char *fname, va_list ap);`
  - `parse_env_datav` (function, line 13) `int parse_env_datav(const char *data, size_t size, const char *fname, va_list ap);`
  - `load_env_file` (function, line 17) `int load_env_file(FILE *f, const char *fname, char ***ret);`
  - `load_env_file_pairs` (function, line 18) `int load_env_file_pairs(FILE *f, const char *fname, char ***ret);`
  - `load_env_file_pairs_fd` (function, line 19) `int load_env_file_pairs_fd(int fd, const char *fname, char ***ret);`
  - `merge_env_file` (function, line 21) `int merge_env_file(char ***env, FILE *f, const char *fname);`
  - `write_env_file` (function, line 27) `int write_env_file(int dir_fd, const char *fname, char **headers, char **l, WriteEnvFileFlags flags);`
  - `write_vconsole_conf` (function, line 29) `int write_vconsole_conf(int dir_fd, const char *fname, char **l);`
  - `env_file_fputs_assignment` (function, line 31) `void env_file_fputs_assignment(FILE *f, const char *k, const char *v);`
  - `parse_env_file` (macro, line 9) `#define parse_env_file(f, fname, ...)`
  - `parse_env_file_fd` (macro, line 11) `#define parse_env_file_fd(fd, fname, ...)`
  - `parse_env_data` (macro, line 15) `#define parse_env_data(text, size, fname, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/env-file.c`, `src/basic/hostname-util.c`, `src/basic/os-util.c`, `src/bootctl/bootctl-install.c`, `src/core/execute.c`, `src/environment-d-generator/environment-d-generator.c`, `src/firstboot/firstboot.c`, `src/fuzz/fuzz-env-file.c`, `src/hostname/hostnamed.c`, `src/journal-remote/journal-upload.c`, `src/journal/journald-stream.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-network/sd-network.c`, `src/locale/localed-util.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/resolve/resolved-link.c`, `src/shared/bootspec.c`, `src/shared/cgroup-show.c`, `src/shared/condition.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/env-file-label.c`, `src/shared/exec-util.c`, `src/shared/kernel-image.c`, `src/shared/locale-setup.c`, `src/shared/tests.c`, `src/test/test-env-file.c`, `src/vconsole/vconsole-setup.c`

## src/basic/env-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sc_arg_max` (function, line 25) `size_t sc_arg_max(void)`
  - `env_name_is_valid_n` (function, line 31) `static bool env_name_is_valid_n(const char *e, size_t n)`
  - `env_name_is_valid` (function, line 57) `bool env_name_is_valid(const char *e)`
  - `env_value_is_valid` (function, line 61) `bool env_value_is_valid(const char *e)`
  - `env_assignment_is_valid` (function, line 81) `bool env_assignment_is_valid(const char *e)`
  - `strv_env_is_valid` (function, line 104) `bool strv_env_is_valid(char * const *e)`
  - `STRV_FOREACH` (function, line 105) `STRV_FOREACH(p, e)`
  - `strv_env_name_is_valid` (function, line 121) `bool strv_env_name_is_valid(char * const *l)`
  - `STRV_FOREACH` (function, line 122) `STRV_FOREACH(p, l)`
  - `strv_env_name_or_assignment_is_valid` (function, line 133) `bool strv_env_name_or_assignment_is_valid(char * const *l)`
  - `STRV_FOREACH` (function, line 134) `STRV_FOREACH(p, l)`
  - `env_append` (function, line 145) `static int env_append(char **e, char ***k, char **a)`
  - `_strv_env_merge` (function, line 187) `char** _strv_env_merge(char **first, ...)`
  - `env_match` (function, line 234) `static bool env_match(const char *t, const char *pattern)`
  - `env_entry_has_name` (function, line 260) `static bool env_entry_has_name(const char *entry, const char *name)`
  - `strv_env_delete` (function, line 273) `char** strv_env_delete(char **x, size_t n_lists, ...)`
  - `STRV_FOREACH` (function, line 287) `STRV_FOREACH(k, x)`
  - `strv_env_unset` (function, line 317) `char** strv_env_unset(char **l, const char *p)`
  - `strv_env_unset_many_internal` (function, line 340) `char** strv_env_unset_many_internal(char **l, ...)`
  - `strv_env_replace_consume` (function, line 374) `int strv_env_replace_consume(char ***l, char *p)`
  - `STRV_FOREACH` (function, line 394) `STRV_FOREACH(f, *l)
                if (env_entry_has_name(*f, name))`
  - `strv_env_replace_strdup` (function, line 409) `int strv_env_replace_strdup(char ***l, const char *assignment)`
  - `strv_env_replace_strdup_passthrough` (function, line 422) `int strv_env_replace_strdup_passthrough(char ***l, const char *assignment)`
  - `strv_env_assign` (function, line 451) `int strv_env_assign(char ***l, const char *key, const char *value)`
  - `strv_env_assignf` (function, line 471) `int strv_env_assignf(char ***l, const char *key, const char *valuef, ...)`
  - `_strv_env_assign_many` (function, line 500) `int _strv_env_assign_many(char ***l, ...)`
  - `strv_env_get_n` (function, line 542) `char* strv_env_get_n(char * const *l, const char *name, size_t k, ReplaceEnvFlags flags)`
  - `strv_env_pairs_get` (function, line 568) `char* strv_env_pairs_get(char **l, const char *name)`
  - `strv_env_get_merged` (function, line 580) `int strv_env_get_merged(char **l, char ***ret)`
  - `STRV_FOREACH_PAIR` (function, line 592) `STRV_FOREACH_PAIR(key, value, l)`
  - `strv_env_clean_with_callback` (function, line 608) `char** strv_env_clean_with_callback(char **l, void (*invalid_callback)(const char *p, void *userd...`
  - `STRV_FOREACH` (function, line 611) `STRV_FOREACH(p, l)`
  - `STRV_FOREACH` (function, line 623) `STRV_FOREACH(q, p + 1)
                        if (strneq(*p, *q, n) && (*q)[n] == '=')`
  - `strv_extend_with_length` (function, line 643) `static int strv_extend_with_length(char ***l, const char *s, size_t n)`
  - `strv_env_get_n_validated` (function, line 653) `static int strv_env_get_n_validated(
                char **env,
                const char *name...`
  - `replace_env_full` (function, line 689) `int replace_env_full(
                const char *format,
                size_t length,
        ...`
  - `replace_env_argv` (function, line 892) `int replace_env_argv(
                char **argv,
                char **env,
                ch...`
  - `STRV_FOREACH` (function, line 912) `STRV_FOREACH(i, argv)`
  - `getenv_bool` (function, line 991) `int getenv_bool(const char *p)`
  - `secure_getenv_bool` (function, line 1001) `int secure_getenv_bool(const char *p)`
  - `secure_getenv_uint64` (function, line 1011) `int secure_getenv_uint64(const char *p, uint64_t *ret)`
  - `set_unset_env` (function, line 1023) `int set_unset_env(const char *name, const char *value, bool overwrite)`
  - `putenv_dup` (function, line 1032) `int putenv_dup(const char *assignment, bool override)`
  - `setenv_systemd_exec_pid` (function, line 1045) `int setenv_systemd_exec_pid(bool update_only)`
  - `setenv_systemd_log_level` (function, line 1065) `int setenv_systemd_log_level(void)`
  - `getenv_path_list` (function, line 1076) `int getenv_path_list(const char *name, char ***ret_paths)`
  - `STRV_FOREACH` (function, line 1092) `STRV_FOREACH(p, l)`
  - `getenv_steal_erase` (function, line 1114) `int getenv_steal_erase(const char *name, char **ret)`
  - `setenvf` (function, line 1148) `int setenvf(const char *name, bool overwrite, const char *valuef, ...)`
  - `VALID_BASH_ENV_NAME_CHARS` (macro, line 21) `#define VALID_BASH_ENV_NAME_CHARS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`

## src/basic/env-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ReplaceEnvFlags` (enum, line 12)
  - `replace_env` (function, line 19) `static inline int replace_env(const char *format, char **env, ReplaceEnvFlags flags, char **ret)`
  - `strv_env_get` (function, line 48) `static inline char* strv_env_get(char * const *x, const char *n)`
  - `sc_arg_max` (function, line 6) `size_t sc_arg_max(void);`
  - `env_name_is_valid` (function, line 8) `bool env_name_is_valid(const char *e);`
  - `env_value_is_valid` (function, line 9) `bool env_value_is_valid(const char *e);`
  - `env_assignment_is_valid` (function, line 10) `bool env_assignment_is_valid(const char *e);`
  - `replace_env_full` (function, line 18) `int replace_env_full(const char *format, size_t length, char **env, ReplaceEnvFlags flags, char **ret, char ***ret_unset_variables, char ***ret_bad_variables);`
  - `replace_env_argv` (function, line 23) `int replace_env_argv(char **argv, char **env, char ***ret, char ***ret_unset_variables, char ***ret_bad_variables);`
  - `strv_env_is_valid` (function, line 25) `bool strv_env_is_valid(char * const *e);`
  - `strv_env_name_is_valid` (function, line 26) `bool strv_env_name_is_valid(char * const *l);`
  - `strv_env_name_or_assignment_is_valid` (function, line 27) `bool strv_env_name_or_assignment_is_valid(char * const *l);`
  - `strv_env_clean_with_callback` (function, line 29) `char** strv_env_clean_with_callback(char **l, void (*invalid_callback)(const char *p, void *userdata), void *userdata);`
  - `_strv_env_merge` (function, line 32) `char** _strv_env_merge(char **first, ...);`
  - `strv_env_delete` (function, line 34) `char** strv_env_delete(char **x, size_t n_lists, ...);`
  - `strv_env_unset` (function, line 36) `char** strv_env_unset(char **l, const char *p);`
  - `strv_env_replace_consume` (function, line 39) `int strv_env_replace_consume(char ***l, char *p);`
  - `strv_env_replace_strdup` (function, line 40) `int strv_env_replace_strdup(char ***l, const char *assignment);`
  - `strv_env_replace_strdup_passthrough` (function, line 41) `int strv_env_replace_strdup_passthrough(char ***l, const char *assignment);`
  - `strv_env_assign` (function, line 42) `int strv_env_assign(char ***l, const char *key, const char *value);`
  - `strv_env_assignf` (function, line 43) `int strv_env_assignf(char ***l, const char *key, const char *valuef, ...) _printf_(3, 4);`
  - `strv_env_get_n` (function, line 47) `char* strv_env_get_n(char * const *l, const char *name, size_t k, ReplaceEnvFlags flags);`
  - `strv_env_get_merged` (function, line 53) `int strv_env_get_merged(char **l, char ***ret);`
  - `getenv_bool` (function, line 55) `int getenv_bool(const char *p);`
  - `secure_getenv_bool` (function, line 56) `int secure_getenv_bool(const char *p);`
  - `secure_getenv_uint64` (function, line 58) `int secure_getenv_uint64(const char *p, uint64_t *ret);`
  - `set_unset_env` (function, line 61) `int set_unset_env(const char *name, const char *value, bool overwrite);`
  - `putenv_dup` (function, line 64) `int putenv_dup(const char *assignment, bool override);`
  - `setenv_systemd_exec_pid` (function, line 66) `int setenv_systemd_exec_pid(bool update_only);`
  - `setenv_systemd_log_level` (function, line 67) `int setenv_systemd_log_level(void);`
  - `getenv_path_list` (function, line 71) `int getenv_path_list(const char *name, char ***ret_paths);`
  - `getenv_steal_erase` (function, line 73) `int getenv_steal_erase(const char *name, char **ret);`
  - `setenvf` (function, line 75) `int setenvf(const char *name, bool overwrite, const char *valuef, ...) _printf_(3,4);`
  - `strv_env_clean` (macro, line 30) `#define strv_env_clean(l)`
  - `strv_env_merge` (macro, line 33) `#define strv_env_merge(first, ...)`
  - `strv_env_unset_many` (macro, line 38) `#define strv_env_unset_many(l, ...)`
  - `strv_env_assign_many` (macro, line 45) `#define strv_env_assign_many(l, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/glyph-util.c`, `src/basic/initrd-util.c`, `src/basic/locale-util.c`, `src/basic/log-context.c`, `src/basic/log.c`, `src/basic/strv.c`, `src/basic/time-util.c`, `src/basic/virt.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/service.c`, `src/core/unit-printf.c`, `src/core/unit.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/dissect/dissect.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-bootspec.c`, `src/fuzz/fuzz-json.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homework-cifs.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/hostname/hostnamed.c`, `src/import/import.c`, `src/import/importd.c`, `src/import/pull.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal/cat.c`, `src/journal/journald-context.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/network-common.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-message.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/logind-dbus.c`, `src/machine/machine-dbus.c`, `src/machine/machinectl.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/network/networkd-manager.c`, `src/notify/notify.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/nss-systemd.c`, `src/nss-systemd/userdb-glue.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/remount-fs/remount-fs.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-hook.c`, `src/run/run.c`, `src/shared/bus-util.c`, `src/shared/condition.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-fido2.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/efi-loader.c`, `src/shared/enable-mempool.c`, `src/shared/exec-util.c`, `src/shared/extension-util.c`, `src/shared/factory-reset.c`, `src/shared/find-esp.c`, `src/shared/hibernate-util.c`, `src/shared/install-file.c`, `src/shared/kbd-util.c`, `src/shared/locale-setup.c`, `src/shared/log-assert-critical.c`, `src/shared/loop-util.c`, `src/shared/net-condition.c`, `src/shared/pager.c`, `src/shared/pkcs11-util.c`, `src/shared/pretty-print.c`, `src/shared/ptyfwd.c`, `src/shared/seccomp-util.c`, `src/shared/serialize.c`, `src/shared/tests.c`, `src/shared/varlink-io.systemd.service.c`, `src/shared/vconsole-util.c`, `src/shared/verbs.c`, `src/sleep/sleep.c`, `src/socket-activate/socket-activate.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysext/sysext.c`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdated.c`, `src/test/test-calendarspec.c`, `src/test/test-condition.c`, `src/test/test-env-file.c`, `src/test/test-env-util.c`, `src/test/test-exec-util.c`, `src/test/test-format-table.c`, `src/test/test-nss-hosts.c`, `src/test/test-time-util.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-clear.c`, `src/udev/udev-def.h`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/errno-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `errno_from_name` (function, line 14) `int errno_from_name(const char *name)`
  - `errno_name_no_fallback` (function, line 28) `const char* errno_name_no_fallback(int id)`
  - `errno_name_no_fallback` (function, line 37) `const char* errno_name_no_fallback(int id)`
  - `errno_name` (function, line 48) `const char* errno_name(int id, char buf[static ERRNO_NAME_BUF_LEN])`
  - `lookup_errno` (function, line 9) `static const struct errno_name* lookup_errno(register const char *str, register GPERF_LEN_TYPE len);`
- Depends on: `src/basic/errno-list.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/basic/errno-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `errno_is_valid` (function, line 9) `static inline bool errno_is_valid(int n)`
  - `errno_name` (function, line 15) `const char* errno_name(int id, char buf[static ERRNO_NAME_BUF_LEN]);`
  - `ERRNO_NAME_BUF_LEN` (macro, line 13) `#define ERRNO_NAME_BUF_LEN`
  - `ERRNO_NAME` (macro, line 18) `#define ERRNO_NAME(errnum)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/errno-list.c`, `src/basic/parse-util.c`, `src/core/dynamic-user.c`, `src/core/socket.c`, `src/core/varlink-execute.c`, `src/home/homed-home.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-transaction.c`, `src/shared/seccomp-util.c`, `src/shared/tests.h`, `src/test/test-bpf-devices.c`, `src/test/test-errno-list.c`, `src/test/test-execute.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-process-util.c`, `src/test/test-seccomp.c`, `src/test/test-stat-util.c`, `src/udev/udev-error.c`, `src/udev/udev-worker.c`, `src/userdb/userdbctl.c`

## src/basic/errno-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strerror_or_eof` (function, line 5) `const char* strerror_or_eof(int errnum, char *buf, size_t buflen)`
- Depends on: `src/basic/errno-util.h`

## src/basic/errno-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_reset_errno_` (function, line 22) `static inline void _reset_errno_(int *saved_errno)`
  - `negative_errno` (function, line 48) `static inline int negative_errno(void)`
  - `RET_NERRNO` (function, line 57) `static inline int RET_NERRNO(int ret)`
  - `errno_or_else` (function, line 90) `static inline int errno_or_else(int fallback)`
  - `ERRNO_IS_NEG_TRANSIENT` (function, line 110) `static inline bool ERRNO_IS_NEG_TRANSIENT(intmax_t r)`
  - `ERRNO_IS_NEG_DISCONNECT` (function, line 124) `static inline bool ERRNO_IS_NEG_DISCONNECT(intmax_t r)`
  - `ERRNO_IS_NEG_RESOURCE` (function, line 154) `static inline bool ERRNO_IS_NEG_RESOURCE(intmax_t r)`
  - `ERRNO_IS_NEG_NOT_SUPPORTED` (function, line 163) `static inline bool ERRNO_IS_NEG_NOT_SUPPORTED(intmax_t r)`
  - `ERRNO_IS_NEG_IOCTL_NOT_SUPPORTED` (function, line 177) `static inline bool ERRNO_IS_NEG_IOCTL_NOT_SUPPORTED(intmax_t r)`
  - `ERRNO_IS_NEG_PRIVILEGE` (function, line 183) `static inline bool ERRNO_IS_NEG_PRIVILEGE(intmax_t r)`
  - `ERRNO_IS_NEG_FS_WRITE_REFUSED` (function, line 191) `static inline bool ERRNO_IS_NEG_FS_WRITE_REFUSED(intmax_t r)`
  - `ERRNO_IS_NEG_DISK_SPACE` (function, line 197) `static inline bool ERRNO_IS_NEG_DISK_SPACE(intmax_t r)`
  - `ERRNO_IS_NEG_DEVICE_ABSENT` (function, line 206) `static inline bool ERRNO_IS_NEG_DEVICE_ABSENT(intmax_t r)`
  - `ERRNO_IS_NEG_DEVICE_ABSENT_OR_EMPTY` (function, line 215) `static inline bool ERRNO_IS_NEG_DEVICE_ABSENT_OR_EMPTY(intmax_t r)`
  - `ERRNO_IS_NEG_XATTR_ABSENT` (function, line 223) `static inline bool ERRNO_IS_NEG_XATTR_ABSENT(intmax_t r)`
  - `strerror_or_eof` (function, line 19) `const char* strerror_or_eof(int errnum, char *buf, size_t buflen);`
  - `ERRNO_BUF_LEN` (macro, line 9) `#define ERRNO_BUF_LEN`
  - `STRERROR` (macro, line 16) `#define STRERROR(errnum)`
  - `STRERROR_OR_EOF` (macro, line 20) `#define STRERROR_OR_EOF(errnum)`
  - `PROTECT_ERRNO` (macro, line 29) `#define PROTECT_ERRNO`
  - `UNPROTECT_ERRNO` (macro, line 32) `#define UNPROTECT_ERRNO`
  - `LOCAL_ERRNO` (macro, line 38) `#define LOCAL_ERRNO(value)`
  - `return_with_errno` (macro, line 42) `#define return_with_errno(r, err)`
  - `RET_GATHER` (macro, line 82) `#define RET_GATHER(acc, err)`
  - `_DEFINE_ABS_WRAPPER` (macro, line 102) `#define _DEFINE_ABS_WRAPPER(name)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/string.h`
- Imported by: `src/analyze/analyze-calendar.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-timestamp.c`, `src/analyze/analyze-verify-util.c`, `src/basic/argv-util.c`, `src/basic/assert-util.c`, `src/basic/btrfs.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/chattr-util.c`, `src/basic/conf-files.c`, `src/basic/confidential-virt.c`, `src/basic/dlfcn-util.c`, `src/basic/env-util.c`, `src/basic/errno-util.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/glob-util.c`, `src/basic/in-addr-util.c`, `src/basic/initrd-util.c`, `src/basic/io-util.c`, `src/basic/lock-util.c`, `src/basic/log.c`, `src/basic/memfd-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/os-util.c`, `src/basic/path-util.c`, `src/basic/pidfd-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/psi-util.c`, `src/basic/rlimit-util.c`, `src/basic/signal-util.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/sync-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-range.c`, `src/basic/user-util.c`, `src/basic/user-util.h`, `src/basic/xattr-util.c`, `src/binfmt/binfmt.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootspec-util.c`, `src/busctl/busctl.c`, `src/core/apparmor-setup.c`, `src/core/automount.c`, `src/core/bpf-firewall.c`, `src/core/bpf-foreign.c`, `src/core/cgroup.c`, `src/core/clock-warp.c`, `src/core/dbus-manager.c`, `src/core/dbus.c`, `src/core/exec-credential.c`, `src/core/generator-setup.c`, `src/core/import-creds.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/selinux-access.c`, `src/core/selinux-setup.c`, `src/core/service.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/taint.c`, `src/core/varlink-manager.c`, `src/core/varlink.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/factory-reset/factory-reset-tool.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-varlink.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/homectl-fido2.c`, `src/home/homectl-pkcs11.c`, `src/home/homectl-recovery-key.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/home/user-record-password-quality.c`, `src/home/user-record-util.c`, `src/hostname/hostnamectl.c`, `src/import/import-generator.c`, `src/import/import-tar.c`, `src/import/pull-oci.c`, `src/import/pull-tar.c`, `src/import/test-tar.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-audit.c`, `src/journal/journald-client.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-creds.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-id128/id128-util.h`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/test-journal-dump.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/libudev/libudev-device.c`, `src/libudev/libudev-enumerate.c`, `src/libudev/libudev-hwdb.c`, `src/libudev/libudev-monitor.c`, `src/libudev/libudev-queue.c`, `src/libudev/libudev.c`, `src/locale/localed-util.c`, `src/login/inhibit.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-dbus.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/modules-load/modules-load.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/mstack/mstack-tool.c`, `src/mute-console/mute-console.c`, `src/network/generator/network-generator-main.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wiphy.c`, `src/nspawn/nspawn-mount.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-registry.c`, `src/nss-myhostname/nss-myhostname.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/nss-systemd.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/path/path-tool.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-stream.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/shared/acl-util.c`, `src/shared/async.c`, `src/shared/barrier.c`, `src/shared/base-filesystem.c`, `src/shared/binfmt-util.c`, `src/shared/blockdev-list.c`, `src/shared/blockdev-util.c`, `src/shared/bpf-dlopen.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-polkit.c`, `src/shared/bus-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-setup.c`, `src/shared/chown-recursive.c`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/creds-util.c`, `src/shared/daemon-util.c`, `src/shared/dissect-image.c`, `src/shared/edit-util.c`, `src/shared/elf-util.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/fdset.c`, `src/shared/find-esp.c`, `src/shared/fstab-util.c`, `src/shared/hwdb-util.c`, `src/shared/import-util.c`, `src/shared/install-file.c`, `src/shared/install.c`, `src/shared/journal-file-util.c`, `src/shared/journal-importer.c`, `src/shared/kbd-util.c`, `src/shared/killall.c`, `src/shared/label-util.c`, `src/shared/libaudit-util.c`, `src/shared/libcrypt-util.c`, `src/shared/locale-setup.c`, `src/shared/loop-util.c`, `src/shared/loopback-setup.c`, `src/shared/mkdir-label.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/notify-recv.c`, `src/shared/pam-util.c`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcrextend-util.c`, `src/shared/plymouth-util.h`, `src/shared/pretty-print.c`, `src/shared/ptyfwd.c`, `src/shared/quota-util.c`, `src/shared/reboot-util.c`, `src/shared/reread-partition-table.c`, `src/shared/rm-rf.c`, `src/shared/seccomp-util.h`, `src/shared/selinux-util.c`, `src/shared/shift-uid.c`, `src/shared/smack-util.c`, `src/shared/socket-forward.c`, `src/shared/socket-label.c`, `src/shared/switch-root.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/user-record-nss.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/detach-swap.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`, `src/sleep/sleep.c`, `src/sleep/test-battery-capacity.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-util.c`, `src/stdio-bridge/stdio-bridge.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-whoami.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/updatectl.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-architecture.c`, `src/test/test-barrier.c`, `src/test/test-blockdev-util.c`, `src/test/test-boot-timestamps.c`, `src/test/test-calendarspec.c`, `src/test/test-capability-util.c`, `src/test/test-cgroup-setup.c`, `src/test/test-cgroup-util.c`, `src/test/test-chown-rec.c`, `src/test/test-clock.c`, `src/test/test-condition.c`, `src/test/test-copy.c`, `src/test/test-dirent-util.c`, `src/test/test-display-quota.c`, `src/test/test-errno-util.c`, `src/test/test-exec-util.c`, `src/test/test-fileio.c`, `src/test/test-ipcrm.c`, `src/test/test-label.c`, `src/test/test-lock-util.c`, `src/test/test-loopback.c`, `src/test/test-memfd-util.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace-util.c`, `src/test/test-nsresource.c`, `src/test/test-path-util.c`, `src/test/test-proc-cmdline.c`, `src/test/test-process-util.c`, `src/test/test-procfs-util.c`, `src/test/test-raw-clone.c`, `src/test/test-reread-partition-table.c`, `src/test/test-sd-hwdb.c`, `src/test/test-sleep-config.c`, `src/test/test-stat-util.c`, `src/test/test-sysctl-util.c`, `src/test/test-terminal-util.c`, `src/test/test-tests.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-range.c`, `src/test/test-xattr-util.c`, `src/timedate/hwclock-util.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd.c`, `src/timesync/wait-sync.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/ata_id/ata_id.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/mtd_probe/mtd_probe.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-net_driver.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-error.c`, `src/udev/udev-format.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-trace.h`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`, `src/udev/udevd.c`, `src/udev/v4l_id/v4l_id.c`, `src/update-done/update-done.c`, `src/userdb/userdbctl.c`, `src/userdb/userwork.c`, `src/validatefs/validatefs.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-util.c`

## src/basic/escape.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cescape_char` (function, line 13) `int cescape_char(char c, char *buf)`
  - `cescape_length` (function, line 78) `char* cescape_length(const char *s, size_t n)`
  - `cunescape_one` (function, line 104) `int cunescape_one(const char *p, size_t length, char32_t *ret, bool *eight_bit, bool accept_nul)`
  - `cunescape_length_with_prefix` (function, line 290) `ssize_t cunescape_length_with_prefix(const char *s, size_t length, const char *prefix, UnescapeFl...`
  - `xescape_full` (function, line 365) `char* xescape_full(const char *s, const char *bad, size_t console_width, XEscapeFlags flags)`
  - `escape_non_printable_full` (function, line 441) `char* escape_non_printable_full(const char *str, size_t console_width, XEscapeFlags flags)`
  - `octescape` (function, line 450) `char* octescape(const char *s, size_t len)`
  - `decescape` (function, line 483) `char* decescape(const char *s, size_t len, const char *bad)`
  - `strcpy_backslash_escaped` (function, line 516) `static char* strcpy_backslash_escaped(char *t, const char *s, const char *bad)`
  - `shell_escape` (function, line 539) `char* shell_escape(const char *s, const char *bad)`
  - `shell_maybe_quote` (function, line 552) `char* shell_maybe_quote(const char *s, ShellEscapeFlags flags)`
  - `quote_command_line` (function, line 601) `char* quote_command_line(char * const *argv, ShellEscapeFlags flags)`
  - `STRV_FOREACH` (function, line 606) `STRV_FOREACH(a, argv)`
  - `cunescape` (function, line 372) `* reversed with cunescape(). If XESCAPE_8_BIT is specified, characters >= 127 are let through * unchanged. This corresponds to non-ASCII printable characters in pre-unicode encodings. * * If console_w`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/hexdecoct.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/basic/escape.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnescapeFlags` (enum, line 24)
  - `ShellEscapeFlags` (enum, line 29)
  - `XEscapeFlags` (enum, line 53)
  - `cescape` (function, line 39) `static inline char* cescape(const char *s)`
  - `cunescape_length` (function, line 46) `static inline ssize_t cunescape_length(const char *s, size_t length, UnescapeFlags flags, char **...`
  - `cunescape` (function, line 49) `static inline ssize_t cunescape(const char *s, UnescapeFlags flags, char **ret)`
  - `xescape` (function, line 59) `static inline char* xescape(const char *s, const char *bad)`
  - `cescape_char` (function, line 37) `int cescape_char(char c, char *buf);`
  - `cescape_length` (function, line 38) `char* cescape_length(const char *s, size_t n) _nonnull_if_nonzero_(1, 2);`
  - `cunescape_one` (function, line 43) `int cunescape_one(const char *p, size_t length, char32_t *ret, bool *eight_bit, bool accept_nul);`
  - `cunescape_length_with_prefix` (function, line 45) `ssize_t cunescape_length_with_prefix(const char *s, size_t length, const char *prefix, UnescapeFlags flags, char **ret);`
  - `xescape_full` (function, line 58) `char* xescape_full(const char *s, const char *bad, size_t console_width, XEscapeFlags flags);`
  - `octescape` (function, line 62) `char* octescape(const char *s, size_t len);`
  - `decescape` (function, line 63) `char* decescape(const char *s, size_t len, const char *bad) _nonnull_if_nonzero_(1, 2);`
  - `escape_non_printable_full` (function, line 64) `char* escape_non_printable_full(const char *str, size_t console_width, XEscapeFlags flags);`
  - `shell_escape` (function, line 66) `char* shell_escape(const char *s, const char *bad);`
  - `shell_maybe_quote` (function, line 67) `char* shell_maybe_quote(const char *s, ShellEscapeFlags flags);`
  - `quote_command_line` (function, line 68) `char* quote_command_line(char * const *argv, ShellEscapeFlags flags);`
  - `SHELL_NEED_ESCAPE` (macro, line 8) `#define SHELL_NEED_ESCAPE`
  - `SHELL_NEED_QUOTES` (macro, line 15) `#define SHELL_NEED_QUOTES`
  - `SHELL_NEED_ESCAPE_POSIX` (macro, line 22) `#define SHELL_NEED_ESCAPE_POSIX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze-smbios11.c`, `src/backlight/backlight.c`, `src/basic/env-file.c`, `src/basic/escape.c`, `src/basic/extract-word.c`, `src/basic/process-util.c`, `src/basic/socket-util.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/bootctl/bootctl.c`, `src/busctl/busctl.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-util.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/job.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/service.c`, `src/core/swap.c`, `src/core/unit.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`, `src/cryptsetup/cryptsetup.c`, `src/dissect/dissect.c`, `src/environment-d-generator/environment-d-generator.c`, `src/fuzz/fuzz-bootspec.c`, `src/hostname/hostnamed.c`, `src/import/pull-common.c`, `src/import/pull-oci.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-stream.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localed-util.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-user.c`, `src/login/logind.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-state-file.c`, `src/network/networkd-util.c`, `src/notify/notify.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/resolve/resolvectl.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/shared/bpf-program.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/cgroup-show.c`, `src/shared/conf-parser.c`, `src/shared/cryptsetup-util.c`, `src/shared/dns-packet.c`, `src/shared/dns-rr.c`, `src/shared/dropin.c`, `src/shared/elf-util.c`, `src/shared/exec-util.c`, `src/shared/firewall-util.c`, `src/shared/fork-notify.c`, `src/shared/generator.c`, `src/shared/journal-importer.c`, `src/shared/machine-credential.c`, `src/shared/open-file.c`, `src/shared/osc-context.c`, `src/shared/pcrextend-util.c`, `src/shared/pkcs11-util.c`, `src/shared/serialize.c`, `src/shared/swtpm-util.c`, `src/socket-activate/socket-activate.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-set-environment.c`, `src/sysupdate/sysupdated.c`, `src/test/test-core-unit.c`, `src/test/test-ellipsize.c`, `src/test/test-escape.c`, `src/test/test-json.c`, `src/test/test-libmount.c`, `src/test/test-socket-util.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/net/link-config.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/userdb/userdbctl.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/ether-addr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hw_addr_to_string_full` (function, line 14) `char* hw_addr_to_string_full(
                const struct hw_addr_data *addr,
                Ha...`
  - `hw_addr_set` (function, line 36) `struct hw_addr_data *hw_addr_set(struct hw_addr_data *addr, const uint8_t *bytes, size_t length)`
  - `hw_addr_compare` (function, line 45) `int hw_addr_compare(const struct hw_addr_data *a, const struct hw_addr_data *b)`
  - `hw_addr_hash_func` (function, line 58) `void hw_addr_hash_func(const struct hw_addr_data *p, struct siphash *state)`
  - `hw_addr_is_null` (function, line 66) `bool hw_addr_is_null(const struct hw_addr_data *addr)`
  - `ether_addr_to_string` (function, line 74) `char* ether_addr_to_string(const struct ether_addr *addr, char buffer[ETHER_ADDR_TO_STRING_MAX])`
  - `ether_addr_compare` (function, line 93) `int ether_addr_compare(const struct ether_addr *a, const struct ether_addr *b)`
  - `ether_addr_hash_func` (function, line 97) `static void ether_addr_hash_func(const struct ether_addr *p, struct siphash *state)`
  - `ether_addr_is_broadcast` (function, line 101) `bool ether_addr_is_broadcast(const struct ether_addr *addr)`
  - `parse_hw_addr_one_field` (function, line 109) `static int parse_hw_addr_one_field(const char **s, char sep, size_t len, uint8_t *buf)`
  - `parse_hw_addr_full` (function, line 167) `int parse_hw_addr_full(const char *s, size_t expected_len, struct hw_addr_data *ret)`
  - `parse_ether_addr` (function, line 253) `int parse_ether_addr(const char *s, struct ether_addr *ret)`
  - `ether_addr_mark_random` (function, line 268) `void ether_addr_mark_random(struct ether_addr *addr)`
- Depends on: `src/basic/ether-addr-util.h`, `src/basic/hash-funcs.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`

## src/basic/ether-addr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hw_addr_data` (struct, line 14)
  - `HardwareAddressToStringFlags` (enum, line 31)
  - `parse_hw_addr` (function, line 26) `static inline int parse_hw_addr(const char *s, struct hw_addr_data *ret)`
  - `hw_addr_to_string` (function, line 40) `static inline char* hw_addr_to_string(const struct hw_addr_data *addr, char buffer[static HW_ADDR...`
  - `hw_addr_equal` (function, line 56) `static inline bool hw_addr_equal(const struct hw_addr_data *a, const struct hw_addr_data *b)`
  - `ether_addr_equal` (function, line 73) `static inline bool ether_addr_equal(const struct ether_addr *a, const struct ether_addr *b)`
  - `ether_addr_is_null` (function, line 79) `static inline bool ether_addr_is_null(const struct ether_addr *addr)`
  - `ether_addr_is_multicast` (function, line 85) `static inline bool ether_addr_is_multicast(const struct ether_addr *addr)`
  - `ether_addr_is_unicast` (function, line 90) `static inline bool ether_addr_is_unicast(const struct ether_addr *addr)`
  - `ether_addr_is_local` (function, line 94) `static inline bool ether_addr_is_local(const struct ether_addr *addr)`
  - `ether_addr_is_global` (function, line 100) `static inline bool ether_addr_is_global(const struct ether_addr *addr)`
  - `parse_hw_addr_full` (function, line 25) `int parse_hw_addr_full(const char *s, size_t expected_len, struct hw_addr_data *ret);`
  - `parse_ether_addr` (function, line 29) `int parse_ether_addr(const char *s, struct ether_addr *ret);`
  - `hw_addr_to_string_full` (function, line 36) `char* hw_addr_to_string_full( const struct hw_addr_data *addr, HardwareAddressToStringFlags flags, char buffer[static HW_ADDR_TO_STRING_MAX]);`
  - `hw_addr_set` (function, line 52) `struct hw_addr_data *hw_addr_set(struct hw_addr_data *addr, const uint8_t *bytes, size_t length);`
  - `hw_addr_hash_func` (function, line 54) `void hw_addr_hash_func(const struct hw_addr_data *p, struct siphash *state);`
  - `hw_addr_compare` (function, line 55) `int hw_addr_compare(const struct hw_addr_data *a, const struct hw_addr_data *b);`
  - `ether_addr_to_string` (function, line 68) `char* ether_addr_to_string(const struct ether_addr *addr, char buffer[ETHER_ADDR_TO_STRING_MAX]);`
  - `ether_addr_compare` (function, line 72) `int ether_addr_compare(const struct ether_addr *a, const struct ether_addr *b);`
  - `ether_addr_mark_random` (function, line 107) `void ether_addr_mark_random(struct ether_addr *addr);`
  - `hw_addr_hash_ops` (variable, line 61) `extern const struct hash_ops hw_addr_hash_ops;`
  - `hw_addr_hash_ops_free` (variable, line 62) `extern const struct hash_ops hw_addr_hash_ops_free;`
  - `ether_addr_hash_ops` (variable, line 104) `extern const struct hash_ops ether_addr_hash_ops;`
  - `ether_addr_hash_ops_free` (variable, line 105) `extern const struct hash_ops ether_addr_hash_ops_free;`
  - `HW_ADDR_MAX_SIZE` (macro, line 12) `#define HW_ADDR_MAX_SIZE`
  - `HW_ADDR_TO_STRING_MAX` (macro, line 35) `#define HW_ADDR_TO_STRING_MAX`
  - `HW_ADDR_TO_STR_FULL` (macro, line 47) `#define HW_ADDR_TO_STR_FULL(hw_addr, flags)`
  - `HW_ADDR_TO_STR` (macro, line 48) `#define HW_ADDR_TO_STR(hw_addr)`
  - `HW_ADDR_NULL` (macro, line 50) `#define HW_ADDR_NULL`
  - `ETHER_ADDR_FORMAT_STR` (macro, line 64) `#define ETHER_ADDR_FORMAT_STR`
  - `ETHER_ADDR_FORMAT_VAL` (macro, line 65) `#define ETHER_ADDR_FORMAT_VAL(x)`
  - `ETHER_ADDR_TO_STRING_MAX` (macro, line 67) `#define ETHER_ADDR_TO_STRING_MAX`
  - `ETHER_ADDR_TO_STR` (macro, line 70) `#define ETHER_ADDR_TO_STR(addr)`
  - `ETHER_ADDR_NULL` (macro, line 77) `#define ETHER_ADDR_NULL`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/netinet/in.h`, `src/include/uapi/linux/if_infiniband.h`
- Imported by: `src/basic/ether-addr-util.c`, `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/network/generator/network-generator.h`, `src/network/netdev/bond.c`, `src/network/netdev/netdev.h`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.h`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-link.h`, `src/network/networkd-neighbor.h`, `src/network/networkd-network-bus.c`, `src/network/networkd-wifi.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/shared/conf-parser.c`, `src/shared/ethtool-util.c`, `src/shared/netif-sriov.c`, `src/shared/netif-util.c`, `src/shared/wifi-util.c`, `src/test/test-ether-addr-util.c`, `src/udev/net/link-config.c`, `src/udev/net/link-config.h`, `src/udev/udev-builtin-net_id.c`, `src/vmspawn/vmspawn.c`

## src/basic/extract-word.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extract_first_word` (function, line 10) `int extract_first_word(const char **p, char **ret, const char *separators, ExtractFlags flags)`
  - `extract_first_word_and_warn` (function, line 190) `int extract_first_word_and_warn(
                const char **p,
                char **ret,
    ...`
  - `extract_many_words_internal` (function, line 237) `int extract_many_words_internal(const char **p, const char *separators, unsigned flags, ...)`
  - `FOREACH_ARRAY` (function, line 271) `FOREACH_ARRAY(i, l, n)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/utf8.h`

## src/basic/extract-word.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExtractFlags` (enum, line 6)
  - `extract_first_word` (function, line 20) `int extract_first_word(const char **p, char **ret, const char *separators, ExtractFlags flags);`
  - `extract_first_word_and_warn` (function, line 21) `int extract_first_word_and_warn(const char **p, char **ret, const char *separators, ExtractFlags flags, const char *unit, const char *filename, unsigned line, const char *rvalue);`
  - `extract_many_words` (macro, line 24) `#define extract_many_words(p, separators, flags, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/basic/capability-list.c`, `src/basic/cgroup-util.c`, `src/basic/env-util.c`, `src/basic/extract-word.c`, `src/basic/fileio.c`, `src/basic/hashmap.c`, `src/basic/log.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/proc-cmdline.c`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/rlimit-util.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/core/cgroup.c`, `src/core/device.c`, `src/core/dynamic-user.c`, `src/core/execute-serialize.c`, `src/core/load-fragment.c`, `src/core/namespace.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/unit-serialize.c`, `src/coredump/coredumpctl.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/home/homectl.c`, `src/hostname/hostnamed.c`, `src/import/import-generator.c`, `src/import/pull-oci.c`, `src/integritysetup/integrity-util.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.c`, `src/journal/journalctl.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localed-util.c`, `src/login/logind-action.c`, `src/login/logind-inhibit.c`, `src/login/logind-session.c`, `src/login/pam_systemd.c`, `src/machine/machine.c`, `src/mstack/mstack-tool.c`, `src/network/generator/network-generator.c`, `src/network/netdev/bond.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/vlan.c`, `src/network/netdev/wireguard.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dns.c`, `src/network/networkd-json.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-wwan.c`, `src/network/tc/ets.c`, `src/network/tc/tc-util.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/repart/repart.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-link.c`, `src/shared/acl-util.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/bus-unit-util.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/coredump-util.c`, `src/shared/cpu-set-util.c`, `src/shared/dissect-image.c`, `src/shared/ethtool-util.c`, `src/shared/fdisk-util.c`, `src/shared/firewall-util.c`, `src/shared/fstab-util.c`, `src/shared/image-policy.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/install.c`, `src/shared/lsm-util.c`, `src/shared/machine-credential.c`, `src/shared/mount-util.c`, `src/shared/net-condition.c`, `src/shared/nsflags.c`, `src/shared/open-file.c`, `src/shared/parse-helpers.c`, `src/shared/printk-util.c`, `src/shared/ptyfwd.c`, `src/shared/securebits-util.c`, `src/shared/serialize.c`, `src/shared/sleep-config.c`, `src/shared/socket-netlink.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/varlink-serialize.c`, `src/shared/vconsole-util.c`, `src/sleep/battery-capacity.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysusers/sysusers.c`, `src/test/test-bus-unit-util.c`, `src/test/test-execute.c`, `src/test/test-extract-word.c`, `src/test/test-serialize.c`, `src/test/test-string-util.c`, `src/test/test-strv.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-conf.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udevadm-util.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/fd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `close_nointr` (function, line 31) `int close_nointr(int fd)`
  - `safe_close` (function, line 52) `int safe_close(int fd)`
  - `safe_close_pair` (function, line 74) `void safe_close_pair(int p[static 2])`
  - `close_many` (function, line 88) `void close_many(const int fds[], size_t n_fds)`
  - `close_many_unset` (function, line 95) `void close_many_unset(int fds[], size_t n_fds)`
  - `close_many_and_free` (function, line 102) `void close_many_and_free(int *fds, size_t n_fds)`
  - `fclose_nointr` (function, line 109) `int fclose_nointr(FILE *f)`
  - `safe_fclose` (function, line 126) `FILE* safe_fclose(FILE *f)`
  - `safe_closedir` (function, line 139) `DIR* safe_closedir(DIR *d)`
  - `fd_nonblock` (function, line 150) `int fd_nonblock(int fd, bool nonblock)`
  - `stdio_disable_nonblock` (function, line 169) `int stdio_disable_nonblock(void)`
  - `fd_cloexec` (function, line 182) `int fd_cloexec(int fd, bool cloexec)`
  - `fd_cloexec_many` (function, line 198) `int fd_cloexec_many(const int fds[], size_t n_fds, bool cloexec)`
  - `FOREACH_ARRAY` (function, line 203) `FOREACH_ARRAY(fd, fds, n_fds)`
  - `fd_in_set` (function, line 213) `static bool fd_in_set(int fd, const int fds[], size_t n_fds)`
  - `FOREACH_ARRAY` (function, line 217) `FOREACH_ARRAY(i, fds, n_fds)`
  - `get_max_fd` (function, line 228) `int get_max_fd(void)`
  - `close_all_fds_frugal` (function, line 249) `int close_all_fds_frugal(const int except[], size_t n_except)`
  - `close_all_fds_special_case` (function, line 282) `static int close_all_fds_special_case(const int except[], size_t n_except)`
  - `close_all_fds_without_malloc` (function, line 319) `int close_all_fds_without_malloc(const int except[], size_t n_except)`
  - `close_all_fds` (function, line 333) `int close_all_fds(const int except[], size_t n_except)`
  - `pack_fds` (function, line 400) `int pack_fds(int fds[], size_t n_fds)`
  - `fd_validate` (function, line 447) `int fd_validate(int fd)`
  - `same_fd` (function, line 457) `int same_fd(int a, int b)`
  - `dup` (function, line 467) `* for dup()ed file descriptors, but not otherwise. If we don't have F_DUPFD_QUERY/kcmp() this wil...`
  - `fdname_is_valid` (function, line 545) `bool fdname_is_valid(const char *s)`
  - `fd_get_path` (function, line 572) `int fd_get_path(int fd, char **ret)`
  - `move_fd` (function, line 588) `int move_fd(int from, int to, int cloexec)`
  - `fd_move_above_stdio` (function, line 632) `int fd_move_above_stdio(int fd)`
  - `rearrange_stdio` (function, line 669) `int rearrange_stdio(int original_input_fd, int original_output_fd, int original_error_fd)`
  - `fd_reopen` (function, line 774) `int fd_reopen(int fd, int flags)`
  - `fd_reopen_propagate_append_and_position` (function, line 821) `int fd_reopen_propagate_append_and_position(int fd, int flags)`
  - `fd_reopen_condition` (function, line 861) `int fd_reopen_condition(
                int fd,
                int flags,
                int m...`
  - `fd_is_opath` (function, line 893) `int fd_is_opath(int fd)`
  - `fd_vet_accmode` (function, line 905) `int fd_vet_accmode(int fd, int mode)`
  - `fd_is_writable` (function, line 943) `int fd_is_writable(int fd)`
  - `fd_verify_safe_flags_full` (function, line 958) `int fd_verify_safe_flags_full(int fd, int extra_flags)`
  - `read_nr_open` (function, line 990) `unsigned read_nr_open(void)`
  - `fd_get_diskseq` (function, line 1014) `int fd_get_diskseq(int fd, uint64_t *ret)`
  - `is_literal_root` (function, line 1035) `static bool is_literal_root(const char *p)`
  - `path_is_root_at` (function, line 1044) `int path_is_root_at(int dir_fd, const char *path)`
  - `fds_inode_and_mount_same` (function, line 1075) `int fds_inode_and_mount_same(int fd1, int fd2)`
  - `resolve_xat_fdroot` (function, line 1104) `int resolve_xat_fdroot(int *fd, const char **path, char **ret_buffer)`
  - `format_proc_fd_path` (function, line 1130) `char* format_proc_fd_path(char buf[static PROC_FD_PATH_MAX], int fd)`
  - `accmode_to_string` (function, line 1137) `const char* accmode_to_string(int flags)`
  - `format_proc_pid_fd_path` (function, line 1150) `char* format_proc_pid_fd_path(char buf[static PROC_PID_FD_PATH_MAX], pid_t pid, int fd)`
  - `proc_fd_enoent_errno` (function, line 1158) `int proc_fd_enoent_errno(void)`
  - `close` (function, line 64) `* via close(), but the fd will be closed anyway. The * only condition we want to check for here is whether * the fd was invalid at all... */ assert_se(close_nointr(fd) != -EBADF);`
  - `write` (function, line 173) `* write()s might unexpectedly fail with EAGAIN. */ RET_GATHER(ret, fd_nonblock(STDIN_FILENO, false));`
  - `O` (function, line 351) `* O(m⋅log(m)) where m is the number of fds to keep open. Given that we assume n ≫ m that's * preferable to us. */ assert(n_except < SIZE_MAX);`
  - `pipe` (function, line 533) `* useful to distinguish the read and write side of a pipe created with pipe(). */ fa = fcntl(a, F_GETFL);`
  - `flags` (function, line 873) `* flags (masked by the specified mask). This is useful for converting O_PATH fds into real fds if * needed, but only then. */ r = fcntl(fd, F_GETFL);`
  - `open` (function, line 914) `* the flag might not have been specified when open() was called originally. */ assert(fd >= 0);`
  - `to` (function, line 963) `* access to (especially via something like O_PATH). * * O_NOFOLLOW: For some reason the kernel will return this flag from fcntl();`
  - `MAX_FD_LOOP_LIMIT` (macro, line 29) `#define MAX_FD_LOOP_LIMIT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/kcmp.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/fd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `safe_close_above_stdio` (function, line 71) `static inline int safe_close_above_stdio(int fd)`
  - `close_fd_ptr` (function, line 78) `static inline void* close_fd_ptr(void *p)`
  - `closep` (function, line 91) `static inline void closep(int *fd)`
  - `close_pairp` (function, line 95) `static inline void close_pairp(int (*p)[2])`
  - `fclosep` (function, line 99) `static inline void fclosep(FILE **f)`
  - `make_null_stdio` (function, line 139) `static inline int make_null_stdio(void)`
  - `fd_verify_safe_flags` (function, line 164) `static inline int fd_verify_safe_flags(int fd)`
  - `path_is_root` (function, line 172) `static inline int path_is_root(const char *path)`
  - `dir_fd_is_root` (function, line 175) `static inline int dir_fd_is_root(int dir_fd)`
  - `dir_fd_is_root_or_cwd` (function, line 178) `static inline int dir_fd_is_root_or_cwd(int dir_fd)`
  - `format_proc_fd_path` (function, line 193) `format_proc_fd_path((char[PROC_FD_PATH_MAX])`
  - `format_proc_pid_fd_path` (function, line 203) `format_proc_pid_fd_path((char[PROC_PID_FD_PATH_MAX])`
  - `close_nointr` (function, line 67) `int close_nointr(int fd);`
  - `safe_close` (function, line 68) `int safe_close(int fd);`
  - `safe_close_pair` (function, line 69) `void safe_close_pair(int p[static 2]);`
  - `close_many` (function, line 83) `void close_many(const int fds[], size_t n_fds);`
  - `close_many_unset` (function, line 84) `void close_many_unset(int fds[], size_t n_fds);`
  - `close_many_and_free` (function, line 85) `void close_many_and_free(int *fds, size_t n_fds);`
  - `fclose_nointr` (function, line 87) `int fclose_nointr(FILE *f);`
  - `safe_fclose` (function, line 88) `FILE* safe_fclose(FILE *f);`
  - `safe_closedir` (function, line 89) `DIR* safe_closedir(DIR *d);`
  - `fd_nonblock` (function, line 112) `int fd_nonblock(int fd, bool nonblock);`
  - `stdio_disable_nonblock` (function, line 113) `int stdio_disable_nonblock(void);`
  - `fd_cloexec` (function, line 115) `int fd_cloexec(int fd, bool cloexec);`
  - `fd_cloexec_many` (function, line 116) `int fd_cloexec_many(const int fds[], size_t n_fds, bool cloexec);`
  - `get_max_fd` (function, line 118) `int get_max_fd(void);`
  - `close_all_fds` (function, line 120) `int close_all_fds(const int except[], size_t n_except);`
  - `close_all_fds_without_malloc` (function, line 121) `int close_all_fds_without_malloc(const int except[], size_t n_except);`
  - `close_all_fds_frugal` (function, line 122) `int close_all_fds_frugal(const int except[], size_t n_except);`
  - `pack_fds` (function, line 124) `int pack_fds(int fds[], size_t n);`
  - `fd_validate` (function, line 126) `int fd_validate(int fd);`
  - `same_fd` (function, line 127) `int same_fd(int a, int b);`
  - `fdname_is_valid` (function, line 129) `bool fdname_is_valid(const char *s);`
  - `fd_get_path` (function, line 131) `int fd_get_path(int fd, char **ret);`
  - `move_fd` (function, line 133) `int move_fd(int from, int to, int cloexec);`
  - `fd_move_above_stdio` (function, line 135) `int fd_move_above_stdio(int fd);`
  - `rearrange_stdio` (function, line 137) `int rearrange_stdio(int original_input_fd, int original_output_fd, int original_error_fd);`
  - `fd_reopen` (function, line 155) `int fd_reopen(int fd, int flags);`
  - `fd_reopen_propagate_append_and_position` (function, line 156) `int fd_reopen_propagate_append_and_position(int fd, int flags);`
  - `fd_reopen_condition` (function, line 157) `int fd_reopen_condition(int fd, int flags, int mask, int *ret_new_fd);`
  - `fd_is_opath` (function, line 159) `int fd_is_opath(int fd);`
  - `fd_vet_accmode` (function, line 160) `int fd_vet_accmode(int fd, int mode);`
  - `fd_is_writable` (function, line 161) `int fd_is_writable(int fd);`
  - `fd_verify_safe_flags_full` (function, line 163) `int fd_verify_safe_flags_full(int fd, int extra_flags);`
  - `read_nr_open` (function, line 168) `unsigned read_nr_open(void);`
  - `fd_get_diskseq` (function, line 169) `int fd_get_diskseq(int fd, uint64_t *ret);`
  - `path_is_root_at` (function, line 171) `int path_is_root_at(int dir_fd, const char *path);`
  - `fds_inode_and_mount_same` (function, line 182) `int fds_inode_and_mount_same(int fd1, int fd2);`
  - `resolve_xat_fdroot` (function, line 184) `int resolve_xat_fdroot(int *fd, const char **path, char **ret_buffer);`
  - `proc_fd_enoent_errno` (function, line 205) `int proc_fd_enoent_errno(void);`
  - `accmode_to_string` (function, line 207) `const char* accmode_to_string(int flags);`
  - `FDNAME_MAX` (macro, line 11) `#define FDNAME_MAX`
  - `FD_TO_PTR` (macro, line 14) `#define FD_TO_PTR(fd)`
  - `PTR_TO_FD` (macro, line 15) `#define PTR_TO_FD(p)`
  - `EBADF_PAIR` (macro, line 18) `#define EBADF_PAIR`
  - `EBADF_TRIPLET` (macro, line 19) `#define EBADF_TRIPLET`
  - `RAW_O_LARGEFILE` (macro, line 30) `#  define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 33) `#    define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 35) `#    define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 37) `#    define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 39) `#    define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 41) `#    define RAW_O_LARGEFILE`
  - `RAW_O_LARGEFILE` (macro, line 43) `#    define RAW_O_LARGEFILE`
  - `O_ACCMODE_STRICT` (macro, line 51) `#define O_ACCMODE_STRICT`
  - `NR_OPEN_DEFAULT` (macro, line 56) `#define NR_OPEN_DEFAULT`
  - `NR_OPEN_MINIMUM` (macro, line 57) `#define NR_OPEN_MINIMUM`
  - `NR_OPEN_MAXIMUM` (macro, line 58) `#define NR_OPEN_MAXIMUM`
  - `XAT_FDROOT` (macro, line 63) `#define XAT_FDROOT`
  - `_cleanup_close_` (macro, line 106) `#define _cleanup_close_`
  - `_cleanup_fclose_` (macro, line 107) `#define _cleanup_fclose_`
  - `_cleanup_pclose_` (macro, line 108) `#define _cleanup_pclose_`
  - `_cleanup_closedir_` (macro, line 109) `#define _cleanup_closedir_`
  - `_cleanup_close_pair_` (macro, line 110) `#define _cleanup_close_pair_`
  - `TAKE_FD` (macro, line 144) `#define TAKE_FD(fd)`
  - `close_and_replace` (macro, line 147) `#define close_and_replace(a, b)`
  - `PROC_FD_PATH_MAX` (macro, line 187) `#define PROC_FD_PATH_MAX`
  - `FORMAT_PROC_FD_PATH` (macro, line 192) `#define FORMAT_PROC_FD_PATH(fd)`
  - `PROC_PID_FD_PATH_MAX` (macro, line 196) `#define PROC_PID_FD_PATH_MAX`
  - `FORMAT_PROC_PID_FD_PATH` (macro, line 202) `#define FORMAT_PROC_PID_FD_PATH(pid, fd)`
  - `ASSERT_FD` (macro, line 210) `#define ASSERT_FD(fd)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-unit-shell.c`, `src/basic/btrfs.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/chattr-util.c`, `src/basic/conf-files.c`, `src/basic/confidential-virt.c`, `src/basic/efivars.c`, `src/basic/env-file.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/inotify-util.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/log.c`, `src/basic/memfd-util.c`, `src/basic/memstream-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/os-util.c`, `src/basic/path-util.c`, `src/basic/pidfd-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/random-util.c`, `src/basic/recurse-dir.c`, `src/basic/rlimit-util.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/sync-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-classification.c`, `src/basic/uid-range.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/battery-check/battery-check.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-status.c`, `src/busctl/busctl.c`, `src/cgtop/cgtop.c`, `src/core/apparmor-setup.c`, `src/core/automount.c`, `src/core/bpf-bind-iface.c`, `src/core/bpf-devices.c`, `src/core/bpf-firewall.c`, `src/core/bpf-restrict-fs.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/bpf-socket-bind.c`, `src/core/cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/dynamic-user.c`, `src/core/efi-random.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/fuzz-execute-serialize.c`, `src/core/fuzz-manager-serialize.c`, `src/core/fuzz-unit-file.c`, `src/core/ima-setup.c`, `src/core/ipe-setup.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/unit-printf.c`, `src/core/unit.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredumpctl.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-bootspec.c`, `src/fuzz/fuzz-catalog.c`, `src/fuzz/fuzz-env-file.c`, `src/fuzz/fuzz-hostname-setup.c`, `src/fuzz/fuzz-json.c`, `src/fuzz/fuzz-udev-database.c`, `src/fuzz/fuzz-varlink.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/growfs.c`, `src/growfs/makefs.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/home/home-util.c`, `src/home/homectl.c`, `src/home/homed-bus.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/home/homed-operation.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-util.c`, `src/import/curl-util.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export.c`, `src/import/import-common.c`, `src/import/import-fs.c`, `src/import/import-generator.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/import/test-qcow2.c`, `src/import/test-tar.c`, `src/integritysetup/integritysetup-generator.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-upload.c`, `src/journal/bsod.c`, `src/journal/cat.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/fuzz-journald-stream.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-misc.c`, `src/journal/journald-audit.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/kernel-install/kernel-install.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/dhcp6-network.c`, `src/libsystemd-network/fuzz-dhcp6-client.c`, `src/libsystemd-network/fuzz-lldp-rx.c`, `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/icmp6-test-util.c`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/lldp-network.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/libsystemd-network/test-ipv4ll.c`, `src/libsystemd-network/test-lldp-rx.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-kernel.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-benchmark.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/device-util.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-catalog.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-mmap-cache.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libudev/libudev-queue.c`, `src/libudev/test-libudev.c`, `src/locale/localectl.c`, `src/locale/localed-util.c`, `src/login/inhibit.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/test-inhibit.c`, `src/login/user-runtime-dir.c`, `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined.c`, `src/machine/operation.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/mstack/mstack-tool.c`, `src/network/fuzz-netdev-parser.c`, `src/network/fuzz-network-parser.c`, `src/network/generator/network-generator-main.c`, `src/network/netdev/tuntap.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-misc.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-serialize.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-varlink-metrics.c`, `src/notify/notify.c`, `src/nspawn/fuzz-nspawn-oci.c`, `src/nspawn/fuzz-nspawn-settings.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-registry.c`, `src/nsresourced/userns-restrict.c`, `src/oom/oomd-manager-bus.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-operation.c`, `src/pstore/pstore.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/reply-password/reply-password.c`, `src/resolve/fuzz-etc-hosts.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-static-records.c`, `src/resolve/test-dns-cache.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/resolve/test-resolved-stream.c`, `src/rfkill/rfkill.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/acl-util.c`, `src/shared/acpi-fpdt.c`, `src/shared/ask-password-api.c`, `src/shared/async.c`, `src/shared/barrier.c`, `src/shared/base-filesystem.c`, `src/shared/binfmt-util.c`, `src/shared/blockdev-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-util.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/chown-recursive.c`, `src/shared/clean-ipc.c`, `src/shared/clock-util.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/conf-parser.h`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/creds-util.h`, `src/shared/daemon-util.c`, `src/shared/data-fd-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dm-util.c`, `src/shared/edit-util.c`, `src/shared/efi-api.c`, `src/shared/elf-util.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/fdisk-util.c`, `src/shared/fdset.c`, `src/shared/find-esp.c`, `src/shared/generator.c`, `src/shared/hibernate-util.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/install-file.c`, `src/shared/install.c`, `src/shared/journal-file-util.c`, `src/shared/journal-importer.c`, `src/shared/journal-util.c`, `src/shared/kernel-config.c`, `src/shared/kernel-config.h`, `src/shared/kernel-image.c`, `src/shared/killall.c`, `src/shared/libaudit-util.c`, `src/shared/local-addresses.c`, `src/shared/locale-setup.c`, `src/shared/loop-util.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/notify-recv.c`, `src/shared/nsresource.c`, `src/shared/numa-util.c`, `src/shared/open-file.c`, `src/shared/openssl-util.c`, `src/shared/pager.c`, `src/shared/pam-util.c`, `src/shared/pcrextend-util.c`, `src/shared/plymouth-util.c`, `src/shared/polkit-agent.c`, `src/shared/pretty-print.c`, `src/shared/ptyfwd.c`, `src/shared/reboot-util.c`, `src/shared/reread-partition-table.c`, `src/shared/rm-rf.c`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/shift-uid.c`, `src/shared/smack-util.c`, `src/shared/socket-forward.c`, `src/shared/socket-label.c`, `src/shared/socket-netlink.c`, `src/shared/switch-root.c`, `src/shared/swtpm-util.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shared/varlink-serialize.c`, `src/shared/vconsole-util.c`, `src/shared/vpick.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`, `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-switch-root.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-blockdev-util.c`, `src/test/test-bpf-devices.c`, `src/test/test-bpf-token.c`, `src/test/test-btrfs-physical-offset.c`, `src/test/test-btrfs.c`, `src/test/test-capability-util.c`, `src/test/test-cgroup-util.c`, `src/test/test-chase-manual.c`, `src/test/test-chase.c`, `src/test/test-clock.c`, `src/test/test-compress.c`, `src/test/test-conf-files.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-coredump-util.c`, `src/test/test-daemon.c`, `src/test/test-data-fd-util.c`, `src/test/test-display-quota.c`, `src/test/test-env-file.c`, `src/test/test-exec-util.c`, `src/test/test-execute.c`, `src/test/test-execve.c`, `src/test/test-fd-util.c`, `src/test/test-fdset.c`, `src/test/test-fiemap.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-hostname-setup.c`, `src/test/test-id128.c`, `src/test/test-io-util.c`, `src/test/test-json.c`, `src/test/test-label.c`, `src/test/test-libmount.c`, `src/test/test-lock-util.c`, `src/test/test-loop-block.c`, `src/test/test-memfd-util.c`, `src/test/test-mempress.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace-util.c`, `src/test/test-namespace.c`, `src/test/test-notify-recv.c`, `src/test/test-nsresource.c`, `src/test/test-path-util.c`, `src/test/test-path.c`, `src/test/test-pidref.c`, `src/test/test-process-util.c`, `src/test/test-psi-util.c`, `src/test/test-recurse-dir.c`, `src/test/test-reread-partition-table-manual.c`, `src/test/test-reread-partition-table.c`, `src/test/test-seccomp.c`, `src/test/test-selinux.c`, `src/test/test-serialize.c`, `src/test/test-sigbus.c`, `src/test/test-socket-netlink.c`, `src/test/test-socket-util.c`, `src/test/test-stat-util.c`, `src/test/test-stdio.c`, `src/test/test-terminal-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-classification.c`, `src/test/test-uid-range.c`, `src/test/test-unit-name.c`, `src/test/test-varlink-idl.c`, `src/test/test-varlink.c`, `src/test/test-vpick.c`, `src/test/test-xattr-util.c`, `src/timedate/hwclock-util.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd.c`, `src/timesync/wait-sync.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/ata_id/ata_id.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/fido_id/fido_id.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/mtd_probe/mtd_probe.c`, `src/udev/net/fuzz-link-parser.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-net_driver.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-config.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-varlink.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevd.c`, `src/udev/v4l_id/v4l_id.c`, `src/update-done/update-done.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/fuzz-xdg-desktop.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/fileio.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `EndOfLineMarker` (enum, line 1439)
  - `take_fdopen_unlocked` (function, line 64) `int take_fdopen_unlocked(int *fd, const char *options, FILE **ret)`
  - `take_fdopen` (function, line 78) `FILE* take_fdopen(int *fd, const char *options)`
  - `take_fdopendir` (function, line 90) `DIR* take_fdopendir(int *dfd)`
  - `open_memstream_unlocked` (function, line 102) `FILE* open_memstream_unlocked(char **ptr, size_t *sizeloc)`
  - `fmemopen_unlocked` (function, line 112) `FILE* fmemopen_unlocked(void *buf, size_t size, const char *mode)`
  - `write_string_stream_full` (function, line 122) `int write_string_stream_full(
                FILE *f,
                const char *line,
        ...`
  - `write_string_file_flags_to_mode` (function, line 204) `static mode_t write_string_file_flags_to_mode(WriteStringFileFlags flags)`
  - `write_string_file_atomic_at` (function, line 217) `static int write_string_file_atomic_at(
                int dir_fd,
                const char *f...`
  - `write_string_file_full` (function, line 279) `int write_string_file_full(
                int dir_fd,
                const char *fn,
         ...`
  - `write_string_filef` (function, line 384) `int write_string_filef(
                const char *fn,
                WriteStringFileFlags flag...`
  - `write_base64_file_at` (function, line 403) `int write_base64_file_at(
                int dir_fd,
                const char *fn,
           ...`
  - `read_one_line_file_at` (function, line 419) `int read_one_line_file_at(int dir_fd, const char *filename, char **ret)`
  - `verify_file_at` (function, line 434) `int verify_file_at(int dir_fd, const char *fn, const char *blob, bool accept_extra_nl)`
  - `read_virtual_file_at` (function, line 471) `int read_virtual_file_at(
                int dir_fd,
                const char *filename,
     ...`
  - `read_full_stream_full` (function, line 634) `int read_full_stream_full(
                FILE *f,
                const char *filename,
       ...`
  - `read_full_file_full` (function, line 826) `int read_full_file_full(
                int dir_fd,
                const char *filename,
      ...`
  - `script_get_shebang_interpreter` (function, line 853) `int script_get_shebang_interpreter(const char *path, char **ret)`
  - `get_proc_field` (function, line 898) `int get_proc_field(const char *path, const char *key, char **ret)`
  - `xopendirat` (function, line 940) `DIR* xopendirat(int dir_fd, const char *path, int flags)`
  - `fopen_mode_to_flags` (function, line 962) `int fopen_mode_to_flags(const char *mode)`
  - `xfopenat_regular` (function, line 1008) `static int xfopenat_regular(int dir_fd, const char *path, const char *mode, int open_flags, FILE ...`
  - `xfopenat_unix_socket` (function, line 1049) `static int xfopenat_unix_socket(int dir_fd, const char *path, const char *bind_name, FILE **ret)`
  - `xfopenat_full` (function, line 1090) `int xfopenat_full(
                int dir_fd,
                const char *path,
                ...`
  - `fdopen_independent` (function, line 1123) `int fdopen_independent(int fd, const char *mode, FILE **ret)`
  - `search_and_open_internal` (function, line 1153) `static int search_and_open_internal(
                const char *path,
                int mode, ...`
  - `STRV_FOREACH` (function, line 1193) `STRV_FOREACH(i, search)`
  - `search_and_open` (function, line 1222) `int search_and_open(
                const char *path,
                int mode,
                ...`
  - `search_and_fopen_internal` (function, line 1241) `static int search_and_fopen_internal(
                const char *path,
                const cha...`
  - `search_and_fopen` (function, line 1280) `int search_and_fopen(
                const char *path,
                const char *mode,
       ...`
  - `search_and_fopen_nulstr` (function, line 1300) `int search_and_fopen_nulstr(
                const char *path,
                const char *mode,
...`
  - `fflush_and_check` (function, line 1320) `int fflush_and_check(FILE *f)`
  - `fflush_sync_and_check` (function, line 1332) `int fflush_sync_and_check(FILE *f)`
  - `write_timestamp_file_atomic` (function, line 1354) `int write_timestamp_file_atomic(const char *fn, usec_t n)`
  - `read_timestamp_file` (function, line 1368) `int read_timestamp_file(const char *fn, usec_t *ret)`
  - `fputs_with_separator` (function, line 1388) `int fputs_with_separator(FILE *f, const char *s, const char *separator, bool *space)`
  - `fputs_with_newline` (function, line 1415) `int fputs_with_newline(FILE *f, const char *s)`
  - `categorize_eol` (function, line 1446) `static EndOfLineMarker categorize_eol(char c, ReadLineFlags flags)`
  - `read_line_full` (function, line 1463) `int read_line_full(FILE *f, size_t limit, ReadLineFlags flags, char **ret)`
  - `files` (function, line 1486) `*
         * Returns the number of bytes read from the files (i.e. including delimiters — this he...`
  - `isatty` (function, line 1545) `* avoid isatty() check if not necessary. */

                                if ((flags & (READ_L...`
  - `read_stripped_line` (function, line 1586) `int read_stripped_line(FILE *f, size_t limit, char **ret)`
  - `safe_fgetc` (function, line 1610) `int safe_fgetc(FILE *f, char *ret)`
  - `warn_file_is_world_accessible` (function, line 1637) `int warn_file_is_world_accessible(const char *filename, struct stat *st, const char *unit, unsign...`
  - `write_data_file_atomic_at` (function, line 1662) `int write_data_file_atomic_at(
                int dir_fd,
                const char *path,
    ...`
  - `fread` (function, line 488) `* fread(3) is prohibited in this case as it always performs a second call to read(2) looking for * EOF. See issue #13585. * * max_size specifies a limit on the bytes read. If max_size is SIZE_MAX, the`
  - `delimiter` (function, line 903) `* and should not include whitespace or the delimiter (':'). * Whitespaces after the ':' will be skipped. Only the first element is returned * (i.e. for /proc/meminfo line "MemTotal: 1024 kB" -> return`
  - `to` (function, line 1528) `* cast this to (unsigned char) here as ungetc() expects a positive 'int', and if we * are on an architecture where 'char' equals 'signed char' we need to ensure we don't * pass a negative value here. `
  - `READ_FULL_BYTES_MAX` (macro, line 36) `#define READ_FULL_BYTES_MAX`
  - `READ_FULL_FILE_ENCODED_STRING_AMPLIFICATION_BOUNDARY` (macro, line 38) `#define READ_FULL_FILE_ENCODED_STRING_AMPLIFICATION_BOUNDARY`
  - `READ_VIRTUAL_BYTES_MAX` (macro, line 49) `#define READ_VIRTUAL_BYTES_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/label.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sync-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`

## src/basic/fileio.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XfopenFlags` (enum, line 98)
  - `ReadLineFlags` (enum, line 139)
  - `WriteDataFileFlags` (enum, line 167)
  - `write_string_stream` (function, line 44) `static inline int write_string_stream(FILE *f, const char *line, WriteStringFileFlags flags)`
  - `write_string_file_at` (function, line 49) `static inline int write_string_file_at(int dir_fd, const char *fn, const char *line, WriteStringF...`
  - `write_string_file_fd` (function, line 52) `static inline int write_string_file_fd(int dir_fd, const char *line, WriteStringFileFlags flags)`
  - `write_string_file` (function, line 55) `static inline int write_string_file(const char *fn, const char *line, WriteStringFileFlags flags)`
  - `read_one_line_file` (function, line 63) `static inline int read_one_line_file(const char *filename, char **ret)`
  - `read_full_file_at` (function, line 67) `static inline int read_full_file_at(int dir_fd, const char *filename, char **ret_contents, size_t...`
  - `read_full_file` (function, line 70) `static inline int read_full_file(const char *filename, char **ret_contents, size_t *ret_size)`
  - `read_virtual_file_fd` (function, line 75) `static inline int read_virtual_file_fd(int fd, size_t max_size, char **ret_contents, size_t *ret_...`
  - `read_virtual_file` (function, line 78) `static inline int read_virtual_file(const char *filename, size_t max_size, char **ret_contents, s...`
  - `read_full_virtual_file` (function, line 81) `static inline int read_full_virtual_file(const char *filename, char **ret_contents, size_t *ret_s...`
  - `read_full_stream` (function, line 86) `static inline int read_full_stream(FILE *f, char **ret_contents, size_t *ret_size)`
  - `xfopenat` (function, line 111) `static inline int xfopenat(int dir_fd, const char *path, const char *mode, int open_flags, FILE *...`
  - `fopen_unlocked_at` (function, line 114) `static inline int fopen_unlocked_at(int dir_fd, const char *path, const char *mode, int open_flag...`
  - `fopen_unlocked` (function, line 117) `static inline int fopen_unlocked(const char *path, const char *mode, FILE **ret)`
  - `search_and_access` (function, line 124) `static inline int search_and_access(const char *path, int mode, const char *root, char**search, c...`
  - `read_line` (function, line 146) `static inline int read_line(FILE *f, size_t limit, char **ret)`
  - `read_nul_string` (function, line 149) `static inline int read_nul_string(FILE *f, size_t limit, char **ret)`
  - `file_offset_beyond_memory_size` (function, line 155) `static inline bool file_offset_beyond_memory_size(off_t x)`
  - `fdopen_unlocked` (function, line 36) `int fdopen_unlocked(int fd, const char *options, FILE **ret);`
  - `take_fdopen_unlocked` (function, line 37) `int take_fdopen_unlocked(int *fd, const char *options, FILE **ret);`
  - `take_fdopen` (function, line 38) `FILE* take_fdopen(int *fd, const char *options);`
  - `take_fdopendir` (function, line 39) `DIR* take_fdopendir(int *dfd);`
  - `open_memstream_unlocked` (function, line 40) `FILE* open_memstream_unlocked(char **ptr, size_t *sizeloc);`
  - `fmemopen_unlocked` (function, line 41) `FILE* fmemopen_unlocked(void *buf, size_t size, const char *mode);`
  - `write_string_stream_full` (function, line 43) `int write_string_stream_full(FILE *f, const char *line, WriteStringFileFlags flags, const struct timespec *ts);`
  - `write_string_file_full` (function, line 48) `int write_string_file_full(int dir_fd, const char *fn, const char *line, WriteStringFileFlags flags, const struct timespec *ts, const char *label_fn);`
  - `write_string_filef` (function, line 58) `int write_string_filef(const char *fn, WriteStringFileFlags flags, const char *format, ...) _printf_(3, 4);`
  - `write_base64_file_at` (function, line 60) `int write_base64_file_at(int dir_fd, const char *fn, const struct iovec *data, WriteStringFileFlags flags);`
  - `read_one_line_file_at` (function, line 62) `int read_one_line_file_at(int dir_fd, const char *filename, char **ret);`
  - `read_full_file_full` (function, line 66) `int read_full_file_full(int dir_fd, const char *filename, uint64_t offset, size_t size, ReadFullFileFlags flags, const char *bind_name, char **ret_contents, size_t *ret_size);`
  - `read_virtual_file_at` (function, line 74) `int read_virtual_file_at(int dir_fd, const char *filename, size_t max_size, char **ret_contents, size_t *ret_size);`
  - `read_full_stream_full` (function, line 85) `int read_full_stream_full(FILE *f, const char *filename, uint64_t offset, size_t size, ReadFullFileFlags flags, char **ret_contents, size_t *ret_size);`
  - `verify_file_at` (function, line 90) `int verify_file_at(int dir_fd, const char *fn, const char *blob, bool accept_extra_nl);`
  - `script_get_shebang_interpreter` (function, line 92) `int script_get_shebang_interpreter(const char *path, char **ret);`
  - `get_proc_field` (function, line 94) `int get_proc_field(const char *path, const char *key, char **ret);`
  - `xopendirat` (function, line 96) `DIR* xopendirat(int dir_fd, const char *path, int flags);`
  - `xfopenat_full` (function, line 103) `int xfopenat_full( int dir_fd, const char *path, const char *mode, int open_flags, XfopenFlags flags, const char *bind_name, FILE **ret);`
  - `fdopen_independent` (function, line 121) `int fdopen_independent(int fd, const char *mode, FILE **ret);`
  - `search_and_open` (function, line 123) `int search_and_open(const char *path, int mode, const char *root, char **search, int *ret_fd, char **ret_path);`
  - `search_and_fopen` (function, line 127) `int search_and_fopen(const char *path, const char *mode, const char *root, const char **search, FILE **ret_file, char **ret_path);`
  - `search_and_fopen_nulstr` (function, line 128) `int search_and_fopen_nulstr(const char *path, const char *mode, const char *root, const char *search, FILE **ret_file, char **ret_path);`
  - `fflush_and_check` (function, line 130) `int fflush_and_check(FILE *f);`
  - `fflush_sync_and_check` (function, line 131) `int fflush_sync_and_check(FILE *f);`
  - `write_timestamp_file_atomic` (function, line 133) `int write_timestamp_file_atomic(const char *fn, usec_t n);`
  - `read_timestamp_file` (function, line 134) `int read_timestamp_file(const char *fn, usec_t *ret);`
  - `fputs_with_separator` (function, line 136) `int fputs_with_separator(FILE *f, const char *s, const char *separator, bool *space);`
  - `fputs_with_newline` (function, line 137) `int fputs_with_newline(FILE *f, const char *s);`
  - `read_line_full` (function, line 145) `int read_line_full(FILE *f, size_t limit, ReadLineFlags flags, char **ret);`
  - `read_stripped_line` (function, line 153) `int read_stripped_line(FILE *f, size_t limit, char **ret);`
  - `safe_fgetc` (function, line 161) `int safe_fgetc(FILE *f, char *ret);`
  - `warn_file_is_world_accessible` (function, line 163) `int warn_file_is_world_accessible(const char *filename, struct stat *st, const char *unit, unsigned line);`
  - `fopen_mode_to_flags` (function, line 165) `int fopen_mode_to_flags(const char *mode);`
  - `write_data_file_atomic_at` (function, line 171) `int write_data_file_atomic_at(int dir_fd, const char *path, const struct iovec *iovec, WriteDataFileFlags flags);`
  - `LONG_LINE_MAX` (macro, line 6) `#define LONG_LINE_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-srk.c`, `src/analyze/analyze-syscall-filter.c`, `src/backlight/backlight.c`, `src/basic/audit-util.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/compress.c`, `src/basic/conf-files.c`, `src/basic/confidential-virt.c`, `src/basic/env-file.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/locale-util.c`, `src/basic/memstream-util.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/ordered-set.c`, `src/basic/pidfd-util.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/process-util.h`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/random-util.c`, `src/basic/rlimit-util.c`, `src/basic/strv.c`, `src/basic/sysctl-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-classification.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/binfmt/binfmt.c`, `src/boot/test-bcd.c`, `src/boot/test-efi-string.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-util.c`, `src/busctl/busctl.c`, `src/cgtop/cgtop.c`, `src/core/apparmor-setup.c`, `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/ima-setup.c`, `src/core/import-creds.c`, `src/core/ipe-setup.c`, `src/core/kmod-setup.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/service.c`, `src/core/smack-setup.c`, `src/core/taint.c`, `src/core/unit-printf.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-main.c`, `src/fuzz/fuzz.h`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/hostname/hostnamed.c`, `src/import/import-generator.c`, `src/import/oci-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.c`, `src/journal/bsod.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-show.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/kernel-install/kernel-install.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-send.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-path/sd-path.c`, `src/locale/localectl.c`, `src/locale/localed-util.c`, `src/login/logind-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/network/netdev/macsec.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-serialize.c`, `src/network/networkd-state-file.c`, `src/network/tc/tc-util.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-registry.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/portable/portabled-image-bus.c`, `src/pstore/pstore.c`, `src/repart/repart.c`, `src/reply-password/reply-password.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-static-records.c`, `src/resolve/test-dns-cache.c`, `src/resolve/test-dns-packet.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/rfkill/rfkill.c`, `src/run-generator/run-generator.c`, `src/sbsign/sbsign.c`, `src/shared/acpi-fpdt.c`, `src/shared/apparmor-util.c`, `src/shared/ask-password-api.c`, `src/shared/binfmt-util.c`, `src/shared/blockdev-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/cgroup-setup.c`, `src/shared/clean-ipc.c`, `src/shared/clock-util.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/dissect-image.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-api.c`, `src/shared/elf-util.c`, `src/shared/exec-util.c`, `src/shared/fido2-util.c`, `src/shared/format-table.c`, `src/shared/generator.c`, `src/shared/hibernate-util.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/install.c`, `src/shared/loop-util.c`, `src/shared/lsm-util.c`, `src/shared/machine-credential.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/numa-util.c`, `src/shared/openssl-util.c`, `src/shared/pager.c`, `src/shared/pretty-print.c`, `src/shared/pretty-print.h`, `src/shared/reboot-util.c`, `src/shared/serialize.c`, `src/shared/shift-uid.c`, `src/shared/sleep-config.c`, `src/shared/smack-util.c`, `src/shared/smbios11.c`, `src/shared/swtpm-util.c`, `src/shared/tpm2-util.c`, `src/shared/userdb-dropin.c`, `src/shared/vconsole-util.c`, `src/shared/watchdog.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/ssh-generator/ssh-generator.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/test-bootspec.c`, `src/test/test-btrfs.c`, `src/test/test-capability-util.c`, `src/test/test-clock.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-coredump-util.c`, `src/test/test-creds.c`, `src/test/test-env-file.c`, `src/test/test-exec-util.c`, `src/test/test-execute.c`, `src/test/test-fileio.c`, `src/test/test-hostname-setup.c`, `src/test/test-install-file.c`, `src/test/test-install-root.c`, `src/test/test-json.c`, `src/test/test-load-fragment.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-namespace.c`, `src/test/test-os-util.c`, `src/test/test-psi-util.c`, `src/test/test-seccomp.c`, `src/test/test-serialize.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-classification.c`, `src/test/test-uid-range.c`, `src/test/test-unit-file.c`, `src/test/test-vpick.c`, `src/timedate/timedated.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-clear.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/dmi_memory_id/dmi_memory_id.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-config.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-info.c`, `src/update-done/update-done.c`, `src/userdb/userdbctl.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/filesystem-sets.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `generate_gperf` (function, line 252) `def generate_gperf()`
  - `generate_fs_type_to_string` (function, line 282) `def generate_fs_type_to_string()`
  - `generate_fs_in_group` (function, line 307) `def generate_fs_in_group()`
  - `generate_filesystem_sets` (function, line 323) `def generate_filesystem_sets()`
  - `magic_defines` (function, line 339) `def magic_defines()`
  - `check` (function, line 357) `def check()`

## src/basic/filesystems.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fs_type_from_string` (function, line 7) `int fs_type_from_string(const char *name, const statfs_f_type_t **ret)`
  - `filesystem_set_find` (function, line 21) `const FilesystemSet* filesystem_set_find(const char *name)`
- Depends on: `src/basic/stat-util.h`, `src/basic/string-util.h`

## src/basic/filesystems.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `FilesystemSet` (struct, line 26)
  - `FilesystemGroups` (enum, line 9)
  - `filesystem_set_find` (function, line 34) `const FilesystemSet *filesystem_set_find(const char *name);`
  - `fs_type_to_string` (function, line 36) `const char* fs_type_to_string(statfs_f_type_t magic);`
  - `fs_type_from_string` (function, line 37) `int fs_type_from_string(const char *name, const statfs_f_type_t **ret);`
  - `fs_in_group` (function, line 38) `bool fs_in_group(const struct statfs *s, enum FilesystemGroups fs_group);`
  - `filesystems_gperf_lookup` (function, line 41) `const struct FilesystemMagic* filesystems_gperf_lookup(const char *str, GPERF_LEN_TYPE length);`
  - `filesystem_sets` (variable, line 32) `extern const FilesystemSet filesystem_sets[];`
  - `FILESYSTEM_MAGIC_MAX` (macro, line 7) `#define FILESYSTEM_MAGIC_MAX`
- Depends on: `src/basic/basic-forward.h`, `src/basic/stat-util.h`
- Imported by: `src/analyze/analyze-filesystems.c`, `src/basic/mountpoint-util.c`, `src/basic/stat-util.c`, `src/core/bpf-restrict-fs.c`, `src/home/homed-home.c`, `src/home/homework-luks.c`, `src/home/homework.c`

## src/basic/format-ifname.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `format_ifname_full` (function, line 9) `int format_ifname_full(int ifindex, FormatIfnameFlag flag, char buf[static IF_NAMESIZE])`
  - `format_ifname_full_alloc` (function, line 27) `int format_ifname_full_alloc(int ifindex, FormatIfnameFlag flag, char **ret)`
- Depends on: `src/basic/format-ifname.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`

## src/basic/format-ifname.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `format_ifname` (function, line 14) `static inline int format_ifname(int ifindex, char buf[static IF_NAMESIZE])`
  - `format_ifname_alloc` (function, line 17) `static inline int format_ifname_alloc(int ifindex, char **ret)`
  - `_format_ifname_full` (function, line 21) `static inline char* _format_ifname_full(int ifindex, FormatIfnameFlag flag, char buf[static IF_NA...`
  - `format_ifname_full` (function, line 11) `int format_ifname_full(int ifindex, FormatIfnameFlag flag, char buf[static IF_NAMESIZE]);`
  - `format_ifname_full_alloc` (function, line 12) `int format_ifname_full_alloc(int ifindex, FormatIfnameFlag flag, char **ret);`
  - `FORMAT_IFNAME_FULL` (macro, line 26) `#define FORMAT_IFNAME_FULL(index, flag)`
  - `FORMAT_IFNAME` (macro, line 27) `#define FORMAT_IFNAME(index)`
- Depends on: `src/include/override/net/if.h`
- Imported by: `src/basic/format-ifname.c`, `src/basic/socket-util.c`, `src/libsystemd-network/network-common.c`, `src/machine/machinectl.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-misc.c`, `src/network/networkd-link.c`, `src/network/wait-online/wait-online-link.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-cache.c`, `src/shared/format-table.c`, `src/test/test-nss-hosts.c`

## src/basic/format-util.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `suffix_table` (struct, line 6)
  - `format_bytes_full` (function, line 5) `char* format_bytes_full(char *buf, size_t l, uint64_t t, FormatBytesFlag flag)`
- Depends on: `src/basic/format-util.h`

## src/basic/format-util.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `snprintf_ok` (function, line 22) `snprintf_ok((char[DECIMAL_STR_MAX(uid_t)])`
  - `snprintf_ok` (function, line 24) `snprintf_ok((char[DECIMAL_STR_MAX(gid_t)])`
  - `format_bytes` (function, line 84) `_warn_unused_result_
static inline char* format_bytes(char *buf, size_t l, uint64_t t)`
  - `PID_PRI` (macro, line 9) `#define PID_PRI`
  - `PID_FMT` (macro, line 10) `#define PID_FMT`
  - `UID_FMT` (macro, line 13) `#define UID_FMT`
  - `GID_FMT` (macro, line 16) `#define GID_FMT`
  - `FORMAT_UID` (macro, line 21) `#define FORMAT_UID(uid)`
  - `FORMAT_GID` (macro, line 23) `#define FORMAT_GID(gid)`
  - `PRI_TIME` (macro, line 27) `#  define PRI_TIME`
  - `PRI_TIME` (macro, line 29) `#  define PRI_TIME`
  - `PRI_TIMEX` (macro, line 35) `#  define PRI_TIMEX`
  - `PRI_TIMEX` (macro, line 37) `#  define PRI_TIMEX`
  - `RLIM_FMT` (macro, line 44) `#    define RLIM_FMT`
  - `RLIM_FMT` (macro, line 46) `#    define RLIM_FMT`
  - `RLIM_FMT` (macro, line 53) `#  define RLIM_FMT`
  - `DEV_FMT` (macro, line 57) `#  define DEV_FMT`
  - `DEV_FMT` (macro, line 59) `#  define DEV_FMT`
  - `INO_FMT` (macro, line 65) `#  define INO_FMT`
  - `INO_FMT` (macro, line 67) `#  define INO_FMT`
  - `FORMAT_BYTES_MAX` (macro, line 79) `#define FORMAT_BYTES_MAX`
  - `FORMAT_BYTES` (macro, line 91) `#define FORMAT_BYTES(t)`
  - `FORMAT_BYTES_FULL` (macro, line 92) `#define FORMAT_BYTES_FULL(t, flags)`
  - `FORMAT_BYTES_WITH_POINT` (macro, line 93) `#define FORMAT_BYTES_WITH_POINT(t)`
  - `FORMAT_BYTES_CGROUP_PROTECTION` (macro, line 95) `#define FORMAT_BYTES_CGROUP_PROTECTION(t)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/cgroup-util.h`, `src/basic/stdio-util.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/env-util.c`, `src/basic/fd-util.c`, `src/basic/format-util.c`, `src/basic/log.c`, `src/basic/mempool.c`, `src/basic/mkdir.c`, `src/basic/pidref.c`, `src/basic/process-util.h`, `src/basic/rlimit-util.c`, `src/basic/socket-util.c`, `src/basic/uid-range.c`, `src/basic/user-util.c`, `src/core/automount.c`, `src/core/crash-handler.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/dynamic-user.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/selinux-access.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-unit.c`, `src/coredump/coredump-backtrace.c`, `src/coredump/coredump-config.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/dissect/dissect.c`, `src/growfs/growfs.c`, `src/home/homectl.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-job.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.c`, `src/journal/cat.c`, `src/journal/journalctl-misc.c`, `src/journal/journald-console.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`, `src/journal/journald.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-brightness.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/machine/machined-varlink.c`, `src/machine/operation.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-sysctl.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/portable/portabled-operation.c`, `src/remount-fs/remount-fs.c`, `src/repart/repart.c`, `src/resolve/resolved-bus.c`, `src/run/run.c`, `src/shared/ask-password-api.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-util.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/clean-ipc.c`, `src/shared/common-signal.c`, `src/shared/creds-util.c`, `src/shared/dissect-image.c`, `src/shared/elf-util.c`, `src/shared/format-table.c`, `src/shared/killall.c`, `src/shared/logs-show.c`, `src/shared/machine-bind-user.c`, `src/shared/mount-util.c`, `src/shared/nsresource.c`, `src/shared/osc-context.c`, `src/shared/pam-util.c`, `src/shared/serialize.c`, `src/shared/specifier.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/socket-activate/socket-activate.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-audit-util.c`, `src/test/test-btrfs.c`, `src/test/test-cgroup-util.c`, `src/test/test-coredump-util.c`, `src/test/test-creds.c`, `src/test/test-display-quota.c`, `src/test/test-format-util.c`, `src/test/test-json.c`, `src/test/test-limits-util.c`, `src/test/test-load-fragment.c`, `src/test/test-log.c`, `src/test/test-mempress.c`, `src/test/test-nss-users.c`, `src/test/test-pidref.c`, `src/test/test-procfs-util.c`, `src/test/test-progress-bar.c`, `src/test/test-raw-clone.c`, `src/test/test-specifier.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-classification.c`, `src/test/test-unit-name.c`, `src/test/test-user-util.c`, `src/test/test-utmp.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd.c`, `src/tmpfiles/test-offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-dump.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-monitor.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/varlinkctl/varlinkctl.c`, `src/vmspawn/vmspawn.c`

## src/basic/fs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rmdir_parents` (function, line 31) `int rmdir_parents(const char *path, const char *stop)`
  - `rename_noreplace` (function, line 67) `int rename_noreplace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath)`
  - `readlinkat_malloc` (function, line 112) `int readlinkat_malloc(int fd, const char *p, char **ret)`
  - `readlink_value` (function, line 151) `int readlink_value(const char *p, char **ret)`
  - `readlink_and_make_absolute` (function, line 172) `int readlink_and_make_absolute(const char *p, char **ret)`
  - `chmod_and_chown_at` (function, line 186) `int chmod_and_chown_at(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_and_chown_with_fallback` (function, line 209) `int fchmod_and_chown_with_fallback(int fd, const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_umask` (function, line 279) `int fchmod_umask(int fd, mode_t m)`
  - `fchmod_opath` (function, line 285) `int fchmod_opath(int fd, mode_t m)`
  - `futimens_opath` (function, line 319) `int futimens_opath(int fd, const struct timespec ts[2])`
  - `stat_warn_permissions` (function, line 327) `int stat_warn_permissions(const char *path, const struct stat *st)`
  - `fd_warn_permissions` (function, line 347) `int fd_warn_permissions(const char *path, int fd)`
  - `access_nofollow` (function, line 359) `int access_nofollow(const char *path, int mode)`
  - `access_fd` (function, line 363) `int access_fd(int fd, int mode)`
  - `touch_fd` (function, line 376) `int touch_fd(int fd, usec_t stamp)`
  - `touch_file` (function, line 388) `int touch_file(const char *path, bool parents, usec_t stamp, uid_t uid, gid_t gid, mode_t mode)`
  - `touch` (function, line 425) `int touch(const char *path)`
  - `symlinkat_idempotent` (function, line 429) `int symlinkat_idempotent(const char *target, int atfd, const char *linkpath, bool make_relative)`
  - `symlinkat_atomic_full` (function, line 463) `int symlinkat_atomic_full(const char *target, int atfd, const char *linkpath, SymlinkFlags flags)`
  - `mknodat_atomic` (function, line 507) `int mknodat_atomic(int atfd, const char *path, mode_t mode, dev_t dev)`
  - `mkfifoat_atomic` (function, line 529) `int mkfifoat_atomic(int dir_fd, const char *path, mode_t mode)`
  - `get_files_in_directory` (function, line 552) `int get_files_in_directory(const char *path, char ***ret_list)`
  - `FOREACH_DIRENT_ALL` (function, line 567) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `getenv_tmp_dir` (function, line 591) `static int getenv_tmp_dir(const char **ret_path)`
  - `FOREACH_STRING` (function, line 598) `FOREACH_STRING(n, "TMPDIR", "TEMP", "TMP")`
  - `tmp_dir_internal` (function, line 637) `static int tmp_dir_internal(const char *def, const char **ret)`
  - `var_tmp_dir` (function, line 660) `int var_tmp_dir(const char **ret)`
  - `tmp_dir` (function, line 671) `int tmp_dir(const char **ret)`
  - `unlink_or_warn` (function, line 680) `int unlink_or_warn(const char *filename)`
  - `rmdir_and_free` (function, line 693) `char *rmdir_and_free(char *p)`
  - `unlink_and_free` (function, line 703) `char* unlink_and_free(char *p)`
  - `unlinkat_deallocate` (function, line 713) `int unlinkat_deallocate(int fd, const char *name, UnlinkDeallocateFlags flags)`
  - `jobs` (function, line 725) `* jobs ("vacuuming"), where we want to make sure the data is really gone and the disk space relea...`
  - `open_parent_at` (function, line 824) `int open_parent_at(int dir_fd, const char *path, int flags, mode_t mode)`
  - `conservative_renameat` (function, line 852) `int conservative_renameat(
                int olddirfd, const char *oldpath,
                int...`
  - `posix_fallocate_loop` (function, line 942) `int posix_fallocate_loop(int fd, uint64_t offset, uint64_t size)`
  - `parse_cifs_service` (function, line 962) `int parse_cifs_service(
                const char *s,
                char **ret_host,
         ...`
  - `open_mkdir_at_full` (function, line 1037) `int open_mkdir_at_full(int dirfd, const char *path, int flags, XOpenFlags xopen_flags, mode_t mode)`
  - `openat_report_new` (function, line 1082) `int openat_report_new(int dirfd, const char *pathname, int flags, mode_t mode, bool *ret_newly_cr...`
  - `openat` (function, line 1087) `* shortcut to openat() otherwise.
         *
         * Note that this routine is a bit more stri...`
  - `xopenat_full` (function, line 1133) `int xopenat_full(int dir_fd, const char *path, int open_flags, XOpenFlags xopen_flags, mode_t mode)`
  - `xopenat_lock_full` (function, line 1303) `int xopenat_lock_full(
                int dir_fd,
                const char *path,
            ...`
  - `link_fd` (function, line 1349) `int link_fd(int fd, int newdirfd, const char *newpath)`
  - `linkat_replace` (function, line 1371) `int linkat_replace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath)`
  - `fchmodat2` (function, line 292) `* the kernel has fchmodat2(2), since v2.39 glibc will call into it directly. If the kernel * doesn't, or glibc is older than v2.39, glibc's internal fallback will return EINVAL if * AT_EMPTY_PATH is p`
  - `fchown` (function, line 419) `* something fchown(), fchmod(), futimensat() don't allow. */ ret = fchmod_and_chown(fd, mode, uid, gid);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/btrfs.h`, `src/basic/chattr-util.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hostname-util.h`, `src/basic/label.h`, `src/basic/lock-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/ratelimit.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`

## src/basic/fs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SymlinkFlags` (enum, line 56)
  - `UnlinkDeallocateFlags` (enum, line 90)
  - `XOpenFlags` (enum, line 111)
  - `PTR_TO_MODE` (function, line 9) `static inline mode_t PTR_TO_MODE(void *p)`
  - `MODE_TO_PTR` (function, line 12) `static inline void* MODE_TO_PTR(mode_t m)`
  - `readlink_malloc` (function, line 21) `static inline int readlink_malloc(const char *p, char **ret)`
  - `chmod_and_chown` (function, line 28) `static inline int chmod_and_chown(const char *path, mode_t mode, uid_t uid, gid_t gid)`
  - `fchmod_and_chown` (function, line 32) `static inline int fchmod_and_chown(int fd, mode_t mode, uid_t uid, gid_t gid)`
  - `symlink_idempotent` (function, line 52) `static inline int symlink_idempotent(const char *target, const char *linkpath, bool make_relative)`
  - `symlink_atomic` (function, line 62) `static inline int symlink_atomic(const char *target, const char *linkpath)`
  - `mknod_atomic` (function, line 67) `static inline int mknod_atomic(const char *path, mode_t mode, dev_t dev)`
  - `mkfifo_atomic` (function, line 72) `static inline int mkfifo_atomic(const char *path, mode_t mode)`
  - `open_parent` (function, line 98) `static inline int open_parent(const char *path, int flags, mode_t mode)`
  - `conservative_rename` (function, line 103) `static inline int conservative_rename(const char *oldpath, const char *newpath)`
  - `open_mkdir_at` (function, line 119) `static inline int open_mkdir_at(int dirfd, const char *path, int flags, mode_t mode)`
  - `open_mkdir` (function, line 122) `static inline int open_mkdir(const char *path, int flags, mode_t mode)`
  - `xopenat` (function, line 129) `static inline int xopenat(int dir_fd, const char *path, int open_flags)`
  - `xopenat_lock` (function, line 134) `static inline int xopenat_lock(int dir_fd, const char *path, int open_flags, LockType locktype, i...`
  - `at_flags_normalize_nofollow` (function, line 142) `static inline int at_flags_normalize_nofollow(int flags)`
  - `at_flags_normalize_follow` (function, line 151) `static inline int at_flags_normalize_follow(int flags)`
  - `rmdir_parents` (function, line 16) `int rmdir_parents(const char *path, const char *stop);`
  - `rename_noreplace` (function, line 18) `int rename_noreplace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath);`
  - `readlinkat_malloc` (function, line 20) `int readlinkat_malloc(int fd, const char *p, char **ret);`
  - `readlink_value` (function, line 24) `int readlink_value(const char *p, char **ret);`
  - `readlink_and_make_absolute` (function, line 25) `int readlink_and_make_absolute(const char *p, char **ret);`
  - `chmod_and_chown_at` (function, line 27) `int chmod_and_chown_at(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid);`
  - `fchmod_and_chown_with_fallback` (function, line 31) `int fchmod_and_chown_with_fallback(int fd, const char *path, mode_t mode, uid_t uid, gid_t gid);`
  - `fchmod_umask` (function, line 36) `int fchmod_umask(int fd, mode_t mode);`
  - `fchmod_opath` (function, line 37) `int fchmod_opath(int fd, mode_t m);`
  - `futimens_opath` (function, line 39) `int futimens_opath(int fd, const struct timespec ts[2]);`
  - `fd_warn_permissions` (function, line 41) `int fd_warn_permissions(const char *path, int fd);`
  - `stat_warn_permissions` (function, line 42) `int stat_warn_permissions(const char *path, const struct stat *st);`
  - `access_nofollow` (function, line 44) `int access_nofollow(const char *path, int mode);`
  - `access_fd` (function, line 45) `int access_fd(int fd, int mode);`
  - `touch_fd` (function, line 47) `int touch_fd(int fd, usec_t stamp);`
  - `touch_file` (function, line 48) `int touch_file(const char *path, bool parents, usec_t stamp, uid_t uid, gid_t gid, mode_t mode);`
  - `touch` (function, line 49) `int touch(const char *path);`
  - `symlinkat_idempotent` (function, line 51) `int symlinkat_idempotent(const char *target, int atfd, const char *linkpath, bool make_relative);`
  - `symlinkat_atomic_full` (function, line 61) `int symlinkat_atomic_full(const char *target, int atfd, const char *linkpath, SymlinkFlags flags);`
  - `mknodat_atomic` (function, line 66) `int mknodat_atomic(int atfd, const char *path, mode_t mode, dev_t dev);`
  - `mkfifoat_atomic` (function, line 71) `int mkfifoat_atomic(int dir_fd, const char *path, mode_t mode);`
  - `get_files_in_directory` (function, line 76) `int get_files_in_directory(const char *path, char ***list);`
  - `tmp_dir` (function, line 78) `int tmp_dir(const char **ret);`
  - `var_tmp_dir` (function, line 79) `int var_tmp_dir(const char **ret);`
  - `unlink_or_warn` (function, line 81) `int unlink_or_warn(const char *filename);`
  - `rmdir_and_free` (function, line 84) `char *rmdir_and_free(char *p);`
  - `unlink_and_free` (function, line 87) `char* unlink_and_free(char *p);`
  - `unlinkat_deallocate` (function, line 95) `int unlinkat_deallocate(int fd, const char *name, UnlinkDeallocateFlags flags);`
  - `open_parent_at` (function, line 97) `int open_parent_at(int dir_fd, const char *path, int flags, mode_t mode);`
  - `conservative_renameat` (function, line 102) `int conservative_renameat(int olddirfd, const char *oldpath, int newdirfd, const char *newpath);`
  - `posix_fallocate_loop` (function, line 107) `int posix_fallocate_loop(int fd, uint64_t offset, uint64_t size);`
  - `parse_cifs_service` (function, line 109) `int parse_cifs_service(const char *s, char **ret_host, char **ret_service, char **ret_path);`
  - `open_mkdir_at_full` (function, line 118) `int open_mkdir_at_full(int dirfd, const char *path, int flags, XOpenFlags xopen_flags, mode_t mode);`
  - `openat_report_new` (function, line 126) `int openat_report_new(int dirfd, const char *pathname, int flags, mode_t mode, bool *ret_newly_created);`
  - `xopenat_full` (function, line 128) `int xopenat_full(int dir_fd, const char *path, int open_flags, XOpenFlags xopen_flags, mode_t mode);`
  - `xopenat_lock_full` (function, line 133) `int xopenat_lock_full(int dir_fd, const char *path, int open_flags, XOpenFlags xopen_flags, mode_t mode, LockType locktype, int operation);`
  - `link_fd` (function, line 138) `int link_fd(int fd, int newdirfd, const char *newpath);`
  - `linkat_replace` (function, line 140) `int linkat_replace(int olddirfd, const char *oldpath, int newdirfd, const char *newpath);`
- Depends on: `src/basic/basic-forward.h`, `src/basic/lock-util.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/chattr-util.c`, `src/basic/env-file.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/lock-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/os-util.c`, `src/basic/path-util.c`, `src/basic/process-util.c`, `src/basic/recurse-dir.c`, `src/basic/stat-util.c`, `src/basic/sync-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/xattr-util.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/dbus.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/load-dropin.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/socket.c`, `src/core/taint.c`, `src/core/timer.c`, `src/core/unit.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredumpctl.c`, `src/cryptsetup/cryptsetup.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/factory-reset/factory-reset-tool.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/home/homectl.c`, `src/home/homed-manager.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-luks.c`, `src/import/export-raw.c`, `src/import/import-common.c`, `src/import/import-raw.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal-remote/journal-upload.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/kernel-install/kernel-install.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/locale/localed-util.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/machine.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator-main.c`, `src/network/networkctl-status-system.c`, `src/network/networkd-link.c`, `src/network/networkd-state-file.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/userns-registry.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-resolv-conf.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/ask-password-api.c`, `src/shared/binfmt-util.c`, `src/shared/blockdev-util.c`, `src/shared/btrfs-util.c`, `src/shared/cgroup-setup.c`, `src/shared/chown-recursive.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/data-fd-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/edit-util.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/install-file.c`, `src/shared/install.c`, `src/shared/journal-util.c`, `src/shared/kernel-image.c`, `src/shared/loop-util.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/portable-util.c`, `src/shared/rm-rf.c`, `src/shared/shift-uid.c`, `src/shared/socket-label.c`, `src/shared/specifier.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shutdown/umount.c`, `src/ssh-generator/ssh-issue.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysusers/sysusers.c`, `src/test/test-async.c`, `src/test/test-bpf-devices.c`, `src/test/test-btrfs.c`, `src/test/test-chase.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-copy.c`, `src/test/test-dirent-util.c`, `src/test/test-env-file.c`, `src/test/test-exec-util.c`, `src/test/test-execute.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-glob-util.c`, `src/test/test-label.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-path.c`, `src/test/test-seccomp.c`, `src/test/test-sigbus.c`, `src/test/test-socket-util.c`, `src/test/test-stat-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-range.c`, `src/test/test-vpick.c`, `src/test/test-xattr-util.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-wait.c`, `src/user-sessions/user-sessions.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn.c`

## src/basic/gcrypt-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_gcrypt` (function, line 47) `int dlopen_gcrypt(void)`
  - `initialize_libgcrypt` (function, line 95) `int initialize_libgcrypt(bool secmem)`
- Depends on: `src/basic/gcrypt-util.h`, `src/systemd/sd-dlopen.h`

## src/basic/gcrypt-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sym_gcry_md_close` (function, line 58) `static inline void sym_gcry_md_close(gcry_md_hd_t h)`
  - `dlopen_gcrypt` (function, line 7) `int dlopen_gcrypt(void);`
  - `initialize_libgcrypt` (function, line 9) `int initialize_libgcrypt(bool secmem);`
  - `DLSYM_PROTOTYPE` (function, line 16) `extern DLSYM_PROTOTYPE(gcry_md_close);`
  - `sym_gcry_md_putc` (macro, line 48) `#define sym_gcry_md_putc(h,c)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/dlfcn-util.h`
- Imported by: `src/basic/gcrypt-util.c`, `src/libsystemd/sd-journal/fsprg.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-file.h`, `src/libsystemd/sd-journal/journal-verify.c`, `src/test/test-dlopen-so.c`

## src/basic/generate-af-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-arphrd-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-capability-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-errno-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-statx-attribute-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/generate-statx-mask-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/basic/getopt-defs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SYSTEMD_GETOPT_SHORT_OPTIONS` (macro, line 6) `#define SYSTEMD_GETOPT_SHORT_OPTIONS`
  - `COMMON_GETOPT_ARGS` (macro, line 8) `#define COMMON_GETOPT_ARGS`
  - `SYSTEMD_GETOPT_ARGS` (macro, line 15) `#define SYSTEMD_GETOPT_ARGS`
  - `SHUTDOWN_GETOPT_ARGS` (macro, line 39) `#define SHUTDOWN_GETOPT_ARGS`
  - `COMMON_GETOPT_OPTIONS` (macro, line 43) `#define COMMON_GETOPT_OPTIONS`
  - `SYSTEMD_GETOPT_OPTIONS` (macro, line 50) `#define SYSTEMD_GETOPT_OPTIONS`
  - `SHUTDOWN_GETOPT_OPTIONS` (macro, line 75) `#define SHUTDOWN_GETOPT_OPTIONS`
- Depends on: `src/include/musl/getopt.h`
- Imported by: `src/basic/proc-cmdline.c`, `src/core/executor.c`, `src/core/main.c`, `src/shutdown/shutdown.c`

## src/basic/glob-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `safe_glob_verify` (function, line 13) `static bool safe_glob_verify(const char *p, const char *prefix)`
  - `filter_glob_result` (function, line 46) `static int filter_glob_result(char * const *result, const char *path, char ***ret)`
  - `STRV_FOREACH` (function, line 61) `STRV_FOREACH(p, result)`
  - `safe_glob_full` (function, line 86) `int safe_glob_full(const char *path, int flags, opendir_t opendir_func, char ***ret)`
  - `glob_first` (function, line 122) `int glob_first(const char *path, char **ret)`
  - `glob_extend` (function, line 151) `int glob_extend(char ***strv, const char *path, int flags)`
  - `glob_non_glob_prefix` (function, line 164) `int glob_non_glob_prefix(const char *path, char **ret)`
  - `string_is_glob` (function, line 183) `bool string_is_glob(const char *p)`
- Depends on: `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/glob-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`

## src/basic/glob-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `safe_glob` (function, line 11) `static inline int safe_glob(const char *path, int flags, char ***ret)`
  - `safe_glob_full` (function, line 10) `int safe_glob_full(const char *path, int flags, opendir_t opendir_func, char ***ret);`
  - `glob_first` (function, line 16) `int glob_first(const char *path, char **ret);`
  - `glob_extend` (function, line 18) `int glob_extend(char ***strv, const char *path, int flags);`
  - `glob_non_glob_prefix` (function, line 20) `int glob_non_glob_prefix(const char *path, char **ret);`
  - `glob_exists` (macro, line 17) `#define glob_exists(path)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/glob.h`
- Imported by: `src/analyze/analyze-dot.c`, `src/basic/glob-util.c`, `src/basic/path-util.c`, `src/basic/syslog-util.c`, `src/basic/unit-name.c`, `src/core/exec-credential.c`, `src/core/execute.c`, `src/core/path.c`, `src/coredump/coredumpctl.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-upload.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl.c`, `src/network/networkctl-description.c`, `src/network/networkctl-link-info.c`, `src/resolve/test-dns-packet.c`, `src/shared/condition.c`, `src/sysctl/sysctl.c`, `src/systemctl/systemctl-util.c`, `src/test/test-glob-util.c`, `src/test/test-unit-name.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-rules.c`

## src/basic/glyph-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `emoji_enabled` (function, line 10) `bool emoji_enabled(void)`
  - `glyph_full` (function, line 28) `const char* glyph_full(Glyph code, bool force_utf)`
- Depends on: `src/basic/env-util.h`, `src/basic/glyph-util.h`, `src/basic/locale-util.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`

## src/basic/glyph-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Glyph` (enum, line 6)
  - `glyph` (function, line 75) `static inline const char* glyph(Glyph code)`
  - `optional_glyph` (function, line 79) `static inline const char* optional_glyph(Glyph code)`
  - `glyph_check_mark` (function, line 83) `static inline const char* glyph_check_mark(bool b)`
  - `glyph_check_mark_space` (function, line 87) `static inline const char* glyph_check_mark_space(bool b)`
  - `emoji_enabled` (function, line 71) `bool emoji_enabled(void);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-smbios11.c`, `src/analyze/analyze-timespan.c`, `src/basic/chase.c`, `src/basic/conf-files.c`, `src/basic/glyph-util.c`, `src/basic/os-util.c`, `src/basic/string-util.c`, `src/basic/unit-def.c`, `src/battery-check/battery-check.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/busctl/busctl.c`, `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/manager-serialize.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/unit-serialize.c`, `src/core/varlink-manager.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/delta/delta.c`, `src/environment-d-generator/environment-d-generator.c`, `src/firstboot/firstboot.c`, `src/home/homectl-recovery-key.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/sysfs-show.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkd-link.c`, `src/nss-resolve/nss-resolve.c`, `src/portable/portable.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-transaction.c`, `src/shared/ask-password-api.c`, `src/shared/bus-unit-procs.c`, `src/shared/cgroup-show.c`, `src/shared/dns-domain.c`, `src/shared/format-table.c`, `src/shared/install.c`, `src/shared/libfido2-util.c`, `src/shared/logs-show.c`, `src/shared/mount-util.c`, `src/shared/pretty-print.h`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/unit-file.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-main.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate-update-set-flags.c`, `src/sysupdate/sysupdate.c`, `src/test/test-locale-util.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udevadm-info.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/gunicode.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Interval` (struct, line 38)
  - `interval_compare` (function, line 44) `static int
interval_compare (const void *key, const void *elt)`
  - `unichar` (macro, line 12) `#define unichar`
- Depends on: `src/basic/gunicode.h`, `src/include/musl/stdlib.h`

## src/basic/gunicode.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Copyright` (function, line 4) `* * Copyright (C) 1999, 2000 Tom Tromey * Copyright © 2000, 2005 Red Hat, Inc. */ #pragma once #include "basic-forward.h" char *utf8_prev_char (const char *p);`
  - `unichar_iswide` (function, line 28) `bool unichar_iswide (uint32_t c);`
  - `utf8_skip_data` (variable, line 13) `extern const char utf8_skip_data[256];`
  - `utf8_next_char` (macro, line 26) `#define utf8_next_char(p)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/gunicode.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/utf8.c`, `src/shared/format-table.c`, `src/test/test-gunicode.c`

## src/basic/hash-funcs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `string_hash_func` (function, line 12) `void string_hash_func(const char *p, struct siphash *state)`
  - `path_hash_func` (function, line 34) `void path_hash_func(const char *p, struct siphash *state)`
  - `trivial_hash_func` (function, line 83) `void trivial_hash_func(const void *p, struct siphash *state)`
  - `trivial_compare_func` (function, line 87) `int trivial_compare_func(const void *a, const void *b)`
  - `uint64_hash_func` (function, line 105) `void uint64_hash_func(const uint64_t *p, struct siphash *state)`
  - `uint64_compare_func` (function, line 109) `int uint64_compare_func(const uint64_t *a, const uint64_t *b)`
  - `devt_hash_func` (function, line 121) `void devt_hash_func(const dev_t *p, struct siphash *state)`
  - `devt_compare_func` (function, line 126) `int devt_compare_func(const dev_t *a, const dev_t *b)`
- Depends on: `src/basic/hash-funcs.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/strv.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/basic/hash-funcs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hash_ops` (struct, line 9)
  - `UNIQ_T` (function, line 28) `static void UNIQ_T(wrapper_name, uq)(void *a)`
  - `path_hash_func` (function, line 82) `void path_hash_func(const char *p, struct siphash *state);`
  - `trivial_hash_func` (function, line 89) `void trivial_hash_func(const void *p, struct siphash *state);`
  - `uint64_hash_func` (function, line 98) `void uint64_hash_func(const uint64_t *p, struct siphash *state);`
  - `devt_hash_func` (function, line 106) `void devt_hash_func(const dev_t *p, struct siphash *state);`
  - `string_hash_ops` (variable, line 76) `extern const struct hash_ops string_hash_ops;`
  - `string_hash_ops_free` (variable, line 77) `extern const struct hash_ops string_hash_ops_free;`
  - `string_hash_ops_value_free` (variable, line 78) `extern const struct hash_ops string_hash_ops_value_free;`
  - `string_hash_ops_free_free` (variable, line 79) `extern const struct hash_ops string_hash_ops_free_free;`
  - `string_hash_ops_free_strv_free` (variable, line 80) `extern const struct hash_ops string_hash_ops_free_strv_free;`
  - `path_hash_ops` (variable, line 83) `extern const struct hash_ops path_hash_ops;`
  - `path_hash_ops_free` (variable, line 84) `extern const struct hash_ops path_hash_ops_free;`
  - `path_hash_ops_free_free` (variable, line 85) `extern const struct hash_ops path_hash_ops_free_free;`
  - `trivial_hash_ops` (variable, line 91) `extern const struct hash_ops trivial_hash_ops;`
  - `trivial_hash_ops_free` (variable, line 92) `extern const struct hash_ops trivial_hash_ops_free;`
  - `trivial_hash_ops_value_free` (variable, line 93) `extern const struct hash_ops trivial_hash_ops_value_free;`
  - `trivial_hash_ops_free_free` (variable, line 94) `extern const struct hash_ops trivial_hash_ops_free_free;`
  - `uint64_hash_ops` (variable, line 100) `extern const struct hash_ops uint64_hash_ops;`
  - `uint64_hash_ops_value_free` (variable, line 101) `extern const struct hash_ops uint64_hash_ops_value_free;`
  - `devt_hash_ops` (variable, line 112) `extern const struct hash_ops devt_hash_ops;`
  - `_DEFINE_HASH_OPS` (macro, line 16) `#define _DEFINE_HASH_OPS(uq, name, type, hash_func, compare_func, free_key_func, free_value_func, scope)`
  - `_DEFINE_FREE_FUNC` (macro, line 26) `#define _DEFINE_FREE_FUNC(uq, type, wrapper_name, func)`
  - `_DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 33) `#define _DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR(uq, name, type, hash_func, compare_func, free_func, scope)`
  - `_DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 38) `#define _DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR(uq, name, type, hash_func, compare_func, type_value, free_func, scope)`
  - `_DEFINE_HASH_OPS_FULL` (macro, line 43) `#define _DEFINE_HASH_OPS_FULL(uq, name, type, hash_func, compare_func, free_key_func, type_value, free_value_func, scope)`
  - `DEFINE_HASH_OPS` (macro, line 50) `#define DEFINE_HASH_OPS(name, type, hash_func, compare_func)`
  - `DEFINE_PRIVATE_HASH_OPS` (macro, line 53) `#define DEFINE_PRIVATE_HASH_OPS(name, type, hash_func, compare_func)`
  - `DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 56) `#define DEFINE_HASH_OPS_WITH_KEY_DESTRUCTOR(name, type, hash_func, compare_func, free_func)`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (macro, line 59) `#define DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR(name, type, hash_func, compare_func, free_func)`
  - `DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 62) `#define DEFINE_HASH_OPS_WITH_VALUE_DESTRUCTOR(name, type, hash_func, compare_func, value_type, free_func)`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (macro, line 65) `#define DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(name, type, hash_func, compare_func, value_type, free_func)`
  - `DEFINE_HASH_OPS_FULL` (macro, line 68) `#define DEFINE_HASH_OPS_FULL(name, type, hash_func, compare_func, free_key_func, value_type, free_value_func)`
  - `DEFINE_PRIVATE_HASH_OPS_FULL` (macro, line 71) `#define DEFINE_PRIVATE_HASH_OPS_FULL(name, type, hash_func, compare_func, free_key_func, value_type, free_value_func)`
  - `string_compare_func` (macro, line 75) `#define string_compare_func`
  - `devt_hash_func` (macro, line 108) `#define devt_hash_func`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/ether-addr-util.c`, `src/basic/hash-funcs.c`, `src/basic/hashmap.h`, `src/basic/in-addr-util.c`, `src/basic/pidref.c`, `src/basic/stat-util.c`, `src/core/bpf-foreign.c`, `src/core/transaction.c`, `src/home/home-util.c`, `src/journal-remote/journal-remote.c`, `src/libsystemd-network/dhcp-option.h`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/login/logind-brightness.c`, `src/machine/machined.c`, `src/network/networkd-address-generation.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-hook.c`, `src/shared/conf-parser.c`, `src/shared/dissect-image.c`, `src/shared/dns-configuration.c`, `src/shared/dns-domain.c`, `src/shared/dns-rr.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/pcre2-util.c`, `src/sysupdate/sysupdate-feature.c`, `src/test/test-hash-funcs.c`, `src/tmpfiles/offline-passwd.c`, `src/udev/udevadm-lock.c`

## src/basic/hashmap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hashmap_base_entry` (struct, line 82)
  - `plain_hashmap_entry` (struct, line 89)
  - `ordered_hashmap_entry` (struct, line 94)
  - `set_entry` (struct, line 99)
  - `swap_entries` (struct, line 119)
  - `hashmap_debug_info` (struct, line 133)
  - `direct_storage` (struct, line 169)
  - `HashmapBase` (struct, line 192)
  - `Hashmap` (struct, line 216)
  - `OrderedHashmap` (struct, line 220)
  - `Set` (struct, line 225)
  - `CacheMem` (struct, line 229)
  - `IteratedCache` (struct, line 235)
  - `hashmap_type_info` (struct, line 245)
  - `HashmapType` (enum, line 148)
  - `_packed_` (union, line 195)
  - `dib_raw_t` (type_alias, line 124) `typedef uint8_t dib_raw_t;`
  - `hashmap_trim_pools` (function, line 273) `void hashmap_trim_pools(void)`
  - `cleanup_pools` (function, line 295) `_destructor_ static void cleanup_pools(void)`
  - `n_buckets` (function, line 302) `static unsigned n_buckets(HashmapBase *h)`
  - `n_entries` (function, line 307) `static unsigned n_entries(HashmapBase *h)`
  - `n_entries_inc` (function, line 312) `static void n_entries_inc(HashmapBase *h)`
  - `n_entries_dec` (function, line 319) `static void n_entries_dec(HashmapBase *h)`
  - `storage_ptr` (function, line 326) `static void* storage_ptr(HashmapBase *h)`
  - `hash_key` (function, line 331) `static uint8_t* hash_key(HashmapBase *h)`
  - `base_bucket_hash` (function, line 336) `static unsigned base_bucket_hash(HashmapBase *h, const void *p)`
  - `base_set_dirty` (function, line 350) `static void base_set_dirty(HashmapBase *h)`
  - `get_hash_key` (function, line 355) `static void get_hash_key(uint8_t hash_key[HASH_KEY_SIZE], bool reuse_is_ok)`
  - `bucket_at` (function, line 374) `static struct hashmap_base_entry* bucket_at(HashmapBase *h, unsigned idx)`
  - `plain_bucket_at` (function, line 380) `static struct plain_hashmap_entry* plain_bucket_at(Hashmap *h, unsigned idx)`
  - `ordered_bucket_at` (function, line 384) `static struct ordered_hashmap_entry* ordered_bucket_at(OrderedHashmap *h, unsigned idx)`
  - `set_bucket_at` (function, line 388) `static struct set_entry *set_bucket_at(Set *h, unsigned idx)`
  - `bucket_at_swap` (function, line 392) `static struct ordered_hashmap_entry* bucket_at_swap(struct swap_entries *swap, unsigned idx)`
  - `bucket_at_virtual` (function, line 398) `static struct hashmap_base_entry* bucket_at_virtual(HashmapBase *h, struct swap_entries *swap,
  ...`
  - `dib_raw_ptr` (function, line 409) `static dib_raw_t* dib_raw_ptr(HashmapBase *h)`
  - `bucket_distance` (function, line 414) `static unsigned bucket_distance(HashmapBase *h, unsigned idx, unsigned from)`
  - `bucket_calculate_dib` (function, line 419) `static unsigned bucket_calculate_dib(HashmapBase *h, unsigned idx, dib_raw_t raw_dib)`
  - `bucket_set_dib` (function, line 442) `static void bucket_set_dib(HashmapBase *h, unsigned idx, unsigned dib)`
  - `skip_free_buckets` (function, line 446) `static unsigned skip_free_buckets(HashmapBase *h, unsigned idx)`
  - `bucket_mark_free` (function, line 458) `static void bucket_mark_free(HashmapBase *h, unsigned idx)`
  - `bucket_move_entry` (function, line 463) `static void bucket_move_entry(HashmapBase *h, struct swap_entries *swap,
                        ...`
  - `next_idx` (function, line 499) `static unsigned next_idx(HashmapBase *h, unsigned idx)`
  - `prev_idx` (function, line 503) `static unsigned prev_idx(HashmapBase *h, unsigned idx)`
  - `entry_value` (function, line 507) `static void* entry_value(HashmapBase *h, struct hashmap_base_entry *e)`
  - `base_remove_entry` (function, line 522) `static void base_remove_entry(HashmapBase *h, unsigned idx)`
  - `hashmap_iterate_in_insertion_order` (function, line 577) `static unsigned hashmap_iterate_in_insertion_order(OrderedHashmap *h, Iterator *i)`
  - `hashmap_iterate_in_internal_order` (function, line 628) `static unsigned hashmap_iterate_in_internal_order(HashmapBase *h, Iterator *i)`
  - `hashmap_iterate_entry` (function, line 683) `static unsigned hashmap_iterate_entry(HashmapBase *h, Iterator *i)`
  - `_hashmap_iterate` (function, line 709) `bool _hashmap_iterate(HashmapBase *h, Iterator *i, void **value, const void **key)`
  - `_hashmap_iterated_cache_new` (function, line 739) `IteratedCache* _hashmap_iterated_cache_new(HashmapBase *h)`
  - `reset_direct_storage` (function, line 758) `static void reset_direct_storage(HashmapBase *h)`
  - `shared_hash_key_initialize` (function, line 768) `static void shared_hash_key_initialize(void)`
  - `hashmap_base_new` (function, line 772) `static struct HashmapBase* hashmap_base_new(const struct hash_ops *hash_ops, enum HashmapType type)`
  - `hashmap_new` (function, line 805) `Hashmap *hashmap_new(const struct hash_ops *hash_ops)`
  - `ordered_hashmap_new` (function, line 809) `OrderedHashmap *ordered_hashmap_new(const struct hash_ops *hash_ops)`
  - `set_new` (function, line 813) `Set *set_new(const struct hash_ops *hash_ops)`
  - `hashmap_base_ensure_allocated` (function, line 817) `static int hashmap_base_ensure_allocated(HashmapBase **h, const struct hash_ops *hash_ops,
      ...`
  - `hashmap_ensure_allocated` (function, line 836) `int hashmap_ensure_allocated(Hashmap **h, const struct hash_ops *hash_ops)`
  - `ordered_hashmap_ensure_allocated` (function, line 840) `int ordered_hashmap_ensure_allocated(OrderedHashmap **h, const struct hash_ops *hash_ops)`
  - `set_ensure_allocated` (function, line 844) `int set_ensure_allocated(Set **s, const struct hash_ops *hash_ops)`
  - `hashmap_ensure_put` (function, line 848) `int hashmap_ensure_put(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *value)`
  - `ordered_hashmap_ensure_put` (function, line 858) `int ordered_hashmap_ensure_put(OrderedHashmap **h, const struct hash_ops *hash_ops, const void *k...`
  - `ordered_hashmap_ensure_replace` (function, line 868) `int ordered_hashmap_ensure_replace(OrderedHashmap **h, const struct hash_ops *hash_ops, const voi...`
  - `hashmap_ensure_replace` (function, line 878) `int hashmap_ensure_replace(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *v...`
  - `hashmap_free_no_clear` (function, line 888) `static void hashmap_free_no_clear(HashmapBase *h)`
  - `_hashmap_free` (function, line 906) `HashmapBase* _hashmap_free(HashmapBase *h)`
  - `_hashmap_clear` (function, line 915) `void _hashmap_clear(HashmapBase *h)`
  - `hashmap_put_robin_hood` (function, line 966) `static bool hashmap_put_robin_hood(HashmapBase *h, unsigned idx,
                                ...`
  - `hashmap_base_put_boldly` (function, line 1073) `hashmap_base_put_boldly(HASHMAP_BASE(h), idx, swap, may_resize)

/*
 * Returns 0 if resize is not...`
  - `base_bucket_scan` (function, line 1218) `static unsigned base_bucket_scan(HashmapBase *h, unsigned idx, const void *key)`
  - `hashmap_put` (function, line 1244) `int hashmap_put(Hashmap *h, const void *key, void *value)`
  - `set_put` (function, line 1266) `int set_put(Set *s, const void *key)`
  - `set_ensure_put` (function, line 1283) `int set_ensure_put(Set **s, const struct hash_ops *hash_ops, const void *key)`
  - `set_ensure_consume` (function, line 1293) `int set_ensure_consume(Set **s, const struct hash_ops *hash_ops, void *key)`
  - `hashmap_replace` (function, line 1307) `int hashmap_replace(Hashmap *h, const void *key, void *value)`
  - `hashmap_update` (function, line 1341) `int hashmap_update(Hashmap *h, const void *key, void *value)`
  - `_hashmap_get` (function, line 1359) `void* _hashmap_get(HashmapBase *h, const void *key)`
  - `hashmap_get2` (function, line 1375) `void* hashmap_get2(Hashmap *h, const void *key, void **ret)`
  - `_hashmap_contains` (function, line 1394) `bool _hashmap_contains(HashmapBase *h, const void *key)`
  - `_hashmap_remove` (function, line 1404) `void* _hashmap_remove(HashmapBase *h, const void *key)`
  - `hashmap_remove2` (function, line 1424) `void* hashmap_remove2(Hashmap *h, const void *key, void **ret)`
  - `hashmap_remove_and_put` (function, line 1453) `int hashmap_remove_and_put(Hashmap *h, const void *old_key, const void *new_key, void *value)`
  - `set_remove_and_put` (function, line 1480) `int set_remove_and_put(Set *s, const void *old_key, const void *new_key)`
  - `hashmap_remove_and_replace` (function, line 1506) `int hashmap_remove_and_replace(Hashmap *h, const void *old_key, const void *new_key, void *value)`
  - `_hashmap_remove_value` (function, line 1542) `void* _hashmap_remove_value(HashmapBase *h, const void *key, void *value)`
  - `find_first_entry` (function, line 1563) `static unsigned find_first_entry(HashmapBase *h)`
  - `_hashmap_first_key_and_value` (function, line 1572) `void* _hashmap_first_key_and_value(HashmapBase *h, bool remove, void **ret_key)`
  - `_hashmap_size` (function, line 1597) `unsigned _hashmap_size(HashmapBase *h)`
  - `_hashmap_buckets` (function, line 1604) `unsigned _hashmap_buckets(HashmapBase *h)`
  - `_hashmap_merge` (function, line 1611) `int _hashmap_merge(Hashmap *h, Hashmap *other)`
  - `HASHMAP_FOREACH_IDX` (function, line 1617) `HASHMAP_FOREACH_IDX(idx, HASHMAP_BASE(other), i)`
  - `set_merge` (function, line 1629) `int set_merge(Set *s, Set *other)`
  - `HASHMAP_FOREACH_IDX` (function, line 1635) `HASHMAP_FOREACH_IDX(idx, HASHMAP_BASE(other), i)`
  - `_hashmap_reserve` (function, line 1647) `int _hashmap_reserve(HashmapBase *h, unsigned entries_add)`
  - `HASHMAP_FOREACH_IDX` (function, line 1689) `HASHMAP_FOREACH_IDX(idx, other, i)`
  - `_hashmap_move_one` (function, line 1710) `int _hashmap_move_one(HashmapBase *h, HashmapBase *other, const void *key)`
  - `_hashmap_copy` (function, line 1747) `HashmapBase* _hashmap_copy(HashmapBase *h)`
  - `_hashmap_get_strv` (function, line 1775) `char** _hashmap_get_strv(HashmapBase *h)`
  - `set_to_strv` (function, line 1795) `char** set_to_strv(Set **s)`
  - `ordered_hashmap_next` (function, line 1812) `void* ordered_hashmap_next(OrderedHashmap *h, const void *key)`
  - `set_consume` (function, line 1830) `int set_consume(Set *s, void *value)`
  - `hashmap_put_strdup_full` (function, line 1843) `int hashmap_put_strdup_full(Hashmap **h, const struct hash_ops *hash_ops, const char *k, const ch...`
  - `set_put_strndup_full` (function, line 1877) `int set_put_strndup_full(Set **s, const struct hash_ops *hash_ops, const char *p, size_t n)`
  - `set_put_strdupv_full` (function, line 1901) `int set_put_strdupv_full(Set **s, const struct hash_ops *hash_ops, char **l)`
  - `STRV_FOREACH` (function, line 1906) `STRV_FOREACH(i, l)`
  - `set_put_strsplit` (function, line 1917) `int set_put_strsplit(Set *s, const char *v, const char *separators, ExtractFlags flags)`
  - `cachemem_maintain` (function, line 1937) `static int cachemem_maintain(CacheMem *mem, size_t size)`
  - `iterated_cache_get` (function, line 1953) `int iterated_cache_get(IteratedCache *cache, const void ***res_keys, const void ***res_values, un...`
  - `HASHMAP_FOREACH_IDX` (function, line 1995) `HASHMAP_FOREACH_IDX(idx, cache->hashmap, iter)`
  - `iterated_cache_free` (function, line 2018) `IteratedCache* iterated_cache_free(IteratedCache *cache)`
  - `set_strjoin` (function, line 2027) `int set_strjoin(Set *s, const char *separator, bool wrap_with_separator, char **ret)`
  - `SET_FOREACH` (function, line 2047) `SET_FOREACH(value, s)`
  - `set_equal` (function, line 2077) `bool set_equal(Set *a, Set *b)`
  - `set_fnmatch_one` (function, line 2109) `static bool set_fnmatch_one(Set *patterns, const char *needle)`
  - `set_fnmatch` (function, line 2123) `bool set_fnmatch(Set *include_patterns, Set *exclude_patterns, const char *needle)`
  - `hashmap_entry_compare` (function, line 2135) `static int hashmap_entry_compare(
                struct hashmap_base_entry * const *a,
         ...`
  - `_hashmap_dump_entries_sorted` (function, line 2147) `static int _hashmap_dump_entries_sorted(
                HashmapBase *h,
                void ***...`
  - `_hashmap_dump_keys_sorted` (function, line 2185) `int _hashmap_dump_keys_sorted(HashmapBase *h, void ***ret, size_t *ret_n)`
  - `_hashmap_dump_sorted` (function, line 2204) `int _hashmap_dump_sorted(HashmapBase *h, void ***ret, size_t *ret_n)`
  - `LIST_HEAD` (function, line 144) `static LIST_HEAD(struct hashmap_debug_info, hashmap_debug_list);`
  - `theory` (function, line 432) `* In theory (assuming I used Maxima correctly), for an infinite size * hash table with load factor 0.8 the probability of a given entry * having DIB > 40 is 1.9e-8. * This returns the correct DIB valu`
  - `resize_buckets` (function, line 955) `static int resize_buckets(HashmapBase *h, unsigned entries_add);`
  - `INV_KEEP_FREE` (macro, line 79) `#define INV_KEEP_FREE`
  - `_IDX_SWAP_BEGIN` (macro, line 106) `#define _IDX_SWAP_BEGIN`
  - `IDX_PUT` (macro, line 107) `#define IDX_PUT`
  - `IDX_TMP` (macro, line 108) `#define IDX_TMP`
  - `_IDX_SWAP_END` (macro, line 109) `#define _IDX_SWAP_END`
  - `IDX_FIRST` (macro, line 111) `#define IDX_FIRST`
  - `IDX_NIL` (macro, line 112) `#define IDX_NIL`
  - `DIB_RAW_OVERFLOW` (macro, line 125) `#define DIB_RAW_OVERFLOW`
  - `DIB_RAW_REHASH` (macro, line 126) `#define DIB_RAW_REHASH`
  - `DIB_RAW_FREE` (macro, line 127) `#define DIB_RAW_FREE`
  - `DIB_RAW_INIT` (macro, line 128) `#define DIB_RAW_INIT`
  - `DIB_FREE` (macro, line 130) `#define DIB_FREE`
  - `DIRECT_BUCKETS` (macro, line 176) `#define DIRECT_BUCKETS(entry_t)`
  - `bucket_hash` (macro, line 348) `#define bucket_hash(h, p)`
  - `hashmap_set_dirty` (macro, line 353) `#define hashmap_set_dirty(h)`
  - `remove_entry` (macro, line 575) `#define remove_entry(h, idx)`
  - `HASHMAP_FOREACH_IDX` (macro, line 734) `#define HASHMAP_FOREACH_IDX(idx, h, i)`
  - `hashmap_put_boldly` (macro, line 1072) `#define hashmap_put_boldly(h, idx, swap, may_resize)`
  - `bucket_scan` (macro, line 1242) `#define bucket_scan(h, idx, key)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/hashmap.h`, `src/basic/list.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mempool.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/logarithm.h`

## src/basic/hashmap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HashmapBase` (type_alias, line 25) `typedef struct HashmapBase HashmapBase;`
  - `Hashmap` (type_alias, line 28) `typedef struct Hashmap Hashmap;`
  - `OrderedHashmap` (type_alias, line 29) `typedef struct OrderedHashmap OrderedHashmap;`
  - `Set` (type_alias, line 30) `typedef struct Set Set;`
  - `IteratedCache` (type_alias, line 31) `typedef struct IteratedCache IteratedCache;`
  - `hashmap_free` (function, line 64) `static inline Hashmap* hashmap_free(Hashmap *h)`
  - `ordered_hashmap_free` (function, line 67) `static inline OrderedHashmap* ordered_hashmap_free(OrderedHashmap *h)`
  - `hashmap_copy` (function, line 75) `static inline Hashmap* hashmap_copy(Hashmap *h)`
  - `ordered_hashmap_copy` (function, line 78) `static inline OrderedHashmap* ordered_hashmap_copy(OrderedHashmap *h)`
  - `hashmap_iterated_cache_new` (function, line 91) `static inline IteratedCache* hashmap_iterated_cache_new(Hashmap *h)`
  - `ordered_hashmap_iterated_cache_new` (function, line 94) `static inline IteratedCache* ordered_hashmap_iterated_cache_new(OrderedHashmap *h)`
  - `ordered_hashmap_put` (function, line 99) `static inline int ordered_hashmap_put(OrderedHashmap *h, const void *key, void *value)`
  - `hashmap_put_strdup` (function, line 104) `static inline int hashmap_put_strdup(Hashmap **h, const char *k, const char *v)`
  - `ordered_hashmap_update` (function, line 109) `static inline int ordered_hashmap_update(OrderedHashmap *h, const void *key, void *value)`
  - `ordered_hashmap_replace` (function, line 114) `static inline int ordered_hashmap_replace(OrderedHashmap *h, const void *key, void *value)`
  - `hashmap_get` (function, line 119) `static inline void *hashmap_get(Hashmap *h, const void *key)`
  - `ordered_hashmap_get` (function, line 122) `static inline void *ordered_hashmap_get(OrderedHashmap *h, const void *key)`
  - `ordered_hashmap_get2` (function, line 127) `static inline void *ordered_hashmap_get2(OrderedHashmap *h, const void *key, void **ret)`
  - `hashmap_contains` (function, line 132) `static inline bool hashmap_contains(Hashmap *h, const void *key)`
  - `ordered_hashmap_contains` (function, line 135) `static inline bool ordered_hashmap_contains(OrderedHashmap *h, const void *key)`
  - `hashmap_remove` (function, line 140) `static inline void *hashmap_remove(Hashmap *h, const void *key)`
  - `ordered_hashmap_remove` (function, line 143) `static inline void *ordered_hashmap_remove(OrderedHashmap *h, const void *key)`
  - `ordered_hashmap_remove2` (function, line 148) `static inline void *ordered_hashmap_remove2(OrderedHashmap *h, const void *key, void **ret)`
  - `hashmap_remove_value` (function, line 153) `static inline void *hashmap_remove_value(Hashmap *h, const void *key, void *value)`
  - `ordered_hashmap_remove_value` (function, line 157) `static inline void* ordered_hashmap_remove_value(OrderedHashmap *h, const void *key, void *value)`
  - `ordered_hashmap_remove_and_put` (function, line 162) `static inline int ordered_hashmap_remove_and_put(OrderedHashmap *h, const void *old_key, const vo...`
  - `ordered_hashmap_remove_and_replace` (function, line 167) `static inline int ordered_hashmap_remove_and_replace(OrderedHashmap *h, const void *old_key, cons...`
  - `hashmap_reserve` (function, line 178) `static inline int hashmap_reserve(Hashmap *h, unsigned entries_add)`
  - `ordered_hashmap_reserve` (function, line 181) `static inline int ordered_hashmap_reserve(OrderedHashmap *h, unsigned entries_add)`
  - `hashmap_move` (function, line 187) `static inline int hashmap_move(Hashmap *h, Hashmap *other)`
  - `ordered_hashmap_move` (function, line 190) `static inline int ordered_hashmap_move(OrderedHashmap *h, OrderedHashmap *other)`
  - `hashmap_move_one` (function, line 195) `static inline int hashmap_move_one(Hashmap *h, Hashmap *other, const void *key)`
  - `ordered_hashmap_move_one` (function, line 198) `static inline int ordered_hashmap_move_one(OrderedHashmap *h, OrderedHashmap *other, const void *...`
  - `hashmap_size` (function, line 203) `static inline unsigned hashmap_size(Hashmap *h)`
  - `ordered_hashmap_size` (function, line 206) `static inline unsigned ordered_hashmap_size(OrderedHashmap *h)`
  - `hashmap_isempty` (function, line 210) `static inline bool hashmap_isempty(Hashmap *h)`
  - `ordered_hashmap_isempty` (function, line 213) `static inline bool ordered_hashmap_isempty(OrderedHashmap *h)`
  - `hashmap_buckets` (function, line 218) `static inline unsigned hashmap_buckets(Hashmap *h)`
  - `ordered_hashmap_buckets` (function, line 221) `static inline unsigned ordered_hashmap_buckets(OrderedHashmap *h)`
  - `hashmap_iterate` (function, line 226) `static inline bool hashmap_iterate(Hashmap *h, Iterator *i, void **value, const void **key)`
  - `ordered_hashmap_iterate` (function, line 229) `static inline bool ordered_hashmap_iterate(OrderedHashmap *h, Iterator *i, void **value, const vo...`
  - `hashmap_clear` (function, line 234) `static inline void hashmap_clear(Hashmap *h)`
  - `ordered_hashmap_clear` (function, line 237) `static inline void ordered_hashmap_clear(OrderedHashmap *h)`
  - `hashmap_steal_first_key_and_value` (function, line 253) `static inline void *hashmap_steal_first_key_and_value(Hashmap *h, void **ret)`
  - `ordered_hashmap_steal_first_key_and_value` (function, line 256) `static inline void *ordered_hashmap_steal_first_key_and_value(OrderedHashmap *h, void **ret)`
  - `hashmap_first_key_and_value` (function, line 259) `static inline void *hashmap_first_key_and_value(Hashmap *h, void **ret)`
  - `ordered_hashmap_first_key_and_value` (function, line 262) `static inline void *ordered_hashmap_first_key_and_value(OrderedHashmap *h, void **ret)`
  - `hashmap_steal_first` (function, line 266) `static inline void *hashmap_steal_first(Hashmap *h)`
  - `ordered_hashmap_steal_first` (function, line 269) `static inline void *ordered_hashmap_steal_first(OrderedHashmap *h)`
  - `hashmap_first` (function, line 272) `static inline void *hashmap_first(Hashmap *h)`
  - `ordered_hashmap_first` (function, line 275) `static inline void *ordered_hashmap_first(OrderedHashmap *h)`
  - `_hashmap_first_key` (function, line 279) `static inline void *_hashmap_first_key(HashmapBase *h, bool remove)`
  - `hashmap_steal_first_key` (function, line 285) `static inline void *hashmap_steal_first_key(Hashmap *h)`
  - `ordered_hashmap_steal_first_key` (function, line 288) `static inline void *ordered_hashmap_steal_first_key(OrderedHashmap *h)`
  - `hashmap_first_key` (function, line 291) `static inline void *hashmap_first_key(Hashmap *h)`
  - `ordered_hashmap_first_key` (function, line 294) `static inline void *ordered_hashmap_first_key(OrderedHashmap *h)`
  - `hashmap_get_strv` (function, line 302) `static inline char** hashmap_get_strv(Hashmap *h)`
  - `ordered_hashmap_get_strv` (function, line 305) `static inline char** ordered_hashmap_get_strv(OrderedHashmap *h)`
  - `hashmap_dump_sorted` (function, line 310) `static inline int hashmap_dump_sorted(Hashmap *h, void ***ret, size_t *ret_n)`
  - `ordered_hashmap_dump_sorted` (function, line 313) `static inline int ordered_hashmap_dump_sorted(OrderedHashmap *h, void ***ret, size_t *ret_n)`
  - `set_dump_sorted` (function, line 316) `static inline int set_dump_sorted(Set *h, void ***ret, size_t *ret_n)`
  - `hashmap_dump_keys_sorted` (function, line 321) `static inline int hashmap_dump_keys_sorted(Hashmap *h, void ***ret, size_t *ret_n)`
  - `ordered_hashmap_dump_keys_sorted` (function, line 324) `static inline int ordered_hashmap_dump_keys_sorted(OrderedHashmap *h, void ***ret, size_t *ret_n)`
  - `ordered_hashmap_new` (function, line 56) `OrderedHashmap* ordered_hashmap_new(const struct hash_ops *hash_ops);`
  - `iterated_cache_free` (function, line 71) `IteratedCache* iterated_cache_free(IteratedCache *cache);`
  - `iterated_cache_get` (function, line 72) `int iterated_cache_get(IteratedCache *cache, const void ***res_keys, const void ***res_values, unsigned *res_n_entries);`
  - `_hashmap_copy` (function, line 74) `HashmapBase* _hashmap_copy(HashmapBase *h);`
  - `hashmap_ensure_allocated` (function, line 82) `int hashmap_ensure_allocated(Hashmap **h, const struct hash_ops *hash_ops);`
  - `hashmap_ensure_put` (function, line 83) `int hashmap_ensure_put(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *value);`
  - `ordered_hashmap_ensure_allocated` (function, line 84) `int ordered_hashmap_ensure_allocated(OrderedHashmap **h, const struct hash_ops *hash_ops);`
  - `hashmap_ensure_replace` (function, line 85) `int hashmap_ensure_replace(Hashmap **h, const struct hash_ops *hash_ops, const void *key, void *value);`
  - `ordered_hashmap_ensure_put` (function, line 87) `int ordered_hashmap_ensure_put(OrderedHashmap **h, const struct hash_ops *hash_ops, const void *key, void *value);`
  - `ordered_hashmap_ensure_replace` (function, line 88) `int ordered_hashmap_ensure_replace(OrderedHashmap **h, const struct hash_ops *hash_ops, const void *key, void *value);`
  - `_hashmap_iterated_cache_new` (function, line 90) `IteratedCache* _hashmap_iterated_cache_new(HashmapBase *h);`
  - `hashmap_put` (function, line 98) `int hashmap_put(Hashmap *h, const void *key, void *value);`
  - `hashmap_put_strdup_full` (function, line 103) `int hashmap_put_strdup_full(Hashmap **h, const struct hash_ops *hash_ops, const char *k, const char *v);`
  - `hashmap_update` (function, line 108) `int hashmap_update(Hashmap *h, const void *key, void *value);`
  - `hashmap_replace` (function, line 113) `int hashmap_replace(Hashmap *h, const void *key, void *value);`
  - `_hashmap_get` (function, line 118) `void* _hashmap_get(HashmapBase *h, const void *key);`
  - `hashmap_get2` (function, line 126) `void* hashmap_get2(Hashmap *h, const void *key, void **ret);`
  - `_hashmap_contains` (function, line 131) `bool _hashmap_contains(HashmapBase *h, const void *key);`
  - `_hashmap_remove` (function, line 139) `void* _hashmap_remove(HashmapBase *h, const void *key);`
  - `hashmap_remove2` (function, line 147) `void* hashmap_remove2(Hashmap *h, const void *key, void **ret);`
  - `_hashmap_remove_value` (function, line 152) `void* _hashmap_remove_value(HashmapBase *h, const void *key, void *value);`
  - `hashmap_remove_and_put` (function, line 161) `int hashmap_remove_and_put(Hashmap *h, const void *old_key, const void *new_key, void *value);`
  - `hashmap_remove_and_replace` (function, line 166) `int hashmap_remove_and_replace(Hashmap *h, const void *old_key, const void *new_key, void *value);`
  - `_hashmap_merge` (function, line 173) `int _hashmap_merge(Hashmap *h, Hashmap *other);`
  - `_hashmap_reserve` (function, line 177) `int _hashmap_reserve(HashmapBase *h, unsigned entries_add);`
  - `_hashmap_move` (function, line 185) `int _hashmap_move(HashmapBase *h, HashmapBase *other);`
  - `_hashmap_move_one` (function, line 194) `int _hashmap_move_one(HashmapBase *h, HashmapBase *other, const void *key);`
  - `_hashmap_iterate` (function, line 225) `bool _hashmap_iterate(HashmapBase *h, Iterator *i, void **value, const void **key);`
  - `_hashmap_clear` (function, line 233) `void _hashmap_clear(HashmapBase *h);`
  - `O` (function, line 249) `* * Only for OrderedHashmaps the order is well defined and finding * the first entry is O(1). */ void *_hashmap_first_key_and_value(HashmapBase *h, bool remove, void **ret_key);`
  - `ordered_hashmap_next` (function, line 299) `void* ordered_hashmap_next(OrderedHashmap *h, const void *key);`
  - `_hashmap_get_strv` (function, line 301) `char** _hashmap_get_strv(HashmapBase *h);`
  - `_hashmap_dump_sorted` (function, line 309) `int _hashmap_dump_sorted(HashmapBase *h, void ***ret, size_t *ret_n);`
  - `_hashmap_dump_keys_sorted` (function, line 320) `int _hashmap_dump_keys_sorted(HashmapBase *h, void ***ret, size_t *ret_n);`
  - `hashmap_trim_pools` (function, line 374) `void hashmap_trim_pools(void);`
  - `HASH_KEY_SIZE` (macro, line 19) `#define HASH_KEY_SIZE`
  - `PTR_COMPATIBLE_WITH_HASHMAP_BASE` (macro, line 35) `#define PTR_COMPATIBLE_WITH_HASHMAP_BASE(h)`
  - `PTR_COMPATIBLE_WITH_PLAIN_HASHMAP` (macro, line 41) `#define PTR_COMPATIBLE_WITH_PLAIN_HASHMAP(h)`
  - `HASHMAP_BASE` (macro, line 45) `#define HASHMAP_BASE(h)`
  - `PLAIN_HASHMAP` (macro, line 50) `#define PLAIN_HASHMAP(h)`
  - `hashmap_free_and_replace` (macro, line 58) `#define hashmap_free_and_replace(a, b)`
  - `ordered_hashmap_free_and_replace` (macro, line 60) `#define ordered_hashmap_free_and_replace(a, b)`
  - `hashmap_merge` (macro, line 174) `#define hashmap_merge(h, other)`
  - `ordered_hashmap_merge` (macro, line 175) `#define ordered_hashmap_merge(h, other)`
  - `_HASHMAP_BASE_FOREACH` (macro, line 334) `#define _HASHMAP_BASE_FOREACH(e, h, i)`
  - `HASHMAP_BASE_FOREACH` (macro, line 336) `#define HASHMAP_BASE_FOREACH(e, h)`
  - `_HASHMAP_FOREACH` (macro, line 339) `#define _HASHMAP_FOREACH(e, h, i)`
  - `HASHMAP_FOREACH` (macro, line 341) `#define HASHMAP_FOREACH(e, h)`
  - `_ORDERED_HASHMAP_FOREACH` (macro, line 344) `#define _ORDERED_HASHMAP_FOREACH(e, h, i)`
  - `ORDERED_HASHMAP_FOREACH` (macro, line 346) `#define ORDERED_HASHMAP_FOREACH(e, h)`
  - `_HASHMAP_BASE_FOREACH_KEY` (macro, line 349) `#define _HASHMAP_BASE_FOREACH_KEY(e, k, h, i)`
  - `HASHMAP_BASE_FOREACH_KEY` (macro, line 351) `#define HASHMAP_BASE_FOREACH_KEY(e, k, h)`
  - `_HASHMAP_FOREACH_KEY` (macro, line 354) `#define _HASHMAP_FOREACH_KEY(e, k, h, i)`
  - `HASHMAP_FOREACH_KEY` (macro, line 356) `#define HASHMAP_FOREACH_KEY(e, k, h)`
  - `_ORDERED_HASHMAP_FOREACH_KEY` (macro, line 359) `#define _ORDERED_HASHMAP_FOREACH_KEY(e, k, h, i)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (macro, line 361) `#define ORDERED_HASHMAP_FOREACH_KEY(e, k, h)`
  - `_cleanup_hashmap_free_` (macro, line 367) `#define _cleanup_hashmap_free_`
  - `_cleanup_ordered_hashmap_free_` (macro, line 368) `#define _cleanup_ordered_hashmap_free_`
  - `_cleanup_iterated_cache_free_` (macro, line 372) `#define _cleanup_iterated_cache_free_`
- Depends on: `src/basic/basic-forward.h`, `src/basic/hash-funcs.h`, `src/basic/iterator.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-unit-files.c`, `src/ask-password/ask-password.c`, `src/basic/conf-files.c`, `src/basic/hashmap.c`, `src/basic/mkdir.c`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/strv.c`, `src/basic/sysctl-util.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-unlink.c`, `src/cgtop/cgtop.c`, `src/core/bpf-foreign.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/device.c`, `src/core/dynamic-user.c`, `src/core/load-fragment.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/unit.h`, `src/core/varlink-dynamic-user.c`, `src/core/varlink-metrics.c`, `src/coredump/coredump-vacuum.c`, `src/creds/creds.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/fuzz/fuzz-catalog.c`, `src/home/homectl.c`, `src/home/homed-bus.c`, `src/home/homed-home-bus.c`, `src/home/homed-varlink.c`, `src/home/homework-blob.c`, `src/home/homework.c`, `src/home/user-record-util.c`, `src/hostname/hostnamed.c`, `src/import/curl-util.c`, `src/import/importd.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-write.c`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/test-journal-header-util.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-varlink.c`, `src/journal/journald-manager.c`, `src/journal/journald-rate-limit.c`, `src/journal/test-journald-rate-limit.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/test-dhcp-server.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-device/device-filter.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-catalog.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libudev/libudev-list.c`, `src/locale/localed-util.c`, `src/locale/localed.c`, `src/login/logind-action.c`, `src/login/logind-button.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-device.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/machine/image-dbus.c`, `src/machine/image.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator.h`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-address-label.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-bus.c`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-speed-meter.c`, `src/network/networkd-sriov.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-varlink-metrics.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/tc/tc.c`, `src/network/test-network.c`, `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/network/wait-online/wait-online.c`, `src/nsresourced/nsresourcework.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-image.c`, `src/portable/portabled.c`, `src/remount-fs/remount-fs.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-static-records.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/shared/bus-polkit.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-wait-for-units.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/exec-util.c`, `src/shared/install.c`, `src/shared/journal-util.c`, `src/shared/logs-show.c`, `src/shared/mount-util.c`, `src/shared/udev-util.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/sleep/battery-capacity.h`, `src/sleep/test-battery-capacity.c`, `src/storagetm/storagetm.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/sysupdate/sysupdate-cache.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`, `src/sysusers/sysusers.c`, `src/test/test-copy.c`, `src/test/test-hashmap-plain.c`, `src/test/test-hashmap.c`, `src/test/test-install-root.c`, `src/test/test-install.c`, `src/test/test-load-fragment.c`, `src/test/test-mempress.c`, `src/test/test-mountpoint-util.c`, `src/test/test-nss-hosts.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-manager.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/test-offline-passwd.c`, `src/udev/net/link-config.c`, `src/udev/udev-config.c`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-monitor.c`, `src/vmspawn/vmspawn-util.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`

## src/basic/hexdecoct.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `octchar` (function, line 11) `char octchar(int x)`
  - `unoctchar` (function, line 15) `int unoctchar(char c)`
  - `decchar` (function, line 23) `char decchar(int x)`
  - `undecchar` (function, line 27) `int undecchar(char c)`
  - `hexchar` (function, line 35) `char hexchar(int x)`
  - `unhexchar` (function, line 40) `int unhexchar(char c)`
  - `hexmem` (function, line 54) `char* hexmem(const void *p, size_t l)`
  - `unhex_next` (function, line 73) `static int unhex_next(const char **p, size_t *l)`
  - `unhexmem_full` (function, line 109) `int unhexmem_full(
                const char *p,
                size_t l,
                bool ...`
  - `base32hexchar` (function, line 166) `char base32hexchar(int x)`
  - `unbase32hexchar` (function, line 171) `int unbase32hexchar(char c)`
  - `base32hexmem` (function, line 185) `char* base32hexmem(const void *p, size_t l, bool padding)`
  - `unbase32hexmem` (function, line 293) `int unbase32hexmem(const char *p, size_t l, bool padding, void **mem, size_t *_len)`
  - `base64char` (function, line 515) `char base64char(int x)`
  - `urlsafe_base64char` (function, line 523) `char urlsafe_base64char(int x)`
  - `unbase64char` (function, line 528) `int unbase64char(char c)`
  - `maybe_line_break` (function, line 557) `static void maybe_line_break(char **x, char *start, size_t line_break)`
  - `base64mem_full` (function, line 574) `ssize_t base64mem_full(
                const void *p,
                size_t l,
                ...`
  - `base64_append_width` (function, line 640) `static ssize_t base64_append_width(
                char **prefix,
                size_t plen,
 ...`
  - `base64_append` (function, line 697) `ssize_t base64_append(
                char **prefix,
                size_t plen,
              ...`
  - `unbase64_next` (function, line 713) `static int unbase64_next(const char **p, size_t *l)`
  - `unbase64mem_full` (function, line 755) `int unbase64mem_full(
                const char *p,
                size_t l,
                bo...`
  - `hexdump` (function, line 853) `void hexdump(FILE *f, const void *p, size_t s)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`

## src/basic/hexdecoct.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unhexmem` (function, line 17) `static inline int unhexmem(const char *p, void **ret_data, size_t *ret_size)`
  - `base64mem` (function, line 32) `static inline ssize_t base64mem(const void *p, size_t l, char **ret)`
  - `unbase64mem` (function, line 44) `static inline int unbase64mem(const char *p, void **ret_data, size_t *ret_size)`
  - `hexmem` (function, line 15) `char* hexmem(const void *p, size_t l) _nonnull_if_nonzero_(1, 2);`
  - `unhexmem_full` (function, line 16) `int unhexmem_full(const char *p, size_t l, bool secure, void **ret_data, size_t *ret_size) _nonnull_if_nonzero_(1, 2);`
  - `base32hexmem` (function, line 28) `char* base32hexmem(const void *p, size_t l, bool padding) _nonnull_if_nonzero_(1, 2);`
  - `unbase32hexmem` (function, line 29) `int unbase32hexmem(const char *p, size_t l, bool padding, void **mem, size_t *len) _nonnull_if_nonzero_(1, 2);`
  - `base64mem_full` (function, line 31) `ssize_t base64mem_full(const void *p, size_t l, size_t line_break, char **ret) _nonnull_if_nonzero_(1, 2);`
  - `base64_append` (function, line 36) `ssize_t base64_append( char **prefix, size_t plen, const void *p, size_t l, size_t indent, size_t width);`
  - `unbase64mem_full` (function, line 43) `int unbase64mem_full(const char *p, size_t l, bool secure, void **ret_data, size_t *ret_size) _nonnull_if_nonzero_(1, 2);`
  - `hexdump` (function, line 48) `void hexdump(FILE *f, const void *p, size_t s) _nonnull_if_nonzero_(2, 3);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze-pcrs.c`, `src/basic/bus-label.c`, `src/basic/escape.c`, `src/basic/ether-addr-util.c`, `src/basic/fileio.c`, `src/basic/hexdecoct.c`, `src/basic/sha256.c`, `src/basic/syslog-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/unit-name.c`, `src/basic/utf8.c`, `src/core/dbus-execute.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-pkcs11.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/dissect/dissect.c`, `src/fuzz/fuzz-varlink.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/homectl-fido2.c`, `src/home/homectl-pkcs11.c`, `src/home/homectl.c`, `src/home/homework-fido2.c`, `src/home/homework-fscrypt.c`, `src/home/homework-pkcs11.c`, `src/import/oci-util.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull.c`, `src/journal/journald-audit.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-json/sd-json.c`, `src/measure/measure-tool.c`, `src/network/netdev/macsec.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-dhcp-common.c`, `src/network/test-networkd-conf.c`, `src/nspawn/nspawn.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/test-dnssec.c`, `src/resolve/test-resolved-packet.c`, `src/shared/bus-unit-util.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/cryptsetup-util.c`, `src/shared/dissect-image.c`, `src/shared/dns-domain.c`, `src/shared/dns-rr.c`, `src/shared/hostname-setup.c`, `src/shared/netif-util.c`, `src/shared/openssl-util.c`, `src/shared/pcrextend-util.c`, `src/shared/pe-binary.c`, `src/shared/serialize.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/user-record-show.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`, `src/test/test-copy.c`, `src/test/test-creds.c`, `src/test/test-hexdecoct.c`, `src/test/test-hmac.c`, `src/test/test-nss-hosts.c`, `src/test/test-osc-context.c`, `src/test/test-pkcs7-util.c`, `src/test/test-random-util.c`, `src/test/test-sha1.c`, `src/test/test-sha256.c`, `src/test/test-tpm2.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-node.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn.c`

## src/basic/hmac.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hmac_sha256` (function, line 12) `void hmac_sha256(const void *key,
                 size_t key_size,
                 const void *...`
  - `HMAC_BLOCK_SIZE` (macro, line 8) `#define HMAC_BLOCK_SIZE`
  - `INNER_PADDING_BYTE` (macro, line 9) `#define INNER_PADDING_BYTE`
  - `OUTER_PADDING_BYTE` (macro, line 10) `#define OUTER_PADDING_BYTE`
- Depends on: `src/basic/hmac.h`, `src/basic/sha256.h`, `src/include/musl/string.h`

## src/basic/hmac.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `desirable` (function, line 9) `* linking to OpenSSL is not desirable (eg: libsystemd.so). */ void hmac_sha256(const void *key, size_t key_size, const void *input, size_t input_size, uint8_t res[static SHA256_DIGEST_SIZE]);`
- Depends on: `src/basic/basic-forward.h`, `src/basic/sha256.h`
- Imported by: `src/basic/hmac.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/repart/repart.c`, `src/shared/cryptsetup-util.c`, `src/shared/tpm2-util.c`, `src/shared/tpm2-util.c`, `src/test/test-hmac.c`

## src/basic/hostname-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_default_hostname_raw` (function, line 14) `char* get_default_hostname_raw(void)`
  - `valid_ldh_char` (function, line 41) `bool valid_ldh_char(char c)`
  - `hostname_is_valid` (function, line 49) `bool hostname_is_valid(const char *s, ValidHostnameFlags flags)`
  - `hostname_cleanup` (function, line 104) `char* hostname_cleanup(char *s)`
  - `is_localhost` (function, line 142) `bool is_localhost(const char *hostname)`
  - `etc_hostname` (function, line 160) `const char* etc_hostname(void)`
  - `etc_machine_info` (function, line 169) `const char* etc_machine_info(void)`
  - `get_pretty_hostname` (function, line 178) `int get_pretty_hostname(char **ret)`
  - `split_user_at_host` (function, line 195) `int split_user_at_host(const char *s, char **ret_user, char **ret_host)`
  - `machine_spec_valid` (function, line 236) `int machine_spec_valid(const char *s)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-file.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`

## src/basic/hostname-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ValidHostnameFlags` (enum, line 14)
  - `is_gateway_hostname` (function, line 25) `static inline bool is_gateway_hostname(const char *hostname)`
  - `is_outbound_hostname` (function, line 30) `static inline bool is_outbound_hostname(const char *hostname)`
  - `is_dns_stub_hostname` (function, line 35) `static inline bool is_dns_stub_hostname(const char *hostname)`
  - `is_dns_proxy_stub_hostname` (function, line 39) `static inline bool is_dns_proxy_stub_hostname(const char *hostname)`
  - `get_default_hostname_raw` (function, line 10) `char* get_default_hostname_raw(void);`
  - `hostname_cleanup` (function, line 21) `char* hostname_cleanup(char *s);`
  - `is_localhost` (function, line 23) `bool is_localhost(const char *hostname);`
  - `etc_hostname` (function, line 43) `const char* etc_hostname(void);`
  - `etc_machine_info` (function, line 44) `const char* etc_machine_info(void);`
  - `get_pretty_hostname` (function, line 46) `int get_pretty_hostname(char **ret);`
  - `machine_spec_valid` (function, line 48) `int machine_spec_valid(const char *s);`
  - `split_user_at_host` (function, line 49) `int split_user_at_host(const char *s, char **ret_user, char **ret_host);`
  - `LINUX_HOST_NAME_MAX` (macro, line 8) `#define LINUX_HOST_NAME_MAX`
- Depends on: `src/basic/basic-forward.h`, `src/basic/strv.h`
- Imported by: `src/basic/fs-util.c`, `src/basic/hostname-util.c`, `src/core/dbus-execute.c`, `src/core/load-fragment.c`, `src/coredump/coredump-context.c`, `src/firstboot/firstboot.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-util.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-login/sd-login.c`, `src/login/pam_systemd.c`, `src/machine/machine-varlink.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/machine/machined.c`, `src/network/generator/network-generator.c`, `src/network/networkd-dns.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn.c`, `src/nss-myhostname/nss-myhostname.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-util.c`, `src/run/run.c`, `src/shared/bus-unit-util.c`, `src/shared/cgroup-show.c`, `src/shared/conf-parser.c`, `src/shared/dns-domain.c`, `src/shared/hostname-setup.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/parse-argument.c`, `src/shared/specifier.c`, `src/test/test-hostname-setup.c`, `src/test/test-hostname-util.c`, `src/vmspawn/vmspawn.c`

## src/basic/in-addr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `in4_addr_is_null` (function, line 19) `bool in4_addr_is_null(const struct in_addr *a)`
  - `in6_addr_is_null` (function, line 25) `bool in6_addr_is_null(const struct in6_addr *a)`
  - `in_addr_is_null` (function, line 31) `int in_addr_is_null(int family, const union in_addr_union *u)`
  - `in4_addr_is_link_local` (function, line 43) `bool in4_addr_is_link_local(const struct in_addr *a)`
  - `in4_addr_is_link_local_dynamic` (function, line 49) `bool in4_addr_is_link_local_dynamic(const struct in_addr *a)`
  - `in6_addr_is_link_local` (function, line 63) `bool in6_addr_is_link_local(const struct in6_addr *a)`
  - `in_addr_is_link_local` (function, line 69) `int in_addr_is_link_local(int family, const union in_addr_union *u)`
  - `in6_addr_is_link_local_all_nodes` (function, line 81) `bool in6_addr_is_link_local_all_nodes(const struct in6_addr *a)`
  - `in4_addr_is_multicast` (function, line 91) `bool in4_addr_is_multicast(const struct in_addr *a)`
  - `in6_addr_is_multicast` (function, line 97) `bool in6_addr_is_multicast(const struct in6_addr *a)`
  - `in_addr_is_multicast` (function, line 103) `int in_addr_is_multicast(int family, const union in_addr_union *u)`
  - `in4_addr_is_local_multicast` (function, line 115) `bool in4_addr_is_local_multicast(const struct in_addr *a)`
  - `in4_addr_is_localhost` (function, line 121) `bool in4_addr_is_localhost(const struct in_addr *a)`
  - `in4_addr_is_non_local` (function, line 128) `bool in4_addr_is_non_local(const struct in_addr *a)`
  - `in6_addr_is_loopback` (function, line 136) `static bool in6_addr_is_loopback(const struct in6_addr *a)`
  - `in_addr_is_localhost` (function, line 140) `int in_addr_is_localhost(int family, const union in_addr_union *u)`
  - `in_addr_is_localhost_one` (function, line 152) `int in_addr_is_localhost_one(int family, const union in_addr_union *u)`
  - `in6_addr_is_ipv4_mapped_address` (function, line 165) `bool in6_addr_is_ipv4_mapped_address(const struct in6_addr *a)`
  - `in4_addr_equal` (function, line 171) `bool in4_addr_equal(const struct in_addr *a, const struct in_addr *b)`
  - `in6_addr_equal` (function, line 178) `bool in6_addr_equal(const struct in6_addr *a, const struct in6_addr *b)`
  - `in_addr_equal` (function, line 185) `int in_addr_equal(int family, const union in_addr_union *a, const union in_addr_union *b)`
  - `in4_addr_prefix_intersect` (function, line 198) `bool in4_addr_prefix_intersect(
                const struct in_addr *a,
                unsigned...`
  - `in6_addr_prefix_intersect` (function, line 216) `bool in6_addr_prefix_intersect(
                const struct in6_addr *a,
                unsigne...`
  - `in_addr_prefix_intersect` (function, line 244) `int in_addr_prefix_intersect(
                int family,
                const union in_addr_uni...`
  - `in_addr_prefix_next` (function, line 265) `int in_addr_prefix_next(int family, union in_addr_union *u, unsigned prefixlen)`
  - `in_addr_prefix_nth` (function, line 289) `int in_addr_prefix_nth(int family, union in_addr_union *u, unsigned prefixlen, uint64_t nth)`
  - `in_addr_random_prefix` (function, line 352) `int in_addr_random_prefix(
                int family,
                union in_addr_union *u,
  ...`
  - `in_addr_prefix_range` (function, line 429) `int in_addr_prefix_range(
                int family,
                const union in_addr_union *...`
  - `in_addr_to_string` (function, line 466) `int in_addr_to_string(int family, const union in_addr_union *u, char **ret)`
  - `typesafe_inet_ntop` (function, line 492) `const char* typesafe_inet_ntop(int family, const union in_addr_union *a, char *buf, size_t len)`
  - `typesafe_inet_ntop4` (function, line 496) `const char* typesafe_inet_ntop4(const struct in_addr *a, char *buf, size_t len)`
  - `typesafe_inet_ntop6` (function, line 500) `const char* typesafe_inet_ntop6(const struct in6_addr *a, char *buf, size_t len)`
  - `in_addr_prefix_to_string` (function, line 504) `int in_addr_prefix_to_string(
                int family,
                const union in_addr_uni...`
  - `in_addr_port_ifindex_name_to_string` (function, line 527) `int in_addr_port_ifindex_name_to_string(int family, const union in_addr_union *u, uint16_t port, ...`
  - `in_addr_from_string` (function, line 580) `int in_addr_from_string(int family, const char *s, union in_addr_union *ret)`
  - `in_addr_from_string_auto` (function, line 594) `int in_addr_from_string_auto(const char *s, int *ret_family, union in_addr_union *ret)`
  - `in4_addr_netmask_to_prefixlen` (function, line 616) `unsigned char in4_addr_netmask_to_prefixlen(const struct in_addr *addr)`
  - `in4_addr_prefixlen_to_netmask` (function, line 623) `struct in_addr* in4_addr_prefixlen_to_netmask(struct in_addr *addr, unsigned char prefixlen)`
  - `in6_addr_prefixlen_to_netmask` (function, line 637) `struct in6_addr* in6_addr_prefixlen_to_netmask(struct in6_addr *addr, unsigned char prefixlen)`
  - `in_addr_prefixlen_to_netmask` (function, line 662) `int in_addr_prefixlen_to_netmask(int family, union in_addr_union *addr, unsigned char prefixlen)`
  - `in4_addr_default_prefixlen` (function, line 677) `int in4_addr_default_prefixlen(const struct in_addr *addr, unsigned char *prefixlen)`
  - `in4_addr_default_subnet_mask` (function, line 701) `int in4_addr_default_subnet_mask(const struct in_addr *addr, struct in_addr *mask)`
  - `in4_addr_mask` (function, line 716) `int in4_addr_mask(struct in_addr *addr, unsigned char prefixlen)`
  - `in6_addr_mask` (function, line 728) `int in6_addr_mask(struct in6_addr *addr, unsigned char prefixlen)`
  - `in_addr_mask` (function, line 751) `int in_addr_mask(int family, union in_addr_union *addr, unsigned char prefixlen)`
  - `in4_addr_prefix_covers_full` (function, line 764) `int in4_addr_prefix_covers_full(
                const struct in_addr *prefix,
                un...`
  - `in6_addr_prefix_covers_full` (function, line 792) `int in6_addr_prefix_covers_full(
                const struct in6_addr *prefix,
                u...`
  - `in_addr_prefix_covers_full` (function, line 820) `int in_addr_prefix_covers_full(
                int family,
                const union in_addr_u...`
  - `in_addr_parse_prefixlen` (function, line 840) `int in_addr_parse_prefixlen(int family, const char *p, unsigned char *ret)`
  - `in_addr_prefix_from_string` (function, line 858) `int in_addr_prefix_from_string(
                const char *p,
                int family,
      ...`
  - `in_addr_prefix_from_string_auto_full` (function, line 904) `int in_addr_prefix_from_string_auto_full(
                const char *p,
                InAddrPr...`
  - `in_addr_hash_func` (function, line 958) `void in_addr_hash_func(const union in_addr_union *u, int family, struct siphash *state)`
  - `in_addr_data_hash_func` (function, line 965) `void in_addr_data_hash_func(const struct in_addr_data *a, struct siphash *state)`
  - `in_addr_data_compare_func` (function, line 973) `int in_addr_data_compare_func(const struct in_addr_data *x, const struct in_addr_data *y)`
  - `in6_addr_hash_func` (function, line 999) `void in6_addr_hash_func(const struct in6_addr *addr, struct siphash *state)`
  - `in6_addr_compare_func` (function, line 1006) `int in6_addr_compare_func(const struct in6_addr *a, const struct in6_addr *b)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/hash-funcs.h`, `src/basic/in-addr-util.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/random-util.h`, `src/basic/siphash24.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/fundamental/logarithm.h`, `src/include/musl/stdio.h`

## src/basic/in-addr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_addr_data` (struct, line 14)
  - `InAddrPrefixLenMode` (enum, line 169)
  - `in_addr_union` (union, line 8)
  - `in4_addr_is_set` (function, line 20) `static inline bool in4_addr_is_set(const struct in_addr *a)`
  - `in6_addr_is_set` (function, line 24) `static inline bool in6_addr_is_set(const struct in6_addr *a)`
  - `in_addr_is_set` (function, line 28) `static inline bool in_addr_is_set(int family, const union in_addr_union *u)`
  - `in_addr_data_is_null` (function, line 31) `static inline int in_addr_data_is_null(const struct in_addr_data *a)`
  - `in_addr_data_is_set` (function, line 35) `static inline bool in_addr_data_is_set(const struct in_addr_data *a)`
  - `in6_addr_to_string` (function, line 87) `static inline int in6_addr_to_string(const struct in6_addr *u, char **ret)`
  - `_in_addr_prefix_to_string` (function, line 110) `static inline const char* _in_addr_prefix_to_string(
                int family,
                ...`
  - `_in4_addr_prefix_to_string` (function, line 120) `static inline const char* _in4_addr_prefix_to_string(const struct in_addr *a, unsigned prefixlen,...`
  - `_in6_addr_prefix_to_string` (function, line 123) `static inline const char* _in6_addr_prefix_to_string(const struct in6_addr *a, unsigned prefixlen...`
  - `_in_addr_prefix_to_string` (function, line 129) `_in_addr_prefix_to_string(family, addr, prefixlen, (char[IN_ADDR_MAX + PREFIX_SUFFIX_MAX])`
  - `_in4_addr_prefix_to_string` (function, line 131) `_in4_addr_prefix_to_string(addr, prefixlen, (char[INET_ADDRSTRLEN + PREFIX_SUFFIX_MAX])`
  - `_in6_addr_prefix_to_string` (function, line 133) `_in6_addr_prefix_to_string(addr, prefixlen, (char[INET6_ADDRSTRLEN + PREFIX_SUFFIX_MAX])`
  - `in_addr_ifindex_to_string` (function, line 136) `static inline int in_addr_ifindex_to_string(int family, const union in_addr_union *u, int ifindex...`
  - `in_addr_port_to_string` (function, line 139) `static inline int in_addr_port_to_string(int family, const union in_addr_union *u, uint16_t port,...`
  - `in4_addr_prefix_covers` (function, line 157) `static inline int in4_addr_prefix_covers(const struct in_addr *prefix, unsigned char prefixlen, c...`
  - `in6_addr_prefix_covers` (function, line 160) `static inline int in6_addr_prefix_covers(const struct in6_addr *prefix, unsigned char prefixlen, ...`
  - `in_addr_prefix_covers` (function, line 163) `static inline int in_addr_prefix_covers(int family, const union in_addr_union *prefix, unsigned c...`
  - `in_addr_prefix_from_string_auto` (function, line 175) `static inline int in_addr_prefix_from_string_auto(const char *p, int *ret_family, union in_addr_u...`
  - `FAMILY_ADDRESS_SIZE` (function, line 179) `static inline size_t FAMILY_ADDRESS_SIZE(int family)`
  - `PTR_TO_IN4_ADDR` (function, line 212) `static inline void PTR_TO_IN4_ADDR(const void *p, struct in_addr *ret)`
  - `IN4_ADDR_TO_PTR` (function, line 217) `static inline void* IN4_ADDR_TO_PTR(const struct in_addr *a)`
  - `in_addr_prefix_next` (function, line 76) `int in_addr_prefix_next(int family, union in_addr_union *u, unsigned prefixlen);`
  - `in_addr_prefix_nth` (function, line 77) `int in_addr_prefix_nth(int family, union in_addr_union *u, unsigned prefixlen, uint64_t nth);`
  - `in_addr_random_prefix` (function, line 78) `int in_addr_random_prefix(int family, union in_addr_union *u, unsigned prefixlen_fixed_part, unsigned prefixlen);`
  - `in_addr_prefix_range` (function, line 79) `int in_addr_prefix_range( int family, const union in_addr_union *in, unsigned prefixlen, union in_addr_union *ret_start, union in_addr_union *ret_end);`
  - `in_addr_to_string` (function, line 86) `int in_addr_to_string(int family, const union in_addr_union *u, char **ret);`
  - `typesafe_inet_ntop` (function, line 91) `const char* typesafe_inet_ntop(int family, const union in_addr_union *a, char *buf, size_t len);`
  - `typesafe_inet_ntop4` (function, line 92) `const char* typesafe_inet_ntop4(const struct in_addr *a, char *buf, size_t len);`
  - `typesafe_inet_ntop6` (function, line 93) `const char* typesafe_inet_ntop6(const struct in6_addr *a, char *buf, size_t len);`
  - `in_addr_prefix_to_string` (function, line 103) `int in_addr_prefix_to_string( int family, const union in_addr_union *u, unsigned prefixlen, char *buf, size_t buf_len);`
  - `in_addr_port_ifindex_name_to_string` (function, line 135) `int in_addr_port_ifindex_name_to_string(int family, const union in_addr_union *u, uint16_t port, int ifindex, const char *server_name, char **ret);`
  - `in_addr_from_string` (function, line 142) `int in_addr_from_string(int family, const char *s, union in_addr_union *ret);`
  - `in_addr_from_string_auto` (function, line 143) `int in_addr_from_string_auto(const char *s, int *ret_family, union in_addr_union *ret);`
  - `in4_addr_netmask_to_prefixlen` (function, line 145) `unsigned char in4_addr_netmask_to_prefixlen(const struct in_addr *addr);`
  - `in4_addr_prefixlen_to_netmask` (function, line 146) `struct in_addr* in4_addr_prefixlen_to_netmask(struct in_addr *addr, unsigned char prefixlen);`
  - `in6_addr_prefixlen_to_netmask` (function, line 147) `struct in6_addr* in6_addr_prefixlen_to_netmask(struct in6_addr *addr, unsigned char prefixlen);`
  - `in_addr_prefixlen_to_netmask` (function, line 148) `int in_addr_prefixlen_to_netmask(int family, union in_addr_union *addr, unsigned char prefixlen);`
  - `in4_addr_default_prefixlen` (function, line 149) `int in4_addr_default_prefixlen(const struct in_addr *addr, unsigned char *prefixlen);`
  - `in4_addr_default_subnet_mask` (function, line 150) `int in4_addr_default_subnet_mask(const struct in_addr *addr, struct in_addr *mask);`
  - `in4_addr_mask` (function, line 151) `int in4_addr_mask(struct in_addr *addr, unsigned char prefixlen);`
  - `in6_addr_mask` (function, line 152) `int in6_addr_mask(struct in6_addr *addr, unsigned char prefixlen);`
  - `in_addr_mask` (function, line 153) `int in_addr_mask(int family, union in_addr_union *addr, unsigned char prefixlen);`
  - `in4_addr_prefix_covers_full` (function, line 154) `int in4_addr_prefix_covers_full(const struct in_addr *prefix, unsigned char prefixlen, const struct in_addr *address, unsigned char address_prefixlen);`
  - `in6_addr_prefix_covers_full` (function, line 155) `int in6_addr_prefix_covers_full(const struct in6_addr *prefix, unsigned char prefixlen, const struct in6_addr *address, unsigned char address_prefixlen);`
  - `in_addr_prefix_covers_full` (function, line 156) `int in_addr_prefix_covers_full(int family, const union in_addr_union *prefix, unsigned char prefixlen, const union in_addr_union *address, unsigned char address_prefixlen);`
  - `in_addr_parse_prefixlen` (function, line 166) `int in_addr_parse_prefixlen(int family, const char *p, unsigned char *ret);`
  - `in_addr_prefix_from_string` (function, line 167) `int in_addr_prefix_from_string(const char *p, int family, union in_addr_union *ret_prefix, unsigned char *ret_prefixlen);`
  - `in_addr_prefix_from_string_auto_full` (function, line 174) `int in_addr_prefix_from_string_auto_full(const char *p, InAddrPrefixLenMode mode, int *ret_family, union in_addr_union *ret_prefix, unsigned char *ret_prefixlen);`
  - `in_addr_hash_func` (function, line 201) `void in_addr_hash_func(const union in_addr_union *u, int family, struct siphash *state);`
  - `in_addr_data_hash_func` (function, line 202) `void in_addr_data_hash_func(const struct in_addr_data *a, struct siphash *state);`
  - `in_addr_data_compare_func` (function, line 203) `int in_addr_data_compare_func(const struct in_addr_data *x, const struct in_addr_data *y);`
  - `in6_addr_hash_func` (function, line 204) `void in6_addr_hash_func(const struct in6_addr *addr, struct siphash *state);`
  - `in6_addr_compare_func` (function, line 205) `int in6_addr_compare_func(const struct in6_addr *a, const struct in6_addr *b);`
  - `in_addr_data_hash_ops` (variable, line 207) `extern const struct hash_ops in_addr_data_hash_ops;`
  - `in_addr_data_hash_ops_free` (variable, line 208) `extern const struct hash_ops in_addr_data_hash_ops_free;`
  - `in6_addr_hash_ops` (variable, line 209) `extern const struct hash_ops in6_addr_hash_ops;`
  - `in6_addr_hash_ops_free` (variable, line 210) `extern const struct hash_ops in6_addr_hash_ops_free;`
  - `IN_ADDR_MAX` (macro, line 98) `#define IN_ADDR_MAX`
  - `IN_ADDR_TO_STRING` (macro, line 99) `#define IN_ADDR_TO_STRING(family, addr)`
  - `IN4_ADDR_TO_STRING` (macro, line 100) `#define IN4_ADDR_TO_STRING(addr)`
  - `IN6_ADDR_TO_STRING` (macro, line 101) `#define IN6_ADDR_TO_STRING(addr)`
  - `PREFIX_SUFFIX_MAX` (macro, line 127) `#define PREFIX_SUFFIX_MAX`
  - `IN_ADDR_PREFIX_TO_STRING` (macro, line 128) `#define IN_ADDR_PREFIX_TO_STRING(family, addr, prefixlen)`
  - `IN4_ADDR_PREFIX_TO_STRING` (macro, line 130) `#define IN4_ADDR_PREFIX_TO_STRING(addr, prefixlen)`
  - `IN6_ADDR_PREFIX_TO_STRING` (macro, line 132) `#define IN6_ADDR_PREFIX_TO_STRING(addr, prefixlen)`
  - `FAMILY_ADDRESS_SIZE_SAFE` (macro, line 190) `#define FAMILY_ADDRESS_SIZE_SAFE(f)`
  - `IN_ADDR_NULL` (macro, line 199) `#define IN_ADDR_NULL`
  - `IPV4_ADDRESS_FMT_STR` (macro, line 222) `#define IPV4_ADDRESS_FMT_STR`
  - `IPV4_ADDRESS_FMT_VAL` (macro, line 223) `#define IPV4_ADDRESS_FMT_VAL(address)`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/netinet/in.h`
- Imported by: `src/basic/ether-addr-util.c`, `src/basic/in-addr-util.c`, `src/basic/socket-util.c`, `src/core/socket.c`, `src/fstab-generator/fstab-generator.c`, `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-acd.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/libsystemd-network/test-ipv4ll-manual.c`, `src/libsystemd-network/test-ipv4ll.c`, `src/libsystemd-network/test-ndisc-ra.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-netlink/netlink-message-rtnl.c`, `src/libsystemd/sd-netlink/netlink-util.h`, `src/machine/machine-dbus.c`, `src/machine/machinectl.c`, `src/network/generator/network-generator.h`, `src/network/netdev/bond.c`, `src/network/netdev/fou-tunnel.h`, `src/network/netdev/geneve.h`, `src/network/netdev/l2tp-tunnel.h`, `src/network/netdev/vxlan.c`, `src/network/netdev/vxlan.h`, `src/network/netdev/wireguard.h`, `src/network/networkctl-address-label.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.h`, `src/network/networkd-address-pool.h`, `src/network/networkd-address.h`, `src/network/networkd-bridge-fdb.h`, `src/network/networkd-bridge-mdb.h`, `src/network/networkd-dhcp-common.h`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-neighbor.h`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.h`, `src/network/networkd-route-nexthop.h`, `src/network/networkd-route.h`, `src/network/networkd-wwan.h`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn.c`, `src/nss-myhostname/nss-myhostname.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-resolve/nss-resolve.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stub.h`, `src/resolve/resolved-etc-hosts.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dns-question.c`, `src/shared/bus-message-util.c`, `src/shared/bus-unit-util.c`, `src/shared/dns-configuration.c`, `src/shared/dns-configuration.h`, `src/shared/dns-domain.c`, `src/shared/dns-packet.h`, `src/shared/firewall-util.c`, `src/shared/format-table.c`, `src/shared/in-addr-prefix-util.h`, `src/shared/local-addresses.h`, `src/shared/resolve-util.c`, `src/shared/socket-netlink.h`, `src/systemctl/systemctl-show.c`, `src/test/test-dns-domain.c`, `src/test/test-firewall-util.c`, `src/test/test-in-addr-util.c`, `src/test/test-local-addresses.c`, `src/test/test-nft-set.c`, `src/test/test-nss-hosts.c`, `src/test/test-socket-util.c`, `src/test/test-utmp.c`, `src/timedate/timedatectl.c`, `src/timesync/timesyncd-bus.c`

## src/basic/initrd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `in_initrd` (function, line 12) `bool in_initrd(void)`
  - `in_initrd_force` (function, line 38) `void in_initrd_force(bool value)`
- Depends on: `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`

## src/basic/initrd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_initrd` (function, line 6) `bool in_initrd(void);`
  - `in_initrd_force` (function, line 7) `void in_initrd_force(bool value);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/initrd-util.c`, `src/basic/proc-cmdline.c`, `src/bless-boot/bless-boot-generator.c`, `src/core/dbus-manager.c`, `src/core/import-creds.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/selinux-setup.c`, `src/debug-generator/debug-generator.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`, `src/import/import-generator.c`, `src/journal/journald-config.c`, `src/journal/journald-manager.c`, `src/network/networkd-manager.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/shared/bpf-dlopen.c`, `src/shared/condition.c`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/hostname-setup.c`, `src/shared/killall.c`, `src/shared/machine-id-setup.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shutdown/shutdown.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-switch-root.c`, `src/test/test-proc-cmdline.c`, `src/test/test-unit-file.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-dissect_image.c`, `src/validatefs/validatefs.c`

## src/basic/inotify-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inotify_event_next` (function, line 8) `bool inotify_event_next(
                union inotify_event_buffer *buffer,
                size...`
  - `inotify_add_watch_fd` (function, line 45) `int inotify_add_watch_fd(int fd, int what, uint32_t mask)`
  - `inotify_add_watch_and_warn` (function, line 63) `int inotify_add_watch_and_warn(int fd, const char *pathname, uint32_t mask)`
- Depends on: `src/basic/fd-util.h`, `src/basic/inotify-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`

## src/basic/inotify-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `inotify_event_buffer` (union, line 22)
  - `inotify_event_next` (function, line 27) `bool inotify_event_next( union inotify_event_buffer *buffer, size_t size, struct inotify_event **iterator, int log_level);`
  - `inotify_add_watch_fd` (function, line 33) `int inotify_add_watch_fd(int fd, int what, uint32_t mask);`
  - `inotify_add_watch_and_warn` (function, line 34) `int inotify_add_watch_and_warn(int fd, const char *pathname, uint32_t mask);`
  - `INOTIFY_EVENT_MAX` (macro, line 9) `#define INOTIFY_EVENT_MAX`
  - `FOREACH_INOTIFY_EVENT_FULL` (macro, line 12) `#define FOREACH_INOTIFY_EVENT_FULL(e, buffer, sz, log_level)`
  - `FOREACH_INOTIFY_EVENT` (macro, line 16) `#define FOREACH_INOTIFY_EVENT(e, buffer, sz)`
  - `FOREACH_INOTIFY_EVENT_WARN` (macro, line 19) `#define FOREACH_INOTIFY_EVENT_WARN(e, buffer, sz)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/inotify-util.c`, `src/basic/terminal-util.c`, `src/core/cgroup.c`, `src/core/manager.c`, `src/core/path.c`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-network/sd-network.c`, `src/shared/ask-password-api.c`, `src/timesync/wait-sync.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-watch.c`

## src/basic/io-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `flush_fd` (function, line 13) `int flush_fd(int fd)`
  - `loop_read` (function, line 52) `ssize_t loop_read(int fd, void *buf, size_t nbytes, bool do_poll)`
  - `loop_read_exact` (function, line 98) `int loop_read_exact(int fd, void *buf, size_t nbytes, bool do_poll)`
  - `loop_write_full` (function, line 110) `int loop_write_full(int fd, const void *buf, size_t nbytes, usec_t timeout)`
  - `pipe_eof` (function, line 181) `int pipe_eof(int fd)`
  - `ppoll_usec_full` (function, line 191) `int ppoll_usec_full(struct pollfd *fds, size_t n_fds, usec_t timeout, const sigset_t *ss)`
  - `fd_wait_for_event` (function, line 231) `int fd_wait_for_event(int fd, int event, usec_t timeout)`
  - `nul_length` (function, line 248) `static size_t nul_length(const uint8_t *p, size_t sz)`
  - `sparse_write` (function, line 263) `ssize_t sparse_write(int fd, const void *p, size_t sz, size_t run_length)`
  - `read` (function, line 75) `* via read() */ (void) fd_wait_for_event(fd, POLLIN, USEC_INFINITY);`
  - `ppoll_usec` (function, line 239) `* ppoll_usec() above! ⚠️ ⚠️ ⚠️ */ r = ppoll_usec(&pollfd, 1, timeout);`
- Depends on: `src/basic/errno-util.h`, `src/basic/io-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`

## src/basic/io-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `loop_write` (function, line 12) `static inline int loop_write(int fd, const void *buf, size_t nbytes)`
  - `FILE_SIZE_VALID` (function, line 27) `static inline bool FILE_SIZE_VALID(uint64_t l)`
  - `FILE_SIZE_VALID_OR_INFINITY` (function, line 34) `static inline bool FILE_SIZE_VALID_OR_INFINITY(uint64_t l)`
  - `flush_fd` (function, line 6) `int flush_fd(int fd);`
  - `loop_read` (function, line 8) `ssize_t loop_read(int fd, void *buf, size_t nbytes, bool do_poll);`
  - `loop_read_exact` (function, line 9) `int loop_read_exact(int fd, void *buf, size_t nbytes, bool do_poll);`
  - `loop_write_full` (function, line 11) `int loop_write_full(int fd, const void *buf, size_t nbytes, usec_t timeout) _nonnull_if_nonzero_(2, 3);`
  - `pipe_eof` (function, line 16) `int pipe_eof(int fd);`
  - `ppoll_usec_full` (function, line 18) `int ppoll_usec_full(struct pollfd *fds, size_t n_fds, usec_t timeout, const sigset_t *ss) _nonnull_if_nonzero_(1, 2);`
  - `fd_wait_for_event` (function, line 23) `int fd_wait_for_event(int fd, int event, usec_t timeout);`
  - `sparse_write` (function, line 25) `ssize_t sparse_write(int fd, const void *p, size_t sz, size_t run_length);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/compress.c`, `src/basic/efivars.c`, `src/basic/fileio.c`, `src/basic/io-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/random-util.c`, `src/basic/socket-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/automount.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/socket.c`, `src/coredump/coredump-submit.c`, `src/home/homework-luks.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull.c`, `src/journal/bsod.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journald-sync.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libudev/libudev-monitor.c`, `src/libudev/libudev-queue.c`, `src/login/logind-inhibit.c`, `src/login/pam_systemd.c`, `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machined-dbus.c`, `src/mountfsd/mountwork.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolved-manager.c`, `src/rfkill/rfkill.c`, `src/sbsign/sbsign.c`, `src/shared/ask-password-api.c`, `src/shared/barrier.c`, `src/shared/creds-util.c`, `src/shared/dissect-image.c`, `src/shared/elf-util.c`, `src/shared/hostname-setup.c`, `src/shared/machine-id-setup.c`, `src/shared/pager.c`, `src/shared/plymouth-util.c`, `src/shared/polkit-agent.c`, `src/shared/ptyfwd.c`, `src/shared/tpm2-util.c`, `src/shared/wall.c`, `src/sleep/sleep.c`, `src/ssh-generator/ssh-proxy.c`, `src/stdio-bridge/stdio-bridge.c`, `src/test/test-copy.c`, `src/test/test-io-util.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-manager.c`, `src/userdb/userdbctl.c`, `src/userdb/userwork.c`, `src/vconsole/vconsole-setup.c`

## src/basic/iovec-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovec_total_size` (function, line 19) `size_t iovec_total_size(const struct iovec *iovec, size_t n)`
  - `iovec_increment` (function, line 30) `bool iovec_increment(struct iovec *iovec, size_t n, size_t k)`
  - `FOREACH_ARRAY` (function, line 36) `FOREACH_ARRAY(j, iovec, n)`
  - `iovec_make_string` (function, line 55) `struct iovec* iovec_make_string(struct iovec *iovec, const char *s)`
  - `iovec_done_erase` (function, line 62) `void iovec_done_erase(struct iovec *iovec)`
  - `set_iovec_string_field` (function, line 69) `char* set_iovec_string_field(struct iovec *iovec, size_t *n_iovec, const char *field, const char ...`
  - `set_iovec_string_field_free` (function, line 81) `char* set_iovec_string_field_free(struct iovec *iovec, size_t *n_iovec, const char *field, char *...`
  - `iovec_array_free` (function, line 92) `void iovec_array_free(struct iovec *iovec, size_t n_iovec)`
  - `iovec_memcmp` (function, line 101) `int iovec_memcmp(const struct iovec *a, const struct iovec *b)`
  - `iovec_memdup` (function, line 112) `struct iovec* iovec_memdup(const struct iovec *source, struct iovec *ret)`
  - `iovec_append` (function, line 128) `struct iovec* iovec_append(struct iovec *iovec, const struct iovec *append)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/iovec-util.h`, `src/basic/string-util.h`

## src/basic/iovec-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec_make_string` (function, line 19) `*iovec_make_string(&(struct iovec)`
  - `iovec_total_size` (function, line 12) `size_t iovec_total_size(const struct iovec *iovec, size_t n) _nonnull_if_nonzero_(1, 2);`
  - `iovec_increment` (function, line 14) `bool iovec_increment(struct iovec *iovec, size_t n, size_t k) _nonnull_if_nonzero_(1, 2);`
  - `iovec_done_erase` (function, line 33) `void iovec_done_erase(struct iovec *iovec);`
  - `set_iovec_string_field` (function, line 35) `char* set_iovec_string_field(struct iovec *iovec, size_t *n_iovec, const char *field, const char *value);`
  - `set_iovec_string_field_free` (function, line 36) `char* set_iovec_string_field_free(struct iovec *iovec, size_t *n_iovec, const char *field, char *value);`
  - `iovec_array_free` (function, line 38) `void iovec_array_free(struct iovec *iovec, size_t n_iovec) _nonnull_if_nonzero_(1, 2);`
  - `iovec_memdup` (function, line 42) `struct iovec* iovec_memdup(const struct iovec *source, struct iovec *ret);`
  - `iovec_append` (function, line 44) `struct iovec* iovec_append(struct iovec *iovec, const struct iovec *append);`
  - `iovec_nul_byte` (variable, line 9) `extern const struct iovec iovec_nul_byte;`
  - `iovec_empty` (variable, line 10) `extern const struct iovec iovec_empty;`
  - `IOVEC_MAKE_STRING` (macro, line 18) `#define IOVEC_MAKE_STRING(s)`
  - `CONST_IOVEC_MAKE_STRING` (macro, line 21) `#define CONST_IOVEC_MAKE_STRING(s)`
  - `IOVEC_MAKE_BYTE` (macro, line 27) `#define IOVEC_MAKE_BYTE(c)`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/iovec-util-fundamental.h`
- Imported by: `src/basic/fileio.c`, `src/basic/iovec-util.c`, `src/basic/iovec-wrapper.c`, `src/basic/log-context.c`, `src/basic/log.c`, `src/basic/process-util.c`, `src/basic/random-util.c`, `src/core/dbus-execute.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/load-fragment.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/show-status.c`, `src/core/unit.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-send.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup-pkcs11.c`, `src/fuzz/fuzz-varlink.c`, `src/home/homectl-fido2.c`, `src/import/pull.c`, `src/journal/journald-audit.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-netlink/netlink-message-nfnl.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/mountfsd/mountwork.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-serialize.c`, `src/portable/portable.c`, `src/pstore/pstore.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-resolved-dummy-server.c`, `src/shared/ask-password-api.c`, `src/shared/cryptsetup-fido2.c`, `src/shared/dissect-image.c`, `src/shared/dissect-image.h`, `src/shared/dns-configuration.c`, `src/shared/fido2-util.c`, `src/shared/libaudit-util.c`, `src/shared/libfido2-util.c`, `src/shared/machine-credential.c`, `src/shared/openssl-util.h`, `src/shared/pcrextend-util.c`, `src/shared/tar-util.c`, `src/ssh-generator/ssh-proxy.c`, `src/sysupdate/sysupdate-resource.c`, `src/test/test-creds.c`, `src/test/test-fileio.c`, `src/test/test-iovec-util.c`, `src/test/test-json.c`, `src/test/test-log.c`, `src/test/test-pkcs7-util.c`, `src/test/test-socket-util.c`, `src/test/test-tmpfile-util.c`, `src/udev/udev-ctrl.c`

## src/basic/iovec-wrapper.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovw_new` (function, line 10) `struct iovec_wrapper *iovw_new(void)`
  - `iovw_done` (function, line 14) `void iovw_done(struct iovec_wrapper *iovw)`
  - `iovw_done_free` (function, line 21) `void iovw_done_free(struct iovec_wrapper *iovw)`
  - `iovw_free_free` (function, line 30) `struct iovec_wrapper *iovw_free_free(struct iovec_wrapper *iovw)`
  - `iovw_free` (function, line 38) `struct iovec_wrapper *iovw_free(struct iovec_wrapper *iovw)`
  - `iovw_put` (function, line 46) `int iovw_put(struct iovec_wrapper *iovw, void *data, size_t len)`
  - `iovw_put_string_field_full` (function, line 64) `int iovw_put_string_field_full(struct iovec_wrapper *iovw, bool replace, const char *field, const...`
  - `iovw_put_string_fieldf_full` (function, line 89) `int iovw_put_string_fieldf_full(struct iovec_wrapper *iovw, bool replace, const char *field, cons...`
  - `iovw_put_string_field_free` (function, line 105) `int iovw_put_string_field_free(struct iovec_wrapper *iovw, const char *field, char *value)`
  - `iovw_rebase` (function, line 111) `void iovw_rebase(struct iovec_wrapper *iovw, void *old, void *new)`
  - `FOREACH_ARRAY` (function, line 114) `FOREACH_ARRAY(i, iovw->iovec, iovw->count)`
  - `iovw_size` (function, line 120) `size_t iovw_size(const struct iovec_wrapper *iovw)`
  - `iovw_append` (function, line 127) `int iovw_append(struct iovec_wrapper *target, const struct iovec_wrapper *source)`
  - `FOREACH_ARRAY` (function, line 140) `FOREACH_ARRAY(iovec, source->iovec, source->count)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/iovec-util.h`, `src/basic/iovec-wrapper.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`

## src/basic/iovec-wrapper.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec_wrapper` (struct, line 6)
  - `iovw_consume` (function, line 21) `static inline int iovw_consume(struct iovec_wrapper *iovw, void *data, size_t len)`
  - `iovw_isempty` (function, line 32) `static inline bool iovw_isempty(const struct iovec_wrapper *iovw)`
  - `iovw_put_string_field` (function, line 37) `static inline int iovw_put_string_field(struct iovec_wrapper *iovw, const char *field, const char...`
  - `iovw_replace_string_field` (function, line 40) `static inline int iovw_replace_string_field(struct iovec_wrapper *iovw, const char *field, const ...`
  - `iovw_new` (function, line 11) `struct iovec_wrapper *iovw_new(void);`
  - `iovw_free` (function, line 12) `struct iovec_wrapper *iovw_free(struct iovec_wrapper *iovw);`
  - `iovw_free_free` (function, line 13) `struct iovec_wrapper *iovw_free_free(struct iovec_wrapper *iovw);`
  - `iovw_done_free` (function, line 17) `void iovw_done_free(struct iovec_wrapper *iovw);`
  - `iovw_done` (function, line 18) `void iovw_done(struct iovec_wrapper *iovw);`
  - `iovw_put` (function, line 20) `int iovw_put(struct iovec_wrapper *iovw, void *data, size_t len);`
  - `iovw_put_string_field_full` (function, line 36) `int iovw_put_string_field_full(struct iovec_wrapper *iovw, bool replace, const char *field, const char *value);`
  - `iovw_put_string_fieldf_full` (function, line 43) `int iovw_put_string_fieldf_full(struct iovec_wrapper *iovw, bool replace, const char *field, const char *format, ...) _printf_(4, 5);`
  - `iovw_put_string_field_free` (function, line 46) `int iovw_put_string_field_free(struct iovec_wrapper *iovw, const char *field, char *value);`
  - `iovw_rebase` (function, line 47) `void iovw_rebase(struct iovec_wrapper *iovw, void *old, void *new);`
  - `iovw_size` (function, line 48) `size_t iovw_size(const struct iovec_wrapper *iovw);`
  - `iovw_append` (function, line 49) `int iovw_append(struct iovec_wrapper *target, const struct iovec_wrapper *source);`
  - `iovw_put_string_fieldf` (macro, line 44) `#define iovw_put_string_fieldf(iovw, ...)`
  - `iovw_replace_string_fieldf` (macro, line 45) `#define iovw_replace_string_fieldf(iovw, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/iovec-wrapper.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-context.h`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/shared/journal-importer.h`, `src/test/test-log.c`

## src/basic/iterator.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Iterator` (struct, line 9)
  - `_IDX_ITERATOR_FIRST` (macro, line 19) `#define _IDX_ITERATOR_FIRST`
  - `ITERATOR_FIRST` (macro, line 20) `#define ITERATOR_FIRST`
  - `ITERATOR_IS_FIRST` (macro, line 21) `#define ITERATOR_IS_FIRST(i)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/hashmap.h`, `src/core/unit.h`, `src/libsystemd-network/ndisc-router-internal.h`, `src/libsystemd/sd-device/device-internal.h`, `src/libsystemd/sd-hwdb/hwdb-internal.h`, `src/shared/bitmap.h`, `src/shared/fdset.h`

## src/basic/keyring-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `keyring_read` (function, line 7) `int keyring_read(key_serial_t serial, void **ret, size_t *ret_size)`
  - `keyring_describe` (function, line 37) `int keyring_describe(key_serial_t serial, char **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/keyring-util.h`, `src/basic/log.h`

## src/basic/keyring-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `keyring_read` (function, line 11) `int keyring_read(key_serial_t serial, void **ret, size_t *ret_size);`
  - `keyring_describe` (function, line 12) `int keyring_describe(key_serial_t serial, char **ret);`
  - `TAKE_KEY_SERIAL` (macro, line 9) `#define TAKE_KEY_SERIAL(key_serial)`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/sys/keyctl.h`
- Imported by: `src/basic/keyring-util.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-password-cache.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/login/pam_systemd_loadkey.c`, `src/shared/ask-password-api.c`

## src/basic/label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `label_ops_set` (function, line 7) `int label_ops_set(const LabelOps *ops)`
  - `label_ops_reset` (function, line 17) `void label_ops_reset(void)`
  - `label_ops_pre` (function, line 21) `int label_ops_pre(int dir_fd, const char *path, mode_t mode)`
  - `label_ops_post` (function, line 28) `int label_ops_post(int dir_fd, const char *path, bool created)`
- Depends on: `src/basic/label.h`

## src/basic/label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LabelOps` (struct, line 6)
  - `label_ops_set` (function, line 11) `int label_ops_set(const LabelOps *label_ops);`
  - `label_ops_reset` (function, line 12) `void label_ops_reset(void);`
  - `label_ops_pre` (function, line 14) `int label_ops_pre(int dir_fd, const char *path, mode_t mode);`
  - `label_ops_post` (function, line 15) `int label_ops_post(int dir_fd, const char *path, bool created);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/env-file.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/label.c`, `src/shared/label-util.h`, `src/shared/selinux-util.c`, `src/shared/selinux-util.c`, `src/shared/selinux-util.h`, `src/shared/smack-util.c`, `src/test/test-label.c`

## src/basic/limits-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `physical_memory` (function, line 14) `uint64_t physical_memory(void)`
  - `physical_memory_scale` (function, line 68) `uint64_t physical_memory_scale(uint64_t v, uint64_t max)`
  - `system_tasks_max` (function, line 100) `uint64_t system_tasks_max(void)`
  - `system_tasks_max_scale` (function, line 157) `uint64_t system_tasks_max_scale(uint64_t v, uint64_t max)`
  - `size` (function, line 80) `* the result is a multiple of the page size (rounds down). */ ps = page_size();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/cgroup-util.h`, `src/basic/limits-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`

## src/basic/limits-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `physical_memory` (function, line 6) `uint64_t physical_memory(void);`
  - `physical_memory_scale` (function, line 7) `uint64_t physical_memory_scale(uint64_t v, uint64_t max);`
  - `system_tasks_max` (function, line 9) `uint64_t system_tasks_max(void);`
  - `system_tasks_max_scale` (function, line 10) `uint64_t system_tasks_max_scale(uint64_t v, uint64_t max);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/limits-util.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/login/logind-core.c`, `src/login/logind-user.c`, `src/login/user-runtime-dir.c`, `src/shared/condition.c`, `src/test/test-condition.c`, `src/test/test-limits-util.c`, `src/udev/udev-config.c`

## src/basic/list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `hashmap_get` (function, line 140) `* hashmap_get(). In that case, you need to explicitly cast the result. */ #define LIST_FOREACH_WITH_NEXT(name,i,n,head) \ for (typeof(*(head)) *n, *i = (head);`
  - `LIST_HEAD` (macro, line 8) `#define LIST_HEAD(t,name)`
  - `LIST_FIELDS` (macro, line 12) `#define LIST_FIELDS(t,name)`
  - `LIST_HEAD_INIT` (macro, line 16) `#define LIST_HEAD_INIT(head)`
  - `LIST_INIT` (macro, line 22) `#define LIST_INIT(name,item)`
  - `LIST_PREPEND` (macro, line 30) `#define LIST_PREPEND(name,head,item)`
  - `LIST_APPEND` (macro, line 42) `#define LIST_APPEND(name,head,item)`
  - `LIST_REMOVE` (macro, line 50) `#define LIST_REMOVE(name,head,item)`
  - `LIST_FIND_HEAD` (macro, line 67) `#define LIST_FIND_HEAD(name,item)`
  - `LIST_FIND_TAIL` (macro, line 76) `#define LIST_FIND_TAIL(name,item)`
  - `LIST_INSERT_AFTER` (macro, line 85) `#define LIST_INSERT_AFTER(name,head,a,b)`
  - `LIST_INSERT_BEFORE` (macro, line 104) `#define LIST_INSERT_BEFORE(name,head,a,b)`
  - `LIST_JUST_US` (macro, line 132) `#define LIST_JUST_US(name, item)`
  - `LIST_FOREACH_WITH_NEXT` (macro, line 141) `#define LIST_FOREACH_WITH_NEXT(name,i,n,head)`
  - `LIST_FOREACH` (macro, line 144) `#define LIST_FOREACH(name,i,head)`
  - `_LIST_FOREACH_WITH_PREV` (macro, line 147) `#define _LIST_FOREACH_WITH_PREV(name,i,p,start)`
  - `LIST_FOREACH_BACKWARDS` (macro, line 150) `#define LIST_FOREACH_BACKWARDS(name,i,start)`
  - `LIST_FOREACH_OTHERS` (macro, line 154) `#define LIST_FOREACH_OTHERS(name,i,p)`
  - `LIST_LOOP_BUT_ONE` (macro, line 167) `#define LIST_LOOP_BUT_ONE(name,i,head,p)`
  - `LIST_JOIN` (macro, line 173) `#define LIST_JOIN(name,a,b)`
  - `LIST_POP` (macro, line 188) `#define LIST_POP(name, a)`
  - `LIST_CLEAR` (macro, line 197) `#define LIST_CLEAR(name, head, free_func)`
  - `_LIST_CLEAR` (macro, line 201) `#define _LIST_CLEAR(name, head, free_func, elem)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/hashmap.c`, `src/basic/log-context.h`, `src/basic/log.c`, `src/core/cgroup.h`, `src/core/dbus-path.c`, `src/core/execute.h`, `src/core/job.h`, `src/core/socket.h`, `src/core/unit.h`, `src/journal/journald-manager.h`, `src/journal/journald-stream.h`, `src/journal/journald-sync.h`, `src/libsystemd-network/dhcp-lease-internal.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-netlink/netlink-internal.h`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-internal.h`, `src/libudev/libudev-list.c`, `src/login/logind-device.h`, `src/login/logind-seat.h`, `src/login/logind-session-device.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/logind.h`, `src/machine/machine.h`, `src/machine/machined.h`, `src/machine/operation.h`, `src/network/generator/network-generator.h`, `src/network/netdev/netdev.h`, `src/network/netdev/wireguard.h`, `src/nspawn/nspawn-expose-ports.h`, `src/pcrlock/pcrlock.c`, `src/portable/portabled-operation.h`, `src/portable/portabled.h`, `src/repart/repart.c`, `src/resolve/resolved-dns-delegate.h`, `src/resolve/resolved-dns-query.h`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-dns-search-domain.h`, `src/resolve/resolved-dns-server.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-transaction.h`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dns-zone.h`, `src/resolve/resolved-dnssd.h`, `src/resolve/resolved-link.h`, `src/resolve/resolved-manager.h`, `src/resolve/resolved-socket-graveyard.h`, `src/resolve/test-dns-packet-append.c`, `src/rfkill/rfkill.c`, `src/shared/bus-polkit.c`, `src/shared/bus-unit-procs.c`, `src/shared/condition.c`, `src/shared/condition.h`, `src/shared/dns-rr.h`, `src/shared/open-file.h`, `src/shutdown/detach-dm.c`, `src/shutdown/detach-loopback.c`, `src/shutdown/detach-md.c`, `src/shutdown/detach-swap.c`, `src/shutdown/detach-swap.h`, `src/shutdown/umount.h`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-pattern.c`, `src/test/test-list.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-manager.h`, `src/timesync/timesyncd-server.h`, `src/udev/net/link-config.h`, `src/udev/udev-manager.c`, `src/udev/udev-manager.h`, `src/udev/udev-rules.c`

## src/basic/locale-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `locarhead` (struct, line 71)
  - `namehashent` (struct, line 93)
  - `normalize_locale` (function, line 24) `static char* normalize_locale(const char *name)`
  - `get_locale_dir` (function, line 58) `static const char* get_locale_dir(void)`
  - `add_locales_from_archive` (function, line 68) `static int add_locales_from_archive(Set *locales)`
  - `add_locales_from_libdir` (function, line 172) `static int add_locales_from_libdir(Set *locales)`
  - `FOREACH_DIRENT` (function, line 182) `FOREACH_DIRENT(de, dir, return -errno)`
  - `add_locales_for_musl` (function, line 202) `static int add_locales_for_musl(Set *locales)`
  - `FOREACH_DIRENT` (function, line 211) `FOREACH_DIRENT(de, dir, return -errno)`
  - `get_locales` (function, line 228) `int get_locales(char ***ret)`
  - `SET_FOREACH` (function, line 251) `SET_FOREACH(locale, locales)`
  - `locale_is_valid` (function, line 286) `bool locale_is_valid(const char *name)`
  - `locale_is_installed` (function, line 309) `int locale_is_installed(const char *name)`
  - `is_locale_utf8_impl` (function, line 337) `static bool is_locale_utf8_impl(void)`
  - `is_locale_utf8` (function, line 372) `bool is_locale_utf8(void)`
  - `locale_variables_free` (function, line 381) `void locale_variables_free(char *l[_VARIABLE_LC_MAX])`
  - `locale_variables_simplify` (function, line 385) `void locale_variables_simplify(char *l[_VARIABLE_LC_MAX])`
- Depends on: `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/set.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mman.h`

## src/basic/locale-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LocaleVariable` (enum, line 8)
  - `freelocalep` (function, line 41) `static inline void freelocalep(locale_t *p)`
  - `locale_variables_freep` (function, line 49) `static inline void locale_variables_freep(char*(*l)[_VARIABLE_LC_MAX])`
  - `get_locales` (function, line 30) `int get_locales(char ***ret);`
  - `locale_is_valid` (function, line 31) `bool locale_is_valid(const char *name);`
  - `locale_is_installed` (function, line 32) `int locale_is_installed(const char *name);`
  - `is_locale_utf8` (function, line 37) `bool is_locale_utf8(void);`
  - `locale_variables_free` (function, line 48) `void locale_variables_free(char* l[_VARIABLE_LC_MAX]);`
  - `locale_variables_simplify` (function, line 52) `void locale_variables_simplify(char *l[_VARIABLE_LC_MAX]);`
  - `_` (macro, line 34) `#define _(String)`
  - `N_` (macro, line 35) `#define N_(String)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/glyph-util.c`, `src/basic/locale-util.c`, `src/basic/parse-util.c`, `src/basic/process-util.c`, `src/basic/string-util.c`, `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/firstboot/firstboot.c`, `src/home/homectl.c`, `src/home/pam_systemd_home.c`, `src/login/pam_systemd.c`, `src/shared/locale-setup.h`, `src/shared/logs-show.c`, `src/shared/pager.c`, `src/shared/qrcode-util.c`, `src/shared/user-record.c`, `src/test/test-locale-util.c`, `src/test/test-parse-util.c`, `src/test/test-string-util.c`, `src/test/test-tables.c`, `src/vconsole/vconsole-setup.c`

## src/basic/lock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `make_lock_file_at` (function, line 23) `int make_lock_file_at(int dir_fd, const char *p, int operation, LockFile *ret)`
  - `make_lock_file_for` (function, line 65) `int make_lock_file_for(const char *p, int operation, LockFile *ret)`
  - `release_lock_file` (function, line 86) `void release_lock_file(LockFile *f)`
  - `fcntl_lock` (function, line 112) `static int fcntl_lock(int fd, int operation, bool ofd)`
  - `posix_lock` (function, line 156) `int posix_lock(int fd, int operation)`
  - `unposix_lock` (function, line 160) `int unposix_lock(int fd, int operation)`
  - `posix_unlockpp` (function, line 164) `void posix_unlockpp(int **fd)`
  - `unposix_unlockpp` (function, line 174) `void unposix_unlockpp(int **fd)`
  - `lock_generic` (function, line 184) `int lock_generic(int fd, LockType type, int operation)`
  - `lock_generic_with_timeout` (function, line 201) `int lock_generic_with_timeout(int fd, LockType type, int operation, usec_t timeout)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/lock-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/override/signal.h`

## src/basic/lock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LockFile` (struct, line 9)
  - `LockType` (enum, line 39)
  - `dir_fd` (type_alias, line 8) `typedef struct LockFile { int dir_fd;`
  - `make_lock_file` (function, line 17) `static inline int make_lock_file(const char *p, int operation, LockFile *ret)`
  - `make_lock_file_at` (function, line 16) `int make_lock_file_at(int dir_fd, const char *p, int operation, LockFile *ret);`
  - `make_lock_file_for` (function, line 20) `int make_lock_file_for(const char *p, int operation, LockFile *ret);`
  - `release_lock_file` (function, line 21) `void release_lock_file(LockFile *f);`
  - `posix_lock` (function, line 26) `int posix_lock(int fd, int operation);`
  - `posix_unlockpp` (function, line 27) `void posix_unlockpp(int **fd);`
  - `unposix_unlockpp` (function, line 34) `void unposix_unlockpp(int **fd);`
  - `lock_generic` (function, line 46) `int lock_generic(int fd, LockType type, int operation);`
  - `lock_generic_with_timeout` (function, line 48) `int lock_generic_with_timeout(int fd, LockType type, int operation, usec_t timeout);`
  - `LOCK_FILE_INIT` (macro, line 23) `#define LOCK_FILE_INIT`
  - `CLEANUP_POSIX_UNLOCK` (macro, line 29) `#define CLEANUP_POSIX_UNLOCK(fd)`
  - `CLEANUP_UNPOSIX_UNLOCK` (macro, line 36) `#define CLEANUP_UNPOSIX_UNLOCK(fd)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/fs-util.c`, `src/basic/fs-util.h`, `src/basic/lock-util.c`, `src/basic/user-util.c`, `src/core/dynamic-user.c`, `src/core/namespace.c`, `src/firstboot/firstboot.c`, `src/nspawn/nspawn-network.c`, `src/shared/discover-image.c`, `src/test/test-lock-util.c`, `src/udev/udevadm-lock.c`

## src/basic/log-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_context_enabled` (function, line 17) `bool log_context_enabled(void)`
  - `log_context_attach` (function, line 35) `static LogContext* log_context_attach(LogContext *c)`
  - `log_context_detach` (function, line 45) `static LogContext* log_context_detach(LogContext *c)`
  - `log_context_new` (function, line 58) `LogContext* log_context_new(const char *key, const char *value)`
  - `log_context_new_strv` (function, line 82) `LogContext* log_context_new_strv(char **fields, bool owned)`
  - `LIST_FOREACH` (function, line 86) `LIST_FOREACH(ll, i, _log_context)
                if (i->fields == fields)`
  - `log_context_new_iov` (function, line 105) `LogContext* log_context_new_iov(struct iovec *input_iovec, size_t n_input_iovec, bool owned)`
  - `LIST_FOREACH` (function, line 109) `LIST_FOREACH(ll, i, _log_context)
                if (i->input_iovec == input_iovec && i->n_input...`
  - `log_context_free` (function, line 129) `static LogContext* log_context_free(LogContext *c)`
  - `log_context_new_strv_consume` (function, line 147) `LogContext* log_context_new_strv_consume(char **fields)`
  - `log_context_new_iov_consume` (function, line 155) `LogContext* log_context_new_iov_consume(struct iovec *input_iovec, size_t n_input_iovec)`
  - `log_context_head` (function, line 163) `LogContext* log_context_head(void)`
  - `log_context_num_contexts` (function, line 167) `size_t log_context_num_contexts(void)`
  - `log_context_num_fields` (function, line 176) `size_t log_context_num_fields(void)`
  - `_reset_log_level` (function, line 180) `void _reset_log_level(int *saved_log_level)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/iovec-util.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`

## src/basic/log-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogContext` (struct, line 35)
  - `n_ref` (type_alias, line 34) `typedef struct LogContext { unsigned n_ref;`
  - `LOG_CONTEXT_PUSH` (function, line 11) `*
 * LOG_CONTEXT_PUSH() will add the provided field to the log context and will remove it again w...`
  - `_LOG_CONTEXT_SET_LOG_LEVEL` (function, line 75) `_LOG_CONTEXT_SET_LOG_LEVEL(level, UNIQ_T(l, UNIQ))

#define LOG_CONTEXT_PUSH(...) \
        LOG_C...`
  - `LOG_CONTEXT_PUSHF` (function, line 21) `* * LOG_CONTEXT_PUSHF("MYMETADATA=%s", "abc");`
  - `log_context_enabled` (function, line 48) `bool log_context_enabled(void);`
  - `log_context_new` (function, line 50) `LogContext* log_context_new(const char *key, const char *value);`
  - `log_context_new_strv` (function, line 51) `LogContext* log_context_new_strv(char **fields, bool owned);`
  - `log_context_new_iov` (function, line 52) `LogContext* log_context_new_iov(struct iovec *input_iovec, size_t n_input_iovec, bool owned);`
  - `log_context_new_strv_consume` (function, line 55) `LogContext* log_context_new_strv_consume(char **fields);`
  - `log_context_new_iov_consume` (function, line 56) `LogContext* log_context_new_iov_consume(struct iovec *input_iovec, size_t n_input_iovec);`
  - `log_context_head` (function, line 63) `LogContext* log_context_head(void);`
  - `log_context_num_contexts` (function, line 65) `size_t log_context_num_contexts(void);`
  - `log_context_num_fields` (function, line 67) `size_t log_context_num_fields(void);`
  - `_reset_log_level` (function, line 69) `void _reset_log_level(int *saved_log_level);`
  - `_LOG_CONTEXT_SET_LOG_LEVEL` (macro, line 71) `#define _LOG_CONTEXT_SET_LOG_LEVEL(level, l)`
  - `LOG_CONTEXT_SET_LOG_LEVEL` (macro, line 74) `#define LOG_CONTEXT_SET_LOG_LEVEL(level)`
  - `LOG_CONTEXT_PUSH` (macro, line 77) `#define LOG_CONTEXT_PUSH(...)`
  - `LOG_CONTEXT_PUSHF` (macro, line 80) `#define LOG_CONTEXT_PUSHF(...)`
  - `_LOG_CONTEXT_PUSH_KEY_VALUE` (macro, line 83) `#define _LOG_CONTEXT_PUSH_KEY_VALUE(key, value, c)`
  - `LOG_CONTEXT_PUSH_KEY_VALUE` (macro, line 86) `#define LOG_CONTEXT_PUSH_KEY_VALUE(key, value)`
  - `_LOG_CONTEXT_PUSH_STRV` (macro, line 89) `#define _LOG_CONTEXT_PUSH_STRV(strv, c)`
  - `LOG_CONTEXT_PUSH_STRV` (macro, line 92) `#define LOG_CONTEXT_PUSH_STRV(strv)`
  - `_LOG_CONTEXT_PUSH_IOV` (macro, line 95) `#define _LOG_CONTEXT_PUSH_IOV(input_iovec, n_input_iovec, c)`
  - `LOG_CONTEXT_PUSH_IOV` (macro, line 98) `#define LOG_CONTEXT_PUSH_IOV(input_iovec, n_input_iovec)`
  - `_LOG_CONTEXT_CONSUME_STR` (macro, line 106) `#define _LOG_CONTEXT_CONSUME_STR(s, c, strv)`
  - `LOG_CONTEXT_CONSUME_STR` (macro, line 112) `#define LOG_CONTEXT_CONSUME_STR(s)`
  - `_LOG_CONTEXT_CONSUME_STRV` (macro, line 115) `#define _LOG_CONTEXT_CONSUME_STRV(strv, c)`
  - `LOG_CONTEXT_CONSUME_STRV` (macro, line 118) `#define LOG_CONTEXT_CONSUME_STRV(strv)`
  - `_LOG_CONTEXT_CONSUME_IOV` (macro, line 121) `#define _LOG_CONTEXT_CONSUME_IOV(input_iovec, n_input_iovec, c)`
  - `LOG_CONTEXT_CONSUME_IOV` (macro, line 124) `#define LOG_CONTEXT_CONSUME_IOV(input_iovec, n_input_iovec)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/list.h`
- Imported by: `src/basic/log-context.c`, `src/basic/log.c`, `src/core/execute.h`, `src/core/unit.h`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/portable/portable.c`, `src/test/test-log.c`, `src/timedate/timedated.c`

## src/basic/log-ratelimit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogRateLimit` (struct, line 7)
  - `error` (type_alias, line 6) `typedef struct LogRateLimit { int error;`
  - `log_ratelimit_internal` (macro, line 13) `#define log_ratelimit_internal(_level, _error, _ratelimit, _file, _line, _func, _format, ...)`
  - `log_ratelimit_full_errno` (macro, line 33) `#define log_ratelimit_full_errno(level, error, _ratelimit, format, ...)`
  - `log_ratelimit_full` (macro, line 42) `#define log_ratelimit_full(level, _ratelimit, format, ...)`
  - `log_ratelimit_info` (macro, line 46) `#define log_ratelimit_info(...)`
  - `log_ratelimit_notice` (macro, line 47) `#define log_ratelimit_notice(...)`
  - `log_ratelimit_warning` (macro, line 48) `#define log_ratelimit_warning(...)`
  - `log_ratelimit_error` (macro, line 49) `#define log_ratelimit_error(...)`
  - `log_ratelimit_emergency` (macro, line 50) `#define log_ratelimit_emergency(...)`
  - `log_ratelimit_info_errno` (macro, line 53) `#define log_ratelimit_info_errno(error, ...)`
  - `log_ratelimit_notice_errno` (macro, line 54) `#define log_ratelimit_notice_errno(error, ...)`
  - `log_ratelimit_warning_errno` (macro, line 55) `#define log_ratelimit_warning_errno(error, ...)`
  - `log_ratelimit_error_errno` (macro, line 56) `#define log_ratelimit_error_errno(error, ...)`
  - `log_ratelimit_emergency_errno` (macro, line 57) `#define log_ratelimit_emergency_errno(error, ...)`
- Depends on: `src/basic/log.h`, `src/basic/ratelimit.h`
- Imported by: `src/journal/journald-audit.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/shared/journal-file-util.c`

## src/basic/log.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_close_console` (function, line 90) `static void log_close_console(void)`
  - `log_open_console` (function, line 96) `static int log_open_console(void)`
  - `log_close_kmsg` (function, line 118) `static void log_close_kmsg(void)`
  - `log_open_kmsg` (function, line 123) `static int log_open_kmsg(void)`
  - `log_close_syslog` (function, line 136) `static void log_close_syslog(void)`
  - `create_log_socket` (function, line 141) `static int create_log_socket(int type)`
  - `log_open_syslog` (function, line 163) `static int log_open_syslog(void)`
  - `log_close_journal` (function, line 202) `static void log_close_journal(void)`
  - `log_open_journal` (function, line 210) `static int log_open_journal(void)`
  - `stderr_is_journal` (function, line 233) `bool stderr_is_journal(void)`
  - `log_open` (function, line 259) `int log_open(void)`
  - `log_set_target` (function, line 337) `void log_set_target(LogTarget target)`
  - `log_set_target_and_open` (function, line 351) `void log_set_target_and_open(LogTarget target)`
  - `log_close` (function, line 356) `void log_close(void)`
  - `log_forget_fds` (function, line 365) `void log_forget_fds(void)`
  - `log_set_max_level` (function, line 372) `int log_set_max_level(int level)`
  - `log_set_facility` (function, line 392) `void log_set_facility(int facility)`
  - `check_console_fd_is_tty` (function, line 396) `static bool check_console_fd_is_tty(void)`
  - `write_to_console` (function, line 406) `static int write_to_console(
                int level,
                int error,
              ...`
  - `write_to_syslog` (function, line 501) `static int write_to_syslog(
                int level,
                int error,
               ...`
  - `write_to_kmsg` (function, line 567) `static int write_to_kmsg(
                int level,
                int error,
                c...`
  - `log_do_header` (function, line 619) `static int log_do_header(
                char *header,
                size_t size,
            ...`
  - `log_do_context` (function, line 669) `static void log_do_context(struct iovec *iovec, size_t iovec_len, size_t *n)`
  - `LIST_FOREACH` (function, line 673) `LIST_FOREACH(ll, c, log_context_head())`
  - `STRV_FOREACH` (function, line 674) `STRV_FOREACH(s, c->fields)`
  - `write_to_journal` (function, line 701) `static int write_to_journal(
                int level,
                int error,
              ...`
  - `log_dispatch_internal` (function, line 750) `int log_dispatch_internal(
                int level,
                int error,
                ...`
  - `log_dump_internal` (function, line 831) `int log_dump_internal(
                int level,
                int error,
                cons...`
  - `log_internalv` (function, line 849) `int log_internalv(
                int level,
                int error,
                const ch...`
  - `log_internal` (function, line 870) `int log_internal(
                int level,
                int error,
                const cha...`
  - `log_object_internalv` (function, line 888) `int log_object_internalv(
                int level,
                int error,
                c...`
  - `log_object_internal` (function, line 918) `int log_object_internal(
                int level,
                int error,
                co...`
  - `log_oom_internal` (function, line 940) `int log_oom_internal(int level, const char *file, int line, const char *func)`
  - `log_format_iovec` (function, line 944) `int log_format_iovec(
                struct iovec *iovec,
                size_t iovec_len,
    ...`
  - `log_struct_internal` (function, line 983) `int log_struct_internal(
                int level,
                int error,
                co...`
  - `log_struct_iovec_internal` (function, line 1092) `int log_struct_iovec_internal(
                int level,
                int error,
            ...`
  - `log_set_target_from_string` (function, line 1155) `int log_set_target_from_string(const char *e)`
  - `log_set_max_level_from_string` (function, line 1166) `int log_set_max_level_from_string(const char *e)`
  - `log_max_levels_to_string` (function, line 1211) `int log_max_levels_to_string(int level, char **ret)`
  - `log_set_ratelimit_kmsg_from_string` (function, line 1240) `static int log_set_ratelimit_kmsg_from_string(const char *e)`
  - `parse_proc_cmdline_item` (function, line 1251) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `should_parse_proc_cmdline` (function, line 1310) `static bool should_parse_proc_cmdline(void)`
  - `log_parse_environment_variables` (function, line 1319) `void log_parse_environment_variables(void)`
  - `log_parse_environment` (function, line 1366) `void log_parse_environment(void)`
  - `log_get_target` (function, line 1375) `LogTarget log_get_target(void)`
  - `log_settle_target` (function, line 1379) `void log_settle_target(void)`
  - `log_get_max_level` (function, line 1397) `int log_get_max_level(void)`
  - `log_get_target_max_level` (function, line 1401) `int log_get_target_max_level(LogTarget target)`
  - `log_show_color` (function, line 1407) `void log_show_color(bool b)`
  - `log_get_show_color` (function, line 1411) `bool log_get_show_color(void)`
  - `log_show_location` (function, line 1415) `void log_show_location(bool b)`
  - `log_get_show_location` (function, line 1419) `bool log_get_show_location(void)`
  - `log_show_time` (function, line 1423) `void log_show_time(bool b)`
  - `log_get_show_time` (function, line 1427) `bool log_get_show_time(void)`
  - `log_show_tid` (function, line 1431) `void log_show_tid(bool b)`
  - `log_get_show_tid` (function, line 1435) `bool log_get_show_tid(void)`
  - `log_show_color_from_string` (function, line 1439) `int log_show_color_from_string(const char *e)`
  - `log_show_location_from_string` (function, line 1450) `int log_show_location_from_string(const char *e)`
  - `log_show_time_from_string` (function, line 1461) `int log_show_time_from_string(const char *e)`
  - `log_show_tid_from_string` (function, line 1472) `int log_show_tid_from_string(const char *e)`
  - `log_on_console` (function, line 1483) `bool log_on_console(void)`
  - `log_received_signal` (function, line 1505) `void log_received_signal(int level, const struct signalfd_siginfo *si)`
  - `set_log_syntax_callback` (function, line 1523) `void set_log_syntax_callback(log_syntax_callback_t cb, void *userdata)`
  - `log_syntax_internal` (function, line 1531) `int log_syntax_internal(
                const char *unit,
                int level,
           ...`
  - `log_syntax_invalid_utf8_internal` (function, line 1605) `int log_syntax_invalid_utf8_internal(
                const char *unit,
                int level...`
  - `log_syntax_parse_error_internal` (function, line 1626) `int log_syntax_parse_error_internal(
                const char *unit,
                const char...`
  - `log_set_upgrade_syslog_to_journal` (function, line 1664) `void log_set_upgrade_syslog_to_journal(bool b)`
  - `log_set_always_reopen_console` (function, line 1676) `void log_set_always_reopen_console(bool b)`
  - `log_set_open_when_needed` (function, line 1680) `void log_set_open_when_needed(bool b)`
  - `log_set_prohibit_ipc` (function, line 1684) `void log_set_prohibit_ipc(bool b)`
  - `log_emergency_level` (function, line 1688) `int log_emergency_level(void)`
  - `log_dup_console` (function, line 1695) `int log_dup_console(void)`
  - `log_setup` (function, line 1712) `void log_setup(void)`
  - `_log_set_prefix` (function, line 1720) `const char* _log_set_prefix(const char *prefix, bool force)`
  - `syslog` (function, line 379) `* process logs directly via syslog(). You might wonder why we maintain our own log level variable if * libc has the same functionality. This has multiple reasons, first and foremost that we want to * `
  - `vasprintf` (function, line 959) `* since vasprintf() leaves it afterwards at * an undefined location */ errno = ERRNO_VALUE(error);`
  - `SNDBUF_SIZE` (macro, line 39) `#define SNDBUF_SIZE`
  - `IOVEC_MAX` (macro, line 40) `#define IOVEC_MAX`
  - `assert_raw` (macro, line 82) `#define assert_raw(expr)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/argv-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/iovec-util.h`, `src/basic/list.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/ratelimit.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/override/fcntl.h`, `src/systemd/sd-messages.h`

## src/basic/log.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogTarget` (enum, line 10)
  - `clear_log_syntax_callback` (function, line 39) `static inline void clear_log_syntax_callback(dummy_t *dummy)`
  - `_log_unset_prefixp` (function, line 383) `static inline const char* _log_unset_prefixp(const char **p)`
  - `set_log_syntax_callback` (function, line 37) `void set_log_syntax_callback(log_syntax_callback_t cb, void *userdata);`
  - `log_set_target` (function, line 44) `void log_set_target(LogTarget target);`
  - `log_set_target_and_open` (function, line 45) `void log_set_target_and_open(LogTarget target);`
  - `log_set_target_from_string` (function, line 46) `int log_set_target_from_string(const char *e);`
  - `log_settle_target` (function, line 48) `void log_settle_target(void);`
  - `log_set_max_level` (function, line 50) `int log_set_max_level(int level);`
  - `log_set_max_level_from_string` (function, line 51) `int log_set_max_level_from_string(const char *e);`
  - `log_get_target_max_level` (function, line 53) `int log_get_target_max_level(LogTarget target);`
  - `log_max_levels_to_string` (function, line 54) `int log_max_levels_to_string(int level, char **ret);`
  - `log_set_facility` (function, line 56) `void log_set_facility(int facility);`
  - `log_show_color` (function, line 58) `void log_show_color(bool b);`
  - `log_show_location` (function, line 60) `void log_show_location(bool b);`
  - `log_show_time` (function, line 62) `void log_show_time(bool b);`
  - `log_show_tid` (function, line 64) `void log_show_tid(bool b);`
  - `log_show_color_from_string` (function, line 67) `int log_show_color_from_string(const char *e);`
  - `log_show_location_from_string` (function, line 68) `int log_show_location_from_string(const char *e);`
  - `log_show_time_from_string` (function, line 69) `int log_show_time_from_string(const char *e);`
  - `log_show_tid_from_string` (function, line 70) `int log_show_tid_from_string(const char *e);`
  - `stderr_is_journal` (function, line 76) `bool stderr_is_journal(void);`
  - `log_open` (function, line 77) `int log_open(void);`
  - `log_close` (function, line 78) `void log_close(void);`
  - `log_forget_fds` (function, line 79) `void log_forget_fds(void);`
  - `log_parse_environment_variables` (function, line 81) `void log_parse_environment_variables(void);`
  - `log_parse_environment` (function, line 82) `void log_parse_environment(void);`
  - `log_dispatch_internal` (function, line 84) `int log_dispatch_internal( int level, int error, const char *file, int line, const char *func, const char *object_field, const char *object, const char *extra_field, const char *extra, char *buffer);`
  - `log_internal` (function, line 96) `int log_internal( int level, int error, const char *file, int line, const char *func, const char *format, ...) _printf_(6,7);`
  - `log_internalv` (function, line 104) `int log_internalv( int level, int error, const char *file, int line, const char *func, const char *format, va_list ap) _printf_(6,0);`
  - `log_object_internalv` (function, line 113) `int log_object_internalv( int level, int error, const char *file, int line, const char *func, const char *object_field, const char *object, const char *extra_field, const char *extra, const char *form`
  - `log_object_internal` (function, line 126) `int log_object_internal( int level, int error, const char *file, int line, const char *func, const char *object_field, const char *object, const char *extra_field, const char *extra, const char *forma`
  - `log_oom_internal` (function, line 146) `int log_oom_internal( int level, const char *file, int line, const char *func);`
  - `log_format_iovec` (function, line 152) `int log_format_iovec( struct iovec *iovec, size_t iovec_len, size_t *n, bool newline_separator, int error, const char *format, va_list ap) _printf_(6, 0);`
  - `log_struct_iovec_internal` (function, line 161) `int log_struct_iovec_internal( int level, int error, const char *file, int line, const char *func, const struct iovec *input_iovec, size_t n_input_iovec);`
  - `log_dump_internal` (function, line 171) `int log_dump_internal( int level, int error, const char *file, int line, const char *func, char *buffer);`
  - `log_emergency_level` (function, line 218) `int log_emergency_level(void);`
  - `log_received_signal` (function, line 305) `void log_received_signal(int level, const struct signalfd_siginfo *si);`
  - `log_set_upgrade_syslog_to_journal` (function, line 308) `void log_set_upgrade_syslog_to_journal(bool b);`
  - `log_set_always_reopen_console` (function, line 311) `void log_set_always_reopen_console(bool b);`
  - `log_set_open_when_needed` (function, line 315) `void log_set_open_when_needed(bool b);`
  - `log_set_prohibit_ipc` (function, line 319) `void log_set_prohibit_ipc(bool b);`
  - `log_dup_console` (function, line 321) `int log_dup_console(void);`
  - `log_syntax_internal` (function, line 323) `int log_syntax_internal( const char *unit, int level, const char *config_file, unsigned config_line, int error, const char *file, int line, const char *func, const char *format, ...) _printf_(9, 10);`
  - `log_syntax_invalid_utf8_internal` (function, line 334) `int log_syntax_invalid_utf8_internal( const char *unit, int level, const char *config_file, unsigned config_line, const char *file, int line, const char *func, const char *rvalue);`
  - `log_syntax_parse_error_internal` (function, line 344) `int log_syntax_parse_error_internal( const char *unit, const char *config_file, unsigned config_line, int error, bool critical, /* When true, propagate the passed error, otherwise this always returns `
  - `_log_set_prefix` (function, line 382) `const char* _log_set_prefix(const char *prefix, bool force);`
  - `_log_message_dummy` (variable, line 296) `extern bool _log_message_dummy;`
  - `LOG_NULL` (macro, line 27) `#define LOG_NULL`
  - `SYNTHETIC_ERRNO` (macro, line 30) `#define SYNTHETIC_ERRNO(num)`
  - `IS_SYNTHETIC_ERRNO` (macro, line 31) `#define IS_SYNTHETIC_ERRNO(val)`
  - `ERRNO_VALUE` (macro, line 32) `#define ERRNO_VALUE(val)`
  - `log_dispatch` (macro, line 179) `#define log_dispatch(level, error, buffer)`
  - `log_full_errno_zerook` (macro, line 183) `#define log_full_errno_zerook(level, error, ...)`
  - `ASSERT_NON_ZERO` (macro, line 193) `#  define ASSERT_NON_ZERO(x)`
  - `ASSERT_UNDERFLOW` (macro, line 194) `#  define ASSERT_UNDERFLOW(x)`
  - `ASSERT_NON_ZERO` (macro, line 196) `#  define ASSERT_NON_ZERO(x)`
  - `ASSERT_UNDERFLOW` (macro, line 197) `#  define ASSERT_UNDERFLOW(x)`
  - `log_full_errno` (macro, line 203) `#define log_full_errno(level, error, ...)`
  - `log_full` (macro, line 211) `#define log_full(level, fmt, ...)`
  - `log_debug` (macro, line 221) `#define log_debug(...)`
  - `log_info` (macro, line 222) `#define log_info(...)`
  - `log_notice` (macro, line 223) `#define log_notice(...)`
  - `log_warning` (macro, line 224) `#define log_warning(...)`
  - `log_error` (macro, line 225) `#define log_error(...)`
  - `log_emergency` (macro, line 226) `#define log_emergency(...)`
  - `log_debug_errno` (macro, line 229) `#define log_debug_errno(error, ...)`
  - `log_info_errno` (macro, line 230) `#define log_info_errno(error, ...)`
  - `log_notice_errno` (macro, line 231) `#define log_notice_errno(error, ...)`
  - `log_warning_errno` (macro, line 232) `#define log_warning_errno(error, ...)`
  - `log_error_errno` (macro, line 233) `#define log_error_errno(error, ...)`
  - `log_emergency_errno` (macro, line 234) `#define log_emergency_errno(error, ...)`
  - `log_once` (macro, line 239) `#define log_once(level, ...)`
  - `log_once_errno` (macro, line 247) `#define log_once_errno(level, error, ...)`
  - `log_trace` (macro, line 260) `#  define log_trace(...)`
  - `log_trace_errno` (macro, line 261) `#  define log_trace_errno(...)`
  - `log_trace` (macro, line 263) `#  define log_trace(...)`
  - `log_trace_errno` (macro, line 264) `#  define log_trace_errno(e, ...)`
  - `log_struct_errno` (macro, line 268) `#define log_struct_errno(level, error, ...)`
  - `log_struct` (macro, line 270) `#define log_struct(level, ...)`
  - `log_struct_iovec_errno` (macro, line 272) `#define log_struct_iovec_errno(level, error, iovec, n_iovec)`
  - `log_struct_iovec` (macro, line 274) `#define log_struct_iovec(level, iovec, n_iovec)`
  - `log_dump` (macro, line 277) `#define log_dump(level, buffer)`
  - `log_oom_full` (macro, line 280) `#define log_oom_full(level)`
  - `log_oom` (macro, line 281) `#define log_oom()`
  - `log_oom_debug` (macro, line 282) `#define log_oom_debug()`
  - `log_oom_warning` (macro, line 283) `#define log_oom_warning()`
  - `LOG_ITEM` (macro, line 292) `#  define LOG_ITEM(fmt, ...)`
  - `LOG_ITEM` (macro, line 297) `#  define LOG_ITEM(fmt, ...)`
  - `LOG_ITEM` (macro, line 299) `#  define LOG_ITEM(fmt, ...)`
  - `LOG_MESSAGE` (macro, line 302) `#define LOG_MESSAGE(fmt, ...)`
  - `LOG_MESSAGE_ID` (macro, line 303) `#define LOG_MESSAGE_ID(id)`
  - `log_syntax` (macro, line 356) `#define log_syntax(unit, level, config_file, config_line, error, ...)`
  - `log_syntax_invalid_utf8` (macro, line 364) `#define log_syntax_invalid_utf8(unit, level, config_file, config_line, rvalue)`
  - `log_syntax_parse_error_full` (macro, line 372) `#define log_syntax_parse_error_full(unit, config_file, config_line, error, critical, lvalue, rvalue)`
  - `log_syntax_parse_error` (macro, line 375) `#define log_syntax_parse_error(unit, config_file, config_line, error, lvalue, rvalue)`
  - `DEBUG_LOGGING` (macro, line 378) `#define DEBUG_LOGGING`
  - `LOG_SET_PREFIX` (macro, line 389) `#define LOG_SET_PREFIX(prefix)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`
- Imported by: `src/ac-power/ac-power.c`, `src/analyze/analyze-architectures.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-capability.c`, `src/analyze/analyze-cat-config.c`, `src/analyze/analyze-compare-versions.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-exit-status.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze-malloc.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-smbios11.c`, `src/analyze/analyze-srk.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-timespan.c`, `src/analyze/analyze-timestamp.c`, `src/analyze/analyze-unit-files.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/basic/argv-util.c`, `src/basic/assert-util.c`, `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/chattr-util.c`, `src/basic/compress.c`, `src/basic/conf-files.c`, `src/basic/confidential-virt.c`, `src/basic/dlfcn-util.c`, `src/basic/efivars.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/extract-word.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/hashmap.c`, `src/basic/hostname-util.c`, `src/basic/initrd-util.c`, `src/basic/inotify-util.c`, `src/basic/keyring-util.c`, `src/basic/limits-util.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/log-context.c`, `src/basic/log-ratelimit.h`, `src/basic/log.c`, `src/basic/mempool.c`, `src/basic/memstream-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/os-util.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/pidref.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/random-util.c`, `src/basic/recurse-dir.c`, `src/basic/rlimit-util.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/sync-util.c`, `src/basic/sysctl-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-classification.c`, `src/basic/unit-name.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/battery-check/battery-check.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot-generator.c`, `src/bless-boot/bless-boot.c`, `src/bless-boot/boot-check-no-failures.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/bootctl/bootctl-reboot-to-firmware.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootctl.c`, `src/bootctl/bootspec-util.c`, `src/busctl/busctl-introspect.c`, `src/busctl/busctl.c`, `src/cgls/cgls.c`, `src/cgtop/cgtop.c`, `src/core/apparmor-setup.c`, `src/core/bpf-devices.c`, `src/core/bpf-restrict-fs.c`, `src/core/clock-warp.c`, `src/core/crash-handler.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/efi-random.c`, `src/core/exec-credential.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/ima-setup.c`, `src/core/import-creds.c`, `src/core/ipe-setup.c`, `src/core/job.c`, `src/core/kmod-setup.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/manager.h`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/scope.c`, `src/core/selinux-access.c`, `src/core/selinux-setup.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/slice.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/core/taint.c`, `src/core/unit.c`, `src/core/unit.h`, `src/coredump/coredump-backtrace.c`, `src/coredump/coredump-config.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredump.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/detect-virt/detect-virt.c`, `src/dissect/dissect.c`, `src/environment-d-generator/environment-d-generator.c`, `src/escape/escape-tool.c`, `src/factory-reset/factory-reset-generator.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-main.c`, `src/fuzz/fuzz-varlink-idl.c`, `src/fuzz/fuzz.h`, `src/getty-generator/getty-generator.c`, `src/growfs/growfs.c`, `src/growfs/makefs.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`, `src/home/homectl-fido2.c`, `src/home/homectl-pkcs11.c`, `src/home/homectl-recovery-key.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-operation.c`, `src/home/homed-varlink.c`, `src/home/homed.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-directory.c`, `src/home/homework-fido2.c`, `src/home/homework-fscrypt.c`, `src/home/homework-mount.c`, `src/home/homework-password-cache.c`, `src/home/homework-pkcs11.c`, `src/home/homework-quota.c`, `src/home/user-record-password-quality.c`, `src/home/user-record-sign.c`, `src/home/user-record-util.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/hwdb/hwdb.c`, `src/id128/id128.c`, `src/import/curl-util.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export.c`, `src/import/import-common.c`, `src/import/import-compress.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/oci-util.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/import/pull.c`, `src/import/test-qcow2.c`, `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote-parse.c`, `src/journal-remote/journal-remote-write.c`, `src/journal-remote/journal-remote.c`, `src/journal-remote/journal-upload-journal.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/microhttpd-util.c`, `src/journal/bsod.c`, `src/journal/cat.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-catalog.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink.c`, `src/journal/journalctl.c`, `src/journal/journald-audit.c`, `src/journal/journald-client.c`, `src/journal/journald-config.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-sync.c`, `src/journal/journald-syslog.c`, `src/journal/journald-varlink.c`, `src/journal/journald-wall.c`, `src/journal/journald.c`, `src/journal/test-journald-config.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/dhcp-packet.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/test-acd.c`, `src/libsystemd-network/test-dhcp-client.c`, `src/libsystemd-network/test-ipv4ll-manual.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-address.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-introspect.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-bus/test-bus-match.c`, `src/libsystemd/sd-bus/test-bus-objects.c`, `src/libsystemd/sd-bus/test-bus-server.c`, `src/libsystemd/sd-bus/test-bus-signature.c`, `src/libsystemd/sd-bus/test-bus-vtable.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-catalog.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-dump.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/libudev/libudev.c`, `src/libudev/test-libudev.c`, `src/locale/localed-util.c`, `src/locale/localed.c`, `src/locale/test-localed-util.c`, `src/locale/xkbcommon-util.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-button.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-utmp.c`, `src/login/logind-wall.c`, `src/login/user-runtime-dir.c`, `src/machine-id-setup/machine-id-setup-main.c`, `src/machine/image.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-core.c`, `src/machine/machined-resolve-hook.c`, `src/machine/operation.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountfsd.c`, `src/mute-console/mute-console.c`, `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/network/networkctl-address-label.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-journal.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`, `src/network/networkctl.c`, `src/network/networkd-route-metric.c`, `src/network/tc/cake.c`, `src/network/tc/codel.c`, `src/network/tc/drr.c`, `src/network/tc/ets.c`, `src/network/tc/fifo.c`, `src/network/tc/fq-codel.c`, `src/network/tc/fq-pie.c`, `src/network/tc/fq.c`, `src/network/tc/gred.c`, `src/network/tc/hhf.c`, `src/network/tc/pie.c`, `src/network/tc/qfq.c`, `src/network/tc/sfb.c`, `src/network/tc/sfq.c`, `src/network/tc/teql.c`, `src/network/wait-online/wait-online.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-seccomp.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourced.c`, `src/nsresourced/userns-restrict.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-systemd/nss-systemd.c`, `src/oom/oomctl.c`, `src/oom/oomd-conf.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/path/path-tool.c`, `src/pcrlock/pcrlock-firmware.c`, `src/portable/portable.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-operation.c`, `src/portable/portabled.c`, `src/pstore/pstore.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/quotacheck/quotacheck.c`, `src/random-seed/random-seed-tool.c`, `src/remount-fs/remount-fs.c`, `src/reply-password/reply-password.c`, `src/report/report.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnstls.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-llmnr.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-socket-graveyard.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-util.c`, `src/resolve/resolved.c`, `src/resolve/test-dns-packet-append.c`, `src/resolve/test-dns-packet.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/resolve/test-resolved-packet.c`, `src/resolve/test-resolved-stream.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/apparmor-util.c`, `src/shared/ask-password-agent.c`, `src/shared/ask-password-api.c`, `src/shared/async.c`, `src/shared/base-filesystem.c`, `src/shared/binfmt-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-dlopen.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-log-control-api.c`, `src/shared/bus-object.c`, `src/shared/bus-polkit.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/bus-util.h`, `src/shared/bus-wait-for-jobs.c`, `src/shared/bus-wait-for-units.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/clean-ipc.c`, `src/shared/common-signal.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/conf-parser.h`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/cpu-set-util.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-fido2.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/cryptsetup-util.c`, `src/shared/daemon-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dns-answer.c`, `src/shared/dns-domain.c`, `src/shared/dns-packet.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/elf-util.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/extension-util.c`, `src/shared/factory-reset.c`, `src/shared/fdisk-util.c`, `src/shared/fdset.c`, `src/shared/fido2-util.c`, `src/shared/firewall-util.c`, `src/shared/fork-notify.c`, `src/shared/format-table.h`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/group-record.c`, `src/shared/hibernate-util.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/id128-print.c`, `src/shared/idn-util.c`, `src/shared/image-policy.c`, `src/shared/import-util.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/install-file.c`, `src/shared/install.c`, `src/shared/journal-file-util.c`, `src/shared/journal-importer.c`, `src/shared/journal-util.c`, `src/shared/kbd-util.c`, `src/shared/kernel-image.c`, `src/shared/killall.c`, `src/shared/libaudit-util.c`, `src/shared/libcrypt-util.c`, `src/shared/libfido2-util.c`, `src/shared/libmount-util.c`, `src/shared/local-addresses.c`, `src/shared/locale-setup.c`, `src/shared/log-assert-critical.c`, `src/shared/log-link.h`, `src/shared/logs-show.c`, `src/shared/loopback-setup.c`, `src/shared/lsm-util.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-credential.c`, `src/shared/machine-id-setup.c`, `src/shared/metrics.c`, `src/shared/mkfs-util.c`, `src/shared/module-util.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/net-condition.c`, `src/shared/netif-naming-scheme.c`, `src/shared/notify-recv.c`, `src/shared/nsresource.c`, `src/shared/nss-util.c`, `src/shared/numa-util.c`, `src/shared/openssl-util.c`, `src/shared/options.c`, `src/shared/pager.c`, `src/shared/pam-util.c`, `src/shared/parse-argument.c`, `src/shared/parse-helpers.c`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcre2-util.c`, `src/shared/pcrextend-util.c`, `src/shared/pe-binary.c`, `src/shared/pkcs11-util.c`, `src/shared/pkcs7-util.c`, `src/shared/plymouth-util.c`, `src/shared/polkit-agent.c`, `src/shared/pretty-print.c`, `src/shared/printk-util.c`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/qrcode-util.c`, `src/shared/reboot-util.c`, `src/shared/reread-partition-table.c`, `src/shared/rm-rf.c`, `src/shared/seccomp-util.c`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/service-util.c`, `src/shared/shift-uid.c`, `src/shared/sleep-config.c`, `src/shared/smack-util.c`, `src/shared/snapshot-util.c`, `src/shared/socket-forward.c`, `src/shared/socket-label.c`, `src/shared/socket-netlink.c`, `src/shared/switch-root.c`, `src/shared/swtpm-util.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tests.h`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/unit-file.c`, `src/shared/user-record-nss.c`, `src/shared/user-record.c`, `src/shared/userdb.c`, `src/shared/utmp-wtmp.c`, `src/shared/varlink-io.systemd.service.c`, `src/shared/varlink-serialize.c`, `src/shared/vconsole-util.c`, `src/shared/verb-log-control.c`, `src/shared/verbs.c`, `src/shared/vlan-util.c`, `src/shared/vpick.c`, `src/shared/watchdog.c`, `src/shared/wifi-util.c`, `src/shutdown/detach-swap.c`, `src/shutdown/shutdown.c`, `src/shutdown/test-umount.c`, `src/shutdown/umount.c`, `src/sleep/sleep.c`, `src/sleep/test-battery-capacity.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-proxy.c`, `src/ssh-generator/ssh-util.c`, `src/stdio-bridge/stdio-bridge.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-trivial-method.c`, `src/sysupdate/sysupdate-instance.c`, `src/sysupdate/sysupdate-partition.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-util.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/nss-test-util.c`, `src/test/test-architecture.c`, `src/test/test-boot-timestamps.c`, `src/test/test-btrfs-physical-offset.c`, `src/test/test-btrfs.c`, `src/test/test-build-path.c`, `src/test/test-bus-util.c`, `src/test/test-chase-manual.c`, `src/test/test-clock.c`, `src/test/test-condition.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-display-quota.c`, `src/test/test-exec-util.c`, `src/test/test-execve.c`, `src/test/test-fiemap.c`, `src/test/test-firewall-util.c`, `src/test/test-fstab-util.c`, `src/test/test-gpt.c`, `src/test/test-hashmap-plain.c`, `src/test/test-kbd-util.c`, `src/test/test-log.c`, `src/test/test-loopback.c`, `src/test/test-mountpoint-util.c`, `src/test/test-ns.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-os-util.c`, `src/test/test-path-lookup.c`, `src/test/test-proc-cmdline.c`, `src/test/test-process-util.c`, `src/test/test-procfs-util.c`, `src/test/test-random-util.c`, `src/test/test-recurse-dir.c`, `src/test/test-reread-partition-table-manual.c`, `src/test/test-selinux.c`, `src/test/test-serialize.c`, `src/test/test-shift-uid.c`, `src/test/test-signal-util.c`, `src/test/test-sleep-config.c`, `src/test/test-sleep.c`, `src/test/test-socket-util.c`, `src/test/test-specifier.c`, `src/test/test-tables.c`, `src/test/test-tmpfile-util.c`, `src/test/test-user-util.c`, `src/test/test-watchdog.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.c`, `src/timesync/timesyncd.c`, `src/timesync/wait-sync.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-clear.c`, `src/tpm2-setup/tpm2-generator.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/ata_id/ata_id.c`, `src/udev/fido_id/fido_id.c`, `src/udev/mtd_probe/mtd_probe.c`, `src/udev/mtd_probe/probe_smartmedia.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/test-udev-format.c`, `src/udev/test-udev-node.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/udev-builtin-net_setup_link.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-manager-ctrl.c`, `src/udev/udev-varlink.c`, `src/udev/udevadm-cat.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-hwdb.c`, `src/udev/udevadm-test-builtin.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`, `src/udev/udevd.c`, `src/udev/v4l_id/v4l_id.c`, `src/update-done/update-done.c`, `src/update-utmp/update-utmp.c`, `src/user-sessions/user-sessions.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userdbd.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/vpick/vpick-tool.c`, `src/xdg-autostart-generator/xdg-autostart-condition.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/login-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `session_id_valid` (function, line 8) `bool session_id_valid(const char *id)`
  - `logind_running` (function, line 16) `bool logind_running(void)`
- Depends on: `src/basic/login-util.h`, `src/basic/string-util.h`

## src/basic/login-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `logind_running` (function, line 20) `bool logind_running(void);`
  - `SD_LOGIND_ROOT_CHECK_INHIBITORS` (macro, line 6) `#define SD_LOGIND_ROOT_CHECK_INHIBITORS`
  - `SD_LOGIND_REBOOT_VIA_KEXEC` (macro, line 7) `#define SD_LOGIND_REBOOT_VIA_KEXEC`
  - `SD_LOGIND_SOFT_REBOOT` (macro, line 8) `#define SD_LOGIND_SOFT_REBOOT`
  - `SD_LOGIND_SOFT_REBOOT_IF_NEXTROOT_SET_UP` (macro, line 9) `#define SD_LOGIND_SOFT_REBOOT_IF_NEXTROOT_SET_UP`
  - `SD_LOGIND_SKIP_INHIBITORS` (macro, line 10) `#define SD_LOGIND_SKIP_INHIBITORS`
  - `SD_LOGIND_INTERACTIVE` (macro, line 13) `#define SD_LOGIND_INTERACTIVE`
  - `SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_PUBLIC` (macro, line 15) `#define SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_PUBLIC`
  - `SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_ALL` (macro, line 16) `#define SD_LOGIND_SHUTDOWN_AND_SLEEP_FLAGS_ALL`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/login-util.c`, `src/libsystemd/sd-login/sd-login.c`, `src/login/logind-dbus.c`, `src/login/logind-session.c`, `src/login/pam_systemd.c`, `src/login/test-login-shared.c`, `src/systemctl/systemctl-logind.c`, `src/sysupdate/sysupdate-util.c`, `src/test/test-login-util.c`, `src/udev/udev-builtin-uaccess.c`

## src/basic/macro.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `u64_multiply_safe` (function, line 51) `static inline uint64_t u64_multiply_safe(uint64_t a, uint64_t b)`
  - `ALIGN_POWER2` (function, line 59) `static inline unsigned long ALIGN_POWER2(unsigned long u)`
  - `size_add` (function, line 180) `static inline size_t size_add(size_t x, size_t y)`
  - `typeof` (function, line 85) `const typeof( ((type*)0)->member ) *UNIQ_T(A, uniq) = (ptr);`
  - `HAS_FEATURE_MEMORY_SANITIZER` (macro, line 9) `#      define HAS_FEATURE_MEMORY_SANITIZER`
  - `HAS_FEATURE_MEMORY_SANITIZER` (macro, line 13) `#    define HAS_FEATURE_MEMORY_SANITIZER`
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 19) `#      define HAS_FEATURE_ADDRESS_SANITIZER`
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 22) `#      define HAS_FEATURE_ADDRESS_SANITIZER`
  - `HAS_FEATURE_ADDRESS_SANITIZER` (macro, line 26) `#    define HAS_FEATURE_ADDRESS_SANITIZER`
  - `_variable_no_sanitize_address_` (macro, line 35) `#define _variable_no_sanitize_address_`
  - `_variable_no_sanitize_address_` (macro, line 37) `#define _variable_no_sanitize_address_`
  - `_function_no_sanitize_float_cast_overflow_` (macro, line 43) `#define _function_no_sanitize_float_cast_overflow_`
  - `_function_no_sanitize_float_cast_overflow_` (macro, line 45) `#define _function_no_sanitize_float_cast_overflow_`
  - `EXIT_TEST_SKIP` (macro, line 49) `#define EXIT_TEST_SKIP`
  - `container_of` (macro, line 82) `#define container_of(ptr, type, member)`
  - `__container_of` (macro, line 83) `#define __container_of(uniq, ptr, type, member)`
  - `PTR_TO_INT` (macro, line 89) `#define PTR_TO_INT(p)`
  - `INT_TO_PTR` (macro, line 90) `#define INT_TO_PTR(u)`
  - `PTR_TO_UINT` (macro, line 91) `#define PTR_TO_UINT(p)`
  - `UINT_TO_PTR` (macro, line 92) `#define UINT_TO_PTR(u)`
  - `PTR_TO_LONG` (macro, line 94) `#define PTR_TO_LONG(p)`
  - `LONG_TO_PTR` (macro, line 95) `#define LONG_TO_PTR(u)`
  - `PTR_TO_ULONG` (macro, line 96) `#define PTR_TO_ULONG(p)`
  - `ULONG_TO_PTR` (macro, line 97) `#define ULONG_TO_PTR(u)`
  - `PTR_TO_UINT8` (macro, line 99) `#define PTR_TO_UINT8(p)`
  - `UINT8_TO_PTR` (macro, line 100) `#define UINT8_TO_PTR(u)`
  - `PTR_TO_INT32` (macro, line 102) `#define PTR_TO_INT32(p)`
  - `INT32_TO_PTR` (macro, line 103) `#define INT32_TO_PTR(u)`
  - `PTR_TO_UINT32` (macro, line 104) `#define PTR_TO_UINT32(p)`
  - `UINT32_TO_PTR` (macro, line 105) `#define UINT32_TO_PTR(u)`
  - `PTR_TO_INT64` (macro, line 107) `#define PTR_TO_INT64(p)`
  - `INT64_TO_PTR` (macro, line 108) `#define INT64_TO_PTR(u)`
  - `PTR_TO_UINT64` (macro, line 109) `#define PTR_TO_UINT64(p)`
  - `UINT64_TO_PTR` (macro, line 110) `#define UINT64_TO_PTR(u)`
  - `CHAR_TO_STR` (macro, line 112) `#define CHAR_TO_STR(x)`
  - `char_array_0` (macro, line 114) `#define char_array_0(x)`
  - `HEXADECIMAL_STR_MAX` (macro, line 118) `#define HEXADECIMAL_STR_MAX(type)`
  - `DECIMAL_STR_MAX` (macro, line 122) `#define DECIMAL_STR_MAX(type)`
  - `DECIMAL_STR_WIDTH` (macro, line 134) `#define DECIMAL_STR_WIDTH(x)`
  - `SWAP_TWO` (macro, line 148) `#define SWAP_TWO(x, y)`
  - `STRV_MAKE` (macro, line 154) `#define STRV_MAKE(...)`
  - `STRV_MAKE_CONST` (macro, line 155) `#define STRV_MAKE_CONST(...)`
  - `POINTER_MAX` (macro, line 158) `#define POINTER_MAX`
  - `READ_NOW` (macro, line 165) `#define READ_NOW(x)`
  - `saturate_add` (macro, line 173) `#define saturate_add(x, y, limit)`
  - `PTR_SUB1` (macro, line 194) `#define PTR_SUB1(p, base)`
  - `FOREACH_ARGUMENT` (macro, line 202) `#define FOREACH_ARGUMENT(entry, ...)`
  - `_FOREACH_ARGUMENT` (macro, line 204) `#define _FOREACH_ARGUMENT(entry, _entries_, _current_, _va_sentinel_, ...)`
- Depends on: `src/fundamental/macro-fundamental.h`
- Imported by: `src/basic/basic-forward.h`, `src/modules-load/modules-load.c`, `src/shared/mstack.c`, `src/shared/prompt-util.c`

## src/basic/math-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iszero_safe` (macro, line 10) `#define iszero_safe(x)`
  - `fp_equal` (macro, line 14) `#define fp_equal(x, y)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/libsystemd/sd-json/sd-json.c`, `src/test/test-json.c`, `src/test/test-math-util.c`

## src/basic/memfd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memfd_create_wrapper` (function, line 16) `int memfd_create_wrapper(const char *name, unsigned mode)`
  - `memfd_new_full` (function, line 37) `int memfd_new_full(const char *name, unsigned extra_flags)`
  - `memfd_add_seals` (function, line 71) `static int memfd_add_seals(int fd, unsigned seals)`
  - `memfd_get_seals` (function, line 77) `static int memfd_get_seals(int fd, unsigned *ret_seals)`
  - `memfd_set_sealed` (function, line 91) `int memfd_set_sealed(int fd)`
  - `memfd_get_sealed` (function, line 95) `int memfd_get_sealed(int fd)`
  - `memfd_get_size` (function, line 107) `int memfd_get_size(int fd, uint64_t *ret)`
  - `memfd_set_size` (function, line 120) `int memfd_set_size(int fd, uint64_t sz)`
  - `memfd_new_and_seal` (function, line 126) `int memfd_new_and_seal(const char *name, const void *data, size_t sz)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/memfd-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sched.h`

## src/basic/memfd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memfd_new` (function, line 11) `static inline int memfd_new(const char *name)`
  - `memfd_new_and_seal_string` (function, line 16) `static inline int memfd_new_and_seal_string(const char *name, const char *s)`
  - `memfd_create_wrapper` (function, line 8) `int memfd_create_wrapper(const char *name, unsigned mode);`
  - `memfd_new_full` (function, line 10) `int memfd_new_full(const char *name, unsigned extra_flags);`
  - `memfd_new_and_seal` (function, line 15) `int memfd_new_and_seal(const char *name, const void *data, size_t sz) _nonnull_if_nonzero_(2, 3);`
  - `memfd_set_sealed` (function, line 20) `int memfd_set_sealed(int fd);`
  - `memfd_get_sealed` (function, line 21) `int memfd_get_sealed(int fd);`
  - `memfd_get_size` (function, line 23) `int memfd_get_size(int fd, uint64_t *ret);`
  - `memfd_set_size` (function, line 24) `int memfd_set_size(int fd, uint64_t sz);`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/sys/mman.h`
- Imported by: `src/basic/memfd-util.c`, `src/core/dbus-manager.c`, `src/core/exec-invoke.c`, `src/home/homed-home.c`, `src/home/homework-cifs.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/journald-native.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/network/networkd-serialize.c`, `src/oom/oomd-manager-bus.c`, `src/shared/bus-util.c`, `src/shared/data-fd-util.c`, `src/shared/serialize.c`, `src/shared/swtpm-util.c`, `src/sysupdate/sysupdated.c`, `src/test/test-data-fd-util.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-memfd-util.c`, `src/test/test-reread-partition-table.c`, `src/test/test-varlink.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/memory-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `page_size` (function, line 9) `size_t page_size(void)`
  - `memdup_reverse` (function, line 23) `void* memdup_reverse(const void *mem, size_t size)`
  - `erase_and_free` (function, line 39) `void* erase_and_free(void *p)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/memory-util.h`

## src/basic/memory-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memcpy_safe` (function, line 18) `static inline void* memcpy_safe(void *dst, const void *src, size_t n)`
  - `mempcpy_safe` (function, line 26) `static inline void* mempcpy_safe(void *dst, const void *src, size_t n)`
  - `_mempcpy_typesafe` (function, line 41) `_mempcpy_typesafe(dst, src, n, UNIQ_T(sz, UNIQ))

/* Normal memcmp() requires s1 and s2 to be non...`
  - `memcmp_nn` (function, line 53) `static inline int memcmp_nn(const void *s1, size_t n1, const void *s2, size_t n2)`
  - `mempset` (function, line 60) `static inline void* mempset(void *s, int c, size_t n)`
  - `memmem_safe` (function, line 66) `static inline void* memmem_safe(const void *haystack, size_t haystacklen, const void *needle, siz...`
  - `mempmem_safe` (function, line 80) `static inline void* mempmem_safe(const void *haystack, size_t haystacklen, const void *needle, si...`
  - `erase_and_freep` (function, line 92) `static inline void erase_and_freep(void *p)`
  - `erase_char` (function, line 97) `static inline void erase_char(char *p)`
  - `erase_and_free` (function, line 90) `void* erase_and_free(void *p);`
  - `memdup_reverse` (function, line 102) `void* memdup_reverse(const void *mem, size_t size);`
  - `PAGE_ALIGN` (macro, line 10) `#define PAGE_ALIGN(l)`
  - `PAGE_ALIGN_U64` (macro, line 11) `#define PAGE_ALIGN_U64(l)`
  - `PAGE_ALIGN_DOWN` (macro, line 12) `#define PAGE_ALIGN_DOWN(l)`
  - `PAGE_ALIGN_DOWN_U64` (macro, line 13) `#define PAGE_ALIGN_DOWN_U64(l)`
  - `PAGE_OFFSET` (macro, line 14) `#define PAGE_OFFSET(l)`
  - `PAGE_OFFSET_U64` (macro, line 15) `#define PAGE_OFFSET_U64(l)`
  - `_mempcpy_typesafe` (macro, line 33) `#define _mempcpy_typesafe(dst, src, n, sz)`
  - `mempcpy_typesafe` (macro, line 40) `#define mempcpy_typesafe(dst, src, n)`
  - `zero` (macro, line 58) `#define zero(x)`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/memory-util-fundamental.h`, `src/include/musl/string.h`
- Imported by: `src/basic/alloc-util.h`, `src/basic/efivars.c`, `src/basic/ether-addr-util.c`, `src/basic/hashmap.c`, `src/basic/hexdecoct.c`, `src/basic/in-addr-util.c`, `src/basic/inotify-util.c`, `src/basic/limits-util.c`, `src/basic/memory-util.c`, `src/basic/mempool.c`, `src/basic/process-util.c`, `src/basic/sigbus.c`, `src/basic/socket-util.c`, `src/basic/socket-util.h`, `src/basic/static-destruct.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/unit-name.c`, `src/core/bpf-firewall.c`, `src/coredump/coredump-vacuum.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-fido2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`, `src/cryptsetup/cryptsetup.c`, `src/firstboot/firstboot.c`, `src/home/homectl-recovery-key.c`, `src/home/homework-fido2.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/import/pull-common.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp-packet.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-dhcp-option.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/libsystemd/sd-bus/bus-kernel.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-match.c`, `src/libsystemd/sd-bus/test-bus-server.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/fsprg.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/locale/localectl.c`, `src/mountfsd/mountwork.c`, `src/network/netdev/macsec.c`, `src/network/netdev/wireguard.c`, `src/pcrlock/pcrlock-firmware.c`, `src/resolve/resolved-dns-dnssec.c`, `src/shared/bitmap.c`, `src/shared/bpf-program.c`, `src/shared/creds-util.c`, `src/shared/dns-packet.c`, `src/shared/dns-packet.h`, `src/shared/dns-rr.c`, `src/shared/ethtool-util.c`, `src/shared/format-table.c`, `src/shared/machine-credential.c`, `src/shared/netif-util.c`, `src/shared/openssl-util.c`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/pkcs11-util.c`, `src/shared/tpm2-util.c`, `src/shared/user-record.c`, `src/shared/utmp-wtmp.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-cache.c`, `src/test/test-alloc-util.c`, `src/test/test-btrfs-physical-offset.c`, `src/test/test-iovec-util.c`, `src/test/test-memory-util.c`, `src/test/test-printf.c`, `src/test/test-random-util.c`, `src/test/test-seccomp.c`, `src/test/test-sigbus.c`, `src/test/test-siphash24.c`, `src/test/test-unaligned.c`, `src/test/test-user-util.c`, `src/timedate/timedated.c`, `src/udev/net/link-config.c`

## src/basic/mempool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pool` (struct, line 11)
  - `pool_ptr` (function, line 17) `static void* pool_ptr(struct pool *p)`
  - `mempool_alloc_tile` (function, line 21) `void* mempool_alloc_tile(struct mempool *mp)`
  - `mempool_alloc0_tile` (function, line 65) `void* mempool_alloc0_tile(struct mempool *mp)`
  - `mempool_free_tile` (function, line 74) `void* mempool_free_tile(struct mempool *mp, void *p)`
  - `pool_contains` (function, line 86) `static bool pool_contains(struct mempool *mp, struct pool *p, void *ptr)`
  - `pool_is_unused` (function, line 108) `static bool pool_is_unused(struct mempool *mp, struct pool *p)`
  - `pool_unlink` (function, line 130) `static void pool_unlink(struct mempool *mp, struct pool *p)`
  - `mempool_trim` (function, line 154) `void mempool_trim(struct mempool *mp)`
- Depends on: `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mempool.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`

## src/basic/mempool.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pool` (struct, line 6)
  - `mempool` (struct, line 8)
  - `mempool_alloc_tile` (function, line 15) `void* mempool_alloc_tile(struct mempool *mp);`
  - `mempool_alloc0_tile` (function, line 16) `void* mempool_alloc0_tile(struct mempool *mp);`
  - `mempool_free_tile` (function, line 17) `void* mempool_free_tile(struct mempool *mp, void *p);`
  - `mempool_trim` (function, line 27) `void mempool_trim(struct mempool *mp);`
  - `DEFINE_MEMPOOL` (macro, line 19) `#define DEFINE_MEMPOOL(pool_name, tile_type, alloc_at_least)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/hashmap.c`, `src/basic/mempool.c`, `src/shared/enable-mempool.c`, `src/test/test-mempool.c`, `src/test/test-set-disable-mempool.c`

## src/basic/memstream-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memstream_done` (function, line 9) `void memstream_done(MemStream *m)`
  - `memstream_init` (function, line 19) `FILE* memstream_init(MemStream *m)`
  - `memstream_finalize` (function, line 27) `int memstream_finalize(MemStream *m, char **ret_buf, size_t *ret_size)`
  - `memstream_dump_internal` (function, line 57) `int memstream_dump_internal(
                int level,
                int error,
              ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/memstream-util.h`

## src/basic/memstream-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MemStream` (struct, line 6)
  - `memstream_done` (function, line 12) `void memstream_done(MemStream *m);`
  - `memstream_init` (function, line 13) `FILE* memstream_init(MemStream *m);`
  - `memstream_finalize` (function, line 14) `int memstream_finalize(MemStream *m, char **ret_buf, size_t *ret_size);`
  - `memstream_dump_internal` (function, line 17) `int memstream_dump_internal( int level, int error, const char *file, int line, const char *func, MemStream *m);`
  - `memstream_dump` (macro, line 24) `#define memstream_dump(level, m)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/memstream-util.c`, `src/basic/string-util.c`, `src/busctl/busctl.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/fuzz-unit-file.c`, `src/core/manager-dump.c`, `src/coredump/coredump-context.c`, `src/fuzz/fuzz-json.c`, `src/journal/journalctl-authenticate.c`, `src/libsystemd-network/fuzz-lldp-rx.c`, `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-introspect.h`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-message.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/network/generator/network-generator.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/resolve/fuzz-resource-record.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-manager.c`, `src/resolve/test-dns-answer.c`, `src/resolve/test-dns-question.c`, `src/shared/bus-util.c`, `src/shared/calendarspec.c`, `src/shared/common-signal.c`, `src/shared/elf-util.c`, `src/shared/format-table.c`, `src/shared/openssl-util.c`, `src/test/test-memstream-util.c`, `src/udev/udev-rules.c`

## src/basic/missing-drm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DRM_IOCTL_SET_MASTER` (macro, line 5) `#  define DRM_IOCTL_SET_MASTER`
  - `DRM_IOCTL_DROP_MASTER` (macro, line 9) `#  define DRM_IOCTL_DROP_MASTER`
- Imported by: `src/login/logind-session-device.c`

## src/basic/missing-network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IPV4_MIN_MTU` (macro, line 8) `#define IPV4_MIN_MTU`
  - `LOOPBACK_IFINDEX` (macro, line 17) `#define LOOPBACK_IFINDEX`
  - `MAX_PHYS_ITEM_ID_LEN` (macro, line 22) `#define MAX_PHYS_ITEM_ID_LEN`
  - `BOND_MAX_ARP_TARGETS` (macro, line 27) `#define BOND_MAX_ARP_TARGETS`
  - `IEEE80211_MAX_SSID_LEN` (macro, line 32) `#define IEEE80211_MAX_SSID_LEN`
  - `NETLBL_NLTYPE_UNLABELED_NAME` (macro, line 37) `#define NETLBL_NLTYPE_UNLABELED_NAME`
- Depends on: `src/include/override/netinet/in.h`
- Imported by: `src/basic/parse-util.c`, `src/basic/socket-util.h`, `src/libsystemd/sd-netlink/netlink-types-genl.c`, `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/xfrm.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-netlabel.c`, `src/network/networkd-setlink.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-manager.c`, `src/shared/conf-parser.c`, `src/shared/loopback-setup.c`, `src/test/test-socket-netlink.c`

## src/basic/mkdir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkdirat_safe_internal` (function, line 21) `int mkdirat_safe_internal(
                int dir_fd,
                const char *path,
        ...`
  - `mkdirat_errno_wrapper` (function, line 83) `int mkdirat_errno_wrapper(int dirfd, const char *pathname, mode_t mode)`
  - `mkdirat_safe` (function, line 87) `int mkdirat_safe(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags)`
  - `mkdirat_parents_internal` (function, line 91) `int mkdirat_parents_internal(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, Mkd...`
  - `mkdir_parents_internal` (function, line 145) `int mkdir_parents_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gi...`
  - `mkdirat_parents` (function, line 166) `int mkdirat_parents(int dir_fd, const char *path, mode_t mode)`
  - `mkdir_parents_safe` (function, line 170) `int mkdir_parents_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, M...`
  - `mkdir_p_internal` (function, line 174) `int mkdir_p_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, Mkd...`
  - `mkdir_p` (function, line 198) `int mkdir_p(const char *path, mode_t mode)`
  - `mkdir_p_safe` (function, line 202) `int mkdir_p_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFl...`
  - `mkdir_p_root_full` (function, line 206) `int mkdir_p_root_full(const char *root, const char *p, uid_t uid, gid_t gid, mode_t m, usec_t ts,...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/btrfs.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`

## src/basic/mkdir.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MkdirFlags` (enum, line 6)
  - `mkdir_safe` (function, line 15) `static inline int mkdir_safe(const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags)`
  - `mkdir_parents` (function, line 19) `static inline int mkdir_parents(const char *path, mode_t mode)`
  - `mkdir_p_root` (function, line 26) `static inline int mkdir_p_root(const char *root, const char *p, uid_t uid, gid_t gid, mode_t m)`
  - `mkdir_safe_internal` (function, line 33) `static inline int mkdir_safe_internal(const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirF...`
  - `mkdirat_errno_wrapper` (function, line 12) `int mkdirat_errno_wrapper(int dirfd, const char *pathname, mode_t mode);`
  - `mkdirat_safe` (function, line 14) `int mkdirat_safe(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags);`
  - `mkdirat_parents` (function, line 18) `int mkdirat_parents(int dir_fd, const char *path, mode_t mode);`
  - `mkdir_parents_safe` (function, line 22) `int mkdir_parents_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags);`
  - `mkdir_p` (function, line 23) `int mkdir_p(const char *path, mode_t mode);`
  - `mkdir_p_safe` (function, line 24) `int mkdir_p_safe(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags);`
  - `mkdir_p_root_full` (function, line 25) `int mkdir_p_root_full(const char *root, const char *p, uid_t uid, gid_t gid, mode_t m, usec_t ts, Hashmap *subvolumes);`
  - `mkdirat_safe_internal` (function, line 32) `int mkdirat_safe_internal(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags, mkdirat_func_t _mkdir);`
  - `mkdirat_parents_internal` (function, line 36) `int mkdirat_parents_internal(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags, mkdirat_func_t _mkdirat);`
  - `mkdir_parents_internal` (function, line 37) `int mkdir_parents_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags, mkdirat_func_t _mkdir);`
  - `mkdir_p_internal` (function, line 38) `int mkdir_p_internal(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlags flags, mkdirat_func_t _mkdir);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-security.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/mkdir.c`, `src/basic/user-util.c`, `src/core/execute.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/dissect/dissect.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/journal-remote/journal-upload.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/network/generator/network-generator-main.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/userns-restrict.c`, `src/portable/portable.c`, `src/pstore/pstore.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolved-link.c`, `src/shared/cgroup-setup.c`, `src/shared/mkdir-label.h`, `src/shared/tpm2-util.c`, `src/shutdown/umount.c`, `src/ssh-generator/ssh-issue.c`, `src/sysext/sysext.c`, `src/sysupdate/sysupdate-transfer.c`, `src/test/test-chase.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-dev-setup.c`, `src/test/test-execute.c`, `src/test/test-fd-util.c`, `src/test/test-fs-util.c`, `src/test/test-install-root.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-os-util.c`, `src/test/test-path.c`, `src/tpm2-setup/tpm2-setup.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`

## src/basic/mountpoint-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_name_to_handle_at_fatal_error` (function, line 30) `bool is_name_to_handle_at_fatal_error(int err)`
  - `name_to_handle_at_loop` (function, line 48) `int name_to_handle_at_loop(
                int fd,
                const char *path,
           ...`
  - `name_to_handle_at` (function, line 65) `*
         * This improves on raw name_to_handle_at() also in one other regard: ret_handle and re...`
  - `name_to_handle_at_try_fid` (function, line 165) `int name_to_handle_at_try_fid(
                int fd,
                const char *path,
        ...`
  - `name_to_handle_at_u64` (function, line 188) `int name_to_handle_at_u64(int fd, const char *path, uint64_t *ret)`
  - `file_handle_equal` (function, line 209) `bool file_handle_equal(const struct file_handle *a, const struct file_handle *b)`
  - `file_handle_dup` (function, line 220) `struct file_handle* file_handle_dup(const struct file_handle *fh)`
  - `is_mount_point_at` (function, line 236) `int is_mount_point_at(int dir_fd, const char *path, int flags)`
  - `path_is_mount_point_full` (function, line 280) `int path_is_mount_point_full(const char *path, const char *root, int flags)`
  - `path_get_mnt_id_at_internal` (function, line 299) `static int path_get_mnt_id_at_internal(int dir_fd, const char *path, bool unique, uint64_t *ret)`
  - `path_get_mnt_id_at` (function, line 319) `int path_get_mnt_id_at(int dir_fd, const char *path, int *ret)`
  - `path_get_unique_mnt_id_at` (function, line 332) `int path_get_unique_mnt_id_at(int dir_fd, const char *path, uint64_t *ret)`
  - `fstype_is_network` (function, line 336) `bool fstype_is_network(const char *fstype)`
  - `fstype_needs_quota` (function, line 354) `bool fstype_needs_quota(const char *fstype)`
  - `fstype_is_api_vfs` (function, line 380) `bool fstype_is_api_vfs(const char *fstype)`
  - `fstype_is_blockdev_backed` (function, line 398) `bool fstype_is_blockdev_backed(const char *fstype)`
  - `fstype_is_ro` (function, line 408) `bool fstype_is_ro(const char *fstype)`
  - `fstype_can_discard` (function, line 418) `bool fstype_can_discard(const char *fstype)`
  - `fstype_norecovery_option` (function, line 430) `const char* fstype_norecovery_option(const char *fstype)`
  - `fstype_can_fmask_dmask` (function, line 460) `bool fstype_can_fmask_dmask(const char *fstype)`
  - `fstype_can_uid_gid` (function, line 469) `bool fstype_can_uid_gid(const char *fstype)`
  - `dev_is_devtmpfs` (function, line 488) `int dev_is_devtmpfs(void)`
  - `mount_fd` (function, line 531) `static int mount_fd(
                const char *source,
                int target_fd,
         ...`
  - `mount_nofollow` (function, line 555) `int mount_nofollow(
                const char *source,
                const char *target,
     ...`
  - `mount_propagation_flag_to_string` (function, line 582) `const char* mount_propagation_flag_to_string(unsigned long flags)`
  - `mount_propagation_flag_from_string` (function, line 598) `int mount_propagation_flag_from_string(const char *name, unsigned long *ret)`
  - `mount_propagation_flag_is_valid` (function, line 613) `bool mount_propagation_flag_is_valid(unsigned long flag)`
  - `mount_new_api_supported` (function, line 617) `bool mount_new_api_supported(void)`
  - `mount_option_supported` (function, line 632) `int mount_option_supported(const char *fstype, const char *key, const char *value)`
  - `path_below_api_vfs` (function, line 679) `bool path_below_api_vfs(const char *p)`
  - `yet` (function, line 34) `* the mount point is not triggered yet (EOVERFLOW, think autofs+nfs4), or some general name_to_handle_at() * flakiness (EINVAL). However other errors are not supposed to happen and therefore are consi`
  - `ORIGINAL_MAX_HANDLE_SZ` (macro, line 28) `#define ORIGINAL_MAX_HANDLE_SZ`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/filesystems.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/nulstr-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/unaligned.h`, `src/include/override/fcntl.h`, `src/include/override/sys/mount.h`

## src/basic/mountpoint-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `path_to_handle_u64` (function, line 40) `static inline int path_to_handle_u64(const char *path, uint64_t *ret)`
  - `fd_to_handle_u64` (function, line 43) `static inline int fd_to_handle_u64(int fd, uint64_t *ret)`
  - `path_get_mnt_id` (function, line 51) `static inline int path_get_mnt_id(const char *path, int *ret)`
  - `path_is_mount_point` (function, line 58) `static inline int path_is_mount_point(const char *path)`
  - `is_name_to_handle_at_fatal_error` (function, line 35) `bool is_name_to_handle_at_fatal_error(int err);`
  - `name_to_handle_at_loop` (function, line 37) `int name_to_handle_at_loop(int fd, const char *path, struct file_handle **ret_handle, int *ret_mnt_id, uint64_t *ret_unique_mnt_id, int flags);`
  - `name_to_handle_at_try_fid` (function, line 38) `int name_to_handle_at_try_fid(int fd, const char *path, struct file_handle **ret_handle, int *ret_mnt_id, uint64_t *ret_unique_mnt_id, int flags);`
  - `name_to_handle_at_u64` (function, line 39) `int name_to_handle_at_u64(int fd, const char *path, uint64_t *ret);`
  - `file_handle_equal` (function, line 47) `bool file_handle_equal(const struct file_handle *a, const struct file_handle *b);`
  - `file_handle_dup` (function, line 48) `struct file_handle* file_handle_dup(const struct file_handle *fh);`
  - `path_get_mnt_id_at` (function, line 50) `int path_get_mnt_id_at(int dir_fd, const char *path, int *ret);`
  - `path_get_unique_mnt_id_at` (function, line 54) `int path_get_unique_mnt_id_at(int dir_fd, const char *path, uint64_t *ret);`
  - `is_mount_point_at` (function, line 56) `int is_mount_point_at(int dir_fd, const char *path, int flags);`
  - `path_is_mount_point_full` (function, line 57) `int path_is_mount_point_full(const char *path, const char *root, int flags);`
  - `fstype_is_network` (function, line 62) `bool fstype_is_network(const char *fstype);`
  - `fstype_needs_quota` (function, line 63) `bool fstype_needs_quota(const char *fstype);`
  - `fstype_is_api_vfs` (function, line 64) `bool fstype_is_api_vfs(const char *fstype);`
  - `fstype_is_blockdev_backed` (function, line 65) `bool fstype_is_blockdev_backed(const char *fstype);`
  - `fstype_is_ro` (function, line 66) `bool fstype_is_ro(const char *fsype);`
  - `fstype_can_discard` (function, line 67) `bool fstype_can_discard(const char *fstype);`
  - `fstype_can_uid_gid` (function, line 68) `bool fstype_can_uid_gid(const char *fstype);`
  - `fstype_can_fmask_dmask` (function, line 69) `bool fstype_can_fmask_dmask(const char *fstype);`
  - `fstype_norecovery_option` (function, line 71) `const char* fstype_norecovery_option(const char *fstype);`
  - `dev_is_devtmpfs` (function, line 73) `int dev_is_devtmpfs(void);`
  - `mount_nofollow` (function, line 75) `int mount_nofollow( const char *source, const char *target, const char *filesystemtype, unsigned long mountflags, const void *data);`
  - `mount_propagation_flag_to_string` (function, line 82) `const char* mount_propagation_flag_to_string(unsigned long flags);`
  - `mount_propagation_flag_from_string` (function, line 83) `int mount_propagation_flag_from_string(const char *name, unsigned long *ret);`
  - `mount_propagation_flag_is_valid` (function, line 84) `bool mount_propagation_flag_is_valid(unsigned long flag);`
  - `mount_new_api_supported` (function, line 86) `bool mount_new_api_supported(void);`
  - `mount_option_supported` (function, line 88) `int mount_option_supported(const char *fstype, const char *key, const char *value);`
  - `path_below_api_vfs` (function, line 90) `bool path_below_api_vfs(const char *p);`
  - `TMPFS_LIMITS_DEV` (macro, line 10) `#define TMPFS_LIMITS_DEV`
  - `TMPFS_LIMITS_PRIVATE_DEV` (macro, line 14) `#define TMPFS_LIMITS_PRIVATE_DEV`
  - `TMPFS_LIMITS_EMPTY_OR_ALMOST` (macro, line 17) `#define TMPFS_LIMITS_EMPTY_OR_ALMOST`
  - `TMPFS_LIMITS_SYS` (macro, line 18) `#define TMPFS_LIMITS_SYS`
  - `TMPFS_LIMITS_RUN` (macro, line 22) `#define TMPFS_LIMITS_RUN`
  - `NESTED_TMPFS_LIMITS` (macro, line 28) `#define NESTED_TMPFS_LIMITS`
  - `TMPFS_LIMITS_VAR` (macro, line 31) `#define TMPFS_LIMITS_VAR`
  - `TMPFS_LIMITS_ROOTFS` (macro, line 32) `#define TMPFS_LIMITS_ROOTFS`
  - `TMPFS_LIMITS_VOLATILE_STATE` (macro, line 33) `#define TMPFS_LIMITS_VOLATILE_STATE`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/pidfd-util.c`, `src/basic/process-util.c`, `src/basic/recurse-dir.c`, `src/basic/stat-util.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/dbus-execute.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/import-creds.c`, `src/core/load-fragment.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/unit.c`, `src/core/varlink-execute.c`, `src/dissect/dissect.c`, `src/fstab-generator/fstab-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/growfs.c`, `src/home/user-record-util.c`, `src/journal/journalctl.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/test-device-util.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-json/json-util.c`, `src/login/user-runtime-dir.c`, `src/mount/mount-tool.c`, `src/mstack/mstack-tool.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-restrict.c`, `src/repart/repart.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/cgroup-show.c`, `src/shared/condition.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/generator.c`, `src/shared/lsm-util.c`, `src/shared/machine-id-setup.c`, `src/shared/mkfs-util.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/parse-helpers.c`, `src/shared/pcrextend-util.c`, `src/shared/rm-rf.c`, `src/shared/snapshot-util.c`, `src/shared/switch-root.c`, `src/shared/tar-util.c`, `src/shutdown/umount.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-logind.c`, `src/test/test-cgroup-util.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-stat-util.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/test-udev-format.c`, `src/udev/test-udev-spawn.c`, `src/validatefs/validatefs.c`, `src/volatile-root/volatile-root.c`

## src/basic/namespace-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clone_flag_to_namespace_type` (function, line 45) `NamespaceType clone_flag_to_namespace_type(unsigned long clone_flag)`
  - `namespace_type_supported` (function, line 53) `bool namespace_type_supported(NamespaceType type)`
  - `pidref_namespace_open_by_type_internal` (function, line 60) `static int pidref_namespace_open_by_type_internal(const PidRef *pidref, NamespaceType type, bool ...`
  - `pidref_namespace_open_by_type` (function, line 117) `int pidref_namespace_open_by_type(const PidRef *pidref, NamespaceType type)`
  - `namespace_open_by_type` (function, line 121) `int namespace_open_by_type(NamespaceType type)`
  - `pidref_namespace_open` (function, line 134) `int pidref_namespace_open(
                const PidRef *pidref,
                int *ret_pidns_f...`
  - `namespace_open` (function, line 213) `int namespace_open(
                pid_t pid,
                int *ret_pidns_fd,
               ...`
  - `namespace_enter` (function, line 231) `int namespace_enter(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd)`
  - `fd_is_namespace` (function, line 331) `int fd_is_namespace(int fd, NamespaceType type)`
  - `is_our_namespace` (function, line 357) `int is_our_namespace(int fd, NamespaceType type)`
  - `are_our_namespaces` (function, line 376) `int are_our_namespaces(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd)`
  - `namespace_is_init` (function, line 412) `int namespace_is_init(NamespaceType type)`
  - `pidref_in_same_namespace` (function, line 439) `int pidref_in_same_namespace(PidRef *pid1, PidRef *pid2, NamespaceType type)`
  - `in_same_namespace` (function, line 468) `int in_same_namespace(pid_t pid1, pid_t pid2, NamespaceType type)`
  - `namespace_get_leader` (function, line 476) `int namespace_get_leader(PidRef *pidref, NamespaceType type, PidRef *ret)`
  - `detach_mount_namespace` (function, line 519) `int detach_mount_namespace(void)`
  - `detach_mount_namespace_harder` (function, line 536) `int detach_mount_namespace_harder(uid_t target_uid, gid_t target_gid)`
  - `detach_mount_namespace_userns` (function, line 589) `int detach_mount_namespace_userns(int userns_fd)`
  - `parse_userns_uid_range` (function, line 604) `int parse_userns_uid_range(const char *s, uid_t *ret_uid_shift, uid_t *ret_uid_range)`
  - `userns_acquire_empty` (function, line 642) `int userns_acquire_empty(void)`
  - `userns_acquire` (function, line 654) `int userns_acquire(const char *uid_map, const char *gid_map, bool setgroups_deny)`
  - `userns_acquire_self_root` (function, line 691) `int userns_acquire_self_root(void)`
  - `userns_enter_and_pin` (function, line 706) `int userns_enter_and_pin(int userns_fd, PidRef *ret)`
  - `userns_supported` (function, line 761) `bool userns_supported(void)`
  - `userns_get_base_uid` (function, line 765) `int userns_get_base_uid(int userns_fd, uid_t *ret_uid, gid_t *ret_gid)`
  - `process_is_owned_by_uid` (function, line 796) `int process_is_owned_by_uid(const PidRef *pidref, uid_t uid)`
  - `is_idmapping_supported` (function, line 851) `int is_idmapping_supported(const char *path)`
  - `netns_acquire` (function, line 895) `int netns_acquire(void)`
  - `first` (function, line 283) `* user namespace first (if we got one) to get CAP_SYS_ADMIN within the child user namespace, * and then hope the other namespaces are owned by the child user namespace. If they aren't, * we'll just ge`
  - `pidref_get_ppid_as_pidref` (function, line 480) `* pidref_get_ppid_as_pidref() calls those anyway */ assert(type >= 0 && type < _NAMESPACE_TYPE_MAX);`
  - `mounts` (function, line 521) `* propagation first to MS_SLAVE for all mounts (disabling propagation), and then back to MS_SHARED * (so that we create a new peer group). */ if (unshare(CLONE_NEWNS) < 0) return log_debug_errno(errno`
  - `pid_namespace_path` (macro, line 43) `#define pid_namespace_path(pid, type)`
- Depends on: `src/basic/capability-util.h`, `src/basic/dlfcn-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/override/fcntl.h`, `src/include/override/linux/nsfs.h`, `src/include/override/sched.h`, `src/include/override/sys/mount.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/namespace-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `namespace_info` (struct, line 19)
  - `NamespaceType` (enum, line 6)
  - `userns_shift_range_valid` (function, line 66) `static inline bool userns_shift_range_valid(uid_t shift, uid_t range)`
  - `namespace_type_supported` (function, line 29) `bool namespace_type_supported(NamespaceType type);`
  - `pidref_namespace_open_by_type` (function, line 31) `int pidref_namespace_open_by_type(const PidRef *pidref, NamespaceType type);`
  - `namespace_open_by_type` (function, line 32) `int namespace_open_by_type(NamespaceType type);`
  - `pidref_namespace_open` (function, line 34) `int pidref_namespace_open( const PidRef *pidref, int *ret_pidns_fd, int *ret_mntns_fd, int *ret_netns_fd, int *ret_userns_fd, int *ret_root_fd);`
  - `namespace_open` (function, line 41) `int namespace_open( pid_t pid, int *ret_pidns_fd, int *ret_mntns_fd, int *ret_netns_fd, int *ret_userns_fd, int *ret_root_fd);`
  - `namespace_enter` (function, line 49) `int namespace_enter(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd);`
  - `fd_is_namespace` (function, line 51) `int fd_is_namespace(int fd, NamespaceType type);`
  - `is_our_namespace` (function, line 52) `int is_our_namespace(int fd, NamespaceType type);`
  - `are_our_namespaces` (function, line 53) `int are_our_namespaces(int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd);`
  - `namespace_is_init` (function, line 55) `int namespace_is_init(NamespaceType type);`
  - `pidref_in_same_namespace` (function, line 57) `int pidref_in_same_namespace(PidRef *pid1, PidRef *pid2, NamespaceType type);`
  - `in_same_namespace` (function, line 58) `int in_same_namespace(pid_t pid1, pid_t pid2, NamespaceType type);`
  - `namespace_get_leader` (function, line 60) `int namespace_get_leader(PidRef *pidref, NamespaceType type, PidRef *ret);`
  - `detach_mount_namespace` (function, line 62) `int detach_mount_namespace(void);`
  - `detach_mount_namespace_harder` (function, line 63) `int detach_mount_namespace_harder(uid_t target_uid, gid_t target_gid);`
  - `detach_mount_namespace_userns` (function, line 64) `int detach_mount_namespace_userns(int userns_fd);`
  - `parse_userns_uid_range` (function, line 81) `int parse_userns_uid_range(const char *s, uid_t *ret_uid_shift, uid_t *ret_uid_range);`
  - `userns_acquire_empty` (function, line 83) `int userns_acquire_empty(void);`
  - `userns_acquire` (function, line 84) `int userns_acquire(const char *uid_map, const char *gid_map, bool setgroups_deny);`
  - `userns_acquire_self_root` (function, line 85) `int userns_acquire_self_root(void);`
  - `userns_enter_and_pin` (function, line 86) `int userns_enter_and_pin(int userns_fd, PidRef *ret);`
  - `userns_supported` (function, line 87) `bool userns_supported(void);`
  - `userns_get_base_uid` (function, line 89) `int userns_get_base_uid(int userns_fd, uid_t *ret_uid, gid_t *ret_gid);`
  - `process_is_owned_by_uid` (function, line 91) `int process_is_owned_by_uid(const PidRef *pidref, uid_t uid);`
  - `is_idmapping_supported` (function, line 93) `int is_idmapping_supported(const char *path);`
  - `netns_acquire` (function, line 95) `int netns_acquire(void);`
  - `proc_name` (variable, line 19) `extern const struct namespace_info { const char *proc_name;`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-unit-shell.c`, `src/basic/namespace-util.c`, `src/basic/process-util.c`, `src/basic/terminal-util.c`, `src/basic/uid-range.c`, `src/basic/virt.c`, `src/core/dbus-unit.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/namespace.c`, `src/core/socket.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/dissect/dissect.c`, `src/home/homework-mount.c`, `src/import/import-common.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/mountfsd/mountwork.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-restrict.c`, `src/portable/portable.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/hostname-setup.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-util.c`, `src/shared/nsflags.c`, `src/shared/nsresource.c`, `src/shared/seccomp-util.c`, `src/shared/socket-netlink.c`, `src/shared/tests.c`, `src/test/test-fd-util.c`, `src/test/test-loop-block.c`, `src/test/test-namespace-util.c`, `src/test/test-namespace.c`, `src/test/test-nsresource.c`, `src/test/test-process-util.c`, `src/udev/test-udev-rule-runner.c`, `src/vmspawn/vmspawn.c`

## src/basic/nulstr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nulstr_get` (function, line 9) `const char* nulstr_get(const char *nulstr, const char *needle)`
  - `strv_parse_nulstr_full` (function, line 20) `char** strv_parse_nulstr_full(const char *s, size_t l, bool drop_trailing_nuls)`
  - `strv_split_nulstr` (function, line 73) `char** strv_split_nulstr(const char *s)`
  - `strv_make_nulstr` (function, line 88) `int strv_make_nulstr(char * const *l, char **ret, size_t *ret_size)`
  - `STRV_FOREACH` (function, line 104) `STRV_FOREACH(i, l)`
  - `set_make_nulstr` (function, line 134) `int set_make_nulstr(Set *s, char **ret, size_t *ret_size)`
  - `strv_parse_nulstr` (function, line 94) `* strv_parse_nulstr() and in NULSTR_FOREACH()/strv_split_nulstr() contexts, i.e. with and without a * size parameter. In the former case we can include empty strings, in the latter case we cannot (as `
- Depends on: `src/basic/alloc-util.h`, `src/basic/nulstr-util.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`

## src/basic/nulstr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `nulstr_contains` (function, line 15) `static inline bool nulstr_contains(const char *nulstr, const char *needle)`
  - `strv_parse_nulstr` (function, line 20) `static inline char** strv_parse_nulstr(const char *s, size_t l)`
  - `strv_from_nulstr` (function, line 24) `static inline int strv_from_nulstr(char ***ret, const char *nulstr)`
  - `nulstr_get` (function, line 14) `const char* nulstr_get(const char *nulstr, const char *needle);`
  - `strv_parse_nulstr_full` (function, line 19) `char** strv_parse_nulstr_full(const char *s, size_t l, bool drop_trailing_nuls);`
  - `strv_split_nulstr` (function, line 23) `char** strv_split_nulstr(const char *s);`
  - `strv_make_nulstr` (function, line 37) `int strv_make_nulstr(char * const *l, char **ret, size_t *ret_size);`
  - `set_make_nulstr` (function, line 38) `int set_make_nulstr(Set *s, char **ret, size_t *ret_size);`
  - `NULSTR_FOREACH` (macro, line 8) `#define NULSTR_FOREACH(i, l)`
  - `NULSTR_FOREACH_PAIR` (macro, line 11) `#define NULSTR_FOREACH_PAIR(i, j, l)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/string.h`
- Imported by: `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-syscall-filter.c`, `src/basic/conf-files.c`, `src/basic/fileio.c`, `src/basic/mountpoint-util.c`, `src/basic/nulstr-util.c`, `src/basic/process-util.c`, `src/basic/xattr-util.c`, `src/core/bpf-devices.c`, `src/core/bpf-restrict-fs.c`, `src/core/cgroup.c`, `src/core/load-fragment.c`, `src/core/namespace.c`, `src/cryptsetup/cryptsetup.c`, `src/delta/delta.c`, `src/home/homework-fscrypt.c`, `src/hostname/hostnamed.c`, `src/journal/journalctl-util.c`, `src/journal/journald-client.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-path/sd-path.c`, `src/login/pam_systemd_loadkey.c`, `src/machine/machinectl.c`, `src/mountfsd/mountwork.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/shared/ask-password-api.c`, `src/shared/base-filesystem.c`, `src/shared/cgroup-show.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/fstab-util.c`, `src/shared/hwdb-util.c`, `src/shared/import-util.c`, `src/shared/portable-util.c`, `src/shared/seccomp-util.c`, `src/shared/tar-util.c`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/test/test-compress-benchmark.c`, `src/test/test-condition.c`, `src/test/test-hashmap-plain.c`, `src/test/test-nulstr-util.c`, `src/test/test-proc-cmdline.c`, `src/test/test-sd-hwdb.c`, `src/test/test-seccomp.c`, `src/test/test-strbuf.c`, `src/test/test-xattr-util.c`, `src/udev/udev-rules.c`

## src/basic/ordered-set.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ordered_set_ensure_allocated` (function, line 11) `int ordered_set_ensure_allocated(OrderedSet **s, const struct hash_ops *ops)`
  - `ordered_set_ensure_put` (function, line 22) `int ordered_set_ensure_put(OrderedSet **s, const struct hash_ops *ops, void *p)`
  - `ordered_set_consume` (function, line 32) `int ordered_set_consume(OrderedSet *s, void *p)`
  - `ordered_set_put_strdup_full` (function, line 42) `int ordered_set_put_strdup_full(OrderedSet **s, const struct hash_ops *hash_ops, const char *p)`
  - `ordered_set_put_strdupv_full` (function, line 63) `int ordered_set_put_strdupv_full(OrderedSet **s, const struct hash_ops *hash_ops, char **l)`
  - `STRV_FOREACH` (function, line 68) `STRV_FOREACH(i, l)`
  - `ordered_set_put_string_set_full` (function, line 79) `int ordered_set_put_string_set_full(OrderedSet **s, const struct hash_ops *hash_ops, OrderedSet *l)`
  - `ORDERED_SET_FOREACH` (function, line 87) `ORDERED_SET_FOREACH(p, l)`
  - `ordered_set_print` (function, line 98) `void ordered_set_print(FILE *f, const char *field, OrderedSet *s)`
- Depends on: `src/basic/fileio.h`, `src/basic/ordered-set.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/musl/string.h`

## src/basic/ordered-set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OrderedSet` (type_alias, line 6) `typedef struct OrderedSet OrderedSet;`
  - `ordered_set_new` (function, line 9) `static inline OrderedSet* ordered_set_new(const struct hash_ops *ops)`
  - `ordered_set_clear` (function, line 17) `static inline void ordered_set_clear(OrderedSet *s)`
  - `ordered_set_free` (function, line 21) `static inline OrderedSet* ordered_set_free(OrderedSet *s)`
  - `ordered_set_contains` (function, line 25) `static inline int ordered_set_contains(OrderedSet *s, const void *p)`
  - `ordered_set_put` (function, line 29) `static inline int ordered_set_put(OrderedSet *s, void *p)`
  - `ordered_set_get` (function, line 33) `static inline void *ordered_set_get(OrderedSet *s, const void *p)`
  - `ordered_set_size` (function, line 37) `static inline unsigned ordered_set_size(OrderedSet *s)`
  - `ordered_set_isempty` (function, line 41) `static inline bool ordered_set_isempty(OrderedSet *s)`
  - `ordered_set_iterate` (function, line 45) `static inline bool ordered_set_iterate(OrderedSet *s, Iterator *i, void **value)`
  - `ordered_set_remove` (function, line 49) `static inline void* ordered_set_remove(OrderedSet *s, void *p)`
  - `ordered_set_first` (function, line 53) `static inline void* ordered_set_first(OrderedSet *s)`
  - `ordered_set_steal_first` (function, line 57) `static inline void* ordered_set_steal_first(OrderedSet *s)`
  - `ordered_set_get_strv` (function, line 61) `static inline char** ordered_set_get_strv(OrderedSet *s)`
  - `ordered_set_reserve` (function, line 65) `static inline int ordered_set_reserve(OrderedSet *s, unsigned entries_add)`
  - `ordered_set_ensure_allocated` (function, line 13) `int ordered_set_ensure_allocated(OrderedSet **s, const struct hash_ops *ops);`
  - `ordered_set_ensure_put` (function, line 15) `int ordered_set_ensure_put(OrderedSet **s, const struct hash_ops *ops, void *p);`
  - `ordered_set_consume` (function, line 69) `int ordered_set_consume(OrderedSet *s, void *p);`
  - `ordered_set_put_strdup_full` (function, line 71) `int ordered_set_put_strdup_full(OrderedSet **s, const struct hash_ops *hash_ops, const char *p);`
  - `ordered_set_put_strdupv_full` (function, line 73) `int ordered_set_put_strdupv_full(OrderedSet **s, const struct hash_ops *hash_ops, char **l);`
  - `ordered_set_put_string_set_full` (function, line 75) `int ordered_set_put_string_set_full(OrderedSet **s, const struct hash_ops *hash_ops, OrderedSet *l);`
  - `ordered_set_print` (function, line 78) `void ordered_set_print(FILE *f, const char *field, OrderedSet *s);`
  - `ordered_set_put_strdup` (macro, line 72) `#define ordered_set_put_strdup(s, p)`
  - `ordered_set_put_strdupv` (macro, line 74) `#define ordered_set_put_strdupv(s, l)`
  - `ordered_set_put_string_set` (macro, line 76) `#define ordered_set_put_string_set(s, l)`
  - `_ORDERED_SET_FOREACH` (macro, line 80) `#define _ORDERED_SET_FOREACH(e, s, i)`
  - `ORDERED_SET_FOREACH` (macro, line 82) `#define ORDERED_SET_FOREACH(e, s)`
  - `_cleanup_ordered_set_free_` (macro, line 87) `#define _cleanup_ordered_set_free_`
- Depends on: `src/basic/basic-forward.h`, `src/basic/hashmap.h`
- Imported by: `src/basic/ordered-set.c`, `src/core/dbus-execute.c`, `src/core/exec-credential.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/load-fragment.c`, `src/core/varlink-execute.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/import/pull-oci.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/modules-load/modules-load.c`, `src/network/netdev/bond.c`, `src/network/networkctl-misc.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-dns.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/network/networkd-state-file.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`, `src/network/test-networkd-conf.c`, `src/pcrlock/pcrlock.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/shared/bus-object.c`, `src/shared/dns-answer.h`, `src/shared/dns-configuration.c`, `src/shared/tpm2-util.c`, `src/test/test-json.c`, `src/test/test-ordered-set.c`

## src/basic/origin-id.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `origin_id_initialize` (function, line 18) `static void origin_id_initialize(void)`
  - `origin_id_query` (function, line 22) `static uint64_t origin_id_query(void)`
  - `_DEFINE_ORIGIN_ID_HELPERS` (macro, line 15) `#define _DEFINE_ORIGIN_ID_HELPERS(type, name, scope)`
  - `DEFINE_ORIGIN_ID_HELPERS` (macro, line 33) `#define DEFINE_ORIGIN_ID_HELPERS(type, name)`
  - `DEFINE_PRIVATE_ORIGIN_ID_HELPERS` (macro, line 36) `#define DEFINE_PRIVATE_ORIGIN_ID_HELPERS(type, name)`
- Depends on: `src/basic/process-util.h`, `src/basic/random-util.h`
- Imported by: `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/sd-journal.c`

## src/basic/os-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `image_name_is_valid` (function, line 48) `bool image_name_is_valid(const char *s)`
  - `path_extract_image_name` (function, line 65) `int path_extract_image_name(const char *path, char **ret)`
  - `path_is_extension_tree` (function, line 93) `int path_is_extension_tree(ImageClass image_class, const char *path, const char *extension, bool ...`
  - `fd_is_os_tree` (function, line 117) `int fd_is_os_tree(int fd)`
  - `extension_release_strict_xattr_value` (function, line 137) `static int extension_release_strict_xattr_value(int extension_release_fd, const char *extension_r...`
  - `open_os_release_at` (function, line 167) `int open_os_release_at(int rfd, char **ret_path, int *ret_fd)`
  - `FOREACH_STRING` (function, line 177) `FOREACH_STRING(path, "/etc/os-release", "/usr/lib/os-release")`
  - `open_os_release` (function, line 186) `int open_os_release(const char *root, char **ret_path, int *ret_fd)`
  - `open_extension_release_at` (function, line 213) `int open_extension_release_at(
                int rfd,
                ImageClass image_class,
 ...`
  - `FOREACH_DIRENT` (function, line 256) `FOREACH_DIRENT(de, dir, return -errno)`
  - `open_extension_release` (function, line 327) `int open_extension_release(
                const char *root,
                ImageClass image_cl...`
  - `parse_extension_release_atv` (function, line 362) `static int parse_extension_release_atv(
                int rfd,
                ImageClass image...`
  - `parse_extension_release_at_sentinel` (function, line 382) `int parse_extension_release_at_sentinel(
                int rfd,
                ImageClass imag...`
  - `parse_extension_release_sentinel` (function, line 400) `int parse_extension_release_sentinel(
                const char *root,
                ImageClas...`
  - `load_os_release_pairs_with_prefix` (function, line 424) `int load_os_release_pairs_with_prefix(const char *root, const char *prefix, char ***ret)`
  - `STRV_FOREACH_PAIR` (function, line 432) `STRV_FOREACH_PAIR(p, q, os_release_pairs)`
  - `load_extension_release_pairs` (function, line 453) `int load_extension_release_pairs(const char *root, ImageClass image_class, const char *extension,...`
  - `os_release_support_ended` (function, line 465) `int os_release_support_ended(const char *support_end, bool quiet, usec_t *ret_eol)`
  - `os_release_pretty_name` (function, line 507) `const char* os_release_pretty_name(const char *pretty_name, const char *name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/basic/xattr-util.h`, `src/include/musl/stdlib.h`

## src/basic/os-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ImageClass` (enum, line 6)
  - `path_is_os_tree` (function, line 27) `static inline int path_is_os_tree(const char *path)`
  - `load_os_release_pairs` (function, line 50) `static inline int load_os_release_pairs(const char *root, char ***ret)`
  - `path_extract_image_name` (function, line 24) `int path_extract_image_name(const char *path, char **ret);`
  - `path_is_extension_tree` (function, line 26) `int path_is_extension_tree(ImageClass image_class, const char *path, const char *extension, bool relax_extension_release_check);`
  - `fd_is_os_tree` (function, line 30) `int fd_is_os_tree(int fd);`
  - `open_extension_release` (function, line 32) `int open_extension_release(const char *root, ImageClass image_class, const char *extension, bool relax_extension_release_check, char **ret_path, int *ret_fd);`
  - `open_extension_release_at` (function, line 33) `int open_extension_release_at(int rfd, ImageClass image_class, const char *extension, bool relax_extension_release_check, char **ret_path, int *ret_fd);`
  - `open_os_release` (function, line 34) `int open_os_release(const char *root, char **ret_path, int *ret_fd);`
  - `open_os_release_at` (function, line 35) `int open_os_release_at(int rfd, char **ret_path, int *ret_fd);`
  - `load_os_release_pairs_with_prefix` (function, line 53) `int load_os_release_pairs_with_prefix(const char *root, const char *prefix, char ***ret);`
  - `os_release_support_ended` (function, line 55) `int os_release_support_ended(const char *support_end, bool quiet, usec_t *ret_eol);`
  - `os_release_pretty_name` (function, line 57) `const char* os_release_pretty_name(const char *pretty_name, const char *name);`
  - `parse_extension_release` (macro, line 38) `#define parse_extension_release(root, image_class, extension, relax_extension_release_check, ...)`
  - `parse_os_release` (macro, line 40) `#define parse_os_release(root, ...)`
  - `parse_extension_release_at` (macro, line 44) `#define parse_extension_release_at(rfd, image_class, extension, relax_extension_release_check, ...)`
  - `parse_os_release_at` (macro, line 46) `#define parse_os_release_at(rfd, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-plot.c`, `src/basic/hostname-util.c`, `src/basic/os-util.c`, `src/busctl/busctl.c`, `src/core/dbus-manager.c`, `src/core/main.c`, `src/core/namespace.c`, `src/core/taint.c`, `src/factory-reset/factory-reset-tool.c`, `src/firstboot/firstboot.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/hostname/hostnamed.c`, `src/import/import-common.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/pull-common.c`, `src/journal-remote/journal-gatewayd.c`, `src/login/logind-dbus.c`, `src/machine/image-dbus.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/mountfsd/mountwork.c`, `src/nspawn/nspawn.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/portable/portabled-image-bus.c`, `src/shared/boot-entry.c`, `src/shared/condition.c`, `src/shared/discover-image.c`, `src/shared/discover-image.h`, `src/shared/dissect-image.c`, `src/shared/extension-util.c`, `src/shared/factory-reset.c`, `src/shared/mount-util.c`, `src/shared/prompt-util.c`, `src/shared/specifier.c`, `src/sleep/sleep.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/test/test-condition.c`, `src/test/test-os-util.c`

## src/basic/parse-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `table` (struct, line 171)
  - `parse_boolean` (function, line 23) `int parse_boolean(const char *v)`
  - `parse_tristate_full` (function, line 48) `int parse_tristate_full(const char *v, const char *third, int *ret)`
  - `parse_pid` (function, line 66) `int parse_pid(const char *s, pid_t *ret)`
  - `parse_mode` (function, line 90) `int parse_mode(const char *s, mode_t *ret)`
  - `parse_ifindex` (function, line 112) `int parse_ifindex(const char *s)`
  - `parse_mtu` (function, line 126) `int parse_mtu(int family, const char *s, uint32_t *ret)`
  - `parse_size` (function, line 155) `int parse_size(const char *t, uint64_t base, uint64_t *size)`
  - `parse_sector_size` (function, line 283) `int parse_sector_size(const char *t, uint64_t *ret)`
  - `parse_range` (function, line 303) `int parse_range(const char *t, unsigned *lower, unsigned *upper)`
  - `parse_errno` (function, line 340) `int parse_errno(const char *t)`
  - `parse_fd` (function, line 360) `int parse_fd(const char *t)`
  - `parse_user_shell` (function, line 375) `int parse_user_shell(const char *s, char **ret_sh, bool *ret_copy)`
  - `mangle_base` (function, line 398) `static const char *mangle_base(const char *s, unsigned *base)`
  - `safe_atou_full` (function, line 424) `int safe_atou_full(const char *s, unsigned base, unsigned *ret_u)`
  - `safe_atou_bounded` (function, line 475) `int safe_atou_bounded(const char *s, unsigned min, unsigned max, unsigned *ret)`
  - `safe_atoi` (function, line 490) `int safe_atoi(const char *s, int *ret_i)`
  - `safe_atollu_full` (function, line 515) `int safe_atollu_full(const char *s, unsigned base, unsigned long long *ret_llu)`
  - `safe_atolli` (function, line 553) `int safe_atolli(const char *s, long long *ret_lli)`
  - `safe_atou8_full` (function, line 576) `int safe_atou8_full(const char *s, unsigned base, uint8_t *ret)`
  - `safe_atou16_full` (function, line 590) `int safe_atou16_full(const char *s, unsigned base, uint16_t *ret)`
  - `safe_atoi16` (function, line 604) `int safe_atoi16(const char *s, int16_t *ret)`
  - `safe_atod` (function, line 629) `int safe_atod(const char *s, double *ret_d)`
  - `parse_fractional_part_u` (function, line 653) `int parse_fractional_part_u(const char **p, size_t digits, unsigned *res)`
  - `parse_nice` (function, line 688) `int parse_nice(const char *s, int *ret)`
  - `parse_ip_port` (function, line 702) `int parse_ip_port(const char *s, uint16_t *ret)`
  - `parse_ip_port_range` (function, line 718) `int parse_ip_port_range(const char *s, uint16_t *low, uint16_t *high, bool allow_zero)`
  - `parse_oom_score_adjust` (function, line 741) `int parse_oom_score_adjust(const char *s, int *ret)`
  - `store_loadavg_fixed_point` (function, line 758) `int store_loadavg_fixed_point(unsigned long i, unsigned long f, loadavg_t *ret)`
  - `parse_loadavg_fixed_point` (function, line 774) `int parse_loadavg_fixed_point(const char *s, loadavg_t *ret)`
  - `nft_identifier_valid` (function, line 802) `bool nft_identifier_valid(const char *id)`
  - `parse_capability_set` (function, line 815) `int parse_capability_set(const char *s, uint64_t initial, uint64_t *current)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/errno-list.h`, `src/basic/extract-word.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/missing-network.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/ipv6.h`, `src/include/uapi/linux/netfilter/nf_tables.h`

## src/basic/parse-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `loadavg_t` (type_alias, line 5) `typedef unsigned long loadavg_t;`
  - `parse_tristate` (function, line 10) `static inline int parse_tristate(const char *v, int *ret)`
  - `safe_atou` (function, line 34) `static inline int safe_atou(const char *s, unsigned *ret_u)`
  - `safe_atou8` (function, line 45) `static inline int safe_atou8(const char *s, uint8_t *ret)`
  - `safe_atou16` (function, line 51) `static inline int safe_atou16(const char *s, uint16_t *ret)`
  - `safe_atoux16` (function, line 55) `static inline int safe_atoux16(const char *s, uint16_t *ret)`
  - `safe_atou32_full` (function, line 61) `static inline int safe_atou32_full(const char *s, unsigned base, uint32_t *ret_u)`
  - `safe_atou32` (function, line 66) `static inline int safe_atou32(const char *s, uint32_t *ret_u)`
  - `safe_atoi32` (function, line 70) `static inline int safe_atoi32(const char *s, int32_t *ret_i)`
  - `safe_atollu` (function, line 77) `static inline int safe_atollu(const char *s, unsigned long long *ret_llu)`
  - `safe_atou64` (function, line 81) `static inline int safe_atou64(const char *s, uint64_t *ret_u)`
  - `safe_atoi64` (function, line 86) `static inline int safe_atoi64(const char *s, int64_t *ret_i)`
  - `safe_atoux64` (function, line 91) `static inline int safe_atoux64(const char *s, uint64_t *ret)`
  - `safe_atolu_full` (function, line 97) `static inline int safe_atolu_full(const char *s, unsigned base, unsigned long *ret_u)`
  - `safe_atoli` (function, line 101) `static inline int safe_atoli(const char *s, long *ret_u)`
  - `safe_atolu_full` (function, line 106) `static inline int safe_atolu_full(const char *s, unsigned base, unsigned long *ret_u)`
  - `safe_atoli` (function, line 110) `static inline int safe_atoli(const char *s, long *ret_u)`
  - `safe_atolu` (function, line 116) `static inline int safe_atolu(const char *s, unsigned long *ret_u)`
  - `safe_atozu` (function, line 121) `static inline int safe_atozu(const char *s, size_t *ret_u)`
  - `safe_atozu` (function, line 126) `static inline int safe_atozu(const char *s, size_t *ret_u)`
  - `parse_tristate_full` (function, line 9) `int parse_tristate_full(const char *v, const char *third, int *ret);`
  - `parse_pid` (function, line 13) `int parse_pid(const char *s, pid_t *ret);`
  - `parse_mode` (function, line 14) `int parse_mode(const char *s, mode_t *ret);`
  - `parse_ifindex` (function, line 15) `int parse_ifindex(const char *s);`
  - `parse_mtu` (function, line 16) `int parse_mtu(int family, const char *s, uint32_t *ret);`
  - `parse_size` (function, line 18) `int parse_size(const char *t, uint64_t base, uint64_t *size);`
  - `parse_sector_size` (function, line 19) `int parse_sector_size(const char *t, uint64_t *ret);`
  - `parse_range` (function, line 20) `int parse_range(const char *t, unsigned *lower, unsigned *upper);`
  - `parse_errno` (function, line 21) `int parse_errno(const char *t);`
  - `parse_fd` (function, line 22) `int parse_fd(const char *t);`
  - `parse_user_shell` (function, line 23) `int parse_user_shell(const char *s, char **ret_sh, bool *ret_copy);`
  - `parse_capability_set` (function, line 25) `int parse_capability_set(const char *s, uint64_t initial, uint64_t *current);`
  - `safe_atou_full` (function, line 33) `int safe_atou_full(const char *s, unsigned base, unsigned *ret_u);`
  - `safe_atou_bounded` (function, line 38) `int safe_atou_bounded(const char *s, unsigned min, unsigned max, unsigned *ret);`
  - `safe_atoi` (function, line 40) `int safe_atoi(const char *s, int *ret_i);`
  - `safe_atolli` (function, line 41) `int safe_atolli(const char *s, long long *ret_lli);`
  - `safe_atou8_full` (function, line 43) `int safe_atou8_full(const char *s, unsigned base, uint8_t *ret);`
  - `safe_atou16_full` (function, line 49) `int safe_atou16_full(const char *s, unsigned base, uint16_t *ret);`
  - `safe_atoi16` (function, line 59) `int safe_atoi16(const char *s, int16_t *ret);`
  - `safe_atollu_full` (function, line 75) `int safe_atollu_full(const char *s, unsigned base, unsigned long long *ret_llu);`
  - `safe_atod` (function, line 132) `int safe_atod(const char *s, double *ret_d);`
  - `parse_fractional_part_u` (function, line 134) `int parse_fractional_part_u(const char **p, size_t digits, unsigned *res);`
  - `parse_nice` (function, line 136) `int parse_nice(const char *s, int *ret);`
  - `parse_ip_port` (function, line 138) `int parse_ip_port(const char *s, uint16_t *ret);`
  - `parse_ip_port_range` (function, line 139) `int parse_ip_port_range(const char *s, uint16_t *low, uint16_t *high, bool allow_zero);`
  - `parse_oom_score_adjust` (function, line 141) `int parse_oom_score_adjust(const char *s, int *ret);`
  - `store_loadavg_fixed_point` (function, line 153) `int store_loadavg_fixed_point(unsigned long i, unsigned long f, loadavg_t *ret);`
  - `parse_loadavg_fixed_point` (function, line 154) `int parse_loadavg_fixed_point(const char *s, loadavg_t *ret);`
  - `nft_identifier_valid` (function, line 156) `bool nft_identifier_valid(const char *id);`
  - `SAFE_ATO_REFUSE_PLUS_MINUS` (macro, line 27) `#define SAFE_ATO_REFUSE_PLUS_MINUS`
  - `SAFE_ATO_REFUSE_LEADING_ZERO` (macro, line 28) `#define SAFE_ATO_REFUSE_LEADING_ZERO`
  - `SAFE_ATO_REFUSE_LEADING_WHITESPACE` (macro, line 29) `#define SAFE_ATO_REFUSE_LEADING_WHITESPACE`
  - `SAFE_ATO_ALL_FLAGS` (macro, line 30) `#define SAFE_ATO_ALL_FLAGS`
  - `SAFE_ATO_MASK_FLAGS` (macro, line 31) `#define SAFE_ATO_MASK_FLAGS(base)`
  - `LOADAVG_PRECISION_BITS` (macro, line 146) `#define LOADAVG_PRECISION_BITS`
  - `LOADAVG_FIXED_POINT_1_0` (macro, line 147) `#define LOADAVG_FIXED_POINT_1_0`
  - `LOADAVG_INT_SIDE` (macro, line 148) `#define LOADAVG_INT_SIDE(x)`
  - `LOADAVG_DECIMAL_SIDE` (macro, line 149) `#define LOADAVG_DECIMAL_SIDE(x)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-capability.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze.c`, `src/backlight/backlight.c`, `src/basic/argv-util.c`, `src/basic/audit-util.c`, `src/basic/capability-list.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/devnum-util.c`, `src/basic/env-util.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/in-addr-util.c`, `src/basic/limits-util.c`, `src/basic/log.c`, `src/basic/namespace-util.c`, `src/basic/parse-util.c`, `src/basic/percent-util.c`, `src/basic/pidfd-util.c`, `src/basic/pidref.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/psi-util.h`, `src/basic/random-util.c`, `src/basic/rlimit-util.c`, `src/basic/signal-util.c`, `src/basic/socket-util.c`, `src/basic/string-table.c`, `src/basic/sysctl-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-reboot-to-firmware.c`, `src/busctl/busctl.c`, `src/cgls/cgls.c`, `src/cgtop/cgtop.c`, `src/core/automount.c`, `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/executor.c`, `src/core/import-creds.c`, `src/core/job.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/socket.c`, `src/core/unit-serialize.c`, `src/coredump/coredump-context.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-main.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/pam_systemd_home.c`, `src/hostname/hostnamed.c`, `src/import/import-generator.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/import/pull-job.c`, `src/import/pull.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-remote-main.c`, `src/journal/journalctl.c`, `src/journal/journald-config.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/test-ipv4ll-manual.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-network/sd-network.c`, `src/login/loginctl.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mount/mount-tool.c`, `src/network/generator/network-generator.c`, `src/network/netdev/batadv.c`, `src/network/netdev/geneve.c`, `src/network/netdev/ipoib.c`, `src/network/netdev/macsec.c`, `src/network/netdev/macvlan.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/vlan.c`, `src/network/netdev/vxlan.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkctl-misc.c`, `src/network/networkctl.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-util.c`, `src/network/networkd-wwan.c`, `src/network/tc/cake.c`, `src/network/tc/codel.c`, `src/network/tc/drr.c`, `src/network/tc/ets.c`, `src/network/tc/fifo.c`, `src/network/tc/fq-codel.c`, `src/network/tc/fq-pie.c`, `src/network/tc/fq.c`, `src/network/tc/gred.c`, `src/network/tc/hhf.c`, `src/network/tc/htb.c`, `src/network/tc/netem.c`, `src/network/tc/pie.c`, `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/sfb.c`, `src/network/tc/tbf.c`, `src/network/tc/tc-util.c`, `src/network/tc/teql.c`, `src/notify/notify.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/oom/oomd-conf.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/oomd.c`, `src/oom/test-oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/portable/portablectl.c`, `src/pstore/pstore.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/shared/apparmor-util.c`, `src/shared/ask-password-api.c`, `src/shared/blkid-util.c`, `src/shared/blockdev-util.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-setup.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/coredump-util.c`, `src/shared/cpu-set-util.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-util.c`, `src/shared/dns-domain.c`, `src/shared/dns-type.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/ethtool-util.c`, `src/shared/exit-status.c`, `src/shared/fdisk-util.c`, `src/shared/fdset.c`, `src/shared/find-esp.c`, `src/shared/firewall-util.c`, `src/shared/fork-notify.c`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/hibernate-util.c`, `src/shared/ioprio-util.c`, `src/shared/ip-protocol-list.c`, `src/shared/journal-importer.c`, `src/shared/logs-show.c`, `src/shared/loop-util.c`, `src/shared/netif-sriov.c`, `src/shared/numa-util.c`, `src/shared/parse-argument.c`, `src/shared/parse-helpers.c`, `src/shared/printk-util.c`, `src/shared/prompt-util.c`, `src/shared/seccomp-util.c`, `src/shared/serialize.c`, `src/shared/socket-label.c`, `src/shared/socket-netlink.c`, `src/shared/userdb.c`, `src/shared/vlan-util.c`, `src/shared/vpick.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/sleep/battery-capacity.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-whoami.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/test/test-capability-util.c`, `src/test/test-compress-benchmark.c`, `src/test/test-daemon.c`, `src/test/test-env-util.c`, `src/test/test-fileio.c`, `src/test/test-loop-block.c`, `src/test/test-nft-set.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-parse-util.c`, `src/test/test-process-util.c`, `src/test/test-psi-util.c`, `src/timedate/timedatectl.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-generator.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/net/link-config.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-hwdb.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-config.c`, `src/udev/udev-format.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-wait.c`, `src/varlinkctl/varlinkctl.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn.c`, `src/vpick/vpick-tool.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/path-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `is_path` (function, line 21) `bool is_path(const char *p)`
  - `path_split_and_make_absolute` (function, line 28) `int path_split_and_make_absolute(const char *p, char ***ret)`
  - `path_make_absolute` (function, line 47) `char* path_make_absolute(const char *p, const char *prefix)`
  - `safe_getcwd` (function, line 59) `int safe_getcwd(char **ret)`
  - `path_make_absolute_cwd` (function, line 77) `int path_make_absolute_cwd(const char *p, char **ret)`
  - `path_make_relative` (function, line 105) `int path_make_relative(const char *from, const char *to, char **ret)`
  - `path_make_relative_parent` (function, line 196) `int path_make_relative_parent(const char *from_child, const char *to, char **ret)`
  - `path_startswith_strv` (function, line 224) `char* path_startswith_strv(const char *p, char * const *strv)`
  - `STRV_FOREACH` (function, line 227) `STRV_FOREACH(s, strv)`
  - `path_strv_make_absolute_cwd` (function, line 238) `int path_strv_make_absolute_cwd(char **l)`
  - `STRV_FOREACH` (function, line 245) `STRV_FOREACH(s, l)`
  - `path_strv_resolve` (function, line 259) `char** path_strv_resolve(char **l, const char *root)`
  - `STRV_FOREACH` (function, line 271) `STRV_FOREACH(s, l)`
  - `path_strv_resolve_uniq` (function, line 340) `char** path_strv_resolve_uniq(char **l, const char *root)`
  - `skip_leading_slash` (function, line 351) `char* skip_leading_slash(const char *p)`
  - `path_simplify_full` (function, line 355) `char* path_simplify_full(char *path, PathSimplifyFlags flags)`
  - `path_simplify_alloc` (function, line 416) `int path_simplify_alloc(const char *path, char **ret)`
  - `path_startswith_full` (function, line 432) `char* path_startswith_full(const char *original_path, const char *prefix, PathStartWithFlags flags)`
  - `path_compare` (function, line 489) `int path_compare(const char *a, const char *b)`
  - `path_compare_filename` (function, line 542) `int path_compare_filename(const char *a, const char *b)`
  - `path_equal_or_inode_same_full` (function, line 571) `int path_equal_or_inode_same_full(const char *a, const char *b, int flags)`
  - `path_extend_internal` (function, line 583) `char* path_extend_internal(char **x, ...)`
  - `open_and_check_executable` (function, line 657) `int open_and_check_executable(const char *name, const char *root, char **ret_path, int *ret_fd)`
  - `find_executable_full` (function, line 712) `int find_executable_full(
                const char *name,
                const char *root,
   ...`
  - `STRV_FOREACH` (function, line 728) `STRV_FOREACH(element, exec_search_path)`
  - `executable_is_good` (function, line 787) `static int executable_is_good(const char *executable)`
  - `fsck_exists` (function, line 811) `int fsck_exists(void)`
  - `fsck_exists_for_fstype` (function, line 815) `int fsck_exists_for_fstype(const char *fstype)`
  - `skip_slash_or_dot` (function, line 832) `static const char* skip_slash_or_dot(const char *p)`
  - `path_find_first_component` (function, line 845) `int path_find_first_component(const char **p, bool accept_dot_dot, const char **ret)`
  - `skip_slash_or_dot_backward` (function, line 916) `static const char* skip_slash_or_dot_backward(const char *path, const char *q)`
  - `path_find_last_component` (function, line 932) `int path_find_last_component(const char *path, bool accept_dot_dot, const char **next, const char...`
  - `last_path_component` (function, line 1024) `const char* last_path_component(const char *path)`
  - `path_split_prefix_filename` (function, line 1067) `int path_split_prefix_filename(const char *path, char **ret_dir, char **ret_filename)`
  - `filename_part_is_valid` (function, line 1134) `bool filename_part_is_valid(const char *p)`
  - `filename_is_valid` (function, line 1153) `bool filename_is_valid(const char *p)`
  - `path_is_valid_full` (function, line 1164) `bool path_is_valid_full(const char *p, bool accept_dot_dot)`
  - `path_is_normalized` (function, line 1183) `bool path_is_normalized(const char *p)`
  - `file_in_same_dir` (function, line 1196) `int file_in_same_dir(const char *path, const char *filename, char **ret)`
  - `hidden_or_backup_file` (function, line 1227) `bool hidden_or_backup_file(const char *filename)`
  - `is_device_path` (function, line 1277) `bool is_device_path(const char *path)`
  - `valid_device_node_path` (function, line 1292) `bool valid_device_node_path(const char *path)`
  - `valid_device_allow_pattern` (function, line 1306) `bool valid_device_allow_pattern(const char *path)`
  - `dot_or_dot_dot` (function, line 1318) `bool dot_or_dot_dot(const char *path)`
  - `path_implies_directory` (function, line 1331) `bool path_implies_directory(const char *path)`
  - `empty_or_root` (function, line 1345) `bool empty_or_root(const char *path)`
  - `empty_to_root` (function, line 1356) `const char* empty_to_root(const char *path)`
  - `empty_or_root_harder_to_null` (function, line 1360) `int empty_or_root_harder_to_null(const char **path)`
  - `path_strv_contains` (function, line 1381) `bool path_strv_contains(char * const *l, const char *path)`
  - `prefixed_path_strv_contains` (function, line 1391) `bool prefixed_path_strv_contains(char * const *l, const char *path)`
  - `STRV_FOREACH` (function, line 1394) `STRV_FOREACH(i, l)`
  - `path_glob_can_match` (function, line 1409) `int path_glob_can_match(const char *pattern, const char *prefix, char **ret)`
  - `dir_is_split` (function, line 1473) `static bool dir_is_split(const char *a, const char *b)`
  - `default_PATH` (function, line 1485) `const char* default_PATH(void)`
  - `read` (function, line 677) `* but not read (usually suid executables). */ fd = open(name, O_PATH|O_CLOEXEC);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`

## src/basic/path-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PathStartWithFlags` (enum, line 44)
  - `PathSimplifyFlags` (enum, line 75)
  - `default_user_PATH` (function, line 20) `static inline const char* default_user_PATH(void)`
  - `path_is_absolute` (function, line 30) `static inline bool path_is_absolute(const char *p)`
  - `path_startswith` (function, line 50) `static inline char* path_startswith(const char *path, const char *prefix)`
  - `path_equal` (function, line 55) `static inline bool path_equal(const char *a, const char *b)`
  - `path_equal_filename` (function, line 60) `static inline bool path_equal_filename(const char *a, const char *b)`
  - `path_equal_or_inode_same` (function, line 65) `static inline bool path_equal_or_inode_same(const char *a, const char *b, int flags)`
  - `path_simplify` (function, line 80) `static inline char* path_simplify(char *path)`
  - `find_executable` (function, line 104) `static inline int find_executable(const char *name, char **ret_filename)`
  - `path_extract_filename` (function, line 138) `static inline int path_extract_filename(const char *path, char **ret)`
  - `path_extract_directory` (function, line 141) `static inline int path_extract_directory(const char *path, char **ret)`
  - `path_is_valid` (function, line 149) `static inline bool path_is_valid(const char *p)`
  - `path_is_safe` (function, line 152) `static inline bool path_is_safe(const char *p)`
  - `filename_or_absolute_path_is_valid` (function, line 156) `static inline bool filename_or_absolute_path_is_valid(const char *p)`
  - `skip_dev_prefix` (function, line 176) `static inline const char* skip_dev_prefix(const char *p)`
  - `default_PATH` (function, line 18) `const char* default_PATH(void);`
  - `path_split_and_make_absolute` (function, line 37) `int path_split_and_make_absolute(const char *p, char ***ret);`
  - `path_make_absolute` (function, line 38) `char* path_make_absolute(const char *p, const char *prefix);`
  - `safe_getcwd` (function, line 39) `int safe_getcwd(char **ret);`
  - `path_make_absolute_cwd` (function, line 40) `int path_make_absolute_cwd(const char *p, char **ret);`
  - `path_make_relative` (function, line 41) `int path_make_relative(const char *from, const char *to, char **ret);`
  - `path_make_relative_parent` (function, line 42) `int path_make_relative_parent(const char *from_child, const char *to, char **ret);`
  - `path_compare_filename` (function, line 59) `int path_compare_filename(const char *a, const char *b);`
  - `path_equal_or_inode_same_full` (function, line 64) `int path_equal_or_inode_same_full(const char *a, const char *b, int flags);`
  - `path_extend_internal` (function, line 69) `char* path_extend_internal(char **x, ...);`
  - `path_simplify_full` (function, line 79) `char* path_simplify_full(char *path, PathSimplifyFlags flags);`
  - `path_simplify_alloc` (function, line 84) `int path_simplify_alloc(const char *path, char **ret);`
  - `path_startswith_strv` (function, line 89) `char* path_startswith_strv(const char *p, char * const *strv);`
  - `path_strv_make_absolute_cwd` (function, line 92) `int path_strv_make_absolute_cwd(char **l);`
  - `path_strv_resolve` (function, line 93) `char** path_strv_resolve(char **l, const char *root);`
  - `path_strv_resolve_uniq` (function, line 94) `char** path_strv_resolve_uniq(char **l, const char *root);`
  - `open_and_check_executable` (function, line 96) `int open_and_check_executable(const char *name, const char *root, char **ret_path, int *ret_fd);`
  - `find_executable_full` (function, line 97) `int find_executable_full( const char *name, const char *root, char * const *exec_search_path, bool use_path_envvar, char **ret_filename, int *ret_fd);`
  - `fsck_exists` (function, line 108) `int fsck_exists(void);`
  - `fsck_exists_for_fstype` (function, line 109) `int fsck_exists_for_fstype(const char *fstype);`
  - `path_find_first_component` (function, line 133) `int path_find_first_component(const char **p, bool accept_dot_dot, const char **ret);`
  - `path_find_last_component` (function, line 134) `int path_find_last_component(const char *path, bool accept_dot_dot, const char **next, const char **ret);`
  - `last_path_component` (function, line 135) `const char* last_path_component(const char *path);`
  - `path_split_prefix_filename` (function, line 137) `int path_split_prefix_filename(const char *path, char **ret_dir, char **ret_filename);`
  - `file_in_same_dir` (function, line 163) `int file_in_same_dir(const char *path, const char *filename, char **ret);`
  - `empty_or_root_harder_to_null` (function, line 188) `int empty_or_root_harder_to_null(const char **path);`
  - `path_strv_contains` (function, line 190) `bool path_strv_contains(char * const *l, const char *path);`
  - `prefixed_path_strv_contains` (function, line 191) `bool prefixed_path_strv_contains(char * const *l, const char *path);`
  - `path_glob_can_match` (function, line 193) `int path_glob_can_match(const char *pattern, const char *prefix, char **ret);`
  - `PATH_SPLIT_BIN` (macro, line 6) `#define PATH_SPLIT_BIN(x)`
  - `PATH_SPLIT_BIN_NULSTR` (macro, line 7) `#define PATH_SPLIT_BIN_NULSTR(x)`
  - `PATH_MERGED_BIN` (macro, line 9) `#define PATH_MERGED_BIN(x)`
  - `PATH_MERGED_BIN_NULSTR` (macro, line 10) `#define PATH_MERGED_BIN_NULSTR(x)`
  - `DEFAULT_PATH_WITH_FULL_SBIN` (macro, line 12) `#define DEFAULT_PATH_WITH_FULL_SBIN`
  - `DEFAULT_PATH_WITH_LOCAL_SBIN` (macro, line 13) `#define DEFAULT_PATH_WITH_LOCAL_SBIN`
  - `DEFAULT_PATH_WITHOUT_SBIN` (macro, line 14) `#define DEFAULT_PATH_WITHOUT_SBIN`
  - `DEFAULT_PATH_COMPAT` (macro, line 16) `#define DEFAULT_PATH_COMPAT`
  - `path_extend` (macro, line 70) `#define path_extend(x, ...)`
  - `path_join` (macro, line 71) `#define path_join(...)`
  - `PATH_IN_SET` (macro, line 87) `#define PATH_IN_SET(p, ...)`
  - `PATH_STARTSWITH_SET` (macro, line 90) `#define PATH_STARTSWITH_SET(p, ...)`
  - `PATH_FOREACH_PREFIX` (macro, line 114) `#define PATH_FOREACH_PREFIX(prefix, path)`
  - `PATH_FOREACH_PREFIX_MORE` (macro, line 123) `#define PATH_FOREACH_PREFIX_MORE(prefix, path)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-cat-config.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/basic/argv-util.c`, `src/basic/btrfs.c`, `src/basic/capsule-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/conf-files.c`, `src/basic/device-nodes.c`, `src/basic/devnum-util.c`, `src/basic/dirent-util.c`, `src/basic/dirent-util.h`, `src/basic/env-util.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/hash-funcs.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/os-util.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/process-util.c`, `src/basic/recurse-dir.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/string-util.c`, `src/basic/sync-util.c`, `src/basic/sysctl-util.c`, `src/basic/syslog-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-range.c`, `src/basic/unit-name.c`, `src/basic/user-util.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-cleanup.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl.c`, `src/busctl/busctl-introspect.c`, `src/busctl/busctl.c`, `src/cgls/cgls.c`, `src/cgtop/cgtop.c`, `src/core/automount.c`, `src/core/bpf-devices.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-path.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/ipe-setup.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/taint.c`, `src/core/unit.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/escape/escape-tool.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/makefs.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/home/home-util.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homework-cifs.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-util.c`, `src/hostname/hostnamed.c`, `src/import/import-fs.c`, `src/import/import-generator.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/pull-common.c`, `src/import/pull-oci.c`, `src/import/pull-tar.c`, `src/import/pull.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal-remote/journal-remote-write.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-catalog.c`, `src/journal/journalctl-filter.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-filter.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localectl.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-utmp.c`, `src/login/logind-wall.c`, `src/login/pam_systemd.c`, `src/login/sysfs-show.c`, `src/login/user-runtime-dir.c`, `src/machine/machine-dbus.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator-main.c`, `src/network/netdev/netdev.c`, `src/network/netdev/wireguard.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-manager-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-wiphy.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn.c`, `src/nsresourced/userns-registry.c`, `src/nsresourced/userns-restrict.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/portable/portablectl.c`, `src/portable/portabled-image-bus.c`, `src/remount-fs/remount-fs.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/test-resolved-stream.c`, `src/run/run.c`, `src/shared/base-filesystem.c`, `src/shared/blockdev-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/chown-recursive.c`, `src/shared/clean-ipc.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-loader.c`, `src/shared/elf-util.c`, `src/shared/exec-util.c`, `src/shared/find-esp.c`, `src/shared/format-table.c`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/hibernate-util.c`, `src/shared/hwdb-util.c`, `src/shared/install.c`, `src/shared/kbd-util.c`, `src/shared/kernel-config.c`, `src/shared/loop-util.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-credential.c`, `src/shared/machine-id-setup.c`, `src/shared/mkfs-util.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/open-file.c`, `src/shared/parse-argument.c`, `src/shared/parse-helpers.c`, `src/shared/polkit-agent.c`, `src/shared/pretty-print.c`, `src/shared/rm-rf.c`, `src/shared/selinux-util.c`, `src/shared/smack-util.c`, `src/shared/specifier.c`, `src/shared/swtpm-util.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/udev-util.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/userdb-dropin.c`, `src/shared/vpick.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-feature.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-architecture.c`, `src/test/test-async.c`, `src/test/test-bootspec.c`, `src/test/test-bpf-devices.c`, `src/test/test-bpf-firewall.c`, `src/test/test-cgroup-setup.c`, `src/test/test-cgroup-util.c`, `src/test/test-chase.c`, `src/test/test-compress.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-copy.c`, `src/test/test-creds.c`, `src/test/test-dev-setup.c`, `src/test/test-devnum-util.c`, `src/test/test-exec-util.c`, `src/test/test-execute.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-id128.c`, `src/test/test-install-file.c`, `src/test/test-install-root.c`, `src/test/test-install.c`, `src/test/test-label.c`, `src/test/test-loop-block.c`, `src/test/test-mempress.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-os-util.c`, `src/test/test-parse-argument.c`, `src/test/test-path-util.c`, `src/test/test-pretty-print.c`, `src/test/test-reread-partition-table.c`, `src/test/test-socket-bind.c`, `src/test/test-socket-util.c`, `src/test/test-stat-util.c`, `src/test/test-terminal-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-unit-file.c`, `src/test/test-unit-name.c`, `src/test/test-user-util.c`, `src/test/test-vpick.c`, `src/timedate/timedated.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/fido_id/fido_id.c`, `src/udev/net/link-config.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-event.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-wait.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/vpick/vpick-tool.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/pcapng.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pcapng_option` (struct, line 23)
  - `pcapng_section` (struct, line 38)
  - `pcapng_interface_block` (struct, line 53)
  - `pcapng_enhance_packet_block` (struct, line 78)
  - `pcapng_statistics_block` (struct, line 101)
  - `pcapng_block_types` (enum, line 12)
  - `pcapng_opt` (enum, line 33)
  - `pcapng_section_opt` (enum, line 47)
  - `pcapng_interface_options` (enum, line 61)
  - `pcapng_epb_options` (enum, line 92)
  - `pcapng_isb_options` (enum, line 109)
  - `PCAPNG_BYTE_ORDER_MAGIC` (macro, line 29) `#define PCAPNG_BYTE_ORDER_MAGIC`
  - `PCAPNG_MAJOR_VERS` (macro, line 30) `#define PCAPNG_MAJOR_VERS`
  - `PCAPNG_MINOR_VERS` (macro, line 31) `#define PCAPNG_MINOR_VERS`
  - `PCAPNG_IFB_INBOUND` (macro, line 89) `#define PCAPNG_IFB_INBOUND`
  - `PCAPNG_IFB_OUTBOUND` (macro, line 90) `#define PCAPNG_IFB_OUTBOUND`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-dump.c`

## src/basic/percent-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_parts_value_whole` (function, line 7) `static int parse_parts_value_whole(const char *p, const char *symbol)`
  - `parse_parts_value_with_tenths_place` (function, line 25) `static int parse_parts_value_with_tenths_place(const char *p, const char *symbol)`
  - `parse_parts_value_with_hundredths_place` (function, line 57) `static int parse_parts_value_with_hundredths_place(const char *p, const char *symbol)`
  - `parse_percent_unbounded` (function, line 101) `int parse_percent_unbounded(const char *p)`
  - `parse_percent` (function, line 105) `int parse_percent(const char *p)`
  - `parse_permille_unbounded` (function, line 115) `int parse_permille_unbounded(const char *p)`
  - `parse_permille` (function, line 125) `int parse_permille(const char *p)`
  - `parse_permyriad_unbounded` (function, line 135) `int parse_permyriad_unbounded(const char *p)`
  - `parse_permyriad` (function, line 149) `int parse_permyriad(const char *p)`
- Depends on: `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/string-util.h`

## src/basic/percent-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UINT32_SCALE_FROM_PERCENT` (function, line 17) `static inline uint32_t UINT32_SCALE_FROM_PERCENT(int percent)`
  - `UINT32_SCALE_FROM_PERMILLE` (function, line 23) `static inline uint32_t UINT32_SCALE_FROM_PERMILLE(int permille)`
  - `UINT32_SCALE_FROM_PERMYRIAD` (function, line 27) `static inline uint32_t UINT32_SCALE_FROM_PERMYRIAD(int permyriad)`
  - `UINT32_SCALE_TO_PERCENT` (function, line 31) `static inline int UINT32_SCALE_TO_PERCENT(uint32_t scale)`
  - `UINT32_SCALE_TO_PERMILLE` (function, line 41) `static inline int UINT32_SCALE_TO_PERMILLE(uint32_t scale)`
  - `UINT32_SCALE_TO_PERMYRIAD` (function, line 51) `static inline int UINT32_SCALE_TO_PERMYRIAD(uint32_t scale)`
  - `parse_percent_unbounded` (function, line 6) `int parse_percent_unbounded(const char *p);`
  - `parse_percent` (function, line 7) `int parse_percent(const char *p);`
  - `parse_permille_unbounded` (function, line 9) `int parse_permille_unbounded(const char *p);`
  - `parse_permille` (function, line 10) `int parse_permille(const char *p);`
  - `parse_permyriad_unbounded` (function, line 12) `int parse_permyriad_unbounded(const char *p);`
  - `parse_permyriad` (function, line 13) `int parse_permyriad(const char *p);`
  - `PERMYRIAD_AS_PERCENT_FORMAT_STR` (macro, line 61) `#define PERMYRIAD_AS_PERCENT_FORMAT_STR`
  - `PERMYRIAD_AS_PERCENT_FORMAT_VAL` (macro, line 62) `#define PERMYRIAD_AS_PERCENT_FORMAT_VAL(x)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/backlight/backlight.c`, `src/basic/percent-util.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/load-fragment.c`, `src/home/homectl.c`, `src/import/importd.c`, `src/integritysetup/integrity-util.c`, `src/login/logind-user.c`, `src/login/pam_systemd.c`, `src/network/tc/tc-util.c`, `src/oom/oomd-manager.c`, `src/shared/bus-unit-util.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-transfer.c`, `src/test/test-percent-util.c`

## src/basic/pidfd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pidfd_check_pidfs` (function, line 21) `int pidfd_check_pidfs(int pid_fd)`
  - `pidfd_get_namespace` (function, line 40) `int pidfd_get_namespace(int fd, unsigned long ns_type_cmd)`
  - `pidfd_get_info` (function, line 74) `int pidfd_get_info(int fd, struct pidfd_info *info)`
  - `pidfd_get_pid_fdinfo` (function, line 95) `static int pidfd_get_pid_fdinfo(int fd, pid_t *ret)`
  - `pidfd_get_pid_ioctl` (function, line 120) `static int pidfd_get_pid_ioctl(int fd, pid_t *ret)`
  - `pidfd_get_pid` (function, line 137) `int pidfd_get_pid(int fd, pid_t *ret)`
  - `pidfd_verify_pid` (function, line 163) `int pidfd_verify_pid(int pidfd, pid_t pid)`
  - `pidfd_get_ppid` (function, line 177) `int pidfd_get_ppid(int fd, pid_t *ret)`
  - `pidfd_get_uid` (function, line 197) `int pidfd_get_uid(int fd, uid_t *ret)`
  - `pidfd_get_cgroupid` (function, line 214) `int pidfd_get_cgroupid(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id_impl` (function, line 231) `int pidfd_get_inode_id_impl(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id` (function, line 266) `int pidfd_get_inode_id(int fd, uint64_t *ret)`
  - `pidfd_get_inode_id_self_cached` (function, line 280) `int pidfd_get_inode_id_self_cached(uint64_t *ret)`
- Depends on: `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/pidfd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pidfd_get_namespace` (function, line 8) `int pidfd_get_namespace(int fd, unsigned long ns_type_cmd);`
  - `pidfd_get_info` (function, line 10) `int pidfd_get_info(int fd, struct pidfd_info *info);`
  - `pidfd_get_pid` (function, line 12) `int pidfd_get_pid(int fd, pid_t *ret);`
  - `pidfd_verify_pid` (function, line 13) `int pidfd_verify_pid(int pidfd, pid_t pid);`
  - `pidfd_get_ppid` (function, line 15) `int pidfd_get_ppid(int fd, pid_t *ret);`
  - `pidfd_get_uid` (function, line 16) `int pidfd_get_uid(int fd, uid_t *ret);`
  - `pidfd_get_cgroupid` (function, line 17) `int pidfd_get_cgroupid(int fd, uint64_t *ret);`
  - `pidfd_get_inode_id_impl` (function, line 19) `int pidfd_get_inode_id_impl(int fd, uint64_t *ret);`
  - `pidfd_get_inode_id` (function, line 20) `int pidfd_get_inode_id(int fd, uint64_t *ret);`
  - `pidfd_get_inode_id_self_cached` (function, line 21) `int pidfd_get_inode_id_self_cached(uint64_t *ret);`
  - `pidfd_check_pidfs` (function, line 23) `int pidfd_check_pidfs(int pid_fd);`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/sys/pidfd.h`
- Imported by: `src/basic/namespace-util.c`, `src/basic/pidfd-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/random-util.c`, `src/core/exec-invoke.c`, `src/core/service.c`, `src/core/socket.c`, `src/coredump/coredump-send.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/pam_systemd.c`, `src/mountfsd/mountfsd-manager.c`, `src/nsresourced/nsresourced-manager.c`, `src/shared/osc-context.c`, `src/socket-activate/socket-activate.c`, `src/test/test-daemon.c`, `src/test/test-process-util.c`, `src/userdb/userdbd-manager.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/pidref.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pidref_acquire_pidfd_id` (function, line 21) `int pidref_acquire_pidfd_id(PidRef *pidref)`
  - `pidref_equal` (function, line 49) `bool pidref_equal(PidRef *a, PidRef *b)`
  - `pidref_set_pid` (function, line 93) `int pidref_set_pid(PidRef *pidref, pid_t pid)`
  - `pidref_set_pid_and_pidfd_id` (function, line 124) `int pidref_set_pid_and_pidfd_id(
                PidRef *pidref,
                pid_t pid,
     ...`
  - `pidref_set_pidstr` (function, line 151) `int pidref_set_pidstr(PidRef *pidref, const char *pid)`
  - `pidref_set_pidfd` (function, line 164) `int pidref_set_pidfd(PidRef *pidref, int fd)`
  - `pidref_set_pidfd_take` (function, line 191) `int pidref_set_pidfd_take(PidRef *pidref, int fd)`
  - `pidref_set_pidfd_consume` (function, line 212) `int pidref_set_pidfd_consume(PidRef *pidref, int fd)`
  - `pidref_set_parent` (function, line 222) `int pidref_set_parent(PidRef *ret)`
  - `pidref_done` (function, line 254) `void pidref_done(PidRef *pidref)`
  - `pidref_free` (function, line 262) `PidRef* pidref_free(PidRef *pidref)`
  - `pidref_copy` (function, line 271) `int pidref_copy(const PidRef *pidref, PidRef *ret)`
  - `pidref_dup` (function, line 300) `int pidref_dup(const PidRef *pidref, PidRef **ret)`
  - `pidref_new_from_pid` (function, line 321) `int pidref_new_from_pid(pid_t pid, PidRef **ret)`
  - `pidref_kill` (function, line 344) `int pidref_kill(const PidRef *pidref, int sig)`
  - `pidref_kill_and_sigcont` (function, line 361) `int pidref_kill_and_sigcont(const PidRef *pidref, int sig)`
  - `pidref_sigqueue` (function, line 374) `int pidref_sigqueue(const PidRef *pidref, int sig, int value)`
  - `pidref_verify` (function, line 404) `int pidref_verify(const PidRef *pidref)`
  - `pidref_is_self` (function, line 430) `bool pidref_is_self(PidRef *pidref)`
  - `pidref_wait_for_terminate_full` (function, line 455) `int pidref_wait_for_terminate_full(PidRef *pidref, usec_t timeout, siginfo_t *ret_si)`
  - `pidref_is_automatic` (function, line 505) `bool pidref_is_automatic(const PidRef *pidref)`
  - `pidref_hash_func` (function, line 509) `void pidref_hash_func(const PidRef *pidref, struct siphash *state)`
  - `pidref_compare_func` (function, line 513) `int pidref_compare_func(const PidRef *a, const PidRef *b)`
  - `overlapping` (function, line 386) `* and these fields lie in overlapping (carefully aligned) unions that LLVM is allergic to * allow assignments to */ zero(si);`
  - `pid_is_automatic` (function, line 506) `return pidref && pid_is_automatic(pidref->pid);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hash-funcs.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/siphash24.h`, `src/basic/time-util.h`, `src/include/override/sys/wait.h`

## src/basic/pidref.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PidRef` (struct, line 31)
  - `siphash` (struct, line 134)
  - `pid` (type_alias, line 31) `typedef struct PidRef { pid_t pid;`
  - `pidref_is_set` (function, line 45) `* pidref_is_set(). */
#define PIDREF_AUTOMATIC (const PidRef)`
  - `pidref_is_set` (function, line 52) `static inline bool pidref_is_set(const PidRef *pidref)`
  - `pidref_is_set_or_automatic` (function, line 58) `static inline bool pidref_is_set_or_automatic(const PidRef *pidref)`
  - `pidref_is_remote` (function, line 62) `static inline bool pidref_is_remote(const PidRef *pidref)`
  - `pidref_set_self` (function, line 80) `static inline int pidref_set_self(PidRef *pidref)`
  - `pidref_wait_for_terminate` (function, line 100) `static inline int pidref_wait_for_terminate(PidRef *pidref, siginfo_t *ret_si)`
  - `pidref_done_sigterm_wait` (function, line 104) `static inline void pidref_done_sigterm_wait(PidRef *pidref)`
  - `pidref_done_sigkill_wait` (function, line 113) `static inline void pidref_done_sigkill_wait(PidRef *pidref)`
  - `pidref_done_sigkill_nowait` (function, line 122) `static inline void pidref_done_sigkill_nowait(PidRef *pidref)`
  - `pidref_is_automatic` (function, line 56) `bool pidref_is_automatic(const PidRef *pidref);`
  - `pidref_acquire_pidfd_id` (function, line 68) `int pidref_acquire_pidfd_id(PidRef *pidref);`
  - `pidref_equal` (function, line 69) `bool pidref_equal(PidRef *a, PidRef *b);`
  - `PIDREF_MAKE_FROM_PID` (function, line 72) `* PIDREF_MAKE_FROM_PID() above, which does not acquire a pidfd.) */ int pidref_set_pid(PidRef *pidref, pid_t pid);`
  - `pidref_set_pidstr` (function, line 74) `int pidref_set_pidstr(PidRef *pidref, const char *pid);`
  - `pidref_set_pid_and_pidfd_id` (function, line 75) `int pidref_set_pid_and_pidfd_id(PidRef *pidref, pid_t pid, uint64_t pidfd_id);`
  - `pidref_set_pidfd` (function, line 76) `int pidref_set_pidfd(PidRef *pidref, int fd);`
  - `pidref_set_pidfd_take` (function, line 77) `int pidref_set_pidfd_take(PidRef *pidref, int fd);`
  - `pidref_set_pidfd_consume` (function, line 78) `int pidref_set_pidfd_consume(PidRef *pidref, int fd);`
  - `pidref_set_parent` (function, line 79) `int pidref_set_parent(PidRef *ret);`
  - `pidref_is_self` (function, line 84) `bool pidref_is_self(PidRef *pidref);`
  - `pidref_done` (function, line 86) `void pidref_done(PidRef *pidref);`
  - `pidref_free` (function, line 87) `PidRef* pidref_free(PidRef *pidref);`
  - `pidref_copy` (function, line 90) `int pidref_copy(const PidRef *pidref, PidRef *ret);`
  - `pidref_dup` (function, line 91) `int pidref_dup(const PidRef *pidref, PidRef **ret);`
  - `pidref_new_from_pid` (function, line 93) `int pidref_new_from_pid(pid_t pid, PidRef **ret);`
  - `pidref_kill` (function, line 95) `int pidref_kill(const PidRef *pidref, int sig);`
  - `pidref_kill_and_sigcont` (function, line 96) `int pidref_kill_and_sigcont(const PidRef *pidref, int sig);`
  - `pidref_sigqueue` (function, line 97) `int pidref_sigqueue(const PidRef *pidref, int sig, int value);`
  - `pidref_wait_for_terminate_full` (function, line 99) `int pidref_wait_for_terminate_full(PidRef *pidref, usec_t timeout, siginfo_t *ret_si);`
  - `pidref_verify` (function, line 130) `int pidref_verify(const PidRef *pidref);`
  - `pidref_hash_func` (function, line 135) `void pidref_hash_func(const PidRef *pidref, struct siphash *state);`
  - `pidref_compare_func` (function, line 136) `int pidref_compare_func(const PidRef *a, const PidRef *b);`
  - `pidref_hash_ops` (variable, line 138) `extern const struct hash_ops pidref_hash_ops;`
  - `pidref_hash_ops_free` (variable, line 139) `extern const struct hash_ops pidref_hash_ops_free;`
  - `PIDREF_NULL` (macro, line 41) `#define PIDREF_NULL`
  - `PIDREF_AUTOMATIC` (macro, line 46) `#define PIDREF_AUTOMATIC`
  - `PIDREF_MAKE_FROM_PID` (macro, line 50) `#define PIDREF_MAKE_FROM_PID(x)`
  - `TAKE_PIDREF` (macro, line 132) `#define TAKE_PIDREF(p)`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/signal.h`
- Imported by: `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/basic/audit-util.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/lock-util.c`, `src/basic/namespace-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/socket-util.c`, `src/basic/terminal-util.c`, `src/basic/uid-range.c`, `src/core/cgroup.c`, `src/core/crash-handler.c`, `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/mount.h`, `src/core/namespace.c`, `src/core/scope.c`, `src/core/service.h`, `src/core/socket.h`, `src/core/swap.h`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/core/varlink.c`, `src/coredump/coredump-context.h`, `src/coredump/coredump-send.c`, `src/coredump/coredumpctl.c`, `src/delta/delta.c`, `src/fsck/fsck.c`, `src/home/homectl.c`, `src/home/homed-home.h`, `src/home/homework-cifs.c`, `src/home/homework-luks.c`, `src/import/export-tar.c`, `src/import/import-common.c`, `src/import/import-tar.c`, `src/import/importd.c`, `src/import/pull-common.c`, `src/import/pull-oci.c`, `src/import/pull-tar.c`, `src/journal/journald-context.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-internal.h`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/login/inhibit.c`, `src/login/logind-inhibit.h`, `src/login/logind-session.h`, `src/login/pam_systemd.c`, `src/machine/machine-varlink.c`, `src/machine/machine.h`, `src/machine/machinectl.c`, `src/machine/operation.h`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/notify/notify.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/portable/portable.c`, `src/portable/portabled-operation.h`, `src/ptyfwd/ptyfwd-tool.c`, `src/remount-fs/remount-fs.c`, `src/resolve/test-resolved-stream.c`, `src/run/run.c`, `src/shared/ask-password-agent.c`, `src/shared/bus-get-properties.c`, `src/shared/bus-polkit.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/condition.c`, `src/shared/dissect-image.c`, `src/shared/exec-util.c`, `src/shared/fork-notify.c`, `src/shared/hostname-setup.c`, `src/shared/killall.c`, `src/shared/mount-util.c`, `src/shared/notify-recv.c`, `src/shared/pager.c`, `src/shared/polkit-agent.c`, `src/shared/serialize.c`, `src/shared/swtpm-util.c`, `src/shared/tests.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/socket-activate/socket-activate.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/test/test-async.c`, `src/test/test-audit-util.c`, `src/test/test-capability-util.c`, `src/test/test-cgroup-util.c`, `src/test/test-data-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-hostname-setup.c`, `src/test/test-json.c`, `src/test/test-mempress.c`, `src/test/test-namespace-util.c`, `src/test/test-namespace.c`, `src/test/test-notify-recv.c`, `src/test/test-pidref.c`, `src/test/test-process-util.c`, `src/test/test-socket-util.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-lock.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/basic/prioq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `prioq_item` (struct, line 16)
  - `Prioq` (struct, line 21)
  - `prioq_new` (function, line 27) `Prioq* prioq_new(compare_func_t compare_func)`
  - `prioq_free` (function, line 41) `Prioq* prioq_free(Prioq *q)`
  - `prioq_ensure_allocated` (function, line 54) `int prioq_ensure_allocated(Prioq **q, compare_func_t compare_func)`
  - `swap` (function, line 69) `static void swap(Prioq *q, unsigned j, unsigned k)`
  - `shuffle_up` (function, line 87) `static unsigned shuffle_up(Prioq *q, unsigned idx)`
  - `shuffle_down` (function, line 106) `static unsigned shuffle_down(Prioq *q, unsigned idx)`
  - `prioq_put` (function, line 146) `int prioq_put(Prioq *q, void *data, unsigned *idx)`
  - `_prioq_ensure_put` (function, line 168) `int _prioq_ensure_put(Prioq **q, compare_func_t compare_func, void *data, unsigned *idx)`
  - `remove_item` (function, line 178) `static void remove_item(Prioq *q, struct prioq_item *i)`
  - `find_item` (function, line 214) `static struct prioq_item* find_item(Prioq *q, void *data, unsigned *idx)`
  - `prioq_remove` (function, line 240) `int prioq_remove(Prioq *q, void *data, unsigned *idx)`
  - `prioq_reshuffle` (function, line 254) `void prioq_reshuffle(Prioq *q, void *data, unsigned *idx)`
  - `prioq_peek_by_index` (function, line 270) `void* prioq_peek_by_index(Prioq *q, unsigned idx)`
  - `prioq_pop` (function, line 280) `void* prioq_pop(Prioq *q)`
  - `prioq_size` (function, line 294) `unsigned prioq_size(Prioq *q)`
  - `prioq_isempty` (function, line 302) `bool prioq_isempty(Prioq *q)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/prioq.h`

## src/basic/prioq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Prioq` (type_alias, line 5) `typedef struct Prioq Prioq;`
  - `prioq_peek` (function, line 27) `static inline void *prioq_peek(Prioq *q)`
  - `prioq_new` (function, line 10) `Prioq* prioq_new(compare_func_t compare);`
  - `prioq_free` (function, line 11) `Prioq* prioq_free(Prioq *q);`
  - `prioq_ensure_allocated` (function, line 13) `int prioq_ensure_allocated(Prioq **q, compare_func_t compare_func);`
  - `prioq_put` (function, line 15) `int prioq_put(Prioq *q, void *data, unsigned *idx);`
  - `_prioq_ensure_put` (function, line 16) `int _prioq_ensure_put(Prioq **q, compare_func_t compare_func, void *data, unsigned *idx);`
  - `prioq_remove` (function, line 23) `int prioq_remove(Prioq *q, void *data, unsigned *idx);`
  - `prioq_reshuffle` (function, line 24) `void prioq_reshuffle(Prioq *q, void *data, unsigned *idx);`
  - `prioq_pop` (function, line 30) `void* prioq_pop(Prioq *q);`
  - `PRIOQ_IDX_NULL` (macro, line 8) `#define PRIOQ_IDX_NULL`
  - `prioq_ensure_put` (macro, line 17) `#define prioq_ensure_put(q, compare_func, data, idx)`
  - `PRIOQ_FOREACH_ITEM` (macro, line 32) `#define PRIOQ_FOREACH_ITEM(q, p)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/prioq.c`, `src/core/job.c`, `src/core/manager.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-sync.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/resolve/resolved-dns-cache.c`, `src/test/test-prioq.c`, `src/udev/udev-manager.c`

## src/basic/proc-cmdline.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `proc_cmdline_filter_pid1_args` (function, line 18) `int proc_cmdline_filter_pid1_args(char **argv, char ***ret)`
  - `STRV_FOREACH` (function, line 42) `STRV_FOREACH(p, strv_skip(argv, 1))`
  - `FOREACH_ELEMENT` (function, line 72) `FOREACH_ELEMENT(option, options)`
  - `proc_cmdline` (function, line 110) `int proc_cmdline(char **ret)`
  - `proc_cmdline_strv_internal` (function, line 126) `static int proc_cmdline_strv_internal(char ***ret, bool filter_pid1_args)`
  - `proc_cmdline_strv` (function, line 161) `int proc_cmdline_strv(char ***ret)`
  - `mangle_word` (function, line 165) `static char *mangle_word(const char *word, ProcCmdlineFlags flags)`
  - `proc_cmdline_parse_strv` (function, line 185) `static int proc_cmdline_parse_strv(char **args, proc_cmdline_parse_t parse_item, void *data, Proc...`
  - `STRV_FOREACH` (function, line 190) `STRV_FOREACH(word, args)`
  - `proc_cmdline_parse` (function, line 209) `int proc_cmdline_parse(proc_cmdline_parse_t parse_item, void *data, ProcCmdlineFlags flags)`
  - `relaxed_equal_char` (function, line 226) `static bool relaxed_equal_char(char a, char b)`
  - `proc_cmdline_key_startswith` (function, line 232) `char* proc_cmdline_key_startswith(const char *s, const char *prefix)`
  - `proc_cmdline_key_streq` (function, line 245) `bool proc_cmdline_key_streq(const char *x, const char *y)`
  - `cmdline_get_key` (function, line 258) `static int cmdline_get_key(char **args, const char *key, ProcCmdlineFlags flags, char **ret_value)`
  - `STRV_FOREACH` (function, line 265) `STRV_FOREACH(p, args)`
  - `proc_cmdline_get_key` (function, line 303) `int proc_cmdline_get_key(const char *key, ProcCmdlineFlags flags, char **ret_value)`
  - `proc_cmdline_get_bool` (function, line 336) `int proc_cmdline_get_bool(const char *key, ProcCmdlineFlags flags, bool *ret)`
  - `cmdline_get_key_ap` (function, line 361) `static int cmdline_get_key_ap(ProcCmdlineFlags flags, char* const* args, va_list ap)`
  - `STRV_FOREACH` (function, line 374) `STRV_FOREACH(p, args)`
  - `proc_cmdline_get_key_many_internal` (function, line 395) `int proc_cmdline_get_key_many_internal(ProcCmdlineFlags flags, ...)`
  - `proc_cmdline_value_missing` (function, line 417) `bool proc_cmdline_value_missing(const char *key, const char *value)`
  - `word` (function, line 313) `* word (i.e. not followed by "=" but instead by whitespace or the end of the command line), then this is * also accepted, and "value" is returned as NULL. * * c) The "ret_value" parameter is NULL. In `
  - `mangle_word` (macro, line 183) `#define mangle_word(word, flags)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/getopt-defs.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/include/musl/stdlib.h`

## src/basic/proc-cmdline.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ProcCmdlineFlags` (enum, line 6)
  - `proc_cmdline_filter_pid1_args` (function, line 15) `int proc_cmdline_filter_pid1_args(char **argv, char ***ret);`
  - `proc_cmdline` (function, line 17) `int proc_cmdline(char **ret);`
  - `proc_cmdline_strv` (function, line 18) `int proc_cmdline_strv(char ***ret);`
  - `proc_cmdline_parse` (function, line 20) `int proc_cmdline_parse(proc_cmdline_parse_t parse, void *userdata, ProcCmdlineFlags flags);`
  - `proc_cmdline_get_key` (function, line 22) `int proc_cmdline_get_key(const char *key, ProcCmdlineFlags flags, char **ret_value);`
  - `proc_cmdline_get_bool` (function, line 23) `int proc_cmdline_get_bool(const char *key, ProcCmdlineFlags flags, bool *ret);`
  - `proc_cmdline_get_key_many_internal` (function, line 25) `int proc_cmdline_get_key_many_internal(ProcCmdlineFlags flags, ...);`
  - `proc_cmdline_key_startswith` (function, line 28) `char* proc_cmdline_key_startswith(const char *s, const char *prefix);`
  - `proc_cmdline_key_streq` (function, line 29) `bool proc_cmdline_key_streq(const char *x, const char *y);`
  - `proc_cmdline_value_missing` (function, line 32) `bool proc_cmdline_value_missing(const char *key, const char *value);`
  - `proc_cmdline_get_key_many` (macro, line 26) `#define proc_cmdline_get_key_many(flags, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/log.c`, `src/basic/proc-cmdline.c`, `src/basic/terminal-util.c`, `src/battery-check/battery-check.c`, `src/core/exec-invoke.c`, `src/core/import-creds.c`, `src/core/main.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/debug-generator/debug-generator.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/home/homectl.c`, `src/import/import-generator.c`, `src/journal/journald-config.c`, `src/modules-load/modules-load.c`, `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/pcrlock/pcrlock.c`, `src/quotacheck/quotacheck.c`, `src/resolve/resolved-conf.c`, `src/run-generator/run-generator.c`, `src/shared/condition.c`, `src/shared/dissect-image.c`, `src/shared/factory-reset.c`, `src/shared/fstab-util.c`, `src/shared/hibernate-util.c`, `src/shared/hostname-setup.c`, `src/shared/locale-setup.c`, `src/shared/module-util.c`, `src/shared/netif-naming-scheme.c`, `src/shared/reboot-util.c`, `src/shared/volatile-util.c`, `src/ssh-generator/ssh-generator.c`, `src/sulogin-shell/sulogin-shell.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-switch-root.c`, `src/test/test-proc-cmdline.c`, `src/tpm2-setup/tpm2-clear.c`, `src/tpm2-setup/tpm2-generator.c`, `src/udev/net/link-config.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-config.c`, `src/udev/udev-rules.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`

## src/basic/process-util.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_process_state` (function, line 63) `static int get_process_state(pid_t pid)`
  - `pid_get_comm` (function, line 95) `int pid_get_comm(pid_t pid, char **ret)`
  - `pidref_get_comm` (function, line 133) `int pidref_get_comm(const PidRef *pid, char **ret)`
  - `pid_get_cmdline_nulstr` (function, line 156) `static int pid_get_cmdline_nulstr(
                pid_t pid,
                size_t max_size,
  ...`
  - `pid_get_cmdline` (function, line 217) `int pid_get_cmdline(pid_t pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret)`
  - `pidref_get_cmdline` (function, line 282) `int pidref_get_cmdline(const PidRef *pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret)`
  - `pid_get_cmdline_strv` (function, line 305) `int pid_get_cmdline_strv(pid_t pid, ProcessCmdlineFlags flags, char ***ret)`
  - `pidref_get_cmdline_strv` (function, line 327) `int pidref_get_cmdline_strv(const PidRef *pid, ProcessCmdlineFlags flags, char ***ret)`
  - `pid_is_kernel_thread` (function, line 351) `int pid_is_kernel_thread(pid_t pid)`
  - `pidref_is_kernel_thread` (function, line 406) `int pidref_is_kernel_thread(const PidRef *pid)`
  - `get_process_link_contents` (function, line 426) `static int get_process_link_contents(pid_t pid, const char *proc_file, char **ret)`
  - `get_process_exe` (function, line 438) `int get_process_exe(pid_t pid, char **ret)`
  - `pid_get_uid` (function, line 457) `int pid_get_uid(pid_t pid, uid_t *ret)`
  - `pidref_get_uid` (function, line 478) `int pidref_get_uid(const PidRef *pid, uid_t *ret)`
  - `get_process_gid` (function, line 507) `int get_process_gid(pid_t pid, gid_t *ret)`
  - `get_process_cwd` (function, line 528) `int get_process_cwd(pid_t pid, char **ret)`
  - `get_process_root` (function, line 537) `int get_process_root(pid_t pid, char **ret)`
  - `get_process_environ` (function, line 544) `int get_process_environ(pid_t pid, char **ret)`
  - `pid_get_ppid` (function, line 589) `int pid_get_ppid(pid_t pid, pid_t *ret)`
  - `pidref_get_ppid` (function, line 644) `int pidref_get_ppid(const PidRef *pidref, pid_t *ret)`
  - `pidref_get_ppid_as_pidref` (function, line 673) `int pidref_get_ppid_as_pidref(const PidRef *pidref, PidRef *ret)`
  - `pid_get_start_time` (function, line 711) `int pid_get_start_time(pid_t pid, usec_t *ret)`
  - `pidref_get_start_time` (function, line 765) `int pidref_get_start_time(const PidRef *pid, usec_t *ret)`
  - `get_process_umask` (function, line 789) `int get_process_umask(pid_t pid, mode_t *ret)`
  - `kill_and_sigcont` (function, line 862) `int kill_and_sigcont(pid_t pid, int sig)`
  - `getenv_for_pid` (function, line 875) `int getenv_for_pid(pid_t pid, const char *field, char **ret)`
  - `pidref_is_my_child` (function, line 923) `int pidref_is_my_child(PidRef *pid)`
  - `pid_is_my_child` (function, line 945) `int pid_is_my_child(pid_t pid)`
  - `pidref_is_unwaited` (function, line 953) `int pidref_is_unwaited(PidRef *pid)`
  - `pid_is_unwaited` (function, line 976) `int pid_is_unwaited(pid_t pid)`
  - `pid_is_alive` (function, line 984) `int pid_is_alive(pid_t pid)`
  - `pidref_is_alive` (function, line 1007) `int pidref_is_alive(const PidRef *pidref)`
  - `pidref_from_same_root_fs` (function, line 1031) `int pidref_from_same_root_fs(PidRef *a, PidRef *b)`
  - `is_main_thread` (function, line 1080) `bool is_main_thread(void)`
  - `personality_from_string` (function, line 1089) `unsigned long personality_from_string(const char *s)`
  - `personality_to_string` (function, line 1113) `const char* personality_to_string(unsigned long p)`
  - `safe_personality` (function, line 1129) `int safe_personality(unsigned long p)`
  - `opinionated_personality` (function, line 1151) `int opinionated_personality(unsigned long *ret)`
  - `valgrind_summary_hack` (function, line 1170) `void valgrind_summary_hack(void)`
  - `pid_compare_func` (function, line 1192) `int pid_compare_func(const pid_t *a, const pid_t *b)`
  - `nice_is_valid` (function, line 1197) `bool nice_is_valid(int n)`
  - `sched_policy_is_valid` (function, line 1201) `bool sched_policy_is_valid(int policy)`
  - `sched_policy_supported` (function, line 1205) `bool sched_policy_supported(int policy)`
  - `sched_get_priority_min_safe` (function, line 1210) `int sched_get_priority_min_safe(int policy)`
  - `sched_get_priority_max_safe` (function, line 1221) `int sched_get_priority_max_safe(int policy)`
  - `reset_cached_pid` (function, line 1243) `void reset_cached_pid(void)`
  - `getpid_cached` (function, line 1248) `pid_t getpid_cached(void)`
  - `must_be_root` (function, line 1302) `int must_be_root(void)`
  - `clone_with_nested_stack` (function, line 1310) `pid_t clone_with_nested_stack(int (*fn)(void *), int flags, void *userdata)`
  - `fork_flags_to_signal` (function, line 1349) `static int fork_flags_to_signal(ForkFlags flags)`
  - `pidref_safe_fork_full` (function, line 1355) `int pidref_safe_fork_full(
                const char *name,
                const int stdio_fds[...`
  - `namespace_fork_full` (function, line 1724) `int namespace_fork_full(
                const char *outer_name,
                const char *inne...`
  - `oom_score_adjust_is_valid` (function, line 1840) `bool oom_score_adjust_is_valid(int oa)`
  - `set_oom_score_adjust` (function, line 1844) `int set_oom_score_adjust(int value)`
  - `get_oom_score_adjust` (function, line 1856) `int get_oom_score_adjust(int *ret)`
  - `rlimit_to_nice` (function, line 1879) `static int rlimit_to_nice(rlim_t limit)`
  - `setpriority_closest` (function, line 1889) `int setpriority_closest(int priority)`
  - `freeze` (function, line 1930) `_noreturn_ void freeze(void)`
  - `get_process_threads` (function, line 1952) `int get_process_threads(pid_t pid)`
  - `is_reaper_process` (function, line 1974) `int is_reaper_process(void)`
  - `make_reaper_process` (function, line 1989) `int make_reaper_process(bool b)`
  - `posix_spawn_wrapper` (function, line 2009) `int posix_spawn_wrapper(
                const char *path,
                char * const *argv,
  ...`
  - `proc_dir_open` (function, line 2122) `int proc_dir_open(DIR **ret)`
  - `proc_dir_read` (function, line 2135) `int proc_dir_read(DIR *d, pid_t *ret)`
  - `proc_dir_read_pidref` (function, line 2162) `int proc_dir_read_pidref(DIR *d, PidRef *ret)`
  - `safe_mlockall` (function, line 2190) `int safe_mlockall(int flags)`
  - `report_errno_and_exit` (function, line 2232) `_noreturn_ void report_errno_and_exit(int errno_fd, int error)`
  - `read_errno` (function, line 2247) `int read_errno(int errno_fd)`
  - `PIDREF_MAKE_FROM_PID` (function, line 1436) `&PIDREF_MAKE_FROM_PID(pid), FLAGS_SET(flags, FORK_LOG) ? WAIT_LOG : 0);`
  - `IOVEC_MAKE` (function, line 1446) `&IOVEC_MAKE(&pid, sizeof(pid)), /* iovlen= */ 1, /* flags= */ 0, &pidfd);`
  - `exec` (function, line 1560) `* long and only do minimal work before exiting or exec()ing. Doing dlopen() is not either. If people * want dlopen() they should do it before forking. This is a safety precaution in particular for * c`
  - `close_all_fds_without_malloc` (function, line 1934) `* close_all_fds_without_malloc() instead of plain close_all_fds() here, since we want this function * to be compatible with being called from signal handlers. */ (void) close_all_fds_without_malloc(NU`
  - `COMM_MAX_LEN` (macro, line 61) `#define COMM_MAX_LEN`
  - `ENVIRONMENT_BLOCK_MAX` (macro, line 542) `#define ENVIRONMENT_BLOCK_MAX`
  - `CACHED_PID_UNSET` (macro, line 1238) `#define CACHED_PID_UNSET`
  - `CACHED_PID_BUSY` (macro, line 1239) `#define CACHED_PID_BUSY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/argv-util.h`, `src/basic/capability-util.h`, `src/basic/cgroup-util.h`, `src/basic/dirent-util.h`, `src/basic/dlfcn-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/mountpoint-util.h`, `src/basic/namespace-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidfd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/raw-clone.h`, `src/basic/rlimit-util.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/stdio.h`, `src/include/musl/sys/prctl.h`, `src/include/override/sys/mman.h`, `src/include/override/sys/mount.h`, `src/include/override/sys/wait.h`, `src/systemd/sd-messages.h`

## src/basic/process-util.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ProcessCmdlineFlags` (enum, line 30)
  - `WaitFlags` (enum, line 61)
  - `ForkFlags` (enum, line 150)
  - `procfs_file_get_field` (function, line 26) `static inline int procfs_file_get_field(pid_t pid, const char *name, const char *key, char **ret)`
  - `SIGINFO_CODE_IS_DEAD` (function, line 57) `static inline bool SIGINFO_CODE_IS_DEAD(int code)`
  - `PTR_TO_PID` (function, line 109) `static inline pid_t PTR_TO_PID(const void *p)`
  - `PID_TO_PTR` (function, line 113) `static inline void* PID_TO_PTR(pid_t pid)`
  - `pid_is_valid` (function, line 130) `static inline bool pid_is_valid(pid_t p)`
  - `pid_is_automatic` (function, line 134) `static inline bool pid_is_automatic(pid_t p)`
  - `pidref_safe_fork` (function, line 185) `static inline int pidref_safe_fork(const char *name, ForkFlags flags, PidRef *ret)`
  - `namespace_fork` (function, line 202) `static inline int namespace_fork(
                const char *outer_name,
                const c...`
  - `pid_get_comm` (function, line 37) `int pid_get_comm(pid_t pid, char **ret);`
  - `pidref_get_comm` (function, line 38) `int pidref_get_comm(const PidRef *pid, char **ret);`
  - `pid_get_cmdline` (function, line 39) `int pid_get_cmdline(pid_t pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret);`
  - `pidref_get_cmdline` (function, line 40) `int pidref_get_cmdline(const PidRef *pid, size_t max_columns, ProcessCmdlineFlags flags, char **ret);`
  - `pid_get_cmdline_strv` (function, line 41) `int pid_get_cmdline_strv(pid_t pid, ProcessCmdlineFlags flags, char ***ret);`
  - `pidref_get_cmdline_strv` (function, line 42) `int pidref_get_cmdline_strv(const PidRef *pid, ProcessCmdlineFlags flags, char ***ret);`
  - `get_process_exe` (function, line 43) `int get_process_exe(pid_t pid, char **ret);`
  - `pid_get_uid` (function, line 44) `int pid_get_uid(pid_t pid, uid_t *ret);`
  - `pidref_get_uid` (function, line 45) `int pidref_get_uid(const PidRef *pid, uid_t *ret);`
  - `get_process_gid` (function, line 46) `int get_process_gid(pid_t pid, gid_t *ret);`
  - `get_process_cwd` (function, line 47) `int get_process_cwd(pid_t pid, char **ret);`
  - `get_process_root` (function, line 48) `int get_process_root(pid_t pid, char **ret);`
  - `get_process_environ` (function, line 49) `int get_process_environ(pid_t pid, char **ret);`
  - `pid_get_ppid` (function, line 50) `int pid_get_ppid(pid_t pid, pid_t *ret);`
  - `pidref_get_ppid` (function, line 51) `int pidref_get_ppid(const PidRef *pidref, pid_t *ret);`
  - `pidref_get_ppid_as_pidref` (function, line 52) `int pidref_get_ppid_as_pidref(const PidRef *pidref, PidRef *ret);`
  - `pid_get_start_time` (function, line 53) `int pid_get_start_time(pid_t pid, usec_t *ret);`
  - `pidref_get_start_time` (function, line 54) `int pidref_get_start_time(const PidRef *pid, usec_t *ret);`
  - `get_process_umask` (function, line 55) `int get_process_umask(pid_t pid, mode_t *ret);`
  - `pidref_wait_for_terminate_and_check` (function, line 69) `int pidref_wait_for_terminate_and_check(const char *name, PidRef *pidref, WaitFlags flags);`
  - `kill_and_sigcont` (function, line 71) `int kill_and_sigcont(pid_t pid, int sig);`
  - `pid_is_kernel_thread` (function, line 73) `int pid_is_kernel_thread(pid_t pid);`
  - `pidref_is_kernel_thread` (function, line 74) `int pidref_is_kernel_thread(const PidRef *pid);`
  - `getenv_for_pid` (function, line 76) `int getenv_for_pid(pid_t pid, const char *field, char **ret);`
  - `pid_is_alive` (function, line 78) `int pid_is_alive(pid_t pid);`
  - `pidref_is_alive` (function, line 79) `int pidref_is_alive(const PidRef *pidref);`
  - `pid_is_unwaited` (function, line 80) `int pid_is_unwaited(pid_t pid);`
  - `pidref_is_unwaited` (function, line 81) `int pidref_is_unwaited(PidRef *pidref);`
  - `pid_is_my_child` (function, line 82) `int pid_is_my_child(pid_t pid);`
  - `pidref_is_my_child` (function, line 83) `int pidref_is_my_child(PidRef *pidref);`
  - `pidref_from_same_root_fs` (function, line 84) `int pidref_from_same_root_fs(PidRef *a, PidRef *b);`
  - `is_main_thread` (function, line 86) `bool is_main_thread(void);`
  - `personality_from_string` (function, line 100) `unsigned long personality_from_string(const char *s);`
  - `personality_to_string` (function, line 101) `const char* personality_to_string(unsigned long p);`
  - `safe_personality` (function, line 103) `int safe_personality(unsigned long p);`
  - `opinionated_personality` (function, line 104) `int opinionated_personality(unsigned long *ret);`
  - `valgrind_summary_hack` (function, line 117) `void valgrind_summary_hack(void);`
  - `pid_compare_func` (function, line 119) `int pid_compare_func(const pid_t *a, const pid_t *b);`
  - `sched_policy_supported` (function, line 124) `bool sched_policy_supported(int policy);`
  - `sched_get_priority_min_safe` (function, line 125) `int sched_get_priority_min_safe(int policy);`
  - `sched_get_priority_max_safe` (function, line 126) `int sched_get_priority_max_safe(int policy);`
  - `getpid_cached` (function, line 138) `pid_t getpid_cached(void);`
  - `reset_cached_pid` (function, line 139) `void reset_cached_pid(void);`
  - `must_be_root` (function, line 141) `int must_be_root(void);`
  - `clone_with_nested_stack` (function, line 143) `pid_t clone_with_nested_stack(int (*fn)(void *), int flags, void *userdata);`
  - `pidref_safe_fork_full` (function, line 177) `int pidref_safe_fork_full( const char *name, const int stdio_fds[3], int except_fds[], size_t n_except_fds, ForkFlags flags, PidRef *ret);`
  - `namespace_fork_full` (function, line 189) `int namespace_fork_full( const char *outer_name, const char *inner_name, int except_fds[], size_t n_except_fds, ForkFlags flags, int pidns_fd, int mntns_fd, int netns_fd, int userns_fd, int root_fd, P`
  - `oom_score_adjust_is_valid` (function, line 218) `bool oom_score_adjust_is_valid(int oa);`
  - `set_oom_score_adjust` (function, line 219) `int set_oom_score_adjust(int value);`
  - `get_oom_score_adjust` (function, line 220) `int get_oom_score_adjust(int *ret);`
  - `proc` (function, line 228) `* these values are documented in proc(5) we feel quite confident that they are stable enough for the near future at * least to define them here too. */ #define TASKS_MAX 4194303U assert_cc(TASKS_MAX <`
  - `setpriority_closest` (function, line 234) `int setpriority_closest(int priority);`
  - `freeze` (function, line 236) `_noreturn_ void freeze(void);`
  - `get_process_threads` (function, line 238) `int get_process_threads(pid_t pid);`
  - `is_reaper_process` (function, line 240) `int is_reaper_process(void);`
  - `make_reaper_process` (function, line 241) `int make_reaper_process(bool b);`
  - `posix_spawn_wrapper` (function, line 243) `int posix_spawn_wrapper( const char *path, char * const *argv, char * const *envp, const char *cgroup, PidRef *ret_pidref);`
  - `proc_dir_open` (function, line 250) `int proc_dir_open(DIR **ret);`
  - `proc_dir_read` (function, line 251) `int proc_dir_read(DIR *d, pid_t *ret);`
  - `proc_dir_read_pidref` (function, line 252) `int proc_dir_read_pidref(DIR *d, PidRef *ret);`
  - `safe_mlockall` (function, line 254) `int safe_mlockall(int flags);`
  - `report_errno_and_exit` (function, line 256) `_noreturn_ void report_errno_and_exit(int errno_fd, int error);`
  - `read_errno` (function, line 257) `int read_errno(int errno_fd);`
  - `procfs_file_alloca` (macro, line 11) `#define procfs_file_alloca(pid, field)`
  - `PERSONALITY_INVALID` (macro, line 92) `#define PERSONALITY_INVALID`
  - `OPINIONATED_PERSONALITY_MASK` (macro, line 98) `#define OPINIONATED_PERSONALITY_MASK`
  - `PID_AUTOMATIC` (macro, line 128) `#define PID_AUTOMATIC`
  - `PID_T_MAX` (macro, line 223) `#define PID_T_MAX`
  - `TASKS_MAX` (macro, line 230) `#define TASKS_MAX`
- Depends on: `src/basic/basic-forward.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/string-util.h`, `src/include/override/signal.h`
- Imported by: `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/basic/ansi-color.c`, `src/basic/argv-util.c`, `src/basic/audit-util.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/env-util.c`, `src/basic/fd-util.c`, `src/basic/fs-util.c`, `src/basic/hashmap.c`, `src/basic/limits-util.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/log.c`, `src/basic/namespace-util.c`, `src/basic/origin-id.h`, `src/basic/parse-util.c`, `src/basic/pidfd-util.c`, `src/basic/pidref.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/random-util.c`, `src/basic/raw-clone.c`, `src/basic/rlimit-util.c`, `src/basic/signal-util.c`, `src/basic/socket-util.c`, `src/basic/terminal-util.c`, `src/basic/uid-range.c`, `src/basic/virt.c`, `src/cgtop/cgtop.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/crash-handler.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/unit.c`, `src/core/varlink-execute.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/fsck/fsck.c`, `src/getty-generator/getty-generator.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homework-cifs.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/import/export-tar.c`, `src/import/import-common.c`, `src/import/import-tar.c`, `src/import/importd.c`, `src/import/pull-common.c`, `src/import/pull-oci.c`, `src/import/pull-tar.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`, `src/journal/journald.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/test-bus-cleanup.c`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/test-journal-init.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localed-util.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-brightness.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-session.c`, `src/login/logind-utmp.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/machine/image-dbus.c`, `src/machine/image-varlink.c`, `src/machine/image.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-core.c`, `src/machine/operation.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/notify/notify.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/oom/test-oomd-util.c`, `src/portable/portable.c`, `src/portable/portabled-image-bus.c`, `src/portable/portabled-operation.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/quotacheck/quotacheck.c`, `src/remount-fs/remount-fs.c`, `src/repart/repart.c`, `src/resolve/test-resolved-stream.c`, `src/run/run.c`, `src/shared/ask-password-api.c`, `src/shared/async.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-unit-util.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/common-signal.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/edit-util.c`, `src/shared/elf-util.c`, `src/shared/enable-mempool.c`, `src/shared/exec-util.c`, `src/shared/fork-notify.c`, `src/shared/format-table.c`, `src/shared/hostname-setup.c`, `src/shared/killall.c`, `src/shared/machine-id-setup.c`, `src/shared/mkfs-util.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/notify-recv.c`, `src/shared/nsresource.c`, `src/shared/osc-context.c`, `src/shared/pager.c`, `src/shared/pam-util.c`, `src/shared/seccomp-util.c`, `src/shared/smack-util.c`, `src/shared/swtpm-util.c`, `src/shared/tests.c`, `src/shared/user-record-show.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/socket-activate/socket-activate.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-compat-halt.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/test/test-argv-util.c`, `src/test/test-async.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-capability-util.c`, `src/test/test-cgroup-setup.c`, `src/test/test-cgroup-util.c`, `src/test/test-compress-benchmark.c`, `src/test/test-daemon.c`, `src/test/test-data-fd-util.c`, `src/test/test-env-util.c`, `src/test/test-execute.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-hostname-setup.c`, `src/test/test-log.c`, `src/test/test-mempress.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace-util.c`, `src/test/test-namespace.c`, `src/test/test-notify-recv.c`, `src/test/test-nss-hosts.c`, `src/test/test-path-util.c`, `src/test/test-pidref.c`, `src/test/test-process-util.c`, `src/test/test-procfs-util.c`, `src/test/test-progress-bar.c`, `src/test/test-reread-partition-table.c`, `src/test/test-rlimit-util.c`, `src/test/test-rm-rf.c`, `src/test/test-seccomp.c`, `src/test/test-set-disable-mempool.c`, `src/test/test-signal-util.c`, `src/test/test-socket-bind.c`, `src/test/test-socket-util.c`, `src/test/test-specifier.c`, `src/test/test-terminal-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-umask-util.c`, `src/test/test-watch-pid.c`, `src/timesync/timesyncd.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udev-worker.c`, `src/udev/udevadm-lock.c`, `src/udev/udevd.c`, `src/userdb/userdbd-manager.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn.c`

## src/basic/procfs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `procfs_get_pid_max` (function, line 16) `int procfs_get_pid_max(uint64_t *ret)`
  - `procfs_get_threads_max` (function, line 29) `int procfs_get_threads_max(uint64_t *ret)`
  - `procfs_tasks_set_limit` (function, line 42) `int procfs_tasks_set_limit(uint64_t limit)`
  - `procfs_tasks_get_current` (function, line 91) `int procfs_tasks_get_current(uint64_t *ret)`
  - `calc_gcd64` (function, line 116) `static uint64_t calc_gcd64(uint64_t a, uint64_t b)`
  - `procfs_cpu_get_usage` (function, line 130) `int procfs_cpu_get_usage(nsec_t *ret)`
  - `convert_meminfo_value_to_uint64_bytes` (function, line 178) `int convert_meminfo_value_to_uint64_bytes(const char *s, uint64_t *ret)`
  - `procfs_memory_get` (function, line 209) `int procfs_memory_get(uint64_t *ret_total, uint64_t *ret_used)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/procfs-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`

## src/basic/procfs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `procfs_memory_get_used` (function, line 15) `static inline int procfs_memory_get_used(uint64_t *ret)`
  - `procfs_get_pid_max` (function, line 6) `int procfs_get_pid_max(uint64_t *ret);`
  - `procfs_get_threads_max` (function, line 7) `int procfs_get_threads_max(uint64_t *ret);`
  - `procfs_tasks_set_limit` (function, line 9) `int procfs_tasks_set_limit(uint64_t limit);`
  - `procfs_tasks_get_current` (function, line 10) `int procfs_tasks_get_current(uint64_t *ret);`
  - `procfs_cpu_get_usage` (function, line 12) `int procfs_cpu_get_usage(nsec_t *ret);`
  - `procfs_memory_get` (function, line 14) `int procfs_memory_get(uint64_t *ret_total, uint64_t *ret_used);`
  - `convert_meminfo_value_to_uint64_bytes` (function, line 19) `int convert_meminfo_value_to_uint64_bytes(const char *s, uint64_t *ret);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/limits-util.c`, `src/basic/procfs-util.c`, `src/cgtop/cgtop.c`, `src/core/cgroup.c`, `src/journal/journald-context.c`, `src/oom/oomd-util.c`, `src/test/test-process-util.c`, `src/test/test-procfs-util.c`

## src/basic/psi-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `read_resource_pressure` (function, line 16) `int read_resource_pressure(const char *path, PressureType type, ResourcePressure *ret)`
  - `is_pressure_supported` (function, line 107) `int is_pressure_supported(void)`
  - `FOREACH_STRING` (function, line 117) `FOREACH_STRING(p, "/proc/pressure/cpu", "/proc/pressure/io", "/proc/pressure/memory")`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/psi-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/musl/stdio.h`

## src/basic/psi-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResourcePressure` (struct, line 13)
  - `PressureType` (enum, line 7)
  - `avg10` (type_alias, line 13) `typedef struct ResourcePressure { loadavg_t avg10;`
  - `read_resource_pressure` (function, line 25) `int read_resource_pressure(const char *path, PressureType type, ResourcePressure *ret);`
  - `is_pressure_supported` (function, line 28) `int is_pressure_supported(void);`
  - `MEMORY_PRESSURE_DEFAULT_TYPE` (macro, line 31) `#define MEMORY_PRESSURE_DEFAULT_TYPE`
  - `MEMORY_PRESSURE_DEFAULT_THRESHOLD_USEC` (macro, line 32) `#define MEMORY_PRESSURE_DEFAULT_THRESHOLD_USEC`
  - `MEMORY_PRESSURE_DEFAULT_WINDOW_USEC` (macro, line 33) `#define MEMORY_PRESSURE_DEFAULT_WINDOW_USEC`
- Depends on: `src/basic/basic-forward.h`, `src/basic/parse-util.h`
- Imported by: `src/basic/psi-util.c`, `src/core/exec-invoke.c`, `src/core/manager.c`, `src/libsystemd/sd-event/sd-event.c`, `src/oom/oomd-util.h`, `src/oom/oomd.c`, `src/shared/condition.c`, `src/test/test-condition.c`, `src/test/test-psi-util.c`

## src/basic/pthread-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pthread_mutex_lock_assert` (function, line 8) `static inline pthread_mutex_t* pthread_mutex_lock_assert(pthread_mutex_t *mutex)`
  - `pthread_mutex_unlock_assertp` (function, line 13) `static inline void pthread_mutex_unlock_assertp(pthread_mutex_t **mutexp)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/nss-systemd/nss-systemd.c`

## src/basic/random-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `random_bytes` (function, line 70) `void random_bytes(void *p, size_t n)`
  - `crypto_random_bytes` (function, line 99) `int crypto_random_bytes(void *p, size_t n)`
  - `crypto_random_bytes_allocate_iovec` (function, line 123) `int crypto_random_bytes_allocate_iovec(size_t n, struct iovec *ret)`
  - `random_pool_size` (function, line 141) `size_t random_pool_size(void)`
  - `random_write_entropy` (function, line 164) `int random_write_entropy(int fd, const void *seed, size_t size, bool credit)`
  - `random_u64_range` (function, line 208) `uint64_t random_u64_range(uint64_t m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/pidfd-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/sha256.h`, `src/basic/time-util.h`, `src/include/musl/string.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/random-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `random_u64` (function, line 10) `static inline uint64_t random_u64(void)`
  - `random_u32` (function, line 16) `static inline uint32_t random_u32(void)`
  - `random_bytes` (function, line 6) `void random_bytes(void *p, size_t n) _nonnull_if_nonzero_(1, 2);`
  - `crypto_random_bytes` (function, line 7) `int crypto_random_bytes(void *p, size_t n) _nonnull_if_nonzero_(1, 2);`
  - `crypto_random_bytes_allocate_iovec` (function, line 8) `int crypto_random_bytes_allocate_iovec(size_t n, struct iovec *ret);`
  - `random_pool_size` (function, line 27) `size_t random_pool_size(void);`
  - `random_write_entropy` (function, line 29) `int random_write_entropy(int fd, const void *seed, size_t size, bool credit) _nonnull_if_nonzero_(2, 3);`
  - `random_u64_range` (function, line 31) `uint64_t random_u64_range(uint64_t max);`
  - `RANDOM_POOL_SIZE_MIN` (macro, line 23) `#define RANDOM_POOL_SIZE_MIN`
  - `RANDOM_POOL_SIZE_MAX` (macro, line 24) `#define RANDOM_POOL_SIZE_MAX`
  - `RANDOM_EFI_SEED_SIZE` (macro, line 25) `#define RANDOM_EFI_SEED_SIZE`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/fs-util.c`, `src/basic/hashmap.c`, `src/basic/in-addr-util.c`, `src/basic/origin-id.h`, `src/basic/random-util.c`, `src/basic/socket-util.c`, `src/basic/tmpfile-util.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/main.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/timer.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-pkcs11.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/home/homed-manager.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/journal/journalctl-authenticate.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/network/netdev/wireguard.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-manager.c`, `src/resolve/test-dnssec-complex.c`, `src/resolve/test-resolved-stream.c`, `src/shared/ask-password-api.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/dns-answer.c`, `src/shared/fido2-util.c`, `src/shared/loop-util.c`, `src/shared/openssl-util.c`, `src/shared/pkcs11-util.c`, `src/shared/recovery-key.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shutdown/umount.c`, `src/storagetm/storagetm.c`, `src/test/test-alloc-util.c`, `src/test/test-capability-list.c`, `src/test/test-chase.c`, `src/test/test-compress-benchmark.c`, `src/test/test-compress.c`, `src/test/test-fd-util.c`, `src/test/test-fileio.c`, `src/test/test-firewall-util.c`, `src/test/test-fs-util.c`, `src/test/test-hexdecoct.c`, `src/test/test-mempool.c`, `src/test/test-mempress.c`, `src/test/test-mount-util.c`, `src/test/test-progress-bar.c`, `src/test/test-random-util.c`, `src/test/test-set.c`, `src/test/test-socket-util.c`, `src/test/test-time-util.c`, `src/test/test-unit-file.c`, `src/timesync/timesyncd-manager.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_serial.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`

## src/basic/ratelimit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ratelimit_below` (function, line 9) `bool ratelimit_below(RateLimit *rl)`
  - `ratelimit_num_dropped` (function, line 33) `unsigned ratelimit_num_dropped(const RateLimit *rl)`
  - `ratelimit_end` (function, line 42) `usec_t ratelimit_end(const RateLimit *rl)`
  - `ratelimit_left` (function, line 51) `usec_t ratelimit_left(const RateLimit *rl)`
- Depends on: `src/basic/ratelimit.h`, `src/basic/time-util.h`

## src/basic/ratelimit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RateLimit` (struct, line 6)
  - `interval` (type_alias, line 5) `typedef struct RateLimit { usec_t interval;`
  - `ratelimit_reset` (function, line 15) `static inline void ratelimit_reset(RateLimit *rl)`
  - `ratelimit_configured` (function, line 19) `static inline bool ratelimit_configured(const RateLimit *rl)`
  - `ratelimit_below` (function, line 23) `bool ratelimit_below(RateLimit *rl);`
  - `ratelimit_num_dropped` (function, line 25) `unsigned ratelimit_num_dropped(const RateLimit *rl);`
  - `ratelimit_end` (function, line 27) `usec_t ratelimit_end(const RateLimit *rl);`
  - `ratelimit_left` (function, line 28) `usec_t ratelimit_left(const RateLimit *rl);`
  - `RATELIMIT_OFF` (macro, line 13) `#define RATELIMIT_OFF`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/fs-util.c`, `src/basic/log-ratelimit.h`, `src/basic/log.c`, `src/basic/ratelimit.c`, `src/core/execute.h`, `src/core/manager.c`, `src/core/unit.h`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-tar.c`, `src/journal/journald-manager.h`, `src/libsystemd/sd-event/event-source.h`, `src/libsystemd/sd-json/sd-json.c`, `src/mountfsd/mountfsd-manager.h`, `src/network/networkd-link.h`, `src/nsresourced/nsresourced-manager.h`, `src/repart/repart.c`, `src/resolve/resolved-dns-scope.h`, `src/resolve/resolved-hook.c`, `src/shared/serialize.c`, `src/shared/watchdog.c`, `src/test/test-ratelimit.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-manager.h`, `src/userdb/userdbd-manager.h`

## src/basic/raw-clone.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clone` (function, line 43) `* of the raw clone() system call is reversed. */ ret = (pid_t) syscall(__NR_clone, NULL, flags);`
- Depends on: `src/basic/process-util.h`, `src/basic/raw-clone.h`, `src/include/override/sched.h`, `src/include/override/sys/syscall.h`

## src/basic/raw-clone.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `raw_clone` (function, line 8) `pid_t raw_clone(unsigned long flags);`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/sched.h`
- Imported by: `src/basic/process-util.c`, `src/basic/raw-clone.c`, `src/core/crash-handler.c`, `src/nspawn/nspawn.c`, `src/test/test-raw-clone.c`, `src/test/test-seccomp.c`

## src/basic/recurse-dir.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sort_func` (function, line 18) `static int sort_func(struct dirent * const *a, struct dirent * const *b)`
  - `ignore_dirent` (function, line 22) `static bool ignore_dirent(const struct dirent *de, RecurseDirFlags flags)`
  - `readdir_all` (function, line 32) `int readdir_all(int dir_fd, RecurseDirFlags flags, DirectoryEntries **ret)`
  - `FOREACH_DIRENT_IN_BUFFER` (function, line 82) `FOREACH_DIRENT_IN_BUFFER(entry, de->buffer, de->buffer_size)`
  - `FOREACH_DIRENT_IN_BUFFER` (function, line 112) `FOREACH_DIRENT_IN_BUFFER(entry, de->buffer, de->buffer_size)`
  - `readdir_all_at` (function, line 134) `int readdir_all_at(int fd, const char *path, RecurseDirFlags flags, DirectoryEntries **ret)`
  - `recurse_dir` (function, line 146) `int recurse_dir(
                int dir_fd,
                const char *path,
                un...`
  - `FOREACH_ARRAY` (function, line 194) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `recurse_dir_at` (function, line 501) `int recurse_dir_at(
                int atfd,
                const char *path,
                u...`
  - `DEFAULT_RECURSION_MAX` (macro, line 16) `#define DEFAULT_RECURSION_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/recurse-dir.h`, `src/basic/sort-util.h`

## src/basic/recurse-dir.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DirectoryEntries` (struct, line 20)
  - `RecurseDirFlags` (enum, line 8)
  - `RecurseDirEvent` (enum, line 30)
  - `n_entries` (type_alias, line 19) `typedef struct DirectoryEntries { size_t n_entries;`
  - `readdir_all` (function, line 27) `int readdir_all(int dir_fd, RecurseDirFlags flags, DirectoryEntries **ret);`
  - `readdir_all_at` (function, line 28) `int readdir_all_at(int fd, const char *path, RecurseDirFlags flags, DirectoryEntries **ret);`
  - `RECURSE_DIR_CONTINUE` (function, line 65) `* * RECURSE_DIR_CONTINUE (i.e. 0) → continue with next entry * RECURSE_DIR_LEAVE_DIRECTORY → leave current directory immediately, don't process further siblings * RECURSE_DIR_SKIP_ENTRY → skip this en`
  - `recurse_dir` (function, line 80) `int recurse_dir(int dir_fd, const char *path, unsigned statx_mask, unsigned n_depth_max, RecurseDirFlags flags, recurse_dir_func_t func, void *userdata);`
  - `recurse_dir_at` (function, line 81) `int recurse_dir_at(int atfd, const char *path, unsigned statx_mask, unsigned n_depth_max, RecurseDirFlags flags, recurse_dir_func_t func, void *userdata);`
  - `RECURSE_DIR_CONTINUE` (macro, line 53) `#define RECURSE_DIR_CONTINUE`
  - `RECURSE_DIR_LEAVE_DIRECTORY` (macro, line 54) `#define RECURSE_DIR_LEAVE_DIRECTORY`
  - `RECURSE_DIR_SKIP_ENTRY` (macro, line 55) `#define RECURSE_DIR_SKIP_ENTRY`
  - `RECURSE_DIR_UNLINK` (macro, line 56) `#define RECURSE_DIR_UNLINK`
  - `RECURSE_DIR_UNLINK_GRACEFUL` (macro, line 57) `#define RECURSE_DIR_UNLINK_GRACEFUL`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/chattr-util.c`, `src/basic/recurse-dir.c`, `src/bootctl/bootctl-cleanup.c`, `src/core/exec-credential.c`, `src/core/import-creds.c`, `src/core/kmod-setup.c`, `src/core/socket.c`, `src/debug-generator/debug-generator.c`, `src/dissect/dissect.c`, `src/home/homectl.c`, `src/home/homework-blob.c`, `src/kernel-install/kernel-install.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/userns-registry.c`, `src/report/report.c`, `src/shared/bootspec.c`, `src/shared/cgroup-setup.c`, `src/shared/creds-util.c`, `src/shared/discover-image.c`, `src/shared/kbd-util.c`, `src/shared/mkfs-util.c`, `src/shared/mount-setup.c`, `src/shared/mstack.c`, `src/shared/tar-util.c`, `src/shared/tpm2-util.c`, `src/shared/vpick.c`, `src/storagetm/storagetm.c`, `src/test/test-recurse-dir.c`, `src/userdb/userdbctl.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/replace-var.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_variable` (function, line 12) `static int get_variable(const char *b, char **r)`
  - `replace_var` (function, line 34) `char* replace_var(const char *text, char *(*lookup)(const char *variable, void *userdata), void *...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/replace-var.h`, `src/basic/string-util.h`

## src/basic/replace-var.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `replace_var` (function, line 6) `char* replace_var(const char *text, char *(*lookup)(const char *variable, void *userdata), void *userdata);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/replace-var.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/test/test-replace-var.c`

## src/basic/rlimit-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `setrlimit_closest` (function, line 17) `int setrlimit_closest(int resource, const struct rlimit *rlim)`
  - `setrlimit_closest_all` (function, line 53) `int setrlimit_closest_all(const struct rlimit *const *rlim, int *which_failed)`
  - `rlimit_parse_u64` (function, line 79) `static int rlimit_parse_u64(const char *val, rlim_t *ret)`
  - `rlimit_parse_size` (function, line 104) `static int rlimit_parse_size(const char *val, rlim_t *ret)`
  - `rlimit_parse_sec` (function, line 126) `static int rlimit_parse_sec(const char *val, rlim_t *ret)`
  - `rlimit_parse_usec` (function, line 150) `static int rlimit_parse_usec(const char *val, rlim_t *ret)`
  - `rlimit_parse_nice` (function, line 169) `static int rlimit_parse_nice(const char *val, rlim_t *ret)`
  - `rlimit_parse_one` (function, line 238) `int rlimit_parse_one(int resource, const char *val, rlim_t *ret)`
  - `rlimit_parse` (function, line 250) `int rlimit_parse(int resource, const char *val, struct rlimit *ret)`
  - `rlimit_format` (function, line 291) `int rlimit_format(const struct rlimit *rl, char **ret)`
  - `rlimits_list` (function, line 335) `void rlimits_list(const char *prefix)`
  - `rlimit_from_string_harder` (function, line 340) `int rlimit_from_string_harder(const char *s)`
  - `rlimit_free_all` (function, line 356) `void rlimit_free_all(struct rlimit **rl)`
  - `rlimit_copy_all` (function, line 360) `int rlimit_copy_all(struct rlimit* target[static _RLIMIT_MAX], struct rlimit* const source[static...`
  - `rlimit_nofile_bump` (function, line 381) `int rlimit_nofile_bump(int limit)`
  - `rlimit_nofile_safe` (function, line 402) `int rlimit_nofile_safe(void)`
  - `pid_getrlimit` (function, line 425) `int pid_getrlimit(pid_t pid, int resource, struct rlimit *ret)`
  - `STRV_FOREACH` (function, line 475) `STRV_FOREACH(i, strv_skip(l, 1))`
  - `select` (function, line 406) `* select() */ if (getrlimit(RLIMIT_NOFILE, &rl) < 0) return log_debug_errno(errno, "Failed to query RLIMIT_NOFILE: %m");`
  - `prlimit` (function, line 461) `* contrast to querying the data via prlimit() */ const char *p = procfs_file_alloca(pid, "limits");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/rlimit-util.h`, `src/basic/string-table.h`, `src/basic/strv.h`, `src/basic/time-util.h`

## src/basic/rlimit-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rlimits_list` (function, line 12) `void rlimits_list(const char *prefix);`
  - `setrlimit_closest` (function, line 14) `int setrlimit_closest(int resource, const struct rlimit *rlim);`
  - `setrlimit_closest_all` (function, line 15) `int setrlimit_closest_all(const struct rlimit * const *rlim, int *which_failed);`
  - `rlimit_parse_one` (function, line 17) `int rlimit_parse_one(int resource, const char *val, rlim_t *ret);`
  - `rlimit_parse` (function, line 18) `int rlimit_parse(int resource, const char *val, struct rlimit *ret);`
  - `rlimit_format` (function, line 20) `int rlimit_format(const struct rlimit *rl, char **ret);`
  - `rlimit_copy_all` (function, line 22) `int rlimit_copy_all(struct rlimit* target[static _RLIMIT_MAX], struct rlimit* const source[static _RLIMIT_MAX]);`
  - `rlimit_free_all` (function, line 23) `void rlimit_free_all(struct rlimit **rl);`
  - `rlimit_nofile_bump` (function, line 27) `int rlimit_nofile_bump(int limit);`
  - `rlimit_nofile_safe` (function, line 28) `int rlimit_nofile_safe(void);`
  - `pid_getrlimit` (function, line 30) `int pid_getrlimit(pid_t pid, int resource, struct rlimit *ret);`
  - `_RLIMIT_MAX` (macro, line 8) `#define _RLIMIT_MAX`
  - `RLIMIT_MAKE_CONST` (macro, line 25) `#define RLIMIT_MAKE_CONST(lim)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/process-util.c`, `src/basic/rlimit-util.c`, `src/core/crash-handler.c`, `src/core/dbus-execute.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/execute.h`, `src/core/main.c`, `src/core/manager.c`, `src/core/varlink-common.c`, `src/home/homectl.c`, `src/login/pam_systemd.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-settings.h`, `src/nspawn/nspawn.c`, `src/shared/bus-get-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/conf-parser.c`, `src/shared/logs-show.c`, `src/shared/tests.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/user-record.h`, `src/shutdown/shutdown.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-fd-util.c`, `src/test/test-process-util.c`, `src/test/test-rlimit-util.c`, `src/test/test-socket-bind.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udevd.c`

## src/basic/runtime-scope.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/basic/runtime-scope.h`, `src/basic/string-table.h`

## src/basic/runtime-scope.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RuntimeScope` (enum, line 6)
  - `runtime_scope_to_socket_mode` (function, line 17) `static inline mode_t runtime_scope_to_socket_mode(RuntimeScope scope)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-blame.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-dump.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-log-control.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-time.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/basic/runtime-scope.c`, `src/busctl/busctl.c`, `src/cgls/cgls.c`, `src/core/namespace.h`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/home/homectl.c`, `src/hostname/hostnamectl.c`, `src/import/export.c`, `src/import/import-fs.c`, `src/import/import-generator.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/pull.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl.c`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-path/path-lookup.h`, `src/locale/localectl.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/machine/machinectl.c`, `src/machine/machined.h`, `src/mount/mount-tool.c`, `src/nspawn/nspawn.c`, `src/portable/portable.h`, `src/portable/portabled.h`, `src/report/report.c`, `src/run/run.c`, `src/shared/cgroup-show.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/fork-notify.c`, `src/shared/install.h`, `src/shared/mount-util.c`, `src/shared/service-util.c`, `src/shared/snapshot-util.c`, `src/shared/specifier.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`, `src/test/test-emergency-action.c`, `src/test/test-specifier.c`, `src/timedate/timedatectl.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/set.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `set_free` (function, line 12) `static inline Set* set_free(Set *s)`
  - `set_get` (function, line 23) `static inline void *set_get(const Set *s, const void *key)`
  - `set_contains` (function, line 28) `static inline bool set_contains(const Set *s, const void *key)`
  - `set_remove` (function, line 32) `static inline void *set_remove(Set *s, const void *key)`
  - `set_reserve` (function, line 42) `static inline int set_reserve(Set *h, unsigned entries_add)`
  - `set_move` (function, line 46) `static inline int set_move(Set *s, Set *other)`
  - `set_move_one` (function, line 50) `static inline int set_move_one(Set *s, Set *other, const void *key)`
  - `set_size` (function, line 54) `static inline unsigned set_size(const Set *s)`
  - `set_isempty` (function, line 58) `static inline bool set_isempty(const Set *s)`
  - `set_buckets` (function, line 62) `static inline unsigned set_buckets(const Set *s)`
  - `set_iterate` (function, line 66) `static inline bool set_iterate(const Set *s, Iterator *i, void **value)`
  - `set_clear` (function, line 70) `static inline void set_clear(Set *s)`
  - `set_steal_first` (function, line 74) `static inline void *set_steal_first(Set *s)`
  - `set_first` (function, line 81) `static inline void *set_first(const Set *s)`
  - `set_get_strv` (function, line 87) `static inline char **set_get_strv(Set *s)`
  - `set_ensure_allocated` (function, line 18) `int set_ensure_allocated(Set **s, const struct hash_ops *hash_ops);`
  - `set_put` (function, line 20) `int set_put(Set *s, const void *key);`
  - `set_remove_and_put` (function, line 38) `int set_remove_and_put(Set *s, const void *old_key, const void *new_key);`
  - `set_merge` (function, line 40) `int set_merge(Set *s, Set *other);`
  - `set_to_strv` (function, line 91) `char** set_to_strv(Set **s);`
  - `set_ensure_put` (function, line 93) `int set_ensure_put(Set **s, const struct hash_ops *hash_ops, const void *key);`
  - `set_ensure_consume` (function, line 95) `int set_ensure_consume(Set **s, const struct hash_ops *hash_ops, void *key);`
  - `set_consume` (function, line 97) `int set_consume(Set *s, void *value);`
  - `set_put_strndup_full` (function, line 99) `int set_put_strndup_full(Set **s, const struct hash_ops *hash_ops, const char *p, size_t n);`
  - `set_put_strdupv_full` (function, line 104) `int set_put_strdupv_full(Set **s, const struct hash_ops *hash_ops, char **l);`
  - `set_put_strsplit` (function, line 107) `int set_put_strsplit(Set *s, const char *v, const char *separators, ExtractFlags flags);`
  - `set_strjoin` (function, line 121) `int set_strjoin(Set *s, const char *separator, bool wrap_with_separator, char **ret);`
  - `set_equal` (function, line 123) `bool set_equal(Set *a, Set *b);`
  - `set_fnmatch` (function, line 125) `bool set_fnmatch(Set *include_patterns, Set *exclude_patterns, const char *needle);`
  - `set_free_and_replace` (macro, line 7) `#define set_free_and_replace(a, b)`
  - `set_copy` (macro, line 16) `#define set_copy(s)`
  - `set_put_strdup_full` (macro, line 100) `#define set_put_strdup_full(s, hash_ops, p)`
  - `set_put_strndup` (macro, line 101) `#define set_put_strndup(s, p, n)`
  - `set_put_strdup` (macro, line 102) `#define set_put_strdup(s, p)`
  - `set_put_strdupv` (macro, line 105) `#define set_put_strdupv(s, l)`
  - `_SET_FOREACH` (macro, line 109) `#define _SET_FOREACH(e, s, i)`
  - `SET_FOREACH` (macro, line 111) `#define SET_FOREACH(e, s)`
  - `SET_FOREACH_MOVE` (macro, line 114) `#define SET_FOREACH_MOVE(e, d, s)`
  - `_cleanup_set_free_` (macro, line 119) `#define _cleanup_set_free_`
- Depends on: `src/basic/basic-forward.h`, `src/basic/hashmap.h`
- Imported by: `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-verify-util.c`, `src/basic/cgroup-util.c`, `src/basic/conf-files.c`, `src/basic/hashmap.c`, `src/basic/locale-util.c`, `src/basic/nulstr-util.c`, `src/busctl/busctl.c`, `src/busctl/test-busctl-introspect.c`, `src/core/automount.c`, `src/core/bpf-firewall.c`, `src/core/bpf-restrict-fs.c`, `src/core/bpf-restrict-ifaces.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/job.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/scope.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/transaction.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/import/importd.c`, `src/import/pull-oci.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl.c`, `src/journal/journald-client.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/libsystemd-network/fuzz-ndisc-rs.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-ndisc-neighbor.c`, `src/libsystemd-network/sd-ndisc-redirect.c`, `src/libsystemd-network/sd-ndisc-router-solicit.c`, `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-filter.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/login/logind-brightness.c`, `src/login/logind-seat.c`, `src/login/user-runtime-dir.c`, `src/machine/machined-resolve-hook.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/mountfsd/mountfsd-manager.c`, `src/network/netdev/bond.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macvlan.c`, `src/network/netdev/netdev-util.c`, `src/network/netdev/vlan.c`, `src/network/netdev/wireguard.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-pool.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-radv.c`, `src/network/networkd-resolve-hook.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wwan.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`, `src/network/test-networkd-conf.c`, `src/nsresourced/nsresourced-manager.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/portable/portable.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/shared/acl-util.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/bus-message-util.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/cgroup-setup.c`, `src/shared/conf-parser.c`, `src/shared/dns-configuration.c`, `src/shared/dns-packet.c`, `src/shared/dropin.c`, `src/shared/elf-util.c`, `src/shared/fdset.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/install.c`, `src/shared/journal-file-util.c`, `src/shared/kbd-util.c`, `src/shared/killall.c`, `src/shared/logs-show.c`, `src/shared/mount-util.c`, `src/shared/net-condition.c`, `src/shared/netif-sriov.c`, `src/shared/reread-partition-table.c`, `src/shared/seccomp-util.c`, `src/shared/serialize.c`, `src/shared/unit-file.c`, `src/shared/userdb.c`, `src/socket-proxy/socket-proxyd.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate.c`, `src/sysusers/sysusers.c`, `src/test/test-bpf-firewall.c`, `src/test/test-hash-funcs.c`, `src/test/test-in-addr-prefix-util.c`, `src/test/test-json.c`, `src/test/test-load-fragment.c`, `src/test/test-nulstr-util.c`, `src/test/test-prioq.c`, `src/test/test-seccomp.c`, `src/test/test-serialize.c`, `src/test/test-set-disable-mempool.c`, `src/test/test-set.c`, `src/test/test-unit-file.c`, `src/test/test-watch-pid.c`, `src/timedate/timedated.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-manager.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-trigger.c`, `src/userdb/userdbd-manager.c`

## src/basic/sha256.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sha256_fd` (function, line 10) `int sha256_fd(int fd, uint64_t max_size, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `parse_sha256` (function, line 36) `int parse_sha256(const char *s, uint8_t ret[static SHA256_DIGEST_SIZE])`
  - `sha256_is_valid` (function, line 53) `bool sha256_is_valid(const char *s)`
  - `in_charset` (function, line 54) `return s && in_charset(s, HEXDIGITS) && (strlen(s) == SHA256_DIGEST_SIZE * 2);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hexdecoct.h`, `src/basic/sha256.h`, `src/basic/string-util.h`

## src/basic/sha256.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sha256_fd` (function, line 8) `int sha256_fd(int fd, uint64_t max_size, uint8_t ret[static SHA256_DIGEST_SIZE]);`
  - `parse_sha256` (function, line 10) `int parse_sha256(const char *s, uint8_t ret[static SHA256_DIGEST_SIZE]);`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/sha256-fundamental.h`
- Imported by: `src/basic/hmac.c`, `src/basic/hmac.h`, `src/basic/random-util.c`, `src/basic/sha256.c`, `src/bootctl/bootctl-random-seed.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/dissect/dissect.c`, `src/home/homework-blob.c`, `src/home/user-record-util.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/random-seed/random-seed-tool.c`, `src/shared/openssl-util.h`, `src/shared/tar-util.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/test/test-sha256.c`, `src/vmspawn/vmspawn.c`

## src/basic/sigbus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sigbus_push` (function, line 23) `static void sigbus_push(void *addr)`
  - `FOREACH_ELEMENT` (function, line 27) `FOREACH_ELEMENT(u, sigbus_queue)`
  - `sigbus_pop` (function, line 56) `int sigbus_pop(void **ret)`
  - `sigbus_handler` (function, line 92) `static void sigbus_handler(int sn, siginfo_t *si, void *data)`
  - `sigbus_install` (function, line 118) `void sigbus_install(void)`
  - `sigbus_reset` (function, line 136) `void sigbus_reset(void)`
  - `SIGBUS_QUEUE_MAX` (macro, line 10) `#define SIGBUS_QUEUE_MAX`
- Depends on: `src/basic/memory-util.h`, `src/basic/sigbus.h`, `src/basic/signal-util.h`, `src/include/override/signal.h`, `src/include/override/sys/mman.h`

## src/basic/sigbus.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sigbus_install` (function, line 6) `void sigbus_install(void);`
  - `sigbus_reset` (function, line 7) `void sigbus_reset(void);`
  - `sigbus_pop` (function, line 9) `int sigbus_pop(void **ret);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/sigbus.c`, `src/journal/journald.c`, `src/libsystemd/sd-journal/mmap-cache.c`, `src/shared/logs-show.c`, `src/test/test-sigbus.c`

## src/basic/signal-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `reset_all_signal_handlers` (function, line 14) `int reset_all_signal_handlers(void)`
  - `reset_signal_mask` (function, line 33) `int reset_signal_mask(void)`
  - `sigaction_many_internal` (function, line 42) `int sigaction_many_internal(const struct sigaction *sa, ...)`
  - `sigset_add_many_ap` (function, line 62) `static int sigset_add_many_ap(sigset_t *ss, va_list ap)`
  - `sigset_add_many_internal` (function, line 81) `int sigset_add_many_internal(sigset_t *ss, ...)`
  - `sigprocmask_many_internal` (function, line 92) `int sigprocmask_many_internal(int how, sigset_t *ret_old_mask, ...)`
  - `signal_to_string` (function, line 148) `const char* signal_to_string(int signo)`
  - `signal_from_string` (function, line 164) `int signal_from_string(const char *s)`
  - `nop_signal_handler` (function, line 226) `void nop_signal_handler(int sig)`
  - `signal_is_blocked` (function, line 230) `int signal_is_blocked(int sig)`
  - `autoreaping_enabled` (function, line 241) `int autoreaping_enabled(void)`
  - `pop_pending_signal_internal` (function, line 250) `int pop_pending_signal_internal(int sig, ...)`
  - `propagate_signal` (function, line 285) `void propagate_signal(int sig, siginfo_t *siginfo)`
  - `parse_signo` (function, line 317) `int parse_signo(const char *s, int *ret)`
  - `sigterm_process_group_handler` (function, line 333) `void sigterm_process_group_handler(int signal, siginfo_t *info, void *ucontext)`
  - `getpid` (function, line 290) `* * Note that we use getpid() instead of getpid_cached(). We might have forked with raw_clone() * earlier (see PID 1), and hence let's go to the raw syscall here. In particular as this is not * perfor`
- Depends on: `src/basic/errno-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`

## src/basic/signal-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `block_signals_reset` (function, line 38) `static inline void block_signals_reset(sigset_t **ss)`
  - `SIGNAL_VALID` (function, line 55) `static inline bool SIGNAL_VALID(int signo)`
  - `signal_to_string_with_check` (function, line 59) `static inline const char* signal_to_string_with_check(int n)`
  - `si_code_from_process` (function, line 81) `static inline bool si_code_from_process(int si_code)`
  - `reset_all_signal_handlers` (function, line 8) `int reset_all_signal_handlers(void);`
  - `reset_signal_mask` (function, line 9) `int reset_signal_mask(void);`
  - `sigaction_many_internal` (function, line 11) `int sigaction_many_internal(const struct sigaction *sa, ...);`
  - `sigprocmask_many_internal` (function, line 31) `int sigprocmask_many_internal(int how, sigset_t *ret_old_mask, ...);`
  - `nop_signal_handler` (function, line 36) `void nop_signal_handler(int sig);`
  - `signal_is_blocked` (function, line 66) `int signal_is_blocked(int sig);`
  - `autoreaping_enabled` (function, line 68) `int autoreaping_enabled(void);`
  - `pop_pending_signal_internal` (function, line 70) `int pop_pending_signal_internal(int sig, ...);`
  - `propagate_signal` (function, line 73) `void propagate_signal(int sig, siginfo_t *siginfo);`
  - `parse_signo` (function, line 79) `int parse_signo(const char *s, int *ret);`
  - `sigterm_process_group_handler` (function, line 103) `void sigterm_process_group_handler(int signal, siginfo_t *info, void *ucontext);`
  - `sigaction_ignore` (variable, line 75) `extern const struct sigaction sigaction_ignore;`
  - `sigaction_default` (variable, line 76) `extern const struct sigaction sigaction_default;`
  - `sigaction_nop_nocldstop` (variable, line 77) `extern const struct sigaction sigaction_nop_nocldstop;`
  - `ignore_signals` (macro, line 13) `#define ignore_signals(...)`
  - `default_signals` (macro, line 19) `#define default_signals(...)`
  - `sigaction_many` (macro, line 25) `#define sigaction_many(sa, ...)`
  - `sigset_add_many` (macro, line 29) `#define sigset_add_many(...)`
  - `sigprocmask_many` (macro, line 32) `#define sigprocmask_many(...)`
  - `BLOCK_SIGNALS` (macro, line 47) `#define BLOCK_SIGNALS(...)`
  - `SIGNO_INVALID` (macro, line 53) `#define SIGNO_INVALID`
  - `pop_pending_signal` (macro, line 71) `#define pop_pending_signal(...)`
- Depends on: `src/basic/basic-forward.h`, `src/include/override/signal.h`
- Imported by: `src/analyze/analyze-unit-gdb.c`, `src/basic/log.c`, `src/basic/process-util.c`, `src/basic/sigbus.c`, `src/basic/signal-util.c`, `src/basic/terminal-util.c`, `src/core/crash-handler.c`, `src/core/dbus-kill.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/exec-invoke.c`, `src/core/kill.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/service.c`, `src/core/unit.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-kernel-helper.c`, `src/coredump/coredumpctl.c`, `src/home/homed-home.c`, `src/import/export.c`, `src/import/import-fs.c`, `src/import/import.c`, `src/import/importd.c`, `src/import/pull-oci.c`, `src/import/pull.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal/bsod.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-json/sd-json.c`, `src/login/inhibit.c`, `src/login/logind-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-user-dbus.c`, `src/login/logind.c`, `src/machine/machine-dbus.c`, `src/machine/machine.c`, `src/machine/machined.c`, `src/mountfsd/mountfsd-manager.c`, `src/notify/notify.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nss-myhostname/nss-myhostname.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/nss-systemd.c`, `src/oom/oomd-util.c`, `src/portable/portabled.c`, `src/remount-fs/remount-fs.c`, `src/run/run.c`, `src/shared/ask-password-api.c`, `src/shared/async.c`, `src/shared/bus-unit-util.c`, `src/shared/common-signal.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/fork-notify.c`, `src/shared/format-table.c`, `src/shared/nss-util.h`, `src/shared/pager.c`, `src/shared/parse-argument.c`, `src/shared/snapshot-util.c`, `src/shared/tests.h`, `src/shutdown/shutdown.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-switch-root.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdated.c`, `src/test/test-async.c`, `src/test/test-execute.c`, `src/test/test-mempress.c`, `src/test/test-process-util.c`, `src/test/test-signal-util.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/udev-config.c`, `src/udev/udev-error.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-lock.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn.c`

## src/basic/siphash24.c
- Layer: utility
- Doc: SPDX-License-Identifier: CC0-1.0
- Language: c
- Symbols:
  - `rotate_left` (function, line 28) `static uint64_t rotate_left(uint64_t x, uint8_t b)`
  - `sipround` (function, line 34) `static void sipround(struct siphash *state)`
  - `siphash24_init` (function, line 53) `void siphash24_init(struct siphash *state, const uint8_t k[static 16])`
  - `siphash24_compress` (function, line 73) `void siphash24_compress(const void *_in, size_t inlen, struct siphash *state)`
  - `siphash24_compress_string` (function, line 155) `void siphash24_compress_string(const char *in, struct siphash *state)`
  - `siphash24_finalize` (function, line 159) `uint64_t siphash24_finalize(struct siphash *state)`
  - `siphash24` (function, line 195) `uint64_t siphash24(const void *in, size_t inlen, const uint8_t k[static 16])`
  - `siphash24_string` (function, line 207) `uint64_t siphash24_string(const char *s, const uint8_t k[static 16])`
- Depends on: `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/unaligned.h`, `src/include/musl/stdio.h`

## src/basic/siphash24.h
- Layer: utility
- Doc: SPDX-License-Identifier: CC0-1.0
- Language: h
- Symbols:
  - `siphash` (struct, line 7)
  - `siphash24_compress` (function, line 20) `siphash24_compress(&(in), sizeof(typeof(in)), (state))

static inline void siphash24_compress_boo...`
  - `siphash24_compress_usec_t` (function, line 26) `static inline void siphash24_compress_usec_t(usec_t in, struct siphash *state)`
  - `siphash24_compress_safe` (function, line 31) `static inline void siphash24_compress_safe(const void *in, size_t inlen, struct siphash *state)`
  - `siphash24_init` (function, line 16) `void siphash24_init(struct siphash *state, const uint8_t k[static 16]);`
  - `siphash24_compress_string` (function, line 38) `void siphash24_compress_string(const char *in, struct siphash *state);`
  - `siphash24_finalize` (function, line 40) `uint64_t siphash24_finalize(struct siphash *state);`
  - `siphash24` (function, line 42) `uint64_t siphash24(const void *in, size_t inlen, const uint8_t k[static 16]);`
  - `siphash24_string` (function, line 44) `uint64_t siphash24_string(const char *s, const uint8_t k[static 16]);`
  - `siphash24_compress_byte` (macro, line 18) `#define siphash24_compress_byte(byte, state)`
  - `siphash24_compress_typesafe` (macro, line 19) `#define siphash24_compress_typesafe(in, state)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/ether-addr-util.c`, `src/basic/hash-funcs.c`, `src/basic/hashmap.c`, `src/basic/in-addr-util.c`, `src/basic/pidref.c`, `src/basic/siphash24.c`, `src/basic/stat-util.c`, `src/basic/unit-name.c`, `src/core/bpf-foreign.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/socket.c`, `src/core/timer.c`, `src/core/unit.c`, `src/home/homed-manager.c`, `src/import/pull-common.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd-network/test-dhcp-server.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/vlan.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-queue.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/test-dns-packet.c`, `src/shared/conf-parser.c`, `src/shared/dissect-image.c`, `src/shared/dns-answer.c`, `src/shared/dns-domain.c`, `src/shared/dns-packet.c`, `src/shared/dns-rr.c`, `src/shared/hostname-setup.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/netif-sriov.c`, `src/shared/netif-util.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/sleep/battery-capacity.c`, `src/storagetm/storagetm.c`, `src/test/test-prioq.c`, `src/test/test-siphash24.c`, `src/udev/udev-node.c`, `src/vmspawn/vmspawn-util.c`

## src/basic/socket-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_address_verify` (function, line 54) `int socket_address_verify(const SocketAddress *a, bool strict)`
  - `socket_address_print` (function, line 144) `int socket_address_print(const SocketAddress *a, char **ret)`
  - `socket_address_can_accept` (function, line 174) `bool socket_address_can_accept(const SocketAddress *a)`
  - `socket_address_equal` (function, line 181) `bool socket_address_equal(const SocketAddress *a, const SocketAddress *b)`
  - `socket_address_get_path` (function, line 263) `const char* socket_address_get_path(const SocketAddress *a)`
  - `socket_ipv6_is_supported` (function, line 279) `bool socket_ipv6_is_supported(void)`
  - `socket_ipv6_is_enabled` (function, line 299) `bool socket_ipv6_is_enabled(void)`
  - `socket_address_matches_fd` (function, line 324) `bool socket_address_matches_fd(const SocketAddress *a, int fd)`
  - `sockaddr_port` (function, line 357) `int sockaddr_port(const struct sockaddr *_sa, unsigned *ret_port)`
  - `sockaddr_in_addr` (function, line 383) `const union in_addr_union *sockaddr_in_addr(const struct sockaddr *_sa)`
  - `sockaddr_set_in_addr` (function, line 402) `int sockaddr_set_in_addr(
                union sockaddr_union *u,
                int family,
  ...`
  - `sockaddr_pretty` (function, line 437) `int sockaddr_pretty(
                const struct sockaddr *_sa,
                socklen_t salen,...`
  - `getpeername_pretty` (function, line 575) `int getpeername_pretty(int fd, bool include_port, char **ret)`
  - `getsockname_pretty` (function, line 608) `int getsockname_pretty(int fd, char **ret)`
  - `socknameinfo_pretty` (function, line 626) `int socknameinfo_pretty(const struct sockaddr *sa, socklen_t salen, char **ret)`
  - `sockaddr_equal` (function, line 672) `bool sockaddr_equal(const union sockaddr_union *a, const union sockaddr_union *b)`
  - `fd_set_sndbuf` (function, line 691) `int fd_set_sndbuf(int fd, size_t n, bool increase)`
  - `fd_set_rcvbuf` (function, line 722) `int fd_set_rcvbuf(int fd, size_t n, bool increase)`
  - `ifname_valid_char` (function, line 762) `bool ifname_valid_char(char a)`
  - `ifname_valid_full` (function, line 778) `bool ifname_valid_full(const char *p, IfnameValidFlags flags)`
  - `address_label_valid` (function, line 825) `bool address_label_valid(const char *p)`
  - `getpeercred` (function, line 845) `int getpeercred(int fd, struct ucred *ucred)`
  - `getpeersec` (function, line 869) `int getpeersec(int fd, char **ret)`
  - `getpeergroups` (function, line 900) `int getpeergroups(int fd, gid_t **ret)`
  - `getpeerpidfd` (function, line 936) `int getpeerpidfd(int fd)`
  - `getpeerpidref` (function, line 951) `int getpeerpidref(int fd, PidRef *ret)`
  - `send_one_fd_iov_sa` (function, line 973) `ssize_t send_one_fd_iov_sa(
                int transport_fd,
                int fd,
           ...`
  - `send_one_fd_sa` (function, line 1017) `int send_one_fd_sa(
                int transport_fd,
                int fd,
                con...`
  - `receive_one_fd_iov` (function, line 1028) `ssize_t receive_one_fd_iov(
                int transport_fd,
                struct iovec *iov, ...`
  - `receive_one_fd` (function, line 1076) `int receive_one_fd(int transport_fd, int flags)`
  - `next_datagram_size_fd` (function, line 1090) `ssize_t next_datagram_size_fd(int fd)`
  - `flush_accept` (function, line 1128) `int flush_accept(int fd)`
  - `flush_mqueue` (function, line 1175) `ssize_t flush_mqueue(int fd)`
  - `cmsg_find` (function, line 1221) `struct cmsghdr* cmsg_find(struct msghdr *mh, int level, int type, socklen_t length)`
  - `cmsg_find_and_copy_data` (function, line 1235) `void* cmsg_find_and_copy_data(struct msghdr *mh, int level, int type, void *buf, size_t buf_len)`
  - `sockaddr_ll_len` (function, line 1253) `size_t sockaddr_ll_len(const struct sockaddr_ll *sa)`
  - `sockaddr_un_len` (function, line 1270) `size_t sockaddr_un_len(const struct sockaddr_un *sa)`
  - `sockaddr_len` (function, line 1281) `size_t sockaddr_len(const union sockaddr_union *sa)`
  - `socket_ioctl_fd` (function, line 1300) `int socket_ioctl_fd(void)`
  - `sockaddr_un_unlink` (function, line 1317) `int sockaddr_un_unlink(const struct sockaddr_un *sa)`
  - `sockaddr_un_set_path` (function, line 1341) `int sockaddr_un_set_path(struct sockaddr_un *ret, const char *path)`
  - `getsockopt_int` (function, line 1386) `int getsockopt_int(int fd, int level, int optname, int *ret)`
  - `socket_bind_to_ifname` (function, line 1402) `int socket_bind_to_ifname(int fd, const char *ifname)`
  - `socket_bind_to_ifindex` (function, line 1410) `int socket_bind_to_ifindex(int fd, int ifindex)`
  - `socket_autobind` (function, line 1420) `int socket_autobind(int fd, char **ret_name)`
  - `recvmsg_safe` (function, line 1450) `ssize_t recvmsg_safe(int sockfd, struct msghdr *msg, int flags)`
  - `socket_get_family` (function, line 1474) `int socket_get_family(int fd)`
  - `socket_set_recvpktinfo` (function, line 1487) `int socket_set_recvpktinfo(int fd, int af, bool b)`
  - `socket_set_unicast_if` (function, line 1514) `int socket_set_unicast_if(int fd, int af, int ifi)`
  - `socket_set_option` (function, line 1536) `int socket_set_option(int fd, int af, int opt_ipv4, int opt_ipv6, int val)`
  - `socket_get_mtu` (function, line 1556) `int socket_get_mtu(int fd, int af, size_t *ret)`
  - `connect_unix_path_simple` (function, line 1588) `static int connect_unix_path_simple(int fd, const char *path)`
  - `connect_unix_inode` (function, line 1605) `static int connect_unix_inode(int fd, int inode_fd)`
  - `connect_unix_path` (function, line 1612) `int connect_unix_path(int fd, int dir_fd, const char *path)`
  - `socket_address_parse_unix` (function, line 1644) `int socket_address_parse_unix(SocketAddress *ret_address, const char *s)`
  - `socket_address_equal_unix` (function, line 1666) `int socket_address_equal_unix(const char *a, const char *b)`
  - `vsock_parse_port` (function, line 1684) `int vsock_parse_port(const char *s, unsigned *ret)`
  - `vsock_parse_cid` (function, line 1707) `int vsock_parse_cid(const char *s, unsigned *ret)`
  - `socket_address_parse_vsock` (function, line 1728) `int socket_address_parse_vsock(SocketAddress *ret_address, const char *s)`
  - `vsock_get_local_cid` (function, line 1782) `int vsock_get_local_cid(unsigned *ret)`
  - `netlink_socket_get_multicast_groups` (function, line 1806) `int netlink_socket_get_multicast_groups(int fd, size_t *ret_len, uint32_t **ret_groups)`
  - `socket_get_cookie` (function, line 1839) `int socket_get_cookie(int fd, uint64_t *ret)`
  - `cmsg_close_all` (function, line 1854) `void cmsg_close_all(struct msghdr *mh)`
  - `CMSG_FOREACH` (function, line 1858) `CMSG_FOREACH(cmsg, mh)`
  - `send_one_fd` (function, line 1052) `* combination with send_one_fd(). */ k = recvmsg_safe(transport_fd, &mh, MSG_CMSG_CLOEXEC | flags);`
  - `recvmsg` (function, line 1097) `* actually matches what we will read with recvmsg() next, as otherwise we might end up allocating a buffer of * the wrong size. */ l = recv(fd, NULL, 0, MSG_PEEK|MSG_TRUNC);`
  - `available` (function, line 1305) `* available (for example, because it is made unavailable via SECCOMP or such), we'll fall back to the more * generic AF_NETLINK. */ fd = socket(AF_INET, SOCK_DGRAM|SOCK_CLOEXEC, 0);`
  - `IDN_FLAGS` (macro, line 38) `#  define IDN_FLAGS`
  - `IDN_FLAGS` (macro, line 40) `#  define IDN_FLAGS`
  - `MAX_FLUSH_ITERATIONS` (macro, line 1126) `#define MAX_FLUSH_ITERATIONS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/format-ifname.h`, `src/basic/format-util.h`, `src/basic/in-addr-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/socket-util.h`, `src/basic/sparse-endian.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/override/net/if.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/include/uapi/linux/if.h`, `src/include/uapi/linux/if_arp.h`, `src/include/uapi/linux/ip.h`

## src/basic/socket-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SocketAddress` (struct, line 42)
  - `sockaddr_union` (union, line 17)
  - `sockaddr` (type_alias, line 41) `typedef struct SocketAddress { union sockaddr_union sockaddr;`
  - `socket_address_unlink` (function, line 62) `static inline int socket_address_unlink(const SocketAddress *a)`
  - `fd_inc_sndbuf` (function, line 94) `static inline int fd_inc_sndbuf(int fd, size_t n)`
  - `fd_increase_rxbuf` (function, line 98) `static inline int fd_increase_rxbuf(int fd, size_t n)`
  - `ifname_valid` (function, line 112) `static inline bool ifname_valid(const char *p)`
  - `CMSG_TYPED_DATA` (function, line 164) `CMSG_TYPED_DATA(cmsg_find(mh, level, type, CMSG_LEN(sizeof(ctype))), ctype)

/* Type-safe version...`
  - `setsockopt_int` (function, line 189) `static inline int setsockopt_int(int fd, int level, int optname, int value)`
  - `socket_set_recverr` (function, line 218) `static inline int socket_set_recverr(int fd, int af, bool b)`
  - `socket_set_recvttl` (function, line 221) `static inline int socket_set_recvttl(int fd, int af, bool b)`
  - `socket_set_ttl` (function, line 224) `static inline int socket_set_ttl(int fd, int af, int ttl)`
  - `socket_set_freebind` (function, line 227) `static inline int socket_set_freebind(int fd, int af, bool b)`
  - `socket_set_transparent` (function, line 230) `static inline int socket_set_transparent(int fd, int af, bool b)`
  - `socket_set_recvfragsize` (function, line 233) `static inline int socket_set_recvfragsize(int fd, int af, bool b)`
  - `VSOCK_CID_IS_REGULAR` (function, line 244) `static inline bool VSOCK_CID_IS_REGULAR(unsigned cid)`
  - `sockaddr_un_unlink` (function, line 60) `int sockaddr_un_unlink(const struct sockaddr_un *sa);`
  - `socket_address_print` (function, line 69) `int socket_address_print(const SocketAddress *a, char **ret);`
  - `socket_address_matches_fd` (function, line 70) `bool socket_address_matches_fd(const SocketAddress *a, int fd);`
  - `socket_address_get_path` (function, line 74) `const char* socket_address_get_path(const SocketAddress *a);`
  - `socket_ipv6_is_supported` (function, line 76) `bool socket_ipv6_is_supported(void);`
  - `socket_ipv6_is_enabled` (function, line 77) `bool socket_ipv6_is_enabled(void);`
  - `sockaddr_port` (function, line 79) `int sockaddr_port(const struct sockaddr *_sa, unsigned *port);`
  - `sockaddr_in_addr` (function, line 80) `const union in_addr_union *sockaddr_in_addr(const struct sockaddr *sa);`
  - `sockaddr_set_in_addr` (function, line 81) `int sockaddr_set_in_addr(union sockaddr_union *u, int family, const union in_addr_union *a, uint16_t port);`
  - `sockaddr_pretty` (function, line 83) `int sockaddr_pretty(const struct sockaddr *_sa, socklen_t salen, bool translate_ipv6, bool include_port, char **ret);`
  - `getpeername_pretty` (function, line 84) `int getpeername_pretty(int fd, bool include_port, char **ret);`
  - `getsockname_pretty` (function, line 85) `int getsockname_pretty(int fd, char **ret);`
  - `socknameinfo_pretty` (function, line 87) `int socknameinfo_pretty(const struct sockaddr *sa, socklen_t salen, char **_ret);`
  - `sockaddr_equal` (function, line 91) `bool sockaddr_equal(const union sockaddr_union *a, const union sockaddr_union *b);`
  - `fd_set_sndbuf` (function, line 93) `int fd_set_sndbuf(int fd, size_t n, bool increase);`
  - `fd_set_rcvbuf` (function, line 97) `int fd_set_rcvbuf(int fd, size_t n, bool increase);`
  - `getpeercred` (function, line 117) `int getpeercred(int fd, struct ucred *ucred);`
  - `getpeersec` (function, line 118) `int getpeersec(int fd, char **ret);`
  - `getpeergroups` (function, line 119) `int getpeergroups(int fd, gid_t **ret);`
  - `getpeerpidfd` (function, line 120) `int getpeerpidfd(int fd);`
  - `getpeerpidref` (function, line 121) `int getpeerpidref(int fd, PidRef *ret);`
  - `send_one_fd_iov_sa` (function, line 123) `ssize_t send_one_fd_iov_sa( int transport_fd, int fd, const struct iovec *iov, size_t iovlen, const struct sockaddr *sa, socklen_t len, int flags);`
  - `send_one_fd_sa` (function, line 129) `int send_one_fd_sa(int transport_fd, int fd, const struct sockaddr *sa, socklen_t len, int flags);`
  - `receive_one_fd_iov` (function, line 135) `ssize_t receive_one_fd_iov(int transport_fd, struct iovec *iov, size_t iovlen, int flags, int *ret_fd);`
  - `receive_one_fd` (function, line 136) `int receive_one_fd(int transport_fd, int flags);`
  - `next_datagram_size_fd` (function, line 138) `ssize_t next_datagram_size_fd(int fd);`
  - `flush_accept` (function, line 140) `int flush_accept(int fd);`
  - `flush_mqueue` (function, line 141) `ssize_t flush_mqueue(int fd);`
  - `cmsg_find` (function, line 159) `struct cmsghdr* cmsg_find(struct msghdr *mh, int level, int type, socklen_t length);`
  - `cmsg_find_and_copy_data` (function, line 160) `void* cmsg_find_and_copy_data(struct msghdr *mh, int level, int type, void *buf, size_t buf_len);`
  - `sockaddr_ll_len` (function, line 181) `size_t sockaddr_ll_len(const struct sockaddr_ll *sa);`
  - `sockaddr_un_len` (function, line 182) `size_t sockaddr_un_len(const struct sockaddr_un *sa);`
  - `sockaddr_len` (function, line 183) `size_t sockaddr_len(const union sockaddr_union *sa);`
  - `socket_ioctl_fd` (function, line 185) `int socket_ioctl_fd(void);`
  - `sockaddr_un_set_path` (function, line 187) `int sockaddr_un_set_path(struct sockaddr_un *ret, const char *path);`
  - `getsockopt_int` (function, line 196) `int getsockopt_int(int fd, int level, int optname, int *ret);`
  - `socket_bind_to_ifname` (function, line 198) `int socket_bind_to_ifname(int fd, const char *ifname);`
  - `socket_bind_to_ifindex` (function, line 199) `int socket_bind_to_ifindex(int fd, int ifindex);`
  - `socket_autobind` (function, line 201) `int socket_autobind(int fd, char **ret_name);`
  - `__convert_scm_timestamps` (function, line 204) `* See __convert_scm_timestamps() in glibc source code. Hence, we need additional buffer space for them * to prevent truncating control msg (recvmsg() MSG_CTRUNC). */ #define CMSG_SPACE_TIMEVAL \ (CMSG`
  - `socket_get_family` (function, line 213) `int socket_get_family(int fd);`
  - `socket_set_recvpktinfo` (function, line 214) `int socket_set_recvpktinfo(int fd, int af, bool b);`
  - `socket_set_unicast_if` (function, line 215) `int socket_set_unicast_if(int fd, int af, int ifi);`
  - `socket_set_option` (function, line 217) `int socket_set_option(int fd, int af, int opt_ipv4, int opt_ipv6, int val);`
  - `socket_get_mtu` (function, line 237) `int socket_get_mtu(int fd, int af, size_t *ret);`
  - `connect_unix_path` (function, line 242) `int connect_unix_path(int fd, int dir_fd, const char *path);`
  - `vsock_parse_port` (function, line 249) `int vsock_parse_port(const char *s, unsigned *ret);`
  - `vsock_parse_cid` (function, line 250) `int vsock_parse_cid(const char *s, unsigned *ret);`
  - `socket_address_parse_unix` (function, line 255) `int socket_address_parse_unix(SocketAddress *ret_address, const char *s);`
  - `socket_address_parse_vsock` (function, line 256) `int socket_address_parse_vsock(SocketAddress *ret_address, const char *s);`
  - `socket_address_equal_unix` (function, line 257) `int socket_address_equal_unix(const char *a, const char *b);`
  - `vsock_get_local_cid` (function, line 266) `int vsock_get_local_cid(unsigned *ret);`
  - `netlink_socket_get_multicast_groups` (function, line 268) `int netlink_socket_get_multicast_groups(int fd, size_t *ret_len, uint32_t **ret_groups);`
  - `socket_get_cookie` (function, line 270) `int socket_get_cookie(int fd, uint64_t *ret);`
  - `cmsg_close_all` (function, line 272) `void cmsg_close_all(struct msghdr *mh);`
  - `SUN_PATH_LEN` (macro, line 40) `#define SUN_PATH_LEN`
  - `socket_address_family` (macro, line 56) `#define socket_address_family(a)`
  - `send_one_fd_iov` (macro, line 133) `#define send_one_fd_iov(transport_fd, fd, iov, iovlen, flags)`
  - `send_one_fd` (macro, line 134) `#define send_one_fd(transport_fd, fd, flags)`
  - `CMSG_FOREACH` (macro, line 143) `#define CMSG_FOREACH(cmsg, mh)`
  - `CMSG_TYPED_DATA` (macro, line 152) `#define CMSG_TYPED_DATA(cmsg, type)`
  - `CMSG_FIND_DATA` (macro, line 163) `#define CMSG_FIND_DATA(mh, level, type, ctype)`
  - `CMSG_FIND_AND_COPY_DATA` (macro, line 167) `#define CMSG_FIND_AND_COPY_DATA(mh, level, type, ctype)`
  - `CMSG_BUFFER_TYPE` (macro, line 173) `#define CMSG_BUFFER_TYPE(size)`
  - `CMSG_SPACE_TIMEVAL` (macro, line 206) `#define CMSG_SPACE_TIMEVAL`
  - `CMSG_SPACE_TIMESPEC` (macro, line 208) `#define CMSG_SPACE_TIMESPEC`
  - `UCRED_INVALID` (macro, line 240) `#define UCRED_INVALID`
  - `SOMAXCONN_DELUXE` (macro, line 264) `#define SOMAXCONN_DELUXE`
- Depends on: `src/basic/basic-forward.h`, `src/basic/memory-util.h`, `src/basic/missing-network.h`, `src/include/override/netinet/in.h`, `src/include/override/sys/socket.h`, `src/include/uapi/linux/if_ether.h`, `src/include/uapi/linux/if_infiniband.h`, `src/include/uapi/linux/if_packet.h`, `src/include/uapi/linux/netlink.h`, `src/include/uapi/linux/vm_sockets.h`
- Imported by: `src/basic/fileio.c`, `src/basic/log.c`, `src/basic/process-util.c`, `src/basic/socket-util.c`, `src/basic/sysctl-util.c`, `src/basic/terminal-util.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-socket.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/socket.h`, `src/coredump/coredump-receive.c`, `src/coredump/coredump-send.c`, `src/coredump/coredump-submit.c`, `src/fsck/fsck.c`, `src/hostname/hostnamed.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote.c`, `src/journal/journald-config.h`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/test-journald-config.c`, `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/dhcp6-network.c`, `src/libsystemd-network/icmp6-packet.c`, `src/libsystemd-network/icmp6-util.c`, `src/libsystemd-network/lldp-network.c`, `src/libsystemd-network/network-common.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ndisc-ra.c`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-socket.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-resolve/sd-resolve.c`, `src/libsystemd/sd-resolve/test-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/pam_systemd.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-dbus.c`, `src/machine/machined.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/wireguard.h`, `src/network/networkctl-config-file.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-link.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sysctl.c`, `src/network/wait-online/wait-online.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nss-myhostname/nss-myhostname.c`, `src/portable/portable.c`, `src/reply-password/reply-password.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-synthesize.c`, `src/resolve/resolved-manager.c`, `src/resolve/test-resolved-dummy-server.c`, `src/shared/ask-password-api.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/conf-parser.c`, `src/shared/dns-question.c`, `src/shared/ethtool-util.c`, `src/shared/firewall-util.c`, `src/shared/libaudit-util.c`, `src/shared/local-addresses.c`, `src/shared/mount-util.c`, `src/shared/net-condition.c`, `src/shared/notify-recv.c`, `src/shared/plymouth-util.c`, `src/shared/socket-label.c`, `src/shared/socket-netlink.c`, `src/shared/varlink-serialize.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-proxy.c`, `src/ssh-generator/ssh-util.c`, `src/storagetm/storagetm.c`, `src/test/test-fileio.c`, `src/test/test-firewall-util.c`, `src/test/test-mempress.c`, `src/test/test-mount-util.c`, `src/test/test-nss-hosts.c`, `src/test/test-socket-netlink.c`, `src/test/test-socket-util.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-server.h`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/net/link-config.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-rules.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn.c`

## src/basic/sort-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `xbsearch_r` (function, line 9) `void *xbsearch_r(const void *key, const void *base, size_t nmemb, size_t size,
                 c...`
  - `bsearch_safe_internal` (function, line 33) `void* bsearch_safe_internal(const void *key, const void *base, size_t nmemb, size_t size, compari...`
  - `qsort_safe` (function, line 46) `void qsort_safe(void *base, size_t nmemb, size_t size, comparison_fn_t compar)`
  - `qsort_r_safe` (function, line 59) `void qsort_r_safe(void *base, size_t nmemb, size_t size, comparison_userdata_fn_t compar, void *u...`
  - `cmp_int` (function, line 67) `int cmp_int(const int *a, const int *b)`
  - `cmp_uint16` (function, line 71) `int cmp_uint16(const uint16_t *a, const uint16_t *b)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/sort-util.h`, `src/include/musl/stdlib.h`

## src/basic/sort-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `xbsearch_r` (function, line 6) `void *xbsearch_r(const void *key, const void *base, size_t nmemb, size_t size, comparison_userdata_fn_t compar, void *arg);`
  - `bsearch_safe_internal` (function, line 16) `void* bsearch_safe_internal(const void *key, const void *base, size_t nmemb, size_t size, comparison_fn_t compar);`
  - `qsort_safe` (function, line 27) `void qsort_safe(void *base, size_t nmemb, size_t size, comparison_fn_t compar);`
  - `qsort_r_safe` (function, line 37) `void qsort_r_safe(void *base, size_t nmemb, size_t size, comparison_userdata_fn_t compar, void *userdata);`
  - `cmp_int` (function, line 45) `int cmp_int(const int *a, const int *b);`
  - `cmp_uint16` (function, line 46) `int cmp_uint16(const uint16_t *a, const uint16_t *b);`
  - `typesafe_bsearch_r` (macro, line 9) `#define typesafe_bsearch_r(k, b, n, func, userdata)`
  - `bsearch_safe` (macro, line 17) `#define bsearch_safe(key, base, nmemb, size, compar)`
  - `typesafe_bsearch` (macro, line 20) `#define typesafe_bsearch(k, b, n, func)`
  - `typesafe_qsort` (macro, line 31) `#define typesafe_qsort(p, n, func)`
  - `typesafe_qsort_r` (macro, line 39) `#define typesafe_qsort_r(p, n, func, userdata)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-plot.c`, `src/basic/fd-util.c`, `src/basic/hashmap.c`, `src/basic/recurse-dir.c`, `src/basic/sort-util.c`, `src/basic/strbuf.c`, `src/basic/strv.c`, `src/basic/uid-range.c`, `src/cgtop/cgtop.c`, `src/core/execute.c`, `src/core/job.c`, `src/core/namespace.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/home/homed-manager.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-status-system.c`, `src/nspawn/nspawn-mount.c`, `src/oom/oomd-util.c`, `src/path/path-tool.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/pstore/pstore.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-mdns.c`, `src/shared/bootspec.c`, `src/shared/bus-unit-procs.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-show.c`, `src/shared/efi-api.c`, `src/shared/format-table.c`, `src/shared/hwdb-util.c`, `src/shared/image-policy.c`, `src/shared/local-addresses.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/pe-binary.c`, `src/shared/tpm2-event-log.c`, `src/shared/tpm2-util.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate.c`, `src/test/test-prioq.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`

## src/basic/sparse-endian.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: MIT
- Language: h
- Symbols:
  - `le16_t` (type_alias, line 37) `typedef uint16_t __sd_bitwise le16_t;`
  - `be16_t` (type_alias, line 39) `typedef uint16_t __sd_bitwise be16_t;`
  - `le32_t` (type_alias, line 40) `typedef uint32_t __sd_bitwise le32_t;`
  - `be32_t` (type_alias, line 41) `typedef uint32_t __sd_bitwise be32_t;`
  - `le64_t` (type_alias, line 42) `typedef uint64_t __sd_bitwise le64_t;`
  - `be64_t` (type_alias, line 43) `typedef uint64_t __sd_bitwise be64_t;`
  - `htole16` (function, line 74) `static inline le16_t htole16(uint16_t value)`
  - `htole32` (function, line 75) `static inline le32_t htole32(uint32_t value)`
  - `htole64` (function, line 76) `static inline le64_t htole64(uint64_t value)`
  - `htobe16` (function, line 78) `static inline be16_t htobe16(uint16_t value)`
  - `htobe32` (function, line 79) `static inline be32_t htobe32(uint32_t value)`
  - `htobe64` (function, line 80) `static inline be64_t htobe64(uint64_t value)`
  - `le16toh` (function, line 82) `static inline uint16_t le16toh(le16_t value)`
  - `le32toh` (function, line 83) `static inline uint32_t le32toh(le32_t value)`
  - `le64toh` (function, line 84) `static inline uint64_t le64toh(le64_t value)`
  - `be16toh` (function, line 86) `static inline uint16_t be16toh(be16_t value)`
  - `be32toh` (function, line 87) `static inline uint32_t be32toh(be32_t value)`
  - `be64toh` (function, line 88) `static inline uint64_t be64toh(be64_t value)`
  - `__sd_bitwise` (macro, line 31) `#define __sd_bitwise`
  - `__sd_force` (macro, line 32) `#define __sd_force`
  - `__sd_bitwise` (macro, line 34) `#define __sd_bitwise`
  - `__sd_force` (macro, line 35) `#define __sd_force`
  - `bswap_16_on_le` (macro, line 59) `#define bswap_16_on_le(x)`
  - `bswap_32_on_le` (macro, line 60) `#define bswap_32_on_le(x)`
  - `bswap_64_on_le` (macro, line 61) `#define bswap_64_on_le(x)`
  - `bswap_16_on_be` (macro, line 62) `#define bswap_16_on_be(x)`
  - `bswap_32_on_be` (macro, line 63) `#define bswap_32_on_be(x)`
  - `bswap_64_on_be` (macro, line 64) `#define bswap_64_on_be(x)`
  - `bswap_16_on_le` (macro, line 66) `#define bswap_16_on_le(x)`
  - `bswap_32_on_le` (macro, line 67) `#define bswap_32_on_le(x)`
  - `bswap_64_on_le` (macro, line 68) `#define bswap_64_on_le(x)`
  - `bswap_16_on_be` (macro, line 69) `#define bswap_16_on_be(x)`
  - `bswap_32_on_be` (macro, line 70) `#define bswap_32_on_be(x)`
  - `bswap_64_on_be` (macro, line 71) `#define bswap_64_on_be(x)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/socket-util.c`, `src/basic/unit-name.c`, `src/basic/xattr-util.c`, `src/core/unit.c`, `src/import/qcow2-util.c`, `src/journal/journald-socket.c`, `src/journal/test-journald-config.c`, `src/libsystemd-network/dhcp-client-id-internal.h`, `src/libsystemd-network/dhcp-duid-internal.h`, `src/libsystemd-network/dhcp-network.h`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd-network/dhcp-server-internal.h`, `src/libsystemd-network/dhcp6-internal.h`, `src/libsystemd-network/dhcp6-option.h`, `src/libsystemd-network/dhcp6-protocol.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd-network/sd-ipv4ll.c`, `src/libsystemd/sd-hwdb/hwdb-internal.h`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-def.h`, `src/libsystemd/sd-journal/journal-file.h`, `src/network/netdev/macsec.h`, `src/resolve/resolved-dns-stream.h`, `src/resolve/test-resolved-stream.c`, `src/shared/btrfs-util.c`, `src/shared/creds-util.c`, `src/shared/dns-packet.h`, `src/shared/gpt.h`, `src/shared/logs-show.c`, `src/shared/netif-util.c`, `src/shared/pe-binary.h`, `src/shared/tpm2-util.c`, `src/timedate/timedatectl.c`, `src/timesync/timesyncd-ntp-message.h`

## src/basic/special.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SPECIAL_DEFAULT_TARGET` (macro, line 4) `#define SPECIAL_DEFAULT_TARGET`
  - `SPECIAL_INITRD_TARGET` (macro, line 5) `#define SPECIAL_INITRD_TARGET`
  - `SPECIAL_UMOUNT_TARGET` (macro, line 8) `#define SPECIAL_UMOUNT_TARGET`
  - `SPECIAL_SHUTDOWN_TARGET` (macro, line 13) `#define SPECIAL_SHUTDOWN_TARGET`
  - `SPECIAL_HALT_TARGET` (macro, line 14) `#define SPECIAL_HALT_TARGET`
  - `SPECIAL_POWEROFF_TARGET` (macro, line 15) `#define SPECIAL_POWEROFF_TARGET`
  - `SPECIAL_REBOOT_TARGET` (macro, line 16) `#define SPECIAL_REBOOT_TARGET`
  - `SPECIAL_SOFT_REBOOT_TARGET` (macro, line 17) `#define SPECIAL_SOFT_REBOOT_TARGET`
  - `SPECIAL_KEXEC_TARGET` (macro, line 18) `#define SPECIAL_KEXEC_TARGET`
  - `SPECIAL_EXIT_TARGET` (macro, line 19) `#define SPECIAL_EXIT_TARGET`
  - `SPECIAL_SUSPEND_TARGET` (macro, line 20) `#define SPECIAL_SUSPEND_TARGET`
  - `SPECIAL_HIBERNATE_TARGET` (macro, line 21) `#define SPECIAL_HIBERNATE_TARGET`
  - `SPECIAL_HYBRID_SLEEP_TARGET` (macro, line 22) `#define SPECIAL_HYBRID_SLEEP_TARGET`
  - `SPECIAL_SUSPEND_THEN_HIBERNATE_TARGET` (macro, line 23) `#define SPECIAL_SUSPEND_THEN_HIBERNATE_TARGET`
  - `SPECIAL_FACTORY_RESET_TARGET` (macro, line 24) `#define SPECIAL_FACTORY_RESET_TARGET`
  - `SPECIAL_RESCUE_TARGET` (macro, line 27) `#define SPECIAL_RESCUE_TARGET`
  - `SPECIAL_EMERGENCY_TARGET` (macro, line 28) `#define SPECIAL_EMERGENCY_TARGET`
  - `SPECIAL_MULTI_USER_TARGET` (macro, line 29) `#define SPECIAL_MULTI_USER_TARGET`
  - `SPECIAL_GRAPHICAL_TARGET` (macro, line 30) `#define SPECIAL_GRAPHICAL_TARGET`
  - `SPECIAL_SYSINIT_TARGET` (macro, line 33) `#define SPECIAL_SYSINIT_TARGET`
  - `SPECIAL_SOCKETS_TARGET` (macro, line 34) `#define SPECIAL_SOCKETS_TARGET`
  - `SPECIAL_TIMERS_TARGET` (macro, line 35) `#define SPECIAL_TIMERS_TARGET`
  - `SPECIAL_PATHS_TARGET` (macro, line 36) `#define SPECIAL_PATHS_TARGET`
  - `SPECIAL_LOCAL_FS_TARGET` (macro, line 37) `#define SPECIAL_LOCAL_FS_TARGET`
  - `SPECIAL_LOCAL_FS_PRE_TARGET` (macro, line 38) `#define SPECIAL_LOCAL_FS_PRE_TARGET`
  - `SPECIAL_INITRD_FS_TARGET` (macro, line 39) `#define SPECIAL_INITRD_FS_TARGET`
  - `SPECIAL_INITRD_ROOT_DEVICE_TARGET` (macro, line 40) `#define SPECIAL_INITRD_ROOT_DEVICE_TARGET`
  - `SPECIAL_INITRD_ROOT_FS_TARGET` (macro, line 41) `#define SPECIAL_INITRD_ROOT_FS_TARGET`
  - `SPECIAL_INITRD_USR_FS_TARGET` (macro, line 42) `#define SPECIAL_INITRD_USR_FS_TARGET`
  - `SPECIAL_REMOTE_FS_TARGET` (macro, line 43) `#define SPECIAL_REMOTE_FS_TARGET`
  - `SPECIAL_REMOTE_FS_PRE_TARGET` (macro, line 44) `#define SPECIAL_REMOTE_FS_PRE_TARGET`
  - `SPECIAL_SWAP_TARGET` (macro, line 45) `#define SPECIAL_SWAP_TARGET`
  - `SPECIAL_NETWORK_ONLINE_TARGET` (macro, line 46) `#define SPECIAL_NETWORK_ONLINE_TARGET`
  - `SPECIAL_TIME_SYNC_TARGET` (macro, line 47) `#define SPECIAL_TIME_SYNC_TARGET`
  - `SPECIAL_TIME_SET_TARGET` (macro, line 48) `#define SPECIAL_TIME_SET_TARGET`
  - `SPECIAL_BASIC_TARGET` (macro, line 49) `#define SPECIAL_BASIC_TARGET`
  - `SPECIAL_TPM2_TARGET` (macro, line 50) `#define SPECIAL_TPM2_TARGET`
  - `SPECIAL_NETWORK_TARGET` (macro, line 53) `#define SPECIAL_NETWORK_TARGET`
  - `SPECIAL_NSS_LOOKUP_TARGET` (macro, line 54) `#define SPECIAL_NSS_LOOKUP_TARGET`
  - `SPECIAL_RPCBIND_TARGET` (macro, line 55) `#define SPECIAL_RPCBIND_TARGET`
  - `SPECIAL_FSCK_SERVICE` (macro, line 84) `#define SPECIAL_FSCK_SERVICE`
  - `SPECIAL_FSCK_ROOT_SERVICE` (macro, line 85) `#define SPECIAL_FSCK_ROOT_SERVICE`
  - `SPECIAL_FSCK_USR_SERVICE` (macro, line 86) `#define SPECIAL_FSCK_USR_SERVICE`
  - `SPECIAL_QUOTACHECK_SERVICE` (macro, line 87) `#define SPECIAL_QUOTACHECK_SERVICE`
  - `SPECIAL_QUOTACHECK_ROOT_SERVICE` (macro, line 88) `#define SPECIAL_QUOTACHECK_ROOT_SERVICE`
  - `SPECIAL_QUOTAON_SERVICE` (macro, line 89) `#define SPECIAL_QUOTAON_SERVICE`
  - `SPECIAL_QUOTAON_ROOT_SERVICE` (macro, line 90) `#define SPECIAL_QUOTAON_ROOT_SERVICE`
  - `SPECIAL_REMOUNT_FS_SERVICE` (macro, line 91) `#define SPECIAL_REMOUNT_FS_SERVICE`
  - `SPECIAL_VOLATILE_ROOT_SERVICE` (macro, line 92) `#define SPECIAL_VOLATILE_ROOT_SERVICE`
  - `SPECIAL_UDEVD_SERVICE` (macro, line 93) `#define SPECIAL_UDEVD_SERVICE`
  - `SPECIAL_GROWFS_SERVICE` (macro, line 94) `#define SPECIAL_GROWFS_SERVICE`
  - `SPECIAL_GROWFS_ROOT_SERVICE` (macro, line 95) `#define SPECIAL_GROWFS_ROOT_SERVICE`
  - `SPECIAL_PCRFS_SERVICE` (macro, line 96) `#define SPECIAL_PCRFS_SERVICE`
  - `SPECIAL_PCRFS_ROOT_SERVICE` (macro, line 97) `#define SPECIAL_PCRFS_ROOT_SERVICE`
  - `SPECIAL_VALIDATEFS_SERVICE` (macro, line 98) `#define SPECIAL_VALIDATEFS_SERVICE`
  - `SPECIAL_HIBERNATE_RESUME_SERVICE` (macro, line 99) `#define SPECIAL_HIBERNATE_RESUME_SERVICE`
  - `SPECIAL_DBUS_SERVICE` (macro, line 102) `#define SPECIAL_DBUS_SERVICE`
  - `SPECIAL_DBUS_SOCKET` (macro, line 103) `#define SPECIAL_DBUS_SOCKET`
  - `SPECIAL_JOURNALD_SOCKET` (macro, line 104) `#define SPECIAL_JOURNALD_SOCKET`
  - `SPECIAL_JOURNALD_SERVICE` (macro, line 105) `#define SPECIAL_JOURNALD_SERVICE`
  - `SPECIAL_TMPFILES_SETUP_SERVICE` (macro, line 106) `#define SPECIAL_TMPFILES_SETUP_SERVICE`
  - `SPECIAL_KBREQUEST_TARGET` (macro, line 109) `#define SPECIAL_KBREQUEST_TARGET`
  - `SPECIAL_SIGPWR_TARGET` (macro, line 110) `#define SPECIAL_SIGPWR_TARGET`
  - `SPECIAL_CTRL_ALT_DEL_TARGET` (macro, line 111) `#define SPECIAL_CTRL_ALT_DEL_TARGET`
  - `SPECIAL_SYSTEM_SLICE` (macro, line 114) `#define SPECIAL_SYSTEM_SLICE`
  - `SPECIAL_USER_SLICE` (macro, line 115) `#define SPECIAL_USER_SLICE`
  - `SPECIAL_MACHINE_SLICE` (macro, line 116) `#define SPECIAL_MACHINE_SLICE`
  - `SPECIAL_ROOT_SLICE` (macro, line 117) `#define SPECIAL_ROOT_SLICE`
  - `SPECIAL_INIT_SCOPE` (macro, line 120) `#define SPECIAL_INIT_SCOPE`
  - `SPECIAL_ROOT_MOUNT` (macro, line 123) `#define SPECIAL_ROOT_MOUNT`
  - `SPECIAL_SESSION_SLICE` (macro, line 126) `#define SPECIAL_SESSION_SLICE`
  - `SPECIAL_APP_SLICE` (macro, line 127) `#define SPECIAL_APP_SLICE`
  - `SPECIAL_BACKGROUND_SLICE` (macro, line 128) `#define SPECIAL_BACKGROUND_SLICE`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-time-data.c`, `src/basic/cgroup-util.c`, `src/basic/unit-name.c`, `src/bless-boot/bless-boot-generator.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/emergency-action.c`, `src/core/job.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/target.c`, `src/core/timer.c`, `src/core/unit.c`, `src/coredump/coredump-context.c`, `src/debug-generator/debug-generator.c`, `src/factory-reset/factory-reset-generator.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/login/logind-action.c`, `src/login/logind-user.c`, `src/machine/machine.c`, `src/machine/machined.c`, `src/nspawn/nspawn-register.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/shared/condition.c`, `src/shared/generator.c`, `src/shared/install.c`, `src/shared/unit-file.c`, `src/sleep/sleep.c`, `src/ssh-generator/ssh-generator.c`, `src/sulogin-shell/sulogin-shell.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-unit.c`, `src/test/test-cgroup-util.c`, `src/test/test-engine.c`, `src/test/test-install-root.c`, `src/test/test-unit-file.c`, `src/test/test-unit-name.c`, `src/tpm2-setup/tpm2-generator.c`, `src/vmspawn/vmspawn-scope.c`

## src/basic/stat-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_stat_at` (function, line 25) `static int verify_stat_at(
                int fd,
                const char *path,
            ...`
  - `mode_verify_regular` (function, line 52) `static int mode_verify_regular(mode_t mode)`
  - `stat_verify_regular` (function, line 65) `int stat_verify_regular(const struct stat *st)`
  - `statx_verify_regular` (function, line 74) `int statx_verify_regular(const struct statx *stx)`
  - `verify_regular_at` (function, line 83) `int verify_regular_at(int fd, const char *path, bool follow)`
  - `fd_verify_regular` (function, line 87) `int fd_verify_regular(int fd)`
  - `mode_verify_directory` (function, line 94) `static int mode_verify_directory(mode_t mode)`
  - `stat_verify_directory` (function, line 104) `int stat_verify_directory(const struct stat *st)`
  - `statx_verify_directory` (function, line 110) `int statx_verify_directory(const struct statx *stx)`
  - `fd_verify_directory` (function, line 119) `int fd_verify_directory(int fd)`
  - `is_dir_at` (function, line 126) `int is_dir_at(int fd, const char *path, bool follow)`
  - `is_dir` (function, line 130) `int is_dir(const char *path, bool follow)`
  - `stat_verify_symlink` (function, line 135) `int stat_verify_symlink(const struct stat *st)`
  - `fd_verify_symlink` (function, line 147) `int fd_verify_symlink(int fd)`
  - `is_symlink` (function, line 151) `int is_symlink(const char *path)`
  - `mode_verify_socket` (function, line 156) `static mode_t mode_verify_socket(mode_t mode)`
  - `stat_verify_socket` (function, line 169) `int stat_verify_socket(const struct stat *st)`
  - `statx_verify_socket` (function, line 175) `int statx_verify_socket(const struct statx *stx)`
  - `is_socket` (function, line 181) `int is_socket(const char *path)`
  - `stat_verify_linked` (function, line 186) `int stat_verify_linked(const struct stat *st)`
  - `fd_verify_linked` (function, line 195) `int fd_verify_linked(int fd)`
  - `stat_verify_device_node` (function, line 203) `int stat_verify_device_node(const struct stat *st)`
  - `is_device_node` (function, line 218) `int is_device_node(const char *path)`
  - `dir_is_empty_at` (function, line 223) `int dir_is_empty_at(int dir_fd, const char *path, bool ignore_hidden_or_backup)`
  - `stat_may_be_dev_null` (function, line 260) `bool stat_may_be_dev_null(struct stat *st)`
  - `stat_is_empty` (function, line 269) `bool stat_is_empty(struct stat *st)`
  - `null_or_empty_path_with_root` (function, line 275) `int null_or_empty_path_with_root(const char *fn, const char *root)`
  - `BIT_FOREACH` (function, line 308) `BIT_FOREACH(i, v)`
  - `xstatx_full` (function, line 329) `int xstatx_full(int fd,
                const char *path,
                int statx_flags,
      ...`
  - `xfstatfs` (function, line 399) `static int xfstatfs(int fd, struct statfs *ret)`
  - `xstatfsat` (function, line 411) `int xstatfsat(int dir_fd, const char *path, struct statfs *ret)`
  - `fd_is_read_only_fs` (function, line 427) `int fd_is_read_only_fs(int fd)`
  - `path_is_read_only_fs` (function, line 446) `int path_is_read_only_fs(const char *path)`
  - `inode_same_at` (function, line 458) `int inode_same_at(int fda, const char *filea, int fdb, const char *fileb, int flags)`
  - `is_fs_type` (function, line 565) `bool is_fs_type(const struct statfs *s, statfs_f_type_t magic_value)`
  - `is_fs_type_at` (function, line 572) `int is_fs_type_at(int dir_fd, const char *path, statfs_f_type_t magic_value)`
  - `is_temporary_fs` (function, line 583) `bool is_temporary_fs(const struct statfs *s)`
  - `is_network_fs` (function, line 587) `bool is_network_fs(const struct statfs *s)`
  - `fd_is_temporary_fs` (function, line 591) `int fd_is_temporary_fs(int fd)`
  - `fd_is_network_fs` (function, line 602) `int fd_is_network_fs(int fd)`
  - `path_is_temporary_fs` (function, line 613) `int path_is_temporary_fs(const char *path)`
  - `path_is_network_fs` (function, line 622) `int path_is_network_fs(const char *path)`
  - `proc_mounted` (function, line 631) `int proc_mounted(void)`
  - `stat_inode_same` (function, line 645) `bool stat_inode_same(const struct stat *a, const struct stat *b)`
  - `stat_inode_unmodified` (function, line 656) `bool stat_inode_unmodified(const struct stat *a, const struct stat *b)`
  - `statx_inode_same` (function, line 674) `bool statx_inode_same(const struct statx *a, const struct statx *b)`
  - `statx_mount_same` (function, line 691) `int statx_mount_same(const struct statx *a, const struct statx *b)`
  - `statx_timestamp_load` (function, line 702) `usec_t statx_timestamp_load(const struct statx_timestamp *ts)`
  - `timespec_load` (function, line 703) `return timespec_load(&(const struct timespec)`
  - `statx_timestamp_load_nsec` (function, line 705) `nsec_t statx_timestamp_load_nsec(const struct statx_timestamp *ts)`
  - `timespec_load_nsec` (function, line 706) `return timespec_load_nsec(&(const struct timespec)`
  - `inode_hash_func` (function, line 709) `void inode_hash_func(const struct stat *q, struct siphash *state)`
  - `inode_compare_func` (function, line 718) `int inode_compare_func(const struct stat *a, const struct stat *b)`
  - `inode_unmodified_hash_func` (function, line 734) `void inode_unmodified_hash_func(const struct stat *q, struct siphash *state)`
  - `inode_unmodified_compare_func` (function, line 755) `int inode_unmodified_compare_func(const struct stat *a, const struct stat *b)`
  - `inode_type_to_string` (function, line 787) `const char* inode_type_to_string(mode_t m)`
  - `inode_type_from_string` (function, line 814) `mode_t inode_type_from_string(const char *s)`
  - `statx_mask_one_to_name` (function, line 295) `static const char* statx_mask_one_to_name(unsigned mask);`
  - `statx_attribute_to_name` (function, line 296) `static const char* statx_attribute_to_name(uint64_t attr);`
  - `DEFINE_STATX_BITS_TO_STRING` (macro, line 301) `#define DEFINE_STATX_BITS_TO_STRING(prefix, type, func, format_str)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/dirent-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/filesystems.h`, `src/basic/fs-util.h`, `src/basic/hash-funcs.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`

## src/basic/stat-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XStatXFlags` (enum, line 50)
  - `statfs_f_type_t` (type_alias, line 86) `typedef typeof_field(struct statfs, f_type) statfs_f_type_t;`
  - `dir_is_empty` (function, line 35) `static inline int dir_is_empty(const char *path, bool ignore_hidden_or_backup)`
  - `null_or_empty` (function, line 41) `static inline bool null_or_empty(struct stat *st)`
  - `null_or_empty_path` (function, line 46) `static inline int null_or_empty_path(const char *fn)`
  - `xstatx` (function, line 63) `static inline int xstatx(
                int fd,
                const char *path,
             ...`
  - `inode_same` (function, line 77) `static inline int inode_same(const char *filea, const char *fileb, int flags)`
  - `fd_inode_same` (function, line 80) `static inline int fd_inode_same(int fda, int fdb)`
  - `fd_is_fs_type` (function, line 90) `static inline int fd_is_fs_type(int fd, statfs_f_type_t magic_value)`
  - `path_is_fs_type` (function, line 93) `static inline int path_is_fs_type(const char *path, statfs_f_type_t magic_value)`
  - `stat_is_set` (function, line 143) `static inline bool stat_is_set(const struct stat *st)`
  - `statx_is_set` (function, line 146) `static inline bool statx_is_set(const struct statx *sx)`
  - `inode_type_can_hardlink` (function, line 150) `static inline bool inode_type_can_hardlink(mode_t m)`
  - `stat_verify_regular` (function, line 9) `int stat_verify_regular(const struct stat *st);`
  - `statx_verify_regular` (function, line 10) `int statx_verify_regular(const struct statx *stx);`
  - `verify_regular_at` (function, line 11) `int verify_regular_at(int fd, const char *path, bool follow);`
  - `fd_verify_regular` (function, line 12) `int fd_verify_regular(int fd);`
  - `stat_verify_directory` (function, line 14) `int stat_verify_directory(const struct stat *st);`
  - `statx_verify_directory` (function, line 15) `int statx_verify_directory(const struct statx *stx);`
  - `fd_verify_directory` (function, line 16) `int fd_verify_directory(int fd);`
  - `is_dir_at` (function, line 17) `int is_dir_at(int fd, const char *path, bool follow);`
  - `is_dir` (function, line 18) `int is_dir(const char *path, bool follow);`
  - `stat_verify_symlink` (function, line 20) `int stat_verify_symlink(const struct stat *st);`
  - `fd_verify_symlink` (function, line 21) `int fd_verify_symlink(int fd);`
  - `is_symlink` (function, line 22) `int is_symlink(const char *path);`
  - `stat_verify_socket` (function, line 24) `int stat_verify_socket(const struct stat *st);`
  - `statx_verify_socket` (function, line 25) `int statx_verify_socket(const struct statx *stx);`
  - `is_socket` (function, line 26) `int is_socket(const char *path);`
  - `stat_verify_linked` (function, line 28) `int stat_verify_linked(const struct stat *st);`
  - `fd_verify_linked` (function, line 29) `int fd_verify_linked(int fd);`
  - `stat_verify_device_node` (function, line 31) `int stat_verify_device_node(const struct stat *st);`
  - `is_device_node` (function, line 32) `int is_device_node(const char *path);`
  - `dir_is_empty_at` (function, line 34) `int dir_is_empty_at(int dir_fd, const char *path, bool ignore_hidden_or_backup);`
  - `null_or_empty_path_with_root` (function, line 44) `int null_or_empty_path_with_root(const char *fn, const char *root);`
  - `xstatx_full` (function, line 54) `int xstatx_full(int fd, const char *path, int statx_flags, XStatXFlags xstatx_flags, unsigned mandatory_mask, unsigned optional_mask, uint64_t mandatory_attributes, struct statx *ret);`
  - `fd_is_read_only_fs` (function, line 73) `int fd_is_read_only_fs(int fd);`
  - `path_is_read_only_fs` (function, line 74) `int path_is_read_only_fs(const char *path);`
  - `inode_same_at` (function, line 76) `int inode_same_at(int fda, const char *filea, int fdb, const char *fileb, int flags);`
  - `is_fs_type_at` (function, line 89) `int is_fs_type_at(int dir_fd, const char *path, statfs_f_type_t magic_value);`
  - `fd_is_temporary_fs` (function, line 100) `int fd_is_temporary_fs(int fd);`
  - `fd_is_network_fs` (function, line 101) `int fd_is_network_fs(int fd);`
  - `path_is_temporary_fs` (function, line 103) `int path_is_temporary_fs(const char *path);`
  - `path_is_network_fs` (function, line 104) `int path_is_network_fs(const char *path);`
  - `proc_mounted` (function, line 112) `int proc_mounted(void);`
  - `stat_inode_same` (function, line 114) `bool stat_inode_same(const struct stat *a, const struct stat *b);`
  - `stat_inode_unmodified` (function, line 115) `bool stat_inode_unmodified(const struct stat *a, const struct stat *b);`
  - `statx_inode_same` (function, line 117) `bool statx_inode_same(const struct statx *a, const struct statx *b);`
  - `statx_mount_same` (function, line 118) `int statx_mount_same(const struct statx *a, const struct statx *b);`
  - `xstatfsat` (function, line 120) `int xstatfsat(int dir_fd, const char *path, struct statfs *ret);`
  - `inode_hash_func` (function, line 126) `void inode_hash_func(const struct stat *q, struct siphash *state);`
  - `inode_compare_func` (function, line 127) `int inode_compare_func(const struct stat *a, const struct stat *b);`
  - `inode_unmodified_hash_func` (function, line 132) `void inode_unmodified_hash_func(const struct stat *q, struct siphash *state);`
  - `inode_unmodified_compare_func` (function, line 133) `int inode_unmodified_compare_func(const struct stat *a, const struct stat *b);`
  - `directories` (function, line 152) `* inode types except for directories (and those weird misc fds such as eventfds() that have no inode * type). */ return IN_SET(m & S_IFMT, S_IFSOCK, S_IFLNK, S_IFREG, S_IFBLK, S_IFCHR, S_IFIFO);`
  - `inode_hash_ops` (variable, line 128) `extern const struct hash_ops inode_hash_ops;`
  - `inode_unmodified_hash_ops` (variable, line 134) `extern const struct hash_ops inode_unmodified_hash_ops;`
  - `F_TYPE_EQUAL` (macro, line 110) `#define F_TYPE_EQUAL(a, b)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/audit-util.c`, `src/basic/capability-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/conf-files.c`, `src/basic/dirent-util.c`, `src/basic/efivars.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/filesystems.c`, `src/basic/filesystems.h`, `src/basic/fs-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/namespace-util.c`, `src/basic/os-util.c`, `src/basic/path-util.c`, `src/basic/pidfd-util.c`, `src/basic/process-util.c`, `src/basic/stat-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/uid-range.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-util.c`, `src/core/bpf-foreign.c`, `src/core/bpf-restrict-fs.c`, `src/core/dbus-service.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/import-creds.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/service.c`, `src/core/unit.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/creds/creds.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/homectl.c`, `src/home/homed-bus.c`, `src/home/homed-home.c`, `src/home/homed-home.h`, `src/home/homed-manager.c`, `src/home/homework-blob.c`, `src/home/homework-cifs.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/home/user-record-util.c`, `src/hostname/hostnamed.c`, `src/import/export-raw.c`, `src/import/import-common.c`, `src/import/importd.c`, `src/import/pull-oci.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-remote-write.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-filter.c`, `src/journal/journald-native.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/locale/localed-util.c`, `src/login/logind-seat.c`, `src/login/logind.c`, `src/login/user-runtime-dir.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/network/netdev/netdev.c`, `src/network/networkctl-config-file.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-static-records.c`, `src/sbsign/sbsign.c`, `src/shared/binfmt-util.c`, `src/shared/bootspec.c`, `src/shared/btrfs-util.c`, `src/shared/cgroup-setup.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/dev-setup.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/exec-util.c`, `src/shared/fdset.c`, `src/shared/find-esp.c`, `src/shared/format-table.c`, `src/shared/hibernate-util.c`, `src/shared/install.c`, `src/shared/locale-setup.c`, `src/shared/loop-util.c`, `src/shared/machine-id-setup.c`, `src/shared/mkfs-util.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/pe-binary.c`, `src/shared/ptyfwd.c`, `src/shared/resize-fs.c`, `src/shared/resize-fs.h`, `src/shared/rm-rf.c`, `src/shared/shift-uid.c`, `src/shared/switch-root.c`, `src/shared/tar-util.c`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/unit-file.c`, `src/shared/vpick.c`, `src/shutdown/umount.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-main.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdate-resource.c`, `src/test/test-cgroup-util.c`, `src/test/test-chase.c`, `src/test/test-copy.c`, `src/test/test-devnum-util.c`, `src/test/test-execute.c`, `src/test/test-fd-util.c`, `src/test/test-fs-util.c`, `src/test/test-mkdir.c`, `src/test/test-mountpoint-util.c`, `src/test/test-path-util.c`, `src/test/test-recurse-dir.c`, `src/test/test-stat-util.c`, `src/test/test-terminal-util.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/net/link-config.c`, `src/udev/udev-rules.c`, `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/vpick/vpick-tool.c`

## src/basic/static-destruct.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `static_destruct_impl` (function, line 6) `void static_destruct_impl(const StaticDestructor *start, const StaticDestructor *end)`
- Depends on: `src/basic/memory-util.h`, `src/basic/static-destruct.h`

## src/basic/static-destruct.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SimpleCleanup` (struct, line 34)
  - `StaticDestructor` (struct, line 39)
  - `StaticDestructorType` (enum, line 27)
  - `type` (type_alias, line 38) `typedef struct StaticDestructor { StaticDestructorType type;`
  - `_STATIC_DESTRUCTOR_REGISTER` (function, line 48) `_STATIC_DESTRUCTOR_REGISTER(UNIQ, variable, func)

#define _STATIC_DESTRUCTOR_REGISTER(uq, variab...`
  - `static_destruct` (function, line 86) `static inline void static_destruct(void)`
  - `static_destruct_impl` (function, line 82) `void static_destruct_impl(const StaticDestructor *start, const StaticDestructor *end);`
  - `__start_SYSTEMD_STATIC_DESTRUCT` (variable, line 79) `extern const StaticDestructor _weak_ __start_SYSTEMD_STATIC_DESTRUCT[];`
  - `__stop_SYSTEMD_STATIC_DESTRUCT` (variable, line 80) `extern const StaticDestructor _weak_ __stop_SYSTEMD_STATIC_DESTRUCT[];`
  - `_common_static_destruct_attrs_` (macro, line 14) `#define _common_static_destruct_attrs_`
  - `STATIC_DESTRUCTOR_REGISTER` (macro, line 47) `#define STATIC_DESTRUCTOR_REGISTER(variable, func)`
  - `_STATIC_DESTRUCTOR_REGISTER` (macro, line 50) `#define _STATIC_DESTRUCTOR_REGISTER(uq, variable, func)`
  - `STATIC_ARRAY_DESTRUCTOR_REGISTER` (macro, line 63) `#define STATIC_ARRAY_DESTRUCTOR_REGISTER(a, n, func)`
  - `_STATIC_ARRAY_DESTRUCTOR_REGISTER` (macro, line 66) `#define _STATIC_ARRAY_DESTRUCTOR_REGISTER(uq, a, n, func)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/basic/static-destruct.c`, `src/core/executor.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`, `src/journal/journalctl.c`, `src/shared/main-func.h`, `src/shared/tests.h`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl.c`, `src/test/test-execute.c`, `src/test/test-static-destruct.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udevadm-cat.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-verify.c`, `src/udev/udevadm-wait.c`

## src/basic/stdio-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `asprintf_safe` (function, line 6) `char* asprintf_safe(const char *restrict fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/stdio-util.h`

## src/basic/stdio-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_printf_` (function, line 9) `_printf_(3, 4)
static inline char* snprintf_ok(char *buf, size_t len, const char *format, ...)`
  - `xsprintf` (macro, line 21) `#define xsprintf(buf, fmt, ...)`
  - `VA_FORMAT_ADVANCE` (macro, line 26) `#define VA_FORMAT_ADVANCE(format, ap)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/printf.h`, `src/include/musl/stdio.h`
- Imported by: `src/analyze/analyze-security.c`, `src/basic/device-nodes.c`, `src/basic/devnum-util.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/format-ifname.c`, `src/basic/format-util.h`, `src/basic/in-addr-util.c`, `src/basic/log.c`, `src/basic/namespace-util.c`, `src/basic/pidfd-util.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/signal-util.c`, `src/basic/stdio-util.c`, `src/basic/string-table.c`, `src/basic/sysctl-util.h`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-set-efivar.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/dynamic-user.c`, `src/core/main.c`, `src/core/selinux-access.c`, `src/fsck/fsck.c`, `src/home/homework-fscrypt.c`, `src/journal-remote/journal-remote.c`, `src/journal/bsod.c`, `src/journal/journald-audit.c`, `src/journal/journald-console.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-socket.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-network/sd-network.c`, `src/login/logind-brightness.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-user.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/network/networkctl-description.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/nspawn/nspawn.c`, `src/oom/oomd-util.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-link-bus.c`, `src/shared/blockdev-util.h`, `src/shared/bus-util.c`, `src/shared/cgroup-setup.c`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/dissect-image.c`, `src/shared/dns-packet.c`, `src/shared/dropin.c`, `src/shared/efi-api.c`, `src/shared/logs-show.c`, `src/shared/loop-util.c`, `src/shared/mkfs-util.c`, `src/shared/netif-sriov.c`, `src/shared/numa-util.c`, `src/shared/options.c`, `src/shared/pam-util.c`, `src/shared/polkit-agent.c`, `src/shared/resize-fs.c`, `src/shared/tests.h`, `src/shared/userdb-dropin.c`, `src/sysupdate/sysupdate-transfer.c`, `src/test/test-errno-util.c`, `src/test/test-hashmap-plain.c`, `src/test/test-ip-protocol-list.c`, `src/test/test-parse-argument.c`, `src/test/test-pidref.c`, `src/test/test-process-util.c`, `src/test/test-signal-util.c`, `src/test/test-specifier.c`, `src/test/test-utmp.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-watch.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn.c`

## src/basic/strbuf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trie` (function, line 15) `*
 * A trie (http://en.wikipedia.org/wiki/Trie) is used to maintain the
 * information about the ...`
  - `strbuf_node_cleanup` (function, line 46) `static struct strbuf_node* strbuf_node_cleanup(struct strbuf_node *node)`
  - `strbuf_complete` (function, line 57) `void strbuf_complete(struct strbuf *str)`
  - `strbuf_free` (function, line 65) `struct strbuf* strbuf_free(struct strbuf *str)`
  - `strbuf_children_cmp` (function, line 74) `static int strbuf_children_cmp(const struct strbuf_child_entry *n1, const struct strbuf_child_ent...`
  - `bubbleinsert` (function, line 81) `static void bubbleinsert(struct strbuf_node *node,
                         uint8_t c,
          ...`
  - `strbuf_add_string_full` (function, line 107) `ssize_t strbuf_add_string_full(struct strbuf *str, const char *s, size_t len)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/sort-util.h`, `src/basic/strbuf.h`, `src/include/musl/string.h`

## src/basic/strbuf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strbuf` (struct, line 6)
  - `strbuf_node` (struct, line 18)
  - `strbuf_child_entry` (struct, line 26)
  - `strbuf_add_string` (function, line 33) `static inline ssize_t strbuf_add_string(struct strbuf *str, const char *s)`
  - `strbuf_new` (function, line 31) `struct strbuf* strbuf_new(void);`
  - `strbuf_add_string_full` (function, line 32) `ssize_t strbuf_add_string_full(struct strbuf *str, const char *s, size_t len);`
  - `strbuf_complete` (function, line 36) `void strbuf_complete(struct strbuf *str);`
  - `strbuf_free` (function, line 37) `struct strbuf* strbuf_free(struct strbuf *str);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/strbuf.c`, `src/libsystemd/sd-journal/catalog.c`, `src/shared/hwdb-util.c`, `src/test/test-strbuf.c`

## src/basic/string-table.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `string_table_lookup_to_string` (function, line 10) `const char* string_table_lookup_to_string(const char * const *table, size_t len, ssize_t i)`
  - `string_table_lookup_from_string` (function, line 17) `ssize_t string_table_lookup_from_string(const char * const *table, size_t len, const char *key)`
  - `string_table_lookup_from_string_with_boolean` (function, line 28) `ssize_t string_table_lookup_from_string_with_boolean(const char * const *table, size_t len, const...`
  - `string_table_lookup_to_string_fallback` (function, line 41) `int string_table_lookup_to_string_fallback(const char * const *table, size_t len, ssize_t i, size...`
  - `string_table_lookup_from_string_fallback` (function, line 58) `ssize_t string_table_lookup_from_string_fallback(const char * const *table, size_t len, const cha...`
- Depends on: `src/basic/parse-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`

## src/basic/string-table.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `string_table_lookup_to_string_fallback` (function, line 13) `int string_table_lookup_to_string_fallback(const char * const *table, size_t len, ssize_t i, size_t max, char **ret);`
  - `string_table_lookup_from_string_fallback` (function, line 14) `ssize_t string_table_lookup_from_string_fallback(const char * const *table, size_t len, const char *s, size_t max);`
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 17) `#define _DEFINE_STRING_TABLE_LOOKUP_TO_STRING(name, type, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 22) `#define _DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(name, type, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (macro, line 27) `#define _DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(name, type, yes, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (macro, line 32) `#define _DEFINE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK(name, type, max, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK` (macro, line 37) `#define _DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK(name, type, max, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP` (macro, line 42) `#define _DEFINE_STRING_TABLE_LOOKUP(name, type, scope)`
  - `_DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 46) `#define _DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(name, type, yes, scope)`
  - `DEFINE_STRING_TABLE_LOOKUP` (macro, line 50) `#define DEFINE_STRING_TABLE_LOOKUP(name, type)`
  - `DEFINE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 51) `#define DEFINE_STRING_TABLE_LOOKUP_TO_STRING(name, type)`
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 52) `#define DEFINE_STRING_TABLE_LOOKUP_FROM_STRING(name, type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP` (macro, line 53) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP(name, type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 54) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(name, type)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 55) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(name, type)`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 57) `#define DEFINE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(name, type, yes)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_WITH_BOOLEAN` (macro, line 58) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_WITH_BOOLEAN(name, type, yes)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (macro, line 59) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(name, type, yes)`
  - `DEFINE_STRING_TABLE_LOOKUP_WITH_FALLBACK` (macro, line 63) `#define DEFINE_STRING_TABLE_LOOKUP_WITH_FALLBACK(name, type, max)`
  - `DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_FALLBACK` (macro, line 66) `#define DEFINE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_FALLBACK(name, type, max)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (macro, line 68) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK(name, type, max)`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK` (macro, line 70) `#define DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_FALLBACK(name, type, max)`
  - `DUMP_STRING_TABLE` (macro, line 73) `#define DUMP_STRING_TABLE(name, type, max)`
- Depends on: `src/basic/basic-forward.h`, `src/include/musl/stdio.h`
- Imported by: `src/analyze/analyze-verify-util.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/basic/ansi-color.c`, `src/basic/architecture.c`, `src/basic/cgroup-util.c`, `src/basic/compress.c`, `src/basic/confidential-virt.c`, `src/basic/locale-util.c`, `src/basic/log.c`, `src/basic/os-util.c`, `src/basic/process-util.c`, `src/basic/rlimit-util.c`, `src/basic/runtime-scope.c`, `src/basic/signal-util.c`, `src/basic/socket-util.c`, `src/basic/string-table.c`, `src/basic/syslog-util.c`, `src/basic/time-util.c`, `src/basic/unit-def.c`, `src/basic/virt.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl.c`, `src/cgtop/cgtop.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/crash-handler.c`, `src/core/emergency-action.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/job.c`, `src/core/kill.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/timer.c`, `src/core/unit.c`, `src/coredump/coredump-config.c`, `src/coredump/coredump-context.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup.c`, `src/detect-virt/detect-virt.c`, `src/fsck/fsck.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/import/import-compress.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/oci-util.c`, `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-remote-main.c`, `src/journal/journalctl.c`, `src/journal/journald-config.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/dhcp6-protocol.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-network/network-util.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-inhibit.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/machine/image.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator.c`, `src/network/netdev/bareudp.c`, `src/network/netdev/batadv.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/geneve.c`, `src/network/netdev/hsr.c`, `src/network/netdev/ipoib.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/netdev-util.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/vxlan.c`, `src/network/networkctl-config-file.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network.c`, `src/network/networkd-queue.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-util.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/tc/cake.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/pstore/pstore.c`, `src/quotacheck/quotacheck.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-scope.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-resolv-conf.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/shared/ask-password-api.c`, `src/shared/bond-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/bridge-util.c`, `src/shared/bus-util.c`, `src/shared/condition.c`, `src/shared/coredump-util.c`, `src/shared/discover-image.c`, `src/shared/dns-packet.c`, `src/shared/dns-rr.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/factory-reset.c`, `src/shared/firewall-util.c`, `src/shared/geneve-util.c`, `src/shared/gpt.c`, `src/shared/hostname-setup.c`, `src/shared/import-util.c`, `src/shared/install.c`, `src/shared/ioprio-util.c`, `src/shared/ipvlan-util.c`, `src/shared/kernel-image.c`, `src/shared/logs-show.c`, `src/shared/macvlan-util.c`, `src/shared/metrics.c`, `src/shared/mstack.c`, `src/shared/netif-naming-scheme.c`, `src/shared/netif-sriov.c`, `src/shared/numa-util.c`, `src/shared/open-file.c`, `src/shared/output-mode.c`, `src/shared/parse-argument.c`, `src/shared/pe-binary.c`, `src/shared/resolve-util.c`, `src/shared/sleep-config.c`, `src/shared/smack-util.c`, `src/shared/socket-label.c`, `src/shared/tpm2-util.c`, `src/shared/user-record.c`, `src/shared/volatile-util.c`, `src/shared/wifi-util.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdated.c`, `src/test/test-json.c`, `src/timedate/timedatectl.c`, `src/timesync/timesyncd-server.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/net/link-config.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-wait.c`, `src/userdb/userdbctl.c`, `src/vmspawn/vmspawn-settings.c`, `src/vmspawn/vmspawn-util.c`, `src/vpick/vpick-tool.c`

## src/basic/string-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `first_word` (function, line 20) `char* first_word(const char *s, const char *word)`
  - `strextendn` (function, line 43) `char* strextendn(char **x, const char *s, size_t l)`
  - `strstrip` (function, line 67) `char* strstrip(char *s)`
  - `delete_chars` (function, line 76) `char* delete_chars(char *s, const char *bad)`
  - `delete_trailing_chars` (function, line 99) `char* delete_trailing_chars(char *s, const char *bad)`
  - `truncate_nl_full` (function, line 119) `char* truncate_nl_full(char *s, size_t *ret_len)`
  - `ascii_tolower` (function, line 131) `char ascii_tolower(char x)`
  - `ascii_toupper` (function, line 139) `char ascii_toupper(char x)`
  - `ascii_strlower` (function, line 147) `char* ascii_strlower(char *s)`
  - `ascii_strupper` (function, line 156) `char* ascii_strupper(char *s)`
  - `ascii_strlower_n` (function, line 165) `char* ascii_strlower_n(char *s, size_t n)`
  - `ascii_strcasecmp_n` (function, line 175) `int ascii_strcasecmp_n(const char *a, const char *b, size_t n)`
  - `ascii_strcasecmp_nn` (function, line 190) `int ascii_strcasecmp_nn(const char *a, size_t n, const char *b, size_t m)`
  - `chars_intersect` (function, line 200) `bool chars_intersect(const char *a, const char *b)`
  - `string_has_cc` (function, line 209) `bool string_has_cc(const char *p, const char *ok)`
  - `write_ellipsis` (function, line 229) `static int write_ellipsis(char *buf, bool unicode)`
  - `ansi_sequence_length` (function, line 236) `static size_t ansi_sequence_length(const char *s, size_t len)`
  - `string_has_ansi_sequence` (function, line 267) `static bool string_has_ansi_sequence(const char *s, size_t len)`
  - `previous_ansi_sequence` (function, line 278) `static size_t previous_ansi_sequence(const char *s, size_t length, const char **ret_where)`
  - `ascii_ellipsize_mem` (function, line 294) `static char *ascii_ellipsize_mem(const char *s, size_t old_length, size_t new_length, unsigned pe...`
  - `ellipsize_mem` (function, line 345) `char* ellipsize_mem(const char *s, size_t old_length, size_t new_length, unsigned percent)`
  - `cellescape` (function, line 480) `char* cellescape(char *buf, size_t len, const char *s)`
  - `strshorten` (function, line 552) `char* strshorten(char *s, size_t l)`
  - `strgrowpad0` (function, line 564) `int strgrowpad0(char **s, size_t l)`
  - `strreplace` (function, line 586) `char* strreplace(const char *text, const char *old_string, const char *new_string)`
  - `advance_offsets` (function, line 631) `static void advance_offsets(
                ssize_t diff,
                size_t offsets[2], /* ...`
  - `strip_tab_ansi` (function, line 648) `char* strip_tab_ansi(char **ibuf, size_t *_isz, size_t highlight[2])`
  - `strextendv_with_separator` (function, line 798) `char* strextendv_with_separator(char **x, const char *separator, va_list ap)`
  - `strextend_with_separator_internal` (function, line 875) `char* strextend_with_separator_internal(char **x, const char *separator, ...)`
  - `strextendf_with_separator` (function, line 886) `int strextendf_with_separator(char **x, const char *separator, const char *format, ...)`
  - `strrep` (function, line 972) `char* strrep(const char *s, unsigned n)`
  - `split_pair` (function, line 990) `int split_pair(const char *s, const char *sep, char **ret_first, char **ret_second)`
  - `free_and_strdup` (function, line 1013) `int free_and_strdup(char **p, const char *s)`
  - `free_and_strdup_warn` (function, line 1036) `int free_and_strdup_warn(char **p, const char *s)`
  - `free_and_strndup` (function, line 1045) `int free_and_strndup(char **p, const char *s, size_t l)`
  - `strdup_to_full` (function, line 1071) `int strdup_to_full(char **ret, const char *src)`
  - `string_is_safe` (function, line 1089) `bool string_is_safe(const char *p)`
  - `string_is_safe_ascii` (function, line 1106) `bool string_is_safe_ascii(const char *p)`
  - `str_realloc` (function, line 1110) `char* str_realloc(char *p)`
  - `string_erase` (function, line 1119) `char* string_erase(char *x)`
  - `string_truncate_lines` (function, line 1129) `int string_truncate_lines(const char *s, size_t n_lines, char **ret)`
  - `string_extract_line` (function, line 1186) `int string_extract_line(const char *s, size_t i, char **ret)`
  - `string_contains_word_strv` (function, line 1226) `int string_contains_word_strv(const char *string, const char *separators, char * const *words, co...`
  - `streq_skip_trailing_chars` (function, line 1251) `bool streq_skip_trailing_chars(const char *s1, const char *s2, const char *ok)`
  - `string_replace_char` (function, line 1267) `char* string_replace_char(char *str, char old_char, char new_char)`
  - `make_cstring` (function, line 1279) `int make_cstring(const char *s, size_t n, MakeCStringMode mode, char **ret)`
  - `strspn_from_end` (function, line 1322) `size_t strspn_from_end(const char *str, const char *accept)`
  - `strdupspn` (function, line 1337) `char* strdupspn(const char *a, const char *accept)`
  - `strdupcspn` (function, line 1344) `char* strdupcspn(const char *a, const char *reject)`
  - `find_line_startswith_internal` (function, line 1353) `char* find_line_startswith_internal(const char *haystack, const char *needle)`
  - `find_line_internal` (function, line 1374) `char* find_line_internal(const char *haystack, const char *needle)`
  - `find_line_after_internal` (function, line 1391) `char* find_line_after_internal(const char *haystack, const char *needle)`
  - `version_is_valid` (function, line 1410) `bool version_is_valid(const char *s)`
  - `version_is_valid_versionspec` (function, line 1424) `bool version_is_valid_versionspec(const char *s)`
  - `strlevenshtein` (function, line 1434) `ssize_t strlevenshtein(const char *x, const char *y)`
  - `strrstr_internal` (function, line 1498) `char* strrstr_internal(const char *haystack, const char *needle)`
  - `str_common_prefix` (function, line 1517) `size_t str_common_prefix(const char *a, const char *b)`
  - `sequence` (function, line 438) `* part of an ANSI sequence (because then we'd skip it). If the last character we looked at * was wide, we don't need to make space. */ if (j < s + old_length) j = utf8_next_char(j);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/glyph-util.h`, `src/basic/gunicode.h`, `src/basic/locale-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/memstream-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`

## src/basic/string-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MakeCStringMode` (enum, line 266)
  - `strstr_ptr_internal` (function, line 10) `static inline char* strstr_ptr_internal(const char *haystack, const char *needle)`
  - `const_generic` (function, line 17) `const_generic(haystack, strstr_ptr_internal(haystack, needle))

static inline char* strstrafter_i...`
  - `const_generic` (function, line 30) `const_generic(haystack, strstrafter_internal(haystack, needle))

static inline const char* strnul...`
  - `strna` (function, line 36) `static inline const char* strna(const char *s)`
  - `true_false` (function, line 40) `static inline const char* true_false(bool b)`
  - `plus_minus` (function, line 44) `static inline const char* plus_minus(bool b)`
  - `one_zero` (function, line 48) `static inline const char* one_zero(bool b)`
  - `enable_disable` (function, line 52) `static inline const char* enable_disable(bool b)`
  - `enabled_disabled` (function, line 56) `static inline const char* enabled_disabled(bool b)`
  - `empty_to_na` (function, line 68) `static inline const char* empty_to_na(const char *p)`
  - `empty_to_dash` (function, line 72) `static inline const char* empty_to_dash(const char *str)`
  - `empty_or_dash` (function, line 76) `static inline bool empty_or_dash(const char *str)`
  - `empty_or_dash_to_null` (function, line 82) `static inline const char* empty_or_dash_to_null(const char *p)`
  - `truncate_nl` (function, line 116) `static inline char* truncate_nl(char *s)`
  - `skip_leading_chars` (function, line 120) `static inline char* skip_leading_chars(const char *s, const char *bad)`
  - `in_charset` (function, line 142) `static inline bool _pure_ in_charset(const char *s, const char *charset)`
  - `char_is_cc` (function, line 148) `static inline bool char_is_cc(char p)`
  - `ellipsize` (function, line 159) `static inline char* ellipsize(const char *s, size_t length, unsigned percent)`
  - `strdup_to` (function, line 218) `static inline int strdup_to(char **ret, const char *src)`
  - `strncpy_exact` (function, line 227) `static inline void strncpy_exact(char *buf, const char *src, size_t buf_len)`
  - `memory_startswith_no_case` (function, line 235) `static inline void* memory_startswith_no_case(const void *p, size_t sz, const char *token)`
  - `string_contains_word` (function, line 258) `static inline int string_contains_word(const char *string, const char *separators, const char *word)`
  - `strextendn` (function, line 93) `char* strextendn(char **x, const char *s, size_t l) _nonnull_if_nonzero_(2, 3);`
  - `strstrip` (function, line 112) `char* strstrip(char *s);`
  - `delete_chars` (function, line 113) `char* delete_chars(char *s, const char *bad);`
  - `delete_trailing_chars` (function, line 114) `char* delete_trailing_chars(char *s, const char *bad);`
  - `truncate_nl_full` (function, line 115) `char* truncate_nl_full(char *s, size_t *ret_len);`
  - `ascii_strlower` (function, line 131) `char* ascii_strlower(char *s);`
  - `ascii_strlower_n` (function, line 132) `char* ascii_strlower_n(char *s, size_t n);`
  - `ascii_strupper` (function, line 135) `char* ascii_strupper(char *s);`
  - `ascii_strcasecmp_n` (function, line 137) `int ascii_strcasecmp_n(const char *a, const char *b, size_t n);`
  - `ascii_strcasecmp_nn` (function, line 138) `int ascii_strcasecmp_nn(const char *a, size_t n, const char *b, size_t m);`
  - `ellipsize_mem` (function, line 158) `char* ellipsize_mem(const char *s, size_t old_length_bytes, size_t new_length_columns, unsigned percent);`
  - `cellescape` (function, line 163) `char* cellescape(char *buf, size_t len, const char *s);`
  - `strshorten` (function, line 168) `char* strshorten(char *s, size_t l);`
  - `strgrowpad0` (function, line 170) `int strgrowpad0(char **s, size_t l);`
  - `strreplace` (function, line 172) `char* strreplace(const char *text, const char *old_string, const char *new_string);`
  - `strip_tab_ansi` (function, line 174) `char* strip_tab_ansi(char **ibuf, size_t *_isz, size_t highlight[2]);`
  - `strextendv_with_separator` (function, line 176) `char* strextendv_with_separator(char **x, const char *separator, va_list ap);`
  - `strextendf_with_separator` (function, line 181) `int strextendf_with_separator(char **x, const char *separator, const char *format, ...) _printf_(3,4);`
  - `strrep` (function, line 196) `char* strrep(const char *s, unsigned n);`
  - `split_pair` (function, line 211) `int split_pair(const char *s, const char *sep, char **ret_first, char **ret_second);`
  - `free_and_strdup` (function, line 213) `int free_and_strdup(char **p, const char *s);`
  - `free_and_strdup_warn` (function, line 214) `int free_and_strdup_warn(char **p, const char *s);`
  - `free_and_strndup` (function, line 215) `int free_and_strndup(char **p, const char *s, size_t l) _nonnull_if_nonzero_(2, 3);`
  - `strdup_to_full` (function, line 217) `int strdup_to_full(char **ret, const char *src);`
  - `str_realloc` (function, line 251) `char* str_realloc(char *p);`
  - `string_erase` (function, line 252) `char* string_erase(char *x);`
  - `string_truncate_lines` (function, line 254) `int string_truncate_lines(const char *s, size_t n_lines, char **ret);`
  - `string_extract_line` (function, line 255) `int string_extract_line(const char *s, size_t i, char **ret);`
  - `string_contains_word_strv` (function, line 257) `int string_contains_word_strv(const char *string, const char *separators, char * const *words, const char **ret_word);`
  - `streq_skip_trailing_chars` (function, line 262) `bool streq_skip_trailing_chars(const char *s1, const char *s2, const char *ok);`
  - `string_replace_char` (function, line 264) `char* string_replace_char(char *str, char old_char, char new_char);`
  - `make_cstring` (function, line 274) `int make_cstring(const char *s, size_t n, MakeCStringMode mode, char **ret);`
  - `strdupspn` (function, line 278) `char* strdupspn(const char *a, const char *accept);`
  - `strdupcspn` (function, line 279) `char* strdupcspn(const char *a, const char *reject);`
  - `find_line_startswith_internal` (function, line 294) `char* find_line_startswith_internal(const char *haystack, const char *needle);`
  - `strlevenshtein` (function, line 309) `ssize_t strlevenshtein(const char *x, const char *y);`
  - `strstr_ptr` (macro, line 16) `#define strstr_ptr(haystack, needle)`
  - `strstrafter` (macro, line 29) `#define strstrafter(haystack, needle)`
  - `empty_to_null` (macro, line 62) `#define empty_to_null(p)`
  - `empty_or_dash_to_null` (macro, line 85) `#define empty_or_dash_to_null(p)`
  - `strjoin` (macro, line 95) `#define strjoin(a, ...)`
  - `strjoina` (macro, line 97) `#define strjoina(a, ...)`
  - `CELLESCAPE_DEFAULT_LENGTH` (macro, line 166) `#define CELLESCAPE_DEFAULT_LENGTH`
  - `strextend_with_separator` (macro, line 178) `#define strextend_with_separator(x, separator, ...)`
  - `strextend` (macro, line 179) `#define strextend(x, ...)`
  - `strextendf` (macro, line 182) `#define strextendf(x, ...)`
  - `strprepend_with_separator` (macro, line 184) `#define strprepend_with_separator(x, separator, ...)`
  - `strprepend` (macro, line 194) `#define strprepend(x, ...)`
  - `strrepa` (macro, line 198) `#define strrepa(s, n)`
  - `strdupa_safe` (macro, line 282) `#define strdupa_safe(s)`
  - `strndupa_safe` (macro, line 288) `#define strndupa_safe(s, n)`
  - `find_line_startswith` (macro, line 295) `#define find_line_startswith(haystack, needle)`
  - `find_line` (macro, line 299) `#define find_line(haystack, needle)`
  - `find_line_after` (macro, line 303) `#define find_line_after(haystack, needle)`
  - `strrstr` (macro, line 312) `#define strrstr(haystack, needle)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/basic-forward.h`, `src/fundamental/string-util-fundamental.h`, `src/include/musl/string.h`
- Imported by: `src/ac-power/ac-power.c`, `src/analyze/analyze-architectures.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-compare-versions.c`, `src/analyze/analyze-condition.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze-image-policy.c`, `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/backlight/backlight.c`, `src/basic/af-list.c`, `src/basic/ansi-color.c`, `src/basic/architecture.c`, `src/basic/argv-util.c`, `src/basic/btrfs.c`, `src/basic/bus-label.c`, `src/basic/capability-list.c`, `src/basic/capsule-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/chattr-util.c`, `src/basic/compress.c`, `src/basic/conf-files.c`, `src/basic/confidential-virt.c`, `src/basic/device-nodes.c`, `src/basic/devnum-util.c`, `src/basic/dirent-util.c`, `src/basic/efivars.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/escape.c`, `src/basic/ether-addr-util.c`, `src/basic/extract-word.c`, `src/basic/fd-util.c`, `src/basic/fileio.c`, `src/basic/filesystems.c`, `src/basic/format-ifname.c`, `src/basic/fs-util.c`, `src/basic/glob-util.c`, `src/basic/hashmap.c`, `src/basic/hexdecoct.c`, `src/basic/hostname-util.c`, `src/basic/in-addr-util.c`, `src/basic/iovec-util.c`, `src/basic/iovec-wrapper.c`, `src/basic/locale-util.c`, `src/basic/lock-util.c`, `src/basic/log-context.c`, `src/basic/log.c`, `src/basic/login-util.c`, `src/basic/memfd-util.c`, `src/basic/mkdir.c`, `src/basic/mountpoint-util.c`, `src/basic/nulstr-util.c`, `src/basic/os-util.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/percent-util.c`, `src/basic/pidfd-util.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/process-util.h`, `src/basic/procfs-util.c`, `src/basic/psi-util.c`, `src/basic/replace-var.c`, `src/basic/sha256.c`, `src/basic/signal-util.c`, `src/basic/siphash24.c`, `src/basic/socket-util.c`, `src/basic/stat-util.c`, `src/basic/string-table.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/sync-util.c`, `src/basic/sysctl-util.c`, `src/basic/syslog-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/tmpfile-util.c`, `src/basic/uid-classification.c`, `src/basic/unit-def.c`, `src/basic/unit-name.c`, `src/basic/user-util.c`, `src/basic/utf8.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-status.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootctl.c`, `src/busctl/busctl-introspect.c`, `src/busctl/busctl.c`, `src/cgls/cgls.c`, `src/core/apparmor-setup.c`, `src/core/automount.c`, `src/core/bpf-bind-iface.c`, `src/core/bpf-devices.c`, `src/core/bpf-firewall.c`, `src/core/cgroup.c`, `src/core/crash-handler.c`, `src/core/dbus-automount.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-kill.c`, `src/core/dbus-manager.c`, `src/core/dbus-mount.c`, `src/core/dbus-path.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-slice.c`, `src/core/dbus-socket.c`, `src/core/dbus-timer.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.h`, `src/core/dbus.c`, `src/core/device.c`, `src/core/dynamic-user.c`, `src/core/emergency-action.c`, `src/core/exec-credential.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/fuzz-unit-file.c`, `src/core/import-creds.c`, `src/core/ipe-setup.c`, `src/core/job.c`, `src/core/kill.c`, `src/core/kmod-setup.c`, `src/core/load-fragment.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/selinux-access.c`, `src/core/selinux-setup.c`, `src/core/service.c`, `src/core/show-status.c`, `src/core/slice.c`, `src/core/smack-setup.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/taint.c`, `src/core/target.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit-printf.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`, `src/core/varlink.c`, `src/coredump/coredump-config.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredump.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-util.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/environment-d-generator/environment-d-generator.c`, `src/escape/escape-tool.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-calendarspec.c`, `src/fuzz/fuzz-json.c`, `src/fuzz/fuzz-main.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/growfs/growfs.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/home/home-util.c`, `src/home/homectl-fido2.c`, `src/home/homectl-pkcs11.c`, `src/home/homectl.c`, `src/home/homed-conf.c`, `src/home/homed-home-bus.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homed-varlink.c`, `src/home/homework-cifs.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework-password-cache.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-password-quality.c`, `src/home/user-record-util.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/id128/id128.c`, `src/import/curl-util.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export.c`, `src/import/import-fs.c`, `src/import/import-generator.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/import.c`, `src/import/importctl.c`, `src/import/oci-util.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/import/pull.c`, `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup-generator.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-compression-util.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload-journal.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/microhttpd-util.c`, `src/journal/cat.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink.c`, `src/journal/journalctl.c`, `src/journal/journald-audit.c`, `src/journal/journald-config.c`, `src/journal/journald-context.c`, `src/journal/journald-kmsg.c`, `src/journal/journald-manager.c`, `src/journal/journald-native.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/journald-wall.c`, `src/journal/journald.c`, `src/kernel-install/kernel-install.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-rx.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/sd-ndisc-router.c`, `src/libsystemd-network/sd-ndisc.c`, `src/libsystemd-network/sd-radv.c`, `src/libsystemd-network/test-ipv4ll-manual.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-convenience.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-address.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/libsystemd/sd-bus/test-bus-server.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/device-util.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-hwdb/sd-hwdb.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-send.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-genl.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-slot.c`, `src/libsystemd/sd-netlink/netlink-types.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-network/network-util.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-resolve/test-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/libsystemd/sd-varlink/varlink-util.c`, `src/libudev/libudev-list.c`, `src/libudev/libudev-monitor.c`, `src/libudev/test-libudev.c`, `src/locale/localectl.c`, `src/locale/localed-util.c`, `src/locale/localed.c`, `src/locale/test-localed-util.c`, `src/locale/xkbcommon-util.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-button.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session-device.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-wall.c`, `src/login/pam_systemd.c`, `src/login/pam_systemd_loadkey.c`, `src/login/sysfs-show.c`, `src/login/user-runtime-dir.c`, `src/machine/machine-dbus.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/mstack/mstack-tool.c`, `src/network/generator/network-generator-main.c`, `src/network/generator/network-generator.c`, `src/network/netdev/bond.c`, `src/network/netdev/bridge.c`, `src/network/netdev/fou-tunnel.c`, `src/network/netdev/geneve.c`, `src/network/netdev/hsr.c`, `src/network/netdev/ipoib.c`, `src/network/netdev/l2tp-tunnel.c`, `src/network/netdev/macsec.c`, `src/network/netdev/macvlan.c`, `src/network/netdev/netdev.c`, `src/network/netdev/tunnel.c`, `src/network/netdev/tuntap.c`, `src/network/netdev/veth.c`, `src/network/netdev/vlan.c`, `src/network/netdev/vxcan.c`, `src/network/netdev/vxlan.c`, `src/network/netdev/wireguard.c`, `src/network/netdev/wlan.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`, `src/network/networkctl.c`, `src/network/networkd-address-generation.c`, `src/network/networkd-address-label.c`, `src/network/networkd-address.c`, `src/network/networkd-bridge-fdb.c`, `src/network/networkd-bridge-mdb.c`, `src/network/networkd-bridge-vlan.c`, `src/network/networkd-can.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server-static-lease.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-dhcp6.c`, `src/network/networkd-dns.c`, `src/network/networkd-ipv4acd.c`, `src/network/networkd-ipv4ll.c`, `src/network/networkd-ipv6-proxy-ndp.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-neighbor.c`, `src/network/networkd-network.c`, `src/network/networkd-nexthop.c`, `src/network/networkd-ntp.c`, `src/network/networkd-radv.c`, `src/network/networkd-route-metric.c`, `src/network/networkd-route-nexthop.c`, `src/network/networkd-route-util.c`, `src/network/networkd-route.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd-serialize.c`, `src/network/networkd-setlink.c`, `src/network/networkd-sriov.c`, `src/network/networkd-state-file.c`, `src/network/networkd-sysctl.c`, `src/network/networkd-util.c`, `src/network/networkd-wifi.c`, `src/network/networkd-wiphy.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd-wwan.c`, `src/network/tc/cake.c`, `src/network/tc/codel.c`, `src/network/tc/drr.c`, `src/network/tc/ets.c`, `src/network/tc/fifo.c`, `src/network/tc/fq-codel.c`, `src/network/tc/fq-pie.c`, `src/network/tc/fq.c`, `src/network/tc/gred.c`, `src/network/tc/hhf.c`, `src/network/tc/htb.c`, `src/network/tc/netem.c`, `src/network/tc/pie.c`, `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/sfb.c`, `src/network/tc/sfq.c`, `src/network/tc/tbf.c`, `src/network/tc/tclass.c`, `src/network/tc/teql.c`, `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-expose-ports.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/nsresourced/userns-restrict.c`, `src/nss-myhostname/nss-myhostname.c`, `src/nss-mymachines/nss-mymachines.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/nss-systemd.c`, `src/oom/oomd-conf.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/path/path-tool.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.h`, `src/portable/portablectl.c`, `src/pstore/pstore.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/quotacheck/quotacheck.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/reply-password/reply-password.c`, `src/report/report.c`, `src/resolve/fuzz-resource-record.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-conf.c`, `src/resolve/resolved-dns-browse-services.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-query.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-dns-transaction.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dns-zone.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/resolved-varlink.c`, `src/resolve/test-dnssec-complex.c`, `src/resolve/test-dnssec.c`, `src/resolve/test-resolved-dummy-server.c`, `src/rfkill/rfkill.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/acl-util.c`, `src/shared/ask-password-api.c`, `src/shared/battery-util.c`, `src/shared/blkid-util.c`, `src/shared/blockdev-list.c`, `src/shared/blockdev-util.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bpf-program.c`, `src/shared/btrfs-util.c`, `src/shared/bus-get-properties.c`, `src/shared/bus-map-properties.c`, `src/shared/bus-object.c`, `src/shared/bus-polkit.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-procs.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/bus-wait-for-units.c`, `src/shared/calendarspec.c`, `src/shared/cgroup-setup.c`, `src/shared/cgroup-show.c`, `src/shared/clock-util.c`, `src/shared/common-signal.c`, `src/shared/compare-operator.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/coredump-util.c`, `src/shared/cpu-set-util.c`, `src/shared/creds-util.c`, `src/shared/cryptsetup-util.c`, `src/shared/daemon-util.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dm-util.c`, `src/shared/dns-answer.c`, `src/shared/dns-configuration.c`, `src/shared/dns-domain.c`, `src/shared/dns-packet.c`, `src/shared/dns-question.c`, `src/shared/dns-rr.c`, `src/shared/dns-type.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/elf-util.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/exit-status.c`, `src/shared/extension-util.c`, `src/shared/fdisk-util.c`, `src/shared/fdset.c`, `src/shared/find-esp.c`, `src/shared/firewall-util.c`, `src/shared/format-table.c`, `src/shared/fstab-util.c`, `src/shared/generator.c`, `src/shared/gpt.c`, `src/shared/group-record.c`, `src/shared/hostname-setup.c`, `src/shared/hwdb-util.c`, `src/shared/image-policy.c`, `src/shared/import-util.c`, `src/shared/in-addr-prefix-util.c`, `src/shared/install-printf.c`, `src/shared/install.c`, `src/shared/ip-protocol-list.c`, `src/shared/journal-file-util.c`, `src/shared/journal-importer.c`, `src/shared/kbd-util.c`, `src/shared/kernel-image.c`, `src/shared/killall.c`, `src/shared/libcrypt-util.c`, `src/shared/libfido2-util.c`, `src/shared/locale-setup.c`, `src/shared/logs-show.c`, `src/shared/loop-util.c`, `src/shared/lsm-util.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-credential.c`, `src/shared/machine-id-setup.c`, `src/shared/main-func.c`, `src/shared/mkfs-util.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/net-condition.c`, `src/shared/netif-naming-scheme.c`, `src/shared/netif-sriov.c`, `src/shared/netif-util.c`, `src/shared/nsflags.c`, `src/shared/nsresource.c`, `src/shared/numa-util.c`, `src/shared/open-file.c`, `src/shared/openssl-util.c`, `src/shared/options.c`, `src/shared/osc-context.c`, `src/shared/pager.c`, `src/shared/pam-util.c`, `src/shared/parse-argument.c`, `src/shared/parse-helpers.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcrextend-util.c`, `src/shared/pe-binary.c`, `src/shared/pkcs11-util.c`, `src/shared/portable-util.c`, `src/shared/pretty-print.c`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/reboot-util.c`, `src/shared/reread-partition-table.c`, `src/shared/rm-rf.c`, `src/shared/seccomp-util.c`, `src/shared/securebits-util.c`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/shift-uid.c`, `src/shared/sleep-config.c`, `src/shared/socket-netlink.c`, `src/shared/specifier.c`, `src/shared/swtpm-util.c`, `src/shared/tar-util.c`, `src/shared/test-tables.h`, `src/shared/tests.h`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/unit-file.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shared/utmp-wtmp.c`, `src/shared/varlink-serialize.c`, `src/shared/vconsole-util.c`, `src/shared/verb-log-control.c`, `src/shared/verbs.c`, `src/shared/vlan-util.c`, `src/shared/vpick.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shared/web-util.c`, `src/shared/wifi-util.c`, `src/shared/xml.c`, `src/shutdown/detach-md.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/sleep/battery-capacity.c`, `src/socket-activate/socket-activate.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sulogin-shell/sulogin-shell.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-trivial-method.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-feature.c`, `src/sysupdate/sysupdate-partition.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-update-set.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/updatectl.c`, `src/sysusers/sysusers.c`, `src/test/nss-test-util.c`, `src/test/test-acl-util.c`, `src/test/test-btrfs.c`, `src/test/test-build-path.c`, `src/test/test-calendarspec.c`, `src/test/test-capability-list.c`, `src/test/test-cgroup-setup.c`, `src/test/test-cgroup-util.c`, `src/test/test-chase.c`, `src/test/test-chown-rec.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-copy.c`, `src/test/test-date.c`, `src/test/test-dirent-util.c`, `src/test/test-dns-domain.c`, `src/test/test-ellipsize.c`, `src/test/test-ether-addr-util.c`, `src/test/test-exec-util.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-fstab-util.c`, `src/test/test-hexdecoct.c`, `src/test/test-hostname-util.c`, `src/test/test-install-root.c`, `src/test/test-label.c`, `src/test/test-load-fragment.c`, `src/test/test-log.c`, `src/test/test-loop-block.c`, `src/test/test-modhex.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-namespace.c`, `src/test/test-nft-set.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-open-file.c`, `src/test/test-os-util.c`, `src/test/test-path-lookup.c`, `src/test/test-path-util.c`, `src/test/test-path.c`, `src/test/test-proc-cmdline.c`, `src/test/test-process-util.c`, `src/test/test-replace-var.c`, `src/test/test-rlimit-util.c`, `src/test/test-rm-rf.c`, `src/test/test-sd-path.c`, `src/test/test-seccomp.c`, `src/test/test-selinux.c`, `src/test/test-signal-util.c`, `src/test/test-socket-netlink.c`, `src/test/test-string-util.c`, `src/test/test-strip-tab-ansi.c`, `src/test/test-strv.c`, `src/test/test-time-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-unit-name.c`, `src/test/test-user-util.c`, `src/test/test-utf8.c`, `src/test/test-xattr-util.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-conf.c`, `src/timesync/timesyncd-manager.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/dmi_memory_id/dmi_memory_id.c`, `src/udev/iocost/iocost.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/test-udev-format.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/test-udev-rules.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-btrfs.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-factory_reset.c`, `src/udev/udev-builtin-hwdb.c`, `src/udev/udev-builtin-input_id.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-kmod.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/udev-builtin-path_id.c`, `src/udev/udev-builtin-tpm2_id.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-builtin.c`, `src/udev/udev-config.c`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-format.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-varlink.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-wait.c`, `src/udev/v4l_id/v4l_id.c`, `src/update-done/update-done.c`, `src/user-sessions/user-sessions.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/test-vmspawn-util.c`, `src/vmspawn/vmspawn-mount.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/volatile-root/volatile-root.c`, `src/vpick/vpick-tool.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/strv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strv_find` (function, line 20) `char* strv_find(char * const *l, const char *name)`
  - `strv_find_case` (function, line 30) `char* strv_find_case(char * const *l, const char *name)`
  - `strv_find_prefix` (function, line 40) `char* strv_find_prefix(char * const *l, const char *name)`
  - `strv_find_startswith` (function, line 50) `char* strv_find_startswith(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 56) `STRV_FOREACH(i, l)`
  - `strv_find_closest_prefix` (function, line 67) `static char* strv_find_closest_prefix(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 73) `STRV_FOREACH(s, l)`
  - `strv_find_closest_by_levenshtein` (function, line 88) `static char* strv_find_closest_by_levenshtein(char * const *l, const char *name)`
  - `STRV_FOREACH` (function, line 94) `STRV_FOREACH(i, l)`
  - `strv_find_closest` (function, line 115) `char* strv_find_closest(char * const *l, const char *name)`
  - `strv_find_first_field` (function, line 129) `char* strv_find_first_field(char * const *needles, char * const *haystack)`
  - `STRV_FOREACH` (function, line 130) `STRV_FOREACH(k, needles)`
  - `strv_free` (function, line 139) `char** strv_free(char **l)`
  - `strv_free_erase` (function, line 146) `char** strv_free_erase(char **l)`
  - `strv_free_many` (function, line 153) `void strv_free_many(char ***strvs, size_t n)`
  - `strv_copy_n` (function, line 162) `char** strv_copy_n(char * const *l, size_t n)`
  - `STRV_FOREACH` (function, line 171) `STRV_FOREACH(i, l)`
  - `strv_copy_unless_empty` (function, line 188) `int strv_copy_unless_empty(char * const *l, char ***ret)`
  - `strv_length` (function, line 204) `size_t strv_length(char * const *l)`
  - `strv_new_ap` (function, line 213) `char** strv_new_ap(const char *x, va_list ap)`
  - `strv_new_internal` (function, line 252) `char** strv_new_internal(const char *x, ...)`
  - `strv_extend_strv` (function, line 263) `int strv_extend_strv(char ***a, char * const *b, bool filter_duplicates)`
  - `STRV_FOREACH` (function, line 283) `STRV_FOREACH(s, b)`
  - `strv_extend_strv_consume` (function, line 305) `int strv_extend_strv_consume(char ***a, char **b, bool filter_duplicates)`
  - `STRV_FOREACH` (function, line 341) `STRV_FOREACH(s, b)`
  - `strv_extend_strv_biconcat` (function, line 361) `int strv_extend_strv_biconcat(char ***a, const char *prefix, const char* const *b, const char *su...`
  - `STRV_FOREACH` (function, line 366) `STRV_FOREACH(s, b)`
  - `strv_split_newlines_full` (function, line 381) `int strv_split_newlines_full(char ***ret, const char *s, ExtractFlags flags)`
  - `strv_split_newlines` (function, line 405) `char** strv_split_newlines(const char *s)`
  - `strv_split_full` (function, line 414) `int strv_split_full(char ***t, const char *s, const char *separators, ExtractFlags flags)`
  - `strv_split` (function, line 449) `char** strv_split(const char *s, const char *separators)`
  - `strv_split_and_extend_full` (function, line 458) `int strv_split_and_extend_full(char ***t, const char *s, const char *separators, bool filter_dupl...`
  - `strv_split_and_extend` (function, line 476) `int strv_split_and_extend(char ***t, const char *s, const char *separators, bool filter_duplicates)`
  - `strv_split_colon_pairs` (function, line 480) `int strv_split_colon_pairs(char ***t, const char *s)`
  - `strv_join_full` (function, line 532) `char* strv_join_full(char * const *l, const char *separator, const char *prefix, bool escape_sepa...`
  - `STRV_FOREACH` (function, line 546) `STRV_FOREACH(s, l)`
  - `STRV_FOREACH` (function, line 560) `STRV_FOREACH(s, l)`
  - `strv_push_with_size` (function, line 584) `int strv_push_with_size(char ***l, size_t *n, char *value)`
  - `strv_push_pair` (function, line 614) `int strv_push_pair(char ***l, char *a, char *b)`
  - `strv_insert` (function, line 642) `int strv_insert(char ***l, size_t position, char *value)`
  - `strv_consume_with_size` (function, line 673) `int strv_consume_with_size(char ***l, size_t *n, char *value)`
  - `strv_consume_pair` (function, line 683) `int strv_consume_pair(char ***l, char *a, char *b)`
  - `strv_consume_prepend` (function, line 695) `int strv_consume_prepend(char ***l, char *value)`
  - `strv_prepend` (function, line 705) `int strv_prepend(char ***l, const char *value)`
  - `strv_extend_with_size` (function, line 718) `int strv_extend_with_size(char ***l, size_t *n, const char *value)`
  - `strv_extend_many_internal` (function, line 731) `int strv_extend_many_internal(char ***l, const char *value, ...)`
  - `strv_uniq` (function, line 791) `char** strv_uniq(char **l)`
  - `strv_is_uniq` (function, line 801) `bool strv_is_uniq(char * const *l)`
  - `strv_remove` (function, line 809) `char** strv_remove(char **l, const char *s)`
  - `strv_overlap` (function, line 830) `bool strv_overlap(char * const *a, char * const *b)`
  - `str_compare` (function, line 838) `static int str_compare(char * const *a, char * const *b)`
  - `strv_sort` (function, line 842) `char** strv_sort(char **l)`
  - `strv_sort_uniq` (function, line 847) `char** strv_sort_uniq(char **l)`
  - `strv_compare` (function, line 862) `int strv_compare(char * const *a, char * const *b)`
  - `strv_equal_ignore_order` (function, line 884) `bool strv_equal_ignore_order(char * const *a, char * const *b)`
  - `strv_print_full` (function, line 904) `void strv_print_full(char * const *l, const char *prefix)`
  - `strv_extendf_with_size` (function, line 909) `int strv_extendf_with_size(char ***l, size_t *n, const char *format, ...)`
  - `strv_extend_joined_with_size_sentinel` (function, line 924) `int strv_extend_joined_with_size_sentinel(char ***l, size_t *n, ...)`
  - `startswith_strv_internal` (function, line 936) `char* startswith_strv_internal(const char *s, char * const *l)`
  - `STRV_FOREACH` (function, line 937) `STRV_FOREACH(i, l)`
  - `endswith_strv_internal` (function, line 946) `char* endswith_strv_internal(const char *s, char * const *l)`
  - `STRV_FOREACH` (function, line 947) `STRV_FOREACH(i, l)`
  - `strv_reverse` (function, line 956) `char** strv_reverse(char **l)`
  - `strv_shell_escape` (function, line 969) `char** strv_shell_escape(char **l, const char *bad)`
  - `STRV_FOREACH` (function, line 973) `STRV_FOREACH(s, l)`
  - `strv_fnmatch_full` (function, line 986) `bool strv_fnmatch_full(
                char* const* patterns,
                const char *s,
   ...`
  - `strv_skip` (function, line 1010) `char** strv_skip(char **l, size_t n)`
  - `strv_extend_n` (function, line 1024) `int strv_extend_n(char ***l, const char *value, size_t n)`
  - `strv_extend_assignment` (function, line 1064) `int strv_extend_assignment(char ***l, const char *lhs, const char *rhs)`
  - `fputstrv` (function, line 1080) `int fputstrv(FILE *f, char * const *l, const char *separator, bool *space)`
  - `STRV_FOREACH` (function, line 1091) `STRV_FOREACH(s, l)`
  - `string_strv_hashmap_remove` (function, line 1100) `void string_strv_hashmap_remove(Hashmap *h, const char *key, const char *value)`
  - `string_strv_ordered_hashmap_remove` (function, line 1117) `void string_strv_ordered_hashmap_remove(OrderedHashmap *h, const char *key, const char *value)`
  - `string_strv_hashmap_put_internal` (function, line 1121) `static int string_strv_hashmap_put_internal(Hashmap *h, const char *key, const char *value)`
  - `string_strv_hashmap_put` (function, line 1164) `int string_strv_hashmap_put(Hashmap **h, const char *key, const char *value)`
  - `string_strv_ordered_hashmap_put` (function, line 1178) `int string_strv_ordered_hashmap_put(OrderedHashmap **h, const char *key, const char *value)`
  - `strv_rebreak_lines` (function, line 1192) `int strv_rebreak_lines(char **l, size_t width, char ***ret)`
  - `STRV_FOREACH` (function, line 1213) `STRV_FOREACH(i, l)`
  - `strv_filter_prefix` (function, line 1280) `char** strv_filter_prefix(char * const *l, const char *prefix)`
  - `STRV_FOREACH` (function, line 1290) `STRV_FOREACH(i, l)`
  - `STRV_IFNOTNULL` (function, line 220) `* STRV_IFNOTNULL() macro to include possibly NULL strings in * the string list. */ va_copy(aq, ap);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/gunicode.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/sort-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`

## src/basic/strv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strv_copy` (function, line 30) `static inline char** strv_copy(char * const *l)`
  - `strv_extend_strv_concat` (function, line 41) `static inline int strv_extend_strv_concat(char ***a, const char* const *b, const char *suffix)`
  - `strv_extend` (function, line 52) `static inline int strv_extend(char ***l, const char *value)`
  - `strv_push` (function, line 67) `static inline int strv_push(char ***l, char *value)`
  - `strv_push_prepend` (function, line 74) `static inline int strv_push_prepend(char ***l, char *value)`
  - `strv_consume` (function, line 79) `static inline int strv_consume(char ***l, char *value)`
  - `strv_equal` (function, line 91) `static inline bool strv_equal(char * const *a, char * const *b)`
  - `STRV_IFNOTNULL` (function, line 103) `static inline const char* STRV_IFNOTNULL(const char *x)`
  - `strv_isempty` (function, line 107) `static inline bool strv_isempty(char * const *l)`
  - `strv_join` (function, line 126) `static inline char *strv_join(char * const *l, const char *separator)`
  - `strv_print` (function, line 154) `static inline void strv_print(char * const *l)`
  - `strv_fnmatch` (function, line 196) `static inline bool strv_fnmatch(char* const* patterns, const char *s)`
  - `strv_fnmatch_or_empty` (function, line 199) `static inline bool strv_fnmatch_or_empty(char* const* patterns, const char *s, int flags)`
  - `strv_free` (function, line 19) `char** strv_free(char **l);`
  - `strv_free_erase` (function, line 23) `char** strv_free_erase(char **l);`
  - `strv_free_many` (function, line 27) `void strv_free_many(char ***strvs, size_t n) _nonnull_if_nonzero_(1, 2);`
  - `strv_copy_n` (function, line 29) `char** strv_copy_n(char * const *l, size_t n);`
  - `strv_copy_unless_empty` (function, line 33) `int strv_copy_unless_empty(char * const *l, char ***ret);`
  - `strv_extend_strv` (function, line 37) `int strv_extend_strv(char ***a, char * const *b, bool filter_duplicates);`
  - `strv_extend_strv_consume` (function, line 38) `int strv_extend_strv_consume(char ***a, char **b, bool filter_duplicates);`
  - `strv_extend_strv_biconcat` (function, line 40) `int strv_extend_strv_biconcat(char ***a, const char *prefix, const char* const *b, const char *suffix);`
  - `strv_prepend` (function, line 45) `int strv_prepend(char ***l, const char *value);`
  - `O` (function, line 49) `* a bit of time and reduces the complexity of appending from O(n²) to O(n). */ int strv_extend_with_size(char ***l, size_t *n, const char *value);`
  - `strv_extend_many_internal` (function, line 56) `int strv_extend_many_internal(char ***l, const char *value, ...);`
  - `strv_extendf_with_size` (function, line 59) `int strv_extendf_with_size(char ***l, size_t *n, const char *format, ...) _printf_(3,4);`
  - `strv_push_with_size` (function, line 66) `int strv_push_with_size(char ***l, size_t *n, char *value);`
  - `strv_push_pair` (function, line 70) `int strv_push_pair(char ***l, char *a, char *b);`
  - `strv_insert` (function, line 72) `int strv_insert(char ***l, size_t position, char *value);`
  - `strv_consume_with_size` (function, line 78) `int strv_consume_with_size(char ***l, size_t *n, char *value);`
  - `strv_consume_pair` (function, line 83) `int strv_consume_pair(char ***l, char *a, char *b);`
  - `strv_consume_prepend` (function, line 84) `int strv_consume_prepend(char ***l, char *value);`
  - `strv_remove` (function, line 86) `char** strv_remove(char **l, const char *s);`
  - `strv_uniq` (function, line 87) `char** strv_uniq(char **l);`
  - `strv_new_ap` (function, line 98) `char** strv_new_ap(const char *x, va_list ap);`
  - `strv_split_full` (function, line 111) `int strv_split_full(char ***t, const char *s, const char *separators, ExtractFlags flags);`
  - `strv_split` (function, line 112) `char** strv_split(const char *s, const char *separators);`
  - `strv_split_and_extend_full` (function, line 114) `int strv_split_and_extend_full(char ***t, const char *s, const char *separators, bool filter_duplicates, ExtractFlags flags);`
  - `strv_split_and_extend` (function, line 115) `int strv_split_and_extend(char ***t, const char *s, const char *separators, bool filter_duplicates);`
  - `strv_split_newlines_full` (function, line 117) `int strv_split_newlines_full(char ***ret, const char *s, ExtractFlags flags);`
  - `strv_split_newlines` (function, line 118) `char** strv_split_newlines(const char *s);`
  - `strv_split_colon_pairs` (function, line 123) `int strv_split_colon_pairs(char ***t, const char *s);`
  - `strv_join_full` (function, line 125) `char* strv_join_full(char * const *l, const char *separator, const char *prefix, bool escape_separator);`
  - `strv_sort_uniq` (function, line 152) `char** strv_sort_uniq(char **l);`
  - `strv_print_full` (function, line 153) `void strv_print_full(char * const *l, const char *prefix);`
  - `startswith_strv_internal` (function, line 158) `char* startswith_strv_internal(const char *s, char * const *l);`
  - `strv_contains` (function, line 174) `_x && strv_contains(STRV_MAKE(__VA_ARGS__), _x);`
  - `strv_contains_case` (function, line 181) `_x && strv_contains_case(STRV_MAKE(__VA_ARGS__), _x);`
  - `strv_shell_escape` (function, line 193) `char** strv_shell_escape(char **l, const char *bad);`
  - `strv_fnmatch_full` (function, line 195) `bool strv_fnmatch_full(char* const* patterns, const char *s, int flags, size_t *ret_matched_pos);`
  - `strv_skip` (function, line 205) `char** strv_skip(char **l, size_t n);`
  - `strv_extend_n` (function, line 207) `int strv_extend_n(char ***l, const char *value, size_t n);`
  - `strv_extend_assignment` (function, line 209) `int strv_extend_assignment(char ***l, const char *lhs, const char *rhs);`
  - `fputstrv` (function, line 211) `int fputstrv(FILE *f, char * const *l, const char *separator, bool *space);`
  - `string_strv_ordered_hashmap_remove` (function, line 217) `void string_strv_ordered_hashmap_remove(OrderedHashmap *h, const char *key, const char *value);`
  - `string_strv_hashmap_put` (function, line 218) `int string_strv_hashmap_put(Hashmap **h, const char *key, const char *value);`
  - `string_strv_ordered_hashmap_put` (function, line 219) `int string_strv_ordered_hashmap_put(OrderedHashmap **h, const char *key, const char *value);`
  - `strv_rebreak_lines` (function, line 221) `int strv_rebreak_lines(char **l, size_t width, char ***ret);`
  - `strv_filter_prefix` (function, line 223) `char** strv_filter_prefix(char * const *l, const char *prefix);`
  - `strv_empty` (variable, line 227) `extern const char* const strv_empty[1];`
  - `strv_contains` (macro, line 16) `#define strv_contains(l, s)`
  - `strv_contains_case` (macro, line 17) `#define strv_contains_case(l, s)`
  - `_cleanup_strv_free_` (macro, line 21) `#define _cleanup_strv_free_`
  - `_cleanup_strv_free_erase_` (macro, line 25) `#define _cleanup_strv_free_erase_`
  - `strv_extend_many` (macro, line 57) `#define strv_extend_many(l, ...)`
  - `strv_extendf` (macro, line 60) `#define strv_extendf(l, ...)`
  - `strv_extend_joined_with_size` (macro, line 63) `#define strv_extend_joined_with_size(l, n, ...)`
  - `strv_extend_joined` (macro, line 64) `#define strv_extend_joined(l, ...)`
  - `strv_new` (macro, line 99) `#define strv_new(...)`
  - `STRV_IGNORE` (macro, line 101) `#define STRV_IGNORE`
  - `_STRV_FOREACH_BACKWARDS` (macro, line 132) `#define _STRV_FOREACH_BACKWARDS(s, l, h, i)`
  - `STRV_FOREACH_BACKWARDS` (macro, line 140) `#define STRV_FOREACH_BACKWARDS(s, l)`
  - `_STRV_FOREACH_PAIR` (macro, line 143) `#define _STRV_FOREACH_PAIR(x, y, l, i)`
  - `STRV_FOREACH_PAIR` (macro, line 148) `#define STRV_FOREACH_PAIR(x, y, l)`
  - `startswith_strv` (macro, line 159) `#define startswith_strv(s, l)`
  - `STARTSWITH_SET` (macro, line 161) `#define STARTSWITH_SET(p, ...)`
  - `endswith_strv` (macro, line 165) `#define endswith_strv(s, l)`
  - `ENDSWITH_SET` (macro, line 167) `#define ENDSWITH_SET(p, ...)`
  - `STR_IN_SET` (macro, line 170) `#define STR_IN_SET(x, ...)`
  - `STRPTR_IN_SET` (macro, line 171) `#define STRPTR_IN_SET(x, ...)`
  - `STRCASE_IN_SET` (macro, line 177) `#define STRCASE_IN_SET(x, ...)`
  - `STRCASEPTR_IN_SET` (macro, line 178) `#define STRCASEPTR_IN_SET(x, ...)`
  - `_FOREACH_STRING` (macro, line 184) `#define _FOREACH_STRING(uniq, x, y, ...)`
  - `FOREACH_STRING` (macro, line 189) `#define FOREACH_STRING(x, y, ...)`
  - `strv_free_and_replace` (macro, line 213) `#define strv_free_and_replace(a, b)`
  - `STRV_EMPTY` (macro, line 229) `#define STRV_EMPTY`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/strv-fundamental.h`
- Imported by: `src/analyze/analyze-architectures.c`, `src/analyze/analyze-calendar.c`, `src/analyze/analyze-cat-config.c`, `src/analyze/analyze-chid.c`, `src/analyze/analyze-condition.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-dump.c`, `src/analyze/analyze-exit-status.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-filesystems.c`, `src/analyze/analyze-inspect-elf.c`, `src/analyze/analyze-malloc.c`, `src/analyze/analyze-nvpcrs.c`, `src/analyze/analyze-pcrs.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-syscall-filter.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-timespan.c`, `src/analyze/analyze-timestamp.c`, `src/analyze/analyze-unit-files.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-paths.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze-verify.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/backlight/backlight.c`, `src/basic/ansi-color.c`, `src/basic/argv-util.c`, `src/basic/capability-list.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/conf-files.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/escape.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/glob-util.c`, `src/basic/glyph-util.c`, `src/basic/hash-funcs.c`, `src/basic/hashmap.c`, `src/basic/hostname-util.c`, `src/basic/hostname-util.h`, `src/basic/locale-util.c`, `src/basic/log-context.c`, `src/basic/log.c`, `src/basic/mountpoint-util.c`, `src/basic/nulstr-util.c`, `src/basic/ordered-set.c`, `src/basic/os-util.c`, `src/basic/parse-util.c`, `src/basic/path-util.c`, `src/basic/proc-cmdline.c`, `src/basic/process-util.c`, `src/basic/psi-util.c`, `src/basic/rlimit-util.c`, `src/basic/socket-util.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/user-util.c`, `src/basic/virt.c`, `src/basic/xattr-util.c`, `src/binfmt/binfmt.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-unlink.c`, `src/bootctl/bootctl.c`, `src/bootctl/bootspec-util.c`, `src/busctl/busctl.c`, `src/busctl/test-busctl-introspect.c`, `src/cgls/cgls.c`, `src/core/apparmor-setup.c`, `src/core/bpf-firewall.c`, `src/core/cgroup.c`, `src/core/dbus-cgroup.c`, `src/core/dbus-execute.c`, `src/core/dbus-job.c`, `src/core/dbus-manager.c`, `src/core/dbus-service.c`, `src/core/dbus-socket.c`, `src/core/dbus-timer.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/execute-serialize.c`, `src/core/execute.c`, `src/core/import-creds.c`, `src/core/ipe-setup.c`, `src/core/job.c`, `src/core/kmod-setup.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-dump.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/namespace.c`, `src/core/path.c`, `src/core/scope.c`, `src/core/selinux-access.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/taint.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-password.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-keyfile.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-tpm2.c`, `src/cryptsetup/cryptsetup.c`, `src/debug-generator/debug-generator.c`, `src/delta/delta.c`, `src/dissect/dissect.c`, `src/environment-d-generator/environment-d-generator.c`, `src/escape/escape-tool.c`, `src/firstboot/firstboot.c`, `src/fstab-generator/fstab-generator.c`, `src/fuzz/fuzz-bootspec.c`, `src/fuzz/fuzz-env-file.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/home-util.c`, `src/home/homectl-fido2.c`, `src/home/homectl-pkcs11.c`, `src/home/homectl-recovery-key.c`, `src/home/homectl.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homed-varlink.c`, `src/home/homework-cifs.c`, `src/home/homework-fido2.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-password-cache.h`, `src/home/homework-pkcs11.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-password-quality.c`, `src/home/user-record-util.c`, `src/hostname/hostnamed.c`, `src/id128/id128.c`, `src/import/importctl.c`, `src/import/importd.c`, `src/import/pull-common.c`, `src/import/pull-job.c`, `src/import/pull-oci.c`, `src/journal-remote/journal-header-util.c`, `src/journal-remote/journal-remote-main.c`, `src/journal-remote/journal-upload.c`, `src/journal-remote/microhttpd-util.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journalctl.c`, `src/journal/journald-client.c`, `src/journal/journald-manager.c`, `src/kernel-install/kernel-install.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-internal.c`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp6-client.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/libsystemd-network/test-ndisc-rs.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd-network/test-sd-dhcp-lease.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-address.c`, `src/libsystemd/sd-bus/test-bus-objects.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-enumerator.c`, `src/libsystemd/sd-device/device-filter.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/device-util.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-dump.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-login/test-sd-login.c`, `src/libsystemd/sd-netlink/netlink-message.c`, `src/libsystemd/sd-netlink/netlink-util.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-network/network-util.c`, `src/libsystemd/sd-network/sd-network.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localectl.c`, `src/locale/localed-util.c`, `src/locale/localed.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/pam_systemd_loadkey.c`, `src/login/user-runtime-dir.c`, `src/machine/image-dbus.c`, `src/machine/machine-dbus.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined-varlink.c`, `src/measure/measure-tool.c`, `src/modules-load/modules-load.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/network/generator/network-generator.c`, `src/network/netdev/hsr.c`, `src/network/netdev/netdev.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-description.c`, `src/network/networkctl-dump-util.c`, `src/network/networkctl-link-info.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-misc.c`, `src/network/networkctl-status-link.c`, `src/network/networkctl-status-system.c`, `src/network/networkctl-util.c`, `src/network/networkd-address.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-dhcp-prefix-delegation.c`, `src/network/networkd-dhcp-server.c`, `src/network/networkd-dhcp4.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-json.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-link.c`, `src/network/networkd-lldp-rx.c`, `src/network/networkd-lldp-tx.c`, `src/network/networkd-manager.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-network-bus.c`, `src/network/networkd-network.c`, `src/network/networkd-ntp.c`, `src/network/networkd-radv.c`, `src/network/networkd-state-file.c`, `src/network/networkd-wwan-bus.c`, `src/network/networkd.c`, `src/network/tc/fq-codel.c`, `src/network/tc/fq.c`, `src/network/tc/netem.c`, `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`, `src/network/test-network.c`, `src/network/test-networkd-conf.c`, `src/network/wait-online/wait-online-link.c`, `src/network/wait-online/wait-online-manager.c`, `src/network/wait-online/wait-online.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-cgroup.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-network.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-seccomp.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/nss-systemd.c`, `src/nss-systemd/userdb-glue.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/portable/portabled-bus.c`, `src/portable/portabled-image-bus.c`, `src/pstore/pstore.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolvconf-compat.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-delegate-bus.c`, `src/resolve/resolved-dns-delegate.c`, `src/resolve/resolved-dns-trust-anchor.c`, `src/resolve/resolved-dnssd-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/resolved-link.c`, `src/resolve/resolved-resolv-conf.c`, `src/resolve/test-dns-answer.c`, `src/resolve/test-dns-packet.c`, `src/resolve/test-dns-search-domain.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/run-generator/run-generator.c`, `src/run/run.c`, `src/shared/acl-util.c`, `src/shared/ask-password-api.c`, `src/shared/blockdev-list.c`, `src/shared/boot-entry.c`, `src/shared/bootspec.c`, `src/shared/bus-map-properties.c`, `src/shared/bus-object.c`, `src/shared/bus-polkit.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/calendarspec.c`, `src/shared/chown-recursive.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/cryptsetup-fido2.c`, `src/shared/cryptsetup-tpm2.c`, `src/shared/cryptsetup-util.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dns-configuration.c`, `src/shared/dns-domain.c`, `src/shared/dns-rr.c`, `src/shared/dropin.c`, `src/shared/edit-util.c`, `src/shared/efi-loader.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/extension-util.c`, `src/shared/find-esp.c`, `src/shared/fork-notify.c`, `src/shared/format-table.c`, `src/shared/fstab-util.c`, `src/shared/group-record.c`, `src/shared/hwdb-util.c`, `src/shared/image-policy.c`, `src/shared/install.c`, `src/shared/journal-importer.c`, `src/shared/journal-util.c`, `src/shared/kbd-util.c`, `src/shared/libcrypt-util.c`, `src/shared/libfido2-util.c`, `src/shared/locale-setup.c`, `src/shared/logs-show.c`, `src/shared/machine-bind-user.c`, `src/shared/machine-id-setup.c`, `src/shared/mkfs-util.c`, `src/shared/module-util.c`, `src/shared/mount-setup.c`, `src/shared/mount-util.c`, `src/shared/net-condition.c`, `src/shared/netif-util.c`, `src/shared/notify-recv.c`, `src/shared/nsflags.c`, `src/shared/openssl-util.c`, `src/shared/options.c`, `src/shared/options.h`, `src/shared/osc-context.c`, `src/shared/pager.c`, `src/shared/password-quality-util-passwdqc.c`, `src/shared/password-quality-util-pwquality.c`, `src/shared/pcrextend-util.c`, `src/shared/pkcs11-util.c`, `src/shared/portable-util.c`, `src/shared/pretty-print.c`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/qrcode-util.c`, `src/shared/seccomp-util.c`, `src/shared/securebits-util.c`, `src/shared/serialize.c`, `src/shared/sleep-config.c`, `src/shared/specifier.c`, `src/shared/swtpm-util.c`, `src/shared/tests.c`, `src/shared/tpm2-util.c`, `src/shared/udev-util.c`, `src/shared/unit-file.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/userdb.c`, `src/shared/varlink-io.systemd.service.c`, `src/shared/vconsole-util.c`, `src/shared/verbs.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shared/web-util.c`, `src/sleep/sleep.c`, `src/socket-activate/socket-activate.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-proxy.c`, `src/storagetm/storagetm.c`, `src/sysctl/sysctl.c`, `src/sysext/sysext.c`, `src/system-update-generator/system-update-generator.c`, `src/systemctl/fuzz-systemctl-parse-argv.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-machines.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-util.c`, `src/systemctl/systemctl-whoami.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-ask-password-api.c`, `src/test/test-bpf-devices.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-bpf-restrict-fs.c`, `src/test/test-bus-unit-util.c`, `src/test/test-capability-list.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-core-unit.c`, `src/test/test-daemon.c`, `src/test/test-display-quota.c`, `src/test/test-ellipsize.c`, `src/test/test-engine.c`, `src/test/test-env-file.c`, `src/test/test-env-util.c`, `src/test/test-exec-util.c`, `src/test/test-execute.c`, `src/test/test-execve.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-fstab-util.c`, `src/test/test-getopt.c`, `src/test/test-glob-util.c`, `src/test/test-gpt.c`, `src/test/test-hashmap-plain.c`, `src/test/test-in-addr-util.c`, `src/test/test-kbd-util.c`, `src/test/test-libcrypt-util.c`, `src/test/test-load-fragment.c`, `src/test/test-locale-util.c`, `src/test/test-log.c`, `src/test/test-loop-block.c`, `src/test/test-mount-util.c`, `src/test/test-notify-recv.c`, `src/test/test-nss-hosts.c`, `src/test/test-nss-users.c`, `src/test/test-nulstr-util.c`, `src/test/test-options.c`, `src/test/test-ordered-set.c`, `src/test/test-os-util.c`, `src/test/test-path-lookup.c`, `src/test/test-path-util.c`, `src/test/test-path.c`, `src/test/test-printf.c`, `src/test/test-proc-cmdline.c`, `src/test/test-process-util.c`, `src/test/test-recurse-dir.c`, `src/test/test-sd-path.c`, `src/test/test-secure-bits.c`, `src/test/test-serialize.c`, `src/test/test-set.c`, `src/test/test-sleep-config.c`, `src/test/test-socket-bind.c`, `src/test/test-specifier.c`, `src/test/test-stat-util.c`, `src/test/test-static-destruct.c`, `src/test/test-strbuf.c`, `src/test/test-string-util.c`, `src/test/test-strv.c`, `src/test/test-sysctl-util.c`, `src/test/test-terminal-util.c`, `src/test/test-time-util.c`, `src/test/test-unit-file.c`, `src/test/test-utf8.c`, `src/test/test-verbs.c`, `src/test/test-xattr-util.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-manager.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/tpm2-setup/tpm2-setup.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/iocost/iocost.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/test-udev-spawn.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-dissect_image.c`, `src/udev/udev-builtin-kmod.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-builtin.c`, `src/udev/udev-config.c`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/udev/udev-spawn.c`, `src/udev/udev-varlink.c`, `src/udev/udevadm-cat.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-test.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-util.c`, `src/udev/udevadm-verify.c`, `src/udev/udevadm-wait.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`, `src/validatefs/validatefs.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/veritysetup/veritysetup-generator.c`, `src/veritysetup/veritysetup.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-condition.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/strxcpyx.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strnpcpy_full` (function, line 19) `size_t strnpcpy_full(char **dest, size_t size, const char *src, size_t len, bool *ret_truncated)`
  - `strpcpy_full` (function, line 48) `size_t strpcpy_full(char **dest, size_t size, const char *src, bool *ret_truncated)`
  - `strpcpyf_full` (function, line 55) `size_t strpcpyf_full(char **dest, size_t size, bool *ret_truncated, const char *src, ...)`
  - `strpcpyl_full` (function, line 81) `size_t strpcpyl_full(char **dest, size_t size, bool *ret_truncated, const char *src, ...)`
  - `strnscpy_full` (function, line 103) `size_t strnscpy_full(char *dest, size_t size, const char *src, size_t len, bool *ret_truncated)`
  - `strscpy_full` (function, line 113) `size_t strscpy_full(char *dest, size_t size, const char *src, bool *ret_truncated)`
  - `strscpyl_full` (function, line 120) `size_t strscpyl_full(char *dest, size_t size, bool *ret_truncated, const char *src, ...)`
- Depends on: `src/basic/strxcpyx.h`, `src/include/musl/stdio.h`, `src/include/musl/string.h`

## src/basic/strxcpyx.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strnpcpy` (function, line 7) `static inline size_t strnpcpy(char **dest, size_t size, const char *src, size_t len)`
  - `strpcpy` (function, line 11) `static inline size_t strpcpy(char **dest, size_t size, const char *src)`
  - `strnscpy` (function, line 21) `static inline size_t strnscpy(char *dest, size_t size, const char *src, size_t len)`
  - `strscpy` (function, line 25) `static inline size_t strscpy(char *dest, size_t size, const char *src)`
  - `strnpcpy_full` (function, line 6) `size_t strnpcpy_full(char **dest, size_t size, const char *src, size_t len, bool *ret_truncated);`
  - `strpcpy_full` (function, line 10) `size_t strpcpy_full(char **dest, size_t size, const char *src, bool *ret_truncated);`
  - `strpcpyf_full` (function, line 14) `size_t strpcpyf_full(char **dest, size_t size, bool *ret_truncated, const char *src, ...) _printf_(4, 5);`
  - `strscpy_full` (function, line 24) `size_t strscpy_full(char *dest, size_t size, const char *src, bool *ret_truncated);`
  - `strpcpyf` (macro, line 15) `#define strpcpyf(dest, size, src, ...)`
  - `strpcpyl` (macro, line 18) `#define strpcpyl(dest, size, src, ...)`
  - `strscpyl` (macro, line 29) `#define strscpyl(dest, size, src, ...)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/strxcpyx.c`, `src/core/exec-invoke.c`, `src/core/manager.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-event/sd-event.c`, `src/network/networkctl-link-info.c`, `src/shared/ethtool-util.c`, `src/shared/format-table.c`, `src/test/test-strxcpyx.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin-blkid.c`, `src/udev/udev-builtin-keyboard.c`, `src/udev/udev-builtin-usb_id.c`, `src/udev/udev-ctrl.c`, `src/udev/udev-format.c`, `src/udev/udev-rules.c`

## src/basic/sync-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fsync_directory_of_file` (function, line 16) `int fsync_directory_of_file(int fd)`
  - `fsync_full` (function, line 73) `int fsync_full(int fd)`
  - `fsync_path_at` (function, line 89) `int fsync_path_at(int at_fd, const char *path)`
  - `fsync_parent_at` (function, line 113) `int fsync_parent_at(int at_fd, const char *path)`
  - `fsync_path_and_parent_at` (function, line 134) `int fsync_path_and_parent_at(int at_fd, const char *path)`
  - `syncfs_path` (function, line 150) `int syncfs_path(int at_fd, const char *path)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/sync-util.h`, `src/include/override/fcntl.h`

## src/basic/sync-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fsync_directory_of_file` (function, line 6) `int fsync_directory_of_file(int fd);`
  - `fsync_full` (function, line 7) `int fsync_full(int fd);`
  - `fsync_path_at` (function, line 9) `int fsync_path_at(int at_fd, const char *path);`
  - `fsync_parent_at` (function, line 10) `int fsync_parent_at(int at_fd, const char *path);`
  - `fsync_path_and_parent_at` (function, line 11) `int fsync_path_and_parent_at(int at_fd, const char *path);`
  - `syncfs_path` (function, line 13) `int syncfs_path(int at_fd, const char *path);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/fileio.c`, `src/basic/sync-util.c`, `src/basic/tmpfile-util.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-util.c`, `src/home/homed-manager.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/import/pull-job.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/shared/copy.c`, `src/shared/install-file.c`, `src/shared/machine-id-setup.c`, `src/shared/tpm2-util.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysusers/sysusers.c`, `src/test/test-fs-util.c`, `src/vmspawn/vmspawn.c`

## src/basic/sysctl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sysctl_normalize` (function, line 16) `char* sysctl_normalize(char *s)`
  - `shadow_update` (function, line 45) `static int shadow_update(Hashmap **shadow, const char *property, const char *value)`
  - `sysctl_write_full` (function, line 78) `int sysctl_write_full(const char *property, const char *value, Hashmap **shadow)`
  - `sysctl_writef` (function, line 100) `int sysctl_writef(const char *property, const char *format, ...)`
  - `af_to_sysctl_dir` (function, line 115) `static const char* af_to_sysctl_dir(int af)`
  - `sysctl_write_ip_property` (function, line 122) `int sysctl_write_ip_property(int af, const char *ifname, const char *property, const char *value,...`
  - `sysctl_write_ip_property_boolean` (function, line 142) `int sysctl_write_ip_property_boolean(int af, const char *ifname, const char *property, bool value...`
  - `sysctl_write_ip_neighbor_property` (function, line 146) `int sysctl_write_ip_neighbor_property(int af, const char *ifname, const char *property, const cha...`
  - `sysctl_write_ip_neighbor_property_uint32` (function, line 166) `int sysctl_write_ip_neighbor_property_uint32(int af, const char *ifname, const char *property, ui...`
  - `sysctl_read` (function, line 172) `int sysctl_read(const char *property, char **ret)`
  - `sysctl_read_ip_property` (function, line 193) `int sysctl_read_ip_property(int af, const char *ifname, const char *property, char **ret)`
  - `sysctl_read_ip_property_int` (function, line 212) `int sysctl_read_ip_property_int(int af, const char *ifname, const char *property, int *ret)`
  - `sysctl_read_ip_property_uint32` (function, line 225) `int sysctl_read_ip_property_uint32(int af, const char *ifname, const char *property, uint32_t *ret)`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/fileio.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/sysctl-util.h`, `src/include/musl/stdio.h`

## src/basic/sysctl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sysctl_write` (function, line 12) `static inline int sysctl_write(const char *property, const char *value)`
  - `sysctl_normalize` (function, line 8) `char* sysctl_normalize(char *s);`
  - `sysctl_read` (function, line 9) `int sysctl_read(const char *property, char **ret);`
  - `sysctl_write_full` (function, line 10) `int sysctl_write_full(const char *property, const char *value, Hashmap **shadow);`
  - `sysctl_writef` (function, line 11) `int sysctl_writef(const char *property, const char *format, ...) _printf_(2, 3);`
  - `sysctl_read_ip_property` (function, line 16) `int sysctl_read_ip_property(int af, const char *ifname, const char *property, char **ret);`
  - `sysctl_read_ip_property_int` (function, line 17) `int sysctl_read_ip_property_int(int af, const char *ifname, const char *property, int *ret);`
  - `sysctl_read_ip_property_uint32` (function, line 18) `int sysctl_read_ip_property_uint32(int af, const char *ifname, const char *property, uint32_t *ret);`
  - `sysctl_write_ip_property` (function, line 19) `int sysctl_write_ip_property(int af, const char *ifname, const char *property, const char *value, Hashmap **shadow);`
  - `sysctl_write_ip_property_boolean` (function, line 20) `int sysctl_write_ip_property_boolean(int af, const char *ifname, const char *property, bool value, Hashmap **shadow);`
  - `sysctl_write_ip_neighbor_property` (function, line 22) `int sysctl_write_ip_neighbor_property(int af, const char *ifname, const char *property, const char *value, Hashmap **shadow);`
  - `sysctl_write_ip_neighbor_property_uint32` (function, line 23) `int sysctl_write_ip_neighbor_property_uint32(int af, const char *ifname, const char *property, uint32_t value, Hashmap **shadow);`
  - `DEFINE_SYSCTL_WRITE_IP_PROPERTY` (macro, line 25) `#define DEFINE_SYSCTL_WRITE_IP_PROPERTY(name, type, format)`
- Depends on: `src/basic/basic-forward.h`, `src/basic/stdio-util.h`
- Imported by: `src/basic/socket-util.c`, `src/basic/sysctl-util.c`, `src/core/main.c`, `src/core/manager.c`, `src/network/networkd-ipv6ll.c`, `src/network/networkd-ndisc.c`, `src/network/networkd-route-util.c`, `src/network/networkd-sysctl.c`, `src/nspawn/nspawn.c`, `src/shared/printk-util.c`, `src/sysctl/sysctl.c`, `src/test/test-execute.c`, `src/test/test-local-addresses.c`, `src/test/test-sysctl-util.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-rules.c`

## src/basic/syslog-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `syslog_parse_priority` (function, line 15) `int syslog_parse_priority(const char **p, int *priority, bool with_facility)`
  - `log_facility_unshifted_is_valid` (function, line 84) `bool log_facility_unshifted_is_valid(int facility)`
  - `log_level_is_valid` (function, line 101) `bool log_level_is_valid(int level)`
  - `log_namespace_name_valid` (function, line 109) `bool log_namespace_name_valid(const char *s)`
  - `LOG_NAMESPACE_MAX` (macro, line 107) `#define LOG_NAMESPACE_MAX`
- Depends on: `src/basic/glob-util.h`, `src/basic/hexdecoct.h`, `src/basic/path-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/syslog-util.h`, `src/basic/unit-name.h`, `src/systemd/sd-id128.h`

## src/basic/syslog-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `log_facility_unshifted_is_valid` (function, line 7) `bool log_facility_unshifted_is_valid(int faciliy);`
  - `log_level_is_valid` (function, line 10) `bool log_level_is_valid(int level);`
  - `syslog_parse_priority` (function, line 12) `int syslog_parse_priority(const char **p, int *priority, bool with_facility);`
  - `log_namespace_name_valid` (function, line 14) `bool log_namespace_name_valid(const char *s);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/env-util.c`, `src/basic/log.c`, `src/basic/syslog-util.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/execute.c`, `src/core/load-fragment.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/import/importd.c`, `src/journal/cat.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl.c`, `src/journal/journald-config.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-stream.c`, `src/journal/journald-syslog.c`, `src/journal/test-journald-syslog.c`, `src/libsystemd/sd-journal/journal-send.h`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-json/json-util.c`, `src/shared/bus-log-control-api.c`, `src/shared/bus-unit-util.c`, `src/shared/conf-parser.c`, `src/shared/verb-log-control.c`, `src/udev/udev-config.c`, `src/udev/udev-manager-ctrl.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-control.c`

## src/basic/terminal-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CursorPositionContext` (struct, line 1904)
  - `BackgroundColorContext` (struct, line 2143)
  - `CompletionResult` (enum, line 227)
  - `CursorPositionState` (enum, line 1897)
  - `BackgroundColorState` (enum, line 2127)
  - `state` (type_alias, line 1903) `typedef struct CursorPositionContext { CursorPositionState state;`
  - `state` (type_alias, line 2142) `typedef struct BackgroundColorContext { BackgroundColorState state;`
  - `isatty_safe` (function, line 56) `bool isatty_safe(int fd)`
  - `chvt` (function, line 74) `int chvt(int vt)`
  - `read_one_char` (function, line 99) `int read_one_char(FILE *f, char *ret, usec_t t, bool echo, bool *need_nl)`
  - `ask_char` (function, line 176) `int ask_char(char *ret, const char *replies, const char *fmt, ...)`
  - `pick_completion` (function, line 237) `static CompletionResult pick_completion(const char *string, char *const*completions, char **ret)`
  - `STRV_FOREACH` (function, line 243) `STRV_FOREACH(c, completions)`
  - `clear_by_backspace` (function, line 278) `static void clear_by_backspace(size_t n)`
  - `ask_string_full` (function, line 284) `int ask_string_full(
                char **ret,
                GetCompletionsCallback get_compl...`
  - `any_key_to_proceed` (function, line 473) `bool any_key_to_proceed(void)`
  - `widest_list_element` (function, line 495) `static size_t widest_list_element(char *const*l)`
  - `show_menu` (function, line 506) `int show_menu(char **x,
              size_t n_columns,
              size_t column_width,
      ...`
  - `open_terminal` (function, line 594) `int open_terminal(const char *name, int mode)`
  - `acquire_terminal` (function, line 628) `int acquire_terminal(
                const char *name,
                AcquireTerminalFlags flag...`
  - `FOREACH_INOTIFY_EVENT` (function, line 752) `FOREACH_INOTIFY_EVENT(e, buffer, l)`
  - `release_terminal` (function, line 771) `int release_terminal(void)`
  - `terminal_new_session` (function, line 791) `int terminal_new_session(void)`
  - `terminal_detach_session` (function, line 807) `void terminal_detach_session(void)`
  - `terminal_vhangup_fd` (function, line 812) `int terminal_vhangup_fd(int fd)`
  - `terminal_vhangup` (function, line 817) `int terminal_vhangup(const char *tty)`
  - `vt_disallocate` (function, line 829) `int vt_disallocate(const char *tty_path)`
  - `vt_default_utf8` (function, line 864) `static int vt_default_utf8(void)`
  - `vt_reset_keyboard` (function, line 877) `static int vt_reset_keyboard(int fd)`
  - `terminal_reset_ioctl` (function, line 891) `static int terminal_reset_ioctl(int fd, bool switch_to_text)`
  - `terminal_reset_ansi_seq` (function, line 959) `int terminal_reset_ansi_seq(int fd)`
  - `reset_dev_console_fd` (function, line 992) `void reset_dev_console_fd(int fd, bool switch_to_text)`
  - `lock_dev_console` (function, line 1021) `int lock_dev_console(void)`
  - `make_console_stdio` (function, line 1038) `int make_console_stdio(void)`
  - `vtnr_from_tty_raw` (function, line 1065) `static int vtnr_from_tty_raw(const char *tty, unsigned *ret)`
  - `vtnr_from_tty` (function, line 1077) `int vtnr_from_tty(const char *tty)`
  - `tty_is_vc` (function, line 1092) `bool tty_is_vc(const char *tty)`
  - `tty_is_console` (function, line 1103) `bool tty_is_console(const char *tty)`
  - `resolve_dev_console` (function, line 1109) `int resolve_dev_console(char **ret)`
  - `get_kernel_consoles` (function, line 1170) `int get_kernel_consoles(char ***ret)`
  - `tty_is_vc_resolve` (function, line 1237) `bool tty_is_vc_resolve(const char *tty)`
  - `fd_columns` (function, line 1252) `int fd_columns(int fd)`
  - `getenv_columns` (function, line 1267) `int getenv_columns(void)`
  - `columns` (function, line 1282) `unsigned columns(void)`
  - `fd_lines` (function, line 1300) `int fd_lines(int fd)`
  - `lines` (function, line 1315) `unsigned lines(void)`
  - `terminal_set_size_fd` (function, line 1337) `int terminal_set_size_fd(int fd, const char *ident, unsigned rows, unsigned cols)`
  - `proc_cmdline_tty_size` (function, line 1375) `int proc_cmdline_tty_size(const char *tty, unsigned *ret_rows, unsigned *ret_cols)`
  - `columns_lines_cache_reset` (function, line 1427) `void columns_lines_cache_reset(int signum)`
  - `reset_terminal_feature_caches` (function, line 1432) `void reset_terminal_feature_caches(void)`
  - `on_tty` (function, line 1442) `bool on_tty(void)`
  - `getttyname_malloc` (function, line 1458) `int getttyname_malloc(int fd, char **ret)`
  - `getttyname_harder` (function, line 1475) `int getttyname_harder(int fd, char **ret)`
  - `get_ctty_devnr` (function, line 1490) `int get_ctty_devnr(pid_t pid, dev_t *ret)`
  - `get_ctty` (function, line 1527) `int get_ctty(pid_t pid, dev_t *ret_devnr, char **ret)`
  - `ptsname_malloc` (function, line 1588) `int ptsname_malloc(int fd, char **ret)`
  - `openpt_allocate` (function, line 1611) `int openpt_allocate(int flags, char **ret_peer_path)`
  - `ptsname_namespace` (function, line 1638) `static int ptsname_namespace(int pty, char **ret)`
  - `openpt_allocate_in_namespace` (function, line 1659) `int openpt_allocate_in_namespace(
                const PidRef *pidref,
                int flags...`
  - `on_dev_null` (function, line 1715) `static bool on_dev_null(void)`
  - `getenv_terminal_is_dumb` (function, line 1729) `bool getenv_terminal_is_dumb(void)`
  - `terminal_is_dumb` (function, line 1739) `bool terminal_is_dumb(void)`
  - `dev_console_colors_enabled` (function, line 1746) `bool dev_console_colors_enabled(void)`
  - `vt_restore` (function, line 1770) `int vt_restore(int fd)`
  - `vt_release` (function, line 1800) `int vt_release(int fd, bool restore)`
  - `get_log_colors` (function, line 1819) `void get_log_colors(int priority, const char **on, const char **off, const char **highlight)`
  - `terminal_set_cursor_position` (function, line 1857) `int terminal_set_cursor_position(int fd, unsigned row, unsigned column)`
  - `terminal_verify_same` (function, line 1866) `static int terminal_verify_same(int input_fd, int output_fd)`
  - `scan_cursor_position_response` (function, line 1909) `static int scan_cursor_position_response(
                CursorPositionContext *context,
       ...`
  - `terminal_get_cursor_position` (function, line 1977) `int terminal_get_cursor_position(
                int input_fd,
                int output_fd,
  ...`
  - `terminal_reset_defensive` (function, line 2088) `int terminal_reset_defensive(int fd, TerminalResetFlags flags)`
  - `terminal_reset_defensive_locked` (function, line 2109) `int terminal_reset_defensive_locked(int fd, TerminalResetFlags flags)`
  - `termios_disable_echo` (function, line 2119) `void termios_disable_echo(struct termios *termios)`
  - `scan_background_color_response` (function, line 2149) `static int scan_background_color_response(
                BackgroundColorContext *context,
     ...`
  - `get_default_background_color` (function, line 2272) `int get_default_background_color(double *ret_red, double *ret_green, double *ret_blue)`
  - `terminal_get_size_by_dsr` (function, line 2374) `int terminal_get_size_by_dsr(
                int input_fd,
                int output_fd,
      ...`
  - `scan_text_area_size_response` (function, line 2533) `static int scan_text_area_size_response(
                const char *buf,
                size_t ...`
  - `terminal_get_size_by_csi18` (function, line 2560) `int terminal_get_size_by_csi18(
                int input_fd,
                int output_fd,
    ...`
  - `terminal_fix_size` (function, line 2650) `int terminal_fix_size(int input_fd, int output_fd)`
  - `scan_terminfo_response` (function, line 2701) `static int scan_terminfo_response(
                const char *buf,
                size_t size,
...`
  - `terminal_get_terminfo_by_dcs` (function, line 2740) `int terminal_get_terminfo_by_dcs(int fd, char **ret_name)`
  - `have_terminfo_file` (function, line 2813) `int have_terminfo_file(const char *name)`
  - `query_term_for_tty` (function, line 2832) `int query_term_for_tty(const char *tty, char **ret_term)`
  - `terminal_is_pty_fd` (function, line 2864) `int terminal_is_pty_fd(int fd)`
  - `pty_open_peer` (function, line 2892) `int pty_open_peer(int fd, int mode)`
  - `entirely` (function, line 833) `* it entirely (including the scrollback buffer). */ int ttynr = vtnr_from_tty(tty_path);`
  - `device_path_make_canonical` (function, line 1546) `* Linux device model and hence device_path_make_canonical() doesn't work for them. Let's * assume this is a PTY for a moment, and check if the device node this would then map to in * /dev/pts/ matches`
  - `colors_enabled` (function, line 1755) `* colors_enabled() operates. */ m = parse_systemd_colors();`
  - `CONSOLE_REPLY_WAIT_USEC` (macro, line 48) `#define CONSOLE_REPLY_WAIT_USEC`
  - `DEFAULT_ASK_REFRESH_USEC` (macro, line 174) `#define DEFAULT_ASK_REFRESH_USEC`
  - `CSI18_Q` (macro, line 2528) `#define CSI18_Q`
  - `CSI18_Rp` (macro, line 2529) `#define CSI18_Rp`
  - `CSI18_R0` (macro, line 2530) `#define CSI18_R0`
  - `CSI18_R1` (macro, line 2531) `#define CSI18_R1`
  - `MAX_TERMINFO_LENGTH` (macro, line 2693) `#define MAX_TERMINFO_LENGTH`
  - `DCS_TERMINFO_Q` (macro, line 2695) `#define DCS_TERMINFO_Q`
  - `DCS_TERMINFO_R0` (macro, line 2697) `#define DCS_TERMINFO_R0`
  - `DCS_TERMINFO_R1` (macro, line 2698) `#define DCS_TERMINFO_R1`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/chase.h`, `src/basic/devnum-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/inotify-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/proc-cmdline.h`, `src/basic/process-util.h`, `src/basic/signal-util.h`, `src/basic/socket-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/include/override/signal.h`, `src/include/uapi/linux/hdlc/ioctl.h`

## src/basic/terminal-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TerminalResetFlags` (enum, line 39)
  - `AcquireTerminalFlags` (enum, line 54)
  - `osc_char_is_valid` (function, line 164) `static inline bool osc_char_is_valid(char c)`
  - `vtnr_is_valid` (function, line 172) `static inline bool vtnr_is_valid(unsigned n)`
  - `isatty_safe` (function, line 35) `bool isatty_safe(int fd);`
  - `terminal_reset_ansi_seq` (function, line 37) `int terminal_reset_ansi_seq(int fd);`
  - `terminal_reset_defensive` (function, line 45) `int terminal_reset_defensive(int fd, TerminalResetFlags flags);`
  - `terminal_reset_defensive_locked` (function, line 46) `int terminal_reset_defensive_locked(int fd, TerminalResetFlags flags);`
  - `terminal_set_cursor_position` (function, line 48) `int terminal_set_cursor_position(int fd, unsigned row, unsigned column);`
  - `terminal_get_cursor_position` (function, line 49) `int terminal_get_cursor_position(int input_fd, int output_fd, unsigned *ret_rows, unsigned *ret_column);`
  - `open_terminal` (function, line 51) `int open_terminal(const char *name, int mode);`
  - `acquire_terminal` (function, line 74) `int acquire_terminal(const char *name, AcquireTerminalFlags flags, usec_t timeout);`
  - `release_terminal` (function, line 75) `int release_terminal(void);`
  - `terminal_new_session` (function, line 77) `int terminal_new_session(void);`
  - `terminal_detach_session` (function, line 78) `void terminal_detach_session(void);`
  - `terminal_vhangup_fd` (function, line 80) `int terminal_vhangup_fd(int fd);`
  - `terminal_vhangup` (function, line 81) `int terminal_vhangup(const char *tty);`
  - `terminal_set_size_fd` (function, line 83) `int terminal_set_size_fd(int fd, const char *ident, unsigned rows, unsigned cols);`
  - `proc_cmdline_tty_size` (function, line 84) `int proc_cmdline_tty_size(const char *tty, unsigned *ret_rows, unsigned *ret_cols);`
  - `chvt` (function, line 86) `int chvt(int vt);`
  - `read_one_char` (function, line 88) `int read_one_char(FILE *f, char *ret, usec_t timeout, bool echo, bool *need_nl);`
  - `ask_char` (function, line 89) `int ask_char(char *ret, const char *replies, const char *fmt, ...) _printf_(3, 4);`
  - `ask_string_full` (function, line 92) `int ask_string_full(char **ret, GetCompletionsCallback get_completions, void *userdata, const char *text, ...) _printf_(4, 5);`
  - `any_key_to_proceed` (function, line 95) `bool any_key_to_proceed(void);`
  - `show_menu` (function, line 96) `int show_menu(char **x, size_t n_columns, size_t column_width, unsigned ellipsize_percentage, const char *grey_prefix, bool with_numbers);`
  - `vt_disallocate` (function, line 98) `int vt_disallocate(const char *tty_path);`
  - `resolve_dev_console` (function, line 100) `int resolve_dev_console(char **ret);`
  - `get_kernel_consoles` (function, line 101) `int get_kernel_consoles(char ***ret);`
  - `tty_is_vc` (function, line 102) `bool tty_is_vc(const char *tty);`
  - `tty_is_vc_resolve` (function, line 103) `bool tty_is_vc_resolve(const char *tty);`
  - `vtnr_from_tty` (function, line 105) `int vtnr_from_tty(const char *tty);`
  - `reset_dev_console_fd` (function, line 107) `void reset_dev_console_fd(int fd, bool switch_to_text);`
  - `lock_dev_console` (function, line 108) `int lock_dev_console(void);`
  - `make_console_stdio` (function, line 109) `int make_console_stdio(void);`
  - `getenv_columns` (function, line 111) `int getenv_columns(void);`
  - `fd_columns` (function, line 112) `int fd_columns(int fd);`
  - `columns` (function, line 113) `unsigned columns(void);`
  - `fd_lines` (function, line 114) `int fd_lines(int fd);`
  - `lines` (function, line 115) `unsigned lines(void);`
  - `columns_lines_cache_reset` (function, line 117) `void columns_lines_cache_reset(int _unused_ signum);`
  - `reset_terminal_feature_caches` (function, line 118) `void reset_terminal_feature_caches(void);`
  - `on_tty` (function, line 120) `bool on_tty(void);`
  - `getenv_terminal_is_dumb` (function, line 121) `bool getenv_terminal_is_dumb(void);`
  - `terminal_is_dumb` (function, line 122) `bool terminal_is_dumb(void);`
  - `dev_console_colors_enabled` (function, line 124) `bool dev_console_colors_enabled(void);`
  - `get_ctty_devnr` (function, line 126) `int get_ctty_devnr(pid_t pid, dev_t *ret);`
  - `get_ctty` (function, line 127) `int get_ctty(pid_t pid, dev_t *ret_devnr, char **ret);`
  - `getttyname_malloc` (function, line 129) `int getttyname_malloc(int fd, char **ret);`
  - `getttyname_harder` (function, line 130) `int getttyname_harder(int fd, char **ret);`
  - `ptsname_malloc` (function, line 132) `int ptsname_malloc(int fd, char **ret);`
  - `openpt_allocate` (function, line 134) `int openpt_allocate(int flags, char **ret_peer_path);`
  - `openpt_allocate_in_namespace` (function, line 135) `int openpt_allocate_in_namespace(const PidRef *pidref, int flags, char **ret_peer_path);`
  - `vt_restore` (function, line 137) `int vt_restore(int fd);`
  - `vt_release` (function, line 138) `int vt_release(int fd, bool restore);`
  - `get_log_colors` (function, line 140) `void get_log_colors(int priority, const char **on, const char **off, const char **highlight);`
  - `termios_disable_echo` (function, line 146) `void termios_disable_echo(struct termios *termios);`
  - `get_default_background_color` (function, line 151) `int get_default_background_color(double *ret_red, double *ret_green, double *ret_blue);`
  - `terminal_get_size_by_dsr` (function, line 152) `int terminal_get_size_by_dsr(int input_fd, int output_fd, unsigned *ret_rows, unsigned *ret_columns);`
  - `terminal_get_size_by_csi18` (function, line 153) `int terminal_get_size_by_csi18(int input_fd, int output_fd, unsigned *ret_rows, unsigned *ret_columns);`
  - `terminal_fix_size` (function, line 154) `int terminal_fix_size(int input_fd, int output_fd);`
  - `terminal_get_terminfo_by_dcs` (function, line 156) `int terminal_get_terminfo_by_dcs(int fd, char **ret_name);`
  - `have_terminfo_file` (function, line 157) `int have_terminfo_file(const char *name);`
  - `query_term_for_tty` (function, line 158) `int query_term_for_tty(const char *tty, char **ret_term);`
  - `terminal_is_pty_fd` (function, line 160) `int terminal_is_pty_fd(int fd);`
  - `pty_open_peer` (function, line 162) `int pty_open_peer(int fd, int mode);`
  - `ANSI_ERASE_TO_END_OF_LINE` (macro, line 7) `#define ANSI_ERASE_TO_END_OF_LINE`
  - `ANSI_ERASE_TO_END_OF_SCREEN` (macro, line 10) `#define ANSI_ERASE_TO_END_OF_SCREEN`
  - `ANSI_REVERSE_LINEFEED` (macro, line 13) `#define ANSI_REVERSE_LINEFEED`
  - `ANSI_HOME_CLEAR` (macro, line 16) `#define ANSI_HOME_CLEAR`
  - `ANSI_WINDOW_TITLE_PUSH` (macro, line 19) `#define ANSI_WINDOW_TITLE_PUSH`
  - `ANSI_WINDOW_TITLE_POP` (macro, line 20) `#define ANSI_WINDOW_TITLE_POP`
  - `ANSI_DCS` (macro, line 23) `#define ANSI_DCS`
  - `ANSI_OSC` (macro, line 26) `#define ANSI_OSC`
  - `ANSI_ST` (macro, line 33) `#define ANSI_ST`
  - `ask_string` (macro, line 93) `#define ask_string(ret, text, ...)`
  - `FALLBACK_TERM` (macro, line 149) `#define FALLBACK_TERM`
  - `VTNR_MAX` (macro, line 170) `#define VTNR_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-dot.c`, `src/analyze/analyze-srk.c`, `src/basic/ansi-color.c`, `src/basic/fileio.c`, `src/basic/log.c`, `src/basic/string-util.c`, `src/basic/terminal-util.c`, `src/basic/user-util.c`, `src/battery-check/battery-check.c`, `src/busctl/busctl.c`, `src/cgtop/cgtop.c`, `src/core/crash-handler.c`, `src/core/exec-invoke.c`, `src/core/execute.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/show-status.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/getty-generator/getty-generator.c`, `src/home/homectl.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/export.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-tar.c`, `src/journal/bsod.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-show.c`, `src/journal/journald-console.c`, `src/journal/journald.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-json/sd-json.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-varlink.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/sysfs-show.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/network/networkctl-config-file.c`, `src/network/networkctl-journal.c`, `src/network/networkctl-lldp.c`, `src/nspawn/nspawn.c`, `src/ptyfwd/ptyfwd-tool.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/run/run.c`, `src/shared/ask-password-api.c`, `src/shared/blockdev-list.c`, `src/shared/bus-unit-procs.c`, `src/shared/cgroup-show.c`, `src/shared/dns-rr.c`, `src/shared/exec-util.c`, `src/shared/format-table.c`, `src/shared/killall.c`, `src/shared/logs-show.c`, `src/shared/osc-context.c`, `src/shared/pager.c`, `src/shared/pretty-print.c`, `src/shared/prompt-util.c`, `src/shared/ptyfwd.c`, `src/shared/qrcode-util.c`, `src/shared/wall.c`, `src/shutdown/shutdown.c`, `src/storagetm/storagetm.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/updatectl.c`, `src/test/test-ellipsize.c`, `src/test/test-format-table.c`, `src/test/test-process-util.c`, `src/test/test-random-util.c`, `src/test/test-strip-tab-ansi.c`, `src/test/test-terminal-util.c`, `src/timedate/timedatectl.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/udevd.c`, `src/varlinkctl/varlinkctl.c`, `src/vconsole/vconsole-setup.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn.c`

## src/basic/time-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `map_clock_id` (function, line 27) `static clockid_t map_clock_id(clockid_t c)`
  - `now` (function, line 47) `usec_t now(clockid_t clock_id)`
  - `now_nsec` (function, line 55) `nsec_t now_nsec(clockid_t clock_id)`
  - `dual_timestamp_now` (function, line 63) `dual_timestamp* dual_timestamp_now(dual_timestamp *ts)`
  - `triple_timestamp_now` (function, line 72) `triple_timestamp* triple_timestamp_now(triple_timestamp *ts)`
  - `map_clock_usec_raw` (function, line 82) `usec_t map_clock_usec_raw(usec_t from, usec_t from_base, usec_t to_base)`
  - `map_clock_usec` (function, line 109) `usec_t map_clock_usec(usec_t from, clockid_t from_clock, clockid_t to_clock)`
  - `dual_timestamp_from_realtime` (function, line 123) `dual_timestamp* dual_timestamp_from_realtime(dual_timestamp *ts, usec_t u)`
  - `triple_timestamp_from_realtime` (function, line 136) `triple_timestamp* triple_timestamp_from_realtime(triple_timestamp *ts, usec_t u)`
  - `triple_timestamp_from_boottime` (function, line 155) `triple_timestamp* triple_timestamp_from_boottime(triple_timestamp *ts, usec_t u)`
  - `dual_timestamp_from_monotonic` (function, line 174) `dual_timestamp* dual_timestamp_from_monotonic(dual_timestamp *ts, usec_t u)`
  - `dual_timestamp_from_boottime` (function, line 187) `dual_timestamp* dual_timestamp_from_boottime(dual_timestamp *ts, usec_t u)`
  - `triple_timestamp_by_clock` (function, line 203) `usec_t triple_timestamp_by_clock(triple_timestamp *ts, clockid_t clock)`
  - `timespec_load` (function, line 224) `usec_t timespec_load(const struct timespec *ts)`
  - `timespec_load_nsec` (function, line 238) `nsec_t timespec_load_nsec(const struct timespec *ts)`
  - `timespec_store` (function, line 250) `struct timespec *timespec_store(struct timespec *ts, usec_t u)`
  - `timespec_store_nsec` (function, line 266) `struct timespec *timespec_store_nsec(struct timespec *ts, nsec_t n)`
  - `timeval_load` (function, line 282) `usec_t timeval_load(const struct timeval *tv)`
  - `timeval_store` (function, line 296) `struct timeval *timeval_store(struct timeval *tv, usec_t u)`
  - `format_timestamp_style` (function, line 311) `char* format_timestamp_style(
                char *buf,
                size_t l,
              ...`
  - `format_timestamp_relative_full` (function, line 437) `char* format_timestamp_relative_full(char *buf, size_t l, usec_t t, clockid_t clock, bool implici...`
  - `format_timespan` (function, line 520) `char* format_timespan(char *buf, size_t l, usec_t t, usec_t accuracy)`
  - `FOREACH_ELEMENT` (function, line 555) `FOREACH_ELEMENT(i, table)`
  - `get_tzname` (function, line 626) `const char* get_tzname(bool dst)`
  - `parse_gmtoff` (function, line 634) `int parse_gmtoff(const char *t, long *ret)`
  - `parse_timestamp_impl` (function, line 721) `static int parse_timestamp_impl(
                const char *t,
                size_t max_len,
 ...`
  - `FOREACH_ELEMENT` (function, line 889) `FOREACH_ELEMENT(day, day_nr)`
  - `parse_timestamp` (function, line 1054) `int parse_timestamp(const char *t, usec_t *ret)`
  - `extract_multiplier` (function, line 1118) `static const char* extract_multiplier(const char *p, usec_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1158) `FOREACH_ELEMENT(i, table)`
  - `parse_time` (function, line 1169) `int parse_time(const char *t, usec_t *ret, usec_t default_unit)`
  - `parse_sec` (function, line 1260) `int parse_sec(const char *t, usec_t *ret)`
  - `parse_sec_fix_0` (function, line 1264) `int parse_sec_fix_0(const char *t, usec_t *ret)`
  - `parse_sec_def_infinity` (function, line 1279) `int parse_sec_def_infinity(const char *t, usec_t *ret)`
  - `extract_nsec_multiplier` (function, line 1291) `static const char* extract_nsec_multiplier(const char *p, nsec_t *ret)`
  - `FOREACH_ELEMENT` (function, line 1334) `FOREACH_ELEMENT(i, table)`
  - `parse_nsec` (function, line 1345) `int parse_nsec(const char *t, nsec_t *ret)`
  - `get_timezones_from_zone1970_tab` (function, line 1439) `static int get_timezones_from_zone1970_tab(char ***ret)`
  - `get_timezones_from_tzdata_zi` (function, line 1484) `static int get_timezones_from_tzdata_zi(char ***ret)`
  - `get_timezones` (function, line 1540) `int get_timezones(char ***ret)`
  - `verify_timezone` (function, line 1567) `int verify_timezone(const char *name, int log_level)`
  - `reset_timezonep` (function, line 1628) `void reset_timezonep(char **p)`
  - `save_timezone` (function, line 1636) `char* save_timezone(void)`
  - `clock_supported` (function, line 1648) `bool clock_supported(clockid_t clock)`
  - `get_timezone` (function, line 1665) `int get_timezone(char **ret)`
  - `etc_localtime` (function, line 1687) `const char* etc_localtime(void)`
  - `mktime_or_timegm_usec` (function, line 1696) `int mktime_or_timegm_usec(
                struct tm *tm, /* input + normalized output */
       ...`
  - `localtime_or_gmtime_usec` (function, line 1726) `int localtime_or_gmtime_usec(
                usec_t t,
                bool utc,
               ...`
  - `sysconf_clock_ticks_cached` (function, line 1746) `static uint32_t sysconf_clock_ticks_cached(void)`
  - `usec_to_jiffies` (function, line 1760) `uint32_t usec_to_jiffies(usec_t u)`
  - `jiffies_to_usec` (function, line 1765) `usec_t jiffies_to_usec(uint32_t j)`
  - `usec_shift_clock` (function, line 1770) `usec_t usec_shift_clock(usec_t x, clockid_t from, clockid_t to)`
  - `in_utc_timezone` (function, line 1789) `bool in_utc_timezone(void)`
  - `usleep_safe` (function, line 1795) `int usleep_safe(usec_t usec)`
  - `time_change_fd` (function, line 1828) `int time_change_fd(void)`
  - `timestamp_style_from_string` (function, line 1883) `TimestampStyle timestamp_style_from_string(const char *s)`
  - `parse_calendar_date_full` (function, line 1896) `int parse_calendar_date_full(const char *s, bool allow_pre_epoch, usec_t *ret_usec, struct tm *re...`
  - `yesterday` (function, line 769) `* now * yesterday (time is set to 00:00:00) * today (time is set to 00:00:00) * tomorrow (time is set to 00:00:00) * +5min * -5days * @2147483647 (seconds since epoch) * * Note, on DST change, 00:00:0`
  - `timezone_is_valid` (function, line 1090) `* than the check by timezone_is_valid() below, as some short timezone specifications have their own * timezone files (e.g. WET has its own timezone file, but JST does not), but using such files does *`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`

## src/basic/time-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dual_timestamp` (struct, line 14)
  - `triple_timestamp` (struct, line 19)
  - `TimestampStyle` (enum, line 25)
  - `realtime` (type_alias, line 13) `typedef struct dual_timestamp { usec_t realtime;`
  - `realtime` (type_alias, line 18) `typedef struct triple_timestamp { usec_t realtime;`
  - `IN_SET` (function, line 89) `IN_SET(clock, CLOCK_REALTIME, CLOCK_REALTIME_ALARM, CLOCK_MONOTONIC)

#define TRIPLE_TIMESTAMP_HA...`
  - `dual_timestamp_is_set` (function, line 98) `static inline bool dual_timestamp_is_set(const dual_timestamp *ts)`
  - `triple_timestamp_is_set` (function, line 103) `static inline bool triple_timestamp_is_set(const triple_timestamp *ts)`
  - `format_timestamp_relative` (function, line 128) `_warn_unused_result_
static inline char* format_timestamp_relative(char *buf, size_t l, usec_t t)`
  - `format_timestamp_relative_monotonic` (function, line 132) `_warn_unused_result_
static inline char* format_timestamp_relative_monotonic(char *buf, size_t l,...`
  - `format_timestamp` (function, line 137) `_warn_unused_result_
static inline char* format_timestamp(char *buf, size_t l, usec_t t)`
  - `format_timestamp_relative` (function, line 146) `format_timestamp_relative((char[FORMAT_TIMESTAMP_RELATIVE_MAX])`
  - `format_timestamp_relative_monotonic` (function, line 148) `format_timestamp_relative_monotonic((char[FORMAT_TIMESTAMP_RELATIVE_MAX])`
  - `format_timestamp_style` (function, line 151) `format_timestamp_style((char[FORMAT_TIMESTAMP_MAX])`
  - `timezone_is_valid` (function, line 165) `static inline bool timezone_is_valid(const char *name, int log_level)`
  - `parse_calendar_date` (function, line 187) `static inline int parse_calendar_date(const char *s, usec_t *ret)`
  - `parse_birth_date` (function, line 198) `static inline int parse_birth_date(const char *s, struct tm *ret)`
  - `usec_add` (function, line 207) `static inline usec_t usec_add(usec_t a, usec_t b)`
  - `usec_sub_unsigned` (function, line 213) `static inline usec_t usec_sub_unsigned(usec_t timestamp, usec_t delta)`
  - `usec_sub_signed` (function, line 222) `static inline usec_t usec_sub_signed(usec_t timestamp, int64_t delta)`
  - `now` (function, line 73) `usec_t now(clockid_t clock);`
  - `now_nsec` (function, line 74) `nsec_t now_nsec(clockid_t clock);`
  - `map_clock_usec_raw` (function, line 76) `usec_t map_clock_usec_raw(usec_t from, usec_t from_base, usec_t to_base);`
  - `map_clock_usec` (function, line 77) `usec_t map_clock_usec(usec_t from, clockid_t from_clock, clockid_t to_clock);`
  - `dual_timestamp_now` (function, line 79) `dual_timestamp* dual_timestamp_now(dual_timestamp *ts);`
  - `dual_timestamp_from_realtime` (function, line 80) `dual_timestamp* dual_timestamp_from_realtime(dual_timestamp *ts, usec_t u);`
  - `dual_timestamp_from_monotonic` (function, line 81) `dual_timestamp* dual_timestamp_from_monotonic(dual_timestamp *ts, usec_t u);`
  - `dual_timestamp_from_boottime` (function, line 82) `dual_timestamp* dual_timestamp_from_boottime(dual_timestamp *ts, usec_t u);`
  - `triple_timestamp_now` (function, line 84) `triple_timestamp* triple_timestamp_now(triple_timestamp *ts);`
  - `triple_timestamp_from_realtime` (function, line 85) `triple_timestamp* triple_timestamp_from_realtime(triple_timestamp *ts, usec_t u);`
  - `triple_timestamp_from_boottime` (function, line 86) `triple_timestamp* triple_timestamp_from_boottime(triple_timestamp *ts, usec_t u);`
  - `triple_timestamp_by_clock` (function, line 109) `usec_t triple_timestamp_by_clock(triple_timestamp *ts, clockid_t clock);`
  - `timespec_store` (function, line 113) `struct timespec* timespec_store(struct timespec *ts, usec_t u);`
  - `timespec_store_nsec` (function, line 114) `struct timespec* timespec_store_nsec(struct timespec *ts, nsec_t n);`
  - `timeval_store` (function, line 119) `struct timeval* timeval_store(struct timeval *tv, usec_t u);`
  - `get_tzname` (function, line 153) `const char* get_tzname(bool dst);`
  - `parse_gmtoff` (function, line 154) `int parse_gmtoff(const char *t, long *ret);`
  - `parse_timestamp` (function, line 155) `int parse_timestamp(const char *t, usec_t *ret);`
  - `parse_sec` (function, line 157) `int parse_sec(const char *t, usec_t *ret);`
  - `parse_sec_fix_0` (function, line 158) `int parse_sec_fix_0(const char *t, usec_t *ret);`
  - `parse_sec_def_infinity` (function, line 159) `int parse_sec_def_infinity(const char *t, usec_t *ret);`
  - `parse_time` (function, line 160) `int parse_time(const char *t, usec_t *ret, usec_t default_unit);`
  - `parse_nsec` (function, line 161) `int parse_nsec(const char *t, nsec_t *ret);`
  - `get_timezones` (function, line 163) `int get_timezones(char ***ret);`
  - `verify_timezone` (function, line 164) `int verify_timezone(const char *name, int log_level);`
  - `reset_timezonep` (function, line 169) `void reset_timezonep(char **p);`
  - `save_timezone` (function, line 170) `char* save_timezone(void);`
  - `usec_shift_clock` (function, line 177) `usec_t usec_shift_clock(usec_t x, clockid_t from, clockid_t to);`
  - `get_timezone` (function, line 179) `int get_timezone(char **ret);`
  - `etc_localtime` (function, line 180) `const char* etc_localtime(void);`
  - `mktime_or_timegm_usec` (function, line 182) `int mktime_or_timegm_usec(struct tm *tm, bool utc, usec_t *ret);`
  - `localtime_or_gmtime_usec` (function, line 183) `int localtime_or_gmtime_usec(usec_t t, bool utc, struct tm *ret);`
  - `parse_calendar_date_full` (function, line 185) `int parse_calendar_date_full(const char *s, bool allow_pre_epoch, usec_t *ret_usec, struct tm *ret_tm);`
  - `usec_to_jiffies` (function, line 202) `uint32_t usec_to_jiffies(usec_t usec);`
  - `jiffies_to_usec` (function, line 203) `usec_t jiffies_to_usec(uint32_t jiffies);`
  - `in_utc_timezone` (function, line 205) `bool in_utc_timezone(void);`
  - `usleep_safe` (function, line 234) `int usleep_safe(usec_t usec);`
  - `time_change_fd` (function, line 251) `int time_change_fd(void);`
  - `PRI_NSEC` (macro, line 9) `#define PRI_NSEC`
  - `PRI_USEC` (macro, line 10) `#define PRI_USEC`
  - `NSEC_FMT` (macro, line 11) `#define NSEC_FMT`
  - `USEC_FMT` (macro, line 12) `#define USEC_FMT`
  - `USEC_INFINITY` (macro, line 36) `#define USEC_INFINITY`
  - `NSEC_INFINITY` (macro, line 37) `#define NSEC_INFINITY`
  - `MSEC_PER_SEC` (macro, line 39) `#define MSEC_PER_SEC`
  - `USEC_PER_SEC` (macro, line 40) `#define USEC_PER_SEC`
  - `USEC_PER_MSEC` (macro, line 41) `#define USEC_PER_MSEC`
  - `NSEC_PER_SEC` (macro, line 42) `#define NSEC_PER_SEC`
  - `NSEC_PER_MSEC` (macro, line 43) `#define NSEC_PER_MSEC`
  - `NSEC_PER_USEC` (macro, line 44) `#define NSEC_PER_USEC`
  - `USEC_PER_MINUTE` (macro, line 46) `#define USEC_PER_MINUTE`
  - `NSEC_PER_MINUTE` (macro, line 47) `#define NSEC_PER_MINUTE`
  - `USEC_PER_HOUR` (macro, line 48) `#define USEC_PER_HOUR`
  - `NSEC_PER_HOUR` (macro, line 49) `#define NSEC_PER_HOUR`
  - `USEC_PER_DAY` (macro, line 50) `#define USEC_PER_DAY`
  - `NSEC_PER_DAY` (macro, line 51) `#define NSEC_PER_DAY`
  - `USEC_PER_WEEK` (macro, line 52) `#define USEC_PER_WEEK`
  - `NSEC_PER_WEEK` (macro, line 53) `#define NSEC_PER_WEEK`
  - `USEC_PER_MONTH` (macro, line 54) `#define USEC_PER_MONTH`
  - `NSEC_PER_MONTH` (macro, line 55) `#define NSEC_PER_MONTH`
  - `USEC_PER_YEAR` (macro, line 56) `#define USEC_PER_YEAR`
  - `NSEC_PER_YEAR` (macro, line 57) `#define NSEC_PER_YEAR`
  - `FORMAT_TIMESTAMP_MAX` (macro, line 61) `#define FORMAT_TIMESTAMP_MAX`
  - `FORMAT_TIMESTAMP_RELATIVE_MAX` (macro, line 62) `#define FORMAT_TIMESTAMP_RELATIVE_MAX`
  - `FORMAT_TIMESPAN_MAX` (macro, line 63) `#define FORMAT_TIMESPAN_MAX`
  - `TIME_T_MAX` (macro, line 65) `#define TIME_T_MAX`
  - `DUAL_TIMESTAMP_NULL` (macro, line 67) `#define DUAL_TIMESTAMP_NULL`
  - `DUAL_TIMESTAMP_INFINITY` (macro, line 68) `#define DUAL_TIMESTAMP_INFINITY`
  - `TRIPLE_TIMESTAMP_NULL` (macro, line 69) `#define TRIPLE_TIMESTAMP_NULL`
  - `TIMESPEC_OMIT` (macro, line 71) `#define TIMESPEC_OMIT`
  - `DUAL_TIMESTAMP_HAS_CLOCK` (macro, line 88) `#define DUAL_TIMESTAMP_HAS_CLOCK(clock)`
  - `TRIPLE_TIMESTAMP_HAS_CLOCK` (macro, line 91) `#define TRIPLE_TIMESTAMP_HAS_CLOCK(clock)`
  - `TIMESPEC_STORE` (macro, line 116) `#define TIMESPEC_STORE(u)`
  - `TIMEVAL_STORE` (macro, line 121) `#define TIMEVAL_STORE(u)`
  - `FORMAT_TIMESTAMP` (macro, line 144) `#define FORMAT_TIMESTAMP(t)`
  - `FORMAT_TIMESTAMP_RELATIVE` (macro, line 145) `#define FORMAT_TIMESTAMP_RELATIVE(t)`
  - `FORMAT_TIMESTAMP_RELATIVE_MONOTONIC` (macro, line 147) `#define FORMAT_TIMESTAMP_RELATIVE_MONOTONIC(t)`
  - `FORMAT_TIMESPAN` (macro, line 149) `#define FORMAT_TIMESPAN(t, accuracy)`
  - `FORMAT_TIMESTAMP_STYLE` (macro, line 150) `#define FORMAT_TIMESTAMP_STYLE(t, style)`
  - `SAVE_TIMEZONE` (macro, line 171) `#define SAVE_TIMEZONE`
  - `BIRTH_DATE_UNSET` (macro, line 191) `#define BIRTH_DATE_UNSET`
  - `BIRTH_DATE_IS_SET` (macro, line 196) `#define BIRTH_DATE_IS_SET(tm)`
  - `USEC_TIMESTAMP_FORMATTABLE_MAX_64BIT` (macro, line 238) `#define USEC_TIMESTAMP_FORMATTABLE_MAX_64BIT`
  - `USEC_TIMESTAMP_FORMATTABLE_MAX_32BIT` (macro, line 242) `#define USEC_TIMESTAMP_FORMATTABLE_MAX_32BIT`
  - `USEC_TIMESTAMP_FORMATTABLE_MAX` (macro, line 244) `#  define USEC_TIMESTAMP_FORMATTABLE_MAX`
  - `USEC_TIMESTAMP_FORMATTABLE_MAX` (macro, line 246) `#  define USEC_TIMESTAMP_FORMATTABLE_MAX`
- Depends on: `src/basic/basic-forward.h`, `src/include/uapi/linux/limits.h`
- Imported by: `src/analyze/analyze-calendar.c`, `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-has-tpm2.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-timespan.c`, `src/analyze/analyze-timestamp.c`, `src/analyze/analyze.c`, `src/ask-password/ask-password.c`, `src/basic/constants.h`, `src/basic/efivars.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/io-util.c`, `src/basic/lock-util.c`, `src/basic/log.c`, `src/basic/mkdir.c`, `src/basic/os-util.c`, `src/basic/pidref.c`, `src/basic/process-util.c`, `src/basic/procfs-util.c`, `src/basic/random-util.c`, `src/basic/ratelimit.c`, `src/basic/rlimit-util.c`, `src/basic/stat-util.c`, `src/basic/terminal-util.c`, `src/basic/time-util.c`, `src/basic/xattr-util.c`, `src/battery-check/battery-check.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-set-efivar.c`, `src/busctl/busctl.c`, `src/cgtop/cgtop.c`, `src/core/clock-warp.c`, `src/core/execute-serialize.c`, `src/core/execute.h`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/selinux-setup.c`, `src/core/unit.h`, `src/coredump/coredump-context.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/cryptsetup/cryptsetup-tokens/luks2-pkcs11.c`, `src/cryptsetup/cryptsetup.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fuzz/fuzz-calendarspec.c`, `src/fuzz/fuzz-time-util.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-manager.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-util.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/import/curl-util.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-job.c`, `src/import/pull-tar.c`, `src/integritysetup/integrity-util.c`, `src/integritysetup/integritysetup.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-upload-journal.c`, `src/journal-remote/journal-upload.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journalctl-misc.c`, `src/journal/journalctl-show.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl.c`, `src/journal/journald-audit.c`, `src/journal/journald-config.c`, `src/journal/journald-console.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/journal/journald-rate-limit.c`, `src/journal/journald-socket.c`, `src/journal/journald-sync.c`, `src/journal/journald-syslog.c`, `src/journal/journald.c`, `src/journal/test-journald-rate-limit.c`, `src/libsystemd-network/dhcp-protocol.h`, `src/libsystemd-network/dhcp6-lease-internal.h`, `src/libsystemd-network/icmp6-packet.h`, `src/libsystemd-network/icmp6-test-util.c`, `src/libsystemd-network/lldp-neighbor.h`, `src/libsystemd-network/ndisc-internal.h`, `src/libsystemd-network/ndisc-option.h`, `src/libsystemd-network/network-common.h`, `src/libsystemd-network/radv-internal.h`, `src/libsystemd-network/sd-dhcp-client.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-ipv4acd.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/libsystemd-network/test-ndisc-send.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-benchmark.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-daemon/sd-daemon.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-device/test-sd-device-monitor.c`, `src/libsystemd/sd-event/event-util.c`, `src/libsystemd/sd-event/sd-event.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-journal/journal-authenticate.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-internal.h`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-journal-stream.c`, `src/libsystemd/sd-journal/test-journal-verify.c`, `src/libsystemd/sd-journal/test-journal.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-netlink/sd-netlink.c`, `src/libsystemd/sd-netlink/test-netlink.c`, `src/libsystemd/sd-resolve/test-resolve.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/locale/localectl.c`, `src/login/loginctl.c`, `src/login/logind-device.h`, `src/login/logind-inhibit.h`, `src/login/logind-session.h`, `src/login/logind-user.h`, `src/login/pam_systemd.c`, `src/login/test-session-properties.c`, `src/machine/machine.h`, `src/machine/machinectl.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountfsd-manager.c`, `src/mountfsd/mountwork.c`, `src/network/netdev/bond.c`, `src/network/netdev/vxlan.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-util.h`, `src/network/tc/tc-util.c`, `src/network/test-networkd-address.c`, `src/network/wait-online/wait-online.c`, `src/notify/notify.c`, `src/nspawn/nspawn-oci.c`, `src/nspawn/nspawn-stub-pid1.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nss-resolve/nss-resolve.c`, `src/nss-systemd/userdb-glue.c`, `src/oom/oomd-conf.c`, `src/oom/oomd-manager.c`, `src/oom/oomd-util.c`, `src/oom/test-oomd-util.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/report/report.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-cache.c`, `src/resolve/resolved-dns-dnssec.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-dns-stream.c`, `src/resolve/resolved-dns-stream.h`, `src/resolve/resolved-dns-stub.c`, `src/resolve/resolved-etc-hosts.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-mdns.c`, `src/resolve/resolved-socket-graveyard.c`, `src/resolve/resolved-timeouts.h`, `src/resolve/test-dns-cache.c`, `src/resolve/test-dnssec.c`, `src/resolve/test-resolved-dummy-server.c`, `src/resolve/test-resolved-stream.c`, `src/rfkill/rfkill.c`, `src/run/run.c`, `src/sbsign/sbsign.c`, `src/shared/acpi-fpdt.c`, `src/shared/ask-password-api.c`, `src/shared/boot-timestamps.c`, `src/shared/btrfs-util.c`, `src/shared/bus-print-properties.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/calendarspec.c`, `src/shared/clock-util.c`, `src/shared/condition.c`, `src/shared/conf-parser.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/daemon-util.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/dns-packet.c`, `src/shared/dns-rr.c`, `src/shared/efi-loader.c`, `src/shared/ethtool-util.c`, `src/shared/exec-util.c`, `src/shared/firewall-util.c`, `src/shared/format-table.c`, `src/shared/generator.c`, `src/shared/hwdb-util.c`, `src/shared/install-file.c`, `src/shared/journal-importer.h`, `src/shared/killall.c`, `src/shared/logs-show.c`, `src/shared/loop-util.c`, `src/shared/loopback-setup.c`, `src/shared/mount-setup.c`, `src/shared/ptyfwd.c`, `src/shared/resolved-def.h`, `src/shared/selinux-util.c`, `src/shared/serialize.c`, `src/shared/sleep-config.c`, `src/shared/tpm2-util.c`, `src/shared/unit-file.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/utmp-wtmp.c`, `src/shared/wall.c`, `src/shared/watchdog.c`, `src/shutdown/shutdown.c`, `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/sleep/test-battery-capacity.c`, `src/socket-proxy/socket-proxyd.c`, `src/ssh-generator/ssh-proxy.c`, `src/stdio-bridge/stdio-bridge.c`, `src/storagetm/storagetm.c`, `src/sysext/sysext.c`, `src/systemctl/systemctl-compat-shutdown.c`, `src/systemctl/systemctl-list-units.h`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl.c`, `src/sysupdate/sysupdate-pattern.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate-transfer.c`, `src/sysusers/sysusers.c`, `src/test/test-async.c`, `src/test/test-barrier.c`, `src/test/test-boot-timestamps.c`, `src/test/test-btrfs.c`, `src/test/test-calendarspec.c`, `src/test/test-cgroup-cpu.c`, `src/test/test-compress-benchmark.c`, `src/test/test-conf-parser.c`, `src/test/test-daemon.c`, `src/test/test-date.c`, `src/test/test-format-table.c`, `src/test/test-fs-util.c`, `src/test/test-hashmap-plain.c`, `src/test/test-id128.c`, `src/test/test-lock-util.c`, `src/test/test-loop-block.c`, `src/test/test-mempress.c`, `src/test/test-mkdir.c`, `src/test/test-pidref.c`, `src/test/test-process-util.c`, `src/test/test-procfs-util.c`, `src/test/test-progress-bar.c`, `src/test/test-ratelimit.c`, `src/test/test-recurse-dir.c`, `src/test/test-rlimit-util.c`, `src/test/test-selinux.c`, `src/test/test-sleep.c`, `src/test/test-terminal-util.c`, `src/test/test-time-util.c`, `src/test/test-unit-file.c`, `src/test/test-watchdog.c`, `src/test/test-xattr-util.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/timesync/timesyncd-bus.c`, `src/timesync/timesyncd-manager.c`, `src/timesync/timesyncd-manager.h`, `src/timesync/wait-sync.c`, `src/tmpfiles/tmpfiles.c`, `src/tty-ask-password-agent/tty-ask-password-agent.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/scsi_id/scsi_serial.c`, `src/udev/test-udev-rule-runner.c`, `src/udev/udev-config.c`, `src/udev/udev-event.c`, `src/udev/udev-manager.c`, `src/udev/udev-spawn.c`, `src/udev/udev-watch.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-info.c`, `src/udev/udevadm-lock.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-trigger.c`, `src/udev/udevadm-wait.c`, `src/update-done/update-done.c`, `src/update-utmp/update-utmp.c`, `src/userdb/userdbd-manager.c`, `src/userdb/userwork.c`, `src/varlinkctl/varlinkctl.c`

## src/basic/tmpfile-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fopen_temporary_internal` (function, line 19) `static int fopen_temporary_internal(int dir_fd, const char *path, FILE **ret_file)`
  - `fopen_temporary_at` (function, line 46) `int fopen_temporary_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path)`
  - `fopen_temporary_child_at` (function, line 67) `int fopen_temporary_child_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path)`
  - `mkostemp_safe` (function, line 94) `int mkostemp_safe(char *pattern)`
  - `fmkostemp_safe` (function, line 100) `int fmkostemp_safe(char *pattern, const char *mode, FILE **ret_f)`
  - `unlink_tempfilep` (function, line 116) `void unlink_tempfilep(char (*p)[])`
  - `tempfn_build` (function, line 127) `static int tempfn_build(const char *p, const char *pre, const char *post, bool child, char **ret)`
  - `tempfn_xxxxxx` (function, line 191) `int tempfn_xxxxxx(const char *p, const char *extra, char **ret)`
  - `tempfn_random` (function, line 203) `int tempfn_random(const char *p, const char *extra, char **ret)`
  - `tempfn_random_child` (function, line 223) `int tempfn_random_child(const char *p, const char *extra, char **ret)`
  - `open_tmpfile_unlinkable` (function, line 247) `int open_tmpfile_unlinkable(const char *directory, int flags)`
  - `open_tmpfile_linkable_at` (function, line 278) `int open_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path)`
  - `fopen_tmpfile_linkable_at` (function, line 313) `int fopen_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path, FILE **...`
  - `link_tmpfile_at` (function, line 335) `int link_tmpfile_at(int fd, int dir_fd, const char *path, const char *target, LinkTmpfileFlags fl...`
  - `flink_tmpfile_at` (function, line 372) `int flink_tmpfile_at(FILE *f, int dir_fd, const char *path, const char *target, LinkTmpfileFlags ...`
  - `mkdtemp_malloc` (function, line 389) `int mkdtemp_malloc(const char *template, char **ret)`
  - `mkdtemp_open` (function, line 416) `int mkdtemp_open(const char *template, int flags, char **ret)`
  - `cleanup_tmpfile_data_done` (function, line 436) `void cleanup_tmpfile_data_done(struct cleanup_tmpfile_data *d)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/string-util.h`, `src/basic/sync-util.h`, `src/basic/tmpfile-util.h`, `src/basic/umask-util.h`, `src/include/musl/stdlib.h`

## src/basic/tmpfile-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `cleanup_tmpfile_data` (struct, line 53)
  - `LinkTmpfileFlags` (enum, line 35)
  - `fopen_temporary` (function, line 7) `static inline int fopen_temporary(const char *path, FILE **ret_file, char **ret_path)`
  - `fopen_temporary_child` (function, line 12) `static inline int fopen_temporary_child(const char *path, FILE **ret_file, char **ret_path)`
  - `open_tmpfile_linkable` (function, line 27) `static inline int open_tmpfile_linkable(const char *target, int flags, char **ret_path)`
  - `fopen_tmpfile_linkable` (function, line 31) `static inline int fopen_tmpfile_linkable(const char *target, int flags, char **ret_path, FILE **r...`
  - `link_tmpfile` (function, line 41) `static inline int link_tmpfile(int fd, const char *path, const char *target, LinkTmpfileFlags flags)`
  - `flink_tmpfile` (function, line 45) `static inline int flink_tmpfile(FILE *f, const char *path, const char *target, LinkTmpfileFlags f...`
  - `fopen_temporary_at` (function, line 6) `int fopen_temporary_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path);`
  - `fopen_temporary_child_at` (function, line 11) `int fopen_temporary_child_at(int dir_fd, const char *path, FILE **ret_file, char **ret_path);`
  - `mkostemp_safe` (function, line 16) `int mkostemp_safe(char *pattern);`
  - `fmkostemp_safe` (function, line 17) `int fmkostemp_safe(char *pattern, const char *mode, FILE**_f);`
  - `unlink_tempfilep` (function, line 19) `void unlink_tempfilep(char (*p)[]);`
  - `tempfn_xxxxxx` (function, line 21) `int tempfn_xxxxxx(const char *p, const char *extra, char **ret);`
  - `tempfn_random` (function, line 22) `int tempfn_random(const char *p, const char *extra, char **ret);`
  - `tempfn_random_child` (function, line 23) `int tempfn_random_child(const char *p, const char *extra, char **ret);`
  - `open_tmpfile_unlinkable` (function, line 25) `int open_tmpfile_unlinkable(const char *directory, int flags);`
  - `open_tmpfile_linkable_at` (function, line 26) `int open_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path);`
  - `fopen_tmpfile_linkable_at` (function, line 30) `int fopen_tmpfile_linkable_at(int dir_fd, const char *target, int flags, char **ret_path, FILE **ret_file);`
  - `link_tmpfile_at` (function, line 40) `int link_tmpfile_at(int fd, int dir_fd, const char *path, const char *target, LinkTmpfileFlags flags);`
  - `flink_tmpfile_at` (function, line 44) `int flink_tmpfile_at(FILE *f, int dir_fd, const char *path, const char *target, LinkTmpfileFlags flags);`
  - `mkdtemp_malloc` (function, line 49) `int mkdtemp_malloc(const char *template, char **ret);`
  - `mkdtemp_open` (function, line 50) `int mkdtemp_open(const char *template, int flags, char **ret);`
  - `cleanup_tmpfile_data_done` (function, line 57) `void cleanup_tmpfile_data_done(struct cleanup_tmpfile_data *d);`
  - `_CLEANUP_TMPFILE_AT` (macro, line 58) `#define _CLEANUP_TMPFILE_AT(u, dir_fd, filename)`
  - `CLEANUP_TMPFILE_AT` (macro, line 60) `#define CLEANUP_TMPFILE_AT(dir_fd, filename)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-verify.c`, `src/basic/env-file.c`, `src/basic/fileio.c`, `src/basic/fs-util.c`, `src/basic/tmpfile-util.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/execute.c`, `src/core/namespace.c`, `src/core/unit.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/dissect/dissect.c`, `src/fuzz/fuzz-catalog.c`, `src/fuzz/fuzz-udev-database.c`, `src/home/homed-manager.c`, `src/home/homework-blob.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/import/export-raw.c`, `src/import/export-tar.c`, `src/import/import-common.c`, `src/import/import-fs.c`, `src/import/import-raw.c`, `src/import/import-tar.c`, `src/import/pull-common.c`, `src/import/pull-oci.c`, `src/import/pull-raw.c`, `src/import/pull-tar.c`, `src/journal-remote/fuzz-journal-remote.c`, `src/journal-remote/journal-gatewayd.c`, `src/journal-remote/journal-upload.c`, `src/journal/fuzz-journald-native-fd.c`, `src/journal/journalctl-authenticate.c`, `src/journal/journald-stream.c`, `src/kernel-install/kernel-install.c`, `src/keyutil/keyutil.c`, `src/libsystemd-network/fuzz-dhcp-client.c`, `src/libsystemd-network/fuzz-dhcp-server.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-event/test-event.c`, `src/libsystemd/sd-journal/catalog.c`, `src/libsystemd/sd-journal/journal-verify.c`, `src/libsystemd/sd-journal/test-catalog.c`, `src/libsystemd/sd-journal/test-journal-append.c`, `src/libsystemd/sd-journal/test-journal-flush.c`, `src/libsystemd/sd-journal/test-journal-interleaving.c`, `src/libsystemd/sd-journal/test-mmap-cache.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/locale/localed-util.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/pam_systemd.c`, `src/machine/image.c`, `src/machine/machine.c`, `src/mountfsd/mountwork.c`, `src/network/fuzz-netdev-parser.c`, `src/network/fuzz-network-parser.c`, `src/network/networkd-state-file.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn.c`, `src/nsresourced/test-userns-restrict.c`, `src/oom/test-oomd-util.c`, `src/portable/portable.c`, `src/repart/repart.c`, `src/resolve/resolved-link.c`, `src/resolve/test-dns-cache.c`, `src/resolve/test-resolved-etc-hosts.c`, `src/sbsign/sbsign.c`, `src/shared/ask-password-api.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/data-fd-util.c`, `src/shared/generator.c`, `src/shared/hwdb-util.c`, `src/shared/mount-util.c`, `src/shared/mstack.c`, `src/shared/snapshot-util.c`, `src/shared/tar-util.c`, `src/shared/tests.c`, `src/shared/tmpfile-util-label.c`, `src/ssh-generator/ssh-issue.c`, `src/test/test-acl-util.c`, `src/test/test-async.c`, `src/test/test-bootspec.c`, `src/test/test-chase.c`, `src/test/test-chown-rec.c`, `src/test/test-clock.c`, `src/test/test-compress.c`, `src/test/test-condition.c`, `src/test/test-conf-files.c`, `src/test/test-conf-parser.c`, `src/test/test-copy.c`, `src/test/test-creds.c`, `src/test/test-dev-setup.c`, `src/test/test-dirent-util.c`, `src/test/test-env-file.c`, `src/test/test-exec-util.c`, `src/test/test-fd-util.c`, `src/test/test-fdset.c`, `src/test/test-fileio.c`, `src/test/test-fs-util.c`, `src/test/test-glob-util.c`, `src/test/test-hostname-setup.c`, `src/test/test-id128.c`, `src/test/test-install-file.c`, `src/test/test-install-root.c`, `src/test/test-json.c`, `src/test/test-lock-util.c`, `src/test/test-loop-block.c`, `src/test/test-mempress.c`, `src/test/test-mkdir.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace.c`, `src/test/test-os-util.c`, `src/test/test-path-lookup.c`, `src/test/test-path-util.c`, `src/test/test-pretty-print.c`, `src/test/test-psi-util.c`, `src/test/test-reread-partition-table.c`, `src/test/test-rm-rf.c`, `src/test/test-seccomp.c`, `src/test/test-serialize.c`, `src/test/test-socket-util.c`, `src/test/test-stat-util.c`, `src/test/test-stdio.c`, `src/test/test-terminal-util.c`, `src/test/test-tmpfile-util.c`, `src/test/test-uid-classification.c`, `src/test/test-uid-range.c`, `src/test/test-unit-name.c`, `src/test/test-varlink.c`, `src/test/test-vpick.c`, `src/test/test-xattr-util.c`, `src/tpm2-setup/tpm2-setup.c`, `src/udev/fuzz-udev-rules.c`, `src/udev/net/fuzz-link-parser.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/fuzz-xdg-desktop.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`

## src/basic/uid-classification.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_alloc_uid` (function, line 24) `static int parse_alloc_uid(const char *path, const char *name, const char *t, uid_t *ret_uid)`
  - `read_login_defs` (function, line 39) `int read_login_defs(UGIDAllocationRange *ret_defs, const char *path, const char *root)`
  - `acquire_ugid_allocation_range` (function, line 95) `const UGIDAllocationRange *acquire_ugid_allocation_range(void)`
  - `uid_is_system` (function, line 117) `bool uid_is_system(uid_t uid)`
  - `gid_is_system` (function, line 124) `bool gid_is_system(gid_t gid)`
  - `uid_for_system_journal` (function, line 131) `bool uid_for_system_journal(uid_t uid)`
- Depends on: `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/uid-classification.h`, `src/basic/user-util.h`

## src/basic/uid-classification.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UGIDAllocationRange` (struct, line 57)
  - `system_alloc_uid_min` (type_alias, line 56) `typedef struct UGIDAllocationRange { uid_t system_alloc_uid_min;`
  - `uid_is_greeter` (function, line 21) `static inline bool uid_is_greeter(uid_t uid)`
  - `uid_is_dynamic` (function, line 25) `static inline bool uid_is_dynamic(uid_t uid)`
  - `gid_is_dynamic` (function, line 29) `static inline bool gid_is_dynamic(gid_t gid)`
  - `uid_is_container` (function, line 33) `static inline bool uid_is_container(uid_t uid)`
  - `gid_is_container` (function, line 37) `static inline bool gid_is_container(gid_t gid)`
  - `uid_is_foreign` (function, line 41) `static inline bool uid_is_foreign(uid_t uid)`
  - `gid_is_foreign` (function, line 45) `static inline bool gid_is_foreign(gid_t gid)`
  - `uid_is_transient` (function, line 49) `static inline bool uid_is_transient(uid_t uid)`
  - `gid_is_transient` (function, line 53) `static inline bool gid_is_transient(gid_t gid)`
  - `uid_is_system` (function, line 18) `bool uid_is_system(uid_t uid);`
  - `gid_is_system` (function, line 19) `bool gid_is_system(gid_t gid);`
  - `read_login_defs` (function, line 64) `int read_login_defs(UGIDAllocationRange *ret_defs, const char *path, const char *root);`
  - `acquire_ugid_allocation_range` (function, line 65) `const UGIDAllocationRange *acquire_ugid_allocation_range(void);`
  - `uid_for_system_journal` (function, line 67) `bool uid_for_system_journal(uid_t uid);`
  - `CONTAINER_UID_MIN` (macro, line 11) `#define CONTAINER_UID_MIN`
  - `CONTAINER_UID_MAX` (macro, line 12) `#define CONTAINER_UID_MAX`
  - `FOREIGN_UID_MIN` (macro, line 15) `#define FOREIGN_UID_MIN`
  - `FOREIGN_UID_MAX` (macro, line 16) `#define FOREIGN_UID_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/uid-classification.c`, `src/core/dynamic-user.c`, `src/core/varlink-dynamic-user.c`, `src/coredump/coredump-submit.c`, `src/dissect/dissect.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homework-mount.c`, `src/import/pull-tar.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-journal/sd-journal.c`, `src/login/logind-user.c`, `src/mountfsd/mountwork.c`, `src/network/netdev/tuntap.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/test-userns-restrict.c`, `src/nsresourced/userns-registry.c`, `src/portable/portable.c`, `src/shared/condition.c`, `src/shared/discover-image.c`, `src/shared/group-record.c`, `src/shared/mstack.c`, `src/shared/user-record.c`, `src/shared/userdb.c`, `src/sysusers/sysusers.c`, `src/test/test-condition.c`, `src/test/test-uid-classification.c`, `src/udev/udev-rules.c`, `src/userdb/userdbctl.c`, `src/vmspawn/vmspawn.c`

## src/basic/uid-range.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_range_free` (function, line 19) `UIDRange *uid_range_free(UIDRange *range)`
  - `uid_range_entry_intersect` (function, line 27) `static bool uid_range_entry_intersect(const UIDRangeEntry *a, const UIDRangeEntry *b)`
  - `uid_range_entry_compare` (function, line 34) `static int uid_range_entry_compare(const UIDRangeEntry *a, const UIDRangeEntry *b)`
  - `uid_range_coalesce` (function, line 47) `static void uid_range_coalesce(UIDRange *range)`
  - `uid_range_add_internal` (function, line 80) `int uid_range_add_internal(UIDRange **range, uid_t start, uid_t nr, bool coalesce)`
  - `uid_range_add_str_full` (function, line 119) `int uid_range_add_str_full(UIDRange **range, const char *s, bool coalesce)`
  - `uid_range_next_lower` (function, line 133) `int uid_range_next_lower(const UIDRange *range, uid_t *uid)`
  - `uid_range_covers` (function, line 166) `bool uid_range_covers(const UIDRange *range, uid_t start, uid_t nr)`
  - `uid_map_read_one` (function, line 184) `int uid_map_read_one(FILE *f, uid_t *ret_base, uid_t *ret_shift, uid_t *ret_range)`
  - `uid_range_size` (function, line 210) `unsigned uid_range_size(const UIDRange *range)`
  - `uid_range_is_empty` (function, line 222) `bool uid_range_is_empty(const UIDRange *range)`
  - `uid_range_load_userns_full` (function, line 234) `int uid_range_load_userns_full(const char *path, UIDRangeUsernsMode mode, bool coalesce, UIDRange...`
  - `uid_range_load_userns_by_fd_full` (function, line 291) `int uid_range_load_userns_by_fd_full(int userns_fd, UIDRangeUsernsMode mode, bool coalesce, UIDRa...`
  - `uid_range_overlaps` (function, line 317) `bool uid_range_overlaps(const UIDRange *range, uid_t start, uid_t nr)`
  - `uid_range_clip` (function, line 337) `int uid_range_clip(UIDRange *range, uid_t min, uid_t max)`
  - `FOREACH_ARRAY` (function, line 344) `FOREACH_ARRAY(e, range->entries, range->n_entries)`
  - `uid_range_partition` (function, line 368) `int uid_range_partition(UIDRange *range, uid_t size)`
  - `uid_range_copy` (function, line 407) `int uid_range_copy(const UIDRange *range, UIDRange **ret)`
  - `uid_range_remove` (function, line 431) `int uid_range_remove(UIDRange *range, uid_t start, uid_t size)`
  - `uid_range_translate` (function, line 504) `int uid_range_translate(const UIDRange *outside, const UIDRange *inside, uid_t uid, uid_t *ret)`
  - `uid_range_translate_userns_fd` (function, line 535) `int uid_range_translate_userns_fd(int userns_fd, UIDRangeUsernsMode mode, uid_t uid, uid_t *ret)`
  - `uid_range_equal` (function, line 556) `bool uid_range_equal(const UIDRange *a, const UIDRange *b)`
  - `uid_map_search_root` (function, line 576) `int uid_map_search_root(pid_t pid, UIDRangeUsernsMode mode, uid_t *ret)`
  - `uid_range_base` (function, line 610) `uid_t uid_range_base(const UIDRange *range)`
  - `file` (function, line 240) `* the specified file (which can be either uid_map or gid_map, in case caller needs to deal with GID * maps). * * To simplify things this will modify the passed array in case of later failure. */ asser`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/namespace-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/uid-range.h`, `src/basic/user-util.h`, `src/include/musl/string.h`, `src/include/override/sched.h`

## src/basic/uid-range.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UIDRangeEntry` (struct, line 6)
  - `UIDRange` (struct, line 10)
  - `UIDRangeUsernsMode` (enum, line 45)
  - `nr` (type_alias, line 5) `typedef struct UIDRangeEntry { uid_t start, nr;`
  - `uid_range_add` (function, line 19) `static inline int uid_range_add(UIDRange **range, uid_t start, uid_t nr)`
  - `uid_range_add_str` (function, line 23) `static inline int uid_range_add_str(UIDRange **range, const char *s)`
  - `uid_range_contains` (function, line 30) `static inline bool uid_range_contains(const UIDRange *range, uid_t uid)`
  - `uid_range_entries` (function, line 36) `static inline size_t uid_range_entries(const UIDRange *range)`
  - `uid_range_load_userns` (function, line 55) `static inline int uid_range_load_userns(const char *path, UIDRangeUsernsMode mode, UIDRange **ret)`
  - `uid_range_load_userns_by_fd` (function, line 59) `static inline int uid_range_load_userns_by_fd(int userns_fd, UIDRangeUsernsMode mode, UIDRange **...`
  - `uid_range_free` (function, line 15) `UIDRange* uid_range_free(UIDRange *range);`
  - `uid_range_add_internal` (function, line 18) `int uid_range_add_internal(UIDRange **range, uid_t start, uid_t nr, bool coalesce);`
  - `uid_range_add_str_full` (function, line 22) `int uid_range_add_str_full(UIDRange **range, const char *s, bool coalesce);`
  - `uid_range_next_lower` (function, line 27) `int uid_range_next_lower(const UIDRange *range, uid_t *uid);`
  - `uid_range_covers` (function, line 29) `bool uid_range_covers(const UIDRange *range, uid_t start, uid_t nr);`
  - `uid_map_read_one` (function, line 34) `int uid_map_read_one(FILE *f, uid_t *ret_base, uid_t *ret_shift, uid_t *ret_range);`
  - `uid_range_equal` (function, line 43) `bool uid_range_equal(const UIDRange *a, const UIDRange *b);`
  - `uid_range_load_userns_full` (function, line 54) `int uid_range_load_userns_full(const char *path, UIDRangeUsernsMode mode, bool coalesce, UIDRange **ret);`
  - `uid_range_load_userns_by_fd_full` (function, line 58) `int uid_range_load_userns_by_fd_full(int userns_fd, UIDRangeUsernsMode mode, bool coalesce, UIDRange **ret);`
  - `uid_range_overlaps` (function, line 63) `bool uid_range_overlaps(const UIDRange *range, uid_t start, uid_t nr);`
  - `uid_range_clip` (function, line 65) `int uid_range_clip(UIDRange *range, uid_t min, uid_t max);`
  - `uid_range_partition` (function, line 66) `int uid_range_partition(UIDRange *range, uid_t size);`
  - `uid_range_copy` (function, line 67) `int uid_range_copy(const UIDRange *range, UIDRange **ret);`
  - `uid_range_remove` (function, line 68) `int uid_range_remove(UIDRange *range, uid_t start, uid_t size);`
  - `uid_range_translate` (function, line 69) `int uid_range_translate(const UIDRange *outside, const UIDRange *inside, uid_t uid, uid_t *ret);`
  - `uid_range_translate_userns_fd` (function, line 70) `int uid_range_translate_userns_fd(int userns_fd, UIDRangeUsernsMode mode, uid_t uid, uid_t *ret);`
  - `uid_map_search_root` (function, line 72) `int uid_map_search_root(pid_t pid, UIDRangeUsernsMode mode, uid_t *ret);`
  - `uid_range_base` (function, line 74) `uid_t uid_range_base(const UIDRange *range);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/namespace-util.c`, `src/basic/uid-range.c`, `src/core/exec-invoke.c`, `src/core/taint.c`, `src/libsystemd/sd-device/device-monitor.c`, `src/machine/machine.c`, `src/mountfsd/mountwork.c`, `src/nsresourced/nsresourcework.c`, `src/shared/tests.c`, `src/sysusers/sysusers.c`, `src/test/test-namespace.c`, `src/test/test-uid-range.c`, `src/userdb/userdbctl.c`

## src/basic/umask-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `umaskp` (function, line 8) `static inline void umaskp(mode_t *u)`
  - `WITH_UMASK` (function, line 16) `* distinguish the first and the second iteration of the WITH_UMASK() loop, so that we can run the first one, * and exit on the second. */ assert_cc((S_IFMT & 0777) == 0);`
  - `_cleanup_umask_` (macro, line 12) `#define _cleanup_umask_`
  - `WITH_UMASK` (macro, line 21) `#define WITH_UMASK(mask)`
  - `BLOCK_WITH_UMASK` (macro, line 26) `#define BLOCK_WITH_UMASK(mask)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/fs-util.c`, `src/basic/tmpfile-util.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-random-seed.c`, `src/core/dbus.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/unit.c`, `src/home/homework-directory.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/mountfsd/mountfsd-manager.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/shared/ask-password-api.c`, `src/shared/base-filesystem.c`, `src/shared/copy.c`, `src/shared/dev-setup.c`, `src/shared/machine-id-setup.c`, `src/shared/reboot-util.c`, `src/shared/socket-label.c`, `src/test/test-fs-util.c`, `src/test/test-install-file.c`, `src/test/test-umask-util.c`, `src/tmpfiles/tmpfiles.c`, `src/userdb/userdbctl.c`, `src/userdb/userdbd-manager.c`

## src/basic/unaligned.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unaligned_read_be16` (function, line 11) `static inline uint16_t unaligned_read_be16(const void *_u)`
  - `__attribute__` (function, line 12) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_be32` (function, line 17) `static inline uint32_t unaligned_read_be32(const void *_u)`
  - `__attribute__` (function, line 18) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_be64` (function, line 23) `static inline uint64_t unaligned_read_be64(const void *_u)`
  - `__attribute__` (function, line 24) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be16` (function, line 29) `static inline void unaligned_write_be16(void *_u, uint16_t a)`
  - `__attribute__` (function, line 30) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be32` (function, line 35) `static inline void unaligned_write_be32(void *_u, uint32_t a)`
  - `__attribute__` (function, line 36) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_be64` (function, line 41) `static inline void unaligned_write_be64(void *_u, uint64_t a)`
  - `__attribute__` (function, line 42) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le16` (function, line 49) `static inline uint16_t unaligned_read_le16(const void *_u)`
  - `__attribute__` (function, line 50) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le32` (function, line 55) `static inline uint32_t unaligned_read_le32(const void *_u)`
  - `__attribute__` (function, line 56) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_le64` (function, line 61) `static inline uint64_t unaligned_read_le64(const void *_u)`
  - `__attribute__` (function, line 62) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le16` (function, line 67) `static inline void unaligned_write_le16(void *_u, uint16_t a)`
  - `__attribute__` (function, line 68) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le32` (function, line 73) `static inline void unaligned_write_le32(void *_u, uint32_t a)`
  - `__attribute__` (function, line 74) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_le64` (function, line 79) `static inline void unaligned_write_le64(void *_u, uint64_t a)`
  - `__attribute__` (function, line 80) `struct __attribute__((__packed__, __may_alias__))`
- Depends on: `src/basic/basic-forward.h`, `src/fundamental/unaligned-fundamental.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/compress.c`, `src/basic/mountpoint-util.c`, `src/basic/siphash24.c`, `src/journal/journald-context.c`, `src/journal/journald-native.c`, `src/libsystemd-network/arp-util.c`, `src/libsystemd-network/dhcp-network.c`, `src/libsystemd-network/dhcp6-option.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/ndisc-option.c`, `src/libsystemd-network/network-common.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-duid.c`, `src/libsystemd-network/sd-dhcp-lease.c`, `src/libsystemd-network/sd-dhcp-server.c`, `src/libsystemd-network/sd-dhcp6-lease.c`, `src/libsystemd-network/sd-dns-resolver.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd-network/test-dhcp6-client.c`, `src/network/netdev/macsec.c`, `src/nsresourced/nsresourced-manager.c`, `src/pcrlock/pcrlock-firmware.c`, `src/pcrlock/pcrlock.c`, `src/resolve/test-dns-packet.c`, `src/shared/coredump-util.c`, `src/shared/dns-packet.c`, `src/shared/dns-rr.c`, `src/shared/journal-importer.c`, `src/shared/tpm2-util.c`, `src/test/test-unaligned.c`, `src/udev/ata_id/ata_id.c`, `src/udev/cdrom_id/cdrom_id.c`, `src/udev/dmi_memory_id/dmi_memory_id.c`

## src/basic/unit-def.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_dbus_path_from_name` (function, line 11) `char* unit_dbus_path_from_name(const char *name)`
  - `unit_name_from_dbus_path` (function, line 23) `int unit_name_from_dbus_path(const char *path, char **name)`
  - `unit_dbus_interface_from_type` (function, line 39) `const char* unit_dbus_interface_from_type(UnitType t)`
  - `unit_dbus_interface_from_name` (function, line 63) `const char* unit_dbus_interface_from_name(const char *name)`
  - `freezer_state_finish` (function, line 138) `FreezerState freezer_state_finish(FreezerState state)`
  - `freezer_state_objective` (function, line 145) `FreezerState freezer_state_objective(FreezerState state)`
  - `unit_types_list` (function, line 348) `void unit_types_list(void)`
  - `unit_active_state_to_glyph` (function, line 387) `Glyph unit_active_state_to_glyph(UnitActiveState state)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/glyph-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`

## src/basic/unit-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnitType` (enum, line 9)
  - `UnitLoadState` (enum, line 26)
  - `UnitActiveState` (enum, line 38)
  - `FreezerState` (enum, line 51)
  - `UnitMarker` (enum, line 62)
  - `AutomountState` (enum, line 71)
  - `DeviceState` (enum, line 82)
  - `MountState` (enum, line 90)
  - `PathState` (enum, line 107)
  - `ScopeState` (enum, line 116)
  - `ServiceState` (enum, line 128)
  - `SliceState` (enum, line 162)
  - `SocketState` (enum, line 169)
  - `SwapState` (enum, line 190)
  - `TargetState` (enum, line 204)
  - `TimerState` (enum, line 211)
  - `UnitDependency` (enum, line 221)
  - `NotifyAccess` (enum, line 279)
  - `JobMode` (enum, line 288)
  - `ExecDirectoryType` (enum, line 303)
  - `unit_dbus_path_from_name` (function, line 313) `char* unit_dbus_path_from_name(const char *name);`
  - `unit_name_from_dbus_path` (function, line 314) `int unit_name_from_dbus_path(const char *path, char **name);`
  - `unit_dbus_interface_from_type` (function, line 316) `const char* unit_dbus_interface_from_type(UnitType t);`
  - `unit_dbus_interface_from_name` (function, line 317) `const char* unit_dbus_interface_from_name(const char *name);`
  - `unit_types_list` (function, line 320) `void unit_types_list(void);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-dot.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-time-data.h`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze.c`, `src/basic/unit-def.c`, `src/basic/unit-name.c`, `src/core/core-forward.h`, `src/core/unit-dependency-atom.c`, `src/core/unit.h`, `src/core/varlink-metrics.c`, `src/escape/escape-tool.c`, `src/login/logind-dbus.c`, `src/machine/machined-dbus.c`, `src/mount/mount-tool.c`, `src/nspawn/nspawn-register.c`, `src/run/run.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/bus-wait-for-units.c`, `src/shared/cgroup-show.c`, `src/shared/dropin.c`, `src/shared/unit-file.h`, `src/sulogin-shell/sulogin-shell.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-set-property.c`, `src/test/test-bus-unit-util.c`, `src/test/test-mempress.c`, `src/test/test-unit-name.c`, `src/timedate/timedated.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-util.c`, `src/vmspawn/vmspawn-scope.c`

## src/basic/unit-name.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_name_is_valid` (function, line 36) `bool unit_name_is_valid(const char *n, UnitNameFlags flags)`
  - `unit_prefix_is_valid` (function, line 84) `bool unit_prefix_is_valid(const char *p)`
  - `unit_instance_is_valid` (function, line 94) `bool unit_instance_is_valid(const char *i)`
  - `unit_suffix_is_valid` (function, line 108) `bool unit_suffix_is_valid(const char *s)`
  - `unit_name_to_prefix` (function, line 121) `int unit_name_to_prefix(const char *n, char **ret)`
  - `unit_name_to_instance` (function, line 145) `UnitNameFlags unit_name_to_instance(const char *n, char **ret)`
  - `unit_name_to_prefix_and_instance` (function, line 177) `int unit_name_to_prefix_and_instance(const char *n, char **ret)`
  - `unit_name_to_type` (function, line 199) `UnitType unit_name_to_type(const char *n)`
  - `unit_name_change_suffix` (function, line 212) `int unit_name_change_suffix(const char *n, const char *suffix, char **ret)`
  - `unit_name_build` (function, line 246) `int unit_name_build(const char *prefix, const char *instance, const char *suffix, char **ret)`
  - `unit_name_build_from_type` (function, line 263) `int unit_name_build_from_type(const char *prefix, const char *instance, UnitType type, char **ret)`
  - `do_escape_char` (function, line 295) `static char *do_escape_char(char c, char *t)`
  - `do_escape` (function, line 306) `static char *do_escape(const char *f, char *t)`
  - `unit_name_escape` (function, line 328) `char* unit_name_escape(const char *f)`
  - `unit_name_unescape` (function, line 343) `int unit_name_unescape(const char *f, char **ret)`
  - `unit_name_path_escape` (function, line 383) `int unit_name_path_escape(const char *f, char **ret)`
  - `unit_name_path_unescape` (function, line 412) `int unit_name_path_unescape(const char *f, char **ret)`
  - `unit_name_replace_instance_full` (function, line 451) `int unit_name_replace_instance_full(
                const char *original,
                const ...`
  - `unit_name_template` (function, line 496) `int unit_name_template(const char *f, char **ret)`
  - `unit_name_is_hashed` (function, line 522) `bool unit_name_is_hashed(const char *name)`
  - `unit_name_hash_long` (function, line 544) `int unit_name_hash_long(const char *name, char **ret)`
  - `unit_name_from_path` (function, line 584) `int unit_name_from_path(const char *path, const char *suffix, char **ret)`
  - `unit_name_from_path_instance` (function, line 623) `int unit_name_from_path_instance(const char *prefix, const char *path, const char *suffix, char *...`
  - `unit_name_to_path` (function, line 657) `int unit_name_to_path(const char *name, char **ret)`
  - `do_escape_mangle` (function, line 673) `static bool do_escape_mangle(const char *f, bool allow_globs, char *t)`
  - `unit_name_mangle_with_suffix` (function, line 708) `int unit_name_mangle_with_suffix(
                const char *name,
                const char *o...`
  - `slice_build_parent_slice` (function, line 793) `int slice_build_parent_slice(const char *slice, char **ret)`
  - `slice_build_subslice` (function, line 820) `int slice_build_subslice(const char *slice, const char *name, char **ret)`
  - `slice_name_is_valid` (function, line 851) `bool slice_name_is_valid(const char *name)`
  - `unit_name_prefix_equal` (function, line 889) `bool unit_name_prefix_equal(const char *a, const char *b)`
  - `VALID_CHARS` (macro, line 19) `#define VALID_CHARS`
  - `VALID_CHARS_WITH_AT` (macro, line 24) `#define VALID_CHARS_WITH_AT`
  - `VALID_CHARS_GLOB` (macro, line 29) `#define VALID_CHARS_GLOB`
  - `LONG_UNIT_NAME_HASH_KEY` (macro, line 33) `#define LONG_UNIT_NAME_HASH_KEY`
  - `UNIT_NAME_HASH_LENGTH_CHARS` (macro, line 34) `#define UNIT_NAME_HASH_LENGTH_CHARS`
- Depends on: `src/basic/alloc-util.h`, `src/basic/glob-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/siphash24.h`, `src/basic/sparse-endian.h`, `src/basic/special.h`, `src/basic/string-util.h`, `src/basic/unit-def.h`, `src/basic/unit-name.h`, `src/systemd/sd-id128.h`

## src/basic/unit-name.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnitNameFlags` (enum, line 8)
  - `UnitNameMangle` (enum, line 58)
  - `unit_name_classify` (function, line 23) `static inline UnitNameFlags unit_name_classify(const char *n)`
  - `unit_name_replace_instance` (function, line 45) `static inline int unit_name_replace_instance(const char *original, const char *instance, char **ret)`
  - `unit_name_mangle` (function, line 65) `static inline int unit_name_mangle(const char *name, UnitNameMangle flags, char **ret)`
  - `unit_name_to_prefix` (function, line 21) `int unit_name_to_prefix(const char *n, char **ret);`
  - `unit_name_to_prefix_and_instance` (function, line 26) `int unit_name_to_prefix_and_instance(const char *n, char **ret);`
  - `unit_name_change_suffix` (function, line 30) `int unit_name_change_suffix(const char *n, const char *suffix, char **ret);`
  - `unit_name_build` (function, line 32) `int unit_name_build(const char *prefix, const char *instance, const char *suffix, char **ret);`
  - `unit_name_build_from_type` (function, line 33) `int unit_name_build_from_type(const char *prefix, const char *instance, UnitType type, char **ret);`
  - `unit_name_escape` (function, line 35) `char* unit_name_escape(const char *f);`
  - `unit_name_unescape` (function, line 36) `int unit_name_unescape(const char *f, char **ret);`
  - `unit_name_path_escape` (function, line 37) `int unit_name_path_escape(const char *f, char **ret);`
  - `unit_name_path_unescape` (function, line 38) `int unit_name_path_unescape(const char *f, char **ret);`
  - `unit_name_replace_instance_full` (function, line 40) `int unit_name_replace_instance_full( const char *original, const char *instance, bool accept_glob, char **ret);`
  - `unit_name_template` (function, line 49) `int unit_name_template(const char *f, char **ret);`
  - `unit_name_hash_long` (function, line 51) `int unit_name_hash_long(const char *name, char **ret);`
  - `unit_name_is_hashed` (function, line 52) `bool unit_name_is_hashed(const char *name);`
  - `unit_name_from_path` (function, line 54) `int unit_name_from_path(const char *path, const char *suffix, char **ret);`
  - `unit_name_from_path_instance` (function, line 55) `int unit_name_from_path_instance(const char *prefix, const char *path, const char *suffix, char **ret);`
  - `unit_name_to_path` (function, line 56) `int unit_name_to_path(const char *name, char **ret);`
  - `unit_name_mangle_with_suffix` (function, line 63) `int unit_name_mangle_with_suffix(const char *name, const char *operation, UnitNameMangle flags, const char *suffix, char **ret);`
  - `slice_build_parent_slice` (function, line 69) `int slice_build_parent_slice(const char *slice, char **ret);`
  - `slice_build_subslice` (function, line 70) `int slice_build_subslice(const char *slice, const char *name, char **ret);`
  - `slice_name_is_valid` (function, line 71) `bool slice_name_is_valid(const char *name);`
  - `unit_name_prefix_equal` (function, line 73) `bool unit_name_prefix_equal(const char *a, const char *b);`
  - `UNIT_NAME_MAX` (macro, line 6) `#define UNIT_NAME_MAX`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-dump.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze.c`, `src/basic/cgroup-util.c`, `src/basic/syslog-util.c`, `src/basic/unit-def.c`, `src/basic/unit-name.c`, `src/cgls/cgls.c`, `src/core/automount.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/device.c`, `src/core/load-dropin.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/mount.c`, `src/core/service.c`, `src/core/slice.c`, `src/core/socket.c`, `src/core/swap.c`, `src/core/unit-printf.c`, `src/core/unit.c`, `src/cryptsetup/cryptsetup-generator.c`, `src/debug-generator/debug-generator.c`, `src/escape/escape-tool.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/import/import-generator.c`, `src/integritysetup/integritysetup-generator.c`, `src/journal/journalctl-filter.c`, `src/journal/journalctl-util.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journald-stream.c`, `src/libsystemd/sd-json/json-util.c`, `src/login/logind-user.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/mount/mount-tool.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn.c`, `src/pcrlock/pcrlock.c`, `src/portable/portable.c`, `src/run/run.c`, `src/shared/dropin.c`, `src/shared/generator.c`, `src/shared/install-printf.c`, `src/shared/install.c`, `src/shared/mstack.c`, `src/shared/unit-file.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-list-dependencies.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-util.c`, `src/test/test-unit-name.c`, `src/timedate/timedated.c`, `src/udev/udevadm-util.c`, `src/veritysetup/veritysetup-generator.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/user-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uid_is_valid` (function, line 51) `bool uid_is_valid(uid_t uid)`
  - `parse_uid` (function, line 66) `int parse_uid(const char *s, uid_t *ret)`
  - `parse_uid_range` (function, line 97) `int parse_uid_range(const char *s, uid_t *ret_lower, uid_t *ret_upper)`
  - `getlogname_malloc` (function, line 137) `char* getlogname_malloc(void)`
  - `getusername_malloc` (function, line 149) `char* getusername_malloc(void)`
  - `is_nologin_shell` (function, line 159) `bool is_nologin_shell(const char *shell)`
  - `shell_is_placeholder` (function, line 177) `bool shell_is_placeholder(const char *shell)`
  - `default_root_shell_at` (function, line 181) `const char* default_root_shell_at(int rfd)`
  - `default_root_shell` (function, line 197) `const char* default_root_shell(const char *root)`
  - `synthesize_user_creds` (function, line 207) `static int synthesize_user_creds(
                const char **username,
                uid_t *r...`
  - `get_user_creds` (function, line 254) `int get_user_creds(
                const char **username,
                uid_t *ret_uid, gid_t ...`
  - `synthesize_group_creds` (function, line 355) `static int synthesize_group_creds(
                const char **groupname,
                gid_t ...`
  - `get_group_creds` (function, line 384) `int get_group_creds(const char **groupname, gid_t *ret_gid, UserCredsFlags flags)`
  - `uid_to_name` (function, line 443) `char* uid_to_name(uid_t uid)`
  - `gid_to_name` (function, line 467) `char* gid_to_name(gid_t gid)`
  - `gid_list_has` (function, line 490) `static bool gid_list_has(const gid_t *list, size_t size, gid_t val)`
  - `in_gid` (function, line 500) `int in_gid(gid_t gid)`
  - `in_group` (function, line 520) `int in_group(const char *name)`
  - `merge_gid_lists` (function, line 531) `int merge_gid_lists(const gid_t *list1, size_t size1, const gid_t *list2, size_t size2, gid_t **ret)`
  - `getgroups_alloc` (function, line 553) `int getgroups_alloc(gid_t **ret)`
  - `get_home_dir` (function, line 592) `int get_home_dir(char **ret)`
  - `get_shell` (function, line 629) `int get_shell(char **ret)`
  - `fully_set_uid_gid` (function, line 666) `int fully_set_uid_gid(uid_t uid, gid_t gid, const gid_t supplementary_gids[], size_t n_supplement...`
  - `take_etc_passwd_lock` (function, line 688) `int take_etc_passwd_lock(const char *root)`
  - `valid_user_group_name` (function, line 715) `bool valid_user_group_name(const char *u, ValidUserFlags flags)`
  - `valid_gecos` (function, line 831) `bool valid_gecos(const char *d)`
  - `mangle_gecos` (function, line 849) `char* mangle_gecos(const char *d)`
  - `valid_home` (function, line 880) `bool valid_home(const char *p)`
  - `valid_shell` (function, line 906) `bool valid_shell(const char *p)`
  - `maybe_setgroups` (function, line 917) `int maybe_setgroups(size_t size, const gid_t *list)`
  - `synthesize_nobody` (function, line 952) `bool synthesize_nobody(void)`
  - `putpwent_sane` (function, line 968) `int putpwent_sane(const struct passwd *pw, FILE *stream)`
  - `putspent_sane` (function, line 979) `int putspent_sane(const struct spwd *sp, FILE *stream)`
  - `putgrent_sane` (function, line 990) `int putgrent_sane(const struct group *gr, FILE *stream)`
  - `putsgent_sane` (function, line 1002) `int putsgent_sane(const struct sgrp *sg, FILE *stream)`
  - `fgetpwent_sane` (function, line 1014) `int fgetpwent_sane(FILE *stream, struct passwd **pw)`
  - `fgetspent_sane` (function, line 1027) `int fgetspent_sane(FILE *stream, struct spwd **sp)`
  - `fgetgrent_sane` (function, line 1040) `int fgetgrent_sane(FILE *stream, struct group **gr)`
  - `fgetsgent_sane` (function, line 1054) `int fgetsgent_sane(FILE *stream, struct sgrp **sg)`
  - `is_this_me` (function, line 1068) `int is_this_me(const char *username)`
  - `get_home_root` (function, line 1081) `const char* get_home_root(void)`
  - `getpw_buffer_size` (function, line 1092) `static size_t getpw_buffer_size(void)`
  - `errno_is_user_doesnt_exist` (function, line 1097) `static bool errno_is_user_doesnt_exist(int error)`
  - `getpwnam_malloc` (function, line 1103) `int getpwnam_malloc(const char *name, struct passwd **ret)`
  - `getpwuid_malloc` (function, line 1147) `int getpwuid_malloc(uid_t uid, struct passwd **ret)`
  - `getgr_buffer_size` (function, line 1186) `static size_t getgr_buffer_size(void)`
  - `getgrnam_malloc` (function, line 1191) `int getgrnam_malloc(const char *name, struct group **ret)`
  - `getgrgid_malloc` (function, line 1230) `int getgrgid_malloc(gid_t gid, struct group **ret)`
  - `database` (function, line 277) `* the user database (i.e. the USER_CREDS_PREFER_NSS flag has no effect in this case). Why? * Simply because there are valid usecase where the user might change the home directory or the shell * of the`
  - `use` (function, line 580) `* to use (in multi-threaded programs), hence let's call this in a loop. */ ngroups = getgroups(0, NULL);`
  - `lckpwdf` (function, line 695) `* given that they are redundant: they invoke lckpwdf() first and keep it during everything they do. * The per-database locks are awfully racy, and thus we just won't do them. */ _cleanup_free_ char *p`
  - `putpwent` (function, line 853) `* putpwent() only changes \n and : to spaces. We do more: replace all CC too, and remove invalid * UTF-8 */ mangled = strdup(d);`
  - `DEFINE_STRERROR_ACCOUNT` (macro, line 31) `#define DEFINE_STRERROR_ACCOUNT(type)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/errno-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/lock-util.h`, `src/basic/log.h`, `src/basic/mkdir.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/systemd/sd-messages.h`

## src/basic/user-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UserCredsFlags` (enum, line 58)
  - `ValidUserFlags` (enum, line 117)
  - `ERRNO_IS_NEG_BAD_ACCOUNT` (function, line 29) `static inline bool ERRNO_IS_NEG_BAD_ACCOUNT(intmax_t r)`
  - `gid_is_valid` (function, line 38) `static inline bool gid_is_valid(gid_t gid)`
  - `parse_gid` (function, line 45) `static inline int parse_gid(const char *s, gid_t *ret_gid)`
  - `reset_uid_gid` (function, line 81) `static inline int reset_uid_gid(void)`
  - `hashed_password_is_locked_or_invalid` (function, line 148) `static inline bool hashed_password_is_locked_or_invalid(const char *password)`
  - `strerror_user` (function, line 24) `const char* strerror_user(int errnum, char *buf, size_t buflen);`
  - `strerror_group` (function, line 26) `const char* strerror_group(int errnum, char *buf, size_t buflen);`
  - `parse_uid` (function, line 42) `int parse_uid(const char *s, uid_t* ret_uid);`
  - `parse_uid_range` (function, line 43) `int parse_uid_range(const char *s, uid_t *ret_lower, uid_t *ret_upper);`
  - `getlogname_malloc` (function, line 49) `char* getlogname_malloc(void);`
  - `getusername_malloc` (function, line 50) `char* getusername_malloc(void);`
  - `default_root_shell_at` (function, line 52) `const char* default_root_shell_at(int rfd);`
  - `default_root_shell` (function, line 53) `const char* default_root_shell(const char *root);`
  - `get_user_creds` (function, line 65) `int get_user_creds(const char **username, uid_t *ret_uid, gid_t *ret_gid, const char **ret_home, const char **ret_shell, UserCredsFlags flags);`
  - `get_group_creds` (function, line 66) `int get_group_creds(const char **groupname, gid_t *ret_gid, UserCredsFlags flags);`
  - `uid_to_name` (function, line 68) `char* uid_to_name(uid_t uid);`
  - `gid_to_name` (function, line 69) `char* gid_to_name(gid_t gid);`
  - `in_gid` (function, line 71) `int in_gid(gid_t gid);`
  - `in_group` (function, line 72) `int in_group(const char *name);`
  - `merge_gid_lists` (function, line 74) `int merge_gid_lists(const gid_t *list1, size_t size1, const gid_t *list2, size_t size2, gid_t **ret);`
  - `getgroups_alloc` (function, line 75) `int getgroups_alloc(gid_t **ret);`
  - `get_home_dir` (function, line 77) `int get_home_dir(char **ret);`
  - `get_shell` (function, line 78) `int get_shell(char **ret);`
  - `fully_set_uid_gid` (function, line 80) `int fully_set_uid_gid(uid_t uid, gid_t gid, const gid_t supplementary_gids[], size_t n_supplementary_gids);`
  - `take_etc_passwd_lock` (function, line 85) `int take_etc_passwd_lock(const char *root);`
  - `valid_user_group_name` (function, line 123) `bool valid_user_group_name(const char *u, ValidUserFlags flags);`
  - `valid_gecos` (function, line 124) `bool valid_gecos(const char *d);`
  - `mangle_gecos` (function, line 125) `char* mangle_gecos(const char *d);`
  - `valid_home` (function, line 126) `bool valid_home(const char *p);`
  - `valid_shell` (function, line 127) `bool valid_shell(const char *p);`
  - `maybe_setgroups` (function, line 129) `int maybe_setgroups(size_t size, const gid_t *list);`
  - `synthesize_nobody` (function, line 131) `bool synthesize_nobody(void);`
  - `fgetpwent_sane` (function, line 133) `int fgetpwent_sane(FILE *stream, struct passwd **pw);`
  - `fgetspent_sane` (function, line 134) `int fgetspent_sane(FILE *stream, struct spwd **sp);`
  - `fgetgrent_sane` (function, line 135) `int fgetgrent_sane(FILE *stream, struct group **gr);`
  - `putpwent_sane` (function, line 136) `int putpwent_sane(const struct passwd *pw, FILE *stream);`
  - `putspent_sane` (function, line 137) `int putspent_sane(const struct spwd *sp, FILE *stream);`
  - `putgrent_sane` (function, line 138) `int putgrent_sane(const struct group *gr, FILE *stream);`
  - `fgetsgent_sane` (function, line 140) `int fgetsgent_sane(FILE *stream, struct sgrp **sg);`
  - `putsgent_sane` (function, line 141) `int putsgent_sane(const struct sgrp *sg, FILE *stream);`
  - `is_this_me` (function, line 144) `int is_this_me(const char *username);`
  - `get_home_root` (function, line 146) `const char* get_home_root(void);`
  - `getpwuid_malloc` (function, line 166) `int getpwuid_malloc(uid_t uid, struct passwd **ret);`
  - `getpwnam_malloc` (function, line 167) `int getpwnam_malloc(const char *name, struct passwd **ret);`
  - `getgrnam_malloc` (function, line 169) `int getgrnam_malloc(const char *name, struct group **ret);`
  - `getgrgid_malloc` (function, line 170) `int getgrgid_malloc(gid_t gid, struct group **ret);`
  - `HOME_UID_MIN` (macro, line 16) `#define HOME_UID_MIN`
  - `HOME_UID_MAX` (macro, line 17) `#define HOME_UID_MAX`
  - `MAP_UID_MIN` (macro, line 20) `#define MAP_UID_MIN`
  - `MAP_UID_MAX` (macro, line 21) `#define MAP_UID_MAX`
  - `STRERROR_USER` (macro, line 25) `#define STRERROR_USER(errnum)`
  - `STRERROR_GROUP` (macro, line 27) `#define STRERROR_GROUP(errnum)`
  - `UID_INVALID` (macro, line 87) `#define UID_INVALID`
  - `GID_INVALID` (macro, line 88) `#define GID_INVALID`
  - `UID_NOBODY` (macro, line 90) `#define UID_NOBODY`
  - `GID_NOBODY` (macro, line 91) `#define GID_NOBODY`
  - `UID_MAPPED_ROOT` (macro, line 103) `#define UID_MAPPED_ROOT`
  - `GID_MAPPED_ROOT` (macro, line 104) `#define GID_MAPPED_ROOT`
  - `ETC_PASSWD_LOCK_FILENAME` (macro, line 106) `#define ETC_PASSWD_LOCK_FILENAME`
  - `ETC_PASSWD_LOCK_PATH` (macro, line 107) `#define ETC_PASSWD_LOCK_PATH`
  - `PTR_TO_UID` (macro, line 111) `#define PTR_TO_UID(p)`
  - `UID_TO_PTR` (macro, line 112) `#define UID_TO_PTR(u)`
  - `PTR_TO_GID` (macro, line 114) `#define PTR_TO_GID(p)`
  - `GID_TO_PTR` (macro, line 115) `#define GID_TO_PTR(u)`
  - `PASSWORD_LOCKED_AND_INVALID` (macro, line 153) `#define PASSWORD_LOCKED_AND_INVALID`
  - `PASSWORD_SEE_SHADOW` (macro, line 156) `#define PASSWORD_SEE_SHADOW`
  - `PASSWORD_NONE` (macro, line 159) `#define PASSWORD_NONE`
  - `PASSWORD_UNPROVISIONED` (macro, line 164) `#define PASSWORD_UNPROVISIONED`
- Depends on: `src/basic/basic-forward.h`, `src/basic/errno-util.h`, `src/include/musl/gshadow.h`
- Imported by: `src/basic/audit-util.c`, `src/basic/capability-util.c`, `src/basic/capsule-util.c`, `src/basic/cgroup-util.c`, `src/basic/chase.c`, `src/basic/hostname-util.c`, `src/basic/mkdir.c`, `src/basic/namespace-util.c`, `src/basic/process-util.c`, `src/basic/uid-classification.c`, `src/basic/uid-range.c`, `src/basic/user-util.c`, `src/busctl/busctl.c`, `src/core/dbus-execute.c`, `src/core/dbus-manager.c`, `src/core/dbus-unit.c`, `src/core/dbus-util.c`, `src/core/dynamic-user.c`, `src/core/exec-credential.c`, `src/core/exec-invoke.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager-serialize.c`, `src/core/manager.c`, `src/core/namespace.c`, `src/core/scope.c`, `src/core/socket.c`, `src/core/timer.c`, `src/core/unit-serialize.c`, `src/core/unit.c`, `src/core/varlink-dynamic-user.c`, `src/coredump/coredump-context.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredump-vacuum.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/dissect/dissect.c`, `src/firstboot/firstboot.c`, `src/home/home-util.c`, `src/home/homectl.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/homed-varlink.c`, `src/home/homework-blob.c`, `src/home/homework-directory.c`, `src/home/homework-fscrypt.c`, `src/home/homework-luks.c`, `src/home/homework-mount.c`, `src/home/homework-quota.c`, `src/home/homework.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-util.c`, `src/journal/journalctl-varlink-server.c`, `src/journal/journald-context.c`, `src/journal/journald-manager.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`, `src/libsystemd/sd-device/device-private.c`, `src/libsystemd/sd-id128/sd-id128.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-login/sd-login.c`, `src/libsystemd/sd-login/test-login.c`, `src/libsystemd/sd-path/sd-path.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-inhibit.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-seat.c`, `src/login/logind-session-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user-dbus.c`, `src/login/logind-user.c`, `src/login/logind-varlink.c`, `src/login/logind-wall.c`, `src/login/logind.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/machine-varlink.c`, `src/machine/machine.c`, `src/machine/machined-core.c`, `src/machine/machined-dbus.c`, `src/machine/machined-varlink.c`, `src/mount/mount-tool.c`, `src/mountfsd/mountwork.c`, `src/network/netdev/tuntap.c`, `src/network/networkd-routing-policy-rule.c`, `src/network/networkd.c`, `src/notify/notify.c`, `src/nspawn/nspawn-bind-user.c`, `src/nspawn/nspawn-mount.c`, `src/nspawn/nspawn-settings.c`, `src/nspawn/nspawn-setuid.c`, `src/nspawn/nspawn.c`, `src/nsresourced/nsresourced-manager.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/nss-systemd/nss-systemd.c`, `src/nss-systemd/userdb-glue.c`, `src/resolve/resolved.c`, `src/run/run.c`, `src/shared/acl-util.c`, `src/shared/base-filesystem.c`, `src/shared/cgroup-setup.c`, `src/shared/chown-recursive.c`, `src/shared/clean-ipc.c`, `src/shared/condition.c`, `src/shared/copy.c`, `src/shared/creds-util.c`, `src/shared/dev-setup.c`, `src/shared/dissect-image.c`, `src/shared/format-table.c`, `src/shared/group-record.c`, `src/shared/journal-util.c`, `src/shared/libarchive-util.c`, `src/shared/logs-show.c`, `src/shared/machine-bind-user.c`, `src/shared/mount-util.c`, `src/shared/osc-context.c`, `src/shared/shift-uid.c`, `src/shared/specifier.c`, `src/shared/tar-util.c`, `src/shared/user-record-nss.c`, `src/shared/user-record-show.c`, `src/shared/user-record.c`, `src/shared/userdb-dropin.c`, `src/shared/userdb.c`, `src/shared/wall.c`, `src/systemctl/systemctl-logind.c`, `src/sysusers/sysusers.c`, `src/test/test-acl-util.c`, `src/test/test-chase.c`, `src/test/test-condition.c`, `src/test/test-creds.c`, `src/test/test-display-quota.c`, `src/test/test-execute.c`, `src/test/test-ipcrm.c`, `src/test/test-load-fragment.c`, `src/test/test-namespace.c`, `src/test/test-osc-context.c`, `src/test/test-process-util.c`, `src/test/test-rlimit-util.c`, `src/test/test-shift-uid.c`, `src/test/test-socket-util.c`, `src/test/test-unit-name.c`, `src/test/test-user-util.c`, `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-builtin-uaccess.c`, `src/udev/udev-dump.c`, `src/udev/udev-event.c`, `src/udev/udev-node.c`, `src/udev/udev-rules.c`, `src/userdb/userdbctl.c`, `src/userdb/userwork.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/test-xdg-autostart.c`, `src/xdg-autostart-generator/xdg-autostart-service.c`

## src/basic/utf8.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.0-or-later
- Language: c
- Symbols:
  - `unichar_is_control` (function, line 30) `static bool unichar_is_control(char32_t ch)`
  - `utf8_encoded_expected_len` (function, line 43) `static size_t utf8_encoded_expected_len(uint8_t c)`
  - `utf8_encoded_to_unichar` (function, line 61) `int utf8_encoded_to_unichar(const char *str, char32_t *ret_unichar)`
  - `utf8_is_printable_newline` (function, line 104) `bool utf8_is_printable_newline(const char* str, size_t length, bool allow_newline)`
  - `utf8_is_valid_n` (function, line 128) `char* utf8_is_valid_n(const char *str, size_t len_bytes)`
  - `utf8_escape_invalid` (function, line 151) `char* utf8_escape_invalid(const char *str)`
  - `utf8_char_console_width` (function, line 177) `int utf8_char_console_width(const char *str)`
  - `utf8_escape_non_printable_full` (function, line 193) `char* utf8_escape_non_printable_full(const char *str, size_t console_width, bool force_ellipsis)`
  - `ascii_is_valid_n` (function, line 269) `char* ascii_is_valid_n(const char *str, size_t len)`
  - `utf8_to_ascii` (function, line 282) `int utf8_to_ascii(const char *str, char replacement_char, char **ret)`
  - `utf16_to_utf8` (function, line 357) `char* utf16_to_utf8(const char16_t *s, size_t length /* bytes! */)`
  - `utf16_encode_unichar` (function, line 421) `size_t utf16_encode_unichar(char16_t *out, char32_t c)`
  - `utf8_to_utf16` (function, line 443) `char16_t *utf8_to_utf16(const char *s, size_t length)`
  - `char16_strlen` (function, line 491) `size_t char16_strlen(const char16_t *s)`
  - `char16_strsize` (function, line 502) `size_t char16_strsize(const char16_t *s)`
  - `utf8_unichar_to_encoded_len` (function, line 507) `static int utf8_unichar_to_encoded_len(char32_t unichar)`
  - `utf8_encoded_valid_unichar` (function, line 524) `int utf8_encoded_valid_unichar(const char *str, size_t length /* bytes */)`
  - `utf8_n_codepoints` (function, line 566) `size_t utf8_n_codepoints(const char *str)`
  - `utf8_console_width` (function, line 585) `size_t utf8_console_width(const char *str)`
  - `utf8_last_length` (function, line 608) `size_t utf8_last_length(const char *s, size_t n)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/gunicode.h`, `src/basic/hexdecoct.h`, `src/basic/string-util.h`, `src/basic/utf8.h`

## src/basic/utf8.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `utf8_is_valid` (function, line 12) `static inline char* utf8_is_valid(const char *str)`
  - `ascii_is_valid` (function, line 17) `static inline char* ascii_is_valid(const char *str)`
  - `utf8_escape_non_printable` (function, line 28) `static inline char* utf8_escape_non_printable(const char *str)`
  - `utf16_is_surrogate` (function, line 44) `static inline bool utf16_is_surrogate(char16_t c)`
  - `utf16_is_trailing_surrogate` (function, line 48) `static inline bool utf16_is_trailing_surrogate(char16_t c)`
  - `utf16_surrogate_pair_to_unichar` (function, line 52) `static inline char32_t utf16_surrogate_pair_to_unichar(char16_t lead, char16_t trail)`
  - `utf8_to_ascii` (function, line 21) `int utf8_to_ascii(const char *str, char replacement_char, char **ret);`
  - `utf8_escape_invalid` (function, line 26) `char* utf8_escape_invalid(const char *s);`
  - `utf8_escape_non_printable_full` (function, line 27) `char* utf8_escape_non_printable_full(const char *str, size_t console_width, bool force_ellipsis);`
  - `utf8_encode_unichar` (function, line 32) `size_t utf8_encode_unichar(char *out_utf8, char32_t g);`
  - `utf16_encode_unichar` (function, line 33) `size_t utf16_encode_unichar(char16_t *out, char32_t c);`
  - `utf16_to_utf8` (function, line 35) `char* utf16_to_utf8(const char16_t *s, size_t length /* bytes! */);`
  - `utf8_to_utf16` (function, line 36) `char16_t *utf8_to_utf16(const char *s, size_t length);`
  - `utf8_encoded_to_unichar` (function, line 42) `int utf8_encoded_to_unichar(const char *str, char32_t *ret_unichar);`
  - `UTF8_REPLACEMENT_CHARACTER` (macro, line 6) `#define UTF8_REPLACEMENT_CHARACTER`
  - `UTF8_BYTE_ORDER_MARK` (macro, line 7) `#define UTF8_BYTE_ORDER_MARK`
  - `utf8_is_printable` (macro, line 24) `#define utf8_is_printable(str, length)`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/basic/confidential-virt.c`, `src/basic/device-nodes.c`, `src/basic/efivars.c`, `src/basic/env-file.c`, `src/basic/env-util.c`, `src/basic/escape.c`, `src/basic/extract-word.c`, `src/basic/locale-util.c`, `src/basic/log.c`, `src/basic/memfd-util.c`, `src/basic/os-util.c`, `src/basic/string-util.c`, `src/basic/strv.c`, `src/basic/terminal-util.c`, `src/basic/user-util.c`, `src/basic/utf8.c`, `src/boot/fuzz-bcd.c`, `src/boot/test-bcd.c`, `src/bootctl/bootctl-install.c`, `src/bootctl/bootctl-set-efivar.c`, `src/bootctl/bootctl.c`, `src/core/dbus-execute.c`, `src/core/fuzz-unit-file.c`, `src/core/main.c`, `src/core/mount.c`, `src/core/service.c`, `src/fundamental/chid-fundamental.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/journal-remote/journal-upload-journal.c`, `src/libsystemd-network/dhcp-option.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-device/sd-device.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-dnssd.c`, `src/resolve/resolved-util.c`, `src/shared/ask-password-api.c`, `src/shared/boot-entry.c`, `src/shared/conf-parser.c`, `src/shared/dns-domain.c`, `src/shared/dns-packet.c`, `src/shared/efi-api.c`, `src/shared/efi-loader.c`, `src/shared/format-table.c`, `src/shared/gpt.c`, `src/shared/kbd-util.c`, `src/shared/logs-show.c`, `src/shared/mkfs-util.c`, `src/shared/parse-helpers.c`, `src/shared/pretty-print.c`, `src/shared/reboot-util.c`, `src/shared/udev-util.c`, `src/shared/user-record-nss.c`, `src/shared/varlink-io.systemd.service.c`, `src/shared/web-util.c`, `src/systemctl/systemctl-show.c`, `src/sysupdate/sysupdate-resource.c`, `src/sysupdate/sysupdate.c`, `src/sysupdate/sysupdated.c`, `src/test/test-ellipsize.c`, `src/test/test-gunicode.c`, `src/test/test-utf8.c`, `src/udev/dmi_memory_id/dmi_memory_id.c`, `src/udev/net/link-config.c`, `src/udev/scsi_id/scsi_id.c`, `src/udev/udev-builtin-net_id.c`, `src/udev/v4l_id/v4l_id.c`, `src/validatefs/validatefs.c`, `src/vmspawn/vmspawn.c`

## src/basic/virt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cpuid_table_entry` (struct, line 837)
  - `detect_vm_cpuid` (function, line 32) `static Virtualization detect_vm_cpuid(void)`
  - `detect_vm_device_tree` (function, line 99) `static Virtualization detect_vm_device_tree(void)`
  - `FOREACH_DIRENT` (function, line 120) `FOREACH_DIRENT(de, dir, return log_debug_errno(errno, "Failed to enumerate /proc/device-tree/ con...`
  - `detect_vm_dmi_vendor` (function, line 163) `static Virtualization detect_vm_dmi_vendor(void)`
  - `STRV_FOREACH` (function, line 198) `STRV_FOREACH(vendor, dmi_vendors)`
  - `FOREACH_ELEMENT` (function, line 207) `FOREACH_ELEMENT(dmi_vendor, dmi_vendor_table)
                        if (startswith(s, dmi_vendo...`
  - `detect_vm_smbios` (function, line 217) `static int detect_vm_smbios(void)`
  - `detect_vm_dmi` (function, line 254) `static Virtualization detect_vm_dmi(void)`
  - `detect_vm_xen_dom0` (function, line 308) `static int detect_vm_xen_dom0(void)`
  - `detect_vm_xen` (function, line 358) `static Virtualization detect_vm_xen(void)`
  - `detect_vm_hypervisor` (function, line 369) `static Virtualization detect_vm_hypervisor(void)`
  - `detect_vm_uml` (function, line 387) `static Virtualization detect_vm_uml(void)`
  - `detect_vm_zvm` (function, line 426) `static Virtualization detect_vm_zvm(void)`
  - `detect_vm` (function, line 450) `Virtualization detect_vm(void)`
  - `running_in_pidns` (function, line 596) `static int running_in_pidns(void)`
  - `detect_container_files` (function, line 606) `static Virtualization detect_container_files(void)`
  - `FOREACH_ELEMENT` (function, line 619) `FOREACH_ELEMENT(file, container_file_table)`
  - `detect_container` (function, line 632) `Virtualization detect_container(void)`
  - `detect_virtualization` (function, line 780) `Virtualization detect_virtualization(void)`
  - `running_in_userns` (function, line 790) `int running_in_userns(void)`
  - `running_in_chroot` (function, line 800) `int running_in_chroot(void)`
  - `given_flag_in_set` (function, line 911) `static bool given_flag_in_set(const char *flag, const struct cpuid_table_entry *set, size_t set_s...`
  - `real_has_cpu_with_flag` (function, line 920) `static bool real_has_cpu_with_flag(const char *flag)`
  - `has_cpu_with_flag` (function, line 952) `bool has_cpu_with_flag(const char *flag)`
  - `XENFEAT_dom0` (macro, line 305) `#define XENFEAT_dom0`
  - `PATH_FEATURES` (macro, line 306) `#define PATH_FEATURES`
- Depends on: `src/basic/alloc-util.h`, `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/virt.h`, `src/include/musl/stdlib.h`

## src/basic/virt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Virtualization` (enum, line 6)
  - `VIRTUALIZATION_IS_VM` (function, line 50) `static inline bool VIRTUALIZATION_IS_VM(Virtualization x)`
  - `VIRTUALIZATION_IS_CONTAINER` (function, line 54) `static inline bool VIRTUALIZATION_IS_CONTAINER(Virtualization x)`
  - `running_in_userns` (function, line 62) `int running_in_userns(void);`
  - `running_in_chroot` (function, line 63) `int running_in_chroot(void);`
  - `has_cpu_with_flag` (function, line 66) `bool has_cpu_with_flag(const char *flag);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/analyze/analyze-chid.c`, `src/basic/audit-util.c`, `src/basic/efivars.c`, `src/basic/proc-cmdline.c`, `src/basic/virt.c`, `src/bless-boot/bless-boot-generator.c`, `src/bless-boot/bless-boot.c`, `src/bootctl/bootctl-util.c`, `src/bootctl/bootctl.c`, `src/cgtop/cgtop.c`, `src/core/bpf-firewall.c`, `src/core/cgroup.c`, `src/core/crash-handler.c`, `src/core/dbus-manager.c`, `src/core/emergency-action.c`, `src/core/import-creds.c`, `src/core/job.c`, `src/core/kmod-setup.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/swap.c`, `src/core/timer.c`, `src/core/varlink-manager.c`, `src/detect-virt/detect-virt.c`, `src/fstab-generator/fstab-generator.c`, `src/getty-generator/getty-generator.c`, `src/gpt-auto-generator/gpt-auto-generator.c`, `src/home/homework.c`, `src/hostname/hostnamed.c`, `src/libsystemd/sd-device/test-sd-device.c`, `src/libsystemd/sd-id128/id128-util.c`, `src/login/logind-dbus.c`, `src/mute-console/mute-console.c`, `src/network/networkctl-config-file.c`, `src/run/run.c`, `src/shared/condition.c`, `src/shared/coredump-util.c`, `src/shared/find-esp.c`, `src/shared/machine-id-setup.c`, `src/shared/mount-setup.c`, `src/shared/reboot-util.c`, `src/shared/smbios11.c`, `src/shared/tpm2-util.c`, `src/shared/verbs.c`, `src/shutdown/shutdown.c`, `src/shutdown/umount.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-issue.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-main.c`, `src/test/test-architecture.c`, `src/test/test-argv-util.c`, `src/test/test-barrier.c`, `src/test/test-bpf-firewall.c`, `src/test/test-bpf-foreign-programs.c`, `src/test/test-condition.c`, `src/test/test-execute.c`, `src/test/test-fs-util.c`, `src/test/test-loop-block.c`, `src/test/test-mount-util.c`, `src/test/test-mountpoint-util.c`, `src/test/test-mstack.c`, `src/test/test-namespace.c`, `src/test/test-process-util.c`, `src/test/test-reread-partition-table.c`, `src/test/test-seccomp.c`, `src/test/test-socket-bind.c`, `src/test/test-tables.c`, `src/test/test-tpm2.c`, `src/test/test-uid-range.c`, `src/tmpfiles/tmpfiles.c`, `src/udev/udev-rules.c`, `src/udev/udevadm-control.c`, `src/udev/udevadm-monitor.c`, `src/udev/udevadm-settle.c`, `src/udev/udevadm-trigger.c`, `src/userdb/userdbctl.c`

## src/basic/xattr-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `normalize_and_maybe_pin_inode` (function, line 23) `static int normalize_and_maybe_pin_inode(
                int *fd,
                const char **p...`
  - `getxattr_pinned_internal` (function, line 75) `static ssize_t getxattr_pinned_internal(
                int fd,
                const char *path...`
  - `getxattr_at_malloc` (function, line 105) `int getxattr_at_malloc(
                int fd,
                const char *path,
               ...`
  - `getxattr_at_bool` (function, line 177) `int getxattr_at_bool(int fd, const char *path, const char *name, int at_flags)`
  - `getxattr_at_strv` (function, line 188) `int getxattr_at_strv(int fd, const char *path, const char *name, int at_flags, char ***ret_strv)`
  - `listxattr_pinned_internal` (function, line 207) `static int listxattr_pinned_internal(
                int fd,
                const char *path,
 ...`
  - `listxattr_at_malloc` (function, line 239) `int listxattr_at_malloc(int fd, const char *path, int at_flags, char **ret)`
  - `xsetxattr_full` (function, line 285) `int xsetxattr_full(
                int fd,
                const char *path,
                int...`
  - `xsetxattr_strv` (function, line 341) `int xsetxattr_strv(int fd, const char *path, int at_flags, const char *name, char * const *l)`
  - `xremovexattr` (function, line 355) `int xremovexattr(int fd, const char *path, int at_flags, const char *name)`
  - `parse_crtime` (function, line 392) `static int parse_crtime(le64_t le, usec_t *ret)`
  - `getcrtime_at` (function, line 408) `int getcrtime_at(
                int fd,
                const char *path,
                int a...`
  - `fd_setcrtime` (function, line 468) `int fd_setcrtime(int fd, usec_t usec)`
  - `xattr_is_acl` (function, line 482) `bool xattr_is_acl(const char *name)`
  - `xattr_is_selinux` (function, line 489) `bool xattr_is_selinux(const char *name)`
  - `Linux` (function, line 423) `* on Linux (or more strictly speaking: a concept that only recently got supported in the API, it was * implemented on various file systems on the lower level since a while, but never was accessible). `
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/sparse-endian.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/xattr-util.h`, `src/include/override/fcntl.h`, `src/include/override/sys/xattr.h`

## src/basic/xattr-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `getxattr_malloc` (function, line 7) `static inline int getxattr_malloc(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `lgetxattr_malloc` (function, line 10) `static inline int lgetxattr_malloc(const char *path, const char *name, char **ret, size_t *ret_size)`
  - `fgetxattr_malloc` (function, line 13) `static inline int fgetxattr_malloc(int fd, const char *name, char **ret, size_t *ret_size)`
  - `listxattr_malloc` (function, line 21) `static inline int listxattr_malloc(const char *path, char **ret)`
  - `llistxattr_malloc` (function, line 24) `static inline int llistxattr_malloc(const char *path, char **ret)`
  - `flistxattr_malloc` (function, line 27) `static inline int flistxattr_malloc(int fd, char **ret)`
  - `xsetxattr` (function, line 39) `static inline int xsetxattr(
                int fd,
                const char *path,
          ...`
  - `fd_getcrtime` (function, line 54) `static inline int fd_getcrtime(int fd, usec_t *ret)`
  - `getxattr_at_malloc` (function, line 6) `int getxattr_at_malloc(int fd, const char *path, const char *name, int at_flags, char **ret, size_t *ret_size);`
  - `getxattr_at_bool` (function, line 17) `int getxattr_at_bool(int fd, const char *path, const char *name, int at_flags);`
  - `getxattr_at_strv` (function, line 18) `int getxattr_at_strv(int fd, const char *path, const char *name, int at_flags, char ***ret_strv);`
  - `listxattr_at_malloc` (function, line 20) `int listxattr_at_malloc(int fd, const char *path, int at_flags, char **ret);`
  - `xsetxattr_full` (function, line 31) `int xsetxattr_full( int fd, const char *path, int at_flags, const char *name, const char *value, size_t size, int xattr_flags);`
  - `xsetxattr_strv` (function, line 48) `int xsetxattr_strv(int fd, const char *path, int at_flags, const char *name, char * const *l);`
  - `xremovexattr` (function, line 50) `int xremovexattr(int fd, const char *path, int at_flags, const char *name);`
  - `fd_setcrtime` (function, line 52) `int fd_setcrtime(int fd, usec_t usec);`
  - `getcrtime_at` (function, line 53) `int getcrtime_at(int fd, const char *path, int at_flags, usec_t *ret);`
  - `xattr_is_acl` (function, line 58) `bool xattr_is_acl(const char *name);`
  - `xattr_is_selinux` (function, line 59) `bool xattr_is_selinux(const char *name);`
- Depends on: `src/basic/basic-forward.h`
- Imported by: `src/basic/cgroup-util.c`, `src/basic/os-util.c`, `src/basic/xattr-util.c`, `src/home/homework-fscrypt.c`, `src/import/pull-job.c`, `src/libsystemd/sd-journal/journal-file.c`, `src/libsystemd/sd-journal/journal-vacuum.c`, `src/random-seed/random-seed-tool.c`, `src/repart/repart.c`, `src/shared/cgroup-show.c`, `src/shared/chown-recursive.c`, `src/shared/copy.c`, `src/shared/discover-image.c`, `src/shared/dissect-image.c`, `src/shared/smack-util.c`, `src/shared/tar-util.c`, `src/test/test-copy.c`, `src/test/test-xattr-util.c`, `src/tmpfiles/tmpfiles.c`, `src/validatefs/validatefs.c`
