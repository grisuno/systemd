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
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 14) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR(uid_gid_hash_ops, char, string_hash_func, string_compare_func, free);`
  - `TAKE_FD` (function, line 29) `TAKE_FD(fd);`
  - `log_debug` (function, line 36) `log_debug("Reading %s entries from %s...", strna(bn), p);`
  - `TAKE_PTR` (function, line 76) `TAKE_PTR(n);`
  - `assert` (function, line 130) `assert(user);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/chase.h`, `src/basic/fd-util.h`, `src/basic/hash-funcs.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/path-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/tmpfiles/offline-passwd.h`

## src/tmpfiles/offline-passwd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `name_to_uid_offline` (function, line 5) `int name_to_uid_offline(const char *root, const char *user, uid_t *ret_uid, Hashmap **cache);`
  - `name_to_gid_offline` (function, line 7) `int name_to_gid_offline(const char *root, const char *group, gid_t *ret_gid, Hashmap **cache);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/tmpfiles/offline-passwd.c`, `src/tmpfiles/test-offline-passwd.c`, `src/tmpfiles/tmpfiles.c`

## src/tmpfiles/test-offline-passwd.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_resolve_one` (function, line 11) `static void test_resolve_one(const char *name)`
  - `parse_argv` (function, line 41) `static int parse_argv(int argc, char *argv[])`
  - `main` (function, line 68) `int main(int argc, char **argv)`
  - `log_info` (function, line 17) `log_info("/* %s(\"%s\") */", __func__, name);`
  - `log_info_errno` (function, line 26) `log_info_errno(r, "name_to_uid_offline: %s → "UID_FMT": %m", name, uid);`
  - `assert_se` (function, line 27) `assert_se(relaxed || r == 0);`
  - `assert_not_reached` (function, line 61) `default: assert_not_reached();`
  - `test_setup_logging` (function, line 71) `test_setup_logging(LOG_DEBUG);`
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
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 224) `STATIC_DESTRUCTOR_REGISTER(arg_include_prefixes, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING` (function, line 236) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_TO_STRING(creation_mode_verb, CreationMode);`
  - `assert` (function, line 240) `assert(c);`
  - `ordered_hashmap_free` (function, line 241) `ordered_hashmap_free(c->items);`
  - `set_free` (function, line 244) `set_free(c->unix_sockets);`
  - `hashmap_free` (function, line 246) `hashmap_free(c->uid_cache);`
  - `IN_SET` (function, line 253) `return IN_SET(r, -EUNATCH, /* os-release or machine-id missing */ -ENOMEDIUM, /* machine-id or another file empty */ -ENOPKG, /* machine-id is uninitialized */ -ENXIO);`
  - `assert_cc` (function, line 290) `assert_cc(ELEMENTSOF(paths_system) == ELEMENTSOF(paths_user));`
  - `log_syntax` (function, line 330) `log_syntax(NULL, log_level, filename, line, 0, "Failed to resolve specifier: %s, skipping.", arg_runtime_scope == RUNTIME_SCOPE_USER ? "Required $XDG_... variable not defined" : "uninitialized /etc/ d`
  - `set_contains` (function, line 518) `return set_contains(c->unix_sockets, fn);`
  - `log_debug` (function, line 619) `log_debug("%s \"%s\": modify time %s is too new.", is_dir ? "Directory" : "File", sub_path, FORMAT_TIMESTAMP_STYLE(mtime / NSEC_PER_USEC, TIMESTAMP_US));`
  - `log_full_errno` (function, line 703) `log_full_errno(r == -EACCES ? LOG_DEBUG : LOG_ERR, r, "statx(%s/%s) failed: %m", p, de->d_name);`
  - `log_debug_errno` (function, line 760) `log_debug_errno(errno, "Couldn't acquire shared BSD lock on directory \"%s\", skipping: %m", sub_path);`
  - `log_action` (function, line 791) `log_action("Would remove", "Removing", "%s directory \"%s\"", sub_path);`
  - `timespec_store_nsec` (function, line 872) `timespec_store_nsec(ts + 0, self_atime_nsec);`
  - `label_fix_full` (function, line 1035) `return label_fix_full(fd, /* inode_path= */ NULL, /* label_path= */ path, 0);`
  - `assert_se` (function, line 1119) `assert_se(p = i->argument);`
  - `log_warning_errno` (function, line 1132) `log_warning_errno(r, "Failed to parse extended attribute, ignoring: %s", xattr);`
  - `log_warning` (function, line 1137) `log_warning("Malformed extended attribute found, ignoring: %s", xattr);`
  - `_cleanup_` (function, line 1305) `_cleanup_(acl_freep) acl_t parsed = access ? sym_acl_dup(access) : sym_acl_init(0);`
  - `strna` (function, line 1401) `strna(t), pretty);`
  - `SET_FLAG` (function, line 1559) `SET_FLAG(value, v, IN_SET(mode, MODE_ADD, MODE_SET));`
  - `log_error_errno` (function, line 1722) `return log_error_errno(errno, "Failed to open file \"%s\": %m", path);`
  - `log_info` (function, line 1760) `log_info("Would create file %s", path);`
  - `mac_selinux_create_file_prepare` (function, line 1774) `mac_selinux_create_file_prepare(path, S_IFREG);`
  - `mac_selinux_create_file_clear` (function, line 1776) `mac_selinux_create_file_clear();`
  - `int` (function, line 2481) `typedef int (*action_t)(Context *c, Item *i, const char *path, CreationMode creation);`
  - `RET_GATHER` (function, line 2517) `RET_GATHER(r, log_error_errno(errno, "Failed to opendir() '%s': %m", FORMAT_PROC_FD_PATH(fd)));`
  - `safe_close` (function, line 2545) `finish: safe_close(fd);`
  - `close_and_replace` (function, line 2774) `close_and_replace(parent_fd, next_fd);`
  - `assert_not_reached` (function, line 3060) `default: assert_not_reached();`
  - `FORMAT_TIMESTAMP_STYLE` (function, line 3143) `FORMAT_TIMESTAMP_STYLE(cutoff, TIMESTAMP_US), ab_f, ab_d);`
  - `log_notice_errno` (function, line 3217) `log_notice_errno(r, "Skipping %s", i->path);`
  - `SET_FOREACH` (function, line 3252) `SET_FOREACH(cc, array->children) RET_GATHER(r, process_item_array(c, cc, operation & (OPERATION_REMOVE|OPERATION_CLEAN|OPERATION_PURGE)));`
  - `free` (function, line 3265) `free(i->path);`
  - `strv_free` (function, line 3268) `strv_free(i->xattrs);`
  - `mfree` (function, line 3291) `return mfree(a);`
  - `CMP` (function, line 3302) `return CMP(a->type, b->type);`
  - `free_and_replace` (function, line 3389) `return free_and_replace(i->argument, resolved);`
  - `name_to_uid_offline` (function, line 3472) `return name_to_uid_offline(arg_root, user, ret_uid, cache);`
  - `name_to_gid_offline` (function, line 3497) `return name_to_gid_offline(arg_root, group, ret_gid, cache);`
  - `path_simplify` (function, line 3696) `path_simplify(i.path);`
  - `log_oom` (function, line 4081) `return log_oom();`
  - `typesafe_qsort` (function, line 4091) `typesafe_qsort(existing->items, existing->n_items, item_compare);`
  - `pager_open` (function, line 4103) `pager_open(arg_pager_flags);`
  - `cat_files` (function, line 4105) `return cat_files(NULL, files, arg_cat_flags);`
  - `strv_uniq` (function, line 4125) `strv_uniq(arg_exclude_prefixes);`
  - `printf` (function, line 4137) `printf("%1$s COMMAND [OPTIONS...] [CONFIGURATION FILE...]\n" "\n%2$sCreate, delete, and clean up files and directories.%4$s\n" "\n%3$sCommands:%4$s\n" " --create Create and adjust files and directorie`
  - `version` (function, line 4232) `case ARG_VERSION: return version();`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 4547) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR(item_array_hash_ops, char, string_hash_func, string_compare_func, ItemArray, item_array_free);`
  - `log_setup` (function, line 4569) `log_setup();`
  - `umask` (function, line 4625) `umask(0022);`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 4722) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `MAX_DEPTH` (macro, line 214) `#define MAX_DEPTH`
  - `log_action` (macro, line 344) `#define log_action(would, doing, fmt, ...)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/capability-util.h`, `src/basic/chase.h`, `src/basic/chattr-util.h`, `src/basic/conf-files.h`, `src/basic/constants.h`, `src/basic/devnum-util.h`, `src/basic/dirent-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/glob-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/mountpoint-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/rlimit-util.h`, `src/basic/set.h`, `src/basic/sort-util.h`, `src/basic/stat-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/sysctl-util.h`, `src/basic/time-util.h`, `src/basic/umask-util.h`, `src/basic/user-util.h`, `src/basic/virt.h`, `src/basic/xattr-util.h`, `src/include/musl/getopt.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-path/path-lookup.h`, `src/shared/acl-util.h`, `src/shared/btrfs-util.h`, `src/shared/copy.h`, `src/shared/creds-util.h`, `src/shared/dissect-image.h`, `src/shared/image-policy.h`, `src/shared/label-util.h`, `src/shared/loop-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/mount-util.h`, `src/shared/pager.h`, `src/shared/parse-argument.h`, `src/shared/pretty-print.h`, `src/shared/rm-rf.h`, `src/shared/selinux-util.h`, `src/shared/specifier.h`, `src/shared/verbs.h`, `src/systemd/sd-path.h`, `src/tmpfiles/offline-passwd.h`
