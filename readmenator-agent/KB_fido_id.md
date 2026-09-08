# Subsystem: fido_id

## src/udev/fido_id/fido_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 27) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 58) `static int run(int argc, char **argv)`
  - `printf` (function, line 39) `printf("%s [OPTIONS...] SYSFS_PATH\n\n" " -h --help Show this help text\n" " --version Show package version\n", program_invocation_short_name);`
  - `version` (function, line 45) `return version();`
  - `assert_not_reached` (function, line 48) `default: assert_not_reached();`
  - `log_setup` (function, line 70) `log_setup();`
  - `DEFINE_MAIN_FUNCTION` (function, line 122) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hid.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`, `src/udev/fido_id/fido_id_desc.h`

## src/udev/fido_id/fido_id_desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HID_RPTDESC_FIRST_BYTE_LONG_ITEM` (macro, line 5) `#define HID_RPTDESC_FIRST_BYTE_LONG_ITEM`
  - `HID_RPTDESC_TYPE_GLOBAL` (macro, line 7) `#define HID_RPTDESC_TYPE_GLOBAL`
  - `HID_RPTDESC_TYPE_LOCAL` (macro, line 8) `#define HID_RPTDESC_TYPE_LOCAL`
  - `HID_RPTDESC_TAG_USAGE_PAGE` (macro, line 9) `#define HID_RPTDESC_TAG_USAGE_PAGE`
  - `HID_RPTDESC_TAG_USAGE` (macro, line 10) `#define HID_RPTDESC_TAG_USAGE`
  - `FIDO_FULL_USAGE_CTAPHID` (macro, line 18) `#define FIDO_FULL_USAGE_CTAPHID`
- Depends on: `src/udev/fido_id/fido_id_desc.h`

## src/udev/fido_id/fido_id_desc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `is_fido_security_token_desc` (function, line 6) `int is_fido_security_token_desc(const uint8_t *desc, size_t desc_len);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/fido_id/fido_id.c`, `src/udev/fido_id/fido_id_desc.c`, `src/udev/fido_id/fuzz-fido-id-desc.c`, `src/udev/fido_id/test-fido-id-desc.c`

## src/udev/fido_id/fuzz-fido-id-desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `fuzz_setup_logging` (function, line 9) `fuzz_setup_logging();`
- Depends on: `src/fuzz/fuzz.h`, `src/include/uapi/linux/hid.h`, `src/udev/fido_id/fido_id_desc.h`

## src/udev/fido_id/test-fido-id-desc.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(is_fido_security_token_desc__fido)`
  - `TEST` (function, line 26) `TEST(is_fido_security_token_desc__non_fido)`
  - `TEST` (function, line 53) `TEST(is_fido_security_token_desc__invalid)`
  - `assert_se` (function, line 12) `assert_se(is_fido_security_token_desc(FIDO_HID_DESC_1, sizeof(FIDO_HID_DESC_1)) > 0);`
  - `DEFINE_TEST_MAIN` (function, line 75) `DEFINE_TEST_MAIN(LOG_INFO);`
- Depends on: `src/shared/tests.h`, `src/udev/fido_id/fido_id_desc.h`
