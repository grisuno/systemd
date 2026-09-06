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

## src/hibernate-resume/hibernate-resume-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFIHibernateLocation` (struct, line 10)
  - `HibernateInfo` (struct, line 32)

## src/hibernate-resume/hibernate-resume-generator.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_proc_cmdline_item` (function, line 26) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `add_dissected_swap_cryptsetup` (function, line 61) `static int add_dissected_swap_cryptsetup(void)`
  - `process_resume` (function, line 110) `static int process_resume(const HibernateInfo *info)`
  - `run` (function, line 154) `static int run(const char *dest, const char *dest_early, const char *dest_late)`
  - `DISSECTED_SWAP_LUKS_DEVICE` (macro, line 58)
  - `DISSECTED_SWAP_LUKS_DEVICE_UNIT` (macro, line 60)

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
