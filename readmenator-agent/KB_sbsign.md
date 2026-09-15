# Subsystem: sbsign

## src/sbsign/authenticode.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SpcAttributeTypeAndOptionalValue` (struct, line 11)
  - `AlgorithmIdentifier` (struct, line 25)
  - `DigestInfo` (struct, line 39)
  - `SpcIndirectDataContent` (struct, line 53)
  - `value` (struct, line 69)
  - `SpcSerializedObject` (struct, line 86)
  - `value` (struct, line 100)
  - `SpcPeImageData` (struct, line 121)
  - `DECLARE_ASN1_FUNCTIONS` (function, line 15) `DECLARE_ASN1_FUNCTIONS(SpcAttributeTypeAndOptionalValue);`
  - `IMPLEMENT_ASN1_FUNCTIONS` (function, line 22) `IMPLEMENT_ASN1_FUNCTIONS(SpcAttributeTypeAndOptionalValue);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL` (function, line 66) `DEFINE_TRIVIAL_CLEANUP_FUNC_FULL(SpcIndirectDataContent*, SpcIndirectDataContent_free, NULL);`
  - `SPC_INDIRECT_DATA_OBJID` (macro, line 7) `#define SPC_INDIRECT_DATA_OBJID`
  - `SPC_PE_IMAGE_DATA_OBJID` (macro, line 9) `#define SPC_PE_IMAGE_DATA_OBJID`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/sbsign/sbsign.c`

## src/sbsign/sbsign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 47) `static int help(void)`
  - `verb_help` (function, line 85) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 89) `static int parse_argv(int argc, char *argv[])`
  - `spc_indirect_data_content_new` (function, line 206) `static int spc_indirect_data_content_new(const void *digest, size_t digestsz, uint8_t **ret_idc, ...`
  - `asn1_timestamp` (function, line 296) `static int asn1_timestamp(ASN1_TIME **ret)`
  - `pkcs7_new_with_attributes` (function, line 319) `static int pkcs7_new_with_attributes(
                X509 *certificate,
                EVP_PKEY...`
  - `pkcs7_populate_data_bio` (function, line 388) `static int pkcs7_populate_data_bio(PKCS7* p7, const void *data, size_t size, BIO **ret)`
  - `pkcs7_add_digest_attribute` (function, line 414) `static int pkcs7_add_digest_attribute(PKCS7 *p7, BIO *data, PKCS7_SIGNER_INFO *si)`
  - `verb_sign` (function, line 443) `static int verb_sign(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 742) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 39) `STATIC_DESTRUCTOR_REGISTER(arg_output, freep);`
  - `printf` (function, line 55) `printf("%1$s [OPTIONS...] COMMAND ...\n" "\n%5$sSign binaries for EFI Secure Boot%6$s\n" "\n%3$sCommands:%4$s\n" " sign EXEFILE Sign the given binary for EFI Secure Boot\n" "\n%3$sOptions:%4$s\n" " -h`
  - `assert` (function, line 118) `assert(argc >= 0);`
  - `version` (function, line 127) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 190) `default: assert_not_reached();`
  - `_cleanup_` (function, line 222) `_cleanup_(SpcLink_freep) SpcLink *link = SpcLink_new();`
  - `TAKE_PTR` (function, line 372) `TAKE_PTR(time);`
  - `log_info` (function, line 594) `log_info("Wrote PKCS#7 DER-encoded signed attributes blob to %s", arg_output);`
  - `log_setup` (function, line 750) `log_setup();`
  - `dispatch_verb` (function, line 756) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `DEFINE_MAIN_FUNCTION` (function, line 759) `DEFINE_MAIN_FUNCTION(run);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/fundamental/efi-fundamental.h`, `src/include/musl/getopt.h`, `src/sbsign/authenticode.h`, `src/shared/copy.h`, `src/shared/install-file.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/pe-binary.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`
