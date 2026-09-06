# Subsystem: shared

## src/shared/acl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libacl` (function, line 47) `int dlopen_libacl(void)`
  - `devnode_acl` (function, line 86) `int devnode_acl(int fd, const Set *uids)`
  - `SET_FOREACH` (function, line 157) `SET_FOREACH(p, uids)`
  - `acl_find_uid` (function, line 196) `static int acl_find_uid(acl_t acl, uid_t uid, acl_entry_t *ret_entry)`
  - `calc_acl_mask_if_needed` (function, line 235) `int calc_acl_mask_if_needed(acl_t *acl_p)`
  - `add_base_acls_if_needed` (function, line 265) `int add_base_acls_if_needed(acl_t *acl_p, const char *path)`
  - `acl_search_groups` (function, line 329) `int acl_search_groups(const char *path, char ***ret_groups)`
  - `parse_acl` (function, line 395) `int parse_acl(
                const char *text,
                acl_t *ret_acl_access,
         ...`
  - `STRV_FOREACH` (function, line 419) `STRV_FOREACH(entry, split)`
  - `acl_entry_equal` (function, line 513) `static int acl_entry_equal(acl_entry_t a, acl_entry_t b)`
  - `find_acl_entry` (function, line 563) `static int find_acl_entry(acl_t acl, acl_entry_t entry, acl_entry_t *ret)`
  - `acls_for_file` (function, line 586) `int acls_for_file(const char *path, acl_type_t type, acl_t acl, acl_t *ret)`
  - `fd_add_uid_acl_permission` (function, line 636) `int fd_add_uid_acl_permission(
                int fd,
                uid_t uid,
               ...`
  - `fd_acl_make_read_only_fallback` (function, line 689) `static int fd_acl_make_read_only_fallback(int fd)`
  - `fd_acl_make_read_only` (function, line 706) `int fd_acl_make_read_only(int fd)`
  - `fd_acl_make_writable_fallback` (function, line 778) `static int fd_acl_make_writable_fallback(int fd)`
  - `fd_acl_make_writable` (function, line 795) `int fd_acl_make_writable(int fd)`
  - `inode_type_can_acl` (function, line 863) `int inode_type_can_acl(mode_t mode)`

## src/shared/acl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `acl_set_perm` (function, line 60) `static inline int acl_set_perm(acl_permset_t ps, acl_perm_t p, bool b)`
  - `dlopen_libacl` (function, line 87) `static inline int dlopen_libacl(void)`
  - `devnode_acl` (function, line 91) `static inline int devnode_acl(int fd, const Set *uids)`
  - `fd_add_uid_acl_permission` (function, line 95) `static inline int fd_add_uid_acl_permission(int fd, uid_t uid, unsigned mask)`
  - `ACL_READ` (macro, line 70)
  - `ACL_WRITE` (macro, line 72)
  - `ACL_EXECUTE` (macro, line 73)
  - `ACL_UNDEFINED_TAG` (macro, line 76)
  - `ACL_USER_OBJ` (macro, line 77)
  - `ACL_USER` (macro, line 78)
  - `ACL_GROUP_OBJ` (macro, line 79)
  - `ACL_GROUP` (macro, line 80)
  - `ACL_MASK` (macro, line 81)
  - `ACL_OTHER` (macro, line 82)
  - `ACL_TYPE_ACCESS` (macro, line 85)
  - `ACL_TYPE_DEFAULT` (macro, line 86)

## src/shared/acpi-fpdt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acpi_table_header` (struct, line 13)
  - `acpi_fpdt_header` (struct, line 30)
  - `acpi_fpdt_boot_header` (struct, line 38)
  - `acpi_fpdt_boot` (struct, line 49)
  - `acpi_get_boot_usec_kernel_parsed` (function, line 63) `static int acpi_get_boot_usec_kernel_parsed(usec_t *ret_loader_start, usec_t *ret_loader_exit)`
  - `acpi_get_boot_usec` (function, line 91) `int acpi_get_boot_usec(usec_t *ret_loader_start, usec_t *ret_loader_exit)`

## src/shared/acpi-fpdt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/apparmor-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libapparmor` (function, line 23) `int dlopen_libapparmor(void)`
  - `mac_apparmor_use` (function, line 44) `bool mac_apparmor_use(void)`

## src/shared/apparmor-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_libapparmor` (function, line 26) `static inline int dlopen_libapparmor(void)`
  - `mac_apparmor_use` (function, line 29) `static inline bool mac_apparmor_use(void)`

## src/shared/ask-password-agent.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ask_password_agent_open` (function, line 10) `int ask_password_agent_open(void)`
  - `ask_password_agent_close` (function, line 31) `void ask_password_agent_close(void)`
  - `ask_password_agent_open_if_enabled` (function, line 36) `int ask_password_agent_open_if_enabled(BusTransport transport, bool ask_password)`

## src/shared/ask-password-agent.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/ask-password-api.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lookup_key` (function, line 55) `static int lookup_key(const char *keyname, key_serial_t *ret)`
  - `retrieve_key` (function, line 69) `static int retrieve_key(key_serial_t serial, char ***ret)`
  - `get_ask_password_directory_for_flags` (function, line 89) `static int get_ask_password_directory_for_flags(AskPasswordFlags flags, char **ret)`
  - `touch_ask_password_directory` (function, line 96) `static int touch_ask_password_directory(AskPasswordFlags flags)`
  - `keyring_cache_timeout` (function, line 115) `static usec_t keyring_cache_timeout(void)`
  - `keyring_cache_type` (function, line 135) `static key_serial_t keyring_cache_type(void)`
  - `add_to_keyring` (function, line 167) `static int add_to_keyring(const char *keyname, AskPasswordFlags flags, char **passwords)`
  - `add_to_keyring_and_log` (function, line 219) `static int add_to_keyring_and_log(const char *keyname, AskPasswordFlags flags, char **passwords)`
  - `ask_password_keyring` (function, line 231) `static int ask_password_keyring(const AskPasswordRequest *req, AskPasswordFlags flags, char ***ret)`
  - `backspace_chars` (function, line 263) `static int backspace_chars(int ttyfd, size_t p)`
  - `backspace_string` (function, line 277) `static int backspace_string(int ttyfd, const char *str)`
  - `ask_password_plymouth` (function, line 296) `int ask_password_plymouth(
                const AskPasswordRequest *req,
                AskPass...`
  - `ask_password_tty` (function, line 469) `int ask_password_tty(
                const AskPasswordRequest *req,
                AskPasswordF...`
  - `create_socket` (function, line 790) `static int create_socket(const char *askpwdir, char **ret)`
  - `ask_password_agent` (function, line 826) `int ask_password_agent(
                const AskPasswordRequest *req,
                AskPasswor...`
  - `ask_password_credential` (function, line 1077) `static int ask_password_credential(const AskPasswordRequest *req, AskPasswordFlags flags, char **...`
  - `ask_password_auto` (function, line 1104) `int ask_password_auto(
                const AskPasswordRequest *req,
                AskPassword...`
  - `acquire_user_ask_password_directory` (function, line 1149) `int acquire_user_ask_password_directory(char **ret)`
  - `KEYRING_TIMEOUT_USEC` (macro, line 42)
  - `NO_ECHO` (macro, line 465)
  - `PRESS_TAB` (macro, line 467)
  - `SKIPPED` (macro, line 468)

## src/shared/ask-password-api.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `AskPasswordRequest` (struct, line 21)

## src/shared/async.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `asynchronous_sync` (function, line 15) `int asynchronous_sync(PidRef *ret_pid)`
  - `asynchronous_fsync` (function, line 35) `int asynchronous_fsync(int fd, PidRef *ret_pid)`
  - `close_func` (function, line 63) `static int close_func(void *p)`
  - `clone` (function, line 71) `*       clone() 💣 */

        if (v & NEED_DOUBLE_FORK)`
  - `asynchronous_close` (function, line 88) `int asynchronous_close(int fd)`
  - `asynchronous_close_many` (function, line 136) `void asynchronous_close_many(const int fds[], size_t n_fds)`
  - `asynchronous_rm_rf` (function, line 143) `int asynchronous_rm_rf(const char *p, RemoveFlags flags)`
  - `NEED_DOUBLE_FORK` (macro, line 62)

## src/shared/async.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/barrier.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `barrier` (function, line 24) `* same barrier (implemented as a simple signed counter). It is thus not
 * possible to address ba...`
  - `barrier_write` (function, line 165) `static bool barrier_write(Barrier *b, uint64_t buf)`
  - `barrier_read` (function, line 203) `static bool barrier_read(Barrier *b, int64_t comp)`

## src/shared/barrier.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Barrier` (struct, line 26)
  - `barrier_i_aborted` (function, line 49) `static inline bool barrier_i_aborted(Barrier *b)`
  - `barrier_they_aborted` (function, line 53) `static inline bool barrier_they_aborted(Barrier *b)`
  - `barrier_we_aborted` (function, line 57) `static inline bool barrier_we_aborted(Barrier *b)`
  - `barrier_is_aborted` (function, line 61) `static inline bool barrier_is_aborted(Barrier *b)`
  - `barrier_place_and_sync` (function, line 66) `static inline bool barrier_place_and_sync(Barrier *b)`
  - `BARRIER_NULL` (macro, line 32)

## src/shared/base-filesystem.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BaseFilesystem` (struct, line 28)
  - `base_filesystem_create_fd` (function, line 143) `int base_filesystem_create_fd(int fd, const char *root, uid_t uid, gid_t gid)`
  - `FOREACH_ELEMENT` (function, line 152) `FOREACH_ELEMENT(i, table)`
  - `NULSTR_FOREACH` (function, line 167) `NULSTR_FOREACH(s, i->target)`
  - `base_filesystem_create` (function, line 213) `int base_filesystem_create(const char *root, uid_t uid, gid_t gid)`
  - `KNOW_LIB64_DIRS` (macro, line 73)
  - `KNOW_LIB64_DIRS` (macro, line 78)
  - `KNOW_LIB64_DIRS` (macro, line 82)
  - `KNOW_LIB64_DIRS` (macro, line 85)
  - `KNOW_LIB64_DIRS` (macro, line 100)
  - `KNOW_LIB64_DIRS` (macro, line 112)
  - `KNOW_LIB64_DIRS` (macro, line 124)
  - `KNOW_LIB64_DIRS` (macro, line 132)

## src/shared/base-filesystem.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/battery-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_is_power_sink` (function, line 11) `static int device_is_power_sink(sd_device *device)`
  - `FOREACH_DEVICE` (function, line 42) `FOREACH_DEVICE(e, d)`
  - `battery_is_discharging` (function, line 71) `static bool battery_is_discharging(sd_device *d)`
  - `on_ac_power` (function, line 108) `int on_ac_power(void)`
  - `FOREACH_DEVICE` (function, line 125) `FOREACH_DEVICE(e, d)`
  - `battery_enumerator_new` (function, line 182) `int battery_enumerator_new(sd_device_enumerator **ret)`
  - `battery_read_capacity_percentage` (function, line 217) `int battery_read_capacity_percentage(sd_device *dev)`
  - `battery_is_discharging_and_low` (function, line 233) `int battery_is_discharging_and_low(void)`
  - `FOREACH_DEVICE` (function, line 251) `FOREACH_DEVICE(e, dev)`
  - `BATTERY_LOW_CAPACITY_LEVEL` (macro, line 9)

## src/shared/battery-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/binfmt-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `binfmt_mounted_and_writable` (function, line 13) `int binfmt_mounted_and_writable(void)`
  - `disable_binfmt` (function, line 36) `int disable_binfmt(void)`

## src/shared/binfmt-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bitmap.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bitmap_new` (function, line 20) `Bitmap* bitmap_new(void)`
  - `bitmap_copy` (function, line 24) `Bitmap* bitmap_copy(Bitmap *b)`
  - `bitmap_free` (function, line 39) `Bitmap* bitmap_free(Bitmap *b)`
  - `bitmap_ensure_allocated` (function, line 47) `int bitmap_ensure_allocated(Bitmap **b)`
  - `bitmap_set` (function, line 64) `int bitmap_set(Bitmap *b, unsigned n)`
  - `bitmap_unset` (function, line 90) `void bitmap_unset(Bitmap *b, unsigned n)`
  - `bitmap_isset` (function, line 107) `bool bitmap_isset(const Bitmap *b, unsigned n)`
  - `bitmap_isclear` (function, line 124) `bool bitmap_isclear(const Bitmap *b)`
  - `bitmap_clear` (function, line 136) `void bitmap_clear(Bitmap *b)`
  - `bitmap_iterate` (function, line 144) `bool bitmap_iterate(const Bitmap *b, Iterator *i, unsigned *n)`
  - `bitmap_equal` (function, line 179) `bool bitmap_equal(const Bitmap *a, const Bitmap *b)`
  - `BITMAPS_MAX_ENTRY` (macro, line 12)
  - `BITMAP_END` (macro, line 15)
  - `BITMAP_NUM_TO_OFFSET` (macro, line 16)
  - `BITMAP_NUM_TO_REM` (macro, line 18)
  - `BITMAP_OFFSET_TO_NUM` (macro, line 19)

## src/shared/bitmap.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Bitmap` (struct, line 7)
  - `_BITMAP_FOREACH` (macro, line 26)
  - `BITMAP_FOREACH` (macro, line 29)
  - `_cleanup_bitmap_free_` (macro, line 33)

## src/shared/blkid-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libblkid` (function, line 51) `int dlopen_libblkid(void)`
  - `blkid_partition_get_uuid_id128` (function, line 100) `int blkid_partition_get_uuid_id128(blkid_partition p, sd_id128_t *ret)`
  - `blkid_partition_get_type_id128` (function, line 112) `int blkid_partition_get_type_id128(blkid_partition p, sd_id128_t *ret)`
  - `blkid_probe_lookup_value_id128` (function, line 124) `int blkid_probe_lookup_value_id128(blkid_probe b, const char *field, sd_id128_t *ret)`
  - `blkid_probe_lookup_value_u64` (function, line 136) `int blkid_probe_lookup_value_u64(blkid_probe b, const char *field, uint64_t *ret)`

## src/shared/blkid-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_libblkid` (function, line 69) `static inline int dlopen_libblkid(void)`

## src/shared/blockdev-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `block_device_done` (function, line 15) `void block_device_done(BlockDevice *d)`
  - `block_device_array_free` (function, line 25) `void block_device_array_free(BlockDevice *d, size_t n_devices)`
  - `blockdev_get_prop` (function, line 33) `static int blockdev_get_prop(sd_device *d, const char *prop1, const char *prop2, char **ret_value)`
  - `FOREACH_STRING` (function, line 40) `FOREACH_STRING(prop, prop1, prop2)`
  - `blockdev_get_subsystem` (function, line 52) `static int blockdev_get_subsystem(sd_device *d, char **ret_subsystem)`
  - `blockdev_list` (function, line 88) `int blockdev_list(BlockDevListFlags flags, BlockDevice **ret_devices, size_t *ret_n_devices)`
  - `FOREACH_DEVICE` (function, line 122) `FOREACH_DEVICE(e, dev)`

## src/shared/blockdev-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BlockDevice` (struct, line 16)
  - `BLOCK_DEVICE_NULL` (macro, line 25)

## src/shared/blockdev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fd_get_devnum` (function, line 26) `static int fd_get_devnum(int fd, BlockDeviceLookupFlags flags, dev_t *ret)`
  - `block_device_is_whole_disk` (function, line 60) `int block_device_is_whole_disk(sd_device *dev)`
  - `block_device_get_whole_disk` (function, line 74) `int block_device_get_whole_disk(sd_device *dev, sd_device **ret)`
  - `block_device_get_originating_one` (function, line 103) `static int block_device_get_originating_one(sd_device *dev, sd_device **ret)`
  - `FOREACH_DEVICE_CHILD_WITH_SUFFIX` (function, line 114) `FOREACH_DEVICE_CHILD_WITH_SUFFIX(dev, child, suffix)`
  - `block_device_get_originating` (function, line 150) `int block_device_get_originating(sd_device *dev, sd_device **ret, bool recursive)`
  - `block_device_new_from_fd` (function, line 183) `int block_device_new_from_fd(int fd, BlockDeviceLookupFlags flags, sd_device **ret)`
  - `block_device_new_from_path` (function, line 229) `int block_device_new_from_path(const char *path, BlockDeviceLookupFlags flags, sd_device **ret)`
  - `block_get_whole_disk` (function, line 242) `int block_get_whole_disk(dev_t d, dev_t *ret)`
  - `get_block_device_fd` (function, line 286) `int get_block_device_fd(int fd, dev_t *ret)`
  - `get_block_device` (function, line 312) `int get_block_device(const char *path, dev_t *ret)`
  - `block_get_originating` (function, line 325) `int block_get_originating(dev_t dt, dev_t *ret, bool recursive)`
  - `get_block_device_harder_fd` (function, line 342) `int get_block_device_harder_fd(int fd, dev_t *ret)`
  - `get_block_device_harder` (function, line 362) `int get_block_device_harder(const char *path, dev_t *ret)`
  - `lock_whole_block_device` (function, line 375) `int lock_whole_block_device(dev_t devt, int open_flags, int operation)`
  - `blockdev_partscan_enabled` (function, line 400) `int blockdev_partscan_enabled(sd_device *dev)`
  - `blockdev_partscan_enabled_fd` (function, line 506) `int blockdev_partscan_enabled_fd(int fd)`
  - `blockdev_is_encrypted` (function, line 519) `static int blockdev_is_encrypted(const char *sysfs_path, unsigned depth_left)`
  - `fd_is_encrypted` (function, line 588) `int fd_is_encrypted(int fd)`
  - `path_is_encrypted` (function, line 604) `int path_is_encrypted(const char *path)`
  - `fd_get_whole_disk` (function, line 620) `int fd_get_whole_disk(int fd, bool backing, dev_t *ret)`
  - `path_get_whole_disk` (function, line 634) `int path_get_whole_disk(const char *path, bool backing, dev_t *ret)`
  - `block_device_add_partition` (function, line 644) `int block_device_add_partition(
                int fd,
                const char *name,
       ...`
  - `block_device_remove_partition` (function, line 675) `int block_device_remove_partition(
                int fd,
                const char *name,
    ...`
  - `block_device_resize_partition` (function, line 702) `int block_device_resize_partition(
                int fd,
                int nr,
              ...`
  - `partition_enumerator_new` (function, line 726) `int partition_enumerator_new(sd_device *dev, sd_device_enumerator **ret)`
  - `block_device_remove_all_partitions` (function, line 775) `int block_device_remove_all_partitions(sd_device *dev, int fd)`
  - `FOREACH_DEVICE` (function, line 804) `FOREACH_DEVICE(e, part)`
  - `blockdev_get_sector_size` (function, line 843) `int blockdev_get_sector_size(int fd, uint32_t *ret)`
  - `blockdev_get_device_size` (function, line 858) `int blockdev_get_device_size(int fd, uint64_t *ret)`
  - `blockdev_get_root` (function, line 873) `int blockdev_get_root(int level, dev_t *ret)`
  - `partition_node_of` (function, line 923) `int partition_node_of(const char *node, unsigned nr, char **ret)`
  - `GENHD_FL_NO_PART_OLD` (macro, line 496)
  - `GENHD_FL_NO_PART_NEW` (macro, line 498)

## src/shared/blockdev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SYS_BLOCK_PATH_MAX` (macro, line 8)
  - `xsprintf_sys_block_path` (macro, line 11)

## src/shared/bond-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/bond-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NETDEV_BOND_ARP_TARGETS_MAX` (macro, line 12)

## src/shared/boot-entry.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `boot_entry_token_valid` (function, line 15) `bool boot_entry_token_valid(const char *p)`
  - `entry_token_load_one` (function, line 19) `static int entry_token_load_one(int rfd, const char *dir, BootEntryTokenType *type, char **token)`
  - `entry_token_load` (function, line 57) `static int entry_token_load(int rfd, const char *conf_root, BootEntryTokenType *type, char **token)`
  - `FOREACH_STRING` (function, line 68) `FOREACH_STRING(path, "/etc/kernel", "/usr/lib/kernel")`
  - `entry_token_from_machine_id` (function, line 77) `static int entry_token_from_machine_id(sd_id128_t machine_id, BootEntryTokenType *type, char **to...`
  - `entry_token_from_os_release` (function, line 96) `static int entry_token_from_os_release(int rfd, BootEntryTokenType *type, char **token)`
  - `boot_entry_token_ensure_at` (function, line 143) `int boot_entry_token_ensure_at(
                int rfd,
                const char *conf_root,
 ...`
  - `boot_entry_token_ensure` (function, line 220) `int boot_entry_token_ensure(
                const char *root,
                const char *conf_r...`
  - `parse_boot_entry_token_type` (function, line 243) `int parse_boot_entry_token_type(const char *s, BootEntryTokenType *type, char **token)`

## src/shared/boot-entry.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/boot-timestamps.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `boot_timestamps` (function, line 7) `int boot_timestamps(const dual_timestamp *n, dual_timestamp *firmware, dual_timestamp *loader)`

## src/shared/boot-timestamps.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bootspec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `boot_entry_addons_done` (function, line 66) `static void boot_entry_addons_done(BootEntryAddons *addons)`
  - `FOREACH_ARRAY` (function, line 69) `FOREACH_ARRAY(addon, addons->items, addons->n_items)`
  - `boot_entry_free` (function, line 77) `static void boot_entry_free(BootEntry *entry)`
  - `mangle_path` (function, line 102) `static int mangle_path(
                const char *fname,
                unsigned line,
       ...`
  - `parse_path_one` (function, line 141) `static int parse_path_one(
                const char *fname,
                unsigned line,
    ...`
  - `parse_path_strv` (function, line 162) `static int parse_path_strv(
                const char *fname,
                unsigned line,
   ...`
  - `parse_path_many` (function, line 183) `static int parse_path_many(
                const char *fname,
                unsigned line,
   ...`
  - `STRV_FOREACH` (function, line 197) `STRV_FOREACH(i, l)`
  - `parse_tries` (function, line 214) `static int parse_tries(const char *fname, const char **p, unsigned *ret)`
  - `boot_filename_extract_tries` (function, line 246) `int boot_filename_extract_tries(
                const char *fname,
                char **ret_st...`
  - `boot_entry_load_type1` (function, line 315) `static int boot_entry_load_type1(
                FILE *f,
                const char *root,
    ...`
  - `boot_config_load_type1` (function, line 431) `int boot_config_load_type1(
                BootConfig *config,
                FILE *f,
        ...`
  - `boot_config_free` (function, line 461) `void boot_config_free(BootConfig *config)`
  - `boot_loader_read_conf` (function, line 483) `int boot_loader_read_conf(BootConfig *config, FILE *file, const char *path)`
  - `boot_loader_read_conf_path` (function, line 539) `static int boot_loader_read_conf_path(BootConfig *config, const char *root, const char *path)`
  - `boot_entry_compare` (function, line 557) `static int boot_entry_compare(const BootEntry *a, const BootEntry *b)`
  - `config_check_inode_relevant_and_unseen` (function, line 609) `static int config_check_inode_relevant_and_unseen(BootConfig *config, int fd, const char *fname)`
  - `boot_entries_find_type1` (function, line 645) `static int boot_entries_find_type1(
                BootConfig *config,
                const cha...`
  - `FOREACH_ARRAY` (function, line 670) `FOREACH_ARRAY(i, dentries->entries, dentries->n_entries)`
  - `boot_entry_load_unified` (function, line 700) `static int boot_entry_load_unified(
                const char *root,
                const BootE...`
  - `pe_load_headers_and_sections` (function, line 837) `static int pe_load_headers_and_sections(
                int fd,
                const char *path...`
  - `pe_find_profile_section_table` (function, line 867) `static const IMAGE_SECTION_HEADER* pe_find_profile_section_table(
                const PeHeader ...`
  - `trim_cmdline` (function, line 921) `static int trim_cmdline(char **cmdline)`
  - `pe_find_uki_sections` (function, line 952) `static int pe_find_uki_sections(
                int fd,
                const char *path,
      ...`
  - `FOREACH_ELEMENT` (function, line 1001) `FOREACH_ELEMENT(t, table)`
  - `pe_find_addon_sections` (function, line 1037) `static int pe_find_addon_sections(
                int fd,
                const char *path,
    ...`
  - `insert_boot_entry_addon` (function, line 1081) `static int insert_boot_entry_addon(
                BootEntryAddons *addons,
                char...`
  - `boot_entries_find_unified_addons` (function, line 1099) `static int boot_entries_find_unified_addons(
                BootConfig *config,
                ...`
  - `FOREACH_DIRENT` (function, line 1120) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read %s: %m", full))`
  - `boot_entries_find_unified_global_addons` (function, line 1165) `static int boot_entries_find_unified_global_addons(
                BootConfig *config,
         ...`
  - `boot_entries_find_unified_local_addons` (function, line 1185) `static int boot_entries_find_unified_local_addons(
                BootConfig *config,
          ...`
  - `boot_entries_find_unified` (function, line 1203) `static int boot_entries_find_unified(
                BootConfig *config,
                const c...`
  - `FOREACH_DIRENT` (function, line 1222) `FOREACH_DIRENT(de, d, return log_error_errno(errno, "Failed to read %s: %m", full))`
  - `find_nonunique` (function, line 1275) `static bool find_nonunique(const BootEntry *entries, size_t n_entries, bool arr[])`
  - `boot_entries_uniquify` (function, line 1293) `static int boot_entries_uniquify(BootEntry *entries, size_t n_entries)`
  - `boot_config_find` (function, line 1346) `static int boot_config_find(const BootConfig *config, const char *id)`
  - `boot_entries_select_default` (function, line 1367) `static int boot_entries_select_default(const BootConfig *config)`
  - `boot_entries_select_selected` (function, line 1427) `static int boot_entries_select_selected(const BootConfig *config)`
  - `boot_load_efi_entry_pointers` (function, line 1437) `static int boot_load_efi_entry_pointers(BootConfig *config, bool skip_efivars)`
  - `boot_config_select_special_entries` (function, line 1480) `int boot_config_select_special_entries(BootConfig *config, bool skip_efivars)`
  - `boot_config_finalize` (function, line 1495) `int boot_config_finalize(BootConfig *config)`
  - `boot_config_load` (function, line 1507) `int boot_config_load(
                BootConfig *config,
                const char *esp_path,
 ...`
  - `boot_config_load_auto` (function, line 1553) `int boot_config_load_auto(
                BootConfig *config,
                const char *overri...`
  - `boot_config_augment_from_loader` (function, line 1610) `int boot_config_augment_from_loader(
                BootConfig *config,
                char **f...`
  - `STRV_FOREACH` (function, line 1633) `STRV_FOREACH(i, found_by_loader)`
  - `STRV_FOREACH_PAIR` (function, line 1650) `STRV_FOREACH_PAIR(a, b, title_table)
                        if (streq(*a, *i))`
  - `boot_config_find_entry` (function, line 1681) `BootEntry* boot_config_find_entry(BootConfig *config, const char *id)`
  - `boot_entry_file_list` (function, line 1693) `static void boot_entry_file_list(
                const char *field,
                const char *...`
  - `print_addon` (function, line 1719) `static void print_addon(
                BootEntryAddon *addon,
                const char *addon...`
  - `indent_embedded_newlines` (function, line 1727) `static int indent_embedded_newlines(char *cmdline, char **ret_cmdline)`
  - `print_cmdline` (function, line 1746) `static int print_cmdline(const BootEntry *e)`
  - `FOREACH_ARRAY` (function, line 1768) `FOREACH_ARRAY(addon, e->global_addons->items, e->global_addons->n_items)`
  - `FOREACH_ARRAY` (function, line 1774) `FOREACH_ARRAY(addon, e->local_addons.items, e->local_addons.n_items)`
  - `json_addon` (function, line 1794) `static int json_addon(
                BootEntryAddon *addon,
                const char *addon_s...`
  - `json_cmdline` (function, line 1814) `static int json_cmdline(
                const BootEntry *e,
                const char *def_cmdl...`
  - `FOREACH_ARRAY` (function, line 1831) `FOREACH_ARRAY(addon, e->global_addons->items, e->global_addons->n_items)`
  - `FOREACH_ARRAY` (function, line 1839) `FOREACH_ARRAY(addon, e->local_addons.items, e->local_addons.n_items)`
  - `show_boot_entry` (function, line 1856) `int show_boot_entry(
                const BootEntry *e,
                bool show_as_default,
  ...`
  - `boot_entry_to_json` (function, line 1971) `int boot_entry_to_json(const BootConfig *c, size_t i, sd_json_variant **ret)`
  - `show_boot_entries` (function, line 2039) `int show_boot_entries(const BootConfig *config, sd_json_format_flags_t json_format)`
  - `PE_SECTION_SIZE_MAX` (macro, line 951)

## src/shared/bootspec.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BootEntryAddon` (struct, line 23)
  - `BootEntryAddons` (struct, line 28)
  - `BootEntry` (struct, line 33)
  - `BootConfig` (struct, line 72)
  - `boot_config_default_entry` (function, line 108) `static inline const BootEntry* boot_config_default_entry(const BootConfig *config)`
  - `boot_entry_title` (function, line 137) `static inline const char* boot_entry_title(const BootEntry *entry)`
  - `BOOT_ENTRY_INIT` (macro, line 62)
  - `BOOT_CONFIG_NULL` (macro, line 94)

## src/shared/bpf-compat.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bpf_map_create_opts` (struct, line 21)
  - `compat_bpf_map_create` (function, line 35) `static inline int compat_bpf_map_create(
                enum bpf_map_type map_type,
            ...`

## src/shared/bpf-dlopen.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `_printf_` (function, line 64) `_printf_(2,0)
static int bpf_print_func(enum libbpf_print_level level, const char *fmt, va_list ap)`
  - `dlopen_bpf_full` (function, line 78) `int dlopen_bpf_full(int log_level)`
  - `bpf_get_error_translated` (function, line 193) `int bpf_get_error_translated(const void *ptr)`
  - `dlopen_bpf_full` (function, line 212) `int dlopen_bpf_full(int log_level)`
  - `MODERN_LIBBPF` (macro, line 17)
  - `MODERN_LIBBPF` (macro, line 21)

## src/shared/bpf-dlopen.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_bpf` (function, line 55) `static inline int dlopen_bpf(void)`

## src/shared/bpf-link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bpf_can_link_program` (function, line 6) `bool bpf_can_link_program(struct bpf_program *prog)`
  - `bpf_serialize_link` (function, line 21) `int bpf_serialize_link(FILE *f, FDSet *fds, const char *key, struct bpf_link *link)`
  - `bpf_link_free` (function, line 33) `struct bpf_link* bpf_link_free(struct bpf_link *link)`
  - `bpf_ring_buffer_free` (function, line 44) `struct ring_buffer* bpf_ring_buffer_free(struct ring_buffer *rb)`

## src/shared/bpf-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bpf-program.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bpf_program_supported` (function, line 49) `int bpf_program_supported(void)`
  - `bpf_program_free` (function, line 112) `BPFProgram *bpf_program_free(BPFProgram *p)`
  - `bpf_program_get_info_by_fd` (function, line 136) `static int bpf_program_get_info_by_fd(int prog_fd, struct bpf_prog_info *info, uint32_t info_len)`
  - `bpf_program_new` (function, line 150) `int bpf_program_new(uint32_t prog_type, const char *prog_name, BPFProgram **ret)`
  - `bpf_program_new_from_bpffs_path` (function, line 178) `int bpf_program_new_from_bpffs_path(const char *path, BPFProgram **ret)`
  - `bpf_program_add_instructions` (function, line 209) `int bpf_program_add_instructions(BPFProgram *p, const struct bpf_insn *instructions, size_t count)`
  - `bpf_program_load_kernel` (function, line 225) `int bpf_program_load_kernel(BPFProgram *p, char *log_buf, size_t log_size)`
  - `bpf_program_load_from_bpf_fs` (function, line 257) `int bpf_program_load_from_bpf_fs(BPFProgram *p, const char *path)`
  - `bpf_program_cgroup_attach` (function, line 275) `int bpf_program_cgroup_attach(BPFProgram *p, int type, const char *path, uint32_t flags)`
  - `bpf_program_cgroup_detach` (function, line 337) `int bpf_program_cgroup_detach(BPFProgram *p)`
  - `bpf_map_new` (function, line 370) `int bpf_map_new(
                const char *name,
                enum bpf_map_type type,
      ...`
  - `bpf_map_update_element` (function, line 398) `int bpf_map_update_element(int fd, const void *key, void *value)`
  - `bpf_map_lookup_element` (function, line 409) `int bpf_map_lookup_element(int fd, const void *key, void *value)`
  - `bpf_program_pin` (function, line 420) `int bpf_program_pin(int prog_fd, const char *bpffs_path)`
  - `bpf_program_get_id_by_fd` (function, line 430) `int bpf_program_get_id_by_fd(int prog_fd, uint32_t *ret_id)`
  - `bpf_program_serialize_attachment` (function, line 445) `int bpf_program_serialize_attachment(
                FILE *f,
                FDSet *fds,
      ...`
  - `bpf_program_serialize_attachment_set` (function, line 489) `int bpf_program_serialize_attachment_set(FILE *f, FDSet *fds, const char *key, Set *set)`
  - `SET_FOREACH` (function, line 493) `SET_FOREACH(p, set)`
  - `bpf_program_deserialize_attachment` (function, line 502) `int bpf_program_deserialize_attachment(const char *v, FDSet *fds, BPFProgram **bpfp)`
  - `bpf_program_deserialize_attachment_set` (function, line 564) `int bpf_program_deserialize_attachment_set(const char *v, FDSet *fds, Set **bpfsetp)`

## src/shared/bpf-program.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BPFProgram` (struct, line 10)

## src/shared/bridge-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/bridge-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/btrfs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BtrfsForeachIterator` (struct, line 256)
  - `BtrfsStripe` (struct, line 1878)
  - `BtrfsChunk` (struct, line 1883)
  - `BtrfsChunkTree` (struct, line 1893)
  - `nodes` (function, line 34) `* device nodes (that reference drivers) rather than fds to normal
 * files or directories. */

in...`
  - `btrfs_subvol_set_read_only_at` (function, line 52) `int btrfs_subvol_set_read_only_at(int dir_fd, const char *path, bool b)`
  - `btrfs_subvol_get_read_only_fd` (function, line 79) `int btrfs_subvol_get_read_only_fd(int fd)`
  - `btrfs_get_block_device_at` (function, line 97) `int btrfs_get_block_device_at(int dir_fd, const char *path, dev_t *ret)`
  - `btrfs_subvol_get_id_fd` (function, line 164) `int btrfs_subvol_get_id_fd(int fd, uint64_t *ret)`
  - `btrfs_subvol_get_id` (function, line 186) `int btrfs_subvol_get_id(int fd, const char *subvol, uint64_t *ret)`
  - `btrfs_ioctl_search_args_inc` (function, line 199) `static bool btrfs_ioctl_search_args_inc(struct btrfs_ioctl_search_args *args)`
  - `btrfs_ioctl_search_args_set` (function, line 228) `static void btrfs_ioctl_search_args_set(struct btrfs_ioctl_search_args *args, const struct btrfs_...`
  - `btrfs_ioctl_search_args_compare` (function, line 237) `static int btrfs_ioctl_search_args_compare(const struct btrfs_ioctl_search_args *args)`
  - `btrfs_iterate` (function, line 263) `static int btrfs_iterate(BtrfsForeachIterator *i)`
  - `btrfs_subvol_get_info_fd` (function, line 300) `int btrfs_subvol_get_info_fd(int fd, uint64_t subvol_id, BtrfsSubvolInfo *ret)`
  - `btrfs_qgroup_get_quota_fd` (function, line 338) `int btrfs_qgroup_get_quota_fd(int fd, uint64_t qgroupid, BtrfsQuotaInfo *ret)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 392) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `btrfs_log_dev_root` (function, line 452) `int btrfs_log_dev_root(int level, int ret, const char *p)`
  - `btrfs_qgroup_get_quota` (function, line 458) `int btrfs_qgroup_get_quota(const char *path, uint64_t qgroupid, BtrfsQuotaInfo *ret)`
  - `btrfs_subvol_find_subtree_qgroup` (function, line 468) `int btrfs_subvol_find_subtree_qgroup(int fd, uint64_t subvol_id, uint64_t *ret)`
  - `btrfs_subvol_get_subtree_quota_fd` (function, line 530) `int btrfs_subvol_get_subtree_quota_fd(int fd, uint64_t subvol_id, BtrfsQuotaInfo *ret)`
  - `btrfs_subvol_get_subtree_quota` (function, line 551) `int btrfs_subvol_get_subtree_quota(const char *path, uint64_t subvol_id, BtrfsQuotaInfo *ret)`
  - `btrfs_defrag_fd` (function, line 561) `int btrfs_defrag_fd(int fd)`
  - `btrfs_defrag` (function, line 573) `int btrfs_defrag(const char *p)`
  - `btrfs_quota_enable_fd` (function, line 583) `int btrfs_quota_enable_fd(int fd, bool b)`
  - `btrfs_quota_enable` (function, line 600) `int btrfs_quota_enable(const char *path, bool b)`
  - `btrfs_qgroup_set_limit_fd` (function, line 610) `int btrfs_qgroup_set_limit_fd(int fd, uint64_t qgroupid, uint64_t referenced_max)`
  - `btrfs_qgroup_set_limit` (function, line 651) `int btrfs_qgroup_set_limit(const char *path, uint64_t qgroupid, uint64_t referenced_max)`
  - `btrfs_subvol_set_subtree_quota_limit_fd` (function, line 661) `int btrfs_subvol_set_subtree_quota_limit_fd(int fd, uint64_t subvol_id, uint64_t referenced_max)`
  - `btrfs_subvol_set_subtree_quota_limit` (function, line 674) `int btrfs_subvol_set_subtree_quota_limit(const char *path, uint64_t subvol_id, uint64_t reference...`
  - `btrfs_qgroupid_make` (function, line 684) `int btrfs_qgroupid_make(uint64_t level, uint64_t id, uint64_t *ret)`
  - `btrfs_qgroupid_split` (function, line 697) `int btrfs_qgroupid_split(uint64_t qgroupid, uint64_t *level, uint64_t *id)`
  - `qgroup_create_or_destroy` (function, line 709) `static int qgroup_create_or_destroy(int fd, bool b, uint64_t qgroupid)`
  - `btrfs_qgroup_create` (function, line 747) `int btrfs_qgroup_create(int fd, uint64_t qgroupid)`
  - `btrfs_qgroup_destroy` (function, line 751) `int btrfs_qgroup_destroy(int fd, uint64_t qgroupid)`
  - `btrfs_qgroup_destroy_recursive` (function, line 755) `int btrfs_qgroup_destroy_recursive(int fd, uint64_t qgroupid)`
  - `btrfs_quota_scan_start` (function, line 796) `int btrfs_quota_scan_start(int fd)`
  - `btrfs_quota_scan_wait` (function, line 804) `int btrfs_quota_scan_wait(int fd)`
  - `btrfs_quota_scan_ongoing` (function, line 810) `int btrfs_quota_scan_ongoing(int fd)`
  - `qgroup_assign_or_unassign` (function, line 821) `static int qgroup_assign_or_unassign(int fd, bool b, uint64_t child, uint64_t parent)`
  - `btrfs_qgroup_assign` (function, line 856) `int btrfs_qgroup_assign(int fd, uint64_t child, uint64_t parent)`
  - `btrfs_qgroup_unassign` (function, line 860) `int btrfs_qgroup_unassign(int fd, uint64_t child, uint64_t parent)`
  - `subvol_remove_children` (function, line 864) `static int subvol_remove_children(int fd, const char *subvolume, uint64_t subvol_id, BtrfsRemoveF...`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 944) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `btrfs_subvol_remove_at` (function, line 1012) `int btrfs_subvol_remove_at(int dir_fd, const char *path, BtrfsRemoveFlags flags)`
  - `btrfs_qgroup_copy_limits` (function, line 1030) `int btrfs_qgroup_copy_limits(int fd, uint64_t old_qgroupid, uint64_t new_qgroupid)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 1076) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `copy_quota_hierarchy` (function, line 1130) `static int copy_quota_hierarchy(int fd, uint64_t old_subvol_id, uint64_t new_subvol_id)`
  - `copy_subtree_quota_limits` (function, line 1190) `static int copy_subtree_quota_limits(int fd, uint64_t old_subvol, uint64_t new_subvol)`
  - `subvol_snapshot_children` (function, line 1221) `static int subvol_snapshot_children(
                int old_fd,
                int new_fd,
    ...`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 1311) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `btrfs_subvol_snapshot_at_full` (function, line 1410) `int btrfs_subvol_snapshot_at_full(
                int dir_fdf,
                const char *from,...`
  - `btrfs_qgroup_find_parents` (function, line 1522) `int btrfs_qgroup_find_parents(int fd, uint64_t qgroupid, uint64_t **ret)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 1576) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `btrfs_subvol_auto_qgroup_fd` (function, line 1606) `int btrfs_subvol_auto_qgroup_fd(int fd, uint64_t subvol_id, bool insert_intermediary_qgroup)`
  - `btrfs_subvol_auto_qgroup` (function, line 1759) `int btrfs_subvol_auto_qgroup(const char *path, uint64_t subvol_id, bool create_intermediary_qgroup)`
  - `btrfs_subvol_make_default` (function, line 1769) `int btrfs_subvol_make_default(const char *path)`
  - `btrfs_subvol_get_parent` (function, line 1787) `int btrfs_subvol_get_parent(int fd, uint64_t subvol_id, uint64_t *ret)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 1834) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, args)`
  - `btrfs_might_be_subvol` (function, line 1849) `bool btrfs_might_be_subvol(const struct stat *st)`
  - `btrfs_forget_device` (function, line 1859) `int btrfs_forget_device(const char *path)`
  - `btrfs_chunk_free` (function, line 1897) `static BtrfsChunk* btrfs_chunk_free(BtrfsChunk *chunk)`
  - `btrfs_chunk_tree_done` (function, line 1908) `static void btrfs_chunk_tree_done(BtrfsChunkTree *tree)`
  - `btrfs_read_chunk_tree_fd` (function, line 1917) `static int btrfs_read_chunk_tree_fd(int fd, BtrfsChunkTree *ret)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 1952) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, search_args)`
  - `btrfs_find_chunk_from_logical_address` (function, line 2002) `static BtrfsChunk* btrfs_find_chunk_from_logical_address(const BtrfsChunkTree *tree, uint64_t log...`
  - `btrfs_is_nocow_fd` (function, line 2032) `static int btrfs_is_nocow_fd(int fd)`
  - `btrfs_get_file_physical_offset_fd` (function, line 2051) `int btrfs_get_file_physical_offset_fd(int fd, uint64_t *ret)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (function, line 2109) `FOREACH_BTRFS_IOCTL_SEARCH_HEADER(sh, body, search_args)`
  - `FOREACH_BTRFS_IOCTL_SEARCH_HEADER` (macro, line 293)

## src/shared/btrfs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BtrfsSubvolInfo` (struct, line 9)
  - `BtrfsQuotaInfo` (struct, line 20)
  - `btrfs_is_subvol_fd` (function, line 45) `static inline int btrfs_is_subvol_fd(int fd)`
  - `btrfs_is_subvol` (function, line 48) `static inline int btrfs_is_subvol(const char *path)`
  - `btrfs_get_block_device` (function, line 53) `static inline int btrfs_get_block_device(const char *path, dev_t *ret)`
  - `btrfs_get_block_device_fd` (function, line 56) `static inline int btrfs_get_block_device_fd(int fd, dev_t *ret)`
  - `btrfs_subvol_snapshot_at` (function, line 71) `static inline int btrfs_subvol_snapshot_at(int dir_fdf, const char *from, int dir_fdt, const char...`
  - `btrfs_subvol_remove` (function, line 76) `static inline int btrfs_subvol_remove(const char *path, BtrfsRemoveFlags flags)`
  - `btrfs_subvol_set_read_only_fd` (function, line 81) `static inline int btrfs_subvol_set_read_only_fd(int fd, bool b)`
  - `btrfs_subvol_set_read_only` (function, line 84) `static inline int btrfs_subvol_set_read_only(const char *path, bool b)`

## src/shared/bus-get-properties.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_property_get_bool` (function, line 15) `int bus_property_get_bool(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_property_set_bool` (function, line 29) `int bus_property_set_bool(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_property_get_tristate` (function, line 48) `int bus_property_get_tristate(
                sd_bus *bus,
                const char *path,
   ...`
  - `bus_property_get_id128` (function, line 64) `int bus_property_get_id128(
                sd_bus *bus,
                const char *path,
      ...`
  - `bus_property_get_size` (function, line 83) `int bus_property_get_size(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_property_get_long` (function, line 99) `int bus_property_get_long(
                sd_bus *bus,
                const char *path,
       ...`
  - `bus_property_get_ulong` (function, line 112) `int bus_property_get_ulong(
                sd_bus *bus,
                const char *path,
      ...`
  - `bus_property_get_rlimit` (function, line 127) `int bus_property_get_rlimit(
                sd_bus *bus,
                const char *path,
     ...`
  - `bus_property_get_string_set` (function, line 175) `int bus_property_get_string_set(
                sd_bus *bus,
                const char *path,
 ...`
  - `bus_property_get_pidfdid` (function, line 193) `int bus_property_get_pidfdid(
                sd_bus *bus,
                const char *path,
    ...`

## src/shared/bus-get-properties.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `function` (function, line 60) `int function(sd_bus *bus,                                       \
                     const char...`
  - `function` (function, line 75) `int function(sd_bus *bus,                                       \
                     const char...`
  - `bus_property_get_usec` (macro, line 12)
  - `bus_property_set_usec` (macro, line 14)
  - `bus_property_get_int` (macro, line 17)
  - `bus_property_get_unsigned` (macro, line 20)
  - `bus_property_get_size` (macro, line 25)
  - `bus_property_get_long` (macro, line 31)
  - `bus_property_get_ulong` (macro, line 32)
  - `bus_property_get_uid` (macro, line 42)
  - `bus_property_get_gid` (macro, line 45)
  - `bus_property_get_pid` (macro, line 48)
  - `bus_property_get_mode` (macro, line 51)
  - `BUS_DEFINE_PROPERTY_GET_GLOBAL` (macro, line 58)
  - `BUS_DEFINE_PROPERTY_GET2` (macro, line 73)
  - `ident` (macro, line 91)
  - `BUS_DEFINE_PROPERTY_GET` (macro, line 93)
  - `ref` (macro, line 95)
  - `BUS_DEFINE_PROPERTY_GET_REF` (macro, line 97)
  - `BUS_DEFINE_PROPERTY_GET_ENUM` (macro, line 99)
  - `BUS_PROPERTY_DUAL_TIMESTAMP` (macro, line 102)

## src/shared/bus-locator.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_call_method_async` (function, line 93) `int bus_call_method_async(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
 ...`
  - `bus_call_method` (function, line 113) `int bus_call_method(
                sd_bus *bus,
                const BusLocator *locator,
    ...`
  - `bus_get_property` (function, line 133) `int bus_get_property(
                sd_bus *bus,
                const BusLocator *locator,
   ...`
  - `bus_get_property_trivial` (function, line 146) `int bus_get_property_trivial(
                sd_bus *bus,
                const BusLocator *loca...`
  - `bus_get_property_string` (function, line 159) `int bus_get_property_string(
                sd_bus *bus,
                const BusLocator *locat...`
  - `bus_get_property_strv` (function, line 171) `int bus_get_property_strv(
                sd_bus *bus,
                const BusLocator *locator...`
  - `bus_set_property` (function, line 183) `int bus_set_property(
                sd_bus *bus,
                const BusLocator *locator,
   ...`
  - `bus_match_signal` (function, line 202) `int bus_match_signal(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
      ...`
  - `bus_match_signal_async` (function, line 215) `int bus_match_signal_async(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
...`
  - `bus_message_new_method_call` (function, line 229) `int bus_message_new_method_call(
                sd_bus *bus,
                sd_bus_message **re...`

## src/shared/bus-locator.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusLocator` (struct, line 6)

## src/shared/bus-log-control-api.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_log_control_api_register` (function, line 11) `int bus_log_control_api_register(sd_bus *bus)`
  - `bus_property_get_log_level` (function, line 15) `int bus_property_get_log_level(
                sd_bus *bus,
                const char *path,
  ...`
  - `bus_property_set_log_level` (function, line 37) `int bus_property_set_log_level(
                sd_bus *bus,
                const char *path,
  ...`
  - `bus_property_set_log_target` (function, line 68) `int bus_property_set_log_target(
                sd_bus *bus,
                const char *path,
 ...`

## src/shared/bus-log-control-api.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bus-map-properties.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_map_id128` (function, line 10) `int bus_map_id128(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *reterr_error,...`
  - `bus_map_strv_sort` (function, line 23) `int bus_map_strv_sort(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *reterr_er...`
  - `bus_map_job_id` (function, line 37) `int bus_map_job_id(sd_bus *bus, const char *member, sd_bus_message *m, sd_bus_error *reterr_error...`
  - `map_basic` (function, line 45) `static int map_basic(sd_bus_message *m, unsigned flags, void *userdata)`
  - `bus_message_map_all_properties` (function, line 137) `int bus_message_map_all_properties(
                sd_bus_message *m,
                const stru...`
  - `bus_map_all_properties` (function, line 210) `int bus_map_all_properties(
                sd_bus *bus,
                const char *destination,...`

## src/shared/bus-map-properties.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_properties_map` (struct, line 8)

## src/shared/bus-message-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_message_read_id128` (function, line 15) `int bus_message_read_id128(sd_bus_message *m, sd_id128_t *ret)`
  - `bus_message_read_ifindex` (function, line 44) `int bus_message_read_ifindex(sd_bus_message *message, sd_bus_error *reterr_error, int *ret)`
  - `bus_message_read_family` (function, line 64) `int bus_message_read_family(sd_bus_message *message, sd_bus_error *reterr_error, int *ret)`
  - `bus_message_read_in_addr_auto` (function, line 83) `int bus_message_read_in_addr_auto(sd_bus_message *message, sd_bus_error *reterr_error, int *ret_f...`
  - `bus_message_read_dns_one` (function, line 108) `static int bus_message_read_dns_one(
                        sd_bus_message *message,
           ...`
  - `bus_message_read_dns_servers` (function, line 166) `int bus_message_read_dns_servers(
                        sd_bus_message *message,
              ...`
  - `bus_message_append_string_set` (function, line 221) `int bus_message_append_string_set(sd_bus_message *m, const Set *set)`
  - `SET_FOREACH` (function, line 232) `SET_FOREACH(s, set)`
  - `bus_message_dump_string` (function, line 240) `int bus_message_dump_string(sd_bus_message *message)`
  - `bus_message_dump_fd` (function, line 254) `int bus_message_dump_fd(sd_bus_message *message)`

## src/shared/bus-message-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bus-object.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_add_implementation` (function, line 12) `int bus_add_implementation(sd_bus *bus, const BusObjectImplementation *impl, void *userdata)`
  - `find_implementation` (function, line 67) `static const BusObjectImplementation* find_implementation(
                const char *pattern,
 ...`
  - `bus_introspect_implementation` (function, line 85) `static int bus_introspect_implementation(
                BusIntrospect *intro,
                c...`
  - `list_paths` (function, line 105) `static void list_paths(
                FILE *out,
                const BusObjectImplementation*...`
  - `bus_introspect_implementations` (function, line 116) `int bus_introspect_implementations(
                FILE *out,
                const char *patter...`

## src/shared/bus-object.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusObjectVtablePair` (struct, line 6)
  - `BusObjectImplementation` (struct, line 11)
  - `BUS_VTABLES` (macro, line 20)
  - `BUS_FALLBACK_VTABLES` (macro, line 22)
  - `BUS_IMPLEMENTATIONS` (macro, line 23)

## src/shared/bus-polkit.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `AsyncPolkitQueryAction` (struct, line 178)
  - `AsyncPolkitQuery` (struct, line 197)
  - `bus_message_check_good_user` (function, line 19) `static int bus_message_check_good_user(sd_bus_message *m, uid_t good_user)`
  - `bus_message_append_strv_key_value` (function, line 45) `static int bus_message_append_strv_key_value(sd_bus_message *m, const char **l)`
  - `STRV_FOREACH_PAIR` (function, line 53) `STRV_FOREACH_PAIR(k, v, l)`
  - `bus_message_new_polkit_auth_call_for_bus` (function, line 62) `static int bus_message_new_polkit_auth_call_for_bus(
                sd_bus_message *m,
         ...`
  - `bus_test_polkit` (function, line 108) `int bus_test_polkit(
                sd_bus_message *call,
                const char *action,
  ...`
  - `async_polkit_query_action_free` (function, line 184) `static AsyncPolkitQueryAction* async_polkit_query_action_free(AsyncPolkitQueryAction *a)`
  - `async_polkit_query_free` (function, line 216) `static AsyncPolkitQuery* async_polkit_query_free(AsyncPolkitQuery *q)`
  - `async_polkit_defer` (function, line 257) `static int async_polkit_defer(sd_event_source *s, void *userdata)`
  - `async_polkit_read_reply` (function, line 269) `static int async_polkit_read_reply(sd_bus_message *reply, AsyncPolkitQuery *q)`
  - `async_polkit_process_reply` (function, line 335) `static int async_polkit_process_reply(sd_bus_message *reply, AsyncPolkitQuery *q)`
  - `async_polkit_callback` (function, line 392) `static int async_polkit_callback(sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error)`
  - `async_polkit_query_have_action` (function, line 410) `static bool async_polkit_query_have_action(
                AsyncPolkitQuery *q,
                ...`
  - `async_polkit_query_check_action` (function, line 425) `static int async_polkit_query_check_action(
                AsyncPolkitQuery *q,
                ...`
  - `bus_verify_polkit_async` (function, line 492) `*     bus_verify_polkit_async() again.
 * 8.  bus_verify_polkit_async() checks the registry for a...`
  - `varlink_check_good_user` (function, line 637) `static int varlink_check_good_user(sd_varlink *link, uid_t good_user)`
  - `varlink_check_peer_privilege` (function, line 653) `static int varlink_check_peer_privilege(sd_varlink *link)`
  - `bus_message_new_polkit_auth_call_for_varlink` (function, line 670) `static int bus_message_new_polkit_auth_call_for_varlink(
                sd_bus *bus,
           ...`
  - `varlink_allow_interactive_authentication` (function, line 729) `static bool varlink_allow_interactive_authentication(sd_varlink *link)`
  - `varlink_verify_polkit_async_full` (function, line 757) `int varlink_verify_polkit_async_full(
                sd_varlink *link,
                sd_bus *b...`
  - `varlink_has_polkit_action` (function, line 879) `bool varlink_has_polkit_action(sd_varlink *link, const char *action, const char **details, Hashma...`

## src/shared/bus-polkit.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_verify_polkit_async` (function, line 20) `static inline int bus_verify_polkit_async(sd_bus_message *call, const char *action, const char **...`
  - `varlink_verify_polkit_async` (function, line 25) `static inline int varlink_verify_polkit_async(sd_varlink *link, sd_bus *bus, const char *action, ...`
  - `VARLINK_DISPATCH_POLKIT_FIELD` (macro, line 32)
  - `VARLINK_DEFINE_POLKIT_INPUT` (macro, line 42)

## src/shared/bus-print-properties.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_property_is_timestamp` (function, line 18) `bool bus_property_is_timestamp(const char *name)`
  - `bus_print_property_value` (function, line 26) `int bus_print_property_value(const char *name, const char *expected_value, BusPrintPropertyFlags ...`
  - `bus_print_property_valuef` (function, line 43) `int bus_print_property_valuef(const char *name, const char *expected_value, BusPrintPropertyFlags...`
  - `bus_print_property` (function, line 60) `static int bus_print_property(const char *name, const char *expected_value, sd_bus_message *m, Bu...`
  - `bus_message_print_all_properties` (function, line 342) `int bus_message_print_all_properties(
                sd_bus_message *m,
                bus_mess...`
  - `bus_print_all_properties` (function, line 425) `int bus_print_all_properties(
                sd_bus *bus,
                const char *dest,
    ...`

## src/shared/bus-print-properties.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bus-unit-procs.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CGroupInfo` (struct, line 20)
  - `add_cgroup` (function, line 32) `static int add_cgroup(Hashmap *cgroups, const char *path, bool is_const, struct CGroupInfo **ret)`
  - `add_process` (function, line 95) `static int add_process(
                Hashmap *cgroups,
                const char *path,
     ...`
  - `remove_cgroup` (function, line 115) `static void remove_cgroup(Hashmap *cgroups, struct CGroupInfo *cg)`
  - `cgroup_info_compare_func` (function, line 135) `static int cgroup_info_compare_func(struct CGroupInfo * const *a, struct CGroupInfo * const *b)`
  - `dump_processes` (function, line 139) `static int dump_processes(
                Hashmap *cgroups,
                const char *cgroup_p...`
  - `dump_extra_processes` (function, line 253) `static int dump_extra_processes(
                Hashmap *cgroups,
                const char *pr...`
  - `HASHMAP_FOREACH` (function, line 268) `HASHMAP_FOREACH(cg, cgroups)`
  - `HASHMAP_FOREACH_KEY` (function, line 285) `HASHMAP_FOREACH_KEY(name, pidp, cg->pids)`
  - `unit_show_processes` (function, line 327) `int unit_show_processes(
                sd_bus *bus,
                const char *unit,
         ...`

## src/shared/bus-unit-procs.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bus-unit-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusProperty` (struct, line 2373)
  - `UnitFreezer` (struct, line 3111)
  - `bus_parse_unit_info` (function, line 52) `int bus_parse_unit_info(sd_bus_message *message, UnitInfo *u)`
  - `warn_deprecated` (function, line 73) `static int warn_deprecated(_unused_ sd_bus_message *m, const char *field, const char *eq)`
  - `parse_log_error` (function, line 78) `static int parse_log_error(int error, const char *field, const char *eq)`
  - `bus_append_string` (function, line 152) `static int bus_append_string(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_strv_full` (function, line 162) `static int bus_append_strv_full(sd_bus_message *m, const char *field, const char *eq, const char ...`
  - `bus_append_strv` (function, line 213) `static int bus_append_strv(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_strv_cunescape` (function, line 217) `static int bus_append_strv_cunescape(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_strv_colon` (function, line 221) `static int bus_append_strv_colon(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_byte_array` (function, line 226) `static int bus_append_byte_array(sd_bus_message *m, const char *field, const void *buf, size_t n)`
  - `bus_append_parse_sec_rename` (function, line 256) `static int bus_append_parse_sec_rename(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_sec_rename_infinity` (function, line 278) `static int bus_append_parse_sec_rename_infinity(sd_bus_message *m, const char *field, const char ...`
  - `bus_append_parse_size` (function, line 282) `static int bus_append_parse_size(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_permyriad` (function, line 297) `static int bus_append_parse_permyriad(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_cpu_set` (function, line 312) `static int bus_append_parse_cpu_set(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_delegate` (function, line 329) `static int bus_append_parse_delegate(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_resource_limit` (function, line 343) `static int bus_append_parse_resource_limit(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_cpu_quota` (function, line 381) `static int bus_append_parse_cpu_quota(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_device_allow` (function, line 403) `static int bus_append_parse_device_allow(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_try_append_parse_cgroup_io_limit` (function, line 429) `static int bus_try_append_parse_cgroup_io_limit(sd_bus_message *m, const char *field, const char ...`
  - `bus_append_parse_io_device_weight` (function, line 464) `static int bus_append_parse_io_device_weight(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_parse_io_device_latency` (function, line 492) `static int bus_append_parse_io_device_latency(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_bpf_program` (function, line 521) `static int bus_append_bpf_program(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_socket_filter` (function, line 541) `static int bus_append_socket_filter(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_exec_command` (function, line 563) `static int bus_append_exec_command(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_open_file` (function, line 734) `static int bus_append_open_file(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_ip_address_access` (function, line 751) `static int bus_append_ip_address_access(sd_bus_message *m, int family, const union in_addr_union ...`
  - `bus_append_parse_ip_address_filter` (function, line 776) `static int bus_append_parse_ip_address_filter(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_ip_filter_path` (function, line 904) `static int bus_append_ip_filter_path(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_nft_set` (function, line 909) `static int bus_append_nft_set(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_environment_files` (function, line 998) `static int bus_append_environment_files(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_set_credential` (function, line 1005) `static int bus_append_set_credential(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_load_credential` (function, line 1084) `static int bus_append_load_credential(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_import_credential` (function, line 1128) `static int bus_append_import_credential(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_refresh_on_reload` (function, line 1174) `static int bus_append_refresh_on_reload(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_log_extra_fields` (function, line 1224) `static int bus_append_log_extra_fields(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_log_filter_patterns` (function, line 1262) `static int bus_append_log_filter_patterns(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_standard_inputs` (function, line 1269) `static int bus_append_standard_inputs(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_standard_input_text` (function, line 1293) `static int bus_append_standard_input_text(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_standard_input_data` (function, line 1311) `static int bus_append_standard_input_data(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_try_append_resource_limit` (function, line 1323) `static int bus_try_append_resource_limit(sd_bus_message *m, const char *field, const char *eq)`
  - `dump_resource_limits` (function, line 1351) `static void dump_resource_limits(void)`
  - `bus_append_string_with_ignore` (function, line 1355) `static int bus_append_string_with_ignore(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_capabilities` (function, line 1372) `static int bus_append_capabilities(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_cpu_affinity` (function, line 1396) `static int bus_append_cpu_affinity(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_numa_mask` (function, line 1409) `static int bus_append_numa_mask(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_filter_list` (function, line 1432) `static int bus_append_filter_list(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_namespace_list` (function, line 1499) `static int bus_append_namespace_list(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_bind_paths` (function, line 1534) `static int bus_append_bind_paths(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_temporary_file_system` (function, line 1620) `static int bus_append_temporary_file_system(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_root_hash` (function, line 1675) `static int bus_append_root_hash(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_root_hash_signature` (function, line 1694) `static int bus_append_root_hash_signature(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_root_image_options` (function, line 1717) `static int bus_append_root_image_options(sd_bus_message *m, const char *field, const char *eq)`
  - `STRV_FOREACH_PAIR` (function, line 1742) `STRV_FOREACH_PAIR(first, second, l)`
  - `bus_append_mount_images` (function, line 1765) `static int bus_append_mount_images(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_extension_images` (function, line 1871) `static int bus_append_extension_images(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_directory` (function, line 1973) `static int bus_append_directory(sd_bus_message *m, const char *field, const char *eq)`
  - `STRV_FOREACH_PAIR` (function, line 2081) `STRV_FOREACH_PAIR(source, destination, symlinks)`
  - `STRV_FOREACH_PAIR` (function, line 2087) `STRV_FOREACH_PAIR(source, destination, symlinks_ro)`
  - `STRV_FOREACH` (function, line 2093) `STRV_FOREACH(source, sources_ro)`
  - `bus_append_quota_directory` (function, line 2115) `static int bus_append_quota_directory(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_protect_hostname` (function, line 2140) `static int bus_append_protect_hostname(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_boolean_or_ex_string` (function, line 2169) `static int bus_append_boolean_or_ex_string(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_paths` (function, line 2191) `static int bus_append_paths(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_exit_status` (function, line 2196) `static int bus_append_exit_status(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_action_exit_status` (function, line 2272) `static int bus_append_action_exit_status(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_listen` (function, line 2292) `static int bus_append_listen(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_timers_monotonic` (function, line 2299) `static int bus_append_timers_monotonic(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_timers_calendar` (function, line 2318) `static int bus_append_timers_calendar(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_timeout_sec` (function, line 2323) `static int bus_append_timeout_sec(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_try_append_condition` (function, line 2333) `static int bus_try_append_condition(sd_bus_message *m, const char *field, const char *eq)`
  - `dump_conditions` (function, line 2360) `static void dump_conditions(void)`
  - `bus_try_append_unit_dependency` (function, line 2365) `static int bus_try_append_unit_dependency(sd_bus_message *m, const char *field, const char *eq)`
  - `bus_append_unit_property_assignment` (function, line 2922) `int bus_append_unit_property_assignment(sd_bus_message *m, UnitType t, const char *assignment)`
  - `bus_append_unit_property_assignment_many` (function, line 2958) `int bus_append_unit_property_assignment_many(sd_bus_message *m, UnitType t, char * const *l)`
  - `STRV_FOREACH` (function, line 2963) `STRV_FOREACH(i, l)`
  - `bus_dump_transient_settings` (function, line 2972) `void bus_dump_transient_settings(UnitType t)`
  - `bus_append_scope_pidref` (function, line 2992) `int bus_append_scope_pidref(sd_bus_message *m, const PidRef *pidref, bool allow_pidfd)`
  - `bus_deserialize_and_dump_unit_file_changes` (function, line 3008) `int bus_deserialize_and_dump_unit_file_changes(sd_bus_message *m, bool quiet)`
  - `unit_load_state` (function, line 3048) `int unit_load_state(sd_bus *bus, const char *name, char **ret)`
  - `unit_info_compare` (function, line 3074) `int unit_info_compare(const UnitInfo *a, const UnitInfo *b)`
  - `bus_service_manager_reload` (function, line 3091) `int bus_service_manager_reload(sd_bus *bus)`
  - `unit_freezer_free` (function, line 3118) `UnitFreezer* unit_freezer_free(UnitFreezer *f)`
  - `unit_freezer_new` (function, line 3128) `int unit_freezer_new(const char *name, UnitFreezer **ret)`
  - `unit_freezer_action` (function, line 3155) `static int unit_freezer_action(UnitFreezer *f, bool freeze)`
  - `unit_freezer_freeze` (function, line 3187) `int unit_freezer_freeze(UnitFreezer *f)`
  - `unit_freezer_thaw` (function, line 3191) `int unit_freezer_thaw(UnitFreezer *f)`
  - `exec_directory_flags_from_string` (function, line 3195) `ExecDirectoryFlags exec_directory_flags_from_string(const char *s)`
  - `DEFINE_BUS_APPEND_PARSE_PTR` (macro, line 89)
  - `DEFINE_BUS_APPEND_PARSE` (macro, line 109)
  - `bus_append_trivial_array` (macro, line 893)
  - `FREEZE_BUS_CALL_TIMEOUT` (macro, line 3117)

## src/shared/bus-unit-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `UnitInfo` (struct, line 16)

## src/shared/bus-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `name_owner_change_callback` (function, line 38) `static int name_owner_change_callback(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `bus_log_address_error` (function, line 49) `int bus_log_address_error(int r, BusTransport transport)`
  - `bus_log_connect_full` (function, line 57) `int bus_log_connect_full(int log_level, int r, BusTransport transport, RuntimeScope scope)`
  - `bus_log_connect_error` (function, line 67) `int bus_log_connect_error(int r, BusTransport transport, RuntimeScope scope)`
  - `bus_async_unregister_and_exit` (function, line 71) `int bus_async_unregister_and_exit(sd_event *e, sd_bus *bus, const char *name)`
  - `idle_allowed` (function, line 110) `static bool idle_allowed(void)`
  - `bus_event_loop_with_idle` (function, line 123) `int bus_event_loop_with_idle(
                sd_event *e,
                sd_bus *bus,
         ...`
  - `bus_name_has_owner` (function, line 180) `int bus_name_has_owner(sd_bus *bus, const char *name, sd_bus_error *reterr_error)`
  - `bus_error_is_unknown_service` (function, line 206) `bool bus_error_is_unknown_service(const sd_bus_error *error)`
  - `bus_error_is_connection` (function, line 213) `bool bus_error_is_connection(const sd_bus_error *error)`
  - `bus_check_peercred` (function, line 220) `int bus_check_peercred(sd_bus *bus)`
  - `bus_connect_system_systemd` (function, line 240) `int bus_connect_system_systemd(sd_bus **ret)`
  - `bus_connect_user_systemd` (function, line 266) `int bus_connect_user_systemd(sd_bus **ret)`
  - `pin_capsule_socket` (function, line 302) `static int pin_capsule_socket(const char *capsule, const char *suffix, uid_t *ret_uid, gid_t *ret...`
  - `bus_set_address_capsule` (function, line 331) `static int bus_set_address_capsule(sd_bus *bus, const char *capsule, const char *suffix, int *ret...`
  - `bus_set_address_capsule_bus` (function, line 367) `int bus_set_address_capsule_bus(sd_bus *bus, const char *capsule, int *ret_pin_fd)`
  - `bus_connect_capsule_systemd` (function, line 371) `int bus_connect_capsule_systemd(const char *capsule, sd_bus **ret)`
  - `bus_connect_capsule_bus` (function, line 395) `int bus_connect_capsule_bus(const char *capsule, sd_bus **ret)`
  - `bus_connect_transport` (function, line 423) `int bus_connect_transport(
                BusTransport transport,
                const char *ho...`
  - `bus_connect_transport_systemd` (function, line 504) `int bus_connect_transport_systemd(
                BusTransport transport,
                const ...`
  - `bus_track_add_name_many` (function, line 699) `int bus_track_add_name_many(sd_bus_track *t, char * const *l)`
  - `bus_track_to_strv` (function, line 711) `int bus_track_to_strv(sd_bus_track *t, char ***ret)`
  - `bus_open_system_watch_bind_with_description` (function, line 732) `int bus_open_system_watch_bind_with_description(sd_bus **ret, const char *description)`
  - `bus_reply_pair_array` (function, line 785) `int bus_reply_pair_array(sd_bus_message *m, char * const *l)`
  - `STRV_FOREACH_PAIR` (function, line 802) `STRV_FOREACH_PAIR(k, v, l)`
  - `method_dump_memory_state_by_fd` (function, line 815) `static int method_dump_memory_state_by_fd(sd_bus_message *message, void *userdata, sd_bus_error *...`
  - `dummy_install_callback` (function, line 851) `static int dummy_install_callback(sd_bus_message *message, void *userdata, sd_bus_error *reterr_e...`
  - `bus_register_malloc_status` (function, line 854) `int bus_register_malloc_status(sd_bus *bus, const char *destination)`
  - `bus_creds_get_pidref` (function, line 874) `int bus_creds_get_pidref(
                sd_bus_creds *c,
                PidRef *ret)`
  - `bus_query_sender_pidref` (function, line 901) `int bus_query_sender_pidref(
                sd_bus_message *m,
                PidRef *ret)`
  - `bus_get_instance_id` (function, line 918) `int bus_get_instance_id(sd_bus *bus, sd_id128_t *ret)`

## src/shared/bus-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_open_system_watch_bind` (function, line 61) `static inline int bus_open_system_watch_bind(sd_bus **ret)`
  - `bus_log_parse_error` (macro, line 44)
  - `bus_log_parse_error_debug` (macro, line 47)
  - `bus_log_create_error` (macro, line 50)

## src/shared/bus-wait-for-jobs.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusWaitForJobs` (struct, line 17)
  - `bus_wait_for_jobs_free` (function, line 30) `BusWaitForJobs* bus_wait_for_jobs_free(BusWaitForJobs *d)`
  - `match_disconnected` (function, line 47) `static int match_disconnected(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `match_job_removed` (function, line 56) `static int match_job_removed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `bus_wait_for_jobs_new` (function, line 80) `int bus_wait_for_jobs_new(sd_bus *bus, BusWaitForJobs **ret)`
  - `bus_process_wait` (function, line 124) `static int bus_process_wait(sd_bus *bus)`
  - `bus_job_get_service_result` (function, line 140) `static int bus_job_get_service_result(BusWaitForJobs *d, char **ret)`
  - `log_job_error_with_service_result` (function, line 163) `static int log_job_error_with_service_result(
                const char* service,
              ...`
  - `check_wait_response` (function, line 234) `static int check_wait_response(BusWaitForJobs *d, WaitJobsFlags flags, const char* const* extra_a...`
  - `bus_wait_for_jobs` (function, line 296) `int bus_wait_for_jobs(BusWaitForJobs *d, WaitJobsFlags flags, const char* const* extra_args)`
  - `bus_wait_for_jobs_add` (function, line 324) `int bus_wait_for_jobs_add(BusWaitForJobs *d, const char *path)`
  - `bus_wait_for_jobs_one` (function, line 330) `int bus_wait_for_jobs_one(BusWaitForJobs *d, const char *path, WaitJobsFlags flags, const char* c...`

## src/shared/bus-wait-for-jobs.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/bus-wait-for-units.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `WaitForItem` (struct, line 14)
  - `BusWaitForUnits` (struct, line 33)
  - `wait_for_item_free` (function, line 42) `static WaitForItem* wait_for_item_free(WaitForItem *item)`
  - `call_unit_callback_and_wait` (function, line 80) `static void call_unit_callback_and_wait(BusWaitForUnits *d, WaitForItem *item, bool good)`
  - `bus_wait_for_units_clear` (function, line 87) `static void bus_wait_for_units_clear(BusWaitForUnits *d)`
  - `match_disconnected` (function, line 101) `static int match_disconnected(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `bus_wait_for_units_new` (function, line 114) `int bus_wait_for_units_new(sd_bus *bus, BusWaitForUnits **ret)`
  - `bus_wait_for_units_free` (function, line 145) `BusWaitForUnits* bus_wait_for_units_free(BusWaitForUnits *d)`
  - `bus_wait_for_units_is_ready` (function, line 156) `static bool bus_wait_for_units_is_ready(BusWaitForUnits *d)`
  - `bus_wait_for_units_check_ready` (function, line 165) `static void bus_wait_for_units_check_ready(BusWaitForUnits *d)`
  - `wait_for_item_check_ready` (function, line 174) `static void wait_for_item_check_ready(WaitForItem *item)`
  - `wait_for_item_parse_properties` (function, line 207) `static int wait_for_item_parse_properties(WaitForItem *item, sd_bus_message *m)`
  - `on_properties_changed` (function, line 230) `static int on_properties_changed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `on_get_all_properties` (function, line 251) `static int on_get_all_properties(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `bus_wait_for_units_add_unit` (function, line 278) `int bus_wait_for_units_add_unit(
                BusWaitForUnits *d,
                const char *...`
  - `bus_wait_for_units_run` (function, line 367) `int bus_wait_for_units_run(BusWaitForUnits *d)`
  - `bus_wait_for_units_state` (function, line 388) `BusWaitForUnitsState bus_wait_for_units_state(BusWaitForUnits *d)`

## src/shared/bus-wait-for-units.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/calendarspec.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chain_free` (function, line 30) `static CalendarComponent* chain_free(CalendarComponent *c)`
  - `calendar_spec_free` (function, line 40) `CalendarSpec* calendar_spec_free(CalendarSpec *c)`
  - `component_compare` (function, line 56) `static int component_compare(CalendarComponent * const *a, CalendarComponent * const *b)`
  - `normalize_chain` (function, line 70) `static void normalize_chain(CalendarComponent **c)`
  - `fix_year` (function, line 120) `static void fix_year(CalendarComponent *c)`
  - `calendar_spec_normalize` (function, line 140) `static void calendar_spec_normalize(CalendarSpec *c)`
  - `chain_valid` (function, line 164) `static bool chain_valid(CalendarComponent *c, int from, int to, bool end_of_month)`
  - `calendar_spec_valid` (function, line 207) `_pure_ bool calendar_spec_valid(CalendarSpec *c)`
  - `format_weekdays` (function, line 234) `static void format_weekdays(FILE *f, const CalendarSpec *c)`
  - `chain_is_star` (function, line 283) `static bool chain_is_star(const CalendarComponent *c, bool usec)`
  - `_format_chain` (function, line 295) `static void _format_chain(FILE *f, int space, const CalendarComponent *c, bool start, bool usec)`
  - `format_chain` (function, line 327) `static void format_chain(FILE *f, int space, const CalendarComponent *c, bool usec)`
  - `calendar_spec_to_string` (function, line 331) `int calendar_spec_to_string(const CalendarSpec *c, char **ret)`
  - `parse_weekdays` (function, line 380) `static int parse_weekdays(const char **p, CalendarSpec *c)`
  - `parse_one_number` (function, line 485) `static int parse_one_number(const char *p, const char **e, unsigned long *ret)`
  - `parse_component_decimal` (function, line 501) `static int parse_component_decimal(const char **p, bool usec, int *res)`
  - `const_chain` (function, line 543) `static int const_chain(int value, CalendarComponent **c)`
  - `calendarspec_from_time_t` (function, line 564) `static int calendarspec_from_time_t(CalendarSpec *c, time_t time)`
  - `prepend_component` (function, line 615) `static int prepend_component(const char **p, bool usec, unsigned nesting, CalendarComponent **c)`
  - `parse_chain` (function, line 684) `static int parse_chain(const char **p, bool usec, CalendarComponent **c)`
  - `parse_date` (function, line 716) `static int parse_date(const char **p, CalendarSpec *c)`
  - `parse_calendar_time` (function, line 799) `static int parse_calendar_time(const char **p, CalendarSpec *c)`
  - `calendar_spec_from_string` (function, line 867) `int calendar_spec_from_string(const char *p, CalendarSpec **ret)`
  - `find_end_of_month` (function, line 1093) `static int find_end_of_month(const struct tm *tm, bool utc, int day)`
  - `find_matching_component` (function, line 1106) `static int find_matching_component(
                const CalendarSpec *spec,
                con...`
  - `tm_within_bounds` (function, line 1170) `static int tm_within_bounds(struct tm *tm, bool utc)`
  - `matches_weekday` (function, line 1217) `static bool matches_weekday(int weekdays_bits, const struct tm *tm, bool utc)`
  - `tm_compare` (function, line 1232) `static int tm_compare(const struct tm *t1, const struct tm *t2)`
  - `find_next` (function, line 1265) `static int find_next(const CalendarSpec *spec, struct tm *tm, usec_t *usec)`
  - `calendar_spec_next_usec_impl` (function, line 1398) `static int calendar_spec_next_usec_impl(const CalendarSpec *spec, usec_t usec, usec_t *ret_next)`
  - `calendar_spec_next_usec` (function, line 1429) `int calendar_spec_next_usec(const CalendarSpec *spec, usec_t usec, usec_t *ret_next)`
  - `BITS_WEEKDAYS` (macro, line 17)
  - `MIN_YEAR` (macro, line 19)
  - `MAX_YEAR` (macro, line 20)
  - `CALENDARSPEC_COMPONENTS_MAX` (macro, line 26)
  - `MAX_CALENDAR_ITERATIONS` (macro, line 1264)

## src/shared/calendarspec.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CalendarComponent` (struct, line 9)
  - `CalendarSpec` (struct, line 17)

## src/shared/cgroup-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `access_callback_data` (struct, line 245)
  - `cg_weight_parse` (function, line 24) `int cg_weight_parse(const char *s, uint64_t *ret)`
  - `cg_cpu_weight_parse` (function, line 47) `int cg_cpu_weight_parse(const char *s, uint64_t *ret)`
  - `trim_cb` (function, line 57) `static int trim_cb(
                RecurseDirEvent event,
                const char *path,
    ...`
  - `cg_trim` (function, line 76) `int cg_trim(const char *path, bool delete_root)`
  - `cg_create` (function, line 114) `int cg_create(const char *path)`
  - `cg_attach` (function, line 134) `int cg_attach(const char *path, pid_t pid)`
  - `cg_fd_attach` (function, line 161) `int cg_fd_attach(int fd, pid_t pid)`
  - `cg_create_and_attach` (function, line 175) `int cg_create_and_attach(const char *path, pid_t pid)`
  - `cg_set_access` (function, line 193) `int cg_set_access(
                const char *path,
                uid_t uid,
                g...`
  - `FOREACH_ELEMENT` (function, line 228) `FOREACH_ELEMENT(i, attributes)`
  - `access_callback` (function, line 250) `static int access_callback(
                RecurseDirEvent event,
                const char *pa...`
  - `cg_set_access_recursive` (function, line 273) `int cg_set_access_recursive(
                const char *path,
                uid_t uid,
       ...`
  - `cg_migrate` (function, line 318) `int cg_migrate(
                const char *from,
                const char *to,
               ...`
  - `cg_enable` (function, line 378) `int cg_enable(
                CGroupMask supported,
                CGroupMask mask,
           ...`
  - `cg_has_legacy` (function, line 466) `int cg_has_legacy(void)`

## src/shared/cgroup-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/cgroup-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `show_pid_array` (function, line 32) `static void show_pid_array(
                pid_t pids[],
                size_t n_pids,
        ...`
  - `show_cgroup_one_by_path` (function, line 81) `static int show_cgroup_one_by_path(
                const char *path,
                const char ...`
  - `show_cgroup_name` (function, line 131) `static int show_cgroup_name(
                const char *path,
                const char *prefix...`
  - `NULSTR_FOREACH` (function, line 186) `NULSTR_FOREACH(xa, nl)`
  - `show_cgroup_by_path` (function, line 219) `int show_cgroup_by_path(
                const char *path,
                const char *prefix,
  ...`
  - `show_cgroup` (function, line 299) `int show_cgroup(const char *path,
                const char *prefix,
                size_t n_co...`
  - `show_extra_pids` (function, line 316) `static int show_extra_pids(
                const char *path,
                const char *prefix,...`
  - `show_cgroup_and_extra` (function, line 360) `int show_cgroup_and_extra(
                const char *path,
                const char *prefix,
...`
  - `show_cgroup_get_unit_path_and_warn` (function, line 379) `int show_cgroup_get_unit_path_and_warn(
                sd_bus *bus,
                const char *...`
  - `show_cgroup_get_path_and_warn` (function, line 407) `int show_cgroup_get_path_and_warn(
                const char *machine,
                const cha...`

## src/shared/cgroup-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/chown-recursive.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `chown_one` (function, line 15) `static int chown_one(
                int fd,
                const struct stat *st,
            ...`
  - `FOREACH_STRING` (function, line 29) `FOREACH_STRING(n, "system.posix_acl_access", "system.posix_acl_default")`
  - `chown_recursive_internal` (function, line 41) `static int chown_recursive_internal(
                int fd,
                const struct stat *s...`
  - `FOREACH_DIRENT_ALL` (function, line 61) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `path_chown_recursive` (function, line 106) `int path_chown_recursive(
                const char *path,
                uid_t uid,
          ...`
  - `fd_chown_recursive` (function, line 138) `int fd_chown_recursive(
                int fd,
                uid_t uid,
                gid_t ...`

## src/shared/chown-recursive.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/clean-ipc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_uid_gid` (function, line 22) `static bool match_uid_gid(uid_t subject_uid, gid_t subject_gid, uid_t delete_uid, gid_t delete_gid)`
  - `clean_sysvipc_shm` (function, line 33) `static int clean_sysvipc_shm(uid_t delete_uid, gid_t delete_gid, bool rm)`
  - `clean_sysvipc_sem` (function, line 97) `static int clean_sysvipc_sem(uid_t delete_uid, gid_t delete_gid, bool rm)`
  - `clean_sysvipc_msg` (function, line 156) `static int clean_sysvipc_msg(uid_t delete_uid, gid_t delete_gid, bool rm)`
  - `clean_posix_shm_internal` (function, line 216) `static int clean_posix_shm_internal(const char *dirname, DIR *dir, uid_t uid, gid_t gid, bool rm)`
  - `FOREACH_DIRENT_ALL` (function, line 221) `FOREACH_DIRENT_ALL(de, dir, goto fail)`
  - `clean_posix_shm` (function, line 296) `static int clean_posix_shm(uid_t uid, gid_t gid, bool rm)`
  - `clean_posix_mq` (function, line 310) `static int clean_posix_mq(uid_t uid, gid_t gid, bool rm)`
  - `FOREACH_DIRENT_ALL` (function, line 322) `FOREACH_DIRENT_ALL(de, dir, goto fail)`
  - `clean_ipc_internal` (function, line 368) `int clean_ipc_internal(uid_t uid, gid_t gid, bool rm)`
  - `clean_ipc_by_uid` (function, line 441) `int clean_ipc_by_uid(uid_t uid)`
  - `clean_ipc_by_gid` (function, line 445) `int clean_ipc_by_gid(gid_t gid)`

## src/shared/clean-ipc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `search_ipc` (function, line 13) `static inline int search_ipc(uid_t uid, gid_t gid)`

## src/shared/clock-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `clock_is_localtime` (function, line 12) `int clock_is_localtime(const char *adjtime_path)`
  - `clock_set_timezone` (function, line 52) `int clock_set_timezone(int *ret_minutesdelta)`

## src/shared/clock-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EPOCH_CLOCK_FILE` (macro, line 6)
  - `TIMESYNCD_CLOCK_FILE_DIR` (macro, line 8)
  - `TIMESYNCD_CLOCK_FILE` (macro, line 9)

## src/shared/color-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `rgb_to_hsv` (function, line 6) `void rgb_to_hsv(double r, double g, double b,
                double *ret_h, double *ret_s, doubl...`
  - `hsv_to_rgb` (function, line 46) `void hsv_to_rgb(double h, double s, double v,
                uint8_t* ret_r, uint8_t *ret_g, uin...`

## src/shared/color-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/common-signal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sigrtmin18_handler` (function, line 16) `int sigrtmin18_handler(sd_event_source *s, const struct signalfd_siginfo *si, void *userdata)`

## src/shared/common-signal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sigrtmin18_info` (struct, line 58)

## src/shared/compare-operator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_compare_operator` (function, line 7) `CompareOperator parse_compare_operator(const char **s, CompareOperatorParseFlags flags)`
  - `FOREACH_ELEMENT` (function, line 43) `FOREACH_ELEMENT(i, table)`
  - `test_order` (function, line 62) `int test_order(int k, CompareOperator op)`
  - `version_or_fnmatch_compare` (function, line 89) `int version_or_fnmatch_compare(
                CompareOperator op,
                const char *a...`

## src/shared/compare-operator.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `COMPARE_OPERATOR_IS_STRING` (function, line 38) `static inline bool COMPARE_OPERATOR_IS_STRING(CompareOperator c)`
  - `COMPARE_OPERATOR_IS_FNMATCH` (function, line 42) `static inline bool COMPARE_OPERATOR_IS_FNMATCH(CompareOperator c)`
  - `COMPARE_OPERATOR_IS_ORDER` (function, line 46) `static inline bool COMPARE_OPERATOR_IS_ORDER(CompareOperator c)`
  - `COMPARE_OPERATOR_CHARS` (macro, line 5)
  - `COMPARE_OPERATOR_WITH_FNMATCH_CHARS` (macro, line 7)

## src/shared/condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `condition_new` (function, line 67) `Condition* condition_new(ConditionType type, const char *parameter, bool trigger, bool negate)`
  - `condition_free` (function, line 93) `Condition* condition_free(Condition *c)`
  - `condition_free_list_type` (function, line 100) `Condition* condition_free_list_type(Condition *head, ConditionType type)`
  - `LIST_FOREACH` (function, line 102) `LIST_FOREACH(conditions, c, head)
                if (type < 0 || c->type == type)`
  - `condition_test_kernel_command_line` (function, line 111) `static int condition_test_kernel_command_line(Condition *c, char **env)`
  - `STRV_FOREACH` (function, line 125) `STRV_FOREACH(word, args)`
  - `condition_test_credential` (function, line 144) `static int condition_test_credential(Condition *c, char **env)`
  - `FOREACH_ARGUMENT` (function, line 160) `FOREACH_ARGUMENT(gd, get_credentials_dir, get_encrypted_credentials_dir)`
  - `condition_test_version_cmp` (function, line 185) `static int condition_test_version_cmp(const char *condition, const char *ver)`
  - `condition_test_version` (function, line 235) `static int condition_test_version(Condition *c, char **env)`
  - `condition_test_osrelease` (function, line 269) `static int condition_test_osrelease(Condition *c, char **env)`
  - `condition_test_memory` (function, line 318) `static int condition_test_memory(Condition *c, char **env)`
  - `condition_test_cpus` (function, line 342) `static int condition_test_cpus(Condition *c, char **env)`
  - `condition_test_user` (function, line 368) `static int condition_test_user(Condition *c, char **env)`
  - `condition_test_control_group_controller` (function, line 408) `static int condition_test_control_group_controller(Condition *c, char **env)`
  - `condition_test_group` (function, line 437) `static int condition_test_group(Condition *c, char **env)`
  - `condition_test_virtualization` (function, line 456) `static int condition_test_virtualization(Condition *c, char **env)`
  - `condition_test_architecture` (function, line 487) `static int condition_test_architecture(Condition *c, char **env)`
  - `condition_test_firmware_devicetree_compatible` (function, line 511) `static int condition_test_firmware_devicetree_compatible(const char *dtcarg)`
  - `condition_test_firmware_smbios_field` (function, line 544) `static int condition_test_firmware_smbios_field(const char *expression)`
  - `condition_test_firmware` (function, line 593) `static int condition_test_firmware(Condition *c, char **env)`
  - `condition_test_host` (function, line 647) `static int condition_test_host(Condition *c, char **env)`
  - `FOREACH_ELEMENT` (function, line 668) `FOREACH_ELEMENT(i, table)`
  - `condition_test_ac_power` (function, line 694) `static int condition_test_ac_power(Condition *c, char **env)`
  - `has_tpm2` (function, line 708) `static int has_tpm2(void)`
  - `condition_test_security` (function, line 718) `static int condition_test_security(Condition *c, char **env)`
  - `condition_test_capability` (function, line 747) `static int condition_test_capability(Condition *c, char **env)`
  - `condition_test_needs_update` (function, line 767) `static int condition_test_needs_update(Condition *c, char **env)`
  - `in_first_boot` (function, line 853) `static bool in_first_boot(void)`
  - `condition_test_first_boot` (function, line 875) `static int condition_test_first_boot(Condition *c, char **env)`
  - `condition_test_environment` (function, line 892) `static int condition_test_environment(Condition *c, char **env)`
  - `STRV_FOREACH` (function, line 901) `STRV_FOREACH(i, env)`
  - `condition_test_path_exists` (function, line 920) `static int condition_test_path_exists(Condition *c, char **env)`
  - `condition_test_path_exists_glob` (function, line 928) `static int condition_test_path_exists_glob(Condition *c, char **env)`
  - `condition_test_path_is_directory` (function, line 936) `static int condition_test_path_is_directory(Condition *c, char **env)`
  - `condition_test_path_is_symbolic_link` (function, line 944) `static int condition_test_path_is_symbolic_link(Condition *c, char **env)`
  - `condition_test_path_is_mount_point` (function, line 952) `static int condition_test_path_is_mount_point(Condition *c, char **env)`
  - `condition_test_path_is_read_write` (function, line 960) `static int condition_test_path_is_read_write(Condition *c, char **env)`
  - `condition_test_cpufeature` (function, line 972) `static int condition_test_cpufeature(Condition *c, char **env)`
  - `condition_test_path_is_encrypted` (function, line 980) `static int condition_test_path_is_encrypted(Condition *c, char **env)`
  - `condition_test_path_is_socket` (function, line 994) `static int condition_test_path_is_socket(Condition *c, char **env)`
  - `condition_test_directory_not_empty` (function, line 1002) `static int condition_test_directory_not_empty(Condition *c, char **env)`
  - `condition_test_file_not_empty` (function, line 1013) `static int condition_test_file_not_empty(Condition *c, char **env)`
  - `condition_test_file_is_executable` (function, line 1025) `static int condition_test_file_is_executable(Condition *c, char **env)`
  - `condition_test_psi` (function, line 1037) `static int condition_test_psi(Condition *c, char **env)`
  - `condition_test_kernel_module_loaded` (function, line 1180) `static int condition_test_kernel_module_loaded(Condition *c, char **env)`
  - `condition_test` (function, line 1233) `int condition_test(Condition *c, char **env)`
  - `condition_test_list` (function, line 1290) `bool condition_test_list(
                Condition *first,
                char **env,
         ...`
  - `condition_dump` (function, line 1339) `void condition_dump(Condition *c, FILE *f, const char *prefix, condition_to_string_t to_string)`
  - `condition_dump_list` (function, line 1356) `void condition_dump_list(Condition *first, FILE *f, const char *prefix, condition_to_string_t to_...`
  - `condition_type_to_string` (function, line 1401) `const char* condition_type_to_string(ConditionType t)`
  - `condition_type_from_string` (function, line 1405) `ConditionType condition_type_from_string(const char *s)`
  - `condition_types_list` (function, line 1413) `void condition_types_list(void)`
  - `assert_type_to_string` (function, line 1457) `const char* assert_type_to_string(ConditionType t)`
  - `assert_type_from_string` (function, line 1461) `ConditionType assert_type_from_string(const char *s)`
  - `assert_types_list` (function, line 1469) `void assert_types_list(void)`
  - `DTCOMPAT_FILE` (macro, line 509)

## src/shared/condition.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Condition` (struct, line 61)
  - `condition_free_list` (function, line 78) `static inline Condition* condition_free_list(Condition *first)`
  - `condition_takes_path` (function, line 98) `static inline bool condition_takes_path(ConditionType t)`

## src/shared/conf-parser-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ConfigSection` (struct, line 27)
  - `CONFIG_PARSER_ARGUMENTS` (macro, line 7)
  - `CONFIG_PARSER_PROTOTYPE` (macro, line 25)
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (macro, line 32)

## src/shared/conf-parser.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `config_item_table_lookup` (function, line 49) `int config_item_table_lookup(
                const void *table,
                const char *sect...`
  - `config_item_perf_lookup` (function, line 84) `int config_item_perf_lookup(
                const void *table,
                const char *secti...`
  - `next_assignment` (function, line 124) `static int next_assignment(
                const char *unit,
                const char *filenam...`
  - `parse_line` (function, line 172) `static int parse_line(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse` (function, line 279) `int config_parse(
                const char *unit,
                const char *filename,
       ...`
  - `hashmap_put_stats_by_path` (function, line 454) `int hashmap_put_stats_by_path(Hashmap **stats_by_path, const char *path, const struct stat *st)`
  - `config_parse_many_files` (function, line 481) `static int config_parse_many_files(
                const char *root,
                int root_fd...`
  - `STRV_FOREACH` (function, line 507) `STRV_FOREACH(fn, files)`
  - `STRV_FOREACH` (function, line 542) `STRV_FOREACH(fn, conf_files)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 577) `ORDERED_HASHMAP_FOREACH_KEY(f_dropin, path_dropin, dropins)`
  - `normalize_root_fd` (function, line 595) `static int normalize_root_fd(const char *root, int *root_fd, int *ret_opened_fd)`
  - `config_parse_many_full` (function, line 623) `int config_parse_many_full(
                const char* const* conf_files,
                const ...`
  - `config_parse_standard_file_with_dropins_full` (function, line 679) `int config_parse_standard_file_with_dropins_full(
                const char *root,
             ...`
  - `dropins_get_stats_by_path` (function, line 722) `static int dropins_get_stats_by_path(
                const char* conf_file,
                cons...`
  - `STRV_FOREACH` (function, line 754) `STRV_FOREACH(fn, files)`
  - `config_get_stats_by_path` (function, line 772) `int config_get_stats_by_path(
                const char *suffix,
                const char *roo...`
  - `STRV_FOREACH` (function, line 794) `STRV_FOREACH(f, files)`
  - `stats_by_path_equal` (function, line 826) `bool stats_by_path_equal(Hashmap *a, Hashmap *b)`
  - `HASHMAP_FOREACH_KEY` (function, line 833) `HASHMAP_FOREACH_KEY(st_a, path, a)`
  - `config_section_parse` (function, line 845) `int config_section_parse(
                const ConfigSectionParser *parsers,
                siz...`
  - `config_section_hash_func` (function, line 876) `void config_section_hash_func(const ConfigSection *c, struct siphash *state)`
  - `config_section_compare_func` (function, line 881) `int config_section_compare_func(const ConfigSection *x, const ConfigSection *y)`
  - `config_section_new` (function, line 893) `int config_section_new(const char *filename, unsigned line, ConfigSection **ret)`
  - `_hashmap_by_section_find_unused_line` (function, line 911) `static int _hashmap_by_section_find_unused_line(
                HashmapBase *entries_by_section,...`
  - `HASHMAP_BASE_FOREACH_KEY` (function, line 920) `HASHMAP_BASE_FOREACH_KEY(entry, cs, entries_by_section)`
  - `hashmap_by_section_find_unused_line` (function, line 934) `int hashmap_by_section_find_unused_line(
        Hashmap *entries_by_section,
        const char ...`
  - `ordered_hashmap_by_section_find_unused_line` (function, line 942) `int ordered_hashmap_by_section_find_unused_line(
        OrderedHashmap *entries_by_section,
    ...`
  - `config_parse_iec_size` (function, line 968) `int config_parse_iec_size(
                const char *unit,
                const char *filename...`
  - `config_parse_si_uint64` (function, line 998) `int config_parse_si_uint64(
                const char *unit,
                const char *filenam...`
  - `config_parse_iec_uint64` (function, line 1024) `int config_parse_iec_uint64(
                const char *unit,
                const char *filena...`
  - `config_parse_iec_uint64_infinity` (function, line 1050) `int config_parse_iec_uint64_infinity(
                const char *unit,
                const cha...`
  - `config_parse_bool` (function, line 1074) `int config_parse_bool(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_uint32_flag` (function, line 1104) `int config_parse_uint32_flag(
                const char *unit,
                const char *filen...`
  - `config_parse_uint32_invert_flag` (function, line 1129) `int config_parse_uint32_invert_flag(
                const char *unit,
                const char...`
  - `config_parse_id128` (function, line 1154) `int config_parse_id128(
                const char *unit,
                const char *filename,
 ...`
  - `config_parse_tristate` (function, line 1184) `int config_parse_tristate(
                const char *unit,
                const char *filename...`
  - `config_parse_string` (function, line 1217) `int config_parse_string(
                const char *unit,
                const char *filename,
...`
  - `config_parse_dns_name` (function, line 1266) `int config_parse_dns_name(
                const char *unit,
                const char *filename...`
  - `config_parse_hostname` (function, line 1309) `int config_parse_hostname(
                const char *unit,
                const char *filename...`
  - `config_parse_path` (function, line 1342) `int config_parse_path(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_strv` (function, line 1380) `int config_parse_strv(
                const char *unit,
                const char *filename,
  ...`
  - `config_parse_warn_compat` (function, line 1426) `int config_parse_warn_compat(
                const char *unit,
                const char *filen...`
  - `config_parse_log_facility` (function, line 1461) `int config_parse_log_facility(
                const char *unit,
                const char *file...`
  - `config_parse_log_level` (function, line 1489) `int config_parse_log_level(
                const char *unit,
                const char *filenam...`
  - `config_parse_signal` (function, line 1520) `int config_parse_signal(
                const char *unit,
                const char *filename,
...`
  - `config_parse_personality` (function, line 1547) `int config_parse_personality(
                const char *unit,
                const char *filen...`
  - `config_parse_ifname` (function, line 1579) `int config_parse_ifname(
                const char *unit,
                const char *filename,
...`
  - `config_parse_ifnames` (function, line 1615) `int config_parse_ifnames(
                const char *unit,
                const char *filename,...`
  - `config_parse_ip_port` (function, line 1668) `int config_parse_ip_port(
                const char *unit,
                const char *filename,...`
  - `config_parse_mtu` (function, line 1701) `int config_parse_mtu(
                const char *unit,
                const char *filename,
   ...`
  - `config_parse_rlimit` (function, line 1732) `int config_parse_rlimit(
                const char *unit,
                const char *filename,
...`
  - `config_parse_permille` (function, line 1769) `int config_parse_permille(
                const char *unit,
                const char *filename...`
  - `config_parse_vlanprotocol` (function, line 1796) `int config_parse_vlanprotocol(
                const char *unit,
                const char *file...`
  - `config_parse_hw_addr` (function, line 1828) `int config_parse_hw_addr(
                const char *unit,
                const char *filename,...`
  - `config_parse_hw_addrs` (function, line 1859) `int config_parse_hw_addrs(
                const char *unit,
                const char *filename...`
  - `config_parse_ether_addr` (function, line 1911) `int config_parse_ether_addr(
                const char *unit,
                const char *filena...`
  - `config_parse_ether_addrs` (function, line 1948) `int config_parse_ether_addrs(
                const char *unit,
                const char *filen...`
  - `config_parse_in_addr_non_null` (function, line 2000) `int config_parse_in_addr_non_null(
                const char *unit,
                const char *...`
  - `config_parse_in_addr_data` (function, line 2048) `int config_parse_in_addr_data(
                const char *unit,
                const char *file...`
  - `config_parse_in_addr_prefix` (function, line 2078) `int config_parse_in_addr_prefix(
                const char *unit,
                const char *fi...`
  - `config_parse_unsigned_bounded` (function, line 2115) `int config_parse_unsigned_bounded(
                const char *unit,
                const char *...`
  - `config_parse_calendar` (function, line 2148) `int config_parse_calendar(
                const char *unit,
                const char *filename...`
  - `config_parse_timezone` (function, line 2186) `int config_parse_timezone(
                const char *unit,
                const char *filename...`
  - `config_parse_ip_protocol` (function, line 2221) `int config_parse_ip_protocol(
                const char *unit,
                const char *filen...`
  - `config_parse_loadavg` (function, line 2253) `int config_parse_loadavg(
                const char *unit,
                const char *filename,...`
  - `DEFINE_PARSER` (macro, line 950)

## src/shared/conf-parser.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ConfigTableItem` (struct, line 20)
  - `ConfigPerfItem` (struct, line 30)
  - `ConfigSectionParser` (struct, line 151)
  - `config_parse_many` (function, line 82) `static inline int config_parse_many(
                const char* const* conf_files,  /* possibly ...`
  - `config_parse_standard_file_with_dropins` (function, line 119) `static inline int config_parse_standard_file_with_dropins(
                const char *main_file,...`
  - `config_section_free` (function, line 169) `static inline ConfigSection* config_section_free(ConfigSection *cs)`
  - `section_is_invalid` (function, line 183) `static inline bool section_is_invalid(ConfigSection *section)`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 300) `CONFIG_PARSER_PROTOTYPE(function)`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 317) `CONFIG_PARSER_PROTOTYPE(function)`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 333) `CONFIG_PARSER_PROTOTYPE(function)`
  - `DEFINE_CONFIG_PARSE_ENUM_FULL` (function, line 350) `DEFINE_CONFIG_PARSE_ENUM_FULL(function, name##_from_string, type)

#define DEFINE_CONFIG_PARSE_EN...`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 375) `CONFIG_PARSER_PROTOTYPE(function)`
  - `FOREACH_ARRAY` (function, line 401) `FOREACH_ARRAY(i, xs, n)                                \
                                if (*i =...`
  - `config_parse_uint32_bounded` (function, line 444) `static inline int config_parse_uint32_bounded(
                const char *unit,
                ...`
  - `config_parse_uint16_bounded` (function, line 471) `static inline int config_parse_uint16_bounded(
                const char *unit,
                ...`
  - `config_parse_uint8_bounded` (function, line 498) `static inline int config_parse_uint8_bounded(
                const char *unit,
                c...`
  - `log_section_full_errno_zerook` (macro, line 192)
  - `log_section_full_errno` (macro, line 203)
  - `log_section_full` (macro, line 210)
  - `log_section_debug` (macro, line 217)
  - `log_section_info` (macro, line 219)
  - `log_section_notice` (macro, line 220)
  - `log_section_warning` (macro, line 221)
  - `log_section_error` (macro, line 222)
  - `log_section_debug_errno` (macro, line 223)
  - `log_section_info_errno` (macro, line 225)
  - `log_section_notice_errno` (macro, line 226)
  - `log_section_warning_errno` (macro, line 227)
  - `log_section_error_errno` (macro, line 228)
  - `DEFINE_CONFIG_PARSE` (macro, line 298)
  - `DEFINE_CONFIG_PARSE_PTR` (macro, line 315)
  - `DEFINE_CONFIG_PARSE_ENUM_FULL` (macro, line 331)
  - `DEFINE_CONFIG_PARSE_ENUM` (macro, line 348)
  - `DEFINE_CONFIG_PARSE_ENUM_WITH_DEFAULT` (macro, line 351)
  - `DEFINE_CONFIG_PARSE_ENUMV` (macro, line 373)

## src/shared/copy.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `HardlinkContext` (struct, line 616)
  - `try_copy_file_range` (function, line 52) `static ssize_t try_copy_file_range(
                int fd_in, loff_t *off_in,
                in...`
  - `fd_is_nonblock_pipe` (function, line 79) `static int fd_is_nonblock_pipe(int fd)`
  - `look_for_signals` (function, line 98) `static int look_for_signals(CopyFlags copy_flags)`
  - `create_hole` (function, line 115) `static int create_hole(int fd, off_t size)`
  - `copy_bytes_full` (function, line 156) `int copy_bytes_full(
                int fdf, int fdt,
                uint64_t max_bytes,
      ...`
  - `fd_copy_symlink` (function, line 563) `static int fd_copy_symlink(
                int df,
                const char *from,
           ...`
  - `hardlink_context_setup` (function, line 626) `static int hardlink_context_setup(
                HardlinkContext *c,
                int dt,
  ...`
  - `hardlink_context_realize` (function, line 683) `static int hardlink_context_realize(HardlinkContext *c)`
  - `hardlink_context_destroy` (function, line 702) `static void hardlink_context_destroy(HardlinkContext *c)`
  - `try_hardlink` (function, line 732) `static int try_hardlink(
                HardlinkContext *c,
                const struct stat *s...`
  - `memorize_hardlink` (function, line 763) `static int memorize_hardlink(
                HardlinkContext *c,
                const struct st...`
  - `prepare_nocow` (function, line 795) `static int prepare_nocow(int fdf, const char *from, int fdt, unsigned *chattr_mask, unsigned *cha...`
  - `copy_fs_verity` (function, line 826) `static int copy_fs_verity(int fdf, int *fdt)`
  - `fd_copy_regular` (function, line 910) `static int fd_copy_regular(
                int df,
                const char *from,
           ...`
  - `fd_copy_fifo` (function, line 1005) `static int fd_copy_fifo(
                int df,
                const char *from,
              ...`
  - `fd_copy_node` (function, line 1058) `static int fd_copy_node(
                int df,
                const char *from,
              ...`
  - `fd_copy_directory` (function, line 1111) `static int fd_copy_directory(
                int df,
                const char *from,
         ...`
  - `FOREACH_DIRENT_ALL` (function, line 1198) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `stat` (function, line 1241) `*   through the stack to stat(). It doesn't do that for directories however. This means that
    ...`
  - `fd_copy_leaf` (function, line 1309) `static int fd_copy_leaf(
                int df,
                const char *from,
              ...`
  - `fd_copy_tree_generic` (function, line 1338) `static int fd_copy_tree_generic(
                int df,
                const char *from,
      ...`
  - `copy_tree_at_full` (function, line 1390) `int copy_tree_at_full(
                int fdf,
                const char *from,
               ...`
  - `sync_dir_by_flags` (function, line 1437) `static int sync_dir_by_flags(int dir_fd, const char *path, CopyFlags copy_flags)`
  - `copy_directory_at_full` (function, line 1449) `int copy_directory_at_full(
                int dir_fdf,
                const char *from,
      ...`
  - `copy_file_fd_at_full` (function, line 1505) `int copy_file_fd_at_full(
                int dir_fdf,
                const char *from,
        ...`
  - `copy_file_at_full` (function, line 1558) `int copy_file_at_full(
                int dir_fdf,
                const char *from,
           ...`
  - `WITH_UMASK` (function, line 1591) `WITH_UMASK(0000)`
  - `copy_file_atomic_at_full` (function, line 1654) `int copy_file_atomic_at_full(
                int dir_fdf,
                const char *from,
    ...`
  - `copy_times` (function, line 1732) `int copy_times(int fdf, int fdt, CopyFlags flags)`
  - `copy_access` (function, line 1754) `int copy_access(int fdf, int fdt)`
  - `copy_owner` (function, line 1768) `int copy_owner(int fdf, int fdt)`
  - `copy_rights_with_fallback` (function, line 1780) `int copy_rights_with_fallback(int fdf, int fdt, const char *patht)`
  - `copy_xattr` (function, line 1794) `int copy_xattr(int df, const char *from, int dt, const char *to, CopyFlags copy_flags)`
  - `NULSTR_FOREACH` (function, line 1802) `NULSTR_FOREACH(p, names)`
  - `reflink` (function, line 1820) `int reflink(int infd, int outfd)`
  - `reflink_range` (function, line 1841) `int reflink_range(int infd, uint64_t in_offset, int outfd, uint64_t out_offset, uint64_t sz)`
  - `COPY_BUFFER_SIZE` (macro, line 42)
  - `PROGRESS_STEP_SIZE` (macro, line 46)
  - `COPY_DEPTH_MAX` (macro, line 51)

## src/shared/copy.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `copy_file_fd_at` (function, line 53) `static inline int copy_file_fd_at(int dir_fdf, const char *from, int fdt, CopyFlags copy_flags, c...`
  - `copy_file_fd_full` (function, line 56) `static inline int copy_file_fd_full(const char *from, int fdt, CopyFlags copy_flags)`
  - `copy_file_fd` (function, line 59) `static inline int copy_file_fd(const char *from, int fdt, CopyFlags copy_flags)`
  - `copy_file_at` (function, line 64) `static inline int copy_file_at(int dir_fdf, const char *from, int dir_fdt, const char *to, int op...`
  - `copy_file_full` (function, line 67) `static inline int copy_file_full(const char *from, const char *to, int open_flags, mode_t mode, u...`
  - `copy_file` (function, line 70) `static inline int copy_file(const char *from, const char *to, int open_flags, mode_t mode, CopyFl...`
  - `copy_file_atomic_at` (function, line 75) `static inline int copy_file_atomic_at(int dir_fdf, const char *from, int dir_fdt, const char *to,...`
  - `copy_file_atomic_full` (function, line 78) `static inline int copy_file_atomic_full(const char *from, const char *to, mode_t mode, unsigned c...`
  - `copy_file_atomic` (function, line 81) `static inline int copy_file_atomic(const char *from, const char *to, mode_t mode, CopyFlags copy_...`
  - `copy_tree_at` (function, line 86) `static inline int copy_tree_at(int fdf, const char *from, int fdt, const char *to, uid_t override...`
  - `copy_tree` (function, line 89) `static inline int copy_tree(const char *from, const char *to, uid_t override_uid, gid_t override_...`
  - `copy_directory_at` (function, line 94) `static inline int copy_directory_at(int dir_fdf, const char *from, int dir_fdt, const char *to, u...`
  - `copy_bytes` (function, line 99) `static inline int copy_bytes(int fdf, int fdt, uint64_t max_bytes, CopyFlags copy_flags)`
  - `copy_rights` (function, line 107) `static inline int copy_rights(int fdf, int fdt)`

## src/shared/coredump-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `set_dumpable` (function, line 18) `int set_dumpable(SuidDumpMode mode)`
  - `coredump_filter_mask_from_string` (function, line 37) `int coredump_filter_mask_from_string(const char *s, uint64_t *ret)`
  - `parse_auxv` (function, line 150) `int parse_auxv(int log_level,
               uint8_t elf_class,
               const void *auxv,
...`
  - `set_coredump_filter` (function, line 171) `int set_coredump_filter(uint64_t value)`
  - `disable_coredumps` (function, line 182) `void disable_coredumps(void)`
  - `_DEFINE_PARSE_AUXV` (macro, line 82)
  - `DEFINE_PARSE_AUXV` (macro, line 144)

## src/shared/coredump-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `COREDUMP_FILTER_MASK_DEFAULT` (macro, line 19)
  - `COREDUMP_FILTER_MASK_ALL` (macro, line 26)

## src/shared/cpu-set-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cpu_set_to_string` (function, line 17) `char* cpu_set_to_string(const CPUSet *c)`
  - `add_range` (function, line 33) `static int add_range(char **str, size_t start, size_t end)`
  - `cpu_set_to_range_string` (function, line 43) `char* cpu_set_to_range_string(const CPUSet *c)`
  - `cpu_set_to_mask_string` (function, line 73) `char* cpu_set_to_mask_string(const CPUSet *c)`
  - `cpu_set_done` (function, line 120) `void cpu_set_done(CPUSet *c)`
  - `cpu_set_realloc` (function, line 129) `int cpu_set_realloc(CPUSet *c, size_t n)`
  - `cpu_set_add` (function, line 148) `int cpu_set_add(CPUSet *c, size_t i)`
  - `cpu_set_add_set` (function, line 165) `int cpu_set_add_set(CPUSet *c, const CPUSet *src)`
  - `cpu_set_add_range` (function, line 182) `int cpu_set_add_range(CPUSet *c, size_t start, size_t end)`
  - `cpu_set_add_all` (function, line 202) `int cpu_set_add_all(CPUSet *c)`
  - `config_parse_cpu_set` (function, line 214) `int config_parse_cpu_set(
                const char *unit,
                const char *filename,...`
  - `parse_cpu_set` (function, line 303) `int parse_cpu_set(const char *s, CPUSet *ret)`
  - `cpus_in_affinity_mask` (function, line 328) `int cpus_in_affinity_mask(void)`
  - `cpu_set_to_dbus` (function, line 362) `int cpu_set_to_dbus(const CPUSet *c, uint8_t **ret, size_t *ret_size)`
  - `cpu_set_from_dbus` (function, line 380) `int cpu_set_from_dbus(const uint8_t *bits, size_t size, CPUSet *ret)`
  - `CPU_SET_MAX_NCPU` (macro, line 16)

## src/shared/cpu-set-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `CPUSet` (struct, line 10)
  - `cpu_set_done_and_replace` (macro, line 16)

## src/shared/creds-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `credential_host_secret_format` (struct, line 371)
  - `credential_name_valid` (function, line 49) `bool credential_name_valid(const char *s)`
  - `credential_glob_valid` (function, line 55) `bool credential_glob_valid(const char *s)`
  - `get_credentials_dir_internal` (function, line 93) `static int get_credentials_dir_internal(const char *envvar, const char **ret)`
  - `get_credentials_dir` (function, line 109) `int get_credentials_dir(const char **ret)`
  - `get_encrypted_credentials_dir` (function, line 113) `int get_encrypted_credentials_dir(const char **ret)`
  - `open_credentials_dir` (function, line 117) `int open_credentials_dir(void)`
  - `get_system_credentials_dir` (function, line 128) `int get_system_credentials_dir(const char **ret)`
  - `get_encrypted_system_credentials_dir` (function, line 141) `int get_encrypted_system_credentials_dir(const char **ret)`
  - `read_credential` (function, line 152) `int read_credential(const char *name, void **ret, size_t *ret_size)`
  - `read_credential_with_decryption` (function, line 178) `int read_credential_with_decryption(const char *name, void **ret, size_t *ret_size)`
  - `read_credential_strings_many_internal` (function, line 265) `int read_credential_strings_many_internal(
                const char *first_name, char **first_v...`
  - `read_credential_bool` (function, line 320) `int read_credential_bool(const char *name)`
  - `get_credential_user_password` (function, line 331) `int get_credential_user_password(const char *username, char **ret_password, bool *ret_is_hashed)`
  - `warn_not_encrypted` (function, line 382) `static void warn_not_encrypted(int fd, CredentialSecretFlags flags, const char *dirname, const ch...`
  - `make_credential_host_secret` (function, line 401) `static int make_credential_host_secret(
                int dfd,
                const sd_id128_t...`
  - `get_credential_host_secret` (function, line 464) `int get_credential_host_secret(CredentialSecretFlags flags, struct iovec *ret)`
  - `sha256_hash_host_and_tpm2_key` (function, line 720) `static int sha256_hash_host_and_tpm2_key(
                const struct iovec *host_key,
         ...`
  - `mangle_uid_into_key` (function, line 756) `static int mangle_uid_into_key(
                uid_t uid,
                uint8_t md[static SHA2...`
  - `encrypt_credential_and_warn` (function, line 808) `int encrypt_credential_and_warn(
                sd_id128_t with_key,
                const char ...`
  - `decrypt_credential_and_warn` (function, line 1182) `int decrypt_credential_and_warn(
                const char *validate_name,
                usec_...`
  - `get_credential_host_secret` (function, line 1548) `int get_credential_host_secret(CredentialSecretFlags flags, struct iovec *ret)`
  - `encrypt_credential_and_warn` (function, line 1552) `int encrypt_credential_and_warn(sd_id128_t with_key, const char *name, usec_t timestamp, usec_t n...`
  - `decrypt_credential_and_warn` (function, line 1556) `int decrypt_credential_and_warn(const char *validate_name, usec_t validate_timestamp, const char ...`
  - `ipc_encrypt_credential` (function, line 1562) `int ipc_encrypt_credential(const char *name, usec_t timestamp, usec_t not_after, uid_t uid, const...`
  - `ipc_decrypt_credential` (function, line 1622) `int ipc_decrypt_credential(const char *validate_name, usec_t validate_timestamp, uid_t uid, const...`
  - `get_global_boot_credentials_path` (function, line 1681) `int get_global_boot_credentials_path(char **ret)`
  - `pick_up_credential_one` (function, line 1724) `static int pick_up_credential_one(
                int credential_dir_fd,
                const c...`
  - `pick_up_credentials` (function, line 1772) `int pick_up_credentials(const PickUpCredential *table, size_t n_table_entry)`
  - `FOREACH_ARRAY` (function, line 1793) `FOREACH_ARRAY(i, des->entries, des->n_entries)`
  - `FOREACH_ARRAY` (function, line 1799) `FOREACH_ARRAY(t, table, n_table_entry)`
  - `credentials_varlink_error_by_id` (function, line 1824) `const CredentialsVarlinkError* credentials_varlink_error_by_id(const char *id)`
  - `credentials_varlink_error_by_errno` (function, line 1834) `const CredentialsVarlinkError* credentials_varlink_error_by_errno(int errnum)`
  - `PUBLIC_KEY_MAX` (macro, line 47)
  - `CREDENTIAL_HOST_SECRET_SIZE` (macro, line 365)
  - `CREDENTIAL_FIELD_SIZE_MAX` (macro, line 719)

## src/shared/creds-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PickUpCredential` (struct, line 178)
  - `CredentialsVarlinkError` (struct, line 186)
  - `CREDENTIAL_NAME_MAX` (macro, line 8)
  - `CREDENTIAL_SIZE_MAX` (macro, line 12)
  - `CREDENTIALS_TOTAL_SIZE_MAX` (macro, line 17)
  - `CREDENTIAL_ENCRYPTED_SIZE_MAX` (macro, line 21)
  - `SYSTEM_CREDENTIALS_DIRECTORY` (macro, line 33)
  - `ENCRYPTED_SYSTEM_CREDENTIALS_DIRECTORY` (macro, line 34)
  - `read_credential_strings_many` (macro, line 44)
  - `CRED_AES256_GCM_BY_HOST` (macro, line 73)
  - `CRED_AES256_GCM_BY_HOST_SCOPED` (macro, line 74)
  - `CRED_AES256_GCM_BY_TPM2_HMAC` (macro, line 75)
  - `CRED_AES256_GCM_BY_TPM2_HMAC_WITH_PK` (macro, line 76)
  - `CRED_AES256_GCM_BY_HOST_AND_TPM2_HMAC` (macro, line 77)
  - `CRED_AES256_GCM_BY_HOST_AND_TPM2_HMAC_SCOPED` (macro, line 78)
  - `CRED_AES256_GCM_BY_HOST_AND_TPM2_HMAC_WITH_PK` (macro, line 80)
  - `CRED_AES256_GCM_BY_HOST_AND_TPM2_HMAC_WITH_PK_SCOPED` (macro, line 82)
  - `CRED_AES256_GCM_BY_NULL` (macro, line 84)
  - `_CRED_AUTO` (macro, line 91)
  - `_CRED_AUTO_TPM2` (macro, line 94)
  - `_CRED_AUTO_HOST_AND_TPM2` (macro, line 97)
  - `_CRED_AUTO_INITRD` (macro, line 100)
  - `_CRED_AUTO_SCOPED` (macro, line 103)
  - `CRED_KEY_IS_VALID` (macro, line 104)
  - `CRED_KEY_IS_AUTO` (macro, line 116)
  - `CRED_KEY_IS_SCOPED` (macro, line 123)
  - `CRED_KEY_REQUIRES_HOST` (macro, line 129)
  - `CRED_KEY_WANTS_HOST` (macro, line 138)
  - `CRED_KEY_REQUIRES_TPM2` (macro, line 142)
  - `CRED_KEY_WANTS_TPM2` (macro, line 152)
  - `CRED_KEY_REQUIRES_TPM2_PK` (macro, line 157)
  - `CRED_KEY_WANTS_TPM2_PK` (macro, line 162)

## src/shared/cryptsetup-fido2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_fido2_key` (function, line 16) `int acquire_fido2_key(
                const char *volume_name,
                const char *frien...`
  - `acquire_fido2_key_auto` (function, line 136) `int acquire_fido2_key_auto(
                struct crypt_device *cd,
                const char *...`

## src/shared/cryptsetup-fido2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/cryptsetup-tpm2.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_pin` (function, line 18) `static int get_pin(
                usec_t until,
                const char *askpw_credential,
 ...`
  - `acquire_tpm2_key` (function, line 65) `int acquire_tpm2_key(
                const char *volume_name,
                const char *device...`
  - `find_tpm2_auto_data` (function, line 245) `int find_tpm2_auto_data(
                struct crypt_device *cd,
                uint32_t search...`

## src/shared/cryptsetup-tpm2.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/cryptsetup-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cryptsetup_log_glue` (function, line 67) `static void cryptsetup_log_glue(int level, const char *msg, void *usrptr)`
  - `cryptsetup_enable_logging` (function, line 90) `void cryptsetup_enable_logging(struct crypt_device *cd)`
  - `cryptsetup_set_minimal_pbkdf` (function, line 107) `int cryptsetup_set_minimal_pbkdf(struct crypt_device *cd)`
  - `cryptsetup_get_token_as_json` (function, line 135) `int cryptsetup_get_token_as_json(
                struct crypt_device *cd,
                int id...`
  - `cryptsetup_add_token_json` (function, line 184) `int cryptsetup_add_token_json(struct crypt_device *cd, sd_json_variant *v)`
  - `cryptsetup_get_volume_key_prefix` (function, line 205) `int cryptsetup_get_volume_key_prefix(
                struct crypt_device *cd,
                co...`
  - `cryptsetup_get_volume_key_id` (function, line 237) `int cryptsetup_get_volume_key_id(
                struct crypt_device *cd,
                const ...`
  - `dlopen_cryptsetup` (function, line 264) `int dlopen_cryptsetup(void)`
  - `cryptsetup_get_keyslot_from_token` (function, line 353) `int cryptsetup_get_keyslot_from_token(sd_json_variant *v)`
  - `mangle_none` (function, line 382) `const char* mangle_none(const char *s)`

## src/shared/cryptsetup-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `crypt_free_and_replace` (macro, line 60)

## src/shared/daemon-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `notify_remove_fd_warn` (function, line 12) `int notify_remove_fd_warn(const char *name)`
  - `notify_remove_fd_warnf` (function, line 29) `int notify_remove_fd_warnf(const char *format, ...)`
  - `close_and_notify_warn` (function, line 45) `int close_and_notify_warn(int fd, const char *name)`
  - `notify_push_fd` (function, line 52) `int notify_push_fd(int fd, const char *name)`
  - `notify_push_fdf` (function, line 69) `int notify_push_fdf(int fd, const char *format, ...)`
  - `notify_reloading_full` (function, line 86) `int notify_reloading_full(const char *status)`

## src/shared/daemon-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `notify_start` (function, line 10) `static inline const char* notify_start(const char *start, const char *stop)`
  - `notify_on_cleanup` (function, line 19) `static inline void notify_on_cleanup(const char **p)`
  - `notify_reloading` (function, line 31) `static inline int notify_reloading(void)`
  - `NOTIFY_READY_MESSAGE` (macro, line 7)
  - `NOTIFY_STOPPING_MESSAGE` (macro, line 9)

## src/shared/data-fd-util.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `copy_data_fd` (function, line 18) `int copy_data_fd(int fd)`
  - `memfd_clone_fd` (function, line 138) `int memfd_clone_fd(int fd, const char *name, int mode)`
  - `DATA_FD_MEMORY_LIMIT` (macro, line 14)
  - `DATA_FD_TMP_LIMIT` (macro, line 17)

## src/shared/data-fd-util.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/dev-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dev_setup` (function, line 18) `int dev_setup(const char *prefix, uid_t uid, gid_t gid)`
  - `NULSTR_FOREACH_PAIR` (function, line 28) `NULSTR_FOREACH_PAIR(j, k, symlinks)`
  - `make_inaccessible_nodes` (function, line 60) `int make_inaccessible_nodes(
                const char *parent_dir,
                uid_t uid,
 ...`
  - `FOREACH_ELEMENT` (function, line 104) `FOREACH_ELEMENT(m, table)`

## src/shared/dev-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/discover-image.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `image_free` (function, line 150) `static Image* image_free(Image *i)`
  - `image_settings_path` (function, line 171) `static char** image_settings_path(Image *image, RuntimeScope scope)`
  - `image_auxiliary_path` (function, line 240) `static int image_auxiliary_path(Image *image, const char *suffix, char **ret)`
  - `image_new` (function, line 251) `static int image_new(
                ImageType t,
                ImageClass c,
                ...`
  - `extract_image_basename` (function, line 312) `static int extract_image_basename(
                const char *path,
                const char *...`
  - `image_update_quota` (function, line 369) `static int image_update_quota(Image *i, int fd)`
  - `image_make` (function, line 412) `static int image_make(
                ImageClass c,
                const char *pretty,
        ...`
  - `pick_image_search_path` (function, line 726) `static int pick_image_search_path(
                RuntimeScope scope,
                ImageClass...`
  - `FOREACH_ELEMENT` (function, line 800) `FOREACH_ELEMENT(d, dirs)`
  - `make_possible_filenames` (function, line 825) `static char** make_possible_filenames(ImageClass class, const char *image_name)`
  - `FOREACH_STRING` (function, line 830) `FOREACH_STRING(v_suffix, "", ".v")
                FOREACH_STRING(format_suffix, "", ".raw", ".ms...`
  - `image_find` (function, line 856) `int image_find(RuntimeScope scope,
               ImageClass class,
               const char *na...`
  - `STRV_FOREACH` (function, line 889) `STRV_FOREACH(s, search)`
  - `STRV_FOREACH` (function, line 899) `STRV_FOREACH(n, names)`
  - `image_from_path` (function, line 1027) `int image_from_path(const char *path, Image **ret)`
  - `image_find_harder` (function, line 1057) `int image_find_harder(
                RuntimeScope scope,
                ImageClass class,
    ...`
  - `image_discover` (function, line 1070) `int image_discover(
                RuntimeScope scope,
                ImageClass class,
       ...`
  - `STRV_FOREACH` (function, line 1095) `STRV_FOREACH(s, search)`
  - `FOREACH_DIRENT_ALL` (function, line 1105) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `unpriv_remove_cb` (function, line 1280) `static int unpriv_remove_cb(
                RecurseDirEvent event,
                const char *p...`
  - `unprivileged_remove` (function, line 1359) `static int unprivileged_remove(Image *i)`
  - `image_remove` (function, line 1390) `int image_remove(Image *i, RuntimeScope scope)`
  - `NULSTR_FOREACH` (function, line 1463) `NULSTR_FOREACH(suffix, auxiliary_suffixes_nulstr)`
  - `rename_auxiliary_file` (function, line 1476) `static int rename_auxiliary_file(const char *path, const char *new_name, const char *suffix)`
  - `image_rename` (function, line 1495) `int image_rename(Image *i, const char *new_name, RuntimeScope scope)`
  - `STRV_FOREACH` (function, line 1585) `STRV_FOREACH(j, settings)`
  - `NULSTR_FOREACH` (function, line 1591) `NULSTR_FOREACH(suffix, auxiliary_suffixes_nulstr)`
  - `clone_auxiliary_file` (function, line 1605) `static int clone_auxiliary_file(const char *path, const char *new_name, const char *suffix)`
  - `get_pool_directory` (function, line 1624) `static int get_pool_directory(
                RuntimeScope scope,
                ImageClass cla...`
  - `unprivileged_clone` (function, line 1678) `static int unprivileged_clone(Image *i, const char *new_path)`
  - `image_clone` (function, line 1735) `int image_clone(Image *i, const char *new_name, bool read_only, RuntimeScope scope)`
  - `STRV_FOREACH` (function, line 1812) `STRV_FOREACH(j, settings)`
  - `NULSTR_FOREACH` (function, line 1818) `NULSTR_FOREACH(suffix, auxiliary_suffixes_nulstr)`
  - `image_read_only` (function, line 1832) `int image_read_only(Image *i, bool b, RuntimeScope scope)`
  - `make_lock_dir` (function, line 1919) `static int make_lock_dir(RuntimeScope scope)`
  - `image_path_lock` (function, line 1944) `int image_path_lock(
                RuntimeScope scope,
                const char *path,
      ...`
  - `those` (function, line 1989) `* exception for shared locks however: we allow those (and make them NOPs since there's no point i...`
  - `image_set_limit` (function, line 2050) `int image_set_limit(Image *i, uint64_t referenced_max)`
  - `image_set_pool_limit` (function, line 2076) `int image_set_pool_limit(RuntimeScope scope, ImageClass class, uint64_t referenced_max)`
  - `image_get_pool_path` (function, line 2102) `int image_get_pool_path(RuntimeScope scope, ImageClass class, char **ret)`
  - `image_get_pool_usage` (function, line 2110) `int image_get_pool_usage(RuntimeScope scope, ImageClass class, uint64_t *ret)`
  - `image_get_pool_limit` (function, line 2135) `int image_get_pool_limit(RuntimeScope scope, ImageClass class, uint64_t *ret)`
  - `check_btrfs` (function, line 2160) `static int check_btrfs(const char *path)`
  - `image_setup_pool` (function, line 2180) `int image_setup_pool(RuntimeScope scope, ImageClass class, bool use_btrfs_subvol, bool use_btrfs_...`
  - `image_read_metadata` (function, line 2213) `int image_read_metadata(Image *i, const char *root, const ImagePolicy *image_policy, RuntimeScope...`
  - `image_name_lock` (function, line 2377) `int image_name_lock(
                RuntimeScope scope,
                const char *name,
      ...`
  - `image_in_search_path` (function, line 2414) `bool image_in_search_path(
                RuntimeScope scope,
                ImageClass class,
...`
  - `STRV_FOREACH` (function, line 2432) `STRV_FOREACH(path, search)`
  - `image_is_vendor` (function, line 2462) `bool image_is_vendor(const struct Image *i)`
  - `image_is_host` (function, line 2468) `bool image_is_host(const struct Image *i)`
  - `image_to_json` (function, line 2480) `int image_to_json(const struct Image *img, sd_json_variant **ret)`
  - `image_root_pick` (function, line 2508) `int image_root_pick(
                RuntimeScope scope,
                ImageClass c,
          ...`

## src/shared/discover-image.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Image` (struct, line 19)
  - `image_extension_release` (function, line 82) `static inline char** image_extension_release(Image *image, ImageClass class)`
  - `image_is_hidden` (function, line 93) `static inline bool image_is_hidden(const Image *i)`
  - `image_is_read_only` (function, line 99) `static inline bool image_is_read_only(const Image *i)`

## src/shared/dissect-image.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `luks_header_incomplete` (struct, line 416)
  - `luks_integrity_data` (struct, line 423)
  - `DecryptedPartition` (struct, line 2804)
  - `DecryptedImage` (struct, line 2813)
  - `PartitionFields` (struct, line 5054)
  - `MountImageReplyParameters` (struct, line 5075)
  - `allowed_fstypes` (function, line 83) `static int allowed_fstypes(char ***ret_strv)`
  - `dissect_fstype_ok` (function, line 107) `int dissect_fstype_ok(const char *fstype)`
  - `getenv_fstype` (function, line 128) `static const char *getenv_fstype(PartitionDesignator d)`
  - `probe_sector_size` (function, line 139) `int probe_sector_size(int fd, uint32_t *ret)`
  - `probe_sector_size_prefer_ioctl` (function, line 191) `int probe_sector_size_prefer_ioctl(int fd, uint32_t *ret)`
  - `probe_blkid_filter` (function, line 218) `static int probe_blkid_filter(blkid_probe p)`
  - `probe_filesystem_full` (function, line 241) `int probe_filesystem_full(
                int fd,
                const char *path,
            ...`
  - `image_policy_may_use` (function, line 352) `static int image_policy_may_use(
                const ImagePolicy *policy,
                Parti...`
  - `image_policy_check_protection` (function, line 380) `static int image_policy_check_protection(
                const ImagePolicy *policy,
            ...`
  - `integrity_information` (function, line 426) `static int integrity_information(const char *name, sd_json_variant *v, sd_json_dispatch_flags_t f...`
  - `partition_is_luks2_integrity` (function, line 439) `static int partition_is_luks2_integrity(int part_fd, uint64_t offset, uint64_t size)`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 496) `JSON_VARIANT_OBJECT_FOREACH(key, w, v)`
  - `image_policy_check_partition_flags` (function, line 518) `static int image_policy_check_partition_flags(
                const ImagePolicy *policy,
       ...`
  - `dissected_image_probe_filesystems` (function, line 547) `static int dissected_image_probe_filesystems(
                DissectedImage *m,
                ...`
  - `check_partition_flags` (function, line 618) `static void check_partition_flags(
                const char *node,
                unsigned lon...`
  - `dissected_image_name_from_path` (function, line 645) `int dissected_image_name_from_path(const char *path, char **ret)`
  - `dissected_image_new` (function, line 673) `static int dissected_image_new(const char *path, DissectedImage **ret)`
  - `dissected_partition_done` (function, line 702) `static void dissected_partition_done(DissectedPartition *p)`
  - `acquire_sig_for_roothash` (function, line 717) `static int acquire_sig_for_roothash(
                int fd,
                uint64_t partition_o...`
  - `diskseq_should_be_used` (function, line 786) `static int diskseq_should_be_used(
                const char *whole_devname,
                uin...`
  - `make_partition_devname` (function, line 817) `static int make_partition_devname(
                const char *whole_devname,
                uin...`
  - `open_partition` (function, line 862) `static int open_partition(
                const char *node,
                bool is_partition,
 ...`
  - `compare_arch` (function, line 911) `static int compare_arch(Architecture a, Architecture b)`
  - `image_filter_test` (function, line 932) `static bool image_filter_test(const ImageFilter *filter, PartitionDesignator d, const char *label)`
  - `dissect_image_from_unpartitioned` (function, line 944) `static int dissect_image_from_unpartitioned(
                const char *devname,
               ...`
  - `dissect_image` (function, line 1023) `static int dissect_image(
                DissectedImage *m,
                int fd,
            ...`
  - `FOREACH_ELEMENT` (function, line 1702) `FOREACH_ELEMENT(dd, ((const PartitionDesignator[])`
  - `dissected_image_new_from_existing_verity` (function, line 1904) `int dissected_image_new_from_existing_verity(
                const char *src,
                co...`
  - `dissect_image_file` (function, line 1995) `int dissect_image_file(
                const char *path,
                const VeritySettings *v...`
  - `dissect_log_error` (function, line 2045) `int dissect_log_error(int log_level, int r, const char *name, const VeritySettings *verity)`
  - `dissect_image_file_and_warn` (function, line 2101) `int dissect_image_file_and_warn(
                const char *path,
                const VeritySe...`
  - `dissected_image_close` (function, line 2117) `void dissected_image_close(DissectedImage *m)`
  - `FOREACH_ARRAY` (function, line 2123) `FOREACH_ARRAY(p, m->partitions, _PARTITION_DESIGNATOR_MAX)`
  - `dissected_image_unref` (function, line 2131) `DissectedImage* dissected_image_unref(DissectedImage *m)`
  - `is_loop_device` (function, line 2158) `static int is_loop_device(const char *path)`
  - `run_fsck` (function, line 2184) `static int run_fsck(int node_fd, const char *fstype)`
  - `fs_grow` (function, line 2233) `static int fs_grow(const char *node_path, int mount_fd, const char *mount_path)`
  - `partition_pick_mount_options` (function, line 2283) `int partition_pick_mount_options(
                PartitionDesignator d,
                const ch...`
  - `anymore` (function, line 2342) `* anymore (since in some cases the kernel implementations will refuse mounting when corrupted,
  ...`
  - `need_user_mapping` (function, line 2377) `static bool need_user_mapping(uid_t uid_shift, uid_t uid_range)`
  - `mount_partition` (function, line 2385) `static int mount_partition(
                PartitionDesignator d,
                DissectedParti...`
  - `mount_root_tmpfs` (function, line 2538) `static int mount_root_tmpfs(const char *where, uid_t uid_shift, uid_t uid_range, DissectImageFlag...`
  - `mount_point_is_available` (function, line 2564) `static int mount_point_is_available(const char *where, const char *path, bool missing_ok)`
  - `dissected_image_mount` (function, line 2585) `int dissected_image_mount(
                DissectedImage *m,
                const char *where,
...`
  - `dissected_image_mount_and_warn` (function, line 2769) `int dissected_image_mount_and_warn(
                DissectedImage *m,
                const char...`
  - `decrypted_image_free` (function, line 2818) `static DecryptedImage* decrypted_image_free(DecryptedImage *d)`
  - `decrypted_image_new` (function, line 2860) `static int decrypted_image_new(DecryptedImage **ret)`
  - `dissected_image_diskseq` (function, line 2876) `static uint64_t dissected_image_diskseq(const DissectedImage *di)`
  - `make_dm_name_and_node` (function, line 2882) `static int make_dm_name_and_node(
                const char *base,
                uint64_t disk...`
  - `make_dm_name_and_node_from_node` (function, line 2914) `static int make_dm_name_and_node_from_node(
                const char *original_node,
          ...`
  - `decrypt_partition` (function, line 2933) `static int decrypt_partition(
                DissectedImage *di,
                DissectedPartit...`
  - `verity_can_reuse` (function, line 3006) `static int verity_can_reuse(
                const VeritySettings *verity,
                const ...`
  - `dm_deferred_remove_clean` (function, line 3053) `static char* dm_deferred_remove_clean(char *name)`
  - `validate_signature_userspace` (function, line 3062) `static int validate_signature_userspace(const VeritySettings *verity, const char *root, DissectIm...`
  - `STRV_FOREACH` (function, line 3132) `STRV_FOREACH(i, certs)`
  - `do_crypt_activate_verity` (function, line 3167) `static int do_crypt_activate_verity(
                struct crypt_device *cd,
                con...`
  - `verity_timeout` (function, line 3267) `static usec_t verity_timeout(void)`
  - `verity_partition` (function, line 3289) `static int verity_partition(
                DissectedImage *di,
                PartitionDesigna...`
  - `dissected_image_decrypt` (function, line 3502) `int dissected_image_decrypt(
                DissectedImage *m,
                const char *root,...`
  - `dissected_image_decrypt_interactively` (function, line 3580) `int dissected_image_decrypt_interactively(
                DissectedImage *m,
                con...`
  - `decrypted_image_relinquish` (function, line 3631) `static int decrypted_image_relinquish(DecryptedImage *d)`
  - `dissected_image_relinquish` (function, line 3657) `int dissected_image_relinquish(DissectedImage *m)`
  - `image_filter_done` (function, line 3674) `void image_filter_done(ImageFilter *f)`
  - `image_filter_free` (function, line 3681) `ImageFilter *image_filter_free(ImageFilter *f)`
  - `image_filter_parse` (function, line 3689) `int image_filter_parse(const char *s, ImageFilter **ret)`
  - `build_auxiliary_path` (function, line 3736) `static char *build_auxiliary_path(const char *image, const char *suffix)`
  - `verity_settings_done` (function, line 3755) `void verity_settings_done(VeritySettings *v)`
  - `verity_settings_free` (function, line 3763) `VeritySettings* verity_settings_free(VeritySettings *v)`
  - `verity_settings_hash_func` (function, line 3771) `void verity_settings_hash_func(const VeritySettings *s, struct siphash *state)`
  - `verity_settings_compare_func` (function, line 3778) `int verity_settings_compare_func(const VeritySettings *x, const VeritySettings *y)`
  - `verity_settings_load` (function, line 3787) `int verity_settings_load(
                VeritySettings *verity,
                const char *ima...`
  - `verity_settings_copy` (function, line 3971) `int verity_settings_copy(VeritySettings *dest, const VeritySettings *source)`
  - `dissected_image_load_verity_sig_partition` (function, line 4008) `int dissected_image_load_verity_sig_partition(
                DissectedImage *m,
               ...`
  - `dissected_image_guess_verity_roothash` (function, line 4089) `int dissected_image_guess_verity_roothash(
                DissectedImage *m,
                Ver...`
  - `dissected_image_acquire_metadata` (function, line 4151) `int dissected_image_acquire_metadata(
                DissectedImage *m,
                int user...`
  - `FOREACH_STRING` (function, line 4298) `FOREACH_STRING(init,
                                               "/usr/lib/systemd/systemd",  ...`
  - `NULSTR_FOREACH` (function, line 4320) `default:
                                NULSTR_FOREACH(p, paths[k])`
  - `dissected_image_architecture` (function, line 4478) `Architecture dissected_image_architecture(DissectedImage *m)`
  - `dissected_image_is_portable` (function, line 4492) `bool dissected_image_is_portable(DissectedImage *m)`
  - `dissected_image_is_initrd` (function, line 4496) `bool dissected_image_is_initrd(DissectedImage *m)`
  - `dissect_loop_device` (function, line 4500) `int dissect_loop_device(
                LoopDevice *loop,
                const VeritySettings *...`
  - `dissect_loop_device_and_warn` (function, line 4544) `int dissect_loop_device_and_warn(
                LoopDevice *loop,
                const VerityS...`
  - `dissected_image_verity_candidate` (function, line 4562) `bool dissected_image_verity_candidate(const DissectedImage *image, PartitionDesignator partition_...`
  - `dissected_image_verity_ready` (function, line 4578) `bool dissected_image_verity_ready(const DissectedImage *image, PartitionDesignator partition_desi...`
  - `dissected_image_verity_sig_ready` (function, line 4596) `bool dissected_image_verity_sig_ready(const DissectedImage *image, PartitionDesignator partition_...`
  - `mount_options_set_and_consume` (function, line 4613) `int mount_options_set_and_consume(MountOptions **options, PartitionDesignator d, char *s)`
  - `mount_options_dup` (function, line 4628) `int mount_options_dup(const MountOptions *source, MountOptions **ret)`
  - `mount_options_to_string` (function, line 4649) `int mount_options_to_string(const MountOptions *mount_options, char **ret)`
  - `mount_options_free_all` (function, line 4667) `MountOptions* mount_options_free_all(MountOptions *options)`
  - `mount_options_from_designator` (function, line 4676) `const char* mount_options_from_designator(const MountOptions *options, PartitionDesignator design...`
  - `mount_image_privately_interactively` (function, line 4685) `int mount_image_privately_interactively(
                const char *image,
                const...`
  - `mount_options_relax_extension_release_checks` (function, line 4796) `static bool mount_options_relax_extension_release_checks(const MountOptions *options)`
  - `verity_dissect_and_mount` (function, line 4804) `int verity_dissect_and_mount(
                int src_fd,
                const char *src,
      ...`
  - `ENOCSI` (function, line 4968) `* check that it matches or return ENOCSI (which looks like error-no-class if one squints enough)....`
  - `extension_release_data_done` (function, line 5011) `void extension_release_data_done(ExtensionReleaseData *data)`
  - `get_common_dissect_directory` (function, line 5022) `int get_common_dissect_directory(char **ret)`
  - `partition_fields_done` (function, line 5067) `static void partition_fields_done(PartitionFields *f)`
  - `mount_image_reply_parameters_done` (function, line 5083) `static void mount_image_reply_parameters_done(MountImageReplyParameters *p)`
  - `mountfsd_connect` (function, line 5092) `int mountfsd_connect(sd_varlink **ret)`
  - `mountfsd_mount_image_fd` (function, line 5114) `int mountfsd_mount_image_fd(
                sd_varlink *vl,
                int image_fd,
      ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 5248) `JSON_VARIANT_ARRAY_FOREACH(i, p.partitions)`
  - `mountfsd_mount_image` (function, line 5322) `int mountfsd_mount_image(
                sd_varlink *vl,
                const char *path,
     ...`
  - `mountfsd_mount_directory_fd` (function, line 5356) `int mountfsd_mount_directory_fd(
                sd_varlink *vl,
                int directory_fd...`
  - `mountfsd_mount_directory` (function, line 5424) `int mountfsd_mount_directory(
                sd_varlink *vl,
                const char *path,
 ...`
  - `mountfsd_make_directory_fd` (function, line 5441) `int mountfsd_make_directory_fd(
                sd_varlink *vl,
                int parent_fd,
  ...`
  - `mountfsd_make_directory` (function, line 5500) `int mountfsd_make_directory(
                sd_varlink *vl,
                const char *path,
  ...`
  - `copy_tree_at_foreign` (function, line 5526) `int copy_tree_at_foreign(int source_fd, int target_fd, int userns_fd)`
  - `remove_tree_foreign` (function, line 5575) `int remove_tree_foreign(const char *path, int userns_fd)`
  - `N_DEVICE_NODE_LIST_ATTEMPTS` (macro, line 82)
  - `LUKS2_FIXED_HDR_SIZE` (macro, line 412)
  - `LUKS2_MAGIC` (macro, line 413)

## src/shared/dissect-image.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DissectedPartition` (struct, line 13)
  - `DissectedImage` (struct, line 86)
  - `MountOptions` (struct, line 115)
  - `VeritySettings` (struct, line 119)
  - `ImageFilter` (struct, line 137)
  - `ExtensionReleaseData` (struct, line 142)
  - `probe_filesystem` (function, line 159) `static inline int probe_filesystem(const char *path, char **ret_fstype)`
  - `dissected_image_is_bootable_os` (function, line 183) `static inline bool dissected_image_is_bootable_os(DissectedImage *m)`
  - `dissected_image_is_bootable_uefi` (function, line 187) `static inline bool dissected_image_is_bootable_uefi(DissectedImage *m)`
  - `verity_settings_set` (function, line 207) `static inline bool verity_settings_set(const VeritySettings *settings)`
  - `verity_settings_data_covers` (function, line 222) `static inline bool verity_settings_data_covers(const VeritySettings *verity, PartitionDesignator d)`
  - `dissected_partition_fstype` (function, line 263) `static inline const char* dissected_partition_fstype(const DissectedPartition *m)`
  - `DISSECTED_PARTITION_NULL` (macro, line 33)
  - `TAKE_PARTITION` (macro, line 41)
  - `VERITY_SETTINGS_DEFAULT` (macro, line 132)

## src/shared/dm-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `combined` (struct, line 14)
  - `dm_deferred_remove_cancel` (function, line 10) `int dm_deferred_remove_cancel(const char *name)`

## src/shared/dm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/dns-answer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_answer_item_free` (function, line 15) `static DnsAnswerItem *dns_answer_item_free(DnsAnswerItem *item)`
  - `dns_answer_item_hash_func` (function, line 28) `static void dns_answer_item_hash_func(const DnsAnswerItem *a, struct siphash *state)`
  - `dns_answer_item_compare_func` (function, line 37) `static int dns_answer_item_compare_func(const DnsAnswerItem *a, const DnsAnswerItem *b)`
  - `dns_answer_reserve_internal` (function, line 57) `static int dns_answer_reserve_internal(DnsAnswer *a, size_t n)`
  - `dns_answer_new` (function, line 73) `DnsAnswer *dns_answer_new(size_t n)`
  - `dns_answer_free` (function, line 99) `static DnsAnswer *dns_answer_free(DnsAnswer *a)`
  - `dns_answer_add_raw` (function, line 108) `static int dns_answer_add_raw(
                DnsAnswer *a,
                DnsResourceRecord *r...`
  - `dns_answer_add_raw_all` (function, line 148) `static int dns_answer_add_raw_all(DnsAnswer *a, DnsAnswer *source)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 152) `DNS_ANSWER_FOREACH_ITEM(item, source)`
  - `dns_answer_add_full` (function, line 167) `int dns_answer_add_full(
                DnsAnswer *a,
                DnsResourceRecord *rr,
   ...`
  - `dns_answer_add_all` (function, line 231) `static int dns_answer_add_all(DnsAnswer *a, DnsAnswer *b)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 235) `DNS_ANSWER_FOREACH_ITEM(item, b)`
  - `dns_answer_add_extend_full` (function, line 244) `int dns_answer_add_extend_full(
                DnsAnswer **a,
                DnsResourceRecord ...`
  - `dns_answer_add_soa` (function, line 264) `int dns_answer_add_soa(DnsAnswer *a, const char *name, uint32_t ttl, int ifindex)`
  - `dns_answer_match_key` (function, line 290) `int dns_answer_match_key(DnsAnswer *a, const DnsResourceKey *key, DnsAnswerFlags *ret_flags)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 298) `DNS_ANSWER_FOREACH_FLAGS(i, i_flags, a)`
  - `dns_answer_contains_nsec_or_nsec3` (function, line 322) `bool dns_answer_contains_nsec_or_nsec3(DnsAnswer *a)`
  - `dns_answer_contains_zone_nsec3` (function, line 332) `int dns_answer_contains_zone_nsec3(DnsAnswer *answer, const char *zone)`
  - `DNS_ANSWER_FOREACH` (function, line 338) `DNS_ANSWER_FOREACH(rr, answer)`
  - `dns_answer_contains` (function, line 359) `bool dns_answer_contains(DnsAnswer *answer, DnsResourceRecord *rr)`
  - `dns_answer_find_soa` (function, line 369) `int dns_answer_find_soa(
                DnsAnswer *a,
                const DnsResourceKey *key,...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 385) `DNS_ANSWER_FOREACH_FLAGS(rr, rr_flags, a)`
  - `dns_answer_find_cname_or_dname` (function, line 423) `int dns_answer_find_cname_or_dname(
                DnsAnswer *a,
                const DnsResour...`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 439) `DNS_ANSWER_FOREACH_FLAGS(rr, rr_flags, a)`
  - `dns_answer_merge` (function, line 460) `int dns_answer_merge(DnsAnswer *a, DnsAnswer *b, DnsAnswer **ret)`
  - `dns_answer_extend` (function, line 498) `int dns_answer_extend(DnsAnswer **a, DnsAnswer *b)`
  - `dns_answer_remove_by_key` (function, line 512) `int dns_answer_remove_by_key(DnsAnswer **a, const DnsResourceKey *key)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 522) `DNS_ANSWER_FOREACH_ITEM(item, *a)`
  - `dns_answer_remove_by_rr` (function, line 541) `int dns_answer_remove_by_rr(DnsAnswer **a, DnsResourceRecord *rr)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 552) `DNS_ANSWER_FOREACH_ITEM(item, *a)`
  - `dns_answer_remove_by_answer_keys` (function, line 571) `int dns_answer_remove_by_answer_keys(DnsAnswer **a, DnsAnswer *b)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 578) `DNS_ANSWER_FOREACH_ITEM(item, b)`
  - `dns_answer_copy_by_key` (function, line 597) `int dns_answer_copy_by_key(
                DnsAnswer **a,
                DnsAnswer *source,
   ...`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 612) `DNS_ANSWER_FOREACH_ITEM(item, source)`
  - `dns_answer_move_by_key` (function, line 628) `int dns_answer_move_by_key(
                DnsAnswer **to,
                DnsAnswer **from,
   ...`
  - `dns_answer_order_by_scope` (function, line 648) `void dns_answer_order_by_scope(DnsAnswer *a, bool prefer_link_local)`
  - `dns_answer_reserve` (function, line 681) `int dns_answer_reserve(DnsAnswer **a, size_t n_free)`
  - `dns_answer_reserve_or_clone` (function, line 704) `int dns_answer_reserve_or_clone(DnsAnswer **a, size_t n_free)`
  - `dns_answer_dump` (function, line 736) `void dns_answer_dump(DnsAnswer *answer, FILE *f)`
  - `DNS_ANSWER_FOREACH_ITEM` (function, line 741) `DNS_ANSWER_FOREACH_ITEM(item, answer)`
  - `dns_answer_has_dname_for_cname` (function, line 781) `int dns_answer_has_dname_for_cname(DnsAnswer *a, DnsResourceRecord *cname)`
  - `DNS_ANSWER_FOREACH` (function, line 793) `DNS_ANSWER_FOREACH(rr, a)`
  - `dns_answer_randomize` (function, line 817) `void dns_answer_randomize(DnsAnswer *a)`
  - `dns_answer_min_ttl` (function, line 852) `uint32_t dns_answer_min_ttl(DnsAnswer *a)`
  - `DNS_ANSWER_FOREACH` (function, line 858) `DNS_ANSWER_FOREACH(rr, a)`
  - `dns_answer_to_json` (function, line 871) `int dns_answer_to_json(DnsAnswer *answer, sd_json_variant **ret)`
  - `DNS_ANSWER_FOREACH` (function, line 879) `DNS_ANSWER_FOREACH(rr, answer)`

## src/shared/dns-answer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsAnswerItem` (struct, line 28)
  - `DnsAnswer` (struct, line 37)
  - `DnsAnswerIterator` (struct, line 110)
  - `dns_answer_add_extend` (function, line 81) `static inline int dns_answer_add_extend(DnsAnswer **a, DnsResourceRecord *rr,
                   ...`
  - `dns_answer_add` (function, line 86) `static inline int dns_answer_add(DnsAnswer *a, DnsResourceRecord *rr,
                           ...`
  - `dns_answer_size` (function, line 91) `static inline size_t dns_answer_size(DnsAnswer *a)`
  - `dns_answer_isempty` (function, line 95) `static inline bool dns_answer_isempty(DnsAnswer *a)`
  - `DNS_ANSWER_REPLACE` (macro, line 44)
  - `_DNS_ANSWER_FOREACH` (macro, line 115)
  - `DNS_ANSWER_FOREACH` (macro, line 121)
  - `_DNS_ANSWER_FOREACH_IFINDEX` (macro, line 123)
  - `DNS_ANSWER_FOREACH_IFINDEX` (macro, line 129)
  - `_DNS_ANSWER_FOREACH_FLAGS` (macro, line 131)
  - `DNS_ANSWER_FOREACH_FLAGS` (macro, line 137)
  - `_DNS_ANSWER_FOREACH_ITEM` (macro, line 139)
  - `DNS_ANSWER_FOREACH_ITEM` (macro, line 145)

## src/shared/dns-configuration.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_server_free` (function, line 16) `DNSServer* dns_server_free(DNSServer *s)`
  - `dispatch_dns_server` (function, line 34) `static int dispatch_dns_server(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `dispatch_dns_server_array` (function, line 68) `static int dispatch_dns_server_array(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 74) `JSON_VARIANT_ARRAY_FOREACH(v, variant)`
  - `search_domain_free` (function, line 92) `SearchDomain* search_domain_free(SearchDomain *d)`
  - `dispatch_search_domain` (function, line 109) `static int dispatch_search_domain(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `dispatch_search_domain_array` (function, line 133) `static int dispatch_search_domain_array(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 139) `JSON_VARIANT_ARRAY_FOREACH(v, variant)`
  - `dns_scope_free` (function, line 157) `DNSScope* dns_scope_free(DNSScope *s)`
  - `dispatch_dns_scope` (function, line 177) `static int dispatch_dns_scope(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `dispatch_dns_scope_array` (function, line 203) `static int dispatch_dns_scope_array(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 209) `JSON_VARIANT_ARRAY_FOREACH(v, variant)`
  - `dns_configuration_free` (function, line 226) `DNSConfiguration* dns_configuration_free(DNSConfiguration *c)`
  - `dispatch_dns_configuration` (function, line 255) `static int dispatch_dns_configuration(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `dns_configuration_from_json` (function, line 295) `int dns_configuration_from_json(sd_json_variant *variant, DNSConfiguration **ret)`
  - `dns_is_accessible` (function, line 299) `bool dns_is_accessible(DNSConfiguration *c)`
  - `dns_configuration_contains_search_domain` (function, line 315) `bool dns_configuration_contains_search_domain(DNSConfiguration *c, const char *domain)`

## src/shared/dns-configuration.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DNSServer` (struct, line 9)
  - `SearchDomain` (struct, line 22)
  - `DNSScope` (struct, line 28)
  - `DNSConfiguration` (struct, line 43)

## src/shared/dns-domain.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_label_unescape` (function, line 23) `int dns_label_unescape(const char **name, char *dest, size_t sz, DNSLabelFlags flags)`
  - `dns_label_escape` (function, line 211) `int dns_label_escape(const char *p, size_t l, char *dest, size_t sz)`
  - `ascii_isdigit` (function, line 243) `ascii_isdigit(*p) ||
                           ascii_isalpha(*p))`
  - `dns_label_escape_new` (function, line 276) `int dns_label_escape_new(const char *p, size_t l, char **ret)`
  - `dns_name_parent` (function, line 299) `int dns_name_parent(const char **name)`
  - `dns_name_concat` (function, line 303) `int dns_name_concat(const char *a, const char *b, DNSLabelFlags flags, char **ret)`
  - `dns_name_hash_func` (function, line 388) `void dns_name_hash_func(const char *name, struct siphash *state)`
  - `dns_name_compare_func` (function, line 411) `int dns_name_compare_func(const char *a, const char *b)`
  - `dns_name_equal` (function, line 451) `int dns_name_equal(const char *x, const char *y)`
  - `dns_name_endswith` (function, line 478) `int dns_name_endswith(const char *name, const char *suffix)`
  - `dns_name_startswith` (function, line 516) `int dns_name_startswith(const char *name, const char *prefix)`
  - `dns_name_change_suffix` (function, line 546) `int dns_name_change_suffix(const char *name, const char *old_suffix, const char *new_suffix, char...`
  - `dns_name_between` (function, line 599) `int dns_name_between(const char *a, const char *b, const char *c)`
  - `dns_name_reverse` (function, line 624) `int dns_name_reverse(int family, const union in_addr_union *a, char **ret)`
  - `dns_name_address` (function, line 653) `int dns_name_address(const char *p, int *ret_family, union in_addr_union *ret)`
  - `FOREACH_ELEMENT` (function, line 666) `FOREACH_ELEMENT(i, a)`
  - `dns_name_is_root` (function, line 741) `bool dns_name_is_root(const char *name)`
  - `dns_name_is_single_label` (function, line 750) `bool dns_name_is_single_label(const char *name)`
  - `dns_name_to_wire_format` (function, line 764) `int dns_name_to_wire_format(const char *domain, uint8_t *buffer, size_t len, bool canonical)`
  - `dns_name_from_wire_format` (function, line 813) `int dns_name_from_wire_format(const uint8_t **data, size_t *len, char **ret)`
  - `srv_type_label_is_valid` (function, line 883) `static bool srv_type_label_is_valid(const char *label, size_t n)`
  - `dns_srv_type_is_valid` (function, line 906) `bool dns_srv_type_is_valid(const char *name)`
  - `dnssd_srv_type_is_valid` (function, line 936) `bool dnssd_srv_type_is_valid(const char *name)`
  - `dns_service_name_is_valid` (function, line 942) `bool dns_service_name_is_valid(const char *name)`
  - `dns_subtype_name_is_valid` (function, line 965) `bool dns_subtype_name_is_valid(const char *name)`
  - `dns_service_join` (function, line 988) `int dns_service_join(const char *name, const char *type, const char *domain, char **ret)`
  - `dns_service_name_label_is_valid` (function, line 1017) `static bool dns_service_name_label_is_valid(const char *label, size_t n)`
  - `dns_service_split` (function, line 1029) `int dns_service_split(const char *joined, char **ret_name, char **ret_type, char **ret_domain)`
  - `dns_name_build_suffix_table` (function, line 1119) `static int dns_name_build_suffix_table(const char *name, const char *table[])`
  - `dns_name_suffix` (function, line 1143) `int dns_name_suffix(const char *name, unsigned n_labels, const char **ret)`
  - `dns_name_skip` (function, line 1161) `int dns_name_skip(const char *a, unsigned n_labels, const char **ret)`
  - `dns_name_count_labels` (function, line 1181) `int dns_name_count_labels(const char *name)`
  - `dns_name_equal_skip` (function, line 1203) `int dns_name_equal_skip(const char *a, unsigned n_labels, const char *b)`
  - `dns_name_common_suffix` (function, line 1216) `int dns_name_common_suffix(const char *a, const char *b, const char **ret)`
  - `dns_name_apply_idna` (function, line 1262) `int dns_name_apply_idna(const char *name, char **ret)`
  - `dns_name_is_valid_or_address` (function, line 1330) `int dns_name_is_valid_or_address(const char *name)`
  - `dns_name_dot_suffixed` (function, line 1342) `int dns_name_dot_suffixed(const char *name)`
  - `dns_name_dont_resolve` (function, line 1358) `bool dns_name_dont_resolve(const char *name)`

## src/shared/dns-domain.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dns_name_normalize` (function, line 20) `static inline int dns_name_normalize(const char *s, DNSLabelFlags flags, char **ret)`
  - `dns_name_is_valid` (function, line 25) `static inline int dns_name_is_valid(const char *s)`
  - `dns_name_is_valid_ldh` (function, line 37) `static inline int dns_name_is_valid_ldh(const char *s)`

## src/shared/dns-packet.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DnsPacketRewinder` (struct, line 26)
  - `rewind_dns_packet` (function, line 30) `static void rewind_dns_packet(DnsPacketRewinder *rewinder)`
  - `dns_packet_rcode` (function, line 41) `uint16_t dns_packet_rcode(DnsPacket *p)`
  - `dns_packet_payload_size_max` (function, line 54) `uint16_t dns_packet_payload_size_max(DnsPacket *p)`
  - `dns_packet_do` (function, line 68) `bool dns_packet_do(DnsPacket *p)`
  - `dns_packet_version_supported` (function, line 77) `bool dns_packet_version_supported(DnsPacket *p)`
  - `dns_packet_new` (function, line 89) `int dns_packet_new(
                DnsPacket **ret,
                DnsProtocol protocol,
      ...`
  - `dns_packet_set_flags` (function, line 148) `void dns_packet_set_flags(DnsPacket *p, bool dnssec_checking_disabled, bool truncated)`
  - `dns_packet_new_query` (function, line 198) `int dns_packet_new_query(DnsPacket **ret, DnsProtocol protocol, size_t min_alloc_dsize, bool dnss...`
  - `dns_packet_dup` (function, line 217) `int dns_packet_dup(DnsPacket **ret, DnsPacket *p)`
  - `dns_packet_ref` (function, line 249) `DnsPacket *dns_packet_ref(DnsPacket *p)`
  - `dns_packet_free` (function, line 261) `static void dns_packet_free(DnsPacket *p)`
  - `dns_packet_unref` (function, line 280) `DnsPacket *dns_packet_unref(DnsPacket *p)`
  - `dns_packet_validate` (function, line 295) `int dns_packet_validate(DnsPacket *p)`
  - `dns_packet_validate_reply` (function, line 307) `int dns_packet_validate_reply(DnsPacket *p)`
  - `dns_packet_validate_query` (function, line 345) `int dns_packet_validate_query(DnsPacket *p)`
  - `dns_packet_extend` (function, line 414) `static int dns_packet_extend(DnsPacket *p, size_t add, void **ret, size_t *start)`
  - `dns_packet_truncate` (function, line 459) `void dns_packet_truncate(DnsPacket *p, size_t sz)`
  - `HASHMAP_FOREACH_KEY` (function, line 468) `HASHMAP_FOREACH_KEY(n, s, p->names)`
  - `dns_packet_append_blob` (function, line 480) `int dns_packet_append_blob(DnsPacket *p, const void *d, size_t l, size_t *start)`
  - `dns_packet_append_uint8` (function, line 494) `int dns_packet_append_uint8(DnsPacket *p, uint8_t v, size_t *start)`
  - `dns_packet_append_uint16` (function, line 509) `int dns_packet_append_uint16(DnsPacket *p, uint16_t v, size_t *start)`
  - `dns_packet_append_uint32` (function, line 524) `int dns_packet_append_uint32(DnsPacket *p, uint32_t v, size_t *start)`
  - `dns_packet_append_string` (function, line 539) `int dns_packet_append_string(DnsPacket *p, const char *s, size_t *start)`
  - `dns_packet_append_raw_string` (function, line 546) `int dns_packet_append_raw_string(DnsPacket *p, const void *s, size_t size, size_t *start)`
  - `dns_packet_append_label` (function, line 567) `int dns_packet_append_label(DnsPacket *p, const char *d, size_t l, bool canonical_candidate, size...`
  - `dns_packet_append_name` (function, line 602) `int dns_packet_append_name(
                DnsPacket *p,
                const char *name,
     ...`
  - `FOREACH_ARRAY` (function, line 690) `FOREACH_ARRAY(s, added_entries, n_added_entries)`
  - `dns_packet_append_key` (function, line 698) `int dns_packet_append_key(DnsPacket *p, const DnsResourceKey *k, const DnsAnswerFlags flags, size...`
  - `dns_packet_append_type_window` (function, line 731) `static int dns_packet_append_type_window(DnsPacket *p, uint8_t window, uint8_t length, const uint...`
  - `dns_packet_append_types` (function, line 762) `static int dns_packet_append_types(DnsPacket *p, Bitmap *types, size_t *start)`
  - `BITMAP_FOREACH` (function, line 774) `BITMAP_FOREACH(n, types)`
  - `dns_packet_append_opt` (function, line 808) `int dns_packet_append_opt(
                DnsPacket *p,
                uint16_t max_udp_size,
 ...`
  - `dns_packet_truncate_opt` (function, line 937) `int dns_packet_truncate_opt(DnsPacket *p)`
  - `dns_packet_append_rr` (function, line 958) `int dns_packet_append_rr(DnsPacket *p, const DnsResourceRecord *rr, const DnsAnswerFlags flags, s...`
  - `LIST_FOREACH` (function, line 1032) `LIST_FOREACH(items, i, rr->txt.items)`
  - `LIST_FOREACH` (function, line 1264) `LIST_FOREACH(params, i, rr->svcb.params)`
  - `dns_packet_append_question` (function, line 1351) `int dns_packet_append_question(DnsPacket *p, DnsQuestion *q)`
  - `DNS_QUESTION_FOREACH` (function, line 1357) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_packet_append_answer` (function, line 1366) `int dns_packet_append_answer(DnsPacket *p, DnsAnswer *a, unsigned *completed)`
  - `DNS_ANSWER_FOREACH_FLAGS` (function, line 1373) `DNS_ANSWER_FOREACH_FLAGS(rr, flags, a)`
  - `dns_packet_read` (function, line 1385) `int dns_packet_read(DnsPacket *p, size_t sz, const void **ret, size_t *start)`
  - `dns_packet_rewind` (function, line 1402) `void dns_packet_rewind(DnsPacket *p, size_t idx)`
  - `dns_packet_read_blob` (function, line 1410) `int dns_packet_read_blob(DnsPacket *p, void *d, size_t sz, size_t *start)`
  - `dns_packet_read_memdup` (function, line 1425) `static int dns_packet_read_memdup(
                DnsPacket *p, size_t size,
                voi...`
  - `dns_packet_read_uint8` (function, line 1461) `int dns_packet_read_uint8(DnsPacket *p, uint8_t *ret, size_t *start)`
  - `dns_packet_read_uint16` (function, line 1475) `int dns_packet_read_uint16(DnsPacket *p, uint16_t *ret, size_t *start)`
  - `dns_packet_read_uint32` (function, line 1491) `int dns_packet_read_uint32(DnsPacket *p, uint32_t *ret, size_t *start)`
  - `dns_packet_read_string` (function, line 1506) `int dns_packet_read_string(DnsPacket *p, char **ret, size_t *start)`
  - `dns_packet_read_raw_string` (function, line 1539) `int dns_packet_read_raw_string(DnsPacket *p, const void **ret, size_t *size, size_t *start)`
  - `dns_packet_read_name` (function, line 1563) `int dns_packet_read_name(
                DnsPacket *p,
                char **ret,
             ...`
  - `dns_packet_read_type_window` (function, line 1660) `static int dns_packet_read_type_window(DnsPacket *p, Bitmap **types, size_t *start)`
  - `dns_packet_read_type_windows` (function, line 1727) `static int dns_packet_read_type_windows(DnsPacket *p, Bitmap **types, size_t size, size_t *start)`
  - `dns_packet_read_key` (function, line 1753) `int dns_packet_read_key(
                DnsPacket *p,
                DnsResourceKey **ret,
    ...`
  - `loc_size_ok` (function, line 1808) `static bool loc_size_ok(uint8_t size)`
  - `dns_svc_param_is_valid` (function, line 1814) `static bool dns_svc_param_is_valid(DnsSvcParam *i)`
  - `dns_packet_read_rr` (function, line 1849) `int dns_packet_read_rr(
                DnsPacket *p,
                DnsResourceRecord **ret,
  ...`
  - `opt_is_good` (function, line 2393) `static bool opt_is_good(DnsResourceRecord *rr, bool *rfc6975)`
  - `dns_packet_extract_question` (function, line 2437) `static int dns_packet_extract_question(DnsPacket *p, DnsQuestion **ret_question)`
  - `dns_packet_extract_answer` (function, line 2488) `static int dns_packet_extract_answer(DnsPacket *p, DnsAnswer **ret_answer)`
  - `dns_packet_extract` (function, line 2635) `int dns_packet_extract(DnsPacket *p)`
  - `dns_packet_is_reply_for` (function, line 2670) `int dns_packet_is_reply_for(DnsPacket *p, const DnsResourceKey *key)`
  - `dns_packet_patch_max_udp_size` (function, line 2697) `int dns_packet_patch_max_udp_size(DnsPacket *p, uint16_t max_udp_size)`
  - `patch_rr` (function, line 2711) `static int patch_rr(DnsPacket *p, usec_t age)`
  - `dns_packet_patch_ttls` (function, line 2753) `int dns_packet_patch_ttls(DnsPacket *p, usec_t timestamp)`
  - `dns_packet_hash_func` (function, line 2793) `static void dns_packet_hash_func(const DnsPacket *s, struct siphash *state)`
  - `dns_packet_compare_func` (function, line 2800) `static int dns_packet_compare_func(const DnsPacket *x, const DnsPacket *y)`
  - `dns_packet_equal` (function, line 2812) `bool dns_packet_equal(const DnsPacket *a, const DnsPacket *b)`
  - `dns_packet_ede_rcode` (function, line 2816) `int dns_packet_ede_rcode(DnsPacket *p, int *ret_ede_rcode, char **ret_ede_msg)`
  - `dns_ede_rcode_is_dnssec` (function, line 2880) `bool dns_ede_rcode_is_dnssec(int ede_rcode)`
  - `dns_packet_has_nsid_request` (function, line 2895) `int dns_packet_has_nsid_request(DnsPacket *p)`
  - `dns_packet_size_unfragmented` (function, line 2941) `size_t dns_packet_size_unfragmented(DnsPacket *p)`
  - `format_dns_svc_param_key` (function, line 2968) `const char* format_dns_svc_param_key(uint16_t i, char buf[static DECIMAL_STR_MAX(uint16_t)+3])`
  - `format_dns_rcode` (function, line 3000) `const char* format_dns_rcode(int i, char buf[static DECIMAL_STR_MAX(int)])`
  - `format_dns_ede_rcode` (function, line 3042) `const char* format_dns_ede_rcode(int i, char buf[static DECIMAL_STR_MAX(int)])`
  - `EDNS0_OPT_DO` (macro, line 21)
  - `REWINDER_INIT` (macro, line 35)
  - `CANCEL_REWINDER` (macro, line 40)

## src/shared/dns-packet.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsPacketHeader` (struct, line 22)
  - `DnsPacket` (struct, line 54)
  - `DNS_PACKET_DATA` (function, line 85) `static inline uint8_t* DNS_PACKET_DATA(const DnsPacket *p)`
  - `DNS_PACKET_IS_FRAGMENTED` (function, line 115) `static inline bool DNS_PACKET_IS_FRAGMENTED(DnsPacket *p)`
  - `DNS_PACKET_RRCOUNT` (function, line 143) `static inline unsigned DNS_PACKET_RRCOUNT(DnsPacket *p)`
  - `SD_RESOLVED_FLAGS_MAKE` (function, line 347) `static inline uint64_t SD_RESOLVED_FLAGS_MAKE(
                DnsProtocol protocol,
            ...`
  - `dns_packet_size_max` (function, line 374) `static inline size_t dns_packet_size_max(DnsPacket *p)`
  - `udp_header_size` (function, line 384) `static inline size_t udp_header_size(int af)`
  - `DNS_PACKET_HEADER_SIZE` (macro, line 30)
  - `UDP4_PACKET_HEADER_SIZE` (macro, line 32)
  - `UDP6_PACKET_HEADER_SIZE` (macro, line 33)
  - `DNS_PACKET_SIZE_MAX` (macro, line 42)
  - `DNS_PACKET_SIZE_START` (macro, line 46)
  - `DNS_PACKET_UNICAST_SIZE_MAX` (macro, line 49)
  - `DNS_PACKET_UNICAST_SIZE_LARGE_MAX` (macro, line 52)
  - `DNS_PACKET_HEADER` (macro, line 95)
  - `DNS_PACKET_ID` (macro, line 97)
  - `DNS_PACKET_QR` (macro, line 98)
  - `DNS_PACKET_OPCODE` (macro, line 99)
  - `DNS_PACKET_AA` (macro, line 100)
  - `DNS_PACKET_TC` (macro, line 101)
  - `DNS_PACKET_RD` (macro, line 102)
  - `DNS_PACKET_RA` (macro, line 103)
  - `DNS_PACKET_AD` (macro, line 104)
  - `DNS_PACKET_CD` (macro, line 105)
  - `DNS_PACKET_FLAG_CD` (macro, line 106)
  - `DNS_PACKET_FLAG_AD` (macro, line 108)
  - `DNS_PACKET_FLAG_TC` (macro, line 109)
  - `DNS_PACKET_LLMNR_C` (macro, line 125)
  - `DNS_PACKET_LLMNR_T` (macro, line 126)
  - `DNS_PACKET_QDCOUNT` (macro, line 127)
  - `DNS_PACKET_ANCOUNT` (macro, line 129)
  - `DNS_PACKET_NSCOUNT` (macro, line 130)
  - `DNS_PACKET_ARCOUNT` (macro, line 131)
  - `DNS_PACKET_MAKE_FLAGS` (macro, line 132)
  - `DNS_PACKET_REPLACE` (macro, line 162)
  - `FORMAT_DNS_RCODE` (macro, line 313)
  - `FORMAT_DNS_EDE_RCODE` (macro, line 317)
  - `LLMNR_MULTICAST_IPV4_ADDRESS` (macro, line 320)
  - `LLMNR_MULTICAST_IPV6_ADDRESS` (macro, line 322)
  - `MDNS_MULTICAST_IPV4_ADDRESS` (macro, line 323)
  - `MDNS_MULTICAST_IPV6_ADDRESS` (macro, line 325)
  - `FORMAT_DNS_SVC_PARAM_KEY` (macro, line 346)

## src/shared/dns-question.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_question_new` (function, line 13) `DnsQuestion *dns_question_new(size_t n)`
  - `dns_question_free` (function, line 29) `static DnsQuestion *dns_question_free(DnsQuestion *q)`
  - `dns_question_add_raw` (function, line 42) `int dns_question_add_raw(DnsQuestion *q, DnsResourceKey *key, DnsQuestionFlags flags)`
  - `dns_question_add_raw_all` (function, line 58) `static int dns_question_add_raw_all(DnsQuestion *a, DnsQuestion *b)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 62) `DNS_QUESTION_FOREACH_ITEM(item, b)`
  - `dns_question_add` (function, line 71) `int dns_question_add(DnsQuestion *q, DnsResourceKey *key, DnsQuestionFlags flags)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 80) `DNS_QUESTION_FOREACH_ITEM(item, q)`
  - `dns_question_add_all` (function, line 91) `static int dns_question_add_all(DnsQuestion *a, DnsQuestion *b)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 95) `DNS_QUESTION_FOREACH_ITEM(item, b)`
  - `dns_question_matches_rr` (function, line 104) `int dns_question_matches_rr(DnsQuestion *q, DnsResourceRecord *rr, const char *search_domain)`
  - `DNS_QUESTION_FOREACH` (function, line 113) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_question_matches_cname_or_dname` (function, line 122) `int dns_question_matches_cname_or_dname(DnsQuestion *q, DnsResourceRecord *rr, const char *search...`
  - `DNS_QUESTION_FOREACH` (function, line 134) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_question_is_valid_for_query` (function, line 147) `int dns_question_is_valid_for_query(DnsQuestion *q)`
  - `dns_question_contains_key` (function, line 182) `int dns_question_contains_key(DnsQuestion *q, const DnsResourceKey *k)`
  - `dns_question_contains_item` (function, line 200) `static int dns_question_contains_item(DnsQuestion *q, const DnsQuestionItem *i)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 206) `DNS_QUESTION_FOREACH_ITEM(item, q)`
  - `dns_question_is_equal` (function, line 217) `int dns_question_is_equal(DnsQuestion *a, DnsQuestion *b)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 231) `DNS_QUESTION_FOREACH_ITEM(item, a)`
  - `DNS_QUESTION_FOREACH_ITEM` (function, line 237) `DNS_QUESTION_FOREACH_ITEM(item, b)`
  - `dns_question_cname_redirect` (function, line 245) `int dns_question_cname_redirect(DnsQuestion *q, const DnsResourceRecord *cname, DnsQuestion **ret)`
  - `DNS_QUESTION_FOREACH` (function, line 260) `DNS_QUESTION_FOREACH(key, q)`
  - `DNS_QUESTION_FOREACH` (function, line 298) `DNS_QUESTION_FOREACH(key, q)`
  - `dns_question_first_name` (function, line 314) `const char* dns_question_first_name(DnsQuestion *q)`
  - `dns_question_new_address` (function, line 325) `int dns_question_new_address(DnsQuestion **ret, int family, const char *name, bool convert_idna)`
  - `dns_question_new_reverse` (function, line 388) `int dns_question_new_reverse(DnsQuestion **ret, int family, const union in_addr_union *a)`
  - `dns_question_new_service_pointer` (function, line 423) `int dns_question_new_service_pointer(DnsQuestion **ret, const char *type, const char *domain, boo...`
  - `dns_question_new_service` (function, line 470) `int dns_question_new_service(
                DnsQuestion **ret,
                const char *serv...`
  - `dns_question_dump` (function, line 557) `void dns_question_dump(DnsQuestion *question, FILE *f)`
  - `DNS_QUESTION_FOREACH` (function, line 562) `DNS_QUESTION_FOREACH(k, question)`
  - `dns_question_merge` (function, line 571) `int dns_question_merge(DnsQuestion *a, DnsQuestion *b, DnsQuestion **ret)`
  - `dns_json_dispatch_question` (function, line 603) `int dns_json_dispatch_question(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 617) `JSON_VARIANT_ARRAY_FOREACH(i, variant)`

## src/shared/dns-question.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsQuestionItem` (struct, line 14)
  - `DnsQuestion` (struct, line 19)
  - `dns_question_first_key` (function, line 47) `static inline DnsResourceKey *dns_question_first_key(DnsQuestion *q)`
  - `dns_question_size` (function, line 51) `static inline size_t dns_question_size(DnsQuestion *q)`
  - `dns_question_isempty` (function, line 55) `static inline bool dns_question_isempty(DnsQuestion *q)`
  - `_DNS_QUESTION_FOREACH` (macro, line 65)
  - `DNS_QUESTION_FOREACH` (macro, line 73)
  - `_DNS_QUESTION_FOREACH_ITEM` (macro, line 75)
  - `DNS_QUESTION_FOREACH_ITEM` (macro, line 83)

## src/shared/dns-rr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `params` (struct, line 2192)
  - `dns_resource_key_new` (function, line 24) `DnsResourceKey* dns_resource_key_new(uint16_t class, uint16_t type, const char *name)`
  - `dns_resource_key_new_redirect` (function, line 44) `DnsResourceKey* dns_resource_key_new_redirect(const DnsResourceKey *key, const DnsResourceRecord ...`
  - `dns_resource_key_new_append_suffix` (function, line 73) `int dns_resource_key_new_append_suffix(DnsResourceKey **ret, DnsResourceKey *key, char *name)`
  - `dns_resource_key_new_consume` (function, line 101) `DnsResourceKey* dns_resource_key_new_consume(uint16_t class, uint16_t type, char *name)`
  - `dns_resource_key_ref` (function, line 120) `DnsResourceKey* dns_resource_key_ref(DnsResourceKey *k)`
  - `dns_resource_key_unref` (function, line 135) `DnsResourceKey* dns_resource_key_unref(DnsResourceKey *k)`
  - `dns_resource_key_name` (function, line 151) `const char* dns_resource_key_name(const DnsResourceKey *key)`
  - `dns_resource_key_is_address` (function, line 168) `bool dns_resource_key_is_address(const DnsResourceKey *key)`
  - `dns_resource_key_is_dnssd_ptr` (function, line 176) `bool dns_resource_key_is_dnssd_ptr(const DnsResourceKey *key)`
  - `dns_resource_key_is_dnssd_two_label_ptr` (function, line 189) `bool dns_resource_key_is_dnssd_two_label_ptr(const DnsResourceKey *key)`
  - `dns_resource_key_equal` (function, line 206) `int dns_resource_key_equal(const DnsResourceKey *a, const DnsResourceKey *b)`
  - `dns_resource_key_match_rr` (function, line 225) `int dns_resource_key_match_rr(const DnsResourceKey *key, DnsResourceRecord *rr, const char *searc...`
  - `dns_resource_key_match_cname_or_dname` (function, line 261) `int dns_resource_key_match_cname_or_dname(const DnsResourceKey *key, const DnsResourceKey *cname,...`
  - `dns_resource_key_match_soa` (function, line 299) `int dns_resource_key_match_soa(const DnsResourceKey *key, const DnsResourceKey *soa)`
  - `dns_resource_key_hash_func` (function, line 314) `void dns_resource_key_hash_func(const DnsResourceKey *k, struct siphash *state)`
  - `dns_resource_key_compare_func` (function, line 322) `int dns_resource_key_compare_func(const DnsResourceKey *x, const DnsResourceKey *y)`
  - `dns_resource_key_to_string` (function, line 338) `char* dns_resource_key_to_string(const DnsResourceKey *key, char *buf, size_t buf_size)`
  - `dns_resource_key_reduce` (function, line 356) `bool dns_resource_key_reduce(DnsResourceKey **a, DnsResourceKey **b)`
  - `dns_resource_record_new` (function, line 393) `DnsResourceRecord* dns_resource_record_new(DnsResourceKey *key)`
  - `dns_resource_record_new_full` (function, line 411) `DnsResourceRecord* dns_resource_record_new_full(uint16_t class, uint16_t type, const char *name)`
  - `dns_resource_record_free` (function, line 421) `static DnsResourceRecord* dns_resource_record_free(DnsResourceRecord *rr)`
  - `dns_resource_record_new_reverse` (function, line 531) `int dns_resource_record_new_reverse(DnsResourceRecord **ret, int family, const union in_addr_unio...`
  - `dns_resource_record_new_address` (function, line 564) `int dns_resource_record_new_address(DnsResourceRecord **ret, int family, const union in_addr_unio...`
  - `memcmp_safe` (function, line 597) `memcmp_safe((a).field, (b).field, (a).field ## _size) == 0)

int dns_resource_record_payload_equa...`
  - `dns_resource_record_equal` (function, line 750) `int dns_resource_record_equal(const DnsResourceRecord *a, const DnsResourceRecord *b)`
  - `format_location` (function, line 766) `static char* format_location(uint32_t latitude, uint32_t longitude, uint32_t altitude,
          ...`
  - `format_timestamp_dns` (function, line 797) `static int format_timestamp_dns(char *buf, size_t l, time_t sec)`
  - `format_types` (function, line 814) `static char *format_types(Bitmap *types)`
  - `BITMAP_FOREACH` (function, line 820) `BITMAP_FOREACH(type, types)`
  - `format_txt` (function, line 836) `static char *format_txt(DnsTxtItem *first)`
  - `LIST_FOREACH` (function, line 847) `LIST_FOREACH(items, i, first)`
  - `format_svc_param_value` (function, line 870) `static char *format_svc_param_value(DnsSvcParam *i)`
  - `format_svc_param` (function, line 939) `static char *format_svc_param(DnsSvcParam *i)`
  - `format_svc_params` (function, line 955) `static char *format_svc_params(DnsSvcParam *first)`
  - `LIST_FOREACH` (function, line 958) `LIST_FOREACH(params, i, first)`
  - `dnssec_keytag` (function, line 969) `uint16_t dnssec_keytag(DnsResourceRecord *dnskey, bool mask_revoke)`
  - `dns_resource_record_to_string` (function, line 995) `const char* dns_resource_record_to_string(DnsResourceRecord *rr)`
  - `dns_resource_record_payload` (function, line 1381) `ssize_t dns_resource_record_payload(DnsResourceRecord *rr, const void **ret)`
  - `dns_resource_record_to_wire_format` (function, line 1427) `int dns_resource_record_to_wire_format(DnsResourceRecord *rr, bool canonical)`
  - `dns_resource_record_signer` (function, line 1469) `int dns_resource_record_signer(DnsResourceRecord *rr, const char **ret)`
  - `dns_resource_record_source` (function, line 1492) `int dns_resource_record_source(DnsResourceRecord *rr, const char **ret)`
  - `dns_resource_record_is_signer` (function, line 1515) `int dns_resource_record_is_signer(DnsResourceRecord *rr, const char *zone)`
  - `dns_resource_record_is_synthetic` (function, line 1528) `int dns_resource_record_is_synthetic(DnsResourceRecord *rr)`
  - `dns_resource_record_hash_func` (function, line 1551) `void dns_resource_record_hash_func(const DnsResourceRecord *rr, struct siphash *state)`
  - `LIST_FOREACH` (function, line 1580) `LIST_FOREACH(items, j, rr->txt.items)`
  - `LIST_FOREACH` (function, line 1682) `LIST_FOREACH(params, j, rr->svcb.params)`
  - `dns_resource_record_compare_func` (function, line 1708) `int dns_resource_record_compare_func(const DnsResourceRecord *x, const DnsResourceRecord *y)`
  - `dns_resource_record_copy` (function, line 1739) `DnsResourceRecord *dns_resource_record_copy(DnsResourceRecord *rr)`
  - `dns_resource_record_clamp_ttl` (function, line 1963) `int dns_resource_record_clamp_ttl(DnsResourceRecord **rr, uint32_t max_ttl)`
  - `dns_resource_record_is_link_local_address` (function, line 1993) `bool dns_resource_record_is_link_local_address(DnsResourceRecord *rr)`
  - `dns_resource_record_get_cname_target` (function, line 2008) `int dns_resource_record_get_cname_target(DnsResourceKey *key, DnsResourceRecord *cname, char **ret)`
  - `dns_txt_item_free_all` (function, line 2056) `DnsTxtItem *dns_txt_item_free_all(DnsTxtItem *first)`
  - `dns_svc_param_free_all` (function, line 2063) `DnsSvcParam *dns_svc_param_free_all(DnsSvcParam *first)`
  - `dns_txt_item_equal` (function, line 2070) `bool dns_txt_item_equal(DnsTxtItem *a, DnsTxtItem *b)`
  - `LIST_FOREACH` (function, line 2076) `LIST_FOREACH(items, aa, a)`
  - `dns_txt_item_copy` (function, line 2089) `DnsTxtItem *dns_txt_item_copy(DnsTxtItem *first)`
  - `LIST_FOREACH` (function, line 2092) `LIST_FOREACH(items, i, first)`
  - `dns_svc_params_equal` (function, line 2106) `bool dns_svc_params_equal(DnsSvcParam *a, DnsSvcParam *b)`
  - `LIST_FOREACH` (function, line 2112) `LIST_FOREACH(params, aa, a)`
  - `dns_svc_params_copy` (function, line 2128) `DnsSvcParam *dns_svc_params_copy(DnsSvcParam *first)`
  - `LIST_FOREACH` (function, line 2131) `LIST_FOREACH(params, i, first)`
  - `dns_txt_item_new_empty` (function, line 2145) `int dns_txt_item_new_empty(DnsTxtItem **ret)`
  - `dns_resource_record_new_from_raw` (function, line 2162) `int dns_resource_record_new_from_raw(DnsResourceRecord **ret, const void *data, size_t size)`
  - `dns_resource_key_to_json` (function, line 2179) `int dns_resource_key_to_json(DnsResourceKey *key, sd_json_variant **ret)`
  - `dns_resource_key_from_json` (function, line 2190) `int dns_resource_key_from_json(sd_json_variant *v, DnsResourceKey **ret)`
  - `type_bitmap_to_json` (function, line 2231) `static int type_bitmap_to_json(Bitmap *b, sd_json_variant **ret)`
  - `BITMAP_FOREACH` (function, line 2238) `BITMAP_FOREACH(t, b)`
  - `txt_to_json` (function, line 2257) `static int txt_to_json(DnsTxtItem *items, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2264) `LIST_FOREACH(items, i, items)`
  - `svc_params_to_json` (function, line 2284) `static int svc_params_to_json(DnsSvcParam *params, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2290) `LIST_FOREACH(params, i, params)`
  - `dns_resource_record_to_json` (function, line 2305) `int dns_resource_record_to_json(DnsResourceRecord *rr, sd_json_variant **ret)`
  - `dns_resource_record_from_json` (function, line 2521) `int dns_resource_record_from_json(sd_json_variant *v, DnsResourceRecord **ret)`
  - `dns_json_dispatch_resource_key` (function, line 2658) `int dns_json_dispatch_resource_key(const char *name, sd_json_variant *variant, sd_json_dispatch_f...`
  - `FIELD_EQUAL` (macro, line 594)

## src/shared/dns-rr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `DnsResourceKey` (struct, line 84)
  - `DnsTxtItem` (struct, line 102)
  - `DnsSvcParam` (struct, line 108)
  - `DnsResourceRecord` (struct, line 119)
  - `DNS_RESOURCE_RECORD_RDATA` (function, line 304) `static inline const void* DNS_RESOURCE_RECORD_RDATA(const DnsResourceRecord *rr)`
  - `DNS_RESOURCE_RECORD_RDATA_SIZE` (function, line 315) `static inline size_t DNS_RESOURCE_RECORD_RDATA_SIZE(const DnsResourceRecord *rr)`
  - `DNS_RESOURCE_RECORD_OPT_VERSION_SUPPORTED` (function, line 325) `static inline uint8_t DNS_RESOURCE_RECORD_OPT_VERSION_SUPPORTED(const DnsResourceRecord *rr)`
  - `dns_resource_key_to_string` (function, line 364) `dns_resource_key_to_string(key, (char[DNS_RESOURCE_KEY_STRING_MAX])`
  - `dns_key_is_shared` (function, line 367) `static inline bool dns_key_is_shared(const DnsResourceKey *key)`
  - `DNSKEY_FLAG_SEP` (macro, line 12)
  - `DNSKEY_FLAG_REVOKE` (macro, line 13)
  - `DNSKEY_FLAG_ZONE_KEY` (macro, line 14)
  - `MDNS_RR_CACHE_FLUSH_OR_QU` (macro, line 17)
  - `SSHFP_ALGORITHM_FMT` (macro, line 72)
  - `SSHFP_KEY_TYPE_FMT` (macro, line 82)
  - `DNS_RESOURCE_KEY_CONST` (macro, line 94)
  - `DNS_RESOURCE_KEY_REPLACE` (macro, line 338)
  - `DNS_RESOURCE_KEY_STRING_MAX` (macro, line 358)
  - `DNS_RESOURCE_KEY_TO_STRING` (macro, line 362)
  - `DNS_RR_REPLACE` (macro, line 377)

## src/shared/dns-type.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_type_from_string` (function, line 19) `int dns_type_from_string(const char *s)`
  - `dns_type_is_pseudo` (function, line 40) `bool dns_type_is_pseudo(uint16_t type)`
  - `dns_class_is_pseudo` (function, line 60) `bool dns_class_is_pseudo(uint16_t class)`
  - `dns_type_is_valid_query` (function, line 64) `bool dns_type_is_valid_query(uint16_t type)`
  - `dns_type_is_zone_transfer` (function, line 81) `bool dns_type_is_zone_transfer(uint16_t type)`
  - `dns_type_is_valid_rr` (function, line 90) `bool dns_type_is_valid_rr(uint16_t type)`
  - `dns_class_is_valid_rr` (function, line 101) `bool dns_class_is_valid_rr(uint16_t class)`
  - `dns_type_may_redirect` (function, line 105) `bool dns_type_may_redirect(uint16_t type)`
  - `dns_type_may_wildcard` (function, line 124) `bool dns_type_may_wildcard(uint16_t type)`
  - `dns_type_apex_only` (function, line 139) `bool dns_type_apex_only(uint16_t type)`
  - `dns_type_is_dnssec` (function, line 150) `bool dns_type_is_dnssec(uint16_t type)`
  - `dns_type_is_obsolete` (function, line 160) `bool dns_type_is_obsolete(uint16_t type)`
  - `dns_type_needs_authentication` (function, line 187) `bool dns_type_needs_authentication(uint16_t type)`
  - `dns_type_to_af` (function, line 204) `int dns_type_to_af(uint16_t t)`
  - `dns_class_to_string` (function, line 221) `const char* dns_class_to_string(uint16_t class)`
  - `dns_class_from_string` (function, line 235) `int dns_class_from_string(const char *s)`
  - `tlsa_cert_usage_to_string` (function, line 248) `const char* tlsa_cert_usage_to_string(uint8_t cert_usage)`
  - `tlsa_selector_to_string` (function, line 274) `const char* tlsa_selector_to_string(uint8_t selector)`
  - `tlsa_matching_type_to_string` (function, line 293) `const char* tlsa_matching_type_to_string(uint8_t selector)`

## src/shared/dns-type.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_DNS_CLASS_STRING_MAX` (macro, line 126)
  - `_DNS_TYPE_STRING_MAX` (macro, line 128)
  - `CAA_FLAG_CRITICAL` (macro, line 161)

## src/shared/dropin.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `drop_in_file` (function, line 19) `int drop_in_file(
                const char *dir,
                const char *unit,
            ...`
  - `write_drop_in` (function, line 64) `int write_drop_in(
                const char *dir,
                const char *unit,
           ...`
  - `write_drop_in_format` (function, line 86) `int write_drop_in_format(
                const char *dir,
                const char *unit,
    ...`
  - `unit_file_add_dir` (function, line 112) `static int unit_file_add_dir(
                const char *original_root,
                const ch...`
  - `unit_file_find_dirs` (function, line 142) `static int unit_file_find_dirs(
                const char *original_root,
                Set *u...`
  - `unit_file_find_dropin_paths` (function, line 239) `int unit_file_find_dropin_paths(
                const char *original_root,
                char ...`

## src/shared/dropin.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/edit-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `EditFile` (struct, line 23)
  - `edit_file_context_done` (function, line 31) `void edit_file_context_done(EditFileContext *context)`
  - `FOREACH_ARRAY` (function, line 36) `FOREACH_ARRAY(i, context->files, context->n_files)`
  - `edit_files_contains` (function, line 58) `bool edit_files_contains(const EditFileContext *context, const char *path)`
  - `edit_files_add` (function, line 69) `int edit_files_add(
                EditFileContext *context,
                const char *path,
 ...`
  - `populate_edit_temp_file` (function, line 115) `static int populate_edit_temp_file(EditFile *e, FILE *f, const char *filename)`
  - `STRV_FOREACH` (function, line 161) `STRV_FOREACH(path, e->comment_paths)`
  - `create_edit_temp_file` (function, line 196) `static int create_edit_temp_file(EditFile *e, const char *contents, size_t contents_size)`
  - `run_editor_child` (function, line 241) `static int run_editor_child(const EditFileContext *context)`
  - `FOREACH_STRING` (function, line 252) `FOREACH_STRING(e, "SYSTEMD_EDITOR", "EDITOR", "VISUAL")`
  - `FOREACH_ARRAY` (function, line 269) `FOREACH_ARRAY(i, context->files, context->n_files)`
  - `FOREACH_STRING` (function, line 290) `FOREACH_STRING(name, "editor", "nano", "vim", "vi")`
  - `run_editor` (function, line 316) `static int run_editor(const EditFileContext *context)`
  - `strip_edit_temp_file` (function, line 335) `static int strip_edit_temp_file(EditFile *e)`
  - `edit_file_install_one` (function, line 409) `static int edit_file_install_one(EditFile *e)`
  - `edit_file_install_one_stdin` (function, line 430) `static int edit_file_install_one_stdin(EditFile *e, const char *contents, size_t contents_size, i...`
  - `do_edit_files_and_install` (function, line 470) `int do_edit_files_and_install(EditFileContext *context)`
  - `FOREACH_ARRAY` (function, line 486) `FOREACH_ARRAY(editfile, context->files, context->n_files)`
  - `FOREACH_ARRAY` (function, line 498) `FOREACH_ARRAY(editfile, context->files, context->n_files)`

## src/shared/edit-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EditFileContext` (struct, line 11)
  - `DROPIN_MARKER_START` (macro, line 5)
  - `DROPIN_MARKER_END` (macro, line 7)

## src/shared/efi-api.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `drive_path` (struct, line 50)
  - `get_os_indications` (function, line 75) `static int get_os_indications(uint64_t *ret)`
  - `utf16_size` (function, line 124) `static ssize_t utf16_size(const uint16_t *s, size_t buf_len_bytes)`
  - `to_utf16` (function, line 138) `static void to_utf16(uint16_t *dest, const char *src)`
  - `tilt_slashes` (function, line 146) `static uint16_t *tilt_slashes(uint16_t *s)`
  - `boot_id_hex` (function, line 154) `static int boot_id_hex(const char s[static 4])`
  - `efi_reboot_to_firmware_supported` (function, line 171) `int efi_reboot_to_firmware_supported(void)`
  - `efi_get_reboot_to_firmware` (function, line 210) `int efi_get_reboot_to_firmware(void)`
  - `efi_set_reboot_to_firmware` (function, line 225) `int efi_set_reboot_to_firmware(bool value)`
  - `efi_get_boot_option` (function, line 246) `int efi_get_boot_option(
                uint16_t id,
                char **ret_title,
         ...`
  - `efi_add_boot_option` (function, line 352) `int efi_add_boot_option(
                uint16_t id,
                const char *title,
        ...`
  - `efi_remove_boot_option` (function, line 424) `int efi_remove_boot_option(uint16_t id)`
  - `efi_get_boot_order` (function, line 438) `int efi_get_boot_order(uint16_t **ret_order)`
  - `efi_set_boot_order` (function, line 467) `int efi_set_boot_order(const uint16_t *order, size_t n)`
  - `efi_get_boot_options` (function, line 478) `int efi_get_boot_options(uint16_t **ret_options)`
  - `FOREACH_DIRENT` (function, line 493) `FOREACH_DIRENT(de, dir, return -errno)`
  - `efi_get_active_pcr_banks` (function, line 525) `int efi_get_active_pcr_banks(uint32_t *ret)`
  - `loader_has_tpm2` (function, line 582) `static int loader_has_tpm2(void)`
  - `efi_has_tpm2` (function, line 593) `bool efi_has_tpm2(void)`
  - `efi_guid_to_id128` (function, line 646) `sd_id128_t efi_guid_to_id128(const void *guid)`
  - `efi_id128_to_guid` (function, line 666) `void efi_id128_to_guid(sd_id128_t id, void *ret_guid)`
  - `EFI_TCG2_BOOT_HASH_ALG_SHA1` (macro, line 20)
  - `EFI_TCG2_BOOT_HASH_ALG_SHA256` (macro, line 22)
  - `EFI_TCG2_BOOT_HASH_ALG_SHA384` (macro, line 23)
  - `EFI_TCG2_BOOT_HASH_ALG_SHA512` (macro, line 24)
  - `LOAD_OPTION_ACTIVE` (macro, line 25)
  - `MEDIA_DEVICE_PATH` (macro, line 27)
  - `MEDIA_HARDDRIVE_DP` (macro, line 28)
  - `MEDIA_FILEPATH_DP` (macro, line 29)
  - `SIGNATURE_TYPE_GUID` (macro, line 30)
  - `MBR_TYPE_EFI_PARTITION_TABLE_HEADER` (macro, line 31)
  - `END_DEVICE_PATH_TYPE` (macro, line 32)
  - `END_ENTIRE_DEVICE_PATH_SUBTYPE` (macro, line 33)
  - `EFI_OS_INDICATIONS_BOOT_TO_FW_UI` (macro, line 34)
  - `boot_option__contents` (macro, line 36)
  - `device_path__contents` (macro, line 58)

## src/shared/efi-api.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/efi-loader.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `read_usec` (function, line 19) `static int read_usec(const char *variable, usec_t *ret)`
  - `get_device_part_uuid` (function, line 38) `static int get_device_part_uuid(const char *variable, sd_id128_t *ret)`
  - `efi_loader_get_boot_usec` (function, line 46) `int efi_loader_get_boot_usec(usec_t *ret_firmware, usec_t *ret_loader)`
  - `efi_loader_get_device_part_uuid` (function, line 78) `int efi_loader_get_device_part_uuid(sd_id128_t *ret)`
  - `efi_stub_get_device_part_uuid` (function, line 86) `int efi_stub_get_device_part_uuid(sd_id128_t *ret)`
  - `efi_loader_get_entries` (function, line 94) `int efi_loader_get_entries(char ***ret)`
  - `efi_loader_get_features` (function, line 158) `int efi_loader_get_features(uint64_t *ret)`
  - `efi_stub_get_features` (function, line 213) `int efi_stub_get_features(uint64_t *ret)`
  - `efi_measured_uki` (function, line 265) `int efi_measured_uki(int log_level)`
  - `efi_loader_get_config_timeout_one_shot` (function, line 314) `int efi_loader_get_config_timeout_one_shot(usec_t *ret)`
  - `efi_loader_update_entry_one_shot_cache` (function, line 352) `int efi_loader_update_entry_one_shot_cache(char **cache, struct stat *cache_stat)`
  - `efi_get_variable_id128` (function, line 384) `int efi_get_variable_id128(const char *variable, sd_id128_t *ret)`
  - `efi_loader_entry_name_valid` (function, line 404) `bool efi_loader_entry_name_valid(const char *s)`

## src/shared/efi-loader.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/elf-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `StackContext` (struct, line 182)
  - `dlopen_dw` (function, line 93) `int dlopen_dw(void)`
  - `dlopen_elf` (function, line 147) `int dlopen_elf(void)`
  - `stack_context_done` (function, line 192) `static void stack_context_done(StackContext *c)`
  - `frame_callback` (function, line 210) `static int frame_callback(Dwfl_Frame *frame, void *userdata)`
  - `thread_callback` (function, line 273) `static int thread_callback(Dwfl_Thread *thread, void *userdata)`
  - `build_package_reference` (function, line 300) `static char* build_package_reference(
                const char *type,
                const cha...`
  - `report_module_metadata` (function, line 324) `static void report_module_metadata(StackContext *c, const char *name, sd_json_variant *metadata)`
  - `parse_metadata` (function, line 355) `static int parse_metadata(const char *name, sd_json_variant *id_json, Elf *elf, bool *ret_interpr...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 461) `JSON_VARIANT_ARRAY_FOREACH(z, v)`
  - `parse_buildid` (function, line 490) `static int parse_buildid(Dwfl_Module *mod, Elf *elf, const char *name, StackContext *c, sd_json_v...`
  - `module_callback` (function, line 525) `static int module_callback(Dwfl_Module *mod, void **userdata, const char *name, Dwarf_Addr start,...`
  - `parse_core` (function, line 617) `static int parse_core(
                int fd,
                const char *root,
                ...`
  - `parse_elf` (function, line 696) `static int parse_elf(
                int fd,
                const char *executable,
           ...`
  - `parse_elf_object` (function, line 807) `int parse_elf_object(
                int fd,
                const char *executable,
           ...`
  - `FRAMES_MAX` (macro, line 31)
  - `THREADS_MAX` (macro, line 33)
  - `ELF_PACKAGE_METADATA_ID` (macro, line 34)
  - `COREDUMP_PIPE_MAX` (macro, line 37)

## src/shared/elf-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/enable-mempool.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mempool_enabled` (function, line 6) `bool mempool_enabled(void)`

## src/shared/env-file-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_env_file_label` (function, line 9) `int write_env_file_label(int dir_fd, const char *fname, char **headers, char **l)`
  - `write_vconsole_conf_label` (function, line 23) `int write_vconsole_conf_label(char **l)`

## src/shared/ethtool-link-mode.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## src/shared/ethtool-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wol_options_to_string_alloc` (function, line 46) `int wol_options_to_string_alloc(uint32_t opts, char **ret)`
  - `ethtool_connect` (function, line 166) `static int ethtool_connect(int *ethtool_fd)`
  - `ethtool_get_driver` (function, line 183) `int ethtool_get_driver(int *ethtool_fd, const char *ifname, char **ret)`
  - `ethtool_get_link_info` (function, line 211) `int ethtool_get_link_info(
                int *ethtool_fd,
                const char *ifname,
 ...`
  - `ethtool_get_permanent_hw_addr` (function, line 259) `int ethtool_get_permanent_hw_addr(int *ethtool_fd, const char *ifname, struct hw_addr_data *ret)`
  - `ethtool_set_wol` (function, line 317) `int ethtool_set_wol(
                int *ethtool_fd,
                const char *ifname,
       ...`
  - `ethtool_set_nic_buffer_size` (function, line 386) `int ethtool_set_nic_buffer_size(int *ethtool_fd, const char *ifname, const netdev_ring_param *ring)`
  - `get_stringset` (function, line 434) `static int get_stringset(int ethtool_fd, const char *ifname, enum ethtool_stringset stringset_id,...`
  - `get_features` (function, line 478) `static int get_features(int ethtool_fd, const char *ifname, uint32_t n_features, struct ethtool_g...`
  - `set_features_bit` (function, line 507) `static int set_features_bit(
                const struct ethtool_gstrings *strings,
            ...`
  - `set_features_multiple_bit` (function, line 544) `static int set_features_multiple_bit(
                const struct ethtool_gstrings *strings,
   ...`
  - `ethtool_set_features` (function, line 590) `int ethtool_set_features(int *ethtool_fd, const char *ifname, const int features[static _NET_DEV_...`
  - `get_link_settings` (function, line 654) `static int get_link_settings(int fd, struct ifreq *ifr, struct ethtool_link_settings **ret)`
  - `ethtool_set_link_settings` (function, line 698) `int ethtool_set_link_settings(
                int *fd,
                const char *ifname,
     ...`
  - `ethtool_set_channels` (function, line 793) `int ethtool_set_channels(int *fd, const char *ifname, const netdev_channels *channels)`
  - `ethtool_set_flow_control` (function, line 841) `int ethtool_set_flow_control(int *fd, const char *ifname, int rx, int tx, int autoneg)`
  - `ethtool_set_nic_coalesce_settings` (function, line 882) `int ethtool_set_nic_coalesce_settings(int *ethtool_fd, const char *ifname, const netdev_coalesce_...`
  - `ethtool_set_eee_settings` (function, line 1002) `int ethtool_set_eee_settings(
                int *ethtool_fd,
                const char *ifname...`
  - `config_parse_advertise` (function, line 1058) `int config_parse_advertise(
                const char *unit,
                const char *filenam...`
  - `config_parse_mdi` (function, line 1112) `int config_parse_mdi(
                const char *unit,
                const char *filename,
   ...`
  - `config_parse_ring_buffer_or_channel` (function, line 1154) `int config_parse_ring_buffer_or_channel(
                const char *unit,
                const ...`
  - `config_parse_wol` (function, line 1204) `int config_parse_wol(
                const char *unit,
                const char *filename,
   ...`
  - `FOREACH_ELEMENT` (function, line 1250) `FOREACH_ELEMENT(option, wol_option_map)
                        if (streq(w, option->name))`
  - `config_parse_coalesce_u32` (function, line 1270) `int config_parse_coalesce_u32(
                const char *unit,
                const char *file...`
  - `config_parse_coalesce_sec` (function, line 1303) `int config_parse_coalesce_sec(
                const char *unit,
                const char *file...`
  - `UPDATE` (macro, line 298)
  - `UPDATE_WITH_MAX` (macro, line 306)

## src/shared/ethtool-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `u32_opt` (struct, line 103)
  - `netdev_channels` (struct, line 108)
  - `netdev_ring_param` (struct, line 115)
  - `netdev_coalesce_param` (struct, line 122)
  - `N_ADVERTISE` (macro, line 8)

## src/shared/exec-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `do_spawn` (function, line 38) `static int do_spawn(
                const char *path,
                char *argv[],
            ...`
  - `do_execute` (function, line 89) `static int do_execute(
                char * const *paths,
                const char *root,
   ...`
  - `STRV_FOREACH` (function, line 125) `STRV_FOREACH(path, paths)`
  - `execute_strv` (function, line 239) `int execute_strv(
                const char *name,
                char * const *paths,
        ...`
  - `execute_directories` (function, line 305) `int execute_directories(
                const char *name,
                const char * const *di...`
  - `gather_environment_generate` (function, line 338) `static int gather_environment_generate(int fd, void *arg)`
  - `STRV_FOREACH_PAIR` (function, line 362) `STRV_FOREACH_PAIR(x, y, new)`
  - `gather_environment_collect` (function, line 379) `static int gather_environment_collect(int fd, void *arg)`
  - `gather_environment_consume` (function, line 405) `static int gather_environment_consume(int fd, void *arg)`
  - `exec_command_flags_from_strv` (function, line 450) `int exec_command_flags_from_strv(char * const *ex_opts, ExecCommandFlags *ret)`
  - `STRV_FOREACH` (function, line 455) `STRV_FOREACH(opt, ex_opts)`
  - `exec_command_flags_to_strv` (function, line 468) `int exec_command_flags_to_strv(ExecCommandFlags flags, char ***ret)`
  - `BIT_FOREACH` (function, line 475) `BIT_FOREACH(i, flags)`
  - `exec_command_flags_to_string` (function, line 500) `const char* exec_command_flags_to_string(ExecCommandFlags i)`
  - `exec_command_flags_from_string` (function, line 508) `ExecCommandFlags exec_command_flags_from_string(const char *s)`
  - `fexecve_or_execve` (function, line 521) `int fexecve_or_execve(int executable_fd, const char *executable, char *const argv[], char *const ...`
  - `shall_fork_agent` (function, line 554) `int shall_fork_agent(void)`
  - `_fork_agent` (function, line 571) `int _fork_agent(const char *name, char * const *argv, const int except[], size_t n_except, PidRef...`
  - `EXIT_SKIP_REMAINING` (macro, line 29)

## src/shared/exec-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fork_agent` (macro, line 65)

## src/shared/exit-status.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `exit_status_to_string` (function, line 101) `const char* exit_status_to_string(int code, ExitStatusClass class)`
  - `exit_status_class` (function, line 107) `const char* exit_status_class(int code)`
  - `exit_status_from_string` (function, line 124) `int exit_status_from_string(const char *s)`
  - `is_clean_exit` (function, line 139) `bool is_clean_exit(int code, int status, ExitClean clean, const ExitStatusSet *success_status)`
  - `exit_status_set_free` (function, line 155) `void exit_status_set_free(ExitStatusSet *x)`
  - `exit_status_set_is_empty` (function, line 162) `bool exit_status_set_is_empty(const ExitStatusSet *x)`
  - `exit_status_set_test` (function, line 169) `bool exit_status_set_test(const ExitStatusSet *x, int code, int status)`

## src/shared/exit-status.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ExitStatusSet` (struct, line 86)
  - `ExitStatusMapping` (struct, line 95)

## src/shared/extension-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `extension_release_validate` (function, line 12) `int extension_release_validate(
                const char *name,
                const char *hos...`
  - `parse_env_extension_hierarchies` (function, line 138) `int parse_env_extension_hierarchies(char ***ret_hierarchies, const char *hierarchy_env)`
  - `extension_has_forbidden_content` (function, line 163) `int extension_has_forbidden_content(const char *root)`

## src/shared/extension-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/factory-reset.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `factory_reset_supported` (function, line 15) `static bool factory_reset_supported(void)`
  - `factory_reset_mode_efi_variable` (function, line 27) `static FactoryResetMode factory_reset_mode_efi_variable(void)`
  - `factory_reset_mode` (function, line 97) `FactoryResetMode factory_reset_mode(void)`

## src/shared/factory-reset.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/fdisk-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fdisk_new_context_at` (function, line 14) `int fdisk_new_context_at(
                int dir_fd,
                const char *path,
         ...`
  - `fdisk_partition_get_uuid_as_id128` (function, line 60) `int fdisk_partition_get_uuid_as_id128(struct fdisk_partition *p, sd_id128_t *ret)`
  - `fdisk_partition_get_type_as_id128` (function, line 73) `int fdisk_partition_get_type_as_id128(struct fdisk_partition *p, sd_id128_t *ret)`
  - `fdisk_partition_get_attrs_as_uint64` (function, line 91) `int fdisk_partition_get_attrs_as_uint64(struct fdisk_partition *pa, uint64_t *ret)`
  - `fdisk_partition_set_attrs_as_uint64` (function, line 148) `int fdisk_partition_set_attrs_as_uint64(struct fdisk_partition *pa, uint64_t flags)`

## src/shared/fdisk-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/fdset.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fdset_new` (function, line 22) `FDSet* fdset_new(void)`
  - `fdset_shallow_freep` (function, line 26) `static void fdset_shallow_freep(FDSet **s)`
  - `fdset_new_array` (function, line 31) `int fdset_new_array(FDSet **ret, const int fds[], size_t n_fds)`
  - `FOREACH_ARRAY` (function, line 42) `FOREACH_ARRAY(fd, fds, n_fds)`
  - `fdset_steal_first` (function, line 52) `int fdset_steal_first(FDSet *fds)`
  - `fdset_close` (function, line 62) `void fdset_close(FDSet *fds, bool async)`
  - `fdset_free` (function, line 88) `FDSet* fdset_free(FDSet *s)`
  - `fdset_free_async` (function, line 94) `FDSet* fdset_free_async(FDSet *s)`
  - `fdset_put` (function, line 100) `int fdset_put(FDSet *s, int fd)`
  - `fdset_consume` (function, line 111) `int fdset_consume(FDSet *s, int fd)`
  - `fdset_put_dup` (function, line 124) `int fdset_put_dup(FDSet *s, int fd)`
  - `fdset_contains` (function, line 142) `bool fdset_contains(FDSet *s, int fd)`
  - `fdset_remove` (function, line 155) `int fdset_remove(FDSet *s, int fd)`
  - `fdset_new_fill` (function, line 166) `int fdset_new_fill(
                int filter_cloexec, /* if < 0 takes all fds, otherwise only t...`
  - `FOREACH_DIRENT` (function, line 192) `FOREACH_DIRENT(de, d, return -errno)`
  - `fdset_cloexec` (function, line 262) `int fdset_cloexec(FDSet *fds, bool b)`
  - `FDSET_FOREACH` (function, line 269) `FDSET_FOREACH(fd, fds)`
  - `fdset_new_listen_fds` (function, line 277) `int fdset_new_listen_fds(FDSet **ret, bool unset)`
  - `fdset_to_array` (function, line 307) `int fdset_to_array(FDSet *fds, int **ret)`
  - `fdset_close_others` (function, line 335) `int fdset_close_others(FDSet *fds)`
  - `fdset_size` (function, line 346) `unsigned fdset_size(FDSet *fds)`
  - `fdset_isempty` (function, line 350) `bool fdset_isempty(FDSet *fds)`
  - `fdset_iterate` (function, line 354) `int fdset_iterate(FDSet *s, Iterator *i)`
  - `MAKE_SET` (macro, line 19)
  - `MAKE_FDSET` (macro, line 21)

## src/shared/fdset.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_FDSET_FOREACH` (macro, line 36)
  - `FDSET_FOREACH` (macro, line 39)
  - `_cleanup_fdset_free_` (macro, line 43)

## src/shared/fido2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fido2_generate_salt` (function, line 12) `int fido2_generate_salt(struct iovec *ret_salt)`
  - `fido2_read_salt_file` (function, line 24) `int fido2_read_salt_file(const char *filename, uint64_t offset, const char *client, const char *n...`

## src/shared/fido2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/find-esp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verify_esp_flags_init` (function, line 36) `static VerifyESPFlags verify_esp_flags_init(int unprivileged_mode, const char *env_name_for_relax...`
  - `verify_esp_blkid` (function, line 59) `static int verify_esp_blkid(
                dev_t devid,
                VerifyESPFlags flags,
 ...`
  - `verify_esp_udev` (function, line 167) `static int verify_esp_udev(
                dev_t devid,
                VerifyESPFlags flags,
  ...`
  - `verify_fsroot_dir` (function, line 261) `static int verify_fsroot_dir(
                int dir_fd,
                const char *path,
     ...`
  - `verify_esp` (function, line 317) `static int verify_esp(
                int rfd,
                const char *path,
               ...`
  - `find_esp_and_warn_at_full` (function, line 431) `int find_esp_and_warn_at_full(
                int rfd,
                const char *path,
       ...`
  - `FOREACH_STRING` (function, line 498) `FOREACH_STRING(dir, "/efi", "/boot", "/boot/efi")`
  - `find_esp_and_warn_full` (function, line 511) `int find_esp_and_warn_full(
                const char *root,
                const char *path,
 ...`
  - `verify_xbootldr_blkid` (function, line 570) `static int verify_xbootldr_blkid(
                dev_t devid,
                VerifyESPFlags fla...`
  - `verify_xbootldr_udev` (function, line 655) `static int verify_xbootldr_udev(
                dev_t devid,
                VerifyESPFlags flag...`
  - `verify_xbootldr` (function, line 729) `static int verify_xbootldr(
                int rfd,
                const char *path,
          ...`
  - `find_xbootldr_and_warn_at_full` (function, line 794) `int find_xbootldr_and_warn_at_full(
                int rfd,
                const char *path,
  ...`
  - `find_xbootldr_and_warn_full` (function, line 855) `int find_xbootldr_and_warn_full(
                const char *root,
                const char *pa...`

## src/shared/find-esp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `find_esp_and_warn_at` (function, line 9) `static inline int find_esp_and_warn_at(int rfd, const char *path, int unprivileged_mode, char **r...`
  - `find_esp_and_warn` (function, line 13) `static inline int find_esp_and_warn(const char *root, const char *path, int unprivileged_mode, ch...`
  - `find_xbootldr_and_warn_at` (function, line 19) `static inline int find_xbootldr_and_warn_at(int rfd, const char *path, int unprivileged_mode, cha...`
  - `find_xbootldr_and_warn` (function, line 23) `static inline int find_xbootldr_and_warn(const char *root, const char *path, int unprivileged_mod...`

## src/shared/firewall-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nft_table_name` (function, line 35) `static const char* nft_table_name(void)`
  - `dnat_map_name` (function, line 43) `static const char* dnat_map_name(void)`
  - `netlink_message_unref_many` (function, line 52) `static sd_netlink_message** netlink_message_unref_many(sd_netlink_message **m)`
  - `nfnl_open_expr_container` (function, line 66) `static int nfnl_open_expr_container(sd_netlink_message *m, const char *name)`
  - `nfnl_close_expr_container` (function, line 79) `static int nfnl_close_expr_container(sd_netlink_message *m)`
  - `nfnl_add_expr_fib` (function, line 91) `static int nfnl_add_expr_fib(
                sd_netlink_message *m,
                uint32_t nft...`
  - `nfnl_add_expr_meta` (function, line 120) `static int nfnl_add_expr_meta(
                sd_netlink_message *m,
                enum nft_me...`
  - `nfnl_add_expr_payload` (function, line 144) `static int nfnl_add_expr_payload(
                sd_netlink_message *m,
                enum nft...`
  - `nfnl_add_expr_lookup` (function, line 178) `static int nfnl_add_expr_lookup(
                sd_netlink_message *m,
                const cha...`
  - `nfnl_add_expr_cmp` (function, line 210) `static int nfnl_add_expr_cmp(
                sd_netlink_message *m,
                enum nft_cmp...`
  - `nfnl_add_expr_bitwise` (function, line 241) `static int nfnl_add_expr_bitwise(
                sd_netlink_message *m,
                enum nft...`
  - `nfnl_add_expr_dnat` (function, line 282) `static int nfnl_add_expr_dnat(
                sd_netlink_message *m,
                int family,...`
  - `nfnl_add_expr_masq` (function, line 315) `static int nfnl_add_expr_masq(sd_netlink_message *m)`
  - `sd_nfnl_message_new_masq_rule` (function, line 329) `static int sd_nfnl_message_new_masq_rule(
                sd_netlink *nfnl,
                sd_ne...`
  - `sd_nfnl_message_new_dnat_rule_pre` (function, line 381) `static int sd_nfnl_message_new_dnat_rule_pre(
                sd_netlink *nfnl,
                s...`
  - `sd_nfnl_message_new_dnat_rule_out` (function, line 447) `static int sd_nfnl_message_new_dnat_rule_out(
                sd_netlink *nfnl,
                s...`
  - `nft_new_set` (function, line 544) `static int nft_new_set(
                struct sd_netlink *nfnl,
                sd_netlink_messa...`
  - `nft_new_map` (function, line 580) `static int nft_new_map(
                struct sd_netlink *nfnl,
                sd_netlink_messa...`
  - `nft_add_element` (function, line 616) `static int nft_add_element(
                sd_netlink *nfnl,
                sd_netlink_message ...`
  - `nft_del_element` (function, line 673) `static int nft_del_element(
                sd_netlink *nfnl,
                sd_netlink_message ...`
  - `concat_types2` (function, line 728) `static uint32_t concat_types2(enum nft_key_types a, enum nft_key_types b)`
  - `fw_nftables_init_family` (function, line 737) `static int fw_nftables_init_family(sd_netlink *nfnl, int family)`
  - `nft_message_append_setelem_iprange` (function, line 816) `static int nft_message_append_setelem_iprange(
                sd_netlink_message *m,
           ...`
  - `nft_message_append_setelem_ip6range` (function, line 855) `static int nft_message_append_setelem_ip6range(
                sd_netlink_message *m,
          ...`
  - `nft_set_element_modify_iprange` (function, line 885) `int nft_set_element_modify_iprange(
                sd_netlink *nfnl,
                bool add,
 ...`
  - `nft_set_element_modify_ip` (function, line 924) `int nft_set_element_modify_ip(
                sd_netlink *nfnl,
                bool add,
      ...`
  - `nft_set_element_modify_any` (function, line 964) `int nft_set_element_modify_any(
                sd_netlink *nfnl,
                bool add,
     ...`
  - `af_to_nfproto` (function, line 992) `static int af_to_nfproto(int af)`
  - `fw_nftables_add_masquerade` (function, line 1005) `int fw_nftables_add_masquerade(
                sd_netlink *nfnl,
                bool add,
     ...`
  - `fw_nftables_add_local_dnat_internal` (function, line 1050) `static int fw_nftables_add_local_dnat_internal(
                sd_netlink *nfnl,
               ...`
  - `fw_nftables_add_local_dnat` (function, line 1129) `int fw_nftables_add_local_dnat(
                sd_netlink *nfnl,
                bool add,
     ...`
  - `nft_set_context_clear` (function, line 1182) `void nft_set_context_clear(NFTSetContext *s)`
  - `FOREACH_ARRAY` (function, line 1185) `FOREACH_ARRAY(nft_set, s->sets, s->n_sets)`
  - `nft_set_add` (function, line 1194) `int nft_set_add(NFTSetContext *s, NFTSetSource source, int nfproto, const char *table, const char...`
  - `nft_set_context_dup` (function, line 1224) `int nft_set_context_dup(const NFTSetContext *src, NFTSetContext *dst)`
  - `_cleanup_` (function, line 1227) `_cleanup_(nft_set_context_clear) NFTSetContext d = (NFTSetContext)`
  - `FOREACH_ARRAY` (function, line 1231) `FOREACH_ARRAY(nft_set, src->sets, src->n_sets)`
  - `config_parse_nft_set` (function, line 1242) `int config_parse_nft_set(
                const char *unit,
                const char *filename,...`
  - `NFT_SYSTEMD_DNAT_MAP_NAME` (macro, line 25)
  - `NFT_SYSTEMD_TABLE_NAME` (macro, line 27)
  - `NFT_SYSTEMD_MASQ_SET_NAME` (macro, line 28)
  - `NFNL_DEFAULT_TIMEOUT_USECS` (macro, line 29)
  - `UDP_DPORT_OFFSET` (macro, line 31)
  - `TYPE_BITS` (macro, line 720)

## src/shared/firewall-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NFTSet` (struct, line 35)
  - `NFTSetContext` (struct, line 42)

## src/shared/fork-notify.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_child_exit` (function, line 19) `static int on_child_exit(sd_event_source *s, const siginfo_t *si, void *userdata)`
  - `on_child_notify` (function, line 45) `static int on_child_notify(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `fork_notify` (function, line 89) `int fork_notify(char * const *argv, PidRef *ret_pidref)`
  - `fork_notify_terminate_internal` (function, line 169) `static void fork_notify_terminate_internal(PidRef *pidref)`
  - `fork_notify_terminate` (function, line 182) `void fork_notify_terminate(PidRef *pidref)`
  - `fork_notify_terminate_many` (function, line 187) `void fork_notify_terminate_many(sd_event_source **array, size_t n)`
  - `FOREACH_ARRAY` (function, line 192) `FOREACH_ARRAY(s, array, n)`
  - `journal_fork` (function, line 207) `int journal_fork(RuntimeScope scope, char * const* units, PidRef *ret_pidref)`

## src/shared/fork-notify.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/format-table.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TableData` (struct, line 67)
  - `Table` (struct, line 135)
  - `TABLE_CELL_TO_INDEX` (function, line 118) `static size_t TABLE_CELL_TO_INDEX(TableCell *cell)`
  - `TABLE_INDEX_TO_CELL` (function, line 129) `static TableCell* TABLE_INDEX_TO_CELL(size_t index)`
  - `table_new_raw` (function, line 161) `Table* table_new_raw(size_t n_columns)`
  - `table_new_internal` (function, line 181) `Table* table_new_internal(const char *first_header, ...)`
  - `table_new_vertical` (function, line 218) `Table* table_new_vertical(void)`
  - `table_data_free` (function, line 244) `static TableData* table_data_free(TableData *d)`
  - `table_unref` (function, line 262) `Table* table_unref(Table *t)`
  - `table_data_size` (function, line 282) `static size_t table_data_size(TableDataType type, const void *data)`
  - `table_data_matches` (function, line 378) `static bool table_data_matches(
                TableData *d,
                TableDataType type,...`
  - `table_data_new` (function, line 427) `static TableData* table_data_new(
                TableDataType type,
                const void ...`
  - `table_add_cell_full` (function, line 475) `int table_add_cell_full(
                Table *t,
                TableCell **ret_cell,
        ...`
  - `table_add_cell_stringf_full` (function, line 544) `int table_add_cell_stringf_full(Table *t, TableCell **ret_cell, TableDataType dt, const char *for...`
  - `table_fill_empty` (function, line 561) `int table_fill_empty(Table *t, size_t until_column)`
  - `table_dup_cell` (function, line 582) `int table_dup_cell(Table *t, TableCell *cell)`
  - `table_dedup_cell` (function, line 600) `static int table_dedup_cell(Table *t, TableCell *cell)`
  - `table_get_data` (function, line 652) `static TableData *table_get_data(Table *t, TableCell *cell)`
  - `table_set_minimum_width` (function, line 670) `int table_set_minimum_width(Table *t, TableCell *cell, size_t minimum_width)`
  - `table_set_maximum_width` (function, line 687) `int table_set_maximum_width(Table *t, TableCell *cell, size_t maximum_width)`
  - `table_set_weight` (function, line 701) `int table_set_weight(Table *t, TableCell *cell, unsigned weight)`
  - `table_set_align_percent` (function, line 718) `int table_set_align_percent(Table *t, TableCell *cell, unsigned percent)`
  - `table_set_ellipsize_percent` (function, line 737) `int table_set_ellipsize_percent(Table *t, TableCell *cell, unsigned percent)`
  - `table_set_color` (function, line 756) `int table_set_color(Table *t, TableCell *cell, const char *color)`
  - `table_set_rgap_color` (function, line 770) `int table_set_rgap_color(Table *t, TableCell *cell, const char *color)`
  - `table_set_underline` (function, line 784) `int table_set_underline(Table *t, TableCell *cell, bool b)`
  - `table_set_rgap_underline` (function, line 804) `int table_set_rgap_underline(Table *t, TableCell *cell, bool b)`
  - `table_set_url` (function, line 824) `int table_set_url(Table *t, TableCell *cell, const char *url)`
  - `table_set_uppercase` (function, line 844) `int table_set_uppercase(Table *t, TableCell *cell, bool b)`
  - `table_update` (function, line 865) `int table_update(Table *t, TableCell *cell, TableDataType type, const void *data)`
  - `table_add_many_internal` (function, line 909) `int table_add_many_internal(Table *t, TableDataType first_type, ...)`
  - `table_set_header` (function, line 1245) `void table_set_header(Table *t, bool b)`
  - `table_set_width` (function, line 1251) `void table_set_width(Table *t, size_t width)`
  - `table_set_cell_height_max` (function, line 1257) `void table_set_cell_height_max(Table *t, size_t height)`
  - `table_set_ersatz_string` (function, line 1264) `void table_set_ersatz_string(Table *t, TableErsatz ersatz)`
  - `table_ersatz_string` (function, line 1271) `static const char* table_ersatz_string(const Table *t)`
  - `table_set_display_all` (function, line 1286) `static int table_set_display_all(Table *t)`
  - `table_set_display_internal` (function, line 1306) `int table_set_display_internal(Table *t, size_t first_column, ...)`
  - `table_set_sort_internal` (function, line 1335) `int table_set_sort_internal(Table *t, size_t first_column, ...)`
  - `table_hide_column_from_display_internal` (function, line 1363) `int table_hide_column_from_display_internal(Table *t, ...)`
  - `FOREACH_ARRAY` (function, line 1376) `FOREACH_ARRAY(i, t->display_map, t->n_display_map)`
  - `cell_data_compare` (function, line 1405) `static int cell_data_compare(TableData *a, size_t index_a, TableData *b, size_t index_b)`
  - `table_data_compare` (function, line 1542) `static int table_data_compare(const size_t *a, const size_t *b, Table *t)`
  - `format_strv_width` (function, line 1572) `static char* format_strv_width(char **strv, size_t column_width)`
  - `STRV_FOREACH` (function, line 1582) `STRV_FOREACH(p, strv)`
  - `table_data_format` (function, line 1604) `static const char* table_data_format(
                Table *t,
                TableData *d,
   ...`
  - `table_data_format_strip_ansi` (function, line 1888) `static const char* table_data_format_strip_ansi(
                Table *t,
                TableD...`
  - `console_width_height` (function, line 1924) `static int console_width_height(
                const char *s,
                size_t *ret_width...`
  - `table_data_requested_width_height` (function, line 1970) `static int table_data_requested_width_height(
                Table *table,
                Table...`
  - `align_string_mem` (function, line 2025) `static char* align_string_mem(const char *str, const char *url, size_t new_length, unsigned percent)`
  - `table_data_isempty` (function, line 2084) `static bool table_data_isempty(const TableData *d)`
  - `table_data_color` (function, line 2101) `static const char* table_data_color(const TableData *d)`
  - `table_data_underline` (function, line 2117) `static const char* table_data_underline(const TableData *d)`
  - `table_data_rgap_underline` (function, line 2129) `static const char* table_data_rgap_underline(const TableData *d)`
  - `table_data_requested_width` (function, line 2141) `int table_data_requested_width(Table *table, size_t column, size_t *ret)`
  - `table_set_column_width` (function, line 2171) `int table_set_column_width(Table *t, size_t column, size_t width)`
  - `table_sync_column_width` (function, line 2187) `int table_sync_column_width(Table *a, size_t column_a, Table *b, size_t column_b)`
  - `table_print` (function, line 2210) `int table_print(Table *t, FILE *f)`
  - `table_format` (function, line 2633) `int table_format(Table *t, char **ret)`
  - `table_get_rows` (function, line 2652) `size_t table_get_rows(Table *t)`
  - `table_get_columns` (function, line 2660) `size_t table_get_columns(Table *t)`
  - `table_get_current_column` (function, line 2668) `size_t table_get_current_column(Table *t)`
  - `table_set_reverse` (function, line 2676) `int table_set_reverse(Table *t, size_t column, bool b)`
  - `table_get_cell` (function, line 2693) `TableCell* table_get_cell(Table *t, size_t row, size_t column)`
  - `table_get` (function, line 2708) `const void* table_get(Table *t, TableCell *cell)`
  - `table_get_at` (function, line 2720) `const void* table_get_at(Table *t, size_t row, size_t column)`
  - `table_data_to_json` (function, line 2730) `static int table_data_to_json(TableData *d, sd_json_variant **ret)`
  - `table_mangle_to_json_field_name` (function, line 2899) `char* table_mangle_to_json_field_name(const char *str)`
  - `table_make_json_field_name` (function, line 2936) `static int table_make_json_field_name(Table *t, TableData *d, char **ret)`
  - `table_get_json_field_name` (function, line 2966) `static const char* table_get_json_field_name(Table *t, size_t idx)`
  - `table_to_json_regular` (function, line 2972) `static int table_to_json_regular(Table *t, sd_json_variant **ret)`
  - `CLEANUP_ARRAY` (function, line 3011) `CLEANUP_ARRAY(elements, (size_t)`
  - `CLEANUP_ARRAY` (function, line 3039) `CLEANUP_ARRAY(rows, (size_t)`
  - `table_to_json_vertical` (function, line 3071) `static int table_to_json_vertical(Table *t, sd_json_variant **ret)`
  - `table_to_json` (function, line 3118) `int table_to_json(Table *t, sd_json_variant **ret)`
  - `table_print_json` (function, line 3127) `int table_print_json(Table *t, FILE *f, sd_json_format_flags_t flags)`
  - `table_print_with_pager` (function, line 3148) `int table_print_with_pager(
                Table *t,
                sd_json_format_flags_t json...`
  - `table_set_json_field_name` (function, line 3175) `int table_set_json_field_name(Table *t, size_t idx, const char *name)`
  - `DEFAULT_WEIGHT` (macro, line 34)

## src/shared/format-table.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `table_add_cell` (function, line 105) `static inline int table_add_cell(Table *t, TableCell **ret_cell, TableDataType dt, const void *data)`
  - `TABLE_HEADER_CELL` (function, line 151) `static inline TableCell* TABLE_HEADER_CELL(size_t i)`
  - `table_isempty` (function, line 157) `static inline bool table_isempty(Table *t)`
  - `table_new` (macro, line 97)
  - `table_add_cell_stringf` (macro, line 109)
  - `table_add_many` (macro, line 130)
  - `table_set_display` (macro, line 137)
  - `table_set_sort` (macro, line 139)
  - `table_hide_column_from_display` (macro, line 142)
  - `table_log_add_error` (macro, line 179)
  - `table_log_print_error` (macro, line 182)
  - `table_log_sort_error` (macro, line 185)

## src/shared/fsck-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/fstab-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fstab_enabled_full` (function, line 20) `bool fstab_enabled_full(int enabled)`
  - `fstab_has_fstype` (function, line 39) `int fstab_has_fstype(const char *fstype)`
  - `fstab_is_extrinsic` (function, line 73) `bool fstab_is_extrinsic(const char *mount, const char *opts)`
  - `fstab_is_same_node` (function, line 100) `static int fstab_is_same_node(const char *what_fstab, const char *path)`
  - `fstab_has_mount_point_prefix_strv` (function, line 119) `int fstab_has_mount_point_prefix_strv(char * const *prefixes)`
  - `fstab_is_mount_point_full` (function, line 161) `int fstab_is_mount_point_full(const char *where, const char *path)`
  - `fstab_filter_options` (function, line 202) `int fstab_filter_options(
                const char *opts,
                const char *names,
  ...`
  - `STRV_FOREACH` (function, line 241) `STRV_FOREACH(opt, opts_split)`
  - `NULSTR_FOREACH` (function, line 245) `NULSTR_FOREACH(name, names)`
  - `NULSTR_FOREACH` (function, line 294) `NULSTR_FOREACH(name, names)`
  - `fstab_find_pri` (function, line 325) `int fstab_find_pri(const char *opts, int *ret)`
  - `unquote` (function, line 345) `static char *unquote(const char *s, const char* quotes)`
  - `tag_to_udev_node` (function, line 365) `static char *tag_to_udev_node(const char *tagvalue, const char *by)`
  - `fstab_node_to_udev_node` (function, line 384) `char* fstab_node_to_udev_node(const char *p)`
  - `fstab_path` (function, line 408) `const char* fstab_path(void)`
  - `fstab_is_bind` (function, line 412) `bool fstab_is_bind(const char *options, const char *fstype)`

## src/shared/fstab-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fstab_enabled` (function, line 7) `static inline bool fstab_enabled(void)`
  - `fstab_set_enabled` (function, line 10) `static inline bool fstab_set_enabled(bool enabled)`
  - `fstab_is_mount_point` (function, line 18) `static inline int fstab_is_mount_point(const char *where)`
  - `fstab_has_node` (function, line 21) `static inline int fstab_has_node(const char *path)`
  - `fstab_test_option` (function, line 34) `static inline bool fstab_test_option(const char *opts, const char *names)`
  - `fstab_test_yes_no_option` (function, line 37) `static inline bool fstab_test_yes_no_option(const char *opts, const char *yes_no)`

## src/shared/generate-dns_type-gperf.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## src/shared/generate-ip-protocol-list.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## src/shared/generate-syscall-list.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py

## src/shared/generator.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `symlink_unless_exists` (function, line 27) `static int symlink_unless_exists(const char *target, const char *linkpath)`
  - `generator_open_unit_file_full` (function, line 35) `int generator_open_unit_file_full(
                const char *dir,
                const char *s...`
  - `generator_add_symlink_full` (function, line 91) `int generator_add_symlink_full(
                const char *dir,
                const char *dst,...`
  - `generator_add_ordering` (function, line 142) `static int generator_add_ordering(
                const char *dir,
                const char *s...`
  - `write_fsck_sysroot_service` (function, line 200) `static int write_fsck_sysroot_service(
                const char *unit, /* Either SPECIAL_FSCK_R...`
  - `generator_write_fsck_deps` (function, line 266) `int generator_write_fsck_deps(
                FILE *f,
                const char *dir,
        ...`
  - `generator_write_device_timeout` (function, line 384) `int generator_write_device_timeout(
                const char *dir,
                const char *...`
  - `generator_write_unit_timeout` (function, line 443) `int generator_write_unit_timeout(
                FILE *f,
                const char *where,
   ...`
  - `generator_write_network_device_deps` (function, line 476) `int generator_write_network_device_deps(
                const char *dir,
                const c...`
  - `generator_write_initrd_root_device_deps` (function, line 522) `int generator_write_initrd_root_device_deps(const char *dir, const char *what)`
  - `generator_hook_up_mkswap` (function, line 541) `int generator_hook_up_mkswap(
                const char *dir,
                const char *what)`
  - `generator_hook_up_mkfs` (function, line 607) `int generator_hook_up_mkfs(
                const char *dir,
                const char *what,
  ...`
  - `generator_hook_up_growfs` (function, line 694) `int generator_hook_up_growfs(
                const char *dir,
                const char *where,...`
  - `generator_hook_up_pcrfs` (function, line 731) `int generator_hook_up_pcrfs(
                const char *dir,
                const char *where,
...`
  - `generator_hook_up_validatefs` (function, line 768) `int generator_hook_up_validatefs(
                const char *dir,
                const char *wh...`
  - `generator_hook_up_quotacheck` (function, line 805) `int generator_hook_up_quotacheck(
                const char *dir,
                const char *wh...`
  - `generator_hook_up_quotaon` (function, line 844) `int generator_hook_up_quotaon(
                const char *dir,
                const char *where...`
  - `generator_enable_remount_fs_service` (function, line 876) `int generator_enable_remount_fs_service(const char *dir)`
  - `generator_write_blockdev_dependency` (function, line 882) `int generator_write_blockdev_dependency(FILE *f, const char *what)`
  - `generator_write_cryptsetup_unit_section` (function, line 903) `int generator_write_cryptsetup_unit_section(FILE *f, const char *source)`
  - `generator_write_cryptsetup_service_section` (function, line 925) `int generator_write_cryptsetup_service_section(
                FILE *f,
                const ch...`
  - `generator_write_veritysetup_unit_section` (function, line 975) `int generator_write_veritysetup_unit_section(FILE *f, const char *source)`
  - `generator_write_veritysetup_service_section` (function, line 996) `int generator_write_veritysetup_service_section(
                FILE *f,
                const c...`
  - `log_setup_generator` (function, line 1049) `void log_setup_generator(void)`
  - `generator_soft_rebooted` (function, line 1064) `bool generator_soft_rebooted(void)`
  - `parse_gpt_auto_root` (function, line 1086) `GptAutoRoot parse_gpt_auto_root(const char *switch_name, const char *value)`

## src/shared/generator.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `generator_open_unit_file` (function, line 8) `static inline int generator_open_unit_file(const char *dir, const char *source, const char *filen...`
  - `generator_add_symlink` (function, line 13) `static inline int generator_add_symlink(const char *dir, const char *dst, const char *dep_type, c...`
  - `generator_write_mount_timeout` (function, line 37) `static inline int generator_write_mount_timeout(FILE *f, const char *where, const char *opts)`
  - `DEFINE_MAIN_GENERATOR_FUNCTION` (macro, line 107)

## src/shared/geneve-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/geneve-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/gpt.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `partition_designator_is_versioned` (function, line 18) `bool partition_designator_is_versioned(PartitionDesignator d)`
  - `partition_verity_hash_of` (function, line 33) `PartitionDesignator partition_verity_hash_of(PartitionDesignator p)`
  - `partition_verity_sig_of` (function, line 47) `PartitionDesignator partition_verity_sig_of(PartitionDesignator p)`
  - `partition_verity_hash_to_data` (function, line 61) `PartitionDesignator partition_verity_hash_to_data(PartitionDesignator d)`
  - `partition_verity_sig_to_data` (function, line 75) `PartitionDesignator partition_verity_sig_to_data(PartitionDesignator d)`
  - `partition_verity_to_data` (function, line 89) `PartitionDesignator partition_verity_to_data(PartitionDesignator d)`
  - `gpt_partition_type_find_by_uuid` (function, line 210) `static const GptPartitionType *gpt_partition_type_find_by_uuid(sd_id128_t id)`
  - `gpt_partition_type_uuid_to_string` (function, line 219) `const char* gpt_partition_type_uuid_to_string(sd_id128_t id)`
  - `gpt_partition_type_uuid_to_string_harder` (function, line 229) `const char* gpt_partition_type_uuid_to_string_harder(
                sd_id128_t id,
            ...`
  - `gpt_partition_type_from_string` (function, line 244) `int gpt_partition_type_from_string(const char *s, GptPartitionType *ret)`
  - `FOREACH_ARRAY` (function, line 250) `FOREACH_ARRAY(t, gpt_partition_type_table, ELEMENTSOF(gpt_partition_type_table) - 1)
            ...`
  - `gpt_partition_type_override_architecture` (function, line 270) `GptPartitionType gpt_partition_type_override_architecture(GptPartitionType type, Architecture arch)`
  - `gpt_partition_type_uuid_to_arch` (function, line 282) `Architecture gpt_partition_type_uuid_to_arch(sd_id128_t id)`
  - `gpt_partition_label_valid` (function, line 292) `int gpt_partition_label_valid(const char *s)`
  - `gpt_partition_type_from_uuid` (function, line 302) `GptPartitionType gpt_partition_type_from_uuid(sd_id128_t id)`
  - `gpt_partition_type_mountpoint_nulstr` (function, line 316) `const char* gpt_partition_type_mountpoint_nulstr(GptPartitionType type)`
  - `gpt_partition_type_knows_read_only` (function, line 320) `bool gpt_partition_type_knows_read_only(GptPartitionType type)`
  - `gpt_partition_type_knows_growfs` (function, line 336) `bool gpt_partition_type_knows_growfs(GptPartitionType type)`
  - `gpt_partition_type_knows_no_auto` (function, line 347) `bool gpt_partition_type_knows_no_auto(GptPartitionType type)`
  - `gpt_partition_type_has_filesystem` (function, line 361) `bool gpt_partition_type_has_filesystem(GptPartitionType type)`
  - `gpt_header_has_signature` (function, line 373) `bool gpt_header_has_signature(const GptHeader *p)`
  - `_GPT_ARCH_SEXTET` (macro, line 128)

## src/shared/gpt.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `GptPartitionType` (struct, line 66)
  - `partition_designator_is_verity_hash` (function, line 39) `static inline bool partition_designator_is_verity_hash(PartitionDesignator d)`
  - `partition_designator_is_verity_sig` (function, line 43) `static inline bool partition_designator_is_verity_sig(PartitionDesignator d)`
  - `partition_designator_is_verity` (function, line 47) `static inline bool partition_designator_is_verity(PartitionDesignator d)`
  - `gpt_partition_type_uuid_to_string_harder` (function, line 62) `gpt_partition_type_uuid_to_string_harder((id), (char[SD_ID128_UUID_STRING_MAX])`
  - `GPT_LABEL_MAX` (macro, line 12)
  - `GPT_PARTITION_TYPE_UUID_TO_STRING_HARDER` (macro, line 60)

## src/shared/group-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `group_record_new` (function, line 12) `GroupRecord* group_record_new(void)`
  - `group_record_free` (function, line 29) `static GroupRecord *group_record_free(GroupRecord *g)`
  - `dispatch_privileged` (function, line 50) `static int dispatch_privileged(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `dispatch_binding` (function, line 60) `static int dispatch_binding(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `dispatch_per_machine` (function, line 88) `static int dispatch_per_machine(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 108) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_status` (function, line 126) `static int dispatch_status(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `group_record_augment` (function, line 154) `static int group_record_augment(GroupRecord *h, sd_json_dispatch_flags_t json_flags)`
  - `group_record_load` (function, line 171) `int group_record_load(
                GroupRecord *h,
                sd_json_variant *v,
      ...`
  - `group_record_build` (function, line 247) `int group_record_build(GroupRecord **ret, ...)`
  - `group_record_group_name_and_realm` (function, line 274) `const char* group_record_group_name_and_realm(GroupRecord *h)`
  - `group_record_disposition` (function, line 286) `UserDisposition group_record_disposition(GroupRecord *h)`
  - `group_record_clone` (function, line 318) `int group_record_clone(GroupRecord *h, UserRecordLoadFlags flags, GroupRecord **ret)`
  - `group_record_matches_group_name` (function, line 337) `bool group_record_matches_group_name(const GroupRecord *g, const char *group_name)`
  - `group_record_match` (function, line 350) `bool group_record_match(GroupRecord *h, const UserDBMatch *match)`
  - `group_record_is_root` (function, line 379) `bool group_record_is_root(const GroupRecord *g)`
  - `group_record_is_nobody` (function, line 385) `bool group_record_is_nobody(const GroupRecord *g)`

## src/shared/group-record.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `GroupRecord` (struct, line 7)
  - `group_record_buildo` (macro, line 43)

## src/shared/hibernate-util.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SwapEntry` (struct, line 162)
  - `SwapEntries` (struct, line 175)
  - `hibernation_device_done` (function, line 27) `void hibernation_device_done(HibernationDevice *device)`
  - `read_fiemap` (function, line 33) `int read_fiemap(int fd, struct fiemap **ret)`
  - `read_resume_config` (function, line 117) `static int read_resume_config(dev_t *ret_devno, uint64_t *ret_offset)`
  - `swap_entry_done` (function, line 179) `static void swap_entry_done(SwapEntry *entry)`
  - `swap_entries_done` (function, line 185) `static void swap_entries_done(SwapEntries *entries)`
  - `swap_entry_get_resume_config` (function, line 194) `static int swap_entry_get_resume_config(SwapEntry *swap)`
  - `read_swap_entries` (function, line 250) `static int read_swap_entries(SwapEntries *ret)`
  - `access` (function, line 322) `*  with full system memory access (for example via /sys/power/resume) or that isn't an already ac...`
  - `FOREACH_ARRAY` (function, line 351) `FOREACH_ARRAY(swap, entries.swaps, entries.n_swaps)`
  - `get_proc_meminfo_active` (function, line 417) `static int get_proc_meminfo_active(unsigned long long *ret)`
  - `hibernation_is_safe` (function, line 436) `int hibernation_is_safe(void)`
  - `write_resume_config` (function, line 475) `int write_resume_config(dev_t devno, uint64_t offset, const char *device)`
  - `clear_efi_hibernate_location_and_warn` (function, line 502) `int clear_efi_hibernate_location_and_warn(void)`
  - `HIBERNATION_SWAP_THRESHOLD` (macro, line 25)

## src/shared/hibernate-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HibernationDevice` (struct, line 7)
  - `find_suitable_hibernation_device` (function, line 16) `static inline int find_suitable_hibernation_device(HibernationDevice *ret)`

## src/shared/hostname-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sethostname_idempotent_full` (function, line 28) `static int sethostname_idempotent_full(const char *s, bool really)`
  - `sethostname_idempotent` (function, line 46) `int sethostname_idempotent(const char *s)`
  - `shorten_overlong` (function, line 50) `int shorten_overlong(const char *s, char **ret)`
  - `acquire_hostname_from_credential` (function, line 81) `static int acquire_hostname_from_credential(char **ret)`
  - `read_etc_hostname_stream` (function, line 101) `int read_etc_hostname_stream(FILE *f, bool substitute_wildcards, char **ret)`
  - `read_etc_hostname` (function, line 140) `int read_etc_hostname(const char *path, bool substitute_wildcards, char **ret)`
  - `hostname_update_source_hint` (function, line 155) `void hostname_update_source_hint(const char *hostname, HostnameSource source)`
  - `hostname_setup` (function, line 173) `int hostname_setup(bool really)`
  - `hostname_substitute_wildcards` (function, line 256) `int hostname_substitute_wildcards(char *name)`
  - `get_default_hostname` (function, line 300) `char* get_default_hostname(void)`
  - `gethostname_full` (function, line 316) `int gethostname_full(GetHostnameFlags flags, char **ret)`
  - `pidref_gethostname_full` (function, line 352) `int pidref_gethostname_full(PidRef *pidref, GetHostnameFlags flags, char **ret)`

## src/shared/hostname-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `gethostname_strict` (function, line 36) `static inline int gethostname_strict(char **ret)`
  - `gethostname_malloc` (function, line 40) `static inline char* gethostname_malloc(void)`
  - `gethostname_short_malloc` (function, line 49) `static inline char* gethostname_short_malloc(void)`

## src/shared/hwdb-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trie` (struct, line 41)
  - `trie_node` (struct, line 50)
  - `trie_child_entry` (struct, line 64)
  - `trie_value_entry` (struct, line 70)
  - `trie_f` (struct, line 275)
  - `trie_children_cmp` (function, line 77) `static int trie_children_cmp(const struct trie_child_entry *a, const struct trie_child_entry *b)`
  - `node_add_child` (function, line 81) `static int node_add_child(struct trie *trie, struct trie_node *node, struct trie_node *node_child...`
  - `node_lookup` (function, line 97) `static struct trie_node *node_lookup(const struct trie_node *node, uint8_t c)`
  - `trie_node_cleanup` (function, line 108) `static void trie_node_cleanup(struct trie_node *node)`
  - `trie_free` (function, line 119) `static struct trie* trie_free(struct trie *trie)`
  - `trie_values_cmp` (function, line 130) `static int trie_values_cmp(const struct trie_value_entry *a, const struct trie_value_entry *b, st...`
  - `trie_node_add_value` (function, line 135) `static int trie_node_add_value(struct trie *trie, struct trie_node *node,
                       ...`
  - `trie_insert` (function, line 187) `static int trie_insert(struct trie *trie, struct trie_node *node, const char *search,
           ...`
  - `trie_store_nodes_size` (function, line 285) `static void trie_store_nodes_size(struct trie_f *trie, struct trie_node *node, bool compat)`
  - `trie_store_nodes` (function, line 295) `static int64_t trie_store_nodes(struct trie_f *trie, FILE *f, struct trie_node *node, bool compat)`
  - `trie_store` (function, line 357) `static int trie_store(struct trie *trie, const char *filename, bool compat)`
  - `insert_data` (function, line 431) `static int insert_data(struct trie *trie, char **match_list, char *line, const char *filename,
  ...`
  - `import_file` (function, line 460) `static int import_file(struct trie *trie, int fd, const char *filename, uint16_t file_priority, b...`
  - `hwdb_update` (function, line 576) `int hwdb_update(const char *root, const char *hwdb_bin_dir, bool strict, bool compat)`
  - `FOREACH_ARRAY` (function, line 630) `FOREACH_ARRAY(i, files, n_files)`
  - `hwdb_query` (function, line 665) `int hwdb_query(const char *modalias, const char *root)`
  - `hwdb_should_reload` (function, line 695) `bool hwdb_should_reload(sd_hwdb *hwdb)`
  - `NULSTR_FOREACH` (function, line 706) `NULSTR_FOREACH(p, HWDB_BIN_PATHS)
                if (stat(p, &st) >= 0)`
  - `hwdb_bypass` (function, line 718) `int hwdb_bypass(void)`

## src/shared/hwdb-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/id128-print.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `id128_pretty_print_sample` (function, line 11) `int id128_pretty_print_sample(const char *name, sd_id128_t id)`
  - `id128_pretty_print` (function, line 46) `int id128_pretty_print(sd_id128_t id, Id128PrettyPrintMode mode)`
  - `id128_print_new` (function, line 62) `int id128_print_new(Id128PrettyPrintMode mode)`

## src/shared/id128-print.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/idn-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_idn` (function, line 13) `int dlopen_idn(void)`

## src/shared/idn-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_idn` (function, line 17) `static inline int dlopen_idn(void)`

## src/shared/ima-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `use_ima` (function, line 8) `bool use_ima(void)`

## src/shared/ima-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/image-policy.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `partition_policy_compare` (function, line 22) `static int partition_policy_compare(const PartitionPolicy *a, const PartitionPolicy *b)`
  - `image_policy_bsearch` (function, line 26) `static const PartitionPolicy* image_policy_bsearch(const ImagePolicy *policy, PartitionDesignator...`
  - `typesafe_bsearch` (function, line 30) `return typesafe_bsearch(
                        &(const PartitionPolicy)`
  - `partition_policy_flags_extend` (function, line 37) `PartitionPolicyFlags partition_policy_flags_extend(PartitionPolicyFlags flags)`
  - `partition_policy_flags_reduce` (function, line 54) `PartitionPolicyFlags partition_policy_flags_reduce(PartitionPolicyFlags flags)`
  - `partition_policy_normalized_flags` (function, line 68) `static PartitionPolicyFlags partition_policy_normalized_flags(const PartitionPolicy *policy)`
  - `image_policy_get` (function, line 94) `PartitionPolicyFlags image_policy_get(const ImagePolicy *policy, PartitionDesignator designator)`
  - `partition_policy_normalized_flags` (function, line 131) `return partition_policy_normalized_flags(
                                &(const PartitionPolicy)`
  - `partition_policy_normalized_flags` (function, line 151) `return partition_policy_normalized_flags(
                                &(const PartitionPolicy)`
  - `image_policy_get_exhaustively` (function, line 162) `PartitionPolicyFlags image_policy_get_exhaustively(const ImagePolicy *policy, PartitionDesignator...`
  - `policy_flag_from_fstype` (function, line 179) `static PartitionPolicyFlags policy_flag_from_fstype(const char *s)`
  - `policy_flag_from_string_one` (function, line 201) `static PartitionPolicyFlags policy_flag_from_string_one(const char *s)`
  - `partition_policy_flags_from_string` (function, line 236) `PartitionPolicyFlags partition_policy_flags_from_string(const char *s, bool graceful)`
  - `image_policy_new` (function, line 270) `static ImagePolicy* image_policy_new(size_t n_policies)`
  - `image_policy_new_from_dissected` (function, line 286) `ImagePolicy* image_policy_new_from_dissected(const DissectedImage *image, const VeritySettings *v...`
  - `image_policy_from_string` (function, line 340) `int image_policy_from_string(const char *s, bool graceful, ImagePolicy **ret)`
  - `partition_policy_flags_to_string` (function, line 466) `int partition_policy_flags_to_string(PartitionPolicyFlags flags, bool simplify, char **ret)`
  - `partition_policy_determine_fstype` (function, line 560) `int partition_policy_determine_fstype(
                const ImagePolicy *policy,
               ...`
  - `partition_policy_flags_extended_equal` (function, line 597) `static bool partition_policy_flags_extended_equal(PartitionPolicyFlags a, PartitionPolicyFlags b)`
  - `image_policy_flags_all_match` (function, line 601) `static int image_policy_flags_all_match(const ImagePolicy *policy, PartitionPolicyFlags expected)`
  - `image_policy_equiv_ignore` (function, line 630) `bool image_policy_equiv_ignore(const ImagePolicy *policy)`
  - `image_policy_equiv_allow` (function, line 635) `bool image_policy_equiv_allow(const ImagePolicy *policy)`
  - `image_policy_equiv_deny` (function, line 640) `bool image_policy_equiv_deny(const ImagePolicy *policy)`
  - `image_policy_to_string` (function, line 645) `int image_policy_to_string(const ImagePolicy *policy, bool simplify, char **ret)`
  - `image_policy_equal` (function, line 727) `bool image_policy_equal(const ImagePolicy *a, const ImagePolicy *b)`
  - `image_policy_equivalent` (function, line 744) `int image_policy_equivalent(const ImagePolicy *a, const ImagePolicy *b)`
  - `config_parse_image_policy` (function, line 775) `int config_parse_image_policy(
                const char *unit,
                const char *file...`
  - `parse_image_policy_argument` (function, line 811) `int parse_image_policy_argument(const char *s, ImagePolicy **policy)`
  - `partition_policy_flags_has_unspecified` (function, line 838) `static bool partition_policy_flags_has_unspecified(PartitionPolicyFlags flags)`
  - `policy_flags_or` (function, line 850) `static PartitionPolicyFlags policy_flags_or(PartitionPolicyFlags a, PartitionPolicyFlags b)`
  - `policy_flags_and` (function, line 854) `static PartitionPolicyFlags policy_flags_and(PartitionPolicyFlags a, PartitionPolicyFlags b)`
  - `policy_intersect_or_union` (function, line 858) `static int policy_intersect_or_union(
                const ImagePolicy *a,
                const...`
  - `image_policy_intersect` (function, line 938) `int image_policy_intersect(const ImagePolicy *a, const ImagePolicy *b, ImagePolicy **ret)`
  - `image_policy_union` (function, line 942) `int image_policy_union(const ImagePolicy *a, const ImagePolicy *b, ImagePolicy **ret)`
  - `image_policy_free` (function, line 946) `ImagePolicy* image_policy_free(ImagePolicy *p)`
  - `image_policy_ignore_designators` (function, line 950) `int image_policy_ignore_designators(const ImagePolicy *p, const PartitionDesignator table[], size...`
  - `FOREACH_ARRAY` (function, line 964) `FOREACH_ARRAY(t, table, n_table)`
  - `FOREACH_ARRAY` (function, line 979) `FOREACH_ARRAY(i, p->policies, p->n_policies)`

## src/shared/image-policy.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PartitionPolicy` (struct, line 59)
  - `ImagePolicy` (struct, line 64)
  - `image_policy_default` (function, line 87) `static inline PartitionPolicyFlags image_policy_default(const ImagePolicy *policy)`
  - `image_policy_n_entries` (function, line 90) `static inline size_t image_policy_n_entries(const ImagePolicy *policy)`

## src/shared/import-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `skip_protocol_and_hostname` (function, line 12) `static const char *skip_protocol_and_hostname(const char *url)`
  - `import_url_last_component` (function, line 35) `int import_url_last_component(
                const char *url,
                char **ret)`
  - `import_url_change_suffix` (function, line 73) `int import_url_change_suffix(
                const char *url,
                size_t n_drop_comp...`
  - `tar_strip_suffixes` (function, line 140) `int tar_strip_suffixes(const char *name, char **ret)`
  - `raw_strip_suffixes` (function, line 169) `int raw_strip_suffixes(const char *name, char **ret)`
  - `NULSTR_FOREACH` (function, line 192) `NULSTR_FOREACH(sfx, suffixes)`
  - `import_assign_pool_quota_and_warn` (function, line 211) `int import_assign_pool_quota_and_warn(const char *path)`
  - `import_set_nocow_and_log` (function, line 229) `int import_set_nocow_and_log(int fd, const char *path)`

## src/shared/import-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `import_url_change_last_component` (function, line 25) `static inline int import_url_change_last_component(const char *url, const char *suffix, char **ret)`
  - `import_url_append_component` (function, line 29) `static inline int import_url_append_component(const char *url, const char *suffix, char **ret)`

## src/shared/in-addr-prefix-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `in_addr_prefix_hash_func` (function, line 61) `static void in_addr_prefix_hash_func(const struct in_addr_prefix *a, struct siphash *state)`
  - `in_addr_prefix_compare_func` (function, line 70) `static int in_addr_prefix_compare_func(const struct in_addr_prefix *x, const struct in_addr_prefi...`
  - `in_addr_prefix_add` (function, line 90) `int in_addr_prefix_add(Set **prefixes, const struct in_addr_prefix *prefix)`
  - `in_addr_prefixes_reduce` (function, line 105) `int in_addr_prefixes_reduce(Set *prefixes)`
  - `SET_FOREACH` (function, line 113) `SET_FOREACH(p, prefixes)
                switch (p->family)`
  - `SET_FOREACH` (function, line 145) `SET_FOREACH(p, prefixes)`
  - `in_addr_prefixes_merge` (function, line 191) `int in_addr_prefixes_merge(Set **dest, Set *src)`
  - `SET_FOREACH` (function, line 197) `SET_FOREACH(p, src)`
  - `in_addr_prefixes_is_any` (function, line 206) `bool in_addr_prefixes_is_any(Set *prefixes)`
  - `config_parse_in_addr_prefixes` (function, line 212) `int config_parse_in_addr_prefixes(
                const char *unit,
                const char *...`
  - `IN_ADDR_PREFIX_IPV4_ANY` (macro, line 14)
  - `IN_ADDR_PREFIX_IPV6_ANY` (macro, line 16)
  - `IN_ADDR_PREFIX_IPV4_LOCALHOST` (macro, line 18)
  - `IN_ADDR_PREFIX_IPV6_LOCALHOST` (macro, line 25)
  - `IN_ADDR_PREFIX_IPV4_LINKLOCAL` (macro, line 32)
  - `IN_ADDR_PREFIX_IPV6_LINKLOCAL` (macro, line 40)
  - `IN_ADDR_PREFIX_IPV4_MULTICAST` (macro, line 48)
  - `IN_ADDR_PREFIX_IPV6_MULTICAST` (macro, line 55)

## src/shared/in-addr-prefix-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_addr_prefix` (struct, line 8)

## src/shared/install-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fs_make_very_read_only` (function, line 18) `static int fs_make_very_read_only(int fd)`
  - `unlinkat_maybe_dir` (function, line 83) `static int unlinkat_maybe_dir(int dirfd, const char *pathname)`
  - `need_opath` (function, line 99) `static bool need_opath(InstallFileFlags flags)`
  - `install_file` (function, line 104) `int install_file(int source_atfd, const char *source_name,
                 int target_atfd, cons...`
  - `parse_source_date_epoch` (function, line 306) `usec_t parse_source_date_epoch(void)`
  - `source_date_epoch_or_now` (function, line 331) `usec_t source_date_epoch_or_now(void)`

## src/shared/install-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/install-printf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `specifier_prefix_and_instance` (function, line 9) `static int specifier_prefix_and_instance(char specifier, const void *data, const char *root, cons...`
  - `specifier_name` (function, line 31) `static int specifier_name(char specifier, const void *data, const char *root, const void *userdat...`
  - `specifier_prefix` (function, line 40) `static int specifier_prefix(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_instance` (function, line 46) `static int specifier_instance(char specifier, const void *data, const char *root, const void *use...`
  - `specifier_last_component` (function, line 65) `static int specifier_last_component(char specifier, const void *data, const char *root, const voi...`
  - `install_name_printf` (function, line 84) `int install_name_printf(
                RuntimeScope scope,
                const InstallInfo *i...`

## src/shared/install-printf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/install.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UnitFilePresetRule` (struct, line 46)
  - `install_info_has_rules` (function, line 61) `static bool install_info_has_rules(const InstallInfo *i)`
  - `install_info_has_also` (function, line 70) `static bool install_info_has_also(const InstallInfo *i)`
  - `unit_file_preset_rule_done` (function, line 76) `static void unit_file_preset_rule_done(UnitFilePresetRule *rule)`
  - `unit_file_presets_done` (function, line 83) `void unit_file_presets_done(UnitFilePresets *p)`
  - `in_search_path` (function, line 103) `static int in_search_path(const LookupPaths *lp, const char *path)`
  - `underneath_search_path` (function, line 119) `static bool underneath_search_path(const LookupPaths *lp, const char *path)`
  - `skip_root` (function, line 128) `static const char* skip_root(const char *root_dir, const char *path)`
  - `path_is_generator` (function, line 149) `static int path_is_generator(const LookupPaths *lp, const char *path)`
  - `path_is_transient` (function, line 166) `static int path_is_transient(const LookupPaths *lp, const char *path)`
  - `path_is_control` (function, line 180) `static int path_is_control(const LookupPaths *lp, const char *path)`
  - `path_is_config` (function, line 196) `static int path_is_config(const LookupPaths *lp, const char *path, bool check_parent)`
  - `path_is_runtime` (function, line 219) `static int path_is_runtime(const LookupPaths *lp, const char *path, bool check_parent)`
  - `path_is_vendor_or_generator` (function, line 251) `static int path_is_vendor_or_generator(const LookupPaths *lp, const char *path)`
  - `config_path_from_flags` (function, line 270) `static const char* config_path_from_flags(const LookupPaths *lp, UnitFileFlags flags)`
  - `install_changes_add` (function, line 279) `InstallChangeType install_changes_add(
                InstallChange **changes,
                s...`
  - `install_changes_free` (function, line 321) `void install_changes_free(InstallChange *changes, size_t n_changes)`
  - `FOREACH_ARRAY` (function, line 324) `FOREACH_ARRAY(i, changes, n_changes)`
  - `install_change_dump_success` (function, line 332) `static void install_change_dump_success(const InstallChange *change)`
  - `install_change_dump_error` (function, line 384) `int install_change_dump_error(const InstallChange *change, char **ret_errmsg, const char **ret_bu...`
  - `install_changes_dump` (function, line 476) `int install_changes_dump(
                int error,
                const char *verb,
          ...`
  - `FOREACH_ARRAY` (function, line 492) `FOREACH_ARRAY(i, changes, n_changes)
                if (i->type >= 0)`
  - `create_symlink` (function, line 571) `static int create_symlink(
                const LookupPaths *lp,
                const char *old...`
  - `mark_symlink_for_removal` (function, line 641) `static int mark_symlink_for_removal(
                Set **remove_symlinks_to,
                co...`
  - `remove_marked_symlinks_fd` (function, line 667) `static int remove_marked_symlinks_fd(
                Set *remove_symlinks_to,
                in...`
  - `FOREACH_DIRENT` (function, line 696) `FOREACH_DIRENT(de, d, return -errno)
                if (de->d_type == DT_DIR)`
  - `remove_marked_symlinks` (function, line 798) `static int remove_marked_symlinks(
                Set *remove_symlinks_to,
                const...`
  - `is_symlink_with_known_name` (function, line 840) `static int is_symlink_with_known_name(const InstallInfo *i, const char *name)`
  - `find_symlinks_in_directory` (function, line 868) `static int find_symlinks_in_directory(
                DIR *dir,
                const char *dir_...`
  - `FOREACH_DIRENT` (function, line 888) `FOREACH_DIRENT(de, dir, return -errno)`
  - `find_symlinks` (function, line 958) `static int find_symlinks(
                const char *root_dir,
                const InstallInfo...`
  - `FOREACH_DIRENT` (function, line 980) `FOREACH_DIRENT(de, config_dir, return -errno)`
  - `find_symlinks_in_scope` (function, line 1025) `static int find_symlinks_in_scope(
                RuntimeScope scope,
                const Look...`
  - `STRV_FOREACH` (function, line 1044) `STRV_FOREACH(p, lp->search_path)`
  - `install_info_clear` (function, line 1119) `static void install_info_clear(InstallInfo *i)`
  - `install_info_free` (function, line 1135) `static InstallInfo* install_info_free(InstallInfo *i)`
  - `install_context_done` (function, line 1147) `static void install_context_done(InstallContext *ctx)`
  - `install_info_find` (function, line 1154) `static InstallInfo *install_info_find(InstallContext *ctx, const char *name)`
  - `install_info_may_process` (function, line 1164) `static int install_info_may_process(
                const InstallInfo *i,
                const ...`
  - `install_info_add` (function, line 1191) `static int install_info_add(
                InstallContext *ctx,
                const char *nam...`
  - `config_parse_alias` (function, line 1260) `static int config_parse_alias(
                const char *unit,
                const char *file...`
  - `config_parse_also` (function, line 1289) `static int config_parse_also(
                const char *unit,
                const char *filen...`
  - `config_parse_default_instance` (function, line 1338) `static int config_parse_default_instance(
                const char *unit,
                const...`
  - `unit_file_load` (function, line 1383) `static int unit_file_load(
                InstallContext *ctx,
                InstallInfo *info...`
  - `unit_file_load_or_readlink` (function, line 1502) `static int unit_file_load_or_readlink(
                InstallContext *ctx,
                Insta...`
  - `unit_file_search` (function, line 1535) `static int unit_file_search(
                InstallContext *ctx,
                InstallInfo *in...`
  - `STRV_FOREACH` (function, line 1565) `STRV_FOREACH(p, lp->search_path)`
  - `STRV_FOREACH` (function, line 1588) `STRV_FOREACH(p, lp->search_path)`
  - `STRV_FOREACH` (function, line 1618) `STRV_FOREACH(p, lp->search_path)`
  - `STRV_FOREACH` (function, line 1632) `STRV_FOREACH(p, lp->search_path)`
  - `STRV_FOREACH` (function, line 1650) `STRV_FOREACH(p, files)`
  - `install_info_follow` (function, line 1659) `static int install_info_follow(
                InstallContext *ctx,
                InstallInfo ...`
  - `install_info_traverse` (function, line 1690) `static int install_info_traverse(
                InstallContext *ctx,
                const Look...`
  - `install_info_discover` (function, line 1807) `static int install_info_discover(
                InstallContext *ctx,
                const Look...`
  - `install_info_discover_and_check` (function, line 1833) `static int install_info_discover_and_check(
                InstallContext *ctx,
                ...`
  - `unit_file_verify_alias` (function, line 1851) `int unit_file_verify_alias(
                const InstallInfo *info,
                const char *...`
  - `install_info_symlink_alias` (function, line 1960) `static int install_info_symlink_alias(
                RuntimeScope scope,
                UnitFi...`
  - `STRV_FOREACH` (function, line 1976) `STRV_FOREACH(s, info->aliases)`
  - `install_info_symlink_wants` (function, line 2028) `static int install_info_symlink_wants(
                RuntimeScope scope,
                UnitFi...`
  - `STRV_FOREACH` (function, line 2084) `STRV_FOREACH(s, list)`
  - `install_info_symlink_link` (function, line 2129) `static int install_info_symlink_link(
                InstallInfo *info,
                const Lo...`
  - `install_info_apply` (function, line 2158) `static int install_info_apply(
                RuntimeScope scope,
                UnitFileFlags ...`
  - `install_context_apply` (function, line 2202) `static int install_context_apply(
                InstallContext *ctx,
                const Look...`
  - `install_context_mark_for_removal` (function, line 2273) `static int install_context_mark_for_removal(
                InstallContext *ctx,
               ...`
  - `unit_file_mask` (function, line 2345) `int unit_file_mask(
                RuntimeScope scope,
                UnitFileFlags flags,
    ...`
  - `STRV_FOREACH` (function, line 2370) `STRV_FOREACH(name, names)`
  - `unit_file_unmask` (function, line 2388) `int unit_file_unmask(
                RuntimeScope scope,
                UnitFileFlags flags,
  ...`
  - `STRV_FOREACH` (function, line 2416) `STRV_FOREACH(name, names)`
  - `path_is_generator` (function, line 2434) `path_is_generator(&lp, info.path))`
  - `STRV_FOREACH` (function, line 2469) `STRV_FOREACH(i, todo)`
  - `unit_file_link` (function, line 2498) `int unit_file_link(
                RuntimeScope scope,
                UnitFileFlags flags,
    ...`
  - `STRV_FOREACH` (function, line 2524) `STRV_FOREACH(file, files)`
  - `ORDERED_HASHMAP_FOREACH_KEY` (function, line 2575) `ORDERED_HASHMAP_FOREACH_KEY(fn, path, todo)`
  - `path_shall_revert` (function, line 2587) `static int path_shall_revert(const LookupPaths *lp, const char *path)`
  - `unit_file_revert` (function, line 2606) `int unit_file_revert(
                RuntimeScope scope,
                const char *root_dir,
 ...`
  - `STRV_FOREACH` (function, line 2635) `STRV_FOREACH(name, names)`
  - `STRV_FOREACH` (function, line 2641) `STRV_FOREACH(p, lp.search_path)`
  - `STRV_FOREACH` (function, line 2689) `STRV_FOREACH(p, lp.search_path)`
  - `STRV_FOREACH` (function, line 2718) `STRV_FOREACH(i, todo)`
  - `STRV_FOREACH` (function, line 2729) `STRV_FOREACH(j, fs)`
  - `unit_file_add_dependency` (function, line 2762) `int unit_file_add_dependency(
                RuntimeScope scope,
                UnitFileFlags f...`
  - `STRV_FOREACH` (function, line 2801) `STRV_FOREACH(name, names)`
  - `do_unit_file_enable` (function, line 2833) `static int do_unit_file_enable(
                const LookupPaths *lp,
                RuntimeSco...`
  - `STRV_FOREACH` (function, line 2846) `STRV_FOREACH(name, names_or_paths)`
  - `unit_file_enable` (function, line 2865) `int unit_file_enable(
                RuntimeScope scope,
                UnitFileFlags flags,
  ...`
  - `do_unit_file_disable` (function, line 2890) `static int do_unit_file_disable(
                const LookupPaths *lp,
                RuntimeSc...`
  - `STRV_FOREACH` (function, line 2903) `STRV_FOREACH(name, names)`
  - `unit_file_disable` (function, line 2937) `int unit_file_disable(
                RuntimeScope scope,
                UnitFileFlags flags,
 ...`
  - `normalize_linked_files` (function, line 2962) `static int normalize_linked_files(
                RuntimeScope scope,
                const Look...`
  - `STRV_FOREACH` (function, line 2976) `STRV_FOREACH(a, names_or_paths)`
  - `unit_file_reenable` (function, line 3020) `int unit_file_reenable(
                RuntimeScope scope,
                UnitFileFlags flags,
...`
  - `unit_file_set_default` (function, line 3056) `int unit_file_set_default(
                RuntimeScope scope,
                UnitFileFlags flag...`
  - `unit_file_get_default` (function, line 3091) `int unit_file_get_default(
                RuntimeScope scope,
                const char *root_d...`
  - `unit_file_lookup_state` (function, line 3117) `int unit_file_lookup_state(
                RuntimeScope scope,
                const LookupPaths...`
  - `unit_file_get_state` (function, line 3215) `int unit_file_get_state(
                RuntimeScope scope,
                const char *root_dir...`
  - `unit_file_exists_full` (function, line 3235) `int unit_file_exists_full(
                RuntimeScope scope,
                const LookupPaths ...`
  - `split_pattern_into_name_and_instances` (function, line 3281) `static int split_pattern_into_name_and_instances(const char *pattern, char **out_unit_name, char ...`
  - `presets_find_config` (function, line 3314) `static int presets_find_config(RuntimeScope scope, const char *root_dir, char ***ret)`
  - `read_presets` (function, line 3351) `static int read_presets(RuntimeScope scope, const char *root_dir, UnitFilePresets *presets)`
  - `STRV_FOREACH` (function, line 3364) `STRV_FOREACH(p, files)`
  - `pattern_match_multiple_instances` (function, line 3454) `static int pattern_match_multiple_instances(
                        const UnitFilePresetRule rul...`
  - `STRV_FOREACH` (function, line 3479) `STRV_FOREACH(iter, rule.instances)`
  - `query_presets` (function, line 3507) `static int query_presets(const char *name, const UnitFilePresets *presets, char ***instance_name_...`
  - `FOREACH_ARRAY` (function, line 3516) `FOREACH_ARRAY(i, presets->rules, presets->n_rules)
                if (pattern_match_multiple_ins...`
  - `unit_file_query_preset` (function, line 3550) `PresetAction unit_file_query_preset(RuntimeScope scope, const char *root_dir, const char *name, U...`
  - `execute_preset` (function, line 3565) `static int execute_preset(
                UnitFileFlags file_flags,
                InstallConte...`
  - `preset_prepare_one` (function, line 3613) `static int preset_prepare_one(
                RuntimeScope scope,
                InstallContext...`
  - `unit_file_preset` (function, line 3667) `int unit_file_preset(
                RuntimeScope scope,
                UnitFileFlags file_flag...`
  - `STRV_FOREACH` (function, line 3698) `STRV_FOREACH(name, names)`
  - `unit_file_preset_all` (function, line 3707) `int unit_file_preset_all(
                RuntimeScope scope,
                UnitFileFlags file_...`
  - `STRV_FOREACH` (function, line 3737) `STRV_FOREACH(i, lp.search_path)`
  - `FOREACH_DIRENT` (function, line 3748) `FOREACH_DIRENT(de, d,
                               return log_debug_errno(errno, "Failed to rea...`
  - `unit_file_list_free` (function, line 3766) `static UnitFileList* unit_file_list_free(UnitFileList *f)`
  - `unit_file_get_list` (function, line 3780) `int unit_file_get_list(
                RuntimeScope scope,
                const char *root_dir,...`
  - `STRV_FOREACH` (function, line 3799) `STRV_FOREACH(dirname, lp.search_path)`
  - `FOREACH_DIRENT` (function, line 3814) `FOREACH_DIRENT(de, d, return -errno)`
  - `UNIT_FILE_FOLLOW_SYMLINK_MAX` (macro, line 37)

## src/shared/install.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `InstallChange` (struct, line 54)
  - `UnitFileList` (struct, line 67)
  - `InstallInfo` (struct, line 81)
  - `INSTALL_CHANGE_TYPE_VALID` (function, line 28) `static inline bool INSTALL_CHANGE_TYPE_VALID(InstallChangeType t)`
  - `install_changes_have_modification` (function, line 59) `static inline bool install_changes_have_modification(const InstallChange *changes, size_t n_changes)`
  - `unit_file_exists` (function, line 197) `static inline int unit_file_exists(RuntimeScope scope, const LookupPaths *lp, const char *name)`

## src/shared/ioprio-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ioprio_parse_priority` (function, line 6) `int ioprio_parse_priority(const char *s, int *ret)`

## src/shared/ioprio-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ioprio_prio_class` (function, line 7) `static inline int ioprio_prio_class(int value)`
  - `ioprio_prio_data` (function, line 11) `static inline int ioprio_prio_data(int value)`
  - `ioprio_prio_value` (function, line 15) `static inline int ioprio_prio_value(int class, int data)`
  - `ioprio_class_is_valid` (function, line 21) `static inline bool ioprio_class_is_valid(int i)`
  - `ioprio_priority_is_valid` (function, line 25) `static inline bool ioprio_priority_is_valid(int i)`
  - `ioprio_normalize` (function, line 35) `static inline int ioprio_normalize(int v)`
  - `IOPRIO_DEFAULT_CLASS_AND_PRIO` (macro, line 34)

## src/shared/ip-protocol-list.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ip_protocol_to_name` (function, line 12) `const char* ip_protocol_to_name(int id)`
  - `ip_protocol_from_name` (function, line 23) `int ip_protocol_from_name(const char *name)`
  - `parse_ip_protocol_full` (function, line 35) `int parse_ip_protocol_full(const char *s, bool relaxed)`
  - `ip_protocol_to_tcp_udp` (function, line 71) `const char* ip_protocol_to_tcp_udp(int id)`
  - `ip_protocol_from_tcp_udp` (function, line 76) `int ip_protocol_from_tcp_udp(const char *ip_protocol)`

## src/shared/ip-protocol-list.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `parse_ip_protocol` (function, line 9) `static inline int parse_ip_protocol(const char *s)`

## src/shared/ipvlan-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/ipvlan-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/journal-file-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_file_end_punch_hole` (function, line 23) `static int journal_file_end_punch_hole(JournalFile *f)`
  - `journal_file_entry_array_punch_hole` (function, line 48) `static int journal_file_entry_array_punch_hole(JournalFile *f, uint64_t p, uint64_t n_entries)`
  - `journal_file_punch_holes` (function, line 95) `static int journal_file_punch_holes(JournalFile *f)`
  - `journal_file_set_offline` (function, line 149) `* journal_file_set_offline() and journal_file_set_online(). */
static void journal_file_set_offli...`
  - `filesystems` (function, line 204) `* We need this fallback because on some filesystems (BTRFS), the NOCOW flag cannot
              ...`
  - `journal_file_set_offline_thread` (function, line 249) `static void * journal_file_set_offline_thread(void *arg)`
  - `journal_file_set_offline_try_restart` (function, line 261) `static bool journal_file_set_offline_try_restart(JournalFile *f)`
  - `journal_file_is_offlining` (function, line 396) `bool journal_file_is_offlining(JournalFile *f)`
  - `journal_file_write_final_tag` (function, line 407) `void journal_file_write_final_tag(JournalFile *f)`
  - `journal_file_offline_close` (function, line 419) `JournalFile* journal_file_offline_close(JournalFile *f)`
  - `journal_file_initiate_close` (function, line 434) `JournalFile* journal_file_initiate_close(JournalFile *f, Set *deferred_closes)`
  - `journal_file_rotate` (function, line 452) `int journal_file_rotate(
                JournalFile **f,
                MMapCache *mmap_cache,
...`
  - `journal_file_open_reliably` (function, line 491) `int journal_file_open_reliably(
                const char *fname,
                int open_flags...`
  - `PAYLOAD_BUFFER_SIZE` (macro, line 20)
  - `MINIMUM_HOLE_SIZE` (macro, line 22)

## src/shared/journal-file-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/journal-importer.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `journal_importer_cleanup` (function, line 24) `void journal_importer_cleanup(JournalImporter *imp)`
  - `realloc_buffer` (function, line 35) `static char* realloc_buffer(JournalImporter *imp, size_t size)`
  - `get_line` (function, line 47) `static int get_line(JournalImporter *imp, char **line, size_t *size)`
  - `fill_fixed_size` (function, line 115) `static int fill_fixed_size(JournalImporter *imp, void **data, size_t size)`
  - `get_data_size` (function, line 159) `static int get_data_size(JournalImporter *imp)`
  - `get_data_data` (function, line 182) `static int get_data_data(JournalImporter *imp, void **data)`
  - `get_data_newline` (function, line 196) `static int get_data_newline(JournalImporter *imp)`
  - `process_special_field` (function, line 220) `static int process_special_field(JournalImporter *imp, char *line)`
  - `journal_importer_process_data` (function, line 287) `int journal_importer_process_data(JournalImporter *imp)`
  - `journal_importer_push_data` (function, line 430) `int journal_importer_push_data(JournalImporter *imp, const char *data, size_t size)`
  - `journal_importer_drop_iovw` (function, line 446) `void journal_importer_drop_iovw(JournalImporter *imp)`
  - `journal_importer_eof` (function, line 486) `bool journal_importer_eof(const JournalImporter *imp)`

## src/shared/journal-importer.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `JournalImporter` (struct, line 27)
  - `journal_importer_bytes_remaining` (function, line 55) `static inline size_t journal_importer_bytes_remaining(const JournalImporter *imp)`
  - `ENTRY_SIZE_MAX` (macro, line 14)
  - `ENTRY_SIZE_UNPRIV_MAX` (macro, line 15)
  - `DATA_SIZE_MAX` (macro, line 16)
  - `ENTRY_SIZE_MAX` (macro, line 18)
  - `ENTRY_SIZE_UNPRIV_MAX` (macro, line 19)
  - `DATA_SIZE_MAX` (macro, line 20)
  - `LINE_CHUNK` (macro, line 22)
  - `ENTRY_FIELD_COUNT_MAX` (macro, line 25)
  - `JOURNAL_IMPORTER_INIT` (macro, line 46)
  - `JOURNAL_IMPORTER_MAKE` (macro, line 48)

## src/shared/journal-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `access_check_var_log_journal` (function, line 21) `static int access_check_var_log_journal(sd_journal *j, bool want_other_users)`
  - `journal_access_blocked` (function, line 90) `int journal_access_blocked(sd_journal *j)`
  - `journal_access_check_and_warn` (function, line 94) `int journal_access_check_and_warn(sd_journal *j, bool quiet, bool want_other_users)`
  - `HASHMAP_FOREACH_KEY` (function, line 116) `HASHMAP_FOREACH_KEY(path, code, j->errors)`
  - `journal_open_machine` (function, line 151) `int journal_open_machine(sd_journal **ret, const char *machine, int flags)`

## src/shared/journal-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/kbd-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `recurse_dir_userdata` (struct, line 34)
  - `keymap_directories` (function, line 19) `int keymap_directories(char ***ret)`
  - `keymap_recurse_dir_callback` (function, line 38) `static int keymap_recurse_dir_callback(
                RecurseDirEvent event,
                co...`
  - `get_keymaps` (function, line 85) `int get_keymaps(char ***ret)`
  - `STRV_FOREACH` (function, line 98) `STRV_FOREACH(dir, keymap_dirs)`
  - `keymap_is_valid` (function, line 130) `bool keymap_is_valid(const char *name)`
  - `keymap_exists` (function, line 149) `int keymap_exists(const char *name)`
  - `STRV_FOREACH` (function, line 160) `STRV_FOREACH(dir, keymap_dirs)`
  - `KBD_KEYMAP_DIRS` (macro, line 14)

## src/shared/kbd-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/kernel-config.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_kernel_install_conf_at` (function, line 8) `int load_kernel_install_conf_at(
                const char *root,
                int root_fd,
 ...`

## src/shared/kernel-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `load_kernel_install_conf` (function, line 16) `static inline int load_kernel_install_conf(
                const char *root,
                con...`

## src/shared/kernel-image.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `uki_read_pretty_name` (function, line 23) `static int uki_read_pretty_name(
                int fd,
                const PeHeader *pe_heade...`
  - `inspect_uki` (function, line 75) `static int inspect_uki(
                int fd,
                const PeHeader *pe_header,
      ...`
  - `inspect_kernel` (function, line 117) `int inspect_kernel(
                int dir_fd,
                const char *filename,
           ...`
  - `PE_SECTION_READ_MAX` (macro, line 12)

## src/shared/kernel-image.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/killall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `argv_has_at` (function, line 22) `static int argv_has_at(const PidRef *pid)`
  - `is_in_survivor_cgroup` (function, line 49) `static bool is_in_survivor_cgroup(const PidRef *pid)`
  - `ignore_proc` (function, line 74) `static bool ignore_proc(PidRef *pid, bool warn_rootfs)`
  - `log_children_not_yet_killed` (function, line 116) `static void log_children_not_yet_killed(Set *pids)`
  - `SET_FOREACH` (function, line 122) `SET_FOREACH(p, pids)`
  - `wait_for_children` (function, line 138) `static int wait_for_children(Set *pids, sigset_t *mask, usec_t timeout)`
  - `SET_FOREACH` (function, line 183) `SET_FOREACH(p, pids)`
  - `killall` (function, line 225) `static int killall(int sig, Set *pids, bool send_sighup)`
  - `broadcast_signal` (function, line 284) `int broadcast_signal(int sig, bool wait_for_exit, bool send_sighup, usec_t timeout)`

## src/shared/killall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/label-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `label_fix_full` (function, line 11) `int label_fix_full(
                int atfd,
                const char *inode_path, /* path of ...`
  - `symlink_label` (function, line 42) `int symlink_label(const char *old_path, const char *new_path)`
  - `mknodat_label` (function, line 61) `int mknodat_label(int dirfd, const char *pathname, mode_t mode, dev_t dev)`
  - `btrfs_subvol_make_label` (function, line 80) `int btrfs_subvol_make_label(const char *path)`
  - `init_internal` (function, line 98) `static int init_internal(bool lazy)`
  - `mac_init_lazy` (function, line 113) `int mac_init_lazy(void)`
  - `mac_init` (function, line 117) `int mac_init(void)`

## src/shared/label-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `label_fix` (function, line 13) `static inline int label_fix(const char *path, LabelFixFlags flags)`
  - `mknod_label` (function, line 21) `static inline int mknod_label(const char *pathname, mode_t mode, dev_t dev)`

## src/shared/libarchive-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sym_archive_entry_gid_is_set` (function, line 23) `int sym_archive_entry_gid_is_set(struct archive_entry *e)`
  - `sym_archive_entry_uid_is_set` (function, line 58) `int sym_archive_entry_uid_is_set(struct archive_entry *e)`
  - `dlopen_libarchive` (function, line 82) `int dlopen_libarchive(void)`

## src/shared/libarchive-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sym_archive_entry_hardlink_is_set` (function, line 28) `static inline int sym_archive_entry_hardlink_is_set(struct archive_entry *e)`
  - `dlopen_libarchive` (function, line 89) `static inline int dlopen_libarchive(void)`

## src/shared/libaudit-util.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libaudit` (function, line 25) `int dlopen_libaudit(void)`
  - `try_audit_request` (function, line 49) `static int try_audit_request(int fd)`
  - `use_audit` (function, line 87) `bool use_audit(void)`
  - `close_audit_fd` (function, line 129) `int close_audit_fd(int fd)`
  - `open_audit_fd_or_warn` (function, line 139) `int open_audit_fd_or_warn(void)`

## src/shared/libaudit-util.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/libcrypt-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libcrypt` (function, line 23) `int dlopen_libcrypt(void)`
  - `FOREACH_STRING` (function, line 46) `FOREACH_STRING(soname, "libcrypt.so.2", "libcrypt.so.1", "libcrypt.so.1.1")`
  - `make_salt` (function, line 75) `int make_salt(char **ret)`
  - `hash_password` (function, line 100) `int hash_password(const char *password, char **ret)`
  - `test_password_one` (function, line 121) `int test_password_one(const char *hashed_password, const char *password)`
  - `test_password_many` (function, line 145) `int test_password_many(char **hashed_password, const char *password)`
  - `STRV_FOREACH` (function, line 150) `STRV_FOREACH(hpw, hashed_password)`
  - `looks_like_hashed_password` (function, line 162) `bool looks_like_hashed_password(const char *s)`

## src/shared/libcrypt-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_libcrypt` (function, line 14) `static inline int dlopen_libcrypt(void)`
  - `hash_password` (function, line 18) `static inline int hash_password(const char *password, char **ret)`

## src/shared/libfido2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fido_log_propagate_handler` (function, line 76) `static void fido_log_propagate_handler(const char *s)`
  - `dlopen_libfido2` (function, line 82) `int dlopen_libfido2(void)`
  - `verify_features` (function, line 156) `static int verify_features(
                fido_dev_t *d,
                const char *path,
    ...`
  - `fido2_assert_set_basic_properties` (function, line 245) `static int fido2_assert_set_basic_properties(
                fido_assert_t *a,
                c...`
  - `fido2_common_assert_error_handle` (function, line 275) `static int fido2_common_assert_error_handle(int r)`
  - `fido2_is_cred_in_specific_token` (function, line 306) `static int fido2_is_cred_in_specific_token(
                const char *path,
                con...`
  - `plymouth_start_interaction` (function, line 387) `static void plymouth_start_interaction(const char *text, bool *ret_displayed)`
  - `plymouth_end_interaction` (function, line 396) `static void plymouth_end_interaction(bool *displayed)`
  - `fido2_use_hmac_hash_specific_token` (function, line 407) `static int fido2_use_hmac_hash_specific_token(
                const char *path,
                ...`
  - `STRV_FOREACH` (function, line 523) `else
                                STRV_FOREACH(i, pins)`
  - `fido2_algorithm_to_string` (function, line 632) `static const char *fido2_algorithm_to_string(int alg)`
  - `fido2_use_hmac_hash` (function, line 644) `int fido2_use_hmac_hash(
                const char *device,
                const char *rp_id,
 ...`
  - `fido2_generate_hmac_hash` (function, line 734) `int fido2_generate_hmac_hash(
                const char *device,
                const char *rp_...`
  - `STRV_FOREACH` (function, line 940) `STRV_FOREACH(i, pin)`
  - `check_device_is_fido2_with_hmac_secret` (function, line 1145) `static int check_device_is_fido2_with_hmac_secret(
                const char *path,
            ...`
  - `fido2_list_devices` (function, line 1176) `int fido2_list_devices(void)`
  - `fido2_find_device_auto` (function, line 1271) `int fido2_find_device_auto(char **ret)`
  - `fido2_have_device` (function, line 1349) `int fido2_have_device(const char *device)`
  - `parse_fido2_algorithm` (function, line 1400) `int parse_fido2_algorithm(const char *s, int *ret)`
  - `FIDO_ERR_UV_BLOCKED` (macro, line 23)

## src/shared/libfido2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fido_cbor_info_free_wrapper` (function, line 74) `static inline void fido_cbor_info_free_wrapper(fido_cbor_info_t **p)`
  - `fido_assert_free_wrapper` (function, line 79) `static inline void fido_assert_free_wrapper(fido_assert_t **p)`
  - `fido_dev_free_wrapper` (function, line 84) `static inline void fido_dev_free_wrapper(fido_dev_t **p)`
  - `fido_cred_free_wrapper` (function, line 91) `static inline void fido_cred_free_wrapper(fido_cred_t **p)`
  - `parse_fido2_algorithm` (function, line 129) `static inline int parse_fido2_algorithm(const char *s, int *ret)`
  - `FIDO2_SALT_SIZE` (macro, line 5)

## src/shared/libmount-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libmount` (function, line 44) `int dlopen_libmount(void)`
  - `libmount_parse_full` (function, line 88) `int libmount_parse_full(
                const char *path,
                FILE *source,
        ...`
  - `libmount_parse_fstab` (function, line 129) `int libmount_parse_fstab(
        struct libmnt_table **ret_table,
        struct libmnt_iter **r...`
  - `libmount_is_leaf` (function, line 136) `int libmount_is_leaf(
                struct libmnt_table *table,
                struct libmnt_f...`

## src/shared/libmount-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `libmnt_monitor` (struct, line 80)
  - `libmount_parse_mountinfo` (function, line 56) `static inline int libmount_parse_mountinfo(
                FILE *source,
                struct ...`
  - `libmount_parse_with_utab` (function, line 64) `static inline int libmount_parse_with_utab(
                struct libmnt_table **ret_table,
    ...`
  - `dlopen_libmount` (function, line 81) `static inline int dlopen_libmount(void)`
  - `sym_mnt_unref_monitor` (function, line 85) `static inline void* sym_mnt_unref_monitor(struct libmnt_monitor *p)`

## src/shared/local-addresses.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `address_compare` (function, line 12) `static int address_compare(const struct local_address *a, const struct local_address *b)`
  - `has_local_address` (function, line 41) `bool has_local_address(const struct local_address *addresses, size_t n_addresses, const struct lo...`
  - `suppress_duplicates` (function, line 52) `static void suppress_duplicates(struct local_address *list, size_t *n_list)`
  - `add_local_address_full` (function, line 74) `static int add_local_address_full(
                struct local_address **list,
                s...`
  - `add_local_address` (function, line 107) `int add_local_address(
                struct local_address **list,
                size_t *n_lis...`
  - `local_addresses` (function, line 121) `int local_addresses(
                sd_netlink *context,
                int ifindex,
          ...`
  - `add_local_gateway` (function, line 235) `static int add_local_gateway(
                struct local_address **list,
                size_t...`
  - `parse_nexthop_one` (function, line 252) `static int parse_nexthop_one(
                struct local_address **list,
                size_t...`
  - `parse_nexthops` (function, line 318) `static int parse_nexthops(
                struct local_address **list,
                size_t *n...`
  - `local_gateways` (function, line 361) `int local_gateways(
                sd_netlink *context,
                int ifindex,
           ...`
  - `add_local_outbound` (function, line 527) `static int add_local_outbound(
                struct local_address **list,
                size_...`
  - `add_local_outbound_by_prefsrc` (function, line 540) `static int add_local_outbound_by_prefsrc(
                struct local_address **list,
          ...`
  - `FOREACH_ARRAY` (function, line 561) `FOREACH_ARRAY(a, addresses, n_addresses)`
  - `local_outbounds` (function, line 581) `int local_outbounds(
                sd_netlink *context,
                int ifindex,
          ...`
  - `FOREACH_ARRAY` (function, line 614) `FOREACH_ARRAY(i, gateways, n_gateways)`

## src/shared/local-addresses.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `local_address` (struct, line 7)

## src/shared/locale-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `locale_context_clear` (function, line 18) `void locale_context_clear(LocaleContext *c)`
  - `locale_context_load_proc` (function, line 27) `static int locale_context_load_proc(LocaleContext *c, LocaleLoadFlag flag)`
  - `locale_context_load_conf` (function, line 59) `static int locale_context_load_conf(LocaleContext *c, LocaleLoadFlag flag)`
  - `locale_context_load_env` (function, line 106) `static int locale_context_load_env(LocaleContext *c, LocaleLoadFlag flag)`
  - `locale_context_load` (function, line 128) `int locale_context_load(LocaleContext *c, LocaleLoadFlag flag)`
  - `locale_context_build_env` (function, line 156) `int locale_context_build_env(const LocaleContext *c, char ***ret_set, char ***ret_unset)`
  - `locale_context_save` (function, line 188) `int locale_context_save(LocaleContext *c, char ***ret_set, char ***ret_unset)`
  - `locale_context_merge` (function, line 232) `int locale_context_merge(const LocaleContext *c, char *l[_VARIABLE_LC_MAX])`
  - `locale_context_take` (function, line 246) `void locale_context_take(LocaleContext *c, char *l[_VARIABLE_LC_MAX])`
  - `locale_context_equal` (function, line 254) `bool locale_context_equal(const LocaleContext *c, char *l[_VARIABLE_LC_MAX])`
  - `locale_setup` (function, line 265) `int locale_setup(char ***environment)`
  - `etc_locale_conf` (function, line 303) `const char* etc_locale_conf(void)`
  - `etc_vconsole_conf` (function, line 312) `const char* etc_vconsole_conf(void)`

## src/shared/locale-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LocaleContext` (struct, line 9)

## src/shared/log-assert-critical.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_set_assert_return_is_critical` (function, line 8) `void log_set_assert_return_is_critical(bool b)`
  - `log_set_assert_return_is_critical_from_env` (function, line 12) `void log_set_assert_return_is_critical_from_env(void)`
  - `log_get_assert_return_is_critical` (function, line 28) `bool log_get_assert_return_is_critical(void)`

## src/shared/log-assert-critical.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/log-link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Link` (struct, line 24)
  - `log_interface_full_errno_zerook` (macro, line 5)
  - `log_interface_full_errno` (macro, line 12)
  - `log_link_full_errno_zerook` (macro, line 30)
  - `log_link_full_errno` (macro, line 36)
  - `log_link_full` (macro, line 43)
  - `log_link_debug` (macro, line 45)
  - `log_link_info` (macro, line 47)
  - `log_link_notice` (macro, line 48)
  - `log_link_warning` (macro, line 49)
  - `log_link_error` (macro, line 50)
  - `log_link_debug_errno` (macro, line 51)
  - `log_link_info_errno` (macro, line 53)
  - `log_link_notice_errno` (macro, line 54)
  - `log_link_warning_errno` (macro, line 55)
  - `log_link_error_errno` (macro, line 56)
  - `LOG_LINK_MESSAGE` (macro, line 57)
  - `LOG_LINK_INTERFACE` (macro, line 59)

## src/shared/logs-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `ParseFieldVec` (struct, line 148)
  - `JsonData` (struct, line 1085)
  - `print_catalog` (function, line 44) `static int print_catalog(FILE *f, sd_journal *j)`
  - `url_from_catalog` (function, line 75) `static int url_from_catalog(sd_journal *j, char **ret)`
  - `parse_field` (function, line 112) `static int parse_field(
                const void *data,
                size_t length,
        ...`
  - `parse_fieldv` (function, line 161) `static int parse_fieldv(
                const void *data,
                size_t length,
       ...`
  - `field_set_test` (function, line 182) `static int field_set_test(const Set *fields, const char *name, size_t n)`
  - `shall_print` (function, line 192) `static bool shall_print(const char *p, size_t l, OutputFlags flags)`
  - `print_multiline` (function, line 207) `static bool print_multiline(
                FILE *f,
                unsigned prefix,
          ...`
  - `output_timestamp_monotonic` (function, line 315) `static int output_timestamp_monotonic(
                FILE *f,
                OutputMode mode,
...`
  - `output_timestamp_realtime` (function, line 358) `static int output_timestamp_realtime(
                FILE *f,
                OutputMode mode,
 ...`
  - `parse_display_realtime` (function, line 447) `static void parse_display_realtime(
                sd_journal *j,
                const char *so...`
  - `parse_display_timestamp` (function, line 485) `static void parse_display_timestamp(
                sd_journal *j,
                const char *s...`
  - `output_short` (function, line 525) `static int output_short(
                FILE *f,
                sd_journal *j,
                ...`
  - `JOURNAL_FOREACH_DATA_RETVAL` (function, line 579) `JOURNAL_FOREACH_DATA_RETVAL(j, data, length, r)`
  - `get_display_realtime` (function, line 748) `static int get_display_realtime(sd_journal *j, usec_t *ret)`
  - `JOURNAL_FOREACH_DATA_RETVAL` (function, line 761) `JOURNAL_FOREACH_DATA_RETVAL(j, data, length, r)`
  - `output_verbose` (function, line 782) `static int output_verbose(
                FILE *f,
                sd_journal *j,
              ...`
  - `JOURNAL_FOREACH_DATA_RETVAL` (function, line 835) `JOURNAL_FOREACH_DATA_RETVAL(j, data, length, r)`
  - `output_export` (function, line 910) `static int output_export(
                FILE *f,
                sd_journal *j,
               ...`
  - `JOURNAL_FOREACH_DATA_RETVAL` (function, line 979) `JOURNAL_FOREACH_DATA_RETVAL(j, data, length, r)`
  - `json_escape` (function, line 1032) `void json_escape(
                FILE *f,
                const char* p,
                size_t ...`
  - `json_data_free` (function, line 1089) `static JsonData* json_data_free(JsonData *d)`
  - `update_json_data` (function, line 1105) `static int update_json_data(
                Hashmap *h,
                OutputFlags flags,
     ...`
  - `update_json_data_split` (function, line 1161) `static int update_json_data_split(
                Hashmap *h,
                OutputFlags flags,...`
  - `journal_entry_to_json` (function, line 1195) `int journal_entry_to_json(
                sd_journal *j,
                OutputFlags flags,
    ...`
  - `HASHMAP_FOREACH` (function, line 1305) `HASHMAP_FOREACH(d, h)`
  - `output_json` (function, line 1327) `static int output_json(
                FILE *f,
                sd_journal *j,
                O...`
  - `output_cat_field` (function, line 1351) `static int output_cat_field(
                FILE *f,
                sd_journal *j,
            ...`
  - `output_cat` (function, line 1408) `static int output_cat(
                FILE *f,
                sd_journal *j,
                Ou...`
  - `SET_FOREACH` (function, line 1454) `SET_FOREACH(field, output_fields)`
  - `show_journal_entry` (function, line 1493) `int show_journal_entry(
                FILE *f,
                sd_journal *j,
                O...`
  - `maybe_print_begin_newline` (function, line 1532) `static int maybe_print_begin_newline(FILE *f, OutputFlags *flags)`
  - `show_journal` (function, line 1547) `int show_journal(
                FILE *f,
                sd_journal *j,
                OutputM...`
  - `add_matches_for_invocation_id` (function, line 1669) `int add_matches_for_invocation_id(sd_journal *j, sd_id128_t id)`
  - `add_matches_for_coredump_uid` (function, line 1695) `static int add_matches_for_coredump_uid(sd_journal *j, MatchUnitFlag flags, const char *unit)`
  - `add_matches_for_unit_full` (function, line 1727) `int add_matches_for_unit_full(sd_journal *j, MatchUnitFlag flags, const char *unit)`
  - `add_matches_for_user_unit_full` (function, line 1769) `int add_matches_for_user_unit_full(sd_journal *j, MatchUnitFlag flags, uid_t uid, const char *unit)`
  - `add_match_boot_id` (function, line 1815) `int add_match_boot_id(sd_journal *j, sd_id128_t id)`
  - `add_match_this_boot` (function, line 1833) `int add_match_this_boot(sd_journal *j, const char *machine)`
  - `show_journal_by_unit` (function, line 1855) `int show_journal_by_unit(
                FILE *f,
                const char *unit,
            ...`
  - `journal_get_id128` (function, line 1913) `static int journal_get_id128(sd_journal *j, const char *field, sd_id128_t *ret)`
  - `journal_get_invocation_id` (function, line 1946) `static int journal_get_invocation_id(sd_journal *j, sd_id128_t *ret)`
  - `FOREACH_STRING` (function, line 1951) `FOREACH_STRING(s,
                       "_SYSTEMD_INVOCATION_ID",       /* By the systemd unit. ...`
  - `set_matches_for_discover_id` (function, line 1976) `static int set_matches_for_discover_id(
                sd_journal *j,
                LogIdType ...`
  - `journal_browse_prepare` (function, line 2338) `void journal_browse_prepare(void)`
  - `PRINT_LINE_THRESHOLD` (macro, line 40)
  - `PRINT_CHAR_THRESHOLD` (macro, line 41)
  - `JSON_THRESHOLD` (macro, line 42)
  - `PARSE_FIELD_VEC_ENTRY` (macro, line 154)

## src/shared/logs-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LogId` (struct, line 8)
  - `add_matches_for_unit` (function, line 57) `static inline int add_matches_for_unit(sd_journal *j, const char *unit)`
  - `add_matches_for_user_unit` (function, line 61) `static inline int add_matches_for_user_unit(sd_journal *j, const char *unit)`
  - `journal_find_boot` (function, line 103) `static inline int journal_find_boot(
                sd_journal *j,
                sd_id128_t id...`
  - `journal_get_boots` (function, line 124) `static inline int journal_get_boots(
                sd_journal *j,
                bool advance_...`

## src/shared/loop-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `cleanup_clear_loop_close` (function, line 34) `static void cleanup_clear_loop_close(int *fd)`
  - `loop_is_bound` (function, line 42) `static int loop_is_bound(int fd)`
  - `open_lock_fd` (function, line 55) `static int open_lock_fd(int primary_fd, int operation)`
  - `loop_configure_verify_direct_io` (function, line 70) `static int loop_configure_verify_direct_io(int fd, const struct loop_config *c)`
  - `loop_configure_verify` (function, line 106) `static int loop_configure_verify(int fd, const struct loop_config *c)`
  - `loop_configure_fallback` (function, line 163) `static int loop_configure_fallback(int fd, const struct loop_config *c)`
  - `loop_configure` (function, line 221) `static int loop_configure(
                int nr,
                int open_flags,
              ...`
  - `fd_get_max_discard` (function, line 377) `static int fd_get_max_discard(int fd, uint64_t *ret)`
  - `fd_set_max_discard` (function, line 400) `static int fd_set_max_discard(int fd, uint64_t max_discard)`
  - `loop_device_make_internal` (function, line 415) `static int loop_device_make_internal(
                const char *path,
                int fd,
 ...`
  - `loop_flags_mangle` (function, line 654) `static uint32_t loop_flags_mangle(uint32_t loop_flags)`
  - `loop_device_make` (function, line 664) `int loop_device_make(
                int fd,
                int open_flags,
                uin...`
  - `loop_device_make_by_path_at` (function, line 689) `int loop_device_make_by_path_at(
                int dir_fd,
                const char *path,
  ...`
  - `loop_device_make_by_path_memory` (function, line 761) `int loop_device_make_by_path_memory(
                const char *path,
                int open_f...`
  - `loop_device_free` (function, line 803) `static LoopDevice* loop_device_free(LoopDevice *d)`
  - `loop_device_relinquish` (function, line 886) `void loop_device_relinquish(LoopDevice *d)`
  - `loop_device_unrelinquish` (function, line 895) `void loop_device_unrelinquish(LoopDevice *d)`
  - `loop_device_open` (function, line 900) `int loop_device_open(
                sd_device *dev,
                int open_flags,
           ...`
  - `loop_device_open_from_fd` (function, line 1003) `int loop_device_open_from_fd(
                int fd,
                int open_flags,
           ...`
  - `loop_device_open_from_path` (function, line 1019) `int loop_device_open_from_path(
                const char *path,
                int open_flags,...`
  - `resize_partition` (function, line 1037) `static int resize_partition(int partition_fd, uint64_t offset, uint64_t size)`
  - `loop_device_refresh_size` (function, line 1108) `int loop_device_refresh_size(LoopDevice *d, uint64_t offset, uint64_t size)`
  - `loop_device_flock` (function, line 1143) `int loop_device_flock(LoopDevice *d, int operation)`
  - `loop_device_sync` (function, line 1166) `int loop_device_sync(LoopDevice *d)`
  - `loop_device_set_autoclear` (function, line 1175) `int loop_device_set_autoclear(LoopDevice *d, bool autoclear)`
  - `loop_device_set_filename` (function, line 1194) `int loop_device_set_filename(LoopDevice *d, const char *name)`

## src/shared/loop-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `LoopDevice` (struct, line 8)
  - `loop_device_make_by_path` (function, line 31) `static inline int loop_device_make_by_path(const char *path, int open_flags, uint32_t sector_size...`
  - `LOOP_DEVICE_IS_FOREIGN` (macro, line 27)

## src/shared/loopback-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `state` (struct, line 15)
  - `generic_handler` (function, line 22) `static int generic_handler(sd_netlink *rtnl, sd_netlink_message *m, void *userdata)`
  - `start_loopback` (function, line 43) `static int start_loopback(sd_netlink *rtnl, struct state *s)`
  - `add_ipv4_address` (function, line 66) `static int add_ipv4_address(sd_netlink *rtnl, struct state *s)`
  - `add_ipv6_address` (function, line 101) `static int add_ipv6_address(sd_netlink *rtnl, struct state *s)`
  - `check_loopback` (function, line 137) `static int check_loopback(sd_netlink *rtnl)`
  - `loopback_setup` (function, line 157) `int loopback_setup(void)`
  - `LOOPBACK_SETUP_TIMEOUT_USEC` (macro, line 12)

## src/shared/loopback-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/lsm-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `lsm_supported` (function, line 10) `int lsm_supported(const char *name)`

## src/shared/lsm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/machine-bind-user.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `check_etc_passwd_collisions` (function, line 18) `static int check_etc_passwd_collisions(
                const char *directory,
                co...`
  - `check_etc_group_collisions` (function, line 53) `static int check_etc_group_collisions(
                const char *directory,
                con...`
  - `convert_user` (function, line 88) `static int convert_user(
                const char *directory,
                UserRecord *u,
  ...`
  - `find_free_uid` (function, line 171) `static int find_free_uid(const char *directory, uid_t *current_uid)`
  - `machine_bind_user_context_free` (function, line 196) `MachineBindUserContext* machine_bind_user_context_free(MachineBindUserContext *c)`
  - `FOREACH_ARRAY` (function, line 200) `FOREACH_ARRAY(d, c->data, c->n_data)`
  - `machine_bind_user_prepare` (function, line 210) `int machine_bind_user_prepare(
                const char *directory,
                char **bind...`
  - `STRV_FOREACH` (function, line 241) `STRV_FOREACH(n, bind_user)`

## src/shared/machine-bind-user.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MachineBindUserData` (struct, line 6)
  - `MachineBindUserContext` (struct, line 16)

## src/shared/machine-credential.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `machine_credential_done` (function, line 14) `static void machine_credential_done(MachineCredential *cred)`
  - `machine_credential_context_done` (function, line 22) `void machine_credential_context_done(MachineCredentialContext *ctx)`
  - `machine_credential_find` (function, line 31) `MachineCredential* machine_credential_find(MachineCredentialContext *ctx, const char *id)`
  - `machine_credential_add` (function, line 42) `int machine_credential_add(
                MachineCredentialContext *ctx,
                const ...`
  - `machine_credential_add_and_log` (function, line 79) `static int machine_credential_add_and_log(
                MachineCredentialContext *ctx,
       ...`
  - `machine_credential_set` (function, line 104) `int machine_credential_set(MachineCredentialContext *ctx, const char *cred_str)`
  - `machine_credential_load` (function, line 128) `int machine_credential_load(MachineCredentialContext *ctx, const char *cred_path)`

## src/shared/machine-credential.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MachineCredential` (struct, line 6)
  - `MachineCredentialContext` (struct, line 12)

## src/shared/machine-id-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `acquire_machine_id_from_credential` (function, line 31) `static int acquire_machine_id_from_credential(sd_id128_t *ret_machine_id)`
  - `acquire_machine_id` (function, line 59) `static int acquire_machine_id(const char *root, bool machine_id_from_firmware, sd_id128_t *ret)`
  - `machine_id_setup` (function, line 131) `int machine_id_setup(const char *root, sd_id128_t machine_id, MachineIdSetupFlags flags, sd_id128...`
  - `WITH_UMASK` (function, line 138) `WITH_UMASK(0000)`
  - `WITH_UMASK` (function, line 259) `WITH_UMASK(0022)`
  - `machine_id_commit` (function, line 297) `int machine_id_commit(const char *root)`
  - `FOREACH_STRING` (function, line 307) `FOREACH_STRING(sync_path, "/etc/", "/var/")`

## src/shared/machine-id-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/macvlan-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/macvlan-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/main-func.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main_prepare` (function, line 14) `void main_prepare(int argc, char *argv[])`
  - `main_finalize` (function, line 19) `void main_finalize(int r, int exit_status)`
  - `exit_failure_if_negative` (function, line 29) `int exit_failure_if_negative(int result)`
  - `exit_failure_if_nonzero` (function, line 33) `int exit_failure_if_nonzero(int result)`

## src/shared/main-func.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `main` (function, line 12) `int main(int argc, char *argv[])`
  - `_DEFINE_MAIN_FUNCTION` (macro, line 10)
  - `DEFINE_MAIN_FUNCTION` (macro, line 27)
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (macro, line 35)

## src/shared/metrics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `metrics_setup_varlink_server` (function, line 9) `int metrics_setup_varlink_server(
                sd_varlink_server **server, /* in and out param...`
  - `metric_family_build_json` (function, line 64) `static int metric_family_build_json(const MetricFamily *mf, sd_json_variant **ret)`
  - `metrics_method_describe` (function, line 74) `int metrics_method_describe(
                const MetricFamily metric_family_table[],
          ...`
  - `metrics_method_list` (function, line 111) `int metrics_method_list(
                const MetricFamily metric_family_table[],
              ...`
  - `metric_build_send` (function, line 147) `static int metric_build_send(MetricFamilyContext *context, const char *object, sd_json_variant *v...`
  - `metric_build_send_string` (function, line 169) `int metric_build_send_string(MetricFamilyContext *context, const char *object, const char *value,...`
  - `metric_build_send_unsigned` (function, line 182) `int metric_build_send_unsigned(MetricFamilyContext *context, const char *object, uint64_t value, ...`

## src/shared/metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MetricFamilyContext` (struct, line 16)
  - `MetricFamily` (struct, line 23)

## src/shared/mkdir-label.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkdirat_label` (function, line 10) `int mkdirat_label(int dirfd, const char *path, mode_t mode)`
  - `mkdirat_safe_label` (function, line 27) `int mkdirat_safe_label(int dir_fd, const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlag...`
  - `mkdirat_parents_label` (function, line 31) `int mkdirat_parents_label(int dir_fd, const char *path, mode_t mode)`
  - `mkdir_parents_safe_label` (function, line 35) `int mkdir_parents_safe_label(const char *prefix, const char *path, mode_t mode, uid_t uid, gid_t ...`
  - `mkdir_p_label` (function, line 39) `int mkdir_p_label(const char *path, mode_t mode)`

## src/shared/mkdir-label.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mkdir_label` (function, line 8) `static inline int mkdir_label(const char *path, mode_t mode)`
  - `mkdir_safe_label` (function, line 14) `static inline int mkdir_safe_label(const char *path, mode_t mode, uid_t uid, gid_t gid, MkdirFlag...`
  - `mkdir_parents_label` (function, line 18) `static inline int mkdir_parents_label(const char *path, mode_t mod)`

## src/shared/mkfs-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mkfs_exists` (function, line 19) `int mkfs_exists(const char *fstype)`
  - `mkfs_supports_root_option` (function, line 41) `int mkfs_supports_root_option(const char *fstype)`
  - `mangle_linux_fs_label` (function, line 45) `static int mangle_linux_fs_label(const char *s, size_t max_len, char **ret)`
  - `mangle_fat_label` (function, line 75) `static int mangle_fat_label(const char *s, char **ret)`
  - `do_mcopy` (function, line 99) `static int do_mcopy(const char *node, const char *root)`
  - `make_filesystem` (function, line 167) `int make_filesystem(
                const char *node,
                const char *fstype,
      ...`
  - `STRV_FOREACH_PAIR` (function, line 547) `STRV_FOREACH_PAIR(k, v, env)
                        if (setenv(*k, *v, /* replace= */ true) < 0)`
  - `mkfs_options_from_env` (function, line 586) `int mkfs_options_from_env(const char *component, const char *fstype, char ***ret)`

## src/shared/mkfs-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/module-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libkmod` (function, line 29) `int dlopen_libkmod(void)`
  - `parse_proc_cmdline_item` (function, line 55) `static int parse_proc_cmdline_item(const char *key, const char *value, void *data)`
  - `module_load_and_warn` (function, line 72) `int module_load_and_warn(struct kmod_ctx *ctx, const char *module, bool verbose)`
  - `sym_kmod_list_foreach` (function, line 97) `sym_kmod_list_foreach(itr, modlist)`
  - `_printf_` (function, line 164) `_printf_(6,0) static void systemd_kmod_log(
                void *data,
                int prior...`
  - `module_setup_context` (function, line 176) `int module_setup_context(struct kmod_ctx **ret)`

## src/shared/module-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `kmod_ctx` (struct, line 42)
  - `dlopen_libkmod` (function, line 43) `static inline int dlopen_libkmod(void)`
  - `module_setup_context` (function, line 47) `static inline int module_setup_context(struct kmod_ctx **ret)`
  - `module_load_and_warn` (function, line 51) `static inline int module_load_and_warn(struct kmod_ctx *ctx, const char *module, bool verbose)`
  - `sym_kmod_list_foreach` (macro, line 31)

## src/shared/mount-setup.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `MountPoint` (struct, line 34)
  - `cgroupfs_mount_options` (function, line 44) `static int cgroupfs_mount_options(int priority, const char *type, char **ret)`
  - `mount_cgroupfs` (function, line 67) `int mount_cgroupfs(const char *path)`
  - `usrquota_mount_option` (function, line 90) `static int usrquota_mount_option(int priority, const char *type, char **ret)`
  - `mount_point_is_api` (function, line 245) `bool mount_point_is_api(const char *path)`
  - `mount_point_ignore` (function, line 256) `bool mount_point_ignore(const char *path)`
  - `mount_one` (function, line 277) `static int mount_one(const MountPoint *p, bool relabel)`
  - `mount_points_setup` (function, line 348) `static int mount_points_setup(size_t n, bool loaded_policy)`
  - `mount_setup_early` (function, line 359) `int mount_setup_early(void)`
  - `relabel_cb` (function, line 366) `static int relabel_cb(
                RecurseDirEvent event,
                const char *path,
 ...`
  - `relabel_tree` (function, line 397) `static int relabel_tree(const char *path)`
  - `relabel_extra` (function, line 407) `static int relabel_extra(void)`
  - `STRV_FOREACH` (function, line 425) `STRV_FOREACH(file, files)`
  - `mount_setup` (function, line 476) `int mount_setup(bool loaded_policy, bool leave_propagation)`
  - `N_EARLY_MOUNT` (macro, line 239)
  - `N_EARLY_MOUNT` (macro, line 241)

## src/shared/mount-setup.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/mount-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `umount_recursive_full` (function, line 41) `int umount_recursive_full(const char *prefix, int flags, char **keep)`
  - `STRV_FOREACH` (function, line 84) `STRV_FOREACH(k, keep)
                                /* Match against anything in the path to th...`
  - `ms_flags_to_mount_attr` (function, line 122) `static uint64_t ms_flags_to_mount_attr(unsigned long a)`
  - `ms_flags_to_mount_attr_clr` (function, line 155) `static uint64_t ms_flags_to_mount_attr_clr(unsigned long a)`
  - `bind_remount_recursive_with_mountinfo` (function, line 177) `int bind_remount_recursive_with_mountinfo(
                const char *prefix,
                un...`
  - `STRV_FOREACH` (function, line 291) `STRV_FOREACH(i, deny_list)`
  - `bind_remount_one_with_mountinfo` (function, line 418) `int bind_remount_one_with_mountinfo(
                const char *path,
                unsigned l...`
  - `bind_remount_one` (function, line 499) `int bind_remount_one(const char *path, unsigned long new_flags, unsigned long flags_mask)`
  - `mount_switch_root_pivot` (function, line 509) `static int mount_switch_root_pivot(int fd_newroot, const char *path)`
  - `mount_switch_root_move` (function, line 525) `static int mount_switch_root_move(int fd_newroot, const char *path)`
  - `mount_switch_root_full` (function, line 540) `int mount_switch_root_full(const char *path, unsigned long mount_propagation_flag, bool force_ms_...`
  - `repeat_unmount` (function, line 591) `int repeat_unmount(const char *path, int flags)`
  - `mode_to_inaccessible_node` (function, line 612) `int mode_to_inaccessible_node(
                const char *runtime_dir,
                mode_t mo...`
  - `mount_flags_to_string` (function, line 675) `int mount_flags_to_string(unsigned long flags, char **ret)`
  - `FOREACH_ELEMENT` (function, line 710) `FOREACH_ELEMENT(entry, map)
                if (flags & entry->flag)`
  - `mount_verbose_full` (function, line 725) `int mount_verbose_full(
                int error_log_level,
                const char *what,
  ...`
  - `umount_verbose` (function, line 776) `int umount_verbose(
                int error_log_level,
                const char *where,
     ...`
  - `umountat_detach_verbose` (function, line 791) `int umountat_detach_verbose(
                int error_log_level,
                int fd,
       ...`
  - `mount_exchange_graceful` (function, line 838) `int mount_exchange_graceful(int fsmount_fd, const char *dest, bool mount_beneath)`
  - `mount_option_mangle` (function, line 869) `int mount_option_mangle(
                const char *options,
                unsigned long mount...`
  - `mount_in_namespace_legacy` (function, line 950) `static int mount_in_namespace_legacy(
                const char *chased_src_path,
              ...`
  - `mount_in_namespace` (function, line 1178) `static int mount_in_namespace(
                const PidRef *target,
                const char *...`
  - `bind_mount_in_namespace` (function, line 1345) `int bind_mount_in_namespace(
                const PidRef *target,
                const char *pr...`
  - `mount_image_in_namespace` (function, line 1363) `int mount_image_in_namespace(
                const PidRef *target,
                const char *p...`
  - `make_mount_point` (function, line 1383) `int make_mount_point(const char *path)`
  - `fd_make_mount_point` (function, line 1403) `int fd_make_mount_point(int fd)`
  - `mount_fd_clone` (function, line 1421) `int mount_fd_clone(int mount_fd, bool recursive, int *replacement_fd)`
  - `make_userns` (function, line 1518) `int make_userns(uid_t uid_shift,
                uid_t uid_range,
                uid_t source_ow...`
  - `open_tree_attr_with_fallback` (function, line 1600) `int open_tree_attr_with_fallback(int dir_fd, const char *path, unsigned flags, struct mount_attr ...`
  - `open_tree_try_drop_idmap` (function, line 1630) `int open_tree_try_drop_idmap(int dir_fd, const char *path, unsigned flags)`
  - `remount_idmap_fd` (function, line 1666) `int remount_idmap_fd(
                char **paths,
                int userns_fd,
              ...`
  - `remount_idmap` (function, line 1726) `int remount_idmap(
                char **p,
                uid_t uid_shift,
                uid...`
  - `sub_mount_clear` (function, line 1743) `static void sub_mount_clear(SubMount *s)`
  - `sub_mount_array_free` (function, line 1750) `void sub_mount_array_free(SubMount *s, size_t n)`
  - `sub_mount_compare` (function, line 1761) `static int sub_mount_compare(const SubMount *a, const SubMount *b)`
  - `sub_mount_drop` (function, line 1769) `static void sub_mount_drop(SubMount *s, size_t n)`
  - `get_sub_mounts` (function, line 1781) `int get_sub_mounts(const char *prefix, SubMount **ret_mounts, size_t *ret_n_mounts)`
  - `bind_mount_submounts` (function, line 1862) `int bind_mount_submounts(
                const char *source,
                const char *target)`
  - `FOREACH_ARRAY` (function, line 1882) `FOREACH_ARRAY(m, mounts, n)`
  - `make_mount_point_inode_from_mode` (function, line 1911) `int make_mount_point_inode_from_mode(int dir_fd, const char *dest, mode_t source_mode, mode_t tar...`
  - `make_mount_point_inode_from_path` (function, line 1921) `int make_mount_point_inode_from_path(const char *source, const char *dest, mode_t access_mode)`
  - `trigger_automount_at` (function, line 1933) `int trigger_automount_at(int dir_fd, const char *path)`
  - `credentials_fs_mount_flags` (function, line 1947) `unsigned long credentials_fs_mount_flags(bool ro)`
  - `fsmount_credentials_fs` (function, line 1952) `int fsmount_credentials_fs(int *ret_fsfd)`
  - `mount_credentials_fs` (function, line 2001) `int mount_credentials_fs(const char *path)`
  - `make_fsmount` (function, line 2013) `int make_fsmount(
                int error_log_level,
                const char *what,
        ...`
  - `umount_and_rmdir_and_free` (function, line 2099) `char* umount_and_rmdir_and_free(char *p)`
  - `umount_and_free` (function, line 2109) `char* umount_and_free(char *p)`
  - `umount_and_unlink_and_free` (function, line 2118) `char* umount_and_unlink_and_free(char *p)`
  - `path_get_mount_info_at` (function, line 2128) `int path_get_mount_info_at(
                int dir_fd,
                const char *path,
       ...`
  - `path_is_network_fs_harder_at` (function, line 2203) `int path_is_network_fs_harder_at(int dir_fd, const char *path)`
  - `MS_CONVERTIBLE_FLAGS` (macro, line 120)

## src/shared/mount-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SubMount` (struct, line 6)
  - `umount_recursive` (function, line 21) `static inline int umount_recursive(const char *prefix, int flags)`
  - `bind_remount_recursive` (function, line 26) `static inline int bind_remount_recursive(const char *prefix, unsigned long new_flags, unsigned lo...`
  - `mount_switch_root` (function, line 34) `static inline int mount_switch_root(const char *path, unsigned long mount_propagation_flag)`
  - `mount_follow_verbose` (function, line 46) `static inline int mount_follow_verbose(
                int error_log_level,
                cons...`
  - `mount_nofollow_verbose` (function, line 56) `static inline int mount_nofollow_verbose(
                int error_log_level,
                co...`
  - `path_get_mount_info` (function, line 176) `static inline int path_get_mount_info(const char *path, char **ret_fstype, char **ret_options, ch...`
  - `path_is_network_fs_harder` (function, line 181) `static inline int path_is_network_fs_harder(const char *path)`

## src/shared/mstack.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mstack_mount_done` (function, line 32) `static void mstack_mount_done(MStackMount *m)`
  - `mstack_done` (function, line 43) `static void mstack_done(MStack *mstack)`
  - `mstack_free` (function, line 58) `MStack* mstack_free(MStack *mstack)`
  - `validate_prefix_name` (function, line 67) `static int validate_prefix_name(const char *name, const char *prefix, char **ret_parameter)`
  - `mstack_find` (function, line 91) `static MStackMount *mstack_find(MStack *mstack, MStackMountType t, const char *sort_key, const ch...`
  - `FOREACH_ARRAY` (function, line 94) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mstack_load_one` (function, line 111) `static int mstack_load_one(MStack *mstack, const char *dir, int dir_fd, const char *fname)`
  - `mount_compare_func` (function, line 295) `static int mount_compare_func(const MStackMount *a, const MStackMount *b)`
  - `mstack_remove` (function, line 321) `static void mstack_remove(MStack *mstack, MStackMountType t)`
  - `FOREACH_ARRAY` (function, line 326) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mstack_normalize` (function, line 335) `static int mstack_normalize(MStack *mstack)`
  - `FOREACH_ARRAY` (function, line 345) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `FOREACH_ARRAY` (function, line 385) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `FOREACH_ARRAY` (function, line 432) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)
                if ((m->mount_type == MSTACK_R...`
  - `mstack_load_now` (function, line 444) `static int mstack_load_now(MStack *mstack, const char *dir, int dir_fd, MStackFlags flags)`
  - `FOREACH_ARRAY` (function, line 473) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `mount_get_fd` (function, line 482) `static int mount_get_fd(MStackMount *m)`
  - `mount_is_ro` (function, line 496) `static bool mount_is_ro(MStackMount *m, MStackFlags flags)`
  - `mount_name` (function, line 503) `static const char* mount_name(MStackMount *m)`
  - `mstack_open_images` (function, line 517) `int mstack_open_images(
                MStack *mstack,
                sd_varlink *mountfsd_link...`
  - `FOREACH_ARRAY` (function, line 539) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mount_get_fd` (function, line 668) `mount_get_fd(m),
                                                /* path= */ "",
                ...`
  - `mstack_has_writable_layers` (function, line 690) `static int mstack_has_writable_layers(MStack *mstack, MStackFlags flags)`
  - `fsconfig_add_layer` (function, line 703) `static int fsconfig_add_layer(int sb_fd, const char *key, int layer_fd)`
  - `mstack_make_overlayfs` (function, line 730) `static int mstack_make_overlayfs(
                MStack *mstack,
                const char *tem...`
  - `mstack_make_mounts` (function, line 922) `int mstack_make_mounts(
                MStack *mstack,
                const char *temp_mount_di...`
  - `mstack_bind_mounts` (function, line 994) `int mstack_bind_mounts(
                MStack *mstack,
                const char *where,
      ...`
  - `FOREACH_ARRAY` (function, line 1045) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`
  - `mstack_apply` (function, line 1082) `int mstack_apply(
                const char *dir,
                int dir_fd,
                co...`
  - `mstack_load` (function, line 1122) `int mstack_load(const char *dir, int dir_fd, MStack **ret)`
  - `mstack_is_read_only` (function, line 1147) `int mstack_is_read_only(MStack *mstack)`
  - `mstack_is_foreign_uid_owned` (function, line 1162) `int mstack_is_foreign_uid_owned(MStack *mstack)`
  - `FOREACH_ARRAY` (function, line 1169) `FOREACH_ARRAY(m, mstack->mounts, mstack->n_mounts)`

## src/shared/mstack.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `MStackMount` (struct, line 22)
  - `MStack` (struct, line 33)
  - `MSTACK_INIT` (macro, line 43)

## src/shared/net-condition.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `net_match_clear` (function, line 19) `void net_match_clear(NetMatch *match)`
  - `net_match_is_empty` (function, line 36) `bool net_match_is_empty(const NetMatch *match)`
  - `net_condition_test_strv` (function, line 53) `static bool net_condition_test_strv(char * const *patterns, const char *string)`
  - `STRV_FOREACH` (function, line 59) `STRV_FOREACH(p, patterns)`
  - `net_condition_test_ifname` (function, line 80) `static bool net_condition_test_ifname(char * const *patterns, const char *ifname, char * const *a...`
  - `net_condition_test_property` (function, line 91) `static int net_condition_test_property(char * const *match_property, sd_device *device)`
  - `STRV_FOREACH` (function, line 95) `STRV_FOREACH(p, match_property)`
  - `net_match_config` (function, line 123) `int net_match_config(
                const NetMatch *match,
                sd_device *device,
 ...`
  - `config_parse_net_condition` (function, line 186) `int config_parse_net_condition(
                const char *unit,
                const char *fil...`
  - `config_parse_match_strv` (function, line 227) `int config_parse_match_strv(
                const char *unit,
                const char *filena...`
  - `config_parse_match_ifnames` (function, line 282) `int config_parse_match_ifnames(
                const char *unit,
                const char *fil...`
  - `config_parse_match_property` (function, line 343) `int config_parse_match_property(
                const char *unit,
                const char *fi...`

## src/shared/net-condition.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NetMatch` (struct, line 9)

## src/shared/netif-naming-scheme.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `naming_scheme_from_name` (function, line 38) `const NamingScheme* naming_scheme_from_name(const char *name)`
  - `naming_scheme` (function, line 53) `const NamingScheme* naming_scheme(void)`
  - `naming_sysattr_allowed_by_default` (function, line 114) `static int naming_sysattr_allowed_by_default(sd_device *dev)`
  - `naming_sysattr_allowed` (function, line 126) `static int naming_sysattr_allowed(sd_device *dev, const char *sysattr)`
  - `device_get_sysattr_int_filtered` (function, line 144) `int device_get_sysattr_int_filtered(sd_device *device, const char *sysattr, int *ret_value)`
  - `device_get_sysattr_unsigned_filtered` (function, line 156) `int device_get_sysattr_unsigned_filtered(sd_device *device, const char *sysattr, unsigned *ret_va...`
  - `device_get_sysattr_bool_filtered` (function, line 168) `int device_get_sysattr_bool_filtered(sd_device *device, const char *sysattr)`
  - `device_get_sysattr_value_filtered` (function, line 180) `int device_get_sysattr_value_filtered(sd_device *device, const char *sysattr, const char **ret_va...`

## src/shared/netif-naming-scheme.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NamingScheme` (struct, line 76)
  - `naming_scheme_has` (function, line 83) `static inline bool naming_scheme_has(NamingSchemeFlags flags)`

## src/shared/netif-sriov.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sr_iov_free` (function, line 17) `static SRIOV* sr_iov_free(SRIOV *sr_iov)`
  - `sr_iov_new` (function, line 36) `static int sr_iov_new(SRIOV **ret)`
  - `sr_iov_new_static` (function, line 59) `static int sr_iov_new_static(OrderedHashmap **sr_iov_by_section, const char *filename, unsigned s...`
  - `sr_iov_hash_func` (function, line 95) `void sr_iov_hash_func(const SRIOV *sr_iov, struct siphash *state)`
  - `sr_iov_compare_func` (function, line 102) `int sr_iov_compare_func(const SRIOV *s1, const SRIOV *s2)`
  - `sr_iov_has_config` (function, line 126) `bool sr_iov_has_config(SRIOV *sr_iov, SRIOVAttribute attr)`
  - `sr_iov_set_netlink_message` (function, line 153) `int sr_iov_set_netlink_message(SRIOV *sr_iov, SRIOVAttribute attr, sd_netlink_message *req)`
  - `sr_iov_get_num_vfs` (function, line 268) `int sr_iov_get_num_vfs(sd_device *device, uint32_t *ret)`
  - `sr_iov_set_num_vfs` (function, line 288) `int sr_iov_set_num_vfs(sd_device *device, uint32_t num_vfs, OrderedHashmap *sr_iov_by_section)`
  - `sr_iov_section_verify` (function, line 361) `static int sr_iov_section_verify(uint32_t num_vfs, SRIOV *sr_iov)`
  - `sr_iov_drop_invalid_sections` (function, line 382) `int sr_iov_drop_invalid_sections(uint32_t num_vfs, OrderedHashmap *sr_iov_by_section)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 387) `ORDERED_HASHMAP_FOREACH(sr_iov, sr_iov_by_section)`
  - `config_parse_sr_iov_uint32` (function, line 413) `int config_parse_sr_iov_uint32(
                const char *unit,
                const char *fil...`
  - `config_parse_sr_iov_vlan_proto` (function, line 480) `int config_parse_sr_iov_vlan_proto(
                const char *unit,
                const char ...`
  - `config_parse_sr_iov_link_state` (function, line 518) `int config_parse_sr_iov_link_state(
                const char *unit,
                const char ...`
  - `config_parse_sr_iov_boolean` (function, line 569) `int config_parse_sr_iov_boolean(
                const char *unit,
                const char *fi...`
  - `config_parse_sr_iov_mac` (function, line 626) `int config_parse_sr_iov_mac(
                const char *unit,
                const char *filena...`
  - `config_parse_sr_iov_num_vfs` (function, line 667) `int config_parse_sr_iov_num_vfs(
                const char *unit,
                const char *fi...`

## src/shared/netif-sriov.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SRIOV` (struct, line 29)

## src/shared/netif-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Link` (struct, line 127)
  - `netif_has_carrier` (function, line 24) `bool netif_has_carrier(uint8_t operstate, unsigned flags)`
  - `net_get_type_string` (function, line 38) `int net_get_type_string(sd_device *device, uint16_t iftype, char **ret)`
  - `net_get_persistent_name` (function, line 59) `const char* net_get_persistent_name(sd_device *device)`
  - `FOREACH_STRING` (function, line 64) `FOREACH_STRING(field, "ID_NET_NAME_ONBOARD", "ID_NET_NAME_SLOT", "ID_NET_NAME_PATH", "ID_NET_NAME...`
  - `net_get_unique_predictable_data` (function, line 76) `int net_get_unique_predictable_data(sd_device *device, bool use_sysname, uint64_t *ret)`
  - `net_get_unique_predictable_data_from_name` (function, line 96) `int net_get_unique_predictable_data_from_name(
                const char *name,
                ...`
  - `net_verify_hardware_address` (function, line 130) `int net_verify_hardware_address(
                const char *ifname,
                bool is_stat...`
  - `net_generate_mac` (function, line 211) `int net_generate_mac(
                const char *machine_name,
                struct ether_addr...`
  - `net_shorten_ifname` (function, line 254) `int net_shorten_ifname(char *ifname, bool check_naming_scheme)`
  - `SHORTEN_IFNAME_HASH_KEY` (macro, line 22)
  - `HASH_KEY` (macro, line 75)

## src/shared/netif-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/notify-recv.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `notify_socket_prepare_full` (function, line 17) `int notify_socket_prepare_full(
                sd_event *event,
                int64_t priority...`
  - `notify_recv_with_fds` (function, line 88) `int notify_recv_with_fds(
                int fd,
                char **ret_text,
              ...`
  - `CMSG_FOREACH` (function, line 141) `CMSG_FOREACH(cmsg, &msghdr)`
  - `notify_recv_with_fds_strv` (function, line 224) `int notify_recv_with_fds_strv(
                int fd,
                char ***ret_list,
        ...`

## src/shared/notify-recv.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `notify_socket_prepare` (function, line 14) `static inline int notify_socket_prepare(
                sd_event *event,
                int64_t...`
  - `notify_recv` (function, line 31) `static inline int notify_recv(int fd, char **ret_text, struct ucred *ret_ucred, PidRef *ret_pidref)`
  - `notify_recv_strv` (function, line 42) `static inline int notify_recv_strv(int fd, char ***ret_list, struct ucred *ret_ucred, PidRef *ret...`

## src/shared/nsflags.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `namespace_flags_from_string` (function, line 9) `int namespace_flags_from_string(const char *name, unsigned long *ret)`
  - `namespace_flags_to_string` (function, line 42) `int namespace_flags_to_string(unsigned long flags, char **ret)`
  - `namespace_flags_to_strv` (function, line 61) `int namespace_flags_to_strv(unsigned long flags, char ***ret)`
  - `namespace_single_flag_to_string` (function, line 81) `const char* namespace_single_flag_to_string(unsigned long flag)`

## src/shared/nsflags.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NAMESPACE_FLAGS_ALL` (macro, line 12)
  - `NAMESPACE_FLAGS_INITIAL` (macro, line 21)

## src/shared/nsresource.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `InterfaceParams` (struct, line 295)
  - `make_pid_name` (function, line 26) `static int make_pid_name(char **ret)`
  - `nsresource_connect` (function, line 59) `int nsresource_connect(sd_varlink **ret)`
  - `nsresource_allocate_userns_full` (function, line 77) `int nsresource_allocate_userns_full(sd_varlink *vl, const char *name, uint64_t size, uint64_t del...`
  - `nsresource_register_userns` (function, line 134) `int nsresource_register_userns(sd_varlink *vl, const char *name, int userns_fd)`
  - `nsresource_add_mount` (function, line 190) `int nsresource_add_mount(sd_varlink *vl, int userns_fd, int mount_fd)`
  - `nsresource_add_cgroup` (function, line 242) `int nsresource_add_cgroup(sd_varlink *vl, int userns_fd, int cgroup_fd)`
  - `interface_params_done` (function, line 300) `static void interface_params_done(InterfaceParams *p)`
  - `nsresource_add_netif_veth` (function, line 307) `int nsresource_add_netif_veth(
                sd_varlink *vl,
                int userns_fd,
   ...`
  - `nsresource_add_netif_tap` (function, line 389) `int nsresource_add_netif_tap(
                sd_varlink *vl,
                int userns_fd,
    ...`
  - `NAMESPACE_NAME_MAX` (macro, line 19)

## src/shared/nsresource.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `nsresource_allocate_userns` (function, line 21) `static inline int nsresource_allocate_userns(sd_varlink *vl, const char *name, uint64_t size)`
  - `NSRESOURCE_UIDS_64K` (macro, line 7)
  - `NSRESOURCE_UIDS_1` (macro, line 8)

## src/shared/nss-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `log_setup_nss_internal` (function, line 14) `static void log_setup_nss_internal(void)`
  - `log_setup_nss` (function, line 34) `void log_setup_nss(void)`

## src/shared/nss-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NSS_ENTRYPOINT_BEGIN` (macro, line 17)
  - `DEPRECATED_RES_USE_INET6` (macro, line 34)
  - `NSS_GETHOSTBYNAME_PROTOTYPES` (macro, line 36)
  - `NSS_GETHOSTBYADDR_PROTOTYPES` (macro, line 63)
  - `NSS_GETHOSTBYNAME_FALLBACKS` (macro, line 78)
  - `NSS_GETHOSTBYADDR_FALLBACKS` (macro, line 122)
  - `NSS_GETPW_PROTOTYPES` (macro, line 138)
  - `NSS_GETSP_PROTOTYPES` (macro, line 150)
  - `NSS_GETSG_PROTOTYPES` (macro, line 157)
  - `NSS_GETGR_PROTOTYPES` (macro, line 164)
  - `NSS_PWENT_PROTOTYPES` (macro, line 176)
  - `NSS_SPENT_PROTOTYPES` (macro, line 187)
  - `NSS_GRENT_PROTOTYPES` (macro, line 198)
  - `NSS_SGENT_PROTOTYPES` (macro, line 209)
  - `NSS_INITGROUPS_PROTOTYPE` (macro, line 220)

## src/shared/numa-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `numa_policy_is_valid` (function, line 16) `bool numa_policy_is_valid(const NUMAPolicy *policy)`
  - `numa_policy_to_mempolicy` (function, line 34) `static int numa_policy_to_mempolicy(const NUMAPolicy *policy, unsigned long *ret_maxnode, unsigne...`
  - `apply_numa_policy` (function, line 67) `int apply_numa_policy(const NUMAPolicy *policy)`
  - `numa_to_cpu_set` (function, line 91) `int numa_to_cpu_set(const NUMAPolicy *policy, CPUSet *ret)`
  - `numa_max_node` (function, line 126) `static int numa_max_node(void)`
  - `FOREACH_DIRENT` (function, line 134) `FOREACH_DIRENT(de, d, break)`
  - `numa_mask_add_all` (function, line 156) `int numa_mask_add_all(CPUSet *mask)`

## src/shared/numa-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `NUMAPolicy` (struct, line 13)
  - `mpol_is_valid` (function, line 8) `static inline bool mpol_is_valid(int t)`
  - `numa_policy_get_type` (function, line 20) `static inline int numa_policy_get_type(const NUMAPolicy *p)`
  - `numa_policy_reset` (function, line 24) `static inline void numa_policy_reset(NUMAPolicy *p)`

## src/shared/open-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `open_file_parse` (function, line 11) `int open_file_parse(const char *v, OpenFile **ret)`
  - `open_file_validate` (function, line 69) `int open_file_validate(const OpenFile *of)`
  - `open_file_to_string` (function, line 89) `int open_file_to_string(const OpenFile *of, char **ret)`
  - `open_file_free` (function, line 123) `OpenFile* open_file_free(OpenFile *of)`

## src/shared/open-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OpenFile` (struct, line 17)
  - `open_file_free_many` (function, line 32) `static inline void open_file_free_many(OpenFile **head)`

## src/shared/openssl-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `openssl_pubkey_from_pem` (function, line 56) `int openssl_pubkey_from_pem(const void *pem, size_t pem_size, EVP_PKEY **ret)`
  - `openssl_pubkey_to_pem` (function, line 76) `int openssl_pubkey_to_pem(EVP_PKEY *pkey, char **ret)`
  - `openssl_digest_size` (function, line 96) `int openssl_digest_size(const char *digest_alg, size_t *ret_digest_size)`
  - `openssl_digest_many` (function, line 116) `int openssl_digest_many(
                const char *digest_alg,
                const struct iov...`
  - `openssl_hmac_many` (function, line 171) `int openssl_hmac_many(
                const char *digest_alg,
                const void *key,
 ...`
  - `openssl_cipher_many` (function, line 243) `int openssl_cipher_many(
                const char *alg,
                size_t bits,
          ...`
  - `kdf_ss_derive` (function, line 339) `int kdf_ss_derive(
                const char *digest,
                const void *key,
         ...`
  - `kdf_kb_hmac_derive` (function, line 402) `int kdf_kb_hmac_derive(
                const char *mode,
                const char *digest,
   ...`
  - `rsa_encrypt_bytes` (function, line 478) `int rsa_encrypt_bytes(
                EVP_PKEY *pkey,
                const void *decrypted_key,...`
  - `rsa_oaep_encrypt_bytes` (function, line 517) `int rsa_oaep_encrypt_bytes(
                const EVP_PKEY *pkey,
                const char *dig...`
  - `rsa_pkey_to_suitable_key_size` (function, line 577) `int rsa_pkey_to_suitable_key_size(
                EVP_PKEY *pkey,
                size_t *ret_su...`
  - `rsa_pkey_from_n_e` (function, line 610) `int rsa_pkey_from_n_e(const void *n, size_t n_size, const void *e, size_t e_size, EVP_PKEY **ret)`
  - `rsa_pkey_to_n_e` (function, line 654) `int rsa_pkey_to_n_e(
                const EVP_PKEY *pkey,
                void **ret_n,
        ...`
  - `ecc_pkey_from_curve_x_y` (function, line 692) `int ecc_pkey_from_curve_x_y(
                int curve_id,
                const void *x,
       ...`
  - `ecc_pkey_to_curve_x_y` (function, line 757) `int ecc_pkey_to_curve_x_y(
                const EVP_PKEY *pkey,
                int *ret_curve_i...`
  - `ecc_pkey_new` (function, line 815) `int ecc_pkey_new(int curve_id, EVP_PKEY **ret)`
  - `ecc_ecdh` (function, line 842) `int ecc_ecdh(const EVP_PKEY *private_pkey,
             const EVP_PKEY *peer_pkey,
             v...`
  - `pubkey_fingerprint` (function, line 878) `int pubkey_fingerprint(EVP_PKEY *pk, const EVP_MD *md, void **ret, size_t *ret_size)`
  - `digest_and_sign` (function, line 933) `int digest_and_sign(
                const EVP_MD *md,
                EVP_PKEY *privkey,
       ...`
  - `pkcs7_new` (function, line 983) `int pkcs7_new(X509 *certificate, EVP_PKEY *private_key, const char *hash_algorithm, PKCS7 **ret_p...`
  - `string_hashsum` (function, line 1065) `int string_hashsum(
                const char *s,
                size_t len,
                co...`
  - `ecc_pkey_generate_volume_keys` (function, line 1092) `static int ecc_pkey_generate_volume_keys(
                EVP_PKEY *pkey,
                void **...`
  - `rsa_pkey_generate_volume_keys` (function, line 1140) `static int rsa_pkey_generate_volume_keys(
                EVP_PKEY *pkey,
                void **...`
  - `pkey_generate_volume_keys` (function, line 1177) `int pkey_generate_volume_keys(
                EVP_PKEY *pkey,
                void **ret_decrypt...`
  - `load_key_from_provider` (function, line 1207) `static int load_key_from_provider(
                const char *provider,
                const ch...`
  - `load_key_from_engine` (function, line 1249) `static int load_key_from_engine(const char *engine, const char *private_key_uri, UI_METHOD *ui_me...`
  - `openssl_ask_password_ui_read` (function, line 1278) `static int openssl_ask_password_ui_read(UI *ui, UI_STRING *uis)`
  - `openssl_load_private_key_from_file` (function, line 1314) `static int openssl_load_private_key_from_file(const char *path, EVP_PKEY **ret)`
  - `openssl_ask_password_ui_new` (function, line 1347) `static int openssl_ask_password_ui_new(const AskPasswordRequest *request, OpenSSLAskPasswordUI **...`
  - `load_x509_certificate_from_file` (function, line 1379) `static int load_x509_certificate_from_file(const char *path, X509 **ret)`
  - `load_x509_certificate_from_provider` (function, line 1412) `static int load_x509_certificate_from_provider(const char *provider, const char *certificate_uri,...`
  - `openssl_ask_password_ui_free` (function, line 1449) `OpenSSLAskPasswordUI* openssl_ask_password_ui_free(OpenSSLAskPasswordUI *ui)`
  - `x509_fingerprint` (function, line 1461) `int x509_fingerprint(X509 *cert, uint8_t buffer[static SHA256_DIGEST_SIZE])`
  - `openssl_load_x509_certificate` (function, line 1475) `int openssl_load_x509_certificate(
                CertificateSourceType certificate_source_type,...`
  - `openssl_load_private_key` (function, line 1506) `int openssl_load_private_key(
                KeySourceType private_key_source_type,
            ...`
  - `openssl_extract_public_key` (function, line 1565) `int openssl_extract_public_key(EVP_PKEY *private_key, EVP_PKEY **ret)`
  - `parse_openssl_certificate_source_argument` (function, line 1593) `int parse_openssl_certificate_source_argument(
                const char *argument,
            ...`
  - `parse_openssl_key_source_argument` (function, line 1622) `int parse_openssl_key_source_argument(
                const char *argument,
                char...`
  - `log_openssl_errors` (macro, line 34)
  - `_log_openssl_errors` (macro, line 35)
  - `__log_openssl_errors` (macro, line 44)

## src/shared/openssl-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OpenSSLAskPasswordUI` (struct, line 187)
  - `STACK_OF` (function, line 80) `static inline STACK_OF(X509_ALGOR) *x509_algor_free_many(STACK_OF(X509_ALGOR) *attrs)`
  - `STACK_OF` (function, line 90) `static inline STACK_OF(X509_ATTRIBUTE) *x509_attribute_free_many(STACK_OF(X509_ATTRIBUTE) *attrs)`
  - `sk_X509_free_allp` (function, line 100) `static inline void sk_X509_free_allp(STACK_OF(X509) **sk)`
  - `openssl_digest` (function, line 114) `static inline int openssl_digest(const char *digest_alg, const void *buf, size_t len, void **ret_...`
  - `openssl_hmac` (function, line 120) `static inline int openssl_hmac(const char *digest_alg, const void *key, size_t key_size, const vo...`
  - `openssl_cipher` (function, line 126) `static inline int openssl_cipher(const char *alg, size_t bits, const char *mode, const void *key,...`
  - `string_hashsum_sha224` (function, line 162) `static inline int string_hashsum_sha224(const char *s, size_t len, char **ret)`
  - `string_hashsum_sha256` (function, line 165) `static inline int string_hashsum_sha256(const char *s, size_t len, char **ret)`
  - `X509_FINGERPRINT_SIZE` (macro, line 29)

## src/shared/options.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `option_takes_arg` (function, line 9) `static bool option_takes_arg(const Option *opt)`
  - `option_arg_optional` (function, line 13) `static bool option_arg_optional(const Option *opt)`
  - `option_arg_required` (function, line 17) `static bool option_arg_required(const Option *opt)`
  - `option_is_metadata` (function, line 21) `static bool option_is_metadata(const Option *opt)`
  - `kill_arg` (function, line 27) `static void kill_arg(char* argv[], int argc, int index)`
  - `shift_arg` (function, line 35) `static void shift_arg(char* argv[], int target, int source)`
  - `partial_match_error` (function, line 45) `static int partial_match_error(
                const Option options[],
                const Opt...`
  - `option_parse` (function, line 75) `int option_parse(
                const Option options[],
                const Option options_en...`
  - `option_parser_get_args` (function, line 243) `char** option_parser_get_args(const OptionParser *state, int argc, char *argv[])`
  - `_option_parser_get_help_table` (function, line 251) `int _option_parser_get_help_table(
                const Option options[],
                const ...`

## src/shared/options.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Option` (struct, line 14)
  - `OptionParser` (struct, line 71)
  - `option_parser_get_n_args` (function, line 101) `static inline size_t option_parser_get_n_args(const OptionParser *state, int argc, char *argv[])`
  - `_OPTION` (macro, line 22)
  - `OPTION_GROUP` (macro, line 42)
  - `OPTION_FULL` (macro, line 44)
  - `OPTION` (macro, line 46)
  - `OPTION_LONG` (macro, line 47)
  - `OPTION_LONG_FLAGS` (macro, line 48)
  - `OPTION_SHORT` (macro, line 49)
  - `OPTION_SHORT_FLAGS` (macro, line 50)
  - `OPTION_COMMON_HELP` (macro, line 51)
  - `OPTION_COMMON_VERSION` (macro, line 54)
  - `OPTION_COMMON_NO_PAGER` (macro, line 56)
  - `OPTION_COMMON_NO_LEGEND` (macro, line 58)
  - `OPTION_COMMON_CAT_CONFIG` (macro, line 60)
  - `OPTION_COMMON_TLDR` (macro, line 62)
  - `OPTION_COMMON_JSON` (macro, line 64)
  - `FOREACH_OPTION_FULL` (macro, line 90)
  - `FOREACH_OPTION` (macro, line 96)
  - `option_parser_get_help_table_group` (macro, line 110)
  - `option_parser_get_help_table` (macro, line 112)

## src/shared/osc-context.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `strextend_escaped` (function, line 21) `static int strextend_escaped(char **s, const char *prefix, const char *value)`
  - `osc_append_identity` (function, line 38) `static int osc_append_identity(char **s)`
  - `osc_context_default_id` (function, line 88) `static void osc_context_default_id(sd_id128_t *ret_id)`
  - `osc_context_intro_raw` (function, line 111) `static int osc_context_intro_raw(sd_id128_t id, char **ret_seq)`
  - `osc_context_intro` (function, line 128) `static int osc_context_intro(char **ret_seq, sd_id128_t *ret_context_id)`
  - `osc_context_outro` (function, line 155) `static int osc_context_outro(char *_seq, sd_id128_t id, char **ret_seq, sd_id128_t *ret_context_id)`
  - `osc_context_open_boot` (function, line 171) `int osc_context_open_boot(char **ret_seq)`
  - `osc_context_open_container` (function, line 185) `int osc_context_open_container(const char *name, char **ret_seq, sd_id128_t *ret_context_id)`
  - `osc_context_open_vm` (function, line 206) `int osc_context_open_vm(const char *name, char **ret_seq, sd_id128_t *ret_context_id)`
  - `osc_context_open_chpriv` (function, line 227) `int osc_context_open_chpriv(const char *target_user, char **ret_seq, sd_id128_t *ret_context_id)`
  - `osc_context_open_session` (function, line 256) `int osc_context_open_session(const char *user, const char *session_id, char **ret_seq, sd_id128_t...`
  - `osc_context_open_service` (function, line 283) `int osc_context_open_service(const char *unit, sd_id128_t invocation_id, char **ret_seq)`
  - `osc_context_close` (function, line 312) `int osc_context_close(sd_id128_t id, char **ret_seq)`
  - `osc_context_id_from_invocation_id` (function, line 331) `int osc_context_id_from_invocation_id(sd_id128_t id, sd_id128_t *ret)`

## src/shared/osc-context.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `osc_context_closep` (function, line 15) `static inline void osc_context_closep(sd_id128_t *context_id)`

## src/shared/output-mode.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `output_mode_to_json_format_flags` (function, line 7) `sd_json_format_flags_t output_mode_to_json_format_flags(OutputMode m)`

## src/shared/output-mode.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `OUTPUT_MODE_IS_JSON` (function, line 26) `static inline bool OUTPUT_MODE_IS_JSON(OutputMode m)`

## src/shared/pager.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pager_fallback` (function, line 30) `_noreturn_ static void pager_fallback(void)`
  - `no_quit_on_interrupt` (function, line 42) `static int no_quit_on_interrupt(int exe_name_fd, const char *less_opts)`
  - `running_with_escalated_privileges` (function, line 79) `static bool running_with_escalated_privileges(void)`
  - `pager_open` (function, line 95) `void pager_open(PagerFlags flags)`
  - `pager_close` (function, line 275) `void pager_close(void)`
  - `pager_have` (function, line 298) `bool pager_have(void)`
  - `show_man_page` (function, line 302) `int show_man_page(const char *desc, bool null_stdio)`

## src/shared/pager.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/pam-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PamBusData` (struct, line 120)
  - `dlopen_libpam` (function, line 37) `int dlopen_libpam(void)`
  - `pam_log_setup` (function, line 65) `void pam_log_setup(void)`
  - `errno_to_pam_error` (function, line 73) `int errno_to_pam_error(int error)`
  - `pam_syslog_errno` (function, line 77) `int pam_syslog_errno(pam_handle_t *pamh, int level, int error, const char *format, ...)`
  - `pam_syslog_pam_error` (function, line 90) `int pam_syslog_pam_error(pam_handle_t *pamh, int level, int error, const char *format, ...)`
  - `pam_bus_data_free` (function, line 125) `static PamBusData *pam_bus_data_free(PamBusData *d)`
  - `pam_bus_data_destroy` (function, line 146) `static void pam_bus_data_destroy(pam_handle_t *pamh, void *data, int error_status)`
  - `pam_make_bus_cache_id` (function, line 167) `static char* pam_make_bus_cache_id(const char *module_name)`
  - `pam_bus_data_disconnectp` (function, line 182) `void pam_bus_data_disconnectp(PamBusData **_d)`
  - `pam_acquire_bus_connection` (function, line 201) `int pam_acquire_bus_connection(
                pam_handle_t *pamh,
                const char *m...`
  - `pam_get_bus_data` (function, line 257) `int pam_get_bus_data(pam_handle_t *pamh, const char *module_name, PamBusData **ret)`
  - `pam_cleanup_free` (function, line 279) `void pam_cleanup_free(pam_handle_t *pamh, void *data, int error_status)`
  - `pam_cleanup_close` (function, line 284) `void pam_cleanup_close(pam_handle_t *pamh, void *data, int error_status)`
  - `pam_get_item_many_internal` (function, line 298) `int pam_get_item_many_internal(pam_handle_t *pamh, ...)`
  - `pam_get_data_many_internal` (function, line 322) `int pam_get_data_many_internal(pam_handle_t *pamh, ...)`
  - `pam_prompt_graceful` (function, line 346) `int pam_prompt_graceful(pam_handle_t *pamh, int style, char **ret_response, const char *fmt, ...)`

## src/shared/pam-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `pam_log_oom` (function, line 55) `static inline int pam_log_oom(pam_handle_t *pamh)`
  - `pam_bus_log_create_error` (function, line 60) `static inline int pam_bus_log_create_error(pam_handle_t *pamh, int r)`
  - `pam_bus_log_parse_error` (function, line 65) `static inline int pam_bus_log_parse_error(pam_handle_t *pamh, int r)`
  - `dlopen_libpam` (function, line 96) `static inline int dlopen_libpam(void)`
  - `pam_debug_syslog` (macro, line 41)
  - `pam_debug_syslog_errno` (macro, line 48)
  - `pam_get_item_many` (macro, line 88)
  - `pam_get_data_many` (macro, line 91)

## src/shared/parse-argument.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_boolean_argument` (function, line 17) `int parse_boolean_argument(const char *optname, const char *s, bool *ret)`
  - `parse_tristate_argument_with_auto` (function, line 40) `int parse_tristate_argument_with_auto(const char *optname, const char *s, int *ret)`
  - `parse_json_argument` (function, line 56) `int parse_json_argument(const char *s, sd_json_format_flags_t *ret)`
  - `parse_path_argument` (function, line 77) `int parse_path_argument(const char *path, bool suppress_root, char **arg)`
  - `parse_signal_argument` (function, line 105) `int parse_signal_argument(const char *s, int *ret)`
  - `parse_machine_argument` (function, line 145) `int parse_machine_argument(const char *s, const char **ret_host, BusTransport *ret_transport)`
  - `parse_background_argument` (function, line 165) `int parse_background_argument(const char *s, char **arg)`

## src/shared/parse-argument.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/parse-helpers.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `validate_api_vfs` (function, line 16) `static bool validate_api_vfs(const char *path, PathSimplifyWarnFlags flags)`
  - `path_simplify_and_warn` (function, line 32) `int path_simplify_and_warn(
                char *path,
                PathSimplifyWarnFlags fla...`
  - `parse_af_token` (function, line 88) `static int parse_af_token(
                const char *token,
                int *family,
      ...`
  - `parse_ip_protocol_token` (function, line 108) `static int parse_ip_protocol_token(
                const char *token,
                int *famil...`
  - `parse_ip_ports_token` (function, line 128) `static int parse_ip_ports_token(
                const char *token,
                int *family,
...`
  - `parse_socket_bind_item` (function, line 163) `int parse_socket_bind_item(
                const char *str,
                int *address_family,...`
  - `config_parse_path_or_ignore` (function, line 233) `int config_parse_path_or_ignore(
                const char *unit,
                const char *fi...`

## src/shared/parse-helpers.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/password-quality-util-passwdqc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pwqc_allocate_context` (function, line 28) `static int pwqc_allocate_context(passwdqc_params_t **ret)`
  - `suggest_passwords` (function, line 57) `int suggest_passwords(void)`
  - `check_password_quality` (function, line 89) `int check_password_quality(
                const char *password,
                const char *old...`
  - `dlopen_passwdqc` (function, line 139) `int dlopen_passwdqc(void)`

## src/shared/password-quality-util-passwdqc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/password-quality-util-pwquality.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pwq_maybe_disable_dictionary` (function, line 33) `static void pwq_maybe_disable_dictionary(pwquality_settings_t *pwq)`
  - `pwq_allocate_context` (function, line 66) `static int pwq_allocate_context(pwquality_settings_t **ret)`
  - `suggest_passwords` (function, line 93) `int suggest_passwords(void)`
  - `check_password_quality` (function, line 126) `int check_password_quality(const char *password, const char *old, const char *username, char **re...`
  - `dlopen_pwquality` (function, line 155) `int dlopen_pwquality(void)`

## src/shared/password-quality-util-pwquality.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/password-quality-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `suggest_passwords` (function, line 15) `static inline int suggest_passwords(void)`
  - `check_password_quality` (function, line 19) `static inline int check_password_quality(
                const char *password,
                c...`
  - `N_SUGGESTIONS` (macro, line 3)

## src/shared/pcre2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_pcre2` (function, line 30) `int dlopen_pcre2(void)`
  - `pattern_compile_and_log` (function, line 60) `int pattern_compile_and_log(const char *pattern, PatternCompileCase case_, pcre2_code **ret)`
  - `pattern_matches_and_log` (function, line 119) `int pattern_matches_and_log(pcre2_code *compiled_pattern, const char *message, size_t size, size_...`

## src/shared/pcre2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sym_pcre2_code_free` (function, line 25) `static inline void sym_pcre2_code_free(pcre2_code *p)`
  - `PCRE2_CODE_UNIT_WIDTH` (macro, line 9)

## src/shared/pcrextend-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `device_get_file_system_word` (function, line 23) `static int device_get_file_system_word(
                sd_device *d,
                const char ...`
  - `FOREACH_STRING` (function, line 72) `FOREACH_STRING(field, "TYPE", "UUID", "LABEL", "PART_ENTRY_UUID", "PART_ENTRY_TYPE", "PART_ENTRY_...`
  - `pcrextend_file_system_word` (function, line 99) `int pcrextend_file_system_word(const char *path, char **ret_word, char **ret_normalized_path)`
  - `pcrextend_machine_id_word` (function, line 147) `int pcrextend_machine_id_word(char **ret)`
  - `pcrextend_product_id_word` (function, line 166) `int pcrextend_product_id_word(char **ret)`
  - `pcrextend_verity_word` (function, line 187) `int pcrextend_verity_word(
                const char *name,
                const struct iovec *...`
  - `FOREACH_ARRAY` (function, line 223) `FOREACH_ARRAY(i, signers, n_signers)`
  - `pcrextend_verity_now` (function, line 245) `int pcrextend_verity_now(
                const char *name,
                const struct iovec *r...`

## src/shared/pcrextend-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/pe-binary.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pe_header_is_64bit` (function, line 16) `bool pe_header_is_64bit(const PeHeader *h)`
  - `pe_header_size` (function, line 28) `static size_t pe_header_size(const PeHeader *pe_header)`
  - `pe_header_get_data_directory` (function, line 34) `const IMAGE_DATA_DIRECTORY* pe_header_get_data_directory(
                const PeHeader *h,
    ...`
  - `pe_section_table_find` (function, line 46) `const IMAGE_SECTION_HEADER* pe_section_table_find(
                const IMAGE_SECTION_HEADER *se...`
  - `pe_header_find_section` (function, line 68) `const IMAGE_SECTION_HEADER* pe_header_find_section(
                const PeHeader *pe_header,
  ...`
  - `pe_load_headers` (function, line 78) `int pe_load_headers(
                int fd,
                IMAGE_DOS_HEADER **ret_dos_header,
 ...`
  - `pe_load_sections` (function, line 154) `int pe_load_sections(
                int fd,
                const IMAGE_DOS_HEADER *dos_header,...`
  - `pe_read_section_data` (function, line 189) `int pe_read_section_data(
                int fd,
                const IMAGE_SECTION_HEADER *sec...`
  - `pe_read_section_data_by_name` (function, line 232) `int pe_read_section_data_by_name(
                int fd,
                const PeHeader *pe_head...`
  - `pe_is_uki` (function, line 255) `bool pe_is_uki(const PeHeader *pe_header, const IMAGE_SECTION_HEADER *sections)`
  - `pe_is_addon` (function, line 269) `bool pe_is_addon(const PeHeader *pe_header, const IMAGE_SECTION_HEADER *sections)`
  - `pe_is_native` (function, line 284) `bool pe_is_native(const PeHeader *pe_header)`
  - `pe_is_native_fd` (function, line 294) `int pe_is_native_fd(int fd)`
  - `hash_file` (function, line 313) `static int hash_file(int fd, EVP_MD_CTX *md_ctx, uint64_t offset, uint64_t size)`
  - `section_offset_cmp` (function, line 337) `static int section_offset_cmp(const IMAGE_SECTION_HEADER *a, const IMAGE_SECTION_HEADER *b)`
  - `pe_hash` (function, line 341) `int pe_hash(int fd,
            const EVP_MD *md,
            void **ret_hash,
            size_t...`
  - `FOREACH_ARRAY` (function, line 412) `FOREACH_ARRAY(section, sections, le16toh(pe_header->pe.NumberOfSections))`
  - `pe_checksum` (function, line 454) `int pe_checksum(int fd, uint32_t *ret)`
  - `section_hash_array_done` (function, line 505) `static void section_hash_array_done(SectionHashArray *array)`
  - `uki_hash` (function, line 512) `int uki_hash(int fd,
             const EVP_MD *md,
             void* ret_hashes[static _UNIFIED...`
  - `FOREACH_ARRAY` (function, line 539) `FOREACH_ARRAY(section, sections, le16toh(pe_header->pe.NumberOfSections))`

## src/shared/pe-binary.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `IMAGE_DATA_DIRECTORY_INDEX_CERTIFICATION_TABLE` (macro, line 7)
  - `IMAGE_SUBSYSTEM_EFI_APPLICATION` (macro, line 127)
  - `PE_HEADER_OPTIONAL_FIELD` (macro, line 131)
  - `PE_HEADER_OPTIONAL_FIELD_OFFSET` (macro, line 134)

## src/shared/pkcs11-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pkcs11_acquire_public_key_callback_data` (struct, line 1497)
  - `pkcs11_uri_valid` (function, line 18) `bool pkcs11_uri_valid(const char *uri)`
  - `uri_from_string` (function, line 60) `int uri_from_string(const char *p, P11KitUri **ret)`
  - `uri_from_module_info` (function, line 82) `P11KitUri *uri_from_module_info(const CK_INFO *info)`
  - `uri_from_slot_info` (function, line 98) `P11KitUri *uri_from_slot_info(const CK_SLOT_INFO *slot_info)`
  - `uri_from_token_info` (function, line 114) `P11KitUri *uri_from_token_info(const CK_TOKEN_INFO *token_info)`
  - `pkcs11_get_slot_list_malloc` (function, line 130) `CK_RV pkcs11_get_slot_list_malloc(
                CK_FUNCTION_LIST *m,
                CK_SLOT_I...`
  - `pkcs11_token_label` (function, line 174) `char* pkcs11_token_label(const CK_TOKEN_INFO *token_info)`
  - `pkcs11_token_manufacturer_id` (function, line 187) `char* pkcs11_token_manufacturer_id(const CK_TOKEN_INFO *token_info)`
  - `pkcs11_token_model` (function, line 198) `char* pkcs11_token_model(const CK_TOKEN_INFO *token_info)`
  - `pkcs11_token_login_by_pin` (function, line 209) `int pkcs11_token_login_by_pin(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HA...`
  - `pkcs11_token_login` (function, line 263) `int pkcs11_token_login(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HANDLE se...`
  - `STRV_FOREACH` (function, line 369) `STRV_FOREACH(i, passwords)`
  - `read_public_key_info` (function, line 400) `static int read_public_key_info(
                CK_FUNCTION_LIST *m,
                CK_SESSION_...`
  - `pkcs11_token_read_public_key` (function, line 437) `int pkcs11_token_read_public_key(
                CK_FUNCTION_LIST *m,
                CK_SESSION...`
  - `pkcs11_token_read_x509_certificate` (function, line 655) `int pkcs11_token_read_x509_certificate(
                CK_FUNCTION_LIST *m,
                CK_S...`
  - `pkcs11_token_find_private_key` (function, line 710) `int pkcs11_token_find_private_key(
                CK_FUNCTION_LIST *m,
                CK_SESSIO...`
  - `object_class_to_string` (function, line 840) `static const char* object_class_to_string(CK_OBJECT_CLASS class)`
  - `pkcs11_token_find_related_object` (function, line 857) `int pkcs11_token_find_related_object(
                CK_FUNCTION_LIST *m,
                CK_SES...`
  - `ecc_convert_to_compressed` (function, line 938) `static int ecc_convert_to_compressed(
                CK_FUNCTION_LIST *m,
                CK_SES...`
  - `pkcs11_token_decrypt_data_ecc` (function, line 1037) `static int pkcs11_token_decrypt_data_ecc(
                CK_FUNCTION_LIST *m,
                CK...`
  - `pkcs11_token_decrypt_data_rsa` (function, line 1138) `static int pkcs11_token_decrypt_data_rsa(
                CK_FUNCTION_LIST *m,
                CK...`
  - `pkcs11_token_decrypt_data` (function, line 1185) `int pkcs11_token_decrypt_data(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HA...`
  - `pkcs11_token_acquire_rng` (function, line 1221) `int pkcs11_token_acquire_rng(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HAN...`
  - `token_process` (function, line 1263) `static int token_process(
                CK_FUNCTION_LIST *m,
                CK_SLOT_ID slotid,...`
  - `slot_process` (function, line 1302) `static int slot_process(
                CK_FUNCTION_LIST *m,
                CK_SLOT_ID slotid,
...`
  - `module_process` (function, line 1383) `static int module_process(
                CK_FUNCTION_LIST *m,
                P11KitUri *search...`
  - `pkcs11_find_token` (function, line 1456) `int pkcs11_find_token(
                const char *pkcs11_uri,
                pkcs11_find_token_...`
  - `pkcs11_acquire_public_key_callback_data_release` (function, line 1503) `static void pkcs11_acquire_public_key_callback_data_release(struct pkcs11_acquire_public_key_call...`
  - `pkcs11_acquire_public_key_callback` (function, line 1508) `static int pkcs11_acquire_public_key_callback(
                CK_FUNCTION_LIST *m,
             ...`
  - `pkcs11_acquire_public_key` (function, line 1672) `int pkcs11_acquire_public_key(
                const char *uri,
                const char *askpw...`
  - `list_callback` (function, line 1707) `static int list_callback(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HANDLE ...`
  - `dlopen_p11kit` (function, line 1768) `int dlopen_p11kit(void)`
  - `pkcs11_list_tokens` (function, line 1800) `int pkcs11_list_tokens(void)`
  - `auto_callback` (function, line 1831) `static int auto_callback(
                CK_FUNCTION_LIST *m,
                CK_SESSION_HANDLE ...`
  - `pkcs11_find_token_auto` (function, line 1869) `int pkcs11_find_token_auto(char **ret)`
  - `pkcs11_crypt_device_callback_data_release` (function, line 1888) `void pkcs11_crypt_device_callback_data_release(pkcs11_crypt_device_callback_data *data)`
  - `pkcs11_crypt_device_callback` (function, line 1894) `int pkcs11_crypt_device_callback(
                CK_FUNCTION_LIST *m,
                CK_SESSION...`

## src/shared/pkcs11-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/pkcs7-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `signer_done` (function, line 9) `static void signer_done(Signer *signer)`
  - `signer_free_many` (function, line 16) `void signer_free_many(Signer *signers, size_t n)`
  - `pkcs7_extract_signers` (function, line 25) `int pkcs7_extract_signers(
                const struct iovec *sig,
                Signer **ret_...`
  - `SIGNERS_MAX` (macro, line 7)

## src/shared/pkcs7-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Signer` (struct, line 6)

## src/shared/plymouth-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `plymouth_connect` (function, line 9) `int plymouth_connect(int flags)`
  - `plymouth_send_raw` (function, line 26) `int plymouth_send_raw(const void *raw, size_t size, int flags)`
  - `plymouth_send_msg` (function, line 36) `int plymouth_send_msg(const char *text, bool pause_spinner)`
  - `plymouth_hide_splash` (function, line 59) `int plymouth_hide_splash(void)`

## src/shared/plymouth-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ERRNO_IS_NO_PLYMOUTH` (function, line 11) `static inline bool ERRNO_IS_NO_PLYMOUTH(int r)`

## src/shared/polkit-agent.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `polkit_agent_open` (function, line 19) `int polkit_agent_open(void)`
  - `polkit_agent_close` (function, line 68) `void polkit_agent_close(void)`
  - `polkit_agent_open` (function, line 75) `int polkit_agent_open(void)`
  - `polkit_agent_close` (function, line 79) `void polkit_agent_close(void)`
  - `polkit_agent_open_if_enabled` (function, line 84) `int polkit_agent_open_if_enabled(BusTransport transport, bool ask_password)`

## src/shared/polkit-agent.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/portable-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `portable_profile_dirs` (function, line 12) `int portable_profile_dirs(RuntimeScope scope, char ***ret)`
  - `find_portable_profile` (function, line 68) `int find_portable_profile(RuntimeScope scope, const char *name, const char *unit, char **ret_path)`
  - `STRV_FOREACH` (function, line 82) `STRV_FOREACH(p, dirs)`

## src/shared/portable-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PORTABLE_PROFILE_DIRS` (macro, line 6)

## src/shared/pretty-print.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `draw_cylon` (function, line 23) `void draw_cylon(char buffer[], size_t buflen, unsigned width, unsigned pos)`
  - `urlify_enabled` (function, line 59) `bool urlify_enabled(void)`
  - `url_suitable_for_osc8` (function, line 79) `static bool url_suitable_for_osc8(const char *url)`
  - `terminal_urlify` (function, line 98) `int terminal_urlify(const char *url, const char *text, char **ret)`
  - `file_url_from_path` (function, line 122) `int file_url_from_path(const char *path, char **ret)`
  - `terminal_urlify_path` (function, line 152) `int terminal_urlify_path(const char *path, const char *text, char **ret)`
  - `terminal_urlify_man` (function, line 177) `int terminal_urlify_man(const char *page, const char *section, char **ret)`
  - `cat_file` (function, line 186) `static int cat_file(const ConfFile *c, bool *newline, CatFlags flags)`
  - `cat_files_full` (function, line 305) `int cat_files_full(const ConfFile *file, ConfFile * const *dropins, size_t n_dropins, CatFlags fl...`
  - `cat_file_by_path` (function, line 320) `static int cat_file_by_path(const char *p, bool *newline, CatFlags flags)`
  - `cat_files` (function, line 346) `int cat_files(const char *file, char **dropins, CatFlags flags)`
  - `print_separator` (function, line 359) `void print_separator(void)`
  - `guess_type` (function, line 380) `static int guess_type(const char **name, char ***ret_prefixes, bool *ret_is_collection, const cha...`
  - `conf_files_cat` (function, line 433) `int conf_files_cat(const char *root, const char *name, CatFlags flags)`
  - `STRV_FOREACH` (function, line 446) `STRV_FOREACH(prefix, prefixes)`
  - `STRV_FOREACH` (function, line 468) `STRV_FOREACH(prefix, prefixes)`
  - `terminal_tint_color` (function, line 499) `int terminal_tint_color(double hue, char **ret)`
  - `shall_tint_background` (function, line 528) `bool shall_tint_background(void)`
  - `draw_progress_bar_unbuffered` (function, line 543) `void draw_progress_bar_unbuffered(const char *prefix, double percentage)`
  - `clear_progress_bar_unbuffered` (function, line 609) `void clear_progress_bar_unbuffered(const char *prefix)`
  - `draw_progress_bar` (function, line 628) `void draw_progress_bar(const char *prefix, double percentage)`
  - `draw_progress_barf` (function, line 639) `int draw_progress_barf(double percentage, const char *prefixf, ...)`
  - `clear_progress_bar` (function, line 658) `void clear_progress_bar(const char *prefix)`

## src/shared/pretty-print.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `red_cross_mark_internal` (function, line 39) `static inline const char* red_cross_mark_internal(char buffer[static RED_CROSS_MARK_MAX])`
  - `green_check_mark_internal` (function, line 45) `static inline const char* green_check_mark_internal(char buffer[static GREEN_CHECK_MARK_MAX])`
  - `enable_buffering` (function, line 66) `static inline FILE* enable_buffering(FILE *f, char *buffer, size_t size)`
  - `fflush_and_disable_bufferingp` (function, line 77) `static inline void fflush_and_disable_bufferingp(FILE **p)`
  - `CYLON_BUFFER_EXTRA` (macro, line 11)
  - `RED_CROSS_MARK_MAX` (macro, line 36)
  - `GREEN_CHECK_MARK_MAX` (macro, line 38)
  - `RED_CROSS_MARK` (macro, line 51)
  - `GREEN_CHECK_MARK` (macro, line 53)
  - `COLOR_MARK_BOOL` (macro, line 54)
  - `_WITH_BUFFERED_STREAM` (macro, line 89)
  - `WITH_BUFFERED_STDERR` (macro, line 92)
  - `WITH_BUFFERED_STDOUT` (macro, line 95)

## src/shared/printk-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sysctl_printk_read` (function, line 9) `int sysctl_printk_read(void)`
  - `sysctl_printk_write` (function, line 33) `int sysctl_printk_write(int l)`

## src/shared/printk-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/prompt-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `get_completions` (function, line 18) `static int get_completions(
                const char *key,
                char ***ret_list,
  ...`
  - `prompt_loop` (function, line 44) `int prompt_loop(
                const char *text,
                Glyph emoji,
                c...`
  - `chrome_show` (function, line 203) `int chrome_show(
                const char *top,
                const char *bottom)`
  - `chrome_hide` (function, line 300) `void chrome_hide(void)`
  - `vl_on_reply` (function, line 335) `static int vl_on_reply(sd_varlink *link, sd_json_variant *parameters, const char *error_id, sd_va...`
  - `mute_console` (function, line 348) `int mute_console(sd_varlink **ret_link)`
  - `ANSI_COLOR_CHROME` (macro, line 200)

## src/shared/prompt-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/ptyfwd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `PTYForward` (struct, line 50)
  - `pty_forward_disconnect` (function, line 116) `static void pty_forward_disconnect(PTYForward *f)`
  - `pty_forward_done` (function, line 182) `static int pty_forward_done(PTYForward *f, int rcode)`
  - `look_for_escape` (function, line 210) `static RequestOperation look_for_escape(PTYForward *f, const char *buffer, size_t n)`
  - `drained` (function, line 254) `static bool drained(PTYForward *f)`
  - `background_color_sequence` (function, line 281) `static char* background_color_sequence(PTYForward *f)`
  - `insert_string` (function, line 288) `static int insert_string(PTYForward *f, size_t offset, const char *s)`
  - `insert_background_color` (function, line 310) `static int insert_background_color(PTYForward *f, size_t offset)`
  - `is_csi_background_reset_sequence` (function, line 331) `static int is_csi_background_reset_sequence(const char *seq)`
  - `insert_background_fix` (function, line 400) `static int insert_background_fix(PTYForward *f, size_t offset)`
  - `shall_set_terminal_title` (function, line 423) `bool shall_set_terminal_title(void)`
  - `insert_window_title_fix` (function, line 438) `static int insert_window_title_fix(PTYForward *f, size_t offset)`
  - `pty_forward_ansi_process` (function, line 461) `static int pty_forward_ansi_process(PTYForward *f, size_t offset)`
  - `do_shovel` (function, line 603) `static int do_shovel(PTYForward *f)`
  - `shovel` (function, line 788) `static int shovel(PTYForward *f)`
  - `shovel_force` (function, line 814) `static int shovel_force(PTYForward *f)`
  - `on_master_event` (function, line 827) `static int on_master_event(sd_event_source *e, int fd, uint32_t revents, void *userdata)`
  - `on_stdin_event` (function, line 844) `static int on_stdin_event(sd_event_source *e, int fd, uint32_t revents, void *userdata)`
  - `on_stdout_event` (function, line 858) `static int on_stdout_event(sd_event_source *e, int fd, uint32_t revents, void *userdata)`
  - `on_sigwinch_event` (function, line 872) `static int on_sigwinch_event(sd_event_source *e, const struct signalfd_siginfo *si, void *userdata)`
  - `on_exit_event` (function, line 886) `static int on_exit_event(sd_event_source *e, void *userdata)`
  - `on_defer_event` (function, line 903) `static int on_defer_event(sd_event_source *s, void *userdata)`
  - `pty_forward_add_defer` (function, line 908) `static int pty_forward_add_defer(PTYForward *f)`
  - `pty_forward_new` (function, line 920) `int pty_forward_new(
                sd_event *event,
                int master,
               ...`
  - `pty_forward_free` (function, line 1091) `PTYForward* pty_forward_free(PTYForward *f)`
  - `pty_forward_honor_vhangup` (function, line 1103) `int pty_forward_honor_vhangup(PTYForward *f)`
  - `pty_forward_vhangup_honored` (function, line 1118) `bool pty_forward_vhangup_honored(const PTYForward *f)`
  - `pty_forward_set_hangup_handler` (function, line 1130) `void pty_forward_set_hangup_handler(PTYForward *f, PTYForwardHangupHandler cb, void *userdata)`
  - `pty_forward_set_hotkey_handler` (function, line 1137) `void pty_forward_set_hotkey_handler(PTYForward *f, PTYForwardHotkeyHandler cb, void *userdata)`
  - `pty_forward_drain` (function, line 1144) `int pty_forward_drain(PTYForward *f)`
  - `pty_forward_set_priority` (function, line 1154) `int pty_forward_set_priority(PTYForward *f, int64_t priority)`
  - `pty_forward_set_width_height` (function, line 1180) `int pty_forward_set_width_height(PTYForward *f, unsigned width, unsigned height)`
  - `pty_forward_set_background_color` (function, line 1219) `int pty_forward_set_background_color(PTYForward *f, const char *color)`
  - `pty_forward_set_title` (function, line 1225) `int pty_forward_set_title(PTYForward *f, const char *title)`
  - `pty_forward_set_titlef` (function, line 1246) `int pty_forward_set_titlef(PTYForward *f, const char *format, ...)`
  - `pty_forward_set_title_prefix` (function, line 1266) `int pty_forward_set_title_prefix(PTYForward *f, const char *title_prefix)`
  - `pty_forward_set_window_title` (function, line 1272) `int pty_forward_set_window_title(
                PTYForward *f,
                Glyph circle,   ...`
  - `ANSI_SEQUENCE_LENGTH_MAX` (macro, line 39)
  - `ANSI_SEQUENCE_WINDOW_TITLE_MAX` (macro, line 41)
  - `ESCAPE_USEC` (macro, line 114)

## src/shared/ptyfwd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `N_PTY_FORWARD_SIGNALS` (macro, line 24)

## src/shared/qrcode-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_qrencode` (function, line 30) `int dlopen_qrencode(void)`
  - `FOREACH_STRING` (function, line 40) `FOREACH_STRING(s, "libqrencode.so.4", "libqrencode.so.3")`
  - `print_border` (function, line 57) `static void print_border(FILE *output, unsigned width, unsigned row, unsigned column)`
  - `write_qrcode` (function, line 97) `static void write_qrcode(FILE *output, QRcode *qr, unsigned row, unsigned column)`
  - `print_qrcode_full` (function, line 192) `int print_qrcode_full(
                FILE *out,
                const char *header,
           ...`
  - `ANSI_WHITE_ON_BLACK` (macro, line 18)
  - `UNICODE_FULL_BLOCK` (macro, line 20)
  - `UNICODE_LOWER_HALF_BLOCK` (macro, line 21)
  - `UNICODE_UPPER_HALF_BLOCK` (macro, line 22)

## src/shared/qrcode-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `print_qrcode` (function, line 17) `static inline int print_qrcode(FILE *out, const char *header, const char *string)`

## src/shared/quota-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `quotactl_fd_with_fallback` (function, line 12) `int quotactl_fd_with_fallback(int fd, int cmd, int id, void *addr)`
  - `quota_query_proj_id` (function, line 36) `int quota_query_proj_id(int fd, uint32_t proj_id, struct dqblk *ret_req)`
  - `quota_proj_id_set_recursive` (function, line 53) `int quota_proj_id_set_recursive(int fd, uint32_t proj_id, bool verify_exclusive)`
  - `quota_dqblk_is_populated` (function, line 85) `bool quota_dqblk_is_populated(const struct dqblk *req)`

## src/shared/quota-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/reboot-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `raw_reboot` (function, line 29) `int raw_reboot(int cmd, const void *arg)`
  - `reboot_parameter_is_valid` (function, line 33) `bool reboot_parameter_is_valid(const char *parameter)`
  - `update_reboot_parameter_and_warn` (function, line 39) `int update_reboot_parameter_and_warn(const char *parameter, bool keep)`
  - `WITH_UMASK` (function, line 59) `WITH_UMASK(0022)`
  - `read_reboot_parameter` (function, line 69) `int read_reboot_parameter(char **parameter)`
  - `reboot_with_parameter` (function, line 81) `int reboot_with_parameter(RebootFlags flags)`
  - `reboot` (function, line 89) `* caller to fall back to reboot() on its own, or somehow else deal with this. If REBOOT_LOG is
  ...`
  - `shall_restore_state` (function, line 126) `bool shall_restore_state(void)`
  - `xen_kexec_loaded` (function, line 141) `static int xen_kexec_loaded(void)`
  - `kexec_loaded` (function, line 194) `bool kexec_loaded(void)`
  - `create_shutdown_run_nologin_or_warn` (function, line 212) `int create_shutdown_run_nologin_or_warn(void)`
  - `__XEN_INTERFACE_VERSION__` (macro, line 10)

## src/shared/reboot-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/recovery-key.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `decode_modhex_char` (function, line 10) `int decode_modhex_char(char x)`
  - `normalize_recovery_key` (function, line 20) `int normalize_recovery_key(const char *password, char **ret)`
  - `make_recovery_key` (function, line 73) `int make_recovery_key(char **ret)`

## src/shared/recovery-key.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `RECOVERY_KEY_MODHEX_RAW_LENGTH` (macro, line 7)
  - `RECOVERY_KEY_MODHEX_FORMATTED_LENGTH` (macro, line 10)

## src/shared/reread-partition-table.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trigger_partitions` (function, line 20) `static int trigger_partitions(sd_device *dev, bool blkrrpart_success)`
  - `FOREACH_DEVICE` (function, line 42) `FOREACH_DEVICE(e, d)`
  - `fallback_ioctl` (function, line 51) `static int fallback_ioctl(sd_device *d, int fd, RereadPartitionTableFlags flags)`
  - `process_partition` (function, line 71) `static int process_partition(
                sd_device *d,
                int fd,
             ...`
  - `remove_partitions` (function, line 200) `static int remove_partitions(sd_device *d, int fd, sd_device_enumerator *e, Set *partnos, bool *c...`
  - `FOREACH_DEVICE` (function, line 213) `FOREACH_DEVICE(e, partition)`
  - `reread_partition_table_full` (function, line 243) `static int reread_partition_table_full(sd_device *dev, int fd, RereadPartitionTableFlags flags)`
  - `reread_partition_table` (function, line 383) `int reread_partition_table(sd_device *dev, RereadPartitionTableFlags flags)`
  - `reread_partition_table_fd` (function, line 393) `int reread_partition_table_fd(int fd, RereadPartitionTableFlags flags)`

## src/shared/reread-partition-table.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/resize-fs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resize_fs` (function, line 14) `int resize_fs(int fd, uint64_t sz, uint64_t *ret_size)`
  - `minimal_size_by_fs_magic` (function, line 89) `uint64_t minimal_size_by_fs_magic(statfs_f_type_t magic)`
  - `minimal_size_by_fs_name` (function, line 107) `uint64_t minimal_size_by_fs_name(const char *name)`
  - `fs_can_online_shrink_and_grow` (function, line 123) `bool fs_can_online_shrink_and_grow(statfs_f_type_t magic)`

## src/shared/resize-fs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BTRFS_MINIMAL_SIZE` (macro, line 8)
  - `XFS_MINIMAL_SIZE` (macro, line 10)
  - `EXT4_MINIMAL_SIZE` (macro, line 11)

## src/shared/resolve-hook-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `resolve_record_parameters_done` (function, line 5) `void resolve_record_parameters_done(ResolveRecordParameters *p)`

## src/shared/resolve-hook-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ResolveRecordParameters` (struct, line 8)

## src/shared/resolve-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dns_server_address_valid` (function, line 32) `bool dns_server_address_valid(int family, const union in_addr_union *sa)`

## src/shared/resolve-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `INADDR_DNS_STUB` (macro, line 8)
  - `INADDR_DNS_PROXY_STUB` (macro, line 11)
  - `INADDR_LOCALADDRESS` (macro, line 14)
  - `PRIVATE_UPLINK_RESOLV_CONF` (macro, line 82)
  - `PRIVATE_STUB_RESOLV_CONF` (macro, line 85)
  - `PRIVATE_STATIC_RESOLV_CONF` (macro, line 88)

## src/shared/resolved-def.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SD_RESOLVED_DNS` (macro, line 8)
  - `SD_RESOLVED_LLMNR_IPV4` (macro, line 9)
  - `SD_RESOLVED_LLMNR_IPV6` (macro, line 10)
  - `SD_RESOLVED_MDNS_IPV4` (macro, line 11)
  - `SD_RESOLVED_MDNS_IPV6` (macro, line 12)
  - `SD_RESOLVED_NO_CNAME` (macro, line 15)
  - `SD_RESOLVED_NO_TXT` (macro, line 18)
  - `SD_RESOLVED_NO_ADDRESS` (macro, line 21)
  - `SD_RESOLVED_NO_SEARCH` (macro, line 24)
  - `SD_RESOLVED_AUTHENTICATED` (macro, line 27)
  - `SD_RESOLVED_NO_VALIDATE` (macro, line 30)
  - `SD_RESOLVED_NO_SYNTHESIZE` (macro, line 33)
  - `SD_RESOLVED_NO_CACHE` (macro, line 36)
  - `SD_RESOLVED_NO_ZONE` (macro, line 39)
  - `SD_RESOLVED_NO_TRUST_ANCHOR` (macro, line 42)
  - `SD_RESOLVED_NO_NETWORK` (macro, line 45)
  - `SD_RESOLVED_REQUIRE_PRIMARY` (macro, line 49)
  - `SD_RESOLVED_CLAMP_TTL` (macro, line 52)
  - `SD_RESOLVED_CONFIDENTIAL` (macro, line 55)
  - `SD_RESOLVED_SYNTHETIC` (macro, line 58)
  - `SD_RESOLVED_FROM_CACHE` (macro, line 61)
  - `SD_RESOLVED_FROM_ZONE` (macro, line 64)
  - `SD_RESOLVED_FROM_TRUST_ANCHOR` (macro, line 67)
  - `SD_RESOLVED_FROM_NETWORK` (macro, line 70)
  - `SD_RESOLVED_NO_STALE` (macro, line 73)
  - `SD_RESOLVED_RELAX_SINGLE_LABEL` (macro, line 76)
  - `SD_RESOLVED_QUERY_CONTINUOUS` (macro, line 80)
  - `SD_RESOLVED_FROM_HOOK` (macro, line 84)
  - `SD_RESOLVED_LLMNR` (macro, line 85)
  - `SD_RESOLVED_MDNS` (macro, line 87)
  - `SD_RESOLVED_PROTOCOLS_ALL` (macro, line 88)
  - `SD_RESOLVED_FROM_MASK` (macro, line 89)
  - `SD_RESOLVED_QUERY_TIMEOUT_USEC` (macro, line 91)

## src/shared/rm-rf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TodoEntry` (struct, line 264)
  - `is_physical_fs` (function, line 23) `static bool is_physical_fs(const struct statfs *sfs)`
  - `patch_dirfd_mode` (function, line 26) `static int patch_dirfd_mode(
                int dfd,
                bool refuse_already_set,
  ...`
  - `unlinkat_harder` (function, line 61) `int unlinkat_harder(int dfd, const char *filename, int unlink_flags, RemoveFlags remove_flags)`
  - `fstatat_harder` (function, line 93) `int fstatat_harder(int dfd,
                const char *filename,
                struct stat *re...`
  - `openat_harder` (function, line 125) `static int openat_harder(int dfd, const char *path, int open_flags, RemoveFlags remove_flags, mod...`
  - `rm_rf_inner_child` (function, line 187) `static int rm_rf_inner_child(
                int fd,
                const char *fname,
        ...`
  - `free_todo_entries` (function, line 269) `static void free_todo_entries(TodoEntry **todos)`
  - `rm_rf_children` (function, line 278) `int rm_rf_children(
                int fd,
                RemoveFlags flags,
                co...`
  - `rm_rf_children_impl` (function, line 293) `static int rm_rf_children_impl(
                int fd,
                RemoveFlags flags,
      ...`
  - `FOREACH_DIRENT_ALL` (function, line 366) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `rm_rf_at` (function, line 424) `int rm_rf_at(int dir_fd, const char *path, RemoveFlags flags)`
  - `rm_rf_child` (function, line 504) `int rm_rf_child(int fd, const char *name, RemoveFlags flags)`
  - `rm_rf_safe` (function, line 523) `const char* rm_rf_safe(const char *p)`
  - `rm_rf_physical_and_free` (function, line 533) `char* rm_rf_physical_and_free(char *p)`
  - `rm_rf_subvolume_and_free` (function, line 543) `char* rm_rf_subvolume_and_free(char *p)`

## src/shared/rm-rf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `rm_rf` (function, line 29) `static inline int rm_rf(const char *path, RemoveFlags flags)`

## src/shared/seccomp-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dlopen_libseccomp` (function, line 52) `int dlopen_libseccomp(void)`
  - `seccomp_arch_to_string` (function, line 160) `const char* seccomp_arch_to_string(uint32_t c)`
  - `seccomp_arch_from_string` (function, line 218) `int seccomp_arch_from_string(const char *n, uint32_t *ret)`
  - `seccomp_init_for_arch` (function, line 276) `int seccomp_init_for_arch(scmp_filter_ctx *ret, uint32_t arch, uint32_t default_action)`
  - `is_basic_seccomp_available` (function, line 330) `static bool is_basic_seccomp_available(void)`
  - `is_seccomp_filter_available` (function, line 334) `static bool is_seccomp_filter_available(void)`
  - `is_seccomp_available` (function, line 339) `bool is_seccomp_available(void)`
  - `syscall_filter_set_find` (function, line 1043) `const SyscallFilterSet *syscall_filter_set_find(const char *name)`
  - `seccomp_add_syscall_filter_item` (function, line 1062) `int seccomp_add_syscall_filter_item(
                scmp_filter_ctx *seccomp,
                co...`
  - `add_syscall_filter_set` (function, line 1126) `static int add_syscall_filter_set(
                scmp_filter_ctx seccomp,
                const...`
  - `NULSTR_FOREACH` (function, line 1141) `NULSTR_FOREACH(sys, set->value)`
  - `override_default_action` (function, line 1150) `static uint32_t override_default_action(uint32_t default_action)`
  - `seccomp_load_syscall_filter_set` (function, line 1164) `int seccomp_load_syscall_filter_set(uint32_t default_action, const SyscallFilterSet *set, uint32_...`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1179) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_load_syscall_filter_set_raw` (function, line 1229) `int seccomp_load_syscall_filter_set_raw(uint32_t default_action, Hashmap* filter, uint32_t action...`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1245) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `HASHMAP_FOREACH_KEY` (function, line 1255) `HASHMAP_FOREACH_KEY(val, syscall_id, filter)`
  - `seccomp_parse_syscall_filter` (function, line 1320) `int seccomp_parse_syscall_filter(
                const char *name,
                int errno_num...`
  - `NULSTR_FOREACH` (function, line 1350) `NULSTR_FOREACH(i, set->value)`
  - `seccomp_restrict_namespaces` (function, line 1405) `int seccomp_restrict_namespaces(unsigned long retain)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1424) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_protect_sysctl` (function, line 1544) `int seccomp_protect_sysctl(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1552) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_protect_syslog` (function, line 1596) `int seccomp_protect_syslog(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1604) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_restrict_address_families` (function, line 1633) `int seccomp_restrict_address_families(Set *address_families, bool allow_list)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1641) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `SET_FOREACH` (function, line 1698) `SET_FOREACH(afp, address_families)`
  - `SET_FOREACH` (function, line 1783) `SET_FOREACH(af, address_families)`
  - `seccomp_restrict_realtime_full` (function, line 1811) `int seccomp_restrict_realtime_full(int error_code)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1832) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `FOREACH_ELEMENT` (function, line 1849) `FOREACH_ELEMENT(policy, permitted_policies)
                                if (*policy == p)`
  - `add_seccomp_syscall_filter` (function, line 1896) `static int add_seccomp_syscall_filter(scmp_filter_ctx seccomp,
                                  ...`
  - `seccomp_memory_deny_write_execute` (function, line 1923) `int seccomp_memory_deny_write_execute(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 1932) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_restrict_archs` (function, line 2043) `int seccomp_restrict_archs(Set *archs)`
  - `parse_syscall_archs` (function, line 2114) `int parse_syscall_archs(char **l, Set **archs)`
  - `STRV_FOREACH` (function, line 2120) `STRV_FOREACH(s, l)`
  - `seccomp_filter_set_add_by_name` (function, line 2135) `int seccomp_filter_set_add_by_name(Hashmap *filter, bool add, const char *name)`
  - `seccomp_filter_set_add` (function, line 2168) `int seccomp_filter_set_add(Hashmap *filter, bool add, const SyscallFilterSet *set)`
  - `NULSTR_FOREACH` (function, line 2174) `NULSTR_FOREACH(i, set->value)`
  - `seccomp_lock_personality` (function, line 2183) `int seccomp_lock_personality(unsigned long personality)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 2194) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_protect_hostname` (function, line 2224) `int seccomp_protect_hostname(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 2232) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `seccomp_restrict_sxid` (function, line 2272) `static int seccomp_restrict_sxid(scmp_filter_ctx seccomp, mode_t m)`
  - `seccomp_restrict_suid_sgid` (function, line 2440) `int seccomp_restrict_suid_sgid(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 2448) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `parse_syscall_and_errno` (function, line 2479) `int parse_syscall_and_errno(const char *in, char **name, int *error)`
  - `block_open_flag` (function, line 2517) `static int block_open_flag(scmp_filter_ctx seccomp, int flag)`
  - `seccomp_suppress_sync` (function, line 2562) `int seccomp_suppress_sync(void)`
  - `SECCOMP_FOREACH_LOCAL_ARCH` (function, line 2575) `SECCOMP_FOREACH_LOCAL_ARCH(arch)`
  - `NULSTR_FOREACH` (function, line 2582) `NULSTR_FOREACH(c, syscall_filter_sets[SYSCALL_FILTER_SET_SYNC].value)`
  - `seccomp_errno_or_action_is_valid` (function, line 2628) `bool seccomp_errno_or_action_is_valid(int n)`
  - `seccomp_parse_errno_or_action` (function, line 2632) `int seccomp_parse_errno_or_action(const char *p)`
  - `seccomp_errno_or_action_to_string` (function, line 2638) `const char* seccomp_errno_or_action_to_string(int num)`

## src/shared/seccomp-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SyscallFilterSet` (struct, line 35)
  - `seccomp_restrict_realtime` (function, line 118) `static inline int seccomp_restrict_realtime(void)`
  - `is_seccomp_available` (function, line 161) `static inline bool is_seccomp_available(void)`
  - `dlopen_libseccomp` (function, line 165) `static inline int dlopen_libseccomp(void)`
  - `SECCOMP_LOCAL_ARCH_END` (macro, line 127)
  - `SECCOMP_LOCAL_ARCH_BLOCKED` (macro, line 133)
  - `SECCOMP_FOREACH_LOCAL_ARCH` (macro, line 134)

## src/shared/securebits-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `secure_bit_to_string` (function, line 8) `static inline const char* secure_bit_to_string(int i)`
  - `secure_bits_to_string_alloc` (function, line 29) `int secure_bits_to_string_alloc(int i, char **ret)`
  - `secure_bits_to_strv` (function, line 48) `int secure_bits_to_strv(int i, char ***ret)`
  - `FOREACH_ELEMENT` (function, line 62) `FOREACH_ELEMENT(bit, bits)`
  - `secure_bits_from_string` (function, line 74) `int secure_bits_from_string(const char *s)`

## src/shared/securebits-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `secure_bits_is_valid` (function, line 10) `static inline bool secure_bits_is_valid(int i)`
  - `secure_bits_to_string_alloc_with_check` (function, line 14) `static inline int secure_bits_to_string_alloc_with_check(int n, char **s)`

## src/shared/selinux-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_selinux_label_pre` (function, line 47) `static int mac_selinux_label_pre(int dir_fd, const char *path, mode_t mode)`
  - `mac_selinux_label_post` (function, line 51) `static int mac_selinux_label_post(int dir_fd, const char *path, bool created)`
  - `dlopen_libselinux` (function, line 93) `int dlopen_libselinux(void)`
  - `mac_selinux_use` (function, line 141) `bool mac_selinux_use(void)`
  - `mac_selinux_enforcing` (function, line 157) `bool mac_selinux_enforcing(void)`
  - `mac_selinux_retest` (function, line 176) `void mac_selinux_retest(void)`
  - `open_label_db` (function, line 184) `static int open_label_db(void)`
  - `selinux_init` (function, line 221) `static int selinux_init(bool force)`
  - `mac_selinux_init` (function, line 274) `int mac_selinux_init(void)`
  - `mac_selinux_init_lazy` (function, line 278) `int mac_selinux_init_lazy(void)`
  - `mac_selinux_reload` (function, line 289) `static int mac_selinux_reload(int seqno)`
  - `mac_selinux_maybe_reload` (function, line 297) `void mac_selinux_maybe_reload(void)`
  - `mac_selinux_finish` (function, line 327) `void mac_selinux_finish(void)`
  - `selinux_log_glue` (function, line 347) `static int selinux_log_glue(int type, const char *fmt, ...)`
  - `mac_selinux_disable_logging` (function, line 351) `void mac_selinux_disable_logging(void)`
  - `sym_selinux_set_callback` (function, line 357) `sym_selinux_set_callback(SELINUX_CB_LOG, (const union selinux_callback)`
  - `selinux_fix_fd` (function, line 363) `static int selinux_fix_fd(
                int fd,
                const char *label_path,
      ...`
  - `mac_selinux_fix_full` (function, line 413) `int mac_selinux_fix_full(
                int atfd,
                const char *inode_path,
     ...`
  - `mac_selinux_apply` (function, line 465) `int mac_selinux_apply(const char *path, const char *label)`
  - `mac_selinux_apply_fd` (function, line 484) `int mac_selinux_apply_fd(int fd, const char *path, const char *label)`
  - `mac_selinux_get_create_label_from_exe` (function, line 503) `int mac_selinux_get_create_label_from_exe(const char *exe, char **ret_label)`
  - `mac_selinux_get_our_label` (function, line 538) `int mac_selinux_get_our_label(char **ret_label)`
  - `mac_selinux_get_peer_label` (function, line 563) `int mac_selinux_get_peer_label(int socket_fd, char **ret_label)`
  - `mac_selinux_get_child_mls_label` (function, line 589) `int mac_selinux_get_child_mls_label(int socket_fd, const char *exe, const char *exec_label, char ...`
  - `selinux_create_file_prepare_abspath` (function, line 655) `static int selinux_create_file_prepare_abspath(const char *abspath, mode_t mode)`
  - `mac_selinux_create_file_prepare_at` (function, line 686) `int mac_selinux_create_file_prepare_at(
                int dir_fd,
                const char *p...`
  - `mac_selinux_create_file_prepare_label` (function, line 721) `int mac_selinux_create_file_prepare_label(const char *path, const char *label)`
  - `mac_selinux_create_file_clear` (function, line 738) `void mac_selinux_create_file_clear(void)`
  - `mac_selinux_create_socket_prepare` (function, line 750) `int mac_selinux_create_socket_prepare(const char *label)`
  - `mac_selinux_create_socket_clear` (function, line 768) `void mac_selinux_create_socket_clear(void)`
  - `mac_selinux_bind` (function, line 780) `int mac_selinux_bind(int fd, const struct sockaddr *addr, socklen_t addrlen)`

## src/shared/selinux-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `dlopen_libselinux` (function, line 56) `static inline int dlopen_libselinux(void)`
  - `freeconp` (function, line 60) `static inline void freeconp(char **p)`
  - `mac_selinux_create_file_prepare` (function, line 105) `static inline int mac_selinux_create_file_prepare(const char *path, mode_t mode)`
  - `_cleanup_freecon_` (macro, line 65)
  - `log_selinux_enforcing_errno` (macro, line 69)

## src/shared/serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `serialize_item` (function, line 28) `int serialize_item(FILE *f, const char *key, const char *value)`
  - `serialize_item_escaped` (function, line 48) `int serialize_item_escaped(FILE *f, const char *key, const char *value)`
  - `serialize_item_format` (function, line 64) `int serialize_item_format(FILE *f, const char *key, const char *format, ...)`
  - `serialize_fd` (function, line 110) `int serialize_fd(FILE *f, FDSet *fds, const char *key, int fd)`
  - `serialize_fd_many` (function, line 127) `int serialize_fd_many(FILE *f, FDSet *fds, const char *key, const int fd_array[], size_t n_fd_array)`
  - `serialize_usec` (function, line 154) `int serialize_usec(FILE *f, const char *key, usec_t usec)`
  - `serialize_dual_timestamp` (function, line 164) `int serialize_dual_timestamp(FILE *f, const char *key, const dual_timestamp *t)`
  - `serialize_strv` (function, line 175) `int serialize_strv(FILE *f, const char *key, char * const *l)`
  - `STRV_FOREACH` (function, line 183) `STRV_FOREACH(i, l)`
  - `serialize_id128` (function, line 193) `int serialize_id128(FILE *f, const char *key, sd_id128_t id)`
  - `serialize_pidref` (function, line 203) `int serialize_pidref(FILE *f, FDSet *fds, const char *key, PidRef *pidref)`
  - `deserialization` (function, line 216) `* deserialization (this doesn't work with only the pidfd, as we can't retrieve the original pid
 ...`
  - `serialize_ratelimit` (function, line 231) `int serialize_ratelimit(FILE *f, const char *key, const RateLimit *rl)`
  - `serialize_item_hexmem` (function, line 242) `int serialize_item_hexmem(FILE *f, const char *key, const void *p, size_t l)`
  - `serialize_item_base64mem` (function, line 266) `int serialize_item_base64mem(FILE *f, const char *key, const void *p, size_t l)`
  - `serialize_string_set` (function, line 291) `int serialize_string_set(FILE *f, const char *key, const Set *s)`
  - `SET_FOREACH` (function, line 304) `SET_FOREACH(e, s)`
  - `serialize_image_policy` (function, line 312) `int serialize_image_policy(FILE *f, const char *key, const ImagePolicy *p)`
  - `serialize_bool` (function, line 333) `int serialize_bool(FILE *f, const char *key, bool b)`
  - `serialize_bool_elide` (function, line 337) `int serialize_bool_elide(FILE *f, const char *key, bool b)`
  - `deserialize_read_line` (function, line 341) `int deserialize_read_line(FILE *f, char **ret)`
  - `deserialize_fd` (function, line 365) `int deserialize_fd(FDSet *fds, const char *value)`
  - `deserialize_fd_many` (function, line 382) `int deserialize_fd_many(FDSet *fds, const char *value, size_t n, int *ret)`
  - `deserialize_strv` (function, line 424) `int deserialize_strv(const char *value, char ***l)`
  - `deserialize_usec` (function, line 438) `int deserialize_usec(const char *value, usec_t *ret)`
  - `deserialize_dual_timestamp` (function, line 451) `int deserialize_dual_timestamp(const char *value, dual_timestamp *ret)`
  - `deserialize_environment` (function, line 484) `int deserialize_environment(const char *value, char ***list)`
  - `deserialize_pidref` (function, line 505) `int deserialize_pidref(FDSet *fds, const char *value, PidRef *ret)`
  - `deserialize_ratelimit` (function, line 562) `void deserialize_ratelimit(RateLimit *rl, const char *name, const char *value)`
  - `open_serialization_fd` (function, line 578) `int open_serialization_fd(const char *ident)`
  - `open_serialization_file` (function, line 589) `int open_serialization_file(const char *ident, FILE **ret)`
  - `finish_serialization_fd` (function, line 607) `int finish_serialization_fd(int fd)`
  - `finish_serialization_file` (function, line 616) `int finish_serialization_file(FILE *f)`

## src/shared/serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `serialize_item_tristate` (function, line 23) `static inline int serialize_item_tristate(FILE *f, const char *key, int value)`

## src/shared/service-util.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `help` (function, line 18) `static int help(const char *program_path,
                const char *service,
                co...`
  - `service_parse_argv` (function, line 53) `int service_parse_argv(
                const char *service,
                const char *descript...`

## src/shared/service-util.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/shared-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `local_address` (struct, line 11)
  - `in_addr_prefix` (struct, line 12)
  - `in_addr_full` (struct, line 13)

## src/shared/shift-uid.c
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `set_acl` (function, line 51) `static int set_acl(int fd, const char *name, acl_type_t type, acl_t acl)`
  - `shift_acl` (function, line 75) `static int shift_acl(acl_t acl, uid_t shift, acl_t *ret)`
  - `patch_acls` (function, line 155) `static int patch_acls(int fd, const char *name, const struct stat *st, uid_t shift)`
  - `patch_acls` (function, line 219) `static int patch_acls(int fd, const char *name, const struct stat *st, uid_t shift)`
  - `patch_fd` (function, line 225) `static int patch_fd(int fd, const char *name, const struct stat *st, uid_t shift)`
  - `is_fs_fully_userns_compatible` (function, line 276) `static int is_fs_fully_userns_compatible(const struct statfs *sfs)`
  - `recurse_fd` (function, line 297) `static int recurse_fd(int fd, const struct stat *st, uid_t shift, bool is_toplevel)`
  - `FOREACH_DIRENT_ALL` (function, line 330) `FOREACH_DIRENT_ALL(de, d, return -errno)`
  - `path_patch_uid` (function, line 386) `int path_patch_uid(const char *path, uid_t shift, uid_t range)`
  - `UID_BUSY_BASE` (macro, line 22)
  - `UID_BUSY_MASK` (macro, line 23)

## src/shared/shift-uid.h
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/sleep-config.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sleep_config_free` (function, line 39) `SleepConfig* sleep_config_free(SleepConfig *sc)`
  - `config_parse_sleep_mode` (function, line 53) `static int config_parse_sleep_mode(
                const char *unit,
                const char ...`
  - `sleep_config_validate_state_and_mode` (function, line 86) `static void sleep_config_validate_state_and_mode(SleepConfig *sc)`
  - `parse_sleep_config` (function, line 107) `int parse_sleep_config(SleepConfig **ret)`
  - `sleep_needs_mem_sleep` (function, line 183) `bool sleep_needs_mem_sleep(const SleepConfig *sc, SleepOperation operation)`
  - `sleep_state_supported` (function, line 195) `int sleep_state_supported(char * const *states)`
  - `sleep_mode_supported` (function, line 225) `int sleep_mode_supported(const char *path, char * const *modes)`
  - `s2h_supported` (function, line 283) `static int s2h_supported(const SleepConfig *sleep_config, SleepSupport *ret_support)`
  - `FOREACH_ELEMENT` (function, line 302) `FOREACH_ELEMENT(i, operations)`
  - `sleep_supported_internal` (function, line 320) `static int sleep_supported_internal(
                const SleepConfig *sleep_config,
           ...`
  - `sleep_supported_full` (function, line 405) `int sleep_supported_full(SleepOperation operation, SleepSupport *ret_support)`
  - `DEFAULT_SUSPEND_ESTIMATION_USEC` (macro, line 16)

## src/shared/sleep-config.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `SleepConfig` (struct, line 26)
  - `SLEEP_OPERATION_IS_HIBERNATION` (function, line 21) `static inline bool SLEEP_OPERATION_IS_HIBERNATION(SleepOperation operation)`
  - `sleep_supported` (function, line 58) `static inline int sleep_supported(SleepOperation operation)`

## src/shared/smack-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_smack_use` (function, line 27) `bool mac_smack_use(void)`
  - `mac_smack_read_at` (function, line 55) `int mac_smack_read_at(int fd, const char *path, SmackAttr attr, char **ret)`
  - `mac_smack_apply_at` (function, line 72) `int mac_smack_apply_at(int fd, const char *path, SmackAttr attr, const char *label)`
  - `mac_smack_apply_pid` (function, line 89) `int mac_smack_apply_pid(pid_t pid, const char *label)`
  - `smack_fix_fd` (function, line 108) `static int smack_fix_fd(
                int fd,
                const char *label_path,
        ...`
  - `mac_smack_fix_full` (function, line 167) `int mac_smack_fix_full(
                int atfd,
                const char *inode_path,
       ...`
  - `mac_smack_fix` (function, line 213) `int mac_smack_fix(const char *path, LabelFixFlags flags)`
  - `renameat_and_apply_smack_floor_label` (function, line 217) `int renameat_and_apply_smack_floor_label(int fdf, const char *from, int fdt, const char *to)`
  - `mac_smack_label_pre` (function, line 232) `static int mac_smack_label_pre(int dir_fd, const char *path, mode_t mode)`
  - `mac_smack_label_post` (function, line 236) `static int mac_smack_label_post(int dir_fd, const char *path, bool created)`
  - `mac_smack_init` (function, line 243) `int mac_smack_init(void)`
  - `SMACK_FLOOR_LABEL` (macro, line 24)
  - `SMACK_STAR_LABEL` (macro, line 26)

## src/shared/smack-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `mac_smack_read` (function, line 33) `static inline int mac_smack_read(const char *path, SmackAttr attr, char **ret)`
  - `mac_smack_read_fd` (function, line 37) `static inline int mac_smack_read_fd(int fd, SmackAttr attr, char **ret)`
  - `mac_smack_apply` (function, line 40) `static inline int mac_smack_apply(const char *path, SmackAttr attr, const char *label)`
  - `mac_smack_apply_fd` (function, line 44) `static inline int mac_smack_apply_fd(int fd, SmackAttr attr, const char *label)`
  - `rename_and_apply_smack_floor_label` (function, line 51) `static inline int rename_and_apply_smack_floor_label(const char *from, const char *to)`

## src/shared/smbios11.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `dmi_field_header` (struct, line 27)
  - `read_smbios11_field` (function, line 9) `int read_smbios11_field(unsigned i, size_t max_size, char **ret_data, size_t *ret_size)`

## src/shared/smbios11.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/snapshot-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `create_ephemeral_snapshot` (function, line 14) `int create_ephemeral_snapshot(
                const char *directory,
                RuntimeScop...`

## src/shared/snapshot-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/socket-forward.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `SocketForward` (struct, line 16)
  - `socket_forward_free` (function, line 32) `SocketForward* socket_forward_free(SocketForward *sf)`
  - `socket_forward_create_pipes` (function, line 50) `static int socket_forward_create_pipes(int buffer[static 2], size_t *ret_size)`
  - `socket_forward_shovel` (function, line 75) `static int socket_forward_shovel(
                int *from, int buffer[2], int *to,
            ...`
  - `socket_forward_traffic_cb` (function, line 127) `static int socket_forward_traffic_cb(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `socket_forward_enable_event_sources` (function, line 170) `static int socket_forward_enable_event_sources(SocketForward *sf)`
  - `socket_forward_new` (function, line 207) `int socket_forward_new(
                sd_event *event,
                int server_fd,
         ...`
  - `SOCKET_FORWARD_BUFFER_SIZE` (macro, line 13)

## src/shared/socket-forward.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/socket-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_address_bind_ipv6_only_or_bool_from_string` (function, line 26) `SocketAddressBindIPv6Only socket_address_bind_ipv6_only_or_bool_from_string(const char *s)`
  - `socket_address_listen` (function, line 38) `int socket_address_listen(
                const SocketAddress *a,
                int flags,
   ...`
  - `WITH_UMASK` (function, line 128) `WITH_UMASK(~socket_mode)`

## src/shared/socket-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/socket-netlink.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `socket_address_parse` (function, line 22) `int socket_address_parse(SocketAddress *a, const char *s)`
  - `socket_address_parse_and_warn` (function, line 96) `int socket_address_parse_and_warn(SocketAddress *a, const char *s)`
  - `socket_address_parse_netlink` (function, line 115) `int socket_address_parse_netlink(SocketAddress *a, const char *s)`
  - `socket_address_is` (function, line 150) `bool socket_address_is(const SocketAddress *a, const char *s, int type)`
  - `socket_address_is_netlink` (function, line 164) `bool socket_address_is_netlink(const SocketAddress *a, const char *s)`
  - `make_socket_fd` (function, line 176) `int make_socket_fd(int log_level, const char* address, int type, int flags)`
  - `in_addr_port_ifindex_name_from_string_auto` (function, line 214) `int in_addr_port_ifindex_name_from_string_auto(
                const char *s,
                in...`
  - `in_addr_full_free` (function, line 350) `struct in_addr_full *in_addr_full_free(struct in_addr_full *a)`
  - `in_addr_full_array_free` (function, line 359) `void in_addr_full_array_free(struct in_addr_full *addrs[], size_t n)`
  - `in_addr_full_new` (function, line 368) `int in_addr_full_new(
                int family,
                const union in_addr_union *a,
 ...`
  - `in_addr_full_new_from_string` (function, line 403) `int in_addr_full_new_from_string(const char *s, struct in_addr_full **ret)`
  - `in_addr_full_to_string` (function, line 418) `const char* in_addr_full_to_string(struct in_addr_full *a)`
  - `netns_get_nsid` (function, line 433) `int netns_get_nsid(int netnsfd, uint32_t *ret)`
  - `af_unix_get_qlen` (function, line 493) `int af_unix_get_qlen(int fd, uint32_t *ret)`

## src/shared/socket-netlink.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `in_addr_full` (struct, line 30)
  - `in_addr_ifindex_name_from_string_auto` (function, line 23) `static inline int in_addr_ifindex_name_from_string_auto(const char *s, int *family, union in_addr...`
  - `in_addr_ifindex_from_string_auto` (function, line 26) `static inline int in_addr_ifindex_from_string_auto(const char *s, int *family, union in_addr_unio...`

## src/shared/specifier.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `specifier_printf` (function, line 32) `int specifier_printf(const char *text, size_t max_length, const Specifier table[], const char *ro...`
  - `specifier_string` (function, line 108) `int specifier_string(char specifier, const void *data, const char *root, const void *userdata, ch...`
  - `specifier_real_path` (function, line 112) `int specifier_real_path(char specifier, const void *data, const char *root, const void *userdata,...`
  - `specifier_real_directory` (function, line 123) `int specifier_real_directory(char specifier, const void *data, const char *root, const void *user...`
  - `specifier_id128` (function, line 137) `int specifier_id128(char specifier, const void *data, const char *root, const void *userdata, cha...`
  - `specifier_uuid` (function, line 149) `int specifier_uuid(char specifier, const void *data, const char *root, const void *userdata, char...`
  - `specifier_uint64` (function, line 161) `int specifier_uint64(char specifier, const void *data, const char *root, const void *userdata, ch...`
  - `specifier_machine_id` (function, line 167) `int specifier_machine_id(char specifier, const void *data, const char *root, const void *userdata...`
  - `specifier_boot_id` (function, line 180) `int specifier_boot_id(char specifier, const void *data, const char *root, const void *userdata, c...`
  - `specifier_hostname` (function, line 193) `int specifier_hostname(char specifier, const void *data, const char *root, const void *userdata, ...`
  - `specifier_short_hostname` (function, line 206) `int specifier_short_hostname(char specifier, const void *data, const char *root, const void *user...`
  - `specifier_pretty_hostname` (function, line 219) `int specifier_pretty_hostname(char specifier, const void *data, const char *root, const void *use...`
  - `specifier_kernel_release` (function, line 234) `int specifier_kernel_release(char specifier, const void *data, const char *root, const void *user...`
  - `specifier_architecture` (function, line 245) `int specifier_architecture(char specifier, const void *data, const char *root, const void *userda...`
  - `parse_os_release_specifier` (function, line 255) `static int parse_os_release_specifier(const char *root, const char *id, char **ret)`
  - `specifier_os_id` (function, line 271) `int specifier_os_id(char specifier, const void *data, const char *root, const void *userdata, cha...`
  - `specifier_os_version_id` (function, line 275) `int specifier_os_version_id(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_os_build_id` (function, line 279) `int specifier_os_build_id(char specifier, const void *data, const char *root, const void *userdat...`
  - `specifier_os_variant_id` (function, line 283) `int specifier_os_variant_id(char specifier, const void *data, const char *root, const void *userd...`
  - `specifier_os_image_id` (function, line 287) `int specifier_os_image_id(char specifier, const void *data, const char *root, const void *userdat...`
  - `specifier_os_image_version` (function, line 291) `int specifier_os_image_version(char specifier, const void *data, const char *root, const void *us...`
  - `specifier_group_name` (function, line 295) `int specifier_group_name(char specifier, const void *data, const char *root, const void *userdata...`
  - `specifier_group_id` (function, line 312) `int specifier_group_id(char specifier, const void *data, const char *root, const void *userdata, ...`
  - `specifier_user_name` (function, line 329) `int specifier_user_name(char specifier, const void *data, const char *root, const void *userdata,...`
  - `specifier_user_id` (function, line 356) `int specifier_user_id(char specifier, const void *data, const char *root, const void *userdata, c...`
  - `specifier_user_home` (function, line 373) `int specifier_user_home(char specifier, const void *data, const char *root, const void *userdata,...`
  - `specifier_user_shell` (function, line 382) `int specifier_user_shell(char specifier, const void *data, const char *root, const void *userdata...`
  - `specifier_tmp_dir` (function, line 391) `int specifier_tmp_dir(char specifier, const void *data, const char *root, const void *userdata, c...`
  - `specifier_var_tmp_dir` (function, line 408) `int specifier_var_tmp_dir(char specifier, const void *data, const char *root, const void *userdat...`
  - `specifier_escape` (function, line 425) `char* specifier_escape(const char *string)`
  - `specifier_escape_strv` (function, line 429) `int specifier_escape_strv(char **l, char ***ret)`
  - `POSSIBLE_SPECIFIERS` (macro, line 31)

## src/shared/specifier.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Specifier` (struct, line 8)
  - `COMMON_SYSTEM_SPECIFIERS` (macro, line 75)
  - `COMMON_CREDS_SPECIFIERS` (macro, line 90)
  - `COMMON_TMP_SPECIFIERS` (macro, line 96)

## src/shared/switch-root.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `FOREACH_ELEMENT` (function, line 119) `FOREACH_ELEMENT(transfer, transfer_table)`

## src/shared/switch-root.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/swtpm-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `manufacture_swtpm` (function, line 20) `int manufacture_swtpm(const char *state_dir, const char *secret)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 100) `JSON_VARIANT_ARRAY_FOREACH(i, v)`

## src/shared/swtpm-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/tar-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `XAttr` (struct, line 44)
  - `OpenInode` (struct, line 49)
  - `make_archive_data` (struct, line 1124)
  - `xattr_done` (function, line 64) `static void xattr_done(XAttr *xa)`
  - `xattr_done_many` (function, line 71) `static void xattr_done_many(XAttr *xa, size_t n)`
  - `open_inode_done` (function, line 80) `static void open_inode_done(OpenInode *of)`
  - `open_inode_done_many` (function, line 98) `static void open_inode_done_many(OpenInode *array, size_t n)`
  - `open_inode_apply_acl` (function, line 107) `static int open_inode_apply_acl(OpenInode *of)`
  - `open_inode_finalize` (function, line 138) `static int open_inode_finalize(OpenInode *of)`
  - `FOREACH_ARRAY` (function, line 189) `FOREACH_ARRAY(i, of->xattr, of->n_xattr)`
  - `open_inode_finalize_many` (function, line 206) `static int open_inode_finalize_many(OpenInode **array, size_t *n)`
  - `archive_unpack_regular` (function, line 221) `static int archive_unpack_regular(
                struct archive *a,
                struct arch...`
  - `overlayfs_fsetfattr` (function, line 279) `static int overlayfs_fsetfattr(
                const char *path,  /* purely decorative, for log ...`
  - `archive_unpack_whiteout` (function, line 307) `static int archive_unpack_whiteout(
                struct archive *a,
                struct arc...`
  - `archive_unpack_opaque` (function, line 348) `static int archive_unpack_opaque(
                struct archive *a,
                struct archi...`
  - `archive_unpack_directory` (function, line 364) `static int archive_unpack_directory(
                struct archive *a,
                struct ar...`
  - `archive_unpack_symlink` (function, line 405) `static int archive_unpack_symlink(
                struct archive *a,
                struct arch...`
  - `archive_unpack_special_inode` (function, line 439) `static int archive_unpack_special_inode(
                struct archive *a,
                struc...`
  - `archive_entry_pathname_safe` (function, line 480) `static int archive_entry_pathname_safe(struct archive_entry *entry, const char **ret)`
  - `archive_entry_read_acl` (function, line 502) `static int archive_entry_read_acl(
                struct archive_entry *entry,
                a...`
  - `FOREACH_ELEMENT` (function, line 572) `FOREACH_ELEMENT(t, tag_map)
                        if (t->libarchive == tag)`
  - `maybe_squash_uid` (function, line 641) `static uid_t maybe_squash_uid(uid_t uid, TarFlags flags)`
  - `maybe_squash_gid` (function, line 650) `static uid_t maybe_squash_gid(uid_t gid, TarFlags flags)`
  - `archive_entry_read_stat` (function, line 659) `static int archive_entry_read_stat(
                struct archive_entry *entry,
                ...`
  - `FOREACH_ARRAY` (function, line 719) `FOREACH_ARRAY(i, *xa, *n_xa)
                        if (streq(i->name, name))`
  - `tar_x` (function, line 758) `int tar_x(int input_fd, int tree_fd, TarFlags flags)`
  - `inode` (function, line 1070) `* fully done with the inode (i.e. after creating further inodes inside of dir inodes
            ...`
  - `make_tmpfs` (function, line 1100) `static int make_tmpfs(void)`
  - `filter_item` (function, line 1132) `static int filter_item(
                int inode_fd,
                const struct statx *sx,
   ...`
  - `hardlink_lookup` (function, line 1162) `static int hardlink_lookup(
                struct make_archive_data *d,
                int inod...`
  - `archive_generate_sparse` (function, line 1256) `static int archive_generate_sparse(struct archive_entry *entry, int fd)`
  - `archive_write_acl` (function, line 1309) `static int archive_write_acl(
                struct archive_entry *entry,
                acl_ty...`
  - `archive_item` (function, line 1399) `static int archive_item(
                RecurseDirEvent event,
                const char *path,...`
  - `NULSTR_FOREACH` (function, line 1527) `NULSTR_FOREACH(xa, xattrs)`
  - `make_archive_data_done` (function, line 1600) `static void make_archive_data_done(struct make_archive_data *d)`
  - `tar_c` (function, line 1609) `int tar_c(int tree_fd, int output_fd, const char *filename, TarFlags flags)`
  - `tar_x` (function, line 1659) `int tar_x(int input_fd, int tree_fd, TarFlags flags)`
  - `tar_c` (function, line 1666) `int tar_c(int tree_fd, int output_fd, const char *filename, TarFlags flags)`
  - `DEPTH_MAX` (macro, line 32)
  - `CHATTR_TAR_FL` (macro, line 36)

## src/shared/tar-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/test-tables.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_test_table` (macro, line 6)
  - `test_table` (macro, line 33)
  - `test_table_sparse` (macro, line 36)

## src/shared/tests.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `setup_fake_runtime_dir` (function, line 37) `char* setup_fake_runtime_dir(void)`
  - `load_testdata_env` (function, line 45) `static void load_testdata_env(void)`
  - `get_testdata_dir` (function, line 69) `int get_testdata_dir(const char *suffix, char **ret)`
  - `get_catalog_dir` (function, line 90) `const char* get_catalog_dir(void)`
  - `slow_tests_enabled` (function, line 106) `bool slow_tests_enabled(void)`
  - `test_setup_logging` (function, line 118) `void test_setup_logging(int level)`
  - `write_tmpfile` (function, line 124) `int write_tmpfile(char *pattern, const char *contents)`
  - `have_namespaces` (function, line 141) `bool have_namespaces(void)`
  - `userns_has_single_user` (function, line 167) `bool userns_has_single_user(void)`
  - `can_memlock` (function, line 185) `bool can_memlock(void)`
  - `allocate_scope` (function, line 203) `static int allocate_scope(void)`
  - `enter_cgroup` (function, line 283) `static int enter_cgroup(char **ret_cgroup, bool enter_subroot)`
  - `enter_cgroup_subroot` (function, line 323) `int enter_cgroup_subroot(char **ret_cgroup)`
  - `enter_cgroup_root` (function, line 327) `int enter_cgroup_root(char **ret_cgroup)`
  - `define_hex_ptr_internal` (function, line 331) `int define_hex_ptr_internal(const char *hex, void **name, size_t *name_len)`
  - `ci_environment` (function, line 335) `const char* ci_environment(void)`
  - `FOREACH_STRING` (function, line 361) `FOREACH_STRING(var, "CI", "CONTINOUS_INTEGRATION")`
  - `run_test_table` (function, line 376) `int run_test_table(const TestFunc *start, const TestFunc *end)`
  - `test_prepare` (function, line 421) `void test_prepare(int argc, char *argv[], int log_level)`
  - `assert_signal_internal` (function, line 432) `int assert_signal_internal(int *ret_signal)`
  - `log_test_failed_internal` (function, line 471) `void log_test_failed_internal(const char *file, int line, const char *func, const char *format, ...)`

## src/shared/tests.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TestFunc` (struct, line 92)
  - `log_set_assert_return_is_criticalp` (function, line 14) `static inline void log_set_assert_return_is_criticalp(bool *p)`
  - `manager_errno_skip_test` (function, line 35) `static inline bool manager_errno_skip_test(int r)`
  - `main` (function, line 133) `int main(int argc, char *argv[])`
  - `_SAVE_ASSERT_RETURN_IS_CRITICAL` (macro, line 18)
  - `SAVE_ASSERT_RETURN_IS_CRITICAL` (macro, line 22)
  - `ASSERT_RETURN_IS_CRITICAL` (macro, line 25)
  - `ASSERT_RETURN_EXPECTED` (macro, line 32)
  - `ASSERT_RETURN_EXPECTED_SE` (macro, line 34)
  - `log_tests_skipped` (macro, line 54)
  - `log_tests_skipped_errno` (macro, line 62)
  - `CAN_MEMLOCK_SIZE` (macro, line 78)
  - `DEFINE_HEX_PTR` (macro, line 84)
  - `REGISTER_TEST` (macro, line 103)
  - `TEST` (macro, line 114)
  - `TEST_RET` (macro, line 119)
  - `TEST_LOG_FUNC` (macro, line 124)
  - `DEFINE_TEST_MAIN_FULL` (macro, line 131)
  - `DEFINE_TEST_MAIN_WITH_INTRO` (macro, line 151)
  - `DEFINE_TEST_MAIN` (macro, line 154)
  - `log_test_failed` (macro, line 158)
  - `DECIMAL_STR_FMT` (macro, line 161)
  - `ASSERT_OK` (macro, line 176)
  - `ASSERT_OK` (macro, line 183)
  - `ASSERT_OK_OR` (macro, line 194)
  - `ASSERT_OK_OR` (macro, line 201)
  - `ASSERT_OK_POSITIVE` (macro, line 213)
  - `ASSERT_OK_POSITIVE` (macro, line 220)
  - `ASSERT_OK_ZERO` (macro, line 233)
  - `ASSERT_OK_ZERO` (macro, line 240)
  - `ASSERT_OK_EQ` (macro, line 254)
  - `ASSERT_OK_EQ` (macro, line 262)
  - `ASSERT_OK_NE` (macro, line 277)
  - `ASSERT_OK_NE` (macro, line 285)
  - `ASSERT_OK_ERRNO` (macro, line 301)
  - `ASSERT_OK_ERRNO` (macro, line 308)
  - `ASSERT_OK_ZERO_ERRNO` (macro, line 319)
  - `ASSERT_OK_ZERO_ERRNO` (macro, line 326)
  - `ASSERT_OK_EQ_ERRNO` (macro, line 340)
  - `ASSERT_OK_EQ_ERRNO` (macro, line 348)
  - `ASSERT_FAIL` (macro, line 363)
  - `ASSERT_FAIL` (macro, line 370)
  - `ASSERT_ERROR` (macro, line 380)
  - `ASSERT_ERROR` (macro, line 388)
  - `ASSERT_ERROR_ERRNO` (macro, line 403)
  - `ASSERT_ERROR_ERRNO` (macro, line 411)
  - `ASSERT_TRUE` (macro, line 426)
  - `ASSERT_TRUE` (macro, line 428)
  - `ASSERT_FALSE` (macro, line 436)
  - `ASSERT_FALSE` (macro, line 438)
  - `ASSERT_NULL` (macro, line 446)
  - `ASSERT_NULL` (macro, line 448)
  - `ASSERT_NOT_NULL` (macro, line 457)
  - `ASSERT_NOT_NULL` (macro, line 459)
  - `ASSERT_STREQ` (macro, line 469)
  - `ASSERT_STREQ` (macro, line 471)
  - `ASSERT_NOT_STREQ` (macro, line 481)
  - `ASSERT_NOT_STREQ` (macro, line 483)
  - `ASSERT_STRNEQ` (macro, line 493)
  - `ASSERT_STRNEQ` (macro, line 495)
  - `ASSERT_PTR_EQ` (macro, line 506)
  - `ASSERT_PTR_EQ` (macro, line 508)
  - `ASSERT_EQ` (macro, line 521)
  - `ASSERT_EQ` (macro, line 523)
  - `ASSERT_GE` (macro, line 539)
  - `ASSERT_GE` (macro, line 541)
  - `ASSERT_LE` (macro, line 557)
  - `ASSERT_LE` (macro, line 559)
  - `ASSERT_NE` (macro, line 575)
  - `ASSERT_NE` (macro, line 577)
  - `ASSERT_GT` (macro, line 593)
  - `ASSERT_GT` (macro, line 595)
  - `ASSERT_LT` (macro, line 611)
  - `ASSERT_LT` (macro, line 613)
  - `ASSERT_SIGNAL` (macro, line 636)
  - `ASSERT_SIGNAL` (macro, line 638)
  - `__ASSERT_SIGNAL` (macro, line 639)
  - `ASSERT_EQ_ID128` (macro, line 659)
  - `ASSERT_EQ_ID128` (macro, line 661)
  - `ASSERT_NE_ID128` (macro, line 673)
  - `ASSERT_NE_ID128` (macro, line 675)
  - `EFI_GUID_Fmt` (macro, line 685)
  - `EFI_GUID_Arg` (macro, line 687)
  - `ASSERT_EQ_EFI_GUID` (macro, line 692)
  - `ASSERT_EQ_EFI_GUID` (macro, line 694)

## src/shared/tmpfile-util-label.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `fopen_temporary_at_label` (function, line 8) `int fopen_temporary_at_label(
                int dir_fd,
                const char *target,
   ...`

## src/shared/tmpfile-util-label.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fopen_temporary_label` (function, line 11) `static inline int fopen_temporary_label(const char *target, const char *path, FILE **f, char **te...`

## src/shared/tomoyo-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `mac_tomoyo_use` (function, line 6) `bool mac_tomoyo_use(void)`

## src/shared/tomoyo-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/tpm2-event-log.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `tpm2_log_event_type_info` (struct, line 6)
  - `tpm2_log_event_type_info_cmp` (function, line 52) `static int tpm2_log_event_type_info_cmp(const tpm2_log_event_type_info *a, const tpm2_log_event_t...`
  - `tpm2_log_event_type_to_string` (function, line 56) `const char* tpm2_log_event_type_to_string(uint32_t type)`

## src/shared/tpm2-event-log.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EV_PREBOOT_CERT` (macro, line 11)
  - `EV_POST_CODE` (macro, line 12)
  - `EV_NO_ACTION` (macro, line 13)
  - `EV_SEPARATOR` (macro, line 14)
  - `EV_ACTION` (macro, line 15)
  - `EV_EVENT_TAG` (macro, line 16)
  - `EV_S_CRTM_CONTENTS` (macro, line 17)
  - `EV_S_CRTM_VERSION` (macro, line 18)
  - `EV_CPU_MICROCODE` (macro, line 19)
  - `EV_PLATFORM_CONFIG_FLAGS` (macro, line 20)
  - `EV_TABLE_OF_DEVICES` (macro, line 21)
  - `EV_COMPACT_HASH` (macro, line 22)
  - `EV_IPL` (macro, line 23)
  - `EV_IPL_PARTITION_DATA` (macro, line 24)
  - `EV_NONHOST_CODE` (macro, line 25)
  - `EV_NONHOST_CONFIG` (macro, line 26)
  - `EV_NONHOST_INFO` (macro, line 27)
  - `EV_OMIT_BOOT_DEVICE_EVENTS` (macro, line 28)
  - `EV_EFI_EVENT_BASE` (macro, line 29)
  - `EV_EFI_VARIABLE_DRIVER_CONFIG` (macro, line 30)
  - `EV_EFI_VARIABLE_BOOT` (macro, line 31)
  - `EV_EFI_BOOT_SERVICES_APPLICATION` (macro, line 32)
  - `EV_EFI_BOOT_SERVICES_DRIVER` (macro, line 33)
  - `EV_EFI_RUNTIME_SERVICES_DRIVER` (macro, line 34)
  - `EV_EFI_GPT_EVENT` (macro, line 35)
  - `EV_EFI_ACTION` (macro, line 36)
  - `EV_EFI_PLATFORM_FIRMWARE_BLOB` (macro, line 37)
  - `EV_EFI_HANDOFF_TABLES` (macro, line 38)
  - `EV_EFI_PLATFORM_FIRMWARE_BLOB2` (macro, line 39)
  - `EV_EFI_HANDOFF_TABLES2` (macro, line 40)
  - `EV_EFI_VARIABLE_BOOT2` (macro, line 41)
  - `EV_EFI_HCRTM_EVENT` (macro, line 42)
  - `EV_EFI_VARIABLE_AUTHORITY` (macro, line 43)
  - `EV_EFI_SPDM_FIRMWARE_BLOB` (macro, line 44)
  - `EV_EFI_SPDM_FIRMWARE_CONFIG` (macro, line 45)
  - `INITRD_EVENT_TAG_ID` (macro, line 50)
  - `LOAD_OPTIONS_EVENT_TAG_ID` (macro, line 54)

## src/shared/tpm2-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `NvPCRData` (struct, line 6954)
  - `dlopen_tpm2_esys` (function, line 130) `static int dlopen_tpm2_esys(void)`
  - `dlopen_tpm2_rc` (function, line 196) `static int dlopen_tpm2_rc(void)`
  - `dlopen_tpm2_mu` (function, line 208) `static int dlopen_tpm2_mu(void)`
  - `dlopen_tpm2_tcti_device` (function, line 238) `static int dlopen_tpm2_tcti_device(void)`
  - `dlopen_tpm2` (function, line 255) `int dlopen_tpm2(void)`
  - `Esys_Freep` (function, line 283) `void Esys_Freep(void *p)`
  - `tpm2b_sensitive_data_erase_and_esys_freep` (function, line 290) `static void tpm2b_sensitive_data_erase_and_esys_freep(TPM2B_SENSITIVE_DATA **p)`
  - `tpm2_get_capability` (function, line 316) `static int tpm2_get_capability(
                Tpm2Context *c,
                TPM2_CAP capabili...`
  - `tpm2_vendor_info_to_modalias` (function, line 360) `int tpm2_vendor_info_to_modalias(const Tpm2VendorInfo *info, char **ret)`
  - `mangle_vendor_chars` (function, line 397) `static char *mangle_vendor_chars(char *c, size_t n)`
  - `tpm2_get_vendor_info` (function, line 416) `int tpm2_get_vendor_info(
                Tpm2Context *c,
                Tpm2VendorInfo *ret)`
  - `tpm2_cache_capabilities` (function, line 507) `static int tpm2_cache_capabilities(Tpm2Context *c)`
  - `tpm2_get_capability_alg` (function, line 645) `static bool tpm2_get_capability_alg(Tpm2Context *c, TPM2_ALG_ID alg, TPMA_ALGORITHM *ret)`
  - `FOREACH_ARRAY` (function, line 647) `FOREACH_ARRAY(alg_prop, c->capability_algorithms, c->n_capability_algorithms)
                if ...`
  - `tpm2_supports_alg` (function, line 661) `bool tpm2_supports_alg(Tpm2Context *c, TPM2_ALG_ID alg)`
  - `tpm2_get_capability_command` (function, line 668) `static bool tpm2_get_capability_command(Tpm2Context *c, TPM2_CC command, TPMA_CC *ret)`
  - `FOREACH_ARRAY` (function, line 670) `FOREACH_ARRAY(cca, c->capability_commands, c->n_capability_commands)
                if (TPMA_CC_...`
  - `tpm2_supports_command` (function, line 684) `bool tpm2_supports_command(Tpm2Context *c, TPM2_CC command)`
  - `tpm2_supports_ecc_curve` (function, line 690) `bool tpm2_supports_ecc_curve(Tpm2Context *c, TPM2_ECC_CURVE ecc_curve)`
  - `tpm2_get_capability_handle` (function, line 766) `static int tpm2_get_capability_handle(Tpm2Context *c, TPM2_HANDLE handle)`
  - `tpm2_test_parms` (function, line 779) `bool tpm2_test_parms(Tpm2Context *c, TPMI_ALG_PUBLIC alg, const TPMU_PUBLIC_PARMS *parms)`
  - `tpm2_supports_tpmt_public` (function, line 800) `static bool tpm2_supports_tpmt_public(Tpm2Context *c, const TPMT_PUBLIC *public)`
  - `tpm2_supports_tpmt_sym_def_object` (function, line 807) `static bool tpm2_supports_tpmt_sym_def_object(Tpm2Context *c, const TPMT_SYM_DEF_OBJECT *parameters)`
  - `tpm2_supports_tpmt_sym_def` (function, line 818) `static bool tpm2_supports_tpmt_sym_def(Tpm2Context *c, const TPMT_SYM_DEF *parameters)`
  - `tpm2_context_free` (function, line 833) `static Tpm2Context *tpm2_context_free(Tpm2Context *c)`
  - `tpm2_context_new` (function, line 861) `int tpm2_context_new(const char *device, Tpm2Context **ret_context)`
  - `tpm2_context_new_or_warn` (function, line 1005) `int tpm2_context_new_or_warn(const char *device, Tpm2Context **ret_context)`
  - `tpm2_handle_cleanup` (function, line 1023) `static void tpm2_handle_cleanup(ESYS_CONTEXT *esys_context, ESYS_TR esys_handle, bool flush)`
  - `tpm2_handle_free` (function, line 1054) `Tpm2Handle *tpm2_handle_free(Tpm2Handle *handle)`
  - `tpm2_handle_new` (function, line 1065) `int tpm2_handle_new(Tpm2Context *context, Tpm2Handle **ret_handle)`
  - `tpm2_read_public` (function, line 1085) `static int tpm2_read_public(
                Tpm2Context *c,
                const Tpm2Handle *se...`
  - `tpm2_index_to_handle` (function, line 1120) `int tpm2_index_to_handle(
                Tpm2Context *c,
                TPM2_HANDLE index,
    ...`
  - `tpm2_index_from_handle` (function, line 1212) `int tpm2_index_from_handle(Tpm2Context *c, const Tpm2Handle *handle, TPM2_HANDLE *ret_index)`
  - `index` (function, line 1239) `*
 * Note that the persistent handle parameter is an handle index (i.e. number), while the transi...`
  - `tpm2_credit_random` (function, line 1310) `static int tpm2_credit_random(Tpm2Context *c)`
  - `tpm2_get_legacy_template` (function, line 1375) `static int tpm2_get_legacy_template(TPMI_ALG_PUBLIC alg, TPMT_PUBLIC *ret_template)`
  - `SRK` (function, line 1438) `*
 * These templates are only needed to create a new persistent SRK (or a new transient key that ...`
  - `tpm2_get_best_srk_template` (function, line 1508) `int tpm2_get_best_srk_template(Tpm2Context *c, TPMT_PUBLIC *ret_template)`
  - `tpm2_get_or_create_srk` (function, line 1562) `int tpm2_get_or_create_srk(
                Tpm2Context *c,
                const Tpm2Handle *ses...`
  - `tpm2_tpms_pcr_selection_to_mask` (function, line 1618) `uint32_t tpm2_tpms_pcr_selection_to_mask(const TPMS_PCR_SELECTION *s)`
  - `tpm2_tpms_pcr_selection_from_mask` (function, line 1629) `void tpm2_tpms_pcr_selection_from_mask(uint32_t mask, TPMI_ALG_HASH hash_alg, TPMS_PCR_SELECTION ...`
  - `tpm2_tpms_pcr_selection_has_mask` (function, line 1647) `bool tpm2_tpms_pcr_selection_has_mask(const TPMS_PCR_SELECTION *s, uint32_t mask)`
  - `tpm2_tpms_pcr_selection_update_mask` (function, line 1652) `static void tpm2_tpms_pcr_selection_update_mask(TPMS_PCR_SELECTION *s, uint32_t mask, bool b)`
  - `tpm2_tpms_pcr_selection_add_mask` (function, line 1660) `void tpm2_tpms_pcr_selection_add_mask(TPMS_PCR_SELECTION *s, uint32_t mask)`
  - `tpm2_tpms_pcr_selection_sub_mask` (function, line 1665) `void tpm2_tpms_pcr_selection_sub_mask(TPMS_PCR_SELECTION *s, uint32_t mask)`
  - `tpm2_tpms_pcr_selection_add` (function, line 1670) `void tpm2_tpms_pcr_selection_add(TPMS_PCR_SELECTION *a, const TPMS_PCR_SELECTION *b)`
  - `tpm2_tpms_pcr_selection_sub` (function, line 1679) `void tpm2_tpms_pcr_selection_sub(TPMS_PCR_SELECTION *a, const TPMS_PCR_SELECTION *b)`
  - `tpm2_tpms_pcr_selection_move` (function, line 1688) `void tpm2_tpms_pcr_selection_move(TPMS_PCR_SELECTION *a, TPMS_PCR_SELECTION *b)`
  - `FOREACH_ARRAY` (function, line 1700) `FOREACH_ARRAY(tpms, (l)->pcrSelections, (l)->count)

#define FOREACH_PCR_IN_TPMS_PCR_SELECTION(pc...`
  - `tpm2_tpms_pcr_selection_weight` (function, line 1720) `size_t tpm2_tpms_pcr_selection_weight(const TPMS_PCR_SELECTION *s)`
  - `tpm2_tpml_pcr_selection_remove_index` (function, line 1730) `static void tpm2_tpml_pcr_selection_remove_index(TPML_PCR_SELECTION *l, uint32_t index)`
  - `tpm2_tpml_pcr_selection_get_tpms_pcr_selection` (function, line 1743) `static TPMS_PCR_SELECTION *tpm2_tpml_pcr_selection_get_tpms_pcr_selection(
                TPML_P...`
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (function, line 1751) `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION(s, l)
                if (s->hash == hash_alg)`
  - `tpm2_tpml_pcr_selection_cleanup` (function, line 1777) `static void tpm2_tpml_pcr_selection_cleanup(TPML_PCR_SELECTION *l)`
  - `tpm2_tpml_pcr_selection_to_mask` (function, line 1785) `uint32_t tpm2_tpml_pcr_selection_to_mask(const TPML_PCR_SELECTION *l, TPMI_ALG_HASH hash_alg)`
  - `tpm2_tpml_pcr_selection_from_mask` (function, line 1801) `void tpm2_tpml_pcr_selection_from_mask(uint32_t mask, TPMI_ALG_HASH hash_alg, TPML_PCR_SELECTION ...`
  - `tpm2_tpml_pcr_selection_add_tpms_pcr_selection` (function, line 1816) `void tpm2_tpml_pcr_selection_add_tpms_pcr_selection(TPML_PCR_SELECTION *l, const TPMS_PCR_SELECTI...`
  - `tpm2_tpml_pcr_selection_sub_tpms_pcr_selection` (function, line 1842) `void tpm2_tpml_pcr_selection_sub_tpms_pcr_selection(TPML_PCR_SELECTION *l, const TPMS_PCR_SELECTI...`
  - `tpm2_tpml_pcr_selection_has_mask` (function, line 1855) `bool tpm2_tpml_pcr_selection_has_mask(const TPML_PCR_SELECTION *l, TPMI_ALG_HASH hash, uint32_t m...`
  - `tpm2_tpml_pcr_selection_add_mask` (function, line 1862) `void tpm2_tpml_pcr_selection_add_mask(TPML_PCR_SELECTION *l, TPMI_ALG_HASH hash, uint32_t mask)`
  - `tpm2_tpml_pcr_selection_add` (function, line 1872) `void tpm2_tpml_pcr_selection_add(TPML_PCR_SELECTION *a, const TPML_PCR_SELECTION *b)`
  - `tpm2_tpml_pcr_selection_sub` (function, line 1881) `void tpm2_tpml_pcr_selection_sub(TPML_PCR_SELECTION *a, const TPML_PCR_SELECTION *b)`
  - `tpm2_tpml_pcr_selection_to_string` (function, line 1888) `char* tpm2_tpml_pcr_selection_to_string(const TPML_PCR_SELECTION *l)`
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (function, line 1893) `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION(s, l)`
  - `tpm2_tpml_pcr_selection_weight` (function, line 1904) `size_t tpm2_tpml_pcr_selection_weight(const TPML_PCR_SELECTION *l)`
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (function, line 1910) `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION(s, l)`
  - `tpm2_pcr_value_valid` (function, line 1918) `bool tpm2_pcr_value_valid(const Tpm2PCRValue *pcr_value)`
  - `valid` (function, line 1950) `*
 * Returns true if all entries are valid (or if no entries are provided), false otherwise.
 */
...`
  - `FOREACH_ARRAY` (function, line 1958) `FOREACH_ARRAY(current, pcr_values, n_pcr_values)`
  - `tpm2_pcr_values_has_any_values` (function, line 1995) `bool tpm2_pcr_values_has_any_values(const Tpm2PCRValue *pcr_values, size_t n_pcr_values)`
  - `tpm2_pcr_values_has_all_values` (function, line 2006) `bool tpm2_pcr_values_has_all_values(const Tpm2PCRValue *pcr_values, size_t n_pcr_values)`
  - `cmp_pcr_values` (function, line 2015) `static int cmp_pcr_values(const Tpm2PCRValue *a, const Tpm2PCRValue *b)`
  - `tpm2_sort_pcr_values` (function, line 2025) `void tpm2_sort_pcr_values(Tpm2PCRValue *pcr_values, size_t n_pcr_values)`
  - `tpm2_pcr_values_to_mask` (function, line 2028) `int tpm2_pcr_values_to_mask(
                const Tpm2PCRValue *pcr_values,
                size...`
  - `tpm2_tpml_pcr_selection_from_pcr_values` (function, line 2049) `int tpm2_tpml_pcr_selection_from_pcr_values(
                const Tpm2PCRValue *pcr_values,
    ...`
  - `FOREACH_ARRAY` (function, line 2065) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)`
  - `tpm2_pcr_values_hash_count` (function, line 2084) `int tpm2_pcr_values_hash_count(const Tpm2PCRValue *pcr_values, size_t n_pcr_values, size_t *ret_c...`
  - `tpm2_pcr_value_from_string` (function, line 2110) `int tpm2_pcr_value_from_string(const char *arg, Tpm2PCRValue *ret_pcr_value)`
  - `tpm2_pcr_value_to_string` (function, line 2165) `char* tpm2_pcr_value_to_string(const Tpm2PCRValue *pcr_value)`
  - `tpm2_log_debug_tpml_pcr_selection` (function, line 2219) `void tpm2_log_debug_tpml_pcr_selection(const TPML_PCR_SELECTION *l, const char *msg)`
  - `tpm2_log_debug_pcr_value` (function, line 2227) `void tpm2_log_debug_pcr_value(const Tpm2PCRValue *pcr_value, const char *msg)`
  - `tpm2_log_debug_buffer` (function, line 2235) `void tpm2_log_debug_buffer(const void *buffer, size_t size, const char *msg)`
  - `tpm2_log_debug_digest` (function, line 2243) `void tpm2_log_debug_digest(const TPM2B_DIGEST *digest, const char *msg)`
  - `tpm2_log_debug_name` (function, line 2248) `void tpm2_log_debug_name(const TPM2B_NAME *name, const char *msg)`
  - `tpm2_get_policy_digest` (function, line 2253) `static int tpm2_get_policy_digest(
                Tpm2Context *c,
                const Tpm2Hand...`
  - `tpm2_create_primary` (function, line 2288) `int tpm2_create_primary(
                Tpm2Context *c,
                const Tpm2Handle *sessio...`
  - `tpm2_load` (function, line 2417) `int tpm2_load(
                Tpm2Context *c,
                const Tpm2Handle *parent,
        ...`
  - `tpm2_load_external` (function, line 2464) `static int tpm2_load_external(
                Tpm2Context *c,
                const Tpm2Handle *...`
  - `tpm2_marshal_private` (function, line 2508) `static int tpm2_marshal_private(const TPM2B_PRIVATE *private, void **ret, size_t *ret_size)`
  - `tpm2_unmarshal_private` (function, line 2531) `static int tpm2_unmarshal_private(const void *data, size_t size, TPM2B_PRIVATE *ret_private)`
  - `tpm2_marshal_public` (function, line 2551) `int tpm2_marshal_public(const TPM2B_PUBLIC *public, void **ret, size_t *ret_size)`
  - `tpm2_unmarshal_public` (function, line 2574) `static int tpm2_unmarshal_public(const void *data, size_t size, TPM2B_PUBLIC *ret_public)`
  - `tpm2_marshal_nv_public` (function, line 2594) `int tpm2_marshal_nv_public(const TPM2B_NV_PUBLIC *nv_public, void **ret, size_t *ret_size)`
  - `tpm2_unmarshal_nv_public` (function, line 2617) `int tpm2_unmarshal_nv_public(const void *data, size_t size, TPM2B_NV_PUBLIC *ret_nv_public)`
  - `tpm2_import` (function, line 2637) `static int tpm2_import(
                Tpm2Context *c,
                const Tpm2Handle *parent,...`
  - `tpm2_pcr_read` (function, line 2685) `int tpm2_pcr_read(
                Tpm2Context *c,
                const TPML_PCR_SELECTION *pcr_...`
  - `FOREACH_PCR_IN_TPML_PCR_SELECTION` (function, line 2729) `FOREACH_PCR_IN_TPML_PCR_SELECTION(index, tpms, current_read)`
  - `tpm2_pcr_read_missing_values` (function, line 2762) `int tpm2_pcr_read_missing_values(Tpm2Context *c, Tpm2PCRValue *pcr_values, size_t n_pcr_values)`
  - `FOREACH_ARRAY` (function, line 2786) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)`
  - `tpm2_pcr_mask_good` (function, line 2819) `static int tpm2_pcr_mask_good(
                Tpm2Context *c,
                TPMI_ALG_HASH bank...`
  - `tpm2_bank_has24` (function, line 2850) `static int tpm2_bank_has24(const TPMS_PCR_SELECTION *selection)`
  - `tpm2_get_best_pcr_bank` (function, line 2880) `int tpm2_get_best_pcr_bank(
                Tpm2Context *c,
                uint32_t pcr_mask,
  ...`
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (function, line 2919) `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION(selection, &c->capability_pcrs)`
  - `tpm2_get_good_pcr_banks` (function, line 2988) `int tpm2_get_good_pcr_banks(
                Tpm2Context *c,
                uint32_t pcr_mask,
 ...`
  - `FOREACH_ARRAY` (function, line 3012) `FOREACH_ARRAY(hash, tpm2_hash_algorithms, TPM2_N_HASH_ALGORITHMS)`
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (function, line 3026) `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION(selection, &c->capability_pcrs)`
  - `tpm2_get_good_pcr_banks_strv` (function, line 3075) `int tpm2_get_good_pcr_banks_strv(
                Tpm2Context *c,
                uint32_t pcr_ma...`
  - `FOREACH_ARRAY` (function, line 3092) `FOREACH_ARRAY(a, algs, n_algs)`
  - `tpm2_digest_many` (function, line 3134) `int tpm2_digest_many(
                TPMI_ALG_HASH alg,
                TPM2B_DIGEST *digest,
  ...`
  - `tpm2_digest_many_digests` (function, line 3181) `int tpm2_digest_many_digests(
                TPMI_ALG_HASH alg,
                TPM2B_DIGEST *di...`
  - `tpm2_trim_auth_value` (function, line 3222) `static void tpm2_trim_auth_value(TPM2B_AUTH *auth)`
  - `tpm2_auth_value_from_pin` (function, line 3235) `int tpm2_auth_value_from_pin(TPMI_ALG_HASH hash, const char *pin, TPM2B_AUTH *ret_auth)`
  - `tpm2_set_auth_binary` (function, line 3253) `int tpm2_set_auth_binary(Tpm2Context *c, const Tpm2Handle *handle, const TPM2B_AUTH *auth)`
  - `tpm2_set_auth` (function, line 3270) `int tpm2_set_auth(Tpm2Context *c, const Tpm2Handle *handle, const char *pin)`
  - `tpm2_is_encryption_session` (function, line 3289) `static bool tpm2_is_encryption_session(Tpm2Context *c, const Tpm2Handle *session)`
  - `tpm2_make_encryption_session` (function, line 3303) `int tpm2_make_encryption_session(
                Tpm2Context *c,
                const Tpm2Handl...`
  - `tpm2_make_policy_session` (function, line 3357) `int tpm2_make_policy_session(
                Tpm2Context *c,
                const Tpm2Handle *p...`
  - `find_signature` (function, line 3409) `static int find_signature(
                sd_json_variant *v,
                const TPML_PCR_SEL...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 3447) `JSON_VARIANT_ARRAY_FOREACH(i, b)`
  - `we` (function, line 3513) `*
 * Since we (currently) hardcode to always using SHA256 for hashing, this returns an error if t...`
  - `tpm2_get_name` (function, line 3576) `int tpm2_get_name(
                Tpm2Context *c,
                const Tpm2Handle *handle,
    ...`
  - `tpm2_calculate_nv_index_name` (function, line 3599) `int tpm2_calculate_nv_index_name(const TPMS_NV_PUBLIC *nvpublic, TPM2B_NAME *ret_name)`
  - `tpm2_calculate_policy_auth_value` (function, line 3655) `int tpm2_calculate_policy_auth_value(TPM2B_DIGEST *digest)`
  - `tpm2_policy_auth_value` (function, line 3687) `int tpm2_policy_auth_value(
                Tpm2Context *c,
                const Tpm2Handle *ses...`
  - `tpm2_calculate_policy_signed` (function, line 3715) `int tpm2_calculate_policy_signed(TPM2B_DIGEST *digest, const TPM2B_NAME *name)`
  - `tpm2_policy_signed_hmac_sha256` (function, line 3759) `int tpm2_policy_signed_hmac_sha256(
                Tpm2Context *c,
                const Tpm2Han...`
  - `tpm2_calculate_policy_authorize_nv` (function, line 3857) `int tpm2_calculate_policy_authorize_nv(
                const TPM2B_NV_PUBLIC *public_info,
     ...`
  - `tpm2_policy_authorize_nv` (function, line 3906) `int tpm2_policy_authorize_nv(
                Tpm2Context *c,
                const Tpm2Handle *s...`
  - `tpm2_policy_or` (function, line 3940) `int tpm2_policy_or(
                Tpm2Context *c,
                const Tpm2Handle *session,
  ...`
  - `tpm2_calculate_policy_or` (function, line 3989) `int tpm2_calculate_policy_or(const TPM2B_DIGEST *branches, size_t n_branches, TPM2B_DIGEST *digest)`
  - `tpm2_calculate_policy_pcr` (function, line 4046) `int tpm2_calculate_policy_pcr(
                const Tpm2PCRValue *pcr_values,
                si...`
  - `tpm2_policy_pcr` (function, line 4104) `int tpm2_policy_pcr(
                Tpm2Context *c,
                const Tpm2Handle *session,
 ...`
  - `tpm2_calculate_policy_authorize` (function, line 4138) `int tpm2_calculate_policy_authorize(
                const TPM2B_PUBLIC *public,
                ...`
  - `tpm2_policy_authorize` (function, line 4195) `static int tpm2_policy_authorize(
                Tpm2Context *c,
                const Tpm2Handl...`
  - `tpm2_calculate_sealing_policy` (function, line 4316) `int tpm2_calculate_sealing_policy(
                const Tpm2PCRValue *pcr_values,
              ...`
  - `tpm2_build_sealing_policy` (function, line 4370) `static int tpm2_build_sealing_policy(
                Tpm2Context *c,
                const Tpm2H...`
  - `tpm2_ecc_curve_from_openssl_curve_id` (function, line 4472) `static int tpm2_ecc_curve_from_openssl_curve_id(int openssl_ecc_curve_id, TPM2_ECC_CURVE *ret)`
  - `FOREACH_ELEMENT` (function, line 4475) `FOREACH_ELEMENT(t, tpm2_openssl_ecc_curve_table)
                if (t->openssl_ecc_curve_id == o...`
  - `tpm2_ecc_curve_to_openssl_curve_id` (function, line 4485) `static int tpm2_ecc_curve_to_openssl_curve_id(TPM2_ECC_CURVE tpm2_ecc_curve_id, int *ret)`
  - `FOREACH_ELEMENT` (function, line 4488) `FOREACH_ELEMENT(t, tpm2_openssl_ecc_curve_table)
                if (t->tpm2_ecc_curve_id == tpm2...`
  - `tpm2_tpm2b_public_to_openssl_pkey` (function, line 4500) `int tpm2_tpm2b_public_to_openssl_pkey(const TPM2B_PUBLIC *public, EVP_PKEY **ret)`
  - `tpm2_tpm2b_public_to_fingerprint` (function, line 4641) `int tpm2_tpm2b_public_to_fingerprint(
                const TPM2B_PUBLIC *public,
               ...`
  - `tpm2_tpm2b_public_from_pem` (function, line 4665) `int tpm2_tpm2b_public_from_pem(const void *pem, size_t pem_size, TPM2B_PUBLIC *ret)`
  - `tpm2_unmarshal_blob` (function, line 4687) `* tpm2_unmarshal_blob(). */
int tpm2_marshal_blob(
                const TPM2B_PUBLIC *public,
  ...`
  - `tpm2_marshal_blob` (function, line 4737) `* tpm2_marshal_blob(). */
int tpm2_unmarshal_blob(
                const void *blob,
            ...`
  - `tpm2_calculate_serialize` (function, line 4783) `int tpm2_calculate_serialize(
                TPM2_HANDLE handle,
                const TPM2B_NAM...`
  - `tpm2_deserialize` (function, line 4861) `int tpm2_deserialize(
                Tpm2Context *c,
                const struct iovec *seriali...`
  - `tpm2_kdfa` (function, line 4898) `static int tpm2_kdfa(
              TPMI_ALG_HASH hash_alg,
              const void *key,
      ...`
  - `tpm2_kdfe` (function, line 4963) `static int tpm2_kdfe(
              TPMI_ALG_HASH hash_alg,
              const void *shared_secr...`
  - `tpm2_calculate_seal_public` (function, line 5024) `static int tpm2_calculate_seal_public(
                const TPM2B_PUBLIC *parent,
              ...`
  - `tpm2_calculate_seal_private` (function, line 5071) `static int tpm2_calculate_seal_private(
                const TPM2B_PUBLIC *parent,
             ...`
  - `tpm2_calculate_seal_rsa_seed` (function, line 5221) `static int tpm2_calculate_seal_rsa_seed(
                const TPM2B_PUBLIC *parent,
            ...`
  - `tpm2_calculate_seal_ecc_seed` (function, line 5282) `static int tpm2_calculate_seal_ecc_seed(
                const TPM2B_PUBLIC *parent,
            ...`
  - `tpm2_calculate_seal_seed` (function, line 5384) `static int tpm2_calculate_seal_seed(
                const TPM2B_PUBLIC *parent,
                ...`
  - `tpm2_calculate_seal` (function, line 5417) `int tpm2_calculate_seal(
                TPM2_HANDLE parent_handle,
                const TPM2B_P...`
  - `tpm2_seal` (function, line 5526) `int tpm2_seal(Tpm2Context *c,
              uint32_t seal_key_handle,
              const TPM2B_D...`
  - `tpm2_unseal` (function, line 5747) `int tpm2_unseal(Tpm2Context *c,
                uint32_t hash_pcr_mask,
                uint16_t ...`
  - `generate_random_nv_index` (function, line 5996) `static TPM2_HANDLE generate_random_nv_index(void)`
  - `tpm2_define_policy_nv_index` (function, line 6001) `int tpm2_define_policy_nv_index(
                Tpm2Context *c,
                const Tpm2Handle...`
  - `tpm2_write_policy_nv_index` (function, line 6088) `int tpm2_write_policy_nv_index(
                Tpm2Context *c,
                const Tpm2Handle ...`
  - `tpm2_undefine_nv_index` (function, line 6142) `int tpm2_undefine_nv_index(
                Tpm2Context *c,
                const Tpm2Handle *ses...`
  - `tpm2_define_nvpcr_nv_index` (function, line 6170) `static int tpm2_define_nvpcr_nv_index(
                Tpm2Context *c,
                const Tpm2...`
  - `tpm2_extend_nvpcr_nv_index` (function, line 6288) `static int tpm2_extend_nvpcr_nv_index(
                Tpm2Context *c,
                TPM2_HANDL...`
  - `tpm2_read_nv_index` (function, line 6331) `int tpm2_read_nv_index(
                Tpm2Context *c,
                const Tpm2Handle *session...`
  - `tpm2_seal_data` (function, line 6391) `int tpm2_seal_data(
                Tpm2Context *c,
                const struct iovec *data,
   ...`
  - `tpm2_unseal_data` (function, line 6454) `int tpm2_unseal_data(
                Tpm2Context *c,
                const struct iovec *public_...`
  - `tpm2_list_devices` (function, line 6513) `int tpm2_list_devices(bool legend, bool quiet)`
  - `tpm2_find_device_auto` (function, line 6590) `int tpm2_find_device_auto(char **ret)`
  - `tpm2_hash_algorithm_index` (function, line 6647) `static size_t tpm2_hash_algorithm_index(uint16_t algorithm)`
  - `json_dispatch_tpm2_algorithm` (function, line 6655) `static int json_dispatch_tpm2_algorithm(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `tpm2_userspace_log_path` (function, line 6681) `const char* tpm2_userspace_log_path(void)`
  - `tpm2_firmware_log_path` (function, line 6685) `const char* tpm2_firmware_log_path(void)`
  - `tpm2_userspace_log_open` (function, line 6691) `static int tpm2_userspace_log_open(void)`
  - `tpm2_userspace_log_dirty` (function, line 6715) `static int tpm2_userspace_log_dirty(int fd)`
  - `tpm2_userspace_log_clean` (function, line 6738) `static int tpm2_userspace_log_clean(int fd)`
  - `tpm2_userspace_log` (function, line 6758) `static int tpm2_userspace_log(
                int fd,
                unsigned pcr_index,
      ...`
  - `tpm2_pcr_extend_bytes` (function, line 6858) `int tpm2_pcr_extend_bytes(
                Tpm2Context *c,
                char **banks,
        ...`
  - `STRV_FOREACH` (function, line 6885) `STRV_FOREACH(bank, banks)`
  - `nvpcr_data_done` (function, line 6959) `static void nvpcr_data_done(NvPCRData *d)`
  - `nvpcr_data_load` (function, line 6965) `static int nvpcr_data_load(const char *name, NvPCRData *ret)`
  - `tpm2_nvpcr_get_index` (function, line 7013) `int tpm2_nvpcr_get_index(const char *name, uint32_t *ret)`
  - `tpm2_nvpcr_extend_bytes` (function, line 7027) `int tpm2_nvpcr_extend_bytes(
                Tpm2Context *c,
                const Tpm2Handle *se...`
  - `tpm2_nvpcr_write_anchor_secret` (function, line 7135) `static int tpm2_nvpcr_write_anchor_secret(
                const char *dir,
                const...`
  - `tpm2_nvpcr_write_anchor_secret_to_var` (function, line 7187) `static int tpm2_nvpcr_write_anchor_secret_to_var(const struct iovec *credential)`
  - `tpm2_nvpcr_write_anchor_secret_to_boot` (function, line 7191) `static int tpm2_nvpcr_write_anchor_secret_to_boot(const struct iovec *credential)`
  - `tpm2_nvpcr_acquire_anchor_secret_from_var` (function, line 7232) `static int tpm2_nvpcr_acquire_anchor_secret_from_var(struct iovec *ret_credential)`
  - `tpm2_nvpcr_acquire_anchor_secret_from_credential` (function, line 7257) `static int tpm2_nvpcr_acquire_anchor_secret_from_credential(struct iovec *ret_credential, struct ...`
  - `FOREACH_ARRAY` (function, line 7290) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `tpm2_nvpcr_acquire_anchor_secret` (function, line 7341) `int tpm2_nvpcr_acquire_anchor_secret(struct iovec *ret, bool sync_secondary)`
  - `tpm2_context_can_nvindex` (function, line 7503) `static int tpm2_context_can_nvindex(Tpm2Context *c)`
  - `tpm2_nvpcr_initialize` (function, line 7539) `int tpm2_nvpcr_initialize(
                Tpm2Context *c,
                const Tpm2Handle *sess...`
  - `tpm2_nvpcr_read` (function, line 7701) `int tpm2_nvpcr_read(
                Tpm2Context *c,
                const Tpm2Handle *session,
 ...`
  - `tpm2_pcr_prediction_result_get_hash` (function, line 7776) `TPM2B_DIGEST *tpm2_pcr_prediction_result_get_hash(Tpm2PCRPredictionResult *result, uint16_t alg)`
  - `tpm2_pcr_prediction_done` (function, line 7791) `void tpm2_pcr_prediction_done(Tpm2PCRPrediction *p)`
  - `tpm2_pcr_prediction_result_hash_func` (function, line 7798) `static void tpm2_pcr_prediction_result_hash_func(const Tpm2PCRPredictionResult *banks, struct sip...`
  - `tpm2_pcr_prediction_result_compare_func` (function, line 7805) `static int tpm2_pcr_prediction_result_compare_func(const Tpm2PCRPredictionResult *a, const Tpm2PC...`
  - `find_prediction_result_by_algorithm` (function, line 7829) `static Tpm2PCRPredictionResult *find_prediction_result_by_algorithm(OrderedSet *set, Tpm2PCRPredi...`
  - `tpm2_pcr_prediction_equal` (function, line 7850) `bool tpm2_pcr_prediction_equal(
                Tpm2PCRPrediction *a,
                Tpm2PCRPred...`
  - `tpm2_pcr_prediction_to_json` (function, line 7882) `int tpm2_pcr_prediction_to_json(
                const Tpm2PCRPrediction *prediction,
           ...`
  - `ORDERED_SET_FOREACH` (function, line 7900) `ORDERED_SET_FOREACH(banks, prediction->results[pcr])`
  - `tpm2_pcr_prediction_from_json` (function, line 7934) `int tpm2_pcr_prediction_from_json(
                Tpm2PCRPrediction *prediction,
               ...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 7951) `JSON_VARIANT_ARRAY_FOREACH(pcr, aj)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 7972) `JSON_VARIANT_ARRAY_FOREACH(v, values)`
  - `tpm2_calculate_policy_super_pcr` (function, line 8005) `int tpm2_calculate_policy_super_pcr(
                Tpm2PCRPrediction *prediction,
             ...`
  - `BIT_FOREACH` (function, line 8022) `BIT_FOREACH(pcr, prediction->pcrs)`
  - `ORDERED_SET_FOREACH` (function, line 8064) `ORDERED_SET_FOREACH(banks, prediction->results[pcr])`
  - `tpm2_policy_super_pcr` (function, line 8110) `int tpm2_policy_super_pcr(
                Tpm2Context *c,
                const Tpm2Handle *sess...`
  - `ORDERED_SET_FOREACH` (function, line 8201) `ORDERED_SET_FOREACH(banks, prediction->results[pcr])`
  - `tpm2_pcrlock_policy_done` (function, line 8241) `void tpm2_pcrlock_policy_done(Tpm2PCRLockPolicy *data)`
  - `tpm2_pcrlock_search_file` (function, line 8253) `int tpm2_pcrlock_search_file(const char *path, FILE **ret_file, char **ret_path)`
  - `tpm2_pcrlock_policy_from_json` (function, line 8270) `int tpm2_pcrlock_policy_from_json(
                sd_json_variant *v,
                Tpm2PCRLoc...`
  - `tpm2_pcrlock_policy_load` (function, line 8307) `int tpm2_pcrlock_policy_load(
                const char *path,
                Tpm2PCRLockPolicy...`
  - `pcrlock_policy_load_credential` (function, line 8337) `static int pcrlock_policy_load_credential(
                const char *name,
                cons...`
  - `tpm2_pcrlock_policy_from_credentials` (function, line 8385) `int tpm2_pcrlock_policy_from_credentials(
                const struct iovec *srk,
              ...`
  - `FOREACH_ARRAY` (function, line 8419) `FOREACH_ARRAY(i, de->entries, de->n_entries)`
  - `tpm2_load_public_key_file` (function, line 8463) `int tpm2_load_public_key_file(const char *path, TPM2B_PUBLIC *ret)`
  - `tpm2_hmac_key_from_pin` (function, line 8501) `int tpm2_hmac_key_from_pin(Tpm2Context *c, const Tpm2Handle *session, const TPM2B_AUTH *pin, Tpm2...`
  - `tpm2_pcr_mask_to_string` (function, line 8571) `char* tpm2_pcr_mask_to_string(uint32_t mask)`
  - `tpm2_make_pcr_json_array` (function, line 8584) `int tpm2_make_pcr_json_array(uint32_t pcr_mask, sd_json_variant **ret)`
  - `tpm2_parse_pcr_json_array` (function, line 8612) `int tpm2_parse_pcr_json_array(sd_json_variant *v, uint32_t *ret)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 8619) `JSON_VARIANT_ARRAY_FOREACH(e, v)`
  - `tpm2_make_shard_array` (function, line 8638) `static int tpm2_make_shard_array(
                const struct iovec data[],
                size...`
  - `FOREACH_ARRAY` (function, line 8662) `FOREACH_ARRAY(d, data, n_data)`
  - `tpm2_make_luks2_json` (function, line 8678) `int tpm2_make_luks2_json(
                int keyslot,
                uint32_t hash_pcr_mask,
  ...`
  - `tpm2_parse_shard_array` (function, line 8755) `static int tpm2_parse_shard_array(
                sd_json_variant *v,
                const char...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 8789) `JSON_VARIANT_ARRAY_FOREACH(i, v)`
  - `tpm2_parse_luks2_json` (function, line 8812) `int tpm2_parse_luks2_json(
                sd_json_variant *v,
                int *ret_keyslot,
...`
  - `tpm2_hash_alg_to_size` (function, line 8997) `int tpm2_hash_alg_to_size(uint16_t alg)`
  - `tpm2_hash_alg_to_string` (function, line 9012) `const char* tpm2_hash_alg_to_string(uint16_t alg)`
  - `tpm2_hash_alg_from_string` (function, line 9028) `int tpm2_hash_alg_from_string(const char *alg)`
  - `tpm2_asym_alg_to_string` (function, line 9040) `const char* tpm2_asym_alg_to_string(uint16_t alg)`
  - `tpm2_asym_alg_from_string` (function, line 9052) `int tpm2_asym_alg_from_string(const char *alg)`
  - `tpm2_sym_alg_to_string` (function, line 9060) `const char* tpm2_sym_alg_to_string(uint16_t alg)`
  - `tpm2_sym_mode_to_string` (function, line 9072) `const char* tpm2_sym_mode_to_string(uint16_t mode)`
  - `tpm2_sym_mode_from_string` (function, line 9092) `int tpm2_sym_mode_from_string(const char *mode)`
  - `tpm2_support_full` (function, line 9108) `Tpm2Support tpm2_support_full(Tpm2Support mask)`
  - `print_field` (function, line 9156) `static void print_field(const char *prefix, const char *s, bool supported)`
  - `verb_has_tpm2_generic` (function, line 9160) `int verb_has_tpm2_generic(bool quiet)`
  - `tpm2_pcr_values_apply_default_hash_alg` (function, line 9194) `static void tpm2_pcr_values_apply_default_hash_alg(Tpm2PCRValue *pcr_values, size_t n_pcr_values)`
  - `FOREACH_ARRAY` (function, line 9196) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)
                if (v->hash != 0)`
  - `tpm2_parse_pcr_argument_append` (function, line 9219) `* tpm2_parse_pcr_argument_append(). */
int tpm2_parse_pcr_argument(const char *arg, Tpm2PCRValue ...`
  - `again` (function, line 9256) `* algorithm check applied again (in case either the previous or current array had no default hash...`
  - `tpm2_parse_pcr_argument_to_mask` (function, line 9291) `int tpm2_parse_pcr_argument_to_mask(const char *arg, uint32_t *mask)`
  - `FOREACH_ARRAY` (function, line 9315) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)`
  - `tpm2_load_pcr_signature` (function, line 9340) `int tpm2_load_pcr_signature(const char *path, sd_json_variant **ret)`
  - `tpm2_load_pcr_public_key` (function, line 9376) `int tpm2_load_pcr_public_key(const char *path, void **ret_pubkey, size_t *ret_pubkey_size)`
  - `tpm2_util_pbkdf2_hmac_sha256` (function, line 9409) `int tpm2_util_pbkdf2_hmac_sha256(const void *pass,
                    size_t passlen,
          ...`
  - `tpm2_nvpcr_name_is_valid` (function, line 9479) `bool tpm2_nvpcr_name_is_valid(const char *name)`
  - `TPMA_CC_TO_TPM2_CC` (macro, line 505)
  - `TPM2_HANDLE_RANGE` (macro, line 761)
  - `TPM2_HANDLE_TYPE` (macro, line 763)
  - `TPM2_CREDIT_RANDOM_FLAG_PATH` (macro, line 1308)
  - `FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (macro, line 1695)
  - `_FOREACH_TPMS_PCR_SELECTION_IN_TPML_PCR_SELECTION` (macro, line 1698)
  - `FOREACH_PCR_IN_TPMS_PCR_SELECTION` (macro, line 1701)
  - `FOREACH_PCR_IN_TPML_PCR_SELECTION` (macro, line 1704)
  - `TPM2_RSA_DEFAULT_EXPONENT` (macro, line 4498)
  - `RETRY_UNSEAL_MAX` (macro, line 5745)
  - `ANCHOR_SECRET_SIZE` (macro, line 7339)
  - `PBKDF2_HMAC_SHA256_ITERATIONS` (macro, line 9398)

## src/shared/tpm2-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Tpm2Context` (struct, line 50)
  - `Tpm2Handle` (struct, line 74)
  - `Tpm2PCRValue` (struct, line 90)
  - `Tpm2VendorInfo` (struct, line 200)
  - `Tpm2PCRPredictionResult` (struct, line 224)
  - `Tpm2PCRPrediction` (struct, line 232)
  - `Tpm2PCRLockPolicy` (struct, line 247)
  - `Tpm2Context` (struct, line 397)
  - `Tpm2Handle` (struct, line 398)
  - `Tpm2PCRValue` (struct, line 399)
  - `systemd_tpm2_plugin_params` (struct, line 467)
  - `TPM2_PCR_INDEX_VALID` (function, line 30) `static inline bool TPM2_PCR_INDEX_VALID(unsigned pcr)`
  - `TPM2_PCR_MASK_VALID` (function, line 34) `static inline bool TPM2_PCR_MASK_VALID(uint32_t pcr_mask)`
  - `tpm2_digest_buffer` (function, line 189) `static inline int tpm2_digest_buffer(TPMI_ALG_HASH alg, TPM2B_DIGEST *digest, const void *data, s...`
  - `tpm2_digest_rehash` (function, line 193) `static inline int tpm2_digest_rehash(TPMI_ALG_HASH alg, TPM2B_DIGEST *digest)`
  - `tpm2_digest_init` (function, line 196) `static inline int tpm2_digest_init(TPMI_ALG_HASH alg, TPM2B_DIGEST *digest)`
  - `tpm2_pcrlock_search_file` (function, line 402) `static inline int tpm2_pcrlock_search_file(const char *path, FILE **ret_file, char **ret_path)`
  - `tpm2_support` (function, line 501) `static inline Tpm2Support tpm2_support(void)`
  - `tpm2_is_fully_supported` (function, line 504) `static inline bool tpm2_is_fully_supported(void)`
  - `TPM2_PCRS_MAX` (macro, line 15)
  - `TPM2_PCRS_MASK` (macro, line 16)
  - `TPM2_SRK_HANDLE` (macro, line 24)
  - `TPM2_MAX_SEALED_DATA` (macro, line 29)
  - `FOREACH_PCR_IN_MASK` (macro, line 37)
  - `TPM2_N_HASH_ALGORITHMS` (macro, line 39)
  - `_tpm2_handle` (macro, line 80)
  - `TPM2_PCR_VALUE_MAKE` (macro, line 95)
  - `tpm2_tpms_pcr_selection_is_empty` (macro, line 174)
  - `tpm2_tpml_pcr_selection_is_empty` (macro, line 186)
  - `ERRNO_IS_NEG_TPM2_UNSEAL_BAD_PCR` (macro, line 315)
  - `TPM2B_AUTH_MAKE` (macro, line 346)
  - `TPM2B_DATA_MAKE` (macro, line 347)
  - `TPM2B_DIGEST_MAKE` (macro, line 348)
  - `TPM2B_ECC_PARAMETER_MAKE` (macro, line 349)
  - `TPM2B_ENCRYPTED_SECRET_MAKE` (macro, line 350)
  - `TPM2B_MAX_BUFFER_MAKE` (macro, line 351)
  - `TPM2B_NAME_MAKE` (macro, line 352)
  - `TPM2B_PRIVATE_MAKE` (macro, line 353)
  - `TPM2B_PRIVATE_KEY_RSA_MAKE` (macro, line 354)
  - `TPM2B_PUBLIC_KEY_RSA_MAKE` (macro, line 355)
  - `TPM2B_SENSITIVE_DATA_MAKE` (macro, line 356)
  - `TPM2B_BUF_SIZE_STRUCT_MAKE` (macro, line 357)
  - `_TPM2B_BUF_SIZE_STRUCT_MAKE` (macro, line 359)
  - `TPM2B_AUTH_CHECK_SIZE` (macro, line 372)
  - `TPM2B_DATA_CHECK_SIZE` (macro, line 373)
  - `TPM2B_DIGEST_CHECK_SIZE` (macro, line 374)
  - `TPM2B_ECC_PARAMETER_CHECK_SIZE` (macro, line 375)
  - `TPM2B_ENCRYPTED_SECRET_CHECK_SIZE` (macro, line 376)
  - `TPM2B_MAX_BUFFER_CHECK_SIZE` (macro, line 377)
  - `TPM2B_NAME_CHECK_SIZE` (macro, line 378)
  - `TPM2B_PRIVATE_CHECK_SIZE` (macro, line 379)
  - `TPM2B_PRIVATE_KEY_RSA_CHECK_SIZE` (macro, line 380)
  - `TPM2B_PUBLIC_KEY_RSA_CHECK_SIZE` (macro, line 381)
  - `TPM2B_SENSITIVE_DATA_CHECK_SIZE` (macro, line 382)
  - `TPM2B_BUF_SIZE_STRUCT_CHECK_SIZE` (macro, line 383)
  - `_TPM2B_BUF_SIZE_STRUCT_CHECK_SIZE` (macro, line 385)
  - `TPM2_PCR_VALUE_MAKE` (macro, line 400)
  - `TPM2_PCR_INDEX_DEFAULT_LEGACY` (macro, line 422)
  - `TPM2_PCR_MASK_DEFAULT_LEGACY` (macro, line 423)
  - `TPM2_ALG_SHA1` (macro, line 428)
  - `TPM2_ALG_SHA256` (macro, line 432)
  - `TPM2_ALG_SHA384` (macro, line 436)
  - `TPM2_ALG_SHA512` (macro, line 440)
  - `TPM2_ALG_ECC` (macro, line 444)
  - `TPM2_ALG_RSA` (macro, line 448)
  - `TPM2_NV_INDEX_UNASSIGNED_FIRST` (macro, line 533)
  - `TPM2_NV_INDEX_UNASSIGNED_LAST` (macro, line 534)

## src/shared/udev-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `DeviceMonitorData` (struct, line 62)
  - `udev_parse_config_full` (function, line 23) `int udev_parse_config_full(const ConfigTableItem config_table[])`
  - `udev_parse_config` (function, line 39) `int udev_parse_config(void)`
  - `device_monitor_data_free` (function, line 67) `static void device_monitor_data_free(struct DeviceMonitorData *d)`
  - `device_monitor_handler` (function, line 73) `static int device_monitor_handler(sd_device_monitor *monitor, sd_device *device, void *userdata)`
  - `device_wait_for_initialization_internal` (function, line 118) `static int device_wait_for_initialization_internal(
                sd_device *_device,
         ...`
  - `device_wait_for_initialization` (function, line 222) `int device_wait_for_initialization(sd_device *device, const char *subsystem, usec_t timeout_usec,...`
  - `device_wait_for_devlink` (function, line 226) `int device_wait_for_devlink(const char *devlink, const char *subsystem, usec_t timeout_usec, sd_d...`
  - `device_is_renaming` (function, line 230) `int device_is_renaming(sd_device *dev)`
  - `device_is_processed` (function, line 242) `int device_is_processed(sd_device *dev)`
  - `device_for_action` (function, line 265) `bool device_for_action(sd_device *dev, sd_device_action_t a)`
  - `log_device_uevent` (function, line 279) `void log_device_uevent(sd_device *device, const char *str)`
  - `udev_replace_whitespace` (function, line 297) `size_t udev_replace_whitespace(const char *str, char *to, size_t len)`
  - `udev_replace_chars` (function, line 339) `size_t udev_replace_chars(char *str, const char *allow)`
  - `udev_queue_is_empty` (function, line 383) `int udev_queue_is_empty(void)`
  - `reset_cached_udev_availability` (function, line 390) `void reset_cached_udev_availability(void)`
  - `udev_available` (function, line 394) `bool udev_available(void)`
  - `device_get_vendor_string` (function, line 406) `int device_get_vendor_string(sd_device *device, const char **ret)`
  - `FOREACH_STRING` (function, line 411) `FOREACH_STRING(field, "ID_VENDOR_FROM_DATABASE", "ID_VENDOR")`
  - `device_get_model_string` (function, line 420) `int device_get_model_string(sd_device *device, const char **ret)`
  - `FOREACH_STRING` (function, line 425) `FOREACH_STRING(field, "ID_MODEL_FROM_DATABASE", "ID_MODEL")`
  - `device_get_property_value_with_fallback` (function, line 434) `int device_get_property_value_with_fallback(
                sd_device *device,
                c...`

## src/shared/udev-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/unit-file.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `unit_symlink_name_compatible` (function, line 23) `int unit_symlink_name_compatible(const char *symlink, const char *target, bool instance_propagation)`
  - `unit_validate_alias_symlink_or_warn` (function, line 58) `int unit_validate_alias_symlink_or_warn(int log_level, const char *filename, const char *target)`
  - `unit_ids_map_get` (function, line 144) `static int unit_ids_map_get(
                Hashmap *unit_ids_map,
                const char *u...`
  - `lookup_paths_mtime_exclude` (function, line 192) `static bool lookup_paths_mtime_exclude(const LookupPaths *lp, const char *path)`
  - `lookup_paths_timestamp_hash_same` (function, line 205) `bool lookup_paths_timestamp_hash_same(const LookupPaths *lp, uint64_t timestamp_hash, uint64_t *r...`
  - `STRV_FOREACH` (function, line 210) `STRV_FOREACH(dir, lp->search_path)`
  - `directory_name_is_valid` (function, line 236) `static int directory_name_is_valid(const char *name)`
  - `FOREACH_STRING` (function, line 241) `FOREACH_STRING(suffix, ".wants", ".requires", ".upholds", ".d")`
  - `unit_file_resolve_symlink` (function, line 261) `int unit_file_resolve_symlink(
                const char *root_dir,
                char **searc...`
  - `unit_file_build_name_map` (function, line 363) `int unit_file_build_name_map(
                const LookupPaths *lp,
                uint64_t *ca...`
  - `filesystem` (function, line 409) `* other location on the filesystem (e.g.  into /nix/store/).
         *
         * Search paths a...`
  - `STRV_FOREACH` (function, line 439) `STRV_FOREACH(dir, lp->search_path)`
  - `FOREACH_DIRENT_ALL` (function, line 449) `FOREACH_DIRENT_ALL(de, d, log_warning_errno(errno, "Failed to read \"%s\", ignoring: %m", *dir))`
  - `HASHMAP_FOREACH_KEY` (function, line 572) `HASHMAP_FOREACH_KEY(dummy, src, ids)`
  - `unit_file_remove_from_name_map` (function, line 627) `int unit_file_remove_from_name_map(
                const LookupPaths *lp,
                uint64...`
  - `add_name` (function, line 662) `static int add_name(
                const char *unit_name,
                Set **names,
        ...`
  - `add_names` (function, line 679) `static int add_names(
                Hashmap *unit_ids_map,
                Hashmap *unit_name_m...`
  - `STRV_FOREACH` (function, line 708) `STRV_FOREACH(alias, aliases)`
  - `unit_file_find_fragment` (function, line 742) `int unit_file_find_fragment(
                Hashmap *unit_ids_map,
                Hashmap *unit...`
  - `runlevel_to_target` (function, line 838) `const char* runlevel_to_target(const char *word)`
  - `FOLLOW_MAX` (macro, line 142)
  - `HASH_KEY` (macro, line 203)

## src/shared/unit-file.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `unit_type_may_alias` (function, line 24) `static inline bool unit_type_may_alias(UnitType type)`
  - `unit_type_may_template` (function, line 34) `static inline bool unit_type_may_template(UnitType type)`

## src/shared/user-record-nss.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `utf8_only` (function, line 23) `static const char* utf8_only(const char *s)`
  - `strv_extend_strv_utf8_only` (function, line 27) `static int strv_extend_strv_utf8_only(char ***dst, char **src, bool filter_duplicates)`
  - `nss_passwd_to_user_record` (function, line 47) `int nss_passwd_to_user_record(
                const struct passwd *pwd,
                const st...`
  - `nss_spwd_for_passwd` (function, line 177) `int nss_spwd_for_passwd(const struct passwd *pwd, struct spwd *ret_spwd, char **ret_buffer)`
  - `nss_user_record_by_name` (function, line 215) `int nss_user_record_by_name(
                const char *name,
                bool with_shadow,
...`
  - `nss_user_record_by_uid` (function, line 251) `int nss_user_record_by_uid(
                uid_t uid,
                bool with_shadow,
        ...`
  - `nss_group_to_group_record` (function, line 285) `int nss_group_to_group_record(
                const struct group *grp,
                const str...`
  - `nss_sgrp_for_group` (function, line 349) `int nss_sgrp_for_group(const struct group *grp, struct sgrp *ret_sgrp, char **ret_buffer)`
  - `nss_group_record_by_name` (function, line 387) `int nss_group_record_by_name(
                const char *name,
                bool with_shadow,...`
  - `nss_group_record_by_gid` (function, line 423) `int nss_group_record_by_gid(
                gid_t gid,
                bool with_shadow,
       ...`
  - `SET_IF` (macro, line 20)

## src/shared/user-record-nss.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/user-record-show.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_state_color` (function, line 24) `const char* user_record_state_color(const char *state)`
  - `show_self_modifiable` (function, line 35) `static void show_self_modifiable(
                const char *heading,
                char **fie...`
  - `show_tmpfs_limit` (function, line 61) `static void show_tmpfs_limit(const char *tmpfs, const TmpfsLimit *limit, uint32_t scale)`
  - `user_record_show` (function, line 81) `void user_record_show(UserRecord *hr, bool show_full_group_info)`
  - `STRV_FOREACH` (function, line 211) `STRV_FOREACH(p, hr->hashed_password)
                        if (!hashed_password_is_locked_or_in...`
  - `group_record_show` (function, line 667) `void group_record_show(GroupRecord *gr, bool show_full_user_info)`
  - `STRV_FOREACH` (function, line 713) `STRV_FOREACH(i, gr->members)`
  - `STRV_FOREACH` (function, line 722) `STRV_FOREACH(i, gr->administrators)`

## src/shared/user-record-show.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/user-record.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `user_record_new` (function, line 32) `UserRecord* user_record_new(void)`
  - `USER_RECORD_LOAD_FLAGS_TO_JSON_DISPATCH_FLAGS` (function, line 107) `sd_json_dispatch_flags_t USER_RECORD_LOAD_FLAGS_TO_JSON_DISPATCH_FLAGS(UserRecordLoadFlags flags)`
  - `pkcs11_encrypted_key_done` (function, line 112) `static void pkcs11_encrypted_key_done(Pkcs11EncryptedKey *k)`
  - `fido2_hmac_credential_done` (function, line 121) `static void fido2_hmac_credential_done(Fido2HmacCredential *c)`
  - `fido2_hmac_salt_done` (function, line 128) `static void fido2_hmac_salt_done(Fido2HmacSalt *s)`
  - `recovery_key_done` (function, line 137) `static void recovery_key_done(RecoveryKey *k)`
  - `user_record_free` (function, line 145) `static UserRecord* user_record_free(UserRecord *h)`
  - `json_dispatch_realm` (function, line 237) `int json_dispatch_realm(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flag...`
  - `json_dispatch_gecos` (function, line 264) `int json_dispatch_gecos(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t flag...`
  - `json_dispatch_nice` (function, line 295) `static int json_dispatch_nice(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_...`
  - `json_dispatch_rlimit_value` (function, line 315) `static int json_dispatch_rlimit_value(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `json_dispatch_rlimits` (function, line 334) `static int json_dispatch_rlimits(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 350) `JSON_VARIANT_OBJECT_FOREACH(key, value, variant)`
  - `json_dispatch_filename_or_path` (function, line 396) `static int json_dispatch_filename_or_path(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `json_dispatch_birth_date` (function, line 420) `static int json_dispatch_birth_date(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `json_dispatch_home_directory` (function, line 442) `static int json_dispatch_home_directory(const char *name, sd_json_variant *variant, sd_json_dispa...`
  - `json_dispatch_image_path` (function, line 466) `static int json_dispatch_image_path(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `json_dispatch_locale` (function, line 490) `static int json_dispatch_locale(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_locales` (function, line 515) `static int json_dispatch_locales(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 530) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `json_dispatch_tasks_or_memory_max` (function, line 549) `static int json_dispatch_tasks_or_memory_max(const char *name, sd_json_variant *variant, sd_json_...`
  - `json_dispatch_weight` (function, line 570) `static int json_dispatch_weight(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `json_dispatch_user_group_list` (function, line 592) `int json_dispatch_user_group_list(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 602) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_secret` (function, line 620) `static int dispatch_secret(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `dispatch_pkcs11_uri` (function, line 635) `static int dispatch_pkcs11_uri(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `dispatch_pkcs11_uri_array` (function, line 659) `static int dispatch_pkcs11_uri_array(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 686) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_pkcs11_key_data` (function, line 706) `static int dispatch_pkcs11_key_data(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `dispatch_pkcs11_key` (function, line 729) `static int dispatch_pkcs11_key(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 737) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_fido2_hmac_credential` (function, line 766) `static int dispatch_fido2_hmac_credential(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `dispatch_fido2_hmac_credential_array` (function, line 788) `static int dispatch_fido2_hmac_credential_array(const char *name, sd_json_variant *variant, sd_js...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 796) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_fido2_hmac_salt_value` (function, line 816) `static int dispatch_fido2_hmac_salt_value(const char *name, sd_json_variant *variant, sd_json_dis...`
  - `dispatch_fido2_hmac_salt` (function, line 839) `static int dispatch_fido2_hmac_salt(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 847) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_recovery_key` (function, line 883) `static int dispatch_recovery_key(const char *name, sd_json_variant *variant, sd_json_dispatch_fla...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 891) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_auto_resize_mode` (function, line 919) `static int dispatch_auto_resize_mode(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `dispatch_rebalance_weight` (function, line 945) `static int dispatch_rebalance_weight(const char *name, sd_json_variant *variant, sd_json_dispatch...`
  - `dispatch_tmpfs_limit` (function, line 977) `static int dispatch_tmpfs_limit(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `dispatch_tmpfs_limit_scale` (function, line 994) `static int dispatch_tmpfs_limit_scale(const char *name, sd_json_variant *variant, sd_json_dispatc...`
  - `dispatch_privileged` (function, line 1011) `static int dispatch_privileged(const char *name, sd_json_variant *variant, sd_json_dispatch_flags...`
  - `dispatch_binding` (function, line 1026) `static int dispatch_binding(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t ...`
  - `dispatch_blob_manifest` (function, line 1066) `static int dispatch_blob_manifest(const char *name, sd_json_variant *variant, sd_json_dispatch_fl...`
  - `JSON_VARIANT_OBJECT_FOREACH` (function, line 1079) `JSON_VARIANT_OBJECT_FOREACH(key, value, variant)`
  - `per_machine_id_match` (function, line 1112) `int per_machine_id_match(sd_json_variant *ids, sd_json_dispatch_flags_t flags)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1137) `JSON_VARIANT_ARRAY_FOREACH(e, ids)`
  - `per_machine_hostname_match` (function, line 1162) `int per_machine_hostname_match(sd_json_variant *hns, sd_json_dispatch_flags_t flags)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1182) `JSON_VARIANT_ARRAY_FOREACH(e, hns)`
  - `per_machine_match` (function, line 1200) `int per_machine_match(sd_json_variant *entry, sd_json_dispatch_flags_t flags)`
  - `dispatch_per_machine` (function, line 1245) `static int dispatch_per_machine(const char *name, sd_json_variant *variant, sd_json_dispatch_flag...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1345) `JSON_VARIANT_ARRAY_FOREACH(e, variant)`
  - `dispatch_status` (function, line 1363) `static int dispatch_status(const char *name, sd_json_variant *variant, sd_json_dispatch_flags_t f...`
  - `user_record_build_image_path` (function, line 1412) `int user_record_build_image_path(UserStorage storage, const char *user_name_and_realm, char **ret)`
  - `user_record_augment` (function, line 1437) `static int user_record_augment(UserRecord *h, sd_json_dispatch_flags_t json_flags)`
  - `user_group_record_mangle` (function, line 1472) `int user_group_record_mangle(
                sd_json_variant *v,
                UserRecordLoadF...`
  - `FOREACH_ELEMENT` (function, line 1531) `FOREACH_ELEMENT(i, mask_field)`
  - `FOREACH_ELEMENT` (function, line 1577) `FOREACH_ELEMENT(j, mask_field)
                                if (streq(f, j->name))`
  - `user_record_load` (function, line 1608) `int user_record_load(UserRecord *h, sd_json_variant *v, UserRecordLoadFlags load_flags)`
  - `user_record_build` (function, line 1760) `int user_record_build(UserRecord **ret, ...)`
  - `user_record_user_name_and_realm` (function, line 1787) `const char* user_record_user_name_and_realm(UserRecord *h)`
  - `user_record_storage` (function, line 1799) `UserStorage user_record_storage(UserRecord *h)`
  - `user_record_file_system_type` (function, line 1808) `const char* user_record_file_system_type(UserRecord *h)`
  - `user_record_skeleton_directory` (function, line 1814) `const char* user_record_skeleton_directory(UserRecord *h)`
  - `user_record_access_mode` (function, line 1820) `mode_t user_record_access_mode(UserRecord *h)`
  - `user_record_home_directory_real` (function, line 1826) `static const char *user_record_home_directory_real(UserRecord *h)`
  - `user_record_home_directory` (function, line 1841) `const char* user_record_home_directory(UserRecord *h)`
  - `user_record_image_path` (function, line 1850) `const char* user_record_image_path(UserRecord *h)`
  - `user_record_image_is_blockdev` (function, line 1863) `static bool user_record_image_is_blockdev(UserRecord *h)`
  - `user_record_cifs_user_name` (function, line 1873) `const char* user_record_cifs_user_name(UserRecord *h)`
  - `user_record_mount_flags` (function, line 1879) `unsigned long user_record_mount_flags(UserRecord *h)`
  - `user_record_shell_real` (function, line 1887) `static const char *user_record_shell_real(UserRecord *h)`
  - `user_record_shell` (function, line 1902) `const char* user_record_shell(UserRecord *h)`
  - `user_record_real_name` (function, line 1917) `const char* user_record_real_name(UserRecord *h)`
  - `user_record_luks_discard` (function, line 1923) `bool user_record_luks_discard(UserRecord *h)`
  - `user_record_luks_offline_discard` (function, line 1938) `bool user_record_luks_offline_discard(UserRecord *h)`
  - `user_record_luks_cipher` (function, line 1959) `const char* user_record_luks_cipher(UserRecord *h)`
  - `user_record_luks_cipher_mode` (function, line 1965) `const char* user_record_luks_cipher_mode(UserRecord *h)`
  - `user_record_luks_volume_key_size` (function, line 1971) `uint64_t user_record_luks_volume_key_size(UserRecord *h)`
  - `user_record_luks_pbkdf_type` (function, line 1982) `const char* user_record_luks_pbkdf_type(UserRecord *h)`
  - `user_record_luks_pbkdf_force_iterations` (function, line 1988) `uint64_t user_record_luks_pbkdf_force_iterations(UserRecord *h)`
  - `user_record_luks_pbkdf_time_cost_usec` (function, line 1999) `uint64_t user_record_luks_pbkdf_time_cost_usec(UserRecord *h)`
  - `user_record_luks_pbkdf_memory_cost` (function, line 2010) `uint64_t user_record_luks_pbkdf_memory_cost(UserRecord *h)`
  - `user_record_luks_pbkdf_parallel_threads` (function, line 2021) `uint64_t user_record_luks_pbkdf_parallel_threads(UserRecord *h)`
  - `user_record_luks_sector_size` (function, line 2031) `uint64_t user_record_luks_sector_size(UserRecord *h)`
  - `user_record_luks_pbkdf_hash_algorithm` (function, line 2041) `const char* user_record_luks_pbkdf_hash_algorithm(UserRecord *h)`
  - `user_record_gid` (function, line 2047) `gid_t user_record_gid(UserRecord *h)`
  - `user_record_disposition` (function, line 2056) `UserDisposition user_record_disposition(UserRecord *h)`
  - `user_record_removable` (function, line 2088) `int user_record_removable(UserRecord *h)`
  - `user_record_ratelimit_interval_usec` (function, line 2104) `uint64_t user_record_ratelimit_interval_usec(UserRecord *h)`
  - `user_record_ratelimit_burst` (function, line 2113) `uint64_t user_record_ratelimit_burst(UserRecord *h)`
  - `user_record_can_authenticate` (function, line 2122) `bool user_record_can_authenticate(UserRecord *h)`
  - `user_record_drop_caches` (function, line 2136) `bool user_record_drop_caches(UserRecord *h)`
  - `user_record_auto_resize_mode` (function, line 2146) `AutoResizeMode user_record_auto_resize_mode(UserRecord *h)`
  - `user_record_rebalance_weight` (function, line 2155) `uint64_t user_record_rebalance_weight(UserRecord *h)`
  - `parse_caps_strv` (function, line 2164) `static uint64_t parse_caps_strv(char **l)`
  - `STRV_FOREACH` (function, line 2168) `STRV_FOREACH(i, l)`
  - `user_record_capability_bounding_set` (function, line 2179) `uint64_t user_record_capability_bounding_set(UserRecord *h)`
  - `user_record_capability_ambient_set` (function, line 2190) `uint64_t user_record_capability_ambient_set(UserRecord *h)`
  - `user_record_languages` (function, line 2201) `int user_record_languages(UserRecord *h, char ***ret)`
  - `user_record_tmp_limit_scale` (function, line 2222) `uint32_t user_record_tmp_limit_scale(UserRecord *h)`
  - `user_record_dev_shm_limit_scale` (function, line 2235) `uint32_t user_record_dev_shm_limit_scale(UserRecord *h)`
  - `user_record_self_modifiable_fields` (function, line 2248) `const char** user_record_self_modifiable_fields(UserRecord *h)`
  - `user_record_self_modifiable_blobs` (function, line 2293) `const char** user_record_self_modifiable_blobs(UserRecord *h)`
  - `user_record_self_modifiable_privileged` (function, line 2310) `const char** user_record_self_modifiable_privileged(UserRecord *h)`
  - `remove_self_modifiable_json_fields_common` (function, line 2334) `static int remove_self_modifiable_json_fields_common(UserRecord *current, sd_json_variant **target)`
  - `remove_self_modifiable_json_fields` (function, line 2378) `static int remove_self_modifiable_json_fields(UserRecord *current, UserRecord *h, sd_json_variant...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 2406) `JSON_VARIANT_ARRAY_FOREACH(e, per_machine)`
  - `user_record_self_changes_allowed` (function, line 2464) `int user_record_self_changes_allowed(UserRecord *current, UserRecord *incoming)`
  - `user_record_ratelimit_next_try` (function, line 2500) `uint64_t user_record_ratelimit_next_try(UserRecord *h)`
  - `user_record_equal` (function, line 2525) `bool user_record_equal(UserRecord *a, UserRecord *b)`
  - `user_record_compatible` (function, line 2535) `bool user_record_compatible(UserRecord *a, UserRecord *b)`
  - `user_record_compare_last_change` (function, line 2548) `int user_record_compare_last_change(UserRecord *a, UserRecord *b)`
  - `user_record_clone` (function, line 2564) `int user_record_clone(UserRecord *h, UserRecordLoadFlags flags, UserRecord **ret)`
  - `user_record_masked_equal` (function, line 2583) `int user_record_masked_equal(UserRecord *a, UserRecord *b, UserRecordMask mask)`
  - `user_record_test_blocked` (function, line 2611) `int user_record_test_blocked(UserRecord *h)`
  - `user_record_test_password_change_required` (function, line 2642) `int user_record_test_password_change_required(UserRecord *h)`
  - `user_record_is_root` (function, line 2726) `bool user_record_is_root(const UserRecord *u)`
  - `user_record_is_nobody` (function, line 2732) `bool user_record_is_nobody(const UserRecord *u)`
  - `user_record_matches_user_name` (function, line 2738) `bool user_record_matches_user_name(const UserRecord *u, const char *user_name)`
  - `suitable_blob_filename` (function, line 2760) `int suitable_blob_filename(const char *name)`
  - `userdb_match_is_set` (function, line 2767) `bool userdb_match_is_set(const UserDBMatch *match)`
  - `userdb_match_done` (function, line 2778) `void userdb_match_done(UserDBMatch *match)`
  - `user_name_fuzzy_match` (function, line 2783) `bool user_name_fuzzy_match(const char *names[], size_t n_names, char **matches)`
  - `FOREACH_ARRAY` (function, line 2789) `FOREACH_ARRAY(n, names, n_names)`
  - `STRV_FOREACH` (function, line 2799) `STRV_FOREACH(i, matches)`
  - `user_record_match` (function, line 2819) `bool user_record_match(UserRecord *u, const UserDBMatch *match)`
  - `json_dispatch_dispositions_mask` (function, line 2858) `int json_dispatch_dispositions_mask(const char *name, sd_json_variant *variant, sd_json_dispatch_...`
  - `DEFAULT_RATELIMIT_BURST` (macro, line 29)
  - `DEFAULT_RATELIMIT_INTERVAL_USEC` (macro, line 31)

## src/shared/user-record.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `Pkcs11EncryptedKey` (struct, line 184)
  - `Fido2HmacCredential` (struct, line 199)
  - `Fido2HmacSalt` (struct, line 204)
  - `RecoveryKey` (struct, line 219)
  - `TmpfsLimit` (struct, line 242)
  - `UserRecord` (struct, line 255)
  - `UserDBMatch` (struct, line 507)
  - `USER_RECORD_REQUIRE` (function, line 154) `static inline UserRecordLoadFlags USER_RECORD_REQUIRE(UserRecordMask m)`
  - `USER_RECORD_ALLOW` (function, line 159) `static inline UserRecordLoadFlags USER_RECORD_ALLOW(UserRecordMask m)`
  - `USER_RECORD_STRIP` (function, line 164) `static inline UserRecordLoadFlags USER_RECORD_STRIP(UserRecordMask m)`
  - `USER_RECORD_REQUIRE_MASK` (function, line 169) `static inline UserRecordMask USER_RECORD_REQUIRE_MASK(UserRecordLoadFlags f)`
  - `USER_RECORD_ALLOW_MASK` (function, line 173) `static inline UserRecordMask USER_RECORD_ALLOW_MASK(UserRecordLoadFlags f)`
  - `USER_RECORD_STRIP_MASK` (function, line 177) `static inline UserRecordMask USER_RECORD_STRIP_MASK(UserRecordLoadFlags f)`
  - `REBALANCE_WEIGHT_OFF` (macro, line 234)
  - `REBALANCE_WEIGHT_DEFAULT` (macro, line 236)
  - `REBALANCE_WEIGHT_BACKING` (macro, line 237)
  - `REBALANCE_WEIGHT_MIN` (macro, line 238)
  - `REBALANCE_WEIGHT_MAX` (macro, line 239)
  - `REBALANCE_WEIGHT_UNSET` (macro, line 240)
  - `TMPFS_LIMIT_NULL` (macro, line 248)
  - `user_record_buildo` (macro, line 430)
  - `BLOB_DIR_MAX_SIZE` (macro, line 503)
  - `USER_DISPOSITION_MASK_ALL` (macro, line 520)
  - `USERDB_MATCH_NULL` (macro, line 522)
  - `USERDB_MATCH_ROOT_AND_SYSTEM` (macro, line 532)

## src/shared/userdb-dropin.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `load_user` (function, line 17) `static int load_user(
                FILE *f,
                const char *path,
                ...`
  - `dropin_user_record_by_name` (function, line 109) `int dropin_user_record_by_name(const char *name, const char *path, UserDBFlags flags, UserRecord ...`
  - `dropin_user_record_by_uid` (function, line 139) `int dropin_user_record_by_uid(uid_t uid, const char *path, UserDBFlags flags, UserRecord **ret)`
  - `load_group` (function, line 169) `static int load_group(
                FILE *f,
                const char *path,
               ...`
  - `dropin_group_record_by_name` (function, line 253) `int dropin_group_record_by_name(const char *name, const char *path, UserDBFlags flags, GroupRecor...`
  - `dropin_group_record_by_gid` (function, line 283) `int dropin_group_record_by_gid(gid_t gid, const char *path, UserDBFlags flags, GroupRecord **ret)`

## src/shared/userdb-dropin.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `USERDB_DROPIN_DIR_NULSTR` (macro, line 8)

## src/shared/userdb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `UserDBIterator` (struct, line 38)
  - `user_group_data` (struct, line 158)
  - `membership_data` (struct, line 167)
  - `userdb_iterator_free` (function, line 70) `UserDBIterator* userdb_iterator_free(UserDBIterator *iterator)`
  - `userdb_iterator_new` (function, line 121) `static UserDBIterator* userdb_iterator_new(LookupWhat what, UserDBFlags flags)`
  - `userdb_iterator_block_nss_systemd` (function, line 141) `static int userdb_iterator_block_nss_systemd(UserDBIterator *iterator)`
  - `user_group_data_done` (function, line 162) `static void user_group_data_done(struct user_group_data *d)`
  - `membership_data_done` (function, line 171) `static void membership_data_done(struct membership_data *d)`
  - `userdb_maybe_restart_query` (function, line 176) `static int userdb_maybe_restart_query(
                UserDBIterator *iterator,
                ...`
  - `STRV_FOREACH` (function, line 205) `STRV_FOREACH(f, fields)`
  - `userdb_on_query_reply` (function, line 240) `static int userdb_on_query_reply(
                sd_varlink *link,
                sd_json_varia...`
  - `userdb_connect` (function, line 442) `static int userdb_connect(
                UserDBIterator *iterator,
                const char *...`
  - `userdb_start_query` (function, line 507) `static int userdb_start_query(
                UserDBIterator *iterator,
                const ch...`
  - `FOREACH_DIRENT` (function, line 569) `FOREACH_DIRENT(de, d, return -errno)`
  - `userdb_process` (function, line 620) `static int userdb_process(
                UserDBIterator *iterator,
                UserRecord *...`
  - `synthetic_root_user_build` (function, line 699) `static int synthetic_root_user_build(UserRecord **ret)`
  - `synthetic_nobody_user_build` (function, line 709) `static int synthetic_nobody_user_build(UserRecord **ret)`
  - `synthetic_foreign_user_build` (function, line 720) `static int synthetic_foreign_user_build(uid_t foreign_uid, UserRecord **ret)`
  - `synthetic_numeric_user_build` (function, line 747) `static int synthetic_numeric_user_build(uid_t uid, UserRecord **ret)`
  - `user_name_foreign_extract_uid` (function, line 772) `static int user_name_foreign_extract_uid(const char *name, uid_t *ret_uid)`
  - `query_append_common` (function, line 801) `static int query_append_common(sd_json_variant **query, const UserDBMatch *match)`
  - `query_append_uid_match` (function, line 826) `static int query_append_uid_match(sd_json_variant **query, const UserDBMatch *match)`
  - `userdb_by_name_fallbacks` (function, line 844) `static int userdb_by_name_fallbacks(
                const char *name,
                UserDBIter...`
  - `userdb_by_name` (function, line 893) `int userdb_by_name(const char *name, const UserDBMatch *match, UserDBFlags flags, UserRecord **ret)`
  - `userdb_by_uid_fallbacks` (function, line 956) `static int userdb_by_uid_fallbacks(
                uid_t uid,
                UserDBIterator *it...`
  - `userdb_by_uid` (function, line 1000) `int userdb_by_uid(uid_t uid, const UserDBMatch *match, UserDBFlags flags, UserRecord **ret)`
  - `userdb_all` (function, line 1042) `int userdb_all(const UserDBMatch *match, UserDBFlags flags, UserDBIterator **ret)`
  - `userdb_iterator_get_one` (function, line 1091) `static int userdb_iterator_get_one(UserDBIterator *iterator, UserRecord **ret)`
  - `userdb_iterator_get` (function, line 1203) `int userdb_iterator_get(UserDBIterator *iterator, const UserDBMatch *match, UserRecord **ret)`
  - `synthetic_root_group_build` (function, line 1226) `static int synthetic_root_group_build(GroupRecord **ret)`
  - `synthetic_nobody_group_build` (function, line 1234) `static int synthetic_nobody_group_build(GroupRecord **ret)`
  - `synthetic_foreign_group_build` (function, line 1242) `static int synthetic_foreign_group_build(gid_t foreign_gid, GroupRecord **ret)`
  - `synthetic_numeric_group_build` (function, line 1266) `static int synthetic_numeric_group_build(gid_t gid, GroupRecord **ret)`
  - `query_append_gid_match` (function, line 1291) `static int query_append_gid_match(sd_json_variant **query, const UserDBMatch *match)`
  - `groupdb_by_name_fallbacks` (function, line 1310) `static int groupdb_by_name_fallbacks(
                const char *name,
                UserDBIte...`
  - `groupdb_by_name` (function, line 1357) `int groupdb_by_name(const char *name, const UserDBMatch *match, UserDBFlags flags, GroupRecord **...`
  - `groupdb_by_gid_fallbacks` (function, line 1409) `static int groupdb_by_gid_fallbacks(
                gid_t gid,
                UserDBIterator *i...`
  - `groupdb_by_gid` (function, line 1452) `int groupdb_by_gid(gid_t gid, const UserDBMatch *match, UserDBFlags flags, GroupRecord **ret)`
  - `groupdb_all` (function, line 1494) `int groupdb_all(const UserDBMatch *match, UserDBFlags flags, UserDBIterator **ret)`
  - `groupdb_iterator_get_one` (function, line 1540) `static int groupdb_iterator_get_one(UserDBIterator *iterator, GroupRecord **ret)`
  - `groupdb_iterator_get` (function, line 1642) `int groupdb_iterator_get(UserDBIterator *iterator, const UserDBMatch *match, GroupRecord **ret)`
  - `discover_membership_dropins` (function, line 1665) `static void discover_membership_dropins(UserDBIterator *i, UserDBFlags flags)`
  - `membershipdb_by_user` (function, line 1678) `int membershipdb_by_user(const char *name, UserDBFlags flags, UserDBIterator **ret)`
  - `membershipdb_by_group` (function, line 1723) `int membershipdb_by_group(const char *name, UserDBFlags flags, UserDBIterator **ret)`
  - `membershipdb_all` (function, line 1781) `int membershipdb_all(UserDBFlags flags, UserDBIterator **ret)`
  - `membershipdb_iterator_get` (function, line 1814) `int membershipdb_iterator_get(
                UserDBIterator *iterator,
                char **r...`
  - `membershipdb_by_group_strv` (function, line 1946) `int membershipdb_by_group_strv(const char *name, UserDBFlags flags, char ***ret)`
  - `userdb_block_nss_systemd` (function, line 1978) `int userdb_block_nss_systemd(int b)`

## src/shared/userdb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/utmp-wtmp.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `init_timestamp` (function, line 13) `static void init_timestamp(struct utmpx *store, usec_t t)`
  - `init_entry` (function, line 23) `static void init_entry(struct utmpx *store, usec_t t)`
  - `write_entry_utmp` (function, line 37) `static int write_entry_utmp(const struct utmpx *store)`
  - `write_entry_wtmp` (function, line 61) `static int write_entry_wtmp(const struct utmpx *store)`
  - `write_utmp_wtmp` (function, line 81) `static int write_utmp_wtmp(const struct utmpx *store_utmp, const struct utmpx *store_wtmp)`
  - `write_entry_both` (function, line 89) `static int write_entry_both(const struct utmpx *store)`
  - `utmp_put_shutdown` (function, line 93) `int utmp_put_shutdown(void)`
  - `utmp_put_reboot` (function, line 104) `int utmp_put_reboot(usec_t t)`
  - `copy_suffix` (function, line 115) `static void copy_suffix(char *buf, size_t buf_size, const char *src)`
  - `utmp_put_init_process` (function, line 125) `int utmp_put_init_process(const char *id, pid_t pid, pid_t sid, const char *line, int ut_type, co...`
  - `utmp_put_dead_process` (function, line 166) `int utmp_put_dead_process(const char *id, pid_t pid, int code, int status)`

## src/shared/utmp-wtmp.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `utxent_start` (function, line 14) `static inline bool utxent_start(void)`
  - `utxent_cleanup` (function, line 19) `static inline void utxent_cleanup(bool *initialized)`
  - `utmp_put_shutdown` (function, line 26) `static inline int utmp_put_shutdown(void)`
  - `utmp_put_reboot` (function, line 30) `static inline int utmp_put_reboot(usec_t timestamp)`
  - `utmp_put_dead_process` (function, line 33) `static inline int utmp_put_dead_process(const char *id, pid_t pid, int code, int status)`
  - `utmp_put_init_process` (function, line 36) `static inline int utmp_put_init_process(const char *id, pid_t pid, pid_t sid, const char *line, i...`

## src/shared/varlink-idl-common.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-idl-common.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.AskPassword.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.AskPassword.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.BootControl.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.BootControl.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Credentials.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Credentials.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.FactoryReset.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.FactoryReset.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Hostname.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Hostname.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Import.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Import.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Journal.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Journal.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.JournalAccess.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.JournalAccess.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Login.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Login.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Machine.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VARLINK_DEFINE_MACHINE_LOOKUP_AND_POLKIT_INPUT_FIELDS` (macro, line 6)

## src/shared/varlink-io.systemd.Machine.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.MachineImage.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VARLINK_DEFINE_IMAGE_LOOKUP_AND_POLKIT_FIELDS` (macro, line 53)

## src/shared/varlink-io.systemd.MachineImage.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.ManagedOOM.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.ManagedOOM.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Manager.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Manager.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Metrics.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Metrics.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.MountFileSystem.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.MountFileSystem.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.MuteConsole.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.MuteConsole.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.NamespaceResource.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.NamespaceResource.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Network.Link.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VARLINK_NETWORK_INTERFACE_INPUTS` (macro, line 6)

## src/shared/varlink-io.systemd.Network.Link.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Network.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `VARLINK_DEFINE_IN_ADDR_WITH_STRING_FIELD` (macro, line 6)

## src/shared/varlink-io.systemd.Network.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.PCRExtend.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.PCRExtend.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.PCRLock.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.PCRLock.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Repart.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Repart.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Resolve.Hook.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Resolve.Hook.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Resolve.Monitor.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Resolve.Monitor.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Resolve.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Resolve.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.Udev.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c

## src/shared/varlink-io.systemd.Udev.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h

## src/shared/varlink-io.systemd.Unit.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.Unit.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.UserDatabase.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.UserDatabase.h
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.oom.Prekill.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.oom.Prekill.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.oom.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.oom.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.service.c
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_method_ping` (function, line 48) `int varlink_method_ping(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method_flags_t ...`
  - `varlink_method_set_log_level` (function, line 63) `int varlink_method_set_log_level(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `varlink_method_get_environment` (function, line 93) `int varlink_method_get_environment(sd_varlink *link, sd_json_variant *parameters, sd_varlink_meth...`
  - `STRV_FOREACH` (function, line 122) `STRV_FOREACH(e, environ)`

## src/shared/varlink-io.systemd.service.h
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-io.systemd.sysext.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/shared/varlink-io.systemd.sysext.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/varlink-serialize.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `varlink_server_serialize` (function, line 13) `int varlink_server_serialize(sd_varlink_server *s, const char *name, FILE *f, FDSet *fds)`
  - `LIST_FOREACH` (function, line 22) `LIST_FOREACH(sockets, ss, s->sockets)`
  - `varlink_server_deserialize_one` (function, line 37) `int varlink_server_deserialize_one(sd_varlink_server *s, const char *value, FDSet *fds)`
  - `varlink_server_contains_socket` (function, line 90) `bool varlink_server_contains_socket(sd_varlink_server *s, const char *address)`
  - `LIST_FOREACH` (function, line 96) `LIST_FOREACH(sockets, ss, s->sockets)`

## src/shared/varlink-serialize.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/vconsole-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `startswith_comma` (function, line 16) `static bool startswith_comma(const char *s, const char *prefix)`
  - `systemd_kbd_model_map` (function, line 27) `static const char* systemd_kbd_model_map(void)`
  - `systemd_language_fallback_map` (function, line 37) `static const char* systemd_language_fallback_map(void)`
  - `x11_context_clear` (function, line 47) `void x11_context_clear(X11Context *xc)`
  - `x11_context_replace` (function, line 56) `void x11_context_replace(X11Context *dest, X11Context *src)`
  - `x11_context_isempty` (function, line 64) `bool x11_context_isempty(const X11Context *xc)`
  - `x11_context_empty_to_null` (function, line 74) `void x11_context_empty_to_null(X11Context *xc)`
  - `x11_context_is_safe` (function, line 85) `bool x11_context_is_safe(const X11Context *xc)`
  - `x11_context_equal` (function, line 95) `bool x11_context_equal(const X11Context *a, const X11Context *b)`
  - `x11_context_copy` (function, line 106) `int x11_context_copy(X11Context *dest, const X11Context *src)`
  - `vc_context_clear` (function, line 144) `void vc_context_clear(VCContext *vc)`
  - `vc_context_replace` (function, line 151) `void vc_context_replace(VCContext *dest, VCContext *src)`
  - `vc_context_isempty` (function, line 159) `bool vc_context_isempty(const VCContext *vc)`
  - `vc_context_empty_to_null` (function, line 167) `void vc_context_empty_to_null(VCContext *vc)`
  - `vc_context_equal` (function, line 176) `bool vc_context_equal(const VCContext *a, const VCContext *b)`
  - `vc_context_copy` (function, line 185) `int vc_context_copy(VCContext *dest, const VCContext *src)`
  - `read_next_mapping` (function, line 213) `static int read_next_mapping(
                const char *filename,
                unsigned min_...`
  - `vconsole_convert_to_x11` (function, line 261) `int vconsole_convert_to_x11(const VCContext *vc, X11VerifyCallback verify, X11Context *ret)`
  - `find_converted_keymap` (function, line 347) `int find_converted_keymap(const X11Context *xc, char **ret)`
  - `STRV_FOREACH` (function, line 372) `STRV_FOREACH(dir, keymap_dirs)`
  - `find_legacy_keymap` (function, line 395) `int find_legacy_keymap(const X11Context *xc, char **ret)`
  - `x11_convert_to_vconsole` (function, line 518) `int x11_convert_to_vconsole(const X11Context *xc, VCContext *ret)`
  - `find_language_fallback` (function, line 551) `int find_language_fallback(const char *lang, char **ret)`
  - `vconsole_serialize` (function, line 580) `int vconsole_serialize(const VCContext *vc, const X11Context *xc, char ***env)`

## src/shared/vconsole-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `X11Context` (struct, line 6)
  - `VCContext` (struct, line 13)

## src/shared/verb-log-control.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `verb_log_control_common` (function, line 12) `int verb_log_control_common(sd_bus *bus, const char *destination, const char *verb, const char *v...`

## src/shared/verb-log-control.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/verbs.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `running_in_chroot_or_offline` (function, line 15) `bool running_in_chroot_or_offline(void)`
  - `should_bypass` (function, line 42) `bool should_bypass(const char *env_prefix)`
  - `verbs_find_verb` (function, line 60) `const Verb* verbs_find_verb(const char *name, const Verb verbs[], const Verb verbs_end[])`
  - `_dispatch_verb_with_args` (function, line 71) `int _dispatch_verb_with_args(char **args, const Verb verbs[], const Verb verbs_end[], void *userd...`
  - `dispatch_verb` (function, line 135) `int dispatch_verb(int argc, char *argv[], const Verb verbs[], void *userdata)`
  - `_verbs_get_help_table` (function, line 150) `int _verbs_get_help_table(const Verb verbs[], const Verb verbs_end[], Table **ret)`

## src/shared/verbs.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_verbs_get_help_table` (function, line 69) `_verbs_get_help_table(ALIGN_PTR(__start_SYSTEMD_VERBS), __stop_SYSTEMD_VERBS, ret)

#define _VERB...`
  - `VERB_ANY` (macro, line 5)
  - `VERB_FULL` (macro, line 22)
  - `VERB` (macro, line 44)
  - `VERB_NOARG` (macro, line 48)
  - `dispatch_verb_with_args` (macro, line 62)
  - `verbs_get_help_table` (macro, line 68)
  - `_VERB_COMMON_HELP_IMPL` (macro, line 70)
  - `VERB_COMMON_HELP` (macro, line 75)
  - `VERB_COMMON_HELP_HIDDEN` (macro, line 79)

## src/shared/vlan-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parse_vlanid` (function, line 7) `int parse_vlanid(const char *p, uint16_t *ret)`
  - `parse_vid_range` (function, line 24) `int parse_vid_range(const char *p, uint16_t *vid, uint16_t *vid_end)`
  - `config_parse_default_port_vlanid` (function, line 40) `int config_parse_default_port_vlanid(
                const char *unit,
                const cha...`
  - `config_parse_vlanid` (function, line 65) `int config_parse_vlanid(
                const char *unit,
                const char *filename,
...`

## src/shared/vlan-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `vlanid_is_valid` (function, line 11) `static inline bool vlanid_is_valid(uint16_t id)`
  - `VLANID_MAX` (macro, line 6)
  - `VLANID_INVALID` (macro, line 8)

## src/shared/volatile-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `query_volatile_mode` (function, line 7) `int query_volatile_mode(VolatileMode *ret)`

## src/shared/volatile-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/vpick.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `pick_result_done` (function, line 17) `void pick_result_done(PickResult *p)`
  - `pick_result_compare` (function, line 27) `int pick_result_compare(const PickResult *a, const PickResult *b, PickFlags flags)`
  - `format_fname` (function, line 74) `static int format_fname(
                const PickFilter *filter,
                PickFlags flag...`
  - `errno_from_mode` (function, line 149) `static int errno_from_mode(uint32_t type_mask, mode_t found)`
  - `pin_choice` (function, line 177) `static int pin_choice(
                const char *toplevel_path,
                int toplevel_fd...`
  - `parse_tries` (function, line 243) `static int parse_tries(const char *s, unsigned *ret_tries_left, unsigned *ret_tries_done)`
  - `architecture_matches` (function, line 294) `static bool architecture_matches(const PickFilter *filter, Architecture a)`
  - `make_choice` (function, line 311) `static int make_choice(
                const char *toplevel_path,
                int toplevel_f...`
  - `FOREACH_ARRAY` (function, line 385) `FOREACH_ARRAY(entry, de->entries, de->n_entries)`
  - `path_pick_one` (function, line 501) `static int path_pick_one(
                const char *toplevel_path,
                int toplevel...`
  - `make_choice` (function, line 623) `return make_choice(
                        toplevel_path,
                        toplevel_fd,
 ...`
  - `path_pick` (function, line 652) `int path_pick(const char *toplevel_path,
              int toplevel_fd,
              const char ...`
  - `path_pick_update_warn` (function, line 702) `int path_pick_update_warn(
                char **path,
                const PickFilter filters[...`
  - `path_uses_vpick` (function, line 751) `int path_uses_vpick(const char *path)`

## src/shared/vpick.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `PickFilter` (struct, line 15)
  - `PickResult` (struct, line 23)
  - `PICK_RESULT_NULL` (macro, line 32)
  - `TAKE_PICK_RESULT` (macro, line 41)
  - `pick_filter_image_any` (macro, line 68)

## src/shared/wall.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `write_to_terminal` (function, line 24) `static int write_to_terminal(const char *tty, const char *message)`
  - `wall_utmp` (function, line 40) `static int wall_utmp(
        const char *message,
        bool (*match_tty)(const char *tty, boo...`
  - `wall_logind` (function, line 96) `static int wall_logind(
        const char *message,
        bool (*match_tty)(const char *tty, b...`
  - `STRV_FOREACH` (function, line 113) `STRV_FOREACH(s, sessions)`
  - `wall` (function, line 142) `int wall(
        const char *message,
        const char *username,
        const char *origin_t...`
  - `TIMEOUT_USEC` (macro, line 22)

## src/shared/wall.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `wall` (function, line 16) `static inline int wall(
        const char *message,
        const char *username,
        const ...`

## src/shared/watchdog.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `parameters` (function, line 38) `* uses signed integers for its ioctl parameters (even for timeout values and
 * bit flags) so thi...`
  - `watchdog_get_sysfs_path` (function, line 55) `static int watchdog_get_sysfs_path(const char *filename, char **ret_path)`
  - `watchdog_get_pretimeout_governor` (function, line 73) `static int watchdog_get_pretimeout_governor(char **ret_gov)`
  - `watchdog_set_pretimeout_governor` (function, line 92) `static int watchdog_set_pretimeout_governor(const char *governor)`
  - `watchdog_set_enable` (function, line 114) `static int watchdog_set_enable(bool enable)`
  - `watchdog_read_timeout` (function, line 133) `static int watchdog_read_timeout(void)`
  - `watchdog_set_timeout` (function, line 147) `static int watchdog_set_timeout(void)`
  - `watchdog_read_pretimeout` (function, line 164) `static int watchdog_read_pretimeout(void)`
  - `watchdog_set_pretimeout` (function, line 179) `static int watchdog_set_pretimeout(void)`
  - `watchdog_get_last_ping` (function, line 204) `usec_t watchdog_get_last_ping(clockid_t clock)`
  - `watchdog_get_last_ping_as_dual_timestamp` (function, line 208) `dual_timestamp* watchdog_get_last_ping_as_dual_timestamp(dual_timestamp *ret)`
  - `watchdog_ping_now` (function, line 217) `static int watchdog_ping_now(void)`
  - `watchdog_update_pretimeout` (function, line 254) `static int watchdog_update_pretimeout(void)`
  - `watchdog_update_timeout` (function, line 308) `static int watchdog_update_timeout(void)`
  - `watchdog_open` (function, line 356) `static int watchdog_open(bool ignore_ratelimit)`
  - `STRV_FOREACH` (function, line 378) `STRV_FOREACH(wd, try_order)`
  - `watchdog_get_device` (function, line 432) `const char* watchdog_get_device(void)`
  - `watchdog_set_device` (function, line 436) `int watchdog_set_device(const char *path)`
  - `watchdog_setup` (function, line 446) `int watchdog_setup(usec_t timeout)`
  - `watchdog_setup_pretimeout` (function, line 478) `int watchdog_setup_pretimeout(usec_t timeout)`
  - `watchdog_setup_pretimeout_governor` (function, line 491) `int watchdog_setup_pretimeout_governor(const char *governor)`
  - `watchdog_calc_timeout` (function, line 498) `static usec_t watchdog_calc_timeout(void)`
  - `watchdog_runtime_wait` (function, line 511) `usec_t watchdog_runtime_wait(unsigned divisor)`
  - `watchdog_ping` (function, line 533) `int watchdog_ping(void)`
  - `watchdog_report_if_missing` (function, line 549) `void watchdog_report_if_missing(void)`
  - `watchdog_close` (function, line 576) `void watchdog_close(bool disarm)`
  - `WATCHDOG_TIMEOUT_MAX_SEC` (macro, line 42)
  - `WATCHDOG_PING_BURST` (macro, line 45)
  - `WATCHDOG_MAX_FAILED_PINGS` (macro, line 47)
  - `WATCHDOG_GOV_NAME_MAXLEN` (macro, line 48)

## src/shared/watchdog.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `watchdog_free_device` (function, line 18) `static inline void watchdog_free_device(void)`

## src/shared/web-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `http_etag_is_valid` (function, line 7) `bool http_etag_is_valid(const char *etag)`
  - `http_url_is_valid` (function, line 20) `bool http_url_is_valid(const char *url)`
  - `file_url_is_valid` (function, line 36) `bool file_url_is_valid(const char *url)`
  - `documentation_url_is_valid` (function, line 49) `bool documentation_url_is_valid(const char *url)`

## src/shared/web-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/wifi-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `wifi_get_interface` (function, line 11) `int wifi_get_interface(sd_netlink *genl, int ifindex, enum nl80211_iftype *ret_iftype, char **ret...`
  - `wifi_get_station` (function, line 90) `int wifi_get_station(sd_netlink *genl, int ifindex, struct ether_addr *ret_bssid)`

## src/shared/wifi-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/shared/xml.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `inc_lines` (function, line 12) `static void inc_lines(unsigned *line, const char *s, size_t n)`
  - `xml_tokenize` (function, line 36) `int xml_tokenize(const char **p, char **name, void **state, unsigned *line)`

## src/shared/xml.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
