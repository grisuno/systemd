# Subsystem: fido_id

## src/udev/fido_id/fido_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_argv` (function, line 27) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 58) `static int run(int argc, char **argv)`

## src/udev/fido_id/fido_id_desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HID_RPTDESC_FIRST_BYTE_LONG_ITEM` (macro, line 5)
  - `HID_RPTDESC_TYPE_GLOBAL` (macro, line 7)
  - `HID_RPTDESC_TYPE_LOCAL` (macro, line 8)
  - `HID_RPTDESC_TAG_USAGE_PAGE` (macro, line 9)
  - `HID_RPTDESC_TAG_USAGE` (macro, line 10)
  - `FIDO_FULL_USAGE_CTAPHID` (macro, line 18)

## src/udev/fido_id/fido_id_desc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/udev/fido_id/fuzz-fido-id-desc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 7) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/udev/fido_id/test-fido-id-desc.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 5) `TEST(is_fido_security_token_desc__fido)`
  - `TEST` (function, line 26) `TEST(is_fido_security_token_desc__non_fido)`
  - `TEST` (function, line 53) `TEST(is_fido_security_token_desc__invalid)`
