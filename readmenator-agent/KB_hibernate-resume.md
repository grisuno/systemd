# Subsystem: hibernate-resume

## src/hibernate-resume/hibernate-resume-config.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `KernelHibernateLocation` (struct, line 17)
  - `kernel_hibernate_location_free` (function, line 23) `static KernelHibernateLocation* kernel_hibernate_location_free(KernelHibernateLocation *k)`
  - `efi_hibernate_location_free` (function, line 34) `EFIHibernateLocation* efi_hibernate_location_free(EFIHibernateLocation *e)`
  - `hibernate_info_done` (function, line 48) `void hibernate_info_done(HibernateInfo *info)`
  - `parse_proc_cmdline_item` (function, line 55) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `get_kernel_hibernate_location` (function, line 88) `static int get_kernel_hibernate_location(KernelHibernateLocation **ret)`
  - `validate_efi_hibernate_location` (function, line 117) `static bool validate_efi_hibernate_location(EFIHibernateLocation *e)`
  - `get_efi_hibernate_location` (function, line 145) `int get_efi_hibernate_location(EFIHibernateLocation **ret)`
  - `compare_hibernate_location_and_warn` (function, line 213) `void compare_hibernate_location_and_warn(const HibernateInfo *info)`
  - `acquire_hibernate_info` (function, line 241) `int acquire_hibernate_info(HibernateInfo *ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/device-nodes.h`, `src/basic/efivars.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/libsystemd/sd-json/json-util.h`, `src/shared/fstab-util.h`, `src/systemd/sd-json.h`

## src/hibernate-resume/hibernate-resume-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFIHibernateLocation` (struct, line 10)
  - `HibernateInfo` (struct, line 32)
  - `KernelHibernateLocation` (type_alias, line 7) `typedef struct KernelHibernateLocation KernelHibernateLocation;`
  - `efi_hibernate_location_free` (function, line 27) `EFIHibernateLocation* efi_hibernate_location_free(EFIHibernateLocation *e);`
  - `get_efi_hibernate_location` (function, line 30) `int get_efi_hibernate_location(EFIHibernateLocation **ret);`
  - `hibernate_info_done` (function, line 40) `void hibernate_info_done(HibernateInfo *info);`
  - `acquire_hibernate_info` (function, line 42) `int acquire_hibernate_info(HibernateInfo *ret);`
  - `compare_hibernate_location_and_warn` (function, line 44) `void compare_hibernate_location_and_warn(const HibernateInfo *info);`
- Depends on: `src/shared/shared-forward.h`, `src/systemd/sd-id128.h`
- Imported by: `src/hibernate-resume/hibernate-resume-config.c`, `src/hibernate-resume/hibernate-resume-generator.c`, `src/hibernate-resume/hibernate-resume.c`

## src/hibernate-resume/hibernate-resume-generator.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 27) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `add_dissected_swap_cryptsetup` (function, line 62) `static int add_dissected_swap_cryptsetup(void)`
  - `process_resume` (function, line 111) `static int process_resume(const HibernateInfo *info)`
  - `run` (function, line 155) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `DISSECTED_SWAP_LUKS_DEVICE` (macro, line 59) `#define DISSECTED_SWAP_LUKS_DEVICE`
  - `DISSECTED_SWAP_LUKS_DEVICE_UNIT` (macro, line 60) `#define DISSECTED_SWAP_LUKS_DEVICE_UNIT`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/proc-cmdline.h`, `src/basic/special.h`, `src/basic/static-destruct.h`, `src/basic/string-util.h`, `src/basic/unit-name.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/shared/dropin.h`, `src/shared/efi-loader.h`, `src/shared/generator.h`

## src/hibernate-resume/hibernate-resume.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 23) `static int help(void)`
  - `parse_argv` (function, line 45) `static int parse_argv(int argc, char *argv[])`
  - `setup_hibernate_info_and_warn` (function, line 92) `static int setup_hibernate_info_and_warn(void)`
  - `action_clear` (function, line 108) `static int action_clear(void)`
  - `run` (function, line 126) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/initrd-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/static-destruct.h`, `src/hibernate-resume/hibernate-resume-config.h`, `src/include/musl/getopt.h`, `src/shared/hibernate-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`
