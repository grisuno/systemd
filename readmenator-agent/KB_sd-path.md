# Subsystem: sd-path

## src/libsystemd/sd-path/path-lookup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LookupDirType` (enum, line 204)
  - `user_search_dirs` (function, line 14) `int user_search_dirs(const char *suffix, char ***ret_config_dirs, char ***ret_data_dirs)`
  - `config_directory_generic` (function, line 35) `int config_directory_generic(RuntimeScope scope, const char *suffix, char **ret)`
  - `runtime_directory_generic` (function, line 58) `int runtime_directory_generic(RuntimeScope scope, const char *suffix, char **ret)`
  - `runtime_directory` (function, line 81) `int runtime_directory(RuntimeScope scope, const char *fallback_suffix, char **ret)`
  - `path_is_user_data_dir` (function, line 118) `bool path_is_user_data_dir(const char *path)`
  - `path_is_user_config_dir` (function, line 124) `bool path_is_user_config_dir(const char *path)`
  - `acquire_generator_dirs` (function, line 130) `static int acquire_generator_dirs(
                RuntimeScope scope,
                const char...`
  - `acquire_transient_dir` (function, line 180) `static int acquire_transient_dir(RuntimeScope scope, const char *tempdir, char **ret)`
  - `acquire_lookup_dirs` (function, line 211) `static int acquire_lookup_dirs(
                LookupDirType type,
                RuntimeScope ...`
  - `patch_root_prefix` (function, line 290) `static int patch_root_prefix(char **p, const char *root_dir)`
  - `patch_root_prefix_strv` (function, line 309) `static int patch_root_prefix_strv(char **l, const char *root_dir)`
  - `STRV_FOREACH` (function, line 315) `STRV_FOREACH(i, l)`
  - `get_paths_from_environ` (function, line 324) `static int get_paths_from_environ(const char *var, char ***ret)`
  - `user_unit_search_dirs` (function, line 349) `static char** user_unit_search_dirs(
                const char *persistent_config,
             ...`
  - `lookup_paths_init` (function, line 418) `int lookup_paths_init(
                LookupPaths *lp,
                RuntimeScope scope,
     ...`
  - `lookup_paths_init_or_warn` (function, line 643) `int lookup_paths_init_or_warn(LookupPaths *lp, RuntimeScope scope, LookupPathsFlags flags, const ...`
  - `lookup_paths_done` (function, line 653) `void lookup_paths_done(LookupPaths *lp)`
  - `lookup_paths_log` (function, line 677) `void lookup_paths_log(LookupPaths *lp)`
  - `generator_binary_paths_internal` (function, line 723) `char** generator_binary_paths_internal(RuntimeScope scope, bool env_generator)`
  - `assert` (function, line 18) `assert(ret_config_dirs);`
  - `xdg_user_config_dir` (function, line 43) `case RUNTIME_SCOPE_USER: return xdg_user_config_dir(suffix, ret);`
  - `xdg_user_runtime_dir` (function, line 66) `case RUNTIME_SCOPE_USER: return xdg_user_runtime_dir(suffix, ret);`
  - `path_strv_contains` (function, line 121) `return path_strv_contains((char* const*) user_data_unit_paths, path);`
  - `assert_not_reached` (function, line 285) `default: assert_not_reached();`
  - `free_and_replace` (function, line 305) `free_and_replace(*p, c);`
  - `STRV_IFNOTNULL` (function, line 378) `STRV_IFNOTNULL(runtime_control), STRV_IFNOTNULL(transient), STRV_IFNOTNULL(generator_early), persistent_config, persistent_attached);`
  - `TAKE_PTR` (function, line 415) `return TAKE_PTR(paths);`
  - `ASSERT_PTR` (function, line 516) `ASSERT_PTR(runtime_control), ASSERT_PTR(transient), STRV_IFNOTNULL(generator_early), persistent_config, SYSTEM_CONFIG_UNIT_DIR, "/etc/systemd/system", ASSERT_PTR(persistent_attached), ASSERT_PTR(runti`
  - `log_debug` (function, line 682) `log_debug("Ignoring unit files.");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fs-util.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/tmpfile-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-path/path-lookup.h`

## src/libsystemd/sd-path/path-lookup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LookupPaths` (struct, line 15)
  - `LookupPathsFlags` (enum, line 9)
  - `xdg_user_runtime_dir` (function, line 68) `static inline int xdg_user_runtime_dir(const char *suffix, char **ret)`
  - `xdg_user_config_dir` (function, line 71) `static inline int xdg_user_config_dir(const char *suffix, char **ret)`
  - `xdg_user_data_dir` (function, line 74) `static inline int xdg_user_data_dir(const char *suffix, char **ret)`
  - `generator_binary_paths` (function, line 82) `static inline char** generator_binary_paths(RuntimeScope runtime_scope)`
  - `env_generator_binary_paths` (function, line 85) `static inline char** env_generator_binary_paths(RuntimeScope runtime_scope)`
  - `credential_store_path` (function, line 88) `static inline int credential_store_path(RuntimeScope runtime_scope, char ***ret)`
  - `credential_store_path_encrypted` (function, line 96) `static inline int credential_store_path_encrypted(RuntimeScope runtime_scope, char ***ret)`
  - `lookup_paths_init` (function, line 53) `int lookup_paths_init(LookupPaths *lp, RuntimeScope scope, LookupPathsFlags flags, const char *root_dir);`
  - `lookup_paths_init_or_warn` (function, line 55) `int lookup_paths_init_or_warn(LookupPaths *lp, RuntimeScope scope, LookupPathsFlags flags, const char *root_dir);`
  - `lookup_paths_log` (function, line 56) `void lookup_paths_log(LookupPaths *p);`
  - `lookup_paths_done` (function, line 58) `void lookup_paths_done(LookupPaths *p);`
  - `config_directory_generic` (function, line 59) `int config_directory_generic(RuntimeScope scope, const char *suffix, char **ret);`
  - `runtime_directory_generic` (function, line 61) `int runtime_directory_generic(RuntimeScope scope, const char *suffix, char **ret);`
  - `runtime_directory` (function, line 62) `int runtime_directory(RuntimeScope scope, const char *fallback_suffix, char **ret);`
  - `user_search_dirs` (function, line 66) `int user_search_dirs(const char *suffix, char ***ret_config_dirs, char ***ret_data_dirs);`
  - `sd_path_lookup` (function, line 69) `return sd_path_lookup(SD_PATH_USER_RUNTIME, suffix, ret);`
  - `path_is_user_data_dir` (function, line 77) `bool path_is_user_data_dir(const char *path);`
  - `path_is_user_config_dir` (function, line 79) `bool path_is_user_config_dir(const char *path);`
  - `generator_binary_paths_internal` (function, line 80) `char** generator_binary_paths_internal(RuntimeScope scope, bool env_generator);`
  - `sd_path_lookup_strv` (function, line 90) `return sd_path_lookup_strv( runtime_scope == RUNTIME_SCOPE_SYSTEM ? SD_PATH_SYSTEM_SEARCH_CREDENTIAL_STORE : SD_PATH_USER_SEARCH_CREDENTIAL_STORE, /* suffix= */ NULL, ret);`
- Depends on: `src/basic/runtime-scope.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-path.h`
- Imported by: `src/analyze/analyze-unit-files.c`, `src/analyze/analyze-unit-paths.c`, `src/core/exec-credential.c`, `src/core/generator-setup.c`, `src/core/manager.c`, `src/core/manager.h`, `src/import/importd.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-path/path-lookup.c`, `src/libsystemd/sd-path/sd-path.c`, `src/machine/machined-varlink.c`, `src/machine/machined.c`, `src/portable/portable.c`, `src/portable/portabled.c`, `src/report/report.c`, `src/shared/ask-password-api.c`, `src/shared/discover-image.c`, `src/shared/install.c`, `src/shared/portable-util.c`, `src/shared/unit-file.c`, `src/ssh-generator/ssh-generator.c`, `src/ssh-generator/ssh-proxy.c`, `src/systemctl/systemctl-edit.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-util.c`, `src/test/test-path-lookup.c`, `src/test/test-unit-file.c`, `src/tmpfiles/tmpfiles.c`, `src/varlinkctl/varlinkctl.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-util.c`, `src/vmspawn/vmspawn.c`, `src/xdg-autostart-generator/xdg-autostart-generator.c`

## src/libsystemd/sd-path/sd-path.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `from_environment` (function, line 19) `static int from_environment(const char *envname, const char *fallback, const char **ret)`
  - `from_home_dir` (function, line 40) `static int from_home_dir(
                const char *envname,
                const char *suffix...`
  - `from_xdg_user_dir` (function, line 75) `static int from_xdg_user_dir(const char *field, char **buffer, const char **ret)`
  - `get_path` (function, line 158) `static int get_path(uint64_t type, char **buffer, const char **ret)`
  - `get_path_alloc` (function, line 392) `static int get_path_alloc(uint64_t type, const char *suffix, char **ret)`
  - `sd_path_lookup` (function, line 421) `_public_ int sd_path_lookup(uint64_t type, const char *suffix, char **ret)`
  - `search_from_environment` (function, line 445) `static int search_from_environment(
                char ***ret,
                const char *env_...`
  - `get_search` (function, line 519) `static int get_search(uint64_t type, char ***ret)`
  - `FOREACH_STRING` (function, line 648) `FOREACH_STRING(d, CONF_PATHS(""))`
  - `FOREACH_ELEMENT` (function, line 674) `FOREACH_ELEMENT(d, dirs)`
  - `sd_path_lookup_strv` (function, line 693) `_public_ int sd_path_lookup_strv(uint64_t type, const char *suffix, char ***ret)`
  - `assert` (function, line 21) `assert(ret);`
  - `tmp_dir` (function, line 166) `case SD_PATH_TEMPORARY: return tmp_dir(ret);`
  - `var_tmp_dir` (function, line 169) `case SD_PATH_TEMPORARY_LARGE: return var_tmp_dir(ret);`
  - `path_simplify_full` (function, line 408) `path_simplify_full(suffixed, PATH_SIMPLIFY_KEEP_TRAILING_SLASH);`
  - `free_and_replace` (function, line 410) `free_and_replace(buffer, suffixed);`
  - `assert_return` (function, line 424) `assert_return(ret, -EINVAL);`
  - `va_start` (function, line 477) `va_start(ap, first);`
  - `va_end` (function, line 480) `va_end(ap);`
  - `strv_from_nulstr` (function, line 526) `case SD_PATH_SYSTEM_SEARCH_CONFIGURATION: return strv_from_nulstr(ret, CONF_PATHS_NULSTR(""));`
  - `ARRAY_SBIN_BIN` (macro, line 515) `#  define ARRAY_SBIN_BIN(x)`
  - `ARRAY_SBIN_BIN` (macro, line 517) `#  define ARRAY_SBIN_BIN(x)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/architecture.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/fs-util.h`, `src/basic/nulstr-util.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-network/network-util.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/systemd/sd-path.h`
