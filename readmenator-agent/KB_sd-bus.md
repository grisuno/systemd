# Subsystem: sd-bus

## src/libsystemd/sd-bus/bus-common-errors.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/libsystemd/sd-bus/bus-common-errors.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BUS_ERROR_NO_SUCH_UNIT` (macro, line 5)
  - `BUS_ERROR_NO_SUCH_PROCESS` (macro, line 7)
  - `BUS_ERROR_NO_UNIT_FOR_PID` (macro, line 8)
  - `BUS_ERROR_NO_UNIT_FOR_INVOCATION_ID` (macro, line 9)
  - `BUS_ERROR_UNIT_EXISTS` (macro, line 10)
  - `BUS_ERROR_LOAD_FAILED` (macro, line 11)
  - `BUS_ERROR_BAD_UNIT_SETTING` (macro, line 12)
  - `BUS_ERROR_JOB_FAILED` (macro, line 13)
  - `BUS_ERROR_NO_SUCH_JOB` (macro, line 14)
  - `BUS_ERROR_NOT_SUBSCRIBED` (macro, line 15)
  - `BUS_ERROR_ALREADY_SUBSCRIBED` (macro, line 16)
  - `BUS_ERROR_ONLY_BY_DEPENDENCY` (macro, line 17)
  - `BUS_ERROR_TRANSACTION_JOBS_CONFLICTING` (macro, line 18)
  - `BUS_ERROR_TRANSACTION_ORDER_IS_CYCLIC` (macro, line 19)
  - `BUS_ERROR_TRANSACTION_IS_DESTRUCTIVE` (macro, line 20)
  - `BUS_ERROR_UNIT_MASKED` (macro, line 21)
  - `BUS_ERROR_UNIT_GENERATED` (macro, line 22)
  - `BUS_ERROR_UNIT_LINKED` (macro, line 23)
  - `BUS_ERROR_UNIT_BAD_PATH` (macro, line 24)
  - `BUS_ERROR_JOB_TYPE_NOT_APPLICABLE` (macro, line 25)
  - `BUS_ERROR_CONCURRENCY_LIMIT_REACHED` (macro, line 26)
  - `BUS_ERROR_NO_ISOLATION` (macro, line 27)
  - `BUS_ERROR_SHUTTING_DOWN` (macro, line 28)
  - `BUS_ERROR_SCOPE_NOT_RUNNING` (macro, line 29)
  - `BUS_ERROR_NO_SUCH_DYNAMIC_USER` (macro, line 30)
  - `BUS_ERROR_NOT_REFERENCED` (macro, line 31)
  - `BUS_ERROR_NOTHING_TO_CLEAN` (macro, line 32)
  - `BUS_ERROR_UNIT_BUSY` (macro, line 33)
  - `BUS_ERROR_UNIT_INACTIVE` (macro, line 34)
  - `BUS_ERROR_FREEZE_CANCELLED` (macro, line 35)
  - `BUS_ERROR_FILE_DESCRIPTOR_STORE_DISABLED` (macro, line 36)
  - `BUS_ERROR_FROZEN_BY_PARENT` (macro, line 38)
  - `BUS_ERROR_NO_SUCH_MACHINE` (macro, line 39)
  - `BUS_ERROR_NO_SUCH_IMAGE` (macro, line 41)
  - `BUS_ERROR_NO_MACHINE_FOR_PID` (macro, line 42)
  - `BUS_ERROR_MACHINE_EXISTS` (macro, line 43)
  - `BUS_ERROR_NO_PRIVATE_NETWORKING` (macro, line 44)
  - `BUS_ERROR_NO_SUCH_USER_MAPPING` (macro, line 45)
  - `BUS_ERROR_NO_SUCH_GROUP_MAPPING` (macro, line 46)
  - `BUS_ERROR_NO_SUCH_PORTABLE_IMAGE` (macro, line 47)
  - `BUS_ERROR_BAD_PORTABLE_IMAGE_TYPE` (macro, line 49)
  - `BUS_ERROR_NO_SUCH_SESSION` (macro, line 50)
  - `BUS_ERROR_NO_SESSION_FOR_PID` (macro, line 52)
  - `BUS_ERROR_NO_SUCH_USER` (macro, line 53)
  - `BUS_ERROR_NO_USER_FOR_PID` (macro, line 54)
  - `BUS_ERROR_NO_SUCH_SEAT` (macro, line 55)
  - `BUS_ERROR_SESSION_NOT_ON_SEAT` (macro, line 56)
  - `BUS_ERROR_NOT_IN_CONTROL` (macro, line 57)
  - `BUS_ERROR_DEVICE_IS_TAKEN` (macro, line 58)
  - `BUS_ERROR_DEVICE_NOT_TAKEN` (macro, line 59)
  - `BUS_ERROR_OPERATION_IN_PROGRESS` (macro, line 60)
  - `BUS_ERROR_SLEEP_VERB_NOT_SUPPORTED` (macro, line 61)
  - `BUS_ERROR_SESSION_BUSY` (macro, line 62)
  - `BUS_ERROR_NOT_YOUR_DEVICE` (macro, line 63)
  - `BUS_ERROR_DESIGNATED_MAINTENANCE_TIME_NOT_SCHEDULED` (macro, line 64)
  - `BUS_ERROR_BLOCKED_BY_INHIBITOR_LOCK` (macro, line 66)
  - `BUS_ERROR_AUTOMATIC_TIME_SYNC_ENABLED` (macro, line 67)
  - `BUS_ERROR_NO_NTP_SUPPORT` (macro, line 69)
  - `BUS_ERROR_NO_NAME_SERVERS` (macro, line 70)
  - `BUS_ERROR_INVALID_REPLY` (macro, line 72)
  - `BUS_ERROR_NO_SUCH_RR` (macro, line 73)
  - `BUS_ERROR_CNAME_LOOP` (macro, line 74)
  - `BUS_ERROR_ABORTED` (macro, line 75)
  - `BUS_ERROR_NO_SUCH_SERVICE` (macro, line 76)
  - `BUS_ERROR_INCONSISTENT_SERVICE_RECORDS` (macro, line 77)
  - `BUS_ERROR_DNSSEC_FAILED` (macro, line 78)
  - `BUS_ERROR_NO_TRUST_ANCHOR` (macro, line 79)
  - `BUS_ERROR_RR_TYPE_UNSUPPORTED` (macro, line 80)
  - `BUS_ERROR_NO_SUCH_LINK` (macro, line 81)
  - `BUS_ERROR_LINK_BUSY` (macro, line 82)
  - `BUS_ERROR_NETWORK_DOWN` (macro, line 83)
  - `BUS_ERROR_NO_SOURCE` (macro, line 84)
  - `BUS_ERROR_STUB_LOOP` (macro, line 85)
  - `BUS_ERROR_NO_SUCH_DNSSD_SERVICE` (macro, line 86)
  - `BUS_ERROR_DNSSD_SERVICE_EXISTS` (macro, line 87)
  - `BUS_ERROR_NO_SUCH_DELEGATE` (macro, line 88)
  - `_BUS_ERROR_DNS` (macro, line 89)
  - `BUS_ERROR_DNS_FORMERR` (macro, line 91)
  - `BUS_ERROR_DNS_SERVFAIL` (macro, line 92)
  - `BUS_ERROR_DNS_NXDOMAIN` (macro, line 93)
  - `BUS_ERROR_DNS_NOTIMP` (macro, line 94)
  - `BUS_ERROR_DNS_REFUSED` (macro, line 95)
  - `BUS_ERROR_DNS_YXDOMAIN` (macro, line 96)
  - `BUS_ERROR_DNS_YRRSET` (macro, line 97)
  - `BUS_ERROR_DNS_NXRRSET` (macro, line 98)
  - `BUS_ERROR_DNS_NOTAUTH` (macro, line 99)
  - `BUS_ERROR_DNS_NOTZONE` (macro, line 100)
  - `BUS_ERROR_DNS_BADVERS` (macro, line 101)
  - `BUS_ERROR_DNS_BADKEY` (macro, line 102)
  - `BUS_ERROR_DNS_BADTIME` (macro, line 103)
  - `BUS_ERROR_DNS_BADMODE` (macro, line 104)
  - `BUS_ERROR_DNS_BADNAME` (macro, line 105)
  - `BUS_ERROR_DNS_BADALG` (macro, line 106)
  - `BUS_ERROR_DNS_BADTRUNC` (macro, line 107)
  - `BUS_ERROR_DNS_BADCOOKIE` (macro, line 108)
  - `BUS_ERROR_NO_SUCH_TRANSFER` (macro, line 109)
  - `BUS_ERROR_TRANSFER_IN_PROGRESS` (macro, line 111)
  - `BUS_ERROR_NO_PRODUCT_UUID` (macro, line 112)
  - `BUS_ERROR_NO_HARDWARE_SERIAL` (macro, line 114)
  - `BUS_ERROR_FIELD_NOT_SET` (macro, line 115)
  - `BUS_ERROR_FILE_IS_PROTECTED` (macro, line 116)
  - `BUS_ERROR_READ_ONLY_FILESYSTEM` (macro, line 117)
  - `BUS_ERROR_SPEED_METER_INACTIVE` (macro, line 118)
  - `BUS_ERROR_UNMANAGED_INTERFACE` (macro, line 120)
  - `BUS_ERROR_NETWORK_ALREADY_RELOADING` (macro, line 121)
  - `BUS_ERROR_NO_SUCH_HOME` (macro, line 122)
  - `BUS_ERROR_UID_IN_USE` (macro, line 124)
  - `BUS_ERROR_USER_NAME_EXISTS` (macro, line 125)
  - `BUS_ERROR_HOME_EXISTS` (macro, line 126)
  - `BUS_ERROR_HOME_ALREADY_ACTIVE` (macro, line 127)
  - `BUS_ERROR_HOME_ALREADY_FIXATED` (macro, line 128)
  - `BUS_ERROR_HOME_UNFIXATED` (macro, line 129)
  - `BUS_ERROR_HOME_NOT_ACTIVE` (macro, line 130)
  - `BUS_ERROR_HOME_ABSENT` (macro, line 131)
  - `BUS_ERROR_HOME_BUSY` (macro, line 132)
  - `BUS_ERROR_BAD_PASSWORD` (macro, line 133)
  - `BUS_ERROR_BAD_RECOVERY_KEY` (macro, line 134)
  - `BUS_ERROR_LOW_PASSWORD_QUALITY` (macro, line 135)
  - `BUS_ERROR_BAD_PASSWORD_AND_NO_TOKEN` (macro, line 136)
  - `BUS_ERROR_TOKEN_PIN_NEEDED` (macro, line 137)
  - `BUS_ERROR_TOKEN_PROTECTED_AUTHENTICATION_PATH_NEEDED` (macro, line 138)
  - `BUS_ERROR_TOKEN_USER_PRESENCE_NEEDED` (macro, line 140)
  - `BUS_ERROR_TOKEN_USER_VERIFICATION_NEEDED` (macro, line 141)
  - `BUS_ERROR_TOKEN_ACTION_TIMEOUT` (macro, line 143)
  - `BUS_ERROR_TOKEN_PIN_LOCKED` (macro, line 144)
  - `BUS_ERROR_TOKEN_BAD_PIN` (macro, line 145)
  - `BUS_ERROR_TOKEN_BAD_PIN_FEW_TRIES_LEFT` (macro, line 146)
  - `BUS_ERROR_TOKEN_BAD_PIN_ONE_TRY_LEFT` (macro, line 147)
  - `BUS_ERROR_BAD_SIGNATURE` (macro, line 148)
  - `BUS_ERROR_HOME_RECORD_MISMATCH` (macro, line 149)
  - `BUS_ERROR_HOME_RECORD_DOWNGRADE` (macro, line 150)
  - `BUS_ERROR_HOME_RECORD_SIGNED` (macro, line 151)
  - `BUS_ERROR_BAD_HOME_SIZE` (macro, line 152)
  - `BUS_ERROR_NO_PRIVATE_KEY` (macro, line 153)
  - `BUS_ERROR_HOME_LOCKED` (macro, line 154)
  - `BUS_ERROR_HOME_NOT_LOCKED` (macro, line 155)
  - `BUS_ERROR_NO_DISK_SPACE` (macro, line 156)
  - `BUS_ERROR_TOO_MANY_OPERATIONS` (macro, line 157)
  - `BUS_ERROR_AUTHENTICATION_LIMIT_HIT` (macro, line 158)
  - `BUS_ERROR_HOME_CANT_AUTHENTICATE` (macro, line 159)
  - `BUS_ERROR_HOME_IN_USE` (macro, line 160)
  - `BUS_ERROR_REBALANCE_NOT_NEEDED` (macro, line 161)
  - `BUS_ERROR_HOME_NOT_REFERENCED` (macro, line 162)
  - `BUS_ERROR_NO_SUCH_KEY` (macro, line 163)
  - `BUS_ERROR_UNRECOGNIZED_HOME_FORMAT` (macro, line 164)
  - `BUS_ERROR_NO_UPDATE_CANDIDATE` (macro, line 165)

## src/libsystemd/sd-bus/bus-container.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `container_get_leader` (function, line 20) `int container_get_leader(RuntimeScope scope, const char *machine, pid_t *ret)`
  - `bus_container_connect_namespace` (function, line 69) `static int bus_container_connect_namespace(sd_bus *b, int pidnsfd, int mntnsfd, int usernsfd, int...`
  - `bus_container_connect_socket` (function, line 97) `int bus_container_connect_socket(sd_bus *b)`

## src/libsystemd/sd-bus/bus-container.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-control.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_get_unique_name` (function, line 17) `_public_ int sd_bus_get_unique_name(sd_bus *bus, const char **unique)`
  - `validate_request_name_parameters` (function, line 36) `static int validate_request_name_parameters(
                sd_bus *bus,
                const c...`
  - `sd_bus_request_name` (function, line 74) `_public_ int sd_bus_request_name(
                sd_bus *bus,
                const char *name,
...`
  - `default_request_name_handler` (function, line 128) `static int default_request_name_handler(
                sd_bus_message *m,
                void ...`
  - `sd_bus_request_name_async` (function, line 179) `_public_ int sd_bus_request_name_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `validate_release_name_parameters` (function, line 213) `static int validate_release_name_parameters(
                sd_bus *bus,
                const c...`
  - `sd_bus_release_name` (function, line 236) `_public_ int sd_bus_release_name(
                sd_bus *bus,
                const char *name)`
  - `default_release_name_handler` (function, line 285) `static int default_release_name_handler(
                sd_bus_message *m,
                void ...`
  - `sd_bus_release_name_async` (function, line 329) `_public_ int sd_bus_release_name_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `sd_bus_list_names` (function, line 360) `_public_ int sd_bus_list_names(sd_bus *bus, char ***ret_acquired, char ***ret_activatable)`
  - `sd_bus_get_name_creds` (function, line 422) `_public_ int sd_bus_get_name_creds(
                sd_bus *bus,
                const char *name...`
  - `parse_sockaddr_string` (function, line 796) `static int parse_sockaddr_string(const char *t, char **ret_comm, char **ret_description)`
  - `sd_bus_get_owner_creds` (function, line 838) `_public_ int sd_bus_get_owner_creds(sd_bus *bus, uint64_t mask, sd_bus_creds **ret)`
  - `bus_add_match_internal` (function, line 964) `int bus_add_match_internal(
                sd_bus *bus,
                const char *match,
     ...`
  - `bus_add_match_internal_async` (function, line 1011) `int bus_add_match_internal_async(
                sd_bus *bus,
                sd_bus_slot **ret_...`
  - `bus_remove_match_internal` (function, line 1053) `int bus_remove_match_internal(
                sd_bus *bus,
                const char *match)`
  - `sd_bus_get_name_machine_id` (function, line 1082) `_public_ int sd_bus_get_name_machine_id(sd_bus *bus, const char *name, sd_id128_t *ret)`
  - `append_eavesdrop` (macro, line 959)

## src/libsystemd/sd-bus/bus-control.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-convenience.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_message_send` (function, line 12) `_public_ int sd_bus_message_send(sd_bus_message *m)`
  - `sd_bus_emit_signal_tov` (function, line 20) `_public_ int sd_bus_emit_signal_tov(
                sd_bus *bus,
                const char *des...`
  - `sd_bus_emit_signal_to` (function, line 51) `_public_ int sd_bus_emit_signal_to(
                sd_bus *bus,
                const char *dest...`
  - `sd_bus_emit_signalv` (function, line 69) `_public_ int sd_bus_emit_signalv(
                sd_bus *bus,
                const char *path,
...`
  - `sd_bus_emit_signal` (function, line 79) `_public_ int sd_bus_emit_signal(
                sd_bus *bus,
                const char *path,
 ...`
  - `sd_bus_call_method_asyncv` (function, line 96) `_public_ int sd_bus_call_method_asyncv(
                sd_bus *bus,
                sd_bus_slot ...`
  - `sd_bus_call_method_async` (function, line 130) `_public_ int sd_bus_call_method_async(
                sd_bus *bus,
                sd_bus_slot *...`
  - `sd_bus_call_methodv` (function, line 151) `_public_ int sd_bus_call_methodv(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_call_method` (function, line 189) `_public_ int sd_bus_call_method(
                sd_bus *bus,
                const char *destina...`
  - `sd_bus_reply_method_returnv` (function, line 209) `_public_ int sd_bus_reply_method_returnv(
                sd_bus_message *call,
                c...`
  - `sd_bus_reply_method_return` (function, line 242) `_public_ int sd_bus_reply_method_return(
                sd_bus_message *call,
                co...`
  - `sd_bus_reply_method_error` (function, line 256) `_public_ int sd_bus_reply_method_error(
                sd_bus_message *call,
                con...`
  - `sd_bus_reply_method_errorfv` (function, line 283) `_public_ int sd_bus_reply_method_errorfv(
                sd_bus_message *call,
                c...`
  - `sd_bus_reply_method_errorf` (function, line 308) `_public_ int sd_bus_reply_method_errorf(
                sd_bus_message *call,
                co...`
  - `sd_bus_reply_method_errno` (function, line 324) `_public_ int sd_bus_reply_method_errno(
                sd_bus_message *call,
                int...`
  - `sd_bus_reply_method_errnofv` (function, line 351) `_public_ int sd_bus_reply_method_errnofv(
                sd_bus_message *call,
                i...`
  - `sd_bus_reply_method_errnof` (function, line 376) `_public_ int sd_bus_reply_method_errnof(
                sd_bus_message *call,
                in...`
  - `sd_bus_get_property` (function, line 392) `_public_ int sd_bus_get_property(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_get_property_trivial` (function, line 436) `_public_ int sd_bus_get_property_trivial(
                sd_bus *bus,
                const char...`
  - `sd_bus_get_property_string` (function, line 480) `_public_ int sd_bus_get_property_string(
                sd_bus *bus,
                const char ...`
  - `sd_bus_get_property_strv` (function, line 531) `_public_ int sd_bus_get_property_strv(
                sd_bus *bus,
                const char *d...`
  - `sd_bus_set_propertyv` (function, line 573) `_public_ int sd_bus_set_propertyv(
                sd_bus *bus,
                const char *desti...`
  - `sd_bus_set_property` (function, line 623) `_public_ int sd_bus_set_property(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_query_sender_creds` (function, line 642) `_public_ int sd_bus_query_sender_creds(sd_bus_message *m, uint64_t mask, sd_bus_creds **ret)`
  - `sd_bus_query_sender_privilege` (function, line 674) `_public_ int sd_bus_query_sender_privilege(sd_bus_message *m, int capability)`
  - `strjoina` (function, line 746) `strjoina(                                               \
                "type='signal'",       ...`
  - `sd_bus_match_signal_async` (function, line 786) `_public_ int sd_bus_match_signal_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `make_expression` (macro, line 744)

## src/libsystemd/sd-bus/bus-creds.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_creds_done` (function, line 34) `void bus_creds_done(sd_bus_creds *c)`
  - `sd_bus_creds_ref` (function, line 61) `_public_ sd_bus_creds* sd_bus_creds_ref(sd_bus_creds *c)`
  - `sd_bus_creds_unref` (function, line 81) `_public_ sd_bus_creds* sd_bus_creds_unref(sd_bus_creds *c)`
  - `sd_bus_creds_get_mask` (function, line 120) `_public_ uint64_t sd_bus_creds_get_mask(const sd_bus_creds *c)`
  - `sd_bus_creds_get_augmented_mask` (function, line 126) `_public_ uint64_t sd_bus_creds_get_augmented_mask(const sd_bus_creds *c)`
  - `bus_creds_new` (function, line 132) `sd_bus_creds* bus_creds_new(void)`
  - `bus_creds_new_from_pidref` (function, line 148) `static int bus_creds_new_from_pidref(sd_bus_creds **ret, PidRef *pidref, uint64_t mask)`
  - `sd_bus_creds_new_from_pid` (function, line 171) `_public_ int sd_bus_creds_new_from_pid(sd_bus_creds **ret, pid_t pid, uint64_t mask)`
  - `sd_bus_creds_new_from_pidfd` (function, line 186) `_public_ int sd_bus_creds_new_from_pidfd(sd_bus_creds **ret, int pidfd, uint64_t mask)`
  - `sd_bus_creds_get_uid` (function, line 201) `_public_ int sd_bus_creds_get_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_euid` (function, line 212) `_public_ int sd_bus_creds_get_euid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_suid` (function, line 223) `_public_ int sd_bus_creds_get_suid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_fsuid` (function, line 234) `_public_ int sd_bus_creds_get_fsuid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_gid` (function, line 245) `_public_ int sd_bus_creds_get_gid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_egid` (function, line 256) `_public_ int sd_bus_creds_get_egid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_sgid` (function, line 267) `_public_ int sd_bus_creds_get_sgid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_fsgid` (function, line 278) `_public_ int sd_bus_creds_get_fsgid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_supplementary_gids` (function, line 289) `_public_ int sd_bus_creds_get_supplementary_gids(sd_bus_creds *c, const gid_t **ret)`
  - `sd_bus_creds_get_pid` (function, line 300) `_public_ int sd_bus_creds_get_pid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_pidfd_dup` (function, line 312) `_public_ int sd_bus_creds_get_pidfd_dup(sd_bus_creds *c, int *ret)`
  - `sd_bus_creds_get_ppid` (function, line 329) `_public_ int sd_bus_creds_get_ppid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_tid` (function, line 346) `_public_ int sd_bus_creds_get_tid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_selinux_context` (function, line 358) `_public_ int sd_bus_creds_get_selinux_context(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_comm` (function, line 369) `_public_ int sd_bus_creds_get_comm(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_tid_comm` (function, line 381) `_public_ int sd_bus_creds_get_tid_comm(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_exe` (function, line 393) `_public_ int sd_bus_creds_get_exe(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_cgroup` (function, line 407) `_public_ int sd_bus_creds_get_cgroup(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_unit` (function, line 419) `_public_ int sd_bus_creds_get_unit(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_user_unit` (function, line 446) `_public_ int sd_bus_creds_get_user_unit(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_slice` (function, line 473) `_public_ int sd_bus_creds_get_slice(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_user_slice` (function, line 500) `_public_ int sd_bus_creds_get_user_slice(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_session` (function, line 527) `_public_ int sd_bus_creds_get_session(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_owner_uid` (function, line 554) `_public_ int sd_bus_creds_get_owner_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_cmdline` (function, line 573) `_public_ int sd_bus_creds_get_cmdline(sd_bus_creds *c, char ***ret)`
  - `sd_bus_creds_get_audit_session_id` (function, line 593) `_public_ int sd_bus_creds_get_audit_session_id(sd_bus_creds *c, uint32_t *ret)`
  - `sd_bus_creds_get_audit_login_uid` (function, line 607) `_public_ int sd_bus_creds_get_audit_login_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_tty` (function, line 621) `_public_ int sd_bus_creds_get_tty(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_unique_name` (function, line 635) `_public_ int sd_bus_creds_get_unique_name(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_well_known_names` (function, line 646) `_public_ int sd_bus_creds_get_well_known_names(sd_bus_creds *c, char ***ret)`
  - `sd_bus_creds_get_description` (function, line 679) `_public_ int sd_bus_creds_get_description(sd_bus_creds *c, const char **ret)`
  - `has_cap` (function, line 698) `static int has_cap(sd_bus_creds *c, size_t offset, int capability)`
  - `sd_bus_creds_has_effective_cap` (function, line 717) `_public_ int sd_bus_creds_has_effective_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_permitted_cap` (function, line 727) `_public_ int sd_bus_creds_has_permitted_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_inheritable_cap` (function, line 737) `_public_ int sd_bus_creds_has_inheritable_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_bounding_cap` (function, line 747) `_public_ int sd_bus_creds_has_bounding_cap(sd_bus_creds *c, int capability)`
  - `parse_caps` (function, line 757) `static int parse_caps(sd_bus_creds *c, unsigned offset, const char *p)`
  - `bus_creds_add_more` (function, line 798) `int bus_creds_add_more(sd_bus_creds *c, uint64_t mask, PidRef *pidref, pid_t tid)`

## src/libsystemd/sd-bus/bus-creds.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_bus_creds` (struct, line 6)
  - `SD_BUS_CREDS_INIT_FIELDS` (macro, line 64)

## src/libsystemd/sd-bus/bus-dump-json.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_transform_array_or_struct` (function, line 13) `static int json_transform_array_or_struct(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_variant` (function, line 45) `static int json_transform_variant(sd_bus_message *m, const char *contents, sd_json_variant **ret)`
  - `json_transform_dict_array` (function, line 63) `static int json_transform_dict_array(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_one` (function, line 116) `static int json_transform_one(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_message` (function, line 275) `static int json_transform_message(sd_bus_message *m, const char *type, sd_json_variant **ret)`
  - `sd_bus_message_dump_json` (function, line 293) `_public_ int sd_bus_message_dump_json(sd_bus_message *m, uint64_t flags, sd_json_variant **ret)`

## src/libsystemd/sd-bus/bus-dump.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `indent` (function, line 21) `static char* indent(unsigned level, uint64_t flags)`
  - `sd_bus_message_dump` (function, line 39) `_public_ int sd_bus_message_dump(sd_bus_message *m, FILE *f, uint64_t flags)`
  - `dump_capabilities` (function, line 271) `static void dump_capabilities(
                sd_bus_creds *c,
                FILE *f,
        ...`
  - `bus_creds_dump` (function, line 321) `int bus_creds_dump(sd_bus_creds *c, FILE *f, bool terse)`
  - `STRV_FOREACH` (function, line 411) `STRV_FOREACH(i, cmdline)`
  - `STRV_FOREACH` (function, line 475) `STRV_FOREACH(i, well_known)`
  - `pcapng_optlen` (function, line 495) `static uint16_t pcapng_optlen(size_t len)`
  - `pcapng_putopt` (function, line 499) `static void pcapng_putopt(FILE *f, uint16_t code, const void *data, size_t len)`
  - `pcapng_section_header` (function, line 521) `static void pcapng_section_header(FILE *f, const char *os, const char *app)`
  - `pcapng_interface_header` (function, line 555) `static void pcapng_interface_header(FILE *f, size_t snaplen)`
  - `bus_pcap_header` (function, line 574) `int bus_pcap_header(size_t snaplen, const char *os, const char *info, FILE *f)`
  - `bus_message_pcap_frame` (function, line 583) `int bus_message_pcap_frame(sd_bus_message *m, size_t snaplen, FILE *f)`
  - `MESSAGE_FOREACH_PART` (function, line 627) `MESSAGE_FOREACH_PART(part, i, m)`

## src/libsystemd/sd-bus/bus-dump.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-error.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_error_name_to_errno` (function, line 57) `static int bus_error_name_to_errno(const char *name)`
  - `errno_to_bus_error_const` (function, line 106) `static sd_bus_error errno_to_bus_error_const(int error)`
  - `errno_to_bus_error_name_new` (function, line 163) `static int errno_to_bus_error_name_new(int error, char **ret)`
  - `bus_error_is_dirty` (function, line 183) `bool bus_error_is_dirty(sd_bus_error *e)`
  - `sd_bus_error_free` (function, line 190) `_public_ void sd_bus_error_free(sd_bus_error *e)`
  - `sd_bus_error_set` (function, line 202) `_public_ int sd_bus_error_set(sd_bus_error *e, const char *name, const char *message)`
  - `sd_bus_error_setfv` (function, line 228) `_public_ int sd_bus_error_setfv(sd_bus_error *e, const char *name, const char *format, va_list ap)`
  - `sd_bus_error_setf` (function, line 261) `_public_ int sd_bus_error_setf(sd_bus_error *e, const char *name, const char *format, ...)`
  - `sd_bus_error_copy` (function, line 282) `_public_ int sd_bus_error_copy(sd_bus_error *dest, const sd_bus_error *e)`
  - `sd_bus_error_move` (function, line 316) `_public_ int sd_bus_error_move(sd_bus_error *dest, sd_bus_error *e)`
  - `sd_bus_error_set_const` (function, line 338) `_public_ int sd_bus_error_set_const(sd_bus_error *e, const char *name, const char *message)`
  - `sd_bus_error_is_set` (function, line 352) `_public_ int sd_bus_error_is_set(const sd_bus_error *e)`
  - `sd_bus_error_has_name` (function, line 359) `_public_ int sd_bus_error_has_name(const sd_bus_error *e, const char *name)`
  - `sd_bus_error_has_names_sentinel` (function, line 366) `_public_ int sd_bus_error_has_names_sentinel(const sd_bus_error *e, ...)`
  - `sd_bus_error_get_errno` (function, line 381) `_public_ int sd_bus_error_get_errno(const sd_bus_error *e)`
  - `bus_error_strerror` (function, line 388) `static void bus_error_strerror(sd_bus_error *e, int error)`
  - `sd_bus_error_set_errno` (function, line 457) `_public_ int sd_bus_error_set_errno(sd_bus_error *e, int error)`
  - `sd_bus_error_set_errnofv` (function, line 492) `_public_ int sd_bus_error_set_errnofv(sd_bus_error *e, int error, const char *format, va_list ap)`
  - `sd_bus_error_set_errnof` (function, line 553) `_public_ int sd_bus_error_set_errnof(sd_bus_error *e, int error, const char *format, ...)`
  - `_bus_error_message` (function, line 579) `const char* _bus_error_message(const sd_bus_error *e, int error, char buf[static ERRNO_BUF_LEN])`
  - `map_ok` (function, line 591) `static bool map_ok(const sd_bus_error_map *map)`
  - `sd_bus_error_add_map` (function, line 598) `_public_ int sd_bus_error_add_map(const sd_bus_error_map *map)`

## src/libsystemd/sd-bus/bus-error.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_error_message` (macro, line 16)
  - `BUS_ERROR_OOM` (macro, line 17)
  - `BUS_ERROR_FAILED` (macro, line 19)
  - `BUS_ERROR_MAP_ELF_REGISTER` (macro, line 36)
  - `BUS_ERROR_MAP_ELF_USE` (macro, line 43)
  - `BUS_ERROR_MAP_END_MARKER` (macro, line 51)

## src/libsystemd/sd-bus/bus-forward.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-internal.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `object_path_is_valid` (function, line 13) `bool object_path_is_valid(const char *p)`
  - `object_path_startswith` (function, line 51) `char* object_path_startswith(const char *a, const char *b)`
  - `interface_name_is_valid` (function, line 74) `bool interface_name_is_valid(const char *p)`
  - `service_name_is_valid` (function, line 118) `bool service_name_is_valid(const char *p)`
  - `member_name_is_valid` (function, line 159) `bool member_name_is_valid(const char *p)`
  - `complex_pattern_check` (function, line 195) `static bool complex_pattern_check(char c, const char *a, const char *b)`
  - `namespace_complex_pattern` (function, line 216) `bool namespace_complex_pattern(const char *pattern, const char *value)`
  - `path_complex_pattern` (function, line 220) `bool path_complex_pattern(const char *pattern, const char *value)`
  - `simple_pattern_check` (function, line 235) `static bool simple_pattern_check(char c, const char *a, const char *b)`
  - `namespace_simple_pattern` (function, line 256) `bool namespace_simple_pattern(const char *pattern, const char *value)`
  - `path_simple_pattern` (function, line 260) `bool path_simple_pattern(const char *pattern, const char *value)`
  - `bus_message_type_from_string` (function, line 264) `int bus_message_type_from_string(const char *s, uint8_t *u)`
  - `bus_message_type_to_string` (function, line 279) `const char* bus_message_type_to_string(uint8_t u)`
  - `bus_address_escape` (function, line 292) `char* bus_address_escape(const char *v)`
  - `bus_maybe_reply_error` (function, line 317) `int bus_maybe_reply_error(sd_bus_message *m, int r, const sd_bus_error *e)`

## src/libsystemd/sd-bus/bus-internal.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusReplyCallback` (struct, line 20)
  - `BusFilterCallback` (struct, line 27)
  - `BusNode` (struct, line 35)
  - `BusNodeCallback` (struct, line 47)
  - `BusNodeEnumerator` (struct, line 58)
  - `BusNodeObjectManager` (struct, line 68)
  - `BusNodeVTable` (struct, line 74)
  - `BusVTableMember` (struct, line 87)
  - `sd_bus_slot` (struct, line 107)
  - `sd_bus` (struct, line 162)
  - `BUS_IS_OPEN` (function, line 151) `static inline bool BUS_IS_OPEN(BusState state)`
  - `DEFAULT_SYSTEM_BUS_ADDRESS` (macro, line 17)
  - `DEFAULT_USER_BUS_ADDRESS_FMT` (macro, line 18)
  - `BUS_DEFAULT_TIMEOUT` (macro, line 314)
  - `BUS_AUTH_TIMEOUT` (macro, line 318)
  - `BUS_WQUEUE_MAX` (macro, line 319)
  - `BUS_RQUEUE_MAX` (macro, line 321)
  - `BUS_MESSAGE_SIZE_MAX` (macro, line 322)
  - `BUS_AUTH_SIZE_MAX` (macro, line 324)
  - `BUS_PATH_SIZE_MAX` (macro, line 328)
  - `BUS_CONTAINER_DEPTH` (macro, line 329)
  - `BUS_ARRAY_MAX_SIZE` (macro, line 333)
  - `BUS_FDS_MAX` (macro, line 334)
  - `BUS_EXEC_ARGV_MAX` (macro, line 336)
  - `error_name_is_valid` (macro, line 354)
  - `OBJECT_PATH_FOREACH_PREFIX` (macro, line 386)
  - `BUS_DONT_DESTROY` (macro, line 394)
  - `bus_assert_return` (macro, line 403)

## src/libsystemd/sd-bus/bus-introspect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `introspect_begin` (function, line 71) `int introspect_begin(BusIntrospect *i, bool trusted)`
  - `introspect_write_default_interfaces` (function, line 90) `int introspect_write_default_interfaces(BusIntrospect *i, bool object_manager)`
  - `set_interface_name` (function, line 104) `static int set_interface_name(BusIntrospect *i, const char *interface_name)`
  - `introspect_write_child_nodes` (function, line 120) `int introspect_write_child_nodes(BusIntrospect *i, OrderedSet *s, const char *prefix)`
  - `introspect_write_flags` (function, line 142) `static void introspect_write_flags(BusIntrospect *i, int type, uint64_t flags)`
  - `introspect_write_arguments` (function, line 173) `static int introspect_write_arguments(BusIntrospect *i, const char *signature, const char **names...`
  - `introspect_write_interface` (function, line 204) `int introspect_write_interface(
                BusIntrospect *i,
                const char *int...`
  - `introspect_finish` (function, line 272) `int introspect_finish(BusIntrospect *i, char **ret)`
  - `introspect_done` (function, line 283) `void introspect_done(BusIntrospect *i)`
  - `BUS_INTROSPECT_DOCTYPE` (macro, line 14)
  - `BUS_INTROSPECT_INTERFACE_PEER` (macro, line 18)
  - `BUS_INTROSPECT_INTERFACE_INTROSPECTABLE` (macro, line 26)
  - `BUS_INTROSPECT_INTERFACE_PROPERTIES` (macro, line 33)
  - `BUS_INTROSPECT_INTERFACE_OBJECT_MANAGER` (macro, line 56)

## src/libsystemd/sd-bus/bus-introspect.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusIntrospect` (struct, line 7)

## src/libsystemd/sd-bus/bus-kernel.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `close_and_munmap` (function, line 9) `void close_and_munmap(int fd, void *address, size_t size)`
  - `bus_flush_memfd` (function, line 19) `void bus_flush_memfd(sd_bus *b)`

## src/libsystemd/sd-bus/bus-kernel.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memfd_cache` (struct, line 16)
  - `MEMFD_CACHE_MAX` (macro, line 5)
  - `MEMFD_CACHE_ITEM_SIZE_MAX` (macro, line 10)
  - `MEMFD_MIN_SIZE` (macro, line 14)

## src/libsystemd/sd-bus/bus-match.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BUS_MATCH_IS_COMPARE` (function, line 52) `static bool BUS_MATCH_IS_COMPARE(BusMatchNodeType t)`
  - `BUS_MATCH_CAN_HASH` (function, line 56) `static bool BUS_MATCH_CAN_HASH(BusMatchNodeType t)`
  - `bus_match_node_free` (function, line 62) `static void bus_match_node_free(BusMatchNode *node)`
  - `bus_match_node_maybe_free` (function, line 104) `static bool bus_match_node_maybe_free(BusMatchNode *node)`
  - `value_node_test` (function, line 120) `static bool value_node_test(
                BusMatchNode *node,
                BusMatchNodeType...`
  - `value_node_same` (function, line 204) `static bool value_node_same(
                BusMatchNode *node,
                BusMatchNodeType...`
  - `bus_match_run` (function, line 239) `int bus_match_run(
                sd_bus *bus,
                BusMatchNode *node,
             ...`
  - `STRV_FOREACH` (function, line 388) `STRV_FOREACH(i, test_strv)`
  - `bus_match_add_compare_value` (function, line 428) `static int bus_match_add_compare_value(
                BusMatchNode *where,
                BusM...`
  - `bus_match_add_leaf` (function, line 540) `static int bus_match_add_leaf(
                BusMatchNode *where,
                BusMatchCallb...`
  - `bus_match_node_type_from_string` (function, line 568) `BusMatchNodeType bus_match_node_type_from_string(const char *k, size_t n)`
  - `match_component_compare` (function, line 693) `static int match_component_compare(const BusMatchComponent *a, const BusMatchComponent *b)`
  - `bus_match_parse_free` (function, line 697) `void bus_match_parse_free(BusMatchComponent *components, size_t n_components)`
  - `bus_match_parse` (function, line 704) `int bus_match_parse(
                const char *match,
                BusMatchComponent **ret_c...`
  - `bus_match_to_string` (function, line 827) `char* bus_match_to_string(BusMatchComponent *components, size_t n_components)`
  - `bus_match_add` (function, line 867) `int bus_match_add(
                BusMatchNode *root,
                BusMatchComponent *compone...`
  - `bus_match_remove` (function, line 891) `int bus_match_remove(
                BusMatchNode *root,
                BusMatchCallback *callb...`
  - `bus_match_free` (function, line 924) `void bus_match_free(BusMatchNode *node)`
  - `bus_match_node_type_to_string` (function, line 945) `const char* bus_match_node_type_to_string(BusMatchNodeType t, char buf[], size_t l)`
  - `bus_match_dump` (function, line 995) `void bus_match_dump(FILE *out, BusMatchNode *node, unsigned level)`
  - `bus_match_get_scope` (function, line 1026) `BusMatchScope bus_match_get_scope(const BusMatchComponent *components, size_t n_components)`

## src/libsystemd/sd-bus/bus-match.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusMatchCallback` (struct, line 31)
  - `BusMatchNode` (struct, line 49)
  - `BusMatchComponent` (struct, line 68)

## src/libsystemd/sd-bus/bus-message.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusTypeStack` (struct, line 1815)
  - `adjust_pointer` (function, line 21) `static void* adjust_pointer(const void *p, void *old_base, size_t sz, void *new_base)`
  - `message_free_part` (function, line 38) `static void message_free_part(sd_bus_message *m, BusMessageBodyPart *part)`
  - `message_reset_parts` (function, line 65) `static void message_reset_parts(sd_bus_message *m)`
  - `message_get_last_container` (function, line 84) `static BusMessageContainer* message_get_last_container(sd_bus_message *m)`
  - `message_free_last_container` (function, line 94) `static void message_free_last_container(sd_bus_message *m)`
  - `message_reset_containers` (function, line 107) `static void message_reset_containers(sd_bus_message *m)`
  - `message_free` (function, line 117) `static sd_bus_message* message_free(sd_bus_message *m)`
  - `message_extend_fields` (function, line 144) `static void* message_extend_fields(sd_bus_message *m, size_t sz, bool add_offset)`
  - `message_append_field_string` (function, line 211) `static int message_append_field_string(
                sd_bus_message *m,
                uint64...`
  - `message_append_field_signature` (function, line 253) `static int message_append_field_signature(
                sd_bus_message *m,
                uin...`
  - `message_append_field_uint32` (function, line 293) `static int message_append_field_uint32(sd_bus_message *m, uint64_t h, uint32_t x)`
  - `message_append_reply_cookie` (function, line 317) `static int message_append_reply_cookie(sd_bus_message *m, uint64_t cookie)`
  - `message_from_header` (function, line 327) `static int message_from_header(
                sd_bus *bus,
                void *buffer,
      ...`
  - `bus_message_from_malloc` (function, line 404) `int bus_message_from_malloc(
                sd_bus *bus,
                void *buffer,
         ...`
  - `sd_bus_message_new` (function, line 452) `_public_ int sd_bus_message_new(
                sd_bus *bus,
                sd_bus_message **re...`
  - `sd_bus_message_new_signal_to` (function, line 484) `_public_ int sd_bus_message_new_signal_to(
                sd_bus *bus,
                sd_bus_me...`
  - `sd_bus_message_new_signal` (function, line 532) `_public_ int sd_bus_message_new_signal(
                sd_bus *bus,
                sd_bus_messa...`
  - `sd_bus_message_new_method_call` (function, line 542) `_public_ int sd_bus_message_new_method_call(
                sd_bus *bus,
                sd_bus_...`
  - `message_new_reply` (function, line 591) `static int message_new_reply(
                sd_bus_message *call,
                uint8_t type,...`
  - `sd_bus_message_new_method_return` (function, line 641) `_public_ int sd_bus_message_new_method_return(
                sd_bus_message *call,
            ...`
  - `sd_bus_message_new_method_error` (function, line 648) `_public_ int sd_bus_message_new_method_error(
                sd_bus_message *call,
             ...`
  - `sd_bus_message_new_method_errorf` (function, line 679) `_public_ int sd_bus_message_new_method_errorf(
                sd_bus_message *call,
            ...`
  - `sd_bus_message_new_method_errno` (function, line 699) `_public_ int sd_bus_message_new_method_errno(
                sd_bus_message *call,
             ...`
  - `sd_bus_message_new_method_errnof` (function, line 715) `_public_ int sd_bus_message_new_method_errnof(
                sd_bus_message *call,
            ...`
  - `bus_message_set_sender_local` (function, line 732) `void bus_message_set_sender_local(sd_bus *bus, sd_bus_message *m)`
  - `bus_message_set_sender_driver` (function, line 741) `void bus_message_set_sender_driver(sd_bus *bus, sd_bus_message *m)`
  - `bus_message_new_synthetic_error` (function, line 750) `int bus_message_new_synthetic_error(
                sd_bus *bus,
                uint64_t cookie...`
  - `sd_bus_message_ref` (function, line 800) `_public_ sd_bus_message* sd_bus_message_ref(sd_bus_message *m)`
  - `sd_bus_message_unref` (function, line 815) `_public_ sd_bus_message* sd_bus_message_unref(sd_bus_message *m)`
  - `bus_message_ref_queued` (function, line 839) `sd_bus_message* bus_message_ref_queued(sd_bus_message *m, sd_bus *bus)`
  - `bus_message_unref_queued` (function, line 856) `sd_bus_message* bus_message_unref_queued(sd_bus_message *m, sd_bus *bus)`
  - `sd_bus_message_get_type` (function, line 874) `_public_ int sd_bus_message_get_type(sd_bus_message *m, uint8_t *ret)`
  - `sd_bus_message_get_cookie` (function, line 882) `_public_ int sd_bus_message_get_cookie(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_reply_cookie` (function, line 896) `_public_ int sd_bus_message_get_reply_cookie(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_expect_reply` (function, line 907) `_public_ int sd_bus_message_get_expect_reply(sd_bus_message *m)`
  - `sd_bus_message_get_auto_start` (function, line 914) `_public_ int sd_bus_message_get_auto_start(sd_bus_message *m)`
  - `sd_bus_message_get_allow_interactive_authorization` (function, line 920) `_public_ int sd_bus_message_get_allow_interactive_authorization(sd_bus_message *m)`
  - `sd_bus_message_get_path` (function, line 927) `_public_ const char* sd_bus_message_get_path(sd_bus_message *m)`
  - `sd_bus_message_get_interface` (function, line 933) `_public_ const char* sd_bus_message_get_interface(sd_bus_message *m)`
  - `sd_bus_message_get_member` (function, line 939) `_public_ const char* sd_bus_message_get_member(sd_bus_message *m)`
  - `sd_bus_message_get_destination` (function, line 945) `_public_ const char* sd_bus_message_get_destination(sd_bus_message *m)`
  - `sd_bus_message_get_sender` (function, line 951) `_public_ const char* sd_bus_message_get_sender(sd_bus_message *m)`
  - `sd_bus_message_get_error` (function, line 957) `_public_ const sd_bus_error* sd_bus_message_get_error(sd_bus_message *m)`
  - `sd_bus_message_get_monotonic_usec` (function, line 966) `_public_ int sd_bus_message_get_monotonic_usec(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_realtime_usec` (function, line 977) `_public_ int sd_bus_message_get_realtime_usec(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_seqnum` (function, line 988) `_public_ int sd_bus_message_get_seqnum(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_creds` (function, line 999) `_public_ sd_bus_creds* sd_bus_message_get_creds(sd_bus_message *m)`
  - `sd_bus_message_is_signal` (function, line 1008) `_public_ int sd_bus_message_is_signal(
                sd_bus_message *m,
                const c...`
  - `sd_bus_message_is_method_call` (function, line 1027) `_public_ int sd_bus_message_is_method_call(
                sd_bus_message *m,
                co...`
  - `sd_bus_message_is_method_error` (function, line 1046) `_public_ int sd_bus_message_is_method_error(sd_bus_message *m, const char *name)`
  - `sd_bus_message_set_expect_reply` (function, line 1058) `_public_ int sd_bus_message_set_expect_reply(sd_bus_message *m, int b)`
  - `sd_bus_message_set_auto_start` (function, line 1068) `_public_ int sd_bus_message_set_auto_start(sd_bus_message *m, int b)`
  - `sd_bus_message_set_allow_interactive_authorization` (function, line 1077) `_public_ int sd_bus_message_set_allow_interactive_authorization(sd_bus_message *m, int b)`
  - `message_append_part` (function, line 1086) `static BusMessageBodyPart* message_append_part(sd_bus_message *m)`
  - `part_zero` (function, line 1116) `static void part_zero(BusMessageBodyPart *part, size_t sz)`
  - `part_make_space` (function, line 1130) `static int part_make_space(
                struct sd_bus_message *m,
                BusMessageB...`
  - `message_extend_containers` (function, line 1167) `static void message_extend_containers(sd_bus_message *m, size_t expand)`
  - `message_extend_body` (function, line 1182) `static void* message_extend_body(
                sd_bus_message *m,
                size_t align...`
  - `message_push_fd` (function, line 1274) `static int message_push_fd(sd_bus_message *m, int fd)`
  - `message_append_basic` (function, line 1301) `int message_append_basic(sd_bus_message *m, char type, const void *p, const void **stored)`
  - `sd_bus_message_append_basic` (function, line 1436) `_public_ int sd_bus_message_append_basic(sd_bus_message *m, char type, const void *p)`
  - `sd_bus_message_append_string_space` (function, line 1440) `_public_ int sd_bus_message_append_string_space(
                sd_bus_message *m,
             ...`
  - `sd_bus_message_append_string_iovec` (function, line 1489) `_public_ int sd_bus_message_append_string_iovec(
                sd_bus_message *m,
             ...`
  - `bus_message_open_array` (function, line 1523) `static int bus_message_open_array(
                sd_bus_message *m,
                BusMessageC...`
  - `bus_message_open_variant` (function, line 1600) `static int bus_message_open_variant(
                sd_bus_message *m,
                BusMessag...`
  - `bus_message_open_struct` (function, line 1650) `static int bus_message_open_struct(
                sd_bus_message *m,
                BusMessage...`
  - `bus_message_open_dict_entry` (function, line 1700) `static int bus_message_open_dict_entry(
                sd_bus_message *m,
                BusMes...`
  - `sd_bus_message_open_container` (function, line 1734) `_public_ int sd_bus_message_open_container(
                sd_bus_message *m,
                ch...`
  - `sd_bus_message_close_container` (function, line 1793) `_public_ int sd_bus_message_close_container(sd_bus_message *m)`
  - `type_stack_push` (function, line 1820) `static int type_stack_push(
                BusTypeStack *stack,
                unsigned max,
  ...`
  - `type_stack_pop` (function, line 1843) `static int type_stack_pop(
                BusTypeStack *stack,
                unsigned max,
   ...`
  - `sd_bus_message_appendv` (function, line 1869) `_public_ int sd_bus_message_appendv(
                sd_bus_message *m,
                const cha...`
  - `sd_bus_message_append` (function, line 2075) `_public_ int sd_bus_message_append(sd_bus_message *m, const char *types, ...)`
  - `sd_bus_message_append_array_space` (function, line 2086) `_public_ int sd_bus_message_append_array_space(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_array` (function, line 2127) `_public_ int sd_bus_message_append_array(
                sd_bus_message *m,
                char...`
  - `sd_bus_message_append_array_iovec` (function, line 2150) `_public_ int sd_bus_message_append_array_iovec(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_array_memfd` (function, line 2186) `_public_ int sd_bus_message_append_array_memfd(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_string_memfd` (function, line 2263) `_public_ int sd_bus_message_append_string_memfd(
                sd_bus_message *m,
             ...`
  - `sd_bus_message_append_strv` (function, line 2351) `_public_ int sd_bus_message_append_strv(sd_bus_message *m, char **l)`
  - `STRV_FOREACH` (function, line 2362) `STRV_FOREACH(i, l)`
  - `bus_message_close_header` (function, line 2371) `static int bus_message_close_header(sd_bus_message *m)`
  - `sd_bus_message_seal` (function, line 2384) `_public_ int sd_bus_message_seal(sd_bus_message *m, uint64_t cookie, uint64_t timeout_usec)`
  - `MESSAGE_FOREACH_PART` (function, line 2445) `MESSAGE_FOREACH_PART(part, i, m)
                        if (part->memfd >= 0 &&
                ...`
  - `bus_body_part_map` (function, line 2476) `int bus_body_part_map(BusMessageBodyPart *part)`
  - `bus_body_part_unmap` (function, line 2518) `void bus_body_part_unmap(BusMessageBodyPart *part)`
  - `message_end_of_signature` (function, line 2541) `static bool message_end_of_signature(sd_bus_message *m)`
  - `message_end_of_array` (function, line 2550) `static bool message_end_of_array(sd_bus_message *m, size_t index)`
  - `sd_bus_message_at_end` (function, line 2563) `_public_ int sd_bus_message_at_end(sd_bus_message *m, int complete)`
  - `find_part` (function, line 2579) `static BusMessageBodyPart* find_part(sd_bus_message *m, size_t index, size_t sz, void **ret)`
  - `message_peek_body` (function, line 2621) `static int message_peek_body(
                sd_bus_message *m,
                size_t *rindex,
...`
  - `validate_nul` (function, line 2673) `static bool validate_nul(const char *s, size_t l)`
  - `validate_string` (function, line 2686) `static bool validate_string(const char *s, size_t l)`
  - `validate_signature` (function, line 2698) `static bool validate_signature(const char *s, size_t l)`
  - `validate_object_path` (function, line 2710) `static bool validate_object_path(const char *s, size_t l)`
  - `sd_bus_message_read_basic` (function, line 2721) `_public_ int sd_bus_message_read_basic(sd_bus_message *m, char type, void *ret)`
  - `bus_message_enter_array` (function, line 2861) `static int bus_message_enter_array(
                sd_bus_message *m,
                BusMessage...`
  - `bus_message_enter_variant` (function, line 2915) `static int bus_message_enter_variant(
                sd_bus_message *m,
                BusMessa...`
  - `bus_message_enter_struct` (function, line 2970) `static int bus_message_enter_struct(
                sd_bus_message *m,
                BusMessag...`
  - `bus_message_enter_dict_entry` (function, line 3005) `static int bus_message_enter_dict_entry(
                sd_bus_message *m,
                BusMe...`
  - `sd_bus_message_enter_container` (function, line 3043) `_public_ int sd_bus_message_enter_container(
                sd_bus_message *m,
                c...`
  - `sd_bus_message_exit_container` (function, line 3142) `_public_ int sd_bus_message_exit_container(sd_bus_message *m)`
  - `message_quit_container` (function, line 3169) `static void message_quit_container(sd_bus_message *m)`
  - `sd_bus_message_peek_type` (function, line 3189) `_public_ int sd_bus_message_peek_type(sd_bus_message *m, char *ret_type, const char **ret_contents)`
  - `sd_bus_message_rewind` (function, line 3302) `_public_ int sd_bus_message_rewind(sd_bus_message *m, int complete)`
  - `sd_bus_message_readv` (function, line 3323) `_public_ int sd_bus_message_readv(
                sd_bus_message *m,
                const char ...`
  - `sd_bus_message_read` (function, line 3525) `_public_ int sd_bus_message_read(sd_bus_message *m, const char *types, ...)`
  - `sd_bus_message_skip` (function, line 3536) `_public_ int sd_bus_message_skip(sd_bus_message *m, const char *types)`
  - `sd_bus_message_read_array` (function, line 3698) `_public_ int sd_bus_message_read_array(
                sd_bus_message *m,
                char t...`
  - `message_peek_fields` (function, line 3758) `static int message_peek_fields(
                sd_bus_message *m,
                size_t *rindex...`
  - `message_peek_field_uint32` (function, line 3796) `static int message_peek_field_uint32(
                sd_bus_message *m,
                size_t *...`
  - `message_peek_field_string` (function, line 3818) `static int message_peek_field_string(
                sd_bus_message *m,
                bool (*v...`
  - `message_peek_field_signature` (function, line 3861) `static int message_peek_field_signature(
                sd_bus_message *m,
                size_...`
  - `message_skip_fields` (function, line 3896) `static int message_skip_fields(
                sd_bus_message *m,
                size_t *ri,
  ...`
  - `message_parse_fields` (function, line 4032) `static int message_parse_fields(sd_bus_message *m, bool got_ctrunc)`
  - `sd_bus_message_set_destination` (function, line 4276) `_public_ int sd_bus_message_set_destination(sd_bus_message *m, const char *destination)`
  - `sd_bus_message_set_sender` (function, line 4286) `_public_ int sd_bus_message_set_sender(sd_bus_message *m, const char *sender)`
  - `bus_message_get_blob` (function, line 4296) `int bus_message_get_blob(sd_bus_message *m, void **buffer, size_t *sz)`
  - `sd_bus_message_read_strv_extend` (function, line 4324) `_public_ int sd_bus_message_read_strv_extend(sd_bus_message *m, char ***l)`
  - `sd_bus_message_read_strv` (function, line 4359) `_public_ int sd_bus_message_read_strv(sd_bus_message *m, char ***ret)`
  - `bus_message_get_arg_skip` (function, line 4375) `static int bus_message_get_arg_skip(
                sd_bus_message *m,
                unsigned ...`
  - `bus_message_get_arg` (function, line 4417) `int bus_message_get_arg(sd_bus_message *m, unsigned i, const char **str)`
  - `bus_message_get_arg_strv` (function, line 4434) `int bus_message_get_arg_strv(sd_bus_message *m, unsigned i, char ***strv)`
  - `sd_bus_message_get_errno` (function, line 4454) `_public_ int sd_bus_message_get_errno(sd_bus_message *m)`
  - `sd_bus_message_get_signature` (function, line 4463) `_public_ const char* sd_bus_message_get_signature(sd_bus_message *m, int complete)`
  - `sd_bus_message_is_empty` (function, line 4472) `_public_ int sd_bus_message_is_empty(sd_bus_message *m)`
  - `sd_bus_message_has_signature` (function, line 4478) `_public_ int sd_bus_message_has_signature(sd_bus_message *m, const char *signature)`
  - `sd_bus_message_copy` (function, line 4484) `_public_ int sd_bus_message_copy(sd_bus_message *m, sd_bus_message *source, int all)`
  - `sd_bus_message_verify_type` (function, line 4561) `_public_ int sd_bus_message_verify_type(sd_bus_message *m, char type, const char *contents)`
  - `sd_bus_message_get_bus` (function, line 4586) `_public_ sd_bus* sd_bus_message_get_bus(sd_bus_message *m)`
  - `bus_message_remarshal` (function, line 4592) `int bus_message_remarshal(sd_bus *bus, sd_bus_message **m)`
  - `sd_bus_message_get_priority` (function, line 4681) `_public_ int sd_bus_message_get_priority(sd_bus_message *m, int64_t *ret)`
  - `sd_bus_message_set_priority` (function, line 4696) `_public_ int sd_bus_message_set_priority(sd_bus_message *m, int64_t priority)`
  - `sd_bus_message_sensitive` (function, line 4710) `_public_ int sd_bus_message_sensitive(sd_bus_message *m)`
  - `bus_message_make_log_fields` (function, line 4717) `char** bus_message_make_log_fields(sd_bus_message *m)`

## src/libsystemd/sd-bus/bus-message.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusMessageHeader` (struct, line 14)
  - `BusMessageContainer` (struct, line 26)
  - `BusMessageBodyPart` (struct, line 41)
  - `sd_bus_message` (struct, line 56)
  - `BUS_MESSAGE_NEED_BSWAP` (function, line 134) `static inline bool BUS_MESSAGE_NEED_BSWAP(sd_bus_message *m)`
  - `BUS_MESSAGE_BSWAP16` (function, line 138) `static inline uint16_t BUS_MESSAGE_BSWAP16(sd_bus_message *m, uint16_t u)`
  - `BUS_MESSAGE_BSWAP32` (function, line 142) `static inline uint32_t BUS_MESSAGE_BSWAP32(sd_bus_message *m, uint32_t u)`
  - `BUS_MESSAGE_BSWAP64` (function, line 146) `static inline uint64_t BUS_MESSAGE_BSWAP64(sd_bus_message *m, uint64_t u)`
  - `BUS_MESSAGE_COOKIE` (function, line 150) `static inline uint64_t BUS_MESSAGE_COOKIE(sd_bus_message *m)`
  - `BUS_MESSAGE_SIZE` (function, line 154) `static inline size_t BUS_MESSAGE_SIZE(sd_bus_message *m)`
  - `BUS_MESSAGE_BODY_BEGIN` (function, line 161) `static inline size_t BUS_MESSAGE_BODY_BEGIN(sd_bus_message *m)`
  - `BUS_MESSAGE_FIELDS` (function, line 167) `static inline void* BUS_MESSAGE_FIELDS(sd_bus_message *m)`
  - `MESSAGE_FOREACH_PART` (macro, line 186)

## src/libsystemd/sd-bus/bus-objects.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_vtable_221` (struct, line 1738)
  - `node_vtable_get_userdata` (function, line 19) `static int node_vtable_get_userdata(
                sd_bus *bus,
                const char *pat...`
  - `vtable_method_convert_userdata` (function, line 58) `static void* vtable_method_convert_userdata(const sd_bus_vtable *p, void *u)`
  - `vtable_property_convert_userdata` (function, line 67) `static void* vtable_property_convert_userdata(const sd_bus_vtable *p, void *u)`
  - `vtable_property_get_userdata` (function, line 76) `static int vtable_property_get_userdata(
                sd_bus *bus,
                const char ...`
  - `add_enumerated_to_set` (function, line 101) `static int add_enumerated_to_set(
                sd_bus *bus,
                const char *prefix...`
  - `LIST_FOREACH` (function, line 114) `LIST_FOREACH(enumerators, c, first)`
  - `STRV_FOREACH` (function, line 136) `STRV_FOREACH(k, children)`
  - `add_subtree_to_set` (function, line 173) `static int add_subtree_to_set(
                sd_bus *bus,
                const char *prefix,
 ...`
  - `LIST_FOREACH` (function, line 194) `LIST_FOREACH(siblings, i, n->child)`
  - `get_child_nodes` (function, line 221) `static int get_child_nodes(
                sd_bus *bus,
                const char *prefix,
    ...`
  - `node_callbacks_run` (function, line 249) `static int node_callbacks_run(
                sd_bus *bus,
                sd_bus_message *m,
  ...`
  - `LIST_FOREACH` (function, line 262) `LIST_FOREACH(callbacks, c, first)`
  - `check_access` (function, line 303) `static int check_access(sd_bus *bus, sd_bus_message *m, BusVTableMember *c, sd_bus_error *reterr_...`
  - `method_callbacks_run` (function, line 339) `static int method_callbacks_run(
                sd_bus *bus,
                sd_bus_message *m,
...`
  - `invoke_property_get` (function, line 428) `static int invoke_property_get(
                sd_bus *bus,
                sd_bus_slot *slot,
 ...`
  - `invoke_property_set` (function, line 492) `static int invoke_property_set(
                sd_bus *bus,
                sd_bus_slot *slot,
 ...`
  - `property_get_set_callbacks_run` (function, line 564) `static int property_get_set_callbacks_run(
                sd_bus *bus,
                sd_bus_me...`
  - `vtable_append_one_property` (function, line 695) `static int vtable_append_one_property(
                sd_bus *bus,
                sd_bus_messag...`
  - `vtable_append_all_properties` (function, line 750) `static int vtable_append_all_properties(
                sd_bus *bus,
                sd_bus_mess...`
  - `property_get_all_callbacks_run` (function, line 799) `static int property_get_all_callbacks_run(
                sd_bus *bus,
                sd_bus_me...`
  - `LIST_FOREACH` (function, line 828) `LIST_FOREACH(vtables, c, first)`
  - `bus_node_exists` (function, line 881) `static int bus_node_exists(
                sd_bus *bus,
                BusNode *n,
            ...`
  - `LIST_FOREACH` (function, line 899) `LIST_FOREACH(callbacks, k, n->callbacks)`
  - `LIST_FOREACH` (function, line 906) `LIST_FOREACH(vtables, c, n->vtables)`
  - `introspect_path` (function, line 922) `int introspect_path(
                sd_bus *bus,
                const char *path,
             ...`
  - `LIST_FOREACH` (function, line 959) `LIST_FOREACH(vtables, c, n->vtables)`
  - `process_introspect` (function, line 1005) `static int process_introspect(
                sd_bus *bus,
                sd_bus_message *m,
  ...`
  - `object_manager_serialize_path` (function, line 1044) `static int object_manager_serialize_path(
                sd_bus *bus,
                sd_bus_mes...`
  - `LIST_FOREACH` (function, line 1072) `LIST_FOREACH(vtables, i, n->vtables)`
  - `object_manager_serialize_path_and_fallbacks` (function, line 1185) `static int object_manager_serialize_path_and_fallbacks(
                sd_bus *bus,
            ...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1215) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `process_get_managed_objects` (function, line 1226) `static int process_get_managed_objects(
                sd_bus *bus,
                sd_bus_messa...`
  - `ORDERED_SET_FOREACH` (function, line 1265) `ORDERED_SET_FOREACH(path, s)`
  - `object_find_and_run` (function, line 1285) `static int object_find_and_run(
                sd_bus *bus,
                sd_bus_message *m,
 ...`
  - `bus_process_object` (function, line 1408) `int bus_process_object(sd_bus *bus, sd_bus_message *m)`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1448) `OBJECT_PATH_FOREACH_PREFIX(prefix, m->path)`
  - `bus_node_allocate` (function, line 1486) `static BusNode* bus_node_allocate(sd_bus *bus, const char *path)`
  - `bus_node_gc` (function, line 1540) `void bus_node_gc(sd_bus *b, BusNode *n)`
  - `bus_find_parent_object_manager` (function, line 1563) `static int bus_find_parent_object_manager(sd_bus *bus, BusNode **out, const char *path, bool* pat...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1585) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `bus_add_object` (function, line 1600) `static int bus_add_object(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
 ...`
  - `sd_bus_add_object` (function, line 1647) `_public_ int sd_bus_add_object(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `sd_bus_add_fallback` (function, line 1657) `_public_ int sd_bus_add_fallback(
                sd_bus *bus,
                sd_bus_slot **ret_...`
  - `vtable_member_hash_func` (function, line 1667) `static void vtable_member_hash_func(const BusVTableMember *m, struct siphash *state)`
  - `vtable_member_compare_func` (function, line 1675) `static int vtable_member_compare_func(const BusVTableMember *x, const BusVTableMember *y)`
  - `names_are_valid` (function, line 1703) `static bool names_are_valid(const char *signature, const char **names, names_flags *flags)`
  - `bus_vtable_has_names` (function, line 1779) `bool bus_vtable_has_names(const sd_bus_vtable *vtable)`
  - `bus_vtable_next` (function, line 1783) `const sd_bus_vtable* bus_vtable_next(const sd_bus_vtable *vtable, const sd_bus_vtable *v)`
  - `add_object_vtable_internal` (function, line 1787) `static int add_object_vtable_internal(
                sd_bus *bus,
                sd_bus_slot *...`
  - `LIST_FOREACH` (function, line 1824) `LIST_FOREACH(vtables, i, n->vtables)`
  - `sd_bus_add_object_vtable` (function, line 1997) `_public_ int sd_bus_add_object_vtable(
                sd_bus *bus,
                sd_bus_slot *...`
  - `sd_bus_add_fallback_vtable` (function, line 2008) `_public_ int sd_bus_add_fallback_vtable(
                sd_bus *bus,
                sd_bus_slot...`
  - `sd_bus_add_node_enumerator` (function, line 2020) `_public_ int sd_bus_add_node_enumerator(
                sd_bus *bus,
                sd_bus_slot...`
  - `emit_properties_changed_on_interface` (function, line 2065) `static int emit_properties_changed_on_interface(
                sd_bus *bus,
                con...`
  - `LIST_FOREACH` (function, line 2107) `LIST_FOREACH(vtables, c, n->vtables)`
  - `STRV_FOREACH` (function, line 2129) `STRV_FOREACH(property, names)`
  - `LIST_FOREACH` (function, line 2210) `LIST_FOREACH(vtables, c, n->vtables)`
  - `STRV_FOREACH` (function, line 2226) `STRV_FOREACH(property, names)`
  - `sd_bus_emit_properties_changed_strv` (function, line 2272) `_public_ int sd_bus_emit_properties_changed_strv(
                sd_bus *bus,
                co...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2316) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_properties_changed` (function, line 2329) `_public_ int sd_bus_emit_properties_changed(
                sd_bus *bus,
                const c...`
  - `object_added_append_all_prefix` (function, line 2361) `static int object_added_append_all_prefix(
                sd_bus *bus,
                sd_bus_me...`
  - `LIST_FOREACH` (function, line 2383) `LIST_FOREACH(vtables, c, n->vtables)`
  - `object_added_append_all` (function, line 2451) `static int object_added_append_all(sd_bus *bus, sd_bus_message *m, const char *path, bool path_ha...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2507) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_object_added` (function, line 2518) `_public_ int sd_bus_emit_object_added(sd_bus *bus, const char *path)`
  - `object_removed_append_all_prefix` (function, line 2583) `static int object_removed_append_all_prefix(
                sd_bus *bus,
                sd_bus_...`
  - `LIST_FOREACH` (function, line 2605) `LIST_FOREACH(vtables, c, n->vtables)`
  - `object_removed_append_all` (function, line 2643) `static int object_removed_append_all(sd_bus *bus, sd_bus_message *m, const char *path, bool path_...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2687) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_object_removed` (function, line 2698) `_public_ int sd_bus_emit_object_removed(sd_bus *bus, const char *path)`
  - `interfaces_added_append_one_prefix` (function, line 2763) `static int interfaces_added_append_one_prefix(
                sd_bus *bus,
                sd_bu...`
  - `LIST_FOREACH` (function, line 2787) `LIST_FOREACH(vtables, c, n->vtables)`
  - `interfaces_added_append_one` (function, line 2830) `static int interfaces_added_append_one(
                sd_bus *bus,
                sd_bus_messa...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2857) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_interfaces_added_strv` (function, line 2868) `_public_ int sd_bus_emit_interfaces_added_strv(sd_bus *bus, const char *path, char **interfaces)`
  - `STRV_FOREACH` (function, line 2909) `STRV_FOREACH(i, interfaces)`
  - `sd_bus_emit_interfaces_added` (function, line 2940) `_public_ int sd_bus_emit_interfaces_added(sd_bus *bus, const char *path, const char *interface, ...)`
  - `sd_bus_emit_interfaces_removed_strv` (function, line 2963) `_public_ int sd_bus_emit_interfaces_removed_strv(sd_bus *bus, const char *path, char **interfaces)`
  - `sd_bus_emit_interfaces_removed` (function, line 3001) `_public_ int sd_bus_emit_interfaces_removed(sd_bus *bus, const char *path, const char *interface,...`
  - `sd_bus_add_object_manager` (function, line 3024) `_public_ int sd_bus_add_object_manager(sd_bus *bus, sd_bus_slot **ret_slot, const char *path)`
  - `CAPABILITY_SHIFT` (macro, line 301)
  - `VTABLE_ELEMENT_SIZE_221` (macro, line 1766)
  - `VTABLE_ELEMENT_SIZE_242` (macro, line 1771)

## src/libsystemd/sd-bus/bus-objects.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-protocol.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-signature.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `signature_element_length_internal` (function, line 7) `static int signature_element_length_internal(
                const char *s,
                bool...`
  - `signature_element_length` (function, line 97) `int signature_element_length(const char *s, size_t *l)`
  - `signature_is_single` (function, line 101) `bool signature_is_single(const char *s, bool allow_dict_entry)`
  - `signature_is_pair` (function, line 115) `bool signature_is_pair(const char *s)`
  - `signature_is_valid` (function, line 126) `bool signature_is_valid(const char *s, bool allow_dict_entry)`

## src/libsystemd/sd-bus/bus-signature.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-slot.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_slot_allocate` (function, line 13) `sd_bus_slot *bus_slot_allocate(
                sd_bus *bus,
                bool floating,
     ...`
  - `bus_slot_disconnect` (function, line 42) `void bus_slot_disconnect(sd_bus_slot *slot, bool unref)`
  - `bus_slot_free` (function, line 181) `static sd_bus_slot* bus_slot_free(sd_bus_slot *slot)`
  - `sd_bus_slot_get_bus` (function, line 195) `_public_ sd_bus* sd_bus_slot_get_bus(sd_bus_slot *slot)`
  - `sd_bus_slot_get_userdata` (function, line 201) `_public_ void* sd_bus_slot_get_userdata(sd_bus_slot *slot)`
  - `sd_bus_slot_set_userdata` (function, line 207) `_public_ void* sd_bus_slot_set_userdata(sd_bus_slot *slot, void *userdata)`
  - `sd_bus_slot_set_destroy_callback` (function, line 218) `_public_ int sd_bus_slot_set_destroy_callback(sd_bus_slot *slot, sd_bus_destroy_t callback)`
  - `sd_bus_slot_get_destroy_callback` (function, line 225) `_public_ int sd_bus_slot_get_destroy_callback(sd_bus_slot *slot, sd_bus_destroy_t *ret)`
  - `sd_bus_slot_get_current_message` (function, line 234) `_public_ sd_bus_message* sd_bus_slot_get_current_message(sd_bus_slot *slot)`
  - `sd_bus_slot_get_current_handler` (function, line 244) `_public_ sd_bus_message_handler_t sd_bus_slot_get_current_handler(sd_bus_slot *slot)`
  - `sd_bus_slot_get_current_userdata` (function, line 254) `_public_ void* sd_bus_slot_get_current_userdata(sd_bus_slot *slot)`
  - `sd_bus_slot_get_floating` (function, line 264) `_public_ int sd_bus_slot_get_floating(sd_bus_slot *slot)`
  - `sd_bus_slot_set_floating` (function, line 270) `_public_ int sd_bus_slot_set_floating(sd_bus_slot *slot, int b)`
  - `sd_bus_slot_set_description` (function, line 295) `_public_ int sd_bus_slot_set_description(sd_bus_slot *slot, const char *description)`
  - `sd_bus_slot_get_description` (function, line 301) `_public_ int sd_bus_slot_get_description(sd_bus_slot *slot, const char **ret)`

## src/libsystemd/sd-bus/bus-slot.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-socket.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovec_advance` (function, line 36) `static void iovec_advance(struct iovec iov[], unsigned *idx, size_t size)`
  - `append_iovec` (function, line 55) `static int append_iovec(sd_bus_message *m, const void *p, size_t sz)`
  - `bus_message_setup_iovec` (function, line 65) `static int bus_message_setup_iovec(sd_bus_message *m)`
  - `MESSAGE_FOREACH_PART` (function, line 93) `MESSAGE_FOREACH_PART(part, i, m)`
  - `bus_socket_auth_needs_write` (function, line 112) `bool bus_socket_auth_needs_write(sd_bus *b)`
  - `bus_socket_auth_verify_client` (function, line 129) `static int bus_socket_auth_verify_client(sd_bus *b)`
  - `line_equals` (function, line 236) `static bool line_equals(const char *s, size_t m, const char *line)`
  - `line_begins` (function, line 246) `static bool line_begins(const char *s, size_t m, const char *word)`
  - `verify_anonymous_token` (function, line 253) `static int verify_anonymous_token(sd_bus *b, const char *p, size_t l)`
  - `verify_external_token` (function, line 280) `static int verify_external_token(sd_bus *b, const char *p, size_t l)`
  - `bus_socket_auth_write` (function, line 321) `static int bus_socket_auth_write(sd_bus *b, const char *t)`
  - `bus_socket_auth_write_ok` (function, line 347) `static int bus_socket_auth_write_ok(sd_bus *b)`
  - `bus_socket_auth_verify_server` (function, line 357) `static int bus_socket_auth_verify_server(sd_bus *b)`
  - `bus_socket_auth_verify` (function, line 486) `static int bus_socket_auth_verify(sd_bus *b)`
  - `bus_socket_write_auth` (function, line 495) `static int bus_socket_write_auth(sd_bus *b)`
  - `bus_process_cmsg` (function, line 557) `static int bus_process_cmsg(sd_bus *bus, struct msghdr *mh, bool allow_fds)`
  - `CMSG_FOREACH` (function, line 569) `CMSG_FOREACH(cmsg, mh)
                if (cmsg->cmsg_level == SOL_SOCKET && cmsg->cmsg_type == S...`
  - `bus_socket_read_auth` (function, line 614) `static int bus_socket_read_auth(sd_bus *b)`
  - `bus_socket_setup` (function, line 693) `void bus_socket_setup(sd_bus *b)`
  - `bus_get_peercred` (function, line 704) `static void bus_get_peercred(sd_bus *b)`
  - `bus_socket_start_auth_client` (function, line 745) `static int bus_socket_start_auth_client(sd_bus *b)`
  - `bus_socket_start_auth` (function, line 782) `int bus_socket_start_auth(sd_bus *b)`
  - `bus_socket_inotify_setup` (function, line 803) `static int bus_socket_inotify_setup(sd_bus *b)`
  - `bind_description` (function, line 980) `static int bind_description(sd_bus *b, int fd, int family)`
  - `connect_as` (function, line 1024) `static int connect_as(int fd, const struct sockaddr *sa, socklen_t salen, uid_t uid, gid_t gid)`
  - `bus_socket_connect` (function, line 1087) `int bus_socket_connect(sd_bus *b)`
  - `bus_socket_exec` (function, line 1172) `int bus_socket_exec(sd_bus *b)`
  - `bus_socket_take_fd` (function, line 1226) `int bus_socket_take_fd(sd_bus *b)`
  - `bus_socket_write_message` (function, line 1234) `int bus_socket_write_message(sd_bus *bus, sd_bus_message *m, size_t *idx)`
  - `bus_socket_read_message_need` (function, line 1294) `static int bus_socket_read_message_need(sd_bus *bus, size_t *need)`
  - `bus_socket_make_message` (function, line 1346) `static int bus_socket_make_message(sd_bus *bus, size_t size)`
  - `bus_socket_read_message` (function, line 1398) `int bus_socket_read_message(sd_bus *bus)`
  - `bus_socket_process_opening` (function, line 1473) `int bus_socket_process_opening(sd_bus *b)`
  - `bus_socket_process_authenticating` (function, line 1500) `int bus_socket_process_authenticating(sd_bus *b)`
  - `bus_socket_process_watch_bind` (function, line 1516) `int bus_socket_process_watch_bind(sd_bus *b)`
  - `SNDBUF_SIZE` (macro, line 34)

## src/libsystemd/sd-bus/bus-socket.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-track.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusTrackItem` (struct, line 13)
  - `sd_bus_track` (struct, line 20)
  - `strjoina` (function, line 39) `strjoina("type='signal',"                       \
                 "sender='org.freedesktop.DBus'...`
  - `bus_track_add_to_queue` (function, line 59) `static void bus_track_add_to_queue(sd_bus_track *track)`
  - `bus_track_remove_from_queue` (function, line 90) `static void bus_track_remove_from_queue(sd_bus_track *track)`
  - `bus_track_remove_name_fully` (function, line 100) `static int bus_track_remove_name_fully(sd_bus_track *track, const char *name)`
  - `sd_bus_track_new` (function, line 118) `_public_ int sd_bus_track_new(
                sd_bus *bus,
                sd_bus_track **ret,
 ...`
  - `track_free` (function, line 151) `static sd_bus_track* track_free(sd_bus_track *track)`
  - `on_name_owner_changed` (function, line 169) `static int on_name_owner_changed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `name_owner_changed_install_callback` (function, line 185) `static int name_owner_changed_install_callback(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `sd_bus_track_add_name` (function, line 205) `_public_ int sd_bus_track_add_name(sd_bus_track *track, const char *name)`
  - `sd_bus_track_remove_name` (function, line 285) `_public_ int sd_bus_track_remove_name(sd_bus_track *track, const char *name)`
  - `sd_bus_track_count` (function, line 306) `_public_ unsigned sd_bus_track_count(sd_bus_track *track)`
  - `sd_bus_track_contains` (function, line 318) `_public_ const char* sd_bus_track_contains(sd_bus_track *track, const char *name)`
  - `sd_bus_track_first` (function, line 327) `_public_ const char* sd_bus_track_first(sd_bus_track *track)`
  - `sd_bus_track_next` (function, line 340) `_public_ const char* sd_bus_track_next(sd_bus_track *track)`
  - `sd_bus_track_add_sender` (function, line 353) `_public_ int sd_bus_track_add_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_remove_sender` (function, line 369) `_public_ int sd_bus_track_remove_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_get_bus` (function, line 387) `_public_ sd_bus* sd_bus_track_get_bus(sd_bus_track *track)`
  - `bus_track_dispatch` (function, line 393) `void bus_track_dispatch(sd_bus_track *track)`
  - `bus_track_close` (function, line 412) `void bus_track_close(sd_bus_track *track)`
  - `sd_bus_track_get_userdata` (function, line 437) `_public_ void* sd_bus_track_get_userdata(sd_bus_track *track)`
  - `sd_bus_track_set_userdata` (function, line 443) `_public_ void* sd_bus_track_set_userdata(sd_bus_track *track, void *userdata)`
  - `sd_bus_track_set_destroy_callback` (function, line 454) `_public_ int sd_bus_track_set_destroy_callback(sd_bus_track *track, sd_bus_destroy_t callback)`
  - `sd_bus_track_get_destroy_callback` (function, line 461) `_public_ int sd_bus_track_get_destroy_callback(sd_bus_track *track, sd_bus_destroy_t *ret)`
  - `sd_bus_track_set_recursive` (function, line 470) `_public_ int sd_bus_track_set_recursive(sd_bus_track *track, int b)`
  - `sd_bus_track_get_recursive` (function, line 483) `_public_ int sd_bus_track_get_recursive(sd_bus_track *track)`
  - `sd_bus_track_count_sender` (function, line 489) `_public_ int sd_bus_track_count_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_count_name` (function, line 507) `_public_ int sd_bus_track_count_name(sd_bus_track *track, const char *name)`
  - `MATCH_FOR_NAME` (macro, line 37)

## src/libsystemd/sd-bus/bus-track.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/bus-type.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_type_is_valid` (function, line 7) `bool bus_type_is_valid(char c)`
  - `bus_type_is_basic` (function, line 31) `bool bus_type_is_basic(char c)`
  - `bus_type_is_trivial` (function, line 51) `bool bus_type_is_trivial(char c)`
  - `bus_type_is_container` (function, line 67) `bool bus_type_is_container(char c)`
  - `bus_type_get_alignment` (function, line 78) `int bus_type_get_alignment(char c)`
  - `bus_type_get_size` (function, line 112) `int bus_type_get_size(char c)`
  - `sd_bus_interface_name_is_valid` (function, line 137) `_public_ int sd_bus_interface_name_is_valid(const char *p)`
  - `sd_bus_service_name_is_valid` (function, line 143) `_public_ int sd_bus_service_name_is_valid(const char *p)`
  - `sd_bus_member_name_is_valid` (function, line 149) `_public_ int sd_bus_member_name_is_valid(const char *p)`
  - `sd_bus_object_path_is_valid` (function, line 155) `_public_ int sd_bus_object_path_is_valid(const char *p)`

## src/libsystemd/sd-bus/bus-type.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

## src/libsystemd/sd-bus/fuzz-bus-match.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/libsystemd/sd-bus/fuzz-bus-message.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 10) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## src/libsystemd/sd-bus/sd-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_choose_default` (function, line 75) `static sd_bus** bus_choose_default(int (**bus_open)(sd_bus **))`
  - `bus_resolve` (function, line 120) `sd_bus *bus_resolve(sd_bus *bus)`
  - `bus_close_io_fds` (function, line 133) `void bus_close_io_fds(sd_bus *b)`
  - `bus_close_inotify_fd` (function, line 143) `void bus_close_inotify_fd(sd_bus *b)`
  - `bus_close_fds` (function, line 153) `static void bus_close_fds(sd_bus *b)`
  - `bus_reset_queues` (function, line 161) `static void bus_reset_queues(sd_bus *b)`
  - `bus_free` (function, line 175) `static sd_bus* bus_free(sd_bus *b)`
  - `sd_bus_new` (function, line 244) `_public_ int sd_bus_new(sd_bus **ret)`
  - `sd_bus_set_address` (function, line 283) `_public_ int sd_bus_set_address(sd_bus *bus, const char *address)`
  - `sd_bus_set_fd` (function, line 293) `_public_ int sd_bus_set_fd(sd_bus *bus, int input_fd, int output_fd)`
  - `sd_bus_set_exec` (function, line 306) `_public_ int sd_bus_set_exec(sd_bus *bus, const char *path, char *const *argv)`
  - `sd_bus_set_bus_client` (function, line 328) `_public_ int sd_bus_set_bus_client(sd_bus *bus, int b)`
  - `sd_bus_set_monitor` (function, line 339) `_public_ int sd_bus_set_monitor(sd_bus *bus, int b)`
  - `sd_bus_negotiate_fds` (function, line 349) `_public_ int sd_bus_negotiate_fds(sd_bus *bus, int b)`
  - `sd_bus_negotiate_timestamp` (function, line 359) `_public_ int sd_bus_negotiate_timestamp(sd_bus *bus, int b)`
  - `sd_bus_negotiate_creds` (function, line 372) `_public_ int sd_bus_negotiate_creds(sd_bus *bus, int b, uint64_t mask)`
  - `sd_bus_set_server` (function, line 387) `_public_ int sd_bus_set_server(sd_bus *bus, int b, sd_id128_t server_id)`
  - `sd_bus_set_anonymous` (function, line 399) `_public_ int sd_bus_set_anonymous(sd_bus *bus, int b)`
  - `sd_bus_set_trusted` (function, line 409) `_public_ int sd_bus_set_trusted(sd_bus *bus, int b)`
  - `sd_bus_set_description` (function, line 419) `_public_ int sd_bus_set_description(sd_bus *bus, const char *description)`
  - `sd_bus_set_allow_interactive_authorization` (function, line 428) `_public_ int sd_bus_set_allow_interactive_authorization(sd_bus *bus, int b)`
  - `sd_bus_get_allow_interactive_authorization` (function, line 437) `_public_ int sd_bus_get_allow_interactive_authorization(sd_bus *bus)`
  - `sd_bus_set_watch_bind` (function, line 445) `_public_ int sd_bus_set_watch_bind(sd_bus *bus, int b)`
  - `sd_bus_get_watch_bind` (function, line 455) `_public_ int sd_bus_get_watch_bind(sd_bus *bus)`
  - `sd_bus_set_connected_signal` (function, line 463) `_public_ int sd_bus_set_connected_signal(sd_bus *bus, int b)`
  - `sd_bus_get_connected_signal` (function, line 473) `_public_ int sd_bus_get_connected_signal(sd_bus *bus)`
  - `synthesize_connected_signal` (function, line 481) `static int synthesize_connected_signal(sd_bus *bus)`
  - `bus_set_state` (function, line 525) `void bus_set_state(sd_bus *bus, BusState state)`
  - `hello_callback` (function, line 548) `static int hello_callback(sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error)`
  - `bus_send_hello` (function, line 596) `static int bus_send_hello(sd_bus *bus)`
  - `bus_start_running` (function, line 618) `int bus_start_running(sd_bus *bus)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 632) `ORDERED_HASHMAP_FOREACH(c, bus->reply_callbacks)`
  - `parse_address_key` (function, line 652) `static int parse_address_key(const char **p, const char *key, char **value)`
  - `skip_address_key` (function, line 717) `static void skip_address_key(const char **p)`
  - `parse_unix_address` (function, line 727) `static int parse_unix_address(sd_bus *b, const char **p, char **guid)`
  - `parse_tcp_address` (function, line 820) `static int parse_tcp_address(sd_bus *b, const char **p, char **guid)`
  - `parse_exec_address` (function, line 885) `static int parse_exec_address(sd_bus *b, const char **p, char **guid)`
  - `parse_container_unix_address` (function, line 977) `static int parse_container_unix_address(sd_bus *b, const char **p, char **guid)`
  - `bus_reset_parsed_address` (function, line 1037) `static void bus_reset_parsed_address(sd_bus *b)`
  - `bus_parse_next_address` (function, line 1049) `static int bus_parse_next_address(sd_bus *b)`
  - `bus_start_address` (function, line 1123) `static int bus_start_address(sd_bus *b)`
  - `bus_next_address` (function, line 1171) `int bus_next_address(sd_bus *b)`
  - `bus_start_fd` (function, line 1178) `static int bus_start_fd(sd_bus *b)`
  - `sd_bus_start` (function, line 1220) `_public_ int sd_bus_start(sd_bus *bus)`
  - `sd_bus_open_with_description` (function, line 1248) `_public_ int sd_bus_open_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open` (function, line 1299) `_public_ int sd_bus_open(sd_bus **ret)`
  - `bus_set_address_system` (function, line 1303) `int bus_set_address_system(sd_bus *b)`
  - `sd_bus_open_system_with_description` (function, line 1319) `_public_ int sd_bus_open_system_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open_system` (function, line 1355) `_public_ int sd_bus_open_system(sd_bus **ret)`
  - `bus_set_address_user` (function, line 1359) `int bus_set_address_user(sd_bus *b)`
  - `sd_bus_open_user_with_description` (function, line 1393) `_public_ int sd_bus_open_user_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open_user` (function, line 1427) `_public_ int sd_bus_open_user(sd_bus **ret)`
  - `bus_set_address_system_remote` (function, line 1431) `int bus_set_address_system_remote(sd_bus *b, const char *host)`
  - `sd_bus_open_system_remote` (function, line 1528) `_public_ int sd_bus_open_system_remote(sd_bus **ret, const char *host)`
  - `bus_set_address_machine` (function, line 1556) `int bus_set_address_machine(sd_bus *b, RuntimeScope runtime_scope, const char *machine)`
  - `machine_spec_is_current_identity` (function, line 1652) `static int machine_spec_is_current_identity(const char *user_and_machine)`
  - `sd_bus_open_system_machine` (function, line 1691) `_public_ int sd_bus_open_system_machine(sd_bus **ret, const char *user_and_machine)`
  - `sd_bus_open_user_machine` (function, line 1726) `_public_ int sd_bus_open_user_machine(sd_bus **ret, const char *user_and_machine)`
  - `sd_bus_close` (function, line 1764) `_public_ void sd_bus_close(sd_bus *bus)`
  - `sd_bus_close_unref` (function, line 1786) `_public_ sd_bus* sd_bus_close_unref(sd_bus *bus)`
  - `sd_bus_flush_close_unref` (function, line 1797) `_public_ sd_bus* sd_bus_flush_close_unref(sd_bus *bus)`
  - `bus_enter_closing` (function, line 1810) `void bus_enter_closing(sd_bus *bus, int exit_code)`
  - `sd_bus_ref` (function, line 1822) `_public_ sd_bus* sd_bus_ref(sd_bus *bus)`
  - `sd_bus_unref` (function, line 1832) `_public_ sd_bus* sd_bus_unref(sd_bus *bus)`
  - `sd_bus_is_open` (function, line 1845) `_public_ int sd_bus_is_open(sd_bus *bus)`
  - `sd_bus_is_ready` (function, line 1855) `_public_ int sd_bus_is_ready(sd_bus *bus)`
  - `sd_bus_can_send` (function, line 1865) `_public_ int sd_bus_can_send(sd_bus *bus, char type)`
  - `sd_bus_get_bus_id` (function, line 1890) `_public_ int sd_bus_get_bus_id(sd_bus *bus, sd_id128_t *ret)`
  - `cookie_inc` (function, line 1908) `static uint64_t cookie_inc(uint64_t cookie)`
  - `next_cookie` (function, line 1918) `static int next_cookie(sd_bus *b)`
  - `bus_seal_message` (function, line 1947) `static int bus_seal_message(sd_bus *b, sd_bus_message *m, usec_t timeout)`
  - `bus_remarshal_message` (function, line 1980) `static int bus_remarshal_message(sd_bus *b, sd_bus_message **m)`
  - `bus_seal_synthetic_message` (function, line 1996) `int bus_seal_synthetic_message(sd_bus *b, sd_bus_message *m)`
  - `bus_write_message` (function, line 2018) `static int bus_write_message(sd_bus *bus, sd_bus_message *m, size_t *idx)`
  - `dispatch_wqueue` (function, line 2047) `static int dispatch_wqueue(sd_bus *bus)`
  - `bus_read_message` (function, line 2084) `static int bus_read_message(sd_bus *bus)`
  - `bus_rqueue_make_room` (function, line 2090) `int bus_rqueue_make_room(sd_bus *bus)`
  - `rqueue_drop_one` (function, line 2102) `static void rqueue_drop_one(sd_bus *bus, size_t i)`
  - `dispatch_rqueue` (function, line 2111) `static int dispatch_rqueue(sd_bus *bus, sd_bus_message **m)`
  - `sd_bus_send` (function, line 2139) `_public_ int sd_bus_send(sd_bus *bus, sd_bus_message *_m, uint64_t *ret_cookie)`
  - `sd_bus_send_to` (function, line 2223) `_public_ int sd_bus_send_to(sd_bus *bus, sd_bus_message *m, const char *destination, uint64_t *re...`
  - `calc_elapse` (function, line 2250) `static usec_t calc_elapse(sd_bus *bus, uint64_t usec)`
  - `timeout_compare` (function, line 2268) `static int timeout_compare(const void *a, const void *b)`
  - `sd_bus_call_async` (function, line 2280) `_public_ int sd_bus_call_async(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `bus_ensure_running` (function, line 2356) `int bus_ensure_running(sd_bus *bus)`
  - `sd_bus_call` (function, line 2382) `_public_ int sd_bus_call(
                sd_bus *bus,
                sd_bus_message *_m,
      ...`
  - `streq` (function, line 2468) `streq(bus->unique_name, incoming->sender))`
  - `sd_bus_get_fd` (function, line 2532) `_public_ int sd_bus_get_fd(sd_bus *bus)`
  - `sd_bus_get_events` (function, line 2550) `_public_ int sd_bus_get_events(sd_bus *bus)`
  - `sd_bus_get_timeout` (function, line 2596) `_public_ int sd_bus_get_timeout(sd_bus *bus, uint64_t *ret)`
  - `process_timeout` (function, line 2653) `static int process_timeout(sd_bus *bus)`
  - `process_hello` (function, line 2722) `static int process_hello(sd_bus *bus, sd_bus_message *m)`
  - `process_reply` (function, line 2743) `static int process_reply(sd_bus *bus, sd_bus_message *m)`
  - `process_filter` (function, line 2826) `static int process_filter(sd_bus *bus, sd_bus_message *m)`
  - `LIST_FOREACH` (function, line 2836) `LIST_FOREACH(callbacks, l, bus->filter_callbacks)`
  - `process_match` (function, line 2873) `static int process_match(sd_bus *bus, sd_bus_message *m)`
  - `process_builtin` (function, line 2891) `static int process_builtin(sd_bus *bus, sd_bus_message *m)`
  - `process_fd_check` (function, line 2942) `static int process_fd_check(sd_bus *bus, sd_bus_message *m)`
  - `process_message` (function, line 2969) `static int process_message(sd_bus *bus, sd_bus_message *m)`
  - `dispatch_track` (function, line 3015) `static int dispatch_track(sd_bus *bus)`
  - `process_running` (function, line 3025) `static int process_running(sd_bus *bus, sd_bus_message **ret)`
  - `bus_exit_now` (function, line 3088) `static int bus_exit_now(sd_bus *bus, sd_event *event)`
  - `process_closing_reply_callback` (function, line 3115) `static int process_closing_reply_callback(sd_bus *bus, BusReplyCallback *c)`
  - `process_closing` (function, line 3169) `static int process_closing(sd_bus *bus, sd_bus_message **ret)`
  - `bus_process_internal` (function, line 3238) `static int bus_process_internal(sd_bus *bus, sd_bus_message **ret)`
  - `sd_bus_process` (function, line 3304) `_public_ int sd_bus_process(sd_bus *bus, sd_bus_message **ret)`
  - `sd_bus_process_priority` (function, line 3308) `_public_ int sd_bus_process_priority(sd_bus *bus, int64_t priority, sd_bus_message **ret)`
  - `bus_poll` (function, line 3312) `static int bus_poll(sd_bus *bus, bool need_more, uint64_t timeout_usec)`
  - `sd_bus_wait` (function, line 3377) `_public_ int sd_bus_wait(sd_bus *bus, uint64_t timeout_usec)`
  - `sd_bus_flush` (function, line 3400) `_public_ int sd_bus_flush(sd_bus *bus)`
  - `sd_bus_add_filter` (function, line 3443) `_public_ int sd_bus_add_filter(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `add_match_callback` (function, line 3471) `static int add_match_callback(
                sd_bus_message *m,
                void *userdata,...`
  - `bus_add_match_full` (function, line 3537) `int bus_add_match_full(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
    ...`
  - `sd_bus_add_match` (function, line 3622) `_public_ int sd_bus_add_match(
                sd_bus *bus,
                sd_bus_slot **ret_slo...`
  - `sd_bus_add_match_async` (function, line 3632) `_public_ int sd_bus_add_match_async(
                sd_bus *bus,
                sd_bus_slot **r...`
  - `io_callback` (function, line 3643) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `time_callback` (function, line 3658) `static int time_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `prepare_callback` (function, line 3671) `static int prepare_callback(sd_event_source *s, void *userdata)`
  - `quit_callback` (function, line 3722) `static int quit_callback(sd_event_source *event, void *userdata)`
  - `bus_attach_io_events` (function, line 3735) `int bus_attach_io_events(sd_bus *bus)`
  - `bus_detach_io_events` (function, line 3789) `static void bus_detach_io_events(sd_bus *bus)`
  - `bus_attach_inotify_event` (function, line 3796) `int bus_attach_inotify_event(sd_bus *bus)`
  - `sd_bus_attach_event` (function, line 3825) `_public_ int sd_bus_attach_event(sd_bus *bus, sd_event *event, int priority)`
  - `sd_bus_detach_event` (function, line 3881) `_public_ int sd_bus_detach_event(sd_bus *bus)`
  - `sd_bus_get_event` (function, line 3897) `_public_ sd_event* sd_bus_get_event(sd_bus *bus)`
  - `sd_bus_get_current_message` (function, line 3903) `_public_ sd_bus_message* sd_bus_get_current_message(sd_bus *bus)`
  - `sd_bus_get_current_slot` (function, line 3909) `_public_ sd_bus_slot* sd_bus_get_current_slot(sd_bus *bus)`
  - `sd_bus_get_current_handler` (function, line 3915) `_public_ sd_bus_message_handler_t sd_bus_get_current_handler(sd_bus *bus)`
  - `sd_bus_get_current_userdata` (function, line 3921) `_public_ void* sd_bus_get_current_userdata(sd_bus *bus)`
  - `bus_default` (function, line 3927) `static int bus_default(int (*bus_open)(sd_bus **), sd_bus **default_bus, sd_bus **ret)`
  - `sd_bus_default_system` (function, line 3954) `_public_ int sd_bus_default_system(sd_bus **ret)`
  - `sd_bus_default_user` (function, line 3958) `_public_ int sd_bus_default_user(sd_bus **ret)`
  - `sd_bus_default` (function, line 3962) `_public_ int sd_bus_default(sd_bus **ret)`
  - `sd_bus_get_tid` (function, line 3970) `_public_ int sd_bus_get_tid(sd_bus *b, pid_t *ret)`
  - `sd_bus_path_encode` (function, line 3986) `_public_ int sd_bus_path_encode(const char *prefix, const char *external_id, char **ret)`
  - `sd_bus_path_decode` (function, line 4006) `_public_ int sd_bus_path_decode(const char *path, const char *prefix, char **ret)`
  - `sd_bus_path_encode_many` (function, line 4032) `_public_ int sd_bus_path_encode_many(char **ret, const char *path_template, ...)`
  - `sd_bus_path_decode_many` (function, line 4095) `_public_ int sd_bus_path_decode_many(const char *path, const char *path_template, ...)`
  - `sd_bus_try_close` (function, line 4196) `_public_ int sd_bus_try_close(sd_bus *bus)`
  - `sd_bus_get_description` (function, line 4204) `_public_ int sd_bus_get_description(sd_bus *bus, const char **ret)`
  - `sd_bus_get_scope` (function, line 4220) `_public_ int sd_bus_get_scope(sd_bus *bus, const char **ret)`
  - `sd_bus_get_address` (function, line 4233) `_public_ int sd_bus_get_address(sd_bus *bus, const char **ret)`
  - `sd_bus_get_creds_mask` (function, line 4246) `_public_ int sd_bus_get_creds_mask(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_is_bus_client` (function, line 4256) `_public_ int sd_bus_is_bus_client(sd_bus *bus)`
  - `sd_bus_is_server` (function, line 4264) `_public_ int sd_bus_is_server(sd_bus *bus)`
  - `sd_bus_is_anonymous` (function, line 4272) `_public_ int sd_bus_is_anonymous(sd_bus *bus)`
  - `sd_bus_is_trusted` (function, line 4280) `_public_ int sd_bus_is_trusted(sd_bus *bus)`
  - `sd_bus_is_monitor` (function, line 4288) `_public_ int sd_bus_is_monitor(sd_bus *bus)`
  - `flush_close` (function, line 4296) `static void flush_close(sd_bus *bus)`
  - `sd_bus_default_flush_close` (function, line 4307) `_public_ void sd_bus_default_flush_close(void)`
  - `sd_bus_set_exit_on_disconnect` (function, line 4313) `_public_ int sd_bus_set_exit_on_disconnect(sd_bus *bus, int b)`
  - `sd_bus_get_exit_on_disconnect` (function, line 4326) `_public_ int sd_bus_get_exit_on_disconnect(sd_bus *bus)`
  - `sd_bus_set_sender` (function, line 4333) `_public_ int sd_bus_set_sender(sd_bus *bus, const char *sender)`
  - `sd_bus_get_sender` (function, line 4342) `_public_ int sd_bus_get_sender(sd_bus *bus, const char **ret)`
  - `sd_bus_get_n_queued_read` (function, line 4354) `_public_ int sd_bus_get_n_queued_read(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_get_n_queued_write` (function, line 4364) `_public_ int sd_bus_get_n_queued_write(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_set_method_call_timeout` (function, line 4374) `_public_ int sd_bus_set_method_call_timeout(sd_bus *bus, uint64_t usec)`
  - `sd_bus_get_method_call_timeout` (function, line 4382) `_public_ int sd_bus_get_method_call_timeout(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_set_close_on_exit` (function, line 4407) `_public_ int sd_bus_set_close_on_exit(sd_bus *bus, int b)`
  - `sd_bus_get_close_on_exit` (function, line 4415) `_public_ int sd_bus_get_close_on_exit(sd_bus *bus)`
  - `sd_bus_enqueue_for_read` (function, line 4422) `_public_ int sd_bus_enqueue_for_read(sd_bus *bus, sd_bus_message *m)`
  - `sd_bus_pending_method_calls` (function, line 4446) `_public_ int sd_bus_pending_method_calls(sd_bus *bus)`
  - `log_debug_bus_message` (macro, line 49)
  - `COOKIE_CYCLED` (macro, line 1906)

## src/libsystemd/sd-bus/test-bus-address.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_one_address` (function, line 11) `static void test_one_address(sd_bus *b,
                             const char *host,
          ...`
  - `TEST` (function, line 23) `TEST(bus_set_address_system_remote)`

## src/libsystemd/sd-bus/test-bus-benchmark.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `server` (function, line 26) `static void server(sd_bus *b, size_t *result)`
  - `transaction` (function, line 63) `static void transaction(sd_bus *b, size_t sz, const char *server_name)`
  - `client_bisect` (function, line 75) `static void client_bisect(const char *address, const char *server_name)`
  - `client_chart` (function, line 149) `static void client_chart(Type type, const char *address, const char *server_name, int fd)`
  - `main` (function, line 208) `int main(int argc, char *argv[])`
  - `MAX_SIZE` (macro, line 17)

## src/libsystemd/sd-bus/test-bus-chat.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_callback` (function, line 24) `static int match_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `object_callback` (function, line 32) `static int object_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `server_init` (function, line 51) `static int server_init(sd_bus **ret)`
  - `server` (function, line 104) `static int server(sd_bus *bus)`
  - `client1` (function, line 219) `static void* client1(void *p)`
  - `quit_callback` (function, line 308) `static int quit_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `client2` (function, line 317) `static void* client2(void *p)`
  - `get_inode` (function, line 499) `static ino_t get_inode(int fd)`
  - `get_one_message` (function, line 505) `static int get_one_message(sd_bus *bus, sd_bus_message **m)`
  - `TEST` (function, line 522) `TEST(ctrunc)`
  - `TEST` (function, line 627) `TEST(chat)`

## src/libsystemd/sd-bus/test-bus-cleanup.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_bus_new` (function, line 13) `static void test_bus_new(void)`
  - `test_bus_fork` (function, line 20) `static void test_bus_fork(void)`
  - `test_bus_open` (function, line 44) `static int test_bus_open(void)`
  - `test_bus_new_method_call` (function, line 62) `static void test_bus_new_method_call(void)`
  - `test_bus_new_signal` (function, line 76) `static void test_bus_new_signal(void)`
  - `main` (function, line 90) `int main(int argc, char **argv)`

## src/libsystemd/sd-bus/test-bus-creds.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 9) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-error.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 12) `TEST(error)`
  - `dump_mapping_table` (function, line 129) `static int dump_mapping_table(void)`
  - `TEST` (function, line 149) `TEST(errno_mapping_standard)`
  - `TEST` (function, line 191) `TEST(errno_mapping_custom)`
  - `TEST` (function, line 219) `TEST(sd_bus_error_set_errnof)`

## src/libsystemd/sd-bus/test-bus-introspect.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_manual_introspection_one` (function, line 7) `static void test_manual_introspection_one(const sd_bus_vtable vtable[])`
  - `TEST` (function, line 24) `TEST(manual_introspection)`

## src/libsystemd/sd-bus/test-bus-marshal.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_bus_path_encode_unique` (function, line 33) `static void test_bus_path_encode_unique(void)`
  - `test_bus_path_encode` (function, line 43) `static void test_bus_path_encode(void)`
  - `test_bus_path_encode_many` (function, line 62) `static void test_bus_path_encode_many(void)`
  - `test_bus_label_escape_one` (function, line 92) `static void test_bus_label_escape_one(const char *a, const char *b)`
  - `get_inode` (function, line 105) `static ino_t get_inode(int fd)`
  - `test_bus_fds_truncated` (function, line 111) `static void test_bus_fds_truncated(void)`
  - `test_bus_label_escape` (function, line 218) `static void test_bus_label_escape(void)`
  - `main` (function, line 228) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `filter` (function, line 13) `static int filter(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `mask_contains` (function, line 20) `static bool mask_contains(unsigned a[], unsigned n)`
  - `match_add` (function, line 39) `static int match_add(sd_bus_slot *slots, BusMatchNode *root, const char *match, int value)`
  - `test_match_scope` (function, line 59) `static void test_match_scope(const char *match, BusMatchScope scope)`
  - `main` (function, line 69) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 115) `assert_se(mask_contains((unsigned[])`
  - `assert_se` (function, line 124) `assert_se(mask_contains((unsigned[])`

## src/libsystemd/sd-bus/test-bus-objects.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `context` (struct, line 14)
  - `something_handler` (function, line 21) `static int something_handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `exit_handler` (function, line 43) `static int exit_handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `get_handler` (function, line 55) `static int get_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `set_handler` (function, line 65) `static int set_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `value_handler` (function, line 82) `static int value_handler(sd_bus *bus, const char *path, const char *interface, const char *proper...`
  - `notify_test` (function, line 96) `static int notify_test(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `notify_test2` (function, line 104) `static int notify_test2(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_interfaces_added` (function, line 112) `static int emit_interfaces_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_interfaces_removed` (function, line 120) `static int emit_interfaces_removed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_object_added` (function, line 128) `static int emit_object_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_object_with_manager_added` (function, line 136) `static int emit_object_with_manager_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr...`
  - `emit_object_removed` (function, line 142) `static int emit_object_removed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `enumerator_callback` (function, line 178) `static int enumerator_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_b...`
  - `enumerator2_callback` (function, line 186) `static int enumerator2_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `enumerator3_callback` (function, line 194) `static int enumerator3_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `server` (function, line 209) `static void* server(void *p)`
  - `client` (function, line 267) `static int client(struct context *c)`
  - `main` (function, line 578) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-peersockaddr.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `gid_list_contained` (function, line 15) `static bool gid_list_contained(const gid_t *a, size_t n, const gid_t *b, size_t m)`
  - `gid_list_same` (function, line 35) `static bool gid_list_same(const gid_t *a, size_t n, const gid_t *b, size_t m)`
  - `server` (function, line 40) `static void* server(void *p)`
  - `client` (function, line 119) `static void* client(void *p)`
  - `TEST` (function, line 137) `TEST(description)`

## src/libsystemd/sd-bus/test-bus-queue-ref-cycle.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_ref_unref` (function, line 7) `static int test_ref_unref(void)`
  - `run` (function, line 44) `static int run(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-server.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `context` (struct, line 13)
  - `_server` (function, line 22) `static int _server(struct context *c)`
  - `server` (function, line 76) `static void* server(void *p)`
  - `client` (function, line 80) `static int client(struct context *c)`
  - `test_one` (function, line 102) `static int test_one(bool client_negotiate_unix_fds, bool server_negotiate_unix_fds,
             ...`
  - `main` (function, line 138) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-signature.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 7) `int main(int argc, char *argv[])`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 123) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/")`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 130) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/xxx")`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 139) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/xxx/yyy/zzz")`

## src/libsystemd/sd-bus/test-bus-track.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `track_cb_x` (function, line 13) `static int track_cb_x(sd_bus_track *t, void *userdata)`
  - `track_cb_y` (function, line 27) `static int track_cb_y(sd_bus_track *t, void *userdata)`
  - `track_cb_z` (function, line 41) `static int track_cb_z(sd_bus_track *t, void *userdata)`
  - `track_destroy_z` (function, line 45) `static void track_destroy_z(void *userdata)`
  - `main` (function, line 49) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-bus-vtable.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `happy_finder` (function, line 23) `static int happy_finder(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
  - `test_vtable` (function, line 36) `static void test_vtable(void)`
  - `main` (function, line 70) `int main(int argc, char **argv)`
  - `DEFAULT_BUS_PATH` (macro, line 18)

## src/libsystemd/sd-bus/test-bus-watch-bind.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_foobar` (function, line 23) `static int method_foobar(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `method_exit` (function, line 30) `static int method_exit(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `thread_server` (function, line 46) `static void* thread_server(void *p)`
  - `thread_client1` (function, line 134) `static void* thread_client1(void *p)`
  - `client2_callback` (function, line 156) `static int client2_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `thread_client2` (function, line 162) `static void* thread_client2(void *p)`
  - `request_exit` (function, line 188) `static void request_exit(const char *path)`
  - `main` (function, line 203) `int main(int argc, char *argv[])`

## src/libsystemd/sd-bus/test-vtable-data.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `context` (struct, line 8)
  - `sd_bus_vtable_221` (struct, line 79)
  - `handler` (function, line 14) `static int handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `value_handler` (function, line 18) `static int value_handler(sd_bus *bus, const char *path, const char *interface, const char *proper...`
  - `get_handler` (function, line 22) `static int get_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `set_handler` (function, line 26) `static int set_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
