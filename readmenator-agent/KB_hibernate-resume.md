# Subsystem: hibernate-resume

## src/hibernate-resume/hibernate-resume-config.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `KernelHibernateLocation` (struct, line 17)
  - `kernel_hibernate_location_free` (function, line 22) `static KernelHibernateLocation* kernel_hibernate_location_free(KernelHibernateLocation *k)`
  - `efi_hibernate_location_free` (function, line 33) `EFIHibernateLocation* efi_hibernate_location_free(EFIHibernateLocation *e)`
  - `hibernate_info_done` (function, line 47) `void hibernate_info_done(HibernateInfo *info)`
  - `parse_proc_cmdline_item` (function, line 54) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `get_kernel_hibernate_location` (function, line 87) `static int get_kernel_hibernate_location(KernelHibernateLocation **ret)`
  - `validate_efi_hibernate_location` (function, line 117) `static bool validate_efi_hibernate_location(EFIHibernateLocation *e)`
  - `get_efi_hibernate_location` (function, line 144) `int get_efi_hibernate_location(EFIHibernateLocation **ret)`
  - `compare_hibernate_location_and_warn` (function, line 212) `void compare_hibernate_location_and_warn(const HibernateInfo *info)`
  - `acquire_hibernate_info` (function, line 240) `int acquire_hibernate_info(HibernateInfo *ret)`
  - `free` (function, line 26) `free(k->device);`
  - `mfree` (function, line 28) `return mfree(k);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 31) `DEFINE_TRIVIAL_CLEANUP_FUNC(KernelHibernateLocation*, kernel_hibernate_location_free);`
  - `assert` (function, line 49) `assert(info);`
  - `free_and_replace` (function, line 70) `free_and_replace(k->device, d);`
  - `log_notice` (function, line 131) `log_notice("HibernateLocation system identifier doesn't match currently running system, would not resume from it.");`
  - `log_debug_errno` (function, line 169) `log_debug_errno(r, "EFI variable HibernateLocation is not set, skipping.");`
  - `log_info` (function, line 186) `log_info("Reported hibernation image:%s%s%s%s%s%s%s%s%s%s UUID="SD_ID128_UUID_FORMAT_STR" offset=%"PRIu64, e->id ? " ID=" : "", strempty(e->id), e->image_id ? " IMAGE_ID=" : "", strempty(e->image_id),`
- Depends on: `src/basic/alloc-util.h`, `src/basic/device-nodes.h`, `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/fstab-util.h`, `src/systemd/sd-json.h`

## src/hibernate-resume/hibernate-resume-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFIHibernateLocation` (struct, line 10)
  - `HibernateInfo` (struct, line 32)
  - `KernelHibernateLocation` (type_alias, line 7) `typedef struct KernelHibernateLocation KernelHibernateLocation;`
  - `efi_hibernate_location_free` (function, line 26) `EFIHibernateLocation* efi_hibernate_location_free(EFIHibernateLocation *e);`
  - `get_efi_hibernate_location` (function, line 29) `int get_efi_hibernate_location(EFIHibernateLocation **ret);`
  - `hibernate_info_done` (function, line 39) `void hibernate_info_done(HibernateInfo *info);`
  - `acquire_hibernate_info` (function, line 41) `int acquire_hibernate_info(HibernateInfo *ret);`
  - `compare_hibernate_location_and_warn` (function, line 43) `void compare_hibernate_location_and_warn(const HibernateInfo *info);`
- Depends on: `src/shared/shared-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`

## src/hibernate-resume/hibernate-resume-generator.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 26) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `add_dissected_swap_cryptsetup` (function, line 61) `static int add_dissected_swap_cryptsetup(void)`
  - `process_resume` (function, line 110) `static int process_resume(const HibernateInfo *info)`
  - `run` (function, line 154) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 23) `STATIC_DESTRUCTOR_REGISTER(arg_resume_options, freep);`
  - `assert` (function, line 28) `assert(key);`
  - `log_warning` (function, line 49) `log_warning("'noresume' kernel command line option specified with an argument, ignoring.");`
  - `fputs` (function, line 79) `fputs("Before=umount.target cryptsetup.target\n" "Conflicts=umount.target\n" "BindsTo="DISSECTED_SWAP_LUKS_DEVICE_UNIT"\n" "After="DISSECTED_SWAP_LUKS_DEVICE_UNIT"\n", f);`
  - `efi_measured_uki` (function, line 89) `efi_measured_uki(LOG_DEBUG) > 0 ? "tpm2-device=auto" : NULL);`
  - `generator_add_symlink` (function, line 102) `return generator_add_symlink(arg_dest_late, DISSECTED_SWAP_LUKS_DEVICE_UNIT, "wants", "systemd-cryptsetup@swap.service");`
  - `log_debug_errno` (function, line 105) `return log_debug_errno(SYNTHETIC_ERRNO(EOPNOTSUPP), "systemd-hibernate-resume-generator was compiled without libcryptsetup support, " "not generating cryptsetup unit for " DISSECTED_SWAP_LUKS_DEVICE "`
  - `log_debug` (function, line 164) `log_debug("Not running in initrd, exiting.");`
  - `log_info` (function, line 178) `log_info("Found 'noresume' on the kernel command line, exiting.");`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (function, line 192) `DEFINE_MAIN_GENERATOR_FUNCTION(run);`
  - `DISSECTED_SWAP_LUKS_DEVICE` (macro, line 58) `#define DISSECTED_SWAP_LUKS_DEVICE`
  - `DISSECTED_SWAP_LUKS_DEVICE_UNIT` (macro, line 60) `#define DISSECTED_SWAP_LUKS_DEVICE_UNIT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/static-destruct.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/shared/dropin.h`, `src/shared/efi-loader.h`, `src/shared/generator.h`

## src/hibernate-resume/hibernate-resume.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 22) `static int help(void)`
  - `parse_argv` (function, line 44) `static int parse_argv(int argc, char *argv[])`
  - `setup_hibernate_info_and_warn` (function, line 91) `static int setup_hibernate_info_and_warn(void)`
  - `action_clear` (function, line 107) `static int action_clear(void)`
  - `run` (function, line 125) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 20) `STATIC_DESTRUCTOR_REGISTER(arg_info, hibernate_info_done);`
  - `printf` (function, line 30) `printf("%s [OPTIONS...] [DEVICE [OFFSET]]\n" "\n%sInitiate resume from hibernation.%s\n\n" " -h --help Show this help\n" " --version Show package version\n" " --clear Clear hibernation storage informa`
  - `assert` (function, line 60) `assert(argc >= 0);`
  - `version` (function, line 70) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 80) `default: assert_not_reached();`
  - `log_info_errno` (function, line 97) `log_info_errno(r, "No resume device found, exiting.");`
  - `compare_hibernate_location_and_warn` (function, line 102) `compare_hibernate_location_and_warn(&arg_info);`
  - `log_setup` (function, line 129) `log_setup();`
  - `umask` (function, line 138) `umask(0022);`
  - `log_full_errno` (function, line 174) `log_full_errno(r < 0 || arg_info.efi ? LOG_WARNING : LOG_INFO, r < 0 ? r : SYNTHETIC_ERRNO(ENOENT), "Unable to resume from device '%s' (" DEVNUM_FORMAT_STR ") offset %" PRIu64 ", continuing boot proce`
  - `DEFINE_MAIN_FUNCTION` (function, line 180) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/include/musl/getopt.h`, `src/shared/hibernate-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`
