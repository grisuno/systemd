# Subsystem: tmpfiles

## src/tmpfiles/offline-passwd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_passwd_file` (function, line 17) `static int open_passwd_file(const char *root, const char *fname, FILE **ret_file)`
  - `populate_uid_cache` (function, line 43) `static int populate_uid_cache(const char *root, Hashmap **ret)`
  - `FOREACH_STRING` (function, line 54) `FOREACH_STRING(fname, "/etc/passwd", "/usr/lib/passwd")`
  - `populate_gid_cache` (function, line 84) `static int populate_gid_cache(const char *root, Hashmap **ret)`
  - `FOREACH_STRING` (function, line 92) `FOREACH_STRING(fname, "/etc/group", "/usr/lib/group")`
  - `name_to_uid_offline` (function, line 122) `int name_to_uid_offline(
                const char *root,
                const char *user,
    ...`
  - `name_to_gid_offline` (function, line 149) `int name_to_gid_offline(
                const char *root,
                const char *group,
   ...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/tmpfiles/offline-passwd.h`

## src/tmpfiles/offline-passwd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `name_to_uid_offline` (function, line 6) `int name_to_uid_offline(const char *root, const char *user, uid_t *ret_uid, Hashmap **cache);`
  - `name_to_gid_offline` (function, line 7) `int name_to_gid_offline(const char *root, const char *group, gid_t *ret_gid, Hashmap **cache);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/test-offline-passwd.c`, `src/tmpfiles/tmpfiles.c`

## src/tmpfiles/test-offline-passwd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_resolve_one` (function, line 12) `static void test_resolve_one(const char *name)`
  - `parse_argv` (function, line 42) `static int parse_argv(int argc, char *argv[])`
  - `main` (function, line 69) `int main(int argc, char **argv)`
- Depends on: `src/basic/format-util.h`, `src/basic/hashmap.h`, `src/include/musl/getopt.h`, `src/shared/tests.h`, `src/tmpfiles/offline-passwd.h`

## src/tmpfiles/tmpfiles.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Item` (struct, line 128)
  - `ItemArray` (struct, line 176)
  - `Context` (struct, line 217)
  - `table_entry` (struct, line 267)
  - `OperationMask` (enum, line 77)
  - `ItemType` (enum, line 84)
  - `AgeBy` (enum, line 117)
  - `DirectoryType` (enum, line 184)
  - `type` (type_alias, line 127) `typedef struct Item { ItemType type;`
  - `context_done` (function, line 239) `static void context_done(Context *c)`
  - `ERRNO_IS_NEG_NOINFO` (function, line 252) `static bool ERRNO_IS_NEG_NOINFO(intmax_t r)`
  - `specifier_directory` (function, line 260) `static int specifier_directory(
                char specifier,
                const void *data,...`
  - `log_unresolvable_specifier` (function, line 315) `static int log_unresolvable_specifier(const char *filename, unsigned line)`
  - `log_full` (function, line 346) `log_full(arg_dry_run ? LOG_INFO : LOG_DEBUG,    \
                 fmt,                          ...`
  - `needs_purge` (function, line 383) `static bool needs_purge(ItemType t)`
  - `needs_glob` (function, line 401) `static bool needs_glob(ItemType t)`
  - `takes_ownership` (function, line 420) `static bool takes_ownership(ItemType t)`
  - `supports_ignore_if_target_missing` (function, line 442) `static bool supports_ignore_if_target_missing(ItemType t)`
  - `find_glob` (function, line 446) `static struct Item* find_glob(OrderedHashmap *h, const char *match)`
  - `load_unix_sockets` (function, line 456) `static int load_unix_sockets(Context *c)`
  - `unix_socket_alive` (function, line 512) `static bool unix_socket_alive(Context *c, const char *fn)`
  - `item_binary_argument` (function, line 523) `static const void* item_binary_argument(const Item *i)`
  - `item_binary_argument_size` (function, line 528) `static size_t item_binary_argument_size(const Item *i)`
  - `xopendirat_nomod` (function, line 533) `static DIR* xopendirat_nomod(int dirfd, const char *path)`
  - `opendir_nomod` (function, line 552) `static DIR* opendir_nomod(const char *path)`
  - `opendir_and_stat` (function, line 556) `static int opendir_and_stat(
                const char *path,
                DIR **ret,
       ...`
  - `needs_cleanup` (function, line 607) `static bool needs_cleanup(
                nsec_t atime,
                nsec_t btime,
          ...`
  - `dir_cleanup` (function, line 661) `static int dir_cleanup(
                Context *c,
                Item *i,
                cons...`
  - `FOREACH_DIRENT_ALL` (function, line 684) `FOREACH_DIRENT_ALL(de, d, break)`
  - `hardlinks_protected` (function, line 885) `static bool hardlinks_protected(void)`
  - `hardlink_vulnerable` (function, line 910) `static bool hardlink_vulnerable(const struct stat *st)`
  - `process_mask_perms` (function, line 916) `static mode_t process_mask_perms(mode_t mode, mode_t current)`
  - `fd_set_perms` (function, line 930) `static int fd_set_perms(
                Context *c,
                Item *i,
                int...`
  - `path_open_parent_safe` (function, line 1038) `static int path_open_parent_safe(const char *path, bool allow_failure)`
  - `path_open_safe` (function, line 1070) `static int path_open_safe(const char *path)`
  - `path_set_perms` (function, line 1093) `static int path_set_perms(
                Context *c,
                Item *i,
                c...`
  - `parse_xattrs_from_arg` (function, line 1114) `static int parse_xattrs_from_arg(Item *i)`
  - `fd_set_xattrs` (function, line 1150) `static int fd_set_xattrs(
                Context *c,
                Item *i,
                in...`
  - `STRV_FOREACH_PAIR` (function, line 1165) `STRV_FOREACH_PAIR(name, value, i->xattrs)`
  - `path_set_xattrs` (function, line 1179) `static int path_set_xattrs(
                Context *c,
                Item *i,
                ...`
  - `parse_acls_from_arg` (function, line 1200) `static int parse_acls_from_arg(Item *item)`
  - `parse_acl_cond_exec` (function, line 1222) `static int parse_acl_cond_exec(
                const char *path,
                const struct st...`
  - `path_set_acl` (function, line 1345) `static int path_set_acl(
                Context *c,
                const char *path,
          ...`
  - `fd_set_acls` (function, line 1407) `static int fd_set_acls(
                Context *c,
                Item *item,
                i...`
  - `path_set_acls` (function, line 1470) `static int path_set_acls(
                Context *c,
                Item *item,
               ...`
  - `parse_attribute_from_arg` (function, line 1495) `static int parse_attribute_from_arg(Item *item)`
  - `fd_set_attribute` (function, line 1577) `static int fd_set_attribute(
                Context *c,
                Item *item,
            ...`
  - `path_set_attribute` (function, line 1643) `static int path_set_attribute(
                Context *c,
                Item *item,
          ...`
  - `write_argument_data` (function, line 1666) `static int write_argument_data(Item *i, int fd, const char *path)`
  - `write_one_file` (function, line 1689) `static int write_one_file(Context *c, Item *i, const char *path, CreationMode creation)`
  - `create_file` (function, line 1735) `static int create_file(
                Context *c,
                Item *i,
                cons...`
  - `WITH_UMASK` (function, line 1773) `WITH_UMASK(0000)`
  - `truncate_file` (function, line 1813) `static int truncate_file(
                Context *c,
                Item *i,
                co...`
  - `WITH_UMASK` (function, line 1856) `WITH_UMASK(0000)`
  - `copy_files` (function, line 1912) `static int copy_files(Context *c, Item *i)`
  - `create_directory_or_subvolume` (function, line 1961) `static int create_directory_or_subvolume(
                const char *path,
                mode_...`
  - `create_directory` (function, line 2055) `static int create_directory(
                Context *c,
                Item *i,
               ...`
  - `create_subvolume` (function, line 2082) `static int create_subvolume(
                Context *c,
                Item *i,
               ...`
  - `empty_directory` (function, line 2131) `static int empty_directory(
                Context *c,
                Item *i,
                ...`
  - `create_device` (function, line 2167) `static int create_device(
                Context *c,
                Item *i,
                mo...`
  - `WITH_UMASK` (function, line 2201) `WITH_UMASK(0000)`
  - `WITH_UMASK` (function, line 2232) `WITH_UMASK(0000)`
  - `create_fifo` (function, line 2284) `static int create_fifo(Context *c, Item *i)`
  - `WITH_UMASK` (function, line 2311) `WITH_UMASK(0000)`
  - `WITH_UMASK` (function, line 2336) `WITH_UMASK(0000)`
  - `create_symlink` (function, line 2377) `static int create_symlink(Context *c, Item *i)`
  - `item_do` (function, line 2485) `static int item_do(
                Context *c,
                Item *i,
                int fd,
...`
  - `glob_item` (function, line 2551) `static int glob_item(Context *c, Item *i, action_t action)`
  - `glob_item_recursively` (function, line 2573) `static int glob_item_recursively(
                Context *c,
                Item *i,
          ...`
  - `STRV_FOREACH` (function, line 2592) `STRV_FOREACH(fn, paths)`
  - `rm_if_wrong_type_safe` (function, line 2611) `static int rm_if_wrong_type_safe(
                mode_t mode,
                int parent_fd,
   ...`
  - `mkdir_parents_rm_if_wrong_type` (function, line 2696) `static int mkdir_parents_rm_if_wrong_type(mode_t child_mode, const char *path)`
  - `mkdir_parents_item` (function, line 2779) `static int mkdir_parents_item(Item *i, mode_t child_mode)`
  - `create_item` (function, line 2794) `static int create_item(Context *c, Item *i)`
  - `remove_recursive` (function, line 2964) `static int remove_recursive(
                Context *c,
                Item *i,
               ...`
  - `purge_item_instance` (function, line 3017) `static int purge_item_instance(Context *c, Item *i, const char *instance, CreationMode creation)`
  - `purge_item` (function, line 3021) `static int purge_item(Context *c, Item *i)`
  - `remove_item_instance` (function, line 3038) `static int remove_item_instance(
                Context *c,
                Item *i,
           ...`
  - `remove_item` (function, line 3066) `static int remove_item(Context *c, Item *i)`
  - `age_by_to_string` (function, line 3086) `static char *age_by_to_string(AgeBy ab, bool is_dir)`
  - `clean_item_instance` (function, line 3103) `static int clean_item_instance(
                Context *c,
                Item *i,
            ...`
  - `clean_item` (function, line 3157) `static int clean_item(Context *c, Item *i)`
  - `process_item` (function, line 3184) `static int process_item(
                Context *c,
                Item *i,
                Ope...`
  - `process_item_array` (function, line 3235) `static int process_item_array(
                Context *c,
                ItemArray *array,
    ...`
  - `item_free_contents` (function, line 3263) `static void item_free_contents(Item *i)`
  - `item_array_free` (function, line 3282) `static ItemArray* item_array_free(ItemArray *a)`
  - `item_compare` (function, line 3294) `static int item_compare(const Item *a, const Item *b)`
  - `item_compatible` (function, line 3306) `static bool item_compatible(const Item *a, const Item *b)`
  - `should_include_path` (function, line 3343) `static bool should_include_path(const char *path)`
  - `STRV_FOREACH` (function, line 3344) `STRV_FOREACH(prefix, arg_exclude_prefixes)
                if (path_startswith(path, *prefix))`
  - `STRV_FOREACH` (function, line 3351) `STRV_FOREACH(prefix, arg_include_prefixes)
                if (path_startswith(path, *prefix))`
  - `specifier_expansion_from_arg` (function, line 3365) `static int specifier_expansion_from_arg(const Specifier *specifier_table, Item *i)`
  - `STRV_FOREACH` (function, line 3394) `case SET_XATTR:
        case RECURSIVE_SET_XATTR:
                STRV_FOREACH(xattr, i->xattrs)`
  - `patch_var_run` (function, line 3410) `static int patch_var_run(const char *fname, unsigned line, char **path)`
  - `find_uid` (function, line 3450) `static int find_uid(const char *user, uid_t *ret_uid, Hashmap **cache)`
  - `find_gid` (function, line 3475) `static int find_gid(const char *group, gid_t *ret_gid, Hashmap **cache)`
  - `parse_age_by_from_arg` (function, line 3500) `static int parse_age_by_from_arg(const char *age_by_str, Item *item)`
  - `is_duplicated_item` (function, line 3552) `static bool is_duplicated_item(ItemArray *existing, const Item *i)`
  - `FOREACH_ARRAY` (function, line 3556) `FOREACH_ARRAY(e, existing->items, existing->n_items)`
  - `parse_line` (function, line 3569) `static int parse_line(
                const char *fname,
                unsigned line,
        ...`
  - `cat_config` (function, line 4096) `static int cat_config(char **config_dirs, char **args)`
  - `exclude_default_prefixes` (function, line 4109) `static int exclude_default_prefixes(void)`
  - `help` (function, line 4130) `static int help(void)`
  - `parse_argv` (function, line 4174) `static int parse_argv(int argc, char *argv[])`
  - `read_config_file` (function, line 4370) `static int read_config_file(
                Context *c,
                char **config_dirs,
    ...`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4389) `ORDERED_HASHMAP_FOREACH(ia, c->globs)
                FOREACH_ARRAY(i, ia->items, ia->n_items)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4397) `ORDERED_HASHMAP_FOREACH(ja, c->items)
                                FOREACH_ARRAY(j, ja->items,...`
  - `parse_arguments` (function, line 4426) `static int parse_arguments(
                Context *c,
                char **config_dirs,
     ...`
  - `STRV_FOREACH` (function, line 4437) `STRV_FOREACH(arg, args)`
  - `read_config_files` (function, line 4459) `static int read_config_files(
                Context *c,
                char **config_dirs,
   ...`
  - `STRV_FOREACH` (function, line 4475) `STRV_FOREACH(f, files)
                if (p && path_equal(*f, p))`
  - `read_credential_lines` (function, line 4490) `static int read_credential_lines(Context *c, bool *invalid_config)`
  - `link_parent` (function, line 4511) `static int link_parent(Context *c, ItemArray *a)`
  - `PATH_FOREACH_PREFIX` (function, line 4529) `PATH_FOREACH_PREFIX(prefix, path)`
  - `run` (function, line 4551) `static int run(int argc, char *argv[])`
  - `STRV_FOREACH` (function, line 4606) `STRV_FOREACH(i, config_dirs)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4677) `ORDERED_HASHMAP_FOREACH(a, c.items)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 4682) `ORDERED_HASHMAP_FOREACH(a, c.globs)`
  - `MAX_DEPTH` (macro, line 215) `#define MAX_DEPTH`
  - `log_action` (macro, line 345) `#define log_action(would, doing, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/basic/xattr-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/acl-util.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/label-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/specifier.h`, `src/shared/verbs.h`, `src/systemd/sd-path.h`, `src/tmpfiles/offline-passwd.h`
