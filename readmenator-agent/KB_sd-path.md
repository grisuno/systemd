# Subsystem: sd-path

## src/libsystemd/sd-path/path-lookup.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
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

## src/libsystemd/sd-path/path-lookup.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LookupPaths` (struct, line 15)
  - `xdg_user_runtime_dir` (function, line 68) `static inline int xdg_user_runtime_dir(const char *suffix, char **ret)`
  - `xdg_user_config_dir` (function, line 71) `static inline int xdg_user_config_dir(const char *suffix, char **ret)`
  - `xdg_user_data_dir` (function, line 74) `static inline int xdg_user_data_dir(const char *suffix, char **ret)`
  - `generator_binary_paths` (function, line 82) `static inline char** generator_binary_paths(RuntimeScope runtime_scope)`
  - `env_generator_binary_paths` (function, line 85) `static inline char** env_generator_binary_paths(RuntimeScope runtime_scope)`
  - `credential_store_path` (function, line 88) `static inline int credential_store_path(RuntimeScope runtime_scope, char ***ret)`
  - `credential_store_path_encrypted` (function, line 96) `static inline int credential_store_path_encrypted(RuntimeScope runtime_scope, char ***ret)`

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
  - `ARRAY_SBIN_BIN` (macro, line 515)
  - `ARRAY_SBIN_BIN` (macro, line 517)
