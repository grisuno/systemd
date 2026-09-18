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
  - `SPC_INDIRECT_DATA_OBJID` (macro, line 8) `#define SPC_INDIRECT_DATA_OBJID`
  - `SPC_PE_IMAGE_DATA_OBJID` (macro, line 9) `#define SPC_PE_IMAGE_DATA_OBJID`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/sbsign/sbsign.c`

## src/sbsign/sbsign.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 48) `static int help(void)`
  - `verb_help` (function, line 86) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 90) `static int parse_argv(int argc, char *argv[])`
  - `spc_indirect_data_content_new` (function, line 207) `static int spc_indirect_data_content_new(const void *digest, size_t digestsz, uint8_t **ret_idc, ...`
  - `asn1_timestamp` (function, line 297) `static int asn1_timestamp(ASN1_TIME **ret)`
  - `pkcs7_new_with_attributes` (function, line 320) `static int pkcs7_new_with_attributes(
                X509 *certificate,
                EVP_PKEY...`
  - `pkcs7_populate_data_bio` (function, line 389) `static int pkcs7_populate_data_bio(PKCS7* p7, const void *data, size_t size, BIO **ret)`
  - `pkcs7_add_digest_attribute` (function, line 415) `static int pkcs7_add_digest_attribute(PKCS7 *p7, BIO *data, PKCS7_SIGNER_INFO *si)`
  - `verb_sign` (function, line 444) `static int verb_sign(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `run` (function, line 743) `static int run(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/fundamental/efi-fundamental.h`, `src/include/musl/getopt.h`, `src/sbsign/authenticode.h`, `src/shared/copy.h`, `src/shared/install-file.h`, `src/shared/main-func.h`, `src/shared/openssl-util.h`, `src/shared/parse-argument.h`, `src/shared/pe-binary.h`, `src/shared/pretty-print.h`, `src/shared/verbs.h`
