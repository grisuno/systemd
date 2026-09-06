# Subsystem: sbsign

## src/sbsign/authenticode.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SPC_INDIRECT_DATA_OBJID` (macro, line 7)
  - `SPC_PE_IMAGE_DATA_OBJID` (macro, line 9)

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
