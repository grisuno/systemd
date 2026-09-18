# Subsystem: sd-json

## src/libsystemd/sd-json/json-internal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JsonValue` (union, line 11)
  - `json_tokenize` (function, line 76) `int json_tokenize(const char **p, char **ret_string, JsonValue *ret_value, unsigned *ret_line, unsigned *ret_column, void **state, unsigned *line, unsigned *column);`
  - `JSON_VALUE_NULL` (macro, line 24) `#define JSON_VALUE_NULL`
  - `JSON_VARIANT_MAGIC_TRUE` (macro, line 32) `#define JSON_VARIANT_MAGIC_TRUE`
  - `JSON_VARIANT_MAGIC_FALSE` (macro, line 34) `#define JSON_VARIANT_MAGIC_FALSE`
  - `JSON_VARIANT_MAGIC_NULL` (macro, line 36) `#define JSON_VARIANT_MAGIC_NULL`
  - `JSON_VARIANT_MAGIC_ZERO_INTEGER` (macro, line 38) `#define JSON_VARIANT_MAGIC_ZERO_INTEGER`
  - `JSON_VARIANT_MAGIC_ZERO_UNSIGNED` (macro, line 40) `#define JSON_VARIANT_MAGIC_ZERO_UNSIGNED`
  - `JSON_VARIANT_MAGIC_ZERO_REAL` (macro, line 42) `#define JSON_VARIANT_MAGIC_ZERO_REAL`
  - `JSON_VARIANT_MAGIC_EMPTY_STRING` (macro, line 44) `#define JSON_VARIANT_MAGIC_EMPTY_STRING`
  - `JSON_VARIANT_MAGIC_EMPTY_ARRAY` (macro, line 46) `#define JSON_VARIANT_MAGIC_EMPTY_ARRAY`
  - `JSON_VARIANT_MAGIC_EMPTY_OBJECT` (macro, line 48) `#define JSON_VARIANT_MAGIC_EMPTY_OBJECT`
  - `_JSON_VARIANT_MAGIC_MAX` (macro, line 50) `#define _JSON_VARIANT_MAGIC_MAX`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/test/test-json.c`

## src/libsystemd/sd-json/json-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_dispatch_unhex_iovec` (function, line 29) `int json_dispatch_unhex_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `json_dispatch_unbase64_iovec` (function, line 52) `int json_dispatch_unbase64_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `json_dispatch_byte_array_iovec` (function, line 75) `int json_dispatch_byte_array_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 97) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_dispatch_user_group_name` (function, line 121) `int json_dispatch_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `json_dispatch_const_user_group_name` (function, line 137) `int json_dispatch_const_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `json_dispatch_const_unit_name` (function, line 156) `int json_dispatch_const_unit_name(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `json_dispatch_in_addr` (function, line 183) `int json_dispatch_in_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_dispatch_in6_addr` (function, line 217) `int json_dispatch_in6_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `json_dispatch_const_path` (function, line 251) `int json_dispatch_const_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t...`
  - `json_dispatch_path` (function, line 274) `int json_dispatch_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags...`
  - `json_dispatch_strv_path` (function, line 291) `int json_dispatch_strv_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 307) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_dispatch_const_filename` (function, line 321) `int json_dispatch_const_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `json_dispatch_filename` (function, line 340) `int json_dispatch_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `json_dispatch_const_version` (function, line 357) `int json_dispatch_const_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_version` (function, line 378) `int json_dispatch_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_variant_new_pidref` (function, line 395) `int json_variant_new_pidref(sd_json_variant **ret, PidRef *pidref)`
  - `json_dispatch_pidref` (function, line 425) `int json_dispatch_pidref(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fla...`
  - `json_dispatch_ifindex` (function, line 551) `int json_dispatch_ifindex(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fl...`
  - `json_dispatch_log_level` (function, line 571) `int json_dispatch_log_level(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `json_variant_new_devnum` (function, line 599) `int json_variant_new_devnum(sd_json_variant **ret, dev_t devnum)`
  - `json_dispatch_devnum` (function, line 609) `int json_dispatch_devnum(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t fla...`
  - `json_dispatch_strv_environment` (function, line 642) `int json_dispatch_strv_environment(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 656) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`
  - `json_variant_new_stat` (function, line 675) `static int json_variant_new_stat(sd_json_variant **ret, const struct stat *st)`
  - `json_variant_new_file_handle` (function, line 703) `static int json_variant_new_file_handle(sd_json_variant **ret, const struct file_handle *fid)`
  - `json_variant_new_fd_info` (function, line 715) `int json_variant_new_fd_info(sd_json_variant **ret, int fd)`
  - `json_dispatch_access_mode` (function, line 753) `int json_dispatch_access_mode(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `json_variant_compare` (function, line 795) `int json_variant_compare(sd_json_variant *a, sd_json_variant *b)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 869) `JSON_VARIANT_OBJECT_FOREACH(k, v, a)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 880) `JSON_VARIANT_OBJECT_FOREACH(k, v, b)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/devnum-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/glyph-util.h`, `src/basic/in-addr-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/stat-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/syslog-util.h`, `src/basic/unit-name.h`, `src/basic/user-util.h`, `src/include/override/netinet/in.h`, `src/libsystemd/sd-json/json-util.h`

## src/libsystemd/sd-json/json-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `json_variant_foreach_state` (struct, line 24)
  - `json_variant_set_field_non_null` (function, line 20) `static inline int json_variant_set_field_non_null(sd_json_variant **v, const char *field, sd_json...`
  - `_JSON_VARIANT_OBJECT_FOREACH` (function, line 48) `_JSON_VARIANT_OBJECT_FOREACH(k, e, v, UNIQ_T(state, UNIQ))

#define JSON_DISPATCH_ENUM_DEFINE(nam...`
  - `json_dispatch_level` (function, line 80) `static inline int json_dispatch_level(sd_json_dispatch_flags_t flags)`
  - `json_variant_unbase64_iovec` (function, line 133) `static inline int json_variant_unbase64_iovec(sd_json_variant *v, struct iovec *ret)`
  - `json_variant_unhex_iovec` (function, line 137) `static inline int json_variant_unhex_iovec(sd_json_variant *v, struct iovec *ret)`
  - `json_log_internal` (function, line 98) `int json_log_internal(sd_json_variant *variant, int level, int error, const char *file, int line, const char *func, const char *format, ...) _printf_(7, 8);`
  - `json_dispatch_unbase64_iovec` (function, line 112) `int json_dispatch_unbase64_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_byte_array_iovec` (function, line 113) `int json_dispatch_byte_array_iovec(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_user_group_name` (function, line 114) `int json_dispatch_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_const_user_group_name` (function, line 115) `int json_dispatch_const_user_group_name(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_const_unit_name` (function, line 116) `int json_dispatch_const_unit_name(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_in_addr` (function, line 117) `int json_dispatch_in_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_in6_addr` (function, line 118) `int json_dispatch_in6_addr(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_path` (function, line 119) `int json_dispatch_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_const_path` (function, line 120) `int json_dispatch_const_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_strv_path` (function, line 121) `int json_dispatch_strv_path(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_filename` (function, line 122) `int json_dispatch_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_const_filename` (function, line 123) `int json_dispatch_const_filename(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_version` (function, line 124) `int json_dispatch_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_const_version` (function, line 125) `int json_dispatch_const_version(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_pidref` (function, line 126) `int json_dispatch_pidref(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_devnum` (function, line 127) `int json_dispatch_devnum(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_ifindex` (function, line 128) `int json_dispatch_ifindex(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_log_level` (function, line 129) `int json_dispatch_log_level(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_strv_environment` (function, line 130) `int json_dispatch_strv_environment(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_dispatch_access_mode` (function, line 131) `int json_dispatch_access_mode(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flags, void *userdata);`
  - `json_variant_new_devnum` (function, line 272) `int json_variant_new_devnum(sd_json_variant **ret, dev_t devnum);`
  - `json_variant_new_fd_info` (function, line 273) `int json_variant_new_fd_info(sd_json_variant **ret, int fd);`
  - `json_underscorify` (function, line 275) `char *json_underscorify(char *p);`
  - `json_dashify` (function, line 276) `char *json_dashify(char *p);`
  - `json_variant_compare` (function, line 278) `int json_variant_compare(sd_json_variant *a, sd_json_variant *b);`
  - `JSON_VARIANT_REPLACE` (macro, line 12) `#define JSON_VARIANT_REPLACE(v, q)`
  - `_JSON_VARIANT_ARRAY_FOREACH` (macro, line 29) `#define _JSON_VARIANT_ARRAY_FOREACH(i, v, state)`
  - `JSON_VARIANT_ARRAY_FOREACH` (macro, line 36) `#define JSON_VARIANT_ARRAY_FOREACH(i, v)`
  - `_JSON_VARIANT_OBJECT_FOREACH` (macro, line 39) `#define _JSON_VARIANT_OBJECT_FOREACH(k, e, v, state)`
  - `JSON_VARIANT_OBJECT_FOREACH` (macro, line 47) `#define JSON_VARIANT_OBJECT_FOREACH(k, e, v)`
  - `JSON_DISPATCH_ENUM_DEFINE` (macro, line 50) `#define JSON_DISPATCH_ENUM_DEFINE(name, type, func)`
  - `json_log` (macro, line 100) `#define json_log(variant, flags, error, ...)`
  - `json_log_oom` (macro, line 108) `#define json_log_oom(variant, flags)`
  - `JSON_VARIANT_STRING_CONST` (macro, line 141) `#define JSON_VARIANT_STRING_CONST(x)`
  - `_JSON_VARIANT_STRING_CONST` (macro, line 143) `#define _JSON_VARIANT_STRING_CONST(xq, x)`
  - `JSON_BUILD_STRV_ENV_PAIR` (macro, line 198) `#define JSON_BUILD_STRV_ENV_PAIR(l)`
  - `JSON_BUILD_IOVEC_BASE64` (macro, line 199) `#define JSON_BUILD_IOVEC_BASE64(iov)`
  - `JSON_BUILD_IOVEC_HEX` (macro, line 200) `#define JSON_BUILD_IOVEC_HEX(iov)`
  - `JSON_BUILD_CONST_STRING` (macro, line 201) `#define JSON_BUILD_CONST_STRING(s)`
  - `JSON_BUILD_IN4_ADDR` (macro, line 202) `#define JSON_BUILD_IN4_ADDR(v)`
  - `JSON_BUILD_IN6_ADDR` (macro, line 203) `#define JSON_BUILD_IN6_ADDR(v)`
  - `JSON_BUILD_IN_ADDR` (macro, line 204) `#define JSON_BUILD_IN_ADDR(f, v)`
  - `JSON_BUILD_ETHER_ADDR` (macro, line 205) `#define JSON_BUILD_ETHER_ADDR(v)`
  - `JSON_BUILD_HW_ADDR` (macro, line 206) `#define JSON_BUILD_HW_ADDR(v)`
  - `JSON_BUILD_STRING_SET` (macro, line 207) `#define JSON_BUILD_STRING_SET(s)`
  - `JSON_BUILD_STRING_ORDERED_SET` (macro, line 208) `#define JSON_BUILD_STRING_ORDERED_SET(s)`
  - `JSON_BUILD_STRING_UNDERSCORIFY` (macro, line 209) `#define JSON_BUILD_STRING_UNDERSCORIFY(s)`
  - `JSON_BUILD_DUAL_TIMESTAMP` (macro, line 210) `#define JSON_BUILD_DUAL_TIMESTAMP(t)`
  - `JSON_BUILD_RATELIMIT` (macro, line 211) `#define JSON_BUILD_RATELIMIT(rl)`
  - `JSON_BUILD_TRISTATE` (macro, line 212) `#define JSON_BUILD_TRISTATE(i)`
  - `JSON_BUILD_PIDREF` (macro, line 213) `#define JSON_BUILD_PIDREF(p)`
  - `JSON_BUILD_DEVNUM` (macro, line 214) `#define JSON_BUILD_DEVNUM(d)`
  - `JSON_BUILD_PAIR_INTEGER_NON_ZERO` (macro, line 216) `#define JSON_BUILD_PAIR_INTEGER_NON_ZERO(name, i)`
  - `JSON_BUILD_PAIR_INTEGER_NON_NEGATIVE` (macro, line 217) `#define JSON_BUILD_PAIR_INTEGER_NON_NEGATIVE(name, i)`
  - `JSON_BUILD_PAIR_UNSIGNED_NON_ZERO` (macro, line 218) `#define JSON_BUILD_PAIR_UNSIGNED_NON_ZERO(name, u)`
  - `JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL` (macro, line 219) `#define JSON_BUILD_PAIR_UNSIGNED_NOT_EQUAL(name, u, eq)`
  - `JSON_BUILD_PAIR_FINITE_USEC` (macro, line 220) `#define JSON_BUILD_PAIR_FINITE_USEC(name, u)`
  - `JSON_BUILD_PAIR_STRING_NON_EMPTY` (macro, line 221) `#define JSON_BUILD_PAIR_STRING_NON_EMPTY(name, s)`
  - `JSON_BUILD_PAIR_STRV_NON_EMPTY` (macro, line 222) `#define JSON_BUILD_PAIR_STRV_NON_EMPTY(name, l)`
  - `JSON_BUILD_PAIR_STRV_ENV_PAIR_NON_EMPTY` (macro, line 223) `#define JSON_BUILD_PAIR_STRV_ENV_PAIR_NON_EMPTY(name, l)`
  - `JSON_BUILD_PAIR_VARIANT_NON_NULL` (macro, line 224) `#define JSON_BUILD_PAIR_VARIANT_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_VARIANT_NON_EMPTY` (macro, line 225) `#define JSON_BUILD_PAIR_VARIANT_NON_EMPTY(name, v)`
  - `JSON_BUILD_PAIR_BYTE_ARRAY_NON_EMPTY` (macro, line 226) `#define JSON_BUILD_PAIR_BYTE_ARRAY_NON_EMPTY(name, v, n)`
  - `JSON_BUILD_PAIR_IN_ADDR_NON_NULL` (macro, line 227) `#define JSON_BUILD_PAIR_IN_ADDR_NON_NULL(name, f, v)`
  - `JSON_BUILD_PAIR_IN4_ADDR_NON_NULL` (macro, line 228) `#define JSON_BUILD_PAIR_IN4_ADDR_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_IN6_ADDR_NON_NULL` (macro, line 229) `#define JSON_BUILD_PAIR_IN6_ADDR_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING` (macro, line 230) `#define JSON_BUILD_PAIR_IN_ADDR_WITH_STRING(name, f, v)`
  - `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING` (macro, line 231) `#define JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING(name, v)`
  - `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING` (macro, line 232) `#define JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING(name, v)`
  - `JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL` (macro, line 233) `#define JSON_BUILD_PAIR_IN_ADDR_WITH_STRING_NON_NULL(name, f, v)`
  - `JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING_NON_NULL` (macro, line 234) `#define JSON_BUILD_PAIR_IN4_ADDR_WITH_STRING_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING_NON_NULL` (macro, line 235) `#define JSON_BUILD_PAIR_IN6_ADDR_WITH_STRING_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_ETHER_ADDR_NON_NULL` (macro, line 236) `#define JSON_BUILD_PAIR_ETHER_ADDR_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_HW_ADDR_NON_NULL` (macro, line 237) `#define JSON_BUILD_PAIR_HW_ADDR_NON_NULL(name, v)`
  - `JSON_BUILD_PAIR_DUAL_TIMESTAMP_NON_NULL` (macro, line 238) `#define JSON_BUILD_PAIR_DUAL_TIMESTAMP_NON_NULL(name, t)`
  - `JSON_BUILD_PAIR_RATELIMIT_ENABLED` (macro, line 239) `#define JSON_BUILD_PAIR_RATELIMIT_ENABLED(name, rl)`
  - `JSON_BUILD_PAIR_CALLBACK_NON_NULL` (macro, line 240) `#define JSON_BUILD_PAIR_CALLBACK_NON_NULL(name, c, u)`
  - `JSON_BUILD_PAIR_BASE64_NON_EMPTY` (macro, line 241) `#define JSON_BUILD_PAIR_BASE64_NON_EMPTY(name, v, n)`
  - `JSON_BUILD_PAIR_BASE32HEX_NON_EMPTY` (macro, line 242) `#define JSON_BUILD_PAIR_BASE32HEX_NON_EMPTY(name, v, n)`
  - `JSON_BUILD_PAIR_HEX_NON_EMPTY` (macro, line 243) `#define JSON_BUILD_PAIR_HEX_NON_EMPTY(name, v, n)`
  - `JSON_BUILD_PAIR_OCTESCAPE_NON_EMPTY` (macro, line 244) `#define JSON_BUILD_PAIR_OCTESCAPE_NON_EMPTY(name, v, n)`
  - `JSON_BUILD_PAIR_TRISTATE_NON_NULL` (macro, line 245) `#define JSON_BUILD_PAIR_TRISTATE_NON_NULL(name, i)`
  - `JSON_BUILD_PAIR_PIDREF_NON_NULL` (macro, line 246) `#define JSON_BUILD_PAIR_PIDREF_NON_NULL(name, p)`
  - `JSON_BUILD_PAIR_IOVEC_BASE64` (macro, line 248) `#define JSON_BUILD_PAIR_IOVEC_BASE64(name, iov)`
  - `JSON_BUILD_PAIR_IOVEC_HEX` (macro, line 249) `#define JSON_BUILD_PAIR_IOVEC_HEX(name, iov)`
  - `JSON_BUILD_PAIR_IN4_ADDR` (macro, line 250) `#define JSON_BUILD_PAIR_IN4_ADDR(name, v)`
  - `JSON_BUILD_PAIR_IN6_ADDR` (macro, line 251) `#define JSON_BUILD_PAIR_IN6_ADDR(name, v)`
  - `JSON_BUILD_PAIR_IN_ADDR` (macro, line 252) `#define JSON_BUILD_PAIR_IN_ADDR(name, f, v)`
  - `JSON_BUILD_PAIR_ETHER_ADDR` (macro, line 253) `#define JSON_BUILD_PAIR_ETHER_ADDR(name, v)`
  - `JSON_BUILD_PAIR_HW_ADDR` (macro, line 254) `#define JSON_BUILD_PAIR_HW_ADDR(name, v)`
  - `JSON_BUILD_PAIR_STRING_SET` (macro, line 255) `#define JSON_BUILD_PAIR_STRING_SET(name, s)`
  - `JSON_BUILD_PAIR_STRING_ORDERED_SET` (macro, line 256) `#define JSON_BUILD_PAIR_STRING_ORDERED_SET(name, s)`
  - `JSON_BUILD_PAIR_DUAL_TIMESTAMP` (macro, line 257) `#define JSON_BUILD_PAIR_DUAL_TIMESTAMP(name, t)`
  - `JSON_BUILD_PAIR_RATELIMIT` (macro, line 258) `#define JSON_BUILD_PAIR_RATELIMIT(name, rl)`
  - `JSON_BUILD_PAIR_TRISTATE` (macro, line 259) `#define JSON_BUILD_PAIR_TRISTATE(name, i)`
  - `JSON_BUILD_PAIR_PIDREF` (macro, line 260) `#define JSON_BUILD_PAIR_PIDREF(name, p)`
  - `JSON_BUILD_PAIR_DEVNUM` (macro, line 261) `#define JSON_BUILD_PAIR_DEVNUM(name, d)`
  - `JSON_BUILD_PAIR_YES_NO` (macro, line 262) `#define JSON_BUILD_PAIR_YES_NO(name, b)`
  - `JSON_BUILD_PAIR_CONDITION_UNSIGNED` (macro, line 264) `#define JSON_BUILD_PAIR_CONDITION_UNSIGNED(condition, name, value)`
  - `JSON_BUILD_PAIR_CONDITION_BOOLEAN` (macro, line 266) `#define JSON_BUILD_PAIR_CONDITION_BOOLEAN(condition, name, value)`
  - `JSON_BUILD_PAIR_CONDITION_STRV` (macro, line 268) `#define JSON_BUILD_PAIR_CONDITION_STRV(condition, name, value)`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-json.h`
- Imported by: `src/analyze/analyze-dlopen-metadata.c`, `src/analyze/analyze-inspect-elf.c`, `src/ask-password/ask-password.c`, `src/bootctl/bootctl-install.c`, `src/core/varlink-cgroup.c`, `src/core/varlink-common.c`, `src/core/varlink-dynamic-user.c`, `src/core/varlink-execute.c`, `src/core/varlink-manager.c`, `src/core/varlink-unit.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/creds/creds.c`, `src/cryptenroll/cryptenroll-fido2.c`, `src/cryptenroll/cryptenroll-list.c`, `src/cryptenroll/cryptenroll-pkcs11.c`, `src/cryptenroll/cryptenroll-recovery.c`, `src/cryptenroll/cryptenroll-tpm2.c`, `src/cryptenroll/cryptenroll-wipe.c`, `src/cryptsetup/cryptsetup-tokens/cryptsetup-token-systemd-tpm2.c`, `src/cryptsetup/cryptsetup-tokens/luks2-fido2.c`, `src/cryptsetup/cryptsetup.c`, `src/dissect/dissect.c`, `src/factory-reset/factory-reset-tool.c`, `src/fuzz/fuzz-bootspec.c`, `src/hibernate-resume/hibernate-resume-config.c`, `src/home/homectl-fido2.c`, `src/home/homectl-recovery-key.c`, `src/home/homectl.c`, `src/home/homed-home.c`, `src/home/homed-varlink.c`, `src/home/homework-luks.c`, `src/home/homework.c`, `src/home/user-record-sign.c`, `src/home/user-record-util.c`, `src/hostname/hostnamed.c`, `src/import/import-generator.c`, `src/import/importd.c`, `src/import/pull-oci.c`, `src/journal/journalctl-varlink-server.c`, `src/libsystemd-network/lldp-neighbor.c`, `src/libsystemd-network/sd-dhcp-client-id.c`, `src/libsystemd-network/sd-dhcp-server-lease.c`, `src/libsystemd-network/sd-lldp-tx.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-json/json-util.c`, `src/libsystemd/sd-json/sd-json.c`, `src/libsystemd/sd-varlink/sd-varlink-idl.c`, `src/libsystemd/sd-varlink/sd-varlink.c`, `src/login/logind-varlink.c`, `src/login/pam_systemd.c`, `src/machine/image-varlink.c`, `src/machine/machine-varlink.c`, `src/machine/machined-varlink.c`, `src/mountfsd/mountwork.c`, `src/network/networkctl-description.c`, `src/network/networkctl-lldp.c`, `src/network/networkctl-status-link.c`, `src/network/networkd-json.c`, `src/network/networkd-link-varlink.c`, `src/network/networkd-manager-varlink.c`, `src/network/networkd-serialize.c`, `src/network/wait-online/wait-online-manager.c`, `src/nspawn/nspawn-oci.c`, `src/nsresourced/nsresourcework.c`, `src/nsresourced/userns-registry.c`, `src/nss-resolve/nss-resolve.c`, `src/oom/oomd-manager.c`, `src/pcrextend/pcrextend.c`, `src/pcrlock/pcrlock.c`, `src/repart/repart.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-dns-server.c`, `src/resolve/resolved-hook.c`, `src/resolve/resolved-manager.c`, `src/resolve/resolved-static-records.c`, `src/resolve/resolved-varlink.c`, `src/shared/creds-util.c`, `src/shared/dissect-image.c`, `src/shared/dns-configuration.c`, `src/shared/dns-question.c`, `src/shared/dns-rr.c`, `src/shared/elf-util.c`, `src/shared/format-table.c`, `src/shared/group-record.c`, `src/shared/machine-bind-user.c`, `src/shared/metrics.c`, `src/shared/nsresource.c`, `src/shared/swtpm-util.c`, `src/shared/tpm2-util.c`, `src/shared/user-record.c`, `src/shared/userdb.c`, `src/shared/varlink-io.systemd.service.c`, `src/sysupdate/updatectl.c`, `src/test/test-format-table.c`, `src/test/test-json.c`, `src/test/test-varlink-idl.c`, `src/test/test-varlink.c`, `src/udev/udev-dump.c`, `src/udev/udev-varlink.c`, `src/userdb/userwork.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-util.c`

## src/libsystemd/sd-json/sd-json.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `JsonSource` (struct, line 51)
  - `sd_json_variant` (struct, line 60)
  - `JsonStack` (struct, line 3010)
  - `JsonExpect` (enum, line 2992)
  - `n_ref` (type_alias, line 50) `typedef struct JsonSource { /* When we parse from a file or similar, encodes the filename, to indicate the source of a json variant */ unsigned n_ref;`
  - `expect` (type_alias, line 3009) `typedef struct JsonStack { JsonExpect expect;`
  - `json_source_new` (function, line 140) `static JsonSource* json_source_new(const char *name)`
  - `json_source_equal` (function, line 159) `static bool json_source_equal(JsonSource *a, JsonSource *b)`
  - `_JSON_VARIANT_MAGIC_MAX` (function, line 181) `*    _JSON_VARIANT_MAGIC_MAX (which is pretty low, within the first memory page, which is special...`
  - `json_variant_is_const_string` (function, line 195) `static bool json_variant_is_const_string(const sd_json_variant *v)`
  - `json_variant_is_regular` (function, line 206) `static bool json_variant_is_regular(const sd_json_variant *v)`
  - `json_variant_dereference` (function, line 214) `static sd_json_variant* json_variant_dereference(sd_json_variant *v)`
  - `json_variant_depth` (function, line 230) `static uint16_t json_variant_depth(sd_json_variant *v)`
  - `json_variant_formalize` (function, line 242) `static sd_json_variant* json_variant_formalize(sd_json_variant *v)`
  - `json_variant_conservative_formalize` (function, line 283) `static sd_json_variant* json_variant_conservative_formalize(sd_json_variant *v)`
  - `json_variant_new` (function, line 300) `static int json_variant_new(sd_json_variant **ret, sd_json_variant_type_t type, size_t space)`
  - `sd_json_variant_new_integer` (function, line 317) `_public_ int sd_json_variant_new_integer(sd_json_variant **ret, int64_t i)`
  - `sd_json_variant_new_unsigned` (function, line 338) `_public_ int sd_json_variant_new_unsigned(sd_json_variant **ret, uint64_t u)`
  - `sd_json_variant_new_real` (function, line 358) `_public_ int sd_json_variant_new_real(sd_json_variant **ret, double d)`
  - `sd_json_variant_new_boolean` (function, line 387) `_public_ int sd_json_variant_new_boolean(sd_json_variant **ret, int b)`
  - `sd_json_variant_new_null` (function, line 398) `_public_ int sd_json_variant_new_null(sd_json_variant **ret)`
  - `sd_json_variant_new_stringn` (function, line 405) `_public_ int sd_json_variant_new_stringn(sd_json_variant **ret, const char *s, size_t n)`
  - `sd_json_variant_new_string` (function, line 437) `_public_ int sd_json_variant_new_string(sd_json_variant **ret, const char *s)`
  - `sd_json_variant_new_base64` (function, line 441) `_public_ int sd_json_variant_new_base64(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_base32hex` (function, line 455) `_public_ int sd_json_variant_new_base32hex(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_hex` (function, line 468) `_public_ int sd_json_variant_new_hex(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_octescape` (function, line 481) `_public_ int sd_json_variant_new_octescape(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_id128` (function, line 494) `_public_ int sd_json_variant_new_id128(sd_json_variant **ret, sd_id128_t id)`
  - `sd_json_variant_new_uuid` (function, line 498) `_public_ int sd_json_variant_new_uuid(sd_json_variant **ret, sd_id128_t id)`
  - `json_variant_set` (function, line 502) `static void json_variant_set(sd_json_variant *a, sd_json_variant *b)`
  - `json_variant_copy_source` (function, line 559) `static void json_variant_copy_source(sd_json_variant *v, sd_json_variant *from)`
  - `json_variant_array_put_element` (function, line 570) `static int json_variant_array_put_element(sd_json_variant *array, sd_json_variant *element)`
  - `sd_json_variant_new_array` (function, line 595) `_public_ int sd_json_variant_new_array(sd_json_variant **ret, sd_json_variant **array, size_t n)`
  - `sd_json_variant_new_array_bytes` (function, line 626) `_public_ int sd_json_variant_new_array_bytes(sd_json_variant **ret, const void *p, size_t n)`
  - `sd_json_variant_new_array_strv` (function, line 662) `_public_ int sd_json_variant_new_array_strv(sd_json_variant **ret, char **l)`
  - `sd_json_variant_new_object` (function, line 719) `_public_ int sd_json_variant_new_object(sd_json_variant **ret, sd_json_variant **array, size_t n)`
  - `json_variant_size` (function, line 783) `static size_t json_variant_size(sd_json_variant* v)`
  - `json_variant_free_inner` (function, line 819) `static void json_variant_free_inner(sd_json_variant *v, bool force_sensitive)`
  - `json_variant_n_ref` (function, line 847) `static unsigned json_variant_n_ref(const sd_json_variant *v)`
  - `sd_json_variant_ref` (function, line 860) `_public_ sd_json_variant *sd_json_variant_ref(sd_json_variant *v)`
  - `sd_json_variant_unref` (function, line 876) `_public_ sd_json_variant *sd_json_variant_unref(sd_json_variant *v)`
  - `sd_json_variant_unref_many` (function, line 897) `_public_ void sd_json_variant_unref_many(sd_json_variant **array, size_t n)`
  - `sd_json_variant_string` (function, line 904) `_public_ const char* sd_json_variant_string(sd_json_variant *v)`
  - `sd_json_variant_boolean` (function, line 930) `_public_ int sd_json_variant_boolean(sd_json_variant *v)`
  - `sd_json_variant_integer` (function, line 951) `_public_ int64_t sd_json_variant_integer(sd_json_variant *v)`
  - `sd_json_variant_unsigned` (function, line 996) `_public_ uint64_t sd_json_variant_unsigned(sd_json_variant *v)`
  - `sd_json_variant_real` (function, line 1041) `_public_ double sd_json_variant_real(sd_json_variant *v)`
  - `sd_json_variant_is_negative` (function, line 1087) `_public_ int sd_json_variant_is_negative(sd_json_variant *v)`
  - `sd_json_variant_is_blank_object` (function, line 1123) `_public_ int sd_json_variant_is_blank_object(sd_json_variant *v)`
  - `sd_json_variant_is_blank_array` (function, line 1130) `_public_ int sd_json_variant_is_blank_array(sd_json_variant *v)`
  - `sd_json_variant_type` (function, line 1136) `_public_ sd_json_variant_type_t sd_json_variant_type(sd_json_variant *v)`
  - `sd_json_variant_has_type` (function, line 1172) `_function_no_sanitize_float_cast_overflow_
_public_ int sd_json_variant_has_type(sd_json_variant ...`
  - `sd_json_variant_is_string` (function, line 1224) `_public_ int sd_json_variant_is_string(sd_json_variant *v)`
  - `sd_json_variant_is_integer` (function, line 1228) `_public_ int sd_json_variant_is_integer(sd_json_variant *v)`
  - `sd_json_variant_is_unsigned` (function, line 1232) `_public_ int sd_json_variant_is_unsigned(sd_json_variant *v)`
  - `sd_json_variant_is_real` (function, line 1236) `_public_ int sd_json_variant_is_real(sd_json_variant *v)`
  - `sd_json_variant_is_number` (function, line 1240) `_public_ int sd_json_variant_is_number(sd_json_variant *v)`
  - `sd_json_variant_is_boolean` (function, line 1244) `_public_ int sd_json_variant_is_boolean(sd_json_variant *v)`
  - `sd_json_variant_is_array` (function, line 1248) `_public_ int sd_json_variant_is_array(sd_json_variant *v)`
  - `sd_json_variant_is_object` (function, line 1252) `_public_ int sd_json_variant_is_object(sd_json_variant *v)`
  - `sd_json_variant_is_null` (function, line 1256) `_public_ int sd_json_variant_is_null(sd_json_variant *v)`
  - `sd_json_variant_elements` (function, line 1260) `_public_ size_t sd_json_variant_elements(sd_json_variant *v)`
  - `sd_json_variant_by_index` (function, line 1280) `_public_ sd_json_variant *sd_json_variant_by_index(sd_json_variant *v, size_t index)`
  - `sd_json_variant_by_key_full` (function, line 1302) `_public_ sd_json_variant *sd_json_variant_by_key_full(sd_json_variant *v, const char *key, sd_jso...`
  - `sd_json_variant_by_key` (function, line 1379) `_public_ sd_json_variant *sd_json_variant_by_key(sd_json_variant *v, const char *key)`
  - `sd_json_variant_equal` (function, line 1383) `_public_ int sd_json_variant_equal(sd_json_variant *a, sd_json_variant *b)`
  - `sd_json_variant_sensitive` (function, line 1477) `_public_ void sd_json_variant_sensitive(sd_json_variant *v)`
  - `sd_json_variant_is_sensitive` (function, line 1498) `_public_ int sd_json_variant_is_sensitive(sd_json_variant *v)`
  - `sd_json_variant_is_sensitive_recursive` (function, line 1506) `_public_ int sd_json_variant_is_sensitive_recursive(sd_json_variant *v)`
  - `json_variant_propagate_sensitive` (function, line 1533) `static void json_variant_propagate_sensitive(sd_json_variant *from, sd_json_variant *to)`
  - `sd_json_variant_get_source` (function, line 1538) `_public_ int sd_json_variant_get_source(sd_json_variant *v, const char **ret_source, unsigned *re...`
  - `print_source` (function, line 1553) `static int print_source(FILE *f, sd_json_variant *v, sd_json_format_flags_t flags, bool whitespace)`
  - `json_format_string` (function, line 1604) `static void json_format_string(FILE *f, const char *q, sd_json_format_flags_t flags)`
  - `json_format` (function, line 1655) `static int json_format(FILE *f, sd_json_variant *v, sd_json_format_flags_t flags, const char *pre...`
  - `sd_json_variant_format` (function, line 1861) `_public_ int sd_json_variant_format(sd_json_variant *v, sd_json_format_flags_t flags, char **ret)`
  - `sd_json_variant_dump` (function, line 1891) `_public_ int sd_json_variant_dump(sd_json_variant *v, sd_json_format_flags_t flags, FILE *f, cons...`
  - `sd_json_variant_filter` (function, line 1927) `_public_ int sd_json_variant_filter(sd_json_variant **v, char **to_remove)`
  - `sd_json_variant_set_field` (function, line 1980) `_public_ int sd_json_variant_set_field(sd_json_variant **v, const char *field, sd_json_variant *v...`
  - `sd_json_variant_set_fieldb` (function, line 2049) `_public_ int sd_json_variant_set_fieldb(sd_json_variant **v, const char *field, ...)`
  - `sd_json_variant_set_field_string` (function, line 2063) `_public_ int sd_json_variant_set_field_string(sd_json_variant **v, const char *field, const char ...`
  - `sd_json_variant_set_field_id128` (function, line 2074) `_public_ int sd_json_variant_set_field_id128(sd_json_variant **v, const char *field, sd_id128_t v...`
  - `sd_json_variant_set_field_uuid` (function, line 2078) `_public_ int sd_json_variant_set_field_uuid(sd_json_variant **v, const char *field, sd_id128_t va...`
  - `sd_json_variant_set_field_integer` (function, line 2082) `_public_ int sd_json_variant_set_field_integer(sd_json_variant **v, const char *field, int64_t va...`
  - `sd_json_variant_set_field_unsigned` (function, line 2093) `_public_ int sd_json_variant_set_field_unsigned(sd_json_variant **v, const char *field, uint64_t ...`
  - `sd_json_variant_set_field_boolean` (function, line 2104) `_public_ int sd_json_variant_set_field_boolean(sd_json_variant **v, const char *field, int b)`
  - `sd_json_variant_set_field_strv` (function, line 2115) `_public_ int sd_json_variant_set_field_strv(sd_json_variant **v, const char *field, char **l)`
  - `sd_json_variant_merge_object` (function, line 2126) `_public_ int sd_json_variant_merge_object(sd_json_variant **v, sd_json_variant *m)`
  - `sd_json_variant_merge_objectb` (function, line 2189) `_public_ int sd_json_variant_merge_objectb(sd_json_variant **v, ...)`
  - `sd_json_variant_append_array` (function, line 2203) `_public_ int sd_json_variant_append_array(sd_json_variant **v, sd_json_variant *element)`
  - `sd_json_variant_append_arrayb` (function, line 2268) `_public_ int sd_json_variant_append_arrayb(sd_json_variant **v, ...)`
  - `sd_json_variant_find` (function, line 2282) `_public_ sd_json_variant *sd_json_variant_find(sd_json_variant *haystack, sd_json_variant *needle)`
  - `sd_json_variant_append_array_nodup` (function, line 2294) `_public_ int sd_json_variant_append_array_nodup(sd_json_variant **v, sd_json_variant *element)`
  - `sd_json_variant_strv` (function, line 2303) `_public_ int sd_json_variant_strv(sd_json_variant *v, char ***ret)`
  - `json_variant_copy` (function, line 2362) `static int json_variant_copy(sd_json_variant **nv, sd_json_variant *v)`
  - `json_single_ref` (function, line 2447) `static bool json_single_ref(sd_json_variant *v)`
  - `json_variant_set_source` (function, line 2461) `static int json_variant_set_source(sd_json_variant **v, JsonSource *source, unsigned line, unsign...`
  - `inc_lines_columns` (function, line 2517) `static void inc_lines_columns(unsigned *line, unsigned *column, const char *s, size_t n)`
  - `unhex_ucs2` (function, line 2549) `static int unhex_ucs2(const char *c, uint16_t *ret)`
  - `json_parse_string` (function, line 2585) `static int json_parse_string(const char **p, char **ret)`
  - `json_parse_number` (function, line 2709) `static int json_parse_number(const char **p, JsonValue *ret)`
  - `json_tokenize` (function, line 2814) `int json_tokenize(
                const char **p,
                char **ret_string,
           ...`
  - `json_stack_release` (function, line 3019) `static void json_stack_release(JsonStack *s)`
  - `json_parse_internal` (function, line 3025) `static int json_parse_internal(
                const char **input,
                JsonSource *s...`
  - `sd_json_parse_with_source` (function, line 3420) `_public_ int sd_json_parse_with_source(
                const char *string,
                const...`
  - `sd_json_parse_with_source_continue` (function, line 3442) `_public_ int sd_json_parse_with_source_continue(
                const char **p,
                ...`
  - `sd_json_parse` (function, line 3461) `_public_ int sd_json_parse(
                const char *string,
                sd_json_parse_fla...`
  - `sd_json_parse_continue` (function, line 3471) `_public_ int sd_json_parse_continue(
                const char **p,
                sd_json_pars...`
  - `sd_json_parse_file_at` (function, line 3481) `_public_ int sd_json_parse_file_at(
                FILE *f,
                int dir_fd,
        ...`
  - `sd_json_parse_file` (function, line 3503) `_public_ int sd_json_parse_file(
                FILE *f,
                const char *path,
     ...`
  - `json_underscorify` (function, line 3514) `char *json_underscorify(char *p)`
  - `json_dashify` (function, line 3526) `char *json_dashify(char *p)`
  - `sd_json_buildv` (function, line 3538) `_public_ int sd_json_buildv(sd_json_variant **ret, va_list ap)`
  - `sd_json_build` (function, line 5055) `_public_ int sd_json_build(sd_json_variant **ret, ...)`
  - `json_log_internal` (function, line 5066) `int json_log_internal(
                sd_json_variant *variant,
                int level,
     ...`
  - `dispatch_userdata` (function, line 5130) `static void* dispatch_userdata(const sd_json_dispatch_field *p, void *userdata)`
  - `sd_json_dispatch_full` (function, line 5143) `_public_ int sd_json_dispatch_full(
                sd_json_variant *v,
                const sd_...`
  - `sd_json_dispatch` (function, line 5309) `_public_ int sd_json_dispatch(
                sd_json_variant *v,
                const sd_json_...`
  - `sd_json_dispatch_stdbool` (function, line 5318) `_public_ int sd_json_dispatch_stdbool(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_intbool` (function, line 5336) `_public_ int sd_json_dispatch_intbool(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_tristate` (function, line 5354) `_public_ int sd_json_dispatch_tristate(const char *name, sd_json_variant *variant, sd_json_dispat...`
  - `sd_json_dispatch_int64` (function, line 5372) `_public_ int sd_json_dispatch_int64(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_uint64` (function, line 5395) `_public_ int sd_json_dispatch_uint64(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_uint32` (function, line 5421) `_public_ int sd_json_dispatch_uint32(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_int32` (function, line 5448) `_public_ int sd_json_dispatch_int32(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_int16` (function, line 5475) `_public_ int sd_json_dispatch_int16(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_uint16` (function, line 5499) `_public_ int sd_json_dispatch_uint16(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_int8` (function, line 5523) `_public_ int sd_json_dispatch_int8(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `sd_json_dispatch_uint8` (function, line 5547) `_public_ int sd_json_dispatch_uint8(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_double` (function, line 5571) `_public_ int sd_json_dispatch_double(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_string` (function, line 5593) `_public_ int sd_json_dispatch_string(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_const_string` (function, line 5617) `_public_ int sd_json_dispatch_const_string(const char *name, sd_json_variant *variant, sd_json_di...`
  - `sd_json_dispatch_strv` (function, line 5638) `_public_ int sd_json_dispatch_strv(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 5668) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `sd_json_dispatch_variant` (function, line 5684) `_public_ int sd_json_dispatch_variant(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_variant_noref` (function, line 5695) `_public_ int sd_json_dispatch_variant_noref(const char *name, sd_json_variant *variant, sd_json_d...`
  - `sd_json_dispatch_uid_gid` (function, line 5706) `_public_ int sd_json_dispatch_uid_gid(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `sd_json_dispatch_id128` (function, line 5736) `_public_ int sd_json_dispatch_id128(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `sd_json_dispatch_signal` (function, line 5758) `_public_ int sd_json_dispatch_signal(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `sd_json_dispatch_unsupported` (function, line 5787) `_public_ int sd_json_dispatch_unsupported(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `json_cmp_strings` (function, line 5791) `static int json_cmp_strings(const void *x, const void *y)`
  - `sd_json_variant_sort` (function, line 5800) `_public_ int sd_json_variant_sort(sd_json_variant **v)`
  - `sd_json_variant_normalize` (function, line 5840) `_public_ int sd_json_variant_normalize(sd_json_variant **v)`
  - `sd_json_variant_is_normalized` (function, line 5901) `_public_ int sd_json_variant_is_normalized(sd_json_variant *v)`
  - `sd_json_variant_is_sorted` (function, line 5920) `_public_ int sd_json_variant_is_sorted(sd_json_variant *v)`
  - `sd_json_variant_unbase64` (function, line 5933) `_public_ int sd_json_variant_unbase64(sd_json_variant *v, void **ret, size_t *ret_size)`
  - `sd_json_variant_unhex` (function, line 5940) `_public_ int sd_json_variant_unhex(sd_json_variant *v, void **ret, size_t *ret_size)`
  - `DEPTH_MAX` (macro, line 48) `#define DEPTH_MAX`
  - `INLINE_STRING_MAX` (macro, line 131) `#define INLINE_STRING_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/ether-addr-util.h`, `src/basic/fileio.h`, `src/basic/hexdecoct.h`, `src/basic/in-addr-util.h`, `src/basic/log.h`, `src/basic/math-util.h`, `src/basic/memory-util.h`, `src/basic/memstream-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/ratelimit.h`, `src/basic/signal-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-json/json-internal.h`, `src/libsystemd/sd-json/json-util.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`
