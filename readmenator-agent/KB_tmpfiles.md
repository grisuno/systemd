# Subsystem: tmpfiles

## src/tmpfiles/offline-passwd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_passwd_file` (function, line 16) `static int open_passwd_file(const char *root, const char *fname, FILE **ret_file)`
  - `populate_uid_cache` (function, line 42) `static int populate_uid_cache(const char *root, Hashmap **ret)`
  - `FOREACH_STRING` (function, line 53) `FOREACH_STRING(fname, "/etc/passwd", "/usr/lib/passwd")`
  - `populate_gid_cache` (function, line 83) `static int populate_gid_cache(const char *root, Hashmap **ret)`
  - `FOREACH_STRING` (function, line 91) `FOREACH_STRING(fname, "/etc/group", "/usr/lib/group")`
  - `name_to_uid_offline` (function, line 121) `int name_to_uid_offline(
                const char *root,
                const char *user,
    ...`
  - `name_to_gid_offline` (function, line 148) `int name_to_gid_offline(
                const char *root,
                const char *group,
   ...`

## src/tmpfiles/offline-passwd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/tmpfiles/test-offline-passwd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_resolve_one` (function, line 11) `static void test_resolve_one(const char *name)`
  - `parse_argv` (function, line 41) `static int parse_argv(int argc, char *argv[])`
  - `main` (function, line 68) `int main(int argc, char **argv)`

## src/tmpfiles/tmpfiles.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Item` (struct, line 128)
  - `ItemArray` (struct, line 176)
  - `Context` (struct, line 217)
  - `table_entry` (struct, line 267)
  - `context_done` (function, line 238) `static void context_done(Context *c)`
  - `ERRNO_IS_NEG_NOINFO` (function, line 252) `static bool ERRNO_IS_NEG_NOINFO(intmax_t r)`
  - `specifier_directory` (function, line 259) `static int specifier_directory(
                char specifier,
                const void *data,...`
  - `log_unresolvable_specifier` (function, line 314) `static int log_unresolvable_specifier(const char *filename, unsigned line)`
  - `log_full` (function, line 346) `log_full(arg_dry_run ? LOG_INFO : LOG_DEBUG,    \
                 fmt,                          ...`
  - `needs_purge` (function, line 382) `static bool needs_purge(ItemType t)`
  - `needs_glob` (function, line 400) `static bool needs_glob(ItemType t)`
  - `takes_ownership` (function, line 419) `static bool takes_ownership(ItemType t)`
  - `supports_ignore_if_target_missing` (function, line 441) `static bool supports_ignore_if_target_missing(ItemType t)`
  - `find_glob` (function, line 445) `static struct Item* find_glob(OrderedHashmap *h, const char *match)`
  - `load_unix_sockets` (function, line 455) `static int load_unix_sockets(Context *c)`
  - `unix_socket_alive` (function, line 511) `static bool unix_socket_alive(Context *c, const char *fn)`
  - `item_binary_argument` (function, line 523) `static const void* item_binary_argument(const Item *i)`
  - `item_binary_argument_size` (function, line 527) `static size_t item_binary_argument_size(const Item *i)`
  - `xopendirat_nomod` (function, line 532) `static DIR* xopendirat_nomod(int dirfd, const char *path)`
  - `opendir_nomod` (function, line 551) `static DIR* opendir_nomod(const char *path)`
  - `opendir_and_stat` (function, line 555) `static int opendir_and_stat(
                const char *path,
                DIR **ret,
       ...`
  - `needs_cleanup` (function, line 606) `static bool needs_cleanup(
                nsec_t atime,
                nsec_t btime,
          ...`
  - `dir_cleanup` (function, line 660) `static int dir_cleanup(
                Context *c,
                Item *i,
                cons...`
  - `FOREACH_DIRENT_ALL` (function, line 683) `FOREACH_DIRENT_ALL(de, d, break)`
  - `hardlinks_protected` (function, line 884) `static bool hardlinks_protected(void)`
  - `hardlink_vulnerable` (function, line 909) `static bool hardlink_vulnerable(const struct stat *st)`
  - `process_mask_perms` (function, line 915) `static mode_t process_mask_perms(mode_t mode, mode_t current)`
  - `fd_set_perms` (function, line 929) `static int fd_set_perms(
                Context *c,
                Item *i,
                int...`
  - `path_open_parent_safe` (function, line 1037) `static int path_open_parent_safe(const char *path, bool allow_failure)`
  - `path_open_safe` (function, line 1069) `static int path_open_safe(const char *path)`
  - `path_set_perms` (function, line 1092) `static int path_set_perms(
                Context *c,
                Item *i,
                c...`
  - `parse_xattrs_from_arg` (function, line 1113) `static int parse_xattrs_from_arg(Item *i)`
  - `fd_set_xattrs` (function, line 1149) `static int fd_set_xattrs(
                Context *c,
                Item *i,
                in...`
  - `STRV_FOREACH_PAIR` (function, line 1164) `STRV_FOREACH_PAIR(name, value, i->xattrs)`
  - `path_set_xattrs` (function, line 1178) `static int path_set_xattrs(
                Context *c,
                Item *i,
                ...`
  - `parse_acls_from_arg` (function, line 1199) `static int parse_acls_from_arg(Item *item)`
  - `parse_acl_cond_exec` (function, line 1222) `static int parse_acl_cond_exec(
                const char *path,
                const struct st...`
  - `path_set_acl` (function, line 1344) `static int path_set_acl(
                Context *c,
                const char *path,
          ...`
  - `fd_set_acls` (function, line 1406) `static int fd_set_acls(
                Context *c,
                Item *item,
                i...`
  - `path_set_acls` (function, line 1469) `static int path_set_acls(
                Context *c,
                Item *item,
               ...`
  - `parse_attribute_from_arg` (function, line 1494) `static int parse_attribute_from_arg(Item *item)`
  - `fd_set_attribute` (function, line 1576) `static int fd_set_attribute(
                Context *c,
                Item *item,
            ...`
  - `path_set_attribute` (function, line 1642) `static int path_set_attribute(
                Context *c,
                Item *item,
          ...`
  - `write_argument_data` (function, line 1665) `static int write_argument_data(Item *i, int fd, const char *path)`
  - `write_one_file` (function, line 1688) `static int write_one_file(Context *c, Item *i, const char *path, CreationMode creation)`
  - `create_file` (function, line 1734) `static int create_file(
                Context *c,
                Item *i,
                cons...`
  - `WITH_UMASK` (function, line 1772) `WITH_UMASK(0000)`
  - `truncate_file` (function, line 1812) `static int truncate_file(
                Context *c,
                Item *i,
                co...`
  - `WITH_UMASK` (function, line 1855) `WITH_UMASK(0000)`
  - `copy_files` (function, line 1911) `static int copy_files(Context *c, Item *i)`
  - `create_directory_or_subvolume` (function, line 1960) `static int create_directory_or_subvolume(
                const char *path,
                mode_...`
  - `create_directory` (function, line 2054) `static int create_directory(
                Context *c,
                Item *i,
               ...`
  - `create_subvolume` (function, line 2081) `static int create_subvolume(
                Context *c,
                Item *i,
               ...`
  - `empty_directory` (function, line 2130) `static int empty_directory(
                Context *c,
                Item *i,
                ...`
  - `create_device` (function, line 2166) `static int create_device(
                Context *c,
                Item *i,
                mo...`
  - `WITH_UMASK` (function, line 2200) `WITH_UMASK(0000)`
  - `WITH_UMASK` (function, line 2231) `WITH_UMASK(0000)`
  - `create_fifo` (function, line 2283) `static int create_fifo(Context *c, Item *i)`
  - `WITH_UMASK` (function, line 2310) `WITH_UMASK(0000)`
  - `WITH_UMASK` (function, line 2335) `WITH_UMASK(0000)`
  - `create_symlink` (function, line 2376) `static int create_symlink(Context *c, Item *i)`
  - `item_do` (function, line 2484) `static int item_do(
                Context *c,
                Item *i,
                int fd,
...`
  - `glob_item` (function, line 2550) `static int glob_item(Context *c, Item *i, action_t action)`
  - `glob_item_recursively` (function, line 2572) `static int glob_item_recursively(
                Context *c,
                Item *i,
          ...`
  - `STRV_FOREACH` (function, line 2592) `STRV_FOREACH(fn, paths)`
  - `rm_if_wrong_type_safe` (function, line 2610) `static int rm_if_wrong_type_safe(
                mode_t mode,
                int parent_fd,
   ...`
  - `mkdir_parents_rm_if_wrong_type` (function, line 2696) `static int mkdir_parents_rm_if_wrong_type(mode_t child_mode, const char *path)`
  - `mkdir_parents_item` (function, line 2778) `static int mkdir_parents_item(Item *i, mode_t child_mode)`
  - `create_item` (function, line 2793) `static int create_item(Context *c, Item *i)`
  - `remove_recursive` (function, line 2963) `static int remove_recursive(
                Context *c,
                Item *i,
               ...`
  - `purge_item_instance` (function, line 3016) `static int purge_item_instance(Context *c, Item *i, const char *instance, CreationMode creation)`
  - `purge_item` (function, line 3020) `static int purge_item(Context *c, Item *i)`
  - `remove_item_instance` (function, line 3037) `static int remove_item_instance(
                Context *c,
                Item *i,
           ...`
  - `remove_item` (function, line 3065) `static int remove_item(Context *c, Item *i)`
  - `age_by_to_string` (function, line 3085) `static char *age_by_to_string(AgeBy ab, bool is_dir)`
  - `clean_item_instance` (function, line 3102) `static int clean_item_instance(
                Context *c,
                Item *i,
            ...`
  - `clean_item` (function, line 3156) `static int clean_item(Context *c, Item *i)`
  - `process_item` (function, line 3183) `static int process_item(
                Context *c,
                Item *i,
                Ope...`
  - `process_item_array` (function, line 3234) `static int process_item_array(
                Context *c,
                ItemArray *array,
    ...`
  - `item_free_contents` (function, line 3262) `static void item_free_contents(Item *i)`
  - `item_array_free` (function, line 3281) `static ItemArray* item_array_free(ItemArray *a)`
  - `item_compare` (function, line 3293) `static int item_compare(const Item *a, const Item *b)`
  - `item_compatible` (function, line 3305) `static bool item_compatible(const Item *a, const Item *b)`
  - `should_include_path` (function, line 3342) `static bool should_include_path(const char *path)`
  - `STRV_FOREACH` (function, line 3344) `STRV_FOREACH(prefix, arg_exclude_prefixes)
                if (path_startswith(path, *prefix))`
  - `STRV_FOREACH` (function, line 3350) `STRV_FOREACH(prefix, arg_include_prefixes)
                if (path_startswith(path, *prefix))`
  - `specifier_expansion_from_arg` (function, line 3364) `static int specifier_expansion_from_arg(const Specifier *specifier_table, Item *i)`
  - `STRV_FOREACH` (function, line 3392) `case SET_XATTR:
        case RECURSIVE_SET_XATTR:
                STRV_FOREACH(xattr, i->xattrs)`
  - `patch_var_run` (function, line 3409) `static int patch_var_run(const char *fname, unsigned line, char **path)`
  - `find_uid` (function, line 3449) `static int find_uid(const char *user, uid_t *ret_uid, Hashmap **cache)`
  - `find_gid` (function, line 3474) `static int find_gid(const char *group, gid_t *ret_gid, Hashmap **cache)`
  - `parse_age_by_from_arg` (function, line 3499) `static int parse_age_by_from_arg(const char *age_by_str, Item *item)`
  - `is_duplicated_item` (function, line 3551) `static bool is_duplicated_item(ItemArray *existing, const Item *i)`
  - `FOREACH_ARRAY` (function, line 3555) `FOREACH_ARRAY(e, existing->items, existing->n_items)`
  - `parse_line` (function, line 3568) `static int parse_line(
                const char *fname,
                unsigned line,
        ...`
  - `cat_config` (function, line 4095) `static int cat_config(char **config_dirs, char **args)`
  - `exclude_default_prefixes` (function, line 4108) `static int exclude_default_prefixes(void)`
  - `help` (function, line 4129) `static int help(void)`
  - `parse_argv` (function, line 4173) `static int parse_argv(int argc, char *argv[])`
  - `read_config_file` (function, line 4369) `static int read_config_file(
                Context *c,
                char **config_dirs,
    ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4389) `ORDERED_HASHMAP_FOREACH(ia, c->globs)
                FOREACH_ARRAY(i, ia->items, ia->n_items)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4396) `ORDERED_HASHMAP_FOREACH(ja, c->items)
                                FOREACH_ARRAY(j, ja->items,...`
  - `parse_arguments` (function, line 4425) `static int parse_arguments(
                Context *c,
                char **config_dirs,
     ...`
  - `STRV_FOREACH` (function, line 4436) `STRV_FOREACH(arg, args)`
  - `read_config_files` (function, line 4458) `static int read_config_files(
                Context *c,
                char **config_dirs,
   ...`
  - `STRV_FOREACH` (function, line 4474) `STRV_FOREACH(f, files)
                if (p && path_equal(*f, p))`
  - `read_credential_lines` (function, line 4489) `static int read_credential_lines(Context *c, bool *invalid_config)`
  - `link_parent` (function, line 4510) `static int link_parent(Context *c, ItemArray *a)`
  - `PATH_FOREACH_PREFIX` (function, line 4529) `PATH_FOREACH_PREFIX(prefix, path)`
  - `run` (function, line 4550) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 4605) `STRV_FOREACH(i, config_dirs)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4677) `ORDERED_HASHMAP_FOREACH(a, c.items)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4682) `ORDERED_HASHMAP_FOREACH(a, c.globs)`
  - `MAX_DEPTH` (macro, line 214)
  - `log_action` (macro, line 344)
