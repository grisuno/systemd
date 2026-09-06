# Subsystem: proto

## src/boot/proto/block-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_BLOCK_IO_PROTOCOL` (struct, line 10)
  - `EFI_BLOCK_IO_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/cc-measurement.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_CC_MEASUREMENT_PROTOCOL` (struct, line 52)
  - `EFI_CC_MEASUREMENT_PROTOCOL_GUID` (macro, line 12)
  - `EFI_CC_EVENT_HEADER_VERSION` (macro, line 15)
  - `EFI_CC_EVENT_LOG_FORMAT_TCG_2` (macro, line 17)

## src/boot/proto/console-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_CONSOLE_CONTROL_PROTOCOL` (struct, line 16)
  - `EFI_CONSOLE_CONTROL_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/device-path.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_DEVICE_PATH_PROTOCOL_GUID` (macro, line 5)
  - `EFI_DEVICE_PATH_TO_TEXT_PROTOCOL_GUID` (macro, line 8)
  - `EFI_DEVICE_PATH_FROM_TEXT_PROTOCOL_GUID` (macro, line 10)
  - `MBR_TYPE_PCAT` (macro, line 56)
  - `MBR_TYPE_EFI_PARTITION_TABLE_HEADER` (macro, line 58)
  - `NO_DISK_SIGNATURE` (macro, line 59)
  - `SIGNATURE_TYPE_MBR` (macro, line 60)
  - `SIGNATURE_TYPE_GUID` (macro, line 61)

## src/boot/proto/dt-fixup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_DT_FIXUP_PROTOCOL` (struct, line 23)
  - `EFI_DTB_TABLE_GUID` (macro, line 5)
  - `EFI_DT_FIXUP_PROTOCOL_GUID` (macro, line 8)
  - `EFI_DT_FIXUP_PROTOCOL_REVISION` (macro, line 10)
  - `EFI_DT_APPLY_FIXUPS` (macro, line 14)
  - `EFI_DT_RESERVE_MEMORY` (macro, line 20)

## src/boot/proto/edid-discovered.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_EDID_DISCOVERED_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/file-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` (struct, line 41)
  - `EFI_FILE_PROTOCOL` (struct, line 48)
  - `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL_GUID` (macro, line 5)
  - `EFI_FILE_INFO_ID` (macro, line 8)
  - `EFI_FILE_MODE_READ` (macro, line 10)
  - `EFI_FILE_MODE_WRITE` (macro, line 12)
  - `EFI_FILE_MODE_CREATE` (macro, line 13)
  - `EFI_FILE_READ_ONLY` (macro, line 14)
  - `EFI_FILE_HIDDEN` (macro, line 16)
  - `EFI_FILE_SYSTEM` (macro, line 17)
  - `EFI_FILE_RESERVED` (macro, line 18)
  - `EFI_FILE_DIRECTORY` (macro, line 19)
  - `EFI_FILE_ARCHIVE` (macro, line 20)
  - `EFI_FILE_VALID_ATTR` (macro, line 21)
  - `EFI_FILE_INFO_MIN_SIZE` (macro, line 38)

## src/boot/proto/graphics-output.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_GRAPHICS_OUTPUT_PROTOCOL` (struct, line 49)
  - `EFI_GRAPHICS_OUTPUT_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/load-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_LOAD_FILE_PROTOCOL` (struct, line 14)
  - `EFI_LOAD_FILE_PROTOCOL_GUID` (macro, line 5)
  - `EFI_LOAD_FILE2_PROTOCOL_GUID` (macro, line 8)

## src/boot/proto/loaded-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_LOADED_IMAGE_PROTOCOL_GUID` (macro, line 5)
  - `EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL_GUID` (macro, line 8)

## src/boot/proto/memory-attribute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_EFI_MEMORY_ATTRIBUTE_PROTOCOL` (struct, line 13)
  - `_EFI_MEMORY_ATTRIBUTE_PROTOCOL` (struct, line 15)
  - `EFI_MEMORY_ATTRIBUTE_PROTOCOL_GUID` (macro, line 5)
  - `EFI_MEMORY_RP` (macro, line 8)
  - `EFI_MEMORY_XP` (macro, line 10)
  - `EFI_MEMORY_RO` (macro, line 11)

## src/boot/proto/rng.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_RNG_PROTOCOL` (struct, line 10)
  - `EFI_RNG_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/security-arch.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SECURITY_ARCH_PROTOCOL` (struct, line 26)
  - `EFI_SECURITY2_ARCH_PROTOCOL` (struct, line 30)
  - `EFI_SECURITY_ARCH_PROTOCOL_GUID` (macro, line 5)
  - `EFI_SECURITY2_ARCH_PROTOCOL_GUID` (macro, line 8)

## src/boot/proto/shell-parameters.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SHELL_PARAMETERS_PROTOCOL_GUID` (macro, line 5)

## src/boot/proto/simple-text-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SIMPLE_TEXT_INPUT_PROTOCOL` (struct, line 119)
  - `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL` (struct, line 130)
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` (struct, line 144)
  - `EFI_SIMPLE_TEXT_INPUT_PROTOCOL_GUID` (macro, line 5)
  - `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL_GUID` (macro, line 8)
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID` (macro, line 10)
  - `EFI_SHIFT_STATE_VALID` (macro, line 12)
  - `EFI_RIGHT_SHIFT_PRESSED` (macro, line 14)
  - `EFI_LEFT_SHIFT_PRESSED` (macro, line 15)
  - `EFI_RIGHT_CONTROL_PRESSED` (macro, line 16)
  - `EFI_LEFT_CONTROL_PRESSED` (macro, line 17)
  - `EFI_RIGHT_ALT_PRESSED` (macro, line 18)
  - `EFI_LEFT_ALT_PRESSED` (macro, line 19)
  - `EFI_RIGHT_LOGO_PRESSED` (macro, line 20)
  - `EFI_LEFT_LOGO_PRESSED` (macro, line 21)
  - `EFI_MENU_KEY_PRESSED` (macro, line 22)
  - `EFI_SYS_REQ_PRESSED` (macro, line 23)
  - `EFI_TOGGLE_STATE_VALID` (macro, line 24)
  - `EFI_KEY_STATE_EXPOSED` (macro, line 26)
  - `EFI_SCROLL_LOCK_ACTIVE` (macro, line 27)
  - `EFI_NUM_LOCK_ACTIVE` (macro, line 28)
  - `EFI_CAPS_LOCK_ACTIVE` (macro, line 29)
  - `EFI_TEXT_ATTR` (macro, line 50)
  - `EFI_TEXT_ATTR_SWAP` (macro, line 52)

## src/boot/proto/tcg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_TCG2_PROTOCOL` (struct, line 54)
  - `EFI_TCG2_PROTOCOL_GUID` (macro, line 5)
  - `EFI_TCG2_EVENT_HEADER_VERSION` (macro, line 8)
  - `EV_IPL` (macro, line 10)
  - `EV_EVENT_TAG` (macro, line 11)
