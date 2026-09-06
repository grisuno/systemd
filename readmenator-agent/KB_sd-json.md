# Subsystem: sd-json

## src/libsystemd/sd-json/json-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JSON_VALUE_NULL` (macro, line 23)
  - `JSON_VARIANT_MAGIC_TRUE` (macro, line 32)
  - `JSON_VARIANT_MAGIC_FALSE` (macro, line 34)
  - `JSON_VARIANT_MAGIC_NULL` (macro, line 36)
  - `JSON_VARIANT_MAGIC_ZERO_INTEGER` (macro, line 38)
  - `JSON_VARIANT_MAGIC_ZERO_UNSIGNED` (macro, line 40)
  - `JSON_VARIANT_MAGIC_ZERO_REAL` (macro, line 42)
  - `JSON_VARIANT_MAGIC_EMPTY_STRING` (macro, line 44)
  - `JSON_VARIANT_MAGIC_EMPTY_ARRAY` (macro, line 46)
  - `JSON_VARIANT_MAGIC_EMPTY_OBJECT` (macro, line 48)
  - `_JSON_VARIANT_MAGIC_MAX` (macro, line 50)

## src/libsystemd/sd-json/json-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_dispatch_unhex_iovec` (function, line 28) `int json_dispatch_unhex_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `json_dispatch_unbase64_iovec` (function, line 51) `int json_dispatch_unbase64_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `json_dispatch_byte_array_iovec` (function, line 74) `int json_dispatch_byte_array_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 97) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_dispatch_user_group_name` (function, line 120) `int json_dispatch_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `json_dispatch_const_user_group_name` (function, line 136) `int json_dispatch_const_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `json_dispatch_const_unit_name` (function, line 155) `int json_dispatch_const_unit_name(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `json_dispatch_in_addr` (function, line 182) `int json_dispatch_in_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_dispatch_in6_addr` (function, line 216) `int json_dispatch_in6_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `json_dispatch_const_path` (function, line 250) `int json_dispatch_const_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t...`
  - `json_dispatch_path` (function, line 273) `int json_dispatch_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags...`
  - `json_dispatch_strv_path` (function, line 290) `int json_dispatch_strv_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 307) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_dispatch_const_filename` (function, line 320) `int json_dispatch_const_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `json_dispatch_filename` (function, line 339) `int json_dispatch_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `json_dispatch_const_version` (function, line 356) `int json_dispatch_const_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_version` (function, line 377) `int json_dispatch_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_variant_new_pidref` (function, line 394) `int json_variant_new_pidref(sd_json_variant **ret, PidRef *pidref)`
  - `json_dispatch_pidref` (function, line 424) `int json_dispatch_pidref(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fla...`
  - `json_dispatch_ifindex` (function, line 550) `int json_dispatch_ifindex(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_dispatch_log_level` (function, line 570) `int json_dispatch_log_level(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `json_variant_new_devnum` (function, line 598) `int json_variant_new_devnum(sd_json_variant **ret, dev_t devnum)`
  - `json_dispatch_devnum` (function, line 608) `int json_dispatch_devnum(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fla...`
  - `json_dispatch_strv_environment` (function, line 641) `int json_dispatch_strv_environment(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 656) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_variant_new_stat` (function, line 674) `static int json_variant_new_stat(sd_json_variant **ret, const struct stat *st)`
  - `json_variant_new_file_handle` (function, line 702) `static int json_variant_new_file_handle(sd_json_variant **ret, const struct file_handle *fid)`
  - `json_variant_new_fd_info` (function, line 714) `int json_variant_new_fd_info(sd_json_variant **ret, int fd)`
  - `json_dispatch_access_mode` (function, line 752) `int json_dispatch_access_mode(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `json_variant_compare` (function, line 794) `int json_variant_compare(sd_json_variant *a, sd_json_variant *b)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 868) `JSON_VARIANT_OBJECT_FOREACH(k, v, a)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 879) `JSON_VARIANT_OBJECT_FOREACH(k, v, b)`

## src/libsystemd/sd-json/json-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `json_variant_foreach_state` (struct, line 24)
  - `json_variant_set_field_non_null` (function, line 19) `static inline int json_variant_set_field_non_null(sd_json_variant **v, const char *field, sd_json...`
  - `_JSON_VARIANT_OBJECT_FOREACH` (function, line 48) `_JSON_VARIANT_OBJECT_FOREACH(k, e, v, UNIQ_T(state, UNIQ))

#define JSON_DISPATCH_ENUM_DEFINE(nam...`
  - `json_dispatch_level` (function, line 79) `static inline int json_dispatch_level(sd_json_dispatch_flags_t flags)`
  - `json_variant_unbase64_iovec` (function, line 132) `static inline int json_variant_unbase64_iovec(sd_json_variant *v, struct iovec *ret)`
  - `json_variant_unhex_iovec` (function, line 136) `static inline int json_variant_unhex_iovec(sd_json_variant *v, struct iovec *ret)`
  - `JSON_VARIANT_REPLACE` (macro, line 11)
  - `_JSON_VARIANT_ARRAY_FOREACH` (macro, line 28)
  - `JSON_VARIANT_ARRAY_FOREACH` (macro, line 36)
  - `_JSON_VARIANT_OBJECT_FOREACH` (macro, line 38)
  - `JSON_VARIANT_OBJECT_FOREACH` (macro, line 47)
  - `JSON_DISPATCH_ENUM_DEFINE` (macro, line 49)
  - `json_log` (macro, line 99)
  - `json_log_oom` (macro, line 107)
  - `JSON_VARIANT_STRING_CONST` (macro, line 140)
  - `_JSON_VARIANT_STRING_CONST` (macro, line 142)
  - `JSON_BUILD_STRV_ENV_PAIR` (macro, line 197)
  - `JSON_BUILD_IOVEC_BASE64` (macro, line 199)
  - `JSON_BUILD_IOVEC_HEX` (macro, line 200)
  - `JSON_BUILD_CONST_STRING` (macro, line 201)
  - `JSON_BUILD_IN4_ADDR` (macro, line 202)
  - `JSON_BUILD_IN6_ADDR` (macro, line 203)
  - `JSON_BUILD_IN_ADDR` (macro, line 204)
  - `JSON_BUILD_ETHER_ADDR` (macro, line 205)
  - `JSON_BUILD_HW_ADDR` (macro, line 206)
  - `JSON_BUILD_STRING_SET` (macro, line 207)
  - `JSON_BUILD_STRING_ORDERED_SET` (macro, line 208)
  - `JSON_BUILD_STRING_UNDERSCORIFY` (macro, line 209)
  - `JSON_BUILD_DUAL_TIMESTAMP` (macro, line 210)
  - `JSON_BUILD_RATELIMIT` (macro, line 211)
  - `JSON_BUILD_TRISTATE` (macro, line 212)
  - `JSON_BUILD_PIDREF` (macro, line 213)
  - `JSON_BUILD_DEVNUM` (macro, line 214)
  - `JSON_BUILD_PAIR_INTEGER_NON_ZERO` (macro, line 215)
  - `JSON_BUILD_PAIR_INTEGER_NON_NEGATIVE` (macro, line 217)
  - `JSON_BUILD_PAIR_UNSIGNED_NON_ZERO` (macro, line 218)
  - `JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL` (macro, line 219)
  - `JSON_BUILD_PAIR_FINITE_USEC` (macro, line 220)
  - `JSON_BUILD_PAIR_STRING_NON_EMPTY` (macro, line 221)
  - `JSON_BUILD_PAIR_STRV_NON_EMPTY` (macro, line 222)
  - `JSON_BUILD_PAIR_STRV_ENV_PAIR_NON_EMPTY` (macro, line 223)
  - `JSON_BUILD_PAIR_VARIANT_NON_NULL` (macro, line 224)
  - `JSON_BUILD_PAIR_VARIANT_NON_EMPTY` (macro, line 225)
  - `JSON_BUILD_PAIR_BYTE_ARRAY_NON_EMPTY` (macro, line 226)
  - `JSON_BUILD_PAIR_IN_ADDR_NON_NULL` (macro, line 227)
  - `JSON_BUILD_PAIR_IN4_ADDR_NON_NULL` (macro, line 228)
  - `JSON_BUILD_PAIR_IN6_ADDR_NON_NULL` (macro, line 229)
  - `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING` (macro, line 230)
  - `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING` (macro, line 231)
  - `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING` (macro, line 232)
  - `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL` (macro, line 233)
  - `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING_NON_NULL` (macro, line 234)
  - `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING_NON_NULL` (macro, line 235)
  - `JSON_BUILD_PAIR_ETHER_ADDR_NON_NULL` (macro, line 236)
  - `JSON_BUILD_PAIR_HW_ADDR_NON_NULL` (macro, line 237)
  - `JSON_BUILD_PAIR_DUAL_TIMESTAMP_NON_NULL` (macro, line 238)
  - `JSON_BUILD_PAIR_RATELIMIT_ENABLED` (macro, line 239)
  - `JSON_BUILD_PAIR_CALLBACK_NON_NULL` (macro, line 240)
  - `JSON_BUILD_PAIR_BASE64_NON_EMPTY` (macro, line 241)
  - `JSON_BUILD_PAIR_BASE32HEX_NON_EMPTY` (macro, line 242)
  - `JSON_BUILD_PAIR_HEX_NON_EMPTY` (macro, line 243)
  - `JSON_BUILD_PAIR_OCTESCAPE_NON_EMPTY` (macro, line 244)
  - `JSON_BUILD_PAIR_TRISTATE_NON_NULL` (macro, line 245)
  - `JSON_BUILD_PAIR_PIDREF_NON_NULL` (macro, line 246)
  - `JSON_BUILD_PAIR_IOVEC_BASE64` (macro, line 247)
  - `JSON_BUILD_PAIR_IOVEC_HEX` (macro, line 249)
  - `JSON_BUILD_PAIR_IN4_ADDR` (macro, line 250)
  - `JSON_BUILD_PAIR_IN6_ADDR` (macro, line 251)
  - `JSON_BUILD_PAIR_IN_ADDR` (macro, line 252)
  - `JSON_BUILD_PAIR_ETHER_ADDR` (macro, line 253)
  - `JSON_BUILD_PAIR_HW_ADDR` (macro, line 254)
  - `JSON_BUILD_PAIR_STRING_SET` (macro, line 255)
  - `JSON_BUILD_PAIR_STRING_ORDERED_SET` (macro, line 256)
  - `JSON_BUILD_PAIR_DUAL_TIMESTAMP` (macro, line 257)
  - `JSON_BUILD_PAIR_RATELIMIT` (macro, line 258)
  - `JSON_BUILD_PAIR_TRISTATE` (macro, line 259)
  - `JSON_BUILD_PAIR_PIDREF` (macro, line 260)
  - `JSON_BUILD_PAIR_DEVNUM` (macro, line 261)
  - `JSON_BUILD_PAIR_YES_NO` (macro, line 262)
  - `JSON_BUILD_PAIR_CONDITION_UNSIGNED` (macro, line 263)
  - `JSON_BUILD_PAIR_CONDITION_BOOLEAN` (macro, line 266)
  - `JSON_BUILD_PAIR_CONDITION_STRV` (macro, line 268)

## src/libsystemd/sd-json/sd-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `JsonSource` (struct, line 51)
  - `sd_json_variant` (struct, line 60)
  - `JsonStack` (struct, line 3010)
  - `json_source_new` (function, line 139) `static JsonSource* json_source_new(const char *name)`
  - `json_source_equal` (function, line 158) `static bool json_source_equal(JsonSource *a, JsonSource *b)`
  - `_JSON_VARIANT_MAGIC_MAX` (function, line 181) `*    _JSON_VARIANT_MAGIC_MAX (which is pretty low, within the first memory page, which is special...`
  - `json_variant_is_const_string` (function, line 194) `static bool json_variant_is_const_string(const sd_json_variant *v)`
  - `json_variant_is_regular` (function, line 205) `static bool json_variant_is_regular(const sd_json_variant *v)`
  - `json_variant_dereference` (function, line 213) `static sd_json_variant* json_variant_dereference(sd_json_variant *v)`
  - `json_variant_depth` (function, line 229) `static uint16_t json_variant_depth(sd_json_variant *v)`
  - `json_variant_formalize` (function, line 241) `static sd_json_variant* json_variant_formalize(sd_json_variant *v)`
  - `json_variant_conservative_formalize` (function, line 282) `static sd_json_variant* json_variant_conservative_formalize(sd_json_variant *v)`
  - `json_variant_new` (function, line 299) `static int json_variant_new(sd_json_variant **ret, sd_json_variant_type_t type, size_t space)`
  - `sd_json_variant_new_integer` (function, line 316) `_public_ int sd_json_variant_new_integer(sd_json_variant **ret, int64_t i)`
  - `sd_json_variant_new_unsigned` (function, line 337) `_public_ int sd_json_variant_new_unsigned(sd_json_variant **ret, uint64_t u)`
  - `sd_json_variant_new_real` (function, line 357) `_public_ int sd_json_variant_new_real(sd_json_variant **ret, double d)`
  - `sd_json_variant_new_boolean` (function, line 386) `_public_ int sd_json_variant_new_boolean(sd_json_variant **ret, int b)`
  - `sd_json_variant_new_null` (function, line 397) `_public_ int sd_json_variant_new_null(sd_json_variant **ret)`
  - `sd_json_variant_new_stringn` (function, line 404) `_public_ int sd_json_variant_new_stringn(sd_json_variant **ret, const char *s, size_t n)`
  - `sd_json_variant_new_string` (function, line 436) `_public_ int sd_json_variant_new_string(sd_json_variant **ret, const char *s)`
  - `sd_json_variant_new_base64` (function, line 440) `_public_ int sd_json_variant_new_base64(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_base32hex` (function, line 454) `_public_ int sd_json_variant_new_base32hex(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_hex` (function, line 467) `_public_ int sd_json_variant_new_hex(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_octescape` (function, line 480) `_public_ int sd_json_variant_new_octescape(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_id128` (function, line 493) `_public_ int sd_json_variant_new_id128(sd_json_variant **ret, sd_id128_t id)`
  - `sd_json_variant_new_uuid` (function, line 497) `_public_ int sd_json_variant_new_uuid(sd_json_variant **ret, sd_id128_t id)`
  - `json_variant_set` (function, line 501) `static void json_variant_set(sd_json_variant *a, sd_json_variant *b)`
  - `json_variant_copy_source` (function, line 558) `static void json_variant_copy_source(sd_json_variant *v, sd_json_variant *from)`
  - `json_variant_array_put_element` (function, line 569) `static int json_variant_array_put_element(sd_json_variant *array, sd_json_variant *element)`
  - `sd_json_variant_new_array` (function, line 594) `_public_ int sd_json_variant_new_array(sd_json_variant **ret, sd_json_variant **array, size_t n)`
  - `sd_json_variant_new_array_bytes` (function, line 625) `_public_ int sd_json_variant_new_array_bytes(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_array_strv` (function, line 661) `_public_ int sd_json_variant_new_array_strv(sd_json_variant **ret, char **l)`
  - `sd_json_variant_new_object` (function, line 718) `_public_ int sd_json_variant_new_object(sd_json_variant **ret, sd_json_variant **array, size_t n)`
  - `json_variant_size` (function, line 782) `static size_t json_variant_size(sd_json_variant* v)`
  - `json_variant_free_inner` (function, line 818) `static void json_variant_free_inner(sd_json_variant *v, bool force_sensitive)`
  - `json_variant_n_ref` (function, line 846) `static unsigned json_variant_n_ref(const sd_json_variant *v)`
  - `sd_json_variant_ref` (function, line 859) `_public_ sd_json_variant *sd_json_variant_ref(sd_json_variant *v)`
  - `sd_json_variant_unref` (function, line 875) `_public_ sd_json_variant *sd_json_variant_unref(sd_json_variant *v)`
  - `sd_json_variant_unref_many` (function, line 896) `_public_ void sd_json_variant_unref_many(sd_json_variant **array, size_t n)`
  - `sd_json_variant_string` (function, line 903) `_public_ const char* sd_json_variant_string(sd_json_variant *v)`
  - `sd_json_variant_boolean` (function, line 929) `_public_ int sd_json_variant_boolean(sd_json_variant *v)`
  - `sd_json_variant_integer` (function, line 950) `_public_ int64_t sd_json_variant_integer(sd_json_variant *v)`
  - `sd_json_variant_unsigned` (function, line 995) `_public_ uint64_t sd_json_variant_unsigned(sd_json_variant *v)`
  - `sd_json_variant_real` (function, line 1040) `_public_ double sd_json_variant_real(sd_json_variant *v)`
  - `sd_json_variant_is_negative` (function, line 1086) `_public_ int sd_json_variant_is_negative(sd_json_variant *v)`
  - `sd_json_variant_is_blank_object` (function, line 1122) `_public_ int sd_json_variant_is_blank_object(sd_json_variant *v)`
  - `sd_json_variant_is_blank_array` (function, line 1129) `_public_ int sd_json_variant_is_blank_array(sd_json_variant *v)`
  - `sd_json_variant_type` (function, line 1135) `_public_ sd_json_variant_type_t sd_json_variant_type(sd_json_variant *v)`
  - `sd_json_variant_has_type` (function, line 1170) `_function_no_sanitize_float_cast_overflow_
_public_ int sd_json_variant_has_type(sd_json_variant ...`
  - `sd_json_variant_is_string` (function, line 1223) `_public_ int sd_json_variant_is_string(sd_json_variant *v)`
  - `sd_json_variant_is_integer` (function, line 1227) `_public_ int sd_json_variant_is_integer(sd_json_variant *v)`
  - `sd_json_variant_is_unsigned` (function, line 1231) `_public_ int sd_json_variant_is_unsigned(sd_json_variant *v)`
  - `sd_json_variant_is_real` (function, line 1235) `_public_ int sd_json_variant_is_real(sd_json_variant *v)`
  - `sd_json_variant_is_number` (function, line 1239) `_public_ int sd_json_variant_is_number(sd_json_variant *v)`
  - `sd_json_variant_is_boolean` (function, line 1243) `_public_ int sd_json_variant_is_boolean(sd_json_variant *v)`
  - `sd_json_variant_is_array` (function, line 1247) `_public_ int sd_json_variant_is_array(sd_json_variant *v)`
  - `sd_json_variant_is_object` (function, line 1251) `_public_ int sd_json_variant_is_object(sd_json_variant *v)`
  - `sd_json_variant_is_null` (function, line 1255) `_public_ int sd_json_variant_is_null(sd_json_variant *v)`
  - `sd_json_variant_elements` (function, line 1259) `_public_ size_t sd_json_variant_elements(sd_json_variant *v)`
  - `sd_json_variant_by_index` (function, line 1279) `_public_ sd_json_variant *sd_json_variant_by_index(sd_json_variant *v, size_t index)`
  - `sd_json_variant_by_key_full` (function, line 1301) `_public_ sd_json_variant *sd_json_variant_by_key_full(sd_json_variant *v, const char *key, sd_jso...`
  - `sd_json_variant_by_key` (function, line 1378) `_public_ sd_json_variant *sd_json_variant_by_key(sd_json_variant *v, const char *key)`
  - `sd_json_variant_equal` (function, line 1382) `_public_ int sd_json_variant_equal(sd_json_variant *a, sd_json_variant *b)`
  - `sd_json_variant_sensitive` (function, line 1476) `_public_ void sd_json_variant_sensitive(sd_json_variant *v)`
  - `sd_json_variant_is_sensitive` (function, line 1497) `_public_ int sd_json_variant_is_sensitive(sd_json_variant *v)`
  - `sd_json_variant_is_sensitive_recursive` (function, line 1505) `_public_ int sd_json_variant_is_sensitive_recursive(sd_json_variant *v)`
  - `json_variant_propagate_sensitive` (function, line 1532) `static void json_variant_propagate_sensitive(sd_json_variant *from, sd_json_variant *to)`
  - `sd_json_variant_get_source` (function, line 1537) `_public_ int sd_json_variant_get_source(sd_json_variant *v, const char **ret_source, unsigned *re...`
  - `print_source` (function, line 1552) `static int print_source(FILE *f, sd_json_variant *v, sd_json_format_flags_t flags, bool whitespace)`
  - `json_format_string` (function, line 1603) `static void json_format_string(FILE *f, const char *q, sd_json_format_flags_t flags)`
  - `json_format` (function, line 1654) `static int json_format(FILE *f, sd_json_variant *v, sd_json_format_flags_t flags, const char *pre...`
  - `sd_json_variant_format` (function, line 1860) `_public_ int sd_json_variant_format(sd_json_variant *v, sd_json_format_flags_t flags, char **ret)`
  - `sd_json_variant_dump` (function, line 1890) `_public_ int sd_json_variant_dump(sd_json_variant *v, sd_json_format_flags_t flags, FILE *f, cons...`
  - `sd_json_variant_filter` (function, line 1926) `_public_ int sd_json_variant_filter(sd_json_variant **v, char **to_remove)`
  - `sd_json_variant_set_field` (function, line 1979) `_public_ int sd_json_variant_set_field(sd_json_variant **v, const char *field, sd_json_variant *v...`
  - `sd_json_variant_set_fieldb` (function, line 2048) `_public_ int sd_json_variant_set_fieldb(sd_json_variant **v, const char *field, ...)`
  - `sd_json_variant_set_field_string` (function, line 2062) `_public_ int sd_json_variant_set_field_string(sd_json_variant **v, const char *field, const char ...`
  - `sd_json_variant_set_field_id128` (function, line 2073) `_public_ int sd_json_variant_set_field_id128(sd_json_variant **v, const char *field, sd_id128_t v...`
  - `sd_json_variant_set_field_uuid` (function, line 2077) `_public_ int sd_json_variant_set_field_uuid(sd_json_variant **v, const char *field, sd_id128_t va...`
  - `sd_json_variant_set_field_integer` (function, line 2081) `_public_ int sd_json_variant_set_field_integer(sd_json_variant **v, const char *field, int64_t va...`
  - `sd_json_variant_set_field_unsigned` (function, line 2092) `_public_ int sd_json_variant_set_field_unsigned(sd_json_variant **v, const char *field, uint64_t ...`
  - `sd_json_variant_set_field_boolean` (function, line 2103) `_public_ int sd_json_variant_set_field_boolean(sd_json_variant **v, const char *field, int b)`
  - `sd_json_variant_set_field_strv` (function, line 2114) `_public_ int sd_json_variant_set_field_strv(sd_json_variant **v, const char *field, char **l)`
  - `sd_json_variant_merge_object` (function, line 2125) `_public_ int sd_json_variant_merge_object(sd_json_variant **v, sd_json_variant *m)`
  - `sd_json_variant_merge_objectb` (function, line 2188) `_public_ int sd_json_variant_merge_objectb(sd_json_variant **v, ...)`
  - `sd_json_variant_append_array` (function, line 2202) `_public_ int sd_json_variant_append_array(sd_json_variant **v, sd_json_variant *element)`
  - `sd_json_variant_append_arrayb` (function, line 2267) `_public_ int sd_json_variant_append_arrayb(sd_json_variant **v, ...)`
  - `sd_json_variant_find` (function, line 2281) `_public_ sd_json_variant *sd_json_variant_find(sd_json_variant *haystack, sd_json_variant *needle)`
  - `sd_json_variant_append_array_nodup` (function, line 2293) `_public_ int sd_json_variant_append_array_nodup(sd_json_variant **v, sd_json_variant *element)`
  - `sd_json_variant_strv` (function, line 2302) `_public_ int sd_json_variant_strv(sd_json_variant *v, char ***ret)`
  - `json_variant_copy` (function, line 2361) `static int json_variant_copy(sd_json_variant **nv, sd_json_variant *v)`
  - `json_single_ref` (function, line 2446) `static bool json_single_ref(sd_json_variant *v)`
  - `json_variant_set_source` (function, line 2460) `static int json_variant_set_source(sd_json_variant **v, JsonSource *source, unsigned line, unsign...`
  - `inc_lines_columns` (function, line 2516) `static void inc_lines_columns(unsigned *line, unsigned *column, const char *s, size_t n)`
  - `unhex_ucs2` (function, line 2548) `static int unhex_ucs2(const char *c, uint16_t *ret)`
  - `json_parse_string` (function, line 2584) `static int json_parse_string(const char **p, char **ret)`
  - `json_parse_number` (function, line 2708) `static int json_parse_number(const char **p, JsonValue *ret)`
  - `json_tokenize` (function, line 2813) `int json_tokenize(
                const char **p,
                char **ret_string,
           ...`
  - `json_stack_release` (function, line 3018) `static void json_stack_release(JsonStack *s)`
  - `json_parse_internal` (function, line 3024) `static int json_parse_internal(
                const char **input,
                JsonSource *s...`
  - `sd_json_parse_with_source` (function, line 3419) `_public_ int sd_json_parse_with_source(
                const char *string,
                const...`
  - `sd_json_parse_with_source_continue` (function, line 3441) `_public_ int sd_json_parse_with_source_continue(
                const char **p,
                ...`
  - `sd_json_parse` (function, line 3460) `_public_ int sd_json_parse(
                const char *string,
                sd_json_parse_fla...`
  - `sd_json_parse_continue` (function, line 3470) `_public_ int sd_json_parse_continue(
                const char **p,
                sd_json_pars...`
  - `sd_json_parse_file_at` (function, line 3480) `_public_ int sd_json_parse_file_at(
                FILE *f,
                int dir_fd,
        ...`
  - `sd_json_parse_file` (function, line 3502) `_public_ int sd_json_parse_file(
                FILE *f,
                const char *path,
     ...`
  - `json_underscorify` (function, line 3513) `char *json_underscorify(char *p)`
  - `json_dashify` (function, line 3525) `char *json_dashify(char *p)`
  - `sd_json_buildv` (function, line 3537) `_public_ int sd_json_buildv(sd_json_variant **ret, va_list ap)`
  - `sd_json_build` (function, line 5054) `_public_ int sd_json_build(sd_json_variant **ret, ...)`
  - `json_log_internal` (function, line 5065) `int json_log_internal(
                sd_json_variant *variant,
                int level,
     ...`
  - `dispatch_userdata` (function, line 5129) `static void* dispatch_userdata(const sd_json_dispatch_field *p, void *userdata)`
  - `sd_json_dispatch_full` (function, line 5142) `_public_ int sd_json_dispatch_full(
                sd_json_variant *v,
                const sd_...`
  - `sd_json_dispatch` (function, line 5308) `_public_ int sd_json_dispatch(
                sd_json_variant *v,
                const sd_json_...`
  - `sd_json_dispatch_stdbool` (function, line 5317) `_public_ int sd_json_dispatch_stdbool(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_intbool` (function, line 5335) `_public_ int sd_json_dispatch_intbool(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_tristate` (function, line 5353) `_public_ int sd_json_dispatch_tristate(const char *name, sd_json_variant *variant, sd_json_dispat...`
  - `sd_json_dispatch_int64` (function, line 5371) `_public_ int sd_json_dispatch_int64(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_uint64` (function, line 5394) `_public_ int sd_json_dispatch_uint64(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_uint32` (function, line 5420) `_public_ int sd_json_dispatch_uint32(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_int32` (function, line 5447) `_public_ int sd_json_dispatch_int32(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_int16` (function, line 5474) `_public_ int sd_json_dispatch_int16(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_uint16` (function, line 5498) `_public_ int sd_json_dispatch_uint16(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_int8` (function, line 5522) `_public_ int sd_json_dispatch_int8(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `sd_json_dispatch_uint8` (function, line 5546) `_public_ int sd_json_dispatch_uint8(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_double` (function, line 5570) `_public_ int sd_json_dispatch_double(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_string` (function, line 5592) `_public_ int sd_json_dispatch_string(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_const_string` (function, line 5616) `_public_ int sd_json_dispatch_const_string(const char *name, sd_json_variant *variant, sd_json_di...`
  - `sd_json_dispatch_strv` (function, line 5637) `_public_ int sd_json_dispatch_strv(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 5667) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `sd_json_dispatch_variant` (function, line 5683) `_public_ int sd_json_dispatch_variant(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_variant_noref` (function, line 5694) `_public_ int sd_json_dispatch_variant_noref(const char *name, sd_json_variant *variant, sd_json_d...`
  - `sd_json_dispatch_uid_gid` (function, line 5705) `_public_ int sd_json_dispatch_uid_gid(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_id128` (function, line 5735) `_public_ int sd_json_dispatch_id128(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_signal` (function, line 5757) `_public_ int sd_json_dispatch_signal(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_unsupported` (function, line 5786) `_public_ int sd_json_dispatch_unsupported(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `json_cmp_strings` (function, line 5790) `static int json_cmp_strings(const void *x, const void *y)`
  - `sd_json_variant_sort` (function, line 5799) `_public_ int sd_json_variant_sort(sd_json_variant **v)`
  - `sd_json_variant_normalize` (function, line 5839) `_public_ int sd_json_variant_normalize(sd_json_variant **v)`
  - `sd_json_variant_is_normalized` (function, line 5900) `_public_ int sd_json_variant_is_normalized(sd_json_variant *v)`
  - `sd_json_variant_is_sorted` (function, line 5919) `_public_ int sd_json_variant_is_sorted(sd_json_variant *v)`
  - `sd_json_variant_unbase64` (function, line 5932) `_public_ int sd_json_variant_unbase64(sd_json_variant *v, void **ret, size_t *ret_size)`
  - `sd_json_variant_unhex` (function, line 5939) `_public_ int sd_json_variant_unhex(sd_json_variant *v, void **ret, size_t *ret_size)`
  - `DEPTH_MAX` (macro, line 47)
  - `INLINE_STRING_MAX` (macro, line 131)
