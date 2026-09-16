# Subsystem: proto

## src/boot/proto/block-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_BLOCK_IO_PROTOCOL` (struct, line 10)
  - `EFI_BLOCK_IO_PROTOCOL` (type_alias, line 8) `typedef struct EFI_BLOCK_IO_PROTOCOL EFI_BLOCK_IO_PROTOCOL;`
  - `EFI_STATUS` (function, line 26) `EFI_STATUS (EFIAPI *Reset)( EFI_BLOCK_IO_PROTOCOL *This, bool ExtendedVerification);`
  - `EFI_BLOCK_IO_PROTOCOL_GUID` (macro, line 5) `#define EFI_BLOCK_IO_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/part-discovery.c`

## src/boot/proto/cc-measurement.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_CC_MEASUREMENT_PROTOCOL` (struct, line 52)
  - `EFI_CC_TYPE` (struct, line 19)
  - `EFI_CC_VERSION` (struct, line 24)
  - `EFI_CC_BOOT_SERVICE_CAPABILITY` (struct, line 29)
  - `EFI_CC_MEASUREMENT_PROTOCOL` (type_alias, line 50) `typedef struct EFI_CC_MEASUREMENT_PROTOCOL EFI_CC_MEASUREMENT_PROTOCOL;`
  - `EFI_STATUS` (function, line 53) `EFI_STATUS (EFIAPI *GetCapability)( EFI_CC_MEASUREMENT_PROTOCOL *This, EFI_CC_BOOT_SERVICE_CAPABILITY *ProtocolCapability);`
  - `EFI_CC_MEASUREMENT_PROTOCOL_GUID` (macro, line 12) `#define EFI_CC_MEASUREMENT_PROTOCOL_GUID`
  - `EFI_CC_EVENT_HEADER_VERSION` (macro, line 15) `#define EFI_CC_EVENT_HEADER_VERSION`
  - `EFI_CC_EVENT_LOG_FORMAT_TCG_2` (macro, line 17) `#define EFI_CC_EVENT_LOG_FORMAT_TCG_2`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/measure.c`

## src/boot/proto/console-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_CONSOLE_CONTROL_PROTOCOL` (struct, line 16)
  - `EFI_CONSOLE_CONTROL_PROTOCOL` (type_alias, line 14) `typedef struct EFI_CONSOLE_CONTROL_PROTOCOL EFI_CONSOLE_CONTROL_PROTOCOL;`
  - `EFI_STATUS` (function, line 17) `EFI_STATUS (EFIAPI *GetMode)( EFI_CONSOLE_CONTROL_PROTOCOL *This, EFI_CONSOLE_CONTROL_SCREEN_MODE *Mode, bool *UgaExists, bool *StdInLocked);`
  - `EFI_CONSOLE_CONTROL_PROTOCOL_GUID` (macro, line 5) `#define EFI_CONSOLE_CONTROL_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/graphics.c`

## src/boot/proto/device-path.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_DEVICE_PATH_TO_TEXT_PROTOCOL` (struct, line 86)
  - `EFI_DEVICE_PATH_FROM_TEXT_PROTOCOL` (struct, line 97)
  - `EFI_DEVICE_PATH_PROTOCOL_GUID` (macro, line 5) `#define EFI_DEVICE_PATH_PROTOCOL_GUID`
  - `EFI_DEVICE_PATH_TO_TEXT_PROTOCOL_GUID` (macro, line 8) `#define EFI_DEVICE_PATH_TO_TEXT_PROTOCOL_GUID`
  - `EFI_DEVICE_PATH_FROM_TEXT_PROTOCOL_GUID` (macro, line 10) `#define EFI_DEVICE_PATH_FROM_TEXT_PROTOCOL_GUID`
  - `MBR_TYPE_PCAT` (macro, line 56) `#define MBR_TYPE_PCAT`
  - `MBR_TYPE_EFI_PARTITION_TABLE_HEADER` (macro, line 58) `#define MBR_TYPE_EFI_PARTITION_TABLE_HEADER`
  - `NO_DISK_SIGNATURE` (macro, line 59) `#define NO_DISK_SIGNATURE`
  - `SIGNATURE_TYPE_MBR` (macro, line 60) `#define SIGNATURE_TYPE_MBR`
  - `SIGNATURE_TYPE_GUID` (macro, line 61) `#define SIGNATURE_TYPE_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/device-path-util.h`, `src/boot/initrd.c`, `src/boot/linux.c`, `src/boot/part-discovery.c`, `src/boot/url-discovery.c`, `src/boot/util.c`, `src/boot/vmm.c`

## src/boot/proto/dt-fixup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_DT_FIXUP_PROTOCOL` (struct, line 23)
  - `EFI_DT_FIXUP_PROTOCOL` (type_alias, line 21) `typedef struct EFI_DT_FIXUP_PROTOCOL EFI_DT_FIXUP_PROTOCOL;`
  - `EFI_STATUS` (function, line 25) `EFI_STATUS (EFIAPI *Fixup)( EFI_DT_FIXUP_PROTOCOL *This, void *Fdt, size_t *BufferSize, uint32_t Flags);`
  - `EFI_DTB_TABLE_GUID` (macro, line 5) `#define EFI_DTB_TABLE_GUID`
  - `EFI_DT_FIXUP_PROTOCOL_GUID` (macro, line 8) `#define EFI_DT_FIXUP_PROTOCOL_GUID`
  - `EFI_DT_FIXUP_PROTOCOL_REVISION` (macro, line 10) `#define EFI_DT_FIXUP_PROTOCOL_REVISION`
  - `EFI_DT_APPLY_FIXUPS` (macro, line 14) `#define EFI_DT_APPLY_FIXUPS`
  - `EFI_DT_RESERVE_MEMORY` (macro, line 20) `#define EFI_DT_RESERVE_MEMORY`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/devicetree.c`

## src/boot/proto/edid-discovered.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_EDID_DISCOVERED_PROTOCOL` (struct, line 9)
  - `EFI_EDID_DISCOVERED_PROTOCOL_GUID` (macro, line 5) `#define EFI_EDID_DISCOVERED_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/edid.c`

## src/boot/proto/file-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` (struct, line 41)
  - `EFI_FILE_PROTOCOL` (struct, line 48)
  - `EFI_FILE_INFO` (struct, line 23)
  - `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` (type_alias, line 39) `typedef struct EFI_SIMPLE_FILE_SYSTEM_PROTOCOL EFI_SIMPLE_FILE_SYSTEM_PROTOCOL;`
  - `EFI_STATUS` (function, line 43) `EFI_STATUS (EFIAPI *OpenVolume)( EFI_SIMPLE_FILE_SYSTEM_PROTOCOL *This, EFI_FILE **Root);`
  - `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL_GUID` (macro, line 5) `#define EFI_SIMPLE_FILE_SYSTEM_PROTOCOL_GUID`
  - `EFI_FILE_INFO_ID` (macro, line 8) `#define EFI_FILE_INFO_ID`
  - `EFI_FILE_MODE_READ` (macro, line 10) `#define EFI_FILE_MODE_READ`
  - `EFI_FILE_MODE_WRITE` (macro, line 12) `#define EFI_FILE_MODE_WRITE`
  - `EFI_FILE_MODE_CREATE` (macro, line 13) `#define EFI_FILE_MODE_CREATE`
  - `EFI_FILE_READ_ONLY` (macro, line 14) `#define EFI_FILE_READ_ONLY`
  - `EFI_FILE_HIDDEN` (macro, line 16) `#define EFI_FILE_HIDDEN`
  - `EFI_FILE_SYSTEM` (macro, line 17) `#define EFI_FILE_SYSTEM`
  - `EFI_FILE_RESERVED` (macro, line 18) `#define EFI_FILE_RESERVED`
  - `EFI_FILE_DIRECTORY` (macro, line 19) `#define EFI_FILE_DIRECTORY`
  - `EFI_FILE_ARCHIVE` (macro, line 20) `#define EFI_FILE_ARCHIVE`
  - `EFI_FILE_VALID_ATTR` (macro, line 21) `#define EFI_FILE_VALID_ATTR`
  - `EFI_FILE_INFO_MIN_SIZE` (macro, line 38) `#define EFI_FILE_INFO_MIN_SIZE`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/util.h`

## src/boot/proto/graphics-output.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_GRAPHICS_OUTPUT_PROTOCOL` (struct, line 49)
  - `EFI_PIXEL_BITMASK` (struct, line 25)
  - `EFI_GRAPHICS_OUTPUT_BLT_PIXEL` (struct, line 32)
  - `EFI_GRAPHICS_OUTPUT_MODE_INFORMATION` (struct, line 39)
  - `EFI_GRAPHICS_OUTPUT_PROTOCOL` (type_alias, line 47) `typedef struct EFI_GRAPHICS_OUTPUT_PROTOCOL EFI_GRAPHICS_OUTPUT_PROTOCOL;`
  - `EFI_STATUS` (function, line 50) `EFI_STATUS (EFIAPI *QueryMode)( EFI_GRAPHICS_OUTPUT_PROTOCOL *This, uint32_t ModeNumber, size_t *SizeOfInfo, EFI_GRAPHICS_OUTPUT_MODE_INFORMATION **Info);`
  - `EFI_GRAPHICS_OUTPUT_PROTOCOL_GUID` (macro, line 5) `#define EFI_GRAPHICS_OUTPUT_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/console.c`, `src/boot/splash.c`

## src/boot/proto/load-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_LOAD_FILE_PROTOCOL` (struct, line 14)
  - `EFI_LOAD_FILE_PROTOCOL` (type_alias, line 10) `typedef struct EFI_LOAD_FILE_PROTOCOL EFI_LOAD_FILE_PROTOCOL;`
  - `EFI_LOAD_FILE2_PROTOCOL` (type_alias, line 12) `typedef EFI_LOAD_FILE_PROTOCOL EFI_LOAD_FILE2_PROTOCOL;`
  - `EFI_STATUS` (function, line 15) `EFI_STATUS (EFIAPI *LoadFile)( EFI_LOAD_FILE_PROTOCOL *This, EFI_DEVICE_PATH *FilePath, bool BootPolicy, size_t *BufferSize, void *Buffer);`
  - `EFI_LOAD_FILE_PROTOCOL_GUID` (macro, line 5) `#define EFI_LOAD_FILE_PROTOCOL_GUID`
  - `EFI_LOAD_FILE2_PROTOCOL_GUID` (macro, line 8) `#define EFI_LOAD_FILE2_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/initrd.c`

## src/boot/proto/loaded-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_LOADED_IMAGE_PROTOCOL` (struct, line 15)
  - `GUID_DEF` (function, line 7) `GUID_DEF(0x5B1B31A1, 0x9562, 0x11d2, 0x8E, 0x3F, 0x00, 0xA0, 0xC9, 0x69, 0x72, 0x3B) #define EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL_GUID \ GUID_DEF(0xbc62157e, 0x3e33, 0x4fec, 0x99, 0x20, 0x2d, 0x3b, 0`
  - `EFI_STATUS` (function, line 28) `EFI_STATUS (EFIAPI *Unload)(EFI_HANDLE ImageHandle);`
  - `EFI_LOADED_IMAGE_PROTOCOL_GUID` (macro, line 5) `#define EFI_LOADED_IMAGE_PROTOCOL_GUID`
  - `EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL_GUID` (macro, line 8) `#define EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot-secret.h`, `src/boot/cpio.h`, `src/boot/drivers.h`, `src/boot/export-vars.h`, `src/boot/linux.c`

## src/boot/proto/memory-attribute.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_EFI_MEMORY_ATTRIBUTE_PROTOCOL` (struct, line 13)
  - `_EFI_MEMORY_ATTRIBUTE_PROTOCOL` (struct, line 15)
  - `EFI_STATUS` (function, line 16) `EFI_STATUS (EFIAPI *GetMemoryAttributes)( struct _EFI_MEMORY_ATTRIBUTE_PROTOCOL *This, EFI_PHYSICAL_ADDRESS BaseAddress, uint64_t Length, uint64_t *Attributes);`
  - `EFI_MEMORY_ATTRIBUTE_PROTOCOL_GUID` (macro, line 5) `#define EFI_MEMORY_ATTRIBUTE_PROTOCOL_GUID`
  - `EFI_MEMORY_RP` (macro, line 8) `#define EFI_MEMORY_RP`
  - `EFI_MEMORY_XP` (macro, line 10) `#define EFI_MEMORY_XP`
  - `EFI_MEMORY_RO` (macro, line 11) `#define EFI_MEMORY_RO`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/linux.c`

## src/boot/proto/rng.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_RNG_PROTOCOL` (struct, line 10)
  - `EFI_RNG_PROTOCOL` (type_alias, line 8) `typedef struct EFI_RNG_PROTOCOL EFI_RNG_PROTOCOL;`
  - `EFI_STATUS` (function, line 11) `EFI_STATUS (EFIAPI *GetInfo)( EFI_RNG_PROTOCOL *This, size_t *RNGAlgorithmListSize, EFI_GUID *RNGAlgorithmList);`
  - `EFI_RNG_PROTOCOL_GUID` (macro, line 5) `#define EFI_RNG_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/efi-log.c`, `src/boot/random-seed.c`

## src/boot/proto/security-arch.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SECURITY_ARCH_PROTOCOL` (struct, line 26)
  - `EFI_SECURITY2_ARCH_PROTOCOL` (struct, line 30)
  - `EFI_SECURITY_ARCH_PROTOCOL` (type_alias, line 10) `typedef struct EFI_SECURITY_ARCH_PROTOCOL EFI_SECURITY_ARCH_PROTOCOL;`
  - `EFI_SECURITY2_ARCH_PROTOCOL` (type_alias, line 12) `typedef struct EFI_SECURITY2_ARCH_PROTOCOL EFI_SECURITY2_ARCH_PROTOCOL;`
  - `EFI_STATUS` (function, line 13) `typedef EFI_STATUS (EFIAPI *EFI_SECURITY_FILE_AUTHENTICATION_STATE)( const EFI_SECURITY_ARCH_PROTOCOL *This, uint32_t AuthenticationStatus, const EFI_DEVICE_PATH *File);`
  - `EFI_SECURITY_ARCH_PROTOCOL_GUID` (macro, line 5) `#define EFI_SECURITY_ARCH_PROTOCOL_GUID`
  - `EFI_SECURITY2_ARCH_PROTOCOL_GUID` (macro, line 8) `#define EFI_SECURITY2_ARCH_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/secure-boot.c`

## src/boot/proto/shell-parameters.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SHELL_PARAMETERS_PROTOCOL` (struct, line 9)
  - `EFI_SHELL_PARAMETERS_PROTOCOL_GUID` (macro, line 5) `#define EFI_SHELL_PARAMETERS_PROTOCOL_GUID`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/stub.c`

## src/boot/proto/simple-text-io.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_SIMPLE_TEXT_INPUT_PROTOCOL` (struct, line 119)
  - `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL` (struct, line 130)
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` (struct, line 144)
  - `EFI_INPUT_KEY` (struct, line 104)
  - `EFI_KEY_STATE` (struct, line 109)
  - `EFI_KEY_DATA` (struct, line 114)
  - `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL` (type_alias, line 128) `typedef struct EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL;`
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` (type_alias, line 142) `typedef struct EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL;`
  - `EFI_STATUS` (function, line 120) `EFI_STATUS (EFIAPI *Reset)( EFI_SIMPLE_TEXT_INPUT_PROTOCOL *This, bool ExtendedVerification);`
  - `EFI_SIMPLE_TEXT_INPUT_PROTOCOL_GUID` (macro, line 5) `#define EFI_SIMPLE_TEXT_INPUT_PROTOCOL_GUID`
  - `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL_GUID` (macro, line 8) `#define EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL_GUID`
  - `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID` (macro, line 10) `#define EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID`
  - `EFI_SHIFT_STATE_VALID` (macro, line 12) `#define EFI_SHIFT_STATE_VALID`
  - `EFI_RIGHT_SHIFT_PRESSED` (macro, line 14) `#define EFI_RIGHT_SHIFT_PRESSED`
  - `EFI_LEFT_SHIFT_PRESSED` (macro, line 15) `#define EFI_LEFT_SHIFT_PRESSED`
  - `EFI_RIGHT_CONTROL_PRESSED` (macro, line 16) `#define EFI_RIGHT_CONTROL_PRESSED`
  - `EFI_LEFT_CONTROL_PRESSED` (macro, line 17) `#define EFI_LEFT_CONTROL_PRESSED`
  - `EFI_RIGHT_ALT_PRESSED` (macro, line 18) `#define EFI_RIGHT_ALT_PRESSED`
  - `EFI_LEFT_ALT_PRESSED` (macro, line 19) `#define EFI_LEFT_ALT_PRESSED`
  - `EFI_RIGHT_LOGO_PRESSED` (macro, line 20) `#define EFI_RIGHT_LOGO_PRESSED`
  - `EFI_LEFT_LOGO_PRESSED` (macro, line 21) `#define EFI_LEFT_LOGO_PRESSED`
  - `EFI_MENU_KEY_PRESSED` (macro, line 22) `#define EFI_MENU_KEY_PRESSED`
  - `EFI_SYS_REQ_PRESSED` (macro, line 23) `#define EFI_SYS_REQ_PRESSED`
  - `EFI_TOGGLE_STATE_VALID` (macro, line 24) `#define EFI_TOGGLE_STATE_VALID`
  - `EFI_KEY_STATE_EXPOSED` (macro, line 26) `#define EFI_KEY_STATE_EXPOSED`
  - `EFI_SCROLL_LOCK_ACTIVE` (macro, line 27) `#define EFI_SCROLL_LOCK_ACTIVE`
  - `EFI_NUM_LOCK_ACTIVE` (macro, line 28) `#define EFI_NUM_LOCK_ACTIVE`
  - `EFI_CAPS_LOCK_ACTIVE` (macro, line 29) `#define EFI_CAPS_LOCK_ACTIVE`
  - `EFI_TEXT_ATTR` (macro, line 50) `#define EFI_TEXT_ATTR(fg, bg)`
  - `EFI_TEXT_ATTR_SWAP` (macro, line 52) `#define EFI_TEXT_ATTR_SWAP(c)`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/boot.c`, `src/boot/console.h`, `src/boot/efi-log.h`, `src/boot/efi-string.c`, `src/boot/graphics.c`, `src/boot/util.c`

## src/boot/proto/tcg.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EFI_TCG2_PROTOCOL` (struct, line 54)
  - `EFI_TCG2_VERSION` (struct, line 13)
  - `EFI_TCG2_BOOT_SERVICE_CAPABILITY` (struct, line 18)
  - `EFI_TCG2_PROTOCOL` (type_alias, line 52) `typedef struct EFI_TCG2_PROTOCOL EFI_TCG2_PROTOCOL;`
  - `EFI_STATUS` (function, line 55) `EFI_STATUS (EFIAPI *GetCapability)( EFI_TCG2_PROTOCOL *This, EFI_TCG2_BOOT_SERVICE_CAPABILITY *ProtocolCapability);`
  - `EFI_TCG2_PROTOCOL_GUID` (macro, line 5) `#define EFI_TCG2_PROTOCOL_GUID`
  - `EFI_TCG2_EVENT_HEADER_VERSION` (macro, line 8) `#define EFI_TCG2_EVENT_HEADER_VERSION`
  - `EV_IPL` (macro, line 10) `#define EV_IPL`
  - `EV_EVENT_TAG` (macro, line 11) `#define EV_EVENT_TAG`
- Depends on: `src/boot/efi.h`
- Imported by: `src/boot/measure.c`
