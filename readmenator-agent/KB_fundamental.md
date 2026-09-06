# Subsystem: fundamental

## src/fundamental/assert-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `__coverity_check__` (function, line 41) `static inline void __coverity_check__(int condition)`
  - `__coverity_check_and_return__` (function, line 46) `static inline int __coverity_check_and_return__(int condition)`
  - `assert` (macro, line 14)
  - `assert_not_reached` (macro, line 15)
  - `assert` (macro, line 17)
  - `assert_not_reached` (macro, line 18)
  - `assert_se` (macro, line 20)
  - `assert_message_se` (macro, line 50)
  - `assert_log` (macro, line 52)
  - `assert_message_se` (macro, line 56)
  - `assert_se` (macro, line 64)
  - `assert` (macro, line 70)
  - `assert` (macro, line 72)
  - `assert_not_reached` (macro, line 74)
  - `ASSERT_PTR` (macro, line 81)
  - `ASSERT_SE_PTR` (macro, line 82)
  - `_ASSERT_PTR` (macro, line 83)
  - `ASSERT_NONNEG` (macro, line 89)
  - `ASSERT_SE_NONNEG` (macro, line 96)

## src/fundamental/bootspec-fundamental.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bootspec_pick_name_version_sort_key` (function, line 4) `bool bootspec_pick_name_version_sort_key(
                const sd_char *os_pretty_name,
        ...`

## src/fundamental/bootspec-fundamental.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/fundamental/chid-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: BSD-3-Clause
- Language: c
- Symbols:
  - `chid_calculate` (function, line 167) `void chid_calculate(const char16_t *const smbios_fields[static _CHID_SMBIOS_FIELDS_MAX], EFI_GUID...`
  - `strlen16` (macro, line 24)

## src/fundamental/chid-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: BSD-3-Clause
- Language: h
- Symbols:
  - `CHID_TYPES_MAX` (macro, line 12)
  - `EXTRA_CHID_BASE` (macro, line 15)

## src/fundamental/cleanup-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ArrayCleanup` (struct, line 51)
  - `name` (function, line 9) `static inline void name(type *p)`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_RENAME` (function, line 34) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_RENAME(type, func, func##p, empty)

/* When func() doesn't retur...`
  - `array_cleanup` (function, line 56) `static inline void array_cleanup(const ArrayCleanup *c)`
  - `DEFINE_TRIVIAL_DESTRUCTOR` (macro, line 8)
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (macro, line 14)
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_RENAME` (macro, line 22)
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (macro, line 32)
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_MACRO_RENAME` (macro, line 37)
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL_MACRO` (macro, line 44)
  - `CLEANUP_ARRAY` (macro, line 72)

## src/fundamental/confidential-virt-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CPUID_PROCESSOR_INFO_AND_FEATURE_BITS` (macro, line 8)
  - `CPUID_GET_HIGHEST_FUNCTION` (macro, line 17)
  - `CPUID_AMD_GET_ENCRYPTED_MEMORY_CAPABILITIES` (macro, line 25)
  - `MSR_AMD64_SEV` (macro, line 33)
  - `CPUID_INTEL_TDX_ENUMERATION` (macro, line 40)
  - `CPUID_HYPERV_VENDOR_AND_MAX_FUNCTIONS` (macro, line 46)
  - `CPUID_HYPERV_FEATURES` (macro, line 47)
  - `CPUID_HYPERV_ISOLATION_CONFIG` (macro, line 49)
  - `CPUID_HYPERV_MIN` (macro, line 51)
  - `CPUID_HYPERV_MAX` (macro, line 53)
  - `CPUID_SIG_AMD` (macro, line 54)
  - `CPUID_SIG_INTEL` (macro, line 56)
  - `CPUID_SIG_INTEL_TDX` (macro, line 57)
  - `CPUID_SIG_HYPERV` (macro, line 58)
  - `CPUID_FEATURE_HYPERVISOR` (macro, line 61)
  - `CPUID_HYPERV_CPU_MANAGEMENT` (macro, line 64)
  - `CPUID_HYPERV_ISOLATION` (macro, line 65)
  - `CPUID_HYPERV_ISOLATION_TYPE_MASK` (macro, line 66)
  - `CPUID_HYPERV_ISOLATION_TYPE_SNP` (macro, line 68)
  - `CPUID_HYPERV_ISOLATION_TYPE_TDX` (macro, line 69)
  - `EAX_SEV` (macro, line 70)
  - `MSR_SEV` (macro, line 72)
  - `MSR_SEV_ES` (macro, line 73)
  - `MSR_SEV_SNP` (macro, line 74)

## src/fundamental/edid-fundamental.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `edid_parse_blob` (function, line 12) `int edid_parse_blob(const void *blob, size_t blob_size, EdidHeader *ret_header)`
  - `edid_get_panel_id` (function, line 36) `int edid_get_panel_id(const EdidHeader *edid_header, char16_t ret_panel[static 8])`
  - `EDID_FIXED_HEADER_PATTERN` (macro, line 9)

## src/fundamental/edid-fundamental.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EdidHeader` (struct, line 16)

## src/fundamental/efi-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `efi_guid_equal` (function, line 17) `static inline bool efi_guid_equal(const EFI_GUID *a, const EFI_GUID *b)`
  - `GUID_DEF` (macro, line 65)
  - `MAKE_GUID_PTR` (macro, line 72)
  - `EFI_GLOBAL_VARIABLE` (macro, line 73)
  - `EFI_IMAGE_SECURITY_DATABASE_GUID` (macro, line 76)
  - `EFI_CERT_X509_GUID` (macro, line 78)
  - `EFI_CERT_TYPE_PKCS7_GUID` (macro, line 81)
  - `SHIM_LOCK_GUID` (macro, line 83)

## src/fundamental/efivars-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `secure_boot_mode_to_string` (function, line 15) `const sd_char *secure_boot_mode_to_string(SecureBootMode m)`
  - `decode_secure_boot_mode` (function, line 19) `SecureBootMode decode_secure_boot_mode(bool secure, bool audit, bool deployed, bool setup, bool m...`

## src/fundamental/efivars-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EINVAL` (macro, line 5)
  - `EFI_LOADER_FEATURE_CONFIG_TIMEOUT` (macro, line 12)
  - `EFI_LOADER_FEATURE_CONFIG_TIMEOUT_ONE_SHOT` (macro, line 13)
  - `EFI_LOADER_FEATURE_ENTRY_DEFAULT` (macro, line 14)
  - `EFI_LOADER_FEATURE_ENTRY_ONESHOT` (macro, line 15)
  - `EFI_LOADER_FEATURE_BOOT_COUNTING` (macro, line 16)
  - `EFI_LOADER_FEATURE_XBOOTLDR` (macro, line 17)
  - `EFI_LOADER_FEATURE_RANDOM_SEED` (macro, line 18)
  - `EFI_LOADER_FEATURE_LOAD_DRIVER` (macro, line 19)
  - `EFI_LOADER_FEATURE_SORT_KEY` (macro, line 20)
  - `EFI_LOADER_FEATURE_SAVED_ENTRY` (macro, line 21)
  - `EFI_LOADER_FEATURE_DEVICETREE` (macro, line 22)
  - `EFI_LOADER_FEATURE_SECUREBOOT_ENROLL` (macro, line 23)
  - `EFI_LOADER_FEATURE_RETAIN_SHIM` (macro, line 24)
  - `EFI_LOADER_FEATURE_MENU_DISABLE` (macro, line 25)
  - `EFI_LOADER_FEATURE_MULTI_PROFILE_UKI` (macro, line 26)
  - `EFI_LOADER_FEATURE_REPORT_URL` (macro, line 27)
  - `EFI_LOADER_FEATURE_TYPE1_UKI` (macro, line 28)
  - `EFI_LOADER_FEATURE_TYPE1_UKI_URL` (macro, line 29)
  - `EFI_LOADER_FEATURE_TPM2_ACTIVE_PCR_BANKS` (macro, line 30)
  - `EFI_LOADER_FEATURE_ENTRY_PREFERRED` (macro, line 31)
  - `EFI_STUB_FEATURE_REPORT_BOOT_PARTITION` (macro, line 34)
  - `EFI_STUB_FEATURE_PICK_UP_CREDENTIALS` (macro, line 35)
  - `EFI_STUB_FEATURE_PICK_UP_SYSEXTS` (macro, line 36)
  - `EFI_STUB_FEATURE_THREE_PCRS` (macro, line 37)
  - `EFI_STUB_FEATURE_RANDOM_SEED` (macro, line 38)
  - `EFI_STUB_FEATURE_CMDLINE_ADDONS` (macro, line 39)
  - `EFI_STUB_FEATURE_CMDLINE_SMBIOS` (macro, line 40)
  - `EFI_STUB_FEATURE_DEVICETREE_ADDONS` (macro, line 41)
  - `EFI_STUB_FEATURE_PICK_UP_CONFEXTS` (macro, line 42)
  - `EFI_STUB_FEATURE_MULTI_PROFILE_UKI` (macro, line 43)
  - `EFI_STUB_FEATURE_REPORT_STUB_PARTITION` (macro, line 44)
  - `EFI_STUB_FEATURE_REPORT_URL` (macro, line 45)

## src/fundamental/iovec-util-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `iovec` (struct, line 13)
  - `iovec_done` (function, line 25) `static inline void iovec_done(struct iovec *iovec)`
  - `iovec_done_many_and_free` (function, line 33) `static inline void iovec_done_many_and_free(struct iovec *iovec, size_t n)`
  - `iovec_is_set` (function, line 42) `static inline bool iovec_is_set(const struct iovec *iovec)`
  - `iovec_is_valid` (function, line 47) `static inline bool iovec_is_valid(const struct iovec *iovec)`
  - `IOVEC_MAKE` (macro, line 20)

## src/fundamental/logarithm.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `log2u64` (function, line 14) `static inline unsigned log2u64(uint64_t x)`
  - `u32ctz` (function, line 22) `static inline unsigned u32ctz(uint32_t n)`
  - `log2i` (function, line 45) `static inline unsigned log2i(int x)`
  - `log2u` (function, line 49) `static inline unsigned log2u(unsigned x)`
  - `log2u_round_up` (function, line 53) `static inline unsigned log2u_round_up(unsigned x)`
  - `CONST_LOG2ULL` (macro, line 7)
  - `NONCONST_LOG2ULL` (macro, line 9)
  - `LOG2ULL` (macro, line 13)
  - `popcount` (macro, line 30)
  - `CONST_LOG2U` (macro, line 38)
  - `NONCONST_LOG2U` (macro, line 40)
  - `LOG2U` (macro, line 44)

## src/fundamental/macro-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DISABLE_WARNING_DEPRECATED_DECLARATIONS` (macro, line 10)
  - `DISABLE_WARNING_FORMAT_NONLITERAL` (macro, line 13)
  - `DISABLE_WARNING_MISSING_PROTOTYPES` (macro, line 17)
  - `DISABLE_WARNING_NONNULL` (macro, line 21)
  - `DISABLE_WARNING_SHADOW` (macro, line 25)
  - `DISABLE_WARNING_STRINGOP_OVERREAD` (macro, line 29)
  - `DISABLE_WARNING_INCOMPATIBLE_POINTER_TYPES` (macro, line 33)
  - `DISABLE_WARNING_TYPE_LIMITS` (macro, line 37)
  - `DISABLE_WARNING_ADDRESS` (macro, line 41)
  - `DISABLE_WARNING_STRINGOP_TRUNCATION` (macro, line 45)
  - `DISABLE_WARNING_REDUNDANT_DECLS` (macro, line 49)
  - `DISABLE_WARNING_ZERO_LENGTH_BOUNDS` (macro, line 55)
  - `DISABLE_WARNING_ZERO_LENGTH_BOUNDS` (macro, line 59)
  - `DISABLE_WARNING_ZERO_AS_NULL_POINTER_CONSTANT` (macro, line 64)
  - `DISABLE_WARNING_ZERO_AS_NULL_POINTER_CONSTANT` (macro, line 68)
  - `REENABLE_WARNING` (macro, line 71)
  - `_align_` (macro, line 74)
  - `_alignas_` (macro, line 76)
  - `_alignptr_` (macro, line 77)
  - `_cleanup_` (macro, line 78)
  - `_const_` (macro, line 79)
  - `_deprecated_` (macro, line 80)
  - `_destructor_` (macro, line 81)
  - `_hidden_` (macro, line 82)
  - `_likely_` (macro, line 83)
  - `_malloc_` (macro, line 84)
  - `_noinline_` (macro, line 85)
  - `_noreturn_` (macro, line 86)
  - `_packed_` (macro, line 87)
  - `_printf_` (macro, line 88)
  - `_public_` (macro, line 89)
  - `_pure_` (macro, line 90)
  - `_returns_nonnull_` (macro, line 91)
  - `_section_` (macro, line 92)
  - `_sentinel_` (macro, line 93)
  - `_unlikely_` (macro, line 94)
  - `_unused_` (macro, line 95)
  - `_used_` (macro, line 96)
  - `_warn_unused_result_` (macro, line 97)
  - `_weak_` (macro, line 98)
  - `_weakref_` (macro, line 99)
  - `_alloc_` (macro, line 102)
  - `_alloc_` (macro, line 104)
  - `_fallthrough_` (macro, line 108)
  - `_fallthrough_` (macro, line 110)
  - `_retain_` (macro, line 114)
  - `_retain_` (macro, line 116)
  - `_nonnull_if_nonzero_` (macro, line 120)
  - `_nonnull_if_nonzero_` (macro, line 122)
  - `XSTRINGIFY` (macro, line 124)
  - `STRINGIFY` (macro, line 126)
  - `UTF8` (macro, line 130)
  - `VOID_0` (macro, line 133)
  - `VOID_0` (macro, line 135)
  - `ELEMENTSOF` (macro, line 137)
  - `XCONCATENATE` (macro, line 143)
  - `CONCATENATE` (macro, line 145)
  - `CONCATENATE3` (macro, line 146)
  - `assert_cc` (macro, line 147)
  - `UNIQ_T` (macro, line 149)
  - `UNIQ` (macro, line 151)
  - `ONCE` (macro, line 157)
  - `__ONCE` (macro, line 158)
  - `U64_KB` (macro, line 163)
  - `U64_MB` (macro, line 165)
  - `U64_GB` (macro, line 166)
  - `MAX` (macro, line 169)
  - `__MAX` (macro, line 170)
  - `ABS` (macro, line 178)
  - `ABS` (macro, line 180)
  - `IS_UNSIGNED_INTEGER_TYPE` (macro, line 183)
  - `IS_SIGNED_INTEGER_TYPE` (macro, line 190)
  - `CONST_MAX` (macro, line 200)
  - `MAXSIZE` (macro, line 211)
  - `MAX3` (macro, line 212)
  - `MAX4` (macro, line 218)
  - `MIN` (macro, line 226)
  - `__MIN` (macro, line 227)
  - `CONST_MIN` (macro, line 235)
  - `MIN3` (macro, line 242)
  - `CONST_ISPOWEROF2` (macro, line 250)
  - `ISPOWEROF2` (macro, line 252)
  - `ADD_SAFE` (macro, line 261)
  - `INC_SAFE` (macro, line 263)
  - `__INC_SAFE` (macro, line 264)
  - `SUB_SAFE` (macro, line 269)
  - `DEC_SAFE` (macro, line 271)
  - `__DEC_SAFE` (macro, line 272)
  - `MUL_SAFE` (macro, line 277)
  - `MUL_ASSIGN_SAFE` (macro, line 279)
  - `__MUL_ASSIGN_SAFE` (macro, line 280)
  - `LESS_BY` (macro, line 285)
  - `__LESS_BY` (macro, line 287)
  - `CMP` (macro, line 293)
  - `__CMP` (macro, line 295)
  - `CLAMP` (macro, line 304)
  - `__CLAMP` (macro, line 305)
  - `DIV_ROUND_UP` (macro, line 321)
  - `__DIV_ROUND_UP` (macro, line 322)
  - `__ROUND_UP` (macro, line 330)
  - `ROUND_UP` (macro, line 337)
  - `CASE_F_1` (macro, line 338)
  - `CASE_F_2` (macro, line 340)
  - `CASE_F_3` (macro, line 341)
  - `CASE_F_4` (macro, line 342)
  - `CASE_F_5` (macro, line 343)
  - `CASE_F_6` (macro, line 344)
  - `CASE_F_7` (macro, line 345)
  - `CASE_F_8` (macro, line 346)
  - `CASE_F_9` (macro, line 347)
  - `CASE_F_10` (macro, line 348)
  - `CASE_F_11` (macro, line 349)
  - `CASE_F_12` (macro, line 350)
  - `CASE_F_13` (macro, line 351)
  - `CASE_F_14` (macro, line 352)
  - `CASE_F_15` (macro, line 353)
  - `CASE_F_16` (macro, line 354)
  - `CASE_F_17` (macro, line 355)
  - `CASE_F_18` (macro, line 356)
  - `CASE_F_19` (macro, line 357)
  - `CASE_F_20` (macro, line 358)
  - `CASE_F_21` (macro, line 359)
  - `CASE_F_22` (macro, line 360)
  - `GET_CASE_F` (macro, line 361)
  - `FOR_EACH_MAKE_CASE` (macro, line 363)
  - `IN_SET` (macro, line 367)
  - `TAKE_GENERIC` (macro, line 387)
  - `TAKE_PTR_TYPE` (macro, line 395)
  - `TAKE_PTR` (macro, line 396)
  - `TAKE_STRUCT_TYPE` (macro, line 397)
  - `TAKE_STRUCT` (macro, line 398)
  - `STRLEN` (macro, line 405)
  - `mfree` (macro, line 410)
  - `UPDATE_FLAG` (macro, line 416)
  - `SET_FLAG` (macro, line 419)
  - `FLAGS_SET` (macro, line 421)
  - `DECLARE_FLEX_ARRAY` (macro, line 432)
  - `DECLARE_FLEX_ARRAY` (macro, line 440)
  - `DECLARE_NOALLOC_SECTION` (macro, line 448)
  - `DECLARE_NOALLOC_SECTION_PADDED` (macro, line 456)
  - `typeof_field` (macro, line 463)
  - `sizeof_field` (macro, line 465)
  - `endoffsetof_field` (macro, line 466)
  - `voffsetof` (macro, line 467)
  - `_FOREACH_ARRAY` (macro, line 468)
  - `FOREACH_ARRAY` (macro, line 474)
  - `FOREACH_ELEMENT` (macro, line 477)
  - `PTR_TO_SIZE` (macro, line 480)
  - `SIZE_TO_PTR` (macro, line 482)
  - `PROJECT_FILE` (macro, line 485)
  - `ENUM_TYPE_S64` (macro, line 489)
  - `ENUM_TYPE_S64` (macro, line 491)
  - `const_generic` (macro, line 496)

## src/fundamental/memory-util-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `memeqbyte` (function, line 4) `bool memeqbyte(uint8_t byte, const void *data, size_t length)`

## src/fundamental/memory-util-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `VarEraser` (struct, line 38)
  - `explicit_bzero_safe` (function, line 22) `static inline void *explicit_bzero_safe(void *p, size_t l)`
  - `explicit_bzero_safe` (function, line 29) `static inline void *explicit_bzero_safe(void *p, size_t l)`
  - `erase_var` (function, line 44) `static inline void erase_var(struct VarEraser *e)`
  - `erase_varp` (function, line 55) `static inline void erase_varp(struct VarEraser *e)`
  - `ALIGN_TO` (function, line 74) `static inline size_t ALIGN_TO(size_t l, size_t ali)`
  - `ALIGN_TO_U64` (function, line 83) `static inline uint64_t ALIGN_TO_U64(uint64_t l, uint64_t ali)`
  - `ALIGN_DOWN` (function, line 92) `static inline size_t ALIGN_DOWN(size_t l, size_t ali)`
  - `ALIGN_DOWN_U64` (function, line 98) `static inline uint64_t ALIGN_DOWN_U64(uint64_t l, uint64_t ali)`
  - `ALIGN_OFFSET` (function, line 104) `static inline size_t ALIGN_OFFSET(size_t l, size_t ali)`
  - `ALIGN_OFFSET_U64` (function, line 110) `static inline uint64_t ALIGN_OFFSET_U64(uint64_t l, uint64_t ali)`
  - `memzero` (macro, line 14)
  - `CLEANUP_ERASE` (macro, line 50)
  - `CLEANUP_ERASE_PTR` (macro, line 69)
  - `ALIGN2` (macro, line 116)
  - `ALIGN4` (macro, line 118)
  - `ALIGN8` (macro, line 119)
  - `ALIGN2_PTR` (macro, line 120)
  - `ALIGN4_PTR` (macro, line 121)
  - `ALIGN8_PTR` (macro, line 122)
  - `ALIGN` (macro, line 123)
  - `ALIGN_PTR` (macro, line 124)
  - `IS_ALIGNED16` (macro, line 127)
  - `IS_ALIGNED32` (macro, line 128)
  - `IS_ALIGNED64` (macro, line 129)
  - `CONST_ALIGN_TO` (macro, line 132)
  - `CAST_ALIGN_PTR` (macro, line 144)
  - `memeqzero` (macro, line 152)
  - `eqzero` (macro, line 153)

## src/fundamental/sbat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SBAT_MAGIC` (macro, line 6)
  - `SBAT_BOOT_SECTION_TEXT` (macro, line 7)
  - `SBAT_STUB_SECTION_TEXT` (macro, line 11)
  - `DECLARE_SBAT` (macro, line 18)
  - `DECLARE_SBAT_PADDED` (macro, line 19)
  - `DECLARE_SBAT` (macro, line 21)
  - `DECLARE_SBAT_PADDED` (macro, line 22)

## src/fundamental/sha1-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-alg-sha1-public-domain
- Language: c
- Symbols:
  - `sha1_do_transform` (function, line 124) `static void sha1_do_transform(uint32_t state[5], const uint8_t buffer[64])`
  - `sha1_init_ctx` (function, line 235) `void sha1_init_ctx(struct sha1_ctx *ctx)`
  - `sha1_process_bytes` (function, line 246) `void sha1_process_bytes(const void *buffer, size_t size, struct sha1_ctx *ctx)`
  - `sha1_finish_ctx` (function, line 267) `void *sha1_finish_ctx(struct sha1_ctx *ctx, uint8_t result[static SHA1_DIGEST_SIZE])`
  - `SHA1_DIGEST_SIZE` (macro, line 87)
  - `rol` (macro, line 89)
  - `blk0` (macro, line 96)
  - `blk0` (macro, line 98)
  - `blk` (macro, line 100)
  - `R0` (macro, line 107)
  - `R1` (macro, line 110)
  - `R2` (macro, line 113)
  - `R3` (macro, line 116)
  - `R4` (macro, line 119)

## src/fundamental/sha1-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LicenseRef-alg-sha1-public-domain
- Language: h
- Symbols:
  - `sha1_ctx` (struct, line 18)
  - `SHA1_DIGEST_SIZE` (macro, line 14)

## src/fundamental/sha256-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sha256_init_ctx` (function, line 75) `void sha256_init_ctx(struct sha256_ctx *ctx)`
  - `sha256_finish_ctx` (function, line 93) `uint8_t *sha256_finish_ctx(struct sha256_ctx *ctx, uint8_t resbuf[static SHA256_DIGEST_SIZE])`
  - `sha256_process_bytes` (function, line 120) `void sha256_process_bytes(const void *buffer, size_t len, struct sha256_ctx *ctx)`
  - `sha256_process_block` (function, line 180) `static void sha256_process_block(const void *buffer, size_t len, struct sha256_ctx *ctx)`
  - `sha256_direct` (function, line 272) `uint8_t* sha256_direct(const void *buffer, size_t sz, uint8_t result[static SHA256_DIGEST_SIZE])`
  - `SWAP` (macro, line 36)
  - `SWAP64` (macro, line 38)
  - `SWAP` (macro, line 41)
  - `SWAP64` (macro, line 42)
  - `Ch` (macro, line 214)
  - `Maj` (macro, line 215)
  - `S0` (macro, line 216)
  - `S1` (macro, line 217)
  - `R0` (macro, line 218)
  - `R1` (macro, line 219)
  - `CYCLIC` (macro, line 223)

## src/fundamental/sha256-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sha256_ctx` (struct, line 9)
  - `sha256_process_bytes_and_size` (function, line 31) `static inline void sha256_process_bytes_and_size(const void *buffer, size_t len, struct sha256_ct...`
  - `SHA256_DIGEST_SIZE` (macro, line 6)
  - `TOTAL64_low` (macro, line 14)
  - `TOTAL64_high` (macro, line 15)
  - `SHA256_DIRECT` (macro, line 38)

## src/fundamental/string-table-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING` (macro, line 5)
  - `DECLARE_STRING_TABLE_LOOKUP_FROM_STRING` (macro, line 8)
  - `DECLARE_STRING_TABLE_LOOKUP` (macro, line 11)
  - `DECLARE_STRING_TABLE_LOOKUP_TO_STRING_FALLBACK` (macro, line 15)
  - `DECLARE_STRING_TABLE_LOOKUP_WITH_FALLBACK` (macro, line 18)

## src/fundamental/string-util-fundamental.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `startswith_internal` (function, line 5) `sd_char *startswith_internal(const sd_char *s, const sd_char *prefix)`
  - `startswith_no_case_internal` (function, line 18) `sd_char *startswith_no_case_internal(const sd_char *s, const sd_char *prefix)`
  - `endswith_internal` (function, line 31) `sd_char* endswith_internal(const sd_char *s, const sd_char *suffix)`
  - `endswith_no_case_internal` (function, line 52) `sd_char* endswith_no_case_internal(const sd_char *s, const sd_char *suffix)`
  - `is_valid_version_char` (function, line 73) `static bool is_valid_version_char(sd_char a)`
  - `strverscmp_improved` (function, line 77) `int strverscmp_improved(const sd_char *a, const sd_char *b)`

## src/fundamental/string-util-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `strcmp_ptr` (function, line 51) `static inline int strcmp_ptr(const sd_char *a, const sd_char *b)`
  - `strncmp_ptr` (function, line 58) `static inline int strncmp_ptr(const sd_char *a, const sd_char *b, size_t n)`
  - `strcasecmp_ptr` (function, line 65) `static inline int strcasecmp_ptr(const sd_char *a, const sd_char *b)`
  - `streq_ptr` (function, line 72) `static inline bool streq_ptr(const sd_char *a, const sd_char *b)`
  - `strneq_ptr` (function, line 76) `static inline bool strneq_ptr(const sd_char *a, const sd_char *b, size_t n)`
  - `strcaseeq_ptr` (function, line 80) `static inline bool strcaseeq_ptr(const sd_char *a, const sd_char *b)`
  - `strlen_ptr` (function, line 84) `static inline size_t strlen_ptr(const sd_char *s)`
  - `isempty` (function, line 103) `static inline bool isempty(const sd_char *a)`
  - `strempty` (function, line 107) `static inline const sd_char *strempty(const sd_char *s)`
  - `yes_no` (function, line 111) `static inline const sd_char *yes_no(bool b)`
  - `on_off` (function, line 115) `static inline const sd_char *on_off(bool b)`
  - `comparison_operator` (function, line 119) `static inline const sd_char* comparison_operator(int result)`
  - `memory_startswith` (function, line 127) `static inline void *memory_startswith(const void *p, size_t sz, const sd_char *token)`
  - `ascii_isdigit` (function, line 141) `static inline bool ascii_isdigit(sd_char a)`
  - `ascii_ishex` (function, line 146) `static inline bool ascii_ishex(sd_char a)`
  - `ascii_isalpha` (function, line 150) `static inline bool ascii_isalpha(sd_char a)`
  - `WHITESPACE` (macro, line 15)
  - `NEWLINE` (macro, line 16)
  - `QUOTES` (macro, line 17)
  - `COMMENTS` (macro, line 18)
  - `GLOB_CHARS` (macro, line 19)
  - `DIGITS` (macro, line 20)
  - `LOWERCASE_LETTERS` (macro, line 21)
  - `UPPERCASE_LETTERS` (macro, line 22)
  - `LETTERS` (macro, line 23)
  - `ALPHANUMERICAL` (macro, line 24)
  - `HEXDIGITS` (macro, line 25)
  - `LOWERCASE_HEXDIGITS` (macro, line 26)
  - `UPPERCASE_HEXDIGITS` (macro, line 27)
  - `URI_RESERVED` (macro, line 28)
  - `URI_UNRESERVED` (macro, line 29)
  - `URI_VALID` (macro, line 30)
  - `strlen` (macro, line 33)
  - `strcmp` (macro, line 34)
  - `strncmp` (macro, line 35)
  - `strcasecmp` (macro, line 36)
  - `strncasecmp` (macro, line 37)
  - `strspn` (macro, line 38)
  - `strcspn` (macro, line 39)
  - `STR_C` (macro, line 40)
  - `STR_C` (macro, line 43)
  - `streq` (macro, line 46)
  - `strneq` (macro, line 48)
  - `strcaseeq` (macro, line 49)
  - `strncaseeq` (macro, line 50)
  - `startswith` (macro, line 93)
  - `startswith_no_case` (macro, line 96)
  - `endswith` (macro, line 99)
  - `endswith_no_case` (macro, line 102)

## src/fundamental/strv-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_STRV_FOREACH` (macro, line 5)
  - `STRV_FOREACH` (macro, line 8)

## src/fundamental/tpm2-pcr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LOADER_CONF_EVENT_TAG_ID` (macro, line 46)
  - `DEVICETREE_ADDON_EVENT_TAG_ID` (macro, line 49)
  - `INITRD_ADDON_EVENT_TAG_ID` (macro, line 52)
  - `UCODE_ADDON_EVENT_TAG_ID` (macro, line 55)
  - `UKI_PROFILE_EVENT_TAG_ID` (macro, line 58)

## src/fundamental/uki.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/fundamental/uki.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unified_section_measure` (function, line 28) `static inline bool unified_section_measure(UnifiedSection section)`
  - `UNIFIED_PROFILES_MAX` (macro, line 36)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 42)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 44)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 46)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 48)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 50)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 53)
  - `_IMAGE_FILE_MACHINE_NATIVE` (macro, line 55)

## src/fundamental/unaligned-fundamental.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unaligned_read_ne16` (function, line 5) `static inline uint16_t unaligned_read_ne16(const void *_u)`
  - `__attribute__` (function, line 7) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_ne32` (function, line 11) `static inline uint32_t unaligned_read_ne32(const void *_u)`
  - `__attribute__` (function, line 13) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_read_ne64` (function, line 17) `static inline uint64_t unaligned_read_ne64(const void *_u)`
  - `__attribute__` (function, line 19) `const struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_ne16` (function, line 23) `static inline void unaligned_write_ne16(void *_u, uint16_t a)`
  - `__attribute__` (function, line 25) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_ne32` (function, line 29) `static inline void unaligned_write_ne32(void *_u, uint32_t a)`
  - `__attribute__` (function, line 31) `struct __attribute__((__packed__, __may_alias__))`
  - `unaligned_write_ne64` (function, line 35) `static inline void unaligned_write_ne64(void *_u, uint64_t a)`
  - `__attribute__` (function, line 37) `struct __attribute__((__packed__, __may_alias__))`
