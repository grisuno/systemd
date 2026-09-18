# Subsystem: fido_id

## src/udev/fido_id/fido_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 28) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 59) `static int run(int argc, char **argv)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hid.h`, `src/libsystemd/sd-device/device-private.h`, `src/libsystemd/sd-device/device-util.h`, `src/shared/main-func.h`, `src/shared/udev-util.h`, `src/udev/fido_id/fido_id_desc.h`

## src/udev/fido_id/fido_id_desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HID_RPTDESC_FIRST_BYTE_LONG_ITEM` (macro, line 6) `#define HID_RPTDESC_FIRST_BYTE_LONG_ITEM`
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
  - `is_fido_security_token_desc` (function, line 7) `int is_fido_security_token_desc(const uint8_t *desc, size_t desc_len);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/udev/fido_id/fido_id.c`, `src/udev/fido_id/fido_id_desc.c`, `src/udev/fido_id/fuzz-fido-id-desc.c`, `src/udev/fido_id/test-fido-id-desc.c`

## src/udev/fido_id/fuzz-fido-id-desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 8) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/fuzz/fuzz.h`, `src/include/uapi/linux/hid.h`, `src/udev/fido_id/fido_id_desc.h`

## src/udev/fido_id/test-fido-id-desc.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 6) `TEST(is_fido_security_token_desc__fido)`
  - `TEST` (function, line 27) `TEST(is_fido_security_token_desc__non_fido)`
  - `TEST` (function, line 54) `TEST(is_fido_security_token_desc__invalid)`
- Depends on: `src/shared/tests.h`, `src/udev/fido_id/fido_id_desc.h`
