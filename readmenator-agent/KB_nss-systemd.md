# Subsystem: nss-systemd

## src/nss-systemd/nss-systemd.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `GetentData` (struct, line 96)
  - `mutex` (type_alias, line 95) `typedef struct GetentData { /* As explained in NOTES section of getpwent_r(3) as 'getpwent_r() is not really reentrant since it * shares the reading position in the stream with all other threads', we need to protect the data in * UserDBIterator from multithreaded programs which may call setpwent(), getpwent_r(), or endpwent() * simultaneously. So, each function locks the data by using the mutex below. */ pthread_mutex_t mutex;`
  - `copy_synthesized_passwd` (function, line 142) `static enum nss_status copy_synthesized_passwd(
                struct passwd *dest,
            ...`
  - `copy_synthesized_spwd` (function, line 185) `static enum nss_status copy_synthesized_spwd(
                struct spwd *dest,
                ...`
  - `copy_synthesized_group` (function, line 217) `static enum nss_status copy_synthesized_group(
                struct group *dest,
              ...`
  - `copy_synthesized_sgrp` (function, line 253) `static enum nss_status copy_synthesized_sgrp(
                struct sgrp *dest,
                ...`
  - `_nss_systemd_getpwnam_r` (function, line 294) `enum nss_status _nss_systemd_getpwnam_r(
                const char *name,
                struct...`
  - `_nss_systemd_getpwuid_r` (function, line 346) `enum nss_status _nss_systemd_getpwuid_r(
                uid_t uid,
                struct passwd...`
  - `_nss_systemd_getspnam_r` (function, line 394) `enum nss_status _nss_systemd_getspnam_r(
                const char *name,
                struct...`
  - `_nss_systemd_getgrnam_r` (function, line 441) `enum nss_status _nss_systemd_getgrnam_r(
                const char *name,
                struct...`
  - `_nss_systemd_getgrgid_r` (function, line 486) `enum nss_status _nss_systemd_getgrgid_r(
                gid_t gid,
                struct group ...`
  - `_nss_systemd_getsgnam_r` (function, line 530) `enum nss_status _nss_systemd_getsgnam_r(
                const char *name,
                struct...`
  - `nss_systemd_endent` (function, line 575) `static enum nss_status nss_systemd_endent(GetentData *p)`
  - `_nss_systemd_endpwent` (function, line 590) `enum nss_status _nss_systemd_endpwent(void)`
  - `_nss_systemd_endspent` (function, line 594) `enum nss_status _nss_systemd_endspent(void)`
  - `_nss_systemd_endgrent` (function, line 598) `enum nss_status _nss_systemd_endgrent(void)`
  - `_nss_systemd_endsgent` (function, line 602) `enum nss_status _nss_systemd_endsgent(void)`
  - `_nss_systemd_setpwent` (function, line 606) `enum nss_status _nss_systemd_setpwent(int stayopen)`
  - `_nss_systemd_setgrent` (function, line 630) `enum nss_status _nss_systemd_setgrent(int stayopen)`
  - `_nss_systemd_setspent` (function, line 650) `enum nss_status _nss_systemd_setspent(int stayopen)`
  - `_nss_systemd_setsgent` (function, line 670) `enum nss_status _nss_systemd_setsgent(int stayopen)`
  - `_nss_systemd_getpwent_r` (function, line 690) `enum nss_status _nss_systemd_getpwent_r(
                struct passwd *result,
                c...`
  - `_nss_systemd_getgrent_r` (function, line 735) `enum nss_status _nss_systemd_getgrent_r(
                struct group *result,
                ch...`
  - `_nss_systemd_getspent_r` (function, line 862) `enum nss_status _nss_systemd_getspent_r(
                struct spwd *result,
                cha...`
  - `_nss_systemd_getsgent_r` (function, line 914) `enum nss_status _nss_systemd_getsgent_r(
                struct sgrp *result,
                cha...`
  - `_nss_systemd_initgroups_dyn` (function, line 966) `enum nss_status _nss_systemd_initgroups_dyn(
                const char *user_name,
             ...`
  - `_nss_systemd_block` (function, line 1070) `_public_ int _nss_systemd_block(bool b)`
  - `_nss_systemd_is_blocked` (function, line 1090) `_public_ bool _nss_systemd_is_blocked(void)`
  - `NSS_GETPW_PROTOTYPES` (function, line 128) `NSS_GETPW_PROTOTYPES(systemd);`
  - `assert` (function, line 149) `assert(dest);`
  - `strcpy` (function, line 181) `strcpy(dest->pw_shell, shell);`
  - `strlen` (function, line 232) `strlen(src->gr_name) + 1 + strlen(src->gr_passwd) + 1 + sizeof(char*);`
  - `_cleanup_` (function, line 581) `_cleanup_(pthread_mutex_unlock_assertp) pthread_mutex_t *_l = pthread_mutex_lock_assert(&p->mutex);`
  - `log_debug_errno` (function, line 835) `log_debug_errno(r, "Failed to do NSS check for group '%s', ignoring: %m", group_name);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/log.h`, `src/basic/pthread-util.h`, `src/basic/signal-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/include/musl/gshadow.h`, `src/include/musl/string.h`, `src/nss-systemd/nss-systemd.h`, `src/nss-systemd/userdb-glue.h`, `src/shared/nss-util.h`, `src/shared/user-record-nss.h`, `src/shared/userdb.h`

## src/nss-systemd/nss-systemd.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `_nss_systemd_unblockp` (function, line 10) `static inline void _nss_systemd_unblockp(bool *b)`
  - `_nss_systemd_block` (function, line 5) `int _nss_systemd_block(bool b);`
  - `_nss_systemd_is_blocked` (function, line 7) `bool _nss_systemd_is_blocked(void);`
- Depends on: `src/shared/shared-forward.h`
- Imported by: `src/nss-systemd/nss-systemd.c`, `src/nss-systemd/userdb-glue.c`

## src/nss-systemd/userdb-glue.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `nss_glue_userdb_flags` (function, line 15) `UserDBFlags nss_glue_userdb_flags(void)`
  - `nss_pack_user_record` (function, line 25) `int nss_pack_user_record(
                UserRecord *hr,
                struct passwd *pwd,
   ...`
  - `userdb_getpwnam` (function, line 71) `enum nss_status userdb_getpwnam(
                const char *name,
                struct passwd ...`
  - `userdb_getpwuid` (function, line 103) `enum nss_status userdb_getpwuid(
                uid_t uid,
                struct passwd *pwd,
 ...`
  - `nss_pack_user_record_shadow` (function, line 136) `int nss_pack_user_record_shadow(
                UserRecord *hr,
                struct spwd *spw...`
  - `userdb_getspnam` (function, line 180) `enum nss_status userdb_getspnam(
                const char *name,
                struct spwd *s...`
  - `nss_pack_group_record` (function, line 215) `int nss_pack_group_record(
                GroupRecord *g,
                char **extra_members,
...`
  - `STRV_FOREACH` (function, line 231) `STRV_FOREACH(m, g->members)`
  - `STRV_FOREACH` (function, line 237) `STRV_FOREACH(m, extra_members)`
  - `STRV_FOREACH` (function, line 253) `STRV_FOREACH(m, g->members)`
  - `STRV_FOREACH` (function, line 258) `STRV_FOREACH(m, extra_members)`
  - `userdb_getgrnam` (function, line 278) `enum nss_status userdb_getgrnam(
                const char *name,
                struct group *...`
  - `userdb_getgrgid` (function, line 344) `enum nss_status userdb_getgrgid(
                gid_t gid,
                struct group *gr,
   ...`
  - `nss_count_strv` (function, line 417) `static void nss_count_strv(char * const *strv, size_t *n, size_t *len)`
  - `STRV_FOREACH` (function, line 418) `STRV_FOREACH(str, strv)`
  - `nss_deep_copy_strv` (function, line 434) `static size_t nss_deep_copy_strv(char * const *src, char ***dst, char **buf)`
  - `STRV_FOREACH` (function, line 437) `STRV_FOREACH(str, src)`
  - `nss_pack_group_record_shadow` (function, line 447) `int nss_pack_group_record_shadow(
                GroupRecord *hr,
                struct sgrp *s...`
  - `userdb_getsgnam` (function, line 492) `enum nss_status userdb_getsgnam(
                const char *name,
                struct sgrp *s...`
  - `assert` (function, line 34) `assert(hr);`
  - `assert_se` (function, line 42) `assert_se(rn = user_record_real_name(hr));`
  - `strcpy` (function, line 67) `strcpy(pwd->pw_shell, shell);`
  - `_nss_systemd_block_nss` (function, line 319) `* the recursion for ourselves via the _nss_systemd_block_nss() lock. */ r = _nss_systemd_block(true);`
- Depends on: `src/basic/env-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/gshadow.h`, `src/include/musl/string.h`, `src/nss-systemd/nss-systemd.h`, `src/nss-systemd/userdb-glue.h`, `src/shared/user-record-nss.h`, `src/shared/user-record.h`, `src/shared/userdb.h`

## src/nss-systemd/userdb-glue.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `nss_glue_userdb_flags` (function, line 10) `UserDBFlags nss_glue_userdb_flags(void);`
  - `nss_pack_user_record` (function, line 12) `int nss_pack_user_record(UserRecord *hr, struct passwd *pwd, char *buffer, size_t buflen);`
  - `nss_pack_group_record` (function, line 14) `int nss_pack_group_record(GroupRecord *g, char **extra_members, struct group *gr, char *buffer, size_t buflen);`
  - `nss_pack_user_record_shadow` (function, line 15) `int nss_pack_user_record_shadow(UserRecord *hr, struct spwd *spwd, char *buffer, size_t buflen);`
  - `nss_pack_group_record_shadow` (function, line 17) `int nss_pack_group_record_shadow(GroupRecord *hr, struct sgrp *sgrp, char *buffer,size_t buflen);`
  - `userdb_getpwnam` (function, line 18) `enum nss_status userdb_getpwnam(const char *name, struct passwd *pwd, char *buffer, size_t buflen, int *errnop);`
  - `userdb_getpwuid` (function, line 20) `enum nss_status userdb_getpwuid(uid_t uid, struct passwd *pwd, char *buffer, size_t buflen, int *errnop);`
  - `userdb_getspnam` (function, line 21) `enum nss_status userdb_getspnam(const char *name, struct spwd *spwd, char *buffer, size_t buflen, int *errnop);`
  - `userdb_getgrnam` (function, line 23) `enum nss_status userdb_getgrnam(const char *name, struct group *gr, char *buffer, size_t buflen, int *errnop);`
  - `userdb_getgrgid` (function, line 25) `enum nss_status userdb_getgrgid(gid_t gid, struct group *gr, char *buffer, size_t buflen, int *errnop);`
  - `userdb_getsgnam` (function, line 26) `enum nss_status userdb_getsgnam(const char *name, struct sgrp *sgrp, char *buffer, size_t buflen, int *errnop);`
- Depends on: `src/shared/shared-forward.h`, `src/shared/userdb.h`
- Imported by: `src/nss-systemd/nss-systemd.c`, `src/nss-systemd/userdb-glue.c`
